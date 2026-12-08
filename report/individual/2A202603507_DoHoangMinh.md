# Báo cáo Day 22 · Nhánh AV 

# Do Hoàng Minh · 2A202603507

| Môi trường | Giá trị |
|---|---|
| Python · numpy | 3.13.12 · 2.5.5 |
| Máy | Intel Core i7-1165G7 @ 2,80 GHz (CPU) |
| Lệnh đã chạy | `python run_all.py all` · `python run_all.py select` · `python run_all.py reliability` (Bonus C) |
| Nguồn số liệu | `results.json` và `results/*.csv` sinh bởi các lệnh trên trong `src/av/` |

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---|---|---|---|---|---|
| easy | 0 | 2 | 0 | 40 | 105 | 2707 |
| hard | 0 | 4 | 20 | 125 | 214 | 4361 |

Nhận xét:

- FN rất ít (42 easy + 149 hard) nên recall cao (0,8333 easy).
- FP 7387, trong đó 7068 (95,7%) là `clutter` — hộp đặt trên cột, tường, cây vốn **không có nhãn**. Cảnh tổng hợp có 120–200 cột không nhãn.
- Pipeline cổ điển chỉ loại cụm bằng bộ lọc kích thước (min_len 0,3 m), nhiều cụm cột/cây vẫn cho hộp đạt chuẩn → precision thấp dù recall cao. Pipeline hình học tìm được "vật thể hình hộp" nhưng không biết vật nào đáng quan tâm.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Dẫn 3 dòng từ `results/sweep.csv` / `results.json["sweep"]["mean_over_seeds"]` (easy, grid, ground_dist 0,15 m):

| Ô lưới (m) | P | R | mean IoU |
|---|---|---|---|
| 0,2 | 0,0461 | 0,8748 | 0,4130 |
| 0,3 | 0,0692 | 0,8303 | 0,6284 |
| 0,5 | 0,0851 | 0,7604 | 0,8253 |

Đối chiếu ngưỡng mặt đường, cùng cấu hình easy-grid-0,2:

| ground_dist (m) | R | mean IoU |
|---|---|---|
| 0,08 | 0,8748 | 0,4130 |
| 0,15 | 0,8748 | 0,4130 |
| 0,30 | 0,8748 | 0,4118 |

Kết luận:

- **Khoảng cách gom cụm quan trọng hơn hẳn ngưỡng mặt đường.** Mặt đường tổng hợp phẳng, cách LiDAR 1,8 m nên cả ba ngưỡng đều tách sạch — FN ground = 0 ở mọi cấu hình.
- Khoảng cách **nhỏ** (ô 0,2 m / eps 0,3 m): một vật bị tách thành nhiều mảnh → recall cao nhưng mean IoU thấp (0,41), rất nhiều FP `near_object`.
- Khoảng cách **lớn** (ô 0,5 m / eps 0,8 m): các vật gần nhau dính thành một cụm → FN `box_or_merge` tăng, recall giảm (0,760 easy) nhưng hộp còn lại khớp tốt (mIoU 0,83).

## 3. Grid và DBSCAN

So ở cặp cấu hình easy có chất lượng gần nhau (grid cell 0,5 m và DBSCAN eps 0,8 m, `results.json["sweep"]["mean_over_seeds"]`):

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---|---|---|---|---|
| grid | 0,5 | 0,0851 | 0,7604 | 0,8253 | 60,68 |
| dbscan | 0,8 | 0,0874 | 0,7909 | 0,8232 | 530,12 |

Nhận xét:

- Chất lượng tương đương: P và mIoU bằng nhau đến 3 chữ số; DBSCAN nhỉnh recall +0,031.
- Grid nhanh hơn khoảng 8,7 lần (60,7 so với 530,1 ms/khung). Trên hard: grid 69,7–108,6 ms so với DBSCAN 710,2–729,7 ms.
- DBSCAN vẫn được chọn cho easy ở Q6 vì tiêu chí F1 trên dev ưu tiên recall +0,031 hơn thời gian; chạy thời gian thực trên CPU xe thì grid hợp lý hơn.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---|---|
| easy | 0,6297 | 0,6077 |
| hard | 0,4823 | 0,4836 |

Khi nào L-shape không giúp:

- Trên hard, L-shape còn **thua nhẹ** AABB (0,4823 so với 0,4836).
- L-shape chỉ thắng khi cụm điểm giữ được hai cạnh dài của xe (easy, nhiễu 0,02 m).
- Không giúp khi: (1) nhiễu lớn (0,06 m) làm cạnh không thẳng, điểm chiếu "closeness" chia đều cho nhiều hướng; (2) cụm dính vật khác hoặc mảnh cụm quá ít điểm nên hướng ước lượng sai; (3) vật gần tròn/đối xứng (cụm cột) mà mọi góc quay cho điểm số như nhau. Trong các trường hợp đó, chi phí quét 90 góc không mang lại IoU cao hơn hộp thẳng trục.

