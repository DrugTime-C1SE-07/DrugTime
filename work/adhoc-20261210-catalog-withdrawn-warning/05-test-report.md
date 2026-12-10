---
task: adhoc-20261210-catalog-withdrawn-warning
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 21:33 +0700
content_hash: sha256:2753a14e653220bc
inputs:
  01-requirement.md: sha256:f760fbb8014c688c
  02-contract.md: sha256:8096b608c9587adb
  03-plan.md: sha256:1de57559220936d9
  04-impl-notes.md: sha256:7f312f3bb79b1638
---

# adhoc-20261210-catalog-withdrawn-warning · Test tích hợp

## 1. Môi trường

- Chuẩn bị: `cd backend && supabase db reset` (Supabase CLI 3.5.0 từ cache npx, vì `npx --no-install supabase` đòi bản 3.6.0 chưa tải về) → `evidence/test-db-reset.log`, exit 0. Postgres local `127.0.0.1:54322`, Redis local.
- Nhánh vùng test tích hợp: `backend` `feat/adhoc-20261210-catalog-withdrawn-warning`. Thay đổi chưa commit.
- Mobile: worktree `.claude/worktrees/frontend-catalog-removal` (nhánh `feat/adhoc-20261210-catalog-withdrawn-warning`).
- File test case tổng: worktree `.claude/worktrees/docs-catalog-removal`, nhánh `feat/adhoc-20261210-catalog-withdrawn-warning` tạo từ `origin/main` (`2371ff7`). Checkout `docs` chính đang ở nhánh task TTS nên không đụng vào.
- Job cảnh báo chạy bằng kết nối `worker_role` thật (fixture `role_engines`), giống Worker production (`.env.worker.production` dùng `worker_role`).

## 2. Kết quả theo tiêu chí chấp nhận

Log từng test: `evidence/test-catalog-removal-verbose.log` (28 test, 28 pass, chạy sau P22). Trùng với lần chạy toàn bộ trong `evidence/test-integration.log`. Vòng 1 (trước P22): 22 pass, 6 fail, log `evidence/test-catalog-removal-verbose-run1.log`.

| AC | Test | Kết quả |
|---|---|---|
| AC1 | `test_catalog_removal_sync.py::test_withdrawn_keeps_schedule_and_reminders__AC1_AC2` | pass |
| AC2 | `test_withdrawn_keeps_schedule_and_reminders__AC1_AC2`, `test_status_by_reason__AC2` | pass |
| AC3 | `test_removed_medication_cannot_be_added__AC3` | pass (422, xem 5b.2) |
| AC4 | `test_repeat_sync_keeps_removed_at_and_no_new_alert__AC4` | pass (sửa ở P22) |
| AC5 | `test_admin_removed_not_restored_by_sync__AC5` | pass |
| AC6 | `test_catalog_removal_alerts.py::test_patient_and_eligible_caregivers_get_one_alert__AC6_AC8`, `test_notifications_default_filter_and_type__AC6` | pass (sửa ở P22) |
| AC7 | `test_revoked_caregiver_gets_nothing__AC7` | pass (sửa ở P22) |
| AC8 | Phần tích hợp nằm trong test AC6 (body không có tên thuốc, `data_type = catalog_removed`): pass. Unit test backend và mobile đã pass ở implement. | pass (tích hợp) / manual: Pending |
| AC9 | `test_catalog_removal_review.py::test_sync_over_threshold_goes_pending__AC9` | pass |
| AC10 | `test_approve_removes_and_alerts__AC10` | pass (sửa ở P22) |
| AC10 | `test_reject_keeps_catalog_and_records_reason__AC10`, `test_unknown_run_is_404__AC10`, `test_pending_run_blocks_manual_and_scheduled_sync__AC10` | pass |
| AC11 | `test_catalog_removal_admin.py::test_removed_list_counts_patients_and_restores__AC11` | pass |
| AC12 | `test_caregiver_view_has_status_and_audit__AC12` | pass |
| AC13 | Widget test mobile (`catalog_removal_banner_test.dart`, `notification_service_test.dart`, `family_push_service_test.dart`): 29 pass, `evidence/test-mobile-catalog-removal.log`. Kiểm trên thiết bị: Pending. | pass (widget) / manual: Pending |
| AC14 | manual | Pending |
| Schema | `test_migration_catalog_removal.py`: 13 pass (backfill khi chạy lại migration, CHECK, index, quyền cột `api_role`, trigger snapshot, quyền `worker_role`) | pass (sửa ở P22) |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Truy cập chéo patient không liên kết → 403 + dòng `denied` | `test_caregiver_view_has_status_and_audit__AC12` | pass |
| Rút consent ngay trước khi gửi → không nhận | `test_revoked_caregiver_gets_nothing__AC7` | pass (sửa ở P22) |
| Gửi lại cùng `client_uuid` → một bản ghi | `test_removed_medication_cannot_be_added__AC3` (replay trả đúng id cũ); `test_medication_idempotency.py::test_replay_after_catalog_soft_delete_still_returns_medication` | pass |
| Job cảnh báo chạy lại không gửi trùng | `test_repeat_sync_keeps_removed_at_and_no_new_alert__AC4`, `…__AC6_AC8` (lần chạy 2) | pass (sửa ở P22) |
| Quy tắc tương tác không đổi → `sample_patient_scenarios` vẫn đúng | `tests/interaction_scenarios` trong lần chạy toàn bộ | pass |
| Schema chạy lại từ DB sạch | `supabase db reset` + `test_replay_backfills_removed_rows_and_keeps_active` | pass |

