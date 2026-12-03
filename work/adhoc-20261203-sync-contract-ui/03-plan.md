---
task: adhoc-20261203-sync-contract-ui
stage: plan
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-03 07:40 +0700
content_hash: sha256:fcc407b5192cc17b
inputs:
  01-requirement.md: sha256:647ec29103a79fd5
  02-contract.md: sha256:0a09534b10b19899
---

# adhoc-20261203-sync-contract-ui · Plan

## 1. Giải pháp

Task thực hiện đồng bộ ba hạng mục **T5**, **T7**, **T8** trên ba submodule (`api_contract` đã hoàn tất ở Stage 2; Stage 4 triển khai trên `backend` và `frontend`):

### 1.1. T5 — Catalog Sync Backend & Admin Web Topbar

1. **Khôi phục phân trang DAV (`backend`)**:
   - Trong `backend/src/drugtime/modules/catalog/fetchers.py`, đổi tham số mặc định `page_size: int = 500` và khôi phục `total = result.get("totalCount")` (xóa giá trị thử `10`) để `fetch_dav_drugbank_pages` lấy trọn bộ trang cho tới `skip >= totalCount` hoặc `items` rỗng.
   - Đảm bảo `run_sync` nhận đủ snapshot từ DAV để `soft_delete_missing` không đánh dấu nhầm thuốc đang lưu hành.
2. **Endpoint `POST /admin/catalog/sync` (`backend`)**:
   - Thêm schema `CatalogSyncTriggerRequest` (`additionalProperties: false`, `source: Literal["dav_drugbank"] = "dav_drugbank"`) và `CatalogSyncTriggerResponse` (`job_id`, `source`, `status="queued"`) trong `catalog/adapters/inbound/schemas.py`.
   - Thêm use case `trigger_catalog_sync` trong `catalog/application/trigger_sync.py`:
     - Kiểm tra `CatalogSyncRepository.is_running(uow, source)` → nếu đang `dang_chay`, ném `Conflict("sync_already_running")` (HTTP 409).
     - Gọi `enqueue(source, triggered_by="admin_thu_cong")`; bắt `KombuError` / `OSError` và ném `ServiceUnavailable("sync_queue_unavailable")` (HTTP 503).
   - Khai báo route `@router.post("/admin/catalog/sync", status_code=202, operation_id="triggerCatalogSync")` dùng `AdminDep` (`identity.require_admin` → 401/403) trong `catalog/adapters/inbound/http.py` (không chạm dữ liệu sức khỏe cá nhân; giữ đúng kiến trúc hexagonal và ma trận import `ALLOWED` của `catalog` chỉ phụ thuộc `identity`).
   - *Lựa chọn thay thế đã cân nhắc*: Gọi thẳng `enqueue_sync` trong HTTP router không kiểm tra `is_running`. Bỏ cách này vì đã chốt Q1=A ở `01-requirement.md`: kiểm `is_running` trả `409` giúp tránh enqueue thừa và phản hồi rõ cho Admin Web.
3. **Admin Web Topbar & Proxy (`/api/session/catalog-sync`) (`frontend/admin`)**:
   - Giữ bất biến bảo mật Admin Web (token trong cookie `httpOnly`, không gọi backend từ trình duyệt):
     - Mở rộng nhẹ `adminRoute` trong `frontend/admin/lib/api/admin-route.ts` thêm tham số tùy chọn `successStatus?: number` (mặc định giữ nguyên `POST → 201`, `GET → 200`) để `POST /api/session/catalog-sync` trả đúng `202 Accepted`.
     - Thêm route `frontend/admin/app/api/session/catalog-sync/route.ts`: `GET` chuyển tiếp `/admin/catalog/sync-runs` (cho phép query `source`, `status`, `limit`, `offset`), `POST` chuyển tiếp `/admin/catalog/sync` với `successStatus = 202`.
   - Tách helper dùng trên browser ra `frontend/admin/lib/api/catalog-sync-client.ts` (chỉ import `browserRequest`, `jsonOptions`, tuyệt đối không import `next/headers` từ `client.ts` để tránh lỗi bundle Client Component); re-export type và hàm thuần (`syncTime`, `SYNC_SOURCES`, `SYNC_STATUSES`, `formatTopbarSyncStatus`) lại từ `catalog-sync.ts` cho Server Components.
   - Trong `frontend/admin/app/dashboard/layout.tsx`, khi có `SESSION_COOKIE`, gọi `fetchSyncRuns(new URLSearchParams({ limit: "1", offset: "0" }))` trong `try/catch` (suy giảm an toàn khi lỗi, không làm sập shell) và truyền `initialLatestRun` + `initialSyncUnavailable` xuống `<Topbar />`.
   - Trong `frontend/admin/components/layout/Topbar.tsx`:
     - Bỏ chuỗi cứng `"Sync: 2 phút trước"` và `"142 bản ghi mới"`.
     - Hiển thị trạng thái thực tế qua `formatTopbarSyncStatus` (múi giờ `Asia/Ho_Chi_Minh`), chuông thông báo phản ánh kết quả lần chạy mới nhất (hoặc 0 nếu chưa có/lỗi).
     - Bổ sung nút kích hoạt đồng bộ thủ công (`RefreshCw`) gọi `triggerCatalogSync()`, khóa nút khi đang gửi, hiển thị toast rõ ràng theo mã trạng thái (`202` queued, `409` đang chạy, `401/403` phiên/quyền, `503/0` hàng đợi/mạng không khả dụng), đồng thời cập nhật trạng thái và gọi `router.refresh()` + `fetchLatestSyncRunClient()`.
   - *Lựa chọn thay thế đã cân nhắc*: Chỉ fetch `sync-runs` từ client khi mount `Topbar`. Bỏ cách này vì Server Layout render sẵn dữ liệu ngay lần đầu không bị nháy placeholder, kết hợp `GET /api/session/catalog-sync` chỉ để làm mới sau khi Admin bấm đồng bộ.

