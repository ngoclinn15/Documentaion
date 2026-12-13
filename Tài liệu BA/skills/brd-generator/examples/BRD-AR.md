# BRD mẫu · Dashboard quản lý công nợ phải thu (AR)

> Bản công khai đã ẩn danh, chuyển từ BRD v1.0 sang Markdown. Tên hệ thống dữ liệu nội bộ được thay bằng mô tả chức năng. Tài liệu đang ở trạng thái Draft. Các câu hỏi dưới đây là nhận xét biên tập, chưa phải quyết định nghiệp vụ.

[Khung BRD dùng lại](../assets/BRD-template.md) · [Hướng dẫn](../SKILL.md)

## Các điểm cần xác nhận trước khi duyệt

- **Q-01 · Tiền ứng.** SC-02 và TC-02 loại khoản âm khỏi mọi nhóm tuổi nợ, trong khi BR-AR-04 và mục 9 dùng nhãn tiền ứng. Finance có muốn hiển thị tiền ứng ở dòng riêng ngoài tổng Aging không?
- **Q-02 · Ngày đến hạn.** BR-AR-09 bắt đầu từ 0 ngày, BR-AR-23 bắt đầu từ 1 ngày. Khoản đến hạn hôm nay thuộc nhóm nào trên báo cáo và danh sách gọi?
- **Q-03 · Quá hạn KĐ.** Đối chiếu I-01, mục 10.1.1 và BR-AR-18. Cần xác nhận mốc bắt đầu tính, kỳ hạn áp dụng và điều kiện khác biệt với quá hạn thông thường.
- **Q-04 · Tỷ lệ.** Khi mẫu số bằng 0, từng KPI trả về 0 hay để trống? Phân biệt hiện trạng BR-AR-12 với yêu cầu BR-AR-17.
- **Q-05 · Dự phòng.** Ai cung cấp nguồn, công thức và bộ số liệu chuẩn cho BR-AR-19?
- **Q-06 · Phạm vi.** MR-01 đến MR-10 tập trung vào báo cáo. Cần bổ sung mã yêu cầu cho SC-09 đến SC-14 và xác định nơi ghi nhận cuộc gọi vì Power BI chỉ đọc.

**Ví dụ truy vết** · MR-04 → BR-AR-02, BR-AR-05 → SC-04 → TC-03. Cùng một khách hàng có khoản phải thu 100 triệu và khoản ứng 40 triệu ở hai hợp đồng khác nhau. Số dư ròng là 60 triệu, giá trị dùng phân tích tuổi nợ là 100 triệu.

| Thuộc tính | Giá trị |
| --- | --- |
| Tài liệu | Business Requirements Document – Dashboard Quản lý Công nợ phải thu |
| Phiên bản | v1.0 |
| Ngày lập | 21/09/2026 |
| Author | Business Analyst |
| Đơn vị nghiệp vụ | Finance |
| Đơn vị triển khai | Đội triển khai |
| Nguồn phân tích | Báo cáo mẫu, trang Dashboard và biên bản làm rõ nghiệp vụ AR. |
| Trạng thái | Draft – chờ Business Owner xác nhận các rule và mapping nguồn |

## 1. Tác giả, Quản lý thay đổi và Phê duyệt

### 1.1 Tác giả tài liệu

| Vai trò | Họ tên/Đơn vị | Trách nhiệm |
| --- | --- | --- |
| Author | Business Analyst | Tổng hợp yêu cầu, chuẩn hóa nghiệp vụ, lập BRD và quản lý thay đổi yêu cầu. |
| Business Owner | Finance (TBD người phê duyệt) | Xác nhận định nghĩa AR, tuổi nợ, công thức, phạm vi, nguồn dữ liệu và tiêu chí nghiệm thu. |
| Implementation Owner | Đội triển khai (TBD) | Xác nhận tính khả thi kỹ thuật, mapping dữ liệu, triển khai Data Warehouse/Semantic Model/Dashboard. |
| UAT Approver | Finance (TBD) | Đối chiếu số liệu, xác nhận dashboard đáp ứng nghiệp vụ và ký UAT. |

### 1.2 Kiểm soát tài liệu

| Version | Ngày | Mô tả thay đổi | Author | Trạng thái |
| --- | --- | --- | --- | --- |
| 0.1 | 20/09/2026 | Khởi tạo BRD từ sheet Dashboard và transcript làm rõ nghiệp vụ AR. | Business Analyst | Draft |
| 1.0 | TBD | Dự kiến cập nhật sau khi Finance xác nhận quy tắc, nhóm tuổi nợ và nguồn chính thức. | BA Team | Pending approval |

### 1.3 Phê duyệt tài liệu

| Approver | Vai trò | Kết quả | Ngày | Ghi chú |
| --- | --- | --- | --- | --- |
| TBD | Business Owner – Finance | Pending | TBD | Xác nhận nghiệp vụ và số liệu. |
| TBD | DM/Product/Project Owner | Pending | TBD | Xác nhận phạm vi và kế hoạch. |
| TBD | Data/BI Lead – Đội triển khai | Pending | TBD | Xác nhận nguồn dữ liệu và giải pháp triển khai. |

## 2. Tóm tắt tổng quan

Dashboard Quản lý Công nợ phải thu (Accounts Receivable – AR) nhằm cung cấp một góc nhìn thống nhất về số dư phải thu, nợ quá hạn, nợ quá hạn khó đòi/dự phòng và cơ cấu công nợ theo nhiều chiều phân tích: năm, tuổi nợ, BU, đối tượng khách hàng, chi nhánh, nhân viên bán hàng và khách hàng.