## 4. Toàn bộ bộ test tích hợp

- Lệnh: `cd backend && supabase db reset && pytest tests/integration tests/interaction_scenarios -q -p no:cacheprovider -rfEX` (Supabase CLI 3.5.0 từ cache npx; reset sau khi có migration P22).
- Kết quả vòng 2: **13 failed, 1637 passed, 162 skipped, 1 xpassed, 6 errors**, 713 giây. Log: `evidence/test-integration.log`. Vòng 1 (trước P22): 19 failed, 1631 passed, `evidence/test-integration-run2.log`; lần chạy đầu trước khi sửa test cũ: 50 failed, `evidence/test-integration-run1.log`.
- Test của task: không còn fail (28/28, kể cả 6 test trước đây fail do quyền `worker_role`).
- 13 fail và 6 error còn lại là lỗi có sẵn, không do task. Đã chạy lại cùng các file trên mã gốc (worktree `backend` ở `8ff6a0d` = merge-base với `main`, `PYTHONPATH` trỏ vào worktree, `api_contract` ở con trỏ superproject `b998b0a`): cùng fail. Log: `evidence/test-integration-baseline.log`.
  - `test_alert_dispatch_api` ×3, `test_deletion_creation_flow` ×3, `test_dose_confirmation_api` ×1, `test_food_interaction_checks_api` ×1 (cùng dòng 296), `test_email_change_flow` ×6 error (`deletion_http has no attribute get_settings`).
  - `test_notification_access`, `test_migration_notification_snapshot`, `test_notification_snapshot_flow`: so tập field với schema `NotificationItem` cũ, trong khi response theo `NotificationItemOut` (có thêm `medication_name`, `scheduled_at`). Hai schema này giống hệt nhau trước và sau task.
  - `test_catalog_sync_trigger_api` ×2: test chèn lượt `dang_chay` với `started_at = 2040-01-01` rồi dọn bằng `finished_at = now()`, vi phạm CHECK `finished_at >= started_at` có từ `rebuild_schema_v11`.
- 162 skip do môi trường: fixture của `test_auth_flow`, `test_mobile_login` và một số file khác gọi `npx --no-install supabase status`, lệnh này lỗi vì npx đòi `supabase@3.6.0`. Các file này fail sẵn ở baseline và task không chạm vào, nên vòng này không có tín hiệu từ chúng.
- XPASS `test_dose_confirmation_api.py::test_post_doses_batch_requires_authentication__AC9`: không thuộc task.
- `scope.py --stage test` (`evidence/test-scope.log`): mọi file `backend/tests/integration/*` đều `[OK]`. 64 dòng `[NGOÀI]` là thay đổi chưa commit của giai đoạn implement đã duyệt (code backend, migration, unit test, contract, submodule khác). Giai đoạn test không sửa file nào trong số đó.

