# US-MKT-001 · Regional Marketing Performance Analysis

**Phân tích hiệu quả Marketing theo khu vực địa lý**

| Thuộc tính | Nội dung |
|---|---|
| 1. Epic | [EP-MKT-001 · Quản trị hiệu quả Marketing](Epic-Marketing-Performance.md) |
| 2. Sub-Epic | [SE-MKT-001 · Phân tích chi phí và hiệu quả Marketing](Sub-Epic-Marketing-Analytics.md) |
| Trang Power BI | Chi phí & Hiệu quả MKT |
| Người dùng chính | Head Sales |
| Người dùng liên quan | Marketing Manager |
| Loại yêu cầu | Functional Requirement |
| Ưu tiên đề xuất | High |

## 3. User Story

> Là Head Sales, tôi muốn so sánh số Lead, số cơ hội kinh doanh (Opportunity), số cơ hội thành công (Opty Win), tỷ lệ thành công (Win Rate) và doanh thu Marketing theo khu vực và tỉnh/thành phố để xác định địa bàn cần rà soát và điều chỉnh nguồn lực bán hàng.

### Câu hỏi nghiệp vụ

- Khu vực nào có nhiều Lead nhưng tạo được ít cơ hội?
- Khu vực nào có tỷ lệ chốt cao nhất? Kết quả đó dựa trên bao nhiêu cơ hội?
- Tỉnh nào đóng góp nhiều doanh thu nhất trong khu vực được chọn?

## 4. As-Is — Hiện trạng nghiệp vụ

### Quy trình theo SOP xử lý Lead

| Bước | Vai trò | Thao tác và đầu ra |
|---|---|---|
| 01 | Marketing | Tiếp nhận Lead, kiểm tra trùng và ghi nhận nguồn trên CRM. |
| 02 | Marketing Leader | Phân công Lead cho Telesales theo khu vực hoặc nhóm sản phẩm. |
| 03 | Telesales | Liên hệ, đánh giá nhu cầu và ghi kết quả chăm sóc. |
| 04 | Telesales | Tạo Opportunity khi khách cần báo giá hoặc khảo sát. Nếu khách muốn tư vấn sau, chuyển Lead sang Nuôi dưỡng. |
| 05 | Telesales và Sales | Bàn giao cơ hội kèm thông tin nhu cầu. Sales tiếp nhận và cập nhật bước tiếp theo. |

### Vấn đề và tác động cần xác nhận

| Rủi ro | Tác động đến quyết định |
|---|---|
| Một Lead có thể tạo nhiều Opportunity. | Dùng số Opportunity thay cho số Lead chuyển đổi có thể làm tăng sai tỷ lệ chuyển đổi Lead. |
| Khu vực của Lead có thể khác khu vực của Sales tiếp nhận. | Hai bộ phận có thể ghi nhận cùng cơ hội cho hai địa bàn khác nhau. |
| Lead và Opportunity có thể phát sinh ở hai tháng khác nhau. | So sánh số phát sinh trong tháng có thể dẫn đến kết luận sai về nhóm Lead tạo trong tháng. |
| Nếu chỉ xem số tổng theo miền, người quản lý khó nhận diện khác biệt giữa các tỉnh. | Việc điều chỉnh nhân sự có thể áp dụng quá rộng. |

SOP mô tả cách xử lý Lead. Các khó khăn khi lập báo cáo trước triển khai vẫn cần được xác minh với Marketing và Sales.

## 5. To-Be — Trạng thái mong muốn

Head Sales chọn kỳ báo cáo và phạm vi kinh doanh, so sánh các khu vực trên biểu đồ, sau đó mở rộng khu vực cần rà soát trong bảng chi tiết. Dữ liệu CRM được tổng hợp qua Data Warehouse và Semantic Model để phục vụ phân tích trên Power BI.

### Yêu cầu chức năng

| Mã | Hành vi mong đợi |
|---|---|
| FR-01 | Biểu đồ cột nhóm **Hiệu suất khu vực** hiển thị Tổng Leads, Tổng Opty và Opty Win theo khu vực. |
| FR-02 | Bảng ma trận **Chi tiết khu vực** hiển thị ba chỉ số trên cùng Win Rate và doanh thu từ Marketing. |
| FR-03 | Người dùng mở rộng cấp Khu vực để xem các tỉnh/thành phố trực thuộc. |
| FR-04 | Khi thay đổi bộ lọc, các chỉ số liên quan cập nhật theo phạm vi đã chọn. |

Trang có các bộ lọc Thời gian, BU (đơn vị kinh doanh), Khu vực, Tele, Phễu, Mức độ mua hàng và Loại chi phí. Cần xác nhận bộ lọc nào tác động tới từng KPI, đặc biệt là Loại chi phí.

### Quy tắc nghiệp vụ đề xuất

- **BR-01** — Đếm Lead theo mã Lead duy nhất. Đếm Opportunity theo mã cơ hội duy nhất. Một Lead tạo hai cơ hội hợp lệ tương ứng với một Lead và hai Opportunity.
- **BR-02** — Opty Win đếm các cơ hội thành công trong tập cơ hội đang xét. Trong ví dụ, Win Rate bằng Opty Win chia Tổng Opty. Tính lại tỷ lệ ở cấp tổng từ số cơ hội, không lấy trung bình các tỷ lệ vùng.
- **BR-03** — Doanh thu Marketing chỉ bao gồm doanh thu được quy cho Marketing theo quy tắc phân bổ đã thống nhất. Cần chốt điều kiện ghi nhận trước UAT.

### Kết quả minh họa

> **Toàn bộ số liệu dưới đây là giả định, chỉ dùng để kiểm thử.** Mỗi cơ hội trong bộ dữ liệu mẫu thuộc một khu vực. Công thức minh họa chưa được xác minh với DAX thực tế.

| Khu vực | Tổng Lead | Tổng Opty | Opty Win | Win Rate | Doanh thu MKT (tỷ đồng) |
|---|---:|---:|---:|---:|---:|
| Miền Bắc | 1.000 | 400 | 100 | 25% | 5 |
| Miền Trung | 800 | 300 | 60 | 20% | 3 |
| Miền Nam | 1.200 | 500 | 200 | 40% | 10 |
| **Tổng** | **3.000** | **1.200** | **360** | **30%** | **18** |

Trong ví dụ, Miền Trung có Win Rate 20%, thấp hơn mức chung 10 điểm phần trăm. Head Sales có thể mở rộng Miền Trung để xác định tỉnh cần rà soát trước khi quyết định điều chỉnh nhân sự. Chênh lệch này chưa đủ để kết luận nguyên nhân.

### Tiêu chí nghiệm thu đề xuất

| ID | Given — Điều kiện | When — Thao tác | Then — Kết quả mong đợi |
|---|---|---|---|
| AC-01 | Dữ liệu giả định ở trên | Chọn Miền Trung | Hai visual cùng hiển thị 800 Lead, 300 Opty và 60 Opty Win. Bảng chi tiết hiển thị 20% và 3 tỷ đồng. |
| AC-02 | Đang xem cả ba miền | Xem dòng tổng | Win Rate bằng 360 / 1.200 = 30%. |
| AC-03 | Một Lead có hai cơ hội khác mã, một cơ hội thành công | Xem riêng tập dữ liệu này | Hiển thị 1 Lead, 2 Opty, 1 Opty Win và Win Rate 50%. |
| AC-04 | Có dữ liệu cấp tỉnh | Mở rộng một khu vực trong bảng | Chỉ các tỉnh thuộc khu vực đó xuất hiện bên dưới, giữ nguyên kỳ báo cáo và BU. |

**Cần chốt trước UAT** — Marketing và Head Sales xác nhận địa bàn ghi nhận, trường ngày cho từng KPI, mẫu số Win Rate, cách hiển thị khi không có cơ hội và quy tắc phân bổ doanh thu. Nhóm dữ liệu đối chiếu khóa liên kết, logic DAX và tương tác bộ lọc.

[Quay lại bộ tài liệu](../../README.md)

