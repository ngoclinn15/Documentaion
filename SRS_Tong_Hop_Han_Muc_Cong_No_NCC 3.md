 TỔNG HỢP – HẠN MỨC CÔNG NỢ NCC NƯỚC NGOÀI

## 1. Mục đích

Tài liệu này tổng hợp yêu cầu của **Table View** và **Form nhập liệu Hạn mức công nợ NCC nước ngoài** thành một tài liệu thống nhất để Dev triển khai.

Phạm vi bao gồm:

- Hiển thị danh sách Hạn mức công nợ NCC.
- Search dữ liệu NCC.
- Tạo mới bản ghi bằng Form nhập tay.
- Import dữ liệu từ file Excel mẫu.
- Lưu bản ghi.
- Refresh Table View sau Create/Import.
- Quản lý Master Data liên quan đến Brand, NCC, Tiền tệ, Người phụ trách và Tình trạng NCC.

> **Nguyên tắc chốt:**  
> - **Form nhập tay có 10 field.**  
> - **Table View hiển thị đúng 10 field đang có trên Form nhập tay.**  
> - **File Excel Import vẫn giữ cấu trúc 14 cột theo template nguồn.**

## Nghiệp vụ tổng thể

```text
Table View
   |
   +---- Search
   |   |
   +---- Nhập Excel
   |
   +---- Thêm mới
             |
             +---- Mở Form Create
             +---- Nhập dữ liệu
             +---- Validate
             +---- Lưu bản ghi
             +---- Refresh Table View
```

Sau các thao tác làm thay đổi dữ liệu như:

- Create New
- Import Excel

# 2. TABLE VIEW

## 2.1 Title

** Hạn Mức Công Nợ *

## 2.3 Header / Action Bar

Header gồm:

### Bên trái
- Search

Placeholder:

```text
Tìm NCC / Mã NCC / Só HD
```

### Bên phải
Theo đúng thứ tự:

1. `Chỉnh sửa`
2. `Duplicate`
3. `Import Excel`
4. `Export Excel`
5. `Thêm mới`

hệ thống phải reload danh sách và hiển thị dữ liệu mới nhất.
### Phía dưới bộ lọc
1. `Năm`
 Quy tắc bộ lọc:

- Cho phép kết hợp đồng thời bộ lọc `Năm` khi giá trị không mâu thuẫn.
- Khi chọn `Năm`, hệ thống hiển thị dữ liệu thuộc năm đã chọn.
- Bộ lọc phải tác động đồng thời đến Table View và chức năng `Export Excel`.
- Có chức năng xóa bộ lọc để quay lại danh sách mặc định.     
## 3- Tong the table view
## 3.1 _ Mục đích

Table View dùng để hiển thị danh sách Hạn mức công nợ NCC sau khi:

- Load màn hình.
- Tạo mới.
- Import Excel.
  
## 4- Tong the table view

# 5. Data Dictionary – Table View


| STT | Tên cột | Field Key | Kiểu dữ liệu | Công thức| Ghi chú |
|---:|---|---|---|---|---|
| 1 | BRAND | `brand` | String | x | Brand của NCC |
| 2 | Mảng | `mang` | string | x | Mảng/nhóm nghiệp vụ |
| 3 | Mã NCC | `ma_ncc` | String | x| Mã nhà cung cấp |
| 4 | Tên NCC | `ten_ncc` | String | x| Tên nhà cung cấp |
| 5 | Mặt hàng | `mat_hang` | String |x | Mặt hàng/nhóm hàng |
| 6 | Tiền tệ | `tien_te` | String | x | Loại tiền tệ |
| 7 | D.số mua hàng năm trước | `doanh_so_mua_hang_namtruoc` |Decimal | x | Doanh số mua hàng năm trước|
| 8| HMCN | `hmcn` | Decimal | x | Hạn mức công nợ |
| 9 | GT HĐ_PENDING | `gt_hd_pending` | Decimal |  | Giá trị hợp đồng Pending |
| 10 | CN_Phải Trả CL | `cn_phai_tra_cl` | Decimal | | Công nợ phải trả còn lại |
| 11 | HMCN_SD còn lại | `hmcn_sd_con_lai` | Decimal |  | Hạn mức công nợ còn được sử dụng |
| 12 | CS_CÔNG NỢ | `cs_cong_no` | String | | Chính sách công nợ |
| 13 | Mua hàng phụ trách | `mua_hang_phu_trach` | String |  | Người phụ trách mua hàng |
| 14 | TÌNH TRẠNG NCC | `tinh_trang_ncc` | String | | Tình trạng NCC |
## 5.1. Thứ tự hiển thị cột

