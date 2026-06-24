# SS07_HW04 - Phân tích & Lựa chọn Prompt yêu cầu thêm test case, kiểm thử logic

## Bài 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

### Đáp án lựa chọn: B

Phương án B là tối ưu nhất vì nó có đủ các yếu tố quan trọng để AI sinh ra bộ test đúng mục tiêu:

- Xác định rõ vai trò: chuyên gia kiểm thử phần mềm.
- Cung cấp ngữ cảnh rõ ràng: cần viết unit test cho class PasswordValidator.
- Đặt ra ràng buộc kỹ thuật cụ thể: dùng JUnit 5, Assertions, Parameterized Test.
- Yêu cầu bao phủ các trường hợp biên đầy đủ.
- Yêu cầu đầu ra rõ ràng: mã nguồn Java JUnit 5 hoàn chỉnh kèm giải thích tiếng Việt.

Nhờ vậy, AI sẽ không chỉ “viết test” một cách chung chung mà còn biết phải test theo đúng phong cách parameterized, đầy đủ các trường hợp biên và có cấu trúc rõ ràng.

---

## 1. Vì sao phương án B tối ưu nhất?

### 1.1. Theo các kỹ năng đặt prompt kiểm thử logic

Một prompt tốt để yêu cầu AI viết test không chỉ cần nói “viết unit test”, mà phải truyền đủ các tín hiệu sau:

1. Vai trò của AI

- Phương án B yêu cầu AI đóng vai trò là Senior QA Engineer.
- Điều này giúp AI tư duy như người kiểm thử thực tế, không chỉ như người viết code thông thường.

2. Ngữ cảnh rõ ràng

- Prompt nêu rõ mục tiêu là kiểm thử class PasswordValidator.
- AI biết phải test đúng lớp cần kiểm tra, không phải đoán mò.

3. Ràng buộc kỹ thuật cụ thể

- Dùng JUnit 5.
- Dùng Assertions.
- Dùng Parameterized Test.
- Đây là các yêu cầu rất quan trọng vì nếu thiếu, AI có thể sinh ra test theo kiểu thủ công hoặc dùng framework không phù hợp.

4. Yêu cầu bao phủ edge cases

- Prompt nêu rõ các ca biên cần test: null, empty, whitespace, quá ngắn, quá dài, thiếu chữ hoa, thiếu số, thiếu ký tự đặc biệt.
- Đây là phần then chốt để đảm bảo độ bao phủ tốt.

5. Đầu ra rõ ràng

- Prompt yêu cầu trả về mã nguồn hoàn chỉnh kèm giải thích tiếng Việt.
- Điều này giúp kết quả đầu ra có tính dùng được và dễ hiểu.

---

## 2. Vì sao loại trừ phương án A?

### Phương án A

> “Hãy viết unit test cho class PasswordValidator của tôi, test các trường hợp mật khẩu hợp lệ và không hợp lệ.”

### Nhược điểm của A

- Quá chung chung, thiếu chi tiết về framework và kỹ thuật.
- Không yêu cầu dùng Parameterized Test.
- Không nêu các trường hợp biên cần kiểm tra.
- AI có thể sinh ra bộ test chưa đầy đủ, thiếu sự bao phủ cho các trường hợp biên.

### Nguy cơ khi AI thực thi

- Test có thể chỉ kiểm tra vài trường hợp thông thường.
- Không đảm bảo bao phủ các edge case quan trọng như null, whitespace, quá dài, thiếu thành phần bắt buộc.
- Kết quả có thể thiếu độ chính xác và không đủ “chuẩn QA”.

---

## 3. Vì sao loại trừ phương án C?

### Phương án C

> “Hãy viết lại hàm PasswordValidator sử dụng regex ngắn hơn để tôi không phải viết unit test.”

### Nhược điểm của C

- Không đúng với mục tiêu bài toán, vì đề bài yêu cầu viết test case, không phải viết lại hàm.
- Prompt này thay đổi trọng tâm sang implementation thay vì kiểm thử.
- Nếu AI làm theo, sẽ không tạo ra bộ test như yêu cầu.

### Nguy cơ khi AI thực thi

- Kết quả đầu ra có thể là code implementation mới, không phải test suite.
- Không giải quyết nhu cầu “kiểm thử logic” của bài toán.

---

## 4. Mã nguồn JUnit 5 test class do AI sinh ra từ prompt B

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

class PasswordValidatorTest {

    private final PasswordValidator passwordValidator = new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1@",
            "Password123!",
            "Aa1@aaaa",
            "StrongP@ss1"
    })
    @DisplayName("Should accept valid passwords")
    void shouldAcceptValidPasswords(String password) {
        assertTrue(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "",                // empty
            "   ",             // whitespace only
            "Abc1!",           // too short
            "Abcdefghijklmnop1!", // too long (21 chars)
            "abcdefgh",       // missing uppercase, digit, special
            "ABCDEFGH",       // missing lowercase, digit, special
            "12345678",        // missing uppercase, lowercase, special
            "Abcdefgh!",       // missing digit
            "Abcdefg1",        // missing special
            "Abcdefgh@",       // missing digit
            "Abcdefg1@",       // missing uppercase?
            "ABCDEF1@"         // missing lowercase
    })
    @DisplayName("Should reject invalid passwords")
    void shouldRejectInvalidPasswords(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {"null"})
    @DisplayName("Should reject null password")
    void shouldRejectNullPassword(String password) {
        assertFalse(passwordValidator.isValid(null));
    }
}
```

### Class PasswordValidator giả định

```java
public class PasswordValidator {
    public boolean isValid(String password) {
        if (password == null || password.isBlank()) {
            return false;
        }

        if (password.length() < 8 || password.length() > 20) {
            return false;
        }

        boolean hasUpperCase = false;
        boolean hasLowerCase = false;
        boolean hasDigit = false;
        boolean hasSpecialChar = false;

        for (char ch : password.toCharArray()) {
            if (Character.isUpperCase(ch)) {
                hasUpperCase = true;
            } else if (Character.isLowerCase(ch)) {
                hasLowerCase = true;
            } else if (Character.isDigit(ch)) {
                hasDigit = true;
            } else if ("@#$%".indexOf(ch) >= 0) {
                hasSpecialChar = true;
            }
        }

        return hasUpperCase && hasLowerCase && hasDigit && hasSpecialChar;
    }
}
```

---

## 5. Kết luận

Phương án B là lựa chọn tốt nhất vì nó cung cấp đủ ngữ cảnh, ràng buộc kỹ thuật và yêu cầu edge case để AI sinh ra bộ test có chất lượng. Với prompt như vậy, kết quả test sẽ sát với thực tế hơn, dễ bảo trì và phù hợp để áp dụng trong dự án thực tế.
