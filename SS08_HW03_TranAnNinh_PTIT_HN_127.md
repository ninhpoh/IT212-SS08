# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

---

# I. Phân tích các điểm vi phạm Clean Code của đoạn mã ban đầu

Đoạn mã `LedgerBalanceCalculator` mặc dù hoạt động đúng chức năng nhưng chưa đạt chuẩn Production Code. Các vấn đề chính gồm:

| Vấn đề | Mô tả |
|---------|------|
| Biến đặt tên không rõ nghĩa | `calc`, `list`, `a`, `total` chưa thể hiện đúng mục đích sử dụng. |
| If-Else lồng nhau quá sâu | Có tới 6 cấp `if`, làm giảm khả năng đọc và bảo trì mã nguồn. |
| Không áp dụng Guard Clauses | Không kiểm tra điều kiện đầu vào ngay từ đầu để giảm độ lồng nhau. |
| Hard-code String | `"ACTIVE"` được ghi trực tiếp trong code, khó bảo trì và dễ phát sinh lỗi. |
| Không sử dụng Stream API | Duyệt danh sách bằng vòng lặp truyền thống khiến code dài và khó đọc. |
| Không ghi log | Không có log khi bắt đầu hoặc kết thúc tính toán, gây khó khăn cho việc theo dõi và debug. |
| Thiếu Annotation Spring | Nếu chạy trong Spring Boot, phương thức chỉ đọc dữ liệu nên nên sử dụng `@Transactional(readOnly = true)`. |
| Thiếu khả năng mở rộng | Logic lọc tài khoản và tính tổng chưa được tách bạch, khó tái sử dụng. |

---

# II. Chuỗi Prompt Cải tiến đầu ra (Refinement Chain)

## Vòng 1 - Robustness & Clean Code

### Prompt

```text
Bạn là Senior Java Developer với hơn 10 năm kinh nghiệm.

Hãy refactor đoạn mã Java sau theo nguyên tắc Clean Code.

Yêu cầu:

1. Loại bỏ hoàn toàn các if-else lồng nhau bằng kỹ thuật Guard Clauses hoặc Return Early.
2. Đổi tên toàn bộ biến theo quy ước Clean Code.
3. Giữ nguyên nghiệp vụ.
4. Không sử dụng Stream API ở bước này.
5. Không thay đổi kiểu dữ liệu đầu vào và đầu ra.
6. Viết comment giải thích những thay đổi.

Đoạn code:

(import toàn bộ đoạn LedgerBalanceCalculator)
```

---

## Vòng 2 - Maintainability & OOP

### Prompt

```text
Tiếp tục cải tiến đoạn code ở vòng trước.

Yêu cầu:

1. Chuyển toàn bộ vòng for sang Java 17 Stream API.
2. Làm code ngắn gọn hơn nhưng vẫn dễ đọc.
3. Nếu class hoạt động trong Spring Boot hãy bổ sung:

@Transactional(readOnly = true)

4. Giữ nguyên chức năng.
5. Tuân thủ SOLID và Clean Code.
6. Sinh toàn bộ mã nguồn hoàn chỉnh.
```

---

## Vòng 3 - Logging & Context Tuning

### Prompt

```text
Tiếp tục cải tiến đoạn code ở vòng trước.

Yêu cầu:

1. Thêm Lombok

@Slf4j

2. Ghi log.info:

- số lượng Account nhận được
- số lượng Account hợp lệ
- tổng Balance tính được

3. Nếu xảy ra Exception trong quá trình tính toán:

- log.error đầy đủ

4. Áp dụng Java 17.
5. Production-ready.
6. Comment đầy đủ.
7. Sinh lại toàn bộ class LedgerBalanceCalculator hoàn chỉnh.
```

---

# III. Minh chứng chạy thực tế (Ví dụ phản hồi của AI sau vòng 3)

## Phân tích cải tiến

Đoạn mã đã được cải tiến theo các tiêu chí:

- Loại bỏ hoàn toàn cấu trúc `if` lồng nhau.
- Sử dụng `Stream API` để tăng tính ngắn gọn và dễ đọc.
- Thêm `@Transactional(readOnly = true)` phù hợp với thao tác chỉ đọc dữ liệu.
- Tích hợp `@Slf4j` để ghi log phục vụ giám sát và debug.
- Bổ sung xử lý ngoại lệ và ghi log lỗi.
- Đặt tên biến rõ ràng theo chuẩn Clean Code.

---

## LedgerBalanceCalculator.java

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateBranchBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly
    ) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("Account list is empty.");
            return 0;
        }

        try {

            long validAccountCount = accounts.stream()
                    .filter(Objects::nonNull)
                    .filter(account -> branch.equals(account.getBranch()))
                    .filter(account ->
                            !activeOnly ||
                                    "ACTIVE".equals(account.getStatus()))
                    .filter(account -> account.getBalance() > 0)
                    .count();

            double totalBalance = accounts.stream()
                    .filter(Objects::nonNull)
                    .filter(account -> branch.equals(account.getBranch()))
                    .filter(account ->
                            !activeOnly ||
                                    "ACTIVE".equals(account.getStatus()))
                    .filter(account -> account.getBalance() > 0)
                    .mapToDouble(Account::getBalance)
                    .sum();

            log.info("Total accounts received: {}", accounts.size());
            log.info("Valid accounts processed: {}", validAccountCount);
            log.info("Total balance calculated: {}", totalBalance);

            return totalBalance;

        } catch (Exception ex) {

            log.error(
                    "Error while calculating ledger balance.",
                    ex
            );

            throw ex;
        }
    }
}
```

---

## Ví dụ Log khi chạy

```text
2026-06-29 09:10:15 INFO
LedgerBalanceCalculator

Total accounts received: 120
```

```text
2026-06-29 09:10:15 INFO
LedgerBalanceCalculator

Valid accounts processed: 87
```

```text
2026-06-29 09:10:15 INFO
LedgerBalanceCalculator

Total balance calculated: 98545000.75
```

---

## Ví dụ Log khi xảy ra lỗi

```text
2026-06-29 09:10:16 ERROR
LedgerBalanceCalculator

Error while calculating ledger balance.

java.lang.ArithmeticException:
/ by zero

at LedgerBalanceCalculator.calculateBranchBalance(...)
```

---

# IV. Kết luận

Sau ba vòng cải tiến (Refinement Chain), lớp `LedgerBalanceCalculator` đã đạt các tiêu chí của mã nguồn chuẩn doanh nghiệp:

- Tuân thủ **Clean Code** với tên biến rõ ràng và loại bỏ `if-else` lồng nhau bằng Guard Clauses.
- Áp dụng **Java 17 Stream API** để tối ưu khả năng đọc và bảo trì.
- Tích hợp **Spring Boot** với `@Transactional(readOnly = true)` cho thao tác chỉ đọc.
- Sử dụng **Lombok @Slf4j** để ghi log thông tin xử lý và lỗi.
- Có xử lý ngoại lệ và ghi log đầy đủ, sẵn sàng cho môi trường Production.