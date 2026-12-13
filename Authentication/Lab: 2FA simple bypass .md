# Lab: 2FA simple bypass

Ở bài lab này chúng ta sẽ thực hiện simple bypass, nếu chúng ta đăng nhập được vào tài khoản của chúng ta có nghĩa là đã vào tài khoản cần xác thực nữa thôi. Ở đây chúng ta sẽ thực hiện bypass 2FA mà không cần phải nhập code gửi về email.

Đầu tiên đăng nhập vào tài khoản của chúng ta. 

<img width="1332" height="626" alt="image1" src="https://github.com/user-attachments/assets/1e6090e0-a58c-4411-969c-ad90e7d15950" />

Kết nối vào chúng ta sẽ thấy có chữ email client ấn vào lấy code để đăng nhập vào tài khoản chúng ta.

<img width="1632" height="867" alt="image2" src="https://github.com/user-attachments/assets/441eac57-0410-4d1a-aaa6-6ce15f6b65f0" />

Sau khi đăng nhập chúng ta sẽ thấy trên thanh http sẽ có dòng truy vấn 

<img width="1140" height="781" alt="image4" src="https://github.com/user-attachments/assets/a3461615-1544-4ef6-bb19-9865ecfea1cf" />

Sang tài khoản mục tiêu đăng nhập vào 

<img width="1295" height="571" alt="image3" src="https://github.com/user-attachments/assets/e96cce92-10f4-4f27-994a-4062da24ab33" />


Thay nội dung ở đây thành /my-account sẽ bypass được qua 

<img width="1722" height="883" alt="image5" src="https://github.com/user-attachments/assets/e1aba9d0-d813-49cc-a820-a14b09c3828d" />

Hoàn thành. 

# cách khắc phục 

- Tách biệt hai trạng thái xác thực: Sau khi nhập đúng mật khẩu, session chỉ nên ở trạng thái pending_2fa, chưa được truy cập các trang cần xác thực đầy đủ.

- Kiểm tra 2FA ở phía server: Mọi trang được bảo vệ phải xác minh rằng người dùng đã hoàn tất bước OTP.
