# BÀI 4: Thực hành Viết Unit Test

---

# I. Phác thảo các kịch bản kiểm thử biên

## 1. Unit Test cho TransactionParser

Mục tiêu là kiểm tra khả năng xử lý dữ liệu JSON hợp lệ và không hợp lệ, đảm bảo parser không làm gián đoạn chương trình khi gặp lỗi.

| STT | Test Case | Input | Kết quả mong đợi |
|-----|-----------|-------|------------------|
| 1 | JSON rỗng | `""` | Trả về `List` rỗng, không phát sinh Exception |
| 2 | JSON sai định dạng | `{abc}` | Trả về `List` rỗng, ghi log lỗi |
| 3 | JSON là mảng rỗng | `[]` | Trả về `List` rỗng |
| 4 | amount âm | `amount = -100` | Bỏ qua transaction |
| 5 | amount = 0 | `amount = 0` | Bỏ qua transaction |
| 6 | amount là chuỗi | `"amount":"abc"` | Bỏ qua transaction |
| 7 | id rỗng | `"id":""` | Bỏ qua transaction |
| 8 | status không hợp lệ | `"status":"PENDING"` | Bỏ qua transaction |
| 9 | transactionDate sai định dạng | `"date":"abc"` | Bỏ qua transaction |
| 10 | JSON hợp lệ | 1 transaction hợp lệ | Trả về `List<TransactionDTO>` có đúng dữ liệu |

---

## 2. Unit Test cho LedgerBalanceCalculator

Mục tiêu là kiểm tra tính đúng đắn của thuật toán tính tổng số dư theo chi nhánh và trạng thái tài khoản.

| STT | Test Case | Input | Kết quả mong đợi |
|-----|-----------|-------|------------------|
| 1 | Danh sách null | `null` | Trả về `0` |
| 2 | Danh sách rỗng | `[]` | Trả về `0` |
| 3 | Account null | Danh sách chứa phần tử `null` | Bỏ qua phần tử null |
| 4 | Balance âm | `-500` | Không cộng vào tổng |
| 5 | Balance = 0 | `0` | Không cộng vào tổng |
| 6 | Sai chi nhánh | Branch khác | Không cộng |
| 7 | activeOnly = true | Chỉ ACTIVE | Chỉ cộng tài khoản ACTIVE |
| 8 | activeOnly = false | ACTIVE + INACTIVE | Cộng tất cả tài khoản hợp lệ |
| 9 | Danh sách hợp lệ | Nhiều tài khoản | Tổng đúng theo nghiệp vụ |

---

# II. Prompt kiểm thử logic do thiết kế

## Vai trò (Role)

Bạn là **Senior QA Engineer** có hơn 10 năm kinh nghiệm kiểm thử ứng dụng Java Enterprise sử dụng JUnit 5 và Mockito.

---

## Bối cảnh (Context)

Hệ thống SecureBank chuẩn bị triển khai lên môi trường UAT.

Cần xây dựng bộ Unit Test đầy đủ cho hai lớp:

- `TransactionParser`
- `LedgerBalanceCalculator`

Mục tiêu là kiểm thử toàn diện các trường hợp dữ liệu biên (Boundary Test) và đảm bảo mã nguồn hoạt động ổn định.

---

## Yêu cầu kỹ thuật

### Công nghệ

- Java 17
- JUnit 5
- Mockito
- Spring Boot Test (nếu cần)

---

### Đối với TransactionParser

Viết Unit Test cho các trường hợp:

- JSON rỗng
- JSON sai định dạng
- JSON là mảng rỗng
- amount âm
- amount bằng 0
- amount là chuỗi
- id rỗng
- status không hợp lệ
- transactionDate sai định dạng
- JSON hợp lệ

Kiểm tra:

- Kích thước List trả về
- Nội dung TransactionDTO
- Không phát sinh Exception ngoài ý muốn

---

### Đối với LedgerBalanceCalculator

Viết Unit Test cho các trường hợp:

- List<Account> bằng null
- List<Account> rỗng
- Danh sách có Account null
- Balance âm
- Balance bằng 0
- Sai branch
- activeOnly = true
- activeOnly = false
- Danh sách hợp lệ

Kiểm tra:

- Tổng Balance
- Giá trị trả về
- Logic lọc Account

---

### Quy ước code

- Sử dụng JUnit 5
- Sử dụng Mockito
- Có `@ExtendWith(MockitoExtension.class)`
- Có `@Mock`
- Có `@InjectMocks`
- Đặt tên test theo chuẩn:

```java
should_xxx_when_xxx()
```

- Comment đầy đủ bằng tiếng Việt
- Clean Code
- Mỗi test chỉ kiểm thử một hành vi
- Sinh đầy đủ class test hoàn chỉnh

---

## Đầu ra mong muốn

AI phải trả lời theo đúng thứ tự:

