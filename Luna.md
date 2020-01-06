Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Luna của Emban Networks

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Luna#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Luna#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Kích hoạt VPN](https://github.com/bigdargon/hostsVN/wiki/Luna#k%C3%ADch-ho%E1%BA%A1t-vpn)
4. [Cài đặt chứng chỉ](https://github.com/bigdargon/hostsVN/wiki/Luna#c%C3%A0i-%C4%91%E1%BA%B7t-ch%E1%BB%A9ng-ch%E1%BB%89)

# Giới thiệu

Tải ứng dụng: https://apps.apple.com/app/emban-turbo/id1282110673

![](https://is2-ssl.mzstatic.com/image/thumb/Purple123/v4/37/21/62/3721629c-21d8-dba5-7c10-a51a7edcac89/pr_source.png/230x0w.png) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple113/v4/0c/41/b9/0c41b9d6-9806-a479-ea15-1b375edb93c8/pr_source.png/230x0w.png)

Lưu ý:
* Đây là ứng dụng miễn phí tải về, có mua trong ứng dụng nếu muốn thêm tính năng mở rộng.
* Sau khi cài đặt chứng chỉ, ứng dụng sẽ lọc được giao thức `https`.
* Khi tin cậy chứng chỉ, đồng nghĩa với việc máy chủ sẽ **NHÌN THẤY** toàn bộ dữ liệu và **LƯU TRỮ** nó trên máy chủ của họ. **Hãy cân nhắc thật kỹ trước khi sử dụng!**
* VPN sẽ tự động bật sau mỗi lần khởi động lại thiết bị, bạn không cần phải vào ứng dụng bật thủ công trở lại.
* Đọc kỹ thêm về tuyên bố quyền riêng tư của dịch vụ http://emban-networks.com/privacy

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Kích hoạt VPN

Lần đầu bật ứng dụng, màn hình thông báo về quyền riêng tư khi sử dụng. Nhấn `Get Started` để bắt đầu.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B00.png)

Bước 1: Nhấn vào nút đánh dấu như trên hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B01.jpg)

Bước 2: Chọn `Allow` (`Cho phép`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B02.jpg)

Tiến hành làm theo hướng dẫn của iOS để cài đặt VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B02-1.png)

Bước 3: Ứng dụng báo `You are connected!` là đã bật VPN thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B03.png)

## Cài đặt chứng chỉ

Bước 4: Truy cập địa chỉ https://nomobileads.com/extension hoặc http://emban-networks.com/extension đánh dấu vào mục trên hình

> Khi đánh dấu vào ô là bạn đã chấp nhận vào các điều khoản **CHO PHÉP** ứng dụng **THU THẬP** dữ liệu nặc đanh (là những dữ liệu sau khi đã xóa các thông tin cá nhân của máy bạn) và **LƯU TRỮ** các dữ liệu nặc danh này trên máy chủ của họ. **Hãy cân nhắc thật kỹ trước khi sử dụng!**

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B04.jpg)

Bước 5: Chọn `Blocking Certificate` để tải chứng chỉ về máy

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B05.jpg)

Bước 6: Nhấn `Allow` (`Cho phép`) để bắt đầu cài đặt chứng chỉ

* Lưu ý: Kể từ iOS 12.2, bạn phải vào `Setting` của iOS mới tiếp tục cài đặt chứng chỉ do iOS không tự động chuyển qua như iOS trước

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B06.jpg)

Nhấn `Install` (`Cài đặt`) và làm theo hướng dẫn của iOS

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B06-1.jpg)

Bước 7: Tiến hành tin cậy chứng chỉ để sử dụng tính năng `HTTPS`. Vào `Setting > General > About > Certificate Trust Settings` (`Cài đặt > Cài đặt chung > Thông tin > Certificate Trust Settings`)

> Khi tin cậy chứng chỉ, đồng nghĩa với việc máy chủ sẽ **NHÌN THẤY** toàn bộ dữ liệu và **LƯU TRỮ** nó trên máy chủ của họ. **Hãy cân nhắc thật kỹ trước khi sử dụng!**

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B07.jpg)

Bước 8: Trở về Safari, nếu hiển thị `The certificate is installed correctly` là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/luna/img_Luna_B08.jpg)

_**Lưu ý**_, ứng dụng không tích hợp sẵn bộ lọc để chặn quảng cáo trên Safari. Do đó hãy thực hiện theo bài viết [hướng dẫn này](https://github.com/bigdargon/hostsVN/wiki/Adguard) để lướt web không bị làm phiền bởi quảng cáo.