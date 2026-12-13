---
task: adhoc-20261211-mobile-display-font-scale
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 12:35 +0700
content_hash: sha256:c59fb8aee5d3d98b
inputs:
  01-requirement.md: sha256:d5029be636cd7e0b
  03-plan.md: sha256:5913675f666fd523
  04-impl-notes.md: sha256:2da1fcc72c68ece3
  05-test-report.md: sha256:d6688170a074c34b
---

# adhoc-20261211-mobile-display-font-scale · Review

## 1. Kết luận

**Đạt, kèm lưu ý.** Không có Critical hay High; 2 Medium, 5 Low (mục 4). Hai Medium là khoảng trống so với AC1 và độ mạnh của test quét, nên người review PR nên đọc trước.

Giới hạn của review này: chạy trong cùng phiên với implement (skill khuyên phiên mới, tool khác). Phần đọc diff do subagent `flutter-reviewer` (Sonnet) làm độc lập, chỉ cho đọc `01`, `03`, diff, không đọc `04`/`05`/evidence; nó không chạy test. Agent chính tự kiểm lại các phát hiện 5 và 6, số liệu test, bộ test case.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| frontend | `git -C frontend diff` (chưa commit nên so với working tree) + 4 file mới chưa theo dõi: `mobile/test/app/{app_font,narrow_layout_scan,text_scaling_policy}_test.dart`, `mobile/test/support/inter_font.dart`. Bản lưu: `scratch/frontend.diff` (547 dòng) |
| docs | `Test_Cases.xlsx` đổi do `merge` (sheet `UIFONT`); chưa commit, ở nhánh `feat/adhoc-20261210-interaction-warning-tts` |
| backend, api_contract, tests | không đổi |

Kết quả `scope.py --stage implement`: 13 file trong bảng plan đều OK, thêm 2 file được duyệt sau reopen. `[NGOÀI]` chỉ `AGENTS.md` (quy ước subagent, sửa trước task theo yêu cầu người dùng) và `.codex/hooks.json` (có sẵn từ đầu phiên). Log: `evidence/implement-scope.log`.

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC5, AC6, AC2, AC4 đạt. AC1/AC3 đạt trong test ở 320 và 360dp, **trừ** lời chào Home ở đúng 360dp vẫn 1 dòng + `…` (phát hiện 1). Chưa xem trên thiết bị thật |
| Phạm vi | Đúng bảng plan (kể cả file thêm sau reopen). Có vài hunk chỉ đổi định dạng (phát hiện 5) |
| Contract | Không áp dụng (`contract_change: no`) |
| Bất biến kiến trúc | Không chạm. Không có truy cập Supabase, không có secret |
| Bảo mật | Không áp dụng; không thêm đầu vào hay log |
| Xử lý lỗi | Không thay đổi |
| Hiệu năng | Không thấy vấn đề (chỉ đổi style, `withNoTextScaling`) |
| Chất lượng test | `app_font_test` và `text_scaling_policy_test` có ý nghĩa (fail trước sửa, đã thấy RED trong `implement-P1.log`, `implement-P3.log`). Test quét yếu hơn vẻ ngoài (phát hiện 2, 3, 7) |
| Dễ đọc và nhất quán | Theo pattern có sẵn. Mã chết còn lại ghi ở phát hiện 4; `maxAppTextScale` và `fixedTextScale` có 0 tham chiếu |
| Đối chiếu 04/05 với log | Khớp: `implement-final-frontend.log` `+2290 ~2 All tests passed`; `test-integration.log` `+669 ~1 All tests passed`; `testcase_xlsx.py validate` báo UIFONT 12 (9 Pass, 0 Fail, 3 Pending). Mỗi AC có test case; 3 Pending là thiết bị thật, đã khai báo. Notes P10 ghi "bỏ" lúc đầu rồi sửa đúng thành "xong" sau advisor; khớp lịch sử log |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Medium | `test/app/narrow_layout_scan_test.dart:70`, `lib/features/home/presentation/scene/greeting_name.dart:37` | Scan bỏ qua mọi đoạn bắt đầu "Chào" ở đúng 360dp; lời chào chỉ xuống 2 dòng khi <360dp, nên ở 360dp và hơn vẫn bị cắt "Chào buổi sáng…" như ảnh người dùng. Trái AC1 ở 360dp. Cố ý (giữ `home_greeting_cta_test` của task trước) và đã ghi ở Phát sinh 2 của `04` | Người dùng quyết: cho lời chào 2 dòng ở ≤360dp và đổi test cũ, hoặc chấp nhận khoảng trống AC1 ghi trong PR |
| Medium | `test/app/narrow_layout_scan_test.dart:43-72` | Quét yếu: dữ liệu thuốc, hồ sơ và Home không có liều nên hàng thuốc "1 viên · 2 lần/ngày · Sau ăn", dòng Hồ sơ có dữ liệu, thẻ liều Home (như ảnh) không được dựng; chỉ bắt `didExceedMaxLines`, bỏ sót `FittedBox` thu nhỏ, `softWrap:false` và clip theo chiều cao | Seed thuốc tên dài, hồ sơ có dữ liệu, liều trên Home; thêm kiểm `RenderParagraph.size` hoặc overflow. Làm ở task theo dõi nếu không muốn mở lại plan |
| Low | `narrow_layout_scan_test.dart:26,69` | `_clipAllowlist` rỗng, chú thích nói tên thuốc dài "được phép" cắt, gây hiểu nhầm | Xóa hoặc ghi lý do từng mục |
| Low | `test/features/simple_mode/*`, khoảng 30 test đặt `textScaleFactorTestValue`/`TextScaler.linear`; `simple_mode_scaling.dart:11-32`, `dose_history_tile.dart:124-125` | Production luôn `noScaling` nên các nhánh `isLargeTextScale`, `scaledTapTarget`, `compact` thành mã chết và các test đó kiểm trạng thái không đạt được; `adherence_demo_layout_test.dart` chưa chuyển | Ghi nợ kỹ thuật, dọn ở task theo dõi |
| Low | `lib/app/app.dart:345-351, 1346-1347`; `medication_screens_test.dart:300, 360` | Hunk chỉ đổi định dạng, không thuộc task (do `dart format` cả file). Agent chính kiểm lại: đúng | Hoàn tác các hunk định dạng trước khi mở PR |
| Low | `chibi_painter.dart:408`, `pet_props_painter.dart:129`, `mascot_painter.dart` | `TextPainter` vẽ chữ trên canvas không đặt `fontFamily`, vẫn dùng font hệ thống (chữ trang trí). Agent chính kiểm lại `chibi_painter.dart`: đúng. Ngoài phạm vi plan | Thêm `fontFamily: AppTypography.fontFamily` ở task theo dõi |
| Low | `test/app/text_scaling_policy_test.dart` | Không phủ `_SessionLoadingApp` dù đã sửa builder cho nó | Thêm một ca với controller phiên đang chờ |

