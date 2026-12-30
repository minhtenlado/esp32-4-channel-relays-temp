# Thư viện của bo mạch ESP32_C3_MINI

Đây là toàn bộ symbol, footprint và mô hình 3D mà schematic và PCB đang dùng. `sym-lib-table` và `fp-lib-table` ở thư mục gốc trỏ vào đây bằng `${KIPRJMOD}`, nên mở project trên máy khác không cần cài thêm thư viện. Khi gửi project, giữ thư mục `lib/` nằm cạnh file `.kicad_pro`.

| Thư mục | Nội dung |
| --- | --- |
| `symbols/` | 21 symbol, kèm `Simulation_SPICE.sp` cho mô hình mô phỏng của varistor |
| `footprints/` | 22 footprint |
| `3dmodels/` | 19 mô hình STEP |

Ba footprint không có mô hình 3D vì không phải linh kiện: lỗ bắt vít, fiducial và mã QR.

## Nguồn và giấy phép

| Thành phần | Nguồn | Giấy phép |
| --- | --- | --- |
| Symbol, footprint, STEP của nút nhấn TS-1187A-B-A-B (S1, S2) | SnapEDA | Theo điều khoản của SnapEDA |
| `TYPE-C_16PIN_2MD__073_.step` (J6) | SnapEDA, cổng USB-C SHOU HAN TYPE-C 16PIN 2MD(073) | Theo điều khoản của SnapEDA |
| `Sensirion_DFN-8-1EP_2.5x2.5mm_P0.5mm_EP1.1x1.7mm.step` (U7) | Vẽ đơn giản theo kích thước trong [datasheet SHT3x-DIS](https://sensirion.com/file/datasheet_sht3x_digital), vì KiCad không có mô hình này | Thuộc project này |
| `QR_phanhuynh` | Mã QR riêng của bo | Thuộc project này |
| Phần còn lại | Thư viện chuẩn KiCad 10 | CC-BY-SA 4.0 kèm [ngoại lệ cho thiết kế điện tử](https://www.kicad.org/libraries/license/) |

## Chỗ khác thư viện gốc

- RV1 đến RV4: lỗ 0,9 mm, pad 1,8 mm, thay cho lỗ 0,6 mm. Chân varistor 07D dày 0,6 mm nên không cắm được vào lỗ gốc.
- J1 đến J4: footprint RND 205-00233 với lỗ 1,3 mm, pad 2,4 mm, thay cho lỗ 1,1 mm. Mô hình 3D là domino Phoenix MKDS 1,5: cùng bề ngang và bước chân, thân dày hơn 1,35 mm.
- U1: 12 via tản nhiệt dùng lỗ 0,3 mm thay vì 0,2 mm.
- J6: footprint HRO TYPE-C-31-M-12, mô hình 3D của loại SHOU HAN. Hai loại có lỗ định vị và bước chân khớp nhau trong khoảng 0,05 mm.
- Footprint filter của connector, domino và LED bỏ phần tên thư viện để khớp với tên thư viện chung ở đây.
