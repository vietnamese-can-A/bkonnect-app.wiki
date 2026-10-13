# BKonnect – Phân tích đối thủ và quyết định sản phẩm

## 1. Mục tiêu nghiên cứu

Đánh giá ít nhất 5 giải pháp Lost & Found hoặc phương án thay thế; so sánh chức năng, ưu điểm, hạn chế và cơ hội phát triển sản phẩm; đánh giá bằng chứng và đề xuất quyết định sản phẩm cho BKonnect tại HCMUT (CS1 và CS2).

## 2. Existing Solutions & Alternatives

### 2.1. Facebook Groups và các nhóm/confession HCMUT

- **Chức năng:** Đăng bài, ảnh, bình luận, chia sẻ, tìm kiếm.
- **Ưu điểm:** Quen thuộc, miễn phí, cộng đồng sẵn có.
- **Hạn chế:** Bài đăng phân tán giữa các nhóm, dễ trôi, không có quy trình xác minh Claim hay theo dõi trao trả chuẩn hóa.
- **Cơ hội cải tiến:** Tập trung dữ liệu và trạng thái trên một hệ thống theo khuôn viên.

### 2.2. iLost

- **Chức năng:** Tra cứu đồ nhặt được, gửi yêu cầu nhận lại và mô tả đặc điểm nhận dạng.
- **Ưu điểm:** Quy trình Claim chuyên biệt.
- **Hạn chế:** Thiên về tổ chức quản lý đồ thất lạc; chưa xác minh tích hợp HCMUT.
- **Cơ hội cải tiến:** Báo mất/nhặt trực tiếp giữa thành viên HCMUT.

### 2.3. Foundify

- **Chức năng:** Đăng đồ mất/nhặt, hỗ trợ cộng đồng và tổ chức quản lý đồ.
- **Ưu điểm:** Hướng đến thiết bị di động, có nhiều tình huống sử dụng.
- **Hạn chế:** Không tối ưu riêng CS1/CS2; các chức năng ngoài Lost & Found có thể làm loãng trọng tâm.
- **Cơ hội cải tiến:** Trải nghiệm campus-first.

### 2.4. NotLost

- **Chức năng:** Quản lý đồ thất lạc cho tổ chức, nhận diện/gợi ý khớp, quy trình xử lý.
- **Ưu điểm:** Nghiệp vụ và truy vết tốt.
- **Hạn chế:** Định hướng tổ chức; cần đánh giá chi phí và tính phù hợp khi triển khai.
- **Cơ hội cải tiến:** Quy trình nhẹ, trao trả ngang hàng trong cộng đồng HCMUT.

### 2.5. CampusClaim

- **Chức năng được giới thiệu:** Tìm kiếm theo tòa nhà/ngày/danh mục, thông báo khớp, xác minh và dashboard.
- **Ưu điểm:** Định hướng đại học, tương đồng với BKonnect.
- **Hạn chế:** Phụ thuộc quy trình tiếp nhận của đơn vị quản lý; chưa có bằng chứng áp dụng tại HCMUT.
- **Cơ hội cải tiến:** Xác thực thành viên HCMUT và trao trả giữa hai cơ sở.

### 2.6. CampusFind

- **Chức năng mô tả:** Firebase Authentication, đăng tin, lọc, matching và Claim.
- **Ưu điểm:** Tham khảo cách xây dựng MVP Flutter/Firebase.
- **Hạn chế:** Mã nguồn không chứng minh hiệu quả vận hành hay mức độ chấp nhận của người dùng.
- **Cơ hội cải tiến:** Kiểm chứng và triển khai thực tế ở HCMUT.

## 3. So sánh tính năng và xác định cơ hội phát triển BKonnect

| Tiêu chí | Facebook | iLost | Foundify | NotLost | CampusClaim | CampusFind | BKonnect* |
|---|---:|---:|---:|---:|---:|---:|---:|
| Đăng tin mất/nhặt | ✓ | △ | ✓ | ✓ | △ | ✓ | ✓ |
| Tìm kiếm/lọc | △ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Email HCMUT | — | — | — | — | — | — | ✓ |
| Vị trí tòa nhà | △ | △ | △ | ✓ | ✓ | △ | ✓ |
| Xác minh Claim | — | ✓ | — | △ | ✓ | △ | ✓ |
| Gợi ý khớp đồ | — | — | — | ✓ | ✓ | ✓ | ✓ |
| Tối ưu CS1/CS2 | — | — | — | — | — | — | ✓ |

**Chú thích:**

- ✓: Có hỗ trợ tính năng.
- △: Hỗ trợ một phần hoặc chưa rõ mức độ hỗ trợ.
- —: Chưa có bằng chứng hỗ trợ tính năng.
- **BKonnect\*:** Các tính năng được đề xuất phát triển, chưa phải tính năng đã triển khai.

*Lưu ý: Bảng được tổng hợp từ thông tin tham khảo về các giải pháp, chưa phải kết quả kiểm thử trực tiếp tất cả sản phẩm.*

## 4. Evidence Evaluation

