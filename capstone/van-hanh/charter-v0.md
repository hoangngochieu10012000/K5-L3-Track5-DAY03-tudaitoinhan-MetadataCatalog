# Charter quản trị dữ liệu CaseCo · v0 · Nhóm tudaitoinhan

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu (chịu trách nhiệm cuối cùng về tiêu chuẩn catalog và glossary toàn công ty; các steward dữ liệu vận hành hằng ngày theo từng miền).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): `11/11` (100%) bộ dữ liệu trong phạm vi Lab 3 (owner `11/11`, mô tả đã duyệt `11/11`, dữ liệu cá nhân `11/11`), đo ngày `2026-12-02`.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Đạt ≥ 95% độ phủ "đủ cả ba" cho toàn bộ bộ dữ liệu trọng yếu (CDE) vào ngày `2027-03-02`, đi kèm chỉ số chất lượng **tỷ lệ mô tả và owner được xác nhận khớp thực tế khi kiểm toán mẫu hằng tháng đạt ≥ 90%** và **0 thuật ngữ liên khối bị trùng tên/khác định nghĩa**.
- Quy tắc mô tả do AI viết: Mọi mô tả do AI đề xuất chưa có người kiểm tra phải mở đầu bằng `[AI, chưa duyệt]` và không được tính vào độ phủ đã duyệt; chỉ steward mới được xóa tiền tố sau khi đối chiếu dữ liệu thực tế (và chịu trách nhiệm như tự viết). AI không được tự chọn owner, steward, cột dữ liệu cá nhân hay CDE; không đưa giá trị thật của cột PII vào prompt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Bất kỳ khối nghiệp vụ hoặc steward nào đề xuất (`Nháp`) → Steward miền kiểm tra đủ 3 thành phần (sự kiện, khoảng thời gian, hệ thống nguồn) và phần loại trừ (`Chờ duyệt`) → Thuật ngữ riêng một khối do Trưởng khối nghiệp vụ đó ký, thuật ngữ liên khối do Chủ tịch hội đồng dữ liệu ký (`Đã duyệt` kèm số phiên bản và ngày hiệu lực) → Khi thay đổi định nghĩa, giữ bản cũ ở trạng thái `Hết hiệu lực` và công bố đối chiếu tác động trước khi áp dụng.
- Nhịp rà lại catalog và glossary: Rà soát định kỳ **hằng quý** (tuần đầu mỗi quý) cho toàn bộ bảng catalog và glossary; rà soát **đột xuất trong vòng 5 ngày làm việc** khi có thay đổi schema, thêm đối tác thanh toán mới, thay đổi định nghĩa KPI hoặc phát sinh sự cố chất lượng dữ liệu.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Nhóm có thể chạy AI sinh mô tả hàng loạt rồi xóa hàng loạt nhãn `[AI, chưa duyệt]` mà không kiểm tra thực tế, hoặc gán một chức danh hình thức làm owner cho mọi bảng để đẩy độ phủ lên 100%. Nhóm chặn bằng 3 cơ chế: (1) kiểm toán ngẫu nhiên 10% dòng catalog mỗi tháng so với dữ liệu và SQL thực tế, (2) chỉ tính là đã duyệt khi steward ký xác nhận trên PR/lịch sử thay đổi, và (3) gắn chỉ số chất lượng đi kèm (số sự cố hiểu nhầm định nghĩa/đơn vị trên dashboard) thay vì chỉ thưởng theo % độ phủ.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
