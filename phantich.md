Phân tích: Tại sao dùng Parameterized `{}` lại tối ưu hiệu năng hơn toán tử cộng chuỗi `+`?

1. Tránh lãng phí tài nguyên CPU và bộ nhớ để khởi tạo chuỗi vô ích
Khi sử dụng toán tử cộng chuỗi `+` (ví dụ: `"SP: " + productId`), Java bắt buộc phải thực hiện việc nối chuỗi (thường thông qua `StringBuilder` hoặc `StringConcatFactory`) để tạo ra một chuỗi hoàn chỉnh trước khi câu lệnh log được gọi.

Nếu cấu hình hệ thống hiện tại đang ẩn mức `INFO` (chỉ bật `WARN` hoặc `ERROR`), chuỗi được nối xong sẽ bị vứt bỏ mà không bao giờ được in ra. Việc này gây lãng phí bộ nhớ Heap và tốn tài nguyên CPU xử lý (Garbage Collection phải hoạt động nhiều hơn) một cách vô nghĩa.

2. Cơ chế đánh giá trì hoãn (Lazy Evaluation) của Parameterized `{}`
Khi sử dụng dấu ngoặc nhọn `{}` (SLF4J Placeholder), chúng ta truyền chuỗi gốc và các tham số riêng biệt vào hàm log. Hệ thống sẽ kiểm tra xem cấp độ log hiện tại (ví dụ: `INFO`) có được phép in ra hay không:
Nếu KHÔNG được in: Hàm log sẽ kết thúc ngay lập tức. Quá trình nối chuỗi hoàn toàn không diễn ra.
Nếu ĐƯỢC in: Hệ thống mới tiến hành thay thế các dấu `{}` bằng giá trị của biến.

3. Mã nguồn ngắn gọn, trực quan và dễ bảo trì
Việc dùng `{}` giúp tách biệt rõ ràng giữa "khung thông điệp" (Log Pattern) và "dữ liệu biến số". Code không bị rối mắt bởi hàng loạt dấu ngoặc kép `""` và dấu cộng `+`, giảm thiểu tối đa các sai sót cú pháp hoặc thiếu khoảng trắng khi viết log.