### 1.2. T7 — Đồng bộ OpenAPI & Metadata Backend (`backend`)

- `api_contract/openapi.json` đã cập nhật đủ 14 operation (13 op thiếu + `POST /admin/catalog/sync`) ở Stage 2.
- Bổ sung metadata còn thiếu trên backend để `create_app().openapi()` khớp 100% với `api_contract/openapi.json`:
  - `catalog/adapters/inbound/http.py`: gắn `operation_id` (`listAdminMedications`, `createAdminMedication`, `getAdminMedication`, `updateAdminMedication`, `deleteAdminMedication`) và `responses` (`401`, `403`, và `404` cho 3 route `{med_id}`) trên 5 route `/admin/medications*`; xóa comment `# TODO` cũ ở dòng 31.
  - `health/adapters/inbound/http.py`: thêm Pydantic models `HealthLiveResponse` và `HealthReadyResponse`, gắn `operation_id="getHealthLive"` và `operation_id="getHealthReady"` + `responses={200: {"model": HealthReadyResponse}, 503: {"model": HealthReadyResponse}}`.
- Thêm unit test `backend/tests/unit/test_contract_openapi_parity.py` kiểm tra toàn bộ tập `(method, path)` của `create_app().openapi()` bằng đúng tập operation của `api_contract/openapi.json` (100/100) và đối chiếu `operationId`, `responses`, `security`, schema của 14 endpoint T5+T7.

### 1.3. T8 — Ẩn Placeholder Mobile UI (`frontend/mobile`)

Áp dụng phương án Q2=A đã chốt trong `01-requirement.md`: loại bỏ hoàn toàn các điều khiển giả/`'Chưa khả dụng'` trên 5 màn hình, giữ nguyên mọi luồng thật và không để biến/import thừa gây cảnh báo analyzer:
1. `privacy_settings_screen.dart`: Bỏ section `"Bảo mật đăng nhập"` (4 dòng giả) và 2 dòng giả (`"Chia sẻ dữ liệu ẩn danh..."`, `"Tải xuống dữ liệu của tôi"`) trong `"Quyền riêng tư dữ liệu"`; xóa `_OffToggle` / `_securityIcon` không còn dùng. Giữ nguyên `"Ai có thể xem hồ sơ của tôi"`, consent toggles và 2 link pháp lý.
2. `login_mobile_screen.dart`: Đặt mặc định `_method = LoginMethod.email`; bỏ `LoginSegmentedPicker` và nhánh render `PhoneInputField`; chỉ render `EmailInputField`; giữ nguyên `TermsAgreementRow`, mascot tracking và gửi Email OTP. (Giữ nguyên file widget `PhoneInputField` và `LoginSegmentedPicker` để không làm vỡ unit test độc lập của chúng.)
3. `share_invite_link_screen.dart`: Bỏ vòng lặp render 3 nút giả `Zalo`, `SMS`, `Email` (`'Chưa khả dụng'`), giữ nguyên nút `"Sao chép link"` (`Key('invite-copy')`), nút `"Chia sẻ"` (`Key('invite-share')`), cảnh báo `family_sharing` tắt và trạng thái lỗi tải mã.
4. `notification_preferences_screen.dart`: Bỏ section `"Thông báo khác"` (gồm `"Nhắc lịch tái khám"` và `"Cập nhật ứng dụng"`). Giữ nguyên toàn bộ nhắc uống thuốc, âm thanh, cảnh báo tương tác/sắp hết thuốc, báo người giám sát và nút `"Lưu thay đổi"`.
5. `profile_settings_screen.dart`: Bỏ dòng `"Chế độ tối"` trong `"Giao diện"`, bỏ section `"Chung"` (`"Ngôn ngữ"`, `"Đơn vị đo"`), và thay `unavailable: true` ở `"Phiên bản ứng dụng"` bằng `trailing: Text('1.0.0', style: AppTextStyles.caption)` (khớp `pubspec.yaml` `1.0.0+1`). Giữ nguyên `"Chế độ đơn giản"`, `"Khóa ứng dụng"`, điều khoản, chính sách, đăng xuất, xóa tài khoản.

