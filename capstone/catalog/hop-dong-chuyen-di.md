# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> Ví dụ hư cấu ở CaseCo. Hợp đồng giữa bên tạo dữ liệu và các bên dùng. Thay đổi hợp đồng là một quyết định: ghi vào `capstone/quyet-dinh/`.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 1.0
**Ngày hiệu lực:** 2026-12-02

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến, duy nhất |
| hanh_khach_id | văn bản | Có | Mã hành khách |
| tai_xe_id | văn bản | | Mã tài xế; trống nếu hủy trước khi có tài xế nhận |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep |
| doi_tac_id | văn bản | | Mã đối tác khi kenh là doi_tac |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy |
| dat_luc | thời điểm | Có | Lúc khách đặt, giờ Việt Nam |
| ket_thuc_luc | thời điểm | | Lúc tài xế bấm kết thúc chuyến |
| gia_cuoc_vnd | số nguyên | | Giá cước khách phải trả cho chuyến hoàn thành, đơn vị đồng Việt Nam (VND), số nguyên dương; đã bao gồm thuế GTGT và phụ phí hiển thị trên ứng dụng, chưa trừ khuyến mãi hoặc khoản hoàn tiền sau chuyến; để trống khi chuyến bị hủy |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| `gia_cuoc_vnd` nằm trong khoảng `10.000` đến `5.000.000` VND đối với chuyến `trang_thai = 'hoan_thanh'` (dữ liệu thực tế hiện tại trong khoảng `60.000`–`250.000` VND) | ≥ 99,9% | Truy vấn SQL kiểm tra miền giá trị hằng đêm trên `chuyen_di` trước khi chạy `01_stg_chuyen_di.sql` |
| Chuyến có `trang_thai = 'hoan_thanh'` phải có đầy đủ `gia_cuoc_vnd` và `ket_thuc_luc` khác NULL và không rỗng | 100% | Truy vấn đếm dòng NULL hoặc chuỗi rỗng của `gia_cuoc_vnd`, `ket_thuc_luc` trong pipeline hằng đêm |
| Cột `kenh` thuộc tập hợp `{ung_dung, doi_tac, doanh_nghiep}` và `doi_tac_id` không trống khi `kenh = 'doi_tac'` | 100% | Truy vấn kiểm tra miền giá trị và ràng buộc điều kiện trên `chuyen_di` hằng đêm |

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** GitHub Issue gắn nhãn hop-dong và email thông báo tới danh sách người nhận của các bên dùng
**Ai duyệt thay đổi:** Chủ tịch hội đồng dữ liệu

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Đối soát chuyến hoàn thành với hệ thống thanh toán và tổng hợp doanh thu theo kênh | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi sản lượng chuyến hoàn thành, tỷ lệ hủy và điều phối đội ngũ tài xế | Trưởng khối Vận hành |
| Marketing | Đánh giá sản lượng chuyến theo kênh đặt xe và hiệu quả chiến dịch đối tác | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Xây dựng dashboard doanh thu theo tuần và phân tích biến động từng kênh | Trưởng nhóm Phân tích kinh doanh |
