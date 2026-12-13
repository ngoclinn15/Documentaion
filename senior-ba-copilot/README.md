# Senior BA Copilot

Bộ 5 hướng dẫn Markdown cho BA. Có thể dùng riêng từng file hoặc theo thứ tự dưới đây.

- [Phân tích yêu cầu](skills/requirement-analysis/SKILL.md)
- [Viết BRD](skills/brd-generator/SKILL.md)
- [Viết SRS](skills/srs-generator/SKILL.md)
- [Viết User Story và AC](skills/user-story-generator/SKILL.md)
- [Review tài liệu BA](skills/ba-reviewer/SKILL.md)

## Thử trong 5 phút

1. Mở [bài thử tồn kho](examples/inventory.md). Chỉ lấy phần ghi chú họp làm đầu vào.
2. Đính kèm các file SKILL.md cần dùng vào cuộc trò chuyện cùng ghi chú. Nếu công cụ đã đọc được kho, chỉ định đường dẫn tương ứng.
3. Dùng yêu cầu mẫu bên dưới. So sánh kết quả với đáp án trong bài thử.

> Đọc lần lượt 5 hướng dẫn trong thư mục skills. Phân tích ghi chú họp, viết BRD và SRS rút gọn, tạo User Story kèm AC, rồi review và lập RTM. Giữ nguyên mã nguồn SRC. Tách câu hỏi chưa chốt khỏi yêu cầu đã xác nhận.

## Dùng với n8n

Đọc nội dung văn bản của file theo loại yêu cầu, truyền vào trường skill_content và đặt ghi chú trong trường requirement riêng. Ví dụ với SRS, đọc senior-ba-copilot/skills/srs-generator/SKILL.md. Chuyển bản nháp và nguồn sang bước review trước khi BA duyệt.

Kho này lưu hướng dẫn. Việc tự động gọi skill cần cấu hình riêng trong công cụ sử dụng. Chỉ đưa ví dụ giả lập vào kho công khai.
