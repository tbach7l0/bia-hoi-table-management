# Hệ Thống Thông Tin Quản Lý Phục Vụ Bàn Tại Nhà Hàng Bia Hơi

> **Đề tài:** Phân tích, thiết kế và xây dựng hệ thống thông tin quản lý phục vụ bàn tại một nhà hàng bia hơi.

---

## 1. Giới Thiệu Bài Toán & Đặc Thù Nghiệp Vụ

Nhà hàng bia hơi có môi trường vận hành rất khác biệt so với nhà hàng gọi món (à la carte) thông thường hoặc quán cà phê trả tiền trước:

- **Gọi món liên tục theo nhiều lượt (Multi-round Ordering):** Một bàn khách thường ngồi từ 1–4 tiếng và gọi bổ sung bia, đồ nhậu liên tục theo từng đợt trên cùng một **phiên phục vụ bàn (`Table Session`)**.
- **Đa dạng đơn vị tính & khu vực chế biến:**
  - *Quầy bia & Đồ uống:* Bia hơi tính theo cốc, ca (2L), tháp, bom/keg; tốc độ rót và phục vụ tức thì.
  - *Đồ khô / Đồ ăn liền tại bàn:* Lạc rang, đậu lướt, nem chua, khăn lạnh (có nghiệp vụ **trả lại / trừ bớt** các món chưa bóc khi thanh toán).
  - *Bếp nóng:* Các món chế biến cần theo dõi trạng thái (`Chờ chế biến` -> `Đang làm` -> `Hoàn thành` -> `Đã lên món`) để tránh sót món hoặc nhầm bàn.
- **Biến động sơ đồ bàn linh hoạt:** Thường xuyên phát sinh **ghép bàn** (đoàn đông), **chuyển bàn** (mưa/nắng đổi khu vực sân vườn vào trong nhà), hoặc **tách hóa đơn**.
- **Áp lực tải giờ cao điểm (17:00 – 21:00):** Yêu cầu giao diện nhân viên chạy bàn thao tác cực nhanh trên điện thoại/tablet (tối đa 2–3 chạm để thêm lượt bia), đồng bộ thời gian thực tới Quầy Bia, Bếp và Thu ngân để chống thất thoát doanh thu.

---

## 2. Cấu Trúc Thư Mục Dự Án

```text
bia-hoi-table-management/
├── docs/                               # Hồ sơ Phân tích & Thiết kế Hệ thống Thông tin
│   ├── 01-survey-and-requirements/     # Khảo sát hiện trạng, bài toán & đặc tả yêu cầu (SRS)
│   ├── 02-system-analysis/             # Phân tích tác nhân, Use Cases, quy trình nghiệp vụ (BPMN/Activity)
│   ├── 03-system-design/               # Kiến trúc hệ thống, UML (Sequence/Class/State), ERD, API & UI/UX
│   └── 04-testing-and-deployment/      # Kịch bản kiểm thử (Test Cases) & tài liệu triển khai
├── database/                           # Lược đồ CSDL (SQL Schema), Migrations & dữ liệu mẫu (Seed)
├── backend/                            # Mã nguồn API Server & dịch vụ đồng bộ thời gian thực (WebSocket/SSE)
├── frontend/                           # Giao diện người dùng (Mobile Phục vụ bàn, KDS Bếp/Quầy bia, POS Thu ngân)
├── .gitignore                          # Cấu hình loại trừ file tạm của Git
└── README.md                           # Tổng quan dự án
```

---

## 3. Định Hướng Kiến Trúc Hệ Thống (System Design)

Áp dụng quy trình 4 bước từ **System Design Primer**:

1. **Tầng Giao diện (Clients):**
   - **Mobile/Tablet Web App (Nhân viên phục vụ):** Sơ đồ bàn trực quan, gọi bia/món nhanh theo lượt.
   - **Màn hình Điều phối KDS (Bếp nóng & Quầy rót bia):** Nhận phiếu gọi món theo thời gian thực, bấm báo hoàn thành món.
   - **Màn hình POS (Thu ngân & Quản lý):** Kiểm soát phiên bàn, đối soát đồ trả lại, in tạm tính/hóa đơn, theo dõi doanh thu & sản lượng bia tiêu thụ.
2. **Tầng Ứng dụng (Stateless Backend):**
   - **RESTful API:** Xử lý nghiệp vụ danh mục, phiên bàn, gọi món, chuyển/ghép bàn và thanh toán.
   - **Real-time Gateway (WebSocket / Server-Sent Events):** Đẩy thông báo tức thì khi có lượt gọi bia/món mới, món đã xong hoặc thay đổi trạng thái bàn.
3. **Tầng Dữ liệu:**
   - **Cơ sở dữ liệu quan hệ (PostgreSQL / MySQL):** Đảm bảo tính toàn vẹn giao dịch **ACID** cho các nghiệp vụ nhạy cảm như gộp bàn, tách món, chốt hóa đơn và thanh toán.
   - **In-Memory Cache (Tùy chọn - Redis):** Lưu đệm thực đơn và trạng thái sơ đồ bàn thời gian thực ở giờ cao điểm.

---

## 4. Lộ Trình Thực Hiện Đề Tài

- [x] Khởi tạo cấu trúc dự án và khung tài liệu chuẩn
- [ ] **Giai đoạn 1 — Khảo sát & Đặc tả yêu cầu:** Mô tả quy trình thực tế tại nhà hàng bia hơi, xác định yêu cầu chức năng & phi chức năng
- [ ] **Giai đoạn 2 — Phân tích hệ thống:** Xây dựng biểu đồ Use Case, đặc tả chi tiết Use Case và biểu đồ hoạt động (Activity Diagram)
- [ ] **Giai đoạn 3 — Thiết kế hệ thống:** Thiết kế kiến trúc, sơ đồ thực thể liên kết (ERD), lược đồ CSDL, biểu đồ tuần tự (Sequence), lớp (Class) và Wireframe giao diện
- [ ] **Giai đoạn 4 — Xây dựng & Kiểm thử:** Lập trình Backend, Frontend, tích hợp thời gian thực và kiểm thử theo kịch bản thực tế
