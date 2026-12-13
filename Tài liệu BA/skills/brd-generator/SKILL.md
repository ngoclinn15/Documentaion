---
name: brd-generator
description: Dùng khi cần tài liệu yêu cầu kinh doanh, xác định mục tiêu, phạm vi và giá trị dự án.
---

# Viết BRD

Viết bằng tiếng Việt trừ khi được yêu cầu khác. Giữ mã đã có, cấp mã mới theo dạng PREFIX-001. Dẫn nguồn đến mục hoặc dòng tương ứng. Phân biệt nội dung đã xác nhận, đề xuất và TBD. Không tự đặt quy tắc, số liệu hoặc quyền duyệt. Khi thiếu thông tin, xuất bản nháp phần đủ căn cứ và đánh dấu phần bị chặn.

## Quy trình

1. Đối chiếu từng vấn đề với bằng chứng và người chịu ảnh hưởng. Tách nguyên nhân giả định khỏi hiện trạng đã biết.
2. Gắn mục tiêu OBJ với chỉ số, cách đo, mốc hiện tại, đích, thời hạn và người đo. Để TBD nếu thiếu số liệu.
3. Xác định phạm vi trong, ngoài và chưa quyết định. So sánh As-Is với To-Be và nêu thay đổi trách nhiệm.
4. Viết mỗi BR thành một kết quả doanh nghiệp cần đạt. Tách RULE thành điều kiện và hệ quả. Chỉ ghi ưu tiên đã có nguồn hoặc đánh dấu đề xuất.
5. Kiểm tra BR nào chưa gắn mục tiêu, mục tiêu nào thiếu BR, phụ thuộc nào cần quyết định trước khi duyệt.

## Khung BRD

- Phiên bản, trạng thái, nguồn, lịch sử thay đổi
- Tóm tắt điều hành, vấn đề và giá trị kỳ vọng
- Mục tiêu và chỉ số thành công
- Stakeholder, phạm vi, quy trình As-Is và To-Be
- Bảng BR-ID | OBJ-ID | Kết quả cần đạt | Ưu tiên | Nguồn | Cách xác minh
- Bảng RULE-ID | Điều kiện | Kết quả | BR-ID
- Giả định, ràng buộc, phụ thuộc, rủi ro, câu hỏi mở và tình trạng phê duyệt