### 1.4. Kiểm tra quyết định nghiệp vụ áp dụng

| Quy tắc (Mã + nguồn) | Trạng thái nguồn | AC | Bước Pn | Test |
|---|---|---|---|---|
| **QD-36** (`drugtime_quyet_dinh_theo_chuc_nang.md` Mục 2): Giữ ID nội bộ, ngừng chọn mới thuốc mất ở nguồn, cách ly lỗi từng dòng, báo cáo đối soát | ✅ (baseline `QD-2026-10-03-v1`, chưa có chữ ký Mentor) | AC1, AC2, AC3 | P1, P2, P6, P7 | `test_catalog_fetchers.py`, `test_admin_catalog_sync.py`, `test_catalog_sync_trigger_api.py` |
| **QD-44** (Mục 1): Giai đoạn 1 dùng email; hoãn đăng nhập bằng số điện thoại / OAuth | ✅ | AC7 | P12 | `login_screen_test.dart` |
| **QD-31 / QD-28** (Mục 8, 9): Rút đồng ý từng mục đích có hiệu lực ngay; chỉ chia sẻ khi đủ điều kiện | ✅ | AC8 | P11, P13 | `privacy_settings_screen_test.dart`, `share_invite_link_screen_test.dart` |
| **QD-45 / C-21** (Mục 14): `api_contract/openapi.json` là chuẩn; 100% trường JSON tiếng Anh | ✅ / ☑️ | AC6 | P3, P4, P5 | `test_contract_openapi_parity.py`, `test_contract_*.py` |
| **C-10 / BS-02** (Mục 4): Cố định múi giờ `Asia/Ho_Chi_Minh` | ☑️ / 🆕 | AC4 | P9, P10 | `admin-api.test.mjs` (`formatTopbarSyncStatus`, `syncTime`) |
| **QD-09** (Mục 15): Celery + RabbitMQ cho tác vụ nền (`enqueue_sync`) | ✅ | AC2, AC3, AC5 | P2, P7, P8, P10 | `test_admin_catalog_sync.py`, `admin-api.test.mjs` |

