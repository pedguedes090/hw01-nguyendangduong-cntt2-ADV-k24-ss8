# Chặng 5: phản biện spec và plan "sắp xếp danh sách việc"

Thư mục này là repo `todo-sort` dựng bằng `node setup-repo.js` của đề, chép nguyên nội dung (không kèm `.git`) vào đây. Lịch sử commit của repo đó:

| Mã | Thông điệp | Tệp đổi |
|---|---|---|
| `3e94023` | Chuẩn bị: todo-api có AGENTS.md | repo gốc của đề |
| `a2defd3` | Spec: sắp xếp danh sách việc | `docs/specs/sort-tasks.md` |
| `f476d44` | Plan: sắp xếp danh sách việc | `docs/plans/sort-tasks.md` |
| `18e4ad7` | Sửa spec và plan sau khi phản biện | `docs/specs/sort-tasks.md`, `docs/plans/sort-tasks.md`, `LOG.md` |

Phạm vi commit cuối (`git show --stat 18e4ad7`):

```
 LOG.md                   |  28 ++++++++++++
 docs/plans/sort-tasks.md | 127 +++++++++++++++++++++++++++++++++--------------
 docs/specs/sort-tasks.md |  42 ++++++++++++----
 3 files changed, 152 insertions(+), 45 deletions(-)
```

Không đổi `src/`, `test/`, `data/`, `AGENTS.md`, ba commit đầu giữ nguyên. Spec: 5 → 13 tiêu chí. Plan: 3 → 5 task, 5 → 14 dòng `Run:`.

Tự kiểm trong thư mục này: `node ../../check.mjs critique ai-critique/todo-sort` khi đứng ở thư mục bài (lệnh của đề dùng `node ../../check.mjs critique .` khi đứng trong `todo-sort`).
