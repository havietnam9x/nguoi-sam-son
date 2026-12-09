# Lên lịch bài trên Meta Business Suite

Trình soạn: https://business.facebook.com/latest/composer?asset_id=1576788269250646&business_id=644066989387992 (fanpage Sầm Sơn Beach; Chrome có quyền quản trị, chọn theo deviceId trong bộ nhớ dự án).

## Tải ảnh vào trình soạn (không có công cụ tải file)

Trang Facebook chặn fetch ra ngoài (CSP) và dán ảnh bằng Ctrl+V không ăn. Cách đã chạy được:

1. Trong tab trình soạn, chạy JS: ghi đè `HTMLInputElement.prototype.click` để khi bấm "Thêm ảnh/video" thì giữ lại ô chọn file (`window.__fi = this`) thay vì mở hộp thoại; thêm `window.addEventListener('message', ...)` để nhận ảnh.
2. Cách nhanh (8/12/2026): tạo một nút tạm trên trang, trong `onclick` gọi `window.open('https://samson.thanhhoa.gov.vn/van-hoa-xa-hoi')`, bấm thật nút đó. Tab con là trang cổng phường nên `fetch` được mọi ảnh storage-vnportal.vnpt.vn; chạy JS ở tab con lấy hết Blob của các bài rồi `window.opener.postMessage({__samson:1, files:{'11-01':blob,...}}, '*')` một lần. Blob còn nguyên khi trình soạn chuyển sang lịch rồi mở trình soạn mới (trang một trang), nên lên lịch nhiều bài liền mà không phải tải lại.
   Cách cũ: mở ảnh gốc thành cửa sổ con bằng `window.open(url)` bên trong một trình xử lý click, rồi bấm thật một lần (popup cần thao tác người dùng). Sau đó điều hướng chính tab con đó sang từng URL ảnh khác, `window.opener` vẫn còn.
3. Trong tab con: `fetch(location.href)` lấy Blob, `window.opener.postMessage({__img:1, name, blob}, '*')`.
4. Bấm "Thêm ảnh/video", rồi: `new DataTransfer()`, thêm `new File([blob], name, {type:'image/jpeg'})` theo đúng thứ tự ảnh, gán `__fi.files = dt.files`, phát sự kiện `input` và `change`. Nếu lần đầu chưa hiện ảnh thì phát lại lần nữa.
5. Kiểm tra ảnh bìa trong khung xem trước đúng ảnh 01; sai thứ tự thì gỡ ảnh và thêm lại.

Nguồn ảnh: Wikimedia chỉ trả ảnh thu nhỏ ở bề rộng chuẩn (1280, 1920) hoặc bản gốc; cổng phường là storage-vnportal.vnpt.vn (lấy URL từ thẻ img trong bài, so tỉ lệ khung để chọn đúng ảnh).

## Gõ caption

- Gõ cả caption đến "#SamSonBeach", bấm Escape, gõ tiếp " #Hashtag2", Escape. Gõ liền một mạch thì hashtag cuối có thể bị bảng gợi ý nuốt mất.
- Phím Cmd/Ctrl+End trong ô này nhảy lên đầu bài, đừng dùng.
- Kiểm tra lại bằng innerText của ô contenteditable trước khi lên lịch.

## Đặt giờ

Chỉ đặt được giờ cách hiện tại ít nhất 20 phút.

Bật "Đặt ngày và giờ", bấm vào ô giờ rồi gõ giờ, bấm ô phút rồi gõ phút, bấm "Lên lịch". Hộp "Quảng cáo để tiếp cận..." hiện ra: chọn "Để sau". Kiểm tra ở Công cụ lập kế hoạch (content_calendar) đủ số bài, không trùng.

## Báo cáo vào nhóm Zalo qua MIO Hub

MIO Hub là ứng dụng Mac "MIO" (bundle `vn.theone.mio.app`) trên máy anh Nam. Mỗi nhóm Zalo là một cuộc chat với Claude Code (thư mục `~/code/zalo-bot`); cuộc chat "Zalo · HVN Giao việc" là nhóm duyệt bài và báo cáo.

1. Kết nối máy anh (`connect_device` mục đích `apps`), xin quyền ứng dụng MIO (`computer_resolve_access` rồi `computer_request_access`).
2. Mở cuộc chat "Zalo · HVN Giao việc". **Khi mở, ô tên cuộc chat đang được chọn: bấm vào ô "Nhắn cho Claude Code..." ở dưới trước khi gõ**, nếu không sẽ đổi tên cuộc chat.
3. Gõ lời nhắn: "Gửi đúng một tin sau vào nhóm Zalo HVN Giao việc: ..." rồi bấm Gửi; chờ agent báo đã gửi.
4. Nếu máy anh đang ở một ứng dụng toàn màn hình thì điều khiển nền không chạy: nhắn anh chuyển về màn hình thường.
