---
task: adhoc-20261203-reminder-lockscreen-home
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-03 16:01 +0700
content_hash: sha256:3f8b3cf3f0830c64
inputs:
  01-requirement.md: sha256:449ac5ce369a8364
---

# adhoc-20261203-reminder-lockscreen-home · Plan

Đầu vào: `01-requirement.md` (approved). Code khảo sát: `frontend` `origin/main` `2730b66a`. Mọi đường dẫn dưới đây tính từ gốc submodule `frontend`.

## 1. Giải pháp

### B1. Mở thẳng màn nhắc (AC1, AC1b)

- Tách phần dựng nhóm liều trong `_openDoseReminder` (`app.dart`: đọc `getScheduleById`, `getActiveSchedules`, lọc cùng giờ, bỏ liều đã có `hasDoseLog`) ra hàm thuần `loadPendingReminderGroup(store, payload)` ở file mới `mobile/lib/features/reminder/data/pending_reminder_group.dart`. Hàm trả về nhóm, hoặc lý do không mở (`scheduleMissing`, `allRecorded`). Dùng chung cho B1, B4 và B6.
- Khởi động lạnh: `NotificationService.init()` đã chạy trước `runApp` và đệm payload (`pendingPayload`). Trong `_loadSession` (`app.dart`), trước khi đặt `_sessionLoaded = true`: nếu đã đăng nhập, payload đang đệm là nhắc theo lịch và `actionId` không phải `take_dose`, thì lấy payload ra (`consumePendingPayload()`), dựng nhóm, đọc `isKeyguardLocked`, lưu `_launchReminder`. `onGenerateInitialRoutes` trả về `[home, doseReminder]` khi có `_launchReminder`. Route đầu không có hiệu ứng, Trang chủ nằm dưới và không hiện trước.
- Khởi động ấm: route `doseReminder` và `simpleDoseReminder` (`router.dart`) bỏ hiệu ứng trượt (`transitionDuration` và `reverseTransitionDuration` = 0).
- Cổng khóa máy: `DoseReminderRouteArguments` thêm `initialLocked` (bool?). `_openDoseReminder` đọc `isKeyguardLocked` trước khi push và truyền vào. `LockscreenPrivacyGate` có `initialLocked` thì không qua trạng thái vòng xoay. Không có thì giữ hành vi cũ, nhưng nền chờ là `ReminderScene`, không có `CircularProgressIndicator`.
- Đã bỏ: dựng riêng màn nhắc không kèm Trang chủ. Lý do: phải viết lại điều hướng sau khi đóng màn nhắc.

### B2. Không nhấp nháy khi thử lại (AC2)

Nguyên tắc chung: khi tải lại, giữ cờ lỗi cũ (`failed`, `stale`); chỉ xóa khi có kết quả thành công, và đặt lại khi có lỗi mới. Áp dụng ở ba controller:

- `HomeScheduleController.load()`: bỏ `failed = false; stale = false` ở đầu hàm; đặt `failed = stale = false` ở nhánh thành công.
- `home_screen.dart`: khung xương (skeleton) chỉ hiện khi `loading && day == null && !failed`. Khi `failed`, giữ thẻ lỗi trong lúc tải lại.
- `ProfileController.load()`: giữ `_loadFailed` và `error` cho tới khi có kết quả. `stale` giữ nguyên trong lúc tải lại.
- `AdherenceHistoryController` (Lịch nhắc, cùng mẫu lỗi ở dòng 147, 156): bỏ `stale = false` lúc bắt đầu tải; đặt ở nhánh thành công.

### B3. Consent chưa tải được không bị coi là "không có quyền" (AC3a–c)

`_updateHomeAccess()` (`app.dart`) đổi thành `allowed = _consents.isLoaded ? _consents.hasHealthData : true`.

