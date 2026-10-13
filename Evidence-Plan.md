# Evidence Plan

## 1. Purpose

BKonnect hướng đến hỗ trợ sinh viên HCMUT tìm kiếm và trao trả đồ thất lạc thông qua một nền tảng tập trung.

Tuy nhiên, một số giả định về nhu cầu người dùng, mức độ sẵn sàng sử dụng ứng dụng, quy trình xác minh quyền sở hữu và tính hữu ích của các chức năng vẫn cần được kiểm chứng.

Evidence Plan xác định cách thu thập và đánh giá bằng chứng để hỗ trợ nhóm đưa ra quyết định về sản phẩm và phạm vi MVP.

## 2. Research Objectives

Kế hoạch nghiên cứu tập trung vào các mục tiêu sau:

1. Xác định những khó khăn phổ biến của sinh viên khi tìm kiếm và trao trả đồ thất lạc.
2. Tìm hiểu các phương pháp sinh viên đang sử dụng và những hạn chế của chúng.
3. Đánh giá mức độ quan tâm đối với một nền tảng Lost & Found dành riêng cho HCMUT.
4. Kiểm tra tính thuận tiện và đáng tin cậy của quy trình xác minh quyền sở hữu.
5. Xác định các chức năng nên được ưu tiên trong MVP.

## 3. Evidence Collection Plan

### E1. Validate the User Problem

**Research question:** Sinh viên gặp khó khăn gì khi tìm kiếm hoặc trao trả đồ thất lạc?

**Method:**
- Khảo sát sinh viên HCMUT.
- Phỏng vấn một số sinh viên từng mất đồ hoặc nhặt được đồ.
- Thu thập ví dụ về cách họ tìm kiếm và trao trả đồ trong thực tế.

**Evidence to collect:**
- Trải nghiệm thất lạc đồ.
- Các phương pháp tìm kiếm đã sử dụng.
- Khó khăn gặp phải trong quá trình tìm kiếm.
- Những nguyên nhân khiến việc trao trả không thành công hoặc mất nhiều thời gian.

**Decision supported:** Xác định vấn đề nào cần được ưu tiên giải quyết.

### E2. Validate User Adoption

**Research question:** Sinh viên có sẵn sàng sử dụng một nền tảng Lost & Found riêng hay không?

**Method:**
- Khảo sát ý định sử dụng.
- Phỏng vấn về động lực và rào cản khi sử dụng ứng dụng mới.
- Kiểm thử prototype với các tình huống tìm đồ và đăng đồ nhặt được.

**Evidence to collect:**
- Mức độ quan tâm đối với ứng dụng.
- Các yếu tố thúc đẩy hoặc cản trở việc sử dụng.
- Mức độ sẵn sàng đăng thông tin khi nhặt được đồ.
- Phản hồi sau khi người dùng thử các luồng chính.

**Decision supported:** Đánh giá liệu giải pháp có đủ giá trị để tiếp tục phát triển và thử nghiệm hay không.

### E3. Validate Ownership Verification

**Research question:** Người dùng có thể xác minh quyền sở hữu thuận tiện mà vẫn hạn chế nguy cơ nhận nhầm đồ hay không?

**Method:**
- Phỏng vấn về mức độ tin tưởng và lo ngại khi trao trả đồ.
- Xây dựng prototype cho quy trình Claim.
- Kiểm thử tình huống người yêu cầu nhận đồ phải cung cấp thông tin xác minh.

**Evidence to collect:**
- Khả năng hiểu các bước xác minh.
- Những loại thông tin người dùng có thể cung cấp.
- Mức độ lo ngại về quyền riêng tư.
- Các trường hợp có thể dẫn đến xác minh sai hoặc không đủ bằng chứng.

**Decision supported:** Điều chỉnh quy trình Claim và cách bảo vệ thông tin nhận dạng của đồ vật.

### E4. Validate Campus-based Search

**Research question:** Tìm kiếm theo cơ sở, tòa nhà và khu vực có giúp người dùng tìm được bài đăng liên quan dễ dàng hơn không?

