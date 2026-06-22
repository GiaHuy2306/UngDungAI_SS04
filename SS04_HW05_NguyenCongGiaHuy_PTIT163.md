# BÀI 5: Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ

## 1. Ý đồ thiết kế quy trình 2 bước

Em thiết kế quy trình gồm 2 bước để tận dụng AI theo hướng lặp và kiểm chứng chéo.

Ở **Bước 1**, em yêu cầu AI sinh mã nguồn Java cho chức năng phát hiện giao dịch đáng ngờ theo đúng nghiệp vụ của hệ thống SmartCheck. Prompt tập trung vào việc mô tả rõ đầu vào, đầu ra, quy tắc nghiệp vụ và các trường hợp dữ liệu lỗi biên.

Ở **Bước 2**, em dùng một prompt khác để yêu cầu AI đóng vai trò chuyên gia tối ưu thuật toán, kiểm tra lại hiệu năng của mã nguồn sinh ra ở bước 1. Mục tiêu là phát hiện điểm nghẽn nếu code dùng hai vòng lặp lồng nhau `O(N^2)` và tối ưu lại bằng cách gom nhóm theo `cardId`, sắp xếp theo thời gian, sau đó chỉ so sánh các giao dịch lân cận. Cách này giúp giảm độ phức tạp xuống khoảng `O(N log N)`.

---

## 2. Prompt sinh mã nguồn - Bước 1

```text
Hãy đóng vai trò là một Java Software Engineer đang xây dựng chức năng Fraud Transaction Detector cho ứng dụng FinTech SmartCheck.

Nhiệm vụ:
Hãy tạo lớp Java tên FraudDetector với phương thức:

detectFraud(List<Transaction> transactions)

Yêu cầu nghiệp vụ:
1. Một giao dịch có amount > 100,000,000 VND phải được gắn cờ đáng ngờ.
2. Nếu có hai giao dịch liên tiếp trên cùng một thẻ cardId, được thực hiện tại hai địa điểm khác nhau, trong khoảng thời gian dưới 10 phút, thì cả hai giao dịch đều bị gắn cờ đáng ngờ.

Yêu cầu kỹ thuật:
- Sử dụng Java 8.
- Sử dụng Java Date Time API, cụ thể là LocalDateTime và Duration.
- Đầu vào là List<Transaction>.
- Đầu ra là List<Transaction> gồm các giao dịch đáng ngờ.
- Tạo class Transaction đầy đủ thuộc tính: transactionId, cardId, amount, location, transactionTime.
- Xử lý dữ liệu lỗi biên:
  + Nếu danh sách null hoặc rỗng thì trả về danh sách rỗng.
  + Nếu transaction bị null thì bỏ qua.
  + Nếu thiếu cardId, location hoặc transactionTime thì không dùng giao dịch đó để kiểm tra quy tắc địa điểm, nhưng vẫn có thể kiểm tra quy tắc amount nếu có dữ liệu.
- Không làm thay đổi dữ liệu gốc nếu không cần thiết.
- Trình bày mã nguồn Java hoàn chỉnh trong khối code markdown.
- Giải thích ngắn gọn bằng tiếng Việt.
```

---

## 3. Prompt kiểm chứng chéo hiệu năng - Bước 2

```text
Hãy đóng vai trò là một Java Performance Auditor và chuyên gia tối ưu thuật toán.

Dưới đây là mã nguồn FraudDetector được sinh ở bước trước. Hãy kiểm tra hiệu năng khi danh sách transactions có khoảng 10,000 phần tử.

Yêu cầu:
1. Phân tích điểm nghẽn hiệu năng nếu thuật toán đang dùng hai vòng lặp lồng nhau O(N^2).
2. Giải thích vì sao O(N^2) có thể làm hệ thống chậm khi số lượng giao dịch lớn.
3. Tối ưu thuật toán bằng cách:
   - Gom nhóm giao dịch theo cardId.
   - Sắp xếp giao dịch trong từng nhóm theo transactionTime.
   - Chỉ so sánh các giao dịch lân cận trong cùng một cardId.
4. Đưa độ phức tạp thời gian về khoảng O(N log N).
5. Giữ nguyên nghiệp vụ:
   - amount > 100,000,000 VND thì bị gắn cờ.
   - Hai giao dịch cùng cardId, khác location, cách nhau dưới 10 phút thì cả hai bị gắn cờ.
6. Xử lý an toàn các trường hợp null, danh sách rỗng, thiếu cardId, thiếu location hoặc thiếu transactionTime.
7. Trình bày mã nguồn Java hoàn chỉnh sau tối ưu trong khối code markdown.
8. Giải thích ngắn gọn bằng tiếng Việt.
```

