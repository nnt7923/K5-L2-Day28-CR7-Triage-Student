# Báo cáo cá nhân · Day 28

- MSSV: 2A202603333
- Họ và tên: Nguyễn Đình Phú
- Mã nhóm và vai trò: CR7 · P3 Trưởng sửa nhãn

## Việc đã thực hiện

- **T5, sửa nhãn.** Lập `ket-qua/fixes.csv` đủ 30 thao tác: 5 `set_size`, 3 `set_class`, 21 `set_yaw`, 1 `delete_label`. Mỗi dòng có căn cứ ghi trong phần "Căn cứ sửa nhãn" của `report/team/group_report.md`.
- **T4, phân loại.** Gán 8 episode của tôi (số 3, 8, 13, 18, 23, 28, 33, 38 trong mẫu CR7): 4 MDL, 3 SNS, 1 PRC (bảng dưới). Kết quả nằm trong `ket-qua/triage_phu.json`, để gửi Hiếu gộp vào `triage.json`.
- **Kiểm chéo.** Đọc lại 5 episode của Phúc (số 4, 9, 14, 19, 24) và ghi nhận xét riêng trong `ket-qua/kiem_cheo_phu.md`.

| # | Episode | Mã | Số liệu chính |
| --- | --- | --- | --- |
| 3 | 04-id-L1287-23 | MDL | 558 điểm ở 18,6 m, v2 đổi ID còn v1 giữ nguyên |
| 8 | 03-id-L1259-51 | SNS | 0 điểm f48–50, v1 cũng đổi ID, cung mù 80/82 |
| 13 | 02-size-L1133-3 | MDL | điểm trải 10,2–10,9 m khớp nhãn, v2 dự đoán 6,5–7,0 m |
| 18 | 01-id-L1214-23 | MDL | 129 điểm ở 12,6 m, v2 bỏ sót 6 frame, v1 theo liên tục |
| 23 | 02-id-L1313-46 | MDL | 92 và 162 điểm ở f41 và f43 bị bỏ sót, v1 giữ một ID |
| 28 | 04-miss-L1187-10 | SNS | 13 frame 0 điểm, cung 0°–135° 106/116 hộp không điểm |
| 33 | 03-fp-P20132-22 | PRC | nhãn đi trước dữ liệu 1 frame, lệch 0,0–0,1 m sau khi dịch |
| 38 | 01-miss-L1364-41 | SNS | 0 điểm f41–45 rồi 2678 điểm ở f46, cung 45°–180° 47/56 |

## Kiểm chứng và điều đã học

Kết quả đã kiểm: 21 dòng `set_yaw` không dựa vào dự đoán v2. Tôi tính chiều chuyển động của từng track từ vị trí hộp giữa hai frame liền nhau, bù chuyển động xe thu bằng `ego.json` (khoảng cách 1 s giữa frame), rồi chọn các track có hướng nhãn ngược chiều chuyển động hơn 126°. Ví dụ seq01 L1244: yaw −1,5 ở f23–27 trong khi vật chạy 8,4–10,2 m/s theo +y và yaw +1,6 ở f22 và f28. Cách kiểm này tìm được các track hướng đảo trong khi không phải sửa theo v2.

Điều đã học: v1 và v2 dự đoán giống hệt nhau trên phần lớn hộp thường, nên "cả v1 và v2 đều khác nhãn" không phải bằng chứng độc lập về lỗi nhãn. Điểm khác biệt có ích là chỗ v1 đúng mà v2 sai: chiều dài lớp 3 (v1 10,1–12,5 m, v2 6,3–7,7 m, điểm LiDAR 10,2–10,9 m) là lỗi mô hình, nếu sửa nhãn theo v2 sẽ bị tính là sửa cho khớp mô hình. Ngoài ra, nhiều hộp nhãn 0 điểm không phải lỗi nhãn: chúng dồn vào cùng một cung góc trong cùng một cửa sổ frame, tức vùng mù cảm biến.
