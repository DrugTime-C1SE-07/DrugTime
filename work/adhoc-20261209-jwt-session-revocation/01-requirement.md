---
task: adhoc-20261209-jwt-session-revocation
title: Phiên mobile thu hồi được (access token ngắn + refresh token xoay vòng)
type: feature
stage: requirement
size: L
contract_change: yes
affected: [backend, api_contract, frontend, tests]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-09 22:33 +0700
content_hash: sha256:87e84dfe1d47474f
---

# adhoc-20261209-jwt-session-revocation · Phiên mobile thu hồi được

## 1. Mục tiêu

Khi JWT của app mobile bị lộ, kẻ tấn công chỉ dùng được tối đa 15 phút và hệ thống thu hồi được phiên ngay ở request kế tiếp. Người dùng dùng app đều đặn (đặc biệt là người già) không phải đăng nhập lại: phiên tự gia hạn khi họ dùng app.

Thời hạn chốt: access token **15 phút**; refresh token **trượt 14 ngày** (mỗi lần dùng gia hạn thêm 14 ngày); trần tuyệt đối **90 ngày** kể từ lúc đăng nhập, sau đó phải đăng nhập OTP lại.

(Hiện trạng trước task, để đối chiếu: access token mobile sống 10 ngày, không có refresh, logout hay thu hồi.)

## 2. Phạm vi

### Trong phạm vi

- Phiên mobile mới: access token JWT sống ngắn + refresh token ngẫu nhiên, xoay vòng mỗi lần dùng.
- Bảng `auth_sessions` (một dòng mỗi phiên) lưu trạng thái phiên; chỉ lưu hash của refresh token.
- Phát hiện dùng lại refresh token cũ (reuse detection) và thu hồi cả phiên.
- Endpoint refresh, logout (phiên hiện tại), logout-all (mọi phiên của tài khoản) cho mobile.
- `current_user` kiểm phiên còn hiệu lực ở mỗi request của phiên mobile.
- Thu hồi mọi phiên khi xóa/erase tài khoản.
- App Flutter: lưu refresh token trong secure storage, tự refresh khi gặp 401 theo QD-06, gọi logout.
- Cập nhật `api_contract/openapi.json` và test (unit, integration, mobile unit).

### Ngoài phạm vi

