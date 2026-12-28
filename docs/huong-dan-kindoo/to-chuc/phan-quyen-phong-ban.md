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

Trang có hai phần: **Phân quyền theo tổ chức** để cấp quyền mới, và **Quyền đã cấp** liệt kê mọi quyền đang áp dụng.

## Cấp quyền

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Chọn **Thành viên**: người nhận quyền.
2. Chọn **Vai trò**: quyết định người đó **được làm gì** (bảng dưới).
3. Chọn **Phòng ban áp dụng**: phòng làm mốc cho phạm vi.
4. Chọn **Phạm vi dữ liệu**: quyết định người đó **làm trên dữ liệu của ai** (bảng dưới).
5. Muốn quyền chỉ chạy trong một khoảng thời gian, chọn **Hiệu lực từ** và **Hiệu lực đến**. Để trống thì quyền có hiệu lực ngay và không hết hạn.
6. Nhập **Lý do**. Bắt buộc khi phạm vi là **Toàn công ty** hoặc khi có **Hiệu lực đến**.
7. Đọc câu tóm tắt phía trên nút **Cấp quyền**: người đó sẽ xem, sửa được dữ liệu nào, của phòng nào, đến khi nào. Câu ghi "Ngoại lệ này không mở thêm gì cho …" nghĩa là vai trò hoặc phạm vi đang chọn không cho thêm quyền nào; chọn lại trước khi cấp.
8. Bấm **Cấp quyền**. Nếu phạm vi là **Toàn công ty** hoặc có **Hiệu lực đến**, hộp **Xác nhận thay đổi quyền rủi ro cao** mở ra: đọc lại rồi bấm **Cấp quyền** lần nữa.

