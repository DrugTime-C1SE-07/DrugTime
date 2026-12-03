---
task: adhoc-20261203-sync-contract-ui
stage: review
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-03 08:37 +0700
content_hash: sha256:0262883ed9ec6cd1
inputs:
  01-requirement.md: sha256:647ec29103a79fd5
  02-contract.md: sha256:0a09534b10b19899
  03-plan.md: sha256:fcc407b5192cc17b
  04-impl-notes.md: sha256:f3d27430052a5591
  05-test-report.md: sha256:3de4984416600732
---

# adhoc-20261203-sync-contract-ui · Review

## 1. Kết luận

Đạt, kèm lưu ý (0 Critical, 0 High, 3 Medium, 4 Low).

## 2. Phạm vi đã review

Tất cả thay đổi hiện đang nằm chưa commit trên nhánh `feat/adhoc-20261203-sync-contract-ui` của từng submodule (chưa có commit nào ahead of `origin/main`):

| Submodule | Lệnh diff đã đọc |
|---|---|
| `api_contract` | `git -C api_contract diff --ignore-cr-at-eol` + đối chiếu JSON cấu trúc với `origin/main:openapi.json` |
| `backend` | `git -C backend diff --ignore-cr-at-eol` + đọc toàn bộ 5 file mới (`trigger_sync.py`, `test_catalog_fetchers.py`, `test_admin_catalog_sync.py`, `test_contract_openapi_parity.py`, `test_catalog_sync_trigger_api.py`) |
| `frontend` | `git -C frontend diff --ignore-cr-at-eol admin/` & `mobile/` + đọc toàn bộ 3 file mới (`admin/lib/api/catalog-sync-client.ts`, `admin/app/api/session/catalog-sync/route.ts`, `mobile/test/features/profile/profile_settings_screen_test.dart`) |