---

## 4. Log chat minh chứng thực tế - Lượt chat 1

### User

```text
Hãy đóng vai trò là một Java Software Engineer đang xây dựng chức năng Fraud Transaction Detector cho ứng dụng FinTech SmartCheck.

Nhiệm vụ:
Hãy tạo lớp Java tên FraudDetector với phương thức detectFraud(List<Transaction> transactions).

Yêu cầu nghiệp vụ:
1. Một giao dịch có amount > 100,000,000 VND phải được gắn cờ đáng ngờ.
2. Nếu có hai giao dịch liên tiếp trên cùng một thẻ cardId, được thực hiện tại hai địa điểm khác nhau, trong khoảng thời gian dưới 10 phút, thì cả hai giao dịch đều bị gắn cờ đáng ngờ.

Yêu cầu kỹ thuật:
- Sử dụng Java 8.
- Sử dụng LocalDateTime và Duration.
- Đầu vào là List<Transaction>.
- Đầu ra là List<Transaction> gồm các giao dịch đáng ngờ.
- Xử lý danh sách null, rỗng, transaction null hoặc thiếu dữ liệu địa điểm.
- Trình bày mã nguồn Java hoàn chỉnh.
```

### AI

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

class Transaction {
    private String transactionId;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime transactionTime;

    public Transaction(String transactionId, String cardId, double amount, String location, LocalDateTime transactionTime) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getTransactionId() {
        return transactionId;
    }

    public String getCardId() {
        return cardId;
    }

    public double getAmount() {
        return amount;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}

public class FraudDetector {

    private static final double HIGH_VALUE_LIMIT = 100_000_000;
    private static final long TIME_LIMIT_MINUTES = 10;

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        List<Transaction> suspiciousTransactions = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return suspiciousTransactions;
        }

        for (Transaction transaction : transactions) {
            if (transaction == null) {
                continue;
            }

            if (transaction.getAmount() > HIGH_VALUE_LIMIT) {
                addIfNotExists(suspiciousTransactions, transaction);
            }
        }

        for (int i = 0; i < transactions.size(); i++) {
            Transaction first = transactions.get(i);

            if (!isValidForLocationCheck(first)) {
                continue;
            }

            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction second = transactions.get(j);

                if (!isValidForLocationCheck(second)) {
                    continue;
                }

                if (!first.getCardId().equals(second.getCardId())) {
                    continue;
                }

                long minutes = Math.abs(Duration.between(
                        first.getTransactionTime(),
                        second.getTransactionTime()
                ).toMinutes());

                if (minutes < TIME_LIMIT_MINUTES
                        && !first.getLocation().equals(second.getLocation())) {
                    addIfNotExists(suspiciousTransactions, first);
                    addIfNotExists(suspiciousTransactions, second);
                }
            }
        }

        return suspiciousTransactions;
    }

    private boolean isValidForLocationCheck(Transaction transaction) {
        return transaction != null
                && transaction.getCardId() != null
                && transaction.getLocation() != null
                && transaction.getTransactionTime() != null;
    }

    private void addIfNotExists(List<Transaction> list, Transaction transaction) {
        if (!list.contains(transaction)) {
            list.add(transaction);
        }
    }
}
```

### Nhận xét sau lượt chat 1

Mã nguồn trên đúng nghiệp vụ cơ bản, nhưng phần kiểm tra giao dịch cùng thẻ đang dùng hai vòng lặp lồng nhau:

```java
for (int i = 0; i < transactions.size(); i++) {
    for (int j = i + 1; j < transactions.size(); j++) {
        ...
    }
}
```

Vì vậy, độ phức tạp thời gian là `O(N^2)`. Khi danh sách có khoảng 10,000 giao dịch, số lần so sánh có thể rất lớn, làm hệ thống chậm.

---

## 5. Log chat minh chứng thực tế - Lượt chat 2

### User

```text
Hãy đóng vai trò là một Java Performance Auditor và chuyên gia tối ưu thuật toán.

Dưới đây là mã nguồn FraudDetector được sinh ở bước trước. Hãy kiểm tra hiệu năng khi danh sách transactions có khoảng 10,000 phần tử.

Yêu cầu:
1. Phân tích điểm nghẽn hiệu năng nếu thuật toán đang dùng hai vòng lặp lồng nhau O(N^2).
2. Giải thích vì sao O(N^2) có thể làm hệ thống chậm khi số lượng giao dịch lớn.
3. Tối ưu thuật toán bằng cách:
   - Gom nhóm giao dịch theo cardId.
   - Sắp xếp giao dịch trong từng nhóm theo transactionTime.
   - Chỉ so sánh các giao dịch lân cận trong cùng một cardId.
