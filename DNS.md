Bài viết dưới đây giải thích DNS là gì, hoạt động của DNS ra sao và những khái niệm cơ bản khác. Bài viết có tham khảo, sử dụng nguồn từ các bài viết trên internet.

> Với trình độ tiếng Anh ít ỏi và kiến thức hạn hẹp nên bài viết sẽ không thể tránh khỏi nhiều thiếu sót. Nếu có vấn đề gì sai sót trong quá trình viết bài, vui lòng cho mình biết để chỉnh sửa. Cám ơn!

# DNS là gì?

DNS là viết tắt của cụm từ **Domain Name System**, mang ý nghĩa đầy đủ là **hệ thống phân giải tên miền**. DNS được phát minh vào năm 1984 cho Internet, là hệ thống cho phép thiết lập/tra cứu tương ứng giữa địa chỉ IP và tên miền. 

DNS được ví như cuốn danh bạ của Internet. Chúng ta truy cập thông tin trên Internet thông qua các tên miền, còn các trình duyệt web tương tác thông qua địa chỉ Giao thức Internet (Internet Protocol - IP). DNS dịch tên miền thành địa chỉ IP để trình duyệt có thể tải tài nguyên Internet và ngược lại.

![Nguồn: Cloudflare](https://www.cloudflare.com/img/learning/dns/what-is-dns/theinternet-dns.svg)

# Các loại bản ghi DNS

Bản ghi DNS (DNS records) là các hướng dẫn nằm trong máy chủ DNS có thẩm quyền (Authoritative DNS servers) và cung cấp thông tin về tên miền bao gồm địa chỉ IP nào được liên kết với tên miền đó và cách xử lý các yêu cầu cho tên miền đó. Các bản ghi này bao gồm một loạt các tệp văn bản được viết bằng cú pháp DNS. Cú pháp DNS chỉ là một chuỗi ký tự được sử dụng làm lệnh cho máy chủ DNS phải làm gì.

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

# Các bước trong tra cứu DNS

> Bạn cần biết một số thuật ngữ về các loại máy chủ DNS. Xem tại [DNS Server Types](DNS-Server-Types)

Thông thường, quá trình tra cứu DNS cơ bản và đầy đủ được thực hiện qua 8 bước dưới đây:

1. Người dùng nhập tên miền `example.com` vào trình duyệt web, truy vấn sẽ truyền vào Internet và được nhận bởi trình phân giải đệ quy DNS
2. Trình phân giải sẽ truy vấn một máy chủ định danh gốc DNS `(.)`
3. Máy chủ gốc sẽ phản hồi trình phân giải bằng địa chỉ của máy chủ DNS của tên miền cấp cao nhất (TLD) (chẳng hạn như .com hoặc .net), nơi lưu trữ thông tin cho các miền của nó. Khi tìm kiếm `example.com`, yêu cầu được hướng tới tên miền cấp cao nhất (TLD) chứa `.com`
4. Trình phân giải thực hiện một yêu cầu tới máy chủ TLD chứa `.com`
5. Máy chủ TLD sẽ phản hồi bằng địa chỉ IP của máy chủ định danh của tên miền `example.com`, nơi chỉ lưu trữ thông tin tổ chức quản lý
6. Cuối cùng, trình phân giải đệ quy gửi một truy vấn đến máy chủ định danh của tên miền `example.com`
7. Địa chỉ IP cho tên miền `example.com` sau đó được trả về trình phân giải từ máy chủ định danh
8. Sau đó, trình phân giải DNS phản hồi trình duyệt web bằng địa chỉ IP của tên miền được yêu cầu ban đầu

Sau khi 8 bước tra cứu DNS đã trả lại địa chỉ IP cho example.com, trình duyệt có thể thực hiện yêu cầu cho trang web:

9. Trình duyệt thực hiện một yêu cầu HTTP đến địa chỉ IP
10. Máy chủ tại IP đó trả về trang web sẽ được hiển thị trong trình duyệt

* Nếu trình duyệt web tiếp tục truy vấn tên miền `www.example.com` do quản lý của máy chủ định danh `example.com` quản lý thì quá trình bắt đầu ở `bước 6`.
* Nhưng nếu trình duyệt web truy vấn tên miền `github.com` không được mảy chủ định danh `example.com` quản lý thì quá trình bắt đầu ở `bước 4`.
* Và nếu trình duyệt web truy vấn tền miền `example.net` thì quá trình này bắt đầu ở `bước 2`.

![Nguồn: Cloudflare](https://www.cloudflare.com/img/learning/dns/what-is-dns/dns-lookup-diagram.png)

