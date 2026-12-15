# Cắt lát — Nhóm CR7

Cùng tập 6816 hộp nhãn cho v1 và v2, BEV IoU ≥ 0,3. Một hộp vào tử số khi `lab_match >= 0`. Không lát nào dưới 30 hộp.

## Kết luận

- **Class 5 gây ra 210/245 hộp bị mất thêm (85,7%)**, dù chỉ chiếm 522/6816 hộp nhãn. Bỏ class 5, recall chỉ giảm 0,6 điểm thay vì 3,6.
- Cả 210 hộp class 5 bị mất đều nằm ở 10–40 m.
- v2 không khớp thêm được hộp nào mà v1 bỏ sót: 245 hộp mất, 0 hộp thêm.

## Khoảng cách

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm) | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| 0–10 m | 0 ≤ khoảng cách BEV < 10 | 92,3% (492/533) | 91,2% (486/533) | −1,1 | Giảm ít |
| 10–20 m | 10 ≤ khoảng cách BEV < 20 | 89,2% (1044/1171) | 80,8% (946/1171) | −8,4 | Giảm nhiều nhất theo khoảng cách, dù vật gần |
| 20–30 m | 20 ≤ khoảng cách BEV < 30 | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7 | Mất 73 hộp |
| 30–40 m | 30 ≤ khoảng cách BEV < 40 | 83,2% (1157/1390) | 78,9% (1097/1390) | −4,3 | Mất 60 hộp |
| 40–60 m | 40 ≤ khoảng cách BEV < 60 | 80,3% (1333/1659) | 79,9% (1326/1659) | −0,4 | Gần như không đổi |
| Từ 60 m | khoảng cách BEV ≥ 60 | 73,1% (580/793) | 73,0% (579/793) | −0,1 | Thấp ở cả hai bản |

## Class

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm) | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| Class 1 | class của nhãn | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 | Mất 21 hộp |
| Class 2 | class của nhãn | 91,0% (202/222) | 91,0% (202/222) | 0,0 | Mất 0 hộp |
| Class 3 | class của nhãn | 80,6% (125/155) | 80,6% (125/155) | 0,0 | Mất 0 hộp |
| Class 4 | class của nhãn | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 | Mất 14 hộp |
| Class 5 | class của nhãn | 84,5% (441/522) | 44,3% (231/522) | −40,2 | **Suy giảm nhiều nhất** |
| Class 5, 10–40 m | class 5 và 10 ≤ khoảng cách < 40 | 90,3% (325/360) | 31,9% (115/360) | −58,3 | Chứa toàn bộ 210 hộp mất của class 5 |
| Class 1–4, 10–40 m | cùng khoảng cách, trừ class 5 | 85,1% (2953/3471) | 84,5% (2932/3471) | −0,6 | Cùng khoảng cách nhưng gần như không giảm |
| Class 5, < 20 m, ≥ 20 điểm | gần và đủ điểm | 95,1% (116/122) | 28,7% (35/122) | −66,4 | Thiếu điểm hay ở xa không giải thích được |

## Số điểm LiDAR trong hộp nhãn

Theo `n_points` với `src=label` trong `support.csv`.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm) | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| 0 điểm | số điểm trong hộp | 7,1% (46/649) | 6,9% (45/649) | −0,2 | Rất thấp ở cả hai bản |
| 1–7 điểm | số điểm trong hộp | 11,3% (27/239) | 10,9% (26/239) | −0,4 | Rất thấp ở cả hai bản |
| < 8 điểm | số điểm trong hộp | 8,2% (73/888) | 8,0% (71/888) | −0,2 | Gộp hai lát trên |
| 8–19 điểm | số điểm trong hộp | 93,8% (1010/1077) | 91,5% (985/1077) | −2,3 | Mất 25 hộp |
| 20–49 điểm | số điểm trong hộp | 91,5% (1353/1479) | 85,3% (1262/1479) | −6,2 | Mất 91 hộp |
| 50–199 điểm | số điểm trong hộp | 95,3% (1545/1622) | 88,8% (1440/1622) | −6,5 | Mất 105 hộp |
| ≥ 200 điểm | số điểm trong hộp | 97,3% (1702/1750) | 96,0% (1680/1750) | −1,3 | Mất 22 hộp |
| ≥ 8 điểm | số điểm trong hộp | 94,6% (5610/5928) | 90,5% (5367/5928) | −4,1 | Chứa 243/245 hộp mất thêm |

## Thời gian và khoảng đứt dữ liệu

