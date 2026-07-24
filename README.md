# 🏪 IOT Low-Cost POS — Hệ thống thanh toán QR (ESP32 + PayOS)

> **Máy POS giá rẻ cho quán nhỏ** (mô hình quán cafe / quay bán hàng): thu ngân tạo đơn → màn **OLED** hiện mã QR PayOS → khách quét app ngân hàng thanh toán → **loa đọc to số tiền** ("đã nhận được mười một nghìn đồng") + OLED báo "THÀNH CÔNG" + màn **TV** chiếu số thứ tự.

Đồ án môn **IOT102** — ESP32 + OLED SH1106 + loa MAX98357A + backend Python (FastAPI + Streamlit) + cổng thanh toán **PayOS** (QR chuyển khoản ngân hàng Việt Nam).

🎬 **Video demo:** https://youtu.be/Gc_DFErLW5A

---

## 📑 Mục lục
1. [Tổng quan](#-tổng-quan)
2. [Cấu trúc repo](#-cấu-trúc-repo)
3. [Kiến trúc hệ thống](#-kiến-trúc-hệ-thống)
4. [Yêu cầu](#-yêu-cầu)
5. [Cách chạy — Server (backend)](#-cách-chạy--server-backend)
6. [Cách chạy — Firmware ESP32](#-cách-chạy--firmware-esp32)
7. [Đưa server ra Internet (webhook PayOS)](#-đưa-server-ra-internet-webhook-payos)
8. [Cách sử dụng hằng ngày](#-cách-sử-dụng-hằng-ngày)
9. [Tham chiếu API](#-tham-chiếu-api)
10. [Đọc số tiền bằng loa](#-đọc-số-tiền-bằng-loa)
11. [Xử lý sự cố](#-xử-lý-sự-cố)
12. [Tài liệu nghiên cứu](#-tài-liệu-nghiên-cứu)
13. [Bảo mật](#-bảo-mật)

---

## 🔎 Tổng quan

| Thành phần | Công nghệ | Vai trò |
|-----------|-----------|---------|
| **Firmware ESP32** | C++ / PlatformIO / Arduino core | Điều khiển OLED (vẽ QR) + loa (đọc tiền), nối WiFi, poll server |
| **Backend** | Python / FastAPI | "Não": tạo link PayOS, nhận webhook, lưu đơn (SQLite), phục vụ ESP32 + TV |
| **Cashier** | Python / Streamlit | Quầy thu ngân: chọn món / nhập tiền → tạo đơn |
| **Trang TV** | HTML (do backend trả ra) | Màn hình chiếu hàng đợi đơn cho khách |
| **PayOS** | Dịch vụ ngoài | Tạo QR thanh toán thật, báo kết quả qua webhook |

### Luồng hoạt động
```
[1] Thu ngân bấm "TẠO ĐƠN" (Streamlit)
        │  POST /api/orders
        ▼
[2] Backend ──REST /v2/payment-requests──▶ PayOS  ──▶ trả qrCode + orderCode
[3] Backend lưu đơn (SQLite, PENDING), ESP32 poll GET /api/device/current → vẽ QR
[4] Khách quét QR & chuyển khoản
[5] PayOS ──POST /api/payment/payos-webhook──▶ Backend (kèm chữ ký HMAC)
[6] Backend verify chữ ký → mark_paid (PAID, paid_event_pending=1)
[7] ESP32 poll GET /api/device/paid-event → loa đọc số tiền + OLED "THÀNH CÔNG"
```

> **Vì sao ESP32 *poll* mà không nhận đẩy?** ESP32 nằm trong LAN, không có địa chỉ công khai nên server khó gọi ngược vào. Poll mỗi 1.5s đủ nhanh cho quầy bán hàng, code đơn giản, ổn định.
> **Vì sao server nhận *webhook* từ PayOS?** Webhook realtime, ít gọi API, đúng chuẩn PayOS khuyến nghị (cần URL công khai — dùng Cloudflare Tunnel hoặc VPS).

---

## 🗂️ Cấu trúc repo

```
IOT-low-cost-POS/
├── README.md                 ← bạn đang đọc
├── .gitignore
├── pos/                      ← 🎯 MÃ NGUỒN HỆ THỐNG POS (bản mới nhất)
│   ├── README.md             ← quick start rút gọn
│   ├── docs/                 ← TÀI LIỆU KỸ THUẬT CHI TIẾT (00→08)
│   │   ├── 00-tong-quan.md        tổng quan hệ thống
│   │   ├── 01-phan-cung.md        phần cứng & đấu dây
│   │   ├── 02-server.md           cài đặt/chạy server + API reference
│   │   ├── 03-firmware.md         build/nap firmware + giải thích code
│   │   ├── 04-payos-webhook-deploy.md   PayOS / webhook / deploy VPS
│   │   ├── 05-doc-so-tien.md      engine đọc số tiền
│   │   ├── 06-van-hanh-su-co.md   vận hành & xử lý sự cố
│   │   ├── 07-faq.md              FAQ
│   │   └── 08-dual-core-architecture.md   kiến trúc dual-core ESP32
│   ├── server/                     Python backend
│   │   ├── app.py            FastAPI (API + webhook + trang TV)
│   │   ├── cashier.py        Streamlit (quầy thu ngân)
│   │   ├── payos_client.py   gọi PayOS REST + ký chữ ký
│   │   ├── store.py          SQLite (lưu đơn)
│   │   ├── requirements.txt
│   │   └── .env.example      ← MẪU cấu hình (copy thành .env)
│   └── firmware/              ESP32 PlatformIO
│       ├── platformio.ini
│       ├── partitions.csv     phân vùng flash (app + LittleFS)
│       ├── include/           header (.h) — có config.h để chỉnh WiFi/server
│       ├── src/               code (.cpp): main, oled_ui, net_client, audio_vn, sync_state
│       └── data/              file MP3 đọc số tiền (nạp vào LittleFS)
├── research/                 ← 📄 BÀI BÁO NGHIÊN CỨU (LaTeX + PDF biên dịch)
│   ├── latex/                bản TIẾNG VIỆT (main.tex + iot vie.pdf + ảnh)
│   └── latex eng/            bản TIẾNG ANH  (main.tex + FinalReport.pdf + ảnh)
├── literature/               PDF tham khảo (literature review) + bản trích .txt
├── references/               Mẫu báo cáo / dự án tham khảo (docx, md, pdf)
├── course/                   Tài liệu môn học IOT102 (workshop, đề cương)
├── audit/                    Nhật ký sử dụng AI (AI audit log) + báo cáo đóng góp
└── demo.txt                  Link video demo
```

> **Quan trọng:** mã nguồn POS chính thức nằm trong **`pos/`** (được lấy từ bản mới nhất, có server `app.py` 709 dòng đầy đủ). Toàn bộ tài liệu kỹ thuật chuyên sâu nằm trong **`pos/docs/`** — README này là bản tóm tắt + hướng dẫn nhanh.

---

## 🧱 Kiến trúc hệ thống

```
                          WiFi LAN                     Internet
  +-------------------+              +----------------+            +-----------+
  |  ESP32            |  HTTP poll   |  Server Python |   HTTPS    |  PayOS    |
  |  - OLED SH1106    | -----------> |  - FastAPI     | ---------> |  (cổng    |
  |  - Loa MAX98357A  | <----------- |  - Streamlit   | <--------- |  thanh    |
  |                   |   JSON       |  - SQLite      |  webhook   |  toán)    |
  +-------------------+              +----------------+            +-----------+
        |                                   |
        | hiện QR / đọc tiền                | TV: /tv (trình duyệt)
        ▼                                   ▼
   Khách quét điện thoại            Khách xem số thứ tự đơn
```

ESP32 chạy **dual-core**: Core 0 lo network (poll), Core 1 lo UI/loa → không bị giật khi gọi HTTP. Chi tiết: `pos/docs/08-dual-core-architecture.md`.

---

## ✅ Yêu cầu

### Phần cứng (BOM)
| Linh kiện | Mô tả | Giá tham khảo |
|-----------|-------|---------------|
| ESP32 DevKit | Vi điều khiển + WiFi | ~40–60k ₫ |
| OLED SH1106 128×64 | Màn hình I2C hiện QR | ~30–50k ₫ |
| MAX98357A | Khuếch đại âm thanh I2S + loa 4Ω/3W | ~20–40k ₫ |
| Nguồn 5V / cáp USB-C | Cấp nguồn ESP32 | — |
| PC / laptop (hoặc VPS) | Chạy backend Python | — |

> Tổng phần cứng **< 150k ₫** → "low-cost POS".

### Phần mềm
- **Python 3.10 – 3.11.4** (PayOS SDK 0.1.4 yêu cầu `< 3.11.5`)
- **PlatformIO Core** (CLI) hoặc PlatformIO IDE (VS Code)
- Tài khoản **PayOS** (https://my.payos.vn) để lấy API key
- `git`, `cloudflared` (để tunnel public khi demo)

---

## 🖥️ Cách chạy — Server (backend)

### 1. Cài đặt
```powershell
cd pos\server
py -3.11 -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```
> PayOS SDK 0.1.4 cần Python < 3.11.5. Code chủ yếu gọi PayOS qua REST trực tiếp
> (chỉ mượn hàm ký chữ ký từ SDK) nên miễn nhiễm khi PayOS thêm field mới.

### 2. Cấu hình
Copy mẫu rồi điền key PayOS thật:
```powershell
copy .env.example .env
```
Sửa `pos/server/.env`:
```ini
PAYOS_CLIENT_ID=...
PAYOS_API_KEY=...
PAYOS_CHECKSUM_KEY=...
PUBLIC_BASE_URL=https://your-public-url   # URL công khai backend (VPS / Cloudflare Tunnel)
API_TOKEN=                                  # tùy chọn: bảo vệ API tạo/hủy đơn
BACKEND_URL=http://127.0.0.1:8000
```

### 3. Chạy backend (FastAPI) — cửa sổ 1
```powershell
.\venv\Scripts\activate
uvicorn app:app --host 0.0.0.0 --port 8000
```
- Trang TV cho khách:    `http://<IP-PC>:8000/tv`
- API cho ESP32:         `http://<IP-PC>:8000/api/device/current`

### 4. Chạy quầy thu ngân (Streamlit) — cửa sổ 2
```powershell
.\venv\Scripts\activate
streamlit run cashier.py
```
Mở `http://localhost:8501` → chọn món / nhập tiền → **Tạo đơn**.

---

## 🔌 Cách chạy — Firmware ESP32

### 1. Cấu hình `pos/firmware/include/config.h`
```c
#define WIFI_SSID       "YOUR_WIFI_SSID"            // ← điền WiFi của bạn
#define WIFI_PASS       "YOUR_WIFI_PASSWORD"        // ← điền mật khẩu WiFi
#define SERVER_BASE_URL "http://192.168.1.50:8000"  // ← IP máy chạy backend trong LAN
```
> Kiểm tra IP máy chạy server bằng `ipconfig` (Windows). ESP32 và máy phải **cùng một WiFi/LAN**.

### 2. Đấu dây
**OLED SH1106 (I2C):** VCC→3V3, GND→GND, SDA→GPIO21, SCL→GPIO22

**Loa MAX98357A (I2S):**
| MAX98357A | ESP32 |
|-----------|-------|
| VIN  | 3V3 (hoặc 5V để loa to hơn) |
| GND  | GND |
| GAIN | GND |
| DIN  | GPIO25 |
| BCLK | GPIO26 |
| LRC  | GPIO27 |
| SD   | để trống |

### 3. Nạp firmware
```powershell
cd pos\firmware
# Nạp file âm thanh (LittleFS) — chỉ cần 1 lần / khi đổi file MP3
pio run -t uploadfs
# Nạp firmware
pio run -t upload
# Xem log
pio device monitor -b 115200
```

---

## 🌐 Đưa server ra Internet (webhook PayOS)

PayOS cần gọi vào `PUBLIC_BASE_URL/api/payment/payos-webhook`.

- **Demo nhanh (miễn phí):**
  ```powershell
  cloudflared tunnel --url http://localhost:8000
  ```
  Cloudflare cấp 1 URL tạm — dán vào `PUBLIC_BASE_URL`.
- **Production:** deploy lên VPS (DigitalOcean, Hetzner…) có domain/IP công khai.

Sau đó **đăng ký webhook** trên https://my.payos.vn (hoặc dùng API confirm-webhook):
```
https://<public-của-bạn>/api/payment/payos-webhook
```

---

## 🧭 Cách sử dụng hằng ngày

1. Bật máy chủ: chạy `uvicorn app:app` (backend) + `streamlit run cashier.py` (quầy).
2. Cấp nguồn ESP32 → nó tự nối WiFi, OLED hiện "Sẵn sàng / chờ đơn".
3. Thu ngân tạo đơn trên Streamlit → ESP32 tự vẽ QR, TV hiện số thứ tự.
4. Khách quét QR bằng app ngân hàng, chuyển khoản đúng số tiền.
5. Khi PayOS xác nhận → loa đọc số tiền, OLED báo "THÀNH CÔNG".
6. Đơn tiếp theo được tự động đẩy ra (hàng đợi kiểu số thứ tự quán cafe).

**Trạng thái đơn:** `PENDING` (đang chờ quét) → `PAID` (PayOS xác nhận) hoặc `CANCELLED` (thu ngân hủy).

---

## 🔧 Tham chiếu API

| Method | Path | Mô tả |
|--------|------|-------|
| POST | `/api/orders` | Tạo đơn (body: amount, description, items) |
| GET  | `/api/orders` | Danh sách đơn |
| GET  | `/api/orders/{order_code}` | Chi tiết 1 đơn |
| POST | `/api/orders/{order_code}/cancel` | Hủy đơn |
| POST | `/api/orders/{order_code}/status` | Cập nhật trạng thái đơn |
| POST | `/api/payment/payos-webhook` | Webhook PayOS gọi vào (verify chữ ký) |
| GET  | `/api/device/current` | ESP32: đơn đang chờ để hiện QR |
| GET  | `/api/device/paid-event` | ESP32: đơn vừa PAID (trả 1 lần để phát loa đúng 1 lần) |
| GET  | `/` | Trang chủ / trạng thái |
| GET  | `/tv` | Trang TV hàng đợi |
| GET  | `/q/{queue_no}` | Đơn theo số thứ tự |

> Nếu đặt `API_TOKEN` trong `.env`, mọi request tạo/hủy đơn phải kèm header `x-api-token: <token>`.

---

## 🔊 Đọc số tiền bằng loa

`pos/firmware/data/` chứa các file MP3 tiếng Việt: `mot..chin, muoi_10, muoi, tram, nghin_dong, da_nhan_duoc`. Engine `audio_vn.cpp` tự ghép câu cho số tiền bất kỳ.

- **Đọc tốt:** số tiền là bội số 1.000, dưới 1 triệu (vd 11.000, 35.000, 250.000).
- **Đọc chuẩn hơn các số đặc biệt** — thêm (tùy chọn) vào `pos/firmware/data/`:
  - `lam.mp3` ("lăm") — chữ số 5 ở hàng đơn vị sau chục: 25 = "hai mươi **lăm**"
  - `mot2.mp3` ("mốt") — chữ số 1 sau chục: 21 = "hai mươi **mốt**"
  - `le.mp3` ("lẻ") — 105.000 = "một trăm **lẻ** năm nghìn"
  - `nghin.mp3`, `trieu.mp3`, `khong.mp3`
- Không có các file này vẫn chạy được (fallback gần đúng).

Chi tiết: `pos/docs/05-doc-so-tien.md`.

---

## 🛠️ Xử lý sự cố

| Triệu chứng | Nguyên nhân & cách xử lý |
|-------------|--------------------------|
| ESP32 không nối được server | Khác WiFi/LAN với máy chủ; sai `SERVER_BASE_URL`; tường lửa chặn port 8000 |
| QR hiện nhưng thanh toán không cập nhật | Webhook chưa được PayOS gọi — kiểm tra `PUBLIC_BASE_URL` + đã đăng ký webhook trên my.payos.vn chưa |
| Webhook báo sai chữ ký | Sai `PAYOS_CHECKSUM_KEY` hoặc dữ liệu bị middleware sửa trước khi verify |
| Loa không đọc / đọc sai | Chưa nạp LittleFS (`pio run -t uploadfs`); thiếu MP3 đặc biệt (xem mục trên) |
| OLED trắng | Sai địa chỉ I2C / đấu dây SDA/SCL |

Tham khảo đầy đủ: `pos/docs/06-van-hanh-su-co.md`.

---

## 📚 Tài liệu nghiên cứu

- **`research/latex/`** — bài báo TIẾNG VIỆT (mã nguồn `main.tex` + PDF biên dịch `iot vie.pdf` + ảnh schema/prototype/dashboard).
- **`research/latex eng/`** — bài báo TIẾNG ANH (`main.tex` + `26SU_SE2038_Group2_IOT102_FinalReport.pdf`).
- **`literature/`** — 7 bài báo tham khảo (literature review) về thanh toán QR/IoT + bản trích văn bản `.txt`.
- **`references/`** — mẫu báo cáo dự án IoT (docx/md/pdf) để tham khảo form.
- **`course/`** — tài liệu môn IOT102 (workshop, đề cương RBL).
- **`audit/`** — nhật ký sử dụng AI (AI audit log) + báo cáo đóng góp nhóm — minh bạch sử dụng AI theo yêu cầu môn học.

Biên dịch lại LaTeX (cần TeX Live / MiKTeX, có sẵn `auto_build.bat`):
```powershell
cd research\latex eng
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

---

## 🔐 Bảo mật

- **Không bao giờ commit** file `.env` (chứa API key / checksum key PayOS thật) — đã có `.env.example` làm mẫu. File `.env` đã được `.gitignore`.
- `pos/firmware/include/config.h` trong repo chỉ chứa **giá trị mẫu** (`YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD`). Hãy điền WiFi thật của bạn ở máy cục bộ, **đừng commit** giá trị thật.
- Khi deploy công khai (VPS), **bắt buộc đặt `API_TOKEN`** để bảo vệ API tạo/hủy đơn.

---

## 📄 Giấy phép & ghi nhận

Đồ án học thuật môn **IOT102**. Mã nguồn hệ thống POS tự viết. Các tài liệu trong `literature/` và `references/` là tài liệu tham khảo của bên thứ ba (chỉ dùng cho mục đích học tập).

Công nghệ sử dụng: **ESP32 (Arduino core)**, **PlatformIO**, **U8g2**, **QRCode (ricmoo)**, **ESP32-audioI2S**, **FastAPI**, **Streamlit**, **PayOS**.
