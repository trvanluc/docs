## Thay đổi

<!-- Ngắn gọn: sửa gì, quyết định gì và vì sao. -->

## Liên quan

Refs #

<!-- Chỉ đổi thành Closes # khi điều kiện hoàn thành của issue đã đủ; không đóng việc còn chờ đánh giá/quyết định. -->

Mã liên quan (FR, AC, Q, MS, CR, R-xx):

## Tài liệu Word/Excel đã đổi

<!-- Ghi rõ sheet/mục đã đổi, vì file nhị phân không xem diff được. Không đổi thì ghi "Không". -->

## Kiểm tra

<!-- Ghi ngắn kết quả đã kiểm và giới hạn; không gọi giả định là số đo hoặc review hồ sơ là test phần mềm. -->

### Review độc lập

- Loại PR: hồ sơ kế hoạch SPM / mã nguồn hoặc triển khai thực tế:
- Tác giả thực tế / phạm vi thay đổi:
- Reviewer chính đề xuất / dự phòng theo [Team Charter mục 3.3](../docs/08-project/team-charter.md#33-tuyến-review-độc-lập-cho-thành-viên-thật--đề-xuất-chờ-xác-nhận):
- Người nhận review / phạm vi có thể kiểm: **Chờ xác nhận** (có thể ghi cùng nhận xét review; ownership không phải approval)
- Có ảnh hưởng kiến trúc / công nghệ dùng chung / bảo mật / nhiều module không? Nếu có, ghi người đối chiếu góc nhìn TL, nguồn và giới hạn. Với mã nguồn/triển khai thực tế phải có review kỹ thuật và kiểm thử phù hợp; review tài liệu không thay thế kiểm định bảo mật:
- Nhận xét của reviewer: **Chờ review** — ghi mục/sheet đã kiểm, nguồn đối chiếu, vấn đề và kết luận; không chỉ bấm approve cho đủ thủ tục.
- Link review **APPROVED** / reviewer / phạm vi / commit SHA / thời điểm trước merge: **Chờ review**

Bốn thành viên thật review chéo hồ sơ; mười vai trò thực thi là giả định, không cần chữ ký của người giả định hoặc ảnh/chứng chỉ để chứng minh review. PR và review GitHub là bằng chứng khi có nội dung kiểm tra thực chất. Chưa kiểm được nội dung thì nhờ người khác hoặc giữ **Chờ review**, không tự approve/merge. Không ghi thay lời xác nhận của thành viên.

Với PR effort, reviewer kiểm khối lượng × giờ đơn vị, bao phủ yêu cầu/QA, giờ dùng chung/đếm trùng và tác động giá/lịch. Giả định chưa được kiểm và phần chưa lượng hóa phải nêu rõ; approve cách trình bày không đồng nghĩa phê duyệt tổng giờ hoặc đủ điều kiện phát hành Proposal.

### Cổng thủ công — người thực hiện merge điền ngay trước merge

- Người chịu trách nhiệm thao tác merge / SHA mới nhất đã kiểm:
- Link/thời điểm approval hợp lệ của người khác tác giả, bao phủ phạm vi cần kiểm, đúng SHA mới nhất:
- Yêu cầu sửa còn mở / kết quả xử lý / checks bắt buộc:
- Kết luận gate: **Chờ kiểm tra — không merge** cho tới khi đủ bằng chứng trên. Commit mới phải được review/approve lại; không dùng approval revision cũ.

Checks đạt không phải human approval; rà soát sau merge không phê duyệt hồi tố. Không giả định branch protection đã bật; người merge phải kiểm gate thủ công theo Team Charter. Merge bản đánh giá còn pending không tự đóng issue hoặc biến đề xuất thành quyết định đã duyệt.

### Đối chiếu tài liệu
- Mục lục `docs/README.md` còn đúng đường dẫn không
- Các nơi dẫn lại mã đã cập nhật (ma trận truy vết, plan, test)
