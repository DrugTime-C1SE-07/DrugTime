---
task: adhoc-20261209-jwt-session-revocation
stage: implement
owner: Ngọc Việt
started_at: 2026-12-09 22:37
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 13:48 +0700
content_hash: sha256:857eef7d56195324
inputs:
  01-requirement.md: sha256:87e84dfe1d47474f
  02-contract.md: sha256:6afb18c2fa754103
  03-plan.md: sha256:272ba95e6df96595
---

# adhoc-20261209-jwt-session-revocation · Implement

## 1. Tiến độ

P12–P15 sửa/thêm file trong vùng integration-test (`backend/tests/integration`), thuộc giai đoạn test theo `wf-implement`; giai đoạn này không làm.

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P0 | xong | Venv `backend/.venv` (uv, Python 3.14) + nhóm `dev`. `pytest tests/unit tests/architecture` trên code chưa sửa: 35 failed, 2776 passed. Fail có sẵn: phần lớn 503 vì máy không có Postgres (không có Docker/Supabase CLI), `DeletionCreation.confirm` TypeError, 2 test `test_contract_openapi_semantics`, và 2 test contract auth/parity vì contract đã đi trước code. | `evidence/implement-baseline-unit.log` |
| P1 | xong một phần | Migration `supabase/migrations/20261209223800_auth_sessions.sql` viết tay theo mẫu (không có Supabase CLI để `supabase migration new`). **Chưa chạy `supabase db reset`**: máy không có Docker/Supabase CLI (xem Phát sinh). | — |
| P2 | xong | Bỏ `mobile_session_days`; thêm 4 cấu hình. `grep mobile_session_days` trong repo (trừ `work/`): không còn. | — |
| P3 | xong | `domain/session.py`. `pytest tests/unit/test_identity_sessions.py`: 32 passed. | `evidence/implement-P3-P6.log` |
| P4 | xong | `AppSession` thêm 3 field; `issue_app_session(..., session_id=)` thêm claim `sid`, mobile 15 phút. | `evidence/implement-P7-P11.log` |
| P5 | xong (chưa chạy với DB) | `ports.SessionRepository`, `SqlSessions`. Test mức repository với DB thật thuộc giai đoạn test (`test_auth_sessions.py`). | — |
| P6 | xong | `application/sessions.py`: `refresh_mobile_session`, `logout_session`, `logout_all_sessions`. `open_mobile_session` đặt trong `sign_in.py` (xem Ghi chú review). Unit test với fake repository pass. | `evidence/implement-P3-P6.log` |
| P7 | xong | `verify_mobile_otp(..., sessions, device_id)`; `_session_to_dict` thêm `refresh_token`, `refresh_expires_at`. | `evidence/implement-P7-P11.log` |
| P8 | xong | `current_user` qua `_authenticate`: mobile bắt buộc `sid` + `SqlSessions.is_active`; thêm `current_mobile_session` (lỗi DB → 503). `test_identity_bearer.py`: có phiên, không `sid`, phiên thu hồi, `sid` sai định dạng, admin không `sid`. | `evidence/implement-P7-P11.log` |
| P9 | xong | 3 endpoint; OpenAPI sinh từ app khớp contract: `test_contract_auth.py` 8 operation pass, `test_contract_openapi_parity` pass. | `evidence/implement-P7-P11.log` |
| P10 | xong (chưa chạy với DB) | `SqlUsers.erase` xóa `auth_sessions`. Kiểm bằng `worker_role` ở giai đoạn test (P15). | — |
| P11 | xong | `pytest tests/unit tests/architecture`: 36 failed, 2817 passed. So với baseline: không có test mới fail (khác biệt duy nhất là `test_medication_http::test_missing_authorization_401[...]` có tham số UUID ngẫu nhiên, cùng một test fail sẵn vì 503); 2 test contract đã pass. `ruff check src` không có lỗi ở file đã sửa (69 lỗi có sẵn ở file khác). | `evidence/implement-unit.log` |
| P11a | xong | TC_AL_08: payload giả có `sid`, giả lập `SqlSessions.is_active = True`. Chạy riêng: hết 401 do thiếu `sid`, còn 503 như baseline (không có DB). | `evidence/implement-P11a.log` |
| P12–P15 | giai đoạn test | | |
| P16 | xong (phần không cần DB) | `ruff check .`: 69 lỗi, đều ở file không sửa; `ruff check` trên mọi file `.py` đã đổi: sạch. `pytest tests/unit tests/architecture`: 33 failed, 2820 passed. So với baseline P0 (35 failed): không có test mới fail; 2 test contract (`test_contract_auth`, `test_contract_openapi_parity`) chuyển sang pass. 33 fail còn lại có sẵn (chủ yếu 503 vì không có Postgres). `supabase db reset && pytest tests/integration`: chưa chạy (Phát sinh 3). | `evidence/implement-final-backend.log` |
| P17 | xong | `AuthSession`: `refreshToken`, `refreshExpiresAt`, `sessionKey`, `isAccessExpired`; `isExpired` theo hạn refresh; `fromJson` thiếu/rỗng `refresh_token` → `FormatException` (`SecureAuthSessionStore.read` sẵn có xóa và coi như chưa đăng nhập). | `evidence/implement-final-frontend.log` |
| P18 | xong | `AuthApiService`: `device_id`, `refreshMobileSession`, `logout`, `logoutAll` (không body, không `Content-Type`). `auth_api_service_test.dart` thêm 5 ca. | như trên |
| P19 | xong | `core/auth/device_id_store.dart` (UUID v4, `Random.secure()`), `pending_owner_store.dart`. Test `test/core/auth/device_id_store_test.dart`. | như trên |
| P20 | xong | `core/auth/session_refresher.dart`: single-flight, đọc lại store, giữ `sessionKey`, 401/422 → `null`, lỗi khác ném lại, không ghi đè khi phiên đã đổi trong lúc chờ. `session_refresher_test.dart` 7 ca. | như trên |
| P21 | xong | `ApiClient(sessionRefresher:)`: 401 → refresh một lần → gửi lại một lần (request mới); `null` → `onUnauthorized` (giữ điều kiện token hiện tại == token đã gửi); lỗi refresh → `ApiException(isTransient: true)`; token truyền tay không refresh. `api_client_test.dart` thêm 6 ca. | như trên |
| P22 | xong | `RemoteAuthRepository`: `getCurrentSession` xóa theo hạn refresh; `refreshSession`; `signOut` gọi `/auth/logout` (401 → refresh rồi gọi lại; lỗi mạng/5xx vẫn xóa cục bộ); `clearExpiredSession` chỉ xóa cục bộ; `completeProfile` 401 → refresh rồi gửi lại; `verifyOtp` gửi `device_id`, kiểm `pending_owner_user_id` trước khi lưu. `remote_auth_repository_test.dart` viết lại, 18 ca. | như trên |
| P23 | xong | `AuthController`: `hasUnsyncedDoses`; `signOut` ném `UnsyncedDataException`; `handleUnauthorized` gọi `clearExpiredSession(pendingOwnerUserId:)`; `verifyOtp` báo "đăng nhập đúng tài khoản"; thêm `refreshAccessToken` (vẫn refresh khi đang đăng xuất, để cleanup gỡ device token/logout có bearer còn hạn), `checkSessionExpiry`. `AuthRepository` thêm `refreshSession`, `clearExpiredSession`, `WrongAccountException`. `auth_controller_test.dart` thêm 10 ca, gồm hồi quy "cleanup trong signOut (access hết hạn) vẫn refresh được → đăng xuất xong". | như trên |
| P24 | xong | `profile_screen`, `app_lock_screen`, `account_deletion_screen` bắt `UnsyncedDataException`, hiện "Còn dữ liệu chưa đồng bộ. Vui lòng đồng bộ trước khi đăng xuất". Widget test ở màn xóa tài khoản. | như trên |
| P25 | xong | `main.dart`: repository có `DeviceIdStore`, `SecurePendingOwnerStore`; `hasUnsyncedDoses` đọc `doseOutbox.getPendingLogs()`; `_buildApiClient` có `sessionRefresher`; `clientForSession` dùng token hiện tại + refresh khi cùng `sessionKey`. `background_sync.dart`: client đọc token từ store, refresh qua `SessionRefresher` trên cùng store; điều kiện chạy theo hạn refresh. `app_preview_session.dart` theo interface mới. `flutter analyze`: sạch. Xem Ghi chú review về 3 file không cần sửa. | như trên |
| P25a | xong | `app.dart`: bind captures, cảnh báo người thân, đăng ký device token theo `sessionKey`; hẹn giờ theo `refreshExpiresAt`, tới hạn gọi `checkSessionExpiry` (đọc lại store) thay vì đăng xuất ngay; lifecycle cũng vậy. `account_deletion_screen.dart` khóa theo `sessionKey`. Test: `app_shell_test` "access token refresh keeps captures, family alerts and session" (kèm đếm `DeviceTokenCoordinator.activate` = 1 sau refresh), "expiry timer follows refresh expiry"; `account_deletion_test` "refresh access token does not reload status". | như trên |
| P25b | xong | OCR: `match(text, {limit})`, bỏ token truyền tay; `CaptureServices.sessionKey`; `OcrController` kiểm phiên bằng `sessionKey`. Test `ocr_api_repository_test` "match sends no explicit session token; 401 goes through refresh", `ocr_controller_test` "refresh does not invalidate ocr session". | như trên |
| P26 | xong | `flutter analyze`: không lỗi. `flutter test`: 2180 passed, 2 skipped, 0 failed (baseline trước khi sửa: 2129 passed, 2 skipped). | `evidence/implement-final-frontend.log`, baseline `evidence/implement-baseline-flutter.log` |
| P27 | xong | `scope.py --stage implement`: "OK: mọi thay đổi nằm trong phạm vi". | `evidence/implement-scope.log` |
| P28 | xong | Sửa H1 (vòng 2026-12-10): `successor_refresh_token` (HMAC-SHA256 `_session_secret()`, nhãn `drugtime-refresh-v1|`, `sid`, hash token gửi lên) trong `domain/session.py`; `refresh_mobile_session`: CURRENT xoay bằng token kế tiếp, GRACE trả lại đúng token đó và chỉ `touch(last_used_at)` (thêm vào `ports.py`, `sql_sessions.py`). Unit mới `test_grace_returns_same_successor_token`, `test_first_successor_survives_concurrent_refresh__H1`, `test_successor_token_differs_per_session_and_step`: 2 test đầu fail trước khi sửa, pass sau. Bản tái hiện của review (`scratch/test_review_m1_repro.py`): refresh(B) → 200. Tích hợp `test_auth_sessions.py`: 16/17 pass; `test_previous_token_within_grace_succeeds__AC5` fail vì còn khẳng định token GRACE khác token B (hành vi cũ), sửa ở giai đoạn test. | `evidence/implement-P28-red.log`, `evidence/implement-P28.log`, `evidence/implement-P28-integration.log` |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| api_contract | `feat/adhoc-20261209-jwt-session-revocation` | `openapi.json` (giai đoạn contract) |
| backend | `feat/adhoc-20261209-jwt-session-revocation` | `supabase/migrations/20261209223800_auth_sessions.sql` (mới) |
| backend | như trên | `src/drugtime/shared/config.py` |
| backend | như trên | `src/drugtime/modules/identity/domain/session.py` (mới), `domain/user.py` |
| backend | như trên | `src/drugtime/modules/identity/application/ports.py`, `sessions.py` (mới), `sign_in.py` |
| backend | như trên | `src/drugtime/modules/identity/adapters/outbound/sql_sessions.py` (mới), `sql_users.py` |
| backend | như trên | `src/drugtime/modules/identity/adapters/inbound/dependencies.py`, `http.py` |
| backend | như trên | `tests/unit/test_identity_sessions.py` (mới), `test_identity_auth.py`, `test_identity_bearer.py`, `test_contract_auth.py`, `test_ai_meal_images_pool.py`, `test_linked_patients_http.py`, `test_access_logs_api.py` |
| frontend | `feat/adhoc-20261209-jwt-session-revocation` | `mobile/lib/core/auth/{device_id_store,pending_owner_store,session_refresher}.dart` (mới) |
| frontend | như trên | `mobile/lib/features/auth/`: `domain/entities/auth_session.dart`, `domain/repositories/auth_repository.dart`, `data/sources/auth_api_service.dart`, `data/repositories/{remote,in_memory}_auth_repository.dart`, `presentation/state/auth_controller.dart` |
| frontend | như trên | `mobile/lib/core/api/api_client.dart`, `core/sync/background_sync.dart`, `core/security/app_lock_screen.dart`, `main.dart`, `app/app.dart`, `app/app_preview_session.dart` |
| frontend | như trên | `mobile/lib/features/medication_capture/`: `data/capture_services.dart`, `data/ocr_api_repository.dart`, `domain/ocr_ports.dart`, `presentation/state/ocr_controller.dart` |
| frontend | như trên | `mobile/lib/features/profile/presentation/screens/profile_screen.dart`, `features/consent/presentation/screens/account_deletion_screen.dart` |
| frontend | như trên | Test: `test/core/auth/*` (mới), `test/core/api/api_client_test.dart`, `test/core/sync/background_sync_test.dart`, `test/core/notification/device_token_coordinator_test.dart`, `test/features/auth/{auth_api_service,auth_controller,remote_auth_repository}_test.dart`, `test/app/app_shell_test.dart`, `test/features/consent/account_deletion_test.dart`, `test/features/medication_capture/{capture_services,ocr_api_repository,ocr_controller}_test.dart` |

