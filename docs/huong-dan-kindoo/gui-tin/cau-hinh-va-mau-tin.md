---
sidebar_position: 1
---

# Kết nối tài khoản gửi và lấy mẫu tin

Muốn gửi SMS hoặc ZNS từ KinDoo, công ty cần một tài khoản ở nhà cung cấp dịch vụ gửi tin. KinDoo không bán tin nhắn: tin gửi qua tài khoản của công ty bạn, tiền trừ ở tài khoản đó.

| Kênh | Là gì | Nội dung |
|---|---|---|
| **SMS** | Tin nhắn điện thoại, người gửi hiện tên thương hiệu (brandname) | Tự soạn hoặc theo mẫu đã duyệt |
| **ZNS** | Tin của Zalo gửi tới số điện thoại của khách. Trên một số màn hình kênh này ghi là **ZBS** | Chỉ theo mẫu Zalo đã duyệt |

## Thêm tài khoản gửi

**Ai làm:** Chủ sở hữu, Quản trị viên

**Mở ở:** **Gửi tin** → **Cấu hình cổng gửi**.

1. Bấm **Thêm kết nối**.
2. Nhập **Tên kết nối**, ví dụ "Abenla SMS". Người soạn tin sẽ thấy tên này.
3. Chọn **Mã nhà cung cấp**. Với **Abenla**, chọn thêm **Kênh gửi**: **SMS** hoặc **ZBS**.
4. Nhập thông tin đăng nhập nhà cung cấp đưa. Với Abenla là **Tên đăng nhập** và **Mật khẩu / Khóa bí mật ký tên**.
5. Tài khoản Abenla gửi SMS: thêm ít nhất một dòng ở **Loại dịch vụ Abenla (ServiceTypeId)**. Bấm **Lấy từ Abenla** để lấy danh sách mã, hoặc bấm **Thêm loại dịch vụ** rồi nhập tay. Mỗi mục đích tin (**Chăm sóc khách hàng**, **Quảng cáo**, **OTP**) chọn một mã **Mặc định**.
6. Gửi SMS bằng brandname: ở **Cấu hình nâng cao (Extra Config)** bấm **+brand_name**, nhập tên thương hiệu đã đăng ký.
7. Bấm **Kiểm tra kết nối**. Báo "Kiểm tra kết nối thành công! Tài khoản hợp lệ." thì sang bước sau.
8. Đánh dấu **Đặt làm mặc định** nếu muốn dùng sẵn tài khoản này khi soạn tin. Bấm **Lưu kết nối**.

![Thêm tài khoản Abenla](../images/gui-tin/ket-noi-abenla.webp)

**Bạn sẽ thấy:** thông báo "Lưu tài khoản kết nối thành công!". Tài khoản có trong danh sách, với nhãn **SMS Mặc định**, **ZNS Mặc định** hoặc **Phụ**.

| Phần mềm báo | Cách làm |
|---|---|
| "Vui lòng nhập đầy đủ các trường Tên kết nối và API Key/Tên đăng nhập" | Nhập đủ hai ô đó |
| "Sai tên đăng nhập hoặc mật khẩu Abenla." | Kiểm tra lại với Abenla |
| "Không kết nối được tới máy chủ Abenla…" hoặc "Máy chủ Abenla phản hồi quá lâu…" | Chờ vài phút rồi thử lại |
| "Chưa có loại dịch vụ nào: mọi tin SMS qua tài khoản này sẽ bị chặn." | Làm bước 5 |

Nhân viên mở trang này thì thấy **Từ chối truy cập**.

## Sửa, đổi mặc định, xoá tài khoản

**Ai làm:** sửa và đổi mặc định: Chủ sở hữu, Quản trị viên. Xoá: Chủ sở hữu

- **Sửa**: bấm vào tài khoản, bấm **Chỉnh sửa**, sửa xong bấm **Cập nhật kết nối**.
- **Đổi mặc định**: bấm **Đặt làm mặc định** trên dòng tài khoản. Tài khoản đang mặc định của kênh đó thành **Phụ**.
- **Xoá**: bấm biểu tượng thùng rác, rồi **Xóa kết nối**.

**Bạn sẽ thấy:** "Cập nhật tài khoản kết nối thành công!" hoặc "Đã xóa tài khoản kết nối".

## Lấy mẫu tin

**Ai làm:** Chủ sở hữu, Quản trị viên

Mẫu tin được soạn và duyệt ở nhà cung cấp hoặc Zalo. KinDoo lấy danh sách về để dùng, không tạo mẫu mới.

1. Mở **Gửi tin** → **Mẫu tin nhắn**.
2. Ở **Chọn tài khoản**, chọn đúng tài khoản. Để **Tất cả tài khoản** thì nút đồng bộ không bấm được.
3. Bấm **Đồng bộ mẫu tin**, chờ vài giây.

![Danh sách mẫu tin](../images/gui-tin/mau-tin.webp)

**Bạn sẽ thấy:** thông báo "Đã đồng bộ … template …" và danh sách mẫu. Mẫu vừa được duyệt mà chưa thấy thì đồng bộ lại.

- Tìm theo tên hoặc mã; lọc theo **Trạng thái** (**Đã phê duyệt**, **Chờ duyệt**, **Từ chối**) và **Chất lượng**. Bấm **Xóa bộ lọc** để xem lại tất cả.
- Bấm vào một mẫu để xem nội dung, giá gửi và các biến phải điền.
- Bấm **Tạo chiến dịch** trên mẫu đã duyệt để [soạn tin](soan-chien-dich.md) với mẫu đó.

![Chi tiết mẫu tin](../images/gui-tin/chi-tiet-mau.webp)
