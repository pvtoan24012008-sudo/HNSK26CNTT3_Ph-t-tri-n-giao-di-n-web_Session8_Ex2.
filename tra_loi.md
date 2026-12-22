| Phần tử | position | Điểm tựa |
|---|---|---|
| Nút `.call-button` | fixed | Khung nhìn |
| Phần đầu trang | sticky | Khung nhìn (dính ở mép trên, top: 0) |
| Nhãn `.new-tag` | absolute | Thẻ món chứa nó (position: relative) |

- Thẻ món (`.menu-item`) cũng là phần tử được định vị (`position: relative`) và đứng sau `.call-button` trong HTML
- Khi bỏ `z-index` của `.call-button` (về `auto`), nếu hai bên ở cùng mức xếp chồng mà không có `z-index` cao hơn để phân định, trình duyệt vẽ theo thứ tự nguồn nên thẻ món đứng sau sẽ vẽ đè lên nút dù nút dùng `position: fixed`
- Đặt `z-index: 50` (nhỏ hơn `100`) cho `.call-button` giúp nút luôn nằm trên thẻ món, kết hợp `padding-bottom: 5rem` ở `footer` để dòng địa chỉ không bị nút che khi cuộn hết trang