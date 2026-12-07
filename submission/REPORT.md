# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Văn Hiếu · MSSV: 2A202603746 · Mã học viên (`--team`): 2A202603746

Máy đo: CPU 11th Gen Intel(R) Core(TM) i5-11400H @ 2.70GHz, số lõi 12 (Docker WSL2 cấp 8 lõi), RAM 16 GB (Docker WSL2 cấp 8 GB), hệ điều hành Windows 11 Home Single Language, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml`

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do                                                                                                |
| -------------------------- | -------------: | ---------------------------------------------------------------------------------------------------- |
| Giao tiếp mạng             |             15 | Truyền nhận request và response giữa các dịch vụ.                                                    |
| Rule engine                |             10 | Kiểm tra các quy tắc nghiệp vụ và điều kiện giao dịch.                                               |
| Truy xuất và xử lý feature |             20 | Thu thập, chuẩn hóa các đặc trưng đầu vào.                                                           |
| Model inference            |             20 | Chạy mô hình và tính điểm rủi ro giao dịch.                                                          |
| Ghi log và trả quyết định  |             10 | Lưu kết quả đánh giá và hoàn tất luồng phê duyệt.                                                    |
| Tra vector                 |     ≤ 25 (p99) | Tìm kiếm các giao dịch tương tự để bổ sung thông tin đánh giá rủi ro mà không vượt ngân sách độ trễ. |
| **Tổng**                   |        **100** | **Ngân sách SLO toàn luồng.**                                                                        |

Vì sao SLO đặt trên p99 chứ không phải trung bình: Độ trễ trung bình có thể che giấu những request xử lý chậm bất thường. Trong hệ thống phê duyệt giao dịch, p99 giúp kiểm soát độ trễ đuôi, đặt mục tiêu ít nhất 99% request hoàn thành trong giới hạn SLO, hạn chế timeout và ảnh hưởng đến trải nghiệm người dùng khi tải tăng cao.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 = 12.21 ms, p99 = 22.74 ms, với 70 119 vector, 10 chiều và 1 client.

Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: Chưa bắt buộc sử dụng ANN ở quy mô hiện tại trong điều kiện đo, vì p99 = 22.74 ms vẫn nằm trong ngân sách 25 ms. Tuy nhiên, khoảng dư chỉ còn 2.26 ms.

Exact search có độ phức tạp O(N × d), do phải tính khoảng cách với toàn bộ N vector có d chiều. Giả sử độ trễ tăng tuyến tính theo số lượng vector và các điều kiện khác không đổi:

N_max ≈ 70 119 × 25 / 22.74 ≈ 77 087 vector.

Như vậy, từ khoảng 77 000–80 000 vector, exact search có nguy cơ vượt ngân sách 25 ms. Đây là ngưỡng ước lượng để xem xét chuyển sang ANN nếu vẫn giữ nguyên cấu hình và SLO, không phải ngưỡng tuyệt đối. Cần benchmark thêm ở các quy mô và mức tải khác nhau để xác nhận.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`:

Điểm đầu gối nằm trong khoảng conc = 4–8, chọn conc = 8 là điểm bắt đầu bão hòa rõ rệt.

| conc |    QPS | mean (ms) | p99 (ms) | L = X × R | srvCPU |
| ---: | -----: | --------: | -------: | --------: | -----: |
|    1 |  457.6 |      2.18 |     9.16 |      1.00 |   0.70 |
|    2 |  897.7 |      2.23 |     4.76 |      2.00 |   1.30 |
|    4 | 1777.9 |      2.25 |     5.12 |      4.00 |   2.58 |
|    8 | 1960.7 |      4.08 |    12.82 |      8.00 |   3.73 |
|   16 | 1931.0 |      8.29 |    28.89 |     16.01 |   3.91 |
|   32 | 1819.2 |     17.60 |    61.86 |     32.02 |   3.89 |
|   64 | 1632.9 |     39.25 |   134.03 |     64.09 |   3.88 |

Nguồn: `results/ramp.csv`.

Từ conc = 4 lên conc = 8, QPS chỉ tăng khoảng 10.3% trong khi p99 tăng từ 5.12 ms lên 12.82 ms. Sau conc = 8, QPS không tăng thêm mà giảm dần, trong khi p99 tăng mạnh và srvCPU duy trì gần 4 lõi CPU. Điều này cho thấy tài nguyên xử lý đã tiến gần trạng thái bão hòa, khiến request phải chờ lâu hơn trong hàng đợi. Từ conc = 16, p99 vượt ngân sách tra vector 25 ms.

Kiểm `L=X*R` so với `conc`: Theo định luật Little, L = X × R, với X là throughput (QPS) và R là thời gian phản hồi trung bình tính bằng giây.

Ví dụ tại conc = 8:

L = 1960.7 × 4.08 / 1000 ≈ 8.00.

Tại conc = 64:

L = 1632.9 × 39.25 / 1000 ≈ 64.09.

Kết quả tại tất cả các mức tải đều xấp xỉ conc (`results/ramp.csv`). Điều này phù hợp với mô hình closed-loop, trong đó mỗi client gửi request tiếp theo sau khi nhận được response, không có thời gian nghỉ đáng kể giữa các request. Sai lệch nhỏ có thể đến từ việc làm tròn số và biến động trong quá trình đo.

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính:

Chọn điểm vận hành conc = 4 trước vùng bão hòa, với throughput = 1777.9 QPS và p99 = 5.12 ms (`results/ramp.csv`).

Giả sử mỗi giao dịch cần một lần tra vector, các replica có cấu hình tương đương và tải được phân phối đều:

- Công suất an toàn mỗi replica, với 30% dự phòng: 1777.9 × 0.7 = 1244.53 QPS.
- Số replica cần thiết: ceil(2000 / 1244.53) = 2 replica.
- Tổng công suất theo ngân sách dự phòng: 2 × 1244.53 = 2489.06 QPS.

Kết luận: Cần tối thiểu 2 replica để đáp ứng 2 000 TPS giờ cao điểm theo giả định trên, đồng thời duy trì khoảng dự phòng tải và hạn chế vận hành sát điểm bão hòa. Cần kiểm thử tải nhiều replica để xác nhận khả năng mở rộng thực tế.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình:

| engine        | `--opt`  | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall |    QPS |
| ------------- | -------- | --------: | --------------: | -------: | --------------------------------- | -----: | -----: |
| `pg-hnsw`     | Mặc định |      57.4 |           751.9 |    920.8 | `ef_search=20`                    | 0.9058 | 2700.5 |
| `pg-halfvec`  | Mặc định |      82.6 |           566.4 |    929.8 | `ef_search=20`                    | 0.9032 | 1733.8 |
| `pg-vchordrq` | Mặc định |      13.7 |           775.2 |    895.7 | `probes=10`                       | 0.9067 | 1792.6 |
| `qd-int8`     | INT8     |      13.2 |           755.0 |    792.1 | `ef=32`                           | 0.9027 | 2705.1 |

Nguồn: `results/sweep.csv`. Dung lượng Postgres được tính bằng `table_mb + index_mb`, còn Qdrant sử dụng `disk_mb`.

Biểu đồ đánh đổi giữa recall và hiệu năng truy vấn:

![Pareto frontier](../results/pareto.png)

**VectorChord so với HNSW (thời gian build và cái giá phải trả):**

VectorChord có thời gian build 13.7 s, nhanh gấp khoảng 4.19 lần HNSW (57.4 s), tương đương giảm 76.1% thời gian build.

Tuy nhiên, tại các điểm rẻ nhất đạt recall ≥ 0.90:

- QPS giảm 33.6%, từ 2700.5 xuống 1792.6.
- p99 tăng 42.3%, từ 7.84 ms lên 11.16 ms.
- Tổng dung lượng tăng khoảng 3.1%, từ 751.9 MB lên 775.2 MB.
- RAM giảm khoảng 2.7%, từ 920.8 MB xuống 895.7 MB.

VectorChord có lợi thế khi cần xây dựng lại index nhanh, nhưng trong benchmark này phải đánh đổi throughput và độ trễ truy vấn để đạt mức recall tương đương HNSW. Việc sử dụng cấu trúc phân cụm và lượng tử hóa giúp giảm chi phí xây dựng index, nhưng quá trình tìm kiếm vẫn phụ thuộc vào số vùng được khảo sát và chi phí xử lý ứng viên.

Nguồn: `results/sweep.csv`.

**`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng:**

Dung lượng index giảm từ 371.1 MB (`pg-hnsw`) xuống 185.6 MB (`pg-halfvec`):

Mức giảm dung lượng index = (371.1 − 185.6) / 371.1 × 100% ≈ 50.0%.

Tổng dung lượng bảng và index giảm từ 751.9 MB xuống 566.4 MB, tương đương giảm 24.7%.

Về lý thuyết, `halfvec` sử dụng số thực 16 bit thay cho 32 bit, giúp giảm dung lượng vector, lượng dữ liệu cần đọc và áp lực lên băng thông bộ nhớ. Index nhỏ hơn có thể cải thiện hiệu quả cache, từ đó tăng QPS.

Tuy nhiên, kết quả thực nghiệm tại `ef_search=20` cho thấy:

- Recall giảm nhẹ từ 0.9058 xuống 0.9032.
- QPS giảm 35.8%, từ 2700.5 xuống 1733.8.
- p99 tăng từ 7.84 ms lên 19.97 ms.
- Thời gian build tăng từ 57.4 s lên 82.6 s.
- RAM tăng nhẹ từ 920.8 MB lên 929.8 MB.

Như vậy, `halfvec` đạt lợi ích rõ ràng về dung lượng index nhưng không cải thiện QPS trong môi trường benchmark hiện tại. Nguyên nhân có thể liên quan đến chi phí xử lý biểu diễn float16, đặc điểm CPU, cache hoặc quá trình thực thi truy vấn; cần profiling để xác định chính xác. Việc giảm dung lượng không đồng nghĩa với tăng throughput trong mọi điều kiện.

Nguồn: `results/sweep.csv`.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `qd-int8`, `ef=64`, `conc=8`):

|   Lần chạy |    QPS | recall@10 |
| ---------: | -----: | --------: |
|          1 | 2476.5 |    0.9501 |
|          2 | 2780.9 |    0.9501 |
|          3 | 2872.6 |    0.9501 |
| Trung bình | 2710.0 |    0.9501 |

Recall giữ nguyên ở cả ba lần chạy, trong khi QPS dao động từ 2476.5 đến 2872.6 và p99 dao động từ 4.41 đến 7.49 ms.

Biên dao động QPS tuyệt đối:

2872.6 − 2476.5 = 396.1 QPS.

Biên dao động tương đối so với giá trị nhỏ nhất:

396.1 / 2476.5 × 100% ≈ 16.0%.

Nguồn: `results/sweep.csv`.

**Khác biệt tối thiểu đáng tin giữa hai cấu hình:**

Với biên dao động thực nghiệm khoảng 16%, chênh lệch QPS nhỏ hơn hoặc tương đương mức này chưa đủ thuyết phục để kết luận một cấu hình thực sự nhanh hơn cấu hình còn lại.

Có thể chọn mức chênh lệch trên 20%, tương đương khoảng 542 QPS tại throughput trung bình 2710 QPS, làm ngưỡng đánh giá sơ bộ. Đồng thời, cần lặp lại benchmark nhiều lần trong cùng điều kiện để kiểm chứng tính ổn định của kết quả.

Ví dụ, `qd-int8` đạt 2705.1 QPS và `pg-hnsw` đạt 2700.5 QPS tại các điểm rẻ nhất đạt recall ≥ 0.90. Chênh lệch chỉ khoảng 0.17%, nhỏ hơn nhiều so với mức nhiễu thực nghiệm, nên chưa thể kết luận `qd-int8` nhanh hơn HNSW về throughput.

Ngưỡng 20% là tiêu chí thực hành dựa trên độ nhiễu quan sát được, không phải ngưỡng có ý nghĩa thống kê được xác nhận từ ba lần đo.

**B3.** Bảng PaySim (`results/fraud.csv`):

Quy ước:

- HNSW-A: `m=16`, `ef_construction=64`, lần build 1.
- HNSW-B: `m=16`, `ef_construction=64`, lần build 2.
- HNSW-C: `m=4`, `ef_construction=16`, lần build 1.
- HNSW-D: `m=4`, `ef_construction=16`, lần build 2.
- `ef` trong bảng là `ef_search`.

| index     | tham số              | recall@k |   fill | catch@1% |    AUC | p99 (ms) |
| --------- | -------------------- | -------: | -----: | -------: | -----: | -------: |
| `none`    | Exact                |   1.0000 | 1.0000 |   0.8915 | 0.9796 |   22.742 |
| HNSW-A    | ef=5                 |   0.4830 | 0.5006 |   0.8705 | 0.9664 |    2.635 |
| HNSW-A    | ef=10                |   0.9609 | 1.0000 |   0.8811 | 0.9781 |    2.763 |
| HNSW-A    | ef=20                |   0.9665 | 1.0000 |   0.8847 | 0.9786 |    1.522 |
| HNSW-A    | ef=40                |   0.9723 | 1.0000 |   0.8871 | 0.9790 |    2.352 |
| HNSW-A    | ef=100               |   0.9790 | 1.0000 |   0.8902 | 0.9792 |    2.100 |
| HNSW-B    | ef=5                 |   0.4767 | 0.5005 |   0.8659 | 0.9618 |    1.279 |
| HNSW-B    | ef=10                |   0.9375 | 1.0000 |   0.8694 | 0.9765 |    1.369 |
| HNSW-B    | ef=20                |   0.9448 | 1.0000 |   0.8734 | 0.9772 |    1.466 |
| HNSW-B    | ef=40                |   0.9539 | 1.0000 |   0.8814 | 0.9779 |    1.619 |
| HNSW-B    | ef=100               |   0.9604 | 1.0000 |   0.8867 | 0.9787 |    1.821 |
| HNSW-C    | ef=5                 |   0.4486 | 0.5007 |   0.8511 | 0.9560 |    2.104 |
| HNSW-C    | ef=10                |   0.8628 | 1.0000 |   0.8582 | 0.9706 |    2.568 |
| HNSW-C    | ef=20                |   0.8797 | 1.0000 |   0.8690 | 0.9747 |    1.851 |
| HNSW-C    | ef=40                |   0.8980 | 1.0000 |   0.8769 | 0.9759 |    2.566 |
| HNSW-D    | ef=5                 |   0.4137 | 0.5004 |   0.8524 | 0.9609 |    2.147 |
| HNSW-D    | ef=10                |   0.7381 | 1.0000 |   0.8690 | 0.9758 |    1.657 |
| HNSW-D    | ef=20                |   0.7537 | 1.0000 |   0.8798 | 0.9774 |    1.360 |
| HNSW-D    | ef=40                |   0.7686 | 1.0000 |   0.8862 | 0.9790 |    1.325 |
| `ivfflat` | lists=265, probes=1  |   0.8783 | 0.9992 |   0.8902 | 0.9784 |    1.917 |
| `ivfflat` | lists=265, probes=2  |   0.9776 | 1.0000 |   0.8902 | 0.9795 |    1.548 |
| `ivfflat` | lists=265, probes=4  |   0.9984 | 1.0000 |   0.8915 | 0.9797 |    1.870 |
| `ivfflat` | lists=265, probes=8  |   1.0000 | 1.0000 |   0.8915 | 0.9796 |    3.108 |
| `ivfflat` | lists=265, probes=32 |   1.0000 | 1.0000 |   0.8915 | 0.9796 |    6.424 |

Nguồn: `results/fraud.csv`, gồm 24 dòng đo.

**B3a. Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện:**

Có hai trường hợp ghi nhận `fill < 1`:

- HNSW với `ef_search=5`: fill dao động từ 0.5004 đến 0.5007, tức trung bình chỉ trả về khoảng 5/10 hàng xóm. Nguyên nhân là kích thước tập ứng viên tìm kiếm nhỏ hơn số hàng xóm yêu cầu (`ef_search < k=10`).
- IVFFlat với `probes=1`: fill = 0.9992. Khi chỉ khảo sát một phân cụm, một số truy vấn có thể không tìm đủ 10 ứng viên hợp lệ trong vùng được khảo sát.

HNSW với `ef_search=5` vẫn hoàn thành truy vấn mà không phát sinh exception. Đây là hiện tượng suy giảm chất lượng kết quả âm thầm, có thể không được phát hiện nếu chỉ giám sát error rate và latency.

Trong production, cần giám sát:

- `fill_rate = returned_count / k`: tỷ lệ số hàng xóm thực tế so với số lượng yêu cầu.
- `underfilled_query_rate`: tỷ lệ truy vấn trả về ít hơn k hàng xóm.

Cần cảnh báo khi các metric này suy giảm hoặc vượt ngưỡng cho phép đối với các truy vấn có đủ dữ liệu hợp lệ. Đồng thời, có thể áp dụng điều kiện `ef_search ≥ k` để tránh trường hợp thiếu kết quả do cấu hình HNSW không phù hợp.

Nguồn: `results/fraud.csv`.

**B3b. Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế:**

Lấy exact search làm baseline: recall = 1.0000, catch@1% = 0.8915 và AUC = 0.9796.

(i) Với `ef_search=5`:

| Cấu hình | Giảm recall (điểm %) | Giảm catch@1% (điểm %) | Giảm AUC (điểm %) |
| -------- | -------------------: | ---------------------: | ----------------: |
| HNSW-A   |                51.70 |                   2.10 |              1.32 |
| HNSW-B   |                52.33 |                   2.56 |              1.78 |
| HNSW-C   |                55.14 |                   4.04 |              2.36 |
| HNSW-D   |                58.63 |                   3.91 |              1.87 |

Recall giảm từ 51.70 đến 58.63 điểm phần trăm, nhưng catch@1% chỉ giảm từ 2.10 đến 4.04 điểm phần trăm. AUC cũng giảm ít hơn đáng kể so với recall.

(ii) Với `m=4`, `ef_construction=16`, lần build thứ hai:

| ef_search | recall | catch@1% | Giảm recall (điểm %) | Giảm catch@1% (điểm %) |
| --------: | -----: | -------: | -------------------: | ---------------------: |
|        10 | 0.7381 |   0.8690 |                26.19 |                   2.25 |
|        20 | 0.7537 |   0.8798 |                24.63 |                   1.17 |
|        40 | 0.7686 |   0.8862 |                23.14 |                   0.53 |

Đặc biệt, tại `ef_search=40`, recall chỉ đạt 0.7686 nhưng catch@1% đạt 0.8862 và AUC đạt 0.9790, gần sát exact search (0.8915 và 0.9796).

Việc giảm m làm đồ thị HNSW thưa hơn, còn giảm ef_construction hạn chế số ứng viên được xem xét khi xây dựng đồ thị. Điều này có thể làm giảm khả năng tìm được chính xác các hàng xóm gần nhất, nhưng đồng thời giảm chi phí xây dựng và dung lượng index.

Trong thực nghiệm, HNSW m=4 có dung lượng index 13.0 MB so với 22.9 MB của HNSW m=16, tương đương giảm 43.2%. Thời gian build cũng giảm từ 8.9–9.65 s xuống 1.57–2.0 s.

Recall đo mức độ trùng khớp với tập hàng xóm chính xác. Tuy nhiên, các hàng xóm thay thế vẫn có thể mang đặc trưng hoặc tín hiệu gian lận tương tự, giúp duy trì khả năng phân biệt giao dịch gian lận và giao dịch bình thường. Đây là một cơ chế hợp lý giải thích vì sao recall giảm mạnh nhưng catch@1% và AUC chỉ giảm nhẹ.

SLO trên recall tập trung vào chất lượng truy xuất, trong khi SLO trên catch@FPR tập trung vào hiệu quả nghiệp vụ tại một tỷ lệ dương tính giả xác định. Vì vậy, recall cao không đồng nghĩa tuyệt đối với hiệu quả phát hiện gian lận cao, và recall thấp hơn cũng không nhất thiết làm hiệu quả nghiệp vụ suy giảm tương ứng.

Trong production, nên đánh giá đồng thời recall, fill, catch@1%, AUC và latency, thay vì tối ưu duy nhất một metric.

Nguồn: `results/fraud.csv`.

**B3c. Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch:**

Exact search trên PaySim đạt recall = 1.0000, fill = 1.0000, catch@1% = 0.8915, AUC = 0.9796 và p99 = 22.742 ms.

So sánh với một số điểm ANN tiêu biểu:

| Cấu hình          | recall | catch@1% |    AUC | p99 (ms) | Tỷ lệ p99 so với exact |
| ----------------- | -----: | -------: | -----: | -------: | ---------------------: |
| Exact             | 1.0000 |   0.8915 | 0.9796 |   22.742 |                  1.00× |
| HNSW-A, ef=100    | 0.9790 |   0.8902 | 0.9792 |    2.100 |                 10.83× |
| HNSW-D, ef=40     | 0.7686 |   0.8862 | 0.9790 |    1.325 |                 17.16× |
| IVFFlat, probes=2 | 0.9776 |   0.8902 | 0.9795 |    1.548 |                 14.69× |
| IVFFlat, probes=4 | 0.9984 |   0.8915 | 0.9797 |    1.870 |                 12.16× |
| IVFFlat, probes=8 | 1.0000 |   0.8915 | 0.9796 |    3.108 |                  7.32× |

Nguồn: `results/fraud.csv`.

IVFFlat với `lists=265`, `probes=4` là một điểm cân bằng tốt trong benchmark này:

- Recall = 0.9984, gần bằng exact.
- Fill = 1.0000, trả về đủ số hàng xóm.
- Catch@1% = 0.8915, bằng exact.
- AUC = 0.9797, gần tương đương exact.
- p99 = 1.870 ms, giảm khoảng 91.8% so với exact.
- Thời gian build chỉ 0.43 s và dung lượng index 5.1 MB.

Chênh lệch AUC 0.0001 không đủ để kết luận ANN có chất lượng phát hiện gian lận cao hơn exact.

Với quy mô 100 triệu giao dịch, exact search có độ phức tạp O(N × d), do phải tính khoảng cách với toàn bộ N vector có d chiều.

Giả sử mỗi giao dịch tương ứng với một vector, giữ nguyên số chiều và điều kiện xử lý, ngoại suy tuyến tính từ PaySim (70 119 vector):

p99 ≈ 22.742 × (100 000 000 / 70 119)

≈ 32 433 ms ≈ 32.4 giây.

Mức độ trễ này cao gấp khoảng 1297 lần ngân sách tra vector 25 ms.

Ngoài ra, chỉ riêng dữ liệu vector float32 với 10 chiều tại quy mô 100 triệu giao dịch đã cần:

100 000 000 × 10 × 4 byte = 4 GB.

Con số này chưa bao gồm metadata, cấu trúc index và chi phí lưu trữ của cơ sở dữ liệu.

Do đó, ở quy mô 100 triệu giao dịch, ANN hoặc các kỹ thuật thu hẹp không gian tìm kiếm là cần thiết để đáp ứng SLO trong điều kiện tài nguyên tương đương. HNSW sử dụng đồ thị để giới hạn quá trình tìm kiếm, còn IVFFlat chỉ khảo sát một số phân cụm có khả năng chứa hàng xóm gần nhất.

Đổi lại, cần cân bằng giữa recall, catch@1%, latency, RAM, dung lượng index, thời gian build và khả năng cập nhật dữ liệu.

Kết quả 32.4 giây là ngoại suy lý thuyết, không phải kết quả benchmark thực tế trên 100 triệu giao dịch. Cấu hình ANN tốt nhất tại PaySim cũng chưa chắc là cấu hình tối ưu ở quy mô lớn hơn.

**B3d. Độ trôi theo tuần và liên hệ với luật độ tươi:**

Tỷ lệ giao dịch gian lận theo tuần trong PaySim:

| Tuần | fraud_rate | Tỷ lệ gian lận |
| ---: | ---------: | -------------: |
|    0 |    0.00225 |         0.225% |
|    1 |    0.00149 |         0.149% |
|    2 |    0.00335 |         0.335% |
|    3 |    0.01881 |         1.881% |
|    4 |    0.02815 |         2.815% |

Nguồn: `data/paysim/paysim-stats.json`, trường `fraud_rate_by_week`.

Tỷ lệ gian lận không ổn định theo thời gian:

- Từ tuần 0 đến tuần 4, tỷ lệ gian lận tăng từ 0.225% lên 2.815%, tương đương tăng 2.590 điểm phần trăm và gấp khoảng 12.51 lần.
- Từ tuần 2 đến tuần 3, tỷ lệ gian lận tăng khoảng 5.61 lần.
- Tuần 4 có tỷ lệ gian lận cao gấp khoảng 18.89 lần tuần 1.

Kết quả cho thấy sự thay đổi đáng kể về phân phối nhãn gian lận theo thời gian (label distribution drift). Tuy nhiên, chỉ từ tỷ lệ gian lận theo tuần chưa thể khẳng định có concept drift hoặc chất lượng phát hiện gian lận đã suy giảm.

Nếu index không được cập nhật kịp thời, các mẫu giao dịch mới có thể chưa xuất hiện trong tập hàng xóm, khiến hệ thống thiếu thông tin về những hành vi gian lận gần đây. Khi đó, recall so với exact search trên cùng một index cũ vẫn có thể cao, nhưng hiệu quả nghiệp vụ trên các giao dịch mới có nguy cơ suy giảm.

Điều này cho thấy sự cần thiết của luật độ tươi: dữ liệu mới phải được đưa vào index trong thời hạn cho phép, đồng thời cần giám sát độ trễ từ khi dữ liệu phát sinh đến khi có thể được truy xuất (`index freshness lag`).

Trong production, cần:

- Cập nhật dữ liệu vào index thường xuyên thay vì chỉ sử dụng một index tĩnh.
- Theo dõi freshness lag, fraud rate, recall, catch@1%, AUC và p99 theo thời gian.
- Đánh giá lại chất lượng truy xuất và phát hiện gian lận khi phân phối dữ liệu thay đổi đáng kể.
- Rebuild index hoặc điều chỉnh cấu hình khi việc cập nhật thông thường không còn duy trì được chất lượng yêu cầu.

Như vậy, hệ thống không chỉ cần đáp ứng SLO về độ trễ và chất lượng truy xuất mà còn phải bảo đảm dữ liệu đủ mới để phản ánh tình hình gian lận hiện tại. Benchmark recall cao trên dữ liệu lịch sử không thể thay thế cho việc kiểm soát độ tươi trong production.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

Điều kiện benchmark: 180 000 dòng, k=10, ef_search=40.

| chi nhánh (tỉ lệ) | chế độ              | fill | recall |    p99 (ms) | `foreign_rows` | `plan`                     |
| ----------------- | ------------------- | ---: | -----: | ----------: | -------------: | -------------------------- |
| 1 (9.781%)        | `post-filter`       | 0.39 | 0.3717 |        2.67 |              0 | HNSW index scan            |
| 1 (9.781%)        | `rls`               | 0.39 | 0.3717 |        4.96 |              0 | HNSW index scan            |
| 1 (9.781%)        | `iterative-strict`  | 1.00 | 0.9050 |        6.52 |              0 | HNSW index scan            |
| 1 (9.781%)        | `rls-iterative`     | 1.00 | 0.9050 |        8.83 |              0 | HNSW index scan            |
| 1 (9.781%)        | `iterative-relaxed` | 1.00 | 0.9137 |        3.28 |              0 | HNSW index scan            |
| 1 (9.781%)        | `exact-btree`       | 1.00 | 1.0000 |       16.84 |              0 | Btree bitmap + sort        |
| 1 (9.781%)        | `qdrant`            | 1.00 | 0.9967 |        4.49 |              0 | Filtered HNSW              |
| 18 (1.036%)       | `post-filter`       | 0.04 | 0.0427 |        1.86 |              0 | HNSW index scan            |
| 18 (1.036%)       | `rls`               | 0.04 | 0.0427 |        4.53 |              0 | HNSW index scan            |
| 18 (1.036%)       | `iterative-strict`  | 1.00 | 0.8770 |       33.42 |              0 | HNSW index scan            |
| 18 (1.036%)       | `rls-iterative`     | 1.00 | 0.8770 |       32.36 |              0 | HNSW index scan            |
| 18 (1.036%)       | `iterative-relaxed` | 1.00 | 0.9270 |        7.20 |              0 | HNSW index scan            |
| 18 (1.036%)       | `exact-btree`       | 1.00 | 1.0000 |        4.45 |              0 | Btree bitmap + sort        |
| 18 (1.036%)       | `qdrant`            | 1.00 | 1.0000 |        3.83 |              0 | Payload-index scan (exact) |
| 95 (0.199%)       | `post-filter`       | 1.00 | 1.0000 | 1.74–6.17\* |              0 | Btree bitmap + sort        |
| 95 (0.199%)       | `rls`               | 1.00 | 1.0000 | 1.74–6.17\* |              0 | Btree bitmap + sort        |
| 95 (0.199%)       | `iterative-strict`  | 1.00 | 1.0000 | 1.74–6.17\* |              0 | Btree bitmap + sort        |
| 95 (0.199%)       | `rls-iterative`     | 1.00 | 1.0000 | 1.74–6.17\* |              0 | Btree bitmap + sort        |
| 95 (0.199%)       | `iterative-relaxed` | 1.00 | 1.0000 | 1.74–6.17\* |              0 | Btree bitmap + sort        |
| 95 (0.199%)       | `exact-btree`       | 1.00 | 1.0000 | 1.74–6.17\* |              0 | Btree bitmap + sort        |
| 95 (0.199%)       | `qdrant`            | 1.00 | 1.0000 |        3.47 |              0 | Payload-index scan (exact) |

Nguồn: `results/branch.csv`.

(\*) Khoảng p99 chung của sáu chế độ Postgres tại chi nhánh 95, không phải giá trị riêng của từng chế độ.

**C1. Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ:**

Giả sử các ứng viên do HNSW trả về có phân phối chi nhánh tương đối đồng đều theo tỷ lệ dữ liệu, số hàng xóm hợp lệ kỳ vọng sau post-filter được ước lượng:

Số ứng viên hợp lệ ≈ ef_search × tỷ lệ chi nhánh.

Fill kỳ vọng ≈ min(1, ef_search × tỷ lệ chi nhánh / k).

Với ef_search=40 và k=10:

| Chi nhánh |  Tỷ lệ | Số ứng viên hợp lệ kỳ vọng | Fill kỳ vọng | Fill thực nghiệm (`post-filter`, `rls`) |
| --------- | -----: | -------------------------: | -----------: | --------------------------------------: |
| 1         | 9.781% |                     3.9124 |      0.39124 |                                    0.39 |
| 18        | 1.036% |                     0.4144 |      0.04144 |                                    0.04 |
| 95        | 0.199% |                     0.0796 |      0.00796 |                                    1.00 |

Nguồn số liệu thực nghiệm: `results/branch.csv`.

Tại chi nhánh 1 và 18, fill thực nghiệm gần như trùng với fill kỳ vọng. Điều này phù hợp với cơ chế post-filter: HNSW tìm kiếm ứng viên trên tập dữ liệu lớn trước, sau đó mới loại bỏ các dòng không thuộc chi nhánh được phép truy cập.

Chi nhánh càng nhỏ thì xác suất một ứng viên thuộc đúng chi nhánh càng thấp, dẫn đến thiếu kết quả mặc dù cơ sở dữ liệu vẫn có đủ hàng xóm hợp lệ.

Riêng chi nhánh 95, fill thực nghiệm bằng 1.00 thay vì khoảng 0.008 vì planner đã chuyển sang `btree bitmap + sort`. Công thức trên chỉ áp dụng cho trường hợp HNSW post-filter, không áp dụng cho exact search trên tập dữ liệu đã được lọc trước.

Tất cả chế độ trong benchmark đều có `foreign_rows=0`, nhưng tại chi nhánh 18, `post-filter` và `rls` chỉ đạt fill=0.04 và recall=0.0427.

Như vậy, kiểm thử "0 dòng lạ" chỉ xác nhận kết quả không chứa dữ liệu ngoài chi nhánh trong các trường hợp được kiểm thử. Nó không bảo đảm hệ thống trả về đủ hàng xóm, tìm được đúng hàng xóm gần nhất hoặc duy trì hiệu quả nghiệp vụ. Kết quả rỗng cũng có thể vượt qua kiểm thử này.

Do đó, cần kiểm thử đồng thời:

- Bảo mật: `foreign_rows=0`.
- Tính đầy đủ: fill đạt 1.00 khi có đủ dữ liệu hợp lệ.
- Chất lượng truy xuất: recall đạt ngưỡng yêu cầu.
- Hiệu năng: p99 không vượt ngân sách 25 ms.

**C2. Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh:**

Tại chi nhánh 95, chỉ có 358 dòng, tương đương 0.199% tổng dữ liệu. Cả sáu chế độ Postgres đều sử dụng `btree bitmap + sort` thay vì HNSW index scan.

Planner lựa chọn lọc trước bằng B-tree, sau đó tính khoảng cách và sắp xếp trên tập dữ liệu nhỏ. Cách này tránh phải duyệt đồ thị HNSW trên toàn bộ tập 180 000 dòng rồi loại bỏ phần lớn ứng viên.

Kết quả exact search tại chi nhánh 95 đạt fill=1.00, recall=1.0000 và p99 nằm trong khoảng 1.74–6.17 ms.

Tuy nhiên, tại chi nhánh 1 với 17 605 dòng (9.781%), chi phí exact search tăng đáng kể:

| Chế độ              | fill | recall | p99 (ms) |
| ------------------- | ---: | -----: | -------: |
| `exact-btree`       | 1.00 | 1.0000 |    16.84 |
| `iterative-strict`  | 1.00 | 0.9050 |     6.52 |
| `iterative-relaxed` | 1.00 | 0.9137 |     3.28 |
| `qdrant`            | 1.00 | 0.9967 |     4.49 |

Nguồn: `results/branch.csv`.

Exact-btree tại chi nhánh 1 có p99 cao gấp khoảng 5.13 lần iterative-relaxed và 3.75 lần Qdrant. Tuy vẫn đáp ứng ngân sách 25 ms trong benchmark hiện tại, chi phí tính khoảng cách trên toàn bộ tập dữ liệu của chi nhánh sẽ tăng khi số lượng vector tăng.

Đáng chú ý, tại chi nhánh 18 với 1 864 dòng, exact-btree chỉ có p99=4.45 ms, trong khi iterative-strict đạt 33.42 ms và rls-iterative đạt 32.36 ms, đều vượt ngân sách 25 ms.

Luật chọn đường truy vấn đề xuất dựa trên kết quả thực nghiệm:

| Kích thước chi nhánh                 | Đường truy vấn ưu tiên               | Lý do                                                          |
| ------------------------------------ | ------------------------------------ | -------------------------------------------------------------- |
| Rất nhỏ, khoảng vài trăm dòng        | Exact-btree                          | Recall tuyệt đối, chi phí tính khoảng cách thấp.               |
| Nhỏ, khoảng 1 000–2 000 dòng         | Exact-btree hoặc payload-index exact | Tránh chi phí duyệt nhiều ứng viên HNSW không thuộc chi nhánh. |
| Lớn hơn, khoảng hàng chục nghìn dòng | Iterative-relaxed hoặc filtered HNSW | Giảm độ trễ và số vector cần kiểm tra.                         |

Qdrant cũng thể hiện cơ chế lựa chọn tương tự: với ngưỡng full scan tương đương khoảng 2 560 vector, chi nhánh 18 và 95 sử dụng payload-index scan (exact), trong khi chi nhánh 1 sử dụng filtered HNSW.

Các ngưỡng trên là đề xuất dựa trên ba kích thước chi nhánh đã benchmark, không phải ngưỡng cố định áp dụng cho mọi hệ thống. Khi triển khai thực tế, cần xét số vector tuyệt đối, số chiều, độ chọn lọc của bộ lọc, mức tải, recall và p99 thay vì chỉ dựa vào tỷ lệ chi nhánh.

**C3. `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài:**

