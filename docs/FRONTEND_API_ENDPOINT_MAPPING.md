# BẢNG ĐỐI CHIẾU ROUTE API GATEWAY CHO FRONTEND
## (FRONTEND API ENDPOINT MAPPING)

> **Trạng thái triển khai (2026-10-31):** ✅ Đã đối chiếu với `src/Services/Gateway/Gateway/appsettings.json` và controller hiện tại của 9 service. Các endpoint từng được ghi trong tài liệu cũ nhưng không tồn tại đã bị xóa.
> **Nguồn sự thật:** `src/Services/Gateway/Gateway/appsettings.json`, `src/Services/*/*.Api/Controllers/**`, `docs/api/README.md`.
> **Cập nhật lần cuối:** 2026-10-31.

Frontend chỉ gọi một địa chỉ duy nhất: **`http://localhost:8080`** (hoặc domain Gateway khi deploy). Không gọi trực tiếp `8001`-`8009`.

---

## 1. QUY ƯỚC CHUNG

- Route bộ sưu tập dùng danh từ số nhiều: `/api/v1/users`, `/api/v1/products`, `/api/v1/orders`, `/api/v1/wallets`.
- Ngoại lệ contextual singleton: `/api/v1/me` và `/api/v1/auth`.
- Response bọc trong `ApiResponse<T>` hoặc `ApiResponse<PagedData<T>>`.
- Xóa hoặc thao tác không có body trả `204 NoContent`.
- JSON dùng `camelCase`; enum trả chuỗi `PascalCase`, ví dụ `"PendingPayment"`, `"Active"`, `"Delivered"`.
- Lỗi dùng `errorCode` `SCREAMING_SNAKE_CASE` và `message` tiếng Anh sentence case.

Chi tiết envelope và mã lỗi xem tại [docs/api/README.md](api/README.md).

---

## 2. BẢNG ROUTE THEO MODULE

Bảng dưới đây là các tiền tố Gateway đang chuyển tiếp thật. Route con cụ thể xem trong file API tương ứng.

| Module | Tiền tố qua Gateway | Service đích | Tài liệu chi tiết |
|:---|:---|:---|:---|
| Xác thực | `/api/v1/auth/**` | User `8001` | [A_Active/User](api/A_Active/User/) |
| Hồ sơ cá nhân | `/api/v1/me/**` | User `8001` | [A_Active/User](api/A_Active/User/) |
| Người dùng | `/api/v1/users/**` | User `8001` | [A_Active/User](api/A_Active/User/) |
| Người bán | `/api/v1/sellers/**` | User `8001` | [A_Active/User](api/A_Active/User/) |
| Quản trị người dùng | `/api/v1/admin/users/**` | User `8001` | [A_Active/User](api/A_Active/User/) |
| Vai trò và quyền | `/api/v1/admin/roles/**` | User `8001` | [A_Active/User](api/A_Active/User/) |
| Hồ sơ đăng ký Seller | `/api/v1/admin/seller-registrations/**` | User `8001` | [A_Active/User](api/A_Active/User/) |
| Sản phẩm | `/api/v1/products/**` | Catalog `8002` | [A_Active/Catalog](api/A_Active/Catalog/) |
| Danh mục | `/api/v1/categories/**` | Catalog `8002` | [A_Active/Catalog](api/A_Active/Catalog/) |
| Biến thể sản phẩm | `/api/v1/variants/**` | Catalog `8002` | [A_Active/Catalog](api/A_Active/Catalog/) |
| Hình ảnh sản phẩm | `/api/v1/images/**` | Catalog `8002` | [A_Active/Catalog](api/A_Active/Catalog/) |
| Sản phẩm người bán | `/api/v1/seller/products/**` | Catalog `8002` | [A_Active/Catalog](api/A_Active/Catalog/) |
| Giỏ hàng | `/api/v1/carts/**` | Commerce `8003` | [B_none/Commerce](api/B_none/Commerce/) |
| Đơn hàng | `/api/v1/orders/**` | Commerce `8003` | [B_none/Commerce](api/B_none/Commerce/) |
| Nhật ký | `/api/v1/logs/**` | Log `8004` | [B_none/Log](api/B_none/Log/) |
| Đấu giá | `/api/v1/auctions/**` | Auction `8005` | [B_none/Auction](api/B_none/Auction/) |
| Vận đơn | `/api/v1/shipments/**` | Fulfillment `8006` | [B_none/Fulfillment](api/B_none/Fulfillment/) |
| Kho bãi | `/api/v1/warehouses/**` | Fulfillment `8006` | [B_none/Fulfillment](api/B_none/Fulfillment/) |
| Tồn kho | `/api/v1/inventories/**` | Fulfillment `8006` | [B_none/Fulfillment](api/B_none/Fulfillment/) |
| Thông báo | `/api/v1/notifications/**` | Notification `8007` | [B_none/Notification](api/B_none/Notification/) |
| Quản trị thông báo | `/api/v1/admin/notifications/**` | Notification `8007` | [B_none/Notification](api/B_none/Notification/) |
| Ví và giao dịch | `/api/v1/wallets/**` | Wallet `8008` | [B_none/Wallet](api/B_none/Wallet/) |
| Quản trị ví | `/api/v1/admin/wallets/**` | Wallet `8008` | [B_none/Wallet](api/B_none/Wallet/) |
| Giám sát sức khỏe | `/api/v1/healthcheck/**` | CheckHeal `8009` | [B_none/CheckHeal](api/B_none/CheckHeal/) |

