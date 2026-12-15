# Đánh giá mô hình 3D v2 của nhóm CR7

**Nhóm CR7 quyết định Hold, tạm dừng phát hành v2.** Trên 5 sequence, v2 bỏ sót thêm 245 hộp, trong đó 210 hộp thuộc class 5 ở khoảng 10–40 m. Số lần đổi ID tăng từ 49 lên 94, nên cần kiểm tra cả khả năng duy trì danh tính.

## Recall và nguyên nhân

Ở BEV IoU ≥ 0,3, recall giảm **3,6 điểm phần trăm**, từ 5.683/6.816 (83,4%) xuống 5.438/6.816 (79,8%). Khi đối chiếu cùng hộp nhãn và frame, v2 không khớp thêm hộp nào mà v1 bỏ sót.

| Mẫu v2 | Mô hình (MDL) | Nhãn (LBL) | Cảm biến (SNS) | Quy trình (PRC) | Mẫu số |
|---|---:|---:|---:|---:|---:|
| Số episode | 15 | 9 | 12 | 4 | 40 |

Mẫu ưu tiên theo loại lỗi. Một episode có thể trải qua nhiều frame. **Chưa đủ chứng cứ để quy phần chênh lệch** recall cho từng nguyên nhân theo tỷ lệ episode.

## Phát hiện và khuyến nghị

| Ưu tiên | Giả thuyết cần kiểm chứng | Bằng chứng | Việc cần làm |
|---|---|---|---|
| 1 | v2 bỏ sót nhiều vật thuộc class 5 | Ở 10–40 m, số khớp giảm từ 325 xuống 115 trên 360 hộp. Các lớp khác chỉ giảm 0,6 điểm phần trăm. | So hai bản trên cùng nhãn đã kiểm, ưu tiên vật gần có ≥20 điểm LiDAR. |
| 2 | Bộ theo dõi nối sai ID | Class 1 tăng từ 39 lên 66 lần đổi ID, chiếm 27/45 lần tăng thêm. | Kiểm tra tính liên tục của ID nhãn trước khi quy lỗi cho mô hình. |
| 3 | Tín hiệu yếu hoặc nhãn lệch thời gian | Với <8 điểm, v1 khớp 73/888, v2 khớp 71/888. Lát này chỉ mất thêm 2 hộp. | Đối chiếu điểm LiDAR ở frame hiện tại và hai frame liền kề trước khi sửa. |
| 4 | Lệch đồng bộ ở sequence_03 | Khi ghép nhãn với dự đoán v2 muộn hơn một frame, số khớp tăng từ 9/118 lên 109/118. | Kiểm tra mốc thời gian sau khoảng đứt trước khi sửa nhãn. |
| 5 | Cảm biến mất điểm theo vùng (SNS) | Ở 4 sequence, các cung rộng khoảng 110–120° mất điểm LiDAR trong 13–15 frame liên tiếp. Có 505/532 hộp nhãn không có điểm. Cả v1 và v2 đều chỉ khớp 65/532 hộp. | Kiểm tra cảm biến tại các đoạn này và báo cáo recall riêng. Không quy phần bỏ sót chung này cho sự suy giảm của v2. |

## Căn cứ sửa nhãn

`fixes.csv` có đủ 30 thao tác (tối đa cho phép), chia làm 4 nhóm lỗi nhãn. Số thứ tự là số dòng dữ liệu của `fixes.csv` (không tính dòng tiêu đề). Mọi giá trị mới lấy từ các frame còn đúng của chính track đó, từ độ trải của điểm LiDAR trong hộp hoặc từ hướng chuyển động của vật sau khi bù chuyển động xe thu. Dự đoán v2 chỉ dùng để chỉ ra nơi cần kiểm, không dùng làm giá trị sửa.

**Kích thước (dòng 1–5, `set_size`).** Nhãn nhảy to ra khoảng 1,3–1,4 lần ở giữa track trong khi vật vẫn là xe con chạy đều.