| Bằng chứng | Đánh giá | Hàm ý đối với BKonnect |
|---|---|---|
| Facebook Groups hỗ trợ đăng bài và tìm kiếm nhưng không có quy trình Lost & Found chuyên biệt. | Trung bình: Có thể xác định chức năng nền tảng, nhưng cần khảo sát thực tế các nhóm sinh viên HCMUT. | Xây dựng hệ thống tập trung với chức năng đăng tin, tìm kiếm và quản lý trạng thái đồ thất lạc. |
| iLost và CampusClaim giới thiệu quy trình xác minh quyền sở hữu. | Trung bình: Có cơ sở tham khảo về chức năng, nhưng chưa đủ bằng chứng đánh giá hiệu quả thực tế. | Tích hợp chức năng Claim, yêu cầu người nhận cung cấp thông tin xác minh quyền sở hữu. |
| NotLost giới thiệu khả năng gợi ý khớp thông tin đồ thất lạc. | Trung bình: Cho thấy hướng giải pháp kỹ thuật, chưa chứng minh hiệu quả khi áp dụng tại HCMUT. | Triển khai matching cơ bản trước, sau đó cân nhắc nâng cấp bằng AI. |
| CampusFind sử dụng Flutter/Firebase để xây dựng ứng dụng Lost & Found. | Trung bình: Có tài liệu mã nguồn tham khảo, nhưng chưa chứng minh khả năng vận hành thực tế. | Tham khảo kiến trúc kỹ thuật để phát triển MVP của BKonnect. |
| **A2:** Sinh viên HCMUT sẵn sàng sử dụng BKonnect khi có nhu cầu tìm kiếm hoặc trao trả đồ thất lạc. Khảo sát ban đầu: 9/17 người (52,9%) chắc chắn cài bản Beta; 4/17 (23,5%) chỉ cài khi mất hoặc nhặt đồ; 4/17 (23,5%) muốn xem đánh giá từ bạn bè trước. | Bằng chứng sơ bộ, chưa đủ xác nhận A2: 17 phản hồi, trong đó 16 người chủ yếu học tại Dĩ An và 1 người học ở cả hai cơ sở. Ý định cài đặt không đồng nghĩa với hành vi sử dụng thực tế. | Phối hợp với Người 1 khảo sát bổ sung tại CS1 và thử nghiệm prototype/MVP theo Evidence Plan; đánh giá cả ý định, niềm tin và hành vi sử dụng khi có nhu cầu. |

### Nhận định tổng hợp

- Các giải pháp hiện có cho thấy mô hình Lost & Found đã được ứng dụng trong thực tế và cung cấp cơ sở tham khảo cho việc phát triển BKonnect. Tuy nhiên, sự tồn tại của các giải pháp tương tự không đồng nghĩa với việc BKonnect chắc chắn được sinh viên HCMUT đón nhận.
- Vì vậy, nhóm cần tiếp tục khảo sát nhu cầu, xác định những hạn chế của phương thức tìm đồ thất lạc hiện tại và thử nghiệm phiên bản MVP để đánh giá tính phù hợp của sản phẩm trước khi triển khai rộng rãi.

## 5. Product Decision

**KEEP** – Giữ định hướng campus-first, đăng tin mất/nhặt, tìm kiếm theo tòa nhà và Claim có bằng chứng nhận dạng ẩn.

**REVISE** – Email trường chỉ xác thực tài khoản, không chứng minh quyền sở hữu. Khảo sát ghi nhận một số người muốn có thêm cách đăng nhập và có người không thích dùng email trường; cần thử nghiệm phương án xác thực thuận tiện nhưng an toàn. Bổ sung kiểm soát gian lận, báo cáo vi phạm, giới hạn Claim. Matching MVP nên bắt đầu từ danh mục, thời gian, địa điểm và từ khóa, chưa phụ thuộc AI phức tạp. Vì 4/17 người chỉ cài khi mất hoặc nhặt đồ, cần giúp người dùng tiếp cận ứng dụng dễ dàng đúng lúc phát sinh nhu cầu.

**REJECT** – Không thêm chức năng mua bán đồ thất lạc, không công khai thông tin nhạy cảm như số giấy tờ đầy đủ, mật khẩu, mã thiết bị hay vị trí chính xác của đồ giá trị.

**INVESTIGATE FURTHER** – Tiếp tục kiểm chứng A2. Khảo sát có 9/17 người chắc chắn cài Beta, 4/17 chỉ cài khi cần và 4/17 muốn xem đánh giá trước; đây là ý định tự báo cáo, chưa phải hành vi thực tế. Mẫu nhỏ và chủ yếu tại CS2. Phối hợp với Người 1 triển khai Evidence Plan, bổ sung mẫu CS1 và thử nghiệm prototype/MVP. Đồng thời xác minh SSO/email HCMUT, xử lý tài sản giá trị, trách nhiệm bảo quản và phối hợp với bảo vệ/đơn vị quản lý.

## 6. Kết luận

Quyết định tổng thể: **KEEP WITH REVISIONS**. Khảo sát sơ bộ ghi nhận 14/17 người từng thất lạc đồ và 13/17 người thấy bất tiện do thiếu kênh tập trung; phản hồi còn đề cập bài đăng bị trôi, duyệt lâu và khó xác minh chủ sở hữu. Về A2, 9/17 người chắc chắn cài Beta, 4/17 chỉ cài khi cần và 4/17 muốn xem đánh giá trước. Kết quả này hỗ trợ tiếp tục nghiên cứu BKonnect nhưng chưa chứng minh hành vi sử dụng thực tế. Nhóm cần kiểm chứng A2, cân nhắc trải nghiệm đăng nhập và thử nghiệm MVP trước khi mở rộng.

## 7. Nguồn tham khảo

- iLost: https://support.ilost.co/en/articles/341039-how-does-ilost-actually-work
- Foundify: https://www.foundify.com/app
- NotLost: https://notlost.com/lost-and-found-software-features/
- CampusClaim: https://campusclaim.com/
- CampusFind: https://github.com/Gennnnjii/campusfind-lost-found
- Facebook Groups: https://engineering.fb.com/2026/04/21/ml-applications/modernizing-the-facebook-groups-search-to-unlock-the-power-of-community-knowledge/
