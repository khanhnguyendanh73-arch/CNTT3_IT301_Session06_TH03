# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Chức năng 1 — Xem danh sách đơn (show_orders) | orders (list[list]) qua lựa chọn menu 1 | Từng dòng <i>. <mã> | <trạng thái> | <tiền> (i bắt đầu từ 1, tiền định dạng bằng money), cuối cùng Tổng: <n> đơn | Danh sách rỗng: in Chưa có đơn nào. |
| Chức năng 2 — Nhận đơn (add_order) | Lựa chọn 2, mã đơn (str), số tiền (str nhập từ bàn phím, chuyển sang int dương trong hàm) | Không có dòng thông báo riêng (thêm đơn [MÃ, "MOI", amount] vào cuối danh sách) | Mã sai dạng (không phải PC + đúng 4 chữ số ASCII): Lỗi: Mã đơn phải có dạng PC và 4 chữ số<br>Số tiền không phải số nguyên dương (<= 0 hoặc không phải số nguyên): Lỗi: Số tiền phải là số nguyên dương |
| Chức năng 3 — Hủy đơn (cancel_order) | Lựa chọn 3, mã đơn (str, chuẩn hóa viết hoa/strip nếu cần) | Đã hủy <k> đơn. | Không tìm thấy đơn nào có mã đó đang ở trạng thái "MOI" (không có hoặc đã hủy hết): Lỗi: Không có đơn <MÃ> đang chờ |
| Chức năng 4.1 — Bỏ đơn hủy (drop_cancelled / compact) | Lựa chọn 4, thao tác phụ 1 | Đã bỏ <k> đơn hủy. Còn <n> đơn. | Danh sách rỗng hoặc không có đơn "HUY": Đã bỏ 0 đơn hủy. Còn <n> đơn. (với 1 đơn "HUY" -> Đã bỏ 1 đơn hủy. Còn 0 đơn.) |
| Chức năng 4.2 — Gộp đơn trùng liền nhau (merge_duplicates) | Lựa chọn 4, thao tác phụ 2 | Đã gộp <k> đơn trùng. Còn <n> đơn. | Danh sách rỗng hoặc 1 đơn: Đã gộp 0 đơn trùng. Còn <n> đơn.<br>Dạng A, B, A (không liền nhau): không gộp, in Đã gộp 0 đơn trùng. Còn <n> đơn. |
| Chức năng 4.3 — Đảo thứ tự (reverse_in_place) | Lựa chọn 4, thao tác phụ 3 | Đã đảo thứ tự danh sách. | Danh sách rỗng hoặc 1 đơn: không lỗi, giữ nguyên thứ tự, in Đã đảo thứ tự danh sách. |
| Menu chính & menu phụ | Phím chọn chức năng (str) | Chuyển vào chức năng tương ứng; chọn 5 ở menu chính thì thoát chương trình | Chọn sai ở menu chính hoặc menu phụ: Lỗi: Lựa chọn không hợp lệ (và in lại menu tương ứng, không thoát/không dừng chương trình) |

## 2. Luồng chương trình
- vào vòng lặp hiện menu
- chọn chức năng mong muốn
    + 1: chạy show_orders
    + 2: chạy  add_order
    + 3: chạy cancel_order
    + 4: chạy drop_cancelled
    + 5: thoát khỏi vòng lặp
    + trường hợp khác: in lỗi, hiện lựa chọn nhập lại
## 3. Chạy tay compact

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
| read = 0 (PC1001, M) | write = 0 -> 1 | [PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 0 |
| read = 1 (PC1002, H) | write = 1 (giữ nguyên) | [PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 0 |
| read = 2 (PC1003, M) | write = 1 -> 2 | [PC1001, PC1003, PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 1 |
| read = 3 (PC1003, M) | write = 2 -> 3 | [PC1001, PC1003, PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 2 |
| read = 4 (PC1004, H) | write = 3 (giữ nguyên) | [PC1001, PC1003, PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 2 |
| read = 5 (PC1005, M) | write = 3 -> 4 | [PC1001, PC1003, PC1003, PC1005, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 3 |
| read = 6 (PC1005, M) | write = 4 -> 5 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1005, PC1005, PC1006] | 4 |
| read = 7 (PC1005, M) | write = 5 -> 6 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1005, PC1005, PC1006] | 5 |
| read = 8 (PC1006, M) | write = 6 -> 7 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1005, PC1006] | 6 |
| Pha đuôi (HUY vào 7..8): read = 1 (PC1002, H) | write_huy = 7 -> 8 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002(H), PC1005] | 7 |
| Pha đuôi (HUY vào 7..8): read = 4 (PC1004, H) | write_huy = 8 -> 9 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002(H), PC1004(H)] | 8 |

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Tệ nhất {n(n-1)}{2} phép dịch (khi xóa nhiều phần tử gần đầu danh sách có $n$ phần tử) | O(n^2) |
| Dồn tại chỗ | Tối đa n lần gán tham chiếu phần tử trong 1 lượt duyệt (`write <= read < n`) | O(n) |
