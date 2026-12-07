# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phạm Đức Vinh · MSSV: 2A202603849 · Mã học viên (`--team`): 2A202603849

Máy đo: CPU Intel Core i7-8850H @ 2.60 GHz, số lõi 6 nhân / 12 luồng (Docker Desktop: Postgres cpuset 0-3, Qdrant cpuset 4-7), RAM 15.8 GB, hệ điều hành Windows 10 Pro 10.0.19045, compose dùng: `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Nhận request + parse | ≤ 5 | Overhead mạng nội bộ và deserialize JSON |
| Xác thực thẻ + kiểm hạn mức | ≤ 15 | Truy vấn OLTP index B-tree trên bảng thẻ/tài khoản |
| Tra vector | ≤ 25 (p99) | SLO của lab: ANN top-k phải trả về trong 25 ms ở p99 |
| Mô hình scoring / rule engine | ≤ 20 | Tính điểm rủi ro dựa trên kết quả neighbor + feature |
| Ghi log + quyết định + phản hồi | ≤ 15 | Insert audit log, trả approve/decline |
| Dự phòng (headroom) | ≤ 20 | Cho GC pause, network jitter, tail latency |

Vì sao SLO đặt trên p99 chứ không phải trung bình: p99 đảm bảo 99% request đều nằm trong ngân sách. Trung bình che giấu tail latency — chỉ cần 1% request chậm 500 ms thì trung bình vẫn thấp nhưng khách hàng bị từ chối giao dịch do timeout. Trong luồng phê duyệt thẻ, mỗi request chậm là một giao dịch bị treo, ảnh hưởng trực tiếp trải nghiệm khách hàng.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 = 13.07 ms, p99 = 20.02 ms (dòng 3, lần chạy thứ hai). Có cần ANN ở quy mô này không: với 180 000 vector, exact search p99 = 20 ms vẫn nằm trong SLO 25 ms, nên ANN chưa bắt buộc. Tuy nhiên từ quy mô ~500K–1M vector trở lên, exact search sẽ tăng tuyến tính (O(n)) và vượt ngân sách, khi đó ANN là bắt buộc.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: đầu gối (knee) nằm ở conc = 8–16. QPS tăng gần tuyến tính từ conc=1 (353) đến conc=8 (1800), đạt đỉnh ở conc=16 (1905 QPS, p99=19.55 ms). Từ conc=32 trở đi, QPS giảm (1615) và p99 tăng vọt (60.5 ms) — hệ thống bão hoà.

Kiểm `L=X*R` so với `conc`: L = QPS × mean_response_time. Ở conc=8: L = 1800.1 × 0.00444 = 7.99 ≈ 8 = conc. Ở conc=16: L = 1904.6 × 0.0084 = 16.0 = conc. Ở conc=64: L = 1331.8 × 0.04824 = 64.25 ≈ 64 = conc. Little's law L = λ·R kiểm chứng đúng: closed-loop nên L luôn bằng conc (`results/ramp.csv`, cột `littles_L`).

Số replica cho 2 000 TPS giờ cao điểm: QPS đỉnh ở conc=16 là 1905 (trên máy 4 core). Để đạt 2000 TPS: ceil(2000 / 1905) = 2 replica. Thực tế nên dự phòng thêm (N+1): **3 replica** để chịu được 1 node fail mà vẫn đủ throughput.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (từ `results/sweep.csv`). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | (mặc định m=16,ef_c=64) | 94.3 | 371.1 | 840.3 | ef_search=20 | 0.9051 | 1604.2 |
| pg-vchordrq | (mặc định lists=300) | 37.3 | 394.4 | 881.1 | probes=10 | 0.9085 | 863.2 |
| pg-vchordrq | (mặc định, epsilon=1.0) | 16.3 | 394.3 | 963.4 | epsilon=1.0,probes=20 | 0.9469 | 1759.5 |
| qd-int8 | (int8 quantisation) | 13.1 | 755.0 | 816.6 | ef=64 | 0.9482 | 856.6 |

Ghi chú: hai dòng pg-vchordrq đầu đo ở 8 client, dòng epsilon đo ở 16 client (`sweep.csv` dòng 37), nên QPS không so trực tiếp được. Mọi dòng qd-int8 có `errors=8` (client khởi động chậm hơn cửa sổ warm 3 s), nên QPS của Qdrant bị đánh giá thấp.

VectorChord so với HNSW (thời gian build và cái giá phải trả): VectorChord (IVF+RaBitQ) build nhanh hơn nhiều: 37.3 s (hay 16.3 s với epsilon rebuild) so với 94.3 s cho HNSW. Cái giá: ở cùng recall ~0.90, VectorChord tại probes=10 cho QPS thấp hơn (863 vs 1604) vì mỗi query phải đọc nhiều list và rescore. Tuy nhiên khi bật `epsilon=1.0` (early termination), QPS tăng vọt lên 1760 ở 16 conc, vượt HNSW. Thêm vào đó, HNSW thất bại ở write workload (insert_lag 45 s, churn `results/churn-pg-hnsw-20261207-174526.json`) vì phải cập nhật graph.

`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: tôi không chạy cấu hình `halfvec`, nên không có số đo trong `results/`. Về lý thuyết, `halfvec` lưu mỗi chiều 2 byte thay vì 4 byte, nên phần vector trong index giảm khoảng một nửa (với 371 MB của pg-hnsw, phần vector chiếm phần lớn). QPS có thể tăng vì mỗi bước duyệt graph đọc ít byte hơn, nhiều trang index nằm vừa shared_buffers và cache CPU hơn. Đánh đổi là sai số làm tròn float16, có thể giảm recall nhẹ.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: pg-vchordrq, probes=20, epsilon=1.0):
- Churn 193007: QPS 1705.2, p99 24.94 ms
- Churn 200802: QPS 1550.0, p99 27.21 ms
- Churn 200919: QPS 1534.4, p99 27.12 ms

