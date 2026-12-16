# Lighting WareHouse

Ứng dụng Android hỗ trợ cập nhật hiện trường kho vật tư thu hồi: ảnh kho, ảnh vị trí, mô tả, đánh giá và hạng mục lưu trữ. App là công cụ hỗ trợ hiện trường, không thay thế giao diện quản trị kho trên PC.

## Tải bản mới nhất

- [GitHub Releases](https://github.com/PhamQuangMien/vtth_app/releases/latest)
- Bản hiện tại: **1.0.20** (versionCode 21), cho Android 7 trở lên.
- APK chỉ hỗ trợ kiến trúc **arm64-v8a** (điện thoại Android hiện đại). Bản phát hành dùng khóa ký production.

## Chức năng

- Đăng nhập bằng tài khoản được phân quyền, chỉ thấy kho được giao. Mỗi lần mở ứng dụng phải đăng nhập lại; phiên chỉ giữ trong bộ nhớ và không lưu token trên thiết bị.
- Giao diện mobile xanh–trắng dạng sóng nước, thẻ bo tròn, thanh điều hướng dưới; tối ưu thao tác một tay.
- Màn đăng nhập có nút **Kiểm tra cập nhật** dùng được khi chưa kết nối được máy chủ API.
- Sau khi đăng nhập, app lưu dữ liệu kho/vị trí/danh mục đã tải. Khi mất mạng vẫn xem, sửa mô tả, chụp ảnh, thêm/bỏ hạng mục và đưa thao tác vào hàng đợi đồng bộ.
- Xem và cập nhật ảnh bìa kho; nút chụp/chọn ảnh bìa lớn, có màu nổi bật.
- Vị trí kho hỗ trợ **nhiều ảnh**: chuyển slide, xem thumbnail, mở popup xem tất cả ảnh và xóa từng ảnh. Nút quay lại và các nút chụp/chọn/xóa ảnh được làm lớn, có màu nổi bật để dễ thao tác ngoài hiện trường.
- Cập nhật tên/mô tả vị trí và đánh giá hiện trường; bấm **Cập nhật** ở đầu trang để lưu, không tự lưu khi đang nhập.
- Chọn hạng mục lưu trữ theo cây danh mục tổng hợp, có tìm kiếm và ghi chú vị trí đang lưu.
- Hàng đợi thao tác: ghi chú, hạng mục và ảnh được lưu trên máy và gửi lại khi có kết nối máy chủ. Kho hoặc danh mục chưa từng tải vẫn cần kết nối lần đầu; tạo vị trí mới và đổi ảnh bìa kho cũng cần máy chủ.
- Thanh menu dưới gồm **Kho**, **Đồng bộ**, **Tài khoản**.
- Tra cứu danh mục vật tư tổng hợp và kiểm tra cập nhật trong **Tài khoản**.

## Cơ chế cập nhật

App đọc tệp [`update.json`](update.json), so sánh `versionCode` với bản đang cài. Khi có bản mới, app tải APK từ GitHub Releases, kiểm tra mã SHA-256 rồi mở trình cài đặt của Android. Địa chỉ tải chỉ chấp nhận HTTPS thuộc tên miền GitHub. Chức năng kiểm tra cập nhật có trên **màn đăng nhập** (không cần tài khoản) và trong **Tài khoản**.

## Cài đặt

1. Tải APK từ mục Releases.
2. Mở tệp và cho phép cài đặt từ nguồn không xác định nếu Android yêu cầu.
3. Các bản từ 1.0.15 dùng cùng khóa ký production nên cài đè được. Nếu đang dùng bản 1.0.14 trở về trước (ký debug), gỡ app cũ rồi cài bản mới; thao tác chờ chưa đồng bộ sẽ mất, nên đồng bộ trước khi gỡ.
4. App kết nối máy chủ API qua HTTPS tại `vtth.22web.org`. Địa chỉ máy chủ được cố định khi build; bản cài chính thức do đơn vị phát hành đã trỏ sẵn máy chủ của đơn vị.
5. Tính năng nhiều ảnh vị trí cần máy chủ API đã cập nhật bản website tương ứng; bản API cũ vẫn hiển thị được một ảnh đại diện.

## Quyền riêng tư

App không dùng dịch vụ phân tích hay quảng cáo. Phiên đăng nhập chỉ giữ trong bộ nhớ và mất khi thoát ứng dụng; token không ghi xuống thiết bị. Dữ liệu kho đã tải được lưu cục bộ theo tài khoản để dùng ngoại tuyến. Dữ liệu hiện trường chỉ gửi tới máy chủ API của đơn vị qua HTTPS (mặc định `vtth.22web.org`). App không lưu tài khoản cục bộ để đăng nhập; mật khẩu không lưu trong APK.

## Phạm vi repository

Repository này chỉ công bố README và `update.json`. Mã nguồn, tài liệu nội bộ, khóa ký và mật khẩu không được công bố. Các tệp APK được đính kèm trong GitHub Releases, không đưa vào lịch sử Git.
