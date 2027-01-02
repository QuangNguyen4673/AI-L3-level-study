# M03: Result Reconciliation

## 1. Hai kết quả mâu thuẫn
Bài toán: Hai agent song song đề xuất cấu trúc response cho endpoint `POST /api/orders`.
- **Link kết quả A (`agent-a-proposal.json`):** Trả về `status: "ok"` và danh sách sản phẩm phẳng.
- **Link kết quả B (`agent-b-proposal.json`):** Trả về `status: "created"` (HTTP 201) và object `order` lồng nhau theo chuẩn OpenAPI hiện có của repo.

## 2. Quyết định cuối & Bằng chứng
- **Người chịu trách nhiệm tích hợp (Integrator):** Tech Lead / Orchestrator Integrator.
- **Quyết định:** Chọn **Đề xuất B**.
- **Lý do & Bằng chứng:**
  - Chạy bộ test hợp đồng API (`tests/contract/orders.contract.test.ts`) xác nhận frontend hiện tại expect HTTP 201 và trường `data.order.id`.
  - Đề xuất A làm fail 4/6 contract test; Đề xuất B pass 6/6.

## 3. Tự kiểm (Checklist)
- [x] Có một người chịu trách nhiệm tích hợp
- [x] Mâu thuẫn được xử lý bằng test hoặc bằng chứng, có ghi lý do
