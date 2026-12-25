# Máy ảnh móc khóa STM32H750 + OV2640 — hướng dẫn cho Claude CLI làm KiCad

## 0. Vai trò và luật bắt buộc
Bạn giúp tôi tạo project KiCad. BOM: `bom_h750_camera.csv` (cùng thư mục).
1. KHÔNG tự bịa số chân, footprint, giá trị. Tra MCU theo **tên chân** trong symbol `MCU_ST_STM32H7:STM32H750VBTx`.
2. Mục nào ghi `VERIFY`/`CUSTOM` trong BOM: hỏi tôi mã hàng và datasheet, chưa có thì để trống và ghi vào `OPEN_ISSUES.md`.
3. Làm từng cổng (mục 5). Hết mỗi cổng thì DỪNG, báo cáo, chờ tôi duyệt.
4. Không autoroute. Không sửa netlist trong tài liệu này mà không hỏi.
5. Nếu tài liệu này mâu thuẫn với datasheet, báo cho tôi.

## 1. Chia sheet
`power` (USB, sạc, power path, LDO) · `mcu` (H750, clock, SWD, nút) · `camera` · `storage` (QSPI, microSD) · `ui` (LCD, LED flash)

## 2. Nguồn
| Net | Nối |
|---|---|
| VBUS | USB VBUS, U3 VDD, U8 VBUS, D3 anode, Q3 gate (100k xuống GND), LED sạc |
| VBAT_CELL | pin +, U3 VBAT, Q3 drain, cầu chia đo pin |
| VSYS | D3 cathode, Q3 source, U4 VIN, U7 VIN, công tắc nguồn, LED flash |
| 3V3 | U4 VOUT: MCU, flash, SD, LCD, U5 VIN, U6 VIN, DOVDD qua 0R |
| 2V8_CAM | U5 VOUT qua ferrite -> AVDD camera |
| DVDD_CAM | U6 VOUT -> DVDD camera |
| RTC_3V3 | U7 VOUT -> chân VBAT của MCU |

- U4 EN: công tắc nối VSYS -> EN, 100k EN xuống GND. U5/U6 EN nối 3V3.
- U3: PROG 5.1k xuống GND (~196mA). LED sạc: VBUS -> 1k -> LED -> STAT.
- USB-C: CC1, CC2 mỗi chân 5.1k xuống GND. D+/D- qua U8 -> PA12/PA11. VBUS sensing: PA9 qua cầu chia R36/R37 (~3.0 V), bật trong CubeMX (xem G5 trong OPEN_ISSUES).

## 3. MCU
- Mọi VDD/VSS nối đủ. VCAP1, VCAP2: mỗi chân 2.2uF xuống GND, KHÔNG nối vào 3V3.
- VDD33USB = 3V3. VDDA qua ferrite từ 3V3; VREF+ nối VDDA.
- BOOT0: 10k xuống GND, nút kéo lên 3V3. NRST: 100nF, nút xuống GND.
- HSE 25MHz (PH0/PH1), LSE 32.768kHz (PC14/PC15).
- SWD: 3V3, PA13 SWDIO, PA14 SWCLK, NRST, GND.

| Net | Chân MCU |
|---|---|
| DCMI_D0..D7 | PC6, PC7, PE0, PE1, PE4, PD3, PE5, PE6 |
| DCMI_HSYNC / VSYNC / PIXCLK | PA4 / PB7 / PA6 |
| CAM_XCLK (MCO1, qua 33R) | PA8 |
| CAM_SCL / SDA (I2C1, kéo lên 4.7k) | PB8 / PB9 |
| CAM_PWDN / RESET | PD0 / PD1 |
| SD_D0..D3 (kéo lên 47k) | PC8, PC9, PC10, PC11 |
| SD_CLK (qua 33R) / CMD (47k) / DETECT | PC12 / PD2 / PD4 |
| QSPI CLK / NCS | PB2 / PB6 |
| QSPI IO0..IO3 | PD11, PD12, PE2, PD13 |
| LCD SCK / MOSI (SPI4) | PE12 / PE14 |
| LCD CS / DC / RST / BL | PE11 / PE13 / PE9 / PE10 |
| BTN SHUTTER / MODE / NEXT (xuống GND, pull-up nội, 100nF) | PC0 / PC1 / PC5 |
| BAT_ADC (1M/1M) | PC4 |
| FLASH_EN (100R -> gate Q1) | PA0 |
| USB DM / DP | PA11 / PA12 |

## 4. Ngoại vi
**Camera OV2640, FPC 24 chân** (đối chiếu bản vẽ module trước khi vẽ symbol)
1 NC · 2 GND · 3 SDA · 4 AVDD · 5 SCL · 6 RESET · 7 VSYNC · 8 PWDN · 9 HSYNC · 10 DVDD · 11 DOVDD · 12 D7 · 13 XCLK · 14 D6 · 15 GND · 16 D5 · 17 PIXCLK · 18 D4 · 19 D0 · 20 D3 · 21 D1 · 22 D2 · 23 NC · 24 NC
(D0..D7 ở đây là tên net DCMI, tương ứng Y2..Y9 của sensor.)

**LCD 0.96" ST7735S 13 chân hàn:** CHƯA có bản vẽ. Không được đoán thứ tự chân. Tín hiệu cần: VCC, GND, SCL, SDA, DC, RES, CS, LEDA, LEDK.
Đèn nền: 3V3 -> 15R -> LEDA; LEDK -> drain Q2; source Q2 GND; gate qua 100R từ PE10, 100k xuống GND.

**LED flash:** VSYS -> 10R -> LED -> drain Q1; source GND; gate 100R từ PA0, 100k xuống GND.

**Q3 (AO3401):** drain = VBAT_CELL, source = VSYS, gate = VBUS.

## 5. Quy trình
- **Cổng 1:** chạy `kicad-cli version` (cần 8 trở lên). Kiểm tra mọi symbol/footprint có trong thư viện đã cài. Lập `OPEN_ISSUES.md`.
- **Cổng 2:** tạo schematic theo sheet. Chạy `kicad-cli sch erc`, sửa hết lỗi, giải thích từng warning còn lại.
- **Cổng 3:** `kicad-cli sch export netlist`, viết script so netlist với mục 2-4, in mọi chỗ lệch. Xuất PDF bằng `kicad-cli sch export pdf` để tôi duyệt.
- **Cổng 4:** chuẩn bị PCB: 4 lớp (SIG/GND/3V3/SIG), outline, net class. Tôi đặt linh kiện và đi dây.
- **Cổng 5:** `kicad-cli pcb drc`, rà tụ decoupling, VCAP, DCMI, USB. Chỉ xuất gerber khi tôi đồng ý.

## 6. Quy tắc layout
- Bản rev A: cho phép board rộng (khoảng 70x35 mm) để dễ debug. Ép về cỡ vỏ 58x24.5 ở rev B.
- Lớp GND liền, không cắt dưới DCMI, QSPI, USB, SD.
- Tụ decoupling sát chân, via GND riêng. Thạch anh sát MCU.
- USB D+/D- đi cặp vi sai 90 ohm theo stackup nhà in mạch.
- DCMI ngắn và đều, PIXCLK tránh xa XCLK.
- Có test pad cho VSYS, 3V3, 2V8, DVDD, VCAP.
- Đo đủ điện áp camera TRƯỚC khi cắm module.
