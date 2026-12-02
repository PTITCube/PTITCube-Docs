# TÀI LIỆU HƯỚNG DẪN LẮP RÁP LINH KIỆN VÀ TÍCH HỢP VỆ TINH PTIT CUBESAT 1.2U

**Phiên bản tài liệu:** 1.1 (Đã cập nhật CAD tấm Solar Cell `110 × 80 mm` trên mặt `+X`)  
**Hệ thống áp dụng:** PTIT CubeSat 1.2U (Bo nguồn & OBC `EPS_v1.2`, Bo cảm biến & truyền thông `sensor1`, Bo mở rộng `extra_board_v1.1`, Khung cơ khí 1.2U + Tấm Solar Cell `110 × 80 mm`)  
**Nguồn thiết kế kỹ thuật:** Thư mục `file/` (`assembly-Assembly_1,2U.step`, `solar_cell_110x80.step`, `assembly-Assembly_1,2U_with_solar_110x80.step`, `eps.step`, `sensor.step`, `extra.step`, `all.step`, `all-Assembly.step`) và thư mục `pcb/` (`EPS_v1.2`, `sensor1`, `extra_board_v1.1`)  
**Kho hình ảnh minh họa:** Toàn bộ 16 hình ảnh trong tài liệu được tổng hợp tại thư mục `https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/` (`fig_01_*.png` đến `fig_16_*.png`).

---

## Mục lục

