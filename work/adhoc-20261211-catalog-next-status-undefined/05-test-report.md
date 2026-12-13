---
task: adhoc-20261211-catalog-next-status-undefined
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 21:43 +0700
content_hash: sha256:846e879188baf1f2
inputs:
  01-requirement.md: sha256:017d55f9f0a92cfd
  03-plan.md: sha256:dd815c1b720867db
  04-impl-notes.md: sha256:86ebee3e5a32dad0
---

# adhoc-20261211-catalog-next-status-undefined · Test tích hợp

## 1. Môi trường

- Lệnh chuẩn bị: Postgres Supabase local chạy sẵn (container `supabase_db_DrugTime-backend`). CLI `supabase` chưa cài nên không `db reset`; hai migration còn thiếu (`20261209223800_auth_sessions.sql`, `20261210104300_catalog_sync_worker_grants_and_recovery.sql`) được người dùng áp bằng `docker exec psql`. Không phải DB sạch, xem mục 6.
- Nhánh vùng test tích hợp: `backend` `fix/adhoc-20261211-catalog-next-status-undefined` (task không sửa file test tích hợp nào; test tích hợp hiện có đã phủ AC).

## 2. Kết quả theo tiêu chí chấp nhận

| AC | Test | Kết quả |
|---|---|---|
| AC1 (import, unit) | `tests/unit/test_catalog_imports.py` | pass |
| AC2 | `test_catalog_removal_sync.py::test_status_by_reason__AC2`, `test_admin_removed_not_restored_by_sync__AC5` | pass |
| AC3 | `test_catalog_removal_review.py::test_sync_over_threshold_goes_pending__AC9`, `test_pending_run_blocks_manual_and_scheduled_sync__AC10` | pass |
| AC4 | `test_run_sync_with_lock_applies_removal_below_threshold` (unit); `test_catalog_removal_sync.py::test_withdrawn_keeps_schedule_and_reminders__AC1_AC2`, `test_repeat_sync_keeps_removed_at_and_no_new_alert__AC4` | pass |
| AC5 (unit) | `test_admin_catalog_sync.py`, `test_catalog_scheduling.py` | pass |
| AC6 (unit) | so sánh `final-failed.txt` với `sim-failed.txt`: 12 test catalog được sửa, 0 mới fail | pass |

## 3. Kịch bản chất lượng đã phủ

Task chạm đồng bộ danh mục, không chạm vùng rủi ro nào trong `AGENTS.md` (không phải dữ liệu sức khỏe, phân quyền, ghi liều, tương tác thuốc). Kịch bản chất lượng của dự án không áp dụng. Kịch bản liên quan (khóa advisory, mất lock, redelivery idempotent) nằm trong `test_catalog_sync_scheduling.py` và `test_catalog_sync_logging.py`: pass.

## 4. Toàn bộ bộ test tích hợp

- Lệnh: `cd backend && .venv/Scripts/python.exe -m pytest tests/integration -q -p no:cacheprovider`
- Kết quả: 1645 pass, 28 fail, 6 error, 162 skip, 1 xpass, 12 phút 47 giây
- Log: `evidence/test-integration.log`; danh sách: `evidence/integration-failed.txt`
- 5 file integration catalog (removal_sync, removal_admin, removal_alerts, removal_review qua toàn bộ run, sync_scheduling, sync_logging): không fail.
- `python .agents/scripts/scope.py adhoc-20261211-catalog-next-status-undefined --stage test`: file của task `[OK]`; còn dòng ngoài phạm vi là file của task `adhoc-20261211-family-missed-popup`, `.gitignore`, `AGENTS.md` — log `evidence/test-scope.log`

## 5. Bộ test case Excel

- Spec: `testcases.json` · File task: `testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`
- Log: `evidence/testcase-xlsx.log`

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| CATSYNC | 9 | 9 | 0 | 0 |

- Test case `Pending` cần người chạy: không có.
- Bug đã ghi vào Bug Report: không có.
- File tổng nằm trong submodule `docs` ở nhánh `fix/adhoc-20261211-catalog-next-status-undefined`, chưa commit.

## 5b. Lỗi sản phẩm tìm thấy

Không có lỗi do thay đổi của task này. 34 mục fail/error còn lại không thuộc phạm vi và **chưa có baseline trước khi sửa** (trước khi sửa backend không import được nên không chạy được), nên chưa chứng minh được chúng có sẵn:

| Nhóm | Số | Lý do quan sát |
|---|---|---|
| `test_deletion_lifecycle`, `test_deletion_creation_flow`, `test_admin_deletion_requests_api`, `test_email_change_flow` | 23 | Xóa tài khoản, đổi email; không chạm catalog. |
| `test_alert_dispatch_api` | 3 | `assert 401 == 200` ở `GET /notifications` |
| `test_notification_access`, `test_notification_snapshot_flow`, `test_migration_notification_snapshot` | 3 | Khác biệt tập field của thông báo |
| `test_dose_confirmation_api` | 1 | Định dạng thời gian `...59.999000Z` so `...00Z` |
| `test_food_interaction_checks_api` | 1 | Khác biệt dòng audit |
| `test_health_profile_catalog`, `test_health_setup_api` | 2 | ID danh mục không có trong tập mong đợi (KeyError/assert theo ID) |
| `test_catalog_sync_history::test_admin_role_revocation_applies_on_next_request__AC8` | 1 | `'qd_5948' is not a valid CatalogSyncSource`: DB local còn 20 dòng `catalog_sync_runs` nguồn `qd_5948` do test chạy trước đó (10/12) để lại |

## 6. Test không ổn định hoặc bị skip

- 162 test bị skip (có sẵn trong bộ test, không do task này).
- DB local không sạch (không reset): dòng `qd_5948` còn sót và 2 migration áp tay. Cần chạy lại trên DB sạch (`supabase db reset`) để có kết quả đáng tin cho nhóm "có thể do dữ liệu".

## 7. Phát sinh

1. Hai test `test_health_profile_catalog` và `test_health_setup_api` có thể liên quan danh mục nhưng sai theo ID; cần so với `main` trên DB sạch để biết có do `_NEXT_STATUS` hay không (nghi là dữ liệu local).
2. Test case Excel đã gộp vào `docs` ở nhánh riêng, chưa commit; con trỏ submodule `docs` ở superproject sẽ đổi khi bump.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn test của task này trong terminal; nên chạy lại tích hợp trên DB sạch trước khi duyệt.
- Cập nhật lần cuối: 2026-12-11, Claude Code
