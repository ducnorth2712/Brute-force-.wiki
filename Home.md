Welcome to the Brute-force- wiki!
### Stack Canary ### 
Stack canary là một cơ chế chống buffer overflow. Trong Stack canary sẽ chứa Canary value nhằm chống tràn bộ nhớ đệm. Canary values sẽ được đặt trong stack ngay trước địa chỉ trả về. Nếu giá trị nay thay đổi trước khi hàm trả về, hệ thống sẽ biết có sự cố tràn bộ nhớ xảy ra và có thể có hành động phù hợp để ngăn chặn việc thực thi mã độc.

![image](https://github.com/user-attachments/assets/9105d012-079f-4fd9-80d1-71f0e3061a71)

Theo như ảnh ở trên, việc chèn thêm stack canary vào sau phần buffer đảm bảo rằng nếu xảy ra lỗi overflow, stack canary sẽ bị thay đổi -> ngăn chặn dược việc khai thác có thể xảy ra. Theo phương pháp này, chúng ta có thể dò tìm stack canary và sau đó gửi kèm payload để thực hiện khai thác (Brute force).
