# Lab 1: Doc 1.7 - Hướng dẫn lắp ráp bo nền `EPS_v1.2` & OBC (`ESP32`)

Tài liệu này hướng dẫn trình tự kiểm tra bo nền `EPS_v1.2`, cắm máy tính trung tâm `ESP32-DevKit-M1 (OBC)` theo chuẩn Plug-and-Play (không hàn) từ mô hình CAD 3D mới nhất, kèm bảng chân cho bài tập breadboard nhập môn Lab 1.

## 1. Lắp đặt `ESP32-DevKit-M1 (OBC)` trên Bo `EPS_v1.2` (Theo trình tự CAD 3D)

Trên bo nền `EPS_v1.2`, toàn bộ **linh kiện dán SMD** (chỉ có pad vàng tại linh kiện dán & jump header; lỗ khoan M3 không có vòng pad vàng), logo PTIT ở góc trái dưới PCB, cổng `USB-C (J1)`, khe thẻ `MicroSD (P1)` mặt dưới, 2 công tắc gạt `U4 (POWER)` / `U8 (SOURCE)`, 3 giắc JST (`BAT`, `RDS`, `SOLAR`), thanh **Bus `J4 (2×16)`** và toàn bộ **hệ đế jump cái đen (`E1..E5`) có lỗ cắm `2.54 mm`** đã được hàn hoàn thiện sẵn. Sinh viên thực hiện theo 3 bước tuần tự:

1. **Bước 1.1 — Kiểm tra bo nền `EPS_v1.2` đã sẵn sàng:** Xác nhận công tắc `U4 (POWER)` gạt **TRÁI (`OFF`)**; kiểm tra toàn bộ jump cái đen (`E1..E5`), thanh Bus `J4 (2×16)` và 3 giắc JST (`BAT`, `RDS`, `SOLAR`) hàn phẳng, hai hàng đế cái `E1 (2×1×15)` đủ 15 lỗ/hàng và không cong chân. Tuyệt đối không cấp nguồn trong lúc kiểm tra hoặc cắm module.
   ![Kiểm tra bo EPS_v1.2 sẵn sàng lắp OBC](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01a_eps_base_ready.png)
2. **Bước 1.2 — Định hướng & cắm module `ESP32-DevKit-M1` vào đế `E1`:** Căn 30 chân đực màu vàng kim của ESP32 (kèm ký hiệu chân sáng màu) trùng khít hai hàng jump cái đen `E1`: cổng **Micro-USB** và cặp chân `3V3 / VIN` hướng lên phía **TRÊN** (cùng phía cổng `USB-C J1`), cặp chân `D23 / EN` hướng xuống phía **DƯỚI**, đầu ăng-ten PCB hướng xuống vùng bo trống rồi ấn thẳng đứng.
   ![Hướng dẫn cắm ESP32-DevKit-M1 lên bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01b_obc_esp32_exploded.png)
3. **Bước 1.3 — Kiểm tra độ khít chân OBC trên `EPS_v1.2`:** Quan sát dọc hai dãy chân `E1` đảm bảo đủ 30 chân kim loại màu vàng lọt khít hoàn toàn vào đế cái đen và thân bo ESP32 nằm phẳng; giữ trống các jump cái `E2..E5` để lắp lần lượt 4 module nguồn ở Lab 2. Sinh viên có thể cắm cáp Micro-USB vào OBC để nạp firmware kiểm tra ngay.
   ![Hoàn tất lắp đặt OBC trên bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_01c_obc_esp32_installed.png)

## 2. Kết nối mạch thí nghiệm rời (Khi thực hành bài tập Breadboard)

Khi làm các bài tập nhập môn GPIO/LED/74HC595 trên bo thí nghiệm rời, không kết nối mạch ngoài vào các đường nguồn của vệ tinh khi chưa kiểm tra:

| Linh kiện | Kết nối chuẩn Lab 1 |
| :--- | :--- |
| LED đơn | Chân Anode nối qua điện trở hạn dòng đến `GPIO 2`; chân Cathode nối `GND`. |
| Nút nhấn | Một chân nối `GPIO 4`; chân còn lại nối `GND`. Dùng `INPUT_PULLUP`. |
| 74HC595 | `DS` nối `GPIO 13`; `ST_CP` nối `GPIO 14`; `SH_CP` nối `GPIO 15`; `VCC` nối `3.3 V`; `GND` nối `GND`. |

## 3. Đối chiếu trước khi cấp nguồn

- Kiểm tra lại hai hàng chân `ESP32` trên `E1` không bị chệch hàng hay lộ chân đực bên dưới; công tắc `U4 = OFF` trước khi gắn thêm linh kiện ngoại vi.
- Đối chiếu đúng cấu hình chân GPIO trong từng bài thực hành trước khi nạp code qua cáp Micro-USB.
