# PRJ-02 - Ràng Buộc Dự Án

## 1. Thời Gian

- Thời gian triển khai: **137 ngày làm việc / 204 ngày lịch**. Lịch dự kiến **07/12/2026–28/06/2027** phụ thuộc xác nhận khởi động và lịch nghỉ trường tại [Master Plan](master-plan.md#thời-điểm-của-dự-án); giả định nghỉ Tết 08–12/02/2027 chưa phải lịch chính thức.
- Nghiệm thu chính thức: **10 ngày làm việc sau bàn giao**.
- Bảo hành sửa lỗi kỹ thuật: **30 ngày sau nghiệm thu**.

## 2. Ngân Sách Và Nguồn Lực

- Ngân sách dự án: **339.384.250 VNĐ — dự thảo 1.4 ngày 29/11/2026, Mô phỏng, chưa gửi/chưa duyệt**.
- Tổng effort kế hoạch: **1.033h** = 971h cơ sở (gồm 26h bảo hành) + 62h dự phòng ([quotation.xlsx](quotation.xlsx), [ngan-sach-noi-bo.xlsx](plans/ngan-sach-noi-bo.xlsx) sheet `Resource`):
  - `Q-01` M01 Student: 154h.
  - `Q-02` M02 Staff: 225,5h.
  - `Q-03` M03 Management: 254,25h.
  - `Q-04`…`Q-10` hoạt động cấp dự án (quản lý, môi trường và triển khai, tích hợp, kiểm thử và UAT, sửa lỗi, hướng dẫn sử dụng, bảo hành): 359,25h.
  - `Q-11` dự phòng rủi ro dự án: 40h.
- Effort của gói công việc được bảo toàn khi chỉ phân rã cùng phạm vi thành nhiều FR/Flow, tránh cộng trùng; không cấm ước lượng lại khi phát hiện nghĩa vụ hoặc khối lượng chưa đủ. Phương án 1.4 đã ước lượng lại và tăng 148h so với phương án cũ; mọi lần đổi phải đồng bộ WBS, ngân sách, báo giá, QA và lịch, không ép về tổng cũ. 633,75h chức năng gồm 611,75h cơ sở + 22h buffer kỹ thuật; 40h dự phòng rủi ro tách riêng.

## 3. Phạm Vi Kỹ Thuật

- Web Application responsive; không phát triển mobile app riêng.
- Không tích hợp bên thứ ba ngoài phạm vi.
- Không yêu cầu hạ tầng tải lớn, penetration testing chuyên sâu hoặc chứng nhận bảo mật.

## 4. Quản Lý Thay Đổi

Yêu cầu mới ngoài phạm vi phải được đánh giá ảnh hưởng đến thời gian/chi phí và xác nhận trước khi áp dụng vào kế hoạch dự án.
