# Lab 6: Doc 6.4 - Hướng dẫn lắp ráp khung bộ kit 1.2U (Trình tự chuẩn CAD 3D HEPTA-SAT)

Tài liệu này tổng hợp đầy đủ quy trình xếp tầng 3 bo mạch và lắp ráp kết cấu cơ khí 1.2U của bộ kit PTIT CubeSat từ mô hình CAD 3D mới nhất (lắp nắp `top` + chốt `RBF` **trước** → luồn dây `SOLAR` & gắn tấm `Solar Cell` `-X` **sau cùng**).

Tham khảo Video 6.2 về quy trình lắp ráp trước khi bắt đầu.

## 1. Danh mục Linh kiện & Bản vẽ Phân rã Hệ thống

- **03 tầng bo mạch:** `EPS_v1.2` (mạch tăng áp màu đen), `sensor1` và `extra_board_v1.1` (đã cắm đủ module & đi dây từ Lab 1–5).
- **Hệ trụ spacer đồng 5 tầng:** `28.45 mm` (đáy–khay pin), `20.45 mm` (khay pin–EPS), `19.0 mm` (EPS–Sensor), `17.0 mm` (Sensor–Extra), `31.57 mm` (Extra–Nắp trên).
- **Khay pin (`battery`) & pin Li-Po 1S (`+ Kapton`):** Đặt bên trong ở khoảng giữa mặt đáy `bottom` và bo `EPS_v1.2`.
- **Kết cấu cơ khí 1.2U:** `bottom`, `top`, `rear_nothing` (`+Y`), `front` (`-Y`), `left` (`+X`), `right_panel` (`-X`), `Solar Cell 110×80 mm`, ngàm giữ camera `hold_camera` (giấu kín bên trong `+Y`), chốt an toàn đỏ `RBF (Body)` (cắm từ ngoài vào) và bộ **36 vít 4 cạnh (bake Phillips `+`) màu vàng đồng**.

![Bản vẽ phân rã 10 chi tiết cơ khí và 3 tầng bo mạch 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_02_system_exploded_view.png)

## 2. Treo Khay Pin ở Giữa Đáy–EPS & Xếp chồng 3 Tầng Bo

1. Kiểm tra thẻ `MicroSD (P1)` đã cắm sẵn và công tắc `U4 = OFF`. Lắp 4 trụ spacer đồng dưới (`28.45 mm`) trên mặt đáy `bottom`, đặt khay pin `battery` ở giữa, luồn dây pin đúng cực cắm vào giắc **`BAT`** trên `EPS_v1.2` rồi bắt 4 spacer đồng trên (`20.45 mm`) cách đều hai phía (`~20.45 mm`).
2. Xếp chồng lần lượt `EPS_v1.2 → sensor1` (`19.0 mm`, nâng đầu SMA module LoRa ngang hàng lỗ `Ø15 mm` ở Mặt Sau `-Y`) → `extra_board_v1.1` (`17.0 mm`) theo đúng chiều thanh Bus `2×16`, xoay cổng `USB-C` & `U4/U8` hướng về Mặt Sau (`-Y`).

![Sơ đồ xếp chồng 3 tầng bo mạch và treo khay pin giữa đáy - EPS](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_13_board_stack_assembly.png)
![Bước 6.1 — Lắp đáy, khay pin trung tâm và xếp chồng 3 bo](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05a_bottom_battery.png)

## 3. Lắp Khung Ngoài (Đóng Top + RBF trước → Gắn Solar `-X` sau cùng)

1. **Bước 6.2 — Lắp 4 Vách khung 1.2U, Cụm `CAM+Flash+GPS` (`+Y`) & Xuyên thẳng Anten SMA (`-Y`):** Lắp 4 vách đứng (`rear_nothing +Y`, `front -Y`, `left +X`, `right_panel -X` lúc này **chưa gắn tấm Solar** và chưa đóng Top `+Z`). Gắn Camera OV2640 + Flash `5×5 mm` + GNSS L76X vào Mặt Trước (`+Y`, ngàm `hold_camera` giấu hoàn toàn bên trong); **xuyên thẳng anten LoRa 170 mm từ ngoài qua lỗ `Ø15 mm` Mặt Sau (`-Y`) vào đầu SMA** (không dùng cáp IPEX hay đai ốc gắn khung).
   ![Tổng quan lắp ráp khung 4 vách và xuyên thẳng anten SMA](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_14_chassis_frame_assembly.png)
   ![Bước 6.2 — Lắp 4 vách khung, Camera+GPS mặt trước và xuyên thẳng anten SMA mặt sau](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05b_chassis_walls.png)
2. **Bước 6.3 — Đóng Nắp trên (`top`, `+Z`) & Cài Chốt `RBF (Body)` từ Ngoài vào (TRƯỚC khi gắn Solar):** Cắm dây công tắc `SS-5GL` vào giắc **`RDS`**, hạ nắp trên `top (+Z)` lên 4 spacer `31.57 mm`, siết chặt 8 vít 4 cạnh vàng đồng và 2 vít công tắc RDS, rồi **đẩy chốt đỏ `RBF (Body)` từ ngoài vào trong (`-Y → +Y`)** đè lên cần công tắc để khóa nguồn an toàn trước khi đóng kín mặt `-X`.
   ![Bước 6.3 — Đóng nắp trên và cài chốt RBF từ ngoài vào trước khi gắn Solar](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05c_top_rbf_exploded.png)
3. **Bước 6.4 — Luồn dây `SOLAR` & Gắn Tấm `Solar Cell 110 × 80 mm` lên Vách Phải (`-X`) (SAU CÙNG):** Sau khi nắp trên `+Z` đã khóa cứng và chốt `RBF` đã gài, luồn dây cáp từ tấm `Solar Cell` xuyên qua lỗ tròn trên vách phải (`right_panel`, `-X`) cắm đúng cực vào giắc **`SOLAR`** ở mặt dưới bo `EPS_v1.2` (`Pin 1: -`, `Pin 2: +`), rồi bắt 4 vít 4 cạnh vàng đồng cố định tấm pin lên mặt ngoài `-X`.
   ![Trình tự HEPTA-SAT: Đóng Top +Z và RBF trước rồi gắn Solar Cell -X sau cùng](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_15_payload_solar_top_assembly.png)
   ![Bước 6.4 — Luồn dây SOLAR và gắn tấm Solar Cell 110x80mm lên vách phải -X sau cùng](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05d_solar_cell_attach.png)

## 4. Kiểm tra & Nghiệm thu Tích hợp (AIT)

- Kiểm tra độ đồng phẳng của 4 thanh ray, ngàm Camera giấu kín trong `+Y`, chốt `RBF` cài/rút trơn tru từ bên ngoài, đủ **36 vít 4 cạnh vàng đồng** siết đều đối xứng và các giắc `BAT`, `SOLAR`, `RDS`, `J2 (GPS)`, `J3 (CAM)` khóa chặt trước khi rút chốt thử nghiệm.

![Bước 6.5 — Hoàn thiện vệ tinh PTIT CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05e_final_12u_complete.png)
![Bốn góc nhìn hoàn thiện đa chiều và Bảng kiểm tra AIT](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_16_final_integration_views.png)
