## 3.1. Primary User Goal

Giúp sinh viên HCMUT tìm kiếm và trao trả đồ vật thất lạc, có khả năng tìm kiếm theo khuôn viên trường và hỗ trợ xác minh quyền sở hữu.

## 3.2. Core Value Path

**Post → Search → Claim → Verify → Close**

1. **Post:** Sinh viên đăng thông tin đồ vật bị mất hoặc nhặt được.
2. **Search:** Người dùng tìm kiếm các bài có liên quan bằng từ khóa, danh mục và địa điểm.
3. **Claim:** Người cho rằng mình là chủ sở hữu gửi yêu cầu nhận lại đồ. Người tìm cần nhập vào một số thông tin liên quan đến đồ vật để xác minh tính trung thực trong trường hợp người nhặt yêu cầu.
4. **Verify:** Hệ thống xét duyệt dựa trên thông tin nhập từ cả 2 phía nhặt/tìm. Nếu đúng sẽ hiển thị địa chỉ cụ thể của đồ vật, thông tiên liên hệ của người nhặt.
5. **Close:** Người đăng cập nhật trạng thái khi đồ được tìm thấy hoặc trao trả.

MVP phải cho phép thực hiện toàn bộ quy trình này mà không cần tích hợp AI Matching, Push Notification hoặc Real-time Chat.

## 3.3. MVP In Scope

| Tính năng | Phạm vi triển khai trong MVP |
|---|---|
| Tài khoản và xác thực | Đăng ký, đăng nhập, khôi phục mật khẩu và xác thực email trường bằng dịch vụ có sẵn. |
| Đăng bài mất/nhặt đồ | Nhập loại đồ, mô tả, cơ sở, tòa nhà, thời gian hoặc khoảng thời gian và ảnh tùy chọn. |
| Quản lý bài cá nhân | Xem, sửa, đóng bài và theo dõi trạng thái. |
| Tìm kiếm và lọc | Tìm theo từ khóa, lọc theo loại đồ và cơ sở; xem chi tiết bài nhặt. |
| Matching cơ bản | Khi người dùng mở bài tìm, gợi ý bài nhặt dựa trên loại đồ, địa điểm, thời gian và từ khóa. |
| Claim và xác minh | Gửi bằng chứng riêng; người nhặt xem, chấp nhận hoặc từ chối. Mỗi món đồ chỉ có một Claim được chấp nhận tại một thời điểm. |
| Liên hệ và hoàn tất trao trả | Chia sẻ thông tin liên hệ sau khi chấp nhận; xác nhận đã giao/nhận và cập nhật bài liên quan. Cho phép mở lại nếu trao trả thất bại. |

## 3.4. MVP Out of Scope

| Tính năng loại trừ | Lý do |
|---|---|
| AI matching bằng hình ảnh, tìm kiếm vector | Tăng độ phức tạp và yêu cầu dữ liệu; cần kiểm chứng matching cơ bản trước. |
| Chat thời gian thực và trao đổi nhiều vòng trong Claim | MVP dùng bằng chứng gửi một lần và chia sẻ liên hệ sau khi chấp nhận. |
| Push notification và trung tâm thông báo riêng | Người dùng có thể kiểm tra trạng thái trực tiếp trong ứng dụng. |
| Matching chạy nền liên tục | Bản đầu tạo gợi ý khi người dùng mở bài tìm. |
| Bản đồ, GPS và chỉ đường | Sử dụng lựa chọn cơ sở, tòa nhà và mô tả địa điểm. |
| Lịch hẹn, đổi lịch và nhắc hẹn tự động | Hai bên tự thống nhất qua thông tin liên hệ. |
| SSO trường và xác minh giấy tờ | Chưa xác nhận khả năng tích hợp; MVP dùng xác thực email trường. |
| Lưu bài yêu thích, tùy chỉnh giao diện, dashboard nâng cao | Chưa cần thiết để hoàn thành luồng tìm và trao trả đồ. |

## 3.5. Major Risks and Unresolved Assumptions

| Rủi ro / Giả định | Ảnh hưởng và hướng kiểm chứng |
|---|---|
| Sinh viên có sẵn sàng sử dụng thêm một ứng dụng? | Nếu vẫn chỉ đăng trên các nhóm quen thuộc, hệ thống thiếu bài. Cần phỏng vấn và thử nghiệm với sinh viên mục tiêu. |
| Có đủ bài nhặt để matching hữu ích? | Ít dữ liệu làm giảm khả năng tìm thấy đồ. Cần thử nghiệm trong phạm vi nhỏ và ghi nhận số trường hợp có gợi ý phù hợp. |
| Matching theo quy tắc có đủ hiệu quả? | Mô tả thiếu hoặc địa điểm, thời gian không chính xác có thể khiến bỏ sót. Cần kiểm tra trên các cặp bài đã biết kết quả và giữ tìm kiếm thủ công làm phương án bổ trợ. |
| Bằng chứng có đủ để nhận đúng chủ sở hữu? | Email trường chỉ xác thực tài khoản, không chứng minh món đồ thuộc về người đó. Cần thử các tình huống nhận đúng, nhận nhầm và bằng chứng không đủ. |
| Người dùng có cập nhật sau khi trao trả? | Nếu không xác nhận, trạng thái và số liệu kết quả có thể sai. Cần quan sát trong thử nghiệm và phân biệt trường hợp một bên/hai bên đã xác nhận. |
| Thông tin riêng có được bảo vệ đúng? | Lộ bằng chứng hoặc thông tin liên hệ có thể tạo điều kiện nhận đồ gian dối. Cần kiểm thử quyền truy cập giữa các tài khoản. |

## 3.4. **Verify:** Người nhặt xem bằng chứng riêng và quyết định chấp nhận hoặc từ chối yêu cầu. Sau khi chấp nhận, hệ thống chia sẻ thông tin liên hệ. Mỗi món đồ chỉ có một yêu cầu được chấp nhận tại một thời điểm.
## 3.5. **Close:** Người nhặt xác nhận đã giao và người mất xác nhận đã nhận. Trường hợp hoàn tất khi cả hai xác nhận. Nếu trao trả thất bại, xử lý mở lại theo quy tắc MVP đã chốt.

## Assignment 2 Review

Nhóm giữ nguyên MVP từ Assignment 1. Các cải tiến sau kiểm thử tập trung vào hướng dẫn bằng chứng, phản hồi thao tác, trạng thái và phục hồi lỗi.

[Chi tiết kiểm thử và cải tiến](Usability-Testing-and-Design-Iteration)
