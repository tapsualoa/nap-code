## Cách nạp
1. Dùng **máy tính** mở trang này bằng **Chrome** hoặc **Edge**.
2. Cắm mạch ESP32-S3 vào máy tính bằng cáp USB **có dây dữ liệu**.
3. Bấm **Kiểm tra mạch**: trang phải báo đúng **ESP32-S3, 16MB flash, 8MB PSRAM**.
4. Chọn **Bản thường**, bấm **Kết nối mạch & nạp**, chọn cổng của mạch rồi bấm **Kết nối**.
5. Chờ thanh chạy tới 100%, rồi nhấn nút **RST** trên mạch một lần.
- Không kết nối được: giữ nút **BOOT**, nhấn rồi thả **RST**, sau đó thả **BOOT**, rồi bấm nạp lại.
- Mạch có 2 cổng USB-C thì cắm cổng nào cũng được; nếu một cổng không nhận, đổi sang cổng kia.

## Nối dây
1. **Rút điện** mạch trước khi nối.
2. Nối **màn hình** (7 dây) và **cảm ứng** (4 dây) đúng theo bảng **Sơ đồ chân**. Dây nguồn nối **3V3**, không nối 5V.
3. Chân **INT** và **RST** của cảm ứng để trống, không cần nối.
4. **Đèn nền**: chọn **một trong hai cách** dưới đây, không nối cả hai.
- **Cách 1 (dễ nhất):** LEDA (đèn +) nối 3V3 qua **1 trở 100Ω**, LEDK (đèn −) nối GND.
- **Cách 2 (dùng mạch đồng hồ LY736):** nối điểm **ON/OFF** trên mạch vào 3V3, bỏ trống LEDA và LEDK.

## Lần đầu sử dụng
1. Nối dây xong, cắm USB cấp nguồn cho mạch.
2. Màn hình hiện màn khởi động khoảng 3 giây, rồi hiện **thông tin WiFi**.
3. Trên điện thoại, vào **Cài đặt WiFi**, kết nối mạng **DONG-HO-GIF** (không có mật khẩu).
4. Mở trình duyệt (Chrome, Safari…), vào địa chỉ **192.168.4.1**.
5. Bấm **Chọn ảnh / GIF / video**, chọn file. Video chọn được số hình/giây và độ dài (tới 60 giây).
6. Bấm **Gửi sang ESP32**. Màn hình phát GIF lặp lại liên tục, tắt máy mở lại vẫn còn.

## Màn không lên?
- **Màn tối hẳn:** kiểm tra lại dây **đèn nền** (cách 1 hoặc cách 2).
- **Màn sáng trắng, không có hình:** kiểm tra 5 dây **SCK, MOSI, CS, DC, RST**.
- **Chạm không ăn:** kiểm tra 2 dây **SDA, SCL** của cảm ứng.
- Hình bị ngược màu, lật hoặc lệch: xem mục **Chỉnh màn** bên dưới.

## Cảm ứng
- **Chạm màn**: hiện thông tin WiFi để gửi ảnh mới.
- Chạm lần nữa (hoặc chờ 6 giây): quay lại phát GIF.

## Chỉnh màn (nếu hình bị sai)
1. Trên trang 192.168.4.1, mở mục **Chỉnh màn**.
2. Tick **Đảo màu** nếu màu bị âm bản, **Đổi đỏ / xanh dương** nếu sai màu, **Lật ngang / Lật dọc** nếu hình bị ngược.
3. **Lệch dọc**: đa số màn là **20**; màn có dải nhiễu trên cùng thì để **0**.
4. **Chiều cao**: đa số là **280**; còn rác ở đáy thì thử **284 / 286 / 288**.
5. Bấm **Lưu và xem khung kiểm tra**: máy khởi động lại và hiện khung 4 góc để bạn xem đã đúng chưa.
- Phần chỉnh màn chỉ làm trên trang 192.168.4.1 sau khi nạp, trang nạp không có ô chỉnh trước.

## Lưu ý
- **Nạp lại** bản mới thì phần **Chỉnh màn** về mặc định, cần chỉnh lại. GIF đã gửi vẫn còn (trừ khi tick **Xoá sạch bộ nhớ**).
- GIF dài được trang tự bỏ bớt khung cho vừa bộ nhớ (tối đa khoảng 10MB).
- Bản này không chỉnh độ sáng đèn nền.
- Muốn **album nhiều GIF**, **đồng hồ nổi trên video**, **lịch âm**, **thời tiết**: dùng **Bản Pro**.
