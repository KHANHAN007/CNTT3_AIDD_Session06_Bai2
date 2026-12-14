# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `ℹ tests 11` · `ℹ pass 11` · `ℹ fail 0` (11/11 qua) |
| `npm run check` | `ℹ pass 11` · `ℹ fail 0` · `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` có chữ L hoa và thiếu dấu gạch dưới giữa hai từ. | 6 | `git status --short` liệt kê tệp mới, `npm run check` báo sai tên tệp. |
| Tệp `test/checkList.test.js` phải đặt tên `test/check_list.test.js`. | 6 | `npm run check` báo sai tên tệp test. |
| Đường dẫn `/devices/checkList` phải là `/devices/check-list`. | 7 | `git diff` cho thấy đường dẫn trong `src/server.js`. Cả hai test trong `test/checkList.test.js` cũng gọi đường dẫn sai. |
| Hàm `getCheckList` thiếu tiền tố `on`, có thể đổi thành `onCheckList`. | 8 | `npm run check` báo sai tên hàm xử lý, `git diff` cho thấy `checkList.getCheckList` trong bảng `routes`. |
| Agent đặt `getCheckList` ở `src/routes/checkList.js` thay vì `src/routes/devices.js`. | 8 | Đọc hai tệp route và đối chiếu dòng import mới trong `git diff`. |
| `cleanCode` viết lại việc chuẩn hóa mã của `normalizeCode`. | 4, 10 | So `src/routes/checkList.js` với `src/lib/text.js`. Cả hai viết hoa mã, nhưng `cleanCode` còn xóa khoảng trắng bên trong mã, còn `normalizeCode` chỉ bỏ ở hai đầu. |
| `codeOrder` viết lại việc sắp mã của `compareCode`. | 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js`. Cả hai so phần chữ trước rồi so phần số để LT-2 đứng trước LT-10. |

## Quyết định

Quyết định: Trả lại

Lý do: Cả 11 test đều qua nhưng bước kiểm tên báo 4 lỗi. Đọc mã còn thấy hàm xử lý đặt sai tệp và hai hàm viết lại logic đã có trong thư viện chung.
