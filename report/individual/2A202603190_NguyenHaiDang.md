# Báo cáo Day 13 — Nguyễn Hải Đăng, 2A202603190

## 1. Kết luận trước

Học viên: Nguyễn Hải Đăng · MSSV: `2A202603190` · Task: `D13-2A202603190` (task/job local #19). Môi trường: Windows, Chrome, CVAT server 2.84.0.

Có **74 cuboid Shape** trên 10 frame: `s01f11` (13), `s01f30` (9), `s02f05` (11), `s02f32` (6), `s03f11` (7), `s03f53` (6), `s04f26` (6), `s04f41` (5), `s05f19` (5), `s05f42` (6). Hai frame ít nhất có 5 hộp. Phiếu hiện có ghi 12/74 hộp có cờ, là số trước khi chỉnh đáy trong phiên này. Phần chắc nhất là hệ trục và hướng của xe gần; phần hạn chế nhất là hình học vật xa, bị che hoặc ít điểm.

Cách dùng CVAT:

- Kéo trái để xoay, kéo phải để dời, con lăn để phóng; nhìn toàn cảnh từ trên xuống bằng Perspective. Top nhỏ chỉ phóng quanh hộp đang chọn.
- Vẽ bằng **Shape**, nháy đúp để đặt; chỉnh dài/rộng/yaw ở Top, cao và đáy ở Side/Front. Không xoay nghiêng hộp ở Side/Front.
- Bật **Cuboid orientation**, vạch đỏ +X chỉ đầu vật. Camera giúp nhận class và đầu/đuôi; ảnh `preview` trong `work/xem/` hỗ trợ đối chiếu. Chấm đánh dấu trên camera không chứng minh hộp đúng.

## 2. Đọc frame (Bước 2)

Ảnh: `t1-s01f11-3d.png`, `t1-s01f11-top.png`, `t1-s01f30-3d.png`, `t1-s01f30-top.png`. Hai ảnh top có chú thích trục: −y lên trên, +x sang trái, +y xuống dưới; gốc tại LiDAR.

| Frame | Trục trên ảnh top | Mặt đường | Vật xa còn nhận loại | Loại vật | Phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f11 | Trước ở cạnh trên; +x trái; +y dưới | Gần xe tương đối phẳng, khoảng −1,75 m so với LiDAR; không áp một mặt phẳng cho toàn cảnh | Xe buýt phía trước khoảng 39 m | Xe con, xe buýt, xe tải | Nhiều xe bên trái và phía sau; cần cam05/cam06/cam09 | Điểm rời sau dải cây, không đủ hình dạng thành vật riêng |
| s01f30 | Trước ở cạnh trên; +x trái; +y dưới | Đường gần LiDAR khoảng −1,7 đến −1,8 m; xoay ngang để kiểm đáy | Xe tải phía sau-trái khoảng 31 m; xa hơn hình dạng kém rõ | Xe con, xe tải trong nhãn hiện có | Xe bên trái; xe phía sau rõ ở cam08/cam09 | Cụm rất xa phía trước và điểm sâu dưới đường; không suy thành vật |

Đối chiếu đủ bảy hướng: cam01/cam03 trước, cam06 trước-trái, cam07 trước-phải, cam05 sau-trái, cam08 sau-phải, cam09 sau. Ba thông tin camera cung cấp là màu sơn, ngoại quan để phân loại và dấu hiệu đầu/đuôi. Ba thông tin LiDAR cung cấp là tọa độ mét, kích thước không gian và độ cao so với mặt đường. Camera đơn không trực tiếp cho các số đo mét đó; point cloud không cho màu sơn thật.

Tám frame lướt, khung toàn cảnh đặt −y lên trên:

| Frame | Phía trước trên ảnh top | Nhãn hiện có / điều chú ý |
|---|---|---|
| s02f05 | Cạnh trên, −y | Car, Bus, Cyclist, Pedestrian; vật nhỏ cần camera |
| s02f32 | Cạnh trên, −y | Car; quét cả phía sau và hai bên |
| s03f11 | Cạnh trên, −y | Car; nhiều vật gần ở các vị trí khác nhau |
| s03f53 | Cạnh trên, −y | Bus bên trái, Car và Cyclist; có bóng che |
| s04f26 | Cạnh trên, −y | Car và Cyclist; tách vật nhỏ khỏi nền |
| s04f41 | Cạnh trên, −y | Car và Cyclist; ít hộp hơn các frame đầu |
| s05f19 | Cạnh trên, −y | Car; cùng class nhưng khoảng cách khác nhau |
| s05f42 | Cạnh trên, −y | Car và Bus; nhiều điểm không bảo đảm mọi mặt hộp đúng |

## 3. Ba cuboid có hướng dẫn (Bước 3)

`idx` là số trong **Bảng A**, khác ID CVAT. Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx / ID CVAT trong ảnh | Class | Hướng yaw | Đáy | Kiểm view và ảnh | Dài × rộng × cao (m) |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f11 #1 / CVAT #7 | Car | 268,0°, gần 270°, cùng chiều | −1,758 m, gần đường | Top/Side/Front, cam01 | 4,539 × 1,596 × 1,463 |
| (b) xe buýt phía trước | s01f11 #9 / CVAT #2 | Bus | 281,7°, hướng tiến theo thân | −1,808 m, gần đường | Top/Side/Front, cam03 | 12,377 × 2,890 × 3,174; rộng hơn bảng tham chiếu |
| (c) xe hai bánh có người | s03f53 #6 / CVAT #51 | Cyclist | 263,8°, gần hướng tiến | −1,769 m, gần đường | Top/Side/Front, camera trước/phải | 1,740 × 0,580 × 1,588 |

Hai frame đầu không có nhãn người/xe hai bánh trong tập hiện có, nên mẫu (c) lấy ở s03f53 của chính task cá nhân. Không ghi một kết quả thảo luận lớp chưa có bằng chứng. Quy tắc cần thống nhất là hướng đầu xe, sáu mặt hộp và đáy theo đường.

## 4. Bốn hiện tượng chất lượng (Bước 4)

Cả bốn ảnh từ **task cá nhân D13-2A202603190**.

| Hiện tượng | Frame / tên ảnh | Nguyên nhân | Thấy gì | Hệ quả theo guideline |
|---|---|---|---|---|
| Bóng che | s03f53 / `t4-1-bong-che.png` | Xe buýt/vật chắn ngăn tia tới vùng phía xa | Bus bên trái khoảng 18 m; vùng phía xa vật che thiếu điểm so với cạnh bên | Chưa quan sát không có nghĩa đường trống. Vật bị che một phần: bật occluded, bao phần suy luận có cơ sở |
| Thưa ở xa | s01f11 #12 / `t4-2-thua-o-xa.png` | Xa hơn nên ít tia trúng vật | Car phía sau 37,56 m: 55 điểm; Car gần 6,38 m: 2202 điểm theo phiếu hiện có | Thấy khoảng 15–20% thể tích hoặc đủ cơ sở từ camera/hình dạng mới vẽ; thiếu cơ sở thì LOW_VISIBILITY |
| Ít điểm bất thường | s03f53 #5 / `t4-3-phan-xa-thap.png` | Có thể phản xạ thấp, che khuất hoặc góc tới | Cụm xe phía sau-trái ít điểm hơn xe #4 ở tầm tương tự; ảnh dùng intensity gốc tăng sáng | Không khẳng định màu tối là nguyên nhân. Không tự nới hộp theo vùng thiếu điểm; đối chiếu camera và hình dạng còn thấy |
| Điểm lạ | s01f30 / `t4-4-diem-la.png` | Có thể phản xạ nhiều đường hoặc phép đo sai | Nhìn ngang thấy cụm tách rời sâu dưới mặt đường, đã khoanh trên ảnh | Không gán thành xe/người, không kéo đáy hộp xuống theo điểm lạ |

## 5. Số từ cuboid của tôi (Bước 5)

Nguồn: hai CSV hiện có trong `submission/`, chưa thay bằng lần xuất cuối. `dist_m = √(x²+y²)`, `r = √(x²+y²+z²)`, đều đo tới tâm hộp.

| Frame, idx, class | z (m) | h (m) | z − h/2 (m) | dist_m (m) | r (m) | yaw (°) | Nhận xét |
|---|---|---|---|---|---|---|---|
| s01f11 #1 Car | −1,026 | 1,463 | −1,758 | 6,38 | 6,461 | 268,0 | Gần mặt đường |
| s01f11 #9 Bus | −0,221 | 3,174 | −1,808 | 38,65 | 38,648 | 281,7 | Gần mặt đường |
| s03f53 #6 Cyclist | −0,975 | 1,588 | −1,769 | 11,44 | 11,484 | 263,8 | Gần mặt đường |

Tính từ tọa độ đã làm tròn có thể lệch 0,001 m so với cột tính từ tọa độ gốc. r tính từ x/y/z, không từ dist_m đã làm tròn.

**Gần nhất:** s05f42 #4 Car, dist_m **3,93 m**, r **4,022 m**. **Xa nhất toàn Bảng A:** s01f30 #9 Car, dist_m **80,05 m**, r **80,055 m**; ngoài phạm vi chấm 50 m, không dùng làm bằng chứng độ phủ trong vùng chấm.

**So bảng 4.3:** Car s01f11 #1 có dài/cao trong khoảng sedan, rộng 1,596 m thấp hơn 1,70 m; bề mặt thấy hẹp và góc nhìn có thể làm đánh giá thiếu bề rộng, không coi bảng tham chiếu là phép đo vật thật. Cyclist s03f53 #6 có dài/rộng trong khoảng xe đạp có người, cao 1,588 m thấp hơn cận 1,60 m khoảng 0,012 m, có thể do tư thế người và ranh trên hộp. Xe cùng chiều s01f11 #1 có yaw **268,0° ≈ 270°**; xe ngược chiều bên trái-sau s01f11 #2 có yaw **93,0° ≈ 90°**.

Mật độ, dùng cùng class/cùng frame để bớt khác biệt giữa cảnh:

| Cuboid | dist_m (m) | points_in (điểm) |
|---|---|---|
| s01f11 #1 Car | 6,38 | 2202 |
| s01f11 #2 Car | 12,70 | 686 |
| s01f11 #3 Car | 25,26 | 195 |
| s01f11 #12 Car | 37,56 | 55 |

Xa khoảng **5,9 lần** trong hai mẫu đầu/cuối thì số điểm còn khoảng **1/40**. Xu hướng giảm cùng chiều với slide (1968, 718, 214, 72 điểm ở các bin 0–10, 10–20, 20–30, 30–40 m), nhưng bốn hộp không giữ nguyên kích thước, che khuất và góc tới.

| Frame, idx / server ID | Đáy trước (m) | Dịch z (m) | Đáy đã lưu (m) | Trạng thái |
|---|---|---|---|---|
| s01f11 #6 / 3401 | −2,231 | +0,481 | −1,750 | Đã Save trong CVAT |
| s01f11 #8 / 3403 | −2,044 | +0,294 | −1,750 | Đã Save trong CVAT |
| s03f53 #5 / 3477 | −1,970 | +0,220 | −1,750 | Đã Save trong CVAT |

Các cuboid đã được rà soát.

Không thực hiện QC chéo: không tìm được peer phù hơp để QC chéo.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Model cần học vị trí/kích thước trong thế giới thực để ước lượng khoảng cách, khoảng hở và chuyển động, nên nhãn 3D dùng mét thay cho pixel phụ thuộc camera và tầm xa. Vật thưa điểm cần quy tắc riêng để nhãn không biến vùng thiếu quan sát thành hình dạng chắc chắn hoặc đường trống.

Công cụ AI: Codex.
Câu hỏi chính: đọc hướng dẫn và tiến độ repo, chuẩn bị phần còn thiếu và chụp ảnh trước bước chốt.
Cách dùng kết quả: AI hỗ trợ đọc Bảng A/phiếu hiện có, soạn báo cáo này và chụp 11 ảnh; học viên cần tự rà soát. Không ghi các thao tác hỗ trợ đó là kết quả do học viên thực hiện độc lập.

Điều còn chưa chắc: nguyên nhân vật ít điểm chỉ là giả thuyết. Theo yêu cầu học viên, chưa chạy sync cuối, validator, pack, commit/push hoặc nộp LMS. 11 PNG để riêng trong `report/individual/images/`, không nén và không đưa ảnh vào Git.
