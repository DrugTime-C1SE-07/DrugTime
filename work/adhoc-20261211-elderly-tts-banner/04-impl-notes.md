---
task: adhoc-20261211-elderly-tts-banner
stage: implement
status: draft
---

# 04 · Ghi chú implement: loa đọc cảnh báo tương tác cho người lớn tuổi

## 1. Trạng thái tóm tắt

- Vòng 2 (sau review `06`, reopen implement): sửa M1, thêm test, viết bộ test case. Full `flutter test` +2299 pass.
- Đã giải quyết so với vòng 1: 198 file `dart format` ngoài phạm vi đã hoàn nguyên (frontend chỉ còn 7 file); 01 đã có mục "File sẽ thay đổi" và được duyệt lại.
- Còn mở: `scope.py` vẫn báo 17 `[NGOÀI]` do nhánh tách từ nhánh font-scale (không phải file của task); chưa `merge` test case vào file tổng (docs đang ở nhánh task khác); 3 test case Pending cần người; chưa commit.

## 2. Thay đổi (7 file có chủ đích, đều trong `frontend/mobile`)

| File | Thay đổi |
|---|---|
| `lib/features/interaction_check/presentation/interaction_speech_text.dart` | Viết lại lời đọc: mở đầu "Cảnh báo nguy hiểm!" (có chống chỉ định) hoặc "Chú ý!"; tối đa 3 tương tác nặng nhất ("A với B: <mức độ>."); "Còn N tương tác khác, xem trên màn hình."; một câu khuyến nghị cố định. Bỏ `warningMessage`, disclaimer. Bản thiếu dữ liệu: chỉ tên thuốc (tối đa 3), "không có nghĩa là an toàn". |
| `lib/core/speech/speech_reader.dart` | Thêm `warmUp()` vào `SpeechReader`; `_configure` dùng chung một `Future` cho warmUp và speak, lỗi thì reset để thử lại. |
| `lib/features/interaction_check/presentation/widgets/read_aloud_button.dart` | `ReadAloudButton` thay bằng `ReadAloudBanner`: banner mức độ + icon loa nhỏ bên phải; bấm lúc đang đọc không dừng; dừng khi dispose hoặc app paused/hidden; `ScaleTransition` 1.0↔1.2 (700 ms, lặp khi đang đọc), tắt khi `disableAnimations`; lỗi hiện dưới banner. |
| `lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart` | Hai hộp thoại (tương tác, thiếu dữ liệu) dùng `ReadAloudBanner`; bỏ nút "Nghe cảnh báo" to trong danh sách. |
| `test/features/interaction_check/interaction_speech_text_test.dart` | Viết lại theo lời đọc mới (AC1, AC2). |
| `test/features/interaction_check/read_aloud_button_test.dart` | Viết lại cho `ReadAloudBanner`; `FakeSpeechReader` thêm `warmUp` (AC3, AC4, AC5). |
| `test/core/speech/speech_reader_test.dart` | Thêm 2 test cho `warmUp` (cấu hình một lần; thiếu giọng thì warmUp nuốt lỗi, speak vẫn báo). |

## 3. Quyết định và lý do

- **Lời đọc ngắn thay vì chia utterance:** một utterance ngắn tránh ngắt nghỉ không đều giữa các đoạn; đúng yêu cầu 3 của 01.
- **warmUp khi banner hiện:** chuyển 5-6 lần gọi plugin của `_configure` ra khỏi lần bấm đầu. Đổi ngược với ghi chú cũ "mở hộp thoại không chạm plugin"; chấp nhận vì mục tiêu là bớt khựng. `warmUp` nuốt lỗi, `speak` vẫn báo `voiceMissing`.
- **Gộp icon và trạng thái lỗi vào một widget (`ReadAloudBanner`)** để thông báo lỗi nằm ngay dưới banner mà không phải đẩy state lên dialog. Giữ key `read_aloud_button` / `read_aloud_error` nên test dialog cũ trong `interaction_check_test.dart` không phải sửa.
- **Giữ tốc độ đọc 0.8 / 0.42** (Q3 của 01).
- **Bỏ disclaimer và `warningMessage` khỏi lời đọc**, vẫn hiển thị trên màn hình. Giữ QD-37: không bao giờ nói "không có tương tác".
- **Nhánh `feat/adhoc-20261211-elderly-tts-banner` tạo từ HEAD `c8b15238`** (nhánh font-scale, chưa vào `main`), để giữ bố cục mobile mới. PR sẽ kéo theo commit font-scale đó.

