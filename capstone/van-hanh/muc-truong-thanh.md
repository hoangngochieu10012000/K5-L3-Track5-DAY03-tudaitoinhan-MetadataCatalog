# Mức trưởng thành governance của CaseCo · Nhóm tudaitoinhan

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Metadata và glossary** theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 3 kiểm bằng chứng của dòng Metadata và glossary trong repo này; các dòng khác ghi đường dẫn ở repo Ngày 2.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `TEAM.md`, `capstone/catalog/README.md` (đã tách owner nghiệp vụ, steward, custodian cho 11 bộ dữ liệu; chép bổ sung RACI Ngày 2 ở Ngày 12) | Bổ sung ma trận RACI đầy đủ và định kỳ rà lại người phụ trách khi đổi nhân sự |
| Cơ quan và quyết định | 2 | `capstone/thuat-ngu.md`, `capstone/van-hanh/charter-v0.md` (đã phân tầng người duyệt liên khối là Chủ tịch hội đồng dữ liệu và trưởng khối cho thuật ngữ riêng khối) | Thiết lập nhật ký quyết định `capstone/quyet-dinh/` và lịch họp hội đồng dữ liệu định kỳ |
| Chính sách và tiêu chuẩn | 2 | `capstone/van-hanh/charter-v0.md`, `capstone/catalog/hop-dong-chuyen-di.md` (đã có quy tắc mô tả AI, luồng duyệt thuật ngữ và hợp đồng dữ liệu mẫu) | Mở rộng chính sách sang chất lượng dữ liệu, bảo vệ PII và lưu giữ dữ liệu ở các ngày sau |
| Metadata và glossary | 4 | `capstone/catalog/README.md`, `capstone/thuat-ngu.md`, `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `capstone/catalog/lineage-tu-dong.md`, `capstone/catalog/golden-record-tai-xe.md`, `capstone/catalog/hop-dong-chuyen-di.md`, `capstone/van-hanh/charter-v0.md` | Đo mức độ sử dụng catalog thực tế, tự động hóa kiểm tra hợp đồng trong pipeline và kiểm toán mẫu độ chính xác hằng tháng |
| Chất lượng dữ liệu | 2 | `capstone/catalog/hop-dong-chuyen-di.md`, `ngay-03/lab-catalog.md` (đã phát hiện lỗi đơn vị `nghin_VND` ở đối tác `HK02` và đặt 3 ngưỡng kiểm tra cho `chuyen_di`) | Viết kiểm tra tự động đơn vị tiền `don_vi` trong `02_stg_thanh_toan.sql` và `03_doanh_thu_theo_kenh.sql` ở Ngày 4 |
| Bảo vệ dữ liệu cá nhân | 1 | Chưa có chính sách phân loại và kiểm soát truy cập PII chính thức (mới đánh dấu cột `Dữ liệu cá nhân` Có/Không trong `capstone/catalog/README.md`) | Xây dựng danh mục PII chi tiết, quy tắc ẩn danh/che dữ liệu và kiểm soát quyền truy cập ở Ngày 6 |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Nhóm ưu tiên nâng chiều **Chất lượng dữ liệu** (từ mức 2 lên mức 4) và **Bảo vệ dữ liệu cá nhân** (từ mức 1 lên mức 3), vì sự cố đối tác `HK02` cho thấy chỉ cần một lỗi đơn vị tiền không được chặn tự động đã làm lệch ngay quyết định phân bổ ngân sách Marketing, còn dữ liệu tài xế và hành khách (`chuyen_di`, `tai_xe_*`) chứa nhiều thông tin nhạy cảm cần kiểm soát truy cập chặt chẽ.
