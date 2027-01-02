---
sidebar_position: 3
---

# Khách trùng và chuyển người phụ trách

**Ai dùng được:** mọi nhân viên (bàn giao khách, xin chuyển phụ trách); trưởng phòng, quản trị viên (duyệt hồ sơ trùng, gộp, chuyển người phụ trách).

Mỗi khách chỉ có một người phụ trách. Khi bạn gặp một khách mà người khác đang phụ trách, phần mềm không cho tạo hồ sơ thứ hai mà hướng bạn bàn giao thông tin cho người đó. Trưởng phòng là người quyết định khi có hồ sơ trùng hoặc cần đổi người phụ trách.

Các trang trong phần này mở từ **Khách hàng** → **Tổng quan**, bằng các nút **Bàn giao khách**, **Hồ sơ trùng chờ duyệt**, **Yêu cầu chuyển phụ trách**. Nút có số khi có việc đang chờ bạn.

## Bàn giao khách cho người đang phụ trách

**Ai làm:** mọi nhân viên.

Dùng khi bạn gặp khách (khách gọi, khách ghé) mà phần mềm báo khách đã có người phụ trách: lúc bạn [tạo khách](danh-sach-va-tao-khach.md#khi-khách-đã-có-hồ-sơ), hoặc lúc [thêm số điện thoại, email](ho-so-khach.md#thêm-số-điện-thoại-email-mst) vào một hồ sơ.

1. Trong thông báo trùng, bấm **Bàn giao cho người phụ trách**.
2. Nhập **Ghi chú** cho người phụ trách, ví dụ khách cần gì, hẹn gì (tuỳ chọn, tối đa 1.000 ký tự).
3. Bấm **Bàn giao**.

![Hộp Bàn giao cho người phụ trách](../images/khach-hang/ban-giao.webp)

**Bạn sẽ thấy:** "Đã bàn giao cho người phụ trách." và nút **Đóng**. Lần bàn giao hiện ở **Bàn giao khách** → tab **Lần bàn giao của tôi**. Bạn vẫn không thấy tên hay hồ sơ của khách.

### Bàn giao lúc thêm định danh: hồ sơ của bạn có thể bị gộp

Khi bạn thêm số điện thoại, email của khách người khác vào một hồ sơ **của bạn**, hộp bàn giao báo trước: "Hồ sơ của bạn sẽ được gộp vào hồ sơ của người phụ trách nếu gộp được và bạn sẽ không còn phụ trách hồ sơ này."

![Bàn giao kèm gộp hồ sơ](../images/khach-hang/ban-giao-gop.webp)

Sau khi bấm **Bàn giao**, một trong hai kết quả:

| Thông báo | Nghĩa |
|---|---|
| "Đã bàn giao cho người phụ trách, hồ sơ của bạn đã được gộp vào hồ sơ của người phụ trách." | Hai hồ sơ là một khách. Hồ sơ của bạn gộp vào hồ sơ kia, mọi số điện thoại, email chuyển sang. Bạn không còn thấy hồ sơ đó; bấm **Đóng** thì về danh sách khách |
| "Đã bàn giao cho người phụ trách; hồ sơ của bạn được giữ riêng." | Không gộp được (ví dụ hai hồ sơ khác loại, hoặc có MST khác nhau). Hồ sơ của bạn giữ nguyên, người kia chỉ nhận thông tin bàn giao |

Không muốn mất hồ sơ thì bấm **Huỷ**, và nhờ trưởng phòng xem.

### Người phụ trách xử lý lần bàn giao

**Người phụ trách sẽ thấy:**
- Ở **Bàn giao khách** → tab **Khách được bàn giao**: tên khách, **Người bàn giao**, **Ghi chú**, **Nơi gặp khách** (**Form tạo**, **Thêm định danh**, **Nhập file**, **Chat tra số**), **Thời điểm**, **Gộp hồ sơ** (**Đã gộp** / **Không**), **Trạng thái** **Chưa xử lý**.
- Trên hồ sơ khách, mục **Lần gặp khách và bàn giao** có dòng tương ứng. Hồ sơ đã gộp vào thì nằm ở mục **Hồ sơ đã gộp vào đây**, ghi "qua bàn giao".

![Danh sách khách được bàn giao](../images/khach-hang/ban-giao-danh-sach.webp)

Lọc danh sách theo **Trạng thái** (**Chưa xử lý**, **Đã xử lý**, **Tất cả**), **Người bàn giao**, **Từ ngày**, **Đến ngày**.

Liên hệ khách xong:

1. Bấm **Đã xử lý** trên dòng đó.
2. Phần mềm hỏi "Đánh dấu lần bàn giao này là đã xử lý? Thao tác này không thể hoàn tác.", bấm **Xác nhận**.

**Bạn sẽ thấy:** "Đã đánh dấu xử lý." và dòng rời khỏi bộ lọc **Chưa xử lý**.

Trưởng phòng thấy lần bàn giao khách của người trong phòng mình. Quản trị viên thấy mọi lần bàn giao.

> **Lưu ý:** mỗi lần bạn nhập trùng thông tin của khách người khác, kể cả khi không bàn giao, phần mềm vẫn ghi lại một lần gặp khách để người phụ trách và trưởng phòng biết.

## Hồ sơ trùng MST

Một MST chỉ thuộc về một khách. Nếu bạn thêm MST đã có ở hồ sơ khác vào khách của mình, bạn phải xác nhận, và trưởng phòng sẽ duyệt.

### Thêm MST đang có ở hồ sơ khác

**Ai làm:** người phụ trách khách.

1. Trên hồ sơ khách, bấm **Thêm định danh**, chọn **MST**, nhập **Giá trị**, bấm **Lưu**.
2. Phần mềm hỏi "MST này đang có ở một hồ sơ khác — Anh/chị xác nhận đúng là MST của khách này? Hai hồ sơ sẽ được liên kết và chờ Manager duyệt."
3. Chọn:
   - **Đúng, lưu**: lưu MST, hai hồ sơ được liên kết chờ duyệt.
   - **Bàn giao cho người phụ trách**: không lưu, chuyển thông tin cho người đang phụ trách hồ sơ kia.
   - **Huỷ**: không lưu gì.

**Bạn sẽ thấy (khi chọn Đúng, lưu):** hồ sơ có MST (dạng che). Mục **Hồ sơ cùng MST** có dòng "một hồ sơ khác — Chờ Manager duyệt". Bạn không thấy tên hay người phụ trách của hồ sơ kia.

### Duyệt hồ sơ trùng

**Ai làm:** trưởng phòng quản lý **cả hai** người phụ trách, hoặc quản trị viên. Trưởng phòng chỉ quản lý một bên thì thấy ca trùng nhưng không có nút quyết định, và bên kia hiện là "một hồ sơ khác".

1. Bấm **Hồ sơ trùng chờ duyệt**.
2. Mỗi ca hiện hai hồ sơ, người phụ trách, số ngày đã chờ và ai đã xác nhận. Chọn một trong ba:

| Nút | Khi nào dùng | Kết quả |
|---|---|---|
| **Gộp** | Hai hồ sơ là cùng một khách | Chọn hồ sơ giữ lại và người phụ trách. Dữ liệu hồ sơ kia chuyển sang. Xem [Gộp hai hồ sơ](#gộp-hai-hồ-sơ-của-cùng-một-khách) |
| **Giữ riêng** | Cùng một khách nhưng cần giữ hai hồ sơ | Hai hồ sơ cùng giữ MST, mỗi người phụ trách giữ hồ sơ của mình. **Lý do (không bắt buộc)** |
| **Không cùng khách** | Nhập nhầm MST | MST vừa thêm bị gỡ khỏi hồ sơ được thêm sau. Hồ sơ kia giữ nguyên. **Lý do** bắt buộc |

3. Bấm **Xác nhận**.

![Ca hồ sơ trùng chờ trưởng phòng duyệt](../images/khach-hang/ho-so-trung-cho-duyet.webp)

**Bạn sẽ thấy:** ca rời khỏi danh sách. Trên hồ sơ, mục **Hồ sơ cùng MST** đổi trạng thái (ví dụ **Giữ riêng**), mục **Lịch sử liên kết** ghi quyết định, người quyết, lý do.

Ca đã có người khác quyết trước thì phần mềm báo "Ca đã được xử lý."

### Mục chờ khác

Dưới danh sách ca trùng là mục **Mục chờ khác**. Mục **Trùng MST** sinh ra khi khách nhắn tin qua kênh chat kèm MST đã thuộc hồ sơ khác.

Mục chỉ hiện khi có. Người quyết giống như ở ca trùng.

Trước đây nhân viên gửi được yêu cầu "Đây là người khác" lúc tạo khách. Chức năng này đã ngừng: yêu cầu còn chờ được đóng với nhãn **Chức năng đã ngừng**, chỉ người gửi còn thấy. Người gửi [tạo khách bằng số hoặc email riêng](danh-sach-va-tao-khach.md#khách-là-người-khác-chỉ-dùng-chung-số), không cần duyệt.

#### Trùng MST từ kênh chat

- **Gộp**: gộp hai hồ sơ, xem phần dưới.
- **Bỏ qua, không gộp**: "Hai hồ sơ giữ nguyên. Cùng bằng chứng này sẽ không đưa cặp hồ sơ quay lại danh sách." Nhập **Lý do (không bắt buộc)**, bấm **Xác nhận**.

## Gộp hai hồ sơ của cùng một khách

**Ai làm:** người phụ trách cả hai hồ sơ, trưởng phòng quản lý người phụ trách của cả hai hồ sơ, hoặc quản trị viên. Hai hồ sơ phải cùng loại (cá nhân với cá nhân, doanh nghiệp với doanh nghiệp) và không có MST khác nhau.

Ví dụ: khách nhắn Zalo trước nên có hồ sơ "Minh Zalo" chỉ có email; sau đó mới biết đó là Nguyễn Văn Minh đã có hồ sơ.

1. Trên một trong hai hồ sơ, bấm **Gộp với hồ sơ khác**. (Hoặc bấm **Gộp** trên một ca ở **Hồ sơ trùng chờ duyệt**.)
2. Gõ tên hồ sơ kia vào **Tìm theo tên**, chọn hồ sơ. Chỉ hiện hồ sơ cùng loại mà bạn được xem.
3. Trong hộp **Gộp hai hồ sơ**:
   - Chọn **Hồ sơ giữ lại**.
   - Hai hồ sơ có người phụ trách khác nhau thì chọn thêm **Người phụ trách hồ sơ giữ lại**.
   - Xem phần **Chuyển sang hồ sơ giữ lại** (số điện thoại, email, quan hệ sẽ được chuyển) và **Thông tin của hồ sơ bị gộp không giữ lại** (ví dụ tên).
4. Nhập **Lý do (không bắt buộc)**, bấm **Gộp**.

![Hộp Gộp hai hồ sơ](../images/khach-hang/gop-ho-so.webp)

**Bạn sẽ thấy:** thông báo "Hồ sơ này đã được gộp.", trang chuyển sang hồ sơ giữ lại. Mục **Hồ sơ đã gộp vào đây** ghi ai gộp, lúc nào, những gì đã chuyển. Hồ sơ bị gộp không bị xoá: mở đường dẫn cũ sẽ tự chuyển sang hồ sơ giữ lại.

Không gộp được thì hộp báo lý do, ví dụ "Hai hồ sơ khác loại (cá nhân và tổ chức), không gộp được." hoặc "Hai hồ sơ có MST khác nhau, không gộp được."

## Chuyển người phụ trách

**Ai làm:** trưởng phòng hoặc người có vai trò đặt phạm vi phòng ở Khách hàng, kèm quyền chuyển người phụ trách (trong phạm vi phòng mình); quản trị viên. Người phụ trách không tự chuyển khách của mình được.

### Một khách

1. Trên hồ sơ khách, bấm **Chuyển người phụ trách**.
2. Chọn **Người phụ trách mới**. Danh sách chỉ có người trong phạm vi của bạn, gõ tên để tìm.
3. Nhập **Lý do** (bắt buộc), bấm **Xác nhận**.

![Hộp Chuyển người phụ trách](../images/khach-hang/chuyen-phu-trach.webp)

**Bạn sẽ thấy:** thông báo "Đã chuyển người phụ trách.", **Người phụ trách** đổi sang người mới. **Lịch sử người phụ trách** có dòng "Manager chuyển" kèm người chuyển, thời điểm và lý do.

### Gán người phụ trách cho khách chưa có ai

Khách nhập từ file mà để trống người phụ trách thì chưa có ai chăm sóc.

1. Ở danh sách khách, bật **Chưa có người phụ trách**, mở hồ sơ khách.
2. Bấm **Gán người phụ trách**.
3. Chọn **Người phụ trách mới**, nhập **Lý do (không bắt buộc)**, bấm **Xác nhận**.

![Hộp Gán người phụ trách](../images/khach-hang/gan-phu-trach.webp)

**Bạn sẽ thấy:** "Đã gán người phụ trách.", **Người phụ trách** là người vừa chọn. **Lịch sử người phụ trách** có dòng "Manager gán".

Muốn gán nhiều khách một lần thì chọn ngay trên danh sách, xem [Nhiều khách cùng lúc](#nhiều-khách-cùng-lúc).

### Nhiều khách cùng lúc

Có hai cách bắt đầu:

- Ở danh sách khách, tích chọn các dòng. Dưới bảng hiện "Đã chọn N khách" và nút **Chuyển người phụ trách**. Nếu mọi khách đã chọn đều chưa có người phụ trách thì nút là **Gán người phụ trách**.
- Khi một nhân viên nghỉ hoặc đổi việc: bấm **Chuyển tất cả khách của một người**, chọn người ở **Tất cả khách của**. Danh sách có cả người đã nghỉ (ghi "(đã nghỉ)").

Rồi:

1. Chọn **Người nhận**. Muốn chia đều cho nhiều người thì bật **Chia cho nhiều người**: phần mềm gợi ý sẵn người cùng phòng; bỏ ai thì bấm dấu ×, thêm thì dùng **Thêm người nhận** (tối đa 20 người).
2. Nhập **Lý do**. Bắt buộc khi có ít nhất một khách đang có người phụ trách; chỉ gán khách chưa có ai thì không bắt buộc.
3. Bấm **Xem trước**: phần mềm báo "N khách sẽ được gán lần đầu", "N khách sẽ được chuyển" và mỗi người nhận bao nhiêu khách. Khách không chuyển được nằm ở "N khách bị bỏ qua" kèm lý do (ví dụ "ngoài phạm vi của bạn", "đã do người nhận phụ trách").
4. Bấm **Xác nhận chuyển** (hoặc **Xác nhận gán** nếu chỉ gán lần đầu). Muốn sửa thì bấm **Quay lại**.

![Xem trước khi chuyển nhiều khách](../images/khach-hang/chuyen-nhieu-xem-truoc.webp)

**Bạn sẽ thấy:** "N khách đã gán lần đầu", "N khách đã chuyển" và số khách của từng người nhận. Bấm **Đóng**. Khách vừa được người khác gán sau lúc xem trước thì giữ người phụ trách đó và nằm trong danh sách bị bỏ qua.

![Chia khách của một người cho nhiều người](../images/khach-hang/chuyen-tat-ca-chia.webp)

## Xin chuyển phụ trách

**Ai làm:** nhân viên đang xử lý Lead hoặc Opportunity của một khách mà người khác phụ trách.

Gửi yêu cầu từ hồ sơ khách bằng nút **Xin chuyển phụ trách**, xem [Khách đang do người khác phụ trách](../crm/lead.md#khách-đang-do-người-khác-phụ-trách). Trưởng phòng [duyệt ở **Yêu cầu chuyển phụ trách**](../crm/quan-ly-doi.md#duyệt-yêu-cầu-chuyển-phụ-trách).

Trang **Yêu cầu chuyển phụ trách** có hai tab:

- **Cần xem**: yêu cầu bạn được quyết (trưởng phòng, quản trị viên), với nút **Duyệt**, **Từ chối**. Trên hồ sơ khách, trưởng phòng còn thấy dòng "Có N yêu cầu chuyển phụ trách đang chờ." kèm **Xem yêu cầu**.
- **Của tôi**: yêu cầu bạn đã gửi, với trạng thái **Đang chờ**, **Đã duyệt**, **Bị từ chối**, **Đã rút**, **Đã cũ** (người phụ trách đã đổi trước khi duyệt) hoặc **Không còn đủ điều kiện** (bạn không còn xử lý Lead/Opportunity của khách).

![Tab Của tôi ở Yêu cầu chuyển phụ trách](../images/khach-hang/yeu-cau-cua-toi.webp)

Rút yêu cầu đang chờ:

1. Ở tab **Của tôi**, bấm **Rút** trên yêu cầu.
2. Phần mềm báo "Yêu cầu sẽ đóng; bạn có thể gửi lại sau.", bấm **Rút**.

**Bạn sẽ thấy:** yêu cầu có nhãn **Đã rút**. Trên hồ sơ khách, nút **Xin chuyển phụ trách** có lại.

Từ chối yêu cầu (trưởng phòng): bấm **Từ chối**, nhập **Lý do (không bắt buộc)**, bấm **Từ chối**. Người gửi thấy nhãn **Bị từ chối** và **Ghi chú quyết định**; khách vẫn do người cũ phụ trách.
