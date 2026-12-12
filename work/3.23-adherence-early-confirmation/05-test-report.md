---
task: 3.23-adherence-early-confirmation
stage: test
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-12 16:52 +0700
content_hash: sha256:494c0e7b4035b398
inputs:
  01-requirement.md: sha256:b7b9a8564bf3de2c
  02-contract.md: sha256:ac72dbb05b4501d9
  03-plan.md: sha256:c1ab54f82f278e91
  04-impl-notes.md: sha256:d8d32dc65162b73a
---

# 3.23-adherence-early-confirmation · Test tích hợp

## 1. Môi trường

- Lệnh chuẩn bị (reset DB, khởi động service):
  - `Push-Location backend; npx supabase start; Pop-Location` → exit 0 (`postgresql://postgres:postgres@127.0.0.1:54322/postgres`)
  - `Push-Location backend; npx supabase db reset --debug; Pop-Location` → exit 0 (`Finished supabase db reset on branch fix/3.23-adherence-early-confirmation.`, áp dụng đầy đủ migration và seed `10_knowledge_base.sql`, `20_health_profile_catalog.sql`). Log: `evidence/test-db-reset.log`.
- Nhánh của vùng test tích hợp & file test case tổng:
  - `backend`: `fix/3.23-adherence-early-confirmation`
  - `docs`: `fix/3.23-adherence-early-confirmation` (tạo mới từ `origin/main` `2371ff7`)
  - `frontend`: `fix/3.23-adherence-early-confirmation` (đã khôi phục 4 file implement từ `stash@{0}` theo yêu cầu người dùng)

## 2. Kết quả theo tiêu chí chấp nhận

| AC | Test | Kết quả |
|---|---|---|
| AC1 | `backend/tests/integration/test_adherence_history_api.py::test_family_early_confirmation_counts_immediately__AC1` (cả `date` và `medication`, cả patient và family, kiểm `access_logs` `allowed` và read-only) | pass |
| AC2 | `backend/tests/integration/test_adherence_history_api.py::test_early_confirmation_excludes_future_unconfirmed_and_future_missed__AC2_AC3` (loại liều tương lai cùng giờ `08:00` và sau giờ `09:00` chưa xác nhận) | pass |
| AC3 | `backend/tests/integration/test_adherence_history_api.py::test_early_confirmation_excludes_future_unconfirmed_and_future_missed__AC2_AC3` (loại bản ghi `bo_lo` tương lai `08:30`, `taken_at=NULL`, không làm sai `counted`) | pass |
| AC4 | `backend/tests/integration/test_adherence_history_api.py::test_early_confirmation_boundaries_and_read_only__AC4[early_delta0|early_delta1]` (biên `-30m-1µs` bị từ chối `taken_at_too_early`; biên `-30m` và `-1µs` nhất quán trước/tại/sau `scheduled_at`, idempotent cùng `client_uuid`, chỉ đọc không ghi `dose_logs`) | pass |
| AC5 | `backend/tests/integration/test_adherence_history_api.py::test_early_confirmation_across_midnight__AC5` (liều `00:15` ngày `2026-10-20` xác nhận `23:50` ngày `2026-10-19` không gộp sang `19/10`, `to=20/10` trả `422 adherence_end_date_in_future`, sang `00:05` ngày `20/10` xuất hiện ở nhóm `2026-10-20`) | pass |
| AC6 | `backend/tests/integration/test_adherence_history_access.py::test_early_confirmation_respects_pep_and_revocation__AC6[health_consent|family_consent|sharing_off|unlink]` (người lạ `403` + `denied`, family hợp lệ `200` + `allowed`, rút consent/tắt chia sẻ/hủy liên kết trả `403` + `denied` ngay ở request kế tiếp bằng cùng token) | pass |
| AC7 | `frontend/mobile/test/features/adherence_history/adherence_history_api_mapper_test.dart` (`early confirmation (3.23, AC7)`) & `adherence_month_screen_test.dart` (`month screen does not count early-confirmed dose as remaining`) — log `evidence/test-frontend-ac7.log` | pass (12/12) |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Truy cập chéo patient không có liên kết/thiếu consent/admin/sửa `patient_id` → `403`, `Cache-Control: no-store`, có dòng `denied` trong `access_logs` | `test_early_confirmation_respects_pep_and_revocation__AC6`, `test_unlinked_missing_consents_sharing_off_admin_denied_and_audited__AC11`, `test_admin_self_and_linked_history_denied_and_audited__AC3_AC6_AC7`, `test_family_patient_selector_tamper_does_not_read_other_patient__AC11` | pass |
| Rút consent (`health_data`/`family_sharing`), tắt `sharing_enabled`, hủy liên kết → request kế tiếp bằng cùng JWT bị từ chối `403` ngay (không cache quyền) | `test_early_confirmation_respects_pep_and_revocation__AC6[health_consent|family_consent|sharing_off|unlink]`, `test_revoke_sharing_off_unlink_denies_immediate_next_request_same_token__AC12` | pass |
| Access log fail-closed & dòng `denied` sống sót khi transaction ngoài rollback; không trả dữ liệu khi thiếu/hết hạn token | `test_audit_permission_and_commit_failure_fail_closed_without_health__AC13`, `test_denied_audit_survives_outer_transaction_rollback__AC13`, `test_authentication_401_and_no_store_without_health_payload__AC14` | pass |
| Idempotency gửi lại cùng `client_uuid` khi xác nhận sớm → đúng 1 dòng `dose_logs`, `GET /adherence` không trùng | `test_early_confirmation_boundaries_and_read_only__AC4` | pass |
| Worker quét bỏ lỡ chạy đua với xác nhận đến muộn & cô lập snapshot 1 câu `SELECT` | `test_worker_and_late_confirmation_race_keeps_late_without_duplicate__AC15_AC17`, `test_single_history_select_is_consistent_during_committed_updates__AC3_AC4_AC20` | pass |