1. [Tổng quan Hệ thống & Kiến trúc PTIT CubeSat 1.2U](#1-tổng-quan-hệ-thống--kiến-trúc-ptit-cubesat-12u)
2. [Chuẩn bị Dụng cụ, Vật tư & Nguyên tắc An toàn ESD](#2-chuẩn-bị-dụng-cụ-vật-tư--nguyên-tắc-an-toàn-esd)
3. [Lắp ráp Bo mạch Nguồn & Máy tính trung tâm — EPS_v1.2](#3-lắp-ráp-bo-mạch-nguồn--máy-tính-trung-tâm--eps_v12)
4. [Lắp ráp Bo mạch Cảm biến & Truyền thông — sensor1](#4-lắp-ráp-bo-mạch-cảm-biến--truyền-thông--sensor1)
5. [Lắp ráp Bo mạch Mở rộng Người dùng — extra_board_v1.1 & Bus hệ thống 2×16](#5-lắp-ráp-bo-mạch-mở-rộng-người-dùng--extra_board_v11--bus-hệ-thống-216)
6. [Xếp chồng Cụm Bo mạch & Lắp ráp Kết cấu Cơ khí CubeSat 1.2U](#6-xếp-chồng-cụm-bo-mạch--lắp-ráp-kết-cấu-cơ-khí-cubesat-12u)
7. [Kiểm tra Nghiệm thu Tích hợp (AIT — Assembly, Integration & Test)](#7-kiểm-tra-nghiệm-thu-tích-hợp-ait--assembly-integration--test)

---

## 1. Tổng quan Hệ thống & Kiến trúc PTIT CubeSat 1.2U

Hệ thống vệ tinh giáo dục và thử nghiệm **PTIT CubeSat 1.2U** được thiết kế theo kiến trúc mô-đun hóa gồm **01 khung cơ khí 1.2U** (kích thước tổng thể `124.0 × 124.0 × 150.0 mm`) chứa bên trong **03 bo mạch chuẩn hóa kích thước `80.0 × 80.0 × 1.6 mm`** xếp chồng đồng trục thông qua thanh Bus 32 chân (`2×16`, bước chân `2.54 mm`) và 4 trụ đỡ M3 tại 4 góc (`Ø3.2 mm`, khoảng cách tâm-tâm `71.0 × 71.0 mm`).

![Hình 1: Tổng quan kết cấu vệ tinh PTIT CubeSat 1.2U và hệ trục tọa độ](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_01_system_overview_axes.png)
*Hình 1: Mô hình 3D tổng thể PTIT CubeSat 1.2U, hệ trục tọa độ thân vệ tinh (`+X`, `+Y`, `+Z`) và thông số thiết kế cơ bản.*

### 1.1. Quy ước Hệ trục Tọa độ & Bố trí Các mặt

| Mặt vệ tinh | Trục tọa độ | Chi tiết cơ khí tương ứng (`assembly-Assembly_1,2U.step`) | Chức năng lắp đặt chính |
|---|---|---|---|
| **Mặt trên (Top)** | `+Z` | `top` (`124×124×16.2 mm`) + `Body` (`10.3×24.2×4.0 mm`) | Khe cài chốt an toàn trước khi bay **RBF** (`Body`), cửa sổ thông thoáng cho GPS / anten |
| **Mặt đáy (Bottom)** | `-Z` | `bottom` (`124×124×13.3 mm`) + `battery` (`80.5×79.5×11.0 mm`) | 4 gối đỡ cụm 3 bo mạch (`±35.5 mm`) và khay chứa khối pin Li-ion bên dưới |
| **Mặt trước (Front)** | `-Y` | `front` (`124×20.3×150.0 mm`) | Cửa sổ mở bảo trì: tiếp cận cổng USB Type-C, nút gạt `POWER` / `SOURCE` trên bo EPS |
| **Mặt sau (Rear)** | `+Y` | `rear_nothing` (`124×20.3×150.0 mm`) + `hold camera` (`16×10×72.5 mm`) | Cửa sổ quang học và giá đỡ cố định module Camera (`hold camera`) |
| **Mặt phải (Right)** | `+X` | `right_fix002` (`2.0×110×124 mm`) + `solar_cell_110x80` (`110×80 mm`) | Lắp tấm Solar Cell (`110 × 80 mm`) nối dây vào giắc `SOLAR1` |
| **Mặt trái (Left)** | `-X` | `left` (`2.3×110×124 mm`) | Vách hông gia cường kết cấu bên trái |

### 1.2. Bản vẽ Phân rã Toàn bộ Hệ thống (Exploded Assembly View)

![Hình 2: Bản vẽ phân rã toàn bộ hệ thống PTIT CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_02_system_exploded_view.png)
*Hình 2: Bản vẽ phân rã 3D toàn bộ 10 chi tiết cơ khí (gồm tấm Solar Cell `110×80 mm`) và cụm 3 tầng bo mạch (`EPS_v1.2` → `sensor1` → `extra_board_v1.1`).*

### 1.3. Danh mục Phân hệ & Thứ tự Xếp chồng

1. **Tầng 1 (Dưới cùng) — Bo `EPS_v1.2` (Electrical Power System & On-Board Computer):** Quản lý sạc pin Li-ion (USB Type-C / Solar), bảo vệ pin, tăng áp `5V`, hạ áp phụ `3.3V` (`3V3_source`), giám sát pin qua I2C (`MAX17048`), lưu trữ MicroSD (`SPI`) và điều khiển trung tâm (`ESP32-DevKit-M1`).
2. **Tầng 2 (Giữa) — Bo `sensor1` (Sensor & Communication Board):** Tập hợp cảm biến khí áp/nhiệt độ (`GY-BMP280`), IMU 6 trục (`MPU6500`), la bàn từ trường 3 trục (`GY-271`), bộ thu phát vô tuyến LoRa (`AS32 / E32-TTL-100` + anten SMA), IC ghép kênh UART (`74HC4066N`) và 2 giắc ngoại vi 4 chân `J2 (GPS)` & `J3 (CAM)`.
3. **Tầng 3 (Trên cùng) — Bo `extra_board_v1.1` (User Expansion Board):** Bo mạch mở rộng dạng breadboard hàn sẵn cho người dùng phát triển tải nhiệm vụ (payload), đưa sẵn nguồn `5V`, `3.3V`, `GND` và các đường `I2C / SPI / UART / GPIO` lên thanh breakout `J2`.

---

## 2. Chuẩn bị Dụng cụ, Vật tư & Nguyên tắc An toàn ESD

### 2.1. Dụng cụ lắp ráp cần thiết

| Nhóm dụng cụ | Chi tiết | Mục đích sử dụng |
|---|---|---|
| **Hàn mạch điện tử** | Mỏ hàn chỉnh nhiệt (`320–350°C`, đầu nhọn + đầu dao), thiếc hàn `0.6–0.8 mm` (có nhựa thông), nhựa thông/flux, dây hút thiếc | Hàn SMD (`0603`, `1206`, `SMA`, `SOT-23`, `USB-C`, khe `MicroSD`) và THT (header, công tắc, module) |
| **Gá giữ & kiểm tra** | Nhíp gắp SMD chống tĩnh điện, kính lúp/kính hiển vi, đồng hồ vạn năng (DMM), nguồn cấp DC phòng thí nghiệm (`5V`) | Gắp linh kiện dán, đo thông mạch/ngắn mạch, hiệu chỉnh điện áp `3.30V` cho Mini360 |
| **Lắp ráp cơ khí** | Tua-vít lục giác / chữ thập cỡ M3 & M2, kìm mũi nhọn, cờ-lê nhỏ giữ trụ lục giác M3 | Lắp 4 cột trụ Spacer M3, cố định khung 1.2U, tấm pin mặt trời & giá đỡ camera |
| **Vật tư cơ khí phụ** | 8× Trụ đồng Spacer M3 đực-cái (`L ≈ 16.5 mm`), 4× Trụ M3 cố định đáy (`L ≈ 10 mm`), bộ ốc vít & đai ốc M3 | Liên kết 3 tầng bo mạch và cố định 6 mặt khung cơ khí |

### 2.2. Nguyên tắc An toàn Bắt buộc

> **CẢNH BÁO AN TOÀN ĐIỆN & TĨNH ĐIỆN (ESD):**
> - Đeo vòng tay chống tĩnh điện hoặc chạm tay xả tĩnh điện trước khi cầm `ESP32`, cảm biến I2C (`BMP280`, `MPU6500`, `GY-271`), `MAX17048` và `74HC4066N`.
> - **Tuyệt đối không cấp nguồn pin hoặc USB trong lúc đang hàn hoặc tháo lắp chồng bo mạch.**
> - **Phải chỉnh sẵn điện áp đầu ra của module `Mini360 (U2)` về đúng `3.30V` trước khi hàn lên bo `EPS_v1.2`** — mặc định nhà sản xuất thường để điện áp cao hơn `3.3V`, sẽ làm hỏng ngay cụm cảm biến I2C và Camera!
> - **Không bật phát LoRa (`U6`) khi chưa vặn chặt anten SMA** để tránh hỏng tầng khuếch đại công suất RF.

---

## 3. Lắp ráp Bo mạch Nguồn & Máy tính trung tâm — `EPS_v1.2`

![Hình 3: Tổng quan Bo mạch EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_03_eps_pcb_overview.png)
*Hình 3: Bố trí mặt trên (`F.Cu`), mặt dưới (`B.Cu`) và mô hình 3D hoàn chỉnh của bo `EPS_v1.2` (`80 × 80 mm`).*

### 3.1. Danh mục Linh kiện Bo `EPS_v1.2` (BOM từ `EPS_v1.2.kicad_sch`)

| STT | Ký hiệu | Giá trị / Mã linh kiện | Footprint / Quy cách | Mặt lắp | SL | Chức năng chính |
|---:|---|---|---|---|---:|---|
| 1 | `P1` | `ST-TF-003A` | Socket MicroSD TF V3 (SMD) | **B.Cu** | 1 | Khe thẻ nhớ MicroSD (SPI) |
| 2 | `R3, R4, R5, R6` | `10kΩ` | `RES1206` (SMD) | **B.Cu** | 4 | Điện trở kéo lên (pull-up) bus SPI MicroSD |
| 3 | `C1` | `0.1µF` | `CC1206` (SMD) | **B.Cu** | 1 | Tụ lọc nguồn 3.3V cho MicroSD |
| 4 | `C2` | `0.1µF / 10µF` (`CC0603`) | `CC0603` (SMD) | **B.Cu** | 1 | Tụ khử nhiễu cao tần cho MicroSD |
| 5 | `SOLAR1` | `JST_2pin_1.25mm` | `SM02B-GHS-TB` (SMD) | **B.Cu** | 1 | Cổng nối tấm pin mặt trời (`Pin1:-`, `Pin2:+`) |
| 6 | `J1` | `USB_Type_C` (`USB4125-GF-A`) | `USB_Type_c` (SMD/THT) | F.Cu | 1 | Cổng sạc nguồn 5V USB Type-C |
| 7 | `R8, R11` | `5.1kΩ` | `RES1206` (SMD) | F.Cu | 2 | Điện trở cấu hình chân `CC1/CC2` USB-C |
| 8 | `D3` | `SS14` | `Diode_SMD:D_SMA` | F.Cu | 1 | Diode Schottky chống dòng ngược 1A/40V |
| 9 | `U5` | `AO3401` | `SOT-23-3` (SMD) | F.Cu | 1 | P-MOSFET đóng cắt nguồn vào Buck 3.3V |
| 10 | `U6` | `PC817X3NIP1B` | `PC817` (SMD 4 chân) | F.Cu | 1 | Optocoupler cách ly điều khiển U5 |
| 11 | `R9` | `1kΩ` | `RES0603` (SMD) | F.Cu | 1 | Điện trở tải/hạn dòng transistor PC817 |
| 12 | `R10` | `10kΩ` | `RES0603` (SMD) | F.Cu | 1 | Điện trở kéo cực Gate của MOSFET AO3401 |
| 13 | `R12` | `220Ω` | `RES0603` (SMD) | F.Cu | 1 | Điện trở hạn dòng LED đầu vào PC817 |
| 14 | `BAT1, RDS1` | `JST_2pin_1.25mm` | `SM02B-GHS-TB` (SMD) | F.Cu | 2 | Giắc Pin Li-ion (`BAT1`) & Công tắc tách (`RDS1`) |
| 15 | `D4` | `TP4056 Type-C Module` | Module 6 pad hàn | F.Cu | 1 | Mạch sạc Li-ion 1S & bảo vệ xả (DW01+8205A) |
| 16 | `U3` | `CKCS_BS01` | Module Boost 5V (4 chân) | F.Cu | 1 | Mạch tăng áp lên `5.0V` cấp `VIN` |
| 17 | `U2` | `DSN-Mini-360` | Module Buck 3.3V (4 chân) | F.Cu | 1 | Mạch hạ áp `5V → 3.30V` (`3V3_source`) |
| 18 | `U7` | `MAX17048 Module` | Module 6+2 chân | F.Cu | 1 | IC đo điện áp & % dung lượng pin qua I2C |
| 19 | `U4, U8` | `SS-12D00G3` | Công tắc trượt SPDT (THT) | F.Cu | 2 | `U4`: `POWER (OFF/ON)`; `U8`: `SOURCE (WIRE/SOLAR)` |
| 20 | `U1` | `ESP32-DevKit-M1` | 2×15 chân (`2.54 mm`) | F.Cu | 1 | Vi điều khiển trung tâm OBC |
| 21 | `J4` | `JUMP2X16` | Stacking Header `2×16` chân dài | F.Cu | 1 | Thanh Bus kết nối 3 tầng bo mạch |

---

### 3.2. Bước 2.1 — Hàn Linh kiện Dán SMD Mặt dưới (`B.Cu`) và Mạch phụ trợ Mặt trên (`F.Cu`)

Thực hiện hàn theo đúng nguyên tắc **từ linh kiện thấp đến linh kiện cao** để bo mạch luôn nằm phẳng trên bàn thao tác:

![Hình 4: Hàn linh kiện dán SMD mặt dưới và mạch phụ trợ Bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_04_eps_smd_bottom_assembly.png)
*Hình 4: Vị trí và hướng dẫn hàn khe thẻ nhớ `P1`, cụm `R3–R6`/`C1–C2`, cổng `SOLAR1`, `USB-C (J1)`, diode `D3` và cụm đóng cắt `U5/U6`.*

1. **Mặt dưới (`B.Cu`) — Cụm thẻ nhớ MicroSD & Giắc Solar:**
   - Hàn 4 điện trở `R3, R4, R5, R6` (`10kΩ`, gói `1206`) và 2 tụ lọc `C1` (`0.1µF 1206`), `C2` (`0603`) thẳng hàng ngay bên dưới vùng `MICRO SD`.
   - Đặt khe thẻ `P1 (ST-TF-003A)` sao cho miệng đưa thẻ hướng ra phía **mép trên bo mạch** (khớp 4 pad cố định vỏ kim loại); chấm thiếc cố định 2 góc chéo trước rồi hàn lần lượt 8 chân tín hiệu SPI.
   - Hàn giắc `SOLAR1` (`JST-GH 2P 1.25 mm`) ở mép trái mặt dưới, miệng cắm quay ra ngoài biên PCB.
2. **Mặt trên (`F.Cu`) — Cổng USB-C, Diode chống ngược & Mạch đóng cắt nguồn phụ:**
   - Hàn 2 điện trở `R8, R11` (`5.1kΩ 1206`) trước (lưu ý vị trí nằm ngay dưới vùng đặt module `TP4056`, nên hàn phẳng gọn), sau đó hàn cổng `J1 (USB Type-C)`. Kiểm tra bằng kính lúp đảm bảo không dính cầu thiếc giữa các chân `VBUS`, `CC1/CC2` và `GND`.
   - Hàn diode Schottky `D3 (SS14)` ngay bên phải vị trí `Boost Converter`: **vạch đánh dấu cực Cathode (K) hướng sang TRÁI** khớp ký hiệu tam giác-vạch trên silkscreen.
   - Hàn cụm đóng cắt nguồn phụ: `R9 (1kΩ 0603)`, `R10 (10kΩ 0603)`, `R12 (220Ω 0603)`, MOSFET `U5 (AO3401 SOT-23)` và Optocoupler `U6 (PC817)` — căn **chấm tròn chân 1 trên vỏ PC817 trùng chấm trắng trên silkscreen**.

---

### 3.3. Bước 2.2 — Lắp ráp 4 Module Nguồn (`TP4056`, `CKCS BS01`, `Mini360`, `MAX17048`)

![Hình 5: Lắp ráp các Module Nguồn trên Bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_05_eps_power_modules.png)
*Hình 5: Định vị 4 module nguồn bằng khung nét đứt trên PCB `EPS_v1.2` kèm ảnh 3D tách riêng và bảng thông số kỹ thuật.*

1. **Hiệu chỉnh trước Module Hạ áp `U2 (Mini360)` (BẮT BUỘC):**
   - Cấp nguồn ngoài `5.0V` vào 2 đầu `IN+ / IN-` của module `Mini360` rời trên bàn.
   - Đặt que đo đồng hồ vạn năng (thang `DCV`) vào `OUT+ / OUT-`, dùng tua-vít nhỏ xoay nhẹ chiết áp trên module cho tới khi đọc được đúng **`3.30V ± 0.05V`**.
   - Ngắt nguồn ngoài, lắp `U2` lên bo `EPS_v1.2` theo đúng **chiều mũi tên `VIN → VOUT`** in trên silkscreen (`Buck Converter`).
2. **Lắp Module Sạc `D4 (TP4056)`:**
   - Đặt module nằm gọn trong khung `Battery Charger`, đầu cổng USB trên module hướng **lên trên** (phía cổng `J1`). Dùng đoạn chân linh kiện/header đực hàn nối 6 lỗ pad: `5V+`, `GND-`, `OUT-`, `B-`, `B+`, `OUT+`.
3. **Lắp Module Tăng áp `U3 (CKCS BS01)`:**
   - Đặt module trong khung `Boost Converter` ở góc dưới bên trái, hàn 4 chân `VIN`, `GND`, `VOUT`, `GND` khớp ký hiệu silkscreen.
4. **Lắp Module Giám sát Pin `U7 (MAX17048)`:**
   - Hàn hàng 6 chân giao tiếp (`VCC`, `GND`, `SCL`, `SDA`, `INT`, `QSTART`) và 2 chân đo pin trực tiếp (`BAT+`, `BAT-`) tại góc dưới bên phải bo mạch.

---

### 3.4. Bước 2.3 — Lắp Vi điều khiển `ESP32`, Công tắc trượt, Giắc `JST` và Header Bus `J4`

![Hình 6: Lắp ESP32, công tắc trượt, giắc JST và Bus J4 trên Bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_06_eps_mcu_switches_connectors.png)
*Hình 6: Hướng dẫn lắp đặt `U1 (ESP32)`, `U4/U8 (SS-12D00G3)`, `BAT1/RDS1 (JST-GH 2P)` và thanh chân Bus xếp chồng `J4 (2×16)`.*

1. **Công tắc trượt `U4 (POWER)` và `U8 (SOURCE)`:** Ép sát đáy công tắc `SS-12D00G3` vào mặt PCB ở mép trên bên phải rồi hàn 3 chân xuyên lỗ. Xác nhận trạng thái gạt:
   - `U4 (POWER)`: Gạt **TRÁI = OFF** (ngắt nguồn), Gạt **PHẢI = ON** (cấp nguồn vào `RDS1 → Boost 5V`).
   - `U8 (SOURCE)`: Gạt **TRÁI = WIRE** (sạc từ cổng USB Type-C `J1`), Gạt **PHẢI = SOLAR** (sạc từ tấm pin mặt trời `SOLAR1`).
2. **Giắc `BAT1` và `RDS1` (`JST-GH 2P 1.25 mm`):** Hàn giắc `BAT1` ở mép dưới phải và `RDS1` ở mép trên phải, miệng cắm hướng ra biên ngoài PCB.
3. **Vi điều khiển `U1 (ESP32-DevKit-M1)`:** Khuyến nghị hàn 2 hàng đế cái `1×15` (`female header 2.54 mm`) lên PCB trước rồi mới cắm `ESP32` vào (hoặc hàn trực tiếp nếu cần giảm chiều cao). **Chú ý chiều cắm:** cổng Micro-USB và 2 chân `3V3 / VIN` nằm ở phía **TRÊN**, 2 chân `D23 / EN` nằm ở phía **DƯỚI**.
4. **Thanh chân Bus `J4 (2×16 Stacking Header)`:** Cắm header chân dài `2×16` ở cạnh phải PCB (`X = 139.5 mm`), chấm thiếc 2 chân góc chéo, dùng thước eke kiểm tra header **vuông góc 90° tuyệt đối** với mặt bo rồi mới hàn toàn bộ 32 chân.

---

### 3.5. Kiểm tra Điện áp Bo `EPS_v1.2` Trước khi Ghép tầng

![Hình 7: Sơ đồ khối nguồn và quy trình kiểm tra điện áp Bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_07_eps_power_check_diagram.png)
*Hình 7: Sơ đồ khối đường nguồn điện (theo `EPS_v1.2.kicad_sch`), điểm đo trên Bus `J4` và bảng kiểm tra 6 bước.*

Thực hiện lần lượt **6 bước kiểm tra** trên Hình 7 (chưa gắn bo `sensor1` và `extra_board_v1.1`):
- **Bước 1 (Đo nguội):** Chưa cắm pin/USB, đo thông mạch giữa `VIN ↔ GND`, `3V3 ↔ GND`, `3V3_source ↔ GND` phải cho điện trở `> 10 kΩ` (không ngắn mạch).
- **Bước 2 (Kiểm tra sạc USB):** Gạt `U4 = OFF`, `U8 = WIRE`, cắm cáp USB Type-C vào `J1` → đo `5V+ ↔ GND` trên `TP4056` đạt `4.8V ~ 5.2V`, đèn báo trạng thái trên TP4056 sáng.
- **Bước 3 (Kiểm tra pin):** Kiểm tra đúng cực dây đỏ (`VBAT+` — Pin 2) / đen (`VBAT-` — Pin 1) trước khi cắm vào `BAT1` → đo `B+ ↔ B-` đạt `3.5V ~ 4.2V`.
- **Bước 4 (Kiểm tra nguồn 5V Boost):** Cắm jumper nối tắt tạm 2 chân `RDS1` (mô phỏng chốt RBF đã rút), gạt `U4 = ON` → đo trên Bus `J4` giữa chân `15 (VIN)` và chân `14 (GND)` đạt `4.4V ~ 4.7V` (do sụt áp qua diode Schottky `D3`).
- **Bước 5 (Kiểm tra nguồn 3.3V ESP32):** Cắm `ESP32` vào `U1`, đo trên `J4` giữa chân `30 (3V3)` và chân `29 (GND)` đạt `3.25V ~ 3.35V`.
- **Bước 6 (Kiểm tra nguồn 3.3V phụ):** Kích hoạt mạch `PC817/AO3401`, đo trên `J4` giữa chân `32 (3V3_source)` và chân `31 (GND)` đạt **`3.25V ~ 3.35V`**.

---

## 4. Lắp ráp Bo mạch Cảm biến & Truyền thông — `sensor1`

![Hình 8: Tổng quan Bo mạch sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_08_sensor_pcb_overview.png)
*Hình 8: Bố trí mặt trên (`F.Cu`), mặt dưới (`B.Cu`) và mô hình 3D lắp hoàn chỉnh của bo `sensor1` (`80 × 80 mm`).*

### 4.1. Danh mục Linh kiện Bo `sensor1` (BOM từ `sensor1.kicad_sch`)

| STT | Ký hiệu | Giá trị / Mã linh kiện | Footprint / Quy cách | Mặt lắp | SL | Nguồn & Giao tiếp |
|---:|---|---|---|---|---:|---|
| 1 | `J2` | `BM04B-GHS-TBT-GPS` | `JST_4Pin_1.25mm` (SMD) | F.Cu | 1 | `VIN (5V)`, UART ghép kênh CH1 |
| 2 | `J3` | `BM04B-GHS-TBT-CAM` | `JST_4Pin_1.25mm` (SMD) | F.Cu | 1 | `3V3_source`, UART ghép kênh CH2 |
| 3 | `U8` | `74HC4066N` | `DIP-14` (THT + nên dùng đế cắm) | F.Cu | 1 | `VIN (5V)`, Quad Analog Switch |
| 4 | `U1` | `GY-BMP280` | Module `1×6` chân (`2.54 mm`) | F.Cu | 1 | `3V3_source`, I2C (`0x76`) |
| 5 | `U2` | `MPU6500` (tương thích `MPU9250`) | Module `1×10` chân (`2.54 mm`) | F.Cu | 1 | `3V3_source`, I2C (`0x68`) |
| 6 | `U3` | `GY-271` (`HMC5883L` / `QMC5883L`) | Module `1×5` chân (`2.54 mm`) | F.Cu | 1 | `3V3_source`, I2C (`0x1E` / `0x0D`) |
| 7 | `U6` | `AS32 / E32-TTL-100` | Module LoRa `1×7` + 3 chân giữ SMA | F.Cu | 1 | `VIN (5V)`, UART (`D25/D26`) + `MD0/MD1/AUX` |
| 8 | `J1` | `JUMP2X16` | Stacking Header `2×16` chân dài | F.Cu | 1 | Bus hệ thống nối xuống EPS & lên Extra |

---

### 4.2. Bước 3.1 — Lắp đặt Cụm Cảm biến I2C (`GY-BMP280`, `MPU6500`, `GY-271`)

![Hình 9: Lắp ráp cụm cảm biến I2C trên Bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_09_sensor_i2c_modules.png)
*Hình 9: Định vị 3 cảm biến I2C trên bo `sensor1`, mô hình 3D từng module từ `sensor.step` và bảng địa chỉ/chân kết nối.*

1. Hàn 2 giắc SMD thấp nhất trước (`J2`, `J3` ở mép dưới bo mạch — xem chi tiết Mục 4.3).
2. **Hàn `U1 (GY-BMP280)` (6 chân):** Đặt module sao cho thứ tự chân từ phải sang trái là `VCC – GND – SCL – SDA – CSB – SDO` khớp tuyệt đối với ký hiệu silkscreen trên bo. Do trên PCB đã nối sẵn `CSB → 3V3_source` và `SDO → GND`, cảm biến hoạt động ở chế độ **I2C địa chỉ `0x76`**.
3. **Hàn `U2 (MPU6500 / MPU9250)` (10 chân):** Đặt dọc theo chiều từ trên xuống dưới `VCC – GND – SCL – SDA – EDA – ECL – AD0 – INT – NCS – FSYNC`. Do PCB đã kéo sẵn `AD0 → GND` và `NCS → 3V3_source`, cảm biến dùng **I2C địa chỉ `0x68`**. Giữ mặt module **phẳng song song** với mặt PCB để trục đo gia tốc và con quay không bị nghiêng góc.
4. **Hàn `U3 (GY-271)` (5 chân):** Đặt ngang phía trên `U1`, khớp thứ tự `VCC – GND – SCL – SDA – DRDY` từ phải sang trái. Không đặt ốc thép nhiễm từ ngay sát `GY-271` để tránh làm lệch dữ liệu la bàn (nên ưu tiên trụ đồng M3 không nhiễm từ).

---

### 4.3. Bước 3.2 — Lắp đặt Module LoRa `U6`, IC Ghép kênh `U8 (74HC4066N)` và Giắc `GPS / CAM`

![Hình 10: Lắp LoRa AS32/E32, IC 74HC4066N và giắc GPS/CAM trên Bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_10_sensor_lora_mux_connectors.png)
*Hình 10: Hướng dẫn lắp đặt module LoRa `U6`, đánh dấu chân 1 IC `74HC4066N (U8)` và bảng phân chân chi tiết giắc `J2 (GPS)` & `J3 (CAM)`.*

1. **Giắc `J2 (GPS)` và `J3 (CAM)` (`BM04B-GHS-TBT` — JST-GH 4 chân 1.25 mm):**
   - Hàn chắc 2 pad vỏ `SHIELD` (nối `GND`) hai bên và 4 chân tín hiệu ở giữa.
   - **CẢNH BÁO CỰC TÍNH KHÁC NHAU GIỮA `J2` VÀ `J3`:**
     - **`J2 (GPS)`:** Pin 1 = `RX (D17)`, Pin 2 = `TX (→ 4066 1Z)`, Pin 3 = `GND`, **Pin 4 = `VCC (VIN 5V)`**.
     - **`J3 (CAM)`:** **Pin 1 = `VCC (3V3_source)`**, Pin 2 = `GND`, Pin 3 = `RX (D17)`, Pin 4 = `TX (→ 4066 2Z)`.
     - Dán nhãn phân biệt rõ ràng trên dây cáp GPS và dây cáp Camera — **tuyệt đối không cắm nhầm hai cổng này!**
2. **IC Chuyển mạch tương tự `U8 (74HC4066N — DIP-14)`:**
   - Khuyến nghị hàn đế cắm `DIP-14 Socket` trước rồi mới ấn IC `74HC4066N` vào sau.
   - **Định hướng chân 1:** Vết khuyết bán nguyệt / chấm tròn chân 1 trên thân IC phải **hướng lên phía TRÊN** (khớp dấu khuyết silkscreen trên PCB, chân 1 = `1Y` ở góc trên-trái, chân 14 = `VCC` ở góc trên-phải).
   - **Cơ chế điều khiển phần mềm:** Chân `TX2 (D17)` nối chung tới `RX` của GPS và Camera; để đọc dữ liệu về `RX2 (D16)` của ESP32:
     - Đọc **GPS**: đặt `D12 = HIGH`, `D14 = LOW`.
     - Chụp ảnh **Camera**: đặt `D12 = LOW`, `D14 = HIGH`.
3. **Module Truyền thông LoRa `U6 (AS32 / E32-TTL-100)`:**
   - Hàn hàng 7 chân tín hiệu (`MD0, MD1, RXD, TXD, AUX, VCC, GND`) ở cạnh dưới khung `U6` và **hàn thêm 3 chân giữ cơ khí gần đầu nối SMA ở mép trên** (theo ghi chú thiết kế trong `sensor1.kicad_pcb`) để chịu lực khi vặn anten SMA.
   - Vặn chặt anten SMA vào đầu nối của module LoRa (chú ý góc gập anten không va chạm vào thành khung vệ tinh khi đóng nắp).
4. **Thanh chân Bus `J1 (2×16 Stacking Header)`:** Hàn vuông góc 90° ở cạnh phải PCB, trùng hoàn toàn tọa độ với `J4` của bo EPS.

---

## 5. Lắp ráp Bo mạch Mở rộng Người dùng — `extra_board_v1.1` & Bus hệ thống 2×16

### 5.1. Hướng dẫn Lắp ráp `extra_board_v1.1`

Bo mạch `extra_board_v1.1` đóng vai trò là **tầng mở rộng nhiệm vụ (User Payload / Breadboard)** đặt ở tầng trên cùng, cho phép gắn nhanh cảm biến hoặc mạch thử nghiệm mới mà không cần sửa 2 bo dưới.

![Hình 11: Lắp ráp Bo mạch Mở rộng extra_board_v1.1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_11_extra_board_assembly.png)
*Hình 11: Bố trí các khu vực header trên `extra_board_v1.1`, mô hình 3D hoàn chỉnh (`extra.step`) và sơ đồ đấu nối sẵn trên mạch.*

#### Danh mục linh kiện Bo `extra_board_v1.1`

| STT | Ký hiệu | Quy cách Header (`2.54 mm`) | SL | Vai trò trên Bo Mở rộng |
|---:|---|---|---:|---|
| 1 | `J1` | `2×16` Stacking Header (chân dài) | 1 | Nhận Bus 32 chân từ tầng `sensor1` / `EPS` |
| 2 | `J2` | `2×16` Female Header (chuẩn thường) | 1 | Cổng Breakout xuất sẵn nguồn `5V` (×3), `3.3V` (×3), `SDA/SCL`, `TX0/RX0`, `D4, D5, D13, D18, D19, D23` |
| 3 | `D1` | `1×16` Female Header | 1 | Thanh nối mass chung (16 lỗ `GND` nối thông dọc) |
| 4 | `J3, J4, J5, J6` | `2×16` Female Header | 4 | Lưới Breadboard 16 hàng (`a–b–c–d` nối thông theo hàng ngang; `e–f–g–h` nối thông theo hàng ngang) |
| 5 | `J7, J8` | `2×16` Female Header | 2 | 2 thanh phân phối nguồn trên/dưới (`+` nối thông dọc 16 lỗ, `-` nối thông dọc 16 lỗ, độc lập để người dùng tự đấu dây nguồn từ `J2`/`D1`) |

**Mẹo hàn thẳng hàng:** Đặt tất cả các header cắm vào bo, úp bo xuống mặt bàn phẳng (hoặc dùng một hàng header đực tạm giữ khoảng cách), chấm thiếc **2 chân ở hai đầu mỗi header**, kiểm tra độ thẳng hàng rồi mới hàn dứt điểm toàn bộ các chân còn lại.

---

### 5.2. Sơ đồ Xếp chồng 3 Bo & Bảng Giao diện Điện Bus 32 chân (`2×16`)

![Hình 12: Sơ đồ xếp chồng 3 bo mạch và Bảng giao diện điện Bus 32 chân](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_12_bus_interface_stacking.png)
*Hình 12: Thứ tự xếp chồng 3 tầng bo (`all.step`) và bảng phân chân đầy đủ 32 tín hiệu trên thanh Bus `2×16`.*

| Chân | Tên tín hiệu | Mức điện áp / Giao thức | Thiết bị sử dụng trên `EPS_v1.2` | Thiết bị sử dụng trên `sensor1` | Đưa ra `J2` (`extra_v1.1`) |
|---:|---|---|---|---|---|
| 1 | `EN` | Reset (3.3V) | `ESP32` Pin 1 | — | — |
| 2 | `VP` | ADC1_0 (GPIO36) | `ESP32` Pin 2 | — | — |
| 3 | `VN` | ADC1_3 (GPIO39) | `ESP32` Pin 3 | — | — |
| 4 | `D34` | ADC1_6 (GPIO34) | `ESP32` Pin 4 | — | — |
| 5 | `D35` | ADC1_7 (GPIO35) | `ESP32` Pin 5 | — | — |
| 6 | `D32` | GPIO | `ESP32` Pin 6 | LoRa `U6` (`MD0`) | — |
| 7 | `D33` | GPIO | `ESP32` Pin 7 | LoRa `U6` (`MD1`) | — |
| 8 | `D25` | UART | `ESP32` Pin 8 | LoRa `U6` (`RXD`) | — |
| 9 | `D26` | UART | `ESP32` Pin 9 | LoRa `U6` (`TXD`) | — |
| 10 | `D27` | GPIO | `ESP32` Pin 10 | LoRa `U6` (`AUX`) | — |
| 11 | `D14` | GPIO | `ESP32` Pin 11 | `74HC4066N` (`2E` — chọn CAM) | — |
| 12 | `D12` | GPIO | `ESP32` Pin 12 | `74HC4066N` (`1E` — chọn GPS) | — |
| 13 | `D13` | `SPI_CS` | MicroSD `P1` (`DAT3`) | — | Có (`J2` Pin 13, 29) |
| 14 | `GND` | `0V` | Mass chung | Mass chung | `D1` (16 chân) |
| 15 | `VIN` | `~4.6–5.0V` | Đầu ra sau `D3 (SS14)` | LoRa `U6`, `74HC4066`, `J2 (GPS)` | Có (`5V`: Pin 1–3, 17–19) |
| 16 | `D23` | `SPI_MOSI` | MicroSD `P1` (`CMD`) | — | Có (`J2` Pin 16, 32) |
| 17 | `D22` | `I2C_SCL` | `MAX17048 (U7)` | `BMP280`, `MPU6500`, `GY-271` | Có (`SCL`: Pin 8, 24) |
| 18 | `TX0` | `UART0_TX` | `ESP32` Debug/Flash | — | Có (`TX`: Pin 9, 25) |
| 19 | `RX0` | `UART0_RX` | `ESP32` Debug/Flash | — | Có (`RX`: Pin 10, 26) |
| 20 | `D21` | `I2C_SDA` | `MAX17048 (U7)` | `BMP280`, `MPU6500`, `GY-271` | Có (`SDA`: Pin 7, 23) |
| 21 | `D19` | `SPI_MISO` | MicroSD `P1` (`DAT0`) | — | Có (`J2` Pin 15, 31) |
| 22 | `D18` | `SPI_CLK` | MicroSD `P1` (`CLK`) | — | Có (`J2` Pin 14, 30) |
| 23 | `D5` | GPIO / SPI CS | `ESP32` Pin 23 | — | Có (`J2` Pin 12, 28) |
| 24 | `D17` | `UART2_TX` | `ESP32` Pin 24 | `J2 (GPS RX)` & `J3 (CAM RX)` | — |
| 25 | `D16` | `UART2_RX` | `ESP32` Pin 25 | `74HC4066N` (`1Y` & `2Y`) | — |
| 26 | `D4` | GPIO | `ESP32` Pin 26 | — | Có (`J2` Pin 11, 27) |
| 27 | `D2` | GPIO | `ESP32` Pin 27 | — | — |
| 28 | `D15` | GPIO | `ESP32` Pin 28 | — | — |
| 29 | `GND` | `0V` | Mass chung | Mass chung | `D1` |
| 30 | `3V3` | `3.3V` (ESP32) | MicroSD `P1`, `MAX17048` | — | Có (`3V`: Pin 4–6, 20–22) |
| 31 | `GND` | `0V` | Mass chung | Mass chung | `D1` |
| 32 | `3V3_source` | `3.3V` (Mini360) | Đầu ra Buck `U2` | `BMP280`, `MPU6500`, `GY-271`, `J3 (CAM)` | — |

---

## 6. Xếp chồng Cụm Bo mạch & Lắp ráp Kết cấu Cơ khí CubeSat 1.2U

### 6.1. Danh mục Chi tiết Cơ khí (`assembly-Assembly_1,2U_with_solar_110x80.step` & `solar_cell_110x80.step`)

| STT | Tên chi tiết trong file STEP | Kích thước bao (`X × Y × Z`, mm) | Vị trí lắp đặt | SL |
|---:|---|---|---|---:|
| 1 | `bottom` | `124.0 × 124.0 × 13.3` | Mặt đáy `-Z` (4 gối trụ bo mạch & ngàm giữ ray) | 1 |
| 2 | `battery` | `80.5 × 79.5 × 11.0` | Khay chứa Pin Li-ion lắp dưới mặt đáy `bottom` | 1 |
| 3 | `front` | `124.0 × 20.3 × 150.0` | Khung đứng mặt trước `-Y` (có cửa sổ thao tác USB/công tắc) | 1 |
| 4 | `rear_nothing` | `124.0 × 20.3 × 150.0` | Khung đứng mặt sau `+Y` (có cửa sổ Camera) | 1 |
| 5 | `left` | `2.3 × 110.0 × 124.0` | Vách hông mặt trái `-X` | 1 |
| 6 | `right_fix002` (`right_fix004`) | `2.0 × 110.0 × 124.0` | Vách hông mặt phải `+X` (đỡ cụm Pin Mặt trời) | 1 |
| 7 | `hold camera` | `16.0 × 10.0 × 72.5` | Giá kẹp cố định module Camera tại mặt sau `+Y` | 1 |
| 8 | `solar_cell_110x80` | `2.5 × 80.0 × 110.0` | Tấm pin quang điện Solar Cell (`110×80 mm`, 18 cell nối tiếp) gắn trên vách phải `+X` | 1 |
| 9 | `top` | `124.0 × 124.0 × 16.2` | Nắp trên `+Z` (có khe cài chốt an toàn RBF) | 1 |
| 10 | `Body` | `10.3 × 24.2 × 4.0` | Chốt an toàn trước khi bay **RBF (Remove-Before-Flight Pin)** | 1 |

---

### 6.2. Bước 5.1 — Xếp chồng Cụm 3 Bo mạch & Gắn vào Mặt Đáy (`bottom`)

![Hình 13: Xếp chồng 3 bo mạch và lắp vào Mặt Đáy](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_13_board_stack_assembly.png)
*Hình 13: (a) Xếp chồng 3 tầng bo mạch qua Bus `2×16` và 8 trụ đồng Spacer M3; (b) Hạ toàn bộ cụm mạch vào 4 gối đỡ trên mặt đáy `bottom`.*

1. **Chuẩn bị bo tầng 1 (`EPS_v1.2`):** Gạt `U4 = OFF`, đảm bảo thẻ nhớ MicroSD đã cắm vào khe `P1` ở mặt dưới (vì sau khi lắp xuống đáy sẽ khó tháo lắp thẻ nhớ). Bắt 4 trụ đồng Spacer M3 (`L ≈ 10 mm`) phía dưới mặt bo và 4 trụ M3 đực-cái (`L ≈ 16.5 mm`) hướng lên trên tại 4 lỗ góc (`Ø3.2 mm`).
2. **Ghép bo tầng 2 (`sensor1`):** Căn thẳng hàng đồng thời **32 chân Bus `J1` vào `J4`** và **4 lỗ góc M3 vào đầu ren 4 trụ Spacer**. Ấn đều tay thẳng đứng xuống để 32 chân cắm khít, sau đó vặn tiếp 4 trụ Spacer M3 (`L ≈ 16.5 mm`) lên phía trên mặt bo `sensor1` để khóa chặt.
3. **Ghép bo tầng 3 (`extra_board_v1.1`):** Lặp lại thao tác căn Bus `J1` và 4 lỗ góc, ấn khít rồi bắt 4 đai ốc M3 trên mặt bo `extra_board_v1.1`.
4. **Hạ cụm 3 bo mạch vào Mặt Đáy (`bottom`):**
   - Đặt cụm mạch lên 4 gối đỡ tròn của `bottom` sao cho **cạnh chứa cổng USB Type-C (`J1`) và 2 công tắc (`U4`, `U8`) hướng về phía Mặt Trước (`-Y`)**.
   - Siết chặt 4 ốc M3 từ mặt dưới của `bottom` lên 4 trụ đỡ chân đế.

---

### 6.3. Bước 5.2 — Lắp ráp Khung Kết cấu Cơ khí 1.2U

![Hình 14: Lắp ráp khung kết cấu cơ khí CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_14_chassis_frame_assembly.png)
*Hình 14: Quy trình 3 bước lắp khay pin `battery`, khung đứng `front` / `rear_nothing` và hai vách hông `left` / `right`.*

1. **Bước 1 — Gắn khay Pin (`battery`) vào Mặt Đáy (`bottom`):** Đặt pin Li-ion 1S vào khay `battery`, luồn dây nguồn qua lỗ trung tâm mặt đáy lên cắm vào giắc `BAT1` trên bo `EPS_v1.2` (giữ `U4 = OFF`), sau đó bắt 4 ốc M3 cố định khay pin sát mặt dưới của `bottom`.
2. **Bước 2 — Lắp khung trước (`front`) và khung sau (`rear_nothing`):**
   - Khớp hai cụm khung đứng (cao `150 mm`) vào mộng định vị phía trước (`-Y`) và phía sau (`+Y`) của mặt đáy `bottom`.
   - Kiểm tra qua cửa sổ mở trên `front` để chắc chắn dễ dàng cắm cáp USB-C và gạt công tắc `U4 / U8`. Bắt tạm ốc M3 ở mức vừa tới (chưa siết cứng).
3. **Bước 3 — Lắp hai vách hông trái (`left`) và phải (`right_fix002`):**
   - Cài khớp tấm `left` bên trái (`-X`) và `right_fix002` bên phải (`+X`) vào rãnh liên kết giữa `front` và `rear_nothing`.
   - Bắt đủ ốc M3 hai bên, sau đó **siết chặt đối xứng chéo đều** toàn bộ ốc khung.
   - **Cảnh báo:** Không siết quá lực (dễ làm bung đai ốc cấy hoặc nứt khung in 3D); kiểm tra không để dây cáp bị kẹp giữa mép khung.

---

### 6.4. Bước 5.3 — Lắp Giá Camera, Tấm Pin Mặt Trời, Nắp Trên (`top`) & Chốt An toàn RBF (`Body`)

![Hình 15: Lắp giá Camera, tấm Solar, nắp trên và chốt an toàn RBF](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_15_payload_solar_top_assembly.png)
*Hình 15: Quy trình 3 bước hoàn thiện ngoại vi (`hold camera`, `solar_panels`, `top`) kèm hình phóng to khe cài chốt an toàn `RBF (Body)`.*

1. **Bước 1 — Lắp giá giữ Camera (`hold camera`):** Cố định thanh `hold camera` vào mặt sau (`rear_nothing`), căn ống kính Camera đồng tâm với cửa sổ quang học và cắm cáp 4 chân vào cổng **`J3 (CAM)`** trên bo `sensor1` (và gắn module GPS + cáp vào cổng **`J2 (GPS)`** nếu sử dụng).
2. **Bước 2 — Lắp tấm Solar Cell `110 × 80 mm` trên mặt `+X`:**
   - Hàn 2 dây dẫn Đỏ (`+`) và Đen (`-`) vào 2 pad mặt sau của tấm **Solar Cell `110 × 80 mm`** (đặt theo chiều đứng cao `110 mm` dọc trục `Z`, rộng `80 mm` dọc trục `Y`, đảm bảo khoảng hở an toàn `9 mm` với 2 ray đứng hai bên và `7 mm` với nắp trên/đáy).
   - Luồn dây qua lỗ tròn trên vách phải `right_fix002` vào trong khoang, cắm đúng cực vào giắc **`SOLAR1`** ở mặt dưới bo `EPS_v1.2` (`Pin 1: SOLAR-`, `Pin 2: SOLAR+`).
   - Cố định tấm Solar Cell `110 × 80 mm` đồng tâm lên mặt ngoài vách phải `+X`.
3. **Bước 3 — Đóng nắp trên (`top`) & cài chốt an toàn RBF (`Body`):**
   - Kiểm tra lần cuối bên trong khoang: anten LoRa đã vặn chặt SMA, công tắc tách `RDS` đã nối vào giắc `RDS1`, mọi đầu giắc JST đã khóa ngàm, thẻ MicroSD đã gắn trong khe `P1`.
   - Hạ nắp trên `top` khớp vào 4 thanh ray đứng, siết đều 4 ốc đỉnh M3.
   - Cài chốt an toàn màu đỏ **`Body` (RBF Pin)** vào khe rãnh trên nắp trên để giữ mạch nguồn ở trạng thái ngắt an toàn trong quá trình vận chuyển và lưu kho.

---

## 7. Kiểm tra Nghiệm thu Tích hợp (AIT — Assembly, Integration & Test)

Sau khi hoàn thiện toàn bộ phần điện và cơ khí, đối chiếu trực quan sản phẩm thực tế với **4 góc nhìn CAD 3D chuẩn** trên Hình 16 và thực hiện đầy đủ 6 hạng mục kiểm tra nghiệm thu trước khi vận hành.

![Hình 16: 4 góc nhìn hoàn thiện đa chiều và Bảng kiểm tra AIT](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_16_final_integration_views.png)
*Hình 16: Bốn góc nhìn nghiệm thu hoàn thiện PTIT CubeSat 1.2U (trước-phải, sau-trái, trên-solar, xuyên thấu nội thất) và Danh mục kiểm tra AIT.*

### 7.1. Bảng Kiểm tra Nghiệm thu Trước khi Vận hành (Pre-Flight AIT Checklist)

| STT | Hạng mục kiểm tra | Quy trình thực hiện | Tiêu chuẩn đạt (Pass Criteria) | Kết quả |
|---:|---|---|---|---|
| **1** | **Ngoại quan & Cơ khí** | Đo kích thước bao `124 × 124 × 150 mm`, lắc nhẹ kiểm tra độ rơ cơ khí, kiểm tra 4 ray dẫn hướng | Khung vuông góc, không cong vênh, không có tiếng lạch cạch linh kiện lỏng, không kẹt dây | `[ ] Đạt` |
| **2** | **Liên kết Bus & Spacer** | Quan sát qua cửa sổ trước & mặt trên: kiểm tra 3 tầng bo song song, đủ 8 trụ Spacer M3 | Thanh Bus `2×16` cắm khít 100% ở cả 3 tầng, không cong/lệch chân | `[ ] Đạt` |
| **3** | **Kiểm tra nguồn & Sạc** | Rút chốt RBF, gạt `U4=ON`, đo `VIN`, `3V3`, `3V3_source`; thử sạc qua USB (`U8=WIRE`) và Solar (`U8=SOLAR`) | `VIN ≈ 4.5–4.7V`, `3V3 = 3.30V ± 5%`, `3V3_source = 3.30V ± 5%`; LED sạc TP4056 hoạt động đúng | `[ ] Đạt` |
| **4** | **Kiểm tra Bus I2C & SD** | Nạp chương trình quét I2C & test MicroSD lên `ESP32` qua USB | Nhận đủ `MAX17048 (0x36)`, `BMP280 (0x76)`, `MPU6500 (0x68)`, `GY-271`; ghi/đọc file trên MicroSD thành công | `[ ] Đạt` |
| **5** | **Kiểm tra UART & RF LoRa** | Chuyển kênh `74HC4066` (`D12=1/D14=0` đọc GPS; `D12=0/D14=1` đọc CAM); gửi gói tin telemetry qua LoRa `AS32` | Nhận đúng bản tin NMEA từ GPS, thu được khung ảnh từ CAM, trạm mặt đất thu được gói tin LoRa ổn định | `[ ] Đạt` |
| **6** | **Kiểm tra cơ chế an toàn RBF** | Giữ `U4=ON`, cài lại chốt đỏ `Body (RBF)` vào khe nắp trên → kiểm tra trạng thái nguồn; sau đó rút chốt ra | Khi cài chốt RBF hệ thống ngắt nguồn hoàn toàn (`0V`); khi rút chốt hệ thống tự khởi động lại bình thường | `[ ] Đạt` |

---

### 7.2. Ghi chú Bảo trì & Khắc phục Sự cố Thường gặp

| Triệu chứng | Nguyên nhân khả dĩ | Biện pháp xử lý |
|---|---|---|
| Bật `U4 = ON` nhưng ESP32 không lên nguồn | Chưa rút chốt RBF hoặc chưa nối giắc `RDS1`; pin tụt áp `< 3.0V` bị mạch bảo vệ DW01 cắt | Kiểm tra giắc `RDS1` (hoặc cắm jumper thử khi test bàn); cắm sạc USB-C (`U8=WIRE`) kích lại mạch bảo vệ TP4056 |
| Không quét thấy cảm biến `BMP280 / MPU6500 / GY-271` trên I2C | Chưa cấp nguồn nhánh `3V3_source` (chưa kích hoạt `PC817/AO3401 → Mini360`) hoặc lỏng Bus `J1/J4` | Đo kiểm điện áp chân `32 (3V3_source)` trên Bus; kiểm tra mối hàn chân `D21 (SDA)` và `D22 (SCL)` |
| Đọc được GPS nhưng không nhận dữ liệu Camera (hoặc ngược lại) | Đảo trạng thái chân điều khiển `D12 / D14` của `74HC4066N` hoặc cắm nhầm cáp `J2 / J3` | Kiểm tra lại mức logic `D12` (CH1-GPS) & `D14` (CH2-CAM); xác nhận đúng thứ tự chân nguồn `5V` (`J2`) và `3.3V` (`J3`) |
| LoRa `AS32/E32` không truyền hoặc tầm phát rất ngắn | Chân `MD0 (D32) / MD1 (D33)` sai chế độ; chưa vặn chặt anten SMA hoặc thiếu dòng `5V` | Đặt `MD0=LOW, MD1=LOW` cho chế độ truyền bình thường; kiểm tra đầu nối SMA và dung lượng pin Li-ion |
