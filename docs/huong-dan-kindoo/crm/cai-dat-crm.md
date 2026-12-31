---
sidebar_position: 7
---

# Cài đặt CRM

**Ai dùng được:** quản trị viên, chủ sở hữu. *(Người được cấp riêng quyền quản lý nguồn gửi khách thấy mục **Nguồn Form/API** trực tiếp trong menu **CRM**.)*

CRM có sẵn cấu hình mặc định, nhân viên dùng được ngay mà không cần cài thêm. Trang này hướng dẫn cách xem và chỉnh từng phần khi công ty có nhu cầu riêng.

**Mở ở:** **CRM** → **Cài đặt**. Trang có tên **Cấu hình CRM**, gồm 10 tab: **Stage**, **Điều kiện**, **Loại việc**, **Kế hoạch việc**, **Nhóm nhu cầu**, **Lý do**, **Nguồn Form/API**, **Quy tắc chia Lead**, **Nhóm nhận Lead** và **Cài đặt chung**.

## Cấu hình có sẵn

| Tab | Mặc định |
|---|---|
| **Stage** | Ba bước: **Liên hệ**, **Báo giá**, **Đàm phán** |
| **Điều kiện** | Không bắt buộc điều kiện nào |
| **Loại việc** | Năm loại có sẵn: **Gọi điện**, **Gửi tin**, **Gặp mặt**, **Gửi báo giá**, **Việc khác** |
| **Kế hoạch việc** | Chưa có kế hoạch nào |
| **Nhóm nhu cầu** | **Chung** |
| **Lý do** | Thua: **Giá cao**, **Chọn đối thủ**, **Chưa có ngân sách**, **Không liên lạc được**; công ty không dùng Lead có thêm **Spam**, **Sai thông tin** (tính là không hợp lệ). Loại Lead: **Spam**, **Sai thông tin** (tính là không hợp lệ), **Không có nhu cầu**. Tạo tay: **Gặp trực tiếp**, **Khách được giới thiệu**, **Khác** |
| **Nhóm nhận Lead** | **Tất cả Sales**: mọi người có quyền nhận Lead |
| **Quy tắc chia Lead** | Mọi Lead tự động vào **Tất cả Sales**, chia vòng đều; giờ làm việc Thứ Hai–Thứ Bảy 08:00–17:30; hạn liên hệ khách 30 phút trong giờ, 60 phút ngoài giờ |
| **Cài đặt chung** | Khôi phục Lead và phục hồi cơ hội đã thua trong 14 ngày; không tự tạo lại hồ sơ sau khi thua hoặc thắng; không cho Sales tự tạo Deal riêng cùng nhóm; không bắt buộc chọn Category |

## Stage và hành động khi vào stage

Tab **Stage** quản lý các bước trên [Pipeline](opportunity-va-pipeline.md) và các hành động chạy tự động mỗi khi Opportunity bước vào một stage.

![Tab Stage và Hành động khi vào stage](../images/crm/cai-dat-stage.webp)

### Quản lý Stage

- **Thêm stage**: bấm **Thêm stage**, gõ tên rồi bấm biểu tượng xác nhận (hoặc Enter).
- **Đổi tên**: bấm thẳng vào tên stage để sửa, bấm ra ngoài để lưu.
- **Đổi thứ tự**: kéo biểu tượng đầu dòng hoặc bấm mũi tên lên/xuống, rồi bấm **Lưu thứ tự**. Phần mềm cho biết đang có bao nhiêu Opportunity mở và xác nhận không Opportunity nào tự di chuyển.
- **Xoá stage**: bấm biểu tượng thùng rác.
  - Stage chưa từng có Opportunity nào đi qua: bị **xoá hẳn**.
  - Stage đã từng dùng nhưng hiện không còn Opportunity mở: chuyển sang **Stage đã ngừng dùng**, ẩn khỏi Kanban nhưng giữ tên trong lịch sử cũ.
  - Stage đang có Opportunity mở: phần mềm chặn và báo "Stage còn Opportunity đang mở nên không xoá được. Hãy chuyển các Opportunity đó trước." Pipeline luôn phải giữ ít nhất một stage.

