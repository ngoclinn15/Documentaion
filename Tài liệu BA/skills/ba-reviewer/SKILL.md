---
name: ba-reviewer
description: Dùng để rà soát BRD, SRS, backlog, truy vết RTM và phân tích tác động thay đổi.
---

# Review tài liệu BA

Viết bằng tiếng Việt trừ khi được yêu cầu khác. Giữ mã đã có, cấp mã mới theo dạng PREFIX-001. Dẫn nguồn đến mục hoặc dòng tương ứng. Phân biệt nội dung đã xác nhận, đề xuất và TBD. Không tự đặt quy tắc, số liệu hoặc quyền duyệt. Khi thiếu thông tin, xuất bản nháp phần đủ căn cứ và đánh dấu phần bị chặn.

## Quy trình

1. Đọc nguồn trước khi kết luận. Nếu thiếu nguồn, chỉ đánh giá tính nhất quán nội bộ và nêu giới hạn.
2. Lập RTM theo từng quan hệ BR | RULE | FR | US | AC | TC | Trạng thái. Giữ ô TBD khi thiếu, ghi N/A kèm lý do khi không áp dụng.
3. Tìm ID trùng, liên kết đứt, yêu cầu không có nguồn, quy tắc mâu thuẫn, thuật ngữ không đồng nhất và tiêu chí không đo được. Thử phản ví dụ tại ngưỡng bằng và khi thiếu dữ liệu.
4. Phân mức Critical nếu chặn quyết định hoặc có nguy cơ sai dữ liệu nghiêm trọng, High nếu sai luồng chính, Medium nếu thiếu trường hợp phụ, Low nếu chỉ ảnh hưởng trình bày.
5. Với thay đổi, lần theo RTM để liệt kê tài liệu, chức năng và kiểm thử cần cập nhật. Không tự sửa quyết định nghiệp vụ.

## Báo cáo

Kết luận mức sẵn sàng và giới hạn review. Lập bảng RV-ID | Mức | Vị trí | Bằng chứng | Tác động | Đề xuất | Cách kiểm tra lại. Kèm RTM và các quyết định còn thiếu. Không ghi đã phê duyệt nếu chưa có bằng chứng.
