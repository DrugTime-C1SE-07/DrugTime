---
task: adhoc-20261211-mobile-display-font-scale
stage: implement
owner: Ngọc Việt
started_at: 2026-12-11 11:00
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 12:08 +0700
content_hash: sha256:2da1fcc72c68ece3
inputs:
  01-requirement.md: sha256:d5029be636cd7e0b
  03-plan.md: sha256:5913675f666fd523
---

# adhoc-20261211-mobile-display-font-scale · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `flutter test test/app/text_scaling_policy_test.dart`: RED, 8 fail (scaler là clamped hệ thống, kể cả x1.0) | `evidence/implement-P1.log` |
| P2 | xong | `flutter test test/app test/features/medication`: 304 pass (gồm 8 test P1); `flutter analyze lib/app` sạch | `evidence/implement-P2.log` |
| P3 | xong | `flutter test test/app/app_font_test.dart`: RED, 2 fail (fontFamily null) | `evidence/implement-P3.log` |
| P4 | xong | `flutter test test/app/app_font_test.dart test/app/theme`: 7 pass; analyze sạch | `evidence/implement-P4.log` |
| P5 | xong | `flutter test test/features/home`: 140 pass; analyze sạch | `evidence/implement-P5.log` |
| P6 | xong | `flutter test test/app/narrow_layout_scan_test.dart`: RED trước sửa (Home, Thuốc, Lịch nhắc fail), pass sau sửa | `evidence/implement-P6.log`, `evidence/implement-P6-final.log` |
| P7 | xong | Home: nhãn lối tắt 2 dòng; lời chào 2 dòng khi <360dp, giữ cỡ chữ (đã bỏ phần giảm 0.85x của worker); AC2 pass. `scan + test/features/home`: 165 pass | `evidence/implement-P7-greeting.log` |
| P8 | xong | Thuốc (hint), Lịch nhắc (`dose_history_tile` tên 2 dòng); `adherence_history_screen.dart` không sửa | `evidence/implement-P7-P9.log` |
| P9 | xong | thêm 12 test viên chọn nav không đè icon/nhãn ở 320 và 360dp: 12 pass, không cần sửa nav bar. Profile không fail ở scan | `evidence/implement-P9.log` |
| P10 | xong | `medication_screens_test.dart`: 2 bài cỡ chữ 1.5 chuyển sang màn hẹp 320x640 (23 pass). `adherence_demo_layout_test.dart` chưa chuyển (vòng lặp scale 1.0/2.0 nay tương đương nhau, vẫn pass) | `evidence/implement-P10.log` |
| P10b | xong | `simple_mode_schedule_test.dart`: thêm `scrollUntilVisible`; test pass | `evidence/implement-final-frontend.log` |
| P11 | xong | `flutter test`: +2290 ~2, All tests passed; `flutter analyze` sạch (lần chạy trước, lib không đổi sau đó) | `evidence/implement-final-frontend.log` |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| frontend | fix/adhoc-20261211-mobile-display-font-scale | mobile/lib/app/app.dart, reminder_launch_app.dart, theme/app_theme.dart, theme/simple_mode_theme.dart; lib/features/home/.../home_screen.dart, scene/greeting_name.dart, widgets/home_shortcuts.dart; lib/features/medication/.../my_medications_screen.dart; lib/features/adherence_history/.../dose_history_tile.dart; test/app/{app_font,narrow_layout_scan,text_scaling_policy}_test.dart; test/support/inter_font.dart; test/features/medication/medication_screens_test.dart; test/features/simple_mode/simple_mode_schedule_test.dart |

Kết quả `scope.py --stage implement`: 13 file OK; `[NGOÀI]` chỉ `.codex/hooks.json` (có sẵn từ đầu phiên) và `AGENTS.md` (sửa khi ghi quy ước subagent, trước task) — log: `evidence/implement-scope.log`

## 3. Kết quả test cuối

| frontend | `flutter test` | +2290 ~2 skip, 0 fail | `evidence/implement-final-frontend.log` |
| frontend | `flutter analyze` | sạch | `evidence/implement-final-analyze.log` |

Test fail có sẵn (`simple_mode_schedule_test.dart`, 'Tuần 1' dưới màn hình) đã sửa bằng `scrollUntilVisible`, sau khi người dùng đồng ý và reopen plan. Baseline ở `5ee45647` (git worktree) đã xác nhận nó fail từ trước.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

## 6. Phát sinh

1. **Test fail có sẵn:** đã sửa trong task (người dùng đồng ý, plan reopen, thêm file và P10b vào plan).
2. **Lời chào Home:** worker từng giảm chữ 0.85x ở ≤360dp (trái 01 §10); đã bỏ. Hiện: <360dp xuống 2 dòng, giữ cỡ chữ; đúng 360dp giữ 1 dòng + ellipsis vì `home_greeting_cta_test` (task trước) bắt buộc, scan chỉ cho phép ngoại lệ này ở 360dp. Cần người dùng xác nhận, hoặc cho đổi test cũ để lời chào 2 dòng ở 360dp.
3. Lịch nhắc: ở 320x568/640 phần tóm tắt nằm dưới vùng cuộn (pane trên giới hạn 66% chiều cao); test chỉ kiểm cuộn tới được, không kiểm thấy ngay không cần cuộn. Chưa sửa `adherence_history_screen.dart`.
4. Hint tìm kiếm Thuốc đổi thành 'Tên thuốc, hoạt chất' (không dùng gợi ý của plan vì vẫn bị cắt ở 360). Mascot và tiêu đề header Thuốc chưa sửa vì scan không fail.
5. Worker đã chạy `dart format` ngoài phạm vi trên 8 file; đã `git checkout` hoàn tác cả 8 (`app_colors.dart`, `dose_timeline_rail.dart`, `add_medication_screen.dart`, `medication_added_screen.dart`, 4 test). Tôi lỡ chạy `git stash` trong frontend rồi `git stash pop` ngay; các stash cũ của người dùng còn nguyên.
6. `adherence_demo_layout_test.dart` (có trong bảng plan) chưa chuyển sang kiểm theo chiều rộng.
7. Chưa xem bằng mắt trên máy thật/emulator (lời chào 2 dòng có thể chen chip banner ở 320dp).

## Bước tiếp theo

- Đang chờ: người duyệt. Plan bị reopen nên phải duyệt lại plan trước, rồi duyệt implement; Phát sinh 2 (lời chào ở 360dp) cần xác nhận
- Việc cần làm: người duyệt chạy lệnh duyệt plan, rồi lệnh duyệt implement bằng `gate.py` trong terminal của họ
- Cập nhật lần cuối: 2026-12-11 12:00, Claude Code
