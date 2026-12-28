# Phân tích lỗi: cước giao theo khối lượng

## 1. Bảng tra chín kiện

| Khối lượng (g) | bisect_right | bisect_left | Cước mã hiện tại | Cước đúng |
| --- | ---: | ---: | ---: | --- |
| 350 | 0 | 0 | 22000 | 22000 |
| 500 | 1 | 0 | 27000 | 22000 |
| 501 | 1 | 1 | 27000 | 27000 |
| 1000 | 2 | 1 | 33000 | 27000 |
| 2000 | 3 | 2 | 45000 | 33000 |
| 5000 | 4 | 3 | 60000 | 45000 |
| 7200 | 4 | 4 | 60000 | 60000 |
| 0 | 0 | 0 | 22000 | Khối lượng không hợp lệ: 0 |
| \-50 | 0 | 0 | 22000 | Khối lượng không hợp lệ: -50 |

## 2. Vì sao kiện 500 g lên mức trên

bisect_right(LIMITS, x) trả về vị trí chèn **sau** mọi phần tử bằng x trong LIMITS để giữ mảng tăng dần. Khi weight = 500, 500 có mặt tại chỉ số 0 của LIMITS, nên bisect_right(LIMITS, 500) trả về 1 (thay vì 0). Hàm lấy FEES\[1\] = 27000, đẩy kiện đúng 500 g sang mức trên. Tương tự xảy ra với 1000, 2000, 5000.

## 3. Vì sao kiểm thử trước không lộ lỗi

bisect_left và bisect_right chỉ khác nhau khi giá trị cần tra tồn tại trong LIMITS. Các kiện 350 g, 501 g, 7200 g đều không nằm trong \[500, 1000, 2000, 5000\], nên hai hàm trả về cùng một chỉ số. Vì đợt kiểm thử trước chỉ dùng khối lượng "lẻ" (không chạm ngưỡng) và không có 0 hay số âm, lỗi lệch biên và thiếu kiểm tra đầu vào không dương bị che khuất.

## 4. Chọn bisect_left hay bisect_right

Với bảng ngưỡng LIMITS lưu cận trên của từng mức (quy tắc **bằng ngưỡng thuộc mức thấp hơn**, tức weight <= LIMITS\[i\] thuộc mức i), cần dùng **bisect_left(LIMITS, weight)** vì nó trả về chỉ số nhỏ nhất i sao cho LIMITS\[i\] >= weight (chèn trước phần tử bằng weight).

Ngược lại, bảng xếp loại điểm trong Lesson 04 thường dùng bisect_right vì quy tắc ở đó là điểm bằng mốc được xếp vào mức cao hơn/khớp mốc bên phải. Quy tắc chung: xác định xem giá trị bằng ngưỡng thuộc khoảng bên trái (dùng bisect_left) hay bên phải (dùng bisect_right).

## 5. Chặn khối lượng không dương

Mã gốc thiếu câu lệnh kiểm tra điều kiện biên:

```
if weight <= 0:
    return f"Khối lượng không hợp lệ: {weight}"
```

Cần đặt ở ngay đầu thân hàm shipping_fee(weight), **trước** lệnh bisect_left(LIMITS, weight). Nếu đặt sau, 0 và -50 vẫn đi qua tìm kiếm nhị phân và trả về FEES\[0\] (22000) thay vì báo lỗi.

## 6. Nếu đổi quy tắc

Nếu công ty đổi quy tắc thành **"từ 500 g trở lên tính 27.000 đồng"** (tức ngưỡng 500 thuộc mức 27.000 đồng, chuyển sang quy tắc cận dưới / chèn sau phần tử bằng ngưỡng), hàm phù hợp là **bisect_right**. Khi đó kiện đúng 500 g sẽ tính **27.000 đồng** (với cấu trúc bảng/ngưỡng tương ứng).

## 7. Độ phức tạp

* **Độ phức tạp thời gian của shipping_fee:** $O(\log k)$ với $k$ là số mức cước (tìm kiếm nhị phân trên danh sách ngưỡng có độ dài $k - 1$; kiểm tra weight <= 0 là $O(1)$).
* **So với chuỗi if ... elif $k$ nhánh:** Chuỗi if ... elif có độ phức tạp thời gian $O(k)$ ở trường hợp xấu nhất (duyệt tuần tự từng nhánh). Khi $k$ lớn, bisect_left hoạt động tốt hơn, đồng thời gọn và ít lỗi lặp điều kiện hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| 500 | 22000 | 22000 |
| 501 | 27000 | 27000 |
| 1000 | 27000 | 27000 |
| 1001 | 33000 | 33000 |
| 2000 | 33000 | 33000 |
| 2001 | 45000 | 45000 |
| 5000 | 45000 | 45000 |
| 5001 | 60000 | 60000 |
| 1 | 22000 | 22000 |
| 0 | Khối lượng không hợp lệ: 0 | Khối lượng không hợp lệ: 0 |
| \-50 | Khối lượng không hợp lệ: -50 | Khối lượng không hợp lệ: -50 |
