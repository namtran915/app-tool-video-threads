# Nhật ký phiên bản (Changelog)

## v3.0.24
- **Khắc phục nút menu 3 gạch trên web Mobile (`<= 720px`) & bổ sung khung iPhone 17 Pro / MacBook Pro:** Nút menu trên điện thoại hiển thị rõ nét trong khung, mở gọn ngăn kéo điều hướng và nút hành động; website bổ sung ảnh thực tế Mobile đặt trong khung iPhone 17 Pro (Dynamic Island) kèm khung MacBook Pro cho ảnh máy tính.
- **Chuẩn hoá hậu tố phiên bản `-v3.0.24` cho bộ cài & ảnh cập nhật:** Toàn bộ bộ cài macOS, Windows, Android, iOS và bộ ảnh giao diện đều gắn tên phiên bản rõ ràng trước phần mở rộng.
- **Ổn định bản quyền sau nâng cấp & tự chụp ảnh bản phát hành:** Bảo vệ không tự khoá nhầm bản quyền khi cập nhật mã nguồn / lên phiên bản mới, tự xoá cờ khoá cũ hợp lệ khi chữ ký toàn vẹn khớp, và sửa tràn huy hiệu `PRO 1080p` trên Mobile.

## v3.0.23
- **Đọc nội dung ảnh tin nhắn đa ứng dụng (Messenger, Zalo, Instagram, WhatsApp, Telegram, iMessage, Discord, TikTok, Threads...):** Tự lọc thanh trạng thái, phân biệt lượt thoại trái/phải và đọc tự nhiên bên trong video trên cả Desktop & Mobile.
- **Dựng trọn bộ Cap Tiêu đề, Mô tả, Cap chung toàn bộ video & Hashtag sẵn để làm:** Tự tổng hợp bộ nội dung đăng bài hoàn chỉnh và hỗ trợ sao chép từng phần trên cả Desktop & Mobile.
- **Sửa lỗi không tạo được âm thanh bằng tự kiểm tra mạng & thử lại nhiều lần:** Tự động kiểm tra kết nối Internet, đợi mạng ổn định và thử lại nhiều lớp kèm dự phòng giọng trực tuyến/ngoại tuyến.
- **Tối ưu RAM trên mọi thiết bị & hiện dung lượng trên thanh tiến trình:** Giới hạn luồng nặng RAM, giải phóng khung karaoke/Chromium từng chặng cho video dài, và hiển thị trực tiếp `MB` trên thanh cho đến khi đầy `100%` và `Xong`.
- **Hệ thống phân tích sâu câu chuyện & đề xuất giọng đọc phù hợp:** Phân tích chủ đề, sắc thái, cao trào, ngôi kể, đối thoại và tự gợi ý giọng chính, giọng bình luận cùng nhạc nền khớp ngữ cảnh.

## v3.0.22
- **Tối ưu app mượt & nhẹ, tăng tốc tạo giọng đọc và dựng video:** Tăng luồng tổng hợp giọng song song (`8` luồng trên Desktop & Mobile), tinh gọn bộ lọc âm thanh giúp tạo giọng và ghép MP4 nhanh nhất có thể.
- **Tỉ lệ Dọc (`9:16`) và Ngang (`16:9 >= 5 phút`) kèm viền mờ khớp nền:** Chọn tỉ lệ **Ngang 16:9** yêu cầu tổng thời lượng **từ 5 phút trở lên** (nhắc thêm link hoặc gom thêm bài) và tự tạo 2 viền ngoài làm mờ khớp video nền sắc nét ở giữa; chọn tỉ lệ **Dọc** sẽ **không có viền mờ ngoài**.
- **Cho phép nhiều giọng đọc ngay trong 1 video hoặc 1 bài viết lẻ:** Mặc định giữ 1 giọng chính; hỗ trợ chọn chế độ **Nhiều giọng**, nút **Tách đoạn · Nhiều giọng** chia 1 bài viết lẻ thành nhiều đoạn luân phiên giọng, và chỉnh giọng riêng từng đoạn trên cả PC và Mobile.
- **Thêm mục Nháp & tự khôi phục khi văng app / hết pin (cho TẤT CẢ bản Free & Pro):** Tự động lưu bản nháp vào máy trong lúc làm video, mở lại app sẽ tự hiện thông báo **Tiếp tục bản nháp đang dở** hoặc **Xoá nháp**, kèm nút **Nháp** để xem/tiếp tục/xoá bất kỳ lúc nào.
- **Tự động báo cáo phát hành lên kênh `@toolthreads` (`-1005837742448`):** Tự tạo ảnh tổng hợp chức năng mới kèm ghi chú thay đổi và link tải để gửi về kênh thông báo.

