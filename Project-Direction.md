# Project Direction

## 1. Project Overview

**Project Name:** BKonnect  
**Product Type:** Mobile Application – Lost & Found  
**Target Users:** Sinh viên Trường Đại học Bách khoa – ĐHQG-HCM (HCMUT)  
**Initial Scope:** Cơ sở 1 (Lý Thường Kiệt) và Cơ sở 2 (Dĩ An)

BKonnect là dự án ứng dụng di động hỗ trợ sinh viên HCMUT tìm kiếm và trao trả đồ vật thất lạc trong khuôn viên trường.

Dự án hướng đến xây dựng một nền tảng Lost & Found tập trung, cho phép sinh viên đăng thông tin đồ vật bị mất hoặc nhặt được, tìm kiếm bài đăng liên quan và kết nối để trao trả đồ vật thông qua quy trình xác minh quyền sở hữu.

Trong giai đoạn đầu, BKonnect tập trung phục vụ sinh viên HCMUT tại hai cơ sở, thay vì mở rộng ngay đến nhiều trường đại học hoặc cộng đồng bên ngoài.

## 2. Problem Statement

Trong quá trình học tập và sinh hoạt tại HCMUT, sinh viên có thể làm rơi hoặc bỏ quên những vật dụng cá nhân như thẻ sinh viên, thẻ xe, ví tiền, điện thoại và các thiết bị học tập.

Khi xảy ra tình huống này, sinh viên thường phải tự tìm kiếm, hỏi nhân viên bảo vệ hoặc lao công, nhờ bạn bè hỗ trợ hoặc đăng bài trên các hội nhóm Facebook và trang Confession của trường.

Tuy nhiên, các phương pháp hiện tại vẫn tồn tại những hạn chế:

- **Thông tin phân tán:** Các bài đăng tìm đồ hoặc nhặt được đồ xuất hiện trên nhiều nhóm khác nhau, khiến người mất và người nhặt khó tiếp cận thông tin của nhau.
- **Khó tìm kiếm theo địa điểm:** Thông tin về vị trí thất lạc chưa được tổ chức thống nhất theo cơ sở và tòa nhà.
- **Bài đăng dễ bị trôi:** Trên các nền tảng mạng xã hội, bài viết về đồ thất lạc có thể bị che khuất bởi nhiều nội dung không liên quan.
- **Thiếu quy trình xác minh thống nhất:** Việc xác định người nhận có phải chủ sở hữu thực sự hay không thường phụ thuộc vào cách xử lý của từng cá nhân.
- **Khó theo dõi kết quả trao trả:** Thông tin về việc món đồ đã được tìm thấy hoặc trao trả có thể không được cập nhật rõ ràng.

### Initial Survey Evidence

Nhóm đã thực hiện khảo sát ban đầu với 17 người tham gia.

| Nội dung khảo sát | Kết quả |
|---|---:|
| Từng thất lạc đồ ít nhất một lần | 14/17 (82,4%) |
| Nhận thấy việc thiếu kênh tập trung gây bất tiện | 13/17 (76,5%) |
| Chưa từng đăng bài tìm đồ trên các hội nhóm mạng xã hội | 11/17 (64,7%) |

Kết quả bước đầu cho thấy vấn đề thất lạc đồ và sự bất tiện trong quá trình tìm kiếm là những vấn đề đáng tiếp tục nghiên cứu.

Tuy nhiên, mẫu khảo sát còn nhỏ và tập trung chủ yếu tại cơ sở Dĩ An. Vì vậy, các kết quả này chưa đủ để kết luận về mức độ phổ biến của vấn đề trên toàn bộ HCMUT.

**Core Problem:**

Sinh viên HCMUT chưa có một quy trình tìm kiếm và trao trả đồ thất lạc đủ tập trung, thuận tiện và thống nhất. Thông tin bị phân tán giữa nhiều kênh, trong khi việc kết nối và xác minh quyền sở hữu vẫn còn những hạn chế cần giải quyết.

## 3. Target Users

BKonnect xác định **sinh viên HCMUT đang học tập và sinh hoạt tại CS1 và CS2** là nhóm người dùng mục tiêu chính.

Trong đó, có hai vai trò sử dụng quan trọng:

### 3.1. Students Who Lost Items

Sinh viên làm rơi hoặc bỏ quên đồ vật cá nhân trong khuôn viên trường.

