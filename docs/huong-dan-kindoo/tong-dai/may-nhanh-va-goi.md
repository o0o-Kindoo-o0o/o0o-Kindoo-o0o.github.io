---
sidebar_position: 2
---

# Máy nhánh và gọi khách

**Ai dùng được:** mọi nhân viên của công ty có module Callcenter.

Khi bạn bấm gọi trên KinDoo, tổng đài gọi máy nhánh của bạn trước. Bạn nhấc máy thì tổng đài mới nối sang khách.

## Khai máy nhánh của bạn

Quản trị viên có thể đã gán sẵn. Trang ghi "Bạn chưa cấu hình extension" thì tự khai:

1. Mở **Callcenter** → **Máy nhánh**.
2. Ở **Số Extension / SIP Username**, nhập số máy nhánh công ty cấp cho bạn.
3. Bấm **Cập nhật Extension**.

![Khai máy nhánh](../images/tong-dai/may-nhanh-cua-toi.webp)

**Bạn sẽ thấy:** "Cập nhật số extension nội bộ thành công!" và nhãn **Đã cấu hình** kèm số của bạn.

Trang ghi "Chưa có tổng đài PBX nào kích hoạt" thì báo Quản trị viên bật kết nối tổng đài.

## Gọi thử

Làm một lần sau khi khai số, để chắc máy nhánh đổ chuông.

1. Mở phần mềm nghe gọi hoặc điện thoại bàn của bạn.
2. Ở trang **Máy nhánh**, bấm **Gọi Thử Máy Nhánh**.
3. Nhập số di động của bạn, bấm **Bắt đầu Gọi Thử**.

![Gọi thử](../images/tong-dai/goi-thu.webp)

**Bạn sẽ thấy:** máy nhánh đổ chuông trước. Nhấc máy thì di động của bạn đổ chuông.

Không gọi được thì màn hình báo lỗi ngay trong hộp. Kiểm tra số máy nhánh, phần mềm nghe gọi đã đăng nhập chưa, rồi báo Quản trị viên.

## Gọi khách

Gọi từ trang Lead hoặc Opportunity bạn đang phụ trách:

1. Ở mục **Khách hàng**, bấm **Gọi** cạnh số điện thoại. Việc loại **Gọi điện** trong ô **Việc cần làm** cũng có nút **Gọi**.
2. Trong hộp **Gọi cho khách**, bấm **Gọi**.
3. Nhấc máy nhánh khi đổ chuông.

![Hộp Gọi cho khách](../images/tong-dai/goi-khach.webp)

**Bạn sẽ thấy:** "Đang gọi…", "Khách đã nghe máy", rồi "Cuộc gọi đã xong". Cuộc gọi được ghi vào [Nhật ký cuộc gọi](nhat-ky-cuoc-goi.md).

Không gọi được, hộp báo lý do:

| Phần mềm báo | Cách làm |
|---|---|
| "Bạn chưa có máy nhánh" | [Khai máy nhánh](#khai-máy-nhánh-của-bạn) |
| "Khách chưa có số điện thoại." | Thêm số vào [hồ sơ khách](../khach-hang/ho-so-khach.md) |
| "Số điện thoại của khách không hợp lệ." | Sửa số trong hồ sơ khách |
| "Bạn chưa được cấp quyền gọi." | Nhờ Quản trị viên bật quyền trong [vai trò](../to-chuc/vai-tro.md) |
| "Chỉ người làm hồ sơ này mới gọi hoặc gửi tin được." | Nhờ người phụ trách gọi, hoặc nhận bàn giao hồ sơ |
| "Hồ sơ đã đóng." | Hồ sơ đã thắng, thua hoặc bị loại, không gọi từ đây |
| "Chưa có tổng đài đang dùng. Nhờ quản trị viên kích hoạt một kết nối." | Nhờ Quản trị viên [kích hoạt kết nối](ket-noi-tong-dai.md#chọn-tổng-đài-đang-dùng) |
| "Tổng đài không gọi được, thử lại sau." | Thử lại sau ít phút. Vẫn lỗi thì báo Quản trị viên |
