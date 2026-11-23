# Design System and Prototype

## Final Design

Figma hiện tại là bản sau kiểm thử và đồng bộ hóa theo phạm vi MVP đã chốt của nhóm (gồm 57 màn hình thuộc 5 nhóm luồng: Tài khoản `A`, Người mất `M`, Người nhặt `N`, Đăng tin `P` và Quản lý bài `Q`).

- **Bản cuối (Page 04 — BKonnect Prototype):** [Figma — Page 04 (57 màn hình MVP)](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-9796)
- **Bộ design system chính thức:** Page 05 trong [file Figma BKonnect](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect) (đã nối 251 instance với bộ biến và thành phần cục bộ; xem ảnh tổng hợp tại Phụ lục C của báo cáo).
- **Prototype (Luồng bắt đầu tại màn Chọn vai):** [Figma Prototype — BKonnect](https://www.figma.com/proto/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10931&page-id=74%3A9796&scaling=min-zoom&content-scaling=fixed)

## Design System

Hệ thống thiết kế chuẩn bản nộp (Page 05) gồm **31 biến nền tảng**, **7 kiểu chữ**, **10 thành phần cơ sở** (tổng 16 thành phần tính cả biến thể và 2 bộ biến thể trạng thái):

- **Typography:** Font **Be Vietnam Pro** (hỗ trợ đầy đủ dấu tiếng Việt) với 7 cấp độ chuẩn: `Caption` (12/18 px), `Caption đậm` (12/18 px), `Body` (14/20 px), `Label` (14/20 px đậm), `Section` (16/24 px), `Title` (18/24 px) và `Detail title` (20/28 px). Toàn bộ 6 màn hình cốt lõi sau cải tiến có **0 lớp chữ dưới 12 px**.
- **Hệ màu theo vai trò (Color Tokens):**
  - **Xanh chính (`#083B7A`):** Nhận diện HCMUT, dùng cho hành động chính (độ tương phản trên nền trắng đạt `10.95:1`).
  - **Xanh phụ (`#00629F`):** Hành động hỗ trợ, không tranh chấp thị giác với nút chính.
  - **Nền & Bề mặt (`#F5F7FA` / `#FFFFFF`):** Phân nhóm nội dung bằng khoảng trắng; vùng chọn theo ngữ cảnh dùng `#EAF1FA`.
  - **Chữ & Viền:** Chữ chính `#182230`, chữ phụ `#475467` (tương phản `7.16:1`), đường viền `#CBD5E1`, lớp phủ modal `#182230` (58%).
  - **Màu trạng thái (luôn đi kèm nhãn chữ):** Thành công (`#087443` trên `#ECFDF3`), Cảnh báo (`#854D0E` trên `#FFFBEB`), Lỗi (`#B42318` trên `#FEF3F2`).
- **Khoảng cách & Kích thước chạm (Spacing & Touch Targets):**
  - Áp dụng lưới **4/8 px** (các bước `4, 8, 12, 16, 24, 32 px`), lề màn hình `16 px`, bo góc kiểm soát `8 px`.
  - Chiều cao nút chính `48 px`, nút *Nhận lại* `44 px`, ô chọn màu cao tối thiểu `44 px`.
- **Thành phần tái sử dụng & Trạng thái:**
  - Bộ thành phần chuẩn: `Button Primary`, `Button Claim`, `Input Text`, `Dropdown`, `Chip Default/Selected`, `Campus Tabs`, `Similarity Badge`, `Found Item Card`, `Bottom Navigation`.
  - Các mẫu trạng thái biểu mẫu (`Input Default/Error/Valid`, `Button Default/Loading/Disabled`) được chuẩn hóa phục vụ thiết kế tĩnh và bàn giao triển khai.

## Prototype

- **Điểm bắt đầu & Kịch bản mô phỏng:** Bắt đầu tại màn hình **Chọn vai** ([mở Prototype](https://www.figma.com/proto/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10931&page-id=74%3A9796&scaling=min-zoom&content-scaling=fixed)) với tình huống mẫu: *máy tính Casio fx-580VN X, Tòa H6, Cơ sở 2 (Dĩ An), 14/11/2026 · 14:15*. Người dùng chọn vai **Người mất (`M01`)** hoặc **Người nhặt (`N01`)**; việc chuyển vai giữ nguyên ngữ cảnh tình huống.
- **Các luồng chính đã thiết lập trên Page 04:**
  - **Tài khoản (`A` — 12 màn hình):** Đăng nhập bằng email trường ([D1](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-9912)), xử lý lỗi nhập liệu.
  - **Tìm kiếm & Gửi bằng chứng (`M` — 14 màn hình):** Trang chủ và bộ lọc theo cơ sở/loại đồ ([D2](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-9932)), nhập đặc điểm riêng và ảnh minh chứng tùy chọn ([D3](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10304)).
  - **Xét duyệt & Chia sẻ liên hệ (`N` — 11 màn hình):** Người nhặt xem bằng chứng, chấp nhận hoặc từ chối ([D4](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10440)), hiển thị thông tin liên hệ sau khi duyệt ([D5](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10475)), hoặc thông báo từ chối ([D6](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10462)).
  - **Xác nhận bàn giao hai phía:** Theo dõi xác nhận *Đã giao* / *Đã nhận* và chuyển sang trạng thái *Đã trao trả* khi cả hai phía xác nhận ([D7](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-10522)).
  - **Đăng & Quản lý bài (`P` — 9 màn hình, `Q` — 11 màn hình):** Biểu mẫu đăng tin chia theo nhóm ([D8](https://www.figma.com/design/FRXeyyjrLHzBwgK9oZdiw2/BKonnect?node-id=74-9958)), chỉnh sửa, đóng và mở lại bài khi bàn giao thất bại.
- **Trạng thái kiểm tra & Các phần chưa xác minh:**
  - **Đã đối chiếu cấu hình:** Nhóm đã rà soát đích đến của 254 tương tác trên bản thiết kế (bao gồm luồng gửi bằng chứng → chờ duyệt → chấp nhận/từ chối → chia sẻ liên hệ → xác nhận hai phía và hủy bàn giao → mở lại bài). Nút *Mô phỏng* thể hiện hành động giả lập của phía đối tác, không phải phản hồi máy chủ thật.
  - **Chưa xác minh:** Chưa thực hiện bấm kiểm tra toàn bộ các nhánh điều kiện/biến lúc chạy trực tiếp trong chế độ **Present** trên thiết bị thật (như cuộn trang trên form dài, thứ tự xác nhận ngược lại giữa hai bên, luồng email ngoài ứng dụng và toàn bộ nhánh báo lỗi nhập liệu).

## Validation

[Usability Testing and Design Iteration](Usability-Testing-and-Design-Iteration)