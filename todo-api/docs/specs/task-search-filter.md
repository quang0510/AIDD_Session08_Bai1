# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 2026-12-16 · Người viết: Agent (theo hỏi đáp) · Người duyệt: Nam · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app Việc của nhóm (Hà và chị Linh), mình muốn tìm kiếm theo tên việc và lọc danh sách việc theo người phụ trách, trạng thái hoàn thành và khoảng hạn trên `GET /tasks`, để tìm nhanh đúng các việc cần theo dõi trên màn hình nhóm.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. Tìm theo một phần tên việc có dấu: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, trả về 2 việc: #1, #5.
2. Tìm không phân biệt chữ hoa, chữ thường (Caps Lock): `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, trả về 2 việc: #1, #5.
3. Tìm khi gõ không dấu tiếng Việt: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, trả về 2 việc: #1, #5.
4. Tìm không dấu với chữ `đ`: `node scripts/try-request.js GET "/tasks?q=du lieu demo"` → HTTP 200, trả về 1 việc: #2.
5. Tìm với khoảng trắng thừa ở đầu, cuối và giữa hai từ: `node scripts/try-request.js GET "/tasks?q=  dang   nhap  "` → HTTP 200, trả về 2 việc: #1, #5.
6. Tham số tìm `q` rỗng (khi xóa hết chữ trong ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả về đủ 6 việc: #1, #2, #3, #4, #5, #6.
7. Tìm từ khóa không khớp việc nào (không có kết quả): `node scripts/try-request.js GET "/tasks?q=khongtontai"` → HTTP 200, trả về mảng rỗng `[]`.
8. Lọc theo người phụ trách (`assignee_id`): `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả về 2 việc: #2, #3.
9. Lọc theo người phụ trách không có việc nào: `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, trả về mảng rỗng `[]`.
10. Lọc theo khoảng hạn `due_from` và `due_to` (loại bỏ việc chưa đặt hạn `#4` có `due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14"` → HTTP 200, trả về 4 việc: #1, #2, #3, #5.
11. Lọc chỉ có `due_from` (hạn từ ngày trở đi, bỏ qua việc `due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-13"` → HTTP 200, trả về 3 việc: #3, #5, #6.
12. Lọc chỉ có `due_to` (hạn đến ngày trở về trước, bỏ qua việc `due_date: null`): `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, trả về 2 việc: #1, #2.
13. Kết hợp lọc `done` và `assignee_id`: `node scripts/try-request.js GET "/tasks?done=false&assignee_id=3"` → HTTP 200, trả về 1 việc: #5.
14. Kết hợp nhiều bộ lọc cùng lúc (`q`, `done`, `due_from`, `due_to`): `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&due_from=2026-12-10&due_to=2026-12-15"` → HTTP 200, trả về 1 việc: #5.
15. Tham số lọc có giá trị rỗng (ví dụ `assignee_id=` hoặc `due_from=`): `node scripts/try-request.js GET "/tasks?assignee_id=&due_from="` → HTTP 200, bỏ qua bộ lọc rỗng, trả về đủ 6 việc: #1, #2, #3, #4, #5, #6.
16. Đầu vào sai định dạng cho `assignee_id`: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. Đầu vào sai cho khoảng hạn (`due_from` không hợp lệ hoặc `due_from > due_to`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. Tham số lạ không hỗ trợ: `node scripts/try-request.js GET "/tasks?status=done"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Giữ nguyên hành vi và kiểm thử cũ chạy đúng (`done=maybe` vẫn trả 400 `INVALID_QUERY`, các route khác không đổi): `npm run check` → mã thoát 0, 0 lỗi kiểm tên, 6/6 test qua hết.

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách (chị Linh xác nhận để lần sau).
- Sắp xếp danh sách việc hoặc chia trang (chị Linh xác nhận giữ thứ tự như danh sách hiện nay).
- Thay đổi cấu trúc JSON của từng việc trả về trong mảng kết quả.
- Sửa đổi dữ liệu trong `data/tasks.json` hoặc các route khác ngoài `GET /tasks`.
- Lưu lịch sử tìm kiếm hoặc bộ lọc mặc định phía server.