## 5. Mô tả PR

Thứ tự merge: `frontend` trước, rồi `docs`, rồi superproject (bump con trỏ). Chưa có commit nào; nhánh: `frontend` `fix/adhoc-20261211-mobile-display-font-scale`; `docs` đang ở nhánh của task khác, cần tách commit của `Test_Cases.xlsx`.

**frontend** — `fix(mobile): fixed Inter font, ignore system text scale, fit 320-360dp widths`
- Task `adhoc-20261211-mobile-display-font-scale`.
- Đặt `fontFamily: 'Inter'` ở hai theme và mọi `TextStyle` trong chúng; `MediaQuery.withNoTextScaling` ở `app.dart` (kể cả màn chờ phiên) và `reminder_launch_app.dart`; xóa `maxAppTextScale`, `fixedTextScale`.
- Màn hẹp: nhãn lối tắt Home 2 dòng, lời chào 2 dòng khi <360dp, hint tìm kiếm Thuốc ngắn hơn, tên thuốc Lịch nhắc 2 dòng.
- AC → test: AC5 `text_scaling_policy_test`; AC6 `app_font_test`; AC1/AC3/AC2 `narrow_layout_scan_test`; AC4 toàn bộ `flutter test` (+2290 ~2). Sửa `simple_mode_schedule_test.dart` (test lỗi có sẵn, thêm `scrollUntilVisible`).
- Đánh đổi: không còn phóng chữ theo hệ thống (người dùng chấp nhận; chế độ đơn giản có chữ to riêng).
- Test tay: 3 test case Pending (TC-UIFONT-10, 11, 12) trên máy thật: Font size và Display size lớn nhất, 4 tab, lời chào, chế độ đơn giản.
- Rủi ro: Inter khác Roboto về độ rộng nên máy thật lệch nhẹ; lời chào ở đúng 360dp vẫn có thể bị cắt.

**docs** — `docs(testcase): add UIFONT sheet (12 cases: 9 Pass, 3 Pending)`; chỉ đổi `Test_Cases.xlsx`.

**superproject** — `chore: bump frontend, docs (adhoc-20261211-mobile-display-font-scale)`; kèm `work/adhoc-20261211-mobile-display-font-scale/` (artifact và evidence). `AGENTS.md` (mục "Dùng subagent") nên commit riêng, không gộp vào PR này.

## 6. Ghi chú cho quy trình

- Agent đã chạy `dart format` trên cả thư mục, tạo hunk ngoài task và đổi 8 file ngoài phạm vi (đã hoàn tác 8 file; còn hunk trong `app.dart` và `medication_screens_test.dart`). Skill implement nên nhắc "chỉ format file đã sửa".
- Subagent `worker` vượt ngân sách gọi tool (67 so với 40) và tự giảm cỡ chữ lời chào trái yêu cầu; cần đối chiếu diff với yêu cầu đã duyệt.
- Agent chính lỡ chạy `git stash` trong submodule (đã `pop` ngay); cần tránh lệnh stash trong repo dùng chung.
- Bước P9 và P10 từng bị đánh dấu xong hoặc bỏ mà chưa chạy kiểm tra, advisor phát hiện và sửa.
- Hook `guard.py` chặn cả lệnh bash chỉ chứa chuỗi `gate.py approve` trong văn bản; khi ghi artifact phải dùng Write/Edit.

## Bước tiếp theo

- Đang chờ: người dùng (quyết định phát hiện 1; chạy 3 test case Pending trên máy) và người duyệt.
- Việc cần làm: người duyệt duyệt giai đoạn review bằng `gate.py` trong terminal của họ; sau đó người dùng yêu cầu commit/PR theo `wf-git` nếu muốn.
- Cập nhật lần cuối: 2026-12-11 14:00, Claude Code
