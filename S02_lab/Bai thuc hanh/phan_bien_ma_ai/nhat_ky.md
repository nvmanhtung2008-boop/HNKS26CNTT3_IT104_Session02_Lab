# Nhật ký giữ - sửa - loại bỏ: trang Trạm sạc để bàn Tổ Ong H6

Họ tên: Nguyễn Văn Mạnh Tùng
Lớp: HN-KS26-CNTT3

Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm, bề rộng ở chế độ thiết bị, điều thấy ở thẻ Elements.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Script: mục "Phần tử gốc html có lang" đạt; trình kiểm không báo gì về dòng 2 |
| <img src="images/tram-sac.png" ... width="560" height="420"> (dòng 10) | Sửa | Ảnh có kích thước cố định 560 px lớn hơn khung màn hình di động 390 px, gây tràn ngang | Chế độ thiết bị 390 px: xuất hiện thanh cuộn ngang, chiều rộng trang bị kéo giãn lên 560 px |
| <p>Mở hộp, bạn sẽ thấy: <ul>...</ul> </p> (dòng 19–25)| Sửa | Thẻ danh sách <ul> không được phép lồng bên trong thẻ đoạn văn <p> theo chuẩn HTML5 | Trình kiểm W3C: báo lỗi Element ul not allowed as child of element p in this context|
| <h4>Cổng sạc</h4> và <h4>Kích thước và khối lượng</h4> (dòng 27, 56) | Sửa | Nhảy cóc cấp độ tiêu đề từ <h2> xuống <h4>, làm gián đoạn cấu trúc phân cấp cho trình đọc màn hình | Script: cảnh báo lỗi thứ tự tiêu đề ("Heading levels should only increase by one"); Thẻ Elements: cây DOM hiển thị <h2> (dòng 26) nối tiếp trực tiếp bởi <h4> (dòng 27) |
| <a href="..." target="_blank" rel="noopener">Mở trang đặt mua</a> (dòng 65) | Giữ | Khai báo đầy đủ rel="noopener" đi kèm target="_blank", đảm bảo an toàn bảo mật khi mở tab mới | Script: mục kiểm tra bảo mật liên kết ngoài đạt; trình kiểm W3C không báo lỗi về dòng 65 |

## Công cụ nào thấy vấn đề nào

| Vấn đề | Script | Trình kiểm W3C | Chế độ thiết bị 390 px | Thẻ Elements |
|---|---|---|---|---|
| ... | thấy hoặc không | thấy hoặc không | thấy hoặc không | thấy hoặc không |
|

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Kiểm tra lỗi cú pháp HTML, khả năng truy cập (accessibility) và lỗi hiển thị trên màn hình di động 390 px cho đoạn mã trang giới thiệu sản phẩm "Trạm sạc Tổ Ong H6".
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ phát hiện lỗi lồng <ul> trong <p>: kiểm chứng bằng cách dán mã vào W3C Markup Validation Service (báo lỗi đỏ ở dòng 20) và mở tab Elements trên DevTools thấy trình duyệt tự động đóng thẻ <p> sớm.
- Đề xuất tôi loại, và vì sao: Loại đề xuất đổi thẻ <b> ở dòng 64 thành <span> có CSS: vì theo chuẩn HTML5, thẻ <b> hoàn toàn hợp lệ để làm nổi bật từ khóa/mã sản phẩm mà không làm thay đổi ngữ nghĩa câu.