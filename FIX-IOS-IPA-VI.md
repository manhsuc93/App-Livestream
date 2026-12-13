# Sửa lỗi build iOS / tạo IPA

## Lỗi đã sửa
1. **Podspec yêu cầu iOS 15.0** trong khi Capacitor 7 tạo Podfile `platform :ios, '14.0'` → `pod install` báo deployment target cao hơn. Đã hạ về `14.0` ở cả hai podspec.
2. **RtmpPublisherPlugin.swift không biên dịch được với HaishinKit 1.9.1**:
   - `VideoCodecSettings(...)` truyền sai thứ tự tham số (đúng: videoSize, bitRate, profileLevel, scalingMode, bitRateMode, maxKeyFrameIntervalDuration, allowFrameReordering, isHardwareEncoderEnabled).
   - `rtmp.frameRate` là `Float64`, code gán `Int`.
   - `AudioCodecSettings(bitRate:)` không tồn tại (init không public) → dùng `AudioCodecSettings.default` rồi gán `bitRate`.
   - `attachAudio(..., automaticallyConfiguresApplicationAudioSession:)` không có trong 1.9.1 → bỏ tham số.
   - Đọc sự kiện RTMP sai (`notification.object as? Event`, `event.data["code"]`) nên trạng thái connect/publish không bao giờ được xử lý → đổi sang `Event.from(notification)` + `ASObject`.
   - Gỡ listener khi `cleanup`, đặt `screen.size` đúng kích thước video.
3. **codemagic.yaml (workflow iOS)**: thêm bước `pod install --repo-update` và kiểm tra Pods, thêm `CODE_SIGNING_REQUIRED=NO`, ghi log xcodebuild vào `/tmp/xcodebuild_logs/build.log`.

## Đã kiểm chứng / chưa kiểm chứng
- Đã chạy: `npm install`, `npm run web:sync`, `npm run verify`, `cap add ios`, `cap sync ios` → Podfile có `SucstudioliveRtmpPublisher`. API Swift đã đối chiếu với mã nguồn HaishinKit 1.9.1.
- Chưa chạy được: `pod install` và `xcodebuild` (cần macOS). Nếu còn lỗi, gửi log từ bước "Build iOS app".

## Lưu ý về IPA
IPA tạo ra là **unsigned**: không cài trực tiếp lên iPhone được. Cần ký lại (Sideloadly, AltStore, TrollStore...) hoặc dùng workflow có chứng chỉ Apple Developer trên Codemagic (ios_signing + Apple Developer Program).
