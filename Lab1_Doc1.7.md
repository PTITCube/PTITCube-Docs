# Lab 1: Doc 1.7 - Hướng dẫn lắp ráp bo thí nghiệm

Tài liệu này hướng dẫn đấu nối các linh kiện dùng trong Lab 1 trên bo thí nghiệm rời. Không kết nối mạch thực hành với các bo EPS, Sensor hoặc COM của vệ tinh.

## 1. Bố trí linh kiện

> **Vị trí chèn hình:** Bố trí tổng thể linh kiện trên bo thí nghiệm Lab 1.

## 2. Kết nối linh kiện

| Linh kiện | Kết nối |
| :--- | :--- |
| LED đơn | Chân Anode nối qua điện trở hạn dòng đến `GPIO 2`; chân Cathode nối GND. |
| Nút nhấn | Một chân nối `GPIO 4`; chân còn lại nối GND. Dùng `INPUT_PULLUP`. |
| 74HC595 | `DS` nối `GPIO 13`; `ST_CP` nối `GPIO 14`; `SH_CP` nối `GPIO 15`; `VCC` nối 3.3V; `GND` nối GND. |

> **Vị trí chèn hình:** Đấu nối LED đơn và nút nhấn.

> **Vị trí chèn hình:** Đấu nối 74HC595 và LED 7 đoạn.

## 3. Đối chiếu trước khi thực hành

- Dùng bo thí nghiệm rời và kết nối ESP32 bằng dây jumper.
- Kiểm tra từng dây theo bảng kết nối và các hình sẽ được bổ sung.
- Giữ nguyên cấu hình chân trong bài thực hành tương ứng.


---

## 🔧 Minh họa Lắp đặt OBC trên Bo `EPS_v1.2` (Từ mô hình CAD 3D)

Các linh kiện dán SMD (điện trở, tụ, diode, opto, công tắc gạt `POWER`/`SOURCE`, đế cắm và thanh Bus `2×16`) đã được hoàn thiện sẵn trên PCB. Sinh viên thực hiện lắp đặt **ESP32-DevKit-M1 (OBC)** theo 3 bước:

1. **Bước 1 — Kiểm tra bo `EPS_v1.2`:** Đảm bảo công tắc `POWER (U4)` ở vị trí `OFF` (gạt trái) và 2 hàng đế cái `1×15` không bị cong chân.
   ![Kiểm tra bo EPS_v1.2 sẵn sàng lắp OBC](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01a_eps_base_ready.png)
2. **Bước 2 — Cắm `ESP32-DevKit-M1` đúng chiều:** Cổng Micro-USB và 2 chân `3V3 / VIN` hướng lên phía **TRÊN**; 2 chân `D23 / EN` hướng xuống phía **DƯỚI**.
   ![Hướng dẫn cắm ESP32-DevKit-M1 lên bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01b_obc_esp32_exploded.png)
3. **Bước 3 — Hoàn tất lắp đặt OBC:** Ấn đều hai bên để toàn bộ 30 chân cắm lọt khít vào đế cái.
   ![Hoàn tất lắp đặt OBC trên bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01c_obc_esp32_installed.png)
