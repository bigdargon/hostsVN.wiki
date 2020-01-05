![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/logo.png)

[![created](https://img.shields.io/badge/created-02%20jul%202018-brightgreen.svg?style=flat-square)](https://bigdargon.github.io/hostsVN/) [![GitHub last commit](https://img.shields.io/github/last-commit/bigdargon/hostsVN/master.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/commits/master) [![GitHub file size in bytes](https://img.shields.io/github/size/bigdargon/hostsVN/hosts.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/raw/master/hosts) [![GitHub closed issues](https://img.shields.io/github/issues-closed-raw/bigdargon/hostsVN.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/issues?q=is%3Aissue+is%3Aclosed) [![GitHub closed pull requests](https://img.shields.io/github/issues-pr-closed-raw/bigdargon/hostsVN.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/pulls?q=is%3Apr+is%3Aclosed) [![license](https://img.shields.io/github/license/bigdargon/hostsVN.svg?style=flat-square)](https://github.com/bigdargon/hostsVN/blob/master/LICENSE)

# **[Trang chủ](https://bigdargon.github.io/hostsVN) | [Github](https://github.com/bigdargon/hostsVN) | [Báo lỗi](https://github.com/bigdargon/hostsVN/issues) | [Wiki](https://github.com/bigdargon/hostsVN/wiki) | [Tải về](https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts) | [Thảo luận](https://discord.gg/AaXNZJS)**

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