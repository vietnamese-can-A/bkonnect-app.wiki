# Critical Assumptions

## 1. Purpose

BKonnect được đề xuất nhằm hỗ trợ sinh viên HCMUT tìm kiếm và trao trả đồ thất lạc thông qua một nền tảng tập trung.

Tuy nhiên, trước khi hoàn thiện sản phẩm, nhóm cần xác định những giả định quan trọng liên quan đến nhu cầu người dùng, hành vi sử dụng, quy trình xác minh quyền sở hữu và tính khả thi của giải pháp.

Các giả định dưới đây cần được kiểm chứng bằng khảo sát, phỏng vấn hoặc kiểm thử MVP.

## 2. User Problem Assumptions

### A1. Students Frequently Experience Lost-item Problems

Sinh viên HCMUT gặp tình huống làm mất hoặc nhặt được đồ trong quá trình học tập và sinh hoạt tại trường.

**Evidence available:** Trong khảo sát ban đầu, 14/17 người tham gia cho biết từng thất lạc đồ ít nhất một lần.

**What remains uncertain:** Kết quả từ mẫu nhỏ này chưa xác định được tần suất thất lạc đồ của toàn bộ sinh viên HCMUT.

### A2. Existing Search Channels Are Inconvenient

Việc tìm kiếm thông tin trên nhiều kênh khác nhau gây bất tiện cho sinh viên.

**Evidence available:** 13/17 người tham gia khảo sát cho biết việc thiếu một kênh tập trung gây bất tiện.

**What remains uncertain:** Cần tìm hiểu cụ thể những khó khăn phổ biến nhất và mức độ ảnh hưởng của chúng đến khả năng tìm lại đồ.

## 3. User Adoption Assumptions

### A3. Students Are Willing to Use a Dedicated Lost & Found Platform

Sinh viên sẵn sàng sử dụng một nền tảng riêng để đăng và tìm kiếm thông tin đồ thất lạc.

**Evidence available:** 9/17 người tham gia cho biết chắc chắn sẽ cài đặt bản Beta theo phần tổng hợp khảo sát của nhóm.

**What remains uncertain:** Ý định cài đặt chưa chứng minh hành vi sử dụng thực tế, tần suất quay lại hoặc khả năng duy trì cộng đồng người dùng.

### A4. Students Who Find Items Are Willing to Post Them

Sinh viên nhặt được đồ sẵn sàng đăng thông tin lên BKonnect để tìm chủ sở hữu.

**Evidence available:** Project Direction xác định đây là một nhóm người dùng mục tiêu.

**What remains uncertain:** Tài liệu hiện tại chưa cung cấp bằng chứng cụ thể về tỷ lệ người nhặt đồ sẵn sàng đăng bài trên ứng dụng.

## 4. Ownership Verification Assumptions

### A5. Users Can Provide Sufficient Ownership Evidence

Người yêu cầu nhận lại đồ có thể cung cấp thông tin hoặc bằng chứng đủ để người nhặt xác minh quyền sở hữu.

**Rationale:** Quy trình Claim được đề xuất để hạn chế việc nhận nhầm đồ hoặc mạo danh chủ sở hữu.

**What remains uncertain:** Nhóm cần xác định loại bằng chứng phù hợp với từng loại đồ vật và cách xử lý trường hợp bằng chứng không rõ ràng.

### A6. Privacy Can Be Preserved During Verification

Việc xác minh quyền sở hữu có thể thực hiện mà không cần công khai toàn bộ đặc điểm nhận dạng quan trọng của đồ vật.

**Rationale:** Một số thông tin nhận dạng nên được giữ riêng để hỗ trợ quá trình xác minh.

**What remains uncertain:** Nhóm cần kiểm thử cách cung cấp bằng chứng và trao đổi thông tin sao cho thuận tiện mà vẫn hạn chế nguy cơ lộ thông tin cá nhân.

## 5. Product Functionality Assumptions

### A7. Campus-based Search Helps Users Find Relevant Items

Tổ chức bài đăng theo cơ sở, tòa nhà và khu vực giúp sinh viên thu hẹp phạm vi tìm kiếm.

**Rationale:** BKonnect có phạm vi ban đầu tại CS1 và CS2.

**What remains uncertain:** Cần xác định mức độ chi tiết của địa điểm và các bộ lọc thực sự hữu ích với người dùng.

### A8. Status Tracking Improves the Return Process

Việc cập nhật trạng thái bài đăng giúp người dùng theo dõi tiến trình xử lý và hạn chế tìm kiếm những món đồ đã được trao trả.

**Rationale:** Project Direction đề xuất các trạng thái như đang tìm kiếm, đang xác minh và đã trao trả.

**What remains uncertain:** Cần xác định các trạng thái cần thiết, người có quyền cập nhật và cách xử lý các trường hợp trao trả không thành công.

## 6. Assumption Validation Priorities

Nhóm nên ưu tiên kiểm chứng các giả định có thể ảnh hưởng lớn đến giá trị cốt lõi của sản phẩm.

1. **Problem validation:** Sinh viên có thực sự gặp khó khăn đáng kể với các kênh tìm kiếm hiện tại hay không.
2. **Adoption validation:** Cả người mất đồ và người nhặt được đồ có sẵn sàng tham gia cùng nền tảng hay không.
3. **Verification validation:** Quy trình Claim có đủ rõ ràng, thuận tiện và đáng tin cậy hay không.
4. **Feature validation:** Tìm kiếm theo địa điểm và theo dõi trạng thái có cải thiện trải nghiệm hay không.

## 7. Conclusion

Các giả định trên hình thành cơ sở cho kế hoạch nghiên cứu và phát triển MVP của BKonnect.

Những bằng chứng hiện có là dữ liệu ban đầu từ khảo sát 17 người và định hướng sản phẩm của nhóm. Các giả định chưa được kiểm chứng cần tiếp tục được đánh giá trước khi nhóm đưa ra quyết định cuối cùng về phạm vi sản phẩm.