# Kết quả bài 15

## 1. Quyết định nghiệp vụ

- Lịch sắp tới là lịch chưa hủy và có thời điểm bắt đầu sau giờ hiện tại theo múi giờ Việt Nam.
- Phòng không được ngừng nếu còn lịch sắp tới chưa hủy.
- Lịch đã hủy và lịch đã qua không chặn ngừng phòng.
- Khi ngừng thành công, cập nhật `status` và `deactivated_at`; không xóa phòng hoặc booking.
- Phòng ngừng vẫn cho xem lịch sử.

Lựa chọn này bảo toàn lịch khách đang chờ mà vẫn cho phép ngừng khi không còn lịch sắp tới. Nếu hủy dòng hoặc ép ngừng, kế toán và người đặt có thể mất bằng chứng. Dò khóa cũng nằm ở backend nên modal không phải là nơi bảo vệ duy nhất.

## 2. Thiết kế

Tài liệu chi tiết và hai sơ đồ Mermaid: [docs/design.md](docs/design.md).

Quy tắc dài hạn được cập nhật trong [AGENTS.md](AGENTS.md).

## 3. Ba cách phá

| Cách thử | Thao tác | Kết quả mong đợi | Kết quả thực tế | Bằng chứng |
|---|---|---|---|---|
| Gọi API trực tiếp | Gửi `PATCH /api/rooms/1/deactivate` lần hai | Trả 409 | Trả 409 `{"error":"Phòng đã ngừng sử dụng"}` | [evidence/api-test.txt](evidence/api-test.txt) |
| Tải lại trang | Reload `http://localhost:5190` sau khi ngừng Phòng Sen | Trạng thái inactive vẫn giữ; không có nút đặt | Phòng Sen vẫn **Đã ngừng sử dụng**, chỉ còn nút **Lịch sử** | [evidence/after-reload.png](evidence/after-reload.png) |
| Đặt vào phòng đã ngừng | Gửi `POST /api/bookings` với `roomId=1` | Backend trả 409 | Trả 409 `{"error":"Phòng đã ngừng sử dụng"}` | [evidence/api-test.txt](evidence/api-test.txt) |

Tải lại trang không làm mất trạng thái vì trạng thái được lưu trong bảng `rooms`; giao diện tải lại từ `GET /api/rooms` và khóa đặt theo `status`.

## 4. Nhật ký

Xem [ai-log.md](ai-log.md).
