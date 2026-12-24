# STATE — cam-charm rev A

Bảng theo dõi tiến độ. Chi tiết từng mục xem `docs/OPEN_ISSUES.md` (cùng mã A1, B-U2, F1...).
Cách dùng: đánh `[x]` khi xong, ghi quyết định / nhận xét vào chỗ trống, cập nhật ngày ở dòng dưới.

**Cập nhật lần cuối:** 2026-12-24
**Đang ở bước:** bạn **review schematic** (bản sửa 4 — camera kiểu WeAct, FS_VBUS, nút mới). Màn hình + pin + kích thước vỏ **chưa chốt** (mục 4-F). PCB đã có khung + footprint nhưng **chưa nên xếp / đi dây** cho tới khi review xong — sửa schematic sau đó chỉ cần F8.

## 1. Tiến độ theo cổng (HUONG_DAN_KICAD.md mục 5)

| Cổng | Nội dung | Trạng thái |
|---|---|---|
| 1 | Kiểm tra KiCad (10.0.2), thư viện, lập OPEN_ISSUES | ✅ Xong |
| 2 | Schematic theo sheet, ERC sạch | 🟡 ERC 0 lỗi — **chờ bạn review (mục 2)** |
| 3 | Đối chiếu netlist, xuất PDF | 🟡 `check_netlist.py` KHỚP, `outputs/schematic.pdf` 6 trang — chờ bạn duyệt các thay đổi so với tài liệu (mục 3) |
| 4 | PCB 4 lớp, outline, net class → bạn đặt linh kiện + đi dây | 🟡 Khung SMT + footprint đã đưa sang, xếp ngoài board. Chờ review schematic xong mới layout |
| 5 | DRC, rà decoupling/VCAP/DCMI/USB, gerber | ⬜ Chưa bắt đầu |

Kết quả kiểm tra hiện tại (2026-12-23):
- ERC: 0 lỗi, 0 cảnh báo (`outputs/erc.rpt`).
- Netlist: khớp HUONG_DAN mục 2–4 + các thay đổi mục 3 (`tools/check_netlist.py`).
- DRC + đối chiếu schematic (`outputs/drc.rpt`): 9 linh kiện chưa có footprint (mục 4-B), 4 cảnh báo lỗ định vị (bỏ qua được), 262 ratsnest chưa nối (chưa đi dây).

## 2. Checklist review schematic (`outputs/schematic.pdf`)

Mỗi trang có khung nét đứt theo khối, tiêu đề và ghi chú tiếng Việt. Đánh `[x]` khi đã xem, ghi nhận xét ngay dòng đó.

### Trang 1 — root
- [ ] 5 sheet: power, mcu, camera, storage, ui
- [ ] Bảng test point TP1–TP17 (góc dưới trái): net, điện áp đúng, lưu ý
- [ ] Link kiểm tra: camera OV2640 (Espressif), LCD TFT0961 datasheet + schematic module mẫu, STM32H750 datasheet

### Trang 2 — power
- [ ] Khối 1 USB-C: CC1/CC2 5.1k xuống GND, D+/D- qua U8 USBLC6, VBUS có PWR_FLAG + TP1
- [ ] Khối 2 sạc MCP73831: PROG **2k (≈ 500 mA)**, LED D2 + R20 1k từ VBUS
- [ ] Khối 3 pin + đo pin: J6, TP2; **Q4 AO3401 (high-side) + Q5 AO3400** ngắt cầu chia **R18/R19 100k/100k**, R30 100k giữ Q4 tắt, BAT_MEAS_EN = PA1, C18 100nF
- [ ] Khối 4 power path: D3 B5819W (VBUS → VSYS), Q3 AO3401 (pin → VSYS, cổng = VBUS, R17 100k), TP3
- [ ] Khối 5 3V3 nguồn mềm: U4 AP2112K; EN = **D5 BAT54C** (PWR_KEY hoặc PWR_HOLD), R14 100k kéo xuống, **R33 0R DNP** (luôn bật khi debug), nhãn PWR_EN, TP4
- [ ] Khối 6 LDO camera: U5 RT9013-28 (2V8_CAM = AVDD + DOVDD, TP5), U6 RT9013-15 (DVDD_CAM 1.5 V, TP6), EN nối VIN
- [ ] Khối 7 RTC: U7 HT7533 → RTC_3V3 → **R29 0R** → VBAT_MCU (TP7); option D4 BAT54WS + C46 supercap (DNP)
- [ ] Khối 8 GND: PWR_FLAG + TP10

