# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tái hiện đúng 2 bước trong `docs/incident.md` (anh Minh đặt lịch lẻ Phòng Sen ngày `2027-03-29` lúc `09:00–10:00`, sau đó chị Hà đặt lịch lặp hằng tuần từ `2027-03-22` gồm 3 tuần), chạy `node scripts/find-overlaps.js`, rồi thử đổi thứ tự (lịch lặp trước, lịch lẻ sau) để thu hẹp vùng nghi. | Tái hiện thành công: đúng thứ tự sinh 1 cặp trùng (`id=4` và `id=6` ngày `2027-03-29`); đổi thứ tự thì bị chặn `409`, khoanh vùng lỗi nằm ở nhánh `repeatWeekly`. | Xem trực tiếp output HTTP status và bảng `find-overlaps.js` (`1 overlapping pair(s)`). |
| 2 | Viết test trượt tái hiện lỗi lịch lặp trùng tuần sau, chỉ rõ nguyên nhân gốc trong `server/index.js`, rồi mới sửa. Tách thành 2 commit riêng (1 commit test, 1 commit fix). Không tự xóa dữ liệu lịch hiện có trong CSDL. | Thêm test vào `tests/booking.api.test.js` (trượt `201 !== 409`), commit `test: ...`; chỉ ra lỗi dòng 156 `server/index.js` dùng `date` thay vì `candidateDate`, sửa đúng 1 dòng và commit `fix: ...` (28/28 test pass). | Kiểm tra log `npm test` trước sửa (fail 1/28) và sau sửa (pass 28/28), xem `git log --oneline` đủ 2 commit riêng và `git show` commit fix chỉ đổi 1 dòng. |
| 3 | Chạy lại `node scripts/find-overlaps.js` sau khi sửa để kiểm chứng dữ liệu hiện có không bị tự ý xóa, và viết hướng dẫn xử lý gửi lễ tân. | `find-overlaps.js` vẫn báo đúng 1 cặp trùng (`firstId=4, secondId=6` ngày `2027-03-29`), đồng thời soạn thông báo cho lễ tân giải thích bản sửa không xóa lịch cũ và hướng xử lý với anh Minh và chị Hà. | Xác nhận output `find-overlaps.js` giống trước khi sửa và đọc kỹ phần hướng dẫn lễ tân trong `answers.md`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch về mã nguồn hay quy tắc nghiệp vụ. `package-lock.json` có thay đổi nhẹ sau `npm install` và đã được hoàn tác trước khi làm việc.
- Phát hiện bằng cách nào: Kiểm tra bằng `git status` trước khi commit.
- Đã xử lý và kiểm lại ra sao: Chạy `git checkout -- package-lock.json`, xác nhận 2 commit sửa lỗi tách bạch (`test:` và `fix:`), chạy lại `npm test` (28/28 pass) và `node scripts/find-overlaps.js` (giữ nguyên cặp trùng cũ để lễ tân xử lý thủ công).
