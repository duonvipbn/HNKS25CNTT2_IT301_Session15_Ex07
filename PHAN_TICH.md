# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay mã cũ

`dict.fromkeys(districts, [])` gán cùng một đối tượng list cho cả ba quận được theo dõi. Gọi list đó là `L`.

| Chuyến vừa xử lý | `groups` sau chuyến |
|---|---|
| `CX101`, Ba Đình | Ba Đình, Cầu Giấy, Hai Bà Trưng đều trỏ tới `L = ['CX101']` |
| `CX102`, Cầu Giấy | Ba Đình, Cầu Giấy, Hai Bà Trưng đều trỏ tới `L = ['CX101', 'CX102']` |
| `CX103`, Ba Đình | Ba Đình, Cầu Giấy, Hai Bà Trưng đều trỏ tới `L = ['CX101', 'CX102', 'CX103']` |
| `CX104`, Long Biên | Ba quận vẫn trỏ tới `L`; `"Khác"` trỏ tới list mới `['CX104']` |
| `CX105`, Cầu Giấy | Ba quận đều trỏ tới `L = ['CX101', 'CX102', 'CX103', 'CX105']`; `"Khác"` vẫn là `['CX104']` |
| `CX106`, Ba Đình | Ba quận đều trỏ tới `L = ['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; `"Khác"` vẫn là `['CX104']` |
| `CX107`, Gia Lâm | Ba quận vẫn trỏ tới `L`; `"Khác"` bị thay bằng list mới `['CX107']` |

Sau chuyến cuối có **2 đối tượng list khác nhau**: một list dùng chung cho ba quận theo dõi và một list cho `"Khác"`. Có thể kiểm chứng trên phiên bản lỗi bằng `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])` (đúng), còn `id(groups["Ba Đình"]) != id(groups["Khác"])`. Các giá trị `id` cụ thể thay đổi theo lần chạy.

Khởi tạo sửa thành `groups = {district: [] for district in districts}`. Mỗi lần comprehension tạo một list riêng, thay vì lặp lại cùng một tham chiếu như `dict.fromkeys(districts, [])`.

## 2. Lỗi của khóa `"Khác"`

Dòng lỗi là `groups["Khác"] = [code]`: mỗi chuyến ngoài danh sách lại gán một list mới, ghi đè chuyến ngoài danh sách trước đó. Dùng `groups.setdefault("Khác", []).append(code)` sẽ tạo list ở lần đầu và nối các chuyến tiếp theo; cách tương đương là kiểm tra `"Khác" not in groups` rồi khởi tạo trước khi append.

Hai cách có cùng độ phức tạp trung bình O(1) cho thao tác trên dict. `setdefault` thực hiện tra cứu/khởi tạo trong một thao tác; cách `if` có thể tra cứu nhiều hơn một lần nhưng số lần vẫn cố định, nên vẫn là O(1) trung bình. Cả hai đều không ghi đè các chuyến đã gom.

## 3. `busiest` và quy tắc hòa

`max(groups, key=len)` truyền từng **khóa quận** vào `len`, nên so sánh độ dài tên quận chứ không so sánh số mã chuyến trong value. Với dữ liệu lỗi, `Hai Bà Trưng` là tên dài nhất nên bị chọn, dù không có chuyến nào.

Bản sửa duyệt `groups.items()`, so sánh `len(codes)`, và chỉ cập nhật khi số chuyến **lớn hơn** mức lớn nhất hiện tại. Vì vậy quận đứng trước trong thứ tự dict được giữ lại khi hòa. Dict rỗng trả `None`.

Nếu đổi điều kiện `>` thành `>=`, mỗi quận hòa sau đó sẽ thay quận đã chọn, nên kết quả là quận đứng sau cùng trong nhóm hòa. Quy tắc hòa cần được nêu rõ để kết quả điều phối ổn định, có thể dự đoán và không phụ thuộc vào một cách chọn ngẫu nhiên.

## 4. Độ phức tạp

Với `n` chuyến và `k` quận theo dõi, khởi tạo dict tốn O(k); duyệt chuyến tốn O(n) trung bình vì kiểm tra `district in groups` là tra cứu khóa dict O(1) trung bình. Tổng thời gian `group_by_district` là **O(n + k)** trung bình. `district in districts` là tìm tuyến tính O(k) cho mỗi chuyến, dẫn đến O(nk), nên kiểm tra membership trên dict đã khởi tạo là phù hợp hơn.

`busiest` duyệt `g` nhóm một lần, thời gian O(g), bộ nhớ phụ O(1). Việc tạo kết quả của `group_by_district` cần O(k + n) bộ nhớ trong trường hợp mọi chuyến đều được giữ trong các list; đây là dữ liệu kết quả, không thể tránh nếu phải trả về các mã chuyến.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi (đã chạy) |
|---|---|
| Không có chuyến; theo dõi `A`, `B` | `{'A': [], 'B': []}`; đông nhất `A` (hòa 0 chuyến, lấy khóa đầu) |
| Hai chuyến đều ở ngoài danh sách; theo dõi `A` | `{'A': [], 'Khác': ['1', '2']}`; đông nhất `Khác` |
| Danh sách quận rỗng; có hai chuyến ở ngoài | `{'Khác': ['1', '2']}`; đông nhất `Khác` |
| `A` và `B` mỗi quận một chuyến, theo dõi theo thứ tự `A`, `B` | `{'A': ['1'], 'B': ['2']}`; đông nhất `A` |
| `Q` có ba chuyến; tên dài `Tên dài nhất` có một chuyến | `{'Tên dài nhất': ['4'], 'Q': ['1', '2', '3']}`; đông nhất `Q` |

Các trường hợp trên lần lượt kiểm tra không có dữ liệu, chuyến ngoài danh sách, không có quận theo dõi, quy tắc hòa và việc không so độ dài tên quận.

## 6. Thứ tự khóa

Các khóa theo dõi xuất hiện theo thứ tự `districts` (các tên trùng nhau nếu có chỉ tạo một khóa). `"Khác"` chỉ được thêm khi gặp chuyến ngoài danh sách lần đầu; lúc đó các khóa theo dõi đã được tạo hết, nên `"Khác"` đứng cuối. Dict giữ thứ tự chèn, vì vậy không cần sắp xếp.
