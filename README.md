# CaCo — Hệ điều hành phụ trợ cho AI cục bộ trên thiết bị biên (ARM64 / Linux)

**CaCo** kết hợp thiết kế hệ điều hành cô lập mặc định cho Local AI (`caco.md`) với gói chạy thực tế trên điện thoại Android / Linux `aarch64` (không cần root, không cần mở khoá bootloader), chạy trên động cơ suy luận Rust thuần [`ngocchau-ai/Cautreo`](https://github.com/ngocchau-ai/Cautreo).

## Thành phần trong repo

| Tệp | Nội dung |
|---|---|
| `caco.md` | Đặc tả kiến trúc CaCo v2.0 (Clean-room Architecture, cô lập mặc định, telemetry một chiều `CU-IPC`, CoW theo phiên) |
| `HUONG_DAN.md` | Hướng dẫn từng bước cài `CaCo` lên điện thoại Snapdragon 855 (RAM 6 GB) qua Termux |
| `TODOS.md` | Danh sách đầu việc và các giới hạn kỹ thuật cần xử lý |
| `caco-phone-0.1-aarch64.tar.bin` | Gói cài đặt tĩnh `aarch64` v0.1 (`1.18 MB`, SHA-256: `038adaf202ce7974ab7c0bba1877ec94e5818b781557f019bc78c78f84ade92a`) |

## Hai chế độ triển khai trên thiết bị ARM64

### 1. Qua Termux (dễ cài, có trang điều khiển `:8090`)
Xem hướng dẫn đầy đủ tại [`HUONG_DAN.md`](./HUONG_DAN.md).

> **Lưu ý hiệu năng Android:** Khi chạy tải nặng, đảm bảo `Termux` ở trạng thái `top-app` và cấp quyền chạy nền (`RUN_IN_BACKGROUND` / `RUN_ANY_IN_BACKGROUND`) để Android không ép tiến trình xuống `cpuset:/background` (`0-3`).

### 2. Chạy thẳng phần cứng không qua Termux (`/data/local/tmp/caco/`)
Vì `cautreo-desktop` là binary tĩnh `aarch64-unknown-linux-musl` (0 phụ thuộc Termux/Bionic), có thể chạy trực tiếp dưới `adb shell` (`cpuset:/` mở sẵn toàn bộ `0-7` nhân, không bao giờ bị đẩy xuống `/background`):

```sh
/data/local/tmp/caco/cautreo-desktop \
  --bind 0.0.0.0 --port 8089 --no-open \
  --token-file /data/local/tmp/caco/api_token \
  --ram-limit 3.0G \
  --models-dir /data/local/tmp/caco/models \
  --model /data/local/tmp/caco/models/Qwen4-35B-A3B-12x.gguf
```

Hỗ trợ xác thực `Authorization: Bearer <token>`, `?token=<token>` (tự cấp `HttpOnly` cookie cho Web UI) và API tương thích OpenAI (`/v1/models`, `/v1/chat/completions` kèm `timings` tách riêng `prefill`/`decode`, cả non-stream lẫn SSE streaming).

## Kết quả đo thực tế trên Vivo iQOO Neo 855 (SD855, 6 GB RAM, UFS 2.1)

Chạy `Qwen4-35B-A3B-12x.gguf` (`9.28 GB`, nén `BEN`/`TRA` + bảng `BANG`, `ram_limit=3.0G`, `ema:64`, `reserve=384M`, `4` nhân lớn tính toán + `4` nhân nhỏ đọc trước UFS):
- Tốc độ sinh token (`decode`) bền vững: **`1.25 – 1.38 tok/s`** (trung bình `1.31 tok/s`, trung vị `1.30 tok/s`, `stdev = 0.046`)
- Thời gian nạp / chuyển nóng: **`0.29 – 0.48 s`**
- Bộ nhớ: `VmHWM ~3.08 GB` (`RssAnon ~164 MB`, `VmSwap: 0 kB`), `MemAvailable >= 3.12 GB`
- Nhiệt độ CPU tối đa: **`40.3 – 44.2°C`**

## Giấy phép

Phát hành theo mục tiêu nghiên cứu mã nguồn mở. Động cơ suy luận đi kèm: [`ngocchau-ai/Cautreo`](https://github.com/ngocchau-ai/Cautreo) (MIT OR Apache-2.0).
