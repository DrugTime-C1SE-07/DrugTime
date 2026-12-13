---
task: adhoc-20261210-interaction-warning-tts
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 16:13 +0700
content_hash: sha256:5cae80000aa42c0e
inputs:
  01-requirement.md: sha256:fbcc86c8548ca023
  03-plan.md: sha256:c75b2002d0e577e0
  04-impl-notes.md: sha256:0a4403ec89c55ab3
---

# adhoc-20261210-interaction-warning-tts · Test tích hợp

## 1. Môi trường

- Lệnh chuẩn bị: không reset DB, không khởi động service. Task chỉ sửa `frontend/mobile`, không chạm API, DB hay Worker (`01` §4, `contract_change: no`); `01` không có AC mức `integration` (`03` §5 "Tích hợp: Không có").
- Nhánh: `frontend` = `feat/adhoc-20261210-interaction-warning-tts`; `docs` = `feat/adhoc-20261210-interaction-warning-tts` (tạo từ `origin/main` để gộp file test case tổng). Không sửa file nào trong vùng `integration-test` (`tests`, `backend/tests/integration`, `backend/tests/interaction_scenarios`).
- Sự cố trong phiên: `frontend` bị chuyển sang nhánh `feat/adhoc-20261210-catalog-withdrawn-warning`, kéo theo 10 file chưa commit của task. Người dùng chọn chuyển về nhánh task; mọi lần chạy dưới đây đều ở đúng nhánh.

## 2. Kết quả theo tiêu chí chấp nhận

Vòng sửa sau review (H1–M3): `cd frontend/mobile && flutter test test/features/interaction_check test/core/speech --reporter json` → 54/54 success, tóm tắt theo tên test ở `evidence/implement-final2-task-summary.log`; JSON gốc ở `evidence/implement-final2-task.json`. Lần chạy này nằm ở implement P12; giai đoạn test vòng này không thêm test mới.

Vòng đầu: `flutter test test/features/interaction_check/ --reporter json` → 43/43 success (`evidence/test-task-widget-summary.log`).

| AC | Test | Kết quả |
|---|---|---|
| AC1 | `read_aloud_button_test`: has readable label and 48dp tap target | pass |
| AC2 | `interaction_speech_text_test`: summary counts…, does not announce contraindication…, orders findings…, each finding reads…, falls back to ingredient name…, uses fallback advice…, lists insufficient data…, skips empty disclaimer; `interaction_check_test`: warning dialog speaks built text via injected reader | pass |
| AC3 | `interaction_speech_text_test`: lists every medication and never claims no interaction; `interaction_check_test`: insufficient dialog speaks insufficient-data text | pass |
| AC4 | `read_aloud_button_test`: tap speaks text, second tap stops; returns to idle when speech finishes; `speech_reader_test`: stop during slow configure never calls plugin speak, speak completes after stop even if plugin never answers (iOS), result 0 after stop completes normally (Android), can speak again after a stopped utterance | pass |
| AC5 | `interaction_check_test`: closing by back arrow / edit button / proceed button stops speech and keeps return value; closing insufficient dialog stops speech; `read_aloud_button_test`: stops on dispose while speaking; `speech_reader_test`: stop during slow configure never calls plugin speak | pass |
| AC6 | `read_aloud_button_test`: stops when app is paused; `speech_reader_test`: stop during slow configure never calls plugin speak | pass |
| AC7 | `read_aloud_button_test`: shows message when Vietnamese voice is missing, shows retry message on engine error, unexpected error shows retry message, error message clears on next tap; `speech_reader_test`: missing vi-VN voice throws voiceMissing, configure PlatformException throws engineError, plugin result 0 without stop throws engineError | pass; trên máy thật: TC-DDITTS-27 Pending |
| AC8 | Kiểm tay trên Android và iPhone thật (TC-DDITTS-25, 26) | **chưa chạy (Pending)** |
| AC9 | `interaction_check_test`: no text below 14sp in warning dialog, cards expanded; no text below 14sp in insufficient dialog | pass |
| AC10 | `interaction_check_test`: no overflow at 360dp and text scale 1.5 with 3 findings | pass |
| AC11 | `interaction_check_test`: opening and closing without tap never calls speak | pass |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Không áp dụng | — | Task không chạm vùng rủi ro nào trong `AGENTS.md` (`01` §6): không có endpoint, phân quyền, ghi liều, engine tương tác hay schema. Rủi ro riêng "lời đọc sai nội dung y khoa" được phủ ở AC2/AC3 (QD-37). |

## 4. Toàn bộ bộ test tích hợp

