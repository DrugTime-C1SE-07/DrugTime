---
task: adhoc-20261203-sync-contract-ui
stage: contract
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-03 07:35 +0700
content_hash: sha256:0a09534b10b19899
inputs:
  01-requirement.md: sha256:647ec29103a79fd5
---

# adhoc-20261203-sync-contract-ui · API contract

## 1. File đã sửa trong submodule contract

- `api_contract/openapi.json` (nhánh `feat/adhoc-20261203-sync-contract-ui` tạo từ `origin/main` commit `81c9209`).

## 2. Thay đổi

| Endpoint | Thêm / sửa / xóa | Tương thích | Tóm tắt |
|---|---|---|---|
| `POST /admin/catalog/sync` | Thêm (T5) | Không phá vỡ | Admin kích hoạt đồng bộ danh mục thủ công qua Celery (`202`, `409 sync_already_running`, `503 sync_queue_unavailable`). |
| `GET /admin/catalog/sync-runs` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint đã có trên backend (`listCatalogSyncRuns`). |
| `GET /admin/deletion-requests` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint đã có trên backend (`listPendingDataDeletionRequests`, có `Cache-Control: no-store`). |
| `GET /admin/medications` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint danh sách thuốc Admin (`listAdminMedications`). |
| `POST /admin/medications` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint thêm thuốc Admin (`createAdminMedication`). |
| `GET /admin/medications/{med_id}` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint chi tiết thuốc Admin (`getAdminMedication`). |
| `PATCH /admin/medications/{med_id}` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint cập nhật thuốc Admin (`updateAdminMedication`). |
| `DELETE /admin/medications/{med_id}` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint xóa mềm thuốc Admin (`deleteAdminMedication`). |
| `GET /health/live` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp liveness probe (`getHealthLive`, public). |
| `GET /health/ready` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp readiness probe (`getHealthReady`, `200`/`503`, public). |
| `PUT /me/device-tokens` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint đăng ký/xoay vòng FCM token (`registerMyDeviceToken`, `204`/`409`). |
| `DELETE /me/device-tokens` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint hủy đăng ký FCM token (`unregisterMyDeviceToken`, `204`). |
| `GET /me/notification-preferences` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint đọc tùy chọn thông báo (`getMyNotificationPreferences`). |
| `PUT /me/notification-preferences` | Bổ sung vào contract (T7) | Không phá vỡ | Khớp endpoint cập nhật tùy chọn thông báo (`updateMyNotificationPreferences`). |

## 3. Chi tiết từng endpoint

- **`POST /admin/catalog/sync`** (`triggerCatalogSync`, `tags: [catalog]`, `security: bearerAuth`):
  - **Request body** (`required: false`): `CatalogSyncTriggerRequest` (`additionalProperties: false`, field tùy chọn `source` enum `["dav_drugbank"]`, default `"dav_drugbank"`). Ví dụ: `{"source": "dav_drugbank"}`.
  - **202 Accepted**: `CatalogSyncTriggerResponse` (`additionalProperties: false`, required `job_id`, `source`, `status: "queued"`). Ví dụ: `{"job_id": "2c8d0f8e-4e92-4b64-8c2d-9f4112f1a8b0", "source": "dav_drugbank", "status": "queued"}`.
  - **401 / 403**: `$ref` `Unauthorized` / `AdminForbidden` (`admin_only`).
  - **409 Conflict**: `ErrorDetail` với `detail: "sync_already_running"`.
  - **422 Unprocessable Entity**: `ValidationError` (sai schema, field thừa, hoặc `source` chưa hỗ trợ).
  - **503 Service Unavailable**: `ErrorDetail` với `detail: "sync_queue_unavailable"`.
- **`GET /admin/catalog/sync-runs`** (`listCatalogSyncRuns`, `tags: [catalog]`, `security: bearerAuth`):
  - Query: `source` (`CatalogSyncSource | null`), `status` (`CatalogSyncStatus | null`), `limit` (`1..100`, default `20`), `offset` (`>=0`, default `0`).
  - **200**: `CatalogSyncRunList`; **401/403/422**: `Unauthorized` / `AdminForbidden` / `AdminQueryUnprocessable`.