---

## 3. NHỮNG ROUTE FRONTEND CẦN LƯU Ý

### 3.1. Route chưa được Gateway chuyển tiếp

Các route dưới đây có trong controller nhưng chưa có trong `appsettings.json` của Gateway, nên gọi qua `8080` sẽ nhận `404`:

- `/api/v1/checkouts/**` (Commerce)
- `/api/v1/sub-orders/**` (Commerce)
- `POST /api/v1/sub-orders/{subOrderId}/cancel`: hủy trước khi seller xác nhận. Đơn trả trước được hoàn toàn bộ số đã trả vào Ví Nexus, gồm phí ship. Xem `refundStatus` và `refundTransactionId` để phân biệt đang xử lý và đã hoàn.
- `GET /api/v1/admin/sub-orders/revenue-summary` (Commerce): tiền đã quyết toán vào ví seller theo bộ lọc đơn, cùng tổng số người dùng, lượt dùng và tiền giảm từ voucher sàn trên toàn hệ thống.
- `GET /api/v1/admin/wallets/ledger/cash-flow` (Wallet): dòng tiền theo kỳ, số dư giữ hộ, phí đã ghi có, số dư ròng sàn (`platformNetRevenueBalance`, có thể âm), tiền hệ thống đang giữ (`custodyBalance`), lệnh seller đã rút, phần cọc và tiền trả thêm, cùng phân bổ GHN giả lập.
- `GET /api/v1/admin/sub-orders/shipping-expenses` (Commerce): chi GHN giả lập cho COD và đơn quyết toán cũ, cùng phân bổ hiện tại cho seller, sàn, GHN và voucher trên đơn trả trước đang chờ quyết toán.
- `GET /api/v1/admin/sub-orders/auction-orders` liệt kê đơn đấu giá cho Admin, lọc theo mã đơn hoặc tên sản phẩm và phân trang tại Commerce. Chi tiết dùng `GET /api/v1/auction-orders/{auctionOrderId}`.
- `/api/v1/admin/auctions/**` (Auction)
- `/api/v1/bids/**` (Auction)
- `/api/v1/reviews/**` (User)
- `/api/v1/reports/**` (User)

Frontend cần các route này thì phải bổ sung route YARP trước.

### 3.2. Thông báo kết quả đấu giá

FE kết nối `/hubs/notifications` bằng JWT của người dùng. Sự kiện SignalR `NotificationCreated` yêu cầu FE tải lại hộp thư ở `GET /api/v1/notifications/me`. Khi mất kết nối, FE tiếp tục đối soát hộp thư.

`GET /api/v1/auctions/{id}/result` trả thông tin hạng nhì cho người nhận lời mời và seller. Người về nhì chỉ dùng `POST /api/v1/auctions/{id}/second-chance/decline` sau khi nhận lời mời đang mở. Seller có thể dùng route này để tắt chuyển lượt khi đang chờ người thắng.

### 3.3. Tra cứu Swagger UI tập trung trên Gateway

