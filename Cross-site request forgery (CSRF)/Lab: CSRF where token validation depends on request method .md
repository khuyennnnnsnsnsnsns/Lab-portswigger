# Lab: CSRF where token validation depends on request method

Bài lab này hiểu đơn giản là website yêu cầu CSRF token hợp lệ khi người dùng thực hiện hành động nhạy cảm : đổi email đổi mật khẩu 

## Cách làm bài lab 

Đăng nhập vào và bắt request 

<img width="1261" height="1061" alt="image" src="https://github.com/user-attachments/assets/b5151e31-6318-47e9-b4b2-1f7fd67a74bf" />

Kiểm tra request có tham số CSRF hay không thì ở đây chúng ta gửi update email thì sẽ có lệnh POST thì có token CSRF còn lệnh GET thì không có. Thử thay đổi phương thức POST thành GET và chuyển các tham số từ body lên URL 

Kiểm tra kết quả : 

<img width="1337" height="732" alt="image" src="https://github.com/user-attachments/assets/f0751497-9765-419c-88e9-b24c0d24ac78" />

Kết quả cho ta thấy là 302 copy url này mở trong tab mới chúng ta sẽ thấy được là email đã được change . Ở đây chúng ta xác định lỗ hổng là : máy chủ chỉ kiểm tra token với một số request 

<img width="1626" height="1132" alt="image" src="https://github.com/user-attachments/assets/8cf2a802-2246-434a-807a-3a2a05756194" />

Ở đây chúng ta đã biết nếu dùng GET thì sẽ không cần phải xác định CSRF token thì chúng ta sẽ tận dụng lỗ hỗng này để thực hiện khai thác trên tài khoản chúng ta và đã thành công. 

<img width="715" height="485" alt="image" src="https://github.com/user-attachments/assets/928be33a-5586-4203-baf7-5d5972cdbd81" />

Tiếp theo chúng ta sẽ gửi Scripts để khai thác ở đây chúng ta sẽ không khai báo là phương thức thì nó sẽ mặc định là phương thức GET. Và điền đường dẫn để dẫn tới và email muốn điền vào sau đó điền vào chúng ta sẽ bắt đầu thực hiện khai thác. 

Và gửi nó đi tới mục tiêu , chúng ta sẽ hoàn thành bài lab. 

<img width="1007" height="591" alt="image" src="https://github.com/user-attachments/assets/47699ada-8cf9-4866-8c5e-6758262258f6" />

# Cách khắc phục 

Kiểm tra CSRF token với mọi phương thức http có thể thực hiện thay đổi dữ liệu 