*Ghi chú*: Task không chạm bảng dữ liệu bệnh nhân (`wf-health-endpoint` không áp dụng) và không sửa schema/migration (`wf-db-migration` không áp dụng). Quyền Admin trên `/admin/catalog/sync` và `/admin/medications*` được bảo vệ bởi `identity.require_admin` (401/403).

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`, Mục 1, 2, 4, 8, 9, 14, 15) | Xác nhận quy ước trạng thái (`✅`, `🆕`, `☑️`, `⏳`, `❓`); QD-36, QD-44, QD-31, QD-28, QD-45, QD-09 đều ở trạng thái `✅`; C-10, C-21 ở trạng thái `☑️`; BS-02 ở trạng thái `🆕`. Không có mâu thuẫn với `01-requirement.md` và `02-contract.md`. |
| `backend/src/drugtime/modules/catalog/fetchers.py` | Dòng 17 đặt `page_size: int = 10` (`# page_size: int = 500`), dòng 48 đặt `total = 10` (`# total = result.get("totalCount")`). |
| `backend/src/drugtime/modules/catalog/adapters/inbound/http.py` & `schemas.py` | Đã có `GET /admin/catalog/sync-runs` (dùng `AdminDep`/`require_admin`). 5 route `/admin/medications*` chưa gắn `operation_id` và `responses` `401/403/404`. Dòng 31 có comment `# TODO` cho `POST /admin/catalog/sync`. |
| `backend/src/drugtime/modules/catalog/adapters/outbound/job_queue.py`, `repository.py`, `service.py`, `tasks.py`, `api.py` | `enqueue_sync(source, triggered_by="admin_thu_cong")` trả `str` qua `celery_app.send_task`. `CatalogSyncRepository.is_running(uow, source)` kiểm tra job `dang_chay`. `kombu.exceptions.KombuError` sẵn có trong `.venv`. |
| `backend/src/drugtime/modules/health/adapters/inbound/http.py` | `live()` trả `dict[str, str]`, `ready()` trả `JSONResponse` (200/503), cả hai chưa gắn `operation_id` và `HealthLiveResponse` / `HealthReadyResponse`. |
| `backend/src/drugtime/main.py` & `shared/errors.py` | `Conflict` map HTTP 409, `ServiceUnavailable` map HTTP 503 (`{"detail": str(exc)}`). |
| `backend/tests/unit/test_contract_openapi_semantics.py`, `test_contract_medication.py`, `test_contract_device_tokens.py`, `test_contract_notification.py`, `test_catalog_crud.py`, `test_catalog_sync.py`, `test_catalog_sync_history.py`, `test_catalog_scheduling.py`, `test_app.py`, `backend/tests/architecture/test_module_dependencies.py` | Đối chiếu `create_app().openapi()` vs `api_contract/openapi.json` hiện chỉ còn thiếu đúng `('post', '/admin/catalog/sync')` phía backend. `test_contract_openapi_semantics.py` có 2 test lỗi sẵn từ `origin/main` (đã ghi ở `02-contract.md` §8). `catalog` chỉ được import `identity`. |
| `frontend/admin/components/layout/Topbar.tsx`, `app/dashboard/layout.tsx`, `app/dashboard/page.tsx`, `app/globals.css`, `lib/api/catalog-sync.ts`, `lib/api/admin-route.ts`, `lib/api/client.ts`, `lib/api/browser-client.ts`, `components/ui/Toast.tsx`, `scripts/admin-api.test.mjs`, `scripts/audit-ui.mjs`, `package.json` | `catalog-sync.ts` import `./client` (`next/headers`) nên không được import trực tiếp từ Client Component `Topbar.tsx`. `adminRoute` đang gán cứng status `201` cho `POST`. `Topbar.tsx` hardcode `"Sync: 2 phút trước"` và `"142 bản ghi mới"`. Admin Web có `npm run lint`, `npm run audit:ui`, `npm test` (`node --test scripts/*.test.mjs`). |
| `frontend/mobile/lib/features/consent/presentation/screens/privacy_settings_screen.dart` & `test/features/consent/privacy_settings_screen_test.dart` | Có 4 dòng giả ở `"Bảo mật đăng nhập"` và 2 dòng giả ở `"Quyền riêng tư dữ liệu"`. |
| `frontend/mobile/lib/features/auth/presentation/screens/login_mobile_screen.dart` & `test/features/auth/login_screen_test.dart`, `auth_screens_layout_test.dart` | Mặc định `_method = LoginMethod.phone`; `login_screen_test.dart` đang tap `'Email'`, `'Số điện thoại'` và kiểm tra `LoginSegmentedPicker` / `PhoneInputField` nên cần cập nhật test cùng lúc. |
| `frontend/mobile/lib/features/family_link/presentation/screens/share_invite_link_screen.dart` & `test/features/family_link/share_invite_link_screen_test.dart` | Có 3 nút disabled `Zalo`, `SMS`, `Email` (`'Chưa khả dụng'`). |
| `frontend/mobile/lib/features/profile/presentation/screens/notification_preferences_screen.dart` & `test/features/profile/notification_preferences_screen_test.dart` | Section `"Thông báo khác"` có 2 mục `unavailable: true`; `TC-606-24` cần cập nhật theo Q2=A. |
| `frontend/mobile/lib/features/profile/presentation/screens/profile_settings_screen.dart`, `shared/widgets/profile_flow_widgets.dart`, `pubspec.yaml`, `test/features/profile/profile_flow_navigation_test.dart`, `profile_flow_visual_test.dart` | `pubspec.yaml` đặt `version: 1.0.0+1`. `ProfileFlowRow` hỗ trợ `trailing: Text('1.0.0', ...)` khi `unavailable: false`. `profile_flow_navigation_test.dart` kiểm `Chưa khả dụng` cho `Đăng xuất` khi `args == null` (vẫn giữ nguyên). |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule; được dùng glob, ví dụ `src/<module>/auth/**`. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| `api_contract` | `openapi.json` | Sửa (đã hoàn tất ở Stage 2) | Bổ sung `POST /admin/catalog/sync` (T5) và 13 op thiếu (T7). |
| `backend` | `src/drugtime/modules/catalog/fetchers.py` | Sửa | Đổi `page_size: int = 500` và đọc `total = result.get("totalCount")`. |
| `backend` | `src/drugtime/modules/catalog/adapters/inbound/schemas.py` | Sửa | Thêm `CatalogSyncTriggerRequest` và `CatalogSyncTriggerResponse`. |
| `backend` | `src/drugtime/modules/catalog/application/trigger_sync.py` | Thêm | Use case kiểm tra `is_running` (409) và gọi `enqueue_sync` (503 nếu broker lỗi). |
| `backend` | `src/drugtime/modules/catalog/adapters/inbound/http.py` | Sửa | Thêm `POST /admin/catalog/sync`; gắn `operation_id` + `responses` cho 5 route `/admin/medications*`; bỏ TODO cũ. |
| `backend` | `src/drugtime/modules/health/adapters/inbound/http.py` | Sửa | Gắn `operation_id` + `HealthLiveResponse` / `HealthReadyResponse` cho `/health/live`, `/health/ready`. |
| `backend` | `tests/unit/test_catalog_fetchers.py` | Thêm | Unit test phân trang `fetch_dav_drugbank_pages` (`page_size=500`, `totalCount`). |
| `backend` | `tests/unit/test_admin_catalog_sync.py` | Thêm | Unit test `trigger_catalog_sync` và `POST /admin/catalog/sync` (202/401/403/409/422/503). |
| `backend` | `tests/unit/test_contract_openapi_parity.py` | Thêm | Unit test đối chiếu 100% operations và metadata 14 endpoint T5+T7 với `api_contract/openapi.json`. |
| `backend` | `tests/integration/test_catalog_sync_trigger_api.py` | Thêm (giai đoạn `test`) | Integration test `POST /admin/catalog/sync` với bảng `catalog_sync_runs` và phân quyền Admin thật. |
| `frontend` | `admin/lib/api/admin-route.ts` | Sửa | Hỗ trợ tham số tùy chọn `successStatus` (để trả `202` cho `POST /api/session/catalog-sync`). |
| `frontend` | `admin/lib/api/catalog-sync-client.ts` | Thêm | Helper client `triggerCatalogSync`, `fetchLatestSyncRunClient`, `formatTopbarSyncStatus`, `syncTime` (không import `next/headers`). |
| `frontend` | `admin/lib/api/catalog-sync.ts` | Sửa | Dùng chung types/hàm thuần từ `catalog-sync-client.ts` (re-export cho server components). |
| `frontend` | `admin/app/api/session/catalog-sync/route.ts` | Thêm | Proxy route `GET` (`/admin/catalog/sync-runs`) và `POST` (`/admin/catalog/sync` → `202`). |
| `frontend` | `admin/app/dashboard/layout.tsx` | Sửa | Fetch lần sync mới nhất trên server (khi có cookie phiên) và truyền xuống `<Topbar />`. |
| `frontend` | `admin/components/layout/Topbar.tsx` | Sửa | Hiển thị trạng thái sync thật, thông báo thật, nút kích hoạt đồng bộ thủ công + toast. |
| `frontend` | `admin/app/globals.css` | Sửa | Style nút đồng bộ trên `.admin-topbar__sync` và các trạng thái chấm/nút đạt `audit:ui`. |
| `frontend` | `admin/scripts/admin-api.test.mjs` | Sửa | Unit test cho `formatTopbarSyncStatus`, `triggerCatalogSync`, `fetchLatestSyncRunClient`. |
| `frontend` | `mobile/lib/features/consent/presentation/screens/privacy_settings_screen.dart` | Sửa | Ẩn section `"Bảo mật đăng nhập"` và 2 dòng giả trong `"Quyền riêng tư dữ liệu"`. |
| `frontend` | `mobile/lib/features/auth/presentation/screens/login_mobile_screen.dart` | Sửa | Ẩn `LoginSegmentedPicker` & `PhoneInputField`, mặc định `LoginMethod.email`. |
| `frontend` | `mobile/lib/features/family_link/presentation/screens/share_invite_link_screen.dart` | Sửa | Ẩn 3 nút giả `Zalo`, `SMS`, `Email`. |
| `frontend` | `mobile/lib/features/profile/presentation/screens/notification_preferences_screen.dart` | Sửa | Ẩn section `"Thông báo khác"` (2 mục `unavailable`). |
| `frontend` | `mobile/lib/features/profile/presentation/screens/profile_settings_screen.dart` | Sửa | Ẩn 3 mục `unavailable` & section `"Chung"`, hiển thị phiên bản `1.0.0`. |
| `frontend` | `mobile/test/features/auth/login_screen_test.dart` | Sửa | Cập nhật widget test `LoginMobileScreen` không còn tab SĐT. |
| `frontend` | `mobile/test/features/consent/privacy_settings_screen_test.dart` | Sửa | Bổ sung assert ẩn các mục giả trên `PrivacySettingsScreen`. |
| `frontend` | `mobile/test/features/family_link/share_invite_link_screen_test.dart` | Sửa | Bổ sung assert ẩn `Zalo`/`SMS`/`Email` trên `ShareInviteLinkScreen`. |
| `frontend` | `mobile/test/features/profile/notification_preferences_screen_test.dart` | Sửa | Cập nhật `TC-606-24` assert ẩn section `"Thông báo khác"`. |
| `frontend` | `mobile/test/features/profile/profile_settings_screen_test.dart` | Thêm | Widget test `ProfileSettingsScreen` (ẩn placeholder, giữ tính năng thật, hiện `1.0.0`). |