- Phiên `admin_web` (giữ nguyên cơ chế hiện tại: cookie httpOnly, TTL 20 phút, `/auth/admin/session/refresh`). Xem Q4.
- Rate limit cho login/refresh/API (tách task riêng).
- Ràng buộc thiết bị như một ranh giới bảo mật (`device_id` chỉ ghi nhận, không chặn). Xem Q5.
- Cảnh báo đăng nhập thiết bị lạ, màn hình "quản lý thiết bị".
- Bỏ fallback `SESSION_JWT_SECRET` → `SUPABASE_JWT_SECRET`, đổi sang chữ ký bất đối xứng, xoay khóa `kid`. Ghi ở mục 10.
- Thay đổi luồng đăng nhập OTP của Supabase, certificate pinning, app lock.
- Sửa tài liệu `docs` (QD-44 lệch với code, xem mục 10).

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `backend/src/drugtime/modules/identity/application/sign_in.py` | `issue_app_session` ký JWT HS256 (`sub`, `aud=drugtime`, `typ`, `iat`, `exp`). Mobile sống `mobile_session_days=10`, admin `admin_session_idle_minutes=20`. `decode_app_session` kiểm chữ ký, `aud`, `exp`. Khóa: `session_jwt_secret` hoặc fallback `supabase_jwt_secret`. |
| `backend/src/drugtime/modules/identity/adapters/inbound/dependencies.py` | `current_user` đọc Bearer, lấy `sub`, tra `SqlUsers.get` mỗi request, từ chối user không tồn tại/`erased`. `current_mobile_user` bắt `typ == mobile`. Quyền admin đọc từ DB, không từ JWT. |
| `backend/src/drugtime/modules/identity/adapters/inbound/http.py` | Mobile: `POST /auth/mobile/otp`, `POST /auth/mobile/verify` (trả `MobileAuthResultOut` với `AppSessionOut`). Admin: `/auth/admin/login`, `/auth/admin/session/refresh` (nhận `session_token` là access token cũ). Không có logout hay refresh mobile. |
| `backend/src/drugtime/modules/identity/application/erase_user.py`, `ports.py` | `erase_user` xóa device token và tombstone `users` trong transaction; `delete_account` xóa tài khoản Supabase ngoài transaction. Chưa có thao tác thu hồi phiên. |
| `backend/supabase/migrations/20260927082912_rebuild_schema_v11.sql` | `users(id uuid, ..., system_role, erased_at)`. Mẫu grant: `GRANT ... TO api_role`; `access_logs` khóa bằng REVOKE UPDATE/DELETE/TRUNCATE (`20261013022744_access_logs_self_audit.sql`). Migration mới nhất `20261209100000_*`. |
| `api_contract/openapi.json` | Có `/auth/mobile/otp`, `/auth/mobile/verify`, `/auth/profile`, `/auth/admin/login`, `/auth/admin/session/refresh`; schema `AppSession`, `MobileAuthResult`, `AdminAuthResult`, `SessionType`. Chưa có refresh/logout mobile. |
| `backend/tests/integration/test_auth_flow.py`, `backend/tests/unit/test_contract_auth.py`, `test_identity_auth.py` | Đã có test phiên: token Supabase bị từ chối làm bearer (AC3b), mobile không refresh được phiên admin, admin hết hạn không refresh được. Phải giữ pass. |
| `frontend/mobile/lib/core/api/api_client.dart`, `main.dart:310` | Gặp 401 chỉ gọi `onUnauthorized` (`auth.handleUnauthorized`) rồi về màn đăng nhập; chưa có refresh. |
| `frontend/mobile/lib/features/auth/domain/entities/auth_session.dart` | `AuthSession` chỉ có `accessToken`, `expiresAt`; `isExpired` được `device_token_coordinator.dart` dùng để bỏ qua gọi API. TTL 15 phút sẽ làm `isExpired` thành true thường xuyên, cần xử lý. |
| `frontend/mobile/lib/core/storage/secure_storage.dart` | Đã dùng `flutter_secure_storage` (AES/EncryptedSharedPreferences). |
| `frontend/admin/app/api/session/{login,refresh}/route.ts`, `lib/auth/session.ts` | Admin giữ token trong cookie httpOnly; không đổi trong task này. |
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` | Quyết định nghiệp vụ, xem mục "Quyết định nghiệp vụ áp dụng". |

Các đường dẫn `backend/...`, `frontend/...`, `api_contract/...` đọc từ checkout chính `D:\Captone\DrugTime`; worktree này trỏ cùng một commit con trỏ nhưng có thể lệch so với checkout chính (checkout chính đang có thay đổi chưa commit ở nhiều submodule). Cần đối chiếu lại ở giai đoạn plan.

### Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md`, baseline `QD-2026-10-03-v1` (03/10/2026). Mọi quyết định dưới đây ở trạng thái ✅: đã chốt trong baseline, chưa xác nhận đã triển khai, chưa có chữ ký Mentor.

| Mã | Mục nguồn | Quy tắc | TT | AC |
|---|---|---|---|---|
| QD-06 | §7.2 Gửi mẻ, thử lại & lỗi | 401 → làm mới token một lần; thành công thì gửi lại một lần. | ✅ | AC12 |
| QD-06 | §7.2 | Refresh hết hạn/bị thu hồi hoặc vẫn 401 → dừng đồng bộ, giữ dữ liệu, yêu cầu đăng nhập lại đúng tài khoản. | ✅ | AC6, AC13 |
| QD-06 | §7.2 | Refresh lỗi do mạng/máy chủ → chờ thử lại, không xóa dữ liệu. | ✅ | AC14 |
| QD-05 | §7.4 Đăng xuất, đổi máy | Không cho đăng xuất hoặc đổi tài khoản khi còn dữ liệu chưa đồng bộ. | ✅ | AC15 |
| QD-29 | §8 Người thân | Dữ liệu sức khỏe người thân chỉ ở bộ nhớ phiên, xóa khi đăng xuất hoặc phát hiện thu hồi. | ✅ | AC15 |
| QD-44 (hàng 2) | §1 Tài khoản & xác thực | "Thu hồi mọi phiên sau đổi mật khẩu." Hàng này mô tả email + mật khẩu, lệch với code (mobile dùng OTP; chưa có endpoint đổi mật khẩu). Chỉ phần "có khả năng thu hồi mọi phiên" vào phạm vi (logout-all); trigger đổi mật khẩu chưa có để gắn. | ✅ | AC8 |
| QD-35 | §10 Xóa tài khoản & lưu giữ dữ liệu | Hết hạn hủy: tự động xóa hồ sơ, lịch/liều, liên kết, ảnh OCR, **token**, cache. Luồng xóa chạy ở worker (`worker_role`). | ✅ | AC9, AC18 |

