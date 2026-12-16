# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`) để app xếp danh sách việc, hỗ trợ kết hợp `done` và báo lỗi 400 `INVALID_QUERY` khi `sort` sai.

**Architecture:** Thêm `src/utils/sort.js` chứa các hàm so sánh an toàn với `due_date: null` và tiếng Việt; `handleListTasks` kiểm tra `sort` (rỗng bỏ qua, sai trả 400 `INVALID_QUERY`) và xếp danh sách sau khi lọc `done`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn (xử lý `due_date: null`) và theo tên tiếng Việt

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b, desc = false)` (đưa `due_date === null` xuống cuối bất kể `desc`), `compareByTitle(a, b)` (dùng `localeCompare('vi')`), và `SORT_COMPARATORS` map cho `due_date`, `-due_date`, `title`.

- [ ] **Step 1: Viết `compareByDue(a, b, desc)` và `compareByTitle(a, b)` trong `src/utils/sort.js`**, xử lý `a.due_date === null` / `b.due_date === null` luôn đứng cuối.
- [ ] **Step 2: Kiểm bằng lệnh trên đủ cả 6 việc (gồm việc #4 `due_date: null`)**

Run: `node -e "const { compareByDue, compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log('asc:', [...t].sort((a,b) => compareByDue(a,b,false)).map(x=>x.id).join(',')); console.log('desc:', [...t].sort((a,b) => compareByDue(a,b,true)).map(x=>x.id).join(',')); console.log('title:', [...t].sort(compareByTitle).map(x=>x.id).join(','));"`
Expected: `asc: 1,2,5,3,6,4`, `desc: 6,3,5,2,1,4`, `title: 2,1,4,3,5,6`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Tích hợp `sort` vào `handleListTasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `SORT_COMPARATORS` từ Task 1.
- Produces: `handleListTasks` đọc `query.get('sort')`; nếu rỗng bỏ qua, nếu không thuộc `due_date`, `-due_date`, `title` trả HTTP 400 `INVALID_QUERY`, hợp lệ thì xếp trên bản sao mảng sau khi lọc `done`. Cập nhật dòng `GET /tasks` trong `docs/api.md`.

- [ ] **Step 1: Cập nhật `handleListTasks` trong `src/routes/tasks.js`** kiểm tra `query.has('sort')`, bỏ qua nếu rỗng, trả `sendError(res, 400, 'INVALID_QUERY', ...)` nếu giá trị sai, và xếp danh sách bằng comparator tương ứng.
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md`** ghi rõ `?sort=due_date|-due_date|title`.
- [ ] **Step 3: Kiểm tra các trường hợp xếp và không gửi `sort`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date" && node scripts/try-request.js GET "/tasks?sort=-due_date" && node scripts/try-request.js GET "/tasks?sort=title" && node scripts/try-request.js GET /tasks && node scripts/try-request.js GET "/tasks?sort="`
Expected: `sort=due_date` trả HTTP 200 `#1, #2, #5, #3, #6, #4`; `sort=-due_date` trả HTTP 200 `#6, #3, #5, #2, #1, #4`; `sort=title` trả HTTP 200 `#2, #1, #4, #3, #5, #6`; `GET /tasks` và `sort=` trả HTTP 200 `#1, #2, #3, #4, #5, #6`.

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

### Task 3: Kiểm tra kết hợp `done=false`, đầu vào sai và hồi quy

**Files:**
- Create: `test/task-sort.test.js`

**Interfaces:**
- Consumes: `handleListTasks` hỗ trợ `sort` từ Task 2.
- Produces: bộ test tự động cho sắp xếp, kết hợp `done=false` và lỗi 400 `INVALID_QUERY`.

- [ ] **Step 1: Tạo `test/task-sort.test.js`** kiểm thử `done=false&sort=due_date`, `sort=abc` (400 `INVALID_QUERY`), `due_date: null` xuống cuối.
- [ ] **Step 2: Chạy kiểm tra API kết hợp, đầu vào sai và hồi quy**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date" && node scripts/try-request.js GET "/tasks?sort=abc" && npm run check`
Expected: `done=false&sort=due_date` trả HTTP 200 `#2, #5, #3, #6, #4`; `sort=abc` trả HTTP 400 `INVALID_QUERY`; `npm run check` in `Kiểm tên: 0 lỗi.` và toàn bộ test qua hết (`fail 0`).

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)
