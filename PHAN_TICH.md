# Phân tích lỗi: hoàn tác, làm lại trong trình soạn mô tả

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | parts | undo_stack | redo_stack |
|---|---|---|---|
| Khởi tạo | `[]` | `[]` | `[]` |
| `write("Tai nghe")` | `["Tai nghe"]` | `["Tai nghe"]` | `[]` |
| `write("không dây")` | `["Tai nghe", "không dây"]` | `["Tai nghe", "không dây"]` | `[]` |
| `write("chống ồn")` | `["Tai nghe", "không dây", "chống ồn"]` | `["Tai nghe", "không dây", "chống ồn"]` | `[]` |
| `undo()` (lần 1) | `["Tai nghe", "không dây"]` | `["Tai nghe", "không dây"]` | `["chống ồn"]` |
| `redo()` | `["Tai nghe", "không dây", "chống ồn"]` | `["Tai nghe", "không dây"]` *(Thiếu "chống ồn")* | `[]` |
| `undo()` (lần 2) | `["Tai nghe", "không dây"]` | `["Tai nghe"]` *(Mất đồng bộ)* | `["chống ồn"]` |
| `write("pin 30 giờ")` | `["Tai nghe", "không dây", "pin 30 giờ"]` | `["Tai nghe", "pin 30 giờ"]` | `["chống ồn"]` |
| `redo()` | `["Tai nghe", "không dây", "pin 30 giờ", "chống ồn"]` | `["Tai nghe", "pin 30 giờ"]` | `[]` |
| `undo()` (lần 1/5) | `["Tai nghe", "không dây", "pin 30 giờ"]` | `["Tai nghe"]` | `["pin 30 giờ"]` |
| `undo()` (lần 2/5) | `["Tai nghe", "không dây"]` | `[]` | `["pin 30 giờ", "Tai nghe"]` |
| `undo()` (lần 3/5) | **Lỗi `IndexError: pop from empty list`** tại `self.undo_stack.pop()` | `[]` | `["pin 30 giờ", "Tai nghe"]` |

**Vì sao `undo_stack` rỗng dù mô tả (`parts`) còn hai cụm?**
* Trong hàm `redo()` hiện tại, phần tử được lấy từ `redo_stack` chỉ được đưa vào `parts` mà **quên `push` lại vào `undo_stack`**. 
* Hệ quả là số lượng phần tử trong `undo_stack` bị hụt đi 1 sau mỗi lần `redo()`. Khi người dùng bấm `undo()` liên tiếp, `undo_stack` chạm đáy (rỗng) trước khi `parts` kịp xóa hết các cụm từ hiện có, dẫn đến `IndexError` khi gọi `self.undo_stack.pop()`.

## 2. Sửa redo; kiểm tra lại

**Sửa hàm `redo`:**
```python
def redo(self):
    if self.redo_stack:
        part = self.redo_stack.pop()
        self.parts.append(part)
        self.undo_stack.append(part)  # Bổ sung dòng này để đồng bộ lại lịch sử hoàn tác
```

**Chạy tay kiểm tra với chuỗi thao tác `"viết A, B; hoàn tác; làm lại; hoàn tác"`:**
1. `write("A")`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = []`
2. `write("B")`: `parts = ["A", "B"]`, `undo_stack = ["A", "B"]`, `redo_stack = []`
3. `undo()`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = ["B"]`
4. `redo()`: `parts = ["A", "B"]`, `undo_stack = ["A", "B"]`, `redo_stack = []`
5. `undo()`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = ["B"]`
* **Kết quả:** Chuỗi trả về là `"A"`, các ngăn xếp giữ đúng trạng thái đồng bộ với `parts`.

## 3. Viết mới rồi làm lại; sửa write

**Chạy tay với mã hiện tại (đã sửa `redo`) cho chuỗi `"viết A, B; hoàn tác; viết X; làm lại"`:**
1. `write("A")`, `write("B")`: `parts = ["A", "B"]`, `undo_stack = ["A", "B"]`, `redo_stack = []`
2. `undo()`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = ["B"]`
3. `write("X")`: `parts = ["A", "X"]`, `undo_stack = ["A", "X"]`, `redo_stack = ["B"]` *(vẫn còn `"B"`)*
4. `redo()`: `parts = ["A", "X", "B"]`, `undo_stack = ["A", "X", "B"]`, `redo_stack = []`

* **Kết quả sai thế nào:** Cụm từ `"B"` (đã bị người bán hủy bỏ trước đó) bất ngờ xuất hiện trở lại nối sau cụm mới `"X"`, tạo thành `"A X B"` thay vì giữ nguyên `"A X"`. Điều này gây nguy cơ đăng nhầm thông tin sản phẩm cũ.

**Sửa hàm `write`:**
```python
def write(self, part):
    self.parts.append(part)
    self.undo_stack.append(part)
    self.redo_stack.clear()  # Xóa sạch nhánh làm lại cũ khi có thao tác viết mới
```

## 4. Sửa undo; vì sao không bao try/except

