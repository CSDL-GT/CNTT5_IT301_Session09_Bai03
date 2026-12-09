# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách** | - `sub_choice` (`str`): `"1"` hoặc `"2"`<br>- Nếu chọn `"2"`: `start_text` (`str` biểu diễn số nguyên `1..n`) | - Cách `1`: Chuỗi `KH101 -> ... -> None` và `Tổng: <n> khách`<br>- Cách `2`: Tối đa 3 dòng dạng `<vị trí>. <mã>` | - Menu phụ khác `1`, `2`: `Lựa chọn không hợp lệ.`<br>- Danh sách rỗng khi xem trang: `Lỗi: Danh sách đặt cọc đang trống`<br>- `start_text` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>- `start_text < 1` hoặc `> n`: `Lỗi: Vị trí phải từ 1 đến <n>`<br>- Trang cuối (`start = n - 1`): chỉ in 2 khách cuối (không lỗi) |
| **2. Khách đặt cọc** | - `code_text` (`str`: mã `"KH"` + 3 chữ số, không phân biệt hoa/thường hay khoảng trắng đầu cuối) | - `Đã nhận cọc của <MÃ>, vị trí <n>.` | - Mã sai định dạng: `Lỗi: Mã khách phải có dạng KH và 3 chữ số`<br>- Mã trùng trong danh sách: `Lỗi: Khách <MÃ> đã có trong danh sách`<br>- Danh sách rỗng trước đó: nút mới trở thành cả `head` lẫn `tail` (`vị trí 1`) |
| **3. Chèn khách ưu tiên** | - `code_text` (`str`: mã khách)<br>- `pos_text` (`str` biểu diễn số nguyên `1..n+1`) | - `Đã chèn ưu tiên <MÃ> vào vị trí <pos>.` | - Kiểm tra mã trước, vị trí sau:<br>  + Mã sai dạng: `Lỗi: Mã khách phải có dạng KH và 3 chữ số`<br>  + Mã đã tồn tại: `Lỗi: Khách <MÃ> đã có trong danh sách`<br>  + `pos_text` không nguyên: `Lỗi: Vị trí phải là số nguyên`<br>  + `pos_text < 1` hoặc `> n + 1`: `Lỗi: Vị trí phải từ 1 đến <n + 1>`<br>- Chèn vị trí `1` cập nhật `head` (và `tail` nếu rỗng); chèn vị trí `n + 1` cập nhật `tail` |
| **4. Hủy suất theo vị trí** | - `pos_text` (`str` biểu diễn số nguyên `1..n`) | - `Đã hủy suất của <MÃ> ở vị trí <pos>.` | - Danh sách trống (`n = 0`): `Lỗi: Danh sách đặt cọc đang trống`<br>- `pos_text` không nguyên: `Lỗi: Vị trí phải là số nguyên`<br>- `pos_text < 1` hoặc `> n`: `Lỗi: Vị trí phải từ 1 đến <n>`<br>- Hủy vị trí `1` dời `head` (nếu hết nút thì `head = tail = None`); hủy vị trí `n` lùi `tail` về nút `n - 1` |
| **5. Thoát** | - `choice = "5"` (`str`) | - `Đã thoát chương trình.` và kết thúc vòng lặp | - Menu chính ngoài `1..5`: `Lựa chọn không hợp lệ.` và lặp lại menu |

---

## 2. Luồng chương trình

