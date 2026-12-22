# Nhật ký giao việc

- Họ tên: Võ Nguyễn Quốc Đạt
- Lớp: HCM_KS24_CNTT1
- Ngày làm: 22/12/2026

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu màn hình "Lịch của tôi" trong `ex04/app` với `.agents/rules/conventions.md`, tìm nguyên nhân file quy ước không được áp dụng. | Chỉ ra 3 điểm lệch trên `src/MyBookings.jsx` (ngày ISO `YYYY-MM-DD`, giờ dấu `-` có khoảng trắng, dùng `window.confirm`) và phát hiện `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on`. | Đọc trực tiếp `.agents/rules/conventions.md`, `src/MyBookings.jsx`, `src/styles.css` và chụp ảnh màn hình trước khi sửa (`evidence/before-my-bookings.png`). |
| 2 | Sửa `.agents/rules/conventions.md` để quy ước luôn có mặt ở mọi hội thoại và sửa màn hình "Lịch của tôi" theo đúng quy ước. | Thêm frontmatter `trigger: always_on` vào `.agents/rules/conventions.md`; sửa `src/MyBookings.jsx` thêm `formatVietnameseDate`, đổi giờ sang en-dash `–` không khoảng trắng, thay `window.confirm` bằng nút xác nhận inline `"Chắc chắn hủy"` / `"Giữ lại"`. | Chụp `evidence/after-my-bookings.png` và `evidence/after-confirm-inline.png` trên trình duyệt headless; kiểm bấm `"Hủy lịch"` hiện đúng `"Chắc chắn hủy"` và `"Giữ lại"`, bấm `"Giữ lại"` còn nguyên 2 thẻ; chạy `npm run build` đạt (`✓ built in 718ms`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở trạng thái ban đầu của dự án (khi agent dựng "Lịch của tôi" trước đó), agent đã bỏ qua 3 quy ước trong `.agents/rules/conventions.md`: hiển thị ngày `2026-12-14` thay vì `Thứ Hai, 14/12`, hiển thị giờ `09:00 - 10:00` thay vì `09:00–10:00`, và dùng `window.confirm(...)` thay vì nút xác nhận `"Chắc chắn hủy"` ngay trên thẻ.
- Phát hiện bằng cách nào: Đối chiếu trực tiếp nội dung `.agents/rules/conventions.md` với mã nguồn `src/MyBookings.jsx` và ảnh chụp màn hình thật `evidence/before-my-bookings.png`; sau đó đối chiếu tài liệu Rules của Antigravity và phát hiện `.agents/rules/conventions.md` thiếu frontmatter `trigger: always_on`.
- Đã xử lý và kiểm lại ra sao: Thêm `---\ntrigger: always_on\n---` vào đầu `.agents/rules/conventions.md` và sửa cả 3 điểm trong `src/MyBookings.jsx`. Kiểm lại bằng ảnh chụp `evidence/after-my-bookings.png` (đúng `Thứ Hai, 14/12 · 09:00–10:00`, `Thứ Ba, 15/12 · 14:00–15:30`), `evidence/after-confirm-inline.png` (xác nhận ngay trên thẻ với `"Chắc chắn hủy"` và `"Giữ lại"`, không dùng `confirm()`), và `npm run build` không lỗi.
