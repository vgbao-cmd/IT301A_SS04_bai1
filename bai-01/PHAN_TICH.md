# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Lịch sử `bills` là list số nguyên, không hỏi thêm. | In từng hóa đơn từ cũ đến mới, đánh số từ 1, rồi in `Điểm: <p> - Hạng: <hạng>`. Lịch sử mẫu được 51 điểm, hạng Bạc. | Rỗng: `total_points` trả `0`, giao diện in `Chưa có hóa đơn nào.` Mỗi hóa đơn dưới 10.000đ được 0 điểm, đúng 10.000đ được 1 điểm. Một hóa đơn được in như bình thường và tính điểm riêng. |
| 2. Thêm hóa đơn | Số tiền nhập dưới dạng chuỗi, phải đổi được thành số nguyên từ 1.000 đến 5.000.000 đồng, gồm cả hai mốc. | `add_bill` thêm cuối list và trả về số tiền vừa thêm. Giao diện in `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | Số tiền sai: in `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` và giữ nguyên lịch sử. Có thể thêm hóa đơn đầu tiên vào list rỗng. |
| 3. Đếm hóa đơn lớn | Ngưỡng nhập dưới dạng chuỗi; CLI đổi thành số nguyên dương để gọi `count_big`. | Hàm trả số hóa đơn có tiền `>= threshold`. Giao diện in `Có <k> hóa đơn từ <ngưỡng> trở lên.` | Bằng ngưỡng vẫn tính. List rỗng cho 0; một hóa đơn cho 0 hoặc 1 tùy số tiền. Ngưỡng rỗng, không phải số nguyên hoặc không dương: in `Lỗi: Ngưỡng phải là số nguyên dương`. |
| 4. Hóa đơn lớn nhất | List `bills`; không hỏi thêm. | Hàm trả số tiền lớn nhất (`int`). Giao diện in `Hóa đơn lớn nhất: <tiền>`. | Một hóa đơn: trả chính số tiền đó. List rỗng: trả `None` và giao diện in `Chưa có hóa đơn nào.` |
| Menu và 5. Thoát | Lựa chọn từ bàn phím (`str`). | Gọi chức năng tương ứng. Chọn `5` thì in `Cảm ơn quý khách. Hẹn gặp lại!` và thoát. | Nhập chữ, số ngoài 1–5, số thập phân hoặc để trống: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại. |

## 2. Luồng chương trình

1. Gọi `make_bills()` một lần để lấy bản sao lịch sử mẫu và giữ cùng list trong suốt phiên chạy.
2. In menu, đọc lựa chọn. `main.py` nhận dữ liệu và in kết quả; `tich_diem.py` chỉ xử lý list và trả giá trị hoặc báo lỗi.
3. Chọn `1` để xem hóa đơn và tính điểm/hạng, `2` để kiểm tra rồi thêm hóa đơn, `3` để kiểm tra ngưỡng rồi đếm, `4` để tìm hóa đơn lớn nhất.
4. Nhập sai thì báo lỗi và trở về menu. Nếu phép tính vượt giới hạn đệ quy, giao diện cũng báo lỗi và tiếp tục; chức năng thêm sẽ hoàn tác hóa đơn vừa thêm nếu không tính được điểm mới.
5. Chọn `5` để in lời chào và kết thúc vòng lặp.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points` | List rỗng trả `0`. | Cộng `bills[0] // 10000` với `total_points(bills[1:])`. Làm tròn xuống trên từng hóa đơn, không chia sau khi cộng tiền. | Phần đuôi ngắn hơn đúng một hóa đơn, cuối cùng tới list rỗng. |
| `count_big` | List rỗng trả `0`. | Hóa đơn đầu đóng góp `1` nếu `bills[0] >= threshold`, ngược lại là `0`. Cộng với kết quả đếm phần đuôi, giữ nguyên ngưỡng. | Mỗi lần bỏ một hóa đơn, cuối cùng tới list rỗng. |
| `largest` | List rỗng trả `None`; list một phần tử trả số tiền của phần tử đó. | Gọi `largest(bills[1:])` đúng một lần, lưu kết quả rồi so với hóa đơn đầu. | Khi gọi tiếp, list ngắn hơn một phần tử. Với list ban đầu không rỗng, hàm dừng khi còn một hóa đơn. |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

```text
total_points([45000, 120000, 59000]) = 4 + total_points([120000, 59000])
    total_points([120000, 59000])   = 12 + total_points([59000])
        total_points([59000])       = 5 + total_points([])
            total_points([])        = 0

Trả về lần lượt: 0 → 5 → 17 → 21 điểm.
```

Các hàm chỉ đọc hóa đơn đầu và dùng lát cắt `bills[1:]` tạo list mới, nên không thay đổi lịch sử gốc.

## 4. Hội viên có 5.000 hóa đơn

Với `n` hóa đơn, `total_points` và `count_big` cần `n + 1` lời gọi (tính cả lời gọi đầu tiên và lời gọi với list rỗng). `largest` cần `n` lời gọi nếu `n > 0`, vì dừng ở một hóa đơn. Mỗi tầng giữ một khung gọi trong khi chờ tầng bên dưới trả về. Với 5.000 hóa đơn, độ sâu cần khoảng 5.000 tầng, vượt giới hạn đệ quy mặc định của Python (thường khoảng 1.000), nên khi gọi trực tiếp các hàm sẽ gặp `RecursionError` trước khi tới cơ sở.

Ngoài ngăn xếp, các lát cắt còn sao chép `(n - 1) + (n - 2) + ... + 1` tham chiếu nếu có thể chạy tới cơ sở. Vì các lát cắt cùng tồn tại trong khi hàm đi xuống, cả thời gian và bộ nhớ phụ của cách này là `O(n²)`. Bài này giữ đệ quy để luyện tập; với lịch sử lớn trong ứng dụng thật, có thể dùng một vòng lặp với `O(n)` thời gian và `O(1)` bộ nhớ phụ, thay vì tăng giới hạn đệ quy.
