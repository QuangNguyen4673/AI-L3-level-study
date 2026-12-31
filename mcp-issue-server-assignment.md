# Bài thực hành MCP: Xây dựng MCP Server tìm kiếm Issue

> **Mục tiêu:** Hiểu vai trò Host, Client và Server; xây dựng một MCP
> Server đơn giản cho phép AI client tìm kiếm và xem chi tiết issue;
> phân biệt Tools, Resources, Prompts và hai kiểu transport phổ biến là
> `stdio` và Streamable HTTP.

## 1. Tổng quan giải pháp

### 1.1. Bài toán

Xây dựng một MCP Server cung cấp dữ liệu issue (ví dụ issue từ
Jira/GitHub). Trong phạm vi bài thực hành, sử dụng dữ liệu mock lưu
trong bộ nhớ để không phụ thuộc API bên ngoài.

Người dùng có thể yêu cầu AI client:

-   Tìm issue theo từ khóa trong tiêu đề hoặc mô tả.
-   Lọc issue theo trạng thái.
-   Xem chi tiết một issue theo mã, ví dụ `PROJ-101`.

### 1.2. Kiến trúc

``` text
+-----------------------------+
| Host: Claude Desktop        |
|                             |
|  +-----------------------+  |
|  | MCP Client            |  |
|  | Quản lý kết nối MCP   |  |
|  +-----------+-----------+  |
+--------------|--------------+
               | MCP protocol
               | stdio transport
               v
+-----------------------------+
| MCP Server: issue-mcp       |
|                             |
|  Tools                      |
|   - search_issues           |
|   - get_issue               |
|                             |
|  Resources                  |
|   - issue://issues          |
|   - issue://issues/{key}    |
|                             |
|  Prompts                    |
|   - investigate_issue       |
|                             |
|  Mock Issue Data            |
+-----------------------------+
```

**Luồng hoạt động:**

1.  Người dùng nhập yêu cầu trong Host (ví dụ Claude Desktop).
2.  MCP Client bên trong Host quản lý kết nối tới MCP Server.
3.  Client khám phá các capability mà Server công bố.
4.  Khi cần tìm issue, model đề xuất gọi tool `search_issues`.
5.  Client gửi tool call qua MCP transport tới Server.
6.  Server xử lý truy vấn và trả kết quả có cấu trúc nội dung.
7.  Host đưa kết quả vào ngữ cảnh để model trả lời người dùng.

### 1.3. Vai trò Host, Client và Server

  -----------------------------------------------------------------------
  Thành phần              Vai trò                 Ví dụ trong bài
  ----------------------- ----------------------- -----------------------
  **Host**                Ứng dụng AI mà người    Claude Desktop
                          dùng tương tác; quản lý 
                          model, hội thoại và các 
                          MCP Client              

  **MCP Client**          Thành phần trong Host   MCP Client do Claude
                          tạo/quản lý kết nối tới Desktop quản lý
                          một MCP Server; gửi     
                          request và nhận         
                          response theo MCP       

  **MCP Server**          Chương trình cung cấp   `issue-mcp` viết bằng
                          capability/dữ liệu cho  TypeScript
                          client thông qua MCP    
  -----------------------------------------------------------------------

**Lưu ý:** Host, Client và Server không phải ba ứng dụng nhất thiết phải
chạy trên ba máy khác nhau. Trong ví dụ dùng `stdio`, Host và MCP Server
thường chạy trên cùng máy; Host khởi chạy server dưới dạng subprocess và
giao tiếp qua stdin/stdout.

## 2. Thiết kế MCP capabilities

### 2.1. Tools

Tools là các thao tác mà model có thể yêu cầu Client gọi trên Server.
Chúng thường đại diện cho hành động hoặc truy vấn có đầu vào và đầu ra
cụ thể.

  -----------------------------------------------------------------------
  Tool              Input             Output            Mục đích
  ----------------- ----------------- ----------------- -----------------
  `search_issues`   `query` (tùy      Danh sách issue   Tìm kiếm/lọc
                    chọn), `status`   phù hợp           issue
                    (tùy chọn)                          

  `get_issue`       `key`             Chi tiết issue    Xem một issue cụ
                                      hoặc thông báo    thể
                                      không tìm thấy    
  -----------------------------------------------------------------------

Ví dụ tool call:

``` json
{
  "name": "search_issues",
  "arguments": {
    "query": "login",
    "status": "Open"
  }
}
```

### 2.2. Resources

