# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng ``. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung |  Nhật ký sự kiện của ứng dụng đặt xe, gồm mã chuyến, loại sự kiện (đặt, nhận, đón, kết thúc, hủy) và thời điểm phát sinh. | | | | | | Ứng dụng đặt xe |
| chuyen_di |  Một bản ghi cho mỗi chuyến đi, gồm trạng thái, kênh, đối tác, thời điểm đặt/kết thúc, tài xế và giá cước ghi nhận. | | | | | | Ứng dụng đặt xe |
| thanh_toan |  Các giao dịch thanh toán gắn với chuyến đi, gồm số tiền, đơn vị tiền, trạng thái, thời điểm thanh toán và hoàn tiền. | | | | | | Hệ thống thanh toán |
| stg_chuyen_di |  Tập chuyến có trạng thái hoàn thành được lọc từ chuyen_di để phục vụ xử lý và tổng hợp. | | | | | | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan |  Tập giao dịch thanh toán thành công được lọc từ thanh_toan, giữ các trường tiền và đơn vị tiền để xử lý tiếp. | | | | | | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh |  Dữ liệu tổng hợp theo ngày và kênh, gồm số chuyến và tổng số tiền thanh toán tính từ các bảng staging. | | | | | | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu |  Dữ liệu tổng hợp theo tuần và kênh để hiển thị số chuyến, doanh thu và tỷ lệ thay đổi so với tuần trước. | | | | | | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach |  Tỷ lệ phân bổ ngân sách quảng cáo theo kênh dựa trên số doanh thu của tuần gần nhất trong dashboard. | | | | | | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | | | | | Có | | Ứng dụng tài xế |
| tai_xe_ho_so | | | | | Có | | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | | | | | Có | | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.
