---
task: adhoc-20261130-client-data-cache
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-11-30 20:12 +0700
content_hash: sha256:20936e5ba09bf98d
inputs:
  01-requirement.md: sha256:acdd69fd526e2482
---

# adhoc-20261130-client-data-cache · Plan

## 1. Giải pháp

Không thêm lớp cache chung. Mỗi controller đang giữ dữ liệu trong RAM sẽ thôi xóa dữ liệu khi tải lại. Màn hình chỉ hiện trạng thái đang tải khi chưa có dữ liệu. Request khi vào tab vẫn giữ nguyên (giả định Q1), nên PEP và `access_logs` không đổi.

| Controller | Hiện tại | Sau khi sửa |
|---|---|---|
| `ProfileController` | `load()` giữ `profile`; Trang chủ coi `profile.loading` là chưa có dữ liệu và ẩn tên khi `error != null` | Không đổi `load()`. Thêm getter `stale` (= `error != null && !denied && profile != null`). Trang chủ chỉ hiện placeholder khi `loading && profile == null`; vẫn hiện tên khi `stale` |
| `HomeScheduleController` | `load()` đặt `day = null`, `streak = null` trước khi gọi API; lỗi gì cũng chỉ `failed = true` | `load()` giữ `day`/`streak` tới khi có kết quả. Lỗi 401/403 (`ApiException`) hoặc `HistoryFailure.removesAccess` thì xóa `day`/`streak`. Lỗi khác giữ dữ liệu, `failed = true`, getter `stale` (= `failed && day != null`). `setAccess` vẫn xóa hết (đổi patient) |
| `AdherenceHistoryController` | `load()` gọi `_invalidateRead()` xóa `history` trước khi gọi API | Thêm `refresh()`: cùng kiểm tra và gọi API như `load()` nhưng giữ `history`/`_upcomingGroups`, không bật `loading`. Mất quyền thì `_invalidateRead()` + `error` như `load()`. Lỗi khác giữ dữ liệu, đặt `stale = true`. Thành công thì thay dữ liệu, `stale = false`. Không có `history` thì `refresh()` gọi `load()`. Đổi ngày/tháng/chế độ vẫn dùng `load()` |
| `MedicationController` | Tải một lần, không tải lại khi vào tab | Thêm `markStale()`; `refreshIfStale()` gọi `load()` khi cờ bật. `load()` vốn đã giữ danh sách cũ |
| Danh mục dị ứng/bệnh nền | `HealthSetupController` gọi `allergens()` và `conditions()` mỗi lần mở form | Lớp bọc mới `CachedHealthSetupRepository` (decorator của `HealthSetupRepository`), lưu kết quả trong RAM tối đa 24 giờ, có `clear()`. `read()`/`save*` gọi thẳng repo gốc |

**Luồng khi vào lại tab:** dữ liệu cũ hiện ngay, API được gọi ở nền.
- Thành công: thay dữ liệu.
- 401/403 hoặc rút consent: xóa ngay, giữ luồng revoke/clear hiện có trong `app.dart` (`_profiles.revoke()`, `_history.revoke()`, `setAccess`).
- Lỗi mạng/5xx: giữ dữ liệu cũ, hiện `StaleDataNotice` ("Chưa cập nhật được · kéo xuống để thử lại").

**Lịch nhắc khi rời tab:** hiện tại `deactivate()` xóa `history` khi rời tab và khi app ra nền.
- Bỏ việc xóa khi rời tab, nếu không thì không đạt AC2.
- Giữ việc xóa khi app `paused`/`hidden`. Bộ test `adherence_history_app_lifecycle_test.dart` (trigger `background`) đang khóa hành vi này, và nó khớp nguyên tắc "ra nền thì xóa khỏi RAM" trong `app.dart:486`.

**Tồn kho thuốc (AC10):** đánh dấu danh sách thuốc cũ ở hai chỗ:
- `app.dart` `_confirmHomeDose` khi `synced`;
- `DoseReminderScreen._confirmItem` sau khi xác nhận.

Ngoài ra đánh dấu khi app quay lại từ nền. "Thuốc của tôi" nhận `active` và gọi `refreshIfStale()` khi được chọn. Như vậy vẫn không gọi API mỗi lần vào tab (giả định Q1).

