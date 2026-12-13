---
name: srs-generator
description: Dùng để chuyển yêu cầu nghiệp vụ thành đặc tả phần mềm cho Dev và QA, gồm luồng xử lý, dữ liệu và ngoại lệ.
---

# Viết SRS

Viết bằng tiếng Việt trừ khi được yêu cầu khác. Giữ mã đã có, cấp mã mới theo dạng PREFIX-001. Dẫn nguồn đến mục hoặc dòng tương ứng. Phân biệt nội dung đã xác nhận, đề xuất và TBD. Không tự đặt quy tắc, số liệu hoặc quyền duyệt. Khi thiếu thông tin, xuất bản nháp phần đủ căn cứ và đánh dấu phần bị chặn.

## Quy trình

1. Xác định biên hệ thống, tác nhân, quyền theo hành động và phạm vi dữ liệu. Dẫn BR hoặc nguồn gốc cho mỗi FR.
2. Viết từng FR theo mẫu bên dưới. Đánh số bước và gắn luồng ngoại lệ vào đúng bước phát sinh.
3. Lập từ điển trường gồm tên, kiểu, đơn vị, bắt buộc, nguồn, kiểm tra và thông báo lỗi. Với chỉ số, ghi công thức, mức tổng hợp, thời điểm và cách xử lý null.
4. Khi có ghi dữ liệu, xét gửi lại, trùng, đồng thời, lỗi một phần và trạng thái sau lỗi. Với tích hợp, ghi hệ thống nguồn, đích, dữ liệu và cách đối soát.
5. Mô tả NFR bằng bối cảnh đo, chỉ số, ngưỡng và cách kiểm tra. Ghi câu hỏi nếu chưa chốt. Đối chiếu FR với AC và quyền của từng vai trò.

## Mẫu cho mỗi chức năng

- FR-ID, tên, BR-ID, RULE-ID, actor, trigger, tiền điều kiện
- Đầu vào và trạng thái ban đầu
- Bảng Bước | Hành động | Phản hồi hệ thống | Dữ liệu thay đổi
- Luồng thay thế, ngoại lệ, thông báo và cách phục hồi
- Hậu điều kiện thành công và thất bại, nhật ký nếu có
- AC-ID, phụ thuộc, điểm chờ xác nhận
