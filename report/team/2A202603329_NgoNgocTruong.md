# Báo cáo cá nhân · Day 28

- MSSV: 2A202603329
- Họ và tên: Ngô Ngọc Trường
- Mã nhóm và vai trò: CR7 · P5 Điều phối (trưởng nhóm)

## Việc đã thực hiện

- **T1.** Tôi chốt mã nhóm `CR7`, phân vai và chia 40 episode cho 5 người trong [TEAM.md](../../TEAM.md). Các episode được chia xen kẽ để ai cũng gặp nhiều loại lỗi, kèm vòng kiểm chéo 5 episode mỗi người.
- **T2–T3.** Tôi chuẩn bị bản nháp [metrics_repro.md](../../ket-qua/metrics_repro.md) và [slices.md](../../ket-qua/slices.md) để Long kiểm lại và bổ sung.
- **T4.** Tôi phụ trách 8 episode, kết quả là 2 MDL, 2 LBL, 3 SNS và 1 PRC, nằm trong [triage.json](../../ket-qua/triage.json). Phúc kiểm chéo 5 episode và đồng ý cả 5 mã. Theo góp ý, tôi viết lại bằng chứng của 3 episode và ghi thêm giả thuyết còn lại cho 1 episode.
- **T5.** Trước khi nộp [fixes.csv](../../ket-qua/fixes.csv), tôi kiểm lại đủ 30 thao tác và không có dòng lỗi. 18/21 lần sửa hướng khớp với chiều chuyển động của vật, 3 lần còn lại không đo được. Sau đó tôi gắn tag `fixes-d28`.
- **Cả buổi.** Tôi theo dõi tiến độ, gộp các phần trên repo và kiểm hồ sơ trước mốc nộp.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** vì sao cả v1 và v2 cùng bỏ sót 1133 hộp nhãn?

- **Mất điểm LiDAR theo vùng (SNS).** Ở 4 sequence có một cung khoảng 110–120° quanh xe không có điểm nào trong 13–15 frame liền. Trong đó có 532 hộp nhãn, 505 hộp có 0 điểm, và cả hai bản cùng sót 467 hộp.
- **Lệch frame nhãn (PRC).** Ở sequence_03 frame 22–30, hai bản cùng sót 109 hộp vì nhãn mang nội dung của frame kế tiếp.
- Hai nguyên nhân này giải thích 576/1133 hộp. Trong các cung mất điểm, recall của v1 và v2 bằng nhau (65/532), nên chúng không làm v2 kém hơn v1.

**Điều đã học:** recall thấp và recall giảm là hai câu hỏi khác nhau. Chỗ cả hai bản cùng sót cần kiểm cảm biến và quy trình trước, còn chỗ chỉ v2 sót mới là nơi tìm lỗi của v2.

**Phần chưa chắc chắn:** 557 hộp cùng sót còn lại chưa có nguyên nhân rõ. Phép đo tiếp theo là tách chúng theo số điểm LiDAR và kiểm hộp nhãn có ôm đúng đám điểm không.

**Dùng AI:** tôi dùng AI để chạy phép đo trên máy, gợi ý mã và bằng chứng ban đầu cho 8 episode, kiểm `fixes.csv` và soạn bản nháp báo cáo này. Tôi xem lại 8 episode trong `error_triage.html`, và phần này được Phúc kiểm chéo. Số liệu T2–T3 được Long chạy lại độc lập.
