# Dữ liệu minh chứng FI$Cal Milestone 5 — P1/P2

Bộ dữ liệu đi kèm các kỹ thuật quản lý dự án tại Chương 5 và hồ sơ quản lý tại Chương 4. Mở các bảng CSV bằng Excel qua **Data → From Text/CSV**, chọn UTF-8 và dấu phẩy. Dùng ProjectLibre để mở tệp `.pod` hoặc nhập tệp `.xml`.

## 01_Input — Dữ liệu đầu vào

| Thư mục hoặc tệp | Nội dung |
| --- | --- |
| `00_Danh_muc_nguon.csv` | Tên tài liệu, vị trí sử dụng và đường dẫn đến nguồn chính thức. |
| `01_Tai_lieu_goc` | Hai PDF gốc SPR 8 (Rev. 3.0) và SPR 9 (Rev. 1.0). |
| `02_Bang_trich_tu_SPR` | Bảng 5 gồm 15 quy trình nghiệp vụ, kế hoạch cấp mốc và 49 sprint trong SPR 8, 91 Feature ID ở Phụ lục C, 20 dòng rủi ro/vấn đề ở Phụ lục D, cửa sổ UAT và bốn cặp mốc kế hoạch dùng để đối chiếu. Dữ liệu đọc từ biểu đồ chỉ gồm các dòng sử dụng trong phân tích. |
| `03_So_lieu_tu_kiem_toan_va_bao_cao_nam` | Tháng phát hành, tiến độ xác minh và nhân sự SCO từ kiểm toán 2021-039, số liệu tuổi tồn đọng IV&V từ kiểm toán 2017-039, chi phí và nhân sự Accenture từ báo cáo thường niên. |

Trong các CSV, cột **Nguồn/Trang** dẫn đến vị trí kiểm chứng cho từng dòng. Khi có cả **Trang** và **Trang_PDF**, **Trang** là số in trên tài liệu và **Trang_PDF** là số thứ tự trang trong tệp. Ngày chỉ được công bố đến tháng giữ độ chính xác tháng.

## 02_Output — Kết quả áp dụng

Các CSV trong `01_Bang_ket_qua_bao_cao` được xuất từ các bảng trong bản LaTeX. Các workbook trong `02_Bang_tinh_lam_viec` cung cấp dữ liệu chi tiết và công thức từ quá trình phân tích. `03_ProjectLibre` chứa tệp lịch và WBS. `04_Hinh_minh_chung` chứa hình WBS, Gantt, dashboard và biểu đồ đã dùng trong báo cáo.

| Kỹ thuật | Đầu vào chính | Tệp và kết quả đối chiếu |
| --- | --- | --- |
| K1. WBS và truy vết phạm vi | Phụ lục C của SPR 9 và mô tả các đợt phát hành | Xem `Scope_Trace` trong `FICal_M5_WBS.xlsx` và Bảng 5.2a–b. Có 91/91 chức năng gắn gói WBS. 37 có căn cứ xác định đợt ở cấp gói, 54 chưa xác định đợt. |
| K2. Đối chiếu tiến độ | Lịch SPR 8, lịch SPR 9 và ghi nhận kiểm toán 2021-039 | Xem Bảng 5.3a–b. Hạn triển khai đủ P1/P2 dịch 11 tháng giữa hai phiên bản kế hoạch. Hai mốc kết thúc UAT và mốc bắt đầu hỗ trợ được đối chiếu riêng. Ba đợt phát hành đúng tháng theo SPR 9. `Schedule_Var` hỗ trợ đối chiếu hạn chung và ba đợt phát hành. |
| K3. Rủi ro và vấn đề | Phụ lục D của SPR 9 và ghi nhận kiểm toán | Xem `FICal_M5_Risk_Register.xlsx`, `FICal_Kiem_chung_Aging_2017.xlsx` và Bảng 5.4–5.5. Bảng 5.4a dùng điểm xác suất × tác động để kiểm tra độ nhạy khi giảm riêng từng yếu tố một bậc. Điểm và đầu mối xử lý là đánh giá hồi cứu và đề xuất của nghiên cứu. |
| K4. Đánh giá UAT | Bảng 5 và Hình 5 của SPR 9, Hình 11 của SPR 8 | Xem `UAT_Gap` và Bảng 5.6–5.7. Chênh lệch là tỷ lệ xây dựng trừ tỷ lệ UAT, tính bằng điểm phần trăm. Có 8/15 quy trình UAT 0% tại kỳ báo cáo, gồm 2 quy trình P1. Đọc tỷ lệ cùng cửa sổ kiểm thử theo từng quy trình. |
| Theo dõi tổng hợp | Kết quả K1–K4 cùng ghi nhận về chi phí và nhân sự | Xem Bảng 4.4–4.8, Bảng 5.8, Bảng 7.1 và `FICal_M5_Ke_hoach_va_Dashboard.xlsx`. Dữ liệu xác nhận thời điểm phát hành và tình trạng chậm xác minh tại kỳ kiểm toán. Hai chỉ báo sau phát hành về số bộ đã xác minh và số sai khác quá hạn cần thêm dữ liệu từ SCO. |

**Quy ước kiểm tra.** Bảng 5.3 tính chênh lệch theo tháng lịch có tính phần chênh lệch năm. Với xác minh dữ liệu, hồ sơ công khai tại kỳ nghiên cứu cho biết trạng thái chậm và thiếu ngày hoàn thành thực tế nên ô chênh lệch định lượng để trống nếu được dùng. Kiểm chứng tuổi tồn đọng sử dụng dữ liệu IV&V năm 2017 và quy ước ngày đầu tháng khi nguồn chỉ có tháng. Chi phí thực chi tổng hợp FY 2020–21 bao gồm hỗ trợ M3/M4 và hoạt động M5. `00_Kiem_tra_tep.csv` ghi kích thước và mã SHA-256 của các tệp trong bộ nộp.
