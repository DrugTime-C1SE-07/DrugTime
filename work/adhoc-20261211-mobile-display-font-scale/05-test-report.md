---
task: adhoc-20261211-mobile-display-font-scale
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 12:27 +0700
content_hash: sha256:d6688170a074c34b
inputs:
  01-requirement.md: sha256:d5029be636cd7e0b
  03-plan.md: sha256:5913675f666fd523
  04-impl-notes.md: sha256:2da1fcc72c68ece3
---

# adhoc-20261211-mobile-display-font-scale · Test tích hợp

## 1. Môi trường

- Task chỉ đổi UI client (`contract_change: no`, không chạm backend, DB, API). Không có test tích hợp backend; mức test cao nhất là widget test Flutter trong `frontend/mobile/test`, tải font Inter thật (`test/support/inter_font.dart`).
- Lệnh chuẩn bị: không cần reset DB hay khởi động service.
- Nhánh: `frontend`: `fix/adhoc-20261211-mobile-display-font-scale`. Test do giai đoạn implement viết; giai đoạn này không thêm code test.

## 2. Kết quả theo tiêu chí chấp nhận

| AC | Test | Kết quả |
|---|---|---|
| AC1 | `narrow_layout_scan_test` (12 test quét 4 tab x 320x568, 320x640, 360x640) + 12 test viên chọn thanh điều hướng | pass |
| AC2 | `narrow_layout_scan_test`: "AC2: liều đến giờ ở 320x568, nút xác nhận và giờ vẫn bấm được" | pass |
| AC3 | như AC1 (ma trận kích cỡ x 4 tab) | pass |
| AC4 | toàn bộ `flutter test` + hai bài cỡ chữ 1.5 của màn Thuốc chuyển sang 320x640 | pass |
| AC5 | `text_scaling_policy_test` (8 test: `DrugTimeApp` và `ReminderLaunchApp` x 4 mức cỡ chữ hệ thống) | pass |
| AC6 | `app_font_test` (2 test: theme thường và chế độ đơn giản, 7 thành phần) | pass |

Ghi chú: AC1/AC3 đạt ở 320 và 360dp trong test; **chưa xem trên thiết bị thật** (TC-UIFONT-10, 11, 12 Pending).

## 3. Kịch bản chất lượng đã phủ

Không áp dụng. Task không chạm vùng rủi ro nào trong `AGENTS.md` (dữ liệu sức khỏe, phân quyền, ghi nhận liều, tương tác thuốc, schema, ranh giới module, bí mật). Nút xác nhận liều chỉ được kiểm là hiển thị và bấm được ở màn hẹp (AC2), không đổi logic ghi nhận.

## 4. Toàn bộ bộ test

- Lệnh (giai đoạn này): `cd frontend/mobile && flutter test --no-pub test/app test/features/home test/features/simple_mode test/features/medication test/features/adherence_history` → `evidence/test-integration.log`: +669 ~1 (1 skip có sẵn), All tests passed, 3 phút 19 giây.
- Toàn bộ `flutter test` chạy ở giai đoạn implement, sau lần sửa cuối: +2290 ~2, All tests passed — `evidence/implement-final-frontend.log`. Từ đó đến nay không có thay đổi code.
- `flutter analyze`: sạch (`evidence/implement-final-analyze.log`).
- `scope.py --stage test`: báo `[NGOÀI]` cho `.codex/hooks.json`, `AGENTS.md` và các file `lib/**` đã sửa ở giai đoạn implement (đã duyệt). Giai đoạn này không sửa file nào ngoài `work/`. Log: `evidence/test-scope.log`.

## 5. Bộ test case Excel

- Spec: `work/adhoc-20261211-mobile-display-font-scale/testcases.json` · File task: `testcases.xlsx` (đã dựng) · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` — **đã gộp** (`merge` OK, log `evidence/testcase-merge.log`), thay đổi chưa commit trong submodule `docs`, nhánh `feat/adhoc-20261210-interaction-warning-tts` theo lựa chọn của người dùng.
- Log: `evidence/testcase-xlsx.log`

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| UIFONT | 12 | 9 | 0 | 3 |

- Test case `Pending` cần người chạy (cần điện thoại): TC-UIFONT-10 (4 tab với Font size và Display size lớn nhất), TC-UIFONT-11 (lời chào 2 dòng và chip banner ở màn rộng <360dp), TC-UIFONT-12 (chế độ đơn giản vẫn chữ to khi hệ thống đặt cỡ chữ nhỏ).
- Bug đã ghi vào Bug Report: không có.

## 5b. Lỗi sản phẩm tìm thấy

Không có.

## 6. Test không ổn định hoặc bị skip

- Skip: 1 test có sẵn trong nhóm chạy lần này, 2 trong toàn bộ bộ; không do task này. Chưa xác minh lý do skip (`~2` trong log).
- Không có test không ổn định. Chạy một lần mỗi lệnh.

## 7. Phát sinh

- Đã gộp test case vào `Test_Cases.xlsx` ở nhánh hiện tại của `docs` (không phải nhánh task) theo yêu cầu của người dùng; file chưa commit, cần commit riêng khi gộp nhánh.
- Lời chào Home ở đúng 360dp vẫn 1 dòng + `…` (do `home_greeting_cta_test` của task trước); test quét cho phép ngoại lệ đó.
- Lịch nhắc ở 320dp: phần tóm tắt nằm dưới vùng cuộn, chỉ kiểm được là cuộn tới.

## Bước tiếp theo

- Đang chờ: người dùng (chạy 3 test case Pending trên máy) và người duyệt.
- Việc cần làm: người duyệt duyệt giai đoạn test bằng `gate.py` trong terminal của họ.
- Cập nhật lần cuối: 2026-12-11 13:00, Claude Code