Iterative scan khắc phục hạn chế của post-filter bằng cách tiếp tục mở rộng quá trình tìm kiếm khi số hàng xóm hợp lệ sau lọc chưa đủ k, trong giới hạn tài nguyên và cấu hình scan.

| Chi nhánh | Chế độ              | fill | recall | p99 (ms) |
| --------- | ------------------- | ---: | -----: | -------: |
| 1         | `iterative-strict`  | 1.00 | 0.9050 |     6.52 |
| 1         | `iterative-relaxed` | 1.00 | 0.9137 |     3.28 |
| 18        | `iterative-strict`  | 1.00 | 0.8770 |    33.42 |
| 18        | `iterative-relaxed` | 1.00 | 0.9270 |     7.20 |

Nguồn: `results/branch.csv`.

Tại chi nhánh 1:

- Iterative-relaxed giảm p99 khoảng 49.7% so với iterative-strict.
- Recall tăng từ 0.9050 lên 0.9137, tương đương 0.87 điểm phần trăm.

Tại chi nhánh 18:

- Iterative-relaxed giảm p99 khoảng 78.5%, từ 33.42 ms xuống 7.20 ms.
- Recall tăng từ 0.8770 lên 0.9270, tương đương 5 điểm phần trăm.
- Iterative-strict vượt ngân sách 25 ms, trong khi iterative-relaxed vẫn đáp ứng.

