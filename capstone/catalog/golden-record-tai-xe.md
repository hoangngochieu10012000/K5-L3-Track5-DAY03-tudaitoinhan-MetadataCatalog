# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng nhóm Quản lý tài xế
**Steward:** Steward dữ liệu tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | `tai_xe_ho_so` (đã đối chiếu CCCD/giấy tờ pháp lý, có dấu đầy đủ) | `tai_xe_ung_dung` (tài xế tự khai, không dấu) | Luôn giữ giá trị từ `tai_xe_ho_so`; mở phiếu kiểm tra cho Steward dữ liệu tài xế nếu khác biệt không chỉ ở dấu tiếng Việt hoặc cách viết hoa |
| Số điện thoại liên lạc | `tai_xe_ung_dung` (số tài xế dùng đăng nhập và nhận cuốc hằng ngày) | `tai_xe_ho_so` (số đăng ký ban đầu khi nộp hồ sơ) | Chọn `tai_xe_ung_dung` nếu `cap_nhat_luc` mới hơn và đã xác thực OTP; ngược lại giữ `tai_xe_ho_so` và yêu cầu tài xế xác nhận lại trong vòng 48 giờ |
| Biển số xe | `tai_xe_ho_so` (đã kiểm tra giấy đăng ký xe và ảnh phương tiện) | `tai_xe_ung_dung` (tài xế tự cập nhật khi đổi xe) | Giữ giá trị từ `tai_xe_ho_so`, tạm chặn tự động ghi đè và tạo yêu cầu nộp ảnh giấy đăng ký xe mới; chỉ cập nhật vào golden record sau khi nhóm Quản lý tài xế xác minh |
| Tài khoản nhận tiền | `tai_xe_thanh_toan` (hệ thống chi trả đã đối chiếu tên chủ tài khoản ngân hàng) | `tai_xe_ho_so` (thông tin tài khoản khai báo trong hồ sơ giấy) | Không gộp tự động: tạm giữ lệnh chi trả cho chu kỳ tiếp theo, đối chiếu tên chủ tài khoản với họ tên đã xác minh trên `tai_xe_ho_so` và chỉ mở khóa khi Steward dữ liệu tài xế cùng Khối Tài chính xác nhận hai chiều |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- **Điều kiện nhận diện trùng:** Hai mã tài xế có phần gốc trùng nhau (mã `TXxxxx` và `TXxxxx-B`) hoặc trùng đồng thời ít nhất hai trường định danh đã chuẩn hóa (`bien_so` và `sdt`, hoặc `ho_ten` không dấu và `bien_so`).
- **Mã giữ lại:** Luôn giữ mã gốc không có đuôi `-B` (ví dụ giữ `TXxxxx`, đánh dấu `TXxxxx-B` là `da_gop` trong bảng ánh xạ `tai_xe_id_cu -> tai_xe_id_chinh` và khóa đăng nhập tài khoản trùng trên ứng dụng).
- **Xử lý dữ liệu lịch sử:** Toàn bộ bản ghi trong `chuyen_di` và `thanh_toan` gắn với mã đuôi `-B` được ánh xạ sang mã gốc khi tổng hợp báo cáo (giữ nguyên mã gốc ban đầu trong cột tham chiếu kiểm toán để không mất dấu vết).
- **Thẩm quyền duyệt gộp:** Steward dữ liệu tài xế rà soát danh sách đề xuất gộp, Trưởng nhóm Quản lý tài xế phê duyệt việc gộp hồ sơ; nếu hai bản ghi có `tai_khoan_nhan_tien` khác nhau, bắt buộc có xác nhận bổ sung của Trưởng khối Tài chính trước khi thực thi.
