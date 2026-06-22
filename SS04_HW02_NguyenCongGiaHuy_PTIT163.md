# BÀI 2: Tối ưu Prompt giải nghĩa Stack Trace và gỡ lỗi

## 1. Nội dung Prompt sau khi tối ưu

````text
Hãy đóng vai trò là một Java Debugger có kinh nghiệm.

Tôi đang chạy thử lớp UserManager trong Java thì chương trình bị lỗi NullPointerException.

Đây là mã nguồn gây lỗi:

```java
import java.util.List;

public class UserManager {

    private List<String> users; // Danh sách chưa được khởi tạo

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
````

Đây là Stack Trace thực tế:

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

Yêu cầu:

* Giải thích nguyên nhân gốc rễ của lỗi.
* Chỉ ra dòng code gây lỗi.
* Đề xuất cách sửa an toàn nhất bằng cách khởi tạo danh sách bằng ArrayList.
* Không phá vỡ tính bao đóng của OOP, tức là vẫn giữ users là private.
* Trình bày mã nguồn Java hoàn chỉnh trong khối code markdown.
* Giải thích ngắn gọn bằng tiếng Việt.

````

---

## 2. Đoạn mã Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    private List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }
}
````

---

## 3. Giải thích ngắn gọn

Lỗi `NullPointerException` xảy ra vì biến `users` chỉ mới được khai báo nhưng chưa được khởi tạo, nên giá trị của nó là `null`.

Khi chương trình gọi:

```java
users.add(user);
```

Java không thể gọi phương thức `add()` trên một đối tượng đang là `null`, nên chương trình bị lỗi.

Cách sửa an toàn là khởi tạo `users` trong constructor bằng `new ArrayList<>()`. Cách này vẫn giữ `users` là `private`, nên không phá vỡ tính bao đóng trong OOP.
