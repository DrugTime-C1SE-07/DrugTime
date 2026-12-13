---
task: adhoc-20261209-jwt-session-revocation
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 13:39 +0700
content_hash: sha256:272ba95e6df96595
inputs:
  01-requirement.md: sha256:87e84dfe1d47474f
  02-contract.md: sha256:6afb18c2fa754103
---

# adhoc-20261209-jwt-session-revocation · Plan

## 1. Giải pháp

### 1.1 Backend

**Bảng `auth_sessions`** (một dòng mỗi phiên `mobile`): `id` (= claim `sid`), `user_id`, `device_id`, `refresh_token_hash`, `previous_refresh_token_hash`, `rotated_at`, `created_at`, `last_used_at`, `refresh_expires_at`, `revoked_at`, `revoked_reason`.

**Refresh token có dạng `<sid>.<secret>`**: `secret` là 32 byte ngẫu nhiên (`secrets.token_urlsafe(32)`); DB chỉ lưu `sha256(secret)`.
- Lý do: contract 02 yêu cầu token **cũ hơn** token ngay trước đó cũng phải bị phát hiện và thu hồi cả phiên. Nếu chỉ lưu hash hiện tại và hash trước, token cũ hơn hai lần xoay không khớp dòng nào nên không biết thuộc phiên nào. Có `sid` ở đầu token thì luôn tra được phiên (khóa chính) rồi so hash.
- Client vẫn coi refresh token là chuỗi mờ (đúng contract). `sid` không phải bí mật; `secret` mới là bí mật.
- Cách bị loại: bảng lịch sử hash (thêm bảng, phình theo mỗi 15 phút), hoặc mảng hash trong dòng (tới khoảng 8.640 phần tử trong 90 ngày).

**Access token**: JWT HS256 như hiện tại, thêm claim `sid` cho phiên `mobile`, `exp` = `iat` + 15 phút. `issue_app_session` nhận thêm tham số `session_id`; phiên `admin_web` giữ nguyên (không `sid`).

**Quy tắc refresh** (một transaction, `SELECT … FOR UPDATE` trên dòng phiên theo `sid`; mọi so sánh hash dùng `hmac.compare_digest`):

1. Token sai định dạng, `sid` không tồn tại → 401.
2. Phiên đã thu hồi, hoặc `now > refresh_expires_at` → 401 (không ghi gì).
3. Hash khớp `refresh_token_hash` (token hiện hành) → xoay: `previous_refresh_token_hash = refresh_token_hash`, `rotated_at = now`, `refresh_token_hash = hash(kế tiếp)`, `last_used_at = now`, `refresh_expires_at = min(now + 14 ngày, created_at + 90 ngày)`. Token kế tiếp **suy ra tất định** từ token vừa gửi: secret = base64url(HMAC-SHA256(`session_jwt_secret`, `"drugtime-refresh-v1"` | `sid` | hash(token gửi lên))); refresh token = `<sid>.<secret>`. Token đầu tiên lúc đăng nhập vẫn ngẫu nhiên (`secrets.token_urlsafe(32)`).
4. Hash khớp `previous_refresh_token_hash` và `now - rotated_at ≤ 30 giây` (cửa sổ chịu lỗi) → tính lại **đúng** token kế tiếp đã cấp ở bước 3 (cùng công thức, từ `previous_refresh_token_hash`), trả lại token đó cùng access token mới; chỉ cập nhật `last_used_at`; **giữ nguyên** `refresh_token_hash`, `previous_refresh_token_hash`, `rotated_at`, `refresh_expires_at`. Như vậy client gửi lại token cũ do mất phản hồi, hoặc app và isolate nền cùng refresh một token, đều nhận cùng một refresh token hiện hành; cửa sổ không bị kéo dài. (Vòng sửa 2026-12-10, H1 của `06-review.md`: cách cũ cấp token mới ở bước này làm token của lần xoay đầu mất hiệu lực → `reuse_detected` oan.)
5. Còn lại (hash khớp token cũ hơn, hoặc khớp token trước nhưng quá 30 giây, hoặc không khớp gì với `sid` hợp lệ) → thu hồi: `revoked_at = now`, `revoked_reason = 'reuse_detected'` → 401.

Ở bước 5, việc thu hồi phải **được commit dù trả 401**. Use case trả kết quả (`Refreshed` / `Rejected`); handler HTTP chạy use case trong `with unit_of_work()` (commit khi thoát bình thường), rồi mới `raise Unauthorized` ngoài khối `with`. Không dùng `Depends(get_uow)` cho endpoint này, vì raise trong đó làm rollback.

**Kiểm phiên ở mỗi request** (`current_user` trong `dependencies.py`):
- `typ == mobile`: bắt buộc có claim `sid`; tra `auth_sessions` theo `id = sid AND user_id = sub AND revoked_at IS NULL` (khóa chính, một truy vấn). Không có → 401. Không kiểm `refresh_expires_at` ở đây vì access token luôn hết hạn trước (cấp cùng lúc với lần refresh, 15 phút).
- `typ == admin_web`: không kiểm `sid` (giữ nguyên, Q4 của 01).
- Thứ tự kiểm: giải mã JWT → `typ` → (mobile) phiên → user (`SqlUsers.get`) như hiện nay. Quyền vẫn đọc từ DB mỗi request (bất biến 4).

**Đăng nhập** (`verify_mobile_otp`): sau khi xác thực OTP và kiểm user như cũ, gọi `open_mobile_session(sessions, user_id, device_id, now)`: dọn phiên cũ đã thu hồi hoặc hết hạn của chính user đó, chèn dòng mới, trả access + refresh. Dọn ở đây thay vì job định kỳ (Q2).

**Đăng xuất**: dependency mới `current_mobile_session` trả `(CurrentUser, sid)` (dựa trên `current_mobile_user`, vẫn 403 `khong_co_quyen` với admin/`admin_web`). `logout`: `UPDATE … SET revoked_at, revoked_reason='logout' WHERE id = sid AND revoked_at IS NULL`. `logout-all`: `WHERE user_id = :u AND revoked_at IS NULL`, `revoked_reason='logout_all'`. Không kiểm trạng thái chờ xóa (contract: dùng được khi đang chờ xóa).

**Xóa tài khoản**: `SqlUsers.erase` thêm `DELETE FROM auth_sessions WHERE user_id = :u` trong cùng transaction CD9 (QD-35: xóa token). Bước này chạy bằng `worker_role`, được cấp `SELECT (user_id)` và `DELETE` (AC18 đã sửa).

**Cấu hình**: bỏ `mobile_session_days`; thêm `mobile_access_token_minutes = 15`, `mobile_refresh_idle_days = 14`, `mobile_session_max_days = 90`, `refresh_reuse_grace_seconds = 30`.

### 1.2 Mobile (Flutter)

- `AuthSession` thêm `refreshToken`, `refreshExpiresAt`. `isExpired` đổi nghĩa thành "refresh đã hết hạn" (phiên chết); thêm `isAccessExpired`. `fromJson` không có `refresh_token` (phiên lưu từ bản cũ) → coi như không có phiên (Q2 của 01: token cũ bị 401).
- `RemoteAuthRepository.getCurrentSession()` hiện xóa phiên khi `isExpired` (theo access token). Với access 15 phút, mọi lần mở app sau 15 phút sẽ bị đăng xuất; phải đổi sang kiểm `refreshExpiresAt`.
- **`SessionRefresher` (mới)**, nguồn sự thật duy nhất là secure storage:
  - `refresh(failedAccessToken)`: single-flight trong isolate. Đọc lại store; nếu access token đang lưu khác token vừa bị 401 và chưa hết hạn → trả token đó (isolate khác đã refresh). Ngược lại gọi `POST /auth/mobile/session/refresh` với refresh token đang lưu; 200 → ghi store, trả phiên mới; 401 → trả `null` (phiên chết); lỗi mạng/5xx → ném lỗi tạm thời.
  - Lý do: foreground, `background_sync`, `reminder_action_background`, `reminder_launch_app` đều đọc token riêng. Hai isolate cùng refresh bằng một token lưu, cách nhau quá 30 giây, sẽ bị coi là dùng lại và tự thu hồi phiên của chính người dùng. Đọc lại store trước khi refresh tránh điều này.
