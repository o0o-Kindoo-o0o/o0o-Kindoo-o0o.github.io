---
sidebar_position: 3
---

# Soạn và gửi chiến dịch

Chiến dịch là một lần gửi cùng một nội dung cho nhiều số. Gửi cho một khách đang chăm sóc thì gửi ngay ở Lead hoặc Opportunity, xem [Gửi tin trong CRM](../crm/viec-va-hoat-dong.md#gửi-tin).

**Mở ở:** **Gửi tin** → **Soạn chiến dịch**.

**Ai làm:** Chủ sở hữu, Quản trị viên, và người có vai trò được bật quyền gửi chiến dịch (ví dụ vai trò "Marketing" công ty tự tạo và bật các quyền của module gửi tin). Người chưa có quyền không thấy mục này trong menu.

Trước khi soạn, công ty cần có [tài khoản gửi](cau-hinh-va-mau-tin.md#thêm-tài-khoản-gửi). Gửi ZNS cần thêm [mẫu tin đã lấy về](cau-hinh-va-mau-tin.md#lấy-mẫu-tin).

## Chọn người nhận

Đặt **Tên chiến dịch**, rồi chọn một trong ba nguồn:

| Nguồn | Cách làm |
|---|---|
| **Nhập thủ công** | Gõ hoặc dán các số, cách nhau bằng dấu phẩy hoặc xuống dòng |
| **Tải lên Excel** | Chọn file `.xlsx`, `.xls`, `.csv`; kiểm tra cột số điện thoại và cột ngày sinh |
| **Nhóm liên hệ** | Đánh dấu một hoặc nhiều [nhóm](danh-ba.md) |

**Bạn sẽ thấy:** số người **Hợp lệ**, **Trùng lặp** và **Không hợp lệ**. Phần mềm chỉ gửi cho số hợp lệ, mỗi số một tin.

![Người nhận từ file Excel](../images/gui-tin/excel.webp)

Danh sách nhập tay hoặc từ file có thể lưu lại để dùng lần sau: nhập tên ở **Lưu các người nhận này thành nhóm liên hệ**, bấm **Lưu nhóm liên hệ**.

## Soạn SMS

1. Ở **Kênh gửi tin nhắn**, chọn **SMS Brandname**.
2. Chọn **Tài khoản kết nối** và **Loại dịch vụ** (để **Tự chọn theo mục đích tin** nếu không chắc).
3. Gõ **Nội dung tin nhắn**, hoặc chọn một mẫu SMS đã duyệt. Dùng mẫu thì không sửa được nội dung.
4. Muốn mỗi khách thấy tên hoặc mã đơn của mình, bấm nút ở **Chèn tham số biến**, ví dụ **+ho_ten**. Biến lấy từ các cột của file hoặc các trường của nhóm.

![Soạn SMS](../images/gui-tin/soan-sms.webp)

Góc phải ô nội dung ghi số ký tự và số tin. Tin dài, hoặc có dấu tiếng Việt, được tính thành nhiều tin và tốn nhiều tiền hơn. Khung **Xem trước thực tế** cho thấy tin trên điện thoại.

## Soạn ZNS

1. Ở **Kênh gửi tin nhắn**, chọn **ZBS Template**, chọn tài khoản.
2. Chọn mẫu ở **Mẫu tin nhắn ZNS**. Chưa thấy mẫu thì bấm **Lấy template**.
3. Ở **Ánh xạ tham số mẫu tin**, điền mọi biến: chọn một cột của file, hoặc nhập một giá trị dùng chung cho tất cả.

![Điền biến của mẫu ZNS](../images/gui-tin/dien-bien.webp)

Khung **Xem trước thực tế** cho thấy mẫu trên điện thoại, kèm các giá trị vừa điền.

## Chọn lúc gửi

| Chọn | Tin đi lúc nào |
|---|---|
| **Gửi ngay** | Ngay sau khi xác nhận |
| **Gửi sau** | Đúng ngày giờ bạn chọn, phải ở tương lai. Chọn xong bấm **OK** |
| **Chăm sóc sinh nhật** | Đúng sinh nhật từng người, lúc 08:00. Người nhận cần có ngày sinh, trong danh bạ hoặc trong file tải lên |

![Hẹn giờ gửi](../images/gui-tin/hen-gio.webp)

## Nội dung và người nhận theo nhà mạng

- **Định tuyến nội dung theo nhà mạng**: đánh dấu để soạn nội dung riêng cho thuê bao Viettel, Mobifone, Vinaphone. Nhà mạng để trống thì dùng nội dung chung.
- **Bộ lọc nhà mạng**: chọn nhà mạng thì chỉ gửi cho thuê bao của các mạng đó. Không chọn gì là gửi tất cả.

## Gửi SMS thay khi ZNS không tới

Khách không dùng Zalo thì ZNS không tới. Đánh dấu **Định tuyến gửi bù dự phòng** để gửi SMS thay cho tin ZNS thất bại. Chỉ dùng được cho tin giao dịch, chăm sóc khách, và cần tài khoản SMS của Abenla.

1. **Chính sách ZNS chưa rõ**: giữ **Chờ đối soát, không gửi SMS** để không ai nhận hai tin.
2. Chọn **Tài khoản SMS Abenla**, **ServiceTypeId** và nhập **Brandname**.
3. Nhập nội dung SMS.

**Bạn sẽ thấy:** dòng "Đủ cấu hình để xét fallback." Còn thiếu thì dòng đó ghi "Bị chặn:" kèm lý do, ví dụ "Chưa chọn tài khoản Abenla SMS".

## Kiểm tra và gửi

1. Xem **Ước tính chi phí** ở bên phải: số người, số tin, chi phí và số dư. Đây là số ước tính; số tiền thật do nhà cung cấp tính.
2. Bấm **Gửi chiến dịch**.
3. Đọc lại hộp **Xác nhận gửi chiến dịch**: kênh, brandname, số người nhận, lịch gửi, chi phí.
4. Bấm **Xác nhận & Gửi**. Gửi rồi thì không thu lại được.

![Xác nhận gửi](../images/gui-tin/xac-nhan.webp)

**Bạn sẽ thấy:** "Chiến dịch đã gửi thành công". Chiến dịch hiện ở [Tổng quan](theo-doi.md).

| Phần mềm báo | Cách làm |
|---|---|
| "Vui lòng chọn hoặc tải lên danh sách người nhận hợp lệ." | Kiểm tra lại số điện thoại; chọn nhóm thì nhóm phải có người |
| "Vui lòng chọn thời gian gửi ở tương lai." | Chọn ngày giờ ở **Gửi sau**, rồi bấm **OK** |
| "Không có người nhận nào để gửi…" | Bộ lọc nhà mạng đã loại hết người nhận: chọn thêm nhà mạng |
| "Vui lòng nhập nội dung tin nhắn SMS." | Gõ nội dung hoặc chọn mẫu |
| "Vui lòng chọn mẫu tin nhắn ZNS." | Chọn một mẫu đã duyệt |
| "Không tải được bản xem trước từ Zalo…" | Chọn lại mẫu. Vẫn báo thì mẫu có thể đã bị gỡ ở Zalo: kiểm tra trên trang quản lý mẫu của Zalo |
| "Vui lòng mapping đầy đủ các biến của template" | Điền mọi biến ở **Ánh xạ tham số mẫu tin** |
| "Số dư không đủ" | Nạp thêm tiền ở nhà cung cấp hoặc bớt người nhận. Nút **Xác nhận & Gửi** không bấm được khi thiếu tiền |

Bấm **Xóa chiến dịch** để xoá trắng những gì đang soạn. Nút này không xoá chiến dịch đã gửi.
