---
task: adhoc-20261213-reminder-sound-loop-vibration
stage: plan
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-13 08:38 +0700
content_hash: sha256:0f3d6abcd4682c62
inputs:
  01-requirement.md: sha256:b30b768709354097
---

# adhoc-20261213-reminder-sound-loop-vibration · Plan

## 1. Giải pháp

### Tổng quan kiến trúc & luồng dữ liệu

Để đảm bảo âm thanh nhắc uống thuốc phát lặp liên tục tối đa 5 phút và rung hoạt động tin cậy trên Android mà không bị phát chồng 2 nguồn âm thanh, giải pháp chia làm 3 lớp gọn nhẹ trong `frontend/mobile`:

1. **Lớp thông báo & kênh Android (`ReminderSound`, `NotificationService`, `ReminderNotificationScheduler`)**:
   - Thêm mẫu rung tường minh `ReminderSound.defaultVibrationPattern = Int64List.fromList([0, 600, 400, 600, 400])` và `audioAttributesUsage: AudioAttributesUsage.alarm`.
   - Nâng phiên bản `channelId` lên hậu tố `_v2` (`drugtime_reminder_channel_v2`, `drugtime_reminder_<id>_v2`) để vượt qua tính bất biến của `NotificationChannel` trên Android 8+ (các channel cũ đã tạo trước đây với `vibrationPattern == null` không thể cập nhật lại cấu hình rung).
   - Khi `vibrate == false`: tiếp tục dùng channel `_no_vibration` với `enableVibration: false`, `vibrationPattern: null`.
   - Trong `ReminderNotificationScheduler._notificationDetails`: cấu hình `vibrationPattern`, `audioAttributesUsage: AudioAttributesUsage.alarm`, `timeoutAfter: 300000` (5 phút), và `additionalFlags: Int32List.fromList([4])` (`FLAG_INSISTENT`) khi `sound.playsSound || vibrate` để ngay cả khi Android chỉ hiện heads-up notification (lúc màn hình đang mở) thì thông báo vẫn kêu/rung lặp cho tới khi người dùng tương tác hoặc hết 5 phút.
   - Đổi thứ tự nạp trong `app.dart` (`_activateReminders`): nạp `notificationPreferencesController.load()` trước `reminderSoundController.load()` để trạng thái `vibrate` luôn chính xác ngay lần tạo channel đầu tiên.

2. **Lớp Android Native (`ReminderSoundChannel.kt` & `ReminderSoundNative`)**:
   - Giữ nguyên `play(raw, uri)` 1 lượt với `USAGE_NOTIFICATION` cho màn nghe thử (`ReminderSoundScreen`).
   - Thêm hai lệnh mới trên MethodChannel `vn.drugtime.drugtime_mobile/reminder_sound`:
     - `startAlarm(raw, uri, playSound, vibrate, maxDurationMs)`:
       1. Gọi `stopAlarm()` trước để idempotent.
       2. Quét `NotificationManager.activeNotifications` và chỉ hủy các thông báo đang hiển thị thuộc kênh `drugtime_reminder_*` (trên API < 26 lọc theo `tag == null`). Thao tác này tắt ngay tiếng/rung `FLAG_INSISTENT` của notification để **tránh phát chồng 2 nguồn âm thanh**, mà **không chạm vào `AlarmManager`** (giữ nguyên lượt nhắc lại +10 phút và các lịch tương lai) và **không chạm vào `family_alerts`**.
       3. Nếu `playSound == true`: phát `MediaPlayer` với `isLooping = true` và `AudioAttributes.USAGE_ALARM` + `CONTENT_TYPE_SONIFICATION`. Nếu phát lỗi (ví dụ file `custom` bị xóa/hỏng — AC7), tự động fallback sang `raw/reminder_chime`, nếu vẫn lỗi thì fallback sang `RingtoneManager.TYPE_ALARM` và không làm crash màn nhắc.
       4. Nếu `vibrate == true`: kích hoạt rung lặp (`repeat = 0`) với chu kỳ `[0, 600, 400, 600, 400]` qua `VibratorManager` (API 31+) / `Vibrator` (API < 31), gắn `VibrationAttributes.USAGE_ALARM` (API 33+) hoặc `AudioAttributes.USAGE_ALARM` (API 26–32).
       5. Đặt hẹn giờ an toàn phía native `main.postDelayed(..., maxDurationMs)` (mặc định `300_000 ms`) để tự gọi `stopAlarm()` ngay cả khi UI Flutter bị tạm dừng.
     - `stopAlarm()`: hủy runnable timeout, dừng & giải phóng `MediaPlayer`, gọi `vibrator.cancel()`.
   - `stop()` gọi cả dừng preview lẫn `stopAlarm()`, nên `MainActivity.onDestroy()` tự động dọn sạch tài nguyên báo thức mà không cần sửa `MainActivity.kt`.

