---
task: adhoc-20261213-reminder-sound-loop-vibration
stage: implement
owner: phucnguyenngoc
started_at: 2026-12-13 08:38
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-13 09:10 +0700
content_hash: sha256:85af3f1077cdbd3a
inputs:
  01-requirement.md: sha256:b30b768709354097
  03-plan.md: sha256:0f3d6abcd4682c62
---

# adhoc-20261213-reminder-sound-loop-vibration · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `cd frontend/mobile/android && .\gradlew.bat :app:compileDebugKotlin` — BUILD SUCCESSFUL (0 lỗi, 0 cảnh báo ở `:app:compileDebugKotlin`) | `evidence/implement-P1.log` |
| P2 | xong | `cd frontend/mobile && flutter test ...` — pass (đã xác minh trong bộ test mục tiêu và full test) | `evidence/implement-final-frontend.log` |
| P3 | xong | `cd frontend/mobile && flutter analyze` — No issues found! | `evidence/implement-analyze.log` |
| P4 | xong | `cd frontend/mobile && flutter test test/core/notification/reminder_alarm_controller_test.dart ...` — 9/9 pass | `evidence/implement-P4-P5-P7.log` |
| P5 | xong | `cd frontend/mobile && flutter test test/features/reminder/reminder_alarm_widget_test.dart ...` — 7/7 pass | `evidence/implement-P4-P5-P7.log` |
| P6 | xong | `cd frontend/mobile && flutter test test/app/reminder_launch_app_test.dart test/app/reminder_launch_test.dart test/app/reminder_wiring_test.dart` — pass (trong full suite 2361 pass) | `evidence/implement-final-frontend.log` |
| P7 | xong | `cd frontend/mobile && flutter test test/core/notification/reminder_alarm_controller_test.dart test/features/reminder/reminder_alarm_widget_test.dart` — 16/16 pass | `evidence/implement-P4-P5-P7.log` |
| P8 | xong | `cd frontend/mobile && flutter test` — 2361 pass, 0 fail, 2 skip | `evidence/implement-final-frontend.log` |

### Truy vết quyết định nghiệp vụ & AC đã thực hiện

- **QD-26 (✅) / AC1, AC2, AC5, AC7**: Phát lặp báo thức dùng `USAGE_ALARM`, tôn trọng tùy chọn rung và âm thanh (`builtin`/`system`/`custom`/`silent`), fallback về `reminder_chime` / `TYPE_ALARM` khi lỗi, giữ nguyên nội dung chung trên màn khóa (`LockscreenPrivacyGate`). Bằng chứng: `evidence/implement-P1.log`, `evidence/implement-P4-P5-P7.log`, `evidence/implement-final-frontend.log`.
- **QD-20 (✅) / AC3**: Tự dừng âm và rung sau đúng 5 phút (300s) ở cả Dart (`Timer`) và Android native (`Handler.postDelayed`); không tự ghi liều vào outbox và không hủy lượt nhắc lại +10 phút (`NotificationManager.activeNotifications` chỉ dọn notification đang hiện, không chạm `AlarmManager`). Bằng chứng: `evidence/implement-P4-P5-P7.log`.
- **C-06 (☑️) / AC1–AC8**: Toàn bộ thay đổi nhắm Android (kênh `_v2` có `vibrationPattern`, `FLAG_INSISTENT`, `timeoutAfter`, `Vibrator`/`VibratorManager` `USAGE_ALARM`, `MediaPlayer` loop `USAGE_ALARM`), không làm ảnh hưởng các test hiện có.

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/ReminderSoundChannel.kt` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/core/notification/reminder_sound.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/core/notification/notification_service.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/core/notification/reminder_notification_scheduler.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/core/notification/reminder_sound_native.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/core/notification/reminder_alarm_controller.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/core/notification/reminder_sound_controller.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/features/reminder/domain/entities/dose_reminder.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/app/reminder_launch_app.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/lib/app/app.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/features/profile/profile_widget_helpers.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/core/notification/reminder_alarm_controller_test.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/features/reminder/reminder_alarm_widget_test.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/core/notification/reminder_sound_catalog_test.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/core/notification/notification_service_test.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/core/notification/reminder_notification_scheduler_test.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/core/notification/reminder_sound_controller_test.dart` |
| `frontend` | `feat/adhoc-20261213-reminder-sound-loop-vibration` | `mobile/test/core/notification/reminder_sync_coordinator_test.dart` |

