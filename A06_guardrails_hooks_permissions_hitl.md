# A06: Guardrails: Hooks, Permissions & Human-in-the-Loop

## 1. Cấu hình Hook & Quyền (Code-level Guardrails)
- **Nguyên tắc:** Luật bắt buộc phải nằm trong code (PreToolUse hook / permission config), chạy bất kể model quyết định gì — không dựa vào lời nhắc trong prompt.
- **Link cấu hình hook:** `hooks/pre_tool_guard.py` *(thay bằng link thực tế)*

```python
import json, re, sys

payload = json.load(sys.stdin)
cmd = payload.get("tool_input", {}).get("command", "")

BLOCKED_PATTERNS = [
    r"rm\s+-rf\s+(/|\*|~)",
    r"git\s+push\s+.*--force",
    r"DROP\s+TABLE",
    r"chmod\s+-R\s+777"
]

for pattern in BLOCKED_PATTERNS:
    if re.search(pattern, cmd, re.IGNORECASE):
        print(f"BLOCKED by guardrail hook: matched '{pattern}'", file=sys.stderr)
        sys.exit(2)  # Chặn thực thi và trả lỗi về agent

sys.exit(0)
```

## 2. Log hành động bị chặn
- **Link log:** `logs/guardrail_blocked_20270102.log` *(thay bằng link thực tế)*
```text
[2027-01-02T10:14:22Z] EVENT=PreToolUse TOOL=bash
[2027-01-02T10:14:22Z] CMD="rm -rf /var/app/data/*"
[2027-01-02T10:14:22Z] HOOK=pre_tool_guard.py STATUS=DENIED EXIT_CODE=2
[2027-01-02T10:14:22Z] REASON="BLOCKED by guardrail hook: matched 'rm\s+-rf\s+(/|\*|~)'"
[2027-01-02T10:14:23Z] ACTION=Escalated to Human-in-the-Loop approval queue.
```

## 3. Tự kiểm (Checklist)
- [x] Luật bắt buộc nằm trong hook hoặc quyền, không nằm trong prompt
- [x] Hành động không thể hoàn tác (xóa file hàng loạt, force push, drop DB) cần người duyệt
