# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** tudaitoinhan
**Vai trong ca này:** dẫn A · ghi B · tổng hợp CaseCo C · phản biện D. Tên GitHub chưa được cung cấp, xem [TEAM.md](../TEAM.md).

**Phạm vi:** hoàn thiện bài viết Ca 1; không chuẩn bị demo Lab 3. Các lựa chọn quản trị dưới đây là đề xuất cho tình huống học tập, không khẳng định người ký thực tế trong lịch sử.

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Đếm ca tử vong ở người từng có xét nghiệm dương tính, không giới hạn thời gian từ xét nghiệm đến tử vong, bằng cách liên kết kết quả xét nghiệm với hồ sơ tử vong. |
| B · 28 ngày | Đếm ca tử vong trong vòng 28 ngày sau mẫu dương tính đầu tiên, bằng cách liên kết kết quả xét nghiệm với hồ sơ tử vong. |
| C · 60 ngày | Đếm ca tử vong trong vòng 60 ngày sau mẫu dương tính đầu tiên, hoặc sau 60 ngày nếu giấy chứng tử ghi COVID-19, từ kết quả xét nghiệm, hồ sơ tử vong và giấy chứng tử. |

Nhóm chọn **phương án B** làm chỉ số công bố hằng ngày, kết hợp công bố phương án C theo tuần/tháng để đối soát y khoa. Lý do: bao phủ khoảng 90% ca tử vong (trong 40.528 ca đến 15/7/2020), tính tự động được mỗi ngày, và nhất quán với Scotland.

Mốc 28 ngày là cách đếm phục vụ giám sát nhanh, không chứng minh nguyên nhân tử vong và có thể bỏ sót người mất muộn vì COVID-19. Lựa chọn này dựa trên dữ kiện ở phần Diễn biến và Phụ lục 2 của [hồ sơ ca](../docs/ho-so-ca/phe-dinh-nghia-tu-vong.md).

Khi đổi định nghĩa, lưu chuỗi cũ theo phiên bản, tính lại chuỗi lịch sử theo định nghĩa mới và công bố hai chuỗi có nhãn riêng trong giai đoạn chuyển tiếp. Dashboard ghi ngày hiệu lực, lý do đổi, cách tính và bảng đối chiếu tác động; không ghép số cũ và số mới thành một chuỗi liên tục không chú thích. Nhờ vậy người đọc phân biệt được thay đổi phương pháp với thay đổi thực tế.

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Theo giả định của ca, không có bằng chứng cho thấy nhập sai ca tử vong; vấn đề là người đọc hiểu con số là "chết VÌ COVID-19", trong khi dữ liệu đo "chết SAU KHI dương tính". Đây vẫn là vấn đề chất lượng theo mục đích sử dụng và tính nhất quán giữa vùng, dù các bản ghi nguồn có thể chính xác.

| Loại metadata | Thông tin cần hiển thị hoặc liên kết từ dashboard |
|---|---|
| Nghiệp vụ | Sự kiện được đếm, cửa sổ sau xét nghiệm, phạm vi địa lý, trường hợp không tính, mục đích sử dụng và người duyệt |
| Kỹ thuật | Hệ thống xét nghiệm và tử vong, khóa liên kết, mốc mẫu dương tính đầu tiên, quy tắc khử trùng và phiên bản công thức |
| Vận hành | Lần cập nhật gần nhất, giờ chốt số liệu, độ trễ báo cáo, trạng thái hồi tố và lịch làm mới |

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- Đề xuất người ký cuối cùng: **Bộ trưởng Y tế**, thuộc tầng 4 theo khung quyết định của bài học, vì thay đổi ảnh hưởng chỉ số công bố ở phạm vi quốc gia. PHE và chuyên gia y tế thẩm định phương pháp; ONS, các vùng tự trị, đơn vị vận hành dashboard và đầu mối truyền thông cần được báo trước ngày hiệu lực.
- Đội dữ liệu thực hiện liên kết, truy vấn và kiểm tra kết quả; họ không có thẩm quyền tự quyết một chỉ số chính sách công đo điều gì. Người ký chịu trách nhiệm về mục đích, đánh đổi và cách công bố; một chức danh ký cuối cùng giúp tránh trách nhiệm bị chia mơ hồ.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

