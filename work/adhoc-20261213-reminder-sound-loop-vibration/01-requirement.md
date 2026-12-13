---
task: adhoc-20261213-reminder-sound-loop-vibration
title: Lặp âm thanh nhắc thuốc toàn màn hình 5 phút và sửa lỗi không rung khi nhắc nhở
type: feature
stage: requirement
size: M
contract_change: no
affected: [frontend]
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-13 08:29 +0700
content_hash: sha256:b30b768709354097
---

# adhoc-20261213-reminder-sound-loop-vibration · Lặp âm thanh nhắc thuốc toàn màn hình 5 phút và sửa lỗi không rung khi nhắc nhở

## 1. Mục tiêu

Khi thông báo nhắc uống thuốc toàn màn hình kích hoạt trên thiết bị di động (Android), ứng dụng phải phát lặp lại liên tục âm thanh nhắc đã chọn và rung liên tục (khi bật tùy chọn "Rung khi nhắc nhở") như báo thức cho đến khi người dùng tương tác/tắt hoặc tự động dừng sau 5 phút nếu không có xác nhận. Đồng thời khắc phục triệt để lỗi hiện tại dù đã bật "Rung khi nhắc nhở" nhưng máy không rung khi đến giờ uống thuốc.

## 2. Phạm vi

### Trong phạm vi

- **Lặp âm thanh nhắc thuốc toàn màn hình (Android)**:
  - Phát lặp lại liên tục âm thanh nhắc thuốc mà người dùng đã chọn ở màn `Âm thanh nhắc nhở` (âm có sẵn `chime`/`gentle`/`friendly`/`urgent`, âm hệ thống `system`, hoặc âm tự thêm `custom`) khi màn nhắc thuốc toàn màn hình mở từ lịch nhắc (cả khởi động lạnh qua `reminderMain` và khởi động ấm trong app, cả chế độ thường `DoseReminderScreen`, chế độ đơn giản `SimpleModeReminderScreen`, và màn hình khóa `LockscreenPrivacyGate`).
  - Không phát âm thanh nếu người dùng chọn `Im lặng (chỉ rung)` (`ReminderSounds.silent`).
  - Tự động dừng âm thanh (và rung) ngay khi người dùng tương tác xử lý nhắc (bấm "Đã uống", "Nhắc lại sau 10 phút", "Bỏ qua liều này", "Đóng", thoát màn nhắc, hoặc bấm nút "Đã uống" trực tiếp trên thanh thông báo).
  - Tự động dừng âm thanh và rung sau **5 phút (300 giây)** nếu người dùng không xác nhận.
- **Khắc phục lỗi không rung khi bật "Rung khi nhắc nhở"**:
  - Đảm bảo thiết bị rung thực sự khi đến giờ nhắc và tùy chọn `ReminderPreferences.vibrate == true`: cả ở mức kênh thông báo Android (`AndroidNotificationChannel` / `AndroidNotificationDetails` có `vibrationPattern` tường minh, xử lý tính bất biến của channel Android đã tạo trước đó) và rung lặp liên tục trong lúc màn nhắc toàn màn hình đang đổ chuông (dừng khi người dùng tắt hoặc hết 5 phút).
  - Khi `ReminderPreferences.vibrate == false`: không rung ở cả thông báo và màn nhắc toàn màn hình.
- **Test tự động (unit/widget test)** cho vòng đời phát lặp, tự dừng sau 5 phút, dừng khi tương tác, tôn trọng tùy chọn âm thanh/`vibrate`, và cấu hình thông báo/channel mới.

### Ngoài phạm vi

