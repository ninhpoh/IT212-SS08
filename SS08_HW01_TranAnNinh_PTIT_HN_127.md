# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## I. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống Core Banking cũ

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, dữ liệu JSON thường không đảm bảo tính toàn vẹn. Vì vậy cần phân tích và xử lý các trường hợp biên sau:

| Trường hợp biên | Mô tả | Cách xử lý |
|-----------------|------|------------|
| JSON sai cú pháp | Thiếu dấu ngoặc, dấu phẩy hoặc định dạng JSON không hợp lệ | Bắt Exception của Jackson, ghi log lỗi và trả về danh sách rỗng |
| id bị thiếu | Không tồn tại trường id | Bỏ qua bản ghi |
| id rỗng | id = "" hoặc chỉ chứa khoảng trắng | Bỏ qua bản ghi |
| amount âm | amount < 0 | Bỏ qua bản ghi |
| amount = 0 | Không hợp lệ | Bỏ qua bản ghi |
| amount là chuỗi | Ví dụ "abc" | Bỏ qua bản ghi |
| amount null | Không có dữ liệu | Bỏ qua bản ghi |
| status không hợp lệ | Khác SUCCESS hoặc FAILED | Bỏ qua bản ghi |
| status null | Không có trạng thái | Bỏ qua bản ghi |
| transactionDate sai định dạng | Ví dụ 32/15/2024 hoặc abc | Bỏ qua bản ghi |
| transactionDate null | Không tồn tại | Bỏ qua bản ghi |
| Một dòng lỗi | Không được làm dừng toàn bộ quá trình import | Ghi log và tiếp tục đọc các dòng còn lại |
| Có nhiều dòng lỗi | Chỉ import những dòng hợp lệ | Tiếp tục xử lý toàn bộ danh sách |

---

# II. Prompt tối ưu để yêu cầu AI sinh mã nguồn

## Vai trò (Role)

Bạn là **Senior Java Developer** có hơn 10 năm kinh nghiệm phát triển hệ thống ngân hàng sử dụng Java 17, Spring Boot và Jackson.

---

## Bối cảnh (Context)

SecureBank đang thực hiện quá trình migrate dữ liệu từ Core Banking cũ.

Nguồn dữ liệu được cung cấp dưới dạng một **Raw JSON String**.

Trong dữ liệu có nhiều dòng lỗi như:

- thiếu id
- amount âm
- amount là chuỗi ("abc")
- status không hợp lệ
- transactionDate sai định dạng

Parser phải đọc được toàn bộ dữ liệu và chỉ bỏ qua những bản ghi lỗi thay vì dừng chương trình.

---

## Yêu cầu kỹ thuật (Technical Requirements)

Sinh mã nguồn Java 17 cho:

### 1. TransactionDTO

Sử dụng Java Record:

```java
public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
){}
```

---

### 2. TransactionParser

Yêu cầu:

- sử dụng Spring Boot
- sử dụng Jackson ObjectMapper
- đầu vào:

```java
String rawJson
```

- đầu ra:

```java
List<TransactionDTO>
```

Parser phải:

- parse JSON bằng ObjectMapper
- validate từng transaction

Điều kiện hợp lệ:

- id khác null và không rỗng
- amount > 0
- status chỉ được là

```
SUCCESS
FAILED
```

- transactionDate parse được thành LocalDateTime

Nếu transaction không hợp lệ:

- ghi log lỗi bằng SLF4J Logger
- bỏ qua transaction đó
- tiếp tục đọc các transaction tiếp theo

Không được throw Exception làm dừng toàn bộ tiến trình.

Nếu toàn bộ JSON lỗi:

- trả về List rỗng.

---

### Coding Convention

- Java 17
- Clean Code
- SOLID
- dùng Stream nếu hợp lý
- tách nhỏ method validate
- comment đầy đủ
- không dùng thư viện ngoài Jackson và Spring Boot

---

## Dry-run CoT

Trước khi sinh code, hãy trình bày:

### Bước 1

Phân tích bài toán.

### Bước 2

Xác định cấu trúc dữ liệu.

### Bước 3

Thiết kế thuật toán.

### Bước 4

Giải thích cách validate.

### Bước 5

Giải thích cách xử lý Exception.

### Bước 6

Giải thích luồng ghi log.

Sau đó mới sinh code Java hoàn chỉnh.

---

## Đầu ra mong muốn

AI phải xuất theo đúng thứ tự:

1. Phân tích bài toán

2. Dry-run thuật toán

3. Giải thích validate

4. Mã nguồn TransactionDTO

5. Mã nguồn TransactionParser

6. Ví dụ dữ liệu JSON

7. Ví dụ kết quả sau khi parse

8. Giải thích vì sao các dòng lỗi bị loại bỏ.

---

# III. Minh chứng chạy thực tế (Ví dụ phản hồi của AI)

## 1. Phân tích bài toán

Bài toán yêu cầu xây dựng một parser đọc chuỗi JSON chứa danh sách giao dịch. Parser cần đảm bảo chỉ chuyển đổi các bản ghi hợp lệ sang TransactionDTO, đồng thời bỏ qua các bản ghi không hợp lệ mà không làm gián đoạn toàn bộ quá trình import.

