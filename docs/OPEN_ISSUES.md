# OPEN_ISSUES — cam-charm rev A

Trạng thái: schematic nối dây theo khối (ERC 0 lỗi, netlist khớp mục 2-4 + R28 + TP1–TP7), PCB đã có viền + stackup + net class, chưa đặt linh kiện.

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
| Y1 | 25MHz 3225 4 chân | Mã hàng + CL để tính lại C42/C43 (đang 12pF). Symbol Crystal_GND24 (chân 2,4 = GND) — xác nhận theo datasheet. |
| Y2 | 32.768kHz 3215 | Mã hàng + CL để tính lại C44/C45 (đang 8.2pF). Lưu ý H750 LSE drive thấp → chọn thạch anh ESR thấp, CL ≤ 7pF. |
| D1 | LED trắng 2835 | Mã hàng, dòng định mức (R26 10R từ VSYS 4.2V → ~100mA với Vf≈3.1V: kiểm tra lại). |
| SW1–SW5 | Tact switch | Mã theo vỏ. |
| SW6 | Slide switch | Mã + footprint. Đang dùng SPDT: chân 2 (chung) = PWR_EN, chân 1 = VSYS, chân 3 bỏ trống. |
| J1 | USB-C 16 chân | Mã chính xác (vd. loại SMD mid-mount để giảm độ cao). SHIELD đang nối thẳng GND. |
| J2 | FPC 24 chân 0.5mm | Tiếp xúc trên/dưới, và **đối chiếu thứ tự chân module OV2640** (symbol `cam-charm:OV2640_FPC24` vẽ theo mục 4). |
| J3 | LCD 0.96" ST7735S 13 chân | **CHƯA có bản vẽ.** Symbol `cam-charm:LCD_ST7735S_13P` là placeholder: số chân = tên tín hiệu (VCC, GND, SCL, SDA, DC, RES, CS, LEDA, LEDK), sẽ KHÔNG khớp footprint nào. Gửi bản vẽ để tôi làm symbol + footprint 13 chân thật. R25 15R cũng cần kiểm tra theo dòng LED nền. |
| J4 | microSD socket | Mã hàng. Đang dùng `Micro_SD_Card_Det1` (1 chân DET → PD4, cần pull-up nội). Xác nhận chân detect thường mở / thường đóng, nối GND hay shield. |
| J6 | Pad pin 2 chân | Footprint pad (kích thước theo dây pin). |

## C. Symbol tự tạo (thư viện `hardware/libraries/cam-charm.kicad_sym`)

- **RT9013** (U5, U6): copy từ AP2112K, sơ đồ chân 1 VIN, 2 GND, 3 EN, 4 NC, 5 VOUT. Thư viện KiCad không có RT9013 → **kiểm tra với datasheet Richtek** (biến thể -xxGB).
- U6 RT9013-**13**GB: BOM ghi "check camera datasheet (1.2/1.3V)". OV2640 DVDD danh định 1.3V (1.24–1.36V theo datasheet). Xác nhận đúng module.

## D. Gợi ý (KHÔNG tự thêm vào netlist — chờ bạn duyệt)

1. ~~Test point~~ — ĐÃ THÊM (2026-12-23): TP1 VSYS, TP2 3V3, TP3 2V8_CAM, TP4 DVDD_CAM, TP5 VCAP1, TP6 VCAP2, TP7 GND (pad SMD Ø1.5mm, đã thêm vào BOM).
2. ~~Pull-up QSPI_NCS~~ — ĐÃ THÊM: R28 10k từ QSPI_NCS lên 3V3 (gộp vào dòng 10k trong BOM).
3. AP2112K: VSYS khi chạy pin 3.0–4.2V, dropout ~250mV@600mA → 3V3 tụt khi pin < ~3.6V. Chấp nhận được?
4. HT7533-1 cấp VBAT của MCU luôn có điện từ pin (≈2.5µA) + cầu chia 1M/1M (≈2µA): dòng rò khi tắt máy ~5µA.
5. Chân EN của U4 nối VSYS qua công tắc: nếu lắp nhầm pin rời thì EN thả nổi → đã có R14 100k kéo xuống, OK.

## E. PCB (Cổng 4)

- Viền rev B dáng CharmCam: vỏ 58 × 24.5 × 20 mm, PCB **55 × 21.5 mm**, bo góc R2.5 (thành vỏ 1.5mm/phía). Rev A debug 70 × 35 nếu cần — báo để vẽ lại viền.
- **Cảnh báo chỗ:** LQFP100 chiếm 16 × 16 mm kể cả chân trên PCB cao 21.5 mm, còn ~2.7 mm mỗi bên cho đi dây. Có thể phải: đặt LCD/SD/FPC ở mặt dưới, hoặc dùng bản rev A trước.
- Stackup đang là gợi ý JLC04161H-7628 (1.6mm). Nếu vỏ mỏng có thể dùng 1.0/1.2mm — cần chọn trước khi tính trở kháng.
- Net class `USB`: 0.2/0.15mm là **SỐ TẠM**. Tính lại cặp vi sai 90Ω bằng calculator nhà in theo stackup cuối.
- Vị trí ống kính / cửa sổ LCD / USB-C / nút chụp / móc khóa trên lớp Cmts.User & Dwgs.User chỉ là gợi ý theo dáng máy ảnh — chỉnh theo vỏ thật.