- Consent chưa tải được thì Trang chủ vẫn gọi API. Server là nơi quyết định quyền: PEP Consent Guard (Bất biến 2), đọc từ DB mỗi request (Bất biến 4). Nếu consent đã bị rút, server trả 403, và `HomeScheduleController` đã có sẵn nhánh `removesAccess` để xóa lịch.
- Consent đã tải và không có `health_data` thì giữ chặn như cũ (AC3c).
- Thêm: khi app `resumed` hoặc người dùng kéo tải lại Trang chủ, nếu `_consents.loadError != null` thì gọi lại `_consents.load()`. Như vậy trạng thái consent ở client cũng tự hồi phục. Chỉ gọi lại API, không lưu quyết định.
- Đã bỏ: chặn Trang chủ cho tới khi tải được consent. Lý do: giữ nguyên lỗi B3 khi Render đang ngủ.

### B4. "Đã uống" trên màn khóa (AC4, AC4b, AC4c)

- `LockscreenPrivacyGate` nhận thêm `arguments` (`DoseReminderRouteArguments`). Khi máy khóa, bảng thao tác có nút chung "Đã uống" (không tên thuốc). Bấm thì dùng `DoseReminderController(arguments).confirmAll()`; controller này đã ghi outbox và hủy nhắc lặp. Nút "Mở khóa thiết bị" giữ làm lựa chọn phụ.
- Thành công: hiện linh vật ăn mừng tối đa `celebrateDuration` (2,6 giây), rồi đóng route và đưa app về nền bằng `moveTaskToBack(true)` (method mới `moveTaskToBack` trên kênh `keyguard` ở `MainActivity.kt`), để quay về màn khóa, không lộ Trang chủ (AC4c).
- Lỗi ghi outbox: hiện câu lỗi chung, không lộ tên thuốc.
- Ghi liều đi qua `SqliteDoseOutbox.enqueue`: `INSERT OR IGNORE` và đọc lại theo `(medication_schedule_id, scheduled_at)`, nên không trùng bản ghi (Bất biến 5). Sau đó `doseOutboxSyncEngine.syncNow()` gửi lên server.

### B5. Tự đóng tối đa 5 giây (AC5)

- `DoseReminderScreen`: giữ `Timer` 2,6 giây hiện có; thêm hằng `maxAutoCloseDelay = Duration(seconds: 5)` và assert thời gian hẹn ≤ hằng này.
- `SimpleModeReminderScreen`: thêm cùng cơ chế. Khi `allConfirmed`, hẹn `Timer(celebrateDuration)` rồi `pop(DoseReminderResult.confirmed)`; hủy khi dispose.

### B6. Nút "Đã uống" trên thông báo chạy nền (AC6a–d)

- `ReminderNotificationScheduler._notificationDetails`: thêm `actions: [AndroidNotificationAction(actionTakeDose, 'Đã uống', showsUserInterface: false, cancelNotification: true)]`. Tiêu đề và nội dung giữ chung (QD-26).
- File mới `mobile/lib/core/notification/reminder_action_background.dart`: hàm top-level `@pragma('vm:entry-point') onReminderActionInBackground(NotificationResponse)`. Hàm chạy khi `actionId == take_dose` và payload hợp lệ:
  1. mở `SqliteLocalMedicationStore(LocalDb(SecureStorage()))` và `SqliteDoseOutbox`;
  2. `loadPendingReminderGroup` (dùng chung với B1);
  3. `enqueue` từng liều;
  4. hủy `notificationIdFor` và `repeatNotificationIdFor` của từng liều qua `FlutterLocalNotificationsPlugin().cancel`;
  5. `runBackgroundSync()` (có sẵn từ task 3.19: phiên hết hạn hoặc 401 thì bỏ qua, outbox giữ lại, không xóa phiên).

  Phần lõi viết thành hàm nhận phụ thuộc (store, outbox, cancel, sync) để unit test.
- `NotificationService.init()`: truyền `onDidReceiveBackgroundNotificationResponse: onReminderActionInBackground`.
- App đang mở khi bấm nút: Trang chủ tự tải lại khi `resumed` (có sẵn). `ReminderNotificationScheduler._slots` ở isolate chính có thể còn mốc đã hủy; lần đồng bộ lịch kế tiếp lập lại. Mục rủi ro R3.
- `ActionBroadcastReceiver` đã khai báo trong `AndroidManifest.xml`; không cần sửa manifest.

