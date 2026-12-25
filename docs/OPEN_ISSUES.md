# OPEN_ISSUES — cam-charm rev A

Trạng thái (2026-12-24, bản sửa 4 — xem mục G): schematic 5 sheet, MCU chia 6 unit, ERC 0 lỗi, netlist khớp mục 2-4 + mục F. PCB: khung SMT + footprint đã đưa sang (xếp ngoài board), chưa đặt / đi dây.

## A. Mâu thuẫn tài liệu ↔ datasheet/thư viện (rule 5)

| # | Vấn đề | Đã làm | Cần bạn quyết |
|---|---|---|---|
| A1 | **STM32H750VBTx LQFP100 không có chân VDD33USB riêng** (symbol KiCad: VDD ở chân 11, 27, 50, 75, 100; USB lấy nguồn từ VDD bên trong). Mục 3 ghi "VDD33USB = 3V3". | C9 (100nF) + C24 (1uF) vẫn giữ, nối 3V3/GND, ghi chú đặt sát chân 75 (gần PA11/PA12). | Giữ hay bỏ C9/C24? Tra lại bảng pinout datasheet DS12556. |
| A2 | Mục 3 cần 1 tụ 100nF/chân VDD: có 5 chân VDD nhưng BOM có 6 tụ cho VDD (C1–C6). | C6 dư, nối 3V3 làm decoupling thêm. | OK? |
| A3 | Có R2/R3 (pull-up 10k CAM_RESET/CAM_PWDN) trong BOM nhưng mục 3/4 không nhắc. PWDN kéo lên = camera **tắt** mặc định đến khi MCU kéo xuống. | Đã vẽ, kéo lên 3V3. | Xác nhận mức kéo (3V3 hay DOVDD — hiện giống nhau qua R27). |
| A4 | USBLC6-2SC6: tài liệu ghi "D+/D- qua U8". Chân I/O1 (1,6) và I/O2 (3,4) là cùng một đường, đi dây xuyên qua pad. | Netlist: USB_DP = J1 D+ + U8 I/O1 + PA12 (một net), tương tự DM. | Không — chỉ cần đi dây xuyên pad khi layout. |

## B. Linh kiện VERIFY / CUSTOM — footprint để TRỐNG

| Ref | Linh kiện | Cần |
|---|---|---|
| U2 | W25Q64JVSSIQ | Footprint (dự kiến `Package_SO:SOIC-8_5.3x5.3mm_P1.27mm`, 208mil). Symbol dùng W25Q32JVSS (cùng chân) vì thư viện KiCad không có W25Q64JVSS. |
| Y1 | 25MHz 3225 4 chân | ✅ Chọn LCSC **C9006** (X322525MOB4SI, CL 12pF, Basic) → C42/C43 = **18pF** (C1549). Symbol Crystal_GND24 (chân 2,4 = GND) — xác nhận theo datasheet. |
| Y2 | 32.768kHz 3215 | ✅ Chọn LCSC **C97605** (Seiko SC-32S, CL 9pF) → C44/C45 = **12pF** (C1547). gm_crit ≈ 1.3 µA/V → firmware đặt **LSEDRV = medium-high** (`HAL_PWR_EnableBkUpAccess(); __HAL_RCC_LSEDRIVE_CONFIG(RCC_LSEDRIVE_MEDIUMHIGH)`). |
| D1 | LED trắng 2835 | Dòng qua R26 10R: (VSYS − 3.1 V)/10 = 110 mA (pin 4.2 V) … **150 mA khi cắm USB** (VSYS ≈ 4.6 V) → phải dùng loại 0.5 W / 150 mA (LCSC C182223), không dùng loại 0.2 W 60 mA. |
| SW1–SW5 | Nút nhấn cạnh Panasonic EVQ-P7C (`Button_Switch_SMD:SW_SPST_EVQP7C`, 3.5 × 2.9 mm) | Đối chiếu với ảnh mẫu / vỏ. Nếu ảnh mẫu là loại khác (vd. Alps SKRT, TS-026 3×6) thì báo để đổi footprint. |
| SW6 | Slide switch | Mã + footprint. Đang dùng SPDT: chân 2 (chung) = PWR_EN, chân 1 = VSYS, chân 3 bỏ trống. |
| J1 | USB-C 16 chân | Mã chính xác (vd. loại SMD mid-mount để giảm độ cao). SHIELD đang nối thẳng GND. |
| J2 | FPC 24 chân 0.5mm | ✅ Chọn LCSC **C3250121** (KH-FPC0.5-H1.0SMT-24P-QCHF, cao 1.0 mm, tiếp điểm 2 mặt). Footprint `cam-charm:FPC-SMD_24P-P0.50_KH-…` lấy từ EasyEDA (easyeda2kicad), tai giữ = pad 25/26. **Lưu ý:** 2 mặt ≠ cắm chiều nào cũng được — lật cáp thì chân 1↔24 đảo. Đánh dấu mặt cắm trên silkscreen theo module thật. |
| J3 | LCD 0.96" ST7735S 13 chân | **Đã có bản vẽ:** QDtech TFT0961 ([datasheet](https://www.lcdwiki.com/res/MSP0961/TFT0961-SPEC.pdf), [schematic module mẫu](https://www.lcdwiki.com/res/MSP0961/0.96inch_IPS_Schematic.pdf)). Chân: 1 TP0 · 2 TP1 · 3 SDA · 4 SCL · 5 RS(DC) · 6 RESET · 7 CS · 8 GND · 9 IM1 · 10 VCC · 11 LEDK · 12 LEDA · 13 GND, bước 0.7mm. Symbol `cam-charm:LCD_TFT0961_13P` + footprint `cam-charm:LCD_TFT0961_13P_P0.7mm` (tự vẽ, in 1:1 so FPC thật trước khi đặt mạch). Cần xác nhận LCD bạn mua đúng là loại này (in chữ trên FPC). |
| J4 | microSD socket | Mã hàng. Đang dùng `Micro_SD_Card_Det1` (1 chân DET → PD4, cần pull-up nội). Xác nhận chân detect thường mở / thường đóng, nối GND hay shield. |
| J6 | Pad pin 2 chân | Footprint pad (kích thước theo dây pin). |

## C. Symbol tự tạo (thư viện `hardware/libraries/cam-charm.kicad_sym`)

- **RT9013** (U5, U6): copy từ AP2112K, sơ đồ chân 1 VIN, 2 GND, 3 EN, 4 NC, 5 VOUT. Thư viện KiCad không có RT9013 → **kiểm tra với datasheet Richtek** (biến thể -xxGB).
- U6 RT9013-**13**GB: BOM ghi "check camera datasheet (1.2/1.3V)". OV2640 DVDD danh định 1.3V (1.24–1.36V theo datasheet). Xác nhận đúng module.

## D. Gợi ý (KHÔNG tự thêm vào netlist — chờ bạn duyệt)

1. ~~Test point~~ — ĐÃ THÊM (2026-12-23): TP1 VSYS, TP2 3V3, TP3 2V8_CAM, TP4 DVDD_CAM, TP5 VCAP1, TP6 VCAP2, TP7 GND (pad SMD Ø1.5mm, đã thêm vào BOM).
2. ~~Pull-up QSPI_NCS~~ — ĐÃ THÊM: R28 10k từ QSPI_NCS lên 3V3 (gộp vào dòng 10k trong BOM).
3. ~~AP2112K dropout / nhiệt~~ — ĐÃ ĐỔI (2026-12-24): U4 = buck TLV62569 2 A, 100% duty → 3V3 giữ tới VSYS ≈ 3.4 V.
4. HT7533-1 cấp VBAT của MCU luôn có điện từ pin (≈2.5µA) + cầu chia 1M/1M (≈2µA): dòng rò khi tắt máy ~5µA.
5. Chân EN của U4 nối VSYS qua công tắc: nếu lắp nhầm pin rời thì EN thả nổi → đã có R14 100k kéo xuống, OK.

## F. Thay đổi bản sửa 2 (2026-12-23) — theo yêu cầu

