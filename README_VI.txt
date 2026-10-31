VIETSCHOOL - DỰ ÁN APK ANDROID

Tương thích mục tiêu:
- Android 10 và Android 11 (minSdk 23; thử nghiệm trên Android 10/11).
- Không cần Android Studio trên laptop.
- APK được biên dịch trên GitHub Actions (máy chủ đám mây).

LƯU Ý:
Đây là ứng dụng DEMO giao diện, không phải ứng dụng chính thức của VietSchool.
Màn hình đăng nhập chỉ kiểm tra ngoại tuyến trên máy; không gửi thông tin tới máy chủ.
Không dùng tài khoản/mật khẩu thật của dịch vụ.

CÁCH LẤY APK:
1. Tạo tài khoản GitHub nếu chưa có.
2. Tạo repository mới tên VietSchool-demo.
3. Giải nén ZIP này trên máy tính.
4. Đưa toàn bộ nội dung bên trong thư mục VietSchool_Android_Project lên repository (nút Add file > Upload files).
5. Commit lên nhánh main.
6. Mở tab Actions của repository.
7. Chọn workflow "Build VietSchool APK", bấm Run workflow nếu nó chưa tự chạy.
8. Khi chạy xong có dấu xanh, mở lần chạy đó, kéo xuống Artifacts và tải VietSchool-debug-APK.
9. Giải nén artifact, lấy app-debug.apk, gửi sang điện thoại và cài đặt.

Nếu GitHub hỏi bật Actions, chọn Allow actions.
Nếu điện thoại chặn cài đặt, vào Cài đặt > Bảo mật/Quyền riêng tư > Cài ứng dụng không rõ nguồn gốc và cho phép trình quản lý tệp được cài.

CẤU HÌNH:
- applicationId: com.example.vietschool.demo
- minSdk: 23
- compileSdk: 35
- Java 17
- Android Gradle Plugin 8.7.3
