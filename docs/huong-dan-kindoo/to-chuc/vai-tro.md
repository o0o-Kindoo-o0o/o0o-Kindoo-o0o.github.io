---
sidebar_position: 3
---

# Vai trò và quyền

**Ai dùng được:** Quản trị viên, Chủ sở hữu.

Vai trò trả lời hai câu hỏi cho từng module: người giữ vai trò **được làm gì** (các công tắc quyền) và **làm trên dữ liệu của ai** (ô **Thấy dữ liệu của**). Mỗi người giữ đúng một vai trò trong công ty.

**Mở ở:** **Cài đặt** → **Vai trò**. Trang có tên **Vai trò & Quyền hạn**, gồm hai tab: **Danh sách vai trò** và [**Ngoại lệ theo phòng ban**](phan-quyen-phong-ban.md).

![Danh sách vai trò](../images/to-chuc/vai-tro-danh-sach.webp)

## Vai trò có sẵn

| Vai trò | Dùng cho | Sửa được không |
|---|---|---|
| **Chủ sở hữu** | Người đứng tên công ty, có mọi quyền | Không. Chỉ bấm **Xem** được |
| **Quản trị viên** | Người quản lý cài đặt, người dùng, phân quyền. Luôn thấy dữ liệu của cả công ty | Bật, tắt được quyền; không đổi được phạm vi |
| **Trưởng phòng** | Quyền của người được [bổ nhiệm trưởng phòng](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng). Không giao trực tiếp cho ai ở đây | Bật, tắt được quyền; phạm vi luôn là phòng được bổ nhiệm và phòng con |
| **Nhân viên** | Vai trò mặc định của người mới | Có |
| **Đối tác** | Người ngoài công ty gửi Lead qua cổng đối tác | Không |

Công ty nhỏ dùng các vai trò có sẵn là đủ. Tạo thêm vai trò khi một nhóm người cần quyền khác **Nhân viên**, ví dụ chỉ được xem khách, hoặc không được đánh dấu thua.

## Đọc danh sách vai trò

Mỗi dòng ghi số người đang giữ, số quyền và số module, vai trò cha (dòng **Kế thừa:**). Cột **Quyền** ghi từng module dạng "đã bật/tổng số"; bấm vào để xem tên các quyền, bấm **Xem thêm** để hiện các module còn lại.

Muốn biết vai trò nào làm được một việc, chọn việc đó ở ô **Mọi quyền** phía trên bảng, ví dụ **CRM · Lead – Giao Lead**. Bảng chỉ còn các vai trò có quyền đó, kể cả quyền nhận từ vai trò cha.