| # | Thay đổi | Ghi chú / cần bạn xem |
|---|---|---|
| F1 | STM32H750 chia 6 unit (U1A POWER, U1B SYSTEM, U1C CAMERA, U1D STORAGE, U1E UI, U1F SPARE). Tên chân kèm chức năng (PC6/DCMI_D0...), chức năng kiểm tra tự động với alternate của symbol KiCad. | Symbol `cam-charm:STM32H750VBTx_Split`. |
| F2 | Đo pin qua FET: Q4 AO3401 (high-side) + Q5 AO3400, R30/R32 100k, R31 100R. Cầu chia đổi 1M/1M → **100k/100k** (chính xác ADC hơn, chỉ ăn dòng khi đo). Chân điều khiển mới **PA1 = BAT_MEAS_EN**. | Firmware: PA1=1, chờ ≥ 25 ms, đọc PC4, V_BAT = 2 × V_ADC, PA1=0. |
| F3 | RTC: đã có sẵn trong H750 (Y2 + chân VBAT qua U7). Tách net VBAT_MCU qua R29 0R; option giữ giờ D4 BAT54WS + C46 supercap (DNP). | Chọn có lắp option không. |
| F4 | Thêm TP8 VBUS, TP9 VBAT_CELL, TP10 VBAT_MCU. Value của mọi TP = tên net. Bảng test point ở góc dưới trái trang root + power_reg. | Khi layout: gom TP về một mép board, ghi tên net trên silkscreen. |
| F5 | LCD VCC định mức 2.8 V (max 3.2 V, tuyệt đối 4.6 V); mạch cấp 3V3 giống module mẫu của hãng (chân logic không chịu được MCU 3V3 nếu hạ VCC). | Chấp nhận 3V3? |
| F6 | Gộp lại 5 sheet (power, mcu, camera, storage, ui). Unit MCU nằm trên sheet ngoại vi: U1A/U1B/U1F ở mcu, U1C camera, U1D storage, U1E ui. Nguồn chính vẽ bằng ký hiệu nguồn. | |
| F8 | **5 nút kiểu Kodak Charmera:** SW1 POWER/OK, SW2 SHUTTER, SW3 UP, SW4 DOWN, SW5 PLAY (SW6 BOOT0, SW7 RESET). Bỏ công tắc gạt. Chân mới: PA2 BTN_PLAY, PA3 BTN_POWER, PA5 PWR_HOLD; PC1/PC5 đổi tên BTN_UP/BTN_DOWN. | Firmware phải đặt PA5 = 1 ngay khi khởi động, nếu không máy tắt khi nhả nút. |
| F9 | Nguồn mềm: SW1 nối VSYS → PWR_KEY; D5 BAT54C (OR) đưa PWR_KEY hoặc PWR_HOLD vào EN của U4; R14 kéo EN xuống. MCU đọc nút qua R34 47k / R35 100k (PA3 ≤ 3.2 V). R33 0R DNP = cầu "luôn bật" khi debug. | Debug bằng ST-Link: reset làm PA5 thả → mất nguồn, trừ khi giữ nút / hàn R33 / có USB-C + giữ nút. |
| F10 | Test point đánh số liên tục: TP1 VBUS → TP2 VBAT_CELL → TP3 VSYS → TP4 3V3 → TP5 2V8_CAM → TP6 DVDD_CAM → TP7 VBAT_MCU → TP8/TP9 VCAP → TP10 GND. Cụm pogo nạp mạch TP11–TP17: VSYS, GND, PWR_EN, 3V3, SWDIO, SWCLK, NRST. | Jig: cấp VSYS 3.7–4.2 V + kéo PWR_EN lên → nạp SWD. |
| F11 | PCB: viền 55 × 21.5 mm R2.5 (vỏ CharmCam 58 × 24.5). Khung SMT: rail 5 mm, khe phay 2 mm, 4 tab mouse-bite (x = 8 mm từ hai đầu, cạnh trên + dưới), 3 fiducial 1 mm, 4 lỗ định vị 1.152 mm (chuẩn JLC). Vùng đổ GND (In1) / 3V3 (In2) theo viền board. | Dời tab nếu trùng nút POWER/SHUTTER ở cạnh trên. Muốn ghép nhiều board / panel ≥ 70 × 70 cho SMT: làm sau khi layout (KiKit). |
| F7 | Camera: chân J2 đặt tên theo **WeAct V12 trang 03-DCMI** (`docs/ref/STM32H7xx SchDoc V12.pdf`) — chuẩn duy nhất. Sửa 6: chân 1 STROBE (NC), 23/24 AF_VCC/AF_GND (trước ghi nhầm Y1/Y0), thêm chân 25/26 (tai giữ) → GND; sửa 8: STROBE → TP18, AGND qua FB4, DVDD qua FB3 + 10uF/100nF, DOVDD +1uF như WeAct, gán footprint (sửa 7: KH-FPC0.5-H1.0 C3250121). Bỏ tham chiếu Espressif (đánh số ngược, dễ nhầm). | Kiểm tra theo module thật + chiều connector FPC. |

## G. Thay đổi bản sửa 4 (2026-12-24)

