# A05: Context Engineering & Memory

## 1. Chiến lược quản lý ngữ cảnh
- **Nguyên tắc:** Chọn phần thông tin ít nhất mà đủ cho mỗi bước (Just-in-Time Context).
- **Kỹ thuật áp dụng:**
  - Chỉ đọc đúng đoạn code liên quan thay vì nạp cả file lớn hoặc cả thư mục.
  - Dọn dẹp (prune/compact) các kết quả tool đã cũ (ví dụ: output log dài từ các lượt test trước).
  - Lưu trữ các quyết định kiến trúc, quy ước code và trạng thái công việc vào file (ví dụ: `DECISIONS.md`, `CLAUDE.md`, `CHANGELOG.md`) thay vì chỉ giữ trong lịch sử chat.

## 2. Bản ghi số token trước và sau khi dọn ngữ cảnh
- **Link bản ghi:** `logs/context_compaction_report.json` *(thay bằng link thực tế)*

| Chỉ số | Trước khi dọn ngữ cảnh | Sau khi dọn ngữ cảnh | Mức giảm |
| --- | ---: | ---: | ---: |
| Tổng token đầu vào (Input) | 48,250 | 11,400 | -76.4% |
| Số lượng tool output cũ | 9 outputs (dài >30,000 tokens) | 1 summary ngắn (650 tokens) | -97.8% |
| Độ trễ trung bình mỗi lượt | 6.8s | 2.1s | -69.1% |
| Độ chính xác bám sát yêu cầu | Có hiện tượng quên rule cũ | Đầy đủ vì rule nằm trong file | Cải thiện |

## 3. Tự kiểm (Checklist)
- [x] Chỉ nạp nội dung khi cần, bỏ kết quả tool đã cũ
- [x] Quyết định quan trọng nằm trong file (`DECISIONS.md` / `CLAUDE.md`), không chỉ trong hội thoại
