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
| Gốc (`score_thr=0.1, min_points=0`) | 85 | 3 | 7 | 32.0 |
| `best_config.json` (`score_thr=0.5, min_points=0`) | 15 | 11 | 6 | 18.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (giữ `min_points: 0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f42: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.6 (tốt nhất có thể 5.6)
    s02f40: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.8 (tốt nhất có thể 5.8)
    s03f59: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.1 (tốt nhất có thể 7.1)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  - Kết quả leave-one-out cho thấy cấu hình `{'score_thr': '0.5', 'min_points': '0'}` **rất ổn định trên cả 3 frame tập A**: khi chọn trên 2 frame bất kỳ và chấm trên frame còn lại, cấu hình này đều đạt mức chi phí thấp nhất có thể (oracle) trên từng frame (`s01f42`: `5.6/5.6`, `s02f40`: `5.8/5.8`, `s03f59`: `7.1/7.1`).
  - Trong bảng `sweep.csv`, ba cấu hình có `score_thr=0.5` với `min_points=0, 5, 10` đều cho cùng tổng chi phí `18.5` (`xóa 15, thêm 11, sửa 6`) vì tất cả các box dự đoán có `score >= 0.5` trong tập A đều chứa ít nhất 10 điểm LiDAR. Tôi chọn `best_config.json` (`score_thr=0.5, min_points=0`) vì nó cắt giảm được `70` box thừa cần xóa (từ `85` xuống `15`, giảm `21.0` điểm chi phí xóa) trong khi chỉ làm tăng thêm `8` box cần thêm tay (từ `3` lên `11`, tăng `8.0` điểm chi phí thêm), giúp tổng chi phí sửa trên tập A giảm ròng `13.5` điểm (`32.0 -> 18.5`).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603156/compare/s01f42.jpg)

- `scripts/pp_compare.py` báo giảm **42%** công sửa trên tập A (`32.0` xuống `18.5`, cụ thể: `s01f42` giảm từ `11.5` xuống `5.6`; `s02f40` giảm từ `9.0` xuống `5.8`; `s03f59` giảm từ `11.5` xuống `7.1`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  - **Đúng về xu hướng và tham số chủ đạo**: Đúng như dự đoán ở Mục 1, ở cấu hình gốc số lượng box thừa (màu đỏ trên ảnh BEV) quá lớn (`85` box cần xóa trên 3 frame, riêng chi phí xóa đã là `85 × 0.3 = 25.5` trên tổng `32.0`). Việc tăng `score_thr` là yếu tố quyết định giúp giảm số box cần xóa từ `85` xuống `38` (ở `score_thr=0.4`, chi phí `21.4`) và xuống `15` (ở `score_thr=0.5`, chi phí `18.5`).
  - **Điểm lệch nhẹ so với dự đoán**: Ở Mục 1 tôi dự đoán ngưỡng tối ưu nằm ở `score_thr = 0.3–0.4` kết hợp `min_points = 5–10`. Thực tế sweep cho thấy ở `score_thr=0.3`, việc tăng `min_points` từ `0` lên `10` có giúp giảm số box xóa từ `62` xuống `59` (chi phí giảm từ `25.1` xuống `24.2`), nhưng khi nâng tiếp `score_thr` lên `0.5`, số box rác trên hàng cây/vỉa hè giảm thêm tới `23` box (từ `38` xuống `15` box xóa, tiết kiệm `6.9` điểm) trong khi số box thật bị lọc mất chỉ tăng thêm `4` box (từ `7` lên `11` box thêm, tốn thêm `4.0` điểm) và số box cần sửa giữ nguyên ở mức `6` (giảm từ `7` xuống `6`). Ngoài ra, tại `score_thr=0.5`, các box còn lại đều có mật độ điểm cao (`>= 10` điểm) nên `min_points` (`0, 5, 10`) không còn tạo ra khác biệt.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603156/frames_B.txt --config d14_2A202603156/best_config.json --gt d14_2A202603156/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 58 | 14 | 13 | 37.9 |

- Loại box tốn công sửa nhất ở tập B:
  - **Xét theo tổng điểm trong công thức chi phí**:
    1. **Box thừa cần xóa (`58` box → `58 × 0.3 = 17.4` điểm chi phí)**: Dù đã nâng `score_thr=0.5`, mô hình vẫn bắt nhầm nhiều cụm điểm rải rác trên dải phân cách cây xanh, hàng rào và tường công trình ở hai bên đường thành `Car` hoặc `Cyclist` (như ở `s02f34` xóa 9 box, `s03f33` xóa 8 box, `s05f35` xóa 8 box, `s05f00` xóa 7 box).
    2. **Box bị sót cần thêm mới bằng tay (`14` box → `14 × 1.0 = 14.0` điểm chi phí)**: Tốn nhiều thời gian thao tác nhất trên mỗi box khi vẽ mới bằng `Shape` trên CVAT. Gồm hai nhóm chính: (a) các phương tiện cỡ lớn mà mô hình KITTI không có lớp như **xe buýt (`Bus`)** ở `s02f01` (ngay sát làn trái, hơn 12.000 điểm LiDAR), `s03f33`, `s03f53` và **xe tải nặng/xe ben (`Truck`)** ở `s04f38`, `s05f18`; (b) các vật thể thật trên mặt đường có `score` trong khoảng `0.30–0.48` bị ngưỡng `score_thr=0.5` lọc mất (như xe con ở `s02f01`, `s02f34`, `s03f02`, `s03f53` và người đi bộ/xe hai bánh ở `s02f18`, `s04f22`, `s04f38`).
    3. **Box khớp vị trí nhưng cần sửa lớp/kích thước (`13` box → `13 × 0.5 = 6.5` điểm chi phí)**: Điển hình là chiếc xe tải hạng nặng màu xanh ở `s05f00` bị model dự đoán nhầm thành `Car` chỉ bao phần cabin (phải đổi lớp sang `Truck` và kéo dài chiều dài hộp lên `8.3 m`), cùng các xe cứu thương/MPV/SUV lớn ở `s03f02`, `s04f06`, `s02f18` bị model dự đoán hộp ngắn hoặc thấp hơn thực tế quá `0.2 m`.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Tập tune (Tập A) chỉ gồm 3 frame**: Kích thước mẫu rất nhỏ khiến việc chọn ngưỡng `score_thr=0.5` tuy tối ưu trên 3 frame tập A (nơi có nhiều bụi cây/hàng rào sinh false positives điểm cao) nhưng khi áp dụng sang 12 frame tập B lại làm lọc mất một số xe con và người đi xe máy thật có `score` ở mức trung bình (`0.30–0.48`), buộc người gán nhãn phải vẽ thêm (`14` box thêm mới trên tập B).
  2. **Sự lệch miền (Domain Gap) giữa mô hình KITTI và dữ liệu VinFast (VF)**: Mô hình PointPillars pre-trained trên KITTI chỉ được học 3 lớp (`Car`, `Pedestrian`, `Cyclist`) trên góc nhìn phía trước. Khi chạy 4 lượt xoay 90° trên LiDAR 360° của VF, mô hình hoàn toàn bỏ sót hoặc đoán nhầm các xe cỡ lớn (`Bus` ở `s03f59`, `s02f01`, `s03f33`, `s03f53`; `Truck` ở `s04f38`, `s05f00`, `s05f18`), đồng thời dễ nhầm các dải cây xanh/rào chắn hai bên đường thành `Car` và `Cyclist`.
  3. **Công thức chi phí sửa (`0.3·xóa + 1.0·thêm + 0.5·sửa`) chỉ là chỉ số quy đổi tuyến tính**: Chỉ số này chỉ xét trong bán kính 50 m và không phải là số giờ hay số giây sửa nhãn thực tế. Trong thực tế thao tác trên CVAT 3D, việc xóa một box thừa trên hàng cây chỉ mất 1 phím `Del`, trong khi căn chỉnh một hộp `Bus`/`Truck` mới hoặc sửa một xe bị che khuất/thưa điểm ở xa trên cả 3 khung nhìn (`Top`, `Side`, `Front`) và đối chiếu 7 camera tốn thời gian hơn gấp nhiều lần so với tỷ lệ `0.3 : 0.5 : 1.0`.
