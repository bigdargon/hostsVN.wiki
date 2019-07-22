Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng và Safari trên hệ điều hành iOS bằng Adguard Pro

[Phần I: VPN](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#ph%E1%BA%A7n-i-vpn)
1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Thêm danh sách chặn](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#th%C3%AAm-danh-s%C3%A1ch-ch%E1%BA%B7n)
4. [Bật VPN của Adguard Pro](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#b%E1%BA%ADt-vpn-c%E1%BB%A7a-adguard-pro)
5. [Thêm danh sách Adguard đã cài sẵn](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#th%C3%AAm-danh-s%C3%A1ch-adguard-%C4%91%C3%A3-c%C3%A0i-s%E1%BA%B5n)
6. [Cập nhật danh sách](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#c%E1%BA%ADp-nh%E1%BA%ADt-danh-s%C3%A1ch)
7. [Adguard Pro v1](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#adguard-pro-v1)
8. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#b%C3%A1o-l%E1%BB%97i)

[Phần 2: Safari](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#ph%E1%BA%A7n-ii-safari)
1. [Bật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#b%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)
2. [Kích hoạt bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#k%C3%ADch-ho%E1%BA%A1t-b%E1%BB%99-l%E1%BB%8Dc)
3. [Cập nhật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard-Pro#c%E1%BA%ADp-nh%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)

# Phần I: VPN

# Giới thiệu

Tải ứng dụng https://itunes.apple.com/app/apple-store/id1126386264?mt=8

![](https://is5-ssl.mzstatic.com/image/thumb/Purple115/v4/d8/85/7d/d8857d9a-3564-d926-121d-94c552880f93/mzl.svltsiwi.png/230x0w.jpg) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple115/v4/52/94/a2/5294a266-99c7-558f-3f22-16412432c011/mzl.ydqeltcs.png/230x0w.jpg) ![](https://is1-ssl.mzstatic.com/image/thumb/Purple125/v4/d2/77/74/d277744d-1142-5d57-0b9f-35433bcc51b8/mzl.vnvhofii.png/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng trả phí, bạn sẽ phải tốn `45.000 VND` để tải ứng dụng. 
* ~Hiện tại ứng dụng đã không còn cập nhật do vi phạm quy định của Apple nhưng nhà phát triển sẽ không xóa ứng dụng khỏi AppStore. Thông tin chi tiết xem tại đây https://adguard.com/en/blog/adguard-pro-discontinued/~ Adguard Pro vừa vượt qua được bài kiểm tra của Apple và chính thức cập nhật phiên bản 2.1.2 sau 1 năm bị dừng cập nhật.
* Tuy ứng dụng đã ngừng phát triển nhưng Adguard Pro vẫn chặn quảng cáo bằng VPN khá tốt.
* VPN sẽ tự động bật sau mỗi lần khởi động lại thiết bị, bạn không cần phải vào ứng dụng bật thủ công trở lại.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Thêm danh sách chặn

Bước 1: Sau khi tải ứng dụng, chọn `Privacy Setting`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B01.jpeg)

Bước 2: Chọn `Add Subscription`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B02.jpeg)

Bước 3: Đặt tên tùy chọn vào trường `Name`, sau đó điền địa chỉ https://raw.githubusercontent.com/bigdargon/hostsVN/master/filters/adservers-all.txt vào trường `URL` và nhấn nút `Done`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B03.jpeg)

Và đợi một lát để ứng dụng tải tập tin `hosts` vào

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B03-1.jpeg)

Bước 4: Adguard hiện như hình là đã thêm thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B04.jpeg)

## Bật VPN của Adguard Pro

Bước 5: Sau đã thêm danh sách vào ứng dụng, bật công tắc tại dòng `Status` như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B05.jpg)

Bước 6: Chọn `Allow` hoặc `Cho phép` tại popup hiện lên để tiến hành cho phép ứng dụng thêm VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B06.jpg)

Bước 7: iOS chuyển sang mục VPN để tiến hành thêm VPN, sau khi hoàn tất iOS sẽ chuyển trở về Adguard Pro

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B07.png)

Bước 8: Sau khi trở về ứng dụng, bật tại mục `Status` như hình là thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B08.jpg)

Bước 8.1: Sau khi trở lại màn hình chính của ứng dụng, chọn `Advanced Settings` > bật `Restart when Network Changes` như hình để `VPN` tự khởi động mỗi khi thiết bị đổi mạng truy cập

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B08-1.jpg)

## Thêm danh sách Adguard đã cài sẵn

Ngoài ra, bạn nên thêm danh sách của Adguard để chặn tốt hơn. Thực hiện như bước 1 và 2 ở như hướng dẫn thêm danh sách chặn.

Bước 9: Chọn `Here` được đánh dấu như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B09.jpeg)

Bước 10: Chọn dòng `Adguard SDN filter`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B10.jpeg)

