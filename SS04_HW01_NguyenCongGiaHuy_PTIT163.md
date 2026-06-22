# BÀI 1: Phân tích & Lựa chọn Prompt tối ưu

## Đáp án lựa chọn: B

Em lựa chọn **phương án B** là prompt tối ưu nhất.

Phương án B:

> "Hãy đóng vai trò là một Java Senior Developer. Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm). Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

---

## 1. Vì sao phương án B là tối ưu nhất?

Theo em, phương án B là lựa chọn tốt nhất vì prompt này có đầy đủ 5 thành phần quan trọng của một prompt hiệu quả, gồm: **Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng đầu ra**.

---

## 2. Phân tích phương án B theo 5 thành phần Prompt

### 2.1. Vai trò

Phương án B có nêu rõ vai trò:

> "Hãy đóng vai trò là một Java Senior Developer."

Điều này giúp AI hiểu rằng nó cần trả lời dưới góc nhìn của một lập trình viên Java có kinh nghiệm. Khi đóng vai trò Java Senior Developer, AI sẽ có xu hướng chú ý nhiều hơn đến chất lượng mã nguồn, khả năng bảo trì, tính rõ ràng và các nguyên tắc Clean Code.

Đây là điểm tốt hơn so với việc chỉ yêu cầu chung chung là “sửa code” hoặc “làm code đẹp hơn”.

---

### 2.2. Mục tiêu

Phương án B nêu mục tiêu rất cụ thể:

> "Tái cấu trúc logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ."

Mục tiêu này khớp trực tiếp với yêu cầu đề bài. Đề bài yêu cầu dùng **guard clauses / return sớm** để giảm các câu lệnh `if-else` lồng nhau. Vì vậy, AI sẽ hiểu rõ nhiệm vụ chính là refactor lại code theo hướng return sớm, chứ không phải viết lại hoàn toàn logic hoặc dùng một kỹ thuật khác.

---

### 2.3. Ngữ cảnh

Phương án B có nhắc đến ngữ cảnh cụ thể là:

> "class DiscountService"

Ngữ cảnh này giúp AI biết đoạn mã đang xử lý thuộc một lớp Java dùng để tính toán chiết khấu hóa đơn. Đây là logic nghiệp vụ, nên khi refactor cần đặc biệt cẩn thận để không làm thay đổi kết quả tính toán ban đầu.

---

### 2.4. Ràng buộc

Phương án B đưa ra các ràng buộc rõ ràng:

> "Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11."

Đây là phần rất quan trọng. Khi tái cấu trúc mã nguồn, mục tiêu không phải là thay đổi chức năng mà là làm code dễ đọc và dễ bảo trì hơn. Nếu không có ràng buộc này, AI có thể tự ý thay đổi nghiệp vụ hoặc thay đổi method signature.

Các ràng buộc trong phương án B giúp đảm bảo:

- Không thay đổi cách tính chiết khấu.
- Không đổi tham số đầu vào `String type`, `double amount`, `boolean isHoliday`.
- Không đổi kiểu trả về `double`.
- Không dùng cú pháp vượt quá Java 11.

Logic nghiệp vụ cần được giữ nguyên như sau:

| Trường hợp | Mức chiết khấu |
|---|---:|
| Khách VIP, amount > 1000, ngày lễ | 25% |
| Khách VIP, amount > 1000, không phải ngày lễ | 20% |
| Khách VIP, amount <= 1000 | 15% |
| Khách không phải VIP, amount > 500, ngày lễ | 10% |
| Khách không phải VIP, amount > 500, không phải ngày lễ | 5% |
| Các trường hợp còn lại | 0% |

---

### 2.5. Định dạng đầu ra

Phương án B yêu cầu rõ định dạng:

> "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Điều này giúp câu trả lời của AI dễ sử dụng hơn. AI sẽ không chỉ đưa ra mô tả lý thuyết mà còn phải cung cấp mã Java hoàn chỉnh và có phần giải thích ngắn. Định dạng này cũng phù hợp với yêu cầu của bài thực hành.

---

## 3. Ví dụ kết quả refactor phù hợp với phương án B

Dưới đây là một cách refactor sử dụng guard clauses mà vẫn giữ nguyên logic nghiệp vụ ban đầu:

```java
public class DiscountService {

    public double calculateDiscount(String type, double amount, boolean isHoliday) {
        if ("VIP".equals(type)) {
            if (amount <= 1000) {
                return amount * 0.15;
            }

            if (isHoliday) {
                return amount * 0.25;
            }

            return amount * 0.20;
        }

        if (amount <= 500) {
            return 0;
        }

        if (isHoliday) {
            return amount * 0.10;
        }

        return amount * 0.05;
    }
}
```

## 4. Lý do loại trừ các phương án còn lại

### 4.1. Phương án A

Phương án A:

> "Tái cấu trúc code Java trên để nó đẹp hơn."

Theo em, phương án A không phải là lựa chọn tối ưu vì nội dung prompt quá chung chung và chưa đủ rõ ràng. Cụm từ “đẹp hơn” là một yêu cầu mang tính cảm tính, không xác định cụ thể AI cần cải thiện điều gì trong đoạn mã.

Phương án A có các nhược điểm chính sau:

- Không nêu rõ vai trò của AI khi thực hiện nhiệm vụ.
- Không chỉ rõ mục tiêu là phải dùng guard clauses hay return sớm.
- Không nhắc đến việc phải giữ nguyên logic nghiệp vụ tính chiết khấu.
- Không có ràng buộc về kiểu dữ liệu đầu vào và đầu ra.
- Không nêu rõ phiên bản Java cần sử dụng.
- Không yêu cầu định dạng đầu ra cụ thể.

Vì thiếu các thông tin trên, AI có thể hiểu sai yêu cầu. Ví dụ, AI có thể chỉ căn chỉnh lại format code, đổi tên biến, hoặc viết lại code theo một cách khác nhưng vẫn giữ nhiều if-else lồng nhau. Thậm chí, AI cũng có thể tự ý thay đổi logic tính chiết khấu vì prompt không yêu cầu phải bảo toàn nghiệp vụ ban đầu.

Do đó, phương án A dễ dẫn đến kết quả không đúng trọng tâm của đề bài và không đảm bảo chất lượng refactor.

---

### 4.2. Phương án C

Phương án C:

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

Theo em, phương án C cũng không phải là lựa chọn tối ưu vì nó định hướng sai kỹ thuật so với yêu cầu của đề bài. Đề bài yêu cầu tái cấu trúc code bằng cách sử dụng guard clauses / return sớm, nhưng phương án C lại yêu cầu sử dụng Java Stream API.

Java Stream API thường phù hợp khi xử lý các tập hợp dữ liệu như List, Set hoặc Map. Trong khi đó, đoạn mã DiscountService chỉ là logic điều kiện đơn giản để tính chiết khấu dựa trên loại khách hàng, số tiền và ngày lễ. Vì vậy, việc dùng Stream API trong trường hợp này là không cần thiết và có thể làm code trở nên khó hiểu hơn.

Phương án C có các nhược điểm chính sau:

- Không đúng với yêu cầu chính là sử dụng guard clauses / return sớm.
- Dùng Stream API không phù hợp với bài toán điều kiện đơn giản.
- Quá tập trung vào việc viết code “ngắn gọn nhất có thể” thay vì dễ đọc và dễ bảo trì.
- Có nguy cơ làm thay đổi logic nghiệp vụ ban đầu.
- Không nêu rõ phải giữ nguyên kiểu dữ liệu đầu vào và đầu ra.
- Không nêu phiên bản Java cần sử dụng.
- Không yêu cầu định dạng đầu ra cụ thể.

Ngoài ra, nếu AI cố gắng dùng Stream API cho bài toán này, code có thể bị viết theo hướng phức tạp hóa không cần thiết. Mặc dù code có thể ngắn hơn, nhưng chưa chắc đã sạch hơn hoặc dễ bảo trì hơn. Điều này đi ngược lại tinh thần Clean Code.

Do đó, phương án C không phù hợp vì vừa không bám sát yêu cầu đề bài, vừa có nguy cơ tạo ra lời giải khó hiểu hoặc sai logic.