1. **Khởi tạo:** Gọi `customers = make_list()` tạo danh sách liên kết đơn gồm 5 khách mẫu `KH101 -> KH102 -> KH103 -> KH104 -> KH105 -> None` với `head = KH101`, `tail = KH105`.
2. **Vòng lặp chính (`while True`):**
   - Gọi `show_menu()` in menu 5 chức năng.
   - Đọc chuỗi lựa chọn `choice`.
   - Rẽ nhánh theo `choice`:
     - **`"1"` (Xem danh sách):** Đọc `sub_choice`. Nếu `"1"` thì gọi `customers.to_text()` và `customers.count()`; nếu `"2"` thì đọc `start_text`, gọi `page(customers, start_text)` trong khối `try...except ValueError` và in từng cặp `(vị trí, mã)`; ngược lại in `"Lựa chọn không hợp lệ."`.
     - **`"2"` (Khách đặt cọc):** Đọc `code_text`, gọi `deposit(customers, code_text)` (chuẩn hóa mã $\rightarrow$ kiểm tra hợp lệ/trùng $\rightarrow$ `add_last` $\rightarrow$ trả về `(mã, vị trí)`).
     - **`"3"` (Chèn ưu tiên):** Đọc `code_text` và `pos_text`, gọi `prioritize(customers, code_text, pos_text)` (kiểm tra mã trước $\rightarrow$ kiểm tra vị trí `1..n+1` $\rightarrow$ `insert_at(pos - 1, code)`).
     - **`"4"` (Hủy suất):** Đọc `pos_text`, gọi `cancel_at(customers, pos_text)` (kiểm tra danh sách rỗng $\rightarrow$ kiểm tra vị trí `1..n` $\rightarrow$ `remove_at(pos - 1)`).
     - **`"5"` (Thoát):** In thông báo thoát và `break` khỏi vòng lặp.
     - **Khác:** In `"Lựa chọn không hợp lệ."`.
3. **Xử lý ngoại lệ tập trung:** Mọi lỗi nghiệp vụ (`ValueError`) đều được bắt tại `main()` và in theo đúng mẫu `Lỗi: <thông báo>`, đảm bảo chương trình không bao giờ dừng đột ngột.

---

## 3. Sơ đồ con trỏ khi chèn, hủy

### (a) Chèn vào vị trí 1 (`index = 0`, ví dụ chèn `KH099` vào đầu `KH101 -> KH102`)

* **Thay đổi:**
  * `new_node.next` trỏ tới `head` cũ (`KH101`).
  * `head` chuyển sang trỏ tới `new_node` (`KH099`).
  * `tail` giữ nguyên (trừ khi danh sách ban đầu rỗng thì `tail = new_node`).

```text
Trước:  head -> [KH101] -> [KH102] <- tail

Bước 1: [KH099].next = head
        [KH099] ──┐
                  ▼
        head -> [KH101] -> [KH102] <- tail

Bước 2: head = [KH099]
        head -> [KH099] -> [KH101] -> [KH102] <- tail
```

### (b) Chèn vào giữa (ví dụ chèn `KH150` vào vị trí 2 — sau `prev = KH101`, trước `KH102`)

* **Thay đổi:**
  * `new_node.next` trỏ tới `prev.next` (`KH102`).
  * `prev.next` chuyển sang trỏ tới `new_node` (`KH150`).
  * `head` và `tail` không đổi.

```text
Trước:  head -> [KH101] ---------> [KH102] <- tail
                  (prev)

Bước 1 & 2: [KH150].next = prev.next ; prev.next = [KH150]
        head -> [KH101] -> [KH150] -> [KH102] <- tail
```

### (c) Chèn vào vị trí `n + 1` (`index = n`, ví dụ chèn `KH106` vào cuối `KH101 -> KH102`)

* **Thay đổi:**
  * `tail.next` (`KH102.next`) trỏ tới `new_node` (`KH106`).
  * `tail` chuyển sang trỏ tới `new_node` (`KH106`).
  * `head` giữ nguyên (trừ khi danh sách rỗng thì `head = new_node`).

```text
Trước:  head -> [KH101] -> [KH102] <- tail

Bước 1: tail.next = [KH106]
        head -> [KH101] -> [KH102] -> [KH106]
                             ▲
                            tail

Bước 2: tail = [KH106]
        head -> [KH101] -> [KH102] -> [KH106] <- tail
```

### (d) Hủy vị trí `n` (`index = n - 1`, ví dụ hủy `KH103` ở cuối `KH101 -> KH102 -> KH103`)

* **Thay đổi:**
  * Tìm nút đứng trước nút cuối: `prev` (`KH102`).
  * `prev.next` gán bằng `None` (cắt liên kết tới `KH103`).
  * `tail` lùi về trỏ tới `prev` (`KH102`).
  * `head` giữ nguyên (nếu danh sách chỉ có 1 nút thì `head = tail = None`).

