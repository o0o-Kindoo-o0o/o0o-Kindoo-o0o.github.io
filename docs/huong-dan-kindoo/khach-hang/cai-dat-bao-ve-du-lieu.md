---
sidebar_position: 4
---

# Bảo vệ dữ liệu khách hàng

**Ai dùng được:** Quản trị viên, Chủ sở hữu. Nhân viên, trưởng phòng mở các trang này thì bị từ chối.

Các cài đặt này giúp số điện thoại, email của khách không bị xem hay lấy ra hàng loạt.

## Hạn mức bấm Hiện

**Mở ở:** **Cài đặt** → **Bảo vệ dữ liệu**.

![Trang Bảo vệ dữ liệu](../images/khach-hang/bao-ve-du-lieu.webp)

Ở mục **Hạn mức và người được xuất file**:

| Ô | Ý nghĩa | Mặc định | Giới hạn |
|---|---|---|---|
| **Số lượt bấm hiện tối đa trong 60 phút** | Mỗi người được bấm **Hiện** trên hồ sơ khách bao nhiêu lần trong 60 phút | 20 lượt | 1 tới 200 |
| **Số khách tối đa mỗi file xuất** | Một lần xuất file được tối đa bao nhiêu khách | 1.000 khách | 1 tới 10.000 |
| **Người được xuất file** | Ai được dùng nút **Xuất file** ngoài quản trị viên. Thêm người bằng **Thêm người được xuất**, bỏ người bằng dấu × | Chưa ai (chỉ quản trị viên xuất được) | — |

Sửa xong bấm **Lưu**. Thay đổi áp dụng ngay cho mọi người. Nhập số ngoài giới hạn thì ô báo "Nhập số nguyên từ 1 đến 200." (hoặc "…10.000.") và không bấm **Lưu** được.

### Mở lại hạn mức cho một người

Người đã dùng hết lượt bấm **Hiện** hiện ở mục **Đang bị chặn**, kèm số lượt đã dùng và giờ tự hết chặn.

1. Bấm **Mở lại** ở dòng của người đó. Muốn mở cho người khác (ví dụ người sắp cần xem nhiều), chọn người ở ô **Mở lại cho thành viên khác**.
2. Nhập **Lý do** (bắt buộc), bấm **Mở lại hạn mức**.

![Người đang bị chặn bấm Hiện](../images/khach-hang/bao-ve-du-lieu-chan.webp)

**Bạn sẽ thấy:** người đó rời khỏi **Đang bị chặn** và bấm **Hiện** được ngay; chỉ các lượt bấm sau lúc mở lại mới được tính. Mục **Lịch sử mở lại hạn mức** ghi thời điểm, ai mở cho ai, lý do.

## Giới hạn số điện thoại, email của một khách

Dùng khi công ty muốn mỗi hồ sơ chỉ giữ vài số điện thoại, email.

**Mở ở:** **Cài đặt** → **Bảo vệ dữ liệu**, mục **Giới hạn thông tin liên hệ**.

1. Nhập **Số điện thoại tối đa mỗi khách** và **Email tối đa mỗi khách**, mỗi ô từ 1 tới 20, mặc định 5. Không cần giới hạn thì tích **Không giới hạn**.
2. Bấm **Lưu giới hạn**.

![Mục Giới hạn thông tin liên hệ](../images/khach-hang/gioi-han-lien-he.webp)

