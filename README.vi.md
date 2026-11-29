# MCPHub trên Unraid

[English](README.md)

Template Docker Manager cho [MCPHub](https://github.com/samanhappy/mcphub) trên Unraid, dùng image chính thức `samanhappy/mcphub:1.3.2`.

## Cài đặt

1. Tải [template MCPHub](templates/mcphub.xml?raw=1) và lưu vào `/boot/config/plugins/dockerMan/templates-user/my-MCPHub.xml` trên Unraid.
2. Mở **Docker → Add Container** và chọn **MCPHub** trong mục **User templates**.
3. Chọn **Network Type → Custom: appnet**. Mạng Docker `appnet` cần có sẵn.
4. Giữ cổng WebUI mặc định `3001` hoặc chọn cổng còn trống trên Unraid. Bấm **Apply**.
5. Mở **WebUI** từ menu của container và đăng nhập bằng tài khoản `admin`. Nếu để trống trường **Initial admin password**, tìm dòng `Generated admin password` trong **Logs** sau lần khởi động đầu tiên.

Các container cùng mạng `appnet` có thể truy cập MCPHub qua `http://MCPHub:3000`. MCPHub lưu cấu hình, tài khoản và thông tin xác thực trong `/mnt/user/appdata/mcphub`. Giữ thư mục này khi cập nhật hoặc cài lại container.
