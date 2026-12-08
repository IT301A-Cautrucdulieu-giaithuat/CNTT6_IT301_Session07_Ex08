# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

Sau `play_first()`, con trỏ `current` đứng ở node đầu tiên (`ZM001`). Sau `next_song()`, `current` dời sang node thứ hai (`ZM002`).

Trong mã hiện tại, hàm `prev_song()` bị chép nguyên từ `next_song()` nên vẫn dời `current` theo liên kết `self.current.next` (tiến về phía sau), làm con trỏ nhảy sang node `ZM003` thay vì lùi về `ZM001`.

## 2. Dòng lệnh cần sửa trong prev_song

Cần sửa dòng gán dời con trỏ trong `prev_song()` từ:

```python
self.current = self.current.next
```

thành:

```python
self.current = self.current.prev
```

(Đồng thời bổ sung các điều kiện kiểm tra `self.current is None` và `self.current.prev is None` trước khi thực hiện lệnh gán này.)

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Ở lần bấm "Bài trước" thứ hai trong mã cũ, `current` đang trỏ tới node cuối `ZM003` nên thuộc tính `self.current.next` có giá trị là `None`. Sau khi chạy lệnh `self.current = self.current.next`, biến `self.current` bị gán thành `None`.

Ngay dòng tiếp theo (`return "Đang phát: " + self.current.value`), Python truy cập thuộc tính `.value` trên đối tượng `None` nên báo lỗi `AttributeError: 'NoneType' object has no attribute 'value'`.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Sau khi lỗi trên xảy ra, `self.current` đã bị ghi đè thành `None` nên trình phát **mất hoàn toàn dấu vết bài hát đang phát trước đó** (không thể giữ nguyên bài đang phát như yêu cầu nghiệp vụ).

Vì vậy, bắt buộc phải kiểm tra điều kiện biên trước khi dời con trỏ: nếu đang ở đầu hoặc cuối danh sách thì dừng lại và trả về thông báo ngay, giữ nguyên giá trị của `self.current`.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Sau khi đã kiểm tra `self.current is not None`:

- **Đang ở bài cuối:** `self.current.next is None`
- **Đang ở bài đầu:** `self.current.prev is None`

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Với trình phát mới mở (`new_player = Player()`), thuộc tính `self.current` có giá trị là `None`.

Khi gọi `next_song()` của mã hiện tại, chương trình báo lỗi `AttributeError: 'NoneType' object has no attribute 'next'` ngay tại dòng lệnh đầu tiên của hàm: `self.current = self.current.next`.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách phát đang trống, `self.head` là `None`. Hàm `play_first()` hiện tại gán `self.current = self.head` (tức `self.current = None`), sau đó thực hiện `self.current.value` ở câu lệnh `return` nên báo lỗi `AttributeError: 'NoneType' object has no attribute 'value'`.

**Cách sửa:** Kiểm tra `if self.head is None:` ngay đầu hàm và trả về `"Danh sách phát đang trống."` trước khi gán `self.current`.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

- **Trên danh sách liên kết đôi:** Mỗi lần bấm nút (`play_first`, `next_song`, `prev_song`) đều chỉ tốn **$O(1)$** (1 bước truy cập trực tiếp qua `head`, `current.next` hoặc `current.prev`), dù danh sách có 3 bài hay 3.000 bài.
- **Nếu dùng danh sách liên kết đơn:** Mỗi node chỉ có liên kết xuôi `next` mà không có liên kết ngược `prev`. Để lùi về bài trước, chương trình buộc phải duyệt tuần tự từ `head` cho tới khi tìm được node có `node.next is current`, tốn **$O(n)$** (lên tới $n - 1$ bước với danh sách $n$ bài).

## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |