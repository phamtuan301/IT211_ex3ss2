HTTP Status Codes giúp client hiểu chính xác kết quả xử lý của request.

Chúng đóng vai trò như:

giao tiếp trạng thái giữa server và client
chuẩn hóa xử lý lỗi
giúp frontend/mobile dễ viết logic
tăng độ tin cậy của API

Trả về null gây vấn đề vì:
Nếu API sai thiết kế, client sẽ không biết lỗi gì đã xảy ra


Content Negotiation cho phép client chọn định dạng dữ liệu muốn nhận.
