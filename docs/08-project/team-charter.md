# TEAM CHARTER (BẢN ĐIỀU LỆ NHÓM)

*Dự án: UniSupport - Student Support Management System*

## Mục đích của Team Charter

Team Charter này quy định cách Nhóm 3 phối hợp và làm việc trong dự án UniSupport. Tài liệu giúp mỗi thành viên, bao gồm thành viên mới, hiểu rõ vai trò, trách nhiệm, công cụ sử dụng, quy trình thực hiện công việc, nguyên tắc giao tiếp và người cần liên hệ khi gặp vấn đề.

## 1. Tổng quan nhóm và Giá trị làm việc

| Hạng mục | Thông tin |
|---|---|
| Dự án | UniSupport – Student Support Management System (Aurora University) |
| Đơn vị thực hiện | Nhóm 3 |

**Giá trị làm việc của nhóm:**

- Minh bạch: chủ động chia sẻ tiến độ thật, kể cả khi chưa xong hoặc gặp khó khăn.
- Tôn trọng: lắng nghe ý kiến khác biệt trước khi phản biện, không áp đặt quan điểm cá nhân.
- Chủ động nhận trách nhiệm: khi có sai sót, ưu tiên khắc phục trước khi tìm nguyên nhân/lỗi của ai.
- Chất lượng trên tốc độ: không bàn giao việc ẩu chỉ để kịp deadline cá nhân.

## 2. Nguồn lực và Công cụ làm việc

