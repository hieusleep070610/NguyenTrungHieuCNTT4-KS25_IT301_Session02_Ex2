# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |Không |In từng đầu sách theo số thứ tự, sau đó in dòng tổng kết |Không có |
| 2 |Mã sách, Số lượng nhập thêm,Nếu là sách mới Tên sách, giá, số lượng |Đã cộng thêm số sách với mã ... |Số lượng / giá bán sai |
| 3 |Mã sách,Số lượng bán |Trừ số tồn và in số cuốn còn lại |Mã không có |
| 4 |Không |In ra 3 sách có tồn kho nhiều nhất |Nếu kho có ít hơn 3 đầu sách |
| Menu |Chọn chức năng (1-5) |Chọn đúng 1-5 |Nhập sai lựa chọn ngoài choice (1-5) |

## 2. Luồng chương trình

Chức năng 1: Duyệt danh sách kho từ đầu đến cuối, in từng dòng kèm chỉ số 1..n, cộng dồn a = len(kho), b = sum(ton), c = sum(ton * gia), rồi in dòng Tổng: <a> đầu sách, <b> cuốn, trị giá <c>..

Chức năng 2:

Nhập ma_sach .

Tìm trong kho:

Nếu đã có: In Mã đã có -> nhập so_luong_them. Xác thực số nguyên dương ; nếu sai in lỗi và giữ nguyên kho; nếu đúng thì cộng dồn ton += so_luong_them và in tồn mới.

Nếu chưa có: Nhập ten_sach, gia_ban, so_luong_nhap. Kiểm tra mã/tên không rỗng, không trùng mã; kiểm tra gia_ban và so_luong_nhap là số nguyên dương. Hợp lệ thì thêm vào cuối danh sách kho.

Chức năng 3:

Nhập ma_sach, tìm đầu sách tương ứng. Nếu không thấy, in Lỗi: Mã sách <MÃ> không có trong kho..

Nhập so_luong_ban, kiểm tra số nguyên dương . Nếu sai, in lỗi và giữ nguyên tồn.

So sánh so_luong_ban với so_luong_ton: nếu so_luong_ban > so_luong_ton, in Lỗi: Không đủ sách: còn <n> cuốn và giữ nguyên tồn; ngược lại trừ so_luong_ton -= so_luong_ban và in số cuốn còn lại.

Chức năng 4:

Tạo danh sách tạm chứa các mục  và sắp xếp giảm dần theo so_luong_ton, giữ nguyên thứ tự gốc khi bằng nhau 

Lấy tối đa 3 phần tử đầu tiên để in ra, tuyệt đối không gán đè hay sắp xếp trực tiếp lên danh sách kho gốc.

*Thoát chương trình

In Đã đóng sổ kho. Hẹn gặp lại! và thoát vòng lặp.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Vì sao không được sắp xếp thẳng trên danh sách kho?

Nếu sắp xếp thẳng sẽ thay đổi thứ tự theo danh sách ở mảng gốc làm sai thao tác ở các chức năng khác

Cách của bạn tốn thêm bao nhiêu bộ nhớ phụ theo n:

Tốn thêm n lần bộ nhớ

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
|1. Xem kho sách |O(n) |Phải duyệt qua toàn bộ $n$ đầu sách để in từng dòng và tính tổng số đầu sách, tổng số cuốn, tổng trị giá. |
|2. Nhập sách   |O(n)  |Tìm kiếm tuyến tính qua tối đa $n$ đầu sách để kiểm tra mã sách đã tồn tại hay chưa   |
|3. Bán sách|O(n)|Tìm kiếm mã sách trong danh sách kho có n phần tử tốn O(n); việc kiểm tra tồn và trừ số lượng tốn O(1).|
|4.Top 3 sách tồn nhiều nhất|O(n log n)|Sắp xếp danh sách $n$ phần tử bằng Timsort |