# BÁO CÁO ĐÓNG GÓP NHÓM (CONTRIBUTION REPORT)

> **Dự án:** Smart QR Payment Station – ESP32 dual-core + PayOS (version1)
> **Hệ thống thanh toán QR tự phục vụ cho quán nhỏ (kiểu quán cafe):** ESP32 + OLED SH1106 + loa MAX98357A đọc số tiền, server FastAPI + Streamlit cashier + trang TV hàng đợi, tích hợp cổng PayOS (VietQR) qua webhook.
>
> **Môn học:** IOT102 – IA2003 · **Lớp:** SE2043 · **Nhóm:** 3
> **Ngày lập:** 2026-06-21

---

## 1. THÔNG TIN NHÓM

| # | Họ và tên | Mã sinh viên | Vai trò chính | Tỷ lệ đóng góp |
|---|-----------|--------------|---------------|----------------|
| 1 | **Nguyễn Ngọc Phúc** | _(_điền MSSV_)_ | Trưởng nhóm · Kiến trúc dual-core firmware | 25% |
| 2 | **Thân Nhật Huy** | _(_điền MSSV_)_ | Engine đọc số tiền + Giao diện TV/Cashier | 25% |
| 3 | **Đàm Lê Tuấn Anh** | _(_điền MSSV_)_ | Render QR/OLED + Routing backend | 25% |
| 4 | **Nguyễn Phạm An** | _(_điền MSSV_)_ | Backend PayOS + Lưu trữ SQLite | 25% |
| | | | **TỔNG** | **100%** |

> **Nguyên tắc phân công:** Cả 4 thành viên đều tham gia **song song cả phần cứng (firmware ESP32) và server/web (Python)**. Mỗi người được giao **trách nhiệm chính (primary)** ở một mảng và **hỗ trợ (secondary)** ở mảng còn lại để đảm bảo nguyên lý *mỗi peripheral chỉ do một task sở hữu* và tránh xung đột code.

---

## 2. TÓM TẮT ĐÓNG GÓP THEO MIỀN (HARDWARE ↔ SERVER/WEB)

| Thành viên | Phần cứng / Firmware (chính) | Server / Web (chính) | Phụ thuộc chéo |
|------------|------------------------------|----------------------|----------------|
| Nguyễn Ngọc Phúc | Kiến trúc dual-core · `sync_state` | short-link `/q/` · paid-event pop-once | — |
| Thân Nhật Huy | `audio_vn.cpp` · MP3 LittleFS | Trang `/tv` · `cashier.py` | — |
| Đàm Lê Tuấn Anh | `oled_ui.cpp` · QR Alphanumeric | `/q/`+`/Q/` routing · tunnel | — |
| Nguyễn Phạm An | paid-event queue · NetworkTask | `app.py` · `payos_client` · `store.py` | — |

---

## 3. CHI TIẾT ĐÓNG GÓP TỪNG THÀNH VIÊN

### 3.1. Nguyễn Ngọc Phúc — *Trưởng nhóm · Kiến trúc dual-core firmware*  (25%)

**A. Phần cứng / Firmware (primary — 15%)**
- Thiết kế và triển khai **kiến trúc dual-core FreeRTOS**: tách `NetworkTask` ghim **Core 0** (Wi-Fi stack) và `loop()` = Audio + UI trên **Core 1**, loại bỏ hoàn toàn hiện tượng rè/giật loa khi mạng chập chờn.
  - File: `firmware/src/main.cpp` (`NetworkTask`, `setup`, `loop`).
- Xây dựng module đồng bộ dữ liệu **`firmware/src/sync_state.cpp` + `.h`**:
  - `xSemaphoreCreateMutex()` bảo vệ `current` (struct chứa `String qr_code` – copy không atomic).
  - `xQueueCreate(8, ...)` cho paid-event (semantics hàng đợi, không mất/trùng sự kiện).
  - `volatile bool g_wifi_connected` cho trạng thái mạng (atomic, không cần khóa).
