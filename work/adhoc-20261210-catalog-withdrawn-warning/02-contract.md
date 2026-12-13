---
task: adhoc-20261210-catalog-withdrawn-warning
stage: contract
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 14:17 +0700
content_hash: sha256:8096b608c9587adb
inputs:
  01-requirement.md: sha256:f760fbb8014c688c
---

# adhoc-20261210-catalog-withdrawn-warning · API contract

Nhánh: `feat/adhoc-20261210-catalog-withdrawn-warning` trong `api_contract` (tạo từ `origin/main` 2f096d4) và trong superproject. Chưa commit.

## 0. Câu trả lời cho câu hỏi mở của 01

Người dùng chốt ngày 2026-12-10, sau khi `01` đã được duyệt: Q1–Q5 theo giả định mặc định.

- Q1: 2 mức cảnh báo, `rut_so_dang_ky` và "không còn trong danh mục" (gồm `khong_con_trong_nguon` và `admin_go`).
- Q2: gỡ quá 5% số thuốc đang hoạt động của nguồn hoặc quá 500 thuốc trong một lần thì chờ duyệt.
- Q3: nguồn thắng. `rut_so_dang_ky` không khôi phục tay được.
- Q4: giữ lịch và nhắc tới khi người bệnh tự ngừng; không dùng `stock_quantity` để tự ngừng.
- Q5: admin gỡ tay cũng gửi thông báo.

## 1. File đã sửa trong submodule contract

- `api_contract/openapi.json`
- `api_contract/README.md` (thêm mục "Catalog medications removed while patients still take them")

## 2. Thay đổi

| Endpoint / schema | Thêm / sửa / xóa | Tương thích | Tóm tắt |
|---|---|---|---|
| Schema `CatalogStatus` | Thêm | Không phá vỡ | Enum `active`, `rut_so_dang_ky`, `khong_con_trong_nguon`, `admin_go`. |
| `CatalogMedicationSummary` | Sửa | Không phá vỡ (thêm field response) | Thêm `catalog_status`, `catalog_removed_at` (bắt buộc). Ảnh hưởng mọi response nhúng schema này: `UserMedication` (`/medications*`, `/patients/{patient_id}/medications*`), `CatalogMedicationList`, `PatientSchedule`, `FoodInteractionMedicationResult`, `FoodInteractionCheckMedicationResult`. |
| `CatalogMedicationDetail` (`GET /catalog/medications/{id}`, `GET /patients/{patient_id}/catalog/medications/{id}`) | Sửa | Không phá vỡ | Thêm 2 field trên. |
| `MedicationResponse` (admin) | Sửa | Không phá vỡ | Thêm 2 field trên; `deleted_at` giữ lại cho client cũ, bằng `catalog_removed_at`. |
| `NotificationType` | Sửa | Không phá vỡ nhờ bộ lọc mặc định (xem mục 4) | Thêm `thuoc_bi_go_khoi_danh_muc`. |
| `GET /notifications` | Sửa | Không phá vỡ | Thêm query `type` (lặp được). Bỏ trống thì chỉ trả `canh_bao_bo_lo_lieu_nguoi_than` như cũ; `total`, `unread_count` tính theo bộ lọc. |
| `DELETE /admin/medications/{med_id}` | Sửa hành vi | Không phá vỡ | Đặt `catalog_status = admin_go`, gửi thông báo cho người đang dùng, đồng bộ sau không tự khôi phục. Mã trạng thái giữ nguyên. |
| `GET /admin/catalog/removed-medications` | Thêm | Không phá vỡ | Danh sách thuốc bị gỡ kèm `active_patient_count`. |
| `POST /admin/medications/{med_id}/restore` | Thêm | Không phá vỡ | Khôi phục `admin_go`, `khong_con_trong_nguon`; `rut_so_dang_ky` trả 409. |
| `CatalogSyncStatus` | Sửa | Phá vỡ nhẹ (mở rộng enum response), xem mục 4 | Thêm `cho_duyet`, `bi_tu_choi`. |
| `CatalogSyncRunSummary` | Sửa | Không phá vỡ | Thêm `pending_removal_count`, `reviewed_by`, `reviewed_at`, `review_note`. |
| `POST /admin/catalog/sync-runs/{run_id}/approve` | Thêm | Không phá vỡ | Duyệt lần đồng bộ `cho_duyet`. |
| `POST /admin/catalog/sync-runs/{run_id}/reject` | Thêm | Không phá vỡ | Từ chối, body `{reason}`. |
| `POST /admin/catalog/sync` | Sửa | Không phá vỡ | Thêm 409 `sync_pending_review`. |

## 3. Chi tiết từng endpoint

Đặc tả đầy đủ (schema, mọi mã trạng thái, ví dụ) nằm trong `api_contract/openapi.json` tại các path và schema nêu dưới đây. Phần này ghi các quy tắc mà backend và client phải hiểu giống nhau.

### 3.1 `catalog_status` trên thuốc