Iterative-strict duy trì thứ tự khoảng cách chính xác của các kết quả được trả về trong quá trình iterative scan. Ràng buộc này có thể hạn chế sự linh hoạt trong quá trình tìm kiếm.

Iterative-relaxed cho phép kết quả trả về lệch nhẹ khỏi thứ tự khoảng cách, tạo điều kiện để quá trình tìm kiếm linh hoạt hơn và có thể cải thiện recall hoặc latency.

Tuy nhiên, với relaxed ordering, các hàng xóm trả về không được bảo đảm đã sắp xếp chính xác theo khoảng cách. Vì vậy, cần sắp xếp lại tập kết quả ở bên ngoài, chẳng hạn sử dụng materialized CTE và `ORDER BY distance` trong truy vấn ngoài.

Bước này giúp bảo đảm các hàng xóm được sắp xếp đúng thứ tự trước khi đưa vào logic đánh giá rủi ro, đặc biệt nếu logic nghiệp vụ sử dụng trọng số theo khoảng cách hoặc thứ hạng.

Việc sắp xếp lại chỉ bảo đảm thứ tự của các ứng viên đã tìm được, không biến ANN thành exact search và không khôi phục các hàng xóm đã bị bỏ sót.

Từ kết quả thực nghiệm, iterative-relaxed là lựa chọn phù hợp hơn iterative-strict tại hai chi nhánh sử dụng HNSW trong benchmark này. Tuy nhiên, iterative scan không thay thế cơ chế RLS; quyền truy cập dữ liệu vẫn phải được bảo đảm độc lập.

