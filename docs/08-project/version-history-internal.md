# Truy vết phiên bản nội bộ

**Không thuộc bộ hồ sơ gửi khách.** Proposal và báo giá chỉ dùng sổ phiên bản dễ đọc trong `quotation.xlsx`, sheet `Phiên bản`. Tài liệu này giữ mã công việc và lý do chỉnh sửa để nhóm tra lại Git; việc có commit hoặc PR đã merge không chứng minh nội dung được phê duyệt. Các phiên bản cũ vẫn tra được trong lịch sử Git, không sửa/xóa commit cũ.

## 1. Ánh xạ sổ phiên bản khách với nguồn nội bộ

Ngày là ngày lập/ghi nhận bản, không mặc định là ngày duyệt hoặc ngày gửi. Bản hiện hành 1.4 ngày 29/11/2026 là Mô phỏng / Dự thảo, chưa phát hành/chưa duyệt; phần giữ nguyên và đánh giá lại đều chờ nhóm thật kiểm chéo; không phải chào giá có hiệu lực.

| Bản khách | Ngày nguồn | Mã phiên bản nội bộ cũ / nguồn | Thay đổi theo phía dự án |
| --- | --- | --- | --- |
| 1.0 | 14/11/2026 | `v1.0`; D-01…D-04 | Phương án ban đầu: ba phân hệ, 885h, 300 triệu; chưa có bằng chứng phê duyệt |
| 1.0.1 | 24/11/2026 | `v1.0.1-V3-02`, issue #194 | Đồng bộ 10 giả định ảnh hưởng giá và dữ liệu thử A-13 |
| 1.0.1 | 24/11/2026 | `v1.0.1-V3-04`, issue #198 | Cấu trúc Proposal: giả định 2.4, ngoài phạm vi 2.5 |
| 1.0.1 | 24/11/2026 | `v1.0.2-V3-01-V3-03`, issues #192/#196 | Đối chiếu mã công việc, WBS/ngân sách và sổ phiên bản dùng chung |
| 1.1 | 25/11/2026 | `v1.1-draft`, đã thay thế | Phương án 69 ngày làm việc sau ngày gửi đề xuất; làm rõ quyền, đóng Ticket và đầu mối sản phẩm; lịch sau đó bị thay vì chưa đủ cửa sổ nguồn lực |
| 1.2 | 25/11/2026 | `v1.2-draft` | Bỏ chồng mốc, lịch theo task/vai trò và phụ thuộc, 108 ngày làm việc tới 18/05/2027; số giờ/giá cũ chưa chứng minh đủ cho bổ sung |
| 1.2 (cập nhật nội dung) | 25/11/2026 | `v1.2.1-draft`, PR #203, commit `dbbe500` | Phân quyền Dashboard, riêng tư ghi chú, nghiệm thu theo phần, kiểm tác động CR, nhãn Mô phỏng; sửa căn cột metadata |
| 1.2 (sự kiện dữ liệu) | 25/11/2026 | Dòng đồng bộ kế hoạch, PR #203, commit `24fecb0` | Đối chiếu 6 milestone, 58 parent và 58 Hạn; không phải thay đổi giá/phạm vi hoặc phê duyệt |
| 1.2 (validation) | 25/11/2026 | PR #204, commit `1a4fa0d` | AC/test Transfer Category không hoạt động và lý do mở lại toàn khoảng trắng; không thêm mã AC |
| 1.2 (định dạng) | 28/11/2026 | PR #205, commit `52e47dd` | Định dạng lại Proposal; phần định dạng này được giữ trong bản sửa tiếp theo |
| 1.3 | 29/11/2026 | Thay đổi local đang chờ review, chưa có issue/PR mới | Làm sạch hồ sơ khách, sửa năm kết thúc khởi động, đưa đánh giá effort thành nguồn riêng và ghi đúng trạng thái review/quyết định; không tự duyệt tổng giờ/giá/lịch mới |
| 1.4 | 29/11/2026 | D-13; thay đổi local chưa có issue/PR mới | Đồng bộ đầy đủ phương án 1.033h, 633,75h chức năng, 339.384.250 VNĐ; tăng 148h / 39.384.250 VNĐ theo đơn giá cũ. Lịch 137 ngày làm việc / 204 ngày lịch đến bàn giao 28/06/2027; nghiệm thu mục tiêu 12/07, bảo hành đến 10/08. Thay số vận hành D-12, không sửa lịch sử, chưa duyệt/chưa gửi/chưa đồng bộ remote |

