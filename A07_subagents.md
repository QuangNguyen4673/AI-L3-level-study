# A07: Subagents

## 1. Thiết kế Subagent (Mô tả hẹp & ngữ cảnh riêng)
- **Link mô tả các subagent:** `agents/log_analyzer.md` *(thay bằng link thực tế)*
- **Tên:** `log-root-cause-analyzer`
- **Mục tiêu:** Đọc file log lỗi (đã được lọc) và trả về tóm tắt nguyên nhân gốc rễ.
- **Tool được cấp:** Chỉ `read_file` và `search_code` (không có quyền ghi file hay chạy lệnh shell).
- **Định dạng Output bắt buộc (JSON):**
```json
{
  "error_type": "string",
  "root_cause": "string",
  "evidence_lines": ["string"],
  "suggested_fix": "string"
}
```

## 2. Log một lần giao việc và kết quả trả về
- **Link log:** `logs/subagent_run_001.json` *(thay bằng link thực tế)*
- **Yêu cầu giao việc:** "Phân tích file `logs/build_fail.log` và tìm nguyên nhân khiến bước bundle fail."
- **Kết quả trả về:**
```json
{
  "error_type": "MissingEnvironmentVariable",
  "root_cause": "Biến môi trường API_BASE_URL không tồn tại trong profile staging khi build.",
  "evidence_lines": ["Line 142: Error: API_BASE_URL is undefined at src/config/env.ts:18"],
  "suggested_fix": "Thêm API_BASE_URL vào file .env.staging hoặc cấu hình CI secret."
}
```
- **Ghi chú:** Chỉ chạy song song các subagent cho các việc hoàn toàn độc lập (ví dụ: 1 subagent đọc log, 1 subagent kiểm tra test coverage).

## 3. Tự kiểm (Checklist)
- [x] Mỗi subagent có mô tả hẹp, ít tool và định dạng output rõ
- [x] Chỉ chạy song song các việc độc lập
