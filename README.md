# VNPay Python Integration Demo

Ứng dụng web demo tích hợp cổng thanh toán **VNPay Sandbox (API v2.1.0)** được xây dựng bằng **Django**, **MySQL 8.0**, **Docker Compose** và **Cloudflare Tunnel** (hỗ trợ nhận webhook **IPN** trực tiếp trên môi trường local).

Dự án đồng thời cung cấp thư viện độc lập [`vnpay_lib.py`](src/vnpay_lib.py) (chỉ sử dụng Python Standard Library) cùng ví dụ controller mẫu [`vnpay_controller.py`](src/vnpay_controller.py) dành cho **FastAPI**, giúp dễ dàng tái sử dụng trong các dự án Python hoặc kiến trúc Microservices.

---

## Mục lục

- [Tính năng chính](#tính-năng-chính)
- [Kiến trúc và luồng thanh toán](#kiến-trúc-và-luồng-thanh-toán)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Cài đặt và cấu hình môi trường](#cài-đặt-và-cấu-hình-môi-trường)
- [Khởi chạy ứng dụng](#khởi-chạy-ứng-dụng)
- [Cấu hình IPN với Cloudflare Tunnel](#cấu-hình-ipn-với-cloudflare-tunnel)
- [Danh sách Endpoints](#danh-sách-endpoints)
- [Cơ sở dữ liệu (Schema)](#cơ-sở-dữ-liệu-schema)
- [Sử dụng thư viện `vnpay_lib.py` độc lập](#sử-dụng-thư-viện-vnpay_libpy-độc-lập)
- [Kiểm thử (Testing)](#kiểm-thử-testing)
- [Quản trị Docker và MySQL](#quản-trị-docker-và-mysql)
- [Xử lý sự cố thường gặp](#xử-lý-sự-cố-thường-gặp)

---

## Tính năng chính

- **Dashboard tổng quan (`/`)**: Hiển thị thống kê tổng số giao dịch, số đơn đang chờ, thành công, thất bại, tổng số tiền thanh toán thành công và danh sách giao dịch gần đây trực tiếp từ MySQL.
- **Quản lý lịch sử giao dịch (`/transactions`)**: Hỗ trợ tìm kiếm theo mã đơn hàng, mã giao dịch VNPay hoặc nội dung thanh toán; lọc theo trạng thái (`pending`, `succeeded`, `failed`) và phân trang.
- **Tạo giao dịch thanh toán (`/payment`)**: Lưu đơn hàng mới ở trạng thái `pending`, sinh URL thanh toán chuẩn VNPay v2.1.0 kèm chữ ký `HMAC-SHA512` và chuyển hướng người dùng sang cổng thanh toán VNPay.
- **Xử lý IPN Server-to-Server (`/payment_ipn`)**:
  - Xác thực chữ ký `vnp_SecureHash` bằng `hmac.compare_digest` (chống timing attack).
  - Đối chiếu mã merchant (`vnp_TmnCode`), mã đơn hàng (`vnp_TxnRef`) và số tiền (`vnp_Amount == amount * 100`).
  - Đảm bảo tính **Idempotency** (không cập nhật lại đơn hàng đã xác nhận trước đó, trả về `RspCode: "02"`).
  - Trả về JSON đúng chuẩn VNPay (`RspCode`, `Message`).
- **Trang kết quả thanh toán (`/payment_return`)**:
  - Chỉ đọc trạng thái giao dịch từ cơ sở dữ liệu (không tin cậy trực tiếp tham số trên URL trình duyệt để cập nhật DB).
  - Tự động chuyển hướng về URL gọn sạch chứa `order_id` (ẩn tham số ký nhạy cảm).
  - Nếu đơn hàng vẫn đang `pending` (chưa kịp nhận IPN), giao diện tự động tải lại mỗi **3 giây** (tối đa **40 lần**) để đồng bộ trạng thái.
- **Tra cứu giao dịch & Hoàn tiền (`/query`, `/refund`)**: Tạo và ký payload API `querydr` và `refund` theo đúng thứ tự trường phân cách bởi ký tự `|` chuẩn VNPay.
- **Thư viện độc lập (`vnpay_lib.py`) & FastAPI Controller mẫu (`vnpay_controller.py`)**: Tách biệt hoàn toàn logic ký/xác thực VNPay khỏi framework web.

---

## Kiến trúc và luồng thanh toán

Ứng dụng tuân thủ nguyên tắc bảo mật khuyến nghị của VNPay: **IPN (Server-to-Server)** là nguồn duy nhất cập nhật trạng thái đơn hàng trong cơ sở dữ liệu, còn **Return URL** chỉ dùng để hiển thị kết quả đã lưu trong DB cho người dùng.

```mermaid
sequenceDiagram
    actor User as Người dùng
    participant App as Django Web App
    participant DB as MySQL 8.0
    participant Tunnel as Cloudflare Tunnel
    participant VNPay as Cổng thanh toán VNPay

    User->>App: POST /payment (tạo đơn hàng)
    App->>DB: Lưu PaymentTransaction (status = pending)
    App-->>User: Redirect tới VNPay Payment URL (HMAC-SHA512)
    User->>VNPay: Thực hiện thanh toán trên VNPay

    par Thông báo kết quả Server-to-Server (IPN)
        VNPay->>Tunnel: GET /payment_ipn?vnp_...
        Tunnel->>App: Chuyển tiếp request tới web:8000/payment_ipn
        App->>App: Xác thực chữ ký, TMN Code, số tiền, idempotency
        App->>DB: Cập nhật status = succeeded / failed
        App-->>VNPay: JSON {"RspCode": "00", "Message": "Confirm Success"}
    and Chuyển hướng trình duyệt (Return URL)
        VNPay-->>User: Redirect về /payment_return?vnp_...
        User->>App: GET /payment_return?vnp_...
        App-->>User: Redirect về /payment_return?order_id=...
        User->>App: GET /payment_return?order_id=...
        App->>DB: Đọc trạng thái giao dịch
        App-->>User: Hiển thị kết quả (tự polling mỗi 3s nếu còn pending)
    end
```

---

## Công nghệ sử dụng

| Thành phần | Công nghệ / Phiên bản |
| --- | --- |
| Ngôn ngữ | Python 3.10 |
| Web Framework | Django 3.2.4 |
| Cơ sở dữ liệu | MySQL 8.0 (`mysqlclient==2.2.7`) |
| HTTP Client | `requests==2.32.3` |
| Containerization | Docker, Docker Compose |
| Public IPN Tunnel | Cloudflare Tunnel (`cloudflare/cloudflared:latest`) |
| Giao diện | Django Templates, Bootstrap CSS, Custom CSS (`app.css`) |
| Ví dụ Microservice | FastAPI + Pydantic (`src/vnpay_controller.py`) |

---

## Cấu trúc thư mục

```text
vnpay_python/
├── README.md                              # Tài liệu hướng dẫn chi tiết dự án
├── Slide.pptx                             # Slide thuyết trình dự án
└── src/
    ├── Dockerfile                         # Image Python 3.10-slim, cài libmysqlclient và chạy migrate + runserver
    ├── docker-compose.yml                 # Định nghĩa các service: db (MySQL), web (Django), cloudflared (profile tunnel)
    ├── env.example                        # File mẫu các biến môi trường
    ├── requirements.txt                   # Danh sách thư viện Python phụ thuộc
    ├── manage.py                          # Django CLI entrypoint
    ├── README.md                          # Bản sao tài liệu hướng dẫn trong thư mục src
    ├── vnpay_lib.py                       # Thư viện VNPay độc lập (chỉ dùng Python stdlib)
    ├── vnpay_controller.py                # Ví dụ tích hợp vnpay_lib.py với FastAPI
    ├── static/                            # File tĩnh (CSS, JS, favicon)
    │   └── css/
    │       ├── app.css
    │       ├── bootstrap.min.css
    │       └── jumbotron-narrow.css
    ├── templates/                         # Giao diện HTML (Django Templates)
    │   ├── base_layout.html               # Layout khung chung & thanh điều hướng
    │   ├── index.html                     # Dashboard tổng quan
    │   ├── transactions.html              # Danh sách, tìm kiếm & lọc giao dịch
    │   ├── payment.html                   # Form tạo yêu cầu thanh toán
    │   ├── payment_return.html            # Trang hiển thị kết quả & polling IPN
    │   ├── summary.html                   # Trang tóm tắt đơn hàng
    │   ├── query.html                     # Form tra cứu giao dịch VNPay (querydr)
    │   └── refund.html                    # Form hoàn tiền VNPay (refund)
    └── vnpay_python/                      # Package cấu hình và ứng dụng Django chính
        ├── settings.py                    # Cấu hình Django, MySQL, VNPay từ biến môi trường
        ├── urls.py                        # Định tuyến URL
        ├── models.py                      # Model PaymentTransaction
        ├── forms.py                       # Form xác thực dữ liệu thanh toán (PaymentForm)
        ├── vnpay.py                       # Wrapper tương thích gọi hàm từ vnpay_lib.py
        ├── wsgi.py                        # WSGI entrypoint
        ├── tests.py                       # Bộ kiểm thử tự động (Unit & Integration tests)
        ├── migrations/                    # Database migrations
        └── templatetags/
            └── currency.py                # Template filter định dạng tiền tệ VND (dấu chấm ngăn cách hàng nghìn)
```

---

## Yêu cầu hệ thống

1. **Tài khoản VNPay Sandbox Merchant**:
   - Đăng ký tại [https://sandbox.vnpayment.vn/devreg/](https://sandbox.vnpayment.vn/devreg/).
   - *Lưu ý*: Khi đăng ký, nhập URL bất kỳ chưa tồn tại trên hệ thống và nên dùng ký tự đặc biệt trong mật khẩu.
   - Sau khi đăng ký thành công, kiểm tra email để lấy **Terminal ID (`vnp_TmnCode`)** và **Secret Key (`vnp_HashSecret`)**.
2. **Docker Desktop**:
   - Đã cài đặt Docker Desktop và đảm bảo **Docker Engine** đang chạy.
3. **PowerShell / Terminal**:
   - Mở terminal tại thư mục `src/` (nơi chứa `docker-compose.yml` và `manage.py`).
4. **Python 3.10+** *(tùy chọn)*:
   - Dùng để sinh nhanh `DJANGO_SECRET_KEY` hoặc chạy lệnh/test trực tiếp trên máy host.

---

## Cài đặt và cấu hình môi trường

### Bước 1: Di chuyển vào thư mục `src`

```powershell
cd src
```

### Bước 2: Tạo file `.env` từ `env.example`

```powershell
Copy-Item env.example .env
```

### Bước 3: Điền giá trị cho các biến môi trường trong `.env`

Sinh chuỗi `DJANGO_SECRET_KEY` ngẫu nhiên bằng lệnh:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(50))"
```

Mở file `src/.env` và cập nhật các thông số theo bảng dưới đây:

| Biến môi trường | Bắt buộc | Giá trị mặc định | Mô tả |
| --- | :---: | --- | --- |
| `DJANGO_SECRET_KEY` | Có | `dev-only-change-me` | Khóa bí mật của Django (dán chuỗi vừa sinh ở trên). |
| `DJANGO_DEBUG` | Không | `1` | Chế độ debug (`1`/`true`/`yes` để bật; tắt thành `0` khi chạy production). |
| `DJANGO_ALLOWED_HOSTS` | Không | `localhost,127.0.0.1,web,.trycloudflare.com` | Danh sách host hợp lệ, ngăn cách bằng dấu phẩy. Khi `DJANGO_DEBUG=1`, `.trycloudflare.com` được tự động thêm. |
| `DB_ENGINE` | Không | `django.db.backends.mysql` | Database backend cho Django. |
| `DB_NAME` | Không | `vnpay` | Tên cơ sở dữ liệu MySQL. |
| `DB_USER` | Không | `vnpay` | Tên người dùng MySQL. |
| `DB_PASSWORD` | Có | `vnpay-dev-password` | Mật khẩu người dùng MySQL (tự đặt). |
| `DB_ROOT_PASSWORD` | Có | `root-dev-password` | Mật khẩu tài khoản `root` của MySQL (tự đặt). |
| `VNPAY_TMN_CODE` | Có | *(trống)* | Mã website / Terminal ID nhận từ email đăng ký VNPay Sandbox. |
| `VNPAY_HASH_SECRET_KEY` | Có | *(trống)* | Chuỗi bí mật tạo chữ ký `HMAC-SHA512` nhận từ email VNPay Sandbox. |
| `VNPAY_RETURN_URL` | Không | `http://localhost:8000/payment_return` | URL trình duyệt khách hàng quay về sau khi thanh toán. |
| `VNPAY_PAYMENT_URL` | Không | `https://sandbox.vnpayment.vn/paymentv2/vpcpay.html` | URL cổng thanh toán VNPay Sandbox. |
| `VNPAY_API_URL` | Không | `https://sandbox.vnpayment.vn/merchant_webapi/api/transaction` | URL API truy vấn (`querydr`) và hoàn tiền (`refund`) của VNPay Sandbox. |

> **Lưu ý bảo mật**: Không commit file `.env` lên Git (file đã được khai báo trong `src/.gitignore`).

---

## Khởi chạy ứng dụng

Tại thư mục `src/`, chạy lệnh sau để build image, khởi động MySQL, tự động chạy migration và khởi chạy Django server:

```powershell
docker compose up --build
```

*(Hoặc thêm `-d` để chạy ngầm: `docker compose up --build -d`)*

Khi thấy dòng log:

```text
Starting development server at http://0.0.0.0:8000/
```

Mở trình duyệt và truy cập: **http://localhost:8000**

---

## Cấu hình IPN với Cloudflare Tunnel

Vì máy chủ VNPay cần gọi trực tiếp từ Internet tới endpoint `/payment_ipn` của ứng dụng đang chạy ở local, dự án đã cấu hình sẵn service `cloudflared` (thuộc profile `tunnel` trong `docker-compose.yml`).

1. **Khởi động kèm Cloudflare Tunnel** (tại thư mục `src/`):

   ```powershell
   docker compose --profile tunnel up --build -d
   ```

2. **Lấy tên miền HTTPS do Cloudflare Tunnel cấp**:

   ```powershell
   docker compose logs -f cloudflared
   ```

   Tìm dòng log chứa URL HTTPS có dạng:

   ```text
   https://<ten-ngau-nhien>.trycloudflare.com
   ```

   *(Nhấn `Ctrl + C` để thoát chế độ xem log).*

3. **Đăng ký IPN URL trên cổng quản trị VNPay Sandbox**:
   - Đăng nhập tại [VNPAYGW SIT Testing](https://sandbox.vnpayment.vn/vnpaygw-sit-testing/user/login) bằng tài khoản merchant đã tạo.
   - Vào mục **Cấu hình IPN URL** và nhập:

     ```text
     https://<ten-ngau-nhien>.trycloudflare.com/payment_ipn
     ```

   - Lưu cấu hình. Từ lúc này, mỗi khi bạn thanh toán thử nghiệm trên VNPay, VNPay sẽ tự động gửi IPN về ứng dụng và cập nhật trạng thái giao dịch vào MySQL.

> **Lưu ý**: Cloudflare Quick Tunnel sinh một hostname ngẫu nhiên mới mỗi khi container `cloudflared` khởi động lại. Nếu bạn restart container, hãy kiểm tra lại log và cập nhật IPN URL mới trên cổng VNPay.

---

## Danh sách Endpoints

### 1. Ứng dụng Django (`src/vnpay_python/urls.py`)

| Đường dẫn | Phương thức | Tên route | Mô tả |
| --- | --- | --- | --- |
| `/` | `GET` | `index` | Trang Dashboard tổng quan thống kê & giao dịch gần đây. |
| `/transactions` | `GET` | `transactions` | Danh sách toàn bộ giao dịch, hỗ trợ tìm kiếm (`?q=...`), lọc (`?status=...`) và phân trang (`?page=...`). |
| `/payment` | `GET`, `POST` | `payment` | Hiển thị form tạo thanh toán và chuyển hướng sang VNPay. |
| `/payment_ipn` | `GET` | `payment_ipn` | Webhook IPN nhận kết quả Server-to-Server từ VNPay và cập nhật DB. |
| `/payment_return` | `GET` | `payment_return` | Trang người dùng quay về sau thanh toán; đọc trạng thái từ DB và tự polling khi còn `pending`. |
| `/summary` | `GET` | `summary` | Hiển thị trang tóm tắt trạng thái đơn hàng theo `order_id`. |
| `/query` | `GET`, `POST` | `query` | Tra cứu trạng thái giao dịch trực tiếp qua VNPay API (`querydr`). |
| `/refund` | `GET`, `POST` | `refund` | Gửi yêu cầu hoàn tiền qua VNPay API (`refund`). |
| `/admin/` | `GET`, `POST` | `admin` | Trang quản trị mặc định của Django. |

### 2. Ví dụ FastAPI Router (`src/vnpay_controller.py`)

| Đường dẫn | Phương thức | Mô tả |
| --- | --- | --- |
| `/api/vnpay/create-payment` | `POST` | Nhận `order_id`, `amount`, `order_info` và trả về JSON `{"payment_url": "..."}`. |
| `/api/vnpay/return` | `GET` | Xác thực chữ ký callback và trả JSON kết quả cho phía client. |
| `/api/vnpay/ipn` | `GET` | Xác thực chữ ký, số tiền, kiểm tra idempotency và trả JSON `RspCode` cho VNPay. |

---

## Cơ sở dữ liệu (Schema)

### Bảng `vnpay_python_paymenttransaction` (`PaymentTransaction`)

| Cột | Kiểu dữ liệu | Mô tả |
| --- | --- | --- |
| `id` | `AutoField` (PK) | Khóa chính tự tăng. |
| `order_id` | `VARCHAR(250)` (Unique) | Mã đơn hàng (`vnp_TxnRef`), duy nhất trong hệ thống. |
| `amount` | `BIGINT UNSIGNED` | Số tiền thanh toán tính theo đơn vị **VND** (chưa nhân 100). |
| `order_type` | `VARCHAR(20)` | Loại hàng hóa (`topup`, `billpayment`, `fashion`, `other`). |
| `order_desc` | `VARCHAR(100)` | Nội dung / mô tả đơn hàng. |
| `requested_bank_code` | `VARCHAR(20)` | Mã ngân hàng người dùng chọn khi tạo giao dịch (tùy chọn). |
| `status` | `VARCHAR(12)` | Trạng thái giao dịch: `pending` (Đang chờ), `succeeded` (Thành công), `failed` (Thất bại). |
| `response_code` | `VARCHAR(2)` | Mã phản hồi từ VNPay (`00` là thành công). |
| `transaction_no` | `VARCHAR(50)` | Mã giao dịch do VNPay cấp (`vnp_TransactionNo`). |
| `bank_code` | `VARCHAR(20)` | Mã ngân hàng thực tế thanh toán do VNPay trả về. |
| `card_type` | `VARCHAR(20)` | Loại thẻ/tài khoản sử dụng (ví dụ: `ATM`, `QRCODE`). |
| `pay_date` | `VARCHAR(14)` | Thời gian thanh toán từ VNPay (`yyyyMMddHHmmss`). |
| `created_at` | `DATETIME` | Thời điểm tạo bản ghi (tự động). |
| `updated_at` | `DATETIME` | Thời điểm cập nhật gần nhất (tự động). |

### Mã phản hồi IPN (`RspCode`) trả về cho VNPay

| `RspCode` | Ý nghĩa |
| :---: | --- |
| `00` | Xác nhận giao dịch thành công (`Confirm Success`). |
| `01` | Không tìm thấy đơn hàng trong hệ thống (`Order not found`). |
| `02` | Đơn hàng đã được xác nhận trước đó (`Order already confirmed` - Idempotency). |
| `04` | Số tiền không hợp lệ hoặc không khớp đơn hàng (`Invalid amount`). |
| `97` | Chữ ký bảo mật không hợp lệ (`Invalid signature`). |
| `99` | Lỗi không xác định / tham số thiếu hoặc sai định dạng. |

---

## Sử dụng thư viện `vnpay_lib.py` độc lập

File `src/vnpay_lib.py` không phụ thuộc vào Django hay bất kỳ thư viện bên thứ ba nào. Bạn có thể copy trực tiếp sang dịch vụ Python khác:

```python
from vnpay_lib import VNPayClient, VNPayCallbackError

client = VNPayClient(
    tmn_code="YOUR_TMN_CODE",
    hash_secret_key="YOUR_HASH_SECRET",
    payment_url="https://sandbox.vnpayment.vn/paymentv2/vpcpay.html",
)

# 1. Tạo URL thanh toán (amount tính bằng VND, thư viện tự nhân 100)
payment_url = client.create_payment_url(
    amount=50000,
    order_id="ORDER_20261207_01",
    order_info="Thanh toan don hang ORDER_20261207_01",
    return_url="https://your-domain.com/payment_return",
    ip_addr="127.0.0.1",
)

# 2. Xác thực callback (IPN / Return)
try:
    verified = client.verify_callback(
        query_params,
        expected_amount=50000,
        expected_order_id="ORDER_20261207_01",
    )
except VNPayCallbackError as exc:
    # exc.code: 'invalid_request' | 'invalid_signature' | 'wrong_merchant' | 'invalid_amount' | 'unknown_order'
    print(exc.code, exc)

# 3. Tạo & ký payload tra cứu (querydr) hoặc hoàn tiền (refund)
query_payload = client.build_query_request(
    request_id="req-001",
    order_id="ORDER_20261207_01",
    transaction_date="20261207120000",
    create_date="20261207120500",
    ip_addr="127.0.0.1",
)
```

---

## Kiểm thử (Testing)

Bộ kiểm thử nằm tại `src/vnpay_python/tests.py`, gồm 3 nhóm chính:

- **`VNPayLibraryTests`**: Kiểm thử tạo URL thanh toán, quy đổi VND, xác thực chữ ký callback, kiểm tra sai merchant/số tiền/mã đơn, và ký request API `querydr`/`refund`.
- **`PaymentCallbackTests`**: Kiểm thử luồng IPN hợp lệ, idempotency khi nhận trùng IPN, hành vi chỉ đọc DB của `payment_return`, từ chối chữ ký sai (`97`) hoặc sai số tiền (`04`), và định dạng tiền tệ.
- **`TransactionHistoryTests`**: Kiểm thử thống kê trên Dashboard, tìm kiếm/lọc/phân trang trên trang danh sách giao dịch.

Chạy toàn bộ test trong container Docker:

```powershell
docker compose exec web python manage.py test
```

---

## Quản trị Docker và MySQL

Chạy các lệnh dưới đây trong PowerShell tại thư mục `src/`:

### Quản lý Container & Logs

```powershell
# Xem trạng thái các container
docker compose ps

# Xem logs của ứng dụng Django
docker compose logs -f web

# Xem logs của MySQL
docker compose logs -f db

# Xem logs của Cloudflare Tunnel
docker compose logs -f cloudflared

# Chỉ dừng riêng Cloudflare Tunnel
docker compose stop cloudflared

# Dừng toàn bộ hệ thống (giữ lại dữ liệu MySQL)
docker compose down

# Dừng toàn bộ và xóa sạch dữ liệu volume MySQL
docker compose down -v
```

### Truy cập và kiểm tra database MySQL

```powershell
docker compose exec db mysql -u vnpay -p
```

Khi MySQL hỏi `Enter password:`, nhập giá trị `DB_PASSWORD` trong file `.env`, sau đó chạy các truy vấn kiểm tra:

```sql
USE vnpay;
SHOW TABLES;
SELECT order_id, amount, status, response_code, transaction_no, created_at
FROM vnpay_python_paymenttransaction
ORDER BY created_at DESC;
```

---

## Xử lý sự cố thường gặp

1. **Giao dịch luôn ở trạng thái "Đang chờ VNPay xác nhận" sau khi thanh toán**:
   - Kiểm tra container `cloudflared` đã chạy chưa (`docker compose ps`).
   - Đảm bảo bạn đã cập nhật đúng URL `https://<ten-ngau-nhien>.trycloudflare.com/payment_ipn` mới nhất trên cổng VNPAYGW SIT Testing (Quick Tunnel sẽ đổi tên miền sau mỗi lần restart).
   - Kiểm tra `docker compose logs -f web` để xem request `/payment_ipn` đã tới server chưa và mã phản hồi trả về là gì.
2. **Lỗi `DisallowedHost` khi VNPay gọi IPN qua Cloudflare Tunnel**:
   - Đảm bảo `DJANGO_DEBUG=1` trong `.env` (khi đó `.trycloudflare.com` tự động được cho phép) hoặc bổ sung `.trycloudflare.com` vào biến `DJANGO_ALLOWED_HOSTS` rồi khởi động lại container `web`.
3. **IPN trả về `RspCode: "97"` (Sai chữ ký)**:
   - Kiểm tra lại `VNPAY_TMN_CODE` và `VNPAY_HASH_SECRET_KEY` trong `src/.env`, đảm bảo không bị dư khoảng trắng hoặc ký tự xuống dòng.
4. **Lỗi kết nối MySQL khi khởi động**:
   - `docker-compose.yml` đã cấu hình `healthcheck` cho `db`, nhưng nếu đổi `DB_PASSWORD` sau khi volume `mysql_data` đã được tạo trước đó, mật khẩu cũ vẫn được giữ trong volume. Chạy `docker compose down -v` rồi `docker compose up --build` để khởi tạo lại database với mật khẩu mới.
