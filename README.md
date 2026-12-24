# cam-charm

Máy ảnh móc khóa STM32H750VBT6 + OV2640, vỏ kiểu CharmCam (58 × 24.5 × 20 mm). Thiết kế bằng KiCad 10.

## Cấu trúc

```
cam-charm/
├── docs/        HUONG_DAN_KICAD.md (yêu cầu), OPEN_ISSUES.md (chi tiết việc mở), state.md (theo dõi tiến độ)
├── bom/         bom_h750_camera.csv
├── hardware/    project KiCad — mở cam-charm.kicad_pro
│   ├── sheets/      power, mcu, camera, storage, ui (STM32 chia 6 unit nằm trên các sheet)
│   └── libraries/   symbol riêng (RT9013, FPC OV2640, LCD TFT0961, STM32H750 chia 6 unit) + footprint LCD, mouse-bite
└── outputs/     schematic.pdf, board_outline.pdf, netlist, báo cáo ERC/DRC
```

## Trạng thái — rev A

- Schematic: xong, ERC 0 lỗi, netlist khớp `docs/HUONG_DAN_KICAD.md` mục 2–4.
- PCB: 4 lớp SIG/GND/3V3/SIG, viền 55 × 21.5 mm trong khung SMT (rail, fiducial, mouse-bite). Footprint đã đưa sang, xếp ngoài board theo sheet — tự đặt + đi dây.
- Tiến độ và quyết định cần chốt: `docs/state.md` (chi tiết: `docs/OPEN_ISSUES.md`).
