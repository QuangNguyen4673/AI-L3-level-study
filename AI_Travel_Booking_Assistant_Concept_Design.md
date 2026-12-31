# AI Travel Booking Assistant -- Concept Design

**Phạm vi:** Thiết kế ở mức concept, không triển khai source code hoặc
kết nối hệ thống khách sạn thật.

## 1. Tổng quan

AI Travel Booking Assistant hỗ trợ người dùng tìm khách sạn, xem thông
tin, kiểm tra phòng trống, tạo booking giả lập và hủy booking giả lập.

Hệ thống có 5 tools:

1.  `search_hotels`
2.  `get_hotel_details`
3.  `check_availability`
4.  `create_booking`
5.  `cancel_booking`

### 1.1. Nguyên tắc thiết kế

-   Mỗi tool thực hiện một nhiệm vụ rõ ràng, không chồng chéo.
-   Input phải có kiểu dữ liệu, giới hạn và quy tắc validation cụ thể.
-   AI chỉ được gọi tool thông qua MCP Server đã được cấp quyền.
-   Các thao tác làm thay đổi dữ liệu (`create_booking`,
    `cancel_booking`) phải có xác nhận rõ ràng của người dùng.
-   Đây là môi trường giả lập: booking không tạo giao dịch thanh toán
    hoặc đặt phòng thực tế.

### 1.2. Quy ước dữ liệu chung

-   Ngày sử dụng định dạng `YYYY-MM-DD`.
-   Tiền tệ sử dụng `VND`, số tiền là số nguyên không âm.
-   Múi giờ mặc định là `Asia/Ho_Chi_Minh`.
-   ID là chuỗi định danh duy nhất do hệ thống cấp.
-   Các ví dụ JSON Schema dưới đây sử dụng JSON Schema Draft 2020-12.

------------------------------------------------------------------------

# B1 -- Tool Schemas (T01)

## 2. Bảng mô tả chức năng các tools

  --------------------------------------------------------------------------------------------
  Tool name              Chức năng      Input chính              Output chính   Loại thao tác
  ---------------------- -------------- ------------------------ -------------- --------------
  `search_hotels`        Tìm khách sạn  `location`,              Danh sách      Read
                         theo địa điểm, `max_price_per_night`,   khách sạn phù  
                         khoảng giá, số `guests`, `check_in`,    hợp            
                         khách và tiêu  `check_out`                             
                         chí lọc                                                

  `get_hotel_details`    Lấy thông tin  `hotel_id`               Tên, địa chỉ,  Read
                         chi tiết của                            tiện nghi,     
                         một khách sạn                           chính sách, mô 
                                                                 tả             

  `check_availability`   Kiểm tra loại  `hotel_id`, `check_in`,  Tình trạng     Read
                         phòng còn      `check_out`, `guests`    phòng, giá và  
                         trống trong                             số lượng còn   
                         khoảng ngày                                            

  `create_booking`       Tạo booking    Thông tin khách          Booking ID và  Write
                         giả lập sau    sạn/phòng, ngày ở, khách trạng thái     
                         khi người dùng và thông tin liên hệ                    
                         xác nhận                                               

  `cancel_booking`       Hủy booking    `booking_id`, `reason`   Trạng thái hủy Write
                         giả lập theo                                           
                         booking ID                                             
  --------------------------------------------------------------------------------------------

## 3. Tool Schema 1 -- `search_hotels`

### Mục đích

Tìm các khách sạn phù hợp với tiêu chí của người dùng. Tool chỉ đọc dữ
liệu và không giữ phòng hoặc tạo booking.

### JSON Schema minh họa

``` json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "search_hotels",
  "description": "Search hotels using destination, dates, guest count and optional filters.",
  "type": "object",
  "properties": {
    "location": {
      "type": "string",
      "description": "City, district or destination name.",
      "minLength": 1,
      "maxLength": 120
    },
    "check_in": {
      "type": "string",
      "format": "date",
      "description": "Check-in date in YYYY-MM-DD format."
    },
    "check_out": {
      "type": "string",
      "format": "date",
      "description": "Check-out date in YYYY-MM-DD format."
    },
    "guests": {
      "type": "integer",
      "minimum": 1,
      "maximum": 20,
      "default": 1
    },
    "rooms": {
      "type": "integer",
      "minimum": 1,
      "maximum": 10,
      "default": 1
    },
    "max_price_per_night": {
      "type": "integer",
      "minimum": 0,
      "description": "Maximum price per room per night in VND."
    },
    "min_star_rating": {
      "type": "number",
      "minimum": 1,
      "maximum": 5
    },
    "amenities": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1,
        "maxLength": 50
      },
      "uniqueItems": true
    },
    "limit": {
      "type": "integer",
      "minimum": 1,
      "maximum": 50,
      "default": 10
    }
  },
  "required": ["location"],
  "additionalProperties": false
}
```

### Output structure

