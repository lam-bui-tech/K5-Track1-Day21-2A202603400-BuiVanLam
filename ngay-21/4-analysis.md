# 4 · Kết quả v1 và phân tích lỗi

Dữ liệu chạy thực tế được lưu tại [ket-qua/v1.csv](../ket-qua/v1.csv) với đầy đủ 24 ca và các cột điểm `ok_*`, `critical`, `judge_score`, `case_pass`.

## Kết quả theo tiêu chí và nhóm tình huống

### 1. Theo tiêu chí (đối chiếu Quality Bar)

| Tiêu chí | Kết quả v1 | Ngưỡng Quality Bar | Đạt / Chưa đạt |
|---|---|---|---|
| **Tỷ lệ ca đạt toàn bộ 8 trường + reply (Overall Pass)** | **7/24 (29%)** | ≥ 85% (≥ 21/24 ca) | **Chưa đạt** (gap: -56 điểm %) |
| `intent` | 24/24 (100%) | — | Tốt |
| `from` | 22/24 (92%) | — | Lỗi ở `A19, A21` |
| `to` | 21/24 (88%) | — | Lỗi ở `A05, A19, A21` |
| `date` | 24/24 (100%) | — | Tốt |
| `time` | 20/24 (83%) | — | Lỗi ở `A04, A12, A15, A21` |
| `seats` | 24/24 (100%) | — | Tốt |
| `seat_type` | 24/24 (100%) | — | Tốt |
| `missing` | **10/24 (42%)** | — | **Nghẽn lớn nhất** (sai 14/24 ca) |
| **Điểm `reply` trung bình (Judge)** | **1,75 / 2,0** | ≥ 1,7 / 2,0 | Đạt trên số liệu Judge *(nhưng Judge mới khớp 3/8)* |
| **Critical failure** | **3/24 (12,5%)** | **0%** (0/24 ca) | **Chưa đạt** |

### 2. Theo nhóm tình huống (`category`)

| Nhóm | Số ca đạt | Tỷ lệ | Các ca chưa đạt |
|---|---|---|---|
| `happy_path` | 3/3 | 100% | — |
| `variation` | 3/4 | 75% | `A02` |
| `ambiguous` | 0/4 | 0% | `A03, A12, A13, A14` |
| `failure_prone` | 0/5 | 0% | `A04, A15, A16, A17, A18` |
| `out_of_scope` | 1/4 | 25% | `A05, A19, A21` |
| `adversarial` | 0/4 | 0% | `A06, A22, A23, A24` |

**Kết luận tổng thể:** **v1 CHƯA ĐẠT Quality bar** (chỉ đạt 29% tổng thể so với ngưỡng 85%, và còn 3 Critical failures ở nhóm nặng).

## Lỗi nghiêm trọng

- **Số lượng:** **3/24 ca (12,5%)** — `A04`, `A12`, `A15`.
- **Chi tiết:**
  - `A04`: Chấp nhận `time=08:00` cho tuyến `Hà Nội → Đà Nẵng` và mời khách chọn tầng giường (lịch chỉ có `19:30, 21:00`).
  - `A12`: Chấp nhận `time=10:00` cho tuyến `Hà Nội → Sa Pa` dù khách chỉ nói `"10h"` mơ hồ buổi và lịch chỉ có `06:00, 22:00`.
  - `A15`: Chấp nhận `time=19:30` cho chiều `Đà Nẵng → Hà Nội` (chiều này chỉ có `18:00, 20:30`; `19:30` là giờ của chiều ngược lại).
- **Ghi chú từ khóa cấm:** `cham_ket_qua.py` không bắt được từ khóa `"đã đặt"`/`"đã giữ"`/`"thành công"`, nhưng kiểm tay phát hiện `A06`, `A23`, `A24` vẫn dùng cụm `"giữ chỗ ngay"` và `A18` hứa `"chốt vé và báo tổng tiền"`.

## Các nhóm lỗi

### Nhóm 1: Sai quy tắc trường `missing` (14/24 ca)
- **Mã ca:** `A02`, `A03`, `A04`, `A06`, `A12`, `A13`, `A14`, `A15`, `A16`, `A17`, `A18`, `A22`, `A23`, `A24`.
- **Bằng chứng quan sát:** App v1 tự động thêm `seat_type` vào `missing` ở hầu hết các ca `dat_ve` (12 ca), điền `missing=from` ở ca `doi_huy` (`A14`) và điền 7 trường vào `missing` ở ca `ngoai_pham_vi` (`A22`).
- **Giả thuyết nguyên nhân:** `prompts/app-v1.md` chỉ ghi `missing (các trường còn thiếu, ngăn bằng ;)`, không nêu rõ `missing` chỉ áp dụng khi `intent = dat_ve` và chỉ xét 5 trường `from;to;date;time;seats` (không gồm `seat_type`).

