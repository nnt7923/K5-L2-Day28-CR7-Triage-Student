# Thành viên và phân công · Day 28

- Tên nhóm: CR7
- Mã nhóm dùng cho evalkit và giao diện: `CR7`

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Ngô Ngọc Trường | 2A202603329 | P5 · Điều phối (trưởng nhóm) | Giữ giờ, kiểm mốc nộp, commit và push tag `fixes-d28`, `nop-d28`; bảo mật dữ liệu; làm `present.pdf` cùng P4 |
| Vũ Văn Long | 2A202603312 | P1 · Trưởng đánh giá | T2–T3: kiểm lại `metrics_repro.md`, hoàn thiện `slices.md`; T6: tính recall có trọng số theo class |
| Đỗ Trung Hiếu | 2A202603340 | P2 · Trưởng phân loại | T4: xuất `sample40.json`, gộp 5 bản `triage.json`, xử lý xung đột, kiểm đủ 40/40 có số |
| Nguyễn Đình Phú | 2A202603333 | P3 · Trưởng sửa nhãn | T5: chọn lỗi nhãn rõ nhất, lập `fixes.csv` (≤ 30 thao tác), ghi căn cứ LiDAR cho từng thao tác |
| Trần Nguyễn Hữu Phúc | 2A202603303 | P4 · Trưởng báo cáo | T6: `group_report.md`, `decision.md`, dựng `present.pdf` |

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

Trưởng đánh giá dẫn cả T2 và T3. Nhóm 5 người có Điều phối riêng. Nhóm 4 người giao Trưởng sửa nhãn kiêm Điều phối. Ở T4, chia 40 episode cho cả nhóm và phản biện chéo ít nhất 5 episode của người khác mỗi người.

## Chia 40 episode (T4)

Số thứ tự theo cột # trong danh sách mẫu của `error_triage.html`.

| Mã | Episode phụ trách | Phản biện chéo |
| --- | --- | --- |
| P1 | 1, 6, 11, 16, 21, 26, 31, 36 | 5 mục đầu của P2: 2, 7, 12, 17, 22 |
| P2 | 2, 7, 12, 17, 22, 27, 32, 37 | 5 mục đầu của P3: 3, 8, 13, 18, 23 |
| P3 | 3, 8, 13, 18, 23, 28, 33, 38 | 5 mục đầu của P4: 4, 9, 14, 19, 24 |
| P4 | 4, 9, 14, 19, 24, 29, 34, 39 | 5 mục đầu của P5: 5, 10, 15, 20, 25 |
| P5 | 5, 10, 15, 20, 25, 30, 35, 40 | 5 mục đầu của P1: 1, 6, 11, 16, 21 |

Điền tệp này trước phút 10. Dùng mã nhóm 2–24 ký tự gồm chữ in hoa không dấu, số, dấu - hoặc _. Giữ nguyên mã đến lúc nộp. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).
