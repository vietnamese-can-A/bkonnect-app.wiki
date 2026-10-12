# Các luồng người dùng quan trọng — BKonnect

## 1. Tổng quan

Trang này mô tả hai luồng người dùng quan trọng của BKonnect:

- **Luồng 1:** Tạo tin báo mất đồ hoặc tin báo nhặt được đồ.
- **Luồng 2:** Yêu cầu nhận lại đồ thất lạc, liên hệ với người nhặt được và sắp xếp cuộc hẹn trao trả.

Cả hai luồng đều bắt đầu bằng việc xác thực người dùng. Các sơ đồ bao gồm luồng chính, các luồng thay thế và các bước xử lý lỗi.

## 2. Luồng 1 — Tạo tin báo mất đồ hoặc nhặt được đồ

### Mục tiêu

Cho phép sinh viên báo cáo đồ vật bị mất hoặc đăng thông tin về đồ vật mà mình nhặt được.

### Sơ đồ luồng

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Mở BKonnect]
    B --> C[Nhập thông tin đăng nhập]
    C --> D{Đăng nhập thành công?}

    D -- Không --> E[Hiển thị lỗi đăng nhập]
    E --> F{Thử đăng nhập lại?}
    F -- Có --> C
    F -- Không --> Z([Kết thúc])

    D -- Có --> G[Chọn loại tin đăng]
    G --> H{Loại tin?}

    H -- Tin nhặt được --> I[Chụp hoặc tải ảnh đồ vật lên]
    I --> J[Nhập tên đồ vật và danh mục]
    J --> K[Nhập địa điểm nhặt được]
    K --> L[Nhập nơi đang cất giữ đồ vật]
    L --> M[Mô tả đồ vật]

    H -- Tin báo mất --> N[Nhập thông tin đồ vật]
    N --> O[Nhập địa điểm nghi làm mất]
    O --> P[Nhập thời gian làm mất]
    P --> Q[Cung cấp bằng chứng sở hữu]

    M --> R[Kiểm tra thông tin tin đăng]
    Q --> R
    R --> S{Thông tin hợp lệ?}

    S -- Không --> T[Hiển thị lỗi kiểm tra]
    T --> G

    S -- Có --> U[Xem lại tin đăng]
    U --> V{Xác nhận đăng tin?}
    V -- Không --> G
    V -- Có --> W[Gửi tin đăng]

    W --> X{Đăng tin thành công?}
    X -- Không --> Y[Hiển thị lỗi và cho phép thử lại]
    Y --> W
    X -- Có --> AA[Hiển thị tin đăng đã được đăng]
    AA --> AB([Kết thúc])