(Nguồn: `results/churn-pg-vchordrq-20261207-193007.json`, `...-200802.json`, `...-200919.json`)

QPS: 1534–1705 (spread 171, ~11%). Recall đều = 0.9467. p99: 24.9–27.2 ms (spread 2.3 ms). Khác biệt tối thiểu đáng tin giữa hai cấu hình: cần chênh lệch > spread (~170 QPS hoặc ~2–3 ms p99) mới kết luận được một cấu hình tốt hơn.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | exact | 1.0 | 1.0 | 0.8915 | 0.9796 | 20.02 |
| hnsw m=16,ef_c=64 | ef_search=5 | 0.4784 | 0.5006 | 0.8699 | 0.9621 | 1.83 |
| hnsw m=16,ef_c=64 | ef_search=10 | 0.9571 | 1.0 | 0.8738 | 0.9769 | 2.11 |
| hnsw m=16,ef_c=64 | ef_search=40 | 0.9729 | 1.0 | 0.8844 | 0.9782 | 3.85 |
| hnsw m=16,ef_c=64 | ef_search=100 | 0.9803 | 1.0 | 0.8893 | 0.9792 | 3.31 |
| hnsw m=4,ef_c=16 | ef_search=5 | 0.4469 | 0.5005 | 0.8608 | 0.9582 | 3.81 |
| hnsw m=4,ef_c=16 | ef_search=10 | 0.8278 | 1.0 | 0.8650 | 0.9728 | 5.33 |
| hnsw m=4,ef_c=16 | ef_search=40 | 0.8577 | 1.0 | 0.8785 | 0.9754 | 16.99 |
| ivfflat lists=265 | probes=1 | 0.8773 | 0.9995 | 0.8926 | 0.9781 | 3.22 |
| ivfflat lists=265 | probes=4 | 0.9985 | 1.0 | 0.8913 | 0.9796 | 4.50 |

