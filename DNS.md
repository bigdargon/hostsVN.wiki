Bài viết dưới đây giải thích DNS là gì, hoạt động của DNS ra sao và những khái niệm cơ bản khác

> Với trình độ tiếng Anh ít ỏi và kiến thức hạn hẹp nên bài viết sẽ không thể tránh khỏi nhiều thiếu sót. Nếu có vấn đề gì sai, hãy cho mình biết để chỉnh sửa. Cám ơn!

_Bài viết có tham khảo sử dụng nguồn từ các bài viết trên internet_

# DNS là gì?

DNS là viết tắt của cụm từ **Domain Name System**, mang ý nghĩa đầy đủ là **hệ thống phân giải tên miền**. DNS được phát minh vào năm 1984 cho Internet, là hệ thống cho phép thiết lập/tra cứu tương ứng giữa địa chỉ IP và tên miền. 

DNS được ví như cuốn danh bạ của Internet. Chúng ta truy cập thông tin trên Internet thông qua các tên miền, còn các trình duyệt web tương tác thông qua địa chỉ Giao thức Internet (Internet Protocol - IP). DNS dịch tên miền thành địa chỉ IP để trình duyệt có thể tải tài nguyên Internet và ngược lại.

# Các loại bản ghi DNS

- A Record: Bản ghi lưu giữ địa chỉ IPv4 của một tên miền.
- AAAA Record: Bản ghi lưu giữ địa chỉ IPv6 của một tên miền.
- CNAME Record: Chuyển tiếp một tên miền hoặc miền con (subdomain) sang tên miền khác, KHÔNG cung cấp địa chỉ IP.
- MX Record: Hướng thư đến máy chủ email.
- TXT Record: Cho phép quản trị viên lưu trữ các ghi chú văn bản trong bản ghi.
- NS Record: Lưu trữ máy chủ định danh cho mục nhập DNS. 
- SOA Record: Lưu trữ thông tin quản trị về một tên miền.
- SRV Record: Chỉ định một cổng cho các dịch vụ cụ thể.
- PTR Record: Cung cấp tên tên miền trong tra cứu ngược.
