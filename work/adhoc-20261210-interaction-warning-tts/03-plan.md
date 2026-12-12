---
task: adhoc-20261210-interaction-warning-tts
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 15:47 +0700
content_hash: sha256:c75b2002d0e577e0
inputs:
  01-requirement.md: sha256:fbcc86c8548ca023
---

# adhoc-20261210-interaction-warning-tts · Plan

## 1. Giải pháp

Mọi xử lý chạy trên máy, chỉ trong `frontend/mobile`. Backend và API giữ nguyên.

Luồng: `InteractionCheckResult` (đã có) → hàm thuần tạo văn bản đọc → nút loa `ReadAloudButton` → `SpeechReader` → engine TTS của hệ điều hành.

Thành phần:

1. **`SpeechReader`** (`lib/core/speech/speech_reader.dart`): lớp trừu tượng `isVietnameseAvailable()`, `speak(text)`, `stop()`, callback `onDone`. Bản thật là `FlutterTtsSpeechReader`, bọc package `flutter_tts`:
   - đặt `vi-VN`;
   - tốc độ chậm (`setSpeechRate`, hằng số đặt tên, khoảng 0.4 trên Android, iOS chỉnh tương ứng);
   - `awaitSpeakCompletion(true)`;
   - iOS dùng audio category `playback` để vẫn đọc khi máy đang ở chế độ im lặng.

   Cách làm theo pattern `ReminderSoundNative` (lớp trừu tượng + bản thật) đang có ở `core/notification/`.
2. **Hàm tạo văn bản đọc** (`presentation/interaction_speech_text.dart`), là hàm thuần nên unit test được:
   - `buildInteractionSpeech(result)`: câu tóm tắt (số tương tác; nói "chống chỉ định" nếu `hasContraindication`) → các tương tác xếp theo `severityLevel` giảm dần, mỗi mục gồm tên hai thuốc (ưu tiên `medicationXName`, không có thì dùng `ingredientXName`) + nhãn mức độ + `warningMessage` → thuốc chưa đủ dữ liệu → `disclaimer` (bỏ qua nếu rỗng).
   - `buildInsufficientDataSpeech(result)`: "chưa đủ dữ liệu" + tên từng thuốc + lý do + `disclaimer`. Không bao giờ chứa câu "không có tương tác" (QD-37).
   - `interactionSeverityTitle(level)`: chuyển nguyên switch nhãn mức độ đang có ở `InteractionAccordionCard` (l.382–412) ra đây. Thẻ hiển thị và lời đọc cùng gọi một hàm nên nhãn không lệch nhau (AC2).
3. **`ReadAloudButton`** (`presentation/widgets/read_aloud_button.dart`): `StatefulWidget` + `WidgetsBindingObserver`.
   - Nhận `text` và `SpeechReader`. Bấm thì đọc; đang đọc mà bấm thì `stop()`.
   - `dispose()` gọi `stop()`, nên mọi đường đóng hộp thoại đều dừng đọc (AC5). `AppLifecycleState.paused`/`hidden` cũng gọi `stop()` (AC6).
   - Không có giọng `vi-VN` hoặc engine báo lỗi: hiện dòng thông báo ngay dưới nút. Không dùng SnackBar vì SnackBar bị hộp thoại che (AC7).
   - Có `Semantics` label "Nghe cảnh báo", vùng chạm ≥ 48dp (AC1).
4. **Hộp thoại**: `InteractionWarningDialog` và `InsufficientDataDialog` nhận thêm tham số tùy chọn `SpeechReader? speechReader`, mặc định `FlutterTtsSpeechReader()`. `showInteractionWarningDialog` / `showInsufficientDataDialog` chuyển tiếp tham số này. Nơi gọi (`add_medication_screen.dart`, `edit_medication_screen.dart`) không phải sửa.
   - Nút loa đặt ở hàng tiêu đề, thay `SizedBox(width: 32)` bên phải l.115 (`InteractionWarningDialog`); ở `InsufficientDataDialog` đặt ở banner tiêu đề.
   - Nâng mọi `fontSize` dưới 14 trong hai hộp thoại và `InteractionAccordionCard` lên 14 (AC9), dùng một hằng số cỡ chữ tối thiểu. Không áp cho `showInteractionNetworkErrorDialog` vì ngoài phạm vi `01`.
