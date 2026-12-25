# STATE — cam-charm rev A

Bảng theo dõi tiến độ. Chi tiết từng mục xem `docs/OPEN_ISSUES.md` (cùng mã A1, B-U2, F1...).
Cách dùng: đánh `[x]` khi xong, ghi quyết định / nhận xét vào chỗ trống, cập nhật ngày ở dòng dưới.

**Cập nhật lần cuối:** 2026-12-24
**Đang ở bước:** bạn **review schematic một lượt** (bản sửa 12 — xem `outputs/schematic.pdf` xuất 2026-12-24 21:33). Màn hình + kích thước vỏ **chưa chốt** (mục 4-F). PCB tạm 80 × 60 mm + khung bẻ để xếp thử; **chưa F8** các sửa 8–12 (FB3/FB4, C53–C55, TP18, J7, footprint J2 mới).

> ⚠️ Mở KiCad: đóng Schematic/PCB Editor **không Save** rồi mở lại để nạp bản trên đĩa — Save bản cũ đang mở sẽ ghi đè các sửa 8–12. Backup từng bước ở `backup/sch_*`, `backup/pcb_*`.

## 1. Tiến độ theo cổng (HUONG_DAN_KICAD.md mục 5)

| Cổng | Nội dung | Trạng thái |
|---|---|---|
| 1 | Kiểm tra KiCad (10.0.2), thư viện, lập OPEN_ISSUES | ✅ Xong |
| 2 | Schematic theo sheet, ERC sạch | 🟡 ERC 0 lỗi (8 cảnh báo lib_symbol_mismatch) — **chờ bạn review (mục 2)** |
| 3 | Đối chiếu netlist, xuất PDF | 🟡 `outputs/schematic.pdf` 6 trang (2026-12-24) — chờ bạn duyệt thay đổi so với tài liệu (mục 3). `check_netlist.py` chưa cập nhật theo sửa 6–12 |
| 4 | PCB 4 lớp, outline, net class → bạn đặt linh kiện + đi dây | 🟡 Board **50 × 34 mm R2.5** (chốt 2026-12-25, theo pin 503450) + khung bẻ 64 × 48, khung gợi ý màn/ống kính/flash trên Dwgs.User (6 tab mouse-bite, TH1–4, FID1–3). Cần F8 rồi mới xếp |
| 5 | DRC, rà decoupling/VCAP/DCMI/USB, gerber | ⬜ Chưa bắt đầu |

Kết quả kiểm tra hiện tại (2026-12-24 21:33):
- ERC: 0 lỗi, 8 cảnh báo `lib_symbol_mismatch` (U1, U3, J2 — bản nhúng lệch thư viện do Save trong KiCad; vô hại, hết khi "Update symbols from library") — `outputs/erc.rpt`.
- DRC (`outputs/drc.rpt`): 36 lệch schematic↔PCB (**chưa F8**), 7 linh kiện chưa có footprint (mục 4-B), 6 cảnh báo footprint mouse-bite/lỗ định vị (bỏ qua được), 329 ratsnest (chưa đi dây).

## 2. Checklist review schematic (`outputs/schematic.pdf`)

Mỗi trang có khung nét đứt theo khối, tiêu đề và ghi chú tiếng Việt. Đánh `[x]` khi đã xem, ghi nhận xét ngay dòng đó.

### Trang 1 — root
- [ ] 5 sheet: power, mcu, camera, storage, ui
- [ ] Bảng test point **TP1–TP18** (góc dưới trái): net, điện áp, lưu ý — TP18 = OV_STROBE (mới)
- [ ] Link kiểm tra: camera = **WeAct V12 trang 03-DCMI** (`docs/ref/STM32H7xx SchDoc V12.pdf`), LCD TFT0961 datasheet + schematic module mẫu, STM32H750 datasheet

