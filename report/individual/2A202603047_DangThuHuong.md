# Báo cáo Day 14 — Đặng Thu Hương — 2A202603047

- Mã học viên dùng với `--student`: `2A202603047`
- `seed_tag` trong `frames_A.txt`: `ec8f09c091`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên khoảng 0.3–0.4. `min_points` sẽ ảnh hưởng ít.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Với cấu hình gốc, tập A có box thừa nhiều hơn box sót. s02f42 và s03f41 mỗi frame có 37 box, trong đó có 12 Cyclist. Phần lớn Cyclist này là box rác điểm thấp: 12/12 Cyclist ở s02f42 có score < 0.4. Số box có score < 0.4 là 23/37 (s02f42), 24/37 (s03f41) và 5/29 (s05f29). Xóa một box tốn 0.3, nên nâng `score_thr` sẽ bớt nhiều lần xóa. Rủi ro là ngưỡng quá cao sẽ làm mất Pedestrian/Cyclist thật (thêm một box tốn 1.0), nên tôi đoán ngưỡng tốt nhất nằm ở 0.3–0.4, không phải 0.5. `min_points` gần như không đổi gì vì chỉ có 0–1 box mỗi frame có dưới 5 điểm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 78 | 5 | 5 | 30.9 |
| `best_config.json` | 9 | 9 | 4 | 13.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5. `min_points` giữ 0 (0 và 5 cho cùng chi phí 13.7; tôi giữ giá trị mặc định).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```
  s02f42: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.4 (tốt nhất có thể 6.4)
  s03f41: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.8 (tốt nhất có thể 2.8)
  s05f29: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.5 (tốt nhất có thể 4.4)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Trên lưới đề cho, cấu hình ổn định: cả 3 lần bỏ một frame đều chọn lại `score_thr=0.5`, và chi phí trên frame bị bỏ ra bằng hoặc gần bằng mức tốt nhất có thể. Vì 0.5 nằm ở biên lưới, tôi thử thêm `score_thr=0.6/0.7/0.8` (không ghi đè `best_config.json`). Kết quả: 0.6 → 13.5 (xóa 5, thêm 10, sửa 4), 0.7 → 14.1, 0.8 → 15.5. Từ 0.6 trở lên, chi phí xóa giảm nhưng chi phí thêm (1.0/box) tăng, nên đường chi phí đã chạm đáy quanh 0.5–0.6. Với lưới mở rộng, leave-one-out chọn lúc 0.5 lúc 0.6, và 0.6 chỉ tốt hơn 0.2 điểm trên 3 frame. Tôi chọn 0.5 vì nó ổn định hơn và sót ít vật thật hơn.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603047/compare/s03f41.jpg)

- `scripts/pp_compare.py` báo giảm 56% công sửa trên tập A (30.9 → 13.7). Theo frame: s02f42 14.9 → 6.4, s03f41 10.8 → 2.8, s05f29 5.2 → 4.5.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng một phần. `score_thr` đúng là tham số quyết định: số box phải xóa giảm từ 78 xuống 9, còn `min_points` gần như không đổi chi phí (chênh ≤ 1.0 ở mọi mức `score_thr`). Ngưỡng tốt nhất (0.5) cao hơn khoảng 0.3–0.4 tôi đoán. Lý do: nhãn tham chiếu của tôi ít box hơn tôi nghĩ (8, 8, 19 box), nên box thừa nhiều hơn dự kiến, và cái giá phải trả là số box phải thêm chỉ tăng từ 5 lên 9. s05f29 giảm ít nhất (5.2 → 4.5) vì frame này vốn ít box rác (chỉ 5/29 box có score < 0.4).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 30 | 34 | 9 | 47.5 |

Trong phạm vi 50 m có 147 box nhãn và 143 box dự đoán; 113 box ghép được.

- Loại box tốn công sửa nhất ở tập B: box **phải thêm** (34 box × 1.0 = 34.0, chiếm khoảng 72% chi phí). So với dự đoán, nhãn tham chiếu nhiều hơn 7 Pedestrian (10 so với 3), có 4 Bus và 3 Truck mà model không bao giờ sinh ra (KITTI không có hai lớp này, và trong tập B không box Car nào đủ dài/cao để luật kích thước đổi lớp), và nhiều hơn 10 Car. Frame tốn nhất là s01f54 (thêm 9, chi phí 11.1). Box thừa (30 × 0.3 = 9.0) giờ chỉ là phần nhỏ của chi phí: `score_thr=0.5` đã chuyển vấn đề từ "thừa" sang "sót".

## 5. Giới hạn

- **Chỉ 3 frame để tune.** Cấu hình được chọn trên 3 frame A, còn tập B có chi phí theo frame dao động lớn (1.6 đến 11.1). Leave-one-out ổn định trên lưới đề cho, nhưng 3 frame chưa đủ để chắc chắn `score_thr=0.5` là tốt nhất cho cả bộ dữ liệu.
- **Model KITTI không có Truck/Bus và yếu với người.** Mọi Bus/Truck đều phải vẽ tay, và Pedestrian bị sót nhiều. Chỉ một ngưỡng `score_thr` chung cho mọi lớp nên khi lọc mạnh box rác thì cũng mất người thật; lẽ ra nên thử `thr_ped`/`thr_cyc` riêng.
- **Chi phí là công thức, chưa phải thời gian sửa thật.** Trọng số 0.3/1.0/0.5 là giả định: thêm một Bus dài hay một người thưa điểm tốn thời gian khác nhau, nhưng đều tính 1.0.
- **Nhãn tham chiếu do chính tôi sửa.** Nhãn tham chiếu không được người thứ hai kiểm, nên sai sót của tôi (ví dụ bỏ sót xe đỗ xa) làm lệch cả kết quả sweep lẫn số đo tập B.