Điểm nghiệp vụ khác biệt giữa “Tổng công nợ phải thu” và “Công nợ dùng để phân tích tuổi nợ”. Tổng công nợ phản ánh số dư ròng, có bao gồm các khoản số âm/tiền ứng để phản ánh đúng số dư tổng thể. Ngược lại, phân tích tuổi nợ các khoản phải thu có số dư dương; các khoản âm được đưa vào bucket tuổi nợ là “Tiền tạm ứng” và không được gán vào nhóm “Chưa đến hạn”. Vì vậy, tổng giá trị trên biểu đồ tuổi nợ có thể lớn hơn số dư AR ròng.

Đối với cùng một khách hàng, hệ thống không được bù trừ các khoản nợ và khoản ứng giữa các hợp đồng/đơn hàng khác nhau khi phân tích tuổi nợ. Mỗi khoản phải thu dương phải được phân loại tuổi nợ tại cấp giao dịch/chứng từ, do đó một khách hàng có thể đồng thời xuất hiện ở nhiều bucket tuổi nợ.

Góc nhìn phân tích AR sang hỗ trợ vận hành thu hồi nợ. Hệ thống cần tổng hợp công nợ theo khách hàng, tự xác định mức ưu tiên, đề xuất tần suất và lịch liên hệ, đồng thời lưu kết quả liên hệ, ngày hẹn và số tiền cam kết. Dữ liệu liên hệ và lịch sử làm việc phải gắn với Mã khách hàng để không bị mất hoặc gán sai khi danh sách ưu tiên thay đổi sau mỗi kỳ cập nhật dữ liệu.

## 3. Thuật ngữ và từ viết tắt

| Thuật ngữ | Định nghĩa trong tài liệu |
| --- | --- |
| AR / Công nợ phải thu | Khoản tiền khách hàng còn phải thanh toán cho doanh nghiệp. |
| AR Balance / Phải thu | Số dư công nợ phải thu tại kỳ báo cáo. Theo transcript, góc nhìn tổng thể sử dụng số dư ròng. |
| Số dư dương | Khoản khách hàng đang nợ doanh nghiệp; được đưa vào phân tích tuổi nợ. |
| Số dư âm / Tiền ứng | Khoản khách hàng ứng trước/credit balance; không được đưa vào tuổi nợ. |
| Quá hạn | Khoản phải thu đã vượt ngày đến hạn theo logic nguồn hiện có. |
| Quá hạn KĐ | Chờ Finance xác nhận. Xem Q-03. |
| Dự phòng (DP) | Chỉ tiêu dự phòng hiển thị trên dashboard; công thức/điều kiện nghiệp vụ cần xác nhận theo nguồn chuẩn. |
| Tuổi nợ / Aging | Phân loại khoản phải thu dương theo số ngày quá hạn/chưa đến hạn. |
| BU | Business Unit; dashboard hiện có BU-A, BU-B, …. |
| Branch | Chi nhánh; dashboard hiện có CN-A, CN-B, …. |
| ĐTKH | Đối tượng khách hàng; ví dụ Distributor, Key Account, Dealer, OEM, SI, End User… |
| Doanh số | Doanh số theo kỳ dùng để so sánh tỷ lệ công nợ/doanh số. |
| Nợ khó đòi | Nhóm khoản phải thu có rủi ro thu hồi cao và cần được thể hiện riêng trên dashboard. Tiêu chí xác định cụ thể (theo số ngày quá hạn, trạng thái nghiệp vụ hoặc cờ đánh dấu) cần đơn vị nghiệp vụ xác nhận trước khi khóa rule. |
| Kế hoạch gọi nợ | Danh sách khách hàng cần liên hệ được sắp xếp theo mức ưu tiên và số tiền quá hạn. |
| Mức ưu tiên gọi | Cấp độ xử lý từ Khẩn cấp đến Theo dõi, xác định theo số ngày quá hạn lớn nhất và trạng thái đến hạn. |
| Ngày quá hạn lớn nhất | Giá trị lớn nhất của Số ngày nợ trong các khoản quá hạn của cùng một khách hàng. |
| Nhắc trước hạn | Khách hàng có công nợ dương và khoản gần đến hạn trong tối đa 5 ngày. |
| Cam kết thanh toán | Ngày và số tiền khách hàng xác nhận sẽ thanh toán sau khi được liên hệ. |
| Kết quả liên hệ | Trạng thái của lần làm việc gần nhất, ví dụ hẹn thanh toán, thanh toán một phần, khó khăn hoặc không nghe máy. |
| Danh sách theo dõi | Khách hàng chưa thuộc nhóm cần gọi, bao gồm khoản chưa đến hạn xa hơn 5 ngày hoặc số dư cần kế toán đối chiếu. |
| Customer AR Detail | Chi tiết công nợ của một khách hàng ở cấp giao dịch/chứng từ/hợp đồng/đơn hàng. Một khách hàng có thể đồng thời có khoản dương và khoản âm. |
| TL QH / % Quá hạn | Tỷ lệ quá hạn trên phải thu, theo công thức đang thể hiện trên Dashboard. |
| %CN/DS / %/DT | Tỷ lệ công nợ phải thu trên doanh số. |

## 4. Mục tiêu nghiệp vụ