### Trang 2 — power
- [ ] Khối 1 USB-C: CC1/CC2 5.1k xuống GND, D+/D- qua U8 USBLC6, VBUS có PWR_FLAG + TP1
- [ ] Khối 2 sạc MCP73831: PROG **2k (≈ 500 mA)**, LED D2 + R20 1k từ VBUS
- [ ] Khối 3 pin + đo pin: J6, TP2; **Q4 AO3401 (high-side) + Q5 AO3400** ngắt cầu chia **R18/R19 100k/100k**, R30 100k giữ Q4 tắt, BAT_MEAS_EN = PA1, C18 100nF
- [ ] Khối 4 power path: D3 B5819W (VBUS → VSYS), Q3 AO3401 (pin → VSYS, cổng = VBUS, R17 100k), TP3
- [ ] Khối 5 3V3 nguồn mềm: U4 **buck TLV62569DBVR** (L1 2.2uH CD53 thegioiic, R39 100k / R40 22k → 3.33 V, C56 33pF, C29 10uF vào, C38 10uF ra); EN = **D5 BAT54C** (PWR_KEY hoặc PWR_HOLD), R14 100k kéo xuống, **R33 0R DNP** (luôn bật khi debug), nhãn PWR_EN, TP4
- [ ] Tự bật khi cắm USB: VBUS → C52 2.2uF → R38 100k → D6 BAT54WS → PWR_EN
- [ ] Khối 6 LDO camera: U5 RT9013-28 (2V8_CAM = AVDD + DOVDD, TP5), U6 RT9013-15 (DVDD_CAM 1.5 V, TP6), EN nối VIN
- [ ] Khối 7 RTC: U7 HT7533-1 → RTC_3V3 → **R29 0R** → VBAT_MCU (TP7); option D4 BAT54WS + C46 supercap (DNP)
- [ ] Khối 8 GND: PWR_FLAG + TP10

### Trang 3 — mcu
- [ ] U1A POWER: 5 VDD chung bus 3V3; VBAT = VBAT_MCU; VDDA + VREF+ = VDDA; VCAP1/VCAP2; 5 VSS + VSSA về GND
- [ ] Decoupling 3V3: C1–C6 100nF, C34 4.7uF, C9 100nF, C24 1uF
- [ ] VDDA: FB1 + C7/C8 100nF + C22/C23 1uF; VCAP: C32/C33 2.2uF + TP8/TP9; C10 cho VBAT
- [ ] U1B SYSTEM: HSE Y1 25 MHz CL12pF + C42/C43 **18pF**; LSE Y2 32.768 kHz CL9pF + C44/C45 **12pF**; NRST (C11 + SW7 KMR2); BOOT0 (R1 10k + **JP1** pad lên 3V3); SWDIO/SWCLK/USB_DM/USB_DP
- [ ] U1B **PA9 = FS_VBUS** ngay dưới PA11/PA12 (mới chuyển từ U1F); cầu chia R36 68k / R37 100k + C51 cùng khung
- [ ] J5 SWD 5 chân: 3V3, SWDIO, SWCLK, NRST, GND
- [ ] Pogo TP11–TP17: VSYS, GND, PWR_EN, 3V3, SWDIO, SWCLK, NRST
- [ ] **U1F → J7** header 2×16 2.54 mm: 1/31 = 3V3, 2/32 = GND, 3–30 = 28 GPIO (PA7 PA10 PA15 · PB0 PB1 PB3 PB4 PB5 PB10–PB15 · PC2_C PC3_C PC13 · PD5 PD6 PD8 PD9 PD10 PD14 PD15 · PE3 PE7 PE8 PE15). Không còn chân NC

### Trang 4 — camera
- [ ] U1C: D0..D7 = PC6, PC7, PE0, PE1, PE4, PD3, PE5, PE6; HSYNC PA4, VSYNC PB7, PIXCLK PA6, MCO1 PA8, SCL PB8, SDA PB9, PWDN PD0, RESET PD1, **OV_STROBE PD7** (mới)
- [ ] J2 FPC 24 chân (**C3250121** KH-FPC0.5-H1.0, 2 mặt) — tên chân = WeAct: 1 STROBE, 2 AGND, 3 SIO_D … 23/24 AF_VCC/AF_GND; 25/26 SHIELD (cạnh phải) → GND. Kẹp 2 mặt: **lật cáp là đảo chân 1↔24**
- [ ] Khung "DC Blocking" — mỗi rail một hàng:
  - [ ] 2V8_CAM → FB2 → C15 100nF + C40 10uF → CAM_AVDD
  - [ ] DVDD_CAM → C16 100nF → **FB3** → C53 10uF + C54 100nF → CAM_DVDD (J2.10)
  - [ ] 2V8_CAM → R27 0R → C17 100nF + **C55 1uF** → CAM_DOVDD
  - [ ] CAM_AGND (J2.2) → **FB4** → GND
