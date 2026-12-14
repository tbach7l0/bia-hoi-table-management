# Backend Service

Thư mục chứa mã nguồn máy chủ ứng dụng (API Server & Real-time Notification Gateway):
- Quản lý xác thực & phân quyền theo vai trò (`RBAC`: Quản lý, Thu ngân, Phục vụ, Bếp, Quầy bia).
- Nghiệp vụ quản lý sơ đồ bàn, phiên phục vụ bàn (`Table Session`), chuyển/ghép bàn.
- Nghiệp vụ tiếp nhận lượt gọi món (`Order Round`) và định tuyến tự động tới Bếp / Quầy Bia qua WebSocket.
- Nghiệp vụ hoàn trả món chưa dùng, tạm tính, thanh toán và thống kê doanh thu.