**Cách bị loại:**
1. Một `DataCache` chung theo key và TTL bọc mọi repository: phải đổi hết repository và thêm luồng vô hiệu cho từng key, nhiều code hơn mà không thêm AC nào được đáp ứng.
2. Bỏ request khi vào tab: vi phạm QD-33 (giả định Q1).

**Đối chiếu bất biến:**
- Bất biến 2 (PEP mỗi request): giữ, vì mọi lần vào tab vẫn gọi API.
- Bất biến 4: không giữ quyết định phân quyền nào; dữ liệu giữ lại bị xóa ngay khi gặp 403 hoặc khi consent đổi.
- Dữ liệu sức khỏe chỉ nằm trong RAM của controller sẵn có (AC8).

## 1a. Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md`, baseline `QD-2026-10-03-v1`, đọc lại §7.4, §9, §10, §11 ngày 2026-11-30.

| Mã (mục nguồn) | Quy tắc | TT | AC | Bước | Test |
|---|---|---|---|---|---|
| QD-29 (§9 phân quyền) | Kiểm quyền tại CSDL trước khi trả dữ liệu; thu hồi thì vô hiệu cache | ✅ | AC5, AC6 | P2, P3, P5, P7 | `home_schedule_controller_test`, `adherence_history_controller_test`, `profile_controller_test` (nhánh 403) |
| QD-33 (§9 audit) | Ghi audit cả truy cập của bệnh nhân | ✅ | AC1–AC3 | P4, P6, P8 | Test kiểm vẫn gọi API đúng một lần khi vào lại tab |
| QD-33 (§9 xem ngoại tuyến) | Sự kiện xem ngoại tuyến lưu cục bộ rồi gửi | ✅ | Ngoài phạm vi | — | Không phát sinh vì luôn gọi API |
| QD-41 (§11) | Cache theo tài khoản tối đa 24 giờ, vô hiệu khi dữ liệu/đồng ý đổi (mượn cho danh mục phía app, xem `01` §10) | ✅ | AC7, AC9 | P10, P11 | `cached_health_setup_repository_test` |
| QD-35 (§10) | Xóa tài khoản thì xóa cache | ✅ | AC7 | P11 | `client_cache_account_switch_test` |
| SY-13 (§7.4) | Mã hóa CSDL cục bộ | ⏳ | AC8 | P14 (rà code) | manual |

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `mobile/lib/features/profile/presentation/state/profile_controller.dart` | `load()` không xóa `profile`; `_fail` chỉ `clear()` khi `removesAccess`; đã có `denied` |
| `mobile/lib/features/home/presentation/home_screen.dart:78-160,218-232` | `loading = !_started \|\| profile.loading`; tên ẩn khi `profile.error != null`; skeleton khi `loading \|\| schedule?.loading == true` |
| `mobile/lib/features/profile/presentation/screens/profile_screen.dart`, `personal_profile_screen.dart:73`, `medical_profile_screen.dart:263`, `widgets/profile_notices.dart` | Các màn Hồ sơ đã kiểm `profile == null && loading`, không nháy; không cần sửa |
| `mobile/lib/features/home/presentation/home_schedule_controller.dart` | `load()` đặt `day = null`; `catch (_)` gộp mọi lỗi; `_request` chống kết quả trễ; `confirm()` chặn khi `loading`; `confirm` thành công thì gọi `load()` |
| `mobile/lib/features/adherence_history/presentation/state/adherence_history_controller.dart:126-250` | `load()` gọi `_invalidateRead()`; `_generation` chống kết quả trễ; xử lý `ApiException` 401/403 và `HistoryFailure.removesAccess`; `revoke()`/`allowFreshRead()` |
| `mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart:62-190,356` | Vào tab `_queueLoad()` → `load()`; rời tab và `paused`/`hidden` → `deactivate()` xóa dữ liệu; `RefreshIndicator(onRefresh: c.load)`; `if (c.loading \|\| c.error != null) HistoryLoadState` |
| `mobile/lib/features/adherence_history/data/repositories/remote_adherence_history_repository.dart:28-33` | Repository đổi `ApiException` thành `HistoryFailure` |
| `mobile/test/features/adherence_history/adherence_history_app_lifecycle_test.dart` | Khóa hành vi: logout/401/consent/403/background đều xóa frame đầu; tab ẩn không GET |
| `mobile/test/features/adherence_history/adherence_history_screen_test.dart:94` | Có test "refresh on tab return shows both newly saved future doses" |
| `mobile/lib/features/medication/presentation/state/medication_controller.dart:25-55` | `load()` giữ danh sách cũ; `clear()` khi đổi tài khoản |
| `mobile/lib/features/medication/presentation/screens/my_medications_screen.dart` | `const MyMedicationsScreen()` chưa có `active` |
| `mobile/lib/app/app_shell.dart:159-226` | Truyền `active` cho các tab trừ "Thuốc của tôi" |
| `mobile/lib/app/app.dart:483-500,563-630,890-910` | Resume: sync outbox; `_confirmHomeDose`; đổi tài khoản: `_medications.clear()`, `_consents.clear()`; rút consent: `_profiles.revoke()`, `_healthSetup.clear()`, `_history.revoke()` |
| `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart:126` | Chỗ xác nhận liều thứ hai (từ thông báo) |
| `mobile/lib/features/profile/data/repositories/remote_health_setup_repository.dart`, `domain/repositories/health_setup_repository.dart` | `abstract interface class HealthSetupRepository`; `allergens()`, `conditions()` (phân trang 100); tạo ở `main.dart:260` |
| `mobile/lib/features/profile/presentation/state/health_setup_controller.dart:108`, `health_setup_status_controller.dart:42` | Form tải catalog mỗi lần mở; status controller đã tự giữ catalog |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule; được dùng glob, ví dụ `src/<module>/auth/**`. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| frontend | `mobile/lib/shared/widgets/stale_data_notice.dart` | thêm | Dòng "Chưa cập nhật được · kéo xuống để thử lại" dùng chung (AC12) |
| frontend | `mobile/lib/features/profile/presentation/state/profile_controller.dart` | sửa | Getter `stale` |
| frontend | `mobile/lib/features/home/presentation/home_screen.dart` | sửa | Điều kiện placeholder/skeleton/tên; hiện `StaleDataNotice` |
| frontend | `mobile/lib/features/home/presentation/home_schedule_controller.dart` | sửa | Giữ `day` khi tải lại; xóa khi mất quyền; getter `stale`; cho xác nhận khi đang làm mới |
| frontend | `mobile/lib/features/adherence_history/presentation/state/adherence_history_controller.dart` | sửa | `refresh()`, cờ `stale` |
| frontend | `mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart` | sửa | Vào tab/kéo tải lại dùng `refresh()`; bỏ `deactivate()` khi rời tab; hiện `StaleDataNotice` |
| frontend | `mobile/lib/features/medication/presentation/state/medication_controller.dart` | sửa | `markStale()`, `refreshIfStale()` |
| frontend | `mobile/lib/features/medication/presentation/screens/my_medications_screen.dart` | sửa | Thêm `active`; gọi `refreshIfStale()` khi được chọn |
| frontend | `mobile/lib/app/app_shell.dart` | sửa | Truyền `active` cho `MyMedicationsScreen` |
| frontend | `mobile/lib/app/app.dart` | sửa | `markStale()` sau xác nhận liều và khi resume; xóa cache danh mục khi đăng xuất/đổi tài khoản |
| frontend | `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart` | sửa | `markStale()` sau khi xác nhận liều từ màn nhắc |
| frontend | `mobile/lib/features/profile/data/repositories/cached_health_setup_repository.dart` | thêm | Decorator giữ danh mục trong RAM ≤ 24 giờ |
| frontend | `mobile/lib/main.dart` | sửa | Bọc `RemoteHealthSetupRepository` bằng `CachedHealthSetupRepository` |
| frontend | `mobile/test/features/profile/profile_controller_test.dart` | sửa | AC1, AC5, AC12 (controller) |
| frontend | `mobile/test/features/home/home_schedule_controller_test.dart` | sửa | AC3, AC5, AC6, AC12 (controller) |
| frontend | `mobile/test/features/home/home_screen_test.dart` | sửa | AC1, AC3, AC4 (widget) |
| frontend | `mobile/test/features/adherence_history/adherence_history_controller_test.dart` | sửa | AC2, AC5, AC12 (controller) |
| frontend | `mobile/test/features/adherence_history/adherence_history_screen_test.dart` | sửa | AC2, AC4, AC11 (widget) |
| frontend | `mobile/test/features/adherence_history/adherence_history_app_lifecycle_test.dart` | sửa | Thêm ca rời tab giữ dữ liệu; ca nền vẫn xóa |
| frontend | `mobile/test/features/medication/medication_controller_test.dart` | sửa | AC10 (`markStale`/`refreshIfStale`) |
| frontend | `mobile/test/features/medication/medication_stale_refresh_test.dart` | thêm | AC10 (xác nhận liều rồi vào "Thuốc của tôi" thấy tồn kho mới) |
| frontend | `mobile/test/features/profile/cached_health_setup_repository_test.dart` | thêm | AC9, AC7 (danh mục) |
| frontend | `mobile/test/app/client_cache_account_switch_test.dart` | thêm | AC7 (đổi tài khoản không thấy dữ liệu cũ ở Trang chủ, Lịch nhắc, Hồ sơ, Thuốc) |

## 4. Checklist

- [ ] P1 [frontend] Thêm `StaleDataNotice(onRetry)`: một dòng `AppTextStyles.caption`, có `Semantics(liveRegion: true)` — file: `mobile/lib/shared/widgets/stale_data_notice.dart` — AC: AC12 — xong khi: `flutter analyze` sạch cho file
- [ ] P2 [frontend] `ProfileController`: thêm `bool get stale => error != null && !denied && profile != null;`. Test: load lần 2 vẫn giữ `profile` khi `loading`; lỗi mạng → `stale` true, `profile` còn; 403 → `profile == null` — file: `profile_controller.dart`, `profile_controller_test.dart` — AC: AC1, AC5, AC12 — xong khi: test mới pass
- [ ] P3 [frontend] `HomeScheduleController.load()`: bỏ `day = null; streak = null` ở đầu. `catch`: `ApiException` 401/403 hoặc `HistoryFailure.removesAccess` → xóa `day`/`streak`, `failed = true`; lỗi khác → giữ dữ liệu, `failed = true`. Thêm `bool get stale => failed && day != null`. `confirm()` chỉ chặn `loading` khi `day == null` — file: `home_schedule_controller.dart`, `home_schedule_controller_test.dart` — AC: AC3, AC5, AC6, AC12 — xong khi: test giữ `day` trong lúc tải, 403 xóa, `setAccess` đổi patient xóa và bỏ kết quả trễ, lỗi mạng giữ + `stale` đều pass
- [ ] P4 [frontend] `HomeScreen`: `loading = !_started || (profile.loading && profile.profile == null)`; tên hiện khi `profile.profile != null && !profile.denied`; `showPet: !loading && !profile.denied`; skeleton khi `loading || (schedule?.loading == true && schedule?.day == null)`; hiện `StaleDataNotice` khi `profile.stale || schedule?.stale == true` (thay `ProfileNotices` cho trường hợp stale, giữ `ProfileNotices` cho lỗi khi chưa có hồ sơ) — file: `home_screen.dart`, `home_screen_test.dart` — AC: AC1, AC3, AC4, AC12 — xong khi: test "quay lại Trang chủ không có `_Placeholder`/skeleton, API profile và lịch được gọi một lần" và "lần đầu có skeleton" pass
- [ ] P5 [frontend] `AdherenceHistoryController.refresh()` và cờ `stale` như mục 1; `load()` đặt `stale = false` — file: `adherence_history_controller.dart`, `adherence_history_controller_test.dart` — AC: AC2, AC5, AC12 — xong khi: test refresh giữ `history` + `loading == false`; 403 → `history == null`, `error.removesAccess`; lỗi mạng → giữ + `stale`; kết quả trễ sau `revoke()` bị bỏ đều pass
- [ ] P6 [frontend] `AdherenceHistoryScreen`: `_queueLoad()` gọi `refresh()`; `RefreshIndicator.onRefresh: c.refresh`; xóa nhánh `deactivate()` khi `!widget.active && oldWidget.active` (giữ nhánh `paused`/`hidden`); hiện `StaleDataNotice` khi `c.stale` — file: `adherence_history_screen.dart`, `adherence_history_screen_test.dart`, `adherence_history_app_lifecycle_test.dart` — AC: AC2, AC4, AC11, AC12 — xong khi: test "quay lại tab vẫn thấy `DoseHistoryTile`, không có `HistoryLoadState`, repo nhận đúng 1 GET mới" pass; toàn bộ `adherence_history_app_lifecycle_test.dart` pass (ca nền vẫn xóa)
- [ ] P7 [frontend] Rút consent và đổi patient trong lúc refresh đang chạy: thêm test kết quả trễ không hiện lại (controller Lịch nhắc + Trang chủ) — file: `adherence_history_controller_test.dart`, `home_schedule_controller_test.dart` — AC: AC5, AC6 — xong khi: test pass
- [ ] P8 [frontend] `MedicationController.markStale()` / `refreshIfStale()`; `MyMedicationsScreen({this.active = false})` gọi `refreshIfStale()` trong `didUpdateWidget` khi `active` false → true; `app_shell.dart` truyền `active: _tab == AppTab.medications` — file: `medication_controller.dart`, `my_medications_screen.dart`, `app_shell.dart`, `medication_controller_test.dart` — AC: AC10 — xong khi: test vào tab khi không stale thì 0 request, khi stale thì 1 request pass
- [ ] P9 [frontend] Gọi `markStale()`: `app.dart` `_confirmHomeDose` khi `synced`, `didChangeAppLifecycleState` khi resumed + đã đăng nhập; `dose_reminder_screen.dart` `_confirmItem` sau `await` (qua `MedicationScope.maybeOf`) — file: `app.dart`, `dose_reminder_screen.dart`, `medication_stale_refresh_test.dart` — AC: AC10, AC11 — xong khi: test "xác nhận liều ở Trang chủ rồi mở Thuốc của tôi thấy tồn kho giảm" pass
- [ ] P10 [frontend] `CachedHealthSetupRepository(inner, {clock, ttl = 24h})`: `allergens()`/`conditions()` giữ `Future` thành công kèm thời điểm, quá `ttl` hoặc sau `clear()` thì gọi lại; lỗi không được giữ; các method khác chuyển thẳng. `main.dart` bọc repo — file: `cached_health_setup_repository.dart`, `main.dart`, `cached_health_setup_repository_test.dart` — AC: AC9 — xong khi: test 2 lần gọi trong 24h → 1 request; quá 24h → 2; lỗi lần đầu → lần sau gọi lại; `clear()` → gọi lại đều pass
- [ ] P11 [frontend] `app.dart`: khi đăng xuất và khi `switchedUser`, gọi `clear()` trên repo danh mục nếu là `CachedHealthSetupRepository`; viết test đổi tài khoản X → Y kiểm Trang chủ, Lịch nhắc, Hồ sơ, Thuốc của tôi không hiện dữ liệu X trước khi Y tải xong — file: `app.dart`, `client_cache_account_switch_test.dart` — AC: AC7 — xong khi: test pass
- [ ] P12 [frontend] `dart format` các file đã sửa (sau `flutter pub get`), `flutter analyze` — file: mọi file trong bảng — AC: AC13 — xong khi: analyze không có lỗi mới
- [ ] P13 [frontend] Chạy toàn bộ `flutter test`, so danh sách test fail theo tên với baseline của nhánh trước khi sửa — file: — — AC: AC13 — xong khi: không có test fail mới; log ở `work/adhoc-20261130-client-data-cache/evidence/`
- [ ] P14 [frontend] Rà diff: không có `SharedPreferences`/`File`/SQLite/secure storage mới cho hồ sơ, liều, thuốc — file: diff của nhánh — AC: AC8 — xong khi: ghi kết quả grep vào `04-impl-notes.md`

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `profile_controller_test`: `reload keeps profile while loading`, `network failure keeps profile and marks stale`, `forbidden reload clears profile` | AC1, AC5, AC12 | frontend |
| `home_schedule_controller_test`: `reload keeps today until result`, `forbidden reload clears today`, `network failure keeps today and marks stale`, `switching patient drops late result of previous patient`, `confirm allowed during background refresh` | AC3, AC5, AC6, AC12 | frontend |
| `home_screen_test`: `returning to Home shows cached name and doses without skeleton`, `first visit shows skeleton`, `stale notice shown when refresh fails` | AC1, AC3, AC4, AC12 | frontend |
| `adherence_history_controller_test`: `refresh keeps history and does not set loading`, `refresh forbidden clears history`, `refresh network failure keeps history and marks stale`, `refresh result after revoke is ignored` | AC2, AC5, AC12 | frontend |
| `adherence_history_screen_test`: `tab return keeps dose list while refetching`, `pull to refresh replaces data`, `first visit shows load state` | AC2, AC4, AC11 | frontend |
| `adherence_history_app_lifecycle_test`: `leaving tab keeps history in memory`; các ca `background`/`logout`/`401`/`consent`/`403` hiện có vẫn pass | AC2, AC5, AC7 | frontend |
| `medication_controller_test`: `refreshIfStale loads only when stale` | AC10 | frontend |
| `medication_stale_refresh_test`: `confirming a Home dose refreshes stock on My Medications` | AC10 | frontend |
| `cached_health_setup_repository_test`: `reuses catalog within 24h`, `refetches after ttl`, `does not cache failures`, `clear forces refetch` | AC9, AC7 | frontend |
| `client_cache_account_switch_test`: `switching account shows no data of previous user on any tab` | AC7 | frontend |
| Rà code (P14) | AC8 | frontend (manual) |
| Toàn bộ `flutter test` so baseline | AC13 | frontend |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| Không có | — | Không đổi backend hay contract; mọi AC ở mức `unit`/`manual`. Kịch bản "rút consent/hủy liên kết rồi gửi request ngay → 403" vẫn do backend đảm bảo và đã có test tích hợp; phía app được phủ bằng unit test 403/revoke ở P2, P3, P5, P7 |