- [ ] Pull-up lên 2V8_CAM: R4/R5 4.7k (I2C), R2/R3 10k (RESET/PWDN); XCLK = MCO1 qua R23 33R
- [ ] OV_STROBE: J2.1 → TP18 + PD7 (đọc / ngắt EXTI7 theo lúc phơi sáng)
- [ ] Khối AF: U9 RT9013-28 → AF_2V8; JP2 (chân 23) / JP3 (chân 24) mặc định hở
- [ ] Khác WeAct có chủ ý: PWDN kéo **lên** (camera tắt mặc định), RESET bằng GPIO PD1, pull-up I2C lên 2V8 (WeAct 3V3), LDO RT9013 (WeAct XC6206)

### Trang 5 — storage
- [ ] U2 W25Q64: CLK/IO0–IO3/NCS, R28 10k kéo NCS lên, C12
- [ ] J4 microSD: D0–D3, CMD, CLK qua R24 33R, DETECT; pull-up R9–R13 47k; C13/C39
- [ ] U1D: QSPI PB2, PB6, PD11, PD12, PE2, PD13; SDMMC1 PC8–PC12, PD2; DETECT PD4

### Trang 6 — ui
- [ ] J3 LCD TFT0961: chân theo datasheet (1 TP0 · 2 TP1 · 3 SDA · 4 SCL · 5 RS · 6 RESET · 7 CS · 8 GND · 9 IM1 · 10 VCC · 11 LEDK · 12 LEDA · 13 GND); chân 1/2/9 để trống — **cáp hàn 0.7 mm**, đổi khi chốt màn (M1/M4)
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
- [ ] **F13** **PA9 = FS_VBUS**: VBUS → R36 68k / R37 100k + C51 → PA9 (≈ 3.0 V). Giữ VBUS sensing phần cứng (PA9 = USB_OTG_FS_VBUS); bring-up kiểm `BSVLD` lên 1 khi cắm — không nhận thì đổi PA9 sang GPIO_EXTI9 (xem G5)
- [ ] **F14** SW6 BOOT0 → **JP1** (2 pad, chập nhíp); SW7 RESET → KMR2 nhấn từ trên; SW1/SW3/SW4/SW5 → PTS810 nút bề mặt mặt trước; SW2 SHUTTER giữ EVQ-P7C nhấn cạnh
- [ ] **F16** Pin **503450 1000 mAh**: R8 5.1k → **2k** (sạc ≈ 500 mA = 0.5C)
- [ ] **F17** **Tự bật khi cắm USB**: VBUS → C52 2.2uF → (R38 100k) → D6 BAT54WS → PWR_EN, xung ≈ 0.2 s. Firmware: thấy FS_VBUS = 1 → giữ PA5 hoặc thả để chỉ sạc
- [ ] **F18** J2 theo **WeAct V12** (bỏ tham chiếu Espressif): chân 1 STROBE, 23/24 AF_VCC/AF_GND, 25/26 SHIELD → GND; kẹp **C3250121** KH-FPC0.5-H1.0 (cao 1.0 mm, 2 mặt), footprint từ EasyEDA
- [ ] **F19** Camera đủ như WeAct: STROBE → TP18 + **PD7** (EXTI7), AGND qua FB4, DVDD qua FB3 + C53/C54, DOVDD thêm C55
- [ ] **F20** PA9 về U1B; GPIO trống ra **J7 2×16 2.54 mm** (hàn tay / DNP)
- [x] **F15** Q3 power path: đã kiểm tra chiều D/S (D = pin, S = VSYS, diode thân pin → VSYS) — đúng, chỉ thêm chữ D/S + ghi chú

## 4. Quyết định còn mở

### A. Tài liệu ↔ datasheet

- [ ] **A1** — LQFP100 không có VDD33USB: giữ hay bỏ C9/C24? — **Quyết định:** 
- [ ] **A2** — C6 dư (5 chân VDD, 6 tụ): giữ làm decoupling thêm? — **Quyết định:** 
- [x] **A3** — R2/R3 kéo RESET/PWDN lên **2V8_CAM** (= DOVDD, giống WeAct) — 2026-12-24
- [x] **A4** — USBLC6: chỉ lưu ý đi dây xuyên pad khi layout (không cần quyết)

### B. Linh kiện cần mã hàng / footprint

7 linh kiện **chưa có footprint** (chưa sang PCB): J4, J6, U2, Y1, Y2, D1, C46.

