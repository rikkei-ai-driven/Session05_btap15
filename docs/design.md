# Thiết kế: Ngừng sử dụng phòng

## Quyết định về lịch sắp tới

Quyết định: không cho ngừng phòng khi còn ít nhất một lịch chưa hủy có thời gian bắt đầu sau thời điểm hiện tại.

Lý do:

- Tránh làm mất hoặc vô hiệu một lịch khách hàng đã đặt nhưng vẫn chưa tới.
- Giữ thay đổi có thể hoàn tác ở cấp giao diện: người dùng phải hủy lịch sắp tới trước.
- Backend kiểm tra lại để người dùng không thể bỏ qua modal hoặc gọi API trực tiếp.
- Lịch đã hủy và lịch đã qua không chặn ngừng phòng.

## Màn hình

1. Trên thẻ phòng đang hoạt động có nút **Ngừng sử dụng**.
2. Nhấn nút mở modal xác nhận.
3. Modal nêu rõ phòng sẽ không nhận lịch mới và lịch sử vẫn được giữ.
4. Người dùng có thể chọn **Quay lại** hoặc **Ngừng sử dụng**.
5. Khi thành công, thẻ phòng chuyển sang trạng thái **Đã ngừng sử dụng**; nút đặt phòng biến mất.
6. Nút **Lịch sử** vẫn hoạt động cho phòng đã ngừng.

Không dùng `confirm()`; chỉ dùng modal `<dialog>`.

## Dữ liệu

### Bảng `rooms`

- `status`: `active` hoặc `inactive`.
- `deactivated_at`: thời điểm ngừng; `NULL` khi đang hoạt động.
- Không xóa dòng phòng.

### Bảng `bookings`

- Không thay đổi booking khi ngừng phòng.
- `cancelled_at` vẫn giữ nguyên: `NULL` nếu chưa hủy, có giá trị nếu đã hủy.
- Lịch cũ và lịch đã hủy không được xóa.

## API

| Phương thức | Đường dẫn | Vai trò |
|---|---|---|
| `PATCH` | `/api/rooms/:id/deactivate` | Ngừng phòng nếu không còn lịch sắp tới chưa hủy |
| `GET` | `/api/rooms/:id/history` | Trả toàn bộ lịch của phòng |
| `POST` | `/api/bookings` | Từ chối nếu phòng thuộc trạng thái `inactive` |
| `GET` | `/api/rooms` | Trả cả trạng thái để giao diện khóa thao tác đặt |

Phản hồi lỗi nghiệp vụ dùng HTTP `409 Conflict`.

## Sơ đồ luồng dữ liệu

```mermaid
flowchart TD
    A[Người dùng nhấn Ngừng sử dụng] --> B[Chọn trang đang hoạt động]
    B --> C{Mở modal xác nhận}
    C -->|Quay lại| D[Không gọi API]
    C -->|Xác nhận| E[PATCH /api/rooms/:id/deactivate]
    E --> F{Phòng tồn tại và đang active?}
    F -->|Không| G[409 Conflict]
    F -->|Có| H{Còn lịch chưa hủy và sắp tới?}
    H -->|Có| G
    H -->|Không| I[Cập nhật status và deactivated_at]
    I --> J[200 OK trả phòng mới]
    J --> K[Giao diện bỏ nút đặt và đánh dấu đã ngừng]
```

## Luồng tải lại và phòng ngừng

```mermaid
flowchart LR
    A[Tải lại trang] --> B[GET /api/rooms]
    B --> C{status inactive?}
    C -->|Có| D[Không hiển thị nút đặt]
    C -->|Không| E[Hiển thị nút đặt]
    F[POST /api/bookings với room inactive] --> G[Backend kiểm tra status]
    G -->|inactive| H[409 Phòng đã ngừng sử dụng]
    G -->|active| I[Tiếp tục kiểm tra trùng giờ]
```