## 4. Checklist

- [ ] P0 [`backend`, `frontend`] Chuẩn bị nhánh `feat/adhoc-20261203-sync-contract-ui` từ `origin/main` ở `backend` và `frontend` theo `wf-git` — file: (thao tác nhánh git) — AC: tiền điều kiện — xong khi: `git branch --show-current` ở superproject, `api_contract`, `backend`, `frontend` đều là `feat/adhoc-20261203-sync-contract-ui`.
- [ ] P1 [`backend`] Khôi phục `page_size: int = 500` và `total = result.get("totalCount")` trong `fetch_dav_drugbank_pages` + thêm unit test — file: `src/drugtime/modules/catalog/fetchers.py`, `tests/unit/test_catalog_fetchers.py` — AC: AC1 — xong khi: `pytest tests/unit/test_catalog_fetchers.py` pass, kiểm chứng gọi đủ trang khi `totalCount=1200`.
- [ ] P2 [`backend`] Thêm schema & use case `trigger_catalog_sync` + route `POST /admin/catalog/sync` (`202`, `401/403`, `409`, `422`, `503`) + unit test — file: `src/drugtime/modules/catalog/adapters/inbound/schemas.py`, `src/drugtime/modules/catalog/application/trigger_sync.py`, `src/drugtime/modules/catalog/adapters/inbound/http.py`, `tests/unit/test_admin_catalog_sync.py` — AC: AC2, AC3 — xong khi: `pytest tests/unit/test_admin_catalog_sync.py` pass mọi status code.
- [ ] P3 [`backend`] Gắn `operation_id` và `responses` `401/403/404` cho 5 route `/admin/medications*` trong catalog router — file: `src/drugtime/modules/catalog/adapters/inbound/http.py` — AC: AC6 — xong khi: `pytest tests/unit/test_catalog_crud.py` pass và `operationId`/`responses` khớp `api_contract/openapi.json`.
- [ ] P4 [`backend`] Gắn `operation_id` và `HealthLiveResponse` / `HealthReadyResponse` cho `/health/live`, `/health/ready` — file: `src/drugtime/modules/health/adapters/inbound/http.py` — AC: AC6 — xong khi: `pytest tests/unit/test_app.py` pass và `/health/*` khớp `api_contract/openapi.json`.
- [ ] P5 [`backend`] Viết và chạy `test_contract_openapi_parity.py` + kiểm kiến trúc & lint backend — file: `tests/unit/test_contract_openapi_parity.py` — AC: AC6 — xong khi: 100% operations giữa `create_app().openapi()` và `api_contract/openapi.json` khớp nhau, `pytest tests/unit/test_contract_openapi_parity.py tests/architecture` và `ruff check .` pass (cùng toàn bộ `tests/unit` trừ 2 case có sẵn từ `main` ghi ở §10 nếu chưa sửa).
- [ ] P6 [`frontend`] Cập nhật `adminRoute` (hỗ trợ `successStatus`) và thêm route proxy `/api/session/catalog-sync` (`GET` & `POST` → `202`) — file: `admin/lib/api/admin-route.ts`, `admin/app/api/session/catalog-sync/route.ts` — AC: AC4, AC5 — xong khi: route compile hợp lệ, kiểm CSRF origin + `no-store`.
- [ ] P7 [`frontend`] Tạo `catalog-sync-client.ts`, cập nhật `catalog-sync.ts` và thêm unit test Node cho `formatTopbarSyncStatus` / `triggerCatalogSync` / `fetchLatestSyncRunClient` — file: `admin/lib/api/catalog-sync-client.ts`, `admin/lib/api/catalog-sync.ts`, `admin/scripts/admin-api.test.mjs` — AC: AC4, AC5 — xong khi: `cd frontend/admin && npm test` pass.
- [ ] P8 [`frontend`] Nối `DashboardLayout` với `fetchSyncRuns({ limit: "1", offset: "0" })`, cập nhật `Topbar.tsx` + `globals.css` (hiển thị sync thật, bỏ text cứng, thêm nút kích hoạt đồng bộ + toast) — file: `admin/app/dashboard/layout.tsx`, `admin/components/layout/Topbar.tsx`, `admin/app/globals.css` — AC: AC4, AC5 — xong khi: `cd frontend/admin && npm run lint && npm run audit:ui && npm test` đều pass.
- [ ] P9 [`frontend`] Ẩn 4 dòng `"Bảo mật đăng nhập"` và 2 dòng giả trong `"Quyền riêng tư dữ liệu"` trên `PrivacySettingsScreen` + bổ sung widget test — file: `mobile/lib/features/consent/presentation/screens/privacy_settings_screen.dart`, `mobile/test/features/consent/privacy_settings_screen_test.dart` — AC: AC8 — xong khi: `flutter test test/features/consent/privacy_settings_screen_test.dart` pass.
- [ ] P10 [`frontend`] Ẩn `LoginSegmentedPicker` & `PhoneInputField` trên `LoginMobileScreen`, mặc định `LoginMethod.email` + cập nhật widget test — file: `mobile/lib/features/auth/presentation/screens/login_mobile_screen.dart`, `mobile/test/features/auth/login_screen_test.dart` — AC: AC7 — xong khi: `flutter test test/features/auth/` pass.
- [ ] P11 [`frontend`] Ẩn 3 nút giả `Zalo`, `SMS`, `Email` trên `ShareInviteLinkScreen` + bổ sung widget test — file: `mobile/lib/features/family_link/presentation/screens/share_invite_link_screen.dart`, `mobile/test/features/family_link/share_invite_link_screen_test.dart` — AC: AC8 — xong khi: `flutter test test/features/family_link/share_invite_link_screen_test.dart` pass.
- [ ] P12 [`frontend`] Ẩn section `"Thông báo khác"` (`NotificationPreferencesScreen`) và ẩn 3 mục `unavailable` + hiển thị `1.0.0` (`ProfileSettingsScreen`) + cập nhật/thêm widget test — file: `mobile/lib/features/profile/presentation/screens/notification_preferences_screen.dart`, `mobile/lib/features/profile/presentation/screens/profile_settings_screen.dart`, `mobile/test/features/profile/notification_preferences_screen_test.dart`, `mobile/test/features/profile/profile_settings_screen_test.dart` — AC: AC9 — xong khi: `flutter test test/features/profile/` và toàn bộ `flutter test` + `flutter analyze` pass.
- [ ] P13 [`backend`] (Giai đoạn `test`) Viết và chạy integration test `POST /admin/catalog/sync` với PostgreSQL thật + chạy lại bộ test tích hợp liên quan — file: `tests/integration/test_catalog_sync_trigger_api.py` — AC: AC2, AC3 — xong khi: `pytest tests/integration/test_catalog_sync_trigger_api.py tests/integration/test_catalog_sync_history.py` pass.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `test_fetch_dav_drugbank_pages_uses_500_page_size_and_paginates_by_total_count`, `test_fetch_dav_drugbank_pages_stops_on_empty_items`, `test_fetch_dav_drugbank_pages_rejects_invalid_page_size_or_payload` (`tests/unit/test_catalog_fetchers.py`) | AC1 | `backend` |
| `test_trigger_sync_requires_admin_401_403`, `test_trigger_sync_enqueues_with_default_source_202`, `test_trigger_sync_returns_409_when_already_running`, `test_trigger_sync_rejects_unsupported_source_or_extra_fields_422`, `test_trigger_sync_returns_503_when_queue_unavailable` (`tests/unit/test_admin_catalog_sync.py`) | AC2, AC3 | `backend` |
| `test_openapi_operations_match_contract_100_percent`, `test_t5_and_t7_operations_match_contract_metadata_and_shapes` (`tests/unit/test_contract_openapi_parity.py`) | AC6 | `backend` |
| Toàn bộ `tests/unit/test_contract_*.py`, `tests/unit/test_catalog_*.py`, `tests/architecture` | AC1–AC3, AC6 | `backend` |
| `formatTopbarSyncStatus` (thanh_cong / dang_chay / that_bai / null / unavailable, `Asia/Ho_Chi_Minh`), `triggerCatalogSync` (202 / 409 / 503), `fetchLatestSyncRunClient` (`admin/scripts/admin-api.test.mjs`) | AC4, AC5 | `frontend` |
| `login_screen_test.dart`: mặc định Email, không có `LoginSegmentedPicker` / `PhoneInputField`, gửi Email OTP & điều khoản giữ nguyên | AC7 | `frontend` |
| `privacy_settings_screen_test.dart`: không có `"Bảo mật đăng nhập"` & 2 dòng giả, giữ `"Ai có thể xem hồ sơ của tôi"` & consent toggles & link pháp lý | AC8 | `frontend` |
| `share_invite_link_screen_test.dart`: không có `Zalo`/`SMS`/`Email` & `'Chưa khả dụng'`, giữ `"Sao chép link"` & `"Chia sẻ"` | AC8 | `frontend` |
| `notification_preferences_screen_test.dart` (`TC-606-24`): không có `"Thông báo khác"`, `"Nhắc lịch tái khám"`, `"Cập nhật ứng dụng"`, giữ nhắc thuốc/cảnh báo/giám sát | AC9 | `frontend` |
| `profile_settings_screen_test.dart`: không có `"Chế độ tối"`, `"Ngôn ngữ"`, `"Đơn vị đo"`, hiện `"1.0.0"`, giữ `"Chế độ đơn giản"`, `"Khóa ứng dụng"`, pháp lý, đăng xuất, xóa tài khoản | AC9 | `frontend` |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| `test_admin_triggers_catalog_sync_202`, `test_trigger_returns_409_when_run_is_dang_chay`, `test_non_admin_and_revoked_admin_receive_403` (`backend/tests/integration/test_catalog_sync_trigger_api.py`) | AC2, AC3 + kịch bản rút quyền có hiệu lực ngay ở request kế tiếp | Chạy với Supabase Postgres local; monkeypatch `enqueue_sync` (không đòi Celery worker chạy nền thật). |
| Chạy lại `backend/tests/integration/test_catalog_sync_history.py` | AC4 | Xác minh `GET /admin/catalog/sync-runs` vẫn pass cùng nhánh thay đổi. |