Kết quả `python .agents/scripts/scope.py adhoc-20261209-jwt-session-revocation --stage implement`: "OK: mọi thay đổi nằm trong phạm vi" — log: `evidence/implement-scope.log`

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| backend | `ruff check .`; `pytest tests/unit tests/architecture` | ruff: 0 lỗi ở file đã sửa (`ruff check` + `format --check` trên `identity/` và test). pytest (2026-12-10, sau P28): 2845 / 11 / 0; không fail mới so với baseline (35 fail). Lần trước: 2820 / 33 | `evidence/implement-final-backend.log` |
| frontend | `flutter analyze`; `flutter test` (trong `frontend/mobile`) | analyze: không lỗi. test: 2180 / 0 / 2 | `evidence/implement-final-frontend.log` |
| backend | `supabase db reset && pytest tests/integration` | **chưa chạy** (không có Docker/Supabase CLI) | — |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test (task size L).

## 4. Migration

- File: `backend/supabase/migrations/20261209223800_auth_sessions.sql`. Bảng mới, không sửa migration cũ.
- RLS bật; `REVOKE ALL` khỏi `PUBLIC, anon, authenticated, service_role, worker_role`; `api_role` SELECT/INSERT/UPDATE/DELETE + policy; `worker_role` `SELECT (user_id)` + `DELETE` + 2 policy (AC18 đã sửa).
- Ràng buộc: hash đúng 32 byte; `revoked_at`/`revoked_reason` cùng null hoặc cùng có; `previous_refresh_token_hash`/`rotated_at` cùng null hoặc cùng có; `revoked_reason` thuộc 3 giá trị; `refresh_expires_at > created_at`.
- Index: `(user_id) WHERE revoked_at IS NULL`, `(user_id)`. Kiểm phiên mỗi request dùng khóa chính.
- **Chưa kiểm** `supabase db reset` trên máy này (không có Docker/Supabase CLI). Phải chạy ở giai đoạn test, trên máy có Supabase local.

