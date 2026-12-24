
# PHÂN TÍCH BÀI 4 - LỖI HAI NÚT SẮP XẾP CHUYẾN TRÊN ỨNG DỤNG FUTA

## 1. Phân tích lỗi by_price

Code cũ:

```python
trips.sort(key=lambda t: t[2])
```

Khóa sắp xếp của mỗi chuyến là giá `t[2]`.

| Mã chuyến | Khóa (giá) |
|---|---:|
| FT105 | 290 |
| FT103 | 250 |
| FT102 | 310 |
| FT108 | 290 |
| FT101 | 250 |
| FT110 | 275 |

Kết quả sau khi sắp xếp theo giá tăng dần:

FT103, FT101, FT110, FT105, FT108, FT102.

FT103 đứng trước FT101 vì hai chuyến có cùng giá 250. Hàm sort() của Python có tính ổn định nên các phần tử có cùng khóa giữ nguyên thứ tự ban đầu. Trong danh sách mở bán ban đầu, FT103 đứng trước FT101 nên sau khi sắp xếp vẫn giữ nguyên vị trí tương đối.

Tuy nhiên, yêu cầu đề bài là cùng giá thì chuyến có giờ khởi hành sớm hơn phải đứng trước. Vì vậy cần bổ sung giờ khởi hành vào khóa sắp xếp.

## 2. Nguyên nhân mất thứ tự mở bán

Dòng code gây lỗi là:

```python
trips.sort(key=lambda t: t[2])
```

Phương thức sort() sắp xếp trực tiếp trên danh sách ban đầu, làm thay đổi thứ tự mở bán.

Mặc dù by_price() trả về danh sách đã sắp xếp nhưng đó vẫn chính là danh sách trips ban đầu, không phải một danh sách mới.

Nếu sửa thành:

```python
return trips.sort(key=lambda t: (t[2], t[1]))
```

thì hàm by_price() sẽ trả về None vì sort() chỉ sắp xếp tại chỗ và không trả về danh sách.

Khi chạy dòng in kết quả đầu tiên, codes() sẽ cố duyệt None:

```python
", ".join(t[0] for t in trips)
```

Chương trình sẽ báo lỗi TypeError vì None không thể được duyệt như một danh sách.

Cách sửa đúng là sử dụng sorted() để tạo danh sách mới.

## 3. Phân tích lỗi by_rating

Code cũ:

```python
return sorted(trips, key=lambda t: (t[3], t[2]), reverse=True)
```

Khóa sắp xếp của mỗi chuyến là (điểm đánh giá, giá).

| Mã chuyến | Khóa (điểm, giá) |
|---|---|
| FT105 | (4.6, 290) |
| FT103 | (4.6, 250) |
| FT102 | (4.8, 310) |
| FT108 | (4.9, 290) |
| FT101 | (4.8, 250) |
| FT110 | (4.6, 275) |

Do sử dụng reverse=True nên cả hai tiêu chí đều được sắp xếp giảm dần.

Kết quả:

FT108, FT102, FT101, FT105, FT110, FT103.

Lỗi nằm ở các chuyến có cùng điểm đánh giá:

- Nhóm 4.8: FT102 có giá 310 đứng trước FT101 có giá 250. Điều này sai vì yêu cầu giá thấp hơn phải đứng trước.
- Nhóm 4.6: FT105 có giá 290 đứng trước FT110 có giá 275 và FT103 có giá 250. Điều này cũng sai.

Cần sắp xếp điểm đánh giá giảm dần nhưng giá tăng dần.

## 4. Khóa sắp xếp đúng

### Hàm by_price

```python
return sorted(trips, key=lambda t: (t[2], t[1]))
```

Giải thích:

- t[2]: Giá vé tăng dần.
- t[1]: Giờ khởi hành tăng dần khi cùng giá.

### Hàm by_rating

```python
return sorted(trips, key=lambda t: (-t[3], t[2]))
```

Giải thích:

- -t[3]: Điểm đánh giá giảm dần.
- t[2]: Giá vé tăng dần khi cùng điểm.

Không cần sử dụng reverse=True vì dấu âm trước điểm đánh giá đã giúp chuyển tiêu chí điểm sang giảm dần. Tiêu chí giá vẫn giữ nguyên chiều tăng dần.

## 5. Sử dụng hai lượt sorted() cho by_rating

Có thể sử dụng hai lượt sorted() để sắp xếp theo hai tiêu chí.

```python
def by_rating(trips):
    result = sorted(trips, key=lambda t: t[2])
    result = sorted(result, key=lambda t: t[3], reverse=True)
    return result
```

Đầu tiên sắp xếp giá tăng dần. Sau đó sắp xếp điểm giảm dần.

Vì sorted() có tính ổn định nên khi các chuyến có cùng điểm đánh giá, thứ tự giá đã sắp xếp ở lượt đầu vẫn được giữ nguyên.

Cách này cho kết quả giống khóa tuple:

FT108, FT101, FT102, FT103, FT110, FT105.

## 6. Độ phức tạp thời gian và bộ nhớ

Với n là số lượng chuyến xe:

- Độ phức tạp thời gian trung bình và xấu nhất của sorted() là O(n log n).
- Độ phức tạp thời gian tốt nhất là O(n) khi dữ liệu đã có thứ tự phù hợp.
- Bộ nhớ phụ là O(n) trong trường hợp tổng quát do sorted() tạo danh sách mới và sử dụng bộ nhớ tạm trong quá trình sắp xếp.

## 7. Các bộ dữ liệu kiểm thử

### Trường hợp 1: Danh sách rỗng

Dữ liệu:

```python
trips = []
```

Kết quả mong đợi:

```python
by_price(trips) = []
by_rating(trips) = []
```

### Trường hợp 2: Danh sách có một chuyến

Dữ liệu:

```python
trips = [("FT101", "05:30", 250, 4.8)]
```

Kết quả mong đợi:

```python
by_price(trips) = [("FT101", "05:30", 250, 4.8)]
by_rating(trips) = [("FT101", "05:30", 250, 4.8)]
```

### Trường hợp 3: Ba chuyến cùng giá, khác giờ

Dữ liệu:

```python
trips = [
    ("FT103", "09:15", 250, 4.6),
    ("FT101", "05:30", 250, 4.8),
    ("FT102", "07:00", 250, 4.9)
]
```

Kết quả mong đợi của by_price():

```text
FT101, FT102, FT103
```

### Trường hợp 4: Ba chuyến cùng điểm, khác giá

Dữ liệu:

```python
trips = [
    ("FT105", "13:00", 290, 4.6),
    ("FT103", "09:15", 250, 4.6),
    ("FT110", "10:00", 275, 4.6)
]
```

Kết quả mong đợi của by_rating():

```text
FT103, FT110, FT105
```

### Kết luận

Sau khi sửa hai hàm bằng sorted(), chương trình đáp ứng yêu cầu sắp xếp theo nhiều tiêu chí.

Danh sách ban đầu không bị thay đổi, thứ tự mở bán được giữ nguyên. Các chuyến có cùng giá hoặc cùng điểm đánh giá được sắp xếp đúng theo tiêu chí phụ.
