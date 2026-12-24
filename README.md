# Pháo Đài Thép

Game bắn xe tăng góc nhìn isometric 2.5D, chạy ngay trên trình duyệt. Bạn lái xe tăng hạ 20 xe địch mỗi màn và giữ cho lõi năng lượng không bị phá. Game có 36 màn.

**Chơi ngay:** https://mangocquy.github.io/phao-dai-thep/

## Chế độ chơi

### Classic (cổ điển)

- **1 người:** W A S D hoặc phím mũi tên để đi, Space hoặc Enter để bắn.
- **2 người cùng máy:** xe vàng dùng W A S D và Space, xe đỏ dùng phím mũi tên và Enter.
- **2 người qua mạng:** một người chọn "Tạo phòng" rồi gửi mã 5 ký tự cho người kia. Người kia nhập mã và bấm "Vào phòng".

### Online

Chọn một trong ba chế độ, rồi bấm "Chơi với bot" hoặc "Tạo phòng". Phòng vừa tạo hiện trong mục "Phòng đang mở" của mọi người đang mở game, họ chỉ cần bấm "Vào". Người tạo phòng có thể đặt mật khẩu, khi đó người vào phải nhập mật khẩu. Vẫn có thể vào bằng mã phòng 5 ký tự.

Danh sách phòng không cần máy chủ riêng: trang game mở đầu tiên giữ danh sách, các trang khác gửi phòng của mình lên đó. Trang đó đóng thì một trang khác tự nhận việc giữ danh sách. Ở cả ba chế độ, bạn chỉ thấy xe đối phương trong vòng 7 ô quanh xe mình.

- **Tự do:** bản đồ to gấp khoảng 10 lần, 30 xe bắn nhau tự do trong trận 6 phút. Mỗi người vào thì một bot rời đi, luôn đủ 30 xe.
- **5V5 Arcade:** Đội Vàng đấu Đội Đỏ, mỗi đội 5 xe, mỗi xe 5 mạng, trận 5 phút. Đội nào bị hạ hết xe thì thua. Hết giờ, đội còn nhiều mạng hơn thắng, bằng nhau thì hòa. Đồng đội nhìn thấy gì thì cả đội cùng thấy.
- **League:** luật như 5V5, chơi một chuỗi 3, 5 hoặc 7 trận do người tạo phòng chọn. Đội thắng quá nửa số trận là vô địch.

Hai máy nối thẳng với nhau qua WebRTC (thư viện PeerJS), không cần máy chủ riêng. Máy người tạo phòng chạy cả trận, nên mạng của máy đó cần ổn định.

Phím khác: V đổi góc nhìn, P tạm dừng, M tắt tiếng. Nút "Toàn màn hình" ở góc trên giúp khung chơi to hơn.

Classic có 36 màn. Qua màn nào thì lần sau được chọn bắt đầu từ màn đó (ô "Bắt đầu từ" trong thẻ Classic).

Nhạc nền: nhạc nhẹ tự phát khi chơi, bật tắt bằng nút Nhạc ở góc trên hoặc phím N.

Độ khó Classic: chọn Normal hoặc Hard trước khi chơi. Ở mức Hard, xe địch cũng ăn được vật phẩm: sao làm xe địch lên cấp, mũ cho xe địch khiên, đồng hồ đóng băng xe của bạn, xẻng làm mất tường quanh lõi 12 giây, bom bắn trúng tất cả xe của bạn, xe tăng cho địch thêm một xe.

Lựu đạn: phím G hoặc L (xe đỏ dùng phím chấm), chuột phải, nút B hoặc Y trên tay cầm, hoặc nút LỰU ĐẠN trên điện thoại. Lựu đạn bay qua tường và bê tông, rơi cách xe 4 ô rồi nổ, phá tường gạch quanh đó nhưng không phá bê tông.

Tay cầm Xbox 360: phím chữ thập hoặc cần trái để đi. Giữ X bắn liên tục, A mỗi lần bấm bắn một viên. Giữ Y ném lựu đạn liên tục, B mỗi lần bấm ném một quả. Start để vào game, qua màn và tạm dừng. Back mở bảng đổi tay cầm sang Người 1 hoặc Người 2. Gạt cần phải để đổi góc nhìn.

Chuột: bấm nút "Chuột" ở góc trên hoặc trong menu trận để bật. Xe tự chạy tới chỗ con trỏ, đi thẳng rồi rẽ, và tìm đường vòng nếu bị tường chắn. Bấm chuột trái để bắn.

Toàn bộ game nằm trong một file `index.html`, đã được nén và làm rối mã. Bản quyền thuộc tác giả, xem file `LICENSE`.