**C4. Kết quả `leak` (`results/leak-*.json`):**

| Phép thử                                                    | Số dòng thấy | Dòng chi nhánh khác | Ý nghĩa                                                                            |
| ----------------------------------------------------------- | -----------: | ------------------: | ---------------------------------------------------------------------------------- |
| `analyst + SET LOCAL branch`                                |        1 864 |                   0 | Đường truy cập an toàn, chỉ thấy dữ liệu chi nhánh được cấp quyền.                 |
| `analyst`, quên đặt branch                                  |            0 |                   0 | Fail-closed: thiếu ngữ cảnh chi nhánh thì không trả dữ liệu.                       |
| Pool: request trước dùng `SET`, request sau quên đặt branch |       17 605 |              17 605 | Ngữ cảnh chi nhánh tồn tại trên connection, gây rò rỉ chéo chi nhánh.              |
| View của superuser (`security_invoker=false`)               |      180 000 |             178 136 | View sử dụng quyền owner có khả năng bỏ qua RLS.                                   |
| View `security_invoker=true`                                |        1 864 |                   0 | View sử dụng quyền người gọi và áp dụng RLS tương ứng.                             |
| Hàm `SECURITY DEFINER` (top-k)                              |           10 |                   8 | Hàm chạy bằng quyền owner có khả năng bỏ qua RLS, trả về hàng xóm ngoài chi nhánh. |
| Hàm `SECURITY INVOKER` (top-k)                              |            2 |                   0 | Hàm sử dụng quyền người gọi, không trả về dữ liệu ngoài chi nhánh.                 |
| Role `BYPASSRLS` (`etl_job`)                                |      180 000 |             178 136 | Quyền bỏ qua RLS phục vụ ETL, cần được kiểm soát và audit riêng.                   |