## v3.0.21
- **Ghép ngẫu nhiên nhiều link & bài thú vị thành video dài:** Tự bốc ngẫu nhiên bài Threads hay *(lọc bỏ tin quảng cáo/tuyển dụng)* hoặc dán danh sách nhiều link để xáo trộn và ghép thành **1 video dài đúng số phút đã chọn** trên cả **Desktop** và **Mobile**.
- **Sửa triệt để lỗi quét & gợi ý sản phẩm Affiliate:** Phân tích từng mệnh đề phủ định (*"ko tai nghe ko dây"*, *"đừng mua AirPods fake"*), so sánh (*"ngon hơn AirPods"*), tầm giá và loại có dây/không dây — không còn gom nhầm `AirPods` khi hỏi tai nghe có dây hoặc bị chê trong bình luận.

## v3.0.20
- **Dựng video nhanh hơn:** Giọng đọc, âm thanh và các phần video dài xử lý song song, ảnh thẻ giải mã một lần; nền mờ 2 bên dựng nhanh gấp khoảng 2 lần.
- **Nền giữ nét như gốc, hai bên mờ sâu hơn** trên Desktop và Mobile.
- **Chọn thời lượng 1–10 phút, 20, 30, 45, 60, 90, 120 phút:** tự gom nhiều bài để đủ thời lượng, cho phép dài hơn một chút.
- **Lọc kể chuyện:** bỏ quảng cáo phim, tin tuyển dụng, nhận mẫu (vẫn nhận bài kể lại nội dung phim) và thêm chế độ chọn ngẫu nhiên bình luận người dùng cùng kể chuyện.
- **Giao diện sáng hơn, mượt hơn:** Desktop khoảng 30fps, sửa giật khi vuốt trên macOS; Web có thêm hiệu ứng thẻ nổi và thanh đầu trang.
- **Tối ưu RAM Mobile** và dựng video nhẹ hơn.

## v3.0.19
- **Tên miền mới `toolvietstd.pages.dev`:** Web chính thức chuyển sang `https://toolvietstd.pages.dev`, tên web vẫn là **ToolViet Studio**. Các nút Mua Key, tra cứu Key và cập nhật trong app PC, Mobile và Admin đều trỏ về tên miền mới; tên miền cũ `threadsstudio.pages.dev` vẫn chạy để bản app cũ không bị gián đoạn.

