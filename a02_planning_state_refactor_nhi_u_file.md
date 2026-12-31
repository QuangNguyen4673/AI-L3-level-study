# A02: Lập kế hoạch & Quản lý trạng thái (Planning & State)

**Bài mẫu:** Refactor nhiều file (đổi từ `verify_token` sang `JWTValidator` trên toàn bộ codebase)

---

## 1. File kế hoạch và trạng thái (`refactor_state.json`)

Toàn bộ mục tiêu, danh sách bước con và tiến độ được lưu trữ trực tiếp ra file JSON sau mỗi bước hoàn thành để đảm bảo khả năng **chạy tiếp từ checkpoint (Resume)** khi gặp sự cố hoặc bị dừng giữa chừng.

```json
{
  "task_id": "refactor-jwt-001",
  "goal": "Chuyển đổi xác thực token tĩnh sang JWTValidator trên 3 file chính và chạy lại test",
  "status": "in_progress",
  "last_updated": "2026-12-31T15:32:10",
  "checkpoint_step_id": 2,
  "steps": [
    {
      "id": 1,
      "description": "Tạo class JWTValidator trong src/security/jwt.py",
      "target_files": ["src/security/jwt.py"],
      "status": "completed",
      "output_summary": "Đã tạo file và implement verify_jwt(), decode_payload()."
    },
    {
      "id": 2,
      "description": "Cập nhật src/auth.py để dùng JWTValidator thay cho verify_token",
      "target_files": ["src/auth.py"],
      "status": "completed",
      "output_summary": "Đã thay thế import và logic xác thực trong login_handler()."
    },
    {
      "id": 3,
      "description": "Cập nhật middleware trong src/api/middleware.py",
      "target_files": ["src/api/middleware.py"],
      "status": "pending",
      "output_summary": null
    },
    {
      "id": 4,
      "description": "Chạy toàn bộ unit test (pytest) để xác nhận không có lỗi hồi quy",
      "target_files": ["tests/"],
      "status": "pending",
      "output_summary": null
    }
  ]
}
```

---

## 2. Log chạy tiếp sau khi dừng giữa chừng (Resume from Checkpoint)

Kịch bản: Agent bị ngắt (`KeyboardInterrupt / Timeout`) ngay sau khi hoàn thành **Bước 2**. Ở lần chạy thứ hai, Agent đọc lại file `refactor_state.json`, bỏ qua Bước 1 & 2, và thực thi tiếp từ **Bước 3**.

```text
=== LẦN CHẠY 1 (Bị dừng giữa chừng) ===
[15:32:01] [INFO] Khởi tạo task: refactor-jwt-001
[15:32:01] [INFO] Đã lưu kế hoạch (4 bước) vào refactor_state.json
[15:32:02] [STEP 1/4] Bắt đầu: Tạo class JWTValidator trong src/security/jwt.py
[15:32:05] [STEP 1/4] Hoàn thành -> Đã cập nhật checkpoint vào refactor_state.json
[15:32:06] [STEP 2/4] Bắt đầu: Cập nhật src/auth.py để dùng JWTValidator
[15:32:10] [STEP 2/4] Hoàn thành -> Đã cập nhật checkpoint vào refactor_state.json
[15:32:11] [STEP 3/4] Bắt đầu: Cập nhật middleware trong src/api/middleware.py
[15:32:11] [WARN] Nhận tín hiệu dừng (SIGTERM / Timeout)! Lưu trạng thái hiện tại...
[15:32:11] [INFO] Đã thoát an toàn tại checkpoint_step_id = 2.

=== LẦN CHẠY 2 (Chạy tiếp từ checkpoint) ===
[15:35:00] [INFO] Phát hiện file trạng thái refactor_state.json (status: in_progress)
[15:35:00] [INFO] Khôi phục mục tiêu: "Chuyển đổi xác thực token tĩnh sang JWTValidator..."
[15:35:00] [SKIP] Bước 1 đã hoàn thành (completed).
[15:35:00] [SKIP] Bước 2 đã hoàn thành (completed).
[15:35:00] [RESUME] Tiếp tục từ Bước 3/4...
[15:35:01] [STEP 3/4] Bắt đầu: Cập nhật middleware trong src/api/middleware.py
[15:35:04] [STEP 3/4] Hoàn thành -> Đã cập nhật checkpoint vào refactor_state.json
[15:35:05] [STEP 4/4] Bắt đầu: Chạy toàn bộ unit test (pytest)
[15:35:08] [STEP 4/4] Hoàn thành: 24/24 tests passed!
[15:35:08] [INFO] Cập nhật status = "completed" vào refactor_state.json. Kết thúc tác vụ.
```

---

## 3. Tự kiểm trước khi nộp

- [x] **Kế hoạch và tiến độ được lưu ra file:** Toàn bộ danh sách bước, trạng thái (`pending`, `completed`), file mục tiêu và tóm tắt kết quả đều được ghi ra `refactor_state.json` ngay sau mỗi bước.
- [x] **Dừng giữa chừng vẫn tiếp tục được từ checkpoint:** Log lần chạy 2 chứng minh Agent bỏ qua đúng các bước đã hoàn thành (Bước 1, 2) và tiếp tục thực thi từ Bước 3 cho đến khi hoàn tất toàn bộ.