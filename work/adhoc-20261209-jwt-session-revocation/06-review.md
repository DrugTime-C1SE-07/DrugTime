---
task: adhoc-20261209-jwt-session-revocation
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 14:10 +0700
content_hash: sha256:1e46820913354e90
inputs:
  01-requirement.md: sha256:87e84dfe1d47474f
  02-contract.md: sha256:6afb18c2fa754103
  03-plan.md: sha256:272ba95e6df96595
  04-impl-notes.md: sha256:857eef7d56195324
  05-test-report.md: sha256:330e64f190f5554a
---

# adhoc-20261209-jwt-session-revocation · Review

## 1. Kết luận

**Đạt, kèm lưu ý.** Vòng 2 (2026-12-10, sau P28): H1 đã sửa và có test chứng minh; L1 đã sửa. Còn 3 Low (L2, L3, L4), 0 Critical/High/Medium.

- Vòng 1: Chưa đạt vì H1 (refresh chéo giữa app và isolate nền làm phiên bị thu hồi oan, đã tái hiện).
- Vòng 2 đọc lại diff P28 (`domain/session.py`, `application/sessions.py`, `ports.py`, `sql_sessions.py`, test unit và tích hợp) và đối chiếu log mới.

Review cùng phiên và cùng tool với implement/test (Claude Code), không độc lập hoàn toàn như skill khuyến nghị.

## 2. Phạm vi đã review

Mọi thay đổi chưa commit, trên nhánh `feat/adhoc-20261209-jwt-session-revocation` của từng submodule.

| Submodule | Lệnh diff |
|---|---|
| backend | `git -C backend diff origin/main` (22 file; file mới đọc trực tiếp) |
| frontend | `git -C frontend diff origin/main` (34 file, `mobile/`). Đọc kỹ 20 file `lib/`; 14 file `test/` chỉ đối chiếu qua kết quả `flutter test` |
| api_contract | `git -C api_contract diff origin/main` (`openapi.json`): không đọc từng dòng; đối chiếu bằng `test_contract_auth`, `test_contract_openapi_parity` (pass) |
| docs | `Test_Cases.xlsx`: sheet mới "Phiên đăng nhập mobile" (sinh bằng `testcase_xlsx.py merge`) |

