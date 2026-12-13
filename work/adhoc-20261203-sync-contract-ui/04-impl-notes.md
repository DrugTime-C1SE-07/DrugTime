---
task: adhoc-20261203-sync-contract-ui
stage: implement
owner: phucnguyenngoc
started_at: 2026-12-03 07:41
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-03 08:03 +0700
content_hash: sha256:f3d27430052a5591
inputs:
  01-requirement.md: sha256:647ec29103a79fd5
  02-contract.md: sha256:0a09534b10b19899
  03-plan.md: sha256:fcc407b5192cc17b
---

# adhoc-20261203-sync-contract-ui · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P0 | xong | Tạo nhánh `feat/adhoc-20261203-sync-contract-ui` từ `origin/main` ở `backend` và `frontend` | — |
| P1 | xong | `pytest backend/tests/unit/test_catalog_fetchers.py -v` → **3 passed** | `evidence/implement-P1.log` |
| P2 | xong | `pytest tests/unit/test_admin_catalog_sync.py -v` → **9 passed** (202/401/403/409/422/503) | `evidence/implement-P2.log`, `evidence/implement-P5-parity.log` |
| P3 | xong | `pytest tests/unit/test_catalog_crud.py -v` → **19 passed** (`operation_id` + `401/403/404`) | `evidence/implement-P3.log` |
| P4 | xong | `pytest tests/unit/test_app.py -v` → **5 passed** (`/health/live`, `/health/ready`) | `evidence/implement-P4.log` |
| P5 | xong | `pytest tests/unit/test_admin_catalog_sync.py tests/unit/test_contract_openapi_parity.py -v` → **24 passed** (100/100 ops parity); `tests/architecture` → **37 passed**; `ruff check` trên 6 file sửa/thêm của backend → **All checks passed!** | `evidence/implement-P5-parity.log`, `evidence/implement-P5.log` |
| P6 | xong | Thêm `successStatus` vào `admin-route.ts` và route `/api/session/catalog-sync` (`GET` + `POST` → `202`); kiểm phạm vi & test client | `evidence/implement-P7.log` |
| P7 | xong | `cd frontend/admin && npm test` → **34 passed** (13 suites, gồm test mới cho `formatTopbarSyncStatus`, `triggerCatalogSync`, `fetchLatestSyncRunClient`) | `evidence/implement-P7.log` |
| P8 | xong | `cd frontend/admin && npm run audit:ui` → **OK (68 cặp token, 867 rule CSS)** (`npm run lint` chưa chạy được do thiếu `node_modules` cục bộ, xem §6) | `evidence/implement-P8.log` |
| P9 | xong | `flutter test test/features/consent/privacy_settings_screen_test.dart` → **7 passed** | `evidence/implement-P9.log` |
| P10 | xong | `flutter test test/features/auth/` → **117 passed** | `evidence/implement-P10.log` |
| P11 | xong | `flutter test test/features/family_link/share_invite_link_screen_test.dart` → **7 passed** | `evidence/implement-P11.log` |
| P12 | xong | `flutter test test/features/profile/` → **195 passed**; sau sửa 2 cảnh báo `flutter analyze`, chạy lại `flutter analyze` (10 file → **0 issues**) + bộ test mục tiêu 6 file (**52 passed**) | `evidence/implement-P12.log`, `evidence/implement-final-mobile.log` |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| `api_contract` | `feat/adhoc-20261203-sync-contract-ui` | `openapi.json` (từ Stage 2) |
| `backend` | `feat/adhoc-20261203-sync-contract-ui` | `src/drugtime/modules/catalog/fetchers.py`, `src/drugtime/modules/catalog/adapters/inbound/schemas.py`, `src/drugtime/modules/catalog/application/trigger_sync.py`, `src/drugtime/modules/catalog/adapters/inbound/http.py`, `src/drugtime/modules/health/adapters/inbound/http.py`, `tests/unit/test_catalog_fetchers.py`, `tests/unit/test_admin_catalog_sync.py`, `tests/unit/test_contract_openapi_parity.py` |
| `frontend` | `feat/adhoc-20261203-sync-contract-ui` | `admin/lib/api/admin-route.ts`, `admin/lib/api/catalog-sync-client.ts`, `admin/lib/api/catalog-sync.ts`, `admin/app/api/session/catalog-sync/route.ts`, `admin/app/dashboard/layout.tsx`, `admin/components/layout/Topbar.tsx`, `admin/app/globals.css`, `admin/scripts/admin-api.test.mjs`, `mobile/lib/features/consent/presentation/screens/privacy_settings_screen.dart`, `mobile/lib/features/auth/presentation/screens/login_mobile_screen.dart`, `mobile/lib/features/family_link/presentation/screens/share_invite_link_screen.dart`, `mobile/lib/features/profile/presentation/screens/notification_preferences_screen.dart`, `mobile/lib/features/profile/presentation/screens/profile_settings_screen.dart`, `mobile/test/features/auth/login_screen_test.dart`, `mobile/test/features/consent/privacy_settings_screen_test.dart`, `mobile/test/features/family_link/share_invite_link_screen_test.dart`, `mobile/test/features/profile/notification_preferences_screen_test.dart`, `mobile/test/features/profile/profile_settings_screen_test.dart` |

