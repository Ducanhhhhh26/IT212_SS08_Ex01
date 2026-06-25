# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên (Edge Cases) có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ
Dữ liệu từ hệ thống Core Banking cũ thường chứa nhiều "rác" hoặc không tuân thủ nghiêm ngặt các kiểu dữ liệu hiện đại. Khi tiến hành import, các trường hợp biên sau cần được xử lý triệt để:
- **Đối với trường `id`**: Thiếu key `id`, giá trị `null`, chuỗi rỗng (`""`), hoặc chứa các ký tự đặc biệt không thể làm định danh.
- **Đối với trường `amount`**:
  - Không tồn tại hoặc bằng `null`.
  - Sai kiểu dữ liệu: Hệ thống gửi chuỗi (String) không thể chuyển đổi sang số (ví dụ: `"abc"`, `"1,000"` có dấu phẩy).
  - Vi phạm quy tắc nghiệp vụ: Số tiền bị âm (`< 0`) hoặc bằng `0` trong khi giao dịch yêu cầu số tiền dương.
- **Đối với trường `status`**: Thiếu key, hoặc chứa các giá trị ngoài luồng như chữ thường (`"success"`), sai chính tả (`"SUCESS"`), hoặc các trạng thái không xác định (`"PENDING"`, `"UNKNOWN"`).
- **Đối với trường `transactionDate`**: Sai định dạng thời gian (không chuẩn ISO-8601), giá trị ngày tháng không hợp lệ trên thực tế (ví dụ: ngày 30 tháng 2), hoặc thiếu giá trị.
- **Lỗi cấu trúc toàn cục**: JSON không phải là một mảng `[]`, sai ngoặc, thiếu dấu phẩy khiến không thể parse cấp độ Root.

---

## 2. Prompt tối ưu để yêu cầu AI sinh mã

Dưới đây là prompt thiết kế đầy đủ cấu phần yêu cầu AI sinh code (Roles, Task, Context/Constraints, Format):

```text
Đóng vai trò là Senior Java Developer, hãy viết mã nguồn cho lớp `TransactionParser` để tích hợp và nhập danh sách giao dịch từ hệ thống Core Banking cũ chuyển sang dưới dạng một chuỗi JSON thô (Raw JSON string).

**1. Đầu vào (Input):**
- Một chuỗi JSON thô đại diện cho mảng danh sách các giao dịch. Mỗi giao dịch bao gồm các trường: `id` (String), `amount` (BigDecimal/Double), `status` (String), `transactionDate` (String định dạng ISO-8601).
- Chú ý: Dữ liệu này chứa nhiều lỗi biên như dòng thiếu `id`, `amount` là chuỗi không hợp lệ (ví dụ: "abc") hoặc bị âm, `status` chứa giá trị rác.

**2. Đầu ra (Output):**
- Phương thức parse phải trả về đối tượng `List<TransactionDTO>`.
- `TransactionDTO` phải được định nghĩa bằng cấu trúc Java 17 `record` gồm các trường: `id` (String), `amount` (BigDecimal), `status` (String), `localDateTime` (LocalDateTime).

**3. Ràng buộc kỹ thuật:**
- Sử dụng thư viện Jackson `ObjectMapper` (của Spring Boot) để thực hiện parse JSON.
- Phải có logic kiểm duyệt dữ liệu (validation) nghiêm ngặt cho từng dòng:
  - `id` không được rỗng hoặc null.
  - `amount` phải > 0.
  - `status` chỉ được chấp nhận "SUCCESS" hoặc "FAILED".
- Yêu cầu chịu lỗi (Fault Tolerance): Không parse trực tiếp vào đối tượng Array DTO để tránh exception sập toàn bộ luồng. Thay vào đó, nếu có một dòng dữ liệu không hợp lệ, hãy bỏ qua dòng đó, ghi log cảnh báo bằng `slf4j` (chỉ rõ phần tử bị lỗi), và tiếp tục tiến trình đọc các dòng còn lại.

**4. Yêu cầu Dry-run CoT (Chain of Thought):**
- Trước khi đưa ra code, hãy trình bày luồng suy luận từng bước và phác thảo thuật toán xử lý JSON bẩn của bạn.
```

---

## 3. Minh chứng chạy thực tế (Kết quả AI phản hồi dựa trên Prompt)

Dưới đây là phản hồi chi tiết từ AI khi nhận được prompt phía trên:

