# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
|---|---|---|
| selection_sort_dem | Ngoài vòng lặp trong | Số lượt vòng ngoài (n - 1) |
| bubble_sort_dem | Bên trong lệnh if đổi chỗ | Số lần đổi chỗ |
| insertion_sort_dem | Bên trong thân vòng while | Số lần dịch phần tử |

## 2. Selection trên list đã xếp
- Vòng lặp trong chạy lần lượt 4, 3, 2, 1 lần ở các lượt i = 0, 1, 2, 3.
- Tổng số phép so sánh thật là 4 + 3 + 2 + 1 = 10 (không phải 4).

## 3. Bubble trên list gần xếp xong
Trên [12, 25, 18, 31, 40]:
- Lượt 1: so (12, 25), so (25, 18) rồi đổi chỗ, so (25, 31), so (31, 40) -> 4 lần so, 1 lần đổi chỗ.
- Lượt 2: so (12, 18), so (18, 25), so (25, 31) -> 3 lần so, không đổi chỗ nên dừng sớm.
- Số phép so sánh thật là 7, còn mã cũ chỉ báo 1.

## 4. Insertion trên list gần xếp xong
Trên [12, 25, 18, 31, 40]:
- Lượt i = 1 (25): dừng ngay vì điều kiện 12 > 25 sai.
- Lượt i = 2 (18): dịch 25 rồi dừng vì 12 > 18 sai.
- Lượt i = 3 (31): dừng ngay vì 25 > 31 sai.
- Lượt i = 4 (40): dừng ngay vì 31 > 40 sai.
- Lần so làm vòng dừng không được đếm trong mã cũ vì vòng while thoát trước khi chạy dem += 1 bên trong thân vòng lặp.

## 5. Vì sao dòng xếp ngược trùng số đúng
- Khi list xếp ngược, mọi cặp so sánh trong Bubble đều phải đổi chỗ và mọi phần tử trong Insertion đều phải dịch hết về đầu (vòng while chỉ dừng khi j < 0, không dừng vì so sánh sai). Do đó số lần đổi chỗ hoặc số lần dịch trùng đúng với số phép so sánh n(n - 1) / 2.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| đã xếp | 10 | 4 | 4 |
| gần xếp xong | 10 | 7 | 5 |
| xáo trộn | 10 | 9 | 8 |
| xếp ngược | 10 | 10 | 10 |

- Thuật toán nên dùng: Insertion sort vì tốn ít phép so sánh và ít thao tác dịch chuyển nhất với dữ liệu đã xếp, gần xếp xong và xáo trộn; khi list xếp ngược thì cả ba cùng tốn O(n^2) (Selection ít đổi chỗ nhất).

## 7. Đếm thêm j >= 0
- Nếu đếm cả điều kiện j >= 0 thì mỗi bước so sánh đều cộng thêm 1 lượt kiểm tra j >= 0 (và thêm 1 lần ở cuối khi j = -1), làm tổng số đếm tăng khoảng gấp đôi.
- Kết luận về tốc độ tăng khi gấp đôi n không đổi: với list đã xếp vẫn tăng gấp 2 lần (O(n)), với list xếp ngược vẫn tăng gấp 4 lần (O(n^2)).

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| [] | 0 | 0 | 0 |
| [7] | 0 | 0 | 0 |
| 100 phần tử đã xếp | 4950 | 99 | 99 |
| 100 phần tử xếp ngược | 4950 | 4950 | 4950 |