Nguồn: `results/leak-20261207-170541.json`.

Kết quả cho thấy việc kích hoạt RLS trên bảng không tự động bảo đảm mọi đường truy cập đều an toàn. Ngữ cảnh session, quyền owner của view và function, hoặc role đặc quyền đều có thể làm mất tính cô lập dữ liệu giữa các chi nhánh.

**Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở `docs/GUIDE.md` mục 2.4:**

**1. Connection pool và ngữ cảnh session**

Hiện tượng: Request trước sử dụng `SET` ở phạm vi session, khiến giá trị branch tồn tại trên connection khi connection được tái sử dụng. Request sau thiếu ngữ cảnh mới vẫn có thể truy cập dữ liệu của chi nhánh trước đó.

Kết quả: 17 605 dòng được trả về và toàn bộ đều thuộc chi nhánh khác.

Cách sửa:

- Sử dụng `SET LOCAL` trong transaction riêng của từng request.
- Xác thực quyền truy cập chi nhánh trước khi thiết lập ngữ cảnh.
- Không sử dụng `SET` ở phạm vi session để lưu ngữ cảnh phân quyền của request.
- Bảo đảm transaction được commit hoặc rollback trước khi trả connection về pool.
- Khi thiếu ngữ cảnh hợp lệ, hệ thống phải fail-closed.

Kiểm thử CI: Tái sử dụng cùng một connection cho hai request thuộc hai chi nhánh khác nhau. Request thứ hai không thiết lập branch phải trả về 0 dòng. Khi thiết lập branch mới hợp lệ, kết quả chỉ được chứa dữ liệu thuộc chi nhánh mới và `foreign_rows=0`. Kiểm thử cả trường hợp commit và rollback.

**2. View sử dụng quyền owner**

Hiện tượng: View có `security_invoker=false` và owner là superuser sử dụng quyền truy cập của owner đối với bảng bên dưới, dẫn đến bỏ qua RLS.

Kết quả: Trả về 180 000 dòng, trong đó 178 136 dòng thuộc chi nhánh khác.

Cách sửa:

- Thiết lập `security_invoker=true` cho các view phục vụ truy cập dữ liệu theo chi nhánh.
- Kiểm soát quyền của owner và người gọi.
- Không để các view có khả năng bỏ qua RLS được truy cập bởi role nghiệp vụ thông thường.

Kiểm thử CI: Truy vấn view bằng role `analyst` với ngữ cảnh chi nhánh 18. Kết quả phải chỉ chứa 1 864 dòng thuộc chi nhánh 18 và `foreign_rows=0`. Kiểm tra metadata của các view để phát hiện cấu hình không phù hợp.

**3. Hàm `SECURITY DEFINER`**

Hiện tượng: Hàm chạy bằng quyền của owner. Nếu owner có khả năng bỏ qua RLS thì truy vấn top-k bên trong hàm có thể tìm kiếm trên dữ liệu của toàn ngân hàng.

Kết quả: Hàm trả về 10 hàng xóm, trong đó có 8 hàng xóm thuộc chi nhánh khác.

Cách sửa:

- Sử dụng `SECURITY INVOKER` cho các hàm tìm kiếm phục vụ người dùng thông thường.
- Hạn chế quyền thực thi đối với các hàm `SECURITY DEFINER` thực sự cần thiết.
- Audit owner, quyền thực thi, phạm vi truy cập và các hàm có khả năng bỏ qua RLS.

Kiểm thử CI: Gọi hàm top-k bằng role `analyst` với ngữ cảnh chi nhánh 18, kiểm tra `foreign_rows=0`. Đồng thời kiểm tra riêng fill và recall để bảo đảm việc sửa rò rỉ không che giấu vấn đề thiếu kết quả.

Kết quả thực nghiệm sau khi chuyển sang `SECURITY INVOKER` là 2 dòng, không có dòng lạ. Điều này xác nhận cải thiện về tính cô lập dữ liệu nhưng chưa bảo đảm tính đầy đủ của top-k vì fill chỉ đạt 2/10=0.20.

**4. Role có quyền `BYPASSRLS`**

Hiện tượng: Role `etl_job` có quyền bỏ qua RLS nên có thể đọc dữ liệu của toàn bộ chi nhánh.

Kết quả: Trả về 180 000 dòng, trong đó 178 136 dòng nằm ngoài chi nhánh 18.

