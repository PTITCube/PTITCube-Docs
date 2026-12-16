# Lab 5: Truyền thông và trạm mặt đất

---

## 📖 Doc 5.1: Truyền thông vô tuyến và cân bằng tuyến

### 1. Vai trò của phân hệ truyền thông
Phân hệ Truyền thông được xem như "Giọng nói và Đôi tai" của CubeSat. Cho dù các phân hệ khác hoạt động hoàn hảo và thu thập được hàng nghìn bức ảnh giá trị, nếu phân hệ COM thất bại, vệ tinh sẽ vĩnh viễn trở thành một khối rác vũ trụ câm lặng. Phân hệ COM đảm nhận:
- **Tuyến truyền Đường xuống (Downlink):** Định kỳ phát sóng các gói tin tín hiệu định vị (Beacon) thông báo trạng thái sinh tồn của vệ tinh ($V_\text{bat}$, SOC, nhiệt độ) và truyền dữ liệu khoa học, hình ảnh về mặt đất.
- **Tuyến truyền Đường lên (Uplink):** Lắng nghe các mệnh lệnh viễn lệnh (Telecommands) từ Trạm mặt đất để điều khiển vệ tinh, nạp cấu hình mới hoặc kích hoạt chế độ an toàn.

### 2. Sóng UHF ở băng tần 433 MHz
Băng tần sóng cực ngắn UHF (Ultra High Frequency, 300 MHz - 3 GHz) là băng tần kinh điển cho các vệ tinh CubeSat giáo dục và nghiên cứu:
- **Khả năng Xuyên qua Tầng Điện ly (Ionospheric Penetration):** Khác với sóng ngắn HF bị phản xạ ngược lại Trái Đất, sóng vô tuyến tần số 433 MHz có khả năng xuyên thủng tầng điện ly của khí quyển để đi vào không gian sâu với độ suy hao tối thiểu.
- **Kích thước Ăng-ten Hợp lý:** Bước sóng $\lambda$ ở tần số 433 MHz là:

$$\lambda = \frac{c}{f} = \frac{3 \times 10^8\text{ m/s}}{433 \times 10^6\text{ Hz}} \approx 0.693\text{ m} = 69.3\text{ cm}$$

  Một ăng-ten đơn cực một phần tư bước sóng (λ/4) chỉ có chiều dài xấp xỉ 17.3 cm, rất lý tưởng để cuộn gọn gàng bên trong khung 1U trước khi bung mở ngoài không gian.

### 3. Suy hao truyền sóng trong không gian tự do
Khi sóng điện từ lan truyền từ ăng-ten phát hình cầu ra không gian vô tận, mật độ công suất sóng bị suy giảm theo bình phương khoảng cách. Công thức suy hao truyền sóng trong không gian tự do (**Free-Space Path Loss - FSPL**) của Harald T. Friis:

$$\text{FSPL} = \left(\frac{4\pi d}{\lambda} \right)^2 = \left(\frac{4\pi d f}{c} \right)^2$$

Chuyển đổi sang đơn vị logarit Decibel (dB):

$$\text{FSPL (dB)} = 20 \log_{10}(d\text{ [km]}) + 20 \log_{10}(f\text{ [MHz]}) + 32.44$$

- **Tính toán Thực tế cho CubeSat Quỹ đạo LEO:**
  - Tần số phát sóng: f = 433 MHz.
  - Khoảng cách đường truyền xiên khi vệ tinh vừa mọc ở góc tà thấp (10° trên đường chân trời): $d \approx 800\text{ km}$.

$$\text{FSPL (dB)} = 20 \log_{10}(800) + 20 \log_{10}(433) + 32.44 \approx 58.06 + 52.73 + 32.44 \approx \mathbf{143.23\text{ dB}}$$

- Nhận xét: Sóng vô tuyến bị suy yếu tới 143 dB (tương đương năng lượng bị suy giảm hơn 10¹⁴ lần) trên hành trình xuyên qua bầu khí quyển xuống mặt đất!

![Sơ đồ cân bằng tuyến truyền thông vô tuyến LEO](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/lab5_rf_link_budget.png)

### 4. Cân bằng tuyến truyền thông
Bảng cân đối tuyến truyền thông tổng hợp toàn bộ các nguồn tăng ích và suy hao trên toàn bộ chuỗi thu phát:

$$P_\text{rx (dBm)} = P_\text{tx} + G_\text{tx} - L_\text{tx} - \text{FSPL} - L_\text{atm} + G_\text{rx} - L_\text{rx}$$

Trong đó:
- $P_\text{tx}$: Công suất máy phát vệ tinh (+20 dBm = 100 mW).
- $G_\text{tx}$: Độ tăng ích ăng-ten phát trên vệ tinh (+2.15 dBi cho ăng-ten lưỡng cực Dipole).
- $L_\text{tx}, L_\text{rx}$: Tổn hao trên cáp nối và đầu nối Connector (≈ 1.0 dB).
- $\text{FSPL}$: Suy hao không gian tự do (≈ 143.2 dB).
- $L_\text{atm}$: Tổn hao hấp thụ do khí quyển và tầng điện ly (≈ 1.5 dB).
- $G_\text{rx}$: Độ tăng ích ăng-ten thu trạm mặt đất (ví dụ ăng-ten định hướng Yagi 9 phần tử đạt +12.0 dBi).
- **Công suất Thu Dự kiến ($P_\text{rx}$):**

$$P_\text{rx} = 20 + 2.15 - 1.0 - 143.2 - 1.5 + 12.0 - 1.0 \approx \mathbf{-112.55\text{ dBm}}$$

- **Độ Dự trữ Tuyến (Link Margin):**
  Nếu bộ thu LoRa mặt đất có độ nhạy thu đạt $S_\text{rx} = -140\text{ dBm}$, thì độ dự trữ tuyến truyền thông là:

$$\text{Margin} = P_\text{rx} - S_\text{rx} = (-112.55\text{ dBm}) - (-140\text{ dBm}) = \mathbf{+27.45\text{ dB}}$$

  Quy chuẩn không gian yêu cầu độ dự trữ tuyến truyền thông tối thiểu phải ≥ +6 dB. Với mức dự trữ +27.45 dB, tuyến truyền tin của PTITCube hoạt động cực kỳ tin cậy ngay cả khi trời mưa bão.

### 5. Hiệu ứng Doppler trên quỹ đạo LEO
Do vệ tinh bay với vận tốc quỹ đạo cực lớn (v ≈ 7.6 km/s), tần số sóng vô tuyến thu được tại trạm mặt đất bị dịch chuyển theo hiệu ứng Doppler:

$$f_\text{rx} = f_0 \left(1 + \frac{v_\text{los}}{c} \right)$$

Trong đó: $v_\text{los}$ là vận tốc dọc theo đường ngắm (Line-of-Sight Velocity).
- Khi vệ tinh vừa mọc ở phía chân trời và bay lại gần trạm: $v_\text{los} > 0$, tần số thu được dịch lên cao nhất ($+\Delta f$).
- Khi vệ tinh bay ngang qua đỉnh đầu (CPA - Closest Point of Approach): $v_\text{los} = 0$, tần số thu được đúng bằng tần số danh định $f_0$.
- Khi vệ tinh bay ra xa về phía chân trời lặn: $v_\text{los} < 0$, tần số thu được dịch xuống thấp nhất ($-\Delta f$).
- Ở băng tần 433 MHz, độ lệch tần Doppler cực đại có thể lên tới:

$$\Delta f_\text{max} \approx 433\text{ MHz} \times \frac{7.6\text{ km/s}}{300.000\text{ km/s}} \approx \pm \mathbf{10.97\text{ kHz}}$$

  Trạm mặt đất bắt buộc phải có thuật toán điều chỉnh tần số thu tự động (Doppler Tracking) bám theo độ dịch chuyển này để không bị mất tín hiệu.

---

### ❓ Câu Hỏi Củng Cố Kiến Thức (Doc 5.1)
1. **Theo phương trình suy hao truyền sóng trong không gian tự do của Friis (FSPL), khi khoảng cách truyền tăng gấp đôi thì độ suy hao tín hiệu sẽ:**
   - A. Giảm đi một nửa công suất
   - B. Không thay đổi nếu anten chuẩn
   - C. Tăng thêm khoảng 6 dB
   - D. Giảm đi chính xác 3 dB

