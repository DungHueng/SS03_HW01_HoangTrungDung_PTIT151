# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)
## Đáp án lựa chọn: B
## Lý do:
Phương án B là lựa chọn tốt nhất vì đáp ứng đầy đủ 5 thành phần cốt lõi của một prompt hiệu quả:

- Role (Vai trò): "Đóng vai trò là một Java Developer chuyên nghiệp".
- Goal (Mục tiêu): Viết class UserService xử lý đăng ký tài khoản (registerUser).
- Context (Bối cảnh): Dự án sử dụng Java 17 và Spring Boot 3.x.
- Constraint (Ràng buộc):
#### - Kiểm tra email bằng userRepository.existsByEmail().
#### - Ném DuplicateEmailException nếu email đã tồn tại.
#### - Mã hóa mật khẩu bằng PasswordEncoder.
#### - Format (Định dạng): Trả về mã nguồn Java có chú thích tiếng Việt chi tiết.
Nhờ có đầy đủ thông tin nên AI dễ tạo ra mã nguồn chính xác ngay từ lần đầu.

### Phương án A chưa tốt vì:
- Có mục tiêu nhưng chưa rõ ràng.
- Không có Role.
- Không nêu cụ thể cách kiểm tra email.
- Không yêu cầu DuplicateEmailException.
- Không quy định định dạng đầu ra.

### Tại sao phương án C chưa tốt?
- Có Goal và một phần Constraint.
- Thiếu Role.
- Thiếu Context (Java 17, Spring Boot 3.x).
- Không yêu cầu mã hóa mật khẩu bằng PasswordEncoder.
- Không yêu cầu chú thích tiếng Việt.
