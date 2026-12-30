# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Trong `ex06/app/server/index.js`, ba đường `POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel`, và `PATCH /api/bookings/:id/reschedule` đang lặp lại đoạn đọc request body và `JSON.parse`. Hãy tách phần đọc dữ liệu này thành một hàm dùng chung, giữ nguyên hoàn toàn hành vi cũ (đặc biệt cách xử lý dữ liệu trống và `null` ở từng đường), không sửa file test, không thêm tính năng, không sửa lỗi khác, và commit riêng phần refactor. | Agent tách hàm `readJsonBody(request, {allowEmpty = false} = {})` trong `server/index.js` và thay thế cả 3 chỗ lặp (`POST /api/bookings` dùng `allowEmpty: false`, hai đường `/cancel` và `/reschedule` dùng `allowEmpty: true`), commit riêng `5adca6d` chỉ sửa duy nhất `server/index.js` (`+22/-28` dòng). | Chạy `npm test` (27/27 pass), chạy `node scripts/capture-responses.js after.txt`, so sánh `git diff --no-index before.txt after.txt` thấy rỗng (exit code `0`), và kiểm tra `git show --stat 5adca6d` xác nhận chỉ đổi `server/index.js`, không chạm file test. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch nào sau khi kiểm tra.
- Phát hiện bằng cách nào: Đã đối chiếu chi tiết cả 3 quy tắc nghiệp vụ:
  1. Kiểm tra `git diff --no-index before.txt after.txt` (15 yêu cầu gồm body hợp lệ, trùng lịch, body trống `""`, JSON hỏng `{bad`, `null` trên cả 3 đường đặt/hủy/đổi giờ và GET): đầu ra trống, mã thoát `0` — hành vi giữ nguyên 100%.
  2. Kiểm tra `npm test`: toàn bộ 27/27 test đều qua.
  3. Kiểm tra `git show --stat 5adca6d`: chỉ thay đổi duy nhất `server/index.js`, không sửa bất kỳ file test hay hành vi nào khác, và được tách thành commit riêng.
- Đã xử lý và kiểm lại ra sao: Không cần chỉnh sửa thêm.