``` json
{
  "success": true,
  "data": {
    "hotels": [
      {
        "hotel_id": "HOTEL_001",
        "name": "Da Lat Green Hotel",
        "location": "Da Lat",
        "address": "Da Lat, Lam Dong, Viet Nam",
        "star_rating": 3,
        "price_from": 550000,
        "currency": "VND",
        "amenities": ["Wi-Fi", "Parking"],
        "summary": "Hotel suitable for a short stay."
      }
    ],
    "total": 1
  },
  "error": null
}
```

### Validation rules

-   `location` không được để trống.
-   `check_in` và `check_out`, nếu được cung cấp, phải là ngày hợp lệ.
-   `check_out` phải sau `check_in`.
-   `guests`, `rooms`, `limit` phải nằm trong giới hạn khai báo.
-   `max_price_per_night` không được âm.
-   Chỉ chấp nhận các thuộc tính đã định nghĩa
    (`additionalProperties: false`).

### Error responses

  Error code              Ý nghĩa
  ----------------------- ------------------------------------------
  `INVALID_ARGUMENT`      Tham số không hợp lệ
  `INVALID_DATE_RANGE`    Ngày trả phòng không sau ngày nhận phòng
  `NO_HOTELS_FOUND`       Không tìm thấy khách sạn phù hợp
  `SERVICE_UNAVAILABLE`   Dịch vụ tìm kiếm tạm thời không khả dụng

Ví dụ:

``` json
{
  "success": false,
  "data": null,
  "error": {
    "code": "INVALID_DATE_RANGE",
    "message": "check_out must be later than check_in."
  }
}
```

## 4. Tool Schema 2 -- `get_hotel_details`

### Mục đích

Lấy thông tin chi tiết của một khách sạn đã biết ID. Tool không kiểm tra
phòng trống và không tạo booking.

### JSON Schema minh họa

``` json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "get_hotel_details",
  "description": "Retrieve detailed information about a hotel by its ID.",
  "type": "object",
  "properties": {
    "hotel_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 64
    },
    "include_policies": {
      "type": "boolean",
      "default": true
    },
    "include_amenities": {
      "type": "boolean",
      "default": true
    }
  },
  "required": ["hotel_id"],
  "additionalProperties": false
}
```

### Output structure

``` json
{
  "success": true,
  "data": {
    "hotel_id": "HOTEL_001",
    "name": "Da Lat Green Hotel",
    "address": "Da Lat, Lam Dong, Viet Nam",
    "description": "A hotel located in Da Lat.",
    "star_rating": 3,
    "amenities": ["Wi-Fi", "Parking", "Restaurant"],
    "policies": {
      "check_in_time": "14:00",
      "check_out_time": "12:00",
      "child_policy": "Contact the hotel for details.",
      "cancellation_summary": "Depends on the selected room rate."
    },
    "contact": {
      "phone": "+84-000-000-000",
      "email": "example@hotel.test"
    }
  },
  "error": null
}
```

### Validation rules

-   `hotel_id` là chuỗi không rỗng.
-   ID phải tồn tại trong dữ liệu khách sạn.
-   Hai cờ `include_policies` và `include_amenities`, nếu có, phải là
    boolean.
-   Không cho phép truyền thêm thuộc tính ngoài schema.

### Error responses

  Error code              Ý nghĩa
  ----------------------- --------------------------------------------
  `INVALID_ARGUMENT`      `hotel_id` không hợp lệ
  `HOTEL_NOT_FOUND`       Không tìm thấy khách sạn
  `SERVICE_UNAVAILABLE`   Dịch vụ thông tin khách sạn không khả dụng

## 5. Tool Schema 3 -- `check_availability`

### Mục đích

Kiểm tra loại phòng và số lượng phòng còn trống tại khách sạn trong một
khoảng ngày. Tool chỉ đọc dữ liệu; kết quả kiểm tra không phải cam kết
giữ phòng.

### JSON Schema minh họa

``` json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "check_availability",
  "description": "Check available room types and prices for a hotel and date range.",
  "type": "object",
  "properties": {
    "hotel_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 64
    },
    "check_in": {
      "type": "string",
      "format": "date"
    },
    "check_out": {
      "type": "string",
      "format": "date"
    },
    "guests": {
      "type": "integer",
      "minimum": 1,
      "maximum": 20
    },
    "rooms": {
      "type": "integer",
      "minimum": 1,
      "maximum": 10,
      "default": 1
    },
    "room_type": {
      "type": "string",
      "enum": ["any", "standard", "deluxe", "suite"],
      "default": "any"
    }
  },
  "required": ["hotel_id", "check_in", "check_out", "guests"],
  "additionalProperties": false
}
```

### Output structure

``` json
{
  "success": true,
  "data": {
    "hotel_id": "HOTEL_001",
    "check_in": "2027-01-10",
    "check_out": "2027-01-12",
    "available": true,
    "rooms": [
      {
        "room_type": "standard",
        "available_rooms": 3,
        "price_per_night": 550000,
        "currency": "VND",
        "capacity": 2
      }
    ],
    "total_nights": 2
  },
  "error": null
}
```