## 2. Khảo sát

Quyết định nghiệp vụ: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` dòng 125, QD-26 (✅): màn hình khóa chỉ hiện nội dung chung. Không có quyết định nào bắt mở khóa mới được xác nhận.

| File đã đọc | Điều rút ra |
|---|---|
| `mobile/lib/main.dart` | `notificationService.init()` chạy trước `runApp`. Outbox là `SqliteDoseOutbox(localDb)` |
| `mobile/lib/app/app.dart` (`_loadSession`, `_startRoute`, `_buildApp`, `_handleNotificationPayload`, `_openDoseReminder`, `_handleTakeDoseAction`, `_updateHomeAccess`) | Route đầu luôn là Trang chủ. Màn nhắc được push sau khi đọc DB. Consent lỗi thì `setAccess(user, false)` |
| `mobile/lib/app/router.dart` | Route nhắc là `MaterialPageRoute(fullscreenDialog: true)`, bọc `LockscreenPrivacyGate` |
| `mobile/lib/core/notification/notification_service.dart` | Đệm payload khi khởi động lạnh; chưa có handler nền |
| `mobile/lib/core/notification/reminder_notification_scheduler.dart` | Không có `actions:`; `cancelOccurrence` dùng `notificationIdFor`/`repeatNotificationIdFor` |
| `mobile/lib/core/notification/notification_id.dart` | `notificationIdFor` là hàm top-level, dùng được ở isolate nền |
| `mobile/lib/core/sync/background_sync.dart` | `runBackgroundSync()` dùng lại được cho B6 |
| `mobile/lib/core/storage/local_db/sqlite_dose_outbox.dart` | `enqueue` idempotent theo `(medication_schedule_id, scheduled_at)` |
| `mobile/lib/core/platform/keyguard_service.dart`, `android/.../MainActivity.kt` | Kênh `keyguard` có `isKeyguardLocked`, `requestDismissKeyguard`; chưa có `moveTaskToBack` |
| `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` | Có trạng thái vòng xoay; máy khóa chỉ có nút mở khóa |
| `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart`, `widgets/reminder_mascot.dart` | Tự đóng sau 2,6 giây (1,5 giây khi tắt animation) |
| `mobile/lib/features/reminder/presentation/state/dose_reminder_controller.dart` | `confirmAll()` dùng lại được cho B4 |
| `mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` | Không tự đóng |
| `mobile/lib/features/home/presentation/home_schedule_controller.dart`, `home_screen.dart` | Mẫu lỗi B2 |
| `mobile/lib/features/profile/presentation/state/profile_controller.dart` | `load()` xóa `error`, `_loadFailed` khi bắt đầu |
| `mobile/lib/features/adherence_history/presentation/state/adherence_history_controller.dart` | `stale = false` khi bắt đầu tải (dòng 147, 156) |
| `mobile/lib/features/consent/presentation/state/consent_controller.dart`, `widgets/consent_gate.dart` | Lỗi tải giữ `_states` cũ, `isLoaded == false`; Gate mở Trang chủ khi lỗi |
| `mobile/android/app/src/main/AndroidManifest.xml` | Đã có `ActionBroadcastReceiver`, `showWhenLocked`, `turnScreenOn` |

Quyết định nghiệp vụ áp dụng:

| Quy tắc | AC | Bước | Test |
|---|---|---|---|
| QD-26: màn khóa chỉ nội dung chung | AC4b, AC6d | P11, P15 | `lockscreen_privacy_gate_test`, `reminder_notification_scheduler_test` |
| Bất biến 2, 4: quyền do server quyết định mỗi request | AC3a–c | P8 | `home_consent_retry_test` |
| Bất biến 5: ghi liều idempotent | AC4, AC6b | P11, P14 | `reminder_action_background_test`, `lockscreen_privacy_gate_test` |
| Bất biến 7: múi giờ Asia/Ho_Chi_Minh | AC1, AC6a | P2 | `pending_reminder_group_test` (lọc cùng giờ theo giờ VN) |

## 3. File sẽ thay đổi (ranh giới phạm vi)

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| frontend | `mobile/lib/features/reminder/data/pending_reminder_group.dart` | thêm | Dựng nhóm liều chưa ghi từ payload (B1, B4, B6) |
| frontend | `mobile/lib/features/reminder/domain/entities/dose_reminder.dart` | sửa | `DoseReminderRouteArguments.initialLocked` |
| frontend | `mobile/lib/app/app.dart` | sửa | Route đầu là màn nhắc khi mở từ thông báo; dùng `loadPendingReminderGroup`; truyền `initialLocked`; `_updateHomeAccess`; thử lại consent |
| frontend | `mobile/lib/app/router.dart` | sửa | Route nhắc không hiệu ứng; truyền `arguments` vào cổng khóa máy |
| frontend | `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` | sửa | `initialLocked`, bỏ vòng xoay, nút "Đã uống" khi khóa, về màn khóa |
| frontend | `mobile/lib/core/platform/keyguard_service.dart` | sửa | `moveTaskToBack()` |
| frontend | `mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/MainActivity.kt` | sửa | Method `moveTaskToBack` trên kênh `keyguard` |
| frontend | `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart` | sửa | Trần 5 giây cho tự đóng |
| frontend | `mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` | sửa | Tự đóng sau khi xác nhận |
| frontend | `mobile/lib/features/home/presentation/home_schedule_controller.dart` | sửa | Giữ `failed`/`stale` khi tải lại |
| frontend | `mobile/lib/features/home/presentation/home_screen.dart` | sửa | Không hiện skeleton khi đang lỗi; kéo tải lại thì gọi lại consent |
| frontend | `mobile/lib/features/profile/presentation/state/profile_controller.dart` | sửa | Giữ trạng thái lỗi khi tải lại |
| frontend | `mobile/lib/features/adherence_history/presentation/state/adherence_history_controller.dart` | sửa | Giữ `stale` khi tải lại |
| frontend | `mobile/lib/core/notification/reminder_notification_scheduler.dart` | sửa | Gắn action "Đã uống" |
| frontend | `mobile/lib/core/notification/reminder_action_background.dart` | thêm | Handler nền cho action "Đã uống" |
| frontend | `mobile/lib/core/notification/notification_service.dart` | sửa | Đăng ký handler nền |
| frontend | `mobile/test/features/reminder/pending_reminder_group_test.dart` | thêm | Test P2 |
| frontend | `mobile/test/app/reminder_launch_test.dart` | thêm | AC1, AC1b |
| frontend | `mobile/test/features/reminder/notification_navigation_flow_test.dart` | sửa | Cập nhật theo route không hiệu ứng, `initialLocked` |
| frontend | `mobile/test/features/home/home_schedule_controller_test.dart` | sửa | AC2 |
| frontend | `mobile/test/features/home/home_screen_test.dart` | sửa | AC2 (widget) |
| frontend | `mobile/test/features/profile/profile_controller_test.dart` | sửa | Giữ `stale` khi tải lại |
| frontend | `mobile/test/features/adherence_history/adherence_history_controller_test.dart` | sửa | Giữ `stale` khi tải lại |
| frontend | `mobile/test/app/home_consent_retry_test.dart` | thêm | AC3a–c |
| frontend | `mobile/test/features/reminder/lockscreen_privacy_gate_test.dart` | sửa | AC4, AC4b, AC4c, `initialLocked` |
| frontend | `mobile/test/features/reminder/dose_reminder_screen_test.dart` | sửa | AC5 |
| frontend | `mobile/test/features/simple_mode/simple_mode_flow_test.dart` | sửa | AC5 (Chế độ đơn giản) |
| frontend | `mobile/test/core/notification/reminder_notification_scheduler_test.dart` | sửa | AC6d |
| frontend | `mobile/test/core/notification/reminder_action_background_test.dart` | thêm | AC6a–c |
| frontend | `mobile/test/core/notification/notification_service_test.dart` | sửa | Đăng ký handler nền |

## 4. Checklist

- [ ] P1 [frontend] Đo baseline `flutter test -r expanded` trước khi sửa, lưu danh sách test fail — file: (không) — AC: AC7 — xong khi: có `evidence/implement-baseline.log` và `implement-baseline-failures.txt`
- [ ] P2 [frontend] Viết `pending_reminder_group_test.dart` (fail), rồi tách `loadPendingReminderGroup` từ `_openDoseReminder`; `_openDoseReminder` gọi hàm mới — file: `mobile/lib/features/reminder/data/pending_reminder_group.dart`, `mobile/lib/app/app.dart` — AC: AC1, AC6a — xong khi: test mới pass; `notification_navigation_flow_test.dart` pass như baseline
- [ ] P3 [frontend] Viết `reminder_launch_test.dart` ca khởi động lạnh (fail trên code hiện tại: route trên cùng là Trang chủ); thêm `_launchReminder` trong `_loadSession` và `onGenerateInitialRoutes` trả `[home, doseReminder]` — file: `mobile/lib/app/app.dart` — AC: AC1 — xong khi: test pass; ca `actionId == take_dose` và ca chưa đăng nhập không mở màn nhắc
- [ ] P4 [frontend] Route `doseReminder`/`simpleDoseReminder` không hiệu ứng; `DoseReminderRouteArguments.initialLocked`; `_openDoseReminder` đọc `isKeyguardLocked` trước khi push — file: `mobile/lib/app/router.dart`, `mobile/lib/features/reminder/domain/entities/dose_reminder.dart`, `mobile/lib/app/app.dart` — AC: AC1b — xong khi: test ca khởi động ấm trong `reminder_launch_test.dart`: sau 1 `pump()` màn nhắc đã hiện đủ, không có `CircularProgressIndicator`
- [ ] P5 [frontend] `LockscreenPrivacyGate`: dùng `initialLocked` nếu có; trạng thái chờ dùng nền `ReminderScene`, không vòng xoay — file: `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` — AC: AC1b — xong khi: test gate mới pass; test gate cũ pass
- [ ] P6 [frontend] Test hồi quy B2 (fail trước): controller giữ `failed`/`stale` trong lúc `load()` đang chạy; màn Trang chủ giữ `StaleDataNotice`/thẻ lỗi trong suốt lần thử lại offline. Sửa `HomeScheduleController.load()` và điều kiện skeleton ở `home_screen.dart` — file: `mobile/lib/features/home/presentation/home_schedule_controller.dart`, `mobile/lib/features/home/presentation/home_screen.dart` — AC: AC2 — xong khi: test mới pass; `test/features/home` không có fail mới
- [ ] P7 [frontend] Cùng mẫu cho `ProfileController.load()` và `AdherenceHistoryController` — file: `mobile/lib/features/profile/presentation/state/profile_controller.dart`, `mobile/lib/features/adherence_history/presentation/state/adherence_history_controller.dart` — AC: AC2 — xong khi: test "stale kept while reloading" ở hai file test pass; test R1 của task client-data-cache ("failed save keeps real error and is not stale") vẫn pass
- [ ] P8 [frontend] Viết `home_consent_retry_test.dart` (AC3a fail trước); đổi `_updateHomeAccess` thành `isLoaded ? hasHealthData : true`; khi `resumed` hoặc kéo tải lại mà `_consents.loadError != null` thì gọi `_consents.load()` — file: `mobile/lib/app/app.dart`, `mobile/lib/features/home/presentation/home_screen.dart` — AC: AC3a, AC3b, AC3c — xong khi: 3 ca pass; ca AC3c (consent tải được, không có `health_data`) không gọi API lịch sử
- [ ] P9 [frontend] `KeyguardPlatform.moveTaskToBack()` và method `moveTaskToBack` ở `MainActivity.kt` — file: `mobile/lib/core/platform/keyguard_service.dart`, `mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/MainActivity.kt` — AC: AC4c — xong khi: `flutter build apk --debug` thành công; fake platform trong test ghi nhận lời gọi
- [ ] P10 [frontend] Router truyền `arguments` vào `LockscreenPrivacyGate` — file: `mobile/lib/app/router.dart` — AC: AC4 — xong khi: `flutter analyze` sạch ở file này
- [ ] P11 [frontend] Gate khi khóa: nút "Đã uống" gọi `DoseReminderController.confirmAll()`; thành công thì ăn mừng ≤ 2,6 giây rồi `pop` và `moveTaskToBack`; lỗi thì câu lỗi chung — file: `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` — AC: AC4, AC4b, AC4c — xong khi: test gate: bấm khi khóa thì outbox nhận đủ liều, scheduler hủy, `moveTaskToBack` được gọi, không có tên thuốc trong cây widget
- [ ] P12 [frontend] Trần 5 giây ở `DoseReminderScreen`; tự đóng ở `SimpleModeReminderScreen` — file: `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart`, `mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` — AC: AC5 — xong khi: test fake time: cả hai màn đã đóng ở mốc 5 giây sau khi xác nhận
- [ ] P13 [frontend] Viết `reminder_action_background_test.dart` (fail trước), rồi tạo `reminder_action_background.dart` (lõi nhận phụ thuộc + entry-point top-level) — file: `mobile/lib/core/notification/reminder_action_background.dart` — AC: AC6a, AC6c — xong khi: test pass: enqueue đủ liều, hủy id chính và id lặp, gọi sync; sync trả false hoặc phiên hết hạn thì outbox giữ bản ghi
- [ ] P14 [frontend] Test idempotent: gọi handler hai lần, và gọi handler rồi `confirmAll` trên cùng outbox SQLite giả → mỗi liều một bản ghi — file: `mobile/test/core/notification/reminder_action_background_test.dart` — AC: AC6b — xong khi: test pass
- [ ] P15 [frontend] Gắn action "Đã uống" (`showsUserInterface: false`) vào `_notificationDetails`; đăng ký `onDidReceiveBackgroundNotificationResponse` trong `NotificationService.init()` — file: `mobile/lib/core/notification/reminder_notification_scheduler.dart`, `mobile/lib/core/notification/notification_service.dart` — AC: AC6a, AC6d — xong khi: test scheduler: chi tiết có đúng một action `take_dose`, title/body chung, không tên thuốc; test service: handler nền được truyền vào `initialize`
- [ ] P16 [frontend] `dart format` file đã đổi, `flutter analyze`, `flutter test -r expanded` toàn bộ mobile, so với baseline P1; `scope.py --stage implement` — file: (không) — AC: AC7 — xong khi: không có fail mới so với baseline, analyze không có lỗi mới, scope exit 0
- [ ] P17 [frontend] Build APK trỏ Render, kiểm thủ công trên máy thật: AC1 (khởi động lạnh, máy khóa và mở khóa), AC1b, AC2 (bật chế độ máy bay), AC3a/b, AC4, AC4c, AC6a (máy khóa, app chạy nền và đã tắt) — file: (không) — AC: AC1, AC1b, AC2, AC3a, AC3b, AC4, AC4c, AC6a — xong khi: kết quả từng ca ghi vào `04-impl-notes.md`; ca chưa kiểm được ghi rõ là chưa kiểm

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `pending_reminder_group_test`: gom thuốc cùng giờ VN, bỏ liều đã ghi, `scheduleMissing`, `allRecorded`, bỏ lịch tắt nhắc, ngoài `effectiveFrom`/`endedAt`, sai thứ | AC1, AC6a | frontend |
| `home_schedule_controller_test`: "keeps failed while reloading offline", "keeps stale while reloading", "clears stale on success" | AC2 | frontend |
| `profile_controller_test`: "stale stays true while reloading" | AC2 | frontend |
| `adherence_history_controller_test`: "stale stays true while refreshing" | AC2 | frontend |
| `reminder_action_background_test`: "take_dose enqueues every unrecorded dose and cancels main and repeat ids", "ignores other actions and invalid payload", "keeps outbox when sync fails or session expired", "twice gives one record per dose", "after confirmAll gives one record per dose" | AC6a, AC6b, AC6c | frontend |
| `reminder_notification_scheduler_test`: "reminder has a single Đã uống action without UI", "title and body stay generic" | AC6d | frontend |
| `notification_service_test`: "registers background response handler" | AC6a | frontend |

### Widget (trong `frontend/mobile/test`)

| Test dự kiến | AC | Ghi chú |
|---|---|---|
| `reminder_launch_test`: "cold start from reminder shows reminder as first visible route", "take_dose action on cold start does not open reminder", "signed out cold start ignores payload", "warm tap shows reminder without transition or spinner" | AC1, AC1b | test hồi quy |
| `home_screen_test`: "offline retry never hides stale notice", "offline retry keeps error card, no skeleton" | AC2 | test hồi quy |
| `home_consent_retry_test`: "consent load failed, pull to refresh loads schedule", "consent load failed, resume reloads consent and schedule", "consent loaded without health_data never calls history" | AC3a, AC3b, AC3c | test hồi quy |
| `lockscreen_privacy_gate_test`: "locked Đã uống confirms whole group", "locked view shows no medication name", "after locked confirm moves task to back", "initialLocked skips spinner" | AC4, AC4b, AC4c, AC1b | |
| `dose_reminder_screen_test`: "closes within 5 seconds after confirm" | AC5 | fake time |
| `simple_mode_flow_test`: "simple reminder closes within 5 seconds after confirm" | AC5 | fake time |
| `notification_navigation_flow_test` | AC1b | cập nhật ca có sẵn |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| Không thêm test tích hợp backend | Gửi lại cùng `client_uuid` → một bản ghi | Không đổi backend. Idempotent phía server đã có test; phía app phủ bằng AC6b |
| Kiểm thủ công trên máy (P17) | AC1, AC1b, AC4c, AC6a | Full-screen intent, màn khóa, isolate nền không chạy được trong `flutter test` |

## 6. Migration

Không có.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| frontend | `fix/adhoc-20261203-reminder-lockscreen-home` (từ `origin/main`) |
| superproject | `fix/adhoc-20261203-reminder-lockscreen-home` |

## 8. Rủi ro

- **R1. Isolate nền không mở được DB khi máy khóa.** Secure storage và SQLCipher không đọc được trước lần mở khóa đầu tiên sau khi bật máy. Giảm thiểu: handler bắt lỗi và giữ nguyên thông báo, không ghi nửa chừng. Kiểm ở P17.
- **R2. Ai cầm máy cũng ghi được "Đã uống" khi máy khóa.** Đã được người dùng chấp nhận (Q2). Không lộ tên thuốc.
- **R3. Lệch trạng thái giữa isolate nền và app đang mở.** `_slots` của scheduler, lịch Trang chủ. Giảm thiểu: Trang chủ tải lại khi `resumed` (có sẵn); outbox idempotent; lần đồng bộ lịch kế tiếp lập lại `_slots`.
- **R4. Consent chưa tải được nhưng vẫn gọi API sức khỏe.** Server vẫn chặn bằng PEP. Rủi ro: lịch cũ đang hiện vẫn còn tới khi có 403. Giữ: `removesAccess` xóa ngay khi 403.
- **R5. `moveTaskToBack` khi máy không khóa.** Chỉ gọi khi gate đang ở trạng thái khóa; máy mở khóa thì đóng route như cũ.
- **R6. Khởi động lạnh chậm hơn một chút** vì đọc DB trước khi dựng app. Chỉ áp dụng khi mở từ thông báo nhắc; ít truy vấn SQLite cục bộ.
- **R7. Baseline có 15 test fail sẵn** (theo task client-data-cache). So theo tên ở P16.

## 9. Câu hỏi mở

Không có.

## 10. Phát sinh

- `scope.py` ở giai đoạn requirement báo 3 file `[NGOÀI]` (`.agents/core.md`, `AGENTS.md`, `Test_Cases.xlsx`), là thay đổi có sẵn trong checkout chính, agent không sửa. Có thể vẫn báo ở giai đoạn này.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: chạy trong `D:\Captone\DrugTime`: `python .agents/scripts/gate.py approve adhoc-20261203-reminder-lockscreen-home plan`, sau đó agent làm implement (`wf-implement`) từ P1.
- Cập nhật lần cuối: 2026-12-03, Claude Code
