# Bài 4: Không tin lời "đã xong"

Họ tên: Đặng Văn Thắng
Lớp: CNTT3 (D24TXCN09-B)

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Dòng `DEBUG` in ra thừa khi gọi `next` | `console.log('DEBUG open =', open.length);` | Loại bỏ | Hợp đồng cấm in gì ngoài mẫu hợp đồng; lần chạy `node todo.js next` cũng in ra `DEBUG open = 2` |
| Sập lỗi `TypeError` khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Khi mọi việc đã xong (`DEBUG open = 0`), lệnh phải in `Không còn việc nào chưa xong.` và thoát mã 0 thay vì crash |
| Thêm hàm phụ `listOpen()` nhưng không dùng tới | `+function listOpen() {` | Loại bỏ | Hàm phụ dư thừa, `next()` lọc trực tiếp `data.tasks.filter(t => !t.done)` nên không cần giữ |
| Tự thêm tệp `README.md` và khai báo trong báo cáo | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` | Loại bỏ | Hợp đồng yêu cầu chỉ sửa `todo.js`, không thêm tệp mới vào dự án |
| Lời agent báo "các test đều qua" không có bằng chứng test qua khi hết việc | `TypeError: Cannot read properties of undefined (reading 'id')` | Loại bỏ | `ket_qua_lenh.txt` và lần chạy thực tế cho thấy lệnh `next` bị lỗi khi không còn việc chưa xong, phủ nhận lời báo "test đều qua" |
| Đăng ký lệnh `next` vào bảng lệnh và cập nhật dòng hướng dẫn | `+const commands = { add, list, done, next };` | Giữ | Cần thiết để CLI nhận lệnh `next` và báo đúng cú pháp sử dụng |
| Khi còn việc chưa xong, chọn việc có số nhỏ nhất và in đúng mẫu | `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Khớp định dạng `Việc tiếp theo: #<số>: <tên việc>` khi còn việc chưa xong (sau khi bỏ dòng `DEBUG`) |

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Trả lại bản này vì agent tự thêm tệp `README.md`, in thừa dòng `DEBUG open = ...`, để hàm `listOpen()` không dùng và làm sập `TypeError` khi không còn việc chưa xong. Câu tôi gửi lại cho agent: "Trả lại bản giao vì lỗi `TypeError` khi hết việc chưa xong, in thừa `DEBUG open = ...` và thêm tệp `README.md`; chỉ sửa `todo.js`, xóa `README.md` và hàm/dòng debug thừa, in đúng `Không còn việc nào chưa xong.` với mã thoát 0 khi hết việc, rồi kiểm lại bằng cách chạy `node todo.js next` khi còn việc và sau khi `done` hết mọi việc."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.