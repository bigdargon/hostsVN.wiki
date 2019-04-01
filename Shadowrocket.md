Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Shadowrocket

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Thêm cấu hình vào Shadowrocket](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#th%C3%AAm-c%E1%BA%A5u-h%C3%ACnh-v%C3%A0o-shadowrocket)
4. [Bật VPN của Shadowrocket](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#b%E1%BA%ADt-vpn-c%E1%BB%A7a-shadowrocket)
5. [Cập nhật cấu hình](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#c%E1%BA%ADp-nh%E1%BA%ADt-c%E1%BA%A5u-h%C3%ACnh)
6. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#b%C3%A1o-l%E1%BB%97i)
7. [Tính năng On Demand](https://github.com/bigdargon/hostsVN/wiki/Shadowrocket#t%C3%ADnh-n%C4%83ng-on-demand)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/shadowrocket/id932747118?mt=8

![](https://is3-ssl.mzstatic.com/image/thumb/Purple128/v4/68/e6/32/68e632e0-6e3f-9299-9c38-6cbe9834fe83/pr_source.png/230x0w.jpg) ![](https://is1-ssl.mzstatic.com/image/thumb/Purple118/v4/e5/0b/2f/e50b2f00-78d9-8794-9617-51f4fea42971/pr_source.png/230x0w.jpg) ![](https://is1-ssl.mzstatic.com/image/thumb/Purple128/v4/ca/68/6e/ca686ea7-5327-6e3c-93ea-88844b3a3ace/pr_source.png/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng trả phí, bạn sẽ phải tốn `69.000 VND` để tải ứng dụng. Thực tế ứng dụng này là tool để phân tích khi truy cập web, nhưng mình tận dụng nó để trở thành công cụ chặn quảng cáo.
* Shadowrocket có tính năng tương tự như Surge Pro như kết nối thông qua `Proxy` hay lọc từ khóa tên miền, nhưng giá rẻ hơn rất nhiều.
* Tính năng lọc `HTTPS` phân giải tên miền sử dụng giao thức https tuy nhiên một số tên miền sẽ gây lỗi trong ứng dụng (vd như ứng dụng `Facebook`) do chứng chỉ không được xác thực. Mặc dù vậy bạn thích vọc phá có thể thử!
* VPN sẽ tự động bật sau mỗi lần khởi động lại thiết bị, bạn không cần phải vào ứng dụng bật thủ công trở lại.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Thêm cấu hình vào Shadowrocket

Bước 1: Sau khi tải Shadowrocket, tại màn hình chính chọn tab `Config` sau đó chọn `Add Configuration`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B01.jpeg)

Bước 2: Dán đường dẫn cấu hình https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN.conf vào popup `Download config form given url...` hiện lên, sau đó nhấn `Download` để ứng dụng thêm tập tin cấu hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B02.jpeg)

Bước 3: Sau khi đã thêm thành công, chọn dòng cấu hình đã thêm

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B03.jpeg)

Bước 4: Chọn `Use config`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B04.jpeg)

Và đợi ứng dụng tải tập tin cấu hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B04-1.jpeg)

Bước 5: Sau khi tải tập tin cấu hình hoàn tất, popup `Save Proxy Servers` xuất hiện, bạn phải chọn `Save` để lưu lại. Nếu `Cancel` ở bước này khi bật cấu hình sẽ dẫn đến mất kết nối mạng.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B05.jpeg)

Bước 6: Sau khi hoàn tất, tại dòng `hostsVN` có hiện nút màu cam phía trước và dấu tick xanh phía sau là đã thực hiện thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B06.jpeg)

## Bật VPN của Shadowrocket

Bước 7: Trở về tab `Home` tại dòng `Not Connected`, bật lên để tiến hành thêm VPN. Lưu ý, nếu ở `Bước 5` bạn đã chọn lưu proxy thì tại mục `SERVER` sẽ có dòng `hostsVN` như hình, nếu không có bạn thực hiện lại từ `Bước 4` vì nếu không có bật VPN sẽ bị mất kết nối mạng.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B07.jpeg)

Bước 8: Chọn `Allow` hoặc `Cho phép` để chuyển sang màn hình cài đặt VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B08.jpeg)

Tiến hành thực hiện theo các hướng dẫn của iOS để thêm VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B08-1.png)

Bước 9: Sau khi trở về màn hình chính ứng dụng, bật công tắc tại dòng `Not Connected`. Khi `Not Connected` chuyển thành `hostsVN` là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B09.jpeg)

_**Lưu ý**_, ứng dụng không tích hợp sẵn bộ lọc để chặn quảng cáo trên Safari. Do đó hãy thực hiện theo bài viết [hướng dẫn này](https://github.com/bigdargon/hostsVN/wiki/Adguard) để lướt web không bị làm phiền bởi quảng cáo.

## Cập nhật cấu hình

> Ứng dụng Shadowrocket không tự động cập nhật tập tin cấu hình, kể cả bạn có bật tính năng chạy nền của iOS. Do đó, bắt buộc bạn phải cập nhật thủ công tập tin cấu hình.

Bạn thực hiện theo các `Bước 4` và `Bước 5` như trên để cập nhật tập tin cấu hình, sau đó trở về tab `Home` tắt và bật lại để cấu hình mới có hiệu lực.

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Bước 10: Chuyển sang tab `Data` tại mục `LOGGING` chọn `Proxy` như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B10.jpeg)

Bước 11: Bật tại tùy chọn `Enable logging`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B11.jpeg)

Như hình là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B11-1.jpeg)

Bước 12: Kế tiếp trở lại ứng dụng muốn báo lỗi, thực hiện thao tác và chụp ảnh màn hình lỗi để đính kèm khi báo lỗi. Sau đó trở về ứng dụng Shadowrocket, chọn log mà ứng dụng vừa tạo ra, chọn tab `REJECT` và chụp màn hình tại tab này để đính kèm báo lỗi

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B12.jpeg)

Bước 13: Đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!

## Tính năng On Demand

`On Demand` là tiện ích mở rộng của Apple, chức năng này sẽ tự bật `VPN` khi iOS kết nối đến tên miền nào đó. Tận dụng điều này để kích hoạt tính năng tự bật `VPN` mỗi khi khởi động.

Bước 14: Truy cập thẻ `Setings` chọn dòng `On Demand`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B14.jpeg)

Bước 15: Bật dòng `On Demand` như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B15.jpeg)

Ứng dụng thông báo `Success` là đã bật thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B15-1.png)

Bước 16: Lần lượt thêm 4 dòng sau vào ô `Add Domain` nhấn `Xong` sau khi nhập mỗi dòng để ứng dụng lưu lại
* `*.icloud.com`
* `icloud.com`
* `*.apple.com`
* `apple.com`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Shadowrocket_B16.jpeg)

Sau khi nhập và ứng dụng lưu các tên miền đã nhập là đã hoàn thành bật tính năng tự động kích hoạt `VPN` mỗi khi khởi động thiết bị.