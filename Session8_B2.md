1. Nội dung Prompt gỡ lỗi do tôi thiết kế

Bạn là Senior Java Developer, Senior Debugger, Database Engineer và Software Architect với hơn 15 năm kinh nghiệm xử lý lỗi hệ thống ngân hàng.

Nhiệm vụ:

Đọc đoạn mã Java và Stack Trace được cung cấp.

Yêu cầu thực hiện theo các bước:

BƯỚC 1 - Phân tích lỗi

Giải nghĩa từng phần của Stack Trace.
Xác định chính xác Exception đang xảy ra.
Xác định vị trí phát sinh lỗi.
Giải thích nguyên nhân gốc rễ (Root Cause).
Giải thích tại sao lỗi chỉ xuất hiện khi executeUpdate() được gọi.

BƯỚC 2 - Phân tích rủi ro

Đánh giá các rủi ro:

Foreign Key Constraint Violation
Data Integrity Violation
Dữ liệu mồ côi (Orphan Data)
Runtime Failure
Poor User Experience

BƯỚC 3 - Refactor mã nguồn

Yêu cầu:

Kiểm tra userId có tồn tại trong bảng USERS trước khi INSERT.
Nếu userId không tồn tại:
Ném UserNotFoundException.
Không để Database ném Foreign Key Constraint Violation.
Sử dụng PreparedStatement.
Sử dụng try-with-resources.
Tách method existsUser().
Viết Clean Code.
Áp dụng Defensive Programming.

BƯỚC 4 - Xuất kết quả

Trả lời theo đúng thứ tự:

Giải nghĩa Stack Trace.
Root Cause.
Thuật toán xử lý.
UserNotFoundException.
TransactionRepository đã sửa.
Giải thích cải tiến về độ an toàn hệ thống.
2. Minh chứng chạy thực tế (Mẫu phản hồi AI)
PHÂN TÍCH STACK TRACE
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException

Referential integrity constraint violation

CONSTRAINT_FOREIGN_KEY_USER

TRANSACTIONS.USER_ID

REFERENCES USERS.ID

(99)
Giải nghĩa

Hệ thống đang cố gắng insert:

INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

với:

user_id = 99

Tuy nhiên trong bảng:

USERS

không tồn tại:

ID = 99

nên Database từ chối INSERT.

ROOT CAUSE
Sai lầm trong code
ps.setLong(2, userId);
ps.executeUpdate();

Code thực hiện INSERT trực tiếp mà không xác minh:

userId có tồn tại hay không
Điều gì xảy ra?

Giả sử:

USERS
ID
1
2
3

Code gọi:

saveTransaction(
    "TX001",
    99L,
    1000
);

Database kiểm tra:

TRANSACTIONS.USER_ID = 99

nhưng:

USERS.ID = 99

không tồn tại.

Do đó:

Foreign Key Constraint Violation

xuất hiện.

THUẬT TOÁN SAU KHI SỬA
Nhận request saveTransaction()

        ↓

Kiểm tra userId tồn tại?

        ↓

      YES
        ↓
      INSERT
        ↓
      SUCCESS

      NO
        ↓
UserNotFoundException
        ↓
Không gọi INSERT
UserNotFoundException
package com.securebank.exception;

public class UserNotFoundException extends RuntimeException {

    public UserNotFoundException(Long userId) {
        super("User not found with id = " + userId);
    }
}
TransactionRepository đã sửa an toàn
package com.securebank.repository;

import com.securebank.exception.UserNotFoundException;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount
    ) throws SQLException {

        if (!existsUser(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql =
                "INSERT INTO transactions " +
                "(id, user_id, amount) " +
                "VALUES (?, ?, ?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }

    private boolean existsUser(Long userId)
            throws SQLException {

        String sql =
                "SELECT 1 " +
                "FROM users " +
                "WHERE id = ?";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {

                return rs.next();
            }
        }
    }
}
LỢI ÍCH SAU KHI REFACTOR
Trước khi sửa
Application
     ↓
INSERT
     ↓
Database phát hiện lỗi
     ↓
JdbcSQLIntegrityConstraintViolationException
     ↓
Hệ thống sập
Sau khi sửa
Application
     ↓
Kiểm tra User
     ↓
Không tồn tại
     ↓
UserNotFoundException
     ↓
Thông báo nghiệp vụ rõ ràng
Điểm ăn điểm khi bảo vệ bài
Exception thực sự
JdbcSQLIntegrityConstraintViolationException
Nguyên nhân gốc rễ
Foreign Key Constraint Violation
Bảng bị vi phạm
TRANSACTIONS.USER_ID

tham chiếu tới

USERS.ID
Cách sửa chuẩn Senior Backend
Validate dữ liệu trước khi INSERT.
Không phụ thuộc Database để phát hiện lỗi nghiệp vụ.
Tạo UserNotFoundException.
Tách existsUser() theo SRP.
Dùng try-with-resources.
Áp dụng Defensive Programming và Fail Fast Validation.