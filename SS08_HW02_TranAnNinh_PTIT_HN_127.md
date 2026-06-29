# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## I. Nội dung Prompt gỡ lỗi do thiết kế

### Vai trò (Role)

Bạn là **Senior Java Developer** và **Java Debugger** với hơn 10 năm kinh nghiệm phát triển hệ thống ngân hàng sử dụng Java, JDBC và CSDL quan hệ.

Nhiệm vụ của bạn là phân tích Stack Trace, tìm Root Cause, giải thích nguyên nhân lỗi và tối ưu lại mã nguồn theo chuẩn Clean Code.

---

## Bối cảnh (Context)

Hệ thống SecureBank đang lưu giao dịch vào cơ sở dữ liệu H2.

Trong quá trình Insert dữ liệu vào bảng `transactions`, chương trình bị dừng và ném ra ngoại lệ `DataIntegrityViolationException` do vi phạm ràng buộc khóa ngoại (Foreign Key Constraint).

Dưới đây là toàn bộ mã nguồn gây lỗi.

### TransactionRepository.java

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation)

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);

        ps.setLong(2, userId);

        ps.setDouble(3, amount);

        ps.executeUpdate();
    }

}
```

---

### Stack Trace thực tế

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:

Referential integrity constraint violation:

"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS
FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";

SQL statement:

INSERT INTO transactions (id, user_id, amount)
VALUES (?, ?, ?)

[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)
```

---

## Yêu cầu thực hiện

Hãy đóng vai **Java Debugger chuyên nghiệp** và thực hiện theo đúng thứ tự sau.

### Bước 1

Giải thích từng dòng trong Stack Trace.

### Bước 2

Xác định Root Cause.

### Bước 3

Giải thích vì sao lỗi xảy ra.

### Bước 4

Đề xuất cách sửa tối ưu.

### Bước 5

Viết thêm lớp:

```java
UserNotFoundException
```

là Custom Exception.

### Bước 6

Viết thêm hàm

```java
boolean userExists(Long userId)
```

để kiểm tra user có tồn tại trong bảng Users hay không bằng câu lệnh:

```sql
SELECT COUNT(*)
FROM users
WHERE id = ?
```

### Bước 7

Nếu user không tồn tại:

```java
throw new UserNotFoundException(...)
```

không được để Database ném lỗi Foreign Key.

### Bước 8

Nếu user tồn tại mới thực hiện INSERT.

### Bước 9

Áp dụng:

- Java 17
- JDBC
- PreparedStatement
- try-with-resources
- Clean Code
- Comment đầy đủ
- Không dùng Framework ORM (Hibernate/JPA)

---

## Đầu ra mong muốn

AI phải trả lời theo đúng thứ tự sau:

1. Giải nghĩa Stack Trace
2. Root Cause
3. Hướng khắc phục
4. UserNotFoundException
5. TransactionRepository sau khi sửa
6. Giải thích vì sao cách sửa này an toàn hơn
7. Ví dụ kết quả chạy khi user không tồn tại
8. Ví dụ kết quả chạy khi user tồn tại

---

# II. Minh chứng chạy thực tế (Ví dụ phản hồi của AI)

## 1. Giải nghĩa Stack Trace

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException
```

Đây là ngoại lệ do H2 Database phát sinh khi dữ liệu vi phạm ràng buộc toàn vẹn (Integrity Constraint).

---

```text
Referential integrity constraint violation
```

Có nghĩa là dữ liệu đang vi phạm **Foreign Key Constraint**.

---

```text
FOREIGN KEY(USER_ID)
REFERENCES USERS(ID)
```

Trường `user_id` trong bảng `transactions` phải tham chiếu đến một bản ghi đã tồn tại trong bảng `users`.

---

```text
(99)
```

Hệ thống đang cố gắng lưu giao dịch với:

```text
user_id = 99
```

Nhưng trong bảng `users` không tồn tại người dùng có `id = 99`.

---

```text
TransactionRepository.java:13
```

Lỗi phát sinh tại dòng:

```java
ps.executeUpdate();
```

Do CSDL kiểm tra ràng buộc khóa ngoại trước khi thực hiện INSERT.

---

## 2. Root Cause

Nguyên nhân gốc rễ (Root Cause):

- Hàm `saveTransaction()` không kiểm tra sự tồn tại của `userId`.
- Chương trình gửi trực tiếp câu lệnh INSERT xuống cơ sở dữ liệu.
- Database phát hiện `user_id` không tồn tại trong bảng `users` và ném ngoại lệ `JdbcSQLIntegrityConstraintViolationException`.

---

## 3. Hướng khắc phục

Thay vì để CSDL phát hiện lỗi, cần:

1. Kiểm tra `userId` có tồn tại hay không bằng truy vấn `SELECT COUNT(*)`.
2. Nếu không tồn tại, ném `UserNotFoundException`.
3. Chỉ thực hiện INSERT khi `userId` hợp lệ.

Cách tiếp cận này giúp phát hiện lỗi sớm, dễ kiểm soát và tránh làm sập toàn bộ tiến trình.

---

## 4. UserNotFoundException

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(String message) {
        super(message);
    }

}
```

---

## 5. TransactionRepository sau khi sửa

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount
    ) throws Exception {

        if (!userExists(userId)) {
            throw new UserNotFoundException(
                    "User not found. ID = " + userId
            );
        }

        String sql =
                "INSERT INTO transactions(id,user_id,amount) VALUES(?,?,?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }

    }

    private boolean userExists(Long userId) throws Exception {

        String sql =
                "SELECT COUNT(*) FROM users WHERE id=?";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            ResultSet rs = ps.executeQuery();

            if (rs.next()) {
                return rs.getInt(1) > 0;
            }

        }

        return false;
    }

}
```

---

## 6. Vì sao cách sửa này an toàn hơn?

- Kiểm tra dữ liệu trước khi thao tác với cơ sở dữ liệu.
- Không phụ thuộc vào việc Database phát hiện lỗi.
- Chủ động ném `UserNotFoundException` với thông báo rõ ràng.
- Sử dụng `try-with-resources` giúp tự động đóng `PreparedStatement`, tránh rò rỉ tài nguyên.
- Dễ bảo trì, mở rộng và tuân thủ nguyên tắc Clean Code.

---

## 7. Ví dụ khi user không tồn tại

```text
Saving transaction...

Checking user...

User ID = 99

Result:

UserNotFoundException:
User not found. ID = 99

Transaction aborted.

No SQL INSERT executed.
```

---

## 8. Ví dụ khi user tồn tại

```text
Saving transaction...

Checking user...

User ID = 5

User exists.

Executing INSERT...

Transaction saved successfully.

Completed.
```

---

## Kết luận

Sau khi bổ sung bước kiểm tra `userId` trước khi thực hiện `INSERT`, hệ thống sẽ chủ động phát hiện lỗi ở tầng ứng dụng thay vì để cơ sở dữ liệu ném ngoại lệ vi phạm khóa ngoại. Điều này giúp mã nguồn dễ kiểm soát, cải thiện trải nghiệm gỡ lỗi và tăng độ ổn định của hệ thống.