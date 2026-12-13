---
task: adhoc-20261203-sync-contract-ui
title: Hoàn thiện Catalog Sync & Admin Topbar (T5), đồng bộ api_contract (T7) và ẩn placeholder Mobile UI (T8)
type: feature
stage: requirement
size: L
contract_change: yes
affected: [backend, api_contract, frontend]
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-03 07:19 +0700
content_hash: sha256:647ec29103a79fd5
---

# adhoc-20261203-sync-contract-ui · Hoàn thiện Catalog Sync & Admin Topbar (T5), đồng bộ api_contract (T7) và ẩn placeholder Mobile UI (T8)

## 1. Mục tiêu

Hoàn thiện đồng bộ ba nhóm hạng mục T5, T7, T8 trong một task thống nhất:
1. **T5 — Catalog Sync & Admin Web (`backend`, `api_contract`, `frontend/admin`)**: Khôi phục phân trang đầy đủ khi tải danh mục DAV trong `fetchers.py`, bổ sung endpoint `POST /admin/catalog/sync` cho phép Admin kích hoạt đồng bộ thủ công qua hàng đợi Celery, và nối `Topbar.tsx` với `fetchSyncRuns` thực tế kèm nút kích hoạt `POST /admin/catalog/sync`.
2. **T7 — Đồng bộ `api_contract/openapi.json` (`api_contract`, `backend`)**: Bổ sung 13 operation đã có trên backend nhưng còn thiếu trong `api_contract/openapi.json` (cùng `POST /admin/catalog/sync` mới của T5) để hợp đồng và backend khớp hoàn toàn.
3. **T8 — Dọn Mobile UI placeholders (`frontend/mobile`)**: Ẩn gọn các điều khiển/nút giả chưa có tính năng trên `privacy_settings_screen.dart`, `login_mobile_screen.dart` (tab Phone OTP), `share_invite_link_screen.dart` (3 nút Zalo/SMS/Email), và xử lý gọn các mục `unavailable` còn lại ở `notification_preferences_screen.dart` và `profile_settings_screen.dart`.

## 2. Phạm vi

### Trong phạm vi

- **T5 — Backend Catalog Sync (`backend`)**:
  - Sửa `backend/src/drugtime/modules/catalog/fetchers.py`: đổi mặc định `page_size: int = 500` (bỏ giá trị thử `10`) và đọc `total = result.get("totalCount")` (bỏ giá trị cứng `10`).
  - Thêm endpoint `POST /admin/catalog/sync` trong `backend/src/drugtime/modules/catalog/adapters/inbound/http.py` (chỉ Admin qua `AdminDep = Depends(identity.require_admin)`), gọi `job_queue.enqueue_sync(source, triggered_by="admin_thu_cong")`, chặn chạy trùng khi nguồn đang `dang_chay` (409) và kiểm tra nguồn hợp lệ.
  - Bổ sung unit tests cho `fetchers.py` (`page_size=500`, phân trang theo `totalCount`) và endpoint `POST /admin/catalog/sync`.
- **T5 — Admin Web Topbar (`frontend/admin`)**:
  - Nối `DashboardLayout` (`frontend/admin/app/dashboard/layout.tsx`) / `Topbar.tsx` với `fetchSyncRuns` để hiển thị trạng thái & thời điểm đồng bộ thực tế thay cho chuỗi cứng `"Sync: 2 phút trước"` và thông báo cứng `"142 bản ghi mới"`.
  - Thêm route proxy server-side trong `frontend/admin/app/api/session/` (dùng `adminRoute`, giữ token trong cookie `httpOnly`) và client helper trong `frontend/admin/lib/api/catalog-sync.ts` để nút trên `Topbar.tsx` kích hoạt `POST /admin/catalog/sync`, hiển thị loading/kết quả qua toast và làm mới trạng thái sync.
- **T7 — Đồng bộ hợp đồng OpenAPI (`api_contract` & `backend`)**:
  - Bổ sung 13 operation hiện có trong backend nhưng thiếu trong `api_contract/openapi.json`:
    1. `GET /admin/catalog/sync-runs`
    2. `GET /admin/deletion-requests`
    3. `GET /admin/medications`
    4. `POST /admin/medications`
    5. `GET /admin/medications/{med_id}`
    6. `PATCH /admin/medications/{med_id}`
    7. `DELETE /admin/medications/{med_id}`
    8. `GET /health/live`
    9. `GET /health/ready`
    10. `PUT /me/device-tokens`
    11. `DELETE /me/device-tokens`
    12. `GET /me/notification-preferences`
    13. `PUT /me/notification-preferences`
  - Đồng thời đưa `POST /admin/catalog/sync` (của T5) vào `api_contract/openapi.json` ở giai đoạn `contract` trước khi code backend/admin.
  - Chuẩn hóa `operationId` / `responses` / `security: bearerAuth` nếu backend đang thiếu metadata cho `/admin/medications*` so với chuẩn contract, và cập nhật/chạy bộ test đối chiếu contract (`tests/unit/test_contract_*.py`).
- **T8 — Mobile UI placeholders (`frontend/mobile`)**:
  - `privacy_settings_screen.dart`: Ẩn section `"Bảo mật đăng nhập"` (4 dòng giả, vì sinh trắc học đã cài thật tại `ProfileSettingsScreen`) và 2 dòng giả (`"Chia sẻ dữ liệu ẩn danh để cải thiện ứng dụng"`, `"Tải xuống dữ liệu của tôi"`) trong `"Quyền riêng tư dữ liệu"`; giữ nguyên `"Ai có thể xem hồ sơ của tôi"`, các công tắc consent thật và link điều khoản/chính sách.
  - `login_mobile_screen.dart`: Ẩn tab Phone OTP (`LoginSegmentedPicker` và `PhoneInputField`), mặc định đăng nhập bằng `LoginMethod.email`.
  - `share_invite_link_screen.dart`: Ẩn 3 nút giả (`Zalo`, `SMS`, `Email`), chỉ giữ nút `"Chia sẻ"` thật và `"Sao chép link"`.
  - `notification_preferences_screen.dart`: Ẩn section `"Thông báo khác"` gồm 2 mục `unavailable: true` (`Nhắc lịch tái khám`, `Cập nhật ứng dụng`) (hoặc giữ theo câu hỏi mở Q2).
  - `profile_settings_screen.dart`: Ẩn 3 mục `unavailable: true` (`Chế độ tối`, `Ngôn ngữ`, `Đơn vị đo` — cùng section `"Chung"` rỗng) và hiển thị phiên bản thật `1.0.0` cho `"Phiên bản ứng dụng"` (hoặc ẩn theo Q2); giữ nguyên `"Chế độ đơn giản"`, `"Khóa ứng dụng"`, pháp lý, đăng xuất, xóa tài khoản.
  - Cập nhật/bổ sung widget tests trong `frontend/mobile/test/` tương ứng các màn hình đã sửa.

### Ngoài phạm vi

