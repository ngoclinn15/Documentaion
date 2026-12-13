# SRS mẫu · Dashboard Marketing

**Phiên bản nguồn** 1.0 · **Trạng thái** Dự thảo, chưa phê duyệt · **Phạm vi** Giai đoạn 1

Bản biên tập ẩn danh, rút gọn mô tả từng biểu đồ và ánh xạ kỹ thuật. Giữ các tiêu chí nghiệm thu để thực hành truy vết. Các nhận xét rà soát và mã FR minh họa được bổ sung cho bản mẫu.

[Hướng dẫn](../SKILL.md) · [Mẫu SRS](../assets/SRS-template.md) · [57 tiêu chí chi tiết](UAT-Marketing.md)

## 1. Giới thiệu

Tài liệu giúp đội Marketing, Telemarketing, Sales, BA, Data, BI và QA thống nhất cách đo hiệu quả từ chi phí tiếp thị đến bàn giao cơ hội. Phạm vi gồm ba trang báo cáo trên Power BI. Căn cứ phân tích gồm bản mẫu giao diện, danh mục KPI, đặc tả báo cáo và phản hồi nghiệp vụ.

Lead là khách hàng tiềm năng, Opty là cơ hội bán hàng, Win là cơ hội thành công, BU là đơn vị kinh doanh. SLA ở D2 đo thời gian chuyển đổi Lead, còn SLA ở D3 liên quan đến tiếp nhận và liên hệ sau bàn giao.

## 2. Tổng quan hệ thống

CRM cung cấp Lead, cơ hội và trạng thái. ERP cung cấp chi phí và đơn hàng. Dữ liệu được tổng hợp qua kho dữ liệu và mô hình ngữ nghĩa để phục vụ Power BI. Người phụ trách nghiệp vụ xác nhận định nghĩa, nhóm dữ liệu đối soát nguồn, QA và người dùng kiểm tra kết quả theo kỳ và BU.

| Trang | Người sử dụng | Quyết định cần hỗ trợ |
|---|---|---|
| D1 | Quản lý Marketing | Kênh nào tạo cơ hội và doanh thu tương xứng với chi phí? |
| D2 | Trưởng nhóm Tele | Lead đang tồn ở đâu và có chuyển đổi đúng hạn không? |
| D3 | Quản lý Sales và Tele | Cơ hội nào đã chuyển, đã nhận hoặc còn chờ xử lý? |

## 3. Yêu cầu chức năng

### 3.1. Bộ lọc và tương tác

| Mã | Hành vi |
|---|---|
| FR-GEN-01 | Lọc toàn trang theo thời gian, nhân viên, BU. D1 có thêm kênh. |
| FR-GEN-02 | Mặc định từ đầu năm đến hiện tại. Các chiều khác chọn tất cả trong phạm vi được xem. |
| FR-GEN-03 | Chọn một phần tử trên biểu đồ để lọc chéo các thành phần liên quan. |
| FR-GEN-04 | Với Team, khu vực, SKU chưa có dữ liệu, thống nhất ẩn hoặc vô hiệu hóa trước khi phát hành. |
| FR-INT-01 | Tooltip hiển thị giá trị tuyệt đối và biến động so với kỳ trước nếu có. |
| FR-INT-02 | Mở chi tiết từ nhân viên. Khả năng truy đến từng cơ hội tại D3 còn chờ xác nhận. |
| FR-INT-03 | Cho phép mở rộng và thu gọn các cấp trong bảng phân cấp. |
| FR-INT-04 | Gắn nhãn SAMPLE DATA / LAYOUT ONLY cho biểu đồ minh họa trong bản thử. |

### 3.2. D1 · Chi phí và hiệu quả Marketing

**FR-D1-01.** Khi chọn kỳ, BU và kênh, hiển thị chi phí, Lead, cơ hội, Win, doanh thu và doanh thu đơn đầu. Biểu diễn phễu và xu hướng tháng. Phân tích theo vùng, nhóm sản phẩm, khách mới và cũ phụ thuộc dữ liệu phân loại.

**Ví dụ kiểm chứng giả lập.** Chi phí 12 triệu đồng, 120 Lead hợp lệ, doanh thu 30 triệu đồng. CPL bằng 100.000 đồng, ROI theo định nghĩa dự thảo bằng 150%, doanh thu trên chi phí bằng 2,5 lần. Ba chỉ số dùng cùng phạm vi lọc.

### 3.3. D2 · Hiệu suất Telemarketing

