---
task: 3.23-adherence-early-confirmation
stage: contract
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-10 17:40 +0700
content_hash: sha256:ac72dbb05b4501d9
inputs:
  01-requirement.md: sha256:b7b9a8564bf3de2c
---

# 3.23-adherence-early-confirmation · API contract

## 1. File đã sửa trong submodule contract

- `api_contract/openapi.json` (nhánh `fix/3.23-adherence-early-confirmation`, chưa commit/push).

## 2. Thay đổi

| Endpoint | Thêm / sửa / xóa | Tương thích | Tóm tắt |
|---|---|---|---|
| `GET /adherence` | Sửa | Phá vỡ hành vi client cũ (không phá vỡ wire schema) | Mở rộng quy tắc chọn liều trong `description` để trả ngay liều đã xác nhận sớm hợp lệ trong cửa sổ 30 phút (`scheduled_at > as_of`, `status` là `da_uong` / `uong_tre`, `status_source = recorded`, `taken_at != null`) nằm trong khoảng `from..to`; vẫn loại liều tương lai chưa xác nhận và bản ghi `bo_lo` tương lai; thêm ví dụ `family_early_confirmed`. |

## 3. Chi tiết từng endpoint

### `GET /adherence` (`operationId: getAdherenceHistory`)

- **Vị trí trong contract**: `api_contract/openapi.json` (`paths./adherence.get`, dòng 6652–6883).
- **Xác thực & phân quyền**: Không đổi — `bearerAuth` (JWT), qua PEP (`resolve_access → Consent Guard → Access Log Writer`, fail-closed, `Cache-Control: no-store`).
- **Query parameters**: Không đổi (`patient_id`, `from`, `to`, `group_by`). Khoảng ngày `from..to` vẫn tính theo `Asia/Ho_Chi_Minh`, tối đa 90 ngày, `to <= today`.
- **Quy tắc chọn liều (cập nhật)**:
  - Trả liều thuộc khoảng `from..to` khi thỏa **một trong hai** điều kiện:
    1. Đã đến thời điểm `as_of` (`scheduled_at <= as_of`), **hoặc**
    2. Đã có xác nhận sớm hợp lệ (`scheduled_at > as_of`, `status` là `da_uong` hoặc `uong_tre`, `status_source = recorded`, `taken_at != null`).
  - Liều tương lai chưa xác nhận (`cho_xac_nhan` / chưa có `dose_logs`) và bản ghi `bo_lo` bất thường có `scheduled_at > as_of` **không** được trả về và **không** tính vào `total`, `counted`, hay `adherence_rate`.
- **Schema response & mã trạng thái**: Không đổi (`200 AdherenceHistoryResponse`, `401 ErrorDetail`, `403 ErrorDetail`, `422 ErrorDetail | ValidationError`, `500 ErrorDetail`, tất cả có header `Cache-Control: no-store`).
- **Ví dụ đã thêm**: `family_early_confirmed` (`200 OK`) với `as_of = 2026-10-19T07:30:00+07:00`, `scheduled_at = 2026-10-19T08:00:00+07:00`, `taken_at = 2026-10-19T07:30:00+07:00`, `status = da_uong`, `status_source = recorded`, `summary = {total: 1, taken: 1, late: 0, missed: 0, pending: 0, unverified: 0, counted: 1, adherence_rate: 100}`.

## 4. Thay đổi phá vỡ và client bị ảnh hưởng

Tuy cấu trúc JSON schema không đổi, nhưng việc trả về liều có `scheduled_at > as_of` phá vỡ điều kiện kiểm chứng cứng trên mobile client hiện tại:

- **Bị ảnh hưởng**:
  - `frontend/mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart:123` (`AdherenceHistoryApiMapper.parse`): từ chối (`_invalid()`) mọi liều có `dose.scheduledAt.isAfter(asOf)`.
  - `frontend/mobile/lib/features/adherence_history/presentation/screens/adherence_month_screen.dart:207-210`: đếm `remaining` dựa vào `dose.scheduledAt.isAfter(controller.history!.asOf)` mà chưa loại trừ liều đã xác nhận.
