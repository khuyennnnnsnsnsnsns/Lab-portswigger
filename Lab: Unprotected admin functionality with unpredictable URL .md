# Lab: Unprotected admin functionality with unpredictable URL

Lab này khi chúng ta dò thì sẽ rất khó để dò ra đường dẫn vậy chúng ta mở page source của code ra tìm kiếm đường dẫn tới admin và vô tình nhìn thấy được đường dẫn có thể đi tới trang admin được . Ở đây chúng ta sửa đổi request thành /admin mà chúng ta đã tìm được thì sẽ thành công vào được trang web và thực hiện yêu cầu của bài lab

--> Nói đơn giản thì web nghĩ mình đã giấu đường dẫn an toàn nhưng chưa kiểm tra người dùng có quyền quản trị hay không 

<img width="1780" height="866" alt="image" src="https://github.com/user-attachments/assets/c3b7ebd3-0c65-4ad1-a3cd-85847502209e" />
<img width="1842" height="726" alt="image" src="https://github.com/user-attachments/assets/ec65b327-7a07-4c6b-a0ee-53f94f5457bf" />

# giải pháp : kiểm tra quyền quản trị phía server

<img width="1088" height="372" alt="image" src="https://github.com/user-attachments/assets/1b9ae3a7-8688-4031-bd04-4f471702e1ad" />
