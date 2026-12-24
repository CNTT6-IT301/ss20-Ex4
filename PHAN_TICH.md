# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không | In "1. Cầu Giấy: 3 bưu phẩm", mỗi bưu cục một dòng | Bưu cục rỗng in 0 bưu phẩm |
| 2. Nhận bưu phẩm | Số bưu cục, mã, giờ (chuỗi) | Đã nhận VP1009 tại bưu cục Hà Đông | Kiểm tra theo thứ tự: Bưu cục phải từ 1 đến 3, rồi Mã bưu phẩm phải có dạng VP và 4 chữ số, rồi Mã bưu phẩm đã có: VP1001, rồi Giờ phải có dạng HH:MM từ 06:00 đến 21:00, rồi Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (11:30). Bưu cục sai thì báo trước dù mã và giờ cũng sai (bẫy 4) |
| 3. Xem bảng kê chung | Không | In các bưu phẩm theo giờ, dòng Tổng 9 bưu phẩm, 13 phép so sánh | Cùng giờ: bưu cục đi trước trong danh sách đứng trước (bẫy 1). Không có bưu phẩm: bảng kê rỗng, 0 phép so sánh (bẫy 2). Danh sách bưu cục không đổi (bẫy 3) |
| 4. Xem bưu phẩm trong khung giờ | Giờ bắt đầu, giờ kết thúc | In các bưu phẩm có giờ từ bắt đầu đến kết thúc, tính cả hai đầu | Không có: Không có bưu phẩm trong khung giờ này. Giờ sai dạng: Giờ phải có dạng HH:MM từ 06:00 đến 21:00. Khung ngược: Giờ bắt đầu không được muộn hơn giờ kết thúc |
| 5. Thoát | Không | Tạm biệt! | Nhập ngoài 1-5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Tạo dữ liệu bằng make_offices().
2. Lặp: in menu, đọc lựa chọn.
3. Lựa chọn 1: duyệt các bưu cục, in tên và số bưu phẩm.
4. Lựa chọn 2: đọc số bưu cục, mã, giờ. Gọi add_parcel. Thành công thì in "Đã nhận ...", ValueError thì in "Lỗi: ...".
5. Lựa chọn 3: gọi merge_all, in từng dòng bằng show_rows rồi in dòng Tổng.
6. Lựa chọn 4: đọc hai giờ, gọi in_window. Rỗng thì in "Không có bưu phẩm trong khung giờ này", ValueError thì in "Lỗi: ...".
7. Lựa chọn 5: in "Tạm biệt!" rồi thoát. Lựa chọn khác: in thông báo không hợp lệ rồi lặp lại.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

Giải thuật merge_two(left, right):
1. merged rỗng, i = 0, j = 0, count = 0.
2. Khi còn cả hai list: count tăng 1. Nếu giờ left[i] <= giờ right[j] thì chép left[i], i tăng 1. Ngược lại chép right[j], j tăng 1.
3. Chép phần còn lại của left rồi của right.
4. Trả (merged, count).

Giải thuật merge_all(offices):
1. result = list rỗng, total = 0.
2. Với từng bưu cục theo thứ tự: result, count = merge_two(result, danh sách bưu cục); total tăng count.
3. Trả (result, total).

Lưu đồ:
Bắt đầu → result = [], total = 0 → còn bưu cục? Không: trả (result, total) và kết thúc. Có: merge_two(result, bưu cục) → cộng số phép so sánh vào total → quay lại bước "còn bưu cục?".

Chạy tay trên dữ liệu mẫu (A = Cầu Giấy, B = Hà Đông, C = Long Biên):

| Sau bưu cục | Thao tác | Kết quả | Số phép so sánh |
|---|---|---|---|
| A | Trộn list rỗng với A: không so sánh, chép cả A | VP1001, VP1004, VP1007 | 0 |
| B | 07:10 = 07:10 lấy VP1001; 08:40 > 07:10 lấy VP1002; 08:40 < 09:00 lấy VP1004; 10:05 > 09:00 lấy VP1005; chép nốt VP1007 | VP1001, VP1002, VP1004, VP1005, VP1007 | 4 (tổng 4) |
| C | 07:10 > 06:55 lấy VP1003; 07:10 < 08:40 lấy VP1001; 07:10 < 08:40 lấy VP1002; 08:40 = 08:40 lấy VP1004; 09:00 > 08:40 lấy VP1006; 09:00 < 11:30 lấy VP1005; 10:05 < 11:30 lấy VP1007; chép nốt VP1008 | VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008 | 7 (tổng 11) |

Số phép so sánh sau từng bưu cục (cộng dồn): 0, 4, 11.

## 4. Quy định cùng giờ

- Trong merge_two điều kiện là <=: khi hai giờ bằng nhau thì lấy phần tử của left trước. Nếu dùng < thì lúc bằng nhau sẽ lấy right trước, sai quy định.
- Thứ tự trộn: left luôn là kết quả của các bưu cục đi trước, right là bưu cục đang trộn vào. Vì vậy cùng giờ thì bưu cục đứng trước trong danh sách đi trước. Ví dụ VP1001 (Cầu Giấy) và VP1002 (Hà Đông) cùng 07:10 thì VP1001 trước.
- Trong cùng một bưu cục, phép trộn chỉ lấy phần tử theo thứ tự có sẵn nên hai bưu phẩm cùng giờ giữ nguyên thứ tự ghi. Kết quả luôn giống nhau giữa các lần in, không như cách nối rồi xếp lại.

## 5. Chi phí khi có k bưu cục

Mỗi bưu cục m bưu phẩm. Lần trộn thứ i trộn kết quả (i-1)·m phần tử với m phần tử, chép ra i·m phần tử. Tổng số phần tử được chép: m·(1 + 2 + ... + k) = k(k+1)·m/2, cỡ k²·m/2. Ví dụ k = 20, m = 2000: khoảng 420.000 lần chép, trong khi chỉ có 40.000 bưu phẩm.

Cách trộn khác tốn ít hơn (chỉ mô tả): trộn theo cặp như merge sort. Lần lượt trộn bưu cục 1 với 2, 3 với 4, ... rồi trộn các kết quả theo cặp, lặp đến khi còn một list. Có khoảng log2(k) vòng, mỗi vòng chép tất cả k·m phần tử, tổng cỡ k·m·log2(k) (với k = 20 khoảng 4,3 · 40.000 = 173.000). Vẫn trộn bên trái trước bên phải để giữ quy định cùng giờ. Cách khác là dùng heap chọn phần tử nhỏ nhất của k list, cũng cỡ k·m·log2(k).