- Cung cấp một nguồn báo cáo thống nhất để Finance theo dõi AR tổng thể và các khoản có rủi ro quá hạn.
- Phân tích công nợ theo các chiều Year, BU, Branch, ĐTKH, Sale và Customer để hỗ trợ quản trị thu hồi nợ.
- Phân tích tuổi nợ đúng bản chất: chỉ dựa trên các khoản phải thu dương, không trộn tiền ứng/số âm vào bucket tuổi nợ.
- Cho phép cùng một khách hàng xuất hiện ở nhiều nhóm tuổi nợ khi có nhiều chứng từ/hợp đồng có ngày đến hạn khác nhau.
- Đảm bảo số liệu dashboard có thể đối chiếu, truy vết về nguồn và giải thích được chênh lệch giữa AR ròng và Aging AR.
- Tự động ưu tiên khách hàng cần thu hồi nợ dựa trên tuổi nợ và số tiền quá hạn, giúp Finance tập trung vào các trường hợp rủi ro cao.
- Chuẩn hóa việc ghi nhận kết quả liên hệ, cam kết thanh toán và lịch sử làm việc theo Mã khách hàng.
- Chủ động nhắc trước hạn và tách riêng các khoản chưa đến hạn hoặc số dư cần đối chiếu.

## 5. Tổng quan và Mục tiêu dự án

Phạm vi BRD này tập trung vào dashboard AR được mô tả trên sheet “Dashboard” của workbook nguồn. Sheet hiện có các bảng thống kê theo Year, Loại nợ/Tuổi nợ, BU, ĐTKH, Branch, Nhân viên bán hàng, Khách hàng

- Chuẩn hóa định nghĩa và cách tính các KPI AR.
- Chuẩn hóa quy tắc xử lý số âm/tiền ứng trong tổng AR và tuổi nợ.
- Xác định rõ bảng/visual, chiều phân tích, bộ lọc, logic tính toán và nguồn dữ liệu tham chiếu.
- Làm cơ sở cho Data/BI team xây dựng hoặc refactor Semantic Model và Power BI page AR.
- Làm cơ sở UAT giữa đơn vị nghiệp vụ và Đội triển khai.
- Chuẩn hóa bộ quy tắc xếp hạng khách hàng cần gọi và lịch gọi đề xuất trong tuần.
- Xác định dữ liệu nhập, dữ liệu suy diễn và lịch sử cần lưu để nghiệp vụ gọi nợ không phụ thuộc vào thứ tự danh sách.

## 6. Phạm vi dự án

### 6.1 In Scope

- Dashboard AR tổng quan với KPI Phải thu, Quá hạn, Quá hạn KĐ và Dự phòng.
- Phân tích theo Year – Month - Day.
- Phân tích theo Loại nợ/Tuổi nợ: Chưa đến hạn; 0–15; 16–30; 31–60; 61–90; 91–120; >120 ngày.
- Phân tích theo BU.
- Phân tích theo ĐTKH.
- Phân tích theo Branch.
- Phân tích theo Sale ( nhân viên bán hàng).
- Phân tích theo khách hàng.
- Bộ lọc logic theo BU, Branch, kỳ báo cáo và các chiều liên quan đang được tham chiếu trên Dashboard ( Ngày - Tháng - Năm).
- Quy tắc xử lý số dương/số âm và không bù trừ khác hợp đồng khi phân tích tuổi nợ.
- Tổng quan kế hoạch gọi theo mức ưu tiên: số khách hàng, số hóa đơn quá hạn, tổng công nợ liên quan và tần suất liên hệ.
- Quản lý thông tin liên hệ khách hàng theo Mã khách hàng: người liên hệ, số điện thoại, email và Zalo.
- Ghi nhận kết quả gọi, người phụ trách gọi, ngày gọi, ngày hẹn thanh toán, số tiền cam kết, hình thức liên lạc và lịch sử ghi chú.
- Danh sách theo dõi khách hàng chưa đến hạn hoặc có số dư cần kế toán đối chiếu.

### 6.2 Out of Scope

- Thay đổi quy trình kế toán hoặc chính sách ghi nhận công nợ tại hệ thống nguồn.
- Tự động định nghĩa lại “Quá hạn KĐ” hoặc “Dự phòng” khi chưa có xác nhận nghiệp vụ chính thức.
- Thiết kế form nhập liệu AR mới.
- Thay đổi master BU/Branch/ĐTKH/Sale/Customer.
- Ngân sách triển khai chi tiết và nguồn lực nhân sự chưa được cung cấp.

## 7. Tiêu chí thành công

