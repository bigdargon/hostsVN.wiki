![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/logo.png)

[![created](https://img.shields.io/badge/created-02%20jul%202018-brightgreen.svg?style=flat-square)](https://bigdargon.github.io/hostsVN/) [![GitHub last commit](https://img.shields.io/github/last-commit/bigdargon/hostsVN/master.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/commits/master) [![GitHub file size in bytes](https://img.shields.io/github/size/bigdargon/hostsVN/hosts.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/raw/master/hosts) [![GitHub closed issues](https://img.shields.io/github/issues-closed-raw/bigdargon/hostsVN.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/issues?q=is%3Aissue+is%3Aclosed) [![GitHub closed pull requests](https://img.shields.io/github/issues-pr-closed-raw/bigdargon/hostsVN.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/pulls?q=is%3Apr+is%3Aclosed) [![license](https://img.shields.io/github/license/bigdargon/hostsVN.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/blob/master/LICENSE)

# **[Trang chủ](https://bigdargon.github.io/hostsVN) | [Github](https://github.com/bigdargon/hostsVN) | [Báo lỗi](https://github.com/bigdargon/hostsVN/issues) | [Wiki](https://github.com/bigdargon/hostsVN/wiki) | [Tải về](https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts)**

* Github này được tạo ra với nhu cầu để giảm tải băng thông, tăng tốc khi sử dụng mạng internet nói chung và tiết kiệm dung lượng cho gói 3G/4G nói riêng.
* Một số ứng dụng lạm dụng việc chèn quảng cáo vào ứng dụng làm rối mắt người dùng hay đặt quảng cáo tại những vị trí dễ nhấn nhầm nhằm tăng lượt nhấn vào quảng cáo, làm cho người sử dụng khó chịu khi chuyển trở về ứng dụng.
* Bên cạnh đó một số mã độc chèn ẩn vào các quảng cáo làm chúng ta không phát hiện, vì vậy đây cũng là cách để bảo vệ dữ liệu, thiết bị trước mã độc tấn công.
* Ngoài ra, việc chặn theo dõi cũng chặn các nhà quảng cáo thu thập dữ liệu, theo dõi hành vi người dùng để bán thông tin dữ liệu cho bên thứ 3.

# So sánh

Bảng dưới đây so sánh một số tính năng cơ bản dùng để chặn quảng cáo, mỗi ứng dụng có ưu và khuyết điểm khác nhau. Tùy vào nhu cầu mỗi người mà chọn ứng dụng cho phù hợp. 

|   |**Surge**|**Adguard Pro**|**Quantumult X**|**Adblock**|**Shadowrocket**|
|:-|:-:|:-:|:-:|:-:|:-:|
|iOS hỗ trợ|iOS 10|iOS 10|iOS 10|iOS 10|iOS 9|
|Giá|**Miễn phí**|45.000 VND|109.000 VND|45.000 VND|69.000 VND|
|Mua trong ứng dụng|Có|**Không**|**Không**|**Không**|**Không**|
|Đặc điểm|Tool phân tích|Chặn quảng cáo|Tool phân tích|Chặn quảng cáo|Tool phân tích|
|VPN bật khi khởi động|Không|**Có**|**Có**|**Có**|**Có**|
|Tự động cập nhật|**Có**|**Có**|**Có**|Không|Không|
|Điều chỉnh cập nhật|**Có**|**Có**|**Có**|Không|**Có**|
|Tải về|[Tải về](https://itunes.apple.com/app/surge-3/id1442620678?mt=8)|[Tải về](https://itunes.apple.com/app/apple-store/id1126386264?mt=8)|[Tải về](https://itunes.apple.com/app/quantumult-x/id1443988620?mt=8)|[Tải về](https://itunes.apple.com/app/adblock/id691121579?mt=8)|[Tải về](https://itunes.apple.com/app/shadowrocket/id932747118?mt=8)|
|Hướng dẫn|[Hướng dẫn](https://github.com/bigdargon/hostsVN/wiki/Surge)|[Hướng dẫn](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro)|[Hướng dẫn](https://github.com/bigdargon/hostsVN/wiki/Quantumult-X)|[Hướng dẫn](https://github.com/bigdargon/hostsVN/wiki/Adblock)|[Hướng dẫn](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket)|

Vậy chọn ứng dụng nào phù hợp? Theo kinh nghiệm cá nhân
- Để chặn trên `Safari`, sử dụng [Adguard Free](https://github.com/bigdargon/hostsVN/wiki/Adguard).
- Để chặn `in-app`, có 3 lựa chọn:
  * **Miễn phí**, sử dụng [Surge](https://github.com/bigdargon/hostsVN/wiki/Surge) **nhưng** `VPN` không tự bật khi khởi động.
  * Tối ưu **khả năng chặn**, sử dụng [Quantumult X](https://github.com/bigdargon/hostsVN/wiki/Quantumult-X) **do** `VPN` tự bật khi khởi động, chặn được trong một số ứng dụng có giao thức `https` **nhưng** hao pin đáng kể.
  * Tối ưu **thời lượng pin**, sử dụng [Adguard Pro](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro) **do** `VPN` tự động bật, ít tốn pin **nhưng** không chặn được trong một số ứng dụng có giao thức `https`.

# Câu hỏi thường gặp

## `VPN` ứng dụng tạo ra liệu có an toàn không?

Ứng dụng tạo `local VPN` nhằm lọc các truy vấn DNS ngay trên thiết bị. Những tên miền nằm trong danh sách sẽ bị chặn lại và các truy vấn của bạn `local VPN` sẽ **không bao giờ** chuyển truy cập hay lưu trữ truy vấn trên bất kỳ máy chủ nào khác nên bạn **hoàn toàn yên tâm**.

## Tôi phải sử dụng ứng dụng nào để chặn tên miền quảng cáo?

Bạn có thể sử dụng một số ứng dụng và tham khảo hướng dẫn sử dụng dưới đây

* Surge - [Hướng dẫn cài đặt](https://github.com/bigdargon/hostsVN/wiki/Surge)
* Adguard Pro - [Hướng dẫn cài đặt](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro)
* Quantumult - [Hướng dẫn cài đặt](https://github.com/bigdargon/hostsVN/wiki/Quantumult)
* Quantumult X - [Hướng dẫn cài đặt](https://github.com/bigdargon/hostsVN/wiki/Quantumult-X)
* Adblock - [Hướng dẫn cài đặt](https://github.com/bigdargon/hostsVN/wiki/Adblock)
* Shadowrocket - [Hướng dẫn cài đặt](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket)

> Adblock và Adguard Pro là các ứng dụng chặn quảng cáo. Còn Quantumult, Quantumult X và Surge là các ứng dụng proxy.

## Trong quá trình sử dụng, danh sách chặn gây lỗi trong một số ứng dụng. Vậy tôi phải làm gì?

Bạn chỉ cần làm theo hướng dẫn báo lỗi để chụp màn hình lỗi chi tiết và gửi báo lỗi [tại đây](https://github.com/bigdargon/hostsVN/issues)

* Surge - [Hướng dẫn báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Surge#b%C3%A1o-l%E1%BB%97i)
* Adguard Pro - [Hướng dẫn báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#b%C3%A1o-l%E1%BB%97i)
* Quantumult - [Hướng dẫn báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Quantumult#b%C3%A1o-l%E1%BB%97i)
* Quantumult X - [Hướng dẫn báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Quantumult-X#b%C3%A1o-l%E1%BB%97i)
* Adblock - [Hướng dẫn báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Adblock#b%C3%A1o-l%E1%BB%97i)
* Shadowrocket - [Hướng dẫn báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#b%C3%A1o-l%E1%BB%97i)

## Tôi thấy ở một số trang sử dụng địa chỉ `127.0.0.1` để chặn quảng cáo, nhưng ở đây lại sử dụng địa chỉ `0.0.0.0` để chặn?

Sau nhiều lần thử và tham khảo từ nhiều nguồn nước ngoài, mình nhận thấy một số thiết bị sử dụng địa chỉ `127.0.0.1` làm địa chỉ cục bộ, khi sử dụng địa chỉ này để chặn sẽ tạo vòng lặp dẫn đến việc chậm trong việc truy cập. Khi sử dụng địa chỉ `0.0.0.0` các truy vấn sẽ trả về ngay lập tức mà không bị lặp, nên thời gian truy cập sẽ nhanh hơn.

## Ngoài tập tin hosts tôi đang sử dụng, tôi thấy có thư mục chứa tập tin hosts mở rộng. Vậy đó là gì?

Thư mục mở rộng mình làm thêm để chặn những tên miền mà mình đã gỡ bở và đưa vào `whitelist` do những tên miền khi chặn sẽ làm một số trang web, ứng dụng không tải được hoặc gây lỗi (chi tiết từng lỗi mình có mở từng [issues](https://github.com/bigdargon/hostsVN/blob/master/whitelist.txt) để tiện theo dõi). Vì vậy, nếu bạn không sử dụng những ứng dụng trên hay muốn chặn hoàn toàn bạn có thể sử dụng tập tin ở thư mục mở rộng đó.

## Tại sao tôi đã sử dụng chặn quảng cáo nhưng vẫn thấy một số quảng cáo ở ứng dụng Youtube, Spotify...?

Việc chặn quảng cáo chỉ áp dụng theo tên miền hoặc chặn trên giao thức `http`, các ứng dụng Youtube hay Spotify sử dụng giao thức `https`, những ứng dụng bên thứ 3 chặn quảng cáo bằng VPN không thể phân giải được tên miền đã mã hóa. **Nhưng giờ đây**, bạn đã có thể chặn được quảng cáo bên trong ứng dụng Youtube, Spotify,... bằng [Quantumult](https://github.com/bigdargon/hostsVN/wiki/Quantumult)

## Tại sao tôi vẫn nhìn thấy quảng cáo của Facebook ở các ứng dụng khác?

Như đã giải thích ở trên, Faceook sử dụng giao thức `https` mã hóa và mặt khác Facebook đặt quảng cáo, đăng nhập, phân tích... vào tên miền `graph.facebook.com`. Nếu bạn không sử dụng các ứng dụng của Facebook bạn hãy thêm tên miền `graph.facebook.com` vào danh sách chặn, lý do nếu chặn tên miền này các ứng dụng của Facebook sẽ không hoạt động.

## Các ứng dụng ở trên sử dụng cho hệ điều hành iOS, vậy tôi có thể dùng cho các hệ điều hành khác hay không?

Tất nhiên là được, bạn có thể dùng tập tin `hosts` (tải về [tại đây](https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts)) để dùng cho các các hệ điều khác như Windows, Mac OS X, iOS (đã jailbreak), Android (đã root), Linux. Nếu bạn sử dụng hệ điều hành Android (chưa root) không cho phép truy cập hệ thống thì bạn có thể tham khảo 1 số ứng dụng lọc DNS như [Blokada](https://blokada.org/#download), [DNS66](https://f-droid.org/packages/org.jak_linux.dns66/), [Virtual Hosts](https://play.google.com/store/apps/details?id=com.github.xfalcon.vhosts), [Adhell](https://github.com/bigdargon/hostsVN/wiki/Android#adhell)...

Bạn có thể xem thêm bài viết cho hệ điều hành Android [tại đây](https://github.com/bigdargon/hostsVN/wiki/Android).

## Tập tin `hosts` là gì?

Trong các hệ điều hành Windows, Linux, Mac, File Hosts được lưu trữ thông tin IP của các máy chủ và tên miền tại máy tính mỗi người. Hiểu đơn giản là bạn có thể điều hướng tên miền sang 1 IP nào khác hoặc chặn truy cập. Mặc định nội dung trong file hosts chỉ là những gợi ý, chú thích. Bạn có thể thêm mới không giới hạn Ip, tên miền phục vụ cho mục đích của mình.

Ví dụ:

```
#[google]
0.0.0.0 doubleclick.net
0.0.0.0 g.doubleclick.net
0.0.0.0 stats.g.doubleclick.net
0.0.0.0 googleads.g.doubleclick.net
# etc...
```

## Vị trí tập tin `hosts` nằm ở đâu?

Mac OS X, iOS, Android, Linux: `/etc/hosts`

Windows: `%SystemRoot%\system32\drivers\etc\hosts`