- Thay đổi Backend API, database, Worker quét bỏ lỡ, hoặc đẩy FCM.
- Thay đổi logic ghi nhận liều (outbox, đồng bộ, tính `da_uong`/`uong_tre`/`bo_lo`) hoặc lịch nhắc lại sau 10 phút (`repeatIfMissed`).
- Hỗ trợ phát báo thức lặp chạy nền trên iOS (theo quyết định nền tảng `C-06`, kiểm thử đầy đủ thông báo nằm trên Android).
- Màn lời nhắc thủ công từ người thân (`sender != null`, mở từ hộp thư/push) — không phát chuông báo thức lặp 5 phút.
- Thêm nút phần cứng riêng (ví dụ bấm phím âm lượng để tắt tiếng) nếu chưa được yêu cầu thêm.

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `frontend/mobile/lib/core/notification/reminder_notification_scheduler.dart` | `_notificationDetails` đặt `fullScreenIntent: true`, `category: AndroidNotificationCategory.alarm`, `enableVibration: vibrate`, nhưng **không có** `vibrationPattern`, **không có** `additionalFlags` (`FLAG_INSISTENT`), **không có** `audioAttributesUsage`, **không có** `timeoutAfter`. |
| `frontend/mobile/lib/core/notification/reminder_sound.dart` | `channelFor({bool vibrate = true})` tạo `AndroidNotificationChannel` với `enableVibration: vibrate` nhưng `vibrationPattern: null`. Channel Android bất biến sau khi tạo. |
| `frontend/mobile/lib/core/notification/notification_service.dart` | `init()` tạo sẵn channel `drugtime_reminder_channel` không có `vibrationPattern`. |
| `frontend/mobile/lib/core/notification/reminder_sound_controller.dart` | Quản lý danh sách âm thanh (`chime`, `gentle`, `friendly`, `urgent`, `system`, `silent`, `custom`) và tạo channel; hiện chỉ gọi `_native.play(sound)` để nghe thử 1 lần. |
| `frontend/mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/ReminderSoundChannel.kt` | `play(raw, uri)` chỉ tạo `MediaPlayer` phát 1 lần (`isLooping = false`), dùng `USAGE_NOTIFICATION`, không có `Vibrator`/`VibratorManager`, không có cơ chế tự dừng 5 phút. |
| `frontend/mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/MainActivity.kt` | Khi khởi động lạnh từ thông báo (`reminderOnly`), bật `setShowWhenLocked(true)` + `setTurnScreenOn(true)` và chạy entrypoint `reminderMain`. `onDestroy()` gọi `reminderSound?.stop()`. |
| `frontend/mobile/lib/app/reminder_launch_app.dart` | Entrypoint `reminderMain` đọc `preferences` và `sounds`, dựng `LockscreenPrivacyGate` bọc `DoseReminderScreen`/`SimpleModeReminderScreen`. Hiện **không** khởi chạy âm thanh lặp hay rung khi màn mở. |
| `frontend/mobile/lib/features/reminder/presentation/widgets/lockscreen_privacy_gate.dart` | Bọc màn nhắc trên màn khóa (NT-02), cho phép bấm "Đã uống" ngay trên màn khóa hoặc mở khóa để vào màn chi tiết. Hiện không điều khiển âm thanh/rung. |
| `frontend/mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart` | Màn nhắc toàn màn hình (chế độ thường): xác nhận, hoãn 10 phút, bỏ qua, tự đóng sau ăn mừng. Hiện không phát âm thanh lặp hay rung. |
| `frontend/mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart` | Màn nhắc toàn màn hình (chế độ đơn giản): xác nhận, đóng, tự đóng sau ăn mừng. Hiện không phát âm thanh lặp hay rung. |
| `frontend/mobile/lib/app/router.dart` & `frontend/mobile/lib/app/app.dart` | Mở màn nhắc khi app đang chạy (warm start) qua `AppRoutes.doseReminder` / `AppRoutes.simpleDoseReminder`. Lưu ý thứ tự tải trong `app.dart:380-390`: `reminderSoundController.load()` chạy trước `notificationPreferencesController.load()` (sau đó `refresh` mới gọi lại `ensureValid`). |
| `frontend/mobile/android/app/src/main/AndroidManifest.xml` | Đã khai báo đầy đủ `VIBRATE`, `USE_FULL_SCREEN_INTENT`, `SCHEDULE_EXACT_ALARM`, `POST_NOTIFICATIONS`. |
| `frontend/mobile/android/app/src/main/res/raw/` | 4 file âm có sẵn (`reminder_chime.wav`, `reminder_friendly.wav`, `reminder_gentle.wav`, `reminder_urgent.wav`) dung lượng ~48–70 KB (thời lượng chỉ ~1–2 giây). |
| `flutter_local_notifications-17.2.4/.../FlutterLocalNotificationsPlugin.java` | Plugin chỉ gọi `channel.setVibrationPattern(...)` và `builder.setVibrate(...)` khi `vibrationPattern` khác `null` và không rỗng (dòng 935–942, 1218–1222). Hỗ trợ `additionalFlags` và `timeoutAfter` (dòng 429–433). |
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` | Mục 6.1 (QD-20, QD-21, QD-26) và 6.3 (C-06). |

### Phân tích nguyên nhân gốc (âm không lặp & không rung)

1. **Âm thanh không lặp lại**:
   - Toàn bộ luồng màn nhắc toàn màn hình (`LockscreenPrivacyGate`, `DoseReminderScreen`, `SimpleModeReminderScreen`, `ReminderLaunchApp`) hiện **không phát âm thanh** và không có bộ đếm 5 phút.
   - Âm thanh duy nhất phát ra là từ notification của `flutter_local_notifications` (file `.wav` dài ~1–2 giây), không có cờ `FLAG_INSISTENT`, nên chỉ kêu đúng 1 lần rồi tắt hẳn.
2. **Bật "Rung khi nhắc nhở" nhưng không rung**:
   - **Nguyên nhân 1 (màn toàn màn hình không rung)**: Khi `fullScreenIntent` bật màn nhắc toàn màn hình, không có cơ chế gọi Android `Vibrator`/`VibratorManager` để rung theo chu kỳ báo thức.
   - **Nguyên nhân 2 (channel/notification thiếu `vibrationPattern` & dùng ngữ cảnh notification)**: `ReminderSound.channelFor()` và `ReminderNotificationScheduler._notificationDetails` chỉ đặt `enableVibration: true` mà để `vibrationPattern: null` và dùng mặc định `AudioAttributesUsage.notification`. Trên nhiều máy Android (đặc biệt khi tắt rung thông báo hệ thống, chế độ không làm phiền, hoặc khi full-screen intent mở Activity ngay lập tức), thông báo không có `vibrationPattern` tường minh và không thuộc `USAGE_ALARM` sẽ không rung hoặc bị ngắt ngay. Đồng thời, các `NotificationChannel` cũ đã tạo trên máy không thể cập nhật cấu hình rung nếu giữ nguyên `channelId`.
   - **Nguyên nhân 3 (thứ tự nạp tùy chọn lúc khởi động)**: Trong `app.dart:380-386`, `reminderSoundController.load()` tạo channel trước khi `notificationPreferencesController.load()` đọc `vibrate` từ storage (tuy `refresh` gọi lại `ensureValid`, nhưng thứ tự nạp nên đọc `preferences` trước).

## 3a. Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`).

