
# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")


Quá trình gọi đệ quy:

| Lời gọi             | Gọi tiếp           | Giá trị trả về |
| ------------------- | ------------------ | -------------- |
| reverse_code("ABC") | reverse_code("BC") | Chờ kết quả    |
| reverse_code("BC")  | reverse_code("C")  | Chờ kết quả    |
| reverse_code("C")   | reverse_code("")   | Chờ kết quả    |
| reverse_code("")    | Không gọi tiếp     | ""             |

Quá trình trả kết quả khi quay lui:

| Lời gọi             | Phép tính  | Giá trị trả về |
| ------------------- | ---------- | -------------- |
| reverse_code("")    | ""         | ""             |
| reverse_code("C")   | "C" + ""   | "C"            |
| reverse_code("BC")  | "B" + "C"  | "BC"           |
| reverse_code("ABC") | "A" + "BC" | "ABC"          |

**Nguyên nhân lỗi:**

Kết quả không thay đổi vì chương trình đặt ký tự đầu tiên vào trước kết quả đệ quy. Điều này giữ nguyên thứ tự ban đầu của chuỗi thay vì đảo ngược.

**Cách sửa phần ghép:**

Thay:

```python
return code[0] + reverse_code(code[1:])
```
Bằng:

```python
return reverse_code(code[1:]) + code[0]
```
Giải thích: Đảo phần chuỗi còn lại trước, sau đó đưa ký tự đầu tiên xuống cuối chuỗi.
Ví dụ:

- reverse_code("") trả về "".
- reverse_code("C") trả về "C".
- reverse_code("BC") trả về "CB".
- reverse_code("ABC") trả về "CBA".

Kết quả đúng: `"CBA"`.

---

## 2. Chạy tay is_symmetric("7887")

Mã nguồn hiện tại:

```python
def is_symmetric(code):
    if len(code) == 1:
        return True
    if code[0] != code[-1]:
        return False
    return is_symmetric(code[1:-1])
```

Quá trình gọi đệ quy:

| Lời gọi | Chuỗi  | Ghi chú                                                                               |
| ------- | ------ | ------------------------------------------------------------------------------------- |
| 1       | "7887" | Ký tự đầu 7 bằng ký tự cuối 7, gọi tiếp với "88".                                     |
| 2       | "88"   | Ký tự đầu 8 bằng ký tự cuối 8, gọi tiếp với chuỗi rỗng "".                            |
| 3       | ""     | Không thỏa mãn len(code) == 1, tiếp tục truy cập code[0] và code[-1], gây IndexError. |

**Nguyên nhân lỗi:**

Mỗi lần gọi `code[1:-1]`, chuỗi giảm đi 2 ký tự.
Với chuỗi có độ dài chẵn như `"7887"`, quá trình đệ quy sẽ đi đến chuỗi rỗng. Tuy nhiên, điều kiện cơ sở hiện tại chỉ kiểm tra chuỗi có độ dài bằng 1 nên không xử lý được chuỗi rỗng.
Khi chương trình truy cập `code[0]` hoặc `code[-1]` trên chuỗi rỗng, Python phát sinh lỗi: IndexError: string index out of range

---

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

**Vì sao is_symmetric("121") vẫn đúng?**
Quá trình gọi đệ quy:

| Lời gọi | Chuỗi | Ghi chú                                          |
| ------- | ----- | ------------------------------------------------ |
| 1       | "121" | Ký tự đầu 1 bằng ký tự cuối 1, gọi tiếp với "2". |
| 2       | "2"   | Độ dài chuỗi bằng 1 nên trả về True.             |

Kết quả: `True`.
Nguyên nhân: Chuỗi có độ dài lẻ sau khi loại bỏ hai ký tự ở hai đầu sẽ còn lại một ký tự. Đây là trường hợp cơ sở mà chương trình cũ đã xử lý đúng.

**Thử thêm mã độ dài lẻ không đối xứng:**
Mã thử: `"123"`.

| Lời gọi | Chuỗi | Ghi chú                                         |
| ------- | ----- | ----------------------------------------------- |
| 1       | "123" | Ký tự đầu 1 khác ký tự cuối 3 nên trả về False. |

Kết quả: `False`.
Như vậy, chương trình cũ vẫn kiểm tra đúng trường hợp mã có độ dài lẻ, nhưng chưa xử lý được mã có độ dài chẵn.

---

## 4. Cơ sở mới; kiểm tra với "", "11", "12"
**Cách sửa trường hợp cơ sở:**
Thay điều kiện cũ:

```python
if len(code) == 1:
    return True
```
Bằng điều kiện mới:
```python
if len(code) <= 1:
    return True
```

Giải thích:

- Chuỗi rỗng có độ dài 0: Trả về True.
- Chuỗi có một ký tự: Trả về True.
- Chuỗi có từ hai ký tự trở lên: Tiếp tục so sánh ký tự đầu và cuối.

**Kiểm tra ba trường hợp:**

| Dữ liệu đầu vào | Quá trình xử lý                                           | Kết quả mong đợi | Kết quả sau sửa |
| --------------- | --------------------------------------------------------- | ---------------- | --------------- |
| `""`            | Chuỗi rỗng, thỏa mãn len(code) <= 1                       | True             | True            |
| `"11"`          | Hai ký tự đầu và cuối giống nhau, phần giữa là chuỗi rỗng | True             | True            |
| `"12"`          | Ký tự đầu 1 khác ký tự cuối 2                             | False            | False           |

Như vậy, điều kiện cơ sở mới đã xử lý được cả chuỗi rỗng, chuỗi một ký tự và chuỗi có độ dài chẵn.

---

## 5. Ba câu hỏi kiểm tra sau khi sửa

### Hàm reverse_code()

**Câu 1: Trường hợp cơ sở đã trả về đúng chưa?**

Có. Khi chuỗi rỗng, hàm trả về chuỗi rỗng. Đây là kết quả đúng vì đảo ngược chuỗi rỗng vẫn là chuỗi rỗng.

**Câu 2: Ghép kết quả từ bài toán nhỏ hơn đã đúng chưa?**

Có. Hàm đảo ngược phần chuỗi còn lại trước, sau đó nối ký tự đầu tiên vào cuối:

```python
return reverse_code(code[1:]) + code[0]
```

Nhờ vậy, thứ tự các ký tự được đảo ngược chính xác.

**Câu 3: Mỗi lần gọi có tiến về trường hợp cơ sở không?**
Có. Mỗi lần gọi, chuỗi giảm một ký tự thông qua `code[1:]`. Cuối cùng chuỗi trở thành rỗng và hàm dừng.

### Hàm is_symmetric()

**Câu 1: Trường hợp cơ sở đã trả về đúng chưa?**
Có. Khi độ dài chuỗi nhỏ hơn hoặc bằng 1, hàm trả về True. Điều này bao phủ cả chuỗi rỗng và chuỗi một ký tự.

**Câu 2: Ghép kết quả từ bài toán nhỏ hơn đã đúng chưa?**
Có. Nếu ký tự đầu và cuối khác nhau, hàm trả về False. Nếu chúng giống nhau, hàm tiếp tục kiểm tra phần giữa:

```python
return is_symmetric(code[1:-1])
```
Kết quả của phần giữa chính là kết quả của bài toán ban đầu khi hai ký tự ngoài cùng đã giống nhau.

**Câu 3: Mỗi lần gọi có tiến về trường hợp cơ sở không?**
Có. Mỗi lần gọi, chuỗi giảm hai ký tự thông qua `code[1:-1]`. Cuối cùng chuỗi sẽ có độ dài 1 hoặc 0 và hàm dừng.

---

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

### Hàm reverse_code()

Mỗi lần gọi đệ quy, hàm loại bỏ một ký tự bằng `code[1:]`.

Với mã có độ dài k:
- Có k lần gọi để xử lý các ký tự.
- Có thêm 1 lần gọi với chuỗi rỗng để dừng.

Tổng số lần gọi:
**k + 1 lần.**
Ví dụ mã có 5 ký tự:
- 5 lần gọi xử lý ký tự.
- 1 lần gọi xử lý chuỗi rỗng.
- Tổng cộng 6 lần gọi.

### Hàm is_symmetric()
Mỗi lần gọi đệ quy, hàm loại bỏ hai ký tự ở hai đầu bằng `code[1:-1]`.
Với mã đối xứng có độ dài k, tổng số lần gọi là:

**floor(k / 2) + 1 lần.**

Ví dụ:

| Độ dài mã | Số lần gọi |
| --------- | ---------- |
| 1         | 1          |
| 2         | 2          |
| 3         | 2          |
| 4         | 3          |
| 5         | 3          |
| 6         | 4          |

Nếu phát hiện hai kí tự đầu và cuối khác nhau, hàm sẽ trả về False sớm hơn.

### Trường hợp mã dài 5.000 ký tự
**Đối với reverse_code():**

- Số lần gọi: 5.001 lần.
- Số lần gọi vượt quá giới hạn đệ quy mặc định thường gặp của Python (khoảng 1.000).
- Chương trình có thể phát sinh lỗi `RecursionError: maximum recursion depth exceeded`.
**Đối với is_symmetric():**
- Nếu mã đối xứng, số lần gọi: 2.501 lần.
- Số lần gọi cũng vượt quá giới hạn đệ quy mặc định thường gặp của Python.
- Chương trình có thể phát sinh lỗi `RecursionError`.
