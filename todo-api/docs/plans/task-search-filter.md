# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa tìm kiếm và kiểm tra tham số truy vấn

**Files:**
- Modify: `src/utils/input.js`
- Create: `test/task-search-helpers.test.js`

**Interfaces:**
- Consumes: các hàm sẵn có `parseId`, `parseFlag`, `cleanTitle` trong `src/utils/input.js` và `isValidDate` trong `src/utils/date.js`.
- Produces: `normalizeSearchText(text)` (bỏ dấu tiếng Việt, chuyển chữ thường, gộp khoảng trắng thừa) và `parseTaskQuery(query)` (kiểm tra danh sách tham số hợp lệ `q`, `assignee_id`, `done`, `due_from`, `due_to`; bỏ qua giá trị rỗng; trả về đối tượng bộ lọc hoặc `{ error: { code: 'INVALID_QUERY', message } }`).

- [ ] **Step 1:** Thêm `normalizeSearchText(text)` vào `src/utils/input.js` dùng `normalize('NFD')`, bỏ dấu thanh, thay `đ/Đ` thành `d`, chuyển chữ thường và gộp khoảng trắng.
- [ ] **Step 2:** Thêm `parseTaskQuery(query)` vào `src/utils/input.js` để kiểm tra tham số lạ, kiểm tra `assignee_id` bằng `parseId`, `done` bằng `parseFlag`, `due_from`/`due_to` bằng `isValidDate` và kiểm tra `dueFrom <= dueTo`.
- [ ] **Step 3:** Tạo `test/task-search-helpers.test.js` kiểm thử các hàm vừa thêm, dừng đọc diff trước khi commit.
- [ ] **Step 4:** Kiểm tra

Run: `node --test test/task-search-helpers.test.js`
Expected: toàn bộ test trong `test/task-search-helpers.test.js` qua hết (`fail 0`).

### Task 2: Tích hợp tìm kiếm theo từ khóa `q` vào `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText` và `parseTaskQuery` từ Task 1.
- Produces: `handleListTasks` lọc theo `q` trên `task.title` (và giữ `done` hiện có), trả HTTP 400 `INVALID_QUERY` khi `parseTaskQuery` báo lỗi.

- [ ] **Step 1:** Cập nhật `handleListTasks` trong `src/routes/tasks.js` gọi `parseTaskQuery(query)`; nếu có lỗi thì gọi `sendError(res, 400, 'INVALID_QUERY', ...)`.
- [ ] **Step 2:** Nếu có `q` khác rỗng, lọc danh sách theo `normalizeSearchText(task.title).includes(q)`.
- [ ] **Step 3:** Kiểm tra

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập" && node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP" && node scripts/try-request.js GET "/tasks?q=dang nhap" && node scripts/try-request.js GET "/tasks?q=du lieu demo" && node scripts/try-request.js GET "/tasks?q=  dang   nhap  " && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?q=khongtontai"`
Expected: `q=đăng nhập`, `q=ĐĂNG NHẬP`, `q=dang nhap`, `q=  dang   nhap  ` trả HTTP 200 với việc `#1, #5`; `q=du lieu demo` trả HTTP 200 với việc `#2`; `q=` trả HTTP 200 đủ 6 việc `#1..#6`; `q=khongtontai` trả HTTP 200 `[]`.

### Task 3: Tích hợp lọc `assignee_id`, `due_from`, `due_to` và kết hợp bộ lọc

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseTaskQuery` từ Task 1 và logic lọc `q` trong `handleListTasks` từ Task 2.
- Produces: `handleListTasks` hỗ trợ đồng thời `q`, `assignee_id`, `done`, `due_from`, `due_to` theo điều kiện AND, loại bỏ việc có `due_date: null` khi lọc theo hạn.

- [ ] **Step 1:** Trong `handleListTasks`, bổ sung lọc `assignee_id` (`task.assignee_id === filters.assigneeId`).
- [ ] **Step 2:** Bổ sung lọc `due_from` và `due_to`: loại việc có `task.due_date === null`, giữ việc thỏa `due_date >= dueFrom` (nếu có `due_from`) và `due_date <= dueTo` (nếu có `due_to`).
- [ ] **Step 3:** Kiểm tra

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2" && node scripts/try-request.js GET "/tasks?assignee_id=99" && node scripts/try-request.js GET "/tasks?due_from=2026-12-08&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?due_from=2026-12-13" && node scripts/try-request.js GET "/tasks?due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?done=false&assignee_id=3" && node scripts/try-request.js GET "/tasks?q=dang nhap&done=false&due_from=2026-12-10&due_to=2026-12-15" && node scripts/try-request.js GET "/tasks?assignee_id=&due_from=" && node scripts/try-request.js GET "/tasks?assignee_id=abc" && node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?status=done"`
Expected: `assignee_id=2` trả HTTP 200 `#2, #3`; `assignee_id=99` trả HTTP 200 `[]`; `due_from=2026-12-08&due_to=2026-12-14` trả HTTP 200 `#1, #2, #3, #5`; `due_from=2026-12-13` trả HTTP 200 `#3, #5, #6`; `due_to=2026-12-10` trả HTTP 200 `#1, #2`; `done=false&assignee_id=3` trả HTTP 200 `#5`; kết hợp 4 bộ lọc trả HTTP 200 `#5`; `assignee_id=&due_from=` trả HTTP 200 đủ 6 việc; `assignee_id=abc`, `due_from=2026-12-20&due_to=2026-12-10`, `status=done` trả HTTP 400 `INVALID_QUERY`.

### Task 4: Cập nhật `docs/api.md` và viết test tích hợp cho `GET /tasks`

**Files:**
- Modify: `docs/api.md`
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `handleListTasks` hoàn chỉnh từ Task 3.
- Produces: dòng `GET /tasks` trong `docs/api.md` liệt kê đủ tham số `q`, `assignee_id`, `done`, `due_from`, `due_to` và bộ test tích hợp trong `test/task-search-filter.test.js`.

- [ ] **Step 1:** Cập nhật mô tả `GET /tasks` trong `docs/api.md` ghi rõ các tham số tìm kiếm và lọc.
- [ ] **Step 2:** Tạo `test/task-search-filter.test.js` dùng `startApp` kiểm thử đủ các tiêu chí trong spec (bao gồm `done=maybe` trả 400 `INVALID_QUERY`).
- [ ] **Step 3:** Dừng để người giao việc đọc diff trước khi commit.
- [ ] **Step 4:** Kiểm tra

Run: `npm run check`
Expected: mã thoát 0, `Kiểm tên: 0 lỗi`, toàn bộ test (6 test cũ và các test mới) qua hết.
