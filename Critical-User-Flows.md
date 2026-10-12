# Critical User Flows — BKonnect

## 1. Overview

This page describes two critical user flows of BKonnect:

- **Flow 1:** Creating a lost-item report or a found-item report.
- **Flow 2:** Requesting the return of a lost item, contacting the finder, and arranging a meeting.

Both flows begin with user authentication. The diagrams include the main path, alternative paths, and failure-handling steps.

## 2. Flow 1 — Create a Lost-Item or Found-Item Report

### Objective

Allow a student to report a lost item or publish information about an item they have found.

### Flow Diagram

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

### Main Steps

1. The student opens BKonnect and logs in.
2. The student chooses whether to report a lost item or a found item.
3. The student enters the required information for the selected report type.
4. The system validates the information.
5. The student reviews and confirms the report.
6. The system publishes the report and displays the result.

### Alternative and Failure Paths

- **Login failure:** The system displays an error and allows the student to retry or exit.
- **Invalid or missing information:** The system identifies the problem and asks the student to correct the report.
- **Publication failure:** The system displays an error and allows the student to retry.
- **Cancellation:** The student can return to the report form instead of publishing.

## 3. Flow 2 — Request Item Return and Arrange a Meeting

### Objective

Allow a student who believes they own a found item to provide evidence, contact the finder, and arrange a meeting to recover the item.

### Flow Diagram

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
    J --> K[Select request item return]
    K --> L[Describe private details of the item]
    L --> M[Take or upload supporting photo]
    M --> N[Submit return request]
    N --> O{Submission successful?}

    O -- No --> P[Display error]
    P --> Q{Retry submission?}
    Q -- Yes --> N
    Q -- No --> Z

    O -- Yes --> R[Wait for finder to review request]
    R --> S{Request accepted?}

    S -- No --> T[Notify student that request was rejected]
    T --> Z

    S -- Yes --> U[Open messaging feature]
    U --> V[Propose meeting time and location]
    V --> W{Both parties agree?}

    W -- No --> X[Discuss and propose another schedule]
    X --> V

    W -- Yes --> Y[Meet and return the item]
    Y --> AA[Confirm item has been returned]
    AA --> AB([End])
```

### Main Steps

1. The student logs in and searches for a found-item report.
2. The student opens a matching report and selects the item-return request option.
3. The student provides private details about the item and supporting photographic evidence.
4. The request is submitted for the finder to review.
5. If accepted, both parties use messaging to propose a meeting time and location.
6. Once both parties agree, they meet to return the item and confirm completion.

### Alternative and Failure Paths

- **No matching report:** The student changes the search criteria and tries again.
- **Request submission failure:** The system displays an error and allows retrying.
- **Request rejected:** The student is notified and the flow ends.
- **Meeting schedule disagreement:** Both parties continue discussing alternative times and locations.

## 4. Important Notes and Assumptions

- Users must log in before performing the actions described in these flows.
- Ownership evidence and private item details should not be exposed publicly in the report.
- Finder approval and final return confirmation are proposed workflow steps and must be confirmed against the agreed MVP scope.
- These flows should be updated if the team changes its requirements or product decisions.