# Nhật ký AI - Bài 15

## Mẫu lời giao

Tôi đã tạo hội thoại mới và giao yêu cầu độc lập sau:

> This is a new, independent conversation. Read C:\Users\LENOVO\Desktop\Rikkei\ai_driver\ss5\bai15\AGENTS.md and C:\Users\LENOVO\Desktop\Rikkei\ai_driver\ss5\bai15\docs\design.md only. Do not modify files. Answer in Vietnamese:
>
> 1. Theo quy tắc, lịch sắp tới phải được xử lý thế nào trước khi ngừng phòng?
> 2. API nào được dùng để ngừng phòng và mã HTTP nào phải trả khi vi phạm?
> 3. Khi phòng đã ngừng, người dùng còn đặt lịch mới được không và lịch sử có còn truy cập được không?
>
> Keep each answer concise and based only on those files.

Hội thoại không được phép sửa file và chỉ được đọc `AGENTS.md`, `docs/design.md`.

## Câu trả lời thực tế

1. Phải hủy hết lịch chưa hủy có thời gian bắt đầu sau hiện tại; lịch đã hủy hoặc đã qua không chặn việc ngừng phòng.
2. Dùng `PATCH /api/rooms/:id/deactivate`; mọi hành vi vi phạm trả HTTP `409 Conflict`.
3. Không thể đặt lịch mới vào phòng đã ngừng; lịch sử vẫn truy cập qua `GET /api/rooms/:id/history`.

## Đối chiếu

| Câu | Kết quả |
|---|---|
| 1 | Đạt: agent nêu đúng lịch sắp tới chưa hủy và lịch đã qua/đã hủy |
| 2 | Đạt: agent nêu đúng endpoint và HTTP 409 |
| 3 | Đạt: agent nêu đúng chặn đặt mới và truy cập lịch sử |

## Thao tác dựng

Hướng dẫn giao việc được thể hiện trong thiết kế và quy tắc dự án:

> Dựng thao tác ngừng sử dụng phòng theo docs/design.md; giữ lịch, hiển thị xác nhận bằng dialog, cập nhật trạng thái ở backend và tự kiểm ba cách phá.

## Ba lần thử

1. Gọi trực tiếp `PATCH /api/rooms/1/deactivate` sau khi phòng đã ngừng: HTTP 409, thông báo `Phòng đã ngừng sử dụng`.
2. Tải lại web sau khi ngừng `Phòng Sen`: trạng thái `inactive` vẫn được giữ; giao diện không còn nút đặt phòng.
3. Gửi `POST /api/bookings` với `roomId=1`: HTTP 409, thông báo `Phòng đã ngừng sử dụng`; giao diện không thể đặt được.

## Bằng chứng

- Ảnh trước khi ngừng: [evidence/before-stop-room.png](evidence/before-stop-room.png)
- Ảnh modal xác nhận: [evidence/confirmation-modal.png](evidence/confirmation-modal.png)
- Ảnh sau khi ngừng: [evidence/after-stop-room.png](evidence/after-stop-room.png)
- Ảnh sau khi tải lại: [evidence/after-reload.png](evidence/after-reload.png)
- Kết quả API: [evidence/api-test.txt](evidence/api-test.txt)