## v3.0.18
- **2 phong cách dựng video (Hài hước & Kể chuyện):** Mỗi phong cách có bộ giọng chính, luân phiên giọng bình luận, nhạc nền (`Lofi vui nhộn` / `Piano & Ambient nhẹ`), hiệu ứng âm thanh (`Pop`, `Boing`, `Whoosh`, chuyển cảnh) và nhịp đọc nhanh hoặc chậm có ngắt nghỉ, trên cả Desktop và Mobile.
- **Giọng đọc chuẩn Miền Bắc & thanh tiến trình `%` trên Mobile:** 4 hồ sơ giọng Bắc (nữ trẻ, nam trẻ, nữ truyền cảm, nam trầm) và thanh `%` hiển thị từng bước tạo giọng, dựng hình, lưu video.
- **Key lưu theo mã máy:** Nhập lại đúng Key trên cùng thiết bị luôn được (không còn báo không thể nhập lại), có thể nhập Key mới mua để thay Key cũ, Key dùng ở máy khác vẫn bị từ chối.
- **Quên / mất Key:** Nút mở thẳng trang tra cứu trên web và tự điền mã máy; tra cứu bằng số điện thoại (`0...`, `84...`, `+84...`) đồng bộ cả Key đã kích hoạt trong app PC, Mobile, Admin và Telegram.
- **Màn Key trên PC & Mobile gọn hơn:** Nút Kích hoạt chỉ hiện khi ô Key có nội dung, nút Get Key lớn ngay dưới ô nhập và nút Mua Key nằm dưới Get Key; dán Key Free vào ô Key chính cũng kích hoạt được.
- **Giao diện PC bo tròn toàn bộ & web `ToolViet Studio`:** Góc bo tròn chuẩn hình học cho thẻ, nút, nhãn, ô nhập; web có thanh tiến trình cuộn, tab trượt, viền sáng chạy quanh khung demo, hiệu ứng nghiêng nhẹ và ánh sáng theo con trỏ (tắt khi bật giảm chuyển động).

## v3.0.17
- **Tự động dịch từ viết tắt tiếng Việt & từ điển riêng trên Mobile (Free & Pro):** Mở rộng từ điển ~200 từ + cụm từ viết tắt tiếng Việt, hỗ trợ từ chứa số (`t2`–`t7`, `k0`, `q1`–`q12`, `2hand`), kèm công tắc bật/tắt, ô thử câu và mục thêm từ viết tắt cá nhân.
- **Hiển thị đầy đủ ảnh bài viết & bình luận trên Mobile (Free & Pro):** Hợp nhất ảnh SSR & WebView, thêm `Referer` khi tải ảnh CDN, giữ ảnh ở chế độ Free, bổ sung ảnh thu nhỏ trên từng đoạn, xem trước `< 1/N >` và chọn thêm ảnh từ máy.
- **Giao diện PC macOS & Windows bo tròn hiện đại:** Thẻ `RoundedCard` bo góc đổ bóng nhẹ, nhãn `RPill` bo tròn và bảng màu sạch nét.
- **Giao diện Web `threadsstudio.pages.dev` tinh chỉnh thẩm mỹ & hiệu ứng:** Hoạt ảnh mượt (`heroRise`, `IntersectionObserver`, đếm số thống kê trực tiếp, chuyển ảnh mượt) và tuân thủ `prefers-reduced-motion`.

## v3.0.16
- **Nâng cấp giọng đọc Mobile chuẩn Neural & đọc chữ ảnh tin nhắn (OCR):** Mobile dùng trực tiếp Microsoft Edge Neural (`HoaiMyNeural` / `NamMinhNeural`), đồng thời hỗ trợ đọc chữ trong ảnh tin nhắn và hiển thị ảnh đính kèm bài viết trong preview/video trên macOS, Windows, iOS và Android.
- **Sửa triệt để lỗi `$1 $1` & vuốt 60fps trên Mobile:** Khắc phục lỗi regex `$1` khi quét Threads, tối ưu danh sách & thanh trượt chống giật lag đáng kể.
- **Lọc tin tuyển dụng/nhận mẫu Affiliate & tự cuộn lên kết quả trên Mobile:** Bỏ qua tin tuyển CTV/KOC/nhận mẫu/seeding/booking trên cả PC và Mobile, chỉ giữ các bài hỏi mua kèm bình luận sản phẩm tốt; tự động cuộn mượt tới kết quả ngay khi quét xong.
- **Giao diện Web `threadsstudio.pages.dev` song ngữ VI / EN:** Đẩy mạnh ưu đãi Free 5 video/ngày lên đầu trang và bổ sung nút chuyển ngôn ngữ Tiếng Việt / English.

