# 01. Khảo Sát Hiện Trạng & Đặc Tả Yêu Cầu (SRS)

## 1. Mục tiêu khảo sát
Phân tích quy trình phục vụ bàn thực tế tại nhà hàng bia hơi nhằm chỉ ra các bất cập của phương thức quản lý thủ công (ghi giấy order, truyền miệng xuống quầy rót bia/bếp, cộng tay khi tính tiền):

- **Thất thoát & nhầm lẫn lượt gọi:** Giờ cao điểm khách gọi thêm 3–5 cốc bia nhiều lần liên tiếp dễ bị quên ghi sổ hoặc lên nhầm bàn.
- **Chậm trễ thông tin giữa Bàn – Bếp – Quầy bia:** Nhân viên phải di chuyển qua lại nhiều lần thay vì đứng chốt tại khu vực bàn phụ trách.
- **Khó xử lý ghép/chuyển bàn & đồ trả lại:** Dễ cộng sót hoặc tính nhầm khăn lạnh, lạc rang chưa sử dụng khi khách yêu cầu thanh toán nhanh.

## 2. Nhóm tác nhân chính (Actors)
1. **Nhân viên phục vụ bàn (Waiter / Order Staff):** Mở bàn, ghi nhận lượt gọi món/bia, chuyển/ghép bàn, xác nhận đã lên món, ghi nhận đồ trả lại, yêu cầu tạm tính.
2. **Nhân viên quầy bia / Bar (Bartender):** Nhận phiếu gọi bia & đồ uống thời gian thực, xác nhận đã rót và giao cho nhân viên chạy bàn.
3. **Nhân viên bếp (Kitchen Staff):** Nhận phiếu chế biến món ăn theo thứ tự ưu tiên/thời gian gọi, cập nhật trạng thái chế biến.
4. **Thu ngân (Cashier):** Kiểm tra chi tiết phiên bàn, áp dụng chiết khấu/khuyến mãi, in phiếu tạm tính, thu tiền (tiền mặt / chuyển khoản QR) và đóng phiên bàn.
5. **Quản lý nhà hàng (Manager):** Quản lý sơ đồ khu vực & bàn, quản lý thực đơn/giá bán (theo cốc/ca/bom), quản lý nhân sự/ca làm việc, xem báo cáo doanh thu & lượng bia tiêu thụ.

## 3. Yêu cầu phi chức năng (Non-Functional Requirements)
- **Tính dễ dùng & tốc độ thao tác (Usability):** Giao diện gọi thêm bia hơi cho bàn đang mở không quá 3 thao tác chạm trên màn hình điện thoại.
- **Tính thời gian thực (Real-time Latency):** Độ trễ từ lúc nhân viên bấm gửi order đến khi hiển thị tại màn hình Bếp/Quầy bia `< 1 giây` trong mạng nội bộ/Internet ổn định.
- **Tính toàn vẹn dữ liệu (Consistency - ACID):** Mọi thao tác thêm món, trả món, ghép bàn, tách hóa đơn và thanh toán đều phải lưu vết kiểm toán (Audit Log) để chống gian lận/thất thoát.
