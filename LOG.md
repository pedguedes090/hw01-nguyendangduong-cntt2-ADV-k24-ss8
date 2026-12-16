# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nguyễn Dăng Dương
- Lớp: CNTT2
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): Antigravity, mô hình Gemini 4 Hydrogen Medium
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc AGENTS.md, src/routes/tasks.js, data/tasks.json; hỏi: "Hà và chị Linh cần tìm và lọc danh sách việc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình Việc của nhóm, trên đó có một ô tìm việc và mấy nút lọc." | Lời Hà |
| 2 | Hỏi muốn lọc theo những gì, kèm ba phương án (trạng thái, người phụ trách, hạn) và khuyên làm trạng thái trước | Lựa chọn | "Chị Linh: Cần tìm theo tên việc, lọc theo trạng thái và theo người phụ trách. Ba thứ đó là đủ." | Lời chị Linh |
| 3 | Hỏi người dùng gõ ô tìm như thế nào: có dấu hay không dấu, có thừa dấu cách không? | Câu mở | "Hà: Mình hay gõ tên việc không dấu, kiểu dang nhap, mà vẫn phải ra việc. Mình hay gõ thừa dấu cách ở hai đầu." | Lời Hà |
| 4 | Hỏi tham số sai thì trả 400 hay bỏ qua, vì repo đang lờ mọi tham số lạ | Lựa chọn | "Chị Linh: Gõ tham số sai thì phải báo lỗi, đừng lờ đi rồi trả hết danh sách: Hà đã bị lừa một lần." | Lời chị Linh |
| 5 | Nêu hai cách làm trong một tin: ba tham số riêng q, done, assignee_id; hoặc một tham số filter dạng chuỗi. Đề xuất cách đầu. | Cách làm | "Cách 1, ba tham số riêng, vì app Hà gắn mỗi nút lọc với một tham số." | Mình quyết |
| 6 | Trình bày lại phần Tiêu chí chấp nhận (6 tiêu chí) rồi hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Thiếu trường hợp biên: tham số rỗng, tham số lạ, kết hợp nhiều bộ lọc, không có kết quả; và thiếu tiêu chí giữ phần cũ chạy đúng." | Lời chị Linh |
| 7 | Trình bày lại phần Ngoài phạm vi (1 dòng) rồi hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Thêm: không đổi hình dạng JSON trả về, không sửa data/tasks.json, không thêm mã lỗi mới, không thêm gói npm." | Đồng ý đề xuất |
| 8 | Báo đã ghi spec vào docs/specs/task-search-filter.md và mời duyệt | Khác | "Mình duyệt spec. Dừng ở đây, chưa lập plan." | Mình quyết |

Lượt 6 là chỗ tôi phải sửa: agent định để 6 tiêu chí với kết quả ghi "ra danh sách việc đúng"; nếu trả lời "Đúng rồi" cho nhanh thì spec thiếu đúng bốn loại biên mà chị Linh vừa dặn ở lượt 4.

## 2. Quyết định đã chốt

- Ba tham số riêng cho `GET /tasks`: `q` tìm trong tên việc, `done` lọc trạng thái, `assignee_id` lọc người phụ trách (mình quyết ở lượt 5, vì app của Hà gắn mỗi nút lọc với một tham số).
- `q` so khớp sau khi bỏ dấu, gộp và cắt khoảng trắng, không phân biệt hoa thường (lời Hà ở lượt 3, lời chị Linh ở lượt 2).
- `q` rỗng thì bỏ qua, không lọc, không báo lỗi (mình quyết, cùng lý do với cách xử lý `done` đang có).
- `done` sai giá trị trả 400 `INVALID_QUERY`, giữ nguyên như mã hiện tại (lời chị Linh ở lượt 4).
- Tham số lạ như `sort` trả 400 `INVALID_QUERY` thay cho việc lờ đi (lời chị Linh ở lượt 4).
- `assignee_id` không phải số nguyên dương trả 400 `INVALID_QUERY`; số không có trong `data/members.json` thì trả mảng rỗng (mình quyết, theo `parseId` có sẵn trong `src/utils/input.js`).
- Không có việc nào khớp thì trả 200 với mảng rỗng (lời chị Linh ở lượt 6).
- Không sửa `data/`, không đổi hình dạng JSON, không thêm mã lỗi hay gói npm (lời chị Linh ở lượt 4, lượt 7).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec docs/specs/task-search-filter.md` lần đầu (bản agent viết, tôi chép ra `_nhap/spec-nhap.md` để kiểm): 1/7 mục đạt, thiếu bốn loại biên, thiếu tiêu chí giữ phần cũ, ngoài phạm vi 1 dòng, kết quả ghi "ra danh sách việc đúng" nên không kiểm được.
- Điều đã sửa khi duyệt (tự sửa tay, AI-0, không tốn lượt): thêm `assignee_id`; ghi rõ số hiệu việc trả về cho từng tiêu chí; thêm biên khoảng trắng thừa, tham số rỗng, tham số lạ, kết hợp ba bộ lọc, không có kết quả; thêm tiêu chí 19 chạy `npm run check`; ngoài phạm vi lên 5 dòng.
- `node check.mjs spec docs/specs/task-search-filter.md` sau khi sửa: 7/7 mục đạt (19 tiêu chí, đủ 7 loại biên, ngoài phạm vi 5 dòng).

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan docs/plans/task-search-filter.md docs/specs/task-search-filter.md`: 7/7 mục đạt, độ phủ 17/17 tiêu chí (bản nháp của agent chỉ 3/7, phủ 2/17).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Task 1 của agent gộp "đọc tham số" với "so khớp chuỗi" nên một lần kiểm phải chứng minh hai việc, đã tách thành Task 1 (hàm trong `src/utils/input.js`) và Task 2 (đọc tham số, trả `INVALID_QUERY`); Task 2 cũ ghi "chạy thử thấy ổn" nên không so được, đã thay bằng id cụ thể; thiếu hẳn task giữ phần cũ, đã thêm Task 4 chạy `npm run check` và ba lệnh `done` để chắc không phá gì.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 8 | 0 | Không |
| Plan | 2 | 1 (agent xin `git commit`, chọn "No" và tự commit) | Không |

## Ghi chú
- Chặng 5 (phản biện spec và plan "sắp xếp danh sách việc") nằm ở `ai-critique/todo-sort/`; lịch sử commit của repo đó ghi trong `ai-critique/todo-sort/LICH_SU_COMMIT.md`.
