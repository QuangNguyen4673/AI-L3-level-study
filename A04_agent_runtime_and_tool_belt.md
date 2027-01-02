# A04: Agent Runtime & Tool Belt

## 1. Lựa chọn kiến trúc: Tự viết vòng lặp vs. Harness có sẵn
- **Lựa chọn:** Sử dụng **Harness có sẵn (Claude Code / Custom MCP CLI Harness)** thay vì tự viết vòng lặp ReAct từ đầu.
- **Lý do chọn:**
  - Tận dụng sẵn cơ chế quản lý context window, tool calling retry, streaming, và permission prompt chuẩn hóa.
  - Giảm thời gian bảo trì hạ tầng (boilerplate loop, token counting, diff parsing).
  - Tập trung nguồn lực vào thiết kế bộ tool hẹp (MCP), hook bảo mật và evaluator.

## 2. Cấu hình Runtime & Danh sách Tool
- **Link cấu hình runtime:** `configs/runtime.json` *(thay bằng link repo thực tế)*
```json
{
  "runtime": "claude-code-harness",
  "default_mode": "plan_read_only",
  "execution_mode": "accept_edits_with_approval",
  "max_turns": 15,
  "mcp_servers": ["git-readonly", "jira-readonly", "test-runner"]
}
```
- **Danh sách tool (Mặc định chỉ đọc - Read-only by default):**
  1. `read_file`: Đọc nội dung file trong workspace.
  2. `search_code` (ripgrep/glob): Tìm kiếm symbol và cấu trúc thư mục.
  3. `git_diff` / `git_log`: Kiểm tra lịch sử và thay đổi hiện tại.
  4. `run_tests` *(chỉ bật ở chế độ execute)*: Chạy unit test để xác minh.
  5. `write_file` / `edit_file` *(chỉ bật ở chế độ execute sau khi duyệt plan)*: Ghi thay đổi vào file.

## 3. Tự kiểm (Checklist)
- [x] Bộ tool nhỏ nhất đủ giải quyết việc, mặc định chỉ đọc
- [x] Tách chế độ lập kế hoạch (Plan mode) và chế độ thực thi (Execute mode) cho việc rủi ro
