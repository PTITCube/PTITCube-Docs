# Lab 6: Doc 6.4 - Hướng dẫn lắp ráp khung bộ kit 1.2U (Trình tự chuẩn CAD 3D HEPTA-SAT)

Tài liệu này tổng hợp đầy đủ quy trình xếp tầng 3 bo mạch và lắp ráp kết cấu cơ khí 1.2U của bộ kit PTIT CubeSat từ mô hình CAD 3D mới nhất theo trình tự 6 mặt: **`Bottom (-Z) → Top (+Z) → Front (+Y) → Rear (-Y) → Left (+X) → Right (-X)`**.

Tham khảo Video 6.2 về quy trình lắp ráp trước khi bắt đầu.

## 1. Danh mục Linh kiện & Bản vẽ Phân rã Hệ thống

- **03 tầng bo mạch:** `EPS_v1.2` (mạch tăng áp màu đen), `sensor1` và `extra_board_v1.1` (đã cắm đủ module chân vàng & đi dây `BAT`, `RDS`, `SOLAR`, `J2/J3` từ Lab 1–5).
- **Hệ trụ spacer đồng 5 tầng:** `28.45 mm` đực-cái (đáy–khay pin), `20.45 mm` **2 đầu cái** (khay pin–EPS), `19.0 mm` đực-cái (EPS–Sensor), `17.0 mm` đực-cái (Sensor–Extra), `31.57 mm` (Extra–Nắp trên). Quy tắc: đầu đực luôn hướng xuống mặt trên PCB; đầu cái nằm phía dưới PCB.
- **Khay pin (`battery`) & Pin Li-Po 1S (`+ Kapton`):** Là 2 thực thể tách rời; khay pin đặt giữa mặt đáy `bottom` và bo `EPS_v1.2`, dây pin đi gọn qua rãnh U cạnh `+Y` của khay.
- **Kết cấu cơ khí 1.2U:** `bottom`, `top`, `rear_nothing` (`+Y`), `front` (`-Y`), `left` (`+X`), `right_panel` (`-X`), `Solar Cell 110×80 mm`, ngàm giữ camera `hold_camera` (giấu kín bên trong `+Y`), chốt an toàn đỏ `RBF (Body)` (cắm từ ngoài vào) và bộ **36 vít 4 cạnh (bake Phillips `+`) màu vàng đồng**.

![Bản vẽ phân rã 10 chi tiết cơ khí và 3 tầng bo mạch 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_02_system_exploded_view.png)

## 2. Xếp chồng 3 Tầng Bo (Dùng lại Spacer Tầng 1 từ Lab 2)

1. Kiểm tra thẻ `MicroSD (P1)` đã cắm sẵn và công tắc `U4 = OFF`. Tầng `EPS_v1.2` đã được lắp cố định từ Lab 2 gồm `4 × Spacer đực-cái 19.0 mm` (mặt trên), `4 × Spacer 2 đầu cái 20.45 mm` (mặt dưới), `Khay pin + Pin Li-Po` (dây cắm `BAT` đi qua rãnh U `+Y`) và `4 × Spacer đực-cái 28.45 mm` phía dưới — **không lắp lặp lại bộ spacer `19.0 mm`**.
2. Xếp chồng lần lượt `EPS_v1.2 → sensor1` (đặt lên 4 spacer `19.0 mm` sẵn có, nâng đầu SMA cái hàn liền trên module LoRa ngang hàng lỗ `Ø15 mm` ở Mặt Sau `-Y`) → lắp `4 × Spacer đực-cái 17.0 mm` lên `sensor1` → ghép `extra_board_v1.1` và vặn `4 × Spacer 31.57 mm` đỉnh; xoay cổng `USB-C` & `U4/U8` hướng về Mặt Sau (`-Y`).

![Sơ đồ xếp chồng 3 tầng bo mạch và treo khay pin giữa đáy - EPS](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_13_board_stack_assembly.png)
![Bước 6.1 — Lắp đáy, khay pin trung tâm và xếp chồng 3 bo](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05a_bottom_battery.png)

## 3. Lắp ráp 6 Mặt Khung theo Trình tự (`Bottom → Top → Front → Rear → Left → Right`)

1. **Bước 6.2 — Lắp Mặt Đáy (`bottom`, `-Z`) & Mặt Trên (`top`, `+Z`) + Công tắc `RDS`:**
   - Đặt cụm 3 bo + khay pin lên mặt đáy `bottom` và bắt 4 vít 4 cạnh vàng đồng M3 từ dưới đáy lên vào `Spacer 28.45 mm`.
   - Giữ đầu JST `RDS` của `Limit Switch (SS-5GL)` cắm cố định trên `EPS_v1.2`, kéo công tắc cùng dây lên bắt 2 vít cố định vào mặt `top` trước; hạ nắp `top (+Z)` lên 4 spacer đỉnh `31.57 mm`, bắt 8 vít vàng đồng và cài chốt đỏ **`RBF (Body)` từ ngoài vào trong (`-Y → +Y`)**.
   ![Tổng quan lắp ráp khung 4 vách và xuyên thẳng anten SMA](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_14_chassis_frame_assembly.png)
   ![Bước 6.2 — Lắp 4 vách khung, Camera+GPS mặt trước và xuyên thẳng anten SMA mặt sau](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05b_chassis_walls.png)
2. **Bước 6.3 — Lắp Mặt Trước (`rear_nothing`, `+Y`) & Mặt Sau (`front`, `-Y`):**
   - Đưa Mặt Trước `+Y` vào vị trí, kéo cáp `J2 (GPS)` và `J3 (CAM)` (tránh đi xuyên qua bo/khung), lắp ngàm `hold_camera` cố định Camera OV2640 + Flash `5×5 mm` + GNSS L76X từ **phía trong**, sau đó quay ra **phía ngoài** bắt vít cố định mặt `+Y`.
   - Tháo tạm anten LoRa (nếu đang vặn từ Lab 5), ghép Mặt Sau `-Y` (cửa sổ USB/công tắc & lỗ `Ø15 mm`) và bắt vít cố định; sau đó xuyên thẳng đầu **SMA đực** của anten 170 mm qua lỗ `Ø15 mm` vặn chặt vào **SMA cái** trên `U6`.
   ![Bước 6.3 — Đóng nắp trên và cài chốt RBF từ ngoài vào trước khi gắn Solar](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05c_top_rbf_exploded.png)
3. **Bước 6.4 — Lắp Mặt Trái (`left`, `+X`) → Mặt Phải (`right_panel`, `-X`) & `Solar Cell 110 × 80 mm` (SAU CÙNG):**
   - Lắp vách Trái `left (+X)` (mặt nhìn xuyên) và bắt vít cố định vào khung.
   - Rút tạm giắc `SOLAR` trên `EPS_v1.2` để luồn dây tấm `Solar Cell` qua lỗ tròn trên vách Phải `right_panel (-X)`, quan sát từ phía trong để cắm chặt lại giắc `SOLAR` vào `EPS_v1.2` (dây uốn dưới nền tấm pin). **Sau khi mặt Top `+Z` và vách `right_panel` đã cố định chắc chắn**, mới đặt tấm `Solar Cell 110 × 80 mm` lên mặt `-X` và bắt 4 vít hoàn tất.
   ![Trình tự HEPTA-SAT: Đóng Top +Z và RBF trước rồi gắn Solar Cell -X sau cùng](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_15_payload_solar_top_assembly.png)
   ![Bước 6.4 — Luồn dây SOLAR và gắn tấm Solar Cell 110x80mm lên vách phải -X sau cùng](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05d_solar_cell_attach.png)

## 4. Kiểm tra & Nghiệm thu Tích hợp (AIT)

- Kiểm tra độ đồng phẳng của 4 thanh ray, ngàm Camera giấu kín trong `+Y`, chốt `RBF` cài/rút trơn tru từ bên ngoài, đủ **36 vít 4 cạnh vàng đồng** siết đều đối xứng và các giắc `BAT`, `SOLAR`, `RDS`, `J2 (GPS)`, `J3 (CAM)` khóa chặt trước khi rút chốt thử nghiệm.

![Bước 6.5 — Hoàn thiện vệ tinh PTIT CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05e_final_12u_complete.png)
![Bốn góc nhìn hoàn thiện đa chiều và Bảng kiểm tra AIT](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_16_final_integration_views.png)
