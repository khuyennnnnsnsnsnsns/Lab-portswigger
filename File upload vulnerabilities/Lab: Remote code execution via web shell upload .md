# Lab: Remote code execution via web shell upload

RCE ( remote code execution) là lỗ hổng cho phép kẻ tấn công tải lên một file chứa mã thực thi phía server sau đó truy cập file đó để server thực hiện đoạn mã đã gửi 

<img width="955" height="395" alt="image" src="https://github.com/user-attachments/assets/04cc820f-512a-4e98-9b07-362c37a586d0" />

Đây là workflow của lỗi này.

<img width="912" height="197" alt="image" src="https://github.com/user-attachments/assets/27852c51-2336-45b4-b1b4-eb78075253f6" />

Đây sẽ là đoạn mã chúng ta upload lên , ở đây chúng ta dùng ngông ngữ php cho nó in ra tất cả các file bằng làm get_file ở trên và địa chỉ file muốn trích xuất là địa chỉ ở trong '' . Trong trường hợp này chúng ta đang biết đường dẫn tới tệp nhưng nếu không có đường dẫn thì tìm rất khó khăn . Đây là bài lab nền tảng cho chúng ta có kiếm thức nền trước khi làm các bài lab khó hơn. 

<img width="1332" height="782" alt="image" src="https://github.com/user-attachments/assets/0a020f9b-ee83-40e0-a54e-4b2821c2c0c3" />

Khi chúng ta upload file lên thì hệ thống sẽ confirm là chúng ta đã thành công up file lên và ở đây . Chúng ta sẽ dùng burp suite để thực hiện gọi một lệnh tới file mà chúng ta đã up lên để nó thực thi mã trog file đó. Sau khi ấn send thì nhìn vào phần response chúng ta sẽ thấy nó in ra một dãy ký tự. Đây chính là thứ chúng ta cần tìm. 

<img width="1265" height="1142" alt="image" src="https://github.com/user-attachments/assets/3f21fef7-94c0-4d9f-9906-3590b6ffdb2a" />

Sau khi copy đoạn mã chúng ta submit nó lên và sẽ hoàn thành bài lab này. 

# Cách khắc phục 

Kiểm tra loại file: Xác minh nội dung thực tế của file, không chỉ dựa vào tên đuôi hoặc Content-Type.

Đổi tên file: Dùng tên ngẫu nhiên do server tạo để hạn chế việc ghi đè và đoán đường dẫn.
