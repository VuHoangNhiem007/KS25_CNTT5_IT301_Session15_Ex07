
# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Ban đầu:

```python
groups = dict.fromkeys(districts, [])
```

Ba quận đều sử dụng chung một đối tượng list.

| Chuyến | groups sau chuyến |
|---|---|
| Ban đầu | Ba Đình: []; Cầu Giấy: []; Hai Bà Trưng: [] |
| CX101 - Ba Đình | Ba Đình: [CX101]; Cầu Giấy: [CX101]; Hai Bà Trưng: [CX101] |
| CX102 - Cầu Giấy | Ba Đình: [CX101, CX102]; Cầu Giấy: [CX101, CX102]; Hai Bà Trưng: [CX101, CX102] |
| CX103 - Ba Đình | Ba Đình: [CX101, CX102, CX103]; Cầu Giấy: [CX101, CX102, CX103]; Hai Bà Trưng: [CX101, CX102, CX103] |
| CX104 - Long Biên | Ba Đình: [CX101, CX102, CX103]; Cầu Giấy: [CX101, CX102, CX103]; Hai Bà Trưng: [CX101, CX102, CX103]; Khác: [CX104] |
| CX105 - Cầu Giấy | Ba Đình: [CX101, CX102, CX103, CX105]; Cầu Giấy: [CX101, CX102, CX103, CX105]; Hai Bà Trưng: [CX101, CX102, CX103, CX105]; Khác: [CX104] |
| CX106 - Ba Đình | Ba Đình: [CX101, CX102, CX103, CX105, CX106]; Cầu Giấy: [CX101, CX102, CX103, CX105, CX106]; Hai Bà Trưng: [CX101, CX102, CX103, CX105, CX106]; Khác: [CX104] |
| CX107 - Gia Lâm | Ba Đình: [CX101, CX102, CX103, CX105, CX106]; Cầu Giấy: [CX101, CX102, CX103, CX105, CX106]; Hai Bà Trưng: [CX101, CX102, CX103, CX105, CX106]; Khác: [CX107] |

Có 2 đối tượng list khác nhau trong groups cuối cùng:
- Một list dùng chung cho Ba Đình, Cầu Giấy và Hai Bà Trưng.
- Một list riêng cho khóa Khác.

Có thể dùng id() để kiểm chứng:

```python
print(id(groups["Ba Đình"]))
print(id(groups["Cầu Giấy"]))
print(id(groups["Hai Bà Trưng"]))
print(id(groups["Khác"]))
```

Ba id đầu tiên giống nhau, id của Khác khác với ba id còn lại.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` sử dụng cùng một đối tượng list làm giá trị cho tất cả các khóa.

Khi thêm một chuyến bằng append vào một quận, list chung bị thay đổi nên các quận khác cũng thấy chuyến đó.

Cách sửa:

```python
groups = {district: [] for district in districts}
```

Mỗi lần lặp tạo một list mới cho từng quận, vì vậy các quận có list riêng biệt.

## 3. Lỗi của khóa "Khác"

Dòng gây lỗi:

```python
groups["Khác"] = [code]
```

Mỗi khi gặp một chuyến ngoài danh sách, chương trình tạo list mới và ghi đè list cũ. Vì vậy chỉ còn chuyến cuối cùng.

Cách sửa bằng setdefault:

```python
groups.setdefault("Khác", []).append(code)
```

Hoặc dùng if:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách có cùng độ phức tạp thời gian trung bình O(1) cho mỗi lần xử lý khóa. Cả hai đều giữ lại các chuyến đã thêm trước đó.

## 4. max(groups, key=len) so sánh gì

`max(groups, key=len)` duyệt các khóa của dict và so sánh độ dài tên quận, không phải số lượng chuyến trong list.

Với kịch bản:
- Ba Đình có 5 ký tự.
- Cầu Giấy có 8 ký tự.
- Hai Bà Trưng có 11 ký tự.

Vì vậy kết quả là Hai Bà Trưng, mặc dù quận này không có chuyến nào.

Cách sửa là dùng vòng lặp để so sánh `len(groups[district])`:

```python
def busiest(groups):
    if not groups:
        return None

    busiest_district = None
    max_trips = -1

    for district in groups:
        if len(groups[district]) > max_trips:
            max_trips = len(groups[district])
            busiest_district = district

    return busiest_district
```

## 5. Quy tắc khi bằng nhau

Nếu đổi điều kiện `>` thành `>=`, khi hai quận có số chuyến bằng nhau, chương trình sẽ chọn quận đứng sau vì giá trị bằng nhau vẫn được cập nhật.

Đặc tả yêu cầu quận đứng trước được chọn khi bằng nhau, vì vậy phải sử dụng `>`.

Quy tắc này giúp kết quả nhất quán, tránh việc lựa chọn quận khác nhau khi số chuyến bằng nhau.

## 6. Độ phức tạp

Gọi:
- n là số chuyến.
- k là số quận theo dõi.

Khởi tạo dict có k quận: O(k).

Duyệt n chuyến:
- Kiểm tra `district in groups` có độ phức tạp trung bình O(1) vì groups là dict sử dụng bảng băm.
- Thêm chuyến bằng append có độ phức tạp trung bình O(1).
- Tổng thời gian xử lý n chuyến là O(n).

Vì vậy, độ phức tạp thời gian trung bình của `group_by_district` là:

O(n + k)

Không cần kiểm tra `district in districts` vì groups đã chứa đầy đủ các quận cần theo dõi và có thể kiểm tra trực tiếp bằng `district in groups`.

Độ phức tạp của bộ nhớ là O(n + k) trong trường hợp các chuyến được lưu vào các list.

## 7. Thứ tự khóa

Thứ tự khóa của dict sau khi sửa:
1. Các quận trong districts theo đúng thứ tự ban đầu.
2. Khóa "Khác" nếu có chuyến ngoài danh sách.

Python duy trì thứ tự thêm khóa vào dict.

Khóa "Khác" được tạo bằng setdefault khi gặp chuyến ngoài danh sách lần đầu tiên. Vì vậy nó được thêm sau các quận đã khởi tạo và luôn đứng cuối mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: trips = [], districts = ["Ba Đình", "Cầu Giấy"] | Ba Đình: []; Cầu Giấy: []; busiest: Ba Đình | Đạt |
| Mọi chuyến ngoài danh sách: trips = [("CX1", "Long Biên"), ("CX2", "Gia Lâm")], districts = ["Ba Đình"] | Ba Đình: []; Khác: [CX1, CX2]; busiest: Khác | Đạt |
| Danh sách quận rỗng: trips = [("CX1", "Ba Đình"), ("CX2", "Cầu Giấy")], districts = [] | Khác: [CX1, CX2]; busiest: Khác | Đạt |
| Hai quận bằng số chuyến: trips = [("CX1", "Tây Hồ"), ("CX2", "Hoàn Kiếm")], districts = ["Tây Hồ", "Hoàn Kiếm"] | Tây Hồ: [CX1]; Hoàn Kiếm: [CX2]; busiest: Tây Hồ | Đạt |
| Quận có tên dài nhất nhưng ít chuyến nhất: trips = [("CX1", "Ba Đình"), ("CX2", "Ba Đình"), ("CX3", "Ba Đình"), ("CX4", "Hai Bà Trưng")], districts = ["Ba Đình", "Hai Bà Trưng"] | Ba Đình: [CX1, CX2, CX3]; Hai Bà Trưng: [CX4]; busiest: Ba Đình | Đạt |
