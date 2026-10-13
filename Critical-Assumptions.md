## 1. Overview

BKonnect được đề xuất nhằm hỗ trợ sinh viên HCMUT tìm kiếm và trao trả đồ thất lạc thông qua một nền tảng di động tập trung.

Tuy nhiên, tính khả thi và giá trị thực tế của dự án vẫn phụ thuộc vào một số giả định về nhu cầu, hành vi người dùng, khả năng thu hút cộng đồng và hiệu quả của các chức năng được đề xuất.

Việc xác định Critical Assumptions giúp nhóm nhận diện những yếu tố chưa chắc chắn có thể ảnh hưởng lớn đến định hướng sản phẩm, từ đó ưu tiên thu thập bằng chứng trước khi quyết định phạm vi MVP.

Các giả định dưới đây được xây dựng dựa trên tài liệu Workshop, khảo sát ban đầu với 17 người tham gia và phân tích giải pháp hiện có của nhóm.

## 2. Key Product Assumptions

### A1. Sinh viên HCMUT gặp khó khăn khi tìm kiếm đồ thất lạc qua các phương pháp hiện tại

**Assumption:** Các phương pháp tìm đồ hiện tại chưa đáp ứng đầy đủ nhu cầu tìm kiếm và trao trả đồ thất lạc của một bộ phận sinh viên HCMUT.

**Why it matters:** Nếu sinh viên không gặp khó khăn đáng kể với những phương pháp hiện tại, việc phát triển thêm một nền tảng Lost & Found riêng có thể không tạo ra đủ giá trị khác biệt.

**Existing Evidence:**

- 14/17 người khảo sát (82,4%) cho biết đã từng thất lạc đồ ít nhất một lần.
- 13/17 người (76,5%) đánh giá việc thiếu một kênh Lost & Found tập trung gây bất tiện ở những mức độ khác nhau.
- Các hội nhóm Facebook hiện là một trong những phương pháp tìm kiếm đồ thất lạc được nhóm xác định.

**Remaining Uncertainty:** Chưa xác định được mức độ phổ biến của vấn đề trên toàn bộ HCMUT, tần suất phát sinh thực tế và mức độ ảnh hưởng đến người dùng.

**Impact if False:** Nhóm cần xem xét thu hẹp vấn đề, tập trung vào những tình huống cụ thể hoặc đánh giá lại sự cần thiết của BKonnect.

**Current Assessment:** Có bằng chứng hỗ trợ ban đầu, cần tiếp tục nghiên cứu.

### A2. Sinh viên HCMUT sẵn sàng sử dụng BKonnect khi có nhu cầu

**Assumption:** Một bộ phận đủ lớn sinh viên HCMUT sẵn sàng truy cập, đăng thông tin và sử dụng BKonnect khi làm mất hoặc nhặt được đồ, thay vì chỉ sử dụng những phương pháp hiện tại.

**Why it matters:** BKonnect phụ thuộc vào sự tham gia của cả người mất và người nhặt được đồ. Nếu người dùng không sẵn sàng sử dụng, hệ thống sẽ thiếu dữ liệu để kết nối và khó mang lại giá trị thực tế.

**Existing Evidence:**

Khảo sát với 17 người tham gia ghi nhận:

- 9/17 người (52,9%) cho biết chắc chắn sẽ cài đặt bản Beta.
- 4/17 người (23,5%) chỉ cân nhắc cài đặt khi làm mất hoặc nhặt được đồ.
- 4/17 người (23,5%) muốn xem đánh giá từ bạn bè trước khi quyết định.

Kết quả cho thấy một mức độ quan tâm ban đầu đối với BKonnect.

**Remaining Uncertainty:** Ý định cài đặt chưa chứng minh người dùng sẽ thực sự cài đặt, đăng bài hoặc quay lại sử dụng. Ngoài ra, khảo sát chưa xác định rõ người dùng có ưu tiên BKonnect hơn Facebook hoặc website hay không.

**Impact if False:** Nhóm có thể cần điều chỉnh cách tiếp cận người dùng, giảm rào cản sử dụng, cân nhắc tích hợp với các kênh hiện có hoặc xem xét lại lựa chọn nền tảng.

**Current Assessment:** Có tín hiệu tích cực nhưng chưa được kiểm chứng bằng hành vi thực tế.

### A3. BKonnect có thể hình thành mạng lưới người dùng và dữ liệu đủ hữu ích

**Assumption:** BKonnect có thể thu hút đủ người mất và người nhặt được đồ cùng tham gia để tạo ra các bài đăng và kết quả tìm kiếm có giá trị.

**Why it matters:** Giá trị của BKonnect phụ thuộc vào sự kết nối giữa hai nhóm người dùng. Nếu có ít bài đăng hoặc số lượng người tham gia không đủ, người dùng khó tìm thấy thông tin phù hợp, từ đó có thể giảm động lực tiếp tục sử dụng ứng dụng.

