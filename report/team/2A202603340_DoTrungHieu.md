# Báo cáo cá nhân · Day 28

- MSSV: 2A202603340
- Họ và tên: Đỗ Trung Hiếu
- Mã nhóm và vai trò: CR7 · P2 Trưởng phân loại

## Việc đã thực hiện

**T4 · Phân loại nguyên nhân gốc (45–90′)**

- Sinh mẫu 40 episode bằng `python -m evalkit --sample CR7`, ra `ket-qua/sample40.json`. Mẫu lấy từ 1009 episode của v2 và gồm 16 `id`, 13 `miss`, 5 `cls`, 3 `fp`, 2 `yaw`, 1 `size`.
- Phân loại 8 episode được giao (số 2, 7, 12, 17, 22, 27, 32, 37): 4 MDL, 3 SNS, 1 LBL. Trong đó có 5 episode `id`, gán ra 3 MDL, 1 SNS và 1 LBL, không gán hàng loạt theo loại lỗi. Mỗi episode có ít nhất một phép đo để phân biệt các giả thuyết: so với v1 ở cùng frame, khoảng cách tới khoảng đứt dữ liệu, số điểm LiDAR theo cung, độ liền mạch của quỹ đạo nhãn.
- Phản biện chéo 5 episode đầu của P3 (số 3, 8, 13, 18, 23): 4 MDL, 1 SNS. Ghi chú phản biện dùng nội bộ khi gộp.
- Gộp các bản `triage_P*.json` của nhóm thành `ket-qua/triage.json` bằng một script kiểm tra. Script chỉ ghi bản cuối khi đủ 40/40 mục được gán, 40/40 evidence có số, không có mục trùng mà khác mã, và các episode thuộc cùng một lần tráo ID có cùng mã. Kết quả: gộp đủ 5 bản, đã gán 40/40, có số 40/40, không xung đột mã (15 MDL, 12 SNS, 9 LBL, 4 PRC). Phản biện 5 episode của P3 trùng mã 5/5.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** một episode `id` trông như lỗi tracker của v2, nhưng thực ra là do nhãn bị tráo ID giữa hai vật nhỏ khi chúng đi gần nhau.

**Cách kiểm:**
1. Xem v1 xử lý ở cùng frame thế nào. Kết quả: v1 cũng "tráo" giống hệt v2.
2. So bước dịch chuyển giữa hai frame liền nhau của nhãn khi giữ ID gốc và khi tráo ID.
   - Giữ ID gốc: bước dịch chuyển là 1,8 m và 10,2 m, trong khi trước đó là 7,3 m và 8,1 m.
   - Tráo ID: bước dịch chuyển là 5,6 m và 6,4 m, lệch ngang 0,0–0,2 m, chiều dài gần như không đổi.
   - Dự đoán của mô hình giảm tốc đều. Như vậy chính nhãn mới là phía bị đứt quỹ đạo.

**Điều đã học:** khi cả hai phiên bản mô hình cùng sai ở một chỗ, nên nghi dữ liệu hoặc nhãn trước khi nghi mô hình. Nhìn rộng ra mẫu cũng thấy điều này:
- Hai đợt LiDAR mất trắng cả một cung khoảng 120° trong 13–15 frame làm v1 và v2 bỏ sót gần như bằng nhau: 125/134 hộp ở cả hai bản trong đợt thứ nhất, 74/97 ở cả hai bản trong đợt thứ hai. Phần này hạ recall của cả hai bản nhưng không giải thích được mức giảm từ v1 sang v2.
- Mức giảm thật của v2 nằm ở class 5: v2 bỏ sót 291/522 hộp class 5 trên 5 sequence, còn v1 chỉ 81/522. Ngoài ra v2 dự đoán chiều dài class 3 ngắn hơn nhãn quá 1,3 lần ở 125/125 cặp khớp, trong khi điểm LiDAR xác nhận nhãn đúng.
