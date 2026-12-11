# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Làm việc trong dự án d:\Dowload\homework-session-05-bank\ex10\app. Nhiệm vụ duy nhất (Việc 1): Thêm ô tìm kiếm theo nội dung (title) ở màn "Lịch của tôi" (src/MyBookings.jsx). Yêu cầu chi tiết: Chỉ hiển thị ô tìm kiếm khi người dùng có ít nhất 1 lịch đặt phòng (nếu danh sách gốc bookings rỗng hoàn toàn thì vẫn giữ trạng thái rỗng ban đầu "Bạn chưa có lịch đặt phòng nào." và nút "Đặt phòng"). Lọc ngay khi gõ (onChange), tìm theo nội dung cuộc họp (booking.title), không phân biệt chữ hoa chữ thường (và nên .trim() khoảng trắng đầu/cuối từ khóa khi so khớp). Khi từ khóa tìm kiếm không khớp lịch nào, hiển thị đúng thông báo: Không tìm thấy lịch phù hợp. Giữ nguyên style chung của dự án (src/styles.css), không thay đổi chức năng Đổi giờ, Hủy lịch ở MyBookings.jsx, không sửa màn Phòng họp, Đặt phòng, tiêu đề màn Đặt phòng hay server/. Chạy npm run build trong ex10/app để kiểm tra build thành công. Không chạy git commit.` | Cập nhật `src/MyBookings.jsx` (thêm state `searchQuery`, ô `<input type="search">`, lọc case-insensitive theo `title`, hiển thị `"Không tìm thấy lịch phù hợp"` khi không khớp) và `src/styles.css`; `npm run build` thành công. | Đọc `git diff` xác nhận chỉ chạm đúng 2 file của Việc 1; khởi chạy server + Vite ở cổng 5190, xác nhận HTML 200 và dữ liệu `GET /api/bookings?owner=Nam` trả 2 lịch (`"Họp nhóm tuần"`, `"Demo cho khách"`), tạo commit riêng `7e8b349` cho Việc 1 và viết `docs/handoff.md` cho 2 việc còn lại. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ làm lệch hay thiếu trong lần giao tách riêng Việc 1 (chỉ chưa chụp được ảnh trình duyệt trực tiếp do Chrome chưa bật remote debugging).
- Phát hiện bằng cách nào: Đọc `git diff`, kiểm tra điều kiện danh sách gốc rỗng vs kết quả tìm kiếm rỗng, kiểm tra `npm run build` và API `GET /api/bookings?owner=Nam`.
- Đã xử lý và kiểm lại ra sao: Commit riêng Việc 1 (`7e8b349`) trên nhánh `master` của `ex10/app` và tách `docs/handoff.md` để bàn giao 2 việc còn lại cho 2 hội thoại mới độc lập.