2. **Hiện tượng dịch tần Doppler xảy ra đối với tín hiệu vô tuyến của CubeSat quỹ đạo LEO có đặc điểm gì khi vệ tinh bay qua trạm mặt đất?**
   - A. Tần số thu cao hơn khi vệ tinh tiến lại gần, và thấp hơn khi bay ra xa
   - B. Tần số thu được luôn bằng chính xác tần số phát
   - C. Tần số thu luôn giảm dần về 0 khi vệ tinh đạt góc ngẩng cực đại
   - D. Tần số phát của vệ tinh tự động thay đổi theo nhiệt độ vỏ

---

---

## 📖 Doc 5.2: Đóng gói bản tin, CRC-16 và chuẩn CCSDS

### 1. Cấu trúc khung bản tin
Để đảm bảo dữ liệu truyền qua không gian không bị xáo trộn, luồng byte được đóng gói thành các cấu trúc khung truyền tin tiêu chuẩn:

| Trường | Độ dài | Mô tả |
| :--- | :--- | :--- |
| **Preamble** | 4 byte | Chuỗi `0xAA 0xAA 0xAA 0xAA`, đồng bộ bộ thu. |
| **Sync Word** | 2 byte | `0xD3 0x91`, đánh dấu đầu gói tin. |
| **Packet Length** | 1 byte | Độ dài phần dữ liệu ($N$). |
| **Satellite ID** | 1 byte | Mã vệ tinh, ví dụ `0x42`. |
| **Packet Sequence** | 2 byte | Số thứ tự từ 0 đến 65535. |
| **Telemetry Data** | $N - 5$ byte | Điện áp, SOC, nhiệt độ, áp suất, gia tốc và tọa độ GPS. |
| **CRC-16** | 2 byte | Phát hiện lỗi dữ liệu. |

![Cấu trúc khung bản tin viễn trắc và mã kiểm tra CRC-16](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/lab5_telemetry_frame_crc.png)

### 2. Kiểm tra lỗi bằng CRC-16-CCITT
Trong không gian, nhiễu có thể làm sai một số bit dữ liệu. Phương pháp tính tổng đơn giản có thể bỏ sót lỗi khi hai lỗi bit triệt tiêu nhau.
- **Thuật toán CRC-16-CCITT:** Sử dụng đa thức sinh chuẩn quốc tế:

$$G(x) = x^{16} + x^{12} + x^5 + 1 \quad (\text{Hex: } \mathbf{0x1021})$$

  Giá trị khởi tạo thanh ghi: `0xFFFF`.
- Khi trạm mặt đất nhận được gói tin, nó thực hiện tính toán lại mã CRC trên toàn bộ chuỗi byte nhận được. Nếu mã CRC tính toán trùng khớp hoàn toàn với 2 byte CRC đính kèm ở cuối gói tin, gói tin được xác nhận là vẹn toàn 100%. Nếu sai khác dù chỉ một bit, gói tin bị loại bỏ ngay lập tức.

### 3. Kiểm soát luồng và phân mảnh gói tin
- **Cơ chế dừng và chờ (ARQ):**
  - Trạm mặt đất gửi lệnh; vệ tinh kiểm tra CRC và phản hồi `ACK` nếu hợp lệ. Trạm chỉ gửi lệnh tiếp theo sau khi nhận `ACK`. Nếu hết thời gian chờ, trạm gửi lại tối đa ba lần.
- **Chia nhỏ tệp ảnh:**
  - Một bức ảnh JPEG có dung lượng $30\text{ KB}$ không thể phát trong một gói tin duy nhất vì xác suất xảy ra lỗi trên gói tin lớn là rất cao.
  - Tệp ảnh được chia thành các mảnh 64 byte.
  - Mỗi mảnh được gắn thêm tiêu đề: `[Image_ID, Chunk_Index, Total_Chunks]`. Trạm mặt đất đón nhận từng mảnh và ráp lại thành bức ảnh hoàn chỉnh. Nếu thiếu mảnh nào, trạm chỉ cần yêu cầu phát lại đúng mảnh đó.

### 4. Chuẩn CCSDS và giao thức AX.25
- **AX.25:** Giao thức truyền gói tin vô tuyến nghiệp dư; địa chỉ gọi hiệu xác định trạm gửi và nhận.
- **CCSDS:** Bộ tiêu chuẩn truyền thông dữ liệu không gian do NASA, ESA và JAXA ban hành, gồm giao thức RF, liên kết dữ liệu và sửa lỗi như LDPC, Turbo Codes.