- **`GET /admin/deletion-requests`** (`listPendingDataDeletionRequests`, `tags: [consent]`, `security: bearerAuth`):
  - Query: `skip` (`>=0`, default `0`), `limit` (`1..100`, default `20`).
  - **200**: `PendingDataDeletionRequestPage` + header `Cache-Control: no-store` (`const: "no-store"`); **401/403/422/503**: `Unauthorized` / `AdminForbidden` / `AdminQueryUnprocessable` / `ErrorDetail` (`service_unavailable`).
- **`/admin/medications` và `/admin/medications/{med_id}`** (5 ops, `tags: [catalog]`, `security: bearerAuth`):
  - `GET /admin/medications` (`listAdminMedications`): query `q` (`maxLength: 100`), `skip` (`>=0`, default `0`), `limit` (`1..100`, default `20`) → **200** `MedicationListResponse`.
  - `POST /admin/medications` (`createAdminMedication`): body `MedicationCreate` (required `name`) → **201** `MedicationResponse`.
  - `GET /admin/medications/{med_id}` (`getAdminMedication`): path `med_id: integer` → **200** `MedicationResponse`, **404** `ErrorDetail`.
  - `PATCH /admin/medications/{med_id}` (`updateAdminMedication`): path `med_id: integer`, body `MedicationUpdate` → **200** `MedicationResponse`, **404** `ErrorDetail`.
  - `DELETE /admin/medications/{med_id}` (`deleteAdminMedication`): path `med_id: integer` → **204**, **404** `ErrorDetail`.
  - Các endpoint trên đều khai báo **401** `Unauthorized`, **403** `AdminForbidden`, **422** (`AdminQueryUnprocessable` / `ValidationError`).
  - *Ghi chú đồng bộ metadata ở giai đoạn `implement`*: Backend hiện chưa gắn `operation_id` tường minh và `responses` `401/403/404` trên 5 route `/admin/medications*` trong `catalog/adapters/inbound/http.py`; sẽ bổ sung metadata ở giai đoạn `implement` (không đổi hành vi runtime).
- **`GET /health/live` & `GET /health/ready`** (`tags: [health]`, `security: []`):
  - `GET /health/live` (`getHealthLive`): **200** `HealthLiveResponse` (`{"status": "ok"}`).
  - `GET /health/ready` (`getHealthReady`): **200** / **503** `HealthReadyResponse` (`database`, `redis`, `worker_heartbeat` kiểu `boolean`).
  - *Ghi chú metadata*: Ở giai đoạn `implement`, cập nhật `operation_id` + `response_model`/`responses` `200`/`503` trong `health/adapters/inbound/http.py` để khớp OpenAPI parity 100%.
- **`PUT /me/device-tokens` & `DELETE /me/device-tokens`** (`tags: [identity]`, `security: bearerAuth`):
  - `PUT` (`registerMyDeviceToken`): body `DeviceTokenRegistration` (`fcm_token`, `platform: "android"`, `previous_fcm_token?`) → **204**, **401**, **403** `PersonalAccountForbidden`, **409** `device_token_in_use`, **422** `ValidationError`.
  - `DELETE` (`unregisterMyDeviceToken`): body `DeviceTokenRemoval` (`fcm_token`) → **204**, **401**, **403** `PersonalAccountForbidden`, **422** `ValidationError`.
- **`GET /me/notification-preferences` & `PUT /me/notification-preferences`** (`tags: [identity]`, `security: bearerAuth`):
  - `GET` (`getMyNotificationPreferences`) → **200** `NotificationPreferences` (`{"missed_dose_family_alerts": bool}`), **401**, **403** `PersonalAccountForbidden`.
  - `PUT` (`updateMyNotificationPreferences`): body `NotificationPreferences` → **200** `NotificationPreferences`, **401**, **403** `PersonalAccountForbidden`, **422** `ValidationError`.

Tất cả schema mới đã thêm vào `components.schemas` và tag `health` đã thêm vào `tags` của `api_contract/openapi.json` (toàn bộ 14 endpoint đều có schema và ví dụ JSON cho đường thành công và lỗi).

