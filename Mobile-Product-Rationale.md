# Mobile Product Rationale

## 1. Product Context

BKonnect là nền tảng Lost & Found hướng đến sinh viên Trường Đại học Bách khoa – ĐHQG-HCM (HCMUT), với phạm vi ban đầu tại Cơ sở 1 (Lý Thường Kiệt) và Cơ sở 2 (Dĩ An).

Trong quá trình học tập và sinh hoạt tại trường, sinh viên có thể làm thất lạc hoặc nhặt được các vật dụng cá nhân. Khi đó, họ cần một cách thuận tiện để đăng thông tin, tìm kiếm bài đăng liên quan và kết nối với người còn lại.

Các phương pháp hiện tại như tự tìm kiếm, hỏi bảo vệ hoặc lao công, nhờ bạn bè và đăng bài trên mạng xã hội vẫn có thể hỗ trợ quá trình này. Tuy nhiên, thông tin thường nằm ở nhiều nơi và chưa được tổ chức thành một quy trình Lost & Found thống nhất.

## 2. Why a Mobile Application?

BKonnect được định hướng phát triển dưới dạng ứng dụng di động vì phù hợp với bối cảnh sử dụng của sinh viên trong khuôn viên trường.

### 2.1. Convenient Access

Sinh viên có thể cần tìm kiếm hoặc đăng thông tin đồ thất lạc ngay khi phát hiện mất đồ hoặc nhặt được đồ.

Ứng dụng di động tạo điều kiện để người dùng truy cập các chức năng Lost & Found trên thiết bị cá nhân mà không cần phụ thuộc vào máy tính.

### 2.2. Support for On-campus Usage

Sinh viên di chuyển giữa giảng đường, phòng thí nghiệm, thư viện và các khu vực sinh hoạt chung.

Một ứng dụng di động có thể hỗ trợ người dùng tra cứu và cập nhật thông tin trong những tình huống này, đồng thời cho phép tổ chức dữ liệu theo cơ sở, tòa nhà và khu vực.

### 2.3. Centralized Information

Thay vì phải tìm kiếm bài đăng trên nhiều hội nhóm, người dùng có thể truy cập thông tin đồ thất lạc trên cùng một nền tảng.

Việc tập trung thông tin giúp tạo cơ sở cho các chức năng tìm kiếm, lọc bài đăng và theo dõi trạng thái xử lý.

### 2.4. Support for the Return Process

Quá trình trao trả đồ có thể cần nhiều bước, từ tìm kiếm bài đăng, liên hệ, xác minh quyền sở hữu đến thống nhất cách nhận lại đồ.

Ứng dụng di động có thể cung cấp một nơi thống nhất để người dùng thực hiện và theo dõi các bước này.

## 3. Alternatives Considered

### 3.1. Social Media Groups

Các hội nhóm Facebook và trang Confession có ưu điểm là quen thuộc, dễ tiếp cận và đã có cộng đồng người dùng.

Tuy nhiên, bài đăng về đồ thất lạc có thể bị trôi giữa các nội dung khác. Thông tin cũng không nhất thiết được tổ chức theo địa điểm, trạng thái hoặc quy trình xác minh thống nhất.

### 3.2. Manual Search and Asking for Help

Sinh viên có thể tự tìm kiếm tại khu vực nghi ngờ làm mất đồ, hỏi bạn bè hoặc liên hệ bảo vệ và lao công.

Những phương pháp này vẫn có giá trị, nhưng phụ thuộc vào thời gian, địa điểm và khả năng tiếp cận người có thông tin.

### 3.3. A Web-based Platform

Một nền tảng web cũng có thể tập trung thông tin và cung cấp các chức năng tìm kiếm, đăng bài.

Tuy nhiên, nhóm lựa chọn định hướng ứng dụng di động để ưu tiên khả năng truy cập trong bối cảnh sinh viên di chuyển và sử dụng thiết bị cá nhân.

Đây là lựa chọn định hướng ban đầu; mức độ phù hợp cần được kiểm chứng thêm với người dùng.

## 4. Rationale Summary

Ứng dụng di động được lựa chọn làm định hướng cho BKonnect vì:

- Phù hợp với bối cảnh sinh viên sử dụng trong khuôn viên trường.
- Hỗ trợ truy cập nhanh khi cần đăng hoặc tìm đồ thất lạc.
- Tạo một nơi tập trung thông tin Lost & Found.
- Có thể hỗ trợ quy trình liên hệ, xác minh và theo dõi trao trả.
- Phù hợp với phạm vi thử nghiệm ban đầu trong cộng đồng HCMUT.

## 5. Limitations and Assumptions

Việc lựa chọn ứng dụng di động không đảm bảo rằng sinh viên sẽ cài đặt hoặc sử dụng BKonnect thường xuyên.

Một số vấn đề cần tiếp tục kiểm chứng:

- Sinh viên có sẵn sàng cài đặt một ứng dụng riêng cho nhu cầu Lost & Found hay không.
- Tần suất thất lạc đồ có đủ để tạo động lực quay lại ứng dụng hay không.
- Người nhặt được đồ có sẵn sàng đăng thông tin lên nền tảng hay không.
- Ứng dụng có thể thu hút đủ người dùng tại cả CS1 và CS2 hay không.
- Một nền tảng web hoặc giải pháp tích hợp với kênh hiện có có thể phù hợp hơn hay không.

## 6. Conclusion

BKonnect lựa chọn ứng dụng di động làm nền tảng phát triển ban đầu nhằm hỗ trợ sinh viên HCMUT tìm kiếm và trao trả đồ thất lạc thuận tiện hơn trong khuôn viên trường.

Lựa chọn này xuất phát từ bối cảnh sử dụng và định hướng sản phẩm của nhóm. Tính phù hợp thực tế cần được đánh giá thông qua nghiên cứu người dùng và kiểm thử MVP.

## 7. References

- Project Direction – BKonnect.
- Khảo sát nhu cầu tìm kiếm và trao trả đồ thất lạc trong khuôn viên ĐH Bách khoa – Google Forms.
- Existing Solutions & Alternatives – Tài liệu phân tích đối thủ của nhóm.