## 6. Migration

Không có — Task dùng nguyên bảng `catalog_sync_runs` và `medications` hiện hành.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| superproject (`.`) | `feat/adhoc-20261203-sync-contract-ui` (đã tạo) |
| `api_contract` | `feat/adhoc-20261203-sync-contract-ui` (đã tạo từ `origin/main` ở Stage 2) |
| `backend` | `feat/adhoc-20261203-sync-contract-ui` (tạo từ `origin/main` trước khi P1) |
| `frontend` | `feat/adhoc-20261203-sync-contract-ui` (tạo từ `origin/main` trước khi P6) |

## 8. Rủi ro

- **Import server-only vào Client Component (`frontend/admin`)**: Nếu `Topbar.tsx` (`"use client"`) import `catalog-sync.ts` (đang dùng `next/headers`), `next build` / runtime sẽ lỗi biên dịch client bundle. → *Giảm thiểu*: tách `catalog-sync-client.ts` không chứa import `next/headers` và kiểm bằng `npm run lint` + `npm run build` (hoặc kiểm tra import trong `admin-api.test.mjs`).
- **Tăng số trang fetch DAV thực tế (`fetchers.py`)**: Chuyển `page_size` từ `10` sang `500` và dùng `totalCount` sẽ tải toàn bộ danh mục thật (có thể hàng nghìn dòng) và kích hoạt `soft_delete_missing` với thuốc đã rút khỏi DAV. → *Giảm thiểu*: logic này vốn là thiết kế gốc bị comment lại để test; `run_sync` đã chỉ gọi `soft_delete_missing` khi `report.total == 0` và `normalized` khác rỗng.
- **Thay đổi widget tree trên `LoginMobileScreen` và `ProfileSettingsScreen` ảnh hưởng test khác**: Các test layout/flow khác trong `frontend/mobile/test/` có thể gián tiếp render các màn này. → *Giảm thiểu*: đã grep toàn repo `mobile/test/`, xác định đúng 5 file test liên quan; chạy toàn bộ `flutter test` và `flutter analyze` ở P12.
- **2 test có sẵn đang fail trong `test_contract_openapi_semantics.py`**: Như đã ghi ở `02-contract.md` §8, 2 test trên `/admin/drug-food-interactions` và `HealthProfileResponse` đang fail sẵn trên `origin/main` (ngoài phạm vi T5/T7/T8).

