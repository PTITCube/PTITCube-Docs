# Lab 6: Cấu trúc cơ khí và tích hợp vật lý

---

## 📖 Doc 6.1: Vai trò khung cơ khí

### 1. Vai trò của phân hệ cấu trúc
Khung CubeSat không chỉ bảo vệ linh kiện mà còn:
- **Chịu tải khi phóng:** Chịu gia tốc tĩnh 10–15 g, rung âm học và rung ngẫu nhiên đến 14 g RMS mà không biến dạng hoặc nứt.
- **Định vị vệ tinh trong ống P-POD:** Giữ đúng kích thước bao ngoài để vệ tinh trượt ra khỏi ống mà không bị kẹt.
- **Tản nhiệt:** Dẫn nhiệt từ linh kiện công suất ra bề mặt khung để bức xạ vào không gian.

![Tổng quan kết cấu khung PTIT CubeSat 1.2U và hệ trục tọa độ +X/+Y/+Z](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_01_system_overview_axes.png)

*Mô hình kết cấu tổng thể PTIT CubeSat 1.2U & hệ trục `+X / +Y / +Z`.*

### 2. Tác động của khung cơ khí lên các phân hệ
Một thay đổi nhỏ trong thiết kế cơ khí sẽ ngay lập tức gây ra hiệu ứng domino ảnh hưởng trực tiếp tới hoạt động của tất cả các phân hệ còn lại:

![Giao diện liên kết cơ khí cấu trúc 1U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/lab6_structure_interfaces.png)

1. **Tác động lên Phân hệ Năng lượng (EPS):**
   - *Tản nhiệt pin:* Pin Li-Po hoạt động an toàn trong khoảng 0–45°C. Cầu nhiệt kim loại dẫn nhiệt từ pin ra khung.
   - *Giữ pin:* Pin Li-Po dạng túi có thể giãn nở khi sạc và xả. Khung cần tạo lực nén đồng đều 10–20 kPa để hạn chế tách lớp điện cực.
   - *Công tắc hành trình:* Vị trí và hành trình công tắc ở chân ray phụ thuộc dung sai gia công khung.
2. **Tác động lên Phân hệ Xử lý Trung tâm (OBC):**
   - *Che chắn nhiễu và bức xạ:* Vách nhôm dày 1.5–2.0 mm giúp giảm nhiễu điện từ và bức xạ ion hóa tác động lên vi xử lý.
   - *Nối mass khung:* Nối các tấm nhôm với mass OBC, bảo đảm điện trở dưới 0.1 Ω để tiêu tán điện tích tĩnh.
3. **Tác động lên Phân hệ Truyền thông (COM):**
   - *Mặt phẳng tiếp địa:* Ăng-ten LoRa đơn cực λ/4 cần mặt phẳng kim loại dẫn điện để phối hợp trở kháng 50 Ω. Khung nhôm có thể đóng vai trò này; tiếp xúc điện kém làm tăng sóng phản xạ và có thể gây hỏng tầng khuếch đại công suất.
4. **Tác động lên cảm biến và tải trọng:**
   - *Độ cứng và căn chỉnh:* Thấu kính camera và IMU cần một mặt phẳng tham chiếu ổn định. Nếu khung cong hoặc xoắn do thay đổi nhiệt độ, trục quang học có thể lệch và cảm biến đo sai tư thế.

---

### ❓ Câu Hỏi Củng Cố Kiến Thức (Doc 6.1)
1. **Ngoài chịu tải khi phóng, khung vệ tinh còn có vai trò nào?**
   - A. Tạo lực đẩy phản lực giúp vệ tinh giữ quỹ đạo
   - B. Tự động thu thập năng lượng mặt trời không cần quang điện
   - C. Cung cấp đường dẫn tản nhiệt ra không gian và mặt phẳng tiếp địa chung chống nhiễu
   - D. Tăng độ nhạy thu của anten vô tuyến lên gấp đôi

2. **Trọng tâm của CubeSat 1U cần đáp ứng yêu cầu nào?**
   - A. Trọng tâm phải nằm trong bán kính 2 cm tính từ tâm hình học khối 1U
   - B. Trọng tâm phải nằm lệch hẳn về một góc đáy
   - C. Toàn bộ trọng lượng phải dồn hết về thanh ray trượt
   - D. Khối lượng vệ tinh không được vượt quá 100 gram

