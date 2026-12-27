# Bài tập 2 – Tối ưu Timeout cho Proxy

[app.conf](app.conf) đặt `proxy_read_timeout 120s` riêng cho tuyến `/api/export/`. Spring Boot có thể mất khoảng 90 giây để gửi dữ liệu đầu tiên, nên ngưỡng mặc định 60 giây có thể khiến Nginx trả về **504 Gateway Timeout** trước khi báo cáo sẵn sàng.

## Các chỉ thị timeout

| Chỉ thị | Ý nghĩa |
| --- | --- |
| `proxy_read_timeout` | Thời gian tối đa Nginx chờ giữa hai lần đọc dữ liệu liên tiếp từ backend, bao gồm lúc chờ dữ liệu phản hồi đầu tiên. Bài này tăng lên 120 giây. Nếu backend gửi dữ liệu từng phần, tổng thời gian phản hồi có thể dài hơn 120 giây. |
| `proxy_connect_timeout` | Thời gian chờ thiết lập kết nối đến backend. |
| `proxy_send_timeout` | Thời gian tối đa giữa hai lần ghi liên tiếp khi Nginx gửi yêu cầu đến backend. |

## Áp dụng

Sau khi cập nhật site đang dùng, kiểm tra cấu hình trước khi reload.

```bash
sudo nginx -t && sudo systemctl reload nginx
```
