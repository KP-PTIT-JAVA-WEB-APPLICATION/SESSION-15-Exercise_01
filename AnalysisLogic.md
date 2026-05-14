# [Bài tập] Lọc Sản Phẩm Theo Giá

# Phần 1 - Phân tích logic

## Code hiện tại

```java id="q8m1zw"
List<Product> findByCategoryAndPriceLessThan(
    String category,
    Double maxPrice
);
```

---

# 1. Sai sót thứ nhất

## Sử dụng `LessThan`

```java
PriceLessThan
```

nghĩa là:

```text
price < maxPrice
```

Trong khi yêu cầu nghiệp vụ là:

```text
price <= maxPrice
```

Tức là phải bao gồm cả sản phẩm có giá đúng bằng mức giá khách hàng nhập.

---

## Ví dụ dữ liệu

| Product | Category | Price |
|---|---|---|
| iPhone 11 | Điện thoại | 9.000.000 |
| iPhone 12 | Điện thoại | 10.000.000 |

Người dùng tìm:

```text
Danh mục: Điện thoại
Max Price: 10.000.000
```

### Kết quả code cũ

Chỉ trả về:

```text
iPhone 11
```

### Sai vì

```text
iPhone 12 = 10.000.000
```

không được lấy dù đúng yêu cầu nghiệp vụ.

---

# 2. Sai sót thứ hai

Code hiện tại không kiểm tra:

```text
stockQuantity > 0
```

Theo yêu cầu nghiệp vụ:

```text
Sản phẩm bắt buộc còn hàng
```

---

## Ví dụ dữ liệu

| Product | Price | Stock |
|---|---|---|
| Samsung S24 | 9.500.000 | 0 |

Người dùng tìm:

```text
Điện thoại <= 10.000.000
```

### Kết quả code cũ

Vẫn trả về:

```text
Samsung S24
```

### Sai vì

Sản phẩm đã hết hàng:

```text
stockQuantity = 0
```

---

# Kết luận

Code cũ sai ở 2 điểm:

1. Dùng `LessThan` thay vì `LessThanEqual`
2. Không kiểm tra tồn kho `stockQuantity > 0`