---

---

## 📖 Doc 6.2: Vật liệu và xử lý bề mặt

### 1. Hợp kim nhôm Al 6061-T6 và Al 7075-T6
Vật liệu sử dụng cho khung CubeSat phải đáp ứng đồng thời 4 tiêu chí khắt khe: Tỷ số độ bền trên khối lượng cao, tính dẫn nhiệt tốt, khả năng gia công cắt gọt CNC chính xác và không có từ tính:
- **Nhôm Hợp kim Al 6061-T6:**
  - Thành phần hợp kim chính: Nhôm, Magie (1.0%) và Silic (0.6%).
  - Trạng thái nhiệt luyện `-T6`: Tôi dung dịch và hóa già nhân tạo.
  - Độ bền: Giới hạn chảy 276 MPa; giới hạn kéo đứt 310 MPa.
  - Đặc tính: Dễ gia công phay CNC, hàn được, chống ăn mòn xuất sắc trong môi trường biển, là vật liệu kinh điển chiếm hơn 80% khối lượng khung CubeSat.
- **Nhôm Hợp kim Al 7075-T6:**
  - Thành phần hợp kim chính: Nhôm và Kẽm (5.6%).
  - Độ bền: Giới hạn chảy 503 MPa; giới hạn kéo đứt 572 MPa.
  - Ứng dụng: Dành riêng cho 4 thanh ray dẫn hướng góc hoặc các chi tiết chịu lực cắt và tải trọng va đập lớn nhất.

### 2. Anodize Type III và lớp phủ Alodine
Khung nhôm CubeSat được xử lý bề mặt theo hai quy trình chọn lọc, theo tiêu chuẩn quân sự Hoa Kỳ:

![Quy trình xử lý bề mặt Anodize và Alodine](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/lab6_surface_treatment.png)

1. **Anodize Type III (MIL-A-8625):**
   - Áp dụng trên: **4 thanh ray dẫn hướng ở 4 góc** tiếp xúc trực tiếp với lòng ống phóng P-POD.
   - Nguyên lý: Điện phân trong dung dịch axit sulfuric ở nhiệt độ thấp (0°C), tạo ra lớp màng gốm nhôm oxit Al₂O₃ dày 25 - 50 µm ăn sâu vào bề mặt kim loại.
   - Đặc tính: Độ cứng 60–70 HRC, chống xước và cách điện, hạn chế nguy cơ hàn nguội giữa thanh ray và ống phóng.
2. **Lớp phủ Alodine (MIL-DTL-5541 Class 3):**
   - Áp dụng trên: **Toàn bộ lòng trong của khung và các bề mặt lắp ghép bo mạch**.
   - Nguyên lý: Nhúng trong dung dịch muối cromat tạo màng thụ động hóa cực mỏng (< 1 µm).
   - Đặc tính cốt lõi: Khác với Anodize là chất cách điện, **lớp phủ Alodine Class 3 vẫn duy trì tính dẫn điện tiếp xúc tuyệt hảo**. Cho phép bu lông và các cọc tiếp địa nối thông điện các tấm khung về mass chung của hệ thống với điện trở tiếp xúc < 0.1 Ω.

### 3. Tiêu chuẩn thoát khí ASTM E595
Trong môi trường chân không sâu (< 10⁻⁵ Torr) và nhiệt độ cao, các vật liệu polyme hữu cơ (keo dán, băng dính, lớp phủ dây điện) bị bốc hơi giải phóng các phân tử khí (hiện tượng Outgassing). Tiêu chuẩn **ASTM E595** của NASA/ESA quy định 2 chỉ số kiểm định nghiêm ngặt:
- **TML:** Không quá 1.0% sau 24 giờ ở 125°C trong buồng chân không.
- **CVCM:** Không quá 0.10% khi ngưng tụ ở 25°C, giúp hạn chế lớp bám trên thấu kính và pin mặt trời.

---

### ❓ Câu Hỏi Củng Cố Kiến Thức (Doc 6.2)
1. **Vì sao bốn thanh ray của CubeSat cần được xử lý bằng Anodize Type III?**
   - A. Để khung có màu sắc thẩm mỹ bắt mắt
   - B. Để giảm trọng lượng của vật liệu nhôm xuống
   - C. Để tăng tính dẫn điện giữa vệ tinh và tên lửa
   - D. Hạn chế hàn nguội và ma sát kẹt trong ống phóng

