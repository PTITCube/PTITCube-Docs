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
2. **Bước 2 — Cắm lần lượt từng module cảm biến I2C & IC chuyển mạch:**
   - **2.1. Cảm biến `GY-BMP280` (Jump Header đen 1×6, địa chỉ `0x76`):** Thứ tự chân từ phải sang trái: `VCC – GND – SCL – SDA – CSB – SDO`.
     ![Cắm GY-BMP280 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03b_bmp280.png)
   - **2.2. Cảm biến `MPU6500 / MPU9250` (Jump Header đen 1×10, địa chỉ `0x68`):** Đặt phẳng song song với mặt PCB.
     ![Cắm MPU6500 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03c_mpu6500.png)
   - **2.3. Cảm biến `GY-271` (Jump Header đen 1×5, la bàn):** Thứ tự chân `VCC – GND – SCL – SDA – DRDY` từ phải sang trái.
     ![Cắm GY-271 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03d_gy271.png)
   - **2.4. IC chuyển mạch `74HC4066N` (Đế DIP-14 Socket đen):** Cắm đúng chiều vết khuyết chân 1 hướng lên phía TRÊN.
     ![Cắm IC 74HC4066N vào đế DIP-14](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03e_74hc4066.png)
3. **Bước 3 — Hoàn tất cụm cảm biến & cắm dây `GPS` / `Camera`:**
   - Cắm dây 4 chân `GNSS L76X` vào **`J2 (GPS)`** (`Pin 4 = VCC 5V`).
   - Cắm dây 4 chân `ESP32-CAM` vào **`J3 (CAM)`** (`Pin 1 = VCC 3.3V`). Tuyệt đối không cắm nhầm hai cổng này.
   ![Hoàn tất lắp đặt cảm biến trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03c_sensors_installed.png)