4. Đưa độ phức tạp thời gian về khoảng O(N log N).
5. Giữ nguyên nghiệp vụ.
6. Trình bày mã nguồn Java hoàn chỉnh sau tối ưu.
```

### AI

Phần code ở bước 1 có điểm nghẽn hiệu năng do sử dụng hai vòng lặp lồng nhau để so sánh từng cặp giao dịch. Với `N = 10,000`, số lần so sánh có thể xấp xỉ `N * N`, tức khoảng 100 triệu lần trong trường hợp xấu.

Cách tối ưu tốt hơn là:

* Duyệt một lần để kiểm tra giao dịch có giá trị lớn.
* Gom nhóm các giao dịch hợp lệ theo `cardId`.
* Sắp xếp từng nhóm theo `transactionTime`.
* Với mỗi nhóm, chỉ cần so sánh các giao dịch đứng cạnh nhau theo thời gian.

Mã nguồn tối ưu:

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

class Transaction {
    private String transactionId;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime transactionTime;

    public Transaction(String transactionId, String cardId, double amount, String location, LocalDateTime transactionTime) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getTransactionId() {
        return transactionId;
    }

    public String getCardId() {
        return cardId;
    }

    public double getAmount() {
        return amount;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}

public class FraudDetector {

    private static final double HIGH_VALUE_LIMIT = 100_000_000;
    private static final long TIME_LIMIT_MINUTES = 10;

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        Set<Transaction> suspiciousTransactions = new LinkedHashSet<>();
        Map<String, List<Transaction>> transactionsByCard = new HashMap<>();

        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        for (Transaction transaction : transactions) {
            if (transaction == null) {
                continue;
            }

            if (transaction.getAmount() > HIGH_VALUE_LIMIT) {
                suspiciousTransactions.add(transaction);
            }

            if (isValidForLocationCheck(transaction)) {
                transactionsByCard
                        .computeIfAbsent(transaction.getCardId(), key -> new ArrayList<>())
                        .add(transaction);
            }
        }

        for (List<Transaction> cardTransactions : transactionsByCard.values()) {
            cardTransactions.sort(Comparator.comparing(Transaction::getTransactionTime));

            for (int i = 0; i < cardTransactions.size() - 1; i++) {
                Transaction current = cardTransactions.get(i);
                Transaction next = cardTransactions.get(i + 1);

                long minutes = Math.abs(Duration.between(
                        current.getTransactionTime(),
                        next.getTransactionTime()
                ).toMinutes());

                if (minutes < TIME_LIMIT_MINUTES
                        && !current.getLocation().equals(next.getLocation())) {
                    suspiciousTransactions.add(current);
                    suspiciousTransactions.add(next);
                }
            }
        }

        return new ArrayList<>(suspiciousTransactions);
    }

    private boolean isValidForLocationCheck(Transaction transaction) {
        return transaction != null
                && transaction.getCardId() != null
                && !transaction.getCardId().trim().isEmpty()
                && transaction.getLocation() != null
                && !transaction.getLocation().trim().isEmpty()
                && transaction.getTransactionTime() != null;
    }
}
```

### Phân tích hiệu năng sau tối ưu

Ở phiên bản tối ưu, thuật toán không còn so sánh mọi cặp giao dịch với nhau nữa.

Độ phức tạp gồm:

* Duyệt danh sách ban đầu: `O(N)`.
* Gom nhóm theo `cardId`: `O(N)`.
* Sắp xếp các nhóm theo thời gian: tổng thể khoảng `O(N log N)`.
* So sánh các giao dịch lân cận trong từng nhóm: `O(N)`.

Vì vậy, độ phức tạp tổng quát là khoảng:

```text
O(N log N)
```

Cách này phù hợp hơn khi hệ thống SmartCheck phải xử lý khoảng 10,000 giao dịch hoặc nhiều hơn.

---

## 6. Kết luận

Qua quy trình 2 bước, em thấy prompt đầu tiên giúp AI sinh được mã nguồn đúng nghiệp vụ, còn prompt thứ hai giúp kiểm toán chéo và tối ưu hiệu năng.

Phiên bản đầu tiên có thể đúng về mặt chức năng nhưng dùng hai vòng lặp lồng nhau `O(N^2)`, chưa phù hợp khi dữ liệu lớn.

Phiên bản cuối cùng sử dụng cách gom nhóm theo `cardId`, sắp xếp theo `transactionTime` và so sánh các giao dịch lân cận. Nhờ đó, thuật toán được tối ưu về khoảng `O(N log N)`, phù hợp hơn cho hệ thống FinTech SmartCheck.
