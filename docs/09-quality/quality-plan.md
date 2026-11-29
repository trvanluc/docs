# KẾ HOẠCH QUẢN LÝ CHẤT LƯỢNG

**QUALITY MANAGEMENT PLAN | DỰ ÁN UNISUPPORT – STUDENT SUPPORT MANAGEMENT SYSTEM**

Đơn vị thực hiện: Nhóm 3

## Mục đích và phạm vi

Kế hoạch này mô tả cách nhóm dự án bảo đảm hệ thống UniSupport đạt chất lượng trong suốt quá trình phát triển cho đến khi bàn giao cho Aurora University. Kế hoạch áp dụng cho ba phân hệ Student Portal, Staff Operations, Management Dashboard và các chức năng dùng chung như đăng nhập, phân quyền, thông báo, file đính kèm và nhật ký thao tác.

Mọi yêu cầu về sản phẩm được lấy từ tài liệu yêu cầu sản phẩm (PRD) và bản thiết kế đã thống nhất; kế hoạch này không đặt thêm yêu cầu mới cho sản phẩm. Kế hoạch quy định các nguyên tắc chất lượng, chỉ số đo lường, cổng chất lượng và các quy trình đảm bảo chất lượng, kiểm soát chất lượng, xử lý lỗi, xử lý sự cố, cải tiến chất lượng áp dụng trong toàn bộ vòng đời dự án.

## 1. Hoạch định chất lượng (Quality Planning – Plan)

### 1.1. Nguyên tắc chất lượng

Mọi thành viên dự án tuân thủ các nguyên tắc sau:

1. **Kiểm soát liên tục:** mỗi kết quả công việc phải qua các cổng chất lượng tại mục 1.4 trước khi chuyển sang bước tiếp theo.
2. **Tuân thủ yêu cầu:** sản phẩm được xây dựng đúng PRD và thiết kế đã thống nhất. Mọi điểm chưa rõ về yêu cầu được BA làm rõ trước khi thực hiện.
3. **Review bắt buộc:** mã nguồn chỉ được gộp vào nhánh chính sau khi được ít nhất một thành viên khác review và chấp thuận.
4. **Bao phủ kiểm thử:** mỗi yêu cầu trong PRD có test case tương ứng, bao gồm trường hợp hợp lệ, dữ liệu không hợp lệ và truy cập trái quyền.
5. **Kiểm tra độc lập:** người thực hiện không tự review mã nguồn và không tự xác nhận hoàn thành công việc của mình.
6. **Ưu tiên theo mức độ:** lỗi được xử lý theo mức độ nghiêm trọng; lỗi nghiêm trọng được ưu tiên trước các công việc khác.
7. **Đánh giá dựa trên số liệu:** chất lượng được đánh giá qua các chỉ số đo lường tại mục 1.3.

### 1.2. Vai trò và trách nhiệm

Chất lượng là trách nhiệm chung của cả nhóm. Bảng dưới đây nêu phần việc liên quan đến chất lượng của từng vai trò, theo cơ cấu tổ chức tại Team Charter.

| Vai trò | Trách nhiệm về chất lượng |
|---|---|
| Project Manager (PM) | Kết luận đánh giá chất lượng cuối mỗi mốc và trước khi bàn giao. Quyết định các thay đổi về phạm vi. |
| Business Analyst (BA) | Bảo đảm PRD chính xác và nhất quán. Giải đáp khi có thắc mắc về tiêu chí chấp nhận. Rà soát test case đối chiếu với PRD và đối chiếu kết quả nghiệp vụ trước khi đóng issue. Xác nhận kết quả kiểm thử nghiệm thu và kết quả đo các chỉ tiêu thành công. Phân định một vấn đề là lỗi hay là yêu cầu thay đổi. |
| QA/QC Engineer | Xây dựng test case. Kiểm tra và xác nhận từng issue trước khi đóng. Ghi nhận và phân loại lỗi, kiểm thử lại sau khi sửa. Đo các chỉ tiêu thành công. Lập biên bản đánh giá chất lượng cuối mỗi mốc và báo cáo chất lượng. |
| Technical Lead (TL) | Review các thay đổi ảnh hưởng đến kiến trúc, bảo mật hoặc nhiều module. Quyết định khi có bất đồng về mức độ của lỗi kỹ thuật. |
| Frontend / Backend Developer | Tự kiểm tra sản phẩm của mình theo tiêu chí chấp nhận trước khi gửi review. Lập trình viên backend viết Unit Test. Review chéo mã nguồn của nhau và sửa các lỗi được giao. |
| UI/UX Designer | Đối chiếu giao diện với thiết kế trước khi đóng issue; kiểm tra giao diện hiển thị tốt trên máy tính và điện thoại, có đủ tiếng Việt và tiếng Anh, và thông báo lỗi rõ ràng. |
| DevOps Engineer | Duy trì môi trường kiểm thử ổn định, ghi lại phiên bản được kiểm thử, hỗ trợ kiểm tra độ ổn định và kiểm tra hệ thống sau khi triển khai. |

