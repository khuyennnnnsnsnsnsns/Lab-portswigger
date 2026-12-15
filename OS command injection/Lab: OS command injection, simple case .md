# Lab: OS command injection, simple case

Phòng thí nghiệm này chứa một lỗ hổng tấn công chèn lệnh hệ điều hành trong công cụ kiểm tra kho sản phẩm.


<img width="1652" height="1042" alt="image" src="https://github.com/user-attachments/assets/1f450159-786a-411b-9e2d-a8496ea6fb6f" />

<img width="1382" height="722" alt="image" src="https://github.com/user-attachments/assets/abe4cdde-f6bd-4d4c-bb92-76cf4e72e3d0" />



# Cơ chế hoạt động của productId=2&storeId=1|whoami

## 1. Cách ứng dụng hoạt động bình thường: Máy chủ nhận tham số productId=2 và storeId=1, sau đó truyền trực tiếp vào một lệnh shell (ví dụ một script kiểm tra tồn kho):sh

stockreport.pl 2 1

Hãy thận trọng khi sử dụng mã.

## 2. Khi chèn thêm |whoami: Lệnh thực tế mà shell (CMD trên Windows hoặc Bash trên Linux) thực thi sẽ biến thành:sh

stockreport.pl 2 1|whoami

Hãy thận trọng khi sử dụng mã.

## 3. Vai trò của | lúc này:

  • Vì | là pipe, shell buộc phải chạy cả hai vế để nối đầu ra của vế trái sang vế phải.
	
  • Lệnh whoami nằm ở vế phải luôn được thực thi (ngay cả khi lệnh bên trái bị lỗi do tham số 1 không hợp lệ).
	
  • Trên các trang web trả kết quả lệnh trực tiếp ra màn hình, đầu ra của whoami (tên user đang chạy web server, ví dụ www-data hoặc nt authority\system) sẽ bị lộ ra ngoài.

So sánh nhanh các ký tự thường dùng khi test Command Injection


Ký tự	Cách hoạt động trong Shell

| (Pipe)	Chạy cả hai lệnh, đẩy output của lệnh 1 sang lệnh 2 (thường thấy output của lệnh 2).

; (Chấm phẩy)	Chạy lệnh 1 xong rồi chạy tiếp lệnh 2 (chỉ dùng được trên Linux/Unix, không chạy trên CMD Windows).

&	Chạy đồng thời/lần lượt cả hai lệnh bất kể lệnh 1 thành công hay lỗi (chạy tốt trên cả Windows và Linux).

&&	Chỉ chạy lệnh 2 nếu lệnh 1 thành công.

||	Chỉ chạy lệnh 2 nếu lệnh 1 bị lỗi (đây mới là toán tử "HOẶC" trong CMD/Bash).
