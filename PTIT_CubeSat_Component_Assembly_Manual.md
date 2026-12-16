# TÀI LIỆU HƯỚNG DẪN LẮP RÁP LINH KIỆN VÀ TÍCH HỢP VỆ TINH PTIT CUBESAT 1.2U

**Phiên bản tài liệu:** 2.2 (Đồng bộ CAD 3D 1.2U mới nhất: `TP4056` bỏ cổng Type-C trên module, chân cắm vàng kim + ký hiệu chân sáng màu, Logo PTIT góc trái dưới PCB + lỗ M3 không vòng pad vàng, đầu SMA cái hàn liền mép LoRa, tách biệt `Pin Li-Po` và `Khay pin`, thứ tự Spacer tầng 1 & Khay pin tại Lab 2, và trình tự lắp khung 6 mặt `Bottom → Top → Front → Rear → Left → Right`)  
**Hệ thống áp dụng:** PTIT CubeSat 1.2U (Bo nguồn & OBC `EPS_v1.2`, Bo cảm biến & truyền thông `sensor1`, Bo mở rộng `extra_board_v1.1`, Khung cơ khí 1.2U + Tấm Solar Cell `110 × 80 mm`)  
**Nguồn thiết kế kỹ thuật:** Thư mục `cad/` (`01_structure/`, `02_pcb_3d/`, `03_pcb_components/`, `04_peripherals/`, `05_hardware_and_wiring/`), `file/` và `pcb/` (`EPS_v1.2`, `sensor1`, `extra_board_v1.1`)  
**Kho hình ảnh minh họa:** Toàn bộ hình ảnh CAD 3D từng bước (`step_*.png`) và sơ đồ tích hợp mới nhất (`fig_*.png`) được tổng hợp tại `https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/`.

---

## Mục lục

