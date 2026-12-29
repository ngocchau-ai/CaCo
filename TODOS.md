# TODOS — Dự án Cá Cờ (`CaCo`)

Danh sách các hạng mục đã được đánh giá và chủ động hoãn lại sau cột mốc Demo Phase 1 (Public Core).

---

## P2 — Hạng mục Vận hành Bổ sung Sau Demo (Deferred from Error & Rescue Map)

### 1. Xử lý `RingCorruptedError` tại Lớp 3 (`l3_engine::read_frame`)
*   **What:** Bắt lỗi `SIGBUS` / sai lệch cấu trúc vùng nhớ `memfd` hoặc sai bất biến chỉ mục SPSC khi đọc `caco_telemetry_frame`.
*   **Why:** Trong bản demo đầu, L3 giả định ring do L1 khởi tạo là ổn định. Ở môi trường chạy dài ngày, lỗi bộ nhớ hoặc L4 bị xâm chiếm tìm cách làm sai lệch con trỏ ring không được phép khiến L3 sập im lặng.
*   **Approach:** Cách ly worker Lớp 4 tương ứng, yêu cầu Lớp 1 tăng `Epoch` 32-bit, cấp phát lại `memfd` mới và phát cảnh báo mức `CRITICAL` lên Dashboard.
*   **Effort:** S (~0.5 ngày)
*   **Depends on:** Hoàn thành T3 (`crates/caco-ipc`).

### 2. Xử lý `VmTeardownTimeoutError` tại Lớp 1 (`l1_orch::revoke_session`)
*   **What:** Thêm bộ đếm thời gian (`200ms`) khi gửi `SIGTERM` thu hồi Firecracker VM; tự động chuyển sang `SIGKILL`, gỡ bỏ thiết bị `tap`/`netns` mồ côi và ghi nhận chỉ số `leaked_vm_kills`.
*   **Why:** Ngăn rò rỉ RAM và cạn bể IP/tap nếu một Decoy Clone bị treo nhân Linux bên trong khi kẻ tấn công khai thác kiệt tài nguyên.
*   **Effort:** S (~0.5 ngày)
*   **Depends on:** Hoàn thành T4 (`crates/caco-l1`).

---

## P2 / P3 — Lộ trình Giai đoạn 2 & Phần cứng Thực

### 3. Chuyển Lõi Cô lập sang `seL4 Microkit x86_64` + `sDDF` (Phase 2)
*   **What:** Port tầng điều phối (Lớp 1), kênh `CU-IPC` và Decision Engine (Lớp 3) sang các Protection Domain viết bằng `Rust no_std` trên nền `seL4 Microkit x86_64`, tái sử dụng nguyên vẹn crate `caco-abi`.
*   **Why:** Đạt mức bảo đảm cách ly kiểm chứng hình thức ở tầng vi nhân thay cho nhân Linux + KVM.
*   **Effort:** XL
*   **Depends on:** Hoàn thành Nấc 1–3 của Phase 1 (`CU_IPC.tla`, `caco-abi`, cổng *fingerprint-me*).

### 4. Đường dẫn Nhanh Cảm biến & Phần cứng Biên Thực tế (Post-Stage 4)
*   **What:** Bổ sung *Pre-authenticated Hardware Fast-Path* (qua IOMMU) cho các thiết bị thời gian thực (Robot, Smart-Home) và hỗ trợ phần cứng ARM64/NPU/GPU (Raspberry Pi, Jetson).
*   **Why:** Tránh độ trễ vòng lặp `L4 -> L3 -> L1` cho cảm biến nội bộ đã xác thực phần cứng và mở rộng sang kiến trúc ngoài `x86-64`.
*   **Effort:** XL
*   **Depends on:** Hoàn thành Phase 2 và Nấc 4 (AI cục bộ).
