# Software Requirements Specification · [Tên phân hệ]

**Mã tài liệu** [SRS-…] · **Dự án** [Tên] · **Phiên bản** [v0.1] · **Trạng thái** Draft

**Người soạn** [Vai trò] · **Người rà soát** [Vai trò] · **Người phê duyệt** [Vai trò] · **Ngày** [dd/mm/yyyy]

[Hướng dẫn](../SKILL.md) · [Ví dụ SRS](../examples/SRS-Marketing.md) · [Ví dụ UAT](../examples/UAT-Marketing.md)

> Thay nội dung trong ngoặc vuông. Dùng TBD kèm người xác nhận cho điểm còn mở, N/A kèm lý do cho phần không áp dụng. Các bảng KPI và bộ lọc dành cho dự án có báo cáo.

## 1. Giới thiệu · Introduction

Nêu mục đích, ranh giới, đối tượng sử dụng và tài liệu liên quan. Phân biệt phạm vi đã duyệt, loại trừ và chờ xác nhận.

| Thuật ngữ | Định nghĩa theo dự án | Ví dụ | Nguồn |
|---|---|---|---|
| [Thuật ngữ] | [Định nghĩa theo dự án] | [Ví dụ] | [Nguồn] |

## 2. Tổng quan hệ thống · System Overview

Mô tả bối cảnh nghiệp vụ, hệ thống nguồn và đích, luồng dữ liệu, trách nhiệm các bên, giả định, phụ thuộc và ràng buộc.

| Phân hệ | Tác nhân | Mục tiêu | Đầu vào | Đầu ra | Phụ thuộc |
|---|---|---|---|---|---|
| [Phân hệ] | [Tác nhân] | [Mục tiêu] | [Đầu vào] | [Đầu ra] | [Phụ thuộc] |

## 3. Yêu cầu chức năng · Functional Requirements

Mỗi yêu cầu chức năng (FR) mô tả một hành vi có thể kiểm chứng của hệ thống. Nêu rõ điều kiện kích hoạt, cách xử lý và kết quả mà người dùng hoặc hệ thống liên quan có thể xác minh.

### 3.1. Danh mục chức năng · Functional Catalogue

Ghi một dòng cho mỗi chức năng. Với hành vi dùng chung, cấp một mã FR và liệt kê các phân hệ áp dụng. Tại từng phân hệ, tham chiếu mã đó và ghi rõ điểm khác biệt nếu có.

| FR-ID | Tên chức năng | Phạm vi áp dụng | Mục tiêu nghiệp vụ | Nguồn yêu cầu |
|---|---|---|---|---|
| [FR-001] | [Động từ + đối tượng] | [Một hoặc nhiều phân hệ] | [Kết quả cần đạt] | [BRD-ID / BR-ID / US-ID / SRC-ID] |

### 3.2. Đặc tả từng chức năng · Functional Specification

Lặp lại khối dưới đây cho mỗi FR. Với hành vi đơn giản, có thể gộp luồng chính thành một bước.

#### [FR-001] · [Tên chức năng]

**Phát biểu yêu cầu** — Khi [sự kiện] xảy ra và [điều kiện] được đáp ứng, hệ thống phải [hành vi] để [kết quả có thể kiểm chứng].

| Thuộc tính | Nội dung đặc tả |
|---|---|
| Tác nhân hoặc nguồn kích hoạt | [Vai trò người dùng, hệ thống liên quan hoặc bộ lập lịch] |
| Sự kiện kích hoạt | [Thao tác, yêu cầu tích hợp, sự kiện dữ liệu hoặc thời điểm] |
| Tiền điều kiện | [Trạng thái, quyền và dữ liệu cần có trước khi bắt đầu] |
| Đầu vào | [Dữ liệu, tham số, nguồn và điều kiện hợp lệ. Tham chiếu mục 4] |
| Quy tắc áp dụng | [RULE-ID ở mục 5, phạm vi quyền ở mục 6 và FR dùng chung] |
| Đầu ra | [Kết quả trả về, bản ghi, tệp, sự kiện hoặc thông báo và bên nhận] |
| Hậu điều kiện | [Trạng thái cuối, dữ liệu thay đổi hoặc cần giữ nguyên] |
| Tiêu chí nghiệm thu | [AC-ID ở mục 9 và bằng chứng dùng để kiểm tra] |

**Luồng xử lý chính · Main Flow**

| Bước | Hành động hoặc sự kiện | Hệ thống xử lý | Kết quả có thể kiểm chứng |
|---|---|---|---|
| 1 | [Tiếp nhận đầu vào] | [Kiểm tra điều kiện] | [Kết quả kiểm tra] |
| 2 | [Điều kiện được đáp ứng] | [Thực hiện nghiệp vụ theo RULE-ID] | [Đầu ra và trạng thái cuối] |