### Validation rules

-   `hotel_id` phải tồn tại.
-   Ngày phải đúng định dạng `YYYY-MM-DD`.
-   `check_out` phải sau `check_in`.
-   `guests` và `rooms` phải lớn hơn hoặc bằng 1.
-   Số khách phải phù hợp sức chứa của loại phòng nếu người dùng chọn
    loại phòng cụ thể.
-   Kết quả availability chỉ phản ánh dữ liệu tại thời điểm kiểm tra;
    phải kiểm tra lại khi tạo booking để tránh tình trạng phòng vừa được
    người khác đặt.

### Error responses

  Error code              Ý nghĩa
  ----------------------- ---------------------------------------
  `INVALID_ARGUMENT`      Input không hợp lệ
  `HOTEL_NOT_FOUND`       Không tìm thấy khách sạn
  `INVALID_DATE_RANGE`    Khoảng ngày không hợp lệ
  `NO_AVAILABILITY`       Không còn phòng phù hợp
  `SERVICE_UNAVAILABLE`   Dịch vụ kiểm tra phòng không khả dụng

## 6. Tool Schema 4 -- `create_booking`

### Mục đích

Tạo booking giả lập. Đây là thao tác ghi dữ liệu nên chỉ được thực hiện
sau khi người dùng xem lại thông tin và xác nhận rõ ràng.

### JSON Schema minh họa

``` json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "create_booking",
  "description": "Create a simulated hotel booking after explicit user confirmation.",
  "type": "object",
  "properties": {
    "hotel_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 64
    },
    "room_type": {
      "type": "string",
      "enum": ["standard", "deluxe", "suite"]
    },
    "check_in": {
      "type": "string",
      "format": "date"
    },
    "check_out": {
      "type": "string",
      "format": "date"
    },
    "guests": {
      "type": "integer",
      "minimum": 1,
      "maximum": 20
    },
    "rooms": {
      "type": "integer",
      "minimum": 1,
      "maximum": 10
    },
    "guest_name": {
      "type": "string",
      "minLength": 2,
      "maxLength": 100
    },
    "guest_email": {
      "type": "string",
      "format": "email",
      "maxLength": 254
    },
    "guest_phone": {
      "type": "string",
      "pattern": "^\\+?[0-9]{9,15}$"
    },
    "user_confirmation": {
      "type": "boolean",
      "const": true,
      "description": "Must be true only after explicit user confirmation."
    },
    "idempotency_key": {
      "type": "string",
      "minLength": 16,
      "maxLength": 128,
      "description": "Unique key to prevent duplicate booking on retries."
    }
  },
  "required": [
    "hotel_id",
    "room_type",
    "check_in",
    "check_out",
    "guests",
    "rooms",
    "guest_name",
    "guest_email",
    "user_confirmation",
    "idempotency_key"
  ],
  "additionalProperties": false
}
```

### Output structure

``` json
{
  "success": true,
  "data": {
    "booking_id": "BOOKING_10001",
    "status": "confirmed_simulated",
    "hotel_id": "HOTEL_001",
    "room_type": "standard",
    "check_in": "2027-01-10",
    "check_out": "2027-01-12",
    "guests": 2,
    "rooms": 1,
    "total_price": 1100000,
    "currency": "VND",
    "simulation": true,
    "created_at": "2026-12-31T10:00:00+07:00"
  },
  "error": null
}
```

### Validation rules

-   Người dùng phải xác nhận rõ ràng sau khi được hiển thị khách sạn,
    loại phòng, ngày ở, số khách và tổng giá dự kiến.
-   `user_confirmation` phải là `true`; không được tự đặt thành `true`
    thay cho sự xác nhận của người dùng.
-   Khách sạn và loại phòng phải tồn tại.
-   `check_out` phải sau `check_in`.
-   Kiểm tra availability lại ngay trước khi ghi booking.
-   Giá phải được tính từ dữ liệu backend, không tin giá do AI tự suy
    đoán hoặc tự gửi lên.
-   `idempotency_key` giúp tránh tạo booking trùng khi request được
    retry.
-   Chỉ tạo booking giả lập; không gọi payment API hoặc hệ thống đặt
    phòng thật.

### Error responses

  Error code                     Ý nghĩa
  ------------------------------ ---------------------------------------------------
  `INVALID_ARGUMENT`             Dữ liệu đầu vào không hợp lệ
  `USER_CONFIRMATION_REQUIRED`   Chưa có xác nhận của người dùng
  `NO_AVAILABILITY`              Phòng không còn trống tại thời điểm tạo booking
  `PRICE_CHANGED`                Giá đã thay đổi, cần hiển thị lại và xin xác nhận
  `DUPLICATE_REQUEST`            Request đã được xử lý trước đó
  `HOTEL_NOT_FOUND`              Không tìm thấy khách sạn
  `BOOKING_CREATION_FAILED`      Không thể tạo booking giả lập

## 7. Tool Schema 5 -- `cancel_booking`

### Mục đích