### 1.3. Chỉ số đánh giá chất lượng

Số liệu được lấy từ GitHub (issue, lỗi, Pull Request) và kết quả kiểm thử; QA/QC tổng hợp hằng tuần và cuối mỗi mốc.

| Chỉ số | Cách đo | Ngưỡng đạt |
|---|---|---|
| Mức độ bao phủ PRD | Số tiêu chí chấp nhận (AC) trong PRD đã có test case chạy đạt, chia cho tổng số AC của phạm vi kiểm tra. Mỗi quyền trong ma trận phân quyền có test cho cả trường hợp được phép và bị từ chối. | 100% AC của issue trước khi đóng; 100% AC của toàn bộ FR khi bàn giao. |
| Lỗi nghiêm trọng đang mở | Số lỗi mức nghiêm trọng chưa được khắc phục (định nghĩa tại mục 2.2). | 0 khi kết thúc mỗi mốc và khi bàn giao. |
| Bảo mật và phân quyền | Số lần truy cập thành công vào Ticket, file hoặc chức năng ngoài phạm vi quyền khi kiểm thử phân quyền (chỉ tiêu SM-07); số mật khẩu được lưu ở dạng đọc được. | 0 trường hợp. |
| Chỉ tiêu thành công SM-01 đến SM-07 | Đo theo phương pháp trong PRD, dùng dữ liệu giả lập và kết quả đúng được tính trước. | Đạt ngưỡng của từng chỉ tiêu. |
| PR được review trước khi gộp (mã nguồn và tài liệu) | Số PR đã gộp có recorded APPROVED trước merge của reviewer độc lập đủ chuyên môn trên revision cuối, chia cho tổng PR đã gộp trong kỳ và phạm vi báo cáo; ghi rõ kỳ, danh sách PR, tử số/mẫu số và link/thời điểm/SHA review. | Mục tiêu 100%; không phải kết quả đã đạt. Không có PR trong kỳ: ghi N/A, không ghi 100%. |
| Hiệu năng | Theo `NFR-PERF-02` và `NFR-PERF-03` (nơi gốc: `05-non-functional-requirements/performance.md`), chạy bằng kịch bản TS-NFR-01. | Đạt ngưỡng ghi ở `NFR-PERF-02`, `NFR-PERF-03`. |
| Lỗi phát hiện sau khi đã đóng issue | Số lỗi tìm thấy trong chức năng đã được xác minh và đóng, chia cho tổng số lỗi của mốc. | Không quá 10%. |
| Lỗi phải mở lại sau khi sửa | Số lỗi chưa đạt ở lần kiểm thử lại đầu tiên, chia cho tổng số lỗi đã sửa trong mốc. | Không quá 10%. |

Ngưỡng hiệu năng (`NFR-PERF-02`) và các ngưỡng về lỗi phát hiện sau khi đóng issue, lỗi phải mở lại là mục tiêu kiểm soát nội bộ của nhóm dự án, không thuộc tiêu chí nghiệm thu của Aurora University. Các ngưỡng này được rà soát lại khi kết thúc MS-01 dựa trên số liệu thực tế; mọi điều chỉnh do PM quyết định và được ghi vào [Decision Log](../08-project/decision-log.md).

**Bằng chứng review hiện có, cập nhật 29/11/2026:** #199/#202 và #203 (merge 25/11 14:26 UTC), #204 (25/11 15:14 UTC), #205 (28/11 14:32 UTC), đều năm 2026, có kết quả kiểm tra mới nhất `reviews=[]`. Trong tập năm PR này, số PR có recorded approval trước merge là **0/5**, không phải kết quả của toàn repo hoặc toàn kỳ chưa thống kê. Giữ nguyên mục tiêu 100%; chưa đủ dữ liệu kỳ báo cáo thì ghi **Chưa đủ dữ liệu**, không tự suy ra tỷ lệ toàn kỳ. Không loại PR thiếu approval khỏi mẫu số để đạt ngưỡng. Checks và merge không chứng minh đã review; review sau merge là khắc phục, không làm tăng tử số review trước merge của lịch sử.

### 1.4. Cổng chất lượng