| Dòng | Track | Trước (l×w×h) | Sau | Phép đo LiDAR đã kiểm |
| --- | --- | --- | --- | --- |
| 1 | seq01 L1111 | f0 4,19×1,85×1,60; f1–4 5,29–6,00×2,10–2,44×1,88–2,11 | 4,19×1,85×1,60 | f0–2 điểm trải 3,5–3,8 m × 1,1–1,7 m (11–13 điểm mẫu), nhỏ hơn hộp nhãn 5,3–5,9 m |
| 2 | seq01 L1294 | f26 4,50×1,80×1,67; f27–31 5,68–6,36×2,25–2,38×1,91–2,03 | 4,50×1,80×1,67 | f30 (247 điểm) trải 3,4 × 1,4 m so với hộp 5,68×2,25 |
| 3 | seq04 L1348 | f28 4,26×1,67×1,51; f29–33 4,96–6,01×2,22–2,58×2,11–2,28 | 4,26×1,67×1,51 | f30–31 (1718 và 539 điểm) trải 3,8×1,5–1,6 m so với hộp 5,3–5,5×2,2–2,3 |
| 4 | seq04 L1351 | f29 4,48×1,94×1,54; f30–34 5,00–6,07×2,28–2,62×1,89–2,30 | 4,48×1,94×1,54 | f31–32 (1215 và 943 điểm) trải 3,7×1,8 m so với hộp 5,2–5,5×2,3 |
| 5 | seq05 L1420 | f29–31 4,01–4,44×1,74–1,94×1,50–1,54; f32–35 5,53–5,77×2,55–2,70×1,84–2,12 | 4,17×1,90×1,50 | Bước nhảy giữa track ở f32; 17–150 điểm ở 34–58 m |

**Lớp (dòng 6–8, `set_class` về lớp 1).** Cả track mang lớp 2 nhưng kích thước là xe con. Lớp 2 trong 5 sequence có trung vị 5,99×2,36×2,43 và phân vị 10% là 4,21×1,76×1,83. Chiều cao của ba track thấp hơn hẳn 1,83 m.

| Dòng | Track | Kích thước trung vị | Điểm LiDAR |
| --- | --- | --- | --- |
| 6 | seq01 L1116 (10 frame) | 4,19×1,80×1,46 | trung vị 139 điểm, 10–64 m |
| 7 | seq01 L1196 (5 frame) | 4,44×1,69×1,58 | trung vị 58 điểm, 20–55 m |
| 8 | seq05 L1199 (4 frame) | 4,42×1,72×1,40 | trung vị 465 điểm, 15–50 m |

**Hướng (dòng 9–29, `set_yaw`, đảo 180°).** Hướng nhãn đảo 180° so với chiều chuyển động. Chiều chuyển động tính từ vị trí hộp giữa hai frame liền nhau sau khi bù chuyển động xe thu bằng `ego.json`. Hướng đúng được đặt bằng hướng nhãn cộng π, nên độ lệch nhỏ giữa các frame vẫn giữ nguyên.

| Dòng | Track, frame | Dấu hiệu | Điểm LiDAR |
| --- | --- | --- | --- |
| 9–13 | seq01 L1121, f0–4 | yaw −1,56…−1,60, vật chạy 3,3–6,6 m/s theo +y (hướng +1,57) | trung vị 203 điểm, 19–40 m |
| 14–18 | seq01 L1244, f23–27 | yaw −1,50…−1,58, đảo so với +1,59 ở f22 và +1,60 ở f28; chạy 8,4–10,2 m/s theo +y | trung vị 148 điểm, 17–48 m |
| 19–22 | seq04 L1378, f45–48 | yaw −1,74…−1,45, đảo so với +1,71 ở f49; chạy 12,5–14,2 m/s theo +y | trung vị 288 điểm, 10–42 m |
| 23–27 | seq05 L1424, f31–35 | yaw +1,53…+1,35, nhảy 180° trong 1 s từ 4,67 ở f30; ngược chiều chuyển động ở f32 | trung vị 298 điểm, 7–50 m |
| 28–29 | seq05 L1426, f32–33 | yaw +1,57, nhảy 180° từ 4,71 ở f31; chạy 11,4 và 7,6 m/s ngược hướng yaw | trung vị 228 điểm, 20–31 m |