- Tối ưu `setup()`: chuyển toàn bộ Wi-Fi connect/reconnect (20 retry × 500 ms) vào `NetworkTask` → OLED không còn treo “Kết nối WiFi…” ~20 giây; cấp `NET_TASK_STACK = 10240`.
- Refactor `firmware/src/net_client.cpp`: bỏ HTTP blocking khỏi vòng `loop()`, hàm GET chỉ trả raw string.
- Cấu hình `firmware/include/config.h`: `POLL_CURRENT_MS`, `POLL_PAID_MS`, `HTTP_TIMEOUT_MS` (giảm 4000→3000), `NET_TASK_STACK`, `NET_TASK_CORE`.

**B. Server / Web (secondary — 6%)**
- Thiết kế **short-link `/q/{queue_no}`** trong `server/app.py` (`redirect_short_link`) – backend map `queue_no → checkout_url` trong SQLite, giúp ESP32 chỉ cần biết URL ngắn.
- Logic **paid-event pop-once** (`store.pop_paid_event`) + webhook idempotent verify chữ ký – phối hợp cùng An.

**C. Tài liệu & tích hợp (4%)**
- Viết `docs/08-dual-core-architecture.md` (toàn bộ: lý do, sơ đồ, mutex/queue, checklist race-condition, kế hoạch kiểm thử).
- Bổ sung `docs/03-firmware.md`; chủ trì **code review** pull request firmware và hợp nhất multi-core.

**Commit liên quan:** `9996330` (dual-core firmware), `51f14d5` (docs dual-core), `5ac388e` (boot log audio test).

---

### 3.2. Thân Nhật Huy — *Engine đọc số tiền + Giao diện TV/Cashier*  (25%)

**A. Phần cứng / Firmware (primary — 9%)**
- Phát triển **engine đọc số tiền tiếng Việt `firmware/src/audio_vn.cpp` + `.h`**:
  - Thuật toán `read_below_1000` với các biến thể ngữ pháp: “mươi/lăm/mốt/linh”, phân tách nhóm **triệu / nghìn / đồng**.
  - Hàng đợi con trỏ tĩnh `g_queue[MAX_QUEUE=40]` (không `malloc`, không fragment heap) + chain qua callback `audio_eof_mp3` (MP3 có header, không nối byte thô).
  - Hàm `audio_announce_amount`, `audio_loop`, `audio_is_playing`.
- Chuẩn bị bộ **15+ file MP3** trong `firmware/data/` (`mot..chin`, `muoi`, `muoi_10`, `tram`, `nghin_dong`, `da_nhan_duoc` + tùy chọn `lam`, `mot2`, `le`, `nghin`, `trieu`, `khong`).
- Cấu hình phát thanh **MAX98357A (I2S)**: `setPinout(BCLK, LRC, DOUT)`, `setVolume`; test loa boot (startup sound 999).

**B. Server / Web (primary — 13%)**
- **Trang TV `/tv` real-time** trong `server/app.py`:
  - Thuật toán `lastReadySet` (Set diff) phát **chime đúng lúc** có món chuyển READY mới, `fetch` JSON + patch DOM cục bộ (không reload trang → không nhấp nháy), `updateClock` riêng mỗi giây.
- **Quay thu ngân `server/cashier.py` (Streamlit)**:
  - Business rules POS (tạo/hủy/trả món), trạng thái `PENDING → READY → DONE/CANCELLED`.
  - UX nút lớn, font premium `Outfit`, bảng màu, hiển thị tổng tiền; gọi `store.*` thay vì giữ state.

**C. Tài liệu & kiểm thử (3%)**
- Viết `docs/05-doc-so-tien.md`; soạn `docs/00-tong-quan.md`.
- Test thực tế đọc các mức giá đặc biệt (105.000, 250.000, 11.000…).

**Commit liên quan:** `bfab95d` (POS rules + TV premium + nút Cashier), `313d23b` (startup sound 999).

---

### 3.3. Đàm Lê Tuấn Anh — *Render QR/OLED + Routing backend*  (25%)