Đây là hành vi đúng thiết kế đối với role ETL được cấp đặc quyền, nhưng sẽ trở thành rủi ro bảo mật nếu role này được sử dụng trong luồng truy vấn nghiệp vụ thông thường.

Cách sửa:

- Tách biệt role ETL và role ứng dụng.
- Chỉ cấp `BYPASSRLS` cho những role đặc quyền thực sự cần thiết.
- Không để role ứng dụng có khả năng kế thừa hoặc chuyển sang role đặc quyền trái phép.
- Quản lý danh sách role được phép bypass và ghi audit các hoạt động đặc quyền.
- Kiểm tra cả superuser và table owner có khả năng bỏ qua RLS.

Kiểm thử CI: Kiểm tra metadata role và quan hệ cấp quyền để bảo đảm các role ứng dụng không có `BYPASSRLS`, không phải superuser và không thể chuyển sang role đặc quyền trái phép. Role `etl_job` phải nằm trong allowlist được phê duyệt. Kiểm thử xác nhận role nghiệp vụ không truy cập được dữ liệu ngoài chi nhánh, trong khi role ETL chỉ được sử dụng theo đúng phạm vi thiết kế.

Tiêu chí CI chung:

- Các đường truy cập nghiệp vụ hợp lệ phải có `foreign_rows=0`.
- Thiếu ngữ cảnh phân quyền phải fail-closed.
- Không được tái sử dụng ngữ cảnh phân quyền từ request trước.
- Các view, function và role đặc quyền phải được kiểm tra cấu hình.
- Kiểm thử tính cô lập dữ liệu phải độc lập với kiểm thử fill, recall và latency.

**C5. Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó:**

Khác với PostgreSQL sử dụng RLS, việc lọc dữ liệu theo `branch_id` trong Qdrant cần được bảo đảm tại lớp truy cập ứng dụng hoặc gateway nếu sử dụng cơ chế payload filter thông thường.

Cơ chế đề xuất:

- Xác thực danh tính người dùng và xác định danh sách chi nhánh được phép truy cập từ ngữ cảnh phân quyền đáng tin cậy.
- Gateway hoặc lớp truy cập dữ liệu bắt buộc thêm điều kiện `branch_id` vào mọi truy vấn vector liên quan.
- Điều kiện phân quyền phải được kết hợp bằng AND (`must`) với các điều kiện tìm kiếm khác, không cho phép client ghi đè hoặc loại bỏ.
- Từ chối truy vấn khi thiếu ngữ cảnh chi nhánh hoặc người dùng không có quyền truy cập.
- Tạo payload index cho `branch_id` để hỗ trợ lọc hiệu quả.
- Không cho phép người dùng nghiệp vụ truy cập trực tiếp Qdrant bằng credential có quyền truy vấn toàn collection.

Cơ chế bắt buộc filter phải được áp dụng nhất quán cho các đường đọc dữ liệu có liên quan, không chỉ vector search mà còn retrieve, scroll và các API khác có khả năng trả dữ liệu. Với những thao tác không hỗ trợ filter trực tiếp, cần kiểm tra quyền trên từng đối tượng hoặc không công khai thao tác đó cho người dùng.

Kết quả Qdrant trong benchmark:

| Chi nhánh | Số dòng hợp lệ | fill | recall | p99 (ms) | foreign_rows | Đường truy vấn      |
| --------- | -------------: | ---: | -----: | -------: | -----------: | ------------------- |
| 1         |         17 605 | 1.00 | 0.9967 |     4.49 |            0 | Filtered HNSW       |
| 18        |          1 864 | 1.00 | 1.0000 |     3.83 |            0 | Payload-index exact |
| 95        |            358 | 1.00 | 1.0000 |     3.47 |            0 | Payload-index exact |

Nguồn: `results/branch.csv`.

Qdrant sử dụng thông tin về payload filter và số lượng vector phù hợp để lựa chọn chiến lược tìm kiếm:

- Chi nhánh 1 có 17 605 vector, lớn hơn ngưỡng full scan tương đương khoảng 2 560 vector, nên sử dụng filtered HNSW.
- Chi nhánh 18 và 95 có số vector thấp hơn ngưỡng này, nên thực hiện exact search trên tập dữ liệu đã được lọc bằng payload index.

Cả ba chi nhánh đều đạt fill=1.00, recall từ 0.9967 đến 1.0000, p99 dưới 5 ms và không có dòng dữ liệu ngoài chi nhánh trong benchmark.

Cái giá của cơ chế này:

- Chi phí lưu trữ, bộ nhớ và cập nhật payload index.
- Chi phí xử lý điều kiện lọc và duy trì thông tin phân quyền.
- Tăng độ phức tạp của gateway hoặc lớp truy cập dữ liệu.
- Phải bảo đảm mọi đường truy cập đều áp dụng chính sách phân quyền, tránh trường hợp quên filter hoặc truy cập trực tiếp bỏ qua gateway.
- Cần thêm kiểm thử bảo mật, kiểm soát credential và audit các thao tác truy cập dữ liệu.

Kiểm thử CI cần bao gồm trường hợp thiếu filter, giả mạo branch_id, yêu cầu truy cập chi nhánh không được cấp quyền, filter kết hợp sai logic và các đường truy cập có khả năng bỏ qua gateway. Kết quả hợp lệ phải có `foreign_rows=0`, đồng thời duy trì fill và recall theo yêu cầu.

Như vậy, Qdrant đạt hiệu năng tìm kiếm có lọc tốt trong benchmark này, nhưng kết quả `foreign_rows=0` chỉ xác nhận bộ lọc hoạt động đúng trong các truy vấn đã kiểm thử, không tự chứng minh toàn bộ cơ chế phân quyền an toàn. Khi sử dụng payload filter thông thường, lớp ứng dụng hoặc gateway phải chịu trách nhiệm bắt buộc chính sách cô lập dữ liệu giữa các chi nhánh.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng:

| team        | engine    | opt  | set     |    QPS | p99 (ms) | recall | ghosts | errors | slo_met |
| ----------- | --------- | ---- | ------- | -----: | -------: | -----: | -----: | -----: | ------- |
| 2A202603746 | `qd-int8` | `""` | `ef=48` | 2249.2 |    16.36 | 0.9339 |      0 |      0 | True    |

Nguồn: `results/leaderboard.csv`, `results/race-2A202603746-qd-int8-20261207-174100.json`.

`insert_lag_p99_s`: 0.107 s · `erasure_lag_p99_s`: 0.097 s · `write_ratio`: 0.996 (99.6%).

