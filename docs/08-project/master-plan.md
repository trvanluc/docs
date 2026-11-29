# Master Plan

Trang này giải thích các quyết định của kế hoạch. Số liệu (ngày, effort, nguồn lực) chỉ nằm trong Excel:

| Phần | Nơi gốc |
| --- | --- |
| Milestones (mã, ngày, phần giao được, kịch bản kiểm tra, điều kiện nghiệm thu) | [plans/master-schedule.xlsx](plans/master-schedule.xlsx), sheet `Milestones` |
| Gantt (vẽ từ cột Bắt đầu/Kết thúc, không tô tay) | `master-schedule.xlsx`, sheet `Master Schedule` |
| WBS | [plans/wbs.xlsx](plans/wbs.xlsx), sheet `WBS` (mỗi dòng có mốc, FR, `Q-xx`, effort, owner, ngày bắt đầu/kết thúc; tổng 1.033h) và `Từ điển WBS`; việc chi tiết theo mốc: `master-schedule.xlsx` sheet `Chi tiết công việc` |
| Resources | `master-schedule.xlsx` sheet `Resources`: đội thực thi `Mô phỏng` (vai trò, số người, giờ/tuần), giờ theo vai trò × giai đoạn, tỷ lệ sử dụng để kiểm quá tải; nguồn giờ: [plans/ngan-sach-noi-bo.xlsx](plans/ngan-sach-noi-bo.xlsx) sheet `Resource` |
| Task–vai trò và kiểm tải | `master-schedule.xlsx`: `Lịch task-vai trò`, `Phân bổ WP`, `Tải ngày`, `Năng lực tuần`, `Giả định lịch` |
| Change log | `master-schedule.xlsx` sheet `Change log` |
| Giá | [quotation.xlsx](quotation.xlsx) |
| Rủi ro | [risk-register.md](risk-register.md) |

## Thời điểm của dự án

**Trạng thái ngày 29/11/2026:** Proposal bản khách **1.4** là **Mô phỏng / DỰ THẢO, chưa gửi, chưa được nhóm/khách duyệt**. Phương án local hiện hành: **1.033h = 971h cơ sở (gồm 26h bảo hành) + 22h buffer kỹ thuật + 40h dự phòng rủi ro**, **633,75h chức năng** (611,75h cơ sở + 22h kỹ thuật), **339.384.250 VNĐ**. Lịch có điều kiện **137 ngày làm việc / 204 ngày lịch**, 07/12/2026–28/06/2027 tới bàn giao; nghiệm thu mục tiêu 12/07, bảo hành 12/07–10/08 nếu nghiệm thu đúng mục tiêu. Chưa có bản ở [sent/](sent/). Đề xuất gửi 30/11/2026, mục tiêu xác nhận 04/12/2026; chỉ khởi động 07/12 khi khách xác nhận Proposal/phạm vi, đầu mối và nguồn lực. [D-13](decision-log.md) là đề xuất mới thay số vận hành dự thảo D-06/D-12, không phải approval. Truy vết ở [sổ phiên bản nội bộ](version-history-internal.md).

**Căn cứ:** hồ sơ chưa phát hành và chưa được khách xác nhận; không trình bày kế hoạch hoặc ví dụ `Mô phỏng` như bằng chứng đã thực hiện.

