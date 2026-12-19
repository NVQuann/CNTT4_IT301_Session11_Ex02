# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Không có | `<stt>. <mã> \| <số>` từng dòng, `Đang chờ: <n> cuộc gọi` | Hàng trống: `Đang chờ: 0 cuộc gọi` |
| 2. Có cuộc gọi đến | Số điện thoại (str) | `Đã xếp <mã> (<số>), vị trí <n>` | `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`; `Lỗi: Số <số> đang trong hàng chờ` |
| 3. Nhận cuộc gọi | Không có | `Đang nghe <mã> (<số>)` | `Lỗi: Không có cuộc gọi đang chờ` |
| 4. Xem cuộc gọi tiếp theo | Không có | `Tiếp theo: <mã> (<số>)`, số đang chờ không đổi | `Không có cuộc gọi đang chờ` |
| 5. Thoát | Không có | `Tổng đài kết thúc ca trực. Tạm biệt!` | Không có |
| Menu | Lựa chọn (str) | Chạy chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5` |

## 2. Luồng chương trình

```
queue = make_queue()
lặp:
    in menu, đọc lựa chọn
    1: in từng cuộc gọi trong waiting(queue), in số đang chờ
    2: đọc số, gọi incoming(); ValueError thì in "Lỗi: ..."
    3: gọi answer(); ValueError thì in "Lỗi: ..."
    4: hàng rỗng thì in thông báo, ngược lại peek() và in
    5: in lời chào, dừng
    khác: in thông báo lựa chọn không hợp lệ
```

## 3. Sơ đồ head, tail

```
Ban đầu:         head -> A -> B -> C <- tail
Nhận A:          head -> B -> C <- tail
Nhận B:          head -> C <- tail
Nhận C:          head = None, tail = None
Có cuộc gọi D:   head -> D <- tail
```

## 4. Big-O và so với list

Cần `head` để lấy ở đầu và `tail` để thêm ở cuối mà không phải duyệt

| enqueue | dequeue | peek | is_empty | size |
|---|---|---|---|---|
| O(1) | O(1) | O(1) | O(1) | O(1) |

`list.pop(0)` là O(n) vì phải dời mọi phần tử phía sau, hàng chờ càng dài thì càng chậm