**Nhãn trùng (dòng 30, `delete_label`).** seq05 L1459 chỉ có một hộp ở f33, trùng với hộp L1447 ở f33: IoU 0,995, cùng vị trí (−4,82; −62,61), cùng kích thước 4,6×2,27×2,3 và cùng 62 điểm LiDAR ở 62,8 m. Hai hộp cho một vật. L1447 là track thật (5 frame f31–35, vị trí liên tục 73→50 m), L1459 là track một frame nên xóa L1459 f33.

Dòng 28–29 chỉ có hai frame (f32, f33) của L1426. Frame f34 cũng đảo nhưng chỉ có 15 điểm và đã hết số thao tác nên không sửa.

**Cố ý không sửa (ghi thành khuyến nghị).**
- **Chiều dài lớp 3.** Có 30 episode `size` của lớp 3, nhãn thường dài 10–12 m còn v2 dự đoán 6–8 m. Điểm LiDAR của seq02 L1133 trải 9,7–10,9 m, khớp nhãn 10,2–11,1 m, và v1 dự đoán 10,5–11,3 m. Chiều dài lớp 3 trung vị của v2 là 6,3–7,7 m so với v1 là 10,1–12,5 m ở cả 5 sequence. Đây là lỗi mô hình v2, sửa nhãn theo v2 là sửa cho khớp mô hình.
- **Hộp nhãn không có điểm.** Hộp 0 điểm dồn thành cửa sổ frame và cung góc, không phải lỗi từng hộp: seq04 f10–24 trong cung 0°–135° có 106/116 hộp gần (<35 m) không có điểm, ngoài cửa sổ chỉ 10/384; seq01 f40–54 cung 45°–180° có 47/56; seq03 f38–50 cung −180°…−45° có 80/82. Xóa các hộp này làm mất nhãn thật của vật nằm trong vùng mù cảm biến. Khuyến nghị đội mô hình và đội dữ liệu kiểm cảm biến.
- **Nhãn lệch 1 frame sau khoảng đứt.** seq03 L1245 ở f22–24 đi trước dữ liệu đúng 1 frame (lệch 0,0–0,1 m sau khi dịch), sau khoảng đứt 2000 ms ở f21. Không có thao tác dịch frame nên ghi thành khuyến nghị.
- **seq04 L1282 f23.** Nhãn đảo 161° so với chuyển động ở một frame (26 điểm), bị loại để nhường dòng 30; sửa thêm được nếu còn thao tác.
- **seq05 L1305.** Nhãn phình 1,35 lần từ f23 nhưng vật ở 66–69 m chỉ có 29–40 điểm, LiDAR không đo được chiều dài nên không sửa; cần ảnh camera.
- **Nhãn trùng khác.** seq01 có chuỗi nhãn chồng nhau trên một xe đỗ ở (2,9; −34,0): L1339/L1404 lớp 2 và L1350/L1385/L1434 lớp 1, IoU thường 0,9–0,96 (thấp nhất 0,72) trong f39–59, và hai ID L1385/L1434 đổi chỗ ở f56. Chưa biết bản nào là bản thật nên không xóa; cần xem ảnh camera.

Phần chất lượng nhãn khôi phục: chờ coach trả điểm tổng hợp sau khi chấm `fixes-d28`.

## Recall có trọng số theo class

**Trọng số:** class 1, 2, 3 nhận trọng số 1; class 4, 5 nhận trọng số 2. Dùng cùng một bộ trọng số và cùng cách khớp (BEV IoU ≥ 0,3, không xét class) cho cả v1 và v2.

**Lý do:** dựa trên kích thước trung vị của hộp nhãn, có thể suy ra:
- class 4 (2,3 × 0,8 × 1,4 m) là xe hai bánh;
- class 5 (0,8 × 0,8 × 1,7 m) là người đi bộ;
- class 1–3 là ô tô, xe tải và xe buýt (dài 4,4 m, 6,0 m và 12 m).

