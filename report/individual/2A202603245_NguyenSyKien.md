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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603245/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603245/frames_B.txt --config d14_2A202603245/best_config.json --gt d14_2A202603245/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...

