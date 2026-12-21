# Lab: File path traversal, traversal sequences blocked with absolute path bypass

Bài lab này chúng ta không cần dùng burp suite 

Đầu tiên chúng ta đăng nhập vào bài lab, ở tiêu đề bài lab yêu cầu chúng ta kết nối đến /etc/passwd. Nơi có lỗ hổng là ở ảnh product 

<img width="1701" height="991" alt="image" src="https://github.com/user-attachments/assets/88a3884d-c751-474e-8af4-44ba39d76a61" />

Đọc source code chúng ta thấy nguồn của ảnh này là ở resource/images và có một scr là filename chúng ta sẽ mở file này ra 

<img width="1900" height="1067" alt="image" src="https://github.com/user-attachments/assets/eb7d00ea-a6a9-45bd-afdc-f497c0d61f29" />

Sau khi mở file này ra chúng ta có thể thấy rằng đây là nguồn của bức ảnh , ta sẽ thực hiện can thiệp vào đó để mở tệp /etc/passwd --> sau khi sửa đường dẫn file name thành mục tiêu mong muốn chúng ta sẽ mở được file chúng ta cần , nhưng hiện tại không dùng burp suite nên chúng ta không thấy được nội dung nó yêu cầu. 


<img width="1917" height="257" alt="image" src="https://github.com/user-attachments/assets/78dec35b-746f-456d-9ff9-14e77aa9a73a" />

# Cách khắc phục 

Không trực tiếp sử dụng tên file hoặc đường dẫn do người dùng cung cấp. 
