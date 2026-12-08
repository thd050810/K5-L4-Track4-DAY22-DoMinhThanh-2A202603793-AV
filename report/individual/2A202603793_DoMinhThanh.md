# Báo cáo Day 22 · Nhánh AV · Do Minh Thanh · 2A202603793

Môi trường: Python 3.12.0, numpy 2.5.5, máy MacBook Apple Silicon (arm64, macOS 15, đơn luồng). Lệnh đã chạy: `python run_all.py all` (221,1 s), `python run_all.py reliability` (33,7 s, Bonus C), `python -m pytest -q` (44 passed). Bước `select` nằm trong `all` (khóa `results.json["sweep"]["dev_select"]`).

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---|---|---|---|---|---|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

Nhận xét: FN chủ yếu nằm ở `box_or_merge` (easy 40/42, hard 125/149). Vật thể vẫn qua được bước tách mặt đường và có cụm riêng, nhưng hộp bị gộp với vật bên cạnh hoặc lệch nên IoU không đạt ngưỡng ghép. Ở hard còn 20 FN do `size_filter` vì mây điểm thưa và nhiễu hơn. FP gần như toàn là `clutter` (easy 2710/2815 ≈ 96 %, hard 4351/4566 ≈ 95 %), tức các cụm cột, bụi cây, nhiễu không phải vật thể. Pipeline thuần hình học không có bộ phân loại: cụm nào qua được lọc kích thước cũng thành một detection. Vì vậy recall cao (easy 0,833, hard 0,708 với cấu hình gốc) nhưng precision chỉ khoảng 0,07.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Các dòng trích từ `results.json["sweep"]["mean_over_seeds"]`:

- hard, grid 0,5 m, ground 0,08 → P 0,078 / R 0,570 / mIoU 0,691
- hard, grid 0,5 m, ground 0,30 → P 0,078 / R 0,572 / mIoU 0,691 (ground đổi gần 4 lần, kết quả gần như không đổi)
- hard, grid 0,2 m, ground 0,15 → P 0,060 / R 0,794 / mIoU 0,332
- hard, grid 0,3 m, ground 0,15 → P 0,073 / R 0,708 / mIoU 0,485
- easy, dbscan 0,3 → 0,8 m, ground 0,15 → R 0,852 → 0,791, mIoU 0,415 → 0,823

Khoảng cách gom cụm quan trọng hơn nhiều. Với `ground_dist` từ 0,08 đến 0,3 m, recall và mIoU chỉ dao động khoảng ±0,01, vì RANSAC trên mặt đường phẳng tổng hợp vẫn tách sạch phần nền. Ngược lại, khi `cluster_dist` đi từ 0,2 lên 0,5 m thì recall giảm khoảng 0,22 và mIoU tăng khoảng 0,36.

- **Khoảng cách nhỏ (0,2–0,3 m):** chia quá mảnh (over-segmentation). Một xe vỡ thành nhiều cụm nhỏ. Recall theo tâm vẫn cao vì luôn có mảnh nằm gần tâm, nhưng hộp nhỏ hơn thực tế nên mIoU thấp, và các mảnh thừa thành FP.
- **Khoảng cách lớn (0,5–0,8 m):** gộp quá mức (under-segmentation). Hộp đầy đặn hơn nên mIoU cao, nhưng xe đỗ sát nhau hoặc xe sát cột bị gộp làm một, nên recall giảm. Đây chính là loại lỗi `box_or_merge`.

## 3. Grid và DBSCAN

Trung bình seed 0–4, ground 0,15 m:

| Thuật toán | Mức | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---|---|---|---|---|---|
| grid | easy | 0,5 | 0,085 | 0,760 | 0,825 | 67,6 |
| dbscan | easy | 0,5 | 0,075 | 0,823 | 0,674 | 111,0 |
| dbscan | easy | 0,8 | 0,087 | 0,791 | 0,823 | 111,6 |
| grid | hard | 0,5 | 0,078 | 0,572 | 0,689 | 99,0 |
| dbscan | hard | 0,5 | 0,075 | 0,699 | 0,525 | 163,8 |
| dbscan | hard | 0,8 | 0,077 | 0,583 | 0,680 | 159,2 |

