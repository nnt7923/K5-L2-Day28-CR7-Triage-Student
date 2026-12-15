# Tái lập số liệu — Nhóm CR7

Lệnh đã chạy:

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all [--v1] --consecutive-idsw
python -m evalkit --metrics all [--v1] --iou 0.2 | 0.4 | 0.5 | 0.6 | 0.7
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683/6816 | Không chênh. TP và mẫu số trùng `model_report.json` |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438/6816 | Không chênh. TP và mẫu số trùng `model_report.json` |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683/5869 | Không chênh. TP và mẫu số trùng `model_report.json` |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438/5673 | Không chênh. TP và mẫu số trùng `model_report.json` |
| IDSW | v1 | 49 | 49 | 0 | Số đếm: đếm lần đổi pred ID giữa hai lần khớp của cùng track nhãn, kể cả khi cách frame | Không chênh |
| IDSW | v2 | 94 | 94 | 0 | Số đếm: đếm lần đổi pred ID giữa hai lần khớp của cùng track nhãn, kể cả khi cách frame | Không chênh |
| Frag | v1 | 207 | 207 | 0 | Số đếm: số đoạn khớp liên tiếp trừ 1, cộng trên các track nhãn | Không chênh |
| Frag | v2 | 225 | 225 | 0 | Số đếm: số đoạn khớp liên tiếp trừ 1, cộng trên các track nhãn | Không chênh |

v1 → v2: recall giảm 3,6 điểm phần trăm (mất 245 TP trên cùng 6816 hộp nhãn), IDSW 49 → 94, Frag 207 → 225.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

Cả 5 sequence của hai bản đều trùng TP, mẫu số, IDSW và Frag với số công bố.

## Độ nhạy với giao thức

Mỗi lần chỉ đổi một yếu tố.

| Phép thử | Recall v1 | Recall v2 | v2 − v1 (điểm) | IDSW v1 → v2 |
| --- | --- | --- | --- | --- |
| IoU 0,2 | 83,6% (5695/6816) | 80,0% (5450/6816) | −3,6 | 50 → 95 |
| **IoU 0,3 (công bố)** | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | 49 → 94 |
| IoU 0,4 | 83,1% (5664/6816) | 79,5% (5422/6816) | −3,6 | 49 → 94 |
| IoU 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 | 48 → 92 |
| IoU 0,6 | 78,4% (5345/6816) | 73,9% (5038/6816) | −4,5 | 48 → 90 |
| IoU 0,7 | 70,3% (4792/6816) | 66,2% (4509/6816) | −4,2 | 47 → 87 |
| IoU 0,3, `--consecutive-idsw` | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | 27 → 51 |

v2 kém v1 ở mọi ngưỡng đã thử, nên kết luận không phụ thuộc việc chọn IoU 0,3. Nếu chỉ đếm đổi ID giữa hai frame liền kề, số tuyệt đối giảm nhưng v2 vẫn gần gấp đôi v1.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3.
- Cách khớp: tham lam, cặp IoU cao nhất trước, từng frame.
- Có xét class không: không. Hộp khớp sai class vẫn là TP.
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia.
- Số không khớp công bố: không có. Các phép thử ở trên là kiểm độ nhạy.
- Giới hạn: mẫu số là nhãn được giao, chưa phải nhãn chuẩn. Tái lập được số không có nghĩa là nhãn đúng.

## Dùng công cụ AI

Coach cho phép dùng AI trên số tổng hợp. AI chạy `evalkit` trên máy của nhóm và soạn tệp này, không đọc số liệu từng hộp. Cách nhóm kiểm lại: Vũ Văn Long (P1) chạy lại `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all` trên máy riêng với gói `student_pack` của nhóm. Số hộp nhãn, số hộp dự đoán, TP, IDSW và Frag trùng 100% với hai bảng theo sequence và dòng gộp ở trên, cho cả v1 và v2.
