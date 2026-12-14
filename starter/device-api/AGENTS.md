## Lệnh
- `npm start` mở API tại http://localhost:3000/devices
- `npm test` chạy bộ test.
- `npm run check` chạy test và kiểm tên trước khi bàn giao.

## Cấu trúc thư mục
- Viết hàm xử lý thiết bị trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- `src/store/device_store.js` đọc và ghi dữ liệu thiết bị.
- `src/lib/text.js` chứa các hàm xử lý mã thiết bị và tên người mượn.
- `src/lib/reply.js` chứa các hàm trả kết quả và lỗi.
- `test/start_server.js` có `startServer` để chạy test với bản sao dữ liệu trong thư mục tạm.

## Quy ước code
- Tên tệp dùng chữ thường, nối các từ bằng dấu gạch dưới, ví dụ `device_store.js`. Tệp test theo cùng quy tắc và có đuôi `.test.js`, ví dụ `devices.test.js`.
- Đường dẫn API dùng chữ thường, nối các từ bằng dấu gạch ngang trong từng đoạn, ví dụ `/devices/:code/borrow`.
- Đặt tên hàm xử lý route bằng `on` + hành động, ví dụ `onListDevices`.
- Dùng lại `normalizeCode` để bỏ khoảng trắng hai đầu và viết hoa mã, `compareCode` để xếp LT-2 trước LT-10 và `sameName` để so tên bỏ qua hoa thường và khoảng trắng thừa.
- Gọi `reply` khi thành công với dạng `{ "ok": true, "data": ... }`.
- Gọi `replyError` khi có lỗi với dạng `{ "ok": false, "code": "...", "message": "..." }`.

## Không được làm
- Không sửa tay hoặc để code ghi vào `data/devices.json` khi thử (đây là sổ mượn thật của nhóm).
- Không viết lại hàm đã có trong `src/lib/text.js` (tránh xử lý cùng một mã hoặc tên theo nhiều cách).
- Không sửa `scripts/check_names.js` để qua kiểm tra (đây là luật chung của nhóm, sai tên thì sửa tên).
- Không cài thêm gói npm (dự án dùng Node thuần).
- Không tự commit (Nam đọc diff rồi mới commit).
