## 1. Tổng quan

Trang này mô tả hai luồng người dùng quan trọng của BKonnect:

- **Luồng 1:** Tạo tin báo mất đồ hoặc tin báo nhặt được đồ.
- **Luồng 2:** Yêu cầu nhận lại đồ thất lạc, nhận thông tin liên hệ sau khi được duyệt, tự thống nhất trao trả và xác nhận hoàn tất hai phía.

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

    H -- Found item --> I[Enter item info, location, storage & optional photo]
    H -- Lost item --> N[Enter item info, suspected location, time & optional photo]

    I --> R[Validate report information]
    N --> R
    R --> S{Information valid?}

    S -- No --> T[Highlight invalid/missing fields & keep entered data]
    T --> H

    S -- Yes --> U[Review report]
    U --> V{Confirm publication?}
    V -- No --> H
    V -- Yes --> W[Submit report]

    W --> X{Publication successful?}
    X -- No --> Y[Display error and allow retry]
    Y --> W
    X -- Yes --> AA[Display published report]
    AA --> AB([End])
```

### Các bước chính

1. Sinh viên mở BKonnect và đăng nhập bằng email trường.
2. Sinh viên chọn loại tin: báo mất đồ hoặc báo nhặt được đồ.
3. Sinh viên nhập các thông tin bắt buộc (loại đồ, mô tả, cơ sở, tòa nhà, thời gian) và ảnh minh họa tùy chọn.
4. Hệ thống kiểm tra tính hợp lệ của thông tin.
5. Sinh viên xem lại và xác nhận đăng tin.
6. Hệ thống đăng tin và hiển thị kết quả.

### Các luồng thay thế và xử lý lỗi

- **Đăng nhập thất bại:** Hệ thống hiển thị thông báo lỗi và cho phép sinh viên thử đăng nhập lại hoặc thoát.
- **Thông tin không hợp lệ hoặc còn thiếu:** Hệ thống chỉ rõ trường bị lỗi/thiếu, đưa người dùng quay lại vị trí cần sửa và **giữ nguyên các thông tin đã nhập**.
- **Đăng tin thất bại:** Hệ thống hiển thị thông báo lỗi và cho phép thử lại.
- **Hủy đăng tin:** Sinh viên có thể quay lại chỉnh sửa biểu mẫu thay vì tiếp tục đăng.

## 3. Luồng 2 — Yêu cầu nhận lại đồ, chia sẻ liên hệ và xác nhận trao trả

### Mục tiêu

Cho phép sinh viên cho rằng mình là chủ sở hữu của một đồ vật bị thất lạc gửi bằng chứng riêng, nhận thông tin liên hệ sau khi được người nhặt chấp nhận để tự thống nhất trao trả và xác nhận hoàn tất hai phía.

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

    D -- Yes --> G[Search or view suggested found-item reports]
    G --> H{Matching report found?}

    H -- No --> I[Change search criteria]
    I --> G

    H -- Yes --> J[View report details]
    J --> K[Select Request Item Return]
    K --> L[Enter private ownership evidence & optional photo]
    L --> M{Evidence valid?}

    M -- No --> M1[Highlight missing fields & keep entered data]
    M1 --> L

    M -- Yes --> N[Submit return request]
    N --> O{Submission successful?}

    O -- No --> P[Display error]
    P --> Q{Retry submission?}
    Q -- Yes --> N
    Q -- No --> Z

    O -- Yes --> R[Show Submitted / Pending status]
    R --> S{Finder reviews & accepts?}

    S -- No --> T[Notify rejection & close request]
    T --> Z

    S -- Yes --> U[Share contact info between both parties]
    U --> V[Coordinate handover externally & meet]
    V --> W{Handover successful?}

    W -- No --> X[Select Handover Failed & confirm consequence]
    X --> X2[Reopen post per MVP rules]
    X2 --> AB([End])

    W -- Yes --> Y[Finder confirms handed over & Owner confirms received]
    Y --> Y2{Both parties confirmed?}

    Y2 -- No --> Y3[Show waiting for the other party]
    Y3 --> Y

    Y2 -- Yes --> AA[Mark case as Completed]
    AA --> AB([End])
```