## 5. Ghi chú cho người review

- Nhánh backend và frontend tạo từ `origin/main` (backend `8ff6a0d`, frontend `166118b`), mới hơn con trỏ superproject (backend `a869952`, frontend `78c7c43`) lần lượt 3 và 2 commit không liên quan (catalog/interaction, dietary sheet).
- `open_mobile_session` đặt trong `sign_in.py` thay vì `sessions.py` như bảng plan ghi, để tránh import vòng (`sessions.py` dùng `issue_app_session` của `sign_in.py`, còn `verify_mobile_otp` cần mở phiên). Cùng file trong phạm vi, không đổi hành vi.
- Refresh endpoint không dùng `get_uow`: chạy trong `with unit_of_work()`, raise 401 sau khi khối kết thúc để lần thu hồi do phát hiện dùng lại được commit.
- Hạn refresh: `now > refresh_expires_at` là hết hạn (đúng mốc vẫn còn hiệu lực), theo AC3a ("T1 + 14 ngày + 1 giây → 401") và AC3b ("T > T0 + 90 ngày → 401").
- `test_contract_auth.py`: với operation không có request body (logout, logout-all), bỏ 422 mà FastAPI tự sinh cho header `Authorization` khi so mã phản hồi; tiền lệ: `test_contract_openapi_parity` so bằng `<=`, contract `/me/notification-preferences` không liệt kê 422.
- `current_mobile_session`/`current_mobile_user`: lỗi DB giờ trả 503 `service_unavailable` (trước là 500), theo contract logout.
- Mobile, có trong bảng file nhưng không cần sửa:
  - `device_token_coordinator.dart` kiểm `session.isExpired`, nay mang nghĩa hạn refresh, nên tự không còn bỏ qua khi chỉ access hết hạn. Đã thêm test.
  - `reminder_launch_app.dart`, `reminder_action_background.dart` không gọi API, chỉ đọc có phiên hay không.
