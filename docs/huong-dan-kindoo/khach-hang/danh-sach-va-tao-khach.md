---
sidebar_position: 1
---

# Danh sách và tạo khách hàng

**Ai dùng được:** mọi nhân viên có quyền dùng phần Khách hàng.

Mỗi khách hàng có một hồ sơ (Contact), là cá nhân hoặc doanh nghiệp, và một **người phụ trách** chăm sóc lâu dài. Phần mềm tự kiểm tra trùng: một số điện thoại, email hay MST chỉ thuộc về một hồ sơ.

**Mở ở:** **Khách hàng** → **Tổng quan**.

![Danh sách khách hàng của một trưởng phòng](../images/khach-hang/danh-sach.webp)

## Bạn thấy những khách nào

Danh sách chỉ có khách bạn được phép xem:

| Bạn là | Bạn thấy |
|---|---|
| Nhân viên | Khách do chính bạn phụ trách, và khách có Lead hoặc Opportunity đang mở do bạn xử lý |
| Trưởng phòng, hoặc người có vai trò đặt Khách hàng là **Phòng mình và phòng con** kèm quyền **Xem của cấp dưới** | Khách của mọi người trong phòng bạn, các phòng con bên dưới và phòng bạn phụ trách thêm, cùng khách **chưa có người phụ trách** do người trong các phòng đó tạo, hoặc đang có Lead chờ chia ở đó |
| Người có vai trò đặt Khách hàng là **Phòng mình**, kèm quyền **Xem của cấp dưới** | Như trên, nhưng không gồm các phòng con |
| Người có vai trò đặt Khách hàng là **Toàn công ty** | Tất cả khách của công ty, kể cả khách chưa có người phụ trách |
| Quản trị viên, Chủ sở hữu | Tất cả khách của công ty |

