# Skill `code-review`

Hiểu cấu trúc `SKILL.md`: **metadata** để được tìm thấy, **phần thân** và **tài liệu kèm theo** để làm việc.

## 1. Cấu trúc thư mục

```
code-review/
├── SKILL.md
├── references/
│   ├── checklist.md
│   └── severity-guide.md
└── examples/
    └── sample-review-output.md

```

## 2. File `code-review/SKILL.md`

```
---
name: code-review
description: >
  Review pull requests, diffs, or source files for bugs, security issues,
  edge cases, maintainability, and test coverage. Use when the user asks to
  review code, audit a PR, check a diff, or find regressions before merging.
---

# Code Review Skill

## Workflow
1. Xác định phạm vi thay đổi (files, diff, context, platform).
2. Đọc `references/checklist.md` để rà soát theo thứ tự ưu tiên.
3. Phân loại phát hiện theo `references/severity-guide.md` (`Blocker`, `Major`, `Minor`, `Nit`).
4. Đối chiếu output với định dạng ở `examples/sample-review-output.md`.

## Output Format
- **Tóm tắt**: 1–2 câu về rủi ro chính và quyết định (`Approve` / `Request Changes`).
- **Findings**: Liệt kê theo mức độ nghiêm trọng, kèm `file:line`, lý do và gợi ý sửa ngắn gọn.
- **Test & Edge Cases**: Nêu các trường hợp biên hoặc test còn thiếu.

## Guardrails
- Không bịa line number hoặc hành vi không có trong diff.
- Tách biệt rõ *bug/rủi ro thực tế* với *góp ý style*.

```

## 3. File `code-review/references/checklist.md`

```
# Code Review Checklist

- **Correctness**: Null/undefined, race condition, stale closure, off-by-one, sai kiểu dữ liệu.
- **Security & Data**: Input validation, injection, lộ secret/token, log chứa PII.
- **API & State**: Breaking change, backward compatibility, cache invalidation, error handling.
- **Performance**: N+1 query, re-render thừa, memory leak, bundle size.
- **Tests**: Unit test cho nhánh lỗi, coverage cho logic mới/sửa.

```

## 4. File `code-review/references/severity-guide.md`

```
# Severity Guide

- **Blocker**: Lỗi runtime, mất dữ liệu, lỗ hổng bảo mật, chặn merge.
- **Major**: Sai nghiệp vụ, regression rõ ràng, thiếu xử lý lỗi quan trọng.
- **Minor**: Khó bảo trì, trùng lặp logic, đặt tên gây hiểu nhầm.
- **Nit**: Góp ý thẩm mỹ/style không ảnh hưởng hành vi.

```

## 5. File `code-review/examples/sample-review-output.md`

```
# Sample Output

- **Tóm tắt**: Request Changes — có 1 rủi ro null safety và thiếu test cho nhánh lỗi.
- **Findings**:
  - `[Major]` `src/hooks/useQuote.ts:42` — `data.items` có thể undefined khi API trả 204. Cần guard trước khi `.map()`.
- **Test & Edge Cases**: Thêm unit test cho response rỗng và lỗi mạng 500.

```

## 