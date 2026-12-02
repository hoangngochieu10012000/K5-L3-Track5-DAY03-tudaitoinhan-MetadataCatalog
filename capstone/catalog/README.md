# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng `[AI, chưa duyệt]`. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung | Nhật ký từng sự kiện trong vòng đời chuyến đi trên ứng dụng đặt xe (`dat`, `nhan`, `don`, `ket_thuc`, `huy`); mỗi dòng ghi một sự kiện gắn với mã chuyến và mốc thời gian | Trưởng đội ứng dụng đặt xe | Steward dữ liệu chuyến đi | Data Engineering | Không | chuyen_id, loai, luc | Ứng dụng đặt xe |
| chuyen_di | Bảng chuyến đi của ứng dụng đặt xe; mỗi dòng là một chuyến gồm mã hành khách, mã tài xế, kênh đặt xe, mã đối tác, trạng thái (`hoan_thanh`/`huy`), mốc đặt/kết thúc và giá cước VND | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Data Engineering | Có | chuyen_id, kenh, trang_thai, ket_thuc_luc, gia_cuoc_vnd | Ứng dụng đặt xe |
| thanh_toan | Giao dịch thanh toán từ hệ thống thanh toán; mỗi dòng là một giao dịch thu tiền gắn với mã chuyến, mã đối tác, số tiền (`so_tien`), đơn vị tiền (`don_vi`), trạng thái và mốc hoàn tiền | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Data Engineering | Không | chuyen_id, doi_tac_id, so_tien, don_vi, trang_thai, thanh_toan_luc | Hệ thống thanh toán |
| stg_chuyen_di | Bảng trung gian chạy mỗi đêm lọc giữ các chuyến có trạng thái hoàn thành (`trang_thai = 'hoan_thanh'`) từ bảng `chuyen_di` | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Data Engineering | Có | chuyen_id, kenh, ket_thuc_luc, gia_cuoc_vnd | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan | Bảng trung gian chạy mỗi đêm lọc giữ các giao dịch thanh toán thành công (`trang_thai = 'thanh_cong'`) từ bảng `thanh_toan`, giữ nguyên cột `so_tien` và `don_vi` | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Data Engineering | Không | chuyen_id, doi_tac_id, so_tien, don_vi, thanh_toan_luc | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh | Bảng tổng hợp số chuyến hoàn thành và tổng doanh thu theo từng ngày và từng kênh (`ung_dung`, `doi_tac`, `doanh_nghiep`) từ `stg_chuyen_di` ghép trái với `stg_thanh_toan` | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Data Engineering | Không | ngay, kenh, so_chuyen, doanh_thu_vnd | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu | Bảng tổng hợp số chuyến và doanh thu theo tuần (tuần bắt đầu thứ Hai) cho từng kênh kèm tỷ lệ phần trăm thay đổi so với tuần trước (`thay_doi_pct`) | Trưởng nhóm Phân tích kinh doanh | Steward dữ liệu doanh thu | Data Engineering | Không | tuan_bat_dau, kenh, so_chuyen, doanh_thu_vnd, thay_doi_pct | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach | Bảng tính tỷ trọng phần trăm phân bổ ngân sách quảng cáo Marketing tuần tới theo từng kênh dựa trên doanh thu tuần gần nhất từ `dashboard_doanh_thu` | Trưởng Marketing | Steward dữ liệu doanh thu | Data Engineering | Không | tuan_bat_dau, kenh, doanh_thu_vnd, ty_le_ngan_sach_pct | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | Hồ sơ tài xế tự khai trong ứng dụng tài xế (họ tên không dấu, số điện thoại, biển số, ngày cập nhật); có chứa 5 mã đăng ký trùng đuôi `-B` | Trưởng nhóm Quản lý tài xế | Steward dữ liệu tài xế | Data Engineering | Có | tai_xe_id, ho_ten, sdt, bien_so | Ứng dụng tài xế |
| tai_xe_ho_so | Hồ sơ tài xế đã được nhóm Quản lý tài xế kiểm tra và đối chiếu giấy tờ pháp lý (họ tên có dấu đầy đủ, số điện thoại, biển số xe và ngày cập nhật) | Trưởng nhóm Quản lý tài xế | Steward dữ liệu tài xế | Data Engineering | Có | tai_xe_id, ho_ten, sdt, bien_so | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | Thông tin chi trả thu nhập của tài xế trong hệ thống thanh toán gồm tên in hoa không dấu, số điện thoại nhận thông báo và tài khoản ngân hàng | Trưởng khối Tài chính | Steward dữ liệu tài xế | Data Engineering | Có | tai_xe_id, sdt, tai_khoan_nhan_tien | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.
