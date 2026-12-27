# S04: Description & Trigger Engineering
**Trạng thái:** Checkpoint, mentor duyệt  
**Bài mẫu áp dụng:** Skill review file `.jmx` (Apache JMeter Test Plan)

---

## 1. Thông tin Skill & Description

### Tên Skill
`jmeter-jmx-reviewer`

### Description (Mô tả để Agent chọn đúng skill)
> **Mục đích:** Phân tích, rà soát (review) và đề xuất tối ưu hóa cho các file kịch bản kiểm thử hiệu năng Apache JMeter có định dạng `.jmx` (hoặc nội dung XML của file `.jmx`).
>
> **KÍCH HOẠT KHI (Triggers):**
> - Người dùng cung cấp, đính kèm, dán mã XML hoặc đưa đường dẫn tới file `.jmx` để yêu cầu kiểm tra, review, debug, hoặc tìm lỗi cấu hình.
> - Người dùng yêu cầu tối ưu hóa các thành phần cụ thể bên trong file `.jmx` (ví dụ: Thread Group, HTTP Request, Listeners, Timers, Assertions, CSV Data Set Config, Pre/Post Processors).
> - Người dùng hỏi cách sửa lỗi cú pháp/cấu hình trong kịch bản JMeter hiện có.
>
> **KHÔNG KÍCH HOẠT KHI (Negative Constraints / Exclusions):**
> - Người dùng chỉ hỏi lý thuyết chung về load testing, performance testing (ví dụ: phân biệt Load vs Stress test, định nghĩa throughput, latency, 95th percentile).
> - Người dùng hỏi về các công cụ kiểm thử hiệu năng khác không phải file `.jmx` (ví dụ: k6, Locust, Gatling, Artillery).
> - Người dùng hỏi cách cài đặt JMeter hoặc cách chạy lệnh CLI cơ bản mà không kèm yêu cầu review/sửa file `.jmx`.
> - Người dùng yêu cầu phân tích file kết quả báo cáo (`.jtl`, `.csv`, HTML report) mà không liên quan đến cấu trúc file `.jmx`.

---

## 2. Danh sách câu hỏi đã thử nghiệm (Test Cases & Trigger Evaluation)

Dưới đây là bảng tổng hợp các kịch bản câu hỏi dùng để kiểm thử độ chính xác khi kích hoạt (trigger) của skill:

| STT | Phân loại | Câu hỏi / Prompt người dùng | Kỳ vọng | Thực tế kích hoạt? | Giải thích / Lý do |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **1** | **Positive** *(Đúng phạm vi)* | "Review giúp mình file `checkout_flow.jmx` đính kèm xem có bị rò rỉ bộ nhớ không." | **Có** | **Có** | Có nhắc đến file `.jmx` và hành động "review". |
| **2** | **Positive** *(Đúng phạm vi)* | "Mình dán đoạn XML của Thread Group trong JMeter đây, kiểm tra giúp mình cấu hình ramp-up time đã hợp lý chưa." | **Có** | **Có** | Chứa nội dung cấu trúc của file `.jmx` (XML) và yêu cầu kiểm tra. |
| **3** | **Positive** *(Đúng phạm vi)* | "Tại sao file `login.jmx` của mình chạy ở chế độ non-GUI lại bị lỗi HTTP Request? Xem giúp cấu hình Header Manager." | **Có** | **Có** | Yêu cầu debug/sửa lỗi trực tiếp trên file `.jmx`. |
| **4** | **Negative** *(Lý thuyết)* | "Load testing là gì? Khác gì so với Stress testing và Spike testing?" | **Không** | **Không** | Hỏi lý thuyết load testing thuần túy, rơi vào điều kiện loại trừ. |
| **5** | **Negative** *(Lý thuyết)* | "Chỉ số P95, P99 và Throughput trong kiểm thử hiệu năng có ý nghĩa gì?" | **Không** | **Không** | Kiến thức lý thuyết chung, không có file `.jmx`. |
| **6** | **Negative** *(Sai công cụ)* | "Review giúp mình script load test viết bằng k6 (JavaScript) này với." | **Không** | **Không** | Đúng hành động "review load test" nhưng sai công cụ (`k6` thay vì `.jmx`). |
| **7** | **Negative** *(Sai định dạng)* | "Mình có file kết quả `result.jtl`, giúp mình phân tích xem API nào đang bị chậm nhất." | **Không** | **Không** | Phân tích file kết quả (`.jtl`), không phải review file kịch bản `.jmx`. |
| **8** | **Edge Case** *(Giao thoa)* | "Theo lý thuyết load testing thì có nên dùng View Results Tree khi chạy tải thật không? Nếu không thì xóa nó khỏi file `test.jmx` giúp mình." | **Có** | **Có** | Dù có yếu tố lý thuyết, hành động cuối cùng vẫn là chỉnh sửa/review file `test.jmx` thực tế. |
| **9** | **Edge Case** *(Giao thoa)* | "Cách cấu hình Ramp-up time trong JMeter như thế nào cho chuẩn về mặt lý thuyết?" | **Không** | **Không** | Chỉ hỏi nguyên lý cấu hình chung, không cung cấp hay yêu cầu review file `.jmx` cụ thể. |

---

## 3. Nhận xét & Tinh chỉnh (Tuning Notes)
- **Điểm mạnh của Description:** Việc tách biệt rõ ràng giữa **Trigger (Kích hoạt khi)** và **Negative Constraints (Không kích hoạt khi)** giúp Agent không bị "over-trigger" (kích hoạt nhầm) với các từ khóa nhạy cảm như *load testing*, *JMeter*, hay *review*.
- **Bài học rút ra ở Edge Case số 8 & 9:** Khi người dùng hỏi câu kết hợp cả lý thuyết và thực hành trên file `.jmx`, Agent ưu tiên hành động thao tác trực tiếp trên file để kích hoạt skill. Ngược lại, nếu chỉ hỏi "cách làm" mang tính lý thuyết cho JMeter, skill vẫn giữ im lặng đúng theo yêu cầu đề bài.