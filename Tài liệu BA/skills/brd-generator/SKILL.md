---
name: brd-generator
description: Phân tích yêu cầu và soạn hoặc rà soát Business Requirements Document (BRD) cho dự án phần mềm, Data Warehouse và BI.
---

# Tài liệu BRD

**[Xem BRD mẫu về công nợ phải thu](examples/BRD-AR.md)** · **[Sao chép khung BRD 14 mục](assets/BRD-template.md)**

## Quy trình phân tích và lập BRD

1. **Business Context & Problem Analysis.** Đối chiếu từng vấn đề với bằng chứng, bên chịu ảnh hưởng và tác động nghiệp vụ. Gán mã nguồn SRC, tách hiện trạng quan sát được khỏi giả thuyết về nguyên nhân gốc rễ.
2. **Business Objectives & Success Metrics.** Xác định mục tiêu OBJ theo nguyên tắc SMART. Gắn từng mục tiêu với tiêu chí SC, phương pháp đo, giá trị cơ sở, giá trị mục tiêu, tần suất, thời hạn và người chịu trách nhiệm.
3. **Scope Definition & Gap Analysis.** Xác định ranh giới trong phạm vi, ngoài phạm vi và chờ quyết định. So sánh As-Is với To-Be theo hoạt động, trách nhiệm, dữ liệu và điểm kiểm soát. Ghi nhận ràng buộc và phụ thuộc.
4. **Requirements Elicitation & Specification.** Chuẩn hóa từng BR thành một kết quả nghiệp vụ có thể xác minh. Tách RULE theo điều kiện, hệ quả và ngoại lệ. Dẫn nguồn cho mức ưu tiên hoặc đánh dấu đề xuất. Ghi rõ trạng thái xác nhận.
5. **Requirements Validation & Traceability.** Truy vết hai chiều từ nguồn và mục tiêu đến BR, RULE, SC và tình huống UAT. Rà soát yêu cầu trùng, mâu thuẫn, không có căn cứ, mục tiêu chưa có yêu cầu đáp ứng và tiêu chí chưa kiểm thử được. Ghi quyết định còn thiếu cùng tác động trước khi trình duyệt.

## Cấu trúc tổng thể

1. Quản trị tài liệu · Document Control
2. Tóm tắt điều hành · Executive Summary
3. Thuật ngữ nghiệp vụ · Business Glossary
4. Mục tiêu nghiệp vụ · Business Objectives
5. Tổng quan dự án · Project Overview
6. Phạm vi và ranh giới · Scope Definition
7. Tiêu chí thành công · Success Criteria
8. Hiện trạng · As-Is Assessment
9. Trạng thái mục tiêu · To-Be & Gap Analysis
10. Danh mục yêu cầu · Business Requirements Catalogue
11. Rủi ro, giả định, vấn đề và phụ thuộc · RAID Log
12. Quy tắc nghiệp vụ và nghiệm thu · Business Rules & UAT
13. Nguồn tham chiếu · Source Register
14. Kế hoạch triển khai và ngân sách · Delivery Plan & Budget

## Cách áp dụng

- Khi soạn mới, đọc [mẫu điền](assets/BRD-template.md). Khi chỉnh sửa, giữ mã và lịch sử hiện có. Ghi TBD nếu thiếu dữ liệu, không tự điền ngân sách, ngưỡng, thời hạn hay quyết định phê duyệt.
- Với Data Warehouse và BI, bổ sung danh mục KPI, cấp chi tiết, ngày chốt, nguồn đối soát, bộ lọc và quyền xem. Với dự án khác, thay phụ lục A bằng danh mục phù hợp.
- Trong [ví dụ AR](examples/BRD-AR.md), MR là yêu cầu và BR-AR là quy tắc. Chúng tương ứng với BR và RULE trong mẫu chung. Không chuyển chính sách, ngưỡng tuổi nợ hoặc công thức của ví dụ sang dự án mới.
- Bàn giao BRD kèm ma trận truy vết và danh sách quyết định còn mở. Nếu có xung đột, trích cả hai nguồn và nêu tác động đến nghiệm thu.
