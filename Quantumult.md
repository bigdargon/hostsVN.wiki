Bài viết dưới đây hướng dẫn cách chặn quảng cáo trong ứng dụng trên hệ điều hành iOS bằng Quantumult

# Giới thiệu

Tải ứng dụng: https://itunes.apple.com//app/quantumult/id1252015438?mt=8

![](https://is5-ssl.mzstatic.com/image/thumb/Purple125/v4/0f/dd/29/0fdd294e-6f64-3af1-de37-971bb31b7adc/mzl.wbkvyulu.png/230x0w.jpg) ![](https://is4-ssl.mzstatic.com/image/thumb/Purple125/v4/63/39/2d/63392ded-33cd-de71-3173-2df77cb9069d/pr_source.png/230x0w.png) ![](https://is5-ssl.mzstatic.com/image/thumb/Purple115/v4/64/5e/a8/645ea840-4d4d-d2ad-cf6f-93f60bedfc07/pr_source.png/230x0w.png)

Lưu ý:
* Đây là ứng dụng tốn phí để tải về với mức giá `1.009.000 VNĐ`
* Với ứng dụng Quantumult bật tính năng lọc `HTTPS` giúp việc lọc **HOÀN TOÀN** quảng cáo ở các ứng dụng Youtube, Spotify
* Sau mỗi lần khởi động, VPN sẽ không tự động bật do đó bạn phải vào ứng dụng nhấn `START` để bật trở lại. Bạn có thể thêm widget từ màn hình thông báo để bật nhanh hơn.

## Thêm cấu hình vào Quantumult

Bước 1: Mở ứng dụng, vào tab `Setting`, chọn `Download form...` tại phần `CONFIGURATION` 

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1139.md.jpg)

Bước 2: Dán đường dẫn cấu hình https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN-quantumult.conf vào popup `Download Configuration` sau đó nhấn `OK`

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1140.md.jpg)

> Ngoài ra, nếu muốn chặn sạch sẽ quảng cáo từ Facebook, bạn có thể sử dụng đường dẫn cấu hình này https://raw.githubusercontent.com/bigdargon/hostsVN/master/option/hostsVN-quantumult-fb.conf **Lưu ý: ** Sử dụng cấu hình này sẽ làm các ứng dụng liên quan đến Facebook **KHÔNG hoạt động** (như Messenger, Instagram)

Bước 3: Đợi ứng dụng tải tập tin cấu hình về

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1141.md.png)

Sau khi ứng dụng tải về nhấn `Save` để lưu lại

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1142.md.jpg)

## Bật tính năng HTTPS

Bước 4: Tại tab `Setting` chọn `HTTPS`

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1148.md.jpg)

Bước 5: Bật tại mục `HTTPS Decryption`

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1150.md.jpg)

Bước 6: Chọn `Generate Key & Root Certificate` để tạo chứng chỉ

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1151.md.jpg)

Bước 7: Nhấn `Save` để ứng dụng chuyển sang Safari

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1152.md.jpg)

Bước 8: Nhấn `Allow` (Ngôn ngữ tiếng Việt là `Cho phép`) để bắt đầu cài đặt chứng chỉ mà ứng dụng vừa tạo

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1153.md.jpg)

Bước 9: Nhấn `Install` (Ngôn ngữ tiếng Việt là `Cài đặt`) 

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1154.md.jpg)

Nhấn `Install` (Ngôn ngữ tiếng Việt là `Cài đặt`) lần thứ 2

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1155.md.jpg)

Nhấn `Install` (Ngôn ngữ tiếng Việt là `Cài đặt`) lần thứ 3

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1156.md.jpg)

Nhấn `Done` (Ngôn ngữ tiếng Việt là `Xong`) để hoàn tất

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1157.md.jpg)

## Tin cậy chứng chỉ

Bước 10: Vào `Setting > General > About > Certificate Trust Settings` (Ngôn ngữ tiếng Việt là `Cài đặt > Cài đặt chung > Thông tin > Certificate Trust Settings`)

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1158.md.jpg)

Bước 11: Bật tin cậy chứng chỉ `Quantumult Custom Root Certificate`

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1159.md.jpg)

Chọn `Continue` (Ngôn ngữ tiếng Việt là `Tiếp tục`)

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1160.md.jpg)

Xuất hiện như hình là đã thành công

![](https://uphinhnhanh.com/images/2018/12/28/IMG-1161.md.jpg)

