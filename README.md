# Warehouse Operations & Order Fulfillment

Dự án thực hành Software Engineering: quản lý hàng hóa từ lúc nhập kho, nhận đơn, giữ tồn, soạn hàng đến khi xuất kho. Trọng tâm là **tính đúng đắn của tồn kho và trạng thái đơn hàng** khi có nhiều yêu cầu cùng lúc.

> Trạng thái: tài liệu thiết kế ban đầu. Chưa có mã nguồn hoặc kết quả đo hiệu năng.

## Mục tiêu và phạm vi

Ứng dụng là một modular monolith dùng Java, Spring Boot và MySQL (InnoDB). Có nhiều kho, nhưng **mỗi đơn hàng được xử lý bởi một kho duy nhất**. Một đơn có thể chứa nhiều sản phẩm.

Trong phiên bản đầu tiên:

- Nhân viên nhập hàng bằng phiếu nhập có nhiều dòng sản phẩm.
- Khách đặt đơn; hệ thống chọn một kho đủ toàn bộ sản phẩm và giữ tồn trong một giao dịch.
- Nhân viên kho soạn hàng, ghi nhận thiếu hàng hoặc xác nhận xuất kho.
- Khách có thể hủy đơn trước khi xuất kho. Quản lý có thể điều chỉnh tồn với lý do được lưu lại.
- Các yêu cầu tạo đơn gửi lặp được xử lý bằng idempotency key.

Chưa triển khai thanh toán, giao vận, trả hàng, chuyển kho, chia một đơn qua nhiều kho hoặc microservices.

## Vai trò

| Vai trò | Quyền chính |
| --- | --- |
| Customer | Xem sản phẩm, tạo và xem đơn của mình, hủy đơn khi còn được phép |
| Warehouse Staff | Lập/xác nhận phiếu nhập, xem việc soạn hàng của kho, xác nhận xuất hoặc báo thiếu |
| Admin | Quản lý sản phẩm và kho, điều chỉnh tồn, xem đơn lỗi và lịch sử biến động |

## Luồng nghiệp vụ

### 1. Nhập kho

1. Nhân viên tạo phiếu nhập ở trạng thái `DRAFT`, gồm một hoặc nhiều sản phẩm và số lượng thực nhận.
2. Khi xác nhận phiếu, hệ thống tăng `on_hand` của từng sản phẩm tại kho và ghi `stock_movements` trong cùng giao dịch.
3. Phiếu chuyển sang `POSTED`. Xác nhận lại một phiếu `POSTED` phải bị từ chối, không cộng tồn lần hai.

### 2. Đặt hàng và giữ tồn

1. Khách gửi danh sách sản phẩm, số lượng và idempotency key.
2. Hệ thống chọn một kho đủ **tất cả** dòng hàng theo thứ tự ưu tiên đã cấu hình. Nếu không kho nào đủ, trả lỗi hết hàng và không tạo đơn dở dang.
3. Hệ thống khóa các dòng tồn cần sửa theo thứ tự cố định, tăng `reserved`, tạo `orders`, `order_items`, `stock_reservations` và ghi biến động trong cùng giao dịch.
4. Đơn bắt đầu ở trạng thái `RESERVED`. Cùng key và cùng nội dung yêu cầu trả lại kết quả cũ; cùng key với nội dung khác trả lỗi xung đột.

### 3. Soạn hàng và xuất kho

1. Nhân viên kho nhận `pick_task` của đơn `RESERVED`; đơn chuyển sang `PICKING`.
2. Nếu soạn đủ hàng, nhân viên đánh dấu `READY_TO_DISPATCH`.
3. Khi xác nhận xuất, hệ thống giảm cả `on_hand` và `reserved`, hoàn tất các reservation, ghi biến động và chuyển đơn sang `DISPATCHED` trong cùng giao dịch.
4. Nếu phát hiện thiếu hàng, task chuyển sang `EXCEPTION`; đơn không được tự động xuất. Quản lý kiểm tra và quyết định hủy hoặc xử lý sai lệch.

### 4. Hủy và điều chỉnh tồn

- Hủy đơn trước `DISPATCHED` giải phóng toàn bộ reservation và giảm `reserved`; không giảm `on_hand`.
- Đơn `DISPATCHED` không được hủy trong phiên bản này vì chưa có nghiệp vụ trả hàng.
- Mỗi điều chỉnh tồn phải có người thực hiện và lý do. Không được điều chỉnh để `on_hand < reserved`.

## Trạng thái

```text
Order:      RESERVED -> PICKING -> READY_TO_DISPATCH -> DISPATCHED
               |          |                  
               +----------+-----------------> CANCELLED

Pick task:  PENDING -> IN_PROGRESS -> READY -> COMPLETED
                           |
                           +-> EXCEPTION

Receipt:    DRAFT -> POSTED
```

Chuyển trạng thái chỉ được thực hiện qua các lệnh nghiệp vụ có kiểm tra quyền và điều kiện; không cho phép sửa trực tiếp trường `status` bằng API CRUD.

## Mô hình dữ liệu ban đầu

