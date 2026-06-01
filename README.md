Nguyên nhân gốc rễ khiến tài khoản user (không có vai trò ADMIN) vẫn truy cập được /admin/orders nằm ở chỗ cấu hình hiện tại chỉ kiểm tra xác thực chứ không kiểm tra phân quyền theo vai trò.

Trong SecurityFilterChain:

java
.authorizeHttpRequests(authorize -> authorize
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
)
Quy tắc này nghĩa là:

Trang / được phép truy cập công khai.

Mọi request khác (bao gồm /admin/**) chỉ cần đăng nhập hợp lệ là được truy cập.

Không có dòng nào quy định rằng /admin/** phải có vai trò ADMIN. Vì vậy, bất kỳ người dùng nào sau khi đăng nhập (dù chỉ có role USER) đều vượt qua được điều kiện authenticated() và truy cập thành công.