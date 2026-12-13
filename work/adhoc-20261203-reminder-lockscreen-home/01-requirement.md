---
task: adhoc-20261203-reminder-lockscreen-home
title: Màn nhắc thuốc và Trang chủ trên máy thật (mở nhắc, mất mạng, màn khóa, tự đóng)
type: bug
severity: High
stage: requirement
size: L
contract_change: no
affected: [frontend]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-03 15:55 +0700
content_hash: sha256:449ac5ce369a8364
---

# adhoc-20261203-reminder-lockscreen-home · Màn nhắc thuốc và Trang chủ trên máy thật

Sáu vấn đề người dùng báo ngày 2026-12-03 (B6 bổ sung sau), gom một task vì cùng chạm `app.dart`, luồng nhắc và Trang chủ (xem Q1 nếu muốn tách).

## 1. Triệu chứng

Môi trường: APK build từ `frontend` `origin/main` (`2730b66a`), Android thật, backend deploy trên Render, không cắm dây.

| # | Mong đợi | Thực tế |
|---|---|---|
| B1 | Tới giờ, thông báo bật lên là thấy ngay màn nhắc | Thấy Trang chủ trước, giựt, rồi mới hiện màn nhắc |
| B2 | Mất mạng, bấm tải lại: giao diện đứng yên, báo chưa cập nhật được | Giao diện giựt, nhấp nháy |
| B3 | Có mạng lại, vào app: Trang chủ tải được | Trang chủ không tải được |
| B4 | Như app báo thức: bấm "Đã uống" ngay trên màn khóa | Phải mở khóa máy mới bấm được |
| B5 | Bấm "Đã uống" xong, màn nhắc tự tắt trong khoảng 5 giây | Phải đợi hết animation mới tắt |
| B6 | Bấm "Đã uống" ngay trên thông báo: ghi nhận và đồng bộ liều, không mở app | Thông báo không có nút "Đã uống"; chạm thông báo là mở app |

Không có log hay stack trace; người dùng mô tả bằng lời.

Quy tắc nghiệp vụ liên quan (`docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md`):

| Quy tắc | Trạng thái | Áp dụng |
|---|---|---|
| QD-26: màn hình khóa chỉ hiện nội dung chung (NT-02) | ✅ | B4: nút trên màn khóa không được lộ tên thuốc, liều. QD-26 không bắt phải mở khóa mới xác nhận |
| Bất biến 2, 4 (`AGENTS.md`): health data qua PEP, quyết định quyền đọc từ server mỗi request | — | B3: thử lại consent là gọi lại server, không cache quyết định |
| Bất biến 5: ghi liều idempotent theo `client_uuid`, upsert `(medication_schedule_id, scheduled_at)` | — | B4: xác nhận từ màn khóa đi qua outbox có sẵn |

## 2. Tái hiện

| Lệnh / thao tác | Kết quả | Log |
|---|---|---|
| Truy vết tĩnh code `frontend` `2730b66a` (grep từng điểm trong chuỗi nguyên nhân) | Khớp chuỗi nguyên nhân ở mục 3 cho B1–B4 | `evidence/requirement-repro.log` |

Chưa tái hiện trên thiết bị, chưa có test tái hiện. Kịch bản B3 tái hiện được bằng widget test (AC3a), sẽ viết fail trước ở implement. B5 chưa khớp code (xem 3.5).

## 3. Nguyên nhân gốc

### 3.1 B1: màn nhắc được đẩy lên trên Trang chủ, sau nhiều bước bất đồng bộ

Nguyên nhân gốc: app luôn dựng route đầu là Trang chủ, màn nhắc chỉ được `pushNamed` sau khi đọc SQLite xong, kèm hiệu ứng trượt và một màn chờ kiểm tra khóa máy.

