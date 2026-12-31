# Hệ thống sào phơi đồ thông minh (Smart Clothes Drying Rack)

Hệ thống IoT tự động thu/mở sào phơi theo thời tiết, đồng thời cho phép điều khiển bằng nút nhấn hoặc từ xa qua Blynk. **Arduino Uno R3** đọc cảm biến và điều khiển động cơ, **ESP32** kết nối Wi-Fi và trao đổi dữ liệu với Arduino qua UART.

> Đồ án cơ sở, lớp D22CQCI01-N, Khoa Viễn thông 2, Học viện Công nghệ Bưu chính Viễn thông cơ sở tại TP.HCM (06/2025).

<p align="center">
  <img src="docs/images/mo-hinh-1.jpg" alt="Mô hình hoàn thiện" width="62%">
  <img src="docs/images/mo-hinh-2.jpg" alt="Mô hình nhìn từ cạnh bên" width="30%">
</p>

🎬 [Video demo](https://drive.google.com/file/d/1l3RLmHmT0AAGDJWViwp1GbzQit6q_Qk5/view)

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Tính năng](#tính-năng)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Phần cứng](#phần-cứng)
- [Sơ đồ kết nối](#sơ-đồ-kết-nối)
- [Phần mềm](#phần-mềm)
- [Cài đặt](#cài-đặt)
- [Lưu ý về mã nguồn hiện tại](#lưu-ý-về-mã-nguồn-hiện-tại)
- [Hạn chế và hướng phát triển](#hạn-chế-và-hướng-phát-triển)
- [Nhóm thực hiện](#nhóm-thực-hiện)

## Giới thiệu

Phơi đồ ngoài trời phụ thuộc nhiều vào thời tiết: khi không có ai ở nhà, một cơn mưa bất chợt đủ làm ướt lại quần áo. Sào phơi điện trên thị trường thường đắt và chưa tích hợp cảm biến thời tiết, còn sào truyền thống hoàn toàn phải thao tác tay. Dự án hướng tới một mô hình chi phí thấp, tự thu đồ khi mưa và giám sát được từ xa.

## Tính năng

- **Chế độ tự động:** thu sào khi cảm biến mưa phát hiện nước (giá trị analog < 500), mở sào khi khô ráo.
- **Chế độ thủ công:** giữ nút để chạy động cơ, thả nút để dừng.
- **Điều khiển từ xa:** công tắc thu/mở trên Blynk.
- **Giám sát:** nhiệt độ, độ ẩm, mưa và ánh sáng được gửi lên Blynk.
- **Công tắc hành trình:** giới hạn hai đầu hành trình của sào.
- **LCD 16x2:** hiển thị menu chọn chế độ.

Nhiệt độ, độ ẩm và ánh sáng hiện chỉ dùng để giám sát; quyết định thu/mở dựa trên cảm biến mưa.

## Kiến trúc hệ thống

### Sơ đồ khối tổng quát

<p align="center"><img src="docs/images/so-do-khoi-tong-quat.png" alt="Sơ đồ khối tổng quát" width="60%"></p>

### Sơ đồ khối chi tiết

<p align="center"><img src="docs/images/so-do-khoi-chi-tiet.png" alt="Sơ đồ khối chi tiết" width="85%"></p>

| Khối | Thành phần | Nhiệm vụ |
|---|---|---|
| Cảm biến | Mưa, LDR, DHT11 | Thu thập dữ liệu môi trường |
| Xử lý trung tâm | Arduino Uno R3 | Ra quyết định điều khiển |
| Kết nối từ xa | ESP32 | Chuyển dữ liệu và lệnh giữa Arduino và Blynk |
| Chấp hành | L9110, động cơ giảm tốc, công tắc hành trình | Kéo/đẩy sào |
| Giao diện | LCD, 3 nút nhấn, Blynk | Hiển thị và điều khiển |

## Phần cứng

| # | Linh kiện | SL | Chi phí (VND) |
|---|---|---|---|
| 1 | ESP32-WROOM-32 | 1 | 102.000 |
| 2 | Arduino Uno R3 | 1 | 225.000 |
| 3 | Mạch PCB lớn | 2 | 20.000 |
| 4 | Mạch PCB nhỏ | 1 | 5.000 |
| 5 | Dây cắm 30 cm | 20 | 40.000 |
| 6 | Cảm biến nhiệt độ, độ ẩm DHT11 | 1 | 20.000 |
| 7 | Cảm biến mưa | 1 | 13.000 |
| 8 | Cảm biến ánh sáng (LDR) | 1 | 8.000 |
| 9 | Module công tắc hành trình | 2 | 23.000 |
| 10 | Động cơ giảm tốc | 1 | 30.000 |
| 11 | Bìa Fomex 30x60 | 4 | 60.000 |
| 12 | Bánh răng pulley | 1 | 22.000 |
| 13 | Dây curoa 50 cm | 1 | 30.000 |
| 14 | Mạch cấp nguồn 5V–12V | 1 | 18.000 |
| | **Tổng** | | **616.000** |

Theo báo cáo, bộ phận điều khiển còn có module driver L9110 và màn hình LCD I2C (không nằm trong bảng dự toán).

## Sơ đồ kết nối

<p align="center"><img src="docs/images/so-do-ket-noi.jpg" alt="Sơ đồ nối dây" width="100%"></p>

| Arduino Uno | Kết nối tới |
|---|---|
| A0 | Cảm biến mưa (analog) |
| A1 | Cảm biến ánh sáng (analog) |
| A4 / A5 | LCD SDA / SCL |
| D3 | Nút Menu |
| D5 | Nút A (chọn tự động / chạy `left()`) |
| D4 | Nút B (chọn thủ công / chạy `right()`) |
| D6 | DHT11 |
| D8 / D9 | L9110 A-1A / A-1B |
| D11 / D10 | Công tắc hành trình 1 / 2 |
| D12 (RX) | ESP32 GPIO17 (TX) |
| D13 (TX) | ESP32 GPIO16 (RX) |
| GND | GND chung cho mọi module |

> Arduino Uno dùng mức logic 5V, ESP32 dùng 3.3V: nên đặt mạch phân áp hoặc chuyển mức trên đường D13 → GPIO16.

## Phần mềm

### Cấu trúc thư mục

```
.
├── Arduino_Controller/main/
│   ├── main.ino               # setup(), loop(), chuyển chế độ
│   ├── control.h / .ino       # Điều khiển động cơ
│   ├── sensor.h / .cpp        # Đọc DHT11, mưa, ánh sáng
│   ├── remote.h / .cpp        # Xử lý lệnh từ ESP32
│   └── user_interface.h / .cpp  # LCD
├── ESP32_Connectivity/main/
│   ├── main.ino
│   ├── blynk_config.h / .cpp  # Wi-Fi và Blynk
│   ├── uart_com.h / .cpp      # UART với Arduino
│   └── sensor_parser.h / .cpp # Tách dữ liệu, gửi lên Blynk
├── docs/images/
└── flowchart.md               # Lưu đồ Mermaid chi tiết
```

### Giao tiếp

UART 9600 bps. Arduino gửi mỗi chu kỳ (khoảng 2 giây):

```
TEMP:30.00,HUMI:70.00,RAIN:900,LUX:450
```

| Virtual Pin Blynk | Dữ liệu |
|---|---|
| V0 | Nhiệt độ |
| V1 | Độ ẩm |
| V2 | Giá trị cảm biến mưa |
| V3 | Giá trị cảm biến ánh sáng |
| V4 | Lệnh điều khiển (`1` → `left()`, `0` → `right()`) |

<p align="center"><img src="docs/images/blynk-dashboard.png" alt="Giao diện Blynk" width="85%"></p>

### Sơ đồ trạng thái

Hai sơ đồ dưới đây mô tả thiết kế trong báo cáo.

| Tương tác người dùng | Chế độ tự động |
|---|---|
| <img src="docs/images/fsm-nguoi-dung.png" alt="FSM người dùng" width="380"> | <img src="docs/images/fsm-tu-dong.png" alt="FSM tự động" width="380"> |

### Lưu đồ chương trình chính

<p align="center"><img src="docs/images/luu-do-chuong-trinh-chinh.png" alt="Lưu đồ chương trình chính" width="60%"></p>

Lưu đồ của từng hàm xem tại [flowchart.md](flowchart.md).

## Cài đặt

1. Cài Arduino IDE, board package **ESP32** và các thư viện **DHT sensor library**, **LiquidCrystal I2C**, **Blynk**.
2. Tạo template trên Blynk với các Virtual Pin V0–V4.
3. Điền Template ID, Auth Token trong `blynk_config.h` và tên, mật khẩu Wi-Fi trong `blynk_config.cpp`.
4. Nạp `Arduino_Controller/main` vào Arduino Uno và `ESP32_Connectivity/main` vào ESP32 (xem mục lưu ý bên dưới trước khi biên dịch).
5. Trên thiết bị, ở màn hình menu nhấn **A** để vào chế độ tự động hoặc **B** để vào chế độ thủ công; nhấn **Menu** để quay lại.

## Lưu ý về mã nguồn hiện tại

Các điểm sau cần sửa để mã chạy đúng như thiết kế:

- `ESP32_Connectivity/main/main.ino` include `uart_comm.h`, trong khi tệp tên là `uart_com.h`.
- `sensor.cpp` khai báo `extern int rainSensor, lightSensor`, trong khi `main.ino` dùng `#define`, nên sẽ lỗi liên kết.
- ESP32 gửi lệnh bằng `println` (kèm `\r\n`) nhưng Arduino không `trim()`, nên lệnh `"1"`/`"0"` từ Blynk không khớp.
- Lệnh từ xa không tắt chế độ đang chạy; ở chế độ menu, động cơ không được kiểm tra công tắc hành trình.
- `delay(2000)` trong `loop()` khiến công tắc hành trình chỉ được kiểm tra khoảng 2 giây một lần.

## Hạn chế và hướng phát triển

**Hạn chế:** cảm biến giá rẻ dễ oxy hóa, bám bẩn hoặc báo mưa giả do sương; hệ thống phụ thuộc nguồn điện và Wi-Fi; khung mô hình chưa phù hợp để dùng lâu dài ngoài trời.

**Hướng phát triển:**
- Kết hợp dự báo thời tiết và gửi thông báo cho người dùng.
- Tích hợp nhà thông minh và trợ lý ảo.
- Ứng dụng di động riêng với giao diện tiếng Việt.
- Nguồn năng lượng mặt trời.
- Vỏ hộp chống nước (IP65), khung chống ăn mòn.

## Nhóm thực hiện

**Nhóm 2**, giảng viên hướng dẫn: Phạm Quốc Hợp

- Nguyễn Ngọc Hồng Ánh
- Phan Ngọc Ngân
- Võ Thị Kim Thoa

Liên hệ: nguyenAtm0902@gmail.com