---

### ❓ Câu Hỏi Củng Cố Kiến Thức (Doc 5.2)
1. **Mã kiểm tra lỗi dư thừa chu kỳ CRC-16-CCITT được đính kèm vào cuối gói tin viễn trắc nhằm mục đích kỹ thuật gì?**
   - A. Mã hóa bảo mật chống nghe lén thông tin
   - B. Định vị tọa độ của vệ tinh trong không gian
   - C. Tự động nén kích thước gói dữ liệu xuống một nửa
   - D. Phát hiện các bit dữ liệu bị sai lệch do nhiễu đường truyền không dây

2. **Khung tin CCSDS gồm những phần chính nào?**
   - A. Bootloader, Firmware, Memory Dump
   - B. Tiêu đề, dữ liệu và mã kiểm tra
   - C. IP Address, Port Number, Gateway
   - D. Preamble, Sync Word, Frequency

---

---

## 📖 Doc 5.3: LoRa E32 và trạm mặt đất

### 1. Công nghệ LoRa
Module **Ebyte E32-433T20D** sử dụng chip thu phát bán dẫn SX1278 của hãng Semtech ứng dụng kỹ thuật điều chế trải phổ CSS:
- Thay vì truyền tín hiệu trên một tần số cố định, năng lượng sóng được quét biến thiên liên tục theo tần số (xung Chirp).
- Khả năng giải mã tín hiệu nằm sâu dưới mức nhiễu nền (dưới Noise Floor tới -20 dB), mang lại độ nhạy thu vô song (lên tới -148 dBm) với công suất phát chỉ 100 mW (+20 dBm).
- **Các Tham số Cấu hình:**
  - **Hệ số Trải phổ (Spreading Factor - SF7 đến SF12):** SF càng lớn, tầm xa càng tăng nhưng tốc độ truyền dữ liệu (Data Rate) càng giảm.
  - **Băng thông (Bandwidth - BW):** Thường chọn 125 kHz cho kênh UHF.

![Kiến trúc truyền thông LoRa E32 và Trạm Mặt đất](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/lab5_lora_ground_station.png)

### 2. Chân và chế độ hoạt động của Ebyte E32
Module E32 giao tiếp với vi điều khiển OBC thông qua cổng UART1 chuẩn và hai chân điều khiển chế độ `M0`, `M1`:

![Module LoRa Ebyte E32-TTL-100 với hàng chân UART và cổng anten SMA](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/Lab5.3_loraE32.png)

*Module E32-TTL-100. Đối chiếu hàng chân bên trái từ trên xuống (M0, M1, RXD, TXD, AUX, VCC, GND) với bảng đấu nối bên dưới. Đầu nối anten nằm ở bên phải.*

- **Sơ đồ đấu nối phần cứng chuẩn hóa :**

| Chân E32 | Nối với ESP32 | Hướng | Chức năng |
| :--- | :--- | :--- | :--- |
| `TXD` | `RXD` (UART1) | Vào | Dữ liệu từ E32 đến OBC. |
| `RXD` | `TXD` (UART1) | Ra | Dữ liệu từ OBC đến E32. |
| `AUX` | Chân AUX | Vào | `HIGH`: rảnh; `LOW`: bận. |
| `M0`, `M1` | Chân M0, M1 | Ra | Chọn chế độ hoạt động. |
| `VCC`, `GND` | 3.3 V, GND | Nguồn | Cấp nguồn cho module. |

| Chế độ | Chân M0 | Chân M1 | Chức năng |
| :--- | :--- | :--- | :--- |
| **Mode 0** | `LOW` | `LOW` | Truyền dữ liệu qua UART. |
| **Mode 1** | `HIGH` | `LOW` | Thêm tiền tố để đánh thức bộ thu. |
| **Mode 2** | `LOW` | `HIGH` | Tiết kiệm điện, chỉ thức dậy khi nhận tín hiệu đánh thức. |
| **Mode 3** | `HIGH` | `HIGH` | Đọc hoặc ghi cấu hình tần số và tốc độ baud. |

- **Chân trạng thái `AUX`:**
  - Chân ngõ ra báo trạng thái bận của module:
    - Mức `LOW`: Module đang bận truyền dữ liệu ra ăng-ten hoặc bộ đệm FIFO nội bộ đang nạp dữ liệu.
    - Mức `HIGH`: Module rảnh rỗi, sẵn sàng nhận dữ liệu mới từ vi điều khiển.
  - Phần mềm bay bắt buộc phải kiểm tra `digitalRead(AUX_PIN) == HIGH` trước khi gửi byte tiếp theo qua UART.

### 3. Cấu hình module bằng PTITCube RF Configurator
Nhằm tối ưu hóa quy trình cấu hình trên mọi nền tảng hệ điều hành (Windows, macOS, Linux) mà không cần cài đặt bất kỳ phần mềm máy tính trung gian nào, toàn bộ quá trình đọc và ghi tham số cho các module thu phát LoRa dòng E32 (Ebyte) và AS32 (Ashining) được thực hiện trực tiếp trên trình duyệt thông qua **Trang Web Cấu Hình PTITCube RF Configurator** (truy cập tại: `https://ptitcube.github.io/RF-Setting-Web/`).

#### a. Giao tiếp qua Web Serial API
- Trang web ứng dụng tiêu chuẩn công nghệ **Web Serial API** trên các trình duyệt web hiện đại (Google Chrome, Microsoft Edge, Opera), cho phép trang web kết nối trực tiếp hai chiều với cổng COM ảo của mạch nạp USB-to-UART.
- Người dùng chỉ cần cắm mạch nạp USB nối với module LoRa, chọn cổng kết nối trên trình duyệt và thiết lập tốc độ truyền thông cấu hình danh định của module ở Mode 3 là **9600 bps** (8N1).

#### b. Kết nối phần cứng khi cấu hình
- **Chân Chọn Chế Độ:** Module LoRa bắt buộc phải được chuyển sang **Mode 3 (Sleep / Config Mode)**:
  - Chân `M0` nối lên mức **HIGH** (3.3V).
  - Chân `M1` nối lên mức **HIGH** (3.3V).
- **Đường Truyền UART:**
  - `TXD` của module LoRa nối vào chân `RXD` của mạch nạp USB-to-UART.
  - `RXD` của module LoRa nối vào chân `TXD` của mạch nạp USB-to-UART.
  - Cấp nguồn 3.3V hoặc 5V và nối chung Mass (`GND`).

#### c. Khung lệnh cấu hình 6 byte
Giao thức giao tiếp cấu hình của module E32 và AS32 sử dụng khung chuẩn 6 byte (`HEAD, ADDH, ADDL, SPED, CHAN, OPTION`):
- **Byte 0 (HEAD - Mã lệnh hoạt động):**
  - `0xC0`: **Lưu Vĩnh Viễn vào EEPROM (Permanent Save):** Các tham số được ghi đè vào bộ nhớ không bay hơi của module, giữ nguyên giá trị ngay cả khi tắt nguồn hoặc reset.
  - `0xC2`: **Lưu Tạm Thời vào RAM (Temporary Save):** Tham số được áp dụng ngay lập tức nhưng chỉ lưu trên bộ nhớ RAM; khi mất điện hoặc reset, module sẽ quay về cấu hình cũ. Phù hợp cho việc kiểm thử nhanh.
  - Lệnh đọc cấu hình hiện tại: Gửi chuỗi 3 byte `0xC1 0xC1 0xC1`. Module sẽ phản hồi khung 6 byte thông số đang áp dụng.
  - Lệnh khôi phục cấu hình mặc định (Reset): Gửi chuỗi 3 byte `0xC4 0xC4 0xC4`.
- **Byte 1 & Byte 2 (ADDH, ADDL - Địa chỉ Module):**
  - Định danh địa chỉ mạng của module từ `0x0000` đến `0xFFFF`.
  - Giá trị `0xFFFF` được quy ước làm địa chỉ **Phát Quảng Bá (Broadcast)**; mọi node máy thu trên cùng kênh tần số đều sẽ tiếp nhận được bản tin.
- **Byte 3 (SPED - Tốc độ UART & Air Data Rate):**
  - Cấu hình tốc độ baud UART (1200 đến 115200 bps), cơ chế kiểm tra chẵn lẻ Parity (8N1, 8O1, 8E1).
  - Cấu hình tốc độ truyền không dây qua sóng vô tuyến (Air Data Rate từ 0.3 kbps đến 19.2 kbps). Air Data Rate càng thấp thì độ nhạy thu càng cao, tầm truyền xa càng lớn.
