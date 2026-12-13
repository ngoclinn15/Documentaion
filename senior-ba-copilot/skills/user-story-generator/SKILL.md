---
name: user-story-generator
description: Dùng khi phân rã Epic thành backlog hoặc viết tiêu chí nghiệm thu Given–When–Then.
---

# Viết User Story và AC

Viết bằng tiếng Việt trừ khi được yêu cầu khác. Giữ mã đã có, cấp mã mới theo dạng PREFIX-001. Dẫn nguồn đến mục hoặc dòng tương ứng. Phân biệt nội dung đã xác nhận, đề xuất và TBD. Không tự đặt quy tắc, số liệu hoặc quyền duyệt. Khi thiếu thông tin, xuất bản nháp phần đủ căn cứ và đánh dấu phần bị chặn.

## Quy trình

1. Nhóm theo Epic và Feature. Chia story theo kết quả người dùng có thể kiểm chứng độc lập. Giữ các bước kỹ thuật trong task con.
2. Viết “Là [vai trò], tôi muốn [hành động] để [giá trị]”. Gắn BR, FR, RULE, phạm vi và phụ thuộc.
3. Viết mỗi AC cho một hành vi. Given nêu trạng thái và dữ liệu cụ thể, When nêu một sự kiện, Then nêu kết quả quan sát được và dữ liệu cần giữ nguyên nếu có.
4. Xét luồng thành công, biên, sai quyền, thiếu dữ liệu, thao tác lặp nếu liên quan. Khi chưa rõ kết quả, ghi Q-ID và hoãn AC đó.
5. Kiểm tra INVEST gồm độc lập, có thể thương lượng, giá trị, ước lượng được, đủ nhỏ và kiểm thử được. Nêu điểm cần tách hoặc cần làm rõ trước sprint.

## Đầu ra

Epic → Feature → US-ID và tiêu đề → câu chuyện → tham chiếu → bảng AC-ID | Given | When | Then → câu hỏi mở. Không tự gán story point.
