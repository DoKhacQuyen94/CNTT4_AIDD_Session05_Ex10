# S05 Bài 10 — Gỡ một hội thoại làm ba việc (`starter-booking-app`)

## 1. Tách các việc từ `docs/chat-log.md`

1. **Việc 1 — Tìm kiếm theo nội dung ở màn "Lịch của tôi"** (`src/MyBookings.jsx`):
   - Đã chốt: Thêm ô tìm theo nội dung (`title`), lọc ngay khi gõ, không phân biệt chữ hoa chữ thường; **(yêu cầu chị Linh)** tìm không ra lịch nào thì hiện `"Không tìm thấy lịch phù hợp"`.
2. **Việc 2 — Hiện số lịch theo ngày chọn được ở màn "Phòng họp"** (`server/index.js` + `src/Rooms.jsx`):
   - Đã chốt: Màn Phòng họp hiện số lịch của mỗi phòng trong một ngày chọn được; **(yêu cầu chị Linh)** lịch đã hủy (`cancelled_at IS NULL`) không được đếm và ngày mặc định là `14/12/2026` (`2026-12-14`).
3. **Việc 3 — Đổi tiêu đề màn "Đặt phòng"** (`src/main.jsx`):
   - Đã chốt: Đổi tiêu đề màn Đặt phòng (`TITLES.book`) thành `'Đặt phòng mới'`.

## 2. So sánh các cách tổ chức hội thoại

| Cách tổ chức | Dễ kiểm | Dễ bỏ một việc | Số lần phải giải thích lại | Nguy cơ lẫn việc |
|---|---|---|---|---|
| **Cách 1: Mỗi việc một hội thoại riêng, làm xong kiểm và commit riêng ngay** (3 hội thoại, 3 commit) | Rất cao (mỗi commit chỉ chứa đúng 1 việc) | Rất dễ (bỏ hoặc revert 1 commit không ảnh hưởng việc khác) | 3 lần (giảm tối đa khi đọc từ `docs/handoff.md`) | Rất thấp (tách biệt hoàn toàn ngữ cảnh và file) |
| **Cách 2: Một hội thoại làm tuần tự từng việc, xong việc nào kiểm và commit việc đó** (1 hội thoại, 3 commit) | Trung bình (ngữ cảnh dài dễ sót chi tiết nhỏ) | Trung bình (phải dọn working tree sạch trước khi chuyển việc) | 1 lần (chỉ giải thích bối cảnh chung ban đầu) | Trung bình–Cao (dễ lẫn như `chat-log.md` của Nam) |

**Cách được chọn**: **Cách 1 (1 việc = 1 hội thoại riêng = 1 commit)** kết hợp [docs/handoff.md](./docs/handoff.md) để đảm bảo `"Mỗi việc phải kiểm và commit riêng được"`.

## 3. Lời giao cho từng việc

- **Việc 1 (đã làm và commit tại `7e8b349`)**:
  ```text
  Làm việc trong dự án `d:\Dowload\homework-session-05-bank\ex10\app`.
  Nhiệm vụ duy nhất (Việc 1): Thêm ô tìm kiếm theo nội dung (`title`) ở màn "Lịch của tôi" (`src/MyBookings.jsx`).
  - Chỉ hiển thị ô tìm kiếm khi người dùng có ít nhất 1 lịch đặt phòng (nếu danh sách gốc rỗng thì giữ nguyên trạng thái rỗng ban đầu).
  - Lọc ngay khi gõ, không phân biệt chữ hoa chữ thường theo `booking.title`.
  - Khi không khớp lịch nào, hiển thị đúng thông báo: `Không tìm thấy lịch phù hợp`.
  - Giữ nguyên chức năng Đổi giờ, Hủy lịch; không sửa màn khác hay `server/`. Chạy `npm run build` kiểm tra.
  ```
- **Việc 2 và Việc 3**: Xem chi tiết bối cảnh, quy tắc đã chốt và lời giao đầy đủ trong [docs/handoff.md](./docs/handoff.md).
