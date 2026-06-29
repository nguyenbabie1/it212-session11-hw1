Dưới đây là bài làm hoàn chỉnh theo định dạng **Markdown**, có thể nộp trực tiếp.

\# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn (Lesson 01\)

\#\# Đáp án lựa chọn

\*\*Chọn: Phương án B\*\*

\---

\# Lý do lựa chọn

Phương án B là lựa chọn tối ưu vì prompt được thiết kế theo đúng \*\*cấu trúc 5 thành phần\*\*, giúp AI hiểu rõ nhiệm vụ và sinh mã nguồn chính xác, phù hợp với môi trường dự án.

\#\# Phân tích theo cấu trúc 5 thành phần của Prompt

\#\#\# 1\. Vai trò (Role)

Prompt quy định rõ:

\> \*\*"Đóng vai Senior Java Developer."\*\*

Điều này giúp AI:

\- Sinh code theo tư duy của lập trình viên có kinh nghiệm.  
\- Áp dụng các Best Practices trong Java.  
\- Viết mã nguồn dễ bảo trì, rõ ràng và đúng chuẩn.

\---

\#\#\# 2\. Mục tiêu (Task)

Prompt nêu rõ nhiệm vụ:

\> Viết class \`PaymentValidator\` kiểm tra tính hợp lệ của thẻ tín dụng bằng thuật toán Luhn.

Nhờ đó AI tập trung đúng yêu cầu, không tạo thêm các chức năng không cần thiết.

\---

\#\#\# 3\. Ngữ cảnh (Context)

Prompt cung cấp bối cảnh:

\- Hệ thống E-commerce.  
\- Validate trước khi gửi API thanh toán.

Ngữ cảnh này giúp AI hiểu mục đích sử dụng của class và thiết kế phù hợp với nghiệp vụ thực tế.

\---

\#\#\# 4\. Ràng buộc (Constraints)

Prompt quy định rõ:

\- Java 17\.  
\- Triển khai thuật toán Luhn.  
\- Ném \`IllegalArgumentException\` nếu:  
  \- Chuỗi rỗng.  
  \- Chứa ký tự chữ.

Các ràng buộc giúp:

\- Đảm bảo code đúng chuẩn dự án.  
\- Giảm khả năng AI tự suy diễn hoặc bỏ sót yêu cầu.  
\- Tăng tính nhất quán và dễ tích hợp vào hệ thống.

\---

\#\#\# 5\. Định dạng đầu ra (Output Format)

Prompt yêu cầu:

\- Chỉ trả về mã nguồn Java.  
\- Đặt trong một code block.  
\- Không giải thích.

Điều này giúp:

\- Dễ sao chép vào IDE.  
\- Không lẫn nội dung giải thích với mã nguồn.  
\- Tiết kiệm thời gian chỉnh sửa.

\---

\# Vì sao phương án B hiệu quả nhất?

\- Có đầy đủ 5 thành phần của Prompt.  
\- AI hiểu rõ vai trò, nhiệm vụ và bối cảnh.  
\- Có ràng buộc kỹ thuật cụ thể nên giảm sai sót.  
\- Đầu ra đúng định dạng yêu cầu.  
\- Phù hợp với môi trường phát triển phần mềm chuyên nghiệp.

\---

\# Phân tích phương án A

\#\# Mô tả

\> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

\#\# Hạn chế

\- Không quy định vai trò của AI.  
\- Không có ngữ cảnh dự án.  
\- Không chỉ định phiên bản Java.  
\- Không quy định cách xử lý dữ liệu đầu vào không hợp lệ.  
\- Không yêu cầu định dạng đầu ra.

\#\# Rủi ro

\- AI có thể sinh code quá đơn giản hoặc thiếu kiểm tra lỗi.  
\- Có thể không ném \`IllegalArgumentException\`.  
\- Dễ sinh mã không phù hợp với chuẩn dự án.  
\- Có nguy cơ bỏ sót các trường hợp đặc biệt (edge cases).

\---

\# Phân tích phương án C

\#\# Mô tả

\> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

\#\# Hạn chế

\- Yêu cầu vượt xa phạm vi bài toán.  
\- Trộn nhiều nhiệm vụ không liên quan:  
  \- Sinh class Java.  
  \- Thiết kế cơ sở dữ liệu.  
  \- Viết SQL.  
  \- Hướng dẫn cài đặt.  
  \- Kết nối JDBC.

\#\# Rủi ro

\- AI phân tán sự tập trung, giảm chất lượng mã nguồn chính.  
\- Dễ sinh ra nội dung không cần thiết.  
\- Có thể tự suy diễn cấu trúc cơ sở dữ liệu (hallucination) vì đề bài không yêu cầu lưu thông tin thẻ.  
\- Làm tăng độ dài câu trả lời và khó tái sử dụng.

\---

\# So sánh ba phương án

| Tiêu chí | A | B | C |  
|----------|---|---|---|  
| Có Role | ❌ | ✅ | ❌ |  
| Có Task rõ ràng | ✅ | ✅ | ⚠️ |  
| Có Context | ❌ | ✅ | ⚠️ |  
| Có Constraints | ❌ | ✅ | ❌ |  
| Có Output Format | ❌ | ✅ | ❌ |  
| Đúng phạm vi yêu cầu | ✅ | ✅ | ❌ |  
| Nguy cơ Hallucination | Trung bình | Thấp | Cao |

\---

\# Kết luận

\*\*Đáp án: Phương án B\*\*

\*\*Lý do:\*\*

\- Tuân thủ đầy đủ cấu trúc \*\*5 thành phần của Prompt\*\* gồm \*\*Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng đầu ra\*\*.  
\- Giúp AI sinh mã nguồn chính xác, nhất quán và phù hợp với tiêu chuẩn dự án.  
\- Giảm thiểu rủi ro sai lệch ngữ cảnh và hiện tượng \*\*hallucination\*\*.  
\- Dễ tích hợp trực tiếp vào môi trường phát triển phần mềm thực tế.

Ngược lại:

\- \*\*Phương án A\*\* thiếu ngữ cảnh và ràng buộc nên dễ tạo ra mã nguồn chưa đầy đủ hoặc không đúng chuẩn.  
\- \*\*Phương án C\*\* mở rộng phạm vi ngoài yêu cầu, làm AI phân tán trọng tâm và tăng nguy cơ sinh nội dung không liên quan.

