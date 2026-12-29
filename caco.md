# TÀI LIỆU ĐẶC TẢ KIẾN TRÚC HỆ ĐIỀU HÀNH: CaCo (Hệ điều hành Cá Cờ)

> **Phiên bản:** v2.0 (Conceptual Design & Phase-1 Execution Architecture — Đã hiệu chỉnh qua Phản biện Khoa học & CEO Review)  
> **Loại tài liệu:** Báo cáo Nghiên cứu Khoa học & Đặc tả Kiến trúc (Architecture Specification)  
> **Trạng thái:** Sẵn sàng kiểm chứng hình thức (`TLA+`) & dựng nguyên mẫu Phase 1 (`x86-64` Linux/QEMU-KVM)  
> **Phương pháp tiếp cận:** Tái thiết kế độc lập từ đầu (Clean-room Architecture)

---

## 1. Tuyên bố Phạm vi & Nền tảng Ý tưởng

**CaCo (Hệ điều hành Cá Cờ)** là dự án nghiên cứu mã nguồn mở về hệ điều hành chuyên dụng cho **AI cục bộ (Local AI)** trên thiết bị biên, trong đó năng lực phòng thủ mạng và tường lửa không phải là phần mềm cài thêm mà được nhúng làm **cơ chế cô lập gốc** của hệ điều hành.

### 1.1. Điểm sáng kế thừa từ các hệ thống tiên phong
CaCo chắt lọc tinh hoa kiến trúc từ các hướng tiếp cận tối giản trong thiết kế hệ thống (đồng thời tách bạch rõ kích thước nhị phân của nhân với mức tiêu thụ RAM nền thực tế của toàn hệ thống):

*   **Điểm sáng từ `EwokOS` & `KUDA`:**
    *   **Vi nhân tối giản & Cô lập User-space:** Tách driver và dịch vụ hệ thống khỏi nhân, cho phép khởi động lại hoặc thay thế nóng khi lỗi mà không làm sập toàn hệ thống.
    *   **Độc lập phần cứng tính toán (`KUDA`):** Trừu tượng hóa giao diện tính toán AI để giảm phụ thuộc độc quyền vào một nhà cung cấp phần cứng (GPU, NPU, CPU). *(Lưu ý: hỗ trợ phần cứng thực và GPU/NPU được đặt ngoài phạm vi Phase 1 để tập trung kiểm chứng cơ chế cô lập gốc trên `x86-64`).*
*   **Điểm sáng từ `llm.asm`:**
    *   **Thực thi cực hạn & Khởi tạo tức thời:** Loại bỏ phụ thuộc nặng nề (`libc`, shell) ở các thực thể biên, mở ra mô hình không gian thực thi phù du (*ephemeral execution*) khởi tạo và hủy theo phiên. *(Lưu ý: `llm.asm` đạt kích thước ~24–50KB nhờ nối cứng đường chạy cho 1 kiến trúc model; do đó ở CaCo, thực thể `<64KB` chỉ đảm nhiệm lọc gói tin và chuyển tiếp, không tự sinh phản hồi AI phức tạp).*

### 1.2. Ý tưởng Cốt lõi: Ảo giác Mặc định + Telemetry Một chiều
CaCo đảo ngược mô hình bảo mật truyền thống:
1.  **Hệ thống thật vô hình mặc định (Deception-by-Default):** Mọi kết nối từ bên ngoài mặc định đi qua bộ lọc siêu nhẹ ở Lớp 4 (`<64KB`) và được phục vụ bởi các **Decoy Clone** chạy ngăn xếp giao thức thật trong các bản sao dùng xong vứt (không chứa dữ liệu thật, cấm kết nối ra ngoài).
2.  **Telemetry Một chiều Cố định (`CU-IPC`):** Lớp 4 chỉ được phép ghi các khung dữ liệu số học cố định 64 byte (`caco_telemetry_frame`) sang Vùng Tin cậy (Lớp 3) qua kênh một chiều — tuyệt đối không truyền nguyên văn dữ liệu thô (*raw payload*).
3.  **Nhân bản CoW Theo Phiên:** Chỉ khi Lớp 3 xác nhận độ tin cậy, Lớp 1 mới mở đường cho kết nối kế tiếp vào cụm dịch vụ thật được nhân bản bằng **Copy-on-Write (CoW)** rồi hủy sạch sau phiên.