- Gateway cung cấp giao diện Swagger UI tại **`http://localhost:8080/swagger`**.
- Mặc định mở tài liệu `Gateway (Edge)` (`/swagger/v1/swagger.json`).
- Để xem hợp đồng API chi tiết của từng phân hệ, chọn phân hệ tương ứng ở menu góc trên bên phải:
  - **Catalog Service**: `/swagger/downstream/catalog/swagger.json`
  - **User Service**: `/swagger/downstream/user/swagger.json`
  - **Commerce / Auction / Fulfillment / Notification / Wallet / Log / CheckHeal**.
- Lưu ý: Microservice đích cần đang chạy ở cổng nội bộ tương ứng (`8001`-`8009`) để Gateway tổng hợp được tài liệu Swagger thời gian thực.

### 3.3. Route liên service đi qua Gateway

Trong giai đoạn Internal API tạm khóa, một số lời gọi service-to-service dùng route công khai và đi qua Gateway như API thường:

- `POST /api/v1/notifications/email/otp`
- `POST /api/v1/notifications/email/send`
- `POST /api/v1/wallets/checkout/direct`
- `POST /api/v1/inventories/initialize`
- `GET /api/v1/inventories/{skuId}`
- `POST /api/v1/logs/batch`

Đây là các route nội bộ. Frontend không nên gọi. Chi tiết xem [SERVICE_CONNECTIVITY_GUIDE.md](SERVICE_CONNECTIVITY_GUIDE.md).

---

### Lọc nhiều danh mục

- `GET /api/v1/products`, `GET /api/v1/products/search` và `GET /api/v1/auctions` nhận tham số `categoryIds` lặp lại và lọc theo bất kỳ ID nào đã chọn. Hai route sản phẩm vẫn nhận `categoryId` như trước.
- Danh sách đấu giá dùng `keyword` cho tên sản phẩm cùng các bộ lọc trạng thái và sắp xếp. Frontend gửi ID của các mục được tick trong cây danh mục.

- `GET /api/v1/sellers/{sellerId}/auction-statistics` trả thêm `totalAuctions` và `runningAuctions`. Các thẻ thống kê mở danh sách `GET /api/v1/auctions?sellerId=…` với trạng thái tương ứng.

## 4. MÃ LỖI FRONTEND CẦN XỬ LÝ

| HTTP | errorCode | Khi nào |
|:---:|:---|:---|
| `400` | `VAL_INVALID_INPUT` | Dữ liệu body sai định dạng hoặc thiếu trường bắt buộc |
| `400` | `VAL_INVALID_ARGUMENT` | Query hoặc route parameter không parse được |
| `401` | `UNAUTHORIZED` | Thiếu hoặc sai JWT |
| `403` | `FORBIDDEN` | Không có quyền trên tài nguyên |
| `403` | `FORBIDDEN_HEADER_SPOOFING` | Client tự gửi header `x-user-*` hoặc `x-internal-service-key` |
| `404` | `*_NOT_FOUND` | Không tìm thấy tài nguyên, hoặc Gateway thiếu route |
| `409` | `*_ALREADY_EXISTS` | Xung đột trạng thái hoặc dữ liệu trùng |
| `429` | `RATE_LIMIT_EXCEEDED` | Vượt giới hạn OTP hoặc đăng nhập |
| `500` | `INTERNAL_SERVER_ERROR` | Lỗi không mong đợi |
| `503` | `SERVICE_UNAVAILABLE` | Downstream không sẵn sàng |

---

## 5. ĐỒNG BỘ KHI THÊM ENDPOINT

1. Thêm action vào controller của service, đúng route số nhiều.
2. Thêm route YARP vào `src/Services/Gateway/Gateway/appsettings.json`.
3. Viết hoặc cập nhật file trong `docs/api/B_none/{Service}/`.
4. Cập nhật bảng module trong tài liệu này nếu có tiền tố mới.
5. Cập nhật `docs/SERVICE_CONNECTIVITY_GUIDE.md` nếu có lời gọi liên service mới.

- `POST /api/v1/auction-orders/{auctionOrderId}/pay?paymentMethod=Stripe` (Commerce) mở Stripe Checkout cho đơn đấu giá. Dùng `paymentUrl` khi phản hồi còn ở `PendingPayment`. Bỏ query để dùng Ví Nexus.
