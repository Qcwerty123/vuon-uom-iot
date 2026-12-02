# Nhật ký lắp đặt

Điền trong lúc lắp (nguồn: `docs/huong-dan-lap-dat-phan-cung.md` Phụ lục 2). Firmware Node 1 cần các số hiệu chuẩn ở đây.

| Mục | Giá trị | Ngày |
|---|---|---|
| Điện áp ra củ sạc 5V/3A | 5,04 V khi chưa mắc tải | |
| Điện áp ra củ sạc 5V/2A | 5,02 V khi chưa mắc tải | |
| Chip USB của ESP32 (CP210x / CH340) | CP2102 (họ CP210x) | |
| Jumper hàng V của đế | Jumper ở 3V3, điện áp V–GND 3,30 V | |
| Địa chỉ I2C của OLED (SH1106) | `0x3C` | |
| Địa chỉ BH1750 | `0x23` trong kịch bản cảm biến hoạt động bình thường | |
| Cảm biến đất (loại điện trở) cấp qua GPIO32: đèn module sáng rõ khi đo? | Cả hai đèn sáng trong khoảng GPIO32 cấp nguồn, tắt giữa hai lần đo | |
| Đất 1: DRY / WET | DRY **3160**, WET **1310** (ADC) | |
| Đất 2: DRY / WET | DRY **3200**, WET **1300** (ADC) | |
| Thứ tự chân keypad P1…P7 | P1–P7 lần lượt là R1, R2, R3, R4, C1, C2, C3 | |
| Chế độ kích relay | Kênh 1–3 cùng đặt jumper ở H | |
| Điện áp cầu chia ECHO | 3,32 V tại điểm giữa khi ECHO ở mức cao | |
| HC-SR04 tại 20 cm thước | 20,2 cm (lệch +0,2 cm so với thước) | |
| `TANK_EMPTY_CM` / `TANK_FULL_CM` | Cạn **24,8 cm**, đầy **5,2 cm** | |
| Lưu lượng bơm | **160 mL trong 10 s**, tương đương **0,96 L/phút** | |
| Điện áp +5 V khi bơm + quạt + đèn cùng chạy | 4,86 V tại domino khi ba tải cùng chạy | |
| Đèn: công suất ghi trên nhãn | Đèn LED ghi 5 V / 3 W | |
| ΔE_LED (`lamp_self_lux`) = lux đèn bật − lux đèn tắt, phòng tối | Tắt **8 lux**, bật **305 lux** tại cùng vị trí. ΔE_LED = **297 lux** | |
| Quạt dùng | Quạt DC 5 V | |
| Node 2: độ phân giải ổn định | VGA **800 × 600** trong kịch bản chụp và gửi 10 ảnh liên tiếp | |
| Node 2: có brownout không | **0 lần brownout trong 10 lần chụp và gửi ảnh** ở cấu hình trên | |