### Trang 3 — mcu
- [ ] U1A POWER: 5 VDD chung bus 3V3; VBAT = VBAT_MCU; VDDA + VREF+ = VDDA; VCAP1/VCAP2; 5 VSS + VSSA về GND
- [ ] Decoupling 3V3: C1–C6 100nF, C34 4.7uF, C9 100nF, C24 1uF
- [ ] VDDA: FB1 + C7/C8 100nF + C22/C23 1uF; VCAP: C32/C33 2.2uF + TP8/TP9; C10 cho VBAT
- [ ] U1B SYSTEM: HSE Y1 25 MHz + C42/C43 12pF; LSE Y2 32.768 kHz + C44/C45 8.2pF; NRST (C11 + SW7); BOOT0 (R1 10k + SW6 lên 3V3); SWDIO/SWCLK/USB_DM/USB_DP
- [ ] J5 SWD 5 chân: 3V3, SWDIO, SWCLK, NRST, GND
- [ ] Pogo TP11–TP17: VSYS, GND, PWR_EN, 3V3, SWDIO, SWCLK, NRST
- [ ] U1F: mọi chân GPIO không dùng có dấu X (no-connect)

### Trang 4 — camera
- [ ] U1C: D0..D7 = PC6, PC7, PE0, PE1, PE4, PD3, PE5, PE6; HSYNC PA4, VSYNC PB7, PIXCLK PA6, MCO1 PA8, SCL PB8, SDA PB9, PWDN PD0, RESET PD1
- [ ] J2 FPC 24 chân: **đối chiếu với link Espressif (đánh số ngược: chân n = chân 25−n)** và module thật
- [ ] AVDD = 2V8_CAM qua FB2 + C15/C40; DVDD_CAM (1.5 V) + C16; DOVDD = **2V8_CAM** qua R27 0R + C17
- [ ] Pull-up lên 2V8_CAM: R4/R5 4.7k (I2C), R2/R3 10k (RESET/PWDN); XCLK qua R23 33R
- [ ] Khối AF: U9 RT9013-28 → AF_2V8; JP2 (chân 23) / JP3 (chân 24) mặc định hở

### Trang 5 — storage
- [ ] U2 W25Q64: CLK/IO0–IO3/NCS, R28 10k kéo NCS lên, C12
- [ ] J4 microSD: D0–D3, CMD, CLK qua R24 33R, DETECT; pull-up R9–R13 47k; C13/C39
- [ ] U1D: QSPI PB2, PB6, PD11, PD12, PE2, PD13; SDMMC1 PC8–PC12, PD2; DETECT PD4

### Trang 6 — ui
- [ ] J3 LCD TFT0961: chân theo datasheet (1 TP0 · 2 TP1 · 3 SDA · 4 SCL · 5 RS · 6 RESET · 7 CS · 8 GND · 9 IM1 · 10 VCC · 11 LEDK · 12 LEDA · 13 GND); chân 1/2/9 để trống
- [ ] Đèn nền: 3V3 → R25 **20R** → LEDA; LEDK → Q2 (cổng R22 100R từ PE10, R16 100k)
- [ ] 5 nút: SW1 POWER/OK (VSYS → PWR_KEY, R34 47k / R35 100k → PA3, C48), SW2 SHUTTER PC0, SW3 UP PC1, SW4 DOWN PC5, SW5 PLAY PA2; tụ C19/C20/C21/C47
- [ ] LED flash: VSYS → R26 10R → D1 → Q1 (cổng R21 100R từ PA0, R15 100k)
- [ ] U1E: SPI4 PE12/PE14, CS PE11, DC PE13, RST PE9, BL PE10; nút; FLASH_EN PA0; BAT_ADC PC4; BAT_MEAS_EN PA1; PWR_HOLD PA5

## 3. Thay đổi so với HUONG_DAN_KICAD.md — cần bạn duyệt

Tài liệu gốc chưa được sửa. Duyệt xong mình cập nhật HUONG_DAN theo.