### Hành động khi vào stage

Ngay dưới danh sách stage là khung **Hành động khi vào stage** (tối đa 10 hành động cho mỗi stage):

1. Chọn **Stage** cần cấu hình.
2. Bấm **Thêm hành động** và chọn một trong 5 loại:
   - **Áp kế hoạch việc**: chọn một kế hoạch đang dùng.
   - **Gắn Tag**: chọn một **Tag dùng chung** của Opportunity.
   - **Đặt ưu tiên**: chọn mức sao (`0`–`3` sao).
   - **Báo người được giao**: gửi thông báo cho người đang giữ Opportunity.
   - **Báo Manager**: gửi thông báo cho trưởng phòng phụ trách.
3. Gạt công tắc **Bật hành động** nếu muốn bật/tắt tạm thời, rồi bấm **Lưu hành động**.

Hành động chỉ chạy từ lần chuyển bước tiếp theo; nếu có lỗi khi chạy (ví dụ Tag đã bị tắt) thì chỉ ghi vào **Dòng thời gian**, không chặn việc chuyển stage.

## Điều kiện

Tab **Điều kiện** đặt các thông tin bắt buộc trước khi **Chuyển thành cơ hội**, trước khi vào từng stage đang dùng, hoặc trước khi đánh dấu **Thắng (Won)**.

![Tab Điều kiện](../images/crm/cai-dat-dieu-kien.webp)

Ở mỗi khối, đánh dấu các điều kiện cần kiểm tra rồi bấm **Lưu**:

- **Có Category** / **Có Product**: Lead hoặc Opportunity phải có nhóm nhu cầu theo Category / ít nhất một sản phẩm.
- **Có giá trị dự kiến**: đã nhập **Giá trị dự kiến do Sales nhập**.
- **Có hoạt động loại**: đã có hoạt động thuộc loại chỉ định (nhập loại hoạt động vào ô bên cạnh).
- **Đã đánh dấu mốc**: đã đánh dấu mốc tương ứng ở mục **Mốc đã đạt** trên hồ sơ (nhập mã mốc vào ô bên cạnh).
- **Có ngày dự kiến chốt**: đã chọn **Ngày dự kiến chốt** trên Opportunity.

> **Lưu ý:** điều kiện chỉ áp dụng cho các lần chuyển sau; hồ sơ đã qua stage đó trước khi bật điều kiện không bị kiểm tra lại.

### Tên mốc

Khung **Tên mốc** ở đầu tab đặt tên dễ đọc cho từng mã mốc, ví dụ mã `nda_signed` có tên "Đã ký NDA". Mã đang dùng trong điều kiện được liệt kê sẵn.

1. Nhập tên vào ô **Tên hiển thị** bên cạnh mã. Muốn thêm mã khác, bấm **Thêm tên**.
2. Bấm **Lưu tên mốc**.

![Khung Tên mốc](../images/crm/ten-moc.webp)

Hồ sơ và thông báo thiếu điều kiện sẽ hiện tên thay cho mã. Mốc chưa đặt tên thì hiện mã. Mỗi mốc cần một tên riêng, tối đa 50 mốc.

## Loại việc