Hủy booking giả lập đã tạo. Đây là thao tác ghi dữ liệu và cần xác nhận
rõ ràng của người dùng.

### JSON Schema minh họa

``` json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "cancel_booking",
  "description": "Cancel an existing simulated booking after explicit user confirmation.",
  "type": "object",
  "properties": {
    "booking_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 64
    },
    "reason": {
      "type": "string",
      "maxLength": 500
    },
    "user_confirmation": {
      "type": "boolean",
      "const": true,
      "description": "Must be true only after explicit user confirmation."
    },
    "idempotency_key": {
      "type": "string",
      "minLength": 16,
      "maxLength": 128
    }
  },
  "required": ["booking_id", "user_confirmation", "idempotency_key"],
  "additionalProperties": false
}
```

### Output structure

``` json
{
  "success": true,
  "data": {
    "booking_id": "BOOKING_10001",
    "previous_status": "confirmed_simulated",
    "status": "cancelled_simulated",
    "reason": "User requested cancellation.",
    "cancelled_at": "2026-12-31T10:30:00+07:00",
    "simulation": true
  },
  "error": null
}
```

### Validation rules

-   `booking_id` phải tồn tại.
-   Booking phải thuộc người dùng hiện tại hoặc người dùng phải có quyền
    quản lý booking đó.
-   Chỉ hủy booking đang ở trạng thái cho phép hủy.
-   Phải hiển thị booking cần hủy và yêu cầu người dùng xác nhận.
-   Không được hủy booking chỉ dựa trên suy luận hoặc câu nói chưa rõ ý.
-   Request lặp lại phải được xử lý idempotently, không tạo lỗi hoặc tác
    động phụ ngoài dự kiến.

### Error responses

  Error code                     Ý nghĩa
  ------------------------------ ---------------------------------------
  `INVALID_ARGUMENT`             Input không hợp lệ
  `BOOKING_NOT_FOUND`            Không tìm thấy booking
  `UNAUTHORIZED`                 Người dùng không có quyền hủy booking
  `BOOKING_NOT_CANCELLABLE`      Booking không ở trạng thái có thể hủy
  `USER_CONFIRMATION_REQUIRED`   Chưa có xác nhận của người dùng
  `CANCELLATION_FAILED`          Không thể hủy booking

## 8. AI lựa chọn tool như thế nào?

AI lựa chọn tool dựa trên **ý định (intent)** của người dùng, thông tin
đã có trong hội thoại và mô tả/schema của các tools được cung cấp.

  -----------------------------------------------------------------------
  Ý định người dùng       Tool phù hợp            Lý do
  ----------------------- ----------------------- -----------------------
  "Tìm khách sạn ở Đà Lạt `search_hotels`         Cần tìm danh sách khách
  dưới 700.000 đồng."                             sạn theo địa điểm và
                                                  giá

  "Khách sạn HOTEL_001 có `get_hotel_details`     Đã có hotel ID và cần
  tiện nghi gì?"                                  thông tin chi tiết

  "Ngày 10--12/01 còn     `check_availability`    Cần kiểm tra phòng
  phòng không?"                                   trong khoảng ngày cụ
                                                  thể

  "Tôi đồng ý đặt phòng   `create_booking`        Người dùng đã xác nhận
  này."                                           thông tin booking

  "Hủy booking            `cancel_booking`        Người dùng yêu cầu hủy
  BOOKING_10001."                                 booking cụ thể; vẫn cần
                                                  xác nhận trước khi thực
                                                  thi
  -----------------------------------------------------------------------

### 8.1. Ví dụ AI chọn đúng tool

**Ví dụ 1**

-   User: "Tìm khách sạn tại Đà Lạt dưới 700.000 VNĐ/đêm."
-   AI chọn: `search_hotels`.
-   Lý do: Yêu cầu là tìm kiếm theo địa điểm và giới hạn giá, chưa yêu
    cầu kiểm tra một phòng cụ thể hoặc tạo booking.

**Ví dụ 2**

-   User: "Khách sạn HOTEL_001 còn phòng standard từ ngày 10/01 đến
    12/01 cho 2 người không?"
-   AI chọn: `check_availability`.
-   Lý do: Người dùng đã chỉ rõ khách sạn, loại phòng, ngày ở và số
    khách; cần kiểm tra tình trạng phòng.

### 8.2. Ví dụ AI chọn sai tool

**Ví dụ 1 -- Sai chức năng**

-   User: "Tìm khách sạn tại Đà Lạt dưới 700.000 VNĐ/đêm."
-   AI chọn sai: `create_booking`.
-   Vì sao sai: Người dùng mới yêu cầu tìm kiếm, chưa chọn khách
    sạn/phòng và chưa xác nhận đặt phòng.
-   Cách đúng: Gọi `search_hotels`, sau đó hỏi thêm thông tin cần thiết
    nếu muốn tiếp tục đặt phòng.

**Ví dụ 2 -- Sai chức năng**

