# M01: Agent Multiplexing

## 1. Phân chia phiên song song (Worktree / Branch tách biệt)
Bài toán: Xử lý cùng lúc viết test, cập nhật tài liệu và review API cho tính năng `order-checkout`.

| Phiên Agent | Nhiệm vụ | Branch / Git Worktree | Phạm vi file (Không chồng chéo) |
| --- | --- | --- | --- |
| Agent-1 | Viết unit test | `feat/checkout-tests` (`../wt-tests`) | `tests/checkout/**` |
| Agent-2 | Cập nhật tài liệu | `feat/checkout-docs` (`../wt-docs`) | `docs/api/checkout.md` |
| Agent-3 | Review API & bảo mật | `feat/checkout-review` (`../wt-review`) | `reports/api-review.md` |

## 2. Link branch và kết quả sau khi gộp (Merge)
- **Links:**
  - `feat/checkout-tests`
  - `feat/checkout-docs`
  - `feat/checkout-review`
- **Kết quả gộp vào `main`:** Không xảy ra merge conflict do phạm vi file tách biệt hoàn toàn. Bộ test chung chạy xanh (pass 100%).

## 3. Tự kiểm (Checklist)
- [x] Mỗi phiên có worktree hoặc branch riêng
- [x] Không có hai phiên cùng sửa một file