| ID | Tiêu chí thành công |
| --- | --- |
| SC-01 | KPI AR tổng thể khớp nguồn đối chiếu đã được Finance xác nhận tại cùng kỳ và cùng bộ lọc. |
| SC-02 | Tổng Aging chỉ bao gồm các dòng có số dư phải thu dương; số âm/tiền ứng không xuất hiện trong bất kỳ bucket tuổi nợ nào. |
| SC-03 | Một khách hàng có nhiều khoản phải thu ở nhiều ngày đến hạn có thể đóng góp vào nhiều bucket tuổi nợ. |
| SC-04 | Không bù trừ khoản dương của hợp đồng A với khoản âm/tiền ứng của hợp đồng B khi xác định tuổi nợ. |
| SC-05 | Tổng Aging có thể khác/tăng hơn AR ròng; dashboard có chú giải để người dùng hiểu nguyên nhân chênh lệch. |
| SC-06 | Các bảng theo Year/BU/Branch/ĐTKH/Sale/Customer phản ứng đúng với bộ lọc và cho phép đối chiếu số liệu. |
| SC-07 | Các tỷ lệ % Quá hạn, %QHKĐ và %CN/DS không phát sinh lỗi chia 0; trường hợp mẫu số 0 phải trả về blank/0 theo rule được chốt. |
| SC-08 | UAT có bảng test case chứng minh các tình huống số dương, số âm, cùng khách hàng nhiều hợp đồng và nhiều bucket tuổi nợ. |
| SC-09 | Mỗi Mã khách hàng chỉ xuất hiện một lần trong danh sách kế hoạch gọi tại cùng kỳ chụp dữ liệu. |
| SC-10 | Hệ thống gán đúng 8 nhóm xử lý: 6 nhóm quá hạn, Nhắc trước hạn và Theo dõi. |
| SC-11 | Trong cùng mức ưu tiên, khách hàng có công nợ quá hạn lớn hơn được xếp trước; nhóm Nhắc trước hạn và Theo dõi xếp theo tổng công nợ. |
| SC-12 | Kết quả liên hệ, ngày hẹn, số tiền cam kết và ghi chú được lưu theo Mã khách hàng và không mất khi danh sách được sắp xếp lại. |
| SC-13 | Các khoản chưa đến hạn hoặc số dư âm được đưa vào danh sách theo dõi; số dư âm hiển thị cảnh báo cần kế toán đối chiếu. |
| SC-14 | Người dùng có thể truy vết từ dòng kế hoạch gọi đến chi tiết công nợ và lịch sử liên hệ cấu thành. |

## 8. Hiện trạng

- Số liệu theo nhiều chiều nhưng logic số âm và tuổi nợ cần được chuẩn hóa để tránh người dùng hiểu rằng tổng Aging phải bằng AR ròng.
- KPI tổng quan đang lấy Phải thu, Quá hạn, Quá hạn KĐ và Dự phòng theo kỳ, BU, Branch.
- Bảng “THỐNG KÊ THEO LOẠI NỢ” có các nhóm tuổi nợ và tính TL QH, TL PT.
- Bảng “THỐNG KÊ THEO KHÁCH HÀNG” có Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %CN/DS và DP.
- Một số số dư âm xuất hiện trong các chiều tổng hợp (ví dụ ở BU/Branch/ĐTKH trong file), cho thấy cần phân biệt rõ AR ròng và Aging AR.
- Workbook gọi nợ nhận dữ liệu công nợ bằng cách thay toàn bộ dữ liệu tại sheet Dữ liệu; các sheet còn lại tính lại bằng công thức và file đang ở chế độ tính thủ công.
- Danh sách được tổng hợp một dòng cho mỗi Mã khách hàng, sau đó chia thành nhóm cần gọi và nhóm Theo dõi.
- Mức ưu tiên dựa trên số ngày quá hạn lớn nhất; trong cùng nhóm, file xếp theo công nợ quá hạn giảm dần.
- Thông tin liên hệ lấy từ DATA liên hệ; thông tin lần làm việc gần nhất và lịch sử ghi chú lấy từ sheet Ghi chú.
- Kết quả gọi và hình thức liên lạc hiện có nhiều biến thể nhập tự do, phát sinh khác biệt viết hoa và cách diễn đạt.

## 9. Trạng thái mục tiêu

- Một semantic definition thống nhất cho AR Balance, Aging AR, Overdue, Overdue KĐ và Provision.
- Dashboard Power BI thể hiện rõ hai góc nhìn: (1) AR Balance ròng; (2) Aging AR
- Aging được tính tại cấp dòng giao dịch/chứng từ/hợp đồng, sau đó mới aggregate lên Customer/BU/Branch.
- Khoản số âm được gắn nhãn là tạm ứng trong aging bucket.
- Có tooltip/note giải thích lý do Tổng Aging không nhất thiết bằng AR Balance ròng.
- Bảng chi tiết cho phép drill-through từ BU/Branch/Customer đến dòng công nợ để kiểm tra ngày đến hạn, số tiền và bucket.
- Các visual dùng cùng bộ filter context và cùng công thức được quản lý tập trung trong Semantic Model.
- Danh sách ưu tiên gọi được tính tự động từ nguồn công nợ đã làm sạch và cập nhật theo lịch tải dữ liệu thống nhất.
- Dữ liệu ghi nhận cuộc gọi được lưu ở bảng nghiệp vụ riêng, có người tạo, thời điểm tạo và lịch sử thay đổi; Power BI chỉ đọc và hiển thị dữ liệu này.
- Kết quả gọi và hình thức liên lạc dùng danh mục chuẩn, đồng thời vẫn cho phép ghi chú chi tiết dạng tự do.
- Từ danh sách gọi nợ, người dùng có thể drill-through đến chứng từ quá hạn và lịch sử cam kết thanh toán.

## 10. Các yêu cầu nghiệp vụ chính

