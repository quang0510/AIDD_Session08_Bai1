# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Sinh viên thực hành
- Lớp: AIDD-S08
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): Antigravity IDE (Gemini 4 Hydrogen Medium)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `data/tasks.json`. Hỏi: "Hà và chị Linh cần tìm kiếm và lọc để làm gì trên app?" | Câu mở | "Hà: app sắp có màn hình Việc của nhóm với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong docs/api.md." | Lời Hà |
| 2 | Ô tìm kiếm chữ cần tìm trong trường nào và xử lý chữ hoa, không dấu, khoảng trắng thế nào? (Đề xuất: tìm trong `title`, không phân biệt hoa thường/dấu, trim khoảng trắng) | Lựa chọn | "Hà: ô tìm là tìm theo tên việc, gõ một phần tên là phải ra, hay gõ không dấu, Caps Lock, thừa dấu cách. Chị Linh: ô tìm chỉ tìm trong tên việc thôi." | Lời Hà |
| 3 | Ngoài `done`, người dùng cần lọc theo các tiêu chí nào nữa và kết hợp nhiều bộ lọc ra sao? | Lựa chọn | "Hà: lọc theo người phụ trách, xong hay chưa xong, theo hạn từ ngày đến ngày; bật nhiều nút cùng lúc thì thỏa hết. Chị Linh: việc chưa đặt hạn không tính là có hạn trong tuần." | Lời Hà |
| 4 | Đặt tên tham số query thế nào và xử lý khi tham số rỗng hoặc tham số lạ không hỗ trợ ra sao? (Đề xuất: `q`, `assignee_id`, `due_from`, `due_to`; tham số rỗng bỏ qua; tham số lạ trả 400 `INVALID_QUERY`) | Cách làm | "Hà: xóa hết chữ vẫn gửi tham số rỗng thì hiện cả danh sách; gửi tham số server không hiểu thì báo lỗi 400 INVALID_QUERY. Tên tham số đồng ý `q`, `assignee_id`, `due_from`, `due_to`." | Lời Hà |
| 5 | Trình bày lại thiết kế: `GET /tasks` hỗ trợ `q`, `assignee_id`, `done`, `due_from`, `due_to` (AND), trả mảng rỗng `[]` khi không có kết quả, giữ nguyên thứ tự và cấu trúc JSON, lỗi 400 `INVALID_QUERY` khi sai định dạng hoặc tham số lạ. Điều gì sai hoặc còn thiếu? | Trình bày lại | "Đúng rồi. Bổ sung trường hợp `due_from > due_to` cũng trả 400 `INVALID_QUERY`." | Mình quyết (tránh khoảng ngày vô lý) |
| 6 | Đã ghi spec vào `docs/specs/task-search-filter.md` và dừng lại chờ duyệt. | Khác | (Chưa trả lời để commit Brainstorm trước khi duyệt spec) | Đồng ý đề xuất |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tìm kiếm (`q`) chỉ tìm theo phần tên việc (`title`), không tìm theo tên người phụ trách (lời chị Linh, lời Hà).
- Tìm kiếm không phân biệt chữ hoa/chữ thường, hỗ trợ gõ không dấu tiếng Việt và bỏ qua khoảng trắng thừa ở đầu, cuối hoặc giữa các từ (lời Hà).
- Hỗ trợ lọc theo `assignee_id`, `done`, `due_from`, `due_to`; khi kết hợp nhiều bộ lọc thì áp dụng điều kiện AND; việc có `due_date: null` bị loại khi lọc theo hạn ngày (lời Hà, lời chị Linh).
- Dùng tên tham số `q`, `assignee_id`, `due_from`, `due_to` theo chuẩn snake_case trong `AGENTS.md` và cập nhật vào `docs/api.md` (đề xuất của agent mình đồng ý).
- Giá trị rỗng ở tham số tìm/lọc được coi như không áp dụng bộ lọc đó; tham số lạ không nằm trong danh sách hỗ trợ trả về HTTP 400 `INVALID_QUERY` (lời Hà).
- Khi không tìm thấy việc nào thì trả HTTP 200 kèm mảng rỗng `[]`, giữ nguyên cấu trúc việc và thứ tự danh sách hiện có, không sắp xếp hay chia trang (lời Hà, lời chị Linh).
- Khi `due_from > due_to` hoặc `assignee_id` không phải số nguyên dương hoặc ngày không hợp lệ thì trả HTTP 400 `INVALID_QUERY` (mình quyết).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt (19 tiêu chí, 7/7 loại trường hợp biên, 5 dòng ngoài phạm vi).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự kiểm tra đối chiếu `requester-notes.md` và `data/tasks.json`, kiểm tra đủ 7 loại trường hợp biên, khoảng trắng thừa và `due_date: null`, không cần sửa thêm.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (4 task, độ phủ 18/18 tiêu chí có truy vấn).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): 4 task chia nhỏ theo đúng thứ tự phụ thuộc (utils -> tìm `q` -> lọc `assignee_id`/`due_from`/`due_to` -> `docs/api.md` & test), mỗi task đều có `Run:` và `Expected:` cụ thể, có bước dừng đọc diff trước khi commit theo `AGENTS.md`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 5 | 0 | Không |
| Plan | 1 | 0 | Không |
