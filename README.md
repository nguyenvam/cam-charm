# cam-charm

Máy ảnh móc khóa STM32H750VBT6 + OV2640, vỏ kiểu CharmCam (58 × 24.5 × 20 mm). Thiết kế bằng KiCad 10.

## Cấu trúc

```
cam-charm/
├── docs/        HUONG_DAN_KICAD.md (yêu cầu thiết kế), OPEN_ISSUES.md (việc còn mở)
├── bom/         bom_h750_camera.csv
├── hardware/    project KiCad — mở cam-charm.kicad_pro
│   ├── sheets/      power, mcu, camera, storage, ui
│   └── libraries/   symbol riêng của project (RT9013, FPC OV2640, LCD placeholder)
└── outputs/     schematic.pdf, board_outline.pdf, netlist, báo cáo ERC/DRC
```

## Trạng thái — rev A

- Schematic: xong, ERC 0 lỗi, netlist khớp `docs/HUONG_DAN_KICAD.md` mục 2–4.
- PCB: 4 lớp SIG/GND/3V3/SIG, viền 55 × 21.5 mm, net class. Chưa đặt linh kiện — mở pcbnew, **F8** (Update PCB from Schematic).
- Linh kiện cần xác nhận và các câu hỏi thiết kế: `docs/OPEN_ISSUES.md`.