## 6. Migration

Không có.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| frontend | `feat/adhoc-20261130-client-data-cache`, tách từ `origin/main` sau khi PR `perf/home-scene-smooth` và `perf/my-meds-smooth` đã merge; nếu chưa merge thì tách từ `perf/my-meds-smooth` và ghi rõ trong PR |
| superproject | `feat/adhoc-20261130-client-data-cache` (đã tạo) |

## 8. Rủi ro

- **Bỏ `deactivate()` khi rời tab Lịch nhắc** làm lịch sử liều nằm trong RAM lâu hơn khi app ở tiền cảnh. Giảm thiểu: vẫn xóa khi app ra nền, khi rút consent, khi gặp 401/403, khi đăng xuất. Các ca này đã được `adherence_history_app_lifecycle_test.dart` khóa. Không thấy AC hay quyết định nào yêu cầu xóa khi rời tab (commit `f062290`, task 3.02, không có AC tương ứng).
- **Cho xác nhận liều khi Trang chủ đang làm mới ngầm** có thể chạy đua với lần tải đang dở. Giảm thiểu: `confirm()` thành công gọi `load()` mới, tăng `_request`, nên kết quả cũ bị bỏ. Server khử trùng theo `client_uuid`. Có test P3.
- **Hiện dữ liệu cũ khi đã bị rút quyền trên server nhưng app chưa biết:** chỉ kéo dài tới khi request làm mới trả 403, thường dưới 1 giây sau khi vào tab. Request vẫn đi qua PEP. Đây là rủi ro tồn tại sẵn (trước đây cũng hiện dữ liệu tới khi rời tab).
- **Xung đột merge** ở `my_medications_screen.dart` và `home_screen.dart` với hai nhánh perf chưa merge. Giảm thiểu: tách nhánh theo mục 7.
- **Test hiện có giả định `day == null` hoặc `history == null` trong lúc tải** có thể fail. Phát hiện bằng P13. Sửa test chỉ khi giả định cũ trái với AC đã duyệt, và ghi lý do vào `04-impl-notes.md`.

## 9. Câu hỏi mở

Không có.

## 10. Phát sinh

- `AdherenceHistoryScreen` xóa dữ liệu khi rời tab (`deactivate()`), trái với AC2. Plan bỏ hành vi này (P6) và giữ việc xóa khi app ra nền. Người duyệt cần xác nhận điểm này khi duyệt plan.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261130-client-data-cache plan`, sau đó agent bắt đầu implement từ P1 (`wf-implement`).
- Cập nhật lần cuối: 2026-11-30, Claude Code
