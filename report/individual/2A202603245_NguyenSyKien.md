# Báo cáo Day 14 — Nguyễn Sỹ Kiên — 2A202603245

- Mã học viên dùng với `--student`: `2A202603245`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ mức mặc định `0.1` lên khoảng `0.3–0.5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên tập A, chi phí gốc là `16.9` chủ yếu đến từ **box thừa quá nhiều** (`48` box phải xóa = `14.4` điểm, chiếm ~85% tổng chi phí), trong khi box sót chỉ có `2` (`2.0` điểm) và box cần sửa chỉ có `1` (`0.5` điểm). Quan sát ảnh 7 camera và BEV trong `png_A/`, box thừa tập trung dày ở bụi cây dải phân cách, hàng rào, nhà chờ trên `s03f24` (dự đoán 35 nhưng chỉ có 6 vật thật) và khu vực vỉa hè/cây cối trên `s02f17` (31 box, phải xóa 16), còn `s04f27` đường thoáng nên chỉ thừa 3 box. Do các bụi cây và vật cản cứng này vẫn có khá nhiều điểm LiDAR, tăng `min_points` ở mức nhỏ (`5–10`) khó lọc được nhiều; ngược lại, nâng `score_thr` sẽ loại trực tiếp nhóm dự đoán nhiễu có độ tin cậy thấp để kéo mạnh số box phải xóa, dù cần theo dõi đánh đổi nếu tăng quá cao làm rơi mất vật thật (mỗi box sót phạt `1.0`, nặng hơn xóa `0.3`).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 48 | 2 | 1 | 16.9 |
| `best_config.json` | 8 | 7 | 0 | 9.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (giữ nguyên `min_points = 0` và các tham số khác).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s02f17: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.9 (tốt nhất có thể 5.9)
    s03f24: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.2 (tốt nhất có thể 3.2)
    s04f27: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 0.3 (tốt nhất có thể 0.3)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Trên cả 3 lượt leave-one-out, cấu hình chọn trên 2 frame còn lại luôn là `score_thr=0.5, min_points=0` và đạt đúng bằng mức `oracle` trên từng frame bị giữ lại (`s02f17: 5.9`, `s03f24: 3.2`, `s04f27: 0.3`), đồng thời giảm chi phí ở cả 3 frame so với gốc (`7.3 → 5.9`, `8.7 → 3.2`, `0.9 → 0.3`). Dù 3 frame là cỡ mẫu nhỏ và ngưỡng `0.5` nằm ở biên trên của lưới quét (có rủi ro làm sót thêm vật thể trên các sequence mới ở tập B), đây vẫn là cấu hình ổn định nhất trong lưới đã thử nên tôi chọn `best_config.json` để pre-label tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603245/compare/s03f24.jpg)

- `scripts/pp_compare.py` báo giảm **44%** công sửa trên tập A (từ `16.9` xuống `9.4`; từng frame: `s02f17` `7.3 → 5.9`, `s03f24` `8.7 → 3.2`, `s04f27` `0.9 → 0.3`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Dự đoán ở mục 1 đúng.** Tham số giảm công sửa nhiều nhất đúng là `score_thr` (`0.1 → 0.5`), trong khi `min_points` (`0, 5, 10`) không tạo khác biệt tại `score_thr=0.5` (cả 3 mức đều cho chi phí `9.4`) và ở `score_thr=0.1` chỉ giảm từ `16.9` xuống `15.7`. Cụ thể, khi nâng `score_thr` lên `0.5`, số hộp thừa phải **xóa** giảm mạnh từ `48` xuống `8` (giảm `40 × 0.3 = 12.0` điểm, đặc biệt rõ trên ảnh `s03f24.jpg` khi hầu hết các hộp đỏ nhiễu quanh bụi cây/hàng rào biến mất) và số hộp cần **sửa** giảm từ `1` xuống `0` (giảm `0.5` điểm). Đúng như đánh đổi đã dự đoán, số hộp bị sót phải **thêm** tăng từ `2` lên `7` (tăng `5 × 1.0 = 5.0` điểm), nhưng mức tiết kiệm từ giảm xóa lớn hơn mức phạt tăng thêm nên tổng chi phí vẫn giảm ròng `7.5` điểm (`16.9 → 9.4`).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603245/frames_B.txt --config d14_2A202603245/best_config.json --gt d14_2A202603245/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 53 | 19 | 4 | 36.9 |

- Tổng 12 frame có `145` hộp tham chiếu (`Car: 122`, `Cyclist: 11`, `Pedestrian: 5`, `Truck: 5`, `Bus: 2`), pre-label `179` hộp (`Car: 153`, `Cyclist: 25`, `Pedestrian: 1`), khớp `126` hộp (`53` xóa = `15.9` điểm, `19` thêm = `19.0` điểm, `4` sửa = `2.0` điểm).
- Loại box tốn công sửa nhất ở tập B:
  - **Theo thao tác:** nhóm **vật thể bị sót phải vẽ thêm mới** (`19` hộp = `19.0` điểm, chiếm `51.5%` tổng chi phí) tốn công nhất, cao hơn nhóm xóa hộp thừa (`53` hộp = `15.9` điểm) và sửa hộp lệch (`4` hộp = `2.0` điểm).
  - **Theo lớp đối tượng:** xét tổng điểm đóng góp, **`Car`** lớn nhất (`35` xóa + `5` thêm + `1` sửa cùng lớp = `16.0` điểm, thêm `1` hộp `Car → Truck` = `0.5`) do mật độ áp đảo và vẫn còn nhiều hộp thừa ở lề đường; tiếp theo là **`Cyclist`** (`17` xóa + `3` thêm + `2` sửa = `9.1` điểm). Xét riêng nhóm **bị bỏ sót phải vẽ tay lại từ đầu** (`1.0` điểm/hộp), tốn công nhất là các lớp nhỏ và phương tiện cỡ lớn mà model KITTI không học trực tiếp: **`Pedestrian`** (sót `5/5` = `5.0` điểm), **`Truck`** (sót `4/5` + `1` nhầm lớp từ `Car` = `4.5` điểm) và **`Bus`** (sót `2/2` = `2.0` điểm), một phần cũng vì ngưỡng `score_thr=0.5` lọc mạnh hơn trên các sequence mới (`sequence_01`, `sequence_05`).

## 5. Giới hạn

- **Cỡ mẫu tune rất nhỏ (chỉ 3 frame tập A):** Dù leave-one-out khớp oracle trên cả 3 frame tập A, 3 frame từ 3 sequence không đại diện hết mật độ giao thông và bối cảnh ở 12 frame tập B (gồm cả `sequence_01` và `sequence_05` không xuất hiện ở tập A); ngưỡng `score_thr=0.5` nằm ở biên trên của lưới quét nên dễ overfit và có thể làm tăng số hộp bị sót (`thêm`, phạt `1.0`) trên tập B.
- **Khác biệt miền dữ liệu giữa KITTI và VF:** PointPillars được huấn luyện trên KITTI (LiDAR 64 tia, chỉ nhìn phía trước 90°, chỉ có 3 lớp `Car`, `Cyclist`, `Pedestrian`), nên khi chạy 4 lượt xoay trên VF vẫn dễ bỏ sót `Pedestrian`/`Cyclist` nhỏ hoặc ở xa, đồng thời không học trực tiếp `Truck`/`Bus` mà chỉ đổi lớp hậu xử lý theo kích thước.
- **Công thức chi phí chỉ là chỉ số xấp xỉ:** Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` trong bán kính `50 m` (và không phạt ngược đầu `180°` theo `yaw mod π`) là trọng số giả định để so sánh cấu hình, chưa phải thời gian hay công sức gán nhãn thực tế trên CVAT (không thể quy đổi thành "tiết kiệm X giờ công").

