# Báo cáo Day 14 — Trần Đức Hòa — 2A202603181

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603181`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ `0.1` lên khoảng `0.3` – `0.4`) và `min_points` (tăng từ `0` lên `5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát ảnh BEV của 3 frame tập A ở cấu hình mặc định (`score_thr=0.1`, `min_points=0`), mô hình sinh ra rất nhiều box dự đoán thừa (False Positives) nằm rải rác trên dải phân cách, vỉa hè, cây cối hoặc những cụm điểm LiDAR quá thưa không phải phương tiện. Mặc dù chi phí xóa mỗi box thừa thấp hơn thêm mới (`0.3` so với `1.0`), nhưng số lượng box thừa áp đảo khiến tổng công xóa rất lớn. Do đó, nâng `score_thr` lên `0.3–0.4` kết hợp `min_points=5` sẽ loại bỏ phần lớn dự đoán nhiễu có độ tin cậy thấp hoặc ít điểm LiDAR mà ít làm mất các xe rõ nét ở cự ly gần/trung bình.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 53 | 11 | 7 | 30.40 |
| `best_config.json` | 10 | 18 | 3 | 22.50 |

- Tham số đã đổi trong `best_config.json`: `score_thr` thay đổi từ `0.1` lên `0.5` (giữ nguyên `min_points = 0`, vì ở ngưỡng `score_thr = 0.5` các giá trị `min_points = 0, 5, 10` cho kết quả giống hệt nhau).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 11.3 (tốt nhất có thể 11.3)
    s02f21: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.9 (tốt nhất có thể 2.9)
    s05f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.3 (tốt nhất có thể 8.3)

## 3. Trước/sau (bước 8)

![So sánh trước và sau tune](../../d14_181/compare/s01f44.jpg)

- **Ảnh minh họa (`s01f44.jpg`):**
  - Trước tune (`score_thr=0.1, min_points=0`): Xóa `25`, Thêm `4`, Sửa `4` → Chi phí **`13.5`**.
  - Sau tune (`score_thr=0.5, min_points=0`): Xóa `6`, Thêm `9`, Sửa `1` → Chi phí **`11.3`** (giảm `2.2` điểm; trên cả 3 frame tập A giảm từ `30.4` xuống `22.5`).
- **Giải thích vì sao kết quả khớp hoặc lệch dự đoán ở bước 5b:**
  - **Điểm khớp dự đoán:** Đúng như dự đoán trước sweep, việc tăng `score_thr` là yếu tố quyết định giảm công sửa nhiều nhất nhờ loại bỏ hàng loạt dự đoán giả (màu đỏ) nằm dọc hai bên vỉa hè, hàng cây và box nhận nhầm chính xe gắn LiDAR ở tâm frame (`xóa` giảm từ `25` xuống `6` trên `s01f44` và từ `53` xuống `10` trên toàn tập A). Đồng thời, các box điểm thấp bị lệch góc/kích thước (màu vàng) cũng giảm từ `4` xuống `1`.
  - **Điểm lệch dự đoán:**
    1. Ngưỡng `score_thr` tối ưu thực tế đạt `0.5`, cao hơn mức dự đoán ban đầu (`0.3–0.4`), vì các cụm điểm nhiễu từ cây cối và kết cấu ven đường trên dữ liệu VF vẫn có điểm tin cậy vượt qua mức `0.4`.
    2. Tham số `min_points` không tạo ra tác động bổ sung nào khi `score_thr=0.5` (`min_points=0, 5, 10` cho kết quả giống hệt nhau), bởi mọi box vượt qua ngưỡng tin cậy `0.5` đều đã chứa đủ nhiều điểm LiDAR.
    3. Do nâng ngưỡng lên `0.5`, số box thật bị lọc sót (màu xanh dương) tăng thêm `5` box trên `s01f44` (`4 → 9`) đối với các xe ở cự ly xa hoặc bị che khuất một phần, nhưng mức tăng này vẫn nhỏ hơn nhiều so với lợi ích từ việc cắt giảm `19` box thừa.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 40 | 30 | 9 | 46.5 |

- Loại box tốn công sửa nhất ở tập B: **Box bị bỏ sót phải thêm mới (`Thêm = 30`, chiếm `30.0 / 46.5 = 64.5%` tổng chi phí)** vì mỗi box thêm mới có trọng số cao nhất (`1.0` điểm/box). Các box phải thêm chủ yếu là các phương tiện ở khoảng cách xa (mật độ tia LiDAR thưa), xe bị che khuất một phần nên điểm tin cậy thấp hơn ngưỡng `score_thr = 0.5`, cùng các đối tượng nhỏ/đặc thù của giao thông Việt Nam (`Cyclist`, `Pedestrian`) hoặc xe cỡ lớn (`Truck`/`Bus`) mà mô hình pre-trained trên KITTI dễ bỏ sót. Bên cạnh đó, nhóm box thừa (`Xóa = 40`, tốn `12.0` điểm) chủ yếu xuất hiện ở các cụm điểm dải phân cách, tường rào hoặc góc phản xạ cao ven đường.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
1. **Tập tune nhỏ (chỉ 3 frame) và lưới tham số hẹp:** Việc tìm cấu hình tối ưu trên 3 frame tập A với lưới tìm kiếm rời rạc (`score_thr` tối đa `0.5`, `min_points` chỉ thử `0, 5, 10`) chưa đại diện hết mọi mật độ giao thông và dễ bỏ qua vùng tham số tốt hơn (ví dụ `score_thr = 0.45` hoặc `0.55`, hoặc điều chỉnh ngưỡng riêng từng lớp `thr_car`/`thr_cyc`/`thr_ped`).
  2. **Lệch miền dữ liệu và thiếu lớp đối tượng (Domain shift từ KITTI sang VF):** Mô hình PointPillars huấn luyện trên bộ dữ liệu KITTI (LiDAR 64 tia, chỉ góc nhìn 90° phía trước, chỉ có 3 lớp `Car`, `Pedestrian`, `Cyclist`). Khi chạy trên LiDAR 360° của VF tại Việt Nam, mô hình bỏ sót nhiều người đi bộ/xe đạp ở xa hoặc bị che khuất (`Thêm = 30` ở tập B) và không có lớp `Truck`/`Bus` gốc (phải suy luận gián tiếp qua luật kích thước từ box `Car`, dễ gây sai lớp hoặc lệch kích thước).
  3. **Hàm chi phí mới là ước lượng tuyến tính, chưa phản ánh thời gian thao tác thực tế:** Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` gán trọng số cố định cho từng loại thao tác và chỉ xét các hộp trong bán kính `50 m` với ngưỡng `BEV IoU ≥ 0.3`. Trong thực tế trên CVAT, việc vẽ mới một cuboid 3D bị che khuất và căn chỉnh chuẩn 7 góc nhìn camera tốn nhiều thời gian hơn gấp nhiều lần so với bấm xóa một box thừa, nên mức giảm chi phí trên công thức không đồng nghĩa với tỷ lệ giảm thời gian làm việc thực tế tương ứng.