Table View phải giữ đúng thứ tự:

→ BRAND
→ Mảng
→ Mã NCC
→ Tên NCC
→ Mặt hàng
→ Tiền tệ
→ D.số mua hàng năm trước
→ Năm
→ HMCN
→ GT HĐ_PENDING
→ CN_Phải Trả CL
→ HMCN_SD còn lại
→ CS_CÔNG NỢ
→ Mua hàng phụ trách
→ TÌNH TRẠNG NCC

## 5.7. Duplicate Record

Tại mỗi record trên Table View bổ sung action Duplicate.

Khi User chọn Duplicate, hệ thống tạo một bản ghi mới bằng cách copy dữ liệu từ record được chọn. Form Duplicate được pre-fill dữ liệu từ record gốc để User chỉ cần chỉnh sửa các thông tin thay đổi của lần mua USD mới, thay vì nhập lại toàn bộ thông tin hợp đồng.

Record duplicate phải có ID mới và được lưu như một record độc lập. Record gốc không bị thay đổi.
---

# 12. Quy tắc hiển thị Table View

## BR-TV-01 – Thứ tự cột

Thứ tự bắt buộc:

2. BRAND
3. Mã NCC
4. Tên NCC
5. Mặt hàng
6. Tiền tệ
7. HMCN
8. CS_CÔNG_NỢ
9. Mua hàng phụ trách
10. TÌNH TRẠNG NCC

## BR-TV-02 – Sticky Header

Header của bảng phải cố định khi User kéo dọc.


## BR-TV-05 – Long Text

Các field dài như:

- Tên NCC
- CS_CÔNG_NỢ

được phép giữ trên một dòng và User kéo ngang để xem.

Có thể bổ sung tooltip nếu UI framework hỗ trợ.

## BR-TV-06 – Null / Blank

Nếu không có dữ liệu:

- Hiển thị blank.
- Không tự đổi thành `0`.
- Không tự gán `N/A`.

## BR-TV-07 – Format HMCN

Ví dụ:

```text
2000000 → 2,000,000
```

Không thêm `$` trực tiếp vào HMCN vì loại tiền tệ đã có cột riêng.

---

# 13. Search

## BR-SEARCH-01 – Phạm vi Search

Search tối thiểu theo:

- BRAND
- Mã NCC
- Tên NCC

Placeholder:

```text
Tìm NCC / Mã NCC / Brand...
```

## BR-SEARCH-02 – Không phân biệt hoa thường

Search không phân biệt chữ hoa/chữ thường.

## BR-SEARCH-03 – Partial Match

Cho phép tìm theo chuỗi chứa.

Ví dụ:

```text
V000
```

có thể trả về các Mã NCC chứa `V000`.

## BR-SEARCH-04 – Không thay đổi dữ liệu

Search chỉ lọc dữ liệu hiển thị.

Search không update hoặc delete dữ liệu trong database.

## BR-SEARCH-05 – Không có kết quả

Nếu không có record phù hợp:

- Hiển thị `Không tìm thấy dữ liệu`.
- Số bản ghi hiển thị = `0`.

---

# 14. Tải lại

## BR-RELOAD-01

Khi User nhấn `Tải lại`:

1. Clear Search hiện tại.
2. Hiển thị lại toàn bộ danh sách.
3. Cập nhật số lượng bản ghi.

---

# 15. Import Excel

## 15.1 Template Import

File Excel mẫu là template chuẩn.

Template gồm **8 cột**:

1. BRAND
2. Mã NCC
3. Mặt hàng
4. D.số mua hàng năm trước
5. Năm
6. CS_CÔNG_NỢ
7. Mua hàng phụ trách
8. TÌNH TRẠNG NCC

> Các cột không hiển thị trên Form/Table View vẫn được giữ trong template Import để bảo toàn cấu trúc dữ liệu nguồn.

## BR-IMP-01 – File Type

Cho phép:

- `.xlsx`
- `.xls`
- `.csv`

## BR-IMP-02 – Validate Header

Trước khi Import, hệ thống phải kiểm tra Header.

Nếu thiếu hoặc sai tên cột:

- Không Import.
- Trả thông báo lỗi.

## BR-IMP-03 – Mapping

Mapping dữ liệu theo tên field/cột chuẩn.

Không được mapping sai chỉ vì User thay đổi vị trí cột.

## BR-IMP-04 – Validate từng dòng

Validate tối thiểu:

- Kiểu dữ liệu.
- BRAND.
- Mã NCC.
- Tên NCC.
- Tiền tệ.
- HMCN.
- Mua hàng phụ trách.
- TÌNH TRẠNG NCC.

## BR-IMP-06 – Báo lỗi

Nếu có lỗi, trả tối thiểu:

- Số dòng.
- Tên cột.
- Giá trị lỗi.
- Nguyên nhân lỗi.

Không silently skip dòng lỗi.

## BR-IMP-07 – Import thành công

Sau Import thành công:

1. Hiển thị số record Import thành công.
2. Refresh Table View.
3. Dữ liệu mới xuất hiện đúng cột tương ứng.

---

# 16. Footer Table

## 16.1 Số bản ghi

Hiển thị:

```text
Hiển thị X bản ghi
```

Trong đó `X` là số record đang hiển thị sau Search/Reload.

## 16.2 Hướng dẫn kéo ngang

Hiển thị:

```text
← Kéo ngang để xem đầy đủ các trường →
```
# 19. Acceptance Criteria – Table View

## AC-TV-01 – Title

Màn hình hiển thị:

- `Hạn Mức Công nợ`
- `Danh sách dữ liệu hạn mức công nợ NCC`

## AC-TV-02 – Action Bar

Header có:

- Search
- Tải lại
- Nhập Excel
- + Thêm mới

Không hiển thị thêm filter khác nếu chưa có Change Request.

## AC-TV-03 – Đủ 10 cột

Table View hiển thị đúng 10 cột và đúng thứ tự:

```text
BRAND → Mã NCC → Tên NCC → Mặt hàng → Tiền tệ
→ HMCN → CS_CÔNG_NỢ → Mua hàng phụ trách → TÌNH TRẠNG NCC
```

## AC-TV-04 – Không hiển thị 4 field ngoài Form

Table View không hiển thị:

- D.SỐ mua hàng năm trước
- Năm
- GT HĐ_ PENDING
- CN_Phải Trả CL
- HMCN_ SD còn lại

## AC-TV-05 – Search Brand

Khi User nhập Brand, chỉ hiển thị record phù hợp.

## AC-TV-06 – Search Mã NCC

Cho phép tìm toàn bộ hoặc một phần Mã NCC.

## AC-TV-07 – Search Tên NCC

Cho phép tìm toàn bộ hoặc một phần Tên NCC.

## AC-TV-08 – Search không có kết quả

Hiển thị:

```text
Không tìm thấy dữ liệu
```

và số record = `0`.

## AC-TV-09 – Tải lại

Nhấn `Tải lại` phải clear Search và lấy dữ liệu mới nhất.

## AC-TV-10 – Sticky Header

Khi kéo dọc, Header bảng vẫn hiển thị.

## AC-TV-11 – Horizontal Scroll

Khi bảng rộng hơn màn hình, User có thể kéo ngang để xem đủ 10 cột.

## AC-TV-12 – HMCN Format

`2000000` hiển thị dạng:

```text
2,000,000
```

hoặc format số tương đương theo chuẩn hệ thống.

---

# 20. Acceptance Criteria – Import Excel

## AC-IMP-01 – File đúng Template

**Given** file đúng 14 cột  
**And** dữ liệu hợp lệ  
**When** User Import  
**Then** hệ thống lưu record thành công.

## AC-IMP-02 – Sai Header

**Given** file thiếu/sai Header  
**Then** hệ thống không Import và báo lỗi Template.

## AC-IMP-03 – Dòng dữ liệu lỗi

**Given** có dữ liệu lỗi  
**Then** hệ thống hiển thị:

- Dòng
- Cột
- Giá trị
- Nguyên nhân lỗi

## AC-IMP-04 – Sau Import

Sau Import thành công:

- Refresh Table View.
- Record mới xuất hiện trên danh sách.
- Cập nhật số lượng record.

---

# 4. FORM NHẬP LIỆU

## 4.1 Cấu trúc Form

Form nhập tay được chia thành 3 nhóm.

### Nhóm 1 – Nhà cung cấp & phân loại

- BRAND
- Mã NCC
- Mặt hàng
- Tiền tệ

### Nhóm 2 – Hạn mức công nợ

- HMCN

### Nhóm 3 – Chính sách & phụ trách

- CS_CÔNG_NỢ
- Mua hàng phụ trách
- TÌNH TRẠNG NCC

---

# 5. Data Dictionary – Form nhập tay

| STT | Field | Field Key đề xuất | Control | Data Type | Nhập tay | Rule |
|---:|---|---|---|---|---|---|
| 1 | BRAND | `brand` | Text Input | String | Có |  |
| 2 | Mã NCC | `ma_kh` | Text Input | String | Có |  |
| 3 | Mặt hàng | `mat_hang` | Text Input | String | Có | Nhập mặt hàng/nhóm hàng của NCC. |
| 4 | D.số mua hàng năm trước  | `d_so_mua_hang` | Number Input | Integer | Có | Doanh số mua hàng năm |
| 5| Năm doanh số | `nam_doanh_so` | Number Input | Integer | Có |nam_doanh_so = nam_ap_dung - 1. |
| 6 | CS_CÔNG_NỢ | `cs_cong_no` | Textarea | String | Có | Nhập chính sách/điều khoản công nợ. |
| 7 | Mua hàng phụ trách | `mua_hang_phu_trach` | Text Input | String | Có | Chọn người phụ trách từ Master Data. |
| 8 | Tình trạng NCC | `tinh_trang_ncc` | Textarea | String | Có | Chọn tình trạng NCC từ danh mục. |

---

# 6. Các field không hiển thị trên Form nhập tay

Form Create **không hiển thị**:

- GT HĐ_ PENDING
- CN_Phải Trả CL
- HMCN_ SD còn lại

### BR-FORM-01 – Không tự bổ sung lại field

Dev không tự thêm các field trên trở lại Form Create nếu chưa có Change Request mới.

---

# 7. Mapping Mã NCC – Tên NCC


## BR-NCC-02 – Chọn Mã NCC

Khi User chọn `Mã NCC`, hệ thống tự động hiển thị đúng `Tên NCC`.

# 9. Business Rules – Form

## BR-FORM-02 – Open Create

Khi User nhấn `+ Thêm mới`, hệ thống mở Form Hạn mức công nợ NCC ở trạng thái Create.

## BR-FORM-03 – HMCN

`HMCN` là trường Numeric/Decimal.

Điều kiện:

```text
HMCN >= 0
```

## BR-FORM-04 – Save

Khi User nhấn `Lưu bản ghi`:

1. Validate toàn bộ dữ liệu.
2. Nếu lỗi → hiển thị lỗi tại field tương ứng.
3. Nếu hợp lệ → lưu record.
4. Hiển thị thông báo thành công.
5. Đóng Form/Modal.
6. Refresh Table View.
7. Hiển thị record vừa tạo trên danh sách.

## BR-FORM-05 – Null / Blank

Nếu field không có dữ liệu:

- Hiển thị blank.
- Không tự đổi thành `0`.
- Không tự gán `N/A`.

# 17. Business Rules tổng hợp

## BR-GEN-01 – Form và Table dùng chung Data Model

Table View và Form Create phải dùng cùng một data source/data model.

## BR-GEN-02 – Đồng nhất dữ liệu

Dữ liệu trên Table View phải khớp dữ liệu record đã lưu từ Form.

## BR-GEN-03 – Table View theo Form nhập liệu

Table View hiển thị đúng 10 field của Form nhập tay.

## BR-GEN-04 – Import khác Form

File Excel Import vẫn giữ 14 cột theo template nguồn.

Điều này không đồng nghĩa Table View phải hiển thị đủ 14 cột.

## BR-GEN-05 – Refresh after Change

Sau:

- Create
- Import

hệ thống phải refresh Table View.

## BR-GEN-06 – Không mất dữ liệu

Không được tự bỏ dữ liệu chỉ vì field không xuất hiện trên Form/Table View.

Các field tồn tại trong template/import/data model vẫn được backend lưu/ xử lý theo thiết kế dữ liệu nếu scope kỹ thuật yêu cầu.

---

# 18. Acceptance Criteria – Form

## AC-FORM-01 – Mở Form

**Given** User có quyền tạo HMCN  
**When** User nhấn `+ Thêm mới`  
**Then** hệ thống mở Form Create.

## AC-FORM-02 – Đúng 10 field

**Then** Form hiển thị đúng:


2. BRAND
3. Mã NCC
4. Tên NCC
5. Mặt hàng
6. Tiền tệ
7. HMCN
8. CS_CÔNG_NỢ
9. Mua hàng phụ trách
10. TÌNH TRẠNG NCC

## AC-FORM-03 – Không hiển thị field đã loại

Form không hiển thị:

- D.Số mua hàng năm trước
- GT HĐ_ PENDING
- CN_Phải Trả CL
- HMCN_ SD còn lại

## AC-FORM-04 – Mapping Mã NCC

**Given** User chọn Mã NCC hợp lệ  
**Then** hệ thống tự điền đúng Tên NCC.


## AC-FORM-06 – Validate HMCN

**Given** User nhập HMCN < 0 hoặc không phải số  
**When** User nhấn `Lưu bản ghi`  
**Then** không lưu và hiển thị lỗi tại HMCN.

## AC-FORM-07 – Save thành công

**Given** dữ liệu hợp lệ  
**When** User nhấn `Lưu bản ghi`  
**Then** hệ thống lưu thành công, đóng Form và refresh Table View.

---

# 21. Activity Diagram tổng thể

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Load màn hình Hạn Mức Công nợ]
    B --> C[Load dữ liệu]
    C --> D[Hiển thị Table View 10 cột]
    D --> E{User chọn thao tác}

    E -->|Search| F[Nhập NCC / Mã NCC / Brand]
    F --> G[Lọc record phù hợp]
    G --> D

    E -->|Tải lại| H[Clear Search]
    H --> I[Get dữ liệu mới nhất]
    I --> D

    E -->|Thêm mới| J[Mở Form Create]
    J --> K[User nhập 10 field]
    K --> L[Nhấn Lưu bản ghi]
    L --> M{Validate hợp lệ?}
    M -->|Không| N[Hiển thị lỗi tại field]
    N --> K
    M -->|Có| O[Lưu record]
    O --> P[Thông báo thành công]
    P --> I

    E -->|Nhập Excel| Q[Chọn file Excel]
    Q --> R{Đúng Template 14 cột?}
    R -->|Không| S[Thông báo lỗi Template]
    S --> Q
    R -->|Có| T[Đọc và mapping dữ liệu]
    T --> U[Validate từng dòng]
    U --> V{Có lỗi?}
    V -->|Có| W[Hiển thị Dòng + Cột + Giá trị + Nguyên nhân]
    W --> Q
    V -->|Không| X[Import dữ liệu]
    X --> Y[Thông báo số record Import thành công]
    Y --> I
```

---

# 22. DATABASE SCHEMA – HẠN MỨC CÔNG NỢ NCC
### 22. DATABASE SCHEMA – HẠN MỨC CÔNG NỢ NCC

Table View đọc dữ liệu từ bảng này.

```sql
create table hmcn{
   id UNIQUE --surrounded key;
   brand NVARCHAR(250);
   ma_ncc NVARCHAR(250);
   mat_hang NVARCHAR(250);
   hmcn CEMINAL(18,2);
   cs_cong_no TEXT;
   tinh_trang_ncc TEXT;
}
