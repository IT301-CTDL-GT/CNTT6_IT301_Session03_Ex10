# Phân tích: định dạng tiền

## 1. Input / Output

| Hàm | Đầu vào | Kết quả |
|---|---|---|
| `format_money(amount)` | `amount`: số nguyên, có thể âm | Chuỗi tiền có dấu chấm mỗi ba chữ số. Số dưới `1000` giữ nguyên; số âm có dấu `-` ở đầu; nhóm sau nhóm đầu luôn đủ ba chữ số. Ví dụ: `1005` → `"1.005"`, `-1500000` → `"-1.500.000"`. |
| `receipt_line(name, amount)` | `name`: chuỗi; `amount`: số nguyên | Dòng biên lai, tên được bỏ khoảng trắng thừa. Tên rỗng hoặc chỉ có khoảng trắng thành `Không rõ người nhận`. |

## 2. Đệ quy và cách xử lý

- **Cơ sở:** nếu số không âm nhỏ hơn `1000`, trả về `str(amount)`.
- **Ghép kết quả:** định dạng `amount // 1000`, nối dấu chấm và nhóm cuối `amount % 1000`, đệm nhóm cuối đủ ba chữ số.
- **Tiến về cơ sở:** mỗi lần gọi chia số cho `1000`, bỏ ba chữ số cuối.
- **Số âm:** xử lý trước khi chia nhóm bằng cách thêm `-` rồi định dạng trị tuyệt đối. Nhờ vậy dấu trừ không lọt vào giữa các nhóm.

### Chạy tay `format_money(1005000)`

| `amount` | Phần đầu | Ba chữ số cuối | Kết quả |
|---:|---:|---:|---|
| `1005000` | `1005` | `000` | `format_money(1005) + ".000"` → `"1.005.000"` |
| `1005` | `1` | `005` | `format_money(1) + ".005"` → `"1.005"` |
| `1` | — | — | `"1"` (cơ sở) |

Không đệm nhóm cuối gây lỗi: `1005 % 1000` là `5`, khiến `"1.5"` thay vì `"1.005"`; nhóm `0` cuối cũng phải viết thành `"000"`.

Với số có `d` chữ số, số lời gọi kể cả cơ sở là `ceil(d / 3)`; ví dụ 7 chữ số cần 3 lời gọi. Số âm có thêm một lời gọi để xử lý dấu. Tiền thông thường không đáng lo `RecursionError`, vì mỗi lời gọi xử lý ba chữ số.

Có thể đổi số thành chuỗi rồi chèn dấu chấm từ phải sang bằng vòng lặp, không cần đệ quy. Cách đó dễ xử lý từng ký tự và không tăng độ sâu ngăn xếp, nhưng cần vòng lặp và xử lý dấu riêng; bài này yêu cầu đệ quy.

## 3. Bộ dữ liệu thử

| Đầu vào | Mong đợi | Chạy thật |
|---|---|---|
| `format_money(0)` | `"0"` | `"0"` |
| `format_money(950)` | `"950"` | `"950"` |
| `format_money(1005)` | `"1.005"` | `"1.005"` |
| `format_money(1000005)` | `"1.000.005"` | `"1.000.005"` |
| `format_money(-1500000)` | `"-1.500.000"` | `"-1.500.000"` |
| `format_money(2500000000)` | `"2.500.000.000"` | `"2.500.000.000"` |
| `receipt_line("  Nguyễn   Văn An ", 1005000)` | `"Chuyển tiền cho Nguyễn Văn An: 1.005.000đ"` | `"Chuyển tiền cho Nguyễn Văn An: 1.005.000đ"` |
| `receipt_line("   ", 20000)` | `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` | `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` |

## 4. Độ phức tạp

Độ sâu đệ quy là `O(d)`, với `d` là số chữ số. Do chuỗi Python bất biến, phép nối ở mỗi mức sao chép chuỗi đang có; tổng thời gian là `O(d²)`. Vì `d = O(log n)` với giá trị `n > 0`, có thể viết tương đương là thời gian `O((log n)²)` và độ sâu `O(log n)`.
