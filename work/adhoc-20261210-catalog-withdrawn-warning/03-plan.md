---
task: adhoc-20261210-catalog-withdrawn-warning
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 21:16 +0700
content_hash: sha256:1de57559220936d9
inputs:
  01-requirement.md: sha256:f760fbb8014c688c
  02-contract.md: sha256:8096b608c9587adb
---

# adhoc-20261210-catalog-withdrawn-warning · Plan

## 1. Giải pháp

### 1.1 Dữ liệu

- `medications` thêm `catalog_status` (enum mới `catalog_status`, `NOT NULL DEFAULT 'active'`) và `removal_notified_at timestamptz`. Giữ `deleted_at` làm thời điểm bị gỡ, nên khoảng 20 truy vấn đang lọc `deleted_at IS NULL` không phải sửa. API trả `catalog_removed_at = deleted_at`.
- Thêm `CHECK ((catalog_status = 'active') = (deleted_at IS NULL))`. Đường code nào còn đặt `deleted_at = now()` mà không đổi trạng thái sẽ lỗi ngay ở DB, không lọt âm thầm.
- `catalog_sync_runs` thêm `pending_removals jsonb` (`{source_ref: "rut_so_dang_ky" | "khong_con_trong_nguon"}`), `pending_removal_count`, `reviewed_by`, `reviewed_at`, `review_note`. Enum `sync_status` thêm `cho_duyet`, `bi_tu_choi`. Enum `notification_type` thêm `thuoc_bi_go_khoi_danh_muc`.

### 1.2 Đồng bộ (module `catalog`)

Mỗi lần đồng bộ hợp lệ:

1. Đọc các thuốc đang `active` của nguồn, tính hai tập trước khi ghi gì:
   - `active → rut_so_dang_ky`: dòng nguồn có `withdrawn = true`;
   - `active → khong_con_trong_nguon`: thuốc vắng trong nguồn (chỉ khi `report.total == 0`, như hiện nay).
2. Hàm thuần `exceeds_removal_threshold(removals, active_count)`: vượt khi `removals > 500` hoặc `removals > 5% * active_count`.
3. Upsert chỉ ghi các field mô tả. Trạng thái chuyển theo bảng dưới; không còn `deleted_at = EXCLUDED.deleted_at`.

| Trạng thái hiện tại | Nguồn báo `withdrawn` | Nguồn báo bình thường |
|---|---|---|
| `active` | `rut_so_dang_ky`, `deleted_at = now()`, nếu không vượt ngưỡng | giữ `active` |
| `rut_so_dang_ky` | giữ nguyên, `deleted_at` không đổi (AC4) | `active`, `deleted_at = NULL`, `removal_notified_at = NULL` (nguồn thắng, Q3) |
| `khong_con_trong_nguon` | `rut_so_dang_ky`, giữ `deleted_at` | `active`, xóa `deleted_at`, `removal_notified_at` |
| `admin_go` | `rut_so_dang_ky`, giữ `deleted_at` | giữ `admin_go` (AC5) |
| (chưa có) | thêm mới với `rut_so_dang_ky`, `deleted_at = now()`, `removal_notified_at = now()` vì chưa ai dùng | thêm mới `active` |

4. Vượt ngưỡng: không áp dụng chuyển trạng thái nào từ `active` (cả rút lẫn vắng), lưu `pending_removals` và `pending_removal_count`, kết thúc lần đồng bộ ở `cho_duyet`. Không vượt ngưỡng: áp dụng ngay, kết thúc `thanh_cong`.
5. Có lần `cho_duyet` thì không mở lần đồng bộ mới: index duy nhất `(source) WHERE status IN ('dang_chay','cho_duyet')` thay `catalog_sync_runs_one_running_idx`; `sync_if_due` bỏ qua; `POST /admin/catalog/sync` trả `409 sync_pending_review`.
6. Duyệt (`approve`): khóa dòng run `FOR UPDATE`, kiểm `cho_duyet`, áp dụng `pending_removals` chỉ cho dòng còn `active`, chuyển `thanh_cong`. Từ chối (`reject`): chuyển `bi_tu_choi`, lưu `review_note`. Hai admin cùng bấm: người sau thấy trạng thái đã đổi, nhận 409.

### 1.3 Admin gỡ tay và khôi phục

- `DELETE /admin/medications/{med_id}`: đặt `admin_go`, `deleted_at = now()`. Response giữ nguyên.
- `POST /admin/medications/{med_id}/restore`:
  - `admin_go` hoặc `khong_con_trong_nguon`: về `active`, xóa `deleted_at` và `removal_notified_at`;
  - `rut_so_dang_ky`: 409;
  - đang `active`: 200, không đổi gì.
- `GET /admin/catalog/removed-medications` cần đếm `user_medications`, là bảng của module `medication`; `catalog` không được import `medication`. Route đặt trong module `medication` (`adapters/inbound/admin_catalog_http.py`): lấy trang thuốc bị gỡ qua `catalog.api.list_removed_medications`, đếm bằng `count(DISTINCT user_id)` trên `user_medications` của chính module. Không cần đổi ma trận `ALLOWED`.

### 1.4 Thông báo (module `adherence`, chạy trong Worker)

- Bước mới trong `job_runner.tick()`: `catalog_removal_alerts`. Một cơ chế chung cho cả ba nguồn chuyển trạng thái (đồng bộ, duyệt, admin gỡ). Nhờ vậy không cần API (`api_role`) ghi `notifications`.
- Mỗi lượt, trong một transaction cho mỗi thuốc:
  1. Lấy thuốc có `deleted_at IS NOT NULL AND removal_notified_at IS NULL` (`FOR UPDATE SKIP LOCKED`, giới hạn 50 thuốc). Đi qua `medication.api`, vì `adherence → catalog` không có trong ma trận và `medication → catalog` thì có.
  2. Lấy người bệnh còn dùng thuốc (`ended_at IS NULL AND deleted_at IS NULL`).
  3. Bỏ qua người bệnh đang chờ xóa tài khoản.
  4. Tạo notification cho người bệnh (`user_id = about_patient_user_id = patient`) và cho từng người trong `access.authorized_caregivers(patient)`. Hàm này đã loại người bệnh chờ xóa, kiểm `family_sharing`, consent và công tắc chia sẻ.
  5. Dedupe key: `go_danh_muc:{med_id}:{deleted_at epoch}:{recipient}`. Đặt `removal_notified_at = now()`.
- Gửi push sau commit, kiểm quyền lại lúc gửi như `dispatch_authorized`: giữ advisory lock `account-deletion:{patient}`, người nhận phải là chính người bệnh hoặc còn trong `authorized_caregivers`. Không dùng `caregivers_of`, vì hàm này áp tùy chọn "báo bỏ lỡ liều".
- Push: `data = {"type": "catalog_removed", "notification_id": …}`, thân câu chung. App đã cài bỏ qua mọi push có `data.type` lạ (`family_push_service.dart:127,155`), nên khả năng app cũ bị lỗi parse mà Q2 của contract lo không xảy ra.
- `GET /notifications`:
  - thêm query `type`, mặc định chỉ loại cũ;
  - `metadata`, `authorized_records`, `mark_as_read` nhận danh sách loại thay vì hằng số;
  - PEP giữ nguyên: mỗi người bệnh được kiểm qua `authorize_adherence`, kể cả chính mình;
  - response trả `about_patient_user_id`, `about_patient_name` là `null` khi người nhận là chính người bệnh.

