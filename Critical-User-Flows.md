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