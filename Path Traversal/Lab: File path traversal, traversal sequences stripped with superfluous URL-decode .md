# Lab: File path traversal, traversal sequences stripped with superfluous URL-decode

Bài lab này chúng ta sẽ thực hiện vào etc/passwd nhưng ở đây chúng ta phải thực hiện encode để truy cập 

<img width="1506" height="1007" alt="image" src="https://github.com/user-attachments/assets/8c6f3660-9a51-4540-be5d-0d402f833584" />

Làm như các lab trước chúng ta sẽ kiểm tra source code sau đó tìm đường dẫn file 

<img width="1106" height="272" alt="image" src="https://github.com/user-attachments/assets/1da23dc9-7ee3-4241-9337-fd5875a9f78c" />

Sau đó thử etc/passwd 

<img width="1801" height="1000" alt="image" src="https://github.com/user-attachments/assets/7cb7514b-1adf-4abc-9d48-47cbcec7e595" />

Ở bài lab chúng ta đã biết cần encode ở đây tôi thực hiện encode 2 lần và đưa lại vào payload 

<img width="1384" height="1047" alt="image" src="https://github.com/user-attachments/assets/dbdc72be-4384-4f0a-aa16-a1b57a060c32" />

Ở đây payload thêm vào và reponse trả về 200 là chúng ta đã thành công 

# Cách khắc phục lỗi này 

Decode dữ liệu theo một quy trình nhất quán trước khi kiểm tra đầu vào 
