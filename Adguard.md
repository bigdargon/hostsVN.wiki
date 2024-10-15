Bài viết dưới đây hướng dẫn cách chặn quảng cáo trên hệ điều hành iOS bằng Adguard Free. Nếu thấy bài viết hữu ích, hãy ủng hộ dự án bằng cách [<ở đây>](https://github.com/bigdargon/hostsVN/wiki/Donate). Cám ơn!

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Adguard#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Adguard#chu%E1%BA%A9n-b%E1%BB%8B)

[Phần I: Safari](https://github.com/bigdargon/hostsVN/wiki/Adguard#ph%E1%BA%A7n-i-safari)

3. [Kích hoạt bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#k%C3%ADch-ho%E1%BA%A1t-b%E1%BB%99-l%E1%BB%8Dc)
4. [Bật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#b%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)
5. [Cập nhật bộ lọc](https://github.com/bigdargon/hostsVN/wiki/Adguard#c%E1%BA%ADp-nh%E1%BA%ADt-b%E1%BB%99-l%E1%BB%8Dc)

[Phần II: VPN](https://github.com/bigdargon/hostsVN/wiki/Adguard#ph%E1%BA%A7n-2-vpn)

6. [Chế độ mở rộng](https://github.com/bigdargon/hostsVN/wiki/Adguard#ch%E1%BA%BF-%C4%91%E1%BB%99-m%E1%BB%9F-r%E1%BB%99ng)
7. [Chế độ hoạt động](https://github.com/bigdargon/hostsVN/wiki/Adguard#ch%E1%BA%BF-%C4%91%E1%BB%99-ho%E1%BA%A1t-%C4%91%E1%BB%99ng)
   * [Chế độ Local VPN](https://github.com/bigdargon/hostsVN/wiki/Adguard#ch%E1%BA%BF-%C4%91%E1%BB%99-local-vpn)
   * [Chế độ Native](https://github.com/bigdargon/hostsVN/wiki/Adguard#ch%E1%BA%BF-%C4%91%E1%BB%99-native)
8. [Bộ lọc DNS](https://github.com/bigdargon/hostsVN/wiki/Adguard#b%E1%BB%99-l%E1%BB%8Dc-dns)
9. [Thay đổi DNS](https://github.com/bigdargon/hostsVN/wiki/Adguard#thay-%C4%91%E1%BB%95i-dns)
10. [Chế độ Tunnel](https://github.com/bigdargon/hostsVN/wiki/Adguard#ch%E1%BA%BF-%C4%91%E1%BB%99-tunnel)
11. [Nhật ký/Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Adguard#nh%E1%BA%ADt-k%C3%BDb%C3%A1o-l%E1%BB%97i)

# Giới thiệu

Tải ứng dụng https://itunes.apple.com/app/adguard-adblock-privacy/id1047223162?mt=8

![](https://is1-ssl.mzstatic.com/image/thumb/Purple123/v4/16/30/c2/1630c22d-a3dc-6635-be2c-95df6bc83c4f/pr_source.jpg/230x0w.jpg) ![](https://is1-ssl.mzstatic.com/image/thumb/Purple113/v4/52/d0/0e/52d00e60-414c-e16f-7d7c-b045af639ce3/pr_source.jpg/230x0w.jpg) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple123/v4/cc/fe/74/ccfe7497-8ab0-ccf7-4009-cb6e9129250e/pr_source.jpg/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng tải về **miễn phí**, để sử dụng thêm các tính năng `Premium` cần phải trả thêm phí thuê bao mỗi tháng/năm hoặc vĩnh viễn (giá tùy từng thời điểm).
* Nếu không có điều kiện mua `Premium` hay `Adguard Pro` vẫn sử được các tính năng chặn quảng cáo (miễn phí) trên Safari.
* Kể từ phiên bản 4.0, cả `Adguard` và `Adguard Pro` đều sử dụng chung mã nguồn chỉ khác nhau về cách tính phí. 
* `Adguard Pro` = `Adguard Premium` do vậy nếu đã mua `Adguard Pro` **không phải** tải thêm Adguard như trước đây.

# Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

# Phần I: Safari

## Kích hoạt bộ lọc

> Nếu nâng cấp từ phiên bản trước lên thì không cần phải kích hoạt lại, bước này chỉ áp dụng khi lần đầu tiên cài đặt ứng dụng!

Bước 1: Sau khi cài đặt ứng dụng hoàn tất. Vào cài đặt của iOS > chọn `Safari` > chọn tab `GENERAL` (`CÀI ĐẶT CHUNG`) > chọn `Content Blockers` (`Trình chặn nội dung`) > Bật hết bộ lọc của Adguard tại mục `ALLOW THESE CONTENT BLOCKERS` (`CHO PHÉP TRÌNH CHẶN NỘI DUNG SAU:`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B1.jpg)

Đối với iOS 15 trở về sau, Apple bổ sung thêm tiện ích mở rộng giúp chặn mạnh mẽ hơn. Thực hiện bật hết bộ lọc như `Bước 1`, sau đó chọn `Adguard` tại mục `ALLOW THESE EXTENTIONS` (`CHO PHÉP NHỮNG PHẦN MỞ RỘNG NÀY`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B1-00.jpg)

Kích hoạt cho Adguard/Adguard Pro hoạt động. Tại phần `PERMISSIONS FOR ADGUARD` (`CÁC QUYỀN CHO ADGUARD`), chọn All Websites (`Tất cả trang web`), chuyển từ `Ask` (`Hỏi`) thành `Allow` (`Cho phép`)

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B1-01.jpg)

Khi mở ứng dựng với lần đầu cài đặt, chưa nâng cấp `Premium` bạn sẽ nhận được bảng đề xuất sử dụng `Premium`. 

- Nếu không muốn sử dụng `Premium` nhấn X để bỏ qua và sang `Bước 2`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B0.jpg)

Bạn cũng có thể quay trở lại màn hình mua `Premium` bằng cách vào thẻ `Settings` > `License`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B0-1.jpg)

- Nếu sử dụng `Premium` có 3 lựa chọn: Đăng nhập tài khoản Adguard đã mua key bản quyền (Chọn số 1), Mua `Premium` bằng Apple ID và Khôi phục `Premium` nếu đã mua bằng tài khoản Apple ID trước đây (Chọn số 2). Sau đó thực hiện theo yêu cầu của ứng dụng để sử dụng `Premium`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B0-2.jpg)

- Màn hình chính ứng dụng khi chưa có `Premium`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B1-1.PNG)

- Màn hình chính ứng dụng đã có `Premium`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B1-2.PNG)

## Bật bộ lọc

Bước 2: Chọn thẻ `Protection` > `Safari protection`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B2.jpg)

Với giao diện Free (chưa nâng cấp Premium)

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B2-1.jpg)

Bước 3: Chọn `Filters` tại giao diện kế tiếp

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B3.jpg)

Bước 4: Bật hết tất cả loại bộ lọc ở bên phải, với phiên bản `Free` bạn chỉ bật được 6/8 loại bộ lọc như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B4.jpg)

Nếu đã mua `Premium` bạn sẽ bật được đầy đủ 8/8 loại bộ lọc. Trong đó, mục `Custom` bạn có thể thêm bất kỳ bộ lọc tùy chỉnh từ nguồn nào đó có sẵn trên internet.

Bước 4.1: Tiến hành tùy chỉnh từng loại bộ lọc khác nhau nhằm chặn mạnh mẽ hơn

- Mục `Ad Blocking` bật thêm bộ lọc `EasyList` giúp chặn hoàn hảo hơn nếu bộ lọc mặc định của Adguard bỏ sót

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B4-1.jpg)

- Mục `Privacy` bật thêm bộ lọc `Fanboy Anti-Facebook List` (Cắt đuôi Facebook theo dõi hành vi, thói quen, sở thích...)

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B4-2.jpg)

- Mục `Annoyances` bật thêm bộ lọc `Adblock Warning Removal List` ngăn chặn thông báo khi sử dụng chặn quảng cáo

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B4-3.jpg)

- Mục `Language-specific` bật thêm bộ lọc `ABPVN List` giúp chặn hoàn toàn các trang web từ Việt Nam

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B4-5.jpg)

## Cập nhật bộ lọc

- Nếu bạn bật tính năng `Background App Refresh` (`Làm mới trong nền`) của iOS, thì Adguard sẽ tự động cập nhật nền (cứ sau 24 giờ khi mở Adguard sẽ tự động chạy cập nhật bộ lọc).
- Nếu bị tắt `Background App Refresh` (`Làm mới trong nền`), bạn phải mở Adguard bấm nút cập nhật ở góc phải phía trên màn hình chính để buộc Adguard cập nhật bộ lọc.

> Trước khi phàn nàn Adguard không chặn trên trang web bất kỳ. Vui lòng vào `Setting` (`Cài đặt`) > Safari > chọn `Clear History and Website Data` (`Xóa Lịch sử và dữ liệu web`) > sau đó mở Adguard và bấm cập nhật. Chờ cập nhật xong và thử lại trang web đó!

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B23.jpg)

## Phần 2: VPN

Tính năng này chỉ sử dụng được khi ứng dụng đã kích hoạt `Premium`

## Chế độ mở rộng

Bước 5: Trở về thẻ `Settings` > `General`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B5.jpg)

Bước 6: Bật dòng `Advanced mode`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B6.jpg)

# Chế độ hoạt động

Kể từ iOS 14, Apple đã tích hợp DNS vào hệ thống (Native DNS), do đó Adguard đã bổ sung thêm chế độ lọc `Native`. Không còn sử dụng `Local VPN` để lọc quảng cáo, mà trực tiếp kết nối đến máy chủ DNS có lọc quảng cáo để thực hiện chặn quảng cáo. Điều này sẽ cắt bớt tiến trình VPN, không gây lãng phí tài nguyên và hiệu năng pin của thiết bị.

## Chế độ Local VPN

Bước 7: Trở về thẻ `Protection` > `DNS protection`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B7.jpg)

Bước 8: Bật tại nút được đánh dấu như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B8.jpg)

Bước 9: Ứng dụng thông báo xác nhận rằng `VPN` được ứng dụng tạo ra nằm ngay trên thiết bị và ứng dụng **KHÔNG** thu thập hay gửi bất kỳ dữ liệu nào của bạn đến máy chủ bên ngoài. Nhấn `OK` để bắt đầu

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B9.jpg)

