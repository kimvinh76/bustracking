# 🛠️ School Bus Tracking — Hồ sơ Kỹ thuật (Hướng IT Support / Helpdesk & Triển khai)

> ⬅️ Quay lại [README chính](../README.md) | 📊 Xem bản [Hồ sơ Nghiệp vụ (Business Analyst)](./README_BA.md)

Tài liệu này tổng hợp **cách truy cập hệ thống**, **hướng dẫn cài đặt & chạy cục bộ (Docker / Local)**, cùng **vai trò hỗ trợ kỹ thuật, triển khai hạ tầng và xử lý sự cố (Troubleshooting)** của **Trương Kim Vinh** trong dự án **School Bus Tracking System**.

---

## 🌐 1. Cách vào dự án (Demo Online)

| Khu vực | Đường dẫn truy cập | Ghi chú |
|---|---|---|
| **Ứng dụng Web (Frontend)** | [https://bustracking-pied.vercel.app](https://bustracking-pied.vercel.app) | Giao diện đăng nhập dùng chung cho Admin, Tài xế và Phụ huynh |
| **Backend API & WebSocket** | [https://bustracking-w7as.onrender.com](https://bustracking-w7as.onrender.com) | Node.js + Express + Socket.IO (Render) |
| **Giám sát dịch vụ (Health Check)** | [https://bustracking-w7as.onrender.com/api/health](https://bustracking-w7as.onrender.com/api/health) | Kiểm tra trạng thái kết nối MySQL (TiDB Cloud) và Redis |

### 🔑 Tài khoản Demo mặc định
| Vai trò | Tên đăng nhập | Mật khẩu | Ghi chú |
|---|---|---|---|
| **Admin** | `admin` | `admin123` | Điều phối tuyến, lịch trình, tài khoản, theo dõi Live Map & sự cố |
| **Tài xế (Driver)** | `driver1` | `driver123` | Có thêm `driver2`, `driver3` |
| **Phụ huynh (Parent)** | `pa1` | `parent123` | Có từ `pa1` đến `pa10` (hỗ trợ theo dõi nhiều con) |

> ⚠️ **Lưu ý vận hành:** Backend chạy trên **Render Free Tier** (tự ngủ sau ~15 phút không truy cập). Lần mở đầu tiên có thể mất 30–50 giây để khởi động lại (cold start).

---

## ⚙️ 2. Cách cài đặt & chạy dự án cục bộ (Local Setup)

### Bước 1: Clone mã nguồn
```bash
git clone https://github.com/kimvinh76/bustracking.git
cd bustracking
```

### Cách 1: Chạy nhanh toàn bộ bằng Docker Compose (Khuyên dùng)
Yêu cầu máy đã cài **Docker Desktop**:
```bash
docker compose up --build
```
- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:5000`
- **MySQL 8 (Docker):** Mở cổng **`3308`** (tránh xung đột cổng `3306` trên máy cá nhân) và tự động nạp dữ liệu từ [`database/cloud_init.sql`](../database/cloud_init.sql).
- *Reset lại toàn bộ DB Docker mới nhất:* `docker compose down -v && docker compose up --build`

### Cách 2: Chạy thủ công (Không cần Docker)
**1. Backend:**
```bash
cd backend
cp .env.example .env
npm install
npm run dev
```
Cấu hình các biến chính trong `backend/.env`:
```env
PORT=5000
DB_HOST=localhost
DB_PORT=3308
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=school_bus_db
DB_SSL=false              # Đặt true nếu trỏ lên TiDB Cloud (cổng 4000)
JWT_SECRET=your_jwt_secret
FRONTEND_URL=http://localhost:5173
REDIS_URL=                # Không bắt buộc — để trống sẽ tự fallback sang RAM
```

**2. Frontend (mở terminal mới):**
```bash
cd frontend
cp .env.example .env      # Mặc định tự gọi http://localhost:5000 khi chạy local
npm install
npm run dev
```
> ✅ Web chạy tại `http://localhost:5173`, API chạy tại `http://localhost:5000`.

---

## 👤 3. Vai trò đã làm (Góc độ IT Support / Helpdesk & Triển khai)

Phụ trách **triển khai hệ thống lên Cloud & Docker**, **quản trị cơ sở dữ liệu**, **chẩn đoán log & xử lý sự cố vận hành thực tế (Troubleshooting)**, và đảm bảo trải nghiệm ổn định cho cả 3 nhóm người dùng cuối.

### 🔧 Triển khai hạ tầng & Quản trị môi trường (Deployment & Docker)
- Triển khai đồng bộ kiến trúc đa dịch vụ: **Frontend (Vercel)**, **Backend REST API + Socket.IO (Render)**, **Database (TiDB Cloud – MySQL 8 compatible)** và **State Cache (Upstash Redis)**.
- Đóng gói chạy 1 lệnh qua **Docker Compose** (đổi cổng MySQL `3306` → `3308` tránh trùng dịch vụ cục bộ), đồng thời gom toàn bộ cấu trúc bảng & dữ liệu tọa độ GPS thực tế tại TP.HCM về 1 script duy nhất (`database/cloud_init.sql`) dùng chung cho cả Local Docker và TiDB Cloud.
- Xây dựng endpoint giám sát sức khỏe dịch vụ `/api/health` kiểm tra đồng thời kết nối Database và Redis, kèm cơ chế fallback sang RAM nếu Redis không khả dụng.

### 🩺 Chẩn đoán & Xử lý sự cố thực tế (Incident Troubleshooting)
- **Lỗi mạng / DNS bản đồ tại Việt Nam:** Phát hiện trình duyệt không phân giải được `tile.openstreetmap.org`; chuyển mặc định sang lớp **Google Maps đường phố tiếng Việt** kèm cơ chế fallback tự động.
- **Lỗi cấu hình Cloud (CORS, TLS, SPA Routing):** Xử lý lỗi `404` khi reload trang con trên Vercel (`vercel.json`), chuẩn hóa CORS whitelist cho preview/production domain và tự động bật TLS (`rediss://`) cho kết nối Upstash Redis.
- **Lỗi phiên đăng nhập & Múi giờ:** Nâng thời hạn JWT từ `1h` lên `12h`, xử lý tự động điều hướng về trang đăng nhập khi token hết hạn (`401/403`); đồng bộ múi giờ Việt Nam (`+07:00`) ở cả kết nối MySQL và lịch sử GPS (`bus_locations`).
- **Lỗi ổn định Realtime & Mô phỏng chuyến:**
  - Chặn race condition / rò rỉ `setInterval` khi tài xế bấm đúp **Bắt đầu chuyến**; sửa lỗi khôi phục checkpoint từ Redis (`pending_stop_indices`) và dọn dẹp simulation mồ côi.
  - Sửa lỗi bản đồ Live của Admin bị nhấp nháy & reset mỗi 10 giây do polling làm đổi tham chiếu object; tách cảnh báo tức thời (`incidentAlert`, `studentPickupAlert`) khỏi trạng thái GPS lặp.
  - Chuyển OSRM routing sang HTTPS kèm `timeout: 6000ms` và fallback đường thẳng để không treo server khi OSRM phản hồi chậm.

### 🛡️ Hỗ trợ người dùng & Kiểm tra ổn định (User Support & Verification)
- Hoàn thiện phân quyền tài khoản (`requireRole('admin')` + `ProtectedRoute`), xử lý trả mã lỗi `400/409` rõ ràng khi trùng lịch tài xế/xe hoặc trùng biển số/mã xe thay vì lỗi `500`.
- Xác minh chất lượng trước bàn giao bằng ESLint/Vite build (`0` lỗi) và bộ kiểm thử tự động Jest (3 suites, 14 tests) cho CORS, Redis URL, tính khoảng cách tuyến và múi giờ Việt Nam.

---

## 🛠️ Công cụ kỹ thuật sử dụng
- **Triển khai & Hạ tầng:** Docker Compose, Vercel, Render, TiDB Cloud (MySQL 8), Upstash Redis
- **Chẩn đoán & Kiểm thử:** Chrome DevTools (Network / Console), Postman, DBeaver, Jest, ESLint, Git/GitHub