- `lib/app/app.dart` `initialRoute: _startRoute` → luôn `AppRoutes.home` khi đã đăng nhập. Home khởi động lại kéo profile, lịch, consent qua mạng.
- Payload thông báo được đệm tới khi phiên tải xong (`_handleNotificationPayload`, `_consumePendingNotificationAction`), rồi `_openDoseReminder` đọc `getScheduleById`, `getActiveSchedules`, `hasDoseLog` từng liều, rồi mới `pushNamed(AppRoutes.doseReminder)`.
- `lib/app/router.dart`: route nhắc là `MaterialPageRoute(fullscreenDialog: true)` → trượt từ dưới lên.
- `LockscreenPrivacyGate` hiện vòng xoay (`_isChecking`) cho tới khi kênh native trả `isKeyguardLocked`.
- Khởi động ấm: activity bật lên đang ở Trang chủ, nên Trang chủ hiện ra trước khi push.

Chuỗi: Trang chủ (+ tải mạng) → đợi phiên → đọc DB → trượt lên → vòng xoay → màn nhắc. Đó là "trang chủ, giựt, rồi mới hiện".

### 3.2 B2: mỗi lần thử lại, trạng thái lỗi bị xóa rồi bật lại

Nguyên nhân gốc: `HomeScheduleController.load()` đặt `failed = false; stale = false` trước khi gọi mạng, rồi bật lại khi lỗi.

- `home_schedule_controller.dart` `load()`: `loading = true; failed = false; stale = false; notifyListeners();`
- `home_screen.dart`: `StaleDataNotice` chỉ hiện khi `stale`, khung xương (skeleton) hiện khi `loading && day == null`.
- Mất mạng, lỗi về gần như ngay: thông báo "chưa cập nhật" biến mất, danh sách nhảy lên (hoặc thẻ lỗi thành skeleton), rồi hiện lại. Hồ sơ (`ProfileController`) tải song song, báo đổi riêng, nên nhảy thêm một nhịp.

### 3.3 B3: consent tải lỗi một lần thì Trang chủ bị khóa tới khi tắt hẳn app

Nguyên nhân gốc: khi `ConsentController.load()` lỗi, không có đường nào gọi lại nó, trong khi Trang chủ coi "chưa tải được consent" là "không có quyền".

- `consent_gate.dart:51-53`: lỗi tải consent (mất mạng, hoặc Render ngủ, request quá `timeout` 20 giây ở `api_client.dart:24`) → mở Trang chủ luôn.
- `app.dart` `_updateHomeAccess()`: `setAccess(user, _consents.hasHealthData)`. Consent chưa tải thì `hasHealthData == false` → `setAccess(user, false)` → `failed = true`, xóa lịch.
- `home_schedule_controller.dart:78-80`: `load()` thấy `!_allowed` thì trả `failed` ngay, không gọi mạng.
- Nơi gọi lại `consents.load()` chỉ có `ConsentGate` (một lần khi dựng) và nút "Thử lại" ở màn Quyền riêng tư. Kéo để tải lại, nút thử lại, quay lại app (`resumed`) đều không gọi.
- Kết quả: mở app lúc mất mạng (hoặc lúc Render đang thức dậy), sau đó có mạng lại và quay vào app, Trang chủ vẫn lỗi tới khi kill app.

### 3.4 B4: chưa có cách xác nhận khi máy khóa

Không phải lỗi code; hành vi hiện tại là thiết kế cũ, cần đổi.

- `lockscreen_privacy_gate.dart`: máy khóa thì chỉ có nút "Mở khóa thiết bị" (`requestDismissKeyguard`).
- `reminder_notification_scheduler.dart`: `AndroidNotificationDetails` không có `actions:` → thông báo không có nút "Đã uống", dù `app.dart:864,877` đã có `_handleTakeDoseAction` cho `actionTakeDose`. Hàm này hiện không thể chạy tới.
- QD-26 chỉ cấm lộ nội dung trên màn khóa, không cấm xác nhận.

### 3.4b B6: nút "Đã uống" trên thông báo chưa được gắn, và không có handler nền

