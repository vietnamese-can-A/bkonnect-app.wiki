
## 1. Purpose

BKonnect được định hướng phát triển thành ứng dụng di động nhằm hỗ trợ sinh viên HCMUT tìm kiếm và trao trả đồ thất lạc trong khuôn viên trường một cách thuận tiện.

Việc lựa chọn nền tảng di động không chỉ xuất phát từ yêu cầu môn học mà còn dựa trên đặc điểm của vấn đề, bối cảnh sử dụng và những khả năng mà thiết bị di động có thể hỗ trợ.

Tuy nhiên, nhóm nhận thức rằng website và các nền tảng mạng xã hội cũng có thể giải quyết một phần nhu cầu này. Vì vậy, việc phát triển ứng dụng di động cần mang lại lợi ích thực tế so với những giải pháp hiện có.

## 2. User Tasks and Usage Context

Sinh viên HCMUT thường xuyên di chuyển giữa giảng đường, thư viện, khu vực tự học và những địa điểm sinh hoạt khác trong khuôn viên trường.

Khi phát hiện mất hoặc nhặt được đồ, người dùng có thể cần thực hiện các thao tác ngay tại địa điểm xảy ra sự việc, bao gồm:

- Kiểm tra thông tin đồ vật bị mất hoặc nhặt được.
- Chụp ảnh và đăng thông tin đồ vật.
- Ghi nhận địa điểm và thời gian phát hiện.
- Tìm kiếm những bài đăng có đặc điểm liên quan.
- Nhận thông báo khi có thông tin phù hợp.
- Liên hệ và cập nhật trạng thái trao trả.

Những thao tác này thường mang tính ngắn hạn, phát sinh theo tình huống và có thể diễn ra khi người dùng đang di chuyển.

Do đó, điện thoại thông minh là thiết bị phù hợp để người dùng truy cập và thực hiện các thao tác cần thiết.

## 3. Mobile Capabilities and Benefits

### 3.1. Mobility and Immediate Access

Điện thoại thông minh là thiết bị cá nhân mà sinh viên có thể mang theo trong quá trình học tập và sinh hoạt.

Khi làm mất hoặc nhặt được đồ, người dùng có thể nhanh chóng truy cập BKonnect để tìm kiếm hoặc đăng thông tin mà không cần sử dụng máy tính.

Điều này đặc biệt phù hợp với bối cảnh khuôn viên HCMUT có nhiều tòa nhà và khu vực học tập khác nhau.

### 3.2. Camera Integration

Camera trên điện thoại giúp người nhặt được đồ chụp ảnh và đăng thông tin ngay khi phát hiện vật dụng thất lạc.

Việc sử dụng hình ảnh có thể hỗ trợ người dùng nhận biết và đối chiếu đặc điểm đồ vật.

Tuy nhiên, để hạn chế nguy cơ mạo danh nhận đồ, nhóm dự kiến không công khai toàn bộ những đặc điểm nhận dạng quan trọng.

### 3.3. Push Notifications

Một hạn chế có thể gặp khi tìm đồ qua Facebook là người dùng phải chủ động kiểm tra các bài đăng và có thể bỏ lỡ thông tin liên quan.

Ứng dụng di động có thể hỗ trợ push notification nhằm thông báo khi xuất hiện bài đăng có đặc điểm phù hợp hoặc khi trạng thái yêu cầu nhận đồ thay đổi.

Nếu được triển khai hiệu quả, cơ chế này có thể giúp người dùng giảm nhu cầu kiểm tra thông tin thủ công.

Tuy nhiên, lợi ích thực tế của thông báo phụ thuộc vào chất lượng dữ liệu, cơ chế matching và mức độ chấp nhận của người dùng.

### 3.4. Short and Contextual Interactions

Các thao tác chính của BKonnect như đăng tin, tìm kiếm, kiểm tra thông báo và cập nhật trạng thái có thể được thiết kế thành những quy trình ngắn.

Ứng dụng có thể tối ưu giao diện cho thao tác trên điện thoại, giúp người dùng thực hiện công việc nhanh chóng trong các tình huống thực tế.

### 3.5. Campus-specific Location Information

BKonnect dự kiến tổ chức dữ liệu địa điểm theo hai cơ sở và các tòa nhà của HCMUT.

Người dùng có thể lựa chọn vị trí liên quan khi đăng bài hoặc tìm kiếm đồ vật.

Ở giai đoạn MVP, nhóm ưu tiên lựa chọn địa điểm theo danh sách thay vì triển khai định vị GPS thời gian thực, nhằm giảm độ phức tạp và phù hợp với phạm vi dự án.

## 4. Comparison with Alternative Platforms

