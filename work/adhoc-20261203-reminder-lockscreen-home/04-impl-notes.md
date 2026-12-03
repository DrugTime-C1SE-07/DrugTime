---
task: adhoc-20261203-reminder-lockscreen-home
stage: implement
owner: Ngọc Việt
started_at: 2026-12-03 16:10
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-03 16:36 +0700
content_hash: sha256:7eec032b53382177
inputs:
  01-requirement.md: sha256:449ac5ce369a8364
  03-plan.md: sha256:3f8b3cf3f0830c64
---

# adhoc-20261203-reminder-lockscreen-home · Implement

Code sửa trong worktree `D:\Captone\DrugTime\.claude\worktrees\redis-cache-contents-34de86`, submodule `frontend`, nhánh `fix/adhoc-20261203-reminder-lockscreen-home`. Chưa commit.

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `flutter test -r expanded` (baseline): +2068 ~2, 0 fail | `evidence/implement-baseline.log`, `evidence/implement-baseline-failures.txt` (rỗng) |
| P2 | xong | `pending_reminder_group_test` 5 pass; `notification_navigation_flow_test` pass như baseline | `evidence/implement-P2-P5.log`, `evidence/implement-P2-P4.log` |
| P3 | xong | `reminder_launch_test` ca khởi động lạnh: fail trước khi sửa (Trang chủ hiện trước màn nhắc), pass sau | trước: `evidence/implement-P3-regression-before.log`; sau: `evidence/implement-P2-P4.log` |
| P4 | xong | Route nhắc không hiệu ứng, `initialLocked`; ca chạm khi app nền: không vòng xoay, không animation | `evidence/implement-P2-P4.log` |
| P5 | xong | `lockscreen_privacy_gate_test`: `initialLocked` bỏ qua kiểm tra nền tảng; trạng thái chờ không vòng xoay | `evidence/implement-P5-P11.log` |
| P6 | xong | `home_schedule_controller_test` + `home_screen_test` nhóm AC2: fail trước, pass sau | trước: `evidence/implement-P6-P7-regression-before.log`, `evidence/implement-P6-widget-regression-before.log`; sau: `evidence/implement-P6-P7-controllers.log` |
| P7 | xong (một phần không cần) | `profile_controller_test` nhóm AC2: fail trước, pass sau. `AdherenceHistoryController` không sửa (xem Phát sinh) | như P6 |
| P8 | xong | `home_consent_retry_test`: AC3a, AC3b fail trước; AC3c pass cả trước và sau; 3/3 pass sau | trước: `evidence/implement-P8-regression-before.log`; sau: `evidence/implement-P8.log` |
| P9 | xong | `flutter build apk --debug` thành công (MainActivity.kt biên dịch) | `evidence/implement-P9-build-apk.log` |
| P10 | xong | Router truyền `arguments` vào gate; `flutter analyze` sạch | `evidence/implement-final-analyze.log` |
| P11 | xong | `lockscreen_privacy_gate_test` nhóm AC4/AC4b/AC4c/AC1b: 5 pass | `evidence/implement-P5-P11.log` |
| P12 | xong | AC5: Simple Mode 1 và 2 thuốc fail trước (không tự đóng), pass sau; màn thường đóng ở mốc 5 giây; mọi độ trễ ≤ 5 giây | trước: `evidence/implement-P12-regression-before.log`; sau: `evidence/implement-P12.log` |
| P13 | xong | `reminder_action_background_test`: không biên dịch được trước (chưa có hàm), 5 pass sau | trước: `evidence/implement-P13-regression-before.log`; sau: `evidence/implement-P13-P14.log` |
| P14 | xong | Gọi hai lần và gọi sau `confirmAll` trên SQLite ffi: mỗi liều một bản ghi | `evidence/implement-P13-P14.log` |
| P15 | xong một phần | Thiếu test "handler nền được truyền vào `initialize`" (xem Phát sinh, Q-I1). Test scheduler AC6d fail trước, pass sau; test thư mục `core/notification`, `features/reminder`, `app`: 264 pass | trước: `evidence/implement-P15-regression-before.log`; sau: `evidence/implement-P15.log` |
| P16 | xong | `dart format` 26 file, `flutter analyze` sạch, toàn bộ test: +2102 ~2, 0 fail (baseline +2068 ~2, 0 fail; thêm 34 test); scope OK | `evidence/implement-final-frontend.log`, `evidence/implement-scope-worktree.log` |
| P17 | chưa làm | Kiểm thủ công trên máy thật: người dùng làm | — |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| frontend | `fix/adhoc-20261203-reminder-lockscreen-home` | `mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/MainActivity.kt` |
| frontend | như trên | `mobile/lib/app/app.dart`, `mobile/lib/app/router.dart` |
| frontend | như trên | `mobile/lib/core/notification/notification_service.dart`, `mobile/lib/core/notification/reminder_notification_scheduler.dart`, `mobile/lib/core/notification/reminder_action_background.dart` (mới) |
| frontend | như trên | `mobile/lib/core/platform/keyguard_service.dart` |
| frontend | như trên | `mobile/lib/features/home/presentation/home_schedule_controller.dart`, `mobile/lib/features/home/presentation/home_screen.dart` |
| frontend | như trên | `mobile/lib/features/profile/presentation/state/profile_controller.dart` |
| frontend | như trên | `mobile/lib/features/reminder/data/pending_reminder_group.dart` (mới), `mobile/lib/features/reminder/domain/entities/dose_reminder.dart`, `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart`, `mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` |
| frontend | như trên | `mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` |
| frontend | như trên | Test: `mobile/test/app/home_consent_retry_test.dart` (mới), `mobile/test/app/reminder_launch_test.dart` (mới), `mobile/test/core/notification/reminder_action_background_test.dart` (mới), `mobile/test/core/notification/reminder_notification_scheduler_test.dart`, `mobile/test/features/home/home_schedule_controller_test.dart`, `mobile/test/features/home/home_screen_test.dart`, `mobile/test/features/profile/profile_controller_test.dart`, `mobile/test/features/reminder/dose_reminder_screen_test.dart`, `mobile/test/features/reminder/lockscreen_privacy_gate_test.dart`, `mobile/test/features/reminder/notification_navigation_flow_test.dart`, `mobile/test/features/reminder/pending_reminder_group_test.dart` (mới), `mobile/test/features/simple_mode/simple_mode_flow_test.dart` |

