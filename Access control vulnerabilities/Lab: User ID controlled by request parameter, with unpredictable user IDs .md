# Lab: User ID controlled by request parameter, with unpredictable user IDs

Bài lab này dựng lại cách tấn công : nó xảy ra khi web cho người dùng truy cập vào dữ liệu tài khoản dựa trên một định danh người dùng. Bài lab này là dạng leo thang theo chiều ngang là user có thể vào được user khác. 

Đặc điểm này là bài lab có user người dùng rất khó đoán , 

Đầu tiên chúng ta sẽ đăng nhập bằng tài khoản được lab cấp , sau đó vào home sẽ thấy những bài báo. Chúng ta sẽ tìm bài user bài lab yêu cầu và nhấp vào 

<img width="1436" height="1087" alt="image" src="https://github.com/user-attachments/assets/5baa8e79-0805-44b2-91be-2d75ee8e6ac4" />

Sau khi nhấp vào chúng ta sẽ có tên của người viết chúng ta sẽ ấn vào tên , sau khi ấn vào tên chúng ta sẽ thấy đường dẫn hiện đường dẫn id của user khi đó copy id này và mở ra chúng ta sẽ vào được user mục tiêu của bài lab 

<img width="1382" height="1015" alt="image" src="https://github.com/user-attachments/assets/83d407e4-0b87-489c-bae4-75c883c9514c" />

<img width="1816" height="927" alt="image" src="https://github.com/user-attachments/assets/1e1ad995-d32c-4d1e-902e-2390d684d413" />

Cách khắc phục lỗi : Kiểm tra quyền ở server: Mỗi request phải xác minh người dùng đang đăng nhập có quyền truy cập tài khoản được yêu cầu hay không.
