# Lấy ảnh cho bài

## Chọn ảnh

- Tối thiểu 3 ảnh mỗi bài (anh Nam 8/12/2026). Thiếu thì tìm thêm ảnh cùng sự kiện trên internet; không có thì 1-2 ảnh vẫn được, ghi lý do trong Doc. Không dùng ảnh chụp màn hình truyền hình có logo (TTV, baothanhhoa.vn). Ảnh bìa là ảnh kể chuyện mạnh nhất và khớp với hook.
- Bài lịch sử: đặt ảnh xưa cạnh ảnh nay cùng một góc thì rất mạnh (ví dụ bưu ảnh đền Độc Cước 1905 và bậc đá hôm nay).
- Không dùng ảnh chụp riêng một trẻ em làm tâm điểm.
- Ảnh do đội Sầm Sơn Beach tự chụp luôn tốt hơn; ghi vào Doc gợi ý chụp lại nếu có thể (góc, giờ).

## Quyền dùng ảnh

- Ảnh từ cổng phường hay báo: ghi "Nguồn và ảnh: tên nguồn (ngày)".
- Ảnh Wikimedia Commons: đọc giấy phép. CC BY / CC BY-SA bắt buộc ghi tên tác giả và giấy phép, gõ vào phần mô tả của ảnh khi lên lịch, không ghi trong caption ("Ảnh: Bùi Thụy Đào Nguyên (CC BY-SA 4.0)"). Ảnh hơn 100 năm (bưu ảnh thời Pháp) là phạm vi công cộng, vẫn ghi nguồn.
- Không lấy ảnh từ trang cá nhân hay fanpage khác khi chưa xin phép.

## Cách tải về nhanh nhất: nhờ Google Drive tải hộ (đã chạy 8/12/2026)

Máy đám mây không tải được ảnh cổng phường và Wikimedia, nhưng Google Drive thì tải được:

1. Lấy URL ảnh (cổng phường: thẻ `img` trong `.ArticleDetailControl .ArticleContent`; Commons: `thumburl` 1280 qua API).
2. Viết một file HTML tạm `<p>IMG NN-01</p><p><img src="URL" width="420"></p>...`, **tối đa khoảng 6 ảnh một file** (30 ảnh một lần thì Drive bỏ hết).
3. Tải lên Drive dạng `text/html` (Drive đổi thành Doc và nhúng ảnh), rồi `download_file_content` với `exportMimeType: text/html`: ảnh nằm trong `src="data:image/...;base64,..."`, giải mã ra file. Ảnh giữ gần nguyên độ phân giải (1080-2000 px).
4. Tải từng ảnh vào thư mục bài với `contentMimeType: image/jpeg` và **`disableConversionToGoogleType: true`** (quên cờ này thì Drive biến ảnh thành Google Doc). Bỏ Doc tạm vào thùng rác.
5. Ghép ảnh nhỏ thành một tờ xem nhanh để chọn ảnh bìa và loại ảnh có logo truyền hình.

## Cách tải về cũ (chụp màn hình qua Chrome)

Máy chủ ảnh của cổng phường (storage-vnportal.vnpt.vn) và Wikimedia chặn tải trực tiếp từ máy đám mây (curl bị proxy từ chối). Cách đã chạy được:

1. Dùng Chrome (Claude in Chrome, trình duyệt "Browser 2"), mở trang bài, lấy URL ảnh bằng `javascript_tool`: `[...document.querySelectorAll('img')].filter(i=>i.naturalWidth>400).map(i=>i.src)`.
2. Mở thẳng URL ảnh, cho ảnh phủ kín khung (`object-fit:contain`, nền đen), đưa chuột ra góc.
3. Dùng `computer` zoom vào đúng vùng ảnh với `save_to_disk: true`, `scale: 1` để lưu ảnh rộng khoảng 1270-1500 px (đủ nét cho Facebook).
4. Chuyển PNG sang JPG chất lượng 92 bằng Pillow, đặt trong /home/claude (thư mục /tmp không gửi được), tải lên Drive bằng tham chiếu `sha256:<hash>:<đường dẫn>` với `disableConversionToGoogleType: true`.

Wikimedia: lấy danh sách file qua API `commons.wikimedia.org/w/api.php?action=query&prop=imageinfo&iiprop=url|extmetadata` (chạy trong Chrome), đọc tác giả và giấy phép từ `extmetadata`, mở `Special:FilePath/<tên file>` để xem ảnh.

Nếu anh Nam cần ảnh gốc độ phân giải cao, nói rõ là phải tải tay.
