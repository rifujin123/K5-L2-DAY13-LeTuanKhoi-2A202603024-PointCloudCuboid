# Báo cáo Day 13 — Lê Tuấn Khôi, 2A202603024

## 1. Kết luận trước

Tôi làm task D13-2A202603024 trên Windows, Microsoft Edge, CVAT 2.83. Mười frame của tôi là s01f12, s01f49, s02f00, s02f32, s03f07, s03f59, s04f07, s04f46, s05f04 và s05f24. Người tôi sẽ đổi kiểm cùng có MSSV 2A202603056; hiện tôi chưa thực hiện đối chiếu.

Bảng A hiện có 75 cuboid. Hai frame ít cuboid nhất là s03f59 và s05f04, mỗi frame có 5 hộp. Ở frame đầu s01f12 có nhiều xe xa nên tôi khó phân biệt rõ các cụm điểm. Phiếu tự kiểm đang gắn cờ 20/75 cuboid. Tôi thấy mình làm tốt hơn khi vật ở gần; phần tôi còn yếu là ước lượng kích thước và đọc vật ở xa.

Trong CVAT, tôi xoay góc nhìn để quan sát point cloud, tạo cuboid bằng Shape và nháy đúp để đặt hộp. Tôi căn hộp ở Top và Side, bật Cuboid orientation để kiểm hướng. Tôi cũng dùng preview để đối chiếu hộp với ảnh camera. Lần sau tôi sẽ kiểm thêm Front để chắc chiều cao và đáy hộp.

## 2. Đọc frame

Hai frame đọc kỹ là s01f12 và s01f49. Theo hệ tọa độ VF, phía trước xe là −y, +x hướng sang trái và +y hướng ra sau. Trên hai frame, mặt đường nhìn khá phẳng; độ cao mặt đường theo tọa độ khoảng −1,7 m so với LiDAR. Ở s01f12, tôi nhận ra một xe ở khoảng 70 m, nhưng đó là quan sát xa chứ không phải hộp đã gán nhãn; phạm vi gán nhãn của lab tối đa 50 m. Tôi thấy Car, Truck, Bus, Cyclist và Pedestrian. Có nhiều cụm điểm ở xa tôi chưa đọc chắc.

| Frame | Hướng và mặt đường | Vật xa nhất đọc được | Vật thấy / ghi chú |
|---|---|---|---|
| s01f12 | Phía trước −y; +x sang trái; +y ra sau. Đường khá phẳng, z khoảng −1,7 m. | Xe, khoảng 70 m | Có Car, Truck, Bus, Cyclist và Pedestrian; nhiều cụm xa khó phân biệt. Ảnh: t1-s01f12-3d.png, t1-s01f12-top.png. |
| s01f49 | Cùng quy ước trục; đường nhìn khá phẳng. | Tôi chưa ghi riêng khoảng cách xa nhất của frame này. | Có các loại xe và người như trên; tôi chưa ghi được cụm khó đọc cụ thể. Ảnh: t1-s01f49-3d.png, t1-s01f49-top.png. |

Camera giúp tôi nhận ra màu sắc, loại xe và hướng đầu xe. LiDAR cho tôi biết cụm điểm, tọa độ 3D và khoảng cách theo mét. Camera chỉ cho vị trí tương đối trong ảnh; để đo vị trí theo mét tôi dựa vào LiDAR.

Tám frame còn lại cũng theo quy ước phía trước là −y. Tôi không ghi nhận điều gì lạ riêng trong các frame đó.

| Frame | Phía trước | Điều lạ |
|---|---|---|
| s02f00 | −y | Không ghi nhận riêng. |
| s02f32 | −y | Không ghi nhận riêng. |
| s03f07 | −y | Không ghi nhận riêng. |
| s03f59 | −y | Không ghi nhận riêng. |
| s04f07 | −y | Không ghi nhận riêng. |
| s04f46 | −y | Không ghi nhận riêng. |
| s05f04 | −y | Không ghi nhận riêng. |
| s05f24 | −y | Không ghi nhận riêng. |

## 3. Ba cuboid có hướng dẫn

Tôi chọn xe con gần, xe buýt và người đi bộ ở frame s01f12. Các số dưới đây lấy từ Bảng A.

| Vật | Frame, idx | Class | Hướng | Đáy | Kích thước |
|---|---|---|---|---|---|
| Xe con gần | s01f12, #1 | Car | yaw 272,2°, gần hướng cùng chiều | z đáy −1,766 m, sát mặt đường | 5,175 × 2,129 × 1,687 m; trong khoảng Car |
| Xe buýt | s01f12, #4 | Bus | yaw 281,5° | z đáy −1,770 m, sát mặt đường | 13,202 × 2,923 × 3,409 m; trong khoảng Bus |
| Người đi bộ | s01f12, #9 | Pedestrian | yaw 0° | z đáy −1,407 m | 0,411 × 0,619 × 1,706 m; trong khoảng Pedestrian |

Tôi đã kiểm tra các hộp ở Top, Side, Front và đối chiếu với ảnh. Phiếu tự kiểm vẫn báo 592 điểm sát ngoài mép hộp Pedestrian s01f12 #9; tôi cần xem ảnh để xác định đó là hộp hơi chật hay vật bên cạnh.

Tôi không ghi lại cụ thể điểm lệch giữa hộp của mình và các bạn trong vòng hiệu chuẩn. Khi gặp cụm xa hoặc quá thưa, tôi không tự đoán class hay kích thước; nếu không đủ điểm để xác định vật thì tôi bỏ qua và ghi nhận là khó quan sát.

## 4. Bốn hiện tượng chất lượng

