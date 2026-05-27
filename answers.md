# PHẦN A — KIỂM TRA ĐỌC HIỂU (20 điểm)

## Câu A1 (5đ) — Function Declaration vs Expression vs Arrow

### 1. Viết hàm tinhThueBaoHiem(luong) theo 3 cách

#### Cách 1: Function Declaration (Khai báo hàm)
```javascript
function tinhThueBaoHiem(luong) {
    let thue = luong > 11000000 ? luong * 0.1 : 0;
    let thuc_nhan = luong - thue;
    return { thue: thue, thuc_nhan: thuc_nhan };
}
```
#### Cách 2: Function Expression (Biểu thức hàm)
```javascript
const tinhThueBaoHiem = function(luong) {
    let thue = luong > 11000000 ? luong * 0.1 : 0;
    let thuc_nhan = luong - thue;
    return { thue: thue, thuc_nhan: thuc_nhan };
};
```
#### Cách 3: Arrow Function (Hàm mũi tên)
```javascript
const tinhThueBaoHiem = (luong) => {
    let thue = luong > 11000000 ? luong * 0.1 : 0;
    let thuc_nhan = luong - thue;
    return { thue: thue, thuc_nhan: thuc_nhan };
};
```
#### 2. Sự khác nhau về Hoisting giữa 3 cách
CÓ KHÁC NHAU. Bản chất cơ chế Hoisting hoạt động hoàn toàn khác biệt giữa Cách 1 với Cách 2 & 3.

📌Đối với Function Declaration (Cách 1)
Giải thích: Cách này có Hoisting toàn phần (Both declaration and definition are hoisted). JavaScript Engine sẽ đưa toàn bộ định nghĩa của hàm lên đầu phạm vi (scope) trước khi thực thi code.

Hệ quả: Bác có thể gọi hàm trước khi dòng code khai báo nó xuất hiện.

Ví dụ code:
```javascript
// Gọi hàm trước khi khai báo -> Chạy BÌNH THƯỜNG
console.log(tinhThueBaoHiem(15000000)); // Kết quả: { thue: 1500000, thuc_nhan: 13500000 }

function tinhThueBaoHiem(luong) {
    let thue = luong > 11000000 ? luong * 0.1 : 0;
    return { thue: thue, thuc_nhan: luong - thue };
}
```
📌 Đối với Function Expression & Arrow Function (Cách 2 & 3)
Giải thích: Khi gán hàm vào một biến (như const hoặc let), cơ chế Hoisting sẽ tuân theo quy tắc của biến đó. Biến const/let dính vào vùng chết tạm thời (Temporal Dead Zone - TDZ) và không được khởi tạo giá trị cho đến khi code chạy tới dòng khai báo.

Hệ quả: Bác gọi hàm trước khi khai báo sẽ lập tức ăn ngay lỗi sập chương trình (ReferenceError).

Ví dụ code:
```javascript
// Gọi hàm trước khi khai báo -> LỖI NGAY LẬP TỨC
console.log(tinhThueBaoHiem(15000000)); 
// ❌ ReferenceError: Cannot access 'tinhThueBaoHiem' before initialization

const tinhThueBaoHiem = (luong) => {
    let thue = luong > 11000000 ? luong * 0.1 : 0;
    return { thue: thue, thuc_nhan: luong - thue };
};
```
## Câu A2 (5đ) — Scope & Closure

### 1. Dự đoán Output

#### 📌 Đoạn 1:
```javascript
console.log(c.increment());  // → 1
console.log(c.increment());  // → 2
console.log(c.increment());  // → 3
console.log(c.decrement());  // → 2
console.log(c.getCount());   // → 2
```
#### 📌 Đoạn 2 (Sau 200ms):
```
var: 3
var: 3
var: 3
let: 0
let: 1
let: 2
```
#### Đoạn 1 hoạt động như vậy vì:
```
Hàm counter() tạo ra một phạm vi (scope) lưu trữ biến count = 0.

Khi hàm trả về một object chứa 3 hàm con (increment, decrement, getCount), cả 3 hàm này đều tạo ra một Closure. Chúng "đóng gói" và cùng chia sẻ chung một tham chiếu đến biến count ở môi trường cha.

Do đó, mọi hành động tăng/giảm đều trực tiếp thay đổi trên cùng một biến count lưu trong bộ nhớ, giúp dữ liệu được giữ trạng thái (state) liên tục.
```
#### var và let cho kết quả khác nhau trong vòng lặp setTimeout vì:
 Bản chất sự khác biệt nằm ở Phạm vi hoạt động (Scope) của biến và cách Closure bắt giá trị:

##### Vòng lặp dùng var
```
Phạm vi
var có phạm vi hàm/toàn cục (Function/Global Scope). Nó không bị giới hạn bởi khối lệnh {} của vòng lặp for.

Cơ chế khởi tạo
Cả 3 lượt lặp đều dùng chung duy nhất một ô nhớ biến i.

Khi setTimeout chạy

Sau 100ms, khi hàm callback của setTimeout được lôi ra chạy thì vòng lặp for đã kết thúc từ lâu và biến i lúc này đã tăng lên đến 3. Do dùng chung ô nhớ, cả 3 callback đều in ra giá trị hiện tại của i là 3
```
##### Vòng lặp dùng let
```
Phạm vi
let có phạm vi khối (Block Scope). Nó chỉ tồn tại và có giá trị bên trong cặp đóng mở ngoặc {} của mỗi lượt lặp.

Cơ chế khởi tạo
Mỗi lượt lặp, JavaScript Engine lại tạo ra một biến j mới tinh nằm ở một ô nhớ độc lập cho lượt lặp đó.

Khi setTimeout chạy
Sau 200ms, các callback chạy lên. Vì mỗi hàm callback tạo ra một Closure giữ riêng tham chiếu đến biến j độc lập của từng lượt lặp ("chụp lại" khoảnh khắc đó), chúng in ra đúng các giá trị: 0, 1, 2.
```
## Câu A3 (5đ) — Array Methods

Giả định mảng ban đầu: `const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];`

### 1. Lấy các số chẵn
```javascript
const soChan = nums.filter(n => n % 2 === 0);
```
### 2. Nhân mỗi số với 3
```
const nhanBa = nums.map(n => n * 3);
```
### 3. Tính tổng tất cả
```
const tong = nums.reduce((acc, n) => acc + n, 0);
```
### 4. Tìm số đầu tiên > 7
```
const dauTienLonHon7 = nums.find(n => n > 7);
```
### 5. Kiểm tra CÓ số > 10 không
```
const coSoLonHon10 = nums.some(n => n > 10);
```
### 6. Kiểm tra TẤT CẢ đều > 0
```
const tatCaLonHon0 = nums.every(n => n > 0);
```
### 7. Tạo mảng "Số X là [chẵn/lẻ]"
```
const chuoiChanLe = nums.map(n => `Số ${n} là ${n % 2 === 0 ? "chẵn" : "lẻ"}`);
```
### 8. Đảo ngược mảng (không mutate mảng gốc)
```
const daoNguoc = [...nums].reverse(); // Sử dụng Spread Operator [...] để nhân bản trước khi đảo ngược
```