**Luồng thay thế và ngoại lệ · Alternative & Exception Flows**

| Mã và bước gốc | Điều kiện phát sinh | Cách xử lý | Trạng thái sau xử lý | Bước tiếp theo |
|---|---|---|---|---|
| A1 · Bước [n] | [Trường hợp hợp lệ khác] | [Xử lý thay thế] | [Kết quả tương ứng] | [Quay lại bước nào hoặc kết thúc] |
| E1 · Bước [n] | [Dữ liệu không hợp lệ hoặc lỗi xử lý] | [Phản hồi cho bên gọi hoặc ghi nhận lỗi] | [Dữ liệu đã lưu, giữ nguyên hoặc hoàn tác] | [Điều kiện thử lại hoặc kết thúc] |

### 3.3. Nội dung bổ sung theo loại chức năng · Functional Variants

Chỉ chọn các dòng phù hợp. Gắn nội dung bổ sung với FR-ID tương ứng và tham chiếu phần đặc tả chi tiết để tránh lặp quy tắc.

| Loại chức năng | Nội dung cần làm rõ |
|---|---|
| Quản lý dữ liệu | Trường bắt buộc, kiểm tra trùng, quyền tạo, sửa, xóa và lịch sử thay đổi |
| Phê duyệt | Cấp duyệt, điều kiện chuyển trạng thái, từ chối, trả lại và gửi lại |
| Tra cứu, báo cáo, dashboard | Điều kiện tìm kiếm, bộ lọc mặc định, phạm vi áp dụng, tương tác và kết quả khi không có dữ liệu |
| Nhập hoặc xuất tệp | Định dạng, ánh xạ trường, xử lý dòng lỗi, kết quả từng phần và đối soát |
| API và đồng bộ dữ liệu | Hệ thống gửi và nhận, mã tham chiếu, phản hồi, xử lý yêu cầu lặp và đối soát khi hết thời gian chờ |
| Xử lý theo lịch | Lịch chạy, múi giờ, phạm vi dữ liệu, điều kiện chạy lại và cách xác nhận hoàn tất |
| Thông báo | Sự kiện, người nhận, kênh gửi, nội dung, điều kiện tránh gửi trùng và xử lý gửi lỗi |

## 4. Yêu cầu dữ liệu · Data Requirements

Ghi nguồn chuẩn, cấp chi tiết, khóa liên kết, kiểu dữ liệu, đồng bộ và đối soát. Với báo cáo, phân biệt ngày phát sinh, ngày chốt và kỳ quy thuộc.

| Trường đích | Kiểu và đơn vị | Bắt buộc | Nguồn | Phép biến đổi | Kiểm tra hợp lệ | Xử lý lỗi |
|---|---|---|---|---|---|---|
| [Trường đích] | [Kiểu và đơn vị] | [Bắt buộc] | [Nguồn] | [Phép biến đổi] | [Kiểm tra hợp lệ] | [Xử lý lỗi] |

| KPI-ID | Chủ sở hữu | Tập dữ liệu và cấp tính | Tử số | Mẫu số | Loại trùng | Kỳ và bộ lọc | Null hoặc mẫu số 0 |
|---|---|---|---|---|---|---|---|
| [KPI-ID] | [Chủ sở hữu] | [Tập dữ liệu và cấp tính] | [Tử số] | [Mẫu số] | [Loại trùng] | [Kỳ và bộ lọc] | [Null hoặc mẫu số 0] |

| GAP-ID | Dữ liệu thiếu hoặc sai | FR bị ảnh hưởng | Ưu tiên | Phương án xử lý | Người xác nhận |
|---|---|---|---|---|---|
| [GAP-ID] | [Dữ liệu thiếu hoặc sai] | [FR bị ảnh hưởng] | [Ưu tiên] | [Phương án xử lý] | [Người xác nhận] |

## 5. Quy tắc nghiệp vụ · Business Rules

Tách quy tắc khỏi bố cục giao diện. Ghi thứ tự ưu tiên khi các điều kiện giao nhau. Kiểm tra điểm bằng ngưỡng.

| RULE-ID | Điều kiện | Hệ quả | Ngoại lệ | Nguồn | Chủ sở hữu | Trạng thái |
|---|---|---|---|---|---|---|
| [RULE-ID] | [Điều kiện] | [Hệ quả] | [Ngoại lệ] | [Nguồn] | [Chủ sở hữu] | [Trạng thái] |

## 6. Phân quyền và bảo mật dữ liệu · Access Control & Data Protection

Xác định quyền theo hành động và phạm vi bản ghi. Đối chiếu tổng hợp, chi tiết, xuất dữ liệu và lịch sử thao tác.