Các cổng dưới đây là quy tắc bắt buộc đối với mọi hạng mục công việc (issue). Hạng mục không đáp ứng quy tắc của cổng được trả lại người thực hiện và không chuyển sang bước tiếp theo. Với hồ sơ học phần, cổng Merge áp dụng thật cho bốn thành viên; các cổng phát triển/triển khai/nghiệm thu mô tả kế hoạch của đội thực thi `Mô phỏng`, không xác nhận nhóm đã chạy phần mềm. Review hồ sơ là kiểm căn cứ và tính nhất quán; không cần ảnh chụp hoặc chữ ký của nhân sự giả định.

| Cổng | Quy tắc đi tiếp | Người thực hiện / bằng chứng |
|---|---|---|
| Trước khi phát triển (Definition of Ready) | Yêu cầu và tiêu chí chấp nhận (AC) trong PRD rõ ràng, không mâu thuẫn; có luồng ngoại lệ, quy tắc phân quyền và thiết kế giao diện. | BA xác nhận yêu cầu; QA/QC xác nhận kiểm thử được. Bằng chứng: issue có AC và liên kết PRD. |
| Trước khi gộp PR mã nguồn hoặc tài liệu (Merge) | Ít nhất một reviewer độc lập đủ chuyên môn APPROVED trên revision mới nhất trước merge; yêu cầu sửa đã xử lý. Với mã nguồn: Unit Test đạt, đúng PRD và thiết kế. | Reviewer thật ghi phần đã kiểm, nguồn, nhận xét, kết luận và giới hạn; lưu link review, SHA và thời điểm. Hồ sơ SPM được bốn thành viên kiểm chéo, không cần ảnh/chứng chỉ hoặc chữ ký của nhân sự giả định. Phần kiến trúc/công nghệ dùng chung/bảo mật/nhiều module phải đối chiếu góc nhìn TL theo Charter mục 3.3; không gọi review hồ sơ là kiểm định bảo mật. Với mã nguồn/triển khai thực tế vẫn cần review kỹ thuật và kiểm thử phù hợp. Người merge ghi gate thủ công; commit mới phải review/approve lại, thiếu bằng chứng thì Chờ review, không merge. |
| Trước khi triển khai (Deploy) | Unit Test và kiểm thử tích hợp chạy đạt đầy đủ trên bản build; không còn lỗi nghiêm trọng đang mở. | DevOps triển khai; QA/QC xác nhận kết quả kiểm thử. |
| Trước khi đóng issue (Definition of Done) | Toàn bộ AC được kiểm chứng; kết quả đúng PRD và thiết kế; đáp ứng DoD tại mục 5. | QA/QC xác minh và cập nhật RTM; BA, UI/UX đối chiếu. |
| Trước khi bàn giao | Kiểm thử hồi quy toàn bộ đạt; các chỉ số tại mục 1.3 đạt ngưỡng; không còn lỗi nghiêm trọng. | QA/QC báo cáo kiểm thử; PM đối chiếu phạm vi; Aurora University nghiệm thu. |

