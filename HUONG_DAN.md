# Cài CaCo lên điện thoại Vivo iQOO Neo (Snapdragon 855, RAM 6 GB)

CaCo chạy trong ứng dụng **Termux**, như một ứng dụng bình thường. Không cần root, không mở khoá bootloader, không đụng tới Android. Gỡ ra là máy như cũ.

Bạn sẽ có: một trang điều khiển mở trong trình duyệt của điện thoại, gồm các phím ảo (Chạy, Dừng, RAM, Pin, WiFi…), menu thiết lập, và mục tải model AI thẳng từ Hugging Face qua WiFi.

File cần có: `caco-phone-0.1-aarch64.tar.gz` (1,2 MB).
Mã kiểm tra SHA-256: `038adaf202ce7974ab7c0bba1877ec94e5818b781557f019bc78c78f84ade92a`

---

## 1. Cài Termux

1. Tải Termux từ **F-Droid** (f-droid.org, tìm "Termux") hoặc từ trang GitHub của Termux (mục Releases, chọn file `arm64-v8a`).
   Không dùng bản Termux cũ trên CH Play, bản đó thiếu cập nhật.
2. Cài file APK. Nếu máy hỏi "cho phép cài ứng dụng không rõ nguồn gốc", chọn Cho phép.
3. (Không bắt buộc, nên có) Cài thêm từ **cùng nguồn** với Termux:
   - **Termux:API**: để xem WiFi đang nối, quét WiFi, xem pin.
   - **Termux:Widget**: để có nút CaCo ngoài màn hình chính.

   Phải cùng nguồn (cùng F-Droid hoặc cùng GitHub), nếu lẫn nguồn các app sẽ không nói chuyện được với nhau.

## 2. Cập nhật Termux

Mở Termux, gõ rồi bấm Enter:

```
pkg update -y && pkg upgrade -y
```

Nếu nó hỏi `[Y/n]` hay hỏi giữ file cấu hình cũ, cứ bấm Enter (chọn mặc định). Chờ xong.

Nếu đã cài Termux:API ở bước 1, gõ thêm:

```
pkg install -y termux-api
```

## 3. Chép gói CaCo vào điện thoại

1. Chép file `caco-phone-0.1-aarch64.tar.gz` vào thư mục **Download** của điện thoại (qua cáp USB, Google Drive, Zalo… đều được).
2. Trong Termux, cho Termux đọc bộ nhớ máy:

```
termux-setup-storage
```

   Máy hỏi quyền truy cập tệp: chọn **Cho phép**.

## 4. Kiểm tra và cài

Gõ lần lượt:

```
cd ~
cp ~/storage/downloads/caco-phone-0.1-aarch64.tar.gz .
sha256sum caco-phone-0.1-aarch64.tar.gz
```

Dãy ký tự hiện ra phải **giống hệt** mã SHA-256 ở đầu trang. Nếu khác, file bị hỏng hoặc bị sửa: đừng cài, chép lại file.

Giống thì cài:

```
tar xzf caco-phone-0.1-aarch64.tar.gz
sh caco-phone-0.1/install.sh
```

Thấy dòng "Đã cài CaCo" là xong.

## 5. Mở bảng điều khiển

```
caco panel
```

Trình duyệt tự mở trang CaCo. Nếu không tự mở, chép địa chỉ `http://127.0.0.1:8090/?t=...` mà Termux in ra, dán vào trình duyệt.

Địa chỉ có mã riêng (`?t=...`) để ứng dụng khác trên máy không điều khiển được CaCo. Đừng gửi địa chỉ này cho ai.

Trang có 4 mục:

| Mục | Dùng để |
|---|---|
| **Phím** | 12 phím ảo: Chạy, Dừng, Khởi động lại, Trò chuyện, Trạng thái, RAM, Bộ nhớ, Tiến trình, Nhật ký, Thử mạng, Pin, WiFi. Ô "Thử cảm ứng" để xem màn hình nhận bao nhiêu ngón chạm. |
| **Thiết lập** | Giới hạn RAM, số luồng CPU, model khởi động, xoá model |
| **Tải model** | Tải model GGUF từ Hugging Face, có thanh tiến độ và nút dừng |
| **Mạng** | Xem WiFi đang nối, quét WiFi, mở trang cài WiFi của Android, thử mạng tới Hugging Face |

## 6. Nối WiFi

Android tự quản lý WiFi, ứng dụng thường (không root) không được tự nối WiFi. Cách làm:

1. Vào mục **Mạng**, bấm **Mở cài WiFi**: máy mở trang WiFi của Android, chọn mạng và nhập mật khẩu như bình thường.
   Nếu bấm mà không mở được, vào Cài đặt Android > Ứng dụng > Termux > bật **Hiển thị trên ứng dụng khác**, rồi thử lại. Hoặc tự mở Cài đặt > WiFi.
2. Quay lại trang CaCo, bấm **Thử tới HF**. Thấy `HTTP 200` là mạng tốt.
3. **WiFi đang nối** và **Quét WiFi** chỉ chạy khi đã cài app Termux:API và gói `termux-api` (bước 1 và 2). Quét WiFi còn cần bật Vị trí.

## 7. Tải model

Vào mục **Tải model**, bấm **Qwen3 1.7B**, đợi danh sách hiện ra, bấm **Tải** ở dòng `Qwen3-1.7B-Q4_K_M.gguf` (khoảng 1,1 GB). Nên dùng WiFi, đừng dùng 4G.

Mất mạng giữa chừng thì bấm Tải lại, nó tải tiếp chỗ đang dở chứ không tải lại từ đầu.

