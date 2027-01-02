---
sidebar_position: 3
---

# Opportunity và Pipeline

**Ai dùng được:** mọi nhân viên có quyền dùng CRM.

Opportunity là cơ hội bán đang theo đuổi. Mỗi Opportunity đi qua các bước (stage) của Pipeline, mặc định là **Liên hệ** → **Báo giá** → **Đàm phán**, tới khi thắng (Won) hoặc thua (Lost). Opportunity sinh ra khi bạn [chuyển một Lead thành cơ hội](lead.md#chuyển-thành-cơ-hội) hoặc [thêm nhanh vào một bước](#thêm-nhanh-vào-một-bước). Công ty [không dùng Lead](cai-dat-crm.md#bán-hàng-không-dùng-lead) thì mọi khách mới thành Opportunity ngay, xem [Khi công ty không dùng Lead](#khi-công-ty-không-dùng-lead).

**Mở ở:** **CRM** → **Pipeline**.

![Pipeline dạng Kanban](../images/crm/pipeline.webp)

Nhân viên thấy Opportunity của mình. Trưởng phòng thấy Opportunity của người trong phòng mình và các phòng con, nếu [vai trò](../to-chuc/vai-tro.md#trưởng-phòng-làm-được-gì) đặt như vậy. Quản trị viên thấy tất cả.

## Xem Pipeline

Pipeline có sáu kiểu xem, chọn ở hàng nút trên cùng: **Kanban** (mặc định), **Danh sách**, **Lịch**, **Biểu đồ**, **Bảng tổng hợp**, **Dự báo**. Các kiểu xem dùng chung bộ lọc, đổi kiểu xem không mất bộ lọc.

### Kanban

Mỗi cột là một bước, mỗi thẻ là một Opportunity. Trên thẻ có:

- tên khách, mã dạng `O-000001` và nhóm nhu cầu;
- số sao ưu tiên và Tag;
- **Giá trị dự kiến do Sales nhập**;
- ngày dự kiến chốt, chữ "trễ" khi đã qua ngày;
- nhãn việc: **Quá hạn**, **Hôm nay** hoặc **Chưa có việc**;
- số ngày ở bước hiện tại (vàng từ 7 ngày, đỏ từ 14 ngày) và người giữ.

Đầu cột có tên bước, số thẻ và **Tổng** giá trị dự kiến. Thanh màu dưới tên bước đếm thẻ theo việc: đỏ quá hạn, vàng hạn hôm nay, xanh có hẹn, xám chưa có việc. Bấm một màu để chỉ xem các thẻ đó, bấm lần nữa để bỏ.

Bấm nút thu gọn ở đầu cột để thu cột thành một dải hẹp, bấm dải đó để mở lại.

Bấm vào thẻ để mở Opportunity. Sửa nhanh số sao: bấm sao ngay trên thẻ.

### Tab và bộ lọc

- Tab **Đang mở**, **Đã thắng**, **Đã thua**, **Đã gộp** chọn Opportunity theo kết quả. Ba tab sau là bảng **Khách hàng**, **Nhóm nhu cầu**, **Người được giao**, **Kỳ chốt**, **Giá trị dự kiến**, không có bộ lọc.
- Ô **Tìm mã, tên khách**.
- Ô **Mọi người**: chọn **Của tôi** hoặc tên một người để chỉ xem Opportunity người đó giữ; chọn **Chưa giao** để xem Opportunity chưa ai giữ.
- Nút **Gấp**: chỉ xem Opportunity đã qua nhiều người mà khách chưa được liên hệ, đang chờ trưởng phòng xử lý.
- Ô **Mọi nhóm nhu cầu**, ô **Mọi mức** (số sao), nút **Tag**, nút **Ngành** (như ở [Lead Inbox](lead.md#tìm-và-lọc)).
- Nút **Có việc quá hạn**: chỉ xem thẻ có việc quá hạn. Nút này chỉ có tác dụng ở kiểu xem **Kanban**.
- Nút **Bỏ lọc** hiện khi đang lọc: bấm để bỏ hết bộ lọc.
- **Yêu thích**: lưu bộ lọc hay dùng, như ở [Lead Inbox](lead.md#lưu-bộ-lọc-hay-dùng). Bộ lọc lưu cả kiểu xem đang dùng.

### Danh sách

Bảng các Opportunity đang mở, 50 dòng mỗi trang (nút ‹ › để sang trang).

- Bấm **Cột** để chọn cột hiện: **Mã**, **Stage**, **Người phụ trách**, **Giá trị dự kiến**, **Ngày dự kiến chốt**, **Ưu tiên**, **Tag**, **Hoạt động gần nhất**… Lựa chọn được nhớ cho lần sau.
- Bấm tên cột để sắp xếp, bấm lần nữa để đảo chiều.
- Đánh dấu ô đầu dòng để chọn nhiều Opportunity, rồi ở thanh **Đã chọn …**: **Đặt sao** cho cả nhóm, hoặc bấm **Tag** để gắn thêm Tag. Hồ sơ bạn không được sửa giữ nguyên, thanh ghi "… hồ sơ không đổi được".

### Lịch

Opportunity đang mở nằm ở ngày dự kiến chốt; Opportunity chưa có ngày chốt không hiện. Chọn **Tháng** hoặc **Tuần**, bấm **Hôm nay** hoặc mũi tên để đi tới lui.

Kéo một Opportunity sang ngày khác để dời ngày dự kiến chốt. Bấm vào để mở Opportunity.

### Biểu đồ và Bảng tổng hợp

- **Biểu đồ**: chọn chỉ số (**Số hồ sơ**, **Tổng giá trị dự kiến**), **Nhóm theo** (**Stage**, **Người phụ trách**, **Tháng dự kiến chốt**, **Nhóm nhu cầu**…) và dạng **Cột**, **Đường** hoặc **Tròn**.
- **Bảng tổng hợp**: chọn chỉ số, **Nhóm theo** cho dòng và **Cột theo** cho cột; có dòng và cột **Tổng**.

Bấm một con số để mở kiểu xem **Danh sách** với đúng các Opportunity tạo ra số đó. Trang ghi "Đang xem các hồ sơ của một ô số liệu."; bấm **Bỏ chọn ô** để xem lại tất cả.

### Dự báo

Mỗi cột là một tháng theo ngày dự kiến chốt, thêm cột **Trễ** (đã qua ngày chốt) và **Chưa có ngày**. Đầu cột ghi **Dự kiến** (tổng giá trị) và **Đã thắng** trong tháng.

- Chọn **Từ tháng** và số tháng (**3 tháng**, **6 tháng**, **12 tháng**). Cột **Chưa có ngày** nằm cuối; bảng rộng hơn màn hình thì cuộn ngang.
- Kéo một thẻ sang tháng khác để dời ngày dự kiến chốt sang tháng đó (giữ nguyên ngày trong tháng). **Dòng thời gian** ghi "từ màn Dự báo".

Nút **Dự báo pipeline** ở **Báo cáo CRM** cũng mở kiểu xem này.

## Thêm nhanh vào một bước

**Ai làm:** mọi nhân viên.

Khách đã sẵn sàng mua (ví dụ khách quen gọi đặt hàng), bạn đưa thẳng khách lên một bước của Pipeline mà không cần qua Lead Inbox.

1. Ở Kanban, bấm **+** ở đầu cột bước cần đưa vào.
2. Trong hộp **Thêm nhanh vào …**, chọn khách ở **Tìm khách đã có**, hoặc nhập **Số điện thoại** hay **Email** của khách.
3. Chọn [**Ngành** của khách](lead.md#ngành-của-khách) nếu biết. Chọn **Nhóm nhu cầu**; nhập giá trị dự kiến, **Ngày dự kiến chốt**, **Ưu tiên** nếu có.
4. Chọn **Lý do** và **Nguồn khách**, bấm **Tạo**.

**Bạn sẽ thấy:** thẻ mới ở cột đã chọn, giao cho bạn.

Bước đó có điều kiện mà hộp thêm nhanh không đủ, phần mềm mở hộp **Tạo Lead** đầy đủ, ghi "Cột này cần thêm thông tin. Hãy tạo Lead đầy đủ rồi chuyển thành cơ hội:" kèm điều kiện còn thiếu. Khách đã có hồ sơ mở cùng nhóm thì phần mềm mở luôn hồ sơ đó.

## Khi công ty không dùng Lead

Khách mới nằm ở bước đầu của Kanban và được giao cho bạn ngay. Thẻ hiện thời gian còn lại để liên hệ khách. Trước khi hết hạn, hãy gọi, gửi tin, ghi hoạt động đã liên hệ, đánh dấu xong việc **Liên hệ khách**, hoặc kéo thẻ sang bước sau. Quá hạn mà chưa liên hệ, Opportunity chuyển cho người kế tiếp, xem [Liên hệ khách trước hạn](nhan-lead-tu-dong.md#liên-hệ-khách-trước-hạn).

- Nút **Tạo cơ hội** ở đầu trang Kanban tạo Opportunity ở bước đầu và giao cho bạn. Opportunity bạn tự tạo không bị chuyển cho người khác.

  ![Hộp Tạo cơ hội](../images/crm/tao-co-hoi.webp)

- Công tắc **Sẵn sàng nhận cơ hội** nằm cạnh nút **Tạo cơ hội**.
- Khách rác (spam, sai số): bấm **Đánh dấu thua** và chọn lý do có đánh dấu không hợp lệ, ví dụ **Spam**. Opportunity đó không tính vào tỷ lệ thắng.
- Trang Opportunity có danh sách các lượt giao: ai đã giữ, giữ bao lâu, vì sao chuyển.

## Chuyển sang bước sau

**Ai làm:** người giữ Opportunity, trưởng phòng của người đó.

Có hai cách:

- Trên Kanban: kéo thẻ sang cột bên phải.
- Trong trang Opportunity: bấm tên bước ở thanh bước, ví dụ **Báo giá**.

![Kéo thẻ trên Pipeline](../images/crm/keo-the.webp)

**Bạn sẽ thấy:** thẻ nằm ở cột mới, tổng giá trị ở đầu hai cột đổi theo.

Được nhảy qua bước, ví dụ từ **Liên hệ** sang **Đàm phán**. Nếu công ty đặt điều kiện cho các bước đó, phần mềm hiện hộp liệt kê điều kiện còn thiếu và không chuyển.

> **Lưu ý:** không ai lùi bước được trên Kanban. Kéo thẻ sang trái, phần mềm báo "Muốn lùi bước, hãy nhờ Manager." Trưởng phòng lùi bước trong trang Opportunity, xem [Lùi bước một Opportunity](quan-ly-doi.md#lùi-bước-một-opportunity).

## Trang Opportunity

Bấm vào thẻ để mở Opportunity. Mở thẳng một Opportunity bạn không được xem, trang báo "Không tìm thấy cơ hội hoặc bạn không có quyền xem."

![Trang chi tiết Opportunity](../images/crm/opportunity.webp)

Trang giống trang Lead, thêm:

| Ô | Nghĩa |
|---|---|
| Thanh bước | Bước hiện tại; bước đã qua có dấu ✓ |
| **Ngày dự kiến chốt** | Ngày bạn dự kiến khách ký; có chữ "trễ" khi đã qua |
| **Ở stage này** | Số ngày ở bước hiện tại |
| **Người được giao** | Người giữ Opportunity. Trưởng phòng có nút **Giao lại**, xem [Giao Lead](quan-ly-doi.md#giao-lead) |

Sửa **Giá trị dự kiến do Sales nhập**, **Ưu tiên**, **Tag**, **Ngày dự kiến chốt**, **Mốc đã đạt** và **Sản phẩm** rồi bấm **Lưu**, như ở [Sửa thông tin Lead](lead.md#sửa-thông-tin-lead). Trên trang Opportunity chỉ người giữ sửa được các ô này. **Đổi nhóm**, [gộp hồ sơ trùng](lead.md#hồ-sơ-trùng-gộp), **Việc cần làm**, **Khai hoạt động**, **Gọi**, **Gửi tin** dùng như trên trang Lead, xem [Việc cần làm và hoạt động](viec-va-hoat-dong.md).

## Đánh dấu thắng

**Ai làm:** người giữ Opportunity, trưởng phòng của người đó.

Bấm **Đánh dấu thắng** ở trang Opportunity. Trên Kanban còn hai cách: bấm ⋮ trên thẻ → **Đánh dấu thắng**, hoặc kéo thẻ thả vào ô **Thắng** hiện ở cuối trang khi kéo.

**Bạn sẽ thấy:** Opportunity có nhãn **Thắng**, thanh thao tác ghi **Đã đóng**, và chuyển sang tab **Đã thắng** ở Pipeline.

Công ty đặt điều kiện cho các bước còn lại hoặc cho việc thắng (ví dụ phải có sản phẩm), phần mềm hiện hộp liệt kê điều kiện còn thiếu và chưa ghi thắng.

> **Lưu ý:** phần mềm ghi nhận thắng ngay, không hỏi lại, và nhân viên không tự huỷ được. Kiểm tra kỹ trước khi bấm.

## Đánh dấu thua

**Ai làm:** người giữ Opportunity, trưởng phòng của người đó.

1. Bấm **Đánh dấu thua** (ở trang Opportunity, ở ⋮ trên thẻ, hoặc thả thẻ vào ô **Thua**).
2. Chọn **Lý do thua**, ví dụ **Giá cao**. Chưa chọn lý do thì nút xác nhận chưa bấm được.
3. Ghi **Ghi chú** nếu cần, bấm **Đánh dấu thua**.

![Hộp Đánh dấu thua](../images/crm/danh-dau-thua.webp)

**Bạn sẽ thấy:** Opportunity có nhãn **Thua**, thanh bước hiện **Thua**, và chuyển sang tab **Đã thua** ở Pipeline. Các việc đang mở của Opportunity bị huỷ.

Thua nhầm thì trưởng phòng [phục hồi](quan-ly-doi.md#phục-hồi-cơ-hội-đã-thua) được trong một số ngày. Nếu công ty bật [tự tạo lại hồ sơ](cai-dat-crm.md#tự-tạo-lại-hồ-sơ-sau-khi-thua-hoặc-thắng), hồ sơ mới của khách có dòng **Tạo lại sau Lost** hoặc **Tạo lại sau Won** kèm liên kết tới hồ sơ cũ.
