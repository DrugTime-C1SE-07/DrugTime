---
task: adhoc-20261210-interaction-warning-tts
stage: implement
owner: Ngọc Việt
started_at: 2026-12-10 15:00
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 16:00 +0700
content_hash: sha256:0a4403ec89c55ab3
inputs:
  01-requirement.md: sha256:fbcc86c8548ca023
  03-plan.md: sha256:c75b2002d0e577e0
---

# adhoc-20261210-interaction-warning-tts · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P0 | xong | `git -C frontend switch -c feat/adhoc-20261210-interaction-warning-tts origin/main`; tree sạch; bỏ upstream `origin/main` để tránh push nhầm. File trong plan giống hệt giữa nhánh cũ và `origin/main` (`git diff --stat` rỗng). | — |
| P1 | xong | `flutter pub add flutter_tts` → `flutter_tts: ^4.2.5`, exit 0; thêm intent `TTS_SERVICE` vào `<queries>` | `evidence/implement-P1.log` |
| P2 | xong | `flutter analyze lib/core/speech android` → No issues found | `evidence/implement-P2.log` |
| P3 | xong | `flutter test test/features/interaction_check/interaction_speech_text_test.dart` → +10 pass | `evidence/implement-P3.log` |
| P4 | xong | `flutter test test/features/interaction_check/read_aloud_button_test.dart` → +6 pass | `evidence/implement-P4.log` |
| P5 | xong | Lần chạy đầu: 1 fail ở AC10 (`RenderFlex overflowed by 238 pixels`, nút "Xác nhận & Tiếp tục" ở 360dp × 1.5) | `evidence/implement-P5.log` |
| P6 | xong | Sửa tràn (chữ nút bọc `Flexible`), sửa finder bung thẻ; `flutter test test/features/interaction_check/` → +43 pass | `evidence/implement-P5-P6.log` |
| P7 | xong | `flutter analyze` → No issues found; `flutter test --reporter failures-only` → +2155 pass, 2 skip, 0 fail, exit 0 | `evidence/implement-final-frontend-analyze.log`, `evidence/implement-final-frontend.log` |
| P8 | chưa làm (manual, người dùng) | Cần Android thật + iPhone thật, chế độ máy bay | — |
| P9 | xong | Vòng sửa sau review (H1–M3). Viết `test/core/speech/speech_reader_test.dart` với kênh `flutter_tts` giả. Lần chạy đầu compile lỗi vì chưa có `SpeechException`; thêm riêng kiểu đó (chưa đổi logic), chạy lại → +3 −5, fail đúng ở H1 (stop during slow configure), M3 (iOS stop), M1 (result 0), M2 ×2 | `evidence/implement-P9-red.log` |
| P10 | xong | Viết lại `FlutterTtsSpeechReader`: bộ đếm lượt `_generation`, `Completer` riêng cho mỗi lượt, xét kết quả `0`, `SpeechException(SpeechFailure.voiceMissing / engineError)`; `speech_reader_test.dart` → +8 pass | `evidence/implement-P10.log` |
| P11 | xong | `ReadAloudButton`: tạo reader trong `try`, `catch` chung, hai thông báo theo `reason` (key `read_aloud_error`); `FakeSpeechReader` có `failure`/`unexpectedError`; thêm 3 test. `flutter test test/features/interaction_check test/core/speech` → +54 pass | `evidence/implement-P11.log` |
| P12 | xong | `dart format` 8 file của task; `flutter analyze` → No issues found; `flutter test` toàn bộ → +2166 pass, 2 skip, 0 fail; chạy JSON theo tên test: 54/54 success; Excel `validate`/`build`/`merge` exit 0 (33 case: Pass 29, Fail 0, Pending 4) | `evidence/implement-final2-frontend-analyze.log`, `evidence/implement-final2-frontend.log`, `evidence/implement-final2-task-summary.log`, `evidence/testcase-xlsx-round2.log` |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| frontend | `feat/adhoc-20261210-interaction-warning-tts` | `mobile/pubspec.yaml`, `mobile/pubspec.lock`, `mobile/android/app/src/main/AndroidManifest.xml` |
| frontend | `feat/adhoc-20261210-interaction-warning-tts` | thêm `mobile/lib/core/speech/speech_reader.dart`, `mobile/lib/features/interaction_check/presentation/interaction_speech_text.dart`, `mobile/lib/features/interaction_check/presentation/widgets/read_aloud_button.dart` |
| frontend | `feat/adhoc-20261210-interaction-warning-tts` | sửa `mobile/lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart` |
| frontend | `feat/adhoc-20261210-interaction-warning-tts` | test: thêm `interaction_speech_text_test.dart`, `read_aloud_button_test.dart`; sửa `interaction_check_test.dart` (thư mục `mobile/test/features/interaction_check/`) |
| frontend | `feat/adhoc-20261210-interaction-warning-tts` | test (vòng sửa): thêm `mobile/test/core/speech/speech_reader_test.dart` |
| docs | `feat/adhoc-20261210-interaction-warning-tts` | `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (sheet DDITTS, merge lại sau vòng sửa) |

Kết quả `python .agents/scripts/scope.py adhoc-20261210-interaction-warning-tts --stage implement` (vòng sửa): 12 file `frontend`/`docs` của task đều `[OK]`; exit 1 chỉ vì file `[NGOÀI]` trong `backend` thuộc task `adhoc-20261210-catalog-withdrawn-warning` (xem Phát sinh) — log: `evidence/implement2-scope.log`

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| frontend | `flutter analyze` (vòng sửa) | No issues found | `evidence/implement-final2-frontend-analyze.log` |
| frontend | `flutter test --reporter failures-only` (vòng sửa) | 2166 pass / 0 fail / 2 skip (skip có sẵn, không thuộc task) | `evidence/implement-final2-frontend.log` |
| frontend | `flutter test test/features/interaction_check test/core/speech --reporter json` | 54/54 success | `evidence/implement-final2-task-summary.log` |

Vòng đầu (trước review): 2155 pass / 2 skip, log `evidence/implement-final-frontend.log`.

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

Truy vết nghiệp vụ → AC → test:

| Quy tắc | AC | Test |
|---|---|---|
| QD-37 (ba trạng thái tách rõ) | AC2, AC3 | `interaction_speech_text_test`: "summary counts interactions and announces contraindication", "does not announce contraindication when max severity below 4", "lists every medication and never claims no interaction" |
| QD-41 (không gửi dữ liệu sức khỏe ra dịch vụ ngoài) | AC8 | Chỉ dùng engine hệ điều hành (`FlutterTtsSpeechReader`); kiểm tay P8 |
| QD-20/C-18 (giọng nói nhận lệnh hoãn) | — | Không làm nhận giọng nói |

Phủ AC: AC1 (`has readable label and 48dp tap target`), AC2/AC3 (speech text tests + `warning/insufficient dialog speaks …`), AC4 (`tap speaks text, second tap stops`), AC5 (`closing by back arrow/edit button/proceed button …`, `closing insufficient dialog stops speech`, `stops on dispose while speaking`), AC6 (`stops when app is paused`), AC7 (`shows message when Vietnamese voice is missing`), AC9 (`no text below 14sp …` ×2), AC10 (`no overflow at 360dp and text scale 1.5 with 3 findings`), AC11 (`opening and closing without tap never calls speak`). AC8 chờ P8.

Điểm lệch nhỏ so với plan (không đổi file hay AC):
- Nút loa đặt ở **đầu phần nội dung** của hộp thoại, dạng nút có chữ "Nghe cảnh báo" rộng hết chiều ngang, thay vì icon 32px ở hàng tiêu đề như plan §1.4. Lý do: người lớn tuổi dễ thấy và dễ bấm hơn; thông báo "máy chưa có giọng" cần chỗ hiển thị ngay dưới nút, hàng tiêu đề không đủ chỗ.
- `SpeechReader` không có callback `onDone`. Hợp đồng (vòng sửa): `speak()` hoàn tất khi đọc xong hoặc khi `stop()` được gọi, trên mọi nền tảng, nhờ `Completer` riêng của reader (iOS không trả kết quả cho `speak` khi bị stop).

Vòng sửa sau review (`06-review.md`):
- H1: `stop()` tăng `_generation`; sau `_configure()` nếu số lượt đổi thì không gọi `_tts.speak`. Test: "stop during slow configure never calls plugin speak".
- M1: kết quả `0` khi chưa stop → `SpeechException(engineError)`; `0` sau stop → kết thúc bình thường. Test: "plugin result 0 without stop throws engineError", "result 0 after stop completes normally (Android)".
- M2: mọi lỗi plugin (kể cả lúc cấu hình) gói thành `SpeechException`; nút có `catch` chung và thông báo riêng "Không đọc được lúc này. Vui lòng thử lại.". Test: "configure PlatformException throws engineError", "shows retry message on engine error", "unexpected error shows retry message", "error message clears on next tap".
- M3: test adapter với kênh giả mô phỏng iOS (stop không trả speak). Test: "speak completes after stop even if plugin never answers (iOS)". `FakeSpeechReader` của test widget vẫn hoàn tất `speak` khi `stop`, nay đúng với hợp đồng mới của `SpeechReader`.
- L4: đã `dart format`. L1–L3 không sửa (ngoài lựa chọn của người dùng).
- `debugPrint` lỗi chỉ in loại lỗi và `cause` của plugin; không in nội dung đọc.
- Thêm hằng số dùng chung `interactionAdviceFallback`/`interactionAdvice()` để lời đọc và thẻ hiển thị dùng cùng câu khuyến nghị dự phòng.
- Sửa thêm một lỗi tràn layout có sẵn từ trước, chỉ lộ ra khi chữ phóng to: chữ nút "Xác nhận & Tiếp tục" giờ xuống dòng thay vì tràn.

Khác:
- Bảo mật/riêng tư: Android có thể dùng giọng qua mạng của Google TTS nếu máy chưa tải giọng ngoại tuyến (Q3 = A đã chấp nhận). App không gửi gì trực tiếp ra mạng.
- Tốc độ đọc: Android 0.8, iOS 0.42 (hằng số trong `speech_reader.dart`); cần nghe thử ở P8 để chỉnh.
- iOS: audio category `playback` + `duckOthers`, nên vẫn đọc khi máy gạt im lặng. Chưa build iOS (cần máy Mac).
- `FakeSpeechReader` nằm trong `read_aloud_button_test.dart` và được `interaction_check_test.dart` import, vì plan không có file test helper riêng.

## 6. Phát sinh

- `scope.py` báo 2 file `[NGOÀI]`: `backend/supabase/migrations/20261210073803_catalog_removal_enums.sql`, `backend/supabase/migrations/20261210073807_catalog_removal_status.sql`. Đây là file chưa track trong `backend` trên nhánh `feat/adhoc-20261210-catalog-withdrawn-warning` (task khác), không do task này tạo; không đụng tới.
- `frontend` trước đó ở nhánh `feat/notification-inbox-redesign` (sạch, đã push); P0 đã chuyển sang nhánh task.
- `showInteractionNetworkErrorDialog` vẫn có chữ 12sp (ngoài phạm vi, như plan §10).

## Bước tiếp theo

- Đang chờ: người duyệt (vòng sửa H1–M3 xong, P9–P12). P8 (kiểm tay trên máy thật) vẫn chờ người dùng.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261210-interaction-warning-tts implement`; sau đó reopen/duyệt lại test (`05` cần cập nhật số liệu vòng sửa) rồi review lại.
- Cập nhật lần cuối: 2026-12-10, Claude Code
