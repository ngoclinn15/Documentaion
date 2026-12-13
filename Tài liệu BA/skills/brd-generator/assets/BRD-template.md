# Business Requirements Document · [Tên dự án]

**Đơn vị nghiệp vụ** [Tên] · **Phiên bản** [v0.1] · **Trạng thái** Draft

[Hướng dẫn phân tích](../SKILL.md) · [Ví dụ Dashboard AR](../examples/BRD-AR.md)

> Sao chép mẫu, thay phần trong ngoặc vuông và loại bỏ hướng dẫn sau khi điền. Dùng TBD cho thông tin đang chờ xác nhận, N/A kèm lý do cho mục không áp dụng. Các bảng mã có thể điều chỉnh theo quy ước dự án.

## 1. Quản trị tài liệu · Document Control

Ghi nhận trách nhiệm soạn thảo, thẩm định và phê duyệt. Phân biệt phiên bản dự thảo với phiên bản đã được phê duyệt.

| Phiên bản | Ngày | Tác giả | Nội dung thay đổi | Trạng thái |
|---|---|---|---|---|
| [Phiên bản] | [Ngày] | [Tác giả] | [Nội dung thay đổi] | [Trạng thái] |

| Vai trò | Người phụ trách | Phạm vi phê duyệt | Quyết định | Ngày và bằng chứng |
|---|---|---|---|---|
| [Vai trò] | [Người phụ trách] | [Phạm vi phê duyệt] | [Quyết định] | [Ngày và bằng chứng] |

## 2. Tóm tắt điều hành · Executive Summary

[Đơn vị] gặp [vấn đề có bằng chứng], dẫn đến [tác động]. Dự án hướng đến [kết quả đo được]. Đề nghị [người có thẩm quyền] quyết định [nội dung].

## 3. Thuật ngữ nghiệp vụ · Business Glossary

Định nghĩa theo ngữ cảnh dự án. Phân biệt các thuật ngữ gần nghĩa bằng ví dụ và trường hợp loại trừ.

| Thuật ngữ | Định nghĩa | Phạm vi áp dụng | Ví dụ hoặc ngoại lệ | Nguồn |
|---|---|---|---|---|
| [Thuật ngữ] | [Định nghĩa] | [Phạm vi áp dụng] | [Ví dụ hoặc ngoại lệ] | [Nguồn] |

## 4. Mục tiêu nghiệp vụ · Business Objectives

Mỗi OBJ thể hiện một thay đổi có giá trị cho một nhóm người dùng. Nêu tác động nếu giữ nguyên hiện trạng.

| OBJ-ID | Vấn đề và bằng chứng | Kết quả kỳ vọng | Đối tượng hưởng lợi | Business Owner |
|---|---|---|---|---|
| [OBJ-ID] | [Vấn đề và bằng chứng] | [Kết quả kỳ vọng] | [Đối tượng hưởng lợi] | [Business Owner] |

## 5. Tổng quan dự án · Project Overview

Phân biệt kết quả nghiệp vụ ở mục 4 với sản phẩm bàn giao. Nêu hệ thống liên quan, đơn vị tiếp nhận và trách nhiệm sau bàn giao.

| Sản phẩm bàn giao | OBJ-ID | Đơn vị thực hiện | Đơn vị tiếp nhận | Điều kiện bàn giao |
|---|---|---|---|---|
| [Sản phẩm bàn giao] | [OBJ-ID] | [Đơn vị thực hiện] | [Đơn vị tiếp nhận] | [Điều kiện bàn giao] |

## 6. Phạm vi và ranh giới · Scope Definition

Phân loại In Scope, Out of Scope hoặc Pending Confirmation. Xác định điểm bắt đầu và kết thúc, dữ liệu, thời kỳ, đơn vị và giao diện liên quan.

| Hạng mục | Phân loại | Ranh giới | Căn cứ | Người xác nhận |
|---|---|---|---|---|
| [Hạng mục] | [Phân loại] | [Ranh giới] | [Căn cứ] | [Người xác nhận] |

## 7. Tiêu chí thành công · Success Criteria

Xác định cách đo mức đạt mục tiêu. Với đối soát số liệu, ghi rõ nguồn chuẩn, kỳ chốt, bộ lọc, đơn vị và sai số được phép.

| SC-ID | OBJ-ID | Chỉ số và cách đo | Baseline | Target | Thời hạn và tần suất | Người đo |
|---|---|---|---|---|---|---|
| [SC-ID] | [OBJ-ID] | [Chỉ số và cách đo] | [Baseline] | [Target] | [Thời hạn và tần suất] | [Người đo] |

## 8. Hiện trạng · As-Is Assessment

Mô tả luồng thực tế từ đầu vào đến kết quả. Phân biệt vấn đề đã quan sát với giả thuyết nguyên nhân.

| Bước | Vai trò | Hoạt động và dữ liệu | Điểm bất cập | Tác động | SRC-ID |
|---|---|---|---|---|---|
| [Bước] | [Vai trò] | [Hoạt động và dữ liệu] | [Điểm bất cập] | [Tác động] | [SRC-ID] |

## 9. Trạng thái mục tiêu · To-Be & Gap Analysis

Đối chiếu từng bất cập với thay đổi mong muốn. Nêu trách nhiệm mới, điểm kiểm soát và cách xử lý ngoại lệ.

| Bước As-Is | Kết quả To-Be | Khoảng cách | Thay đổi cần thiết | Chủ thể chịu trách nhiệm |
|---|---|---|---|---|
| [Bước As-Is] | [Kết quả To-Be] | [Khoảng cách] | [Thay đổi cần thiết] | [Chủ thể chịu trách nhiệm] |

