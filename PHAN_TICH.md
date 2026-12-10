Phân tích và thiết kế: đặt cọc CellphoneS
1. Input / Output
Chức năng	Dữ liệu nhập (kiểu)	Kết quả in ra khi hợp lệ	Thông báo trong các bẫy
Xem toàn bộ danh sách	Lựa chọn str	In danh sách khách và tổng số khách	Lựa chọn không hợp lệ.
Xem một trang	Vị trí bắt đầu (str), chuyển thành int	In tối đa 3 khách, kèm vị trí	Vị trí phải là số nguyên; Vị trí phải từ 1 đến n
Khách đặt cọc	Mã khách (str)	Đã nhận cọc của KH106, vị trí 6.	Mã khách phải có dạng KH và 3 chữ số; Khách KH106 đã có trong danh sách
Chèn khách ưu tiên	Mã khách (str), vị trí (str)	Đã chèn KH200 vào vị trí 1.	Mã khách không hợp lệ; khách đã tồn tại; Vị trí phải là số nguyên; Vị trí phải từ 1 đến n+1
Hủy suất theo vị trí	Vị trí (str)	Đã hủy suất của KH201 (vị trí 8).	Danh sách đặt cọc đang trống; Vị trí phải là số nguyên; Vị trí phải từ 1 đến n
Thoát	Lựa chọn (str)	Đã thoát chương trình.	Lựa chọn không hợp lệ.

Trong đó:
- n là số lượng khách hiện có.
- Vị trí người dùng nhập bắt đầu từ 1.
- Chỉ số bên trong danh sách liên kết bắt đầu từ 0.
- Mã khách hợp lệ có dạng KH theo sau bởi 3 chữ số, ví dụ KH200.
2. Luồng chương trình
1. Khởi tạo danh sách liên kết đơn bằng make_list(), gồm KH101 đến KH105.
2. Hiển thị menu chính và nhận lựa chọn.
3. Xử lý theo lựa chọn:
   - 1 – Xem danh sách: Chọn xem toàn bộ hoặc xem từng trang, mỗi trang tối đa 3 khách.
   - 2 – Khách đặt cọc: Kiểm tra mã khách, kiểm tra trùng, sau đó thêm node vào cuối danh sách.
   - 3 – Chèn khách ưu tiên: Kiểm tra mã khách, kiểm tra vị trí, sau đó chèn node vào vị trí được chọn.
   - 4 – Hủy suất: Kiểm tra danh sách và vị trí, lấy mã khách cần hủy rồi xóa node.
   - 5 – Thoát: Kết thúc chương trình.
4. Nếu dữ liệu không hợp lệ, in thông báo lỗi và quay lại menu.
5. Nếu chưa chọn thoát, tiếp tục vòng lặp menu.
3. Sơ đồ con trỏ khi chèn, hủy
Giả sử danh sách ban đầu:
head
 |
 v
KH101 -> KH102 -> KH103 -> KH104 -> KH105 -> None
                                              ^
                                             tail


a. Chèn vào đầu danh sách (vị trí 1)

Chèn KH200:
Trước:

head
 |
 v
KH101 -> KH102 -> KH103 -> None


Sau:

head
 |
 v
KH200 -> KH101 -> KH102 -> KH103 -> None
                                      ^
                                     tail


Cách thực hiện:
- Tạo node mới KH200.
- Cho node_moi.next = head.
- Cập nhật head = node_moi.
- Nếu danh sách ban đầu rỗng, cập nhật thêm tail = node_moi.
b. Chèn vào giữa danh sách (ví dụ vị trí 3)

Chèn KH200 vào vị trí 3:
Trước:

KH101 -> KH102 -> KH103 -> KH104 -> None


Sau:

KH101 -> KH102 -> KH200 -> KH103 -> KH104 -> None


Cách thực hiện:
- Duyệt đến node đứng trước vị trí cần chèn (KH102).
- Cho node_moi.next = KH103.
- Cho KH102.next = node_moi.
c. Chèn vào cuối danh sách (vị trí n+1)
Trước:

KH101 -> KH102 -> KH103 -> None
                             ^
                            tail


Sau:

KH101 -> KH102 -> KH103 -> KH200 -> None
                                      ^
                                     tail


Cách thực hiện:
- Cho tail.next = node_moi.
- Cập nhật tail = node_moi.
d. Hủy node ở cuối danh sách
Trước:

KH101 -> KH102 -> KH103 -> None
                             ^
                            tail


Sau:

KH101 -> KH102 -> None
                    ^
                   tail


Cách thực hiện:
- Duyệt đến node đứng trước node cuối.
- Cho node_truoc.next = None.
- Cập nhật tail = node_truoc.
4. Số node đi qua và Big-O
Gọi n là tổng số node trong danh sách, k là vị trí cần truy cập (tính từ 1).
Phương thức	Số node đi qua (vị trí k)	Big-O
count()	n node	O(n)
add_last()	0 node nếu có tail	O(1)
get(k-1)	k node	O(k), trường hợp xấu nhất O(n)
insert_at(k-1)	k-1 node trước vị trí chèn	O(k), trường hợp xấu nhất O(n)
remove_at(k-1)	k-1 node trước vị trí xóa	O(k), trường hợp xấu nhất O(n)
page()	Duyệt đến vị trí bắt đầu rồi lấy tối đa 3 node	O(n)

Giải thích:
- O(1): Thực hiện số thao tác cố định, không phụ thuộc số node.
- O(n): Có thể phải duyệt toàn bộ danh sách.
- O(k): Số node cần duyệt phụ thuộc vị trí cần tìm.
Lưu ý: get, insert_at, remove_at còn gọi count() để kiểm tra chỉ số trong phiên bản code hiện tại. Vì vậy, tổng độ phức tạp thực tế của các phương thức này là O(n), kể cả khi vị trí nằm gần đầu danh sách.
5. So với list Python
Tiêu chí	Danh sách liên kết đơn	List Python
Cách lưu dữ liệu	Mỗi node lưu giá trị và con trỏ next	Lưu các phần tử trong vùng nhớ liên tiếp
Truy cập phần tử	Phải duyệt từ head	Truy cập bằng chỉ số nhanh
Thêm đầu	O(1)	O(n) do phải dịch chuyển phần tử
Thêm cuối	O(1) nếu có tail	O(1) trung bình
Chèn giữa	O(n) để tìm vị trí	O(n) do phải dịch chuyển phần tử
Xóa giữa	O(n) để tìm vị trí	O(n) do phải dịch chuyển phần tử
Bộ nhớ	Mỗi node cần thêm con trỏ next	Có thể có dung lượng dự phòng để thêm phần tử