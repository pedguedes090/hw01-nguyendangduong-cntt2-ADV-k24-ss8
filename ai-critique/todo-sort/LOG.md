# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Nguyễn Dăng Dương
- Lớp: CNTT2
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): 11/18 mục đạt (thiếu 6 mục, trong đó có "có commit bản sửa" và "có LOG.md trong commit cuối" vì chưa commit).
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` → "Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu..." |
| spec tiêu chí 1 (xếp theo hạn) | Dữ liệu | Sửa | Bản agent in 5 việc, bỏ mất #4 là việc không có hạn; kết quả đúng phải đủ 6 việc và #4 xuống cuối | `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, id 1, 2, 3, 4, 5, 6 (tham số sort đang bị lờ nên trả đủ 6 việc) |
| spec tiêu chí 3 (xếp theo tên) | Dữ liệu | Sửa | Bản agent đẩy "Đặt phòng họp tầng 3" xuống cuối; bỏ dấu thì "dat" đứng sau "chuan" và trước "duyet", nên thứ tự đúng là 2, 4, 1, 3, 5, 6 | `node -e "const t=require('./data/tasks.json');console.log(t.map(x=>x.id+':'+x.title).join(' - '))"` → 1:Duyệt giao diện đăng nhập - 2:Chuẩn bị tài liệu họp - 3:Duyệt ngân sách quý - 4:Đặt phòng họp tầng 3 - 5:Chuẩn bị báo cáo tuần - 6:Gửi báo giá cho đối tác |
| spec phần "Quy tắc xếp" (thiếu chỗ sort sai) | Mã | Sửa | Hà dặn "gửi sort sai thì báo lỗi như done=maybe"; mã đã có sẵn INVALID_QUERY cho done, không cần mã lỗi mới | `git grep -n "INVALID_QUERY" src` → `src/routes/tasks.js:11` dòng `sendError(res, 400, 'INVALID_QUERY', 'Tham số done chỉ nhận true hoặc false.')` |
| spec (thiếu tiêu chí sort rỗng, thừa khoảng trắng, gõ chữ hoa) | Đối chiếu | Sửa | Bản agent chỉ có 5 tiêu chí, không nói gì ba trường hợp này; đã thêm thành tiêu chí 6, 11, 12 | `grep -c "^[0-9]*\. " docs/specs/sort-tasks.md` → 13 (bản của agent: 5) |
| spec mục Ngoài phạm vi | Yêu cầu | Giữ | Khớp lời chị Linh và Hà: không chia trang, không xếp theo người phụ trách, không lưu lựa chọn xếp | `sed -n '/## Ngoài phạm vi/,/## Cách xếp/p' docs/specs/sort-tasks.md` → 4 dòng gạch đầu dòng |
| plan Task 2, dòng Expected | Đối chiếu | Sửa | "danh sách đã được xếp theo hạn, chạy ổn là xong" không so được với kết quả nào; đã thay bằng mã HTTP 400 kèm INVALID_QUERY và các id cụ thể | `grep -n "chạy ổn là xong" docs/plans/sort-tasks.md` → bản cũ có dòng Expected đó, bản sửa không còn |
| plan Task 3 ("Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Task không có dòng Run nào và kiểm bằng câu "đảm bảo mọi thứ hoạt động đúng"; đã bỏ, phần kiểm phần cũ gộp vào Task 4 có lệnh thật | `grep -n "toàn bộ" docs/plans/sort-tasks.md` → bản cũ: "### Task 3: Kiểm tra lại toàn bộ"; bản sửa: không còn dòng nào |
| plan Task 1, dòng Expected 1,2,5,3,6 | Dữ liệu | Sửa | Lệnh của agent lọc bỏ việc không hạn nên chỉ ra 5 id; sửa thành so trên cả 6 việc với expected 1,2,5,3,6,4 | `node -e "const t=require('./data/tasks.json').filter(x=>x.due_date);console.log(t.sort((a,b)=>a.due_date.localeCompare(b.due_date)).map(x=>x.id).join(','))"` → `1,2,5,3,6` (thiếu #4) |
| plan (thiếu lệnh kiểm cho sort ngược và sort theo tên) | Đối chiếu | Sửa | Plan cũ chỉ có 2 lệnh try-request.js nên không phủ được tiêu chí sort ngược và sort theo tên; bản sửa có 14 dòng Run, phủ 11/11 tiêu chí | `grep -c "^Run:" docs/plans/sort-tasks.md` → 14 (bản của agent: 5) |
