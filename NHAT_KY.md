# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Tô Anh Tuấn
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (xin duyệt từng lệnh terminal và thay đổi tệp)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js done 1`, `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in khác biệt nào (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 17 +++++++++++++++--` (`1 file changed, 15 insertions(+), 2 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi agent thêm lệnh `undone` | Đạt 8/8 tình huống: lệnh cũ chạy đúng, `undone` mở lại đúng việc được chỉ định, `list` hiện lại `[ ]`, và cả 4 trường hợp lỗi đều in 1 dòng lý do, thoát mã 1, giữ nguyên dữ liệu |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | `git status --short` chỉ hiện `M todo.js`; `git diff --stat` cho thấy chỉ sửa 1 tệp `todo.js` (+15 dòng, -2 dòng), không tạo tệp lạ, không cài gói npm, không đụng các hàm `add`, `list`, `done` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone abc`, `node todo.js undone 2` rồi `node todo.js done 1` để so bản lưu | `undone 1` in `Đã mở lại #1: Đặt phòng họp` và `list` hiện `#1 [ ] Đặt phòng họp`, `#2 [ ] Gửi lịch demo`; `undone abc` in `Số việc không hợp lệ: "abc".` (mã thoát 1); `undone 2` in `Việc #2 chưa được đánh dấu xong.` (mã thoát 1); `ban_sau.txt` trùng khớp hoàn toàn `ban_luu.txt` |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` mới trong `todo.js` xử lý đủ mở lại việc và 4 trường hợp lỗi | Giữ | Đạt 8/8 tình huống ở `kiem_tra.js` và chạy tay đúng mẫu đầu ra, mã thoát 1, giữ nguyên `todos.json` khi lỗi |
| Dòng hướng dẫn cách dùng trong `todo.js` được cập nhật thêm `\| undone <số>` | Giữ | Phản ánh đúng lệnh mới, không ảnh hưởng các lệnh cũ `add`, `list`, `done` |
| Không thấy chỗ hỏng hay tệp thừa ngoài `todo.js` | Giữ | `git status --short` chỉ có `M todo.js`, `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không có sai khác |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không