Không áp dụng: không có quyết định nào quy định thời hạn access/refresh token. Thời hạn do người dùng chốt ngày 2026-12-09 (xem mục 9), không phải quyết định trong baseline.

## 4. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| backend | Có | Migration `auth_sessions`, logic cấp/xoay/thu hồi phiên, endpoint refresh/logout/logout-all, `current_user` kiểm phiên, thu hồi khi erase tài khoản. |
| api_contract | Có | `openapi.json`: thêm trường refresh vào phản hồi mobile, thêm 3 endpoint. |
| frontend | Có | `frontend/mobile`: lưu refresh token, tự refresh khi 401, logout. `frontend/admin`, `frontend/landing` không đổi. |
| tests | Có | Test tích hợp xuyên service nếu thêm; phần chính nằm ở `backend/tests/integration` (vai trò integration-test). |
| docs | Không | Chỉ ghi điểm lệch QD-44 ở mục 10; không sửa trong task này. |

## 5. Thay đổi API contract

- `contract_change`: yes
- Lý do: thêm endpoint và thêm field phản hồi mà client sẽ dùng; thay đổi ý nghĩa `expires_in`/`expires_at` của phiên mobile (từ 10 ngày xuống 15 phút).
- Endpoint liên quan:
  - Sửa: `POST /auth/mobile/verify`: `AppSessionOut` thêm `refresh_token`, `refresh_expires_at` (chỉ có ở phiên mobile). `expires_in` giảm xuống 15 phút. `refresh_expires_at` = min(lần dùng gần nhất + 14 ngày, lúc đăng nhập + 90 ngày). Phiên `admin_web` giữ nguyên, không có các field mới.
  - Thêm: `POST /auth/mobile/session/refresh` (body: `refresh_token`; trả `MobileAuthResult`).
  - Thêm: `POST /auth/logout` (Bearer; thu hồi phiên hiện tại; 204).
  - Thêm: `POST /auth/logout-all` (Bearer; thu hồi mọi phiên của tài khoản; 204).
  - Giữ nguyên: `/auth/mobile/otp`, `/auth/profile`, `/auth/admin/*`.
- Tương thích: thêm field là không phá vỡ; client cũ vẫn nhận `access_token` nhưng không refresh được, hết phiên sau 15 phút và phải đăng nhập lại. Cần phát hành app trước hoặc cùng lúc backend (xem Q2).

## 6. Vùng rủi ro và bất biến bị chạm

- **Schema**: migration mới tạo `auth_sessions`; phải chạy lại được từ DB sạch (`wf-db-migration`).
- **Phân quyền**: thu hồi phiên phải có hiệu lực ở request kế tiếp (bất biến 4); `current_user` là cổng của mọi endpoint, gồm mọi endpoint dữ liệu sức khỏe.
- **Dữ liệu sức khỏe / PEP**: không đổi PEP, nhưng `current_user` nằm trên đường đi của PEP. Phải giữ nguyên hành vi 401/403 và dòng `denied` trong `access_logs` (bất biến 2).
- **Ghi nhận liều và đồng bộ**: client đồng bộ liều gặp 401 khi access token hết hạn; refresh phải không làm mất hoặc nhân đôi bản ghi liều (bất biến 5, QD-06).
- **Bí mật**: refresh token là bí mật; chỉ lưu hash, không ghi vào log, phản hồi lỗi hoặc `access_logs`.
- Bất biến 1: app vẫn chỉ gọi Backend API, không gọi Supabase trực tiếp.
- Ranh giới module: nếu cần module khác gọi thu hồi phiên (ví dụ xóa tài khoản), phải đi qua `identity/api.py` và đúng ma trận `ALLOWED`; chạy `pytest backend/tests/architecture`.