2. **Vật liệu hợp kim nhôm nào sau đây thường được ưu tiên lựa chọn để gia công khung cấu trúc vệ tinh nhỏ?**
   - A. Nhôm tạp chất tái chế thông thường
   - B. Hợp kim nhôm hàng không Al 6061-T6 hoặc Al 7075
   - C. Gang đúc xám công nghiệp
   - D. Thép carbon cường độ thấp

---

---

## 📖 Doc 6.3: PC/104, khóa ren và cân bằng trọng tâm

### 1. Ngăn xếp bo mạch PC/104
Bên trong lòng khối lập phương 1U, các tầng bo mạch điện tử (OBC, EPS, Cảm biến, COM) được xếp chồng lên nhau theo chuẩn kết cấu công nghiệp **PC/104**:
- **Kích thước Bo mạch Chuẩn:** 90.17 × 95.89 mm với 4 lỗ bắt bu lông ở 4 góc đối xứng.
- **Trụ cách tầng:** Dùng trụ lục giác bằng đồng hoặc nhôm, cao 15 mm.
- **Thanh ren:** Luồn bốn thanh M3 bằng thép không gỉ từ đáy lên nóc để cố định cụm bo và phân tán rung động.

#### 1.1. Các phương thức tích hợp cơ khí và điện của các bo mạch trên CubeSat

Tích hợp cơ khí xác định vị trí và cách cố định từng bo mạch vào khung. Tích hợp điện xác định đường cấp nguồn và truyền tín hiệu giữa các bo mạch. Mục 2.1.3.4 của báo cáo *17– SV – 2026 – VT1, NV.Hưng (1).docx* trình bày ba phương thức sau.

![Minh họa ba phương thức PC/104, Backplane và Point-to-Point](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/lab6_tich_hop_bo_mach.png)

*Hình bổ sung. Các phương thức tích hợp bo mạch CubeSat, trích Hình 2.12 của báo cáo Word (nguồn [18] trong báo cáo).*

| Phương thức | Tích hợp cơ khí | Tích hợp điện |
|---|---|---|
| **PC/104 (ngăn xếp)** | Các bo mạch xếp chồng, cách tầng bằng trụ đỡ và cố định qua lỗ lắp. | Đầu nối xuyên tầng mang nguồn và tín hiệu, giúp giảm dây rời. Các bo phải thống nhất vị trí đầu nối và sơ đồ chân. |
| **Backplane (bo mạch nền)** | Các bo chức năng cắm vào đầu nối trên một bo nền chung và được định vị, giữ chắc bằng cơ cấu của khung. | Bo nền phân phối nguồn và đi dây tín hiệu đến các đầu nối. Có thể tháo hoặc thay từng bo thuận tiện khi giao diện tương thích. Bo nền phải được thiết kế theo số mô-đun và giao diện cần dùng. |
| **Point-to-Point (nối trực tiếp)** | Các bo hoặc thiết bị được cố định ở vị trí phù hợp trong khung. Dây và đầu nối cần được giữ chắc để tránh kéo căng. | Từng cặp thiết bị nối với nhau bằng dây và đầu nối riêng. Cách này linh hoạt với các giao diện khác nhau, nhưng dây chiếm thêm không gian và khó quản lý hơn khi số thiết bị tăng. |

**Liên hệ với bộ kit:** Có thể xếp các bo bằng trụ ren và thanh M3, đồng thời nối riêng GNSS hoặc LoRa với OBC qua dây UART. Cùng một bộ kit có thể dùng ngăn xếp để cố định cơ khí và dùng Point-to-Point cho một số đường điện. Khi báo cáo, hãy ghi rõ cả cách giữ bo và cách truyền nguồn, tín hiệu.

