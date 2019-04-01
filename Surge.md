Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Surge

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Surge#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Surge#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Thêm cấu hình vào Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#th%C3%AAm-c%E1%BA%A5u-h%C3%ACnh-v%C3%A0o-surge)
4. [Bật VPN của Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#b%E1%BA%ADt-vpn-c%E1%BB%A7a-surge)
5. [Cập nhật cấu hình](https://github.com/bigdargon/hostsVN/wiki/Surge#c%E1%BA%ADp-nh%E1%BA%ADt-c%E1%BA%A5u-h%C3%ACnh)
6. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Surge#b%C3%A1o-l%E1%BB%97i)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/surge-3/id1442620678?mt=8

![](https://is4-ssl.mzstatic.com/image/thumb/Purple118/v4/e2/07/69/e2076996-2cd3-7aa1-3ec0-dc1100882eb2/pr_source.png/230x0w.jpg) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple128/v4/58/67/e3/5867e3d8-228e-7046-200d-28894b335686/pr_source.png/230x0w.jpg) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple128/v4/6d/b5/d0/6db5d047-1680-6422-5029-d2c3b790b93a/pr_source.png/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng được tải về miễn phí, tuy nhiên trong ứng dụng có thể nâng cấp lên phiên bản `PRO` với giá `1.099.000 VNĐ`. Thực tế ứng dụng này là tool để phân tích khi truy cập web, nhưng mình tận dụng nó để trở thành công cụ chặn quảng cáo.
* Bản `PRO` có nhiều tính năng hơn, tuy nhiên theo cá nhân mình thấy bản miễn phí đã đủ dùng không nhất thiết phải mua `PRO`
* Sau mỗi lần khởi động, VPN sẽ không tự động bật do đó bạn phải vào ứng dụng nhấn `START` để bật trở lại. Bạn có thể thêm widget từ màn hình thông báo để bật nhanh hơn.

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

Bước 6: Chọn `Allow` hoặc `Cho phép` để chuyển sang màn hình cài đặt VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B06.jpeg)

Tiến hành thực hiện theo các hướng dẫn của iOS để thêm VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B06-1.png)

Bước 7: Sau khi thêm VPN thành công, tự động chuyển về ứng dụng Surge. Nếu bạn thấy có dòng chữ `START` là đã thêm VPN thành công.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B07.jpeg)

Bước 8: Nhấn `START` để bắt đầu chặn, ứng dụng hiện `STOP` nghĩa là quá trình chặn đã thực hiện thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Surge_B08.jpeg)

_**Lưu ý**_, ứng dụng không tích hợp sẵn bộ lọc để chặn quảng cáo trên Safari. Do đó hãy thực hiện theo bài viết [hướng dẫn này](https://github.com/bigdargon/hostsVN/wiki/Adguard) để lướt web không bị làm phiền bởi quảng cáo.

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