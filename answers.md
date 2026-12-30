# S13 Bài 06 - Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Phân tích trước khi refactor

Trong `server/index.js`, có ba đường API lặp lại vòng lặp đọc luồng yêu cầu (`for await (const chunk of request) raw += chunk`) và `JSON.parse`, nhưng xử lý **dữ liệu trống** khác nhau:

| STT | Đường gọi | Cách đọc dữ liệu cũ | Hành vi khi body trống (`""`) | Hành vi khi `{bad` | Hành vi khi `null` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `POST /api/bookings` | `JSON.parse(raw) \|\| {}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Thông tin chưa hợp lệ"}` |
| 2 | `PATCH / POST /api/bookings/:id/cancel` | Kiểm tra `if (raw.trim())` rồi mới `JSON.parse(raw)` | `200` (mặc định `scope = 'single'`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `200` (`scope = 'single'`) |
| 3 | `PATCH /api/bookings/:id/reschedule` | `(raw.trim() && JSON.parse(raw)) \|\| {}` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` |

## 2. Thay đổi đã thực hiện (Commit riêng: `5adca6d`)

- Tách hàm dùng chung `readJsonBody(request, {allowEmpty = false} = {})` trong `server/index.js`:
  - `POST /api/bookings` gọi `readJsonBody(request)` (`allowEmpty = false`) nên body trống vẫn ném lỗi parse và trả `400 {"error":"Dữ liệu không hợp lệ"}`.
  - `PATCH / POST /api/bookings/:id/cancel` và `PATCH /api/bookings/:id/reschedule` gọi `readJsonBody(request, {allowEmpty: true})` nên body trống trả `{ok: true, body: {}}`, giữ nguyên hành vi cũ cho cả hai đường.
- **Tuân thủ phạm vi:** chỉ sửa duy nhất `server/index.js` (`+22 / -28` dòng), **không** sửa file test, **không** thêm tính năng, **không** tiện tay sửa lỗi khác, và đã tách thành commit riêng (`Refactor duplicated request body reading into readJsonBody`).

## 3. Kết quả kiểm chứng không đổi hành vi

| Bước kiểm tra | Lệnh chạy | Kết quả |
| :--- | :--- | :--- |
| Test trước khi sửa | `npm test` | **27/27 pass, 0 fail** |
| Ghi phản hồi trước khi sửa | `node scripts/capture-responses.js before.txt` | Ghi 15 phản hồi vào `before.txt` |
| Test sau khi sửa | `npm test` | **27/27 pass, 0 fail** (không sửa file test) |
| Ghi phản hồi sau khi sửa | `node scripts/capture-responses.js after.txt` | Ghi 15 phản hồi vào `after.txt` |
| So sánh trước/sau | `git diff --no-index before.txt after.txt` | **Không có khác biệt** (exit code `0`) |

Xem chi tiết đầu ra chạy lệnh trong `evidence/01-before-refactor.txt` và `evidence/02-after-refactor-and-diff.txt`, cùng hai tệp đối chiếu `before.txt` và `after.txt`.