- `catalog_removed_at`: thời điểm chuyển sang trạng thái bị gỡ hiện tại, offset `+07:00`; `null` khi `active`. Đồng bộ lặp lại với cùng dữ liệu không đổi giá trị này (AC4).
- Thuốc bị gỡ không xuất hiện trong tìm kiếm; `POST /medications` với thuốc đó vẫn trả 404 `catalog_medication_not_found` như hiện nay.
- Mobile hiện banner khi `UserMedication.status = active` và `medication.catalog_status != active`. Giá trị lạ trong tương lai: coi như bị gỡ, không rõ lý do.
- Đọc qua `/patients/{patient_id}/medications*` giữ nguyên PEP, `access_logs` và `Cache-Control: no-store` của endpoint (AC12); field mới không đổi quy tắc phân quyền.

### 3.2 Thông báo `thuoc_bi_go_khoi_danh_muc`

- Gửi một lần cho mỗi lần thuốc đang dùng chuyển từ `active` sang trạng thái bị gỡ, do đồng bộ, do duyệt lần đồng bộ chờ, hoặc do admin gỡ tay.
- Người nhận: người bệnh (`about_patient_user_id = null`) và từng người thân hợp lệ lúc gửi (`about_patient_user_id` = người bệnh, `about_patient_name` có giá trị).
- `title`, `content`: câu chung, không có tên thuốc. `medication_name`: tên thuốc. `scheduled_at = null`.
- Ví dụ: `GET /notifications` → `200`, ví dụ `catalog_removed`.

### 3.3 `GET /admin/catalog/removed-medications`

- Admin, bearer. Query `catalog_status` (một trong 3 giá trị bị gỡ; `active` hoặc giá trị lạ trả 422), `skip`, `limit` (1..100, mặc định 20).
- `200 RemovedMedicationList {items, total}`, sắp `catalog_removed_at` giảm dần rồi `id` giảm dần. `401`, `403 admin_only`, `422`.
- `active_patient_count` là số đếm, không kèm danh tính; không ghi `access_logs` (xem Q1).

### 3.4 `POST /admin/medications/{med_id}/restore`

- Không body. `200 MedicationResponse`. Thuốc đang `active` thì trả 200, không đổi gì (idempotent).
- `404 catalog_medication_not_found`; `409 catalog_restore_not_allowed` với `rut_so_dang_ky`; `401`; `403 admin_only`; `422` khi `med_id` sai kiểu.
- Thuốc `khong_con_trong_nguon` được khôi phục mà lần đồng bộ sau vẫn vắng thì bị gỡ lại và gửi thông báo lại.

### 3.5 Duyệt lần đồng bộ

- Lần đồng bộ định gỡ vượt ngưỡng thì vẫn ghi phần thêm/sửa, không gỡ thuốc nào, kết thúc ở `cho_duyet` với `pending_removal_count`.
- `approve`: gỡ đúng danh sách đã tính lúc đồng bộ, không tính lại; chuyển `thanh_cong`; gửi thông báo. `reject`: body `{"reason": "1..500 ký tự"}`, chuyển `bi_tu_choi`.
- Cả hai: `200 CatalogSyncRunSummary`; `404 sync_run_not_found`; `409 sync_run_not_pending_review` (đã xử lý, hoặc hai admin bấm cùng lúc: một người 200, người kia 409); `401`; `403 admin_only`; `422`.
- Khi nguồn còn lần `cho_duyet`: `POST /admin/catalog/sync` trả `409 sync_pending_review`, lịch tự động bỏ qua lượt chạy.

## 4. Thay đổi phá vỡ và client bị ảnh hưởng

- **`NotificationType` thêm giá trị.** Mobile hiện tại ném `FormatException` cho cả trang nếu gặp loại khác `canh_bao_bo_lo_lieu_nguoi_than` (`frontend/mobile/lib/features/family/domain/entities/family_alert.dart:52`, `remote_family_alert_repository.dart:29-36`). Cách chuyển: `GET /notifications` không có `type` chỉ trả loại cũ, nên app đã cài không bị ảnh hưởng. Rủi ro còn lại: app cũ nhận push loại mới rồi gọi `GET /notifications/{id}` sẽ lỗi parse (xem Q2).
- **`CatalogSyncStatus` thêm `cho_duyet`, `bi_tu_choi`.** Admin Web hiện map cố định 3 trạng thái (`frontend/admin/lib/api/catalog-sync-client.ts:4`, `lib/dashboard/metrics.ts:28`, CSS `data-status`). Admin Web là web, phát hành cùng backend nên sửa trong cùng task, không cần phiên bản mới.
- Các thay đổi khác chỉ thêm field response hoặc thêm endpoint. Mobile dùng `CatalogMedicationSummary` không chặn field lạ, nên không ảnh hưởng (cần xác nhận lại ở giai đoạn plan).

## 5. Đối chiếu tiêu chí chấp nhận