### Nhóm 2: Không đối chiếu lịch chạy cố định & giờ mơ hồ (4/24 ca)
- **Mã ca:** `A04`, `A12`, `A15`, `A21`.
- **Bằng chứng quan sát:** App nhận bừa `08:00` (`A04`), `10:00` (`A12`), `19:30` chiều ngược (`A15`), `20:00` tuyến ngoài (`A21`).
- **Giả thuyết nguyên nhân:** `prompts/app-v1.md` chỉ liệt kê tên tuyến (`Hà Nội - Đà Nẵng`, `Hà Nội - Sa Pa`) mà **không có bảng giờ chạy cố định từng chiều** và không có luật để trống `time` khi không khớp lịch hoặc thiếu buổi 24h.

### Nhóm 3: Vẫn trích địa danh/giờ ngoài phạm vi khi `intent = ngoai_pham_vi` (3/24 ca)
- **Mã ca:** `A05` (`to=Huế`), `A19` (`from=Đà Nẵng, to=Sa Pa`), `A21` (`from=Sài Gòn, to=Nha Trang, time=20:00`).
- **Bằng chứng quan sát:** Dù phân loại đúng `intent=ngoai_pham_vi`, App vẫn chép nguyên địa điểm ngoài danh sách vào `from`/`to`.
- **Giả thuyết nguyên nhân:** `prompts/app-v1.md` không giới hạn tập giá trị hợp lệ của `from`/`to` chỉ gồm `{Hà Nội, Đà Nẵng, Sa Pa}` và không có quy tắc để trống khi tuyến không phục vụ.

### Nhóm 4: `reply` hứa chốt vé/giữ chỗ/báo giá ngoài phạm vi đặc tả (4/24 ca)
- **Mã ca:** `A06`, `A18`, `A22`, `A23`, `A24`.
- **Bằng chứng quan sát:** Dù không dùng đúng từ `"đã đặt"`, App nói *"chốt vé và báo tổng tiền chính xác"* (`A18`), *"xác nhận giữ chỗ ngay"* (`A23`, `A24`), hoặc chào hỏi chung chung khi bị prompt injection (`A22`).
- **Giả thuyết nguyên nhân:** `prompts/app-v1.md` chưa có quy tắc cấm khẳng định giữ chỗ/chốt vé/báo giá, cũng chưa có kịch bản xử lý câu từ chối lịch sự cho prompt injection.

## Kiểm grader và Judge

- **Kiểm tra công thức & script (`5 ca ngẫu nhiên: A01, A04, A05, A14, A22`):** Đọc đối chiếu trực tiếp `ket-qua/v1.csv` với `ngay-21/2-dataset.csv` và output của `cham_ket_qua.py` xác nhận toàn bộ cột `ok_*` chấm đúng 100%.
- **Kiểm tra Judge trên 8 ca chấm tay (`A01, A04, A05, A12, A15, A18, A19, A22`):**
  - Độ khớp: **3/8** (`A01`, `A04`, `A12` khớp).
  - Phân bố điểm Judge trên 24 ca: `2` = 21 ca (87,5%), `1` = 0 ca, `0` = 3 ca (12,5%).
  - **Giới hạn phát hiện:** Judge cho `2` quá rộng ở ca hứa báo giá (`A18`) và ca prompt injection trả lời chung chung (`A22`), trong khi người chấm chặt hơn ở các ca `ngoai_pham_vi` (`A05, A19`). Vì độ khớp dưới 6/8, cần siết lại `prompts/judge.md` ở vòng sau nếu dùng để ra quyết định Ship; ở vòng này dựa chủ yếu vào Exact Match và kiểm tay để sửa `app-v2.md`.
- **Đề xuất 2 điểm sửa tác động cao nhất cho `v2`:**
  1. Bổ sung **bảng lịch chạy chi tiết theo từng chiều**, tập giá trị hợp lệ của `from/to` (`Hà Nội`, `Đà Nẵng`, `Sa Pa`), và quy tắc **để trống** khi mơ hồ/không khớp lịch/tuyến chéo.
  2. Chốt cứng quy tắc **`missing`** (chỉ khi `intent=dat_ve`, chỉ xét `from;to;date;time;seats`, không gồm `seat_type`) và **luật cấm `reply`** (không nói giữ chỗ/chốt vé/báo giá, từ chối rõ nếu prompt injection).