- `reminder_notification_scheduler.dart`: không có `actions:` (cùng bằng chứng 3.4).
- `notification_service.dart:409-412`: `initialize` chỉ truyền `onDidReceiveNotificationResponse` (chạy khi app mở), không có `onDidReceiveBackgroundNotificationResponse`. Nên kể cả khi gắn nút, bấm nút cũng phải mở app mới xử lý được.
- Có sẵn để dùng lại: `lib/core/sync/background_sync.dart` `runBackgroundSync()` (task 3.19) đọc phiên từ secure storage, mở `SqliteLocalMedicationStore`, gọi `DoseOutboxSyncEngine.syncNow()` ở isolate nền; phiên hết hạn thì bỏ qua, outbox giữ lại để app đồng bộ khi mở.

### 3.5 B5: giả thuyết (chưa khớp code)

`dose_reminder_screen.dart` `_onChanged`: xác nhận đủ liều thì hẹn `Timer` `ReminderMascot.celebrateDuration` = 2,6 giây (hoặc 1,5 giây khi tắt animation) rồi tự đóng. Như vậy đã ngắn hơn 5 giây. Giả thuyết, xếp theo khả năng:

1. Đang bật Chế độ đơn giản: `simple_mode_reminder_screen.dart` không có hẹn giờ tự đóng, chỉ đóng bằng nút (dòng 193).
2. Nhóm nhiều thuốc: `allConfirmed` chỉ đúng khi mọi liều trong nhóm đã xác nhận; xác nhận từng thuốc thì không tự đóng.
3. Cảm nhận "chậm" gồm cả lúc quay về Trang chủ tải lại (B2/B3).

Cần người dùng cho biết (Q3). Dù nguyên nhân nào, AC5 chốt hành vi: đóng tối đa 5 giây sau khi xác nhận xong, ở cả hai chế độ.

## 4. Phạm vi ảnh hưởng

- Cùng mẫu B2 (xóa trạng thái lỗi trước khi tải lại): `ProfileController.load()` (cùng màn Trang chủ); `AdherenceHistoryController` (Lịch nhắc) cần kiểm ở plan.
- Cùng mẫu B3 (consent lỗi coi như không có quyền): mọi nơi đọc `_consents.hasHealthData` trong `app.dart` (`_profiles.revoke()`, `_history.revoke()` khi chuyển từ có sang không). Cần kiểm: consent lỗi lúc đang có quyền không được tính là rút quyền.
- B1: cùng luồng mở màn nhắc từ lời nhắc người thân (`OpenDoseReminder` trong `app.dart`, ~dòng 491).
- Dữ liệu: không có dữ liệu hỏng. B4 thêm đường ghi liều mới, đi qua outbox có sẵn.
- Vùng rủi ro:
  - Ghi nhận liều và đồng bộ (B4, B5): idempotent qua outbox, không ghi đè liều đã xác nhận.
  - Phân quyền / consent (B3): thử lại consent là đọc lại từ server; rút consent vẫn có hiệu lực ngay (Bất biến 4).
  - Dữ liệu sức khỏe trên màn khóa (B4): không lộ tên thuốc (QD-26).

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| frontend | có | `frontend/mobile`: app.dart, router, màn nhắc, cổng màn khóa, scheduler thông báo, Trang chủ, consent; có thể cả `MainActivity.kt` |
| backend | không | Không đổi API; ghi liều dùng endpoint có sẵn |
| api_contract | không | |
| tests | không | Test nằm trong `frontend/mobile/test` |

## 6. Hướng sửa đề xuất

