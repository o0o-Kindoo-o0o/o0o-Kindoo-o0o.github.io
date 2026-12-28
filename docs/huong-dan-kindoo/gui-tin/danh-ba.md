---
sidebar_position: 2
---

# Danh bạ và nhóm nhận tin

Danh bạ của **Gửi tin** là danh sách số nhận tin, xếp theo nhóm. Danh bạ này tách riêng với **Khách hàng**: thêm, sửa ở đây không đổi hồ sơ khách.

**Mở ở:** **Gửi tin** → **Quản lý danh bạ**. Trang có hai tab: **Danh sách liên hệ** và **Nhóm liên hệ**.

**Ai làm:** mọi nhân viên của công ty dùng module Gửi tin

![Danh bạ](../images/gui-tin/danh-ba.webp)

## Tạo nhóm

1. Mở tab **Nhóm liên hệ**, bấm **Tạo nhóm mới**.
2. Nhập **Tên nhóm**, thêm **Mô tả** nếu cần.
3. Bấm **Lưu lại**.

![Tạo nhóm liên hệ](../images/gui-tin/tao-nhom.webp)

**Bạn sẽ thấy:** "Đã tạo nhóm liên hệ mới thành công".

## Thêm từng người

1. Ở tab **Danh sách liên hệ**, bấm **Thêm liên hệ**.
2. Chọn nhóm nhận tin. Chưa có nhóm thì đánh dấu **Tạo nhóm nhận tin mới** và đặt tên.
3. Nhập **Số điện thoại**, **Họ và tên**, **Ngày sinh**. Chỉ số điện thoại là bắt buộc.
4. Muốn chèn thông tin khác vào tin, bấm **Thêm trường tùy chỉnh**, nhập tên trường và giá trị, ví dụ `ma_don` và `DH000`.
5. Bấm **Lưu lại**.

![Thêm liên hệ](../images/gui-tin/them-lien-he.webp)

**Bạn sẽ thấy:** "Đã nhập liên hệ thành công vào nhóm". Số đã có trong danh bạ thì thông tin mới ghi đè lên liên hệ cũ, không tạo thêm dòng. Số sai thì phần mềm báo "Số điện thoại không hợp lệ. Vui lòng kiểm tra lại."

## Nhập từ file Excel, CSV

1. Ở tab **Nhóm liên hệ**, bấm vào nhóm, rồi bấm **Nhập từ Excel**.
2. Chọn file `.xlsx`, `.xls` hoặc `.csv`. Chưa có file thì bấm **Tải file mẫu (.xlsx)** và điền theo.
3. Kiểm tra **Cột Số điện thoại**, **Cột Họ tên**, **Cột Ngày sinh**. Cột tên `phone`, `sdt`, `so_dien_thoai`, `name`, `ho_ten`… được chọn sẵn; tên khác thì tự chọn. Các cột còn lại thành trường tùy chỉnh.
4. Xem 5 dòng đầu ở **Xem trước dữ liệu**, rồi bấm **Nhập từ Excel**.

![Nhập file vào nhóm](../images/gui-tin/nhap-file.webp)

**Bạn sẽ thấy:** "Đã nhập liên hệ thành công vào nhóm", và số liên hệ của nhóm tăng lên. File có số sai hoặc số trùng thì thông báo ghi thêm đã bỏ qua bao nhiêu số, gộp bao nhiêu dòng. Hai dòng cùng số thì lấy thông tin của dòng sau.

> **Lưu ý:** định dạng cột số điện thoại là chữ (Text) để Excel không làm mất số 0 ở đầu.

## Sửa liên hệ, sửa và xoá nhóm

![Thành viên của nhóm](../images/gui-tin/nhom.webp)

| Muốn | Cách làm |
|---|---|
| Sửa một liên hệ | Bấm vào liên hệ ở **Danh sách liên hệ**, bấm **Chỉnh sửa**, sửa rồi bấm **Lưu lại** |
| Đưa một người ra khỏi nhóm | Mở nhóm, bấm biểu tượng gỡ trên dòng người đó, bấm **Gỡ khỏi nhóm**. Liên hệ vẫn còn trong danh bạ |
| Đổi tên, mô tả nhóm | Mở nhóm, bấm **Sửa thông tin**, sửa rồi bấm **Lưu thay đổi** |
| Xoá nhóm | Mở nhóm, bấm biểu tượng thùng rác, bấm **Xóa nhóm**. Các liên hệ vẫn còn trong danh bạ. Cần quyền xoá, mặc định chỉ Chủ sở hữu có |