### 2. Bu lông, keo khóa ren và bu lông thông hơi
- **Cấp bền Bu lông Inox A2-70:** Chế tạo bằng thép không gỉ austenit AISI 304, giới hạn bền kéo tối thiểu 700 MPa.
- **Keo Khóa Ren Chuyên dụng Không gian Loctite 222 (Tím / Low Strength):** Rung động tần số cao của tên lửa dễ làm nới lỏng các vòng ren cơ khí. Tất cả các mối ghép ren bắt buộc phải được tra keo khóa kỵ khí Loctite 222. Keo tự đông cứng khi không có không khí giữa các khe ren kim loại, khóa chặt bu lông không bị xoay lỏng nhưng vẫn cho phép kỹ sư tháo mở bằng dụng cụ cầm tay khi cần sửa chữa trong phòng lab.
- **Bu lông Thông Hơi (Drilled-core Vented Screws):**
  - Khi vặn bu lông vào lỗ ren kín đáy, không khí bị giữ lại trong lỗ.
  - Khi thử nghiệm trong buồng chân không nhiệt (TVAC), khí thoát chậm qua khe ren, gây rò rỉ ảo và làm sai lệch kết quả đo.
  - Bu lông thông hơi được khoan một lỗ rỗng siêu nhỏ xuyên suốt tâm dọc trục bu lông, cho phép toàn bộ không khí ở đáy lỗ ren thoát ra ngay lập tức khi buồng hút chân không.

![Thiết kế bu-lông thông hơi chống rò rỉ ảo](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/lab6_vented_screw.png)

### 3. Khối lượng và trọng tâm
- **Khối lượng:** Tổng khối lượng CubeSat 1U không được vượt quá 1.330 kg (hoặc 2.000 kg). Dự phòng ít nhất 15–20% cho dây dẫn, màng bọc và keo dán phát sinh khi lắp ráp.
- **Quy chuẩn Trọng tâm CoM Khắt khe:**
  - Theo tiêu chuẩn CalPoly, trọng tâm CubeSat 1U không được lệch quá **±20 mm** so với tâm hình học trên ba trục $X, Y, Z$:

$$|X_\text{cm}| \le 20\text{ mm}, \quad |Y_\text{cm}| \le 20\text{ mm}, \quad |Z_\text{cm}| \le 20\text{ mm}$$

  - Nếu trọng tâm bị lệch quá giới hạn, khi lò xo P-POD đẩy vào mặt đáy vệ tinh, lực đẩy không đi qua trọng tâm sẽ tạo ra một mô-men ngẫu lực (Tip-off Torque) cực lớn, khiến vệ tinh bị quay lộn vòng hỗn loạn với vận tốc góc hàng trăm độ trên giây ngay khi vừa rời ống phóng, gây tê liệt hệ thống ăng-ten và pin mặt trời.

---

## 📖 Doc 6.4: Hướng dẫn lắp ráp khung bộ kit 1.2U (Trình tự chuẩn CAD 3D HEPTA-SAT)

Tài liệu này tổng hợp đầy đủ quy trình xếp tầng 3 bo mạch và lắp ráp kết cấu cơ khí 1.2U của bộ kit PTIT CubeSat từ mô hình CAD 3D mới nhất theo trình tự 6 mặt: **`Bottom (-Z) → Top (+Z) → Front (+Y) → Rear (-Y) → Left (+X) → Right (-X)`**.

Tham khảo Video 6.2 về quy trình lắp ráp trước khi bắt đầu.

### 1. Danh mục Linh kiện & Bản vẽ Phân rã Hệ thống

- **03 tầng bo mạch:** `EPS_v1.2` (mạch tăng áp màu đen), `sensor1` và `extra_board_v1.1` (đã cắm đủ module chân vàng & đi dây `BAT`, `RDS`, `SOLAR`, `J2/J3` từ Lab 1–5).
- **Hệ trụ spacer đồng 5 tầng:** `28.45 mm` đực-cái (đáy–khay pin), `20.45 mm` **2 đầu cái** (khay pin–EPS), `19.0 mm` đực-cái (EPS–Sensor), `17.0 mm` đực-cái (Sensor–Extra), `31.57 mm` (Extra–Nắp trên). Quy tắc: đầu đực luôn hướng xuống mặt trên PCB; đầu cái nằm phía dưới PCB.
- **Khay pin (`battery`) & Pin Li-Po 1S (`+ Kapton`):** Là 2 thực thể tách rời; khay pin đặt giữa mặt đáy `bottom` và bo `EPS_v1.2`, dây pin đi gọn qua rãnh U cạnh `+Y` của khay.
- **Kết cấu cơ khí 1.2U:** `bottom`, `top`, `rear_nothing` (`+Y`), `front` (`-Y`), `left` (`+X`), `right_panel` (`-X`), `Solar Cell 110×80 mm`, ngàm giữ camera `hold_camera` (giấu kín bên trong `+Y`), chốt an toàn đỏ `RBF (Body)` (cắm từ ngoài vào) và bộ **36 vít 4 cạnh (bake Phillips `+`) màu vàng đồng**.