- 58 parent task trên GitHub là công việc kế hoạch; không suy diễn trạng thái thực hiện từ ngày kế hoạch.
- Không có báo cáo tiến độ hay số giờ thực tế. Ví dụ báo cáo tuần trong [kế hoạch quản trị mục 6.2](../11-governance/ke-hoach-quan-tri-giam-sat.md#62-mẫu-và-ví-dụ-báo-cáo-tuần) ghi `Mô phỏng`, chỉ minh hoạ mẫu.
- Chưa đủ điều kiện khởi động thì PM tính lại theo **thứ tự ngày làm việc**, giữ giờ công, kiểm lại thời lượng và phụ thuộc theo năng lực từng vai trò; không cộng offset ngày lịch.

Ngoài cuối tuần, loại 01/01/2027, 30/04 và 01/05/2027; 08–12/02, 16/04 và nghỉ bù 03/05/2027 là giả định đóng cửa trường phục vụ lập kế hoạch, chờ trường xác nhận (16/04 chưa xác minh lịch âm chính thức), không phải lịch nghỉ chính thức đã được duyệt. Đổi ngày nghỉ phải tính lại trước baseline và ghi `Change log`. Ngày 25/11/2026 đã đối chiếu và đồng bộ 6 milestone, nội dung/ngày/DoD của 58 parent task, đủ membership và 58 trường Hạn trên GitHub Projects theo nguồn nháp ở [PR #203](https://github.com/trvanluc/docs/pull/203). Đây là đồng bộ kế hoạch chờ review, không phải phê duyệt baseline hoặc bằng chứng đã thực hiện.

## Cách chia milestone

Dự án có **giai đoạn khởi động** (07/12–18/12/2026; 10 ngày làm việc: chốt phạm vi trước prototype và thiết kế phụ thuộc; 27h UI/UX có đủ cửa sổ 7 ngày làm việc sau gate) và **6 mốc** `MS-01`…`MS-06` chia theo **luồng đi của một Ticket** (nền tảng → tiếp nhận → xử lý → trả kết quả → quản trị → tích hợp và bàn giao), không theo phân hệ hay theo tầng kỹ thuật. Lý do:

- Mỗi mốc giao cho client một phần phần mềm **chạy được trên staging**, gồm cả màn hình Sinh viên lẫn Nhân viên của cùng một đoạn luồng. Client kiểm tra được ngay giá trị nghiệp vụ, không phải chờ "xong phân hệ Sinh viên" mới thấy Ticket được xử lý.
- Giai đoạn khởi động (chốt phạm vi, prototype tương tác 3 vai trò, thiết kế kỹ thuật) **không phải milestone** vì chưa giao phần mềm chạy được. Client vẫn duyệt prototype ở cuối giai đoạn này: đây là điểm dừng rẻ nhất để đổi ý về luồng màn hình trước khi code.
- **MS-01 (Nền tảng hệ thống) được giữ làm mốc đầu, dù sinh viên và nhân viên chưa làm được việc nghiệp vụ nào.** Sau MS-01, người quản lý phía khách đăng nhập bản staging và tự tạo tài khoản, phòng ban, nhóm vấn đề và phòng ban tiếp nhận trên phần mềm thật. Đây là dữ liệu mà luồng Ticket ở MS-02 cần. Client cũng kiểm tra được ngay việc chặn truy cập sai quyền (R-01, rủi ro mức Cao).
  - Đánh đổi: phân quyền được làm chắc trước khi có dữ liệu Ticket, đổi lại sinh viên thấy giá trị nghiệp vụ ở cuối MS-02 (01/03/2027), sau nền tảng MS-01 (21/01/2027).
  - Phương án đã cân nhắc: đưa một lát mỏng "sinh viên gửi Ticket, nhân viên thấy trong hàng chờ" vào MS-01. Nhóm không chọn vì phương án này phải làm luồng Ticket trên phân quyền chưa xong, dễ phải làm lại khi phân quyền thay đổi.
- Thứ tự mốc khớp thứ tự ưu tiên FR trong PRD (xem [03-modules/README.md](../03-modules/README.md#mức-ưu-tiên-fr)): FR mức Cao nằm ở `MS-01`…`MS-04`. `MS-05` có Dashboard và báo cáo (mức Cao) nhưng phải đi sau vì cần dữ liệu của vòng đời Ticket đầy đủ.

Phần giao được, kịch bản kiểm tra (`TS-xx`) và điều kiện nghiệm thu của từng `MS-xx` ở sheet `Milestones`; bản tóm tắt ở [milestones-and-timeline.md](milestones-and-timeline.md).

## Ai làm việc gì

Người làm từng chức năng lấy theo Gantt (`master-schedule.xlsx` sheet `Master Schedule`, cột Phụ trách), và giờ trong sheet `Resource` của ngân sách được chia theo đúng người đó:

- **BE1, FE1:** luồng Sinh viên (FAQ, tạo và theo dõi Ticket, bổ sung, kết quả, CSAT), tài khoản và phân quyền, Dashboard, báo cáo.
- **BE2, FE2:** luồng Nhân viên (hàng chờ, phân công, ưu tiên và thời hạn, xử lý, Transfer, Escalation, ghi kết quả), phòng ban và Category, Audit, chính sách lưu trữ.
- **BE1 và BE2 cùng làm:** thông báo xuyên suốt vòng đời Ticket.

Parent task trên GitHub ghi cùng người phụ trách. Đổi người làm một chức năng là đổi cả giờ ở `Resource`, Gantt, task và có thể đổi giá (đơn giá BE1/FE1 khác BE2/FE2), nên đi qua quy trình CR nếu proposal đã gửi.

## Phụ thuộc giữa các milestone

- Khởi động → `MS-01`: phạm vi, prototype và thiết kế dữ liệu/phân quyền đã duyệt. Theo dõi tại [PLN-01 #183](https://github.com/trvanluc/docs/issues/183), [UX-01 #184](https://github.com/trvanluc/docs/issues/184), [ARCH-01 #185](https://github.com/trvanluc/docs/issues/185), [ARCH-02 #186](https://github.com/trvanluc/docs/issues/186). Các parent task này không gắn MS-xx nhưng vẫn được đếm trong tiến độ toàn dự án; người có thẩm quyền xác minh đầu ra và bằng chứng duyệt trong issue trước khi đóng.

- `MS-01` → mọi mốc sau: đăng nhập, phân quyền, phòng ban và Category là điều kiện để tạo Ticket.
- `MS-02` → `MS-03`: xử lý chỉ bắt đầu khi Ticket đã được tiếp nhận và có người phụ trách. Phương án 1.4 không chồng hai mốc: MS-02 kết thúc 01/03, MS-03 bắt đầu 02/03/2027. Trong mỗi mốc, BE/FE chỉ chạy song song khi đã có hợp đồng API/fixture; QA đợi đầu ra cần kiểm.
- `MS-03` → `MS-04`: ghi kết quả cần Ticket ở `IN_PROGRESS` với thời hạn đã tính đúng.
- **Task thông báo xuyên mốc NOTI-01 #139:** nền tảng được kiểm ở MS-02, sự kiện bổ sung/chuyển phòng ở MS-03, hoàn tất ở MS-04. Milestone hoàn tất đề xuất của parent task là **MS-04**, không phải MS-02; chỉ đóng task khi đủ DoD toàn vòng đời. MS-02 vẫn nghiệm thu phần nền tảng qua test/bằng chứng bàn giao, không đợi chức năng MS-04 và không giả đóng task sớm. Sheet `Danh sách issue` và milestone hoàn tất của #139 trên GitHub đều là MS-04, đã đối chiếu ngày 25/11/2026; task vẫn là kế hoạch, không tự đóng.
- **REL-01 #148:** nền tảng tin cậy ở MS-03; kiểm đủ resolve/reopen ở MS-04, parent hoàn tất MS-04. Không buộc MS-03 phụ thuộc phần hoàn thiện tương lai của chính REL-01; milestone hoàn tất của #148 trên GitHub đã đối chiếu là MS-04 ngày 25/11/2026, không tự đánh dấu hoàn thành.
- `MS-04` → `MS-05`: Dashboard, báo cáo thời gian xử lý và CSAT cần dữ liệu của vòng đời đầy đủ.
- `MS-05` → `MS-06`: tích hợp và kiểm thử hệ thống chạy trên bản đủ chức năng.

## Effort cho test, regression và sửa lỗi

Đây là việc biết trước nên đã nằm trong WBS và báo giá:

| Việc | Giờ | Dòng WBS | Hạng mục báo giá |
| --- | ---: | --- | --- |
| QA trong các gói chức năng, gồm kiểm ban đầu/tái kiểm theo đầu ra, tách regression giao mốc | 171,5h | Chi phí nằm trong 1.3–1.6 theo từng gói, không cộng lại vào 1.7.2 | trong `Q-01`, `Q-02`, `Q-03` |
| Regression trước giao mốc MS-01…MS-05: 3,5 / 6,5 / 9,25 / 11,5 / 13h | 43,75h | 1.7.2 | `Q-07` |
| Kiểm thử hệ thống và regression trên build sau FIX: TEST-01 24h + TEST-02 12h + PERF-01 8h + REG-01 15,5h (MS-06) | 59,5h | 1.7.2 | `Q-07` |
| Hỗ trợ UAT (MS-06) | 16h | 1.7.3 | `Q-07` |
| Tích hợp toàn hệ thống (MS-06) | 36h | 1.7.1 | `Q-06` |
| Sửa lỗi giữa các mốc: lỗi do regression hoặc feedback của client ở mốc trước, sửa trong mốc kế tiếp (MS-02…MS-05, mỗi mốc 4h: BE1, BE2, FE1, FE2 mỗi người 1h) | 16h | 1.7.2 | `Q-08` |
| Sửa lỗi sau kiểm thử hệ thống và UAT (MS-06) | 16h | 1.7.2 | `Q-08` |
| Triển khai production, bàn giao mã nguồn (MS-06) | 16h | 1.8.2 (môi trường 30h riêng tại 1.8.1) | `Q-05` |
| Hướng dẫn sử dụng (MS-06) | 16h | 1.8.4 | `Q-09` |
| Bảo hành 30 ngày sau nghiệm thu | 26h | 1.8.5 | `Q-10` |

**Tích hợp không dồn vào mốc cuối.** Mỗi mốc giao một luồng chạy xuyên cổng Sinh viên ↔ Nhân viên (↔ Quản lý), nên tích hợp FE–BE và giữa các cổng của luồng đó làm ngay trong mốc, giờ nằm trong gói chức năng của mốc (WBS 1.3–1.6), và được regression trước khi giao. `Q-06` (36h) ở MS-06 chỉ dành cho tích hợp end-to-end toàn bộ luồng và nối dữ liệu vận hành vào Dashboard/báo cáo.

`MS-06` (30 ngày làm việc, dự kiến 18/05–28/06/2027) giữ 211,5h, gồm 171,5h cơ sở và 40h rủi ro. Tổng theo vai trò gồm cả giữ chỗ rủi ro: TL 20h, BA 21h, UI/UX 2h, FE1 13h, FE2 13h, BE1 26h, BE2 26h, QA 65,5h, DevOps 14h, PM 11h. Giữ chỗ không phải sử dụng reserve hay actual. Kiểm hệ thống đi trước UAT; FIX xử lý phản hồi sau kiểm hệ thống/UAT, rồi regression trên build sau FIX và triển khai/bàn giao theo gate trong `Lịch task-vai trò`.

**Phạm vi regression tăng dần:** danh sách TS tích lũy là họ kịch bản, chỉ thực thi phần chức năng/AC sẵn có ở mốc đó. MS-01 có cấu hình 13 cờ và audit kỹ thuật, không chứng minh đã chạy toàn TS-MGT-11 hoặc AC Ticket/export/Audit UI tương lai. MS-02…MS-05 bổ sung theo chức năng nguồn; đến MS-05 mới kiểm đủ phần UI Audit/lưu trữ/xuất báo cáo. Initial QA, REL/failure, regression sau FIX, system test và UAT có build/đầu ra riêng, không tính lại cùng một execution; giữ nguyên 187 AC/54 TS/58 parent task.

Lỗi Nghiêm trọng phải được sửa và kiểm lại trước khi giao mốc; giờ chức năng và buffer kỹ thuật đã giữ chỗ không được coi là giờ miễn phí. 16h sửa lỗi giữa các mốc dành cho feedback/lỗi không chặn giao mốc trước; MS-06 có 16h sửa lỗi/retest sau kiểm thử hệ thống và UAT. Nếu vượt giờ được phân bổ, PM đánh giá dùng dự phòng theo quyền hạn hoặc tính lại mốc; năng lực trống tự nó không tạo ngân sách effort.

Bảo hành **có tính vào giá**: Proposal cam kết sửa lỗi kỹ thuật miễn phí 30 ngày, nên phần công này nằm trong 339.384.250 VNĐ (`Q-10`, 26h = 9.039.000 VNĐ theo đơn giá vai trò).

**Phân tách test trước/sau triển khai:** bảng coverage của ngân sách có 64 case recipes để kiểm được dữ liệu/tiền điều kiện/thao tác/đầu ra/build và ranh giới tái dùng, không chỉ đếm ca. 54 gói của TEST-01/REG-01 = 53 TS trước triển khai + 1 preflight readiness TS-NFR-06; không khẳng định TS-NFR-06 đã đạt toàn bộ trước DEP-01. Sau DEP-01, DOC-01 giữ QA 2h = smoke môi trường bàn giao 1h + inventory bàn giao 1h để hoàn tất TS-NFR-06. Sáu nhóm REL tích hợp có nhiều thao tác/biên trong recipe, không phải sáu ca nguyên tử. Mọi giờ đơn vị vẫn là giả định chưa benchmark, chờ nhóm thật kiểm chéo.

## Dự phòng cho thay đổi và rủi ro

- **62h dự phòng**, tách khỏi effort sửa lỗi ở trên:
  - 22h buffer kỹ thuật trong các gói chức năng (cột K sheet `Resource`), nằm trong `Q-01`…`Q-03`.
  - 40h dự phòng rủi ro dự án (`Q-11`), dùng khi một rủi ro trong [risk-register.md](risk-register.md) xảy ra.
- Dự phòng **có tính vào giá**. PM quyết định dùng dự phòng trong phạm vi tổng ngân sách ([kế hoạch quản trị](../11-governance/ke-hoach-quan-tri-giam-sat.md#4-chuyển-cấp-vấn-đề-và-quyền-quyết-định)).
- **CR không lấy từ dự phòng.** Mọi CR làm tăng phạm vi được đánh giá tác động và báo giá riêng theo cùng đơn giá trong `quotation.xlsx`, sheet `Đơn giá`.
- **Năng lực cho CR phải kiểm tới task/ngày.** Mỗi vai trò tối đa 4h/ngày, 20h/tuần; ngày nghỉ giảm năng lực tuần. `Lịch task-vai trò`, `Phân bổ WP`, `Tải ngày` và `Năng lực tuần` thay bảng giữ chỗ cấp giai đoạn trước đây. Tổng tải được tính từ cùng một lịch chi tiết, không chia đều giờ phase hoặc xếp trước ngày task bắt đầu.
  1. BA/TL ước lượng CR theo vai trò, gồm QA, regression và phụ thuộc; báo giá riêng, không dùng dự phòng để tăng phạm vi.
  2. Với CR không quá 16h, chỉ giữ ngày mốc nếu xếp được vào cửa sổ còn trống thực sự, không trùng slot, vẫn qua gate và regression trước giao. Kiểm cả ngày/tuần, không chỉ tổng phần trăm mốc.
  3. Không đủ cửa sổ hoặc vượt ngưỡng thì tính lại mốc bị ảnh hưởng, báo giá và xin khách xác nhận theo quy trình CR; không tự hứa giữ ngày.
  4. PM quyết định theo [quy trình CR](../11-governance/ke-hoach-quan-tri-giam-sat.md#5-kiểm-soát-thay-đổi).
- **Đánh đổi của lịch 1.4:** cấp thêm công cho phạm vi hiện hữu và xếp mốc tuần tự, **137 ngày làm việc / 204 ngày lịch** (07/12/2026–28/06/2027), thay phương án 1.2 có 108 ngày làm việc / 163 ngày lịch. Đây là **conservative list scheduler** theo graph đã khai báo, không chứng minh tối ưu hay phát hiện hết phụ thuộc thực tế; slot 15 phút chỉ phục vụ kiểm cộng giờ/phụ thuộc, không phải độ chính xác ước lượng được xác nhận.
- **Căn cứ và giới hạn:** phân bổ task–vai trò, giờ đơn vị, giả định tái dùng và lịch nghỉ đều chờ bốn thành viên thật review chéo có nội dung. Kiểm không trùng slot, tải ≤4h/ngày/20h/tuần và predecessor chỉ chứng minh ràng buộc được khai báo; không chứng minh đủ effort, đã thực thi hay khách đã duyệt.
- Tổng **971h cơ sở + 62h dự phòng = 1.033h**; giá **339.384.250 VNĐ**, tăng **148h / 39.384.250 VNĐ** so với phương án cũ, tính theo cùng đơn giá vai trò, không chỉnh hệ số để ép về 300 triệu. Chi phí nội bộ tính lại từ giờ × đơn giá chi phí trong ngân sách; không dùng số chi phí hoặc biên lợi nhuận cũ làm kết quả mới.

## Đánh giá lại effort trước phát hành

**Đánh giá có hỗ trợ công cụ ngày 29/11/2026 — dự thảo 1.4, chưa review độc lập hoặc được nhóm quyết định.** Nguồn phép tính là [ngân sách nội bộ](plans/ngan-sach-noi-bo.xlsx), sheet `Đánh giá effort` và bảng so sánh. **329 dòng hoạt động phân rã thành phần = 402h** cho phần mới/đánh giá lại; **631h còn lại được giữ từ phân bổ nguồn kèm căn cứ đầu ra/giả định**, không phải 631h đã được ước lượng độc lập lại. **303 dòng so sánh** đối chiếu toàn bộ **1.033h** với phương án cũ. Không gọi toàn bộ 1.033h là fresh bottom-up; nhóm phải kiểm cả phần giữ nguyên, đơn giá giờ đơn vị và cơ hội tái dùng, không mặc định phần ngoài tác động đã đủ. `Resource`, WBS, báo giá và lịch task local được đồng bộ theo phương án này, không chỉ ghi delta ở sheet đánh giá riêng.

**Cách xác nhận trong bài SPM:** bốn thành viên thật lập/kiểm tra kế hoạch; mười vai trò thực thi là giả định theo [Team Charter](team-charter.md). BA/TL/QA trong yêu cầu rà soát là các góc nhìn nghiệp vụ/kỹ thuật/kiểm thử cần đối chiếu, không phải yêu cầu thuê chuyên gia hoặc xin chữ ký người giả định. Thành viên khác tác giả ghi trên PR dòng/sheet đã kiểm, nguồn, nhận xét, kết luận và giới hạn; GitHub lưu người kiểm, SHA và thời điểm, không bắt buộc ảnh chụp. Giả định giờ đơn vị có thể được nhóm chọn cho bài mô phỏng khi có lý do, nhưng không được gọi là số đo thực tế hoặc xác nhận chuyên gia. Chưa đủ căn cứ thì tiếp tục yêu cầu sửa; approval bản mô tả chưa hoàn chỉnh không chứng minh đã đủ tổng effort.

### Kết luận hiện hành 1.4 — đề xuất, chưa duyệt

- **ACC-02 #123: 26h**, gồm BA 3 + FE1 5 + BE1 9 + QA 7 + TL 2. Danh mục **13 cờ hữu hạn**, không thêm role builder. TL của ACC-02 là công review riêng, không lấy lại công ARCH khởi động.
- `Q-01` **154h**, `Q-02` **225,5h**, `Q-03` **254,25h** → **633,75h chức năng**; `Q-07` **119,25h** gồm regression giao mốc 43,75h + system/regression MS-06 59,5h + UAT 16h. QA nguồn MS-02, audit kỹ thuật MS-01/UI MS-05 và REL MS-03/MS-04 được phân bổ theo đầu ra; không dùng bằng chứng tương lai thay nghiệm thu sớm.
- Giữ riêng **22h kỹ thuật, 40h rủi ro, 26h bảo hành**. Delta đầy đủ **148h / 39.384.250 VNĐ** đã thay delta tạm 19,75h / 6.604.750 VNĐ về số vận hành; không cộng hai delta với nhau.
- Đề nghị Minh đối chiếu ngân sách, Lực kiểm yêu cầu/kiến trúc/QA, Long kiểm phụ thuộc/tải/lịch, Nhân kiểm điều kiện phát hành và đối chiếu liên tài liệu. Đây là đề nghị phối hợp bốn thành viên thật, chưa phải xác nhận nhận việc hoặc approval; reviewer phải khác tác giả phần được kiểm và ghi nguồn, phạm vi, nhận xét, kết luận/giới hạn, revision trên PR.
- Trước gửi, nhóm quyết định chấp nhận hoặc sửa căn cứ cả phần đánh giá lại lẫn phần giữ nguyên; kiểm lại Office/Markdown/58 task và ngày nghỉ/kickoff. Không cắt kiểm bảo mật hoặc lấy reserve ngầm để giữ giá. Mọi số liệu vẫn là mô phỏng/ước lượng, không có actual/test result hay xác nhận chuyên gia. GitHub vẫn là sự kiện lịch sử D-10, **chưa đồng bộ remote theo 1.4**; chỉ cập nhật khi được cho phép riêng.

### Lưu vết đánh giá một phần 1.3 — đã bị 1.4 thay thế, không dùng làm tổng hiện hành

Các nhận xét dưới đây phản ánh thời điểm D-12 khi phạm vi đánh giá chưa đầy đủ; giữ để kiểm nguồn, không phải kết luận còn thiếu chưa được lượng hóa trong phương án 1.4.

- **ACC-02 #123:** giờ cũ 11,5h = BA 0,75 + FE1 2,75 + BE1 4,75 + QA 3,25. Phân rã đề xuất theo 13 cờ, form cấp/thu hồi, kiểm tra phía server, hiệu lực phiên, bảo vệ tự tăng quyền/quản trị cuối cùng và ca đối chứng: BA 3 + FE1 5 + BE1 9 + QA 7 + TL 2 = **26h**, chênh **14,5h**. Mỗi phép nhân và giả định giờ đơn vị ở E01–E09, không phải số đo thực tế hay ý kiến đã được thành viên thông qua.
- **TL dùng chung:** WP-MGT-01 có 6h TL ở `Resource`, đã phân vào ARCH khởi động, không có TL riêng ở ACC-02. Chưa chứng minh phần đó còn dư cho review hai bất biến quyền; tạm tính 2h trong đề xuất, chỉ được bù trừ khi chỉ rõ đầu ra trùng và giờ thực sự được thay thế. Không lấy toàn bộ 64h WP-MGT-01 làm giờ riêng cho ACC-02; WP này còn AUTH, ACC-01, thiết kế và UI; 64h = WBS 1.6.1 24h + 1.5.3 40h.
- **Regression Q-07:** dự thảo 4/8/12/16/20 cặp ca ở MS01–05, mỗi cặp hai bước kiểm 0,125h/bước, cộng 0,5h chuẩn bị/báo cáo mỗi mốc → 1,5/2,5/3,5/4,5/5,5h = **17,5h**, so với 15h cũ, chênh **2,5h**. Đây là giả định QA phải đối chiếu toàn bộ test cũ, không chỉ ca quyền/REL; chưa có benchmark hoặc chạy thử để xác nhận tốc độ. Việc đếm cặp ca không thêm mã TS/AC.
- **Audit/REL:** E15 tách QA Audit kỹ thuật 1,75h ở AUD-01/MS01; E16 tách QA REL foundation 3,75h ở MS03. Hai khoản dự kiến giữ bằng giờ cũ, chỉ cho phần kiểm đã nêu, không chứng minh đủ toàn bộ gói. E17 cần 3,5h cho lỗi/đối chứng resolve–reopen–close và snapshot ở MS04, so với 0,75h QA REL04 cũ: chênh **2,75h**. Không cộng giờ REL theo số WP liên quan và không dùng kết quả tương lai MS05/06 thay kiểm sớm.
- **Kết luận định lượng có giới hạn:** chênh lệch đã nhận diện **19,75h**, tương ứng **6.604.750 VNĐ** theo đơn giá vai trò hiện hành, nếu cấp thêm toàn bộ và chưa bù trừ. Đây **không phải tổng bổ sung cuối cùng hoặc báo giá mới**. QA task nguồn MS02 (tạo/tiếp nhận/phân công), độ đủ toàn bộ Q-03/Q-07 và retest các chức năng tiêu thụ còn phải kiểm; phần chưa đánh giá không được coi là 0. Q-03 cũ 215h và Q-07 cũ 65h chưa được chứng minh vẫn đủ.

## Cách nhận feedback của client sau mỗi milestone

1. Ngày cuối mốc, PM và BA demo trên staging theo kịch bản của mốc (1h PM + 1h BA, nằm trong `Q-04`).
2. Client (`Mô phỏng`) tự dùng thử và gửi phản hồi trong 02 ngày làm việc (giả định `A-16`).
3. PM ghi mỗi phản hồi thành một GitHub Issue theo mẫu **Feedback**, ghi mã `MS-xx` trong nội dung. Issue Feedback không gắn GitHub milestone, vì milestone trên GitHub chỉ chứa task dev.
4. BA phân loại phản hồi theo [ke-hoach-quan-ly-san-pham.md](../10-product-management/ke-hoach-quan-ly-san-pham.md#42-đo-lường-và-thu-thập-phản-hồi):
   - Lỗi: tạo issue **Bug**, sửa trong mốc kế tiếp bằng giờ "sửa lỗi giữa các mốc" (`Q-08`, 4h mỗi mốc MS-02…MS-05).
   - Thay đổi phạm vi: tạo issue **Change request** `CR-xx`, đi theo quy trình ở [mục 5 kế hoạch quản trị](../11-governance/ke-hoach-quan-tri-giam-sat.md#5-kiểm-soát-thay-đổi).
   - Làm rõ: trả lời ngay trong issue.
5. GitHub milestone `MS-01`…`MS-06` được đóng khi mọi task dev đạt DoD và kịch bản test của mốc đạt; việc client nghiệm thu mốc và UAT được theo dõi trong báo cáo mốc, không trên GitHub.

## Thay đổi kế hoạch

Kế hoạch chi tiết dự thảo **1.4 ngày 29/11/2026** lưu trong `plans/master-schedule.xlsx`, chưa phải baseline được duyệt. Mỗi revision nội bộ/CR được duyệt sau phát hành ghi một dòng lịch sử đúng trạng thái vào `Change log` (phiên bản, ngày, nguồn thay đổi, mốc ảnh hưởng, giờ, giá); không ghi đè lịch sử. Giá/Proposal dùng chung sheet `Phiên bản` của `quotation.xlsx`, bản 1.4 **Mô phỏng / Dự thảo / chưa gửi**. Sổ khách chỉ có nội dung phía dự án và trạng thái phát hành, không có lý do học vụ/góp ý nội bộ. Lịch sử nội bộ ở [truy vết phiên bản](version-history-internal.md); không coi nhãn cũ `v1.0-baseline` là approval.

Trước khi gửi proposal cho khách lần đầu, nhóm sửa kế hoạch và báo giá trực tiếp; lịch sử sửa nằm trong PR. Rà soát nội bộ trước phát hành không phải là change request. Sau khi Proposal đã gửi hoặc có cam kết được hai bên thống nhất, mọi thay đổi phạm vi, giá hoặc mốc đã cam kết đi qua CR và ghi Change log, kể cả thay đổi do phía giao hàng phát hiện; không chỉ CR do khách yêu cầu.