Nhận xét: cùng một con số khoảng cách, hai thuật toán không tương đương. Grid gom theo ô lưới 8-lân cận nên thực chất gom rộng hơn: grid 0,5 m cho kết quả gần với dbscan 0,8 m (cùng mIoU khoảng 0,82 ở easy). Khi so ở mức mIoU tương đương, grid và dbscan có P/R gần như nhau (easy: grid 0,5 có R 0,760, dbscan 0,8 có R 0,791). Grid nhanh hơn khoảng 1,6 lần (67,6 so với 111,6 ms ở easy). DBSCAN tách vật sát nhau tốt hơn một chút, nhưng tốn chi phí tìm lân cận.

## 4. L-shape và hộp thẳng trục (AABB)

Từ `results.json["boxes"]` (seed 0–4, cấu hình gốc grid):

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---|---|
| easy | 0,630 (TP 210) | 0,608 (TP 210) |
| hard | 0,484 (TP 361) | 0,484 (TP 362) |

Khi nào L-shape không giúp: lợi ích chỉ khoảng 0,02 IoU ở easy và bằng 0 ở hard. L-shape cần thấy được hai cạnh vuông góc của xe. Nó không giúp trong các trường hợp sau:

- Vật ở xa hoặc bị che, nên chỉ thấy một mặt hay vài điểm. Khi đó hướng tìm được gần như ngẫu nhiên.
- Nhiễu lớn (hard có noise 0,06 m) làm mờ góc chữ L.
- Cụm đã bị gộp hoặc vỡ từ bước trước. Lỗi chính là lỗi phân đoạn (mục 1), không phải lỗi hướng, nên xoay hộp cho đúng cũng không cứu được.
- Vật gần như vuông hoặc tròn (cột), hoặc xe vốn đã đi gần song song trục x, khi đó AABB đã đủ tốt.

## 5. Lỗi cảm biến

Recall theo loại lỗi trên dữ liệu tổng hợp (`results.json["faults"]`, easy, seed 0–4, 252 GT):

| Lỗi | Mức | Recall | Giảm so với sạch | mIoU |
|---|---|---|---|---|
| none | 0 | 0,833 | 0 | 0,630 |
| noise | 0,05 m | 0,821 | 0,012 | 0,584 |
| noise | 0,1 m | 0,798 | 0,036 | 0,511 |
| noise | 0,2 m | 0,623 | 0,210 | 0,358 |
| dropout | 25 % | 0,829 | 0,004 | 0,564 |
| dropout | 50 % | 0,738 | 0,095 | 0,479 |
| dropout | 75 % | 0,425 | 0,409 | 0,295 |
| sector | 90° | 0,607 | 0,226 | 0,604 |

Lỗi nào làm recall giảm mạnh nhất: dropout 75 % (giảm 0,409, recall chỉ còn 0,425). Khi mất 3/4 số điểm, vật ở xa còn ít hơn ngưỡng tối thiểu nên bị loại ở bước lọc kích thước. Cụm gần cũng vỡ ra vì khoảng cách giữa các điểm vượt `cluster_dist`. Sector 90° đứng thứ hai (0,226) vì mất trọn một phần tư tầm nhìn: mọi vật trong vùng đó biến mất. Tuy vậy mIoU của các vật còn lại gần như không đổi (0,604), cho thấy lỗi này "mù cục bộ" chứ không làm méo hình. Noise 0,2 m giảm recall 0,210 và làm mIoU giảm mạnh nhất (0,358) vì hộp bị phình. Dropout 25 % gần như vô hại.

Q5b (Bonus C). Ngưỡng được chọn chỉ trên seed 0–2, với hệ số k = 0,6 và score 0,588. Mild = {none, noise 0,05, dropout 0,25}, severe = {noise 0,2, dropout 0,75, sector 90, extrinsic 0,2}.

| Tín hiệu | degraded < | unreliable < |
|---|---|---|
| point_retention (so với 19 480 điểm danh nghĩa) | 0,751 | 0,600 |
| ground_inlier_ratio | 0,282 | 0,231 |
| fusion_match_rate | 0,558 | 0,558 |

Tỉ lệ gắn cờ (DEGRADED hoặc UNRELIABLE) trên held-out seed 3–4, 12 khung mỗi điều kiện:

| Điều kiện | dev 0–2 | held-out 3–4 | held-out UNRELIABLE |
|---|---|---|---|
| none (sạch) | 0,00 | 0,17 | 0,17 |
| noise 0,05 | 0,06 | 0,17 | 0,17 |
| noise 0,1 | 0,28 | 0,42 | 0,17 |
| noise 0,2 | 1,00 | 1,00 | 1,00 |
| dropout 0,25 | 0,67 | 0,50 | 0,17 |
| dropout 0,5 | 1,00 | 1,00 | 1,00 |
| dropout 0,75 | 1,00 | 1,00 | 1,00 |
| sector 90° | 0,78 | 0,58 | 0,33 |
| extrinsic 0,1 m / 2° | 0,39 | 0,58 | 0,58 |
| extrinsic 0,2 m / 5° | 0,78 | 0,92 | 0,92 |

Báo động giả trên dữ liệu sạch, held-out: easy 0,167, hard 0,25. Trên dev, tỉ lệ này là 0, nên ngưỡng hơi khớp quá (overfit) vào seed 0–2. Các lỗi nặng về điểm (noise 0,2, dropout ≥ 0,5) được bắt 100 %. Sector 90° chỉ bắt được 58 % vì retention vẫn còn khoảng 75 % điểm. Với hai dòng extrinsic, tín hiệu LiDAR vẫn sạch, nên chỉ `fusion_match_rate` phản ứng.

## 6. Đề xuất cấu hình và rủi ro còn lại

- **Tiêu chí chọn (chỉ dùng seed 0–2):** F1 cao nhất trên dev, xét toàn lưới `{grid, dbscan} × cluster_dist × ground_dist`.
- **Cấu hình chọn:**
  - easy: dbscan, cluster 0,8 m, ground 0,15 m (dev F1 0,150, R 0,774).
  - hard: grid, cluster 0,5 m, ground 0,3 m (dev F1 0,147, R 0,620).
- **Số đo held-out seed 3–4 (P / R / F1 / mean IoU):**
  - easy: 0,094 / 0,815 / 0,169 / 0,822 (112,6 ms/frame).
  - hard: 0,071 / 0,500 / 0,125 / 0,681 (98,7 ms/frame).
- **Một rủi ro còn lại khi đưa lên xe thật:** precision dưới 0,1, tức hơn 90 % detection là clutter. Nếu đưa thẳng vào planner, xe sẽ phanh vô cớ liên tục. Thêm vào đó, recall hard trên held-out tụt từ 0,620 (dev) xuống 0,500, nghĩa là cứ 2 vật thì bỏ sót 1 trong cảnh đông. Cấu hình gom cụm rộng chọn theo F1 lại đánh đổi đúng loại lỗi nguy hiểm: gộp người đi bộ hoặc xe sát nhau thành một. Cần thêm bộ phân loại hoặc fusion camera trước khi dùng, và cần kiểm lại trên dữ liệu thật (mặt đường dốc, mưa).

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 30 · tan 2° ≈ 1,05 m lệch ngang tại 30 m. Với tiêu cự khoảng 1000 px, sai số này tương đương khoảng 35 px trên ảnh, đúng như cột yaw-only trong CSV (34,98 px).
- Số đo thực nghiệm: lấy từ `results/extrinsic.csv`, mức easy, camera cam01, 123 hộp.

  | Cấu hình | Lệch px trung vị | IoU 2D | Recall sau hợp nhất | Precision sau hợp nhất |
  |---|---|---|---|---|
  | 0,1 m / 2° | 39,9 | 0,439 | 0,528 | 0,783 |
  | 0,2 m / 5° | 97,1 | 0,165 | 0,268 | 0,418 |
  | gốc (0 / 0°) | 0 | 1,000 | 0,780 | 0,923 |