- [ ] **F1** STM32 chia 6 unit (symbol `cam-charm:STM32H750VBTx_Split`), tên chân kèm chức năng
- [ ] **F2** Đo pin qua FET: Q4/Q5, R30–R32, cầu chia 1M/1M → 100k/100k, chân mới PA1 BAT_MEAS_EN
- [ ] **F3** VBAT MCU tách qua R29 0R; option giữ giờ D4 + C46 (DNP)
- [ ] **F5** LCD: pinout TFT0961 thật, R25 15R → 20R, VCC 3V3 (định mức 2.8V)
- [ ] **F6** Nút bấm chuyển từ sheet mcu sang ui
- [ ] **F8** 5 nút kiểu Charmera: BTN_MODE/BTN_NEXT đổi tên BTN_UP/BTN_DOWN, thêm BTN_PLAY (PA2); bỏ công tắc gạt SW6
- [ ] **F9** Nguồn mềm: SW1 + D5 BAT54C + R33 (DNP) + R34/R35 + C48, chân PA3 BTN_POWER, PA5 PWR_HOLD
- [ ] **F10** Test point TP1–TP17 (TP11–TP17 pogo nạp mạch)
- [ ] **F12** Camera giống WeAct: DOVDD + pull-up I2C/RESET/PWDN lên **2V8_CAM** (trước 3V3), U6 **RT9013-15** (DVDD 1.5 V), thêm U9 RT9013-28 (AF_2V8) + **JP2/JP3** nối chân 23/24 cho OV5640-AF (mặc định hở)
- [ ] **F13** **PA9 = FS_VBUS**: VBUS → R36 68k / R37 100k + C51 → PA9 (≈ 3.0 V). Firmware tắt VBUS sensing phần cứng, đọc PA9 bằng GPIO/EXTI
- [ ] **F14** SW6 BOOT0 → **JP1** (2 pad, chập nhíp); SW7 RESET → KMR2 nhấn từ trên; SW1/SW3/SW4/SW5 → PTS810 nút bề mặt mặt trước; SW2 SHUTTER giữ EVQ-P7C nhấn cạnh
- [ ] **F16** Pin **503450 1000 mAh**: R8 5.1k → **2k** (sạc ≈ 500 mA = 0.5C)
- [ ] **F17** **Tự bật khi cắm USB**: VBUS → C52 2.2uF → (R38 100k) → D6 BAT54WS → PWR_EN, xung ≈ 0.2 s. Firmware: thấy FS_VBUS = 1 → giữ PA5 hoặc thả để chỉ sạc
- [x] **F15** Q3 power path: đã kiểm tra chiều D/S (D = pin, S = VSYS, diode thân pin → VSYS) — đúng, chỉ thêm chữ D/S + ghi chú

## 4. Quyết định còn mở

### A. Tài liệu ↔ datasheet

- [ ] **A1** — LQFP100 không có VDD33USB: giữ hay bỏ C9/C24? — **Quyết định:** 
- [ ] **A2** — C6 dư (5 chân VDD, 6 tụ): giữ làm decoupling thêm? — **Quyết định:** 
- [x] **A3** — R2/R3 kéo RESET/PWDN lên **2V8_CAM** (= DOVDD, giống WeAct) — 2026-12-24
- [x] **A4** — USBLC6: chỉ lưu ý đi dây xuyên pad khi layout (không cần quyết)

### B. Linh kiện cần mã hàng / footprint

9 linh kiện **chưa có footprint** (chưa sang PCB): J1, J2, J4, J6, U2, Y1, Y2, D1, C46.

| | Ref | Cần gì | Mã hàng / footprint bạn chọn |
|---|---|---|---|
| [ ] | U2 W25Q64JVSSIQ | Xác nhận footprint SOIC-8 208mil | |
| [ ] | Y1 25MHz | Mã hàng + CL → tính lại C42/C43 | |
| [ ] | Y2 32.768kHz | Mã hàng + CL (≤ 7pF, ESR thấp) → tính lại C44/C45 | |
| [ ] | D1 LED flash | Mã hàng + dòng định mức → kiểm tra R26 | |
| [ ] | SW1–SW7 nút | SW2 EVQ-P7C (cạnh), SW1/3/4/5 PTS810 (mặt trước), SW7 KMR2 (RESET) — đối chiếu vỏ | |
| [ ] | J1 USB-C 16p | Mã chính xác | |
| [ ] | J2 FPC 24p | Tiếp xúc trên/dưới. Pinout đã đối chiếu WeAct V12 (khớp) | |
| [ ] | J3 LCD 0.96" | Bản vẽ TFT0961 đã có — xác nhận LCD bạn mua đúng loại (chữ in trên FPC) | |
| [ ] | J4 microSD | Mã hàng + kiểu chân detect | |
| [ ] | J6 pad pin | Kích thước pad | |
| [ ] | C46 supercap | Chỉ cần nếu lắp option RTC (D6) | |

### C. Symbol tự tạo

- [ ] **C1** — RT9013 (U5, U6): đối chiếu chân với datasheet Richtek — **Kết quả:** 
- [x] **C2** — U6 = RT9013-**15** (1.5 V, giống WeAct, cần cho OV5640). Bản chỉ OV2640: lắp RT9013-13 (OV2640 DVDD 1.24–1.36 V) — 2026-12-24
- [ ] **C3** — LCD TFT0961 (J3): in footprint 1:1 so với FPC thật — **Kết quả:** 

### D. Câu hỏi thiết kế

