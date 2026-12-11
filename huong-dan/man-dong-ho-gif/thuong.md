## Lần đầu sử dụng
1. Nối dây theo **sơ đồ chân**, cắm nguồn USB cho mạch.
2. Màn hình hiện màn khởi động khoảng 3 giây, rồi hiện **thông tin WiFi**.
3. Trên điện thoại, vào **Cài đặt WiFi**, kết nối mạng **DONG-HO-GIF** (không có mật khẩu).
4. Mở trình duyệt (Chrome, Safari…), vào địa chỉ **192.168.4.1**.
5. Bấm **Chọn ảnh / GIF / video**, chọn file. Video chọn được số hình/giây và độ dài (tới 60 giây).
6. Bấm **Gửi sang ESP32**. Màn hình phát GIF lặp lại liên tục, tắt máy mở lại vẫn còn.

## Cảm ứng
- **Chạm màn**: hiện thông tin WiFi để gửi ảnh mới.
- Chạm lần nữa (hoặc chờ 6 giây): quay lại phát GIF.

## Chỉnh màn (nếu hình bị sai)
1. Trên trang 192.168.4.1, mở mục **Chỉnh màn**.
2. Tick **Đảo màu** nếu màu bị âm bản, **Đổi đỏ / xanh dương** nếu sai màu, **Lật ngang / Lật dọc** nếu hình bị ngược.
3. **Lệch dọc**: đa số màn là **20**; màn có dải nhiễu trên cùng thì để **0**.
4. **Chiều cao**: đa số là **280**; còn rác ở đáy thì thử **284 / 286 / 288**.
5. Bấm **Lưu và xem khung kiểm tra**: máy khởi động lại và hiện khung 4 góc để bạn xem đã đúng chưa.

## Lưu ý
- GIF dài được trang tự bỏ bớt khung cho vừa bộ nhớ (tối đa khoảng 10MB).
- Đèn nền màn nối thẳng **3V3** (bản này không chỉnh độ sáng).
- Muốn **album nhiều GIF**, **đồng hồ nổi trên video**, **lịch âm**, **thời tiết**: dùng **Bản Pro**.
