# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Nhập tiền gửi & lãi suất) | Tiền gửi (`str`, nguyên từ `1.000.000` đến `10.000.000.000`), lãi suất (`str`, `0` đến `20` `%/năm`, tối đa 2 chữ số thập phân) | Lưu `principal`, `rate_bp` và in `Đã lưu: gửi <tiền>, lãi <lãi>%/năm.` | **Bẫy 4 (nhập sai):** in `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000` hoặc `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân`; giá trị cũ (nếu có) giữ nguyên. |
| 2 (Số dư sau `n` tháng) | Số tháng (`str`, nguyên từ `1` đến `600`) | In `Sau <n> tháng: <tiền>` | Chưa qua chức năng 1: in `Chưa nhập tiền gửi và lãi suất (chức năng 1).`. **Bẫy 4:** nhập sai số tháng in `Lỗi: Số tháng phải là số nguyên từ 1 đến 600`. |
| 3 (Số tháng đạt mục tiêu) | Số tiền mục tiêu (`str`, nguyên từ `1.000.000` đến `10.000.000.000`) | In `Cần <k> tháng để đạt <tiền>.` (**Bẫy 3:** nếu `target <= principal` thì `k = 0`) | Chưa qua chức năng 1: nhắc nhập ở chức năng 1. **Bẫy 1 (lãi 1 tháng = 0):** in `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`. **Bẫy 2 (> 600 tháng):** in `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`. **Bẫy 4 (tiền mục tiêu sai):** báo lỗi `parse_money`. |
| 4 (Bảng cuối mỗi năm) | Số năm (`str`, nguyên từ `1` đến `50`) | In từng dòng `Năm <i>: <tiền>` từ năm `1` đến `years` | Chưa qua chức năng 1: nhắc nhập ở chức năng 1. **Bẫy 4:** nhập sai số năm in `Lỗi: Số năm phải là số nguyên từ 1 đến 50`. |
| 5 & Menu | `choice` (`str`: `"1"`–`"5"`) | Gọi chức năng 1–4; chọn `"5"` in `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` và dừng | **Bẫy 4 (menu sai):** in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại. |

## 2. Luồng chương trình

```text
Khởi tạo principal = None, rate_bp = None
Lặp vô hạn:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        Thử đọc và parse_money(tiền gửi), parse_rate(lãi suất)
        Thành công -> gán principal, rate_bp và in "Đã lưu: ..."
        Bắt ValueError -> in "Lỗi: <thông báo>"
    Ngược lại nếu choice thuộc {"2", "3", "4"}:
        Nếu principal hoặc rate_bp là None -> in "Chưa nhập tiền gửi và lãi suất (chức năng 1)." và lặp tiếp
        Thử thực hiện:
            Nếu choice == "2": đọc months (1..600), gọi balance_after, in "Sau <n> tháng: ..."
            Nếu choice == "3": đọc target bằng parse_money, gọi months_to_reach, in "Cần <k> tháng để đạt <tiền>."
            Nếu choice == "4": đọc years (1..50), gọi yearly_table, in từng dòng "Năm <i>: ..."
        Bắt ValueError -> in "Lỗi: <thông báo>"
    Ngược lại nếu choice == "5":
        In "Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after` | `months <= 0` -> trả về `principal` | Tính `interest = principal * rate_bp // 120000`, gọi `balance_after(principal + interest, rate_bp, months - 1)` | Tham số `months` giảm đi `1` sau mỗi lời gọi (khi chạy từ `1..600`), chắc chắn chạm `months <= 0` sau hữu hạn bước (kể cả khi `interest == 0`). |
| `months_to_reach` | `principal >= target` -> trả về `months`; `months >= 600` -> báo `ValueError("Cần hơn 600 tháng để đạt mục tiêu")`; `interest <= 0` -> báo `ValueError("Số dư không tăng, không bao giờ đạt mục tiêu")` | Cộng lãi vào gốc và tăng `months`: `months_to_reach(principal + interest, rate_bp, target, months + 1)` | Khi `interest <= 0` hàm ném lỗi và dừng ngay ở lượt đầu; khi `interest > 0`, `months` tăng `1` mỗi bước và bị chặn trên bởi `MAX_MONTHS = 600` nên luôn dừng sau tối đa `600` bước chuyển tiếp. |
| `yearly_table` | `years <= 0` -> trả về `[]` | Tính số dư cuối năm tiếp theo `year_end = balance_after(principal, rate_bp, 12)`, trả về `[year_end] + yearly_table(year_end, rate_bp, years - 1)` | `years` giảm đi `1` sau mỗi lần gọi (tối đa `50` năm) nên chắc chắn chạm `years <= 0`; mỗi lần gọi `balance_after(..., 12)` cũng chỉ sâu `12` tầng rồi dừng. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- Hàm `months_to_reach` bắt đầu từ `months = 0` và tăng `months + 1` ở mỗi bước, dừng chậm nhất khi `months == 600` (`MAX_MONTHS`). Do đó số tầng gọi tối đa của `months_to_reach` là **601 tầng** (từ `months = 0` đến `months = 600`, ứng với tối đa 600 lần tự gọi đệ quy).
- **Vì sao giới hạn 600 tháng giúp tránh `RecursionError`:** Giới hạn độ sâu ngăn xếp đệ quy mặc định của Python (`sys.getrecursionlimit()`) là khoảng **1.000** khung gọi. Nếu không giới hạn số tháng (ví dụ gửi 1.000.000đ lãi thấp với mục tiêu 10 tỷ đồng cần hàng nghìn tháng), chuỗi lời gọi đệ quy sẽ vượt quá 1.000 tầng và làm chương trình sập với lỗi `RecursionError`. Chặn ở `MAX_MONTHS = 600` giữ độ sâu tối đa (`601`) luôn nằm an toàn dưới ngưỡng `1.000` (tương tự `balance_after` tối đa 600 tháng và `yearly_table` tối đa 50 năm với độ sâu `50 + 12 = 62`), nhờ vậy luôn kiểm soát được lỗi bằng `ValueError` nghiệp vụ mà không bao giờ tràn ngăn xếp.
