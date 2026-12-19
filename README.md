# Mi Band GPS Navigator 1.0

Web app thử nghiệm cho iPhone:
- OpenStreetMap hiển thị bản đồ
- Nominatim tìm địa chỉ
- OSRM tính tuyến đường lái xe và các bước rẽ
- GPS iPhone cập nhật vị trí khi trang đang mở
- Mở Apple Maps tại điểm đến

## Cài đặt
1. Giải nén thư mục này.
2. Đưa toàn bộ nội dung lên một website HTTPS (ví dụ GitHub Pages).
3. Mở địa chỉ website bằng Safari trên iPhone.
4. Chọn Chia sẻ > Thêm vào MH chính.
5. Mở biểu tượng Mi GPS Nav, cho phép truy cập vị trí khi dùng ứng dụng.

## Lưu ý quan trọng
- Đây là PWA, không phải ứng dụng iOS native.
- Cần internet và trang phải mở để theo dõi GPS trong bản 1.0.
- Máy chủ Nominatim/OSRM công cộng có giới hạn, không có SLA; không dùng cho dịch vụ thương mại hoặc phụ thuộc an toàn.
- Không có tích hợp Bluetooth trực tiếp với Mi Band 9 Active. Không cam kết thông báo/rung tự động trên vòng tay.
- Tính khoảng cách tới điểm rẽ theo tọa độ điểm maneuver, chỉ mang tính thử nghiệm; cần kiểm thử thực địa.
- Bản đồ © OpenStreetMap contributors.