Vì sao tịnh tiến 0,1–0,2 m ít hại hơn quay 2–5°: khi quay một góc θ, mọi điểm lệch một góc θ cố định, nên trên ảnh chúng dịch khoảng f·tan θ pixel bất kể xa hay gần. Số đo khớp với điều đó: yaw 2° cho 34,98 px ở vật < 20 m và 34,99 px ở vật ≥ 20 m. Lệch mét thì tăng tuyến tính theo khoảng cách (1,05 m tại 30 m), lớn hơn cả bề rộng người đi bộ. Ngược lại, tịnh tiến dt cho lệch pixel f·dt/Z, giảm theo khoảng cách. Chỉ tịnh tiến 0,2 m cho 9,7 px trung vị (13,6 px khi < 20 m, 6,3 px khi ≥ 20 m). IoU 2D vẫn 0,83 và recall fusion gần như giữ nguyên (0,772 so với 0,780). Vì vậy hiệu chuẩn góc quan trọng hơn hiệu chuẩn vị trí nhiều.

## 8. Hợp nhất camera và LiDAR

Từ `results/fusion.csv`, phạm vi trong tầm nhìn camera (cam01, ngưỡng IoU 0,3):

| Mức | Precision trước → sau | Recall trước → sau | FP trước → sau |
|---|---|---|---|
| easy | 0,087 → 0,923 | 0,846 → 0,780 | 1089 → 8 |
| hard | 0,096 → 0,917 | 0,743 → 0,609 | 1764 → 14 |

Trên toàn cảnh (gồm cả phần ngoài FOV, nơi detection LiDAR được giữ nguyên), precision chỉ tăng 0,069 → 0,104 (easy) và 0,073 → 0,104 (hard).

Camera ở đây là camera giả lập từ nhãn thật, nên kết quả lạc quan:

- Hộp camera được tạo bằng cách chiếu GT, thêm nhiễu 4 px và bỏ sót 10 %. Camera này không có false positive và không lệch lớp. Vì vậy precision gần 0,92 là giới hạn trên. Camera thật (detector 2D) có FP, sai lệch khi trời tối hoặc bị che, và có lệch thời gian giữa hai cảm biến.
- Recall giảm (hard mất 34 TP) đến từ việc camera bỏ sót cộng với ghép hộp thất bại. Hard có `cam_match_rate` 0,712 so với 0,867 ở easy, do vật bị che nhiều hơn.
- Thực tế, phần lợi precision sẽ nhỏ hơn và phần thiệt recall sẽ lớn hơn.

Độ trễ, từ `results.json["latency"]`, 30 khung, đơn luồng (p50 / p95, ms):

| Mức | grid | dbscan |
|---|---|---|
| easy | 92,7 / 120,2 | 119,5 / 148,0 |
| hard | 135,7 / 153,6 | 172,0 / 190,0 |

Bước fusion chỉ tốn thêm 3,9 ms trung bình (p95 5,6 ms). Lưu ý cả bốn cấu hình đều vượt 100 ms ở p95, nên chưa đạt nhịp LiDAR 10 Hz. Phần lớn thời gian nằm ở bước dựng hộp (khoảng 80 ms/khung trong `pipeline.stage_ms_mean`).

## Bonus (nếu làm)

**Chọn C: cờ tin cậy (`reliability_flag`).** Hàm nằm ở `lidarlab/reliability.py`. Mỗi khung có ba tín hiệu: `point_retention`, `ground_inlier_ratio`, `fusion_match_rate`. Tín hiệu nào vắng thì bỏ qua. Quy tắc gắn cờ:

- UNRELIABLE nếu có tín hiệu dưới ngưỡng unreliable;
- DEGRADED nếu có tín hiệu dưới ngưỡng degraded;
- NORMAL trong các trường hợp còn lại.

Ngưỡng do `run_all.py reliability` dò trên seed 0–2, sau đó báo cáo trên seed 3–4. Toàn bộ số đo nằm ở mục Q5b. Toàn bộ là dữ liệu tổng hợp, không dùng dữ liệu thật.

## Ghi nhận hỗ trợ

Có dùng AI (Claude Code) để hỗ trợ cài đặt các TODO 1–8 và Bonus C, chạy `run_all.py`, và soạn bản nháp báo cáo này từ `results.json` và `results/*.csv`. Mọi số liệu trong báo cáo được lấy trực tiếp từ file kết quả của lần chạy trên máy cá nhân. Sinh viên đã đọc lại, kiểm tra và chịu trách nhiệm về nội dung.