3. **Lớp điều phối vòng đời báo thức phía Dart (`ReminderAlarmController`)**:
   - Tạo `ReminderAlarmController` độc lập, dễ test với `fakeAsync`:
     - Cờ phiên dùng một lần `_started`: đảm bảo khi `LockscreenPrivacyGate` bật báo thức trên màn khóa rồi người dùng mở khóa vào `DoseReminderScreen`/`SimpleModeReminderScreen` (Q2 mặc định A: dừng khi mở khóa), `initState()` của màn con không kích hoạt lại báo thức.
     - Bỏ qua hoàn toàn khi `isManualCaregiverReminder == true` (`sender != null`, AC8).
     - Không gọi native khi `!sound.playsSound && !vibrate` (AC6).
     - Khi gọi `_native.startAlarm(...)` ném lỗi, tự fallback sang `ReminderSounds.fallback` và bắt lỗi để không bao giờ làm sập màn nhắc (AC7).
     - Hẹn giờ `Timer(maxDuration)` (5 phút): tự gọi `stop()` khi hết giờ, **không** đóng màn hình (Q1 mặc định A), **không** ghi liều vào outbox và **không** hủy lượt nhắc lại +10 phút (AC3).
   - Truyền `ReminderAlarmController? alarm` qua `DoseReminderRouteArguments` từ cả hai luồng: khởi động lạnh (`reminder_launch_app.dart`) và khởi động ấm (`app.dart`).
   - Dừng ngay lập tức (`alarm?.stop()`) tại mọi điểm tương tác:
     - `LockscreenPrivacyGate`: bấm "Đã uống", bấm mở khóa / chạm thẻ che / nút khác trên màn khóa (Q2 mặc định A), và `dispose()`.
     - `DoseReminderScreen`: bấm "Đã uống" (1 thuốc / nhiều thuốc / tất cả), "Nhắc lại sau 10 phút", "Bỏ qua liều này", "Đóng", và `dispose()`.
     - `SimpleModeReminderScreen`: bấm "Đã uống", "Đóng", và `dispose()`.
     - `app.dart` (`_handleTakeDoseAction`): gọi `reminderSoundController?.stopAlarm()` khi người dùng bấm "Đã uống" trên thanh thông báo lúc app đang chạy.

### Lựa chọn thiết kế & phương án đã loại bỏ

- **Chọn kết hợp `ReminderSoundChannel.kt` (`MediaPlayer` + `Vibrator` với `USAGE_ALARM`) + nâng channel `_v2` thay vì chỉ dùng `FLAG_INSISTENT` của `flutter_local_notifications`**:
  - *Lý do*: Nhiều máy Android tự cắt âm notification khi `fullScreenIntent` mở Activity hoặc tắt rung notification khi bật chế độ không làm phiền/tắt rung thông báo thường; `MediaPlayer` + `Vibrator` dùng `USAGE_ALARM` trong Activity đảm bảo kêu lặp và rung đúng như đồng hồ báo thức, đồng thời kiểm soát chính xác thời điểm dừng (kể cả khi mở khóa xem chi tiết hoặc hết 5 phút).
- **Chọn `NotificationManager.activeNotifications` để tắt notification đang kêu thay vì gọi `scheduler.cancelOccurrence()`**:
  - *Lý do*: `cancelOccurrence()` hủy luôn cả `repeatNotificationIdFor` (+10 phút), vi phạm AC3/QD-20. Hủy qua `activeNotifications` chỉ dọn notification đã hiển thị trên thanh trạng thái, giữ nguyên toàn bộ lịch trong `AlarmManager`.