5. **Nền tảng**: Android 11+ cần khai báo `<queries><intent><action android:name="android.intent.action.TTS_SERVICE"/></intent></queries>` thì `flutter_tts` mới thấy engine. iOS không cần quyền trong `Info.plist`.

**Đã cân nhắc và bỏ:**
- Dịch vụ TTS đám mây (Google Cloud, FPT.AI): chất lượng giọng tốt hơn, nhưng gửi tên thuốc ra ngoài (trái tinh thần QD-41 và giả định Q3), cần key, tốn phí.
- Dùng trực tiếp `Semantics` cho TalkBack/VoiceOver: người lớn tuổi hiếm khi bật trình đọc màn hình, nên không giải quyết được nhu cầu.
- Truyền `SpeechReader` qua DI toàn cục ở `main.dart`/`app.dart`: phải sửa thêm 2 file lớn. Tham số tùy chọn có mặc định đủ để thay bằng bản giả khi test.

### 1b. Vòng sửa sau review (2026-12-10)

Nguồn: `06-review.md` phát hiện H1, M1, M2, M3 (người dùng chọn sửa cả bốn). Thiết kế ở §1 giữ nguyên, chỉ đổi hợp đồng và cách cài đặt của `SpeechReader`:

- **Hợp đồng `SpeechReader`** (ghi trong doc comment): `speak()` hoàn tất khi đọc xong **hoặc khi `stop()` được gọi**, trên mọi nền tảng. Ném `SpeechException` có `reason` thuộc `voiceMissing` (thiếu giọng `vi-VN`) hoặc `engineError` (engine lỗi). `SpeechUnavailableException` đổi thành `SpeechException`.
- **H1** (dừng trong lúc cấu hình vẫn đọc): `FlutterTtsSpeechReader` giữ bộ đếm lượt `_generation`. `speak()` lấy số lượt lúc bắt đầu; `stop()` tăng bộ đếm. Sau `_configure()`, nếu số lượt đã đổi thì return, không gọi `_tts.speak`.
- **M3** (iOS: `stop` không trả kết quả cho `speak`, nên Future treo): `speak()` trả Future của một `Completer` riêng. Completer hoàn tất khi plugin báo xong, hoặc ngay trong `stop()`. Không còn phụ thuộc việc plugin có trả `speakResult` khi bị hủy.
- **M1** (bỏ qua kết quả 0): plugin trả `0` mà số lượt không đổi (không phải người dùng dừng) thì hoàn tất bằng lỗi `SpeechException(engineError)`. Plugin trả `0` sau khi đã `stop()` thì coi là dừng bình thường.
- **M2** (bắt lỗi hẹp, báo sai nguyên nhân): `speak()` gói mọi ngoại lệ từ plugin (kể cả lỗi khi cấu hình) thành `SpeechException`. Thiếu giọng là `voiceMissing`; còn lại là `engineError`. `ReadAloudButton._toggle` tạo reader bên trong `try` và có `catch` chung cuối cùng. Hiển thị hai thông báo riêng:
  - `voiceMissing`: "Máy chưa có giọng đọc tiếng Việt. …" (giữ câu cũ);
  - `engineError`: "Không đọc được lúc này. Vui lòng thử lại."
- Test cho adapter: `speech_reader_test.dart` mock method channel `flutter_tts` (Android là `speak` trả 1/0; iOS là `stop` không trả `speak`), có trường hợp cấu hình chậm (`isLanguageAvailable` trả về sau một `Completer` do test điều khiển, không dùng `sleep`).
- L4: chạy `dart format` trên các file của task. L1–L3 không sửa vòng này (người dùng chỉ chọn H1–M3).

