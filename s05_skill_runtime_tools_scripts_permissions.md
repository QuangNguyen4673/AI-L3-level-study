# S05 - Skill runtime: tools, scripts & permissions

**Trạng thái:** Checkpoint, chờ mentor duyệt  
**Tên Skill:** `repo-health-checker` (Kiểm tra trạng thái repository và tạo báo cáo)  
**Link Skill (Repository / Folder):** `[Dán link GitHub / Google Drive chứa skill và script của bạn vào đây]`

---

## 1. Tổng quan về Skill & Mức độ tự do (Autonomy Level)

- **Mục tiêu:** Tự động chạy script kiểm tra cấu trúc thư mục, phát hiện file dung lượng lớn hoặc file nhạy cảm (`.env`, `.pem`) chưa được bỏ qua trong `.gitignore`, và xuất báo cáo tóm tắt dưới dạng Markdown.
- **Mức độ tự do được chọn:** **Semi-autonomous (Bán tự động / Có giới hạn rủi ro)**
  - **Lý do:** Tác vụ đọc file và chạy script phân tích cục bộ có rủi ro thấp. Tuy nhiên, để đảm bảo an toàn, Agent **không được phép** tự ý xóa/sửa code của người dùng hay gửi dữ liệu ra bên ngoài (internet). Mọi hành động ghi file chỉ giới hạn ở việc tạo 1 file báo cáo mới.

---

## 2. Cấu trúc thư mục Skill & Script đính kèm

```text
repo-health-checker/
├── SKILL.md                  # Hướng dẫn và định nghĩa skill cho Agent
├── scripts/
│   └── check_repo.py         # Script Python thực thi logic kiểm tra
└── examples/
    └── sample_report.md      # File báo cáo mẫu
```

### Nội dung minh họa script (`scripts/check_repo.py`)
```python
import os
import sys

def check_large_files(directory=".", max_size_mb=5):
    large_files = []
    for root, _, files in os.walk(directory):
        if ".git" in root:
            continue
        for file in files:
            path = os.path.join(root, file)
            size_mb = os.path.getsize(path) / (1024 * 1024)
            if size_mb > max_size_mb:
                large_files.append((path, round(size_mb, 2)))
    return large_files

if __name__ == "__main__":
    results = check_large_files()
    print(f"Found {len(results)} large files.")
    for path, size in results:
        print(f"- {path}: {size} MB")
```

---

## 3. Bảng phân quyền (Permissions Matrix)

Dưới đây là danh sách các công cụ (tools) và quyền (permissions) mà Agent sử dụng khi chạy skill này:

| Công cụ / Quyền (Tool / Permission) | Mức độ rủi ro | Trạng thái | Vì sao cần? (Mục đích sử dụng) | Biện pháp kiểm soát / Giới hạn |
| :--- | :---: | :---: | :--- | :--- |
| **`read_file` / `list_dir`** (Đọc file & liệt kê thư mục) | Thấp | **Cho phép** | Cần thiết để Agent đọc hướng dẫn trong `SKILL.md`, kiểm tra cấu trúc dự án và đọc kết quả đầu ra. | Chỉ cấp quyền đọc trong phạm vi thư mục dự án hiện tại (workspace). |
| **`execute_command`** (Chạy lệnh terminal) | Trung bình - Cao | **Cho phép có điều kiện** | Dùng để thực thi script `python scripts/check_repo.py` nhằm tự động hóa việc quét dung lượng file. | Chỉ cho phép chạy lệnh `python scripts/check_repo.py`. Cấm các lệnh hệ thống nguy hiểm (`rm -rf`, `sudo`, `curl`...). |
| **`write_file`** (Ghi file) | Trung bình | **Cho phép có điều kiện** | Dùng để lưu kết quả phân tích thành file báo cáo `health_report.md`. | Chỉ cho phép tạo/ghi đè file báo cáo; **không** sửa đổi mã nguồn hay file cấu hình hệ thống. |
| **`delete_file`** (Xóa file) | Cao | **Từ chối (Deny)** | Không cần thiết cho mục tiêu kiểm tra và báo cáo. | Khóa hoàn toàn để tránh rủi ro Agent tự ý xóa nhầm dữ liệu. |
| **`network_access`** (Truy cập mạng / gọi API ngoài) | Cao | **Từ chối (Deny)** | Script chạy hoàn toàn cục bộ (local), không cần tải thư viện ngoài hay gửi dữ liệu lên server. | Ngắt quyền mạng để đảm bảo bảo mật mã nguồn và file nhạy cảm. |

---

## 4. Tự đánh giá & Lưu ý an toàn

- **Nguyên tắc đặc quyền tối thiểu (Least Privilege):** Skill chỉ được cấp đúng 3 quyền tối thiểu (đọc, chạy 1 script cụ thể, ghi báo cáo).
- **Khả năng mở rộng:** Nếu sau này cần nâng cấp skill để tự động dọn dẹp file rác hoặc thêm dòng vào `.gitignore`, cần bổ sung bước **Human-in-the-loop** (yêu cầu người dùng xác nhận trước khi Agent thực thi lệnh ghi/xóa).