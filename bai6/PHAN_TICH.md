# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

lần đầu head và tail đều trỏ vào TK101
thêm vào TK102 nhưng head và tail vẫn ở TK101
thêm vào TK103 tail lại ghi đè lên next của TK101 làm mất liên kết đến TK102

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

thêm dòng code self.tail = node ngay dưới dòng self.tail.next = node để tail luôn trỏ đến nút cuối cùng
vì tail đang ở cuối hàng mà mã lại trả về self.tail.value nên sẽ trả về TK103 thay vì TK101
cách sửa peek là thay vì trả về tail hì trả về head

## 3. Hàng rỗng rồi thêm 2 đơn

| Bước | head | tail  | Chuỗi nút               |
| ---- | ---- | ----- | ----------------------- |
| 1    | none | TK103 | không                   |
| 2    | none | TK104 | TK103 -> TK104          |
| 3    | none | TK105 | TK103 -> TK104 -> TK105 |

## 4. Sửa dequeue; tail is None

khi hàng có phần tử head và tail trỏ tới các nút hợp lệ, khi không có nút nào head và tail đều phải là none
nếu quên đưa tail về none khi thêm 1 nút mới khi kiểm tra self.tail is none sẽ thấy điều kiện sai và vào nhánh else và nối nút mới vào nút cũ đã rời khỏi hàng trong khi self.head đang none

## 5. Big-O; nếu không có tail

thêm ở cuối: O(n)
lấy đơn ở đầu: O(1)
đọc giá trị ở đầu: O(1)
tính số lượng phần tử: O(1)

## 6. Bộ dữ liệu thử

| Dữ liệu              | Kết quả mong đợi                                                                           | Sau khi sửa                                                |
| -------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| 1 đơn                | peek trả TK101 lấy ra TK101 size về 0 head và tail is none                                 | peek trả TK101 lấy ra TK101 size về 0 head và tail is none |
| lấy hết rồi thêm lại | lấy TK101 và TK102 rồi thêm TK103 thì peek và lấy ra là TK103 size về 0                    | tail về none lấy ra TK103 và size về 0                     |
| peek khi rỗng        | thông báo hàng đợi rỗng                                                                    | báo hàng đợi rỗng và sửa self.tail thành self.head         |
| thêm xen kẽ lấy      | thêm TK101, TK102, TK103 và trả ra lần lưởt TK101 đến TK103 size về 0 head và tail là none | giữ nguyên thứ tự FIFO và đồng bộ con trỏ                  |