- Không viết migration SQL mới; bảng `catalog_sync_runs` và `medications` đã có sẵn.
- Không triển khai nguồn đồng bộ thứ hai (`duoc_thu_qg`) trong worker; `POST /admin/catalog/sync` chỉ nhận/hỗ trợ `dav_drugbank`.
- Không triển khai tính năng thật cho Dark Mode, đa ngôn ngữ, đơn vị đo, nhắc tái khám, thông báo cập nhật app, Phone OTP hay chia sẻ trực tiếp Zalo/SMS/Email.
- Không chỉnh sửa dữ liệu hay file chưa commit đang có sẵn trong submodule `docs` (`Product-and-Sprint-backlog-DrugTime.xlsx`, `DrugTime_Architecture.docx`).

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `backend/src/drugtime/modules/catalog/fetchers.py` | Dòng 17 đang đặt `page_size: int = 10` (`# page_size: int = 500`) và dòng 48 đặt `total = 10` (`# total = result.get("totalCount")`). |
| `backend/src/drugtime/modules/catalog/adapters/inbound/http.py` | Dòng 31 có `# TODO: Admin: CRUD danh mục (xóa mềm), POST /admin/catalog/sync -> job_queue.enqueue_sync().`. Đã có `GET /admin/catalog/sync-runs` và 5 endpoint `/admin/medications*` (chưa khai báo `operation_id` và response 401/403). |
| `backend/src/drugtime/modules/catalog/adapters/outbound/job_queue.py`, `tasks.py`, `repository.py`, `api.py` | `enqueue_sync(source=None, *, triggered_by="admin_thu_cong")` trả `result.id` (str). `tasks.py` chỉ hỗ trợ `dav_drugbank`. `CatalogSyncRepository.is_running(uow, source)` kiểm tra xem có job `dang_chay` không. |
| `frontend/admin/components/layout/Topbar.tsx`, `app/dashboard/layout.tsx`, `lib/api/catalog-sync.ts`, `lib/api/admin-route.ts` | `DashboardLayout` là Server Component bọc `<Topbar />`. `Topbar.tsx` đang hardcode `syncLabel = "Sync: 2 phút trước"`, `notificationCount = 1`, toast `"142 bản ghi mới"`. `lib/api/catalog-sync.ts` đã có `fetchSyncRuns` nhưng gọi `apiFetchWithSession` (chỉ chạy server); client component gọi backend qua proxy `/api/session/*` dùng `adminRoute`. |
| So sánh OpenAPI `create_app().openapi()` vs `api_contract/openapi.json` | Backend hiện có 99 operations, `api_contract/openapi.json` có 86 operations (khớp 86/86 trên nhánh hiện tại). Thiếu đúng 13 ops: `GET /admin/catalog/sync-runs`, `GET /admin/deletion-requests`, `GET/POST/GET/PATCH/DELETE /admin/medications*` (5 ops), `GET /health/live`, `GET /health/ready`, `PUT/DELETE /me/device-tokens`, `GET/PUT /me/notification-preferences`. `backend/tests/unit/test_contract_device_tokens.py` đang kiểm `/me/device-tokens` trong contract. |
| `frontend/mobile/lib/features/profile/presentation/screens/notification_preferences_screen.dart` & `profile_settings_screen.dart` | `notification_preferences_screen.dart` chỉ còn 2 dòng cuối (`Nhắc lịch tái khám`, `Cập nhật ứng dụng`) là `unavailable: true`. `profile_settings_screen.dart` đã có `_SimpleModeRow` và `_AppLockRow`, chỉ còn 4 dòng `unavailable: true` (`Chế độ tối`, `Ngôn ngữ`, `Đơn vị đo`, `Phiên bản ứng dụng`). `pubspec.yaml` có `version: 1.0.0+1`. |
| `frontend/mobile/lib/features/consent/presentation/screens/privacy_settings_screen.dart` | Có 4 dòng giả ở `"Bảo mật đăng nhập"` và 2 dòng giả ở `"Quyền riêng tư dữ liệu"`, trong khi `"Ai có thể xem hồ sơ của tôi"`, consent toggles và link pháp lý là thật. |
| `frontend/mobile/lib/features/auth/presentation/screens/login_mobile_screen.dart` & `test/features/auth/login_screen_test.dart` | Đang mặc định `_method = LoginMethod.phone` và render `LoginSegmentedPicker` + `PhoneInputField` dù nút `"Nhận mã OTP"` luôn disable khi chọn SĐT. `login_screen_test.dart` có test cho tab SĐT (`AC11`, `AC13`). |
| `frontend/mobile/lib/features/family_link/presentation/screens/share_invite_link_screen.dart` & `test/features/family_link/share_invite_link_screen_test.dart` | Đang render 3 nút disabled `Zalo`, `SMS`, `Email` với chữ `'Chưa khả dụng'` cạnh nút thật `'Chia sẻ'` (`Key('invite-share')`). |
| Tình trạng Git các repo | Superproject đang ở nhánh đã merge `feat/adhoc-20261202-ui-flows-and-landing`; `backend` và `api_contract` đang ở `feat/4.06-unmock-food-interactions`. Khi sang giai đoạn `contract`/`implement`, cần theo `wf-git` tạo nhánh mới `feat/adhoc-20261203-sync-contract-ui` từ `main` (`origin/main`) ở superproject và từng submodule chạm tới. |

## 4. Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`):

