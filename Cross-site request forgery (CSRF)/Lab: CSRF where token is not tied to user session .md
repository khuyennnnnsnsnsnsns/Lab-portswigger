# Lab: CSRF where token is not tied to user session

Lỗi này chúng ta khai thác lỗi người dùng , csrf không liên kết với phiên ng dùng . Ở đây phải có token csrf và token đó phải hợp lệ. 

## Thực hiện bài lab 

<img width="1491" height="847" alt="image" src="https://github.com/user-attachments/assets/ece68629-9005-491b-b280-175587cdb457" />

Chúng ta đăng nhập vào 2 tài khoản và bắt 2 gói tin với nhau change email. 

<img width="1351" height="1115" alt="image" src="https://github.com/user-attachments/assets/f3618422-8341-442e-83ef-a86b9f398e57" />

Ở đây chúng ta mở source code ra xem thì nó hiện mã csrf nhưng chúng ta không biết là nó có đúng với các phiên hay chỉ cần mã csrf là được. 

<img width="1387" height="867" alt="image" src="https://github.com/user-attachments/assets/4afdd931-5c5b-4942-8f1e-da36721c663e" />

Sau khi thử chúng ta xác định là mỗi lần cần 1 mã csrf mới , và mã csrf này chưa dùng bao giờ . Và điều đặc biệt này chúng ta thấy nó đã thành công khi dùng mã csrf của user này cho user khác 

<img width="1717" height="1050" alt="image" src="https://github.com/user-attachments/assets/8c4b0eae-db0b-4a8c-8059-33b4cd4b0b6a" />

Chúng ta soạn một script để khi user nhấp vào chúng ta sẽ đổi được email người dùng . Chúng ta viết một payload gửi email , và ở đây mã csrf là mã chưa được sử dụng 

<img width="1567" height="765" alt="image" src="https://github.com/user-attachments/assets/6b42446b-8f4a-4c63-8754-98f84bb1b95a" />

Sau đó đổi một mã mới , và email mới để không trùng email 

<img width="1662" height="1047" alt="image" src="https://github.com/user-attachments/assets/9eecae2a-3f6f-4a83-9f94-7864b18d799c" />

Chúng ta đã thành công với bài lab này. 

## Cách khắc phục lỗi này 

Ràng buộc token với sessions 