**A. Phần cứng / Firmware (primary — 12%)**
- Phát triển **`firmware/src/oled_ui.cpp`**:
  - **QR Alphanumeric mode**: `toUpperCase()` mở khóa mode ~5.5 bit/ky tự → giảm số module, sắc nét trên OLED 64px.
  - `is_str_alphanumeric()` + **fallback** giữ nguyên payload nếu chứa ký tự URL thường (case-sensitive) → không hỏng link.
  - Bảng version **v1–v11** hai ngưỡng (Alphanumeric / Byte) + `scale = 64/qsize`; buffer tĩnh max `qrcode_getBufferSize(11)` + vòng lặp tăng version → không overflow stack.
  - Các giao diện: `oled_message`, `oled_show_qr` (QR + “QUÉT BẰNG CAMERA/ZALO” + `#queue` + tiền), `oled_show_paid`.
- Khởi tạo I2C cho **OLED SH1106** (SDA=GPIO21, SCL=GPIO22), `U8g2` full frame buffer.

**B. Server / Web (primary — 11%)**
- Route **`/q/{queue_no}` + `/Q/{queue_no}`** (hai `@app.get` decorator cùng một handler `redirect_short_link`) → ESP32 `toUpperCase` tự do mà không 404.
- Thiết lập **`PUBLIC_BASE_URL`** (ngrok / cloudflare tunnel) → QR và webhook PayOS dùng chung một URL công khai, không hardcode IP LAN.
- Prompt camera/Zalo hiển thị trên OLED.

**C. Tài liệu & kiểm thử (2%)**
- Viết `docs/01-phan-cung.md` (sơ đồ kết nối, chân GPIO) và `docs/07-faq.md`.
- Test quét QR thực tế ở nhiều khoảng cách / độ dài payload.

**Commit liên quan:** `6e3f6f6` (QR Alphanumeric + dynamic scaling), `ccca284` (short URL redirect + camera/Zalo prompt), `b4681ba` (hỗ trợ Q hoa/thường), `7b7b34a` (ngrok tunnel + LAN IP).

---

### 3.4. Nguyễn Phạm An — *Backend PayOS + Lưu trữ SQLite*  (25%)

**A. Server / Web (primary — 17%)**
- Phát triển **`server/app.py` (FastAPI)**: tạo đơn (`POST /api/orders`), **webhook PayOS** (`/api/payment/payos-webhook` verify chữ ký), endpoint thiết bị (`/api/device/current`, `/api/device/paid-event`), trang `/tv`.
- Xây dựng **`server/payos_client.py`**: chỉ **mượn hàm ký checksum-key** của SDK 0.1.4, **gọi REST trực tiếp** → miễn nhiễm lỗi runtime trên Python ≥ 3.11.5 và khi PayOS thêm field mới.
- Xây dựng **`server/store.py`**:
  - SQLite + **`threading.Lock`** bao mọi `connection.execute` (chống “database is locked” khi webhook + poll + cashier chạy song song).
  - State machine đơn `PENDING → READY → DONE/CANCELLED`, `pop_paid_event` (POP 1 lần), `queue_no` reset hằng ngày.
- Sửa lỗi `NameError PUBLIC_BASE_URL` (`c4c48d1`).

**B. Phần cứng / Firmware (secondary — 4%)**
- Thiết kế **abstraction paid-event FreeRTOS queue** trong `sync_state.cpp` (phối hợp Phúc) – chọn queue thay vì shared `volatile bool`.
- Hỗ trợ đo `uxTaskGetStackHighWaterMark` để chốt `NET_TASK_STACK`, logic reconnect NetworkTask.

**C. Tài liệu & vận hành (4%)**
- Viết `docs/02-server.md`, `docs/04-payos-webhook-deploy.md`, `docs/06-van-hanh-su-co.md`.
- Soạn `server/.env.example`, hướng dẫn deploy lên VPS / cloudflare tunnel, xử lý sự cố webhook.

**Commit liên quan:** `c4c48d1` (fix NameError PUBLIC_BASE_URL), `ca33b02` (docs API short link `/q/{queue_no}`).

---

## 4. BẢNG TỔNG HỢP PHẦN TRĂM ĐÓNG GÓP (= 100%)