| AC | Endpoint phục vụ |
|---|---|
| AC1 | Không đổi endpoint; lịch và nhắc giữ nguyên (`/medications/{id}/schedules*` không đổi). |
| AC2 | `GET /medications/{id}`, `GET /medications`: `medication.catalog_status`, `catalog_removed_at`. |
| AC3 | `POST /medications`: giữ `404 catalog_medication_not_found` và replay `client_uuid`. |
| AC4 | Quy tắc `catalog_removed_at` ổn định (mục 3.1); thông báo một lần (mục 3.2). |
| AC5 | `DELETE /admin/medications/{med_id}`: đồng bộ không tự khôi phục. |
| AC6, AC7, AC8 | Thông báo `thuoc_bi_go_khoi_danh_muc`, `GET /notifications?type=...` (mục 3.2). |
| AC9, AC10 | `CatalogSyncStatus.cho_duyet`, `approve`, `reject`, 409 `sync_pending_review` (mục 3.5). |
| AC11 | `GET /admin/catalog/removed-medications`, `POST /admin/medications/{med_id}/restore`. |
| AC12 | `GET /patients/{patient_id}/medications*`: PEP và audit giữ nguyên, có field mới. |
| AC13, AC14 | Client đọc `catalog_status` và `status` của `UserMedication`; ngừng thuốc dùng `PATCH /medications/{id}` hiện có. |

## 6. Kiểm tra đã chạy

Dự án chưa có công cụ validate contract (`AGENTS.md` không ghi; máy không có `openapi-spec-validator`). Agent dùng script tự viết `scratch/validate_contract.py`: kiểm mọi `$ref` resolve được và đối chiếu mọi ví dụ request/response với schema bằng `jsonschema` (Draft 2020-12).

| Lệnh | Kết quả | Log |
|---|---|---|
| `python work/adhoc-20261210-catalog-withdrawn-warning/scratch/validate_contract.py api_contract/openapi.json` | 734 ví dụ, 1 lỗi: `PUT /profile/health-setup 200` thiếu `physiological_states`. Lỗi này có sẵn trên `origin/main`, không do task này. | `evidence/contract-validate.log` |
| Cùng script trên `origin/main:openapi.json` | 709 ví dụ, cùng 1 lỗi đó. | `evidence/contract-validate-baseline.log` |
| `python .agents/scripts/scope.py adhoc-20261210-catalog-withdrawn-warning --stage contract` | `api_contract/README.md`, `api_contract/openapi.json` OK; 26 file ngoài phạm vi là thay đổi chưa commit có sẵn từ trước phiên (mục 8). | Không lưu |

Ngoài thay đổi chính, 54 ví dụ cũ có `CatalogMedicationSummary`/`CatalogMedicationDetail`/`MedicationResponse` được thêm `catalog_status: "active"`, `catalog_removed_at: null`, và 1 ví dụ sync run được thêm 4 field mới, để ví dụ khớp schema.

## 7. Câu hỏi mở

```
Q1 [không chặn] `active_patient_count` cho admin có được coi là dữ liệu sức khỏe không?
- Ảnh hưởng: admin bị cấm đọc dữ liệu sức khỏe (QD-32); số đếm nhỏ (1–2) với thuốc hiếm có thể gợi ra người bệnh.
- Lựa chọn: (A) trả số đếm chính xác, không ghi access log; (B) làm tròn hoặc chỉ báo "có / không"; (C) bỏ field.
- Giả định mặc định: A, vì chỉ là số tổng hợp không kèm danh tính và admin cần biết mức ảnh hưởng.

Q2 [không chặn] App cũ nhận push `thuoc_bi_go_khoi_danh_muc` rồi mở thì lỗi parse. Xử lý thế nào?
- Ảnh hưởng: payload FCM và trải nghiệm trên bản app cũ.
- Lựa chọn: (A) chấp nhận, vì đây là đồ án chưa có bản phát hành rộng; (B) backend chỉ gửi push loại mới cho thiết bị khai báo phiên bản app đủ mới.
- Giả định mặc định: A.
```

## 8. Phát sinh

- `scope.py` báo 26 file ngoài phạm vi: `AGENTS.md`, `.agents/core.md`, `DEMO_SCRIPT.md`, `ON_TAP_BAO_VE.md`, `07_Final_Docs/*`, `docs/.../Test_Cases.xlsx`, `frontend/mobile/.../notification_inbox*`. Đây là thay đổi chưa commit có từ trước phiên này; agent không sửa. Cần commit hoặc stash ở nhánh khác trước khi chạy cổng implement.
- Lỗi ví dụ có sẵn `PUT /profile/health-setup 200` thiếu `physiological_states` trên `main`, ngoài phạm vi task.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: xem Q1, Q2 (đều có giả định mặc định), rồi chạy `python .agents/scripts/gate.py approve adhoc-20261210-catalog-withdrawn-warning contract`. Sau đó sang giai đoạn plan (`wf-plan`). Commit nhánh `api_contract` khi người dùng yêu cầu.
- Cập nhật lần cuối: 2026-12-10, Claude Code
