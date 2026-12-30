---
sidebar_position: 4
---

# Ngoại lệ theo phòng ban

**Ai dùng được:** Quản trị viên, Chủ sở hữu.

Bình thường, ai thấy dữ liệu của ai là do [vai trò](vai-tro.md) và [sơ đồ phòng ban](phong-ban.md) quyết định: nhân viên thấy việc của mình, trưởng phòng thấy việc của cả phòng và các phòng con. Trang này dùng khi cần cho một người quyền **ngoài phòng của họ**, ví dụ:

- Nhân viên Marketing cần xem khách của Phòng Kinh doanh để lên chiến dịch.
- Một người tạm phụ trách thêm một nhóm trong vài tuần.

**Mở ở:** **Cài đặt** → **Vai trò**, chọn tab **Ngoại lệ theo phòng ban**.

![Tab Ngoại lệ theo phòng ban](../images/to-chuc/phan-quyen-tong-quan.webp)

Trang có hai phần: **Cấp ngoại lệ**, và **Ngoại lệ đã cấp** liệt kê những gì đang áp dụng.

## Cấp ngoại lệ

**Ai làm:** Quản trị viên, Chủ sở hữu

1. **Cho ai**: chọn người nhận.
2. **Trên phòng nào**: chọn phòng có dữ liệu người đó cần. Bỏ tích **Gồm cả các phòng con** nếu chỉ cho đúng phòng đó.
3. **Được làm gì**: để **Chỉ xem** nếu người đó chỉ cần đọc (bảng dưới).
4. **Trong bao lâu**: **7 ngày**, **30 ngày**, **90 ngày**, **Đến một ngày** hoặc **Không hết hạn**. Hết hạn thì quyền tự mất.
5. Nhập **Lý do**.
6. Đọc câu tóm tắt phía trên nút: người đó sẽ xem, sửa được dữ liệu nào, của phòng nào, đến khi nào. Đúng ý thì bấm **Cấp ngoại lệ**.

| Được làm gì | Người nhận làm được gì ở phòng đó |
|---|---|
| **Chỉ xem** | Xem CRM, khách hàng, công việc, hội thoại của phòng, không sửa được |
| **Làm như trưởng phòng** | Xem và làm những việc trưởng phòng của phòng đó làm được |
| **Làm như vai trò …** | Các quyền có dấu **Theo phòng ban** của một vai trò do công ty tạo, xem [trang chỉnh vai trò](vai-tro.md#chỉnh-quyền-của-vai-trò) |

Cần cho một người quyền trên nhiều phòng không chung phòng cha thì cấp mỗi phòng một lần. Cần cho dùng dữ liệu cả công ty thì đổi [vai trò](nguoi-dung.md#vai-trò-hệ-thống) của người đó, không dùng ngoại lệ.

Ví dụ: cho Ngô Thu Trang (Phòng Marketing) xem khách của Phòng Kinh doanh trong 30 ngày:

- **Cho ai**: Ngô Thu Trang
- **Trên phòng nào**: Phòng Kinh doanh, **Gồm cả các phòng con**
- **Được làm gì**: Chỉ xem
- **Trong bao lâu**: 30 ngày
- **Lý do**: "Lên chiến dịch cho khách của Phòng Kinh doanh"

![Cấp ngoại lệ cho Ngô Thu Trang trên Phòng Kinh doanh](../images/to-chuc/phan-quyen-cap.webp)

**Bạn sẽ thấy:** thông báo "Đã cấp ngoại lệ.". Ngoại lệ mới hiện trong danh sách **Ngoại lệ đã cấp**. Ngô Thu Trang mở lại **Khách hàng** là thấy khách của cả Phòng Kinh doanh, không cần đăng nhập lại.

> **Lưu ý:**
>
> - Còn thiếu người, phòng, lý do hoặc ngày hết hạn thì nút **Cấp ngoại lệ** không bấm được.
> - Ngoại lệ chỉ có tác dụng ở module mà vai trò trong công ty của người đó đã dùng. Module nào không có tác dụng thì câu tóm tắt ghi rõ.
> - Lần đầu cấp **Chỉ xem**, phần mềm tạo vai trò **Chỉ xem** trong [danh sách vai trò](vai-tro.md). Đổi quyền của vai trò này thì mọi ngoại lệ **Chỉ xem** đổi theo.

## Xem ngoại lệ đã cấp

Mỗi dòng trong **Ngoại lệ đã cấp** ghi:

- Người nhận và quyền, ví dụ "Ngô Thu Trang · Chỉ xem".
- Phòng và thời hạn, ví dụ "Phòng Kinh doanh và các phòng con · đến 29 thg 1, 2027".
- Quyền từ đâu ra: **Ngoại lệ** kèm lý do, hoặc **Uỷ quyền tạm** khi trưởng phòng [uỷ quyền](uy-quyen.md) cho người này.
- Bên phải: nút **Thu hồi quyền** nếu đang chạy, hoặc **Đã thu hồi**, **Đã hết hạn**.

Tích **Hiện cả quyền có nhờ làm trưởng phòng hoặc nhờ vai trò** để xem thêm quyền của trưởng phòng, Chủ sở hữu, Quản trị viên.

![Danh sách Ngoại lệ đã cấp](../images/to-chuc/phan-quyen-danh-sach.webp)

## Thu hồi quyền

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Ở dòng quyền cần bỏ, bấm **Thu hồi quyền**.
2. Trong hộp xác nhận, bấm **Thu hồi quyền**.

**Bạn sẽ thấy:** thông báo "Đã thu hồi quyền thành công". Dòng đó đổi sang **Đã thu hồi** và vẫn nằm trong danh sách để tra lại. Người đó mất quyền ngay.

> **Lưu ý:** quyền có nhờ làm trưởng phòng hoặc nhờ vai trò không thu hồi được ở đây, để sơ đồ và quyền luôn khớp:
>
> - Quyền của **Trưởng phòng**: dòng ghi "Bỏ quyền này bằng Hạ cấp ở trang Phòng ban". Bấm vào để sang trang Phòng ban rồi [hạ cấp](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng).
> - Quyền từ **Vai trò trong công ty**, ví dụ của Chủ sở hữu: dòng ghi "Bỏ quyền này bằng cách đổi vai trò ở trang Đội ngũ" (trang [Nhân viên](nguoi-dung.md#sửa-thông-tin-nhân-viên)).
>
> Quyền **Uỷ quyền tạm** vẫn thu hồi được ở đây; người uỷ quyền cũng [thu hồi](uy-quyen.md#kết-thúc-uỷ-quyền) được ở trang của họ.

## Khi chuyển phòng người có quyền cấp riêng

Chuyển hoặc xoá một người khỏi phòng mà người đó có ngoại lệ, hộp **Chuyển sang phòng ban khác** liệt kê từng quyền để bạn chọn **Giữ lại** hoặc **Thu hồi quyền**. Xem [Chuyển nhân viên sang phòng khác](phong-ban.md#chuyển-nhân-viên-sang-phòng-khác).

Phòng còn quyền cấp riêng đang hiệu lực thì không xoá được phòng đó. Thu hồi các quyền đó trước.
