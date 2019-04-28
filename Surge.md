Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Surge

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Surge#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Surge#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Thêm cấu hình vào Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#th%C3%AAm-c%E1%BA%A5u-h%C3%ACnh-v%C3%A0o-surge)
4. [Bật VPN của Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#b%E1%BA%ADt-vpn-c%E1%BB%A7a-surge)
5. [Always On](https://github.com/bigdargon/hostsVN/wiki/Surge#always-on)
6. [Cập nhật cấu hình](https://github.com/bigdargon/hostsVN/wiki/Surge#c%E1%BA%ADp-nh%E1%BA%ADt-c%E1%BA%A5u-h%C3%ACnh)
7. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Surge#b%C3%A1o-l%E1%BB%97i)
8. [Bật tính năng HTTPS](https://github.com/bigdargon/hostsVN/wiki/Surge#b%E1%BA%ADt-t%C3%ADnh-n%C4%83ng-https)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/surge-3/id1442620678?mt=8

![](https://is4-ssl.mzstatic.com/image/thumb/Purple118/v4/e2/07/69/e2076996-2cd3-7aa1-3ec0-dc1100882eb2/pr_source.png/230x0w.jpg) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple128/v4/58/67/e3/5867e3d8-228e-7046-200d-28894b335686/pr_source.png/230x0w.jpg) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple128/v4/6d/b5/d0/6db5d047-1680-6422-5029-d2c3b790b93a/pr_source.png/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng được tải về miễn phí, tuy nhiên trong ứng dụng có thể nâng cấp lên phiên bản `PRO` với giá `1.099.000 VNĐ`. Thực tế ứng dụng này là tool để phân tích khi truy cập web, nhưng mình tận dụng nó để trở thành công cụ chặn quảng cáo.
* Bản `PRO` có nhiều tính năng hơn, tuy nhiên theo cá nhân mình thấy bản miễn phí đã đủ dùng không nhất thiết phải mua `PRO`
* ~Sau mỗi lần khởi động, VPN sẽ không tự động bật do đó bạn phải vào ứng dụng nhấn `START` để bật trở lại. Bạn có thể thêm widget từ màn hình thông báo để bật nhanh hơn.~
* Kể từ phiên bản `3.7.0`, ứng dụng đã cập nhật tính năng [Always On](https://github.com/bigdargon/hostsVN/wiki/Surge#always-on) giúp VPN tự bật mỗi khi khởi động.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Thêm cấu hình vào Surge

Bước 1: Sau khi tải và mở ứng dụng, chọn `Default` như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B01.jpeg)

Bước 2: Tại mục `IMPORT` chọn dòng `Download Profile form URL`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B02.jpeg)

Bước 3: Xóa `http://` (hoặc bất kỳ ký tự trong popup bật lên) sau đó dán đường dẫn cấu hình https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN.conf vào popup `Download Profile` hiện lên, sau đó nhấn `OK` để ứng dụng tải tập tin cấu hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B03.jpeg)

Bước 4: Sau khi ứng dụng tải về và hiện như hình là đã thành công, nhấn `Done` để hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B04.jpeg)

## Bật VPN của Surge

Bước 5: Tại màn hình chính của Surge, bạn kiểm tra mục đánh dấu đã hiện đúng `hostsVN` chưa. Nếu đã đúng, nhấn `SETUP` để bắt đầu

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B05.jpeg)

Nếu đây là lần đầu tiên cài đặt, sẽ xuất hiện popup thông báo, bấm `OK` để tiếp tục

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B05-1.jpg)

Bước 6: Chọn `Allow` hoặc `Cho phép` để chuyển sang màn hình cài đặt VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B06.jpeg)

Tiến hành thực hiện theo các hướng dẫn của iOS để thêm VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B06-1.png)

Bước 7: Sau khi thêm VPN thành công, tự động chuyển về ứng dụng Surge. Nếu bạn thấy có dòng chữ `START` là đã thêm VPN thành công.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B07.jpeg)

Bước 8: Nhấn `START` để bắt đầu chặn, ứng dụng hiện `STOP` nghĩa là quá trình chặn đã thực hiện thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B08.jpeg)

_**Lưu ý**_, ứng dụng không tích hợp sẵn bộ lọc để chặn quảng cáo trên Safari. Do đó hãy thực hiện theo bài viết [hướng dẫn này](https://github.com/bigdargon/hostsVN/wiki/Adguard) để lướt web không bị làm phiền bởi quảng cáo.

## Always On

Chuyển sang tab `More` > `Always On`, sau đó bật ở dòng `Turn on Surge Automatically` như hình là đã thành công. Kể từ giờ mỗi khi khởi động lại thiết bị, ứng dụng sẽ tự động bật `VPN` sau khi có kết nối mạng.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B11.jpg)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B11-1.jpg)

