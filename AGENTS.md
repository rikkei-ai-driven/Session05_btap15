# Ứng dụng đặt phòng

- Dự án dùng React và Vite.
- API chạy ở cổng 5191.

## Giao diện

- Dùng màu chính `#b3121b`.
- Hiển thị ngày theo mẫu “Thứ Hai, 14/12”.
- Không dùng hộp thoại `confirm()`.

## Đặt phòng

- Khi hủy lịch, ghi `cancelled_at` và giữ lại dòng dữ liệu.
- Khi trùng giờ trong cùng một phòng, trả mã HTTP 409.
- Không xóa phòng đã từng có lịch.


## Quy tắc ngừng sử dụng phòng

- Không xóa phòng vật lý; cập nhật `status = 'inactive'` và `deactivated_at`.
- Không xóa hoặc thay đổi bản ghi lịch khi ngừng phòng, kể cả lịch đã hủy.
- Từ chối ngừng phòng nếu còn lịch chưa hủy có thời gian bắt đầu sau thời điểm hiện tại.
- Quy tắc trên được đánh giá ở backend với múi giờ Việt Nam (UTC+7); không chỉ tin vào nút trên giao diện.
- Phòng đã ngừng không xuất hiện trong danh sách phòng có thể đặt và không nhận `POST /api/bookings`.
- Luôn trả HTTP 409 cho hành vi vi phạm (phòng còn lịch sắp tới, phòng đã ngừng hoặc đặt vào phòng đã ngừng).
- Hiển thị modal xác nhận bằng phần tử `<dialog>`, không dùng `confirm()`.
- Nút “Ngừng sử dụng” chỉ xuất hiện cho phòng đang hoạt động.
- Dữ liệu lịch cũ vẫn truy vấn được qua `GET /api/rooms/:id/history`.