Kết quả `python .agents/scripts/scope.py adhoc-20261203-sync-contract-ui --stage implement` (`evidence/review-scope.log`):
- Toàn bộ **27 file** Stage 2 & Stage 4 (`api_contract/openapi.json`, 8 file `backend`, 18 file `frontend`) đều `[OK]`.
- Báo `[NGOÀI]` **8 file**: `backend/tests/integration/test_catalog_sync_trigger_api.py` (thuộc Stage 5 `test`, hợp lệ ở `scope.py --stage test` trong `evidence/test-scope.log`), 3 file `.pyc` trong `tests/`, `Team1_DTU.zip`, và 3 file có sẵn trong `docs/` (`Product-and-Sprint-backlog-DrugTime.xlsx`, `~$Product-and-Sprint-backlog-DrugTime.xlsx`, `DrugTime_Architecture.docx`) không thuộc task và không bị chỉnh sửa.

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | **Đạt** — Đáp ứng đủ AC1–AC9: `fetch_dav_drugbank_pages` đặt `page_size=500` và đọc `total = result.get("totalCount")` (`backend/src/drugtime/modules/catalog/fetchers.py:17,47`); `POST /admin/catalog/sync` (`http.py:133-163`) kiểm `is_running` trả `409`, enqueue `dav_drugbank` với `triggered_by="admin_thu_cong"` trả `202`, `503` khi lỗi broker; `Topbar.tsx` + `layout.tsx` bỏ chuỗi cứng `"Sync: 2 phút trước"` / `"142 bản ghi mới"` và gắn nút kích hoạt `POST /api/session/catalog-sync`; `api_contract/openapi.json` khớp 100/100 operations với `create_app().openapi()`; 5 màn hình Mobile ẩn các điều khiển giả `'Chưa khả dụng'` và giữ nguyên luồng thật. |
| Phạm vi | **Đạt** — 27/27 file Stage 2/4 khớp bảng `03-plan.md` §3 (`[OK]`); 1 file Stage 5 (`test_catalog_sync_trigger_api.py`) hợp lệ ở `--stage test`. Không sửa file `docs` hay `tests`. |
| Contract | **Đạt** — Đối chiếu `origin/main:openapi.json` với `api_contract/openapi.json`: thêm đúng 14 operations (13 op T7 + `POST /admin/catalog/sync`), 0 operation bị xóa, 0 path/schema sẵn có bị thay đổi nội dung. `test_contract_openapi_parity.py` (15 cases) xác nhận khớp `operationId`, `security: bearerAuth`, `requestBody` và `200/201/202` shapes. `admin/app/api/session/catalog-sync/route.ts:8` cấu hình `successStatus=202` khớp contract `202 Accepted`. |
| Bất biến kiến trúc | **Đạt** — (1) Admin Web chỉ gọi Backend qua BFF server/route handler (`/api/session/catalog-sync`), giữ JWT trong cookie `httpOnly`, không có Supabase key ở client; tách `catalog-sync-client.ts` không import `next/headers`. (2) `POST /admin/catalog/sync` và 5 endpoint `/admin/medications*` dùng `AdminDep = Depends(identity.require_admin)` đọc từ DB mỗi request (không cache quyền). (3) `syncTime` trong `catalog-sync-client.ts:36` dùng cố định `timeZone: "Asia/Ho_Chi_Minh"`. (4) `tests/architecture` pass 37/37. (Task không chạm dữ liệu sức khỏe bệnh nhân hay migration SQL.) |
| Bảo mật | **Đạt** — Không có secret/token trong code hay log; `adminRoute` (`admin-route.ts:18-20`) kiểm CSRF `origin !== nextUrl.origin` cho `POST`, đặt `Cache-Control: no-store` và chuẩn hóa lỗi `{ error: "request_failed" }` không rò chi tiết backend; `CatalogSyncTriggerRequest` đặt `extra="forbid"`; `CatalogSyncRepository.is_running` dùng SQL bind param `:source`. |
| Xử lý lỗi | **Đạt, kèm lưu ý** — Backend map đúng `Conflict` → `409`, `(KombuError, OSError)` → `503` (`trigger_sync.py:20-25`); `DashboardLayout` bọc `fetchSyncRuns` trong `try/catch` đặt `initialSyncUnavailable = true` để không sập shell (`layout.tsx:22-28`); `Topbar.tsx:62-83` phân biệt `409`, `401/403`, và lỗi khác qua toast. Lưu ý nhỏ ở `Topbar.tsx:54-61`: vì Celery bất đồng bộ, `refreshLatestRun()` ngay sau `202` có thể vẫn đọc bản ghi cũ nếu worker chưa tạo dòng `dang_chay` kịp (xem mục 4). |
| Hiệu năng | **Đạt** — `fetch_dav_drugbank_pages` khôi phục `page_size=500` giảm số round-trip HTTP khi tải toàn danh mục; `DashboardLayout` chỉ gọi `fetchSyncRuns({ limit: "1", offset: "0" })` khi có session cookie. Không phát sinh N+1 hay query không giới hạn. |
| Chất lượng test | **Đạt, kèm lưu ý** — Unit test mới (`test_catalog_fetchers.py`, `test_admin_catalog_sync.py`, `test_contract_openapi_parity.py`, `admin-api.test.mjs`, `profile_settings_screen_test.dart` và 4 file widget test cập nhật) có assertion rõ ràng cho cả đường thành công và đường lỗi (`401/403/409/422/503`, `page_size<=0`, payload lỗi). Tuy nhiên `backend/tests/integration/test_catalog_sync_trigger_api.py` bị skip (cùng toàn bộ `tests/integration`) do thiếu Docker/Supabase local, và `frontend/admin` chưa chạy được `npm run lint` / `next build` do thiếu `node_modules` cục bộ. |
| Dễ đọc và nhất quán | **Đạt, kèm lưu ý** — Code bám sát pattern hexagonal (backend), BFF `adminRoute` (admin) và `ProfileFlowRow`/`ProfileFlowSection` (mobile); `flutter analyze` trên 10 file sửa/thêm báo `0 issues`. Lưu ý: 5 file bị đổi line-ending sang CRLF và `test_catalog_sync_trigger_api.py:85` vượt 100 ký tự theo `ruff`. |
| Đối chiếu 04/05 với log trong `evidence/` | **Đạt, kèm lưu ý** — Kết quả trong `04-impl-notes.md`, `05-test-report.md` và `testcases.json` khớp với các log trong `evidence/` (`implement-final-backend.log`: 167 passed; `implement-contract-semantics.log`: 3 passed, 2 failed sẵn từ `main`; `implement-final-admin.log`: 34 passed + `audit-ui: OK`; `implement-P8.log`: `eslint` không chạy được do thiếu `node_modules`; `test-integration.log`: 7 skipped / 1779 skipped; `testcase-xlsx.log`: `validate` & `build` pass 22 cases: 19 Pass, 0 Fail, 3 Pending). Sai lệch nhỏ: `04-impl-notes.md` §1/§3 ghi chạy lại "6 file" mobile trong `implement-final-mobile.log`, thực tế log này chạy 5 file (thiếu `profile_settings_screen_test.dart`, đã được reviewer chạy bổ sung và xác nhận pass 1/1). |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| **Medium** | `frontend/admin` (`package.json`, `Topbar.tsx`, `layout.tsx`, `admin-route.ts`, `catalog-sync-client.ts`, `app/api/session/catalog-sync/route.ts`) | `npm run lint` (`eslint`) thất bại vì máy local chưa có `node_modules` (`evidence/implement-P8.log`), và chưa chạy kiểm tra TypeScript/`next build`. | Cài dependencies (`cd frontend/admin && npm ci`) rồi chạy `npm run lint && npm run build && npm test && npm run audit:ui` (hoặc xác nhận CI pass đầy đủ) trước khi merge PR `frontend`. |
| **Medium** | `backend/tests/integration/test_catalog_sync_trigger_api.py` (`evidence/test-integration.log`) | Toàn bộ 7 test tích hợp liên quan (`test_catalog_sync_trigger_api.py`, `test_catalog_sync_history.py`) đang bị skip do không có Docker/Supabase local; hành vi `POST /admin/catalog/sync` đối chiếu DB thật (`catalog_sync_runs.status='dang_chay'`, rút quyền `system_role='user'`) chưa được chạy thực tế. | Bật Docker/Supabase local hoặc chạy pipeline CI để thực thi `cd backend && supabase db reset && pytest tests/integration/test_catalog_sync_trigger_api.py tests/integration/test_catalog_sync_history.py` và cập nhật `TC-CATSYNC-11` trước khi merge. |
| **Medium** | `frontend/admin/components/layout/Topbar.tsx:54-61` | Sau khi `triggerCatalogSync("dav_drugbank")` trả `202 queued`, `Topbar` gọi `refreshLatestRun()` ngay lập tức. Vì worker Celery chạy bất đồng bộ nên nếu worker chưa kịp ghi dòng `dang_chay` vào `catalog_sync_runs`, nhãn trên Topbar vẫn hiển thị lần chạy cũ cho tới lần tải trang tiếp theo. | Chấp nhận được ở bản hiện tại (toast đã báo rõ `"Đã xếp hàng đồng bộ"`), hoặc cân nhắc đánh dấu trạng thái chờ ngắn / poll nhẹ vài giây trong lần cải tiến sau. |
| **Low** | `api_contract/openapi.json`, `backend/src/drugtime/modules/catalog/fetchers.py`, `backend/src/drugtime/modules/health/adapters/inbound/http.py`, `frontend/admin/app/globals.css`, `frontend/mobile/lib/features/auth/presentation/screens/login_mobile_screen.dart` | 5 file trên vốn dùng LF (`\n`) ở `origin/main` nhưng hiện mang CRLF (`\r\n`), khiến `git diff` thông thường hiện thay thế toàn bộ file. | Chuẩn hóa 5 file về LF (`\n`) trước khi commit để PR diff chỉ hiện các dòng thực sự thay đổi. |
| **Low** | `backend/tests/integration/test_catalog_sync_trigger_api.py:85` | `ruff check` báo `E501 Line too long (103 > 100)` ở chữ ký hàm `test_non_admin_and_revoked_admin_receive_403__AC2` (cùng các lỗi ruff có sẵn từ `main` ở `schemas.py` và `fetchers.py:3`). | Xuống dòng chữ ký hàm dòng 85 trong `test_catalog_sync_trigger_api.py` để file mới sạch 100% `ruff check`. |
| **Low** | `work/adhoc-20261203-sync-contract-ui/04-impl-notes.md:34,52` vs `evidence/implement-final-mobile.log` | `04-impl-notes.md` ghi chạy lại 6 file widget test mục tiêu sau sửa lint cuối, nhưng `implement-final-mobile.log` chỉ chứa 5 file (thiếu `profile_settings_screen_test.dart`, đã pass ở `implement-P12.log` và vừa được reviewer chạy lại pass 1/1). | Không cần mở lại implement; lưu ý đối chiếu đúng chứng từ khi hoàn tất báo cáo. |
| **Low** | `work/adhoc-20261203-sync-contract-ui/testcases.xlsx` vs `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` | Chưa chạy `testcase_xlsx.py merge` vào file tổng do submodule `docs` đang có file sửa dở của người dùng trên nhánh khác. | Sau khi người dùng dọn/commit xong thay đổi ở `docs` (trên nhánh `main`), chạy `python .agents/scripts/testcase_xlsx.py merge adhoc-20261203-sync-contract-ui` nếu muốn gộp vào sổ tay tổng. |

