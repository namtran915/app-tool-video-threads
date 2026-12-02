# Nhật ký phiên bản (Changelog)

## v3.0.3
- **Hoàn thiện giọng đọc tiếng Việt trong MP4 trên iOS & Android**:
  - iOS (`AVSpeechSynthesizer` + `AVMutableComposition`): ghép trực tiếp track âm thanh tiếng Việt khớp từng thẻ nội dung vào file MP4 và giữ nguyên âm thanh khi nối nhiều đoạn video dài.
  - Android (`TextToSpeech` + `MediaCodec` AAC + `MediaMuxer`): tổng hợp giọng đọc tiếng Việt, mã hoá âm thanh AAC đồng bộ khung hình 30fps vào MP4, kèm tương thích Android 11–15.
- **Nâng cấp hệ thống cập nhật & cài đặt iOS bên thứ 3**: hỗ trợ nguồn JSON tự cập nhật cho AltStore / SideStore / ESign (`ios-source.json`), banner thông báo bản mới ngay trong ứng dụng Mobile, Preset kênh & gợi ý mô tả chuẩn SEO trên PC.
- **Tối ưu ổn định bộ cài đa nền tảng**: hoàn thiện đóng gói macOS 12+ Universal2 (Intel & Chip M), Windows 64-bit Free/Pro, Android APK và iOS IPA tách biệt 2 mục FREE & PRO.

## v3.0.2
- Kết nối máy chủ bản quyền **Cloudflare Worker 24/7** + hệ thống **vượt link Link4M lấy Key Free (5 lượt/ngày)** dành riêng cho bản Free (tự ẩn link gốc, reset 00:00 giờ VN).
- Hỗ trợ **Key gắn cố định theo Mã thiết bị** (tuỳ chọn) hoặc **Key tự do nhập đúng 1 lần duy nhất**, kèm **đồng bộ đếm ngược hết hạn & thu hồi trực tiếp** trên toàn bộ thiết bị PC & Mobile.
- Tổ chức rõ **2 mục FREE và PRO** cho tất cả nền tảng (macOS 12+ Universal, Windows 64-bit `.zip`, Android `.apk`, iOS `.ipa` cài bên thứ 3 với Bundle ID riêng để cài song song được trên cùng 1 iPhone).

## v3.0.1
- Hỗ trợ gói cài đặt **macOS Universal (`x86_64` + `arm64`)** dùng chung cho máy Chip Intel và Apple Silicon (Chip M1/M2/M3/M4), yêu cầu **macOS 12 Monterey trở lên**.
- Tách riêng 2 phiên bản **Pro** (1 tháng / 6 tháng / Vĩnh viễn) và **Free** (vượt link lấy Key dùng 5 lượt xuất video/ngày).
- Hoàn thiện giao diện PC mượt mà (cuộn quán tính 60fps, đồng bộ macOS & Windows) và giao diện Mobile to, rõ, dễ thao tác cho iPhone / Android kèm xuất thẳng vào Thư viện Ảnh ở chất lượng cao nhất.
- Hệ thống kích hoạt Key dùng 1 lần gắn chặt theo từng thiết bị (yêu cầu kết nối mạng Wi-Fi/4G khi sử dụng), tự động kiểm tra bản cập nhật mới từ trang Releases.
- Kênh thông báo chính thức: `https://t.me/toolthreads`.
