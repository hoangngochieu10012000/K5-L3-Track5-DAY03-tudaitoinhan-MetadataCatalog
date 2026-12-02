# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | su_kien_ung_dung | Ghi nhận nhật ký sự kiện gốc từ ứng dụng đặt xe (`dat`, `nhan`, `don`, `ket_thuc`, `huy`) | Không | Không áp dụng |
| 2 | chuyen_di | Tổng hợp chuỗi sự kiện ứng dụng thành 1 dòng cho mỗi chuyến kèm trạng thái (`hoan_thanh`/`huy`) và `gia_cuoc_vnd` | Có | Trưởng khối Vận hành, Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing |
| 3 | thanh_toan | Ghi nhận giao dịch thanh toán từ cổng thanh toán và các đối tác (`HK01`, `HK02`, `HK03`) kèm `so_tien`, `don_vi`, `trang_thai` | Có | Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing, Steward dữ liệu doanh thu |
| 4 | stg_chuyen_di | Lọc giữ các chuyến `trang_thai = 'hoan_thanh'` (`01_stg_chuyen_di.sql`) | Có | Trưởng khối Vận hành, Trưởng khối Tài chính, Steward dữ liệu chuyến đi |
| 5 | stg_thanh_toan | Lọc giữ các giao dịch `trang_thai = 'thanh_cong'`, giữ nguyên cột `so_tien` và `don_vi` chưa chuẩn hóa (`02_stg_thanh_toan.sql`) | Có | Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing, Steward dữ liệu doanh thu |
| 6 | doanh_thu_theo_kenh | `LEFT JOIN stg_chuyen_di` với `stg_thanh_toan` theo `chuyen_id`, đếm số chuyến và tính `COALESCE(SUM(t.so_tien), 0)` theo ngày và kênh mà không kiểm tra hay quy đổi cột `don_vi` (`03_doanh_thu_theo_kenh.sql`) | Có | Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing, Steward dữ liệu doanh thu |
| 7 | dashboard_doanh_thu | Cộng dồn số chuyến và doanh thu theo tuần (bắt đầu thứ Hai) cho từng kênh, tính `%` thay đổi so với tuần trước bằng `LAG` (`04_dashboard_doanh_thu.sql`) | Có | Trưởng nhóm Phân tích kinh doanh, Trưởng khối Tài chính, Trưởng Marketing |
| 8 | phan_bo_ngan_sach | Lấy doanh thu tuần gần nhất trên `dashboard_doanh_thu` để chia tỷ trọng ngân sách quảng cáo Marketing theo kênh (`05_phan_bo_ngan_sach.sql`) | Có | Trưởng Marketing, Trưởng nhóm Phân tích kinh doanh |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, 4 bộ dữ liệu phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng khối Tài chính (owner `thanh_toan`, `stg_thanh_toan`, `doanh_thu_theo_kenh`), Trưởng nhóm Phân tích kinh doanh (owner `dashboard_doanh_thu`), Trưởng Marketing (owner `phan_bo_ngan_sach`), Steward dữ liệu doanh thu, Trưởng Data Engineering (custodian).

## Kết quả của mảng kỹ thuật

- Kênh `doanh_nghiep` giảm **−18,4%** ở tuần `2026-11-16` (từ `30.393.000` xuống `24.801.000` đồng) là **dao động thật**: số chuyến giảm tương ứng từ `205` xuống `172` chuyến (−16,1%), doanh thu bình quân mỗi chuyến giữ ổn định (~144–148 nghìn đồng) và 100% giao dịch dùng `don_vi = 'VND'`.
- Kênh `doi_tac` giảm **−18,9%** ở tuần `2026-11-23` (từ `42.556.000` xuống `34.519.025` đồng) là **lỗi dữ liệu**: số chuyến thực tế tăng từ `280` lên `294` chuyến (+5,0%), nhưng trong `thanh_toan` ở tuần `2026-11-23` có `HK01` (`115` dòng, `VND`, `18.195.000`), `HK03` (`105` dòng, `VND`, `16.315.000`) và **`HK02` có 67 dòng ghi `don_vi = 'nghin_VND'` với tổng `so_tien = 9.025`** (lẽ ra là `9.025.000` đồng). Bước `du-lieu/sql/03_doanh_thu_theo_kenh.sql` cộng thẳng `SUM(t.so_tien)` mà không quy đổi theo `don_vi`, làm hụt `9.015.975` đồng và kéo tỷ lệ ngân sách của kênh `doi_tac` trên `phan_bo_ngan_sach` tụt xuống `21,4%` thay vì mức thực `25,5%` (doanh thu thực `43.535.000` đồng, tăng `+2,3%`). Cần báo ngay Trưởng Marketing tạm dừng cắt ngân sách và báo Trưởng khối Tài chính cùng Data Engineering sửa chuẩn hóa đơn vị.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Sơ đồ vẽ tay có cạnh `su_kien_ung_dung --> chuyen_di` nhưng `capstone/catalog/lineage-tu-dong.md` không có cạnh này, vì công cụ `scripts/lineage.py` chỉ phân tích các câu lệnh `CREATE TABLE ... AS` trong `du-lieu/sql/0*.sql`, còn bước tổng hợp bảng `chuyen_di` từ nhật ký sự kiện `su_kien_ung_dung` chạy trong mã nguồn ứng dụng đặt xe bên ngoài pipeline SQL.