## 5. Lỗi cảm biến

Recall theo loại lỗi trên dữ liệu tổng hợp (`results.json["faults"]`, easy, seed 0–4):

| Lỗi | Mức | Recall | Recall drop |
|---|---|---|---|
| none (sạch) | 0 | 0,8333 | — |
| noise | 0,05 | 0,8254 | −0,0079 |
| noise | 0,1 | 0,7897 | −0,0437 |
| noise | 0,2 | 0,6548 | −0,1786 |
| dropout | 0,25 | 0,8294 | −0,0040 |
| dropout | 0,5 | 0,7381 | −0,0952 |
| dropout | 0,75 | 0,4167 | −0,4167 |
| sector | 90° | 0,6071 | −0,2262 |

Lỗi gây giảm recall mạnh nhất:

- **Rơi 75% số điểm** (−0,4167, từ 0,8333 xuống 0,4167): chỉ còn 1/4 điểm, nhiều cụm rơi dưới ngưỡng `min_pts`/`min_cluster` hoặc quá ít điểm để bộ lọc kích thước giữ lại hộp → vật biến mất hoàn toàn (FP cũng giảm từ 2812 xuống 1631 vì cụm rác cũng biến mất).
- Thứ hai là mất cung 90° (−0,2262): mọi vật trong cung bị mất đều mất hẳn, không thể phục hồi bằng bộ lọc.
- Nhiễu 20 cm (−0,1786) tác động gián tiếp: mặt "đường" dày hơn làm lọc độ cao ăn vào phần thấp của xe.

Q5b (chỉ trả lời nếu làm Bonus C). Ngưỡng chọn trên seed 0–2 (k = 0,7; `results.json["reliability"]["thresholds"]`): point_retention {DEGRADED < 0,7515, UNRELIABLE < 0,70}, ground_inlier_ratio {DEGRADED < 0,2821, UNRELIABLE < 0,2691}, fusion_match_rate {DEGRADED < 0,558, UNRELIABLE < 0,558}.

Tỉ lệ gắn cờ (DEGRADED hoặc UNRELIABLE) trên seed 3–4:

| Điều kiện | Held-out flagged | (UNRELIABLE) |
|---|---|---|
| none (sạch) | 0,17 | 0,17 |
| noise 5 cm | 0,17 | 0,17 |
| noise 10 cm | 0,25 | 0,25 |
| noise 20 cm | 1,00 | 1,00 |
| dropout 25% | 0,50 | 0,33 |
| dropout 50% | 1,00 | 1,00 |
| dropout 75% | 1,00 | 1,00 |
| sector 90° | 0,58 | 0,42 |
| extrinsic 0,1 m / 2° | 0,58 | 0,58 |
| extrinsic 0,2 m / 5° | 0,92 | 0,92 |

Tỉ lệ báo động giả trên dữ liệu sạch: easy held-out 0,1667, hard held-out 0,3333. Cờ bắt tốt lỗi nặng (nhiễu 20 cm, rơi ≥ 50%) nhưng với lỗi nhẹ/bên ngoài FOV camera (nhiễu 5 cm, mất cung — vật mất không có hộp camera để so) tỉ lệ bắt thấp. Bộ giám sát này là heuristic, không phải chứng nhận an toàn.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn (chỉ dùng seed 0–2): F1 (từ precision và recall trung bình) cao nhất trên seed 0–2, tiêu chí mặc định của `python run_all.py select`.
- Cấu hình chọn: easy dbscan eps 0,8 m + ngưỡng mặt đường 0,15 m; hard grid ô 0,5 m + ngưỡng mặt đường 0,08 m
- Số đo held-out seed 3–4 (P / R / F1 / mean IoU): easy 0,0940 / 0,8154 / 0,1685 / 0,8220; hard 0,0705 / 0,4952 / 0,1235 / 0,6839
- Một rủi ro còn lại khi đưa lên xe thật: pipeline hình học không phân biệt được "vật hình hộp có nhãn" và "vật hình hộp không nhãn" (cột, biển báo, thùng rác) nên sẽ tiếp tục báo hộp thừa (precision 0,07–0,09) — trên xe thật điều này có thể gây phanh/giảm tốc không cần thiết; ngoài ra RANSAC một mặt phẳng giả định đường phẳng, đường dốc hoặc võng sẽ làm lệch mặt đường và xoá nhầm phần thấp của xe (FN ground) mà trong dữ liệu tổng hợp phẳng không xuất hiện.

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 30 × tan 2° = 30 × 0,03492 ≈ 1,05 m
- Số đo thực nghiệm: easy (0,1 m, 2°): 39,87 px, IoU 2D 0,4392, sau hợp nhất R_fov 0,5285 / P_fov 0,7831 — easy (0,2 m, 5°): 97,08 px, IoU 2D 0,1650, sau hợp nhất R_fov 0,2683 / P_fov 0,4177; hard (0,1 m, 2°): 40,19 px, IoU 2D 0,4570 — hard (0,2 m, 5°): 97,71 px, IoU 2D 0,1807 (`results/extrinsic.csv`)