Đạt toàn bộ 6 điều kiện SLO tại lượt race thứ hai, với score = 2249.2 QPS. Cấu hình tương ứng đã được lưu trong `submission/race-config.json`.

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. Từ A3, khi concurrency tăng từ 8 lên 16, QPS giảm từ 1960.7 xuống 1931.0 trong khi p99 tăng từ 12.82 lên 28.89 ms và CPU tiến sát 4 lõi, nên tôi ưu tiên cấu hình có độ dự phòng CPU tốt để tránh bão hòa trong giờ cao điểm (`results/ramp.csv`).
2. Từ B1–B2, `qd-int8` `ef=32` đạt recall=0.9027 và 2705.1 QPS, nhưng recall quá sát ngưỡng 0.90, còn ba lần chạy `ef=64` có QPS dao động khoảng 16%, nên tôi chọn mức trung gian `ef=48` thay vì tối ưu theo một kết quả QPS đơn lẻ (`results/sweep.csv`).
3. Từ B3, IVFFlat với `probes=4` đạt recall=0.9984 và catch@1%=0.8915 bằng exact search, trong khi tỷ lệ gian lận tăng từ 0.225% ở tuần 0 lên 2.815% ở tuần 4, cho thấy cần cân bằng chất lượng truy xuất với hiệu quả nghiệp vụ và độ tươi dữ liệu thay vì chỉ tối đa hóa recall (`results/fraud.csv`, `data/paysim/paysim-stats.json`).
4. Từ Phần C, Qdrant đạt fill=1.00, recall=1.0000 và p99=3.83 ms tại chi nhánh chiếm 1.036% dữ liệu, trong khi Postgres post-filter chỉ đạt fill=0.04 và iterative-strict có p99=33.42 ms, cho thấy lợi thế của cơ chế tìm kiếm thích ứng với bộ lọc chi nhánh (`results/branch.csv`).
5. Từ điểm bão hòa CPU tại A3 và kết quả dượt churn, `qd-int8` `ef=48` đạt 1924.3 QPS, p99=8.97 ms, recall=0.9370 và chỉ sử dụng 2.90/4 lõi CPU, còn `pg-halfvec` sử dụng 3.85/4 lõi dù QPS chỉ cao hơn khoảng 3.6%, nên `qd-int8` `ef=48` có độ dự phòng tài nguyên tốt hơn khi tăng concurrency lên 16.

Lượt race đầu tiên đạt 2066.7 QPS nhưng không đạt SLO do 16 lỗi khởi động client. Lượt thứ hai giữ nguyên cấu hình, đạt 2249.2 QPS, không có lỗi và đáp ứng toàn bộ SLO. Tôi giữ nguyên kết quả của cả hai lượt và không sử dụng lượt race thứ ba vì cấu hình hiện tại đã đạt sự cân bằng phù hợp giữa throughput, latency, recall và độ tươi dữ liệu.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): Kết hợp PostgreSQL và Qdrant. PostgreSQL là nguồn dữ liệu nghiệp vụ và phân quyền chính; Qdrant sử dụng `qd-int8` `ef=48` làm lớp truy xuất vector phục vụ phê duyệt giao dịch.

1. **Số đo:** Race đạt 2249.2 QPS, p99=16.36 ms, recall=0.9339 và đủ 6 SLO (`results/leaderboard.csv`). Trên PaySim, IVFFlat `probes=4` đạt catch@1%=0.8915 bằng exact, với p99=1.870 ms (`results/fraud.csv`); đây là bằng chứng tham chiếu nghiệp vụ, chưa phải kết quả catch trực tiếp của `qd-int8`. Tại chi nhánh 1.036%, Qdrant đạt fill=1.00, recall=1.0000, p99=3.83 ms (`results/branch.csv`).
2. **Cô lập chi nhánh:** PostgreSQL áp dụng RLS, `SET LOCAL` theo transaction, view và function `SECURITY INVOKER`, kiểm soát role đặc quyền. C4 đã ghi nhận bốn đường rủi ro: session pool (17 605 dòng lạ), view owner (178 136), `SECURITY DEFINER` (8) và `BYPASSRLS` (178 136). Qdrant phải đi qua gateway bắt buộc filter `branch_id` từ quyền đã xác thực, không cho truy cập trực tiếp. Rủi ro còn lại là sai ngữ cảnh, lỗi gateway, đặc quyền và dữ liệu phân quyền chưa đồng bộ; CI phải kiểm tra các đường này cùng fill và recall.
3. **Dữ liệu nhạy cảm và quyền xoá:** Lịch sử giao dịch là dữ liệu nhạy cảm theo điểm k khoản 1 Điều 4 NĐ 356/2025/NĐ-CP; áp dụng Điều 27 Luật 91/2025/QH15 và bảo vệ tương đương đối với vector còn liên kết được với khách hàng. Quyền xoá và ngoại lệ thực hiện theo khoản 1–5 Điều 14, Điều 19 của Luật; khoản 4 Điều 5 NĐ 356 quy định phản hồi trong 2 ngày làm việc, thực hiện xoá trong 20 ngày, hoặc 30 ngày khi cần bên xử lý/bên thứ ba tham gia theo quy định. Xác thực yêu cầu, chặn truy xuất và xoá theo `customer_id` trên PostgreSQL, Qdrant, cache và replica; duy trì tombstone để tránh khôi phục dữ liệu đã xoá. Erasure p99=0.097 s thấp hơn nhiều so với 20 ngày nhưng chỉ đo độ trễ biến mất khỏi truy xuất. VACUUM và optimizer thu hồi không gian bất đồng bộ, không bảo đảm tiêu huỷ vật lý; cần quản lý WAL, snapshot, backup và vòng đời khoá mã hoá. Hồ sơ bắt buộc lưu theo nghĩa vụ pháp lý, chẳng hạn Điều 38 Luật Phòng, chống rửa tiền, được giữ trong kho hạn chế truy cập; vector không còn mục đích hợp pháp phải được loại khỏi index phục vụ trực tuyến.
4. **Vận hành theo TT 09/2020:** Đề xuất tối thiểu cấp độ 3 nếu hệ thống phục vụ phê duyệt 24/7, xác định chính thức theo Điều 5 và phạm vi triển khai. Phân loại tài sản thông tin theo Điều 4, áp dụng bảo vệ và chống thất thoát theo Điều 8; mã hoá vector, dữ liệu nghiệp vụ và backup khi lưu. Theo Điều 22, tự động sao lưu dữ liệu phát sinh trong 24 giờ, lưu bản sao tách biệt và kiểm tra phục hồi tối thiểu hằng năm. Điều 26 yêu cầu log tập trung trực tuyến tối thiểu 3 tháng, sao lưu tối thiểu một năm đối với cấp độ 3 trở lên; bảo vệ log khỏi sửa, xoá trái phép. Điều 28 yêu cầu giới hạn quyền tài khoản dịch vụ, quản lý người chịu trách nhiệm và giám sát truy cập quản trị. Qdrant làm tăng chi phí hạ tầng, đồng bộ, sao lưu, giám sát, vá lỗi, kiểm thử phục hồi và audit.
5. **Rollback:** Duy trì đường pgvector đã kiểm chứng và dữ liệu dự phòng đồng bộ từ PostgreSQL. Nếu catch@1% trên tập đánh giá cập nhật giảm quá 2 điểm phần trăm so với baseline đã phê duyệt, hoặc vi phạm SLO, chuyển traffic về cấu hình dự phòng bằng feature flag, giới hạn tải nếu cần và kiểm tra lại recall, fill, catch, p99 cùng tính cô lập chi nhánh. Mục tiêu rollback ≤ 5 phút với index dự phòng đã sẵn sàng; đây là mục tiêu thiết kế, chưa được đo.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng, Cohere chỉ là proxy cho vector nghiệp vụ ngân hàng; benchmark closed-loop có thể đánh giá thấp tail latency khi tải đến độc lập. Tập 100K vector nằm gọn trong RAM nên không đại diện cho quy mô 100 triệu giao dịch. Cần kiểm thử open-loop, dữ liệu thực đã được bảo vệ, tải đồng thời, độ trôi, phân quyền và xoá dữ liệu trên toàn bộ vòng đời trước khi triển khai production.

## Ghi chú dùng AI

Tôi sử dụng Antigravity để hỗ trợ đọc yêu cầu bài lab, phân tích kết quả benchmark, rà soát nội dung đã viết, tra cứu căn cứ pháp lý, hỗ trợ format báo cáo và đối chiếu các số đo recall, fill, QPS, p99, CPU, catch@1% với các tệp trong `results/`. Mọi phép đo đều chạy trực tiếp trên máy và kiểm chứng lại bằng `lab.py` và `labkit`.