## 4. Findings

1. **`dart format lib` và `dart format test` chạy trên cả thư mục**, định dạng lại 198 file ngoài phạm vi (3033 chèn / 1843 xóa toàn nhánh; phần của 7 file mình nhỏ hơn nhiều). Trước khi tôi sửa, `git status` của `frontend` sạch, nên các thay đổi này chỉ là định dạng. Tôi định hoàn nguyên bằng `git checkout --` cho 198 file đó nhưng lệnh bị chặn tự động (xóa thay đổi không commit); **chưa làm**, chờ người dùng quyết định.
2. Ngoài 7 file, danh sách "mine-numstat" còn thấy 5 file trong `interaction_check` bị format lại: `interaction_check_result.dart`, `interaction_history_entry.dart`, `interaction_history_screen.dart`, `interaction_history_controller.dart`, `interaction_flow_test.dart`. Cũng chỉ do format, cần hoàn nguyên.
3. Cảnh báo git: `read_aloud_button.dart`, `auth_interceptor.dart`, `notification_permission.dart` sẽ bị đổi LF thành CRLF khi git chạm; không xử lý.
4. `flutter analyze` toàn app: 13 `info`, không cái nào trong file đã sửa (grep `speech|read_aloud|interaction_warning` ra 0). Là tồn đọng từ trước.
5. Không có bước test đỏ trước khi sửa (RED): với lời đọc, tôi viết test trước nhưng chạy sau khi code đã có; với banner/warmUp, viết code trước test. Ghi nhận để reviewer biết.

## 5. Evidence và kết quả

Log ở `work/adhoc-20261211-elderly-tts-banner/evidence/`.

| Lệnh | Kết quả | Log |
|---|---|---|
| `flutter test test/features/interaction_check test/core/speech` (vòng 1) | 59 pass | `implement-flutter-test.log` |
| Cùng lệnh, vòng 2 (thêm timeout + test dialog 320dp) | 63 pass | `implement-flutter-test-r2.log` |
| `flutter test` toàn app, vòng 1 | +2297 ~2 pass | `implement-flutter-test-full.log` |
| `flutter test` toàn app, vòng 2 | +2299 ~2 pass, 0 `[E]` | `implement-flutter-test-full-r2.log` |
| `flutter analyze` toàn app (vòng 1) | 13 info, 0 liên quan file sửa | `implement-analyze.log` |
| `flutter analyze` 4 thư mục đã sửa (vòng 2) | 2 info `prefer_const_constructors` trong test, đã sửa; file test đó analyze lại sạch (không có log, chỉ terminal) | `implement-analyze-r2.log` (trước khi sửa) |
| `scope.py --stage implement` | 7 file task `[OK]`; 17 `[NGOÀI]` (font-scale, `AGENTS.md`, `.codex/`) | `implement-scope.log` |
| `testcase_xlsx.py validate` + `build` | hợp lệ; 25 ca: Pass 22, Fail 0, Pending 3 | `testcase-xlsx.log` |

Chạy lại test nhóm sau khi sửa `const` ở file test: chưa (full suite vòng 2 chạy trước lần sửa đó; thay đổi chỉ là `const`).

AC: AC1–AC6 đều có test pass (xem bảng vòng 1); thêm AC3 timeout, AC4 hộp thoại 320dp.

### Bộ test case Excel

- Spec: `work/adhoc-20261211-elderly-tts-banner/testcases.json`; file task: `testcases.xlsx`; file tổng `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`: **chưa merge** (docs đang ở nhánh `feat/adhoc-20261210-interaction-warning-tts` của task khác; cần nhánh riêng theo `wf-git`).
- Chức năng TTS: 25 ca, Pass 22, Fail 0, Pending 3: TC-TTS-23 (Android thật), TC-TTS-24 (iOS thật), TC-TTS-25 (xác nhận mức 3 đủ mạnh).
- Bug: không có.

## 6. Rủi ro và việc chưa hoàn thành

- M1 (review) đã xử lý bằng timeout 90 s; chưa thử iOS thật.
- M2: mức 3 chỉ mở "Chú ý!"; chờ người dùng xác nhận (TC-TTS-25).
- M3: `warmUp` chạm plugin khi dialog hiện; test dialog không truyền reader sẽ tạo `FlutterTts` thật, lỗi bị nuốt. Chấp nhận có ghi nhận.
- `scope.py` còn 17 `[NGOÀI]`: cần merge PR font-scale rồi rebase, hoặc người dùng chấp nhận.
- Chưa đo độ mượt trên máy thật.
- Chưa merge test case vào file tổng; chưa commit; chưa soạn lại review.