| Bảng | Thuộc tính chính | Quan hệ |
| --- | --- | --- |
| `users` | `email`, `password_hash`, `role`, `status` | Tạo đơn, phiếu nhập, thao tác kho |
| `products` | `sku`, `name`, `price`, `status` | Một sản phẩm có tồn ở nhiều kho |
| `warehouses` | `code`, `name`, `priority`, `status` | Một kho có nhiều dòng tồn, phiếu nhập, đơn |
| `inventory_balances` | `warehouse_id`, `product_id`, `on_hand`, `reserved` | Duy nhất theo `(warehouse_id, product_id)` |
| `stock_movements` | `warehouse_id`, `product_id`, `on_hand_delta`, `reserved_delta`, `reason`, `reference_type`, `reference_id`, `actor_id` | Lịch sử thay đổi tồn |
| `goods_receipts` | `warehouse_id`, `created_by`, `status`, `posted_at` | Một phiếu có nhiều dòng nhập |
| `goods_receipt_items` | `receipt_id`, `product_id`, `quantity` | Một dòng thuộc một phiếu nhập |
| `orders` | `customer_id`, `warehouse_id`, `status`, `total_amount` | Một đơn thuộc một khách và một kho |
| `order_items` | `order_id`, `product_id`, `quantity`, `unit_price_snapshot` | Một đơn có nhiều dòng hàng |
| `stock_reservations` | `order_item_id`, `warehouse_id`, `quantity`, `status` | Một dòng đơn có một reservation trong phiên bản này |
| `pick_tasks` | `order_id`, `warehouse_id`, `assignee_id`, `status`, `exception_reason` | Một đơn có một task soạn hàng |
| `idempotency_keys` | `user_id`, `key`, `request_hash`, `order_id` | Duy nhất theo `(user_id, key)` |

Khóa chính `id` và thời điểm tạo/cập nhật sẽ được bổ sung trong migration. Các khóa ngoại, unique constraint, check constraint và index được ghi cụ thể trong migration và tài liệu ERD khi triển khai.

Các bảng giao dịch dùng InnoDB và `utf8mb4`; tiền dùng `DECIMAL`, không dùng số thực dấu phẩy động. Đặt unique index trên `(warehouse_id, product_id)` của `inventory_balances` để truy vấn và khóa đúng dòng tồn. Mức cô lập giao dịch và cách dùng `SELECT ... FOR UPDATE` sẽ được chốt bằng integration test đồng thời.

## Bất biến dữ liệu

- `on_hand >= 0`, `reserved >= 0` và `reserved <= on_hand`.
- `available = on_hand - reserved`.
- Mọi thay đổi tồn tạo một `stock_movements` tương ứng trong cùng giao dịch.
- Toàn bộ dòng hàng của một đơn phải được giữ thành công hoặc cùng rollback.
- Mỗi phiếu nhập chỉ được post một lần; mỗi đơn chỉ được dispatch một lần.
- Giá trên `order_items` là giá tại thời điểm đặt hàng, không thay đổi khi giá sản phẩm thay đổi.
- Mọi thay đổi trạng thái phải tuân thủ sơ đồ trạng thái ở trên.

## Kiến trúc dự kiến

```text
api  ->  application  ->  domain
             |               |
             +-> persistence +-> MySQL (InnoDB)

Modules: identity, catalog, inventory, receiving, ordering, fulfillment
```

Mỗi module sở hữu quy tắc nghiệp vụ và dữ liệu của mình; giao tiếp qua service interface rõ ràng. Triển khai trong một ứng dụng Spring Boot để giữ transaction xuyên suốt các luồng quan trọng. Các quyết định như chiến lược khóa tồn kho, thứ tự chọn kho và xử lý idempotency sẽ được ghi trong ADR.

## API dự kiến

| Nhóm | Endpoint chính |
| --- | --- |
| Catalog | `GET /products`, `POST /admin/products`, `PATCH /admin/products/{id}` |
| Warehouse | `GET /warehouses`, `GET /warehouses/{id}/inventory` |
| Receiving | `POST /receipts`, `POST /receipts/{id}/post` |
| Ordering | `POST /orders`, `GET /orders/{id}`, `GET /orders`, `POST /orders/{id}/cancel` |
| Fulfillment | `GET /pick-tasks`, `POST /pick-tasks/{id}/start`, `POST /pick-tasks/{id}/ready`, `POST /pick-tasks/{id}/exception`, `POST /orders/{id}/dispatch` |
| Inventory | `POST /admin/inventory-adjustments`, `GET /admin/stock-movements` |

Đây là bản nháp hợp đồng API; tên endpoint và payload sẽ được chốt trong OpenAPI trước khi triển khai từng module.

## Kiểm thử và tiêu chí hoàn thành

Một bộ JUnit chạy với MySQL thật bằng Testcontainers, tập trung vào sáu tình huống:

1. Xác nhận phiếu nhập hai lần không cộng tồn hai lần.
2. Một dòng đơn hết hàng thì không giữ dở các dòng còn lại.
3. Nhiều yêu cầu đặt cùng lúc không giữ vượt tồn khả dụng.
4. Hủy đơn giải phóng toàn bộ số lượng đã giữ.
5. Xuất kho lặp lại không trừ tồn hai lần.
6. Gửi lại yêu cầu tạo đơn không tạo đơn trùng; dùng cùng key cho nội dung khác trả lỗi.

Nếu còn thời gian, thêm test phân quyền. CI chạy lại chính bộ test này; Docker Compose khởi động ứng dụng và MySQL từ README.
- README chỉ ghi số liệu hiệu năng sau khi đã đo; không đặt trước mục tiêu thành kết quả.

## Kế hoạch 3 tuần — 84 giờ

| Tuần | Thời lượng | Đầu ra |
| --- | --- | --- |
| 1 | 28 giờ | Yêu cầu, ERD, project setup, migration, catalog, kho và nhập hàng |
| 2 | 28 giờ | Đặt đơn, giữ tồn, hủy đơn, idempotency và test cạnh tranh |
| 3 | 28 giờ | Soạn/xuất hàng, xử lý thiếu hàng, test tích hợp, CI, Docker và tài liệu |

Để giữ tiến độ, ưu tiên tính đúng đắn và kiểm thử các luồng chính. Giao diện có thể dùng OpenAPI/Swagger UI cho bản demo đầu tiên.