**Nhu cầu chính:**

- Đăng thông tin đồ vật bị mất.
- Tìm kiếm đồ vật theo loại, đặc điểm và địa điểm.
- Kiểm tra những bài đăng nhặt được đồ phù hợp.
- Liên hệ với người nhặt được đồ.
- Thực hiện xác minh để nhận lại đồ vật.

### 3.2. Students Who Found Items

Sinh viên nhặt được đồ vật và muốn trả lại cho người sở hữu.

**Nhu cầu chính:**

- Đăng thông tin đồ vật nhặt được.
- Hỗ trợ tìm kiếm chủ sở hữu.
- Có quy trình kiểm tra thông tin trước khi trao trả.
- Hạn chế việc trao nhầm đồ cho người không phải chủ sở hữu.
- Cập nhật trạng thái khi món đồ đã được trả lại.

Hai nhóm người dùng có mối quan hệ trực tiếp với nhau. Giá trị của BKonnect phụ thuộc vào khả năng kết nối hiệu quả giữa người mất và người nhặt được đồ.

## 4. Usage Context and Current Behavior

### 4.1. Usage Context

Sinh viên có thể làm thất lạc đồ vật trong nhiều bối cảnh như:

- Khi học tại giảng đường hoặc phòng thí nghiệm.
- Khi sử dụng thư viện hoặc khu vực tự học.
- Khi tham gia hoạt động tại sân trường và các khu vực sinh hoạt chung.
- Khi di chuyển giữa các tòa nhà trong khuôn viên.

Người dùng có thể cần tìm kiếm thông tin ngay tại nơi phát hiện mất đồ hoặc đăng thông tin món đồ nhặt được khi đang di chuyển.

Đây là bối cảnh quan trọng để nhóm xem xét tính phù hợp của một ứng dụng di động.

### 4.2. Current User Behavior

Kết quả khảo sát cho thấy những phương pháp tìm kiếm phổ biến trong nhóm người tham gia bao gồm tự tìm đồ, hỏi bảo vệ hoặc lao công và sử dụng mạng xã hội.

Bên cạnh đó, các hội nhóm Facebook và trang Confession của sinh viên HCMUT hiện là những kênh có thể hỗ trợ đăng thông tin tìm kiếm hoặc trao trả đồ thất lạc.

Các kênh này có ưu điểm là quen thuộc, dễ tiếp cận và đã có cộng đồng người dùng. Tuy nhiên, chúng không được thiết kế chuyên biệt để quản lý toàn bộ quá trình tìm kiếm, xác minh và trao trả đồ vật.

Vì vậy, BKonnect không hướng đến thay thế hoàn toàn các kênh hiện tại mà tập trung nghiên cứu khả năng bổ sung một quy trình Lost & Found có cấu trúc và thuận tiện hơn.

## 5. Proposed Solution

Nhóm đề xuất phát triển BKonnect theo định hướng **Campus-first Lost & Found Platform**, ưu tiên nhu cầu và bối cảnh sử dụng của sinh viên HCMUT.

Các khả năng sản phẩm được đề xuất bao gồm:

### 5.1. Centralized Lost & Found Information

Tập trung các bài đăng mất đồ và nhặt được đồ trên cùng một nền tảng.

Người dùng có thể tra cứu thông tin theo danh mục và các đặc điểm của đồ vật thay vì phải tìm kiếm thủ công trên nhiều hội nhóm.

### 5.2. Campus-based Search

Tổ chức thông tin địa điểm dựa trên hai cơ sở và các tòa nhà của HCMUT.

Ví dụ, người dùng có thể khai báo hoặc tìm kiếm theo cơ sở, tòa nhà và khu vực liên quan để thu hẹp phạm vi tìm kiếm.

### 5.3. Lost and Found Matching

Hỗ trợ người dùng xác định các bài đăng có thông tin tương đồng giữa đồ vật bị mất và đồ vật nhặt được.

Trong phạm vi phù hợp, nhóm có thể triển khai cơ chế gợi ý hoặc thông báo khi xuất hiện bài đăng liên quan.

### 5.4. Ownership Verification

Đề xuất quy trình Claim để xác minh quyền sở hữu trước khi trao trả.

