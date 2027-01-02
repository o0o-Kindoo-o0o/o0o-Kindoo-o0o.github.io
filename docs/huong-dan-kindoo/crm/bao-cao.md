---
sidebar_position: 8
---

# Báo cáo CRM

**Ai dùng được:** mọi người có quyền vào CRM đều mở được **Báo cáo CRM**, nhưng số liệu chỉ tính trên những hồ sơ trong phạm vi dữ liệu của bạn:

- Nhân viên kinh doanh chỉ thấy số liệu từ Lead và Opportunity mình phụ trách.
- Trưởng phòng thấy số liệu của phòng mình (và phòng con), nếu [vai trò](../to-chuc/vai-tro.md#trưởng-phòng-làm-được-gì) đặt như vậy.
- Quản trị viên và chủ sở hữu thấy toàn công ty.

Riêng tab **Won/Lost** và các cột **Opportunity**, **Convert**, **Won**, **Lost** trong **Funnel** chỉ hiện khi bạn có quyền xem Opportunity. Nếu không có quyền xem Opportunity, tab **Funnel** vẫn hiện phần Lead kèm thông báo các số Opportunity được ẩn.

**Mở ở:** **CRM** → **Báo cáo CRM**.

Ở góc phải đầu trang có hai lối mở nhanh: **Báo cáo nguồn** và **Dự báo pipeline** (chi tiết xem ở [Opportunity và Pipeline](opportunity-va-pipeline.md#dự-báo)).

## Lọc, nhóm theo và đường dẫn chia sẻ

Ba tab **Funnel**, **Won/Lost**, **Lead bị loại** dùng chung thanh lọc phía trên:

- **Từ ngày** và **Đến ngày**: mặc định từ ngày đầu tháng hiện tại tới hôm nay.
- **Nhóm theo (tối đa 2)**: chọn 1 hoặc 2 chiều để tách dòng trong bảng; không bỏ được chiều cuối cùng. Khi có chọn **Kỳ**, ô **Chia theo** hiện ra để chọn **Ngày**, **Tuần** hoặc **Tháng**.
- **Đường dẫn gửi được**: tab đang mở, khoảng ngày và các chiều nhóm theo được lưu ngay trên địa chỉ trình duyệt. Bạn có thể sao chép đường dẫn đó gửi cho đồng nghiệp — khi mở lên, mỗi người vẫn chỉ thấy số liệu thuộc phạm vi của mình.
- Ngay dưới bộ lọc luôn có dòng **Số liệu tính tới …** (giờ của công ty) và nút **Xuất CSV**. Nếu khoảng ngày đã chọn chưa có phát sinh nào, trang báo **Kỳ này chưa có số liệu**.

## Funnel

Tab **Funnel** theo dõi hành trình từ lúc khách liên hệ, thành Lead, chuyển sang Opportunity tới khi chốt thắng hoặc thua.

![Tab Funnel trên Báo cáo CRM](../images/crm/bao-cao-funnel.webp)

### Theo sự kiện và Theo cohort

- **Theo sự kiện**: đếm mọi hoạt động xảy ra trong khoảng ngày đang lọc — **Lần liên hệ**, **Tạo Lead**, **Gom vào hồ sơ mở**, **Lead**, **Opportunity**, **Convert**, **Won**, **Lost** và **Bị loại**.
- **Theo cohort**: xuất phát từ nhóm **Lead tạo trong kỳ** đó và cho biết tới nay nhóm Lead này đang ở trạng thái nào — **Đã Convert**, **Tỷ lệ Convert** (hiện **Chưa đủ dữ liệu** nếu chưa có Lead nào), **Đã Won**, **Đã Lost**, **Bị loại**, **Đã gộp**, **Còn mở**.

Có thể nhóm tối đa 2 chiều trong 5 chiều: **Kỳ**, **Nguồn**, **Nhóm nhu cầu**, **Cách tạo** (**Form**, **API**, **Tạo tay**, **Tách**, **Tạo lại**), **Ngành**.

Nhóm theo **Ngành** dùng ngành hiện tại trên hồ sơ khách, kể cả khi xem kỳ đã qua. Dòng **Chưa có ngành** gồm cả hồ sơ của khách mà bạn không mở được.

Cột **Phục hồi cơ hội** đếm số Opportunity đã thua được [phục hồi](quan-ly-doi.md#phục-hồi-cơ-hội-đã-thua) trong kỳ. Lần thua trước đó vẫn đếm ở kỳ đã thua, nhưng không tính vào **Tỷ lệ Won**.

### Khi công ty không dùng Lead

Tab **Funnel** đếm từ **Opportunity** mới; các số đo về Lead, **Convert** và tab **Lead bị loại** được ẩn. Muốn xem lại số liệu của thời gian còn dùng Lead, đánh dấu **Hiện số đo Lead** ở hàng bộ lọc.

### Hiện tại

Bảng **Hiện tại** nằm cuối tab **Funnel**, cho biết ngay lúc này có bao nhiêu **Lead đang mở** và **Opportunity đang mở ở …** từng bước bán hàng (không phụ thuộc khoảng ngày đang chọn phía trên).

## Won/Lost

**Ai dùng được:** người có quyền xem Opportunity (người không có quyền này thấy thông báo *"Bạn không có quyền xem báo cáo này."*).

![Tab Won/Lost trên Báo cáo CRM](../images/crm/bao-cao-won-lost.webp)

Báo cáo đếm **Won**, **Lost**, tính **Tỷ lệ Won** (chỉ tính trên hồ sơ đã đóng; các Opportunity đang mở được ghi riêng ở dòng **Đang mở: … Opportunity (không tính vào tỷ lệ)** bên dưới), **Giá trị Won**, **Lead tới Won (TB)** và **Lead tới Won (trung vị)** tính theo ngày. Mọi số liệu chốt theo trạng thái của hồ sơ tại thời điểm đóng.

- Có thể nhóm tối đa 2 chiều trong: **Kỳ**, **Đội**, **Người**, **Nguồn**, **Nhóm nhu cầu**, **Tag**, **Stage lúc đóng**, **Lý do thua**.
- Opportunity thua vì lý do [không hợp lệ](cai-dat-crm.md#lý-do) (khách rác) đếm ở cột **Lost không hợp lệ**, không tính vào **Lost** và **Tỷ lệ Won**.
- Nếu có hồ sơ thắng chưa nhập giá trị, bên dưới hiện nút **… Won thiếu giá trị** để bấm mở danh sách và bổ sung.
- Khi nhóm theo **Đội** hoặc **Tag**, một hồ sơ có thể thuộc nhiều đội hoặc có nhiều Tag, nên dòng **Tổng** là số hồ sơ duy nhất chứ không bằng cộng từng dòng.

## Lead bị loại

![Tab Lead bị loại trên Báo cáo CRM](../images/crm/bao-cao-lead-bi-loai.webp)

Thống kê số Lead **Bị loại** và **Khôi phục** trong kỳ, nhóm tối đa 2 chiều theo **Kỳ**, **Lý do**, **Người loại**. Lý do nào được cấu hình là không hợp lệ sẽ gắn thêm nhãn **Không hợp lệ** để phân biệt với Lead bị loại do khách chưa có nhu cầu.

> **Lưu ý:** Lead được khôi phục lại ở kỳ sau sẽ cộng vào cột **Khôi phục** của kỳ khôi phục, không trừ ngược lại số **Bị loại** của kỳ trước.

## Xem hồ sơ từ con số và Xuất CSV

Mọi con số lớn hơn `0` trong bảng (và dòng **… Won thiếu giá trị**) đều bấm vào được để mở bảng **hồ sơ tạo ra con số này** ở cạnh phải.

![Bảng danh sách hồ sơ tạo ra con số](../images/crm/bao-cao-chi-tiet.webp)

- Bảng gồm **Mã** (bấm vào mã để mở thẳng trang Lead hoặc Opportunity tương ứng), **Ngày**, **Stage**, **Trạng thái**.
- Mỗi lần tải tối đa 50 hồ sơ; nếu còn nữa, bấm **Xem thêm** ở cuối bảng để xem tiếp.
- Bấm **Xuất CSV** trong bảng chi tiết để tải danh sách hồ sơ của riêng con số đó, hoặc bấm **Xuất CSV** ở đầu tab để tải toàn bộ bảng tổng hợp đang xem.
- File danh sách hồ sơ xuất tối đa **10.000 dòng**. Nếu vượt ngưỡng này, phần mềm từ chối xuất (*"Danh sách quá dài để xuất (tối đa 10.000 dòng). Hãy thu hẹp kỳ hoặc bộ lọc."*) — hãy thu hẹp khoảng ngày hoặc chia nhỏ điều kiện nhóm rồi xuất lại.

## Báo cáo nguồn

**Mở ở:** **CRM** → **Báo cáo CRM** → **Báo cáo nguồn**.

**Ai dùng được:** mọi người có quyền vào CRM thấy số liệu trong phạm vi của mình; quản trị viên hoặc người được cấu hình CRM xem được toàn công ty.

![Trang Báo cáo nguồn](../images/crm/bao-cao-nguon.webp)

- **Bộ lọc**: **Từ ngày**, **Đến ngày**, **Chiến dịch** (**Tất cả**, **Chưa gán chiến dịch**, **Chiến dịch chưa đăng ký**), **Loại nguồn** (**Marketing**, **Sales tự tìm**, **Khác**, **Chưa xác định**) và **Mức bằng chứng** (**Đã xác minh**, **Theo cấu hình nguồn**, **Tự khai**, **Chưa xác định**).
- **Nhóm theo (tối đa 3)**: chọn từ **Chiến dịch**, **Nhóm kênh**, **utm_source**, **utm_medium**, **Loại nguồn**, **Mức bằng chứng**, **Cách tạo**, **Kỳ** (kèm **Kỳ**: **Ngày**, **Tuần**, **Tháng**).
- Bảng cho biết các cột **Lần gửi**, **Khách mới**, **Khách quay lại**, **Không hợp lệ**, **Opportunity**, **Won** và **Giá trị Won**.
- Bộ lọc không có số liệu nào thì trang báo **Kỳ này chưa có số liệu**.
- Bấm **Xuất CSV** ở góc phải thanh lọc để tải bảng **Báo cáo nguồn** theo đúng bộ lọc và chiều nhóm đang chọn.
