# Lab: Web shell upload via path traversal

Mục tiêu của bài lab này là lợi dụng ../ để đưa file ra khỏi đường dẫn 

## Thực hành

Chúng ta chuẩn bị một file exploit như mấy bài lab trước nhưng ở đây khi up lên chúng ta gọi lệnh get tới file đó nó chỉ in ra đúng nội dung mà chúng ta upload lên điều đó thể hiện không thể thực thi file trong thư mục avatars 

<img width="1370" height="992" alt="image" src="https://github.com/user-attachments/assets/b762400c-61e5-4fc6-b3ef-6ea2fe3160d5" />

Thế nên chúng ta đẩy nó ra ngoài thư mục này bằng cách ../ 

<img width="1331" height="890" alt="image" src="https://github.com/user-attachments/assets/e76fd1c0-20db-4348-9f01-8a84e5682d66" />

Khi được vào xong chúng ta quay ra Get lại vị trí file nhưng đã out ra khỏi thư mục cha avartar nhưng reponse về là đầu 404 not found thì ở đây chúng ta biết là file đã up lên nhưng có vấn đề gì đó, nên có khi do lệnh ../ chúng ta đã bị lọc nên chúng ta quay lại url encode nó lên. 

<img width="1428" height="840" alt="image" src="https://github.com/user-attachments/assets/4ed29586-9292-44d4-98e9-538675d70b00" />

Sau khi encode chỗ file exploit lên thì nó cũng response lại thành công . 

<img width="1317" height="870" alt="image" src="https://github.com/user-attachments/assets/4598012c-c51f-45f5-8e5a-4b46f4391e7a" />

Sang GET thực hiện một lệnh gọi tới file đó nó đã thực hiện thành công . Đây là kết quả bài lab chúng ta sẽ copy và submit thì sẽ thành công hoàn thành bài lab 

<img width="1426" height="502" alt="image" src="https://github.com/user-attachments/assets/aa0c3871-53ca-4795-860a-b77fdb69fa04" />

# Bài học bảo mật 

Tạo tên file ngẫu nhiên phía máy chủ không dùng trực tiếp file name phía người dùng gửi. 