## 4. Thay đổi phá vỡ và client bị ảnh hưởng

Không có. Tất cả đều là thêm endpoint mới (`POST /admin/catalog/sync`) hoặc bổ sung tài liệu contract cho các endpoint backend đã triển khai và đang được Mobile/Admin sử dụng.

## 5. Đối chiếu tiêu chí chấp nhận

| AC | Endpoint phục vụ |
|---|---|
| AC2, AC3, AC5 | `POST /admin/catalog/sync` |
| AC4 | `GET /admin/catalog/sync-runs` |
| AC6 | Tất cả 14 endpoint trong mục 2 (`GET /admin/catalog/sync-runs`, `POST /admin/catalog/sync`, `GET /admin/deletion-requests`, 5 ops `/admin/medications*`, `GET /health/live`, `GET /health/ready`, `PUT/DELETE /me/device-tokens`, `GET/PUT /me/notification-preferences`) |

## 6. Kiểm tra đã chạy

| Lệnh | Kết quả | Log |
|---|---|---|
| `cd backend && .venv\Scripts\python.exe -m pytest tests/unit/test_contract_openapi_semantics.py tests/unit/test_contract_consent.py tests/unit/test_contract_device_tokens.py tests/unit/test_contract_medication.py tests/unit/test_contract_access_logs.py tests/unit/test_contract_notification.py` | **57 passed, 2 failed** (2 lỗi có sẵn từ `main` trên `/admin/drug-food-interactions` và `HealthProfileResponse`, không liên quan tới diff; toàn bộ test `_audit_spec`, `test_contract_consent.py`, `test_contract_device_tokens.py`, `test_contract_medication.py`, `test_contract_access_logs.py`, `test_contract_notification.py` đều **PASS**) | `evidence/contract-validate.log` |
| So sánh operations `create_app().openapi()` vs `api_contract/openapi.json` | Backend 99 ops, Contract 100 ops; thiếu phía contract: `[]`; chỉ còn `POST /admin/catalog/sync` chờ implement ở Stage 4 | `evidence/contract-validate.log` |
| `python .agents/scripts/scope.py adhoc-20261203-sync-contract-ui --stage contract` | `[OK] api_contract/openapi.json`; 6 file `[NGOÀI]` có sẵn từ trước (không đụng tới) | `evidence/contract-validate.log` |

## 7. Câu hỏi mở

Không có.

## 8. Phát sinh

- **2 test có sẵn đang fail trên `origin/main` trong `backend/tests/unit/test_contract_openapi_semantics.py`**:
  1. `test_interaction_contract_keeps_composition_versions_scale_and_q1` (dòng 200): description của `POST /admin/drug-food-interactions` (từ PR 4.06) thiếu cụm `'không có bước duyệt'`.
  2. `test_profile_condition_contract_keeps_self_only_no_store_and_error_semantics` (dòng 245): `HealthProfileResponse.required` trong contract có thêm `'email'`, `'phone_number'` (từ PR 3.08) so với assert cũ `{"full_name", "date_of_birth", "gender", "conditions"}`.
  - Hai mục này nằm ngoài phạm vi T5/T7/T8 nên giữ nguyên để không tự ý sửa spec của task khác; ghi nhận để người dùng nắm hoặc quyết định có gộp xử lý riêng không.
- **6 file có sẵn `[NGOÀI]` trong `scope.py`** (`Team1_DTU.zip`, 2 file trong `docs/`, 3 file `__pycache__` trong `tests/`): không thuộc task và không bị chỉnh sửa.

## Bước tiếp theo

- Đang chờ: Người duyệt xem xét [02-contract.md](file:///d:/DrugTime/source/DrugTime/work/adhoc-20261203-sync-contract-ui/02-contract.md) và diff của `api_contract/openapi.json`, sau đó chạy `python .agents/scripts/gate.py approve adhoc-20261203-sync-contract-ui contract`.
- Việc cần làm: Sau khi `contract` được duyệt, sang giai đoạn `plan` (`wf-plan`) để lập `03-plan.md` cho toàn bộ T5, T7 và T8.
- Cập nhật lần cuối: 2026-12-03 07:25, Antigravity