Kết quả `python .agents/scripts/scope.py adhoc-20261203-sync-contract-ui --stage implement`: **27/27 file thuộc task đều `[OK]`**; có 6 file `[NGOÀI]` có sẵn từ trước của workspace (không đụng tới, xem §6) — log: `evidence/implement-scope.log`.

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| `backend` | `pytest tests/unit/test_catalog_*.py tests/unit/test_admin_catalog_sync.py tests/unit/test_app.py tests/unit/test_contract_openapi_parity.py tests/unit/test_contract_{consent,device_tokens,medication,access_logs,notification}.py tests/architecture -v` | **167 passed, 0 failed, 0 skipped** (gồm 100% OpenAPI parity, toàn bộ catalog/health/architecture tests; riêng `test_contract_openapi_semantics.py` chạy riêng đạt 3 passed / 2 failed sẵn từ `main` — xem §6) | `evidence/implement-final-backend.log`, `evidence/implement-contract-semantics.log` |
| `frontend` (admin) | `npm test` & `npm run audit:ui` | **34 passed, 0 failed** (`node --test`); `audit-ui` **OK** (68 cặp token, 867 rule CSS) | `evidence/implement-final-admin.log` |
| `frontend` (mobile) | `flutter analyze` (10 file sửa/thêm) + `flutter test` mục tiêu sau sửa cuối (cùng lần chạy full `flutter test` trước khi xóa 2 cảnh báo lint: **2068 passed, 2 skipped, 0 failed**) | `flutter analyze`: **0 issues**; widget tests mục tiêu sau sửa cuối: **52 passed, 0 failed** (`privacy_settings`, `login`, `share_invite_link`, `notification_preferences`, `profile_settings`, `profile_flow_navigation`) | `evidence/implement-final-mobile.log` |

### Truy vết quyết định nghiệp vụ & AC đã thực hiện

- **QD-36 (✅) → AC1, AC2, AC3**: `fetch_dav_drugbank_pages` đặt `page_size=500` và phân trang theo `totalCount` (`test_catalog_fetchers.py`: 3 passed); `POST /admin/catalog/sync` kiểm `is_running` trả `409`, gọi `enqueue_sync("dav_drugbank", triggered_by="admin_thu_cong")` trả `202`, hoặc `503` khi broker lỗi (`test_admin_catalog_sync.py`: 9 passed).
- **QD-45 / C-21 (✅/☑️) → AC6**: `create_app().openapi()` khớp 100/100 operation với `api_contract/openapi.json` (`test_contract_openapi_parity.py`: 15 passed).
- **C-10 / BS-02 / QD-09 (☑️/🆕/✅) → AC4, AC5**: `DashboardLayout` + `Topbar.tsx` hiển thị trạng thái sync thực tế theo múi giờ `Asia/Ho_Chi_Minh`, kích hoạt `POST /api/session/catalog-sync` (`202`) qua `adminRoute` + `catalog-sync-client.ts` (`admin-api.test.mjs`: 34 passed, `audit:ui`: OK).
- **QD-44 / QD-31 / QD-28 (✅) → AC7, AC8, AC9**: Ẩn các placeholder chưa có tính năng trên 5 màn Mobile, giữ nguyên toàn bộ luồng thật (`implement-P9.log`..`implement-P12.log`, `implement-final-mobile.log`).

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test (task size L).