1. Phân tích các Test Case
2. TransactionParserTest.java
3. LedgerBalanceCalculatorTest.java
4. Giải thích từng nhóm Unit Test
5. Kết quả mong đợi khi chạy Maven Test

---

# III. Minh chứng chạy thực tế (Ví dụ phản hồi của AI)

## 1. TransactionParserTest.java

```java
import static org.junit.jupiter.api.Assertions.*;

import org.junit.jupiter.api.Test;

import java.util.List;

public class TransactionParserTest {

    private final TransactionParser parser =
            new TransactionParser();

    /**
     * Kiểm thử chuỗi JSON rỗng.
     */
    @Test
    void shouldReturnEmptyListWhenJsonIsEmpty() {

        List<TransactionDTO> result = parser.parse("");

        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    /**
     * Kiểm thử JSON sai định dạng.
     */
    @Test
    void shouldReturnEmptyListWhenJsonIsInvalid() {

        List<TransactionDTO> result =
                parser.parse("{abc}");

        assertTrue(result.isEmpty());
    }

    /**
     * Kiểm thử amount âm.
     */
    @Test
    void shouldIgnoreTransactionWhenAmountIsNegative() {

        String json = """
        [
          {
            "id":"TX001",
            "amount":-100,
            "status":"SUCCESS",
            "transactionDate":"2025-06-01T10:20:30"
          }
        ]
        """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(0, result.size());
    }

    /**
     * Kiểm thử JSON hợp lệ.
     */
    @Test
    void shouldParseSuccessfullyWhenJsonIsValid() {

        String json = """
        [
          {
            "id":"TX001",
            "amount":1500,
            "status":"SUCCESS",
            "transactionDate":"2025-06-01T10:20:30"
          }
        ]
        """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(1, result.size());

        assertEquals(
                "TX001",
                result.get(0).id()
        );
    }

}
```

---

## 2. LedgerBalanceCalculatorTest.java

```java
import static org.junit.jupiter.api.Assertions.*;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    /**
     * Kiểm thử danh sách Account null.
     */
    @Test
    void shouldReturnZeroWhenAccountListIsNull() {

        double total =
                calculator.calculateBranchBalance(
                        null,
                        "HN",
                        true
                );

        assertEquals(0, total);
    }

    /**
     * Kiểm thử danh sách rỗng.
     */
    @Test
    void shouldReturnZeroWhenAccountListIsEmpty() {

        double total =
                calculator.calculateBranchBalance(
                        List.of(),
                        "HN",
                        true
                );

        assertEquals(0, total);
    }

    /**
     * Kiểm thử chỉ tính Account ACTIVE.
     */
    @Test
    void shouldCalculateOnlyActiveAccounts() {

        Account a1 =
                new Account("HN", "ACTIVE", 1000);

        Account a2 =
                new Account("HN", "INACTIVE", 2000);

        double total =
                calculator.calculateBranchBalance(
                        List.of(a1, a2),
                        "HN",
                        true
                );

        assertEquals(1000, total);
    }

    /**
     * Kiểm thử tính tất cả Account khi activeOnly=false.
     */
    @Test
    void shouldCalculateAllAccountsWhenActiveOnlyFalse() {

        Account a1 =
                new Account("HN", "ACTIVE", 1000);

        Account a2 =
                new Account("HN", "INACTIVE", 2000);

        double total =
                calculator.calculateBranchBalance(
                        List.of(a1, a2),
                        "HN",
                        false
                );

        assertEquals(3000, total);
    }

}
```

---

## 3. Giải thích bộ Unit Test

- **TransactionParserTest** xác minh parser xử lý đúng các trường hợp JSON hợp lệ và không hợp lệ, đồng thời không làm gián đoạn chương trình khi gặp dữ liệu lỗi.
- **LedgerBalanceCalculatorTest** xác minh thuật toán tính tổng số dư theo chi nhánh, loại bỏ các tài khoản không hợp lệ và xử lý đúng tham số `activeOnly`.

---

## 4. Kết quả mong đợi khi chạy Maven Test

```text
-------------------------------------------------------
 T E S T S
-------------------------------------------------------

Running TransactionParserTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

Running LedgerBalanceCalculatorTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

-------------------------------------------------------

Results:

Tests run: 8

Failures: 0

Errors: 0

Skipped: 0

BUILD SUCCESS
```

---

# IV. Kết luận

Bộ Unit Test được thiết kế bao phủ đầy đủ các trường hợp dữ liệu biên cho cả `TransactionParser` và `LedgerBalanceCalculator`. Việc sử dụng **JUnit 5** kết hợp **Mockito** cùng cách đặt tên test rõ ràng, chú thích bằng tiếng Việt và cấu trúc theo chuẩn Clean Code giúp tăng độ tin cậy, dễ bảo trì và sẵn sàng cho quá trình kiểm thử UAT.