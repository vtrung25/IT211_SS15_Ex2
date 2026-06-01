
## Phân tích

### 1. Phân biệt bảo vệ CSRF giữa ứng dụng Web truyền thống và REST API
*   **Web truyền thống (Session-based):** Sử dụng Cookie phiên (`JSESSIONID`) được trình duyệt tự động gửi kèm mỗi request. Kẻ tấn công có thể lừa người dùng gửi các request độc hại mà trình duyệt vẫn tự động đính kèm Cookie này (tấn công CSRF). Do đó, CSRF protection là **bắt buộc**.
*   **REST API (Stateless/Token-based):** 
    *   Nếu client lưu token trong bộ nhớ ứng dụng hoặc `localStorage` và gửi qua header `Authorization: Bearer <token>`, ứng dụng sẽ **miễn nhiễm** với CSRF vì trình duyệt không tự động đính kèm header tùy chỉnh này. Trong trường hợp này, ta có thể vô hiệu hóa CSRF một cách an toàn.
    *   Nếu REST API lưu token trong **Cookie** (ví dụ để chống XSS), ứng dụng vẫn sẽ bị ảnh hưởng bởi CSRF. Khi đó, giải pháp tốt nhất là sử dụng cơ chế **Double Submit Cookie** thông qua `CookieCsrfTokenRepository.withHttpOnlyFalse()`, cho phép Frontend đọc token từ cookie và gửi lại qua header (ví dụ: `X-XSRF-TOKEN`).

### 2. Nguy cơ khi vô hiệu hóa CSRF một cách mù quáng
*   Nếu một ứng dụng Web truyền thống sử dụng Session/Cookie để xác thực mà bị tắt CSRF vô điều kiện, kẻ tấn công có thể dễ dàng thực hiện tấn công CSRF bằng cách lừa người dùng bấm vào một liên kết độc hại, từ đó gửi các request thay đổi trạng thái (như chuyển tiền, đổi mật khẩu) dưới danh nghĩa của nạn nhân.
