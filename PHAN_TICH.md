# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
| --------- | -------------------- | -------- |
| `shelf = BoxStack()` | `[]` | - |
| `shelf.push("TH01")` | `['TH01']` | - |
| `shelf.push("TH02")` | `['TH01', 'TH02']` | - |
| `shelf.push("TH03")` | `['TH01', 'TH02', 'TH03']` | - |
| `shelf.peek()` | `['TH01', 'TH02', 'TH03']` | `"TH01"` |
| `shelf.pop()` | `['TH02', 'TH03']` | `"TH01"` |
| `shelf.size()` | `['TH02', 'TH03']` | `2` |
| `shelf.peek()` | `['TH02', 'TH03']` | `"TH02"` |
| `shelf.pop()` | `['TH03']` | `"TH02"` |
| `shelf.pop()` | `[]` | `"TH03"` |
| `shelf.is_empty()` | `[]` | `True` |
| `shelf.peek()` | `[]` | Ném lỗi `IndexError: list index out of range` |

- **Thùng được coi là "trên cùng" trong mã hiện tại:** Thùng `TH01` (được đưa vào đầu tiên, nằm ở chỉ số 0 của list) bị coi sai thành thùng trên cùng.

## 2. Đỉnh ở đầu hay cuối list; push và pop

- **Vị trí đỉnh và thao tác `push`/`pop` trong mã hiện tại:**
  - Mã hiện tại đặt đỉnh ở đầu list đối với thao tác `pop()` và `peek()` (truy cập/xóa phần tử tại `_items[0]`), nhưng lại đặt phần tử mới vào cuối list đối với thao tác `push()` (`_items.append(box)`).
  - `push` và `pop` **không làm việc ở cùng một đầu**. `push` thực hiện ở cuối list, còn `pop` lại thực hiện ở đầu list.

- **Điều kiện để có tính chất "vào sau, ra trước" (LIFO):**
  - Để ngăn xếp hoạt động đúng theo nguyên tắc LIFO (vào sau, ra trước), các thao tác `push` (thêm phần tử) và `pop` (lấy phần tử) bắt buộc phải diễn ra ở **cùng một đầu** của danh sách (đỉnh ngăn xếp).
  - Nếu một đầu để chèn và đầu kia để xóa, cấu trúc dữ liệu sẽ trở thành Hàng đợi (Queue) hoạt động theo nguyên tắc FIFO (vào trước, ra trước). Với Python list, đỉnh nên chọn ở cuối list (dùng `append()` và `pop()`) để đạt hiệu năng $O(1)$.

- **Cài đặt ngăn xếp bằng chuỗi nút (Linked List):**
  - **Vị trí đặt đỉnh:** Đỉnh (top) nên được đặt ở **head** (đầu chuỗi nút).
  - **Vì sao:** Trong danh sách liên kết đơn, các thao tác thêm (`push`) và xóa (`pop`) ở `head` chỉ cần cập nhật con trỏ head nên đều đạt độ phức tạp $O(1)$. Nếu đặt đỉnh ở `tail`, thao tác `pop()` ở tail yêu cầu duyệt toàn bộ chuỗi nút từ head để tìm nút áp chót, dẫn đến độ phức tạp $O(n)$.
  - **Máy quét có phải sửa gì không:** Máy quét **không cần sửa gì**, vì nó chỉ giao tiếp qua giao diện ADT công khai (`push`, `pop`, `peek`, `is_empty`, `size`). Việc thay đổi cấu trúc dữ liệu bên trong từ List sang Linked List đã được đóng gói hoàn toàn bên trong lớp `BoxStack`.

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

- **Số tham chiếu dịch trong mã hiện tại:**
  - Mỗi lần gọi `pop(0)`, phần tử đầu tiên bị xóa, $n - 1$ phần tử còn lại trong list phải dịch chuyển sang trái 1 vị trí ($n - 1$ tham chiếu dịch chuyển).
  - Khi lấy hết chồng gồm $n$ thùng bằng `pop(0)`, tổng số lượt dịch tham chiếu là $(n - 1) + (n - 2) + ... + 1 + 0 = \frac{n(n - 1)}{2}$ lượt. Lấy hết chồng tốn $O(n^2)$.

- **Số tham chiếu dịch sau khi sửa:**
  - Mỗi lần gọi `pop()` (mặc định xóa phần tử cuối list), số tham chiếu dịch là $0$ vì không cần di chuyển bất kỳ phần tử nào khác trong list.
  - Mỗi thao tác `pop()` tốn $O(1)$, và lấy hết chồng $n$ thùng tốn tổng thời gian $O(n)$.

