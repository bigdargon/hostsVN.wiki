Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Surge. Nếu thấy bài viết hữu ích, hãy ủng hộ dự án bằng cách [<ở đây>](https://github.com/bigdargon/hostsVN/wiki/Donate). Cám ơn!

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Surge#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Surge#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Thêm cấu hình vào Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#th%C3%AAm-c%E1%BA%A5u-h%C3%ACnh-v%C3%A0o-surge)
4. [Bật VPN của Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#b%E1%BA%ADt-vpn-c%E1%BB%A7a-surge)
5. [Cập nhật cấu hình](https://github.com/bigdargon/hostsVN/wiki/Surge#c%E1%BA%ADp-nh%E1%BA%ADt-c%E1%BA%A5u-h%C3%ACnh)
6. [Bật tính năng MiTM](https://github.com/bigdargon/hostsVN/wiki/Surge#b%E1%BA%ADt-t%C3%ADnh-n%C4%83ng-mitm)
7. [Tin cậy chứng chỉ](https://github.com/bigdargon/hostsVN/wiki/Surge#tin-c%E1%BA%ADy-ch%E1%BB%A9ng-ch%E1%BB%89)
8. [Always On](https://github.com/bigdargon/hostsVN/wiki/Surge#always-on)
9. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Surge#b%C3%A1o-l%E1%BB%97i)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/surge-3/id1442620678?mt=8

![](https://is4-ssl.mzstatic.com/image/thumb/Purple123/v4/bf/b5/55/bfb55521-7e89-22b1-b418-613177502e09/pr_source.png/300x0w.jpg) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple113/v4/f4/f3/b9/f4f3b930-4a14-3c4d-e8e5-c0a866cb3e80/pr_source.png/300x0w.jpg)

Lưu ý:
* Đây là ứng dụng được tải về miễn phí, tuy nhiên trong ứng dụng có thể nâng cấp lên phiên bản `PRO` với giá `1.099.000 VNĐ`. Thực tế ứng dụng này là tool để phân tích khi truy cập web, nhưng được tận dụng để trở thành công cụ chặn quảng cáo.
* Sau mỗi lần khởi động, VPN sẽ không tự động bật do đó bạn phải vào ứng dụng nhấn `START` để bật trở lại. Bạn có thể thêm widget từ màn hình thông báo để bật nhanh hơn.
* Kể từ phiên bản `4.0`, `Always On` sử dụng được khi bạn đã mua `PRO`.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Thêm cấu hình vào Surge

Lần đầu tiên bật ứng dụng, chọn `Continue` để tiếp tục

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B00.PNG)

Nếu đã mua `Pro` khôi phục tại màn hình kế tiếp, nếu không có nhấn `X` để bỏ qua

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B00-1.PNG)

Bước 1: Sau khi tải và mở ứng dụng, chọn `Default.conf` như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B01.jpg)

Bước 2: Tại mục `IMPORT` chọn dòng `Download Profile form URL`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B02.jpg)

Bước 3: Xóa `http://` (hoặc bất kỳ ký tự trong popup bật lên) sau đó dán đường dẫn cấu hình https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN-surge.conf vào popup `Download Profile` hiện lên, sau đó nhấn `OK` để ứng dụng tải tập tin cấu hình

> Cấu hình dành cho bản Pro: https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN-surge-pro.conf

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B03.jpg)

Bước 4: Chờ ứng dụng cập nhật các phần mở rộng khác. Nhấn `Done` (`Xong`) để hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B04.jpg)

Sau khi ứng dụng tải về và hiện như hình là đã thành công, nhấn `Done` để hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B04-1.jpg)

## Bật VPN của Surge

Bước 5: Tại màn hình chính của Surge, bạn kiểm tra mục đánh dấu đã hiện đúng `hostsVN` chưa. Nếu đã đúng, nhấn `SETUP` để bắt đầu

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B05.jpg)

Nếu đây là lần đầu tiên cài đặt, sẽ xuất hiện popup thông báo, bấm `OK` để tiếp tục

Bước 6: Chọn `Allow` hoặc `Cho phép` để chuyển sang màn hình cài đặt VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B06.jpg)

Tiến hành thực hiện theo các hướng dẫn của iOS để thêm VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B06-1.PNG)

Bước 7: Ứng dụng hiện `STOP` nghĩa là quá trình cài đặt đã thực hiện thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B07.jpg)

_**Lưu ý**_, ứng dụng không tích hợp sẵn bộ lọc để chặn quảng cáo trên Safari. Do đó hãy thực hiện theo bài viết [hướng dẫn này](https://github.com/bigdargon/hostsVN/wiki/Adguard) để lướt web không bị làm phiền bởi quảng cáo.

## Cập nhật cấu hình

> Mặc định, cứ sau 6 tiếng Surge sẽ tự động cập nhật. Tuy nhiên, nếu muốn buộc ứng dụng Surge cập nhật bạn thực hiện như `Bước 1` để vào mục `Profile` và tiếp tục các bước dưới đây

Bước 8: Sau khi vào mục `Profile` tại dòng cấu hình `hostsVN` vuốt sang trái để hiện tùy chọn như hình, chọn `Update Now` để bắt đầu cập nhật

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B08.jpg)

Đợi ứng dụng tải tập tin cấu hình về để cập nhật. Sau khi hoàn tất nhấn `Done` để kết thúc

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B08-1.PNG)

## Bật tính năng MiTM

_Chân thành cảm ơn **@Se7venl0v3_198** đã cho mình mượn tải khoản `Surge Pro` để thực hiện bài này!_

* **Lưu ý:** Tính năng này chỉ hoạt động khi đã mua trong ứng dụng với giá `1.099.000 VND`.

Bước 9: Chọn như `Bước 1` để vào mục cấu hình, chọn `Duplicate Selected Profile`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B09.jpg)

Bước 10: Đặt tên cấu hình theo ý thích vào popup `Duplicate Profile` hiện lên, nhấn `OK` sau khi hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B10.jpg)

Bước 11: Kiểm tra ứng dụng đã chọn đúng cấu hình vừa sao chép, nhấn `Done` (`Xong`) để kết thúc

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B11.jpg)

Bước 12: Trượt xuống thẻ `MitM`, chọn `Configure CA`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B12.jpg)

Bước 13: Chọn `Install CA Certificate to System`, ứng dụng sẽ chuyển sang `Safari` để tải chứng chỉ vào iOS

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B13.jpg)

Bước 14: Nhấn `Allow` (`Cho phép`) để bắt đầu cài đặt chứng chỉ

* Lưu ý: Kể từ iOS 12.2, bạn phải vào `Setting` của iOS mới tiếp tục cài đặt chứng chỉ do iOS không tự động chuyển qua như iOS trước

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B14.jpg)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B14-1.jpg)

## Tin cậy chứng chỉ

Bước 15: Vào `Setting > General > About > Certificate Trust Settings` (`Cài đặt > Cài đặt chung > Thông tin > Certificate Trust Settings`). Bật tin cậy chứng chỉ `Surge Generated CA ***`. Chọn `Continue` (`Tiếp tục`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B15.jpg)

Bước 16: Chuyển về ứng dụng `Surge`, kiểm tra dòng `Trusted by System` là đã thành công, nhấn `Done` để hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B16.jpg)

Bước 17: Bật tại thẻ `Rewrite` và `MitM` như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B17.jpg)

Bước 18: Trở về cấu hình, vuốt sang trái chọn `Delete` để xóa bỏ cấu hình đã tạo thêm khi nãy

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B18.jpg)

Chọn `Delete` để xác nhận xóa cấu hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B18-1.jpg)

## Always On

Bước 19: Chuyển sang tab `More` > `Always On`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B19.jpg)

Bước 20: Bật ở dòng `Turn on Surge Automatically` như hình là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B20.jpg)

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Surge mặc luôn ghi nhận log trong quá trình truy cập nên bạn không cần phải bật. Kế tiếp trở lại ứng dụng muốn báo lỗi, thực hiện thao tác và chụp ảnh màn hình lỗi để đính kèm khi báo lỗi

Bước 21: Từ màn hình chính của ứng dụng, chọn `Request list`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B21.jpg)

Chụp ảnh màn hình log và gửi báo lỗi đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/surge/img_Surge_B21-1.PNG)