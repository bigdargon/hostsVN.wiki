Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Adblock của FutureMind. Nếu thấy bài viết hữu ích, hãy ủng hộ dự án bằng cách [<ở đây>](https://github.com/bigdargon/hostsVN/wiki/Donate). Cám ơn!

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Adblock#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Chuẩn bị](https://github.com/bigdargon/hostsVN/wiki/Adblock#chu%E1%BA%A9n-b%E1%BB%8B)
3. [Thêm danh sách chặn](https://github.com/bigdargon/hostsVN/wiki/Adblock#th%C3%AAm-danh-s%C3%A1ch-ch%E1%BA%B7n)
4. [Bật VPN của Adblock](https://github.com/bigdargon/hostsVN/wiki/Adblock#b%E1%BA%ADt-vpn-c%E1%BB%A7a-adblock)
5. [Cập nhật danh sách](https://github.com/bigdargon/hostsVN/wiki/Adblock#c%E1%BA%ADp-nh%E1%BA%ADt-danh-s%C3%A1ch)
6. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Adblock#b%C3%A1o-l%E1%BB%97i)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/adblock/id691121579?mt=8

![](https://is5-ssl.mzstatic.com/image/thumb/Purple128/v4/9a/7c/9d/9a7c9dd8-266b-4528-2e45-e1625f20a9b6/pr_source.png/230x0w.png) ![](https://is4-ssl.mzstatic.com/image/thumb/Purple128/v4/8d/41/93/8d41930a-fcb8-f23f-c216-2f35312a4e4d/pr_source.png/230x0w.png) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple118/v4/30/45/92/30459270-1ce8-7a35-3b37-5310573dc9ba/pr_source.png/230x0w.png)

Lưu ý:
* Đây là ứng dụng trả phí, bạn sẽ phải tốn `45.000 VNĐ` để tải ứng dụng.
* Khi cập nhật tên miền mới, ứng dụng chỉ thêm mới chứ không xóa những tên miền bị chặn đã xóa (xóa những tên miền chặn nhầm hoặc gây lỗi ứng dụng khác).
* VPN sẽ tự động bật sau mỗi lần khởi động lại thiết bị, bạn không cần phải vào ứng dụng bật thủ công trở lại.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Thêm danh sách chặn

Bước 1: Sau khi tải về và mở ứng dụng, chọn `Setting` để bắt đầu thêm danh sách chặn

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B01.jpg)

Bước 2: Tại mục `ADBLOCK DNS PROXY` chọn dòng `Manage DNS Rule`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B02.jpg)

Bước 3: Chọn `+ Add IP address` để thêm dãy IP

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B03.jpg)

Bước 4: Tại trường `IPV4 ADDRESS` nhập `0.0.0.0` và trường `IPV6 ADDRESS` nhập `::0` như hình sau đó nhấn `Done`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B04.jpg) 

Bước 5: Sau khi thêm IP hoàn tất, chọn `Save` và trở về màn hình `Setting`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B05.jpg)

Bước 6: Tại màn hình `Setting` chọn `Import DNS rules`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B06.jpg)

Bước 7: Dán địa chỉ https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/wildcard.txt vào trường `DOMAIN LIST LOCATION`, kiểm tra dòng `ASSGIN TO IP/GROUP` có đúng dãy IP mà bạn đã thêm ở `Bước 5` chưa? Nếu đã đúng chọn `Done` để ứng dụng bắt đầu thêm tên miền

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B07.jpg)

Nếu lần đầu thêm danh sách chặn, ứng dụng sẽ load khá lâu để tạo DNS

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B07-1.jpg)

Bước 8: Sau khi quá trình load DNS hoàn tất, ứng dụng sẽ hiển thị số lượng tên miền có trong danh sách đã load.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B08.jpg)

Bước 9: Trở về màn hình chính để bắt đầu thêm VPN

## Bật VPN của Adblock

Bước 10: Từ màn hình chính ứng dụng, kéo dòng "Slide up to enable" theo hướng mũi tên

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B10.jpg)

Bước 11: Popup `SETUP` xuất hiện, chọn `Continue` để tiếp tục

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B11.jpg)

Bước 12: Chọn `Allow` hoặc `Cho phép` ở popup hiện lên để cho phép ứng dụng thêm VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B12.jpg)

Bước 13: Làm theo hướng dẫn của iOS để thêm cấu hình VPN

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B13.png)

Bước 14: Sau khi cài đặt VPN hoàn tất, iOS tự động chuyển về ứng dụng Adblock, nếu bạn thấy dấu tick màu xanh và có dòng chữ `Adblock is enabled` như hình là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B14.jpg)

## Cập nhật danh sách

> Ứng dụng Adblock không có tính năng cập nhật tên miền định kỳ, việc cập nhật tên miền mới bạn phải làm hoàn toàn thủ công nhưng sẽ không mất thời gian như lần đầu thêm tên miền vào ứng dụng

Thực theo các `Bước 6` và `Bước 7` để thực hiện cập nhật tên miền. Nếu tên miền trên địa chỉ đã có và trùng với tên miền đã thêm trong ứng dụng, Adblock sẽ tự động bỏ qua và hiển thị popup thông báo như hình, bạn nhấn `OK` để cho qua.

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B09.JPG)

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Bạn thực hiện vào `Setting` như `Bước 1` sau đó làm theo các bước tiếp theo

Bước 15: Tại mục `ADBLOCK DNS PROXY LOG` bật tùy chọn `Enable DNS logging`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B15.jpg)

Bật như hình là đã thành công

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B16.jpg)

Bước 16: Kế tiếp trở lại ứng dụng muốn báo lỗi, thực hiện thao tác và chụp ảnh màn hình lỗi để đính kèm khi báo lỗi. Sau đó trở về ứng dụng Adblock và chụp phần log có dấu như hình dưới

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_Adblock_B17.png)

Bước 17: Đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!