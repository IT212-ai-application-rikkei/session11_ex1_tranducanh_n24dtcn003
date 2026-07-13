# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Đáp án: Phương án B

---

## Lý do chọn Phương án B

Phương án B là tối ưu vì áp dụng đúng cấu trúc 5 thành phần của Prompt Engineering:

- **Vai trò (Role)**: "Đóng vai Senior Java Developer" -- định hướng AI trả lời ở mức chuyên gia, không lan man.
- **Mục tiêu (Goal)**: "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng" -- rõ ràng, cụ thể.
- **Ngữ cảnh (Context)**: "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán" -- giúp AI hiểu bối cảnh sử dụng, sinh code phù hợp.
- **Ràng buộc (Constraints)**: "Java 17, thuật toán Luhn, ném IllegalArgumentException nếu thẻ rỗng/chứa chữ cái" -- kiểm soát chất lượng đầu ra, tránh hallucination.
- **Định dạng (Format)**: "Chỉ trả về mã nguồn Java trong một code block, không giải thích" -- output gọn, đúng nhu cầu.

Nhờ cấu trúc đầy đủ, AI không bị "hiểu nhầm" hay sinh thêm code không cần thiết, tiết kiệm thời gian chỉnh sửa.

---

## Phân tích lỗ hổng của 2 phương án bị loại trừ

### Phương án A: Prompt thô sơ, thiếu cấu trúc

- **Thiếu Role**: AI không biết nên trả lời ở góc độ nào, có thể sinh code nghiệp vụ nghiêm túc hoặc code demo đơn giản.
- **Thiếu Context**: Không có thông tin về môi trường (E-commerce), AI có thể bỏ qua xử lý ngoại lệ, validation đầu vào.
- **Thiếu Constraints**: Không yêu cầu Java 17, không nói rõ cách xử lý lỗi, AI có thể sinh code không tương thích phiên bản hoặc thiếu xử lý biên.
- **Rủi ro "ngắn gọn"**: Prompt yêu cầu "code ngắn gọn thôi nhé" khuyến khích AI cắt bỏ validation, logging, xử lý ngoại lệ -- tạo ra code không an toàn.
- **Kết quả**: Code sinh ra thiếu chuyên nghiệp, không đạt chuẩn production, cần sửa lại nhiều.

### Phương án C: Prompt quá rộng, không ràng buộc

- **Thiếu Ràng buộc về phạm vi**: Yêu cầu sinh cả database SQL và hướng dẫn JDBC -- những thứ nằm ngoài yêu cầu thực tế (chỉ cần class PaymentValidator).
- **Hallucination cao**: AI có thể "hào hứng" sinh toàn bộ schema database, kết nối JDBC, thậm chí hướng dẫn cài đặt MySQL -- gây nhiễu thông tin.
- **Lệch ngữ cảnh (Context Drift)**: Prompt quá rộng khiến AI phân tán nguồn lực, viết dài dòng nhưng code chính (thuật toán Luhn) lại bị sơ sài.
- **Rủi ro bảo mật**: Sinh SQL script lưu thẻ tín dụng trong database là hành vi không an toàn (PCI DSS violation), AI có thể gợi ý sai giải pháp kiến trúc.
- **Kết quả**: Dư thừa nội dung, mất focus, tốn thời gian đọc và lọc thông tin không liên quan.