**Existing Evidence:** Khảo sát cho thấy một số người tham gia quan tâm đến việc trải nghiệm BKonnect. Tuy nhiên, nhóm chưa có dữ liệu thực tế về số người đăng bài, tần suất bài đăng hoặc số trường hợp kết nối thành công.

**Remaining Uncertainty:** Chưa biết ứng dụng có thể duy trì lượng bài đăng hữu ích trong phạm vi CS1 và CS2 hay không.

**Impact if False:** Nhóm cần cân nhắc thu hẹp phạm vi thử nghiệm, triển khai theo từng cộng đồng nhỏ hoặc phối hợp với những kênh và đơn vị hỗ trợ tìm đồ hiện có.

**Current Assessment:** Rủi ro cao, chưa có đủ bằng chứng kiểm chứng.

### A4. Xác thực bằng email HCMUT là khả thi và được người dùng chấp nhận

**Assumption:** Sinh viên có thể và sẵn sàng sử dụng tài khoản email HCMUT để xác thực khi tham gia BKonnect.

**Why it matters:** Xác thực tài khoản là một trong những biện pháp được nhóm đề xuất nhằm tăng tính trách nhiệm và hỗ trợ xây dựng niềm tin trong quá trình kết nối, trao trả đồ vật.

**Existing Evidence:**

- 8/17 người (47,1%) hoàn toàn ủng hộ xác thực qua email trường.
- 8/17 người (47,1%) đồng ý nhưng mong muốn có thêm phương thức đăng nhập khác.
- 1/17 người (5,9%) cho rằng việc sử dụng email trường trên ứng dụng ngoài gây bất tiện.

**Remaining Uncertainty:** Chưa xác minh tính khả thi kỹ thuật của cơ chế xác thực, các điều kiện sử dụng tài khoản HCMUT và mức độ ảnh hưởng của quá trình đăng nhập đến trải nghiệm người dùng.

Đặc biệt, xác thực email trường không đồng nghĩa với việc đã xác minh quyền sở hữu đối với đồ vật.

**Impact if False:** Nhóm cần điều chỉnh phương thức xác thực hoặc thiết kế quy trình đăng nhập phù hợp hơn, đồng thời vẫn duy trì biện pháp bảo vệ cần thiết khi trao trả đồ.

**Current Assessment:** Có sự chấp nhận ban đầu từ người khảo sát, cần kiểm chứng về kỹ thuật và trải nghiệm.

### A5. Quy trình Claim có thể hỗ trợ hạn chế nhận nhầm hoặc mạo danh

**Assumption:** Việc yêu cầu người nhận cung cấp đặc điểm nhận dạng không công khai hoặc bằng chứng sở hữu có thể giúp người nhặt được đồ xác minh người nhận chính xác hơn.

**Why it matters:** Nếu không có cơ chế xác minh phù hợp, những đồ vật có giá trị có thể bị nhận nhầm hoặc bị người không phải chủ sở hữu yêu cầu nhận lại, ảnh hưởng đến niềm tin của cộng đồng.

**Existing Evidence:**

Trong số 16 người trả lời câu hỏi về cơ chế che giấu đặc điểm nhận dạng:

- 11/16 người (68,8%) đánh giá cơ chế này rất hợp lý và an toàn.
- 5/16 người (31,3%) cho rằng cơ chế hơi rườm rà nhưng có thể chấp nhận.

**Remaining Uncertainty:** Khảo sát mới phản ánh thái độ của người dùng đối với cơ chế đề xuất, chưa chứng minh quy trình Claim có thể ngăn ngừa mạo danh trong thực tế hoặc xử lý tốt các trường hợp không có bằng chứng sở hữu rõ ràng.

**Impact if False:** Nhóm cần điều chỉnh quy trình Claim, tăng cường hướng dẫn xác minh hoặc cân nhắc các phương án trao trả an toàn hơn.

**Current Assessment:** Được người trả lời khảo sát chấp nhận, nhưng hiệu quả thực tế chưa được kiểm chứng.

### A6. Matching và thông báo mang lại giá trị cho người dùng

**Assumption:** Việc gợi ý bài đăng có thông tin liên quan và gửi thông báo phù hợp có thể giúp sinh viên giảm công sức tìm kiếm và hạn chế bỏ lỡ thông tin đồ thất lạc.

**Why it matters:** Đây là những chức năng có tiềm năng tạo ra sự khác biệt giữa BKonnect và phương pháp tìm kiếm thủ công trên mạng xã hội.

**Existing Evidence:** Trong quá trình thảo luận và phân tích đối thủ, nhóm đã nhận diện các hạn chế tiềm năng của việc tìm kiếm qua nhiều hội nhóm, bao gồm thông tin phân tán và bài đăng dễ bị trôi.

**Remaining Uncertainty:** Chưa có đủ bằng chứng trực tiếp về mức độ cần thiết của thông báo, độ chính xác có thể đạt được khi matching và khả năng người dùng chấp nhận những gợi ý không hoàn toàn phù hợp.

**Impact if False:** Nhóm có thể ưu tiên chức năng tìm kiếm và lọc thông tin thủ công, đồng thời trì hoãn việc phát triển matching và thông báo tự động.

