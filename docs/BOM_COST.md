# Giá cam-charm rev A

## 0. Giá chuẩn từ JLCPCB/LCSC (tra API ngày 2026-12-24)

Nguồn: thư viện linh kiện JLCPCB (cùng kho LCSC) — giá thật theo bậc SL, tồn kho thật, đặt được ngay kèm PCB + hàn.
Chạy lại: `python bom/jlc_price.py 5` → `bom/bom_jlc_price.csv` (mã LCSC, MPN, đơn giá, Basic/Extended từng dòng).
Tỉ giá giả định: 1 USD = 26.500 VND, 1 CNY = 3.700 VND.

| Hạng mục | 5 mạch | 50 mạch |
|---|---:|---:|
| Linh kiện trên board (46 dòng, đã gồm hao hụt + MOQ của JLC) | $72.99 | $537.48 |
| PCBA: setup $8 + stencil $1.5 + **20 mã Extended × $3** + 350 mối hàn × $0.0017 | $72.5 | $99 |
| PCB 4 lớp 1.6 mm (bảng giá JLC, board nhỏ) | ~$7 | ~$30 |
| Ship DHL về VN (ước tính) | ~$20 | ~$35 |
| **Cộng phần JLC** | **≈ $172** | **≈ $705** |
| **Mỗi mạch (JLC hàn sẵn)** | **≈ $34.5 ≈ 915k** | **≈ $14 ≈ 375k** |
| + Mua ngoài Taobao: màn 0.96" 4.5 + camera OV2640 ~15 + pin 503450 có PCM ~10 CNY | ≈ 110k | ≈ 100k |
| **TỔNG 1 mạch hoàn chỉnh** | **≈ 1.03 tr** | **≈ 475k** |

Nếu **tự hàn** (chỉ mua linh kiện LCSC + PCB): 5 mạch ≈ $100 → **≈ 640k/mạch** kể cả màn, camera, pin.

Ghi chú:
- Phí Extended ($60) là khoản lớn nhất ở SL 5. Giảm được: tự hàn nút/USB-C/microSD/FPC (−$15…21), đổi 68k, 2.2uF 0402, BAT54WS sang mã Basic.
- MCU ở LCSC $6.09/con (chính hãng ST) — Taobao 21.5 CNY ≈ $3 nhưng không đảm bảo nguồn gốc.
- Tụ tải thạch anh đã sửa trong schematic: HSE C9006 (CL 12 pF) → C42/C43 = 18 pF; LSE C97605 (CL 9 pF) → C44/C45 = 12 pF (cả hai Basic).
- **Phải kiểm trước khi đặt:** FPC C3250121 (KH-FPC0.5-H1.0SMT-24P, cao 1.0 mm, tiếp điểm 2 mặt) — lật cáp là đảo thứ tự chân: phải cắm đúng mặt để chân 1 module trùng pad 1. Footprint USB-C/microSD phải khớp mã chọn.
- Màn, camera, pin: chưa tra được giá Taobao trực tiếp, vẫn là ước tính.

---

# Giá demo cũ — 5 mạch (thegioiic + Taobao)

**Ngày tra:** 2026-12-24 · **Tỉ giá dùng:** 1 CNY = 3.700 VND (ước tính, sửa `RATE` trong script nếu cần)
**Bảng chi tiết từng dòng:** `bom/bom_h750_demo5_cost.csv` (SL/mạch, SL 5 mạch, SL mua theo MOQ, đơn giá, thành tiền, tồn kho).

Nguồn giá:
- **thegioiic.com** — trở, tụ, ferrite, thạch anh, MOSFET, diode, LED, FPC, microSD (giá lẻ có VAT, tra trực tiếp trên site).
- **Taobao** — IC (giá cũ trong BOM) + **màn hình** (tra mới hôm nay).
- **Ước tính** — nút bấm, USB-C 16P, header SWD, BAT54WS, module camera: chưa tra được vì Taobao timeout ở bước cho phép → cần kiểm lại.

## 1. Tổng chi phí 5 mạch (màn 0.96" hiện tại)