Kết quả `scope.py --stage implement` (`evidence/review-scope.log`): toàn bộ code sản phẩm và unit test nằm trong bảng của `03`. 4 file `[NGOÀI]` là `backend/tests/integration/{conftest,test_auth_sessions,test_deletion_lifecycle,test_mobile_login}.py`, thuộc vùng `integration-test` của giai đoạn test; `scope.py --stage test` cho 4 file đó là `[OK]`.

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC1–AC11, AC16–AC18 có code tương ứng: `sign_in.open_mobile_session`, `domain/session.classify_refresh`, `application/sessions.py`, `dependencies._authenticate`, `sql_users.erase`. AC12–AC15: `SessionRefresher`, `ApiClient` refresh 1 lần rồi gửi lại 1 lần, `AuthController.signOut`/`handleUnauthorized`, `PendingOwnerStore`. AC19, AC20: log implement. AC12/AC17 khi app và isolate nền cùng refresh: vòng 1 không đạt (H1), vòng 2 đạt sau P28. |
| Phạm vi | Đạt (mục 2). |
| Contract | `MobileAppSessionOut` thêm `refresh_token`, `refresh_expires_at`; 3 endpoint mới trả 204/401/403/503 khớp `02`. `test_contract_auth`, `test_contract_openapi_parity` pass (`evidence/implement-final-backend.log`). |
| Bất biến kiến trúc | Bất biến 4: `current_user` đọc `auth_sessions` mỗi request, không cache. Bất biến 2: PEP không đổi; test truy cập chéo vẫn pass. Bất biến 1: app chỉ gọi Backend API. Ranh giới module: thay đổi nằm trong `identity`; xóa phiên khi erase đi qua `SqlUsers.erase` sẵn có; `tests/architecture` pass. `wf-db-migration`: RLS bật, không policy cho `anon`/`authenticated`, REVOKE cả `service_role`; `worker_role` chỉ có `SELECT (user_id)` + DELETE; CHECK độ dài hash, cặp `revoked_*`, cặp `rotation`; index `user_id`; reset từ DB sạch pass. |
| Bảo mật | Chỉ lưu SHA-256 secret, so sánh bằng `hmac.compare_digest`; secret 32 byte `secrets.token_urlsafe`; SQL tham số hóa; cùng một `detail` 401 cho mọi lý do refresh; không log token. Xem L4. |
| Xử lý lỗi | `SQLAlchemyError` → 503 ở refresh/logout/`current_mobile_session`; refresh dùng UoW riêng để lần thu hồi `reuse_detected` được commit trước khi trả 401. Mobile: lỗi mạng/5xx khi refresh ném lỗi tạm thời, không đăng xuất (AC14). |
| Hiệu năng | Thêm 1 truy vấn theo PK mỗi request mobile (`is_active`). `revoke_all`/`purge_stale` dùng index `user_id`. Không N+1. |
| Chất lượng test | Unit: `test_identity_sessions.py` (341 dòng) phủ biên 14/90 ngày, grace, reuse; mobile có test refresher, api_client, controller. Tích hợp: 18 test mới, có đường từ chối, kiểm DB, chạy đua dùng khóa dòng thay vì `sleep`. `service_role` đã có assert (L1 sửa ở vòng 2). |
| Dễ đọc và nhất quán | Theo hexagonal của module `identity`; không `print`/`TODO`; không code chết. |
| Đối chiếu 04/05 với log | Khớp. Unit backend sau P28: 2845 pass / 11 fail, đều có trong baseline 35 fail (so theo tên, chuẩn hóa tham số `uuid4`). Flutter: `All tests passed!` (+2180, 2 skip). Tích hợp sau P28: 1767 pass; fail còn lại có trên `main` hoặc do chạy song song (pass 68/68 khi chạy riêng). Excel: `validate` pass, 19 Pass truy được tới test trong log, 4 Pending, 0 Fail. |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| ~~High~~ đã sửa | `backend/src/drugtime/modules/identity/application/sessions.py`; `domain/session.py` | H1 (vòng 1). App chính và isolate nền refresh cùng token A: server cấp B rồi cấp C cho lần trong cửa sổ chịu lỗi, làm B mất hiệu lực; client lưu B → `reuse_detected` oan. Tái hiện: `scratch/test_review_m1_repro.py`, `evidence/review-M1-repro.log`. **Vòng 2:** P28 cho token kế tiếp suy ra tất định (`successor_refresh_token`, HMAC-SHA256 `_session_secret()`, nhãn `drugtime-refresh-v1|`, `sid`, hash token gửi lên); nhánh GRACE trả lại đúng B, chỉ `touch(last_used_at)`. Bất biến sau mỗi lần xoay: hash hiện hành = hash(successor(previous)). Nhãn tách miền khỏi chữ ký JWT dùng cùng khóa. Bằng chứng: unit `test_first_successor_survives_concurrent_refresh__H1` fail trước (`evidence/implement-P28-red.log`), pass sau (`evidence/implement-P28.log`); bản tái hiện pass; tích hợp `test_concurrent_refresh…__AC17` cả hai 200, cùng token, refresh tiếp 200 (`evidence/test-auth-sessions.log`). | Không còn việc. |
| ~~Low~~ đã sửa | `backend/tests/integration/test_auth_sessions.py` (`test_auth_sessions_grants__AC18`) | L1. Thiếu assert `service_role`. Vòng 2: đã thêm `service_role` → 42501; test pass. | Không còn việc. |
| Low | `backend/src/drugtime/modules/identity/adapters/outbound/sql_sessions.py:123-131` | L2. `purge_stale` khi đăng nhập xóa cả dòng `reuse_detected`, mất dấu vết điều tra nghi trộm token. | Chỉ dọn dòng đã hết hạn quá N ngày, hoặc giữ dòng `reuse_detected`; hoặc ghi log sự kiện (không kèm token) khi phát hiện. |
| Low | `backend/src/drugtime/shared/config.py:62-66` | L3. Đổi tên `mobile_session_days` → `mobile_access_token_minutes` + 3 khóa mới; môi trường deploy đang đặt `MOBILE_SESSION_DAYS` sẽ bị bỏ qua lặng lẽ. Không tìm thấy khóa này trong repo. | Ghi vào ghi chú phát hành; kiểm biến môi trường của môi trường deploy. |
| Low | `backend/src/drugtime/modules/identity/domain/session.py:72-82` | L4. Phiên còn sống + đúng `sid` + secret bất kỳ (không khớp hiện hành hay previous) → REUSE → thu hồi phiên. `sid` chỉ lộ cho người đã giữ access token hoặc refresh token (vốn đã có toàn quyền), nên tác hại thêm chỉ là ép đăng xuất. Hành vi này có chủ đích theo `03`. | Nếu sửa H1 bằng cách lưu thêm hash, cân nhắc chỉ REUSE khi khớp token từng cấp, còn token lạ → 401 không ghi. |

## 5. Mô tả PR

Thứ tự merge: `api_contract` → `backend` → `frontend` → `docs` → superproject. `tests` không đổi (test tích hợp nằm trong `backend/tests/integration`). Backend và app phải phát hành cùng lúc: app cũ không refresh được, hết phiên sau 15 phút (đã chốt ở `01` Q2).

### api_contract — `feat: add revocable mobile sessions to auth contract`