---

## 2. Mục tiêu, Lộ trình 2 Giai đoạn & Phạm vi

### 2.1. Mục tiêu Cốt lõi
*   **Ảo giác Mặc định không thể phân biệt:** Kẻ tấn công ở ngoài không thể phân biệt Decoy Clone với hệ thống thật qua chữ ký giao thức hay kênh thời gian (`nmap -sV -O`, `ssh-audit`, `JA4/HASSH`).
*   **Cô lập Gốc Fail-Closed:** Bất kỳ bất thường nào tại kênh telemetry, phân tích đặc trưng (`NaN`), hay khôi phục VM đều buộc hệ thống giữ phiên ở vùng ảo giác hoặc từ chối kết nối — không bao giờ rò rỉ về hệ thống thật.
*   **Tối ưu tài nguyên biên:** Dành phần lớn RAM và băng thông cho tác vụ AI cục bộ nhờ bể clone động có giới hạn hạn ngạch cứng.

### 2.2. Lộ trình Triển khai 2 Giai đoạn (Dual-Phase Execution)

| Giai đoạn | Nền tảng & Công nghệ | Mục tiêu & Sản phẩm đầu ra |
| :--- | :--- | :--- |
| **Giai đoạn 1: Lõi Công khai (Public Core — Hybrid C)** | `x86-64` trên **Linux / QEMU-KVM**: `netns` + `XDP/eBPF` (`<64KB`) + `memfd` SPSC Ring Read-Only + **Firecracker** CoW Warm Pool + crate dùng chung `caco-abi` (`Rust no_std`). | 1. Spec `TLA+` chứng minh `CU-IPC` (*Non-interference* & *Epoch 32-bit*).<br>2. Cổng kiểm định *fingerprint-me* ($\le 55\%$ phân biệt thật/giả).<br>3. Demo trực quan nhốt `nmap`/`hydra` + TUI Dashboard 10Hz.<br>4. Thử nghiệm AI cục bộ trên máy trần. |
| **Giai đoạn 2: Lõi Nội sinh (Internal R&D — Ideal B)** | **seL4 Microkit `x86_64`** (v2.1.0+) + `sDDF` (*seL4 Device Driver Framework*), các *Protection Domain* viết bằng `Rust no_std`. | Thay thế lớp Linux/Firecracker bằng vi nhân kiểm chứng hình thức; tái sử dụng nguyên vẹn crate `caco-abi` (`#[repr(C)]` 64-byte) và mô hình `CU-IPC`. |

### 2.3. Thiết bị Mục tiêu & Giới hạn Chấp nhận
*   **Đối tượng dài hạn:** Thiết bị an ninh mạng (*Firewall/IDS/Honeypot*), Edge Micro-Server đa thuê bao, Smart-Home cục bộ, Robot/Hệ thống tự hành *(yêu cầu bổ sung Pre-authenticated Hardware Fast-Path ở các giai đoạn sau để không làm trễ luồng cảm biến thời gian thực)*.
*   **Giới hạn kỹ thuật:** Không tương thích POSIX/Linux toàn phần ở Giai đoạn 2; Giai đoạn 1 giới hạn duy nhất trên `x86-64` QEMU/KVM, chưa hỗ trợ GPU/NPU phần cứng rời.

---

## 3. Kiến trúc Hệ thống 4 Lớp & Cơ chế Nhân bản 2 Cấp

