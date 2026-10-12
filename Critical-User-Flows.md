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
    A([Start]) --> B[Open BKonnect]
    B --> C[Enter login credentials]
    C --> D{Login successful?}

    D -- No --> E[Display login error]
    E --> F{Retry login?}
    F -- Yes --> C
    F -- No --> Z([End])

    D -- Yes --> G[Choose report type]
    G --> H{Report type?}

    H -- Found item --> I[Take or upload item photo]
    I --> J[Enter item name and category]
    J --> K[Enter found location]
    K --> L[Enter item storage location]
    L --> M[Enter item description]

    H -- Lost item --> N[Enter item information]
    N --> O[Enter suspected lost location]
    O --> P[Enter time of loss]
    P --> Q[Provide ownership evidence]

    M --> R[Validate report information]
    Q --> R
    R --> S{Information valid?}

    S -- No --> T[Display validation errors]
    T --> G

    S -- Yes --> U[Review report]
    U --> V{Confirm publication?}
    V -- No --> G
    V -- Yes --> W[Submit report]

    W --> X{Publication successful?}
    X -- No --> Y[Display error and allow retry]
    Y --> W
    X -- Yes --> AA[Display published report]
    AA --> AB([End])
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
    A([Start]) --> B[Open BKonnect]
    B --> C[Log in]
    C --> D{Login successful?}

    D -- No --> E[Display login error]
    E --> F{Retry login?}
    F -- Yes --> C
    F -- No --> Z([End])

    D -- Yes --> G[Search found-item reports]
    G --> H{Matching report found?}

    H -- No --> I[Change search criteria]
    I --> G

    H -- Yes --> J[View report details]
    J --> K[Select Request Item Return]
    K --> L[Describe private item details]
    L --> M[Take or upload supporting photo]
    M --> N[Submit return request]
    N --> O{Submission successful?}

    O -- No --> P[Display error]
    P --> Q{Retry submission?}
    Q -- Yes --> N
    Q -- No --> Z

    O -- Yes --> R[Wait for finder to review request]
    R --> S{Request accepted?}

    S -- No --> T[Notify student of rejection]
    T --> Z

    S -- Yes --> U[Open messaging feature]
    U --> V[Propose meeting time and location]
    V --> W{Both parties agree?}

    W -- No --> X[Propose an alternative schedule]
    X --> V

    W -- Yes --> Y[Meet and return the item]
    Y --> AA[Confirm item return]
    AA --> AB([End])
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