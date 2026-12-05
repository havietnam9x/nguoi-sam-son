# nguoi-sam-son

Skill Claude Code của The One cho series **"Chuyện con người, lịch sử Sầm Sơn"** trên fanpage Sầm Sơn Beach (facebook.com/samsonbeach).

Skill làm gì:

- Tìm chuyện từ nhiều nguồn kiểm chứng được: cổng phường samson.thanhhoa.gov.vn, báo chí, Wikimedia Commons.
- Viết caption ngắn, kể chuyện qua ảnh, mở bằng hook in đậm, kèm 3-4 phương án hook, hashtag #SamSonBeach.
- Soạn thư mục bài `NN | Nhánh | Tên bài` trong "Bài chưa Đăng" trên Google Drive, gồm 1 Google Doc và ảnh, để anh Nam duyệt.

Mẫu được duyệt ngày 6/12/2026.

## Cài đặt

```
/plugin marketplace add havietnam9x/nguoi-sam-son
/plugin install nguoi-sam-son@nguoi-sam-son
```

Hoặc chép thư mục `skills/nguoi-sam-son` vào `~/.claude/skills/`.

## Cấu trúc

```
.claude-plugin/plugin.json, marketplace.json
skills/nguoi-sam-son/
  SKILL.md                      quy trình, khung caption, quy tắc
  references/cong-thuc-hook.md  công thức hook và ví dụ đã duyệt
  references/nguon.md           nguồn và dữ kiện đã kiểm
  references/anh.md             chọn ảnh, quyền dùng ảnh, cách tải
  references/lich-va-chu-de.md  lịch 16 bài đầu
  assets/mau-doc.html           mẫu Google Doc một bài
```
