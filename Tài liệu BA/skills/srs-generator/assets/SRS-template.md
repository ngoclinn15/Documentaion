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

Đặc tả hành vi dùng chung trước. Sao chép khối dưới cho từng chức năng. Đánh số bước để chỉ rõ điểm rẽ nhánh, trạng thái sau lỗi và cách tiếp tục.

| FR-ID | Tên chức năng | BRD-ID | Actor | Trigger | Tiền điều kiện | RULE-ID |
|---|---|---|---|---|---|---|
| [FR-ID] | [Tên chức năng] | [BRD-ID] | [Actor] | [Trigger] | [Tiền điều kiện] | [RULE-ID] |

| Bước | Hành động của tác nhân | Xử lý hệ thống | Phản hồi quan sát được | Dữ liệu thay đổi |
|---|---|---|---|---|
| [Bước] | [Hành động của tác nhân] | [Xử lý hệ thống] | [Phản hồi quan sát được] | [Dữ liệu thay đổi] |

| Bước gốc | Điều kiện rẽ nhánh | Luồng thay thế hoặc ngoại lệ | Thông báo | Phục hồi | Hậu điều kiện |
|---|---|---|---|---|---|
| [Bước gốc] | [Điều kiện rẽ nhánh] | [Luồng thay thế hoặc ngoại lệ] | [Thông báo] | [Phục hồi] | [Hậu điều kiện] |

| Trang hoặc màn hình | Thành phần | Chỉ số hoặc trường | Mặc định | Bộ lọc và tương tác | FR-ID |
|---|---|---|---|---|---|
| [Trang hoặc màn hình] | [Thành phần] | [Chỉ số hoặc trường] | [Mặc định] | [Bộ lọc và tương tác] | [FR-ID] |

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