### Luồng suy luận từng bước (Chain of Thought) và Phác thảo thuật toán
**1. Phân tích bài toán:**
- Dữ liệu đầu vào là một chuỗi JSON có rủi ro "bẩn" rất cao (sai type, rỗng, sai business logic). 
- Nếu deserialize trực tiếp `ObjectMapper.readValue(json, TransactionDTO[].class)`, một Exception như `InvalidFormatException` ở một dòng sẽ làm văng Exception và ngừng toàn bộ tiến trình.
- Để chịu lỗi trên từng dòng, ta cần dùng Jackson đọc JSON thô thành dạng cây `JsonNode` (node array). Bằng cách duyệt qua từng element trong ArrayNode, ta có thể `try-catch` cục bộ cho từng phần tử.

**2. Thuật toán cụ thể:**
- **Bước 1**: Khởi tạo `ObjectMapper` và `Logger` (SLF4J). Tạo một danh sách `validTransactions` rỗng để chứa kết quả.
- **Bước 2**: Dùng `ObjectMapper.readTree(jsonString)` để chuyển chuỗi thành cây JSON. Kiểm tra xem root có phải là một mảng (`isArray()`) hay không.
- **Bước 3**: Lặp qua từng `JsonNode` trong mảng. Trong mỗi vòng lặp, mở một khối `try-catch` riêng.
- **Bước 4 - Trích xuất và Validation:**
  - Lấy `id`: Kiểm tra `hasNonNull("id")`. Lấy dạng text và check `isBlank()`.
  - Lấy `amount`: Lấy dạng text, parse sang `BigDecimal` (để tránh mất mát độ chính xác), kiểm tra `amount.compareTo(BigDecimal.ZERO) > 0`. Nếu amount là "abc", `new BigDecimal("abc")` sẽ văng `NumberFormatException` và được catch bên dưới.
  - Lấy `status`: Lấy text, kiểm tra xem có bằng "SUCCESS" hoặc "FAILED" không.
  - Lấy `transactionDate`: Lấy text, parse sang `LocalDateTime` bằng `LocalDateTime.parse`.
- **Bước 5**: Nếu tất cả valid, khởi tạo record `TransactionDTO` và thêm vào danh sách. Nếu có bất kỳ lỗi logic nào, ném `IllegalArgumentException` để nhảy vào `catch` cục bộ.
- **Bước 6**: Tại khối `catch` cục bộ, ghi log cảnh báo thông tin node đang xử lý và `continue` vòng lặp tiếp theo.

### Mã nguồn Java 17

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

// 1. Khai báo Record TransactionDTO (Java 17)
public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {}

// 2. Class xử lý parse giao dịch
public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Input JSON string is null or empty");
            return validTransactions;
        }

        try {
            // Đọc JSON thành dạng Tree Node để xử lý từng phần tử độc lập
            JsonNode rootNode = objectMapper.readTree(rawJson);

            if (!rootNode.isArray()) {
                log.error("Expected JSON to be an array but got something else.");
                return validTransactions;
            }

            for (JsonNode node : rootNode) {
                try {
                    // Trích xuất và validate ID
                    if (!node.hasNonNull("id") || node.get("id").asText().isBlank()) {
                        throw new IllegalArgumentException("Missing or empty 'id'");
                    }
                    String id = node.get("id").asText().trim();

                    // Trích xuất và validate Amount
                    if (!node.hasNonNull("amount")) {
                        throw new IllegalArgumentException("Missing 'amount'");
                    }
                    // Parse text -> BigDecimal để catch lỗi chuỗi không phải số ("abc")
                    BigDecimal amount = new BigDecimal(node.get("amount").asText());
                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        throw new IllegalArgumentException("Amount must be greater than 0");
                    }

                    // Trích xuất và validate Status
                    if (!node.hasNonNull("status")) {
                        throw new IllegalArgumentException("Missing 'status'");
                    }
                    String status = node.get("status").asText().trim();
                    if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
                        throw new IllegalArgumentException("Invalid status, must be SUCCESS or FAILED: " + status);
                    }

                    // Trích xuất và validate TransactionDate
                    if (!node.hasNonNull("transactionDate")) {
                        throw new IllegalArgumentException("Missing 'transactionDate'");
                    }
                    String dateStr = node.get("transactionDate").asText().trim();
                    LocalDateTime transactionDate = LocalDateTime.parse(dateStr, DateTimeFormatter.ISO_DATE_TIME);

                    // Add vào danh sách nếu mọi thứ hợp lệ
                    validTransactions.add(new TransactionDTO(id, amount, status, transactionDate));

                } catch (Exception e) {
                    // Ghi log lỗi của phần tử này và bỏ qua (không làm chết toàn bộ tiến trình)
                    log.warn("Failed to parse transaction row. Error: {}. Raw data: {}", e.getMessage(), node.toString());
                }
            }

        } catch (JsonProcessingException e) {
            log.error("Failed to parse the root JSON string.", e);
        }

        return validTransactions;
    }
}
```