| ID | Khu vực | Mục tiêu | Nội dung | Cách thể hiện | Nguồn/Tham chiếu |
| --- | --- | --- | --- | --- | --- |
| MR-01 | Bộ lọc chung | Dùng để lọc cho tất cả các chart/KPI được dựng trong dashboard | BU, Branch, Thời gian: Năm/Tháng/Ngày | Button/Tile Slicer | BU, Branch lấy theo dimension được mapping với dữ liệu AR; Năm/Tháng/Ngày lấy từ bảng Calendar. |
| MR-02 | AR Summary | Hiển thị KPI | Phải thu; Quá hạn; Quá hạn KĐ; Dự phòng; tỷ lệ tương ứng. | KPI Cards | Phải thu lấy theo AR tổng Quá hạn, Quá hạn KĐ lấy từ dữ liệu chi tiết AR/Aging. Dự phòng cần source kế toán riêng nếu chưa có trong AR View. |
| MR-03 | Theo Year | Phân tích lịch sử | Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %QHKĐ theo năm. | Table + Chart “Công Nợ Theo Năm” | nguồn vốn lưu động |
| MR-04 | Theo Loại nợ/Tuổi nợ | Phân tích aging | Chưa đến hạn; 0–15; 16–30; 31–60; 61–90; 91–120; >120 ngày. | Table + Chart “Công Nợ Theo Tuổi Nợ” | nguồn vốn lưu động |
| MR-05 | Theo BU | So sánh công nợ giữa BU | BU-A, BU-B, …; Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, tỷ lệ. | Table + Chart “Công Nợ Theo BU” | Dữ liệu chi tiết từ transaction: Ưu tiên sử dụng giá trị tại [trường phân bổ chính]. Trường hợp [trường phân bổ chính] không có dữ liệu (NULL/rỗng), hệ thống sử dụng giá trị tại [trường chi nhánh dự phòng]. |
| MR-06 | Theo ĐTKH | Phân tích theo phân khúc khách hàng | Distributor, Key Account, Dealer, Dealer 1, OEM, SI, End User, Service Engineer… | Table + Chart “Công Nợ Theo ĐTKH” | Mã KH dùng join AR với master khách hàng để lấy nhóm ĐTKH như Distributor, Dealer, OEM, SI. |
| MR-07 | Theo Branch | Phân tích theo chi nhánh | CN-A, CN-B, …; Doanh số, Phải thu, Quá hạn, Quá hạn KĐ và tỷ lệ. | Table + Chart “Công Nợ Theo BRANCH” | Ưu tiên sử dụng giá trị tại [trường phân bổ chính]. Trường hợp [trường phân bổ chính] không có dữ liệu (NULL/rỗng), hệ thống sử dụng giá trị tại [trường chi nhánh dự phòng]. Dữ liệu chưa chuẩn hóa. |
| MR-08 | Theo Sale | Xếp hạng/đối chiếu theo NVBH | Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn. | Table | Cần bổ sung thông tin nhân viên phụ trách các số dư đầu kỳ chưa ánh xạ được. |
| MR-09 | Theo Customer | Chi tiết rủi ro theo khách hàng | Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %CN/DS, DP. | Table + visual tỷ lệ | nguồn vốn lưu động |
| MR-10 | Filter Context | Tương tác bộ lọc | BU, Branch, kỳ báo cáo và filter liên quan phải áp dụng đồng nhất lên KPI/table/chart. | Slicer/Filter | TBD |

### 10.1 Yêu cầu chi tiết theo Dashboard

#### 10.1.1 Tổng quan Công nợ phải thu / Thẻ KPI

- Phải thu: số dư AR theo kỳ và filter hiện tại.
- Quá hạn: tổng khoản quá hạn theo logic nguồn.
- Quá hạn KĐ: chỉ tiêu hiện hữu, là phần công nợ chưa thanh toán sau khi đã vượt quá kỳ hạn thanh toán được quy định cho khách hàng. Kỳ hạn 60 ngày thì từ ngày thứ 61 trở đi, phần công nợ chưa thanh toán được xác định là Quá hạn KĐ.
- Dự phòng: chỉ tiêu hiện hữu; cần Finance xác nhận công thức.
- Tỷ lệ dự phòng: Dự phòng / phải thu
- Tỷ lệ quá hạn hiện thể hiện dưới dạng Quá hạn / Phải thu; tỷ lệ QHKĐ thể hiện Quá hạn KĐ / Phải thu.

#### 10.1.2 Bảng – Thống kê theo Năm

- Cột: Year, Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %QHKĐ.
- Cho phép so sánh xu hướng qua các năm; chart hiện lấy Phải thu, Quá hạn và % Quá hạn.
- Doanh số 2025 trên Dashboard lấy từ nguồn doanh số năm 2025 theo Branch và BU.

#### 10.1.3 Bảng – Thống kê theo Loại nợ / Tuổi nợ

- Bucket hiện có: Chưa đến hạn; 0–15; 16–30; 31–60; 61–90; 91–120; Lớn hơn 120 ngày.
- Chỉ các khoản số dư dương được phân bucket.
- Khoản âm/tiền đưa vào bảng tuổi nợ là tiền ứng, không đưa vào Chưa đến hạn.
- Cùng một khách hàng có thể đóng góp vào nhiều bucket nếu có nhiều giao dịch/hợp đồng khác nhau.
- TL QH và TL PT cần được tính trên tập dữ liệu phù hợp; tránh sử dụng AR ròng làm mẫu số cho cơ cấu aging nếu làm sai bản chất.

#### 10.1.4 Bảng – Thống kê theo BU

- Cột: BU, CN, Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %QHKĐ.
- BU hiện có BU-A, BU-B, ….
- Cho phép filter Branch và ngược lại để đối chiếu công nợ theo cấu trúc tổ chức.

#### 10.1.5 Bảng – Thống kê theo ĐTKH

- Cột: ĐTKH, Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %QHKĐ, %/DT.
- Visual dùng để xác định nhóm khách hàng có tỷ lệ công nợ/quá hạn cao.
- Không được diễn giải số âm ở một phân khúc như tuổi nợ âm; đó là net balance ở góc nhìn tổng hợp.

#### 10.1.6 Bảng – Thống kê theo Branch

- Cột: Branch, Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %QHKĐ.
- Branch hiện có CN-A, CN-B, ….
- Cho phép so sánh tỷ trọng và mức độ quá hạn giữa chi nhánh.

