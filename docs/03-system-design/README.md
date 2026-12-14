# 03. Thiết Kế Hệ Thống (System Design)

Thư mục này lưu trữ toàn bộ hồ sơ thiết kế kỹ thuật của hệ thống, áp dụng phương pháp luận từ **System Design Primer**:

## 1. Kiến trúc tổng quan (High-Level Architecture)
- Mô hình Client – Stateless API Server – Real-time WebSocket – Relational Database.
- Tách biệt luồng điều phối phiếu gọi (`Station Routing`): Món thuộc nhóm **Quầy Bia / Đồ uống** chuyển thẳng tới màn hình Quầy Bia; món thuộc nhóm **Bếp Nóng** chuyển tới màn hình KDS Bếp.

## 2. Các thực thể dữ liệu cốt lõi (Core Data Entities - ERD)
- `users`, `roles`: Tài khoản nhân viên (Phục vụ, Thu ngân, Bếp, Quầy bia, Quản lý).
- `zones`, `tables`: Khu vực (Tầng 1, Sân vườn, Phòng VIP) và danh sách bàn kèm trạng thái (`AVAILABLE`, `OCCUPIED`, `RESERVED`, `CLEANING`).
- `table_sessions`: Phiên khách ngồi tại bàn (hỗ trợ lịch sử ghép bàn / chuyển bàn).
- `categories`, `menu_items`, `item_units`: Thực đơn, phân nhóm khu vực chế biến (`BEER_BAR`, `HOT_KITCHEN`, `INSTANT_COUNTER`) và đơn vị tính (Cốc, Ca 2L, Tháp, Đĩa, Nồi...).
- `orders`, `order_items`: Từng lượt gọi món trong một phiên bàn và trạng thái từng dòng món (`PENDING`, `PREPARING`, `READY`, `SERVED`, `RETURNED`, `CANCELLED`).
- `invoices`, `payments`, `audit_logs`: Hóa đơn, thanh toán và nhật ký chống thất thoát.

## 3. Biểu đồ thiết kế chi tiết (UML & UI/UX)
- Biểu đồ tuần tự (`Sequence Diagrams`) cho các luồng chính.
- Biểu đồ trạng thái (`State Machine Diagrams`) cho **Trạng thái Bàn** và **Trạng thái Dòng Món Gọi**.
- Biểu đồ lớp (`Class Diagram`) và đặc tả API (`OpenAPI / REST & WebSocket Events`).
- Bản vẽ thiết kế giao diện (`Wireframes / Mockups`).