## 10. Danh mục yêu cầu · Business Requirements Catalogue

Viết mỗi yêu cầu theo cấu trúc “[Vai trò] cần [năng lực] để [kết quả]”. Ghi rõ căn cứ ưu tiên. Với MoSCoW chưa được xác nhận, đánh dấu đề xuất.

| BR-ID | OBJ-ID | Yêu cầu | Ưu tiên | SRC-ID | Chủ sở hữu | Trạng thái | SC-ID |
|---|---|---|---|---|---|---|---|
| [BR-ID] | [OBJ-ID] | [Yêu cầu] | [Ưu tiên] | [SRC-ID] | [Chủ sở hữu] | [Trạng thái] | [SC-ID] |

## 11. Rủi ro, giả định, vấn đề và phụ thuộc · RAID Log

Phân biệt rủi ro có thể xảy ra với vấn đề đã phát sinh. Với giả định, ghi cách kiểm chứng. Với phụ thuộc, ghi điều kiện cần hoàn tất.

| ID | Loại | Mô tả | Ảnh hưởng | Biện pháp | Người phụ trách | Hạn xử lý | Trạng thái |
|---|---|---|---|---|---|---|---|
| [ID] | [Loại] | [Mô tả] | [Ảnh hưởng] | [Biện pháp] | [Người phụ trách] | [Hạn xử lý] | [Trạng thái] |

## 12. Quy tắc nghiệp vụ và nghiệm thu · Business Rules & UAT

Tách điều kiện, kết quả và ngoại lệ. Kiểm tra giá trị biên, dữ liệu thiếu, trùng và các trường hợp xung đột. Tách kết quả kỳ vọng khỏi kết quả kiểm thử thực tế.

| RULE-ID | BR-ID | Điều kiện | Kết quả | Ngoại lệ | Nguồn | Trạng thái |
|---|---|---|---|---|---|---|
| [RULE-ID] | [BR-ID] | [Điều kiện] | [Kết quả] | [Ngoại lệ] | [Nguồn] | [Trạng thái] |

| TC-ID | RULE-ID | SC-ID | Dữ liệu và tiền điều kiện | Thao tác | Kết quả kỳ vọng | Thực tế và bằng chứng |
|---|---|---|---|---|---|---|
| [TC-ID] | [RULE-ID] | [SC-ID] | [Dữ liệu và tiền điều kiện] | [Thao tác] | [Kết quả kỳ vọng] | [Thực tế và bằng chứng] |

## 13. Nguồn tham chiếu · Source Register

Ghi đúng phiên bản và vị trí có thể kiểm chứng. Khi nguồn mâu thuẫn, dẫn cả hai và mở câu hỏi để xác nhận.

| SRC-ID | Tài liệu hoặc cuộc họp | Phiên bản và ngày | Mục hoặc trang | Người xác nhận |
|---|---|---|---|---|
| [SRC-ID] | [Tài liệu hoặc cuộc họp] | [Phiên bản và ngày] | [Mục hoặc trang] | [Người xác nhận] |

## 14. Kế hoạch triển khai và ngân sách · Delivery Plan & Budget

Phân biệt ước tính và cam kết đã duyệt. Ghi rõ nguồn lực, cơ sở ước tính, tiền tệ và thẩm quyền phê duyệt.

| Giai đoạn | Đầu ra | Điều kiện hoàn tất | Phụ trách | Mốc dự kiến | Ngân sách | Trạng thái |
|---|---|---|---|---|---|---|
| [Giai đoạn] | [Đầu ra] | [Điều kiện hoàn tất] | [Phụ trách] | [Mốc dự kiến] | [Ngân sách] | [Trạng thái] |

## Phụ lục A · Data & BI Specifications (nếu áp dụng)

Tách chỉ số đo thành công dự án tại mục 7 khỏi chỉ số hiển thị trên báo cáo. Xác định cấp chi tiết trước khi tổng hợp và cách đối soát về dữ liệu nguồn.

| KPI-ID | Định nghĩa và đơn vị | Công thức | Cấp chi tiết | Ngày chốt | Phạm vi lọc | Null, 0 và số âm | Nguồn chuẩn |
|---|---|---|---|---|---|---|---|
| [KPI-ID] | [Định nghĩa và đơn vị] | [Công thức] | [Cấp chi tiết] | [Ngày chốt] | [Phạm vi lọc] | [Null, 0 và số âm] | [Nguồn chuẩn] |

| BR-ID | Trang và biểu đồ | Câu hỏi nghiệp vụ | KPI-ID | Chiều phân tích | Bộ lọc và tương tác | Phạm vi truy cập |
|---|---|---|---|---|---|---|
| [BR-ID] | [Trang và biểu đồ] | [Câu hỏi nghiệp vụ] | [KPI-ID] | [Chiều phân tích] | [Bộ lọc và tương tác] | [Phạm vi truy cập] |

## Phụ lục B · Requirements Traceability Matrix

| SRC-ID | OBJ-ID | BR-ID | RULE-ID | SC-ID | TC-ID | Trạng thái bao phủ |
|---|---|---|---|---|---|---|
| [SRC-ID] | [OBJ-ID] | [BR-ID] | [RULE-ID] | [SC-ID] | [TC-ID] | [Trạng thái bao phủ] |

## Phụ lục C · Decision Log

| Q-ID | Nội dung cần chốt | Yêu cầu bị ảnh hưởng | Người quyết định | Hạn | Kết luận và bằng chứng |
|---|---|---|---|---|---|
| [Q-ID] | [Nội dung cần chốt] | [Yêu cầu bị ảnh hưởng] | [Người quyết định] | [Hạn] | [Kết luận và bằng chứng] |