- Bộ test tích hợp backend (`backend/tests/integration`, `tests`): **không chạy**. Lý do: task không đổi dòng code nào ở `backend`, `tests` hay `api_contract`. Hơn nữa `backend` local đang có thay đổi chưa commit của task `adhoc-20261210-catalog-withdrawn-warning` (xem §7), nên kết quả chạy lúc này phản ánh task kia, không phải task này.
- Thay vào đó, chạy hồi quy toàn bộ mobile trên nhánh task: `cd frontend/mobile && flutter test --reporter failures-only` → vòng sửa **2166 pass, 2 skip, 0 fail**, exit 0, log `evidence/implement-final2-frontend.log` (vòng đầu 2155 pass, log `evidence/test-regression-mobile.log`). Hai test skip có từ trước, không thuộc task.
- Log test của task: `evidence/test-task-widget.log` (reporter expanded) và `evidence/test-task-widget-summary.log` (theo tên test).
- `scope.py --stage test` (vòng sửa): xem §7. Log: `evidence/test2-scope.log`.

## 5. Bộ test case Excel

- Spec: `testcases.json` · File task: `testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (sheet mới "Đọc to cảnh báo tương tác", mã `DDITTS`; trên nhánh `docs` `feat/adhoc-20261210-interaction-warning-tts`, chưa commit)
- Log: `evidence/testcase-xlsx-round2.log` (vòng sửa: `validate`, `build`, `merge` đều exit 0, không có cảnh báo ghi đè); vòng đầu `evidence/testcase-xlsx.log`

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Đọc to cảnh báo tương tác thuốc (Mobile) (`DDITTS`) | 33 | 29 | 0 | 4 |

Kỹ thuật: EP cho tên thuốc / `warning_message` / `disclaimer` (lớp 1–6), bảng quyết định 3 rule (có tương tác × có mức 4), BVA cỡ chữ tối đa 1.5 trên 360dp, đoán lỗi (bấm liên tục; dừng giữa lúc engine khởi động; engine lỗi; lỗi lạ từ plugin). TC-DDITTS-29..33 thêm ở vòng sửa sau review, phủ H1, M1, M2, M3.

- Test case `Pending` cần người chạy:
  - TC-DDITTS-25: đọc tiếng Việt trên Android thật khi bật chế độ máy bay (AC8).
  - TC-DDITTS-26: đọc trên iPhone thật khi đang gạt im lặng (AC8).
  - TC-DDITTS-27: máy Android không có giọng `vi-VN` hiện thông báo, không crash (AC7).
  - TC-DDITTS-28: bấm loa nhanh 6 lần liên tiếp, không đọc chồng, không treo.
- Bug đã ghi vào Bug Report: không có.

## 5b. Lỗi sản phẩm tìm thấy

Không có lỗi mới ở giai đoạn này. Lỗi tràn nút "Xác nhận & Tiếp tục" khi chữ phóng to (238px) đã được phát hiện và sửa trong giai đoạn implement (`04` §1 P5–P6), ghi ở cột Actual của TC-DDITTS-23. Bốn lỗi H1, M1, M2, M3 do review tìm ra đã sửa ở vòng implement P9–P12 (`04`); test tương ứng (TC-DDITTS-29..33) pass.

## 6. Test không ổn định hoặc bị skip

- Không có test bất ổn. Test của task chạy 3 lần trong phiên này (implement P6, test expanded, test JSON), cả 3 lần 43/43 pass. Vòng sửa: P11 và P12 đều 54/54 pass; `speech_reader_test` không dùng `sleep`, cấu hình chậm điều khiển bằng `Completer`.
- 2 test skip trong bộ mobile có từ trước, không thuộc task.
- Bộ test tích hợp backend không chạy, lý do ở §4.

## 7. Phát sinh

- `scope.py --stage test` vòng sửa (`evidence/test2-scope.log`) báo 71 file ngoài phạm vi: 60 file `backend` (task catalog, như dưới) và 11 file `frontend/mobile` của implement (đã duyệt, gồm `speech_reader_test.dart` mới), báo chỉ vì chưa commit. Giai đoạn test vòng này không sửa file nào ngoài `work/`. Vòng đầu báo 73 file, gồm hai nhóm:
  - 63 file trong `backend` (module `catalog`, `adherence`, `medication`, `interaction`, migration `20261210073803/073807`, unit test): thay đổi chưa commit của task `adhoc-20261210-catalog-withdrawn-warning` trên nhánh cùng tên. Không thuộc task này, không đụng tới.
  - 10 file `frontend/mobile` của giai đoạn implement (đã duyệt), báo ngoài phạm vi chỉ vì chưa commit. Sẽ hết khi commit trên nhánh task.
- Nên commit code `frontend` trên nhánh task sớm, để tránh lặp lại việc chuyển nhánh làm code lẫn sang task khác.

## Bước tiếp theo

- Đang chờ: người duyệt (cập nhật số liệu vòng sửa H1–M3). 4 test case Pending trên máy thật vẫn chờ người dùng.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261210-interaction-warning-tts test`; sau đó review lại (`wf-review`), nên ở phiên mới.
- Cập nhật lần cuối: 2026-12-10, Claude Code