| Vai trò | Đối tượng | Hành động | Phạm vi dữ liệu | Trường hạn chế | Hành vi khi bị từ chối |
|---|---|---|---|---|---|
| [Vai trò] | [Đối tượng] | [Hành động] | [Phạm vi dữ liệu] | [Trường hạn chế] | [Hành vi khi bị từ chối] |

## 7. Thiết kế giao diện · User Interface Specification

Đính kèm phiên bản thiết kế. Nêu định dạng, điều hướng, phản hồi khi tải, không có dữ liệu và lỗi. Phân biệt số 0 với giá trị chưa xác định.

| UI-ID | FR-ID | Thành phần | Định dạng | Trạng thái | Hành vi | Tham chiếu thiết kế |
|---|---|---|---|---|---|---|
| [UI-ID] | [FR-ID] | [Thành phần] | [Định dạng] | [Trạng thái] | [Hành vi] | [Tham chiếu thiết kế] |

## 8. Yêu cầu phi chức năng · Non-functional Requirements

Chọn các nhóm phù hợp như hiệu năng, tính sẵn sàng, độ mới dữ liệu, khả dụng, bản địa hóa và kiểm toán. Phân biệt mục tiêu đề xuất với ngưỡng đã duyệt.

| NFR-ID | Điều kiện đo và tải | Chỉ số | Ngưỡng | Phương pháp kiểm chứng | Trạng thái |
|---|---|---|---|---|---|
| [NFR-ID] | [Điều kiện đo và tải] | [Chỉ số] | [Ngưỡng] | [Phương pháp kiểm chứng] | [Trạng thái] |

## 9. Tiêu chí nghiệm thu · Acceptance Criteria & UAT

Viết mỗi AC dưới dạng Given–When–Then. Bao phủ luồng chính, ngoại lệ, giá trị biên và quyền truy cập. Ghi kết quả thực thi tách khỏi kỳ vọng.

| AC-ID | FR hoặc NFR | Given | When | Then | Nguồn đối chiếu và sai số cho phép |
|---|---|---|---|---|---|
| [AC-ID] | [FR hoặc NFR] | [Given] | [When] | [Then] | [Nguồn đối chiếu và sai số cho phép] |

| TC-ID | AC-ID | Dữ liệu thử | Thực tế | Bằng chứng | Kết quả | Người nghiệm thu |
|---|---|---|---|---|---|---|
| [TC-ID] | [AC-ID] | [Dữ liệu thử] | [Thực tế] | [Bằng chứng] | [Kết quả] | [Người nghiệm thu] |

## 10. Vấn đề mở và rủi ro · Open Issues & Risks

Mô tả tác động nếu chưa có quyết định. Đề xuất phạm vi đầy đủ và phạm vi tối thiểu khi còn phụ thuộc. Ghi rõ ai có quyền chốt.

| ID | Câu hỏi hoặc rủi ro | Yêu cầu bị ảnh hưởng | Phương án | Owner | Hạn | Kết luận và căn cứ |
|---|---|---|---|---|---|---|
| [ID] | [Câu hỏi hoặc rủi ro] | [Yêu cầu bị ảnh hưởng] | [Phương án] | [Owner] | [Hạn] | [Kết luận và căn cứ] |

## 11. Phụ lục · Appendices

Lập danh sách Use Case, ma trận truy vết, nguồn tham chiếu và lịch sử thay đổi. Kiểm tra liên kết theo cả hai chiều.

| UC-ID | Tác nhân | Mục tiêu | FR-ID | Luồng chính và ngoại lệ |
|---|---|---|---|---|
| [UC-ID] | [Tác nhân] | [Mục tiêu] | [FR-ID] | [Luồng chính và ngoại lệ] |

| Nguồn hoặc BRD-ID | UC-ID | FR/NFR | RULE-ID | KPI hoặc trường | GAP-ID | AC-ID | TC-ID |
|---|---|---|---|---|---|---|---|
| [Nguồn hoặc BRD-ID] | [UC-ID] | [FR/NFR] | [RULE-ID] | [KPI hoặc trường] | [GAP-ID] | [AC-ID] | [TC-ID] |

| SRC-ID | Tài liệu | Phiên bản | Vị trí | Người xác nhận |
|---|---|---|---|---|
| [SRC-ID] | [Tài liệu] | [Phiên bản] | [Vị trí] | [Người xác nhận] |

| Phiên bản | Ngày | Tác giả | Thay đổi | Người duyệt | Trạng thái |
|---|---|---|---|---|---|
| [Phiên bản] | [Ngày] | [Tác giả] | [Thay đổi] | [Người duyệt] | [Trạng thái] |