- **Byte 4 (CHAN - Kênh Tần Số Hoạt Động):**
  - Đối với dòng module 433 MHz, dải kênh CHAN từ `0x00` đến `0x1F` (0 đến 31).
  - Tần số thực tế được tính theo công thức:

$$f_\text{RF} = 410\text{ MHz} + \text{CHAN} \times 1\text{ MHz}$$

    *(Ví dụ: $\text{CHAN} = 23 \implies f_\text{RF} = 433.0\text{ MHz}$)*.
- **Byte 5 (OPTION - Tùy Chọn Hoạt Động):**
  - Chọn chế độ truyền: Truyền trong suốt (Transparent Transmission) hoặc Truyền cố định có định tuyến địa chỉ (Fixed Transmission).
  - Cấu hình công suất phát tối đa (lên tới 20 dBm = 100 mW) và kích hoạt mã sửa lỗi tiến truyền trước (FEC - Forward Error Correction).

#### d. Tính năng của trang cấu hình
1. **Quick Presets (Cấu Hình Mẫu Nhanh):** Cung cấp sẵn các bộ thông số tối ưu cho từng kịch bản vệ tinh chỉ với một cú nhấp chuột:
   - *CubeSat Telemetry Profile:* Tối ưu cân bằng giữa tầm xa và tốc độ phát viễn trắc.
   - *Long Range Mission:* Tối đa hóa độ nhạy thu để vượt qua cự ly truyền thông vũ trụ xa nhất.
   - *High-Speed Payload:* Tăng tốc độ truyền tải gói tin để tải dữ liệu tệp ảnh.
2. **Interactive Hardware Visualizer:** Hiển thị sơ đồ đồ họa trực quan trạng thái gạt chân jumper `M0`, `M1` và các chân nối dây trên kit thật, giúp hạn chế tối đa nhầm lẫn phần cứng.
3. **Packet Tester (Kiểm Tra Gói Tin Thực Nghiệm):** Hỗ trợ gửi/nhận dữ liệu kiểm thử trực tiếp trên web theo cả dạng văn bản (ASCII) và chuỗi Hex.
4. **Arduino C++ Code Generator:** Tự động sinh mã nguồn khởi tạo thư viện C++ tương thích với mã cấu hình vừa tạo để sao chép thẳng vào dự án PlatformIO / Arduino IDE.

### 4. Kiến trúc trạm mặt đất
Một trạm mặt đất thu nhận tín hiệu CubeSat tiêu chuẩn bao gồm:
1. **Ăng-ten Định hướng Thu sóng:** Ăng-ten Yagi-Uda hoặc ăng-ten phân cực tròn xoắn ốc (Helical Antenna) băng tần UHF có độ tăng ích cao ($10 - 14\text{ dBi}$).
2. **Khối Thu Sóng Vô tuyến Định nghĩa bằng Phần mềm (SDR - Software Defined Radio):** Các thiết bị SDR băng rộng (như RTL-SDR, HackRF, LimeSDR) kết nối máy tính qua cổng USB, số hóa toàn bộ phổ tần vô tuyến.
3. **Biểu đồ Thác Nước Phổ Tần (Waterfall Display):** Hiển thị cường độ tín hiệu theo tần số và thời gian, cho phép kỹ sư quan sát trực quan đường vệt tín hiệu của vệ tinh và độ cong dịch tần Doppler khi vệ tinh bay qua.
4. **Cơ cấu Chân đế Xoay 2 Trục (Azimuth / Elevation Rotator):** Tự động điều khiển hướng ăng-ten ngửa lên bầu trời và quay bám sát theo vị trí vệ tinh được tính toán từ tệp dữ liệu quỹ đạo hai dòng **TLE (Two-Line Element)** nhờ phần mềm Orbitron hoặc Gpredict.

---

### ❓ Câu Hỏi Củng Cố Kiến Thức (Doc 5.3)
1. **Chân tín hiệu AUX trên module viễn thông LoRa Ebyte E32 có ý nghĩa chỉ thị trạng thái nào?**
   - A. Chỉ thị trạng thái bận/rảnh: mức LOW là đang bận xử lý/truyền nhận, HIGH là rảnh
   - B. Cấp nguồn phụ trợ khi pin yếu
   - C. Chuyển đổi giữa chế độ phát và chế độ ngủ
   - D. Báo động nhiệt độ module vượt ngưỡng