Người đi bộ và xe hai bánh là nhóm dễ bị tổn thương nhất. Bỏ sót một hộp của nhóm này nghiêm trọng hơn bỏ sót một ô tô, nên nhóm cho trọng số gấp đôi. Mức 2 lấy theo gợi ý trong guide. Ý nghĩa của class là suy luận từ kích thước, cần đối chiếu với hướng dẫn cuboid Ngày 24.

| Class | Trọng số | Số hộp nhãn | Đã khớp v1 | Đã khớp v2 |
| --- | ---: | ---: | ---: | ---: |
| 1 | 1 | 4597 | 3808 | 3787 |
| 2 | 1 | 222 | 202 | 202 |
| 3 | 1 | 155 | 125 | 125 |
| 4 | 2 | 1320 | 1107 | 1093 |
| 5 | 2 | 522 | 441 | 231 |

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường |
| --- | --- | --- | --- | --- |
| v1 | 4135 × 1 + 1548 × 2 = 7231 | 4974 × 1 + 1842 × 2 = 8658 | 83,5% (7231/8658) | 83,4% (5683/6816) |
| v2 | 4114 × 1 + 1324 × 2 = 6762 | 4974 × 1 + 1842 × 2 = 8658 | 78,1% (6762/8658) | 79,8% (5438/6816) |

**So với recall thường:**
- Recall thường giảm **3,6 điểm**. Recall có trọng số giảm **5,4 điểm**, tức mức suy giảm lớn gấp khoảng 1,5 lần.
- Ở v1 hai cách tính gần như bằng nhau (83,5% so với 83,4%), vì v1 khớp đều các class.
- Ở v2, 210/245 hộp mất thêm thuộc class 5 (người đi bộ). Nhóm này được nhân đôi trọng số nên mức giảm lớn hơn.
- Recall thường làm nhẹ đi đúng phần lỗi nghiêm trọng nhất.

**Độ nhạy:** kết luận "v2 kém hơn và kém nhiều hơn so với recall thường" không phụ thuộc vào việc chọn đúng mức 2.

| Bộ trọng số (class 1/2/3/4/5) | Recall có trọng số v1 | Recall có trọng số v2 | v2 − v1 (điểm) |
| --- | --- | --- | --- |
| 1/1/1/1/1 (recall thường) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 |
| **1/1/1/2/2 (chọn)** | 83,5% (7231/8658) | 78,1% (6762/8658) | **−5,4** |
| 1/1/1/3/3 | 83,6% (8779/10500) | 77,0% (8086/10500) | −6,6 |
| 1/1/1/2/3 | 83,6% (7672/9180) | 76,2% (6993/9180) | −7,4 |

**IDSW, báo riêng theo số lần đổi ID (không gộp vào recall):**

| Class | IDSW v1 → v2 |
| --- | --- |
| 1 | 39 → 66 |
| 2 | 8 → 10 |
| 3 | 0 → 0 |
| 4 | 2 → 11 |
| 5 | 0 → 7 |
| Tổng | 49 → 94 |

IDSW tăng gần gấp đôi. Trong 45 lần tăng thêm, class 1 chiếm 27, class 4 chiếm 9 và class 5 chiếm 7. Recall có trọng số không phản ánh được lỗi đổi ID này, nên phải xét riêng khi quyết định. Nguồn số: `ket-qua/slices.md`.

## Quyết định Hold cho v2

Chỉ xét phát hành khi v2 đạt ít nhất mức v1 về recall gộp, recall có trọng số, recall class 5 ở 10–40 m và precision, đồng thời không tăng IDSW trên cùng bộ nhãn đã kiểm. Xem [điều kiện xét lại](../../ket-qua/decision.md).

*Nhóm dùng AI hỗ trợ soạn báo cáo. Đã đối chiếu số tổng hợp bằng evalkit, kiểm tra bảng theo lớp và đếm lại 40 mã trong triage.json.*