Từ bản này schematic đã được **chỉnh tay trong KiCad** → sửa trực tiếp file `.kicad_sch` (script `tools/edit_rev3.py`), KHÔNG chạy lại `gen_sch.py` (sẽ xóa chỉnh tay).

| # | Thay đổi | Ghi chú |
|---|---|---|
| G1 | Đối chiếu WeAct MiniSTM32H7xx (`Hardware/STM32H7xx SchDoc V12.pdf`, trang 03-DCMI): DCMI D0–D7, HSYNC/VSYNC/PCLK, XCLK PA8, I2C1 PB8/PB9, thứ tự chân FPC 24p **đều khớp**. RESET/PWDN của mình điều khiển bằng GPIO (PD1/PD0) — WeAct nối RST vào reset hệ thống, PWDN kéo cứng xuống. | |
| G2 | DOVDD 3V3 → **2V8_CAM** (R27 0R lấy từ U5), pull-up R2–R5 lên 2V8_CAM. OV5640 chỉ cho I/O 1.8/2.8 V. | Firmware: cấu hình PD0/PD1 **open-drain** (đã có pull-up 2V8). XCLK 3.3 V qua R23 33R như WeAct. |
| G3 | U6 RT9013-13 → **RT9013-15** (DVDD 1.5 V) như WeAct; OV2640 danh định 1.24–1.36 V → bản chỉ OV2640 lắp RT9013-13 (cùng footprint). | TP6 = 1.50 V |
| G4 | Thêm U9 RT9013-28 → AF_2V8, **JP2** (chân 23 ↔ AF_2V8) và **JP3** (chân 24 ↔ GND), mặc định hở — như SB4/SB5 của WeAct. | Chập khi dùng OV5640-AF |
| G5 | **PA9 = FS_VBUS**: VBUS → R36 68k / R37 100k / C51 100nF → PA9 (5.0 V → 2.98 V, luôn < VDD; PA9 là FT_u). Không cấp 5 V thẳng vì MCU có thể đang tắt khi cắm USB để sạc. | **Giữ VBUS sensing phần cứng** (.ioc: PA9 = `USB_OTG_FS_VBUS`). Ngưỡng B-session valid theo chuẩn OTG là 0.8–4.0 V, datasheet không ghi → bring-up: cắm USB kiểm bit `BSVLD` (`USB_OTG_FS->GOTGCTL`) lên 1, rút cáp có ngắt disconnect. Không nhận → đổi PA9 sang GPIO_EXTI9, tắt `vbus_sensing`, tự gọi `HAL_PCD_DevConnect/DevDisconnect` (không sửa phần cứng) |
| G6 | SW6 → **JP1** (2 pad, chập nhíp + nhấn RESET để vào DFU). SW7 → **KMR2** (nút nhỏ nhấn từ trên). SW1/SW3/SW4/SW5 → **PTS810** (mặt trước). SW2 SHUTTER giữ **EVQ-P7C** (cạnh). | Cần F8 trong pcbnew để đổi footprint |
| G8 | Pin 503450 1000 mAh: R8 5.1k → **2k** → sạc ≈ 500 mA (0.5C). MCP73831 SOT-23-5 tỏa ~0.5–0.75 W lúc pin cạn → IC tự giảm dòng khi nóng (thermal regulation); đặt U3 trên vùng đồng rộng + via. | Cổng USB 2.0 thường chỉ cho 500 mA: sạc 500 mA + máy chạy có thể vượt. Củ sạc USB-C thường ≥ 1.5 A — OK |
| G9 | Tự bật khi cắm USB: VBUS → C52 2.2uF → nút (R38 100k xuống GND) → D6 BAT54WS → PWR_EN. Xung ≈ RC = 0.22 s đủ để MCU khởi động và đặt PA5. Dùng xung chứ không nối VBUS thẳng vào EN, để **vẫn tắt được máy khi đang sạc**. | Firmware: lệnh đầu tiên PA5 = 1; nếu FS_VBUS = 1 và không do bấm nút → màn hình sạc hoặc thả PA5 |
| G7 | Q3 power path: đã kiểm tra lại — D = VBAT_CELL, S = VSYS, diode thân dẫn pin → VSYS, chặn VBUS → pin. Mạch **đúng**; chỉ thêm chữ D/S + ghi chú. | |

## H. Review logic schematic lần 5 (2026-12-24)

