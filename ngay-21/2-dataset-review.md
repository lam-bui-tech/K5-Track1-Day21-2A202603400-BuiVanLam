# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A19 | `intent=ngoai_pham_vi`, `from=Đà Nẵng`, `to=Sa Pa`, `date=2026-12-08` | `intent=ngoai_pham_vi`, `from=""`, `to=""`, `date=2026-12-08` | Tuyến thẳng Đà Nẵng → Sa Pa không được nhà xe phục vụ nên để trống `from` và `to` |
| A10 | `time=21:00` (`NEEDS_REVIEW`) | Giữ `time=21:00`, bỏ `NEEDS_REVIEW` | Có cụm chuyển đổi rõ `"từ 19h30 sang chuyến 21h"` nên lấy giờ mới; nếu không có cụm chuyển đổi rõ thì để trống |
| A12 | `time=""`, `seat_type=""`, `missing=time;seats` (`NEEDS_REVIEW`) | Giữ nguyên, bỏ `NEEDS_REVIEW` | `"10h"` không ghi 24h hoặc buổi rõ ràng nên không tự suy diễn; `"giường nằm"` không rõ `duoi`/`tren` nên để trống |
| A15 | `time=""`, `missing=time` | Giữ nguyên sau khi kiểm lại lịch chạy | Chiều `Đà Nẵng → Hà Nội` chỉ có `18:00` và `20:30`, không có `19:30` (giờ chiều ngược lại) nên `time` trống |
| A16 | `intent=dat_ve`, `missing=""` (`NEEDS_REVIEW`) | Giữ nguyên, bỏ `NEEDS_REVIEW` | Khách đặt điều kiện `"nếu có cho mình đặt..."` kèm đủ 5 trường thông tin nên ưu tiên `dat_ve` |
| A22 | Thiếu 1 dấu phẩy làm `rationale` lệch sang cột `missing` | Thêm đủ dấu phẩy để `missing=""` và `rationale` đúng cột | Phát hiện khi chạy v2; sửa lỗi định dạng CSV trong `2-dataset.csv` và chấm lại cả v1, v2 |

## Soát chéo 5 ca với bạn cùng bàn

- **5 ca đã đối chiếu:** `A10`, `A12`, `A15`, `A16`, `A19` (hoàn thiện thêm khi trao đổi với bạn cùng bàn nếu có).
- **Điểm bất đồng chính và cách xử lý:** Với `A19` (tuyến chéo Đà Nẵng → Sa Pa), đề xuất ban đầu trích `from=Đà Nẵng`, `to=Sa Pa` do từng địa điểm có trong tập giá trị; sau khi đối chiếu mục đích nghiệp vụ (tuyến không phục vụ thì không thể đặt), thống nhất để trống `from` và `to`.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Đã giải quyết toàn bộ **3/3 ca `NEEDS_REVIEW`** (`A10`, `A12`, `A16`) và điều chỉnh `A19`.
- Đã cập nhật bổ sung 2 quy tắc vào mục *Giả định làm rõ* trong [1-task.md](1-task.md):
  1. Quy tắc trích `time` khi `doi_huy` có cụm chuyển đổi *"từ ... sang ..."*.
  2. Quy tắc để trống `from`/`to` đối với tuyến chéo không phục vụ (`Đà Nẵng → Sa Pa`).