#### 10.1.7 Bảng Thống kê theo Sale

- Cột: Nhân viên bán hàng, Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn.
- Dùng cho quản trị trách nhiệm thu hồi công nợ theo sales owner.
- Không dùng bảng này để tự động đánh giá hiệu suất cá nhân ngoài phạm vi AR nếu chưa có rule.

#### 10.1.8 Bảng– Thống kê theo Khách hàng

- Cột: Khách hàng, Doanh số, Phải thu, Quá hạn, Quá hạn KĐ, % Quá hạn, %CN/DS, DP.
- Cho phép drill-through đến từng khoản phải thu.
- Khách hàng có cả khoản nợ dương và tiền ứng âm phải được hiển thị đúng ở hai góc nhìn: tổng balance có thể net; aging chỉ cộng các khoản dương.
- Không được offset hợp đồng A và hợp đồng B để quyết định tuổi nợ

### 10.2 Danh sách theo dõi và đối chiếu

- Khách hàng không thuộc nhóm cần gọi được đưa vào danh sách Theo dõi và xếp theo tổng công nợ giảm dần.
- Khách có tổng công nợ <= 0 phải hiển thị cảnh báo Dư có/dư âm - cần kế toán đối chiếu.
- Khách có công nợ dương và khoản gần đến hạn từ 0 đến 5 ngày phải chuyển sang nhóm Nhắc trước hạn, không nằm trong Theo dõi.

## 11. Rủi ro, Giả định, Vấn đề và Phụ thuộc (RAID)

| Loại | ID | Nội dung | Ảnh hưởng | Xử lý/Owner |
| --- | --- | --- | --- | --- |
| Risk | R-01 | Người dùng có thể kỳ vọng Tổng Aging AR = AR Balance ròng, trong khi Aging chỉ tính các khoản công nợ dương và không bao gồm tiền ứng/số dư âm. | Có thể dẫn đến hiểu nhầm số liệu và phát sinh chênh lệch khi đối chiếu UAT. | Tách rõ AR Balance ròng và Aging AR trên Dashboard; bổ sung tooltip/chú thích giải thích nguyên nhân chênh lệch. |
| Risk | R-02 | Các khoản có số dư âm/tiền ứng có thể bị đưa nhầm vào nhóm “Chưa đến hạn” khi phân loại tuổi nợ. | Làm sai tổng Aging và cơ cấu các nhóm tuổi nợ. | Chỉ thực hiện phân loại Aging đối với các khoản có số dư > 0. Khoản có số dư ≤ 0 không được đưa vào bất kỳ nhóm tuổi nợ nào. |
| Risk | R-03 | Việc xác định Branch cho giao dịch AR phụ thuộc vào hai trường [trường phân bổ chính] và [trường chi nhánh dự phòng]; trong đó một số bản ghi có thể bị thiếu dữ liệu tại [trường phân bổ chính] hoặc thông tin giữa hai trường không đồng nhất. | Có thể làm sai lệch kết quả phân bổ AR Balance theo Branch, dẫn đến số liệu tổng hợp giữa các chi nhánh không chính xác hoặc phát sinh các bản ghi không xác định được Branch. | Trường hợp [trường phân bổ chính] NULL/rỗng thì sử dụng [trường chi nhánh dự phòng] làm giá trị thay thế. Trường hợp cả hai trường đều không có dữ liệu hoặc phát sinh giá trị không đồng nhất cần được đưa vào danh sách kiểm tra/mapping trước khi tổng hợp lên dashboard. |
| Risk | R-04 | Dữ liệu theo Nhân viên bán hàng do đơn vị nghiệp vụ cung cấp hiện chưa đầy đủ hoặc chưa có mapping đầy đủ giữa Customer/Giao dịch AR và nhân viên phụ trách. | Có thể làm thiếu hoặc sai số liệu khi phân tích AR Balance, Aging, Overdue theo Nhân viên bán hàng; một số khách hàng có thể không được gán đúng Sales phụ trách. | đơn vị nghiệp vụ cần bổ sung và xác nhận đầy đủ dữ liệu/mapping Nhân viên bán hàng theo Customer hoặc theo giao dịch. Chỉ hiển thị phân tích AR theo Nhân viên bán hàng sau khi dữ liệu nguồn được đối soát và xác nhận đầy đủ. |
| Risk | R-05 | Dữ liệu BU/Branch hiện có sai lệch giữa cấp Transaction và dữ liệu chi tiết, dẫn đến phân bổ AR theo BU/Branch có thể không chính xác. | Có thể làm sai lệch số liệu AR Balance, Aging, Overdue khi phân tích theo BU/Branch; tổng số AR có thể vẫn khớp nhưng khi phân bổ xuống từng BU hoặc Branch sẽ không đúng với thực tế nghiệp vụ. | TBD |
| Assumption | A-01 | Dữ liệu nguồn có đầy đủ thông tin ngày phát sinh/ngày đến hạn để xác định số ngày công nợ và nhóm tuổi nợ. | Nếu thiếu hoặc sai ngày đến hạn, hệ thống không thể xác định chính xác Aging và Quá hạn KĐ. | Finance và Data xác nhận field dùng để tính Due Date / Aging Date trước khi triển khai. Owner: Finance / Data. |
| Assumption | A-02 | Master data của BU, Branch, ĐTKH, Sale và Customer đã được chuẩn hóa và mapping nhất quán. | Sai hoặc thiếu mapping có thể làm số liệu phân bổ sai theo từng chiều phân tích. | Data Owner rà soát và xác nhận master mapping trước UAT. |
| Issue | I-01 | Quá hạn KĐ là phần công nợ chưa được thanh toán sau khi vượt quá kỳ hạn thanh toán được quy định cho từng khách hàng. Ví dụ khách hàng có kỳ hạn thanh toán 60 ngày thì từ ngày thứ 61 trở đi, phần công nợ chưa thanh toán được xác định là Quá hạn KĐ. Kỳ hạn thanh toán áp dụng cho khách hàng không vượt quá 60 ngày. | Nếu kỳ hạn thanh toán của Customer không được xác định hoặc mapping sai, giá trị Quá hạn KĐ có thể bị tính sai. | Finance xác nhận kỳ hạn thanh toán của từng Customer; hệ thống/Data kiểm tra kỳ hạn không vượt quá 60 ngày và dùng kỳ hạn này để xác định Quá hạn KĐ. |
| Issue | I-02 | Công thức và điều kiện xác định Dự phòng (Provision) chưa được cung cấp đầy đủ trong nguồn nghiệp vụ hiện tại. | Chưa thể chốt logic tính toán và tiêu chí đối chiếu chỉ tiêu Dự phòng trên Dashboard. | Finance cung cấp công thức, điều kiện và nguồn dữ liệu chuẩn để BA/Data hoàn thiện Business Rule. Owner: Finance / BA. |

