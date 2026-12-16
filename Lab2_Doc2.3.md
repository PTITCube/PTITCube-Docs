# Lab 2: Doc 2.3 - Hướng dẫn lắp ráp Tuần tự & Đo kiểm Phân hệ Nguồn (`EPS_v1.2`)

Tài liệu này hướng dẫn thông số chân, trình tự cắm 4 module nguồn lên các jump cái đen trên bo `EPS_v1.2` (`TP4056`, tăng áp `CKCS BS01` màu đen, hạ áp `Mini360`, đo pin `MAX17048`), đấu nối dây pin `BAT` / công tắc `RDS` và đo kiểm điện áp trên thanh Bus `J4`.

## 1. Bảng Thông số 4 Module Nguồn & Giới hạn Pin Li-Po

| Module nguồn | Vị trí đế | Giao tiếp / Kết nối chuẩn trên `EPS_v1.2` |
| :--- | :--- | :--- |
| `TP4056` | `E2` (6 chân) | `IN+/IN-` nhận sạc 5V (USB-C `J1` / `SOLAR`); `B+/B-` nối pin Li-Po (`BAT`); `OUT+/OUT-` cấp tải qua `U4/RDS`. |
| `CKCS BS01` (PCB đen) | `E3` (`VIN/GND/VOUT/GND`) | Nâng áp từ cell pin (`3.0–4.2 V`) lên `VIN ≈ 4.5–4.8 V` cấp cho `ESP32`, `LoRa`, `GPS` và mạch hạ áp `3.3 V`. |
| `Mini360` (Buck) | `E4` (`IN/OUT`) | Hạ áp từ `5 V` xuống **`3.30 V ± 0.05 V`** (`3V3_source`, Chân 32 Bus `J4`) nuôi cảm biến I2C & Camera — **bắt buộc chỉnh trước khi cắm**. |
| `MAX17048` | `E5` (`1×6` + `1×2`) | Đo cell pin trực tiếp (`BAT+/BAT-`), giao tiếp I2C (`SDA = GPIO21` Chân 20, `SCL = GPIO22` Chân 17, địa chỉ `0x36`), nguồn `3V3` Chân 30. |

> Không sạc pin vượt `4.25 V`. Ngừng xả khi pin còn `3.0 V`; xả dưới `2.7 V` có thể làm hỏng cell hoặc kích hoạt ngắt bảo vệ DW01.

## 2. Lắp đặt Tuần tự Module Nguồn & Dây Test bàn (Theo trình tự CAD 3D)

Bo nền `EPS_v1.2` đã được hàn sẵn toàn bộ linh kiện dán SMD, các jump cái đen `E2..E5`, 3 giắc JST (`BAT`, `RDS`, `SOLAR`), công tắc `U4 / U8`, thanh Bus `J4 (2×16)` và đã lắp sẵn `ESP32-DevKit-M1 (OBC)` từ Lab 1. Trước khi thao tác, luôn rút cáp USB/Pin và đảm bảo công tắc `U4 (POWER)` ở vị trí **TRÁI (`OFF`)**:

1. **Bước 2.1 — Cắm module sạc pin `TP4056` vào đế `E2`:** Trên phiên bản thực tế, module `TP4056` đã **gỡ bỏ cổng USB Type-C trên module** (nguồn sạc `5V` lấy từ cổng `USB-C J1` cố định trên `EPS_v1.2`). Căn đủ 6 chân đực màu vàng (`2 + 2 + 2` tương ứng các cặp `IN+ / IN-`, `BAT+ / BAT-`, `OUT+ / OUT-`) thẳng hàng với cụm jump cái đen `E2` rồi ấn thẳng đứng xuống đế.
   ![Lắp tuần tự module sạc TP4056 vào đế E2 trên EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02a_tp4056.png)
2. **Bước 2.2 — Cắm module tăng áp `CKCS BS01 5V` (mạch màu đen) vào đế `E3`:** Căn thẳng chân cắm màu vàng của mạch tăng áp `CKCS BS01` màu đen khớp vị trí `E3`; đối chiếu đúng cực đầu vào `VIN+ / VIN-` và đầu ra `5V OUT+ / OUT-` theo ký hiệu chân sáng màu trước khi ấn khít.
   ![Lắp tuần tự mạch tăng áp CKCS BS01 màu đen vào đế E3 trên EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02b_boost_bs01.png)
