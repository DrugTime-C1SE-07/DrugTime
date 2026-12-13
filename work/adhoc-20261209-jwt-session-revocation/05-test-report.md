---
task: adhoc-20261209-jwt-session-revocation
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 14:07 +0700
content_hash: sha256:330e64f190f5554a
inputs:
  01-requirement.md: sha256:87e84dfe1d47474f
  02-contract.md: sha256:6afb18c2fa754103
  03-plan.md: sha256:272ba95e6df96595
  04-impl-notes.md: sha256:857eef7d56195324
---

# adhoc-20261209-jwt-session-revocation · Test tích hợp

## 1. Môi trường

- Supabase local chạy trên Kiri (runtime tương thích Docker, distro WSL `kiri`), không dùng DB cloud dùng chung:
  - PowerShell: `$env:Path="$env:LOCALAPPDATA\Kiri\bin;"+$env:Path; $env:DOCKER_HOST="npipe:////./pipe/kiri"`
  - `cd backend; npx --yes supabase start -x studio,imgproxy,edge-runtime,logflare,vector,mailpit,realtime,supavisor,postgres-meta` (log: `evidence/test-supabase-start.log`, đã che dòng key)
  - `npx --no-install supabase db reset` từ DB sạch, mọi migration gồm `20261209223800_auth_sessions.sql` áp thành công (log: `evidence/test-db-reset.log`)
- Redis không chạy: 3 test `test_meal_cache` skip (không liên quan task).
- Nhánh: `backend` trên `feat/adhoc-20261209-jwt-session-revocation` (chưa commit); `docs` trên nhánh cùng tên cho file test case tổng.

## 2. Kết quả theo tiêu chí chấp nhận

Test trong `backend/tests/integration/test_auth_sessions.py` (mới) trừ khi ghi khác.

| AC | Test | Kết quả |
|---|---|---|
| AC1 | `test_verify_opens_session_and_returns_refresh__AC1`; `test_mobile_login.py::test_returning_email_user_same_id_profile_complete__AC1` (sửa kỳ vọng 900s + refresh token) | pass |
| AC2 | `test_access_token_with_active_session_accepted__AC2` | pass |
| AC3 | `test_refresh_rotates_and_slides_expiry__AC3` | pass |
| AC3a | `test_refresh_after_14_idle_days_rejected__AC3a` | pass |
| AC3b | `test_refresh_capped_at_90_days__AC3b` | pass |
| AC4 | `test_reuse_after_grace_revokes_session_and_access__AC4`, `test_reuse_of_older_token_revokes_session__AC4` | pass |
| AC5 | `test_previous_token_within_grace_succeeds__AC5` (sau P28: token trả về trong cửa sổ chịu lỗi phải bằng token B) | pass |
| AC6 | `test_refresh_rejects_unknown_malformed_expired_revoked_with_same_detail__AC6` | pass |
| AC7 | `test_logout_revokes_only_current_session__AC7` | pass |
| AC8 | `test_logout_all_revokes_every_session__AC8` | pass |
| AC9 | `test_erased_account_sessions_rejected__AC9`; `test_deletion_lifecycle.py::test_erasure_deletes_auth_sessions_as_worker_role` | pass |
| AC10 | `test_admin_flow_unchanged_and_cross_type_rejected__AC10` | pass |
| AC11 | `test_token_without_sid_rejected__AC11` | pass |
| AC16 | `test_db_stores_only_refresh_hash__AC16` | pass |
| AC17 | `test_concurrent_refresh_no_500_single_current_token__AC17` (giữ khóa dòng để hai request chắc chắn chồng nhau, không `sleep`; sau P28: cả hai 200, cùng một `refresh_token`, refresh tiếp bằng token đó → 200 — phủ H1 của review) | pass |
| AC18 | `test_auth_sessions_grants__AC18` (thêm `service_role` → 42501, L1 của review); erasure bằng `worker_role` ở trên | pass |
| AC20 | Toàn bộ `tests/integration` với fixture `auth` mở phiên thật (mục 4) | pass (không fail mới do task) |
| AC12–AC15 | Mức unit/manual phía mobile: unit đã chạy ở implement (`evidence/implement-final-frontend.log`); phần thiết bị thật là test case Pending (mục 5) | unit pass; manual chờ |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Rút quyền có hiệu lực ngay ở request kế tiếp (đăng xuất, đăng xuất mọi máy, phát hiện dùng lại, xóa tài khoản) | AC4, AC7, AC8, AC9 ở trên: gọi API ngay sau thu hồi → 401 | pass |
| Truy cập chéo patient → 403 + `denied`; rút consent/hủy liên kết → 403 | Bộ có sẵn (`test_pep_access_log_matrix`, `*_access.py`…) chạy lại với phiên thật | pass |
| Chạy đua | AC17 (hai refresh đồng thời cùng token: cùng token, không thu hồi oan) | pass |
| Bí mật không nằm trong DB/log | AC16 (chỉ lưu SHA-256; không dòng nào chứa secret hay access token) | pass |
| Schema chạy lại từ DB sạch | `supabase db reset` | pass |

## 4. Toàn bộ bộ test tích hợp

Lần chạy cuối (2026-12-10, sau P28 sửa H1 của review):

- Lệnh: `supabase db reset`, rồi `pytest -q -p no:cacheprovider -rfEs` trên toàn bộ `tests/integration`, chia 4 tiến trình song song (`shard_run.py` ở scratchpad; file chạm dữ liệu toàn cục — deletion, catalog, health, admin, allergen, sync, migration, worker, missed, interaction_rules, access_log — gom chung một tiến trình). 482 giây.
  - Tiến trình 1 lỗi khởi động: 269 error `tuple concurrently updated` ở `ALTER ROLE api_role PASSWORD` (fixture `admin_engine` của nhiều tiến trình chạy cùng lúc). Không liên quan code; chạy lại 19 file đó tuần tự: 263 pass, 3 fail, 3 skip.