## 9. Câu hỏi mở

- **Q3 [không chặn]**: Ở `02-contract.md` §8 đã ghi nhận 2 test fail sẵn trên `origin/main` trong `backend/tests/unit/test_contract_openapi_semantics.py` (`test_interaction_contract_keeps_composition_versions_scale_and_q1` dòng 200 và `test_profile_condition_contract_keeps_self_only_no_store_and_error_semantics` dòng 245).
  - Giả định mặc định: **Giữ nguyên ngoài phạm vi task này** (không sửa contract/test của PR 4.06 và PR 3.08), và ở giai đoạn implement/test chỉ chạy và xác nhận pass toàn bộ test mới + phần contract test của T5/T7 (báo cáo rõ 2 case lỗi sẵn của `main` nếu chạy full `test_contract_openapi_semantics.py`). Nếu bạn muốn gộp sửa luôn ở task này thì cần reopen `contract` hoặc mở rộng bảng phạm vi.

## 10. Phát sinh

- Kiểm tra `python .agents/scripts/scope.py adhoc-20261203-sync-contract-ui --stage plan` (`evidence/plan-scope.log`, exit 1) ghi nhận 7 mục `[NGOÀI]` đều không phát sinh từ giai đoạn `plan`:
  - `api_contract/openapi.json`: thay đổi hợp lệ của Stage 2 (`contract`, đã được duyệt) đang chờ commit trong submodule `api_contract`.
  - 6 file có sẵn từ trước khi mở task (`Team1_DTU.zip`, 2 file trong `docs/Team1_DTU/...`, 3 file `.pyc` trong `tests/`): không thuộc task và không bị agent chỉnh sửa.
- Nhánh hiện tại của `backend` (`feat/4.06-unmock-food-interactions`) và `frontend` (`feat/adhoc-20261202-ui-flows-and-landing`) đều đã merge vào `origin/main` trước đó; ở P0 sẽ tạo nhánh `feat/adhoc-20261203-sync-contract-ui` từ `origin/main` của từng submodule theo `wf-git`.

## Bước tiếp theo

- Đang chờ: Người dùng xác nhận Q3 (nếu cần đổi mặc định) và duyệt giai đoạn `plan` bằng lệnh `python .agents/scripts/gate.py approve adhoc-20261203-sync-contract-ui plan`.
- Việc cần làm: Sau khi `plan` được duyệt, chuyển sang giai đoạn `implement` (`wf-implement`), bắt đầu từ P0 (tạo nhánh task ở `backend` và `frontend`) rồi lần lượt P1–P12.
- Cập nhật lần cuối: 2026-12-03 07:40, Antigravity
