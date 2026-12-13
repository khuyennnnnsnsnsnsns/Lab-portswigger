# Lab: User role controlled by request parameter

Bài lab này yêu cầu thực hiện xóa user bằng account admin 

nếu ở đây khi user đăng nhập mà sửa nội dung thành true thì sẽ thành công 

<img width="1367" height="772" alt="image" src="https://github.com/user-attachments/assets/92fefecf-90ee-4bb5-bce6-134eff9fa159" />

Sửa ngay chỗ cookie thành true để xem và chúng ta cùng xem kêt quả trả về là gì 

<img width="1417" height="1012" alt="image" src="https://github.com/user-attachments/assets/eacff4f2-8102-4042-8ca9-c8642d0f8f77" />

Ở đây khi chúng ta sửa admin là true thì chúng ta đã vào được trang panel của admin , và để bài cho ta biết user admin thực hiện quản trị ở trang /admin thì chúng ta có thể sửa GET thành admin để xem 

<img width="1316" height="880" alt="image" src="https://github.com/user-attachments/assets/548e6d40-cf6f-46c4-9b4d-e0be7e6c801c" />

Khi sửa thành GET /admin chúng ta đã hiện ra panel của admin và ở đây chúng ta sẽ kiểm tra code dòng nào có thể thực hiện xóa user và chúng ta sẽ thực hiện nó 

<img width="1361" height="837" alt="image" src="https://github.com/user-attachments/assets/65d7626b-2cef-45b1-8ab9-82c4039ef1f2" />

Khi tìm ra đoạn mã có thể xóa chúng ta sẽ gửi nó đi , reponse trả về là 302 chính là chuyển tiếp không phải là bị chặn thì chúng ta copy đường dẫn để mở ra và chúng ta đã thấy trạng thái của bài lab đã được hoàn thành 

<img width="1897" height="540" alt="image" src="https://github.com/user-attachments/assets/cab8883f-977f-4755-90b8-220bab398c73" />

# CÁCH KHẮC PHỤC 

Không tin tưởng role cho client gửi lên 

<img width="991" height="716" alt="image" src="https://github.com/user-attachments/assets/a227b307-ac02-4876-ac37-8499ebb99b3a" />
