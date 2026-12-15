# Báo cáo cá nhân · Day 28

- MSSV: 2A202603303
- Họ và tên: Trần Nguyễn Hữu Phúc
- Mã nhóm và vai trò: CR7 · P4 Trưởng báo cáo

## Việc đã thực hiện

- T4. Tôi phụ trách 8 episode và kiểm chéo 5 episode của Trường. Sau khi đối chiếu với Phú, tôi đổi hai mã từ MDL sang LBL vì phát hiện hai nhãn khác lớp chồng lên cùng một vật. Kết quả nằm trong [bản phân loại nhóm](../../ket-qua/triage.json).
- T6. Tôi tổng hợp số liệu của nhóm vào [báo cáo](group_report.md), soạn [điều kiện phát hành](../../ket-qua/decision.md) và chuẩn bị [5 slide](../../ket-qua/present.pdf).

## Kiểm chứng và điều đã học

Tôi dùng cùng ngưỡng BEV IoU 0,3 để so 118 hộp nhãn với dự đoán v2 ở các thời điểm khác nhau. Khi ghép cùng frame, chỉ 9 hộp khớp. Ghép với dự đoán muộn hơn một frame cho 109 hộp khớp, còn muộn hơn hai frame chỉ cho 8. Kết quả này khiến tôi ưu tiên kiểm tra đồng bộ thời gian trước khi kết luận mô hình bỏ sót vật.

Tôi dùng AI hỗ trợ tính toán và soạn bản nháp. Khi kiểm chéo, tôi đối chiếu số hộp khớp của từng phiên bản và tách rõ kết quả đo với giả thuyết nguyên nhân.