## v3.0.15
- **Cho phép dùng lại Key Free khi Key Pro hết hạn:** Gỡ bỏ hoàn toàn cơ chế khóa chế độ Free trên thiết bị từng kích hoạt Key Pro; khi Key Pro hết hạn có thể quay lại lấy và dùng Key Free (5 lượt/ngày) bình thường trên Backend, PC và Mobile.
- **Nâng cấp giao diện Web (`threadsstudio.pages.dev`):** Làm mới thẩm mỹ trang chủ, trang thanh toán QR và trang nhận Key Free theo phong cách sáng gọn, sắc nét trên cả desktop và mobile.
- **Sửa triệt để âm thanh trên PC & Mobile:** Khắc phục lỗi cache/ghép đoạn MP3 giọng đọc, cải thiện nghe thử giọng, giữ cao độ tự nhiên khi chỉnh tốc độ trên iOS/Android, xử lý nhạc nền và ghép âm thanh vào MP4 ổn định.
- **Cải thiện mạnh quét bài Threads trên Mobile (iOS & Android):** Xử lý triệt để lỗi xung đột khi quét nhiều truy vấn, khôi phục đủ chỉ số tương tác, tự mở rộng và cuộn nạp đầy đủ bình luận cũng như tăng độ ổn định tìm kiếm theo chủ đề.

## v3.0.14
- **Sửa triệt để lỗi quét bài theo chủ đề báo "Không tìm thấy trên Threads"** trên cả PC và Mobile (`Threads Studio`): rút gọn từ khoá quét sang cụm 2–3 từ, tự động thử nhiều biến thể từ khoá kèm fallback thẻ (`serp_type=tags`), xử lý nhanh khi Threads trả trang rỗng.
- **Nâng cấp hệ thống Mã giảm giá / CTV trên Web `ToolViet Studio` & Key Manager Pro iOS**: hỗ trợ tuỳ chỉnh mức giảm **1%–90%**, chọn giới hạn lượt nhập (hoặc **không giới hạn**), chọn thời hạn (hoặc **vĩnh viễn**), và **khoá thiết bị trên Web** để mỗi thiết bị chỉ áp dụng tối đa 1 mã giảm giá.
- **Tăng tốc quét bài SSR tiếng Việt (< 1 giây) & lọc sạch ký tự rác**: sửa triệt để lỗi hiển thị ký tự lạ UTF-8 khi quét Threads, tự loại bỏ dòng rác giao diện và chạy song song nhiều luồng tìm kiếm trên PC & Mobile.
- **Nghe thử giọng đọc trực tiếp & giao diện Mobile Studio 3 tab mới**: thêm nút **Nghe thử giọng / Dừng** ngay trong lúc chỉnh sửa, thanh trượt tốc độ đọc `0.75x – 1.60x`, khung quét chủ đề ngay tại Bước 1 và bố cục 3 tab gọn nhẹ (**Giọng & Nhạc · Giao diện & Nền · Kịch bản**).

## v3.0.13
- **Web `ToolViet Studio` tối ưu chuyển đổi & quota**:
  - **Chống chạm trần 1.000 lượt ghi KV/ngày (gói Cloudflare Free)**: gom ghi `/api/shop/visit` và hạ cấp an toàn khi gần ngưỡng quota KV.
  - **Hệ thống Mã giảm giá / Mã Cộng tác viên (CTV)**: hỗ trợ nhập mã giới thiệu giảm thêm 5–10% khi mua Key qua VietQR, quản lý mã CTV từ Admin & bot `/ctv`, và tự gửi thông báo hoa hồng + tên CTV về nhóm Telegram khi đơn hàng thanh toán xong.
  - **Chuẩn bị sẵn cấu hình đổi tên miền riêng, Google Search Console & Turnstile**: hỗ trợ biến `SITE_ORIGIN`, xác minh GSC và tài liệu cấu hình.
