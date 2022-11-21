LƯU Ý: Quantumult đã dừng hỗ trợ, vui lòng chuyển sang [Quantumult X](https://github.com/bigdargon/hostsVN/wiki/Quantumult-X)

Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Quantumult

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Quantumult#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Quantumult#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Thêm cấu hình vào Quantumult](https://github.com/bigdargon/hostsVN/wiki/Quantumult#th%C3%AAm-c%E1%BA%A5u-h%C3%ACnh-v%C3%A0o-quantumult)
4. [Bật tính năng HTTPS](https://github.com/bigdargon/hostsVN/wiki/Quantumult#b%E1%BA%ADt-t%C3%ADnh-n%C4%83ng-https)
5. [Tin cậy chứng chỉ](https://github.com/bigdargon/hostsVN/wiki/Quantumult#tin-c%E1%BA%ADy-ch%E1%BB%A9ng-ch%E1%BB%89)
6. [Bật VPN của Quantumult](https://github.com/bigdargon/hostsVN/wiki/Quantumult#b%E1%BA%ADt-vpn-c%E1%BB%A7a-quantumult)
7. [Cập nhật cấu hình](https://github.com/bigdargon/hostsVN/wiki/Quantumult#c%E1%BA%ADp-nh%E1%BA%ADt-c%E1%BA%A5u-h%C3%ACnh)
8. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Quantumult#b%C3%A1o-l%E1%BB%97i)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/quantumult/id1252015438?mt=8

![](https://is5-ssl.mzstatic.com/image/thumb/Purple125/v4/0f/dd/29/0fdd294e-6f64-3af1-de37-971bb31b7adc/mzl.wbkvyulu.png/230x0w.jpg) ![](https://is4-ssl.mzstatic.com/image/thumb/Purple125/v4/63/39/2d/63392ded-33cd-de71-3173-2df77cb9069d/pr_source.png/230x0w.png) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple115/v4/64/5e/a8/645ea840-4d4d-d2ad-cf6f-93f60bedfc07/pr_source.png/230x0w.png)

Lưu ý:
* Đây là ứng dụng tốn phí để tải về với mức giá `109.000 VNĐ`
* Với tính năng `HTTPS` giúp việc lọc quảng cáo ở các ứng dụng tốt hơn nhưng bạn sẽ đánh đổi trải nghiệm tốc độ mạng (ở một số máy yếu có thể dẫn đến hao pin nhiều hơn do chip phải xử lý phân giải HTTPS)
* Sau mỗi lần khởi động, VPN sẽ không tự động bật do đó bạn phải vào ứng dụng nhấn `START` để bật trở lại. Bạn có thể thêm widget từ màn hình thông báo để bật nhanh hơn.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Thêm cấu hình vào Quantumult

Bước 1: Mở ứng dụng, vào tab `Setting`, chọn `Download form...` tại phần `CONFIGURATION` 

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B01.jpeg)

Bước 2: Dán đường dẫn cấu hình https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN-quantumult.conf vào popup `Download Configuration` sau đó nhấn `OK`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B02.jpeg)

Bước 3: Đợi ứng dụng tải tập tin cấu hình về

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B03.png)

Sau khi ứng dụng tải về nhấn `Save` để lưu lại

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B03-1.jpeg)

## Bật tính năng HTTPS

Bước 4: Tại tab `Setting` chọn `HTTPS`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B04.jpeg)

Bước 5: Bật tại mục `HTTPS Decryption`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B05.jpeg)

Bước 5.1: Nếu bạn muốn chặn hoàn toàn quảng cáo của Facebook, bạn thêm tên miền `graph.facebook.com` vào mục `DOMAIN`. **Lưu ý** nếu bạn thêm tên miền này, sẽ làm ứng dụng Facebook sẽ không hoạt động!

Bước 6: Chọn `Generate Key & Root Certificate` để tạo chứng chỉ

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B06.jpeg)

Bước 7: Nhấn `Save` để ứng dụng chuyển sang Safari

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B07.jpeg)

Bước 8: Nhấn `Allow` (`Cho phép`) để bắt đầu cài đặt chứng chỉ mà ứng dụng vừa tạo

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B08.jpeg)

* Lưu ý: Kể từ iOS 12.2, bạn phải vào `Setting` của iOS mới tiếp tục cài đặt chứng chỉ do iOS không tự động chuyển qua như iOS trước

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B08-1.jpg)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B08-2.jpg)

Bước 9: Nhấn `Install` (`Cài đặt`) 

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B09.jpeg)

Nhấn `Install` (`Cài đặt`) lần thứ 2, nhập passcode khi iOS yêu cầu

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B09-1.jpeg)

Nhấn `Install` (`Cài đặt`) lần thứ 3

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B09-2.jpeg)

Nhấn `Done` (`Xong`) để hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B09-3.jpeg)

## Tin cậy chứng chỉ

Bước 10: Vào `Setting > General > About > Certificate Trust Settings` (`Cài đặt > Cài đặt chung > Thông tin > Certificate Trust Settings`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B10.jpeg)

Bước 11: Bật tin cậy chứng chỉ `Quantumult Custom Root Certificate`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B11.jpeg)

Chọn `Continue` (`Tiếp tục`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B11-1.jpeg)

Xuất hiện như hình là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B11-2.jpeg)

## Bật VPN của Quantumult

Bước 12: Bật VPN tại màn hình chính của ứng dụng

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B12.jpeg)

Bước 13: Chọn `Allow` (`Cho phép`) 

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B13.jpeg)

Bước 14: Tiến hành làm theo hướng dẫn của iOS để cài đặt VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Quantumult_B14.png)

_**Lưu ý**_, ứng dụng không tích hợp sẵn bộ lọc để chặn quảng cáo trên Safari. Do đó hãy thực hiện theo bài viết [hướng dẫn này](https://github.com/bigdargon/hostsVN/wiki/Adguard) để lướt web không bị làm phiền bởi quảng cáo.

## Cập nhật cấu hình

Thực hiện như `Bước 2` để cập nhật lại cấu hình, Quantumult hiện tại chưa hỗ trợ tự động cập nhật

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Bước 15: Chuyển sang tab `Statistics` > `Request History`. Chụp ảnh màn hình log và gửi báo lỗi đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!