**Chọn model nào cho máy 6 GB?**

| Model | Dung lượng | Nên dùng khi |
|---|---|---|
| **Qwen3-1.7B Q4_K_M** (khuyên dùng) | 1,1 GB | Dùng hằng ngày. Đo trong máy ảo: CaCo chiếm 1,09 GB RAM, còn dư nhiều so với giới hạn 2,5 GB. Trả lời được tiếng Việt. |
| Qwen3-0.6B Q4_K_M | 0,4 GB | Thử cho nhanh, máy yếu pin. Trả lời kém hơn, hay sai kiến thức. |
| Qwen3-4B Q4_K_M | 2,5 GB | Thông minh hơn nhưng sát giới hạn RAM. Android dễ tắt Termux khi mở thêm app khác. Chỉ thử khi đóng hết app khác. |

Lý do chọn 1.7B: Android trên máy 6 GB thường tự dùng 2–3 GB, nên chỉ còn khoảng 3 GB cho CaCo. Model 1,1 GB để lại chỗ cho trình duyệt và hệ thống, nên máy không bị giật hay bị tắt app.

## 8. Chạy và trò chuyện

1. Mục **Thiết lập**: chọn model vừa tải ở ô "Model khi khởi động", bấm **Lưu**.
2. Mục **Phím**: bấm **▶ Chạy**. Chấm trên góc phải chuyển vàng (đang nạp) rồi xanh (sẵn sàng).
3. Bấm **💬 Trò chuyện** để mở trang chat.

Thiết lập nên để:
- **Giới hạn RAM 2.5G**. Tăng lên 3G nếu dùng model 4B và đóng hết app khác. Đừng chọn "none".
- **4 luồng**. Snapdragon 855 có 4 nhân mạnh và 4 nhân tiết kiệm; dùng 8 luồng thường chậm hơn và nóng hơn.

Đổi thiết lập xong thì bấm **⟳ Khởi động lại** để áp dụng.

## 9. Giữ CaCo chạy khi tắt màn hình

`caco start` đã tự giữ máy thức (wake lock) trong lúc CaCo chạy. Thêm:

- Cài đặt > Pin (hoặc Quản lý ứng dụng > Termux > Pin): cho Termux **chạy nền / tiêu thụ điện năng nền cao**, tắt tối ưu pin cho Termux. Tên mục khác nhau tuỳ bản Funtouch/OriginOS.
- Nếu máy đã lên **Android 12 trở lên** và Termux hay tự tắt ("process completed (signal 9)"): vào Tuỳ chọn nhà phát triển, bật **Tắt giới hạn tiến trình con** nếu có mục này. Kiểm tra bản Android ở Cài đặt > Giới thiệu điện thoại.

## 10. Nút ngoài màn hình chính (không bắt buộc)

Nếu đã cài Termux:Widget: giữ tay lên màn hình chính > Tiện ích > Termux:Widget, kéo ra. Sẽ có 3 nút: **CaCo-chay**, **CaCo-dung**, **CaCo-bang-dieu-khien**.

## 11. Lệnh gõ tay (nếu thích)

```
caco start            chạy CaCo và mở bảng điều khiển
caco stop             dừng tất cả
caco status           xem trạng thái
caco ram 2.5G         đổi giới hạn RAM
caco threads 4        đổi số luồng
caco pull unsloth/Qwen3-1.7B-GGUF Qwen3-1.7B-Q4_K_M.gguf    tải model bằng lệnh
caco log              xem nhật ký
```

## 12. Gỡ cài

```
caco uninstall          gỡ CaCo, giữ lại model đã tải
caco uninstall --all    gỡ cả model
```

Sau đó có thể gỡ luôn app Termux như gỡ app thường.

## 13. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `caco: command not found` | Đóng Termux mở lại, hoặc chạy lại `sh caco-phone-0.1/install.sh` |
| "file bị hỏng hoặc bị sửa" khi cài | Chép lại file tar.gz, kiểm lại mã SHA-256 ở bước 4 |
| Trang báo 403 / "mở bằng lệnh caco panel" | Mở bằng `caco panel`, đừng gõ tay địa chỉ không có `?t=` |
| Chấm đỏ mãi sau khi bấm Chạy | Bấm **Nhật ký** xem lỗi. Thường là chưa chọn model hoặc file model tải dở |
| Termux tự tắt khi mở app khác | Giảm giới hạn RAM xuống 2G hoặc dùng model nhỏ hơn; xem mục 9 |
| "Cần gói termux-api…" khi bấm WiFi/Pin | Cài app Termux:API và `pkg install termux-api` (mục 1, 2). Các phím khác vẫn dùng được |
| Tải model báo "Không đủ bộ nhớ trong" | Xoá bớt ảnh/video hoặc model cũ ở mục Thiết lập |

## Giới hạn cần biết

- **Cảm ứng**: CaCo dùng màn hình cảm ứng qua trình duyệt, không đọc thẳng driver cảm ứng. Android không cho ứng dụng không root đọc `/dev/input`. Ô "Thử cảm ứng" cho thấy màn hình nhận được mấy ngón.
- **WiFi**: CaCo không tự nối WiFi được (Android không cho). Nó chỉ xem trạng thái và mở trang WiFi của Android.
- **Chưa đo trên máy thật**: tốc độ trả lời (token/giây), độ nóng, tốn pin, và việc Android có tắt Termux không. Các số trong trang này đo trong máy ảo ARM.
- Không có cách cài "CaCo OS" thay Android lên iQOO Neo, vì Vivo không mở khoá bootloader chính thức. Gói này là cách an toàn duy nhất.
