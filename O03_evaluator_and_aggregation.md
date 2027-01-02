# O03: Evaluator & Aggregation

## 1. Bước tổng hợp & Tiêu chí chấm
- **Link code evaluator:** `orchestrator/evaluator.py` *(thay bằng link thực tế)*
- **Quy tắc tổng hợp:** Chỉ sử dụng thông tin/ý có mặt trong output của các worker; cấm bịa thêm bằng chứng.
- **Tiêu chí chấm:**
  1. Đầy đủ nguyên nhân + bằng chứng trích dẫn từ worker.
  2. Không có khẳng định ngoài dữ liệu worker (No hallucination).
  3. Giới hạn tối đa **2 vòng chấm và sửa** (`MAX_EVAL_LOOPS = 2`).

## 2. Kết quả trước và sau khi sửa
- **Trước khi chấm/sửa (Loop 1):**
  > "Hệ thống lỗi 502 do đầy RAM trên server và database timeout."
  - *Điểm evaluator:* **Fail** — "đầy RAM trên server" không xuất hiện trong output của bất kỳ worker nào.
- **Sau khi sửa (Loop 2):**
  > "Hệ thống lỗi 502 do database connection pool chạm ngưỡng tối đa (Worker-2: `max_connections=100 reached`) ngay sau bản deploy v2.4.1 (Worker-3)."
  - *Điểm evaluator:* **Pass** — 100% ý bám sát output của Worker-2 và Worker-3.

## 3. Tự kiểm (Checklist)
- [x] Bản tổng hợp chỉ dùng ý có trong output của worker
- [x] Vòng chấm và sửa có số lần tối đa (`MAX_EVAL_LOOPS = 2`)
