# Design System and Prototype

## Final Design

Figma hiện tại là bản sau kiểm thử theo xác nhận của nhóm.
- Bản cuối (Page thiết kế chính): [Figma — BKonnect Final Design](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-9796)
- Bộ design system chính thức: [Gắn link page Design System trong Figma]
- Prototype (Luồng bắt đầu): [Figma Prototype — BKonnect](https://www.figma.com/proto/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10931&page-id=74%3A9796&scaling=min-zoom&content-scaling=fixed)

## Design System

Hệ thống giao diện BKonnect được đồng bộ giữa Figma và Landing Page với các quy chuẩn sau:

- **Typography:** Sử dụng font **Be Vietnam Pro** (các mức độ đậm: Regular 400, Medium 500, SemiBold 600, Bold 700, ExtraBold 800) tối ưu hiển thị tiếng Việt.
- **Bảng màu (Color Palette):**
  - Màu chủ đạo (Primary): `#0063A9` (Hover/Dark: `#004E87`, Nền nhấn nhẹ/Soft: `#EAF4FA`)
  - Màu tiêu đề & tương phản đậm (Navy): `#0F2544`
  - Màu chữ nội dung: `#1E293B` (Chữ phụ/Muted: `#475569`)
  - Màu nền & viền: Nền trắng `#FFFFFF`, nền phụ `#F5F9FC`, đường viền `#D6E4F0`
- **Bo góc & Đổ bóng (Spacing, Radius & Elevation):**
  - Bo góc: `18px` (Card thông tin lớn), `12px` (Card bài đăng/tính năng), `10px` (Nút bấm), `999px` (Nhãn/Pill tag).
  - Đổ bóng: `0 4px 14px rgba(15, 37, 68, 0.06)` cho thẻ nội dung và `0 18px 40px rgba(15, 37, 68, 0.12)` cho khung thiết bị.
- **Thành phần tái sử dụng (Components) & Trạng thái:**
  - Nút bấm (`Primary`, `Outline`, trạng thái mặc định/hover/focus).
  - Thanh tìm kiếm, bộ lọc cơ sở (Cơ sở 1 — Lý Thường Kiệt, Cơ sở 2 — Dĩ An) và danh mục đồ vật.
  - Thẻ bài đăng mất/nhặt, biểu mẫu nhập bằng chứng sở hữu (phân biệt rõ trường bắt buộc và ảnh tùy chọn).
  - Nhãn trạng thái quy trình trao trả: *Đã gửi / Chờ duyệt*, *Đã chấp nhận (Chia sẻ liên hệ)*, *Đã giao / Đã nhận (Chờ phía còn lại)*, *Hoàn tất* và thao tác *Bàn giao không thành công*.

*(Lưu ý: Nếu file Figma có nhiều hơn một page nháp/thư viện cũ, nhóm chỉ áp dụng bộ chuẩn trên cho bản thiết kế cuối.)*

## Prototype

- **Điểm bắt đầu & Cách chọn vai:** Mở từ [luồng bắt đầu Prototype](https://www.figma.com/proto/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10931&page-id=74%3A9796&scaling=min-zoom&content-scaling=fixed) với kịch bản tình huống tìm lại **máy tính Casio tại Tòa H6, Cơ sở 2**. Người dùng chọn vai **Người mất** hoặc **Người nhặt** để trải nghiệm luồng tương ứng.
- **Các luồng chính trong Prototype:**
  - **Tìm kiếm & Lọc bài:** Tìm theo từ khóa, danh mục và cơ sở tại Trang chủ; xem chi tiết bài nhặt.
  - **Gửi bằng chứng (Claim):** Nhập đặc điểm nhận dạng riêng, đính kèm ảnh minh chứng tùy chọn và theo dõi trạng thái đã gửi/chờ duyệt.
  - **Xét duyệt & Chia sẻ liên hệ:** Người nhặt xem bằng chứng, chấp nhận/từ chối yêu cầu và mở thông tin liên hệ sau khi duyệt.
  - **Xác nhận bàn giao hai phía & Mở lại:** Xác nhận đã giao/đã nhận, hiển thị trạng thái chờ phía còn lại và xử lý mở lại khi bàn giao thất bại.
  - **Đăng & Quản lý bài:** Tạo tin báo mất/nhặt, chỉnh sửa và đóng bài.
- **Giới hạn mô phỏng & Phần chưa xác minh:**
  - Dữ liệu bài đăng và ảnh minh họa sử dụng dữ liệu mẫu cố định nên chưa kiểm thử được thuật toán matching theo dữ liệu nhập tự do.
  - Việc chuyển đổi giữa hai vai và trạng thái xác nhận của phía đối tác được mô phỏng qua kịch bản thiết kế sẵn.
  - Các luồng phụ như đăng ký/khôi phục mật khẩu qua email trường chưa được kiểm thử đầy đủ trong phiên bản Present hiện tại.

## Validation

[Usability Testing and Design Iteration](Usability-Testing-and-Design-Iteration)