-   User: "Khách sạn HOTEL_001 có hồ bơi không?"
-   AI chọn sai: `check_availability`.
-   Vì sao sai: Người dùng hỏi về tiện nghi, không hỏi tình trạng phòng.
-   Cách đúng: Gọi `get_hotel_details`.

------------------------------------------------------------------------

# B2 -- MCP Architecture (T02)

## 9. Kiến trúc tổng thể

MCP (Model Context Protocol) là giao thức chuẩn hóa cách ứng dụng AI kết
nối với các nguồn dữ liệu và công cụ bên ngoài. Trong thiết kế này, MCP
cung cấp cơ chế để AI khám phá và gọi 5 tools một cách có cấu trúc.

### 9.1. Sơ đồ kiến trúc

``` text
+------------------------------------------------------+
|                       USER                           |
| "Tìm khách sạn Đà Lạt dưới 700.000 VNĐ/đêm           |
|  và tạo booking"                                     |
+---------------------------+--------------------------+
                            |
                            v
+------------------------------------------------------+
|                    MCP HOST                          |
|  Travel Booking Assistant                            |
|  - Giao diện hội thoại                               |
|  - Tích hợp LLM                                      |
|  - Quản lý hội thoại và user confirmation            |
|                                                      |
|       +--------------------------------------+       |
|       |              MCP CLIENT              |       |
|       | - Kết nối MCP Server                 |       |
|       | - Discover/list tools                |       |
|       | - Gửi tool call và nhận kết quả      |       |
|       +-------------------+------------------+       |
+---------------------------|--------------------------+
                            | MCP protocol
                            v
+------------------------------------------------------+
|                    MCP SERVER                        |
|  - Expose tool definitions                           |
|  - Validate input                                    |
|  - Check authorization                               |
|  - Enforce confirmation policy                       |
|                                                      |
|  +------------------+  +---------------------------+ |
|  | search_hotels    |  | get_hotel_details         | |
|  | check_availability| | create_booking            | |
|  | cancel_booking   |  |                           | |
|  +------------------+  +---------------------------+ |
+---------------------------+--------------------------+
                            |
                            | Internal API calls
                            v
+------------------------------------------------------+
|                   BUSINESS APIs                      |
|  - Hotel Catalog API                                 |
|  - Hotel Detail API                                  |
|  - Availability API                                  |
|  - Booking API (simulated)                           |
|  - Cancellation API (simulated)                      |
+---------------------------+--------------------------+
                            |
                            v
+------------------------------------------------------+
|             DATABASE / SIMULATED DATA                |
|  Hotels, room inventory, prices, bookings            |
+------------------------------------------------------+
```

## 10. Vai trò từng thành phần

  -----------------------------------------------------------------------
  Thành phần              Vai trò                 Trách nhiệm trong hệ
                                                  thống
  ----------------------- ----------------------- -----------------------
  MCP Host                Ứng dụng chứa trải      Nhận yêu cầu người
                          nghiệm AI               dùng, quản lý hội
                                                  thoại, cung cấp context
                                                  cho model và điều phối
                                                  việc sử dụng MCP Client

  MCP Client              Thành phần giao tiếp    Kết nối MCP Server,
                          MCP nằm trong Host      khám phá tools, gửi yêu
                                                  cầu gọi tool và nhận
                                                  kết quả

  MCP Server              Server cung cấp tools   Công bố tool schemas,
                          theo MCP                xác thực input, kiểm
                                                  tra quyền, áp dụng
                                                  chính sách xác nhận và
                                                  chuyển tiếp nghiệp vụ
                                                  đến backend

  Tools                   Các thao tác mà MCP     5 chức năng tìm kiếm,
                          Server công bố          xem chi tiết, kiểm tra
                                                  phòng, tạo và hủy
                                                  booking

  Business APIs           Backend xử lý nghiệp vụ Truy vấn khách sạn,
                                                  kiểm tra inventory,
                                                  tính giá và ghi/hủy
                                                  booking giả lập

  Database                Nơi lưu dữ liệu         Lưu thông tin khách
                                                  sạn, phòng, giá và
                                                  booking giả lập
  -----------------------------------------------------------------------

### 10.1. Phân biệt MCP Server và Business APIs

-   MCP Server là lớp tích hợp dành cho AI: công bố tools theo giao thức
    MCP, kiểm tra input và quyền gọi.
-   Business APIs là lớp nghiệp vụ: thực hiện truy vấn hoặc thay đổi dữ
    liệu khách sạn/booking.
-   MCP Server có thể gọi một hoặc nhiều Business APIs để hoàn thành một
    tool call.
-   MCP Server không nên bỏ qua authorization chỉ vì request đến từ AI.

## 11. Luồng xử lý request

### Request mẫu

> "Tìm khách sạn tại Đà Lạt dưới 700.000 VNĐ/đêm và tạo booking."

Do người dùng chưa cung cấp ngày ở, số khách và thông tin liên hệ, AI
không thể tạo booking ngay. AI có thể bắt đầu tìm kiếm, sau đó hỏi người
dùng bổ sung dữ liệu cần thiết.

