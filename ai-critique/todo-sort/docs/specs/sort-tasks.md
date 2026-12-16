# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã sửa sau khi bạn soát (bản gốc của agent còn ở commit `a2defd3`)
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Quy tắc xếp (chốt, gồm cả chỗ chờ chị Linh duyệt)
- `sort` nhận bốn giá trị `due_date`, `-due_date`, `title`, `-title`; dấu trừ là xếp ngược (lời Hà trong `agent-session.txt`).
- Việc không có hạn xếp cuối danh sách, cả khi xếp xuôi lẫn khi xếp ngược (**chờ chị Linh duyệt**: đề xuất này do mình đặt, vì "gần hạn lên đầu" không nói gì về việc không có hạn).
- Xếp theo tên thì so sau khi bỏ dấu và đưa về chữ thường, nhờ vậy "Đặt phòng họp tầng 3" nằm cùng nhóm chữ D.
- `sort` không gửi, hoặc gửi chuỗi rỗng, thì giữ nguyên thứ tự như hiện nay.
- `sort` sai giá trị thì trả 400 `INVALID_QUERY`, giống `done=maybe` đang trả (lời Hà).
- Hai việc cùng hạn thì việc có số nhỏ đứng trước (**chờ chị Linh duyệt**: mình chọn theo số việc cho khỏi phụ thuộc thứ tự trong tệp dữ liệu).

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6; #1 đã xong; #4 không có hạn). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo đúng thứ tự.
1. `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, việc #1, #2, #5, #3, #6, #4 (hạn sớm trước, việc không hạn xuống cuối).
2. `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, việc #6, #3, #5, #2, #1, #4 (hạn muộn trước, việc không hạn vẫn cuối).
3. `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, việc #2, #4, #1, #3, #5, #6 (so tên sau khi bỏ dấu: chuan, dat, duyet, gui, sua, viet).
4. `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, việc #6, #5, #3, #1, #4, #2.
5. `node scripts/try-request.js GET "/tasks"` → HTTP 200, việc #1, #2, #3, #4, #5, #6 (không gửi `sort` thì như hiện nay).
6. `node scripts/try-request.js GET "/tasks?sort="` → HTTP 200, việc #1, #2, #3, #4, #5, #6 (tham số rỗng thì bỏ qua, không báo lỗi).
7. `node scripts/try-request.js GET "/tasks?sort=due"` → HTTP 400, mã lỗi `INVALID_QUERY` (sai tên giá trị).
8. `node scripts/try-request.js GET "/tasks?sort=assignee_id"` → HTTP 400, mã lỗi `INVALID_QUERY` (không hỗ trợ xếp theo người phụ trách).
9. `node scripts/try-request.js GET "/tasks?sort=due_date&done=false"` → HTTP 200, việc #2, #5, #3, #6, #4 (kết hợp xếp với lọc trạng thái).
10. `node scripts/try-request.js GET "/tasks?sort=-due_date&done=true"` → HTTP 200, việc #1.
11. `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"` → HTTP 400, mã lỗi `INVALID_QUERY` (gõ chữ hoa: app chỉ gửi chữ thường, giá trị khác bốn giá trị đã chốt đều là sai).
12. `node scripts/try-request.js GET "/tasks?sort= due_date "` → HTTP 200, việc #1, #2, #5, #3, #6, #4 (cắt khoảng trắng thừa hai đầu rồi xếp như tiêu chí 1).
13. `npm run check` → `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`; `git status --short data/` không in gì (phần cũ không đổi, dữ liệu không bị sửa).

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, xếp theo người phụ trách, xếp theo trạng thái.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận bốn giá trị: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.

## Bản sửa của người soát (16/12/2026)
| Chỗ | Bản của agent | Đã sửa thành | Vì sao |
|---|---|---|---|
| Tiêu chí 1 | thiếu việc #4 | thêm #4 ở cuối | #4 không có hạn nhưng vẫn phải có mặt trong kết quả |
| Tiêu chí 2 | #6, #3, #5, #2, #1 | thêm #4 ở cuối | như trên |
| Tiêu chí 3 | #2, #1, #3, #5, #6, #4 | #2, #4, #1, #3, #5, #6 | bản cũ đẩy "Đặt phòng" xuống cuối vì so nguyên dấu |
| Số tiêu chí | 5 | 13 | thiếu xếp ngược theo tên, sort rỗng, sort sai, sort chữ hoa, sort thừa khoảng trắng, sort không hỗ trợ, kết hợp với `done` |
