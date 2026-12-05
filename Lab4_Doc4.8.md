# Lab 4: Doc 4.8 - Hướng dẫn kết nối cảm biến và tải trọng

Tài liệu này tổng hợp các kết nối cảm biến, module GNSS và camera dùng trong Lab 4. Dùng các vị trí chờ hình để bổ sung sơ đồ lắp thực tế.

## 1. Bố trí linh kiện

> **Vị trí chèn hình:** Bố trí ESP32, các cảm biến, module GNSS, camera và IC 74HC4066.

## 2. Kết nối cảm biến I2C

Các cảm biến BMP280, MPU6500 và GY-271 dùng chung bus I2C:

| Tín hiệu | ESP32 |
| :--- | :--- |
| `SDA` | `GPIO21` |
| `SCL` | `GPIO22` |

| Cảm biến | Địa chỉ I2C |
| :--- | :--- |
| BMP280 | `0x76` hoặc `0x77` |
| MPU6500 | `0x68` hoặc `0x69` |
| GY-271 | `0x0D` hoặc `0x1E` |

> **Vị trí chèn hình:** Đấu nối ba cảm biến trên cùng bus I2C.

## 3. Kết nối GNSS và camera

Module GNSS L76X dùng UART2:

| L76X | ESP32 |
| :--- | :--- |
| `VCC` | 3.3 V |
| `GND` | `GND` |
| `TX` | `GPIO16` (`RX2`) |
| `RX` | `GPIO17` (`TX2`), khi gửi lệnh |
| `PPS` | Để hở nếu chỉ đọc NMEA |

Camera ESP32-CAM dùng chung UART2 với GNSS qua IC chuyển mạch `74HC4066`. Chân điều khiển IC cần được đấu theo sơ đồ phần cứng của bộ kit.

> **Vị trí chèn hình:** Đấu nối GNSS, camera và 74HC4066; thể hiện cả các chân điều khiển chuyển mạch.

## 4. Kiểm tra trước khi thực hành

- Đối chiếu điện áp cấp với yêu cầu của từng mô-đun.
- Kiểm tra địa chỉ I2C và đường UART trước khi chạy chương trình.


---

## 🔧 Minh họa Lắp đặt Cụm Cảm biến & Tải trọng trên Bo `sensor1` (Từ mô hình CAD 3D)

Các giắc cắm `J2 (GPS)`, `J3 (CAM)`, IC chuyển mạch `74HC4066N` và thanh Bus `2×16 (J1)` đã được lắp sẵn trên bo `sensor1`. Sinh viên thực hiện cắm 3 module cảm biến I2C và kết nối dây ngoại vi theo các bước:

1. **Bước 1 — Kiểm tra bo `sensor1` trước khi cắm:** Ngắt toàn bộ nguồn cấp trước khi thao tác.
   ![Bo sensor1 sẵn sàng lắp đặt cảm biến](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03a_sensor_base_ready.png)
2. **Bước 2 — Cắm 3 module cảm biến I2C đúng thứ tự chân:**
   - `GY-BMP280` (6 chân, địa chỉ `0x76`): `VCC – GND – SCL – SDA – CSB – SDO` từ phải sang trái.
   - `MPU6500 / MPU9250` (10 chân, địa chỉ `0x68`): đặt phẳng song song với mặt PCB.
   - `GY-271` (5 chân, la bàn): `VCC – GND – SCL – SDA – DRDY` từ phải sang trái.
   ![Hướng dẫn cắm 3 module cảm biến I2C trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03b_sensors_exploded.png)
3. **Bước 3 — Hoàn tất cụm cảm biến & cắm dây `GPS` / `Camera`:**
   - Cắm dây 4 chân `GNSS L76X` vào **`J2 (GPS)`** (`Pin 4 = VCC 5V`).
   - Cắm dây 4 chân `ESP32-CAM` vào **`J3 (CAM)`** (`Pin 1 = VCC 3.3V`). Tuyệt đối không cắm nhầm hai cổng này.
   ![Hoàn tất lắp đặt cảm biến trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03c_sensors_installed.png)