2. **Để module LoRa E32 hoạt động ở chế độ truyền nhận vô tuyến bình thường (Normal Mode), hai chân M0 và M1 cần được cấu hình mức logic nào?**
   - A. M0 = 1, M1 = 1
   - B. M0 = 1, M1 = 0
   - C. M0 = 0, M1 = 0
   - D. M0 = 0, M1 = 1

3. **Khi cấu hình các tham số hoạt động cho module LoRa E32/AS32 trên Trang Web Cấu Hình PTITCube RF Configurator, byte lệnh đầu tiên mang giá trị 0xC0 có ý nghĩa gì?**
   - A. Lưu vĩnh viễn các tham số cấu hình vào bộ nhớ EEPROM của module
   - B. Lưu tạm thời các tham số vào RAM, mất sau khi reset
   - C. Xóa sạch toàn bộ bộ nhớ flash
   - D. Bật chế độ quét sóng vô tuyến tự động

4. **Trang Web Cấu Hình PTITCube RF Configurator sử dụng công nghệ nào để giao tiếp trực tiếp với cổng nối tiếp USB-to-UART trên trình duyệt?**
   - A. Web Serial API
   - B. Adobe Flash Player
   - C. Microsoft ActiveX
   - D. Giao thức FTP

---

## 📖 Doc 5.4: Hướng dẫn lắp đặt & kết nối module LoRa `AS32 / E32-TTL-100`

Tài liệu này hướng dẫn sơ đồ chân và trình tự cắm module LoRa `AS32 / E32-TTL-100` lên cặp jump cái đen `S4 (1×7 + 1×3)` tại khung `U6` trên bo `sensor1`, nối trực tiếp với `ESP32` qua thanh Bus `2×16` theo mô hình CAD 3D mới nhất.

### 1. Lắp đặt Tuần tự Module LoRa & Anten SMA trên Bo `sensor1` (Theo trình tự CAD 3D)

Trên bo `sensor1` (đã hoàn thiện 3 cảm biến I2C, IC `74HC4066N` và cáp `J2/J3` từ Lab 4), cặp jump cái đen `S4 (1×7 + 1×3)` tại vị trí `U6` đã được hàn sẵn:

1. **Bước 5.1 — Cắm module LoRa `AS32 / E32-TTL-100` vào đế `S4`:** Ngắt toàn bộ nguồn (`U4 = OFF`); căn đúng hàng 7 chân tín hiệu (`MD0, MD1, RXD, TXD, AUX, VCC, GND`) và hàng 3 chân giữ cơ khí màu **vàng kim** (kèm ký hiệu chân sáng màu) vào cặp jump cái đen `S4 (1×7 + 1×3)` tại khung `U6`, hướng đầu nối **SMA cái gắn liền mép bo `U6`** ra sát mép sau (`-Y`) của bo `sensor1`.
   ![Hướng dẫn cắm module LoRa AS32/E32 vào đế S4 trên bo sensor1](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04a_lora_exploded.png)
2. **Bước 5.2 — Vặn chặt Anten SMA 170 mm & Kiểm tra tổng thể bo `sensor1`:** Hệ thống chỉ sử dụng **2 loại đầu nối SMA**: **SMA cái** gắn liền trên module LoRa `U6` và **SMA đực** trên anten LoRa 170 mm (`TX433-JKS-20`). Vặn chặt anten SMA đực vào `U6` để kiểm tra RF (**không dùng dây chuyển IPEX hay đai ốc gắn khung**). Khi ghép khung 1.2U ở Lab 6, **tháo tạm anten ra trước khi lắp Mặt Sau (`-Y`)**, sau đó xuyên thẳng anten qua lỗ `Ø15 mm` vặn lại vào SMA cái trên `U6`.
   ![Hoàn thiện bo sensor1 với module LoRa, anten SMA 170mm và cáp GPS/CAM](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_04b_sensor_complete.png)

### 2. Kết nối `LoRa AS32 / E32-TTL-100 (U6)` với `ESP32` qua Bus `J1 / J4`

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

### 3. Cấu hình thông số RF qua USB-UART rời

