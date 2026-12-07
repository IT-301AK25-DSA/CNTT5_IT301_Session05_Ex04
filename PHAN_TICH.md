# Phân tích lỗi: lịch trực tài xế

> `lich_truc.py` đã được sửa. Các mục dưới đây đối chiếu **mã cũ (legacy)** với **bản sửa** đang nằm trong tệp.

## 1. Sơ đồ tham chiếu của make_board(3) (mã hiện tại)

Mã cũ:

```python
def make_board(days):
    # Lịch trực: mỗi ngày một list tài xế riêng.
    return [[]] * days
```

`[[]]` tạo **một** list con duy nhất, rồi `* 3` sao chép **tham chiếu** tới list con đó ba lần:

```plaintext
board ──► ┌─────┬─────┬─────┐     list ngoài: 3 ô
          │  0  │  1  │  2  │
          └──┬──┴──┬──┴──┬──┘
             │     │     │
             └─────┼─────┘
                   ▼
              ┌────────┐
              │   []   │   ← CHỈ MỘT list con, dùng chung
              └────────┘
```

- List ngoài: **3 ô**.
- List con: **1 list duy nhất**, cả ba ô cùng trỏ vào nó.

Kiểm chứng:

```python
>>> board = make_board(3)
>>> board[0] is board[1]
True
>>> board[0] is board[2]
True
```

Hệ quả: `assign(board, 0, "An")` thêm An vào list dùng chung nên **cả ba ngày** đều có An; `assign(board, 1, "Bình")` khiến cả ba ngày thành `['An', 'Bình']`; `count_shifts(board, "An")` trả về **3** thay vì 1 → tính thưởng chuyên cần sai.

Kết quả chạy mã cũ:

```plaintext
Lịch 3 ngày: [['An', 'Bình'], ['An', 'Bình'], ['An', 'Bình']]
Số ca của An: 3
```

## 2. make_board sau khi sửa; kiểm chứng bằng is

```python
def make_board(days):
    # Lịch trực: mỗi ngày một list tài xế riêng.
    board = [[] for _ in range(days)]

    return board
```

List comprehension chạy `[]` lại ở **mỗi vòng**, nên mỗi ngày nhận một list con mới:

```plaintext
board ──► ┌─────┬─────┬─────┐
          │  0  │  1  │  2  │
          └──┬──┴──┬──┴──┬──┘
             ▼     ▼     ▼
            []    []    []     3 list con độc lập
```

Kiểm chứng:

```python
>>> board = make_board(3)
>>> board[0] is board[1], board[1] is board[2]
(False, False)
>>> [id(x) for x in board]        # ba id khác nhau
[1414643679360, 1414645921088, 1414645539520]
```

Chạy `python lich_truc.py`:

```plaintext
Lịch 3 ngày: [['An'], ['Bình'], []]
Số ca của An: 1
```

Xếp An ngày 0 không còn ảnh hưởng ngày 1, ngày 2.

## 3. Chạy tay remove_absent

Mã cũ duyệt chính list đang bị xóa:

```python
for name in drivers:
    if name in absent:
        drivers.remove(name)
```

Với `drivers = ["An", "Bình", "Chi", "Dũng", "Em"]`, `absent = ["Bình", "Chi"]`:

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | 0 | An | `['An', 'Bình', 'Chi', 'Dũng', 'Em']` |
| 2 | 1 | Bình | `['An', 'Chi', 'Dũng', 'Em']` (xóa Bình) |
| 3 | 2 | Dũng | `['An', 'Chi', 'Dũng', 'Em']` |
| 4 | 3 | Em | `['An', 'Chi', 'Dũng', 'Em']` |

Kết quả mã cũ: `['An', 'Chi', 'Dũng', 'Em']` — Chi vẫn còn, trong khi đúng phải là `['An', 'Dũng', 'Em']`.