### Test cũ đã sửa theo thay đổi của task (không nới khẳng định)

| File | Lý do | Cách sửa |
|---|---|---|
| `conftest.py` (`catalog_medication(deleted=True)`), `test_adherence_history_api.py`, `test_catalog_index.py`, `test_food_interactions_api.py`, `test_medication_api.py`, `test_medication_idempotency.py` | CHECK mới `medications_catalog_status_matches_deleted_at`: gỡ mềm phải kèm `catalog_status`. Đã grep: mọi chỗ ghi `deleted_at` trong code sản phẩm (`sql_catalog.py:307`, `:327`, `repository.py:45`, `:178`) đều set kèm `catalog_status`, nên chỉ fixture test ghi thiếu. | Fixture set `catalog_status='admin_go'` và `removal_notified_at` cùng lúc với `deleted_at`, coi như gỡ cũ đã báo (giống backfill của migration). Khôi phục thì set lại `active` và NULL. |
| `test_catalog_medication_detail.py`, `test_medication_api.py`, `test_food_interactions_api.py`, `test_catalog_search.py` | Contract đã duyệt (`02`, dòng `CatalogMedicationSummary`) thêm `catalog_status`, `catalog_removed_at` bắt buộc cho mọi response nhúng schema này, kể cả `FoodInteractionMedicationResult` và `CatalogMedicationList`. | Thêm 2 field vào tập field kỳ vọng, vẫn so khớp chính xác. |
| `test_medication_api.py::test_get_shows_soft_deleted_catalog_name`, `test_medication_idempotency.py::test_replay_after_catalog_soft_delete_still_returns_medication` | Theo AC2/AC3, thuốc đã gỡ trả `catalog_status` hiện tại thay vì ảnh chụp lúc tạo. | Khẳng định `catalog_status = admin_go`, `catalog_removed_at` khác null; các field còn lại vẫn so bằng. |
| `test_catalog_index.py` | `CatalogMedication` có 2 field keyword bắt buộc mới. | Truyền `catalog_status="active", catalog_removed_at=None`. |
| `test_catalog_sync_logging.py` | Test AC5 cũ gửi danh sách đầy đủ thiếu các thuốc test trước để lại, nên ngưỡng QD-36 chuyển lượt sang `cho_duyet` (đúng AC9). `FailAfterWriteRepository` chỉ ghi đè `finish_run`, nên không raise và lượt chờ duyệt chặn các test sau. | Fixture đóng cả lượt `cho_duyet`; `FailAfterWriteRepository` ghi đè thêm `finish_run_pending`. |

## 5. Bộ test case Excel

- Spec: `testcases.json` (sinh bằng `scratch/build_testcases.py`; Pass/Fail lấy từ `evidence/test-catalog-removal-verbose.log`, script assert trùng với danh sách fail của `evidence/test-integration.log`) · File task: `testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`, ghi trên worktree `.claude/worktrees/docs-catalog-removal` (nhánh `feat/adhoc-20261210-catalog-withdrawn-warning`, chưa commit).
- Log: vòng 1 `evidence/testcase-xlsx.log`; vòng 2 (sau P22) `evidence/testcase-xlsx-run2.log`: validate, build, merge exit 0.
- Vòng 2 merge in 6 `CẢNH BÁO` (`TC-CATRM-04, 06, 07, 08, 10, 16`: file đích `Fail`, spec `Pass`). Các `Fail` đó do chính lần merge vòng 1 của phiên này ghi, chưa ai sửa tay; spec lấy từ lần chạy mới nhất nên script đã ghi `Pass`. Cần người duyệt biết, không có kết quả của tester nào bị ghi đè.

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Cảnh báo thuốc bị gỡ khỏi danh mục (CATRM) | 25 | 22 | 0 | 3 |