**Bạn sẽ thấy:** từ lúc đó, thêm số vào hồ sơ đã đủ thì phần mềm báo, ví dụ "Hồ sơ đã đủ 1 số điện thoại. Gỡ bớt một số trước khi thêm số mới." Hồ sơ đang có nhiều hơn giới hạn vẫn giữ nguyên, chỉ không nhận thêm. [Sửa](ho-so-khach.md#đổi-số-điện-thoại-email) một số đang có thì vẫn được.

## Xuất file danh sách khách hàng

**Ai làm:** quản trị viên và người có tên trong **Người được xuất file**.

1. Mở **Khách hàng** → **Tổng quan**, chọn bộ lọc cần xuất (ô tìm kiếm, **Ngành**, **Chưa có người phụ trách**, **Khách đã ẩn**).
2. Bấm **Xuất file**.
3. Chọn các cột cần có: **Mã hồ sơ**, **Tên**, **Loại hồ sơ**, **Người phụ trách**, **Ngày tạo**, **Tương tác gần nhất**, **Số điện thoại**, **Email**, **MST**. Mặc định chọn sẵn **Tên** và **Số điện thoại**. Cột trong file theo thứ tự bạn tích.
4. Bấm **Xuất**.

![Hộp Xuất file danh sách khách hàng](../images/khach-hang/xuat-file.webp)

**Bạn sẽ thấy:** hộp đóng lại, máy tải về một file CSV.

> **Lưu ý:**
> - File không có khách đang ẩn, trừ khi bạn bật **Khách đã ẩn** hoặc tìm ra khách đó. File chỉ gồm khách **đã xác nhận** (đã có Opportunity trong CRM) mà bạn được xem, khớp bộ lọc đang chọn, với giá trị đầy đủ không che. Mỗi khách một dòng; khách có nhiều số điện thoại, email thì file ghi một giá trị.
> - Nhiều khách hơn giới hạn thì phần mềm báo, ví dụ "Có 3 khách khớp, vượt giới hạn 1 khách mỗi file. Hãy thu hẹp bộ lọc."
> - Xuất file không tính vào hạn mức bấm **Hiện**.
> - Mỗi lần xuất được ghi ở mục **Lần xuất file** của trang **Bảo vệ dữ liệu**: thời điểm, người xuất, số khách, các cột.

## Chặn số điện thoại, email, MST

Dùng cho số lừa đảo, số quấy rối: phần mềm từ chối mọi khách mới mang định danh này.

**Mở ở:** **Cài đặt** → **Định danh bị chặn**.

1. Bấm **Thêm định danh**.
2. Chọn **Loại định danh**: **Số điện thoại**, **Email**, **Mã số thuế** hoặc **Tài khoản kênh**. Với **Tài khoản kênh**, nhập thêm **Tên kênh** (ví dụ `zalo`) và **Mã app** (ví dụ mã OA Zalo).
3. Nhập **Giá trị** và **Lý do (tuỳ chọn)**, bấm **Thêm**.

![Thêm định danh bị chặn](../images/khach-hang/chan-them.webp)

**Bạn sẽ thấy:** định danh trong danh sách, kèm **Lý do**, **Thời điểm thêm**, **Số lần chặn**, **Lần chặn gần nhất**. Số điện thoại hiện ở dạng `+84…`.

Nếu giá trị đang thuộc hồ sơ một khách, phần mềm hỏi "Chặn định danh của khách hàng? — Định danh này đang thuộc một hồ sơ khách hàng. Vẫn chặn?". Bấm **Vẫn chặn** hoặc **Huỷ**. Giá trị đã có trong danh sách thì báo "Định danh này đã bị chặn."

![Hỏi lại khi chặn định danh của khách](../images/khach-hang/chan-cua-khach.webp)

Từ lúc chặn, ai dùng giá trị này đều bị từ chối:

| Ở đâu | Thông báo |
|---|---|
| Tạo khách | "Thông tin này đang bị chặn" dưới ô |
| Thêm định danh vào hồ sơ | "Giá trị này nằm trong danh sách chặn." |
| Nhập file | Dòng **Bị chặn**, lý do "Số điện thoại hoặc email đang bị chặn." |

**Số lần chặn** chỉ tăng khi khách nhắn tới bằng định danh này qua kênh. Nhân viên tạo khách hoặc thêm định danh bị chặn thì không tính.

![Danh sách định danh bị chặn](../images/khach-hang/dinh-danh-bi-chan.webp)

Tìm trong danh sách: gõ một phần giá trị vào ô **Tìm theo giá trị định danh...**, bấm **Tìm**; lọc theo loại ở ô **Tất cả loại**.

Bỏ chặn:

1. Bấm **Gỡ** ở dòng đó.
2. Phần mềm hỏi "Bạn có chắc chắn muốn gỡ chặn cho định danh … ?", bấm **Xác nhận gỡ**.

**Bạn sẽ thấy:** dòng rời khỏi danh sách. Bỏ chặn có hiệu lực ngay.

> **Lưu ý:** chặn không xoá hồ sơ khách đang có. Chặn không tự hết hạn, chỉ hết khi quản trị viên gỡ.