Chi tiết từ `results/extrinsic.csv`:

| Cấu hình | px trung vị | px <20 m | px ≥20 m | IoU 2D | cam_match_rate | R_fov sau hợp nhất |
|---|---|---|---|---|---|---|
| easy (0,1 m, 2°) | 39,87 | 41,56 | 38,13 | 0,4392 | 0,567 | 0,5285 |
| easy (0,2 m, 5°) | 97,08 | 100,65 | 93,72 | 0,1650 | 0,300 | 0,2683 |
| easy (0,1 m, 0°) | 4,84 | 6,83 | 3,14 | 0,9095 | — | — |
| easy (0,2 m, 0°) | 9,68 | — | — | 0,8292 | — | — |

Vì sao tịnh tiến 0,1–0,2 m ít hại hơn quay 2–5°:

- Quay quanh tâm camera làm **toàn bộ ảnh** dịch một lượng gần như đều fx·tan(yaw) (≈ 35 px @2°, 87 px @5°, fx = 1000) ở **mọi khoảng cách** — px <20 m ≈ px ≥20 m trong bảng; tại 30 m hộp chiếu lệch cả 30·tan 2° ≈ 1,05 m trên mặt đất, lớn hơn chiều dài người đi bộ.
- Tịnh tiến 0,1–0,2 m chỉ dịch fx·dt/Z pixel, **giảm theo khoảng cách** (dòng 0°: <20 m là 6,83 px, ≥20 m còn 3,14 px cho 0,1 m) và lệch vị trí trên mặt đất đúng bằng 0,1–0,2 m.
- Hợp nhất ghép hộp theo IoU 2D: lỗi quay phá IoU 2D (0,44 → 0,17) đến mức hộp LiDAR không còn khớp hộp camera nào (cam_match_rate 0,867 → 0,567 → 0,300), recall sau hợp nhất rơi từ 0,780 xuống 0,268.

## 8. Hợp nhất camera và LiDAR

Từ `results/fusion.csv`, phạm vi trong tầm nhìn camera (fov):

| Mức | P trước | P sau | R trước | R sau |
|---|---|---|---|---|
| easy | 0,0875 | 0,9231 | 0,8455 | 0,7805 |
| hard | 0,0963 | 0,9172 | 0,7431 | 0,6126 |

Nhận xét:

- Camera ở đây là camera giả lập từ nhãn thật (lạc quan): chiếu nhãn thật lên ảnh, cộng nhiễu pixel σ = 4 px và tỉ lệ bỏ sót 10%, **không hề báo nhầm** (không có FP từ camera). Precision sau hợp nhất tăng mạnh phi thực tế (0,0875 → 0,9231) vì mọi hộp camera đều đáng tin; camera thật sẽ tăng ít hơn và recall còn giảm thêm do FP của camera.
- Chi phí recall (−0,065 easy) đến từ 10% bỏ sót của camera và hộp LiDAR trong FOV không được xác nhận bị loại.

Độ trễ (`results.json["latency"]`, p50 / p95 ms):

| Phương pháp | easy | hard |
|---|---|---|
| grid | 71,71 / 104,13 | 96,95 / 122,62 |
| dbscan | 475,35 / 605,12 | 615,08 / 909,27 |

## Bonus (nếu làm)

Lựa chọn **C — cờ tin cậy**: cài `reliability_flag` trong `lidarlab/reliability.py` (3 tín hiệu: point_retention, ground_inlier_ratio, fusion_match_rate; ngưỡng chọn trên seed 0–2, k = 0,7, điểm chọn 0,5787). Kết quả: `results/reliability.csv` + mục `reliability` trong `results.json`; phân tích ở Q5b: cờ bắt 100% khung lỗi nặng (nhiễu 20 cm, rơi 50–75% điểm) trên seed 3–4, bắt 58–92% lỗi lệch ngoại tham, đổi lại báo động giả 16,7% trên easy sạch và 33,3% trên hard sạch (hard nhiều cột nên tỉ lệ khớp camera thấp sẵn).

## Ghi nhận hỗ trợ

Sử dụng AI để: 
- Viết lần đầu 8 hàm TODO và hàm Bonus C theo đúng docstring của lab, tối ưu tốc độ `fit_lshape` (vector hóa 90 góc — không đổi thuật toán), gỡ lỗi và chạy thí nghiệm. 

- Kiểm tra code, chạy test (44/44 PASS) và `verify.py`; mọi số liệu trong báo cáo lấy từ kết quả chạy thực tế trên máy

- Phép tính tay Q7 tự thực hiện.