### 1.5 Field mới trên response

`CatalogMedication`, `CatalogMedicationDetail`, `Medication` (catalog), `MedicationInfo`, `MedicationDetail` (medication), `MedicationSummary` (interaction) thêm `catalog_status`, `catalog_removed_at` không có giá trị mặc định, để nơi dựng nào bị sót sẽ lỗi khi chạy test. `OcrMatchCandidate` không đổi.

### 1.6 Client

- **Mobile:**
  - `Medication` thêm `catalogStatus`, `catalogRemovedAt`, đọc từ `medication.catalog_status`;
  - widget `CatalogRemovalBanner` gắn vào `MedicationCard`, `MedicationDetailScreen` (người bệnh), `CabinetView` và `DrugInfoSheet` (người thân xem chi tiết qua `showMedicationInfoSheet`; `MedicationDetailScreen` không có chế độ `readOnly`);
  - nội dung theo Q1: `rut_so_dang_ky` → "đã bị rút số đăng ký"; mọi giá trị khác `active`, kể cả giá trị lạ → "không còn trong danh mục"; cả hai khuyên hỏi bác sĩ hoặc dược sĩ;
  - push `catalog_removed`: khi app đang mở thì hiện thông báo chung qua `NotificationService.showCatalogRemoved` (payload riêng `catalog_removed:<id>`, bấm vào chỉ mở app; không dùng `showFamily` vì payload `family:<id>` mở màn cảnh báo người thân); nối callback trong `main.dart`.
  - Thuốc không được cache cục bộ (chỉ có `remote_medication_repository`), nên không cần sửa DB cục bộ.
- **Admin Web:**
  - nhãn và màu cho `cho_duyet`, `bi_tu_choi`; nút duyệt và từ chối trên trang "Nhật ký đồng bộ";
  - trang mới "Thuốc bị gỡ" có nút khôi phục, kèm link ở sidebar;
  - trình duyệt gọi backend qua route proxy `app/api/session/...` của Next.js: thêm route duyệt/từ chối lần đồng bộ và khôi phục thuốc. Danh sách thuốc bị gỡ đọc ở server component bằng `apiFetchWithSession`, không cần proxy.

### 1.7 Lựa chọn đã cân nhắc

- **Bảng outbox riêng cho thông báo.** Bỏ: cột `removal_notified_at` trên `medications` đã đủ làm hàng chờ, và dedupe key chặn gửi trùng.
- **Gửi thông báo ngay trong transaction đồng bộ hoặc request admin.** Bỏ: `api_role` không có quyền INSERT `notifications` cho loại này; push trong transaction dễ gửi rồi bị rollback.
- **Hiện loại thông báo mới trong hộp thư mobile.** Để ngoài task: nhánh `feat/notification-inbox-redesign` của `frontend` đang sửa màn hộp thư và chưa merge (mục 10). Thông báo vẫn được lưu và trả qua API (`type=...`); trên app, người dùng thấy banner.

## 2. Khảo sát

