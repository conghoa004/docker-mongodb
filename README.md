# Docker MongoDB & Compass Web

Cấu hình Docker Compose triển khai **MongoDB 8.0** kèm **Compass Web** (`haohanyang/compass-web`, phiên bản web cộng đồng mang giao diện tương tự MongoDB Compass) cho môi trường phát triển cục bộ (local development), sử dụng persistent volume để lưu trữ dữ liệu và chỉ bind cổng về `127.0.0.1` nhằm đảm bảo an toàn.

> **Lưu ý:** `haohanyang/compass-web` là image cộng đồng (không chính thức từ MongoDB Inc.). Nếu muốn dùng công cụ chính thức của hãng, bạn có thể cài **MongoDB Compass (Desktop)** trên Windows/macOS/Linux và kết nối thẳng tới `127.0.0.1:27017`.

## Kiến trúc dịch vụ

| Service | Container | Image mặc định | Cổng Host (Localhost) | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| `mongodb` | `mongodb` | `mongo:${MONGO_VERSION:-8.0}` | `127.0.0.1:27017` | Cơ sở dữ liệu MongoDB có xác thực, healthcheck (`mongosh`) và `stop_grace_period: 1m` |
| `compass-web` | `compass-web` | `haohanyang/compass-web:${COMPASS_WEB_VERSION:-0.5.2}` | `127.0.0.1:8081` | Giao diện web giống MongoDB Compass (bật sẵn Mongo Shell, sửa kết nối, Basic Auth), tự đợi `mongodb` healthy trước khi chạy |

- **Network**: `mongodb_network` (`bridge`)
- **Volumes**:
  - `mongodb_data` mount vào `/data/db` để lưu trữ dữ liệu MongoDB.
  - `mongodb_config` mount vào `/data/configdb` để lưu trữ cấu hình nội bộ của MongoDB.

## Cấu trúc thư mục

```text
docker-mongodb/
├── .env.example        # Mẫu biến môi trường (commit lên Git)
├── .env                # Biến môi trường thực tế (đã ignore trong .gitignore)
├── .gitignore          # Loại trừ .env, .env.*, data/, dump/, *.archive, *.gz, *.log
├── docker-compose.yml  # Định nghĩa các service, network và volume
└── README.md           # Tài liệu hướng dẫn triển khai
```

## Yêu cầu hệ thống

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/macOS) hoặc Docker Engine + Docker Compose v2 (Linux).
- CPU hỗ trợ AVX (yêu cầu phần cứng của MongoDB 5.0+ trên kiến trúc x86_64).
- Cổng `27017` và `8081` trên máy host chưa bị tiến trình khác chiếm dụng (hoặc đổi trong `.env`).

---

## Hướng dẫn triển khai

### Bước 1: Tạo file cấu hình `.env`

Sao chép file mẫu `.env.example` thành `.env` (nếu chưa có):

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
```

**Linux / macOS (Bash):**
```bash
cp .env.example .env
```

### Bước 2: Cập nhật biến môi trường trong `.env`

Mở file `.env` và đổi mật khẩu mặc định (`CHANGE_ME_MONGO_PASSWORD`, `CHANGE_ME_COMPASS_PASSWORD`) trước khi khởi chạy lần đầu:

```env
# MongoDB Configuration
MONGO_VERSION=8.0
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=CHANGE_ME_MONGO_PASSWORD
MONGO_INITDB_DATABASE=app_db

# Port Configuration
MONGO_PORT=27017
COMPASS_WEB_PORT=8081

# Compass Web UI (Unofficial Web Port)
COMPASS_WEB_VERSION=0.5.2
COMPASS_WEB_USERNAME=admin
COMPASS_WEB_PASSWORD=CHANGE_ME_COMPASS_PASSWORD