```text
[ Thế giới bên ngoài / Client / Attacker (netns_ext) ]
                        |
                        v (Raw TCP/UDP Packets)
+-------------------------------------------------------------------+
| LỚP 4: NETWORK TCB, BỘ LỌC XDP/eBPF & SYN-COOKIE (<64KB)          |
|  - XDP SYN-cookie chặn SYN flood trước khi chạm bể VM             |
|  - Weighted Token Bucket theo tiền tố IP (thay LRU thuần)         |
|  - Đóng gói caco_telemetry_frame 64-byte (NO raw payload)         |
+-------------------------------+-----------------------------------+
        |                       |
        | (Post-handshake TCP)  | (CU-IPC: SPSC memfd Ring, L4=RW, L3=RO)
        v                       v
+---------------------------+   +-----------------------------------+
| DECOY WARM POOL (4–8 VMs) |   | LỚP 3: VÙNG TIN CẬY & DECISION    |
| Firecracker CoW Snapshot  |   |  - Map Ring ở chế độ READ-ONLY    |
|  - Chạy sshd/HTTP THẬT    |   |  - Chấm điểm trên vector 64B      |
|  - virtio-rng / vmgenid   |   |  - NaN/Invalid -> KEEP_IN_DECOY   |
|  - 0 dữ liệu thật, cấm    |   |  - Xuất tap 10Hz tách rời cho UI  |
|    kết nối ra ngoài       |   +-----------------+-----------------+
+---------------------------+                     |
                                                  | (OOB Unix Socket: 0700 + SO_PEERCRED)
                                                  v
                                +-----------------------------------+
                                | LỚP 1: ORCHESTRATOR & BỂ CLONE    |
                                |  - Quản lý Warm Pool & CoW Clone  |
                                |  - Thu hồi tức thời (Epoch 32-bit)|
                                |  - Connection-level Promotion     |
                                +-----------------------------------+
                                                  |
                                                  v
                                +-----------------------------------+
                                | LỚP 2: AI COMPUTE & REAL CLONE    |
                                |  - Thực thi suy luận cục bộ       |
                                |  - Hủy sạch sau khi đóng phiên    |
                                +-----------------------------------+
```

### 3.1. Giải quyết Khung Mạng & Bể Nhân bản Ấm (Network TCB & Warm Pool)
*   **Vị trí Network TCB:** Gói tin thô đi qua bộ lọc `XDP/eBPF` tại ranh giới Lớp 4 (`<64KB` bytecode). Chỉ kết nối đã hoàn tất bắt tay TCP 3 bước (*XDP SYN-cookie*) mới được cấp phát 1 Decoy Clone từ **Warm Pool (4–8 VM dựng sẵn)**, ngăn chặn nghẽn khởi tạo Firecracker (`5–25ms`) dưới tải SYN flood.
*   **Phục hồi Ngăn xếp Thật trong Decoy Clone:** Thay vì tự viết máy trạng thái giả lập dễ bị phát hiện chỉ bằng 1 gói tin (Vetterl & Clayton, 2018), Decoy Clone chạy `sshd`/HTTP thật trong VM rỗng (cấm outbound, không dữ liệu mật).
*   **Nâng cấp Phiên ở Mức Kết nối (Connection-level Promotion):** Kết nối đầu tiên luôn đi vào Decoy Clone. Khi Lớp 3 xác nhận độ tin cậy, Lớp 1 mở định tuyến cho **kết nối kế tiếp** từ nguồn/chứng chỉ đó đi vào **Real CoW Clone** — giữ nguyên mã hóa đầu-cuối và không biến Lớp 4 thành L7 MITM proxy.

---

## 4. Mô hình Đe dọa (Threat Model) & Biện pháp Phòng vệ Đã Hiệu chỉnh

### 4.1. Ranh giới Tin cậy (Trust Boundaries)
*   **Vùng không tin cậy (Untrusted):** Mọi dữ liệu từ mạng, toàn bộ **Lớp 4 (Network Filter)** và toàn bộ **Decoy Warm Pool**. Giả định kẻ tấn công có thể chiếm quyền điều khiển bên trong một Decoy Clone.
*   **Vùng tin cậy (Trusted):** Lớp 1 (Vi nhân / Orchestrator), Lớp 3 (Decision Engine), Lớp 2 / Real CoW Clones, và bảng năng lực nội bộ.

### 4.2. Phân tích Các Kịch bản Tấn công (T1–T6)

