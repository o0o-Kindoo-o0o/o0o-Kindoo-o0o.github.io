---
sidebar_position: 4
---

# Nhận Lead tự động

**Ai dùng được:** mọi nhân viên có quyền nhận Lead.

Khách điền form trên website của công ty, hoặc một hệ thống khác gửi khách sang, phần mềm tạo Lead và tự chia cho nhân viên:

1. Lead đi vào một **nhóm nhận Lead** (đội) theo [quy tắc chia Lead](cai-dat-crm.md#quy-tắc-chia-lead) quản trị viên đặt. Mặc định mọi Lead vào nhóm **Tất cả Sales**.
2. Trong đội, phần mềm giao lần lượt cho từng người đang sẵn sàng. Khách đã có người phụ trách thì người phụ trách được ưu tiên.
3. Người được giao giữ Lead ngay, không cần bấm nhận, và phải **liên hệ khách trước hạn**. Hết hạn mà chưa liên hệ, Lead chuyển sang người kế tiếp.

Lead bạn tự tạo bằng **Tạo Lead** luôn giao cho bạn, không qua các bước trên.

## Bật, tắt việc nhận Lead

Đầu trang **Lead Inbox** có ô trạng thái nhận Lead của bạn.

![Ô trạng thái nhận Lead](../images/crm/san-sang-nhan-lead.webp)

| Nút | Dùng khi | Kết quả |
|---|---|---|
| **Sẵn sàng nhận Lead** | Tắt khi bạn bận tạm thời (đi gặp khách, họp) | Dòng trạng thái ghi "Tạm ngưng tới …". Phần mềm tự bật lại sau thời gian quản trị viên đặt (mặc định 120 phút) |
| **Nhận Lead tự động** | Tắt khi bạn không muốn nhận Lead chia tự động trong thời gian dài | Vòng chia bỏ qua bạn; trưởng phòng vẫn giao tay cho bạn được |

Dòng trạng thái cho biết bạn có đang nhận Lead không: "Đang nhận Lead mới", "Tạm ngưng tới …", "Ngoài giờ — bạn đang trực" hoặc "Ngoài giờ — bạn không trực".

## Trực ngoài giờ

Ngoài giờ làm việc, Lead chỉ chia cho người đăng ký trực ngày hôm đó.

1. Ở Lead Inbox, bấm **Trực ngoài giờ**.
2. Chọn ngày ở **Chọn ngày trực**, bấm **Đăng ký trực**.

**Bạn sẽ thấy:** ngày đã chọn hiện trong danh sách ngày trực 30 ngày tới.

Huỷ một ngày: bấm × ở ngày đó, phần mềm hỏi "Huỷ ngày trực?", bấm **Xác nhận**.

## Liên hệ khách trước hạn

Lead được chia cho bạn thì:

- chuông báo "Lead … được giao cho bạn, liên hệ khách trước …";
- Lead hiện ở tab **Của tôi** với nhãn **Liên hệ trước …**;
- ô **Việc cần làm** của Lead có việc **Liên hệ khách**, hạn đúng bằng hạn liên hệ khách.

Tab **Giao Lead** ở trang Lead ghi "Còn … phút để liên hệ khách" (mặc định 30 phút trong giờ, 60 phút ngoài giờ) và các lượt giao trước đó.

Làm một trong các việc sau trước hạn thì bạn giữ Lead, và việc **Liên hệ khách** tự xong:

- **gọi khách** từ trang Lead, kể cả khi khách không nghe máy;
- **nhắn khách** từ trang Lead và tin đã gửi đi (tin gửi lỗi hoặc đang chờ gửi không tính);
- **Khai hoạt động** loại gọi điện, gặp trực tiếp hoặc demo. Giờ tính là lúc bạn khai, không phải giờ bạn ghi trong hoạt động;
- **Chuyển thành cơ hội**.

Bạn liên hệ khách bằng cách khác thì đánh dấu xong việc **Liên hệ khách**: ở **Việc cần làm** bấm **Xong**, nhập **Kết quả liên hệ khách (bắt buộc)** (tối đa 500 ký tự), rồi bấm xác nhận. Việc này chỉ đánh dấu xong được ở trang Lead, không đánh dấu được ở màn **Công việc**.

Không liên hệ kịp:

- Lead chuyển sang người kế tiếp; chuông báo bạn "Bạn chưa liên hệ khách của Lead … kịp hạn, Lead đã chuyển người khác".
- Lead chuyển qua nhiều người (mặc định 3 lần) mà không ai liên hệ khách, Lead có nhãn **Gấp** và chuyển lên trưởng phòng.
- Bạn trễ nhiều lượt liên tiếp (mặc định 2), phần mềm tự tạm ngưng nhận Lead của bạn: dòng trạng thái ghi "Tự tạm ngưng vì trễ … lượt liên tiếp, tới …", trưởng phòng nhận thông báo.

Lead do trưởng phòng giao tay không tự chuyển người khi quá hạn; việc **Liên hệ khách** chỉ hiện là quá hạn.

## Thông báo của CRM

Chuông thông báo báo các việc sau. Bạn luôn nhận đủ các thông báo này, không cần bật gì.

| Thông báo | Ai nhận |
|---|---|
| "Lead … được giao cho bạn, liên hệ khách trước …", "Opportunity … được chuyển cho bạn" | Người được giao |
| "… đã được chuyển cho người khác" | Người giữ trước đó |
| "Bạn chưa liên hệ khách của Lead … kịp hạn, Lead đã chuyển người khác" | Người không liên hệ kịp |
| "Bạn đã được tạm ngưng nhận Lead vì trễ … lượt liên tiếp, tới …" | Người bị tự tạm ngưng |
| "… đang xử lý khách của bạn (…)" | Người phụ trách khách, khi Lead của khách giao cho người khác |
| "Lead … đang chờ giao", "Lead … cần xử lý gấp", "… đã được tạm ngưng nhận Lead…" | Trưởng phòng, trưởng đội |
| "… đã được gộp vào …", "… có hồ sơ trùng của cùng khách" | Người giữ hồ sơ |
| "Opportunity … vào stage …" | Theo cài đặt hành động của bước |

Công ty không dùng Lead thì các thông báo về hạn liên hệ ghi "Cơ hội …" thay cho "Lead …".

Bấm thông báo để mở Lead hoặc Opportunity đó.