Kết quả `python .agents/scripts/scope.py adhoc-20261213-reminder-sound-loop-vibration --stage implement`: toàn bộ 21 file do task tạo/sửa đều `[OK]`; báo `[NGOÀI]` chỉ gồm 4 file untracked có sẵn trước phiên (`Team1_DTU.zip`, 3 file `.pyc` trong `tests/`) và các file từ 2 commit chưa merge lên `main` của nhánh `feat/adhoc-20261212-ios-camera-ready` (xem mục Phát sinh) — log: `evidence/implement-scope.log`

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| `frontend` | `cd frontend/mobile && flutter analyze` | 0 issues | `evidence/implement-analyze.log` |
| `frontend` | `cd frontend/mobile && flutter test test/core/notification/reminder_alarm_controller_test.dart test/features/reminder/reminder_alarm_widget_test.dart` | 16 pass / 0 fail / 0 skip | `evidence/implement-P4-P5-P7.log` |
| `frontend` | `cd frontend/mobile && flutter test` | 2361 pass / 0 fail / 2 skip | `evidence/implement-final-frontend.log` |
| `frontend` | `cd frontend/mobile/android && .\gradlew.bat :app:compileDebugKotlin` | BUILD SUCCESSFUL | `evidence/implement-P1.log` |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- `ReminderSoundChannel.kt` hủy các thông báo đang hiển thị thuộc kênh `drugtime_reminder_*` qua `NotificationManager.activeNotifications` ngay khi `startAlarm` chạy để tránh phát chồng âm với `FLAG_INSISTENT`, đồng thời giữ nguyên lịch trong `AlarmManager` (bao gồm lượt nhắc lại +10 phút).
- `ReminderAlarmController` có guard `_started` dùng một lần: khi người dùng mở khóa từ `LockscreenPrivacyGate` (dừng chuông theo Q2-A), `DoseReminderScreen` / `SimpleModeReminderScreen` gắn vào sau sẽ không tự bật lại chuông.
- Toàn bộ kênh thông báo nhắc thuốc đã nâng lên hậu tố `_v2` với `vibrationPattern` tường minh và `AudioAttributesUsage.alarm` để Android 8+ tạo lại kênh có rung.

## 6. Phát sinh

- Nhánh `feat/adhoc-20261213-reminder-sound-loop-vibration` được tạo từ HEAD của `feat/adhoc-20261212-ios-camera-ready` (đang có 2 commit chưa merge lên `main`). Do `scope.py` so diff với `main`, các file thuộc nhánh trước (`frontend/.github/...`, `frontend/mobile/ios/...`, `work/adhoc-20261212-ios-unsigned-ipa-ci/...`) và 4 file untracked có sẵn (`Team1_DTU.zip`, 3 file `.pyc` trong `tests/`) bị liệt kê `[NGOÀI]`. Toàn bộ 21 file thực sự thay đổi của task đều `[OK]`.

## Bước tiếp theo

- Đang chờ: người duyệt kiểm tra `04-impl-notes.md` và phê duyệt giai đoạn `implement`.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261213-reminder-sound-loop-vibration implement`, sau đó tiếp tục giai đoạn `test` (kèm kiểm thử thực tế trên thiết bị Android và dựng bộ test case Excel).
- Cập nhật lần cuối: 2026-12-13 08:56, Antigravity
