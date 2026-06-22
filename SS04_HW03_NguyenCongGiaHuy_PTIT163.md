# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt chung chung như:

> "Mã này bị lỗi gì?"

rất dễ khiến AI bỏ sót lỗi logic vì yêu cầu này quá mơ hồ. Đoạn code trong bài không sai cú pháp, không bị lỗi biên dịch và cũng không có cảnh báo rõ ràng từ compiler.

Lỗi ở đây là lỗi logic trong vòng lặp bên trong:

```java
for (int j = i; j < arr.length; j++)
```

Do `j` bắt đầu từ `i`, nên ngay lần so sánh đầu tiên sẽ là:

```java
arr[i] == arr[i]
```

Điều kiện này luôn đúng, vì một phần tử đang tự so sánh với chính nó. Vì vậy, hàm sẽ luôn trả về `arr[0]`, kể cả khi mảng không có phần tử trùng lặp.

Ví dụ với mảng:

```java
{1, 2, 3, 4}
```

Mảng này không có phần tử trùng, nhưng hàm vẫn trả về `1`. Đây là lỗi logic biên, không phải lỗi cú pháp, nên nếu prompt không cung cấp test case cụ thể thì AI có thể chỉ kiểm tra bề mặt và bỏ qua lỗi thật sự.

---

## 2. Nội dung Prompt tối ưu mới thiết kế

```text
Hãy đóng vai trò là một Code Auditor chuyên kiểm tra lỗi logic trong mã Java.

Tôi có một hàm Java dùng để tìm phần tử trùng lặp đầu tiên trong mảng số nguyên. Code hiện tại không bị lỗi cú pháp, nhưng có lỗi logic khiến hàm luôn trả về phần tử đầu tiên của mảng.

Mã nguồn cần kiểm tra:

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}

Ca kiểm thử cụ thể:
- Input: int[] arr = {1, 2, 3, 4}
- Kết quả đúng mong muốn: null, vì mảng không có phần tử trùng
- Kết quả hiện tại của code lỗi: 1

Yêu cầu:
1. Phân tích nguyên nhân gốc rễ của lỗi logic.
2. Chỉ ra vì sao vòng lặp hiện tại làm phần tử tự so sánh với chính nó.
3. Sửa lại mã nguồn bằng cách sử dụng HashSet.
4. Đảm bảo độ phức tạp thời gian giảm từ O(N^2) xuống O(N).
5. Trình bày mã Java hoàn chỉnh trong khối code markdown.
6. Giải thích ngắn gọn bằng tiếng Việt.
```

---

## 3. Mã nguồn Java đã sửa sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        Set<Integer> seenNumbers = new HashSet<>();

        for (int number : arr) {
            if (seenNumbers.contains(number)) {
                return number;
            }

            seenNumbers.add(number);
        }

        return null;
    }
}
```

---

## 4. Giải thích ngắn gọn

Ở phiên bản đã sửa, em sử dụng `HashSet` để lưu các phần tử đã gặp.

Khi duyệt từng phần tử trong mảng:

* Nếu phần tử đã tồn tại trong `HashSet`, nghĩa là nó bị trùng, hàm sẽ trả về phần tử đó.
* Nếu chưa tồn tại, thêm phần tử đó vào `HashSet`.
* Nếu duyệt hết mảng mà không có phần tử nào trùng, hàm trả về `null`.

Cách làm này tránh việc phần tử tự so sánh với chính nó và cải thiện độ phức tạp từ `O(N^2)` xuống `O(N)`.
