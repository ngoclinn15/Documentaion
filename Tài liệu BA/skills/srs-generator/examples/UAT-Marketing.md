# UAT · Dashboard Marketing

[Quay lại SRS](SRS-Marketing.md)

Giữ mã gốc và thêm mã trang làm khóa truy vết. Tên trường được diễn giải theo nghĩa nghiệp vụ. Các tiêu chí còn phương án 0 hoặc trống cần xác nhận trước khi đánh giá đạt hay không đạt.

## D1 · Chi phí và hiệu quả

| Trang / Mã nguồn | Chỉ số | Tiêu chí | Cách kiểm tra | Kết quả mong đợi |
|---|---|---|---|---|
| D1 / AC-D1-01 | MKT ROI | KPI phải tính theo (Revenue MKT - MKT Cost) / MKT Cost | Chọn một kỳ → lấy Revenue MKT và MKT Cost từ nguồn → tính tay | Dashboard = kết quả tính tay. MKT Cost = 0 không được báo lỗi/chia 0 |
| D1 / AC-D1-02 | CPL | CPL = Total MKT Cost / Total Leads | Đối chiếu Cost và Total Leads cùng filter context | CPL khớp phép chia từ 2 KPI thành phần |
| D1 / AC-D1-03 | Chi phí / Sale Opty | Total MKT Cost / Sale Opty | Query Cost và số Sale Opty trong cùng kỳ | Giá trị dashboard khớp nguồn |
| D1 / AC-D1-04 | Chi phí / Sale Win | Total MKT Cost / Sale Win | Query Cost và Sale Win trong cùng kỳ | Giá trị dashboard khớp phép tính |
| D1 / AC-D1-05 | Total Revenue MKT | Chỉ cộng doanh thu thuộc phạm vi Marketing theo rule đã chốt; chỉ tính Opportunity thành công | Lấy danh sách Opty đủ điều kiện → SUM giá trị đơn hàng | Tổng trên dashboard = SUM nguồn, không bao gồm Opty ngoài phạm vi MKT |
| D1 / AC-D1-06 | First Order Revenue | xác định Opportunity thành công đầu tiên có Channel ≠ "Sales"; mỗi Customer chỉ lấy đơn đầu tiên | Chọn mẫu Customer có nhiều Opty → sort theo ngày → xác định đơn đầu → đối chiếu giá trị đơn hàng | Mỗi Customer chỉ đóng góp doanh thu của First Order hợp lệ |
| D1 / AC-D1-07 | First Order Revenue – khách mua nhiều lần | Customer có đơn đầu năm 2025 và mua tiếp 2026 thì đơn 2026 không được coi là First Order | Chọn Customer có giao dịch nhiều năm và lọc 2025/2026 | First Order chỉ xuất hiện tại kỳ chứa đơn đầu tiên |
| D1 / AC-D1-08 | First Order Revenue – loại Sales | Opportunity có Channel = "Sales" không được tính First Order Revenue | Query Customer có cả Sales và non-Sales opportunity | Chỉ Opportunity Channel ≠ "Sales" được xét |
| D1 / AC-D1-09 | First Order / Revenue | First Order Revenue / Total Revenue MKT | Tính từ hai KPI đã nghiệm thu | % trên dashboard khớp phép chia |
| D1 / AC-D1-10 | Total Cost MKT | Tổng chi phí phải lấy đúng phạm vi chi phí Marketing | SUM nguồn chi phí MKT theo kỳ | Dashboard khớp nguồn theo kỳ/filter |
| D1 / AC-D1-11 | Total Leads | Đếm tổng Lead theo rule: Lead được tạo trực tiếp + đối tượng Lead/Opty phát sinh theo luồng đã thống nhất; không double count cùng ID | Query danh sách record → kiểm tra từng nhóm | Tổng = tổng tập hợp hợp lệ sau khi loại trùng theo business key |
| D1 / AC-D1-12 | Sale Opty | Đếm DISTINCT Opportunity hợp lệ, bao gồm cả trường hợp Opty được chuyển Sale nhưng Sale từ chối theo rule nghiệp vụ | Query mã cơ hội theo điều kiện Sale Opty | Dashboard = DISTINCTCOUNT tập Opty hợp lệ |
| D1 / AC-D1-13 | Sale Win | Chỉ đếm DISTINCT Opportunity có trạng thái "Thành Công" và đáp ứng phạm vi Sale Win | Query mã cơ hội + trạng thái cơ hội | Không bao gồm Lost/Open/Cancelled; không double count |
| D1 / AC-D1-14 | MKT Cost Ratio | Total MKT Cost / Total Revenue MKT | Tính tay từ 2 KPI | Dashboard hiển thị đúng tỷ lệ/% |
| D1 / AC-D1-15 | Revenue / Chi phí | Revenue MKT / MKT Cost | Tính tay từ Revenue MKT và Cost | Kết quả dashboard khớp; Cost = 0 không gây lỗi |
| D1 / AC-D1-16 | Filter | Các KPI phải thay đổi đúng theo Time, Employee, Team, Region, BU/Mảng, Channel… nếu chiều đó có dữ liệu | Test từng filter và kết hợp 2–3 filter | Tất cả KPI và visual liên quan phản ánh cùng filter context |
| D1 / AC-D1-17 | Đối soát tổng | Tổng KPI trên dashboard phải khớp query trực tiếp từ semantic/DWH với cùng điều kiện | Query nguồn theo cùng kỳ/filter | Chênh lệch = 0, trừ trường hợp có quy tắc rounding được thống nhất |
| D1 / AC-D1-18 | Không có dữ liệu | Khi filter không có dữ liệu, KPI không được tạo giá trị sai hoặc lỗi | Chọn kỳ/BU không có record | Hiển thị 0 hoặc Blank theo thiết kế, không NaN/Infinity/Error |