Bước 10: Nhấn `Cho phép` (`Allow`) để cài đặt `VPN`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B10.jpg)

Thực hiện theo các bước yêu cầu của máy để cài đặt

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B10-1.PNG)

Bước 11: Bật thành công sẽ có kết quả như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B11.jpg)

## Chế độ Native

> Kết hợp với NextDNS có máy chủ ở Việt Nam và tự quản lý truy vấn DNS. Xem hướng dẫn https://github.com/bigdargon/hostsVN/wiki/NextDNS

Chọn `DNS Implementation` > chọn `Native`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B11-1.jpg)

Kết quả Adguard sẽ chuyển sang chế độ `Native` và chọn mặc định máy chủ DNS của Adguard (có lọc quảng cáo). Hoặc đổi máy chủ khác tùy chọn theo `Bước 18`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B11-2.jpg)

Tiến hành mở theo đường dẫn ứng dụng chỉ dẫn để kích hoạt chế độ native DNS của iOS

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B11-3.jpg)

## Bộ lọc DNS

Bước 12: Chọn `DNS filtering`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B12.jpg)

Bước 13: Chọn `DNS Filers`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B13.jpg)

Bước 14: Chọn `Add a filter`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B14.jpg)

Bước 15: Tại ô `Filter URL` điền địa chỉ https://raw.githubusercontent.com/bigdargon/hostsVN/master/filters/adservers-all.txt sau đó nhấn `NEXT`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B15.jpg)

Bước 16: Chờ ứng dụng load bộ lọc DNS từ địa chỉ. Nhấn `ADD` khi hoàn tất

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B16.jpg)

Bước 17: Kiểm tra ứng dụng hiển thị như hình là đã thêm bộ lọc DNS thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B17.jpg)

## Thay đổi DNS

