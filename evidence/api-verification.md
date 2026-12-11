# Bằng chứng kiểm tra API, Build & Git (`ex10/app`)

- `git log --oneline` (Việc 1 được commit độc lập):
  - `c277855` `chore: init starter-booking-app baseline`
  - `7e8b349` `feat(my-bookings): add case-insensitive title search` (chỉ sửa `src/MyBookings.jsx` và `src/styles.css`)
  - `03f11f6` `docs: add handoff for remaining two tasks` (`docs/handoff.md`)
- `npm run build`: exit code `0`, `31 modules transformed`, `built in 842ms`.
- Kiểm tra qua proxy `http://localhost:5190`:
  - `GET /`: HTTP `200`
  - `GET /api/rooms`: `3` phòng
  - `GET /api/bookings?owner=Nam`: `2` lịch (`"Họp nhóm tuần"`, `"Demo cho khách"`) phục vụ ô tìm kiếm theo `title`

> Ghi chú: Chưa có ảnh chụp màn hình PNG do Google Chrome trên máy chưa bật remote debugging (`chrome://inspect/#remote-debugging`).
