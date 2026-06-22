# BÀI 4: Phân tích & Lựa chọn Prompt lặp tối ưu hóa thuật toán

## 1. Đáp án lựa chọn

Em chọn **phương án B**.

---

## 2. Giải thích lý do lựa chọn phương án B

Phương án B là lựa chọn tối ưu nhất vì phản hồi này nêu rất rõ vấn đề của mã nguồn ban đầu và yêu cầu cải thiện bằng thông số thuật toán cụ thể.

Phương án B chỉ ra rằng hàm `fib` đang dùng đệ quy cổ điển, có độ phức tạp thời gian rất lớn, khoảng `O(2^N)`. Do đó, khi tính `fib(50)`, chương trình có thể chạy rất chậm hoặc bị treo.

Điểm mạnh của phương án B là:

* Nêu đúng nguyên nhân khiến chương trình chậm: dùng đệ quy lặp lại nhiều phép tính.
* Đưa ra kỹ thuật tối ưu rõ ràng: sử dụng Quy hoạch động, có thể là Tabulation hoặc Memoization.
* Nêu rõ mục tiêu về độ phức tạp thời gian: giảm xuống `O(N)`.
* Nêu rõ ràng buộc về độ phức tạp không gian: `O(1)` hoặc `O(N)`.
* Yêu cầu giữ nguyên kiểu trả về `long`, tránh việc AI tự ý đổi sang kiểu dữ liệu khác.

Vì vậy, phương án B phù hợp với kỹ thuật **Iterative Prompting**, vì nó phản hồi lại kết quả chưa tốt ở lượt trước, chỉ rõ lỗi hiệu năng và đưa ra yêu cầu cải thiện cụ thể.

---

## 3. Phân tích nhược điểm của các phương án còn lại

### 3.1. Phương án A

Phương án A:

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Phương án A chưa đạt yêu cầu vì quá chung chung. Câu này chỉ nói code chạy chậm nhưng không chỉ rõ nguyên nhân chậm là do đệ quy cổ điển có độ phức tạp `O(2^N)`.

Ngoài ra, phương án A cũng không nêu rõ:

* Cần dùng kỹ thuật Quy hoạch động.
* Cần đưa độ phức tạp thời gian về `O(N)`.
* Cần giữ nguyên kiểu trả về `long`.
* Cần giới hạn độ phức tạp không gian.

Vì prompt không đủ cụ thể, AI có thể viết lại bằng một cách khác nhưng chưa chắc tối ưu đúng yêu cầu. Ví dụ, AI có thể chỉ chỉnh sửa nhỏ trong code cũ hoặc vẫn dùng đệ quy chưa hiệu quả.

Do đó, phương án A không đủ mạnh để hướng AI tạo ra lời giải tối ưu.

---

### 3.2. Phương án C

Phương án C:

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

Phương án C không phù hợp vì định hướng sai kỹ thuật. Vấn đề chính của hàm Fibonacci ban đầu không phải là thiếu chạy song song, mà là thuật toán đệ quy bị lặp lại quá nhiều phép tính.

Java Stream API hoặc `parallel` không giải quyết được bản chất của vấn đề. Nếu vẫn giữ cách tính đệ quy kém hiệu quả, việc chạy song song có thể còn làm chương trình phức tạp hơn và tốn tài nguyên hơn.

Nhược điểm của phương án C là:

* Không yêu cầu sử dụng Quy hoạch động.
* Không chỉ ra độ phức tạp hiện tại `O(2^N)`.
* Không đặt mục tiêu giảm xuống `O(N)`.
* Có thể làm code khó hiểu hơn.
* Dùng parallel không phù hợp với bài toán cần tối ưu thuật toán cốt lõi.
* Không nêu ràng buộc giữ nguyên kiểu trả về `long`.

Vì vậy, phương án C có thể tạo ra code nhìn hiện đại hơn nhưng không giải quyết đúng nguyên nhân khiến chương trình bị treo.

---

## 4. Kết luận

Tóm lại, em chọn **phương án B** vì đây là phản hồi rõ ràng, có thông số thuật toán cụ thể và có ràng buộc kỹ thuật đầy đủ.

Phương án A quá mơ hồ, còn phương án C định hướng sai kỹ thuật. Phương án B là lựa chọn phù hợp nhất để yêu cầu AI tối ưu mã Fibonacci bằng kỹ thuật Quy hoạch động và giảm độ phức tạp thời gian xuống `O(N)`.