- **QD-36 (Mục 3 — Danh mục thuốc, ✅)**: "Giữ ID nội bộ và snapshot thuốc gắn với lịch sử. Thuốc mất/đổi ở nguồn → đánh dấu ngừng chọn mới hoặc tạo phiên bản; đồng bộ danh mục cách ly từng dòng lỗi, tiếp tục các dòng độc lập hợp lệ, có báo cáo đối soát." → Áp vào **T5**: `fetchers.py` phải lấy trọn bộ trang từ DAV theo `totalCount` (`page_size=500`) để `soft_delete_missing` không đánh dấu nhầm thuốc chỉ vì phân trang bị cắt ở 10 bản ghi; `POST /admin/catalog/sync` đưa job vào pipeline `run_sync` sẵn có với `triggered_by="admin_thu_cong"`. → Truy vết tới **AC1, AC2, AC3**.
- **QD-44 (Mục 1 — Tài khoản, ✅)**: "Giai đoạn 1 dùng email + mật khẩu/OTP... Hoãn đăng nhập bằng số điện thoại/OAuth." → Áp vào **T8**: ẩn tab Phone OTP trên `LoginMobileScreen`, mặc định dùng Email OTP. → Truy vết tới **AC9**.
- **QD-31 / QD-28 (Mục 9 — Consent, ✅)**: Công tắc consent từng mục đích là luồng thật, rút có hiệu lực ngay. → Áp vào **T8**: khi ẩn các dòng giả trên `PrivacySettingsScreen`, giữ nguyên toàn bộ các thẻ consent thật, cảnh báo rút đồng ý, `"Ai có thể xem hồ sơ của tôi"` và link pháp lý. → Truy vết tới **AC8**.

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `api_contract` | Có | Thêm `POST /admin/catalog/sync` (T5) và bổ sung 13 operation còn thiếu vào `api_contract/openapi.json` (T7). |
| `backend` | Có | Sửa `fetchers.py`, thêm `POST /admin/catalog/sync`, chuẩn hóa metadata endpoint `/admin/medications*` (nếu cần khớp contract) và bổ sung/chạy unit tests (`test_contract_*.py`, catalog tests). |
| `frontend` | Có | Sửa `frontend/admin` (`Topbar.tsx`, `layout.tsx`, `lib/api/catalog-sync.ts`, route handler `/api/session/catalog-sync`) cho T5; sửa 5 màn hình + widget tests trong `frontend/mobile` cho T8. |
| `docs` | Không | Không sửa tài liệu capstone trong task này (giữ nguyên các sửa đổi chưa commit hiện có của user). |
| `tests` | Không | Không thay đổi E2E suite trong `tests/`. |

## 6. Thay đổi API contract

- `contract_change`: yes
- Lý do: T5 bổ sung endpoint mới `POST /admin/catalog/sync` cho Admin Web gọi; T7 bổ sung 13 endpoint backend đã tồn tại nhưng chưa có trong `api_contract/openapi.json`.
- Endpoint liên quan:
  - **Thêm mới (T5)**: `POST /admin/catalog/sync` (`triggerCatalogSync`).
  - **Bổ sung cho khớp Backend (T7)**: `GET /admin/catalog/sync-runs`, `GET /admin/deletion-requests`, `GET /admin/medications`, `POST /admin/medications`, `GET /admin/medications/{med_id}`, `PATCH /admin/medications/{med_id}`, `DELETE /admin/medications/{med_id}`, `GET /health/live`, `GET /health/ready`, `PUT /me/device-tokens`, `DELETE /me/device-tokens`, `GET /me/notification-preferences`, `PUT /me/notification-preferences`.
  - **Chỉ dùng (T5 Admin Web)**: `GET /admin/catalog/sync-runs`.

## 7. Vùng rủi ro và bất biến bị chạm

- **Ranh giới module & bất biến Admin Web**: Admin Web chỉ gọi Backend qua server route / cookie `httpOnly`, không đọc trực tiếp Supabase hay để lộ `DRUGTIME_API_BASE_URL` / JWT xuống browser.
- **Vùng Dữ liệu sức khỏe / Phân quyền**: Không thêm endpoint dữ liệu bệnh nhân mới, nhưng các endpoint Admin (`/admin/catalog/sync`, `/admin/catalog/sync-runs`, `/admin/medications*`, `/admin/deletion-requests`) phải yêu cầu quyền `require_admin` (`401`/`403`) và giữ `bearerAuth` trong contract.
- **Bất biến múi giờ (`Asia/Ho_Chi_Minh`)**: Hiển thị thời điểm sync trên `Topbar.tsx` dùng cùng chuẩn múi giờ `Asia/Ho_Chi_Minh` như `syncTime` trong `catalog-sync.ts`.