- [x] **D1** — Test point — có TP1–TP17 (2026-12-23)
- [x] **D2** — Pull-up QSPI_NCS (R28 10k) — đã thêm 2026-12-23
- [ ] **D3** — 3V3 tụt khi pin < ~3.6V (AP2112K dropout): chấp nhận? — **Quyết định:** 
- [ ] **D4** — Dòng rò khi tắt: ~2.5µA (U7) + rò D5/R14 — cầu chia pin đã có FET ngắt — chấp nhận? — **Quyết định:** 
- [x] **D5** — EN U4 có R14 kéo xuống — OK
- [ ] **D6** — Lắp option giữ giờ RTC (D4 + C46 supercap)? (F3) — **Quyết định:** 
- [ ] **D7** — LCD VCC chạy 3V3 (định mức 2.8V) như module mẫu? (F5) — **Quyết định:** 
- [x] **D8** — 5 nút như Kodak Charmera, nút POWER nguồn mềm — 2026-12-23
- [ ] **D9** — Debug bằng ST-Link: reset làm PA5 thả → mất nguồn. Hàn R33 cho bản debug? — **Quyết định:** 

### F. Cơ khí / màn / pin (mở 2026-12-24)

- [ ] **M1** — Màn: định dùng 1.3" 240×240 ST7789V (MX-013NS18HFH-N02) nhưng **chưa chốt** — bạn báo sau. Cần datasheet (pinout FPC, đèn nền: số LED / Vf / If → tính lại R25/Q2)
- [x] **M2** — Pin **503450** (5 × 34 × 50 mm, 1000 mAh, có PCM), R8 = 2k — 2026-12-24
- [ ] **M3** — Kích thước vỏ: đủ chứa màn 1.3" + nút mặt trước; SHUTTER ở cạnh. Viền PCB 55 × 21.5 mm hiện tại **không còn hợp** → vẽ lại outline khi có kích thước

### E. PCB

- [x] **E0** — Viền 55 × 21.5 mm R2.5 theo vỏ CharmCam 58 × 24.5; khung SMT (rail 5 mm, 4 tab mouse-bite, 3 fiducial, 4 lỗ 1.152 mm); footprint đã đưa sang — 2026-12-23
- [ ] **E1** — Bề dày board: 1.6 / 1.2 / 1.0 mm — **Chọn:** 
- [ ] **E2** — Nhà in mạch + stackup → tính lại cặp vi sai USB 90Ω — **Chọn:** 
- [ ] **E3** — Làm bản debug rev A 70×35 trước? — **Quyết định:** 
- [ ] **E4** — Chỉnh vị trí ống kính / LCD / USB-C / nút theo vỏ thật; dời tab bẻ nếu trùng nút POWER/SHUTTER ở cạnh trên
- [ ] **E5** — Gán footprint 9 linh kiện ở mục B rồi F8; đặt linh kiện, đi dây, nhấn B đổ đồng; cụm pogo TP11–TP17 đưa xuống mặt B (phím F), giữ bước 2.54 mm
- [ ] **E6** — DRC sạch, rà decoupling/VCAP/DCMI/USB (cổng 5)
- [ ] **E7** — Đo 2V8 / DVDD / DOVDD trên board trước khi cắm module camera
- [ ] **E8** — Ghép panel nhiều board (≥ 70 × 70 mm cho SMT) sau khi layout xong

## 5. Nhật ký thay đổi

| Ngày | Thay đổi |
|---|---|
| 2026-12-23 | Tạo schematic 5 sheet, ERC 0 lỗi, netlist khớp mục 2–4 |
| 2026-12-23 | PCB 4 lớp, viền CharmCam 55×21.5 mm, net class |
| 2026-12-23 | Nối dây theo khối; thêm R28 (QSPI_NCS pull-up), TP1–TP7 |
| 2026-12-23 | Tổ chức lại thư mục, đưa lên GitHub (public) |
| 2026-12-23 | Sửa 2: MCU chia 6 unit, ký hiệu nguồn + khung khối, FET đo pin (PA1), RTC option, bảng TP, nút cạnh EVQ-P7C, LCD TFT0961 thật + footprint, link pinout camera |
| 2026-12-24 | Sửa 5: pin 503450 (R8 2k ≈ 500 mA), tự bật khi cắm USB (C52/R38/D6 → PWR_EN) |
| 2026-12-24 | Sửa 4 (sửa trực tiếp .kicad_sch, giữ các chỉnh tay trong KiCad): camera nguồn kiểu WeAct (DOVDD 2V8, DVDD 1.5 V, AF U9 + JP2/JP3), PA9 FS_VBUS (R36/R37/C51), BOOT0 → pad JP1, RESET KMR2, nút mặt trước PTS810, ghi chú D/S cho Q3 |
| 2026-12-23 | Sửa 3: gộp lại 5 sheet (unit MCU nằm trên sheet ngoại vi), 5 nút Charmera + nguồn mềm (D5, PA3, PA5), TP1–TP17 đánh số liên tục + cụm pogo, khung SMT, footprint đưa sang PCB |
