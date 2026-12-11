---
task: adhoc-20261211-mobile-display-font-scale
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 12:08 +0700
content_hash: sha256:5913675f666fd523
inputs:
  01-requirement.md: sha256:d5029be636cd7e0b
---

# adhoc-20261211-mobile-display-font-scale · Plan

## 1. Giải pháp

1. **Font (AC6):** đặt `fontFamily: 'Inter'` ở `ThemeData` chưa đủ, vì style của AppBar, nút, hint, snackbar, dialog là `TextStyle` const không có family và thay `DefaultTextStyle`. Phải thêm `fontFamily` vào mọi `AppTextStyles`, `SimpleModeTextStyles` và hai style inline, giữ cả `ThemeData.fontFamily`. Tái dùng `AppTypography.fontFamily`.
2. **Cỡ chữ (AC5):** thay `MediaQuery.withClampedTextScaling(maxAppTextScale)` bằng `MediaQuery.withNoTextScaling` ở `app.dart` (gồm `_SessionLoadingApp`) và `reminder_launch_app.dart`; xóa `maxAppTextScale`. Chế độ đơn giản không phụ thuộc cỡ chữ hệ thống (cỡ lấy từ `SimpleModeTextStyles`), nên chữ to vẫn hoạt động.
3. **Dọn mã chết:** xóa `HomeLayout.fixedTextScale` và 3 wrapper. Giữ `HomeShortcuts.large` (chế độ đơn giản dùng) và các nhánh `textScaler` cục bộ (test điều khiển trực tiếp, sản xuất chỉ cho 1.0).
4. **Bố cục hẹp (AC1-AC3):** viết test quét có nạp font Inter thật trước, ghi nhận chỗ nào fail, rồi chỉ sửa chỗ fail: nhãn lối tắt Home 2 dòng; lời chào 2 dòng khi rộng <360; header Thuốc (ẩn mascot <360, tiêu đề `FittedBox` scaleDown) và hint ngắn hơn; `dose_history_tile` cho tên thuốc xuống 2 dòng; clip "Hộp thuốc hôm nay"; thanh điều hướng chỉ sửa nếu test fail.
5. Display size không tắt được; chỉ phần bố cục xử lý.

## 2. Khảo sát

Do subagent `planner` (chỉ đọc) thực hiện; agent chính đã kiểm lại các điểm: `app_theme.dart` (`AppTextStyles`, `maxAppTextScale`), `home_screen.dart:203-236,364`, `adherence_history_screen.dart:69,612`, `app.dart:1312`, `MediaQuery.withNoTextScaling` có trong Flutter SDK. Các đoạn còn lại là kết quả của subagent, chưa tự kiểm: `simple_mode_theme.dart` style và `SimpleModeScaling`, `my_medications_screen.dart:418-450,610`, `dose_history_tile.dart:220-237`, `app_nav_bar.dart`, test hiện có tham chiếu cỡ chữ (`medication_screens_test.dart:627,637`, `adherence_demo_layout_test.dart`, `home_greeting_cta_test.dart:35-61`).

Quyết định nghiệp vụ: không áp dụng (lỗi bố cục UI, không chạm quy tắc nghiệp vụ trong `docs`).

