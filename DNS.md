Bài viết dưới đây giải thích DNS là gì, hoạt động của DNS ra sao và những khái niệm cơ bản khác. _Bài viết có tham khảo, sử dụng nguồn từ các bài viết trên internet_

> Với trình độ tiếng Anh ít ỏi và kiến thức hạn hẹp nên bài viết sẽ không thể tránh khỏi nhiều thiếu sót. Nếu có vấn đề gì sai sót trong quá trình viết bài, vui lòng cho mình biết để chỉnh sửa. Cám ơn!

[# DNS là gì?](#DNS-là-gì?)

# DNS là gì?

DNS là viết tắt của cụm từ **Domain Name System**, mang ý nghĩa đầy đủ là **hệ thống phân giải tên miền**. DNS được phát minh vào năm 1984 cho Internet, là hệ thống cho phép thiết lập/tra cứu tương ứng giữa địa chỉ IP và tên miền. 

DNS được ví như cuốn danh bạ của Internet. Chúng ta truy cập thông tin trên Internet thông qua các tên miền, còn các trình duyệt web tương tác thông qua địa chỉ Giao thức Internet (Internet Protocol - IP). DNS dịch tên miền thành địa chỉ IP để trình duyệt có thể tải tài nguyên Internet và ngược lại.

![Nguồn: Cloudflare](https://www.cloudflare.com/img/learning/dns/what-is-dns/theinternet-dns.svg)

# Thuật ngữ



# Các loại bản ghi DNS

Bản ghi DNS (DNS records) là các hướng dẫn nằm trong máy chủ DNS có thẩm quyền (authoritative DNS servers) và cung cấp thông tin về tên miền bao gồm địa chỉ IP nào được liên kết với tên miền đó và cách xử lý các yêu cầu cho tên miền đó. Các bản ghi này bao gồm một loạt các tệp văn bản được viết bằng cú pháp DNS. Cú pháp DNS chỉ là một chuỗi ký tự được sử dụng làm lệnh cho máy chủ DNS phải làm gì.

- A Record: Bản ghi lưu giữ địa chỉ IPv4 của một tên miền.
- AAAA Record: Bản ghi lưu giữ địa chỉ IPv6 của một tên miền.
- CNAME Record: Chuyển tiếp một tên miền hoặc miền con (subdomain) sang tên miền khác, KHÔNG cung cấp địa chỉ IP.
- MX Record: Hướng thư đến máy chủ email.
- TXT Record: Cho phép quản trị viên lưu trữ các ghi chú văn bản trong bản ghi.
- NS Record: Lưu trữ máy chủ định danh cho mục nhập DNS. 
- SOA Record: Lưu trữ thông tin quản trị về một tên miền.
- SRV Record: Chỉ định một cổng cho các dịch vụ cụ thể.
- PTR Record: Cung cấp tên tên miền trong tra cứu ngược.

Ngoài ra, còn rất nhiều bản ghi khác ít thông dụng mà không được liệt kê ở trên. Tham khảo thêm tại [Wikipedia](https://en.wikipedia.org/wiki/List_of_DNS_record_types)

# Các loại máy chủ DNS