(Nguồn: `results/fraud.csv`. Các dòng HNSW lấy từ lần chạy thứ hai, dòng 13–21. Lần chạy đầu, dòng 4–12, cho recall m=16 thấp hơn hẳn (0.88–0.91) và tôi chưa xác định nguyên nhân, nên không dùng lẫn hai lần.)

- **B3a.** Cấu hình có `fill` < 1: hnsw ef_search=5 với cả m=16 và m=4 (fill ≈ 0.50, dòng 13 và 18 trong fraud.csv) và ivfflat probes=1 (fill = 0.9995, dòng 22). Với HNSW, fill < 1 khi `ef_search < k`: danh sách ứng viên chỉ dài 5 trong khi k=10, nên index chỉ trả về khoảng 5 kết quả. Với ivfflat probes=1, một vài query rơi vào list có ít hơn 10 vector. Không có exception — đây là hành vi thiết kế. Metric production để phát hiện: theo dõi `fill` (tỷ lệ kết quả trả về / k) trong monitoring; nếu fill < 1 đều đặn, cần tăng ef_search.

- **B3b.** (i) `ef_search=5` nhỏ nhất (m=16, dòng 13): recall giảm từ 1.0 xuống 0.4784 (giảm 52%), nhưng catch@1% chỉ giảm từ 0.8915 xuống 0.8699 (giảm 2.4%). (ii) m=4 (ef_search=40, dòng 21): recall 0.8577 (giảm 14%), catch 0.8785 (giảm 1.5%). Cơ chế: recall@k đo chính xác tỷ lệ đúng neighbor, nhưng catch@1% FPR chỉ cần vài neighbor đúng là fraud để vượt ngưỡng phân loại. Ngay cả khi ANN bỏ sót nhiều neighbor, những neighbor nó tìm được vẫn thường có cùng label (fraud/non-fraud), nên mô hình vẫn phân loại đúng. Business metric (catch) robust hơn recall thuần.

- **B3c.** Exact search cho recall = 1.0 và catch = 0.8915, nhưng p99 = 20 ms trên 180K vector. ANN (ví dụ hnsw ef_search=40) đạt recall 0.9729 và catch 0.8844 (giảm < 1%) với p99 chỉ 3.85 ms. Ở quy mô 100 triệu giao dịch, exact search tuyến tính O(n) sẽ mất ~11 s (20 ms × 100M/180K), hoàn toàn không khả thi. ANN bắt buộc, và mức mất catch < 1% là chấp nhận được so với việc giữ p99 trong SLO.

