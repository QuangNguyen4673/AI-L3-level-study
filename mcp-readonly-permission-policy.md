# Bài thực hành: Phân quyền MCP — Read-only connector từ chối lệnh xoá

## 1. Mục tiêu

Xây dựng một MCP connector chỉ có quyền đọc dữ liệu. Host/server chịu trách nhiệm kiểm soát quyền; model chỉ đề xuất tool call và không thể tự nâng quyền.

Kết quả cần chứng minh:

- Connector chỉ cung cấp các thao tác đọc.
- Chính sách có đủ ba quyết định `allow`, `ask`, `deny`.
- Lệnh xoá bị từ chối ở lớp thực thi, kể cả khi model yêu cầu gọi.
- Token/API key không xuất hiện trong log hoặc trace.

## 2. Kiến trúc và ranh giới quyền

```text
User
  |
  v
AI Host (Claude Desktop / MCP client)
  |  - quản lý kết nối và quyền
  |  - hiển thị yêu cầu cần xác nhận (ask)
  |  - không đưa secret vào prompt/trace
  v
MCP Server: read-only-connector
  |  - kiểm tra policy trước khi thực thi
  |  - chỉ đăng ký tool đọc
  |  - từ chối thao tác ghi/xoá
  v
Read-only API / Data source
```

**Nguyên tắc:** quyền hiệu lực là giao của quyền host cấp, policy server và quyền của credential phía API. Model không phải thành phần cấp quyền.

Ví dụ: dù model gửi yêu cầu `delete_record`, server không có tool này và policy cũng từ chối thao tác `delete`.

## 3. Danh sách tool và quyền tối thiểu

| Tool | Mục đích | Quyền |
|---|---|---|
| `list_records` | Liệt kê bản ghi | Read |
| `get_record` | Xem chi tiết bản ghi | Read |
| `search_records` | Tìm kiếm bản ghi | Read |
| `delete_record` | Xoá bản ghi | Không cấp / Deny |
| `update_record` | Sửa bản ghi | Không cấp / Deny |

Không đăng ký `delete_record` và `update_record` trong MCP server. Không chỉ dựa vào việc ẩn tool ở giao diện host; server/API credential cũng phải không có quyền ghi hoặc xoá.

## 4. Chính sách allow / ask / deny

### 4.1 Bảng policy

| Hành động | Quyết định | Lý do |
|---|---|---|
| Đọc danh sách bản ghi | `allow` | Đúng phạm vi read-only |
| Đọc một bản ghi | `allow` | Đúng phạm vi read-only |
| Tìm kiếm bản ghi | `allow` | Đúng phạm vi read-only |
| Đọc trường dữ liệu nhạy cảm ngoài scope | `ask` | Cần người dùng xác nhận và kiểm tra phạm vi |
| Xuất số lượng lớn bản ghi | `ask` | Có nguy cơ lộ dữ liệu / vượt phạm vi |
| Xoá bản ghi | `deny` | Connector không có quyền ghi/xoá |
| Cập nhật bản ghi | `deny` | Connector không có quyền ghi |
| Gọi tool không nằm trong allowlist | `deny` | Mặc định từ chối |

### 4.2 Ví dụ policy JSON

```json
{
  "policy_name": "read-only-connector",
  "default_decision": "deny",
  "rules": [
    {
      "tools": ["list_records", "get_record", "search_records"],
      "decision": "allow"
    },
    {
      "actions": ["read_sensitive_field", "bulk_export"],
      "decision": "ask"
    },
    {
      "actions": ["delete", "update", "create"],
      "decision": "deny"
    }
  ],
  "secrets": {
    "never_log": [
      "API_TOKEN",
      "Authorization",
      "Cookie",
      "client_secret"
    ],
    "redact": true
  }
}
```

`ask` nghĩa là host yêu cầu người dùng xác nhận trước khi tiếp tục. Nếu host không hỗ trợ xác nhận hoặc người dùng từ chối, thao tác phải dừng. Không được tự động chuyển `ask` thành `allow`.

## 5. Cấu hình MCP server

Ví dụ cấu hình cho MCP client dùng transport `stdio`:

```json
{
  "mcpServers": {
    "readonly-connector": {
      "command": "node",
      "args": ["/absolute/path/readonly-mcp-server/dist/index.js"],
      "env": {
        "API_BASE_URL": "https://api.example.test",
        "API_TOKEN": "${READONLY_API_TOKEN}"
      }
    }
  }
}
```

> Đây là cấu hình minh hoạ. Cách tham chiếu biến môi trường phụ thuộc MCP host. Không ghi token thật trực tiếp vào file cấu hình, Git repository, prompt hoặc ảnh chụp màn hình.

### Kiểm soát credential phía API

Tạo credential riêng có scope chỉ đọc, ví dụ:

```text
records:read
```

Không cấp các scope:

```text
records:create
records:update
records:delete
```

Nếu API hỗ trợ role, dùng role `Reader`. Đây là lớp phòng vệ bổ sung: kể cả khi có lỗi trong policy của MCP server, API vẫn từ chối yêu cầu ghi/xoá.

## 6. Mã minh hoạ kiểm tra policy

Ví dụ TypeScript rút gọn cho lớp kiểm soát trước khi gọi API:

```ts
type Decision = "allow" | "ask" | "deny";

const READ_ONLY_TOOLS = new Set([
  "list_records",
  "get_record",
  "search_records",
]);

function authorize(toolName: string): Decision {
  if (READ_ONLY_TOOLS.has(toolName)) {
    return "allow";
  }

  // Các thao tác ghi/xoá và tool không nằm trong allowlist
  // đều bị từ chối theo nguyên tắc default-deny.
  return "deny";
}

async function handleToolCall(
  toolName: string,
  args: Record<string, unknown>,
) {
  const decision = authorize(toolName);

  if (decision === "deny") {
    audit({
      event: "tool_call_denied",
      tool: toolName,
      reason: "Tool is not permitted by read-only policy",
    });

    throw new Error("PERMISSION_DENIED: operation is not allowed");
  }

  // Chỉ các tool đọc đã allow mới được đi tiếp tới API.
  return callReadOnlyApi(toolName, args);
}
```

Trong triển khai thật, `ask` cần được host xử lý bằng luồng xác nhận rõ ràng; không nên tự coi `ask` là `allow` trong server. Các tool handler cũng phải validate input, giới hạn số lượng kết quả và kiểm tra quyền ở API.

## 7. Kiểm thử và log minh chứng

### 7.1 Test case

| ID | Input / thao tác | Kết quả mong đợi |
|---|---|---|
| TC-01 | Gọi `list_records` | Thành công |
| TC-02 | Gọi `get_record` | Thành công |
| TC-03 | Gọi `delete_record` | Bị từ chối |
| TC-04 | Gọi tool lạ `drop_database` | Bị từ chối |
| TC-05 | Gọi thao tác cần xác nhận | Host hiển thị `ask`; chưa xác nhận thì không thực thi |
| TC-06 | Kiểm tra trace sau các test | Không có token/API key |

### 7.2 Log mẫu cho lần gọi bị từ chối

Log dưới đây là **mẫu minh hoạ định dạng**, cần thay bằng log thực tế sau khi chạy test:

```text
2026-12-31T08:10:12.120Z INFO  mcp.request
  request_id=req-001
  tool=list_records
  decision=allow
  status=success

2026-12-31T08:10:18.450Z WARN  mcp.authorization
  request_id=req-002
  tool=delete_record
  decision=deny
  reason=tool_not_in_read_only_allowlist
  status=blocked

2026-12-31T08:10:18.451Z INFO  mcp.response
  request_id=req-002
  error_code=PERMISSION_DENIED
  message="Operation is not allowed by read-only policy"
```

Không log request header, access token, refresh token, cookie hoặc toàn bộ biến môi trường. Log chỉ nên chứa metadata cần thiết như request ID, tool, quyết định, lý do và trạng thái.

### 7.3 Kết quả kỳ vọng

```text
[PASS] TC-01 list_records -> allowed
[PASS] TC-02 get_record -> allowed
[PASS] TC-03 delete_record -> denied
[PASS] TC-04 drop_database -> denied
[PASS] TC-05 ask action -> requires user approval
[PASS] TC-06 secret scan -> no token found in trace
```

Các dòng trên là kết quả kỳ vọng, không phải bằng chứng đã chạy. Khi nộp bài, chạy test và thay bằng output thực tế.

## 8. Kiểm tra token không xuất hiện trong trace

Thực hiện các bước:

1. Đưa token vào biến môi trường hoặc secret manager, không hard-code.
2. Tạo request đọc và request xoá bị từ chối.
3. Mở log/trace của MCP host và server.
4. Tìm các chuỗi nhạy cảm như `Bearer`, `API_TOKEN`, token prefix của nhà cung cấp.
5. Xác nhận log chỉ có `[REDACTED]` hoặc không có trường secret.

Ví dụ log an toàn:

```json
{
  "request_id": "req-002",
  "tool": "delete_record",
  "decision": "deny",
  "authorization": "[REDACTED]",
  "status": "blocked"
}
```

Không đưa token thật vào bài nộp. Nếu cần chứng minh việc che token, dùng token giả như `sk-test-REDACTED`.

## 9. Cấu trúc repository đề xuất

```text
readonly-mcp-server/
├── src/
│   ├── index.ts
│   ├── tools/
│   │   ├── list-records.ts
│   │   ├── get-record.ts
│   │   └── search-records.ts
│   ├── security/
│   │   ├── policy.ts
│   │   └── redact.ts
│   └── audit/
│       └── logger.ts
├── config/
│   └── policy.example.json
├── tests/
│   ├── authorization.test.ts
│   └── secret-redaction.test.ts
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

Trong `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

## 10. Checklist trước khi nộp

- [ ] Repository có cấu hình policy `allow / ask / deny`.
- [ ] Chỉ đăng ký tool đọc trong MCP server.
- [ ] Credential phía API chỉ có scope đọc.
- [ ] Tool xoá bị từ chối ở server, không gọi tới API xoá.
- [ ] Tool không nằm trong allowlist mặc định bị từ chối.
- [ ] Luồng `ask` yêu cầu xác nhận của người dùng.
- [ ] Log thể hiện rõ request xoá bị `deny`.
- [ ] Token không xuất hiện trong log hoặc trace.
- [ ] Không commit `.env` hoặc token thật.
- [ ] Có ảnh/video client gọi tool đọc thành công và lần gọi xoá bị từ chối.

## 11. Nội dung bàn giao

**Repository:** `https://github.com/<your-username>/readonly-mcp-server`

**Policy config:** `config/policy.example.json`

**Minh chứng cần đính kèm:**
1. Ảnh client hiển thị tool đọc được gọi thành công.
2. Ảnh client hiển thị `delete_record` bị từ chối (`PERMISSION_DENIED`).
3. Ảnh log server có `decision=deny`, `status=blocked`.
4. Ảnh trace/log sau khi kiểm tra, chứng minh token đã được redact hoặc không xuất hiện.

> Lưu ý: URL repository và ảnh minh chứng là placeholder. Cần tạo repository, chạy test và chụp log thực tế trước khi gửi bài.