| Mã | Quy tắc cụ thể | Trạng thái nguồn | AC tương ứng |
|---|---|---|---|
| QD-26 | Màn hình khóa chỉ hiện nội dung chung (NT-02); muốn tắt tiếng nhắc uống thuốc phải chọn riêng (không bị tắt bởi cài đặt phụ), không phát lại nhắc đã hết hạn. | ✅ | AC1, AC2, AC5, AC7 |
| QD-20 | Tự nhắc lại một lần sau 10 phút cho liều chưa xác nhận/chưa hủy (khi bật `repeatIfMissed`). | ✅ | AC3 (tự tắt âm/rung sau 5 phút không làm hủy lượt nhắc lại +10 phút và không tự ghi liều) |
| C-06 | Kiểm thử đầy đủ thông báo trên Android; chấp nhận giảm phạm vi iOS. | ☑️ | Phạm vi Android (AC1–AC8) |

## 4. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `frontend` | Có | Sửa `frontend/mobile` (Flutter Dart + Android Kotlin native `ReminderSoundChannel.kt` / `MainActivity.kt` + unit/widget test). |
| `backend` | Không | Không thay đổi API, logic nghiệp vụ server hay worker. |
| `api_contract` | Không | Không đổi hợp đồng API. |
| `tests` | Không | Test E2E xuyên service không bị ảnh hưởng; test kiểm chứng nằm trong `frontend/mobile/test`. |
| `docs` | Không | Không sửa tài liệu capstone trong task này. |

## 5. Thay đổi API contract

- `contract_change`: `no`
- Lý do: Toàn bộ thay đổi nằm cục bộ trên ứng dụng di động Android (phát âm thanh lặp, rung, bộ đếm 5 phút, cấu hình notification channel).
- Endpoint liên quan (thêm / sửa / xóa / chỉ dùng): Không có.

## 6. Vùng rủi ro và bất biến bị chạm

- Không chạm trực tiếp các vùng rủi ro backend/bảo mật (health endpoint, phân quyền người thân, schema, tương tác thuốc, ranh giới module, bí mật).
- **Bất biến & quy tắc cần bảo vệ**:
  - **QD-26 / NT-02**: Màn nhắc trên màn khóa (`LockscreenPrivacyGate`) vẫn chỉ hiển thị nội dung chung, không lộ tên thuốc hay liều lượng.
  - **Bất biến 5 (Ghi nhận liều idempotent)**: Khi hết 5 phút tự tắt chuông/rung mà không có xác nhận, ứng dụng **không** tự ghi `da_uong` hay `bo_lo` vào outbox; không ảnh hưởng luồng xác nhận liều khi người dùng bấm "Đã uống".