| Hạng mục | Công cụ | Mục đích sử dụng |
|---|---|---|
| Kênh trao đổi chính | Discord (chia kênh chuyên môn) | Giao tiếp hàng ngày, họp nhanh, thông báo khẩn |
| Quản lý công việc | GitHub Issues + GitHub Projects ([board UniSupport](https://github.com/users/trvannhan/projects/6)) | Nơi duy nhất giao task và cập nhật trạng thái theo 5 cột: To do → Doing → Review → QA verify → Done (mục 4.3). Kế hoạch quản trị và kế hoạch chất lượng lấy số liệu từ đây |
| Kho mã nguồn | GitHub | Lưu trữ mã nguồn, quản lý phiên bản theo Git Flow |
| Review & CI/CD | GitHub Pull Request | Review code trước khi merge vào nhánh chính |
| Thiết kế giao diện | Figma | Thiết kế Design System, Wireframe, Prototype |
| Lưu trữ tài liệu | Repo GitHub, thư mục `docs/` | Nơi gốc của mọi tài liệu dự án, sổ rủi ro, Decision Log, biên bản họp; Google Drive chỉ chứa bản nháp và file ghi hình, không phải nơi gốc |
| Hạ tầng phát triển & kiểm thử | Môi trường local và môi trường test nội bộ | Phát triển, tích hợp và kiểm thử trước khi triển khai |
| Hạ tầng triển khai | Server do Aurora University cấp | Triển khai môi trường kiểm thử (Staging) và Production |

## 3. Vai trò và Trách nhiệm

Dự án có hai lớp người:

- **Ban quản lý dự án (người thật):** 4 thành viên Nhóm 3 (Trần Văn Nhân – trưởng nhóm, Trần Văn Lực, Nguyễn Vũ Hoàng Long, Trần Tiến Minh). Ban quản lý lập và duy trì tài liệu, kế hoạch, issue; phân công ở bảng mục 3.2.
- **Đội thực thi giả định (`Mô phỏng`):** 10 vai trò dưới đây, mỗi vai trò 1 người giả định. Đây là đội "làm phần mềm" trong kế hoạch: giờ công, đơn giá, owner của task và của rủi ro đều tính theo vai trò này. Không có 10 người thật; mọi số liệu thực hiện của đội (giờ làm, báo cáo, feedback, CR) là `Mô phỏng` và được ghi chữ `Mô phỏng` tại chỗ dùng.

**Kiểm tra hồ sơ học phần:** bốn thành viên thật review chéo tài liệu theo mục 3.2–3.3; không cần tìm thêm mười nhân sự hay xin chữ ký của vai trò giả định. Trong hồ sơ kế hoạch, BA/TL/QA là các góc nhìn nghiệp vụ/kỹ thuật/kiểm thử cần được đối chiếu, không phải bằng chứng có chuyên gia bên ngoài đã xác nhận. Reviewer ghi rõ phần đã kiểm, nguồn đối chiếu, nhận xét và giới hạn hiểu biết; không xác nhận vượt phần đã kiểm. Quyết định nội bộ của nhóm tuân theo mục 5.1; không thay xác nhận khách hàng hoặc kết quả triển khai thực tế.

Bằng chứng review là nhận xét và APPROVED thật trên PR, gắn revision đã kiểm; không bắt buộc ảnh chụp, chứng chỉ hay biên bản riêng nếu PR đã đủ nội dung. Giờ ước lượng có thể dựa trên giả định được giải thích, không được gọi là giờ đo thực tế. PR còn thiếu căn cứ phải yêu cầu sửa, không approve chỉ để đủ thủ tục.

### 3.1 Đội thực thi (`Mô phỏng`)

| STT | Vai trò | Trách nhiệm cốt lõi |
|---|---|---|
| 1 | Project Manager (PM) | Điều phối tiến độ chung, quản lý rủi ro, liên hệ khách hàng, chủ trì họp nhóm |
| 2 | Business Analyst (BA) | Khảo sát nghiệp vụ, lập đặc tả (SRS), xác nhận tiêu chí nghiệm thu UAT |
| 3 | UI/UX Designer | Thiết kế Design System, Wireframe, Prototype |
| 4 | Technical Lead (TL) | Kiến trúc hệ thống, lựa chọn công nghệ, review các thay đổi kỹ thuật quan trọng, gỡ vướng kỹ thuật. |
| 5 | Frontend Developer 1 | Lập trình màn hình/component theo mockup, phối hợp cùng FE2 chia màn hình phụ trách |
| 6 | Frontend Developer 2 | Lập trình màn hình/component theo mockup, phối hợp cùng FE1 chia màn hình phụ trách |
| 7 | Backend Developer 1 | Lập trình API, xử lý nghiệp vụ, viết Unit Test BE, phối hợp cùng BE2 chia module phụ trách |
| 8 | Backend Developer 2 | Lập trình API, xử lý nghiệp vụ, viết Unit Test BE, phối hợp cùng BE1 chia module phụ trách |
| 9 | QA/QC Engineer | Lập kế hoạch kiểm thử, thiết kế test case, điều phối kiểm thử chức năng và hồi quy |
| 10 | DevOps / Deployment Engineer | Cấu hình CI/CD, chuẩn bị môi trường, hỗ trợ kiểm thử và đóng gói bàn giao |

**Người thay thế khi vắng (áp dụng khi vắng từ 1 ngày làm việc; vắng từ 3 ngày làm việc PM ghi vào báo cáo tuần và có thể dùng giờ dự phòng `Q-11`):**

| Vai trò vắng | Người thay thế | Phạm vi được thay |
| --- | --- | --- |
| PM | BA | Điều phối, họp, nhận báo cáo; quyết định vượt ngưỡng Đỏ chờ PM hoặc Nhà tài trợ dự án |
| TL | BE1 | Review PR, quyết định kỹ thuật trong phạm vi một module; thay đổi kiến trúc/công nghệ dùng chung hoãn tới khi TL quay lại, trừ trường hợp chặn tiến độ thì PM quyết định sau khi nghe BE1 |
| BA | PM | Trả lời câu hỏi yêu cầu, tiếp nhận CR |
| UI/UX | FE1 | Chỉnh sửa giao diện nhỏ theo Design System sẵn có |
| FE1 ↔ FE2 | Người còn lại | Màn hình đang làm dở, review PR frontend |
| BE1 ↔ BE2 | Người còn lại | API/module đang làm dở, review PR backend |
| QA/QC | BA | Chạy kịch bản kiểm thử đã viết; QA xác nhận lại khi quay lại nếu là lỗi Nghiêm trọng |
| DevOps | TL | Build, triển khai staging |

### 3.2 Ban quản lý dự án: phụ trách tài liệu

Mỗi tài liệu có một người phụ trách chính. Người phụ trách giữ tài liệu đúng và cập nhật khi có CR; người khác vẫn được sửa qua PR. Với file Word/Excel, người phụ trách giữ cố định tên file, cập nhật sheet phiên bản/Change log và ghi rõ sheet hoặc mục đã đổi trong PR.

| Tài liệu | Thành viên phụ trách chính |
| --- | --- |
| team-charter.md | Trần Văn Nhân |
| 09-quality/quality-plan.md | Trần Văn Nhân |
| 10-product-management | Trần Văn Nhân |
| 11-governance | Trần Văn Nhân |
| Proposal.docx | Nguyễn Vũ Hoàng Long |
| master-plan.md, milestones-and-timeline.md, plans/master-schedule.xlsx | Nguyễn Vũ Hoàng Long |
| PRD (03-modules), Domain, Workflows | Trần Văn Lực |
| NFR, Nghiệm thu (06-acceptance), Kiến trúc, mẫu issue/PR (.github) | Trần Văn Lực |
| quotation.xlsx, plans/wbs.xlsx, plans/ngan-sach-noi-bo.xlsx | Trần Tiến Minh |
| risk-register.md, decision-log.md, docs/README.md | Trần Tiến Minh |

### 3.3 Tuyến review độc lập cho thành viên thật — đề xuất, chờ xác nhận

Ownership ở mục 3.2 không đồng nghĩa với việc đã nhận lời làm reviewer. Bảng dưới là **đề xuất chờ từng người xác nhận** nhận nhiệm vụ, khả năng sắp xếp thời gian và đủ chuyên môn cho phạm vi PR; không phải phân công đã được nhóm thống nhất. Reviewer phải là người khác tác giả và không tự approve phần do mình thực hiện. Nếu PR do người khác owner viết, chọn lại tuyến theo tác giả thực tế và phạm vi thay đổi.

| Tác giả thực tế | Reviewer chính đề xuất → reviewer dự phòng đề xuất | Cơ sở đối chiếu chuyên môn theo mục 3.2 |
| --- | --- | --- |
| Trần Văn Nhân | Trần Tiến Minh → Nguyễn Vũ Hoàng Long | Quản trị/chất lượng/product/charter: đối chiếu rủi ro, quyết định, ngân sách; dự phòng đối chiếu kế hoạch, mốc và cam kết Proposal. |
| Nguyễn Vũ Hoàng Long | Trần Tiến Minh → Trần Văn Nhân | Proposal/kế hoạch/lịch: đối chiếu WBS, báo giá, ngân sách; dự phòng đối chiếu quản trị và cổng chất lượng. |
| Trần Văn Lực | Trần Văn Nhân → Nguyễn Vũ Hoàng Long | PRD/NFR/nghiệm thu/kiến trúc/mẫu issue–PR: đối chiếu chất lượng, tiêu chí nghiệm thu và quy trình; dự phòng đối chiếu phạm vi Proposal và mốc kế hoạch. Phần kỹ thuật/bảo mật cần kiểm tra năng lực riêng, không suy ra từ ownership tài liệu. |
| Trần Tiến Minh | Nguyễn Vũ Hoàng Long → Trần Văn Nhân | Báo giá/WBS/ngân sách/rủi ro/Decision Log: đối chiếu kế hoạch và lịch; dự phòng đối chiếu quản trị, quyết định và kiểm soát chất lượng. |

Tác giả ghi phạm vi cần review và yêu cầu người được đề xuất nhận review trên PR. Người đó ghi phần có thể kiểm; nếu chưa hiểu hoặc không thể nhận, tác giả chuyển sang dự phòng và ghi lý do. Dự phòng không tự động kế nhiệm. Với PR nhiều phạm vi, bổ sung reviewer để bao phủ mọi phần cần kiểm. Khi cả hai chưa nhận/chưa kiểm được phạm vi, Trần Văn Nhân điều phối đề xuất người khác trong bốn thành viên; nếu là tác giả thì Nguyễn Vũ Hoàng Long điều phối. Không có reviewer độc lập kiểm được nội dung thì PR **Chờ review**, không merge; điều phối không có quyền miễn approval. Việc nhận review, nhận xét và kết luận có thể ghi trong cùng một review trên PR; không bắt buộc lập biểu mẫu xác nhận riêng.

**Phân biệt hai loại review:** PR hồ sơ SPM hiện tại được thành viên thật kiểm tra theo yêu cầu, AC, kiến trúc, phép tính và lịch; phần kiến trúc/công nghệ dùng chung/bảo mật/nhiều module phải có đối chiếu góc nhìn TL, ghi người kiểm, nguồn, kết luận và giới hạn. Đây là review kế hoạch mô phỏng, không phải chứng nhận an toàn phần mềm hoặc xác nhận của chuyên gia bên ngoài; không yêu cầu chứng chỉ hay ảnh minh chứng năng lực. Reviewer cần hiểu và kiểm được phần nhận review; chưa kiểm được thì ghi rõ, bổ sung người kiểm hoặc giữ **Chờ review**, không approve hình thức. Với PR mã nguồn/triển khai thực tế, vẫn áp dụng review kỹ thuật TL và kiểm thử phù hợp; review tài liệu hoặc nhãn TL `Mô phỏng` không thay thế qualified security review hay kết quả kiểm thử thực tế.

## 4. Quy tắc hoạt động và Phối hợp nhóm

### 4.1 Giờ làm việc & Cam kết tiến độ

- **Khung giờ làm việc chung:** 20h00–22h00 các ngày trong tuần (linh hoạt theo lịch cá nhân).
- **Cam kết deadline:** thành viên tự quản lý tiến độ task; Nếu có nguy cơ chậm deadline, thành viên phải thông báo cho PM ngay khi phát hiện, ưu tiên trước deadline 24–48 giờ.
- **Báo cáo công việc:** cập nhật trạng thái issue trên GitHub Projects (To do/Doing/Review/QA verify/Done) trước 22h00 hàng ngày.
- **Quy chuẩn Git:** nhánh sử dụng định dạng *feature/[task-id]-[short-description]* hoặc bugfix/[task-id]-[short-description], sử dụng lowercase và kebab-case. Mọi Pull Request vào nhánh chính phải được ít nhất một reviewer có đủ chuyên môn trong phạm vi liên quan review và approve trước khi merge. Thay đổi ảnh hưởng kiến trúc hệ thống, công nghệ dùng chung, bảo mật hoặc nhiều module phải được đối chiếu góc nhìn TL; cách áp dụng cho hồ sơ SPM và mã nguồn/triển khai thực tế được phân biệt tại mục 3.3.
- **Chuẩn hoàn thành (DoD):** task chỉ tính là xong khi code chạy đúng chức năng, vượt qua kiểm thử cơ bản (Unit Test/QA verify) và tài liệu liên quan đã cập nhật.

### 4.2 Chuẩn mực giao tiếp & Họp nhóm

- **Thời gian phản hồi (SLA):** kênh chung phản hồi trong vòng 6–12 giờ; kênh khẩn cấp/tag trực tiếp phản hồi trong vòng 1–2 giờ.
- **Họp định kỳ:** 1 buổi/tuần vào tối Chủ Nhật. PM gửi Agenda trước 4 giờ. Vắng mặt phải báo trước tối thiểu 2 giờ.
- **Biên bản họp:** luân phiên ghi biên bản, ghi rõ Action Items, người chịu trách nhiệm và deadline.

### 4.3 Quy trình thực hiện công việc

Mọi task trong dự án được thực hiện theo quy trình chung:

1. **Nhận task:** Thành viên nhận issue được gán (Assignee) trên GitHub, kiểm tra mô tả, hạn, FR liên quan và điều kiện hoàn thành. Issue nằm ở cột **To do**.
2. **Bắt đầu thực hiện:** Thành viên chuyển issue từ **To do → Doing**. Nếu yêu cầu chưa rõ, phải trao đổi với người phụ trách liên quan trước khi thực hiện.
3. **Thực hiện và cập nhật:** Thành viên thực hiện công việc theo trách nhiệm của vai trò được giao và cập nhật tiến độ bằng comment trong issue. Với task lập trình, code được thực hiện trên branch riêng theo Git convention của nhóm.
4. **Review và kiểm thử:** Khi tạo Pull Request (có `Closes #<issue>`), chuyển issue sang **Review**. Khi PR được approve và merge vào nhánh tích hợp, chuyển sang **QA verify** để QA/QC kiểm tra trên môi trường test.
5. **Hoàn thành:** QA/QC (hoặc người có thẩm quyền với task không phải code) chuyển issue sang **Done** và đóng issue khi đạt Definition of Done ([quality-plan.md mục 5](../09-quality/quality-plan.md#5-definition-of-done-dod--tiêu-chuẩn-hoàn-thành)). Lỗi phát hiện ở QA verify: chuyển về **Doing**.

**Luồng chung đối với development task:**

To do → Doing → Review → QA verify → Done (5 trạng thái, là cột của GitHub Projects; kế hoạch quản trị và kế hoạch chất lượng dùng đúng bộ này)

***Lưu ý:*** Đối với non-development task, bước review/verification được thực hiện bởi người có thẩm quyền tương ứng với vai trò và deliverable.

### 4.4 Kênh liên hệ và xử lý chuyển cấp

Khi gặp vấn đề trong quá trình làm việc, thành viên ưu tiên liên hệ với người phụ trách trực tiếp của lĩnh vực trước khi chuyển vấn đề lên cấp cao hơn.

| Vấn đề | Liên hệ đầu tiên | Người xử lý tiếp theo |
|---|---|---|
| Yêu cầu nghiệp vụ | Business Analyst | Project Manager (PM) |
| UI/UX / Design | UI/UX Designer | Project Manager |
| Frontend / Component | Frontend Developer phụ trách | Technical Lead |
| Backend / API | Backend Developer phụ trách | Technical Lead |
| Kiến trúc / Vấn đề kỹ thuật | Technical Lead | Project Manager |
| Testing / Quality / Bug | QA/QC Engineer | Technical Lead / Project Manager |
| Git / Pull Request | Technical Lead | Project Manager |
| CI/CD / Server / Deployment | DevOps Engineer | Technical Lead / Project Manager |
| Task / Deadline / Phân công | Project Manager | — |
| Conflict giữa thành viên | Trao đổi trực tiếp giữa các bên | Project Manager |

*Các trao đổi được thực hiện trên Discord. Nếu vấn đề ảnh hưởng đến task, tiến độ hoặc quyết định kỹ thuật, kết quả trao đổi phải được ghi vào issue GitHub liên quan hoặc [decision-log.md](decision-log.md).*

## 5. Quy trình ra quyết định và Giải quyết mâu thuẫn

### 5.1 Cơ chế ra quyết định

- **Cấp kỹ thuật/module:** người phụ trách trực tiếp module đó (FE1/FE2 với component được giao, BE1/BE2 với API/module được giao) có quyền quyết định giải pháp triển khai; TL quyết định các vấn đề kiến trúc ảnh hưởng toàn hệ thống.
- **Cấp ảnh hưởng nhiều bên:** thảo luận tập thể trong buổi họp. Ban quản lý (4 thành viên thật) biểu quyết, cần tối thiểu 3/4 đồng thuận. Trong kịch bản `Mô phỏng`, ý kiến của các vai trò đội thực thi liên quan được PM tổng hợp trước khi biểu quyết.
- **Trường hợp bế tắc hoặc khẩn cấp:** PM là người quyết định cuối cùng. Mọi thay đổi lớn được ghi vào [decision-log.md](decision-log.md).

### 5.2 Quy trình 3 bước giải quyết xung đột

- Bước 1 — Đối thoại trực tiếp: hai bên bất đồng trao đổi trực tiếp, tôn trọng, trong vòng 24 giờ.
- Bước 2 — Thảo luận tập thể: nếu không đồng thuận, đưa ra buổi họp nhóm gần nhất.
- Bước 3 — Phân xử bởi PM: PM lắng nghe các bên, đánh giá tác động tiến độ/chất lượng và đưa ra quyết định cuối cùng.

## 6. Trách nhiệm và Chế tài xử lý vi phạm

*Nhóm kỳ vọng: tỷ lệ hoàn thành task đúng hạn ≥85%, tham gia họp đầy đủ ≥90%, tuân thủ SLA phản hồi 100%. Đây là kỳ vọng chung để cả nhóm tự đánh giá, không phải hệ thống theo dõi hiệu suất chính thức.*

Áp dụng đối với vi phạm lặp lại (trễ deadline không báo trước, vắng họp không lý do, không cập nhật tiến độ):

- Lần 1 — Nhắc nhở riêng: PM trao đổi trực tiếp, làm rõ khó khăn và nhắc lại cam kết.
- Lần 2 — Ghi nhận biên bản: nêu trong họp nhóm và ghi chính thức vào biên bản.
- Lần 3 — Tái cấu trúc công việc: PM điều chỉnh/tái phân bổ task; ghi nhận vào đánh giá cuối dự án.

### Kiểm soát approval trước merge

Rà soát cập nhật ngày **29/11/2026** ghi nhận khoảng trống lịch sử ở **#199/#202** và các PR đã merge sau đó: **#203 (25/11/2026 14:26 UTC), #204 (25/11/2026 15:14 UTC), #205 (28/11/2026 14:32 UTC)**. Kết quả kiểm tra mới nhất của cả năm PR là `reviews=[]`: không có recorded approval dù quy tắc Git yêu cầu reviewer đủ chuyên môn approve trước merge. Không tự điền/backdate approval; review sau merge chỉ là rà soát khắc phục, không thể phê duyệt hồi tố hoặc biến lịch sử thành đã tuân thủ. Checks tự động đạt hay việc có người merge không phải human approval.

**Cổng thủ công bắt buộc cho PR tiếp theo:**

1. Tác giả đề xuất reviewer chính/dự phòng theo mục 3.3, ghi phạm vi và người thật nhận review; chỉ nhận nhiệm vụ chưa phải approval. Khi chưa có người kiểm được nội dung, giữ **Chờ review**.
2. Reviewer độc lập kiểm tra diff và bằng chứng liên quan trên revision mới nhất, ghi nguồn/mục đã kiểm, nhận xét, kết luận và giới hạn; chỉ ghi **APPROVED** khi nội dung đủ căn cứ. GitHub lưu người review, SHA và thời điểm; không bắt buộc ảnh chụp. Phần kỹ thuật áp dụng phân biệt hồ sơ SPM và triển khai thực tế tại mục 3.3. Tác giả không tự approve.
3. Người thực hiện thao tác merge chịu trách nhiệm kiểm tra ngay trước merge: ít nhất một approval hợp lệ của người khác tác giả, đủ chuyên môn và bao phủ phạm vi cần kiểm; đúng SHA/revision mới nhất; không còn yêu cầu sửa chưa xử lý; các checks bắt buộc đã đạt. Ghi tên người merge, SHA đã kiểm, link/thời điểm approval và kết quả gate trong PR. Có commit mới thì yêu cầu review/approval lại trên revision mới, không dùng approval cũ thay thế. Thiếu bất kỳ bằng chứng bắt buộc nào thì **không merge**.

Trần Văn Nhân theo dõi cổng thủ công và báo cáo thiếu sót; người merge vẫn chịu trách nhiệm kiểm tra từng PR. Không khẳng định branch protection đã bật: lần kiểm tra protection trả `404` chưa đủ kết luận trạng thái bảo vệ, còn rulesets trả danh sách rỗng. Cổng trên không dựa vào cơ chế chặn tự động; cấu hình bảo vệ nhánh cần được cho phép riêng, không thực hiện trong đợt sửa local.