Nguyên nhân dưới đây là giả thuyết. Ảnh chụp sẽ được bổ sung vào thư mục ảnh theo đúng tên.

| Hiện tượng | Frame, nguồn và ảnh | Giả thuyết | Thấy gì trên point cloud | Cách gán nhãn |
|---|---|---|---|---|
| Bóng che | s02f00, task cá nhân; t4-1-bong-che.png | Xe buýt gần có thể che LiDAR khỏi vùng phía sau. | Sau vật che có vùng rất ít hoặc không có điểm. | Không gán vật chỉ dựa trên suy đoán. Nếu còn thấy đủ vật để xác định hộp thì đánh dấu occluded và bao phần suy ra được. |
| Điểm thưa ở xa | s04f07, task cá nhân; t4-2-thua-o-xa.png | Khoảng cách xa làm số điểm phản hồi giảm. | Xe s04f07 #7 cách 37,41 m, có 59 điểm trong hộp. | Chỉ vẽ khi còn đủ điểm để suy ra hình dạng; theo guideline, vật thưa cần thấy khoảng 15–20% thể tích, nếu không thì bỏ qua/ghi LOW_VISIBILITY. |
| Phản xạ thấp hoặc ít điểm | s04f02, task chung D13-HC485087; t4-3-phan-xa-thap.png | Bề mặt tối hoặc kính có thể phản xạ ít hơn; đây chỉ là giả thuyết. | Số điểm và cường độ phản hồi có thể khác nhau giữa các bề mặt trong cùng cảnh. | Dùng ảnh camera để đối chiếu, không khẳng định nguyên nhân chỉ từ intensity và không nới hộp theo quầng điểm. |
| Điểm lạ | s02f35, task chung D13-HC485087; t4-4-diem-la.png | Chưa rõ nguyên nhân. | Có cụm khoảng 46 điểm ở z khoảng −13,5 m, thấp hơn mặt đường nhiều. | Không gán cụm này thành vật; ghi nhận là điểm bất thường và không đoán class. |

## 5. Số từ cuboid của tôi

Các số đo và điểm LiDAR lấy từ Bảng A và phiếu tự kiểm hiện có.

| Cuboid | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw (°) | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| s01f12 #1 Car | −0,922 | 1,687 | −1,766 | 6,56 | 6,62 | 272,2 | Đáy gần mặt đường −1,7 m. |
| s01f12 #4 Bus | −0,066 | 3,409 | −1,770 | 33,16 | 33,16 | 281,5 | Đáy gần mặt đường; kích thước trong khoảng Bus. |
| s01f12 #9 Pedestrian | −0,554 | 1,706 | −1,407 | 7,62 | 7,64 | 0,0 | Đáy cao hơn mặt đường khoảng 0,29 m; xem lại cảnh báo điểm sát mép. |

Cuboid gần nhất là s05f04 #1 Car: dist_m 3,23 m và r 3,34 m. Cuboid xa nhất đã gán nhãn là s04f07 #7 Car: dist_m 37,41 m và r 37,42 m. Xe tôi nhìn thấy ở khoảng 70 m trong s01f12 nằm ngoài phạm vi gán nhãn tối đa 50 m.

Xe con s01f12 #1 có kích thước 5,175 × 2,129 × 1,687 m; người đi bộ s01f12 #9 có kích thước 0,411 × 0,619 × 1,706 m. Các kích thước này nằm trong khoảng tham khảo của từng class. Xe cùng chiều có yaw gần 270°; ví dụ s01f12 #1 là 272,2°. Xe ngược chiều s02f32 #2 có yaw 88,9°, gần 90°.

| Xe con | dist_m (m) | points_in |
|---|---:|---:|
| s05f04 #1 | 3,23 | 5685 |
| s05f04 #3 | 10,38 | 1122 |
| s02f32 #2 | 20,44 | 433 |
| s04f07 #12 | 31,42 | 132 |

Nhìn chung, xe càng xa thì số điểm trong hộp càng giảm. Trong ví dụ này, khoảng cách tăng từ 3,23 m lên 31,42 m, còn số điểm giảm từ 5685 xuống 132. Xu hướng này giống đường cong trên slide, nhưng số điểm còn tùy kích thước và hướng của từng xe.

Sau khi xem tự kiểm, tôi chỉnh chiều cao một hộp ở s01f12 #8 lên 1,50 m; trong CVAT đó là thẻ số 2. Sau sync, cảnh báo chiều cao của hộp này đã hết. Tôi chưa xác nhận được hộp thứ hai đã sửa theo idx của Bảng A. Tôi chưa chủ động chọn cảnh báo nào để giữ nguyên; các cảnh báo còn lại cần được xem lại trên point cloud. Tôi cũng chưa đổi kiểm với bạn bên cạnh nên chưa có hai con số để ghi.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Nhãn 3D cần đo bằng mét vì model cần học vị trí và kích thước thật của vật; số pixel thay đổi theo camera và khoảng cách. Vật thưa điểm cần quy tắc riêng vì point cloud không cho thấy đủ bề mặt, nên đoán hộp quá mức sẽ làm nhãn không đáng tin; nếu không đủ căn cứ thì tôi bỏ qua.

Tôi có dùng ChatGPT để hỏi cách hiểu cảnh báo selfcheck và đối chiếu idx giữa CVAT với Bảng A. Tôi dùng câu trả lời để tìm đúng hộp, sau đó kiểm tra lại trên CVAT và CSV.

Tôi còn thiếu tự tin khi ước lượng kích thước và nhận dạng vật ở xa. Tại thời điểm viết báo cáo, tôi chưa ghi nhận lỗi nào phát hiện sau hạn.
