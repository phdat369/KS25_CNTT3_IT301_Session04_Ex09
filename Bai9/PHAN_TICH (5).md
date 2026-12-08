# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm                 | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ                      | Trả về trong các bẫy                                                      |
| -------------------- | ---------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------- |
| `find_transaction` | list,str,int                 | Vị trí xuất hiện đầu tiên cần tìm | List rỗng hoặc không tìm thấy                                            |
| `count_matches`    | list,str,int                 | Số lần xuất hiện mã cần tìm         | List rỗng hoặc không tìm thấy                                            |
| `search_message`   | list,str                     | Chuỗi thông báo cho nhân viên         | Mã giao dịch trống, vui lòng nhập lại<br />Không tìm thấy giao dịch |

## 2. Ba câu hỏi kiểm tra

| Câu hỏi         | find_transaction                                                                                                                                             | count_matches                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Cơ sở           | index >= len(codes) thì trả về -1, nghĩa là đã duyệt hết danh sách mà không tìm thấy                                                           | index >= len(codes) thì trả về 0, vì không còn phần tử nào để đếm                                                          |
| Phần ghép       | Nếu mã tại vị trí hiện tại khớp với target sau chuẩn hóa thì trả về index; nếu không khớp thì trả về kết quả của lời gọi tiếp theo | Nếu mã hiện tại khớp thì cộng 1 vào kết quả đếm phần còn lại; nếu không khớp thì chỉ lấy kết quả phần còn lại |
| Tiến về cơ sở | Mỗi lần gọi tăng index lên 1, tiến gần đếnlen(codes)                                                                                                | Mỗi lần gọi tăng index lên 1, tiến gần đến len(codes)                                                                          |

## 3. Cắt list và truyền vị trí

| Cách         | Số phần tử bị sao chép với n giao dịch |
| ------------- | --------------------------------------------- |
| `codes[1:]` | n(n-1)/2                                      |
| `index`     | 0 phần tử                                   |

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")



| Lời gọi | index | Mã đang kiểm tra | Kết quả                               |
| --------- | ----- | ------------------- | --------------------------------------- |
| 1         | 0     | `"A"`             | Không khớp, gọi tiếp với index = 1 |
| 2         | 1     | `"B"`             | Không khớp, gọi tiếp với index = 2 |
| 3         | 2     | `"C"`             | Khớp, trả về 2                       |

## 5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch

Với yêu cầu hiện tại, tiếp tục dùng đệ quy và truyền index để xử lý danh sách vài trăm giao dịch.

Nếu hệ thống cần hỗ trợ 5.000 giao dịch hoặc nhiều hơn, nên chuyển sang cách duyệt bằng vòng lặp để không phụ thuộc vào giới hạn call stack của Python

## 6. Độ phức tạp

| Hàm             | Thời gian                                          | Bộ nhớ phụ |
| ---------------- | --------------------------------------------------- | ------------- |
| find_transaction | O(n),O(1) trong trường hợp tìm thấy ngay đầu | O(n)          |
| count_matches    | O(n)                                                | O(n)          |
| search_message   | O(n)                                                | O(n)          |