| | Ref | Cần gì | Mã hàng / footprint bạn chọn |
|---|---|---|---|
| [ ] | U2 W25Q64JVSSIQ | Xác nhận footprint SOIC-8 208mil | |
| [ ] | Y1 25MHz | Đã chọn C9006 CL12pF → C42/C43 18pF — **còn gán footprint** 3225 4 chân | C9006 |
| [ ] | Y2 32.768kHz | Đã chọn C97605 CL9pF → C44/C45 12pF — **còn gán footprint** | C97605 |
| [ ] | D1 LED flash | Mã hàng + dòng định mức → kiểm tra R26 | |
| [ ] | SW1–SW7 nút | SW2 EVQ-P7C (cạnh), SW1/3/4/5 PTS810 (mặt trước), SW7 KMR2 (RESET) — đối chiếu vỏ | |
| [ ] | J1 USB-C 16p | Mã chính xác | |
| [x] | J2 FPC 24p | C3250121 KH-FPC0.5-H1.0 (2 mặt), footprint `cam-charm:FPC-SMD_24P-P0.50_KH-…` — in 1:1 kiểm | C3250121 |
| [ ] | J7 GPIO 2×16 | Header 2.54 mm — giữ hay DNP khi thu board về cỡ vỏ | |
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
- [x] **D3** — 3V3: đổi AP2112K → **buck TLV62569** (2 A, 100% duty): tải 3V3 450–650 mA làm LDO nóng 0.4–0.6 W, tụt áp khi pin < 3.5 V — 2026-12-24
- [ ] **D4** — Dòng rò khi tắt: ~2.5µA (U7) + rò D5/R14 — cầu chia pin đã có FET ngắt — chấp nhận? — **Quyết định:** 
- [x] **D5** — EN U4 có R14 kéo xuống — OK
- [ ] **D6** — Lắp option giữ giờ RTC (D4 + C46 supercap)? (F3) — **Quyết định:** 
- [ ] **D7** — LCD VCC chạy 3V3 (định mức 2.8V) như module mẫu? (F5) — **Quyết định:** 
- [x] **D8** — 5 nút như Kodak Charmera, nút POWER nguồn mềm — 2026-12-23
- [ ] **D9** — Debug bằng ST-Link: reset làm PA5 thả → mất nguồn. Hàn R33 cho bản debug? — **Quyết định:** 

### F. Cơ khí / màn / pin (mở 2026-12-24)

- [ ] **M1** — Màn: định dùng 1.3" 240×240 ST7789V (MX-013NS18HFH-N02) nhưng **chưa chốt** — bạn báo sau. Cần datasheet (pinout FPC, đèn nền: số LED / Vf / If → tính lại R25/Q2)
- [x] **M2** — Pin **503450** (5 × 34 × 50 mm, 1000 mAh, có PCM), R8 = 2k — 2026-12-24
- [ ] **M3** — Kích thước vỏ: đủ chứa màn 1.3" + nút mặt trước; SHUTTER ở cạnh. PCB đang **tạm 80 × 60 mm** để xếp thử → vẽ lại outline + khung bẻ khi có kích thước (`tools/edit_pcb_frame.py`, sửa BW/BH)
- [ ] **M4** — Màn chốt xong: chọn loại **cáp cắm 0.5 mm** để dùng kẹp cùng dòng KH-FPC0.5-H1.0 (8P C3250113 · 10P C3250114 · 12P C3250115 · 18P C3250118)

### E. PCB

