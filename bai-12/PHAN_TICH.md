# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code` | code: str, max_uses: int | Chuỗi thêm mã thành công | Chuỗi mã đã tồn tại hoặc số lượt không hợp lệ |
| `use` | customer: str, code: str | Chuỗi áp dụng và lượt còn lại | Chuỗi mã không tồn tại, đã dùng hoặc hết lượt |
| `remaining` | code: str | Số nguyên lượt còn lại | -1 nếu không có mã |

## 2. Chạy tay use của kịch bản

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng | Thông báo |
|---|---|---|---|
| KH001, XANH50 | 1 | {(KH001, XANH50)} | Áp dụng XANH50 cho KH001 (còn 1 lượt) |
| kh001, xanh50 | 1 | {(KH001, XANH50)} | KH001 đã dùng mã XANH50 |
| KH002, XANH50 | 0 | {(KH001, XANH50), (KH002, XANH50)} | Áp dụng XANH50 cho KH002 (còn 0 lượt) |
| KH003, XANH50 | 0 | {(KH001, XANH50), (KH002, XANH50)} | Mã XANH50 đã hết lượt |
| KH003, TET2026 | 0 | {(KH001, XANH50), (KH002, XANH50)} | Mã không tồn tại: TET2026 |

Kịch bản gốc có 5 lệnh use, không phải 6 như phần yêu cầu

## 3. Thiết kế dữ liệu, khóa tuple

Dùng dict lưu mã và lượt còn lại, set lưu tuple (khách, mã) để tra cứu O(1) trung bình

Tuple chứa hai chuỗi, không thay đổi được và có thể băm, cùng khách vẫn dùng được mã khác

## 4. Thứ tự kiểm tra

Kiểm tra mã tồn tại, khách đã dùng, rồi mới kiểm tra hết lượt

KH001 dùng lại XANH50 khi còn 0 lượt sẽ báo đã dùng, nếu kiểm tra hết lượt trước sẽ báo hết lượt

## 5. Chi phí nếu dùng list

Với dữ liệu đề bài, 60000 lần đầu cần 60000 × 59999 / 2 phép so sánh, 20000 khách mới tiếp theo cần 20000 × 60000, 20000 khách lặp cần 20000 × 20001 / 2

Tổng khoảng 3,2 tỷ phép so sánh nếu kiểm tra đã dùng trước hết lượt, độ phức tạp xấu nhất O(n²)

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Thêm A 2 lượt, thêm lại a 5 lượt | Mã đã tồn tại: A | Mã đã tồn tại: A |
| Thêm B 0 lượt | Số lượt không hợp lệ: 0 | Số lượt không hợp lệ: 0 |
| KH1 dùng A | Áp dụng A cho KH1 (còn 1 lượt) | Áp dụng A cho KH1 (còn 1 lượt) |
| kh1 có khoảng trắng dùng A | KH1 đã dùng mã A | KH1 đã dùng mã A |
| KH2 dùng A | Áp dụng A cho KH2 (còn 0 lượt) | Áp dụng A cho KH2 (còn 0 lượt) |
| KH3 dùng A | Mã A đã hết lượt | Mã A đã hết lượt |
| KH1 dùng lại A | KH1 đã dùng mã A | KH1 đã dùng mã A |
| KH1 dùng Z | Mã không tồn tại: Z | Mã không tồn tại: Z |
| Thêm B 1 lượt, KH1 dùng B | Áp dụng B cho KH1 (còn 0 lượt) | Áp dụng B cho KH1 (còn 0 lượt) |
| remaining A và Z | 0 và -1 | 0 và -1 |
| 100000 yêu cầu, 80000 khách, 60000 lượt | 60000 thành công, còn 0 lượt, dưới 2 giây | Đạt test 100000 lượt |

Các dòng dùng A theo thứ tự trên là kịch bản riêng gồm 3 khách và khách dùng lại xen kẽ, kết quả chạy khớp dự đoán

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| normalize | O(L) | O(L) |
| __init__ | O(1) | O(1) |
| add_code | O(L) trung bình | O(L) |
| use | O(L) trung bình | O(L) |
| remaining | O(L) trung bình | O(L) |

L là tổng độ dài chuỗi đầu vào, nếu mã có độ dài giới hạn thì các thao tác trên là O(1) trung bình vì dùng dict và set

Với m mã và u cặp đã dùng, bộ nhớ lưu trữ O(m + u) khi độ dài mã giới hạn, tra cứu xấu nhất O(m + u) nếu va chạm băm nhiều
