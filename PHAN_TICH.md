# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách | Chọn "1" (str) | <i>. <mã> \| <trạng thái> \| <tiền> và Tổng: <n> đơn | Danh sách rỗng: Chưa có đơn nào. |
| 2. Nhận đơn | code (str), amount_text (str) | Đã nhận đơn <MÃ> (<tiền>). | Sai mã: Lỗi: Mã đơn phải có dạng PC và 4 chữ số<br>Tiền ≤ 0 / không phải số nguyên: Lỗi: Số tiền phải là số nguyên dương |
| 3. Hủy đơn | code (str) | Đã hủy <k> đơn. | Không có đơn đang "MOI" / rỗng: Lỗi: Không có đơn <MÃ> đang chờ |
| 4.1. Bỏ đơn hủy | Menu phụ "1" (str) | Đã bỏ <k> đơn hủy. Còn <n> đơn. (giữ thứ tự "MOI", chạy < 2s với 200.000 đơn) | Rỗng / không có đơn hủy: Đã bỏ 0 đơn hủy. Còn <n> đơn. |
| 4.2. Gộp trùng liền nhau | Menu phụ "2" (str) | Đã gộp <k> đơn trùng. Còn <n> đơn. | Không liền nhau (A, B, A) / rỗng / 1 đơn: không gộp (Đã gộp 0 đơn trùng...) |
| 4.3. Đảo thứ tự | Menu phụ "3" (str) | Đã đảo thứ tự danh sách. | Rỗng / 1 đơn: giữ nguyên, vẫn in Đã đảo thứ tự danh sách. |
| 5. Thoát | Chọn "5" (str) | Đã chốt danh sách đơn. Tạm biệt! | — |
| Chọn sai menu | Chuỗi khác (str) | — | Menu chính: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.<br>Menu phụ: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình

1. Khởi tạo orders = make_orders().
2. Lặp menu chính: đọc lựa chọn 1–5:
   - 1: gọi show_orders(orders).
   - 2: nhập code, amount_text -> gọi add_order (bắt ValueError, in Lỗi: <thông báo>).
   - 3: nhập code -> gọi cancel_order (bắt ValueError, in Lỗi: <thông báo>).
   - 4: hiện menu phụ (1: drop_cancelled, 2: merge_duplicates, 3: reverse_in_place, khác: báo không hợp lệ).
   - 5: in lời chào và dừng vòng lặp.
   - Khác: báo nhập từ 1 đến 5.

## 3. Chạy tay compact

Mẫu ban đầu: [PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] (ký hiệu (H) là "HUY"). Mỗi lần hoán đổi tính 2 lần gán.

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 | 1 | [PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 0 |
| 1 | 1 | [PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 0 |
| 2 | 2 | [PC1001, PC1003, PC1002(H), PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006] | 2 |
| 3 | 3 | [PC1001, PC1003, PC1003, PC1002(H), PC1004(H), PC1005, PC1005, PC1005, PC1006] | 4 |
| 4 | 3 | [PC1001, PC1003, PC1003, PC1002(H), PC1004(H), PC1005, PC1005, PC1005, PC1006] | 4 |
| 5 | 4 | [PC1001, PC1003, PC1003, PC1005, PC1004(H), PC1002(H), PC1005, PC1005, PC1006] | 6 |
| 6 | 5 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1002(H), PC1004(H), PC1005, PC1006] | 8 |
| 7 | 6 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004(H), PC1002(H), PC1006] | 10 |
| 8 | 7 | [PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002(H), PC1004(H)] | 12 |

Kết quả trả về: (7, 12).

## 4. remove trong vòng lặp và dồn tại chỗ

Giả sử có $n$ đơn, trong đó $m$ đơn "HUY":

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần xóa dịch toàn bộ phần sau sang trái, tổng $\approx \frac{m \cdot n}{2}$ (với $n=200.000, m=100.000$ là $\approx 10^{10}$ phép dịch) | $O(n^2)$ |
| Dồn tại chỗ | Không dịch mảng; mỗi đơn "MOI" sau đơn hủy đổi chỗ tối đa 1 lần, tổng $\le 2(n - m)$ phép gán | $O(n)$ |

**Vì sao del orders[k:] ở cuối chấp nhận được?**
Vì cắt phần đuôi danh sách không phải dịch phần tử nào đứng sau; thao tác chỉ chạy đúng 1 lần với chi phí $O(n - k)$, nên tổng độ phức tạp vẫn là $O(n)$.
