# Phân tích và thiết kế: Chuỗi ngày doanh thu tăng liên tiếp

## 1. Input / Output

### Hàm `longest_growth_streak(revenues)`

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `longest_growth_streak(revenues)` | List số doanh thu (`int`, `float`), theo thứ tự ngày | Tuple (độ dài, ngày bắt đầu từ 1, số lần so sánh) | Bẫy 1: (1,1,4); Bẫy 2: (3,1,5); Bẫy 3: (4,3,5); Bẫy 4: (1,1,0); Bẫy 5: (0,None,0) |

### Hàm `streak_message(revenues)`

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `streak_message(revenues)` | List số doanh thu (`int` hoặc `float`) | String: Chuỗi tăng dài nhất: 4 ngày, từ ngày 3 đến ngày 6 | Bẫy 1 và 4: Chưa có hai ngày liên tiếp nào doanh thu tăng; Bẫy 2: Chuỗi tăng dài nhất 3 ngày, từ ngày 1 đến ngày 3; Bẫy 3: Chuỗi tăng dài nhất 4 ngày, từ ngày 3 đến ngày 6; Bẫy 5: Chưa có dữ liệu daonh thu |

## 2. Các biến cần giữ và thời điểm cập nhật chuỗi dài nhất

- `current_length`: độ dài chuỗi đang xét
- `current_start`: ngày bắt đầu chuỗi đang xét từ 1
- `best_length`: độ dài chuỗi dài nhất đã gặp
- `best_start`: ngày bắt đầu chuỗi dài nhất
- `comparisons`: số lần so sánh doanh thu 2 ngày liền nhau
- `i`: chỉ số ngày đang xét (từ 0)

- Nếu danh sách rỗng, trả về `(0, None, 0)`. Nếu không, khởi tạo hai độ dài và hai ngày bắt đầu bằng 1, số lần so sánh bằng 0.
- Duyệt từ chỉ số 1 đến hết danh sách. Mỗi bước tăng `comparisons` thêm 1. Nếu doanh thu hôm nay lớn hơn hôm trước, tăng `current_length` thêm 1; ngược lại, đặt `current_length = 1` và `current_start = i + 1`.
- Sau mỗi bước, nếu `current_length > best_length` thì cập nhật `best_length` và `best_start`. Không cập nhật khi bằng nhau để giữ chuỗi xuất hiện sớm hơn. Cập nhật ngay trong vòng lặp nên chuỗi kéo dài đến ngày cuối cũng được ghi nhận (bẫy 3).

## 3. Bảng chạy tay trên ví dụ ở mục 1

| Ngày | Doanh thu | Có tăng không? | Độ dài hiện tại | Ngày bắt đầu hiện tại | Độ dài lớn nhất | Ngày bắt đầu tốt nhất | Số lần so sánh |
|---|---|---|---|---|---|---|---|
| 1 | 12 | - | 1 | 1 | 1 | 1 | 0 |
| 2 | 15 | Có | 2 | 1 | 2 | 1 | 1 |
| 3 | 15 | Không | 1 | 3 | 2 | 1 | 2 |
| 4 | 18 | Có | 2 | 3 | 2 | 1 | 3 |
| 5 | 21 | Có | 3 | 3 | 3 | 3 | 4 |
| 6 | 25 | Có | 4 | 3 | 4 | 3 | 5 |
| 7 | 20 | Không | 1 | 7 | 4 | 3 | 6 |
| 8 | 22 | Có | 2 | 7 | 4 | 3 | 7 |
| 9 | 30 | Có | 3 | 7 | 4 | 3 | 8 |

**Kết quả cuối cùng:**

- Độ dài chuỗi lớn nhất: 4.
- Ngày bắt đầu: 3.
- Ngày kết thúc: 6.
- Số lần so sánh: 8.

## 4. Mã giả

```text
Hàm longest_growth_streak(revenues):
    Nếu danh sách rỗng:
        Trả về (0, None, 0)

    current_length = best_length = 1
    current_start = best_start = 1
    comparisons = 0

    Duyệt i từ 1 đến len(revenues) - 1:
        Tăng comparisons lên 1

        Nếu doanh thu hôm nay lớn hơn hôm trước:
            Tăng current_length lên 1
        Ngược lại:
            Đặt current_length = 1
            Đặt current_start = i + 1

        Nếu current_length > best_length:
            best_length = current_length
            best_start = current_start

    Trả về (best_length, best_start, comparisons)
```

## 5. Độ phức tạp

| Cách làm | Thời gian | Bộ nhớ phụ | Số bước với 1.000 ngày tăng đều |
|---|---|---|---|
| Xét mọi ngày bắt đầu | O(n²) | O(1) | 999 + 998 +…+1 =499.500 lần so sánh doanh thu |
| Duyệt một lượt | O(n) | O(1) | 1000-1 = 999 lần so sánh doanh thu |

## 6. Thêm chuỗi ngày giảm liên tiếp dài nhất

Để tìm chuỗi giảm, chỉ cần đổi điều kiện `revenues[i] > revenues[i - 1]` thành `revenues[i] < revenues[i - 1]`, các bước xử lý còn lại giữ nguyên.

Nếu muốn tìm cả chuỗi tăng và chuỗi giảm, có thể thực hiện chung trong một vòng lặp bằng cách bổ sung các biến theo dõi chuỗi giảm. Khi doanh thu bằng nhau thì đặt lại cả hai chuỗi.

<<<<<<< HEAD
Không cần duyệt thêm lượt, độ phức tạp thời gian vẫn là O(n) và bộ nhớ phụ là O(1).
=======
Không cần duyệt thêm lượt, độ phức tạp thời gian vẫn là O(n) và bộ nhớ phụ là O(1).
>>>>>>> dcabcb3 (bt)
