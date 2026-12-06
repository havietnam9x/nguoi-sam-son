# Lấy ảnh cho bài

## Chọn ảnh

- 2-3 ảnh mỗi bài. Ảnh bìa là ảnh kể chuyện mạnh nhất và khớp với hook.
- Bài lịch sử: đặt ảnh xưa cạnh ảnh nay cùng một góc thì rất mạnh (ví dụ bưu ảnh đền Độc Cước 1905 và bậc đá hôm nay).
- Không dùng ảnh chụp riêng một trẻ em làm tâm điểm.
- Ảnh do Trang tự chụp luôn tốt hơn; ghi vào Doc gợi ý chụp lại nếu có thể (góc, giờ).

## Quyền dùng ảnh

- Ảnh từ cổng phường hay báo: ghi "Nguồn và ảnh: tên nguồn (ngày)".
- Ảnh Wikimedia Commons: đọc giấy phép. CC BY / CC BY-SA bắt buộc ghi tên tác giả và giấy phép, gõ vào phần mô tả của ảnh khi lên lịch, không ghi trong caption ("Ảnh: Bùi Thụy Đào Nguyên (CC BY-SA 4.0)"). Ảnh hơn 100 năm (bưu ảnh thời Pháp) là phạm vi công cộng, vẫn ghi nguồn.
- Không lấy ảnh từ trang cá nhân hay fanpage khác khi chưa xin phép.

## Cách tải về (môi trường đám mây)

Máy chủ ảnh của cổng phường (storage-vnportal.vnpt.vn) và Wikimedia chặn tải trực tiếp từ máy đám mây (curl bị proxy từ chối). Cách đã chạy được:

1. Dùng Chrome (Claude in Chrome, trình duyệt "Browser 2"), mở trang bài, lấy URL ảnh bằng `javascript_tool`: `[...document.querySelectorAll('img')].filter(i=>i.naturalWidth>400).map(i=>i.src)`.
2. Mở thẳng URL ảnh, cho ảnh phủ kín khung (`object-fit:contain`, nền đen), đưa chuột ra góc.
3. Dùng `computer` zoom vào đúng vùng ảnh với `save_to_disk: true`, `scale: 1` để lưu ảnh rộng khoảng 1270-1500 px (đủ nét cho Facebook).
4. Chuyển PNG sang JPG chất lượng 92 bằng Pillow, đặt trong /home/claude (thư mục /tmp không gửi được), tải lên Drive bằng tham chiếu `sha256:<hash>:<đường dẫn>` với `disableConversionToGoogleType: true`.

Wikimedia: lấy danh sách file qua API `commons.wikimedia.org/w/api.php?action=query&prop=imageinfo&iiprop=url|extmetadata` (chạy trong Chrome), đọc tác giả và giấy phép từ `extmetadata`, mở `Special:FilePath/<tên file>` để xem ảnh.

Nếu anh Nam cần ảnh gốc độ phân giải cao, nói rõ là phải tải tay.
