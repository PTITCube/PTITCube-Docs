# Lab 5: Doc 5.4 - Hướng dẫn lắp đặt & kết nối module LoRa `AS32 / E32-TTL-100`

Tài liệu này hướng dẫn sơ đồ chân và trình tự cắm module LoRa `AS32 / E32-TTL-100` lên cặp jump cái đen `S4 (1×7 + 1×3)` tại khung `U6` trên bo `sensor1`, nối trực tiếp với `ESP32` qua thanh Bus `2×16` theo mô hình CAD 3D mới nhất.

## 1. Lắp đặt Tuần tự Module LoRa & Anten SMA trên Bo `sensor1` (Theo trình tự CAD 3D)

Trên bo `sensor1` (đã hoàn thiện 3 cảm biến I2C, IC `74HC4066N` và cáp `J2/J3` từ Lab 4), cặp jump cái đen `S4 (1×7 + 1×3)` tại vị trí `U6` đã được hàn sẵn:

1. **Bước 5.1 — Cắm module LoRa `AS32 / E32-TTL-100` vào đế `S4`:** Ngắt toàn bộ nguồn (`U4 = OFF`); căn đúng hàng 7 chân tín hiệu (`MD0, MD1, RXD, TXD, AUX, VCC, GND`) và hàng 3 chân giữ cơ khí màu **vàng kim** (kèm ký hiệu chân sáng màu) vào cặp jump cái đen `S4 (1×7 + 1×3)` tại khung `U6`, hướng đầu nối **SMA cái gắn liền mép bo `U6`** ra sát mép sau (`-Y`) của bo `sensor1`.
   ![Hướng dẫn cắm module LoRa AS32/E32 vào đế S4 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04a_lora_exploded.png)
2. **Bước 5.2 — Vặn chặt Anten SMA 170 mm & Kiểm tra tổng thể bo `sensor1`:** Hệ thống chỉ sử dụng **2 loại đầu nối SMA**: **SMA cái** gắn liền trên module LoRa `U6` và **SMA đực** trên anten LoRa 170 mm (`TX433-JKS-20`). Vặn chặt anten SMA đực vào `U6` để kiểm tra RF (**không dùng dây chuyển IPEX hay đai ốc gắn khung**). Khi ghép khung 1.2U ở Lab 6, **tháo tạm anten ra trước khi lắp Mặt Sau (`-Y`)**, sau đó xuyên thẳng anten qua lỗ `Ø15 mm` vặn lại vào SMA cái trên `U6`.
   ![Hoàn thiện bo sensor1 với module LoRa, anten SMA 170mm và cáp GPS/CAM](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04b_sensor_complete.png)

## 2. Kết nối `LoRa AS32 / E32-TTL-100 (U6)` với `ESP32` qua Bus `J1 / J4`

| Chân `LoRa U6` | Chân `ESP32` / Nguồn | Chân Bus `2×16` | Chức năng |
| :--- | :--- | :--- | :--- |
| `MD0` (`M0`) | `GPIO32` (`D32`) | Chân `6` | Chọn chế độ hoạt động RF (`LOW/HIGH`) |
| `MD1` (`M1`) | `GPIO33` (`D33`) | Chân `7` | Chọn chế độ hoạt động RF (`LOW/HIGH`) |
| `RXD` (Nhận) | `GPIO25` (`D25`) | Chân `8` | Nhận dữ liệu từ `ESP32 → LoRa` |
| `TXD` (Phát) | `GPIO26` (`D26`) | Chân `9` | Truyền dữ liệu từ `LoRa → ESP32` |
| `AUX` | `GPIO27` (`D27`) | Chân `10` | Báo trạng thái rảnh/bận bộ đệm RF |
| `VCC` | `VIN` (`~4.6–5.0 V`) | Chân `15` | Nguồn công suất phát RF (`~120 mA` đỉnh) |
| `GND` | `GND` | Chân `14` / `29` | Mass chung hệ thống |

Ở chế độ truyền nhận bình thường (Normal Mode 0), đặt cả `MD0 = LOW` và `MD1 = LOW`.

![Sơ đồ chân kết nối LoRa U6 trên thanh Bus 2x16](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_12_bus_interface_stacking.png)
*Hình: Bảng giao diện điện Bus `2×16` liên kết `EPS_v1.2 — sensor1 — extra_board_v1.1` (chân `6–10` và chân nguồn `15 VIN`).*

## 3. Cấu hình thông số RF qua USB-UART rời

Khi cấu hình tham số RF trên trình duyệt bằng **PTITCube Web RF Configurator** (`https://ptitcube.github.io/RF-Setting-Web/`), rút module LoRa khỏi đế `S4`, đặt `MD0 = HIGH` và `MD1 = HIGH` (Config Mode), nối chéo `TXD ↔ RXD`, nối chung `GND` và cấp nguồn `5 V` ổn định qua mạch chuyển USB-UART.