Tuyến tác giả → reviewer chính → dự phòng của bốn thành viên thật là đề xuất **chờ xác nhận** tại [Team Charter mục 3.3](../08-project/team-charter.md#33-tuyến-review-độc-lập-cho-thành-viên-thật--đề-xuất-chờ-xác-nhận). Người phụ trách tài liệu chất lượng Trần Văn Nhân theo dõi việc xác nhận và bằng chứng trên PR; người thực hiện merge chịu trách nhiệm gate theo [kiểm soát approval](../08-project/team-charter.md#kiểm-soát-approval-trước-merge) và mẫu PR. Không tự approve; chưa tìm được người độc lập đủ chuyên môn thì giữ pending, kể cả review bảo mật bắt buộc. Không coi ownership là nhận nhiệm vụ, không tuyên bố cơ chế chặn tự động đã bật.

Cuối mỗi mốc trong Master Schedule, QA/QC tổng hợp kết quả qua cổng và các chỉ số thành biên bản đánh giá chất lượng của mốc; PM kết luận mốc đạt hoặc chưa đạt.

## 2. Đảm bảo chất lượng (Quality Assurance – Do)

Đảm bảo chất lượng tập trung vào quy trình làm việc, nhằm phát hiện và xử lý các điểm chưa rõ hoặc sai sót trước khi chúng trở thành lỗi trong sản phẩm.

### 2.1. Quy trình và trách nhiệm

| Thời điểm | Hoạt động | Người thực hiện / kiểm chứng |
|---|---|---|
| Trước khi phát triển | Rà soát PRD, AC, luồng ngoại lệ, phân quyền và điều kiện Definition of Ready; lập test case từ AC. | BA, QA/QC; UI/UX cung cấp thiết kế; Developer làm rõ điểm triển khai |
| Khi phát triển | Developer tự kiểm tra theo AC, viết Unit Test, tạo Pull Request; kiểm tra xử lý lỗi và không để lộ thông tin bí mật. | Developer; QA/QC theo dõi việc áp dụng checklist review |
| Trước khi gộp / triển khai | Review thay đổi, kết quả test liên quan, cấu hình và thông tin nhạy cảm; kiểm tra quyền truy cập ở phía máy chủ. | Người review; TL với thay đổi quan trọng; QA/QC kiểm tra kết quả test liên quan |
| Cuối mỗi mốc | Đối chiếu AC, cập nhật RTM, kiểm tra ngẫu nhiên issue đã đóng; tổng hợp lỗi và các điểm cần cải tiến. | QA/QC tổng hợp; PM đối chiếu phạm vi và kết luận |

### 2.2. Quy trình xử lý lỗi

Mọi lỗi phát hiện trong quá trình kiểm thử được ghi nhận thành issue trên GitHub, gắn nhãn "bug" và liên kết với issue chức năng liên quan. Issue lỗi gồm các thông tin: yêu cầu liên quan trong PRD, mức độ nghiêm trọng, môi trường và phiên bản kiểm thử, các bước tái hiện, kết quả mong đợi, kết quả thực tế và bằng chứng.

**Mức độ lỗi:** lỗi được phân thành hai mức, thống nhất với tiêu chí đánh giá lỗi trong PRD và Master Schedule.

| Mức độ | Định nghĩa và ví dụ | Cách xử lý |
|---|---|---|
| Lỗi nghiêm trọng | Lỗi làm gián đoạn chức năng chính: luồng chính không thực hiện được hoặc cho kết quả sai so với PRD, làm mất dữ liệu, hoặc cho phép truy cập dữ liệu ngoài quyền. Ví dụ: sinh viên không tạo được Ticket; nhân viên xem được Ticket của phòng ban khác; số Ticket quá hạn trên Dashboard bị sai. | Được ưu tiên xử lý trước các công việc khác. Issue liên quan không được đóng và sản phẩm không được bàn giao khi lỗi chưa được khắc phục. |
| Lỗi thông thường | Lỗi không ảnh hưởng chức năng chính: kết quả nghiệp vụ vẫn đúng nhưng cách hiển thị hoặc thao tác chưa tốt. Ví dụ: thông báo lỗi chưa chỉ rõ trường cần sửa; một nhãn chưa có bản tiếng Anh; lỗi chính tả, căn lề. | Được ghi nhận và lập kế hoạch khắc phục. Mốc vẫn được kết thúc nếu lỗi đã có người phụ trách và thời hạn khắc phục. |

**Các bước xử lý một lỗi:**

1. **Ghi nhận và phân loại.** QA/QC tạo issue lỗi và xác định mức độ theo ảnh hưởng thực tế. Khi có bất đồng về mức độ, TL quyết định đối với lỗi kỹ thuật, BA quyết định đối với vấn đề về cách hiểu yêu cầu. Trường hợp hệ thống hoạt động đúng PRD, BA xác nhận không phải lỗi; nếu cần thay đổi yêu cầu, đề xuất được xử lý theo quy trình kiểm soát thay đổi.
2. **Sửa lỗi.** PM hoặc TL phân công người sửa. Bản sửa được thực hiện trên nhánh riêng và được review trước khi gộp.
3. **Kiểm thử lại.** Sau khi bản sửa được gộp, QA/QC thực hiện lại các bước tái hiện và kiểm thử hồi quy các chức năng liên quan.
4. **Đóng hoặc mở lại.** Nếu đạt, QA/QC ghi phiên bản đã kiểm tra và đóng issue lỗi. Nếu chưa đạt, issue được mở lại và chuyển cho người sửa kèm bằng chứng mới.

Chỉ lỗi thông thường mới được phép quyết định không khắc phục; PM ghi rõ lý do và đưa lỗi vào danh sách lỗi tồn đọng trong hồ sơ bàn giao. Lỗi quá thời hạn xử lý hoặc có bất đồng được QA/QC báo cáo lên TL hoặc PM theo tuyến chuyển cấp trong Team Charter.

### 2.3. Quy trình xử lý sự cố

Sự cố là sự kiện làm gián đoạn hoặc gây ảnh hưởng đến hệ thống đang vận hành, bao gồm: môi trường ngừng hoạt động, triển khai thất bại, dữ liệu bị mất hoặc sai lệch, dữ liệu bị truy cập trái quyền. Quy trình áp dụng cho môi trường kiểm thử chung, môi trường bàn giao và trong thời gian bảo hành 30 ngày.

1. **Báo sự cố.** Người phát hiện báo ngay trên kênh khẩn cấp của nhóm, nêu thời điểm, hiện tượng và phạm vi ảnh hưởng, rồi ghi thành issue lỗi mức nghiêm trọng.
2. **Đánh giá và thông báo.** TL xác định phạm vi ảnh hưởng và người xử lý. PM thông báo cho các bên bị ảnh hưởng; sự cố trên môi trường bàn giao hoặc trong thời gian bảo hành được báo cho Aurora University.
3. **Khôi phục hoạt động.** DevOps khôi phục hệ thống trước khi khắc phục nguyên nhân, ví dụ quay về phiên bản ổn định gần nhất. Với sự cố truy cập trái quyền, quyền truy cập liên quan được chặn ngay.
4. **Khắc phục nguyên nhân.** Nguyên nhân gốc được khắc phục theo quy trình xử lý lỗi tại mục 2.2, gồm review, kiểm thử lại và kiểm thử hồi quy.
5. **Đóng sự cố và rút kinh nghiệm.** Nguyên nhân, cách khắc phục và biện pháp phòng ngừa được ghi vào issue và đưa vào nội dung rút kinh nghiệm tại mục 4.

### 2.4. Môi trường và dữ liệu kiểm thử

Việc kiểm thử được thực hiện trên môi trường kiểm thử nội bộ do DevOps duy trì. Phiên bản cuối cùng được kiểm tra lại trên môi trường bàn giao. Mỗi lần kiểm thử đều ghi lại phiên bản hệ thống, trình duyệt và thiết bị đã sử dụng.

Theo PRD, môi trường kiểm thử chỉ sử dụng dữ liệu giả lập, không dùng thông tin cá nhân thật. Bộ dữ liệu đại diện cho quy mô khoảng 3.000 sinh viên, có đủ ba nhóm người dùng và ít nhất hai phòng ban để kiểm tra được việc phân quyền. Bắt buộc có cặp cùng nhóm/scope khác cờ chức năng, assignee/không assignee, trước/sau cấp–thu hồi trong phiên mở, quản trị cuối cùng, mỗi trạng thái và truy cập trực tiếp; mẫu cụ thể tại [test-scenarios mục 6](../06-acceptance/test-scenarios.md#6-bộ-mẫu-quyền-phạm-vi-và-trạng-thái). Với các chỉ tiêu cần so sánh số liệu, QA/QC tính trước kết quả đúng từ bộ dữ liệu rồi đối chiếu với số liệu hệ thống hiển thị.

## 3. Kiểm soát chất lượng (Quality Control – Check)

Kiểm soát chất lượng là kiểm tra trực tiếp sản phẩm để phát hiện lỗi. Việc kiểm thử được chia thành ba trọng tâm theo tiến trình dự án. Mỗi test case đều ghi rõ yêu cầu hoặc kịch bản mà nó kiểm tra và được cập nhật vào ma trận truy xuất yêu cầu (RTM).

### 3.1. Trọng tâm 1 — Kiểm thử trong quá trình phát triển (MS-01…MS-05)

**Nghiệm thu tăng dần; phương án effort 1.4 chờ nhóm thật kiểm chéo theo [Master Plan — effort cho test, regression và sửa lỗi](../08-project/master-plan.md#effort-cho-test-regression-và-sửa-lỗi) và [ngân sách/dự phòng](../08-project/master-plan.md#dự-phòng-cho-thay-đổi-và-rủi-ro):** MS-01 kiểm audit nền tảng bằng TS-AUTH-05 qua bằng chứng kỹ thuật chỉ đọc được DevOps/TL cấp quyền và che dữ liệu nhạy cảm; không yêu cầu UI tra soát (MS-05, TS-MGT-03/09). Thông báo/lịch sử: MS-02 tạo/tiếp nhận/đọc (TS-STU-03/04), MS-03 bổ sung/Transfer (TS-STU-15), MS-04 resolve/reopen/close và regression đầy đủ (TS-STU-16). Mỗi mốc chỉ đòi sự kiện/chức năng đã xây; kết quả sớm không được diễn giải là đã đạt AC toàn vòng đời. Cấp/thu hồi cấu hình ở MS-01 (TS-MGT-11), thực thi cờ Ticket được kiểm tại mốc chức năng nguồn MS-02/03/04, cờ tra soát/lưu trữ/xuất báo cáo được kiểm ở MS-05 (TS-MGT-03/04/06/09/11), rồi regression MS-06. Giữ 187 AC/54 TS/58 parent task; phương án 1.4 có 1.033h tổng/633,75h chức năng (gồm 22h kỹ thuật), 339.384.250 VNĐ. Regression MS-01…MS-05 giữ 3,5/6,5/9,25/11,5/13h, là họ TS tích lũy chỉ kiểm phần AC/chức năng sẵn có từng mốc; không tuyên bố toàn TS-MGT-11 hoàn tất ở MS-01. Regression sau FIX là lượt trên build riêng, không tính trùng initial QA/REL/system/UAT. Nhóm thật phải kiểm chéo căn cứ cả phần đánh giá lại và giữ phân bổ nguồn, không phải chuyên gia/nhân sự giả định ký. Trước lần gửi đầu, thay đổi effort/giá/lịch là revision nội bộ; sau gửi Proposal hoặc có cam kết hai bên, thay đổi cam kết qua CR. Mô phỏng / Dự thảo / chưa gửi/chưa duyệt.

- **Developer:** viết Unit Test cho các xử lý nghiệp vụ quan trọng như tính thời hạn, chuyển trạng thái Ticket và kiểm tra quyền; tự kiểm tra theo tiêu chí chấp nhận trước khi gửi review.
- **QA/QC:** kiểm tra từng issue theo tiêu chí chấp nhận của issue đó; khi các chức năng của một luồng nghiệp vụ hoàn thành, kiểm thử tích hợp luồng đó; cuối mỗi mốc, chạy các test case của mốc và chạy lại các chức năng của giai đoạn trước để bảo đảm không bị ảnh hưởng (kiểm thử hồi quy).
- **Các trường hợp cần kiểm tra:** dữ liệu hợp lệ; thiếu thông tin bắt buộc; giá trị ở ngưỡng giới hạn, ví dụ file đúng 10 MB; thao tác lặp lại; người dùng thử truy cập dữ liệu của vai trò hoặc phòng ban khác; chuyển trạng thái Ticket không đúng quy tắc.
- **Bằng chứng:** tiêu chí chấp nhận được đánh dấu kèm ảnh chụp hoặc kết quả kiểm thử; mã nguồn đã được review.

### 3.2. Trọng tâm 2 — Kiểm thử toàn hệ thống trước bàn giao

- **Kiểm thử đầu cuối:** chạy toàn bộ vòng đời một Ticket, từ khi sinh viên gửi đến khi Ticket được đóng, qua đủ các luồng nghiệp vụ; kiểm tra dữ liệu xử lý được phản ánh đúng trên Dashboard và báo cáo.
- **Kiểm thử chức năng:** chạy lại toàn bộ test case của các FR trên phiên bản bàn giao; mỗi test case không đạt phải có issue lỗi tương ứng.
- **Kiểm thử phân quyền:** với mỗi quyền trong ma trận phân quyền của PRD, kiểm tra cả trường hợp được phép và trường hợp bị từ chối; thử truy cập Ticket, file đính kèm và chức năng quản trị ngoài phạm vi qua giao diện, đường dẫn trực tiếp và API.
- **Kiểm thử hồi quy:** chạy lại các chức năng liên quan sau mỗi lần sửa lỗi nghiêm trọng, và chạy toàn bộ trên phiên bản bàn giao.
- **Kiểm tra độ ổn định:** thực hiện các thao tác chính trên bộ dữ liệu kiểm thử, bảo đảm hệ thống không bị treo và không có lỗi làm gián đoạn.
- **Kiểm tra sau triển khai:** xác nhận hệ thống truy cập được và các luồng chính hoạt động trên môi trường bàn giao.

**Coverage/đầu ra theo build (1.4):** ngân sách có 64 case recipes inspectable, gồm dữ liệu/tiền điều kiện/thao tác/kết quả và phần được tái dùng; số lượng không thay kết quả kiểm thử. TEST-01/REG-01 dự toán 54 gói gồm 53 TS trước triển khai + preflight readiness của TS-NFR-06. Phần smoke sau DEP-01 và inventory bàn giao của TS-NFR-06 nằm ở DOC-01 QA 2h (1h + 1h), không tuyên bố toàn TS-NFR-06 pass trước triển khai. Sáu nhóm REL tích hợp là nhóm nhiều thao tác/biên, không phải sáu ca nguyên tử. Giờ đơn vị là giả định, không benchmark/actual.

### 3.3. Trọng tâm 3 — Kiểm thử nghiệm thu người dùng (UAT)

Kịch bản nghiệm thu được lấy từ PRD, theo từng vai trò sinh viên, nhân viên và quản lý. Trước khi bàn giao, QA/QC chạy toàn bộ kịch bản nghiệm thu và đo bảy chỉ tiêu thành công; BA xác nhận kết quả. Mỗi kịch bản ghi lại dữ liệu đầu vào, kết quả mong đợi, kết quả thực tế, bằng chứng và các lỗi còn tồn tại.

Sau khi bàn giao, Aurora University nghiệm thu chính thức dựa trên các kịch bản này trong 10 ngày làm việc. Các lỗi kỹ thuật thuộc trách nhiệm của nhóm dự án được bảo hành trong 30 ngày kể từ ngày nghiệm thu.

### 3.4. Kiểm chứng yêu cầu phi chức năng

| Yêu cầu | Nội dung theo PRD | Bằng chứng |
|---|---|---|
| Hiệu năng (`NFR-PERF-01…04`) | Các luồng chính hoạt động ổn định với dữ liệu đại diện khoảng 3.000 sinh viên, không bị treo. File đính kèm tối đa 10 MB. | Kết quả TS-NFR-01 theo ngưỡng `NFR-PERF-02`, ghi kèm quy mô dữ liệu và điều kiện môi trường |
| Bảo mật (`NFR-SEC-01…05`) | Người dùng không truy cập được Ticket và file ngoài phạm vi quyền. Tài khoản bị khóa không đăng nhập được. Mật khẩu không được lưu ở dạng đọc được. | Bảng kết quả kiểm thử phân quyền |
| Độ tin cậy (`NFR-REL-01…04`) | Khi thao tác gặp lỗi, hệ thống không để lại dữ liệu dở dang hoặc trạng thái sai quy tắc. Tải lại trang vẫn thấy đúng trạng thái đã lưu. | Kết quả các test case mô phỏng lỗi giữa chừng |
| Tính dễ sử dụng (`NFR-USA-01…04`) | Dùng được trên máy tính và điện thoại; có tiếng Việt và tiếng Anh ở mức cơ bản; thông báo lỗi chỉ rõ thông tin cần sửa. | Ảnh chụp các luồng chính trên hai loại thiết bị |
| Ghi nhật ký (`NFR-OBS-01…03`) | Mọi thao tác quan trọng theo quy định đều được ghi nhật ký; nhật ký không thể sửa hoặc xóa bằng chức năng thông thường. | Đối chiếu thao tác đã thực hiện với nhật ký |
| Triển khai (`NFR-DEP-01…03`) | Hệ thống truy cập được trên môi trường bàn giao và đủ các hạng mục bàn giao. | Kết quả kiểm tra sau triển khai; danh mục bàn giao |

Phạm vi kiểm tra bảo mật gồm phân quyền, đăng nhập và lưu trữ mật khẩu. Kiểm thử thâm nhập (pentest) và chứng nhận bảo mật nằm ngoài phạm vi dự án theo PRD.

## 4. Cải tiến chất lượng (Quality Improvement – Act)

Cuối mỗi mốc, nhóm rút kinh nghiệm tại buổi họp tuần kế tiếp. Nội dung xem xét gồm: các chỉ số tại mục 1.3 chưa đạt ngưỡng hoặc giảm so với giai đoạn trước; lỗi lặp lại; lỗi phải mở lại; lỗi phát hiện sau khi đã đóng issue; và các sự cố đã xảy ra. Với lỗi nghiêm trọng hoặc lặp lại, nhóm phân tích nguyên nhân gốc thuộc về yêu cầu, thiết kế, mã nguồn hay kiểm thử. Việc phân tích nhằm phòng ngừa lỗi tái diễn, không nhằm quy trách nhiệm cá nhân.

Các hành động cải tiến được ghi vào biên bản họp, có người phụ trách và thời hạn, ví dụ bổ sung nội dung kiểm tra khi review hoặc thêm test case hồi quy. Cuối mốc tiếp theo, QA/QC kiểm tra loại lỗi đó còn lặp lại hay không. Đề xuất làm thay đổi phạm vi, chi phí hoặc tiến độ phải qua quy trình kiểm soát thay đổi và được ghi vào [Decision Log](../08-project/decision-log.md).

## 5. Definition of Done (DoD) — Tiêu chuẩn hoàn thành

DoD cụ thể hóa chuẩn hoàn thành trong Team Charter và được ghi trong từng issue trên GitHub. Issue đi qua 5 trạng thái của GitHub Projects theo Team Charter mục 4.3 (To do → Doing → Review → QA verify → Done); QA/QC chỉ chuyển sang Done và đóng issue khi:

- Kết quả nằm đúng phạm vi của issue, đúng PRD và thiết kế; mọi tiêu chí chấp nhận đã được người xác minh đánh dấu kèm bằng chứng.
- PR mã nguồn hoặc tài liệu đã có reviewer độc lập đủ chuyên môn APPROVED trên revision cuối trước khi gộp vào nhánh chính, kèm bằng chứng gate tại mục 1.4; các góp ý quan trọng đã được xử lý; Unit Test liên quan (nếu có mã nguồn) đã chạy. Thiếu approval lịch sử không được tự đánh dấu đã đạt DoD nhờ review sau merge.
- Không còn lỗi nghiêm trọng nào liên quan đến issue chưa được khắc phục.
- Issue có liên kết đến yêu cầu trong PRD; tài liệu liên quan đã được cập nhật.
- Kết quả kiểm thử được lưu lại làm bằng chứng.

## 6. Quản lý rủi ro chất lượng

Các rủi ro chính ảnh hưởng đến chất lượng sản phẩm và biện pháp kiểm soát. Sổ rủi ro dự án đầy đủ (mã, khả năng, tác động, owner, trạng thái) là [risk-register.md](../08-project/risk-register.md); các dòng dưới đây tương ứng R-01, R-02, R-03, R-02, R-05, R-06:

| Rủi ro | Ảnh hưởng | Biện pháp kiểm soát và người phụ trách |
|---|---|---|
| Phân quyền sai đối với Ticket hoặc file đính kèm | Người dùng xem hoặc sửa được dữ liệu ngoài quyền. | Kiểm tra quyền ở phía máy chủ; R-01 dùng TS-AUTH-04 tại MS-01 cho auth/chức năng nền tảng (không dùng test UI audit MS-05 làm bằng chứng sớm); mở rộng theo chức năng nguồn và lặp TS-NFR-03/SM-07 cuối kỳ. Phụ trách: Backend Developer, QA/QC. |
| Tính sai thời hạn xử lý | Cảnh báo sắp quá hạn và quá hạn không chính xác. | Kiểm thử các trường hợp đặc biệt: tạm dừng khi chờ sinh viên bổ sung, ngày nghỉ, thay đổi mức ưu tiên. Phụ trách: Backend Developer, QA/QC. |
| Thao tác chuyển phòng ban hoặc cập nhật bị lỗi giữa chừng | Dữ liệu dở dang, mất lịch sử xử lý. | Kiểm tra kỹ khi review mã nguồn; kiểm thử các tình huống lỗi giữa chừng. Phụ trách: TL, QA/QC. |
| Số liệu Dashboard và báo cáo không khớp dữ liệu | Quản lý ra quyết định dựa trên số liệu sai. | Đối chiếu 100% với kết quả đúng tính trước. Phụ trách: Backend Developer, QA/QC. |
| Thay đổi yêu cầu sát thời điểm bàn giao | Phát sinh lỗi mới, ảnh hưởng tiến độ. | Chỉ nhận thay đổi đã được duyệt theo quy trình; đánh giá phạm vi cần kiểm thử lại. Phụ trách: PM, BA, QA/QC. |
| Hiệu năng phụ thuộc hạ tầng do Aurora University cung cấp | Kết quả trên môi trường kiểm thử khác với môi trường thật. | Ghi rõ điều kiện môi trường khi đo; kiểm tra lại sau khi triển khai. Phụ trách: DevOps. |

## 7. Hồ sơ chất lượng và công cụ

Hồ sơ chất lượng được lưu trên các công cụ đã quy định trong Team Charter như sau:

| Hồ sơ | Nội dung | Nơi lưu | Người phụ trách |
|---|---|---|---|
| Ma trận truy xuất yêu cầu | Liên kết giữa yêu cầu, công việc, kịch bản kiểm thử và kết quả. | PRD trên GitHub | BA, QA/QC |
| Test case, kết quả kiểm thử và kết quả đo chỉ tiêu | Các bước, dữ liệu, kết quả, phiên bản hệ thống, người thực hiện; số liệu đo các chỉ tiêu thành công. | `06-acceptance/` (kịch bản); kết quả chạy ghi trong issue của milestone (`Mô phỏng`) | QA/QC; BA xác nhận |
| Danh sách lỗi | Mức độ, trạng thái, người xử lý và kết quả kiểm thử lại của từng lỗi. | GitHub Issues | QA/QC, Developer |
| Biên bản đánh giá chất lượng của mốc | Kết quả qua cổng của các issue, các chỉ số, kết luận và việc cần làm. | GitHub Issue nhãn `report`, ghi mã `MS-xx` | QA/QC lập, PM kết luận |
| Biên bản họp và Decision Log | Các việc cần làm kèm người phụ trách, thời hạn; các quyết định quan trọng. | GitHub Issues nhãn `meeting`; [decision-log.md](../08-project/decision-log.md) | Người ghi biên bản, PM |
| Báo cáo kiểm thử cuối và hồ sơ bàn giao | Kết quả kiểm thử toàn bộ, kết quả các chỉ tiêu, danh sách lỗi còn lại. | Bộ tài liệu bàn giao | QA/QC, PM, DevOps, TL |
| Biên bản nghiệm thu | Các kịch bản đã thực hiện, kết quả, tồn đọng và xác nhận nghiệm thu. | Bộ tài liệu bàn giao | PM, đại diện Aurora University |
