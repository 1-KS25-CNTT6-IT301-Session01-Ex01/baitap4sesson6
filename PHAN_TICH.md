# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của `make_board(3)` (mã hiện tại)

Mã cũ:

```python
return [[]] * 3
```

List ngoài có **3 ô**, nhưng cả 3 ô đều tham chiếu đến **cùng một list con**.

```text
board
  |
  +-- [0] ----+
  +-- [1] ----+----> list con A: []
  +-- [2] ----+
```

Kiểm chứng:

```python
board = make_board(3)
print(board[0] is board[1])  # True
print(board[1] is board[2])  # True
```

Vì cùng tham chiếu một list, thêm An vào ngày 0 và Bình vào ngày 1 sẽ khiến list con chung thành `["An", "Bình"]`; cả ba ngày đều hiển thị nội dung đó.

## 2. `make_board` sau khi sửa; kiểm chứng bằng `is`

Sửa thành:

```python
def make_board(days):
    return [[] for _ in range(days)]
```

Mỗi vòng lặp tạo một list con mới.

```python
board = make_board(3)
print(board[0] is board[1])  # False
print(board[1] is board[2])  # False
print(board[0] is board[2])  # False
```

Sơ đồ tham chiếu:

```text
board
  |
  +-- [0] ----> list con A: []
  +-- [1] ----> list con B: []
  +-- [2] ----> list con C: []
```

## 3. Chạy tay `remove_absent` của mã hiện tại

Dữ liệu ban đầu:

```python
drivers = ["An", "Bình", "Chi", "Dũng", "Em"]
absent = ["Bình", "Chi"]
```

Vòng `for` lấy phần tử theo thứ tự. Khi xóa Bình ở chỉ số 1, Chi dịch từ chỉ số 2 về chỉ số 1. Nhưng vòng lặp chuyển sang phần tử kế tiếp ở chỉ số 2, tức Dũng, nên Chi bị bỏ qua.

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---:|---|---|
| 1 | 0 | An | `["An", "Bình", "Chi", "Dũng", "Em"]` |
| 2 | 1 | Bình | `["An", "Chi", "Dũng", "Em"]` |
| 3 | 2 | Dũng | `["An", "Chi", "Dũng", "Em"]` |
| 4 | 3 | Em | `["An", "Chi", "Dũng", "Em"]` |

**Vì sao Chi bị bỏ qua:** sau khi xóa Bình, các phần tử phía sau dịch trái một vị trí. Chi chuyển vào vị trí mà vòng lặp vừa đi qua, trong khi vòng lặp tiếp tục tiến lên nên không kiểm tra Chi.

## 4. Danh sách có tên trùng

Với:

```python
drivers = ["An", "An", "Bình", "An"]
absent = ["An"]
```

Mã cũ cho kết quả:

```python
["An", "Bình", "An"]
```

Lượt đầu xóa An ở chỉ số 0. An thứ hai dịch về chỉ số 0 nhưng vòng lặp chuyển sang chỉ số 1, gặp Bình. Sau đó vòng lặp gặp An cuối và xóa An đó. Vì vậy vẫn còn một An trong danh sách.

## 5. `remove_absent` sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

Bản sửa:

```python
def remove_absent(drivers, absent):
    absent_set = set(absent)
    remaining = [name for name in drivers if name not in absent_set]
    drivers[:] = remaining
```

- Dùng `set(absent)` để tra cứu tên vắng hiệu quả.
- Tạo danh sách tạm `remaining` chỉ chứa người không vắng.
- Dùng `drivers[:] = remaining` để thay toàn bộ nội dung của chính list ban đầu, không đổi danh tính đối tượng list.
- Giữ nguyên thứ tự các tài xế còn trực và xóa được mọi lần xuất hiện của tên vắng.

Kiểm chứng tại chỗ:

```python
drivers = ["An", "Bình", "Chi"]
same = drivers

remove_absent(drivers, ["Bình"])

print(drivers)          # ["An", "Chi"]
print(same is drivers)  # True
```

**Big-O:**
- Tạo `absent_set`: O(a), với `a` là số phần tử trong `absent`.
- Lọc `drivers`: O(n) trung bình, với `n` là số phần tử trong `drivers`.
- Gán lát cắt để cập nhật list: O(n).
- Tổng thời gian: **O(n + a)** trung bình.
- Bộ nhớ phụ: **O(n + a)**.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi |
|---|---|
| Vắng hai người liền nhau: `drivers = ["An", "Bình", "Chi", "Dũng", "Em"]`, `absent = ["Bình", "Chi"]` | `["An", "Dũng", "Em"]` |
| Tên trùng nhiều lần: `drivers = ["An", "An", "Bình", "An"]`, `absent = ["An"]` | `["Bình"]` |
| Không ai vắng: `drivers = ["An", "Bình"]`, `absent = []` | `["An", "Bình"]` |
| Cả danh sách vắng: `drivers = ["An", "Bình"]`, `absent = ["An", "Bình"]` | `[]` |
