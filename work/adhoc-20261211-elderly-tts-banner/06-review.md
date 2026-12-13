---
task: adhoc-20261211-elderly-tts-banner
stage: review
status: draft
---

# adhoc-20261211-elderly-tts-banner · Review

## 1. Kết luận

**Chưa đạt** (1 High, 3 Medium, 3 Low). Code đúng các AC chức năng và test pass; chặn vì thiếu bộ test case Excel theo `wf-testcase` (mức High theo skill review).

Giới hạn review: reviewer là chính agent đã implement, không độc lập; chưa dùng `flutter-reviewer`/`code-reviewer`. Chưa chạy trên máy thật.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| frontend | `git -C frontend diff` (7 file, +411/-262, chưa commit; so với HEAD `c8b15238`) |
| backend, api_contract, tests, docs | không đổi (`contract_change: no`) |

Kết quả `scope.py --stage implement`: 7 file task đều `[OK]`; 17 `[NGOÀI]` (log `evidence/implement-scope.log`), gồm `AGENTS.md`, `.codex/hooks.json` (sửa từ trước task) và các file của commit font-scale vì nhánh tách từ nhánh font-scale chưa vào `main`. Không file `[NGOÀI]` nào do task này sửa (đã kiểm: `git diff` của frontend chỉ còn 7 file).

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC1–AC6 đáp ứng trong code: lời đọc `interaction_speech_text.dart:32-49`, `warmUp` `speech_reader.dart:115`, không dừng `read_aloud_button.dart:106`, banner/motion trong cùng file. Không phát hiện sai lệch. |
| Phạm vi | Xem mục 2. Mục "File sẽ thay đổi" được thêm vào 01 sau khi implement (đã duyệt lại). |
| Contract | Không áp dụng. |
| Bất biến kiến trúc | Chỉ đổi lời đọc phía client; không chạm PEP, `access_logs`, schema, engine tương tác. Bất biến 6 giữ nguyên (không LLM). QD-37 giữ: không bao giờ nói "không có tương tác" (có test). |
| Bảo mật | Không secret, không log dữ liệu thuốc ngoài `debugPrint` lỗi plugin. Không có vấn đề. |
| Xử lý lỗi | Lỗi voice/engine vẫn hiện dưới banner; `warmUp` nuốt lỗi có `debugPrint`. Xem M1. |
| Hiệu năng | `warmUp` chạy một lần khi dialog hiện; `AnimationController` được dispose. Không vấn đề. |
| Chất lượng test | Có đường lỗi (thiếu giọng, engine lỗi, lỗi lạ), paused, dispose, tắt animation. Xem M2, L3. |
| Dễ đọc và nhất quán | Xem L1, L2. |
| Đối chiếu 04/05 với log | 04 ghi 59 test nhóm + 2297 pass toàn app + 13 info analyze: khớp `evidence/*.log` (`+59`, `+2297 ~2`, 0 `[E]`). 04 ghi "flutter analyze tới chỗ file sửa sạch" nhưng dòng đó không có log (đã ghi rõ trong 04). Không có `05` (task S). Bộ test case Excel: không có (H1). |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| High | `work/adhoc-20261211-elderly-tts-banner/` thiếu `testcases.json`/`.xlsx` | `testcase_xlsx.py validate` báo "Không có testcases.json". `AGENTS.md` yêu cầu `wf-testcase` ở cuối implement với task size S. Mỗi AC chưa có test case truy được tới log. | Reopen implement, chạy `wf-testcase` cho AC1–AC6, gộp vào file tổng, rồi duyệt lại. |
| Medium | `read_aloud_button.dart:106` | Không cho dừng + engine treo (đặc biệt iOS không trả kết quả `speak`) thì `_speaking` kẹt `true`: loa không bấm lại được, icon nhịp mãi, chỉ thoát bằng đóng hộp thoại. Chưa có timeout. | Thêm giới hạn thời gian (vd. theo độ dài lời đọc) tự trả về idle; hoặc xác nhận đã thử trên iOS. |
| Medium | `interaction_speech_text.dart:42-43` | Tương tác mức 3 ("Nghiêm trọng - Cân nhắc thay thế") chỉ mở đầu "Chú ý!", cùng cụm với mức 1-2; yêu cầu ban đầu là nhấn mạnh và cảnh báo cao. Đúng 01 nhưng có thể chưa đủ mạnh. | Xin người dùng xác nhận; cân nhắc mở "Cảnh báo!" từ mức 3. |
| Medium | `read_aloud_button.dart:70` | `warmUp` giờ chạm plugin ngay khi hộp thoại hiện, đảo ghi chú cũ "mở hộp thoại không chạm plugin". Mọi test mở dialog mà không truyền `reader` sẽ tạo `FlutterTts` thật (full suite vẫn pass nhưng dựa vào việc lỗi plugin bị nuốt). | Chấp nhận có ghi nhận, hoặc luôn truyền fake reader trong test dialog. |
| Low | `read_aloud_button.dart` (tên file) | File chứa `ReadAloudBanner` nhưng tên là `read_aloud_button`; test cũng vậy. Giữ để khỏi đổi import, lệch tên. | Đổi tên file ở task sau. |
| Low | `read_aloud_button.dart:12` | Banner gói sẵn icon/tiêu đề nên có nhiều tham số (8); khó dùng lại ngoài hai hộp thoại. | Chấp nhận. |
| Low | `test/.../read_aloud_button_test.dart` | AC4 "icon nằm trong banner" chỉ kiểm ở mức widget, không có test ở mức hộp thoại; không test chữ banner dài trên màn 320dp. | Thêm một widget test dialog 320dp. |

## 5. Mô tả PR

Chưa soạn vì kết luận là "Chưa đạt". Ghi nhớ khi soạn lại: PR `frontend` phải merge sau PR font-scale (nhánh này tách từ `c8b15238`), rồi PR superproject bump con trỏ `frontend`; `work/adhoc-20261211-elderly-tts-banner/` commit trên nhánh task của superproject. Cách test tay: mở hộp thoại cảnh báo, bấm loa, kiểm đọc ngắn, bấm lại không dừng, đóng hộp thoại thì dừng; thử trên Android và iOS.

## 6. Ghi chú cho quy trình

- Agent bỏ sót mục "File sẽ thay đổi" ở 01 task S và bỏ sót `wf-testcase` ở cuối implement.
- Agent chạy `dart format` trên cả thư mục `lib`/`test`, đổi 198 file ngoài phạm vi; phải hoàn nguyên. Skill implement nên nhắc chỉ format file trong bảng.
- Agent viết code trước test cho phần banner/warmUp, không có bước RED.

## Bước tiếp theo

- Đang chờ: người dùng quyết định
- Việc cần làm: reopen implement để làm `wf-testcase` (H1), và xác nhận M1/M2; hoặc chấp nhận ghi rủi ro vào PR
- Cập nhật lần cuối: 2026-12-11, Claude Code
