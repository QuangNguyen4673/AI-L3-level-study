# O01: Routing & Worker Orchestration

## 1. Quá trình lựa chọn: Simple Routing trước khi dùng Orchestrator
- **Thử nghiệm ban đầu:** Dùng 1 prompt + if/else routing đơn giản để phân loại sự cố.
- **Hạn chế:** Khi sự cố liên quan đồng thời đến Database và API Gateway, routing đơn lẻ bỏ sót nguyên nhân gốc ở hệ thống phụ.
- **Giải pháp:** Chuyển sang Orchestrator có giới hạn cứng số lượng worker.

## 2. Code điều phối & Log chia việc
- **Link code điều phối:** `orchestrator/incident_router.py` *(thay bằng link thực tế)*
```python
MAX_WORKERS = 3  # Giới hạn cứng số worker

def orchestrate(incident):
    tasks = classify_subsystems(incident)[:MAX_WORKERS]
    results = dispatch_parallel(tasks)
    return aggregate(results)
```
- **Link log chia việc:** `logs/orchestrator_dispatch_01.log` *(thay bằng link thực tế)*
```text
[2027-01-02T11:00:01Z] INCIDENT=INC-402 "Checkout 502 timeout"
[2027-01-02T11:00:02Z] ORCHESTRATOR spawned 3 workers (MAX_WORKERS=3):
  - Worker-1 (api-gateway-logs)
  - Worker-2 (db-connection-pool)
  - Worker-3 (recent-deployments)
[2027-01-02T11:00:14Z] All 3 workers completed. Aggregating findings.
```

## 3. Tự kiểm (Checklist)
- [x] Đã thử routing đơn giản trước khi dùng orchestrator
- [x] Số worker có giới hạn cứng (`MAX_WORKERS = 3`)
