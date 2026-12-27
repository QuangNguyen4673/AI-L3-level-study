# S07: Skill distribution & lifecycle
**Hình thức:** Checkpoint, mentor duyệt  
**Nguyên tắc cốt lõi:** Quản lý skill như quản lý code: có chủ, có phiên bản, có ngày ngừng dùng.

---

## 1. Phân tích yêu cầu bài tập
Để hoàn thành tốt checkpoint này, bạn cần chuẩn bị một **Pull Request (PR)** thực tế (hoặc mô phỏng trên GitHub/GitLab) thay đổi một Skill, trong đó thể hiện rõ 3 yếu tố:
1. **Quản lý vòng đời (Lifecycle):** Khai báo rõ ai là người chịu trách nhiệm (Owner), đang ở phiên bản nào (Version - SemVer), và kế hoạch/ngày ngừng hỗ trợ (Deprecation/EOL Date).
2. **Changelog:** Ghi nhận rõ những gì đã thay đổi so với phiên bản trước (Added, Changed, Deprecated, Removed, Fixed).
3. **Kết quả đánh giá (Evaluation/Test Results):** Bằng chứng cho thấy skill hoạt động tốt sau khi thay đổi (so sánh trước/sau, tỷ lệ pass test cases, độ chính xác, độ trễ...).

---

## 2. Cấu trúc file Skill chuẩn (Có quản lý Lifecycle)
Bạn có thể thêm phần metadata (YAML frontmatter) ngay đầu file `SKILL.md` (hoặc file cấu hình `skill.yaml`) của bạn:

```yaml
---
name: "code-review-assistant"
description: "Hỗ trợ review PR theo chuẩn clean code và bảo mật của team."
owner: "@ten-cua-ban"          # Hoặc tên team: @team-platform
maintainer: "@ten-mentor"
version: "1.2.0"                # Theo chuẩn Semantic Versioning (MAJOR.MINOR.PATCH)
status: "active"                # draft | active | deprecated | archived
created_at: "2026-10-01"
updated_at: "2026-12-27"
deprecation_date: "2027-06-30"  # Ngày dự kiến ngừng dùng (EOL) hoặc ngày review lại
replacement_skill: null         # Ghi tên skill thay thế nếu status là deprecated
---
```

---

## 3. Mẫu file `CHANGELOG.md`
Tạo hoặc cập nhật file `CHANGELOG.md` trong thư mục của skill đó:

```markdown
# Changelog

Mọi thay đổi đáng chú ý của skill này sẽ được ghi nhận tại đây.
Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/vi/1.0.0/), và tuân thủ [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-27
### Added
- Bổ sung rule kiểm tra lỗi lộ API Key / Secret trong code trước khi approve PR.
- Thêm ví dụ (few-shot examples) cho các trường hợp ngoại lệ về bảo mật.

### Changed
- Cập nhật định dạng output sang bảng Markdown để dễ đọc hơn.
- Tối ưu lại prompt hướng dẫn giúp giảm ~15% số lượng token tiêu thụ.

### Deprecated
- Đánh dấu ngừng hỗ trợ cú pháp gọi cũ `/review-legacy` (sẽ xóa hẳn vào bản `2.0.0` - ngày `2027-06-30`).

## [1.1.0] - 2026-11-15
### Fixed
- Sửa lỗi AI bỏ sót kiểm tra null pointer trong file TypeScript.
```

---

## 4. Mẫu nội dung Pull Request (PR Description) để nộp Mentor
Khi tạo PR trên GitHub/GitLab, hãy copy mẫu này vào phần mô tả PR:

```markdown
## 📌 Tóm tắt thay đổi
- Nâng cấp skill `code-review-assistant` từ `v1.1.0` lên `v1.2.0`.
- Bổ sung metadata quản lý vòng đời (owner, version, deprecation date).
- Thêm tính năng phát hiện lỗi bảo mật (hardcoded secrets) và tối ưu format đầu ra.

## 🏷️ Thông tin Lifecycle
- **Owner:** `@ten-cua-ban`
- **Version mới:** `1.2.0` (Minor update - tương thích ngược)
- **Trạng thái:** `active`
- **Ngày ngừng dùng (EOL) / Review tiếp theo:** `2027-06-30`

## 📝 Changelog
- **Added:** Rule kiểm tra secret/API key, thêm 3 few-shot examples.
- **Changed:** Format output dạng bảng, rút gọn system prompt.
- **Deprecated:** Lệnh `/review-legacy` (sẽ xóa ở `v2.0.0`).

## 📊 Kết quả đánh giá (Evaluation Results)
Đã chạy kiểm thử trên bộ **20 test cases** (gồm 10 PR sạch, 5 PR lỗi logic, 5 PR chứa secret giả):

| Tiêu chí | Bản cũ (`v1.1.0`) | Bản mới (`v1.2.0`) | Ghi chú |
| :--- | :---: | :---: | :--- |
| **Tỷ lệ phát hiện đúng (Recall)** | 70% (14/20) | **95% (19/20)** | Bắt được 5/5 PR lộ API Key |
| **Tỷ lệ báo nhầm (False Positive)** | 15% | **5%** | Giảm rõ rệt nhờ thêm examples |
| **Format đúng chuẩn bảng** | 60% | **100%** | Output nhất quán, dễ đọc |
| **Số token trung bình / lượt** | ~1,450 | **~1,220** | Giảm ~15.8% chi phí |

## ✅ Checklist trước khi Merge
- [x] Đã cập nhật đầy đủ `owner`, `version`, `deprecation_date` trong metadata.
- [x] Đã cập nhật file `CHANGELOG.md`.
- [x] Đã đính kèm kết quả đánh giá (test cases pass >= 90%).
- [ ] Mentor đã review và approve.
```

---

## 5. Gợi ý cách nộp bài
1. Tạo một nhánh (branch) mới từ `main`: `git checkout -b feat/skill-lifecycle-v1.2.0`
2. Cập nhật file skill (thêm metadata), file `CHANGELOG.md`, và (nếu có) file lưu bộ test `evals.json` / `evals.md`.
3. Commit và push lên repository, sau đó tạo Pull Request với mẫu mô tả ở **Mục 4**.
4. Copy **link PR** gửi cho mentor để duyệt checkpoint!