- **Bảng độ phức tạp Big-O:**

| Thao tác | Trước khi sửa | Sau khi sửa |
| --- | --- | --- |
| `push(box)` | $O(1)$ amortized | $O(1)$ amortized |
| `pop()` | $O(n)$ | $O(1)$ |
| `peek()` | $O(1)$ | $O(1)$ |
| Lấy hết $n$ thùng | $O(n^2)$ | $O(n)$ |

## 4. peek trên chồng rỗng

- **Nguyên nhân:** Phương thức `peek()` trong mã ban đầu chỉ thực hiện `return self._items[0]` mà không kiểm tra xem danh sách có rỗng hay không. Khi danh sách `_items` rỗng (`[]`), việc truy cập chỉ số `[0]` làm phát sinh ngoại lệ mặc định của Python: `IndexError: list index out of range`.
- **Cách sửa theo đặc tả:** Thêm bước kiểm tra `if self.is_empty(): raise IndexError("ngăn xếp rỗng")` vào đầu phương thức `peek()` trước khi truy cập phần tử cuối `self._items[-1]`.

## 5. Các thứ tự lấy ra có thể với 3 thùng

Với 3 thùng `TH01`, `TH02`, `TH03` được đưa vào theo thứ tự đó, có **5 thứ tự lấy ra** (pop sequence) hợp lệ đối với ngăn xếp (tương ứng với số Catalan $C_3 = 5$):

1. **TH03, TH02, TH01**: `push(TH01)` $\rightarrow$ `push(TH02)` $\rightarrow$ `push(TH03)` $\rightarrow$ `pop()` $\rightarrow$ `pop()` $\rightarrow$ `pop()`
2. **TH02, TH03, TH01**: `push(TH01)` $\rightarrow$ `push(TH02)` $\rightarrow$ `pop()` $\rightarrow$ `push(TH03)` $\rightarrow$ `pop()` $\rightarrow$ `pop()`
3. **TH02, TH01, TH03**: `push(TH01)` $\rightarrow$ `push(TH02)` $\rightarrow$ `pop()` $\rightarrow$ `pop()` $\rightarrow$ `push(TH03)` $\rightarrow$ `pop()`
4. **TH01, TH03, TH02**: `push(TH01)` $\rightarrow$ `pop()` $\rightarrow$ `push(TH02)` $\rightarrow$ `push(TH03)` $\rightarrow$ `pop()` $\rightarrow$ `pop()`
5. **TH01, TH02, TH03**: `push(TH01)` $\rightarrow$ `pop()` $\rightarrow$ `push(TH02)` $\rightarrow$ `pop()` $\rightarrow$ `push(TH03)` $\rightarrow$ `pop()`

- **Thứ tự TH01, TH02, TH03 có xảy ra được không?**
  - **CÓ xảy ra được.** Thứ tự này xảy ra khi xếp và lấy xen kẽ từng thùng ngay lập tức (kịch bản thứ 5 ở trên): `push(TH01)` rồi `pop()` lấy `TH01`, sau đó `push(TH02)` rồi `pop()` lấy `TH02`, cuối cùng `push(TH03)` rồi `pop()` lấy `TH03`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --------- | -------------------- | ------------ |
| 1. Chồng rỗng (gọi `pop()` hoặc `peek()`) | Ném `IndexError("ngăn xếp rỗng")` | Ném `IndexError("ngăn xếp rỗng")` đúng đặc tả |
| 2. Chồng 1 thùng (`push("TH01")`, gọi `peek()`, `pop()`, `is_empty()`) | `peek()` trả về `"TH01"`, `pop()` trả về `"TH01"`, `is_empty()` trả về `True` | Đã kiểm tra: `peek()` $\rightarrow$ `"TH01"`, `pop()` $\rightarrow$ `"TH01"`, `is_empty()` $\rightarrow$ `True` |
| 3. Push sau khi đã pop (`push("TH01")`, `push("TH02")`, `pop()`, `push("TH03")`, `peek()`) | `pop()` trả về `"TH02"`, `peek()` trả về `"TH03"`, `size()` là `2` | Đã kiểm tra: `pop()` $\rightarrow$ `"TH02"`, `peek()` $\rightarrow$ `"TH03"`, `size()` $\rightarrow$ `2` |
| 4. Peek liên tiếp hai lần (`push("TH01")`, `push("TH02")`, `peek()`, `peek()`) | Cả 2 lần `peek()` đều trả về `"TH02"`, `size()` giữ nguyên `= 2` | Đã kiểm tra: Trả về `"TH02"` cả 2 lần, kích thước không đổi |