| Mã | Kịch bản Đe dọa | Cơ chế tấn công | Biện pháp phòng vệ kiến trúc (v2) |
| :---: | :--- | :--- | :--- |
| **T1** | **Honeypot Fingerprinting** | Quét 1 gói tin hoặc phân tích thống kê (*nmap -sV -O, ssh-audit, JA4/HASSH, Timing*). | **Loại bỏ Timing Jitter thô** (tránh lộ KS-test & khuếch đại Slowloris). Dùng **ngăn xếp giao thức thật** trong Decoy Warm Pool, bắt buộc vượt cổng kiểm định *fingerprint-me* ($\le 55\%$ phân biệt). |
| **T2** | **Overlay Flooding & LRU Eviction** | Bơm SYN flood làm cạn VM hoặc gửi kết nối rác để đẩy phiên đang theo dõi khỏi bộ nhớ LRU. | **XDP SYN-cookie** chặn rác ở mức micro-giây trước khi cấp VM. Giới hạn cứng **5% RAM vật lý**; thay LRU thuần bằng **Weighted Token Bucket theo tiền tố IP** để chống xóa dấu vết. |
| **T3** | **Telemetry Poisoning / Prompt Injection** | Chèn chuỗi độc hại hoặc tạo giá trị biên (`NaN`) làm Decision Model cấp nhầm quyền thật. | Ép chuẩn hóa thành khung **64-byte `caco_telemetry_frame`** (0 raw string). Cứng hóa **Fail-Closed**: `InvalidFeatureError` (`NaN` / chia 0) ép giữ phiên ở Decoy. |
| **T4** | **Overlay Escape & OOB Hijack** | Tràn bộ đệm qua IPC, giả mạo token, hoặc kết nối trái phép vào kênh điều khiển `L3 -> L1`. | **CU-IPC một chiều** cưỡng bức bằng quyền trang phần cứng (`L3` chỉ map `PROT_READ`). Kênh OOB `L3 -> L1` khóa bằng thư mục `0700` + xác thực **`SO_PEERCRED`**. |
| **T5** | **Kênh kề Vi kiến trúc & CoW** | Khai thác L1/L2/L3 cache, SMT, DRAM row-buffer, BTB hoặc CoW page-fault deduplication. | Cô lập lõi vật lý, **tắt SMT/Hyper-Threading** trên lõi Lớp 3, **L3/LLC Cache Coloring**, L1/L2 flush khi chuyển ngữ cảnh, và **tắt memory deduplication xuyên miền** trên trang CoW. |
| **T6** | **Trùng PRNG / TCP ISN trên Firecracker** | Kết nối song song tới các clone khôi phục từ cùng 1 snapshot sẽ thấy trùng seed ngẫu nhiên và TCP ISN. | Gắn **`virtio-rng` / `vmgenid`** cho mỗi Firecracker clone và **tiêm entropy mới trước khi L4 mở lưu lượng**; kiểm tra tự động trong cổng *fingerprint-me*. |

---

## 5. Đặc tả Kỹ thuật: Giao thức `CU-IPC` & Hợp đồng Dữ liệu (`caco-abi`)

Các cấu trúc nhị phân trong crate `caco-abi` (`Rust no_std`, `#[repr(C)]`) được dùng chung nguyên vẹn cho cả Giai đoạn 1 (Linux `memfd`) và Giai đoạn 2 (`seL4 Microkit`).

### 5.1. Nguyên tắc & Hành vi Fail-Closed khi Đầy Ring
1.  **Một chiều cưỡng bức bằng phần cứng:** Ring Buffer SPSC (`memfd` ở Phase 1, shared frame ở Phase 2) chỉ cấp quyền `READ+WRITE` cho Lớp 4 và duy nhất `READ-ONLY` (`PROT_READ`) cho Lớp 3.
2.  **Hành vi khi Ring đầy (`RingOverflowError`):** Áp dụng chiến lược **Fail-Closed** — Lớp 4 ngắt ngay kết nối mới (`XDP_DROP`), giữ nguyên các phiên Decoy đang chạy, tăng bộ đếm `ring_overflow_drops` và bật cảnh báo `L3_BACKPRESSURE`. Tuyệt đối không chặn đồng bộ và không cho lọt vào Real Clone.
3.  **Không fallback về host:** Nếu `SnapshotRestoreError` xảy ra khi dựng Real/Decoy Clone, từ chối kết nối ngay — nghiêm cấm fallback xử lý trên tiến trình host.

