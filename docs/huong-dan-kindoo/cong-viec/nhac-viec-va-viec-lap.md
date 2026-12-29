---
sidebar_position: 3
---

# Nhắc việc và việc lặp lại

**Ai dùng được:** mọi nhân viên của công ty có module Công việc.

## Đặt lời nhắc

**Ai làm:** người giao việc hoặc người phụ trách. Người phụ trách là người nhận thông báo.

1. Mở chi tiết việc, ở phần **Nhắc việc** bấm **Quản lý nhắc việc**.
2. Chọn **Loại nhắc**:
   - **Thời điểm cố định**: chọn ngày giờ ở **Thời điểm nhắc**.
   - **Theo hạn chót**: nhập **Số phút so với hạn chót**. Số âm là nhắc trước hạn, ví dụ `-60` là trước 1 giờ, `-1440` là trước 1 ngày.
3. Bấm **Thêm lịch nhắc**.

![Nhắc theo hạn chót](../images/cong-viec/nhac-theo-han.webp)

**Bạn sẽ thấy:** lời nhắc trong phần **Nhắc việc**, ghi giờ nhắc và **Theo hạn chót** hoặc **Cố định**. Tới giờ, người phụ trách có thông báo "Nhắc việc: hạn …".

![Các lời nhắc của một việc](../images/cong-viec/lich-nhac.webp)

- Mỗi việc có tối đa 5 lời nhắc.
- **Theo hạn chót** cần việc đã có hạn. Chưa có hạn thì phần mềm báo "Cần đặt hạn chót trước khi tạo nhắc việc tương đối."; đặt hạn trước, xem [Đổi hạn và mức ưu tiên](giao-viec.md#đổi-hạn-và-mức-ưu-tiên).
- Đổi hạn thì lời nhắc theo hạn tự dời.

### Dời hoặc xóa lời nhắc

| Muốn | Cách làm |
|---|---|
| Dời sang lúc khác | Bấm **Nhắc lại sau**, chọn **Thời điểm nhắc lại**, bấm **Lưu nhắc lại**. Hạn của việc không đổi |
| Bỏ lời nhắc | Bấm **Xóa lịch nhắc**, rồi **Xóa lịch** |

Việc quá hạn có thông báo riêng, không cần đặt lời nhắc.

## Việc lặp lại theo lịch

Dùng cho việc làm đều đặn: gửi báo cáo mỗi tuần, đối chiếu công nợ mỗi tháng. Bạn tạo một việc, đặt lịch lặp, phần mềm tự tạo việc mới cùng tiêu đề mỗi kỳ.

**Ai làm:** người giao việc.

1. Tạo việc đầu tiên như bình thường, rồi mở chi tiết việc đó.
2. Ở ô **Chuỗi công việc**, bấm **Tạo chuỗi công việc**.
3. Điền lịch:

| Ô | Cách điền |
|---|---|
| **Kiểu lặp** | **Hằng ngày**, **Hằng tuần** hoặc **Hằng tháng** |
| **Mỗi bao nhiêu kỳ** | `1` là mỗi kỳ. `2` với **Hằng tuần** là hai tuần một lần |
| **Ngày neo** | Ngày bắt đầu lịch lặp. Với **Hằng tuần**, việc lặp vào đúng thứ của ngày này; với **Hằng tháng**, đúng ngày này trong tháng |
| **Thời gian lặp** | Giờ tạo việc |
| **Múi giờ** | Để nguyên, trừ khi công việc theo giờ nước khác |
| **Khi kỳ trước còn mở** | **Vẫn tạo công việc**, hoặc **Bỏ qua kỳ này** nếu việc kỳ trước chưa xong |

4. Ở **Mẫu công việc**, **Tiêu đề công việc** và **Người phụ trách** lấy sẵn từ việc đầu tiên. Đổi nếu các việc sau cần khác.
5. Bấm **Tạo chuỗi**.

![Hộp Tạo chuỗi công việc](../images/cong-viec/tao-chuoi.webp)

**Bạn sẽ thấy:** ô **Chuỗi công việc** ghi **ĐANG HOẠT ĐỘNG**, lịch lặp và **Kỳ tiếp theo**.

![Chuỗi đang hoạt động](../images/cong-viec/chuoi.webp)

**Ngày neo** đã qua thì phần mềm không tạo bù việc cho các kỳ cũ; việc đầu tiên được tạo ở kỳ sắp tới. Lặp hằng tháng mà tháng đó không có ngày đã chọn (ví dụ ngày 31) thì dùng ngày cuối tháng.

### Xem, sửa, hủy chuỗi

- **Lịch sử các kỳ** cho biết kỳ nào **ĐÃ TẠO** việc, kỳ nào **BỎ QUA — CÒN VIỆC MỞ**. Bấm **Mở công việc** để xem việc của kỳ đó.
- **Chỉnh sửa chuỗi**: đổi lịch rồi bấm **Lưu thay đổi**. Chỉ các kỳ sau đổi theo.
- **Hủy chuỗi** → **Xác nhận hủy chuỗi**: phần mềm ngừng tạo việc mới. Các việc đã tạo vẫn còn.

Chuỗi tự dừng khi người làm hoặc người tạo chuỗi không còn trong công ty.
