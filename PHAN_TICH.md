Phân tích lỗi tra cứu đơn hàng theo mã

Câu 1. Chỉ số được xét trong danh sách 4 đơn

Điều kiện i < len(orders) - 1 tương đương với i < 3. Nếu chưa tìm thấy mã, vòng lặp xét i bằng 0, 1 và 2. Khi i bằng 3, điều kiện sai nên đơn DH1004 ở vị trí 3 bị bỏ sót.

Câu 2. Chạy tay khi tra DH0903 bằng hàm cũ

Lượt | i sau lượt | checked sau lượt | Đơn được đọc
1 | 1 | 1 | DH0901 (Đã giao)
2 | 1 | 1 | DH0902 (Đã hủy)
3 | 1 | 1 | DH0902 (Đã hủy)
4 trở đi | 1 | 1 | DH0902 (Đã hủy)

Từ lượt 2, i giữ nguyên ở 1 vì continue bỏ qua lệnh tăng i. Điều kiện i < len(orders) - 1 luôn đúng vì 1 < 2, nên vòng lặp cứ đọc lại DH0902.

Câu 3. Lệnh gây treo và vòng lặp đã sửa

Lệnh continue trong nhánh xử lý đơn đã hủy bỏ qua i += 1. Tăng i trước khi kiểm tra trạng thái và mã để mỗi lượt đều tiến sang vị trí tiếp theo. Khi mã khớp, vị trí của đơn vừa đọc là i - 1.

while i < len(orders):
    order = orders[i]
    checked += 1
    i += 1
    if order["status"] == "Đã hủy":
        continue
    if order["code"] == code:
        return i - 1, checked
return None, checked

Điều kiện mới cho phép xét cả đơn cuối. Hàm trả về ngay khi gặp đơn hợp lệ đầu tiên khớp mã. Nếu không tìm thấy, i đạt len(orders) sau tối đa len(orders) lượt và hàm trả về (None, checked) theo quy ước.

Câu 4. Đếm đơn đã hủy

Mã cũ đọc đơn đã hủy rồi chạy continue trước checked += 1, nên bỏ sót đơn đó trong bộ đếm. Mã sửa tăng checked ngay sau khi đọc mỗi đơn, kể cả đơn đã hủy.

Câu 5. Kết quả khi tra DH0902

Hàm trả về (None, 3). DH0902 ở vị trí 1 nhưng đã hủy nên bị bỏ qua theo quy tắc nghiệp vụ. Hàm xét đủ 3 đơn và không tìm thấy đơn hợp lệ nào khớp mã.

Câu 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với n > 0, trường hợp tốt nhất xét 1 đơn khi đơn đầu tiên khớp mã và chưa bị hủy. Trường hợp xấu nhất xét n đơn khi đơn hợp lệ đầu tiên khớp mã nằm cuối danh sách hoặc khi không có đơn hợp lệ nào khớp mã. Danh sách rỗng có 0 đơn được xét.

Câu 7. Ba bộ dữ liệu thử

Bộ dữ liệu | Kết quả mong đợi | Kết quả thực tế
Tra DH1004 trong 4 đơn hôm nay | (3, 4) | (3, 4)
Tra DH9999 trong 4 đơn hôm nay | (None, 4) | (None, 4)
Tra DH1001 trong danh sách rỗng | (None, 0) | (None, 0)
