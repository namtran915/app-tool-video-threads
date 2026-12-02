# Hướng dẫn cài đặt trên macOS 12+ (Chip Intel & Chip M)

## Yêu cầu hệ thống
- Hệ điều hành: **macOS 12 Monterey trở lên** (hỗ trợ cả chip **Intel** và chip **Apple Silicon M1/M2/M3/M4** trong cùng 1 bộ cài).
- Kết nối mạng ổn định (Wi-Fi / LAN) để xác thực bản quyền, tạo giọng đọc tiếng Việt và lấy nội dung Threads.
- Dung lượng trống khuyến nghị: tối thiểu **2–3 GB** để lưu bộ nhớ đệm và xuất video chất lượng cao.

## Các bước cài đặt
1. Tải đúng file từ mục **Releases**:
   - Bản Pro: `ThreadsVideoMaker-Pro-macOS-Universal.dmg`
   - Bản Free: `ThreadsVideoMaker-Free-macOS-Universal.dmg`
2. Nhấp đúp mở file `.dmg`, sau đó kéo biểu tượng **Threads Video Maker** vào thư mục **Applications**.
3. Mở **Launchpad** hoặc thư mục **Applications**, chạy ứng dụng.

## Xử lý cảnh báo bảo mật macOS (lần mở đầu tiên)
Nếu macOS hiện thông báo không xác minh được nhà phát triển:
1. Nhấn **OK / Huỷ**.
2. Mở **Cài đặt hệ thống (System Settings)** → **Quyền riêng tư & Bảo mật (Privacy & Security)**.
3. Cuộn xuống dưới chọn **Mở vẫn cho phép (Open Anyway)** → nhập mật khẩu máy để xác nhận.
4. Hoặc mở **Terminal** và chạy lệnh:
   ```bash
   xattr -cr "/Applications/Threads Video Maker.app"
   ```

## Lưu ý bảo vệ ứng dụng
- Không tự ý chỉnh sửa các tệp bên trong gói `.app`. Hệ thống kiểm tra chữ ký toàn vẹn tự động sẽ phát hiện sai lệch, ngừng hoạt động và khoá bản quyền trên thiết bị đó.
