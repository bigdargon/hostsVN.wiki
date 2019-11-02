Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Quantumult X

1.

# Giới thiệu

Tải ứng dụng: https://apps.apple.com/app/quantumult/id1252015438?mt=8

![](https://is2-ssl.mzstatic.com/image/thumb/Purple113/v4/65/04/d1/6504d15f-eb22-526e-1055-352290c0feb9/pr_source.png/300x0w.jpg) ![](https://is4-ssl.mzstatic.com/image/thumb/Purple123/v4/e2/30/68/e230680f-1bff-498a-8cee-52a231c637c7/pr_source.png/300x0w.jpg)

Lưu ý:
* Đây là ứng dụng tốn phí để tải về với mức giá `109.000 VNĐ`
* Với tính năng `HTTPS` giúp việc lọc quảng cáo ở các ứng dụng tốt hơn nhưng bạn sẽ đánh đổi thời lượng pin sẽ ngắn lại (do CPU liên tục phân giải HTTPS). Nhưng nếu bạn tắt tính năng `HTTPS` sẽ không ảnh hưởng
* Sau mỗi lần khởi động, VPN tự động bật nhờ tính năng `Always On`.

## Chuẩn bị

Trước khi bắt đầu cài đặt, bạn cần phải thực hiện **Opt-out** để giới hạn quảng cáo trên thiết bị của bạn. Thực hiện theo bài viết [hướng dẫn Opt-out này.](https://github.com/bigdargon/hostsVN/wiki/Opt-out)

## Thêm cấu hình vào Quantumult X

Bước 1: Tại màn hình chính, chọn icon được đánh dấu như hình

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_QuantumultX_B01.jpg)

Bước 2: Chọn `Download`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_QuantumultX_B02.jpg)

Bước 3: Dán đường dẫn cấu hình https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN-quantumultX.conf vào ô `url`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_QuantumultX_B03.jpg)

Bước 3.1: Nhấn `Save` để lưu cấu hình (nếu là lần đầu sẽ có popup một số lưu ý, nhấn `OK` để bỏ qua)

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_QuantumultX_B03-1.jpg)

Bước 4: Nhấn vào chỗ đánh dấu như trên hình để vào cài đặt nâng cao

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_QuantumultX_B04.jpg)

Bước 5: Chọn `Based on Filter` tại mục `Running Mode`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_QuantumultX_B05.jpg)

Bước 6: Chọn `Always On` tại mục `VPN`

![](https://raw.githubusercontent.com/bigdargon/hostsVN/gh-pages/wiki/img_QuantumultX_B06.jpg)