| Hạng mục | VND |
|---|---:|
| IC (MCU, flash, sạc, LDO, ESD) | 725.200 |
| Tụ | 126.540 |
| Trở (12 giá trị × MOQ 100 con) | 55.550 |
| Ferrite + thạch anh | 50.160 |
| MOSFET, diode, LED | 111.020 |
| Nút bấm (ước tính) | 75.850 |
| Đầu nối (USB-C, FPC, microSD, SWD) | 50.710 |
| Pin LiPo 503450 | 59.940 |
| Màn 0.96" TFT0961 | 83.250 |
| Module camera OV2640 (ước tính) | 222.000 |
| **Cộng linh kiện** | **1.560.220** |
| PCB 5 pcs | 200.000 |
| Ship Taobao → VN / phí order hộ (ước tính) | 80.000 |
| Dự phòng 10% (hỏng, thiếu, giá lệch) | 184.000 |
| **TỔNG 5 MẠCH** | **≈ 2.024.000** |
| **≈ mỗi mạch** | **≈ 405.000** |

Chưa gồm: stencil (nếu cần), thẻ microSD, vỏ, công hàn.
Không lắp camera thì trừ 222.000 → còn ≈ 1,78 tr / 5 mạch.

## 2. Option màn hình (giá Taobao, 1 con, màn trần/bare)

| Option | Driver | Độ phân giải | Giá 1 con (CNY) | 5 con (VND) | Chênh so với 0.96" |
|---|---|---|---:|---:|---:|
| 1 — 0.96" TFT0961 (đang vẽ) | ST7735S | 80×160 IPS | 4.5 | 83.250 | — |
| 1.8" (1.77") trần | **ST7735S** | 128×160 | 3.6 – 7.9 (thường ~6.5) | ~120.000 | +37.000 |
| **2 — 2.0" trần** | ST7789 | 240×320 | 6.8 – 7.2 | ~130.000 | +47.000 |
| **2 — 2.4" trần IPS** | ST7789 | 240×320 | 7.5 – 8.8 (晶美达/金逸晨 ~7.8) | ~144.000 | +61.000 |
| 2.8" trần | ST7789 | 240×320 | ~10.5 | ~194.000 | +111.000 |
| 2.4" dạng module (có PCB, header) | ST7789 | 240×320 | 12.9 – 15.5 | ~270.000 | chỉ để thử firmware |

Ghi chú:
- Màn **1.8" phổ biến dùng ST7735S, không phải ST7789** — cùng họ lệnh với màn 0.96" hiện tại nên firmware dễ chuyển, nhưng độ phân giải thấp.
- 2.0"/2.4" 320×240 ST7789: các shop 冠辰, 晶美达, 金逸晨, 宜星 (Huệ Châu/Đông Hoản), có tài liệu kỹ thuật. Giá "优惠后/首单价" là giá sau giảm cho khách mới, giá thường cao hơn ~1–2 CNY.
- Đổi sang màn lớn **phải sửa schematic**: FPC khác số chân, đèn nền 3–4 LED song song (~60–80 mA) → tính lại R25 và kiểm dòng Q2; SPI 240×320×16bit cần clock cao hơn (ST7789 tối đa ~62 MHz). Chốt màn theo kích thước cơ khí (xem mục 4-F trong `state.md`).

## 3. Cảnh báo khi đặt hàng thegioiic

- **Hết hàng / không có (0402):** 1uF (mọi điện áp), 12pF, 8.2pF, 2.2uF. Hướng xử lý: mua Taobao, hoặc đổi footprint sang 0603 (0603 1uF 16V Samsung 342đ còn hàng).
- **FPC 24P 0.5mm** hết hàng cả hai loại tiếp điểm → mua Taobao.
- Trở 0402 MOQ 100 con/giá trị → 12 giá trị ≈ 55k, dư nhiều nhưng rẻ. Các giá trị 5.1k, 2k, 68k, 100R, 33R, 20R 0603 chưa xác nhận tồn kho.
- AO3400A/AO3401A ở thegioiic là AOS chính hãng (~3k/con); Taobao rẻ hơn nhiều nếu chấp nhận hàng clone.
- Thạch anh: kiểm CL của mã mua được (NDK 25MHz, FC-135 32.768k) rồi mới chốt tụ tải.

## 4. Giá cần kiểm lại trong BOM cũ

- Hai dòng **RT9013-28GB** có giá 3.3 và 0.11 CNY — một trong hai sai.
- **Pin 503450 1000mAh 3.24 CNY** rẻ bất thường — kiểm có mạch bảo vệ (PCM) và dung lượng thật.
