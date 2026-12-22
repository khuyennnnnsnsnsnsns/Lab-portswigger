# Lab: CSRF where token validation depends on token being present

Khai thác lỗi kiểm tra CSRF token máy chủ chỉ kiểm tra token khi tham số CSRF được gửi lên nếu tham số này bị bỏ máy chủ lại bỏ qua chuyện xác thực 

## Thực hiện bài lab 

<img width="1480" height="1111" alt="image" src="https://github.com/user-attachments/assets/b1367f68-c694-470d-9f9e-044caf05149b" />

Đầu tiên chúng ta đăng nhập vào lab và thực hiện đổi email vào burp bắt request và chuyển nó sang repeater 

<img width="1252" height="660" alt="image" src="https://github.com/user-attachments/assets/846e20c3-0220-4850-8d18-1f5d64fc2ccc" />

Tiếp theo chúng ta thực hiện kiểm tra xem nếu đổi csrf token thì response trả về sẽ là cái gì thì chúng ta thấy báo ở đây là sai token csrf --> vậy hãy thử xóa luôn csrf token thì sao 

<img width="1312" height="757" alt="image" src="https://github.com/user-attachments/assets/7500c0e3-9c4b-4fe8-92d5-c808652282bd" />

Xóa luôn csrf token chúng ta đã thực hiện update thành công 

<img width="1657" height="1082" alt="image" src="https://github.com/user-attachments/assets/40ffc414-9505-4402-aa64-d6d810cefd36" />

Vậy giờ chúng ta mở exploit ra để thực hiện tấn công 

<img width="1422" height="557" alt="image" src="https://github.com/user-attachments/assets/09a8079e-4647-410a-adb5-bc8f145ac773" />

Đoạn mã dưới đây là đoạn mã chúng ta sẽ sử dụng là đoạn mã html . Đoạn mã này bao gồm một lệnh gọi tới đường dẫn đổi email bằng method post đổi value bằng cái cchúng ta muốn xong lưu lại tự test lên chính mình 

<img width="1246" height="806" alt="image" src="https://github.com/user-attachments/assets/5359cae1-1789-4bbf-9c5c-7120960f6709" />

Tự test lên chính mình thành công chúng ta sẽ thựuc hiện thay đổi một chút email để gửui sang cho người dùng 

<img width="1592" height="852" alt="image" src="https://github.com/user-attachments/assets/e12131b9-10ea-49e6-88a2-79119b1db2a6" />

Sau khi send cho người dùng chúng ta đã thực hiện thành công  

## Cách khắc phục 

Bắt buộc csrf token phải xuất hiện và hợp lệ trong mọi request dữ liệu 

