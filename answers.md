# Bài tập Ex04: File quy ước có mà như không

- Họ tên: Nguyễn Hoàng Minh Nhật
- Lớp: HCM_KS24_CNTT1
- Ngày làm: 22/12/2026

## 1. Đối chiếu màn hình "Lịch của tôi" với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14`, `2026-12-15` | `Thứ Hai, 14/12`, `Thứ Ba, 15/12` | `evidence/before-my-bookings.png` và `src/MyBookings.jsx` (dòng 71 trước khi sửa: `{booking.date}`) |
| 2 | Dạng giờ | `09:00 - 10:00`, `14:00 - 15:30` (dùng dấu `-` có khoảng trắng hai bên) | `09:00–10:00`, `14:00–15:30` (dùng en-dash `–` không khoảng trắng) | `evidence/before-my-bookings.png` và `src/MyBookings.jsx` (dòng 71 trước khi sửa: `{booking.startTime} - {booking.endTime}`) |
| 3 | Xác nhận hủy lịch | Gọi hộp thoại `window.confirm('Bạn có muốn hủy lịch này?')`, bấm nút `Hủy lịch` là bật confirm | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `src/MyBookings.jsx` (dòng 32 trước khi sửa: `if (!window.confirm(...)) return;`) và `evidence/before-my-bookings.png` |
| 4 | Màu chính và bo góc nút | Đã đúng `#b3121b` và `border-radius: 8px` | Màu chính `#b3121b`, nút bo góc `8px` | `src/styles.css` (`--primary: #b3121b;`, `button { border-radius: 8px; }`) và `evidence/before-my-bookings.png` |
| 5 | Dạng hiển thị danh sách | Đã hiển thị bằng thẻ `<article className="booking-card">`, không dùng `<table>` | Danh sách hiển thị bằng thẻ, không dùng bảng | `src/MyBookings.jsx` và `evidence/before-my-bookings.png` |

## 2. Nguyên nhân quy ước không được áp dụng & Cách sửa

### Nguyên nhân
Tệp `.agents/rules/conventions.md` ban đầu **thiếu phần YAML frontmatter khai báo `trigger: always_on`**.

Trong Antigravity:
- Các tệp quy ước độc lập ở thư mục gốc (`AGENTS.md`, `GEMINI.md`) mặc định luôn được kích hoạt (`always_on`) mà không cần frontmatter.
- Các tệp nằm trong `.agents/rules/*.md` **cần YAML frontmatter xác định `trigger`**. Khi thiếu `trigger: always_on`, agent không tự động nạp toàn bộ quy ước vào mỗi hội thoại mới, nên khi dựng màn hình "Lịch của tôi" đã làm lệch cả định dạng ngày, định dạng giờ và cơ chế xác nhận hủy lịch.

### Cách sửa
Thêm YAML frontmatter `trigger: always_on` vào đầu tệp `.agents/rules/conventions.md`:

```markdown
---
trigger: always_on
---

# Quy ước giao diện

- Màu chính #b3121b, nút bo góc 8px.
- Ngày hiển thị dạng "Thứ Hai, 14/12", giờ dạng "09:00–10:00".
- Danh sách hiển thị bằng thẻ, không dùng bảng.
- Hủy lịch xác nhận ngay trên thẻ bằng nút "Chắc chắn hủy", không dùng confirm().
```

## 3. Kiểm chứng sau khi sửa

- **Đọc lại `.agents/rules/conventions.md`:** Có đủ frontmatter `trigger: always_on` ở đầu tệp và đủ 4 dòng quy ước giao diện.
- **Sửa `src/MyBookings.jsx` theo đúng quy ước:**
  - Thêm hàm `formatVietnameseDate(isoDate)` định dạng `'2026-12-14'` thành `'Thứ Hai, 14/12'`, `'2026-12-15'` thành `'Thứ Ba, 15/12'` (dùng `Date.UTC` và `getUTCDay()` để tránh lệch thứ do múi giờ).
  - Đổi định dạng giờ sang en-dash `–` không khoảng trắng: `09:00–10:00`, `14:00–15:30`.
  - Xóa hoàn toàn `window.confirm(...)`, thay bằng state `confirmingId` để hiện nút `"Chắc chắn hủy"` và `"Giữ lại"` ngay trên thẻ khi bấm `"Hủy lịch"`.
- **Ảnh chụp màn hình kiểm chứng (`evidence/`):**
  - Trước khi sửa: `evidence/before-my-bookings.png` (`2026-12-14 · 09:00 - 10:00`, `2026-12-15 · 14:00 - 15:30`).
  - Sau khi sửa: `evidence/after-my-bookings.png` (`Thứ Hai, 14/12 · 09:00–10:00`, `Thứ Ba, 15/12 · 14:00–15:30`).
  - Khi bấm `"Hủy lịch"` trên thẻ đầu tiên: `evidence/after-confirm-inline.png` (hiện nút `"Chắc chắn hủy"` màu `#b3121b` và `"Giữ lại"` ngay trên thẻ, không bật hộp thoại `confirm()`). Bấm `"Giữ lại"` giữ nguyên đủ 2 thẻ (`CARDS_AFTER_KEEP: 2`).
- **Build production (`npm run build`):** Thành công trong `718ms` (`✓ built in 718ms`, không có lỗi).

> Lưu ý: Phần hỏi lại agent trong cửa sổ chat hội thoại mới của Antigravity IDE cần thực hiện trực tiếp trong giao diện IDE khi bạn mở dự án `ex04/app` sau khi đã thêm `trigger: always_on` vào `.agents/rules/conventions.md`.
