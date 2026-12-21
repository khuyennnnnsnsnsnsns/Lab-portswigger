# PATH TRAVERSAL   

Tấn công duyệt thư mục path traversal là các lỗ hổng cho phép kẻ tấn công đọc các tập tin tùy ý trên máy chủ đang chạy ứng dụng. 

## Đọc các tệp tin tùy ý thông qua tệp đường dẫn 

Nếu chúng ta có một trang web mà trong trang web đó chúng ta có tải một hình ảnh lên ví dụ như : 

<img width="712" height="72" alt="image" src="https://github.com/user-attachments/assets/4eaa7df0-cf25-4114-abf5-29d9fd81b76d" />

Các tệp ảnh sẽ được lưu trữ ở /var/www/images/.....png  --> Vậy khi có một nguồn gọi tới thì nó sẽ kêu chúng ta lấy ảnh đó ra . 

Nếu ứng dụng không có bất kì biện pháp phòng vệ nào thì người dùng có thể tấn công bằng các sửa các đường dẫn thay vì lấy ảnh nó sẽ mở xem các file trong máy . --> ../ hoặc ..\ etc/passwd 

Chúng ta có thể dùng các chuỗi duyệt lồng nhau như ....// hoặc ..../\ chúng sẽ trở thành các chuỗi duyệt đơn giản khi loại bỏ --> chúng ta sử dụng nó khi trang web chặn ../ khi kiểm tra lỗ hổng 

