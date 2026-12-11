# Bàn giao các việc còn lại (từ `ex10/docs/chat-log.md`)

## 1. Hiện trạng đã hoàn thành & commit
- **Việc 1 — Tìm kiếm theo nội dung ở màn "Lịch của tôi"**: Đã hoàn thành và commit riêng (`feat(my-bookings): add case-insensitive title search`).
  - Có ô tìm kiếm lọc ngay khi gõ theo `title`, không phân biệt chữ hoa chữ thường.
  - Không tìm thấy lịch nào thì hiện `"Không tìm thấy lịch phù hợp"`.
  - Đã giữ nguyên các chức năng Đổi giờ, Hủy lịch.

## 2. Cách tổ chức hội thoại đang áp dụng
- **Mỗi việc một hội thoại mới**, phạm vi file tách bạch, kiểm tra và `git commit` riêng sau khi xong từng việc.
- Không gộp chung hai việc còn lại vào cùng một hội thoại để tránh lẫn thay đổi giữa `server/` và các màn hình khác nhau.

## 3. Việc còn lại #1 (Việc 2): Hiện số lịch theo ngày ở màn "Phòng họp"
- **Mục tiêu**: Trên màn "Phòng họp" (`src/Rooms.jsx`), hiển thị số lịch của mỗi phòng trong một ngày người dùng chọn được.
- **Quy tắc đã chốt (gồm yêu cầu chị Linh)**:
  - Chỉ đếm lịch chưa hủy (`cancelled_at IS NULL`).
  - Ngày mặc định khi mở màn là `14/12/2026` (`2026-12-14`).
  - Cho phép người dùng đổi ngày (qua `<input type="date">`) và cập nhật lại số lịch tương ứng của từng phòng.
- **Phạm vi file dự kiến**: `server/index.js` (trả thêm số lịch theo query `?date=YYYY-MM-DD`, ví dụ ở `GET /api/rooms`) và `src/Rooms.jsx` (+ `src/styles.css` nếu cần style ô chọn ngày).
- **Lời giao đề xuất cho hội thoại mới**:
  ```text
  Làm việc trên dự án starter-booking-app (bản đã có commit Việc 1).
  Nhiệm vụ duy nhất (Việc 2): Hiện số lịch của mỗi phòng trong một ngày chọn được ở màn "Phòng họp".
  - Sửa `server/index.js` (`GET /api/rooms`) nhận query `?date=YYYY-MM-DD` (mặc định `2026-12-14`), trả thêm trường số lịch của từng phòng trong ngày đó và chỉ đếm lịch chưa hủy (`cancelled_at IS NULL`).
  - Sửa `src/Rooms.jsx` thêm bộ chọn ngày mặc định `2026-12-14` và hiển thị số lịch tương ứng trên mỗi thẻ phòng; khi đổi ngày thì gọi lại API và cập nhật số lịch.
  - Không sửa màn Đặt phòng, màn Lịch của tôi, hoặc bảng DB.
  - Kiểm tra: với ngày `2026-12-14` theo dữ liệu mẫu, Phòng Sen có 1 lịch, Phòng Trúc có 1 lịch, Phòng Mai có 0 lịch; thử hủy 1 lịch rồi kiểm tra số đếm giảm đi. Chạy `npm run build` rồi commit riêng cho Việc 2.
  ```

## 4. Việc còn lại #2 (Việc 3): Đổi tiêu đề màn "Đặt phòng"
- **Mục tiêu**: Đổi tiêu đề trang của màn Đặt phòng từ `"Đặt phòng họp"` thành `"Đặt phòng mới"`.
- **Quy tắc đã chốt**:
  - Đổi giá trị `TITLES.book` trong `src/main.jsx` thành `'Đặt phòng mới'` (giữ nguyên nhãn nút điều hướng nếu không có yêu cầu đổi).
- **Phạm vi file dự kiến**: `src/main.jsx`.
- **Lời giao đề xuất cho hội thoại mới**:
  ```text
  Làm việc trên dự án starter-booking-app.
  Nhiệm vụ duy nhất (Việc 3): Đổi tiêu đề màn "Đặt phòng" (`TITLES.book` trong `src/main.jsx`) từ "Đặt phòng họp" thành "Đặt phòng mới".
  Không sửa logic form đặt phòng, không sửa màn Phòng họp, màn Lịch của tôi hay `server/`.
  Chạy `npm run build`, mở màn Đặt phòng kiểm tra tiêu đề `<h1>` hiển thị đúng "Đặt phòng mới" và commit riêng cho Việc 3.
  ```
