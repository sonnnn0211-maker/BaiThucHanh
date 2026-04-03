<img width="3049" height="1645" alt="image" src="https://github.com/user-attachments/assets/04869271-a102-4727-b66d-88f720a04b29" />
<img width="3062" height="1671" alt="image" src="https://github.com/user-attachments/assets/bb6abbcf-ed74-426f-822a-74c626a3cb93" />
https://github.com/user-attachments/assets/dd209616-542c-4cc1-ae58-b040c8485788
Câu 1: So sánh sự khác biệt về lưu lượng dữ liệu (Payload) Trong bài làm của em, sự khác biệt thể hiện rất rõ rệt:

Với REST API: Khi gọi một Endpoint như /api/products/1, hệ thống sẽ trả về toàn bộ dữ liệu của sản phẩm đó (bao gồm: SKU, cân nặng, kích thước, thuế, kho hàng, mô tả chi tiết, hình ảnh...). Payload lúc này rất lớn và chứa nhiều thông tin thừa mà Frontend không dùng tới.

Với GraphQL: Em chỉ gửi yêu cầu lấy name và price. Kết quả trả về chỉ gói gọn trong đúng 2 trường này.

Kết luận: GraphQL giúp tối ưu hóa băng thông, giảm tải cho đường truyền mạng và giúp trang Frontend của em tải nhanh hơn đáng kể so với REST API.

Câu 2: Thay đổi giá sản phẩm (Query hay Mutation?) Nếu muốn thay đổi giá sản phẩm, em phải sử dụng hành động Mutation.

Giải thích:

Trong GraphQL, Query chỉ dùng cho mục đích đọc dữ liệu (tương ứng với phương thức GET trong REST), không làm thay đổi trạng thái của hệ thống.

Mutation được thiết kế riêng cho các hành động thay đổi dữ liệu trên Server (như Thêm, Sửa, Xóa - tương ứng với POST, PUT, DELETE). Việc đổi giá là một hành động cập nhật (Update) cơ sở dữ liệu, do đó bắt buộc phải dùng Mutation để đảm bảo tính toàn vẹn và đúng quy chuẩn của ngôn ngữ truy vấn này.