## 7. Tiêu chí chấp nhận

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | **Given** người dùng chọn một âm nhắc có tiếng (`chime`, `gentle`, `friendly`, `urgent`, `system`, hoặc `custom`) và đến giờ uống thuốc mở màn nhắc toàn màn hình (`DoseReminderScreen` / `SimpleModeReminderScreen` / `LockscreenPrivacyGate`), **When** màn nhắc hiển thị, **Then** âm thanh nhắc đã chọn được phát lặp lại liên tục (loop) mà không dừng sau 1 lượt phát. | `unit` + `manual` (nghe thực tế trên Android) |
| AC2 | **Given** âm thanh và/hoặc rung đang phát lặp trên màn nhắc toàn màn hình, **When** người dùng bấm "Đã uống", "Nhắc lại sau 10 phút", "Bỏ qua liều này", "Đóng", hoặc đóng/rời khỏi màn nhắc (kể cả xác nhận ngay trên màn khóa), **Then** âm thanh và rung dừng ngay lập tức và timer 5 phút bị hủy. | `unit` + `manual` |
| AC3 | **Given** màn nhắc toàn màn hình đang phát âm thanh lặp và/hoặc rung mà người dùng không thực hiện thao tác xác nhận nào, **When** đủ **5 phút (300 giây)** kể từ lúc bắt đầu phát, **Then** âm thanh và rung tự động dừng hẳn; không tự ghi nhận `da_uong`/`bo_lo` vào outbox và không hủy lượt nhắc lại +10 phút (nếu đang bật). | `unit` (fake clock/timer) + `manual` |
| AC4 | **Given** tùy chọn "Rung khi nhắc nhở" đang bật (`vibrate == true`), **When** đến giờ nhắc uống thuốc (cả khi hiển thị thông báo và khi mở màn nhắc toàn màn hình), **Then** notification channel/details có `enableVibration: true` kèm `vibrationPattern` tường minh, và màn nhắc toàn màn hình kích hoạt rung lặp theo chu kỳ báo thức cho tới khi dừng theo AC2/AC3. *(Test hồi quy cho lỗi không rung)* | `unit` + `manual` (máy Android thật) |
| AC5 | **Given** tùy chọn "Rung khi nhắc nhở" đang tắt (`vibrate == false`), **When** đến giờ nhắc uống thuốc, **Then** thiết bị không rung ở cả thông báo lẫn màn nhắc toàn màn hình (vẫn phát âm thanh lặp nếu âm không phải `silent`). | `unit` + `manual` |
| AC6 | **Given** người dùng chọn âm `Im lặng (chỉ rung)` (`ReminderSounds.silent`) và bật `vibrate == true`, **When** màn nhắc toàn màn hình mở, **Then** không phát âm thanh, chỉ rung lặp liên tục cho đến khi người dùng tắt hoặc hết 5 phút. Nếu cả `silent` và `vibrate == false` thì không phát âm và không rung. | `unit` |
| AC7 | **Given** âm tùy chỉnh (`custom`) đã chọn gặp lỗi không phát được khi màn nhắc mở (ví dụ file bị xóa từ ngoài app hoặc `MediaPlayer` lỗi), **When** màn nhắc bắt đầu đổ chuông, **Then** tự động dự phòng (fallback) sang âm mặc định hệ thống/chuông mặc định (hoặc không làm crash màn nhắc) và vẫn giữ luồng xác nhận thuốc bình thường. | `unit` |
| AC8 | **Given** màn nhắc mở từ lời nhắc thủ công của người thân (`sender != null`), **When** màn nhắc hiển thị, **Then** không kích hoạt chuông báo thức lặp 5 phút / rung báo thức. | `unit` |

*Lý do có mức `manual` ở AC1–AC5*: Phát âm thanh thật qua loa (`MediaPlayer` + `USAGE_ALARM`), rung phần cứng (`Vibrator`/`VibratorManager`) và hành vi kênh thông báo của OS Android chỉ xác minh đầy đủ được trên thiết bị Android thật.

## 8. Câu hỏi mở