### Các bước chính

1. Sinh viên đăng nhập và tìm kiếm (hoặc xem gợi ý) các tin báo nhặt được đồ.
2. Sinh viên mở tin phù hợp và chọn chức năng yêu cầu nhận lại đồ.
3. Sinh viên cung cấp các đặc điểm riêng của đồ vật (và ảnh minh chứng tùy chọn).
4. Yêu cầu được gửi đi; hệ thống hiển thị trạng thái **Đã gửi / Đang chờ duyệt** để người nhặt xem xét.
5. Nếu người nhặt chấp nhận yêu cầu, hệ thống **chia sẻ thông tin liên hệ** để hai bên tự thỏa thuận thời gian và địa điểm gặp mặt ngoài ứng dụng.
6. Sau khi gặp mặt trao trả, người nhặt xác nhận **Đã giao** và người mất xác nhận **Đã nhận**. Trường hợp chỉ chuyển sang **Hoàn tất** khi cả hai phía đều xác nhận.

### Các luồng thay thế và xử lý lỗi

- **Không tìm thấy tin phù hợp:** Sinh viên thay đổi tiêu chí tìm kiếm và thực hiện tìm kiếm lại.
- **Thiếu thông tin bằng chứng:** Hệ thống chỉ rõ trường bắt buộc còn thiếu, cho phép sửa và giữ lại nội dung đã nhập.
- **Gửi yêu cầu thất bại:** Hệ thống hiển thị thông báo lỗi và cho phép gửi lại.
- **Yêu cầu bị từ chối:** Người gửi nhận thông báo từ chối và yêu cầu kết thúc (bài đăng vẫn mở cho các yêu cầu hợp lệ khác).
- **Mới có một phía xác nhận:** Hệ thống chưa đóng trường hợp mà hiển thị rõ trạng thái đang chờ phía còn lại xác nhận.
- **Bàn giao thất bại:** Người dùng chọn thao tác báo bàn giao không thành công, xem giải thích hệ quả, xác nhận thao tác và hệ thống mở lại bài đăng theo quy tắc MVP đã chốt.

## 4. Quy tắc tương tác và trạng thái

- Gửi yêu cầu thành công: hiển thị đã gửi và đang chờ duyệt.
- Người nhặt xem bằng chứng, chấp nhận hoặc từ chối.
- Sau khi chấp nhận: chia sẻ thông tin liên hệ để hai bên tự thống nhất trao trả.
- Người nhặt xác nhận đã giao; người mất xác nhận đã nhận.
- Chỉ hoàn tất khi cả hai bên xác nhận. Nếu mới có một bên, hiển thị chờ phía còn lại.
- Bàn giao thất bại: giải thích hệ quả, cho xác nhận thao tác và mở lại theo quy tắc đã chốt.
- Dữ liệu thiếu: chỉ rõ trường lỗi, cho sửa và giữ các thông tin đã nhập.

Các cải tiến liên quan được ghi tại [Usability Testing and Design Iteration](Usability-Testing-and-Design-Iteration).

## 5. Ghi chú và các giả định quan trọng

- Người dùng phải đăng nhập bằng email trường trước khi thực hiện các thao tác được mô tả trong hai luồng.
- Bằng chứng sở hữu và các đặc điểm riêng của đồ vật không được công khai trong tin đăng; chỉ hiển thị cho người nhặt khi xét duyệt yêu cầu.
- Tại một thời điểm, mỗi bài nhặt đồ chỉ có tối đa một yêu cầu ở trạng thái được chấp nhận và chia sẻ liên hệ.
- Các luồng và quy tắc trạng thái trên đã được cập nhật đồng bộ với phạm vi MVP và phiên bản thiết kế sau kiểm thử (Assignment 2).