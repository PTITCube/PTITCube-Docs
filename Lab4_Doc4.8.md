# Lab 4: Doc 4.8 - Hướng dẫn lắp ráp & kết nối cụm cảm biến, `74HC4066N` và tải trọng trên `sensor1`

Tài liệu này hướng dẫn sơ đồ chân và trình tự cắm lắp tuần tự 3 module cảm biến I2C (`GY-BMP280`, `MPU6500`, `GY-271`), IC chuyển mạch UART `74HC4066N` và kết nối cáp `GNSS L76X` / `ESP32-CAM + Flash` trên bo nền `sensor1` từ mô hình CAD 3D mới nhất.

## 1. Kiểm tra Bo nền `sensor1` sẵn sàng

Trên bo nền `sensor1` (`80 × 80 mm`), toàn bộ **linh kiện dán SMD** (chỉ có pad vàng tại linh kiện dán & jump header; lỗ khoan M3 không có vòng pad vàng), logo PTIT góc trái dưới PCB, thanh **Bus `J1 (2×16)`**, 2 giắc **JST-GH 4P (`J2 GPS`, `J3 CAM`)**, các **hàng jump cái đen (`S1..S4`) có lỗ cắm `2.54 mm`** và **đế đen `DIP-14 (S5)`** đã được hàn hoàn thiện sẵn. Toàn bộ chân cắm kim loại trên các module cảm biến và IC `74HC4066N` có màu **vàng kim** kèm ký hiệu chân sáng màu.

- Ngắt toàn bộ nguồn cấp trước khi thao tác (`U4 = OFF`).
- Xác nhận các jump cái đen (`S1..S4`), đế `DIP-14 (S5)` (vết khuyết chân 1 hướng lên **TRÊN**), hai giắc `J2/J3` và thanh Bus `J1 (2×16)` đều sạch lỗ và không cong chân.

![Bo sensor1 sẵn sàng lắp đặt cảm biến và IC chuyển mạch](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03a_sensor_base_ready.png)

## 2. Cắm tuần tự 3 Module Cảm biến I2C (`BMP280`, `MPU6500`, `GY-271`)

Ba cảm biến dùng chung bus I2C (`SDA = GPIO21` chân `20` Bus `J1`, `SCL = GPIO22` chân `17` Bus `J1`) và nhánh nguồn riêng `3V3_source` (chân `32` Bus `J1`):

| Cảm biến | Địa chỉ I2C | Vị trí đế | Quy cách cắm trên bo `sensor1` |
| :--- | :--- | :--- | :--- |
| `GY-BMP280` | `0x76` (hoặc `0x77`) | `S1` (`1×6`) | Từ phải sang trái: `VCC – GND – SCL – SDA – CSB – SDO` |
| `MPU6500 / MPU9250` | `0x68` (hoặc `0x69`) | `S2` (`1×10`) | Hàng 10 chân hướng trái (`VCC` ở trên, `FSYNC` ở dưới), đặt phẳng mặt PCB |
| `GY-271` | `0x1E` (HMC) / `0x0D` (QMC) | `S3` (`1×5`) | Từ phải sang trái: `VCC – GND – SCL – SDA – DRDY` |

1. **Bước 4.1a — Cắm `GY-BMP280` vào `S1 (1×6)`:** Đối chiếu đủ 6 chân và ấn thẳng xuống jump cái đen `S1`.
   ![Lắp tuần tự cảm biến GY-BMP280 vào S1 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03b_bmp280.png)
2. **Bước 4.1b — Cắm `MPU6500 / MPU9250` vào `S2 (1×10)`:** Đặt module phẳng song song mặt PCB `sensor1` để tránh sai lệch trục đo IMU.
   ![Lắp tuần tự cảm biến IMU MPU6500 vào S2 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03c_mpu6500.png)
3. **Bước 4.1c — Cắm la bàn `GY-271` vào `S3 (1×5)`:** Ấn thẳng 5 chân xuống đế `S3`; không đặt ốc thép nhiễm từ sát cảm biến (luôn dùng trụ spacer đồng M3).
   ![Lắp tuần tự cảm biến la bàn GY-271 vào S3 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03d_gy271.png)

## 3. Cắm IC `74HC4066N` & Cáp 4P `GNSS L76X (J2)`, `ESP32-CAM (J3)`

Module `GNSS L76X` và `ESP32-CAM` dùng chung cổng `UART2` (`TX = GPIO17`, `RX = GPIO16`) thông qua IC chuyển mạch tương tự `74HC4066N (U8)` cắm tại đế `DIP-14 (S5)`:
- **Kênh GPS (`J2`):** Điều khiển `GPIO12 (1E) = HIGH`, `GPIO14 (2E) = LOW` → đưa tín hiệu `GPS_TX (1Z)` vào `GPIO16 (1Y)`. Cổng `J2` cấp **`VCC = VIN (5 V)` tại Pin 4** (`Pin 1: RX`, `Pin 2: TX`, `Pin 3: GND`, `Pin 4: 5V`). *(Lưu ý: nếu thử rời lõi L76X ngoài breadboard thì cấp `3.3 V` theo nhãn mạch rời.)*
- **Kênh Camera (`J3`):** Điều khiển `GPIO12 (1E) = LOW`, `GPIO14 (2E) = HIGH` → đưa tín hiệu `CAM_TX (2Z)` vào `GPIO16 (2Y)`. Cổng `J3` cấp **`VCC = 3V3_source (3.3 V)` tại Pin 1** (`Pin 1: 3.3V`, `Pin 2: GND`, `Pin 3: RX`, `Pin 4: TX`).

1. **Bước 4.2 — Cắm IC `74HC4066N` vào đế `DIP-14 (S5)`:** Xoay **vết khuyết U-notch (Chân 1)** hướng lên phía **TRÊN** khớp dấu khuyết trên đế `DIP-14` rồi ấn đều hai bên.
   ![Lắp tuần tự IC 74HC4066N vào đế DIP-14 S5 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03e_74hc4066.png)
2. **Bước 4.3 — Cắm tuần tự cáp 4P `GNSS L76X (J2)` & `ESP32-CAM + Flash (J3)`:** Cắm dây GPS vào **`J2` (`Pin 4 = 5V`)** và dây Camera vào **`J3` (`Pin 1 = 3.3V`)** — **tuyệt đối không cắm chéo hai cổng này**. *(Khi lắp khung 1.2U ở Lab 6, cả `ESP32-CAM + Flash 5×5 mm` và `GNSS L76X` gắn trên Mặt Trước `+Y` với ngàm `hold_camera` giấu kín bên trong.)*
   ![Cắm tuần tự cáp 4P GNSS L76X (J2) và ESP32-CAM (J3) trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03f_gps_cam_wires.png)

## 4. Kiểm tra trước khi thực hành

- Kiểm tra lại dấu khuyết chân 1 của `74HC4066N` hướng lên TRÊN, quét I2C nhận đủ `0x76`, `0x68`, `0x1E / 0x0D` và đối chiếu đúng cực tính `J2 (5V)` / `J3 (3.3V)` trước khi cấp nguồn thử nghiệm.
