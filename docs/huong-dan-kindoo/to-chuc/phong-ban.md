---
sidebar_position: 1
---

# Phòng ban

**Ai dùng được:** Quản trị viên, Chủ sở hữu.

Sơ đồ phòng ban cho phần mềm biết ai thuộc phòng nào, phòng nào nằm dưới phòng nào. Vai trò đặt **Phòng mình** hay **Phòng mình và phòng con** sẽ dựa vào sơ đồ này để biết một người [thấy dữ liệu của ai](vai-tro.md#thấy-dữ-liệu-của-ai). Mỗi phòng còn ghi được vai trò thường dùng cho nhân viên và trưởng phòng, để điền sẵn khi thêm người. Vì vậy nên dựng sơ đồ phòng ban trước khi nhân viên bắt đầu nhập khách hàng.

**Mở ở:** **Cài đặt** → **Phòng ban**. Trang có tên **Sơ đồ tổ chức**.

![Sơ đồ tổ chức của một công ty có hai phòng và hai nhóm](../images/to-chuc/phong-ban-tong-quan.webp)

Đầu trang có ba ô số liệu:

| Ô | Ý nghĩa |
|---|---|
| **Tổng phòng ban** | Số phòng ban, kèm **Cấp tối đa** là số tầng sâu nhất của sơ đồ |
| **Đã có trưởng phòng** | Số phòng đã có trưởng phòng trên tổng số phòng |
| **Tổng nhân viên** | Số người đã được đưa vào phòng ban |

Có hai cách xem, chuyển bằng nút **Sơ đồ Cây** và **Thư mục**:

- **Sơ đồ Cây**: mỗi phòng là một thẻ. Dùng **Mở tất cả** / **Thu gọn** để mở hoặc gập các nhánh. Các nút bên cạnh để **Phóng to**, **Thu nhỏ**, **Vừa khung hình** (thu cả sơ đồ vào màn hình) và **Đặt lại 100%**.
- **Thư mục**: danh sách gọn theo cấp, hợp với công ty nhiều phòng.

![Cách xem Thư mục](../images/to-chuc/phong-ban-thu-muc.webp)

Trên mỗi thẻ phòng:

| Chỗ | Ý nghĩa |
|---|---|
| **Cấp N** | Tầng của phòng: phòng gốc là Cấp 1, phòng con của nó là Cấp 2, cứ thế |
| Dãy số cạnh **Cấp** (ví dụ `1.2`) | Mã số của phòng, ghép từ mã các phòng cha. Gõ mã này vào ô tìm kiếm để tìm phòng |
| **N nhánh con** | Số phòng con ngay dưới phòng này |
| Tên trưởng phòng, hoặc **Chưa bổ nhiệm** | Người quản lý phòng. Phòng có nhiều trưởng phòng thì thẻ chỉ hiện một tên |
| **trực tiếp** | Số người ở chính phòng này |
| **toàn nhánh** | Số người ở phòng này cộng mọi phòng con bên dưới |

Ví dụ: Phòng Kinh doanh có Lê Thị Hồng, hai nhóm con có 5 người, nên thẻ ghi **trực tiếp: 1**, **toàn nhánh: 6**.

## Tạo phòng ban gốc

**Ai làm:** Quản trị viên, Chủ sở hữu

Phòng ban gốc là phòng ở cấp cao nhất, ví dụ "Phòng Kinh doanh", "Phòng Marketing".

1. Bấm **Thêm phòng gốc**.
2. Nhập **Tên phòng ban**.
3. Bấm **Tạo**.

![Hộp Thêm phòng ban gốc](../images/to-chuc/phong-ban-them-goc.webp)

**Bạn sẽ thấy:** thông báo "Thêm phòng ban thành công!". Phòng mới hiện trên sơ đồ với nhãn **Cấp 1**, dòng trưởng phòng ghi **Chưa bổ nhiệm**.

> **Lưu ý:** tên phòng không được để trống và dài tối đa 255 ký tự. Tên sai thì phòng không được tạo, hộp vẫn mở để bạn sửa.

## Tạo phòng ban con

**Ai làm:** Quản trị viên, Chủ sở hữu

Phòng ban con nằm dưới một phòng khác, ví dụ "Nhóm Kinh doanh 1" thuộc "Phòng Kinh doanh".

1. Trên thẻ của phòng cha, bấm **Thêm phòng con**.
2. Nhập **Tên phòng ban**.
3. Bấm **Tạo**.

![Hộp Thêm phòng ban con](../images/to-chuc/phong-ban-them-con.webp)

**Bạn sẽ thấy:** phòng mới nằm dưới phòng cha, cấp tăng thêm 1. Thẻ phòng cha ghi thêm 1 **nhánh con**.

> **Lưu ý:** người ở phòng cha có vai trò đặt **Phòng mình và phòng con** thấy được dữ liệu của mọi phòng con. Hãy đặt mỗi nhóm dưới đúng phòng quản lý nó.

## Sửa phòng ban

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Trên thẻ phòng ban, bấm biểu tượng bút chì.
2. Nhập tên mới, hoặc đổi [vai trò gợi ý](#vai-trò-gợi-ý-của-phòng), rồi bấm **Lưu**.

![Hộp Sửa phòng ban](../images/to-chuc/phong-ban-doi-ten.webp)

**Bạn sẽ thấy:** thông báo "Đã lưu phòng ban.". Người, quyền và dữ liệu của phòng giữ nguyên.

## Vai trò gợi ý của phòng

**Ai làm:** Quản trị viên, Chủ sở hữu

Mỗi phòng ghi được hai vai trò thường dùng: **Vai trò của nhân viên** và **Vai trò của trưởng phòng**. Ví dụ phòng HR ghi "Nhân viên HR" và "Trưởng phòng HR". Từ đó, mỗi lần thêm, chuyển hay bổ nhiệm người ở phòng này, ô **Vai trò** được điền sẵn, bạn chỉ xem lại rồi lưu.

1. Trên thẻ phòng ban, bấm biểu tượng bút chì. Khi tạo phòng mới, hai ô này nằm ngay trong hộp tạo phòng.
2. Chọn vai trò ở từng ô. Chỉ chọn được vai trò công ty tự tạo.
3. Bấm **Lưu**.

Để trống thì phòng dùng gợi ý của phòng cha gần nhất; ô ghi rõ đang theo phòng nào.

> **Lưu ý:** đây chỉ là gợi ý để điền sẵn. Ghi hay đổi ở đây không cấp quyền cho ai và không đổi vai trò của người đang ở trong phòng.

## Đưa nhân viên vào phòng ban

**Ai làm:** Quản trị viên, Chủ sở hữu

Người được đưa vào phòng phải là thành viên của công ty trên KinDoo. Nếu chưa có, mời họ trước ở **Cài đặt** → **Nhân viên** → **Mời người dùng**.

1. Trên thẻ phòng ban, bấm **Quản lý**. Hộp **Quản lý nhân sự** mở ra.
2. Bấm ô **Chọn nhân viên để gán**, gõ tên để tìm, rồi chọn người cần đưa vào. Mỗi người có ghi **Đang ở:** tên phòng hiện tại, hoặc **Chưa phân phòng**.
3. Nhập **Chức danh / Vị trí**, ví dụ "Nhân viên kinh doanh". Có thể để trống.
4. Chọn **Vị trí trong phòng**: **Nhân viên** hoặc **Trưởng phòng**.
5. Xem ô **Vai trò**, đổi nếu cần. Ô này điền sẵn theo [vai trò gợi ý của phòng](#vai-trò-gợi-ý-của-phòng); phòng không có gợi ý thì điền vai trò người đó đang giữ. Người **Chưa gán vai trò** thì bạn phải chọn một vai trò mới gán được.
6. Bấm **Gán nhân viên**.

![Chọn nhân viên để gán vào phòng](../images/to-chuc/phong-ban-chon-nhan-vien.webp)

![Điền chức danh và vị trí trong phòng trước khi gán](../images/to-chuc/phong-ban-gan-nhan-vien.webp)

**Bạn sẽ thấy:** thông báo "Gán nhân sự thành công!". Người đó hiện trong **Danh sách thành viên hiện tại**. Chức danh hiện ở cột **Chức danh** của trang **Cài đặt** → **Nhân viên**.

![Danh sách thành viên của một nhóm](../images/to-chuc/phong-ban-thanh-vien.webp)

Vai trò mới thiếu quyền so với vai trò cũ thì dưới ô **Vai trò** có danh sách các quyền người đó **sẽ mất**. Đó là lời nhắc, bạn vẫn lưu được. Chủ sở hữu và Quản trị viên luôn giữ nguyên vai trò của mình.

> **Mẹo:** phòng đông người thì gõ tên vào ô tìm kiếm của **Danh sách thành viên hiện tại**. Gõ không dấu cũng được, ví dụ "binh" ra Võ Thị Bình.

> **Lưu ý:** mỗi người chỉ ở một phòng ban. Chọn người đang ở phòng khác thì sau khi bấm **Gán nhân viên**, hộp **Chuyển sang phòng ban khác** mở ra như khi [chuyển phòng](#chuyển-nhân-viên-sang-phòng-khác). Chức danh vừa nhập vẫn được giữ.

## Bổ nhiệm và hạ cấp trưởng phòng

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Mở **Quản lý** của phòng ban.
2. Ở dòng của người cần bổ nhiệm, bấm **Bổ nhiệm quản lý**.
3. Xem ô **Vai trò**, đổi nếu cần, ví dụ chọn "Trưởng phòng HR". Ô này điền sẵn vai trò gợi ý cho trưởng phòng của phòng đó; không có gợi ý thì điền vai trò người đó đang giữ.
4. Nhập **Lý do**, ví dụ "Lên trưởng nhóm từ tháng 12", rồi bấm **Bổ nhiệm**. Lý do được ghi vào [Nhật ký kiểm toán](nhat-ky-kiem-toan.md).

![Bổ nhiệm trưởng phòng](../images/to-chuc/phong-ban-bo-nhiem.webp)

**Bạn sẽ thấy:** thông báo "Cập nhật chức vụ thành công!". Cạnh tên người đó có nhãn **Trưởng phòng**, thẻ phòng ban hiện tên người đó.

Trong hộp bổ nhiệm, phần mềm liệt kê giúp bạn hai thứ nếu có: quyền người đó sẽ mất so với vai trò cũ, và quyền mà nhân viên phòng này đang có nhưng vai trò của trưởng phòng lại không có. Muốn trưởng phòng có đủ, tạo vai trò trưởng phòng [kế thừa vai trò của nhân viên](vai-tro.md#trưởng-phòng-làm-được-gì).

Nếu vai trò được chọn đang đặt **Của mình** ở module nào, hộp nhắc tên các module đó. Bạn vẫn bổ nhiệm được; muốn trưởng phòng thấy dữ liệu của phòng thì đổi [Thấy dữ liệu của](vai-tro.md#thấy-dữ-liệu-của-ai) ở vai trò ấy.

Chức trưởng phòng và vai trò được lưu cùng lúc. Bạn không được giao vai trò đó (ví dụ rộng hơn quyền của chính bạn) thì phần mềm báo lý do và không đổi gì cả.

Muốn bỏ chức trưởng phòng, bấm **Hạ cấp nhân sự** ở cùng dòng, xem ô **Vai trò** (điền sẵn vai trò gợi ý cho nhân viên), nhập **Lý do** rồi bấm **Hạ cấp**.

Gán một người với vị trí **Trưởng phòng** (ở mục [Đưa nhân viên vào phòng ban](#đưa-nhân-viên-vào-phòng-ban)) cũng hỏi lý do bổ nhiệm. Nếu người đó đang ở phòng khác, lý do nhập ở hộp **Chuyển sang phòng ban khác** được dùng luôn, không hỏi lại.

Chức trưởng phòng không tự mở thêm dữ liệu hay quyền: người đó thấy gì, làm được gì là theo vai trò vừa chọn. Đổi vai trò có hiệu lực sau vài giây, không cần đăng nhập lại.

> **Lưu ý:** một phòng có thể có nhiều trưởng phòng. Thẻ phòng ban chỉ hiện một tên, nhưng ai có nhãn **Trưởng phòng** trong danh sách đều là trưởng phòng.

## Cho một người phụ trách thêm phòng khác

**Ai làm:** Quản trị viên, Chủ sở hữu

Mỗi người chỉ ở một phòng. Khi trưởng phòng Kinh doanh phải lo cả phòng Marketing, cho người đó phụ trách thêm Marketing, không cần chuyển phòng hay tạo vai trò mới.

1. Mở **Quản lý** của phòng cần người phụ trách, ví dụ Phòng Marketing.
2. Ở mục **Người phụ trách thêm**, bấm **Thêm người phụ trách**.
3. Gõ tên để tìm rồi bấm vào người đó.
4. Nhập **Lý do**, ví dụ "Phụ trách thêm Marketing từ tháng 1", rồi bấm **Thêm người phụ trách**.

![Thêm người phụ trách một phòng](../images/to-chuc/phong-ban-phu-trach-them.webp)

**Bạn sẽ thấy:** thông báo "Đã thêm người phụ trách.", tên người đó hiện ở mục **Người phụ trách thêm**. Sau vài giây, module nào vai trò của họ đặt **Phòng mình** hoặc **Phòng mình và phòng con** thì họ thấy thêm dữ liệu của phòng này.

Người đó vẫn ở phòng cũ, giữ nguyên vai trò, không thành trưởng phòng và không tính vào số người của phòng này. Làm được việc gì vẫn là do vai trò.

Muốn thôi, bấm dấu x cạnh tên, nhập **Lý do**, rồi bấm **Thôi phụ trách**. Chuyển hẳn người đó vào phòng này thì phần phụ trách thêm tự bỏ.

> **Lưu ý:** vai trò đặt **Của mình** thì phụ trách thêm không cho thấy gì thêm. Kiểm tra ô [Thấy dữ liệu của](vai-tro.md#thấy-dữ-liệu-của-ai) của vai trò trước.

## Chuyển nhân viên sang phòng khác

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Mở **Quản lý** của phòng người đó đang ở.
2. Ở dòng của người đó, ô **Chuyển:**, chọn phòng mới.
3. Hộp **Chuyển sang phòng ban khác** mở ra, cho biết việc chuyển ảnh hưởng thế nào tới quyền của người đó (bảng dưới).
4. Xem ô **Vai trò** ở phòng mới, đổi nếu cần. Ô này điền sẵn vai trò gợi ý cho nhân viên của phòng mới.
5. Nhập **Lý do chuyển phòng ban** (bắt buộc).
6. Bấm **Xác nhận chuyển**. Phòng và vai trò được đổi cùng lúc.

![Xem lại ảnh hưởng trước khi chuyển phòng](../images/to-chuc/phong-ban-chuyen.webp)

| Dòng trong hộp | Nghĩa |
|---|---|
| "Người này thôi làm trưởng phòng ở phòng cũ." | Người đó đang là trưởng phòng ở phòng cũ; chuyển đi thì thôi chức. Muốn giữ hay bớt quyền, xem lại ô **Vai trò** |
| "Không ảnh hưởng tới quyền của người này." | Chuyển phòng không làm đổi quyền gì |

**Bạn sẽ thấy:** thông báo "Đã chuyển thành viên thành công". Người đó rời phòng cũ và hiện trong danh sách thành viên của phòng mới.

> **Lưu ý:** chuyển phòng không chuyển dữ liệu theo người. Khách, Lead và việc người đó đang phụ trách vẫn thuộc phòng cũ: người đó vẫn phụ trách, người xem được cả phòng cũ vẫn thấy, người xem phòng mới thì không. Muốn giao khách cho người của phòng mới, dùng [Chuyển người phụ trách](../khach-hang/khach-trung-va-chuyen-phu-trach.md#chuyển-người-phụ-trách).

## Xoá nhân viên khỏi phòng ban

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Mở **Quản lý** của phòng ban.
2. Ở dòng của người đó, bấm biểu tượng thùng rác (**Xóa khỏi phòng ban**).
3. Trong hộp **Xóa nhân sự khỏi phòng ban**, bấm **Xóa thành viên**.
4. Hộp **Xoá khỏi phòng ban** mở ra, cho biết ảnh hưởng tới quyền như khi [chuyển phòng](#chuyển-nhân-viên-sang-phòng-khác). Nhập **Lý do xoá khỏi phòng ban**, bấm **Xác nhận xoá**.

![Xác nhận xoá nhân viên khỏi phòng ban](../images/to-chuc/phong-ban-xoa-thanh-vien.webp)

**Bạn sẽ thấy:** người đó không còn trong danh sách của phòng. Họ vẫn dùng KinDoo bình thường, trang **Cài đặt** → **Nhân viên** ghi phòng ban của họ là **Chưa phân phòng**.

## Xoá phòng ban

**Ai làm:** Quản trị viên, Chủ sở hữu

1. Trên thẻ phòng ban, bấm biểu tượng thùng rác.
2. Trong hộp **Xác nhận xóa phòng ban**, bấm **Xóa phòng ban**.

![Xác nhận xoá phòng ban](../images/to-chuc/phong-ban-xoa.webp)

**Bạn sẽ thấy:** thông báo "Đã xóa phòng ban thành công!", phòng biến mất khỏi sơ đồ.

> **Lưu ý:** chỉ xoá được phòng ban **không còn phòng con, không còn thành viên, không còn người phụ trách thêm và không còn uỷ quyền tạm đang hiệu lực** ở phòng đó. Nếu không xoá được, phần mềm nói rõ lý do:

- "Không xoá được phòng ban còn phòng con hoặc thành viên. Hãy chuyển hoặc xoá họ trước."
- "Không xoá được phòng ban còn người phụ trách thêm hoặc uỷ quyền tạm. Hãy bỏ hoặc thu hồi trước.": mở **Quản lý** của phòng, bỏ hết [người phụ trách thêm](#cho-một-người-phụ-trách-thêm-phòng-khác); [thu hồi uỷ quyền](uy-quyen.md#kết-thúc-uỷ-quyền) của phòng đó rồi xoá lại.
- "Không xoá được phòng ban còn dữ liệu thuộc phòng (ví dụ khách hàng). Hãy chuyển dữ liệu sang phòng khác trước."

## Tìm phòng ban

Gõ vào ô **Tìm kiếm phòng ban, mã số, trưởng phòng...**. Có thể tìm theo tên phòng, tên trưởng phòng, hoặc mã số của phòng (dãy số cạnh nhãn **Cấp**). Phần mềm báo "Tìm thấy N phòng ban". ![Tìm phòng theo tên trưởng phòng](../images/to-chuc/phong-ban-tim.webp)

Phòng khớp có viền nổi bật, các phòng cha của nó vẫn hiện rõ để bạn thấy nó nằm đâu, các phòng khác mờ đi. Bấm **Xóa tìm kiếm** để hiện lại cả sơ đồ.

Ví dụ: gõ "Hải" ra Nhóm Kinh doanh 2, vì Đỗ Thanh Hải là trưởng phòng ở đó.

## Xem thêm

- [Vai trò và quyền](vai-tro.md): đặt mỗi vai trò làm được gì, trên dữ liệu của ai.
- [Uỷ quyền tạm](uy-quyen.md): trưởng phòng giao tạm việc quản lý khi vắng mặt.
- [Nhật ký kiểm toán](nhat-ky-kiem-toan.md): xem ai đã chuyển người, bổ nhiệm, cấp hay thu hồi quyền.
