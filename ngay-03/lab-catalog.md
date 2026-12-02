# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** tudaitoinhan
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm | Phần việc đã thực hiện |
| --- | --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record, hợp đồng | `@ZuyNoNguyen`, `@hoangngochieu10012000` | Cập nhật `docs/lab/lab-ngay-3.html`; hoàn thiện Glossary 10 thuật ngữ (`capstone/thuat-ngu.md`), Catalog 11/11 bộ dữ liệu (`capstone/catalog/README.md`), hợp đồng `chuyen_di` (`capstone/catalog/hop-dong-chuyen-di.md`), golden record tài xế (`capstone/catalog/golden-record-tai-xe.md`) và mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md` |
| Kỹ thuật: lineage, phân tích tác động, tìm lỗi SQL | `@buiquyanh9-ai`, `@nguyenhung1901` | Xây dựng sơ đồ lineage 7 cạnh và phân tích tác động 4 bảng sau `thanh_toan` (`capstone/catalog/lineage-doanh-thu-theo-kenh.md`), đối chiếu `capstone/catalog/lineage-tu-dong.md`; kiểm chứng SQL tìm lỗi đơn vị `nghin_VND` ở 67 dòng `HK02`, đối chiếu 3 định nghĩa chuyến hoàn thành, cập nhật `capstone/van-hanh/muc-truong-thanh.md` và rà soát `ngay-03/lab-catalog.md` |

Quan sát viên: `@nguyenhung1901`

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có **2 kênh** có một tuần giảm khoảng 18–19% trên `dashboard_doanh_thu`: kênh `doanh_nghiep` giảm **−18,4%** ở tuần `2026-11-16` (từ `30.393.000` xuống `24.801.000` đồng) và kênh `doi_tac` giảm **−18,9%** ở tuần `2026-11-23` (từ `42.556.000` xuống `34.519.025` đồng).
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Theo `scripts/lineage.py --tac-dong thanh_toan`, có **4 bảng** phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu` và `phan_bo_ngan_sach`.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - Kênh `doanh_nghiep` tuần `2026-11-16` (−18,4%) là **dao động thật**: số chuyến giảm tương ứng từ `205` xuống `172` chuyến (−16,1%), doanh thu bình quân mỗi chuyến giữ ổn định (~144–148 nghìn đồng) và 100% dòng thanh toán dùng `don_vi = 'VND'`.
   - Kênh `doi_tac` tuần `2026-11-23` (−18,9%) là **lỗi dữ liệu**: số chuyến thực tế tăng từ `280` lên `294` chuyến (+5,0%), nhưng truy vấn kiểm chứng `SELECT doi_tac_id, don_vi, COUNT(*), SUM(so_tien) FROM thanh_toan WHERE thanh_toan_luc >= '2026-11-23' AND trang_thai = 'thanh_cong' GROUP BY doi_tac_id, don_vi;` cho thấy đối tác `HK01` (`115` dòng, `VND`, `18.195.000`), `HK03` (`105` dòng, `VND`, `16.315.000`), còn **`HK02` có 67 dòng ghi `don_vi = 'nghin_VND'` với tổng `so_tien = 9.025`** (lẽ ra `9.025.000` đồng). Câu lệnh `COALESCE(SUM(t.so_tien), 0)` trong `du-lieu/sql/03_doanh_thu_theo_kenh.sql` cộng thẳng `so_tien` mà không quy đổi cột `don_vi`, làm hụt `9.015.975` đồng và kéo tỷ lệ ngân sách của `doi_tac` trên `phan_bo_ngan_sach` xuống `21,4%` thay vì `25,5%` (doanh thu thực `43.535.000` đồng, tăng `+2,3%`).
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Định nghĩa A (`du-lieu/sql/phan-tich/dinh-nghia-a.sql`, Vận hành — tài xế bấm kết thúc chuyến trên `chuyen_di`): **5.083** chuyến; Định nghĩa B (`dinh-nghia-b.sql`, Tài chính — thanh toán thành công, trừ hoàn tiền trong 7 ngày trên `thanh_toan`): **4.894** chuyến; Định nghĩa C (`dinh-nghia-c.sql`, Marketing — lượt đặt không bị hủy trong 2 phút đầu trên `su_kien_ung_dung`): **5.247** chuyến.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Đủ sự kiện, khoảng thời gian, hệ thống nguồn và phần loại trừ cho các thuật ngữ trọng yếu (đã mở rộng đủ 10 thuật ngữ) |
| Người duyệt đúng tầng | 20 | Chủ tịch hội đồng dữ liệu duyệt thuật ngữ liên khối; trưởng khối nghiệp vụ duyệt thuật ngữ riêng khối |
| Catalog có owner nghiệp vụ | 20 | Đủ 11/11 dòng có owner là chức danh nghiệp vụ, tách rõ steward và custodian, mô tả đã duyệt 11/11 |
| Lineage và lỗi | 20 | Đủ 7 cạnh thật, không cạnh sai; phân biệt rõ doanh_nghiep (dao động thật) và doi_tac/HK02 (lỗi đơn vị nghin_VND ở 67 dòng) kèm bằng chứng SQL |
| Hợp đồng kiểm tra được | 20 | Có đơn vị VND, 3 ngưỡng dạng số đã kiểm chứng trên dữ liệu thực tế, báo trước 14 ngày và đủ 4 bên dùng |
| Tổng | 100/100 | |