| Vai trò | Người nhận làm được gì trong phạm vi |
|---|---|
| **Trưởng phòng** | Làm như trưởng phòng trên dữ liệu trong phạm vi, ví dụ thấy khách của mọi người trong phạm vi |
| **Nhân viên** | Chỉ làm việc trên dữ liệu của chính mình, như nhân viên bình thường. Cấp vai trò này cho một phòng khác **không** làm người đó thấy thêm khách nào |
| Vai trò tự tạo | Các quyền có dấu **Theo phòng ban** trong [trang chỉnh vai trò](vai-tro.md#chỉnh-quyền-của-vai-trò), trên dữ liệu trong phạm vi |
| **Chủ sở hữu**, **Quản trị viên**, **Đối tác** | Không dùng để chia quyền theo phòng. Muốn ai đó làm quản trị viên thì đổi [vai trò hệ thống](nguoi-dung.md#vai-trò-hệ-thống) của họ |

| Phạm vi dữ liệu | Dữ liệu của ai |
|---|---|
| **Của mình** | Chỉ những gì người đó phụ trách |
| **Phòng ban được chọn** | Mọi người ở đúng phòng đã chọn, không gồm phòng con |
| **Phòng ban được chọn và các phòng con** | Phòng đã chọn và mọi phòng con bên dưới |
| **Danh sách phòng ban tự chọn** | Những phòng bạn chọn thêm ở ô **Các phòng ban được chọn** (chọn được nhiều phòng) |
| **Toàn công ty** | Cả công ty. Vẫn phải chọn một **Phòng ban áp dụng** mới bấm được **Cấp quyền** |

Ví dụ: cho Ngô Thu Trang (Phòng Marketing) xem khách của Phòng Kinh doanh trong 30 ngày:

- **Thành viên**: Ngô Thu Trang
- **Vai trò**: Trưởng phòng
- **Phòng ban áp dụng**: Phòng Kinh doanh
- **Phạm vi dữ liệu**: Phòng ban được chọn và các phòng con
- **Hiệu lực đến**: 30 ngày sau
- **Lý do**: "Lên chiến dịch cho khách của Phòng Kinh doanh"

![Cấp quyền cho Ngô Thu Trang trên Phòng Kinh doanh](../images/to-chuc/phan-quyen-cap.webp)

![Xác nhận quyền có thời hạn](../images/to-chuc/phan-quyen-xac-nhan.webp)

**Bạn sẽ thấy:** thông báo "Đã cấp quyền theo phòng ban thành công.". Quyền mới hiện đầu danh sách **Quyền đã cấp**. Ngô Thu Trang mở lại **Khách hàng** là thấy khách của cả Phòng Kinh doanh, không cần đăng nhập lại.

> **Lưu ý:** thiếu thành viên, vai trò hoặc phòng ban thì nút **Cấp quyền** không bấm được. Chọn **Danh sách phòng ban tự chọn** mà chưa chọn phòng nào thì phần mềm báo "Hãy chọn ít nhất một phòng ban cho phạm vi này.". **Hiệu lực đến** phải sau **Hiệu lực từ**.

## Xem quyền đã cấp

Mỗi dòng trong **Quyền đã cấp** ghi:

- Người nhận và vai trò, ví dụ "Ngô Thu Trang · Trưởng phòng".
- Phòng làm mốc và phạm vi, ví dụ "Phòng Kinh doanh · Phòng ban được chọn và các phòng con". Quyền toàn công ty ghi **Toàn công ty**.
- **Nguồn cấp**: quyền này từ đâu ra (bảng dưới).
- **Hiệu lực**: từ lúc nào tới lúc nào. **Ngay lập tức** và **Không hết hạn** là để trống khi cấp.
- **Mức rủi ro**: **Thông thường** (một phòng hoặc của mình), **Nâng cao** (có phòng con hoặc nhiều phòng), **Cao** (toàn tổ chức hoặc có thời hạn).
- Bên phải: nút **Thu hồi quyền** nếu quyền đang chạy, hoặc trạng thái **Đã thu hồi**, **Đã hết hạn**. Quyền của trưởng phòng và của Chủ sở hữu, Quản trị viên không có nút này mà có dòng chỉ sang trang cần sửa (xem [Thu hồi quyền](#thu-hồi-quyền)).

| Nguồn cấp | Nghĩa |
|---|---|
| **Cấp trực tiếp** | Quản trị viên cấp ở trang này |
| **Vị trí chính**, **Tương thích quản lý cũ** | Có được vì là trưởng phòng ở [trang Phòng ban](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng) |
| **Ủy quyền** | Trưởng phòng [uỷ quyền tạm](uy-quyen.md) cho người này |
| **Vai trò tenant** | Có được từ vai trò trong công ty, ví dụ Chủ sở hữu |

![Danh sách Quyền đã cấp](../images/to-chuc/phan-quyen-danh-sach.webp)

## Thu hồi quyền

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Ở dòng quyền cần bỏ, bấm **Thu hồi quyền**.
2. Trong hộp xác nhận, bấm **Thu hồi quyền**.

**Bạn sẽ thấy:** thông báo "Đã thu hồi quyền thành công". Dòng đó đổi sang **Đã thu hồi** và vẫn nằm trong danh sách để tra lại. Người đó mất quyền ngay.

> **Lưu ý:** quyền do hệ thống tự giữ không thu hồi được ở đây, để sơ đồ và quyền luôn khớp:
>
> - Quyền của trưởng phòng (**Vị trí chính**, **Tương thích quản lý cũ**): dòng ghi "Bỏ quyền này bằng Hạ cấp ở trang Phòng ban". Bấm vào để sang trang Phòng ban rồi [hạ cấp](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng).
> - Quyền theo vai trò (**Vai trò tenant**, **Khởi tạo hệ thống**), ví dụ của Chủ sở hữu: dòng ghi "Bỏ quyền này bằng cách đổi vai trò ở trang Đội ngũ" (trang [Nhân viên](nguoi-dung.md#sửa-thông-tin-nhân-viên)).
>
> Quyền **Ủy quyền** vẫn thu hồi được ở đây; người uỷ quyền cũng [thu hồi](uy-quyen.md#kết-thúc-uỷ-quyền) được ở trang của họ.

## Khi chuyển phòng người có quyền cấp riêng

Chuyển hoặc xoá một người khỏi phòng mà người đó có quyền **Cấp trực tiếp**, hộp **Chuyển sang phòng ban khác** liệt kê từng quyền để bạn chọn **Giữ lại** hoặc **Thu hồi quyền**. Xem [Chuyển nhân viên sang phòng khác](phong-ban.md#chuyển-nhân-viên-sang-phòng-khác).

Phòng còn quyền cấp riêng đang hiệu lực thì không xoá được phòng đó. Thu hồi các quyền đó trước.
