# Phần 1 - Phân tích logic

## Lựa chọn giữa @Secured và @PreAuthorize

Đối với yêu cầu:

> "Chỉ người tạo ra một tác vụ mới được phép xóa tác vụ đó"

nên ưu tiên sử dụng **@PreAuthorize** thay vì **@Secured**.

### @Secured

`@Secured` là annotation dùng để kiểm tra quyền dựa trên Role hoặc Authority của người dùng.

Ví dụ:

```java
@Secured("ROLE_PO")
```

hoặc:

```java
@Secured({"ROLE_DEV", "ROLE_QA"})
```

Annotation này chỉ có thể xác định người dùng có thuộc một vai trò cụ thể hay không. Nó không thể truy cập tham số của phương thức, không thể gọi service và cũng không thể kiểm tra dữ liệu trong cơ sở dữ liệu.

Vì vậy, `@Secured` phù hợp cho các trường hợp phân quyền đơn giản dựa trên vai trò.

---

### @PreAuthorize

`@PreAuthorize` sử dụng Spring Expression Language (SpEL) nên linh hoạt hơn rất nhiều.

Ví dụ:

```java
@PreAuthorize("hasRole('PO')")
```

hoặc:

```java
@PreAuthorize("@taskService.isTaskOwner(#taskId, authentication.name)")
```

Annotation này cho phép:

- Kiểm tra Role và Authority.
- Truy cập tham số phương thức.
- Truy cập thông tin người dùng đang đăng nhập.
- Gọi các phương thức trong Service.
- Thực hiện các điều kiện phân quyền phức tạp dựa trên dữ liệu thực tế.

---

### Tại sao chọn @PreAuthorize?

Yêu cầu:

> Chỉ người tạo task hoặc Product Owner mới được phép xóa task.

Để thực hiện điều này cần:

1. Lấy `taskId` từ URL.
2. Tìm người tạo task trong cơ sở dữ liệu.
3. So sánh với username của người đang đăng nhập.
4. Cho phép Product Owner được bỏ qua điều kiện này.

Ví dụ:

```java
@PreAuthorize("hasRole('PO') or @taskService.isTaskOwner(#taskId, authentication.name)")
```

Đây là dạng phân quyền động (Dynamic Authorization), điều mà `@Secured` không hỗ trợ.

---

## Kết luận

| Tiêu chí | @Secured | @PreAuthorize |
|-----------|-----------|-----------|
| Kiểm tra Role | Có | Có |
| Kiểm tra tham số phương thức | Không | Có |
| Gọi Service | Không | Có |
| Kiểm tra dữ liệu DB | Không | Có |
| Phân quyền động | Không | Có |

Do đó, đối với hệ thống quản lý dự án có yêu cầu kiểm tra người tạo task, quyền sở hữu task và dữ liệu đầu vào của phương thức, **@PreAuthorize là lựa chọn phù hợp hơn @Secured**.