Resources là dữ liệu hoặc nội dung mà Client có thể đọc để đưa vào ngữ
cảnh. Resource không phải thao tác được model gọi để thực hiện hành động
như Tool.

  Resource URI                Nội dung
  --------------------------- ---------------------------
  `issue://issues`            Danh sách issue hiện có
  `issue://issues/PROJ-101`   Chi tiết issue `PROJ-101`

Ví dụ: Client đọc `issue://issues/PROJ-101` để lấy thông tin issue.
Resource phù hợp khi muốn cung cấp dữ liệu có địa chỉ/URI ổn định.

### 2.3. Prompts

Prompts là các mẫu prompt được Server công bố để Client/model sử dụng
lại cho một quy trình hoặc tác vụ nhất định.

  -----------------------------------------------------------------------
  Prompt                  Argument                Mục đích
  ----------------------- ----------------------- -----------------------
  `investigate_issue`     `issue_key`             Tạo hướng dẫn để phân
                                                  tích issue, nguyên nhân
                                                  và hướng xử lý

  -----------------------------------------------------------------------

Prompt không tự thực hiện truy vấn issue. Nó tạo nội dung hướng dẫn;
model có thể tiếp tục sử dụng Tool hoặc Resource để lấy dữ liệu cần
thiết.

### 2.4. Phân biệt nhanh

  ----------------------------------------------------------------------------
  Tiêu chí          Tools             Resources          Prompts
  ----------------- ----------------- ------------------ ---------------------
  Bản chất          Hành động/thao    Dữ liệu/nội dung   Mẫu hướng dẫn
                    tác                                  

  Cách hình dung    "Hãy tìm issue"   "Đọc dữ liệu issue "Phân tích issue theo
                                      này"               mẫu này"

  Có input?         Thường có         URI xác định tài   Có thể có arguments
                                      nguyên             

  Ví dụ             `search_issues`   `issue://issues`   `investigate_issue`
  ----------------------------------------------------------------------------

## 3. Cấu trúc project

``` text
issue-mcp-server/
├── src/
│   └── index.ts
├── package.json
├── tsconfig.json
└── README.md
```

Yêu cầu môi trường:

-   Node.js 18 trở lên.
-   npm.
-   Claude Desktop hoặc MCP client tương thích.
-   TypeScript.

## 4. Cài đặt và triển khai

### 4.1. Khởi tạo project

``` bash
mkdir issue-mcp-server
cd issue-mcp-server
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install -D typescript tsx @types/node
```

### 4.2. Cấu hình `package.json`

``` json
{
  "name": "issue-mcp-server",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "tsx src/index.ts",
    "build": "tsc",
    "start": "node build/index.js"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "tsx": "^4.19.0",
    "typescript": "^5.7.0"
  }
}
```

> Ghi chú: Các version trên là mốc tham khảo cho ví dụ SDK 1.x. Khi
> triển khai thực tế, nên cài phiên bản tương thích mới nhất và kiểm tra
> API theo tài liệu của phiên bản đã cài.

### 4.3. Cấu hình `tsconfig.json`

``` json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "build",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*.ts"]
}
```

### 4.4. MCP Server: `src/index.ts`