## 4. Toàn bộ bộ test tích hợp

- **Bộ test mục tiêu `adherence_history` + lint**:
  - Lệnh: `Push-Location backend; & .\.venv\Scripts\python.exe -X utf8 -m pytest tests/integration/test_adherence_history_api.py tests/integration/test_adherence_history_access.py -v; & .\.venv\Scripts\ruff.exe check tests/integration/test_adherence_history_api.py tests/integration/test_adherence_history_access.py; Pop-Location`
  - Kết quả: **72 passed / 0 failed / 0 skipped in 22.74s**; `ruff check`: **All checks passed!**
  - Log: `evidence/test-adherence-integration.log`
- **Toàn bộ bộ test tích hợp backend**:
  - Lệnh: `Push-Location backend; & .\.venv\Scripts\python.exe -X utf8 -m pytest tests/integration -v; Pop-Location`
  - Kết quả: **1757 passed / 32 failed / 6 errors / 3 skipped / 1 xpassed in 1091.30s (0:18:11)** — trong đó **72/72 test `adherence_history` pass**, toàn bộ 32 fail + 6 error + 3 skip thuộc các module ngoài phạm vi task (chi tiết ở mục 6).
  - Log: `evidence/test-integration.log`
- **Kiểm chứng lại unit/widget test mobile cho AC7 (sau khi khôi phục stash `frontend`)**:
  - Lệnh: `Push-Location frontend/mobile; flutter test --no-pub test/features/adherence_history/adherence_history_api_mapper_test.dart test/features/adherence_history/adherence_month_screen_test.dart; Pop-Location`
  - Kết quả: **12 passed / 0 failed / 0 skipped in 2s**
  - Log: `evidence/test-frontend-ac7.log`
- **`scope.py --stage test`**: Báo 3 file giai đoạn `test` `[OK]` (`backend/tests/integration/test_adherence_history_access.py`, `backend/tests/integration/test_adherence_history_api.py`, `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`) và 16 file `[NGOÀI]` (gồm 9 file đã duyệt từ `contract`/`implement` chưa commit, 4 file có sẵn trước task, và 3 file `frontend/mobile/.../auth/otp_*` mới xuất hiện ngoài phiên này — xem mục 7). Log: `evidence/test-scope.log`.

## 5. Bộ test case Excel

