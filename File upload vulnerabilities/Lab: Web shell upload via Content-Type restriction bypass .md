# Lab: Web shell upload via Content-Type restriction bypass

Lỗi này đã không còn cho up lên những file khác , chỉ cho chúng ta upload lên file png hoặc jpeg thì ở đây chúng ta dựa vào đoạn php của bài lab trước đó 

<img width="867" height="266" alt="image" src="https://github.com/user-attachments/assets/29b0a446-62b4-49b4-a363-9aa5a8b4dbf0" />

File này đang là file .php nhưng vì đề bài yêu cầu upload file đúng dạng nên chúng ta sẽ sửa đuôi của nó thành là .png để upload lên 

<img width="1250" height="1027" alt="image" src="https://github.com/user-attachments/assets/dde64c52-9761-4330-939a-47a081c88ec7" />

Thì sao khi upload lên thnahf công chúng ta sẽ có thể thấy được trong history của burp suite một lệnh post lên và được accept trả về 200 . Chúng ta cho nó vào repeater. 

<img width="1775" height="1080" alt="image" src="https://github.com/user-attachments/assets/8d785c24-216c-4fcf-9caa-2c067022fb3c" />

Sau khi cho vào repeater chúng ta có thể thấy ở đây Content-Type: image/jpeg là đúng định dạng của nó nếu chúng ta không up file có đuôi này thì chúng ta không pass được qua sự kiểm tra của nó . Lúc trước đó chúng ta đã sửa đuôi của file chúng ta đã thành công ở đây chúng ta sẽ đổi đuôi nó về lại là php.

<img width="1421" height="952" alt="image" src="https://github.com/user-attachments/assets/96e17017-c81b-4b4e-b8a0-6c523c0420c6" />

Sau đó quay lại chúng ta tìm một lệnh get file để thực hiện kích hoạt file sau khi chúng ta gửi thông tin file php lên trả về là thành công . 

<img width="1376" height="970" alt="image" src="https://github.com/user-attachments/assets/62e43020-e123-49d5-9b57-0c1e18cf59f0" />

Sau khi send request đi thì quay ra http history chúng ta sẽ thấy một lệnh get ở ngoài đó trả đúng thông tin chúng ta muốn 

<img width="1537" height="1132" alt="image" src="https://github.com/user-attachments/assets/42c118cf-1acd-48f3-baf7-69f8cdf5f66b" />

Sử dụng thông tin này submit thì chúng ta sẽ hoàn thành được bài lab . 

<img width="1292" height="557" alt="image" src="https://github.com/user-attachments/assets/17644e56-25cd-41f7-b796-d7fbe9d71c2d" />

# cách khắc phục 

- Không tin Content-Type do client gửi: Header này có thể bị chỉnh sửa bằng Burp Suite.

- Kiểm tra nội dung thực tế của file: Xác minh chữ ký file (magic bytes), cấu trúc và định dạng hợp lệ.