**FR-D2-01.** Chọn kỳ và nhân viên để xem Lead đã xử lý, Lead tồn, cơ hội mới, Win, doanh thu và SLA. Đối chiếu Lead tồn tính bằng phép trừ với tập Lead mở. Chỉ báo cáo cuộc gọi, tỷ lệ kết nối và khung giờ gọi khi có nhật ký phù hợp.

**Ca biên.** Theo AC-TM-11 của D2, Lead chuyển đổi trong đúng 5 ngày đạt SLA. Nếu thiếu thời lượng, không tính vào tử số. Cần xác nhận quy ước ngày làm việc và cách xử lý mẫu số khi thiếu thời lượng.

### 3.4. D3 · Bàn giao từ Tele sang Sales

**FR-D3-01.** Chọn Tele và kỳ để xem số cơ hội đã tạo, đã chuyển, được nhận, chờ xác nhận, bị từ chối và thành công. Hiển thị bảng bàn giao theo Sales. Đếm theo mã cơ hội duy nhất. Cần phân biệt từ chối bàn giao với mất cơ hội bán hàng.

**Ca biên giả lập.** Tele tạo 10 cơ hội, chuyển 8 và Sales nhận 6. Tỷ lệ nhận là 6/8 = 75%. Một cơ hội lặp qua hai dòng lịch sử vẫn chỉ được đếm một lần.

## 4. Yêu cầu dữ liệu

| Chỉ số | Công thức hoặc tập hợp | Nguồn và điểm cần chốt |
|---|---|---|
| Lead | Số mã Lead duy nhất trong kỳ | CRM, ngày tạo và luồng phát sinh |
| Opty | Số mã cơ hội duy nhất | CRM, kỳ tạo cơ hội hay kỳ tạo Lead |
| Win | Số mã cơ hội thành công duy nhất theo AC chi tiết | CRM, đối chiếu với phép đếm dòng ở danh mục KPI |
| CPL, Cost/Opty, Cost/Win | Chi phí thực tế chia cho số Lead, Opty hoặc Win tương ứng | ERP và CRM, thống nhất kỳ chi phí |
| First Order Revenue | Tổng giá trị đơn đầu hợp lệ theo khách hàng | ERP, cần tra lịch sử trước kỳ lọc |
| Hoàn thành mục tiêu | Doanh thu thực tế / mục tiêu | Cần dữ liệu kế hoạch cùng kỳ và BU |
| Conversion D2 | Opty Win / Lead | Kiểm tra quan hệ một Lead có nhiều cơ hội |
| SLA D2 | Lead chuyển đổi đúng hạn / tổng Lead chuyển đổi | Kiểm tra thiếu ngày chuyển đổi |
| Tỷ lệ nhận D3 | Cơ hội đã nhận / cơ hội đã chuyển | Lịch sử bàn giao |
| Win Rate D3 | Win thuộc phạm vi Tele / tổng cơ hội Tele tạo | CRM, loại trùng theo cơ hội |

### Khoảng trống dữ liệu và chất lượng

G-01 trạng thái Win/Lost, G-02 đơn hàng và doanh thu, G-04 nhật ký cuộc gọi là các phụ thuộc ưu tiên cao trong bản dự thảo. G-03 khu vực, G-05 sản phẩm, G-06 nhóm, G-07 chỉ tiêu, G-08 nhóm chi phí, G-09 mốc bàn giao và G-10 ngưỡng đánh giá cần kiểm tra trước khi mở chức năng tương ứng. Rà soát bản ghi thiếu người phụ trách và cách gán nguồn trước khi so sánh hiệu suất.

## 5. Quy tắc nghiệp vụ

Trong tài liệu nguồn, BR là Business Rule. Giữ nguyên mã, kể cả khoảng trống trong dãy số.

| Mã | Quy tắc dự thảo | Cần xác nhận |
|---|---|---|
| BR-01 | Đếm Lead duy nhất | Mốc ngày quy kỳ |
| BR-02 | Đếm cơ hội duy nhất | Kỳ tạo Opty hay nhóm Lead cùng kỳ |
| BR-03 | Phân loại Win/Lost | Danh mục trạng thái chuẩn |
| BR-05 | Phân biệt khách mới và khách từng mua | Căn cứ CRM hay đơn hàng ERP |
| BR-06 | Ghi nhận đơn đầu có nguồn Marketing hoặc Tele | Xác định đơn đầu trước hay sau khi loại kênh Sales |
| BR-07 | Sử dụng chi phí thực tế | Khoản âm và phân nhóm chi phí |
| BR-08 | Tính chi phí trên từng kết quả | Kỳ ghi nhận chi phí và mẫu số 0 |
| BR-10 | Gán nguồn Lead theo kênh | Bảng ánh xạ kênh |
| BR-11 | Đo thời hạn Sales tiếp nhận và liên hệ | Ngưỡng giờ, mốc bắt đầu và kết thúc |
| BR-12 | Phân loại mức cảnh báo và điểm | Ngưỡng và trọng số |
| BR-13 | Giới hạn dữ liệu theo đơn vị | Ma trận quyền được duyệt |