- Spec: `work/3.23-adherence-early-confirmation/testcases.json` · File task: `work/3.23-adherence-early-confirmation/testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (sheet `Xác nhận liều sớm`, nhánh `fix/3.23-adherence-early-confirmation`)
- Log: `evidence/testcase-xlsx.log` (`validate`, `build`, `merge` đều exit 0, không cảnh báo)

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Xác nhận liều sớm trong lịch sử tuân thủ (`ADHEARLY`) | 21 | 21 | 0 | 0 |

- Test case `Pending` cần người chạy: Không có (`TC-ADHEARLY-20` và `TC-ADHEARLY-21` đã được người kiểm thử chạy tay trên app thật và xác nhận **Pass**; log `evidence/testcase-TC-ADHEARLY-20.log`, `evidence/testcase-TC-ADHEARLY-21.log`).
- Bug đã ghi vào Bug Report: Không có (0 `Fail` trên sheet `ADHEARLY`).

## 5b. Lỗi sản phẩm tìm thấy

Không có. (2 lỗi gặp ở lần chạy đầu của bộ test mới trong `test_adherence_history_api.py` đều là lỗi của mã test: đọc sai khóa JSON `results[0].error_code` thay vì `items[0].error.code` của `POST /doses/batch`, và đặt `effective=DAY` trong `test_early_confirmation_across_midnight__AC5` khiến lịch `00:15` sinh thêm liều ngày `19/10`; cả hai đã sửa trong file test và chạy pass 72/72.)

## 6. Test không ổn định hoặc bị skip

- **Skipped (3 test, ngoài phạm vi task)**:
  - `tests/integration/test_meal_cache_api.py` (`test_hit_miss_served_from_cache_and_invalidation__TC_CACHE_25`, `test_unauthorized_caller_denied_before_cache__AC10`, `test_catalog_change_after_cache_is_rechecked__AC7`): bị skip do môi trường test chỉ bật Supabase Postgres, không khởi động Redis local.
- **XPASS (1 test, ngoài phạm vi task)**:
  - `tests/integration/test_dose_confirmation_api.py::test_post_doses_batch_requires_authentication__AC9`.
- **Fail / Error có sẵn ngoài phạm vi task trong lần chạy toàn bộ `tests/integration`** (tổng 32 failed, 6 errors; không liên quan `sql_adherence._HISTORY` hay `domain/history.py` của task 3.23):
  - `test_mobile_login.py` (10 failed): validation SĐT/profile trên `/auth/mobile/*`.
  - `test_deletion_creation_flow.py` (6 failed), `test_deletion_lifecycle.py` (6 failed), `test_email_change_flow.py` (6 errors `AttributeError` trên `deletion_http`): module `consent` / luồng xóa tài khoản & đổi email.
  - `test_alert_dispatch_api.py` (3 failed): `401 Unauthorized` trên notification inbox/dispatch.
  - `test_notification_access.py` (1 failed), `test_notification_snapshot_flow.py` (1 failed), `test_migration_notification_snapshot.py` (1 failed): response notification hiện có thêm 2 trường `scheduled_at`, `medication_name`.
  - `test_catalog_sync_trigger_api.py` (2 failed): vi phạm ràng buộc `catalog_sync_runs_check1` do fixture dùng `started_at = 2040-01-01 > now()`.
  - `test_dose_confirmation_api.py` (1 failed): lệch mili-giây `synced_at` (`2026-10-02T01:00:59.999000Z` vs `2026-10-02T01:00:00Z`) trên `POST /doses/batch`.
  - `test_food_interaction_checks_api.py` (1 failed): số dòng `access_logs` scope `canh_bao_tuong_tac`.
- **Môi trường chạy song song**: Lần chạy `flutter test` đầu tiên cùng lúc với `supabase db reset` bị lỗi Dart compiler tạm thời (`PathNotFoundException` tới file `.dill` tạm); chạy lại độc lập `flutter test --no-pub` ổn định và pass 12/12 trong 2 giây.

## 7. Phát sinh

1. **`scope.py --stage test` báo 16 file `[NGOÀI]`** (`evidence/test-scope.log`):
   - **9 file thuộc phạm vi đã duyệt của các giai đoạn trước trong task 3.23** (chưa commit trên nhánh task nên `scope.py --stage test` liệt kê): `api_contract/openapi.json`, 4 file `backend` (`sql_adherence.py`, `history.py`, `test_adherence_history.py`, `test_get_adherence_history.py`), và 4 file `frontend` (`adherence_history_api_mapper.dart`, `adherence_month_screen.dart`, `adherence_history_api_mapper_test.dart`, `adherence_month_screen_test.dart`).
   - **4 file có sẵn trong working tree từ trước khi tạo task** (đã ghi ở `01`–`04`): `Team1_DTU.zip`, `frontend/mobile/android/app/build.gradle.kts`, `proguard-rules.pro`, `key.properties.example` (cùng 3 file `tests/**/__pycache__/*.pyc`).
   - **3 file `frontend` mới xuất hiện trong working tree trong lúc chạy test (không do phiên này sửa)**: `frontend/mobile/lib/features/auth/presentation/screens/otp_verification_screen.dart`, `frontend/mobile/lib/features/auth/presentation/widgets/otp_header.dart`, `frontend/mobile/test/features/auth/otp_screen_test.dart`. Phiên này giữ nguyên không can thiệp; cần người dùng kiểm tra/xử lý trước khi commit `frontend`.
2. **Chuẩn hóa line ending**: Đã chuẩn hóa 2 file test tích hợp trong `backend` về `LF` khớp bản gốc để `git diff` gọn (`+220/-10`).
3. **Nhánh superproject**: Superproject hiện đang đứng ở nhánh `fix/adhoc-20261210-catalog-sync-recovery`; khi commit artifact `work/3.23-adherence-early-confirmation/`, cần chuyển/tạo nhánh `fix/3.23-adherence-early-confirmation` theo `wf-git`.

## Bước tiếp theo

- Đang chờ: người duyệt xem xét `05-test-report.md`, bộ test case Excel (`work/3.23-adherence-early-confirmation/testcases.xlsx` và `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`, đã đạt 21/21 Pass), và xác nhận xử lý 3 file `auth/otp_*` ngoài phạm vi ở `frontend`.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve 3.23-adherence-early-confirmation test`, sau đó tiếp tục sang giai đoạn `review` (`wf-review`).
- Cập nhật lần cuối: 2026-12-12 16:51, Antigravity
