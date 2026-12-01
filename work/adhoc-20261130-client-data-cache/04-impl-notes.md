---
task: adhoc-20261130-client-data-cache
stage: implement
owner: Ngọc Việt
started_at: 2026-11-30 
status: approved
approved_by: Ngọc Việt
approved_at: 2026-11-30 21:57 +0700
content_hash: sha256:e997e9594e572398
inputs:
  01-requirement.md: sha256:acdd69fd526e2482
  03-plan.md: sha256:20936e5ba09bf98d
---

# adhoc-20261130-client-data-cache · Implement

## 1. Tiến độ

Mọi lệnh chạy trong `frontend/mobile`. Log ở `work/adhoc-20261130-client-data-cache/evidence/`.

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `StaleDataNotice` mới; kiểm qua test của P4, P6 và `flutter analyze` | `implement-P4.log`, `implement-P6.log` |
| P2 | xong | `flutter test test/features/profile/profile_controller_test.dart`: 16 pass | `implement-P2.log` |
| P3 | xong | `flutter test test/features/home/home_schedule_controller_test.dart`: 13 pass (gồm test rút quyền khi đang làm mới, thêm ở P7) | `implement-P3.log` |
| P4 | xong | `flutter test test/features/home/home_screen_test.dart`: 10 pass | `implement-P4.log` |
| P5 | xong | `flutter test test/features/adherence_history/adherence_history_controller_test.dart`: 18 pass | `implement-P5.log` |
| P6 | xong | `flutter test test/features/adherence_history/adherence_history_screen_test.dart`: 20 pass (quay lại tab vẫn thấy `DoseHistoryTile`, không có `HistoryLoadState`, repo nhận đúng 1 GET mới; kéo để tải lại; lần đầu có load state; stale; 403). `flutter test test/features/adherence_history/adherence_history_app_lifecycle_test.dart`: 21 pass (gồm `leaving tab keeps history in memory` và các ca nền/đăng xuất/401/consent/403 có sẵn) | `implement-P6.log`, `implement-P6-lifecycle.log` |
| P7 | xong | Kết quả trễ sau rút quyền / đổi patient bị bỏ: Lịch nhắc (`revoke()`, `setPatient`) trong log P5; Trang chủ (`setAccess(p, false)`, `setAccess('p2', true)`) trong log P3 | `implement-P5.log`, `implement-P3.log` |
| P8 | xong | `flutter test test/features/medication/`: 237 pass, 1 fail là S07 có sẵn trong baseline. Gồm 4 test `refreshIfStale` (không cũ 0 request; cũ 1 request; lỗi thì lần sau thử lại; bỏ qua trước lần tải đầu và sau `clear()`) | `implement-P8.log` |
| P9 | xong | `flutter test test/features/medication/medication_stale_refresh_test.dart`: 3 pass | `implement-P9.log` |
| P10 | xong | `flutter test test/features/profile/cached_health_setup_repository_test.dart`: 5 pass | `implement-P10.log` |
| P11 | xong | `flutter test test/app/client_cache_account_switch_test.dart`: 1 pass. Kiểm ngược: tắt `catalog.clear()` thì test fail (`Expected: <2> Actual: <1>`), rồi khôi phục | `implement-P11.log` |
| P12 | xong | `dart format` 22 file đã đổi; `flutter analyze` (chạy lại sau lần sửa cuối): 14 info, cả 14 ở file task không sửa (`adherence_month_screen`, `account_deletion_screen`, 3 file test), không có lỗi mới | `implement-P12-analyze.log` |
| P13 | xong | `flutter test -r expanded` (chạy lại sau lần sửa cuối): 1990 pass, 2 skip, 15 fail. So theo tên với baseline: đúng 15 test fail có sẵn, không có fail mới | `implement-final-frontend.log`, `implement-final-failures.txt`, `implement-baseline-failures.txt` |
| P14 | xong | Grep diff và file mới tìm `SharedPreferences`, `dart:io`, `File(`, sqflite/SQLite/`Database`, secure storage, `path_provider`, Hive, `writeAsString`: 0 kết quả | `implement-P14-storage-grep.log` (rỗng) |
| R1 (review M1) | xong | `profile_controller.dart`: cờ `_loadFailed` riêng, chỉ bật khi `load()` lỗi, tắt khi bắt đầu tải, bắt đầu lưu hoặc `clear()`; `stale` cần cờ này. Lưu hồ sơ lỗi không còn làm Trang chủ hiện "Chưa cập nhật được". 2 test mới ("failed save keeps real error and is not stale", "failed save after a stale reload clears stale"). `flutter test test/features/profile/profile_controller_test.dart test/features/home`: 150 pass. Kiểm ngược: bỏ `_loadFailed &&` khỏi getter thì cả 2 test fail, rồi khôi phục | `implement-M1.log` |
| R2 (review M2) | xong | `my_medications_screen.dart`: thêm `WidgetsBindingObserver`; khi `resumed` mà tab Thuốc đang hiện thì gọi `refreshIfStale()` trong microtask (sau khi `app.dart` đã `markStale()` cùng lượt). 1 test mới "returning to the app while on My Medications refreshes (AC11)". `flutter test test/features/medication`: 238 pass, 1 fail là S07 có sẵn; chạy riêng 2 file test của R1, R2: 22 pass. Kiểm ngược: bỏ nhánh resume thì test mới fail, rồi khôi phục | `implement-M2.log` |
| R3 | xong | `dart format` 4 file (không đổi gì); `flutter analyze` thư mục profile/medication (lib và test): không có vấn đề. `flutter test -r expanded` toàn bộ mobile: 1993 pass, 2 skip, 15 fail (đúng số fail baseline; pass tăng 3 bằng 3 test mới) | `implement-final-frontend-rework.log` |