## 5. Mô tả PR

Nhánh làm việc ở superproject và cả 3 submodule bị chạm (`api_contract`, `backend`, `frontend`): `feat/adhoc-20261203-sync-contract-ui` (từ `origin/main`).

**Thứ tự merge bắt buộc theo `wf-git`:**
1. PR `api_contract` → `main`
2. PR `backend` → `main` (chỉ merge sau khi PR `api_contract` đã vào `main` và submodule CI / parity test xanh)
3. PR `frontend` → `main` (có thể review song song, merge sau `backend` nếu deploy đồng thời)
4. PR superproject (`DrugTime`) → `main` (bump con trỏ `api_contract`, `backend`, `frontend` tới SHA **sau merge** trên `origin/main` + commit `work/adhoc-20261203-sync-contract-ui/`)

---

### PR 1: `api_contract` — Sync OpenAPI contract for Catalog Sync (T5) and 13 missing backend endpoints (T7)

- **Task ID:** `adhoc-20261203-sync-contract-ui`
- **Tóm tắt:**
  - Thêm `POST /admin/catalog/sync` (`triggerCatalogSync`, `202`/`401`/`403`/`409`/`422`/`503`) phục vụ Admin kích hoạt đồng bộ danh mục thủ công (T5).
  - Bổ sung 13 operation hiện có trên backend nhưng còn thiếu trong `openapi.json` (T7): `GET /admin/catalog/sync-runs`, `GET /admin/deletion-requests`, 5 operation `/admin/medications*`, `GET /health/live`, `GET /health/ready`, `PUT/DELETE /me/device-tokens`, `GET/PUT /me/notification-preferences`, kèm các schema & tag `health` liên quan.