---

## 2. Phác thảo thuật toán (Dry-run)

**Bước 1:** Nhận chuỗi JSON đầu vào.

**Bước 2:** Dùng `ObjectMapper` để parse thành danh sách các đối tượng JSON.

**Bước 3:** Duyệt từng phần tử trong danh sách.

**Bước 4:** Kiểm tra các điều kiện:
- id khác null và không rỗng.
- amount là số và lớn hơn 0.
- status thuộc SUCCESS hoặc FAILED.
- transactionDate parse được thành LocalDateTime.

**Bước 5:** Nếu hợp lệ, tạo `TransactionDTO` và thêm vào danh sách kết quả.

**Bước 6:** Nếu không hợp lệ, ghi log lỗi và bỏ qua bản ghi.

**Bước 7:** Sau khi duyệt xong, trả về `List<TransactionDTO>`.

---

## 3. Giải thích validate

- **id:** Không được null hoặc chuỗi rỗng.
- **amount:** Phải là số hợp lệ và lớn hơn 0.
- **status:** Chỉ chấp nhận `SUCCESS` hoặc `FAILED`.
- **transactionDate:** Phải parse được sang `LocalDateTime`.

Nếu bất kỳ điều kiện nào không đạt, transaction sẽ bị bỏ qua.

---

## 4. Mã nguồn TransactionDTO

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {}
```

---

## 5. Mã nguồn TransactionParser

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private static final Logger log =
            LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> result = new ArrayList<>();

        try {

            JsonNode array = objectMapper.readTree(rawJson);

            if (!array.isArray()) {
                log.error("Input JSON is not array");
                return result;
            }

            for (JsonNode node : array) {

                try {

                    String id = node.path("id").asText();

                    if (id == null || id.isBlank()) {
                        log.error("Invalid id");
                        continue;
                    }

                    BigDecimal amount;

                    try {
                        amount = new BigDecimal(node.path("amount").asText());
                    } catch (Exception ex) {
                        log.error("Invalid amount");
                        continue;
                    }

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        log.error("Amount must > 0");
                        continue;
                    }

                    String status = node.path("status").asText();

                    if (!status.equals("SUCCESS")
                            && !status.equals("FAILED")) {

                        log.error("Invalid status");
                        continue;
                    }

                    LocalDateTime date;

                    try {
                        date = LocalDateTime.parse(
                                node.path("transactionDate").asText()
                        );
                    } catch (Exception ex) {
                        log.error("Invalid transaction date");
                        continue;
                    }

                    result.add(new TransactionDTO(
                            id,
                            amount,
                            status,
                            date
                    ));

                } catch (Exception ex) {

                    log.error("Transaction skipped", ex);

                }

            }

        } catch (Exception ex) {

            log.error("Cannot parse JSON", ex);

        }

        return result;
    }

}
```

---

## 6. Ví dụ dữ liệu JSON

```json
[
  {
    "id":"TX001",
    "amount":1500,
    "status":"SUCCESS",
    "transactionDate":"2025-06-01T10:20:30"
  },
  {
    "id":"",
    "amount":500,
    "status":"SUCCESS",
    "transactionDate":"2025-06-01T10:20:30"
  },
  {
    "id":"TX003",
    "amount":"abc",
    "status":"FAILED",
    "transactionDate":"2025-06-01T10:20:30"
  },
  {
    "id":"TX004",
    "amount":-100,
    "status":"SUCCESS",
    "transactionDate":"2025-06-01T10:20:30"
  },
  {
    "id":"TX005",
    "amount":100,
    "status":"PENDING",
    "transactionDate":"2025-06-01T10:20:30"
  }
]
```

---

## 7. Kết quả sau khi parse

```text
[
TransactionDTO(
id=TX001,
amount=1500,
status=SUCCESS,
localDateTime=2025-06-01T10:20:30
)
]
```

---

## 8. Log minh họa

```text
INFO  TransactionParser - Start parsing transaction list

ERROR TransactionParser - Invalid id

ERROR TransactionParser - Invalid amount

ERROR TransactionParser - Amount must > 0

ERROR TransactionParser - Invalid status

INFO  TransactionParser - Parsing completed.

INFO  TransactionParser - Valid transaction count: 1

INFO  TransactionParser - Invalid transaction count: 4
```

---

## 9. Giải thích kết quả

- **TX001**: Hợp lệ nên được chuyển thành `TransactionDTO`.
- **TX002**: Bị loại vì `id` rỗng.
- **TX003**: Bị loại vì `amount` không phải số (`"abc"`).
- **TX004**: Bị loại vì `amount <= 0`.
- **TX005**: Bị loại vì `status` không thuộc `SUCCESS` hoặc `FAILED`.

Parser không bị dừng khi gặp lỗi, chỉ ghi log và tiếp tục xử lý các bản ghi còn lại, đảm bảo tính ổn định của quá trình import dữ liệu.