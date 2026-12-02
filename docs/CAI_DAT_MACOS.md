# Hướng dẫn cài đặt trên macOS 12+ (Chip Intel & Chip M)

## Yêu cầu hệ thống
- Hệ điều hành: **macOS 12 Monterey trở lên** (hỗ trợ cả chip **Intel** và chip **Apple Silicon M1/M2/M3/M4** trong cùng 1 bộ cài).
- Kết nối mạng ổn định (Wi-Fi / LAN) để xác thực bản quyền, tạo giọng đọc tiếng Việt và lấy nội dung Threads.
- Dung lượng trống khuyến nghị: tối thiểu **2–3 GB** để lưu bộ nhớ đệm và xuất video chất lượng cao.

## Các bước cài đặt (1 chạm)
1. Tải đúng file từ mục **Releases**:
   - Bản Pro: `ThreadsVideoMaker-Pro-macOS-Universal.dmg`
   - Bản Free: `ThreadsVideoMaker-Free-macOS-Universal.dmg`
2. Nhấp đúp mở file `.dmg`:
   - Có sẵn biểu tượng ứng dụng kéo vào **Applications** và tệp **`Mo_App_Lan_Dau.command`** để tự cài vào `/Applications` và mở ngay.
   - Ở lần đầu mở, nếu macOS hiện thông báo bảo mật *"Apple không thể kiểm tra xem đó có phải là phần mềm độc hại không"*, hãy **nhấp chuột phải** (hoặc giữ `Control` + bấm) vào ứng dụng (hoặc vào `Mo_App_Lan_Dau.command`) → chọn **Mở (Open)** → bấm **Mở (Open)**.

## Tại sao macOS hiện cảnh báo *"Apple không thể kiểm tra phần mềm độc hại"*?
- **Khẳng định 100% không phải virus**: Apple quy định mọi ứng dụng macOS tải từ trình duyệt nếu không trả phí chứng chỉ *Apple Developer ID (\$99/năm)* để Apple kiểm duyệt (*Notarization*) đều bị gắn thẻ cách ly `com.apple.quarantine` và hiện câu cảnh báo chung này.
- Từ bản **`v3.0.5`**, toàn bộ tài nguyên trong gói `.app` đã được chuẩn hoá tên tệp ASCII để bảo đảm chữ ký gói nguyên vẹn tuyệt đối khi cài trên mọi phiên bản macOS 12–15.

## Xử lý cảnh báo bảo mật macOS (làm 1 lần duy nhất)
Nếu bấm đúp bị chặn bởi Gatekeeper:
1. Nhấn **OK / Huỷ**.
2. Vào **Tuỳ chọn hệ thống / Cài đặt hệ thống (System Settings)** → **Quyền riêng tư & Bảo mật (Privacy & Security)**.
3. Cuộn xuống dưới bấm **Vẫn mở (Open Anyway)** → nhập mật khẩu máy để xác nhận.
4. Hoặc mở **Terminal** và chạy đúng 1 dòng tương ứng với bản bạn tải:
   ```bash
   xattr -cr "/Applications/Threads Video Maker Free.app" && open "/Applications/Threads Video Maker Free.app"
   ```
   ```bash
   xattr -cr "/Applications/Threads Video Maker.app" && open "/Applications/Threads Video Maker.app"
   ```

## Lưu ý bảo vệ ứng dụng
- Không tự ý chỉnh sửa các tệp bên trong gói `.app`. Hệ thống kiểm tra chữ ký toàn vẹn tự động sẽ phát hiện sai lệch, ngừng hoạt động và khoá bản quyền trên thiết bị đó.
