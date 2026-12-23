# Phân tích lỗi: làm sạch mã khuyến mãi

## 1. Chạy tay kịch bản (mã hiện tại)

| Mã đầu vào | Sau chuẩn hóa | Kết quả mã hiện tại |
|---|---|---|
| XANH50 | XANH50 | Có trong set (sai thứ tự) |
| xanhtet | xanhtet | Có trong set (chưa đổi in hoa) |
| GIAM20 | GIAM20 | Có trong set |
| (chuỗi rỗng) | (chuỗi rỗng) | Bị giữ lại trong set |
| XANH50 | XANH50 | Bị bỏ vì trùng chính xác |
| Giam20 | Giam20 | Không bị bỏ vì khác hoa thường với GIAM20 |
| SANBAY | SANBAY | Có trong set (sai thứ tự) |
| (khoảng trắng) | (chuỗi rỗng) | Bị giữ lại nếu chưa có chuỗi rỗng |

- Những mã còn sai đặc tả: chuỗi rỗng (chưa lọc bỏ), xanhtet (chưa in hoa), Giam20 (trùng với GIAM20 nhưng không được chuẩn hóa trước khi đưa vào set), và toàn bộ thứ tự bị xáo trộn.

## 2. Thứ tự của set giữa các lần chạy
- Chạy 3 lần sẽ cho thứ tự mã khác nhau.
- Lý do: set là cấu trúc bảng băm không giữ thứ tự chèn; vị trí phần tử phụ thuộc vào giá trị hash() của chuỗi. Python mặc định bật ngẫu nhiên hóa giá trị băm (hash randomization) cho chuỗi ở mỗi lần khởi chạy tiến trình để tăng bảo mật, nên thứ tự duyệt set thay đổi giữa các lần chạy.

## 3. Thiết kế set đã gặp + list kết quả (chạy tay)
Dùng seen = set() để kiểm tra trùng trong O(1) trung bình và result = [] để giữ đúng thứ tự xuất hiện đầu tiên:

- XANH50 -> XANH50 | seen: {XANH50} | result: [XANH50]
- xanhtet -> XANHTET | seen: {XANH50, XANHTET} | result: [XANH50, XANHTET]
- GIAM20 -> GIAM20 | seen: {XANH50, XANHTET, GIAM20} | result: [XANH50, XANHTET, GIAM20]
- (rỗng) -> bỏ qua | seen và result giữ nguyên
- XANH50 -> XANH50 | đã có trong seen, bỏ qua
- Giam20 -> GIAM20 | đã có trong seen, bỏ qua
- SANBAY -> SANBAY | seen: {XANH50, XANHTET, GIAM20, SANBAY} | result: [XANH50, XANHTET, GIAM20, SANBAY]
- (khoảng trắng) -> bỏ qua | seen và result giữ nguyên

## 4. Chi phí của new_codes
- Trong mã cũ, old là list có m mã nên phép kiểm tra code not in old duyệt tuyến tính mất O(m) bước. Lặp qua n mã mới làm cả hàm tốn O(n * m) thời gian.
- Cách sửa: đổi clean_codes(existing) thành tập hợp old = set(clean_codes(existing)) một lần trước vòng lặp để mỗi lần tra cứu còn O(1) trung bình; tổng thời gian cả hàm giảm xuống O(n + m) trung bình.

## 5. Số đo khi kích thước gấp đôi
- Với mã cũ O(n * m) khi m = n: kích thước tăng gấp đôi (5.000 -> 10.000 -> 20.000) thì thời gian chạy tăng khoảng 4 lần (2^2 = 4).
- Với mã mới O(n + m) trung bình: kích thước tăng gấp đôi thì thời gian chạy chỉ tăng khoảng 2 lần (tuyến tính).

## 6. Vì sao không sắp xếp
- Yêu cầu nghiệp vụ cần giữ đúng thứ tự xuất hiện lần đầu trong danh sách gốc (thứ tự hiển thị ưu đãi trên ứng dụng). Sắp xếp theo bảng chữ cái sẽ làm mất thứ tự ưu tiên ban đầu của phòng marketing (ví dụ đẩy XANH50 xuống sau GIAM20 và SANBAY).

## 7. Bộ nhớ phụ
- clean_codes: O(k) với k là số mã đầu vào (lưu set seen và list result).
- new_codes: O(n + m) với m là số mã cũ và n là số mã mới (lưu set old và list kết quả).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| clean_codes([]) | [] | [] |
| clean_codes(["", "   "]) | [] | [] |
| clean_codes(["giam20", " GIAM20 ", "Giam20"]) | [GIAM20] | [GIAM20] |
| new_codes(["giam20"], ["GIAM20", "XANH50"]) | [XANH50] | [XANH50] |
| new_codes(["A", "B"], ["a", " b "]) | [] | [] |