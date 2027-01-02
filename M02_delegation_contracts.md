# M02: Delegation Contracts

## 1. Bản giao việc (Delegation Contract)
- **Link bản giao việc:** `contracts/delegate_unit_tests.md` *(thay bằng link thực tế)*
- **Mục tiêu:** Viết unit test cho hàm `calculateDiscount(cart, coupon)`.
- **Phạm vi (Scope):** Chỉ chỉnh sửa `tests/discount.test.ts`, không sửa code nguồn trong `src/`.
- **Input:** File `src/utils/discount.ts` và đặc tả coupon trong `docs/coupon-rules.md`.
- **Tool được phép:** `read_file`, `write_file` (chỉ trong `tests/`), `run_tests`.
- **Output yêu cầu:** File test chạy pass, coverage >= 90%, kèm báo cáo output lệnh test.
- **Điều kiện dừng:** Dừng ngay sau 3 lần sửa test thất bại liên tiếp hoặc nếu phát hiện bug trong `src/`.

## 2. Kết quả agent con trả về kèm bằng chứng
- **Link kết quả:** `reports/delegate_unit_tests_result.md` *(thay bằng link thực tế)*
- **Trạng thái:** Hoàn thành (Pass).
- **Bằng chứng:**
```text
$ npm test -- tests/discount.test.ts --coverage
PASS tests/discount.test.ts
  calculateDiscount
    ✓ applies percentage coupon correctly (3 ms)
    ✓ caps discount at maximum allowed amount (1 ms)
    ✓ rejects expired coupon (1 ms)
Coverage: 94.2% statements | 91.5% branches
```

## 3. Tự kiểm (Checklist)
- [x] Bản giao việc có mục tiêu, phạm vi, input, tool, output và điều kiện dừng
- [x] Agent con trả kết quả kèm bằng chứng (test output, coverage)