3. **Bước 2.3 — Hiệu chỉnh & cắm module hạ áp `Mini360 3.3V` vào đế `E4`:**
   - **⚠️ Cảnh báo bắt buộc:** Dùng nguồn ngoài và đồng hồ DMM **hiệu chỉnh biến trở trên `Mini360` về đúng `3.30 V ± 0.05 V` (hoặc kiểm tra niêm phong hiệu chuẩn của giảng viên) TRƯỚC KHI cắm lên bo `EPS_v1.2`** — cấp quá áp `5 V` sẽ phá hủy `ESP32`, `GPS` và cụm cảm biến `3.3 V`.
   - Đối chiếu đúng đầu `IN` và `OUT`, sau đó ấn thẳng đứng chân cắm màu vàng xuống cụm jump cái đen `E4`.
   ![Hiệu chỉnh 3.30V và lắp module hạ áp Mini360 vào đế E4 trên EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02c_mini360.png)
4. **Bước 2.4 — Cắm module giám sát pin `MAX17048` vào đế `E5`:** Căn hàng chân `1×6` (`VCC`, `GND`, `SCL`, `SDA`, `INT`, `QSTART`) cùng cặp chân `1×2` (`BAT+/BAT-`) màu vàng vào cụm jump cái đen `E5` (địa chỉ I2C `0x36`), ấn đều tay sát mặt đế.
   ![Lắp tuần tự cảm biến pin MAX17048 vào đế E5 trên EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02d_max17048.png)
5. **Bước 2.5 — Cắm dây `Pin Li-Po (BAT)`, `Công tắc RDS` & `Solar Cell (SOLAR)` thuộc phân hệ EPS:**
   - Giữ `U4 (POWER) = OFF`. Đối chiếu cực tính đầu dây Pin Li-ion 1S (`3.7 V`): dây **Đỏ (`+`) = Pin 2**, dây **Đen (`-`) = Pin 1**, cắm giắc JST-GH 2P vào cổng **`BAT`** (mép dưới-phải).
   - Cắm giắc công tắc hành trình **`SS-5GL`** vào cổng **`RDS`** (mép trên-phải) và cắm giắc tấm **`Solar Cell`** vào cổng **`SOLAR`** (mặt dưới `EPS_v1.2`). *(Khi lắp vào khung 1.2U ở Lab 6, sẽ rút tạm giắc `SOLAR` để luồn dây qua lỗ vách phải rồi cắm lại).*
   ![Cắm tuần tự dây Pin BAT và Công tắc hành trình RDS trên EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02e_eps_wiring_bat_rds.png)
6. **Bước 2.6 — Lắp Spacer 2 mặt tầng 1, đặt `Khay pin` & Gạt công tắc kiểm tra:**
   - **Cố định Spacer 2 mặt cho `EPS_v1.2` trước khi đưa khay pin vào:** Lắp `4 × Spacer đực-cái 19.0 mm` lên mặt trên `EPS_v1.2` (đầu đực hướng xuống mặt trên PCB) và `4 × Spacer 2 đầu cái 20.45 mm` ở mặt dưới `EPS_v1.2`.
   - **Đưa `Khay pin` & `Pin Li-Po` vào vị trí:** Đặt `Khay pin` (`battery`, thực thể tách rời với viên pin) vào dưới spacer `20.45 mm`, đặt `Pin Li-Po` vào lòng khay sao cho dây `BAT` luồn gọn qua **rãnh chữ U ở cạnh `+Y`** của khay (không cấn thành khay hay trụ spacer), rồi bắt `4 × Spacer đực-cái 28.45 mm` từ mặt dưới khay pin.

## 3. Thao tác Công tắc & Quy trình Đo kiểm 6 Bước trên Bus `J4`

- **Công tắc `U4 (POWER)`:** Gạt **TRÁI = `OFF`** (ngắt nguồn), **PHẢI = `ON`** (cấp nguồn hệ thống khi nhả công tắc `RDS`).
- **Công tắc `U8 (SOURCE)`:** Gạt **TRÁI = `WIRE`** (sạc qua USB-C `J1`), **PHẢI = `SOLAR`** (sạc qua tấm pin mặt trời).
- Xác nhận đủ 5 module (`ESP32`, `TP4056`, `CKCS BS01 đen`, `Mini360`, `MAX17048`) và 3 giắc (`BAT`, `RDS`, `SOLAR`) đã cắm khít; gạt thử công tắc `U4 = ON`, nhả nút `RDS` và dùng DMM đo kiểm trên thanh **Bus `J4 (2×16)`**: chân `15 (VIN ≈ 4.6 V)`, chân `30 (3V3 = 3.30 V)`, chân `32 (3V3_source = 3.30 V)` đạt chuẩn trước khi chồng tầng bo `sensor1`.

![Trạng thái hoàn chỉnh bo EPS_v1.2 với 5 module, công tắc U4/U8 và điểm đo Bus J4](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_02_eps_connectors_switches.png)

![Sơ đồ khối nguồn và quy trình đo kiểm 6 bước trên Bus J4](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_07_eps_power_check_diagram.png)
*Hình: Sơ đồ khối phân phối nguồn `EPS_v1.2`, vị trí que đo trên jump cái Bus `J4` và quy trình đo kiểm 6 bước.*
