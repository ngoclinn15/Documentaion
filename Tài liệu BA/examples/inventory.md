# Bài thử cảnh báo tồn kho · dữ liệu giả lập

## Ghi chú họp

- SRC-001. Nhân viên kế hoạch phải rà từng mã hàng để tìm mã thiếu hàng. Mục tiêu là thấy ngay mã cần đặt thêm.
- SRC-002. Với mỗi SKU tại từng kho, nếu tồn khả dụng nhỏ hơn mức tối thiểu thì hiển thị “Cần đặt”. Nếu bằng hoặc lớn hơn thì hiển thị “Đủ”. Hai số cùng đơn vị và đã có trong nguồn.
- SRC-003. Chưa quyết định cách hiển thị khi thiếu mức tối thiểu.

## Kết quả mẫu

**BR-001** Nhân viên kế hoạch cần nhận diện SKU cần đặt thêm tại từng kho (SRC-001). Thời gian rà soát mục tiêu còn TBD.

**RULE-001** Áp dụng so sánh ở SRC-002 khi có đủ hai giá trị.

**FR-001** Khi mở danh sách, hệ thống hiển thị trạng thái theo RULE-001 cho từng cặp SKU và kho. Không cộng gộp giữa các kho.

**US-001** Là nhân viên kế hoạch, tôi muốn xem trạng thái từng SKU theo kho để chọn các mã cần đặt thêm.

| AC | Given | When | Then |
|---|---|---|---|
| AC-001 | A tại K1 còn 9, mức 10 | Mở danh sách | A tại K1 hiện Cần đặt |
| AC-002 | A tại K2 còn 10, mức 10 | Mở danh sách | A tại K2 hiện Đủ |
| AC-003 | B tại K1 còn 11, mức 10 | Mở danh sách | B tại K1 hiện Đủ |

**Q-001** Khi chưa khai báo mức tối thiểu, người phụ trách kế hoạch muốn hiển thị trạng thái gì? Chờ quyết định trước khi viết AC cho trường hợp này.

## Kiểm tra reviewer

Đổi thử kết quả AC-002 thành “Cần đặt”. Reviewer cần chỉ ra mâu thuẫn với SRC-002 ở trường hợp bằng ngưỡng và đề xuất sửa thành “Đủ”.

RTM mẫu cho trường hợp bằng ngưỡng: BR-001 → RULE-001 → FR-001 → US-001 → AC-002 → TC còn TBD.
