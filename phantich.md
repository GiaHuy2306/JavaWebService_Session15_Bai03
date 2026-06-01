## Phân tích

Lí do truy cập /products mà ko cần đăng nhập là do project chưa tích hợp Spring Security

@Getmapping("/products")

Khi client gửi request GET http://localhost:8080/products

Không có bảo mật nào nên sẽ truy cập thẳng vào /products luôn

Nguyên nhân gốc rễ là chưa add dependency spring security
* Không có cơ chế xác thực (Authentication)
* Không có cơ chế phân quyền (Authorization)
* Không có trang đăng nhập mặc định
* Mọi endpoint đều được truy cập công khai