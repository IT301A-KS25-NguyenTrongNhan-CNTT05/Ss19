# Phân tích lỗi: Ô "Chuyến rẻ nhất" trên ứng dụng FUTA

## 1. Cây chia và các lần trộn của mã hiện tại (dùng dấu `<`)
Dữ liệu ban đầu (ghi gọn dạng `Mã(giá)`):
`[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]`

**Quá trình chia (Divide):**
- Cấp 0: `[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]`
  - Nhánh trái (Cấp 1): `[FT101(250), FT108(290), FT102(310)]`
    - Cấp 2 (trái): `[FT101(250)]`
    - Cấp 2 (phải): `[FT108(290), FT102(310)]`
      - Cấp 3: `[FT108(290)]` và `[FT102(310)]`
  - Nhánh phải (Cấp 1): `[FT103(250), FT110(275), FT105(290)]`
    - Cấp 2 (trái): `[FT103(250)]`
    - Cấp 2 (phải): `[FT110(275), FT105(290)]`
      - Cấp 3: `[FT110(275)]` và `[FT105(290)]`

**Quá trình trộn (Merge) ở mã lỗi (`<`):**
1. Trộn `[FT108(290)]` và `[FT102(310)]` → `[FT108(290), FT102(310)]`
2. Trộn `[FT101(250)]` và `[FT108(290), FT102(310)]` → `[FT101(250), FT108(290), FT102(310)]`
3. Trộn `[FT110(275)]` và `[FT105(290)]` → `[FT110(275), FT105(290)]`
4. Trộn `[FT103(250)]` và `[FT110(275), FT105(290)]` → `[FT103(250), FT110(275), FT105(290)]`
5. **Trộn cuối cùng:** `[FT101(250), FT108(290), FT102(310)]` và `[FT103(250), FT110(275), FT105(290)]`
   - `250 < 250` là `False` → lấy `FT103(250)` trước `FT101(250)`.
   - `250 < 275` là `True` → lấy `FT101(250)`.
   - `290 < 275` là `False` → lấy `FT110(275)`.
   - `290 < 290` là `False` → lấy `FT105(290)` trước `FT108(290)`.
   - `290 < hết` → lấy `FT108(290)`.
   - `310 < hết` → lấy `FT102(310)`.
   - **Kết quả cuối cùng:** `[FT103(250), FT101(250), FT110(275), FT105(290), FT108(290), FT102(310)]`.

---

## 2. Ở lần trộn nào FT103 bị đưa lên trước FT101?
- Xảy ra ở **lần trộn cuối cùng (lần 5)** khi trộn hai nửa:
  - `left = [FT101(250), FT108(290), FT102(310)]`
  - `right = [FT103(250), FT110(275), FT105(290)]`
- Phép so sánh quyết định là `key(left[0]) < key(right[0])`, tương đương `250 < 250`. Kết quả là `False`, khiến chương trình rơi vào nhánh `else` và lấy `right[0]` là `FT103` đưa vào trước `FT101`.

---

## 3. Vì sao dấu `<` làm mất tính ổn định?
- **Phát biểu tính ổn định (Stability):** Một thuật toán sắp xếp được gọi là ổn định nếu hai phần tử có cùng khóa (`key`) giữ nguyên thứ tự tương đối ban đầu sau khi sắp xếp.
- **Vị trí cần tính ổn định:** Trong bước so sánh và chọn phần tử của vòng trộn (`while i < len(left) and j < len(right)`).
- Vì `left` luôn chứa các phần tử đứng trước `right` trong mảng gốc, khi `key(left[i]) == key(right[j])`, ta bắt buộc phải lấy phần tử bên trái (`left[i]`) trước. Dùng dấu `<` sẽ đẩy trường hợp bằng nhau xuống nhánh `else` (lấy `right[j]`), làm đảo lộn thứ tự ban đầu và phá vỡ tính ổn định.
- **Cách sửa:** Đổi `<` thành `<=`:
  ```python
  if key(left[i]) <= key(right[j]):