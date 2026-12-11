Nếu ở trong linux thì nơi dấu thông tin là : /var/www/images/../../../etc/passwd

window : https://insecure-website.com/loadImage?filename=..\..\..\windows\win.ini

<img width="1296" height="1115" alt="image" src="https://github.com/user-attachments/assets/1af16f67-6784-43f8-b3d9-81c9dc06df30" />

Chúng ta tìm kiếm xem ở đây file được upload lên ở đâu và sẽ test xem 

<img width="1505" height="901" alt="image" src="https://github.com/user-attachments/assets/2c752c7c-8411-4aad-9339-42b33d519420" />

thử chèn vào ../../../etc/passwd vào các đoạn 

<img width="1597" height="916" alt="image" src="https://github.com/user-attachments/assets/494679e9-ced5-4f8b-a143-3f4f2cfd6242" />

vào burp mở ra thì chúng ta đã thấy data cần tìm. 

Vậy ý nghĩa là cách khắc phục của lỗ hổng path traversal này là gì: 
