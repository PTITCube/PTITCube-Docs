# Lab 3: Doc 3.5 - Hướng dẫn kết nối thẻ microSD

Tài liệu này hướng dẫn kết nối và sử dụng khe thẻ nhớ MicroSD qua bus SPI với ESP32 để thực hành lưu trữ dữ liệu C&DH.

## 1. Bố trí khe thẻ nhớ `MicroSD (P1)` trên Kit PTIT CubeSat 1.2U

Trên kit vệ tinh thực tế, **khe thẻ nhớ `MicroSD (P1)` đã được hàn hoàn thiện sẵn ở mặt dưới của bo `EPS_v1.2`** (cạnh giắc `SOLAR`) và đi dây ngầm sẵn trên PCB tới thanh Bus `J4` / chân SPI của `ESP32`. Sinh viên chỉ cần định dạng thẻ `FAT32` và đẩy nhẹ thẻ vào khe `P1` cho tới khi khớp lẫy giữ (nên cắm sẵn trước khi cố định cụm bo vào khung cơ khí).

![Khe thẻ nhớ MicroSD P1 và điện trở kéo SMD mặt dưới bo EPS_v1.2](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_03_microsd_p1.png)
*Hình: Mô hình CAD 3D mặt dưới (`B.Cu`) bo `EPS_v1.2` thể hiện khe `MicroSD (P1)` hàn sẵn, 4 điện trở kéo + tụ lọc SMD và giắc `SOLAR`.*

## 2. Kết nối SPI chuẩn (Trên bo `EPS_v1.2` & Breadboard rời)

| Khe `MicroSD (P1)` | Chân `ESP32` | Chân trên Bus `J4 (2×16)` |
| :--- | :--- | :--- |
| `MOSI` (`CMD`) | `GPIO23` | Chân `16` |
| `MISO` (`DAT0`) | `GPIO19` | Chân `21` |
| `SCK` (`CLK`) | `GPIO18` | Chân `22` |
| `CS` (`DAT3`) | `GPIO13` | Chân `13` |
| `VCC` | `3.3 V` (LDO ESP32) | Chân `30` (`3V3`) |
| `GND` | `GND` | Chân `29` / `31` |

Ví dụ trong Lab 3 đặt chân chọn thẻ nhớ là `SD_CS_PIN 13`.

![Bảng phân chân SPI của khe MicroSD P1 trên thanh Bus 2x16](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_12_bus_interface_stacking.png)
*Hình: Sơ đồ phân chân giao tiếp SPI của thẻ `MicroSD (P1)` (`MOSI/MISO/SCK/CS`) trên hệ Bus `2×16`.*

## 3. Kiểm tra trước khi thực hành

- Xác nhận thẻ nhớ MicroSD đã định dạng `FAT32` và đẩy khớp lẫy giữ vào khe `P1` mặt dưới bo `EPS_v1.2` (công tắc `U4 = OFF` khi tháo/cắm thẻ).
- Đối chiếu chân `CS` với cấu hình `SD_CS_PIN 13` trong chương trình; giữ công tắc nguồn `U4 = ON` để đường `3V3` (chân `30`) cấp nguồn ổn định cho thẻ.
