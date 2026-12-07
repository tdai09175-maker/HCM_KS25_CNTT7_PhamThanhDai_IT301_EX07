# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head

Sau khi thực thi `target.tail.next = source.head` trong ví dụ, `mine.tail` vẫn trỏ tới
node `ZM003` thứ nhất, còn liên kết `.next` của node đó được nối tới node `ZM004`
trong danh sách nguồn:

```text
mine:
ZM001 -> ZM002 -> ZM003(cu) -> ZM003(trung) -> ZM004 -> ZM005 -> None
                    |             ^
                    |             |
                    +-------------+
                 mine.tail         source.head

shared:
ZM003 -> ZM004 -> ZM005 -> None
```

Việc hình dung chính xác các node cần lưu ý: ban đầu danh sách nguồn đã có node
`ZM003`, `ZM004`, `ZM005`. Sau lệnh nối, node `ZM003` thứ hai vốn nằm trong
`shared` trở thành phần có thể đi qua trên chuỗi của `mine` thông qua node
`ZM003` cũ của `mine`; từ đó, `ZM004` và `ZM005` cũng thuộc về chuỗi nguồn và
cả hai danh sách đều đang dùng chung chuỗi này. Tuy nhiên `mine.tail` không được
cập nhật, nên vẫn trỏ tới node `ZM003` cũ của `mine`, còn `mine.size` bị tăng
thêm sai thành 6.

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

`shared.add_last("ZM006")` thêm node mới sau node `ZM005` của danh sách nguồn.
Vì `mine` đã nối thẳng tới chuỗi của `shared`, node `ZM005` của chuỗi dùng chung
có `.next` trỏ tới node `ZM006` mới. Duyệt `mine` từ `head` vì vậy cũng đi qua
`ZM006`. Hai danh sách không độc lập nên thay đổi ở đuôi nguồn xuất hiện trong
đích.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

Sau lệnh nối, `mine.tail` vẫn trỏ tới node `ZM003` đầu tiên trong danh sách cũ
của `mine`, không trỏ tới node `ZM005`. Khi gọi `mine.add_last("ZM007")`,
phương thức gán `self.tail.next = node` với `self.tail` là node `ZM003` cũ.
Kết quả là nó ghi đè liên kết cũ nối từ `ZM003` tới node `ZM003` thứ hai của
nguồn. Chuỗi của `mine` trở thành `ZM001 -> ZM002 -> ZM003 -> ZM007 -> None`;
các node `ZM003` thứ hai, `ZM004`, `ZM005` không còn nằm trong chuỗi của `mine`.
Danh sách của bạn không bị cắt ở đầu, vẫn giữ
`ZM003 -> ZM004 -> ZM005 -> None` (và `mine` không còn chia sẻ các node đó).

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Với mỗi node trong `source`, ta tạo một node hoàn toàn mới trong `target` bằng
phương thức `target.add_last(current.value)`. Phương thức có sẵn này tự gắn node
vào đúng vị trí, cập nhật `tail` và tăng `size`. Việc tạo node riêng đảm bảo
không có liên kết node nào được dùng chung.

Ta duyệt `source` bằng `current = source.head` và `current = current.next`;
không sửa hoặc nối danh sách nguồn.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng `target.find(current.value)`. Phương thức trả về vị trí nếu bài đã có,
trả về `None` nếu bài chưa có. Chỉ khi `find(...) is None` thì gọi
`target.add_last(...)` và tăng biến đếm `added` thêm 1. Với các bài trùng trong
chính `source`, bài đầu tiên được thêm; bài sau bị `find` phát hiện và bỏ qua.

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

Trong mã cũ, `target.tail` bằng `None` nếu danh sách đích rỗng. Câu lệnh
`target.tail.next` cố truy cập thuộc tính `.next` của `None`, nên phát sinh
`AttributeError`. Cách làm mới không cần nối trực tiếp và không gọi `.next`
trên `target.tail`. Với danh sách rỗng, `target.add_last(...)` đã tự xử lý
bằng cách đặt cả `head` và `tail` cho node mới.

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Gọi n là số bài của `target` ban đầu và m là số bài của `source`.

- Duyệt `source`: O(m).
- Với bài thứ i của `source`, gọi `target.find(...)` tốn tối đa O(n + i)
  nếu danh sách đích đang tăng dần.
- Với mọi bài thêm, `target.add_last(...)` là O(1).

Do đó tổng chi phí xấp xỉ O(m * (n + m)) khi chưa trùng; trường hợp tổng quát
có thể mô tả là O(mn + m²). Phần tốn nhất là quá trình duyệt tìm trùng bằng
`find` cho từng bài của nguồn. Cách nối thẳng chỉ O(1) nhưng vi phạm độc lập
dữ liệu và các quy tắc bỏ trùng.

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Nối thẳng chỉ phù hợp khi hai danh sách được phép dùng chung node về sau,
không cần xóa hoặc thêm ở đuôi độc lập, và không yêu cầu bỏ bài trùng.
Điều kiện đi kèm là thao tác được cho phép chỉ theo một luồng, ví dụ phép
gộp tạm thời trong hàm sau đó không còn thay đổi một trong hai danh sách.
Nếu target và source cần giữ nguyên hoặc độc lập, phải chép từng node mới như
cách ở mục 4.
