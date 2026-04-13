## Phân tích lỗi Data Binding trong Spring Boot

Dựa vào mã nguồn của Model `RestaurantProfile` và file giao diện HTML, có hai nguyên nhân chính dẫn đến lỗi nghiêm trọng mà QA đã report:

## 1. Tại sao Tên cửa hàng luôn bị `null`?
Trong Spring MVC, cơ chế Data Binding mặc định sẽ ánh xạ (map) dữ liệu từ HTTP Request vào Java Object dựa trên sự trùng khớp giữa thuộc tính **`name`** của thẻ HTML và tên thuộc tính (property) trong class Java (thông qua các hàm Setter).

* **Trong Java Model:** Thuộc tính được khai báo là `private String name;`
* **Trong HTML Form:** Thẻ input lại được đặt là `<input type="text" name="restaurantName" />`

**=> Kết luận:** Do sự bất đồng nhất về tên (`restaurantName` khác `name`), Spring Boot không tìm thấy trường tương ứng trong POJO để gán dữ liệu. Kết quả là trường `name` không được khởi tạo giá trị mới và giữ nguyên giá trị mặc định là `null`.

## 2. Tại sao Checkbox `active` (boolean) không hoạt động đúng?
Thuộc tính `active` trong class Java được khai báo với kiểu dữ liệu nguyên thủy `boolean`. Spring Boot mong đợi nhận được các giá trị có thể parse sang boolean như `"true"`, `"false"`, `"on"`, `"off"`, `"yes"`, `"no"`, hoặc `"1"`, `"0"`.

* **Trong HTML Form:** Thẻ input đang có `value="MỞ_CỬA"`.

**=> Kết luận:** Khi người dùng tích chọn checkbox và submit form, trình duyệt sẽ gửi cặp key-value `active=MỞ_CỬA` lên server. Spring Boot không thể tự động ép kiểu (type conversion) chuỗi `"MỞ_CỬA"` sang kiểu `boolean`, dẫn đến lỗi `TypeMismatchException` (thường sẽ trả về lỗi 400 Bad Request).
Ngoài ra, nếu không tích chọn, trình duyệt sẽ không gửi trường `active` lên, lúc này biến `boolean` sẽ nhận giá trị mặc định là `false`. ,m