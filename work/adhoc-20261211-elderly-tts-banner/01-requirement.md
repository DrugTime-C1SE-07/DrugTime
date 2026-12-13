---
task: adhoc-20261211-elderly-tts-banner
title: Loa đọc cảnh báo tương tác cho người lớn tuổi: đọc ngắn, mượt, không dừng được, icon loa trong banner có motion
type: feature
size: S
contract_change: no
affected: [frontend]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 14:55 +0700
content_hash: sha256:c9ac5dfc6f34676b
---

# adhoc-20261211-elderly-tts-banner · Tối ưu loa đọc cảnh báo tương tác

## 1. Vấn đề

- Lời đọc quá dài: `buildInteractionSpeech` (`interaction_speech_text.dart:22`) đọc mọi tương tác kèm nguyên văn `warningMessage` và lời miễn trừ.
- Đọc giật, khựng. Nguyên nhân giả thuyết (chưa đo trên máy thật): (a) lần bấm đầu phải chạy `_configure()` (`speech_reader.dart:100`, 5-6 lần gọi plugin tuần tự) rồi mới nói; (b) văn bản dài thành một utterance dài, engine ngắt nghỉ không đều; (c) rebuild `setState` khi bắt đầu đọc.
- Người dùng có thể bấm dừng giữa chừng (`read_aloud_button.dart:55`) nên bỏ qua cảnh báo.
- Nút "Nghe cảnh báo" là nút to nằm trong danh sách, không nằm trong banner mức độ.

## 2. Yêu cầu

1. **Lời đọc ngắn, nhấn mạnh.** Mở đầu bằng cụm cảnh báo theo mức (chống chỉ định: "Cảnh báo nguy hiểm!"; còn lại: "Chú ý!"). Chỉ đọc tối đa 3 tương tác nặng nhất, mỗi tương tác một câu "A với B, mức độ …". Kết bằng đúng một câu khuyến nghị cố định ("Không tự ý dùng chung. Hỏi bác sĩ hoặc dược sĩ trước khi dùng."). Quá 3 tương tác: thêm "Còn N tương tác khác, xem trên màn hình." Bỏ `warningMessage` và disclaimer khỏi lời đọc (vẫn hiển thị trên màn hình).
2. **Hộp thoại thiếu dữ liệu** (`buildInsufficientDataSpeech`): cũng rút gọn, giữ QD-37 (không bao giờ nói "không có tương tác"; nói rõ "chưa đủ dữ liệu, không có nghĩa là an toàn").
3. **Mượt:** khởi tạo engine (`_configure`) chạy ngầm ngay khi hộp thoại hiện, để lần bấm đầu nói ngay; mỗi lời đọc là một utterance ngắn, không chia nhỏ.
4. **Không cho dừng:** đã bắt đầu đọc thì bấm loa lần nữa không dừng (không đổi icon sang "dừng"). Chỉ dừng khi hộp thoại đóng (widget bị gỡ) hoặc app xuống nền. Đọc xong thì có thể bấm nghe lại.
5. **Icon loa nhỏ trong banner mức độ** (hàng `headerTitle`, bên phải) thay nút to trong danh sách, ở cả hai hộp thoại (`InteractionWarningDialog`, `InsufficientDataDialog`). Vùng bấm ≥ `SimpleModeSizes.minTapTarget`, có `Semantics` / tooltip "Nghe cảnh báo".
6. **Motion:** bấm thì icon phóng to rồi thu nhỏ nhẹ (scale 1.0 → ~1.2 → 1.0, ~300 ms); khi đang đọc, lặp nhịp zoom nhẹ cho đến khi đọc xong. Tắt motion (đứng yên) khi `MediaQuery.disableAnimations`.
7. Lỗi (thiếu giọng vi-VN, engine lỗi) vẫn báo như hiện tại, hiển thị dưới banner.

## 3. Tiêu chí chấp nhận (kiểm thử được)

