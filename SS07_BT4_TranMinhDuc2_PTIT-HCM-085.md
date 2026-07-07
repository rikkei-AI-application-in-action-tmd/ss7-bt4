# Bài 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

## 2. Phân tích chi tiết phương án B dựa trên kỹ năng đặt Prompt kiểm thử logic
Phương án B hội tụ đầy đủ các kỹ thuật nâng cao trong Prompt Engineering chuyên dành cho kiểm thử (Testing):
- **Xác định vai trò chuyên gia (Role-Playing):** Gán vai trò "Senior QA Engineer" giúp AI định hướng ngay từ đầu phong cách viết code test chuyên nghiệp, bao quát và tuân thủ các quy chuẩn khắt khe nhất của ngành phần mềm.
- **Sử dụng công nghệ và Annotation cụ thể (Technology Constraints):** Chỉ định rõ framework (JUnit 5) và các thành phần kỹ thuật như `@ParameterizedTest`, `@ValueSource`. Điều này ngăn AI sử dụng các phiên bản cũ (như JUnit 4) hoặc viết các test case đơn lẻ, lặp lại (Boilerplate code).
- **Chỉ định ranh giới và bao phủ trường hợp biên (Boundary & Edge Case Definition):** Prompt liệt kê rõ ràng các trường hợp biên cụ thể cần test (null, rỗng, khoảng trắng, quá ngắn, quá dài, thiếu chữ hoa, số, ký tự đặc biệt). Điều này định hướng AI không bỏ sót bất kỳ trường hợp rủi ro nào.
- **Yêu cầu đầu ra rõ ràng (Output Specification):** Yêu cầu trả về mã nguồn Java JUnit 5 hoàn chỉnh kèm giải thích tiếng Việt, giúp người dùng dễ dàng hiểu logic kiểm thử.

## 3. Phân tích lý do loại trừ các phương án còn lại
- **Phương án A:** Prompt quá ngắn và mơ hồ. Nó để cho AI tự do suy đoán "hợp lệ" và "không hợp lệ" là gì, thường dẫn đến việc AI chỉ viết 1-2 test case cơ bản, bỏ sót hoàn toàn các trường hợp biên nguy hiểm (Edge cases), và không tận dụng được sức mạnh của Parameterized Test.
- **Phương án C:** Phương án này sai hoàn toàn mục tiêu của bài toán. Yêu cầu hiện tại là "viết unit test", nhưng phương án C lại yêu cầu AI thay đổi mã nguồn chính (`PasswordValidator`) bằng regex để trốn tránh việc viết test. Trong môi trường doanh nghiệp, thay đổi logic cốt lõi mà không có bộ test đi kèm là hành động tối kỵ.

## 4. Mã nguồn JUnit 5 test class do AI sinh ra (Dựa trên phương án B)

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest
    @DisplayName("Nên chấp nhận các mật khẩu hợp lệ (8-20 ký tự, có đủ chữ hoa, chữ thường, số, ký tự đặc biệt)")
    @ValueSource(strings = {
            "Valid1@Pass",     // 11 ký tự, đủ thành phần
            "A1b@5678",        // 8 ký tự (Cận dưới)
            "A1b@5678901234567890" // 20 ký tự (Cận trên)
    })
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(validator.isValid(password), "Mật khẩu hợp lệ phải trả về true: " + password);
    }

    @ParameterizedTest
    @DisplayName("Nên từ chối mật khẩu null hoặc rỗng")
    @NullAndEmptySource // Tự động test null và ""
    @ValueSource(strings = {"   ", "\t\n"}) // Test cả chuỗi chỉ chứa khoảng trắng
    void shouldReturnFalseForNullOrEmptyPasswords(String password) {
        assertFalse(validator.isValid(password), "Mật khẩu null hoặc rỗng phải trả về false");
    }

    @ParameterizedTest
    @DisplayName("Nên từ chối mật khẩu vi phạm quy tắc độ dài (Quá ngắn hoặc Quá dài)")
    @ValueSource(strings = {
            "Short1!",         // 7 ký tự (Dưới cận dưới)
            "VeryLongPass123!@#45678" // 21 ký tự (Vượt cận trên)
    })
    void shouldReturnFalseForInvalidLengthPasswords(String password) {
        assertFalse(validator.isValid(password), "Mật khẩu sai độ dài phải trả về false: " + password);
    }

    @ParameterizedTest
    @DisplayName("Nên từ chối mật khẩu thiếu một trong các thành phần bắt buộc")
    @ValueSource(strings = {
            "lowercase123!",   // Thiếu chữ hoa
            "UPPERCASE123!",   // Thiếu chữ thường
            "NoNumbersHere!",  // Thiếu số
            "NoSpecialChar123" // Thiếu ký tự đặc biệt
    })
    void shouldReturnFalseForMissingRequiredComponents(String password) {
        assertFalse(validator.isValid(password), "Mật khẩu thiếu thành phần bắt buộc phải trả về false: " + password);
    }
}
```