## Tạo vai trò

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Nhập **Mã vai trò**: chữ thường không dấu, nối bằng gạch dưới, ví dụ `sales_mien_nam`. Mã không đổi được về sau.
2. Nhập **Tên vai trò**, ví dụ "Sales miền Nam", và **Mô tả vai trò** nếu cần.
3. Chọn **Bắt đầu từ** (bảng dưới).
4. Bấm **Tạo vai trò**. Nếu vai trò có quyền rủi ro cao, phần mềm [hỏi lý do](#quyền-rủi-ro-cao) trước khi tạo.

![Tạo vai trò từ mẫu Sales](../images/to-chuc/vai-tro-tao.webp)

| Bắt đầu từ | Vai trò mới có |
|---|---|
| **Trống** | Chưa có quyền nào, bạn tự bật |
| **Vai trò mẫu** | Bộ quyền soạn sẵn theo nghề (bảng dưới) |
| **Vai trò có sẵn** | Bản sao quyền và phạm vi của một vai trò khác. Sửa vai trò gốc về sau không đổi bản sao |

| Vai trò mẫu | Làm được gì |
|---|---|
| **Sales** | Làm việc với Lead, cơ hội, khách, công việc, hội thoại của mình; đánh dấu thắng, thua; xem sản phẩm |
| **Telesale** | Gọi điện và làm việc với Lead, khách, công việc của mình |
| **Chăm sóc khách hàng** | Trả lời hội thoại, gọi điện, cập nhật khách và công việc của mình; xem Lead |
| **Trưởng nhóm Sales** | Như Sales nhưng cho cả phòng mình và phòng con; giao Lead, chuyển người phụ trách khách |
| **Marketing** | Quản lý quảng cáo, gửi tin, nguồn Lead; xem Lead của cả công ty và khách mình phụ trách. Muốn thấy khách của cả công ty thì bật thêm **Quản lý mọi khách** |
| **Kế toán** | Xem cơ hội, sản phẩm của cả công ty và khách mình phụ trách; đánh dấu thắng, thua; không tạo Lead. Muốn thấy khách của cả công ty thì bật thêm **Quản lý mọi khách** |
| **Chỉ xem** | Chỉ xem dữ liệu của mình và xem sản phẩm |

**Bạn sẽ thấy:** thông báo "Đã tạo vai trò mới thành công!", vai trò mới hiện trong bảng.

## Chỉnh quyền của vai trò

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Ở dòng của vai trò, bấm biểu tượng bút chì (**Sửa**).
2. Bấm tên module để mở, ví dụ **CRM**. Mỗi quyền là một công tắc. Đưa chuột vào biểu tượng (i) để đọc quyền đó cho làm gì.
3. Chọn **Thấy dữ liệu của** ở đầu module (bảng dưới). Module không lọc theo người, ví dụ **Sản phẩm**, không có ô này.
4. Bấm **Lưu**.

![Trang chỉnh quyền của một vai trò](../images/to-chuc/vai-tro-chinh-quyen.webp)

| Thấy dữ liệu của | Nghĩa |
|---|---|
| **Của mình** | Chỉ những gì người đó phụ trách |
| **Phòng mình** | Của mọi người trong phòng của người đó, không gồm phòng con |
| **Phòng mình và phòng con** | Phòng của người đó và mọi phòng bên dưới |
| **Toàn công ty** | Của tất cả mọi người |

Phạm vi áp cho cả xem lẫn sửa, và đi theo phòng của người đó: chuyển người sang phòng khác thì phạm vi đổi theo.

> **Lưu ý:** riêng module **Khách hàng**, chọn **Toàn công ty** chưa đủ để thấy mọi khách. Phải bật thêm **Hồ sơ khách – Quản lý mọi khách**; không bật thì người đó chỉ thấy khách mình phụ trách.

![Đổi phạm vi của module Khách hàng](../images/to-chuc/vai-tro-pham-vi.webp)

**Bạn sẽ thấy:** thông báo "Đã lưu quyền của vai trò." Người đang giữ vai trò nhận quyền mới sau vài giây, không cần đăng nhập lại. Quyền bị tắt thì nút tương ứng biến mất trên màn hình của họ. Module không bật quyền nào thì không hiện trong menu của họ.

Rời trang khi chưa lưu, phần mềm hỏi **Bỏ các thay đổi phân quyền?**.

Các dấu cạnh công tắc:

| Dấu | Nghĩa |
|---|---|
| **Đặc biệt** | Quyền ảnh hưởng lớn, mặc định tắt trong nhiều vai trò, ví dụ đánh dấu thắng, thua, chuyển người phụ trách |
| **từ …** | Quyền nhận từ vai trò cha, không tắt được ở đây |
| **Theo phòng ban** | Quyền này cũng có hiệu lực khi giao vai trò cho một người theo phòng ban ở tab [Ngoại lệ theo phòng ban](phan-quyen-phong-ban.md). Quyền không có dấu chỉ có hiệu lực qua vai trò trong công ty hoặc ngoại lệ cho cả công ty |
| Ổ khoá | Rộng hơn quyền của chính bạn, nên bạn không bật được |

## Quyền rủi ro cao

Bật một quyền rủi ro cao, hoặc chọn **Toàn công ty**, thì khi lưu hộp **Xác nhận quyền rủi ro cao** mở ra và liệt kê những gì sắp mở. Nhập **Lý do** rồi bấm **Xác nhận và lưu**. Lý do được ghi vào [Nhật ký kiểm toán](nhat-ky-kiem-toan.md).

![Hộp Xác nhận quyền rủi ro cao](../images/to-chuc/vai-tro-rui-ro-cao.webp)

## Giao vai trò cho nhân viên

**Ai làm:** Quản trị viên, Chủ sở hữu

Có hai cách, kết quả như nhau:

- **Từ trang vai trò:** mở vai trò, kéo xuống **Nhân viên giữ vai trò này**, bấm **Thêm nhân viên**, gõ tên, bấm vào người đó, rồi bấm **Chuyển**.
- **Từ trang Nhân viên:** [Sửa thông tin](nguoi-dung.md#sửa-thông-tin-nhân-viên) của người đó, đổi **Vai trò hệ thống**.

![Thêm nhân viên vào vai trò](../images/to-chuc/vai-tro-them-nguoi.webp)

**Bạn sẽ thấy:** thông báo "Đã đổi vai trò của …". Vì mỗi người chỉ giữ một vai trò, thêm vào đây là chuyển khỏi vai trò đang giữ.

Bấm **Bỏ khỏi vai trò** thì người đó về lại vai trò **Nhân viên**.

> **Lưu ý:** lời mời chỉ chọn được **Nhân viên**, **Quản trị viên**, **Chủ sở hữu**. Người được mời vào rồi mới giao vai trò tự tạo.

> **Lưu ý:** trưởng phòng có thêm quyền của vai trò **Trưởng phòng** ngoài vai trò đang giữ. Đổi họ sang vai trò ít quyền hơn thì họ vẫn thấy các module của trưởng phòng; muốn bỏ phải [hạ cấp](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng) ở trang **Phòng ban**.

## Vai trò cha

Dùng khi một vai trò là "như vai trò kia, cộng thêm vài quyền". Ví dụ "Trưởng nhóm miền Nam" lấy mọi quyền của "Sales miền Nam" và thêm quyền giao Lead.

1. Mở vai trò con, ở ô **Vai trò cha** chọn vai trò cha. Thay đổi được lưu ngay.
2. Bật thêm các quyền riêng, bấm **Lưu**.

![Vai trò có vai trò cha](../images/to-chuc/vai-tro-cha.webp)

**Bạn sẽ thấy:** thông báo "Đã đổi vai trò cha.". Quyền của cha bật sẵn, bị khoá và ghi "từ Sales miền Nam".

- Vai trò con chỉ thêm được quyền, không bớt được quyền của cha.
- Sửa vai trò cha thì vai trò con đổi theo. Trước khi lưu, phần mềm báo áp cho bao nhiêu vai trò con và bao nhiêu người; bấm **Vẫn lưu** để tiếp tục.
- Đổi hoặc bỏ vai trò cha mà làm người đang giữ mất quyền, phần mềm liệt kê các quyền sẽ mất; bấm **Vẫn đổi** để tiếp tục.
- Vai trò có sẵn trừ **Nhân viên** không làm vai trò cha được. Chuỗi cha con sâu tối đa 3 tầng.

![Sửa vai trò cha ảnh hưởng vai trò con](../images/to-chuc/vai-tro-anh-huong.webp)

## Xoá vai trò

**Ai làm:** Quản trị viên, Chủ sở hữu. Chỉ xoá được vai trò tự tạo.

Bấm biểu tượng thùng rác ở dòng của vai trò, rồi bấm **Xác nhận**.

**Bạn sẽ thấy:** thông báo "Đã xóa vai trò thành công!". Vai trò còn được dùng thì không xoá được:

| Thông báo | Cách làm |
|---|---|
| "Không xoá được: còn người đang giữ vai trò này. Đổi vai trò của họ trước." | Bấm **Bỏ khỏi vai trò** cho từng người, hoặc chuyển họ sang vai trò khác |
| "Không xoá được: vai trò này còn vai trò con …" | Mở vai trò con, đặt **Vai trò cha** về **Không có** |
| "Không xoá được: còn phân công theo phòng ban đang dùng vai trò này. Thu hồi phân công trước." | [Thu hồi](phan-quyen-phong-ban.md#thu-hồi-quyền) ở tab **Ngoại lệ theo phòng ban** |

## Xem quyền của một người

Dùng khi ai đó hỏi "sao tôi không làm được việc này?". Một người có thể có quyền từ vai trò, từ việc làm trưởng phòng, từ ngoại lệ hoặc từ uỷ quyền; công cụ này nói rõ từ đâu.

1. Ở cuối trang **Vai trò**, bấm **Xem quyền của một người**.
2. Chọn **Người cần xem**, **Module**, **Việc cần làm**.
3. Với việc phụ thuộc người phụ trách, chọn thêm **Bản ghi của** và **Phòng của bản ghi**.
4. Bấm **Xem quyền**.

![Vì sao một người không giao được Lead](../images/to-chuc/vai-tro-xem-quyen.webp)

**Bạn sẽ thấy:** **Làm được** hoặc **Không làm được**, kèm một câu lý do, ví dụ "Nhờ bổ nhiệm trưởng phòng Nhóm Kinh doanh 1." hoặc "Vai trò Sales miền Nam chưa có quyền này ở CRM (quyền thuộc nhóm Quản lý)." Gặp câu thứ hai, muốn cho người đó làm thì bật quyền ấy trong vai trò của họ.

## Những việc phần mềm không cho làm

- Không ai sửa được quyền của vai trò mà chính mình đang giữ, hay đổi vai trò của chính mình.
- Bạn không cấp được quyền rộng hơn quyền của chính bạn.
- Chỉ Chủ sở hữu giao và bỏ được vai trò **Chủ sở hữu**.