**Current Assessment:** Có cơ sở đề xuất từ phân tích vấn đề nhưng cần tiếp tục kiểm chứng.

## 3. Critical Assumption Prioritization

Nhóm đánh giá các giả định dựa trên hai tiêu chí chính:

- **Impact:** Mức độ ảnh hưởng đến giá trị và tính khả thi của BKonnect nếu giả định không đúng.
- **Uncertainty:** Mức độ chưa chắc chắn dựa trên những bằng chứng đã thu thập.

| **Assumption** | **Impact** | **Uncertainty** | **Priority** |
| --- | --- | --- | --- |
| A1 – Khó khăn với phương pháp hiện tại | High | Medium | High |
| A2 – Sẵn sàng sử dụng BKonnect | Very High | High | Critical |
| A3 – Hình thành mạng lưới đủ hữu ích | Very High | High | Critical |
| A4 – Xác thực email HCMUT | Medium | Medium | Medium |
| A5 – Hiệu quả của quy trình Claim | High | High | High |
| A6 – Giá trị của matching và thông báo | Medium | High | Medium |

Các mức đánh giá trên là nhận định định tính ban đầu của nhóm, không phải kết quả đo lường định lượng.

## 4. Selected Riskiest Assumption

### Selected Assumption: A2 – Sinh viên HCMUT sẵn sàng sử dụng BKonnect trong tình huống thực tế

Nhóm đề xuất ưu tiên kiểm chứng giả định A2.

**Assumption Statement:**

Sinh viên HCMUT khi làm mất hoặc nhặt được đồ sẽ sẵn sàng sử dụng BKonnect để đăng và tìm kiếm thông tin, thay vì chỉ tiếp tục sử dụng các phương pháp hiện tại.

### Why This Assumption Is Critical

Thứ nhất, BKonnect cần có người dùng thực sự tham gia đăng và tìm kiếm đồ vật thì mới tạo ra giá trị kết nối.

Thứ hai, khảo sát hiện tại mới cho biết ý định cài đặt, chưa phản ánh hành vi trong tình huống thực tế.

Thứ ba, nếu sinh viên không sẵn sàng thay đổi thói quen sử dụng, việc xây dựng thêm các tính năng nâng cao chưa chắc giải quyết được vấn đề cốt lõi.

Thứ tư, giả định này có liên hệ trực tiếp với A3, bởi khả năng hình thành mạng lưới người dùng phụ thuộc một phần vào việc người dùng có thực sự tham gia hay không.

### What Needs to Be Learned

Nhóm cần tìm hiểu:

- Sinh viên có sẵn sàng sử dụng một nền tảng Lost & Found riêng khi có nhu cầu thực tế hay không.
- Những yếu tố nào khiến sinh viên lựa chọn hoặc từ chối BKonnect.
- Người dùng có sẵn sàng thực hiện các thao tác đăng tin, tìm kiếm và xác minh hay không.
- Rào cản cài đặt ứng dụng có ảnh hưởng đáng kể đến khả năng sử dụng hay không.

### Possible Product Implications

**Nếu giả định được hỗ trợ bởi bằng chứng thực tế:**

Nhóm có cơ sở tiếp tục phát triển trải nghiệm Lost & Found tập trung dành cho sinh viên HCMUT.

**Nếu giả định chỉ được hỗ trợ một phần:**

Nhóm có thể điều chỉnh quy trình sử dụng, giảm thao tác không cần thiết hoặc thay đổi cách tiếp cận và thu hút người dùng.

**Nếu giả định bị phản bác:**

Nhóm cần xem xét lại cách cung cấp giải pháp, bao gồm khả năng tích hợp với những kênh hiện tại hoặc điều chỉnh định hướng sản phẩm.

**Nếu kết quả chưa đủ rõ ràng:**

Nhóm cần thu thập thêm bằng chứng trước khi đưa ra quyết định lớn đối với MVP.

Việc thiết kế phương pháp nghiên cứu, lựa chọn người tham gia, tiêu chí đánh giá và cách thu thập bằng chứng cụ thể sẽ được trình bày trong phần Evidence Plan.

## 5. Conclusion

Nhóm xác định A2 – sự sẵn sàng sử dụng BKonnect trong tình huống thực tế – là giả định quan trọng cần ưu tiên kiểm chứng.

Mặc dù khảo sát ban đầu ghi nhận 9/17 người chắc chắn muốn cài đặt bản Beta, kết quả này mới phản ánh ý định được khai báo, chưa xác nhận hành vi sử dụng thực tế.

Nếu sinh viên không sẵn sàng đăng tin hoặc tìm kiếm thông qua BKonnect, ứng dụng sẽ khó hình thành mạng lưới thông tin đủ hữu ích.

Do đó, nhóm cần kiểm chứng hành vi sử dụng thông qua Evidence Plan trước khi quyết định có nên giữ nguyên quy trình, giảm rào cản sử dụng hoặc điều chỉnh cách cung cấp giải pháp.