- `AuthController` giữ phiên trong RAM; mỗi lần refresh qua `ApiClient` hoặc `clientForSession` cập nhật phiên này. Isolate nền refresh thì RAM cũ đi; lần 401 kế tiếp `SessionRefresher` trả ngay phiên đã lưu, không gọi server. Hẹn giờ và lúc mở lại app gọi `checkSessionExpiry` đọc lại store, nên hạn đã trượt do isolate nền vẫn được tính.
- **Rủi ro cho giai đoạn test và review:** app chính và isolate nền có thể gửi cùng một refresh token trong một vòng mạng. Request sau rơi vào cửa sổ 30 giây và thay hash hiện hành. Nếu store giữ token của response đầu, lần refresh kế tiếp bị coi là dùng lại và phiên tự thu hồi. Đọc lại store thu hẹp nhưng không đóng hẳn khả năng này. Cần thử trên thiết bị: push `sync_request` khi app đang mở và access vừa hết hạn.
- `sessionKey` không gửi server. Phiên lưu thiếu `session_key` sẽ tự sinh khóa mới khi đọc; thực tế không xảy ra vì phiên cũ không có `refresh_token` đã bị bỏ.

## 6. Phát sinh

1. **[chặn] Phần mobile lớn hơn plan.** App dùng chuỗi access token làm khóa nhận diện phiên ở nhiều nơi ngoài bảng "File sẽ thay đổi". Với access token 15 phút được refresh, các nơi này sẽ hỏng:
   - `frontend/mobile/lib/app/app.dart`:
     - `_expiryTimer` gọi `handleUnauthorized()` khi tới `session.expiresAt`, tức đăng xuất người dùng sau 15 phút. Phải đổi sang hạn refresh.
     - `didChangeAppLifecycleState` gọi `handleUnauthorized()` khi `isExpired`.
     - `_tokenSession != session.accessToken` làm đăng ký lại device token sau mỗi lần refresh.
     - `familyAlertController.setSession(accessToken)` xóa dữ liệu cảnh báo người thân trong RAM sau mỗi lần refresh.
     - `_captures.bindSession(accessToken)` xóa ảnh chụp thuốc đang làm dở sau mỗi lần refresh.
   - `frontend/mobile/lib/features/medication_capture/**`: `OcrController` chụp `services.sessionToken` lúc tạo rồi gửi qua `ApiClient.postJson(sessionToken:)`. Token cũ sau 15 phút gây 401, và refresh tự động không áp dụng cho token truyền tay.
   - Đề xuất:
     - `AuthSession` thêm khóa phiên ổn định phía client (`sessionKey`, sinh khi đăng nhập, giữ nguyên qua refresh, không gửi server).
     - `app.dart` bind theo khóa này; hẹn giờ theo `refreshExpiresAt`.
     - OCR lấy token lúc gọi qua `authTokenProvider` + refresher thay vì chuỗi đã chụp.
   - Thêm vào bảng "File sẽ thay đổi": `frontend | mobile/lib/app/app.dart`, `frontend | mobile/lib/features/medication_capture/**`, `frontend | mobile/test/app/**`, `frontend | mobile/test/features/medication_capture/**`.