| Tiêu chí | Mobile App | Mobile Website | Facebook Groups |
| --- | --- | --- | --- |
| Truy cập khi di chuyển | Thuận tiện | Thuận tiện | Thuận tiện |
| Chụp và tải ảnh | Hỗ trợ | Có thể hỗ trợ | Hỗ trợ |
| Thông báo | Có thể triển khai push notification | Có thể hỗ trợ nhưng phụ thuộc trình duyệt và thiết bị | Có thông báo của nền tảng |
| Tìm kiếm theo cơ sở/tòa nhà | Có thể thiết kế chuyên biệt | Có thể thiết kế chuyên biệt | Phụ thuộc nội dung bài đăng |
| Quy trình Claim | Có thể xây dựng riêng | Có thể xây dựng riêng | Chủ yếu phụ thuộc người đăng và người nhận |
| Cài đặt ứng dụng riêng | Cần | Không cần | Thường sử dụng ứng dụng sẵn có |
| Tiếp cận cộng đồng hiện có | Cần xây dựng người dùng | Cần thu hút người truy cập | Có sẵn cộng đồng |

Từ bảng so sánh, có thể thấy nhiều chức năng của BKonnect cũng có thể triển khai trên website di động.

Vì vậy, lợi thế tiềm năng của ứng dụng không nằm ở một chức năng riêng lẻ mà ở khả năng kết hợp trải nghiệm sử dụng trên thiết bị cá nhân, thông báo và quy trình Lost & Found chuyên biệt trong một sản phẩm.

## 5. Mobile Constraints and Challenges

Bên cạnh những lợi ích, lựa chọn nền tảng di động cũng đặt ra một số hạn chế:

**Installation Barrier:** Người dùng cần cài đặt ứng dụng riêng. Đối với nhu cầu chỉ phát sinh thỉnh thoảng như thất lạc đồ, điều này có thể làm giảm mức độ sẵn sàng sử dụng.

**Network Dependency:** Những chức năng như đăng bài, tìm kiếm thông tin mới và đồng bộ trạng thái thường cần kết nối Internet.

**Notification Fatigue:** Nếu hệ thống gửi quá nhiều thông báo không liên quan, người dùng có thể tắt thông báo hoặc ngừng sử dụng ứng dụng.

**Development and Maintenance Cost:** Việc phát triển và duy trì ứng dụng di động có thể đòi hỏi nhiều công sức hơn so với một giải pháp web đơn giản.

**User Adoption:** Giá trị của BKonnect phụ thuộc vào số lượng người tham gia đăng thông tin đồ thất lạc. Ứng dụng có thể không hiệu quả nếu không hình thành được cộng đồng người dùng đủ lớn.

Những hạn chế này cần được xem xét trong quá trình xác định MVP và kiểm thử với sinh viên.

## 6. Initial Evidence and Uncertainties

Trong khảo sát ban đầu gồm 17 phản hồi:

- 9/17 người (52,9%) cho biết chắc chắn sẽ cài đặt bản Beta của BKonnect.
- 4/17 người (23,5%) chỉ cân nhắc cài đặt khi có nhu cầu.
- 4/17 người (23,5%) muốn xem đánh giá từ bạn bè trước khi quyết định.

Kết quả cho thấy một mức độ quan tâm ban đầu đối với ứng dụng, đồng thời phản ánh rằng không phải tất cả người tham gia đều sẵn sàng cài đặt ngay.

Tuy nhiên, khảo sát chưa cung cấp đủ bằng chứng để kết luận rằng sinh viên HCMUT ưu tiên sử dụng ứng dụng di động hơn mobile website hoặc Facebook.

Nhóm cần tiếp tục tìm hiểu mức độ sẵn sàng cài đặt và sử dụng BKonnect trong tình huống thực tế.

## 7. Conclusion

BKonnect được định hướng phát triển thành ứng dụng di động vì các tác vụ Lost & Found có thể phát sinh khi sinh viên đang di chuyển, cần chụp ảnh nhanh, tra cứu thông tin và nhận thông báo liên quan.

Ứng dụng di động có tiềm năng mang lại trải nghiệm thuận tiện và tập trung hơn cho những tác vụ này.

Tuy nhiên, mobile không phải nền tảng duy nhất có thể đáp ứng nhu cầu Lost & Found. Việc lựa chọn ứng dụng di động hiện là định hướng sản phẩm có cơ sở hợp lý, nhưng lợi ích vượt trội so với các nền tảng khác vẫn cần được kiểm chứng thông qua thử nghiệm và phản hồi người dùng.

Vì vậy, nhóm sẽ ưu tiên xây dựng MVP gọn nhẹ, tập trung vào các quy trình quan trọng và tiếp tục đánh giá mức độ phù hợp của nền tảng trong quá trình phát triển.