Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong Safari trên hệ điều hành iOS bằng Adguard Free

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Adguard#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Adguard#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Bật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#b%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)
4. [Kích hoạt bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#k%C3%ADch-ho%E1%BA%A1t-b%E1%BB%99-l%E1%BB%8Dc)
5. [Cập nhật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#c%E1%BA%ADp-nh%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)
6. [Tính năng thay đổi DNS](https://github.com/bigdargon/hostsVN/wiki/Adguard#t%C3%ADnh-n%C4%83ng-thay-%C4%91%E1%BB%95i-dns)

# Giới thiệu

Tải ứng dụng https://itunes.apple.com/app/adguard-adblock-privacy/id1047223162?mt=8

![](https://is1-ssl.mzstatic.com/image/thumb/Purple123/v4/16/30/c2/1630c22d-a3dc-6635-be2c-95df6bc83c4f/pr_source.jpg/230x0w.jpg) ![](https://is1-ssl.mzstatic.com/image/thumb/Purple113/v4/52/d0/0e/52d00e60-414c-e16f-7d7c-b045af639ce3/pr_source.jpg/230x0w.jpg) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple123/v4/cc/fe/74/ccfe7497-8ab0-ccf7-4009-cb6e9129250e/pr_source.jpg/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng miễn phí, chỉ có tác dụng với ứng dụng `Safari`. 
* Sử dụng bộ lọc của ứng dụng để chặn hoàn toàn quảng cáo khi sử dụng `Safari` để lướt web, xem phim, nghe nhạc,...
* **Ngoài ra,** bạn có thể dùng chung với dụng [Surge](https://github.com/bigdargon/hostsVN/wiki/Surge). Đây là combo chặn quảng cáo trên Safari và trong ứng dụng khác hoàn toàn **miễn phí**.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Bật bộ lọc

Bước 1: Chọn cài đặt ở góc phải phía trên như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B1.md.jpg)

Bước 2: Chọn `Filters` tại giao diện kết tiếp

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B2.md.jpg)

Bước 3: Bật hết tất cả loại bộ lọc ở bên phải, với phiên bản `Free` bạn chỉ bật được 6/8 loại bộ lọc như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B3.md.jpg)

Và nếu bạn đã mua tính năng `Premium` sẽ bật được đầy đủ 8/8 loại bộ lọc, trong đó có mục `Custom` bạn có thể thêm bất kỳ bộ lọc tùy chỉnh từ nguồn nào đó có sẵn trên internet.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B4-6.md.jpg)

Bước 4: Tiến hành tùy chỉnh từng loại bộ lọc khác nhau nhằm chặn mạnh mẽ hơn

- Mục `Ad Blocking` bật thêm bộ lọc `EasyList` giúp chặn hoàn hảo hơn nếu bộ lọc mặc định của Adguard bỏ sót

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B4-1.md.jpg)

- Mục `Privacy` bật thêm bộ lọc `Fanboy Anti-Facebook List` giúp ta không bị Facebook theo dõi hành vi, thói quen (đối với những trang có chèn tiện ích từ Facebook)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B4-2.md.jpg)

- Mục `Annoyances` bật thêm bộ lọc `Adblock Warning Removal List` giúp ngăn chặn thông báo khi sử dụng chặn quảng cáo

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B4-3.md.jpg)

- Mục `Other` bật thêm bộ lọc `Adguard Safari filter` đây là bộ lọc Adguard thiết kế riêng cho trình duyệt Safari

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B4-4.md.jpg)

> Nếu bạn muốn quảng cáo hữu ích được hiển thị nhằm giúp họ có khoản doanh thu từ quảng cáo để duy trì trang web, bạn có thể bật thêm bộ lọc `Filter unblocking search ads and self-promotion`. Bạn muốn chặn hoàn toàn thì không cần bật bộ lọc này!

- Mục `Language-specific` bật thêm bộ lọc `ABPVN List` giúp chặn hoàn toàn các trang web từ Việt Nam

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B4-5.md.jpg)

Bước 5: Kiểm tra lại số bộ lọc đã được kích hoạt như hình là đã thêm bộ lọc thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B5.md.jpg)

## Kích hoạt bộ lọc

Vào phần cài đặt của iOS > chọn `Safari` > chọn tab `GENARAL` (`CÀI ĐẶT CHUNG`) > chọn `Content Blockers` (`Trình chặn nội dung`) > Bật hết bộ lọc của Adguard tại mục `ALLOW THESE CONTENT BLOCKERS` (`CHO PHÉP TRÌNH CHẶN NỘI DUNG SAU:`) như hình là đã hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B5-1.md.jpg)

## Cập nhật bộ lọc

Nếu bạn bật tính năng `Background App Refresh` của iOS thì ứng dụng sẽ tự động cập nhật nền cho bạn hoặc mở ứng dụng để cập nhật thủ công

## Tính năng thay đổi DNS

**Lưu ý:** Đây là tính năng `Premium` trả phí mới sử dụng được!

> Ở phiên bản này trở đi Adguard đã thêm tính năng thay đổi DNS, từ đó ta có thể tận dụng Adguard DNS để lọc quảng cáo

Bước 6: Mở mục cài đặt ứng dụng chọn `DNS Privacy` > chọn `Server`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B6.md.jpg)

Bước 7: Chọn `AdGuard DNS` để xem chi tiết server, sau đó chọn `SELECT` (hoặc nhấn trực tiếp nút chọn ở đầu mỗi server)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B7.md.jpg)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B7-1.md.jpg)

Bước 8: Tiến hành cài đặt `VPN` để ứng dụng hoạt động

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B8.md.jpg)

Thực hiện theo các bước iOS hướng dẫn để cài đặt

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B8-1.md.png)

Bước 9: Kiểm tra lại ở mục `DNS Privacy` của ứng dụng đã bật như hình là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B9.md.jpg)

Bước 10: Trở về màn hình cài đặt của ứng dụng chọn `Advanced Settings` > Bật `Restart when network changes` để `VPN` tự khởi động khi mạng có thay đổi

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adguard_v3_B10.md.jpg)