Tab **Loại việc** quản lý danh sách loại việc khi nhân viên [lên lịch việc cần làm](viec-va-hoat-dong.md#lên-lịch-việc-cần-làm).

![Tab Loại việc](../images/crm/cai-dat-loai-viec.webp)

- Năm loại có sẵn mang nhãn **Có sẵn** không xoá và không tắt được, nhưng có thể bấm biểu tượng bút để đổi tên, sửa **Hạn (ngày làm việc)** (`0`–`60`), **Tiêu đề mặc định**, hoặc đặt **Việc kế tiếp khi xong**.
- Bấm **Thêm loại việc** để tạo loại mới của công ty. Với loại tự tạo, có thể gạt công tắc để chuyển giữa **Đang dùng** và **Ngừng dùng**.
- Phần **Việc kế tiếp khi xong**: chọn **Loại việc kế tiếp** (khác **Không có**), chọn **Cách tạo** (**Gợi ý cho người làm** để hiện thẻ [Gợi ý việc kế tiếp](viec-va-hoat-dong.md#gợi-ý-việc-kế-tiếp), hoặc **Tự tạo ngay**), nhập số ngày sau khi xong (`0`–`60` ngày làm việc) và **Tiêu đề việc kế tiếp**.

## Kế hoạch việc

Tab **Kế hoạch việc** tạo sẵn các chuỗi nhiều bước để nhân viên [áp kế hoạch](viec-va-hoat-dong.md#áp-kế-hoạch-việc) một lần lên Lead hoặc Opportunity, hoặc gắn vào **Hành động khi vào stage**.

![Tab Kế hoạch việc](../images/crm/cai-dat-ke-hoach.webp)

1. Bấm **Thêm kế hoạch**, nhập **Tên kế hoạch** và **Mô tả** (không bắt buộc).
2. Bấm **Thêm bước** (tối đa 20 bước). Ở mỗi bước chọn **Loại việc**, nhập **Tiêu đề việc**, đặt hạn theo **ngày** làm việc (`0`–`60`) hoặc **giờ** làm việc (`1`–`720`), và chọn **Người làm** (**Người được giao hồ sơ** hoặc một nhân viên cố định). Kéo biểu tượng đầu dòng hoặc bấm mũi tên lên để sắp xếp thứ tự.
3. Bấm **Lưu**.

Ở danh sách bên ngoài, dùng công tắc để bật/tắt (**Đang dùng** / **Ngừng dùng**) hoặc bấm biểu tượng bút để sửa kế hoạch.

## Nhóm nhu cầu

CRM dùng nhóm nhu cầu để phân loại Lead/Opportunity theo dòng sản phẩm và kiểm tra không mở trùng nhiều hồ sơ cùng nhóm cho một khách. Mặc định luôn có nhóm **Chung**.

Nếu công ty bật module **Sản phẩm**, tab **Nhóm nhu cầu** hiện cây danh mục Category từ **Sản phẩm**: đánh dấu các Category muốn dùng làm nhóm nhu cầu trong CRM rồi bấm **Lưu**. Thay đổi chỉ áp cho hồ sơ mới; Lead và Opportunity cũ giữ nguyên nhóm đã chọn.

> **Lưu ý:** khi công ty chưa bật module **Sản phẩm**, tab này chỉ thông báo "Danh mục Product đang không trả lời. Thử lại sau." và CRM chỉ dùng nhóm mặc định **Chung**.

## Lý do

Mỗi khi tạo Lead bằng tay, tách nhu cầu, loại Lead hay đánh dấu thua, nhân viên phải chọn một lý do trong danh sách ở tab **Lý do**.

Tab **Lý do** có ba nhóm: **Thua (Lost)**, **Loại Lead**, **Tạo tay / tách**.

![Tab Lý do](../images/crm/cai-dat-ly-do.webp)

- **Thêm lý do**: nhập tên ở ô **Lý do mới** cuối danh sách rồi bấm **Thêm lý do**.
- **Đổi tên**: bấm vào ô tên lý do để sửa, bấm ra ngoài để lưu.
- **Ngừng dùng / dùng lại**: gạt công tắc cột **Cho chọn khi dùng** (**Đang dùng** / **Ngừng dùng**). Lý do đã dùng không xoá hẳn để báo cáo cũ vẫn đúng.
- **Không hợp lệ (không tính vào tỷ lệ thắng)** ở nhóm **Thua (Lost)**: bật cho lý do của khách rác. Opportunity thua với lý do này không tính vào tỷ lệ thắng và không xác nhận khách. Đổi công tắc này không làm đổi số liệu của các lần thua trước.
- **Tính là không hợp lệ** ở nhóm **Loại Lead**: bật cho lý do của Lead rác (ví dụ **Spam**, **Sai thông tin**). Lead bị loại với lý do này mang nhãn **Không hợp lệ**; khách thật nhưng không mua (ví dụ **Không có nhu cầu**) nên để tắt.

## Nguồn Form/API

Tab **Nguồn Form/API** (hoặc mục **CRM** → **Nguồn Form/API** với vai trò chỉ quản lý nguồn) quản lý các nguồn nhận Lead tự động từ website hoặc hệ thống bên ngoài.

![Tab Nguồn Form/API](../images/crm/cai-dat-nguon.webp)

### Thêm nguồn mới

1. Bấm **Thêm nguồn**, nhập **Tên nguồn** và chọn **Loại nguồn**:
   - **Form công khai**: form gắn trực tiếp trên website.
   - **API đối tác**: hệ thống khác gửi dữ liệu sang qua khoá bảo mật.
2. Ở phần **Ghép field**, khai báo từng **Tên field gửi lên** tương ứng với **Là thông tin** của khách (**Số điện thoại**, **Email**, **Họ tên**, **Mã sản phẩm**, **Mã danh mục**, **Mã kênh**, **Tỉnh/thành**). Cần ít nhất một field là **Số điện thoại** hoặc **Email**, không trùng tên field.
3. Tuỳ chọn: ở phần **Tên hiển thị của field**, bấm **Thêm tên** rồi nhập field và tên dễ đọc, ví dụ `ghi_chu` là "Lời nhắn". Tên này hiện ở mục **Dữ liệu gốc** trên hồ sơ, kể cả với field không ghép; chưa đặt thì hiện tên field.
4. Nếu chọn **Form công khai**, ở phần **Bảo mật**, nhập **Địa chỉ website** được phép gửi form (ví dụ `https://shop.example`) rồi bấm **Thêm**.
5. Bấm **Tạo**. Nếu là **API đối tác**, hộp **Khoá API mới** hiện ra **một lần duy nhất**: bấm **Sao chép** và lưu khoá ở nơi an toàn, rồi bấm **Tôi đã lưu khoá**.

### Quản lý nguồn đã tạo

- Gạt công tắc để bật/tắt việc nhận Lead từ nguồn đó.
- Nếu công ty dùng module **Chiến dịch**, chọn **Chiến dịch** gắn với nguồn ở ô chọn ngay trên dòng.
- **Mã nhúng form** (với **Form công khai**): mở đoạn mã HTML/JavaScript sẵn sàng để dán lên website (đã kèm kiểm tra chống spam và chống gửi trùng).
- **Cách kết nối** (với **API đối tác**): **Địa chỉ gửi** và một **Lệnh gửi mẫu** để đưa cho người lập trình của đối tác, kèm khoá API đã lưu.
- **Sửa**: đổi tên, cách ghép field, tên hiển thị và website được gửi của nguồn.
- **Đổi khoá API** (với **API đối tác**): cấp khoá mới và vô hiệu hoá khoá cũ ngay lập tức.
- **Chi tiết**: xem các **Lần gửi bị từ chối**, **Cảnh báo** (ví dụ mã sản phẩm/danh mục chưa khớp) và **Lịch sử thay đổi** của nguồn.

## Nhóm nhận Lead

Nhóm nhận Lead (đội) là nhóm nhân viên nhận Lead chia tự động theo lượt. Nhóm mặc định **Tất cả Sales** luôn bật và gồm mọi người có quyền nhận Lead.

![Tab Nhóm nhận Lead](../images/crm/cai-dat-nhom-nhan-lead.webp)

### Tạo và sửa nhóm

1. Bấm **Thêm nhóm**, nhập **Tên nhóm**.
2. Tuỳ chọn **Lấy thành viên từ phòng ban**: chọn một phòng ban để chép một lần các thành viên đang làm việc và có quyền nhận Lead của phòng đó vào đội (không gồm phòng con; không tự đồng bộ nếu phòng ban đổi sau này). Nếu để trống ở ô **Trưởng đội**, phần mềm tự chọn trưởng phòng của phòng đó làm trưởng đội.
3. Chọn **Trưởng đội** (hoặc **Không có trưởng đội**), bấm **Lưu nhóm**.

Trên danh sách:

- Gạt công tắc để bật/tắt nhóm (nhóm tắt sẽ bị bỏ qua khi chia Lead).
- Bấm **Sửa** để đổi tên hoặc đổi **Trưởng đội**.
- Bấm **Thành viên** để mở bảng cấu hình thành viên, thứ tự, trọng số, giới hạn và điều kiện **Chỉ nhận** của từng người (giống bảng ở [Đội bán hàng](doi-ban-hang.md#thành-viên-đội)).

> **Lưu ý:** **Trưởng đội** thấy Lead của thành viên đội, Lead đang chia vào đội, giao lại Lead cho thành viên đội và đặt chỉ tiêu tháng cho đội; nhưng không làm được những việc cần quyền riêng trong vai trò (lùi stage, khôi phục Lead đã loại, sửa nguồn, giao hàng loạt hay chuyển người phụ trách khách).

## Quy tắc chia Lead

Quy tắc chia Lead quyết định Lead đi vào tự động từ **Nguồn Form/API** sẽ vào nhóm nào, theo cách chia nào và hạn liên hệ khách bao lâu. Lead đi theo quy tắc đang bật đầu tiên nó khớp, tính từ trên xuống; không khớp quy tắc nào thì vào dòng **Còn lại** (**Tất cả Sales**).

![Tab Quy tắc chia Lead](../images/crm/cai-dat-quy-tac-chia.webp)

### Bản nháp, phát hành và lịch sử phiên bản

Mọi thay đổi ở tab **Quy tắc chia Lead** (thêm/sửa/xoá/đổi thứ tự quy tắc và các **Cài đặt chung** bên dưới như giờ làm việc, SLA, ngày nghỉ) đều lưu vào **bản nháp**. Lead thật vẫn chạy theo **phiên bản đang chạy** cho tới khi bạn phát hành:

- Thanh trên cùng cho biết số phiên bản đang chạy và số thay đổi đang chờ trong bản nháp.
- Bấm **Phát hành**, nhập **Ghi chú thay đổi**, rồi bấm **Phát hành ngay** để áp dụng ngay (không cần người thứ hai duyệt). Nếu có quy tắc không có điều kiện hoặc trỏ tới đội đã tắt, phần mềm báo lỗi và không cho phát hành.
- Bấm **Bỏ bản nháp** để huỷ mọi thay đổi chưa phát hành.
- Bấm **Lịch sử phiên bản** để **Xem** từng phiên bản cũ (so sánh điểm khác với bản đang chạy) hoặc bấm **Quay lại**, nhập **Lý do quay lại** rồi **Quay lại và phát hành** để khôi phục cấu hình cũ thành phiên bản mới.

### Thêm và sắp xếp quy tắc

1. Bấm **Thêm quy tắc**, nhập **Tên quy tắc** và chọn đội ở **Giao cho**.
2. Trong khung **Khi Lead**, chọn một hay nhiều điều kiện: **Nguồn Form/API**, **Nhóm nhu cầu**, **Tag dùng chung**, **Ưu tiên tối thiểu**. Trong một mục chọn nhiều là "hoặc"; giữa các mục là "và". Quy tắc phải có ít nhất một điều kiện.
3. Chọn **Cách chia**: **Vòng đều**, **Theo trọng số**, hoặc **Ít việc nhất**.
4. Nếu cần hạn liên hệ khách khác mặc định, đánh dấu **Hạn liên hệ khách riêng cho quy tắc này** và nhập số phút **Trong giờ (phút làm việc)** và **Ngoài giờ (phút)** (`1`–`1.440`).
5. Bấm **Lưu quy tắc**.

Ở bảng quy tắc, dùng biểu tượng kéo hoặc mũi tên lên/xuống để đổi vị trí ưu tiên, công tắc để bật/tắt, bút để sửa, thùng rác để xoá khỏi bản nháp.

### Thử chia

Muốn kiểm tra một Lead sẽ đi đâu mà không tạo Lead thật, dùng khối **Thử chia** ngay dưới bảng quy tắc:

1. Chọn các thông tin mẫu (**Nguồn**, **Nhóm nhu cầu**, **Số sao**, **Tag**, **Người phụ trách khách**, **Thời điểm** — để trống là bây giờ). Nếu đang có bản nháp, chọn **Thử trên** là **Bản nháp** hoặc **Bản đang chạy**.
2. Bấm **Thử**.

**Bạn sẽ thấy:** phần mềm cho biết Lead khớp quy tắc nào (hoặc "Không khớp quy tắc nào: vào dòng Còn lại"), **Đội** nhận, **Người nhận** cùng hạn liên hệ khách (hoặc lý do không ai nhận được), và danh sách lý do các nhân viên còn lại không được chọn (tạm dừng, tắt nhận tự động, ngoài giờ không trực, không khớp **Chỉ nhận**, đã đủ giới hạn ngày/đang mở/30 ngày, hoặc đã từng giữ Lead này).

> **Lưu ý:** quy tắc chia áp dụng cho Lead vào từ **Nguồn Form/API** và khi trưởng phòng dùng **Chia ngay** / **Chia theo quy tắc**. Lead nhân viên tự tạo bằng tay luôn giao cho người tạo.

### Cài đặt chung của quy tắc chia

Phía dưới **Thử chia** là các cài đặt đi cùng bản nháp quy tắc chia:

- **Giờ làm việc**: bật/tắt và đặt giờ bắt đầu – kết thúc cho từng ngày từ **Thứ Hai** đến **Chủ nhật**. Hạn liên hệ khách trong giờ tính theo phút làm việc; ngoài giờ chỉ giao cho người đăng ký trực.
- **SLA và giao lại**:
  - **Hạn liên hệ khách trong giờ (phút)** (mặc định 30) và **Hạn liên hệ khách ngoài giờ (phút)** (mặc định 60). Đây là thời gian để Sales gọi hoặc nhắn khách; quá hạn mà chưa liên hệ, Lead chuyển người khác và lượt đó tính là trễ.
  - **Thời gian ưu tiên người phụ trách khách (phút)** (mặc định 15) và **Chờ người phụ trách đang vắng (phút)** (mặc định 0).
  - **Số lần giao lại tối đa trước khi chuyển Manager** (mặc định 3).
  - **Tạm ngưng nhận Lead tự hết sau (phút)** (mặc định 120).
  - **Tự tạm ngưng sau số lượt trễ liên tiếp** (mặc định 2; `0` = tắt).
- **Ngày nghỉ**: chọn **Chọn ngày nghỉ**, nhập **Tên ngày nghỉ**, bấm **Thêm ngày nghỉ**. Ngày nghỉ được tính như ngoài giờ làm việc.

## Cài đặt chung

Tab **Cài đặt chung** giữ các thông số chung của toàn CRM (lưu ngay khi sửa xong từng ô hoặc gạt công tắc):

![Tab Cài đặt chung](../images/crm/cai-dat-chung.webp)

| Cài đặt | Nghĩa |
|---|---|
| **Dùng Lead** | Bật: khách mới vào Lead Inbox trước. Tắt: khách mới vào thẳng Kanban, xem [Bán hàng không dùng Lead](#bán-hàng-không-dùng-lead) |
| **Số ngày được khôi phục Lead bị loại hoặc phục hồi cơ hội đã thua** | Quá số ngày này kể từ lúc loại hoặc thua, trưởng phòng không khôi phục, phục hồi được nữa (`1`–`365`, mặc định `14`) |
| **Tạo lại sau Lost**, **Tạo lại sau Won** | Tự mở hồ sơ mới để chăm lại khách sau số ngày bạn đặt (`1`–`365`, mặc định tắt), xem [Tự tạo lại hồ sơ sau khi thua hoặc thắng](#tự-tạo-lại-hồ-sơ-sau-khi-thua-hoặc-thắng) |
| **Số lần gửi tối đa mỗi phút từ một IP** | Giới hạn chống spam theo địa chỉ mạng khi nhận form (`1`–`1.000`, mặc định `5`) |
| **Số lần gửi tối đa mỗi phút của một nguồn** | Giới hạn lưu lượng mỗi phút trên từng nguồn Form/API (`1`–`100.000`, mặc định `120`) |
| **Cửa sổ bảo vệ nguồn Marketing (ngày)** | Trong số ngày này sau khi khách đến từ Marketing, Sales không chọn được nguồn **Sales tự tìm** cho khách đó (`1`–`365`, mặc định `30`) |
| **Cửa sổ khách quay lại (ngày)** | Số ngày để tính lại khách đã đóng hồ sơ là khách mới hay khách quay lại (`0` = tắt, hoặc `30`–`730`; mặc định `180`) |
| **Sales được tạo Deal riêng cùng nhóm** | Bật nếu muốn mọi nhân viên kinh doanh đều được đánh dấu **Tạo Deal riêng cùng nhóm** (mặc định tắt: chỉ trưởng phòng/quản trị viên) |
| **Bắt buộc chọn Category khi tạo tay hoặc tách** | Bật nếu bắt buộc nhân viên chọn nhóm nhu cầu theo Category khi tạo Lead tay hoặc tách nhu cầu (chỉ có hiệu lực khi đã đánh dấu Category ở tab **Nhóm nhu cầu**) |

### Bán hàng không dùng Lead

Công ty bán hàng đơn giản có thể bỏ bước Lead: khách gửi form hay được tạo tay đều thành Opportunity ở bước đầu của Kanban. Phần mềm vẫn tự chia cho nhân viên và tính **Hạn liên hệ khách** như với Lead. Công ty mới dùng CRM bắt đầu ở chế độ này; công ty đã dùng CRM từ trước vẫn dùng Lead.

1. Ở tab **Cài đặt chung**, gạt tắt **Dùng Lead**.
2. Hộp **Tắt Lead?** cho biết còn bao nhiêu Lead đang mở, và nhắc nếu đang có quy tắc chia cho đại lý (quy tắc này bị bỏ qua với khách mới). Bấm **Xác nhận**.

![Hộp Tắt Lead](../images/crm/tat-lead.webp)

**Bạn sẽ thấy:** khách mới vào thẳng Kanban, và **CRM** mở ra trang **Pipeline**. Lead đang mở vẫn được chia, chuyển thành cơ hội và đóng như cũ: xem ở **CRM** → **Lead cũ**. Khi không còn Lead nào mở, mục này tự ẩn.

Bật lại **Dùng Lead** được bất cứ lúc nào: khách mới lại vào Lead Inbox, Opportunity đang có giữ nguyên.

### Tự tạo lại hồ sơ sau khi thua hoặc thắng

1. Ở tab **Cài đặt chung**, gạt bật **Tạo lại sau Lost** hoặc **Tạo lại sau Won**.
2. Sửa số ngày cạnh công tắc (gợi ý `14` ngày sau khi thua, `30` ngày sau khi thắng), bấm ra ngoài ô để lưu. Công tắc đang tắt thì ô số ngày bị khoá.

**Bạn sẽ thấy:** đủ số ngày, trong giờ làm việc, khách có một hồ sơ mới (Lead, hoặc Opportunity ở bước đầu nếu công ty không dùng Lead) kèm hạn liên hệ.

![Tạo lại sau Lost, sau Won](../images/crm/tao-lai-ho-so.webp)

- **Sau khi thua:** hồ sơ mới giao cho nhân viên khác theo quy tắc chia. Không còn ai phù hợp thì trưởng phòng được báo. Mỗi khách chỉ được tạo lại một lần, cho tới khi khách mua hàng.
- **Sau khi thắng:** hồ sơ mới giao cho người đã thắng. Người đó không còn nhận khách thì chia theo quy tắc.
- Không tạo khi khách đang có hồ sơ mở, khi thua vì lý do **không hợp lệ**, hoặc khi hồ sơ do đại lý giữ.
- Chỉ tính hồ sơ đóng từ lúc bật công tắc; hồ sơ cũ hơn không được tạo lại.

## Đội bán hàng

Trang **CRM** → **Đội bán hàng** cho biết thẻ từng đội, thành viên, chỉ tiêu tháng và tình trạng nhận Lead trong ngày, xem [Đội bán hàng](doi-ban-hang.md).