- **`ApiClient`**: gặp 401 và có `sessionRefresher` → refresh một lần; có token mới → gửi lại request đúng một lần; `null` → gọi `onUnauthorized` như hiện nay; lỗi tạm thời → ném `ApiException` `isTransient`, **không** đăng xuất (QD-06). Request gửi lại cũng 401 → `onUnauthorized`, không refresh lần hai.
- `clientForSession` (`main.dart:189`) đang chụp `session.accessToken` một lần; đổi sang đọc phiên hiện tại và dùng refresher.
- **Đăng xuất (QD-05)**: `AuthController.signOut` kiểm `DoseOutbox` còn bản ghi chưa đồng bộ (gồm bản đang lỗi) → ném `UnsyncedDataException`, không đăng xuất; màn hình gọi `signOut` hiện thông báo. Được phép thì gọi `POST /auth/logout` (lỗi mạng/5xx vẫn xóa token cục bộ, theo contract), rồi xóa store và dữ liệu người thân trong bộ nhớ (QD-29, đã có trong `beforeSignOut`).
- **Đăng nhập lại đúng tài khoản (QD-06, AC13)**: khi phiên chết (refresh 401) mà outbox còn bản ghi chưa đồng bộ, lưu `pending_owner_user_id` vào secure storage và **không** xóa outbox. Ở `verifyOtp`, nếu có `pending_owner_user_id` và `user_id` trả về khác: không lưu phiên mới, gọi `POST /auth/logout` bằng token mới để thu hồi nó, báo lỗi "Vui lòng đăng nhập đúng tài khoản trước đó để đồng bộ dữ liệu". Cùng tài khoản: xóa `pending_owner_user_id`, đồng bộ tiếp.
- **`device_id`**: tạo một lần (UUID v4 từ `Random.secure()`, vì `pubspec.yaml` chưa có gói `uuid`), lưu secure storage, gửi khi verify. Không xóa khi đăng xuất.
- **Khóa phiên ổn định phía client (`sessionKey`)** (bổ sung khi implement, Phát sinh 1 của `04`):
  - Hiện app lấy chuỗi access token làm khóa nhận diện phiên, ở các chỗ sau:
    - `app/app.dart`:
      - hẹn giờ hết hạn gọi `handleUnauthorized()` tại `expiresAt`;
      - bind `_captures.bindSession(token)` và `familyAlertController.setSession(token)`;
      - đăng ký device token khi `_tokenSession` đổi.
    - `account_deletion_screen.dart`: tải lại trạng thái xóa khi token đổi.
    - OCR (`OcrController`): chụp token lúc tạo, rồi gửi qua `postJson(sessionToken:)`.
  - Với access token 15 phút được refresh, các chỗ này sẽ hỏng:
    - đăng xuất sau 15 phút;
    - xóa ảnh chụp thuốc đang làm dở và dữ liệu cảnh báo người thân trong RAM;
    - đăng ký lại device token mỗi lần refresh;
    - OCR bị 401 với token cũ.
  - Cách làm:
    - `AuthSession` thêm `sessionKey`, chuỗi ngẫu nhiên sinh lúc `verifyOtp`. Refresh giữ nguyên giá trị này. Chỉ lưu trong secure storage, không gửi server.
    - `app.dart` và `account_deletion_screen.dart` dùng `sessionKey` làm khóa phiên. Hẹn giờ theo `refreshExpiresAt`.
    - OCR bỏ token truyền tay: `OcrMatchingRepository.match(text)` gọi `ApiClient` với `authTokenProvider` và refresher. `OcrController` kiểm phiên bằng `sessionKey`.
    - `ApiClient` với `sessionToken` truyền tay thì không refresh, giữ hành vi cũ. Sau thay đổi không còn nơi nào truyền tay token mobile.

### 1.3 Đối chiếu bất biến

| Bất biến | Cách giữ |
|---|---|
| 1. Client chỉ gọi Backend API | Không đổi; refresh/logout đều qua Backend API. |
| 2. PEP cho dữ liệu sức khỏe | Không đổi PEP; `current_user` chỉ thêm kiểm phiên trước bước PEP. Test truy cập chéo hiện có phải vẫn pass (AC20). |
| 3. `access_logs` | Không chạm. |
| 4. Phân quyền đọc từ DB mỗi request | Kiểm phiên và user đều từ DB mỗi request; không cache. |
| 5. Ghi nhận liều idempotent | Không đổi server; client gửi lại request sau refresh với cùng `client_uuid`. |
| 7. Múi giờ | Thời gian phiên là `timestamptz`; không hiển thị. |

## 2. Khảo sát