Kiểm toàn bộ netlist (ERC 0 lỗi, `check_netlist.py` khớp). **Không có lỗi nối dây.** Đã kiểm: power path Q3/D3, soft-power D5/D6/R14, sạc U3 + LED, đo pin Q4/Q5, FS_VBUS (2.98 V), USB + ESD, 3 LDO camera, VCAP/VDDA, BOOT0/NRST/SWD, AF của mọi chân DCMI/QSPI/SDMMC1/SPI4/I2C1/MCO1 (khớp file .ioc, CubeMX không báo xung đột).

| # | Đã sửa / ghi nhận |
|---|---|
| H1 | ✅ Tụ tải thạch anh: C42/C43 12 → **18pF**, C44/C45 8.2 → **12pF**; ghi CL vào value Y1/Y2. |
| H2 | ✅ C52 ghi rõ **2.2uF 10V X5R** (nằm trên VBUS 5 V — loại 6.3V không đủ biên). |
| H3 | LED flash cần loại 150 mA (xem B/D1). |
| H4 | Nút SHUTTER/UP/DOWN/PLAY và SD_DETECT không có trở kéo ngoài → firmware bật **pull-up nội** (đã đặt trong .ioc). BTN_POWER (PA3) có R34/R35 → không kéo. |
| H5 | Tối ưu tùy chọn: bản chỉ dùng OV2640 có thể **DNP U9 + C49 + C50** (LDO AF chỉ cho OV5640-AF) và lắp RT9013-13 cho U6 (xem G3). |
| H6 | Ghi chú cũ A3 (kéo lên 3V3) đã lỗi thời: R2–R5 hiện kéo lên **2V8_CAM**. |
| H7 | Firmware: PA5 (PWR_HOLD) phải lên 1 sớm nhất có thể — xung USB-wake chỉ giữ EN ~0.2 s, nút nguồn chỉ giữ khi đang nhấn. |
| H8 | Reset/BOR: NRST chỉ C11 100nF + SW7 (pull-up nội ~40k), **không dùng IC giám sát** kiểu MAX809 của WeAct (ngưỡng 3.08 V). Thay bằng BOR nội — mặc định BOR TẮT (chip chạy tới ~1.7 V, QSPI/SD dễ hỏng dữ liệu khi pin sụt). **Firmware/sản xuất: nạp option byte `BOR_LEV` = Level 3 (~2.7 V)** bằng CubeProgrammer hoặc `HAL_FLASHEx_OBProgram`. Đã ghi chú trên sheet MCU. |
| H9 | **R41 0R 0402 nối tiếp PCLK** (net DCMI_PIXCLK ↔ CAM_PCLK). Lắp 0R; bring-up thấy ảnh sọc/lệch (PCLK dội) → thay 22–33R. **PCB: R41 sát J2 chân 17** (camera phát), **R23 33R sát U1 chân 67/PA8** (MCU phát XCLK). **R24 33R sát U1 chân 80/PC12** (MCU phát SD_CLK). Trở gate R21/R22/R31 100R đặt sát gate Q1/Q2/Q5. Schematic đã vẽ đúng phía (R41 trên dây J2 chân 17, R23/R24 ngay chân U1). Đi D0–D7 + PCLK lệch dài ≤ 2.5 mm, có GND liền bên dưới. |

## E. PCB (Cổng 4)

- Viền rev B dáng CharmCam: vỏ 58 × 24.5 × 20 mm, PCB **55 × 21.5 mm**, bo góc R2.5 (thành vỏ 1.5mm/phía). Rev A debug 70 × 35 nếu cần — báo để vẽ lại viền.
- **Cảnh báo chỗ:** LQFP100 chiếm 16 × 16 mm kể cả chân trên PCB cao 21.5 mm, còn ~2.7 mm mỗi bên cho đi dây. Có thể phải: đặt LCD/SD/FPC ở mặt dưới, hoặc dùng bản rev A trước.
- Stackup đang là gợi ý JLC04161H-7628 (1.6mm). Nếu vỏ mỏng có thể dùng 1.0/1.2mm — cần chọn trước khi tính trở kháng.
- Net class `USB`: 0.2/0.15mm là **SỐ TẠM**. Tính lại cặp vi sai 90Ω bằng calculator nhà in theo stackup cuối.
- Vị trí ống kính / cửa sổ LCD / USB-C / nút chụp / móc khóa trên lớp Cmts.User & Dwgs.User chỉ là gợi ý theo dáng máy ảnh — chỉnh theo vỏ thật.