**Sửa hàm `undo`:**
```python
def undo(self):
    if self.undo_stack:
        part = self.undo_stack.pop()
        self.parts.pop()
        self.redo_stack.append(part)
```

**Vì sao không nên dùng `try/except` bao quanh toàn bộ hàm?**
1. **Che giấu lỗi logic (Silent Bugs):** Nếu một lỗi lập trình thực sự xảy ra bên trong khối `try` (ví dụ: lệch đồng bộ khiến `undo_stack` còn phần tử nhưng `parts` lại rỗng gây `IndexError` ở `self.parts.pop()`, hoặc sai tên thuộc tính `AttributeError`), `try/except` sẽ nuốt chửng ngoại lệ đó và làm hệ thống âm thầm sai lệch dữ liệu mà kỹ sư không hay biết.
2. **Chi phí hiệu năng & tính rõ ràng:** Kiểm tra điều kiện biên `if self.undo_stack:` là một phép kiểm tra độ dài danh sách siêu nhanh ($O(1)$) và thể hiện rõ ý đồ nghiệp vụ ("chỉ hoàn tác khi có dữ liệu"), trong khi cơ chế ném và bắt ngoại lệ của Python tốn tài nguyên hơn và chỉ nên dùng cho các tình huống bất khả kháng.

## 5. Big-O

Gọi $n$ là số cụm từ hiện có trong mô tả (`len(parts)`):
* **`write(part)`**: **$O(1)$** (trung bình / amortized). Các thao tác `append` vào cuối list mất $O(1)$, `clear()` trên `redo_stack` cũng chỉ mất $O(1)$ để giải phóng tham chiếu mảng trong Python (hoặc $O(k)$ với $k$ là số phần tử đang nằm trong `redo_stack`, không phụ thuộc vào $n$).
* **`undo()`**: **$O(1)$**. Các thao tác kiểm tra rỗng, `pop()` ở cuối list và `append()` vào cuối list đều thực hiện tại đỉnh ngăn xếp nên tốn thời gian hằng số.
* **`redo()`**: **$O(1)$**. Tương tự `undo()`, chỉ thao tác `pop()` và `append()` ở cuối các danh sách.
* **`text()`**: **$O(n)$**. Phương thức `" ".join(self.parts)` phải duyệt qua toàn bộ $n$ cụm từ và cấp phát bộ nhớ để ghép thành một chuỗi kết quả hoàn chỉnh.

## 6. Bộ dữ liệu thử

| Kịch bản | Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| **Hoàn tác khi chưa viết** | Khởi tạo $\rightarrow$ `undo()` $\rightarrow$ `undo()` $\rightarrow$ `text()` | `""` (không sập, giữ nguyên chuỗi rỗng) | `""` (Đạt) |
| **Làm lại khi chưa hoàn tác** | `write("A")` $\rightarrow$ `write("B")` $\rightarrow$ `redo()` $\rightarrow$ `redo()` $\rightarrow$ `text()` | `"A B"` (không đổi nội dung) | `"A B"` (Đạt) |
| **Hoàn tác hết rồi làm lại hết** | `write("A")` $\rightarrow$ `write("B")` $\rightarrow$ `undo()` $\times 2$ $\rightarrow$ `redo()` $\times 2$ $\rightarrow$ `text()` | `"A B"` (khôi phục đủ thứ tự ban đầu) | `"A B"` (Đạt) |
| **Viết mới xen giữa** | `write("A")` $\rightarrow$ `write("B")` $\rightarrow$ `undo()` $\rightarrow$ `write("C")` $\rightarrow$ `redo()` $\rightarrow$ `undo()` $\rightarrow$ `text()` | `"A"` (lần `redo` bỏ qua `"B"`, lần `undo` gỡ `"C"`) | `"A"` (Đạt) |

## 7. Vì sao hai ngăn xếp phù hợp với hoàn tác, làm lại hơn là một hàng đợi?

* **Bản chất LIFO (Last-In, First-Out - Vào sau, Ra trước):** Khi người bán soạn thảo, cụm từ **vừa mới viết gần nhất** chính là cụm từ đầu tiên cần bị gỡ bỏ khi bấm Hoàn tác. Tương tự, cụm từ **vừa mới bị gỡ gần nhất** phải là cụm từ đầu tiên được khôi phục khi bấm Làm lại. Cấu trúc **Ngăn xếp (Stack)** hỗ trợ thao tác thêm/xóa tại đỉnh với độ phức tạp $O(1)$, khớp hoàn toàn với quy luật này.
* **Sự bất cập của Hàng đợi (Queue - FIFO):** Hàng đợi hoạt động theo nguyên tắc *Vào trước, Ra trước*. Nếu dùng một hàng đợi, thao tác gỡ bỏ mặc định sẽ xóa mất cụm từ đầu tiên của đoạn mô tả (ví dụ xóa chữ `"Tai nghe"` thay vì `"chống ồn"`), làm đảo lộn cấu trúc câu. Nếu cố tình lấy phần tử ở cuối hàng đợi thì sẽ mất đi đặc tính của hàng đợi hoặc tốn chi phí dịch chuyển phần tử $O(n)$.