![Bản vẽ phân rã 10 chi tiết cơ khí và 3 tầng bo mạch 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_02_system_exploded_view.png)

### 2. Xếp chồng 3 Tầng Bo (Dùng lại Spacer Tầng 1 từ Lab 2)

1. Kiểm tra thẻ `MicroSD (P1)` đã cắm sẵn và công tắc `U4 = OFF`. Tầng `EPS_v1.2` đã được lắp cố định từ Lab 2 gồm `4 × Spacer đực-cái 19.0 mm` (mặt trên), `4 × Spacer 2 đầu cái 20.45 mm` (mặt dưới), `Khay pin + Pin Li-Po` (dây cắm `BAT` đi qua rãnh U `+Y`) và `4 × Spacer đực-cái 28.45 mm` phía dưới — **không lắp lặp lại bộ spacer `19.0 mm`**.
2. Xếp chồng lần lượt `EPS_v1.2 → sensor1` (đặt lên 4 spacer `19.0 mm` sẵn có, nâng đầu SMA cái hàn liền trên module LoRa ngang hàng lỗ `Ø15 mm` ở Mặt Sau `-Y`) → lắp `4 × Spacer đực-cái 17.0 mm` lên `sensor1` → ghép `extra_board_v1.1` và vặn `4 × Spacer 31.57 mm` đỉnh; xoay cổng `USB-C` & `U4/U8` hướng về Mặt Sau (`-Y`).

![Sơ đồ xếp chồng 3 tầng bo mạch và treo khay pin giữa đáy - EPS](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_13_board_stack_assembly.png)
![Bước 6.1 — Lắp đáy, khay pin trung tâm và xếp chồng 3 bo](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05a_bottom_battery.png)

### 3. Lắp ráp 6 Mặt Khung theo Trình tự (`Bottom → Top → Front → Rear → Left → Right`)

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

### 4. Kiểm tra & Nghiệm thu Tích hợp (AIT)

- Kiểm tra độ đồng phẳng của 4 thanh ray, ngàm Camera giấu kín trong `+Y`, chốt `RBF` cài/rút trơn tru từ bên ngoài, đủ **36 vít 4 cạnh vàng đồng** siết đều đối xứng và các giắc `BAT`, `SOLAR`, `RDS`, `J2 (GPS)`, `J3 (CAM)` khóa chặt trước khi rút chốt thử nghiệm.

![Bước 6.5 — Hoàn thiện vệ tinh PTIT CubeSat 1.2U](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/step_05e_final_12u_complete.png)
![Bốn góc nhìn hoàn thiện đa chiều và Bảng kiểm tra AIT](https://raw.githubusercontent.com/PTITCube/PTITCube-Figs/main/png/fig_16_final_integration_views.png)

---

## 💻 Báo cáo thực hành Lab 6

Chụp ảnh khung đã lắp hoàn chỉnh và nộp lên LMS.

### ❓ Câu Hỏi Đánh Giá Kỹ Năng Thực Hành (Lab 6)
1. **Trong quy trình lắp ráp các tầng bo mạch chuẩn PC/104 của kit vệ tinh, nguyên tắc siết ốc cơ học nào phải được tuân thủ?**
   - A. Siết đều đối xứng theo hình chữ X và kiểm soát lực siết vừa đủ
   - B. Siết chặt tối đa từng góc một trước khi sang góc khác
   - C. Dùng keo dán sắt cố định thay cho việc vặn ốc
   - D. Không cần sử dụng vòng đệm chống rung lắc

2. **Mục đích của việc kiểm tra thông mạch và đo điện trở cách điện giữa khung nhôm và các đường nguồn (3.3V, 5V, VBAT) trước khi cấp nguồn là gì?**
   - A. Kiểm tra độ bóng bề mặt của khung kim loại
   - B. Đo nhiệt độ hoạt động của các cọc đỡ cơ học
   - C. Phát hiện sớm sự cố chạm chập ngắn mạch gây cháy linh kiện khi bật nguồn
   - D. Xác định trọng lượng tổng thể của khung máy
