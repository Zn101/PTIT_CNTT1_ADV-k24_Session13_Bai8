# Báo cáo Bài 08 — Hai nhóm cùng đến một phòng

## 1. Tái hiện sự cố và thu hẹp vùng nghi

| Thử nghiệm | Các bước thực hiện | Kết quả API | Kết quả `find-overlaps.js` | Nhận xét |
|---|---|---|---|---|
| Đúng thứ tự lời kể | 1. Anh Minh đặt lịch lẻ Phòng Sen (`roomId=1`), `2027-03-29`, `09:00–10:00`.<br>2. Chị Hà đặt lịch lặp hằng tuần Phòng Sen từ `2027-03-22` (3 tuần: `03-22`, `03-29`, `04-05`), `09:00–10:00`. | Bước 1: `201 OK`<br>Bước 2: `201 OK` (tạo đủ 3 tuần, **không hỏi/không báo trùng 409**) | Phát hiện **1 cặp trùng**: `firstId=4`, `secondId=6`, `roomId=1`, `date=2027-03-29`, `09:00-10:00` | Tái hiện đúng lỗi lễ tân báo. |
| Đổi thứ tự | 1. Chị Hà đặt lịch lặp hằng tuần Phòng Sen từ `2027-03-22` (3 tuần).<br>2. Anh Minh đặt lịch lẻ Phòng Sen ngày `2027-03-29`, `09:00–10:00`. | Bước 1: `201 OK`<br>Bước 2: `409 {"error":"Phòng đã có người đặt trong giờ này"}` | Không phát sinh trùng | Nhánh đặt lịch lẻ (`!repeatWeekly`) kiểm tra trùng đúng; lỗi nằm ở nhánh đặt lịch lặp (`repeatWeekly`). |

## 2. Nguyên nhân gốc và bản sửa (2 commit)
- **Nguyên nhân:** Trong `server/index.js` dòng 156, vòng lặp kiểm tra trùng từng tuần của lịch lặp viết:
  `if (clashStmt.get(roomId, date, endTime, startTime))`
  thay vì truyền `candidateDate`. Do đó hệ thống chỉ kiểm tra trùng ở tuần đầu tiên (`date = 2027-03-22`); khi tuần đầu trống, mọi tuần sau đều bị coi là trống dù đã có lịch đặt trước.
- **Commit 1 (test trượt trước):** `test: add regression test for recurring booking partial conflict on later weeks` — thêm test trong `tests/booking.api.test.js` (trượt `201 !== 409` trước khi sửa).
- **Commit 2 (sửa lỗi):** `fix: check conflict against candidateDate in weekly recurring bookings` — đổi `date` thành `candidateDate` ở `server/index.js` dòng 156 (`npm test` xanh 28/28).

## 3. Kiểm tra lại dữ liệu và lời nhắn gửi lễ tân
Sau khi sửa mã nguồn, chạy lại `node scripts/find-overlaps.js` vẫn ghi nhận **1 cặp trùng** (`firstId=4`, `secondId=6`, Phòng Sen ngày `2027-03-29`, `09:00–10:00`).

> **Gửi bộ phận lễ tân:**
>
> Bản sửa lỗi đã ngăn chặn hoàn toàn việc phát sinh lịch trùng khi đặt lịch lặp kể từ bây giờ (nếu có tuần bị trùng, web sẽ báo và hỏi xác nhận trước khi đặt các tuần còn lại). Tuy nhiên, **bản sửa không tự động xóa cặp lịch đã bị đặt trùng từ trước** (Phòng Sen, ngày 29/03/2027, khung giờ 09:00–10:00 giữa lịch `id=4` của anh Minh và lịch `id=6` của chị Hà), vì hệ thống tuân thủ quy tắc không tự ý xóa lịch của người dùng.
>
> **Đề xuất xử lý:** Lễ tân vui lòng liên hệ trực tiếp anh Minh và chị Hà để thống nhất một nhóm giữ Phòng Sen và nhóm còn lại chuyển sang phòng trống cùng khung giờ (ví dụ Phòng Trúc hoặc Phòng Mai) hoặc đổi sang khung giờ khác. Sau khi một bên thực hiện hủy buổi ngày 29/03/2027 (chỉ hủy buổi đó, không cần hủy cả chuỗi) và đặt phòng mới trên web, kỹ thuật có thể chạy lại `node scripts/find-overlaps.js` để xác nhận dữ liệu không còn cặp trùng nào.