“Gần khoảng đứt” là 2 frame trước và 2 frame sau mỗi khoảng đứt. Chỉ tính sequence 02–05 vì sequence 01 không có khoảng đứt.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm) | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| Đầu (frame 0–19) | 5 sequence | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 | Mất 117 hộp |
| Giữa (frame 20–39) | 5 sequence | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 | Mất 86 hộp |
| Cuối (frame 40–59) | 5 sequence | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 | Mất 42 hộp |
| Gần khoảng đứt | seq 02–05 | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 | Giảm nhiều hơn lát xa |
| Xa khoảng đứt | seq 02–05 | 80,5% (3284/4077) | 77,6% (3165/4077) | −2,9 | Recall thấp hơn lát gần |
| Gần khoảng đứt, trừ class 5 | seq 02–05 | 90,8% (884/974) | 90,8% (884/974) | 0,0 | **Không giảm** |
| Xa khoảng đứt, trừ class 5 | seq 02–05 | 80,3% (3059/3809) | 79,6% (3032/3809) | −0,7 | Mất 27 hộp |

Nhìn riêng, lát gần khoảng đứt giảm mạnh hơn. Bỏ class 5 thì mức giảm bằng 0, nên khoảng đứt không giải thích được chênh lệch v1 → v2.

**Theo từng sequence.** Không sequence nào có lát gần khoảng đứt giảm theo cùng một kiểu:

| Sequence | Gần khoảng đứt v1 → v2 (a/b) | Xa khoảng đứt v1 → v2 (a/b) | Nhận xét |
| --- | --- | --- | --- |
| sequence_02 | 91,9% (114/124) → 88,7% (110/124), −3,2 | 91,4% (873/955) → 86,0% (821/955), −5,4 | Lát xa giảm nhiều hơn lát gần |
| sequence_03 | 82,9% (218/263) → 76,0% (200/263), −6,8 | 73,0% (651/892) → 70,1% (625/892), −2,9 | Lát gần giảm nhiều hơn |
| sequence_04 | 89,9% (161/179) → 82,7% (148/179), −7,3 | 76,3% (949/1243) → 74,3% (923/1243), −2,1 | Lát gần giảm nhiều hơn |
| sequence_05 | 93,0% (475/511) → 91,0% (465/511), −2,0 | 82,2% (811/987) → 80,6% (796/987), −1,5 | Gần như bằng nhau |

Ở cả 4 sequence, recall lát gần khoảng đứt đều **cao hơn** lát xa ở cả hai bản. Không có dấu hiệu khoảng đứt làm mô hình sót nhiều hơn.

**Vị trí trong từng sequence.** Recall phần cuối thấp hơn khi gộp, nhưng không phải sequence nào cũng vậy:

| Sequence | Đầu (0–19) v1 / v2 | Giữa (20–39) v1 / v2 | Cuối (40–59) v1 / v2 |
| --- | --- | --- | --- |
| sequence_01 | 91,8% (458/499) / 87,2% (435/499) | 92,4% (427/462) / 85,7% (396/462) | 77,9% (546/701) / 74,0% (519/701) |
| sequence_02 | 90,8% (505/556) / 84,9% (472/556) | 92,6% (299/323) / 88,2% (285/323) | 91,5% (183/200) / 87,0% (174/200) |
| sequence_03 | 93,5% (458/490) / 88,0% (431/490) | **59,3% (181/305) / 54,4% (166/305)** | **63,9% (230/360) / 63,3% (228/360)** |
| sequence_04 | **74,1% (401/541) / 70,1% (379/541)** | **74,7% (426/570) / 72,3% (412/570)** | 91,0% (283/311) / 90,0% (280/311) |
| sequence_05 | 90,0% (605/672) / 88,2% (593/672) | 92,4% (475/514) / 90,1% (463/514) | **66,0% (206/312) / 65,7% (205/312)** |

Các ô in đậm thấp ở **cả hai bản**, và v2 chỉ kém v1 từ 0,3 đến 4,9 điểm. Recall phần cuối thấp khi gộp là do sequence 03 và 05, không phải quy luật chung theo thời gian. Các ô này trùng với những đoạn nhiều track cùng bị sót ở dưới.

**Các đoạn nhiều track cùng bị sót.** Có các frame mà cả hai bản cùng sót từ 50% số hộp trở lên (xét frame có ít nhất 5 nhãn):

| Sequence | Frame |
| --- | --- |
| sequence_03 | 22, 23, 24, 25, 26, 27, 28, 29, 30, 39, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50 |
| sequence_04 | 10, 11, 12, 24 |
| sequence_05 | 45, 46, 47 |

Các frame này có 504 hộp nhãn. Cả hai bản cùng sót 340 hộp, trong đó 294 hộp có 0 điểm LiDAR. Phần lớn các frame không nằm sát khoảng đứt.

Đo thêm thì các đoạn này tách thành hai nguyên nhân khác nhau.

**1. Lệch frame nhãn (hướng PRC): sequence_03, frame 22–30.** Nhãn chỉ khớp 7,6% (9/118) với dự đoán v1 cùng frame, nhưng khớp 93,2% (110/118) với dự đoán v1 của **frame kế tiếp**. Nhãn ở đoạn này mang nội dung của frame sau một nhịp.

**2. Mất điểm LiDAR theo cung (hướng SNS).** Một cung liên tục quanh xe không có điểm nào, trong khi các frame khác của cùng sequence có điểm ở đó.

