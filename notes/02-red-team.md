# 02 · Vì sao cảnh báo đến muộn?

Trong một bài diễn tập trên hệ thống lab, nhóm Red Team tạo một sự kiện thử đã thống nhất với nhóm phòng thủ. Mục tiêu là đo thời gian từ khi sự kiện xảy ra đến khi người trực nhận được thông báo.

## Nhật ký giả lập

Các mốc dưới đây dùng cùng múi giờ và đồng hồ đã đồng bộ. Mọi bản ghi cùng mang mã `LAB-017`.

| Mốc | Thời điểm | Thời gian từ bước trước |
| --- | --- | ---: |
| Ứng dụng ghi sự kiện | 09:00:00 | — |
| Bộ thu nhận bản ghi | 09:00:02 | 2 giây |
| Hệ thống tạo cảnh báo | 09:00:05 | 3 giây |
| Kênh trực nhận thông báo | 09:01:05 | 60 giây |

Hệ thống phát hiện sự kiện sau **5 giây**. Người trực nhận thông báo sau **65 giây**. Phần lớn thời gian nằm ở khâu chuyển thông báo. Chỉ với bảng này, ta chưa thể biết do hàng đợi, lịch gửi theo lô hay một lần gửi lỗi.

## Cách kiểm tra kết luận

1. Đối chiếu mã sự kiện với thời điểm vào và ra khỏi hàng đợi.
2. Ghi lại lần gửi đầu tiên và các lần thử lại, nếu có.
3. Lặp lại bài thử trong cùng điều kiện sau khi điều chỉnh. Báo cáo riêng độ trễ phát hiện và độ trễ chuyển tin.

Nếu đồng hồ chưa đồng bộ, ghi rõ sai số trước khi so sánh. Thời điểm nhận thông báo cũng khác thời điểm người trực bắt đầu xử lý.

---

[← Về hồ sơ](https://github.com/adminvsrm) · [Thư viện mã nguồn](https://github.com/adminvsrm/dashboard)
