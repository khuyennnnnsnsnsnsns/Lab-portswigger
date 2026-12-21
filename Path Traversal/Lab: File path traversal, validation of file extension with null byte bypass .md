# Lab: File path traversal, validation of file extension with null byte bypass

%00

Biểu diễn URL-encoded của byte NUL (0x00), có thể được một số API hoặc cách xử lý chuỗi cũ coi là ký tự kết thúc chuỗi.

<img width="1267" height="675" alt="image" src="https://github.com/user-attachments/assets/7c96bbe8-1894-4fbd-a067-f2299fe5d8b5" />

# Cách khắc phục 

Từ chối Null Byte và các ký tự điều khiển không hợp lệ.
