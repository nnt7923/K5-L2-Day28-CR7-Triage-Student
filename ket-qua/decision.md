# Quyết định phát hành v2 của nhóm CR7

**Nhóm CR7 quyết định Hold, tạm dừng phát hành v2.** Nhóm giữ v1 làm mốc so sánh trong khi kiểm tra nhãn và đo lại hai phiên bản.

| Đối tượng | Quyết định | Bằng chứng | Điều kiện xét lại |
|---|---|---|---|
| Mô hình v2 | Hold | Recall giảm 83,4% xuống 79,8%. Precision giảm 96,8% xuống 95,9%. IDSW tăng từ 49 lên 94. | Đề nghị Long đo lại hai bản trên cùng bộ nhãn đã kiểm ở BEV IoU ≥ 0,3. So riêng class 5 ở 10–40 m và số lần đổi ID. |
| Bộ nhãn sequence_03 | Hold | Cả hai bản đều có recall thấp nhất ở đây, lần lượt 869/1.155 và 825/1.155. | Phú kiểm tra các đoạn cả hai bản cùng bỏ sót. So điểm LiDAR trong và quanh hộp ở frame gốc và khi dịch ±1 frame. Chỉ đề xuất sửa khi có bằng chứng độc lập với v2. |
| Bộ nhãn sequence_02 | Hold | IDSW tăng từ 0 lên 11 trên cùng 1.079 hộp nhãn. | Hiếu và Phú kiểm tra 11 lần đổi ID. Nếu ID nhãn liên tục, chuyển các ca còn lại cho đội theo dõi kiểm tra cách nối track. |

## Điều kiện xét lại quyết định Hold

- **Release** nếu v2 đạt ít nhất mức v1 về recall gộp, recall có trọng số, precision và recall class 5 ở 10–40 m, đồng thời IDSW không vượt v1 trên cùng bộ nhãn đã kiểm. Các mốc hiện tại lần lượt là 83,4%, 83,5%, 96,8%, 90,3% và 49 lần. Khi nhãn thay đổi, tính lại cả hai bản và so bằng số chưa làm tròn.
- **Rework** nếu nhóm xác nhận lỗi lặp lại trên nhãn đúng. Đội mô hình xử lý bỏ sót class 5, đội theo dõi kiểm tra nối ID. Nếu xác nhận lỗi nhãn, Phú ghi rõ phạm vi và thao tác sửa, Hiếu kiểm chéo.
- **Hold** khi còn thiếu bằng chứng để phân biệt lỗi mô hình, nhãn, cảm biến hoặc quy trình. Không dùng tỷ lệ nguyên nhân trong 40 episode để phân bổ 245 hộp mất thêm.

Nhóm đã phân loại 40 episode và nộp 30 thao tác sửa nhãn. Khi có kết quả chấm, nhóm sẽ đối chiếu mức cải thiện chất lượng nhãn với kết quả đo lại hai phiên bản.
