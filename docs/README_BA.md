# 📊 School Bus Tracking — Hồ sơ Nghiệp vụ (Hướng Business Analyst)

> ⬅️ Quay lại [README chính](../README.md) | 🛠️ Xem bản [Hồ sơ Kỹ thuật (IT Support / Helpdesk)](./README_IT_SUPPORT.md)

Tài liệu này tổng hợp **cách truy cập hệ thống**, **hướng dẫn chạy cục bộ**, cùng **vai trò phân tích nghiệp vụ (RBAC, Business Rules, State Transition, Database Modeling & UAT)** của **Trương Kim Vinh** trong dự án **School Bus Tracking System**.

---

## 🌐 1. Cách vào dự án (Demo Online)

| Phân hệ | Đường dẫn truy cập | Đối tượng sử dụng |
|---|---|---|
| **Cổng ứng dụng (Admin / Driver / Parent)** | [https://bustracking-pied.vercel.app](https://bustracking-pied.vercel.app) | Điều hướng tự động theo vai trò sau khi đăng nhập |
| **Backend API & WebSocket** | [https://bustracking-w7as.onrender.com](https://bustracking-w7as.onrender.com) | Dịch vụ nghiệp vụ & đồng bộ trạng thái chuyến realtime |
| **Health Check** | [https://bustracking-w7as.onrender.com/api/health](https://bustracking-w7as.onrender.com/api/health) | Kiểm tra trạng thái hoạt động hệ thống |

### 🔑 Tài khoản trải nghiệm theo 3 vai trò
- **Admin (Điều phối):** `admin` / `admin123`
- **Tài xế (Driver):** `driver1` / `driver123` *(hoặc `driver2`, `driver3`)*
- **Phụ huynh (Parent):** `pa1` / `parent123` *(từ `pa1` đến `pa10`)*

> ⚠️ **Lưu ý:** Server chạy trên Render Free Tier — lần mở đầu tiên sau thời gian nghỉ có thể mất 30–50 giây để khởi động lại.

---

## ⚙️ 2. Cách cài đặt & chạy dự án cục bộ (Local Setup)

### Bước 1: Tải mã nguồn
```bash
git clone https://github.com/kimvinh76/bustracking.git
cd bustracking
```

### Cách 1: Chạy bằng Docker Compose (1 lệnh)
```bash
docker compose up --build
```
- Web: `http://localhost:5173` · API: `http://localhost:5000` · MySQL Docker cổng `3308` (tự nạp [`database/cloud_init.sql`](../database/cloud_init.sql)).

### Cách 2: Chạy thủ công Backend & Frontend
```bash
# Terminal 1 — Backend
cd backend
cp .env.example .env   # cấu hình DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME, JWT_SECRET
npm install && npm run dev

# Terminal 2 — Frontend
cd frontend
cp .env.example .env
npm install && npm run dev
```

---

## 👤 3. Vai trò đã làm (Góc độ Business Analyst)

Phụ trách **phân tích nghiệp vụ vận hành xe buýt học đường**, mô hình hóa phân quyền cho 3 nhóm người dùng, định nghĩa các quy tắc nghiệp vụ & ràng buộc dữ liệu (Business Rules & Constraints), thiết kế lược đồ cơ sở dữ liệu và kiểm thử nghiệm thu (UAT).

### 👥 1. Mô hình Phân quyền 3 Đối tượng (RBAC & Personas)
- **Admin (Điều phối vận hành):** Quản lý danh mục nền (Xe buýt, Tài xế, Học sinh, Phụ huynh, Trạm dừng, Tài khoản), thiết kế tuyến đường trực quan (**Route Builder**), lập lịch chạy đa ca (Sáng / Chiều), theo dõi bản đồ Live, tiếp nhận sự cố và phát lại lịch sử hành trình (**History Playback**).
- **Tài xế (Vận hành chuyến):** Xem lịch phân công theo ca/ngày, kiểm tra sức chứa xe và danh sách học sinh từng trạm, điều khiển vòng đời chuyến (`Bắt đầu` → `Dừng tại trạm` → `Tiếp tục` → `Kết thúc`), điểm danh **Đã đón / Vắng mặt** và gửi cảnh báo sự cố kèm vị trí GPS.
- **Phụ huynh (Giám sát con em):** Hỗ trợ phụ huynh có **1 hoặc nhiều con** (chuyển đổi xem riêng lịch trình từng bé), theo dõi xe trực tuyến trên bản đồ, xem timeline từng trạm (làm nổi trạm đón/trả của bé) và nhận thông báo lên xe / vắng mặt / sự cố theo thời gian thực.

### 🗺️ 2. Quy tắc Tuyến đường, Điểm đón & Ràng buộc Học sinh (Business Rules)
- **Chuẩn hóa thứ tự điểm dừng (`route_stops`):** Tự động chuẩn hóa thứ tự `0` (điểm xuất phát), `1..n-2` (các trạm trung gian), `99` (điểm kết thúc); đo quãng đường & ước tính thời gian từng chặng qua OSRM (tự fallback công thức Haversine nếu OSRM gián đoạn).
- **Bảo vệ toàn vẹn danh mục trạm:** Chặn xóa trạm dừng (`409 Conflict`) nếu trạm đang được gán trong bất kỳ tuyến đường (`route_stops`) hoặc đăng ký đưa đón của học sinh (`student_route_subscriptions`).
- **Đăng ký đa ca & Chống xung đột lịch trình:**
  - Mỗi học sinh đăng ký tuyến và điểm đón/trả riêng cho **ca Sáng** và **ca Chiều**; hệ thống tự động đếm `student_count` thực tế cho lịch trình thay vì nhập tay và đối chiếu theo sức chứa thật (`buses.capacity`).
  - Ràng buộc chống xếp trùng **Tài xế** hoặc **Xe buýt** trong cùng `(ngày, ca)` (`409 Conflict`), đồng thời bảo toàn `status` và `actual_end_time` khi cập nhật lịch.

### 🔄 3. Vòng đời Chuyến đi, Điểm danh & Luồng Cảnh báo Sự cố (State Transition & Edge Cases)
- **Đồng bộ trạng thái trạm xuyên suốt 3 vai trò:** Định nghĩa chuẩn 4 trạng thái chuyến (`not_started` → `in_progress` ↔ `paused` → `completed`) và 4 trạng thái trạm (`Đã qua`, `Đang dừng tại trạm`, `Đang tới`, `Chưa tới`) dùng chung một logic duy nhất giữa Driver, Parent và Admin để loại bỏ sai lệch hiển thị.
- **Quy tắc Điểm danh & Phục hồi trạng thái:** Cho phép tài xế linh hoạt đánh dấu/đổi trạng thái **Đã đón / Vắng mặt / Chờ đón** trong suốt chuyến đang chạy; tự động khôi phục trạng thái điểm danh từ server khi tài xế tải lại trang (F5) và cung cấp nút **Tiếp tục tuyến** cho ca đang `in_progress`.
- **Luồng Cảnh báo Sự cố (Incident Escalation):** Tài xế báo cáo sự cố kèm mức độ (`low` / `medium` / `high` / `critical`) và tọa độ → hệ thống tự động đối chiếu `route_id` từ ca đang chạy → phát cảnh báo tức thời qua WebSocket đến Admin và đúng Phụ huynh có con trên tuyến đó (phân tách màu sắc & loại thông báo riêng cho Đón / Vắng / Sự cố).

### 🗄️ 4. Thiết kế Cơ sở dữ liệu & Kiểm thử Nghiệm thu (Database Modeling & UAT)
- **Lược đồ dữ liệu chuẩn hóa (13 bảng cốt lõi):** `users`, `buses`, `classes`, `parents`, `stops`, `routes`, `drivers`, `students`, `route_stops`, `schedules`, `incidents`, `bus_locations`, `student_route_subscriptions` (đóng gói nhất quán trong `database/cloud_init.sql` với dữ liệu tọa độ thật tại TP.HCM).
- **Kiểm thử nghiệm thu (UAT):** Đối chiếu tiêu chí chấp nhận (Acceptance Criteria) trên toàn bộ luồng đầu–cuối Admin → Driver → Parent; xác minh qua bộ test tự động Jest (14 test cases) và kiểm tra thực tế trên môi trường Cloud trước khi phát hành.