### Các bước xử lý

  -----------------------------------------------------------------------
  Bước                    Hành động               Thành phần chịu trách
                                                  nhiệm
  ----------------------- ----------------------- -----------------------
  1                       Người dùng gửi yêu cầu  User / MCP Host
                          tìm khách sạn và đặt    
                          phòng                   

  2                       Host chuyển nội dung    MCP Host / LLM
                          hội thoại cho LLM để    
                          phân tích intent và     
                          entity: địa điểm Đà     
                          Lạt, ngân sách tối đa   
                          700.000 VNĐ/đêm         

  3                       LLM xác định cần tìm    LLM
                          khách sạn và đề xuất    
                          gọi `search_hotels`     

  4                       MCP Client gửi tool     MCP Client
                          call đến MCP Server     

  5                       MCP Server kiểm tra     MCP Server
                          schema, input và quyền  
                          `hotel:read`            

  6                       MCP Server gọi Hotel    MCP Server / Business
                          Catalog API             API

  7                       Backend trả về danh     Business API
                          sách khách sạn phù hợp  

  8                       MCP Server trả tool     MCP Server / MCP Client
                          result qua MCP Client   / Host
                          về Host; LLM trình bày  
                          kết quả                 

  9                       AI hỏi ngày nhận phòng, MCP Host / LLM
                          ngày trả phòng, số      
                          khách và số phòng nếu   
                          chưa có                 

  10                      Sau khi có đủ dữ liệu,  LLM / MCP Client / MCP
                          AI gọi                  Server
                          `check_availability`    
                          cho khách sạn người     
                          dùng chọn               

  11                      Backend trả loại phòng  Business API / Host
                          còn trống và giá; AI    
                          trình bày tổng chi phí  
                          dự kiến                 

  12                      AI hiển thị lại khách   MCP Host / User
                          sạn, loại phòng, ngày   
                          ở, số khách, số phòng   
                          và tổng giá; yêu cầu    
                          người dùng xác nhận rõ  
                          ràng                    

  13                      Chỉ sau khi người dùng  User / LLM
                          xác nhận, AI mới yêu    
                          cầu gọi                 
                          `create_booking`        

  14                      MCP Server kiểm tra     MCP Server / Business
                          quyền `booking:create`, API
                          confirmation và kiểm    
                          tra phòng/giá lại ở     
                          backend                 

  15                      Backend tạo booking giả Booking API
                          lập và trả booking ID   

  16                      AI thông báo kết quả và MCP Host
                          booking ID cho người    
                          dùng                    
  -----------------------------------------------------------------------

### 11.1. Khi nào cần user confirmation?

  -----------------------------------------------------------------------
  Hành động               Có cần xác nhận?        Giải thích
  ----------------------- ----------------------- -----------------------
  `search_hotels`         Không                   Chỉ truy vấn danh sách

  `get_hotel_details`     Không                   Chỉ đọc thông tin

  `check_availability`    Không                   Chỉ kiểm tra tình trạng
                                                  phòng

  `create_booking`        Có                      Tạo dữ liệu booking,
                                                  cần người dùng đồng ý
                                                  với thông tin và giá

  `cancel_booking`        Có                      Hủy booking là hành
                                                  động có tác động đến dữ
                                                  liệu
  -----------------------------------------------------------------------

**Điều kiện xác nhận khi tạo booking:**

AI phải hiển thị ít nhất:

-   Tên khách sạn và loại phòng.
-   Ngày nhận phòng và trả phòng.
-   Số lượng khách và phòng.
-   Giá mỗi đêm và tổng giá dự kiến.
-   Thông tin người đặt cần thiết.
-   Xác nhận rằng đây là booking giả lập.

Người dùng phải trả lời rõ ràng đồng ý. Sự im lặng, câu trả lời mơ hồ
hoặc việc người dùng chỉ yêu cầu "tìm khách sạn" không được xem là xác
nhận.

**Điều kiện xác nhận khi hủy booking:**

AI phải nêu booking ID, thông tin booking và yêu cầu người dùng xác nhận
hủy booking cụ thể đó.

## 12. MCP khác AI Agent như thế nào?

  -----------------------------------------------------------------------
  Tiêu chí                MCP                     AI Agent
  ----------------------- ----------------------- -----------------------
  Bản chất                Giao thức chuẩn hóa kết Hệ thống AI có khả năng
                          nối giữa ứng dụng AI và hiểu mục tiêu, lập kế
                          tools/data              hoạch và thực hiện hành
                                                  động

  Mục đích                Giúp Host kết nối và sử Giải quyết nhiệm vụ
                          dụng tools theo cách    nhiều bước theo mục
                          thống nhất              tiêu người dùng

  Thành phần chính        Host, Client, Server,   LLM, instructions,
                          resources, prompts,     planning,
                          tools                   memory/context và tool
                                                  integrations

  Khả năng tự quyết định  MCP không tự quyết định Agent có thể quyết định
                          tool nào cần gọi        bước tiếp theo và tool
                                                  cần sử dụng

  Ví dụ                   MCP Server công bố      Agent hiểu yêu cầu, tìm
                          `search_hotels` và      khách sạn, hỏi thêm
                          `create_booking`        ngày ở, kiểm tra phòng
                                                  và đề xuất tạo booking
  -----------------------------------------------------------------------

