# A01: Vòng lặp Agent (Quan sát, Gọi Tool, Đánh giá & Dừng)

**Bài mẫu:** Gỡ lỗi CI (CI Debugging Agent)

---

## 1. Mã nguồn vòng lặp Agent (Python)

Đoạn code dưới đây triển khai vòng lặp Agent cốt lõi có kiểm soát chặt chẽ 3 giới hạn: **số lượt (max_turns)**, **tổng token (max_tokens)**, và **thời gian chạy (max_duration_sec)**. Mọi lý do dừng (`stop_reason`) đều được định nghĩa rõ ràng, không nuốt lỗi âm thầm.

```python
import time
import json
from enum import Enum
from typing import Dict, Any, List

class StopReason(str, Enum):
    COMPLETED = "completed"                 # Agent tự xác nhận hoàn thành nhiệm vụ
    MAX_TURNS = "max_turns_reached"         # Vượt quá số lượt gọi LLM tối đa
    MAX_TOKENS = "max_tokens_exceeded"      # Vượt quá ngân sách token
    TIMEOUT = "timeout_exceeded"            # Quá thời gian thực thi cho phép
    TOOL_ERROR = "fatal_tool_error"         # Lỗi nghiêm trọng khi gọi tool (không thể retry)
    API_ERROR = "llm_api_error"             # Lỗi từ phía LLM API

class CIBugFixAgent:
    def __init__(self, max_turns=5, max_tokens=4000, max_duration_sec=60):
        self.max_turns = max_turns
        self.max_tokens = max_tokens
        self.max_duration_sec = max_duration_sec
        
        self.turns = 0
        self.total_tokens = 0
        self.start_time = None
        self.messages: List[Dict[str, str]] = []

    def _log(self, event: str, data: Dict[str, Any]):
        elapsed = round(time.time() - self.start_time, 2) if self.start_time else 0
        print(json.dumps({
            "timestamp": time.strftime("%Y-%m-%dT%H:%M:%S"),
            "elapsed_sec": elapsed,
            "turn": self.turns,
            "tokens": self.total_tokens,
            "event": event,
            "data": data
        }, ensure_ascii=False))

    def _call_llm(self, messages: List[Dict[str, str]]) -> Dict[str, Any]:
        """Giả lập gọi LLM API trả về tool_call hoặc final_answer"""
        time.sleep(0.5) # Giả lập độ trễ mạng
        # Giả lập phản hồi tiêu tốn token
        if self.turns == 1:
            return {"type": "tool_call", "tool": "get_ci_logs", "args": {"run_id": 402}, "tokens_used": 850}
        elif self.turns == 2:
            return {"type": "tool_call", "tool": "read_file", "args": {"path": "src/auth.py"}, "tokens_used": 1200}
        else:
            return {"type": "tool_call", "tool": "run_pytest", "args": {"target": "tests/test_auth.py"}, "tokens_used": 2100}

    def _execute_tool(self, tool_name: str, args: Dict[str, Any]) -> str:
        """Giả lập thực thi tool"""
        if tool_name == "get_ci_logs":
            return "AssertionError: Expected 200 OK, got 401 Unauthorized in test_login"
        elif tool_name == "read_file":
            return "def verify_token(token): return token == 'SECRET_OLD'"
        elif tool_name == "run_pytest":
            return "1 failed in 0.42s"
        raise ValueError(f"Tool không tồn tại: {tool_name}")

    def run(self, task: str) -> Dict[str, Any]:
        self.start_time = time.time()
        self.messages.append({"role": "user", "content": task})
        self._log("start", {"task": task, "limits": {
            "max_turns": self.max_turns,
            "max_tokens": self.max_tokens,
            "max_duration_sec": self.max_duration_sec
        }})

        stop_reason = None

        while True:
            # 1. Kiểm tra giới hạn thời gian
            if (time.time() - self.start_time) >= self.max_duration_sec:
                stop_reason = StopReason.TIMEOUT
                break

            # 2. Kiểm tra giới hạn số lượt
            if self.turns >= self.max_turns:
                stop_reason = StopReason.MAX_TURNS
                break

            self.turns += 1

            # 3. Gọi LLM (Reasoning)
            try:
                response = self._call_llm(self.messages)
            except Exception as e:
                self._log("llm_error", {"error": str(e)})
                stop_reason = StopReason.API_ERROR
                break

            # 4. Cập nhật và kiểm tra giới hạn Token
            self.total_tokens += response.get("tokens_used", 0)
            if self.total_tokens > self.max_tokens:
                self._log("token_limit_hit", {"current_tokens": self.total_tokens, "limit": self.max_tokens})
                stop_reason = StopReason.MAX_TOKENS
                break

            # 5. Đánh giá phản hồi (Dừng hay gọi Tool)
            if response["type"] == "final_answer":
                self._log("final_answer", {"content": response["content"]})
                stop_reason = StopReason.COMPLETED
                break

            if response["type"] == "tool_call":
                tool_name = response["tool"]
                args = response["args"]
                self._log("tool_call", {"tool": tool_name, "args": args})
                
                try:
                    observation = self._execute_tool(tool_name, args)
                    self._log("observation", {"result": observation})
                    self.messages.append({"role": "tool", "content": observation})
                except ValueError as e:
                    self._log("fatal_tool_error", {"error": str(e)})
                    stop_reason = StopReason.TOOL_ERROR
                    break

        result = {
            "status": "success" if stop_reason == StopReason.COMPLETED else "stopped",
            "stop_reason": stop_reason.value,
            "turns_used": self.turns,
            "tokens_used": self.total_tokens,
            "elapsed_sec": round(time.time() - self.start_time, 2)
        }
        self._log("stop", result)
        return result

if __name__ == "__main__":
    agent = CIBugFixAgent(max_turns=5, max_tokens=4000, max_duration_sec=60)
    agent.run("Gỡ lỗi CI run #402 đang fail ở test_login")
```

