---
sidebar_position: 3
---

# Vai trò và quyền

**Ai dùng được:** Quản trị viên, Chủ sở hữu.

Vai trò trả lời hai câu hỏi: người giữ vai trò **được làm gì** (các công tắc quyền) và **làm trên dữ liệu của ai** (mục **Nâng cao: thấy dữ liệu của ai**). Mỗi người giữ đúng một vai trò trong công ty.

**Mở ở:** **Cài đặt** → **Vai trò**. Trang có tên **Vai trò & Quyền hạn**, gồm hai tab: **Danh sách vai trò** và [**Ngoại lệ theo phòng ban**](phan-quyen-phong-ban.md).

![Danh sách vai trò](../images/to-chuc/vai-tro-danh-sach.webp)

## Vai trò có sẵn

| Vai trò | Dùng cho | Sửa được không |
|---|---|---|
| **Chủ sở hữu** | Người đứng tên công ty, có mọi quyền | Không. Chỉ bấm **Xem** được |
| **Quản trị viên** | Người quản lý cài đặt, người dùng, phân quyền. Luôn thấy dữ liệu của cả công ty | Bật, tắt được quyền; không đổi được phạm vi |

Các vai trò còn lại do công ty bạn tự tạo theo công việc, ví dụ "Nhân viên sales", "Nhân viên marketing", "Nhân viên hr", rồi bật những quyền mỗi nhóm cần. Công ty chưa có vai trò nào thì đầu danh sách ghi **Công ty chưa tạo vai trò nào** kèm nút **Tạo vai trò**.

Người chưa được giao vai trò nào ghi **Chưa gán vai trò**: đăng nhập được nhưng chưa làm được gì.

> **Lưu ý:** công ty đã dùng KinDoo từ trước có sẵn vai trò **Nhân viên** trong danh sách. Đó là một vai trò như các vai trò công ty tự tạo: sửa quyền được, và xoá được khi không còn ai giữ.

## Trưởng phòng làm được gì

Trưởng phòng làm được đúng những việc mà **vai trò của họ** cho phép, như mọi người khác. Làm trưởng phòng chỉ mở rộng **dữ liệu**: ngoài phần của mình, họ thấy và sửa được dữ liệu của phòng mình và mọi phòng con. Quyền nào vai trò không có thì làm trưởng phòng cũng không có.

Vì vậy, phòng nào cần trưởng phòng làm nhiều việc hơn nhân viên thì tạo cho trưởng phòng một vai trò riêng. Ví dụ với phòng HR:

