---
sidebar_position: 5
---

# Nhật ký kiểm toán

**Ai dùng được:** Quản trị viên, Chủ sở hữu.

Nhật ký ghi lại ai đã thay đổi cơ cấu phòng ban và phân quyền, lúc nào, vì sao. Dùng khi cần trả lời những câu như "ai chuyển Bình sang nhóm khác?", "vì sao An thấy được khách của Nhóm 1 tuần trước?".

**Mở ở:** **Cài đặt** → **Nhật ký**. Trang có tên **Nhật ký kiểm toán**.

![Nhật ký kiểm toán, lọc Phân quyền phòng ban](../images/to-chuc/nhat-ky-phan-quyen.webp)

## Đọc một dòng nhật ký

Mới nhất ở trên cùng. Mỗi dòng có:

| Cột | Nghĩa |
|---|---|
| **Thời gian** | Lúc xảy ra |
| **Nhân sự** | Người làm thao tác |
| **Hành động** | Loại thao tác (bảng dưới) |
| **Chi tiết** | Người bị ảnh hưởng, phòng ban liên quan, vai trò và phạm vi. Phòng đã xoá vẫn hiện đúng tên |
| **Lý do** | Lý do người làm đã nhập, ví dụ lý do chuyển phòng, lý do bổ nhiệm hoặc hạ cấp trưởng phòng, lý do uỷ quyền |

Các hành động về phòng ban và phân quyền:

| Hành động | Ghi khi |
|---|---|
| **Chuyển phòng ban** | Một người được chuyển sang phòng khác, hoặc bị xoá khỏi phòng |
| **Đổi trưởng phòng** | Bổ nhiệm hoặc hạ cấp trưởng phòng |
| **Đổi người phụ trách thêm** | Một người được cho hoặc thôi [phụ trách thêm một phòng](phong-ban.md#cho-một-người-phụ-trách-thêm-phòng-khác) |
| **Cấp phân quyền** | Một người [uỷ quyền tạm](uy-quyen.md) cho người khác |
| **Thu hồi phân quyền** | Uỷ quyền bị thu hồi hoặc được trả lại |
| **Tạo vai trò có quyền rủi ro cao hoặc Toàn công ty**, **Mở quyền rủi ro cao hoặc Toàn công ty cho vai trò**, **Đặt vai trò cha có quyền rủi ro cao** | Có người mở quyền rộng cho một [vai trò](vai-tro.md#quyền-rủi-ro-cao); cột **Lý do** ghi lý do họ nhập |
| **Đổi phạm vi của vai trò** | Ô [Thấy dữ liệu của](vai-tro.md#thấy-dữ-liệu-của-ai) của một vai trò được đổi |
| **Sửa phân quyền**, **Di chuyển phòng ban**, **Chuyển bản ghi giữa phòng**, **Đồng bộ vai trò workspace** | Các thay đổi khác về cơ cấu và phân quyền |

Ví dụ: Phạm Minh Tuấn uỷ quyền Nhóm Kinh doanh 1 cho Nguyễn Văn An, rồi An trả lại. Nhật ký có hai dòng: "Phạm Minh Tuấn · **Cấp phân quyền** · Nguyễn Văn An, Nhóm Kinh doanh 1, Trưởng phòng · Uỷ quyền tạm", lý do Tuấn đã nhập; và "Nguyễn Văn An · **Thu hồi phân quyền**", lý do "Người được uỷ trả lại".

![Nhật ký về vai trò](../images/to-chuc/nhat-ky-vai-tro.webp)

Bấm vào một dòng để xem mã sự kiện và chi tiết thêm.

## Lọc nhật ký

Các ô lọc ở đầu bảng:

- **Tìm theo nhân sự**: gõ tên người **làm** thao tác (cột **Nhân sự**). Muốn tìm thay đổi của một người bị ảnh hưởng, xem cột **Chi tiết**.
- **Loại nhật ký**: **Phân quyền phòng ban** (thay đổi phòng ban và phân quyền), **Bảo mật** (những lần xem thông tin nhạy cảm, đổi vai trò, đổi quy tắc bảo mật), hoặc **Tất cả loại**.
- **Tất cả hành động**: chọn một hành động cụ thể.
- **Từ ngày**, **Đến ngày**: khoảng thời gian.

Bấm **Tải thêm nhật ký cũ hơn** ở cuối trang để xem lùi về trước. Cuối bảng chọn được số dòng mỗi trang (10, 15, 30, 50).