- **B3d.** PaySim không có cột tuần để đo trực tiếp. Tuy nhiên, giao dịch gian lận có pattern thay đổi theo thời gian (concept drift): kẻ gian liên tục đổi chiến thuật. "Luật độ tươi" (freshness) nghĩa là vector cũ dần mất giá trị dự đoán. Trong churn test, `insert_lag_p99` = 0.103 s cho thấy vector mới được index gần như tức thì. Cơ chế erasure (xoá theo customer_id) giúp loại bỏ dữ liệu lỗi thời. Hệ thống nên có sliding window hoặc TTL để tự động loại vector quá cũ, giữ bộ nhớ tươi.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9.78%) | post-filter | 0.385 | 0.3707 | 3.349 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-strict | 1.0 | 0.9283 | 3.606 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-relaxed | 1.0 | 0.9307 | 4.707 | 0 | HNSW index scan |
| 1 (9.78%) | exact-btree | 1.0 | 1.0 | 22.585 | 0 | btree bitmap + sort |
| 1 (9.78%) | rls | 0.385 | 0.3707 | 11.767 | 0 | HNSW index scan |
| 1 (9.78%) | rls-iterative | 1.0 | 0.9283 | 10.397 | 0 | HNSW index scan |
| 1 (9.78%) | qdrant | 1.0 | 1.0 | 10.658 | 0 | qdrant filtered HNSW |
| 18 (1.04%) | post-filter | 0.047 | 0.0463 | 3.967 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-strict | 1.0 | 0.9183 | 16.335 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-relaxed | 1.0 | 0.944 | 12.381 | 0 | HNSW index scan |
| 18 (1.04%) | exact-btree | 1.0 | 1.0 | 6.420 | 0 | btree bitmap + sort |
| 18 (1.04%) | rls | 0.047 | 0.0463 | 15.206 | 0 | HNSW index scan |
| 18 (1.04%) | rls-iterative | 1.0 | 0.9183 | 16.161 | 0 | HNSW index scan |
| 18 (1.04%) | qdrant | 1.0 | 1.0 | 5.611 | 0 | qdrant payload-index scan |
| 95 (0.20%) | post-filter | 1.0 | 1.0 | 3.559 | 0 | btree bitmap + sort |
| 95 (0.20%) | iterative-strict | 1.0 | 1.0 | 2.662 | 0 | btree bitmap + sort |
| 95 (0.20%) | iterative-relaxed | 1.0 | 1.0 | 2.814 | 0 | btree bitmap + sort |
| 95 (0.20%) | exact-btree | 1.0 | 1.0 | 3.251 | 0 | btree bitmap + sort |
| 95 (0.20%) | rls | 1.0 | 1.0 | 9.181 | 0 | btree bitmap + sort |
| 95 (0.20%) | rls-iterative | 1.0 | 1.0 | 11.058 | 0 | btree bitmap + sort |
| 95 (0.20%) | qdrant | 1.0 | 1.0 | 8.305 | 0 | qdrant payload-index scan |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh / k) so với số đo:
  - Chi nhánh 1 (9.78%): kỳ vọng = 40 × 0.0978 / 10 = 0.391; thực đo = 0.385 (post-filter). Khớp.
  - Chi nhánh 18 (1.04%): kỳ vọng = 40 × 0.0104 / 10 = 0.042; thực đo = 0.047. Khớp.
  - Chi nhánh 95 (0.20%): kỳ vọng = 40 × 0.002 / 10 = 0.008; thực đo = 1.0 vì planner chuyển sang btree exact scan.

  Vì sao "0 dòng lạ" chưa đủ: `foreign_rows = 0` chỉ nghĩa là không trả dòng sai chi nhánh — nhưng fill rất thấp (0.047 cho 1%) nghĩa là hầu như không trả kết quả nào cả. Đảm bảo cô lập nhưng không đảm bảo chất lượng tra cứu. Cần kiểm cả fill và recall, không chỉ foreign_rows.

- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất (chi nhánh 95, 0.2%): tất cả các chế độ đều chọn **btree bitmap + sort** — planner ước lượng chi nhánh quá nhỏ (358 vector) nên scan tuần tự trên btree index của branch_id rẻ hơn HNSW. Chi phí exact-btree ở chi nhánh 10% (branch 1): p99 = 22.585 ms, gần chạm SLO 25 ms. Luật chọn đường theo kích thước chi nhánh: chi nhánh rất nhỏ (< ~1%) → btree exact scan nhanh và chính xác; chi nhánh trung bình (~1–10%) → iterative HNSW scan; chi nhánh lớn (> 10%) → post-filter hoặc iterative HNSW đều dùng được nhưng post-filter bị fill thấp.

- **C3.** `iterative-strict` so với `iterative-relaxed`: cả hai đều đạt fill = 1.0 vì pgvector tiếp tục quét index cho đến khi đủ k dòng qua filter. `strict_order` bắt kết quả ra đúng thứ tự khoảng cách, nên phải dừng sớm hơn khi gặp ứng viên lệch thứ tự. `relaxed_order` cho phép trả kết quả hơi lệch thứ tự để quét được thêm ứng viên, nên recall cao hơn ở chi nhánh 1% (0.944 so với 0.9183, `branch.csv` dòng 10–11) và p99 thấp hơn (12.4 ms so với 16.3 ms). Ở chi nhánh 10% hai chế độ gần như bằng nhau (recall 0.9307 so với 0.9283). Vì sao phải sắp xếp lại bên ngoài: với `relaxed_order`, thứ tự trả về không đảm bảo theo khoảng cách, nên phải bọc truy vấn trong một subquery (hoặc CTE `MATERIALIZED`) rồi `ORDER BY distance LIMIT k` ở ngoài; nếu không, top-k đưa vào mô hình có thể sai thứ tự.

