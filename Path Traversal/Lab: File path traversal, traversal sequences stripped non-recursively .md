# Lab: File path traversal, traversal sequences stripped non-recursively

Để hoàn thành bài lab này chúng ta sẽ phải truy cập được file passwd

## Thực hành bài lab 

<img width="1297" height="1092" alt="image" src="https://github.com/user-attachments/assets/66f013b9-b439-482e-8ab0-98d32237f617" />

Đầu tiên kết nối vào bài lab mở page source ra xem các file scr ảnh có đính kèm chúng ta mở mọt file ra 

<img width="1751" height="1085" alt="image" src="https://github.com/user-attachments/assets/88052147-73ff-4671-bd5d-b11782181c3c" />

Thực hiện thử /etc/passwd thì chúng ta đã được báo là no such file chứ không phải là bị cấm đây là một điều đáng chú ý 

<img width="1636" height="377" alt="image" src="https://github.com/user-attachments/assets/80c666d5-e467-4828-97d6-5880aeaa4311" />

Chúng ta thực hiện payload theo các các này 

....//etc/passwd

....//....//etc/passwd

....//....//....//etc/passwd

<img width="1660" height="437" alt="image" src="https://github.com/user-attachments/assets/ae8b0060-7d53-4121-a768-617d824a91dd" />

Và ở payload cuối cùng chúng ta đã thành công . 


# Cách khắc phục bài lab này 

Không chỉ xóa chuỗi nguy hiểm việc lọc 1 lần ../ là không an toàn 