Quyết định nghiệp vụ: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md`, baseline `QD-2026-10-03-v1`. Đối chiếu lại §2 (QD-36), §3 (QD-39), §5 (QD-26), §8 (QD-27, QD-28, QD-29); trạng thái ✅, không đổi so với `01`.

| File đã đọc | Điều rút ra |
|---|---|
| `backend/src/drugtime/modules/catalog/repository.py` | Upsert ghi đè `deleted_at`; `soft_delete_missing`; `start_run` dựa index một lần chạy. |
| `backend/src/drugtime/modules/catalog/service.py`, `tasks.py`, `api.py` (`sync_if_due`) | Luồng đồng bộ; `soft_delete_missing` chỉ chạy khi không có dòng lỗi. |
| `backend/src/drugtime/modules/catalog/parsers/dav_drugbank.py`, `normalize.py` | `isDaRutSoDangKy` → `withdrawn`. |
| `backend/src/drugtime/modules/catalog/adapters/outbound/sql_catalog.py`, `sql_sync_runs.py`, `adapters/inbound/http.py`, `schemas.py`, `domain/medication.py`, `domain/sync_run.py` | Nơi dựng DTO thuốc; admin CRUD dùng `SELECT *`; schema sync run. |
| `backend/src/drugtime/modules/medication/adapters/outbound/other_modules.py`, `domain/user_medication.py`, `adapters/inbound/schemas.py`, `http.py`, `api.py` | `MedicationInfo`; `UserMedication.from_view`, `PatientSchedule.from_view`, `from_info`; `alert_context`. |
| `backend/src/drugtime/modules/interaction/application/lookup_food_interactions.py`, `check_food_interactions.py`, `domain/food_evaluator.py`, `adapters/inbound/schemas.py` | `MedicationSummary` và `FoodInteractionMedicationSummary` (`extra=forbid`) cần field mới. |
| `backend/src/drugtime/modules/adherence/application/scan_missed_doses.py`, `manage_notifications.py`, `adapters/outbound/sql_adherence.py`, `adapters/outbound/other_modules.py`, `adapters/inbound/http.py`, `domain/alert.py`, `api.py` | Mẫu tạo notification và push; `dispatch_authorized`; câu truy vấn hộp thư cố định một loại. |
| `backend/src/drugtime/modules/access/application/authorize.py:76` | `authorized_caregivers` loại người bệnh chờ xóa, kiểm `family_sharing` và consent. |
| `backend/src/drugtime/notification_gateway/fcm.py` | Payload chỉ có `notification_id`, thân câu chung. |
| `backend/src/drugtime/runtime/job_runner.py`, `worker.py`, `main.py` | Các bước trong `tick`; router đăng ký theo module. |
| `backend/supabase/migrations/20260927082912_rebuild_schema_v11.sql`, `20261021093454_family_alert_event_snapshot.sql`, `20261119104405_patient_dose_reminders.sql`, `20261119083402_patient_dose_reminders.sql` | Enum, grant, policy `FOR ALL` theo vòng lặp cho mọi bảng có SELECT; trigger bắt `scheduled_at` với loại khác `nhac_uong_thuoc`. |
| `backend/tests/architecture/test_module_dependencies.py` | Ma trận `ALLOWED`: `adherence` không import `catalog`; `medication` import `catalog` được. |
| `frontend/mobile/lib/core/notification/family_push_service.dart` | App bỏ qua push có `data.type` lạ. |
| `frontend/mobile/lib/features/medication/...` (`domain/entities/medication.dart`, `data/models/medication_api_mapper.dart`, `presentation/widgets/medication_card.dart`, `presentation/screens/medication_detail_screen.dart`), `features/patient_monitor/...` | Mapper dùng chung cho người bệnh và người thân; màn chi tiết có `readOnly`. |
| `frontend/admin/lib/api/catalog-sync-client.ts`, `lib/api/medications.ts`, `components/medications/*`, `app/dashboard/scraper-logs/page.tsx`, `components/layout/Sidebar.tsx`, `package.json` | Trạng thái đồng bộ đang map cố định; test admin là `node --test scripts/*.test.mjs`. |

### Quyết định nghiệp vụ áp dụng

| Quy tắc (mã, mục nguồn) | AC | Bước | Test |
|---|---|---|---|
| QD-36 §2 dòng 1: không tự dừng lịch điều trị | AC1 | P4, P5 | `test_catalog_removal_keeps_schedule_and_reminders` |
| QD-36 §2 dòng 1: ngừng cho chọn mới | AC3 | P3 | `test_removed_medication_cannot_be_added` |
| QD-36 §2 dòng 2: báo cáo đối soát đồng bộ | AC9, AC10 | P5, P6 | `test_sync_over_threshold_goes_pending`, `test_approve_reject_pending_run` |
| QD-39 §3 dòng 2: chỉ tạo lịch cho thuốc có trong danh mục | AC3 | P3 | `test_removed_medication_cannot_be_added` |
| QD-28 §8: điều kiện chia sẻ, kiểm ở mỗi tác vụ gửi | AC6, AC7 | P11, P12 | `test_removal_alert_recipients`, `test_removal_alert_skips_revoked_caregiver` |
| QD-29 §8: kiểm quyền trước khi gửi; nội dung chung | AC7, AC8 | P12, P13 | `test_dispatch_rechecks_permission`, `test_catalog_removed_payload_is_generic` |
| QD-26 §5: màn hình khóa chỉ nội dung chung | AC8 | P13 | `test_catalog_removed_payload_is_generic` |
| QD-27 §8: người thân chỉ xem | AC12, AC13 | P17 | `catalog_removal_banner_test` (tủ thuốc, sheet chi tiết của người thân) |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| backend | `supabase/migrations/*_catalog_removal_enums.sql` | Thêm | Giá trị enum mới, enum `catalog_status` |
| backend | `supabase/migrations/*_catalog_removal_status.sql` | Thêm | Cột, CHECK, backfill, index, grant, trigger snapshot |
| backend | `supabase/migrations/*_worker_catalog_search_key_grant.sql` | Thêm | Cấp `worker_role` quyền dùng `catalog_search_key` và schema `extensions` (BUG 5b.1 của giai đoạn test) |
| backend | `src/drugtime/modules/catalog/domain/medication.py` | Sửa | `CatalogStatus`, field mới trên DTO |
| backend | `src/drugtime/modules/catalog/domain/sync_run.py` | Sửa | Trạng thái mới, field duyệt |
| backend | `src/drugtime/modules/catalog/domain/removal_plan.py` | Thêm | Tính tập chuyển trạng thái, ngưỡng |
| backend | `src/drugtime/modules/catalog/repository.py` | Sửa | Upsert theo bảng chuyển trạng thái, áp dụng gỡ, run chờ duyệt |
| backend | `src/drugtime/modules/catalog/service.py` | Sửa | Nhánh vượt ngưỡng |
| backend | `src/drugtime/modules/catalog/api.py` | Sửa | `sync_if_due` bỏ qua `cho_duyet`; hàm cho module khác |
| backend | `src/drugtime/modules/catalog/application/*.py` | Sửa / thêm | Duyệt, từ chối, khôi phục, danh sách thuốc bị gỡ |
| backend | `src/drugtime/modules/catalog/adapters/outbound/sql_catalog.py` | Sửa | Đọc `catalog_status`; gỡ tay, khôi phục, danh sách bị gỡ, hàng chờ thông báo |
| backend | `src/drugtime/modules/catalog/adapters/outbound/sql_sync_runs.py` | Sửa | Field mới, duyệt, từ chối |
| backend | `src/drugtime/modules/catalog/adapters/inbound/http.py` | Sửa | Restore, approve, reject, 409 trigger |
| backend | `src/drugtime/modules/catalog/adapters/inbound/schemas.py` | Sửa | Schema theo contract |
| backend | `src/drugtime/modules/medication/domain/user_medication.py` | Sửa | Field mới trên `MedicationInfo`, `MedicationDetail` |
| backend | `src/drugtime/modules/medication/adapters/outbound/other_modules.py` | Sửa | Map field mới; gọi catalog cho hàng chờ |
| backend | `src/drugtime/modules/medication/adapters/outbound/sql_medication.py` | Sửa | Người bệnh đang dùng, đếm theo thuốc |
| backend | `src/drugtime/modules/medication/application/ports.py` | Sửa | Port mới |
| backend | `src/drugtime/modules/medication/application/list_removed_catalog_medications.py` | Thêm | Ghép trang thuốc bị gỡ với số đếm |
| backend | `src/drugtime/modules/medication/adapters/inbound/schemas.py` | Sửa | `CatalogMedicationSummary`, `CatalogMedicationDetail`, `from_view`, `from_info` |
| backend | `src/drugtime/modules/medication/adapters/inbound/admin_catalog_http.py` | Thêm | `GET /admin/catalog/removed-medications` |
| backend | `src/drugtime/modules/medication/api.py` | Sửa | Đăng ký router; hàm cho Worker |
| backend | `src/drugtime/modules/interaction/domain/food_evaluator.py` | Sửa | `MedicationSummary` thêm field |
| backend | `src/drugtime/modules/interaction/application/lookup_food_interactions.py` | Sửa | Truyền field mới |
| backend | `src/drugtime/modules/interaction/application/check_food_interactions.py` | Sửa | Truyền field mới |
| backend | `src/drugtime/modules/interaction/adapters/inbound/schemas.py` | Sửa | `FoodInteractionMedicationSummary` |
| backend | `src/drugtime/modules/adherence/domain/alert.py` | Sửa | Loại push, thân câu, dedupe key mới |
| backend | `src/drugtime/modules/adherence/application/notify_catalog_removals.py` | Thêm | Job tạo thông báo và gửi push |
| backend | `src/drugtime/modules/adherence/application/manage_notifications.py` | Sửa | Lọc theo loại |
| backend | `src/drugtime/modules/adherence/application/ports.py` | Sửa | Port mới |
| backend | `src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py` | Sửa | Tạo thông báo mới; truy vấn theo danh sách loại |
| backend | `src/drugtime/modules/adherence/adapters/outbound/other_modules.py` | Sửa | Adapter tới `medication.api` |
| backend | `src/drugtime/modules/adherence/adapters/inbound/http.py` | Sửa | Query `type`, enum, map `null` |
| backend | `src/drugtime/modules/adherence/api.py` | Sửa | Hàm `notify_catalog_removals` |
| backend | `src/drugtime/notification_gateway/fcm.py` | Sửa | `data.type` khi push có loại |
| backend | `src/drugtime/notification_gateway/mock.py` | Sửa | Khớp chữ ký nếu đổi |
| backend | `src/drugtime/runtime/job_runner.py` | Sửa | Bước `catalog_removal_alerts` |
| backend | `tests/unit/test_catalog_*.py` | Sửa / thêm | Cập nhật và test mới catalog |
| backend | `tests/unit/test_catalog_removal_*.py` | Thêm | Test ngưỡng, bảng chuyển trạng thái |
| backend | `tests/unit/test_admin_catalog_sync.py` | Sửa | Trạng thái mới |
| backend | `tests/unit/test_alert_dispatch.py` | Sửa | Payload loại mới |
| backend | `tests/unit/test_notification_http.py` | Sửa | Fake repo nhận tham số `types` |
| backend | `tests/unit/test_manage_notifications.py` | Sửa | Lọc theo loại |
| backend | `tests/unit/test_notify_catalog_removals.py` | Thêm | Job thông báo |
| backend | `tests/unit/test_contract_medication.py`, `tests/unit/test_medication_http.py`, `tests/unit/test_medication_use_cases.py` | Sửa | Field mới |
| backend | `tests/unit/test_food_interaction_*.py`, `tests/unit/test_interaction_catalog_use_cases.py`, `tests/unit/test_interaction_checks_api.py` | Sửa | Field mới |
| backend | `tests/unit/test_job_runner*.py` | Sửa / thêm | Bước tick mới |
| backend | `tests/integration/conftest.py` | Sửa | Fixture thuốc có `catalog_status` |
| backend | `tests/integration/test_catalog_*.py` | Sửa / thêm | Đồng bộ, admin, restore, duyệt |
| backend | `tests/integration/test_catalog_removal_*.py` | Thêm | AC1–AC12 |
| backend | `tests/integration/test_migration_catalog_removal.py` | Thêm | Migration, CHECK, grant |
| backend | `tests/integration/test_migration_notification_snapshot.py` | Sửa | Trigger snapshot loại mới |
| backend | `tests/integration/test_notification_access.py` | Sửa | Query `type`, PEP loại mới |
| backend | `tests/integration/test_medication_*.py`, `tests/integration/test_patient_medications_api.py`, `tests/integration/test_food_interactions_api.py`, `tests/integration/test_pep_access_log_matrix.py` | Sửa | Field mới trong response |
| backend | `scripts/export_openapi.py` | Sửa | Chỉ khi cần tham số đường dẫn ra để so contract (mục 10) |
| frontend | `mobile/lib/features/medication/domain/entities/medication.dart` | Sửa | `catalogStatus`, `catalogRemovedAt` |
| frontend | `mobile/lib/features/medication/data/models/medication_api_mapper.dart` | Sửa | Đọc field mới |
| frontend | `mobile/lib/features/medication/presentation/widgets/catalog_removal_banner.dart` | Thêm | Banner |
| frontend | `mobile/lib/features/medication/presentation/widgets/medication_card.dart` | Sửa | Gắn banner |
| frontend | `mobile/lib/features/medication/presentation/screens/medication_detail_screen.dart` | Sửa | Gắn banner |
| frontend | `mobile/lib/features/patient_monitor/presentation/widgets/cabinet_view.dart` | Sửa | Gắn banner cho người thân |
| frontend | `mobile/lib/core/notification/family_push_service.dart` | Sửa | Xử lý `catalog_removed` |
| frontend | `mobile/lib/features/medication/presentation/widgets/drug_info_sheet.dart` | Sửa | Banner trong chi tiết thuốc của người thân |
| frontend | `mobile/lib/core/notification/notification_service.dart` | Sửa | `showCatalogRemoved`: thông báo chung, payload không điều hướng |
| frontend | `mobile/lib/main.dart` | Sửa | Nối `showCatalogRemovedForeground` |
| frontend | `mobile/test/core/notification/notification_service_test.dart` | Sửa | Payload và tag thông báo thuốc bị gỡ |
| frontend | `mobile/test/features/medication/*.dart` | Sửa / thêm | Mapper, banner, card, detail |
| frontend | `mobile/test/features/patient_monitor/*.dart` | Sửa | Fixture và banner người thân |
| frontend | `mobile/test/core/notification/family_push_service_test.dart` | Sửa | Push loại mới |
| frontend | `admin/lib/api/catalog-sync-client.ts`, `admin/lib/api/catalog-sync.ts` | Sửa | Trạng thái mới, approve, reject |
| frontend | `admin/lib/api/medications.ts`, `admin/lib/types/medication.ts` | Sửa | Field mới, removed list, restore |
| frontend | `admin/lib/dashboard/metrics.ts` | Sửa | Đếm trạng thái mới |
| frontend | `admin/app/dashboard/scraper-logs/page.tsx`, `admin/app/dashboard/scraper-logs/sync-logs.module.css` | Sửa | Nút duyệt, từ chối, nhãn |
| frontend | `admin/app/styles/components.css`, `admin/app/styles/shell.css` | Sửa | Màu trạng thái mới |
| frontend | `admin/app/dashboard/removed-medications/**` | Thêm | Trang thuốc bị gỡ |
| frontend | `admin/app/api/session/catalog-sync/[id]/[action]/route.ts` | Thêm | Proxy duyệt/từ chối lần đồng bộ |
| frontend | `admin/app/api/session/medications/[id]/restore/route.ts` | Thêm | Proxy khôi phục thuốc |
| frontend | `admin/components/medications/RemovedMedicationTable.tsx` | Thêm | Bảng và nút khôi phục |
| frontend | `admin/components/layout/Sidebar.tsx` | Sửa | Link trang mới |
| frontend | `admin/scripts/catalog-removal.test.mjs` | Thêm | Test hàm thuần (nhãn, query) |
| tests | Không có | — | Test E2E dự án mới có `test_smoke.py`; test xuyên service đặt ở `backend/tests/integration` |

## 4. Checklist

- [ ] P1 [backend] Migration enum: `ALTER TYPE sync_status ADD VALUE 'cho_duyet'`, `'bi_tu_choi'`; `ALTER TYPE notification_type ADD VALUE 'thuoc_bi_go_khoi_danh_muc'`; `CREATE TYPE catalog_status`. File riêng, vì giá trị enum mới không dùng được trong cùng transaction — file: `supabase/migrations/*_catalog_removal_enums.sql` — AC: AC2, AC9 — xong khi: `supabase db reset` chạy không lỗi.
- [ ] P2 [backend] Migration trạng thái (chi tiết mục 6) — file: `supabase/migrations/*_catalog_removal_status.sql` — AC: AC2, AC4, AC9 — xong khi: reset sạch không lỗi; `test_migration_catalog_removal` pass.
- [ ] P3 [backend] Catalog domain và đọc: `CatalogStatus`; field mới không có mặc định trên `CatalogMedication`, `CatalogMedicationDetail`, `Medication`; mọi `SELECT` dựng các lớp này đọc `catalog_status`, `deleted_at`; schema HTTP catalog theo contract — file: `catalog/domain/medication.py`, `catalog/adapters/outbound/sql_catalog.py`, `catalog/adapters/inbound/schemas.py` — AC: AC2, AC3 — xong khi: unit catalog pass; tìm kiếm vẫn loại thuốc bị gỡ.
- [ ] P4 [backend] `removal_plan.py`: `plan_removals(active_refs, incoming)` trả hai tập; `exceeds_removal_threshold(n, active)` — file: `catalog/domain/removal_plan.py` — AC: AC1, AC9 — xong khi: unit test biên (500, 501, đúng 5%, `active = 0`, cả rút lẫn vắng) pass.
- [ ] P5 [backend] Repository và service đồng bộ: upsert chỉ ghi field mô tả và chuyển trạng thái theo bảng 1.2; `apply_removals(uow, source, {ref: status})` chỉ đụng dòng `active`; vượt ngưỡng thì `finish_run_pending`; bỏ `soft_delete_missing` — file: `catalog/repository.py`, `catalog/service.py` — AC: AC1, AC4, AC5, AC9 — xong khi: integration đồng bộ hai lần cùng dữ liệu giữ nguyên `deleted_at`; thuốc `admin_go` không bị khôi phục.
- [ ] P6 [backend] Duyệt, từ chối, chặn chạy mới:
  - `sql_sync_runs` đọc field mới;
  - `approve_sync_run`, `reject_sync_run` khóa dòng `FOR UPDATE`, sai trạng thái thì 409, ghi `reviewed_by`/`reviewed_at`;
  - `sync_if_due` bỏ qua khi có `cho_duyet`; trigger trả `409 sync_pending_review`;
  - route `approve`/`reject` đúng contract.
  
  — file: `catalog/adapters/outbound/sql_sync_runs.py`, `catalog/application/*.py`, `catalog/adapters/inbound/http.py`, `catalog/api.py`, `catalog/domain/sync_run.py` — AC: AC9, AC10 — xong khi: integration duyệt/từ chối/403/409 pass.
- [ ] P7 [backend] Admin gỡ tay và khôi phục: `soft_delete` đặt `admin_go`; `restore` theo 1.3 (409 với `rut_so_dang_ky`, 200 khi đã `active`) — file: `catalog/adapters/outbound/sql_catalog.py`, `catalog/application/*.py`, `catalog/adapters/inbound/http.py` — AC: AC5, AC11 — xong khi: integration restore pass.
- [ ] P8 [backend] Medication: `MedicationInfo`, `MedicationDetail` thêm field; adapter map; `UserMedication.from_view`, `PatientSchedule.from_view`, `CatalogMedicationSummary.from_info`, `CatalogMedicationDetail` trả field mới — file: `medication/domain/user_medication.py`, `medication/adapters/outbound/other_modules.py`, `medication/adapters/inbound/schemas.py` — AC: AC2, AC12 — xong khi: `GET /medications/{id}` của thuốc bị gỡ trả `catalog_status` đúng.
- [ ] P9 [backend] Danh sách thuốc bị gỡ cho admin: `catalog.api.list_removed_medications(uow, status, skip, limit)`; `sql_medication.active_patient_counts(uow, med_ids)` (`count(DISTINCT user_id)`); route `GET /admin/catalog/removed-medications` trong `admin_catalog_http.py`, đăng ký qua `medication.api` — file: các file medication và catalog ở bảng mục 3 — AC: AC11 — xong khi: integration đếm đúng, `catalog_status=active` trả 422, non-admin 403.
- [ ] P10 [backend] Interaction: `MedicationSummary` và `FoodInteractionMedicationSummary` thêm field; hai use case truyền từ catalog info — file: 4 file interaction ở bảng mục 3 — AC: AC2 — xong khi: unit food interaction pass; `pytest tests/interaction_scenarios` pass.
- [ ] P11 [backend] Job thông báo:
  - `medication.api.pending_catalog_removals(uow, limit)`, `mark_catalog_removal_notified(uow, med_id)` gọi `catalog.api`;
  - `medication.api.active_patients_of(uow, med_id)`;
  - `SqlNotifications.create_catalog_removal_alert(...)` với dedupe key mới;
  - `notify_catalog_removals.scan(uow, ...)` theo 1.4: bỏ người bệnh chờ xóa, người thân lấy từ `authorized_caregivers`.
  
  — file: `adherence/application/notify_catalog_removals.py`, `adherence/adapters/outbound/*.py`, `adherence/domain/alert.py`, `medication/api.py`, `medication/adapters/outbound/sql_medication.py`, `catalog/adapters/outbound/sql_catalog.py` — AC: AC4, AC6, AC7 — xong khi: unit với fake port: một thông báo mỗi người nhận, chạy lại không tạo thêm, thuốc `stopped` bị bỏ qua.
- [ ] P12 [backend] Gửi push sau commit: kiểm quyền lúc gửi (advisory lock `account-deletion:{patient}`, người bệnh hoặc `authorized_caregivers`); `job_runner.tick` thêm bước `catalog_removal_alerts`; `adherence.api.notify_catalog_removals` — file: `adherence/application/notify_catalog_removals.py`, `adherence/api.py`, `runtime/job_runner.py` — AC: AC6, AC7 — xong khi: unit rút consent giữa tạo và gửi thì không gửi; lỗi bước này không chặn các bước tick khác.
- [ ] P13 [backend] FCM: `Alert` thêm `data_type`; `build_fcm_payload` thêm `data.type` khi có; thân push người bệnh "Một thuốc trong danh sách của bạn có cập nhật danh mục quan trọng", người thân dùng câu chung — file: `adherence/domain/alert.py`, `notification_gateway/fcm.py`, `notification_gateway/mock.py` — AC: AC8 — xong khi: unit payload không có tên thuốc, có `type = catalog_removed`.
- [ ] P14 [backend] Hộp thư API: query `type` (mặc định loại cũ); `metadata`, `authorized_records`, `mark_as_read` nhận danh sách loại; `NotificationType` thêm giá trị; `about_patient_*` là `null` khi người nhận là người bệnh — file: `adherence/adapters/inbound/http.py`, `adherence/application/manage_notifications.py`, `adherence/adapters/outbound/sql_adherence.py` — AC: AC6 — xong khi: không có `type` thì kết quả giống trước; có `type` thì thấy loại mới; PEP vẫn ghi log.
- [ ] P15 [backend] Đối chiếu contract: chạy `scripts/export_openapi.py`, so các schema và path đã đổi với `api_contract/openapi.json` — file: không sửa (trừ ghi chú mục 10) — AC: tất cả — xong khi: không lệch tên field, kiểu, mã lỗi; log ở `evidence/implement-openapi-diff.log`.
- [ ] P16 [frontend] Mobile model: `Medication.catalogStatus` (enum `CatalogStatus` có giá trị `unknown` cho giá trị lạ), `catalogRemovedAt`; mapper đọc `medication.catalog_status` (thiếu field thì coi `active` cho tương thích fixture cũ) — file: `mobile/lib/features/medication/domain/entities/medication.dart`, `mobile/lib/features/medication/data/models/medication_api_mapper.dart` — AC: AC13 — xong khi: `medication_api_mapper_test` pass với 4 trạng thái và giá trị lạ.
- [ ] P17 [frontend] Banner: `CatalogRemovalBanner(medication)` chỉ hiện khi `isActive` và `catalogStatus != active`; gắn vào `MedicationCard`, `MedicationDetailScreen`, `CabinetView`, `DrugInfoSheet` — file: `mobile/lib/features/medication/presentation/widgets/catalog_removal_banner.dart`, `medication_card.dart`, `medication_detail_screen.dart`, `drug_info_sheet.dart`, `mobile/lib/features/patient_monitor/presentation/widgets/cabinet_view.dart` — AC: AC13 — xong khi: widget test 2 mức nội dung, ẩn khi `stopped` hoặc `active`, hiện trong tủ thuốc và sheet chi tiết của người thân.
- [ ] P18 [frontend] Push: `receive` xử lý `type == 'catalog_removed'`: đang mở app thì gọi `showCatalogRemovedForeground`, nối tới `NotificationService.showCatalogRemoved` (payload `catalog_removed:<id>`, app không điều hướng theo payload này); `offerData` bỏ qua — file: `mobile/lib/core/notification/family_push_service.dart`, `mobile/lib/core/notification/notification_service.dart`, `mobile/lib/main.dart` — AC: AC6 — xong khi: test push service và notification service pass; bấm thông báo không mở màn cảnh báo người thân.
- [ ] P19 [frontend] Admin đồng bộ: `SYNC_STATUSES` thêm `cho_duyet` ("Chờ duyệt"), `bi_tu_choi` ("Bị từ chối"); hiển thị `pending_removal_count`; nút "Duyệt", "Từ chối" (nhập lý do 1–500 ký tự) trên trang Nhật ký đồng bộ; xử lý 409; `metrics.ts` đếm trạng thái mới — file: `admin/lib/api/catalog-sync*.ts`, `admin/lib/dashboard/metrics.ts`, `admin/app/dashboard/scraper-logs/*`, `admin/app/styles/*.css`, `admin/app/api/session/catalog-sync/[id]/[action]/route.ts` — AC: AC10 — xong khi: `npm run lint`, `npm test` pass.
- [ ] P20 [frontend] Admin thuốc bị gỡ: trang `/dashboard/removed-medications` có bộ lọc lý do, cột số người bệnh, nút khôi phục (ẩn với `rut_so_dang_ky`), link sidebar — file: `admin/app/dashboard/removed-medications/**`, `admin/components/medications/RemovedMedicationTable.tsx`, `admin/lib/api/medications.ts`, `admin/lib/types/medication.ts`, `admin/components/layout/Sidebar.tsx`, `admin/app/api/session/medications/[id]/restore/route.ts` — AC: AC11 — xong khi: lint và test pass; kiểm tay trên trình duyệt với API local.
- [ ] P22 [backend] Migration cấp quyền cho `worker_role` (mục 6, file 3): `GRANT USAGE ON SCHEMA extensions TO worker_role`; `GRANT EXECUTE ON FUNCTION public.catalog_search_key(text) TO worker_role`. Không sửa migration cũ — file: `supabase/migrations/*_worker_catalog_search_key_grant.sql` — AC: AC4, AC6, AC7, AC10 — xong khi: `supabase db reset` sạch không lỗi; `test_catalog_removal_alerts.py`, `test_catalog_removal_sync.py`, `test_catalog_removal_review.py`, `test_migration_catalog_removal.py` pass với kết nối `worker_role` thật (không cấp quyền tạm bằng tay).
- [ ] P21 [backend] Chạy đủ bộ test và kiểm cuối: `ruff check .`, `pytest tests/unit tests/architecture`, `pytest tests/interaction_scenarios`; `flutter test --reporter failures-only`; `npm run lint && npm test` — AC: tất cả — xong khi: log trong `evidence/implement-*.log`.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `tests/unit/test_catalog_removal_plan.py::test_threshold_boundaries` (500/501, 5%, `active = 0`) | AC9 | backend |
| `tests/unit/test_catalog_removal_plan.py::test_withdrawn_and_missing_both_count` | AC9 | backend |
| `tests/unit/test_catalog_sync.py::test_over_threshold_finishes_pending_without_removal` | AC9 | backend |
| `tests/unit/test_catalog_crud.py::test_soft_delete_sets_admin_go`, `test_restore_rules` | AC5, AC11 | backend |
| `tests/unit/test_notify_catalog_removals.py::test_one_alert_per_recipient`, `test_rerun_is_idempotent`, `test_stopped_medication_skipped`, `test_pending_deletion_patient_skipped` | AC4, AC6 | backend |
| `tests/unit/test_notify_catalog_removals.py::test_dispatch_rechecks_permission` | AC7 | backend |
| `tests/unit/test_alert_dispatch.py::test_catalog_removed_payload_is_generic` | AC8 | backend |
| `tests/unit/test_manage_notifications.py::test_default_types_unchanged`, `test_self_notification_maps_null_patient` | AC6 | backend |
| `tests/unit/test_medication_http.py::test_user_medication_has_catalog_status` | AC2 | backend |
| `tests/unit/test_job_runner*.py::test_catalog_removal_step_failure_isolated` | AC6 | backend |
| `test/features/medication/medication_api_mapper_test.dart` (4 trạng thái, giá trị lạ, thiếu field) | AC13 | frontend |
| `test/features/medication/catalog_removal_banner_test.dart` (2 mức, ẩn khi `stopped` hoặc `active`) | AC13 | frontend |
| `test/features/medication/medication_detail_readonly_banner_test.dart` | AC12, AC13 | frontend |
| `test/core/notification/family_push_service_test.dart::catalog_removed` | AC6 | frontend |
| `admin/scripts/catalog-removal.test.mjs` (nhãn trạng thái, query removed list, ẩn restore với `rut_so_dang_ky`) | AC10, AC11 | frontend |

### Tích hợp

Đặt trong `backend/tests/integration`, chạy với Supabase local.

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| `test_catalog_removal_sync.py::test_withdrawn_keeps_schedule_and_reminders` | AC1 | `reminder_context` vẫn không `deleted`; lịch, `reminder_enabled` không đổi |
| `test_catalog_removal_sync.py::test_status_by_reason` | AC2 | Ba lý do |
| `test_catalog_removal_sync.py::test_removed_medication_cannot_be_added` | AC3 | 404 với `client_uuid` mới, replay với `client_uuid` cũ |
| `test_catalog_removal_sync.py::test_repeat_sync_keeps_removed_at_and_no_new_alert` | AC4 | Đồng bộ hai lần, chạy job hai lần |
| `test_catalog_removal_sync.py::test_admin_removed_not_restored_by_sync` | AC5 | |
| `test_catalog_removal_alerts.py::test_patient_and_eligible_caregivers_get_one_alert` | AC6 | Người bệnh và người thân hợp lệ; thuốc `stopped` không nhận |
| `test_catalog_removal_alerts.py::test_revoked_caregiver_gets_nothing` | AC7, kịch bản "rút consent rồi gửi ngay" | Rút consent trước khi job chạy |
| `test_catalog_removal_alerts.py::test_notifications_default_filter_and_type` | AC6 | `GET /notifications` có và không có `type` |
| `test_catalog_removal_review.py::test_sync_over_threshold_goes_pending` | AC9 | Không thuốc nào bị gỡ, không có thông báo |
| `test_catalog_removal_review.py::test_approve_reject_pending_run` | AC10 | Duyệt gỡ và báo; từ chối không gỡ; non-admin 403; duyệt lần hai 409; trigger 409 |
| `test_catalog_removal_admin.py::test_removed_list_and_restore` | AC11 | Số đếm, 409 với `rut_so_dang_ky`, restore lặp 200 |
| `test_catalog_removal_admin.py::test_linked_patient_medications_access` | AC12, kịch bản "truy cập chéo → 403 + `denied`" | Người thân hợp lệ có dòng `allowed`; không liên kết trả 403 và `denied` |
| `test_migration_catalog_removal.py` | Schema | CHECK, backfill, index, `api_role` chỉ UPDATE cột được cấp trên `catalog_sync_runs`, trigger snapshot cho loại mới |
| `test_migration_catalog_removal.py::test_worker_role_can_mark_removal_notified` | Schema, AC6, AC10 | `worker_role` có EXECUTE `catalog_search_key` và USAGE schema `extensions`; đã viết ở giai đoạn test, đang fail đúng lỗi này |
| `backend/tests/interaction_scenarios` (toàn bộ) | Vùng tương tác thuốc | DTO interaction đổi |

AC14 kiểm tay trên thiết bị thật: thuốc bị gỡ, bấm ngừng thuốc, banner mất, local notification của thuốc bị hủy.

## 6. Migration

Theo `wf-db-migration`. Hai file mới, không sửa migration cũ.

**File 1 `*_catalog_removal_enums.sql`**

- `ALTER TYPE sync_status ADD VALUE IF NOT EXISTS 'cho_duyet'`, `'bi_tu_choi'`.
- `ALTER TYPE notification_type ADD VALUE IF NOT EXISTS 'thuoc_bi_go_khoi_danh_muc'`.
- `CREATE TYPE catalog_status AS ENUM ('active', 'rut_so_dang_ky', 'khong_con_trong_nguon', 'admin_go')`.

**File 2 `*_catalog_removal_status.sql`** (một transaction)

- `medications`:
  - `ADD COLUMN catalog_status catalog_status NOT NULL DEFAULT 'active'`, `ADD COLUMN removal_notified_at timestamptz`.
  - Backfill dòng đã có `deleted_at`: `catalog_status = CASE WHEN source IS NULL THEN 'admin_go' ELSE 'khong_con_trong_nguon' END`, `removal_notified_at = deleted_at`. Không gửi push hàng loạt khi deploy; người dùng vẫn thấy banner (Q1).
  - `CHECK ((catalog_status = 'active') = (deleted_at IS NULL))`, `CHECK (removal_notified_at IS NULL OR deleted_at IS NOT NULL)`.
  - Index `medications_removal_pending_idx ON medications (id) WHERE deleted_at IS NOT NULL AND removal_notified_at IS NULL`; index `medications_removed_idx ON medications (deleted_at DESC, id DESC) WHERE deleted_at IS NOT NULL`.
- `user_medications`: index `user_medications_active_by_catalog_idx ON user_medications (medication_id, user_id) WHERE deleted_at IS NULL AND ended_at IS NULL`, cho job thông báo và số đếm.
- `catalog_sync_runs`:
  - Thêm `pending_removals jsonb`, `pending_removal_count integer CHECK (pending_removal_count >= 0)`, `reviewed_by uuid REFERENCES users(id) ON DELETE SET NULL`, `reviewed_at timestamptz`, `review_note text CHECK (review_note IS NULL OR char_length(review_note) BETWEEN 1 AND 500)`.
  - `CHECK (status <> 'cho_duyet' OR pending_removals IS NOT NULL)`.
  - `DROP INDEX catalog_sync_runs_one_running_idx`; `CREATE UNIQUE INDEX catalog_sync_runs_one_open_idx ON catalog_sync_runs (source) WHERE status IN ('dang_chay', 'cho_duyet')`. CHECK `(status = 'dang_chay') = (finished_at IS NULL)` giữ nguyên: `cho_duyet` có `finished_at`.
- Grant:
  - `GRANT UPDATE (status, reviewed_by, reviewed_at, review_note) ON catalog_sync_runs TO api_role`;
  - `worker_role` đã có UPDATE trên `catalog_sync_runs` và `medications` ở mức bảng, nhưng **không đủ**: index biểu thức trên `medications` gọi `catalog_search_key` nên cần file 3 bên dưới; `api_role` đã có UPDATE `medications`;
  - policy `FOR ALL` cho `api_role` trên `catalog_sync_runs` đã có từ vòng lặp schema v11, không thêm policy;
  - không bảng mới nên không cần bật RLS thêm.
- `CREATE OR REPLACE FUNCTION require_notification_event_snapshot()`: loại `thuoc_bi_go_khoi_danh_muc` vẫn bắt buộc `medication_name`, không bắt `scheduled_at`; các loại khác giữ nguyên như bản 20261119104405.

**File 3 `*_worker_catalog_search_key_grant.sql`** (một transaction, thêm sau giai đoạn test)

- `GRANT USAGE ON SCHEMA extensions TO worker_role`.
- `GRANT EXECUTE ON FUNCTION public.catalog_search_key(text) TO worker_role`.
- Lý do: migration `20261002101033_catalog_search_unaccent.sql` chỉ cấp hai quyền này cho `api_role`. Hàm là `SECURITY INVOKER` nên mọi INSERT/UPDATE `medications` bằng `worker_role` (đồng bộ danh mục, `apply_removals`, `mark_notified`) lỗi `permission denied for function catalog_search_key`, rồi `permission denied for schema extensions` (xác nhận bằng cấp tạm và thu hồi, `evidence/test-diagnostic-with-grant.log`).
- Quyền tối thiểu: không cấp thêm gì trên bảng; `unaccent` đã `EXECUTE` cho PUBLIC theo mặc định của extension.

**Kiểm:**

- `cd backend && supabase db reset` từ DB sạch, log ở `evidence/implement-db-reset.log`;
- `test_migration_catalog_removal.py`: CHECK từ chối `deleted_at` có giá trị mà trạng thái `active`; `api_role` không UPDATE được `records_inserted`; trigger nhận loại mới không có `scheduled_at` nhưng từ chối khi thiếu `medication_name`.

**Phát sinh:** tài liệu schema/ERD trong `docs` cần cập nhật (mục 10).

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| superproject | `feat/adhoc-20261210-catalog-withdrawn-warning` (đã tạo) |
| api_contract | `feat/adhoc-20261210-catalog-withdrawn-warning` (đã tạo, chưa commit) |
| backend | `feat/adhoc-20261210-catalog-withdrawn-warning`, tạo từ `origin/main` (8ff6a0d). Checkout hiện tại `fix/adhoc-20261209-interaction-warning-missing` đã merge vào main. |
| frontend | `feat/adhoc-20261210-catalog-withdrawn-warning`, tạo từ `origin/main`. Checkout hiện tại `feat/notification-inbox-redesign` chưa merge; không làm trên nhánh đó. |

## 8. Rủi ro

- **Ngưỡng tính sai thì vẫn gỡ hàng loạt.** Giảm thiểu: tính cả rút số đăng ký lẫn vắng mặt trước khi ghi; test biên; vượt ngưỡng thì không áp dụng chuyển trạng thái nào.
- **Thay đổi đồng bộ trên bảng `medications` đang có dữ liệu thật.** Backfill chỉ chạm dòng đã có `deleted_at`. CHECK mới có thể làm hỏng đường code còn sót; giảm thiểu: grep mọi `deleted_at =`/`SET deleted_at` trong backend (hiện có `repository.py`, `sql_catalog.py`), và test integration đồng bộ.
- **Gửi thông báo sai người** (Critical nếu lộ dữ liệu sức khỏe). Giảm thiểu: dùng lại `authorized_caregivers`, kiểm lại lúc gửi, push không có tên thuốc, hộp thư vẫn qua PEP.
- **Push hàng loạt khi deploy.** Backfill `removal_notified_at = deleted_at`.
- **Vùng tương tác thuốc.** Chỉ đổi DTO hiển thị, không đổi engine; chạy `tests/interaction_scenarios`.
- **Quyền `worker_role` thiếu (đã xảy ra).** Cấp thêm hai quyền hẹp ở P22; test dùng kết nối `worker_role` thật nên thiếu quyền khác ở các đường UPDATE khác sẽ lộ ngay. Lỗi đồng bộ qua Worker có từ trước task (từ 2026-10-02): sau khi sửa, đồng bộ danh mục chạy bằng `worker_role` hoạt động lại; cần báo người triển khai.
- **Ranh giới module.** Không thêm quan hệ import mới (`adherence → medication → catalog` đều có sẵn); chạy `pytest tests/architecture`.
- **Hiệu năng.** Job thông báo chạy mỗi tick; truy vấn hàng chờ dùng index một phần nên rẻ khi không có gì. Số đếm admin dùng index `(medication_id, user_id)`.
- **Client.** App cũ bỏ qua push loại mới (đã kiểm code). Admin Web phải phát hành cùng backend vì có trạng thái đồng bộ mới.
- **Xung đột nhánh frontend.** Nhánh hộp thư đang dở sửa `notification_inbox`; task này không chạm thư mục đó.

## 9. Câu hỏi mở

```
Q1 [không chặn] Thuốc đã bị gỡ trước khi deploy (backfill) có gửi thông báo không?
- Ảnh hưởng: số push lúc deploy; người dùng thuốc cũ đã bị gỡ có được báo chủ động không.
- Lựa chọn: (A) không gửi, chỉ hiện banner; (B) gửi một lần cho tất cả.
- Giả định mặc định: A. Backfill `removal_notified_at = deleted_at`.

Q2 [không chặn] Hiện loại thông báo mới trong hộp thư của app?
- Ảnh hưởng: phạm vi mobile; xung đột với nhánh `feat/notification-inbox-redesign`.
- Lựa chọn: (A) task này không hiện, chỉ banner và push; hộp thư làm sau khi nhánh redesign merge; (B) làm luôn.
- Giả định mặc định: A. API vẫn lưu và trả loại mới qua `type`, nên AC6 kiểm ở mức API.
```

## 10. Phát sinh

- Q2 của `02-contract.md` (app cũ lỗi khi mở push loại mới) có bằng chứng là không xảy ra: `family_push_service.dart:127,155` bỏ qua push có `data.type`. Không cần sửa contract.
- `backend/scripts/export_openapi.py` ghi ra `../api-contract/openapi.json`, trong khi submodule tên `api_contract` (TODO đã ghi trong `AGENTS.md`). P15 chỉ dùng output để so, không sửa script trừ khi cần tham số đường dẫn ra; nếu sửa thì đã có trong bảng mục 3.
- Tài liệu schema/ERD trong `docs` cần thêm cột và enum mới; ngoài phạm vi task.
- `scope.py --stage plan` báo 26 file ngoài phạm vi:
  - `api_contract/README.md`, `api_contract/openapi.json`: sản phẩm của giai đoạn contract đã duyệt, chưa commit; commit trên nhánh task thì hết.
  - Còn lại là thay đổi chưa commit có sẵn trước phiên (`AGENTS.md`, `.agents/core.md`, `DEMO_SCRIPT.md`, `ON_TAP_BAO_VE.md`, `07_Final_Docs/*`, `docs/.../Test_Cases.xlsx`). Cần commit ở nhánh khác hoặc stash trước giai đoạn implement.
- Chưa có unit test cho `job_runner`; P12 thêm file mới theo glob `tests/unit/test_job_runner*.py`.
- Submodule `frontend` đang ở nhánh `feat/notification-inbox-redesign` chưa merge. Implement phải chuyển sang nhánh task từ `origin/main` (cần người dùng đồng ý, vì đổi checkout của submodule).
- Mở lại plan trong lúc implement (2026-12-10, người dùng đồng ý). Bổ sung:
  - `drug_info_sheet.dart`: người thân xem chi tiết thuốc qua sheet này, không qua `MedicationDetailScreen` (giả định `readOnly` ban đầu sai). Cần để AC13 phủ người thân.
  - `notification_service.dart`, `main.dart`, `notification_service_test.dart`: hiện thông báo lúc app mở mà không mở nhầm màn cảnh báo người thân (P18).
  - `admin/app/api/session/catalog-sync/[id]/[action]/route.ts`, `admin/app/api/session/medications/[id]/restore/route.ts`: trình duyệt chỉ gọi backend qua proxy Next.js (P19, P20).
  - `backend/tests/unit/test_notification_http.py`: fake repo phải nhận tham số `types` mới (P14).
  - Checkout `frontend` đang thuộc task `adhoc-20261210-interaction-warning-tts`; phần frontend làm trong worktree `.claude/worktrees/frontend-catalog-removal` cùng nhánh task. `scope.py` đọc checkout chính nên không thấy file trong worktree.
- Mở lại plan lần 2 (sau giai đoạn test, 2026-12-10): `05-test-report.md` mục 5b.1 (High). Thêm migration thứ ba cấp quyền cho `worker_role` (bảng mục 3, P22, mục 6). Giả định ban đầu "`worker_role` đã đủ quyền trên `medications`" sai vì thiếu quyền trên hàm trong index biểu thức.
- Tài liệu lệch: AC3 trong `01`/`02` ghi 404 `CATALOG_NOT_FOUND`; OpenAPI và backend trả 422 `catalog_medication_not_found`. Test khẳng định theo OpenAPI. Không sửa artifact đã duyệt; đề xuất sửa câu chữ ở lần reopen requirement/contract tiếp theo.
- Môi trường test: `npx --no-install supabase` đòi bản 3.6.0 chưa tải về nên 162 test bị skip ở lần chạy cuối; dùng CLI 3.5.0 trong cache npx (`D:/Chuyen-tu-o-C/npm-cache/_npx/aa8e5c70f9d8d161/node_modules/.bin/supabase`) để reset DB.

## Bước tiếp theo

- Đang chờ: người duyệt (plan mở lại lần 2 để thêm migration quyền `worker_role`, xem mục 10).
- Việc cần làm: duyệt bằng `python .agents/scripts/gate.py approve adhoc-20261210-catalog-withdrawn-warning plan`, rồi `gate.py reopen adhoc-20261210-catalog-withdrawn-warning implement` để làm P22 (04 đang `approved`, cần mở lại), sau đó chạy lại giai đoạn test.
- Cập nhật lần cuối: 2026-12-10, Claude Code