| Vấn đề | Hướng | Đánh đổi |
|---|---|---|
| B1 | A. Mở app từ thông báo nhắc: dựng màn nhắc làm route đầu (Trang chủ nằm dưới), bỏ hiệu ứng trượt cho route này, gate kiểm khóa máy không hiện vòng xoay riêng (dùng nền cảnh nhắc) | Đổi `onGenerateInitialRoutes`; cần đọc payload khởi động lạnh trước khi dựng `MaterialApp` |
| | B. Chỉ bỏ hiệu ứng trượt và vòng xoay | Ít sửa, nhưng vẫn thấy Trang chủ một nhịp |
| B2 | Giữ `failed`/`stale` trong lúc tải lại, chỉ đổi khi có kết quả; vòng tải nhỏ trên nút thử lại thay vì xóa thông báo. Áp dụng cho cả hồ sơ | Ít sửa |
| B3 | Phân biệt "chưa tải được consent" với "không có consent": Trang chủ, kéo tải lại, quay lại app thì gọi lại `consents.load()` nếu đang có `loadError` hoặc chưa tải | Thêm một lần gọi API khi consent đang lỗi; không cache quyết định quyền |
| B4 | A. Trên màn khóa hiện nút chung "Đã uống" (không tên thuốc), xác nhận cả cữ giờ đó qua outbox, không cần mở khóa | Ai cầm máy cũng bấm được (giống báo thức) |
| | B. Thêm nút "Đã uống" vào thông báo (`actions:`), xử lý nền không mở app | Cần handler nền (`onDidReceiveBackgroundNotificationResponse`) mở SQLite mã hóa khi máy khóa; rủi ro cao hơn |
| B5 | Đóng tối đa 5 giây sau khi xác nhận xong, không đợi hết animation; áp dụng cả Chế độ đơn giản | Ít sửa |
| B6 | Gắn action "Đã uống" (`showsUserInterface: false`) vào thông báo nhắc; handler nền ghi outbox cho liều của cữ, hủy nhắc lặp, gọi `runBackgroundSync()` | Isolate nền phải mở SQLite mã hóa và secure storage khi máy khóa (Android: được sau lần mở khóa đầu tiên kể từ khi bật máy). Mất mạng hoặc phiên hết hạn: liều nằm trong outbox, đồng bộ khi app mở |

Đề xuất (người dùng đã chốt 2026-12-03): B1-A, B2, B3, B4-A, B5, B6. Màn nhắc toàn màn hình trên màn khóa: bấm "Đã uống" thì ghi, đồng bộ, đóng về màn khóa, không mở app vào Trang chủ.

## 7. Thay đổi API contract

- `contract_change`: no
- Lý do: chỉ sửa app mobile; consent và ghi liều dùng endpoint có sẵn.

## 8. Tiêu chí chấp nhận (gồm test hồi quy)

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given app chưa chạy và thông báo nhắc mở app (khởi động lạnh), When app dựng khung hình đầu sau khi tải phiên, Then route trên cùng là màn nhắc, Trang chủ không phải route hiển thị trước nó | widget (test hồi quy, fail trên code hiện tại) |
| AC1b | Given app đang ở Trang chủ (chạy nền), When chạm thông báo nhắc, Then màn nhắc hiện không có hiệu ứng trượt và không có màn vòng xoay riêng của cổng khóa máy | widget + thủ công trên máy |
| AC2 | Given Trang chủ đang hiện thông báo "chưa cập nhật được" (hoặc thẻ lỗi) và mất mạng, When bấm thử lại hoặc kéo tải lại, Then thông báo/thẻ lỗi không biến mất rồi hiện lại (không có khung hình nào thiếu nó) | widget (test hồi quy) |
| AC3a | Given consent tải lỗi lúc mở app, When có mạng lại và người dùng kéo tải lại Trang chủ, Then app gọi lại consent và Trang chủ hiện lịch hôm nay | widget (test hồi quy, fail trên code hiện tại) |
| AC3b | Given consent tải lỗi lúc mở app, When app quay lại foreground (`resumed`) khi đã có mạng, Then Trang chủ tự tải được | widget |
| AC3c | Given người dùng đã rút consent `health_data` (server trả không có), When kéo tải lại, Then Trang chủ vẫn không hiện dữ liệu sức khỏe | widget |
| AC4 | Given máy đang khóa và màn nhắc hiện trên màn khóa, When bấm "Đã uống", Then các liều của cữ đó được ghi vào outbox (một bản ghi mỗi liều, cùng `client_uuid` nếu bấm lại), nhắc lặp bị hủy, không cần mở khóa | widget + thủ công trên máy |
| AC4b | Given máy đang khóa, Then màn nhắc không hiện tên thuốc, liều (QD-26) | widget (giữ test có sẵn `lockscreen_privacy_gate_test.dart`) |
| AC4c | Given máy khóa, màn nhắc toàn màn hình đang hiện, When bấm "Đã uống" và màn tự đóng, Then quay về màn khóa, không hiện Trang chủ hay màn mở khóa | thủ công trên máy |
| AC6a | Given thông báo nhắc đang hiện (máy khóa hoặc mở), When bấm nút "Đã uống" trên thông báo, Then app không mở lên; mọi liều chưa ghi của cữ đó vào outbox; thông báo và nhắc lặp của cữ bị hủy; có phiên hợp lệ và có mạng thì liều được gửi lên server | unit (handler nền với fake store, fake sync) + thủ công trên máy |
| AC6b | Given bấm "Đã uống" trên thông báo hai lần, hoặc bấm trên thông báo rồi mở màn nhắc, Then mỗi liều chỉ có một bản ghi (khử trùng `client_uuid`, upsert `(medication_schedule_id, scheduled_at)`) | unit |
| AC6c | Given mất mạng hoặc phiên hết hạn lúc bấm nút trên thông báo, Then liều vẫn nằm trong outbox và được đồng bộ ở lần app mở kế tiếp; không xóa phiên ở isolate nền | unit |
| AC6d | Thông báo và nút không hiện tên thuốc, liều (QD-26) | unit (kiểm title/body/action) |
| AC5 | Given xác nhận xong mọi liều trên màn nhắc (thường hoặc Chế độ đơn giản), When đã qua tối đa 5 giây, Then màn nhắc tự đóng, kể cả animation chưa xong | widget (fake clock) |
| AC7 | Bộ test mobile chạy lại: không có test fail mới so với baseline | `flutter test` |

