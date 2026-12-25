# ViPi Server 3.1.1 (Rust) — Hướng dẫn sử dụng & Danh mục Skills

**Trợ lý giọng nói thông minh, gần gũi với mọi thành viên trong gia đình Việt.**

ViPi giúp bạn điều khiển nhà thông minh, nghe nhạc, chăm sóc gia đình, hỗ trợ học tập và giải quyết các công việc hằng ngày bằng giọng nói tiếng Việt tự nhiên.

Hãy gọi từ đánh thức đã cấu hình trên loa, sau đó nói yêu cầu như đang trò chuyện với một người thân. Một số kỹ năng cần bật dịch vụ tương ứng trong Web Admin.

---

## 1. Nhà thông minh — Home Assistant

### Điều khiển thiết bị

| Kỹ năng | Câu nói mẫu |
|---|---|
| Điều khiển đèn | "Bật đèn phòng khách" |
| Điều khiển tivi | "Tắt tivi" |
| Điều khiển quạt | "Bật quạt phòng ngủ" |
| Điều khiển máy lạnh | "Tắt máy lạnh" |
| Điều khiển theo phòng | "Tắt đèn" |
| Điều khiển nhiều thiết bị | "Tắt đèn và quạt phòng khách" |

**Room-aware:** ViPi có thể xác định thiết bị theo tên phòng được gán cho loa. Khi đang ở phòng ngủ, bạn chỉ cần nói "tắt đèn" nếu cấu hình phòng và thiết bị phù hợp.

### Hẹn giờ điều khiển thiết bị

| Câu nói mẫu | Hành động |
|---|---|
| "Tắt tivi sau 30 phút" | Hẹn tắt tivi |
| "Cho xem tivi 30 phút nữa" | Hẹn tắt tivi sau 30 phút |
| "15 phút nữa bật quạt phòng ngủ" | Hẹn bật quạt |
| "Hẹn 10 phút nữa tắt đèn phòng khách" | Hẹn tắt đèn |
| "Sau 1 tiếng rưỡi tắt máy lạnh" | Hẹn tắt máy lạnh sau 90 phút |

### Ngữ cảnh thông minh — Smart Scenes

| Câu nói mẫu | Ngữ cảnh |
|---|---|
| "Chế độ đi ngủ" | Tắt đèn phòng khách, tivi và bật đèn ngủ |
| "Chế độ xem phim" | Bật tivi, điều chỉnh hệ thống đèn |
| "Tôi ra khỏi nhà" | Tắt các thiết bị được cấu hình trong cảnh đi vắng |
| "Ra ngoài đây" | Kích hoạt chế độ đi vắng |

### Tự động hóa định kỳ — Voice Automations

| Câu nói mẫu | Hành động |
|---|---|
| "Mỗi tối 22 giờ tắt đèn và tivi" | Tạo lịch tự động hằng ngày |
| "Hằng ngày 6 giờ 30 đọc bản tin sáng" | Tạo lịch đọc bản tin |
| "Mỗi sáng 7 giờ bật quạt" | Tạo lịch bật quạt |
| "Mỗi thứ hai 8 giờ nhắc họp" | Tạo lịch theo thứ |
| "Xem lịch tự động" | Đọc danh sách lịch |
| "Tắt lịch tự động số 1" | Tạm vô hiệu hóa lịch |
| "Bật lịch tự động số 1" | Kích hoạt lại lịch |
| "Xóa lịch tự động số 1" | Xóa lịch đã chọn |

### LLM Tool-Calling và MCP

ViPi có thể sử dụng công cụ được cấp quyền để thực hiện yêu cầu tự nhiên, truy vấn dữ liệu và kết nối các dịch vụ mở rộng.

- "Giúp tôi tắt tivi phòng khách sau 20 phút."
- "Hẹn giờ nghỉ giải lao 15 phút."
- "Kiểm tra thông tin từ dịch vụ gia đình đã kết nối."

*Yêu cầu: Cấu hình Home Assistant, tên thiết bị, phòng, LLM và MCP tương ứng.*

---

## 2. Giải trí — Nhạc, Radio, Podcast và kể chuyện

### Tìm kiếm và phát nhạc

| Kỹ năng | Câu nói mẫu |
|---|---|
| Tìm bài hát | "Mở bài Nàng thơ" |
| Tìm theo ca sĩ | "Mở nhạc Mỹ Tâm" |
| Tìm theo thể loại | "Mở nhạc trữ tình" |
| YouTube | "Mở nhạc thiếu nhi trên YouTube" |
| NhacCuaTui | "Mở nhạc trên Nhạc Của Tui" |
| Zing MP3 | "Mở nhạc trẻ trên Zing MP3" |
| Nhạc thư giãn | "Mở nhạc nhẹ không lời" |