Kết quả `scope.py --stage implement`:

- Chạy với `AGENTS_ROOT` là worktree (nơi có code của task): OK, mọi thay đổi nằm trong phạm vi. Log: `evidence/implement-scope-worktree.log`.
- Chạy ở `D:\Captone\DrugTime` (checkout chính): báo 2 file `[NGOÀI]` (`.agents/core.md`, `AGENTS.md`). Đây là thay đổi có sẵn của checkout chính, không thuộc task; file code của task hiện `[CHƯA SỬA]` vì checkout chính không chứa worktree. Log: `evidence/implement-scope.log`.

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| frontend | `cd frontend/mobile && flutter test -r expanded` | +2102 ~2, 0 fail (baseline +2068 ~2, 0 fail; thêm 34 test) | `evidence/implement-final-frontend.log` |
| frontend | `flutter analyze` | No issues found | `evidence/implement-final-analyze.log` |
| frontend | `flutter build apk --debug` | Built `app-debug.apk` | `evidence/implement-P9-build-apk.log` |

Test hồi quy (fail trước, pass sau): P3 (AC1), P6/P7 (AC2), P8 (AC3a, AC3b), P12 (AC5 Simple Mode), P13 (AC6a–c), P15 (AC6d). Cách làm: lưu diff file sửa, `git checkout` file đó, chạy test, lưu log `*-regression-before.log`, rồi `git apply` lại.

Truy vết quy tắc nghiệp vụ:

| Quy tắc | AC | Test |
|---|---|---|
| QD-26: màn khóa chỉ nội dung chung | AC4b, AC6d | `lockscreen_privacy_gate_test` "locked view shows no medication name…", `reminder_notification_scheduler_test` "AC6d…" |
| Bất biến 2/4: server PEP quyết định quyền | AC3a–c | `home_consent_retry_test` (AC3c: không có `health_data` thì không gọi lịch sử) |
| Bất biến 5: ghi liều idempotent | AC4, AC6b | `reminder_action_background_test` "twice…", "after confirmAll…" |
| Bất biến 7: giờ Asia/Ho_Chi_Minh | AC1, AC6a | `pending_reminder_group_test` "groups every schedule at the same Vietnam time" |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test (task size L).

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- B1: app khởi động lạnh từ thông báo dựng sẵn route nhắc trong `onGenerateInitialRoutes` (Trang chủ nằm dưới), không còn push sau khung hình đầu. Route nhắc dùng `_InstantRoute` (không hiệu ứng). Trạng thái khóa máy đọc trước khi push (`initialLocked`), nên gate không hiện vòng xoay.
- B2: `HomeScheduleController.load()` và `ProfileController.load()` không còn xóa cờ lỗi lúc bắt đầu tải; chỉ xóa khi tải thành công. Hết nhấp nháy giữa skeleton và thẻ lỗi.
- B3: consent tải lỗi (`isLoaded == false`) không còn bị coi là "không có quyền"; Trang chủ thử tải lại consent khi kéo tải lại và khi `resumed`. Quyền thật vẫn do PEP server quyết định ở mỗi request.
- B4: trên màn khóa, nút "Đã uống" gọi `DoseReminderController.confirmAll()` (cả cữ), không cần mở khóa (Q2). Xong thì ăn mừng 2,6 giây, `moveTaskToBack` về màn khóa và `pop`. Thẻ che thông tin vẫn là chỗ mở khóa để xem chi tiết. Lỗi ghi: hiện câu chung, ở lại màn khóa.
- B5: `DoseReminderScreen.maxAutoCloseDelay = 5s`, assert độ trễ không vượt. Simple Mode thêm tự đóng sau `ReminderMascot.celebrateDuration`.
- B6: thông báo có nút "Đã uống" (`showsUserInterface: false`). Bấm thì `onReminderActionInBackground` chạy ở isolate nền: ghi mọi liều chưa ghi của cữ vào outbox SQLite, hủy thông báo chính và lặp, gọi `runBackgroundSync()` (task 3.19). Phiên hết hạn hoặc mất mạng: liều nằm lại outbox, app gửi khi mở. Lõi `recordTakeDoseAction` nhận phụ thuộc để test.
- Isolate nền không đóng `LocalDb`: `sqflite_sqlcipher` 3.4.1 giữ kết nối theo đường dẫn ở biến static native (`_singleInstancesByPath`), dùng chung giữa các engine; đóng ở isolate nền sẽ đóng DB của app đang chạy. Cùng cách `runBackgroundSync` (task 3.19). Dòng `close()` đã thêm rồi gỡ sau lần chạy toàn bộ test; test dùng DB giả nên không bị ảnh hưởng, đã chạy lại `reminder_action_background_test` (5 pass) và `flutter analyze` thư mục `core/notification` (sạch).
- Rủi ro mất liều im lặng: `cancelNotification: true` làm Android gỡ thông báo trước khi Dart chạy. Nếu isolate nền lỗi (plugin chưa đăng ký trong engine của flutter_local_notifications, đọc khóa SecureStorage/SQLCipher lỗi, DB bận), thông báo biến mất mà liều không được ghi; chỉ có `debugPrint` "Reminder background action failed". Task 3.19 chỉ chứng minh các plugin này chạy được dưới engine nền của FCM. Xem Q-I2.
- Isolate nền và app đang mở cùng mở DB SQLCipher: SQLite tự khóa ghi; outbox `INSERT OR IGNORE` nên không trùng. Trạng thái `_slots` của scheduler ở isolate chính có thể lệch tới lần đồng bộ lịch kế tiếp (R3 trong plan).
- `dart format` định dạng lại vài dòng có sẵn trong file đã sửa (ví dụ `reminder_notification_scheduler.dart`, `dose_reminder_screen_test.dart`); chỉ đổi xuống dòng.

## 6. Phát sinh

- P7: `AdherenceHistoryController` không cần sửa. `refresh` đã giữ dữ liệu cũ và cờ lỗi; không có test fail trước, nên không đổi file này và test của nó (hai file trong bảng plan ở trạng thái "chưa sửa").
- P15: không thêm test "registers background response handler" vào `notification_service_test.dart`. Handler nền truyền thẳng vào `FlutterLocalNotificationsPlugin.initialize` trong lớp nền tảng thật; giao diện `NotificationPlatform` không đổi nên mock không bắt được. Đăng ký được kiểm bằng `flutter analyze`, build APK, và cần kiểm thủ công ở P17.
- Plugin `flutter_local_notifications` 17.2.4 luôn chạy action `showsUserInterface: false` ở isolate nền, kể cả khi app đang mở (đọc `ActionBroadcastReceiver.onReceive`). Callback foreground `handleNotificationResponse` cho `take_dose` giữ nguyên, không ảnh hưởng.
- `scope.py` chạy ở checkout chính báo `.agents/core.md`, `AGENTS.md` ngoài phạm vi: thay đổi có sẵn của checkout chính, không phải của task.
- Baseline P1 chạy song song với vài chỉnh sửa đầu tiên; kết quả 0 fail nên không ảnh hưởng so sánh.
- Q-I1 (P15): chấp nhận thay test "registers background response handler" bằng kiểm thủ công ở P17? Mặc định của agent: chấp nhận; nếu muốn có test tự động thì phải thêm tham số handler nền vào giao diện `NotificationPlatform` (ngoài plan đã duyệt).
- Q-I2 (AC6a): đổi `cancelNotification` sang `false` để lỗi ở isolate nền không làm mất thông báo? Handler đã tự hủy id chính và id lặp sau khi ghi outbox, nên vẫn đúng hành vi khi thành công. Mặc định của agent: giữ `true` như plan đã duyệt, kiểm kỹ ở P17; đổi thì cần reopen plan.
- P17 (kiểm thủ công trên máy thật) chưa làm: full-screen intent, màn khóa, isolate nền không chạy được trong `flutter test`. Cần kiểm: AC1 (khởi động lạnh, máy khóa và mở khóa), AC1b, AC2 (chế độ máy bay), AC3a/b, AC4, AC4c, AC6a (máy khóa; app chạy nền và app đã tắt hẳn). Với AC6a: sau khi bấm, mở app kiểm liều có trong lịch sử hoặc outbox, và xem logcat không có `Reminder background action failed`.

## Bước tiếp theo

- Đang chờ: người dùng kiểm thủ công P17, rồi người duyệt.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261203-reminder-lockscreen-home implement` ở `D:\Captone\DrugTime`.
- Cập nhật lần cuối: 2026-12-03, Claude Code.