# Timezone
TZ=Asia/Ho_Chi_Minh
```

#### Bảng tham số môi trường

| Biến | Mặc định trong `docker-compose.yml` | Mô tả |
| :--- | :--- | :--- |
| `MONGO_VERSION` | `8.0` | Tag phiên bản image `mongo` |
| `MONGO_INITDB_ROOT_USERNAME` | `admin` | Tên tài khoản root được tạo ở lần khởi tạo đầu tiên (trong DB `admin`) |
| `MONGO_INITDB_ROOT_PASSWORD` | *(bắt buộc)* | Mật khẩu tài khoản root MongoDB |
| `MONGO_INITDB_DATABASE` | `app_db` | Tên database mặc định được tham chiếu khi khởi tạo |
| `MONGO_PORT` | `27017` | Cổng MongoDB mở trên `127.0.0.1` của máy host |
| `COMPASS_WEB_PORT` | `8081` | Cổng giao diện Compass Web mở trên `127.0.0.1` của máy host (ánh xạ tới cổng `8080` trong container để tránh trùng `8080` của phpMyAdmin) |
| `COMPASS_WEB_VERSION` | `0.5.2` | Tag phiên bản cố định của image `haohanyang/compass-web` |
| `COMPASS_WEB_USERNAME` | `admin` | Tên đăng nhập Basic Auth của giao diện Compass Web |
| `COMPASS_WEB_PASSWORD` | *(bắt buộc)* | Mật khẩu Basic Auth của giao diện Compass Web |
| `TZ` | `Asia/Ho_Chi_Minh` | Múi giờ của container |

### Bước 3: Khởi chạy dịch vụ

Kiểm tra cú pháp cấu hình và khởi chạy ở chế độ nền:

```bash
docker compose config --quiet
docker compose up -d
```

*(Nếu trước đó bạn từng chạy `mongo-express`, hãy thêm cờ `--remove-orphans` ở lần chạy đầu: `docker compose up -d --remove-orphans`.)*

### Bước 4: Kiểm tra trạng thái triển khai

```bash
docker compose ps
```

Kết quả đạt yêu cầu khi container `mongodb` hiển thị trạng thái `Up ... (healthy)` và `compass-web` hiển thị `Up`:

```text
NAME          IMAGE                              STATUS                    PORTS
mongodb       mongo:8.0                          Up ... (healthy)          127.0.0.1:27017->27017/tcp
compass-web   haohanyang/compass-web:0.5.2       Up ...                    127.0.0.1:8081->8080/tcp
```

Xem log nếu cần theo dõi quá trình khởi tạo:

```bash
docker compose logs -f
```

---

## Thông tin kết nối

### 1. Kết nối MongoDB từ ứng dụng / MongoDB Compass Desktop

- **Từ máy host**:
  - Host: `127.0.0.1` (hoặc `localhost`)
  - Port: `27017` (hoặc `MONGO_PORT`)
  - Authentication Database: `admin`
  - Connection URI mẫu:
    ```text
    mongodb://<MONGO_INITDB_ROOT_USERNAME>:<MONGO_INITDB_ROOT_PASSWORD>@127.0.0.1:27017/<MONGO_INITDB_DATABASE>?authSource=admin
    ```
- **Từ container khác trong cùng network `mongodb_network`**:
  - Host: `mongodb`
  - Port: `27017`
  - Connection URI mẫu:
    ```text
    mongodb://<MONGO_INITDB_ROOT_USERNAME>:<MONGO_INITDB_ROOT_PASSWORD>@mongodb:27017/<MONGO_INITDB_DATABASE>?authSource=admin
    ```

> Lưu ý: Tài khoản root được tạo trong database `admin`, nên luôn kèm `?authSource=admin` trong chuỗi kết nối. Ngoài ra, MongoDB chỉ thực sự tạo database khi có ít nhất 1 collection/document được chèn vào.

### 2. Sử dụng Compass Web

Truy cập trình duyệt tại `http://127.0.0.1:8081` (hoặc cổng `COMPASS_WEB_PORT`), đăng nhập bằng `COMPASS_WEB_USERNAME` và `COMPASS_WEB_PASSWORD` trong `.env`. Kết nối tới `mongodb:27017` đã được cấu hình sẵn qua `CW_MONGO_URI`.