Một số đặc điểm nhận dạng quan trọng của đồ vật sẽ không được công khai. Người yêu cầu nhận lại đồ cần cung cấp thông tin hoặc bằng chứng phù hợp để người nhặt xác minh.

Quy trình này nhằm giảm nguy cơ nhận nhầm hoặc mạo danh, nhưng chưa thể loại bỏ hoàn toàn các rủi ro.

### 5.5. Item Status Tracking

Cho phép theo dõi và cập nhật trạng thái xử lý của bài đăng, chẳng hạn:

- Đang tìm kiếm / Chưa được trao trả.
- Đang xác minh.
- Đã trao trả.

Nhờ đó, người dùng có thể biết tình trạng của món đồ và hạn chế tiếp tục tìm kiếm những bài đăng đã được giải quyết.

Các chức năng trên thể hiện định hướng đề xuất. Phạm vi MVP chính thức sẽ được xác định sau khi nhóm đánh giá bằng chứng, mức độ ưu tiên và khả năng triển khai.

## 6. Project Objectives

### General Objective

Phát triển một nền tảng di động hỗ trợ sinh viên HCMUT tìm kiếm, kết nối và trao trả đồ thất lạc thông qua quy trình tập trung, thuận tiện và có cơ chế xác minh quyền sở hữu.

### Specific Objectives

1. Tìm hiểu các khó khăn thực tế của sinh viên HCMUT trong quá trình tìm kiếm và trao trả đồ thất lạc.
2. Xây dựng giải pháp hỗ trợ đăng và tìm kiếm thông tin đồ vật theo đặc điểm, cơ sở và tòa nhà.
3. Hỗ trợ kết nối giữa sinh viên làm mất đồ và sinh viên nhặt được đồ.
4. Đề xuất quy trình Claim giúp giảm nguy cơ nhận nhầm hoặc mạo danh chủ sở hữu.
5. Phát triển MVP có phạm vi phù hợp để kiểm thử với người dùng và thu thập phản hồi trong học kỳ.

## 7. Initial Evidence and Product Direction

Định hướng ban đầu của BKonnect được xây dựng từ ba nguồn thông tin:

**1. Workshop và thảo luận nhóm**

Nhóm xác định vấn đề thất lạc đồ trong khuôn viên trường, các phương pháp tìm kiếm hiện tại và những rủi ro liên quan đến quá trình trao trả.

**2. User Survey**

Khảo sát ban đầu với 17 phản hồi cung cấp thông tin về trải nghiệm mất đồ, hành vi tìm kiếm, thái độ đối với các cơ chế bảo mật và ý định trải nghiệm ứng dụng.

Đáng chú ý, 9/17 người trả lời (52,9%) cho biết chắc chắn sẽ cài đặt bản Beta của ứng dụng. Đây là tín hiệu quan tâm ban đầu nhưng chưa phản ánh hành vi sử dụng thực tế.

**3. Existing Solutions & Alternatives**

Nhóm tham khảo sáu giải pháp: Facebook Groups, iLost, Foundify, NotLost, CampusClaim và CampusFind.

Kết quả phân tích cho thấy cơ hội nghiên cứu một giải pháp tập trung vào cộng đồng HCMUT, hỗ trợ tìm kiếm theo địa điểm, xác minh quyền sở hữu và theo dõi trạng thái trao trả.

### Current Product Direction: Keep with Revisions

Dựa trên kết quả khảo sát ban đầu và phân tích các giải pháp hiện có, nhóm đề xuất tiếp tục phát triển BKonnect theo hướng **Keep with Revisions**.

Trong giai đoạn đầu, BKonnect tập trung vào sinh viên HCMUT tại CS1 và CS2, ưu tiên giải quyết vấn đề thông tin đồ thất lạc phân tán và thiếu quy trình tìm kiếm, xác minh, trao trả thống nhất.

Các chức năng được đề xuất sẽ tiếp tục được đánh giá và lựa chọn dựa trên nhu cầu người dùng, bằng chứng nghiên cứu và khả năng triển khai MVP trong học kỳ.

---

## References

- Assignment 1 – Product Discovery & Foundation.
- BKonnect – Workshop & Week 3 Project Notes.
- Khảo sát nhu cầu tìm kiếm và trao trả đồ thất lạc trong khuôn viên ĐH Bách khoa – Google Forms (17 responses).
- Existing Solutions & Alternatives – Phân tích từ phần của Sơn.
