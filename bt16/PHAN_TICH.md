# Phân tích và thiết kế: Đối soát đơn hàng

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `same_orders_v1` | Hai list chứa mã đơn | True hoặc False | Bẫy 1, 4: True. Bẫy 2, 3: False |
| `same_orders_v2` | Hai list chứa mã đơn | True hoặc False | Giống cách 1 |
| `reconcile_message` | Hai list chứa mã đơn | Chuỗi thông báo | Lệch số đơn, lệch mã hoặc chưa có đơn |

**Bẫy 5:** Hai list phải giữ nguyên, thông báo phải trả về trong 3 giây.

## 2. Giải pháp 1

**Ý tưởng:**

- Tạo hai list mới để lưu mã đã chuẩn hóa.
- Dùng `count()` để đếm số lần xuất hiện của từng mã.
- So sánh số lần xuất hiện giữa hai list.

**Minh họa trên ví dụ ở mục 1:**

Sau khi chuẩn hóa, mỗi mã từ DH9001 đến DH9005 đều xuất hiện một lần trong cả hai list.

**Mã giả:**

```text
Kiểm tra độ dài hai list
Chuẩn hóa mã đơn
Duyệt từng mã trong list a
    So sánh số lần xuất hiện
    Nếu khác nhau thì trả về False
Trả về True
```

## 3. Giải pháp 2

**Ý tưởng:**

- Chuẩn hóa mã đơn và lưu vào hai list mới.
- Dùng `sort()` để sắp xếp hai list.
- So sánh hai list sau khi sắp xếp.

**Minh họa trên ví dụ ở mục 1:**

```ini
a = [DH9001, DH9002, DH9003, DH9004, DH9005]
b = [DH9001, DH9002, DH9003, DH9004, DH9005]
```

Hai list giống nhau nên kết quả là True.

**Mã giả:**

```text
Kiểm tra độ dài hai list
Chuẩn hóa mã đơn
Sắp xếp list a và b
So sánh a và b
Trả về kết quả
```

## 4. Đo thời gian bằng timeit

| n | Giải pháp 1 (giây) | Giải pháp 2 (giây) |
|---:|---:|---:|
| 1000 | 0.020629 | 0.000206 |
| 2000 | 0.075607 | 0.000465 |
| 4000 | 0.317487 | 0.001064 |

**Phiên bản Python và máy đo:** Python 3.13.5, môi trường thực thi ChatGPT.

Bạn cần đo lại trên máy của mình để lấy số liệu thực tế của bài tự làm.

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(n²) | O(n log n) |
| Bộ nhớ phụ (Big-O) | O(n) | O(n) |
| Kết quả đo | Chậm hơn | Nhanh hơn |
| Dễ đọc, dễ bảo trì | Dễ hiểu | Dễ hiểu, ít thao tác |
| Phù hợp với bối cảnh | Dữ liệu nhỏ | Dữ liệu lớn |

**Giải pháp được chọn và lý do:**

Các ý cần giải thích: chọn cách 2 vì chạy nhanh hơn, không sửa list ban đầu và phù hợp hơn khi có 50.000 đơn hàng.

## 6. Chạy tay

| Bước | Giải pháp 1 | Giải pháp 2 |
|---:|---|---|
| 1 | Hai list có 3 phần tử | Hai list có 3 phần tử |
| 2 | Chuẩn hóa mã | Chuẩn hóa mã |
| 3 | Đếm DH9001 trong a được 2 | Sắp xếp hai list |
| 4 | Đếm DH9001 trong b được 1 | Phần tử đầu giống nhau |
| 5 | 2 khác 1 | Phần tử thứ hai khác nhau |
| 6 | False | False |