- **AC & kiểm tra:** AC6 (`test_contract_openapi_parity.py`, `test_contract_{consent,device_tokens,medication,access_logs,notification}.py` pass).
- **Rủi ro:** Không phá vỡ tương thích ngược; toàn bộ path/schema sẵn có giữ nguyên. Lưu ý PR `backend` phụ thuộc PR này.
- **Liên kết PR:** PR `backend` (liên kết sau khi mở), PR `frontend` (liên kết sau khi mở), PR superproject.

---

### PR 2: `backend` — Restore full DAV pagination, add `POST /admin/catalog/sync`, and sync OpenAPI metadata

- **Task ID:** `adhoc-20261203-sync-contract-ui`
- **Tóm tắt:**
  - Khôi phục phân trang DAV trong `catalog/fetchers.py` (`page_size: int = 500`, `total = result.get("totalCount")`) để tránh cắt danh mục ở 10 bản ghi.
  - Thêm `trigger_catalog_sync` (`catalog/application/trigger_sync.py`), schema `CatalogSyncTriggerRequest` / `CatalogSyncTriggerResponse` và route `POST /admin/catalog/sync` (`AdminDep`, trả `409 sync_already_running` nếu đang chạy, `202 queued` khi enqueue Celery, `503 sync_queue_unavailable` khi broker lỗi).
  - Gắn `operation_id` và `responses`/`HealthLiveResponse`/`HealthReadyResponse` cho 5 route `/admin/medications*` và `/health/live`, `/health/ready` để đạt 100/100 OpenAPI parity với `api_contract/openapi.json`.
  - Bổ sung unit tests (`test_catalog_fetchers.py`, `test_admin_catalog_sync.py`, `test_contract_openapi_parity.py`) và integration test (`test_catalog_sync_trigger_api.py`).
- **AC & kiểm tra:** AC1, AC2, AC3, AC6 — 167 unit & architecture tests pass (`implement-final-backend.log`); `test_contract_openapi_semantics.py` có 2 test fail sẵn trên `origin/main` ngoài phạm vi task (`/admin/drug-food-interactions` và `HealthProfileResponse`). `tests/integration/test_catalog_sync_trigger_api.py` & `test_catalog_sync_history.py` cần chạy trên CI/Supabase local trước khi merge.
- **Rủi ro:** Thay đổi `page_size` từ `10` lên `500` sẽ tải toàn bộ danh mục DAV ở lần sync thật tiếp theo (đúng thiết kế gốc).
- **Thứ tự / Liên kết:** Merge sau PR `api_contract`. Liên kết tới PR `api_contract`, PR `frontend`, PR superproject.

---

### PR 3: `frontend` — Wire Admin Topbar catalog sync (T5) & hide unimplemented Mobile UI placeholders (T8)

