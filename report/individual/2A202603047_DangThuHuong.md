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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
