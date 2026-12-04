# Hướng dẫn cài đặt trên Mobile (iPhone .ipa & Android .apk)

Giao diện bản Mobile được thiết kế riêng cho màn hình cảm ứng điện thoại: nút bấm lớn, thanh điều hướng dưới đáy dễ thao tác bằng 1 tay và tự động lưu video thẳng vào **Thư viện Ảnh (Photos / Gallery)** ở chất lượng cao nhất.

---

## 1. Cài đặt trên Android (`.apk`)
1. Tải file hợp nhất `ThreadsStudio-Android.apk` (dùng chung cho cả Free & Pro) từ [ToolViet Studio](https://toolvietstd.pages.dev/#downloads) hoặc trang **Releases**.
2. Nhấn vào file `.apk` vừa tải → nếu máy hỏi quyền *"Cài đặt ứng dụng không rõ nguồn gốc"*, chọn **Cho phép** cho trình duyệt/trình quản lý tệp đang dùng.
3. Mở ứng dụng, bật kết nối Wi-Fi/4G, nhập **Họ tên + Số điện thoại + Key** (hoặc vượt link trên bản Free).
4. Khi xuất video, nhấn **Cho phép** quyền lưu Ảnh/Video để app xuất MP4 chất lượng cao thẳng vào **Bộ sưu tập (Gallery)**.

---

## 2. Cài đặt trên iPhone / iPad (`.ipa` tải trực tiếp bên thứ 3)
1. Tải file hợp nhất `ThreadsStudio-iOS.ipa` (dùng chung cho cả Free & Pro) từ [ToolViet Studio](https://toolvietstd.pages.dev/#downloads) hoặc trang **Releases**.
2. Cài đặt file `.ipa` vào iPhone bằng một trong các công cụ cài bên thứ 3:
   - **Sideloadly**, **AltStore**, hoặc **SideStore** (dùng Apple ID cá nhân, không cần App Store).
   - **ESign / GBox / Scarlet** (ký trực tiếp bằng chứng chỉ trên iPhone) hoặc **TrollStore** (cài vĩnh viễn không cần gia hạn chứng chỉ).
   - Có thể thêm nhanh **Nguồn cập nhật (Source JSON)** trong AltStore / SideStore / ESign: `https://toolvietstd.pages.dev/api/ios-source.json`
3. Vào **Cài đặt iPhone → Cài đặt chung → Quản lý VPN & Thiết bị** → chọn **Tin cậy** hồ sơ ứng dụng vừa cài.
4. Khi mở app lần đầu và xuất video, chọn **Cho phép thêm vào Ảnh (Photos)** để app lưu file MP4 chuẩn cao nhất (`AVAssetExportPresetHighestQuality`) thẳng vào album Ảnh.

---

## Lưu ý khi sử dụng trên điện thoại
- Luôn giữ kết nối **Wi-Fi / 4G** khi mở app và khi bấm xuất video để hệ thống kiểm tra Key/hạn sử dụng.
- Với video kể chuyện dài, giữ màn hình app sáng trong lúc xuất để hệ điều hành không tạm dừng tiến trình ghi video nền.