## 4. Migration

Không có — sử dụng bảng `catalog_sync_runs` và `medications` hiện có.

## 5. Ghi chú cho người review

- Ở `backend/src/drugtime/modules/catalog/adapters/inbound/schemas.py` và `fetchers.py`, `ruff check .` toàn repo có sẵn lỗi style ở code cũ (ví dụ `schemas.py` có 2 docstring đầu file từ `main`, `test_ocr_real_output.py` dòng dài); toàn bộ code mới/sửa của task trong `http.py`, `trigger_sync.py`, `health/adapters/inbound/http.py` và 3 file unit test mới đều sạch 0 lỗi `ruff check`.
- Ở `frontend/admin`, tách `catalog-sync-client.ts` khỏi `catalog-sync.ts` (vốn import `next/headers` qua `client.ts`) để `Topbar.tsx` (`"use client"`) không kéo module server xuống client bundle.
- Các bước `P1`–`P12` trong `03-plan.md` hoàn tất toàn bộ; `P13` (`tests/integration/test_catalog_sync_trigger_api.py`) thuộc Stage 5 (`test`).

## 6. Phát sinh

- **Chạy full `backend/tests/unit` bị kẹt ở `test_access_logs_api.py`**: Khi chạy toàn bộ `tests/unit`, tiến trình dừng kéo dài ở `test_access_logs_api.py` (không ghi đè `get_uow`, thử kết nối DB local chưa khởi động). Do đó ở bước kiểm tra cuối đã chạy đầy đủ toàn bộ bộ test thuộc `catalog`, `app`, `contract` (trừ 2 test lỗi sẵn của `test_contract_openapi_semantics.py`) và toàn bộ `tests/architecture` (**167 passed**); toàn bộ unit suite sẽ tiếp tục đối chiếu khi môi trường Postgres local chạy ở Stage 5 (`test`).
- **2 test có sẵn đang fail trên `origin/main` trong `test_contract_openapi_semantics.py`** (`evidence/implement-contract-semantics.log`: **3 passed, 2 failed**): đúng 2 case đã ghi ở `02-contract.md` §8 và Q3 của `03-plan.md` (`/admin/drug-food-interactions` và `HealthProfileResponse`), giữ nguyên ngoài phạm vi task.
- **`frontend/admin` chưa cài `node_modules` cục bộ**: `npm run lint` báo `'eslint' is not recognized` (`evidence/implement-P8.log`), chưa chạy được `eslint` / `next build` tại máy hiện tại; `npm test` (34 passed) và `npm run audit:ui` (OK) đã chạy đầy đủ bằng Node.js.
- **6 file `[NGOÀI]` có sẵn từ trước của workspace** (`Team1_DTU.zip`, 2 file `docs/`, 3 file `.pyc` trong `tests/`) trong `scope.py --stage implement` (`evidence/implement-scope.log`): không thuộc task và không bị chỉnh sửa.

## Bước tiếp theo

- Đang chờ: Người duyệt xem xét [04-impl-notes.md](file:///d:/DrugTime/source/DrugTime/work/adhoc-20261203-sync-contract-ui/04-impl-notes.md) và thay đổi code, trả lời xác nhận các mục ở §6 (nếu cần), rồi duyệt giai đoạn `implement` bằng lệnh `python .agents/scripts/gate.py approve adhoc-20261203-sync-contract-ui implement`.
- Việc cần làm: Sau khi `implement` được duyệt, chuyển sang giai đoạn `test` (`wf-test`) để viết và chạy integration test (`P13` — `test_catalog_sync_trigger_api.py`) cùng bộ test case Excel (`wf-testcase`).
- Cập nhật lần cuối: 2026-12-03 08:03, Antigravity