`python .agents/scripts/scope.py adhoc-20261130-client-data-cache --stage implement`: exit 0, "mọi thay đổi nằm trong phạm vi" (`implement-scope.log`; chạy lại sau R1, R2: exit 0, 0 file `[NGOÀI]`, `implement-scope-rework.log`).

Vòng sửa sau review (R1–R3): người dùng chọn sửa ngay 2 phát hiện Medium của `06-review.md` và đã reopen implement.

## 2. File đã thay đổi

Submodule `frontend`, nhánh `feat/adhoc-20261130-client-data-cache` (tạo từ `origin/main` `89bdb66`). Chưa commit.

| Submodule | Nhánh | File |
|---|---|---|
| frontend | feat/adhoc-20261130-client-data-cache | `mobile/lib/shared/widgets/stale_data_notice.dart` (thêm) |
| frontend | 〃 | `mobile/lib/features/profile/presentation/state/profile_controller.dart` |
| frontend | 〃 | `mobile/lib/features/home/presentation/home_schedule_controller.dart` |
| frontend | 〃 | `mobile/lib/features/home/presentation/home_screen.dart` |
| frontend | 〃 | `mobile/lib/features/adherence_history/presentation/state/adherence_history_controller.dart` |
| frontend | 〃 | `mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart` |
| frontend | 〃 | `mobile/lib/features/medication/presentation/state/medication_controller.dart` |
| frontend | 〃 | `mobile/lib/features/medication/presentation/screens/my_medications_screen.dart` |
| frontend | 〃 | `mobile/lib/app/app_shell.dart` |
| frontend | 〃 | `mobile/lib/app/app.dart` |
| frontend | 〃 | `mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart` |
| frontend | 〃 | `mobile/lib/features/profile/data/repositories/cached_health_setup_repository.dart` (thêm) |
| frontend | 〃 | `mobile/lib/main.dart` |
| frontend | 〃 | `mobile/test/features/profile/profile_controller_test.dart` |
| frontend | 〃 | `mobile/test/features/home/home_schedule_controller_test.dart` |
| frontend | 〃 | `mobile/test/features/home/home_screen_test.dart` |
| frontend | 〃 | `mobile/test/features/adherence_history/adherence_history_controller_test.dart` |
| frontend | 〃 | `mobile/test/features/adherence_history/adherence_history_screen_test.dart` |
| frontend | 〃 | `mobile/test/features/medication/medication_controller_test.dart` |
| frontend | 〃 | `mobile/test/features/medication/medication_stale_refresh_test.dart` (thêm) |
| frontend | 〃 | `mobile/test/features/profile/cached_health_setup_repository_test.dart` (thêm) |
| frontend | 〃 | `mobile/test/app/client_cache_account_switch_test.dart` (thêm) |
| frontend | 〃 | `mobile/test/features/adherence_history/adherence_history_app_lifecycle_test.dart` |

