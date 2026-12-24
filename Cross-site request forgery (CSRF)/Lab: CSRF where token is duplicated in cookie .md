# Lab: CSRF where token is duplicated in cookie

Lỗi này là lỗi khi chúng ta có thể tự tạo một mã csrf cookie = csrf body contain. 

# Cách thực hiện bài lab 

Mở bài lab ra trong máy tính , đăng nhập và update email

<img width="1929" height="1076" alt="image" src="https://github.com/user-attachments/assets/38fa4ab9-ccfb-4df8-bdba-88ff7159f100" />

Sau khi bắt trong burp suite chúng ta cho vào repeater xong sau đó chúng ta thực hiện change csrf ở đây : Ở đây chúng ta có lỗi là csrf ở cookie và csrf body sẽ giống nhau --> đây là lỗi 

<img width="1367" height="917" alt="image" src="https://github.com/user-attachments/assets/2784a7e2-f831-4c31-bf6b-d8e41df2f7e6" />

Nhưng những bài lab trước thì chúng ta sẽ viết đoạn code html để khai thác nạn nhân nhưng ở đây nếu viết thông thường chugns ta chỉ đổi được csrf ở body và sẽ không thay đổi được cookie csrf . Vậy chúng ta bắt traffic search chúng ta thực hiện ?search=test%0d%0aset-cookie:csrf=your-key%20%3bsamesite=none

<img width="1682" height="1127" alt="image" src="https://github.com/user-attachments/assets/1003c1ca-8888-4075-9e10-a63ce829050e" />

<img width="1335" height="1037" alt="image" src="https://github.com/user-attachments/assets/635ed264-fa29-48ff-9655-e341ecb80451" />

Ở đây chúng ta xác định là có thể chèn csrf trong nội dung chúng ta muốn . Và thực hiện viết một script payload html

<img width="1401" height="397" alt="image" src="https://github.com/user-attachments/assets/3e729ea5-1bc6-498a-ab58-3fbf230d35e3" />

Vậy sau khi send to victims chúng ta sẽ thành công 

# Cách khắc phục 

không cho phép người dùng tùy ý ghi đè cookie 
