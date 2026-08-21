### BÀI 1: Phân tích & Lựa chọn - Giải quyết lỗi không tương thích số chiều vector (Dimension Mismatch)

**Đáp án lựa chọn:** Phương án B

**Giải thích lý do lựa chọn:**
Phương án B là phương án tối ưu nhất vì nó vận dụng triệt để các best practice về quản lý cấu hình trong Spring Boot, mang lại sự linh hoạt và an toàn:
1. **Quản lý cấu hình linh hoạt (Spring Profiles):** Việc tách biệt cấu hình bằng file properties/YAML (`application-local.yml`, `application-prod.yml`) là cách làm chuẩn xác nhất trong Spring Boot. Code ứng dụng không bị hardcode và tự động thay đổi hành vi (chọn đúng tên bảng và số chiều) tùy thuộc vào profile đang active.
2. **An toàn cho môi trường Production:** Cấu trúc bảng `vector_store_prod` với 1536 chiều được bảo toàn 100%. Các dữ liệu ticket cũ đã được vector hóa bằng OpenAI sẽ không bị ảnh hưởng, đảm bảo không có rủi ro mất mát hay hỏng hóc dữ liệu nghiệp vụ.
3. **Tối ưu trải nghiệm và chi phí cho Developer (Local):** Lập trình viên có thể thoải mái sử dụng các model nhẹ như `all-minilm` (384 chiều) trên máy cá nhân mà không tốn chi phí gọi API OpenAI, cũng không đòi hỏi máy tính cấu hình quá mạnh để chạy các model số chiều cao.

**Phân tích các phương án loại trừ:**

*   **Phương án A (Thay đổi kiểu dữ liệu thủ công giữa các môi trường):** 
    *   *Nhược điểm/Rủi ro:* Vi phạm nghiêm trọng nguyên tắc nhất quán của Database Schema. Nếu dự án dùng các công cụ quản lý version database (như Flyway hay Liquibase), việc schema Dev khác Prod sẽ làm hỏng các luồng CI/CD. Rủi ro con người (human error) rất cao: nếu khi deploy lên Prod quên chạy script rollback/update lại thành 1536 chiều, toàn bộ tính năng liên quan đến vector search trên Prod sẽ bị sập.

*   **Phương án C (Giữ nguyên 1536 chiều ở mọi môi trường, đổi model test):**
    *   *Nhược điểm/Rủi ro:* 
        *   Nếu bắt Dev dùng API OpenAI: Gây lãng phí chi phí (cost) không đáng có cho các tác vụ debug/test rác trên máy local. Ngoài ra còn phụ thuộc vào kết nối mạng.
        *   Nếu dùng local model 1536 chiều (như nomic-embed-text): Đòi hỏi tài nguyên phần cứng máy Dev (RAM, VRAM, CPU) lớn hơn đáng kể so với model 384 chiều, gây nặng máy và có thể làm giảm hiệu suất làm việc của lập trình viên, đặc biệt với các máy tính cấu hình thấp. Việc bắt ép Dev phải chạy cấu hình nặng chỉ để khớp schema trong khi có thể tách biệt qua config là không linh hoạt.
