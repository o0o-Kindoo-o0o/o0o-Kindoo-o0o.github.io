---
sidebar_position: 5
---

# Quản lý đội bán hàng

**Ai dùng được:** trưởng phòng, trưởng đội, quản trị viên.

Trưởng phòng có [vai trò](../to-chuc/vai-tro.md#trưởng-phòng-làm-được-gì) đặt **Phòng mình và phòng con** thấy Lead và Opportunity của mọi người trong phòng mình và các phòng con, và làm được những việc nhân viên không tự làm: giao Lead, khôi phục Lead đã loại, lùi bước, sửa nguồn khách, duyệt yêu cầu chuyển phụ trách.

Ví dụ với sơ đồ ở [Phòng ban](../to-chuc/phong-ban.md): Phạm Minh Tuấn (trưởng Nhóm Kinh doanh 1) quản lý Lead của Nguyễn Văn An và Võ Thị Bình. Đỗ Thanh Hải (trưởng Nhóm Kinh doanh 2) quản lý Lead của Hoàng Thị Cúc. Lê Thị Hồng (trưởng Phòng Kinh doanh) quản lý cả hai nhóm.

## Trưởng phòng và trưởng đội

Trưởng đội là người quản trị viên chọn đứng đầu một nhóm nhận Lead (ở **CRM** → **Cài đặt** → **Nhóm nhận Lead**). Trưởng đội điều phối việc nhận Lead của đội, nhưng không thay được trưởng phòng:

| Việc | Trưởng phòng | Trưởng đội |
|---|---|---|
| Xem Lead của người mình quản lý (tab **Của đội**) | Có | Có, Lead của thành viên đội |
| Giao lại Lead | Có, cho người trong phòng | Có, cho thành viên đội |
| Giao Lead chưa có ai, **Chia ngay**, chọn nhiều Lead để giao | Có | Không |
| Khôi phục Lead đã loại, phục hồi cơ hội đã thua, lùi bước, sửa nguồn khách | Có | Không |
| Chuyển bước, đánh dấu thắng, thua thay nhân viên | Có | Không |

Quản trị viên làm được mọi việc trong bảng trên toàn công ty.

## Xem Lead của đội

Mở **CRM** → **Tổng quan**, chọn tab **Của đội**. Tab **Đã loại** có cả Lead đã loại của người trong phòng bạn.

## Giao Lead

**Ai làm:** trưởng phòng, quản trị viên; trưởng đội giao lại cho thành viên đội.

1. Mở Lead, bấm **Giao**. Với Opportunity, bấm **Giao lại** ở dòng **Người được giao**.
2. Trong hộp **Giao Lead** (hoặc **Giao Opportunity**):
   - Dòng **Chia theo quy tắc → …** là người phần mềm gợi ý theo [quy tắc chia Lead](cai-dat-crm.md#quy-tắc-chia-lead), không quay lại người đã giữ. Bấm vào để giao cho người đó.
   - Hoặc chọn một người ở **Chọn người nhận**: nhóm **Gợi ý theo quy tắc** đứng trước, rồi **Người khác**.
3. Bấm **Giao**.

![Hộp Giao Lead](../images/crm/giao-lead.webp)

**Bạn sẽ thấy:** **Người được giao** đổi sang người mới. Người nhận có thêm việc **Liên hệ khách** trong **Việc cần làm** và nhận thông báo "Lead … được giao cho bạn…". Người giữ cũ nhận thông báo "… đã được chuyển cho người khác".

Không còn ai hợp quy tắc, hộp báo "Không còn ai khác hợp quy tắc lúc này — hãy chọn tay."

Giao Lead là cách để nhân viên được xem và [xin chuyển phụ trách](lead.md#khách-đang-do-người-khác-phụ-trách) một khách đang do người khác giữ.

### Giao nhiều Lead cùng lúc

**Ai làm:** trưởng phòng, quản trị viên.

1. Ở Lead Inbox, đánh dấu ô đầu các dòng cần giao.
2. Ở thanh **Đã chọn …**, chọn người ở ô **Giao cho…**; hoặc bấm **Chia ngay** để phần mềm chia theo quy tắc.

**Bạn sẽ thấy:** các Lead đổi người được giao. **Chia ngay** báo "Đã chia … Lead; … Lead vẫn chờ." (Lead chưa có ai hợp quy tắc thì vẫn chờ). Lead bạn không được giao giữ nguyên, thanh ghi "… hồ sơ không đổi được".

Ở thanh **Đã chọn …** còn **Đặt sao** và **Tag** để đổi số sao, gắn thêm Tag cho cả nhóm; nhân viên cũng dùng được với Lead của mình.

Tab **Chưa giao** có nút **Chia ngay mọi Lead đang chờ**: chia mọi Lead chưa có ai trong phạm vi bạn quản lý.

## Khôi phục Lead đã loại

**Ai làm:** trưởng phòng, quản trị viên.

1. Mở Lead ở tab **Đã loại**, bấm **Khôi phục**.
2. Nhập **Lý do khôi phục**, bấm **Khôi phục**.

**Bạn sẽ thấy:** Lead về lại trạng thái **Đang mở**, trả về người được giao trước đó. **Dòng thời gian** ghi **Khôi phục** kèm tên bạn và lý do.

Ví dụ: Hoàng Thị Cúc loại Lead của Phạm Văn Khải vì **Không có nhu cầu**. Hôm sau khách gọi lại, Đỗ Thanh Hải khôi phục Lead.

> **Lưu ý:** Lead chỉ khôi phục được trong một số ngày sau khi bị loại (mặc định 14 ngày), do quản trị viên đặt ở **Cài đặt chung** của CRM. Quá hạn thì phần mềm báo "Đã quá thời hạn khôi phục."

## Phục hồi cơ hội đã thua

**Ai làm:** trưởng phòng, quản trị viên.

1. Mở Opportunity ở tab **Đã thua** của Pipeline, bấm **Phục hồi**.
2. Nhập **Lý do phục hồi**.
3. Ở **Giao cho**, chọn **Giao lại Sales cũ**, hoặc **Xoay sang Sales mới** để phần mềm chọn theo quy tắc chia, bỏ qua những người đã giữ. Người cũ không còn nhận khách thì lựa chọn đầu bị khoá.
4. Bấm **Phục hồi**.

![Hộp Phục hồi cơ hội](../images/crm/phuc-hoi-co-hoi.webp)

**Bạn sẽ thấy:** Opportunity mở lại ở đúng bước lúc bị thua, người nhận được báo. Lần thua cũ còn trong **Dòng thời gian**. Các việc đã huỷ khi thua không tự mở lại.

> **Lưu ý:** Nút **Phục hồi** chỉ hiện trong số ngày do quản trị viên đặt ở **Cài đặt chung** của CRM (mặc định 14 ngày). Không phục hồi được Opportunity do đại lý đóng, hoặc khi khách đang có hồ sơ mở cùng nhóm nhu cầu.

## Lùi bước một Opportunity

**Ai làm:** trưởng phòng, quản trị viên.

Nhân viên chỉ chuyển Opportunity sang bước sau. Khi cần lùi lại:

1. Mở Opportunity, bấm tên bước muốn lùi về ở thanh bước, ví dụ **Liên hệ**.
2. Nhập **Lý do lùi bước**, bấm **Lùi bước**.

![Hộp Lùi bước](../images/crm/lui-buoc.webp)

**Bạn sẽ thấy:** Opportunity về bước đã chọn, **Dòng thời gian** ghi **Lùi bước** kèm lý do.

> **Lưu ý:** trên Pipeline, kéo thẻ sang trái không lùi được, kể cả với trưởng phòng. Hãy lùi trong trang Opportunity.

## Sửa nguồn khách

**Ai làm:** trưởng phòng, quản trị viên.

Nhân viên chọn sai **Nguồn khách** khi tạo Lead (ví dụ khách đến từ quảng cáo mà ghi **Sales tự tìm**):

1. Mở Lead hoặc Opportunity, bấm biểu tượng bút cạnh **Nguồn khách**.
2. Chọn **Nguồn khách** đúng, **Chiến dịch** nếu có, nhập **Lý do sửa**.
3. Bấm **Lưu nguồn**.

**Bạn sẽ thấy:** **Nguồn khách** đổi, nhãn mức tin cậy thành **Tự khai**. **Dòng thời gian** ghi **Sửa nguồn**.

## Duyệt yêu cầu chuyển phụ trách

Khi nhân viên [xin chuyển phụ trách](lead.md#khách-đang-do-người-khác-phụ-trách) một khách, trưởng phòng của người đang phụ trách khách đó quyết định.

1. Mở **Khách hàng** → **Tổng quan**, bấm **Yêu cầu chuyển phụ trách**.
2. Tab **Cần xem** liệt kê yêu cầu đang chờ: ai xin nhận khách nào, từ ai, lý do, đã chờ bao lâu.
3. Bấm **Duyệt**, ghi **Ghi chú (không bắt buộc)**, bấm **Duyệt**. Không đồng ý thì bấm **Từ chối**.

![Danh sách yêu cầu chuyển phụ trách](../images/crm/yeu-cau-chuyen-phu-trach.webp)

![Hộp Duyệt yêu cầu](../images/crm/duyet-yeu-cau.webp)

**Bạn sẽ thấy:** yêu cầu biến khỏi tab **Cần xem**. Nếu duyệt, khách chuyển sang người xin, và hồ sơ khách ghi **Người phụ trách** mới.

Ví dụ: Nguyễn Văn An xin nhận Lê Thị Phương từ Võ Thị Bình. Phạm Minh Tuấn duyệt, Lê Thị Phương chuyển sang An.

Đổi người phụ trách trực tiếp, không cần nhân viên xin, xem [Chuyển người phụ trách](../khach-hang/khach-trung-va-chuyen-phu-trach.md#chuyển-người-phụ-trách).
