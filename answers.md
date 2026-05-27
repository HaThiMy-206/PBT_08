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

