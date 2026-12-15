# Báo cáo gửi đội mô hình — Nhóm <tên>

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

…

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = … (TP / số hộp nhãn), v2 = … (TP / số hộp nhãn). Chênh lệch = … điểm phần trăm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | | |
| LBL | | |
| SNS | | |
| PRC | | |

Nếu ước lượng phần chênh lệch recall theo nguyên nhân, ghi cách so cùng hộp và frame giữa hai bản, cách xử lý mẫu ưu tiên loại lỗi và giả định còn lại. Ghi “chưa đủ chứng cứ để quy phần chênh lệch” khi dữ liệu chỉ hỗ trợ mô tả mẫu v2.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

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

## Quyết định: Release / Hold / Rework — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