## 3. File sẽ thay đổi (ranh giới phạm vi)

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| frontend | mobile/lib/app/theme/app_theme.dart | sửa | `fontFamily` mọi style; xóa `maxAppTextScale` |
| frontend | mobile/lib/app/theme/simple_mode_theme.dart | sửa | `fontFamily` mọi style |
| frontend | mobile/lib/app/app.dart | sửa | `withNoTextScaling` kể cả `_SessionLoadingApp` |
| frontend | mobile/lib/app/reminder_launch_app.dart | sửa | `withNoTextScaling` |
| frontend | mobile/lib/app/app_nav_bar.dart | sửa (chỉ nếu test P9 fail) | nhãn/viên chọn ở 320dp |
| frontend | mobile/lib/app/app_shell.dart | sửa (chỉ nếu test P9 fail) | như trên |
| frontend | mobile/lib/features/home/presentation/home_screen.dart | sửa | bỏ `fixedTextScale` và wrapper; lời chào hẹp |
| frontend | mobile/lib/features/home/presentation/widgets/home_shortcuts.dart | sửa | nhãn 2 dòng |
| frontend | mobile/lib/features/home/presentation/scene/greeting_name.dart | sửa | 2 dòng khi rộng <360 |
| frontend | mobile/lib/features/medication/presentation/screens/my_medications_screen.dart | sửa | header, hint tìm kiếm |
| frontend | mobile/lib/features/adherence_history/presentation/widgets/dose_history_tile.dart | sửa | tên thuốc 2 dòng |
| frontend | mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart | sửa (chỉ nếu test P8 fail) | clip pane trên |
| frontend | mobile/lib/features/profile/presentation/screens/profile_screen.dart | sửa (chỉ nếu quét fail) | dòng danh sách |
| frontend | mobile/test/app/text_scaling_policy_test.dart | thêm | AC5 |
| frontend | mobile/test/app/app_font_test.dart | thêm | AC6 |
| frontend | mobile/test/app/narrow_layout_scan_test.dart | thêm | AC1, AC2, AC3 |
| frontend | mobile/test/support/inter_font.dart | thêm | nạp Inter thật cho test |
| frontend | mobile/test/features/medication/medication_screens_test.dart | sửa | bài cỡ chữ 1.5 chuyển sang theo chiều rộng |
| frontend | mobile/test/features/adherence_history/adherence_demo_layout_test.dart | sửa | như trên |
| frontend | mobile/test/features/simple_mode/simple_mode_schedule_test.dart | sửa | test fail có sẵn: thêm `scrollUntilVisible` tới 'Tuần 1' (phát sinh khi implement) |

## 4. Checklist

- [ ] P1 [frontend] Viết test AC5: `DrugTimeApp` và `ReminderLaunchApp` ở cỡ chữ hệ thống 0.85/1.0/1.5/2.0 đều có `TextScaler.noScaling` — file: mobile/test/app/text_scaling_policy_test.dart — AC: AC5 — xong khi: test fail ở 1.5 và 2.0
- [ ] P2 [frontend] Thay clamp bằng `withNoTextScaling` (kể cả `_SessionLoadingApp`), xóa `maxAppTextScale` — file: mobile/lib/app/app.dart, reminder_launch_app.dart, theme/app_theme.dart — AC: AC5 — xong khi: P1 pass, `flutter test test/app test/features/medication` pass
- [ ] P3 [frontend] Viết test AC6 cho cả hai theme: font hiệu lực `Inter` ở AppBar, FilledButton, TextButton, hint, AlertDialog, SnackBar, `Text` thường — file: mobile/test/app/app_font_test.dart — AC: AC6 — xong khi: test fail
- [ ] P4 [frontend] Thêm `fontFamily` vào theme, mọi `AppTextStyles`, `SimpleModeTextStyles`, hai style inline — file: theme/app_theme.dart, theme/simple_mode_theme.dart — AC: AC6 — xong khi: P3 pass
- [ ] P5 [frontend] Xóa `HomeLayout.fixedTextScale` và 3 wrapper — file: features/home/presentation/home_screen.dart — AC: AC4 — xong khi: `flutter test test/features/home` pass
- [ ] P6 [frontend] Viết `inter_font.dart` và test quét 4 tab ở 320x568, 320x640, 360x640 với dữ liệu mẫu (có tên thuốc dài): không exception, không `RenderParagraph.didExceedMaxLines` ngoài danh sách cho phép — file: mobile/test/support/inter_font.dart, test/app/narrow_layout_scan_test.dart — AC: AC1, AC3 — xong khi: test chạy, ghi lại danh sách màn fail vào evidence
- [ ] P7 [frontend] Sửa Home: nhãn lối tắt 2 dòng, lời chào 2 dòng khi rộng <360 (giữ `home_greeting_cta_test` ở 360) — file: home_shortcuts.dart, greeting_name.dart, home_screen.dart — AC: AC1, AC2 — xong khi: phần Home của P6 pass; thêm test AC2 (320x568, có liều, nút xác nhận bấm được sau `ensureVisible`)
- [ ] P8 [frontend] Sửa Thuốc (header, hint) và Lịch nhắc (tên thuốc 2 dòng, clip "Hộp thuốc hôm nay": `history-summary` không vượt `history-top-pane`) — file: my_medications_screen.dart, dose_history_tile.dart, adherence_history_screen.dart (nếu cần) — AC: AC1 — xong khi: phần tương ứng của P6 pass
- [ ] P9 [frontend] Kiểm nhãn viên chọn của thanh điều hướng ở 320dp không bị che; chỉ sửa nếu fail. Kiểm Hồ sơ, chỉ sửa nếu fail — file: app_nav_bar.dart, app_shell.dart, profile_screen.dart — AC: AC1 — xong khi: P6 pass toàn bộ
- [ ] P10 [frontend] Chuyển hai bài cỡ chữ 1.5 sang kiểm theo chiều rộng — file: medication_screens_test.dart, adherence_demo_layout_test.dart — AC: AC4 — xong khi: pass
- [ ] P10b [frontend] Sửa test fail có sẵn: thêm `scrollUntilVisible(find.text('Tuần 1'), ...)` trước `expect` — file: mobile/test/features/simple_mode/simple_mode_schedule_test.dart — AC: AC4 — xong khi: test pass
- [ ] P11 [frontend] Chạy `flutter test` toàn bộ, lưu log — file: work/<task>/evidence/implement-flutter-test.log — AC: AC4 — xong khi: pass, hoặc ghi rõ test fail có sẵn

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| text_scaling_policy: noScaling ở 4 mức, cả `ReminderLaunchApp` | AC5 | frontend |
| app_font: Inter ở 7 thành phần x 2 theme | AC6 | frontend |
| narrow_layout_scan: 4 tab x 3 kích cỡ, không overflow/ellipsis ngoài danh sách | AC1, AC3 | frontend |
| home_narrow: liều + nút xác nhận bấm được ở 320x568 | AC2 | frontend |
| `home_greeting_cta_test` hiện có vẫn pass ở 360 | AC4 | frontend |

