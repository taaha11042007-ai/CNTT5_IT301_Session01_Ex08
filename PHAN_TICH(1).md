
## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên:

    (n_orders + size - 1) // size

Với size = 3:
- 6 đơn: (6 + 3 - 1) // 3 = 2 trang.
- 7 đơn: (7 + 3 - 1) // 3 = 3 trang.
- 0 đơn: (0 + 3 - 1) // 3 = 0 trang.

## 2. start của trang 1 và công thức đúng

Mã hiện tại tính:

    start = page * size

Với page = 1 và size = 3:

    start = 1 * 3 = 3

Trong danh sách newest_first, đơn mới nhất nằm ở vị trí 0.

Công thức đúng:

    start = (page - 1) * size

Với trang 1:

    start = (1 - 1) * 3 = 0
Trang 0 hiện đơn vì mã cũ không kiểm tra số trang hợp lệ trước khi lấy dữ liệu. Khi page = 0, start = 0 nên chương trình lấy 3 đơn đầu tiên của newest_first.

Cần kiểm tra điều kiện:

    if page < 1 or page > total_pages(n_orders, size):
        return []

## 4. Bộ nhớ phụ của orders[::-1]

Lệnh orders[::-1] tạo một list mới chứa toàn bộ phần tử của danh sách theo thứ tự đảo ngược.

Với khách có 50.000 đơn, lệnh này tạo thêm 50.000 phần tử.

Bộ nhớ phụ của riêng thao tác này là O(n). Bộ nhớ phụ của get_page cũ là O(n + size), rút gọn thành O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Đơn mới nhất của trang page nằm ở vị trí:

    n_orders - 1 - (page - 1) * size

Với 7 đơn, page = 2, size = 3:

    start = (2 - 1) * 3 = 3
    end = min(3 + 3, 7) = 6

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 4 | DH8003 |
| 3 | 5 | DH8002 |

Kết quả trang 2:

    ['DH8004', 'DH8003', 'DH8002']

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n + size) | O(n + size) |
| Sau khi sửa | O(size) | O(size) |

Trong đó n là tổng số đơn hàng và size là số đơn hàng mỗi trang.

Trước khi sửa, chương trình đảo ngược toàn bộ danh sách để tạo bản sao O(n), sau đó tạo list kết quả tối đa size phần tử.

Sau khi sửa, chương trình truy cập trực tiếp các phần tử trong orders từ cuối về đầu và chỉ tạo list kết quả của trang hiện tại. Danh sách orders ban đầu không bị thay đổi.