- **Không bị ảnh hưởng**:
  - `frontend/mobile/lib/features/adherence/data/models/adherence_api_mapper.dart` (màn hình người thân không chặn `scheduledAt > asOf`).
  - `frontend/admin` (không gọi `GET /adherence`).
- **Cách chuyển đổi đề xuất**: Cập nhật mobile (`AdherenceHistoryApiMapper` chỉ từ chối `scheduledAt > asOf` khi `status` không phải đã xác nhận `recorded`, và `adherence_month_screen` không đếm liều đã xác nhận vào `remaining`) phát hành đồng bộ (hoặc trước) backend; theo thứ tự merge chuẩn `api_contract → backend → frontend`.

## 5. Đối chiếu tiêu chí chấp nhận

| AC | Endpoint phục vụ |
|---|---|
| AC1 | `GET /adherence` (trả ngay liều xác nhận sớm ở cả `group_by=date` và `group_by=medication`, ví dụ `family_early_confirmed`) |
| AC2 | `GET /adherence` (không trả liều tương lai chưa xác nhận) |
| AC3 | `GET /adherence` (không trả bản ghi `bo_lo` tương lai bất thường) |
| AC4 | `GET /adherence` (nhất quán trước/sau `scheduled_at`, chỉ đọc) |
| AC5 | `GET /adherence` (khoảng ngày `from..to` theo `scheduled_at`, múi giờ `Asia/Ho_Chi_Minh`, `to <= today`) |
| AC6 | `GET /adherence` (PEP, 403 khi thiếu/rút quyền, audit `allowed`/`denied` giữ nguyên) |
| AC7 | `GET /adherence` (mobile client `AdherenceHistoryApiMapper` parse hợp lệ theo quy tắc contract mới) |

## 6. Kiểm tra đã chạy

| Lệnh | Kết quả | Log |
|---|---|---|
| `Push-Location backend; & .\.venv\Scripts\python.exe -X utf8 -m pytest tests/unit/test_contract_adherence.py -v; Pop-Location` | 27 passed in 27.94s (gồm `family_early_confirmed` validate đúng Pydantic schema và khớp OpenAPI sinh từ FastAPI). | `evidence/contract-validate.log` |
| `python .agents/scripts/scope.py 3.23-adherence-early-confirmation --stage contract` | `[OK] api_contract/openapi.json`; báo 7 file có sẵn trong working tree từ trước (xem mục Phát sinh). | `evidence/contract-scope.log` |

## 7. Câu hỏi mở

Q1 [không chặn] Về thứ tự triển khai với app mobile đang chạy (vì `AdherenceHistoryApiMapper` hiện từ chối `scheduled_at > as_of`):
- Ảnh hưởng: Nếu deploy backend lên môi trường có người dùng đang dùng bản mobile cũ, màn hình lịch sử bệnh nhân có thể báo lỗi parse trong tối đa 30 phút sau khi xác nhận sớm.
- Lựa chọn: Phát hành đồng bộ mobile và backend (hoặc nâng mobile trước khi bật backend) / Giữ phiên bản endpoint riêng.
- Giả định mặc định: Phát hành đồng bộ mobile và backend trong cùng đợt (sửa luôn mobile trong task này như đã thống nhất ở `01-requirement.md`), không tạo endpoint mới.

## 8. Phát sinh

- `scope.py --stage contract` (`evidence/contract-scope.log`) ghi nhận `[OK] api_contract/openapi.json` và tiếp tục cảnh báo 7 file có sẵn trong working tree từ trước khi tạo task (`Team1_DTU.zip`, 3 file trong `frontend/mobile/android/`, 3 file `__pycache__/*.pyc` trong `tests/`). Phiên này không sửa các file ngoài phạm vi đó.

## Bước tiếp theo

- Đang chờ: người duyệt xem xét `02-contract.md` và `api_contract/openapi.json`, xác nhận Q1 (nếu cần), và duyệt giai đoạn `contract`.
- Việc cần làm: người dùng chạy `python .agents/scripts/gate.py approve 3.23-adherence-early-confirmation contract`, sau đó tiếp tục giai đoạn `plan` (`wf-plan`).
- Cập nhật lần cuối: 2026-12-10 17:38, Antigravity