Giữ hướng tách tên trong bản nháp: dùng **Chuyến hoàn thành (vận hành)**, **Chuyến ghi nhận theo thanh toán** và **Lượt đặt chuyển đổi**. Đổi tên giúp tránh hiểu lượt đặt hoặc bản ghi thanh toán đều là chuyến đã thực hiện. Tất cả thời điểm dưới đây theo giờ Việt Nam; kỳ báo cáo là từ 00:00 ngày 02/11/2026 đến trước 00:00 ngày 30/11/2026.

| Thuật ngữ | Định nghĩa: sự kiện + thời gian + nguồn | Không tính | Kết quả và bằng chứng |
|---|---|---|---|
| Chuyến hoàn thành (vận hành) | Đếm dòng chuyến có `trang_thai = 'hoan_thanh'` và thời điểm tài xế kết thúc `ket_thuc_luc` thuộc kỳ báo cáo, trong bảng `chuyen_di` của ứng dụng đặt xe. | Chuyến hủy; chuyến kết thúc ngoài kỳ, kể cả được đặt trong kỳ | **5.083** — [dinh-nghia-a.sql](../du-lieu/sql/phan-tich/dinh-nghia-a.sql) |
| Chuyến ghi nhận theo thanh toán | Theo cách đếm B hiện tại, đếm bản ghi thanh toán có `trang_thai = 'thanh_cong'`, `thanh_toan_luc` thuộc kỳ báo cáo và không bị hoàn tiền trong vòng 7 ngày kể từ thanh toán, từ bảng `thanh_toan` của hệ thống thanh toán. | Thanh toán không thành công, ngoài kỳ hoặc hoàn tiền trong 7 ngày; hoàn sau 7 ngày vẫn được tính theo truy vấn B | **4.894** — [dinh-nghia-b.sql](../du-lieu/sql/phan-tich/dinh-nghia-b.sql) |
| Lượt đặt chuyển đổi | Đếm sự kiện `dat` có `luc` thuộc kỳ báo cáo và không có sự kiện `huy` cùng `chuyen_id` trong 120 giây đầu sau đặt, từ nhật ký `su_kien_ung_dung`. | Lượt bị hủy trong 120 giây đầu; lượt đặt ngoài kỳ; hủy muộn hơn vẫn có thể được tính | **5.247** — [dinh-nghia-c.sql](../du-lieu/sql/phan-tich/dinh-nghia-c.sql) |

Ba số khác nhau vì chọn sự kiện, mốc đưa vào kỳ và điều kiện loại trừ khác nhau. A không bắt buộc đã thu tiền; B xét thanh toán và hoàn tiền; C có thể gồm lượt hủy muộn chưa thành chuyến hoàn thành. Không nên lấy chênh lệch giữa ba số để suy ra trực tiếp số chuyến chưa thanh toán vì mốc thời gian của ba tập khác nhau.

Lưu ý kỹ thuật: B dùng `COUNT(*)` trên bảng thanh toán, không phải `COUNT(DISTINCT chuyen_id)`. Muốn gọi chính xác là số chuyến cần kiểm tra một bản ghi đủ điều kiện cho mỗi chuyến; nếu có thanh toán nhiều lần phải bổ sung quy tắc đếm. Kết quả B còn phụ thuộc dữ liệu hoàn tiền đã được cập nhật đủ cửa sổ 7 ngày, vì vậy số gần cuối kỳ cần được coi là tạm tính cho đến khi cửa sổ khép lại.

Đề xuất **Giám đốc Vận hành (COO)** là một chức danh ký chuẩn thuật ngữ dùng chung, ở tầng 3 liên phòng ban theo khung bài học, sau khi tham vấn Tài chính và Marketing. Các bên thống nhất tên, mục đích và ngoại lệ; đội dữ liệu triển khai truy vấn theo phiên bản đã duyệt. Đây là đề xuất thẩm quyền cho CaseCo, chưa phải xác nhận đã được phê duyệt.

Đối chiếu trực tiếp ba file SQL trên dữ liệu mẫu ngày 02/12/2026 cho kết quả lần lượt **5.083, 4.894, 5.247**. Phần này chỉ giải thích ba định nghĩa phục vụ Ca 1, không bao gồm bài điều tra doanh thu của Lab 3.