## 12. Business Rules

| Mã | Quy tắc | Nội dung | Nguồn |
|---|---|---|---|
| BR-AR-01 | AR Balance tổng thể | AR tổng thể được tính theo số dư ròng của tập dữ liệu trong filter context, bao gồm tác động của số dương và số âm/tiền ứng theo logic kế toán nguồn. | nguồn vốn lưu động |
| BR-AR-02 | Aging thay đổi | Chỉ các dòng có số dư công nợ > 0 mới được đưa vào phân tích tuổi nợ. | nguồn vốn lưu động |
| BR-AR-03 | Filter theo ngày | Chỉ được phép filter theo ngày từ tháng 2/2026 trở đi | TBD |
| BR-AR-04 |  Số dư âm | Dòng có số dư < 0 được hiểu là khoản ứng trước/credit balance bucket tuổi nợ “ tiền ứng”. | nguồn vốn lưu động |
| BR-AR-05 |  Không có hợp đồng chéo | Không bù trừ khoản dương của hợp đồng/đơn hàng A với khoản âm của hợp đồng/đơn hàng B khi tính tuổi nợ, dù cùng Customer. | Transcript |
| BR-AR-06 | Aging grain | Tuổi nợ phải xác định tại cấp khoản phải thu/chứng từ/hợp đồng trước khi tổng hợp lên Customer, BU, Branch hoặc các chiều khác. | nguồn vốn lưu động tĩnh · Dữ liệu động: Due date ( nguồn vốn lưu động) |
| BR-AR-07 | Multi-bucket customer | Một Customer được phép xuất hiện/đóng góp ở nhiều bucket tuổi nợ trong cùng kỳ báo cáo. | TBD |
| BR-AR-08 | Aging vs Net AR | Tổng Aging AR không bắt buộc bằng AR Balance ròng. Khi có khoản âm/tiền ứng, Aging AR có thể lớn hơn Net AR. | nguồn vốn lưu động |
| BR-AR-09 | Bucket list | Bucket hiện tại: Chưa đến hạn; 0–15; 16–30; 31–60; 61–90; 91–120; >120 ngày. | nguồn vốn lưu động ( Tuổi nợ) |
| BR-AR-10 | % Quá hạn | Theo công thức hiện có trên Dashboard, % Quá hạn = Quá hạn / Phải thu, có xử lý chia 0. | TBD |
| BR-AR-11 | % QHKĐ | Theo công thức hiện có trên Dashboard, %QHKĐ = Quá hạn KĐ / Phải thu ở các bảng tương ứng, trừ các ô có logic riêng cần review. | TBD |
| BR-AR-12 | %CN/DS | Ở bảng Customer, %CN/DS = Phải thu / Doanh số khi Doanh số > 0; trường hợp Doanh số = 0 trả về 0 theo công thức đang thấy. | TBD |
| BR-AR-13 | % DT | Phải thu / Doanh số | TBD |
| BR-AR-14 | TL quá hạn | Quá hạn/ tổng cộng các quá hạn | TBD |
| BR-AR-15 | TL phải thu |  Phải thu / Tổng cộng số phải thu | TBD |
| BR-AR-16 | Filter nhất quán | Tất cả KPI/table/chart phải dùng cùng kỳ, BU và Branch filter context khi so sánh trong cùng trang. | TBD |
| BR-AR-17 | Mẫu số bằng 0 | Các tỷ lệ phải trả về blank hoặc 0 theo rule chốt, không hiển thị lỗi chia 0. | TBD |
| BR-AR-18 | Quá hạn KĐ | Hệ thống tính tổng giá trị công nợ theo từng nhóm tuổi nợ, với điều kiện dữ liệu thuộc đúng kỳ, BU và Branch được chọn. Chỉ thực hiện tính khi dòng tuổi nợ tương ứng có dữ liệu; nếu không có thì trả về 0. | TBD |
| BR-AR-19 | Dự phòng | CHƯA CÓ CÔNG THỨC | TBD |
| BR-AR-20 | Tỷ lệ dự phòng | Dự phòng /phải thu | TBD |
| BR-AR-21 | Số HĐ quá hạn | Target rule: đếm chứng từ duy nhất có Số ngày nợ > 0 và Số dư > 0; không đếm dòng thanh toán/điều chỉnh âm như hóa đơn. | TBD |
| BR-AR-22 | Max ngày quá hạn | Lấy số ngày quá hạn lớn nhất trong các khoản quá hạn dương của cùng khách hàng. | TBD |
| BR-AR-23 | Phân nhóm ưu tiên | Gán lần lượt: >120; 91-120; 61-90; 31-60; 16-30; 1-15; Nhắc trước hạn; còn lại Theo dõi. | TBD |
| BR-AR-24 | Nhắc trước hạn | Nếu không có nợ quá hạn dương, tổng công nợ > 0 và ngày gần hạn nhất nằm trong khoảng 0 đến 5 ngày thì gán Nhắc trước hạn. | TBD |
| BR-AR-25 | Xếp hạng trong nhóm | Nhóm quá hạn xếp theo Công nợ quá hạn giảm dần; Nhắc trước hạn và Theo dõi xếp theo Tổng công nợ giảm dần. | TBD |