## Cập nhật cấu hình

> Mặc định, cứ sau 6 tiếng Surge sẽ tự động cập nhật. Tuy nhiên, nếu muốn buộc ứng dụng Surge cập nhật bạn thực hiện như `Bước 1` để vào mục `Profile` và tiếp tục các bước dưới đây

Bước 9: Sau khi vào mục `Profile` tại dòng cấu hình `hostsVN` vuốt sang trái để hiện tùy chọn như hình, chọn `Update Now` để bắt đầu cập nhật

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B09.jpeg)

Bước 10: Đợi ứng dụng tải tập tin cấu hình về để cập nhật. Sau khi hoàn tất nhấn `Done` để kết thúc

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B10.png)

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Bước 11: Surge mặc luôn ghi nhận log trong quá trình truy cập nên bạn không cần phải bật. Kế tiếp trở lại ứng dụng muốn báo lỗi, thực hiện thao tác và chụp ảnh màn hình lỗi để đính kèm khi báo lỗi

Bước 12: Từ màn hình chính của ứng dụng, chọn tab `Analytis` tại mục `CURRENT SESSION` chọn dòng `Recent requests`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B12.jpeg)

Bước 13: Chụp ảnh màn hình log và gửi báo lỗi đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B13.jpeg)

## Bật tính năng HTTPS

_Chân thành cảm ơn **@Se7venl0v3_198** đã cho mình mượn tải khoản `Surge Pro` để thực hiện bài này!_

* **Lưu ý:** Tính năng này chỉ hoạt động khi đã mua trong ứng dụng với giá `1.099.000 VND`. Nhược điểm của `Surge` để sử dụng được tính năng nâng cao, bạn cần phải chép cấu hình vào máy và chứng chỉ sẽ được thêm vào tập tin cấu hình. Mỗi khi có cập nhật mới bạn phải làm lại từ đầu.

Bước 14: Chọn như `Bước 1` để vào mục cấu hình, chọn `Duplicate Selected Profile`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B14.jpg)

Bước 15: Đặt tên cấu hình theo ý thích vào popup `Duplicate Profile` hiện lên, nhấn `OK` sau khi hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B15.jpg)

Bước 16: Kiểm tra ứng dụng đã chọn đúng cấu hình vừa sao chép, nhấn `Done` để kết thúc

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B16.jpg)

Bước 17: Trượt xuống thẻ `MitM`, chọn `Configure CA`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B17.jpg)

Bước 18: Chọn `Generate A New CA Certificate` để tạo chứng chỉ

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B18.jpg)

Kế tiếp chọn `Install CA Certificate to System`, ứng dụng sẽ chuyển sang `Safari` để tải chứng chỉ vào iOS

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B18-1.jpg)

Bước 19: Nhấn `Allow` (`Cho phép`) để bắt đầu cài đặt chứng chỉ mà ứng dụng vừa tạo

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B19.jpg)

* Lưu ý: Kể từ iOS 12.2, bạn phải vào `Setting` của iOS mới tiếp tục cài đặt chứng chỉ do iOS không tự động chuyển qua như iOS trước

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B19-5.jpg)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B19-6.jpg)

Nhấn `Install` (`Cài đặt`) 

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B19-1.jpg)

Nhấn `Install` (`Cài đặt`) lần thứ 2, nhập passcode khi iOS yêu cầu

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B19-2.jpg)

Nhấn `Install` (`Cài đặt`) lần thứ 3

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B19-3.jpg)

Nhấn `Done` (`Xong`) để hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B19-4.jpg)

## Tin cậy chứng chỉ

Bước 20: Vào `Setting > General > About > Certificate Trust Settings` (`Cài đặt > Cài đặt chung > Thông tin > Certificate Trust Settings`), Bật tin cậy chứng chỉ `Surge Generated CA ***`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B20.jpg)

Chọn `Continue` (`Tiếp tục`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B20-1.jpg)

Bước 21: Chuyển về ứng dụng `Surge`, kiểm tra dòng `Trusted by System` là đã thành công, nhấn `Done` để hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B21.jpg)

Bước 22: Bật tại thẻ `MitM` như hình là bạn đã bật tính năng phân giải HTTPS của `Surge` hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B22.jpg)