### 5.2. Quản lý Năng lực & Epoch 32-bit Per-Object
Thay vì dựa vào checksum 16-bit yếu và Epoch 16-bit toàn cục dễ tràn vòng (*wrap-around*), bảng năng lực nằm hoàn toàn trong vùng nhớ tin cậy của Lớp 1:
*   Lớp 4 chỉ giữ **Capability Slot Handle** (`uint32_t cap_handle`) trỏ vào bảng năng lực của Lớp 1.
*   Mỗi đối tượng kênh IPC sở hữu bộ đếm **`Epoch` 32-bit riêng (`uint32_t epoch`)** lưu trong bảng của Lớp 1 (với $2^{32} \approx 4.29 \times 10^9$ trạng thái, loại bỏ hoàn toàn rủi ro wrap-around trong suốt vòng đời một đối tượng).
*   **Thu hồi tức thời (Instant Revocation):** Lớp 1 tăng `epoch` của đối tượng lên `1` và hủy ánh xạ trang bộ nhớ (`unmap`) của thực thể cũ.

### 5.3. Cấu trúc Khung Telemetry Chuẩn hóa (`caco_telemetry_frame`, Fixed 64-byte)

```c
// Định nghĩa chuẩn trong crate caco-abi (#[repr(C)], static_assert == 64 bytes)
struct caco_telemetry_frame {
    uint64_t session_id;        // Định danh phiên tại Lớp 4
    uint64_t timestamp_ns;      // Dấu thời gian độ phân giải nanosecond
    uint32_t event_type;        // Mã sự kiện (HandshakeDone, Malformed, RateLimit...)
    uint32_t payload_size;      // Kích thước gói tin gốc (bytes)
    uint32_t payload_entropy;   // Độ hỗn loạn dữ liệu (fixed-point, đã chặn NaN)
    uint32_t anomaly_flags;     // Cờ đánh dấu bất thường sơ cấp
    uint8_t  feature_vec[32];   // Vector đặc trưng băm/nén (tuyệt đối 0 raw string)
};
```

### 5.4. Giới hạn Tài nguyên & Quan sát (Observability)
*   **Ring Buffer:** Kích thước cố định 4.096 ô $\times$ 64 bytes = **256 KB / worker** (`0` cấp phát động trên đường chạy nóng).
*   **Kênh Dashboard tách rời:** TUI Dashboard (`ratatui`) đọc trạng thái qua kênh snapshot tần số **10Hz** (cho phép bỏ qua khung cũ), hoàn toàn không chạm vào vòng lặp nóng của Lớp 3.
*   **8 Chỉ số cốt lõi:** `malformed_drops`, `ring_overflow_drops`, `active_decoy_clones`, `warm_pool_free`, `quota_evictions`, `epoch_revocations`, `l3_decision_latency_us`, `fingerprint_gate_score`.

---

## 6. Lộ trình Kiểm chứng & Thực thi (4 Nấc Công khai)

1.  **Nấc 1 — Kiểm chứng Hình thức (`CU_IPC.tla`):** Mô hình hóa trên `TLA+` / `TLC` để chứng minh tính chất *Information Flow Non-interference*, không có *use-after-revoke* khi `Epoch` 32-bit cập nhật, và không deadlock khi xảy ra `RingOverflow`.
2.  **Nấc 2 — Cổng Kiểm định *Fingerprint-me* & Bộ dữ liệu Mở:** Dựng nguyên mẫu Phase 1 (`caco-abi` + `memfd` ring + Firecracker Warm Pool + `vmgenid`), chạy tự động `nmap -sV -O`, `ssh-audit`, `JA4/HASSH` và kiểm tra trùng TCP ISN trên 20 clone liên tiếp. Tiêu chí PASS: độ chính xác phân biệt Decoy vs Real $\le 55\%$.
3.  **Nấc 3 — Demo Trực quan (Attacker Trap):** Chạy `nmap` / `hydra` từ một `netns` tách biệt vào CaCo; trình diễn kẻ tấn công bị giữ trong Decoy Warm Pool kèm Dashboard 10Hz hiển thị luồng khung 64-byte và quyết định của Lớp 3 theo thời gian thực.
4.  **Nấc 4 — AI Cục bộ trên Máy trần & Chuyển lõi `seL4`:** Tích hợp suy luận AI cục bộ siêu nhẹ vào Lớp 2/Lớp 3 và chuyển lõi cô lập sang `seL4 Microkit x86_64` + `sDDF` (Giai đoạn 2).