### Nhạc yêu thích và chuyển bài thông minh

| Kỹ năng | Câu nói mẫu |
|---|---|
| Lưu bài yêu thích | "Thích bài này" |
| Phát nhạc yêu thích | "Mở nhạc yêu thích" |
| Xem danh sách | "Danh sách nhạc yêu thích" |
| Bỏ yêu thích | "Xóa bài này khỏi yêu thích" |
| Đổi bài | "Đổi bài khác" |
| Chuyển bài tiếp theo | "Bài tiếp theo" |
| Bỏ qua bài hiện tại | "Bỏ qua bài này" |

ViPi ghi nhận những bài đã bỏ qua theo từng loa (TTL 2 giờ) để hạn chế phát lại.

### Kể chuyện và chế độ ngủ

- "Kể chuyện Tấm Cám."
- "Kể chuyện Sọ Dừa."
- "Mở truyện cổ tích cho bé."
- "Kể chuyện Tấm Cám rồi 20 phút nữa tắt loa."
- "Mở nhạc nhẹ 30 phút rồi ngủ."
- "Chế độ ngủ cho bé 15 phút."

### Radio và Podcast

- "Mở đài VOV1."
- "Mở đài VOV giao thông."
- "Mở podcast công nghệ."

### Điều khiển phát

| Kỹ năng | Câu nói mẫu |
|---|---|
| Tăng âm lượng | "Tăng âm lượng lên" |
| Giảm âm lượng | "Giảm âm lượng xuống" |
| Tạm dừng | "Tạm dừng nhạc" |
| Tiếp tục | "Tiếp tục phát" |
| Dừng | "Dừng phát nhạc" |

---

## 3. Trợ lý gia đình và sức khỏe

### Nhắc lịch uống thuốc

| Kỹ năng | Câu nói mẫu |
|---|---|
| Thêm lịch | "Nhắc bố uống thuốc huyết áp lúc 7 giờ sáng mỗi ngày" |
| Nhắc theo người | "Nhắc mẹ uống vitamin lúc 8 giờ 30 tối" |
| Xác nhận đã uống | "Bố uống thuốc rồi" |
| Kiểm tra trạng thái | "Hôm nay bố đã uống thuốc chưa" |
| Xem lịch | "Danh sách lịch uống thuốc" |
| Xóa lịch | "Xóa lịch uống thuốc của bố" |

### Hẹn giờ bếp thông minh & quy đổi nấu ăn

- "Hẹn giờ luộc trứng 6 phút."
- "Hẹn giờ hầm xương 45 phút."
- "Còn bao lâu xong hầm xương."
- "Hủy hẹn giờ luộc trứng."
- "Danh sách hẹn giờ bếp."
- "3 lạng bao nhiêu gam."
- "Đổi 2 muỗng canh sang ml."
- "1 chén cơm bao nhiêu gam."

### Danh sách mua sắm

- "Nhớ mua nước mắm với hành lá nha."
- "Thêm trứng gà vào danh sách mua."
- "Cần mua những gì."
- "Mua sữa rồi."
- "Bỏ cà chua khỏi danh sách."
- "Xóa hết đồ đã mua."

### Hộp thư gia đình

- "Nhắn cho vợ tối nay anh về muộn."
- "Để lại lời nhắn cho con nhớ khóa cổng."
- "Có tin nhắn nào không."
- "Đọc tin nhắn cho vợ."
- "Xóa tin nhắn cho vợ."

### Theo dõi thói quen & chuỗi ngày (streak)

- "Tôi vừa uống nước."
- "Ghi nhận tập thể dục."
- "Đánh dấu đọc sách."
- "Hôm nay tôi đã làm gì."
- "Thống kê thói quen."
- "Xóa thói quen đọc sách."

### Sổ ghi chú giọng nói

- "Ghi chú đóng tiền điện."
- "Lưu ghi chú cuối tuần sửa xe."
- "Đọc ghi chú."
- "Tìm ghi chú điện."
- "Xóa ghi chú sửa xe."

---

## 4. Học tập và giải trí cho bé

| Kỹ năng | Câu nói mẫu |
|---|---|
| Luyện bảng cửu chương | "Đố bảng cửu chương 7" |
| Kiểm tra phép nhân | "Kiểm tra bảng cửu chương" |
| Học tiếng Anh | "Học từ vựng tiếng Anh" |
| Đố từ vựng | "Đố từ tiếng Anh" |
| Thêm lịch học | "Thêm lịch học toán thứ hai 19:00" |
| Kiểm tra lịch học | "Hôm nay bé có lịch học gì" |
| Xóa lịch học | "Xóa lịch học toán" |
| Câu đố vui | "Đố vui cho bé" |
| Tung đồng xu | "Tung đồng xu" |
| Xúc xắc | "Tung xúc xắc" |

