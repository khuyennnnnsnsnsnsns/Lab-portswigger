# Lab: Blind SSRF with out-of-band detection

Blind SSRF là trường hợp server có thể gửi request nhưng ứng dụng không trả nội dung phản hồi về cho chúng ta. 

ex: gửi request đến website ( yêu cầu xử lý 1 url ) --> Server ứng dụng gửi request ra ngoài ( truy vấn đến 1 máy chủ dns do mình kiểm soát ) --> quan sát tương tác ngoài băng ( OAST) 