Ứng dụng sẽ tự động điền các mục, chọn `Done` để ứng dụng tải danh sách

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B10-1.jpeg)

Bước 11: Sau khi ứng dụng hoàn tất như hình là đã thêm thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B11.jpeg)

> Bạn có thể thêm danh sách chặn khác tùy ý nhưng thêm quá nhiều sẽ gây tràn bộ nhớ dẫn đến VPN bị lỗi liên tục. Theo kinh nghiệm sử dụng của mình thêm 2 địa chỉ như trên là chặn ổn định.

_**Lưu ý**_, ứng dụng Adguard Pro đã tích hợp sẵn bộ lọc để chặn quảng cáo trên Safari. Do đó hãy thực hiện theo bài viết [hướng dẫn này](https://github.com/bigdargon/hostsVN/wiki/Adguard) để lướt web không bị làm phiền bởi quảng cáo.

## Cập nhật danh sách

Nếu iOS của bạn có bật tính năng `Background App Refresh` ứng dụng Adguard Pro sẽ tự động cập nhật định kỳ. Nếu tính năng này tắt, thực hiện theo `Bước 1` và chọn `Check for Updates`

## Adguard Pro v1

Một số vẫn còn sử dụng phiên bản cũ v1.2.1, copy danh sách tên miền từ địa chỉ https://raw.githubusercontent.com/bigdargon/hostsVN/master/filters/adservers-all.txt rồi dán vào mục `Blacklist` là được. Nhưng khuyến cáo bạn nên sử dụng phiên bản v2 do v2 đã hỗ trợ tính năng tải **bộ lọc khác từ bên ngoài** (v1 chỉ sử dụng bộ lọc mặc định của Adguard) và hỗ trợ cập nhật từ danh sách có sẵn **không cần phải copy**.

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Bước 12: Tại màn hình chính, nhấn vào vị trí được đánh dấu trên hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B12.jpg)

Bước 13: Kế tiếp trở lại ứng dụng muốn báo lỗi, thực hiện thao tác và chụp ảnh màn hình lỗi để đính kèm khi báo lỗi. Sau đó trở về ứng dụng Adguard Pro và chụp phần log tô màu đỏ như hình

Màu `xanh` có nghĩa là tên miền được đưa vào danh sách loại từ, màu `đỏ` là đã bị chặn và màu `vàng` là ứng dụng chỉ đánh dấu Tracker (không chặn). Log chỉ có ý nghĩa theo dõi chứ không gây ảnh hưởng gì.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_Pro_B13.png)

Bước 14: Đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!

# Phần II: Safari

## Bật bộ lọc

Bước 1: Tại màn hình chính chọn `Filters`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B01.jpg)

Bước 2: Chọn `Edit` tại giao diện kết tiếp

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B02.jpg)

Bước 3: Với các bộ lọc mặc định đã được bật, chỉ cần bật thêm 3 bộ lọc `AdGuard Annoyances filter` (Chặn bớt popup thông báo không cần thiết), `Adblock Warning Removal list` (Chặn cảnh báo khi bạn dùng Adblock) và `ABPVN list` (Bộ lọc cho các trang của VN) nữa là đủ

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B03.jpg)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B03-1.jpg)

> Nếu bạn muốn quảng cáo hữu ích được hiển thị nhằm giúp họ có khoản doanh thu từ quảng cáo để duy trì trang web, bạn có thể bật thêm bộ lọc `Filter unblocking search ads and self-promotion`. Bạn muốn chặn hoàn toàn thì không cần bật bộ lọc này!

Bước 4: Đợi một lát để ứng dụng để tải về

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B04.jpg)

Ứng dụng hiển thị như hình là đã hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B04-1.jpg)

> Theo kinh nghiệm cá nhân của mình, sử dụng 8 bộ lọc này là sạch sẽ hoàn toàn quảng cáo khi dùng `Safari` để lướt web, xem phim, nghe nhạc,...

## Kích hoạt bộ lọc

Sau khi bật bộ lọc hoàn tất, bạn cần phải kích hoạt bộ lọc trên `Safari` mới có hiệu lực

Bước 5: Vào phần cài đặt của iOS, chọn `Safari`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B05.jpg)

Bước 6: Tại tab `GENARAL` (`CÀI ĐẶT CHUNG`), chọn `Content Blockers` (`Trình chặn nội dung`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B06.jpg)

Bước 7: Bật `Adguard Pro` tại tab `ALLOW THESE CONTENT BLOCKERS:` (`CHO PHÉP TRÌNH CHẶN NỘI DUNG SAU:`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B07.jpg)

## Cập nhật bộ lọc

Bước 8: Nếu bạn bật tính năng `Background App Refresh` của iOS thì ứng dụng sẽ tự động cập nhật, hoặc chọn `Check for Updates` để cập nhật thủ công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B08.jpg)