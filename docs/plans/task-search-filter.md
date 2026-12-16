# Plan: tìm kiếm và lọc cho GET /tasks

Spec: `docs/specs/task-search-filter.md` (đã duyệt 16/12/2026). Làm lần lượt bốn task; task sau chỉ dùng thứ task trước đã có. Sửa mã xong thì dừng để người làm đọc `git diff` rồi tự commit (theo `AGENTS.md`).

### Task 1: Hàm so khớp chuỗi tìm kiếm

**Files:** Modify `src/utils/input.js`

**Interfaces:**
- Consumes: không dùng task nào (`src/utils/input.js` đã có `cleanTitle`).
- Produces: `matchesQuery(text, query)` trả `true`/`false`; `stripDiacritics(text)` trả chuỗi đã bỏ dấu, chữ thường, gộp khoảng trắng.

Các bước:
1. Thêm `stripDiacritics`: chuẩn hoá NFD, bỏ dấu kết hợp, đổi `đ`/`Đ` thành `d`, gộp khoảng trắng, cắt hai đầu, chữ thường.
2. Thêm `matchesQuery`: chuẩn hoá hai vế rồi kiểm vế trái có chứa vế phải; `query` rỗng sau khi chuẩn hoá thì trả `true`.

Run: `node --input-type=module -e "import {matchesQuery, stripDiacritics} from './src/utils/input.js'; console.log(stripDiacritics('Duyệt giao diện'), '|', matchesQuery('Duyệt giao diện màn hình đăng nhập', 'dang nhap'), '|', matchesQuery('Chuẩn bị dữ liệu demo', 'dang nhap'))"`

Expected: `duyet giao dien | true | false`

### Task 2: Đọc tham số và trả lỗi cho tham số lạ

**Files:** Modify `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`matchesQuery`, `stripDiacritics`).
- Produces: `handleListTasks` nhận `q`, `done`, `assignee_id`; tham số ngoài danh sách hoặc giá trị sai trả 400 `INVALID_QUERY` qua `sendError`.

Các bước:
1. Khai báo danh sách tham số nhận: `q`, `done`, `assignee_id`. Duyệt `query`; khoá nào ngoài danh sách thì `sendError(res, 400, 'INVALID_QUERY', ...)`.
2. Giữ nguyên phần đọc `done` bằng `parseFlag`; `assignee_id` dùng `parseId`, giá trị không phải số nguyên dương thì trả `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`

Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=co"`

Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`

Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Lọc theo q và assignee_id, áp dụng cùng lúc với done

**Files:** Modify `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`matchesQuery`), Task 2 (danh sách tham số và cách trả lỗi).
- Produces: `handleListTasks` trả danh sách đã lọc theo cả ba tham số, giữ nguyên thứ tự `id`.

Các bước:
1. Lọc theo `q` trên `title` bằng `matchesQuery`, bỏ qua khi `q` rỗng.
2. Lọc theo `assignee_id` so với trường `assignee_id` của việc; không có ai mang số đó thì danh sách rỗng.
3. Áp ba điều kiện trên cùng một mảng, không sắp lại thứ tự.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`

Expected: HTTP 200, việc #1 và #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`

Expected: HTTP 200, việc #1 và #5.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`

Expected: HTTP 200, việc #1 và #5.

Run: `node scripts/try-request.js GET "/tasks?q="`

Expected: HTTP 200, đủ 6 việc #1 đến #6.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao"`

Expected: HTTP 200, việc #3.

Run: `node scripts/try-request.js GET "/tasks?q=khong co viec nay"`

Expected: HTTP 200, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`

Expected: HTTP 200, việc #2 và #3.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`

Expected: HTTP 200, việc #1 và #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`

Expected: HTTP 200, `[]`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`

Expected: HTTP 200, việc #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=true"`

Expected: HTTP 200, việc #1.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false&q=android"`

Expected: HTTP 200, việc #5.

### Task 4: Kiểm phần cũ không đổi

**Files:** Modify `docs/api.md` (thêm một dòng cho ba tham số mới, theo quy ước "route mới thêm một dòng")

**Interfaces:**
- Consumes: Task 3 (hành vi cuối của `handleListTasks`).
- Produces: không thêm hàm nào; dòng `GET /tasks` trong `docs/api.md` mô tả `q`, `done`, `assignee_id` và lỗi `INVALID_QUERY`.

Run: `npm run check`

Expected: `0 lỗi`, `6/6 qua`, mã thoát 0.

Run: `node scripts/try-request.js GET "/tasks?done=true"`

Expected: HTTP 200, việc #1.

Run: `node scripts/try-request.js GET "/tasks?done=false"`

Expected: HTTP 200, việc #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks"`

Expected: HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6.
