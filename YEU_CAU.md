# Yêu cầu: lệnh `undone`

Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, chuyển việc đó về trạng thái chưa xong (`[ ]`) và in `Đã mở lại #<số>: <tên việc>`.

Bối cảnh: App Todo dòng lệnh chạy bằng Node 22 (JavaScript, chỉ dùng mô-đun có sẵn của Node). Tệp chạy chính là `todo.js` ở thư mục gốc, hiện có ba lệnh `add "<tên việc>"`, `list`, và `done <số>`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`. Khi chạy `list`, mỗi việc in dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong). Khi lệnh lỗi, app in một dòng nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên tệp hay cấu trúc lưu của `todos.json`. Chỉ đổi trạng thái đúng việc được chỉ định, các việc khác giữ nguyên. Không làm thay đổi hành vi của ba lệnh cũ `add`, `list`, `done`.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong (`[x]`) và #2 "Gửi lịch demo" đã xong (`[x]`): chạy `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` (mã thoát 0); chạy `node todo.js list` hiện `#1 [ ] Đặt phòng họp` và `#2 [x] Gửi lịch demo` (việc #2 giữ nguyên).
- Thiếu số: chạy `node todo.js undone` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Số không hợp lệ: chạy `node todo.js undone abc` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Số không có trong danh sách: với danh sách chỉ có việc #1 và #2, chạy `node todo.js undone 99` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Việc chưa xong: với việc #1 đang ở trạng thái `[ ]`, chạy `node todo.js undone 1` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Ba lệnh cũ giữ nguyên: chạy `node todo.js add "Viết báo cáo"`, `node todo.js done 3`, `node todo.js list` in đúng mẫu và cập nhật đúng như hợp đồng hiện tại.