**Vì sao Chi bị bỏ qua:** xóa Bình ở chỉ số 1 làm mọi phần tử phía sau dồn trái một ô — Chi từ chỉ số 2 xuống 1, Dũng xuống 2. Nhưng bộ duyệt list đã tự tăng chỉ số lên 2, nên lượt 3 xét **Dũng**, còn Chi (đang ở chỉ số 1) không bao giờ được xét. Đây là lỗi "bỏ qua phần tử ngay sau phần tử vừa xóa".

## 4. Danh sách có tên trùng

`drivers = ["An", "An", "Bình", "An"]`, `absent = ["An"]`, chạy mã cũ:

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | 0 | An | `['An', 'Bình', 'An']` (xóa An ở chỉ số 0) |
| 2 | 1 | Bình | `['An', 'Bình', 'An']` |
| 3 | 2 | An | `['Bình', 'An']` (lại xóa An ở chỉ số 0) |
| — | 3 (hết list) | — | `['Bình', 'An']` |

Kết quả mã cũ: **`['Bình', 'An']`** — vẫn còn một An. Kết quả đúng phải là `['Bình']`.

Hai lỗi cộng dồn:

- Sau mỗi lần xóa, phần tử kế tiếp bị nhảy cóc (như mục 3).
- `remove("An")` luôn xóa **lần khớp đầu tiên** trong list, không phải phần tử đang xét, nên "An" cuối list sống sót dù đã duyệt qua nó.

## 5. remove_absent sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

```python
def remove_absent(drivers, absent):
    # Xóa tại chỗ khỏi drivers mọi tài xế có tên trong absent, giữ thứ tự những người còn lại.
    drivers[:] = [name for name in drivers if name not in absent]
```

- Duyệt nội dung list, giữ lại người **không** vắng → xóa **mọi** lần xuất hiện, giữ nguyên thứ tự.
- `drivers[:] = ...` gán vào **toàn bộ slice** của chính list `drivers`: không tạo list mới cho người gọi, chỉ thay nội dung bên trong object list cũ.

Kiểm chứng bằng `is`:

```python
>>> drivers = ["An", "Bình", "Chi", "Dũng", "Em"]
>>> same = drivers
>>> remove_absent(drivers, ["Bình", "Chi"])
>>> same is drivers          # vẫn là đúng object list ban đầu
True
>>> drivers
['An', 'Dũng', 'Em']
```

Chạy thật cho kết quả đúng như trên; trường hợp trùng tên `["An", "An", "Bình", "An"]` với vắng `["An"]` cho `['Bình']`.

**Big-O** (n = `len(drivers)`, m = `len(absent)`):

- `name not in absent` trên list là O(m); lặp n lần → **O(n·m)** thời gian; gán slice thêm O(n) nên tổng vẫn O(n·m), khi `absent` nhỏ coi như tuyến tính O(n).
- Bộ nhớ phụ **O(n)** cho list tạm (được giải phóng ngay sau khi gán slice).
- Nếu cần nhanh hơn: `absent = set(absent)` đưa về O(n + m). Nếu bắt buộc O(1) bộ nhớ phụ: dùng hai chỉ số đọc/ghi trên chính `drivers` rồi `del drivers[k:]`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `["An", "Bình", "Chi", "Dũng", "Em"]`, vắng `["Bình", "Chi"]` | `["An", "Dũng", "Em"]`, cùng object list | Đúng |
| `["An", "An", "Bình", "An"]`, vắng `["An"]` | `["Bình"]`, cùng object list | Đúng |
| `["An", "Bình"]`, vắng `[]` | `["An", "Bình"]` giữ nguyên | Đúng |
| `["An", "Bình"]`, vắng `["An", "Bình"]` | `[]` | Đúng |

Bốn test trong `test_lich_truc.py` (`test_moi_ngay_mot_list_rieng`, `test_dem_ca`, `test_xoa_hai_nguoi_lien_nhau`, `test_xoa_tai_cho_va_trung_ten`) đều qua.
