# Giải thích về thuộc tính `flex` và cơ chế chia tỉ lệ của `flex: 1`

## 1. Bản chất của thuộc tính `flex`

Thuộc tính `flex` thực chất là cách viết tắt của **3 thuộc tính con** ghép lại:

```scss
flex: <flex-grow> <flex-shrink> <flex-basis>;
```

- **`flex-grow` (hệ số phình):** Khi còn **dư chỗ trống**, phần tử này được chia mấy phần? *(Mặc định: `0` — không lấy thêm chỗ).*
- **`flex-shrink` (hệ số co):** Khi màn hình **chật**, phần tử này co lại theo tỉ lệ nào? *(Mặc định: `1`).*
- **`flex-basis` (kích thước xuất phát):** Trước khi chia chỗ trống, phần tử này rộng bao nhiêu? *(Mặc định: `auto` — rộng đúng bằng nội dung bên trong).*

---

## 2. Khi viết `flex: 1`, trình duyệt hiểu ngầm là gì?

Khi viết ngắn gọn `flex: 1;`, trình duyệt tự dịch ra thành:

```scss
flex: 1 1 0%;
// flex-grow: 1   -> đòi 1 phần chỗ trống
// flex-shrink: 1 -> được phép co khi thiếu chỗ
// flex-basis: 0% -> kích thước xuất phát tính từ 0 (không tính theo độ dài chữ)
```

---

## 3. So sánh 2 trường hợp bằng con số thật

Giả sử khung cha `.contact-info` có chiều rộng **`1200px`** và `gap: 100px`.  
Phần diện tích thực tế để chia cho 2 cột là: `1200px - 100px = 1100px`.

### Trường hợp 1: Chỉ cột phải (Form) đặt `flex: 1`

```scss
.contact-info {
  display: flex;
  flex-direction: row;
  gap: 100px;
}

.contact-info-form {
  flex: 1;
  min-width: 0;
}
```

- **Cột trái (`.contact-info-content`)** không đặt `flex` → giữ mặc định là `flex: 0 1 auto`:
  - `flex-basis: auto`: lấy đúng chiều rộng theo nội dung bên trong (ví dụ dòng địa chỉ dài `750px`).
  - `flex-grow: 0`: không đòi thêm phần chỗ trống nào.
- **Cột phải (`.contact-info-form`)** đặt `flex: 1` (`1 1 0%`):
  - Là phần tử **duy nhất** có `flex-grow = 1`, nên nó chiếm trọn toàn bộ chỗ trống còn thừa: `1100px - 750px = 350px`.

**Kết quả:** Cột trái giữ nguyên độ rộng theo nội dung chữ, còn cột phải tự giãn ra lấp hết phần còn lại bên phải.

---

### Trường hợp 2: Cả 2 cột đều đặt `flex: 1`

```scss
.contact-info {
  display: flex;
  flex-direction: row;
  gap: 100px;
}

.contact-info-content,
.contact-info-form {
  flex: 1;
  min-width: 0;
}
```

- **Cột trái:** `flex: 1 1 0%` → xuất phát từ `0px`, nhận **1 phần**.
- **Cột phải:** `flex: 1 1 0%` → xuất phát từ `0px`, nhận **1 phần**.

Vì cả hai đều xuất phát từ `0%` (không ưu tiên cột nào nhiều chữ hơn), trình duyệt đem **toàn bộ `1100px`** chia cho tổng số phần (`1 + 1 = 2` phần):

- **Cột trái:** `1/2 × 1100px = 550px` (**50%**) *(chữ dài sẽ tự xuống dòng cho vừa `550px`)*.
- **Cột phải:** `1/2 × 1100px = 550px` (**50%**).

**Kết quả:** Hai cột chia đều đúng **50% – 50%**.

> **Mở rộng:** Nếu muốn chia tỉ lệ khác như **40% – 60%**, chỉ cần đặt cột trái `flex: 2;` và cột phải `flex: 3;` (tổng `2 + 3 = 5` phần → trái lấy `2/5`, phải lấy `3/5`).

---

## 4. Phân biệt `flex: 1` và `flex-grow: 1`

| Thuộc tính | Giá trị đầy đủ trình duyệt hiểu | Kết quả khi áp cho 2 cột |
|---|---|---|
| `flex-grow: 1;` | `flex: 1 1 auto;` | Cộng chiều rộng nội dung từng cột trước rồi mới chia đều phần **dư** → cột nhiều chữ hơn vẫn to hơn (**không ra 50 – 50**). |
| `flex: 1;` | `flex: 1 1 0%;` | Đặt mốc xuất phát về `0%` rồi chia đều toàn bộ không gian → chia chính xác **50 – 50**. |

---

## 5. Lỗi cần tránh: Đặt nhầm `display: flex` lên thẻ con

### Ví dụ code gây lỗi

```scss
.contact-info {
  display: flex;
  flex-direction: row;
  gap: 100px;
}

.contact-info-content {
  display: flex; // ❌ SAI: biến cột trái thành flex nằm ngang
}

.contact-info-form {
  display: flex; // ❌ KHÔNG CẦN: làm thẻ <form> bên trong bị co nhỏ lại
  flex: 1;
}
```

### Vì sao bị vỡ giao diện?

1. **`display: flex;` mặc định có hướng `flex-direction: row` (nằm ngang):**
   - Đặt `display: flex;` lên `.contact-info-content` sẽ khiến toàn bộ các thẻ `<p>`, `<address>` bên trong nó bị **xếp nằm ngang thành nhiều cột nhỏ** thay vì xuống dòng như bình thường.
   - Các dòng chữ xếp ngang nối đuôi nhau làm cột trái phình to bất thường, ép bẹp cột phải (`.contact-info-form`) sát vào mép.
2. **Nhầm lẫn giữa vai trò thẻ cha và thẻ con:**
   - **Chỉ thẻ CHA** (`.contact-info`) mới cần `display: flex;` để chia cột.
   - **Thẻ CON** (`.contact-info-content`, `.contact-info-form`) **không cần** `display: flex;` để dùng được `flex: 1;`.
   - Nếu đặt `display: flex;` (hướng `row`) lên `.contact-info-form`, thẻ `<form>` bên trong cũng sẽ co lại theo nội dung thay vì giãn `100%` chiều rộng cột.

### Cách viết đúng

```scss
.contact-info {
  display: flex;
  flex-direction: row;
  gap: 100px;
  max-width: 100%;
}

.contact-info-content {
  flex: 1;       // Chia đều 50-50 (bỏ dòng này nếu muốn cột trái rộng theo chữ)
  min-width: 0;
}

.contact-info-form {
  flex: 1;
  min-width: 0;
}
```

> **Lưu ý:** Chỉ thêm `display: flex;` vào thẻ con khi bạn muốn xếp **chính các phần tử nằm bên trong nó** bằng Flexbox (ví dụ muốn dùng `gap` để tạo khoảng cách đều giữa các thẻ `<p>` hoặc các ô input) — và khi đó **bắt buộc phải kèm theo `flex-direction: column;`**.