1. Tạo vai trò "Trưởng phòng HR", **Kế thừa từ** chọn "Nhân viên HR".
2. Bật thêm những quyền chỉ trưởng phòng HR mới có.
3. Ở phòng HR, chọn vai trò đó làm [vai trò gợi ý của trưởng phòng](phong-ban.md#vai-trò-gợi-ý-của-phòng), hoặc chọn khi [bổ nhiệm](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng).

> **Lưu ý:** công ty đã dùng KinDoo từ trước có sẵn vai trò **Trưởng phòng**, kế thừa **Nhân viên**. Các trưởng phòng đang làm việc đã được chuyển sang vai trò này và giữ những quyền họ đang có.

## Đọc danh sách vai trò

Mỗi dòng ghi số người đang giữ, số quyền và số module, vai trò cha (dòng **Kế thừa:**). Cột **Quyền** ghi từng module dạng "đã bật/tổng số"; bấm vào để xem tên các quyền, bấm **Xem thêm** để hiện các module còn lại.

Muốn biết vai trò nào làm được một việc, chọn việc đó ở ô **Mọi quyền** phía trên bảng, ví dụ **CRM · Lead – Giao Lead**. Bảng chỉ còn các vai trò có quyền đó, kể cả quyền nhận từ vai trò cha.

## Tạo vai trò

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Nhập **Mã vai trò**: chữ thường không dấu, nối bằng gạch dưới, ví dụ `sales_mien_nam`. Mã không đổi được về sau.
2. Nhập **Tên vai trò**, ví dụ "Sales miền Nam", và **Mô tả vai trò** nếu cần.
3. Chọn **Kế thừa từ** (bảng dưới).
4. Bấm **Tạo vai trò**. Nếu vai trò nhận quyền rủi ro cao, phần mềm [hỏi lý do](#quyền-rủi-ro-cao) trước khi tạo. Kế thừa một vai trò được **Xuất file** khách hàng cũng gặp bước này.

![Tạo vai trò kế thừa Nhân viên](../images/to-chuc/vai-tro-tao.webp)

| Kế thừa từ | Vai trò mới có |
|---|---|
| **Không có** | Chưa có quyền nào, bạn tự bật từng quyền |
| Một vai trò công ty đã tạo | Mọi quyền của vai trò đó. Bạn bật thêm được, không tắt bớt được. Sửa vai trò kia về sau thì vai trò mới đổi theo |

Muốn **nhiều quyền hơn** một vai trò đã có, chọn vai trò đó rồi bật thêm. Muốn **ít quyền hơn**, chọn **Không có** rồi chỉ bật những quyền cần. Chủ sở hữu và Quản trị viên không cho vai trò khác kế thừa nên không có trong danh sách.

Đổi hoặc bỏ sau khi tạo: mở vai trò, sửa ở ô [**Vai trò cha**](#vai-trò-cha).

**Bạn sẽ thấy:** thông báo "Đã tạo vai trò mới thành công!", vai trò mới hiện trong bảng.

## Chỉnh quyền của vai trò

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Ở dòng của vai trò, bấm biểu tượng bút chì (**Sửa**).
2. Bấm tên module để mở, ví dụ **CRM**. Mỗi quyền là một công tắc. Đưa chuột vào biểu tượng (i) để đọc quyền đó cho làm gì.
3. Bấm **Lưu**.

![Trang chỉnh quyền của một vai trò](../images/to-chuc/vai-tro-chinh-quyen.webp)

**Bạn sẽ thấy:** thông báo "Đã lưu quyền của vai trò." Người đang giữ vai trò nhận quyền mới sau vài giây, không cần đăng nhập lại. Quyền bị tắt thì nút tương ứng biến mất trên màn hình của họ. Module không bật quyền nào thì không hiện trong menu của họ.

Để về danh sách, bấm **Vai trò** trên dòng đường dẫn ở đầu trang hoặc mũi tên cạnh tên vai trò. Rời trang khi chưa lưu, phần mềm hỏi **Bỏ các thay đổi phân quyền?**.

Các dấu cạnh công tắc:

| Dấu | Nghĩa |
|---|---|
| **Đặc biệt** | Quyền ảnh hưởng lớn, mặc định tắt trong nhiều vai trò, ví dụ đánh dấu thắng, thua, chuyển người phụ trách |
| **từ …** | Quyền nhận từ vai trò cha, không tắt được ở đây |
| **Theo phòng ban** | Quyền này cũng có hiệu lực khi giao vai trò cho một người theo phòng ban ở tab [Ngoại lệ theo phòng ban](phan-quyen-phong-ban.md). Quyền không có dấu chỉ có hiệu lực qua vai trò trong công ty hoặc ngoại lệ cho cả công ty |
| Ổ khoá | Rộng hơn quyền của chính bạn, nên bạn không bật được |

## Thấy dữ liệu của ai

**Ai làm:** Quản trị viên, Chủ sở hữu

Vai trò mới chỉ thấy dữ liệu **Của mình**. Hầu hết vai trò để vậy là đủ, vì trưởng phòng đã thấy thêm dữ liệu của phòng nhờ được bổ nhiệm. Muốn đổi:

1. Kéo xuống cuối trang của vai trò. Mục **Nâng cao: thấy dữ liệu của ai** ghi sẵn giá trị đang dùng. Bấm để mở.
2. Ở **Áp dụng cho cả vai trò**, chọn một giá trị (bảng dưới). Lựa chọn này áp cho mọi module vai trò đang dùng.
3. Chỉ một module cần khác thì mở **Đặt riêng theo module** và chọn cho module đó.
4. Bấm **Lưu**.

| Lựa chọn | Nghĩa |
|---|---|
| **Của mình** | Chỉ những gì người đó phụ trách |
| **Phòng mình** | Của mọi người trong phòng của người đó, không gồm phòng con |
| **Toàn công ty** | Của tất cả mọi người |

![Đổi phạm vi dữ liệu của vai trò](../images/to-chuc/vai-tro-pham-vi.webp)

Phạm vi áp cho cả xem lẫn sửa, và đi theo phòng của người đó: chuyển người sang phòng khác thì phạm vi đổi theo. Module không lọc theo người, ví dụ **Sản phẩm**, không có ở **Đặt riêng theo module**. Khi các module đặt khác nhau, đầu mục ghi **Khác nhau theo module**.

> **Lưu ý:** riêng module **Khách hàng**, chọn **Toàn công ty** chưa đủ để thấy mọi khách. Phải bật thêm **Hồ sơ khách – Quản lý mọi khách**; không bật thì người đó chỉ thấy khách mình phụ trách.

Vai trò cũ có thể đang ghi **Phòng mình và phòng con**. Giá trị này vẫn có hiệu lực tới khi bạn đổi, nhưng không còn chọn mới được: muốn một người thấy cả phòng con, hãy bổ nhiệm họ làm trưởng phòng.

## Quyền rủi ro cao

Bật một quyền rủi ro cao, hoặc chọn **Toàn công ty**, thì khi lưu hộp **Xác nhận quyền rủi ro cao** mở ra và liệt kê những gì sắp mở. Nhập **Lý do** rồi bấm **Xác nhận và lưu**. Lý do được ghi vào [Nhật ký kiểm toán](nhat-ky-kiem-toan.md).

![Hộp Xác nhận quyền rủi ro cao](../images/to-chuc/vai-tro-rui-ro-cao.webp)

## Giao vai trò cho nhân viên

**Ai làm:** Quản trị viên, Chủ sở hữu

Chọn vai trò ngay khi [mời](nguoi-dung.md#mời-người-dùng) hoặc [tạo tài khoản](nguoi-dung.md#tạo-sẵn-tài-khoản-bằng-email-công-ty). Với người đã vào công ty, có ba cách, kết quả như nhau:

- **Từ trang vai trò:** mở vai trò, kéo xuống **Nhân viên giữ vai trò này**, bấm **Thêm nhân viên**, gõ tên, bấm vào người đó, rồi bấm **Chuyển**.
- **Từ trang Nhân viên:** [Sửa thông tin](nguoi-dung.md#sửa-thông-tin-nhân-viên) của người đó, đổi **Vai trò**.
- **Ở trang Phòng ban:** chọn ở ô **Vai trò** khi [đưa vào phòng](phong-ban.md#đưa-nhân-viên-vào-phòng-ban), [chuyển phòng](phong-ban.md#chuyển-nhân-viên-sang-phòng-khác), [bổ nhiệm hay hạ cấp](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng).

![Thêm nhân viên vào vai trò](../images/to-chuc/vai-tro-them-nguoi.webp)

**Bạn sẽ thấy:** thông báo "Đã đổi vai trò của …". Vì mỗi người chỉ giữ một vai trò, thêm vào đây là chuyển khỏi vai trò đang giữ.

Bấm **Bỏ khỏi vai trò** thì người đó thành **Chưa gán vai trò** và mất các quyền của vai trò này. Muốn họ làm việc tiếp, giao ngay vai trò khác.

> **Lưu ý:** bỏ vai trò của một trưởng phòng thì họ cũng không làm được gì nữa, dù vẫn là trưởng phòng. Muốn bỏ chức, [hạ cấp](phong-ban.md#bổ-nhiệm-và-hạ-cấp-trưởng-phòng) ở trang **Phòng ban**.

## Vai trò cha

Dùng khi một vai trò là "như vai trò kia, cộng thêm vài quyền". Ví dụ "Trưởng nhóm miền Nam" lấy mọi quyền của "Sales miền Nam" và thêm quyền giao Lead.

1. Khi tạo vai trò, chọn vai trò cha ở ô **Kế thừa từ**. Với vai trò đã có, mở vai trò đó rồi chọn ở ô **Vai trò cha**; thay đổi được lưu ngay.
2. Bật thêm các quyền riêng, bấm **Lưu**.

![Vai trò có vai trò cha](../images/to-chuc/vai-tro-cha.webp)

**Bạn sẽ thấy:** thông báo "Đã đổi vai trò cha.". Quyền của cha bật sẵn, bị khoá và ghi tên vai trò cho quyền đó: "từ Sales miền Nam", hoặc tên vai trò mà chính Sales miền Nam kế thừa quyền ấy.

- Vai trò con chỉ thêm được quyền, không bớt được quyền của cha.
- [Phạm vi dữ liệu](#thấy-dữ-liệu-của-ai) cũng theo vai trò cha. Muốn khác, chọn phạm vi khác cho cả vai trò hoặc cho từng module. Module chỉ có quyền nhận từ cha thì chọn **Theo vai trò cha** để quay lại như cũ.
- Sửa vai trò cha thì vai trò con đổi theo. Trước khi lưu, phần mềm báo áp cho bao nhiêu vai trò con và bao nhiêu người; bấm **Vẫn lưu** để tiếp tục.
- Đổi hoặc bỏ vai trò cha mà làm người đang giữ mất quyền, phần mềm liệt kê các quyền sẽ mất; bấm **Vẫn đổi** để tiếp tục.
- Chỉ vai trò công ty tự tạo làm được vai trò cha. Chuỗi cha con sâu tối đa 3 tầng.

![Sửa vai trò cha ảnh hưởng vai trò con](../images/to-chuc/vai-tro-anh-huong.webp)

## Xoá vai trò

**Ai làm:** Quản trị viên, Chủ sở hữu. Chỉ xoá được vai trò tự tạo.

Bấm biểu tượng thùng rác ở dòng của vai trò, rồi bấm **Xác nhận**.

**Bạn sẽ thấy:** thông báo "Đã xóa vai trò thành công!". Vai trò còn được dùng thì không xoá được:

| Thông báo | Cách làm |
|---|---|
| "Không xoá được: còn người đang giữ vai trò này. Đổi vai trò của họ trước." | Bấm **Bỏ khỏi vai trò** cho từng người, hoặc chuyển họ sang vai trò khác |
| "Không xoá được: vai trò này còn vai trò con …" | Mở vai trò con, đặt **Vai trò cha** về **Không có** |
| "Không xoá được: đang là vai trò gợi ý của … Đổi vai trò gợi ý của các phòng đó trước." | Mở [Sửa phòng ban](phong-ban.md#vai-trò-gợi-ý-của-phòng) của phòng đó, chọn vai trò khác hoặc để trống |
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