## D2 · Hiệu suất Tele

| Trang / Mã nguồn | Chỉ số | Tiêu chí | Cách kiểm tra | Kết quả mong đợi |
|---|---|---|---|---|
| D2 / AC-TM-01 | Total Leads | KPI phải đếm đúng tổng Lead theo nghiệp vụ đã xác định: Lead được tạo trực tiếp + Lead thuộc luồng phát sinh từ cơ hội; không được đếm trùng cùng một mã Lead | Chọn một kỳ và nhân viên Tele cụ thể → query mã Lead từ CRM → đối chiếu với Dashboard | Total Leads trên Dashboard bằng số Lead hợp lệ theo rule và không double count |
| D2 / AC-TM-02 | Total Leads – Filter | Total Leads phải thay đổi đúng theo kỳ, nhân viên Tele và các filter liên quan | Chọn lần lượt Time/Employee/BU/Source và đối chiếu danh sách Lead nguồn | KPI phản ánh đúng tập Lead thuộc filter đang chọn |
| D2 / AC-TM-03 | Leads đã xử lý | Lead được xem là đã xử lý khi status <> 1. KPI = Total Lead − số Lead có status = 1 | Chọn một kỳ → đếm Total Lead → đếm Lead status = 1 → lấy hiệu | Dashboard bằng kết quả tính từ nguồn |
| D2 / AC-TM-04 | Leads đã xử lý – Status | Không được tính Lead có status = 1 vào Leads đã xử lý | Chọn mẫu Lead có status = 1 và kiểm tra KPI/detail | Lead đó không đóng góp vào Leads đã xử lý |
| D2 / AC-TM-05 | Opty New | Đếm đúng các Opportunity thuộc phạm vi Opty New theo rule đã thống nhất, bao gồm trường hợp Opportunity được tạo và trường hợp Sale từ chối | Query DISTINCT mã cơ hội từ CRM theo cùng điều kiện | Dashboard bằng số Opportunity hợp lệ, không double count |
| D2 / AC-TM-06 | Opty Win | Chỉ đếm Opportunity có trạng thái cơ hội = "Thành Công" | Query DISTINCT mã cơ hội có trạng thái Thành Công | Dashboard bằng số Opty Win trong nguồn; không tính các trạng thái khác |
| D2 / AC-TM-07 | Conversion Rate | KPI phải tính Opty Win / Total Leads × 100% | Lấy Opty Win và Total Leads đã đối soát → tính tay | Conversion Rate trên Dashboard khớp kết quả tính tay |
| D2 / AC-TM-08 | Conversion Rate – chia 0 | Khi Total Leads = 0, KPI không được phát sinh lỗi chia cho 0 | Chọn kỳ/filter không có Lead | Hiển thị 0% hoặc Blank theo thiết kế; không Error/Infinity |
| D2 / AC-TM-09 | Total Revenue | Chỉ cộng giá trị đơn hàng của Opportunity có trạng thái cơ hội = "Thành Công" và nhóm phễu ≠ "sale" | Query các Opportunity đủ hai điều kiện → SUM giá trị đơn hàng | Total Revenue Dashboard bằng SUM nguồn và không chứa doanh thu thuộc nhóm phễu = "sale" |
| D2 / AC-TM-10 | Total Revenue – loại Sale | Opportunity thành công nhưng nhóm phễu = "sale" không được đóng góp vào Total Revenue | Chọn mẫu Opty Thành Công thuộc Sale và kiểm tra | giá trị đơn hàng của Opty đó không được cộng vào KPI |
| D2 / AC-TM-11 | SLA đúng thời hạn | Lead đạt SLA khi đã chuyển đổi thành Opportunity và số ngày chuyển đổi ≤ 5 | Chọn Lead Converted có SLA lần lượt 3, 5 và >5 ngày | Lead 3 và 5 ngày đạt SLA; Lead >5 ngày không đạt SLA |
| D2 / AC-TM-12 | SLA Rate | SLA Rate = Số Lead Converted có SLA ≤ 5 ngày / Tổng Lead Converted × 100% | Query trạng thái = "Đã chuyển đổi" → phân nhóm ≤5 và >5 → tính tay | SLA Rate Dashboard khớp kết quả tính tay |
| D2 / AC-TM-13 | SLA – Lead chưa Converted | Lead chưa chuyển đổi thành Opportunity không được đưa vào mẫu số SLA Rate theo rule hiện tại | Chọn Lead chưa Converted và kiểm tra | Lead không ảnh hưởng tử số và mẫu số SLA Rate |
| D2 / AC-TM-14 | SLA – thiếu thời gian | Lead Converted nhưng số ngày chuyển đổi Blank không được tính là Lead đạt SLA | Chọn Lead Converted nhưng SLA Days Blank | Không được tính vào tử số Lead đạt SLA |
| D2 / AC-TM-15 | Lead tồn | Lead tồn = Total Leads - Leads đã xử lý; đồng thời phải đối soát được với Lead có trạng thái = "Mở" | Query Lead trạng thái = "Mở" và so với phép trừ hai KPI | Hai cách tính cho cùng kết quả |
| D2 / AC-TM-16 | Lead tồn – trạng thái | Chỉ Lead còn ở trạng thái "Mở" được xem là Lead tồn theo nghiệp vụ hiện tại | Chọn mẫu Lead Mở và Lead đã xử lý | Lead Mở được tính; Lead đã xử lý không được tính |
| D2 / AC-TM-17 | Filter toàn Page | Các KPI phải phản ứng đồng nhất với các filter áp dụng trên Page Tele Marketing | Test từng filter và kết hợp Time + Employee + BU/Source | Tất cả KPI hiển thị đúng cùng filter context |
| D2 / AC-TM-18 | Đối soát dữ liệu | Total Leads, Leads đã xử lý, Opty New, Opty Win, Revenue, SLA và Lead tồn phải truy ngược được về dữ liệu nguồn | Chọn một kỳ + một Tele cụ thể → query dữ liệu chi tiết và đối chiếu từng KPI | Số Dashboard khớp nguồn theo cùng điều kiện |
| D2 / AC-TM-19 | Không có dữ liệu | Khi filter không có record, KPI không được hiển thị giá trị sai hoặc lỗi | Chọn kỳ/nhân viên không có dữ liệu | Hiển thị 0/Blank theo thiết kế; không NaN/Error/Infinity |