2. **[chặn, nhỏ] `backend/tests/unit/test_access_logs_api.py`** không có trong plan:
   - `test_admin_access_logs_non_admin_403_no_store__TC_AL_08` giả lập `_decode` trả payload `typ=mobile` không có `sid`. Sau thay đổi, test sẽ nhận 401 thay vì 403.
   - Trên máy này test đang fail sẵn (503, không có DB) nên lần chạy chưa lộ ra.
   - Sửa: thêm `sid` vào payload giả và giả lập `SqlSessions` (khoảng 2 dòng).
3. Máy hiện tại không có Docker/Supabase CLI:
   - Không chạy được `supabase db reset` (P1) và bất kỳ test nào cần Postgres.
   - 35 test unit fail sẵn vì 503.
   - Giai đoạn test cần chạy trên máy có Supabase local.
5. **[đã chốt 2026-12-09: người dùng đồng ý mặc định, chỉ `pending_upload`] "Bản ghi chưa đồng bộ" ở QD-05/QD-06.** Plan mục 1.2 ghi "gồm bản đang lỗi".
   - `DoseOutbox`/`LocalMedicationStore` hiện chỉ liệt kê `pending_upload`. Đếm cả `failed` phải sửa `core/contracts/dose_outbox.dart` và `core/storage/local_db/sqlite_dose_outbox.dart`, không có trong bảng file.
   - `failed` là bản ghi server từ chối vĩnh viễn (4xx), không bao giờ gửi lại được, và app chưa có cách xóa. Tính cả `failed` thì người dùng có bản ghi đó sẽ không bao giờ đăng xuất được.
   - Đã làm theo mặc định: chỉ `pending_upload` (gồm bản đang lỗi tạm thời, chờ gửi lại) chặn đăng xuất và kích hoạt `pending_owner_user_id`.
   - Muốn tính cả `failed`: reopen plan để thêm 2 file trên và cách xử lý bản ghi `failed`.
