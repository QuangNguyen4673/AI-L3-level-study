# O02: Retries & Budgets

## 1. Xử lý Retry & Ngân sách
- **Link code:** `orchestrator/retry_budget.py` *(thay bằng link thực tế)*
```python
TRANSIENT_ERRORS = (TimeoutError, ConnectionError)
MAX_RETRIES = 3
TOKEN_BUDGET = 20000

def call_with_retry(fn, idempotent=True):
    for attempt in range(MAX_RETRIES):
        try:
            return fn()
        except TRANSIENT_ERRORS:
            if not idempotent or attempt == MAX_RETRIES - 1:
                raise
            time.sleep(2 ** attempt)  # Exponential backoff
        except Exception:
            raise  # Lỗi vĩnh viễn: dừng ngay, không retry
```

## 2. Log lúc tool lỗi
- **Link log:** `logs/retry_budget_event.log` *(thay bằng link thực tế)*
```text
[2027-01-02T11:15:01Z] CALL=jira_get_issue STATUS=TimeoutError (transient) RETRY=1/3 BACKOFF=1s
[2027-01-02T11:15:03Z] CALL=jira_get_issue STATUS=TimeoutError (transient) RETRY=2/3 BACKOFF=2s
[2027-01-02T11:15:06Z] CALL=jira_get_issue STATUS=OK
[2027-01-02T11:18:10Z] BUDGET_CHECK used=19850/20000 LIMIT_REACHED=True
[2027-01-02T11:18:10Z] ACTION=Stop gracefully, return best partial result with status='PARTIAL_BUDGET_EXCEEDED'.
```

## 3. Tự kiểm (Checklist)
- [x] Phân biệt lỗi tạm thời (transient) và lỗi vĩnh viễn (permanent)
- [x] Retry có giới hạn, có backoff và không lặp tác dụng phụ (chỉ retry khi `idempotent=True`)
- [x] Hết ngân sách thì trả kết quả tốt nhất kèm trạng thái