### Tích hợp

Không có (chỉ UI client, không chạm backend). Widget test là mức cao nhất.

## 6. Migration

Không có.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| frontend | fix/adhoc-20261211-mobile-display-font-scale |
| (superproject) | fix/adhoc-20261211-mobile-display-font-scale |

## 8. Rủi ro

- Inter rộng khác Roboto nên bố cục máy thật lệch nhẹ; test chỉ phản ánh nếu nạp Inter (P6).
- Mất phóng chữ hệ thống ảnh hưởng người mắt kém (đã chấp nhận; chế độ đơn giản bù).
- Ước lượng độ rộng của subagent là tính thô; P6, P8, P9 phải xác nhận bằng test trước khi sửa bố cục.
- Chưa kiểm: Hồ sơ ở 320dp có dữ liệu, kích thước thật của viên chọn thanh điều hướng.
- `missing_config_app.dart` và stub web không áp chính sách (chỉ dùng cho dev).

## 9. Câu hỏi mở

- Q1: lời chào ở <360dp xuống 2 dòng (giữ cỡ chữ) hay thu nhỏ? Mặc định: 2 dòng, vì yêu cầu 01 không hạ cỡ chữ.
- Q2: tiêu đề một dòng như "Thuốc của tôi" có được `FittedBox` thu nhỏ không? Mặc định: có, chỉ cho tiêu đề; nội dung luôn xuống dòng. Ẩn mascot khi rộng <360.

## 10. Phát sinh

- 2026-12-11: implement phát hiện test fail có sẵn ở commit gốc (`simple_mode_schedule_test.dart`, dòng 332); người dùng đồng ý sửa trong task, plan reopen, thêm file và bước P10b.

## Bước tiếp theo

- Đang chờ: người duyệt (và Q1-Q2 nếu muốn đổi mặc định).
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn plan bằng `gate.py` trong terminal; sau đó agent làm implement từ P1, có thể giao `worker` cho P7-P9 song song vì khác file.
- Cập nhật lần cuối: 2026-12-11, Claude Code
