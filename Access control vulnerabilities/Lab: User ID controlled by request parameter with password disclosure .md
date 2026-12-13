# Lab: User ID controlled by request parameter with password disclosure

Yêu cầu của đề bài là login bằng admin và delete user 

<img width="1687" height="1005" alt="image" src="https://github.com/user-attachments/assets/ada6a26e-30a7-4057-835e-69a7ef757bc6" />

Đầu tiên chúng ta đăng nhập vào và ở đây sẽ hiện ra cập nhật email và update password qua đó chúng ta còn có ở home rất nhiều tin hãy đi 1 vòng quanh nó để kiếm tra trong burp suite xem. 

<img width="1527" height="1077" alt="image" src="https://github.com/user-attachments/assets/b79c2332-d9c0-4565-8ae1-5f1d6937eb5a" />

Sau khi đi 1 vòng qua tất cả cái gì có trong trang web từ giao diện đến source code chúng ta hãy thử thay vì id đến user chúng ta login thì chúng ta thử login bằng tài khoản admin hoặc administrator thì ở đây administrator đã thành công đăng nhập vào 

<img width="1441" height="957" alt="image" src="https://github.com/user-attachments/assets/3bf0f0a0-64ce-48c0-a247-ba33e0734508" />

Ở đây chúng ta mở ra thấy có pass của tài khoản administrator thì chúng ta tìm trong mã nguồn của nó tìm mật khẩu.

<img width="1861" height="1042" alt="image" src="https://github.com/user-attachments/assets/c077589c-19a0-4aab-aab9-412e3d294f55" />

Sau khi tìm mật khẩu đã có quay lại đăng nhập bằng user admin và xóa account user theo yêu cầu đề bài chúng ta sẽ hoàn thành bài lab này. 
<img width="1917" height="846" alt="image" src="https://github.com/user-attachments/assets/ee5ce6f8-4c23-43e5-8f31-504fb2beaa7e" />

# cách khắc phục 
- yêu cầu kiểm tra quyền truy cập server của mỗi user 