## 7. Tiêu chí chấp nhận

Thời hạn đã chốt (mục 9): access 15 phút; refresh trượt 14 ngày; trần tuyệt đối 90 ngày kể từ lúc đăng nhập.

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given OTP hợp lệ, When gọi `POST /auth/mobile/verify`, Then phản hồi có `access_token` (JWT, `typ=mobile`, có `sid`, `exp` = `iat` + 15 phút) và `refresh_token`; DB có đúng một dòng `auth_sessions` cho phiên đó. | integration |
| AC2 | Given access token còn hạn của phiên còn hiệu lực, When gọi một endpoint cần đăng nhập, Then thành công như hiện nay (không đổi hành vi nghiệp vụ). | integration |
| AC3 | Given refresh token hợp lệ, When gọi refresh, Then nhận cặp token mới cùng `sid`; `last_used_at` cập nhật; refresh token cũ không còn là token hiện tại. | integration |
| AC3a | Given phiên đăng nhập lúc T0 và refresh lần gần nhất lúc T1 (T1 + 14 ngày ≤ T0 + 90 ngày), When refresh tại T1, Then `refresh_expires_at` = T1 + 14 ngày (trượt). Given không refresh trong 14 ngày kể từ T1, When refresh tại T1 + 14 ngày + 1 giây, Then 401. | unit + integration |
| AC3b | Given phiên đăng nhập lúc T0 và refresh tại T ≥ T0 + 76 ngày, When refresh, Then `refresh_expires_at` = T0 + 90 ngày (không vượt trần). Given T > T0 + 90 ngày, When refresh, Then 401 dù vẫn dùng đều, và phải đăng nhập OTP lại. | unit + integration |
| AC4 | Given refresh token đã được xoay và đã quá cửa sổ chịu lỗi (Q1), When gửi lại token cũ, Then 401, phiên bị đặt `revoked_at` và `revoked_reason=reuse_detected`, và access token của phiên đó bị 401 ở request kế tiếp. | integration |
| AC5 | Given token cũ gửi lại trong cửa sổ chịu lỗi (Q1, mặc định 30 giây), When gọi refresh, Then thành công và không thu hồi phiên (bao phủ trường hợp mất phản hồi do mạng yếu). | integration |
| AC6 | Given refresh token sai, không tồn tại, đã hết hạn hoặc phiên đã bị thu hồi, When gọi refresh, Then 401 với cùng một mã/thông báo cho mọi nguyên nhân (không lộ nguyên nhân). | integration |
| AC7 | Given phiên A và B của cùng tài khoản, When A gọi `POST /auth/logout`, Then access token và refresh token của A bị 401 ở request kế tiếp, B vẫn dùng được. | integration |
| AC8 | Given tài khoản có nhiều phiên, When gọi `POST /auth/logout-all`, Then mọi phiên bị thu hồi, mọi token cũ bị 401 ở request kế tiếp. | integration |
| AC9 | Given tài khoản có phiên, When luồng xóa tài khoản (worker, `worker_role`) chạy xong bước erase, Then mọi dòng `auth_sessions` của tài khoản đã bị xóa (QD-35) và token cũ bị 401. | integration |
| AC10 | Given phiên `admin_web`, When đăng nhập và refresh admin, Then hành vi không đổi: toàn bộ test admin hiện có trong `test_auth_flow.py` vẫn pass; refresh mobile từ chối `typ=admin_web` và ngược lại. | integration |
| AC11 | Given access token mobile không có `sid` hoặc `sid` không có trong `auth_sessions` (gồm token cấp trước khi triển khai, Q2), When gọi endpoint cần đăng nhập, Then 401. | unit + integration |
| AC12 | Given client nhận 401 do access token hết hạn, When có refresh token hợp lệ, Then app refresh đúng một lần rồi gửi lại request đúng một lần (QD-06); nhiều request 401 đồng thời chỉ kích hoạt một lần refresh. | unit (mobile) |
| AC13 | Given refresh trả 401 (hết hạn, bị thu hồi, reuse), When app xử lý, Then dừng đồng bộ, giữ nguyên dữ liệu cục bộ, đưa về đăng nhập và chỉ chấp nhận đăng nhập lại đúng tài khoản đó (QD-06). | unit (mobile) |
| AC14 | Given refresh lỗi do mạng hoặc 5xx, When app xử lý, Then không đăng xuất, không xóa dữ liệu, thử lại sau (QD-06). | unit (mobile) |
| AC15 | Given còn dữ liệu chưa đồng bộ, When người dùng chọn đăng xuất, Then bị chặn theo QD-05; khi đăng xuất được phép, app gọi `POST /auth/logout`, xóa token trong secure storage và dữ liệu người thân trong bộ nhớ (QD-29). | unit (mobile) |
| AC16 | Given phiên vừa tạo, When xem DB, log ứng dụng và phản hồi lỗi, Then không có refresh token dạng rõ: DB chỉ chứa hash. | integration |
| AC17 | Given hai request refresh đồng thời với cùng một refresh token, When xử lý, Then không có lỗi 500 và phiên chỉ có một refresh token hiện tại sau khi xong. | integration |
| AC18 | Given DB sạch, When chạy `supabase db reset`, Then migration chạy thành công; RLS bật; `api_role` được SELECT/INSERT/UPDATE/DELETE; `worker_role` chỉ được SELECT cột `user_id` và DELETE (cho luồng xóa tài khoản, QD-35), không INSERT/UPDATE; `anon`/`authenticated`/`service_role` không có quyền. | integration |
| AC19 | Given `openapi.json` đã cập nhật, When chạy `test_contract_auth.py` và export OpenAPI, Then contract khớp code (field mới, 3 endpoint mới). | unit |
| AC20 | Given đổi `current_user`, When chạy `pytest tests/unit tests/architecture` và `ruff check .`, Then pass; các test truy cập chéo patient (403 + dòng `denied`) vẫn pass. | unit + integration |