Mặc định ứng dụng sẽ sử dụng DNS của router mà bạn sử dụng Wifi. Vì lý do nào đó, bạn chỉ muốn sử dụng máy chủ DNS bên thứ 3 mỗi khi kết nối vào bất kỳ mạng Wifi. Tính năng này là tùy chọn, **nhưng** khuyến cáo bạn nên thay đổi DNS để tránh bạn là sẽ là nạn nhân của các vụ tấn công DNS.

Bước 18: Tại giao diện `DNS protection` > chọn `DNS server`

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B18.jpg)

Bước 19: Chọn máy chủ DNS bên thứ 3 (ứng dụng đã cài sẵn) bạn muốn sử dụng. Hoặc chọn `Add a custom DNS server` để thêm máy chủ DNS khác (không có trong danh sách) mà bạn muốn.

> Mẹo: Tạo ID với [NextDNS](https://github.com/bigdargon/hostsVN/wiki/NextDNS), lấy DoH ở tab Setup. Điền `Server name` là `NextDNS`, `DNS server address` là `https://dns.nextdns.io/<ID>` > bấm `Save And Select`

> Tại sao phải sử dụng DNS mã hóa? Xem [tại đây](https://github.com/bigdargon/hostsVN/wiki/DNS-Encryption).

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B19.jpg)

## Chế độ Tunnel

Adguard cung cấp các chế độ đường hầm (Tunnel mode) khác nhau để người dùng tùy chọn theo mục đích sử dụng. Chế độ đường hầm chỉ có tác dụng khi sử dụng chế độ Local VPN.

Bước 20: Vào thẻ `Settings` > `General` > `Advanced settings` > `Low-level settings` > `Tunnel mode` > Chọn chế độ "đường hầm" mà bạn muốn

- Split-Tunnel: ở chế độ này ứng dụng sẽ sử dụng 2 "đường hầm" song song, **sử dụng** chung với các ứng dụng dạng `Personal VPN` (để đổi IP hay quốc gia). **Mặc định**, ứng dụng sẽ chọn chế độ này cho bạn.

- Full-Tunnel: ở chế độ này toàn bộ DNS chỉ đi 1 "đường hầm" duy nhất, **không sử dụng** chung với các ứng dụng dạng `Personal VPN` (để đổi IP hay quốc gia). Nếu lọc DNS ở chế độ `Split-Tunnel` **không** làm bạn hài lòng do bị chặn sót, hãy thử chế độ này để lọc nghiêm ngặt hơn.

- Full-Tunnel (without VPN icon): cũng giống như chế độ `Full-Tunnel` ở trên nhưng icon VPN trên thanh trạng thái sẽ không hiển thị. Tuy nhiên, **không khuyến cáo** sử dụng chế độ này do có lỗi trục trặc về mạng khi sử dụng.

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B20.jpg)

## Nhật ký/Báo lỗi

Bước 21: Chuyển sang thẻ như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B21.jpg)

Bước 22: Trong giao diện nhật ký, những dòng được tô màu đỏ nghĩa là bị ứng dụng chặn lại. Nhấn vào từng dòng để xem chi tiết từng truy vấn

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B22.jpg)

Với các dòng màu đỏ (bị chặn), nếu bạn muốn mở chặn thì nhấn vào dòng `ADD TO ALLOWLIST` sau đó nhấn `ADD`. Cũng tại giao diện chi tiết bạn xem được tên miền bị chặn ở bộ lọc nào (dòng `Matched filter`) và bị chặn bởi quy tắc nào (dòng `Matched rule`).

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B22-1.jpg)

Với các dòng khác (không bị chặn), nếu muốn chặn thủ công thì nhấn vào dòng `ADD TO BLOCKLIST` sau đó nhấn `ADD`.

![](https://raw.githubusercontent.com/bigdargon/hostsVN-html/master/wiki/AdguardFreeV4/img_Adguard_v4_B22-2.jpg)

Chức năng này giúp bạn theo dõi lịch sử truy vấn DNS hoặc khi bộ lọc chặn nhầm/sót tên miền bạn có thể tự kiểm tra và báo lỗi/đề xuất với `hostsVN` ở đây https://github.com/bigdargon/hostsVN/issues.