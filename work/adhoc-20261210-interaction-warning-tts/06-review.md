---
task: adhoc-20261210-interaction-warning-tts
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 16:20 +0700
content_hash: sha256:1a40b6ce7040da4b
inputs:
  01-requirement.md: sha256:fbcc86c8548ca023
  03-plan.md: sha256:c75b2002d0e577e0
  04-impl-notes.md: sha256:0a4403ec89c55ab3
  05-test-report.md: sha256:5cae80000aa42c0e
---

# adhoc-20261210-interaction-warning-tts · Review

## 1. Kết luận

**Đạt, kèm lưu ý.** Đây là vòng review thứ hai. Cả bốn phát hiện của vòng 1 (H1, M1, M2, M3) đã được sửa ở implement P9–P12 và có test chứng minh. Không còn lỗi Critical, High hay Medium. Còn 5 Low và AC8 (kiểm trên máy thật) vẫn Pending.

Lưu ý về tính độc lập: vòng này vẫn do cùng tool và cùng phiên đã implement thực hiện, không giao thêm cho reviewer độc lập. Người review PR theo Definition of Done nên đọc kỹ `speech_reader.dart`.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| frontend | `git -C frontend diff origin/main -- mobile` (5 file sửa, 357+/48−) + file mới chưa track: `mobile/lib/core/speech/speech_reader.dart`, `mobile/lib/features/interaction_check/presentation/interaction_speech_text.dart`, `.../widgets/read_aloud_button.dart`, `mobile/test/core/speech/speech_reader_test.dart`, `mobile/test/features/interaction_check/interaction_speech_text_test.dart`, `.../read_aloud_button_test.dart` |
| docs | `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (nhị phân; kiểm bằng `testcase_xlsx.py validate`) |

Code chưa commit, nên diff so với `origin/main` của working tree. Vòng này đọc kỹ phần đổi so với vòng 1: `speech_reader.dart` (viết lại), `read_aloud_button.dart` (`_toggle`, thông báo lỗi), hai file test và phần `dart format`.

Kết quả `scope.py --stage implement`: mọi file `frontend` và `docs` của task đều `[OK]`. Exit 1 chỉ do 60 file `backend` của task `adhoc-20261210-catalog-withdrawn-warning` (chưa commit, không thuộc diff này). Log: `evidence/review2-scope.log`.

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC1–AC7, AC9–AC11 đạt theo code và test. H1 đã sửa: `stop()` tăng `_generation`, `_run` kiểm lại sau `_configure()` nên không gọi `_tts.speak` khi đã dừng (`speech_reader.dart:65`). AC8 chưa kiểm (manual, Pending). |
| Phạm vi | Đúng bảng file của `03` (đã thêm `speech_reader_test.dart` qua reopen plan). Không sửa file ngoài bảng. |
| Contract | Không áp dụng (`contract_change: no`). |
| Bất biến kiến trúc | Không chạm. Client không gọi Supabase; không đổi engine tương tác hay API. |
| Bảo mật | Không có secret. `debugPrint` chỉ in loại lỗi và `cause` từ plugin, không in nội dung đọc. Engine là của hệ điều hành (Q3). |
| Xử lý lỗi | Đạt. Mọi lỗi plugin gói thành `SpeechException` (`speech_reader.dart:72-76`). Kết quả `0` khi chưa dừng thành `engineError` (`:67-70`). Nút có `catch` chung và hai thông báo theo nguyên nhân (`read_aloud_button.dart:69-77`). Lỗi của lượt đã dừng không hiện ra vì `Completer` đã hoàn tất lúc `stop()`. |
| Hiệu năng | Không có vấn đề. |
| Chất lượng test | Đạt. `speech_reader_test.dart` có 8 test với kênh `flutter_tts` giả, mô phỏng cả Android (stop trả 0) và iOS (stop không trả `speak`). Cấu hình chậm điều khiển bằng `Completer`, không `sleep`. Có log RED trước khi sửa (`implement-P9-red.log`: +3 −5). |
| Dễ đọc và nhất quán | Đạt. Đã `dart format`. Hợp đồng của `SpeechReader` ghi trong doc comment. |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp: P9 RED +3 −5; full +2166 ~2 (`implement-final2-frontend.log`); 54/54 success (`implement-final2-task-summary.log`); analyze sạch. `testcase_xlsx.py validate`: 33 case, Pass 29 / Fail 0 / Pending 4, khớp `05` §5 (log `review2-testcase-validate.log`). |

## 4. Phát hiện

Trạng thái phát hiện của vòng 1:

| Mã | Trạng thái | Bằng chứng |
|---|---|---|
| H1 | Đã sửa | `speech_reader.dart:65`; test "stop during slow configure never calls plugin speak" |
| M1 | Đã sửa | `:67-70`; test "plugin result 0 without stop throws engineError", "result 0 after stop completes normally (Android)" |
| M2 | Đã sửa | `:72-76`, `read_aloud_button.dart:66-77`; test "configure PlatformException throws engineError", "unexpected error shows retry message", "shows retry message on engine error" |
| M3 | Đã sửa | `speech_reader.dart:53-60`; test "speak completes after stop even if plugin never answers (iOS)" |
| L4 | Đã sửa | `dart format` |

Phát hiện còn mở:

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Low | `speech_reader.dart:66` | Trên iOS, sau mỗi lần dừng, Future `_tts.speak` của lượt cũ không bao giờ hoàn tất (plugin không trả kết quả khi bị cancel), nên `_run` của lượt đó treo lại. UI không bị ảnh hưởng; mỗi lần dừng để lại một Future nhỏ cho tới khi hộp thoại bị gỡ. | Chấp nhận. Nếu cần, chuyển sang `setCompletionHandler`/`setCancelHandler` thay cho `awaitSpeakCompletion`. |
| Low | `interaction_warning_dialog.dart` vs `interaction_speech_text.dart` | (L1 vòng 1) Lời đọc đánh số theo thứ tự đã sắp nặng → nhẹ, có thể khác thứ tự thẻ hiển thị. | Hỏi PO; bỏ số thứ tự hoặc sắp cả phần hiển thị. |
| Low | `read_aloud_button.dart` (`unavailableMessage`) | (L2) Đường dẫn cài giọng là của Android. | Câu theo nền tảng. |
| Low | `interaction_check_test.dart` | (L3) Test tràn 360dp × 1.5 chưa phủ `InsufficientDataDialog`. | Thêm một test. |
| Low | `read_aloud_button_test.dart` (`FakeSpeechReader`) | Fake dùng chung giữa hai file test bằng `import ... show FakeSpeechReader` từ một file test. | Khi có thêm chỗ dùng, tách sang `test/helpers/`. |

## 5. Mô tả PR

Thứ tự merge: PR `frontend` và PR `docs` trước (độc lập với nhau), sau đó PR superproject bump hai con trỏ tới commit đã merge, theo `wf-git`.

### PR `frontend`: `feat/adhoc-20261210-interaction-warning-tts` → `main`

**feat(mobile): read interaction warnings aloud for elderly users**

Task: `adhoc-20261210-interaction-warning-tts`

Tóm tắt:
- Thêm nút "Nghe cảnh báo" trong hộp thoại cảnh báo tương tác và hộp thoại "chưa đủ dữ liệu". Nút đọc to nội dung bằng engine TTS tiếng Việt của hệ điều hành (`flutter_tts` 4.2.5), bấm lần nữa để dừng.
- Tự dừng khi đóng hộp thoại hoặc khi app xuống nền.
- Báo "Máy chưa có giọng đọc tiếng Việt…" khi thiếu giọng `vi-VN`, và "Không đọc được lúc này. Vui lòng thử lại." khi engine lỗi.
- Cỡ chữ tối thiểu trong hai hộp thoại là 14sp. Sửa lỗi tràn nút "Xác nhận & Tiếp tục" khi chữ phóng to.
- Android: thêm `<queries>` cho `android.intent.action.TTS_SERVICE`.

AC và test: AC1–AC7, AC9–AC11 có widget/unit test (`interaction_speech_text_test`, `read_aloud_button_test`, `speech_reader_test`, `interaction_check_test`); 54/54 pass. Toàn bộ mobile: 2166 pass, 2 skip có từ trước. `flutter analyze` sạch.

Kiểm tay (AC8, chưa chạy):
1. Android thật, bật chế độ máy bay, mở cảnh báo tương tác, bấm "Nghe cảnh báo": phải đọc tiếng Việt (TC-DDITTS-25).
2. iPhone thật, gạt im lặng: vẫn đọc (TC-DDITTS-26).
3. Android không có giọng `vi-VN`: hiện thông báo, không crash (TC-DDITTS-27).
4. Bấm loa 6 lần liên tiếp: không đọc chồng, không treo (TC-DDITTS-28).

Rủi ro: Android có thể dùng giọng qua mạng của Google TTS nếu máy chưa tải giọng ngoại tuyến (đã chấp nhận ở Q3). Tốc độ đọc (Android 0.8, iOS 0.42) cần nghe thử trên máy thật. Chưa build iOS.

### PR `docs`: `feat/adhoc-20261210-interaction-warning-tts` → `main`

**docs(testing): add test cases for interaction warning read-aloud**

Thêm sheet "Đọc to cảnh báo tương tác" (`DDITTS`, 33 test case: 29 Pass, 4 Pending cần máy thật) vào `Test_Cases.xlsx`, cập nhật sheet `Report`. Task: `adhoc-20261210-interaction-warning-tts`.

### PR superproject: `feat/adhoc-20261210-interaction-warning-tts` → `main`

**chore: bump frontend and docs for adhoc-20261210-interaction-warning-tts**

Bump `frontend` và `docs` tới commit đã merge của hai PR trên; kèm `work/adhoc-20261210-interaction-warning-tts/` (artifact và evidence). Merge sau cùng.

## 6. Ghi chú cho quy trình

- Vòng 1 do reviewer độc lập tìm ra H1 và M3, những lỗi mà test của người implement không bắt được. Vòng 2 không có reviewer độc lập. Nên quy định review lại sau vòng sửa cũng phải ở phiên mới.
- Plan ban đầu để adapter nền tảng chỉ được kiểm tay. Skill `wf-plan` nên yêu cầu test adapter bằng method channel giả khi task thêm plugin.
- Superproject đang ở nhánh `feat/adhoc-20261210-catalog-withdrawn-warning` và `backend` có thay đổi chưa commit của task đó, nên `scope.py` của task này luôn exit 1. Nên commit từng task trên nhánh riêng trước khi chuyển sang task khác.

## Bước tiếp theo

- Đang chờ: người duyệt; người dùng chạy 4 test case Pending trên máy thật.
- Việc cần làm: duyệt bằng `python .agents/scripts/gate.py approve adhoc-20261210-interaction-warning-tts review`; sau đó commit và mở PR theo mục 5 (theo `wf-git`) khi người dùng yêu cầu.
- Cập nhật lần cuối: 2026-12-10, Claude Code