- **Task ID:** `adhoc-20261203-sync-contract-ui`
- **Tóm tắt:**
  - **Admin Web (`frontend/admin`):** Mở rộng `adminRoute` hỗ trợ `successStatus`, thêm `/api/session/catalog-sync` (`GET` & `POST` → `202`), tách `catalog-sync-client.ts`, nối `DashboardLayout` với `fetchSyncRuns({ limit: "1", offset: "0" })`, cập nhật `Topbar.tsx` hiển thị trạng thái sync thực theo `Asia/Ho_Chi_Minh` kèm nút kích hoạt đồng bộ và toast.
  - **Mobile (`frontend/mobile`):** Ẩn các placeholder `'Chưa khả dụng'` trên `LoginMobileScreen` (vào thẳng Email OTP), `PrivacySettingsScreen` (bỏ `"Bảo mật đăng nhập"` và 2 dòng giả), `ShareInviteLinkScreen` (bỏ 3 nút `Zalo`/`SMS`/`Email`), `NotificationPreferencesScreen` (bỏ `"Thông báo khác"`), `ProfileSettingsScreen` (bỏ `Chế độ tối`/`Ngôn ngữ`/`Đơn vị đo`, hiển thị phiên bản `1.0.0`); cập nhật và bổ sung widget tests.
- **AC & kiểm tra:** AC4, AC5, AC7, AC8, AC9 — `npm test` (34 passed), `npm run audit:ui` (OK), `flutter analyze` (10 file sửa/thêm: 0 issues), targeted widget tests (52 passed + `profile_settings_screen_test.dart` 1 passed). Cần chạy `npm run lint && npm run build` trên CI/máy có `node_modules`.
- **Kiểm tra thủ công (`manual`):**
  1. `TC-CATSYNC-12` (Admin Web): Đăng nhập `/dashboard`, xác nhận Topbar hiển thị trạng thái sync thật (không còn `"Sync: 2 phút trước"` / `"142 bản ghi mới"`), bấm `"Đồng bộ"` thấy toast `202` và bấm trùng khi đang chạy thấy cảnh báo `409`.
  2. `TC-MOBUI8-07` (Mobile): Mở 5 màn hình trên thiết bị/emulator ở scale 1.0x và 1.3x, xác nhận không còn nhãn `'Chưa khả dụng'` và không tràn chữ.
- **Thứ tự / Liên kết:** Merge sau PR `backend` (nếu deploy Admin Web đồng thời với API `POST /admin/catalog/sync`). Liên kết tới PR `api_contract`, PR `backend`, PR superproject.

---

### PR 4: Superproject (`DrugTime`) — Bump `api_contract`, `backend`, `frontend` & archive `work/adhoc-20261203-sync-contract-ui`

- **Task ID:** `adhoc-20261203-sync-contract-ui`
- **Tóm tắt:** Cập nhật con trỏ 3 submodule (`api_contract`, `backend`, `frontend`) tới commit đã merge trên `origin/main` của từng repo (lưu ý `pull --ff-only` sau squash/rebase merge theo `wf-git`), đồng thời lưu artifact & evidence tại `work/adhoc-20261203-sync-contract-ui/`.
- **Thứ tự / Liên kết:** Merge **cuối cùng** sau khi cả 3 PR `api_contract`, `backend`, `frontend` đã merge vào `main`.

## 6. Ghi chú cho quy trình

- Ở `04-impl-notes.md` §1/§3, danh sách file chạy trong `evidence/implement-final-mobile.log` ghi là 6 file nhưng lệnh thực tế chỉ liệt kê 5 file (thiếu `profile_settings_screen_test.dart`). Reviewer đã chạy bổ sung để kiểm chứng.
- Cần lưu ý trên Windows: các file LF khi agent ghi lại toàn bộ nội dung dễ bị chuyển sang CRLF nếu không giữ newline gốc, tạo nhiễu diff ở các file lớn như `openapi.json` hay `globals.css`.

## Bước tiếp theo

- Đang chờ: Người duyệt xem xét [06-review.md](file:///d:/DrugTime/source/DrugTime/work/adhoc-20261203-sync-contract-ui/06-review.md) và các lưu ý Medium/Low ở mục 4; chạy kiểm tra bổ sung trên môi trường có `node_modules` / Docker Supabase nếu muốn xử lý trước khi mở PR, rồi duyệt giai đoạn `review` bằng lệnh `python .agents/scripts/gate.py approve adhoc-20261203-sync-contract-ui review`.
- Việc cần làm: Sau khi `review` được duyệt, thực hiện commit (khuyến nghị chuẩn hóa LF và sửa E501 ở `test_catalog_sync_trigger_api.py:85` trước khi commit), push và mở PR theo đúng thứ tự mục 5 (`api_contract` → `backend` → `frontend` → superproject) theo `wf-git`.
- Cập nhật lần cuối: 2026-12-03 08:33, Antigravity
