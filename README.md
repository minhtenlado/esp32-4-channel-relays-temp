<div align="center">

# ESP32-C3 MINI

### Bo mạch điều khiển IoT Wi-Fi & Bluetooth LE · 4 kênh relay · Cảm biến SHT31

**Bo mạch PCB 2 lớp được thiết kế bằng KiCad, tích hợp ESP32-C3, 4 ngõ ra relay, cảm biến nhiệt độ/độ ẩm SHT31, cổng USB Type-C và đầu mở rộng GPIO/UART.**

![Mô hình 3D bo mạch ESP32-C3 MINI](Images/board_3D%281%29.png)

![ESP32-C3](https://img.shields.io/badge/MCU-ESP32--C3-3C8DAD?style=flat-square)
![KiCad](https://img.shields.io/badge/EDA-KiCad%2010-2C3E91?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-2%20Layers-00897B?style=flat-square)
![Relay](https://img.shields.io/badge/Outputs-4%20Relays-7B61FF?style=flat-square)
![Sensor](https://img.shields.io/badge/Sensor-SHT31-4B9CD3?style=flat-square)

**[Giới thiệu](#-giới-thiệu) · [Hình ảnh PCB](#-hình-ảnh-pcb) · [Phần cứng](#-kiến-trúc-phần-cứng) · [Sơ đồ chân](#-bảng-phân-bổ-chân) · [Cấu trúc dự án](#-cấu-trúc-thư-mục) · [Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng)**

</div>

---

## 📖 Giới thiệu

**ESP32-C3 MINI** là bo mạch điều khiển IoT được thiết kế riêng, phục vụ các ứng dụng điều khiển thiết bị và giám sát môi trường. Trung tâm hệ thống là mô-đun **ESP32-C3-WROOM-02**, kết hợp **4 relay chuyển mạch SPDT** và cảm biến nhiệt độ, độ ẩm **Sensirion SHT31-DIS**.

Thiết kế phù hợp để phát triển các ứng dụng tự động hóa sử dụng Wi-Fi, thu thập dữ liệu cảm biến và điều khiển tải thông qua relay. Dự án gồm **thiết kế phần cứng, PCB và các tệp phục vụ sản xuất**; chưa có firmware ứng dụng.

### ✨ Tính năng nổi bật

- **ESP32-C3-WROOM-02:** hỗ trợ Wi-Fi 2,4 GHz và Bluetooth Low Energy (BLE).
- **4 kênh relay SPDT:** mỗi kênh sử dụng PC817 và transistor MMBT3904 để điều khiển cuộn relay.
- **Đầu nối NO / COM / NC:** mỗi relay có một terminal 3 chân ở mép dưới bo để đấu nối tải.
- **SHT31-DIS:** cảm biến đo nhiệt độ và độ ẩm, giao tiếp I²C, nằm giữa hai rãnh cắt để giảm nhiệt truyền từ bo.
- **USB Type-C:** cấp nguồn 5 V và kết nối các đường dữ liệu USB tích hợp trên ESP32-C3.
- **Hai nút BOOT và RESET:** hỗ trợ khởi động, nạp chương trình và kiểm thử.
- **Đầu mở rộng 2 × 4 chân:** đưa ra UART, GPIO0, GPIO1, nguồn 3,3 V, nguồn 5 V và GND.
- **Các linh kiện bảo vệ:** cầu chì 1,5 A, diode Schottky ở ngõ vào 5 V, linh kiện chống ESD cho USB, diode dập xung ngược cho cuộn relay và MOV ở phía tiếp điểm.
- **PCB 2 lớp 100 × 100 mm:** toàn bộ linh kiện ở mặt trên, 4 lỗ vít M3, anten Wi-Fi nằm gọn trong bo, ở ô khoét sát mép trên.

---

## 🖼️ Hình ảnh PCB

### Mô hình 3D

| Phía terminal và cổng USB | Phía anten và header mở rộng |
| :---: | :---: |
| ![ESP32-C3 MINI - 3D phía terminal](Images/board_3D%282%29.png) | ![ESP32-C3 MINI - 3D phía anten](Images/board_3D%283%29.png) |

### Bố trí linh kiện và các lớp đồng

| Tổng quan các lớp PCB | Bố trí footprint |
| :---: | :---: |
| ![Tổng quan PCB](Images/ALL_layers.png) | ![Bố trí footprint](Images/footprint.png) |

| Lớp đồng mặt trước (F.Cu) | Lớp đồng mặt sau (B.Cu) |
| :---: | :---: |
| ![Lớp F.Cu](Images/F_cu.png) | ![Lớp B.Cu](Images/B_cu.png) |

Các ảnh lớp đồng đều nhìn từ mặt trên, kể cả B.Cu.

---

## 🧩 Kiến trúc phần cứng

### Sơ đồ khối

```mermaid
flowchart TB
    USB["USB Type-C / 5 V Input"] --> PWR["F1 1.5 A Fuse + SS34 Diode + 5 V Rail"]
    PWR --> LDO["LDL1117S33R 3.3 V Regulator"]
    LDO --> ESP["ESP32-C3-WROOM-02"]
    PWR --> RELAYPOWER["Relay Coil Power Supply"]
    USB <-->|"USB D+ / D−"| ESP
    ESP <-->|"I²C: SDA / SCL"| SHT["SHT31-DIS Temperature & Humidity Sensor"]
    ESP <-->|"UART + GPIO"| HDR["2 × 4 Expansion Header"]
    ESP --> DRV["4 × PC817 + MMBT3904 Relay Drivers"]
    DRV --> COILS["4 Relay Coils"]
    RELAYPOWER --> COILS
    COILS -. "Mechanical Actuation" .-> CONTACTS["4 × NO / COM / NC Output Terminals"]
    MOV["MOV Surge Protection"] --- CONTACTS
```

### Thông số kỹ thuật

| Thông số | Giá trị / thiết kế |
|---|---|
| Tên dự án | `ESP32_C3_MINI`, REV 2.1 |
| Vi điều khiển / mô-đun | Espressif `ESP32-C3-WROOM-02` |
| Kết nối không dây | Wi-Fi 2,4 GHz, Bluetooth LE (khả năng của mô-đun) |
| Số lớp PCB | 2 lớp đồng: `F.Cu` và `B.Cu` |
| Kích thước bo mạch | 100 × 100 mm, dày 1,6 mm |
| Lỗ bắt vít | 4 lỗ M3, tâm lỗ cách mỗi mép 4 mm (92 × 92 mm giữa các tâm) |
| Vùng anten | Ô khoét 28 × 8 mm, không có đồng trong phạm vi 15 mm hai bên anten |
| Nguồn đầu vào | USB Type-C, 5 V, dùng adapter từ 1 A (tính toán cần khoảng 0,65 A khi 4 relay cùng đóng và Wi-Fi phát) |
| Nguồn logic | 3,3 V qua `LDL1117S33R` |
| Số kênh relay | 4 kênh SPDT, `SANYOU SRD-S-105D`, cuộn dây 5 V |
| Mạch kích relay | 4 × `PC817` và 4 × `MMBT3904` |
| Linh kiện bảo vệ relay | 4 × `1N4007` và 4 × MOV `07D471K` (mắc giữa COM và NO) |
| Cảm biến | `SHT31-DIS`, giao tiếp I²C |
| Giao tiếp nạp / phát triển | USB tích hợp ESP32-C3 và UART tại đầu mở rộng |
| Nút điều khiển | BOOT (`S1`), RESET (`S2`) |
| Đầu nối mở rộng | Header 2 × 4, bước chân 2,54 mm (`J5`) |
| Công cụ thiết kế | KiCad 10 |

### Vùng anten

Anten của ESP32-C3-WROOM-02 nằm trong ô khoét 28 × 8 mm, cách mép ô 5 mm ở hai bên và 2 mm ở phía trước. Dải bo 4 mm phía trước và hai bên ô khoét không có đồng; PCB có sẵn vùng cấm đồng `ANTENNA_NO_COPPER` để DRC báo lỗi nếu đi dây vào đó.

Khi lắp vỏ, dùng vỏ nhựa và không để kim loại, ốc hoặc dây điện sát chỗ in chữ `ANTENNA`. Tầm phát Wi-Fi chưa được đo thực tế.

---

## 🔌 Bảng phân bổ chân

### GPIO trên ESP32-C3

| Chức năng | Chân ESP32-C3 | Tên tín hiệu / ghi chú |
|---|---|---|
| Điều khiển relay 1 | `GPIO3` | `RL1` |
| Điều khiển relay 2 | `GPIO4` | `RL2` |
| Điều khiển relay 3 | `GPIO5` | `RL3` |
| Điều khiển relay 4 | `GPIO6` | `RL4` |
| SHT31 SDA | `GPIO7` | `SDA` |
| SHT31 SCL | `GPIO10` | `SCL` |
| USB D− | `GPIO18` | `D-` |
| USB D+ | `GPIO19` | `D+` |
| UART RX | `GPIO20` | `RX` |
| UART TX | `GPIO21` | `TX` |
| Nút BOOT | `GPIO9` | `IO9`, kéo lên 10 kΩ |
| GPIO mở rộng | `GPIO0` | `IO0` |
| GPIO mở rộng | `GPIO1` | `IO1` |
| Chỉ kéo lên 10 kΩ | `GPIO2`, `GPIO8` | Không đưa ra ngoài |

> **Lưu ý chân khởi động:** GPIO2, GPIO8 và GPIO9 là các chân *strapping* của ESP32-C3. Mạch ngoại vi không được làm thay đổi mức của các chân này lúc khởi động.

### Đầu nối mở rộng J5

Nhìn từ mặt trên, cổng USB ở bên phải. Tên tín hiệu có in trên bo.

| Hàng | Cột 1 | Cột 2 | Cột 3 | Cột 4 |
|---|:---:|:---:|:---:|:---:|
| **Trên** (chân 2, 4, 6, 8) | GND | GND | +3,3 V | +5 V |
| **Dưới** (chân 1, 3, 5, 7) | GPIO0 | GPIO1 | RX (GPIO20) | TX (GPIO21) |

Chân +5 V lấy sau cầu chì và diode, nên thấp hơn điện áp USB vài trăm mV.

> [!WARNING]
> Chân GPIO ESP32-C3 sử dụng logic **3,3 V**, không được đưa trực tiếp tín hiệu 5 V vào GPIO.

### Cảm biến nhiệt độ / độ ẩm SHT31

| Chức năng | Kết nối |
|---|---|
| SDA | GPIO7 |
| SCL | GPIO10 |
| Điện trở kéo lên SDA/SCL | 4,7 kΩ lên 3,3 V (`R25`, `R26`) |
| Địa chỉ I²C | `0x44` (chân ADDR nối GND) |
| Nguồn | 3,3 V |

### Các kênh relay

Kênh 1 đến 4 xếp từ trái sang phải. Trên mỗi terminal, thứ tự từ trái sang phải là NO, COM, NC.

| Kênh | GPIO | Relay | Terminal | Chân 1 | Chân 2 | Chân 3 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | GPIO3 | `K1` | `J1` | NO | COM | NC |
| 2 | GPIO4 | `K2` | `J2` | NO | COM | NC |
| 3 | GPIO5 | `K3` | `J3` | NO | COM | NC |
| 4 | GPIO6 | `K4` | `J4` | NO | COM | NC |

GPIO mức **HIGH** kích relay và bật LED của kênh đó.

---

## ⚡ Nguồn cấp và bảo vệ

### Khối nguồn

Nguồn **5 V từ USB Type-C** đi qua cầu chì `F1` (1,5 A loại chậm) và diode Schottky `D1` (`SS34`) tới đường nguồn 5 V của mạch. IC `LDL1117S33R` tạo ra nguồn **3,3 V** cho ESP32-C3 và SHT31.

Mạch có linh kiện `PRTR5V0U2X` hỗ trợ bảo vệ chống phóng tĩnh điện (ESD) trên đường USB.

### Khối điều khiển relay

Mỗi kênh gồm các thành phần chính:

1. Tín hiệu GPIO từ ESP32-C3.
2. Optocoupler `PC817`.
3. Transistor `MMBT3904` điều khiển cuộn relay.
4. Diode `1N4007` dập xung điện áp ngược khi ngắt cuộn dây.
5. LED hiển thị trạng thái và mạng điện trở đi kèm.
6. Terminal đấu nối tải với ba tiếp điểm NO, COM và NC.

Bốn MOV `RV1` đến `RV4` mắc giữa COM và NO. Khi MOV hỏng ở trạng thái chập, tải vẫn có điện dù relay đã nhả, nên mỗi tải cần cầu chì riêng ở bên ngoài.

### Khoảng cách trên PCB ở phía tiếp điểm

| Từ đồng của tiếp điểm tới | Khoảng cách trên file PCB |
|---|---|
| GND, 3,3 V, tín hiệu | 6,3 mm |
| Chân cuộn dây của relay | 3,4 mm trong không khí, 6,3 mm theo bề mặt nhờ rãnh cắt 1 mm |
| Tiếp điểm khác của cùng relay | 2,5 mm |
| Tiếp điểm của relay bên cạnh | 5,2 mm |

> [!CAUTION]
> **An toàn điện:** Bo chưa được kiểm định an toàn. PC817 trên bo này không tạo ra cách ly, vì hai phía của nó dùng chung +5V và GND. Relay SANYOU SRD chỉ chịu 1500 VAC giữa cuộn dây và tiếp điểm, và GND của mạch nối thẳng ra vỏ cổng USB. Nếu đóng cắt điện lưới 110/220/240 VAC, phải kiểm tra clearance, creepage và cách điện theo tiêu chuẩn áp dụng, thêm cầu chì cho từng tải, đặt bo trong hộp kín và không chạm vào cổng USB hoặc header khi có điện lưới. Thử nghiệm ban đầu với tải điện áp thấp có giới hạn dòng.
>
> Bo bản đầu (88 × 89,5 mm) có đồng tiếp điểm chỉ cách GND 0,5 mm. **Không nối điện lưới vào bản đó.**

---

## 📁 Cấu trúc thư mục

```text
ESP32_C3_MINI/
├── README.md                         # Tài liệu giới thiệu dự án
├── ESP32_C3_MINI.kicad_pro           # Cấu hình dự án KiCad
├── ESP32_C3_MINI.kicad_sch           # Sơ đồ nguyên lý
├── ESP32_C3_MINI.kicad_pcb           # Thiết kế PCB
├── ESP32_C3_MINI.kicad_dru           # Luật DRC riêng: khoảng cách ở phía tiếp điểm relay
├── sym-lib-table                     # Khai báo thư viện symbol, trỏ vào lib/
├── fp-lib-table                      # Khai báo thư viện footprint, trỏ vào lib/
├── schematic.pdf                     # Sơ đồ nguyên lý đã xuất PDF
├── Images/
│   ├── ALL_layers.png                # Tổng quan các lớp PCB
│   ├── F_cu.png                      # Lớp đồng mặt trước
│   ├── B_cu.png                      # Lớp đồng mặt sau
│   ├── footprint.png                 # Bố trí footprint
│   ├── board_3D(1).png               # Ảnh 3D nhìn từ trên
│   ├── board_3D(2).png               # Ảnh 3D phía terminal
│   └── board_3D(3).png               # Ảnh 3D phía anten
├── lib/
│   ├── README.md                     # Nguồn và giấy phép của thư viện
│   ├── symbols/                      # 21 symbol
│   ├── footprints/                   # 22 footprint
│   └── 3dmodels/                     # 19 mô hình STEP
└── production/
    ├── ESP32_C3_MINI.zip             # Gerber và dữ liệu khoan xuất từ PCB
    ├── bom.csv                       # Danh sách vật tư (BOM)
    ├── positions.csv                 # Vị trí / góc xoay linh kiện
    ├── designators.csv               # Danh sách mã tham chiếu linh kiện
    └── netlist.ipc                   # Dữ liệu kết nối IPC-D-356
```

Thư mục `lib/` chứa toàn bộ symbol, footprint và mô hình 3D mà schematic và PCB đang dùng. Mọi đường dẫn đều tính từ thư mục dự án, nên mở trên máy khác không cần cài thêm thư viện. Chỉ cần giữ `lib/` và hai tệp `*-lib-table` nằm cạnh `ESP32_C3_MINI.kicad_pro`.

### Các tệp quan trọng

| Tệp | Xem trong dự án |
|---|---|
| Sơ đồ nguyên lý PDF | [Xem sơ đồ](schematic.pdf) |
| Schematic KiCad | [`ESP32_C3_MINI.kicad_sch`](ESP32_C3_MINI.kicad_sch) |
| Bố trí PCB | [`ESP32_C3_MINI.kicad_pcb`](ESP32_C3_MINI.kicad_pcb) |
| Nguồn và giấy phép thư viện | [`lib/README.md`](lib/README.md) |
| Danh sách linh kiện BOM | [`production/bom.csv`](production/bom.csv) |
| Tọa độ đặt linh kiện | [`production/positions.csv`](production/positions.csv) |
| Gói Gerber/Drill | [`production/ESP32_C3_MINI.zip`](production/ESP32_C3_MINI.zip) |

---

## 🚀 Hướng dẫn sử dụng

### Bước 1: Lấy dự án về máy

Trên GitHub, chọn **Code → Download ZIP** rồi giải nén toàn bộ vào một chỗ, hoặc dùng Git:

```bash
git clone https://github.com/minhtenlado/esp32-4-channel-relays-temp.git
cd esp32-4-channel-relays-temp
```

Không tách riêng thư mục `lib/`.

### Bước 2: Mở dự án bằng KiCad

1. Cài **KiCad 10** hoặc mới hơn. Bản cũ hơn không đọc được định dạng tệp này.
2. Mở **`ESP32_C3_MINI.kicad_pro`** bằng KiCad Project Manager.
3. Vào **Schematic Editor** để xem và chỉnh sửa sơ đồ nguyên lý.
4. Vào **PCB Editor** để xem và chỉnh sửa bo mạch, bấm **Alt+3** để xem 3D.

### Bước 3: Kiểm tra thiết kế trước khi sản xuất

1. Trong Schematic Editor, chạy **Electrical Rules Checker (ERC)**.
2. Trong PCB Editor, chọn **Tools → Update PCB from Schematic (`F8`)** nếu đã sửa schematic.
3. Đổ đồng lại các vùng copper zone bằng phím **`B`**.
4. Chạy **Design Rules Checker (DRC)** để tìm lỗi kết nối, khoảng cách và quy tắc thiết kế.
5. Đối chiếu chân **cuộn relay / COM / NO / NC**, kích thước chân terminal và cổng USB với linh kiện sẽ mua.
6. Xuất lại **Gerber và Drill**. Thư mục `production/` không tự cập nhật khi sửa bản vẽ.

Trên bản hiện tại, ERC và DRC của KiCad 10.0.6 đều báo 0 lỗi, 0 cảnh báo, kể cả khi mở ở môi trường không cài thư viện KiCad. Bo REV 2.1 chưa được lắp ráp và đo thực tế.

### Bước 4: Kiểm tra bo mạch sau khi lắp ráp

Sử dụng nguồn điện áp thấp có giới hạn dòng. Kiểm tra lần lượt:

- Nguồn 5 V, nguồn 3,3 V và dòng tiêu thụ khi khởi động.
- Nút BOOT, RESET và kết nối USB.
- Khả năng nhận cảm biến SHT31 qua I²C.
- Từng kênh relay với tải thử điện áp thấp.
- Trạng thái NO / COM / NC thực tế khi relay bật và tắt.

### Bước 5: Phát triển firmware

Có thể phát triển firmware bằng **ESP-IDF** hoặc công cụ tương thích ESP32-C3. USB tích hợp sử dụng `GPIO18 (D−)` và `GPIO19 (D+)`; UART sử dụng `GPIO20 (RX)` và `GPIO21 (TX)` được đưa ra header `J5`.

Nếu không vào được chế độ nạp: giữ BOOT, nhấn rồi thả RESET, sau đó thả BOOT.

---

## 🏭 Sản xuất và lắp ráp PCB

| Tên tệp | Công dụng |
|---|---|
| `ESP32_C3_MINI.zip` | Bộ Gerber và tệp khoan cho nhà sản xuất |
| `bom.csv` | Danh sách linh kiện, giá trị và footprint |
| `positions.csv` | Tọa độ và góc xoay linh kiện phục vụ lắp ráp |
| `designators.csv` | Danh sách mã tham chiếu linh kiện |
| `netlist.ipc` | Dữ liệu kết nối để đối chiếu/kiểm tra |

Bộ tệp này xuất từ bo REV 2.1 ngày 30/12/2026 bằng plugin Fabrication Toolkit, theo định dạng của JLCPCB.

Khi đặt PCB: 2 lớp, dày 1,6 mm, đồng 35 µm. Đường nhỏ nhất 0,25 mm, khe nhỏ nhất 0,15 mm, lỗ nhỏ nhất 0,3 mm.

**Trước khi đặt hàng:**

- Xem bản dựng của nhà sản xuất có đủ ô khoét anten và các rãnh cắt 1 mm ở bốn relay, quanh SHT31.
- Đo chân terminal sẽ mua. Footprint `J1` đến `J4` theo loại RND 205-00233, bước 5,08 mm, lỗ 1,3 mm.
- Nếu đặt lắp ráp: điền mã LCSC còn thiếu trong `bom.csv` và xem lại hướng linh kiện ở bản xem trước.

---

## 💡 Ứng dụng đề xuất

- Bộ điều khiển đóng/ngắt các thiết bị **điện áp thấp** qua Wi-Fi.
- Hệ thống theo dõi nhiệt độ, độ ẩm và kích hoạt relay theo ngưỡng.
- Bo mạch học tập và nghiên cứu ESP32-C3, USB, I²C, UART và điều khiển relay.
- Nền tảng phát triển thiết bị IoT kết nối với phần mềm hoặc hệ thống bên ngoài.

---

## 📚 Tài liệu tham khảo

- [Espressif: ESP32-C3-WROOM-02 Datasheet](https://documentation.espressif.com/esp32-c3-wroom-02_datasheet_en.html)
- [Espressif: Hướng dẫn thiết kế phần cứng ESP32-C3](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/index.html)
- [Sensirion: SHT3x-DIS Datasheet](https://sensirion.com/file/datasheet_sht3x_digital)
- [STMicroelectronics: LDL1117 Datasheet](https://www.st.com/resource/en/datasheet/ldl1117.pdf)
- [SANYOU: Relay SRD Datasheet](https://static.chipdip.ru/lib/010/DOC042010841.pdf)
- [Tài liệu KiCad](https://docs.kicad.org/)

---

## 👨‍💻 Tác giả

**[@minhtenlado](https://github.com/minhtenlado)**  
Thiết kế phần cứng và PCB, **ESP32-C3 MINI**.

Dự án chưa kèm giấy phép sử dụng chung. Thư viện trong `lib/` theo giấy phép ghi tại [`lib/README.md`](lib/README.md).