## 7. Bước tiếp theo

1. Người dùng duyệt 04 bằng lệnh duyệt giai đoạn implement của `gate.py` trong terminal của họ.
2. Quyết định merge test case: cho phép tôi tạo nhánh `docs` cho task rồi chạy `testcase_xlsx.py merge`.
3. Chạy lại `wf-review` (06 cũ cần viết lại; High H1 đã xử lý, M1/L3 đã sửa).
4. Người dùng thử TC-TTS-23/24/25 trên máy thật; commit theo `wf-git` khi yêu cầu.

## 8. Vòng 3: chỉnh sau khi thử máy thật (LỆCH QUY TRÌNH, có chủ đích của người dùng)

Người dùng build APK, thấy đọc vẫn nhanh, tên thuốc chưa rõ, thiếu nguy cơ/khuyến nghị. Tôi đề nghị reopen 01 trước; người dùng yêu cầu rõ "sửa ngay bỏ qua quy trình". Hệ quả: **`01-requirement.md` (approved) chưa được cập nhật** và không còn khớp code ở các điểm sau; chưa commit; `06-review.md` đã cũ.

| Điểm lệch so với 01 | Trước | Nay |
|---|---|---|
| AC1: nội dung lời đọc | bỏ `warningMessage`, chỉ tên + mức | 2 tương tác nặng nhất đọc thêm "Nguy cơ" (câu đầu `description`) và "Khuyến nghị" (câu đầu `warningMessage`), mỗi ý tối đa 80 ký tự; tương tác thứ 3 chỉ tên + mức |
| AC1: độ dài | < 400 ký tự | < 900 ký tự (mẫu 1 tương tác chống chỉ định: 371) |
| Q3: tốc độ | giữ 0.8 / 0.42 | Android 0.45, iOS 0.40 |
| Phạm vi | rate | thêm pitch 0.93 cả hai nền tảng; Android gọi `getEngines` rồi `setEngine('com.google.android.tts')` nếu có (lỗi thì giữ engine mặc định) |
| Mới | không có | `normalizeForSpeech` trong `speech_reader.dart`: `:` `;` `-` `/` xuống dòng thành dấu chấm; `08:30` thành "8 giờ 30"; `500mg` thành "500 mg"; áp dụng ngay trước `_tts.speak` |

Quyết định và lý do:
- **Tốc độ:** `flutter_tts` 4.2.5 nhân tốc độ Android với 2.0 (`FlutterTtsPlugin.kt:394`), nên 0.8 thực tế là 1.6x. Comment cũ "Android 1.0 là tốc độ thường" sai; 0.5 mới là thường. 0.45 khoảng 0.9x.
- **Không làm 3 mức tốc độ:** cần màn cài đặt, ngoài phạm vi; để một hằng số.
- **`setEngine` đặt trước `isLanguageAvailable`:** đổi engine tạo lại `TextToSpeech`, nên mọi cấu hình sau đó mới có hiệu lực.
- **Tên thuốc** đọc thành câu riêng ("Thuốc thứ nhất. Lopid. Thuốc thứ hai. Lipobay.") để engine ngắt nghỉ.
- Giới hạn: dấu chấm chỉ gợi ý ngắt nghỉ, khoảng nghỉ do engine quyết định (không đảm bảo 0.5 giây). Chưa thử trên máy thật sau vòng này. `getEngines` trên Android 11+ có thể cần `<queries>` trong manifest; chưa kiểm, nếu không dò được thì giữ engine mặc định.

Evidence vòng 3: `flutter test test/core/speech test/features/interaction_check` +74 pass (`evidence/implement-flutter-test-r3.log`); `flutter analyze` 4 thư mục: No issues (`evidence/implement-analyze-r3.log`). Chưa chạy full `flutter test`. Test case Excel (`testcases.json`) chưa cập nhật cho vòng này (TC-TTS-01..08 mô tả lời đọc cũ, giờ lỗi thời).

Sự cố: tôi lại chạy `dart format lib test` cả thư mục, đổi 198 file ngoài phạm vi; đã hoàn nguyên bằng `git checkout --` (file sạch ở HEAD `3f7a454e`), cây chỉ còn 4 file.

Bước tiếp theo: người dùng thử APK; sau đó reopen 01, cập nhật AC theo bảng trên, cập nhật testcases, commit, viết lại 06.