- [x] **E0** — ~~Viền 55 × 21.5 mm~~ → ~~80 × 60~~ → **50 × 34 mm R2.5** (2026-12-25; `tools/edit_pcb_frame.py` + `tools/edit_pcb_guides.py`) — trước đó tạm 80 × 60 mm R2.5 + khung bẻ 94 × 74 mm (rãnh 2, rail 5, 6 tab mouse-bite, 3 fiducial, 4 lỗ 1.152 mm) — 2026-12-24
- [ ] **E0b** — **F8** sau khi review schematic (đưa FB3/FB4, C53–C55, TP18, J7, footprint J2 KH, **U4 buck + L1/R39/R40/C56** sang PCB; vòng C29–U4–L1–C38 ngắn, dây FB tránh L1; L1 CD53 **không bọc** → đặt xa J2 camera, Y1/Y2)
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
| 2026-12-23 | Nối dây theo khối; thêm R28 (QSPI_NCS pull-up), TP1–TP7 |
| 2026-12-23 | Tổ chức lại thư mục, đưa lên GitHub (public) |
| 2026-12-23 | PCB 4 lớp, viền CharmCam 55×21.5 mm, net class |
| 2026-12-23 | Sửa 2: MCU chia 6 unit, ký hiệu nguồn + khung khối, FET đo pin (PA1), RTC option, bảng TP, nút cạnh EVQ-P7C, LCD TFT0961 thật + footprint, link pinout camera |
| 2026-12-23 | Sửa 3: gộp lại 5 sheet (unit MCU nằm trên sheet ngoại vi), 5 nút Charmera + nguồn mềm (D5, PA3, PA5), TP1–TP17 đánh số liên tục + cụm pogo, khung SMT, footprint đưa sang PCB |
| 2026-12-24 | Sửa 4 (sửa trực tiếp .kicad_sch, giữ các chỉnh tay trong KiCad): camera nguồn kiểu WeAct (DOVDD 2V8, DVDD 1.5 V, AF U9 + JP2/JP3), PA9 FS_VBUS (R36/R37/C51), BOOT0 → pad JP1, RESET KMR2, nút mặt trước PTS810, ghi chú D/S cho Q3 |
| 2026-12-24 | Sửa 5: pin 503450 (R8 2k ≈ 500 mA), tự bật khi cắm USB (C52/R38/D6 → PWR_EN) |
| 2026-12-24 | Sửa 6: J2 theo WeAct — đổi tên chân 1/23/24 (STROBE, AF_VCC, AF_GND), thêm MP → GND, footprint Jushuo AFC07-S24FCA-00 (C262567), bỏ ghi chú Espressif |
| 2026-12-24 | Sửa 7: J2 đổi kẹp KH-FPC0.5-H1.0SMT-24P (C3250121, cao 1.0 mm, 2 mặt), footprint từ EasyEDA, tai giữ pad 25/26 → GND |
| 2026-12-24 | PCB: bỏ khung SMT cũ (TH1–4, FID1–3, MB1–4), viền tạm **80 × 60 mm** (89,42.25)–(169,102.25) để xếp linh kiện; khung SMT làm lại sau (`tools/edit_pcb_outline.py`) |
| 2026-12-24 | Sửa 8: camera đủ như WeAct — J2.1 STROBE → TP18, AGND qua FB4, DVDD qua FB3 + C53 10uF/C54 100nF, DOVDD thêm C55 1uF; bảng TP thêm TP18 |
| 2026-12-24 | Sửa 9: OV_STROBE → PD7 (chân 88, EXTI7) + TP18; `.ioc` PD7 = GPIO_Input OV_STROBE |
| 2026-12-24 | PCB: board **80 × 60 mm R2.5** + khung bẻ 94 × 74 mm (rãnh 2 mm, rail 5 mm, 6 tab mouse-bite MB1–6, TH1–4, FID1–3) — `tools/edit_pcb_frame.py` |
| 2026-12-24 | Sửa 10: chân 88 PD7 chuyển từ U1F SPARE sang U1C CAMERA (thấy OV_STROBE ngay trên sheet camera) |
| 2026-12-24 | Sửa 11: sheet camera dễ nhìn — khung nguồn 4 hàng theo rail (AVDD / DVDD gộp C16+FB3 / DOVDD gộp C55 / AGND), cột phải pull-up · XCLK · STROBE; J2 chân SHIELD sang cạnh phải; netlist không đổi |
| 2026-12-24 | Sửa 12: PA9 FS_VBUS chuyển từ U1F sang U1B (dưới PA11/PA12 USB); 28 GPIO trống của U1F ra **J7 header 2×16 2.54 mm** (1/31 = 3V3, 2/32 = GND, 3..30 = GPIO) |
| 2026-12-24 | Sửa 13: 3V3 đổi LDO AP2112K → **buck TLV62569DBVR** (C141836) + L1 2.2uH DFE201612P (C79317), FB R39 453k/R40 100k + C56 6.8pF, C29 1uF → 10uF; PWR_FLAG trên 3V3 — `tools/edit_rev13.py` |
| 2026-12-24 | Sửa 14: L1 → **CD53 2.2uH** (thegioiic CD53 5852-2R2 ≈ MSCD53-2R2MT C915182: DCR 45 mΩ, Isat 3.5 A), footprint mới `cam-charm:L_CD53_5.8x5.2mm` (land Meled I 2.2 / J 1.6 / H 5.4); FB R39 100k / R40 22k (Basic), C56 33pF; thụ động đều 0402/0603 trừ R26 0805 (công suất) — `tools/edit_rev14.py` |
| 2026-12-24 | Sửa 15: quy ước package — **trở 0402, ferrite 0603, tụ decoupling 0402 / bulk 0603**; R25 20R 0603 → 0402. Ngoại lệ: R26 10R 0805 (LED flash 0.225 W), L1 CD53 — `tools/edit_rev15.py` |
