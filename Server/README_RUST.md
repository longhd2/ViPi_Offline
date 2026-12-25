# ViPi Server 3.1.1 (Rust)

**Trợ lý giọng nói tiếng Việt — Siêu nhẹ, phản hồi nhanh, thông minh và gần gũi với gia đình Việt.**

ViPi Server Rust là máy chủ trợ lý giọng nói được tối ưu toàn diện về tốc độ phản hồi, bộ nhớ và khả năng vận hành trên thiết bị cấu hình thấp.

Bản phát hành cộng đồng cung cấp **binary đã biên dịch sẵn**, không yêu cầu cài Rust, Cargo hoặc tự biên dịch mã nguồn.

---

## Thông số nổi bật

| Thông số | Kết quả |
|---|---:|
| Dung lượng binary ARM64 | ~11 MB |
| RAM nền trên TX3 | ~13,9 MB |
| Rust unit tests | 418/418 PASS |
| Bộ kiểm thử Client C++17 | 6/6 PASS |
| Cảnh báo biên dịch | 0 |
| Giảm dung lượng upload STT | 72,8% |
| Disk TTS Cache hit | 0 ms theo log đo |
| Giao thức kết nối | WebSocket v3 |
| Giao diện quản trị | Web Admin V4 |

*Số liệu theo kết quả kiểm thử của nhóm phát triển. Hiệu năng thực tế phụ thuộc thiết bị, mạng và dịch vụ được sử dụng.*

## Tính năng nổi bật

### Hiệu năng và âm thanh

- Streaming LLM và TTS theo từng câu.
- FLAC Fixed Predictor tự triển khai theo RFC 9639, kiểm chứng giải mã bit-exact bằng FFmpeg.
- Disk TTS Cache cho Zalo và Viettel.
- Clause Cache cho những câu xác nhận thường xuyên (không tốn thêm lượt API synth).
- Adaptive VAD, tự động điều chỉnh theo môi trường.
- Circuit Breaker và chuyển đổi nhà cung cấp TTS dự phòng.
- Hỗ trợ ngắt lời và tối ưu độ trễ phản hồi.
- Nhật ký `ViPi TURN` theo dõi chi tiết từng công đoạn.

### Nhà thông minh

- Điều khiển thiết bị Home Assistant bằng tiếng Việt (gồm cả `media_player` cho Tivi).
- Tự hiểu ngữ cảnh theo phòng (Room-aware).
- Hẹn giờ bật, tắt thiết bị (*"tắt tivi sau 30 phút"*, *"cho xem tivi 30 phút nữa"*).
- Chế độ đi ngủ, xem phim, đi vắng.
- Tự động hóa định kỳ bằng giọng nói (*"mỗi tối 22 giờ tắt đèn và tivi"*).
- Hỗ trợ MCP và LLM Tool Calling.

### Family Hub — Trợ lý gia đình Việt

- Danh sách mua sắm và việc cần làm.
- Lịch âm, ngày giỗ và sự kiện gia đình.
- Nhắc lịch uống thuốc.
- Hẹn giờ nấu ăn theo tên & quy đổi đơn vị nấu ăn.
- Hộp thư gia đình và ghi chú giọng nói.
- Lịch học, từ vựng tiếng Anh và bảng cửu chương cho bé.
- Theo dõi thói quen hằng ngày & streak.
- Danh sách nhạc yêu thích & bỏ qua bài thông minh (`MusicSkipTracker`).
- Tiện ích tính tiền điện EVN 6 bậc, tra biển số 63 tỉnh, Can Chi / Ngũ Hành nạp âm / tuổi âm dương.
- Từ điển sửa lỗi nghe STT động (`stt_aliases.json`).

Truy cập Family Hub tại:

```text
http://IP_SERVER:8190/family
```

### Tối ưu Client ESP32-S3