## 3. Kết quả test cuối

`flutter test -r expanded` (toàn bộ mobile, sau vòng sửa R1–R2): 1993 pass, 2 skip, 15 fail (`implement-final-frontend-rework.log`); trước vòng sửa: 1990 pass, 2 skip, 15 fail. 15 test fail trùng tên với baseline đo trước khi sửa (`implement-baseline-failures.txt`): `adherence_demo_bootstrap`, `food_warning_flow` ×2, `patient_switcher_home_entry` ×2, `interaction_flow` ×5, `medication_screens` S07, `profile_layout` ×2, `mascot_artwork` ×2. Không có test fail mới, không có test baseline nào tự hết fail.

Truy vết AC → test:

| AC | Test |
|---|---|
| AC1 | `home_screen_test` (quay lại giữ tên, không skeleton, gọi API 1 lần); `profile_controller_test` (reload giữ hồ sơ) |
| AC2 | `adherence_history_controller_test` (refresh giữ `history`, `loading == false`); `adherence_history_screen_test` (quay lại tab vẫn thấy `DoseHistoryTile`, 1 GET mới; kéo để tải lại); `adherence_history_app_lifecycle_test` (`leaving tab keeps history in memory`) |
| AC3 | `home_schedule_controller_test` (load lại giữ `day`) |
| AC4 | `home_screen_test` (lần đầu có skeleton); `adherence_history_screen_test` (lần đầu có load state); `adherence_history_controller_test` (refresh khi chưa có dữ liệu = load) |
| AC5 | `home_schedule_controller_test` (3 loại lỗi mất quyền xoá dữ liệu; rút quyền khi đang làm mới bỏ kết quả trễ); `adherence_history_controller_test` (403 xoá, kết quả trễ sau `revoke()` bị bỏ); `adherence_history_screen_test` (refresh 403 xoá); `profile_controller_test` (forbidden xoá) |
| AC6 | `home_schedule_controller_test` (đổi patient); `adherence_history_controller_test` (kết quả trễ sau `setPatient` bị bỏ) |
| AC7 | `client_cache_account_switch_test`; `cached_health_setup_repository_test` (`clear()`) |
| AC8 | Grep P14: 0 kết quả |
| AC9 | `cached_health_setup_repository_test` (≤ 24h 1 request; quá 24h gọi lại; lỗi không giữ) |
| AC10 | `medication_controller_test` (không cũ thì 0 request, cũ thì 1, lỗi thì lần sau thử lại); `medication_stale_refresh_test` (xác nhận liều Trang chủ rồi vào Thuốc của tôi tải lại 1 lần, vào lại không tải thêm) |
| AC11 | `medication_stale_refresh_test` (app trở lại thì lần vào tab sau tải lại; app trở lại khi đang ở tab Thuốc thì tải lại ngay, R2); test lifecycle có sẵn của Lịch nhắc |
| AC12 | `profile_controller_test` (gồm 2 test R1: lưu lỗi không bật `stale`), `home_schedule_controller_test`, `adherence_history_controller_test` (lỗi mạng giữ dữ liệu + `stale`); `home_screen_test`, `adherence_history_screen_test` (hiện `stale-data-notice`) |
| AC13 | P12 + P13 |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- `HomeScheduleController` dùng cờ `stale` riêng thay vì đặt `failed = true` khi làm mới thất bại mà vẫn giữ lịch. Lý do: `home_dose_timeline.dart` (ngoài plan) hiện thẻ lỗi mỗi khi `failed` là true; giữ `failed == false` khi còn dữ liệu nên không phải sửa file đó.
- AC3 kiểm ở mức controller (`HomeScheduleController.load()` không xoá `day`); màn Trang chủ kiểm qua AC1 (không có skeleton khi quay lại).
- Lịch nhắc: `refresh()` chỉ giữ dữ liệu khi `history != null && error == null && !_revoked && _patientId != null`; ngược lại chạy như `load()`. Lỗi mất quyền (401/403/consent) trong lúc refresh luôn xoá dữ liệu ngay; chỉ lỗi mạng/server mới giữ dữ liệu và bật `stale`.
- Lịch nhắc không còn xoá dữ liệu khi rời tab; vẫn xoá khi app vào nền (`paused`/`hidden`) và khi đăng xuất / rút consent như trước.
- `MyMedicationsScreen.didUpdateWidget` gọi `refreshIfStale()` sau frame: test P9 phát hiện gọi trực tiếp làm `notifyListeners()` chạy trong lúc build (`setState() or markNeedsBuild() called during build`).
- `markStale()` được gọi ở 4 chỗ: `_confirmHomeDose` khi liều `synced`, app trở lại (`resumed` + đã đăng nhập), `DoseReminderScreen._confirmItem` và nhánh `confirmAll()` của cùng màn (cả hai đều trừ tồn kho). `MedicationScope.maybeOf` mới thêm để màn nhắc không lỗi khi mở ngoài scope.
- `CachedHealthSetupRepository` chỉ cache `allergens()` / `conditions()` (danh mục chung). `read()` / `save()` hồ sơ của người dùng luôn gọi server. Cache nằm trong RAM; `app.dart` gọi `clear()` khi `switchedUser` (gồm cả đăng xuất, vì user chuyển về `null`).
- R1: `ProfileController.stale` chỉ đúng khi lần **tải** gần nhất lỗi (`_loadFailed`). Lưu lỗi giữ `error` để `ProfileNotices` hiện thông báo thật. Trường hợp lưu thành công nhưng tải lại lỗi vẫn hiện `notice` "Đã lưu. Chưa tải lại được hồ sơ…", không tính là `stale`.
- R2: `MyMedicationsScreen` nghe lifecycle. Dùng microtask thay cho gọi thẳng để chắc chắn `app.dart` đã `markStale()` trong cùng lượt `resumed`, không phụ thuộc thứ tự observer.
- `MedicationController.load()` chỉ bỏ cờ `stale` khi tải thành công, để lần làm mới lỗi sau khi xác nhận liều sẽ được thử lại ở lần vào tab kế tiếp.
- Test `home_screen_test` "quay lại Trang chủ" kiểm tên người dùng và không có skeleton; phần "liều vẫn còn" kiểm ở controller (`reload keeps today until the result arrives`).