``` typescript
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

type Issue = {
  key: string;
  title: string;
  description: string;
  status: "Open" | "In Progress" | "Done";
  assignee: string;
};

const issues: Issue[] = [
  {
    key: "PROJ-101",
    title: "Login page returns an error",
    description: "Users receive an error after submitting valid login credentials.",
    status: "Open",
    assignee: "An Nguyen"
  },
  {
    key: "PROJ-102",
    title: "Improve dashboard loading performance",
    description: "The dashboard takes too long to load when there are many records.",
    status: "In Progress",
    assignee: "Binh Tran"
  },
  {
    key: "PROJ-103",
    title: "Update profile validation",
    description: "Add validation for phone number and email fields.",
    status: "Done",
    assignee: "Chi Le"
  }
];

const server = new McpServer({
  name: "issue-mcp-server",
  version: "1.0.0"
});

// TOOL 1: Search issues by keyword and/or status.
server.registerTool(
  "search_issues",
  {
    title: "Search Issues",
    description: "Search issues by keyword in title/description and optionally filter by status.",
    inputSchema: {
      query: z.string().optional().describe("Keyword to search in issue title or description"),
      status: z.enum(["Open", "In Progress", "Done"]).optional()
        .describe("Filter issues by status")
    }
  },
  async ({ query, status }) => {
    const normalizedQuery = query?.trim().toLowerCase();

    const results = issues.filter((issue) => {
      const matchesQuery =
        !normalizedQuery ||
        issue.title.toLowerCase().includes(normalizedQuery) ||
        issue.description.toLowerCase().includes(normalizedQuery);

      const matchesStatus = !status || issue.status === status;
      return matchesQuery && matchesStatus;
    });

    return {
      content: [
        {
          type: "text",
          text: JSON.stringify(results, null, 2)
        }
      ]
    };
  }
);

// TOOL 2: Get one issue by key.
server.registerTool(
  "get_issue",
  {
    title: "Get Issue",
    description: "Get full details of an issue by its key, such as PROJ-101.",
    inputSchema: {
      key: z.string().min(1).describe("Issue key, for example PROJ-101")
    }
  },
  async ({ key }) => {
    const issue = issues.find(
      (item) => item.key.toLowerCase() === key.trim().toLowerCase()
    );

    if (!issue) {
      return {
        isError: true,
        content: [{ type: "text", text: `Issue ${key} was not found.` }]
      };
    }

    return {
      content: [{ type: "text", text: JSON.stringify(issue, null, 2) }]
    };
  }
);

// RESOURCE 1: Expose the complete issue collection as readable data.
server.registerResource(
  "all-issues",
  "issue://issues",
  {
    title: "All Issues",
    description: "Read the current list of issues.",
    mimeType: "application/json"
  },
  async (uri) => ({
    contents: [
      {
        uri: uri.href,
        mimeType: "application/json",
        text: JSON.stringify(issues, null, 2)
      }
    ]
  })
);

// RESOURCE 2: Expose one issue using a URI template.
server.registerResource(
  "issue-by-key",
  new ResourceTemplate("issue://issues/{key}", { list: undefined }),
  {
    title: "Issue Details",
    description: "Read an issue by its key.",
    mimeType: "application/json"
  },
  async (uri, variables) => {
    const key = String(variables.key);
    const issue = issues.find(
      (item) => item.key.toLowerCase() === key.toLowerCase()
    );

    if (!issue) {
      throw new Error(`Issue ${key} was not found.`);
    }

    return {
      contents: [
        {
          uri: uri.href,
          mimeType: "application/json",
          text: JSON.stringify(issue, null, 2)
        }
      ]
    };
  }
);

// PROMPT: Reusable instructions for investigating an issue.
server.registerPrompt(
  "investigate_issue",
  {
    title: "Investigate Issue",
    description: "Create a structured prompt for investigating an issue.",
    argsSchema: {
      issue_key: z.string().describe("Issue key, for example PROJ-101")
    }
  },
  async ({ issue_key }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text:
            `Please investigate issue ${issue_key}. ` +
            "First retrieve its details, then explain: " +
            "1) the problem, 2) possible root causes, " +
            "3) recommended debugging steps, and 4) a proposed fix. " +
            "Do not assume facts that are not present in the issue."
        }
      }
    ]
  })
);

// IMPORTANT: stdio is used for local process communication.
// Do not write ordinary logs to stdout because stdout carries MCP messages.
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}

main().catch((error) => {
  console.error("MCP server failed to start:", error);
  process.exit(1);
});
```

**Giải thích phần code:**

-   `McpServer`: khởi tạo server và khai báo các capability.
-   `registerTool`: đăng ký thao tác mà model có thể yêu cầu client gọi.
-   `registerResource`: đăng ký dữ liệu có thể được đọc thông qua URI.
-   `registerPrompt`: đăng ký prompt template có thể tái sử dụng.
-   `StdioServerTransport`: thiết lập giao tiếp qua stdin/stdout.
-   `zod`: định nghĩa và validate input schema của tool/prompt.

> Trong môi trường `stdio`, không dùng `console.log()` để debug vì
> stdout được dùng cho thông điệp MCP. Dùng `console.error()` để ghi log
> ra stderr.

### 4.5. Build và chạy thử

``` bash
npm run build
npm run dev
```

Khi chạy bằng `npm run dev`, server sẽ chờ MCP Client kết nối qua
stdin/stdout. Vì vậy, terminal có thể không hiển thị thông báo "server
started" như một HTTP server thông thường. Dùng MCP Inspector hoặc một
MCP Host để kiểm tra.

## 5. Kết nối với Claude Desktop

Thêm cấu hình MCP Server vào file cấu hình Claude Desktop. Đường dẫn
thường gặp:

-   macOS:
    `~/Library/Application Support/Claude/claude_desktop_config.json`
-   Windows: `%APPDATA%\\Claude\\claude_desktop_config.json`

Ví dụ cấu hình trên macOS (thay đường dẫn bằng đường dẫn tuyệt đối thực
tế trên máy):

``` json
{
  "mcpServers": {
    "issue-mcp-server": {
      "command": "node",
      "args": [
        "/ABSOLUTE/PATH/TO/issue-mcp-server/build/index.js"
      ]
    }
  }
}
```