## D3 · Bàn giao Sales

| Trang / Mã nguồn | Chỉ số | Tiêu chí | Cách kiểm tra | Kết quả mong đợi |
|---|---|---|---|---|
| D3 / AC-TM-01 | Tổng Opty Tele tạo | Chỉ đếm DISTINCT Opportunity thuộc nhóm phễu = CustomerCare và có mã Tele | Chọn một Tele + một kỳ → query danh sách mã cơ hội CustomerCare có mã Tele | Dashboard bằng DISTINCTCOUNT của tập Opty hợp lệ |
| D3 / AC-TM-02 | Tổng Opty Tele tạo | Opportunity thuộc Sale không được tính vào Opty Tele tạo | Chọn mẫu Opty nhóm phễu = Sale | Opty không đóng góp vào KPI |
| D3 / AC-TM-03 | Tổng Opty Tele tạo | Opportunity không có mã Tele không được tính | Chọn record CustomerCare nhưng mã Tele Blank | Record không được tính |
| D3 / AC-TM-04 | Opty chuyển Sale | Chỉ tính Opportunity đã được chuyển đổi từ Lead và bàn giao sang Sale theo rule đã chốt | Query danh sách Opty đã bàn giao Sale theo cùng kỳ/Tele | Dashboard bằng số DISTINCT Opty đã bàn giao |
| D3 / AC-TM-05 | Sale đã nhận xử lý | Opty có mức bàn giao = "SAOpty" phải được tính là Sale đã nhận xử lý | Chọn mẫu SAOpty và đối chiếu | Opty được tính vào KPI |
| D3 / AC-TM-06 | Sale đã nhận xử lý | MQOpty và SUAOpty không được tính vào Sale đã nhận xử lý | Chọn mẫu từng trạng thái | Chỉ SAOpty được tính |
| D3 / AC-TM-07 | Opty chờ xác nhận | Opty có mức bàn giao = "MQOpty" phải được tính vào nhóm chờ xác nhận | Query DISTINCT Opty MQOpty | Dashboard khớp nguồn |
| D3 / AC-TM-08 | Opty Lost | Opty có mức bàn giao = "SUAOpty" phải được tính vào nhóm Sale không nhận/Lost theo nghiệp vụ | Query DISTINCT Opty SUAOpty | Dashboard khớp nguồn |
| D3 / AC-TM-09 | Opty Win | Chỉ Opportunity có trạng thái cơ hội = "Thành Công" mới được tính Win | Query Opty theo trạng thái | Không tính Open/Lost/Cancelled; không double count |
| D3 / AC-TM-10 | Opty Win – phạm vi Tele | Nếu KPI được định nghĩa là Opty Win của Tele thì Win phải thuộc tập Opty Tele trước khi được tính | Chọn một Opty Win ngoài phạm vi Tele | Không được tính vào Opty Win Tele |
| D3 / AC-TM-11 | Tỷ lệ nhận xử lý | KPI = Sale đã nhận xử lý / Tổng Opty đã chuyển Sale × 100% | Lấy hai KPI thành phần và tính tay | % Dashboard bằng kết quả tính tay |
| D3 / AC-TM-12 | Tỷ lệ nhận xử lý | Khi Opty chuyển Sale = 0 không được phát sinh lỗi chia 0 | Chọn filter không có Opty chuyển Sale | Hiển thị 0%/Blank theo thiết kế |
| D3 / AC-TM-13 | Tỷ lệ Win | KPI = Opty Win / Tổng Opty Tele tạo × 100% | Lấy Opty Win và Tổng Opty Tele tạo → tính tay | Dashboard khớp kết quả |
| D3 / AC-TM-14 | Tỷ lệ Win | Khi Tổng Opty Tele tạo = 0 không được lỗi chia 0 | Chọn kỳ/Tele không có Opty | 0%/Blank, không Error/Infinity |
| D3 / AC-TM-15 | Doanh thu Opty Tele | Chỉ cộng giá trị đơn hàng của Opportunity thuộc phạm vi Tele và đáp ứng điều kiện ghi nhận doanh thu | Query danh sách Opty hợp lệ → SUM giá trị đơn hàng | Dashboard bằng tổng nguồn |
| D3 / AC-TM-16 | Doanh thu Opty Tele | Opty không thuộc phạm vi Tele không được đóng góp doanh thu | Chọn mẫu Opty Sale/không có Telesale | giá trị đơn hàng không được cộng |
| D3 / AC-TM-17 | Không double count | Một mã cơ hội chỉ được tính một lần trong các KPI số lượng | Tìm Opty xuất hiện nhiều record → đối chiếu | DISTINCTCOUNT vẫn = 1 |
| D3 / AC-TM-18 | Filter Tele | Khi chọn một Tele, toàn bộ KPI chỉ phản ánh Opportunity thuộc Tele đó | Chọn từng telesale/mã Tele | Tất cả KPI thay đổi đúng theo Tele |
| D3 / AC-TM-19 | Filter thời gian | Khi thay đổi kỳ báo cáo, các KPI phải phản ánh đúng dữ liệu thuộc kỳ theo date rule đã thống nhất | Test tháng/quý/năm | Dashboard khớp query cùng kỳ |
| D3 / AC-TM-20 | Đối soát tổng | Các KPI tổng phải khớp dữ liệu nguồn khi áp cùng điều kiện | Chọn một Tele + một kỳ → query toàn bộ funnel | Chênh lệch = 0 |