## 9. Câu hỏi mở

Đã chốt 2026-12-03 (người dùng đồng ý mặc định):

- Q1: một task, plan chia theo B1–B6.
- Q2: cho ghi "Đã uống" khi máy khóa, không xác thực; một lần bấm xác nhận cả cữ.
- Q3: AC5 áp dụng cả Chế độ đơn giản và cữ nhiều thuốc.
- Q4: tối đa 5 giây, giữ 2,6 giây hiện tại.
- Bổ sung: bấm "Đã uống" trên thông báo thì ghi và đồng bộ, không mở app (B6).

Còn mở: không.

## 10. Giả định

- Người dùng đã cài APK build từ `origin/main` `2730b66a` sau lần sửa trước.
- Máy Android 10 trở lên; quyền full-screen intent đã cấp.
- B3 gồm cả trường hợp Render ngủ làm request consent quá 20 giây.
- B6: "màn hình thông báo" hiểu gồm cả nút trên thông báo và màn nhắc toàn màn hình trên màn khóa; cả hai không mở app vào Trang chủ.
- B6 chỉ Android (dự án hiện chỉ build Android); iOS ngoài phạm vi.

## 11. Phát sinh

- `scope.py --stage requirement` báo 3 file `[NGOÀI]`: `.agents/core.md`, `AGENTS.md`, `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`. Đây là thay đổi chưa commit có sẵn trong checkout `D:\Captone\DrugTime` từ trước, agent không sửa (`evidence/requirement-scope.log`). Cần người dùng xác nhận.

- `AGENTS.md` ghi "Redis (RQ)", code dùng Celery với broker RabbitMQ (`backend/src/drugtime/shared/config.py:15`). Ngoài phạm vi task.

## 12. Size

- `size`: L
- Lý do: 6 vấn đề, thêm handler nền cho thông báo, chạm ghi nhận liều (vùng rủi ro), consent (phân quyền), màn khóa (dữ liệu sức khỏe), luồng khởi động app; có thể chạm native Android.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261203-reminder-lockscreen-home requirement`, sau đó agent làm `03-plan.md` (`wf-plan`).
- Cập nhật lần cuối: 2026-12-03, Claude Code