Kịch bản chất lượng của dự án được phủ: rút quyền/hủy liên kết rồi gửi request (AC20 giữ nguyên hành vi hiện có). Gửi lại cùng `client_uuid` sau khi refresh vẫn chỉ một bản ghi liều: kiểm cùng AC12 với hàng đợi đồng bộ giả.

## 8. Câu hỏi mở

Q1: đã trả lời (người dùng chọn A, 2026-12-09): có cửa sổ chịu lỗi 30 giây (AC5).

Q2 [không chặn] Xử lý các phiên mobile đã cấp trước khi triển khai (token cũ sống 10 ngày, không có `sid`).
- Ảnh hưởng: chấp nhận thêm token cũ trong một thời gian chuyển tiếp thì kéo dài rủi ro lộ token; từ chối ngay thì mọi người dùng phải đăng nhập OTP lại một lần (dữ liệu cục bộ vẫn giữ theo QD-06).
- Lựa chọn: A. Từ chối ngay (AC11) / B. Chấp nhận token cũ đến hết hạn gốc.
- Giả định mặc định: A, và phát hành app mới trước backend.

Q3: đã trả lời, chuyển sang mục 9.

Q4 [không chặn] Phiên `admin_web` có dùng chung `auth_sessions` ngay trong task này không?
- Ảnh hưởng: nếu có, admin cũng thu hồi được nhưng phải sửa Next.js route và test admin, phạm vi lớn hơn.
- Lựa chọn: A. Không, tách task sau / B. Có.
- Giả định mặc định: A.

Q5 [không chặn] `device_id` chỉ ghi nhận hay bắt buộc khớp khi refresh?
- Ảnh hưởng: `device_id` do client gửi, không phải bí mật, nên bắt buộc khớp không tăng nhiều an toàn mà thêm lỗi cho trường hợp app cài lại. Ghi nhận giúp truy vết và sau này làm màn hình quản lý thiết bị.
- Lựa chọn: A. Chỉ ghi nhận / B. Bắt buộc khớp.
- Giả định mặc định: A.

## 9. Giả định