## 8. Tiêu chí chấp nhận

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | **Given** DAV API trả `totalCount = 1200` qua nhiều trang, **When** gọi `fetch_dav_drugbank_pages()` với tham số mặc định, **Then** hàm dùng `maxResultCount = 500` và lặp qua đủ các trang cho tới khi `skip >= totalCount` (không dừng sớm ở 10). | unit |
| AC2 | **Given** Admin đã đăng nhập hợp lệ và chưa có sync `dang_chay` cho `dav_drugbank`, **When** gọi `POST /admin/catalog/sync`, **Then** trả `202` (kèm `job_id`, `source`, `status`), gọi `enqueue_sync("dav_drugbank", triggered_by="admin_thu_cong")`; nếu gọi với user thường hoặc không có token thì trả `403` / `401`. | unit |
| AC3 | **Given** đang có một lần chạy `dav_drugbank` ở trạng thái `dang_chay`, **When** gọi `POST /admin/catalog/sync`, **Then** trả `409 Conflict` (`sync_already_running`) và không enqueue job trùng. | unit |
| AC4 | **Given** Admin Web render `DashboardLayout` / `Topbar`, **When** `fetchSyncRuns` trả về lần chạy mới nhất (hoặc danh sách rỗng / lỗi), **Then** `Topbar` hiển thị trạng thái & thời điểm sync thực tế (không còn text cứng `"Sync: 2 phút trước"` hay `"142 bản ghi mới"`). | unit / lint |
| AC5 | **Given** Admin bấm nút kích hoạt đồng bộ trên `Topbar`, **When** gọi proxy `/api/session/catalog-sync` -> `POST /admin/catalog/sync`, **Then** nút hiển thị trạng thái đang gửi, xử lý kết quả thành công (`202`), xung đột (`409`) hoặc lỗi mạng/phân quyền (`401`/`403`/`503`) bằng toast rõ ràng và cập nhật lại nhãn sync. | unit / lint |
| AC6 | **Given** `api_contract/openapi.json` đã cập nhật cho T5 + T7, **When** đối chiếu toàn bộ operations giữa `create_app().openapi()` và `api_contract/openapi.json`, **Then** 100% operations khớp nhau (không còn op thiếu ở cả 2 phía) và toàn bộ `tests/unit/test_contract_*.py` đều pass (gồm `test_contract_openapi_semantics.py` và `test_contract_device_tokens.py`). | unit |
| AC7 | **Given** người dùng mở `LoginMobileScreen`, **When** màn hình hiển thị, **Then** không hiển thị `LoginSegmentedPicker` hay ô nhập SĐT (`PhoneInputField`), màn hình vào thẳng form nhập Email và bấm `"Nhận mã OTP"` hoạt động bình thường. | unit (widget) |
| AC8 | **Given** người dùng mở `PrivacySettingsScreen` hoặc `ShareInviteLinkScreen`, **When** màn hình hiển thị, **Then** không còn section `"Bảo mật đăng nhập"` / các dòng giả `"Chưa khả dụng"` trên `PrivacySettingsScreen`, và không còn 3 nút giả `Zalo`/`SMS`/`Email` trên `ShareInviteLinkScreen`; toàn bộ tính năng thật (consent toggles, `"Ai có thể xem hồ sơ của tôi"`, link pháp lý, `"Sao chép link"`, `"Chia sẻ"`) hoạt động bình thường. | unit (widget) |
| AC9 | **Given** người dùng mở `NotificationPreferencesScreen` hoặc `ProfileSettingsScreen`, **When** màn hình hiển thị, **Then** không còn hiển thị các dòng giả/placeholder `'Chưa khả dụng'` (theo phương án đã chốt ở Q2), trong khi các cài đặt thật (nhắc uống thuốc, âm thanh, cảnh báo, báo người giám sát, Chế độ đơn giản, Khóa ứng dụng, điều khoản, đăng xuất, xóa tài khoản) hoạt động nguyên vẹn. | unit (widget) |

## 9. Câu hỏi mở