## 2. Truy vết Change log kế hoạch

| Dòng cũ trong master-schedule.xlsx | Nguồn nội bộ | Lý do dự án ở sổ khách |
| --- | --- | --- |
| `v1.0`, “Kế hoạch gốc sau góp ý vòng 1” | D-01/D-02, ngày nguồn 14/11/2026 | Thống nhất mốc, nguồn lực, tích hợp, kiểm thử và bảo hành |
| `v1.0.1-V1-03` | issue #182, 24/11/2026 | Bổ sung parent khởi động, không thay effort |
| `v1.0.1-V2-02` | issue #190, 24/11/2026 | Đối chiếu task riêng với Gantt MS-04 |
| `v1.0.2-V3-01-V3-03` | issues #192/#196, 24/11/2026 | Truy vết task–WBS–gói giờ và lịch sử từng file |
| `v1.1-draft` | Ghi chú lịch sử Decision Log, 25/11/2026 | Phương án cũ chưa chứng minh tải; đã thay bởi 1.2 |
| `v1.2-draft` | Nguồn lịch task/vai trò, 25/11/2026 | Cửa sổ thiết kế/môi trường/QA theo năng lực và dependency |
| Hai dòng `v1.2.1-draft` | PR #203: sửa nội dung rồi đối chiếu dữ liệu remote | Tách cập nhật nội dung khỏi sự kiện đồng bộ; không coi một trong hai là approval |

Các trạng thái cũ “Chờ PM review PR”, “Chưa đồng bộ GitHub” phản ánh thời điểm ghi, không là trạng thái hiện hành. Sự kiện 25/11 đã đồng bộ được ghi tại [Decision Log](decision-log.md); kết quả đó không tự chứng minh remote vẫn nguyên trạng hôm nay. #203/#204/#205 đã merge, không còn là Draft PR đang mở; các lần kiểm nêu trong Decision Log không tìm thấy recorded review, không được đổi nhãn thành đã approve.

## 3. Quy ước từ nay

- Sổ khách: phiên bản, ngày, thay đổi phạm vi/lịch/giá và trạng thái phát hành. Không có mã góp ý, số PR hoặc checklist công việc nội bộ.
- Nguồn nội bộ: mã thay đổi và issue/PR thật, nguồn tính toán, người kiểm/duyệt có bằng chứng. Chưa có issue/PR thì ghi chưa có, không đặt số giả.
- Giữ bản đã gửi trong `sent/` chỉ sau khi có sự kiện gửi thật. Chưa có bản đã gửi; không coi bản backup hoặc bản render kiểm tra là tài liệu đã phát hành.
- Bản mới không xóa lịch sử cũ: ánh xạ ở đây và Git giữ truy vết; [Decision Log](decision-log.md) chỉ rõ đề xuất nào đang chờ và dòng nào bị thay thế.

## 4. Căn cứ phương án 1.4 chờ nhóm thật kiểm chéo

329 dòng hoạt động thành phần đối chiếu 402h đánh giá lại; 631h giữ từ phân bổ nguồn kèm giả định/căn cứ đầu ra, không phải tất cả được ước lượng độc lập mới. 303 dòng so sánh đối chiếu toàn 1.033h. Cập nhật kiểm phụ thuộc TEST-02 sau INT-02 làm MS-06 kết thúc 28/06/2027 (không còn dùng mốc 25/06 trong lượt mô phỏng đầu); tổng giờ/giá không đổi. Bốn thành viên thật phải review có nội dung và khác tác giả phần đang kiểm, không mượn người ký giả định. Lịch có điều kiện theo ngày nghỉ/kickoff; list scheduler bảo thủ không chứng minh tối ưu. Không có actual, kết quả kiểm phần mềm hay sự kiện gửi khách; các bộ đếm 187 AC/54 TS/58 parent task không đổi.
