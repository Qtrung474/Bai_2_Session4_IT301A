# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay valid_chars("@B") và valid_chars("A@")

Với `valid_chars("@B")`:

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|
| 1 | "@B" | '@' sai (False), gọi tiếp "B" -> False or True = True |
| 2 | "B" | 'B' đúng (True), do dùng or nên dừng ngắn mạch trả về True luôn |

Với `valid_chars("A@")`:

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|
| 1 | "A@" | 'A' đúng (True), do dùng or nên dừng ngắn mạch trả về True luôn (không xét '@') |

Hàm hiện tại đang kiểm tra: dùng toán tử or nên chỉ kiểm tra "có ít nhất một ký tự hợp lệ", hơn nữa vì cơ sở "" trả về True nên chuỗi nào hàm cũng trả về True (kể cả chuỗi toàn ký tự lạ).

Phần ghép đúng: đổi or thành and để kiểm tra ký tự đầu hợp lệ và mọi ký tự còn lại cũng hợp lệ:
`return code[0] in LETTERS + DIGITS and valid_chars(code[1:])`

## 2. Cơ sở của valid_chars

Với phần ghép đã sửa dùng and, cơ sở `if code == "": return True` là đúng, vì chuỗi rỗng không có ký tự nào vi phạm và True không làm thay đổi kết quả của phép and.

Nếu cơ sở trả về False thì mọi chuỗi hợp lệ khi cắt dần đến chuỗi rỗng đều nhận False ở cuối, rồi kéo theo cả chuỗi phép and thành False, nên mọi mã đều bị báo sai.

## 3. Chạy tay count_digit_chars("MOMO100")

- "MOMO100": 'M' không nằm trong "123456789" -> gọi "OMO100"
- "OMO100": 'O' không nằm trong "123456789" -> gọi "MO100"
- "MO100": 'M' không nằm trong "123456789" -> gọi "O100"
- "O100": 'O' không nằm trong "123456789" -> gọi "100"
- "100": '1' nằm trong "123456789" -> 1 + gọi "00"
- "00": '0' không nằm trong "123456789" -> gọi "0"
- "0": '0' không nằm trong "123456789" -> gọi ""
- "": trả về 0
- Quay ngược lên: 0 -> 0 -> 1 + 0 = 1 -> kết quả cuối cùng là 1.

Lý do ra 1: điều kiện kiểm tra ghi "123456789" bị thiếu chữ số '0', nên hai số 0 không được đếm.
Cách sửa: đổi `"123456789"` thành `DIGITS` (chuỗi "0123456789").

## 4. Điều kiện độ dài; độ dài biên

Trong is_valid_code, quy định dài từ 6 đến 10 ký tự bị viết nhầm thành `len(code) > 6` (thiếu dấu bằng), làm các mã dài đúng 6 ký tự bị loại. Cần sửa thành `len(code) >= 6 and len(code) <= 10`.

Các độ dài biên cần thử: 5 (không hợp lệ), 6 (hợp lệ), 10 (hợp lệ), 11 (không hợp lệ).

## 5. is_valid_code("") và thứ tự điều kiện

`is_valid_code("")` không báo IndexError dù có `code[0] in LETTERS` vì toán tử and trong Python đánh giá từ trái sang phải và dừng ngay khi gặp False. Với chuỗi rỗng, điều kiện `len(code) >= 6` (hoặc `> 6` ở mã cũ) là False ngay từ đầu nên Python không chạy tới `code[0]`.

Nếu đổi thứ tự đưa `code[0] in LETTERS` lên trước điều kiện độ dài thì khi truyền chuỗi rỗng `""`, chương trình sẽ truy cập `code[0]` trước và báo lỗi IndexError.

## 6. Bảng thử

| Mã | Mã hiện tại | Mong đợi | Quy định liên quan |
|---|---|---|---|
| 'MOMO2024' | hợp lệ | hợp lệ | Thỏa cả 4 quy định |
| 'MOMO@24' | hợp lệ | không hợp lệ | Chỉ gồm A-Z và 0-9 (có ký tự '@') |
| 'MOMO10' | không hợp lệ | hợp lệ | Dài đúng 6 ký tự và có chữ số 0 |
| 'AB1234' | không hợp lệ | hợp lệ | Dài đúng 6 ký tự |
| 'MOMO100' | không hợp lệ | hợp lệ | Có ít nhất 2 chữ số (tính cả số 0) |
| '1MOMO23' | không hợp lệ | không hợp lệ | Bắt đầu bằng chữ in hoa A-Z |
| 'MOMOVN' | không hợp lệ | không hợp lệ | Có ít nhất 2 chữ số |
| '' | không hợp lệ | không hợp lệ | Dài từ 6 đến 10 ký tự (chuỗi rỗng) |
| 'AB123' | không hợp lệ | không hợp lệ | Biên độ dài 5 (nhỏ hơn 6) |
| 'CD1234' | không hợp lệ | hợp lệ | Biên độ dài 6 (hợp lệ) |
| 'ABCDEFGH12' | hợp lệ | hợp lệ | Biên độ dài 10 (hợp lệ) |
| 'ABCDEFGHI12' | không hợp lệ | không hợp lệ | Biên độ dài 11 (lớn hơn 10) |
