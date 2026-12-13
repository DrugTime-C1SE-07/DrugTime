---
task: adhoc-20261213-reminder-sound-loop-vibration
stage: review
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-13 09:54 +0700
content_hash: sha256:aa107bd2070d8ed5
inputs:
  01-requirement.md: sha256:b30b768709354097
  03-plan.md: sha256:0f3d6abcd4682c62
  04-impl-notes.md: sha256:85af3f1077cdbd3a
  05-test-report.md: sha256:6e57211bd0050e40
---

# adhoc-20261213-reminder-sound-loop-vibration · Review

## 1. Kết luận

**Đạt, kèm lưu ý** (0 Critical, 0 High, 0 Medium, 2 Low).

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| `frontend` | `git -C frontend diff -w` + kiểm tra 3 file mới (`reminder_alarm_controller.dart`, `reminder_alarm_controller_test.dart`, `reminder_alarm_widget_test.dart`) |
| `docs` | `git -C docs status --short` (`Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`) + `testcase_xlsx.py validate` |

Kết quả `scope.py --stage implement` (`evidence/review-scope.log`): toàn bộ **21/21 file** của task trong `frontend` và `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` đều `[OK]`. Các mục `[NGOÀI]` chỉ là 4 file untracked có sẵn trước task (`Team1_DTU.zip`, 3 file `.pyc` trong `tests/`) và các file thuộc 2 commit chưa merge lên `main` của nhánh trước (`feat/adhoc-20261212-ios-camera-ready`), đã được ghi rõ ở mục "Phát sinh" của `04-impl-notes.md` và `05-test-report.md`.

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | Đạt đầy đủ AC1–AC8 và giả định Q1-A, Q2-A (cả kiểm chứng tự động lẫn kiểm chứng thực tế trên máy Android thật). |
| Phạm vi | 21/21 file code/test và file `Test_Cases.xlsx` khớp bảng phạm vi đã duyệt trong `03-plan.md`; không sửa code ngoài phạm vi. |
| Contract | Không thay đổi (`contract_change: no`). |
| Bất biến kiến trúc | Không vi phạm: không gọi Supabase từ client; hết 5 phút chỉ tắt chuông/rung, không tự ghi `da_uong`/`bo_lo` vào outbox (Bất biến 5) và không hủy lượt nhắc lại +10 phút (QD-20); màn khóa giữ nội dung chung ẩn tên thuốc (QD-26 / NT-02). |
| Bảo mật | Không có secret, token hay dữ liệu y tế nhạy cảm trong code hoặc log. |
| Xử lý lỗi | Không nuốt lỗi nghiêm trọng: `ReminderAlarmController` ghi log lỗi và tự fallback sang `ReminderSounds.fallback`, `ReminderSoundChannel.kt` thử tuần tự `primary → raw/reminder_chime → TYPE_ALARM` và không làm crash Activity khi phần cứng/file lỗi. |
| Hiệu năng | Không có vòng lặp nặng, truy vấn dư hay rò rỉ tài nguyên (`MediaPlayer`, `Vibrator`, `Handler` runnable và `Timer` đều được dọn trong `stopAlarm()`, `dispose()` và `MainActivity.onDestroy()`). |
| Chất lượng test | Tốt: 16 test unit/widget mới phủ đủ EP, BVA (4m59s/5m00s/6m), Decision Table (R1–R5), State Transitions và Error Guessing; 108/108 test nhắc thuốc và 2361/2361 full Flutter test pass; 19/19 test case Excel (`REMALM`) đạt Pass và `testcase_xlsx.py validate` exit 0. |
| Dễ đọc và nhất quán | Theo đúng kiến trúc hiện có (`MethodChannel`, `ReminderSoundNative`, `DoseReminderRouteArguments`), `flutter analyze` đạt 0 issues, `:app:compileDebugKotlin` build thành công không cảnh báo. |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp 100%: `implement-P1.log` (BUILD SUCCESSFUL), `implement-analyze.log` & `test-mobile-analyze.log` (0 issues), `implement-P4-P5-P7.log` (16/16 pass), `test-task-unit.log` (108/108 pass), `implement-final-frontend.log` (2361 pass / 0 fail / 2 skip), `testcase-xlsx.log` & `review-testcase-validate.log` (19 Pass / 0 Fail / 0 Pending). |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Low | `frontend/mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/ReminderSoundChannel.kt`, `frontend/mobile/lib/core/notification/reminder_sound_native.dart` | Đổi kiểu xuống dòng (CRLF/LF) trên toàn file khiến thống kê diff dài hơn thay đổi thực tế. | Nên giữ nguyên line ending gốc (hoặc chuẩn hóa bằng `.gitattributes`) khi commit để người review PR đọc diff gọn hơn. |
| Low | `frontend/mobile/android/app/src/main/kotlin/vn/drugtime/drugtime_mobile/ReminderSoundChannel.kt:308` | Native gọi `channel.invokeMethod("alarmTimedOut", null)` khi hết 5 phút, nhưng phía Dart (`MethodChannelReminderSoundNative`) hiện chỉ lắng nghe `previewDone` (dù `ReminderAlarmController` đã có `Timer(5 phút)` dừng đồng bộ). | Không ảnh hưởng hành vi hiện tại; có thể giữ làm hook dự phòng hoặc nối callback nếu sau này UI cần đồng bộ trạng thái riêng khi native dừng trước Dart. |