- Test case `Pending` cần người chạy trên thiết bị thật: `TC-CATRM-23` (banner cho người bệnh và người thân, AC13), `TC-CATRM-24` (ngừng thuốc làm mất banner, hủy nhắc, AC14), `TC-CATRM-25` (push foreground/màn hình khóa và mở đúng thuốc, AC8). Push đã gửi được sau P22 (kiểm bằng test tích hợp với `worker_role`); còn FCM thật cần thiết bị.
- Bug đã ghi vào Bug Report: không còn (vòng 1 có 6 dòng cùng nguyên nhân 5b.1, đã sửa).

## 5b. Lỗi sản phẩm tìm thấy

### 5b.1 [High, đã sửa ở P22] `worker_role` không ghi được bảng `medications`, job cảnh báo thuốc bị gỡ không gửi gì

- **Phát hiện ở vòng 1:** 6 test fail (`test_worker_role_can_mark_removal_notified`, `…__AC6_AC8`, `…__AC7`, `…filter_and_type__AC6`, `…__AC4`, `test_approve_removes_and_alerts__AC10`) với `psycopg.errors.InsufficientPrivilege: permission denied for function catalog_search_key`.
- **Nguyên nhân:** migration `20261002101033_catalog_search_unaccent.sql` chỉ cấp EXECUTE `catalog_search_key(text)` và USAGE schema `extensions` cho `api_role`; index biểu thức trên `medications` gọi hàm này nên mọi INSERT/UPDATE bằng `worker_role` lỗi. Lỗi gốc có từ 2026-10-02 (đồng bộ danh mục chạy trên Worker cũng bị), task này thêm tác động lên AC4, AC6, AC7, AC10.
- **Sửa:** reopen plan và implement; migration `20261210120000_worker_catalog_search_key_grant.sql` (P22).
- **Xác nhận ở vòng 2:** sau `supabase db reset`, 28/28 test của task pass với kết nối `worker_role` thật; toàn bộ bộ tích hợp không còn fail nào do task. Chẩn đoán trước khi sửa: `evidence/test-diagnostic-with-grant.log`, `evidence/test-probe-worker-role.log`.

### 5b.2 [Low, tài liệu] AC3 ghi 404 nhưng contract và code trả 422

`01` AC3 và `02` ghi "404 `CATALOG_NOT_FOUND`". OpenAPI hiện hành và backend trả **422** `{"detail":"catalog_medication_not_found"}` cho `POST /medications` với thuốc không còn trong danh mục; 404 dành cho `UserMedicationNotFound`. Test khẳng định theo OpenAPI. Không sửa code; nên chỉnh câu chữ AC3 ở lần reopen requirement/contract tiếp theo, nếu người duyệt đồng ý.

## 6. Test không ổn định hoặc bị skip

- Không có test của task bị skip.
- `test_catalog_removal_review.py` dùng nguồn `dav_drugbank` cho kịch bản chặn đồng bộ. Fixture đóng các lượt `dang_chay` còn sót, vì `test_catalog_sync_trigger_api` để lại dòng `started_at = 2040` (lỗi có sẵn, mục 4).
- Lần chạy nháp đầu tiên bị lẫn dữ liệu vì một bộ baseline chạy song song trên cùng DB. Đã dừng bộ đó, reset DB rồi chạy lại.

## 7. Phát sinh

- Vòng 2: giai đoạn plan và implement được mở lại để thêm migration P22; test chạy lại từ DB sạch.

- Sửa test tích hợp cũ theo bất biến và contract mới (mục 4). Các file này thuộc vùng `integration-test`, `scope.py` báo `[OK]`.
- File test case tổng được ghi trên worktree `docs` riêng cho task (nhánh tạo từ `origin/main`), vì checkout `docs` chính đang thuộc task `adhoc-20261210-interaction-warning-tts`.
- Môi trường: `npx --no-install supabase` hiện không chạy (đòi `supabase@3.6.0`). Lần chạy cuối dùng CLI 3.5.0 trong cache npx. Các test tự gọi `supabase status` bị skip (mục 4).

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261210-catalog-withdrawn-warning test`; sau đó review (`wf-review`, nên ở phiên mới). 3 test case Pending (`TC-CATRM-23, 24, 25`) cần người chạy trên thiết bị thật. Chưa commit: backend, frontend (worktree), docs (worktree), artifact.
- Cập nhật lần cuối: 2026-12-10, Claude Code
