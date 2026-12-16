# Sắp xếp danh sách việc — plan

> Plan lập từ spec đã duyệt. Làm xong một task thì dừng để Nam đọc diff; chưa commit thay người làm.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc.

**Architecture:** `src/utils/sort.js` chứa hai hàm so sánh và hàm `sortTasks`; `handleListTasks` đọc `sort`, trả 400 `INVALID_QUERY` khi giá trị sai, và xếp danh sách sau khi lọc `done`.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Ràng buộc chung

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit thay người làm.
- Trước khi viết hàm mới, xem `src/utils/` đã có hàm làm việc đó chưa.

### Task 1: Hai hàm so sánh trong `src/utils/sort.js`

**Files:** Create `src/utils/sort.js`

**Interfaces:**
- Consumes: không dùng task nào (`src/utils/input.js` đã có `cleanTitle`; hàm bỏ dấu viết mới trong tệp này).
- Produces: `compareByDue(a, b)` (việc không có `due_date` xuống cuối, hai việc cùng hạn thì theo `id`), `compareByTitle(a, b)` (so sau khi bỏ dấu và về chữ thường).

Các bước:
1. Viết `stripDiacritics` nội bộ: NFD, bỏ dấu, `đ`/`Đ` thành `d`, chữ thường.
2. Viết `compareByDue`: việc `due_date === null` luôn xuống cuối; còn lại so chuỗi `YYYY-MM-DD`; bằng nhau thì `a.id - b.id`.
3. Viết `compareByTitle`: so `stripDiacritics(title)`, bằng nhau thì `a.id - b.id`.

Run: `node -e "const {compareByDue, compareByTitle} = require('./src/utils/sort'); const t = require('./data/tasks.json'); const ids = x => x.map(v => v.id).join(','); console.log(ids([...t].sort(compareByDue))); console.log(ids([...t].sort(compareByTitle)));"`

Expected: hai dòng `1,2,5,3,6,4` và `2,4,1,3,5,6`

### Task 2: Đọc `sort` trong `handleListTasks` và trả lỗi khi giá trị sai

**Files:** Modify `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`compareByDue`, `compareByTitle`).
- Produces: `handleListTasks` nhận `sort`; giá trị ngoài bốn giá trị đã chốt trả 400 `INVALID_QUERY`; `sort` rỗng thì bỏ qua.

Các bước:
1. Đọc `query.get('sort')`, cắt khoảng trắng hai đầu.
2. Rỗng thì không xếp; ngoài `due_date`, `-due_date`, `title`, `-title` thì `sendError(res, 400, 'INVALID_QUERY', ...)`.
3. Dấu trừ ở đầu thì đảo chiều so sánh.

Run: `node scripts/try-request.js GET "/tasks?sort=due"`

Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"`

Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort=assignee_id"`

Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort="`

Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6

### Task 3: Xếp danh sách sau khi lọc `done`

**Files:** Modify `src/routes/tasks.js`, Modify `docs/api.md`

**Interfaces:**
- Consumes: Task 1 (`compareByDue`, `compareByTitle`), Task 2 (cách đọc `sort` và trả lỗi).
- Produces: `GET /tasks?sort=...` trả danh sách đã lọc theo `done` rồi mới xếp; dòng `GET /tasks` trong `docs/api.md` có thêm `sort`.

Các bước:
1. Lọc `done` trước (phần đang có), rồi xếp trên mảng đã lọc.
2. Thêm `sort` vào dòng `GET /tasks` của `docs/api.md`.

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`

Expected: HTTP 200, việc #1, #2, #5, #3, #6, #4

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`

Expected: HTTP 200, việc #6, #3, #5, #2, #1, #4

Run: `node scripts/try-request.js GET "/tasks?sort=title"`

Expected: HTTP 200, việc #2, #4, #1, #3, #5, #6

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`

Expected: HTTP 200, việc #6, #5, #3, #1, #4, #2

Run: `node scripts/try-request.js GET "/tasks?sort= due_date "`

Expected: HTTP 200, việc #1, #2, #5, #3, #6, #4

Run: `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"`

Expected: HTTP 200, việc #2, #5, #3, #6, #4

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date&done=true"`

Expected: HTTP 200, việc #1

### Task 4: Kiểm phần cũ không đổi

**Files:** không sửa tệp nào, chỉ chạy lệnh kiểm.

**Interfaces:**
- Consumes: Task 3 (hành vi cuối của `GET /tasks`).
- Produces: không thêm hàm nào; chốt lại là thêm `sort` không làm hỏng `done` hay dữ liệu.

Run: `npm run check`

Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

Run: `node scripts/try-request.js GET "/tasks"`

Expected: HTTP 200, việc #1, #2, #3, #4, #5, #6

Run: `git status --short data/`

Expected: không in dòng nào
