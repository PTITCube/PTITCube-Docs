# Lab 5: Doc 5.4 - Hướng dẫn kết nối module LoRa

Tài liệu này hướng dẫn đấu nối module Ebyte E32 với ESP32. Các chân điều khiển chưa có số GPIO được để theo nhãn trên bo và chờ sơ đồ lắp thực tế.

## 1. Bố trí linh kiện

> **Vị trí chèn hình:** Bố trí module E32, ESP32 và anten.

## 2. Kết nối E32 với ESP32

| E32 | ESP32 / nguồn |
| :--- | :--- |
| `TXD` | `RXD` của UART1 |
| `RXD` | `TXD` của UART1 |
| `AUX` | Chân GPIO dùng đọc trạng thái |
| `M0`, `M1` | Chân GPIO dùng chọn chế độ |
| `VCC`, `GND` | 3.3 V, `GND` |

Ở chế độ truyền nhận thông thường, đặt `M0` và `M1` ở mức `LOW`. Chờ sơ đồ lắp để điền số GPIO cho `AUX`, `M0` và `M1`.

> **Vị trí chèn hình:** Đấu nối các chân UART, AUX, M0 và M1 của E32.

## 3. Kết nối khi cấu hình module

Khi cấu hình qua USB-UART, đặt `M0` và `M1` ở mức `HIGH`; nối chéo `TXD` và `RXD`, đồng thời nối chung `GND`.

> **Vị trí chèn hình:** Kết nối E32 với bộ chuyển USB-UART để cấu hình.


---

## 🔧 Minh họa Lắp đặt Module LoRa & Anten SMA trên Bo `sensor1` (Từ mô hình CAD 3D)

1. **Bước 1 — Cắm module LoRa `AS32 / E32-TTL-100`:** Cắm đúng hàng 7 chân tín hiệu (`MD0, MD1, RXD, TXD, AUX, VCC, GND`) vào vị trí khung `U6` trên bo `sensor1`.
   ![Hướng dẫn cắm module LoRa AS32/E32 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04a_lora_exploded.png)
2. **Bước 2 — Vặn chặt Anten SMA & kiểm tra tổng thể:** Vặn chặt đầu nối anten SMA trước khi cấp nguồn phát sóng RF (tránh hỏng tầng khuếch đại công suất).
   ![Hoàn thiện bo sensor1 với module LoRa](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04b_sensor_complete.png)