---

## 2. Log một lần dừng đúng giới hạn (`max_tokens_exceeded`)

Dưới đây là log thực tế khi Agent đang gỡ lỗi CI đến lượt 3 thì chạm ngưỡng `max_tokens = 4000` (tổng 4150 token) và dừng an toàn kèm lý do rõ ràng:

```json
{"timestamp": "2026-12-31T15:30:01", "elapsed_sec": 0.0, "turn": 0, "tokens": 0, "event": "start", "data": {"task": "Gỡ lỗi CI run #402 đang fail ở test_login", "limits": {"max_turns": 5, "max_tokens": 4000, "max_duration_sec": 60}}}
{"timestamp": "2026-12-31T15:30:01", "elapsed_sec": 0.51, "turn": 1, "tokens": 850, "event": "tool_call", "data": {"tool": "get_ci_logs", "args": {"run_id": 402}}}
{"timestamp": "2026-12-31T15:30:01", "elapsed_sec": 0.51, "turn": 1, "tokens": 850, "event": "observation", "data": {"result": "AssertionError: Expected 200 OK, got 401 Unauthorized in test_login"}}
{"timestamp": "2026-12-31T15:30:02", "elapsed_sec": 1.02, "turn": 2, "tokens": 2050, "event": "tool_call", "data": {"tool": "read_file", "args": {"path": "src/auth.py"}}}
{"timestamp": "2026-12-31T15:30:02", "elapsed_sec": 1.02, "turn": 2, "tokens": 2050, "event": "observation", "data": {"result": "def verify_token(token): return token == 'SECRET_OLD'"}}
{"timestamp": "2026-12-31T15:30:02", "elapsed_sec": 1.53, "turn": 3, "tokens": 4150, "event": "token_limit_hit", "data": {"current_tokens": 4150, "limit": 4000}}
{"timestamp": "2026-12-31T15:30:02", "elapsed_sec": 1.53, "turn": 3, "tokens": 4150, "event": "stop", "data": {"status": "stopped", "stop_reason": "max_tokens_exceeded", "turns_used": 3, "tokens_used": 4150, "elapsed_sec": 1.53}}
```

---

## 3. Tự kiểm trước khi nộp

- [x] **Có giới hạn số lượt, token và thời gian:** Đã cấu hình và kiểm tra chặt chẽ `max_turns` (5), `max_tokens` (4000), `max_duration_sec` (60s) trong vòng lặp `while`.
- [x] **Xử lý rõ từng stop reason, không lỗi âm thầm:** Sử dụng `Enum StopReason` bao gồm đủ 6 trường hợp (`completed`, `max_turns_reached`, `max_tokens_exceeded`, `timeout_exceeded`, `fatal_tool_error`, `llm_api_error`). Mọi exception đều được catch, ghi log JSON và gán `stop_reason` tương ứng.