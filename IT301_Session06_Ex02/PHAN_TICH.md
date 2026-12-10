# Phân tích lỗi hàng chờ

## 1. Chạy tay mã cũ

| Thao tác | Hàng sau thao tác | Kết quả |
|---|---|---|
| Ban đầu | `[]` | |
| join YC01, YC02, YC03, YC04 | `[YC01, YC02, YC03, YC04]` | |
| serve lần 1 | `[YC01, YC02, YC03]` | YC04 |
| serve lần 2 | `[YC01, YC02]` | YC03 |
| position YC04 | `[YC01, YC02]` | `ValueError` |

`pop()` lấy ở cuối nên làm người đến sau được phục vụ trước. Lỗi xuất hiện khi tìm YC04 vì mã này đã bị phục vụ và không còn trong hàng.

## 2. Sửa serve và độ phức tạp

Mình kiểm tra hàng rỗng rồi dùng `pop(0)` để lấy đầu hàng; hàng rỗng thì trả `None`. `pop(0)` của list là O(n), do phải dời các phần tử còn lại. Với 300 người phải dời tối đa 299 phần tử cho một lượt; với 200.000 người là tối đa 199.999 phần tử, nhiều lươt liên tiếp sẽ tốn thời gian hơn. Nếu quy mô lớn như vậy thì nên chuyển sang `deque` và dùng `popleft()`.

## 3. position

List đếm chỉ số từ 0, còn vị trí cần đếm từ 1 nên cộng thêm 1. Nếu không tìm thấy mã, `index()` ném `ValueError`; bản sửa bắt lỗi đó và trả `None`.

## 4. cancel

`remove()` ném `ValueError` khi mã không có trong hàng (ví dụ đã được phục vụ). Bản sửa bắt lỗi và trả `False`, còn hủy được thì trả `True`.

## 5. Số phần tử xét xấu nhất

`position` có thể phải xét hết n phần tử. `cancel` cũng tìm hết n phần tử nếu mã vắng mặt; trong trường hơp có ở cuối thì còn phải dời các phần tử phía sau. Cả hai là O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu / thao tác | Kết quả mong đợi |
|---|---|
| Hàng rỗng: `serve()`, `size()` | `None`, `0` |
| Hàng `[YC01]`: `cancel("YC09")` | `False`, hàng vẫn `[YC01]` |
| Hàng `[YC01, YC02]`: `position("YC01")` | `1` |
| Hàng `[YC01, YC02]`: `position("YC02")`, `cancel("YC02")` | `2`, `True`; hàng còn `[YC01]` |
