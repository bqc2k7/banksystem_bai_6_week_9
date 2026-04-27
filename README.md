Báo cáo Tối ưu hóa CI/CD Pipeline với Caching

1. Cấu hình:
   Em/Tôi đã thêm tham số cache: maven vào action actions/setup-java@v4 trong file YAML. Hành động này chỉ thị cho GitHub Actions tự động lưu trữ thư mục ~/.m2/repository sau mỗi lần build thành công và tải lại nó ở các lần chạy sau.

2. So sánh thời gian thực thi:

Lần chạy 1 (Cold Start): Thời gian thực thi là [Điền thời gian, ví dụ: 50s].

Lần chạy 2 (Warm Start): Thời gian thực thi giảm xuống chỉ còn [Điền thời gian, ví dụ: 20s]. Pipeline đã nhanh hơn khoảng [Điền %]%.

3. Phân tích Log:
   Dựa vào Execution Logs của GitHub Actions, sự tối ưu này đến từ việc:

Tại bước Setup Java ở lần 2, log báo Cache restored successfully..., xác nhận bộ đệm đã được gọi.

Tại bước chạy Maven, hàng trăm log Downloading from central (tải thư viện từ Internet) xuất hiện ở lần 1 đã hoàn toàn biến mất ở lần 2. Quá trình Resolve Dependency diễn ra gần như tức thì nội bộ trên runner.

Kết luận: Tối ưu hóa Caching là bắt buộc để tiết kiệm tài nguyên mạng, giảm thời gian chờ đợi CI, giúp chu kỳ phát triển (Feedback loop) phản hồi nhanh chóng và triệt để hơn.