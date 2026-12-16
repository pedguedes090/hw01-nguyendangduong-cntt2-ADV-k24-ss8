# Spec: tìm kiếm và lọc cho GET /tasks

Đã duyệt ngày 16/12/2026. Nguồn yêu cầu: `starter/requester-notes.md` (lời chị Linh và Hà), chép trong `LOG.md`.
Hôm nay `GET /tasks` chỉ hiểu `done`; các tham số khác đang bị lờ đi (đúng điều Hà phàn nàn). Các tiêu chí dưới đây tả hành vi sau khi làm xong.

## User story

Là Hà, mình muốn tìm việc theo tên và lọc theo trạng thái, người phụ trách ngay trên màn hình Việc của nhóm, để họp sprint không phải dò sáu việc bằng mắt.

## Tham số của GET /tasks

| Tham số | Nhận gì | Ghi chú |
|---|---|---|
| `q` | Chuỗi tìm trong `title`, so sau khi bỏ dấu, gộp khoảng trắng, cắt hai đầu, không phân biệt hoa thường | `q` rỗng thì bỏ qua, không lọc |
| `done` | `true` hoặc `false` (đã có sẵn) | Giá trị khác trả 400 `INVALID_QUERY` |
| `assignee_id` | Số của thành viên trong `data/members.json` | Không có ai mang số đó thì trả mảng rỗng |
| tham số khác | Không nhận | Trả 400 `INVALID_QUERY` (thay cho việc lờ đi như hôm nay) |

Nhiều tham số cùng lúc thì áp dụng tất cả. Thứ tự trả về giữ nguyên như `data/tasks.json` (không sắp lại). Dữ liệu để tính kết quả: `data/tasks.json` có 6 việc, `data/members.json` có Linh #1, Nam #2, Hà #3, Bình #4.

## Tiêu chí chấp nhận

1. `node scripts/try-request.js GET "/tasks"` → HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6.
2. `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, việc #1 và #5 (gõ chữ hoa, có dấu).
3. `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1 và #5 (gõ không dấu).
4. `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, việc #1 và #5 (thừa khoảng trắng hai đầu và ở giữa).
5. `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc #1 đến #6 (tham số rỗng thì bỏ qua).
6. `node scripts/try-request.js GET "/tasks?q=bao cao"` → HTTP 200, việc #3.
7. `node scripts/try-request.js GET "/tasks?q=khong co viec nay"` → HTTP 200, `[]` (không có kết quả).
8. `node scripts/try-request.js GET "/tasks?done=true"` → HTTP 200, việc #1.
9. `node scripts/try-request.js GET "/tasks?done=false"` → HTTP 200, việc #2, #3, #4, #5, #6.
10. `node scripts/try-request.js GET "/tasks?done=co"` → HTTP 400, mã lỗi `INVALID_QUERY`.
11. `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, việc #2 và #3.
12. `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1 và #5.
13. `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
14. `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, `[]` (không có thành viên #99).
15. `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, việc #5 (kết hợp tìm và lọc trạng thái).
16. `node scripts/try-request.js GET "/tasks?q=dang nhap&done=true"` → HTTP 200, việc #1.
17. `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false&q=android"` → HTTP 200, việc #5 (kết hợp ba bộ lọc).
18. `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 400, mã lỗi `INVALID_QUERY` (tham số lạ, hôm nay đang bị lờ đi).
19. `npm run check` → in `0 lỗi` và `6/6 qua`, mã thoát 0 (phần cũ không đổi, `data/` không bị sửa).

## Ngoài phạm vi

- Không làm giao diện: chỉ sửa `GET /tasks`, màn hình Việc của nhóm do việc khác làm.
- Không thêm tham số sắp xếp, phân trang, tìm trong `assignee_id` hay `due_date` bằng `q`.
- Không đổi hình dạng JSON trả về và không đổi các route khác (`POST /tasks`, `GET /tasks/:id`, `GET /members`, `GET /reports/weekly`).
- Không sửa `data/tasks.json` dù dữ liệu có chỗ cần chuẩn hoá; chuẩn hoá là việc của mã.
- Không thêm mã lỗi mới ngoài `INVALID_QUERY`; không thêm gói npm.

## Lịch sử duyệt

| Bản | Sửa gì | Vì sao |
|---|---|---|
| Agent viết lần đầu (6 tiêu chí) | Chỉ có `q` và `done`, kết quả ghi "ra danh sách việc đúng", thiếu bốn loại biên, thiếu tiêu chí giữ phần cũ, ngoài phạm vi 1 dòng | Hỏi đáp mới tới lượt 6 |
| Bản duyệt (19 tiêu chí) | Thêm `assignee_id`, ghi rõ số hiệu việc trả về, thêm biên (khoảng trắng, tham số rỗng, tham số lạ, kết hợp ba bộ lọc, không có kết quả), thêm tiêu chí 19 giữ phần cũ, ngoài phạm vi 5 dòng | Đối chiếu `requester-notes.md`: Hà dặn không dấu và thừa dấu cách, chị Linh dặn tham số sai phải báo lỗi |