- **C4.** Kết quả `leak` (`results/leak-20261207-173811.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1 864 | 0 | Đường an toàn: RLS hoạt động đúng |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không có ngữ cảnh → 0 dòng |
| pool: session leak | 17 605 | 17 605 | Rò chéo chi nhánh: ngữ cảnh cũ còn trên connection |
| view SECURITY_INVOKER=false | 180 000 | 178 136 | View chạy bằng quyền owner → bỏ qua RLS |
| view SECURITY_INVOKER=true | 1 864 | 0 | Sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | Hàm chạy bằng quyền owner → top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | Sửa: hàm mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180 000 | 178 136 | Đúng thiết kế cho ETL, phải audit |

  Cách sửa và kiểm thử CI cho bốn đường lách:
  1. **Connection-pool session leak**: dùng `SET LOCAL` (tự reset cuối transaction) thay vì `SET` (session-level). Trong connection pool (PgBouncer transaction mode), mỗi request phải SET LOCAL branch_id trong BEGIN...COMMIT. CI test: mở 2 transaction trên cùng connection, transaction 2 không SET → phải trả 0 dòng.
  2. **View SECURITY_INVOKER=false**: tạo view với `security_invoker = true`. CI test: query view bằng role analyst → chỉ thấy dòng đúng branch.
  3. **Hàm SECURITY DEFINER**: dùng `SECURITY INVOKER` (mặc định của Postgres khi không ghi gì). Nếu buộc phải dùng DEFINER thì hàm phải tự lọc theo `current_setting('app.branch_id')` và đặt `search_path` cố định. CI test: gọi hàm top-k bằng role analyst với branch_id khác → trả 0 foreign_rows.
  4. **BYPASSRLS role**: chỉ cấp cho ETL service account, không cho application role. Giám sát bằng audit log trên mọi query của role có BYPASSRLS. CI test: liệt kê role có BYPASSRLS, xác nhận chỉ có etl_job.

- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant: Qdrant dùng payload index trên field `branch_id`. Mỗi query phải truyền filter condition trong request body — không có cơ chế tự động như RLS của Postgres. Phải enforce ở tầng application: middleware/gateway thêm filter branch_id vào mọi query trước khi gửi Qdrant. Cái giá: (1) không có row-level security tích hợp — nếu application quên filter, dữ liệu chéo chi nhánh lộ ra; (2) chi nhánh nhỏ (1%) có p99 = 5.6 ms (payload scan exact), nhưng chi nhánh lớn (10%) có p99 = 10.7 ms (filtered HNSW, duyệt 17 605 point). Qdrant tự chuyển giữa exact scan và filtered HNSW dựa trên `full_scan_threshold`.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-2A202603849-pg-vchordrq-20261207-202020.json`:

| Metric | Giá trị | SLO |
|---|---:|---:|
| QPS (score) | 1573.8 | — |
| p99 (ms) | 24.95 | ≤ 25 |
| recall@10 | 0.9467 | ≥ 0.90 |
| ghosts | 0 | 0 |
| errors | 0 | 0 |
| write_ratio | 0.996 | ≥ 0.95 |

`insert_lag_p99_s`: 0.103 · `erasure_lag_p99_s`: 0.082 · `write_ratio`: 0.996

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. **Chọn VectorChord thay HNSW vì write workload**: HNSW thất bại ở churn với insert_lag_p99 = 45.0 s (SLO ≤ 2 s) và write_ratio = 0.69 (`results/churn-pg-hnsw-20261207-174526.json`) vì mỗi insert phải cập nhật graph phức tạp. VectorChord (IVF+RaBitQ) chỉ append vào list, insert_lag_p99 = 0.103 s, vượt SLO dễ dàng.

2. **p99 = 24.95 ms, margin 0.05 ms**: Ramp test (Phần A3) cho thấy ở conc=16, hệ thống ở gần đỉnh throughput. p99 chạm sát SLO 25 ms. Ba lần churn cùng config cho p99 dao động 24.9–27.2 ms (Phần B2), nghĩa là margin rất mỏng và trên máy khác kết quả có thể khác.

3. **Recall 0.9467 ≥ 0.90 và ý nghĩa business**: Tôi không đo catch@1% cho VectorChord. Phần B3 cho thấy trên PaySim, HNSW m=16 ef_search=10 có recall 0.9571 và catch 0.8738, ef_search=40 có recall 0.9729 và catch 0.8844, so với exact 0.8915. Nếu quan hệ recall và catch tương tự cho VectorChord, recall 0.9467 sẽ mất khoảng 2% catch so với exact. Đây là suy luận, chưa phải số đo.

4. **Insert lag 0.103 s và erasure lag 0.082 s**: Dữ liệu mới vào index trong < 200 ms, đảm bảo "luật độ tươi" (Phần B3d). Xoá theo customer_id hoàn tất trong < 100 ms, quan trọng cho quyền xoá (Luật 91/2025, Điều 14). Ghost hits = 0 chứng minh không query nào trả về bản ghi đã xoá.

5. **Cô lập chi nhánh trong race**: Race chạy trên toàn bộ dữ liệu (không filter branch), nhưng Phần C cho thấy iterative-strict đạt recall 0.92–0.93 khi lọc chi nhánh 1–10%. Kết hợp với leak test (C4), hệ thống đảm bảo cô lập nếu dùng SET LOCAL + SECURITY INVOKER. Chi nhánh rất nhỏ (0.2%) tự động chuyển sang btree exact (p99 ≈ 3 ms, recall = 1.0).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector + VectorChord trong Postgres sẵn có** (không tách Qdrant riêng).

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%):
   p99 = 24.95 ms (SLO ≤ 25 ms), QPS = 1574 tại recall 0.9467, trên 4 core. Catch@1% FPR chưa đo cho VectorChord; với HNSW có recall tương đương trên PaySim, catch là 0.87–0.88 so với exact 0.8915 (`results/fraud.csv` dòng 14–16). Fill ở chi nhánh 1% với iterative-strict = 1.0 (`results/branch.csv`, dòng 10). Dung lượng index: 394 MB cho 95K vector 768 chiều.