## 6. Phân quyền và bảo mật dữ liệu

Người dùng chỉ xem dữ liệu thuộc đơn vị được cấp quyền. Kiểm tra cả tổng số, bảng chi tiết và tệp xuất bằng hai vai trò khác đơn vị. Phạm vi xuất Excel/PDF cần tuân theo quyền chia sẻ nội bộ.

## 7. Thiết kế giao diện

Bộ lọc ở đầu trang, tiếp đến thẻ KPI, biểu đồ xu hướng và bảng chi tiết. Dùng tiếng Việt, VND và ngày dd/mm/yyyy. Quy ước hiển thị 0 hay trống khi thiếu dữ liệu cần chốt cho từng KPI. Thiết kế chi tiết còn chờ bổ sung.

## 8. Yêu cầu phi chức năng

Mục tiêu dự thảo là tải lần đầu dưới 5 giây và phản hồi bộ lọc dưới 2 giây. Đo lại với dung lượng, số người dùng và môi trường đại diện trước khi duyệt. Đề xuất cập nhật hằng ngày trước giờ làm việc và hiển thị lần cập nhật gần nhất. Các yêu cầu khác gồm phục vụ giờ hành chính, tối đa 8 bộ lọc mỗi trang và ghi nhật ký nếu được yêu cầu.

## 9. Tiêu chí nghiệm thu

| Mã | Phép kiểm |
|---|---|
| AC-01 | Đối chiếu từng KPI với xác nhận của người phụ trách. |
| AC-02 | So số Lead, Opty, Win với nguồn theo kỳ và BU. |
| AC-03 | Đối soát chi phí theo tháng, bao gồm cách xử lý khoản âm. |
| AC-04 | Đối soát doanh thu và đơn đầu với ERP. |
| AC-05 | Thử từng bộ lọc và tổ hợp lọc trên toàn trang. |
| AC-06 | Kiểm tra phạm vi dữ liệu bằng ít nhất hai tài khoản khác đơn vị. |
| AC-07 | Xác nhận bản phát hành không còn dữ liệu mẫu. |
| AC-08 | Đo tải trang và phản hồi bộ lọc với khối lượng thực tế. |

[Xem các bước kiểm tra và kết quả mong đợi theo từng dashboard](UAT-Marketing.md)

## 10. Vấn đề mở và rủi ro

- **Q-01.** Nếu khách mua qua Sales trước rồi mới mua qua Marketing, đơn nào được ghi nhận là đơn đầu? Quyết định ảnh hưởng trực tiếp AC-D1-06 đến AC-D1-08.
- **Q-02.** Nếu một Lead tháng trước tạo cơ hội tháng này, hai chỉ số thuộc kỳ nào? Chốt trước khi diễn giải tỷ lệ chuyển đổi.
- **Q-03.** Nếu một cơ hội được bàn giao lại, lấy trạng thái cuối tại ngày chốt hay mọi sự kiện trong kỳ? Cần chốt trước khi tính tỷ lệ nhận.
- **Q-04.** Mẫu số bằng 0 hiển thị 0% hay để trống? Tránh đánh đồng thiếu dữ liệu với hiệu suất bằng 0.

Nếu đủ dữ liệu, nghiệm thu cả ba trang. Nếu còn phụ thuộc quan trọng, trình chủ dự án phương án giới hạn theo từng KPI đủ nguồn. Ghi rõ phần hoãn và điều kiện đưa trở lại phạm vi.

## 11. Phụ lục và truy vết

Bảng sau là ví dụ biên tập bổ sung. Danh mục Use Case chi tiết trong nguồn chưa hoàn tất.

| Chức năng | Chỉ số | Quy tắc | Nguồn | Tiêu chí |
|---|---|---|---|---|
| FR-D1-01 | CPL | BR-01, BR-07, BR-08 | Chi phí và Lead | D1 / AC-D1-02 |
| FR-D2-01 | Conversion | BR-01, BR-03 | Lead và cơ hội | D2 / AC-TM-07, AC-TM-08 |
| FR-D3-01 | Tỷ lệ nhận | Cần mã quy tắc riêng | Lịch sử bàn giao | D3 / AC-TM-11, AC-TM-12 |

Dùng cặp trang và mã AC để phân biệt các mã trùng. Các ca kiểm thử là kỳ vọng của dự thảo, chưa phải kết quả UAT.