- AC1: `buildInteractionSpeech` với 5 tương tác trả về lời đọc có cụm mở đầu theo mức, đúng 3 tương tác nặng nhất, câu "Còn 2 tương tác khác", câu khuyến nghị cố định, không chứa `warningMessage` hay disclaimer; độ dài < 400 ký tự với dữ liệu mẫu.
- AC2: `buildInsufficientDataSpeech` không chứa "không có tương tác"; có "không có nghĩa là an toàn".
- AC3: widget test: bấm icon loa khi đang đọc không gọi `reader.stop()` và không đổi trạng thái; đóng hộp thoại thì gọi `stop()`.
- AC4: widget test: icon loa nằm trong banner, có animation scale khi đang đọc; với `disableAnimations: true` thì không có animation.
- AC5: `_configure` được gọi một lần khi hộp thoại hiện, không phải chờ lần bấm đầu (test với fake `SpeechReader`/`FlutterTts` đếm lần gọi).
- AC6: test cũ `read_aloud_button_test.dart`, `speech_reader_test.dart` được cập nhật; `flutter test` và `flutter analyze` sạch.

## 4. Phạm vi

| Submodule | Ảnh hưởng | Ghi chú |
|---|---|---|
| frontend | Có | `core/speech/speech_reader.dart`, `interaction_check/presentation/interaction_speech_text.dart`, `widgets/read_aloud_button.dart`, `widgets/interaction_warning_dialog.dart` + test |
| backend, api_contract, tests, docs | Không | `contract_change: no` |

Không chạm dữ liệu sức khỏe, PEP, schema. Chạm an toàn dùng thuốc gián tiếp (lời cảnh báo), nhưng nội dung chính thức vẫn hiển thị trên màn hình; size S chấp nhận được vì không đổi dữ liệu hay logic engine tương tác.

## File sẽ thay đổi

| Submodule | Đường dẫn | Việc |
|---|---|---|
| frontend | mobile/lib/core/speech/speech_reader.dart | thêm `warmUp()` |
| frontend | mobile/lib/features/interaction_check/presentation/interaction_speech_text.dart | lời đọc ngắn |
| frontend | mobile/lib/features/interaction_check/presentation/widgets/read_aloud_button.dart | `ReadAloudBanner`, motion, không dừng |
| frontend | mobile/lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart | dùng banner |
| frontend | mobile/test/core/speech/speech_reader_test.dart | test warmUp |
| frontend | mobile/test/features/interaction_check/interaction_speech_text_test.dart | test lời đọc |
| frontend | mobile/test/features/interaction_check/read_aloud_button_test.dart | test banner |

## Checklist

- [x] Lời đọc ngắn (AC1, AC2)
- [x] `warmUp()` (AC5)
- [x] Banner, motion, không dừng (AC3, AC4)
- [x] Cập nhật test; `flutter test`, `flutter analyze` (AC6)

## 5. Giả định và câu hỏi mở

| # | Câu hỏi | Giả định mặc định |
|---|---|---|
| Q1 | Có tự đọc ngay khi hộp thoại hiện không? | Không tự đọc; người dùng bấm icon loa. |
| Q2 | Khi app xuống nền có dừng không? | Có dừng (giữ hành vi hiện tại, tránh đọc khi màn hình tắt). |
| Q3 | Giữ tốc độ đọc 0.8 (Android) / 0.42 (iOS)? | Giữ; chỉ đổi nội dung và cách khởi tạo. |
| Q4 | Không đo được độ giật trên máy thật trong phiên này. | Chấp nhận kiểm bằng test + người dùng thử trên máy sau khi xong. |

## 6. Bước tiếp theo

Chờ người duyệt. Branch hiện tại (`fix/adhoc-20261211-mobile-display-font-scale`) thuộc task khác; cần nhánh `feat/adhoc-20261211-elderly-tts-banner` trước khi implement (theo `wf-git`).

Lệnh duyệt (chạy trong terminal của bạn):

```
python .agents/scripts/gate.py approve adhoc-20261211-elderly-tts-banner requirement
```