| Sequence | Frame | Độ rộng cung | Hộp nhãn trong cung | Số hộp có 0 điểm | Recall v1 | Recall v2 |
| --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 40–54 | khoảng 120° | 76 | 71 | 10,5% (8/76) | 10,5% (8/76) |
| sequence_03 | 38–50 | khoảng 110° | 125 | 123 | 5,6% (7/125) | 5,6% (7/125) |
| sequence_04 | 10–24 | khoảng 110° | 216 | 214 | 11,6% (25/216) | 11,6% (25/216) |
| sequence_05 | 38–52 | khoảng 120° | 115 | 97 | 21,7% (25/115) | 21,7% (25/115) |

Gộp lại, các cung này có 532 hộp nhãn, 505 hộp có 0 điểm. Hai đoạn trên giải thích 576/1133 hộp mà cả hai bản cùng sót (467 do mất cung, 109 do lệch frame). Cả hai đều không gây ra chênh lệch v1 → v2, vì hai bản bị ảnh hưởng như nhau.

## Lát làm thay đổi kết luận

Nhìn riêng, ba lát dưới đây đều có vẻ chỉ ra một nguyên nhân. Khi tách class 5 ra, mức giảm gần như mất hết, nên class 5 mới là lát quyết định kết luận.

| Lát nhìn riêng | v2 − v1 khi nhìn riêng | Kết luận sai nếu chỉ nhìn lát này | Cùng lát, trừ class 5 | Cùng lát, chỉ class 5 |
| --- | --- | --- | --- | --- |
| Gần khoảng đứt (seq 02–05) | −4,2 (968 → 923 / 1077) | Lỗi quy trình quanh khoảng đứt (PRC) | 0,0 (884 → 884 / 974) | −43,7 (84 → 39 / 103) |
| 10–40 m | −6,0 (3278 → 3047 / 3831) | v2 kém ở tầm trung | −0,6 (2953 → 2932 / 3471) | −58,3 (325 → 115 / 360) |
| Hướng 180–360° quanh xe (phía sau) | −6,3 (2755 → 2543 / 3343) | Lỗi cảm biến hoặc góc nhìn phía sau | −0,6 (2388 → 2370 / 2907) | −44,5 (367 → 173 / 436) |

Hướng tính từ tâm hộp nhãn theo quy ước của `cat_lat.py`: 0° là phía trước xe (−y), 90° là bên trái (+x). Lát 270–315° giảm mạnh nhất theo hướng: 83,9% (354/422) xuống 69,7% (294/422). Nếu bỏ class 5 ra khỏi các lát này, đánh giá "v2 kém đều trên mọi mặt" sẽ đổi thành "v2 kém ở **một class**". Kết luận thứ hai kéo theo một khuyến nghị khác hẳn.

## IDSW và Frag theo class (số đếm, báo riêng)

| Class | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- |
| 1 | 39 → 66 | 143 → 149 |
| 2 | 8 → 10 | 7 → 7 |
| 3 | 0 → 0 | 4 → 4 |
| 4 | 2 → 11 | 33 → 37 |
| 5 | 0 → 7 | 20 → 28 |
| Tổng | 49 → 94 | 207 → 225 |

Khác với recall, trong 45 lần IDSW tăng thêm, class 1 chiếm 27 và class 4 chiếm 9. Class 5 chỉ chiếm 7. Vì vậy, lỗi bỏ sót class 5 và lỗi đổi ID phải xem như hai vấn đề riêng, không gộp thành một nguyên nhân.

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5: 84,5% (441/522) xuống 44,3% (231/522), giảm 40,2 điểm. Recall class 5 giảm ở cả 5 sequence. Hướng nghi ngờ là mô hình (MDL), vì v1 vẫn khớp được các hộp này với cùng nhãn và cùng điểm LiDAR. Đây là giả thuyết ở mức lát, không dùng để gán mã hàng loạt ở T4.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Hộp dưới 8 điểm LiDAR: v1 8,2% (73/888), v2 8,0% (71/888). Lát này chiếm 815/1133 hộp mà cả hai bản cùng sót, nhưng chỉ 2/245 hộp mất thêm. Nó kéo recall chung xuống, không gây ra chênh lệch giữa v1 và v2.

## Giới hạn

Mẫu số và class lấy từ nhãn được giao, chưa phải nhãn chuẩn. Nhãn sai class hoặc nhãn thừa có thể làm lệch từng lát.

## Dùng công cụ AI

Coach cho phép dùng AI trên số tổng hợp. AI viết script `cat_lat.py` và `goi_y_t4.py`, chạy trên máy của nhóm và soạn tệp này. Cách nhóm kiểm lại: Vũ Văn Long (P1) chạy lại `cat_lat.py` trên máy riêng với gói `student_pack` của nhóm. Mọi tử số và mẫu số trong tệp trùng với kết quả in ra. Các lát gộp (10–40 m, hướng 180–360°) được cộng tay từ các lát con, rồi đối chiếu tổng mẫu số với tổng của lát "trừ class 5" và lát "chỉ class 5" (3471 + 360 = 3831; 2907 + 436 = 3343).