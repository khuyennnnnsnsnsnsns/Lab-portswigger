# Cross-site request forgery (CSRF)

Là một lỗ hổng bảo mật , cho phép kẻ tấn công dụ dỗ người dùng thực hiện các hành động mà họ không muốn. nó cho phép kẻ tấn công phần nào vượt qua chính sách, 

## Cơ chế hoạt động 

Để một cuộc tấn công CSRF có thể diễn ra thì : 

1. Mục tiêu hành động 

2. Website dựa trên cookie để phân biệt user 

3. Không có tham số bí mật khó đoán : thiếu cơ chế xác minh request


<img width="1027" height="601" alt="image" src="https://github.com/user-attachments/assets/a9a5a2c4-8053-4d52-8bcc-6452aab61a1f" />

## Cách khắc phục 

1. CSRF token - mã xác thực bí mật

ý tưởng: website cấp cho user một key khi thực hiện hành động quan trọng phải có key này. 

2. Cookie samesite - hạn chế gửi cookie giữa các website

Quy định khi nào trình duyệt được gửi cookie phiên trong request bắt nguồn từ website khác. 

3. Kiểm tra Referer - Xem request xuất phát từ đâu

Website kiểm tra header referer để xem trang khởi tạo request có thuộc website đáng tin cậy hay không. 


