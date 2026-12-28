---
sidebar_position: 1
---

# Lead

**Ai dùng được:** mọi nhân viên có quyền dùng CRM.

Lead là một nhu cầu mua hàng của khách mà bạn cần liên hệ và đánh giá. Khi khách thật sự muốn mua, bạn chuyển Lead thành Opportunity (cơ hội bán) để theo đuổi tới khi thắng hoặc thua, xem [Opportunity và Pipeline](opportunity-va-pipeline.md).

**Mở ở:** **CRM** → **Tổng quan**. Trang có tên **Lead Inbox**.

![Lead Inbox của nhân viên](../images/crm/lead-inbox.webp)

## Menu CRM

| Mục menu | Có gì | Ai thấy |
|---|---|---|
| **Tổng quan** | Lead Inbox: các Lead đang chờ xử lý | Mọi nhân viên |
| **Lead cũ** | Thay cho **Tổng quan** khi công ty đã tắt **Dùng Lead** mà còn Lead mở, xem [Bán hàng không dùng Lead](cai-dat-crm.md#bán-hàng-không-dùng-lead) | Nhân viên còn thấy Lead mở |
| **Pipeline** | Các Opportunity đang theo đuổi, xem [Opportunity và Pipeline](opportunity-va-pipeline.md) | Mọi nhân viên |
| **Báo cáo CRM** | Số liệu Lead, Opportunity, thắng, thua | Mọi nhân viên; mỗi người chỉ thấy số liệu của hồ sơ mình được xem |
| **Đội bán hàng** | Tình hình nhận Lead và chỉ tiêu của từng đội, xem [Đội bán hàng](doi-ban-hang.md) | Mọi nhân viên; mỗi người chỉ thấy đội mình tham gia hoặc quản lý |
| **Cài đặt** | Cấu hình CRM, xem [Cài đặt CRM](cai-dat-crm.md) | Quản trị viên, chủ sở hữu |

## Lead Inbox

### Các tab

| Tab | Có gì |
|---|---|
| **Của tôi** | Lead đang mở giao cho bạn |
| **Của đội** | Lead đang mở của người trong phòng bạn quản lý, hoặc trong đội bạn làm trưởng đội. Chỉ trưởng phòng, trưởng đội và quản trị viên có tab này |
| **Chưa giao** | Lead vào tự động mà chưa có ai nhận, xem [Nhận Lead tự động](nhan-lead-tu-dong.md) |
| **Đã loại** | Lead đã bị loại |

Số cạnh tên tab là số Lead trong tab. Lead đã chuyển thành cơ hội không còn ở Lead Inbox: tìm nó ở [Pipeline](opportunity-va-pipeline.md).

### Đọc một dòng

| Cột | Nghĩa |
|---|---|
| **Khách hàng** | Tên khách và mã Lead dạng `L-000001`. Bạn không được xem khách đó thì tên hiện là "Khách hàng" |
| **Ưu tiên** | Từ 0 tới 3 sao |
| **Tag** | Các Tag gắn trên Lead |
| **Nhóm nhu cầu** | Khách cần nhóm sản phẩm nào; mặc định **Chung** |
| **Nguồn** | Lead đến từ đâu (form, hệ thống khác) và chiến dịch, nếu có |
| **Người được giao** | Người đang giữ Lead. Nhãn **Liên hệ trước …**: chưa ai liên hệ khách, kèm hạn. **Chưa giao**: chưa có ai (dòng tô vàng) |
| **Trạng thái** | **Đang mở**, **Đã loại**; kèm nhãn **Gấp**, **Không hợp lệ** và nhãn việc (**Quá hạn**, **Hôm nay**, **Chưa có việc**) |
| **Giá trị dự kiến** | Số tiền nhân viên ước tính, "—" khi chưa nhập |
| **Hoạt động gần nhất** | Lần cuối có việc gì xảy ra trên Lead, ví dụ "35 phút trước" |

Nhãn **Gấp**: Lead đã chuyển qua nhiều người mà không ai liên hệ khách kịp, nên chuyển lên trưởng phòng. Nhãn **Không hợp lệ**: Lead bị loại với lý do như **Spam**, **Sai thông tin**.

Bấm tên khách để mở Lead. Danh sách dài thì bấm **Tải thêm Lead** ở cuối để xem tiếp.

### Tìm và lọc

- Ô **Tìm theo mã, tên, SĐT hoặc email của khách**: gõ mã Lead (`L-000006`), một phần tên khách, số điện thoại hoặc email.
- Nút **Có việc quá hạn**, **Gấp**: bấm để chỉ xem Lead có đặc điểm đó, bấm lần nữa để bỏ.
- Ô **Mọi mức**: chỉ xem Lead từ 1, 2 hoặc 3 sao.
- Nút **Tag**: chọn một hay nhiều Tag. Chọn từ hai Tag trở lên thì chọn thêm **Có một trong các Tag** hoặc **Có tất cả các Tag**.
- Nút **Ngành**: chọn một hay nhiều ngành của khách, hoặc **Chưa có ngành**. Lead của khách mà bạn không mở được hồ sơ nằm ở **Chưa có ngành**.
- Ô **Mọi nhóm nhu cầu**: chỉ xem một nhóm nhu cầu.

**Bạn sẽ thấy:** không Lead nào khớp thì trang báo "Không có Lead phù hợp." và "Thử từ khoá khác hoặc bỏ bộ lọc." Tab chưa có Lead nào thì báo "Chưa có Lead nào."

### Lưu bộ lọc hay dùng

1. Chọn các bộ lọc như mục trên.
2. Bấm **Yêu thích** → **Lưu bộ lọc hiện tại**.
3. Nhập **Tên bộ lọc**. Muốn mỗi lần mở trang là có sẵn bộ lọc này thì đánh dấu **Mở trang với bộ lọc này**.
4. Bấm **Lưu**.

![Lưu bộ lọc yêu thích](../images/crm/yeu-thich.webp)

**Bạn sẽ thấy:** bộ lọc có tên trong danh sách **Yêu thích**. Lần sau bấm **Yêu thích** rồi bấm tên bộ lọc để dùng lại. Bộ lọc mở sẵn có dấu sao.

- Bấm ngôi sao cạnh tên để đặt bộ lọc khác làm bộ lọc mở sẵn.
- Bấm thùng rác để xoá bộ lọc. Phần mềm xoá ngay, không hỏi lại, và đóng danh sách.

> **Lưu ý:** bộ lọc yêu thích là của riêng bạn, người khác không thấy. Bộ lọc lưu ô tìm, nhóm nhu cầu, số sao, Tag và ngành; không lưu tab và các nút **Có việc quá hạn**, **Gấp**.

## Tạo Lead

**Ai làm:** mọi nhân viên. Lead bạn tạo được giao cho chính bạn.

1. Bấm **Tạo Lead**.
2. Cho biết khách là ai, theo một trong hai cách:
   - Khách đã có hồ sơ: gõ tên, số điện thoại hoặc email vào **Tìm khách đã có**, rồi bấm vào khách trong danh sách. Danh sách chỉ có khách bạn được xem. Chọn nhầm thì bấm **Bỏ chọn**.
   - Khách mới: nhập **Số điện thoại** hoặc **Email** (ít nhất một). Nếu số hoặc email đã có hồ sơ thì phần mềm tự nhận ra; chưa có thì phần mềm tạo hồ sơ mới.
3. Chọn **Ngành** của khách nếu biết (không bắt buộc). Ngành được lưu vào hồ sơ khách, xem [Ngành của khách](#ngành-của-khách).
4. Chọn **Nhóm nhu cầu** (mặc định **Chung**).
5. Chọn **Lý do**: **Gặp trực tiếp**, **Khách được giới thiệu** hoặc **Khác**.
6. Chọn **Nguồn khách**: **Marketing**, **Sales tự tìm** hoặc **Khác**. Công ty dùng module Chiến dịch thì khi chọn **Marketing**, chọn thêm **Chiến dịch** đã đưa khách tới.
7. Ghi thêm vào **Ghi chú** nếu cần, rồi bấm **Tạo**. Nút **Tạo** chỉ bấm được khi đã chọn khách hoặc nhập số điện thoại hay email, và có **Lý do** và **Nguồn khách**.

![Hộp Tạo Lead](../images/crm/tao-lead.webp)

**Bạn sẽ thấy:** trang Lead mở ra với mã dạng `L-000001`, **Người được giao** là bạn.

Ví dụ: Nguyễn Văn An tạo Lead cho số 0909 990 002, Lý do **Khách được giới thiệu**, Nguồn khách **Sales tự tìm**. Lead mở ra với khách Nguyễn Văn Minh, vì số này đã có trong hồ sơ của An.

### Ngành của khách

Ô **Ngành** tuỳ theo khách bạn chọn:

- Khách mới: ngành bạn chọn được lưu vào hồ sơ mới.
- Khách đã có ngành: hộp hiện ngành đó, không đổi được ở đây. Muốn đổi thì [sửa hồ sơ khách](../khach-hang/ho-so-khach.md#sửa-thông-tin-khách).
- Khách chưa có ngành: chọn được nếu bạn sửa được hồ sơ khách. Không sửa được thì ô bị khoá, kèm câu "Khách này chưa có ngành. Người phụ trách khách mới điền được."; Lead vẫn tạo được.

Bạn nhập số điện thoại hoặc email của một khách đã có hồ sơ thì ngành có thể không được lưu. Khi đó Lead vẫn được tạo và phần mềm báo "Đã tạo, nhưng ngành chưa được lưu vào hồ sơ khách."

Trang Lead và trang Opportunity có dòng **Ngành**, luôn là ngành hiện tại trên hồ sơ khách. Bấm **Theo hồ sơ khách** để mở hồ sơ.

### Khi không tạo được

Hộp báo ngay trong hộp:

| Phần mềm báo | Nghĩa và cách làm |
|---|---|
| "Khách đã có hồ sơ đang mở cùng nhóm. Hãy làm tiếp trên hồ sơ đó, hoặc chọn tạo Deal riêng." | Mỗi khách chỉ có một Lead hoặc Opportunity đang mở trong một nhóm nhu cầu. Hãy làm tiếp trên hồ sơ đang có. Trưởng phòng đánh dấu được ô **Tạo Deal riêng cùng nhóm (ngoại lệ, cần lý do)** để vẫn tạo |
| "Bạn không có quyền tạo Deal riêng cùng nhóm. Hãy nhờ Manager." | Bạn đã đánh dấu ô trên nhưng không có quyền đó. Nhờ trưởng phòng tạo |
| "Không chọn được "Sales tự tìm": khách đã đến từ Marketing ngày … (…). Hãy chọn Marketing hoặc Khác." | Khách vừa đến qua một chiến dịch Marketing, nên Lead được tính cho Marketing. Chọn lại **Nguồn khách** |
| "Cần chọn một Category." | Công ty bắt buộc chọn nhóm nhu cầu theo danh mục sản phẩm. Chọn lại **Nhóm nhu cầu** |
| "Không xác định được khách từ số điện thoại hoặc email này." | Số điện thoại hoặc email không dùng được, ví dụ đang bị chặn. Kiểm tra lại giá trị đã nhập |
| "Không dùng được khách này: hồ sơ đã gộp hoặc bạn không còn quyền xem. Hãy chọn lại." | Hồ sơ khách vừa thay đổi sau khi bạn chọn. Bấm **Bỏ chọn** rồi tìm lại |

> **Lưu ý:** chọn **Sales tự tìm** cho khách vừa đến từ Marketing mà phần mềm tự đổi nguồn, bạn thấy thông báo "Nguồn đã được lấy theo Marketing: khách đến ngày … (…)." Lead vẫn được tạo.

Trên [Pipeline](opportunity-va-pipeline.md#thêm-nhanh-vào-một-bước) còn có cách tạo nhanh, đưa thẳng khách vào một bước bán hàng.

## Làm việc trên một Lead

Bấm vào một dòng ở Lead Inbox để mở Lead.

![Trang chi tiết Lead](../images/crm/lead.webp)

- Bên trái: các nút thao tác, thanh tiến trình và thông tin của Lead.
- Bên phải: **Việc cần làm**, **Khai hoạt động** và **Dòng thời gian**, xem [Việc cần làm và hoạt động](viec-va-hoat-dong.md).

Thanh **Tiến trình Lead** cho biết Lead đang ở đâu: **Mới** (chưa giao ai) → **Đã giao** → **Đã liên hệ** (đã gọi, nhắn hoặc khai liên hệ khách) → **Đã chuyển đổi**. Thanh này chỉ để xem, không bấm được.

Mở thẳng một Lead bạn không được xem, trang báo "Không tìm thấy Lead hoặc bạn không có quyền xem."

### Bắt đầu xử lý Lead

**Ai làm:** người được giao Lead.

Được giao là bạn giữ Lead ngay, không có bước bấm nhận. Hãy liên hệ khách: gọi hoặc nhắn từ trang Lead, hoặc đánh dấu xong việc **Liên hệ khách** kèm kết quả.

**Bạn sẽ thấy:** thanh tiến trình sang **Đã liên hệ**.

Lead được chia tự động phải liên hệ khách trước hạn, xem [Nhận Lead tự động](nhan-lead-tu-dong.md#liên-hệ-khách-trước-hạn).

### Sửa thông tin Lead

**Ai làm:** người được giao Lead, trưởng phòng của người đó.

Các ô ở cột trái sửa được ngay trên trang:

| Ô | Cách sửa |
|---|---|
| **Giá trị dự kiến do Sales nhập** | Gõ số tiền bạn ước tính khách sẽ mua |
| **Ưu tiên** | Bấm sao thứ 1, 2 hoặc 3. Bấm lại đúng mức đang chọn để bỏ hết sao |
| **Tag** | Bấm **Thêm Tag**, tìm và chọn Tag. Chưa có Tag cần dùng thì gõ tên rồi bấm **Tạo Tag cá nhân "…"**. Bấm × trên Tag để gỡ |
| **Mốc đã đạt** | Chọn hoặc gõ tên mốc (mốc chưa có tên thì gõ mã, ví dụ `nda_signed`), bấm **Đánh dấu mốc**. Bấm × để bỏ |
| **Sản phẩm** (tab dưới) | Gõ vào **Tìm sản phẩm**, bấm sản phẩm để thêm. Bấm × để gỡ |

Sửa xong, thanh **Có thay đổi chưa lưu** hiện ở cuối trang. Bấm **Lưu** để lưu, hoặc **Bỏ thay đổi** để trở lại như cũ. Khi còn thay đổi chưa lưu, các nút thao tác phía trên bị khoá và ghi "Lưu hoặc bỏ thay đổi trước".

![Thanh lưu thay đổi](../images/crm/luu-thay-doi.webp)

**Bạn sẽ thấy:** thanh lưu biến mất, giá trị mới giữ nguyên khi tải lại trang. **Dòng thời gian** ghi lại thay đổi, ví dụ **Đổi mức ưu tiên** "Ưu tiên 0 → 2 sao".

Rời trang khi chưa lưu, phần mềm hỏi "Có thay đổi chưa lưu": chọn **Ở lại**, **Bỏ thay đổi và đi tiếp** hoặc **Lưu rồi đi tiếp**.

Thêm một sản phẩm thuộc nhóm nhu cầu khác, phần mềm báo "Sản phẩm này thuộc nhóm nhu cầu khác. Hãy tách thành Lead mới." Xem [Tách nhu cầu](#tách-nhu-cầu).

Các ô **Nguồn**, **Nguồn khách**, **Chiến dịch**, **Kênh** cho biết Lead đến từ đâu, phần mềm tự ghi. Nhãn cạnh nguồn cho biết mức tin cậy (**Đã xác minh**, **Theo cấu hình nguồn**, **Tự khai**) và khách mới hay quay lại (**Khách mới**, **Khách quay lại**). Trưởng phòng sửa được nguồn, xem [Sửa nguồn khách](quan-ly-doi.md#sửa-nguồn-khách). **Tỉnh/thành** lấy theo hồ sơ khách: bấm vào hồ sơ khách để sửa.

### Lịch sử thay đổi

Tab **Lịch sử** ở trang Lead và trang Opportunity ghi từng lần sửa: ô nào đổi, giá trị cũ và mới, ai sửa, lúc nào, và người đó sửa được nhờ quyền gì (ví dụ "Nhờ quyền: Của mình").

![Tab Lịch sử của Lead](../images/crm/lich-su-thay-doi.webp)

### Đổi nhóm nhu cầu

**Ai làm:** người được giao Lead, trưởng phòng của người đó.

1. Ở dòng **Nhóm nhu cầu**, bấm **Đổi nhóm**.
2. Chọn **Nhóm nhu cầu** mới, nhập **Lý do**.
3. Bấm **Đổi nhóm**.

**Bạn sẽ thấy:** **Nhóm nhu cầu** đổi ngay, không cần bấm **Lưu**. **Dòng thời gian** ghi **Đổi nhóm nhu cầu**.

Khách đã có hồ sơ mở ở nhóm mới, phần mềm báo "Khách đã có hồ sơ đang mở cùng nhóm…" như khi [tạo Lead](#tạo-lead).

### Tách nhu cầu

**Ai làm:** người được giao Lead, trưởng phòng của người đó.

Khách hỏi thêm một nhóm sản phẩm khác: tách phần đó thành một Lead riêng để theo dõi riêng.

1. Bấm **Tách nhu cầu**.
2. Chọn **Nhóm nhu cầu** của nhu cầu mới, chọn **Lý do** và **Nguồn khách**, ghi **Ghi chú** nếu cần.
3. Bấm **Tách**.

**Bạn sẽ thấy:** Lead mới của cùng khách mở ra, giao cho bạn. Lead cũ giữ nguyên.

### Chuyển thành cơ hội

**Ai làm:** người được giao Lead, trưởng phòng của người đó.

Khi khách thật sự có nhu cầu mua, bấm **Chuyển thành cơ hội**.

**Bạn sẽ thấy:** trang Opportunity mở ra, mã dạng `O-000001`, ở bước đầu tiên của Pipeline. Các việc đang mở của Lead đi theo sang Opportunity. Hồ sơ khách đổi nhãn **Chưa xác nhận** thành **Đã xác nhận** kèm ngày.

Nếu công ty đặt điều kiện cho việc chuyển (ví dụ phải có giá trị dự kiến), phần mềm hiện hộp "Chưa đủ điều kiện để chuyển thành cơ hội" kèm danh sách còn thiếu. Bổ sung rồi bấm lại.

### Loại Lead

**Ai làm:** người được giao Lead, trưởng phòng của người đó.

Khi khách không có nhu cầu, thông tin sai hoặc là spam:

1. Bấm **Loại**.
2. Chọn **Lý do**, ví dụ **Không có nhu cầu**; ghi thêm **Ghi chú** nếu cần.
3. Bấm **Loại Lead**.

![Hộp Loại Lead](../images/crm/loai-lead.webp)

**Bạn sẽ thấy:** Lead có nhãn **Đã loại** và chuyển sang tab **Đã loại** ở Lead Inbox. Các việc đang mở của Lead bị huỷ. Lý do **Spam** hay **Sai thông tin** thêm nhãn **Không hợp lệ**.

Trưởng phòng có thể khôi phục lại trong một số ngày, xem [Khôi phục Lead đã loại](quan-ly-doi.md#khôi-phục-lead-đã-loại). Khi khách quay lại và có Lead mới, trang Lead mới ghi **Lead trước đã bị loại** kèm mã và lý do.

### Khách khớp thêm hồ sơ khác

Số điện thoại hay email của Lead khớp với hồ sơ khách khác (ví dụ khách dùng hai số), trang Lead hiện hộp **Khách này khớp thêm … hồ sơ khác**. Người được giao chọn một trong các nút:

| Nút | Khi nào có | Kết quả |
|---|---|---|
| **Chuyển cho người phụ trách hồ sơ đó** | Hồ sơ kia đã có người phụ trách | Hỏi "Chuyển Lead?"; bấm **Xác nhận** thì Lead giao cho người phụ trách hồ sơ kia, báo "Đã chuyển Lead", bạn không còn giữ Lead |
| **Báo Manager** | Hồ sơ kia chưa có người phụ trách | Trưởng phòng nhận thông báo, báo "Đã báo Manager" |
| **Giữ lại** | Một trong hai nút trên có | Bạn giữ Lead, hộp ghi **Đã chọn giữ lại** |

### Hồ sơ trùng: gộp

Một khách có hai Lead hoặc Opportunity đang mở trong cùng nhóm nhu cầu (ví dụ do khách gửi form hai lần), trang hiện dòng "Khách còn … hồ sơ đang mở cùng nhóm:" kèm mã các hồ sơ kia.

**Ai làm:** người giữ cả hai hồ sơ, trưởng phòng quản lý cả hai, quản trị viên.

1. Bấm **Gộp với …** cạnh mã hồ sơ cần gộp.
2. Đọc hộp **Gộp hồ sơ trùng**: hồ sơ nào được giữ, bao nhiêu tin nhận về, hoạt động và việc sẽ chuyển sang. Giữa hai Opportunity, chọn **Giữ lại hồ sơ** nào.
3. Bấm **Gộp**.

![Hộp Gộp hồ sơ trùng](../images/crm/gop-ho-so-trung.webp)

**Bạn sẽ thấy:** "Đã gộp vào …", trang mở hồ sơ được giữ. Hồ sơ bị gộp ghi "Hồ sơ này đã được gộp vào" kèm mã, và nằm ở tab **Đã gộp** của Pipeline nếu là Opportunity.

> **Lưu ý:** gộp xong không huỷ được. Giữa một Lead và một Opportunity, phần mềm luôn giữ Opportunity.

## Khách đang do người khác phụ trách

Bạn được giao Lead của một khách mà người khác đang phụ trách lâu dài. Muốn nhận luôn việc chăm sóc khách đó, bạn gửi **yêu cầu chuyển phụ trách** để trưởng phòng quyết.

1. Ở trang Lead, bấm tên khách để mở hồ sơ khách.
2. Bấm **Xin chuyển phụ trách**.
3. Nhập **Lý do**, bấm **Gửi yêu cầu**.

![Hộp Xin chuyển phụ trách](../images/crm/xin-chuyen-phu-trach.webp)

**Bạn sẽ thấy:** nút đổi thành **Đang chờ duyệt**. Khách vẫn do người cũ phụ trách cho tới khi trưởng phòng duyệt, xem [Duyệt yêu cầu chuyển phụ trách](quan-ly-doi.md#duyệt-yêu-cầu-chuyển-phụ-trách).

Ví dụ: Phạm Minh Tuấn giao cho Nguyễn Văn An một Lead của Lê Thị Phương, khách do Võ Thị Bình phụ trách. An mở hồ sơ Lê Thị Phương và gửi yêu cầu.

> **Lưu ý:** nút **Xin chuyển phụ trách** chỉ có khi bạn **được giao** Lead hoặc Opportunity của khách đó: trưởng phòng bấm **Giao**, hoặc phần mềm tự chia. Lead bạn tự tạo cho khách của người khác thì không đủ: trang Lead ghi **Khách hàng** thay cho tên khách, và bạn không mở được hồ sơ khách ("Hồ sơ không tồn tại hoặc bạn không có quyền xem."), hãy nhờ trưởng phòng giao Lead cho bạn.