Q1 [không chặn] Khi hết 5 phút mà người dùng không xác nhận, ngoài việc tự tắt âm thanh và rung, màn hình nhắc thuốc toàn màn hình nên xử lý thế nào?
- Ảnh hưởng: Quyết định màn nhắc giữ nguyên trên màn hình (chỉ tắt chuông/rung) hay tự đóng màn nhắc (để máy quay về màn khóa/màn trước đó).
- Lựa chọn:
  - A: Chỉ tắt âm thanh và rung, giữ nguyên màn nhắc trên màn hình để người dùng cầm máy lên thấy ngay nút "Đã uống" (màn hình vẫn tắt theo thời gian chờ của hệ thống).
  - B: Tắt âm thanh, rung và tự đóng màn nhắc toàn màn hình (thông báo vẫn có thể xem lại hoặc chờ lượt nhắc lại +10 phút).
- Giả định mặc định: **A** — Chỉ tự tắt âm thanh và rung sau 5 phút, giữ nguyên màn nhắc (không tự đóng, không ghi nhận bỏ lỡ) để người dùng cầm máy lên vẫn thao tác được ngay.

Q2 [không chặn] Khi màn hình đang khóa (`LockscreenPrivacyGate`) và người dùng bấm "Mở khóa để xem chi tiết" (để vào xem danh sách thuốc trước khi bấm "Đã uống"), âm thanh và rung nên tiếp tục kêu hay dừng ngay khi mở khóa?
- Ảnh hưởng: Thời điểm gọi dừng báo thức khi chuyển từ màn khóa sang màn chi tiết thuốc.
- Lựa chọn:
  - A: Dừng âm thanh và rung ngay khi người dùng đã mở khóa vào xem chi tiết (vì người dùng đã chú ý và đang cầm máy thao tác).
  - B: Tiếp tục kêu/rung cho đến khi bấm "Đã uống" / "Nhắc lại sau 10 phút" / "Bỏ qua".
- Giả định mặc định: **A** — Dừng âm thanh & rung khi người dùng đã mở khóa vào màn chi tiết (hoặc ngay khi chạm nút bất kỳ trên màn khóa), tránh gây phiền lúc đang đọc danh sách nhiều thuốc.

## 9. Giả định

- Âm thanh nhắc thuốc toàn màn hình sử dụng luồng âm thanh báo thức (`AudioAttributes.USAGE_ALARM` và `VibrationAttributes.USAGE_ALARM` trên Android) để đảm bảo chuông và rung hoạt động tin cậy như đồng hồ báo thức, không bị tắt nhầm bởi âm lượng/rung thông báo thường (phù hợp QD-26).
- Giữ nguyên trải nghiệm nghe thử 1 lần ở màn `Âm thanh nhắc nhở` (`ReminderSoundScreen`); chỉ màn nhắc uống thuốc toàn màn hình mới lặp liên tục tối đa 5 phút.
- Nếu Android hiển thị thông báo trước khi/thay vì mở ngay Activity toàn màn hình, notification cũng cấu hình rung tường minh và giới hạn 5 phút; khi màn nhắc toàn màn hình mở lên sẽ đảm nhiệm phát lặp chuẩn xác và tránh phát chồng 2 nguồn âm thanh cùng lúc.

## 10. Phát sinh

- `scope.py` báo 4 file có sẵn trong workspace trước phiên này (không do task tạo/sửa): `Team1_DTU.zip` và 3 file `.pyc` trong `tests/**/__pycache__/`. Không nằm trong phạm vi task.

## 11. Size

- `size`: `M`
- Lý do: Chỉ ảnh hưởng 1 submodule (`frontend`), `contract_change: no`, nhưng chạm nhiều hơn 3 file và >50 dòng (bao gồm cả tầng Android Kotlin native cho `MediaPlayer` loop + `Vibrator` + timeout 5 phút, tầng Dart `ReminderSoundNative`/`ReminderNotificationScheduler`/màn nhắc, và bộ unit/widget test).

## Bước tiếp theo

- Đang chờ: người dùng xác nhận Q1, Q2 (hoặc đồng ý giả định mặc định) và duyệt giai đoạn `requirement`.
- Việc cần làm: người dùng trả lời Q1, Q2 (nếu muốn đổi giả định mặc định), sau đó chạy `python .agents/scripts/gate.py approve adhoc-20261213-reminder-sound-loop-vibration requirement`.
- Cập nhật lần cuối: 2026-12-13 08:28, Antigravity
