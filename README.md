# Warehouse Operations & Order Fulfillment

Dự án full-stack thực hành Software Engineering về quản lý hàng hóa từ lúc nhập kho đến khi xuất cho đơn hàng. Trọng tâm là **tính đúng đắn của tồn kho, giao dịch và trạng thái đơn** khi có nhiều yêu cầu cùng lúc.

> Trạng thái: đang thiết kế. Repository hiện chưa có mã nguồn hoặc kết quả đo hiệu năng.

## Công nghệ dự kiến

- Java, Spring Boot
- MySQL với InnoDB
- React, TypeScript và Vite
- JUnit và Testcontainers
- Docker Compose, GitHub Actions, OpenAPI

## Nghiệp vụ chính

1. **Nhập kho:** nhân viên lập và xác nhận phiếu nhập; số lượng tồn và lịch sử biến động được cập nhật cùng một giao dịch.
2. **Giỏ hàng:** khách thêm sản phẩm, đổi số lượng và xem tổng tiền dự kiến. Giỏ được lưu trong MySQL theo tài khoản để sử dụng lại trên nhiều thiết bị; thêm vào giỏ chưa giữ hàng.
3. **Đặt hàng:** khách đặt đơn từ giỏ; hệ thống kiểm tra lại giá và tồn, chọn một kho đủ toàn bộ đơn rồi giữ hàng. Nếu một dòng không đủ, toàn bộ yêu cầu thất bại và giỏ vẫn còn.
4. **Soạn và xuất hàng:** nhân viên kho lấy hàng, ghi nhận thiếu hàng nếu có, rồi xác nhận xuất. Khi xuất, tồn thực tế và số lượng đã giữ cùng giảm.
5. **Hủy và điều chỉnh:** hủy trước khi xuất giải phóng hàng đã giữ; điều chỉnh tồn phải có lý do và không được làm tồn thấp hơn lượng đã giữ.

Trong phiên bản đầu tiên, mỗi đơn lấy hàng từ **một kho**. Thanh toán, giao vận, trả hàng và chuyển hàng giữa các kho chưa thuộc phạm vi.

## Giao diện dự kiến

- **Khách hàng:** xem sản phẩm, quản lý giỏ hàng, đặt đơn từ giỏ, theo dõi trạng thái và hủy đơn khi còn được phép.
- **Nhân viên kho:** xem phiếu nhập và công việc soạn hàng, xác nhận nhập/xuất hoặc báo thiếu hàng.
- **Admin:** quản lý sản phẩm, kho, tồn kho và xem lịch sử biến động.

Giao diện sẽ thể hiện trạng thái đang tải, không có dữ liệu, lỗi API và thao tác bị từ chối theo quyền. Frontend gọi REST API của backend; các quy tắc về tồn kho và chuyển trạng thái được kiểm tra ở backend.

## Quy tắc kỹ thuật cần chứng minh

- Không giữ hoặc bán vượt tồn khi nhiều khách đặt cùng lúc.
- Gửi lại cùng yêu cầu tạo đơn không tạo đơn trùng.
- Không cộng tồn hai lần khi xác nhận lại phiếu nhập; không trừ tồn hai lần khi xác nhận lại xuất kho.
- Mỗi thay đổi tồn có bản ghi lịch sử và tuân thủ trạng thái nghiệp vụ hợp lệ.
- Các luồng chính được kiểm tra bằng test chạy với MySQL thật.

Backend sẽ được chia theo các module nghiệp vụ: `identity`, `catalog`, `cart`, `inventory`, `receiving`, `ordering` và `fulfillment`. Frontend React được tổ chức theo các tính năng tương ứng. API, migration, sơ đồ dữ liệu và hướng dẫn chạy sẽ được bổ sung cùng mã nguồn.