| Thành viên | Phần cứng / Firmware | Server / Web | Tài liệu / Tích hợp / Test | **Cộng** |
|------------|----------------------|--------------|----------------------------|----------|
| Nguyễn Ngọc Phúc | 15% | 6% | 4% | **25%** |
| Thân Nhật Huy | 9% | 13% | 3% | **25%** |
| Đàm Lê Tuấn Anh | 12% | 11% | 2% | **25%** |
| Nguyễn Phạm An | 4% | 17% | 4% | **25%** |
| **Tổng theo miền** | **40%** | **47%** | **13%** | **100%** |

> Phân bổ phản ánh đúng đặc thù dự án: firmware (ESP32 dual-core + audio + QR) ~40%, backend/web (FastAPI + PayOS + Streamlit + TV) ~47%, tài liệu và kiểm thử ~13%. **Mọi thành viên đều có đóng góp ở cả hai miền phần cứng và server/web.**

---

## 5. QUY TRÌNH PHỐI HỢP & KIỂM THỬ

| Hoạt động | Người phụ trách | Thành viên tham gia |
|-----------|-----------------|---------------------|
| Quản lý Git, nhánh, hợp nhất PR | Nguyễn Ngọc Phúc (trưởng nhóm) | Cả nhóm |
| Kiểm thử phần cứng (OLED, loa, I2C/I2S) | Đàm Lê Tuấn Anh, Thân Nhật Huy | Nguyễn Ngọc Phúc |
| Kiểm thử server (PayOS, webhook, SQLite) | Nguyễn Phạm An | Nguyễn Ngọc Phúc, Thân Nhật Huy |
| Tích hợp end-to-end (ESP32 ↔ server ↔ PayOS) | Cả nhóm (mỗi người test module của mình) | — |
| Viết tài liệu & walkthrough | Phân theo mục `docs/00`–`docs/08` | Cả nhóm |
| Code review | Nguyễn Ngọc Phúc | Cả nhóm |

**Quy ước Git:** commit theo conventional commits (`feat`, `fix`, `docs`, `firmware`), mỗi commit gắn với một module rõ ràng (xem danh sách commit ở mục 3).

---

## 6. DANH MỤC FILE THEO NGƯỜI SỞ HỮU CHÍNH

| File / Module | Chủ sở hữu chính |
|---------------|------------------|
| `firmware/src/main.cpp`, `firmware/src/sync_state.cpp`, `firmware/include/sync_state.h`, `firmware/src/net_client.cpp`, `firmware/include/config.h` | Nguyễn Ngọc Phúc |
| `firmware/src/audio_vn.cpp`, `firmware/include/audio_vn.h`, `firmware/data/*.mp3`, `server/cashier.py`, trang `/tv` (JS) | Thân Nhật Huy |
| `firmware/src/oled_ui.cpp`, `firmware/include/oled_ui.h`, route `/q/`+`/Q/` | Đàm Lê Tuấn Anh |
| `server/app.py`, `server/payos_client.py`, `server/store.py`, `server/.env.example` | Nguyễn Phạm An |
| `docs/00-tong-quan.md`, `docs/01-phan-cung.md`, `docs/02-server.md`, `docs/03-firmware.md`, `docs/04-payos-webhook-deploy.md`, `docs/05-doc-so-tien.md`, `docs/06-van-hanh-su-co.md`, `docs/07-faq.md`, `docs/08-dual-core-architecture.md` | Phân chia theo mục 3 |

---

## 7. CAM KẾT & KÝ XÁC NHẬN

Chúng tôi, các thành viên Nhóm 3 – Lớp SE2043, cam kết báo cáo đóng góp trên là **trung thực và chính xác 100%**. Mọi thành viên đều tham gia thực hiện cả phần **phần cứng (firmware ESP32)** và **server/web**, chịu trách nhiệm về module mình sở hữu chính và đã được phân công review chéo.

| Họ và tên | MSSV | Chữ ký |
|-----------|------|--------|
| Nguyễn Ngọc Phúc | | |
| Thân Nhật Huy | | |
| Đàm Lê Tuấn Anh | | |
| Nguyễn Phạm An | | |

---

*Lưu ý: các ô MSSV và chữ ký để trống để nhóm điền tay trước khi nộp.*