Quyết định nghiệp vụ đối chiếu lại: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md`, baseline `QD-2026-10-03-v1`; QD-06 (§7.2), QD-05 (§7.4), QD-29 (§8), QD-44 (§1), QD-35 (§10 Xóa tài khoản: "xóa … token"), tất cả ✅ (chốt trong baseline, chưa xác nhận triển khai, chưa có chữ ký Mentor).

| File đã đọc | Điều rút ra |
|---|---|
| `backend/src/drugtime/modules/identity/application/sign_in.py` | `verify_mobile_otp` gọi `issue_app_session(user_id, MOBILE, now)`; `issue_app_session` là hàm ký JWT thuần, được test gọi trực tiếp ở 35 chỗ. `decode_app_session` 401 `Invalid or expired session`. |
| `backend/src/drugtime/modules/identity/adapters/inbound/dependencies.py` | `current_user(authorization, uow)` tra `SqlUsers(uow).get`; `current_mobile_user` tự mở `unit_of_work()`. |
| `backend/src/drugtime/modules/identity/adapters/inbound/http.py` | Router `/auth` dùng `Depends(get_uow)`; mẫu `_errors(...)`, `AppSessionOut`, `MobileAuthResultOut`. |
| `backend/src/drugtime/modules/identity/adapters/outbound/sql_users.py` | `erase()` xóa `email_change_challenges`, `device_tokens`, tombstone `users`. |
| `backend/src/drugtime/modules/identity/api.py` | Mặt công khai; `_Eraser.erase_user` gọi `erase_user(SqlUsers(uow))`. Không cần import mới giữa các module. |
| `backend/src/drugtime/modules/consent/application/execute_erasure.py`, `backend/src/drugtime/runtime/job_runner.py` | Xóa tài khoản chạy ở worker; `tests/integration/test_deletion_lifecycle.py::test_real_worker_erasers_use_worker_role...` xác nhận dùng `worker_role`. |
| `backend/src/drugtime/shared/db.py` | `unit_of_work()` commit khi thoát bình thường, rollback khi có lỗi. |
| `backend/src/drugtime/shared/config.py` | `session_jwt_secret`, `mobile_session_days=10`, `admin_session_idle_minutes=20`. |
| `backend/supabase/migrations/20261111043000_email_change_verification.sql`, `20261119124000_deletion_challenge_erasure.sql` | Mẫu quyền: `ENABLE RLS`; `REVOKE ALL … FROM PUBLIC, anon, authenticated, service_role, worker_role`; `GRANT … TO api_role` + policy `TO api_role USING (true)`; worker được `DELETE` + `SELECT (user_id)` + policy riêng. Migration mới nhất trong worktree: `20261209024043_*`. |
| `backend/tests/integration/conftest.py` | `_auth(user_id)` ký token `mobile` không có phiên; dùng bởi fixture `auth` cho hầu hết test tích hợp. `role_engines` cho kiểm grant `api_role`/`worker_role`; `db` là kết nối quản trị. |
| `backend/tests/integration/test_mobile_login.py:768`, `test_profile_access.py:114`, `test_adherence_history_access.py:262` | Tự ký token `mobile` hợp lệ không có `sid` → sẽ 401. Các chỗ ký token đã hết hạn vẫn đúng (401 do `exp`). |
| `backend/tests/unit/test_identity_bearer.py` | Fake `SqlUsers` bằng `monkeypatch`, `uow=object()`; cần fake thêm kho phiên. |
| `backend/tests/unit/test_identity_auth.py` | Có `test_mobile_session_targets_10_days` (phải thay). |
| `backend/tests/unit/test_contract_auth.py` | So shape contract với OpenAPI của app cho `OPERATIONS`; `test_success_responses_carry_no_supabase_tokens` cấm chữ `refresh_token`; `_json_schema` giả định có request body. |
| `backend/tests/unit/test_ai_meal_images_pool.py`, `test_linked_patients_http.py` | Dùng `SESSION_JWT_SECRET`/`issue_app_session`; phần lớn override `current_user`. Cần chạy lại để biết có đi qua `current_user` thật với token mobile không. |
| `backend/tests/architecture/test_module_dependencies.py` | `identity` không phụ thuộc module nào; plan không thêm import giữa module. |
| `frontend/mobile/lib/core/api/api_client.dart` | 401 → `_onUnauthorized` nếu token chưa đổi; 403 `account_pending_deletion`; `ApiException.isTransient`. |
| `frontend/mobile/lib/features/auth/data/repositories/remote_auth_repository.dart` | `getCurrentSession()` xóa store khi `isExpired`; `signOut()` chỉ xóa store. |
| `frontend/mobile/lib/features/auth/data/sources/auth_session_store.dart` | Secure storage key `auth_session_v1`; `MemoryAuthSessionStore` cho test. |
| `frontend/mobile/lib/features/auth/presentation/state/auth_controller.dart` | `handleUnauthorized()` xóa phiên + `onSessionExpired`; `signOut()` chạy `beforeSignOut` rồi xóa store. Không có chặn QD-05. |
| `frontend/mobile/lib/main.dart` | `_buildApiClient` đọc token từ `AuthController` mỗi request; `clientForSession` chụp `session.accessToken`; `beforeSignOut`/`onSessionExpired` dọn dữ liệu cục bộ, không đụng outbox. |
| `frontend/mobile/lib/core/sync/background_sync.dart`, `lib/app/reminder_launch_app.dart`, `lib/core/notification/reminder_action_background.dart` | Đọc `SecureAuthSessionStore()` trực tiếp và tạo `ApiClient` với token cố định. |
| `frontend/mobile/lib/core/contracts/dose_outbox.dart` | `getPendingLogs()`, `markFailed` (cần xác nhận `getPendingLogs` có gồm bản đang lỗi; xem Q3). |
| `frontend/mobile/lib/features/profile/presentation/screens/profile_screen.dart`, `lib/core/security/app_lock_screen.dart`, `lib/features/consent/presentation/screens/account_deletion_screen.dart` | Ba nơi gọi `signOut`. |
| `frontend/mobile/pubspec.yaml` | Không có gói `uuid`; đã có `flutter_secure_storage`. |
| `tests/e2e/mobile_login/run_e2e.py` | Không khẳng định thời hạn phiên; không cần sửa. |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule; được dùng glob, ví dụ `src/<module>/auth/**`. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| api_contract | `openapi.json` | sửa | Đã sửa ở giai đoạn contract (đã duyệt); implement chỉ sửa nếu phát hiện lệch với code và phải ghi vào Phát sinh |
| backend | `supabase/migrations/*_auth_sessions.sql` | thêm | Bảng `auth_sessions`, ràng buộc, index, RLS, grant |
| backend | `src/drugtime/shared/config.py` | sửa | Thay `mobile_session_days` bằng 4 cấu hình phiên |
| backend | `src/drugtime/modules/identity/domain/user.py` | sửa | `AppSession` thêm `session_id`, `refresh_token`, `refresh_expires_at` (tùy chọn) |
| backend | `src/drugtime/modules/identity/domain/session.py` | thêm | Quy tắc thuần: tạo/tách refresh token, hash, tính `refresh_expires_at`, phân loại lần refresh (hiện hành / cửa sổ / dùng lại / hết hạn) |
| backend | `src/drugtime/modules/identity/application/ports.py` | sửa | Protocol `SessionRepository` |
| backend | `src/drugtime/modules/identity/application/sessions.py` | thêm | Use case `open_mobile_session`, `refresh_mobile_session`, `logout_session`, `logout_all_sessions` |
| backend | `src/drugtime/modules/identity/application/sign_in.py` | sửa | `issue_app_session` nhận `session_id`; `verify_mobile_otp` mở phiên qua `open_mobile_session`, nhận `device_id`; `_session_to_dict` thêm field refresh |
| backend | `src/drugtime/modules/identity/adapters/outbound/sql_sessions.py` | thêm | `SqlSessions`: insert, get_for_update, rotate, revoke, revoke_all, is_active, purge_stale |
| backend | `src/drugtime/modules/identity/adapters/outbound/sql_users.py` | sửa | `erase()` xóa `auth_sessions` của user |
| backend | `src/drugtime/modules/identity/adapters/inbound/dependencies.py` | sửa | `current_user` kiểm `sid` cho phiên `mobile`; thêm `current_mobile_session` |
| backend | `src/drugtime/modules/identity/adapters/inbound/http.py` | sửa | `device_id` trong `OtpVerifyRequest`; `MobileAppSessionOut`; 3 endpoint mới |
| backend | `tests/unit/test_identity_sessions.py` | thêm | Unit test quy tắc phiên và use case |
| backend | `tests/unit/test_identity_auth.py` | sửa | Thay test 10 ngày; verify trả refresh |
| backend | `tests/unit/test_identity_bearer.py` | sửa | Fake kho phiên; token mobile cần `sid`; admin không cần |
| backend | `tests/unit/test_contract_auth.py` | sửa | Thêm 3 operation, xử lý không có body, chỉ cấm token Supabase |
| backend | `tests/unit/test_ai_meal_images_pool.py` | sửa | Chỉ khi chạy lại thấy fail vì token mobile thiếu phiên |
| backend | `tests/unit/test_linked_patients_http.py` | sửa | Chỉ khi chạy lại thấy fail vì token mobile thiếu phiên |
| backend | `tests/unit/test_access_logs_api.py` | sửa | TC_AL_08 giả lập payload `typ=mobile` thiếu `sid`: thêm `sid` và giả lập `SqlSessions` |
| backend | `tests/integration/conftest.py` | sửa | `_auth` mở phiên thật qua `open_mobile_session` |
| backend | `tests/integration/test_auth_sessions.py` | thêm | Test tích hợp AC1–AC11, AC16–AC18 |
| backend | `tests/integration/test_mobile_login.py` | sửa | Token hợp lệ tạo qua phiên thật |
| backend | `tests/integration/test_profile_access.py` | sửa | Token hợp lệ tạo qua phiên thật |
| backend | `tests/integration/test_adherence_history_access.py` | sửa | Token hợp lệ tạo qua phiên thật |
| backend | `tests/integration/test_deletion_lifecycle.py` | sửa | Xóa tài khoản bằng `worker_role` xóa luôn `auth_sessions` |
| frontend | `mobile/lib/features/auth/**` | sửa | `AuthSession`, API service (refresh, logout), store, repository, controller (QD-05, đúng tài khoản) |
| frontend | `mobile/lib/core/auth/**` | thêm | `SessionRefresher`, `DeviceIdStore`, `PendingOwnerStore` |
| frontend | `mobile/lib/core/api/api_client.dart` | sửa | 401 → refresh một lần, gửi lại một lần |
| frontend | `mobile/lib/core/sync/background_sync.dart` | sửa | Dùng refresher, token từ store |
| frontend | `mobile/lib/app/reminder_launch_app.dart` | sửa | Phiên còn hiệu lực theo refresh; dùng refresher |
| frontend | `mobile/lib/core/notification/reminder_action_background.dart` | sửa | Dùng refresher |
| frontend | `mobile/lib/core/notification/device_token_coordinator.dart` | sửa | Không bỏ qua gọi API chỉ vì access token hết hạn |
| frontend | `mobile/lib/main.dart` | sửa | Nối refresher, `clientForSession`, outbox vào `AuthController` |
| frontend | `mobile/lib/app/app_preview_session.dart` | sửa | Theo interface `AuthRepository` mới |
| frontend | `mobile/lib/features/profile/presentation/screens/profile_screen.dart` | sửa | Thông báo khi bị chặn đăng xuất (QD-05) |
| frontend | `mobile/lib/core/security/app_lock_screen.dart` | sửa | Thông báo khi bị chặn đăng xuất (QD-05) |
| frontend | `mobile/lib/features/consent/presentation/screens/account_deletion_screen.dart` | sửa | Xử lý `UnsyncedDataException` khi đăng xuất |
| frontend | `mobile/test/core/auth/**` | thêm | Test refresher, device id, pending owner |
| frontend | `mobile/test/core/api/api_client_test.dart` | sửa | Test 401 → refresh → retry |
| frontend | `mobile/test/features/auth/**` | sửa | Test entity, repository, controller, API service |
| frontend | `mobile/test/core/sync/background_sync_test.dart` | sửa | Background sync refresh |
| frontend | `mobile/test/core/notification/device_token_coordinator_test.dart` | sửa | Không bỏ qua khi access hết hạn |
| frontend | `mobile/lib/app/app.dart` | sửa | Khóa phiên theo `sessionKey`; hẹn giờ theo `refreshExpiresAt`; không gọi `handleUnauthorized` khi chỉ access token hết hạn |
| frontend | `mobile/lib/features/medication_capture/**` | sửa | OCR lấy token qua `ApiClient` (có refresh) thay vì token truyền tay; kiểm phiên bằng `sessionKey` |
| frontend | `mobile/test/app/**` | sửa | Test app shell/nhắc thuốc theo `AuthSession` mới; không đăng xuất khi access token hết hạn |
| frontend | `mobile/test/features/medication_capture/**` | sửa | Test OCR theo chữ ký `match(text)` mới; refresh không xóa ảnh đang chụp |
| frontend | `mobile/test/features/consent/**` | sửa | Test màn xóa tài khoản: không tải lại khi chỉ access token đổi; chặn đăng xuất QD-05 |

## 4. Checklist

Backend:

- [ ] P0 [backend] Dựng môi trường test: venv từ `pyproject.toml` (môi trường hiện thiếu `anthropic`), chạy `pytest tests/unit tests/architecture` trên code chưa sửa, lưu baseline — file: (không sửa file) — AC: AC20 — xong khi: có `evidence/implement-baseline-unit.log` và biết các test đang fail sẵn (nếu có).
- [ ] P1 [backend] Migration `auth_sessions` theo mục 6 (tạo bằng `supabase migration new auth_sessions`) — file: `supabase/migrations/*_auth_sessions.sql` — AC: AC18 — xong khi: `supabase db reset` không lỗi, log `evidence/implement-db-reset.log`.
- [ ] P2 [backend] Cấu hình: bỏ `mobile_session_days`, thêm `mobile_access_token_minutes=15`, `mobile_refresh_idle_days=14`, `mobile_session_max_days=90`, `refresh_reuse_grace_seconds=30` — file: `src/drugtime/shared/config.py` — AC: AC1, AC3a, AC3b, AC5 — xong khi: grep không còn `mobile_session_days` trong `src/` và `tests/`.
- [ ] P3 [backend] Quy tắc thuần trong `domain/session.py`: `new_refresh_token(sid) -> (token, hash)`; `split_refresh_token(token) -> (sid, secret) | None` (sai định dạng → None); `hash_secret`; `next_refresh_expiry(now, created_at, idle, max)`; `classify_refresh(row, presented_hash, now, grace) -> CURRENT | GRACE | REUSE | DEAD` theo bước 2–5 mục 1.1 — file: `src/drugtime/modules/identity/domain/session.py` — AC: AC3a, AC3b, AC4, AC5, AC6 — xong khi: unit test mục 5 cho module này pass.
- [ ] P4 [backend] `AppSession` thêm `session_id: UUID | None`, `refresh_token: str | None`, `refresh_expires_at: datetime | None`; `issue_app_session(user_id, type, now, *, session_id=None)`: mobile dùng `mobile_access_token_minutes` và thêm claim `sid`; admin không đổi — file: `src/drugtime/modules/identity/domain/user.py`, `src/drugtime/modules/identity/application/sign_in.py` — AC: AC1, AC10 — xong khi: token mobile có `sid` và `exp - iat = 900`; test admin hiện có pass.
- [ ] P5 [backend] Port `SessionRepository` và `SqlSessions` (SQL tham số hóa; `get_for_update` dùng `SELECT … FOR UPDATE`; `purge_stale(user_id, now)` xóa dòng đã thu hồi hoặc hết hạn) — file: `src/drugtime/modules/identity/application/ports.py`, `src/drugtime/modules/identity/adapters/outbound/sql_sessions.py` — AC: AC1, AC3, AC7, AC8, AC17 — xong khi: test tích hợp mức repository (trong `test_auth_sessions.py`) chèn/xoay/thu hồi được bằng `api_role`.
- [ ] P6 [backend] Use case `application/sessions.py`: `open_mobile_session` (purge_stale + insert + issue); `refresh_mobile_session` trả `Refreshed(result)` hoặc `Rejected` (khi REUSE thì đã ghi thu hồi trong cùng transaction); `logout_session(sid)`; `logout_all_sessions(user_id)` — file: `src/drugtime/modules/identity/application/sessions.py` — AC: AC1, AC3–AC8, AC17 — xong khi: unit test với fake repository pass.
- [ ] P7 [backend] `verify_mobile_otp` nhận `device_id`, mở phiên qua `open_mobile_session`; `_session_to_dict` thêm `refresh_token`, `refresh_expires_at` khi có — file: `src/drugtime/modules/identity/application/sign_in.py` — AC: AC1 — xong khi: unit test verify trả đủ field, `expires_in == 900`.
- [ ] P8 [backend] `current_user`: nhánh `typ` tường minh; `mobile` bắt buộc `sid` và `SqlSessions.is_active(sid, user_id)`; thiếu/không hoạt động → 401 `Invalid or expired session`; thêm `current_mobile_session` trả `(user, sid)` — file: `src/drugtime/modules/identity/adapters/inbound/dependencies.py` — AC: AC2, AC4, AC7, AC8, AC11 — xong khi: unit test bearer pass cho 4 trường hợp (có phiên, không `sid`, phiên đã thu hồi, admin không `sid`).
- [ ] P9 [backend] HTTP: `OtpVerifyRequest.device_id: UUID | None`; `MobileAppSessionOut` (field bắt buộc như contract); `POST /auth/mobile/session/refresh` (chạy trong `with unit_of_work()`, raise 401 sau khi khối kết thúc; 503 khi lỗi DB); `POST /auth/logout`, `POST /auth/logout-all` (204, `responses` 401/403/503) — file: `src/drugtime/modules/identity/adapters/inbound/http.py` — AC: AC3–AC8, AC19 — xong khi: OpenAPI sinh từ app có đủ 3 operation với đúng mã trạng thái như `02-contract.md`.
- [ ] P10 [backend] `SqlUsers.erase` thêm `DELETE FROM auth_sessions WHERE user_id = :u` — file: `src/drugtime/modules/identity/adapters/outbound/sql_users.py` — AC: AC9 — xong khi: test xóa tài khoản bằng `worker_role` cho 0 dòng `auth_sessions` của user.
- [ ] P11 [backend] Sửa test unit có sẵn: thay `test_mobile_session_targets_10_days` bằng test 15 phút + refresh; fake kho phiên trong `test_identity_bearer.py`; `test_contract_auth.py` thêm 3 operation, xử lý operation không có body, chỉ cấm chuỗi token Supabase (`supabase`, `provider_token`, `provider_refresh_token`) và cho phép `session.refresh_token` của `MobileAppSession`; chạy `test_ai_meal_images_pool.py`, `test_linked_patients_http.py` và sửa nếu fail vì thiếu phiên — file: các file test unit trong bảng mục 3 — AC: AC19, AC20 — xong khi: `pytest tests/unit tests/architecture` pass, log `evidence/implement-unit.log`.
- [ ] P12 [backend] `conftest._auth(user_id)` mở phiên thật bằng `open_mobile_session` trong `unit_of_work()` khi user tồn tại; user không tồn tại thì vẫn ký token không phiên (kết quả 401 như trước) — file: `tests/integration/conftest.py` — AC: AC20 — xong khi: các test tích hợp đang dùng fixture `auth` pass như baseline.
- [ ] P13 [backend] Sửa 3 test tích hợp tự ký token mobile hợp lệ sang dùng phiên thật — file: `tests/integration/test_mobile_login.py`, `tests/integration/test_profile_access.py`, `tests/integration/test_adherence_history_access.py` — AC: AC20 — xong khi: 3 file pass.
- [ ] P14 [backend] Test tích hợp mới `test_auth_sessions.py` theo bảng mục 5 (giả lập thời gian bằng cách lùi `created_at`/`rotated_at`/`refresh_expires_at` qua fixture `db`, và truyền `now` vào use case khi gọi trực tiếp) — file: `tests/integration/test_auth_sessions.py` — AC: AC1–AC11, AC16–AC18 — xong khi: pass, log `evidence/implement-integration-auth.log`.
- [ ] P15 [backend] Test xóa tài khoản xóa phiên — file: `tests/integration/test_deletion_lifecycle.py` — AC: AC9, AC18 — xong khi: pass.
- [ ] P11a [backend] `test_access_logs_api.py::test_admin_access_logs_non_admin_403_no_store__TC_AL_08`: payload giả có `sid`, giả lập `SqlSessions.is_active` trả `True` — file: `tests/unit/test_access_logs_api.py` — AC: AC20 — xong khi: test không còn nhận 401 do thiếu `sid` (trên máy không có DB vẫn fail 503 như baseline; kiểm 403 ở giai đoạn test trên máy có DB).
- [ ] P28 [backend] Sửa H1: token kế tiếp tất định (mục 1.1 bước 3–4). `domain/session.py`: thêm `successor_refresh_token(sid, presented_hash, key) -> (token, hash)`; `application/sessions.py`: CURRENT dùng hàm này, GRACE trả lại token kế tiếp đã có và chỉ cập nhật `last_used_at` (thêm `SessionRepository.touch(session_id, now)` trong `ports.py`/`sql_sessions.py`) — file: `src/drugtime/modules/identity/domain/session.py`, `src/drugtime/modules/identity/application/sessions.py`, `src/drugtime/modules/identity/application/ports.py`, `src/drugtime/modules/identity/adapters/outbound/sql_sessions.py`, `tests/unit/test_identity_sessions.py` — AC: AC5, AC12, AC17 — xong khi: unit `test_grace_returns_same_successor_token`, `test_first_successor_survives_concurrent_refresh__H1` pass (test thứ hai fail trước khi sửa, log `evidence/implement-P28-red.log`, `evidence/implement-P28.log`); toàn bộ unit backend không fail mới.
- [ ] P16 [backend] Chạy toàn bộ `ruff check .`, `pytest tests/unit tests/architecture`, `supabase db reset && pytest tests/integration` — file: (không sửa) — AC: AC20 — xong khi: pass hoặc chỉ còn fail giống baseline P0, có log.

Mobile:

- [ ] P17 [frontend] `AuthSession`: thêm `refreshToken`, `refreshExpiresAt`, `sessionKey` (sinh lúc đăng nhập, giữ qua refresh), `isAccessExpired`; `isExpired` theo `refreshExpiresAt`; `fromJson` thiếu `refresh_token` → `FormatException` (store coi là không có phiên) — file: `mobile/lib/features/auth/domain/entities/auth_session.dart` — AC: AC12, AC13 — xong khi: test entity pass.
- [ ] P18 [frontend] API service: `verifyMobileOtp` gửi `device_id`; thêm `refreshMobileSession(refreshToken)`, `logout(accessToken)`, `logoutAll(accessToken)`; phân biệt 401 với lỗi tạm thời — file: `mobile/lib/features/auth/data/**` — AC: AC12–AC15 — xong khi: `auth_api_service_test.dart` pass.
- [ ] P19 [frontend] `DeviceIdStore` (UUID v4 từ `Random.secure()`, lưu secure storage, không xóa khi đăng xuất) và `PendingOwnerStore` (`pending_owner_user_id`) — file: `mobile/lib/core/auth/**` — AC: AC13 — xong khi: test pass (id ổn định giữa hai lần đọc, đúng định dạng UUID v4).
- [ ] P20 [frontend] `SessionRefresher` single-flight, đọc lại store trước khi refresh, ghi store sau 200, `null` khi 401, ném lỗi tạm thời khi mạng/5xx — file: `mobile/lib/core/auth/session_refresher.dart` — AC: AC12, AC13, AC14 — xong khi: test refresher pass (gồm hai lời gọi đồng thời chỉ một request, và trường hợp store đã có token mới).
- [ ] P21 [frontend] `ApiClient`: tham số `sessionRefresher`; 401 → refresh một lần → retry một lần; `null` → `onUnauthorized`; lỗi tạm thời → `ApiException(isTransient: true)` không gọi `onUnauthorized` — file: `mobile/lib/core/api/api_client.dart` — AC: AC12, AC13, AC14 — xong khi: `api_client_test.dart` pass.
- [ ] P22 [frontend] `RemoteAuthRepository.getCurrentSession()` chỉ xóa khi refresh hết hạn; `signOut` gọi `logout` (bỏ qua lỗi mạng/5xx) rồi xóa store — file: `mobile/lib/features/auth/data/**` — AC: AC15 — xong khi: `remote_auth_repository_test.dart` pass.
- [ ] P23 [frontend] `AuthController`: `signOut` chặn khi outbox còn bản ghi chưa đồng bộ (`UnsyncedDataException`); `handleUnauthorized` lưu `pending_owner_user_id` khi outbox còn dữ liệu và không xóa outbox; `verifyOtp` từ chối tài khoản khác `pending_owner_user_id` (thu hồi phiên mới bằng `logout`, không lưu) — file: `mobile/lib/features/auth/presentation/state/auth_controller.dart`, `mobile/lib/features/auth/domain/repositories/auth_repository.dart` — AC: AC13, AC15 — xong khi: `auth_controller_test.dart` pass các ca mục 5.
- [ ] P24 [frontend] Ba màn gọi `signOut` hiện thông báo "Còn dữ liệu chưa đồng bộ. Vui lòng đồng bộ trước khi đăng xuất" khi bắt `UnsyncedDataException` — file: `mobile/lib/features/profile/presentation/screens/profile_screen.dart`, `mobile/lib/core/security/app_lock_screen.dart`, `mobile/lib/features/consent/presentation/screens/account_deletion_screen.dart` — AC: AC15 — xong khi: widget test hoặc test controller xác nhận không xóa phiên.
- [ ] P25 [frontend] Nối dây: `main.dart` (`_buildApiClient`, `clientForSession` đọc phiên hiện tại + refresher, truyền outbox vào controller), `background_sync.dart`, `reminder_launch_app.dart`, `reminder_action_background.dart` dùng refresher; `device_token_coordinator.dart` không bỏ qua khi chỉ access hết hạn; `app_preview_session.dart` theo interface mới — file: các file tương ứng trong bảng mục 3 — AC: AC12, AC14 — xong khi: `flutter analyze` sạch và test `background_sync_test.dart`, `device_token_coordinator_test.dart` pass.
- [ ] P25a [frontend] `app.dart`: `_captures.bindSession`, `familyAlertController.setSession`, `_tokenSession` dùng `sessionKey` thay vì access token; `_expiryTimer` theo `refreshExpiresAt`; `didChangeAppLifecycleState` chỉ gọi `handleUnauthorized` khi refresh hết hạn (`isExpired` mới). `account_deletion_screen.dart` khóa theo `sessionKey` — file: `mobile/lib/app/app.dart`, `mobile/lib/features/consent/presentation/screens/account_deletion_screen.dart` — AC: AC12 — xong khi: test app (`test/app/**`) pass, có test "access token đổi do refresh không xóa ảnh đang chụp, không đăng xuất".
- [ ] P25b [frontend] OCR: `OcrMatchingRepository.match(text, {limit})` bỏ `sessionToken`; `RemoteOcrMatchingRepository` gọi `postJson` không truyền token (dùng provider + refresher của `ApiClient`); `CaptureServices.bindSession(sessionKey)`, `OcrController` kiểm `sameSession` bằng `sessionKey` — file: `mobile/lib/features/medication_capture/**` — AC: AC12 — xong khi: `test/features/medication_capture/**` pass, có test "match không gửi token truyền tay; 401 đi qua refresh".
- [ ] P26 [frontend] Chạy `flutter test` toàn bộ — file: (không sửa) — AC: AC12–AC15 — xong khi: pass, log `evidence/implement-flutter-test.log`.

Chung:

- [ ] P27 Kiểm phạm vi `python .agents/scripts/scope.py adhoc-20261209-jwt-session-revocation --stage implement` — AC: — — xong khi: không có file ngoài bảng mục 3.

### Quyết định nghiệp vụ áp dụng (truy vết)

| Quy tắc (mã, mục nguồn) | AC | Bước | Test |
|---|---|---|---|
| QD-06 §7.2: 401 → refresh một lần, gửi lại một lần | AC12 | P20, P21, P25 | `api_client_test`: `refreshes once and retries once on 401`; `session_refresher_test`: `concurrent callers share one refresh` |
| QD-06 §7.2: refresh hết hạn/thu hồi hoặc vẫn 401 → dừng đồng bộ, giữ dữ liệu, đăng nhập lại đúng tài khoản | AC6, AC13 | P8, P9, P21, P23 | `test_refresh_rejects_*` (tích hợp); `auth_controller_test`: `keeps outbox and records pending owner on dead session`, `rejects login as different account while pending owner set` |
| QD-06 §7.2: refresh lỗi mạng/máy chủ → thử lại, không xóa dữ liệu | AC14 | P20, P21 | `api_client_test`: `transient refresh error does not sign out` |
| QD-05 §7.4: không đăng xuất khi còn dữ liệu chưa đồng bộ | AC15 | P23, P24 | `auth_controller_test`: `signOut blocked while outbox has pending or failed logs` |
| QD-29 §8: xóa dữ liệu người thân khi đăng xuất/phát hiện thu hồi | AC15 | P23 (giữ `beforeSignOut`/`onSessionExpired` hiện có) | `auth_controller_test`: `signOut clears session and calls cleanup` |
| QD-44 §1 (hàng 2): có khả năng thu hồi mọi phiên | AC8 | P6, P9 | `test_logout_all_revokes_every_session` |
| QD-35 §10: hết hạn hủy thì xóa … token | AC9 | P10, P15 | `test_erasure_deletes_auth_sessions_as_worker_role` |

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `test_identity_sessions.py::test_new_refresh_token_embeds_sid_and_hash_matches` | AC1, AC16 | backend |
| `test_identity_sessions.py::test_split_rejects_malformed_tokens` (rỗng, không có `.`, `sid` không phải UUID) | AC6 | backend |
| `test_identity_sessions.py::test_next_expiry_slides_14_days` | AC3a | backend |
| `test_identity_sessions.py::test_next_expiry_capped_at_90_days` (biên: đúng T0+76 ngày, T0+90 ngày) | AC3b | backend |
| `test_identity_sessions.py::test_classify_current_grace_reuse_dead` với mốc T0 (đăng nhập, token A), T1 (xoay A→B), T1+30s (gửi A: GRACE), T1+31s (gửi A: REUSE), sau 2 lần xoay gửi A (REUSE), quá `refresh_expires_at` (DEAD), phiên đã thu hồi (DEAD) | AC4, AC5, AC6 | backend |
| `test_identity_sessions.py::test_grace_hit_keeps_previous_hash_and_rotated_at` | AC5 | backend |
| `test_identity_sessions.py::test_grace_returns_same_successor_token` (P28) | AC5, AC17 | backend |
| `test_identity_sessions.py::test_first_successor_survives_concurrent_refresh__H1` (P28): A→B, gửi lại A trong 30 giây, rồi refresh bằng B sau 15 phút → thành công | AC12, AC17 | backend |
| `test_identity_sessions.py::test_refresh_reuse_returns_rejected_and_revokes` (fake repo) | AC4 | backend |
| `test_identity_sessions.py::test_logout_and_logout_all` (fake repo) | AC7, AC8 | backend |
| `test_identity_auth.py::test_mobile_access_token_is_15_minutes_with_sid` (thay test 10 ngày) | AC1 | backend |
| `test_identity_auth.py::test_mobile_verify_returns_refresh_fields` | AC1 | backend |
| `test_identity_bearer.py::test_mobile_token_without_sid_rejected` | AC11 | backend |
| `test_identity_bearer.py::test_mobile_token_with_revoked_session_rejected` | AC4, AC7 | backend |
| `test_identity_bearer.py::test_admin_token_does_not_need_sid` | AC10 | backend |
| `test_contract_auth.py` (3 operation mới, shape khớp) | AC19 | backend |
| `auth_session_test.dart`: `isExpired follows refresh expiry`, `legacy json without refresh token is rejected` | AC12, AC13 | frontend |
| `session_refresher_test.dart`: `concurrent callers share one refresh`, `uses token already refreshed by another isolate`, `returns null on 401`, `throws transient on 5xx and network` | AC12, AC13, AC14 | frontend |
| `api_client_test.dart`: `refreshes once and retries once on 401`, `second 401 after retry signs out without second refresh`, `transient refresh error does not sign out` | AC12, AC14 | frontend |
| `remote_auth_repository_test.dart`: `keeps session when only access token expired`, `signOut calls logout and clears store even on network error` | AC15 | frontend |
| `auth_controller_test.dart`: `signOut blocked while outbox has pending or failed logs`, `keeps outbox and records pending owner on dead session`, `rejects login as different account while pending owner set`, `same account login clears pending owner` | AC13, AC15 | frontend |
| `device_id_store_test.dart`: `generates stable uuid v4` | (Q5 của 01) | frontend |
| `background_sync_test.dart`: `refreshes on 401 using stored session` | AC12 | frontend |
| `device_token_coordinator_test.dart`: `does not skip when only access token expired` | AC12 | frontend |
| `test/app/app_shell_test.dart`: `access token refresh keeps captures, family alerts and session` (access token đổi, `sessionKey` giữ nguyên → không `bindSession` lại, không đăng xuất, không đăng ký lại device token); `expiry timer follows refresh expiry` | AC12 | frontend |
| `test/features/medication_capture/ocr_api_repository_test.dart`: `match sends no explicit session token`; `ocr_controller_test.dart`: `refresh does not invalidate ocr session` | AC12 | frontend |
| `test_access_logs_api.py::test_admin_access_logs_non_admin_403_no_store__TC_AL_08` (sửa giả lập) | AC20 | backend |

### Tích hợp

Tất cả trong `backend/tests/integration/test_auth_sessions.py` (vai trò integration-test) trừ dòng cuối.

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| `test_verify_opens_session_and_returns_refresh` | AC1 | 1 dòng `auth_sessions`; `exp - iat = 900`; token có `sid` |
| `test_access_token_with_active_session_accepted` | AC2 | Gọi một endpoint cần đăng nhập |
| `test_refresh_rotates_and_slides_expiry` | AC3, AC3a | Token cũ không còn là hiện hành |
| `test_refresh_after_14_idle_days_rejected` | AC3a | Lùi `refresh_expires_at` qua `db` |
| `test_refresh_capped_at_90_days` | AC3b | Lùi `created_at` 80 ngày → `refresh_expires_at = created_at + 90`; lùi 91 ngày → 401 |
| `test_reuse_after_grace_revokes_session_and_access` | AC4 | Lùi `rotated_at` 31 giây; sau đó access token của phiên → 401 ở request kế tiếp; `revoked_reason = reuse_detected` đã commit |
| `test_reuse_of_older_token_revokes_session` | AC4 | Xoay hai lần, gửi token đầu |
| `test_previous_token_within_grace_succeeds` | AC5 | Không thu hồi |
| `test_refresh_rejects_unknown_malformed_expired_revoked_with_same_detail` | AC6 | Cùng `detail` cho mọi nguyên nhân |
| `test_logout_revokes_only_current_session` | AC7 | Phiên B của cùng user vẫn 200; kịch bản "thu hồi có hiệu lực ngay ở request kế tiếp" |
| `test_logout_all_revokes_every_session` | AC8 | |
| `test_erased_account_sessions_rejected` | AC9 | Qua luồng erase thật |
| `test_admin_flow_unchanged_and_cross_type_rejected` | AC10 | Refresh mobile với token admin → 401; logout bằng token admin → 403 |
| `test_token_without_sid_rejected` | AC11 | Token cũ ký không `sid` |
| `test_db_stores_only_refresh_hash` | AC16 | Cột hash ≠ secret; không có chuỗi token trong DB |
| `test_concurrent_refresh_no_500_single_current_token` | AC17 | Hai luồng, dùng fixture `wait_for_lock_waiters`; kết quả 200/200 hoặc 200/401, không 500; đúng một hash hiện hành; (P28) các response 200 có cùng `refresh_token`, và refresh tiếp bằng token đó → 200 |
| `test_auth_sessions_grants` | AC18 | `anon`/`authenticated` không đọc được; `api_role` SELECT/INSERT/UPDATE/DELETE được; `worker_role` chỉ SELECT (`user_id`) và DELETE, INSERT/UPDATE bị từ chối; `service_role` bị từ chối (L1 của review) |
| Toàn bộ bộ tích hợp hiện có (truy cập chéo 403 + `denied`, rút consent → 403) | AC20; kịch bản chất lượng "truy cập chéo", "rút consent" | Chạy lại sau P12–P13 |
| `test_deletion_lifecycle.py::test_erasure_deletes_auth_sessions_as_worker_role` | AC9, AC18 | Trong file có sẵn |

Kịch bản "gửi lại cùng `client_uuid` → một bản ghi liều": không thêm test server (server không đổi); phía client, `api_client_test` khẳng định request được gửi lại nguyên body (cùng `client_uuid`).

## 6. Migration

File mới `backend/supabase/migrations/<timestamp>_auth_sessions.sql`, tạo bằng `supabase migration new auth_sessions`. Không sửa migration cũ. Chạy trọn trong một transaction.

```
CREATE TABLE auth_sessions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  device_id uuid,
  refresh_token_hash bytea NOT NULL CHECK (octet_length(refresh_token_hash) = 32),
  previous_refresh_token_hash bytea CHECK (octet_length(previous_refresh_token_hash) = 32),
  rotated_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  last_used_at timestamptz NOT NULL DEFAULT now(),
  refresh_expires_at timestamptz NOT NULL CHECK (refresh_expires_at > created_at),
  revoked_at timestamptz,
  revoked_reason text CHECK (revoked_reason IN ('logout', 'logout_all', 'reuse_detected')),
  CHECK ((revoked_at IS NULL) = (revoked_reason IS NULL)),
  CHECK ((previous_refresh_token_hash IS NULL) = (rotated_at IS NULL))
);
CREATE INDEX auth_sessions_user_active_idx ON auth_sessions (user_id) WHERE revoked_at IS NULL;
CREATE INDEX auth_sessions_user_idx ON auth_sessions (user_id);
```

- `ON DELETE CASCADE`: dòng `users` không bị xóa (chỉ tombstone), nên cascade chỉ là phòng hờ; xóa phiên khi erase làm tường minh trong `SqlUsers.erase`.
- Truy vấn mỗi request `WHERE id = :sid AND user_id = :u AND revoked_at IS NULL`: dùng khóa chính. Logout-all và dọn phiên theo user: `auth_sessions_user_active_idx`, `auth_sessions_user_idx`.
- Không lưu `refresh_expires_at` cố định trong `CHECK` theo 90 ngày, vì giá trị cấu hình được (`mobile_session_max_days`).
- Bảng mới, chưa có dữ liệu: không có rủi ro trên dữ liệu cũ.

Quyền (theo mẫu `email_change_challenges`):

```
ALTER TABLE auth_sessions ENABLE ROW LEVEL SECURITY;
REVOKE ALL ON auth_sessions FROM PUBLIC, anon, authenticated, service_role, worker_role;
GRANT SELECT, INSERT, UPDATE, DELETE ON auth_sessions TO api_role;
CREATE POLICY auth_sessions_api ON auth_sessions TO api_role USING (true) WITH CHECK (true);
-- Luồng xóa tài khoản (QD-35, AC18 đã sửa):
GRANT SELECT (user_id), DELETE ON auth_sessions TO worker_role;
CREATE POLICY auth_sessions_worker_erase ON auth_sessions FOR DELETE TO worker_role USING (true);
CREATE POLICY auth_sessions_worker_lookup ON auth_sessions FOR SELECT TO worker_role USING (true);
```

- Không có policy cho `anon`/`authenticated`.
- `api_role` cần `DELETE` cho `purge_stale` khi đăng nhập.
- Không phải bảng log chỉ ghi thêm (phiên được cập nhật khi xoay), nên không cần trigger chặn sửa.
- Không phải bảng dữ liệu sức khỏe.

Kiểm tra (implement và test): `supabase db reset` từ DB sạch; `test_auth_sessions_grants`; chèn `revoked_at` có giá trị mà `revoked_reason` null bị từ chối; hash sai độ dài bị từ chối.

Phát sinh tài liệu: ERD/schema trong `docs` chưa có `auth_sessions` (mục 10).

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| superproject | `feat/adhoc-20261209-jwt-session-revocation` (hiện phiên chạy ở `claude/peaceful-gould-4829be`; tạo nhánh trước khi commit) |
| api_contract | `feat/adhoc-20261209-jwt-session-revocation` (đã tạo, có thay đổi contract chưa commit) |
| backend | `feat/adhoc-20261209-jwt-session-revocation` (đang detached tại `a869952`; tạo từ `main` theo `wf-git` ở đầu implement) |
| frontend | `feat/adhoc-20261209-jwt-session-revocation` (đang detached tại `78c7c43`; như trên) |
| tests | Không đổi |

## 8. Rủi ro

| Rủi ro | Phát hiện / giảm thiểu |
|---|---|
| Tự thu hồi phiên của chính người dùng khi hai isolate (foreground, background sync, nhắc thuốc) refresh bằng cùng một token cách nhau quá 30 giây | `SessionRefresher` đọc lại store trước khi refresh và ghi ngay sau 200; test "uses token already refreshed by another isolate". Còn rủi ro hai isolate gửi gần như cùng lúc mà isolate thứ hai ghi đè token mới hơn bằng token cũ hơn: ghi store chỉ khi `refreshExpiresAt` mới ≥ giá trị đang lưu. |
| App bản cũ và phiên cũ bị đăng xuất sau triển khai (token không `sid` bị 401) | Đã chấp nhận (Q2 của 01, Q1 của 02). Phát hành app trước hoặc cùng lúc backend. |
| `current_user` thêm một truy vấn khóa chính mỗi request của phiên mobile | Truy vấn theo khóa chính; đo trong test tích hợp không cần, nhưng review kiểm không có truy vấn thừa. |
| Sửa `conftest._auth` làm thay đổi hành vi hàng trăm test tích hợp | P0 lưu baseline; P12 so kết quả với baseline. |
| Thu hồi khi phát hiện dùng lại bị rollback do 401 | Handler commit trước khi raise (mục 1.1); test `test_reuse_after_grace_revokes_session_and_access` kiểm dòng đã commit. |
| Người dùng mất dữ liệu chưa đồng bộ khi phiên chết | Không xóa outbox khi phiên chết; chỉ cho đăng nhập lại đúng tài khoản; test controller. |
| Sai thời gian máy chủ khi tính 14/90 ngày | Dùng `drugtime.shared.clock.now()` như code hiện có; thời gian lưu `timestamptz`. |
| Còn nơi nào khác trong app lấy access token làm khóa phiên, sẽ hỏng sau mỗi lần refresh (đăng xuất, xóa dữ liệu RAM) | Đã rà `grep accessToken\|isExpired\|sessionToken` trong `lib/`: chỉ `app.dart`, `account_deletion_screen.dart`, OCR, `main.dart`, `background_sync`, `device_token_coordinator`, đều có trong plan. Implement rà lại sau khi sửa; test app shell kiểm access token đổi không gây tác dụng phụ. |
| Bỏ `mobile_session_days` làm hỏng cấu hình triển khai đang đặt biến `MOBILE_SESSION_DAYS` | Không tìm thấy biến này trong repo; review kiểm cấu hình môi trường triển khai (không có trong repo). |

## 9. Câu hỏi mở

Q1: đã trả lời (người dùng chọn A, 2026-12-09): cấp `worker_role` `SELECT (user_id)` và `DELETE`. `01` đã được reopen và sửa AC9, AC18, thêm QD-35.

Q2 [không chặn] Dọn phiên hết hạn/đã thu hồi.
- Ảnh hưởng: dọn khi đăng nhập chỉ dọn phiên của người vừa đăng nhập; tài khoản không bao giờ đăng nhập lại giữ dòng cũ (vài trăm byte mỗi dòng).
- Lựa chọn: A. Dọn khi đăng nhập (không thêm job) / B. Thêm job định kỳ ở worker.
- Giả định mặc định: A.

Q3 [không chặn] Chặn đăng xuất (QD-05) gồm cả bản ghi đang lỗi.
- Ảnh hưởng: QD-05 ghi "bản ghi đang lỗi vẫn tính là chưa đồng bộ". Cần xác nhận lúc implement `DoseOutbox.getPendingLogs()` có trả bản ghi `failed`; nếu không, đếm thêm bản ghi lỗi bằng API có sẵn của outbox.
- Lựa chọn: A. Tính cả bản lỗi (đúng QD-05) / B. Chỉ bản chờ.
- Giả định mặc định: A.

Q4 [không chặn] Ràng buộc "đăng nhập lại đúng tài khoản" chỉ áp dụng khi còn dữ liệu chưa đồng bộ.
- Ảnh hưởng: không còn dữ liệu chờ thì cho đăng nhập tài khoản khác bình thường (đúng QD-06: ràng buộc để bảo toàn dữ liệu).
- Lựa chọn: A. Chỉ khi còn dữ liệu chờ / B. Luôn bắt đúng tài khoản cũ.
- Giả định mặc định: A.

## 10. Phát sinh

- `01` liệt kê `tests` là submodule bị ảnh hưởng, nhưng khảo sát cho thấy không cần sửa (`tests/e2e/mobile_login/run_e2e.py` không khẳng định thời hạn phiên). Test tích hợp nằm ở `backend/tests/integration`.
- Mâu thuẫn AC18 với luồng xóa tài khoản bằng `worker_role`: đã giải quyết qua Q1 (reopen `01`).
- Chặn đăng xuất theo QD-05 hiện chưa có trong app (không tìm thấy kiểm outbox trong `signOut`/`beforeSignOut`); plan thêm mới ở P23–P24 vì AC15 đã duyệt yêu cầu.
- `docs`: ERD/schema hiện hành chưa có bảng `auth_sessions`; cần cập nhật ở task tài liệu riêng. Chưa sửa.
- Môi trường Python của máy thiếu dependency backend (`anthropic`); P0 dựng venv.
- Script `work/adhoc-20261209-jwt-session-revocation/scratch/edit_contract.py` từ giai đoạn contract; không commit `scratch/`.
- Vòng sửa 2026-12-09 (reopen từ giai đoạn implement, theo Phát sinh 1–2 của `04-impl-notes.md`, người dùng đồng ý mở rộng):
  - Thêm khóa phiên client `sessionKey` (mục 1.2).
  - Thêm file `mobile/lib/app/app.dart`, `mobile/lib/features/medication_capture/**`, `mobile/test/app/**`, `mobile/test/features/medication_capture/**`, `mobile/test/features/consent/**`, `backend/tests/unit/test_access_logs_api.py`.
  - Thêm bước P11a, P25a, P25b. P0–P11 đã làm, giữ nguyên.
  - Không đổi requirement hay contract.
- Máy đang implement không có Docker/Supabase CLI: `supabase db reset` (P1) và test cần Postgres chạy ở giai đoạn test, trên máy có Supabase local.
- `python .agents/scripts/scope.py adhoc-20261209-jwt-session-revocation --stage plan` báo `CHẶN: 1 file ngoài phạm vi` là `api_contract/openapi.json`. Đây là thay đổi của giai đoạn contract (đã duyệt), còn chưa commit trên nhánh `feat/adhoc-20261209-jwt-session-revocation` của `api_contract`; giai đoạn plan không sửa file này. Cách xử lý đề xuất: commit thay đổi contract trên nhánh đó (khi người dùng yêu cầu).

- Vòng sửa 2026-12-10 (reopen từ review, H1 của `06-review.md`, Phát sinh 6 của `04`, người dùng đồng ý sửa ở server):
  - Đổi mục 1.1 bước 3–4: token kế tiếp suy ra tất định bằng HMAC; GRACE trả lại đúng token đó thay vì cấp token mới.
  - Thêm bước P28; thêm test unit và mở rộng `test_concurrent_refresh…`, `test_auth_sessions_grants` (L1).
  - Không đổi requirement, contract, schema, mobile. File đều đã có trong bảng mục 3.
  - Đánh đổi: ai có cả `session_jwt_secret` và quyền đọc `auth_sessions` suy ra được token kế tiếp; người đó vốn đã ký giả được access token.

## Bước tiếp theo

- Đang chờ: người duyệt `03` (vòng sửa H1).
- Việc cần làm: người duyệt duyệt plan bằng `gate.py` trong terminal của họ. Sau đó agent implement P28 rồi P16; giai đoạn test cập nhật `test_auth_sessions.py` (AC17, AC18) và chạy lại.
- Cập nhật lần cuối: 2026-12-10, Claude Code
