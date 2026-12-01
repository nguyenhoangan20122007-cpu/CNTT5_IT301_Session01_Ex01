# Phân tích lỗi tra cứu đơn hàng theo mã

## 1. Chỉ số được xét trong danh sách 4 đơn

Với 4 đơn, `i < len(orders) - 1` tương đương `i < 3`. Nếu chưa tìm thấy mã, thân vòng lặp chạy với `i` lần lượt bằng `0`, `1` và `2`. Khi `i` bằng `3`, điều kiện sai, nên đơn `DH1004` ở vị trí `3` luôn bị bỏ sót. Vì vậy, khi tra `DH1004` hoặc `DH9999`, mã cũ chỉ xét 3 đơn.

## 2. Bảng chạy tay lần tra DH0903

Ban đầu `i = 0` và `checked = 0`. Bảng ghi `i` và `checked` sau mỗi lượt, còn cột đơn đang xét ghi đơn được đọc trong lượt đó.

| Lượt | `i` | `checked` | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | `DH0901` (Đã giao) | Mã khác `DH0903`, nên tăng `i`. |
| 2 | 1 | 1 | `DH0902` (Đã hủy) | `continue` bỏ qua phần còn lại của lượt. |
| 3 | 1 | 1 | `DH0902` (Đã hủy) | `continue` lặp lại. |
| 4 trở đi | 1 | 1 | `DH0902` (Đã hủy) | Trạng thái giữ nguyên qua mọi lượt. |

Từ lượt 2, `i` giữ nguyên ở `1`. Điều kiện `i < len(orders) - 1` luôn đúng vì `1 < 2`. Mỗi lượt lại gặp `DH0902`, chạy `continue` và quay về kiểm tra điều kiện với cùng giá trị `i`.

## 3. Cách sửa điều kiện và thân vòng lặp

Lệnh `continue` trong nhánh `status == "Đã hủy"` bỏ qua `i += 1`. Đọc đơn ở vị trí hiện tại rồi tăng `checked` và `i` ngay đầu lượt để cả hai biến đều tăng, kể cả lượt gặp đơn đã hủy hoặc đơn khớp mã. Sau khi tăng `i`, vị trí đơn vừa đọc là `i - 1`.

```python
while i < len(orders):
    order = orders[i]
    checked += 1
    i += 1
    if order["status"] == "Đã hủy":
        continue
    if order["code"] == code:
        return i - 1, checked
return None, checked
```

Hàm cũ trả về `(-1, checked)` khi hết vòng lặp. Hàm đã sửa dùng `None` theo quy ước. Mỗi lượt đọc đúng một đơn và tăng `i` đúng một lần. Hàm trả về ngay khi gặp đơn hợp lệ đầu tiên khớp mã. Nếu chưa tìm được đơn nào, vòng lặp kết thúc khi `i` bằng `len(orders)`, nên hàm luôn dừng sau tối đa `len(orders)` lượt.

## 4. Cách đếm đơn đã hủy

Trong mã cũ, `continue` chạy trước `checked += 1`, nên đơn đã hủy bị bỏ khỏi bộ đếm dù đã được đọc. Sau khi sửa, `checked` tăng ngay khi đọc đơn để tính cả đơn đã hủy.

## 5. Tra mã DH0902 phải trả về gì

Kết quả đúng là `(None, 3)`. Đơn `DH0902` ở vị trí `1` có trạng thái `Đã hủy`, nên bị loại theo quy tắc nghiệp vụ. Hàm xét cả ba đơn và kết thúc vì không có đơn hợp lệ nào khớp mã.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với `n > 0`, trường hợp tốt nhất xét `1` đơn khi đơn đầu tiên khớp mã và còn hiệu lực. Trường hợp xấu nhất xét `n` đơn khi đơn hợp lệ đầu tiên khớp mã nằm ở cuối danh sách hoặc khi không có đơn hợp lệ nào khớp mã. Trường hợp mã chỉ xuất hiện ở đơn đã hủy cũng cần xét hết danh sách. Với `n = 0`, hàm xét `0` đơn.

## 7. Ba bộ dữ liệu thử

`today` là danh sách 4 đơn trong `tra_cuu.py`.

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có ở cuối danh sách | `find_order(today, "DH1004")` | `(3, 4)` | `(3, 4)` |
| Mã không có | `find_order(today, "DH9999")` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `find_order([], "DH1001")` | `(None, 0)` | `(None, 0)` |