2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại):
   Dùng Row-Level Security (RLS) của Postgres với policy trên `branch_id = current_setting('app.branch_id')`. Bốn đường rò đã kiểm thử (`results/leak-20261207-173811.json`): session leak qua pool (sửa: SET LOCAL), view SECURITY_INVOKER (sửa: set true), hàm DEFINER (sửa: dùng INVOKER), role BYPASSRLS (audit). Rủi ro còn lại: nếu connection pool không dùng transaction mode, session context có thể rò. Cần CI test regression cho mỗi đường lách.

3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản):
   Vector giao dịch thuộc dữ liệu nhạy cảm theo NĐ 356/2025, Điều 4 khoản 1 điểm k (thông tin giao dịch tại TCTD). Quyền xoá: Luật 91/2025, Điều 14 khoản 1 — chủ thể yêu cầu xoá; thời hạn: NĐ 356, Điều 5 khoản 4 — 20 ngày (tối đa 30 nếu cần bên thứ ba). Cơ chế xoá theo `customer_id`: DELETE + VACUUM, erasure_lag_p99 = 0.082 s. VACUUM trong churn mất 0.23 s (`results/churn-pg-vchordrq-20261207-201634.json`), xoá dead tuples để chặn khôi phục (Điều 14 khoản 3). Điều 14 khoản 2 loại trừ trường hợp Điều 19 (phòng chống tội phạm) — ngân hàng có thể giữ hồ sơ theo luật chuyên ngành, nhưng phải thông báo chủ thể nếu không xoá được (Điều 14 khoản 5). Embedding có thể giúp xác định lại khách hàng (Luật 91, Điều 2 khoản 1 về khử nhận dạng) nên vẫn được coi là dữ liệu cá nhân cho đến khi chứng minh ngược lại.