## 2. Khảo sát

Nguồn nghiệp vụ: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` §11 (QD-37, QD-41), dòng 103 (QD-20/C-18), §13 (QD-43). Trạng thái đều ✅, khớp mục "Quyết định nghiệp vụ áp dụng" của `01`. Không có điểm mới phải reopen.

| File đã đọc | Điều rút ra |
|---|---|
| `mobile/lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart` | `InteractionWarningDialog` l.20–344: hàng tiêu đề l.85–117 có ô trống 32px bên phải để đặt nút loa; banner tiêu đề theo mức độ l.38–63; danh sách l.155–266; nút "Quay lại chỉnh sửa"/"Đã hiểu & Tiếp tục" trả `false`/`true`. `InteractionAccordionCard` l.347–688, switch nhãn mức độ l.382–412. `InsufficientDataDialog` l.702–844. Cỡ chữ 10–13sp ở l.137, 160, 197, 211, 247, 256, 297, 329, 474, 486, 555, 563, 583, 618, 658, 673. |
| `mobile/lib/features/interaction_check/domain/entities/interaction_check_result.dart` | Các field dùng để đọc; `maxSeverity`, `hasContraindication`. |
| `mobile/test/features/interaction_check/interaction_check_test.dart` | Đã có widget test cho cả hai hộp thoại (l.90–354), mở qua `show*Dialog` và kiểm giá trị trả về. Mở rộng ở đây cho AC5, AC9–AC11. |
| `mobile/lib/core/notification/reminder_sound_native.dart` | Pattern lớp trừu tượng + bản thật cho dịch vụ nền tảng; có `play`/`stop`/`onPreviewDone`, tương tự TTS. |
| `mobile/pubspec.yaml` | Chưa có package TTS. Trong các file sinh tự động, chỉ `pubspec.lock` được git theo dõi. |
| `mobile/android/app/build.gradle.kts`, `AndroidManifest.xml` | `minSdk = 24`; đã có khối `<queries>` (l.110) để thêm intent `TTS_SERVICE`. |
| `mobile/lib/app/theme/app_theme.dart` l.182, `app.dart` l.1258 | Cỡ chữ hệ thống bị kẹp tối đa 1.5 lần, dùng làm biên trên cho AC10. |
| `mobile/lib/app/theme/simple_mode_theme.dart` | Token QA.03 (≥ 48dp). Dùng `SimpleModeSizes.minTapTarget` cho nút loa. |

### Quyết định nghiệp vụ áp dụng

| Quy tắc (nguồn) | AC | Bước | Test |
|---|---|---|---|
| QD-37 §11: ba trạng thái tách rõ | AC2, AC3 | P3 | `interaction_speech_text_test`: "insufficient speech never claims no interaction", "contraindication announced first" |
| QD-41 §11: không gửi dữ liệu sức khỏe ra dịch vụ ngoài | AC8 | P2 (chỉ engine hệ điều hành) | Manual AC8 ở chế độ máy bay |
| QD-20/C-18: xác nhận bằng giọng nói hoãn sang giai đoạn 2 | — | Không làm nhận giọng nói | — |
| QD-43 §13: chế độ đơn giản | — | Không dùng (Q2 = không tự đọc) | — |

## 3. File sẽ thay đổi (ranh giới phạm vi)

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| frontend | `mobile/pubspec.yaml` | sửa | Thêm dependency `flutter_tts` |
| frontend | `mobile/pubspec.lock` | sửa | Khóa phiên bản sau `flutter pub add` |
| frontend | `mobile/android/app/src/main/AndroidManifest.xml` | sửa | Khai báo `queries` intent `TTS_SERVICE` |
| frontend | `mobile/lib/core/speech/speech_reader.dart` | thêm | `SpeechReader` + `FlutterTtsSpeechReader` |
| frontend | `mobile/lib/features/interaction_check/presentation/interaction_speech_text.dart` | thêm | Hàm tạo văn bản đọc, nhãn mức độ dùng chung |
| frontend | `mobile/lib/features/interaction_check/presentation/widgets/read_aloud_button.dart` | thêm | Nút loa: bật/tắt, dừng khi dispose/xuống nền, báo lỗi |
| frontend | `mobile/lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart` | sửa | Gắn nút loa, tham số `speechReader`, nâng cỡ chữ, dùng hàm nhãn chung |
| frontend | `mobile/test/features/interaction_check/interaction_speech_text_test.dart` | thêm | Unit test văn bản đọc |
| frontend | `mobile/test/features/interaction_check/read_aloud_button_test.dart` | thêm | Widget test nút loa với bản giả |
| frontend | `mobile/test/core/speech/speech_reader_test.dart` | thêm | Test adapter `FlutterTtsSpeechReader` với method channel giả (H1, M1, M2, M3) |
| frontend | `mobile/test/features/interaction_check/interaction_check_test.dart` | sửa | Test hộp thoại: có nút loa, dừng khi đóng, cỡ chữ, tràn layout, không tự đọc |

## 4. Checklist

- [ ] P0 [frontend] Thoát nhánh đang dở `feat/notification-inbox-redesign`, tạo nhánh task từ `main` theo `wf-git` — file: — — AC: — — xong khi: `git -C frontend branch --show-current` = `feat/adhoc-20261210-interaction-warning-tts`, working tree sạch.
- [ ] P1 [frontend] `flutter pub add flutter_tts`, thêm intent `TTS_SERVICE` vào `<queries>` — file: `mobile/pubspec.yaml`, `mobile/pubspec.lock`, `mobile/android/app/src/main/AndroidManifest.xml` — AC: AC8 — xong khi: `flutter pub get` exit 0, `flutter analyze` không có lỗi mới.
- [ ] P2 [frontend] Viết `SpeechReader` (abstract) và `FlutterTtsSpeechReader`: `vi-VN`, hằng số tốc độ chậm, `awaitSpeakCompletion`, iOS category `playback`, `isVietnameseAvailable()` qua `isLanguageAvailable('vi-VN')`; bắt lỗi từ plugin rồi trả về để nút hiện thông báo, không ném ra ngoài — file: `mobile/lib/core/speech/speech_reader.dart` — AC: AC7, AC8 — xong khi: analyze sạch; bản thật kiểm bằng manual ở P8.
- [ ] P3 [frontend] Viết `interactionSeverityTitle`, `buildInteractionSpeech`, `buildInsufficientDataSpeech` kèm test, làm test trước — file: `mobile/lib/features/interaction_check/presentation/interaction_speech_text.dart`, `mobile/test/features/interaction_check/interaction_speech_text_test.dart` — AC: AC2, AC3 — xong khi: test của file này pass.
- [ ] P4 [frontend] Viết `ReadAloudButton` kèm widget test dùng `FakeSpeechReader` — file: `mobile/lib/features/interaction_check/presentation/widgets/read_aloud_button.dart`, `mobile/test/features/interaction_check/read_aloud_button_test.dart` — AC: AC1, AC4, AC6, AC7 — xong khi: test của file này pass.
- [ ] P5 [frontend] Gắn nút vào hai hộp thoại, thêm tham số `speechReader` cho widget và hàm `show*`, đổi `InteractionAccordionCard` sang dùng `interactionSeverityTitle`; chỉ tạo `FlutterTtsSpeechReader` mặc định khi người dùng bấm loa, để mở hộp thoại không gọi tới plugin — file: `mobile/lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart` — AC: AC1, AC2, AC3, AC5, AC11 — xong khi: test hộp thoại cũ (l.90–354) vẫn pass, test mới AC5/AC11 pass.
- [ ] P6 [frontend] Nâng các cỡ chữ < 14 lên hằng số tối thiểu 14 trong hai hộp thoại và thẻ accordion; kiểm tràn layout ở 360dp × scale 1.5 — file: `mobile/lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart`, `mobile/test/features/interaction_check/interaction_check_test.dart` — AC: AC9, AC10 — xong khi: test AC9/AC10 pass, không có exception overflow.
- [ ] P7 [frontend] Chạy toàn bộ: `flutter analyze`, `flutter test --reporter failures-only`, lưu log vào `work/adhoc-20261210-interaction-warning-tts/evidence/` — file: — — AC: tất cả mức unit — xong khi: exit 0 cả hai.
- [ ] P8 [frontend] Kiểm tay trên Android thật và iPhone thật, chế độ máy bay, đủ 3 ca (chống chỉ định, nhiều mức, chưa đủ dữ liệu) + máy không có giọng `vi-VN`; ghi kết quả vào `04-impl-notes.md` — file: — — AC: AC7, AC8 — xong khi: ghi đủ thiết bị, phiên bản OS và kết quả từng ca.

Vòng sửa sau review (H1–M3):

- [ ] P9 [frontend] Viết `speech_reader_test.dart` trước (RED): cấu hình chậm + `stop()` chen giữa thì không gọi `speak` của plugin; `speak` hoàn tất sau `stop()` dù plugin không trả kết quả (mô phỏng iOS); plugin trả `0` thì ném `SpeechException(engineError)`, trả `0` sau `stop()` thì không ném; `isLanguageAvailable` false thì `voiceMissing`; `setSpeechRate` ném `PlatformException` thì `engineError` — file: `mobile/test/core/speech/speech_reader_test.dart` — AC: AC4, AC5, AC6, AC7 — xong khi: các test chạy và fail đúng chỗ trên code hiện tại, có log `evidence/implement-P9-red.log`.
- [ ] P10 [frontend] Sửa `FlutterTtsSpeechReader` theo §1b (bộ đếm lượt, `Completer` riêng, xét kết quả `0`, `SpeechException` + `reason`) — file: `mobile/lib/core/speech/speech_reader.dart` — AC: AC4, AC5, AC6, AC7 — xong khi: test của P9 pass.
- [ ] P11 [frontend] Sửa `ReadAloudButton`: tạo reader trong `try`, `catch` chung, hai thông báo theo `reason`; cập nhật `FakeSpeechReader` và test (thêm "shows retry message on engine error", "unexpected error shows retry message"; đổi tên exception) — file: `mobile/lib/features/interaction_check/presentation/widgets/read_aloud_button.dart`, `mobile/test/features/interaction_check/read_aloud_button_test.dart` — AC: AC7 — xong khi: test của file này pass.
- [ ] P12 [frontend] `dart format` các file của task; chạy lại `flutter analyze` và toàn bộ `flutter test`; cập nhật `testcases.json` (thêm test case cho engine lỗi và dừng trong lúc cấu hình), rồi `validate`/`build`/`merge` — file: `mobile/**` của bảng trên, `docs` `Test_Cases.xlsx` — AC: tất cả mức unit — xong khi: analyze sạch, full test exit 0, Excel `merge` exit 0.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `interaction_speech_text_test`: "summary counts interactions and announces contraindication" | AC2 | frontend |
| "orders findings by severity descending" | AC2 | frontend |
| "uses same severity title as card" (so `interactionSeverityTitle` với text trong thẻ hiển thị) | AC2 | frontend |
| "falls back to ingredient name when medication name is null" | AC2 | frontend |
| "skips empty disclaimer" | AC2 | frontend |
| "insufficient speech lists every medication and never claims no interaction" | AC3 | frontend |
| `read_aloud_button_test`: "has semantics label and 48dp tap target" | AC1 | frontend |
| "tap speaks text, second tap stops" | AC4 | frontend |
| "stops on dispose" | AC5 | frontend |
| "stops when app is paused" | AC6 | frontend |
| "shows message when Vietnamese voice is missing" / "…when speak throws" | AC7 | frontend |
| `interaction_check_test`: "warning dialog speaks built text via injected reader" | AC1, AC2 | frontend |
| "closing dialog by each button stops speech and keeps return value" | AC5 | frontend |
| "no text below 14sp in both dialogs" (duyệt mọi `Text`/`RichText` trong cây widget) | AC9 | frontend |
| "no overflow at 360dp and text scale 1.5 with 3 findings" | AC10 | frontend |
| "opening and closing without tap never calls speak" | AC11 | frontend |
| `speech_reader_test`: "stop during slow configure never calls plugin speak" | AC4, AC5, AC6 (H1) | frontend |
| "speak completes after stop even if plugin never answers (iOS)" | AC4, AC5 (M3) | frontend |
| "plugin result 0 without stop throws engineError" / "result 0 after stop completes normally" | AC7 (M1) | frontend |
| "missing vi-VN voice throws voiceMissing" / "configure PlatformException throws engineError" | AC7 (M2) | frontend |
| `read_aloud_button_test`: "shows retry message on engine error" / "unexpected error shows retry message" | AC7 (M2) | frontend |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| Không có | — | `01` không có AC mức `integration`; task không chạm API/DB, không thuộc kịch bản chất lượng nào. AC8 kiểm tay ở P8. |

## 6. Migration

Không có.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| superproject | `feat/adhoc-20261210-interaction-warning-tts` (hiện đang ở `feat/adhoc-20261210-catalog-withdrawn-warning`) |
| frontend | `feat/adhoc-20261210-interaction-warning-tts` (hiện đang ở `feat/notification-inbox-redesign`) |

## 8. Rủi ro

- **Lời đọc sai nội dung y khoa** (sai mức độ, sót chống chỉ định, đọc sai trạng thái): đây là rủi ro lớn nhất. Giảm thiểu: hàm thuần + unit test theo từng nhánh, nhãn mức độ dùng chung với phần hiển thị.
- **Máy Android không có giọng `vi-VN` ngoại tuyến**: nhiều máy giá rẻ hoặc ROM Trung Quốc không cài Google TTS. Giảm thiểu: AC7 báo lỗi rõ; manual P8 thử một máy không có giọng. Thông báo có thể kèm hướng dẫn tải giọng (chỉ là câu chữ, không mở cài đặt).
- **Android có thể dùng giọng qua mạng** nếu chưa tải giọng ngoại tuyến (đã chấp nhận theo Q3 = A); ghi chú bảo mật trong `04-impl-notes.md`.
- **Nâng cỡ chữ gây tràn layout** trên màn nhỏ: AC10 kiểm ở 360dp × 1.5; hộp thoại đã dùng `ListView` cuộn được.
- **Plugin mới làm build iOS/Android thất bại** (yêu cầu minSdk, Kotlin): phát hiện ở P1 bằng `flutter build apk --debug`; iOS chỉ kiểm được trên máy Mac (P8).
- **Test widget gọi plugin thật** sẽ ném `MissingPluginException`: mọi test phải truyền `FakeSpeechReader`. Test cũ không truyền thì widget phải tạo bản thật một cách lười (chỉ khi bấm), để mở hộp thoại không chạm plugin.

## 9. Câu hỏi mở

Không có. Q1–Q4 của `01` theo giả định mặc định đã được người dùng xác nhận ngày 2026-12-10.

## 10. Phát sinh

- `frontend` đang ở nhánh `feat/notification-inbox-redesign`. Có thể còn việc dở, cần người dùng xác nhận trước P0.
- Superproject còn 26 file chưa commit ngoài phạm vi (xem `01` §10); `scope.py` sẽ tiếp tục báo cho tới khi được xử lý.
- `showInteractionNetworkErrorDialog` (cùng file) còn chữ 12sp; ngoài phạm vi, đề xuất làm task sau.

## Bước tiếp theo

- Đang chờ: người duyệt (vòng sửa sau review: §1b, P9–P12).
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261210-interaction-warning-tts plan`; sau đó agent tiếp tục implement từ P9 (P0–P7 đã xong ở vòng trước; P8 vẫn chờ kiểm tay).
- Cập nhật lần cuối: 2026-12-10, Claude Code