- Đăng nhập mobile vẫn là OTP qua Supabase; Supabase chỉ xác thực lúc đăng nhập, không dùng token Supabase làm bearer (đã có test AC3b).
- Refresh token là chuỗi ngẫu nhiên ít nhất 256 bit, lưu SHA-256; so sánh bằng hàm thời gian hằng.
- Quyền (admin, consent, liên kết người thân) vẫn đọc từ DB mỗi request, không đưa vào JWT hay `auth_sessions` (bất biến 4).
- Kiểm phiên chạy chung đường truy vấn DB hiện có của `current_user`, không thêm cache.
- Không giới hạn số phiên đồng thời mỗi tài khoản; dòng hết hạn/thu hồi được dọn định kỳ (cách dọn quyết ở plan).
- Thời gian trong DB là `timestamptz` (UTC); múi giờ `Asia/Ho_Chi_Minh` (bất biến 7) không liên quan task này.
- Thời hạn (Q3, người dùng chốt 2026-12-09): access token 15 phút; refresh token trượt 14 ngày (mỗi lần refresh gia hạn thêm 14 ngày kể từ lúc đó); trần tuyệt đối 90 ngày kể từ lúc đăng nhập, sau đó phải OTP lại. Ba giá trị cấu hình qua `Settings`, không hard-code. Lý do: người già dùng app đều đặn không phải đăng nhập lại trong 90 ngày; phiên bị cướp không sống quá 90 ngày. Hệ quả: người không mở app 14 ngày liền (ví dụ người thân ít dùng) phải đăng nhập lại.

## 10. Phát sinh

- `docs`: QD-44 (hàng 2) mô tả đăng nhập email + mật khẩu và thu hồi phiên sau đổi mật khẩu, lệch với code (mobile dùng OTP, chưa có luồng đổi mật khẩu). Nên cập nhật hoặc xác nhận với Mentor. Không sửa trong task này.
- `backend`: `_session_secret()` rơi về `SUPABASE_JWT_SECRET` khi `SESSION_JWT_SECRET` trống, nên khóa của Supabase có thể ký token backend. Đề xuất tách task: bỏ fallback, thêm `iss`/`jti`/`kid`.
- `backend`: không có rate limit chung cho login/refresh/API (chỉ OTP xóa tài khoản). Đề xuất tách task.
- Chưa kiểm: cấu hình CORS (`allow_origins`) và cờ `Secure`/`SameSite` của cookie admin (`frontend/admin/lib/auth/session.ts`); app lock ở mobile có chặn đọc token không.
- Nhánh: phiên này chạy ở worktree, nhánh `claude/peaceful-gould-4829be`, không theo quy ước `<loại>/<task-id>`. Trước khi implement cần tạo nhánh `feat/adhoc-20261209-jwt-session-revocation` ở mọi repo bị chạm (`wf-git`).
- `doctor.py` cảnh báo hai task khác cùng có nhánh trỏ tới: `adhoc-20261209-interaction-warning-missing`, `adhoc-20261120-reminder-custom-sound`. Không liên quan task này.

## 11. Size

- `size`: L
- Lý do: cần migration (bảng mới), đổi contract (thêm endpoint và field), chạm 3 submodule (backend, api_contract, frontend) cùng test, và nằm trong các vùng rủi ro schema, phân quyền, đồng bộ liều, bí mật.

## Bước tiếp theo

- Đang chờ: người duyệt. Vòng sửa 2026-12-09 (reopen theo Q1 của `03-plan.md`): AC18 cấp `worker_role` SELECT (`user_id`) + DELETE; AC9 yêu cầu xóa dòng phiên khi xóa tài khoản; thêm QD-35 vào bảng quyết định; ghi Q1 đã trả lời. Q1, Q3 đã chốt; Q2, Q4, Q5 theo giả định mặc định.
- Việc cần làm: người dùng chạy `python .agents/scripts/gate.py approve adhoc-20261209-jwt-session-revocation requirement` trong terminal của họ. Task có `contract_change: yes`, nên giai đoạn kế là `wf-contract` (02), rồi `wf-plan`.
- Cập nhật lần cuối: 2026-12-09, Claude Code
