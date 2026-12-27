# CareerPath IT – Prototype hỗ trợ phát triển lộ trình nghề nghiệp

## 1. Giới thiệu
CareerPath IT là prototype web minh họa công cụ hỗ trợ sinh viên ngành Công nghệ thông tin khám phá nghề nghiệp, tự đánh giá kỹ năng, thiết lập mục tiêu, xem lộ trình tham khảo và theo dõi tiến độ.

## 2. Công nghệ
- HTML5: cấu trúc giao diện.
- CSS3: bố cục, màu sắc và responsive.
- JavaScript: xử lý tương tác.
- LocalStorage: lưu dữ liệu trên trình duyệt hiện tại.

## 3. Cách chạy
1. Giải nén thư mục.
2. Mở `index.html` bằng Chrome, Edge hoặc Firefox.
3. Không cần cài đặt cơ sở dữ liệu hoặc máy chủ.

## 4. Các màn hình
1. Tổng quan.
2. Khám phá nghề nghiệp.
3. Đánh giá kỹ năng.
4. Mục tiêu nghề nghiệp.
5. Lộ trình phát triển.
6. Theo dõi tiến độ.
7. Tài liệu và hồ sơ.

## 5. Chức năng
- Chuyển màn hình bằng menu bên trái.
- Tìm kiếm và lọc nghề nghiệp.
- Chọn mức tự đánh giá cho 8 nhóm kỹ năng.
- Lưu mục tiêu và nghề nghiệp mong muốn.
- Hiển thị lộ trình tham khảo theo nghề đã chọn.
- Đánh dấu nhiệm vụ và tự tính tiến độ.
- Lưu hồ sơ, mục tiêu, kỹ năng và tiến độ bằng LocalStorage.

## 6. Điều chỉnh theo khảo sát người dùng
- Bản demo được rà soát theo 147 phản hồi khảo sát sinh viên CNTT.
- Bổ sung phần tóm tắt nhu cầu khảo sát ở màn hình Tổng quan.
- Bổ sung các hướng nghề AI/Machine Learning, An toàn thông tin và Mạng/Điện toán đám mây.
- Bổ sung lộ trình tham khảo tương ứng cho các hướng nghề mới.
- Giữ nguyên cấu trúc 7 màn hình và phong cách giao diện ban đầu.
- Các tỷ lệ khảo sát hiển thị trong demo là số liệu tổng hợp từ tệp khảo sát; dữ liệu hồ sơ, kỹ năng và tiến độ của người dùng vẫn là dữ liệu nhập thử trên trình duyệt.

## 7. Dữ liệu mẫu và giới hạn
Dữ liệu nghề nghiệp, kỹ năng, mục tiêu mặc định và lộ trình trong bản này là dữ liệu minh họa, chưa phải kết quả khảo sát chính thức. Cần thay thế/điều chỉnh sau khi có dữ liệu khảo sát thực tế và tài liệu nghề nghiệp được kiểm chứng.

Prototype chưa có đăng nhập thật, máy chủ, cơ sở dữ liệu dùng chung hoặc chức năng đồng bộ giữa các thiết bị. LocalStorage chỉ lưu trên trình duyệt và thiết bị đang sử dụng.

## 8. Cấu trúc thư mục
- `index.html`: nội dung và cấu trúc 7 màn hình.
- `style.css`: thiết kế giao diện và responsive.
- `app.js`: dữ liệu minh họa và xử lý chức năng.
- `README.md`: hướng dẫn sử dụng.