Trưởng phòng thấy như trên khi vai trò của họ đặt như vậy; vai trò để **Của mình** thì trưởng phòng chỉ thấy khách của mình. Xem [Trưởng phòng làm được gì](../to-chuc/vai-tro.md#trưởng-phòng-làm-được-gì).

Ví dụ với sơ đồ phòng ban ở [Phòng ban](../to-chuc/phong-ban.md): Nguyễn Văn An chỉ thấy khách của An. Phạm Minh Tuấn (trưởng Nhóm Kinh doanh 1) thấy khách của An và Võ Thị Bình. Lê Thị Hồng (trưởng Phòng Kinh doanh) thấy khách của cả hai nhóm. Nếu Tuấn giao cho An một Lead của khách do Bình phụ trách, An thấy thêm khách đó cho tới khi Lead hoặc Opportunity đóng.

Mỗi dòng có tên, **Loại**, **Số điện thoại** và **Email** (đã che một phần, danh sách không có nút **Hiện**), **Người phụ trách**, **Tương tác gần nhất**, **Ngày tạo**. Mỗi trang 25 khách; trên máy tính, đổi ở ô **Số dòng mỗi trang** dưới bảng thành 50 hoặc 100. Đổi số dòng thì danh sách về trang 1.

- Khách mới tạo có nhãn **Chưa xác nhận**. Nhãn này mất khi khách có Opportunity trong CRM.
- Cột **Người phụ trách** ghi **Chưa có người phụ trách** khi khách chưa giao cho ai, **Người dùng không còn** khi người phụ trách đã rời công ty.

Các nút trên đầu trang tuỳ theo quyền của bạn:

| Nút | Ai thấy |
|---|---|
| **Tạo Contact**, **Nhập file** | Mọi nhân viên |
| **Xuất file** | Quản trị viên và người được ghi tên ở **Người được xuất file**, xem [Xuất file](cai-dat-bao-ve-du-lieu.md#xuất-file-danh-sách-khách-hàng) |
| **Chuyển tất cả khách của một người** | Trưởng phòng, quản trị viên, xem [Chuyển người phụ trách](khach-trung-va-chuyen-phu-trach.md#chuyển-người-phụ-trách) |
| **Bàn giao khách**, **Hồ sơ trùng chờ duyệt**, **Yêu cầu chuyển phụ trách** | Mọi người. Nút có số khi có việc đang chờ bạn, xem [Khách trùng và chuyển người phụ trách](khach-trung-va-chuyen-phu-trach.md) |

## Tìm và lọc khách

- Gõ vào ô **Tìm kiếm khách hàng...**: tìm theo tên (gõ đúng dấu, không phân biệt hoa thường), số điện thoại, email hoặc MST. Gõ một phần cũng ra, ví dụ `990002`, `minh.nguyen` hay `031234`. Số điện thoại gõ kiểu nào cũng được (`0909 990 002`, `+84 909 990 002`).
- Ô **Ngành**: chỉ khách của một ngành, hoặc **Chưa có ngành** để tìm khách cần bổ sung. Danh sách ngành do quản trị viên đặt, xem [Ngành khách hàng](cai-dat-nganh.md).
- Ô sắp xếp: **Mới tạo** hoặc **Tương tác gần nhất**.
- **Chỉ khách đã xác nhận**: chỉ giữ khách đã có giao dịch trong CRM. Chưa có khách nào như vậy thì trang báo "Chưa có khách hàng chính thức".
- **Chưa có người phụ trách** (trưởng phòng, quản trị viên và người có vai trò đặt **Toàn công ty**): khách chưa giao cho ai, ví dụ khách nhập từ file mà để trống cột người phụ trách. Trưởng phòng chỉ thấy khách do người trong phòng mình tạo, hoặc khách đang có Lead chờ chia trong phòng mình; hai nhóm còn lại thấy tất cả.
- **Khách đã ẩn**: chỉ khách đang ẩn mà bạn được xem. Bình thường khách đã ẩn không có trong danh sách và tổng số; gõ tên hoặc số vào ô tìm kiếm thì vẫn ra, kèm nhãn **Đã ẩn**.

Bộ lọc nằm trên đường dẫn của trang: gửi đường dẫn cho đồng nghiệp thì họ thấy đúng bộ lọc đó, trong phạm vi khách họ được xem.

![Tìm khách theo tên](../images/khach-hang/tim-kiem.webp)

> **Lưu ý:** gõ tên không dấu ("nguyen van minh") sẽ không ra. Không tìm thấy thì phần mềm báo "Không tìm thấy khách hàng phù hợp", kể cả khi số đó thuộc khách của người khác. Phần mềm không cho biết số đó đã có trong hệ thống hay chưa.

Bấm một khách để mở hồ sơ trong khung bên phải, danh sách phía sau giữ nguyên trang và bộ lọc. Đóng khung hoặc bấm nút quay lại của trình duyệt để về danh sách. Bấm **Mở trang đầy đủ** nếu muốn xem cả trang. Đường dẫn lúc khung đang mở gửi cho đồng nghiệp được. Xem [Hồ sơ khách hàng](ho-so-khach.md).

## Thao tác nhanh trên một dòng

Bấm nút **…** ở cuối dòng để làm việc với khách đó mà không cần mở hồ sơ. Menu chỉ có những việc bạn được làm, giống như trong hồ sơ:

| Mục | Ai thấy |
|---|---|
| **Sửa thông tin**, **Đổi loại**, **Ẩn khỏi danh sách** (hoặc **Hiện lại**) | Người phụ trách, trưởng phòng, quản trị viên |
| **Thêm định danh** | Người có quyền thêm số điện thoại, email, MST |
| **Gán người phụ trách** | Trưởng phòng, quản trị viên, khi khách chưa có người phụ trách |
| **Chuyển người phụ trách** | Trưởng phòng, quản trị viên, khi khách đã có người phụ trách |

![Menu thao tác nhanh trên một dòng](../images/khach-hang/thao-tac-nhanh.webp)

Làm xong thì dòng đó cập nhật ngay, danh sách giữ nguyên trang và bộ lọc. Dòng không có nút **…** nghĩa là bạn chỉ được xem khách đó.

## Ẩn nhiều khách khỏi danh sách

**Ai làm:** người phụ trách, trưởng phòng, quản trị viên.

1. Đánh dấu các khách cần ẩn.
2. Bấm **Ẩn khỏi danh sách**.
3. Bấm **Ẩn khỏi danh sách** trong hộp xác nhận.

![Hỏi lại trước khi ẩn khách](../images/khach-hang/an-khach.webp)

**Bạn sẽ thấy:** thông báo, ví dụ "Đã ẩn 18 khách", kèm "Bỏ qua 2 khách bạn không được ẩn" khi trong đó có khách bạn chỉ được xem.

> **Lưu ý:** ẩn có hiệu lực với cả công ty. Hiện lại từng khách ở hồ sơ của họ, xem [Ẩn khách khỏi danh sách](ho-so-khach.md#ẩn-khách-khỏi-danh-sách).

## Tạo khách hàng

**Ai làm:** mọi nhân viên. Người tạo trở thành người phụ trách.

1. Bấm **Tạo Contact**.
2. Nhập **Tên khách hàng**, chọn **Loại**: **Cá nhân** hoặc **Doanh nghiệp**.
3. Nhập ít nhất một trong **Số điện thoại**, **Email**, **MST**.
4. Muốn ghi thêm ngành, địa chỉ, ngày sinh, giới tính, ghi chú: bấm **Thêm địa chỉ và thông tin khác**. Có thể bổ sung sau trong hồ sơ.
5. Bấm **Lưu**.

![Hộp Tạo Contact](../images/khach-hang/tao-khach.webp)

**Bạn sẽ thấy:** thông báo "Đã tạo khách hàng." có nút **Xem**, danh sách được làm mới. Bấm **Xem** để mở hồ sơ: **Người phụ trách** là tên bạn, nhãn **Chưa xác nhận**.

Phần mềm chỉ kiểm tra lúc bấm **Lưu**. Các lỗi thường gặp:

| Thông báo | Nghĩa |
|---|---|
| "Cần nhập tên" | Để trống **Tên khách hàng** |
| "Cần ít nhất một số điện thoại, email hoặc MST" | Chưa nhập định danh nào |
| "Không đúng định dạng" (dưới ô) | Số điện thoại, email hoặc MST viết sai |
| "Thông tin này đang bị chặn" (dưới ô) | Quản trị viên đã [chặn giá trị này](cai-dat-bao-ve-du-lieu.md#chặn-số-điện-thoại-email-mst) |
| "Đã có hồ sơ…" (dưới ô) | Khách đã có hồ sơ, xem phần dưới |

## Khi khách đã có hồ sơ

Nếu số điện thoại, email hoặc MST đã thuộc một hồ sơ khác:

- Dưới ô bị trùng hiện "Đã có hồ sơ, đã có người phụ trách" (hoặc "Đã có hồ sơ, chưa có người phụ trách" khi hồ sơ đó chưa giao cho ai). Khi hồ sơ đó có người phụ trách, kèm nút **Bàn giao cho người phụ trách**.
- Bạn được xem hồ sơ đó thì có nút **Mở hồ sơ đã có**. Bấm để làm việc luôn trên hồ sơ này.
- Bạn không được xem hồ sơ đó thì cuối hộp hiện "Khách này đã có hồ sơ, bạn không tạo mới được. Hãy liên hệ người phụ trách hoặc Manager." Bạn không thấy hồ sơ cũ là của ai.
- Hồ sơ mới không được tạo.

![Phần mềm báo khách đã có người phụ trách](../images/khach-hang/trung-bao-trung.webp)

Bấm **Bàn giao cho người phụ trách** để chuyển thông tin khách vừa gặp cho người đang phụ trách. Xem [Khách trùng và chuyển người phụ trách](khach-trung-va-chuyen-phu-trach.md).

### Khách là người khác, chỉ dùng chung số

Ví dụ hai anh em dùng chung số máy bàn: số đã thuộc hồ sơ của anh, nhưng người bạn gặp là em, có email riêng.

1. Trong hộp đang báo trùng, xoá số dùng chung ở ô **Số điện thoại**.
2. Nhập số điện thoại hoặc email riêng của người này.
3. Bấm **Lưu**.

**Bạn sẽ thấy:** "Đã tạo khách hàng." Bạn là người phụ trách hồ sơ mới. Số dùng chung vẫn ở hồ sơ cũ. Không cần trưởng phòng duyệt.

## Nhập khách từ file

**Ai làm:** mọi nhân viên.

1. Bấm **Nhập file**.
2. Bấm **Tải file mẫu**, điền khách vào file. Các cột: `ten`, `so_dien_thoai`, `email`, `nguoi_phu_trach_email`. File chỉ nhập được tên, số điện thoại, email; MST, ngành, địa chỉ bổ sung sau trong hồ sơ.
3. Bấm **Chọn file**, chọn file CSV hoặc Excel (tối đa 1.000 dòng). Phần mềm báo "N dòng sẵn sàng nhập."
4. Bấm **Nhập N dòng**.

![Hộp Nhập khách hàng từ file](../images/khach-hang/nhap-file.webp)

**Bạn sẽ thấy:** một dòng tổng kết, ví dụ "1 dòng đã tạo, 1 dòng bị chặn, 2 dòng lỗi.", và bảng kết quả từng dòng kèm lý do. Nút **Huỷ** đổi thành **Đóng**.

![Kết quả nhập file](../images/khach-hang/nhap-file-ket-qua.webp)

| Kết quả | Lý do |
|---|---|
| **Đã tạo** | — |
| **Bị chặn** | "Số điện thoại hoặc email đã thuộc một khách khác."; "Số điện thoại hoặc email đang bị chặn." |
| **Lỗi** | "Số điện thoại hoặc email không hợp lệ."; "Dòng có nhiều số điện thoại hoặc email hơn giới hạn của một khách."; "Không tìm thấy người phụ trách có email này."; "Email người phụ trách khớp nhiều người."; "Bạn không được giao khách cho người phụ trách này."; "Định danh đang được xử lý ở nơi khác. Hãy nhập lại dòng này sau." |

File không nhập được thì phần mềm báo ngay sau khi chọn file, không dòng nào được tạo:

- "File thiếu cột: …": file không theo mẫu.
- "File không có dòng khách nào.", "File Excel không có trang tính nào."
- "File quá 1.000 dòng, hãy tách file."
- "File phải là CSV hoặc Excel (.xlsx).", "Không đọc được file. Hãy kiểm tra lại định dạng."

> **Lưu ý:**
> - Cột `nguoi_phu_trach_email` ghi email đăng nhập của người phụ trách. Nhân viên chỉ ghi được email của chính mình. Trưởng phòng ghi được email của người trong phòng mình.
> - Để trống cột này thì khách thành **chưa có người phụ trách**: người nhập không thấy khách trong danh sách của mình, chỉ trưởng phòng của người nhập và quản trị viên thấy (bật **Chưa có người phụ trách**). Trưởng phòng [gán người phụ trách](khach-trung-va-chuyen-phu-trach.md#gán-người-phụ-trách-cho-khách-chưa-có-ai) sau.