Khi cấu hình tham số RF trên trình duyệt bằng **PTITCube Web RF Configurator** (`https://ptitcube.github.io/RF-Setting-Web/`), rút module LoRa khỏi đế `S4`, đặt `MD0 = HIGH` và `MD1 = HIGH` (Config Mode), nối chéo `TXD ↔ RXD`, nối chung `GND` và cấp nguồn `5 V` ổn định qua mạch chuyển USB-UART.

---

## 💻 Hướng dẫn thực hành Lab 5: Truyền nhận dữ liệu và lệnh

### 1. Đóng Gói và Phát Bản Tin Viễn Trắc Telemetry qua C++
```cpp
#include <HardwareSerial.h>

HardwareSerial LoRaSerial(1); // Sử dụng UART1 cho LoRa E32

struct __attribute__((packed)) TelemetryPacket {
    uint8_t syncWord[2];     // 0xD3, 0x91
    uint8_t packetLen;       // Kích thước gói
    uint8_t satId;           // 0x01
    uint16_t seqNum;         // Số thứ tự gói
    float vbat;              // Điện áp pin
    float temp;              // Nhiệt độ
    uint16_t crc16;          // Mã kiểm tra lỗi
};

uint16_t calcCRC16(const uint8_t *data, uint16_t len) {
    uint16_t crc = 0xFFFF;
    for (uint16_t i = 0; i < len; i++) {
        crc ^= ((uint16_t)data[i] << 8);
        for (uint8_t j = 0; j < 8; j++) {
            if (crc & 0x8000) crc = (crc << 1) ^ 0x1021;
            else crc <<= 1;
        }
    }
    return crc;
}

void sendBeacon() {
    static uint16_t count = 0;
    TelemetryPacket pkt;
    pkt.syncWord[0] = 0xD3;
    pkt.syncWord[1] = 0x91;
    pkt.packetLen = sizeof(TelemetryPacket);
    pkt.satId = 0x01;
    pkt.seqNum = count++;
    pkt.vbat = 3.92f;
    pkt.temp = 24.5f;
    pkt.crc16 = calcCRC16((uint8_t*)&pkt, sizeof(TelemetryPacket) - 2);

    LoRaSerial.write((uint8_t*)&pkt, sizeof(TelemetryPacket));
}
```

### 2. Danh mục Bài Thực hành Lab 5
- `Lab5-01a_Send_Telemetry_UART`: Cấu hình thanh ghi hoạt động cho module LoRa E32 ở Mode 3 và phát luồng byte qua UART.
- `Lab5-01b_Send_Telemetry_Library`: Đóng gói cấu trúc bản tin Telemetry chuẩn kèm mã tính CRC-16 tự động.
- `Lab5-02a_Receive_Command_UART`: Lắng nghe chuỗi dữ liệu thô từ cổng không gian và kiểm tra chuỗi đồng bộ Sync Word.
- `Lab5-02b_Receive_Command_Library`: Giải mã mệnh lệnh điều khiển từ mặt đất và kích hoạt chân chấp hành tương ứng.
- `Lab5-03_Ground_Station_Demo`: Xây dựng kịch bản truyền thông hai chiều hoàn chỉnh giữa mô hình vệ tinh và mô hình trạm mặt đất.

### ❓ Câu Hỏi Đánh Giá Kỹ Năng Thực Hành (Lab 5)
1. **Thiết bị thu sóng vô tuyến định nghĩa bằng phần mềm (SDR) tại trạm mặt đất có ưu điểm vượt trội nào?**
   - A. Tự động nạp code từ xa cho vệ tinh
   - B. Xử lý giải điều chế đa băng tần và hiển thị phổ tín hiệu (Waterfall) trực quan
   - C. Không cần kết nối anten thu vẫn bắt được sóng
   - D. Phát sóng công suất hàng nghìn Watt lên quỹ đạo

2. **Cơ chế Stop-and-Wait ARQ trong truyền nhận viễn lệnh mặt đất hoạt động theo chu trình nào?**
   - A. Gửi liên tục không cần quan tâm bên nhận có nhận được hay không
   - B. Tự động mã hóa lệnh thành dạng sóng analog
   - C. Chỉ nhận lệnh từ vệ tinh chứ trạm đất không được gửi lệnh
   - D. Gửi một gói lệnh, chờ gói tin phản hồi (ACK) trước khi gửi tiếp lệnh mới
