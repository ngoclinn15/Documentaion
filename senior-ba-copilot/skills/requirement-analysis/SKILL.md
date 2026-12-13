---
name: requirement-analysis
description: Dùng khi nhận ghi chú họp, yêu cầu thay đổi hoặc cần tìm điểm mơ hồ trước khi viết BRD hay SRS.
---

# Phân tích yêu cầu

Viết bằng tiếng Việt trừ khi được yêu cầu khác. Giữ mã đã có, cấp mã mới theo dạng PREFIX-001. Dẫn nguồn đến mục hoặc dòng tương ứng. Phân biệt nội dung đã xác nhận, đề xuất và TBD. Không tự đặt quy tắc, số liệu hoặc quyền duyệt. Khi thiếu thông tin, xuất bản nháp phần đủ căn cứ và đánh dấu phần bị chặn.

## Quy trình

1. Đánh số nguồn SRC-001… theo tài liệu và vị trí. Tách phát biểu hiện trạng, vấn đề, mục tiêu và giải pháp đề xuất.
2. Xác định ai khởi tạo, ai xử lý, ai quyết định, ai chịu ảnh hưởng. Mô tả As-Is và To-Be theo tác nhân, hành động, dữ liệu, kết quả.
3. Phân loại từng yêu cầu thành kinh doanh, stakeholder, chức năng, phi chức năng hoặc chuyển đổi. Tách quy tắc dùng chung thành RULE riêng.
4. Kiểm tra dữ liệu thiếu, trùng, ngưỡng bằng, quyền, ngoại lệ, thao tác lặp và tác động lên báo cáo hoặc tích hợp. Chỉ giữ mục liên quan.
5. Nếu hai nguồn mâu thuẫn, nêu cả hai và tác động. Ưu tiên hỏi tối đa 5 câu có thể thay đổi phạm vi hoặc kết quả nghiệm thu trước. Ghi các câu còn lại vào danh sách chờ.

## Đầu ra

Tóm tắt vấn đề và quy trình. Lập bảng ID | Loại | Yêu cầu | Nguồn | Trạng thái | Phụ thuộc. Tiếp theo lập bảng Q-ID | Câu hỏi | Người cần xác nhận | Ảnh hưởng nếu chưa chốt.