**Method:**
- Phỏng vấn về cách sinh viên mô tả địa điểm thất lạc.
- Kiểm thử prototype tìm kiếm và lọc bài đăng.
- Quan sát cách người dùng lựa chọn các bộ lọc.

**Evidence to collect:**
- Các thông tin địa điểm người dùng thường nhớ.
- Mức độ dễ hiểu của các trường địa điểm.
- Khả năng tìm thấy bài đăng phù hợp.
- Các bộ lọc cần thiết và những bộ lọc ít giá trị.

**Decision supported:** Quyết định cấu trúc dữ liệu địa điểm và mức độ ưu tiên của chức năng tìm kiếm.

### E5. Validate Item Status Tracking

**Research question:** Những trạng thái nào cần thiết để người dùng theo dõi quá trình tìm kiếm và trao trả đồ?

**Method:**
- Phỏng vấn về các bước xử lý đồ thất lạc hiện tại.
- Kiểm thử các trạng thái dự kiến trên prototype.
- Thu thập phản hồi về việc cập nhật và theo dõi trạng thái.

**Evidence to collect:**
- Những thông tin người dùng muốn theo dõi.
- Các trạng thái dễ hiểu hoặc gây nhầm lẫn.
- Những tình huống cần cập nhật trạng thái.
- Các vấn đề khi món đồ chưa được trao trả thành công.

**Decision supported:** Xác định các trạng thái cần có trong MVP và quy tắc cập nhật tương ứng.

## 4. Existing Evidence

Nhóm hiện có khảo sát ban đầu với 17 người tham gia.

Một số kết quả được ghi nhận:

- 14/17 người từng thất lạc đồ ít nhất một lần.
- 13/17 người nhận thấy việc thiếu kênh tập trung gây bất tiện.
- 11/17 người chưa từng đăng bài tìm đồ trên các hội nhóm mạng xã hội.
- 9/17 người cho biết chắc chắn sẽ cài đặt bản Beta theo phần tổng hợp khảo sát.

Các kết quả này cung cấp tín hiệu ban đầu về vấn đề và sự quan tâm của người dùng. Tuy nhiên, quy mô mẫu nhỏ và tập trung chủ yếu tại cơ sở Dĩ An, nên chưa thể đại diện cho toàn bộ sinh viên HCMUT.

## 5. Evidence Evaluation Criteria

Nhóm sẽ xem xét bằng chứng dựa trên các tiêu chí:

- **Relevance:** Bằng chứng có trực tiếp trả lời câu hỏi nghiên cứu hay không.
- **Reliability:** Nguồn dữ liệu và phương pháp thu thập có đáng tin cậy hay không.
- **Representativeness:** Người tham gia có phản ánh được các nhóm người dùng mục tiêu hay không.
- **Consistency:** Kết quả có nhất quán giữa khảo sát, phỏng vấn và kiểm thử hay không.
- **Actionability:** Bằng chứng có đủ cụ thể để hỗ trợ quyết định sản phẩm hay không.

## 6. Research Limitations

Kế hoạch nghiên cứu cần lưu ý các hạn chế sau:

- Mẫu khảo sát hiện tại còn nhỏ.
- Người tham gia chủ yếu thuộc cơ sở Dĩ An.
- Ý định cài đặt không đồng nghĩa với hành vi sử dụng thực tế.
- Câu trả lời tự báo cáo có thể khác với hành vi trong tình huống thực tế.
- Các chức năng đề xuất cần được kiểm thử trước khi khẳng định tính hữu ích.

## 7. Expected Outcomes

Sau khi thực hiện các hoạt động nghiên cứu, nhóm kỳ vọng có thể:

1. Xác định những vấn đề Lost & Found cần ưu tiên.
2. Làm rõ nhu cầu của người mất đồ và người nhặt được đồ.
3. Điều chỉnh quy trình xác minh quyền sở hữu.
4. Xác định các chức năng có giá trị cao đối với người dùng.
5. Có đủ cơ sở để đưa ra quyết định về phạm vi MVP.

## 8. References

- Project Direction – BKonnect.
- Critical Assumptions – BKonnect.
- Khảo sát nhu cầu tìm kiếm và trao trả đồ thất lạc trong khuôn viên ĐH Bách khoa – Google Forms.