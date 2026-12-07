# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

i = 0, 1, 2. Đơn ở vị trí 3 (DH1004, đơn cuối) không bao giờ được xét

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 0 | DH0901 – Đã giao | không hủy, không khớp -> checked = 1, i = 1 |
| 2 | 1 | 1 | DH0902 – Đã hủy | gặp continue -> i giữ nguyên 1 |
| 3 | 1 | 1 | DH0902 – Đã hủy | lặp y lượt 2, i vẫn 1 |

Vì sao vòng lặp không dừng: từ lượt 2, i = 1 và điều kiện 1 < 2 luôn đúng; continue bỏ qua i += 1 nên i không bao giờ tới 2

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng `continue` trong `if orders[i]["status"] == "Đã hủy":`.

```python
while i < len(orders):
    order = orders[i]
    checked += 1
    if order["status"] != "Đã hủy" and order["code"] == code:
        return i, checked
    i += 1
return None, checked
```

## 4. Đơn đã hủy có được cộng vào checked không

Không, vì `continue` đứng trước `checked += 1`. (Vì thế tra DH9999 ra (-1, 3) thay vì (None, 4))

## 5. Tra mã DH0902 phải trả về gì

(None, 3): đơn đã hủy coi như không có nên vị trí là None, nhưng vẫn phải xét đủ 3 đơn nên checked = 3. Trả vị trí 1 là báo nhầm đơn đã hủy vẫn tồn tại

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Tốt nhất: 1 đơn (mã nằm ở đơn đầu). Xấu nhất: n đơn, khi mã nằm ở đơn cuối hoặc không có trong danh sách

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | today, tra DH1002 | (1, 2) | (1, 2) |
| Mã không có | today, tra DH9999 | (None, 4) | (None, 4) |
| Danh sách rỗng | [], tra DH1001 | (None, 0) | (None, 0) |