1. [Tổng quan Hệ thống & Kiến trúc PTIT CubeSat 1.2U](#1-tổng-quan-hệ-thống--kiến-trúc-ptit-cubesat-12u)
2. [Chuẩn bị Kit, Hệ thống Jump cái trên các Tầng PCB dưới & An toàn ESD](#2-chuẩn-bị-kit-hệ-thống-jump-cái-trên-các-tầng-pcb-dưới--an-toàn-esd)
3. [Lab 1 & Lab 2 — Lắp cắm & Đo kiểm Bo Nguồn & OBC (`EPS_v1.2`)](#3-lab-1--lab-2--lắp-cắm--đo-kiểm-bo-nguồn--obc-eps_v12)
4. [Lab 3 & Lab 4 — Lắp cắm Bo Cảm biến & Truyền thông (`sensor1`)](#4-lab-3--lab-4--lắp-cắm-bo-cảm-biến--truyền-thông-sensor1)
5. [Lab 5 — Sử dụng Bo Mở rộng (`extra_board_v1.1`) & Bus hệ thống `2×16`](#5-lab-5--sử-dụng-bo-mở-rộng-extra_board_v11--bus-hệ-thống-216)
6. [Lab 6 — Xếp chồng Cụm Bo mạch & Lắp ráp Kết cấu Cơ khí CubeSat 1.2U](#6-lab-6--xếp-chồng-cụm-bo-mạch--lắp-ráp-kết-cấu-cơ-khí-cubesat-12u)
7. [Kiểm tra Nghiệm thu Tích hợp (AIT — Assembly, Integration & Test)](#7-kiểm-tra-nghiệm-thu-tích-hợp-ait--assembly-integration--test)

---

## 1. Tổng quan Hệ thống & Kiến trúc PTIT CubeSat 1.2U

Hệ thống vệ tinh giáo dục và thực hành **PTIT CubeSat 1.2U** được thiết kế theo triết lý **lắp cắm mô-đun không hàn (Plug-and-Play)** tương tự bộ huấn luyện HEPTA-SAT: toàn bộ linh kiện dán SMD, cổng USB-C, khe thẻ nhớ MicroSD, công tắc gạt, giắc JST và các hàng **Jump cái (Female Headers) / Đế IC** đều đã được gia công hàn sẵn trên mạch in. Học viên và kỹ sư thực hiện lắp ráp từng phân hệ thông qua thao tác **cắm module lên Jump cái**, **cắm dây cáp kết nối**, **xếp chồng 3 tầng bo** và **lắp ghép khung cơ khí 1.2U**.

![Hình 1: Tổng quan kết cấu vệ tinh PTIT CubeSat 1.2U và hệ trục tọa độ](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_01_system_overview_axes.png)
*Hình 1: Mô hình 3D tổng thể PTIT CubeSat 1.2U (`124 × 124 × 150 mm`), hệ trục tọa độ thân vệ tinh (`+X`, `+Y`, `+Z`) và thông số thiết kế cơ bản.*

### 1.1. Quy ước Hệ trục Tọa độ & Bố trí Các mặt

| Mặt vệ tinh | Trục tọa độ | Chi tiết cơ khí tương ứng (`cad/01_structure/`) | Chức năng lắp đặt chính |
|---|---|---|---|
| **Mặt trên (Top)** | `+Z` | `top` (`124×124×16.2 mm`) + `Body_RBF_pin` (`10.3×24.2×4.0 mm`) | Khe cài chốt an toàn **RBF** (`Body`) cắm từ ngoài vào trong đè lên công tắc hành trình `SS-5GL` (`RDS`) |
| **Mặt đáy (Bottom)** | `-Z` | `bottom` (`124×124×13.3 mm`) + `battery` (`80.5×79.5×11.0 mm`) | Mặt đáy đỡ cột spacer; khay chứa pin Li-ion (`battery`) đặt **bên trong** ở khoảng giữa mặt đáy và bo `EPS` (cách đều `~20.45 mm` bởi spacer `28.45 mm` dưới & `20.45 mm` trên) |
| **Mặt trước (Front)** | `+Y` | `rear_nothing` (`124×20.3×150.0 mm`) + `hold_camera` (`16×10×72.5 mm`) | Logo PTIT CubeSat, **Camera OV2640 + Đèn Flash LED** (`5×5 mm`) + **Module GNSS L76X** (anten gốm `24.6×24.6 mm`), ngàm `hold_camera` giấu kín bên trong |
| **Mặt sau (Rear)** | `-Y` | `front` (`124×20.3×150.0 mm`) | Cửa sổ bảo trì tiếp cận cổng `USB Type-C (J1)` & công tắc `POWER`/`SOURCE`, kèm **lỗ tròn `Ø15 mm`** để cắm thẳng anten LoRa 170 mm vào đầu **SMA** |
| **Mặt phải (Right)** | `-X` | `right_panel` (`2.0×110×124 mm`) + `solar_cell_110x80` (`110×80 mm`) | Nằm bên phải khi nhìn từ Mặt Trước (`+Y`); lắp tấm Solar Cell (`110 × 80 mm`) nối dây vào giắc `SOLAR` |
| **Mặt trái (Left)** | `+X` | `left` (`2.3×110×124 mm`) | Vách hông khung xương gia cường nằm bên trái khi nhìn từ Mặt Trước (`+Y`) |

### 1.2. Bản vẽ Phân rã Toàn bộ Hệ thống (Exploded Assembly View)

![Hình 2: Bản vẽ phân rã toàn bộ hệ thống PTIT CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_02_system_exploded_view.png)
*Hình 2: Bản vẽ phân rã 3D toàn bộ 10 chi tiết cơ khí (gồm tấm Solar Cell `110×80 mm`) và cụm 3 tầng bo mạch (`EPS_v1.2` → `sensor1` → `extra_board_v1.1`).*

### 1.3. Kiến trúc 3 Tầng Bo mạch Chuẩn hóa (`80 × 80 mm`)

1. **Tầng 1 (Dưới cùng) — Bo `EPS_v1.2` (OBC & Electrical Power System):** Tích hợp sẵn mạch bảo vệ/đóng cắt SMD, USB-C, khe MicroSD, công tắc, giắc JST và **6 cụm Jump cái** để cắm `ESP32`, `TP4056`, `CKCS BS01`, `Mini360`, `MAX17048` và ghép dọc qua `Bus 2×16 (J4)`.
2. **Tầng 2 (Giữa) — Bo `sensor1` (Sensor & Communication Board):** Tích hợp sẵn giắc `J2 (GPS)`, `J3 (CAM)`, **5 dãy Jump cái**, **1 đế IC DIP-14** và **Jump cái Bus `2×16 (J1)`** để cắm `GY-BMP280`, `MPU6500`, `GY-271`, `LoRa AS32/E32` và `74HC4066N`.
3. **Tầng 3 (Trên cùng) — Bo `extra_board_v1.1` (User Mission Board):** Hàn sẵn toàn bộ dãy Jump cái dạng breadboard (`a–h`), thanh breakout `J2`, thanh `GND (D1)` và thanh nguồn `+/- (J7, J8)` để cắm thử nghiệm tải nhiệm vụ mới bằng dây jump.

---

## 2. Chuẩn bị Kit, Hệ thống Jump cái trên các Tầng PCB dưới & An toàn ESD

### 2.1. Hệ thống Jump cái (Female Headers) & Đế cắm trên 2 Tầng PCB dưới

Để loại bỏ hoàn toàn thao tác hàn khi học viên lắp ráp và giúp tháo/lắp kiểm tra từng module dễ dàng trong quá trình thực hành Lab, hai tầng bo mạch phía dưới (`EPS_v1.2` và `sensor1`) được gia công hàn sẵn đầy đủ linh kiện dán SMD (chỉ có pad vàng tại linh kiện dán & jump header; lỗ khoan M3 không có vòng pad vàng), logo PTIT ở góc trái dưới PCB, cổng `USB-C`, khe `MicroSD (P1)`, giắc JST, các dãy **Jump cái bước `2.54 mm`** có lỗ cắm rõ ràng và **Đế IC**. Chân cắm kim loại trên toàn bộ 10 module cắm có màu **vàng kim** kèm ký hiệu chân sáng màu, như hai ảnh CAD nền bên dưới:

![Bo nền EPS_v1.2 đã hàn sẵn SMD, JST và toàn bộ Jump cái đen E1–E5, Bus J4](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01a_eps_base_ready.png)
![Bo nền sensor1 đã hàn sẵn SMD, JST J2/J3, Bus J1, Jump cái S1–S4 và đế DIP-14 S5](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03a_sensor_base_ready.png)
*Hình: Trạng thái bo nền `EPS_v1.2` (`E1–E6`) và `sensor1` (`S1–S6`) với toàn bộ linh kiện dán SMD, cổng JST và jump cái đen có lỗ cắm `2.54 mm` hàn sẵn.*

#### Bảng tổng hợp Jump cái bổ sung cho các tầng PCB dưới

| Tầng PCB | Mã vị trí | Quy cách Jump cái / Đế cắm (`2.54 mm`) | SL | Module cắm tương ứng | Bài Lab |
|---|---|---|---:|---|---|
| **Tầng 1 (`EPS_v1.2`)** | `E1` | **Jump cái `1×15`** (Female Header) | 2 | Vi điều khiển `U1 (ESP32-DevKit-M1)` | Lab 1 |
| **Tầng 1 (`EPS_v1.2`)** | `E2` | **Jump cái 6 chân** (`2×(1×2) + 2×(1×1)`) | 1 bộ | Module sạc Li-ion `D4 (TP4056)` | Lab 2 |
| **Tầng 1 (`EPS_v1.2`)** | `E3` | **Jump cái `1×2` (`VIN/GND/VOUT/GND`)** | 4 cụm | Module tăng áp 5V `U3 (CKCS BS01 — PCB đen)` | Lab 2 |
| **Tầng 1 (`EPS_v1.2`)** | `E4` | **Jump cái `1×2`** (Female Header) | 2 | Module hạ áp 3.3V `U2 (Mini360)` | Lab 2 |
| **Tầng 1 (`EPS_v1.2`)** | `E5` | **Jump cái `1×6` + Jump cái `1×2`** | 1 bộ | Module đo dung lượng pin `U7 (MAX17048)` | Lab 2 |
| **Tầng 1 (`EPS_v1.2`)** | `E6 (J4)` | **Jump cái xếp chồng chân dài `2×16`** | 1 | Bus hệ thống 32 chân nối lên `sensor1` | Lab 3 |
| **Tầng 2 (`sensor1`)** | `S1` | **Jump cái `1×6`** (Female Header) | 1 | Cảm biến áp suất `U1 (GY-BMP280)` | Lab 3 |
| **Tầng 2 (`sensor1`)** | `S2` | **Jump cái `1×10`** (Female Header) | 1 | Cảm biến quán tính `U2 (MPU6500/9250)` | Lab 3 |
| **Tầng 2 (`sensor1`)** | `S3` | **Jump cái `1×5`** (Female Header) | 1 | La bàn từ trường 3 trục `U3 (GY-271)` | Lab 3 |
| **Tầng 2 (`sensor1`)** | `S4` | **Jump cái `1×7` + Jump cái `1×3`** | 1 bộ | Module LoRa `U6 (AS32 / E32-TTL-100)` | Lab 4 |
| **Tầng 2 (`sensor1`)** | `S5` | **Đế IC `DIP-14`** (IC Socket 14 chân) | 1 | IC ghép kênh UART `U8 (74HC4066N)` | Lab 4 |
| **Tầng 2 (`sensor1`)** | `S6 (J1)` | **Jump cái xếp chồng chân dài `2×16`** | 1 | Bus 32 chân nối xuống `EPS` & lên `Extra` | Lab 3 & 5 |

> **GHI CHÚ VỀ CÁC LINH KIỆN ĐÃ GIA CÔNG SẴN (KHÔNG CẦN HÀN):**
> Toàn bộ linh kiện dán SMD (`R3–R12`, `C1–C2`, diode `D3 SS14`, MOSFET `U5 AO3401`, optocoupler `U6 PC817`), cổng `USB Type-C (J1)`, khe thẻ nhớ `MicroSD (P1)`, 2 công tắc trượt (`U4`, `U8`), các giắc `JST-GH` (`BAT`, `RDS`, `SOLAR`, `J2`, `J3`) và toàn bộ các dãy **Jump cái** trên cả 3 bo mạch đã được hàn hoàn thiện trước khi bàn giao kit thực hành.

### 2.2. Dụng cụ lắp ráp & kiểm tra cần thiết (Không dùng mỏ hàn)

| Nhóm dụng cụ | Chi tiết | Mục đích sử dụng |
|---|---|---|
| **Đo kiểm điện** | Đồng hồ vạn năng (DMM), nguồn thử DC `5.0V` (hoặc cáp USB-C), bộ dây jump cắm test đực-đực / đực-cái | Chỉnh áp `3.30V` cho `Mini360`, đo kiểm điện áp trên Jump cái Bus `J4`, thử mạch mở rộng trên `extra_board` |
| **Lắp ráp cơ khí** | Tua-vít 4 cạnh (bake Phillips `+`) cỡ `M3` & `M2.5`, tua-vít nhỏ 2 cạnh (chỉnh biến trở `Mini360`), kìm mũi nhọn | Siết trụ Spacer đồng M3 & 36 vít 4 cạnh vàng đồng, lắp 6 mặt khung 1.2U, giá `hold_camera` ẩn & tấm `Solar Cell` |
| **Vật tư cơ khí** | Hệ trụ đồng Spacer M3 5 tầng (`28.45 mm`, `20.45 mm`, `19.0 mm`, `17.0 mm`, `31.57 mm`), bộ 36 vít 4 cạnh vàng đồng (`M3 × 10/9/5.5 mm`, `M2.5 × 7.5 mm`) | Treo khay pin ở giữa, nâng 3 tầng bo ngang lỗ anten SMA và cố định toàn bộ kết cấu cơ khí |

### 2.3. Nguyên tắc An toàn Bắt buộc

> **CẢNH BÁO AN TOÀN ĐIỆN & TĨNH ĐIỆN (ESD):**
> - Xả tĩnh điện tay trước khi cầm `ESP32`, các cảm biến I2C (`BMP280`, `MPU6500`, `GY-271`), `MAX17048` và IC `74HC4066N`.
> - **Luôn gạt công tắc `U4 (POWER) = OFF` và ngắt nguồn USB/Pin trước khi cắm hoặc rút bất kỳ module nào ra khỏi Jump cái.**
> - **Bắt buộc kiểm tra/chỉnh điện áp đầu ra của `Mini360 (U2)` về đúng `3.30V ± 0.05V` TRƯỚC KHI CẮM lên bo `EPS_v1.2`** — điện áp vượt `3.6V` sẽ làm cháy cảm biến 3.3V và Camera!
> - **Vặn chặt anten SMA vào module LoRa `U6` trước khi cấp nguồn phát RF.**

---

## 3. Lab 1 & Lab 2 — Lắp cắm & Đo kiểm Bo Nguồn & OBC (`EPS_v1.2`)

### 3.1. Danh mục Linh kiện Thao tác Lắp cắm trên Bo `EPS_v1.2` (Không bao gồm SMD hàn sẵn)

| STT | Ký hiệu | Tên Module / Linh kiện cắm lắp | Vị trí Jump cái / Cổng | SL | Bài Lab |
|---:|---|---|---|---:|---|
| 1 | `U1` | Vi điều khiển `ESP32-DevKit-M1` (30 chân) | `E1` — 2× Jump cái `1×15` | 1 | Lab 1 |
| 2 | `MicroSD` | Thẻ nhớ MicroSD (định dạng FAT32) | Khe `P1` (mặt dưới, hàn sẵn) | 1 | Lab 1 |
| 3 | `D4` | Module sạc Li-ion `TP4056` (6 chân đực vàng, đã gỡ cổng Type-C trên module) | `E2` — Jump cái 6 chân | 1 | Lab 2 |
| 4 | `U3` | Module tăng áp 5V `CKCS BS01` (PCB đen) | `E3` — Jump cái `1×2` | 1 | Lab 2 |
| 5 | `U2` | Module hạ áp 3.3V `DSN-Mini-360` | `E4` — Jump cái `1×2` | 1 | Lab 2 |
| 6 | `U7` | Module đo dung lượng pin `MAX17048` (6+2 chân) | `E5` — Jump cái `1×6` + `1×2` | 1 | Lab 2 |
| 7 | `BAT / RDS / SOLAR` | Cáp Pin Li-ion 1S, Công tắc tách RDS, Cáp Solar | Giắc `JST-GH 2P` (hàn sẵn) | 3 | Lab 2 & 6 |

---

### 3.2. Lab 1 — Cắm Thẻ nhớ `MicroSD`, Vi điều khiển `ESP32` & Kiểm tra Bo `EPS_v1.2`

1. **Cắm thẻ nhớ `MicroSD` vào khe `P1` (Mặt dưới `EPS_v1.2`):** Lật mặt dưới bo `EPS_v1.2` (kiểm tra sẵn khe `ST-TF-003A P1` và 4 điện trở kéo SMD), đẩy nhẹ thẻ nhớ MicroSD (đã format `FAT32`) từ mép ngoài vào khe `P1` cho tới khi khớp lẫy giữ (nên cắm sẵn trước khi lắp bo vào khung cơ khí).
   ![Cắm thẻ nhớ MicroSD vào khe P1 mặt dưới EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03_microsd_p1.png)
2. **Cắm Vi điều khiển `U1 (ESP32-DevKit-M1)` vào `E1`:**
   - Gạt công tắc `U4 (POWER) = OFF` (gạt trái). Căn thẳng cả 2 hàng 15 chân của `ESP32` vào 2 hàng Jump cái đen `E1 (1×15)` trên bo EPS.
   - **Kiểm tra đúng chiều:** cổng Micro-USB và cặp chân `3V3 / VIN` hướng **lên cạnh TRÊN** của PCB; cặp chân `D23 / EN` hướng xuống phía **DƯỚI**, đầu ăng-ten PCB hướng xuống vùng bo trống rồi ấn thẳng đứng.
   ![Hướng dẫn cắm ESP32-DevKit-M1 lên E1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01b_obc_esp32_exploded.png)
3. **Kiểm tra độ khít chân OBC trên `EPS_v1.2`:** Quan sát dọc hai bên đế `E1` đảm bảo đủ 30 chân lọt khít hoàn toàn và giữ trống `E2..E5` cho Lab 2.
   ![Hoàn tất cắm ESP32 trên bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01c_obc_esp32_installed.png)
4. **Quy ước 2 công tắc (đã hàn sẵn):** `U4 (POWER)` gạt **TRÁI = OFF** / **PHẢI = ON**; `U8 (SOURCE)` gạt **TRÁI = WIRE** (sạc USB-C `J1`) / **PHẢI = SOLAR**.

---

### 3.3. Lab 2 — Cắm Tuần tự 4 Module Nguồn & Đấu dây Test bàn (`TP4056`, `CKCS BS01`, `Mini360`, `MAX17048`)

1. **Cắm Module Sạc `D4 (TP4056)` vào `E2`:** Đảm bảo `U4 = OFF`. Trên phiên bản kit thực tế, module `TP4056` đã được **gỡ bỏ cổng USB Type-C trên module** (nguồn sạc `5V` đi qua cổng `USB-C J1` cố định trên `EPS_v1.2`). Căn đủ 6 chân đực màu vàng (`2+2+2`) vào cụm Jump cái đen `E2` rồi ấn thẳng đứng.
   ![Lắp tuần tự TP4056 vào E2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02a_tp4056.png)
2. **Cắm Module Tăng áp `U3 (CKCS BS01 — mạch màu đen)` vào `E3`:** Căn đúng chiều `VIN+/VIN-` và `5V OUT+/OUT-` theo ký hiệu chân sáng màu trên module và silkscreen `Boost Converter`, ấn khít chân cắm vàng vào cụm Jump cái đen `E3`.
   ![Lắp tuần tự Boost CKCS BS01 màu đen vào E3](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02b_boost_bs01.png)
3. **Hiệu chỉnh trước & cắm Module Hạ áp `U2 (Mini360)` vào `E4` (BẮT BUỘC CHỈNH ÁP TRƯỚC KHI CẮM):**
   - Cấp nguồn thử `5.0V` vào `IN+/IN-` của `Mini360` rời, đo `OUT+/OUT-` bằng DMM và xoay nhẹ chiết áp tới đúng **`3.30V ± 0.05V`**.
   - Ngắt nguồn thử, cắm `U2` vào cụm Jump cái đen `E4` đúng **chiều mũi tên `VIN → VOUT`**.
   ![Hiệu chỉnh 3.30V và lắp Mini360 vào E4](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02c_mini360.png)
4. **Cắm Module Giám sát Pin `U7 (MAX17048)` vào `E5`:** Căn đồng thời hàng 6 chân I2C (`VCC, GND, SCL, SDA, INT, QSTART`) và 2 chân `BAT+/BAT-` vào cụm Jump cái đen `E5`, ấn phẳng sát đế.
   ![Lắp tuần tự MAX17048 vào E5](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02d_max17048.png)
5. **Cắm dây `Pin Li-Po (BAT)`, `Công tắc RDS` & `Solar Cell (SOLAR)` thuộc phân hệ EPS:**
   - Xác nhận `U4 = OFF`. Đối chiếu cực dây Đỏ (`Pin 2: +`) / Đen (`Pin 1: -`), cắm giắc JST của **Pin Li-Po** vào cổng **`BAT`** (mép dưới-phải), cắm giắc của công tắc hành trình **`SS-5GL`** vào cổng **`RDS`** (mép trên-phải), và cắm giắc tấm **`Solar Cell`** vào cổng **`SOLAR`** (mặt dưới `EPS_v1.2`).
   ![Cắm dây BAT và RDS test bàn](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02e_eps_wiring_bat_rds.png)
6. **Cố định Spacer 2 mặt tầng 1, đặt `Khay pin` & Gạt công tắc kiểm tra:**
   - **Lắp Spacer 2 mặt cho `EPS_v1.2` trước khi đưa khay pin vào:** Lắp `4 × Spacer đực-cái 19.0 mm` lên mặt trên `EPS_v1.2` (đầu đực hướng xuống mặt trên PCB) và `4 × Spacer 2 đầu cái 20.45 mm` ở mặt dưới `EPS_v1.2`.
   - **Đưa `Khay pin` & `Pin Li-Po` vào vị trí:** Đặt `Khay pin` (`battery`, thực thể tách rời với viên pin) vào dưới spacer `20.45 mm`, đặt viên `Pin Li-Po` vào lòng khay sao cho dây JST `BAT` đi gọn qua **rãnh chữ U ở cạnh `+Y`** của khay (không cấn thành khay hay trụ spacer), rồi bắt `4 × Spacer đực-cái 28.45 mm` từ mặt dưới khay pin.
   - **Kiểm tra hoàn thiện Lab 2:** Xác nhận đủ 5 module, 3 giắc (`BAT`, `RDS`, `SOLAR`) và gạt thử công tắc `U4 / U8` trước khi đo DMM 6 bước.
   ![Trạng thái hoàn chỉnh bo EPS_v1.2 sau Lab 2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02_eps_connectors_switches.png)

---

### 3.4. Lab 2 (Kiểm tra) — Đo kiểm Điện áp 6 Bước trên Jump cái Bus `J4`

![Hình 7: Sơ đồ khối nguồn và quy trình đo kiểm điện áp trên Jump cái Bus J4](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_07_eps_power_check_diagram.png)
*Hình 7: Sơ đồ khối phân phối nguồn `EPS_v1.2`, vị trí cắm que đo trên Jump cái `J4` và bảng kiểm tra 6 bước.*

Thực hiện lần lượt **6 bước kiểm tra** trước khi xếp chồng bo `sensor1`:
1. **Đo nguội (chưa cấp nguồn):** Đo điện trở giữa `VIN ↔ GND`, `3V3 ↔ GND`, `3V3_source ↔ GND` trên Jump cái `J4` phải `> 10 kΩ` (xác nhận không cắm ngược module gây ngắn mạch).
2. **Kiểm tra sạc USB:** Gạt `U4 = OFF`, `U8 = WIRE`, cắm cáp USB-C vào `J1` → đo `5V+ ↔ GND` trên `D4` đạt `4.8V ~ 5.2V`, đèn báo trên `TP4056` sáng.
3. **Kiểm tra Pin:** Xác nhận đúng cực dây Đỏ (`Pin 2: VBAT+`) / Đen (`Pin 1: VBAT-`) trước khi cắm vào `BAT` → đo `B+ ↔ B-` đạt `3.5V ~ 4.2V`.
4. **Kiểm tra nguồn 5V Boost:** Cắm dây nối tắt tạm vào giắc `RDS` (mô phỏng chốt RBF đã rút), gạt `U4 = ON` → đo `J4` chân `15 (VIN) ↔ 14 (GND)` đạt `4.4V ~ 4.7V`.
5. **Kiểm tra nguồn `3V3` ESP32:** Đo `J4` chân `30 (3V3) ↔ 29 (GND)` đạt `3.25V ~ 3.35V`.
6. **Kiểm tra nguồn `3V3_source` (Mini360):** Kích hoạt nhánh nguồn phụ, đo `J4` chân `32 (3V3_source) ↔ 31 (GND)` đạt **`3.25V ~ 3.35V`**. Nếu `> 3.6V`, ngắt `U4 = OFF` ngay, rút `U2` khỏi Jump cái và chỉnh lại biến trở!

---

## 4. Lab 3 & Lab 4 — Lắp cắm Bo Cảm biến & Truyền thông (`sensor1`)

### 4.1. Danh mục Linh kiện Thao tác Lắp cắm trên Bo `sensor1`

| STT | Ký hiệu | Tên Module / Linh kiện cắm lắp | Vị trí Jump cái / Cổng | SL | Bài Lab |
|---:|---|---|---|---:|---|
| 1 | `U1` | Cảm biến áp suất & nhiệt độ `GY-BMP280` | `S1` — Jump cái `1×6` | 1 | Lab 3 |
| 2 | `U2` | Cảm biến quán tính 6 trục `MPU6500` / `MPU9250` | `S2` — Jump cái `1×10` | 1 | Lab 3 |
| 3 | `U3` | La bàn từ trường 3 trục `GY-271` | `S3` — Jump cái `1×5` | 1 | Lab 3 |
| 4 | `U8` | IC chuyển mạch tương tự `74HC4066N` (`DIP-14`) | `S5` — Đế IC `DIP-14` | 1 | Lab 4 |
| 5 | `U6` | Module LoRa `AS32 / E32-TTL-100` + Anten SMA | `S4` — Jump cái `1×7` + `1×3` | 1 | Lab 4 |
| 6 | `GPS / CAM` | Cáp module GPS & Cáp module Camera (`JST-GH 4P`) | Cổng `J2 (GPS)` & `J3 (CAM)` hàn sẵn | 2 | Lab 4 |

---

### 4.2. Lab 3 — Cắm Tuần tự Cụm Cảm biến I2C lên Jump cái (`GY-BMP280`, `MPU6500`, `GY-271`)

1. **Cắm `U1 (GY-BMP280)` vào Jump cái `S1 (1×6)`:** Đối chiếu chiều chân từ phải sang trái là `VCC – GND – SCL – SDA – CSB – SDO` khớp silkscreen. Địa chỉ I2C cố định sẵn trên mạch là **`0x76`**.
   ![Lắp tuần tự GY-BMP280 vào S1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03b_bmp280.png)
2. **Cắm `U2 (MPU6500 / MPU9250)` vào Jump cái `S2 (1×10)`:** Căn thẳng 10 chân từ trên xuống dưới (`VCC` trên cùng → `FSYNC` dưới cùng), ấn phẳng song song mặt PCB. Địa chỉ I2C cố định sẵn là **`0x68`**.
   ![Lắp tuần tự MPU6500 vào S2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03c_mpu6500.png)
3. **Cắm `U3 (GY-271)` vào Jump cái `S3 (1×5)`:** Căn khớp thứ tự `VCC – GND – SCL – SDA – DRDY` từ phải sang trái. Không dùng ốc thép nhiễm từ ngay sát `GY-271` (ưu tiên trụ đồng Spacer M3).
   ![Lắp tuần tự GY-271 vào S3](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03d_gy271.png)

---

### 4.3. Lab 4 — Cắm IC `74HC4066N`, Module LoRa `U6` & Cáp `GPS / CAM`

1. **Cắm IC `U8 (74HC4066N)` vào Đế IC `DIP-14 (S5)`:** Kiểm tra 14 chân thẳng đều, căn **vết khuyết chân 1 trên vỏ IC hướng LÊN TRÊN** khớp đúng vết khuyết trên đế `DIP-14` rồi ấn đều hai đầu. Đọc **GPS** đặt `D12 = HIGH, D14 = LOW`; chụp **Camera** đặt `D12 = LOW, D14 = HIGH`.
   ![Lắp tuần tự IC 74HC4066N vào đế DIP-14 S5](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03e_74hc4066.png)
2. **Cắm dây cáp `J2 (GPS)` và `J3 (CAM)` (CHÚ Ý CỰC TÍNH KHÁC NHAU!):**
   - **`J2 (GPS)`:** Pin 1 = `RX (D17)`, Pin 2 = `TX (→ 4066 1Z)`, Pin 3 = `GND`, **Pin 4 = `VCC (VIN 5V)`**.
   - **`J3 (CAM)`:** **Pin 1 = `VCC (3V3_source)`**, Pin 2 = `GND`, Pin 3 = `RX (D17)`, Pin 4 = `TX (→ 4066 2Z)`.
   - **Tuyệt đối không cắm nhầm dây cáp giữa cổng `J2` và `J3`** vì khác nhau cả vị trí chân lẫn mức điện áp (`5V` vs `3.3V`)!
   ![Cắm tuần tự cáp 4P GPS (J2) và Camera (J3)](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03f_gps_cam_wires.png)
3. **Cắm Module LoRa `U6 (AS32 / E32-TTL-100)` vào Jump cái `S4 (1×7 + 1×3)` & Vặn Anten SMA:**
   - Căn đồng thời hàng 7 chân tín hiệu (`MD0..GND`) và 3 chân giữ cơ khí màu vàng gần đầu SMA cái (hàn liền mép bo `U6`) vào đế đen `S4`, ấn thẳng đứng.
   - Hệ thống chỉ sử dụng **2 loại đầu nối SMA**: **SMA cái** gắn liền trên module LoRa `U6` và **SMA đực** trên anten LoRa 170 mm (`TX433-JKS-20`). Trong Lab 4/5, vặn sẵn anten SMA đực vào `U6` để kiểm tra RF; khi chuyển sang lắp Mặt Sau (`-Y`) ở Lab 6, **tháo tạm anten ra**, lắp mặt khung `-Y` rồi mới xuyên thẳng anten qua lỗ `Ø15 mm` vặn chặt lại vào SMA cái (không dùng dây IPEX hay đai ốc bắt khung).
   ![Lắp tuần tự module LoRa vào S4](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04a_lora_exploded.png)
   ![Hoàn thiện bo sensor1 với module LoRa, anten SMA 170mm và cáp GPS/CAM](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04b_sensor_complete.png)

---

## 5. Lab 5 — Sử dụng Bo Mở rộng (`extra_board_v1.1`) & Bus hệ thống `2×16`

### 5.1. Hướng dẫn Sử dụng `extra_board_v1.1` (Hàn sẵn toàn bộ Jump cái Breadboard)

Bo mạch `extra_board_v1.1` nằm ở tầng trên cùng, đã hàn sẵn đầy đủ **Jump cái chân dài `J1`**, **Jump cái Breakout `J2`**, **Jump cái mass `D1`**, **lưới Jump cái Breadboard `J3–J6`** (`a–d` và `e–h`) và **2 thanh nguồn `+/-` (`J7, J8`)** giúp sinh viên cắm thử nghiệm tải nhiệm vụ mới hoàn toàn không cần hàn.

![Hình 11: Sử dụng Bo mạch Mở rộng extra_board_v1.1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_11_extra_board_assembly.png)
*Hình 11: Bản đồ các dãy Jump cái hàn sẵn trên `extra_board_v1.1`, mô hình 3D hoàn chỉnh và hướng dẫn cắm dây jump.*

| STT | Ký hiệu | Loại Jump cái hàn sẵn (`2.54 mm`) | SL | Vai trò trên Bo Mở rộng |
|---:|---|---|---:|---|
| 1 | `J1` | Jump cái chân dài `2×16` | 1 | Nhận Bus 32 chân từ tầng `sensor1` / `EPS` |
| 2 | `J2` | Jump cái `2×16` Breakout | 1 | Xuất sẵn: `3×5V`, `3×3.3V`, `SDA/SCL`, `TX0/RX0`, `D4, D5, D13, D18, D19, D23` |
| 3 | `D1` | Jump cái `1×16` GND | 1 | Thanh mass chung (16 lỗ `GND` nối thông dọc) |
| 4 | `J3, J4, J5, J6` | 4× Jump cái `2×16` | 4 | Lưới Breadboard 16 hàng: hàng ngang (`a–b–c–d`) nối thông, (`e–f–g–h`) nối thông |
| 5 | `J7, J8` | 2× Jump cái `2×16` | 2 | 2 thanh nguồn trên/dưới (`+` và `-` độc lập — dùng dây jump nối từ `J2`/`D1` sang tùy áp tải) |

---

### 5.2. Sơ đồ Xếp chồng 3 Bo & Bảng Giao diện Điện Bus 32 chân (`2×16`)

![Hình 12: Sơ đồ xếp chồng 3 bo mạch và Bảng giao diện điện Bus 32 chân](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_12_bus_interface_stacking.png)
*Hình 12: Thứ tự xếp chồng 3 tầng bo (`EPS_v1.2` → `sensor1` → `extra_board_v1.1`) và bảng phân chân đầy đủ 32 tín hiệu Bus `2×16`.*

| Chân | Tên tín hiệu | Mức áp / Giao thức | Thiết bị trên `EPS_v1.2` | Thiết bị trên `sensor1` | Đưa ra `J2` (`extra_v1.1`) |
|---:|---|---|---|---|---|
| 1 | `EN` | Reset (3.3V) | `ESP32` Pin 1 | — | — |
| 2–5 | `VP, VN, D34, D35` | ADC1 (Input) | `ESP32` Pin 2–5 | — | — |
| 6–10 | `D32, D33, D25, D26, D27` | GPIO / UART | `ESP32` Pin 6–10 | LoRa `U6` (`MD0, MD1, RXD, TXD, AUX`) | — |
| 11–12 | `D14, D12` | GPIO (Select) | `ESP32` Pin 11–12 | `74HC4066N`: `D14=2E (CAM)`, `D12=1E (GPS)` | — |
| 13 | `D13` | `SPI_CS` | MicroSD `P1` (`DAT3`) | — | Có (`J2` Pin 13, 29) |
| 14 | `GND` | `0V` | Mass chung | Mass chung | `D1` (16 chân) |
| 15 | `VIN` | `~4.6–5.0V` | Đầu ra Boost `U3` | LoRa `U6`, `74HC4066`, `J2 (GPS)` | Có (`5V`: Pin 1–3, 17–19) |
| 16 | `D23` | `SPI_MOSI` | MicroSD `P1` (`CMD`) | — | Có (`J2` Pin 16, 32) |
| 17 | `D22` | `I2C_SCL` | `MAX17048 (U7)` | `BMP280`, `MPU6500`, `GY-271` | Có (`SCL`: Pin 8, 24) |
| 18–19 | `TX0, RX0` | `UART0` | `ESP32` Debug/Flash | — | Có (`TX/RX`: Pin 9–10, 25–26) |
| 20 | `D21` | `I2C_SDA` | `MAX17048 (U7)` | `BMP280`, `MPU6500`, `GY-271` | Có (`SDA`: Pin 7, 23) |
| 21–22 | `D19, D18` | `SPI_MISO / CLK` | MicroSD `P1` | — | Có (`J2` Pin 14–15, 30–31) |
| 23 | `D5` | GPIO / CS | `ESP32` Pin 23 | — | Có (`J2` Pin 12, 28) |
| 24–25 | `D17, D16` | `UART2_TX / RX` | `ESP32` Pin 24–25 | `D17` → RX GPS/CAM; `D16` ← `74HC4066` | — |
| 26–28 | `D4, D2, D15` | GPIO | `ESP32` Pin 26–28 | — | `D4` ra `J2` (Pin 11, 27) |
| 29, 31 | `GND` | `0V` | Mass chung | Mass chung | `D1` |
| 30 | `3V3` | `3.3V` (ESP32) | MicroSD `P1`, `MAX17048` | — | Có (`3V`: Pin 4–6, 20–22) |
| 32 | `3V3_source` | `3.3V` (Mini360) | Đầu ra Buck `U2` | `BMP280`, `MPU6500`, `GY-271`, `J3 (CAM)` | — |

---

## 6. Lab 6 — Xếp chồng Cụm Bo mạch & Lắp ráp Kết cấu Cơ khí CubeSat 1.2U

### 6.1. Danh mục Chi tiết Cơ khí (`cad/01_structure/`)

| STT | Tên chi tiết trong thư mục CAD | Kích thước bao (`X × Y × Z`, mm) | Vị trí lắp đặt | SL |
|---:|---|---|---|---:|
| 1 | `bottom.step` | `124.0 × 124.0 × 13.3` | Mặt đáy `-Z` (đỡ cột spacer đáy–pin & ray dẫn hướng) | 1 |
| 2 | `battery.step` | `80.5 × 79.5 × 11.0` | Khay chứa Pin Li-ion đặt **bên trong** ở khoảng giữa `bottom` và bo `EPS` | 1 |
| 3 | `rear_nothing.step` | `124.0 × 20.3 × 150.0` | **Mặt Trước (`+Y`)**: cửa sổ Camera + Flash LED (`5×5 mm`) + GNSS L76X (`26×26 mm`) & logo | 1 |
| 4 | `front.step` | `124.0 × 20.3 × 150.0` | **Mặt Sau (`-Y`)**: cửa sổ thao tác USB/công tắc & lỗ `Ø15 mm` cắm thẳng anten LoRa SMA | 1 |
| 5 | `left.step` | `2.3 × 110.0 × 124.0` | Vách hông khung xương **mặt Trái (`+X`)** | 1 |
| 6 | `right_panel.step` | `2.0 × 110.0 × 124.0` | Vách hông **mặt Phải (`-X`)** (đỡ tấm Solar Cell `110×80 mm`) | 1 |
| 7 | `hold_camera.step` | `16.0 × 10.0 × 72.5` | Giá kẹp cố định module Camera **giấu hoàn toàn bên trong** tại Mặt Trước (`+Y`) | 1 |
| 8 | `solar_cell_110x80.step` | `2.9 × 80.0 × 110.0` | Tấm pin quang điện Solar Cell (`110×80 mm`, 18 cell xanh lam) gắn vách Phải `-X` | 1 |
| 9 | `top.step` | `124.0 × 124.0 × 16.2` | Nắp trên `+Z` (khe cài chốt an toàn RBF & công tắc hành trình `RDS`) | 1 |
| 10 | `Body_RBF_pin.step` | `10.3 × 24.2 × 4.0` | Chốt an toàn trước khi bay **RBF (cắm từ ngoài vào trong)** | 1 |

---

### 6.2. Bước 5.1 — Xếp chồng Cụm 3 Bo mạch (Dùng lại Spacer Tầng 1 từ Lab 2)

![Hình 13: Xếp chồng 3 bo mạch và treo khay pin giữa đáy và EPS](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_13_board_stack_assembly.png)
*Hình 13: (a) Xếp chồng 3 tầng bo mạch qua Jump cái Bus `2×16` và trụ đồng Spacer `19.0 / 17.0 mm`; (b) Treo khay pin `battery` giữa mặt đáy `bottom` (`28.45 mm`) và bo `EPS` (`20.45 mm`).*

1. **Kiểm tra cụm tầng 1 (`EPS_v1.2`) & Khay pin (`battery`) đã lắp ở Lab 2:** Gạt `U4 = OFF`, đảm bảo thẻ nhớ MicroSD đã cắm vào khe `P1`. Tầng 1 đã có sẵn `4 × Spacer đực-cái 19.0 mm` trên mặt trên, `4 × Spacer 2 đầu cái 20.45 mm` dưới mặt dưới, `Khay pin` chứa `Pin Li-Po` (dây đi qua rãnh U `+Y` vào `BAT`) và `4 × Spacer đực-cái 28.45 mm` phía dưới — **không lắp lặp lại bộ spacer `19.0 mm`**.
2. **Ghép tầng 2 (`sensor1`):** Đặt bo `sensor1` lên 4 trụ Spacer `19.0 mm` sẵn có trên `EPS_v1.2`, căn thẳng hàng đồng thời **32 chân Bus `J1` vào Jump cái `J4`** và 4 lỗ góc M3 rồi ấn đều tay thẳng đứng xuống. Mức nâng này giúp **đầu nối SMA cái hàn liền trên LoRa `U6` nằm ngang hàng chính xác với lỗ tròn `Ø15 mm` ở Mặt Sau (`-Y`)**.
3. **Ghép tầng 3 (`extra_board_v1.1`):** Lắp `4 × Spacer đực-cái 17.0 mm` lên `sensor1` (đầu đực hướng xuống mặt trên PCB), căn thẳng Bus `J1`, ấn khít bo `extra_board_v1.1` rồi vặn `4 × Spacer đỉnh 31.57 mm` lên trên cùng.
4. **Hướng lắp cụm bo trong khung:** Xoay cụm 3 bo sao cho cổng USB-C (`J1`), 2 công tắc (`U4`, `U8`) và đầu nối SMA cái anten LoRa hướng ra **Mặt Sau (`-Y`, `front`)**.

---

### 6.3. Bước 5.2 & 5.3 — Lắp ráp 6 Mặt Khung theo Trình tự Chuẩn (`Bottom → Top → Front → Rear → Left → Right`)

![Hình 14: Lắp ráp khung kết cấu cơ khí CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_14_chassis_frame_assembly.png)
*Hình 14: Trình tự lắp từng mặt khung tuần tự: Đáy (`-Z`) → Nắp trên (`+Z`) + Limit Switch `RDS` & RBF → Mặt Trước (`+Y`) + CAM/GPS → Mặt Sau (`-Y`) + Anten SMA → Mặt Trái (`+X`) → Mặt Phải (`-X`) + Solar Cell.*

1. **Bước 1 — Mặt Đáy (`bottom`, `-Z`):** Đặt cụm 3 tầng bo + khay pin lên mặt đáy `bottom` sao cho 4 trụ `Spacer 28.45 mm` khớp 4 lỗ góc, bắt 4 vít 4 cạnh vàng đồng M3 từ dưới đáy lên.
2. **Bước 2 — Mặt Trên (`top`, `+Z`) & Công tắc `RDS`:** Giữ giắc JST `RDS` của `Limit Switch (SS-5GL)` cắm cố định trên `EPS_v1.2`, kéo công tắc cùng dây lên bắt 2 vít cố định vào mặt `top` trước. Sau đó hạ mặt `top (+Z)` lên 4 spacer đỉnh `31.57 mm`, bắt 8 vít 4 cạnh vàng đồng và cài chốt đỏ **`Body` (RBF Pin) từ ngoài vào trong (`-Y → +Y`)**.
3. **Bước 3 — Mặt Trước (`rear_nothing`, `+Y`) & Cụm `CAM + Flash + GPS`:** Đưa Mặt Trước `+Y` vào vị trí, kéo cáp `J2 (GPS)` và `J3 (CAM)` (tránh đi xuyên qua bo/khung), lắp ngàm `hold_camera` cố định Camera OV2640 + Flash `5×5 mm` + GNSS L76X từ **phía trong**, sau đó quay ra **phía ngoài** bắt vít cố định và ghép mặt `+Y` vào khung.
4. **Bước 4 — Mặt Sau (`front`, `-Y`) & Lắp lại Anten SMA:** Tháo tạm anten LoRa 170 mm (nếu đang vặn từ Lab 4/5), ghép mặt `-Y` (cửa sổ USB/công tắc & lỗ `Ø15 mm`) và bắt vít cố định vào khung, sau đó xuyên thẳng đầu **SMA đực** của anten qua lỗ `Ø15 mm` vặn chặt vào **SMA cái** trên `U6`.

---

### 6.4. Hoàn thiện Hai Vách Hông (`Left +X` → `Right -X` & `Solar Cell`)

![Hình 15: Lắp cụm CAM/GPS ẩn trong, đóng nắp Top +Z & chốt RBF trước rồi gắn Solar Cell -X sau cùng](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_15_payload_solar_top_assembly.png)
*Hình 15: Chi tiết lắp đặt CAM/GPS ẩn trong (`+Y`), cố định Top `+Z` & RBF trước khi luồn dây `SOLAR` qua vách Phải `-X` và bắt vít tấm `Solar Cell 110×80 mm`.*

5. **Bước 5 — Mặt Trái (`left`, `+X`):** Lắp vách hông trái (mặt nhìn xuyên) và bắt vít 4 cạnh vàng đồng cố định vào khung.
6. **Bước 6 — Mặt Phải (`right_panel`, `-X`) & Tấm `Solar Cell 110 × 80 mm` (SAU CÙNG):** Tháo tạm giắc `SOLAR` trên `EPS_v1.2` để luồn dây tấm `Solar Cell` qua lỗ tròn trên vách `right_panel`, quan sát từ phía trong để cắm chặt lại giắc `SOLAR` vào `EPS_v1.2` (dây uốn dưới nền tấm pin, không đè xuyên qua cell). **Chỉ sau khi mặt Top (`+Z`) và vách `right_panel` đã cố định chắc chắn**, mới đặt tấm `Solar Cell 110 × 80 mm` lên mặt `-X` và bắt 4 vít hoàn tất.

---

## 7. Kiểm tra Nghiệm thu Tích hợp (AIT — Assembly, Integration & Test)

![Hình 16: 4 góc nhìn hoàn thiện đa chiều và Bảng kiểm tra AIT](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_16_final_integration_views.png)
*Hình 16: Bốn góc nhìn nghiệm thu hoàn thiện PTIT CubeSat 1.2U và Danh mục kiểm tra AIT 6 hạng mục.*

| STT | Hạng mục kiểm tra | Quy trình thực hiện | Tiêu chuẩn đạt (Pass Criteria) | Kết quả |
|---:|---|---|---|---|
| **1** | **Ngoại quan & Cơ khí** | Đo kích thước `124 × 124 × 150 mm`, kiểm tra 36 vít 4 cạnh vàng đồng, ngàm CAM giấu kín, Solar mặt `-X` | Khung vuông góc, không kẹt dây, không lỏng vít | `[ ] Đạt` |
| **2** | **Jump cái, Spacer & Pin** | Kiểm tra khay pin treo giữa đáy–EPS (`28.45 / 20.45 mm`), 3 tầng bo song song (`19.0 / 17.0 mm`) | 32 chân Bus cắm khít 100%, khay pin cách đều `~20.45 mm` | `[ ] Đạt` |
| **3** | **Nguồn & Sạc (`EPS`)** | Rút chốt RBF ra ngoài, gạt `U4=ON`, đo `VIN`, `3V3`, `3V3_source`; test `BAT`, sạc USB (`WIRE`) & `SOLAR` | `VIN ≈ 4.5–4.7V`, `3V3 = 3.30V ± 5%`, `3V3_source = 3.30V ± 5%` | `[ ] Đạt` |
| **4** | **Bus I2C & MicroSD** | Nạp bài test quét I2C & đọc/ghi MicroSD lên `ESP32` | Nhận đủ `MAX17048 (0x36)`, `BMP280 (0x76)`, `MPU6500 (0x68)`, `GY-271`; ghi SD thành công | `[ ] Đạt` |
| **5** | **UART Mux & LoRa SMA** | Chuyển kênh `74HC4066` (`D12=GPS`, `D14=CAM`); phát gói tin qua anten 170 mm nối thẳng SMA lỗ `-Y` | Nhận GPS, ảnh Camera + Flash tại Mặt Trước, trạm đất thu RF ổn định | `[ ] Đạt` |
| **6** | **An toàn Chốt RBF** | Giữ `U4=ON`, đẩy chốt đỏ `Body` từ ngoài vào khe nắp trên → đo nguồn qua `RDS`; sau đó rút chốt ra | Cài chốt = `0V` (tắt hẳn); Rút chốt = tự khởi động lại | `[ ] Đạt` |

---

### 7.2. Ghi chú Bảo trì & Khắc phục Sự cố Thường gặp

| Triệu chứng | Nguyên nhân khả dĩ | Biện pháp xử lý |
|---|---|---|
| Bật `U4 = ON` nhưng ESP32 không lên nguồn | Chưa rút chốt RBF ra ngoài hoặc chưa nối giắc `RDS`; pin tụt áp `< 3.0V` bị mạch bảo vệ DW01 cắt | Kiểm tra giắc `RDS` (hoặc cắm jumper thử khi test bàn); cắm sạc USB-C (`U8=WIRE`) kích lại mạch bảo vệ TP4056 |
| Không quét thấy cảm biến `BMP280 / MPU6500 / GY-271` trên I2C | Chưa cấp nguồn nhánh `3V3_source` (chưa kích hoạt `PC817/AO3401 → Mini360`) hoặc lỏng Bus `J1/J4` | Đo kiểm điện áp chân `32 (3V3_source)` trên Bus; kiểm tra mối hàn chân `D21 (SDA)` và `D22 (SCL)` |
| Đọc được GPS nhưng không nhận dữ liệu Camera (hoặc ngược lại) | Đảo trạng thái chân điều khiển `D12 / D14` của `74HC4066N` hoặc cắm nhầm cáp `J2 / J3` | Kiểm tra lại mức logic `D12` (CH1-GPS) & `D14` (CH2-CAM); xác nhận đúng thứ tự chân nguồn `5V` (`J2`) và `3.3V` (`J3`) |
| LoRa `AS32/E32` không truyền hoặc tầm phát rất ngắn | Chân `MD0 (D32) / MD1 (D33)` sai chế độ; chưa vặn chặt anten SMA xuyên lỗ `Ø15 mm` Mặt Sau (`-Y`) hoặc thiếu dòng `5V` | Đặt `MD0=LOW, MD1=LOW` cho chế độ truyền bình thường; kiểm tra đầu nối SMA và dung lượng pin Li-ion |
