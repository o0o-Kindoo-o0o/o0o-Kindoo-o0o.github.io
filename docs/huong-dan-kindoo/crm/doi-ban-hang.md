---
sidebar_position: 6
---

# Đội bán hàng

**Ai dùng được:** quản trị viên, chủ sở hữu và trưởng phòng thấy các đội mình quản lý; trưởng đội và nhân viên thấy thẻ và chỉ tiêu của đội mình.

Trang **Đội bán hàng** tổng hợp công việc của từng nhóm nhận Lead, chỉ tiêu tháng và tình trạng nhận Lead trong ngày.

**Mở ở:** **CRM** → **Đội bán hàng**.

![Trang Đội bán hàng](../images/crm/doi-ban-hang.webp)

## Thẻ từng đội

Mỗi nhóm nhận Lead đang bật (trừ nhóm mặc định **Tất cả Sales**) hiện thành một thẻ:

- Tên đội, **Trưởng đội** (hoặc **Chưa có trưởng đội**), **Manager giao Lead** (hoặc **Chưa có Manager phòng ban — Admin giao Lead**).
- Nút số thành viên ở góc phải: bấm để mở hộp **Thành viên đội …**.
- Ba ô số liệu: **Lead chưa liên hệ**, **Lead trễ việc**, **Opportunity mở**. **Lead chưa liên hệ** chỉ đếm Lead đang chờ chia và Lead phần mềm chia tự động; Lead trưởng phòng giao tay không tính.
- **Giá trị dự kiến đang mở** và tiến độ **Chỉ tiêu tháng** (**… Won**, chữ **dự kiến** vì tính theo giá trị dự kiến).

Bấm **Lead chưa liên hệ** hoặc **Lead trễ việc** để mở **Lead Inbox** lọc theo đội đó; bấm **Opportunity mở** để mở **Pipeline** dạng **Danh sách** của đội.

**Bạn sẽ thấy:** khi mở **Lead Inbox** từ thẻ đội, đầu danh sách có thẻ lọc **Lead của một đội** (bấm × để bỏ lọc).

> **Lưu ý:** nếu chưa đặt chỉ tiêu cho đội, dòng chỉ tiêu hiện liên kết **Đặt chỉ tiêu** để chuyển xuống phần chỉ tiêu bên dưới.

## Thành viên đội

**Ai làm:** quản trị viên, chủ sở hữu, trưởng đội.

Mở từ nút số thành viên trên thẻ đội (hoặc nút **Thành viên** trong **CRM** → **Cài đặt** → **Nhóm nhận Lead**).

![Hộp Thành viên đội](../images/crm/thanh-vien-doi.webp)

Mỗi dòng là một thành viên trong đội với các cột:

- **Thành viên**: tên (kèm nhãn **Trưởng đội** nếu là trưởng đội), nút mũi tên lên/xuống đổi thứ tự chia vòng, nút **×** để bỏ khỏi đội.
- **Nhận tự động**: công tắc bật/tắt việc chia Lead tự động cho người này.
- **Trạng thái**: **Sẵn sàng**, **Tạm dừng tới …**, **Không có quyền nhận Lead**, kèm **Trực tối nay** nếu có lịch trực. Có nút tạm dừng / bỏ tạm dừng và nút đặt lịch trực ngoài giờ (**Đặt … trực ngoài giờ** → chọn ngày → **Đặt trực**).
- **Trọng số**: số nguyên từ `1` đến `10` (mặc định `1`). Dùng khi quy tắc chia chọn cách **Theo trọng số**.
- **Tối đa ngày / đang mở / 30 ngày**: ba ô giới hạn số Lead tối đa trong ngày, số Lead đang mở cùng lúc, và số Lead nhận trong 30 ngày (`1` đến `1.000`; để trống là **Không giới hạn**).
- **Chỉ nhận**: mặc định **Mọi Lead**; bấm biểu tượng chỉnh để đặt điều kiện lọc Lead người này nhận (**Nhóm nhu cầu**, **Nguồn Form/API**, **Tag dùng chung**, **Ưu tiên tối thiểu**). Trong một mục chọn nhiều là "hoặc"; giữa các mục là "và".
- **Hôm nay · đang mở · 30 ngày**: số Lead thực tế người đó đang giữ.

Để thêm người vào đội: chọn ở ô **Thêm người…** rồi bấm **Thêm**.

### Tải và nhập CSV thành viên

Khi cần sửa hàng loạt trên bảng tính:

1. Bấm **Tải CSV** để tải file danh sách thành viên hiện tại của đội.
2. Sửa file (giữ nguyên tên các cột `email`, `position`, `weight`, `max_leads_day`, `max_open_leads`, `max_leads_30d`, `auto_routing`, `only_provinces`, `only_sources`, `only_need_groups`; nhiều giá trị trong một ô `only_*` ngăn cách bằng dấu `;`; `auto_routing` nhận `yes` hoặc `no`).
3. Bấm **Nhập CSV** và chọn file.

**Bạn sẽ thấy:** danh sách thành viên, thứ tự, giới hạn và công tắc **Nhận tự động** được cập nhật cùng lúc ("Đã nhập danh sách thành viên"). Nếu file có bất kỳ dòng nào sai (sai email, trùng người, sai số, ngoài giới hạn, sai mã tỉnh/nguồn/nhóm nhu cầu, thiếu cột, sai mã UTF-8), phần mềm giữ nguyên dữ liệu cũ, báo **"File có lỗi, chưa thay đổi gì:"** và liệt kê từng **"Dòng …, cột …: …"**. File tối đa 1.000 dòng và 1 MB.

### Lịch sử đội

Bấm **Lịch sử** ở góc trên bảng thành viên để xem **Lịch sử thay đổi của đội**: ai thêm/bỏ thành viên, đổi thứ tự, đổi trọng số, giới hạn, **Chỉ nhận** hay xuất CSV, vào lúc nào.

## Chỉ tiêu tháng

**Ai xem:** quản trị viên, trưởng phòng và mọi thành viên trong đội (xem đội của mình). **Ai đặt/sửa:** quản trị viên (mọi đội và nhân viên), trưởng đội (đội mình dẫn dắt và các thành viên trong đội).

![Chỉ tiêu tháng](../images/crm/chi-tieu-thang.webp)

Dùng hai nút mũi tên cạnh **Tháng …/…** để chuyển tháng. Tháng đã qua hiện **"Tháng đã qua: chỉ tiêu không sửa được nữa."** và khoá chỉnh sửa.

- **Theo từng đội**: nhãn trạng thái (**Đạt**, **Đúng tiến độ**, **Chậm tiến độ**, **Đang thực hiện** hoặc **chưa đặt**), hai đồng hồ **Giá trị Won** và **Số Won**, ô **Dự báo cuối tháng**, **So với tháng trước**, và biểu đồ **Won lũy kế trong tháng**.
- **Theo nhân viên**: bảng tiến độ từng người và khung **Chưa đặt chỉ tiêu** ở dưới cùng (bấm vào tên nhân viên ở khung này để đặt nhanh).

Để đặt hoặc sửa chỉ tiêu:

1. Bấm **Đặt chỉ tiêu** ở đội (hoặc biểu tượng bút / nút **+ Tên** ở nhân viên).
2. Nhập **Giá trị Won** và/hoặc **Số Won** (có thể đặt một trong hai, để trống ô không dùng).
3. Bấm **Lưu**. Muốn xoá hẳn chỉ tiêu tháng đó, mở lại hộp và bấm **Bỏ chỉ tiêu**.

**Bạn sẽ thấy:** đồng hồ, thanh tiến độ và nhãn trạng thái cập nhật ngay theo các Opportunity đã thắng trong tháng.

## Tình trạng hôm nay

**Ai làm:** trưởng phòng, quản trị viên.

Phần **Tình trạng hôm nay** ở cuối trang cho biết ai đang sẵn sàng nhận Lead, ai đang tạm ngưng, ai trực tối nay và tỷ lệ liên hệ khách đúng hạn.

![Tình trạng hôm nay](../images/crm/tinh-trang-doi.webp)

- Chọn kỳ số liệu: **Hôm nay**, **7 ngày**, **Tháng này**, **Tháng trước**.
- Nếu có đội chưa có ai trực tối nay, đầu bảng hiện cảnh báo **"\{n} nhóm chưa có ai trực tối nay: …"**.
- Bảng liệt kê từng nhân viên trong phạm vi bạn quản lý: **Trạng thái** (**Sẵn sàng**, **Tạm ngưng tới …**, hoặc **Tự tạm ngưng (trễ … lượt) tới …**), **Trực tối nay** (**Có trực** / **—**), **Lead chưa liên hệ**, **Lượt tự động**, **Liên hệ đúng hạn**, **Trễ**, **Tỷ lệ đúng hạn**. Lead trưởng phòng giao tay không tính vào các số này.
- Gạt công tắc **Nhận tự động** để tạm đưa một nhân viên ra khỏi vòng chia tự động (vẫn giao tay được).
- Bấm **Ngày trực** ở cuối dòng để mở hộp **Ngày trực ngoài giờ của …**, xem các ngày người đó đã đăng ký trong 30 ngày tới và bấm **×** → **Xác nhận** nếu cần huỷ giúp.
