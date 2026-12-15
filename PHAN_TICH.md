# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

- **Nguyên nhân:** Khi tìm thấy `ZM003`, vòng lặp chỉ thực hiện ngắt liên kết (`prev.next = prev.next.next`) mà không giảm `playlist.size`. Ngay sau đó, hàm gọi `playlist.add_first(code)` và phương thức này thực hiện `self.size += 1`, khiến `size` tăng từ 4 lên 5.
- **Lệnh còn thiếu:** Cần thêm `playlist.size -= 1` ngay khi gỡ node khỏi vị trí cũ (hoặc thực hiện đổi con trỏ trực tiếp mà không gọi `add_first`).

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

- **Con trỏ `tail` hiện tại:** Sau khi gỡ `ZM004` (node cuối), `playlist.tail` vẫn đang trỏ tới node `ZM004` cũ (lúc này đã bị tách khỏi chuỗi liên kết chính từ `head`).
- **Lệnh cần thêm:** Khi gỡ node cuối (`prev.next.next is None`), cần cập nhật lại con trỏ cuối bằng lệnh `playlist.tail = prev` ngay sau khi ngắt liên kết `prev.next = None`.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?\

- Vòng lặp `while` bắt đầu kiểm tra từ `prev.next` (tức là node thứ hai trở đi), do đó **không bao giờ xét tới `playlist.head`**
- Vì `ZM004` đang nằm ở `head`, vòng lặp chạy đến cuối danh sách mà không tìm thấy và thoát ra. Sau đó, lệnh `playlist.add_first("ZM004")` vẫn được chạy vô điều kiện, chèn thêm một node `ZM004` mới vào đầu danh sách, tạo ra 2 bài `ZM004` đứng cạnh nhau.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

- Khi tìm `ZM999` (không tồn tại), vòng lặp `while` duyệt qua toàn bộ danh sách cho đến khi `prev.next` bằng `None` thì dừng lại một cách bình thường.
- Mã nguồn cũ không có biến cờ hay câu lệnh kiểm tra xem bài hát có thực sự được tìm thấy hay không. Do đó, sau vòng lặp, chương trình mặc định chạy tiếp `playlist.add_first("ZM999")` và luôn `return True`.

## 5. Vì sao ZM005 không xuất hiện?

- Do lỗi ở lần gọi thứ hai (mục 2), `playlist.tail` vẫn trỏ vào node `ZM004` cũ (đã bị cô lập khỏi danh sách chính).
- Khi gọi `playlist.add_last("ZM005")`, phương thức nối `ZM005` vào sau `self.tail` (tức là nối sau node `ZM004` bị cô lập đó). Vì `to_text()` duyệt từ `self.head` theo chuỗi `ZM004 -> ZM003 -> ZM001 -> ZM002 -> None`, nhánh chứa `ZM005` không bao giờ được chạm tới.

## 6. Vì sao danh sách rỗng báo AttributeError?

- Trên danh sách mới tạo, `playlist.head` có giá trị là `None`, nên `prev = playlist.head` cũng mang giá trị `None`.
- Ngay tại điều kiện lặp đầu tiên `while prev.next is not None:`, Python cố gắng truy cập thuộc tính `.next` của đối tượng `None` và ném ra ngoại lệ `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp     | Việc cần làm                                                                                                | Trả về  |
| -------------- | ----------------------------------------------------------------------------------------------------------- | ------- |
| Danh sách rỗng | Kiểm tra `playlist.head is None`, không làm gì cả                                                           | `False` |
| Bài đã ở đầu   | Kiểm tra `playlist.head.value == code`, giữ nguyên danh sách                                                | `True`  |
| Bài ở giữa     | Gỡ node khỏi vị trí hiện tại (`prev.next = prev.next.next`), giảm `size` đi 1, gọi `add_first(code)`        | `True`  |
| Bài ở cuối     | Gỡ node cuối (`prev.next = None`), cập nhật `playlist.tail = prev`, giảm `size` đi 1, gọi `add_first(code)` | `True`  |
| Không có bài   | Duyệt hết danh sách không thấy `code`, không thay đổi danh sách                                             | `False` |

## 8. Big-O thời gian của play_now và lý do

- **Độ phức tạp thời gian:** $O(n)$ (với $n$ là số lượng bài hát trong danh sách).
- **Lý do:** Phần quyết định chi phí là vòng lặp `while` dùng để tìm kiếm tuần tự node có mã `code` từ đầu đến cuối danh sách liên kết đơn. Trong trường hợp xấu nhất (bài hát nằm ở cuối danh sách hoặc không tồn tại), thuật toán phải duyệt qua toàn bộ $n$ phần tử. Các thao tác cập nhật con trỏ và `add_first` chỉ tốn $O(1)$.
