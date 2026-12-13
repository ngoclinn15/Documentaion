---
name: user-story-generator
description: Dùng khi phân rã Epic, viết User Story theo hiện trạng As-Is và mục tiêu To-Be hoặc lập tiêu chí nghiệm thu Given–When–Then.
---

# Viết User Story và AC

[Khung User Story](assets/User-Story-Template.md) · [Ví dụ Dashboard Marketing](examples/marketing-dashboard/README.md) · [Story và tiêu chí nghiệm thu](examples/marketing-dashboard/US-MKT-001-Regional-Performance.md)

Viết bằng tiếng Việt trừ khi được yêu cầu khác. Giữ mã đã có, cấp mã mới theo dạng PREFIX-001. Dẫn nguồn đến mục hoặc dòng tương ứng. Phân biệt nội dung đã xác nhận, đề xuất và TBD. Không tự đặt quy tắc, số liệu hoặc quyền duyệt. Khi thiếu thông tin, xuất bản nháp phần đủ căn cứ và đánh dấu phần bị chặn.

## Quy trình

1. Nhóm theo Epic và Sub-Epic. Giữ Feature nếu backlog nguồn đã dùng cấp này. Chia story theo kết quả người dùng có thể kiểm chứng độc lập. Giữ các bước kỹ thuật trong task con.
2. Viết “Là [vai trò], tôi muốn [hành động] để [giá trị]”. Gắn BR, FR, RULE, phạm vi và phụ thuộc.
3. Mô tả As-Is theo nguồn, ghi riêng giả định và tác động. Với To-Be, nêu hành vi mong đợi, quy tắc, ngoại lệ và kết quả có thể đối chiếu. Chỉ dùng số liệu giả định trong ví dụ và ghi rõ phạm vi áp dụng.
4. Viết mỗi AC cho một hành vi. Given nêu trạng thái và dữ liệu cụ thể, When nêu một sự kiện, Then nêu kết quả quan sát được và dữ liệu cần giữ nguyên nếu có.
5. Xét luồng thành công, biên, sai quyền, thiếu dữ liệu, thao tác lặp nếu liên quan. Khi chưa rõ kết quả, ghi Q-ID và hoãn AC đó.
6. Kiểm tra INVEST gồm độc lập, có thể thương lượng, giá trị, ước lượng được, đủ nhỏ và kiểm thử được. Nêu điểm cần tách hoặc cần làm rõ trước sprint.

## Đầu ra

Trình bày theo khung Epic → Sub-Epic → User Story → As-Is → To-Be. Trong To-Be, dẫn mã yêu cầu và lập bảng AC-ID | Given | When | Then. Kết thúc bằng các câu hỏi mở. Không tự gán story point.