Q1 [chặn] Contract & hành vi của `POST /admin/catalog/sync` (T5):
- Ảnh hưởng: Quyết định spec trong `api_contract/openapi.json`, schema backend và cách `Topbar.tsx` xử lý phản hồi.
- Lựa chọn:
  - A: `POST /admin/catalog/sync` nhận body tùy chọn `{"source": "dav_drugbank"}` (mặc định `"dav_drugbank"`, `extra="forbid"`), kiểm tra `is_running` trả `409` nếu đang chạy, trả `202 Accepted` với `{"job_id": "<str>", "source": "dav_drugbank", "status": "queued"}` (kèm `401`, `403`, `422`, `503` nếu Redis/Celery lỗi).
  - B: Không cần body (mặc định luôn `dav_drugbank`), không kiểm `is_running` ở HTTP layer (luôn trả `202` và để worker bỏ qua nếu trùng).
- Giả định mặc định: **Lựa chọn A** (tránh enqueue thừa khi đã có job `dang_chay` và khớp phản hồi rõ ràng cho Admin Web).

Q2 [không chặn] Xử lý 2 mục `unavailable: true` ở `notification_preferences_screen.dart` (`Nhắc lịch tái khám`, `Cập nhật ứng dụng`) và 4 mục ở `profile_settings_screen.dart` (`Chế độ tối`, `Ngôn ngữ`, `Đơn vị đo`, `Phiên bản ứng dụng`) trong T8:
- Ảnh hưởng: Giao diện và widget tests của `NotificationPreferencesScreen` và `ProfileSettingsScreen`.
- Lựa chọn:
  - A: Ẩn luôn section `"Thông báo khác"` (2 mục `unavailable`) ở `NotificationPreferencesScreen` và ẩn 3 mục `unavailable` (`Chế độ tối`, `Ngôn ngữ`, `Đơn vị đo` + section `"Chung"`) ở `ProfileSettingsScreen`, đồng thời cho `"Phiên bản ứng dụng"` hiển thị phiên bản thật `1.0.0` (không còn `'Chưa khả dụng'`).
  - B: Giữ nguyên 2 mục cuối ở `NotificationPreferencesScreen` và 4 mục ở `ProfileSettingsScreen` ở trạng thái `unavailable: true` như hiện tại, chỉ ẩn 3 màn hình kia (`privacy_settings`, `login_mobile`, `share_invite_link`).
- Giả định mặc định: **Lựa chọn A** (loại bỏ triệt để nhãn `'Chưa khả dụng'` trên các màn hình cài đặt, trừ trường hợp đặc thù như iOS sound notice ở màn con).

## 10. Giả định

- Submodule `backend`, `api_contract`, `frontend` và superproject sẽ được tạo nhánh task `feat/adhoc-20261203-sync-contract-ui` từ `origin/main` của từng repo ở giai đoạn `contract` / `implement` theo đúng `wf-git`.
- Không cần test tích hợp chạy Redis/Celery thật cho `POST /admin/catalog/sync` ở bước này nếu chưa có hạ tầng worker chạy nền; kiểm chứng enqueue thông qua mock/fake `enqueue_sync` trong unit test (cần xác nhận lại ở giai đoạn plan/test).

## 11. Phát sinh

- Các file có sẵn chưa commit/untracked trong workspace trước khi bắt đầu task (`Team1_DTU.zip`, `docs/Team1_DTU/01_Proposal_&_Planning/Product-and-Sprint-backlog-DrugTime.xlsx`, `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx`, `tests/__pycache__/*`) được `scope.py` báo `[NGOÀI]`; không thuộc phạm vi task và không bị agent chỉnh sửa.

## 12. Size

- `size`: L
- Lý do: Chạm 3 submodule (`api_contract`, `backend`, `frontend` cả Admin Web lẫn Mobile) và có thay đổi API contract (`contract_change: yes`).

## Bước tiếp theo

- Đang chờ: Người dùng trả lời Q1 (và xác nhận Q2) rồi duyệt giai đoạn `requirement` bằng lệnh `python .agents/scripts/gate.py approve adhoc-20261203-sync-contract-ui requirement`.
- Việc cần làm: Sau khi `requirement` được duyệt, chuyển sang giai đoạn `contract` (`wf-contract`) để cập nhật `api_contract/openapi.json` cho cả T5 và T7 trước khi lập plan và implement.
- Cập nhật lần cuối: 2026-12-03 07:07, Antigravity