- Task: `adhoc-20261209-jwt-session-revocation`.
- `MobileAuthResult.session` thêm `refresh_token`, `refresh_expires_at`; `POST /auth/mobile/verify` nhận `device_id` tùy chọn.
- Thêm `POST /auth/mobile/session/refresh`, `POST /auth/logout`, `POST /auth/logout-all`.
- Không phá vỡ về schema; access token mobile rút còn 15 phút.
- Liên quan: PR backend, frontend, docs, superproject.

### backend — `feat(identity): revocable mobile sessions with rotating refresh tokens`

- Migration `20261209223800_auth_sessions.sql`: bảng `auth_sessions`, RLS, grant tối thiểu (`api_role` CRUD; `worker_role` `SELECT (user_id)` + DELETE; `anon`, `authenticated`, `service_role` không có quyền).
- Access token 15 phút có claim `sid`; `current_user` kiểm phiên còn hiệu lực ở mỗi request.
- Refresh xoay vòng: trượt 14 ngày, trần 90 ngày; token kế tiếp suy ra tất định nên gửi lại trong 30 giây nhận đúng token đã cấp (refresh đồng thời từ app và isolate nền không làm mất phiên); dùng lại token cũ ngoài cửa sổ → thu hồi phiên.
- Đăng xuất một/mọi phiên; xóa tài khoản xóa mọi phiên (QD-35).
- Test: unit `test_identity_sessions.py`, `test_identity_bearer.py`…; tích hợp `test_auth_sessions.py` (AC1–AC11, AC16–AC18), `test_deletion_lifecycle.py::test_erasure_deletes_auth_sessions_as_worker_role`; fixture `auth` mở phiên thật.
- Kết quả: unit 2845 pass, 11 fail có sẵn trên `main`; tích hợp 1767 pass, fail còn lại có sẵn trên `main` hoặc do chạy song song (xem `05`).
- Lưu ý triển khai: biến môi trường `MOBILE_SESSION_DAYS` không còn dùng; refresh token phụ thuộc `SESSION_JWT_SECRET` (đổi khóa thì người dùng phải đăng nhập lại, như với access token).

### frontend — `feat(mobile): refresh and revoke mobile sessions`

- Lưu refresh token trong secure storage; `ApiClient` refresh một lần khi 401 rồi gửi lại một lần; nhiều 401 đồng thời dùng chung một lần refresh.
- Isolate đồng bộ nền đọc/refresh qua store chung.
- Đăng xuất gọi `POST /auth/logout`, bị chặn khi còn liều `pending_upload` (QD-05); phiên chết thì giữ dữ liệu và chỉ cho đăng nhập lại đúng tài khoản (QD-06).
- `device_id` ổn định gửi khi verify OTP.
- Test: `flutter test` toàn bộ pass.
- Kiểm tay trên Android thật: TC-SESSION-20 → 23 trong `Test_Cases.xlsx` (giữ đăng nhập sau 15 phút, chặn đăng xuất khi chưa đồng bộ, từ chối tài khoản khác, đồng bộ nền khi access vừa hết hạn).

### docs — `docs(testing): add mobile session test cases`

- Sheet "Phiên đăng nhập mobile" (SESSION): 23 test case, 19 Pass, 4 Pending; Report dựng lại.

### superproject — `chore: bump api_contract, backend, frontend, docs (adhoc-20261209-jwt-session-revocation)`

- Bump con trỏ sau khi các PR trên đã merge (cập nhật lại SHA nếu squash merge, theo `wf-git`); kèm `work/adhoc-20261209-jwt-session-revocation/` (không gồm `scratch/`).

## 6. Ghi chú cho quy trình

- Bộ test tích hợp có sẵn không độc lập dữ liệu (test admin/catalog fail khi chạy lần hai mà không `db reset`), và 27 fail + 6 error có sẵn trên `main`. Nên có task riêng để dọn, nếu không mọi task sau phải tự so baseline.
- Chạy tuần tự toàn bộ `tests/integration` mất 25 phút; chia tiến trình theo file giảm còn khoảng 8 phút. Nên đưa vào repo (hoặc `pytest-xdist` với nhóm file dùng dữ liệu toàn cục).
- `scope.py --stage implement` ở giai đoạn review báo file của giai đoạn test là `[NGOÀI]` khi chưa commit; nên cho review gộp phạm vi implement + test.

## Bước tiếp theo

- Đang chờ: người duyệt
- Việc cần làm: người duyệt duyệt review bằng `gate.py` trong terminal của họ; chạy 4 test case Pending trên thiết bị; khi được yêu cầu: commit, push, mở PR theo mục 5 (`wf-git`). L2–L4 làm ở task riêng nếu muốn.
- Cập nhật lần cuối: 2026-12-10, Claude Code
