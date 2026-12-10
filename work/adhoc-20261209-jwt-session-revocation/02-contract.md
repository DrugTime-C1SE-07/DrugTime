---
task: adhoc-20261209-jwt-session-revocation
stage: contract
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-09 22:36 +0700
content_hash: sha256:6afb18c2fa754103
inputs:
  01-requirement.md: sha256:87e84dfe1d47474f
---

# adhoc-20261209-jwt-session-revocation · API contract

## 1. File đã sửa trong submodule contract

- `api_contract/openapi.json` (nhánh `feat/adhoc-20261209-jwt-session-revocation`, tách từ `main` 2f096d4; chưa commit).
- Không sửa `api_contract/README.md`: README không nhắc thời hạn phiên mobile.

Lưu ý: con trỏ submodule trong superproject đang ở `b998b0a`, cũ hơn `origin/main` (`2f096d4`, thêm một merge PR #37 meal-suggestion-cache). Nhánh task tách từ `main`, nên khi bump con trỏ sẽ kéo theo cả commit đó.

## 2. Thay đổi

| Endpoint / thành phần | Thêm / sửa / xóa | Tương thích | Tóm tắt |
|---|---|---|---|
| `POST /auth/mobile/session/refresh` | Thêm | Không phá vỡ | Đổi refresh token lấy cặp token mới; trượt 14 ngày, trần 90 ngày; cửa sổ chịu lỗi 30 giây; dùng lại thì thu hồi phiên. |
| `POST /auth/logout` | Thêm | Không phá vỡ | Thu hồi phiên hiện tại. |
| `POST /auth/logout-all` | Thêm | Không phá vỡ | Thu hồi mọi phiên `mobile` của tài khoản. |
| `POST /auth/mobile/verify` (request) | Sửa | Không phá vỡ | Thêm field tùy chọn `device_id` (uuid hoặc null). |
| `POST /auth/mobile/verify` (response) | Sửa | Không phá vỡ về schema; **phá vỡ về hành vi** với app cũ | `session` đổi từ `AppSession` sang `MobileAppSession` (thêm `refresh_token`, `refresh_expires_at` bắt buộc). `expires_in` giảm từ 864000 (10 ngày) xuống 900 (15 phút). |
| Schema `MobileAppSession`, `MobileSessionRefreshRequest` | Thêm | Không phá vỡ | Xem mục 3. |
| `info.description`, `bearerAuth`, response `Unauthorized`, `AuthUnauthorized` | Sửa mô tả | Không phá vỡ | Ghi quy tắc phiên mới; 401 khi phiên bị thu hồi. |
| `/auth/admin/*`, `AppSession`, `AdminAuthResult` | Không đổi | — | Phiên `admin_web` giữ nguyên (Q4 = A). |

## 3. Chi tiết từng endpoint

Vị trí trong contract: các path mới nằm ngay sau `/auth/mobile/verify`, tag `identity`.

### `POST /auth/mobile/session/refresh` (`refreshMobileSession`)

- Xác thực: không cần `Authorization` (`security: []`); refresh token nằm trong body.
- Request `MobileSessionRefreshRequest`: `refresh_token` (string, bắt buộc, `minLength: 1`).
- Response:
  - `200` `MobileAuthResult`: cùng phiên, access token mới 15 phút, refresh token mới; `refresh_expires_at` = min(bây giờ + 14 ngày, lúc đăng nhập + 90 ngày); `user_id`, `profile_complete` đọc lại từ DB.
  - `401` `ErrorDetail` `"Invalid or expired session"`: một `detail` cho mọi nguyên nhân (token sai/không tồn tại/hết hạn/trần 90 ngày/phiên đã thu hồi/dùng lại/không phải phiên `mobile`/tài khoản đã xóa).
  - `422` `ValidationError`: thiếu, rỗng hoặc sai kiểu `refresh_token`.
  - `503` `ErrorDetail` `service_unavailable`: không đọc/ghi được phiên; phiên không đổi, client thử lại.
- Gửi lại (idempotency): gửi lại refresh token ngay trước đó trong 30 giây kể từ lúc xoay thì vẫn 200 với cặp mới, không thu hồi. Token cũ hơn, hoặc token ngay trước đó sau 30 giây, thì 401 và thu hồi cả phiên.
- Hành vi client (QD-06) ghi trong mô tả: 401 thì dừng đồng bộ, giữ dữ liệu, đăng nhập lại đúng tài khoản; 5xx hoặc lỗi mạng thì giữ phiên và thử lại; nhiều 401 đồng thời chỉ refresh một lần.
- Ví dụ: request và `200` có trong contract; `401`, `422`, `503` có `example`.

### `POST /auth/logout` (`logoutMobileSession`)

- Xác thực: `bearerAuth`, phải là phiên `mobile`. Không có body.
- Response: `204`; `401` (`Unauthorized`, gồm cả gọi lại sau khi đã đăng xuất, client coi như xong); `403` `khong_co_quyen` khi token là `admin_web`; `503` `service_unavailable` (phiên vẫn còn hiệu lực).
- Dùng được cả khi tài khoản đang chờ xóa, khớp mô tả sẵn có của response `Forbidden` ("chỉ dùng được `/data-deletion-requests/*` và đăng xuất").
- Client: chỉ cho đăng xuất khi hết dữ liệu chưa đồng bộ (QD-05); sau 204/401 xóa token và dữ liệu người thân trong bộ nhớ (QD-29); lỗi mạng/5xx vẫn xóa token cục bộ.

### `POST /auth/logout-all` (`logoutAllMobileSessions`)

- Như `/auth/logout`, nhưng thu hồi mọi phiên `mobile` của tài khoản, kể cả phiên đang gọi.

### `POST /auth/mobile/verify` (sửa)

- Request `OtpVerifyRequest`: thêm `device_id` (`uuid` hoặc `null`, tùy chọn). Chỉ ghi nhận vào phiên, không dùng để xác thực (Q5 = A). Ví dụ `phone` có `device_id`.
- Response `200`: `session` là `MobileAppSession` (object phẳng): các field của `AppSession` + `refresh_token` (string, bắt buộc) + `refresh_expires_at` (date-time có offset, bắt buộc); `session_type` là `const: mobile`. Ví dụ cập nhật `expires_in: 900`.
- Mô tả: mỗi lần đăng nhập tạo một phiên riêng, không ảnh hưởng phiên ở thiết bị khác.

## 4. Thay đổi phá vỡ và client bị ảnh hưởng

Không có thay đổi phá vỡ về schema (chỉ thêm endpoint, thêm field tùy chọn ở request, thêm field ở response).

Có một thay đổi **phá vỡ về hành vi**: access token mobile từ 10 ngày xuống 15 phút, và token cấp trước khi triển khai bị 401 (Q2 = A).

- Client bị ảnh hưởng: `frontend/mobile` (`lib/core/api/api_client.dart`, `lib/features/auth/data/auth_api_service.dart`, `lib/features/auth/domain/entities/auth_session.dart`, `lib/core/notification/device_token_coordinator.dart` dùng `isExpired`). App bản cũ không biết refresh: sẽ bị đưa về đăng nhập mỗi 15 phút.
- Không ảnh hưởng: `frontend/admin` (dùng `AdminAuthResult`/`AppSession`, không đổi).
- Cách chuyển đổi: phát hành app có refresh trước hoặc cùng lúc backend (đã ghi ở Q2 của `01`). Không tạo phiên bản endpoint mới, vì app đang ở giai đoạn capstone, chưa có người dùng thật cài bản cũ (giả định, xem Q1 dưới).

## 5. Đối chiếu tiêu chí chấp nhận

| AC | Endpoint phục vụ |
|---|---|
| AC1 | `POST /auth/mobile/verify` (`MobileAppSession`, `expires_in` 900) |
| AC2 | Mọi endpoint `bearerAuth` (mô tả `bearerAuth`, `Unauthorized`) |
| AC3, AC3a, AC3b | `POST /auth/mobile/session/refresh` (200, `refresh_expires_at`) |
| AC4, AC5 | `POST /auth/mobile/session/refresh` (cửa sổ 30 giây, dùng lại → 401 + thu hồi) |
| AC6 | `POST /auth/mobile/session/refresh` (401 một `detail` cho mọi nguyên nhân) |
| AC7 | `POST /auth/logout` |
| AC8 | `POST /auth/logout-all` |
| AC9 | Không có endpoint mới; luồng xóa tài khoản hiện có. 401 sau xóa ghi ở `Unauthorized`, `AuthUnauthorized` |
| AC10 | `/auth/admin/*` không đổi; refresh mobile trả 401 cho token không phải phiên `mobile`; logout trả 403 cho `admin_web` |
| AC11 | Mô tả `bearerAuth` (token không gắn phiên → 401) |
| AC12–AC15 | Hành vi client ghi trong mô tả refresh, logout (QD-05, QD-06, QD-29) |
| AC16 | Mô tả `refresh_token` (bí mật, không ghi log); không có endpoint trả lại refresh token ngoài verify/refresh |
| AC17 | `POST /auth/mobile/session/refresh` (gửi trùng trong 30 giây) |
| AC18 | Không thuộc contract (migration) |
| AC19 | Toàn bộ thay đổi mục 2 |
| AC20 | Không thuộc contract |

## 6. Kiểm tra đã chạy

| Lệnh | Kết quả | Log |
|---|---|---|
| Kiểm `$ref` và `operationId` bằng Python (`json` chuẩn) | 789 `$ref`, 0 không resolve; không trùng `operationId`; mã trạng thái 3 endpoint mới đúng như mục 3 | `evidence/contract-validate.log` |
| `cd backend && python -m pytest tests/unit/test_contract_auth.py -q` | **Không chạy được**: lỗi collection `ModuleNotFoundError: No module named 'anthropic'` (môi trường Python của máy thiếu dependency backend). Dù chạy được, test này dự kiến fail cho tới khi backend implement. | `evidence/contract-validate.log` |
| Round-trip JSON | `json.dumps(indent=2, ensure_ascii=False)` + CRLF tái tạo đúng file gốc trước khi sửa, nên diff chỉ chứa thay đổi thật | (kiểm trong phiên, không lưu log) |

Không có validator OpenAPI chuẩn (ví dụ `openapi-spec-validator`) trong môi trường, và `AGENTS.md` không chỉ định công cụ validate. Chưa validate theo meta-schema OpenAPI 3.1.

## 7. Câu hỏi mở

Q1 [không chặn] Có cần giữ tương thích cho app mobile bản cũ đã cài không?
- Ảnh hưởng: nếu có người dùng thật đang chạy app bản cũ, họ bị đưa về đăng nhập mỗi 15 phút cho tới khi cập nhật. Muốn tránh thì phải giữ token 10 ngày cho client không gửi `device_id`/không biết refresh, kéo dài rủi ro.
- Lựa chọn: A. Không giữ, phát hành app trước hoặc cùng lúc / B. Giữ hành vi cũ cho client cũ một thời gian.
- Giả định mặc định: A.

Q2 [không chặn] Đường dẫn logout.
- Ảnh hưởng: `/auth/logout`, `/auth/logout-all` là đường dẫn chung, hiện chỉ nhận phiên `mobile` (403 với `admin_web`). Nếu sau này admin dùng chung (Q4 của `01`), chỉ cần nới 403. Nếu muốn tách rõ thì đổi thành `/auth/mobile/logout`, `/auth/mobile/logout-all`.
- Lựa chọn: A. Giữ `/auth/logout*` / B. Đổi sang `/auth/mobile/logout*`.
- Giả định mặc định: A.

## 8. Phát sinh

- `backend/tests/unit/test_contract_auth.py`: test `test_success_responses_carry_no_supabase_tokens` khẳng định chữ `refresh_token` không xuất hiện trong response `/auth/*`. Test này được viết để chặn lộ refresh token **của Supabase**; với refresh token của chính backend nó sẽ fail. Giai đoạn plan cần sửa test thành chặn token Supabase nhưng cho phép `session.refresh_token` của phiên `mobile`, và thêm 3 endpoint mới vào `OPERATIONS`. Logout không có request body, nên helper `_json_schema(c_op)` cần xử lý trường hợp không có body.
- Helper `_shape` của test không gộp `allOf`, nên `MobileAppSession` được viết dạng object phẳng thay vì `allOf` lên `AppSession`.
- Môi trường Python dùng để chạy test thiếu `anthropic` (và có thể các dependency khác của backend). Cần cài theo `backend/pyproject.toml` hoặc dùng venv của backend trước giai đoạn implement.
- Script đã dùng để sửa contract: `work/adhoc-20261209-jwt-session-revocation/scratch/edit_contract.py` (bản đầu dùng `allOf`; bước làm phẳng chạy riêng). Không commit thư mục `scratch/`.

## Bước tiếp theo

- Đang chờ: người duyệt xem `api_contract/openapi.json` (diff trên nhánh `feat/adhoc-20261209-jwt-session-revocation`) và có thể xác nhận giả định mặc định của Q1, Q2.
- Việc cần làm: người dùng chạy `python .agents/scripts/gate.py approve adhoc-20261209-jwt-session-revocation contract`. Sau đó giai đoạn plan (`wf-plan`).
- Cập nhật lần cuối: 2026-12-09, Claude Code
