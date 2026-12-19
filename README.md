# A7 - Camera and Permissions

## Thông tin sinh viên
- Họ tên: Nguyễn Công Hòa
- MSSV: 231A290086
- Package: vn.edu.vhu.ltdd.a7permission

## Giới thiệu
Ứng dụng Android thực hành sử dụng Camera và quản lý quyền truy cập (Runtime Permission) theo mẫu ba nhánh chuẩn của Google.

## Chức năng
- Khai báo quyền CAMERA và POST_NOTIFICATIONS trong AndroidManifest.xml.
- Xin quyền CAMERA theo mẫu ba nhánh: đã có quyền, từ chối lần đầu (hiện giải thích), bị chặn vĩnh viễn (dẫn vào Cài đặt).
- Chụp ảnh xem trước bằng ActivityResultContracts.TakePicturePreview.
- Xin quyền POST_NOTIFICATIONS từ Android 13 (API 33) và gửi thông báo qua NotificationChannel.
- Cập nhật trạng thái quyền trong onResume() sau khi người dùng quay lại từ Cài đặt.
- Nâng cao NC1: xin nhiều quyền cùng lúc bằng RequestMultiplePermissions, xử lý từng quyền riêng.
- Nâng cao NC3: bấm vào thông báo sẽ mở lại ứng dụng bằng PendingIntent.

## Công nghệ
- Android Studio
- Java
- XML
- Android Camera
- Gradle
