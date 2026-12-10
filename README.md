# VTTH Kho

Ứng dụng Android hỗ trợ cập nhật hiện trường kho vật tư thu hồi: ảnh kho, ảnh vị trí, mô tả, đánh giá và hạng mục lưu trữ. App là công cụ hỗ trợ hiện trường, không thay thế giao diện quản trị kho trên PC.

## Tải bản mới nhất

- [GitHub Releases](https://github.com/PhamQuangMien/vtth_app/releases/latest)
- Bản hiện tại: **1.0.1** (versionCode 2), cho Android 7 trở lên.
- Bản 1.0.1 dùng để kiểm thử nội bộ; khi phát hành chính thức cần cấu hình khóa ký riêng.

## Chức năng

- Đăng nhập bằng tài khoản được phân quyền, chỉ thấy kho được giao.
- Xem và cập nhật ảnh bìa kho, ảnh từng vị trí.
- Cập nhật tên/mô tả vị trí và đánh giá hiện trường.
- Chọn hạng mục lưu trữ theo cây danh mục, có tìm kiếm và ghi chú vị trí đang lưu.
- Hàng đợi ngoại tuyến: ghi chú, hạng mục và ảnh được lưu trên máy rồi tự đồng bộ khi có mạng.
- Kiểm tra và cập nhật phiên bản trực tiếp từ GitHub.

## Cơ chế cập nhật

App đọc tệp [`update.json`](update.json), so sánh `versionCode` với bản đang cài. Khi có bản mới, app tải APK từ GitHub Releases, kiểm tra mã SHA-256 rồi mở trình cài đặt của Android. Địa chỉ tải chỉ chấp nhận HTTPS thuộc tên miền GitHub.

## Cài đặt

1. Tải APK từ mục Releases.
2. Mở tệp và cho phép cài đặt từ nguồn không xác định nếu Android yêu cầu.
3. Cấu hình địa chỉ API máy chủ nội bộ khi mở app lần đầu.

## Quyền riêng tư

App không dùng dịch vụ phân tích hay quảng cáo. Token đăng nhập được lưu trong kho bảo mật của thiết bị. Dữ liệu hiện trường chỉ gửi tới máy chủ API do người dùng cấu hình.

## Phạm vi repository

Repository này chỉ công bố README và `update.json`. Mã nguồn, tài liệu nội bộ và khóa ký không được công bố. Các tệp APK được đính kèm trong GitHub Releases, không đưa vào lịch sử Git.
