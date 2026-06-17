Phần 1. Phân tích nguyên nhân

Trong cấu hình hiện tại:

http
.authorizeHttpRequests(authorize -> authorize
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
)

Spring Security sẽ kiểm tra các rule theo thứ tự từ trên xuống dưới.

Luồng xử lý
Request: /
.requestMatchers("/").permitAll()

Khớp ngay với / nên cho phép truy cập mà không cần đăng nhập.

Request: /admin/orders

Spring Security kiểm tra:

.requestMatchers("/")

Không khớp.

Tiếp tục kiểm tra:

.anyRequest().authenticated()

/admin/orders khớp với anyRequest().

Lúc này Spring chỉ kiểm tra:

Người dùng đã đăng nhập hay chưa?

Nếu đã đăng nhập thì cho phép truy cập.

Nó không kiểm tra role ADMIN vì ta chưa cấu hình:

.requestMatchers("/admin/**").hasRole("ADMIN")

Do đó:

User	Đăng nhập	Role ADMIN	Truy cập /admin/orders
user	đc	        không	    đc
admin   đc	        đc	        đc

Đây chính là lỗ hổng bảo mật của cấu hình hiện tại.