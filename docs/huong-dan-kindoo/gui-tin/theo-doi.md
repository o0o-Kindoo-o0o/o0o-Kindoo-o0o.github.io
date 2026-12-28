---
sidebar_position: 4
---

# Theo dõi tin đã gửi

**Ai xem được:** mọi nhân viên của công ty dùng module Gửi tin

## Tổng quan chiến dịch

**Mở ở:** **Gửi tin** → **Tổng quan**.

Bốn ô đầu trang là số liệu của cả công ty: **Tổng chiến dịch**, **Tổng tin nhắn**, **Tỷ lệ thành công**, **Tổng chi tiêu** (ước tính). Bên dưới là danh sách chiến dịch, mới nhất ở trên.

![Tổng quan chiến dịch](../images/gui-tin/tong-quan.webp)

| Trạng thái | Nghĩa |
|---|---|
| **Chờ gửi** | Đã hẹn giờ, chưa tới lúc gửi |
| **Đang gửi** | Đang gửi. Chiến dịch sinh nhật luôn ở trạng thái này |
| **Hoàn tất** | Mọi tin đã có kết quả, gồm cả tin gửi lỗi |

Bấm tên chiến dịch để xem từng người nhận, tìm theo số điện thoại hoặc lọc theo trạng thái.

![Chi tiết chiến dịch](../images/gui-tin/chi-tiet-chien-dich.webp)

## Lịch sử tin nhắn

**Mở ở:** **Gửi tin** → **Lịch sử tin nhắn**.

Trang này có mọi tin đã gửi, cả tin gửi từ Lead và Opportunity. Tìm theo số điện thoại; lọc theo kênh, trạng thái và kết quả ZNS.

![Lịch sử tin nhắn](../images/gui-tin/lich-su.webp)

| Trạng thái | Nghĩa |
|---|---|
| **Chờ gửi** | Đang trong hàng đợi |
| **Đã gửi** | Nhà cung cấp đã nhận, chưa có kết quả tới máy khách |
| **Đã phát** | Tin đã tới máy khách |
| **Thất bại** | Không gửi được |

Tin SMS gửi thay cho ZNS có nhãn **Gửi bù**.

### Xem số điện thoại, nội dung tin

Số điện thoại và nội dung tin luôn được che. Chủ sở hữu và Quản trị viên có nút **Xem số**, **Xem nội dung** trên từng dòng. Mỗi lần xem đều ghi vào nhật ký, và tự ẩn lại sau 30 giây.

Lúc đầu chưa vai trò nào được mở, kể cả Chủ sở hữu. Bấm xem thì phần mềm báo "Vai trò của bạn chưa được mở quyền xem trường này. Quản trị viên mở ở Cài đặt → Bảo mật." Để mở:

1. Vào **Cài đặt** → **Bảo mật**, tab **Phân quyền FLS**.
2. Ở dòng `messaging_log · recipient_phone` (số điện thoại) hoặc `messaging_log · content_sent` (nội dung), đánh dấu vai trò được xem.
3. Bấm **Lưu quyền giải mã**.