Thực hiện:

1.  Chạy `npm run build`.
2.  Cập nhật đường dẫn tuyệt đối trong cấu hình.
3.  Khởi động lại Claude Desktop.
4.  Kiểm tra MCP Server đã được nhận diện và các tools đã xuất hiện.
5.  Gửi yêu cầu như:
    `Tìm các issue liên quan đến login đang ở trạng thái Open.`
6.  Thử tiếp: `Lấy chi tiết issue PROJ-101.`

## 6. Kiểm thử

### 6.1. Test cases

  -----------------------------------------------------------------------------------------------------
  \#                Thao tác          Input                                           Kết quả mong đợi
  ----------------- ----------------- ----------------------------------------------- -----------------
  1                 Tìm theo keyword  `query = "login"`                               Trả về `PROJ-101`

  2                 Lọc theo status   `status = "Done"`                               Trả về `PROJ-103`

  3                 Kết hợp điều kiện `query = "dashboard", status = "In Progress"`   Trả về `PROJ-102`

  4                 Lấy issue tồn tại `key = "PROJ-101"`                              Trả về đầy đủ
                                                                                      thông tin issue

  5                 Lấy issue không   `key = "PROJ-999"`                              Trả về thông báo
                    tồn tại                                                           không tìm thấy

  6                 Đọc Resource      `issue://issues`                                Trả về danh sách
                                                                                      issue dạng JSON

  7                 Dùng Prompt       `issue_key = "PROJ-101"`                        Trả về prompt
                                                                                      hướng dẫn điều
                                                                                      tra issue
  -----------------------------------------------------------------------------------------------------

### 6.2. Kịch bản demo

**Demo 1 --- Search tool**

Người dùng nhập:

> Search for issues related to login that are currently Open.

Kết quả mong đợi: Client gọi `search_issues` với `query = "login"` và
`status = "Open"`, sau đó nhận issue `PROJ-101`.

**Demo 2 --- Get issue tool**

Người dùng nhập:

> Show me the details of PROJ-101.

Kết quả mong đợi: Client gọi `get_issue` với `key = "PROJ-101"` và hiển
thị title, description, status, assignee.

**Demo 3 --- Resource và Prompt**

-   Mở/đọc Resource `issue://issues/PROJ-101`.
-   Chọn Prompt `investigate_issue`, nhập `PROJ-101` và quan sát prompt
    được tạo.

### 6.3. Ảnh/video bằng chứng cần đính kèm

Cần tự chạy demo thật và chụp ảnh/quay video từ MCP Client. Không sử
dụng ảnh minh họa giả lập thay cho bằng chứng chạy thành công.

Gợi ý bằng chứng:

-   `evidence/01-server-connected.png`: Claude Desktop nhận diện MCP
    Server.
-   `evidence/02-search-issues.png`: yêu cầu tìm issue và kết quả tool
    call.
-   `evidence/03-get-issue.png`: kết quả lấy chi tiết issue.
-   Hoặc `evidence/demo.mp4`: video ngắn thể hiện kết nối và ít nhất một
    lần gọi tool thành công.

## 7. Khi nào dùng stdio, khi nào dùng Streamable HTTP?

### 7.1. stdio

`stdio` truyền thông điệp MCP qua standard input và standard output của
tiến trình.

**Phù hợp khi:**

-   MCP Server chạy local trên máy người dùng.
-   Host có thể khởi chạy server như một subprocess.
-   Chỉ cần một Host/client giao tiếp với tiến trình server cục bộ.
-   Muốn cấu hình đơn giản, không cần mở HTTP endpoint hoặc quản lý
    port.

**Ưu điểm:**

-   Dễ thiết lập cho ứng dụng desktop và công cụ phát triển local.
-   Không cần triển khai HTTP server.
-   Giao tiếp trực tiếp giữa Host và tiến trình server.

**Hạn chế:**

-   Gắn với vòng đời tiến trình local do Host khởi chạy.
-   Không thuận tiện khi nhiều client từ máy khác cần truy cập chung một
    server.
-   Cần tránh ghi log thông thường vào stdout.

### 7.2. Streamable HTTP

Streamable HTTP là transport MCP sử dụng HTTP, cho phép client giao tiếp
với MCP Server qua endpoint mạng; server có thể trả response thông
thường hoặc sử dụng streaming khi phù hợp.

**Phù hợp khi:**

-   MCP Server chạy trên máy chủ hoặc môi trường cloud.
-   Nhiều client cần kết nối tới một server từ xa.
-   Cần triển khai tập trung, quản lý truy cập và vận hành độc lập với
    Host.
-   Cần tích hợp MCP Server vào hệ thống backend/service.

**Ưu điểm:**

-   Hỗ trợ mô hình client-server qua mạng.
-   Dễ triển khai tập trung và tích hợp vào hạ tầng backend.
-   Có thể áp dụng cơ chế xác thực, phân quyền, TLS và monitoring ở lớp
    HTTP/hạ tầng.

**Hạn chế:**

-   Cần vận hành endpoint HTTP, cấu hình mạng và bảo mật.
-   Phải xử lý xác thực, phân quyền, timeout và các vấn đề vận hành phù
    hợp.
-   Phức tạp hơn `stdio` đối với một server local đơn giản.

### 7.3. Bảng so sánh

  -----------------------------------------------------------------------
  Tiêu chí                stdio                   Streamable HTTP
  ----------------------- ----------------------- -----------------------
  Kênh giao tiếp          stdin/stdout            HTTP

  Môi trường điển hình    Local                   Remote/server/cloud
                                                  hoặc local HTTP

  Khởi chạy server        Host thường khởi chạy   Server thường chạy độc
                          subprocess              lập

  Nhiều client từ xa      Không phải lựa chọn phù Phù hợp
                          hợp                     

  Cấu hình mạng           Không cần mở HTTP port  Cần endpoint/network

  Bảo mật                 Chủ yếu dựa vào quyền   Có thể triển khai TLS,
                          chạy process và môi     authentication,
                          trường local            authorization

  Use case                MCP tool cá nhân/local  MCP service dùng chung
                          development             qua mạng
  -----------------------------------------------------------------------

**Lựa chọn cho bài này:** Dùng `stdio` vì issue server là project demo
local, được Claude Desktop khởi chạy trực tiếp. Nếu chuyển thành dịch vụ
issue dùng chung cho nhiều người hoặc nhiều Host, có thể cân nhắc
Streamable HTTP.

## 8. Kết quả và giới hạn

### 8.1. Kết quả mong đợi

Sau khi hoàn thành, project có:

-   Một MCP Server tên `issue-mcp-server`.
-   Hai Tools: `search_issues`, `get_issue`.
-   Hai Resources: `issue://issues`, `issue://issues/{key}`.
-   Một Prompt: `investigate_issue`.
-   Kết nối được từ Claude Desktop qua `stdio`.
-   Client gọi được tool và nhận kết quả issue.

### 8.2. Giới hạn của demo

-   Dữ liệu issue là mock, không kết nối Jira/GitHub API thật.
-   Chưa có authentication/authorization riêng.
-   Chưa có pagination, sorting hoặc xử lý rate limit.
-   Chưa có unit test tự động.
-   Chưa có logging/monitoring production.

### 8.3. Hướng phát triển

-   Thay mock data bằng Jira REST API hoặc GitHub Issues API.
-   Thêm phân trang và bộ lọc theo project, assignee, priority.
-   Bổ sung authentication và phân quyền theo người dùng.
-   Thêm unit test cho logic tìm kiếm.
-   Chuyển sang Streamable HTTP nếu cần triển khai server tập trung.

## 9. Checklist tự kiểm trước khi nộp

-   [ ] Giải thích được Host là gì.
-   [ ] Giải thích được MCP Client là gì và nằm ở đâu trong kiến trúc.
-   [ ] Giải thích được MCP Server cung cấp capability như thế nào.
-   [ ] Phân biệt được Tools, Resources và Prompts.
-   [ ] Giải thích được khi nào dùng `stdio`.
-   [ ] Giải thích được khi nào dùng Streamable HTTP.
-   [ ] Chạy được MCP Server.
-   [ ] Kết nối được server từ Claude Desktop hoặc MCP Client tương
    thích.
-   [ ] Gọi thành công `search_issues`.
-   [ ] Gọi thành công `get_issue`.
-   [ ] Có ảnh hoặc video ghi lại client gọi server thành công.
-   [ ] Đã push source code lên Git repository.

## 10. Thông tin nộp bài

> Điền các thông tin thật sau khi hoàn tất việc tạo repository và chạy
> demo. Không để placeholder khi nộp.

-   **Git repository:** `[Dán URL repository tại đây]`
-   **Client sử dụng:**
    `Claude Desktop / MCP Inspector / [Tên client khác]`
-   **Transport:** `stdio`
-   **Bằng chứng demo:** `[Đính kèm ảnh hoặc URL video tại đây]`
-   **Tool đã demo thành công:** `search_issues`, `get_issue`
-   **Ghi chú:** `Dữ liệu issue trong phiên bản demo là mock data.`