- **App PC & Mobile (`Threads Studio` v3.0.13)**:
  - **Highlight chữ chạy theo giọng đọc (kiểu Karaoke / TikTok) & Hook 2 giây đầu** đồng bộ trên PC, iPhone iOS và Android.
  - **Tự động xuất ảnh bìa (Thumbnail `.jpg`) kèm video MP4** và tạo sẵn **Caption + Hashtag chuẩn SEO** để copy đăng TikTok / Reels / Shorts ngay lập tức.
  - **Gợi ý tốc độ giọng đọc & nhạc nền tự động theo chủ đề** (Chuyện ma/tâm linh, Drama/hài, Tâm sự/tình cảm, Review sản phẩm...) kèm áp dụng 1 chạm trên cả PC và Mobile.

## v3.0.12
- **Mục Video hướng dẫn cài đặt tách riêng (`/#guides`) cho đầy đủ 4 thiết bị**: xem trực tiếp video + poster hướng dẫn từng bước cho **macOS Terminal**, **Windows (giải nén & mở `.exe`)**, **iPhone / iPad** và **Android APK** trên [`threadsstudio.pages.dev/#guides`](https://threadsstudio.pages.dev/#guides).
- **Ưu đãi khai trương đếm ngược 14 ngày & gạch giá gốc giảm 40% – 70%** từ gói thấp tới cao, kèm **hệ thống kiểm tra chống robot Cloudflare Turnstile** trước khi tạo mã chuyển khoản VietQR.
- **Tuỳ chỉnh viền thẻ & bố cục Threads trên cả PC và Mobile**: thêm 4 kiểu viền (**Viền trắng phát sáng**, **Viền sáng**, **Viền tối**, **Không viền**), kiểu **Xếp hàng cột / cuộn cột Threads** (`column_feed` / `column_scroll`) và nhiều mẫu mở đầu/viral (`classic_hook`, `sticker_pop`, `meme_poster`, `quote_viral`).
- **Bộ hình nền Pro nghệ thuật mở rộng** (`pro_cloud_blue`, `pro_meadow_sky`, `pro_velvet_plum`, `pro_white_halo`, `pro_midnight_glass`, `pro_warm_editorial`) đồng bộ giữa PC và iOS/Android.
- **Mở khoá chức năng thêm ảnh/nhạc Meme bên ngoài cho TẤT CẢ các bản (cả Free lẫn Pro)** trên cả PC và Mobile.

## v3.0.11
- **Trang chủ chính thức mới `https://threadsstudio.pages.dev`**: gọn nhẹ, tông sáng hiện đại, tích hợp **video hướng dẫn cài đặt từng bước** cho **macOS Terminal** (không cần nhập Key khi mở đầu) và **iPhone iOS**, cùng hướng dẫn **Windows** giải nén mở `.exe` trực tiếp.
- **Hệ thống thông báo bản cập nhật mới tự động** trên cả PC và Mobile (hiện thông báo hệ thống + hộp thoại nhắc tải ngay khi có phiên bản mới).
- **Thông báo nhắc trên Mobile khi đang xuất video**: tự động gửi thông báo nhắc nếu bạn thoát/chuyển app giữa chừng lúc đang render, giữ tiến trình nền và báo ngay khi xuất MP4 hoàn tất.
- **Tự động huỷ đơn QR PayOS quá 10 phút** & kiểm tra xác thực 100% quy trình giọng đọc thuần Việt (`Edge-TTS` + khuếch đại âm thanh) trên PC.

## v3.0.10
- **Ra mắt Web bán Key tự động PayOS 24/7 (`/shop`)**: thanh toán QR ngân hàng nhanh gọn không cần tạo tài khoản, trả Key ngay trên màn hình cùng nhắc nhở chụp màn hình lưu lại mã Key, tra cứu lại đơn hàng mọi lúc.
- **Hợp nhất Free & Pro trong 1 bộ cài duy nhất trên PC & Mobile**: 1 file duy nhất cho macOS, Windows, Android và iOS *(lưu ý: từ v3.0.15 đã gỡ bỏ giới hạn cũ, cho phép dùng lại Key Free sau khi Key Pro hết hạn)*.
- **Nền mờ 2 bên kiểu YouTube cho video dài (`16:9`)**: giữ khung nội dung nét ở giữa và làm mờ mềm 2 bên trên cả PC, iOS và Android.
- **Tự lọc bỏ link quảng cáo của người khác khi quét sản phẩm & bình luận**: tự động xoá link affiliate đối thủ và bình luận spam link khi gom nội dung dựng video.
- **Hoàn thiện Mobile 100% như PC**: đồng bộ quét `threads.com` + `text_fragments`, sửa triệt để lỗi chính tả tiếng Việt (`vitamin C`, `size M`, `e-commerce`...), nâng cấp giọng đọc thuần Việt trên iOS & Android, gỡ bỏ toàn bộ thông tin liên hệ cá nhân cũ và tích hợp nút **Mua Key Pro Tự Động (24/7)** ngay trong app.

## v3.0.9
- **Tinh gọn triệt để bản FREE trên mọi thiết bị (macOS, Windows, iPhone iOS, Android)**:
  - Gỡ bỏ toàn bộ chức năng quét truyện tự động, tìm bài/nghiên cứu sản phẩm Affiliate, chạy hàng loạt nhiều link và nhập kịch bản thủ công khỏi bản Free.
  - Bản Free giờ tập trung gọn nhẹ duy nhất vào **nhập/dán Link bài viết Threads -> Quét bài & bình luận -> Chỉnh giao diện/giọng đọc -> Xuất video MP4** (5 lượt/ngày qua vượt link).
  - Bản **PRO** giữ nguyên toàn bộ chức năng nâng cao trên cả PC và Mobile.

## v3.0.8
- **Nâng cấp KeyAdmin iOS**: tạo hàng loạt Key theo số lượng tuỳ chọn (lên đến 200 Key/lần), xuất file `.txt` dạng `<key> | <thời hạn>` dễ bán dần; bổ sung gói ngày/giờ/tháng đa dạng (`1h` test tặng khách dùng thử, `1d`, `3d`, `7d`, `15d`, `1m`, `3m`, `6m`, `12m`, `forever`).
- **Sửa triệt để quét tìm bài tự động trên Mobile (iOS & Android)**: khắc phục lỗi quét chủ đề không ra bài và hiển thị đầy đủ chỉ số tương tác trên thẻ Threads (**Tim · Bình luận · Đăng lại · Chia sẻ**).
- **Giọng đọc thuần Việt trên iOS & Android**: chuyển ưu tiên đọc tiếng Việt chuẩn giọng Việt tự nhiên (không còn giọng tiếng Anh đọc chữ tiếng Việt).
- **Chuẩn hoá chính tả & dịch từ viết tắt tiếng Việt trên CẢ bản Free và Pro**: tự mở rộng từ viết tắt/teencode tiếng Việt rõ nghĩa trên thẻ video lẫn giọng đọc, rà soát chính tả toàn bộ giao diện.
- **Giao diện Mobile tông sáng hiện đại & bảo mật hệ thống**:
  - Thiết kế lại giao diện Mobile tông sáng tinh gọn, dễ sử dụng, bỏ hoàn toàn các mục thừa không liên quan.
  - **Bản Free**: đặt sẵn màn hình **Vượt Link Lấy Key Free (5 lượt/ngày)** ngay đầu màn hình khoá khi mở app.
  - **Ẩn hoàn toàn địa chỉ máy chủ bản quyền** và khoá chỉnh sửa thủ công trong ứng dụng.

## v3.0.7
- **Luôn nhớ thiết bị & tự khôi phục bản quyền khi tải bản mới / cài đè ESign**:
  - **iPhone iOS & Android**: lưu mã định danh thiết bị & bản quyền bền vững trong **iOS Keychain** / **Android ID**, tự đồng bộ lại bản quyền ngay khi cài mới hoặc cài đè qua ESign / AltStore / SideStore kể cả khi đổi chứng chỉ ký (tự khớp lại theo Key + SĐT, giữ nguyên nguyên tắc mỗi Key chỉ dùng trên 1 thiết bị).
  - **PC (macOS & Windows)**: tự kiểm tra và khôi phục file bản quyền khi cài lại hoặc cập nhật bản mới trên cùng máy.

## v3.0.6
- **Cập nhật bộ icon Mobile (iOS & Android)**: dùng lại đúng mẫu logo xanh đặc trưng từ bản `v3.0.3` cho cả 4 bản Mobile (iOS `.ipa` & Android `.apk`), riêng **bản Free** gắn thêm nhãn **`FREE`** rõ nét bên dưới cùng.

## v3.0.5
- **Sửa triệt để lỗi macOS báo *"ứng dụng bị hỏng"* (`CodeResources`)**: chuẩn hoá toàn bộ tên tệp tài nguyên về ASCII thuần để `codesign --verify --deep --strict` nguyên vẹn 100% trên file `.dmg` (Apple Silicon M1–M4 & Intel, macOS 12+).
- **Hoàn thiện đồng bộ đầy đủ Pro từ PC sang Mobile (iPhone iOS & Android)**:
  - Bổ sung **Xem trước thẻ Threads trực tiếp** theo 5 giao diện (`Sáng`, `Tối`, `Kem ấm`, `Kính mờ`, `Đêm sâu`), Watermark & nhãn Meme ngay trong bước Tùy chỉnh.
  - Bổ sung **tự chèn nhãn Meme theo cảm xúc** vào cả bản xem trước lẫn thẻ MP4 xuất ra (iOS & Android), hỗ trợ thêm/sửa tên tài khoản (`@username`), đổi thứ tự lên/xuống và sao chép toàn bộ kịch bản.
  - Nâng cấp mục **Săn SP & Affiliate**: hiển thị đầy đủ tên ngành tiếng Việt và danh sách các bài hỏi sản phẩm tìm được để chọn phân tích từng bài.

## v3.0.4
- **Sửa triệt để quét bài viết Threads trên iPhone & Android**: gắn trực tiếp WebView vào cửa sổ hệ thống với cấu hình trình duyệt Desktop, cơ chế tự chờ DOM render + cuộn nạp bình luận, trích xuất chính xác bài gốc, bình luận nhiều tim và tìm kiếm theo chủ đề ngay trên điện thoại.
- **Đồng bộ đầy đủ chức năng Pro từ PC sang Mobile**:
  - **Săn Bài & Affiliate**: Quét truyện theo 5 chủ đề PC (Ma/Tâm linh, Cuộc sống, Hài hước, Gia đình, Tình yêu), ghép truyện dài, quét bài hỏi sản phẩm & gom bình luận theo ngành, tính điểm tiềm năng và tạo Caption SEO.
  - **Tạo Video nâng cao (Pro)**: Chọn & xếp hạng bình luận nổi bật, ẩn tên tác giả, chuẩn hoá từ đọc tắt & làm mềm từ nhạy cảm, Preset Kênh, 5 Preset Giọng đọc PC, nhập kịch bản thủ công (`---`) và Quét/Xuất hàng loạt nhiều link.
  - **Bản Free**: Giữ giao diện gọn nhẹ, tập trung vào quét bài viết mượt mà và vượt link Link4M 5 lượt/ngày.
- **Đồng bộ video nền & nhạc nền tặng kèm (`Minecraft Parkour`, `Nấu Ăn TikTok` & 4 bản nhạc nền PC)**: tích hợp trực tiếp vào bộ cài iOS `.ipa`, Android `.apk`, hỗ trợ chọn thêm video nền từ thư viện máy, chọn đủ 5 giao diện thẻ PC (`Sáng`, `Tối`, `Kem ấm`, `Kính mờ`, `Đêm sâu`), logo riêng bản Pro/Free và bảo đảm PC luôn có sẵn nền ngay cả khi thư mục trống.
- **Giao diện tối giản sang trọng & Hỗ trợ mở macOS 1 chạm**: thiết kế lại giao diện PC/Mobile theo tông trung tính tinh gọn; file `.dmg` macOS có sẵn **`Mo_App_Lan_Dau.command`** giúp cài và mở ngay chỉ với 1 nhấp đúp.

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