### Đối chiếu bất biến kiến trúc

- **Bất biến 1 (Client chỉ gọi Backend API, không Supabase key)**: Không chạm tầng mạng hay storage server.
- **Bất biến 5 (Ghi nhận liều idempotent)**: Hết 5 phút chỉ gọi `stop()`, tuyệt đối không ghi `da_uong`/`bo_lo` vào `DoseOutbox` và không can thiệp logic xác nhận liều.
- **QD-26 / NT-02**: `LockscreenPrivacyGate` giữ nguyên nội dung chung trên màn khóa, không lộ tên thuốc hay liều lượng.

## 1a. Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`).

| Mã & quy tắc nguồn | Trạng thái nguồn | AC | Bước checklist | Test phủ |
|---|---|---|---|---|
| **QD-26** (Mục 6.1): Màn hình khóa chỉ hiện nội dung chung (NT-02); muốn tắt tiếng nhắc uống thuốc phải chọn riêng (không bị tắt bởi cài đặt phụ); không phát lại nhắc đã hết hạn. | ✅ | AC1, AC2, AC5, AC7 | P1, P2, P3, P4, P5, P6, P7 | `reminder_sound_catalog_test.dart`, `reminder_notification_scheduler_test.dart`, `reminder_alarm_controller_test.dart`, `reminder_alarm_widget_test.dart` |
| **QD-20** (Mục 6.1): Tự nhắc lại một lần sau 10 phút cho liều chưa xác nhận/chưa hủy (khi bật `repeatIfMissed`). | ✅ | AC3 | P1, P4, P5, P6 | `reminder_alarm_controller_test.dart` (timeout 5 phút không ghi liều, không gọi `cancelOccurrence`), `reminder_alarm_widget_test.dart` |
| **C-06** (Mục 6.3): Kiểm thử đầy đủ thông báo trên Android; chấp nhận giảm phạm vi iOS. | ☑️ | AC1–AC8 | P1–P9 | Toàn bộ unit/widget test + kiểm thử thủ công Android thật |

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`, Mục 6.1 & 6.3) | QD-20 (✅), QD-26 (✅), C-06 (☑️) khớp hoàn toàn với `01-requirement.md`; không có mâu thuẫn hay điểm cần reopen `01`. |
| `frontend/mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/ReminderSoundChannel.kt` | Đang có `MethodChannel` `vn.drugtime.drugtime_mobile/reminder_sound`, chỉ phát 1 lượt `USAGE_NOTIFICATION`, chưa có `Vibrator`, chưa có loop, chưa có timeout 5 phút. |
| `frontend/mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/MainActivity.kt` | `onDestroy()` đã gọi `reminderSound?.stop()`; khởi động lạnh chạy entrypoint `reminderMain` và bật `setShowWhenLocked`/`setTurnScreenOn`. Không cần sửa file này. |
| `frontend/mobile/lib/core/notification/reminder_sound.dart` | `channelId` đang dùng `_v1` / `reminderChannelId`; `channelFor()` để `vibrationPattern: null` và mặc định `AudioAttributesUsage.notification`. |
| `frontend/mobile/lib/core/notification/notification_service.dart` | `reminderChannelId = 'drugtime_reminder_channel'`; `init()` tạo channel mặc định không có `vibrationPattern` và `audioAttributesUsage`. |
| `frontend/mobile/lib/core/notification/reminder_notification_scheduler.dart` | `_notificationDetails` thiếu `vibrationPattern`, `audioAttributesUsage`, `timeoutAfter`, `additionalFlags`. |
| `frontend/mobile/lib/core/notification/reminder_sound_native.dart` | Interface `ReminderSoundNative` và `MethodChannelReminderSoundNative` dễ mở rộng thêm `startAlarm` và `stopAlarm`. |
| `frontend/mobile/lib/core/notification/reminder_sound_controller.dart` | Đang giữ `_native` (private) và xóa 2 channel khi xóa âm custom; có thể lộ `native` và `stopAlarm()` để tái sử dụng trong `app.dart` và `reminder_launch_app.dart` mà không đổi `main.dart`. |
| `frontend/mobile/lib/features/reminder/domain/entities/dose_reminder.dart` | `DoseReminderRouteArguments` là nơi truyền dependency vào màn nhắc; thêm trường tùy chọn `alarm` giữ tương thích ngược 100% với test cũ. |
| `frontend/mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` | Bọc cả `DoseReminderScreen` và `SimpleModeReminderScreen` ở cả cold start (`reminder_launch_app.dart`) và warm start (`router.dart`). |
| `frontend/mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart` | Có các điểm tương tác rõ ràng: `_confirmItem`, `handleConfirm`, `_snooze`, `_skip`, `_closeConfirmed`, `dispose()`. |
| `frontend/mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` | Có các điểm tương tác rõ ràng: `_confirm`, nút "Đóng", `dispose()`. |
| `frontend/mobile/lib/app/reminder_launch_app.dart` | Đã nạp sẵn `preferences` và `sounds` trước `runApp`; sẵn sàng khởi tạo `ReminderAlarmController`. |
| `frontend/mobile/lib/app/app.dart` | `_activateReminders` đang nạp `reminderSoundController.load()` trước `notificationPreferencesController.load()`; `_reminderArguments` và `_handleTakeDoseAction` là 2 điểm nối warm start và nút "Đã uống" trên thông báo. |
| `frontend/mobile/test/core/notification/reminder_sound_catalog_test.dart`, `reminder_sound_controller_test.dart`, `profile_widget_helpers.dart` | Các test cũ đang kiểm tra chuỗi `channelId` `_v1` và `FakeReminderSoundNative` triển khai `ReminderSoundNative` → cần cập nhật đồng bộ. |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule; được dùng glob, ví dụ `src/<module>/auth/**`. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| `frontend` | `mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/ReminderSoundChannel.kt` | Sửa | Thêm `startAlarm` (loop `MediaPlayer` `USAGE_ALARM`, fallback AC7, rung lặp `Vibrator`/`VibratorManager` `USAGE_ALARM`, tắt notification đang kêu, timeout 5 phút) và `stopAlarm` |
| `frontend` | `mobile/lib/core/notification/reminder_sound.dart` | Sửa | Thêm `defaultVibrationPattern`, nâng `channelId` lên `_v2`, cấu hình `vibrationPattern` và `AudioAttributesUsage.alarm` cho `channelFor()` |
| `frontend` | `mobile/lib/core/notification/notification_service.dart` | Sửa | Đổi `reminderChannelId` sang `drugtime_reminder_channel_v2`, truyền `vibrationPattern` và `AudioAttributesUsage.alarm` khi tạo channel mặc định |
| `frontend` | `mobile/lib/core/notification/reminder_notification_scheduler.dart` | Sửa | Cấu hình `vibrationPattern`, `audioAttributesUsage: AudioAttributesUsage.alarm`, `timeoutAfter: 300000`, `additionalFlags` (`FLAG_INSISTENT`) trong `_notificationDetails` |
| `frontend` | `mobile/lib/core/notification/reminder_sound_native.dart` | Sửa | Thêm `startAlarm` và `stopAlarm` vào `ReminderSoundNative` và `MethodChannelReminderSoundNative` |
| `frontend` | `mobile/lib/core/notification/reminder_alarm_controller.dart` | Thêm | Bộ điều khiển vòng đời báo thức toàn màn hình (start 1 lần, timer tự dừng 5 phút, fallback AC7, bỏ qua `sender != null` AC8, tôn trọng `silent` & `vibrate`) |
| `frontend` | `mobile/lib/core/notification/reminder_sound_controller.dart` | Sửa | Lộ getter `native`, thêm `stopAlarm()`, dọn thêm channel cũ khi xóa âm tùy chỉnh |
| `frontend` | `mobile/lib/features/reminder/domain/entities/dose_reminder.dart` | Sửa | Thêm trường tùy chọn `alarm` (`ReminderAlarmController?`) vào `DoseReminderRouteArguments` |
| `frontend` | `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` | Sửa | Khởi chạy `alarm.start` khi mở màn, dừng ngay khi bấm "Đã uống", mở khóa (Q2-A), hoặc `dispose()` |
| `frontend` | `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart` | Sửa | Khởi chạy `alarm.start` (idempotent), dừng ngay khi xác nhận, hoãn 10 phút, bỏ qua, đóng, hoặc `dispose()` |
| `frontend` | `mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` | Sửa | Khởi chạy `alarm.start` (idempotent), dừng ngay khi xác nhận, đóng, hoặc `dispose()` |
| `frontend` | `mobile/lib/app/reminder_launch_app.dart` | Sửa | Gắn `ReminderAlarmController` vào `DoseReminderRouteArguments` khi khởi động lạnh từ thông báo |
| `frontend` | `mobile/lib/app/app.dart` | Sửa | Đổi thứ tự nạp preferences trước sound trong `_activateReminders`, gắn `ReminderAlarmController` ở `_reminderArguments`, dừng báo thức ở `_handleTakeDoseAction` |
| `frontend` | `mobile/test/features/profile/profile_widget_helpers.dart` | Sửa | Bổ sung `startAlarm` và `stopAlarm` cho `FakeReminderSoundNative` |
| `frontend` | `mobile/test/core/notification/reminder_alarm_controller_test.dart` | Thêm | Unit test đầy đủ cho `ReminderAlarmController` (AC1–AC8) |
| `frontend` | `mobile/test/features/reminder/reminder_alarm_widget_test.dart` | Thêm | Widget test tích hợp báo thức trên `LockscreenPrivacyGate`, `DoseReminderScreen`, `SimpleModeReminderScreen` (AC1, AC2, AC3, AC8, Q1-A, Q2-A) |
| `frontend` | `mobile/test/core/notification/reminder_sound_catalog_test.dart` | Sửa | Cập nhật kỳ vọng `channelId` `_v2` và kiểm tra `vibrationPattern` + `AudioAttributesUsage.alarm` (AC4, AC5) |
| `frontend` | `mobile/test/core/notification/notification_service_test.dart` | Sửa | Cập nhật kỳ vọng `reminderChannelId` `_v2` và kiểm tra `vibrationPattern` + `AudioAttributesUsage.alarm` |
| `frontend` | `mobile/test/core/notification/reminder_notification_scheduler_test.dart` | Sửa | Cập nhật kỳ vọng `channelId` `_v2` và bổ sung test `vibrationPattern`, `audioAttributesUsage`, `timeoutAfter`, `FLAG_INSISTENT` (AC3–AC6) |
| `frontend` | `mobile/test/core/notification/reminder_sound_controller_test.dart` | Sửa | Cập nhật kỳ vọng `channelId` `_v2` và kiểm tra dọn channel khi xóa âm tùy chỉnh |
| `frontend` | `mobile/test/core/notification/reminder_sync_coordinator_test.dart` | Sửa | Cập nhật kỳ vọng `channelId` sang `drugtime_reminder_chime_v2` |

## 4. Checklist

- [ ] P1 [frontend] Triển khai `startAlarm` (loop `MediaPlayer` `USAGE_ALARM`, fallback AC7, rung lặp `Vibrator`/`VibratorManager` `USAGE_ALARM`, hủy active notification `drugtime_reminder_*`, timeout 5 phút) và `stopAlarm` trong Android native — file: `mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/ReminderSoundChannel.kt` — AC: AC1, AC2, AC3, AC4, AC5, AC6, AC7 — xong khi: biên dịch Kotlin sạch (hoặc không có lỗi cú pháp/API level) và `stop()` dọn cả preview lẫn alarm.
- [ ] P2 [frontend] Nâng cấp cấu hình channel & notification Android (`defaultVibrationPattern`, `channelId` `_v2`, `AudioAttributesUsage.alarm`, `timeoutAfter: 300000`, `FLAG_INSISTENT`) — file: `mobile/lib/core/notification/reminder_sound.dart`, `mobile/lib/core/notification/notification_service.dart`, `mobile/lib/core/notification/reminder_notification_scheduler.dart` — AC: AC3, AC4, AC5, AC6 — xong khi: `flutter test test/core/notification/reminder_sound_catalog_test.dart test/core/notification/notification_service_test.dart test/core/notification/reminder_notification_scheduler_test.dart` pass sau khi cập nhật test ở P8.
- [ ] P3 [frontend] Mở rộng `ReminderSoundNative` với `startAlarm`/`stopAlarm` và cập nhật `ReminderSoundController` (`native`, `stopAlarm()`, xóa channel cũ) — file: `mobile/lib/core/notification/reminder_sound_native.dart`, `mobile/lib/core/notification/reminder_sound_controller.dart` — AC: AC1, AC2, AC4, AC5 — xong khi: các tham số `raw`, `uri`, `playSound`, `vibrate`, `maxDurationMs` khớp 1-1 với `ReminderSoundChannel.kt`.
- [ ] P4 [frontend] Tạo `ReminderAlarmController` quản lý vòng đời phát lặp 5 phút, guard start 1 lần, fallback AC7, bỏ qua lời nhắc người thân AC8, tôn trọng `silent`/`vibrate` — file: `mobile/lib/core/notification/reminder_alarm_controller.dart` — AC: AC1, AC2, AC3, AC4, AC5, AC6, AC7, AC8 — xong khi: `flutter test test/core/notification/reminder_alarm_controller_test.dart` pass 100%.
- [ ] P5 [frontend] Nối `ReminderAlarmController` vào `DoseReminderRouteArguments`, `LockscreenPrivacyGate`, `DoseReminderScreen`, và `SimpleModeReminderScreen` (start khi mở, stop ngay khi tương tác/mở khóa/dispose) — file: `mobile/lib/features/reminder/domain/entities/dose_reminder.dart`, `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart`, `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart`, `mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` — AC: AC1, AC2, AC3, AC8 — xong khi: `flutter test test/features/reminder/reminder_alarm_widget_test.dart` pass 100%.
- [ ] P6 [frontend] Nối `ReminderAlarmController` vào luồng khởi động lạnh (`reminder_launch_app.dart`) và khởi động ấm (`app.dart`), sửa thứ tự nạp preferences trước sound trong `_activateReminders`, dừng báo thức trong `_handleTakeDoseAction` — file: `mobile/lib/app/reminder_launch_app.dart`, `mobile/lib/app/app.dart` — AC: AC1, AC2, AC4, AC5 — xong khi: `flutter test test/app/reminder_launch_app_test.dart test/app/reminder_launch_test.dart test/app/reminder_wiring_test.dart` pass.
- [ ] P7 [frontend] Viết mới unit test `reminder_alarm_controller_test.dart` và widget test `reminder_alarm_widget_test.dart`, cập nhật `FakeReminderSoundNative` — file: `mobile/test/features/profile/profile_widget_helpers.dart`, `mobile/test/core/notification/reminder_alarm_controller_test.dart`, `mobile/test/features/reminder/reminder_alarm_widget_test.dart` — AC: AC1, AC2, AC3, AC4, AC5, AC6, AC7, AC8 — xong khi: toàn bộ test mới pass.
- [ ] P8 [frontend] Cập nhật các unit test thông báo/channel hiện có theo `_v2` và thêm assertion kiểm tra `vibrationPattern`, `AudioAttributesUsage.alarm`, `timeoutAfter`, `FLAG_INSISTENT` — file: `mobile/test/core/notification/reminder_sound_catalog_test.dart`, `mobile/test/core/notification/notification_service_test.dart`, `mobile/test/core/notification/reminder_notification_scheduler_test.dart`, `mobile/test/core/notification/reminder_sound_controller_test.dart`, `mobile/test/core/notification/reminder_sync_coordinator_test.dart` — AC: AC3, AC4, AC5, AC6 — xong khi: `cd frontend/mobile && flutter test` pass toàn bộ bộ test.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `reminder_alarm_controller_test.dart`: khởi chạy báo thức với âm `builtin` (`chime`/`urgent`), `system`, `custom` truyền đúng `sound`, `vibrate`, `maxDuration = 5 phút` | AC1, AC4 | `frontend` |
| `reminder_alarm_controller_test.dart`: gọi `stop()` dừng ngay native `stopAlarm()` và hủy timer 5 phút (không gọi `stopAlarm()` lần 2 khi hết 5 phút) | AC2 | `frontend` |
| `reminder_alarm_controller_test.dart`: dùng `fakeAsync` chạy 4m59s vẫn đang kêu (`isRinging == true`), tới đúng 5m00s tự động gọi `stopAlarm()` và `isRinging == false` | AC3 | `frontend` |
| `reminder_alarm_controller_test.dart`: `vibrate: false` truyền `vibrate = false`; `silent` + `vibrate: true` gọi `startAlarm(sound: silent, vibrate: true)`; `silent` + `vibrate: false` không gọi `startAlarm` | AC5, AC6 | `frontend` |
| `reminder_alarm_controller_test.dart`: `native.startAlarm` ném lỗi với âm `custom` → tự động fallback gọi lại với `ReminderSounds.fallback`; nếu fallback cũng lỗi vẫn không crash | AC7 | `frontend` |
| `reminder_alarm_controller_test.dart`: `isManualCaregiverReminder: true` không gọi `startAlarm` | AC8 | `frontend` |
| `reminder_alarm_controller_test.dart`: guard start 1 lần — sau khi đã `start` rồi `stop`, gọi `start` lại trên cùng controller không phát lại (phục vụ mở khóa từ `LockscreenPrivacyGate`) | AC2 | `frontend` |
| `reminder_alarm_widget_test.dart`: `LockscreenPrivacyGate` (đang khóa) mở → phát báo thức; bấm "Đã uống" → dừng ngay; bấm mở khóa → dừng ngay và màn con không phát lại | AC1, AC2 | `frontend` |
| `reminder_alarm_widget_test.dart`: `DoseReminderScreen` và `SimpleModeReminderScreen` mở → phát báo thức; bấm "Đã uống" / "Nhắc lại sau 10 phút" / "Bỏ qua liều này" / "Đóng" / pop màn → dừng ngay | AC1, AC2 | `frontend` |
| `reminder_alarm_widget_test.dart`: `DoseReminderScreen` để yên đủ 5 phút → báo thức tự dừng, màn nhắc vẫn hiển thị (Q1-A), outbox không có bản ghi mới, scheduler không hủy nhắc lại | AC3 | `frontend` |
| `reminder_alarm_widget_test.dart`: `DoseReminderScreen` với `sender != null` không kích hoạt báo thức | AC8 | `frontend` |
| `reminder_sound_catalog_test.dart` & `notification_service_test.dart`: channel `_v2` có `vibrationPattern` tường minh khi `vibrate: true`, `null` khi `vibrate: false`, và `AudioAttributesUsage.alarm` | AC4, AC5 | `frontend` |
| `reminder_notification_scheduler_test.dart`: `_notificationDetails` có `vibrationPattern` theo `vibrate`, `AudioAttributesUsage.alarm`, `timeoutAfter == 300000`, `additionalFlags == [4]` (`FLAG_INSISTENT`) khi có tiếng hoặc rung | AC3, AC4, AC5, AC6 | `frontend` |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| Không có test tích hợp backend/E2E (`tests/`, `backend/tests/integration`) | Không chạm backend/API/DB | Task chỉ sửa ứng dụng Flutter/Android cục bộ. |
| Kiểm thử thủ công trên thiết bị Android thật (giai đoạn `test`): (1) mở màn khóa lúc đến giờ uống thuốc với âm có sẵn/custom + `vibrate: true` nghe lặp và rung liên tục, không bị chồng 2 nguồn âm; (2) để yên 5 phút tự tắt tiếng & rung; (3) tắt `vibrate` xác nhận không rung; (4) chọn `Im lặng (chỉ rung)` xác nhận chỉ rung không tiếng; (5) bấm "Đã uống" / mở khóa / "Nhắc lại sau 10 phút" dừng ngay lập tức | AC1, AC2, AC3, AC4, AC5 | Ghi kết quả xác minh vào `05-test-report.md` (theo C-06). |

## 6. Migration

Không có.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| superproject (`.`) | `feat/adhoc-20261213-reminder-sound-loop-vibration` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` |

*Lưu ý*: Hiện tại cả superproject và `frontend` đang ở nhánh `feat/adhoc-20261212-ios-camera-ready`. Trước khi bắt đầu sửa code ở giai đoạn `implement`, cần xác nhận với người dùng việc tách nhánh `feat/adhoc-20261213-reminder-sound-loop-vibration` (hoặc tiếp tục trên nhánh hiện tại nếu người dùng muốn gộp) theo `wf-git`.

## 8. Rủi ro

- **Phát chồng 2 nguồn âm thanh (Notification `FLAG_INSISTENT` vs Native `MediaPlayer`)**:
  - *Giảm thiểu*: `ReminderSoundChannel.startAlarm` hủy ngay các active notification thuộc kênh `drugtime_reminder_*` qua `NotificationManager.activeNotifications` trước khi chạy `MediaPlayer`, không chạm tới `AlarmManager` hay `family_alerts`.
- **Android 8+ không cập nhật cấu hình rung của `NotificationChannel` cũ**:
  - *Giảm thiểu*: Nâng toàn bộ `channelId` lên `_v2` để Android tạo kênh mới có `vibrationPattern` tường minh và `AudioAttributesUsage.alarm`.
- **Thiết bị tắt rung thông báo thường hoặc bật DND chặn rung**:
  - *Giảm thiểu*: Dùng `VibrationAttributes.USAGE_ALARM` (API 33+) / `AudioAttributes.USAGE_ALARM` (API 26–32) cho cả `Vibrator` lẫn `MediaPlayer` và `AndroidNotificationChannel`.
- **Âm tùy chỉnh (`custom`) bị xóa từ bên ngoài hoặc lỗi giải mã `MediaPlayer`**:
  - *Giảm thiểu*: Bọc `try/catch` ở cả Kotlin `ReminderSoundChannel.kt` (fallback sang `raw/reminder_chime` → `TYPE_ALARM`) và Dart `ReminderAlarmController` (fallback sang `ReminderSounds.fallback`), đảm bảo màn nhắc không bao giờ crash.
- **Rò rỉ `MediaPlayer` hoặc rung kẹt khi Activity bị đóng đột ngột**:
  - *Giảm thiểu*: Đặt timeout an toàn 5 phút ngay trên `Handler` phía Kotlin, gọi `stopAlarm()` trong `dispose()` ở cả 3 màn nhắc và trong `MainActivity.onDestroy()` (thông qua `reminderSound?.stop()`).

## 9. Câu hỏi mở

Không có câu hỏi chặn mới. Kế hoạch áp dụng giả định mặc định đã được phê duyệt ở `01-requirement.md`:
- **Q1 → A**: Hết 5 phút chỉ tự tắt âm thanh và rung, giữ nguyên màn nhắc (không tự đóng, không ghi nhận bỏ lỡ).
- **Q2 → A**: Dừng âm thanh và rung ngay khi người dùng chạm nút trên màn khóa hoặc mở khóa vào màn chi tiết.

## 10. Phát sinh

- Workspace hiện có 4 file không thuộc task (đã ghi nhận từ `01-requirement.md`): `Team1_DTU.zip` và 3 file `.pyc` trong `tests/**/__pycache__/`.
- Nhánh git hiện tại của superproject và `frontend` là `feat/adhoc-20261212-ios-camera-ready` (cần xử lý nhánh trước khi sửa code ở bước `implement`).

## Bước tiếp theo

- Đang chờ: người duyệt kiểm tra và phê duyệt giai đoạn `plan`.
- Việc cần làm: người duyệt đọc `work/adhoc-20261213-reminder-sound-loop-vibration/03-plan.md`, sau đó chạy `python .agents/scripts/gate.py approve adhoc-20261213-reminder-sound-loop-vibration plan`.
- Cập nhật lần cuối: 2026-12-13 08:33, Antigravity
