# Báo cáo Day 14 — Vũ Thị Nhung — 2A202603156

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603156`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ mặc định `0.1` lên khoảng `0.3` – `0.4`), kết hợp với `min_points` (tăng từ `0` lên `5` hoặc `10`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát ảnh BEV và 7 góc camera của 3 frame tập A (`s01f42` có 42 box, `s02f40` có 34 box, `s03f59` có 41 box — tổng cộng 117 box dự đoán), số lượng **box thừa (False Positives) áp đảo hoàn toàn** so với số vật thể thật trên đường:
  - Ở `s01f42`, mô hình sinh tới 27 box `Cyclist` (màu xanh lá) dọc theo hàng cây, bụi cỏ và vỉa hè bên phải (`cam07`, `cam08`) trong khi thực tế chỉ có 1–2 người đi xe đạp.
  - Ở `s02f40` và `s03f59`, hàng chục box `Car` (đỏ) và `Cyclist` (xanh lá) bị bắt nhầm vào hàng rào phân cách, gốc cây và bụi cây hai bên lề đường (nhiều box ở xa hoặc chỉ chứa vài điểm LiDAR rải rác). Ngược lại, số box bị sót hoặc nhầm lớp (như chiếc `Bus` phía sau ở `s03f59` trong `cam05`/`cam09`) chỉ chiếm số ít.
  - Mặc dù công thức chi phí phạt xóa box thừa (`0.3`/box) thấp hơn thêm box sót (`1.0`/box), nhưng do lượng box thừa ở ngưỡng `score_thr=0.1` quá lớn (ước tính 70–80 box rác trên 3 frame), tổng chi phí xóa đang chiếm tỷ trọng lớn nhất. Việc tăng `score_thr` lên `0.3`–`0.4` và `min_points` lên `5`–`10` sẽ cắt bỏ hầu hết các box nhiễu trên bụi cây/hàng rào mà vẫn giữ được các xe thật có mật độ điểm LiDAR dày.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603156/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603156/frames_B.txt --config d14_2A202603156/best_config.json --gt d14_2A202603156/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Tập tune (Tập A) chỉ có 3 frame**: Kích thước mẫu quá nhỏ nên cấu hình tìm được từ grid search (`best_config.json`) rất dễ bị overfit vào đặc thù của 3 frame này (như mật độ phương tiện, khoảng cách) và chưa chắc tối ưu trên toàn bộ tập B (12 frame), thể hiện qua kiểm chứng leave-one-out.
  2. **Sự lệch miền (Domain Gap) giữa KITTI và dữ liệu VinFast (VF)**: Mô hình PointPillars gốc được huấn luyện trên tập KITTI (LiDAR 64 tia, góc nhìn phía trước, chỉ gồm 3 lớp Car/Pedestrian/Cyclist). Khi chạy trên dữ liệu VF (phủ 360° qua 4 lượt xoay), mô hình bỏ sót rất nhiều Pedestrian/Cyclist (do thưa điểm và khác phân phối phản xạ) và hoàn toàn không nhận diện trực tiếp được lớp `Truck` hay `Bus` (phải dựa vào luật hậu xử lý kích thước `truck_l_min`, `bus_l_min` từ lớp Car nên vẫn dễ nhầm lớp hoặc sai kích thước).
  3. **Hàm chi phí sửa chỉ là ước lượng tuyến tính đơn giản**: Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ tính trong bán kính 50m và coi mọi thao tác cùng loại có chi phí như nhau, chưa phản ánh chính xác thời gian thao tác thực tế của người gán nhãn trên giao diện 3D CVAT (ví dụ: chỉnh một chiếc xe bị khuất hoặc căn hướng yaw trong đám mây điểm thưa tốn nhiều thời gian hơn nhiều so với trường hợp điểm dày).
