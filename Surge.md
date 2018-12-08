Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Surge

1. [Giới thiệu](https://github.com/bigdargon/hostsVN/wiki/Surge#gi%E1%BB%9Bi-thi%E1%BB%87u)
2. [Thêm cấu hình vào Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#th%C3%AAm-c%E1%BA%A5u-h%C3%ACnh-v%C3%A0o-surge)
3. [Bật VPN của Surge](https://github.com/bigdargon/hostsVN/wiki/Surge#b%E1%BA%ADt-vpn-c%E1%BB%A7a-surge)
4. [Cập nhật cấu hình](https://github.com/bigdargon/hostsVN/wiki/Surge#c%E1%BA%ADp-nh%E1%BA%ADt-c%E1%BA%A5u-h%C3%ACnh)
5. [Báo lỗi](https://github.com/bigdargon/hostsVN/wiki/Surge#b%C3%A1o-l%E1%BB%97i)

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com/app/surge-3/id1442620678?mt=8

![](https://is4-ssl.mzstatic.com/image/thumb/Purple118/v4/e2/07/69/e2076996-2cd3-7aa1-3ec0-dc1100882eb2/pr_source.png/230x0w.jpg) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple128/v4/58/67/e3/5867e3d8-228e-7046-200d-28894b335686/pr_source.png/230x0w.jpg) ![](https://is3-ssl.mzstatic.com/image/thumb/Purple128/v4/6d/b5/d0/6db5d047-1680-6422-5029-d2c3b790b93a/pr_source.png/230x0w.jpg)

Lưu ý:
* Đây là ứng dụng được tải về miễn phí, tuy nhiên trong ứng dụng có thể nâng cấp lên phiên bản `PRO` với giá `1.099.000 VNĐ`. Thực tế ứng dụng này là tool để phân tích khi truy cập web, nhưng mình tận dụng nó để trở thành công cụ chặn quảng cáo.
* Bản `PRO` có nhiều tính năng hơn, tuy nhiên theo cá nhân mình thấy bản miễn phí đã đủ dùng không nhất thiết phải mua `PRO`
* Sau mỗi lần khởi động, VPN sẽ không tự động bật do đó bạn phải vào ứng dụng nhấn `START` để bật trở lại. Bạn có thể thêm widget từ màn hình thông báo để bật nhanh hơn.

## Thêm cấu hình vào Surge

Bước 1: Sau khi tải và mở ứng dụng, chọn `Default` như hình

![](https://sv1.uphinhnhanh.com/images/2018/08/25/a5078c14d5c9349dfaa82b0b214a06fe.md.jpg)

Bước 2: Tại mục `IMPORT` chọn dòng `Download Profile form URL`

![](https://sv1.uphinhnhanh.com/images/2018/08/25/b6a0d382cec1e22bb05e3afe3248f807.md.jpg)

Bước 3: Xóa `http://` (hoặc bất kỳ ký tự trong popup bật lên) sau đó dán đường dẫn cấu hình https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN.conf vào popup `Download Profile` hiện lên, sau đó nhấn `OK` để ứng dụng tải tập tin cấu hình

![](https://sv1.uphinhnhanh.com/images/2018/08/25/3551aa825a52ff4eb0a70edf5d216a50.md.jpg)

Bước 4: Sau khi ứng dụng tải về và hiện như hình là đã thành công, nhấn `Done` để hoàn tất

![](https://sv1.uphinhnhanh.com/images/2018/08/25/e3253b56cd9c73cceccf31300a627efe.md.jpg)

## Bật VPN của Surge

Bước 5: Tại màn hình chính của Surge, bạn kiểm tra mục đánh dấu đã hiện đúng `hostsVN` chưa. Nếu đã đúng, nhấn `SETUP` để bắt đầu

![](https://sv1.uphinhnhanh.com/images/2018/08/25/c35cf595a7d0fbb2b04504b8e8455fd7.md.jpg)

Bước 6: Chọn `Allow` hoặc `Cho phép` để chuyển sang màn hình cài đặt VPN

![](https://sv1.uphinhnhanh.com/images/2018/08/25/b735c382cb874fa23d9fba8f1193dfc6.md.jpg)

Tiến hành thực hiện theo các hướng dẫn của iOS để thêm VPN

![](https://sv1.uphinhnhanh.com/images/2018/08/25/1a9204cdb43ad27b36396ed0170fce6d.md.png)

Bước 7: Sau khi thêm VPN thành công, tự động chuyển về ứng dụng Surge. Nếu bạn thấy có dòng chữ `START` là đã thêm VPN thành công.

![](https://sv1.uphinhnhanh.com/images/2018/08/25/b5bb5dc0d71ef4cf1e490d7bfc7e7351.md.jpg)

Bước 8: Nhấn `START` để bắt đầu chặn, ứng dụng hiện `STOP` nghĩa là quá trình chặn đã thực hiện thành công

![](https://sv1.uphinhnhanh.com/images/2018/08/25/ffd313ec02c44911dc0b50d06f188fa0.md.jpg)

## Cập nhật cấu hình

> Mặc định, cứ sau 12 tiếng Surge sẽ tự động cập nhật. Tuy nhiên, nếu muốn buộc ứng dụng Surge cập nhật bạn thực hiện như `Bước 1` để vào mục `Profile` và tiếp tục các bước dưới đây

Bước 9: Sau khi vào mục `Profile` tại dòng cấu hình `hostsVN` vuốt sang trái để hiện tùy chọn như hình, chọn `Update Now` để bắt đầu cập nhật

![](https://sv1.uphinhnhanh.com/images/2018/08/25/5faf85662e0a86b1474d1aaac1aaa9d3.md.jpg)

Bước 10: Đợi ứng dụng tải tập tin cấu hình về để cập nhật. Sau khi hoàn tất nhấn `Done` để kết thúc

![](https://sv1.uphinhnhanh.com/images/2018/08/25/206def05938ddf2dacb54d4de0bcc5d5.md.png)

## Báo lỗi

> Trong quá trình sử dụng, trong danh sách tên miền chặn có thể dẫn đến lỗi khi sử dụng một số phần mềm khác. Theo các bước sau để bật nhật ký chặn của ứng dụng để báo lỗi tại đây https://github.com/bigdargon/hostsVN/issues

Bước 11: Surge mặc luôn ghi nhận log trong quá trình truy cập nên bạn không cần phải bật. Kế tiếp trở lại ứng dụng muốn báo lỗi, thực hiện thao tác và chụp ảnh màn hình lỗi để đính kèm khi báo lỗi

Bước 12: Từ màn hình chính của ứng dụng, chọn tab `Analytis` tại mục `CURRENT SESSION` chọn dòng `Recent requests`

![](https://sv1.uphinhnhanh.com/images/2018/09/02/7ba47e540eb782f908f7e73192952aac.md.jpg)

Bước 13: Chụp ảnh màn hình log và gửi báo lỗi đến địa chỉ https://github.com/bigdargon/hostsVN/issues để tiến hành báo lỗi, bạn ghi càng chi tiết càng tốt để quá trình xử lý lỗi được nhanh hơn!

![](https://sv1.uphinhnhanh.com/images/2018/09/02/eb065b0cd39334f2a131deb069b8f23e.md.jpg)