```

### Các bước chính

1. Sinh viên mở BKonnect và đăng nhập.
2. Sinh viên chọn loại tin: báo mất đồ hoặc báo nhặt được đồ.
3. Sinh viên nhập các thông tin bắt buộc tương ứng với loại tin đã chọn.
4. Hệ thống kiểm tra tính hợp lệ của thông tin.
5. Sinh viên xem lại và xác nhận đăng tin.
6. Hệ thống đăng tin và hiển thị kết quả.

### Các luồng thay thế và xử lý lỗi

- **Đăng nhập thất bại:** Hệ thống hiển thị thông báo lỗi và cho phép sinh viên thử đăng nhập lại hoặc thoát.
- **Thông tin không hợp lệ hoặc còn thiếu:** Hệ thống xác định thông tin có vấn đề và yêu cầu sinh viên chỉnh sửa tin đăng.
- **Đăng tin thất bại:** Hệ thống hiển thị thông báo lỗi và cho phép thử lại.
- **Hủy đăng tin:** Sinh viên có thể quay lại biểu mẫu nhập tin thay vì tiếp tục đăng.

## 3. Luồng 2 — Yêu cầu nhận lại đồ và sắp xếp cuộc hẹn

### Mục tiêu

Cho phép sinh viên cho rằng mình là chủ sở hữu của một đồ vật bị thất lạc cung cấp bằng chứng, liên hệ với người nhặt được và sắp xếp cuộc hẹn để nhận lại đồ.

### Sơ đồ luồng

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Mở BKonnect]
    B --> C[Đăng nhập]
    C --> D{Đăng nhập thành công?}

    D -- Không --> E[Hiển thị lỗi đăng nhập]
    E --> F{Thử đăng nhập lại?}
    F -- Có --> C
    F -- Không --> Z([Kết thúc])

    D -- Có --> G[Tìm kiếm tin báo nhặt được đồ]
    G --> H{Tìm thấy tin phù hợp?}

    H -- Không --> I[Thay đổi tiêu chí tìm kiếm]
    I --> G

    H -- Có --> J[Xem chi tiết tin đăng]
    J --> K[Chọn yêu cầu nhận lại đồ]
    K --> L[Mô tả các đặc điểm riêng của đồ vật]
    L --> M[Chụp hoặc tải ảnh minh chứng lên]
    M --> N[Gửi yêu cầu nhận lại đồ]
    N --> O{Gửi yêu cầu thành công?}

    O -- Không --> P[Hiển thị thông báo lỗi]
    P --> Q{Thử gửi lại?}
    Q -- Có --> N
    Q -- Không --> Z

    O -- Có --> R[Chờ người nhặt được xem xét yêu cầu]
    R --> S{Yêu cầu được chấp nhận?}

    S -- Không --> T[Thông báo yêu cầu bị từ chối]
    T --> Z

    S -- Có --> U[Mở chức năng nhắn tin]
    U --> V[Đề xuất thời gian và địa điểm gặp mặt]
    V --> W{Hai bên đồng ý?}

    W -- Không --> X[Trao đổi và đề xuất lịch hẹn khác]
    X --> V

    W -- Có --> Y[Gặp mặt và trao trả đồ vật]
    Y --> AA[Xác nhận đã trao trả đồ vật]
    AA --> AB([Kết thúc])
```

### Các bước chính

1. Sinh viên đăng nhập và tìm kiếm các tin báo nhặt được đồ.
2. Sinh viên mở tin phù hợp và chọn chức năng yêu cầu nhận lại đồ.
3. Sinh viên cung cấp các đặc điểm riêng của đồ vật và ảnh minh chứng.
4. Yêu cầu được gửi để người nhặt được xem xét.
5. Nếu yêu cầu được chấp nhận, hai bên sử dụng chức năng nhắn tin để đề xuất thời gian và địa điểm gặp mặt.
6. Sau khi thống nhất, hai bên gặp nhau để trao trả đồ vật và xác nhận hoàn tất.

### Các luồng thay thế và xử lý lỗi

- **Không tìm thấy tin phù hợp:** Sinh viên thay đổi tiêu chí tìm kiếm và thực hiện tìm kiếm lại.
- **Gửi yêu cầu thất bại:** Hệ thống hiển thị thông báo lỗi và cho phép gửi lại.
- **Yêu cầu bị từ chối:** Sinh viên được thông báo và luồng kết thúc.
- **Hai bên chưa thống nhất lịch hẹn:** Hai bên tiếp tục trao đổi để đề xuất thời gian và địa điểm khác.

## 4. Ghi chú và các giả định quan trọng

- Người dùng phải đăng nhập trước khi thực hiện các thao tác được mô tả trong hai luồng.
- Bằng chứng sở hữu và các đặc điểm riêng của đồ vật không được công khai trong tin đăng.
- Việc người nhặt được chấp thuận yêu cầu và việc xác nhận hoàn tất trao trả là các bước quy trình được đề xuất, cần được nhóm xác nhận lại theo phạm vi MVP đã thống nhất.
- Các luồng này cần được cập nhật nếu nhóm thay đổi yêu cầu hoặc quyết định sản phẩm.