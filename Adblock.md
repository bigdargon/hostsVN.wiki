Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Adblock của FutureMind

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Adblock#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Thêm danh sách chặn](https://github.com/bigdargon/hostsVN/wiki/Adblock#th%C3%AAm-danh-s%C3%A1ch-ch%E1%BA%B7n)
3. [Bật VPN của Adblock](https://github.com/bigdargon/hostsVN/wiki/Adblock#b%E1%BA%ADt-vpn-c%E1%BB%A7a-adblock)
4. [Cập nhật danh sách](https://github.com/bigdargon/hostsVN/wiki/Adblock#c%E1%BA%ADp-nh%E1%BA%ADt-danh-s%C3%A1ch)
5. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Adblock#b%C3%A1o-l%E1%BB%97i)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/adblock/id691121579?mt=8

![](https://is5-ssl.mzstatic.com/image/thumb/Purple128/v4/9a/7c/9d/9a7c9dd8-266b-4528-2e45-e1625f20a9b6/pr_source.png/230x0w.png) ![](https://is4-ssl.mzstatic.com/image/thumb/Purple128/v4/8d/41/93/8d41930a-fcb8-f23f-c216-2f35312a4e4d/pr_source.png/230x0w.png) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple118/v4/30/45/92/30459270-1ce8-7a35-3b37-5310573dc9ba/pr_source.png/230x0w.png)

Lưu ý:
* Đây là ứng dụng trả phí, bạn sẽ phải tốn `45.000 VNĐ` để tải ứng dụng.
* Khi cập nhật tên miền mới, ứng dụng chỉ thêm mới chứ không xóa những tên miền bị chặn đã xóa (xóa những tên miền chặn nhầm hoặc gây lỗi ứng dụng khác).
* VPN sẽ tự động bật sau mỗi lần khởi động lại thiết bị, bạn không cần phải vào ứng dụng bật thủ công trở lại.

## Thêm danh sách chặn

Bước 1: Sau khi tải về và mở ứng dụng, chọn `Setting` để bắt đầu thêm danh sách chặn

![](https://sv1.uphinhnhanh.com/images/2018/08/25/7c3471140c12cf75e81c179832c503aa.md.jpg)

Bước 2: Tại mục `ADBLOCK DNS PROXY` chọn dòng `Manage DNS Rule`

![](https://sv1.uphinhnhanh.com/images/2018/08/25/3d98f2f265a5caca531c2c758bf0e962.md.jpg)

Bước 3: Chọn `+ Add IP address` để thêm dãy IP

![](https://sv1.uphinhnhanh.com/images/2018/08/25/ffaeca6f46ee4e56f8a1c764f43304e0.md.jpg)

Bước 4: Tại trường `IPV4 ADDRESS` nhập `0.0.0.0` và trường `IPV6 ADDRESS` nhập `::0` như hình sau đó nhấn `Done`

![](https://sv1.uphinhnhanh.com/images/2018/08/25/b519336aa5fe9f9cc79976d0e01d538e.md.jpg) 

Bước 5: Sau khi thêm IP hoàn tất, chọn `Save` và trở về màn hình `Setting`

![](https://sv1.uphinhnhanh.com/images/2018/08/25/f3be300c31a603db14e4e55963d18c3b.md.jpg)

Bước 6: Tại màn hình `Setting` chọn `Import DNS rules`

![](https://sv1.uphinhnhanh.com/images/2018/08/25/3f16796916d2ca1723e782bcc79c46bf.md.jpg)

Bước 7: Dán địa chỉ https://raw.githubusercontent.com/bigdargon/hostsVN/master/hosts vào trường `DOMAIN LIST LOCATION`, kiểm tra dòng `ASSGIN TO IP/GROUP` có đúng dãy IP mà bạn đã thêm ở `Bước 5` chưa? Nếu đã đúng chọn `Done` để ứng dụng bắt đầu thêm tên miền

![](https://sv1.uphinhnhanh.com/images/2018/08/25/3794102f3c9dd876633798158a937651.md.jpg)

Nếu lần đầu thêm danh sách chặn, ứng dụng sẽ load khá lâu để tạo DNS

![](https://sv1.uphinhnhanh.com/images/2018/08/25/5cca99cc6d53c1ea4f9f84de6916d173.md.jpg)

Bước 8: Sau khi quá trình load DNS hoàn tất, ứng dụng sẽ hiển thị số lượng tên miền có trong danh sách đã load.

![](https://sv1.uphinhnhanh.com/images/2018/08/25/e0d032397c64479e054523b1824e8b03.md.jpg)

Bước 9: Trở về màn hình chính để bắt đầu thêm VPN

## Bật VPN của Adblock

Bước 10: Từ màn hình chính ứng dụng, kéo dòng "Slide up to enable" theo hướng mũi tên

![](https://sv1.uphinhnhanh.com/images/2018/08/25/191532d6797d2e1aa78346e719151dd0.md.png)

Bước 11: Popup `SETUP` xuất hiện, chọn `Continue` để tiếp tục

![](https://sv1.uphinhnhanh.com/images/2018/08/25/3c6b31bcc3ac783641a7ca6edc216746.md.jpg)

Bước 12: Chọn `Allow` hoặc `Cho phép` ở popup hiện lên để cho phép ứng dụng thêm VPN

![](https://sv1.uphinhnhanh.com/images/2018/08/25/2189988724629fdc6cb74b4d066d6701.md.jpg)

Bước 13: Làm theo hướng dẫn của iOS để thêm cấu hình VPN

![](https://sv1.uphinhnhanh.com/images/2018/08/25/1fe52a19109612278da84ccad96f66e5.md.png)

Bước 14: Sau khi cài đặt VPN hoàn tất, iOS tự động chuyển về ứng dụng Adblock, nếu bạn thấy dấu tick màu xanh và có dòng chữ `Adblock is enabled` như hình là đã thành công

![](https://sv1.uphinhnhanh.com/images/2018/08/25/9b10c6c9772f5ef5279541f167741477.md.png)

## Cập nhật danh sách

> Ứng dụng Adblock không có tính năng cập nhật tên miền định kỳ, việc cập nhật tên miền mới bạn phải làm hoàn toàn thủ công nhưng sẽ không mất thời gian như lần đầu thêm tên miền vào ứng dụng

Thực theo các `Bước 6` và `Bước 7` để thực hiện cập nhật tên miền. Nếu tên miền trên địa chỉ đã có và trùng với tên miền đã thêm trong ứng dụng, Adblock sẽ tự động bỏ qua và hiển thị popup thông báo như hình, bạn nhấn `OK` để cho qua.

![](https://sv1.uphinhnhanh.com/images/2018/08/25/606641060cb000f73a8b6c2ceaeffafe.md.jpg)

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Bạn thực hiện vào `Setting` như `Bước 1` sau đó làm theo các bước tiếp theo

Bước 15: Tại mục `ADBLOCK DNS PROXY LOG` bật tùy chọn `Enable DNS logging`

![](https://sv1.uphinhnhanh.com/images/2018/09/02/4c48a9e29c04fee641b33707afdbac46.md.jpg)

Bật như hình là đã thành công

![](https://sv1.uphinhnhanh.com/images/2018/09/02/ffcea3c40ce9b4030bc50b28ab85f483.md.jpg)

Bước 16: Kế tiếp trở lại ứng dụng muốn báo lỗi, thực hiện thao tác và chụp ảnh màn hình lỗi để đính kèm khi báo lỗi. Sau đó trở về ứng dụng Adblock và chụp phần log có dấu như hình dưới

![](https://sv1.uphinhnhanh.com/images/2018/09/02/b835f9ef5e89230699a4d2b46e20327a.md.jpg)

Bước 17: Đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!