- Kết quả: 1767 pass, 32 fail, 6 error, 3 skip, 1 xpass. Log: `evidence/test-integration.log`. Test của task (`test_auth_sessions.py`): 17/17 pass (`evidence/test-auth-sessions.log`).
- Đối chiếu với code `main` (merge-base `8ff6a0d`): `evidence/test-integration-baseline-main.log`.
  - 27 fail + 6 error **cũng fail trên `main`**, có sẵn, không do task: `auth_provider_unavailable` (503) khi gửi OTP qua GoTrue local (`test_auth_flow`, phần lớn `test_mobile_login`); `AttributeError` ở `deletion_http` (`test_email_change_flow`, 6 error); response notification có thêm trường (`test_notification_*`, `test_migration_notification_snapshot`); 401 do test chỉ override `current_user` (`test_alert_dispatch_api`); CHECK `catalog_sync_runs_check1` (`test_catalog_sync_trigger_api`); lệch giây `scheduled_at` (`test_dose_confirmation_api`); `detail` chuỗi so với list (`test_deletion_creation_flow`); thứ tự dòng `access_logs` (`test_food_interaction_checks_api::…unknown_catalog_id…`); kiểm tra hợp lệ hồ sơ (`test_profile_limits…`, `…full_name[nul]`).
  - 5 fail còn lại (`test_admin_access_logs_api::…TC_AL_14_TC_AL_15`, `test_interaction_rules_api::test_auth_401_and_non_admin_403__AC11` ×4): khẳng định đếm tổng `access_logs` (`assert 327 == 326`), bị tiến trình song song khác ghi chen. Chạy riêng 2 file: **68/68 pass** (`evidence/test-integration-rerun.log`).
- Lần chạy trước P28 (473 giây, cùng cách chia): 1761 pass, 38 fail, 6 error; 11 fail phụ thuộc DB sạch pass 88/88 khi chạy lại sau `db reset` (`evidence/test-integration-baseline-dirtydb.log` cho thấy `main` cũng fail khi DB bẩn).
- 10 test có sẵn fail ở lần chạy đầu vì task, đã sửa ở phía test:
  - 9 test "commit lỗi" gọi `auth()` bên trong `patch(RootTransaction.commit)`; fixture mở phiên thật nên dính lỗi giả lập. Sửa `conftest._auth`: ghi phiên qua kết nối quản trị AUTOCOMMIT, không qua transaction của app.
  - `test_mobile_login…__AC1` còn kỳ vọng token 10 ngày; đổi sang 900s + refresh token theo contract mới.
- `scope.py --stage test` (`evidence/test-scope.log`): 4 file test trong phạm vi (`conftest.py`, `test_auth_sessions.py`, `test_deletion_lifecycle.py`, `test_mobile_login.py`). Các file `[NGOÀI]` đều là code sản phẩm và unit test của giai đoạn implement đã duyệt, chưa commit nên script tính chung; giai đoạn test không sửa file nào trong số đó.

## 5. Bộ test case Excel

- Spec: `testcases.json` · File task: `testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (sheet mới "Phiên đăng nhập mobile", nhánh `docs` `feat/adhoc-20261209-jwt-session-revocation`, chưa commit)
- Log: `evidence/testcase-xlsx.log` (validate, build, merge đều exit 0)

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Phiên đăng nhập mobile (SESSION) | 23 | 19 | 0 | 4 |

- Test case `Pending` cần người chạy trên thiết bị Android thật:
  - TC-SESSION-20: app giữ đăng nhập khi access hết hạn sau 15 phút (AC12).
  - TC-SESSION-21: đăng xuất bị chặn khi còn liều `pending_upload` (AC15).
  - TC-SESSION-22: đăng nhập tài khoản khác khi còn dữ liệu tài khoản cũ bị từ chối (AC13, AC15).
  - TC-SESSION-23: đồng bộ nền khi access vừa hết hạn không gây `reuse_detected` (AC12, AC17).
- Bug đã ghi vào Bug Report: không có.

## 5b. Lỗi sản phẩm tìm thấy

Không có.

## 6. Test không ổn định hoặc bị skip

- 3 skip `test_meal_cache` do không chạy Redis.
- Bộ test có sẵn không độc lập dữ liệu: 11 test ở mục 4 fail khi DB còn dữ liệu của lần chạy trước (cả trên `main`). Không sửa vì ngoài phạm vi task; chạy đúng là sau `supabase db reset`.
- `mailpit` không khởi động: có thể là nguyên nhân `auth_provider_unavailable`; lỗi này cũng có trên `main`.

## 7. Phát sinh

- Đề xuất task riêng: sửa 27 fail + 6 error có sẵn trên `main` và làm các test admin/catalog độc lập dữ liệu.
- Script chạy song song (`shard_run.py`) đang ở scratchpad; nếu muốn dùng lâu dài nên đưa vào repo hoặc thêm `pytest-xdist` ở task riêng.

## Bước tiếp theo

- Đang chờ: người duyệt
- Việc cần làm: người duyệt duyệt giai đoạn test bằng `gate.py` trong terminal của họ; sau đó review lại (`06-review.md` đang draft, kết luận cũ Chưa đạt vì H1). 4 test case Pending cần chạy trên thiết bị thật.
- Cập nhật lần cuối: 2026-12-10, Claude Code
