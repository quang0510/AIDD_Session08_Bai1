# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Sinh viên thực hành
- Lớp: AIDD-S08
- Agent báo (chép một câu từ `agent-session.txt`): Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay.
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 11/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" và xếp theo tên | `sed -n 7p docs/specs/sort-tasks.md` |
| `docs/specs/sort-tasks.md` dòng 14-15 (không gửi `sort` và `npm run check`) | Đối chiếu | Giữ | Giữ đúng hành vi mặc định khi không gửi `sort` và kiểm tra hồi quy qua `npm run check` | `sed -n '14,15p' docs/specs/sort-tasks.md` |
| `docs/specs/sort-tasks.md` dòng 11-12 (`sort=due_date` và `-due_date`) | Dữ liệu | Sửa | Bỏ sót việc `#4` có `due_date: null`; phải nêu rõ `#4` đứng cuối (`#1,#2,#5,#3,#6,#4` và `#6,#3,#5,#2,#1,#4`, chờ chị Linh duyệt) | `node scripts/try-request.js GET /tasks` cho thấy `#4` có `"due_date": null` |
| `docs/specs/sort-tasks.md` dòng 13 (`sort=title`) | Dữ liệu | Sửa | Thứ tự `#2,#1,#3,#5,#6,#4` đẩy chữ `Đ` (`#4` "Đặt phòng...") ra sau `V` (`#6`); theo tiếng Việt `Đ` sau `D` phải là `#2,#1,#4,#3,#5,#6` (chờ chị Linh duyệt) | `cat data/tasks.json` thấy `#4` là `"Đặt phòng họp tầng 3"` |
| `docs/specs/sort-tasks.md` (thiếu `done=false&sort=due_date`, `sort=` rỗng và `sort=abc` -> 400) | Mã | Sửa | Hà dặn hay gọi kèm `done=false` và gửi `sort` sai phải báo lỗi như `done=maybe` (`400 INVALID_QUERY`); đã bổ sung vào tiêu chí 4, 6, 7 | `git grep -n "INVALID_QUERY" src` in `src/routes/tasks.js:11` |
| `docs/plans/sort-tasks.md` Task 1 dòng 31-35 (`compareByDue`) | Dữ liệu | Sửa | Dùng `localeCompare` không kiểm tra `null` sẽ lỗi với `#4`, và lệnh `Run:` lọc `.filter(x => x.due_date)` che mất lỗi; đã sửa lệnh `Run:` chạy trên cả 6 việc | `sed -n '31,36p' docs/plans/sort-tasks.md` |
| `docs/plans/sort-tasks.md` Task 2 dòng 54-59 (`handleListTasks`) | Đối chiếu | Sửa | `Expected:` ghi mơ hồ ("chạy ổn là xong"), thiếu kiểm tra `sort` sai -> 400 `INVALID_QUERY` và thiếu `localeCompare('vi')`; đã sửa `Run:` và `Expected:` cụ thể | `sed -n '54,60p' docs/plans/sort-tasks.md` |
| `docs/plans/sort-tasks.md` Task 3 dòng 63-68 (`Kiểm tra lại toàn bộ`) | Đối chiếu | Loại bỏ | Không có lệnh `Run:` trong backtick, câu kiểm mơ hồ ("đảm bảo mọi thứ hoạt động đúng"); thay bằng Task 3 viết test `done=false&sort=due_date`, `sort=abc` và chạy `npm run check` | `sed -n '63,68p' docs/plans/sort-tasks.md` |
