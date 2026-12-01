# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Lệnh `prices.sort(reverse=True)` làm thay đổi trực tiếp list ban đầu

Sửa bằng:
```python
ranked = sorted(prices, reverse=True)
return ranked[:k]
```
Bộ nhớ phụ sau khi sửa là O(n) vì `sorted()` tạo list mới

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

`sort()` sắp xếp list tại chỗ và trả về `None`. Vì vậy `ranked` nhận giá trị `None`, lệnh `ranked[:k]` sẽ gây lỗi `TypeError`

## 3. Bản sao trong average_price

`copy = prices[:]` tạo thêm 100.000 phần tử với gian hàng có 100.000 sản phẩm

Hàm không cần bản sao vì chỉ cần duyệt và tính tổng

- Trước khi sửa: O(n)
- Sau khi sửa: O(1)

## 4. ZeroDivisionError và cách sửa

`average_price([])` bị lỗi vì chia cho 0 khi danh sách rỗng

Sửa bằng cách kiểm tra nếu list rỗng thì trả về `None` trước khi tính trung bình

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

`discounted = prices` không tạo list mới. Hai biến cùng tham chiếu đến một list

Lệnh `discounted[i] = discounted[i] * (100 - percent) // 100` làm thay đổi giá niêm yết ban đầu

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

Duyệt trực tiếp từng phần tử trong `prices`, tính giá sau giảm và dùng một biến `cheapest` để lưu giá thấp nhất

Không cần tạo list giá sau giảm vì chỉ cần tìm giá nhỏ nhất, không cần lưu toàn bộ kết quả

Bộ nhớ phụ là O(1)

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |