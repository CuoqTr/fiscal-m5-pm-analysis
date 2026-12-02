# Áp dụng kỹ thuật quản lý dự án vào FI$Cal Milestone 5

Bộ dữ liệu và minh chứng cho báo cáo cuối kỳ môn Quản lý dự án hệ thống thông tin. Báo cáo phân tích hai nhóm ưu tiên P1 và P2 thuộc Milestone 5 của dự án FI$Cal, dựa trên Special Project Report 8 (SPR 8), Special Project Report 9 (SPR 9) và các báo cáo kiểm toán của bang California.

## Cấu trúc bộ dữ liệu

| Thư mục hoặc tệp | Nội dung |
| --- | --- |
| [`01_Input/`](01_Input/) | Báo cáo gốc SPR 8 và SPR 9, các bảng trích từ báo cáo, số liệu kiểm toán và báo cáo thường niên. |
| [`02_Output/`](02_Output/) | Bảng kết quả phân tích, workbook Excel, tệp lịch và WBS trên ProjectLibre, cùng hình minh chứng dùng trong báo cáo. |
| [`00_DOC_TRUOC.md`](00_DOC_TRUOC.md) | Hướng dẫn sử dụng bộ dữ liệu và đối chiếu kết quả theo từng kỹ thuật. |
| [`00_Kiem_tra_tep.csv`](00_Kiem_tra_tep.csv) | Danh sách tệp, kích thước và mã SHA-256 để kiểm tra tính toàn vẹn. |

## Kỹ thuật và kết quả phân tích

| Kỹ thuật | Kết quả chính | Minh chứng |
| --- | --- | --- |
| **WBS và truy vết phạm vi** | Ánh xạ 91/91 chức năng vào các gói công việc. Có căn cứ xác định đợt phát hành ở cấp gói cho 37 chức năng. 54 chức năng còn lại chưa xác định được đợt từ dữ liệu công khai. | [Workbook WBS, trang tính `Scope_Trace`](02_Output/02_Bang_tinh_lam_viec/FICal_M5_WBS.xlsx) |
| **Đối chiếu tiến độ** | Hạn triển khai đủ P1/P2 dịch 11 tháng từ SPR 8 sang SPR 9. Ba đợt phát hành thực tế diễn ra đúng tháng theo kế hoạch điều chỉnh trong SPR 9. | [So sánh SPR 8 và SPR 9](02_Output/01_Bang_ket_qua_bao_cao/Bang_5_3a_Sai_lech_SPR8_vs_SPR9.csv) · [Đối chiếu thực tế với SPR 9](02_Output/01_Bang_ket_qua_bao_cao/Bang_5_3b_Phat_hanh_thuc_te_vs_SPR9.csv) |
| **Quản lý rủi ro và vấn đề** | Lập sổ theo dõi từ Phụ lục D của SPR 9 và kiểm tra độ nhạy của thứ hạng khi giảm từng yếu tố xác suất hoặc tác động một bậc. | [Sổ rủi ro](02_Output/02_Bang_tinh_lam_viec/FICal_M5_Risk_Register.xlsx) · [Bảng kiểm tra độ nhạy](02_Output/01_Bang_ket_qua_bao_cao/Bang_5_4a_Do_nhay_diem_rui_ro.csv) |
| **Đánh giá kiểm thử chấp nhận người dùng (UAT)** | Tại kỳ báo cáo của SPR 9, 8/15 quy trình nghiệp vụ có tỷ lệ hoàn thành UAT bằng 0%, trong đó có 2 quy trình thuộc P1. | [Bảng UAT theo quy trình](02_Output/01_Bang_ket_qua_bao_cao/Bang_5_6_UAT_theo_BP.csv) |

## Cách kiểm chứng

1. Mở [danh mục nguồn](01_Input/00_Danh_muc_nguon.csv) để tra tài liệu gốc và vị trí trích dẫn. Với các bảng đầu vào có cột **Nguồn/Trang**, dùng cột này để đối chiếu từng dòng với tài liệu gốc.
2. Mở các [workbook Excel](02_Output/02_Bang_tinh_lam_viec/) để xem dữ liệu chi tiết và công thức. Khi nhập CSV vào Excel, chọn **Data → From Text/CSV**, mã hóa **UTF-8** và dấu phân cách **dấu phẩy**.
3. Dùng ProjectLibre để mở [tệp `.pod`](02_Output/03_ProjectLibre/FICal_WBS_lich_du_an.pod) hoặc nhập [tệp `.xml`](02_Output/03_ProjectLibre/FICal_WBS_ProjectLibre.xml) để xem cấu trúc WBS và lịch dự án.

Các điểm rủi ro và đầu mối xử lý trong sổ theo dõi là đánh giá hồi cứu và đề xuất của nghiên cứu. Mốc thời gian được giữ ở độ chính xác đến tháng khi nguồn chỉ công bố tháng. Đối với công tác xác minh dữ liệu sau phát hành, hồ sơ công khai ghi nhận tình trạng chậm và chưa cung cấp ngày hoàn thành thực tế, nên bảng đối chiếu để trống độ lệch định lượng.