- Giữ lại 4 chunk âm thanh cuối (~128 ms) sau âm báo đánh thức.
- File âm báo đánh thức rút ngắn `wake_word_triggered_120ms.wav` (120 ms vs 948 ms gốc).
- `vipi_apply_fade_pcm16` Q15 giảm tiếng click/bụp loa MAX98357A.
- `ViPiEchoGate` ≤ 24 byte RAM, không cấp phát heap.
- Giao diện Web Client V4 đồng bộ màu teal/cyan với Server.
- 6/6 bộ kiểm thử C++17 pass với `-Wall -Wextra -Werror`.

## Nền tảng hỗ trợ

- TV Box TX3, TX3 Mini chạy Debian hoặc Armbian ARM64.
- Raspberry Pi chạy Linux 64-bit.
- Lenovo TinyPC, Intel NUC.
- Máy tính Intel/AMD chạy Linux 64-bit.

Kiểm tra kiến trúc thiết bị:

```bash
uname -m
```

| Kết quả | Gói cài đặt |
|---|---|
| `aarch64` | `vipi-server-rust-3.1.1-linux-arm64.tar.gz` |
| `x86_64` | `vipi-server-rust-3.1.1-linux-amd64.tar.gz` |

## Tải xuống

Tải bản phát hành tại: [ViPi Server Rust 3.1.1](https://github.com/longhd2/ViPi_Offline/releases/tag/server-rust-3.1.1).

- `vipi-server-rust-3.1.1-linux-arm64.tar.gz`
- `vipi-server-rust-3.1.1-linux-amd64.tar.gz`
- `SHA256SUMS`

Kiểm tra tính toàn vẹn:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## Cài đặt nhanh

### Bước 1: Cài thư viện hệ thống

```bash
sudo apt update
sudo apt install -y libopus0 ffmpeg ca-certificates curl
```

### Bước 2: Giải nén

Ví dụ bản ARM64:

```bash
mkdir -p ~/ViPi_Rust
tar -xzf vipi-server-rust-3.1.1-linux-arm64.tar.gz -C ~/ViPi_Rust
cd ~/ViPi_Rust
```

### Bước 3: Cấu hình và chạy

Chuẩn bị `config.yaml` (copy từ cấu hình ViPi hiện có hoặc tạo mới), sau đó chạy:

```bash
chmod +x vipi-server
chmod 600 config.yaml
mkdir -p data

export VIPI_CONFIG_PATH="$PWD/config.yaml"
export VIPI_WEB_DIR="$PWD/web"
export VIPI_DATA_DIR="$PWD/data"

./vipi-server
```

## Các cổng mặc định

| Cổng | Chức năng |
|---:|---|
| 3103 | WebSocket kết nối loa |
| 8188 | Media Proxy |
| 8190 | Web Admin V4 và Family Hub (`/family`) |
| 8191 | API Server |

## Tự động khởi động cùng hệ thống (`systemd`)

```bash
sudo nano /etc/systemd/system/vipi-server-rust.service
```

```ini
[Unit]
Description=ViPi Server Rust
After=network-online.target

[Service]
User=pi
WorkingDirectory=/home/pi/ViPi_Rust
Environment=VIPI_CONFIG_PATH=/home/pi/ViPi_Rust/config.yaml
Environment=VIPI_WEB_DIR=/home/pi/ViPi_Rust/web
Environment=VIPI_DATA_DIR=/home/pi/ViPi_Rust/data
ExecStart=/home/pi/ViPi_Rust/vipi-server
Restart=always
RestartSec=3
UMask=0077

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vipi-server-rust
journalctl -u vipi-server-rust -f
```

## Tài liệu sử dụng

Xem [Hướng dẫn sử dụng & Danh mục toàn bộ Skills](./USER_GUIDE_SKILLS.md).

## Bảo mật và bản quyền

- Không công khai `config.yaml`, `secrets.yaml`, API key và token.
- Đổi mật khẩu quản trị mặc định và không mở trực tiếp cổng quản trị ra Internet.
- Sao lưu cấu hình, dữ liệu và binary trước khi nâng cấp.
- Bản phát hành công khai cung cấp binary đã biên dịch sẵn.

---

**ViPi — Nhẹ hơn · Nhanh hơn · Thông minh hơn · Gần gũi hơn với gia đình Việt.**