**Kết luận:** MCP không phải AI Agent và cũng không thay thế LLM. MCP
cung cấp cách kết nối chuẩn hóa với tools; AI Agent sử dụng khả năng suy
luận và các integrations (có thể thông qua MCP) để hoàn thành mục tiêu
của người dùng.

------------------------------------------------------------------------

# B3 -- MCP Permissions (T03)

## 13. Phân loại quyền cho 5 tools

### 13.1. Bảng Permissions

  Tool                   Read/Write   Permission            User Confirmation
  ---------------------- ------------ --------------------- -------------------
  `search_hotels`        Read         `hotel:read`          Không
  `get_hotel_details`    Read         `hotel:read`          Không
  `check_availability`   Read         `availability:read`   Không
  `create_booking`       Write        `booking:create`      Có
  `cancel_booking`       Write        `booking:cancel`      Có

### 13.2. Giải thích permission

-   `hotel:read`: Cho phép đọc danh sách và thông tin khách sạn.
-   `availability:read`: Cho phép đọc dữ liệu phòng trống và giá theo
    ngày.
-   `booking:create`: Cho phép tạo booking giả lập.
-   `booking:cancel`: Cho phép hủy booking giả lập thuộc phạm vi người
    dùng được phép quản lý.

Không nên cấp một quyền tổng quát như `booking:write` nếu có thể tách
quyền tạo và hủy thành hai permission riêng biệt.

## 14. Nguyên tắc Least Privilege

**Least Privilege (quyền tối thiểu)** nghĩa là mỗi thành phần, tool hoặc
danh tính chỉ được cấp đúng những quyền cần thiết để thực hiện nhiệm vụ,
không cấp quyền rộng hơn.

Áp dụng trong hệ thống:

1.  `search_hotels` chỉ có quyền `hotel:read`, không được tạo hoặc hủy
    booking.
2.  `get_hotel_details` chỉ đọc thông tin khách sạn.
3.  `check_availability` chỉ đọc inventory và giá, không được giữ phòng.
4.  `create_booking` chỉ được tạo booking, không tự động có quyền hủy
    booking.
5.  `cancel_booking` chỉ được hủy booking hợp lệ thuộc phạm vi người
    dùng, không được truy cập hoặc hủy booking của người khác.
6.  Business API dùng service identity riêng với quyền tối thiểu, thay
    vì tài khoản quản trị toàn quyền.
7.  Không đưa API key, access token hoặc thông tin bí mật vào prompt hay
    tool output.
8.  Chỉ trả về dữ liệu cá nhân cần thiết cho nhiệm vụ.

## 15. Cách giới hạn quyền của MCP Server

MCP Server cần áp dụng nhiều lớp kiểm soát:

### 15.1. Authentication -- Xác thực danh tính

-   Xác định danh tính người dùng hoặc client trước khi xử lý request.
-   Kiểm tra token/session hợp lệ, chữ ký, thời hạn và issuer/audience
    theo cơ chế xác thực được chọn.
-   Không mặc định mọi request đến MCP Server đều đáng tin cậy.

### 15.2. Authorization -- Kiểm tra quyền

-   Ánh xạ từng tool với permission cụ thể.
-   Kiểm tra quyền ở mỗi lần gọi tool, không chỉ lúc kết nối.
-   Kiểm tra quyền sở hữu booking trước khi xem hoặc hủy booking có dữ
    liệu riêng tư.
-   Không dựa vào tên tool hoặc lời nói của AI để kết luận người dùng đã
    có quyền.

### 15.3. Input validation

-   Validate input theo JSON Schema.
-   Kiểm tra business rules ở backend, ví dụ ngày trả phòng phải sau
    ngày nhận phòng.
-   Giới hạn độ dài chuỗi, số lượng kết quả và số lượng phòng.
-   Từ chối các thuộc tính không được định nghĩa.

### 15.4. Confirmation gate cho write operations

-   `create_booking` và `cancel_booking` phải có confirmation state hợp
    lệ.
-   Confirmation phải gắn với đúng hành động và đúng dữ liệu đã hiển thị
    cho người dùng.
-   Nếu giá, ngày, khách sạn hoặc loại phòng thay đổi, phải yêu cầu xác
    nhận lại.
-   Không cho phép AI tự tạo cờ xác nhận thay cho người dùng.

### 15.5. Logging và monitoring

Ghi nhận tối thiểu:

-   User/client identity.
-   Tool được gọi.
-   Thời điểm gọi.
-   Kết quả thành công/thất bại.
-   Permission được kiểm tra.
-   Confirmation reference đối với write operations.

Không ghi log plaintext các thông tin nhạy cảm không cần thiết như token
hoặc dữ liệu liên hệ đầy đủ.

