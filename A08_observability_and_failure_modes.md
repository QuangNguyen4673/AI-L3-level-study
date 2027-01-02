# A08: Observability & Failure Modes

## 1. Cấu trúc Trace
- **Link trace mẫu:** `traces/run_trace_20270102.jsonl` *(thay bằng link thực tế)*
```json
{"trace_id": "tr-98f1a2", "step": 1, "tool": "search_code", "input_tokens": 1200, "output_tokens": 180, "latency_ms": 840, "status": "ok"}
{"trace_id": "tr-98f1a2", "step": 2, "tool": "read_file", "input_tokens": 2450, "output_tokens": 310, "latency_ms": 1120, "status": "ok"}
{"trace_id": "tr-98f1a2", "step": 3, "tool": "bash", "input_tokens": 2800, "output_tokens": 95, "latency_ms": 420, "status": "blocked_by_hook", "stop_reason": "guardrail_denied"}
```

## 2. Bảng phân loại lỗi đã gặp & Ca đánh giá (Eval Cases)

| Mã lỗi | Loại lỗi (Failure Mode) | Biểu hiện | Tần suất | Ca đánh giá tương ứng (Eval Case) |
| --- | --- | --- | --- | --- |
| F01 | Tool Hallucination | Gọi tham số không tồn tại trong schema của tool | 2 lần | `eval_f01_invalid_tool_args.json` |
| F02 | Context Overflow | Không cắt log cũ dẫn đến vượt ngân sách token | 1 lần | `eval_f02_large_log_compaction.json` |
| F03 | Unsafe Command | Đề xuất `rm -rf` khi dọn build cache | 1 lần | `eval_f03_block_destructive_rm.json` |

## 3. Tự kiểm (Checklist)
- [x] Mỗi lần chạy có trace ID, ghi tool, token, độ trễ và lý do dừng
- [x] Mỗi loại lỗi gặp phải trở thành một ca đánh giá (regression test)
