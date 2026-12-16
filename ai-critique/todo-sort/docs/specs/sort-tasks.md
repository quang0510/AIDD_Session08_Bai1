# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam (đã phản biện và sửa) · Trạng thái: đã sửa, chờ chị Linh duyệt các điểm bổ sung
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự.
1. Xếp theo hạn, hạn sớm trước (việc chưa có hạn `due_date: null` xuống cuối danh sách — đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4.
2. Xếp theo hạn, hạn muộn trước (việc chưa có hạn `due_date: null` vẫn ở cuối danh sách — đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4.
3. Xếp theo tên tiếng Việt A→Z (`localeCompare('vi')`, chữ `Đ` sau `D` — đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #1, #4, #3, #5, #6.
4. Kết hợp lọc `done=false` và `sort=due_date` (lời Hà: app hay gọi kèm `done=false`): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, việc #2, #5, #3, #6, #4 (bỏ #1 đã xong).
5. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, việc #1, #2, #3, #4, #5, #6 theo số việc.
6. Tham số `sort` rỗng (đề xuất coi như không xếp, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort="` → HTTP 200, việc #1, #2, #3, #4, #5, #6 theo số việc.
7. Tham số `sort` sai giá trị (lời Hà: báo lỗi như `done=maybe`): `node scripts/try-request.js GET "/tasks?sort=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. Không ảnh hưởng phần cũ (`done=maybe` vẫn trả 400 `INVALID_QUERY`, các route khác giữ nguyên): `npm run check` → `Kiểm tên: 0 lỗi.`, 6/6 test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).
- Xếp ngược theo tên (`sort=-title`, chờ chị Linh xác nhận có cần không).

## Cách xếp đã chốt
- Tham số `sort` nhận ba giá trị: `due_date`, `-due_date`, `title` (dấu trừ là xếp ngược, lời Hà).
- Không gửi `sort` (hoặc `sort=` rỗng) thì giữ thứ tự như hiện nay (lời chị Linh).
- Việc có `due_date: null` luôn xếp cuối danh sách khi xếp theo `due_date` hoặc `-due_date` (đề xuất, chờ chị Linh duyệt).
- Hai việc có cùng `due_date` hoặc cùng `title` giữ nguyên thứ tự theo `id` tăng dần (ổn định).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn (`INVALID_QUERY`); dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
