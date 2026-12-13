# Sửa lỗi CodeMagic: không tìm thấy SucstudioliveRtmpPublisher.podspec

## Nguyên nhân xác định từ mã nguồn ZIP
- `package.json` khai báo plugin cục bộ `@sucstudiolive/rtmp-publisher` tại `file:./native/rtmp-publisher`.
- CodeMagic/Capacitor báo CocoaPods đang tìm podspec tên `SucstudioliveRtmpPublisher` trong thư mục `native/rtmp-publisher`.
- ZIP ban đầu chỉ có `RtmpPublisher.podspec`, trong đó `s.name` là `RtmpPublisher`. Tên file và tên pod không khớp tên pod mà log đang tìm.

## Bản vá
- Bổ sung `native/rtmp-publisher/SucstudioliveRtmpPublisher.podspec`.
- Đặt `s.name` đúng `SucstudioliveRtmpPublisher`.
- Giữ `RtmpPublisher.podspec` cũ để không xóa cấu hình cũ/không ảnh hưởng những workflow có tham chiếu trực tiếp.
- Thêm podspec mới vào trường `files` của package plugin và bước verify.

## Cách áp dụng
1. Giải nén ZIP đã vá.
2. Đưa toàn bộ nội dung trong `applivesuc-main/` lên GitHub, ghi đè các file cũ (không đổi tên thư mục plugin).
3. Chạy lại workflow iOS trên CodeMagic.
4. Nếu vẫn báo lỗi, gửi log mới từ bước `npx cap sync ios` trở xuống.

## Giới hạn
Bản vá xử lý đúng lỗi thiếu podspec theo tên trong log. Nó chưa chứng minh toàn bộ mã Swift/HaishinKit build thành công hoặc livestream chạy trên thiết bị thật; các lỗi tiếp theo nếu có cần dựa vào log Xcode mới.