## 5. Mô tả PR

### Thứ tự merge (theo `wf-git`)
1. Submodule `frontend` (client)
2. Submodule `docs` (tài liệu test case tổng)
3. Superproject `DrugTime` (bump con trỏ `frontend`, `docs` và commit `work/adhoc-20261213-reminder-sound-loop-vibration/`)

*(Lưu ý trước khi mở PR: nhánh `feat/adhoc-20261213-reminder-sound-loop-vibration` hiện đang chứa 2 commit nền từ `feat/adhoc-20261212-ios-camera-ready` chưa merge vào `main`; cần merge PR trước đó vào `main` trước hoặc cherry-pick/rebase lên `main` nếu muốn PR độc lập.)*

---

### PR 1 — Submodule `frontend`
- **Tiêu đề**: `feat(mobile): loop full-screen reminder alarm for 5m and fix Android vibration`
- **Task ID**: `adhoc-20261213-reminder-sound-loop-vibration`
- **Tóm tắt**:
  - Bổ sung cơ chế phát lặp âm thanh báo thức (`MediaPlayer` + `USAGE_ALARM`, tự fallback `reminder_chime` → `TYPE_ALARM` khi lỗi) và rung lặp (`Vibrator`/`VibratorManager` + `USAGE_ALARM`) tối đa 5 phút trong `ReminderSoundChannel.kt`.
  - Hủy các active notification thuộc kênh `drugtime_reminder_*` qua `NotificationManager.activeNotifications` khi màn nhắc mở để tránh phát chồng âm với `FLAG_INSISTENT` mà vẫn giữ nguyên lịch lặp +10 phút trong `AlarmManager`.
  - Nâng cấp kênh thông báo nhắc thuốc lên `_v2` với `vibrationPattern` tường minh, `AudioAttributesUsage.alarm`, `timeoutAfter = 300000`, `FLAG_INSISTENT`; sửa thứ tự nạp preferences trước sound trong `app.dart`.
  - Thêm `ReminderAlarmController` nối vào `LockscreenPrivacyGate`, `DoseReminderScreen`, `SimpleModeReminderScreen`, cả khởi động lạnh (`reminder_launch_app.dart`) lẫn khởi động ấm (`app.dart`), và dừng ngay khi tương tác/mở khóa/bấm "Đã uống" trên thông báo.
- **AC & bằng chứng kiểm thử**:
  - Phủ đủ `AC1`–`AC8`, `QD-20`, `QD-26`, `C-06`.
  - Tự động: `flutter analyze` (0 issues), `:app:compileDebugKotlin` (BUILD SUCCESSFUL), `flutter test` (**2361 pass / 0 fail / 2 skip**, gồm 16 test unit/widget mới).
  - Thủ công trên thiết bị Android thật: 4/4 kịch bản (`TC-REMALM-16`..`19`) đã xác nhận Pass.
- **Rủi ro**: Nâng channel ID lên `_v2` sẽ tạo nhóm kênh mới trên Android (kênh `_v1` cũ không còn dùng cho lịch mới, kênh âm custom cũ được dọn khi xóa âm).
- **Liên kết**: đi cùng PR `docs` và PR superproject.

---

### PR 2 — Submodule `docs`
- **Tiêu đề**: `docs(testing): add REMALM test cases for reminder alarm loop and vibration`
- **Task ID**: `adhoc-20261213-reminder-sound-loop-vibration`
- **Tóm tắt**: Gộp sheet `Chuông lặp & rung nhắc thuốc` (`REMALM`, 19 test case — 19 Pass, 0 Fail, 0 Pending) vào `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` và cập nhật sheet `Report`.
- **Liên kết**: đi cùng PR `frontend` và PR superproject.

---

### PR 3 — Superproject `DrugTime`
- **Tiêu đề**: `chore: bump frontend and docs for reminder alarm loop and vibration`
- **Task ID**: `adhoc-20261213-reminder-sound-loop-vibration`
- **Tóm tắt**: Cập nhật con trỏ submodule `frontend` và `docs` tới commit đã push/merge, kèm bộ artifact và evidence trong `work/adhoc-20261213-reminder-sound-loop-vibration/`.
- **Thứ tự merge**: Merge sau khi PR `frontend` và PR `docs` đã được merge vào `main`.

## 6. Ghi chú cho quy trình

- Khi tách nhánh cho task mới mà nhánh hiện tại đang có commit chưa merge lên `main`, `scope.py` sẽ liệt kê các file của nhánh trước là `[NGOÀI]`. Nên cân nhắc luôn tách nhánh từ `main` (hoặc merge task cũ trước) để `scope.py` phản ánh sạch 100% phạm vi task hiện tại.

## Bước tiếp theo

- Đang chờ: người duyệt kiểm tra `06-review.md` và phê duyệt giai đoạn `review`.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261213-reminder-sound-loop-vibration review`, sau đó commit/push và mở PR theo mục 5 (quy trình `wf-git`).
- Cập nhật lần cuối: 2026-12-13 09:28, Antigravity
