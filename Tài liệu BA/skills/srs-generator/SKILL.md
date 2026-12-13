---
name: srs-generator
description: Chuyển BRD, biên bản, nguyên mẫu và yêu cầu nghiệp vụ thành SRS cho Dev, QA và UAT. Hỗ trợ đặc tả phần mềm, Data Warehouse và dashboard BI.
---

# Tài liệu SRS

[Khung SRS 11 chương](assets/SRS-template.md) · [Ví dụ Dashboard Marketing](examples/SRS-Marketing.md) · [57 tiêu chí UAT theo trang](examples/UAT-Marketing.md)

## Quy trình lập và thẩm định SRS

1. **Source Analysis & Scope Definition.** Xác định phiên bản nguồn, mục tiêu, ranh giới hệ thống và tác nhân. Dẫn BRD hoặc nguồn cho từng FR. Giữ nguyên mã nguồn. Cấp mã PREFIX-001 cho mục mới, gắn nhãn đề xuất.
2. **Functional Decomposition.** Phân rã theo năng lực nghiệp vụ. Tách hành vi chung khỏi đặc tả từng phân hệ. Ghi tác nhân, sự kiện kích hoạt, tiền điều kiện, bước xử lý, phản hồi, luồng thay thế, ngoại lệ và hậu điều kiện. Khi có ghi dữ liệu, xét gửi lặp, đồng thời, lỗi một phần và phục hồi.
3. **Data Mapping & Business Rules.** Xác định nguồn, đích, khóa, kiểu, đơn vị, tính bắt buộc, phép biến đổi và cách đối soát. Với BI, chốt cấp tổng hợp, mốc thời gian, điều kiện loại trừ, trùng lặp, null, mẫu số bằng 0 và phạm vi bộ lọc. Gắn khoảng trống dữ liệu với yêu cầu bị ảnh hưởng.
4. **Access Control & Interface Specification.** Lập ma trận vai trò, hành động và phạm vi dữ liệu. Mô tả trạng thái giao diện, kiểm tra đầu vào, thông báo lỗi và điều hướng. Khi tích hợp, xác định phản hồi thành công, thất bại và trạng thái sau mỗi kết quả.
5. **Non-functional Requirements.** Đặc tả từng NFR bằng điều kiện đo, chỉ số, ngưỡng và phép kiểm. Không tự đặt chỉ tiêu, quyền hay quyết định phê duyệt.
6. **Acceptance & Traceability.** Truy vết nguồn → chức năng → quy tắc và dữ liệu → tiêu chí nghiệm thu → ca kiểm thử. Kiểm tra mã trùng, mâu thuẫn, yêu cầu thiếu nguồn và luồng chưa có tiêu chí. Khi trùng mã, dùng cặp phân hệ và mã gốc để tham chiếu.

## Khung tổng thể

1. Giới thiệu · Introduction
2. Tổng quan hệ thống · System Overview
3. Yêu cầu chức năng · Functional Requirements
4. Yêu cầu dữ liệu · Data Requirements
5. Quy tắc nghiệp vụ · Business Rules
6. Phân quyền và bảo mật dữ liệu · Access Control & Data Protection
7. Thiết kế giao diện · User Interface Specification
8. Yêu cầu phi chức năng · Non-functional Requirements
9. Tiêu chí nghiệm thu · Acceptance Criteria & UAT
10. Vấn đề mở và rủi ro · Open Issues & Risks
11. Phụ lục · Appendices

## Quy ước bàn giao

Viết tiếng Việt trừ khi có yêu cầu khác. Dùng [mẫu điền](assets/SRS-template.md) để soạn mới. Khi cập nhật, giữ lịch sử và chỉ rõ ảnh hưởng. Với thông tin chưa có căn cứ, ghi TBD, người cần xác nhận và ảnh hưởng đến triển khai hoặc nghiệm thu. Bàn giao phần đủ căn cứ ở trạng thái Draft.

Trong ví dụ Marketing, BR là Business Rule, tương ứng RULE trong mẫu. Không áp dụng ngưỡng SLA, phạm vi phễu hoặc quy tắc tính KPI của ví dụ cho dự án khác khi chưa có xác nhận.