---

## Các lệnh vận hành thường dùng

### Dừng và khởi động lại

```bash
# Dừng container (giữ nguyên dữ liệu trong volume)
docker compose stop

# Khởi động lại container đã dừng
docker compose start

# Dừng và gỡ container + network (vẫn giữ volume dữ liệu)
docker compose down

# Áp dụng lại cấu hình sau khi sửa docker-compose.yml hoặc .env
docker compose up -d
```

### Truy cập `mongosh` CLI trực tiếp trong container

```bash
docker exec -it mongodb mongosh -u <MONGO_INITDB_ROOT_USERNAME> -p <MONGO_INITDB_ROOT_PASSWORD> --authenticationDatabase admin
```

Một số lệnh kiểm tra nhanh trong `mongosh`:

```javascript
show dbs
db.adminCommand({ ping: 1 })
```

### Sao lưu (Backup) và Khôi phục (Restore)

> Lưu ý: Các file `*.archive`, `*.gz` và thư mục `dump/` đã được khai báo trong `.gitignore`.

**Backup toàn bộ hoặc một database ra file archive:**
```bash
docker exec mongodb mongodump --username <MONGO_INITDB_ROOT_USERNAME> --password <MONGO_INITDB_ROOT_PASSWORD> --authenticationDatabase admin --archive=/tmp/backup.archive --gzip
docker cp mongodb:/tmp/backup.archive ./backup.archive.gz
```

**Restore từ file archive:**
```bash
docker cp ./backup.archive.gz mongodb:/tmp/backup.archive
docker exec mongodb mongorestore --username <MONGO_INITDB_ROOT_USERNAME> --password <MONGO_INITDB_ROOT_PASSWORD> --authenticationDatabase admin --archive=/tmp/backup.archive --gzip
```

### Xóa sạch dữ liệu để khởi tạo lại từ đầu

> **Cảnh báo:** Lệnh dưới đây sẽ xóa vĩnh viễn cả hai volume `mongodb_data` và `mongodb_config`.

```bash
docker compose down -v
```

---

## Lưu ý & Xử lý sự cố

1. **Đổi `MONGO_INITDB_ROOT_USERNAME` hoặc `MONGO_INITDB_ROOT_PASSWORD` trong `.env` không có tác dụng:**
   MongoDB chỉ đọc các biến `MONGO_INITDB_*` khi volume `mongodb_data` còn trống ở lần khởi tạo đầu tiên. Nếu đã chạy trước đó, hãy đổi mật khẩu bằng `db.changeUserPassword(...)` trong `mongosh` hoặc chạy `docker compose down -v` rồi `docker compose up -d` nếu không cần giữ dữ liệu cũ.
2. **Lỗi `Authentication failed` hoặc Compass Web không tự kết nối được:**
   Kiểm tra lại `MONGO_INITDB_ROOT_PASSWORD` trong `.env` — nếu mật khẩu chứa ký tự đặc biệt (`@`, `:`, `/`, `#`, `%`), cần URL-encode khi đưa vào `CW_MONGO_URI`.
3. **Xung đột cổng `27017` hoặc `8081`:**
   Nếu máy host đã có MongoDB hoặc dịch vụ khác dùng cổng `8081`, hãy đổi `MONGO_PORT` / `COMPASS_WEB_PORT` trong `.env` rồi chạy lại `docker compose up -d`.
4. **Không truy cập được từ máy khác trong mạng LAN:**
   File `docker-compose.yml` chủ động bind `127.0.0.1` để bảo mật. Chỉ bỏ `127.0.0.1:` nếu bạn thực sự cần mở truy cập ra ngoài và đã cấu hình tường lửa cùng mật khẩu đủ mạnh.