## 6. Phát sinh

Mọi file sửa nằm trong bảng của plan (`implement-scope.log`). Một điểm đã được người dùng quyết:

- **Câu chữ thông báo trên Trang chủ.** `StaleDataNotice` ghi "Chưa cập nhật được · kéo xuống để thử lại", nhưng `home_screen.dart` không có `RefreshIndicator` (grep không thấy), nên Trang chủ không kéo xuống được. Thông báo vẫn chạm được để thử lại (`onRetry: _load`). Lịch nhắc có kéo để tải lại nên câu chữ đúng ở đó.
  - Đề xuất A (mặc định, không đổi plan): đổi câu chung thành "Chưa cập nhật được · chạm để thử lại" trong `stale_data_notice.dart` (file đã có trong plan), vì cả hai màn đều truyền `onRetry`.
  - Đề xuất B: thêm `RefreshIndicator` cho Trang chủ. Việc này đổi cách cuộn của màn chính, cần mở lại plan.
  - Quyết định (2026-11-30, Ngọc Việt): giữ nguyên câu chữ, không làm A hay B.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: duyệt implement bằng `python .agents/scripts/gate.py approve adhoc-20261130-client-data-cache implement` (vòng sửa R1–R3), rồi chạy lại giai đoạn test (`wf-test`) để cập nhật 05 và test case, sau đó review lại. Chưa commit; khi được yêu cầu thì commit `frontend` trên nhánh `feat/adhoc-20261130-client-data-cache` và artifact `work/` trên nhánh superproject cùng tên.
- Cập nhật lần cuối: 2026-11-30, Claude Code
