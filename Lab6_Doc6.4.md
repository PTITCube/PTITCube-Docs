# Lab 6: Doc 6.4 - Hướng dẫn lắp ráp khung bộ kit

Tài liệu này tổng hợp quy trình lắp các tầng bo mạch và khung cơ khí của bộ kit. Bổ sung hình vào các vị trí được đánh dấu.

Tham khảo Video 6.2 về quy trình lắp ráp trước khi bắt đầu.

## 1. Linh kiện lắp ráp

- Các tầng bo mạch PC/104.
- Trụ ren cách tầng cao 15 mm.
- Bốn thanh ren inox M3.
- Các tấm vách nhôm và bốn thanh ray dẫn hướng.
- Bu lông inox A2-70 và keo khóa ren Loctite 222.

> **Vị trí chèn hình:** Các linh kiện và thứ tự lắp ráp.

## 2. Lắp các tầng bo mạch

1. Xếp các tầng bo mạch theo đúng thứ tự.
2. Dùng trụ ren cách tầng để giữ khoảng cách giữa các bo.
3. Luồn bốn thanh ren M3 qua các lỗ ở góc và cố định cụm bo.

> **Vị trí chèn hình:** Thứ tự xếp bo mạch, trụ ren và thanh ren.

## 3. Lắp khung ngoài

1. Ghép các tấm vách nhôm quanh cụm bo.
2. Lắp bốn thanh ray dẫn hướng.
3. Siết đều bu lông bằng tua-vít cầm tay, tránh làm khung bị vênh.

> **Vị trí chèn hình:** Lắp vách nhôm, thanh ray và vị trí siết bu lông.

## 4. Kiểm tra sau khi lắp

- Kiểm tra độ vững chắc của khung và đầu nối dây.
- Kiểm tra độ đồng phẳng của bốn thanh ray.


---

## 🔧 Minh họa Lắp ráp Khung Cơ khí PTIT CubeSat 1.2U (Từ mô hình CAD 3D)

1. **Bước 1 — Lắp khối Pin Li-Po vào Khay đáy (`-Z`):** Cố định pin ở mặt đáy và luồn dây giắc `BAT1` lên tầng bo `EPS_v1.2`, sau đó xếp chồng 3 tầng bo mạch qua thanh Bus `2×16`.
   ![Lắp khay đáy và khối pin Li-Po](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05a_bottom_battery.png)
2. **Bước 2 — Lắp 4 Vách khung 1.2U & Giá đỡ Camera (`hold camera`):** Lắp vách trước (`-Y`), vách sau (`+Y`), vách trái (`-X`), vách phải (`+X`) và cố định giá giữ Camera đồng tâm với cửa sổ quang học.
   ![Lắp 4 vách khung 1.2U và giá đỡ Camera](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05b_chassis_walls.png)
3. **Bước 3 — Lắp Tấm Pin Mặt Trời `110 × 80 mm` (`+X`):** Luồn dây qua lỗ tròn trên vách phải, cắm đúng cực vào giắc `SOLAR1` và gắn tấm pin lên mặt ngoài `+X`.
   ![Lắp tấm Solar Cell 110x80mm lên mặt +X](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05c_solar_cell_attach.png)
4. **Bước 4 — Đóng Nắp trên (`+Z`) & Cài Chốt An toàn RBF:** Kiểm tra anten LoRa, dây GPS/CAM và thẻ MicroSD, sau đó hạ nắp trên, siết 4 ốc M3 và cài chốt đỏ `RBF` vào khe rãnh.
   ![Đóng nắp trên và cài chốt an toàn RBF](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05d_top_rbf_exploded.png)
5. **Bước 5 — Hoàn thiện Vệ tinh PTIT CubeSat 1.2U:** Sẵn sàng cho quy trình kiểm tra nghiệm thu tích hợp (AIT).
   ![Hoàn thiện vệ tinh PTIT CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05e_final_12u_complete.png)