4. Ngoài 3 file ghi trong plan, P12–P13 (giai đoạn test) cần rà các test tích hợp còn lại tự ký token mobile. Đã rà: `test_device_tokens_api.py`, `test_linked_patients_api.py` chỉ ký token đã hết hạn nên vẫn đúng; các file admin không bị ảnh hưởng.
6. **[đã chốt 2026-12-10: người dùng đồng ý, plan đã duyệt lại, làm ở P28] Sửa H1 của review (`06-review.md`) ở server: khác cách làm trong plan mục 1.1 bước 4.**
   - Plan hiện tại: token cũ gửi lại trong 30 giây (GRACE) → cấp token *mới* C, thay hash hiện hành. Hệ quả: token B của lần refresh đầu mất hiệu lực; client nào lưu B sẽ bị `reuse_detected` (đã tái hiện: `evidence/review-M1-repro.log`).
   - Đề xuất: token kế tiếp suy ra tất định từ token trước. Secret mới = HMAC-SHA256(`session_jwt_secret`, `"drugtime-refresh-v1"` | `sid` | hash(A)), mã base64url.
     - CURRENT (gửi A hiện hành): tạo B như trên; ghi `refresh_token_hash = hash(B)`, `previous = hash(A)`, `rotated_at = now` (như cũ).
     - GRACE (gửi lại A trong 30 giây): tính lại đúng B từ `previous`; không đổi hash, `rotated_at`; chỉ cập nhật `last_used_at`; trả lại B và access token mới. Hai request đồng thời nhận cùng một refresh token.
     - Token đầu tiên lúc đăng nhập vẫn ngẫu nhiên. REUSE/DEAD, hạn 14/90 ngày, contract, schema, mobile: không đổi.
   - Đánh đổi: ai có cả `session_jwt_secret` lẫn quyền đọc `auth_sessions` suy ra được refresh token kế tiếp; người đó vốn đã ký giả được access token, nên không mở rộng rủi ro.
   - Cách khác đã loại: thêm cột hash "anh em" — cần migration mới (migration hiện tại đã áp lên DB cloud, không sửa được), nặng hơn.
   - File: `backend/src/drugtime/modules/identity/domain/session.py`, `application/sessions.py`, `tests/unit/test_identity_sessions.py` (đều có trong bảng file của plan). Test tích hợp thêm ở giai đoạn test: 2 refresh đồng thời trả cùng token, refresh tiếp bằng token đó → 200; kèm assert `service_role` (L1).
   - Cần: người dùng đồng ý, chạy `gate.py reopen adhoc-20261209-jwt-session-revocation plan` để cập nhật plan mục 1.1 bước 4, duyệt lại plan, rồi implement.


## Bước tiếp theo

- Đang chờ: người duyệt duyệt lại `04` (vòng P28).
- Việc cần làm: người duyệt duyệt implement bằng `gate.py` trong terminal của họ. Giai đoạn test: sửa `test_previous_token_within_grace_succeeds__AC5` (token GRACE phải bằng token B), mở rộng `test_concurrent_refresh…__AC17` (cùng `refresh_token`, refresh tiếp → 200) và `test_auth_sessions_grants__AC18` (`service_role`), chạy lại toàn bộ tích hợp, cập nhật Excel và `05`.
- Cập nhật lần cuối: 2026-12-10, Claude Code
