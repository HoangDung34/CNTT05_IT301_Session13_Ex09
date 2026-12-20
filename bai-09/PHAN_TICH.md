# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `is_valid_code` | `code: str` (đã chuẩn hóa) | `True` (bool) | `False` nếu rỗng, sai tiền tố `TX`, không đủ 4-5 chữ số, hoặc chứa ký tự không phải số (Bẫy 3) |
| `register` | `code: str`, `name: str` | `"Đã đăng ký {code}: {name}"` | Chuẩn hóa trước (Bẫy 1); `"Mã không hợp lệ: {code}"` (Bẫy 3); `"Mã đã tồn tại: {code}"` (Bẫy 2) |
| `set_status` | `code: str`, `status: str` | `"{code}: {status}"` | `"Trạng thái không hợp lệ: {status}"` (kiểm trước); `"Không có tài xế {code}"`; đổi trùng hoặc bị từ chối không đổi bộ đếm (Bẫy 4) |
| `lookup` | `code: str` | `"{code} \| {tên} \| {trạng thái}"` | Chuẩn hóa trước (Bẫy 1); `"Không có tài xế {code}"` nếu không tồn tại |
| `count_available` | Không có | `int` (số tài xế đang `"Sẵn sàng"`) | Không duyệt bảng, trả về ngay biến đếm (Bẫy 5) |

## 2. Chạy tay set_status của kịch bản

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---|
| `set_status("TX1001", "Sẵn sàng")` | `Sẵn sàng` | `Nghỉ` | `1` |
| `set_status("tx1002", "Sẵn sàng")` | `Sẵn sàng` | `Sẵn sàng` | `2` |
| `set_status("TX1002", "Đang chở khách")` | `Sẵn sàng` | `Đang chở khách` | `1` |
| `set_status("TX1001", "Sẵn sàng")` | `Sẵn sàng` | `Đang chở khách` | `1` |
| `set_status("TX9999", "Nghỉ")` | `Sẵn sàng` | `Đang chở khách` | `1` |
| `set_status("TX1001", "Bay")` | `Sẵn sàng` | `Đang chở khách` | `1` |

## 3. Giá trị lưu trong HashTable

Lưu mỗi mã dưới dạng một `list` có thể thay đổi trực tiếp: `[tên, trạng_thái]`. Nhờ tham chiếu của `list`, `set_status` chỉ cần lấy ra bằng `get(code)` rồi sửa `driver[1] = status` mà không cần gọi `put` lại.

Minh họa ô (bucket) sau khi đăng ký `TX1001` và `TX1002`:
bucket[i] -> [ ["TX1001", ["Nguyễn Văn An", "Nghỉ"]], ["TX1002", ["Trần Thị Bình", "Nghỉ"]] ]


## 4. Vì sao count_available là O(1)

Dùng biến thành viên `self._available` để cộng/trừ mỗi khi trạng thái chuyển vào/ra `"Sẵn sàng"` trong `set_status`, nên `count_available()` chỉ `return self._available` tốn O(1). Nếu duyệt cả bảng 100.000 tài xế thì 100.000 lần gọi sẽ tốn khoảng $100.000 \times 100.000 = 10^{10}$ phép so sánh, gây quá thời gian 3 giây.

## 5. Kiểm tra mã đã tồn tại

Trong `register`, gọi `self._table.get(code) is not None` để tận dụng hàm băm tìm đúng bucket với chi phí trung bình O(1). Phải gọi `normalize(code)` trước khi kiểm tra để tránh coi `" tx1002 "`, `"Tx1002"` và `"TX1002"` là các khóa khác nhau (tạo mã trùng và sai giá trị băm).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `register(" tx1002 ", "Bình")` | `Đã đăng ký TX1002: Bình` | `Đã đăng ký TX1002: Bình` |
| `register("tx1001", "Cường")` (khi đã có `TX1001`) | `Mã đã tồn tại: TX1001` | `Mã đã tồn tại: TX1001` |
| `register("TX12a4", "X")` | `Mã không hợp lệ: TX12A4` | `Mã không hợp lệ: TX12A4` |
| `set_status("TX1001", "Sẵn sàng")` 2 lần liên tiếp | `count_available() == 1` | `count_available() == 1` |
| `set_status("TX9999", "Bay")` | `Trạng thái không hợp lệ: Bay` | `Trạng thái không hợp lệ: Bay` |
| Đăng ký 100.000 tài xế, đổi 50.000 sang `Sẵn sàng`, gọi `count_available()` 100.000 lần | Hoàn thành < 3 giây, `count_available() == 50000` | Hoàn thành < 3 giây, `count_available() == 50000` |

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `is_valid_code` | O(1) | O(1) |
| `register` |  O(n) | O(1) |
| `set_status` | O(n) | O(1) |
| `lookup` | O(n) | O(1) |
| `count_available` | O(1) | O(1) |