```text
Trước:  head -> [KH101] -> [KH102] -> [KH103] <- tail
                             (prev)    (target)

Bước 1: prev.next = target.next (None)
        head -> [KH101] -> [KH102] -> None     [KH103] <- tail

Bước 2: tail = prev
        head -> [KH101] -> [KH102] -> None
                             ▲
                            tail
```

---

## 4. Số node đi qua và Big-O

*(Quy ước: $n$ là số node hiện có; $k$ là vị trí người dùng nhập $1 \le k \le n$, tương ứng chỉ số `index = k - 1`)*

| Phương thức | Số node đi qua (vị trí $k$) | Big-O |
|---|---|---|
| `get(index)` (`index = k - 1`) | Đi qua $k$ node (bắt đầu từ `head` bước $k - 1$ lần để tới node thứ $k$) | $O(n)$ (trường hợp xấu nhất $k = n$; $O(1)$ nếu $k = 1$) |
| `insert_at(index, value)` | - $k = 1$ (`index = 0`): $0$ node duyệt (chỉ thao tác `head`)<br>- $k = n + 1$ (`index = n`): $0$ node duyệt trực tiếp nhờ `tail` *(cộng $n$ node nếu gọi `count()` kiểm tra biên)*<br>- $1 < k \le n$: đi tới nút `k - 1` (qua $k - 1$ node) | $O(n)$ (tổng quát vì cần `count()` hoặc duyệt tới `k - 1`; riêng chèn đầu/cuối nếu bỏ qua bước đếm lại là $O(1)$) |
| `remove_at(index)` | - $k = 1$ (`index = 0`): $1$ node (`head`)<br>- $1 < k \le n$ (kể cả xóa cuối $k = n$): phải duyệt từ `head` tới nút `k - 1` (qua $k - 1$ node) vì danh sách đơn không có con trỏ ngược từ `tail` | $O(n)$ (riêng xóa đầu $k = 1$ là $O(1)$ nếu không tính `count()`) |
| `page(customers, start_text)` | Đi qua `start - 1` node để tới điểm bắt đầu trang, sau đó duyệt thêm tối đa `PAGE_SIZE` ($= 3$) node | $O(n)$ (do bước tìm vị trí bắt đầu `start` và gọi `count()`) |

---

## 5. So với list Python

Khi **chèn một khách ưu tiên vào vị trí 1 (đầu danh sách)**:

* **Với danh sách liên kết đơn (`PreorderList`):**
  * **Chi phí thực hiện:** Chỉ tạo 1 `Node` mới và cập nhật đúng 2 tham chiếu (`new_node.next = head` và `head = new_node`) $\rightarrow$ $O(1)$ thao tác con trỏ, hoàn toàn không phụ thuộc danh sách đang có $5$ hay $500.000$ khách.
  * **Đánh đổi:** Tốn thêm bộ nhớ lưu con trỏ `next` trên mỗi nút, các nút nằm rải rác trên bộ nhớ (kém tận dụng CPU cache) và khi cần nhảy tới vị trí thứ $k$ hoặc tìm nút liền trước `tail` để hủy cuối phải duyệt tuần tự từ `head` ($O(n)$).
* **Với `list` Python (mảng động liền kề):**
  * **Chi phí thực hiện:** Để chèn vào chỉ số `0`, toàn bộ $n$ tham chiếu phần tử hiện có trong mảng phải dịch chuyển sang phải một ô nhớ để nhường chỗ đầu tiên $\rightarrow$ $O(n)$ phép sao chép tham chiếu (và có thể phát sinh cấp phát lại vùng nhớ mới nếu mảng đầy).
  * **Đánh đổi:** Bù lại, `list` truy cập phần tử bất kỳ theo chỉ số `lst[k - 1]` hay xóa phần tử cuối `lst.pop()` đều đạt $O(1)$ và tiết kiệm bộ nhớ hơn trên mỗi phần tử.