---

## 5. Tiện ích Việt Nam hằng ngày

### Bản tin và lịch gia đình

| Kỹ năng | Câu nói mẫu |
|---|---|
| Bản tin buổi sáng | "Chào buổi sáng" |
| Lịch âm | "Hôm nay ngày mấy âm lịch" |
| Sự kiện gia đình | "Thêm giỗ ông nội 15 tháng 7" |
| Xem ngày giỗ | "Sắp tới có ngày giỗ nào không" |
| Rằm và mùng một | "Khi nào đến ngày rằm" |

### Thời tiết thực dụng

- "Thời tiết hôm nay thế nào."
- "Chiều nay có mưa không."
- "Ngày mai trời có lạnh không."
- "Hôm nay có nên phơi đồ không."
- "Chất lượng không khí hôm nay thế nào."

### Tính toán và tra cứu Việt Nam

| Kỹ năng | Câu nói mẫu |
|---|---|
| Tính tiền điện sinh hoạt | "Tính tiền điện 350 số" |
| Tra biển số xe | "Biển số 29 ở đâu" |
| Tra tỉnh theo biển số | "Biển 36 là tỉnh nào" |
| Tra tuổi Can Chi | "Sinh năm 1990 tuổi gì" |
| Tra Ngũ Hành nạp âm | "Sinh năm 1995 mệnh gì" |
| Tra con giáp | "Năm 2026 là năm con gì" |
| Tính tuổi | "Sinh năm 1992 năm nay bao nhiêu tuổi" |
| Máy tính nhanh | "125 nhân 48 bằng bao nhiêu" |
| Chuyển đổi đơn vị | "5 kilomet bằng bao nhiêu mét" |

*Tiền điện tính theo biểu giá ước tính kèm VAT 8%. Danh mục biển số theo 63 tỉnh, thành trước sắp xếp.*

### Thông tin trực tuyến

| Kỹ năng | Câu nói mẫu |
|---|---|
| Giá vàng | "Giá vàng hôm nay bao nhiêu" |
| Tỷ giá | "Một đô la bằng bao nhiêu tiền Việt" |
| Tin tức RSS | "Đọc tin tức mới nhất hôm nay" |
| Wikipedia tiếng Việt | "Giới thiệu về Hội An" |
| Kiến thức tổng hợp | "Tại sao trời có mưa" |

---

## 6. Cá nhân hóa và hệ thống

### Trợ lý gần gũi

- "Gọi tôi là Lan."
- "Nhớ tên tôi là Bình."
- "Tôi tên là gì."
- "Quên tên tôi đi."
- "Xin chào." *(tự đổi lời chào theo sáng, trưa, chiều/tối, khuya)*

### Từ điển sửa lỗi nghe STT

- "Sửa lỗi nghe Vi Bi thành ViPi."
- "Sửa lỗi nghe khong mong dang ho doi thành không môn đăng hộ đối."
- "Xem danh sách sửa lỗi nghe."
- "Xóa sửa lỗi nghe Vi Bi."

### Gọi nội bộ Intercom & Phát thanh

- "Gọi loa phòng khách" / "Gọi phòng ngủ"
- "Nhận cuộc gọi" / "Từ chối cuộc gọi" / "Gác máy"
- "Thông báo cả nhà ăn cơm"

### Kiểm tra hiệu năng

- "Kiểm tra tốc độ loa."
- "Báo cáo hiệu năng hệ thống."

---

## 7. Web Admin V4 và Family Hub

Truy cập Web Admin tại `http://IP_SERVER:8190`:

| Trang | Chức năng |
|---|---|
| `/` | Tổng quan hệ thống |
| `/clients` | Quản lý loa, phòng và trạng thái kết nối |
| `/reminders` | Quản lý hẹn giờ và nhắc việc |
| `/family` | Family Hub — quản lý mua sắm, ngày giỗ, uống thuốc, hộp thư, thói quen, ghi chú, nhạc yêu thích, sửa lỗi STT & biểu đồ P50/P95 |
| `/logs` | Nhật ký & bảng phân tích độ trễ `ViPi TURN` |
| `/config` | Cấu hình STT, TTS, LLM, VAD, Home Assistant và dịch vụ |
| `/console` | Kiểm thử câu lệnh trực tiếp |

Xem hướng dẫn cài đặt tại [README](./README.md).

---

**ViPi — Hiểu tiếng Việt, đồng hành cùng gia đình Việt.**
