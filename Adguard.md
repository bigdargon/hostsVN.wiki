Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong Safari trên hệ điều hành iOS bằng Adguard Free

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Adguard#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Adguard#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Bật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#b%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)
4. [Kích hoạt bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#k%C3%ADch-ho%E1%BA%A1t-b%E1%BB%99-l%E1%BB%8Dc)
5. [Cập nhật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#c%E1%BA%ADp-nh%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)

# Giới thiệu

Tải ứng dụng https://itunes.apple.com/app/adguard-adblock-privacy/id1047223162?mt=8

![](https://is5-ssl.mzstatic.com/image/thumb/Purple115/v4/d8/85/7d/d8857d9a-3564-d926-121d-94c552880f93/mzl.svltsiwi.png/230x0w.jpg) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple115/v4/52/94/a2/5294a266-99c7-558f-3f22-16412432c011/mzl.ydqeltcs.png/230x0w.jpg) ![](https://is1-ssl.mzstatic.com/image/thumb/Purple125/v4/d2/77/74/d277744d-1142-5d57-0b9f-35433bcc51b8/mzl.vnvhofii.png/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng miễn phí, chỉ có tác dụng với ứng dụng `Safari`. 
* Sử dụng bộ lọc của ứng dụng để chặn hoàn toàn quảng cáo khi sử dụng `Safari` để lướt web, xem phim, nghe nhạc,...
* Nếu đã mua ứng dụng `Adguard Pro` thì chỉ cần bật thêm bộ lọc mà không cần phải tải thêm ứng dụng.
* **Ngoài ra,** bạn có thể dùng chung với dụng [Surge](https://github.com/bigdargon/hostsVN/wiki/Surge). Đây là combo chặn quảng cáo trên Safari và trong ứng dụng khác hoàn toàn **miễn phí**.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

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

Bước 6: Tại tab `GENARAL` (Ngôn ngữ Tiếng Việt sẽ là `CÀI ĐẶT CHUNG`), chọn `Content Blockers` (Ngôn ngữ Tiếng Việt sẽ là `Trình chặn nội dung`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B06.jpg)

Bước 7: Bật `Adguard` (nếu dùng bản Pro là `Adguard Pro`) tại tab `ALLOW THESE CONTENT BLOCKERS` (Ngôn ngữ Tiếng Việt sẽ là `CHO PHÉP TRÌNH CHẶN NỘI DUNG SAU:`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B07.jpg)

## Cập nhật bộ lọc

Bước 8: Nếu bạn bật tính năng `Background App Refresh` của iOS thì ứng dụng sẽ tự động cập nhật, hoặc chọn `Check for Updates` để cập nhật thủ công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_B08.jpg)