# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

### 1. Nội dung Prompt gỡ lỗi thiết kế (Gửi cho AI)

"**[Role]** Hãy đóng vai trò là một Chuyên gia gỡ lỗi Java (Professional Java Debugger) có nhiều kinh nghiệm làm việc với cơ sở dữ liệu quan hệ.
**[Context]** Khi chạy thử phương thức lưu giao dịch của SecureBank, hệ thống đột ngột bị sập. Dưới đây là mã nguồn gây lỗi và dấu vết lỗi (Stack Trace) trên Console:
- Mã nguồn:
```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {
    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}

Chào bạn, đây là một lỗi cực kỳ phổ biến khi làm việc với Cơ sở dữ liệu quan hệ (RDBMS). Dưới đây là phần phân tích và cách khắc phục triệt để:

#### 1. Giải nghĩa và Nguyên nhân gốc rễ (Root Cause)

**Giải nghĩa Stack Trace:** Lỗi `JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation` báo hiệu rằng hệ thống đang cố gắng vi phạm tính toàn vẹn tham chiếu (khóa ngoại) của cơ sở dữ liệu H2. Cụ thể, thông báo `"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID)"` chỉ ra điểm chết: Bảng `transactions` có cột `user_id` đang liên kết (reference) tới cột `id` của bảng `users`.

**Nguyên nhân gốc rễ:**
Hệ thống của bạn đang cố gắng `INSERT` một giao dịch mới với một `userId` **không hề tồn tại** trong bảng `users`. Để bảo vệ tính toàn vẹn của dữ liệu (không thể có giao dịch của một "bóng ma"), cơ sở dữ liệu đã chủ động từ chối câu lệnh và ném ra ngoại lệ làm sập luồng thực thi của Java. Việc để lỗi văng trực tiếp từ tầng DB lên thẳng Console là một lỗ hổng thiết kế, ta cần chặn nó lại ở tầng Application (Java) bằng cách kiểm tra trước.

#### 2. Mã nguồn Java đã tối ưu và sửa lỗi

Dưới đây là mã nguồn đã được bổ sung thêm logic kiểm tra người dùng (Check Exists) và sử dụng Custom Exception. Tôi cũng bổ sung `try-with-resources` để đảm bảo các đối tượng JDBC (`PreparedStatement`, `ResultSet`) được đóng an toàn, tránh rò rỉ bộ nhớ (Memory Leak).

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

// 1. Tạo ngoại lệ tùy chỉnh (Custom Exception)
class UserNotFoundException extends RuntimeException {
    public UserNotFoundException(String message) {
        super(message);
    }
}

public class TransactionRepository {
    private Connection connection;

    // Giả sử connection được tiêm (inject) vào thông qua constructor
    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // BƯỚC 1: Kiểm tra xem user có tồn tại không
        if (!isUserExists(userId)) {
            // Ném ngoại lệ nghiệp vụ thay vì để DB ném lỗi kỹ thuật
            throw new UserNotFoundException("Không thể lưu giao dịch. Không tìm thấy người dùng với ID: " + userId);
        }

        // BƯỚC 2: Nếu user tồn tại, thực hiện lưu giao dịch
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        
        // Sử dụng try-with-resources để tự động đóng PreparedStatement
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        }
    }

    /**
     * Hàm phụ trợ kiểm tra sự tồn tại của userId trong CSDL
     */
    private boolean isUserExists(Long userId) throws Exception {
        String checkSql = "SELECT 1 FROM users WHERE id = ?";
        
        try (PreparedStatement ps = connection.prepareStatement(checkSql)) {
            ps.setLong(1, userId);
            try (ResultSet rs = ps.executeQuery()) {
                // Nếu ResultSet có dữ liệu (rs.next() == true), tức là user tồn tại
                return rs.next();
            }
        }
    }
}