### 12.1 Ví dụ nghiệp vụ bắt buộc UAT

| Case | Dữ liệu | Kết quả mong đợi |
| --- | --- | --- |
| TC-01 | Customer A có HĐ A: +100 triệu, chưa đến hạn. | AR ròng +100; Aging: +100 vào Chưa đến hạn. |
| TC-02 | Customer A có HĐ B: -40 triệu tiền ứng. | AR ròng giảm 40; Aging không ghi nhận -40 ở bất kỳ bucket nào. |
| TC-03 | Customer A có HĐ A +100 chưa đến hạn và HĐ B -40 tiền ứng. | AR Balance ròng = +60; Aging = +100 Chưa đến hạn. Không net thành +60 để aging. |
| TC-04 | Customer A có +70 chưa đến hạn và +30 quá hạn 0–15 ngày. | AR/Aging tổng dương 100; Customer A đóng góp đồng thời 70 vào Chưa đến hạn và 30 vào 0–15 ngày. |
| TC-05 | Customer chỉ có -50 tiền ứng. | AR Balance có thể là -50 theo tổng thể; Aging = 0; Customer không xuất hiện như một khoản “Chưa đến hạn” 50. |

## 13. Tài liệu tham chiếu

| Tài liệu/Nguồn | Phạm vi sử dụng |
| --- | --- |
| Báo cáo mẫu – trang Dashboard | Nguồn chính để nhận diện bảng, cột, chart, công thức hiển thị, filter và các tên nguồn được tham chiếu trực tiếp trong công thức. |

## 14. Kế hoạch triển khai và Ngân sách

BRD không tự đặt ngân sách hoặc cam kết ngày go-live. Các mốc dưới đây là cấu trúc đề xuất để quản lý delivery và cần PM/Business Owner xác nhận.

| Giai đoạn | Deliverable | Owner đề xuất |
| --- | --- | --- |
| 1. Business confirmation | Chốt định nghĩa AR, Aging, Quá hạn KĐ, Dự phòng, due date và rule số âm. | Finance + BA |
| 2. Data mapping | Mapping field-level từ nguồn vào fact/dimension/semantic model. | Data/DE + BA |
| 3. Build | Xây/điều chỉnh dataset, measure và page Power BI AR. | BI/DE |
| 4. Internal QA | Đối chiếu KPI, aging buckets, filter context và test edge cases. | QA/BA/BI |
| 5. UAT | đơn vị nghiệp vụ đối chiếu số liệu, ký xác nhận. | Finance |
| 6. Go-live | Publish production + tài liệu hướng dẫn. | PM/BI/BA |

## Phụ lục A – Danh mục Dashboard

| # | Dashboard/Table/Visual | Chỉ tiêu chính | Chiều phân tích |
| --- | --- | --- | --- |
| 1 | KPI AR Summary | Phải thu, Quá hạn, Quá hạn KĐ, Dự phòng | Kỳ, BU, Branch |
| 2 | Thống kê theo Year | Doanh số, Phải thu, Quá hạn, QHKĐ, tỷ lệ | Year |
| 3 | Thống kê theo Loại nợ | Phải thu, Quá hạn, QHKĐ, TL QH, TL PT | Aging Bucket |
| 4 | Thống kê theo BU | Doanh số, AR, Overdue, QHKĐ, tỷ lệ | BU |
| 5 | Thống kê theo ĐTKH | Doanh số, AR, Overdue, QHKĐ, tỷ lệ, %/DT | ĐTKH |
| 6 | Thống kê theo Branch | Doanh số, AR, Overdue, QHKĐ, tỷ lệ | Branch |
| 7 | Thống kê theo Sale | Doanh số, AR, Overdue, QHKĐ, % quá hạn | Salesperson |
| 8 | Thống kê theo Customer | Doanh số, AR, Overdue, QHKĐ, % quá hạn, %CN/DS, DP | Customer |
| 9 | Chart Công Nợ Theo Năm | AR, Overdue, % Overdue | Year |
| 10 | Chart Công Nợ Theo Tuổi Nợ | AR/Aging distribution | Aging Bucket |
| 11 | Chart Công Nợ Theo BU | AR, Overdue, % Overdue | BU |
| 12 | Chart Công Nợ Theo ĐTKH | AR, Overdue, QHKĐ | ĐTKH |
| 13 | Chart Công Nợ Theo Branch | AR, Overdue, % Overdue | Branch |
| 14 | Visual TL Nợ Quá Hạn / Thống kê tuổi nợ | Tỷ lệ/quy mô theo nhóm | Customer/Aging |
