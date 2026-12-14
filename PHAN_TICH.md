PHÂN TÍCH VÀ THIẾT KẾ: QUAY LẠI, TIẾN TỚI VNEXPRESS


1. Input và Output của từng chức năng

Chức năng 1: Xem bài đang đọc
- Đầu vào: không có.
- Hợp lệ: in Đang đọc: MÃ_BÀI (mặc định ban đầu là A100).

Chức năng 2: Mở bài
- Đầu vào: mã bài (chuỗi gồm chữ A và 3 chữ số, không phân biệt hoa thường hay khoảng trắng hai đầu).
- Hợp lệ: đẩy bài đang đọc vào back, xóa sạch forward, cập nhật current và in Đang đọc: MÃ_BÀI.
- Bẫy nhập sai:
  + Mã sai định dạng: in Lỗi: Mã bài phải có dạng A và 3 chữ số.
  + Mở lại đúng bài đang đọc: in Lỗi: Bạn đang đọc bài MÃ_BÀI.
  + Mở bài mới sau khi đã quay lại: toàn bộ danh sách tiến tới (forward) bị xóa sạch.
  + Khi back đã đủ 5 bài: bài cũ nhất tự rơi ra khỏi back, bài vừa đọc luôn được giữ ở cuối back.

Chức năng 3: Quay lại
- Đầu vào: không có.
- Hợp lệ: đẩy current lên đỉnh forward, lấy bài gần nhất ở cuối back làm current mới, in Đang đọc: MÃ_BÀI.
- Bẫy: back rỗng thì in Lỗi: Không có bài để quay lại.

Chức năng 4: Tiến tới
- Đầu vào: không có.
- Hợp lệ: đẩy current vào cuối back, lấy bài trên đỉnh forward làm current mới, in Đang đọc: MÃ_BÀI.
- Bẫy: forward rỗng thì in Lỗi: Không có bài để tiến tới.

Chức năng 5: Xem lịch sử (menu phụ)
- Đầu vào: chọn 1 (Quay lại) hoặc 2 (Tiến tới).
- Hợp lệ: in các mã cách nhau bởi dấu phẩy theo thứ tự bài sẽ tới trước đứng trước; nếu không có thì in (trống). Việc xem không làm thay đổi back và forward.
- Bẫy chọn sai menu phụ: nhập khác 1, 2 thì in Lựa chọn không hợp lệ.

Chức năng 6: Thoát và chọn sai menu chính
- Chọn 6: in Cảm ơn bạn đã đọc VnExpress! và thoát.
- Nhập khác 1 đến 6: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.


2. Luồng chương trình

Bước 1: Khởi tạo reader = Reader() với current = A100, back = deque(maxlen=5), forward = [].

Bước 2: Lặp vô hạn in menu chính và đọc lựa chọn 1 đến 6.

Bước 3: Rẽ nhánh theo lựa chọn:
- Chọn 1: in reader.current.
- Chọn 2: đọc mã bài, gọi visit(reader, text) trong try/except ValueError.
- Chọn 3: gọi go_back(reader) trong try/except ValueError.
- Chọn 4: gọi go_forward(reader) trong try/except ValueError.
- Chọn 5: hiện menu phụ, gọi history(reader, "back") hoặc history(reader, "forward") (lấy bản đảo ngược để bài sẽ tới trước đứng đầu, không sửa dữ liệu gốc).
- Chọn 6: in lời cảm ơn và thoát vòng lặp.


3. Trạng thái current, back, forward sau từng thao tác (ví dụ màn hình mẫu và mở rộng)

Ban đầu:
- current: A100 | back (cũ đến mới): [] | forward (đáy đến đỉnh): []

Thao tác 1: Quay lại (khi back rỗng)
- Kết quả: Lỗi: Không có bài để quay lại
- current: A100 | back: [] | forward: []

Thao tác 2: Mở bài a201
- Kết quả: Đang đọc: A201
- current: A201 | back: [A100] | forward: []

Thao tác 3: Mở bài A202
- Kết quả: Đang đọc: A202
- current: A202 | back: [A100, A201] | forward: []

Thao tác 4: Mở bài A202 (trùng bài đang đọc)
- Kết quả: Lỗi: Bạn đang đọc bài A202
- current: A202 | back: [A100, A201] | forward: []

Thao tác 5: Quay lại
- Kết quả: Đang đọc: A201
- current: A201 | back: [A100] | forward: [A202]

Thao tác 6: Quay lại
- Kết quả: Đang đọc: A100
- current: A100 | back: [] | forward: [A202, A201]

Thao tác 7: Tiến tới
- Kết quả: Đang đọc: A201
- current: A201 | back: [A100] | forward: [A202]

Thao tác 8: Mở bài A305 (sau khi quay lại)
- Kết quả: Đang đọc: A305
- current: A305 | back: [A100, A201] | forward: [] (forward bị xóa sạch)


4. deque(maxlen=5) và Big-O

Vì sao xóa phần tử đầu list mỗi lần đầy là chậm và dễ sai?
- Chậm: xóa phần tử đầu của list (pop(0)) tốn O(n) vì phải kéo dịch toàn bộ các phần tử còn lại sang trái 1 ô.
- Dễ sai: nếu lập trình viên tự cắt sai đầu (như pop() ở cuối hoặc kiểm tra sai điều kiện độ dài trước/sau khi thêm) sẽ xóa nhầm bài vừa đọc thay vì bài cũ nhất.

deque(maxlen=5) làm gì khi append lúc đã đủ?
- Khi back đã đủ 5 phần tử và gọi append(x) ở bên phải, deque tự động đẩy bỏ phần tử cũ nhất ở đầu bên trái trong O(1), rồi đặt bài mới x vào bên phải. Nhờ vậy bài vừa đọc luôn nằm ở cuối back.

Chi phí Big-O các thao tác:
- visit: O(1) (append vào deque có maxlen cố định và clear forward là O(k) với k tối đa bằng số bài đã back; thao tác thêm vào back là O(1)).
- go_back: O(1) (pop ở cuối deque và append vào cuối list).
- go_forward: O(1) (pop ở cuối list và append vào cuối deque).
- history: O(k) với k là số phần tử trong back (tối đa 5, tức O(1)) hoặc trong forward (không làm thay đổi cấu trúc gốc).
