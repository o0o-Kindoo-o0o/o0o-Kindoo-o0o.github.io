---
sidebar_position: 1
---

# Kết nối tổng đài và gán máy nhánh

**Ai dùng được:** Quản trị viên, Chủ sở hữu.

Để nhân viên bấm gọi khách ngay trên KinDoo, công ty cần ba thứ:

1. Tài khoản tổng đài SoftPhone của Abenla.
2. Một kết nối tới tổng đài đó, đã kích hoạt.
3. Số máy nhánh của từng nhân viên.

Các trang này nằm ở menu **Callcenter** → **Cấu hình tổng đài** và **Máy nhánh**.

## Thêm kết nối tổng đài

1. Mở **Callcenter** → **Cấu hình tổng đài**, bấm **Thêm Nhà Cung Cấp**.
2. **Nhà cung cấp tổng đài (PBX Provider)** là **SoftPhone (Abenla / Softphone.vn)**, hiện là nhà cung cấp duy nhất dùng được.
3. Điền thông tin tổng đài cấp cho công ty:

| Ô | Điền gì |
|---|---|
| **Tên hiển thị nội bộ** | Tên để bạn nhận ra, ví dụ "Hotline chính" |
| **API Key / Username**, **API Secret / Password** | Tài khoản kết nối do tổng đài cấp |
| **API Base Endpoint URL** | Địa chỉ máy chủ tổng đài, bắt đầu bằng `https://` |
| **SIP Domain (Nếu có)** | Để trống nếu tổng đài không đưa |
| **Ring Timeout Leg 1 (Giây)** | Số giây đổ chuông máy nhánh trước khi bỏ cuộc. Giữ số có sẵn nếu chưa rõ |

4. Bấm **Tạo Kết Nối**.

![Hộp Đăng ký nhà cung cấp PBX mới](../images/tong-dai/them-ket-noi.webp)

**Bạn sẽ thấy:** "Thêm cấu hình nhà cung cấp PBX thành công!" và một thẻ kết nối mới, nhãn **Standby** (chưa dùng). Mật khẩu không bao giờ hiện lại.

![Danh sách kết nối](../images/tong-dai/danh-sach-ket-noi.webp)

Địa chỉ phải là `https://` và truy cập được từ Internet. Địa chỉ `http://` hoặc địa chỉ trong mạng nội bộ bị từ chối.

### Khai địa chỉ nhận kết quả cho tổng đài

Tổng đài cần biết gửi kết quả cuộc gọi về đâu. Thiếu bước này, kết quả cuộc gọi đi tới chậm vài phút và cuộc gọi đến không vào nhật ký.

1. Trên thẻ kết nối, ở ô **Địa chỉ nhận kết quả cuộc gọi (webhook)**, bấm biểu tượng **Sao chép địa chỉ**.
2. Dán địa chỉ vào phần webhook trên trang quản lý của tổng đài. Mã xác thực là **API Secret** bạn đã nhập khi thêm kết nối.

**Bạn sẽ thấy:** "Đã sao chép địa chỉ". Gọi vào số tổng đài một lần, cuộc gọi đến có trong [Nhật ký cuộc gọi](nhat-ky-cuoc-goi.md).

## Chọn tổng đài đang dùng

Mỗi lúc chỉ một kết nối được dùng.

1. Trên thẻ kết nối, bấm **Kích hoạt**.
2. Bấm **Xác nhận kích hoạt**.

![Xác nhận kích hoạt](../images/tong-dai/kich-hoat.webp)

**Bạn sẽ thấy:** "Kích hoạt nhà cung cấp tổng đài thành công!". Kết nối đó ghi **Đang hoạt động**, kết nối dùng trước đó về **Standby**.

Muốn dừng gọi, bấm **Tạm ngưng** → **Xác nhận tạm ngưng**. Khi không có kết nối nào đang dùng, trang **Máy nhánh** báo "Chưa có tổng đài PBX nào kích hoạt" và không ai gọi được.

## Sửa và xóa kết nối

- **Chỉnh sửa**: đổi thông tin rồi bấm **Lưu Thay Đổi**. Để trống ô khóa và mật khẩu nếu giữ như cũ.
- **Xóa** (biểu tượng thùng rác): chỉ xóa được kết nối chưa có máy nhánh và chưa có cuộc gọi nào. Nếu có, phần mềm báo "Không thể xóa tổng đài vì đã có extension hoặc lịch sử cuộc gọi. Hãy dùng Tạm ngưng thay vì xóa."

## Gán máy nhánh cho nhân viên

Máy nhánh (extension) là số nội bộ của từng người trên tổng đài, ví dụ `101`.

1. Mở **Callcenter** → **Máy nhánh**, bấm **Gán Extension cho Agent**.
2. Chọn nhân viên ở **Thành viên (Agent)**, nhập **Số máy nhánh**.
3. Bấm **Gán Extension**.

![Gán máy nhánh](../images/tong-dai/gan-may-nhanh.webp)

**Bạn sẽ thấy:** "Gán extension cho nhân sự thành công!" và một dòng mới trong **Quản lý Extension toàn đội ngũ**.

![Danh sách máy nhánh](../images/tong-dai/danh-sach-may-nhanh.webp)

Trên mỗi dòng, bạn có thể gọi thử (biểu tượng điện thoại), sửa số (bút chì) hoặc xóa (thùng rác). Xóa máy nhánh thì người đó không gọi được cho tới khi có số mới.

Mỗi người một số riêng. Gán số đang có người dùng thì phần mềm báo "Số máy nhánh này đã gán cho người khác."

Nhân viên cũng tự khai được số của mình: xem [Máy nhánh và gọi khách](may-nhanh-va-goi.md#khai-máy-nhánh-của-bạn).