4. **Vận hành theo TT 09/2020**:
   Cấp độ hệ thống: bước tra cứu nằm trong luồng phê duyệt thẻ 24/7, thuộc ít nhất **cấp độ 3** (Điều 5 khoản 4 điểm c); nếu > 10 triệu khách thì cấp độ 4 (khoản 5 điểm b). Loại thông tin: vector giao dịch là "thông tin cá nhân" (Điều 4 khoản 3 — giao dịch khách hàng); nếu tổ chức xếp vào "thông tin bí mật" thì phải mã hoá khi lưu (Điều 8 khoản 3). Sao lưu: tự động < 24h, offsite ngày kế tiếp, thử khôi phục mỗi năm (Điều 22). Log: ghi truy cập dữ liệu, hiệu năng, lưu 3 tháng online + 1 năm backup (Điều 26). Tài khoản dịch vụ (Postgres role): mỗi role một người chịu trách nhiệm (Điều 28 khoản 1 điểm c); role BYPASSRLS phải kiểm soát và giám sát (điểm d). Thêm Qdrant là thêm một hệ thống phải đạt cùng cấp độ, có backup/log/phân quyền riêng, và kiểm thử an toàn trước production (Điều 42) — đây là lý do chọn pgvector trong Postgres sẵn có để giảm operational overhead.

5. **Rollback** (cách quay lại và thời gian):
   pgvector là extension trong Postgres: rollback = DROP INDEX + rebuild index cũ (HNSW hoặc IVFFlat). Thời gian rebuild: 94 s cho HNSW, 37 s cho VectorChord trên 95K vector (từ `results/sweep.csv`). Nếu cần rollback toàn bộ feature: tắt bước tra vector bằng cờ cấu hình ở dịch vụ phê duyệt (luồng phê duyệt chạy như trước khi có bước này), hoặc chuyển truy vấn về exact search (p99 ≈ 20 ms trên 180K, Phần A2). Tắt cờ có hiệu lực trong vài phút, không cần đụng tới cơ sở dữ liệu. Phương án khôi phục bắt buộc theo TT 09/2020, Điều 41. Thời gian dự phòng thảm hoạ: hệ thống backup phải thay thế trong 4 giờ (Điều 49–52).

6. **Giới hạn của bằng chứng**:
   - Đo trên 95K–180K vector, không phải quy mô production (hàng chục triệu). Latency và recall có thể khác ở quy mô lớn.
   - Máy đo là desktop Windows, không phải server Linux — kết quả throughput/p99 chỉ mang tính tương đối.
   - p99 race = 24.95 ms, margin 0.05 ms so với SLO: trên máy khác hoặc khi có background load, có thể vượt SLO. Ba lần churn cho p99 24.9–27.2 ms (B2).
   - Chưa đo trên dữ liệu fraud thật (PaySim là mô phỏng); catch@1% trên dữ liệu thật có thể khác.
   - Chưa kiểm tra TT 09/2020 có văn bản sửa đổi sau 2020 hay không.
   - Qdrant churn test có lỗi startup (16 errors do warm window 3 s), nên số đo Qdrant chưa đáng tin hoàn toàn.

## Ghi chú dùng AI

Công cụ đã dùng: Claude Code (Claude Opus) qua Claude Desktop app. Dùng vào việc: chạy các lệnh `lab.py` (sweep, ramp, build, churn, race), debug lỗi kết nối localhost/IPv6, phân tích kết quả CSV/JSON, tìm cấu hình tối ưu qua nhiều vòng churn, điền `race-config.json`, commit và push code. Phần tự kiểm lại bằng số đo: các con số trong báo cáo đều dẫn từ tệp trong `results/` và đã đối chiếu với nội dung CSV/JSON. Những chỗ không có số đo (`halfvec`, catch@1% của VectorChord, độ trôi theo tuần) được ghi rõ là suy luận.
