Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành Android

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Android#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [DNS66](https://github.com/bigdargon/hostsVN/wiki/Android#dns66)
3. [Blokada](https://github.com/bigdargon/hostsVN/wiki/Android#blokada)
4. [Virtual Hosts](https://github.com/bigdargon/hostsVN/wiki/Android#virtual-hosts)

# Giới thiệu

* Các ứng dụng chặn tên miền quảng cáo trên Android là hoàn toàn `MIỄN PHÍ`
* Ứng dụng sẽ tạo `VPN` nhưng đây chỉ là local VPN nên toàn bộ truy cập sẽ `KHÔNG` gửi hay lưu trữ trên bất cứ máy chủ nào
* Tương thích hoàn toàn với cả máy đã root hoặc chưa root

_Chân thành cám ơn bạn **@duonghungmanh89** đã đóng góp ảnh chụp màn hình android để mình thực hiện viết bài wiki này!_

# DNS66

[Github](https://github.com/julian-klode/dns66) | [Tải từ F-Droid](https://f-droid.org/app/org.jak_linux.dns66) | [Phiên bản](https://github.com/julian-klode/dns66/releases) ![](https://img.shields.io/github/release/julian-klode/dns66.svg)

Tải về https://github.com/julian-klode/dns66/releases/download/v0.5.8/org.jak_linux.dns66_20.apk

## Hướng dẫn sử dụng DNS66

Bước 1: Tại màn hình chính, chọn tab `HOSTS`

![](https://uphinhnhanh.com/images/2018/11/06/a81882847f9b85dd71745d2c39c74f5b.md.jpg)

Bước 2: Chọn dấu `+` ở góc phải phía dưới

![](https://uphinhnhanh.com/images/2018/11/06/df11eee1e3d1bd084267c762c993edf1.md.jpg)

Bước 3: Tại màn hình `Edit Filter` bạn điền thông tin vào như sau:
- Mục 1 `Title` là hostsVN
- Mục 2 https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts
- Kiểm tra chính xác mục 3 `Action` là `Deny`
- Sau khi hoàn tất, chọn tick tại vị trí 4

![](https://uphinhnhanh.com/images/2018/11/06/e441568fb55462cda70caf01e78907b0.md.jpg)

Bước 4: Chuyển về tab `START` và nhấn vào mục `Start`

![](https://uphinhnhanh.com/images/2018/11/06/b93db78839e4fb61bed5af168f9bcea8.md.jpg)

Bước 5: Android sẽ bắt đầu cài đặt VPN lên thiết bị, nhấn `OK` để hoàn tất việc cài đặt VPN

![](https://uphinhnhanh.com/images/2018/11/06/3e4c19354ca88b3de3bac007341ae95a.md.jpg)

# Blokada

[Trang chủ](https://blokada.org/) | [Github](https://github.com/blokadaorg/blokada) | [Phiên bản](https://github.com/blokadaorg/blokada/releases) ![](https://img.shields.io/github/release/blokadaorg/blokada.svg)

Tải về https://github.com/blokadaorg/blokada/releases/download/3.6.101900/blokada-v3.6.apk

Tải về cho Android 4+ https://bitbucket.org/blokada/blokada/downloads/blokada-origin-v2.2.3.apk

## Hướng dẫn sử dụng Blokada

Bước 1: Tại màn hình chính ứng dụng, chọn vị trí được đánh dấu như hình

![](https://uphinhnhanh.com/images/2018/11/06/7434beb5e76b3bde4292b0d3f33fcb8f.md.jpg)

Bước 2: Chọn nút `+` phía dưới cùng

![](https://uphinhnhanh.com/images/2018/11/06/889718ef374966957447ed780adddf39.md.jpg)

Bước 3: Tại tag `ĐƯỜNG DẪN`, điền địa chỉ https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts tại mục 1. Sau đó nhấn `LƯU`

![](https://uphinhnhanh.com/images/2018/11/06/402b7f759b4fb0a1804b70a8486dd626.md.jpg)

Bước 4: Trở về màn hình chính, chọn nút `On/off` như hình để bắt đầu cài đặt VPN

![](https://uphinhnhanh.com/images/2018/11/06/03939d855a42c42426d2f507f35ef792.md.jpg)

Bước 5: Android sẽ bắt đầu cài đặt VPN lên thiết bị, nhấn `OK` để hoàn tất việc cài đặt VPN

![](https://uphinhnhanh.com/images/2018/11/06/9fd2307e67373db98466c2c10350b427.md.jpg)

# Virtual Hosts

[Tải từ Google Play](https://play.google.com/store/apps/details?id=com.github.xfalcon.vhosts) | [Github](https://github.com/x-falcon/Virtual-Hosts) | [Phiên bản](https://github.com/x-falcon/Virtual-Hosts/releases) ![](https://img.shields.io/github/release/x-falcon/Virtual-Hosts.svg)

Tải về https://github.com/x-falcon/Virtual-Hosts/releases/download/2.0.2.1/app-Github-release.apk

## Hướng dẫn sử dụng Virtual Hosts

Bước 1: Tại màn hình chính của ứng dụng, chọn nút `+` như hình

![](https://uphinhnhanh.com/images/2018/11/06/7b480f6c65f0cb838bc32b77eb43dc69.md.jpg)

Bước 2: Điền https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts vào mục số 1, sau đó nhấn nút tải về tại mục số 2. Đợi ứng dụng tải xong, bạn chọn `Từ internet` tại mục số 3 và nhấn `XÁC NHẬN` tại mục số 4.

![](https://uphinhnhanh.com/images/2018/11/06/9f2b7ed82460da2bb92beb879903badd.md.jpg)

Bước 3: Nhấn vào vị trí đã đánh dấu như hình để bắt đầu cài đặt VPN

![](https://uphinhnhanh.com/images/2018/11/06/c9d9c1dc42fb4ea50e6ac638fdfd1652.md.jpg)

Bước 4: Android sẽ bắt đầu cài đặt VPN lên thiết bị, nhấn `OK` để hoàn tất việc cài đặt VPN

![](https://uphinhnhanh.com/images/2018/11/06/b3bb250e0f7b39ef0bd3a9d8570467f7.md.jpg)