# Mục Tiêu Dự Án & Các Mục Nằm Ngoài Phạm Vi (Goals & Non-Goals)

## 1. Mục Tiêu Cốt Lõi (Core Goals)

### G-01: Tập trung hóa đầu mối tiếp nhận
- **Mục tiêu**: Tập trung 100% các yêu cầu hỗ trợ trực tuyến của sinh viên Aurora University vào hệ thống UniSupport.
- **Tiêu chí đo lường**: 100% yêu cầu khởi tạo trên hệ thống được cấp mã Ticket định danh duy nhất (định dạng mã theo ADR-001).

### G-02: Minh bạch hóa tiến độ xử lý
- **Mục tiêu**: Giúp sinh viên dễ dàng tra cứu trạng thái xử lý và đơn vị/nhân viên đang thụ lý yêu cầu.
- **Tiêu chí đo lường**: ≥ 90% yêu cầu có trạng thái theo dõi được; giảm ≥ 30% số lần sinh viên phải liên hệ để hỏi tiến độ.
- **Kiểm chứng**: SM-02, SM-04 (`06-acceptance/success-metrics.md`).

### G-03: Tối ưu quy trình vận hành phòng ban
- **Mục tiêu**: Chuẩn hóa luồng làm việc của nhân viên từ khâu tiếp nhận, phân loại, chuyển phòng ban đến cập nhật kết quả.
- **Tiêu chí đo lường**: ≥ 90% yêu cầu có người chịu trách nhiệm rõ ràng; giảm số yêu cầu bị bỏ sót hoặc xử lý trùng lặp.
- **Kiểm chứng**: SM-01, SM-03 (`06-acceptance/success-metrics.md`).

### G-04: Cung cấp năng lực giám sát cho Ban quản lý
- **Mục tiêu**: Cung cấp Dashboard tổng quan và Báo cáo chi tiết về khối lượng công việc, tỷ lệ hoàn thành, thời gian xử lý trung bình và chỉ số hài lòng.
- **Tiêu chí đo lường**: Ban quản lý nhận biết được yêu cầu quá hạn và các nhóm vấn đề thường gặp; xem và xuất được báo cáo theo khoảng thời gian và theo phòng ban.
- **Kiểm chứng**: SM-05, SM-06 (`06-acceptance/success-metrics.md`).

### G-05: Bảo mật và Phân quyền truy cập
- **Mục tiêu**: Đảm bảo đúng người đúng việc, file đính kèm chỉ người có thẩm quyền mới được truy cập.
- **Tiêu chí đo lường**: Áp dụng mô hình RBAC cho 3 vai trò; tra soát log thao tác cho các hành động quan trọng; dữ liệu chỉ được truy cập bởi người có thẩm quyền.
- **Kiểm chứng**: SM-07 (`06-acceptance/success-metrics.md`).

---

## 2. Các Mục Nằm Ngoài Phạm Vi Hiện Tại (Out of Scope / Non-Goals)

Để giữ phạm vi trong kế hoạch **137 ngày làm việc / 204 ngày lịch** và ngân sách **339.384.250 VNĐ**, các hạng mục sau **KHÔNG** thuộc phạm vi triển khai của đề xuất dự thảo 1.4 này (Mô phỏng, chưa gửi/chưa được xác nhận). Danh sách gốc với khách ở [Proposal.docx](../08-project/Proposal.docx) mục 2.5 "Out of Scope" (decision-log `D-05`); bảng dưới giải thích lý do từng mục, phần được làm ở [product-scope.md](product-scope.md):

| STT | Hạng Mục Nằm Ngoài Phạm Vi | Lý Do / Giải Thích |
| :---: | :--- | :--- |
| **NG-01** | **Mobile App độc lập (iOS / Android)** | Hệ thống chỉ phát triển dạng **Web Application** (Responsive giao diện trên di động). Không phát triển app native trên App Store / Google Play. |
| **NG-02** | **Tích hợp hệ thống bên thứ ba nâng cao** | Không tích hợp với hệ thống quản lý đào tạo (ERP), phần mềm kế toán, hay hệ thống SSO phức tạp ngoài phạm vi thống nhất. |
| **NG-03** | **Quản trị hạ tầng máy chủ & Backup tự động** | Đơn vị phát triển bàn giao script/tài liệu cài đặt. Việc thiết lập tự động sao lưu, giám sát hạ tầng máy chủ lâu dài do Aurora University tự đảm nhận. |
| **NG-04** | **Phân quyền nhiều cấp & Audit Log nâng cao** | Chỉ hỗ trợ 3 nhóm cố định (Sinh viên, Nhân viên, Quản lý), cấp/thu hồi quyền chức năng hữu hạn trên tài khoản theo [Actors & Roles mục 4](actors-and-roles.md#4-danh-mục-quyền-chức-năng-hữu-hạn), phạm vi dữ liệu và log thao tác cơ bản. Không có trình tạo role/quyền tùy ý hoặc phê duyệt nhiều tầng. Không hỗ trợ phân quyền ma trận đa cấp độ hoặc ghi log chi tiết mức dữ liệu sâu. |
| **NG-05** | **Chat trực tiếp (Livechat) / Gọi thoại (VoIP)** | Không tích hợp khung chat real-time hoặc gọi điện trực tiếp trong hệ thống. Mọi trao đổi diễn ra qua tính năng nhắn/gửi yêu cầu bổ sung thông tin trên Ticket. |
| **NG-06** | **Tối ưu chịu tải lớn (> 3.000 sinh viên)** | Hệ thống được thiết kế tối ưu cho quy mô 3.000 sinh viên của Aurora University, không chịu trách nhiệm tối ưu kiến trúc Microservices/Load Balancing phức tạp cho hàng trăm nghìn truy cập đồng thời. |
| **NG-07** | **Kiểm thử thâm nhập (Pentest) & Chứng nhận bảo mật** | Không bao gồm chi phí thuê bên thứ ba đánh giá an toàn thông tin chuyên sâu hoặc cấp chứng chỉ bảo mật quốc tế (ISO/IEC 27001, SOC2...). |