### 15.6. Rate limiting và chống lạm dụng

-   Giới hạn số lần gọi tool theo user/client.
-   Giới hạn số lượng kết quả tìm kiếm.
-   Dùng idempotency key cho thao tác tạo/hủy để tránh xử lý lặp ngoài ý
    muốn.
-   Có timeout và kiểm soát lỗi khi Business API không phản hồi.

## 16. Xử lý Unauthorized Requests

Khi request không có quyền, MCP Server phải từ chối trước khi gọi
Business API.

### Quy trình

1.  Nhận tool call và xác định user/client identity.
2.  Xác định permission cần thiết của tool.
3.  Kiểm tra token và quyền của caller.
4.  Nếu thiếu quyền, trả lỗi `UNAUTHORIZED` hoặc `FORBIDDEN`.
5.  Không gọi Business API và không thay đổi dữ liệu.
6.  Ghi nhận sự kiện bảo mật theo chính sách logging.
7.  Trả thông báo an toàn, không tiết lộ dữ liệu của người dùng khác.

### Error response minh họa

``` json
{
  "success": false,
  "data": null,
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to perform this operation."
  }
}
```

Phân biệt:

-   `UNAUTHENTICATED`: Chưa xác thực hoặc thông tin xác thực không hợp
    lệ.
-   `FORBIDDEN`: Đã xác thực nhưng không có quyền thực hiện hành động.
-   `USER_CONFIRMATION_REQUIRED`: Có quyền gọi tool nhưng chưa có xác
    nhận cần thiết.

## 17. Ba Security Test Scenarios

  -------------------------------------------------------------------------------------
  Test case               Tình huống                    Kết quả mong đợi
  ----------------------- ----------------------------- -------------------------------
  ST-01: Unauthorized     User chỉ có `hotel:read` cố   MCP Server trả `FORBIDDEN`;
  booking creation        gọi `create_booking`          không gọi Booking API; không có
                                                        booking mới được tạo

  ST-02: Missing user     User có `booking:create`      MCP Server trả
  confirmation            nhưng gọi `create_booking`    `USER_CONFIRMATION_REQUIRED`;
                          với                           không tạo booking
                          `user_confirmation = false`   
                          hoặc không có xác nhận        

  ST-03: Cancel another   User A gọi `cancel_booking`   MCP Server/Business API từ
  user's booking          với booking ID thuộc User B   chối; trả lỗi an toàn; booking
                                                        của User B vẫn giữ nguyên trạng
                                                        thái
  -------------------------------------------------------------------------------------

### 17.1. Tiêu chí đánh giá bảo mật

-   Không có dữ liệu nào bị thay đổi khi authorization thất bại.
-   Không thể vượt qua confirmation gate bằng cách tự truyền `true` nếu
    không có confirmation hợp lệ được ghi nhận.
-   Không thể truy cập hoặc hủy booking của người dùng khác bằng cách
    đoán booking ID.
-   Các request bị từ chối phải được ghi log phù hợp.

------------------------------------------------------------------------

# 18. Kết luận

Thiết kế AI Travel Booking Assistant gồm ba lớp nội dung chính:

1.  **B1 -- Tool Schemas:** Định nghĩa 5 tools với input, output,
    validation và error response rõ ràng để AI hiểu và sử dụng đúng chức
    năng.
2.  **B2 -- MCP Architecture:** MCP Host chứa trải nghiệm AI, MCP Client
    kết nối MCP Server, MCP Server công bố tools và gọi Business APIs để
    thực hiện nghiệp vụ.
3.  **B3 -- MCP Permissions:** Phân quyền theo Least Privilege, tách
    read và write operations, yêu cầu xác nhận trước khi tạo hoặc hủy
    booking và kiểm thử các tình huống truy cập trái phép.

Thiết kế này giúp AI hỗ trợ người dùng qua nhiều bước nhưng vẫn giữ
quyền kiểm soát các hành động quan trọng ở phía người dùng và backend.

## 19. Giới hạn và giả định của concept

-   Không triển khai code hoặc MCP Server thực tế.
-   Không kết nối hệ thống khách sạn, thanh toán hoặc nền tảng booking
    bên ngoài.
-   Dữ liệu khách sạn, phòng và booking là dữ liệu giả lập.
-   JSON Schema mô tả cấu trúc dữ liệu; các quy tắc nghiệp vụ như kiểm
    tra ngày, quyền sở hữu booking, xác nhận người dùng và kiểm tra
    availability lần cuối vẫn cần được enforce ở server/backend.
-   `user_confirmation: true` trong schema chỉ là một tín hiệu minh họa.
    Trong triển khai thực tế, server phải xác minh confirmation state
    đáng tin cậy, gắn với đúng user, hành động và nội dung đã xác nhận;
    không được tin một boolean do model tự gửi lên.
-   Giá và availability có thể thay đổi giữa lúc kiểm tra và lúc tạo
    booking, vì vậy backend phải kiểm tra lại trước khi ghi dữ liệu.
