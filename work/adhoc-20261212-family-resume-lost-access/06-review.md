---
task: adhoc-20261212-family-resume-lost-access
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-13 00:44 +0700
content_hash: sha256:ca0e397c37b39aa8
inputs:
  01-requirement.md: sha256:9d3d943bc9c63fc5
  03-plan.md: sha256:03850cc63af38701
  04-impl-notes.md: sha256:0cb2ae5677ba325c
  05-test-report.md: sha256:5844e79e7064d9a0
---

# adhoc-20261212-family-resume-lost-access · Review

## 1. Kết luận

**Đạt, kèm lưu ý.** 0 Critical, 0 High; còn mở 2 Medium (M2, M3), 7 Low. M1 đã sửa.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| frontend | `git -C frontend diff` và file mới `family_meal_route.dart` (chưa commit nên `main...HEAD` rỗng) |
| docs | chỉ `Test_Cases.xlsx` (nhị phân), kiểm qua `testcases.json` và `testcase_xlsx.py validate` |

Người review: hai subagent độc lập (`flutter-reviewer`, `code-reviewer`), không đọc `04`/`05`. Phiên chính cũng là phiên đã implement, chỉ tổng hợp và kiểm chứng.

Kết quả `scope.py --stage implement`: chỉ `.gitignore`, `AGENTS.md` ngoài phạm vi (sửa từ trước task).

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC1–AC7 đạt |
| Phạm vi | đúng bảng `03` |
| Contract | không đổi |
| Bất biến kiến trúc | 2, 4: dữ liệu đọc lại từ server, 403 vẫn qua `revoke` |
| Bảo mật | không secret, không log dữ liệu sức khỏe; xem M2 (QD-29) |
| Xử lý lỗi | L3 |
| Hiệu năng | chỉ thêm request khi quay lại app; L2, L4 |
| Chất lượng test | M3, L5 |
| Dễ đọc và nhất quán | không có vấn đề; không `print`, không `TODO` |
| Đối chiếu 04/05 với log | số pass/fail khớp (`implement-M1.log` 245 pass, `test-mobile-full.log` 2352 pass / 3 fail / 2 skip). `04`/`05`/TC-02 ghi AC2 do test sẵn có phủ: test đó không tải `range`/`interactions`/`food`, nên chưa đủ; đã bổ sung bằng chứng ở `evidence/review-checks.log` |

## 4. Phát hiện

Đường dẫn tính từ `frontend/mobile/lib/features/patient_monitor/presentation/`.

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Đã sửa (M1) | `widgets/family_meal_route.dart:50-58` | `popUntil` từng đóng cả màn nhắc liều. Nay dừng ở route có tên; T11 fail trước, pass sau (`evidence/implement-M1-red.log`, `implement-M1.log`). Phần sửa này do phiên chính tự kiểm, không qua reviewer độc lập | — |
| Low (L7) | `widgets/family_meal_route.dart:50-58` | Sau khi sửa M1: màn con bữa ăn nằm dưới một màn của app thì không được đóng (suy từ code, chưa test) | Navigator riêng cho luồng bữa ăn nếu xảy ra thật |
| Medium (M2) | cùng chỗ | Màn con được đóng trong post-frame; nếu app `paused` trước khi có khung hình thì màn chi tiết còn dữ liệu trong RAM tới lúc quay lại (QD-29). Suy từ code, chưa kiểm trên thiết bị; khả năng thấp vì `inactive` thường còn vẽ khung hình | Xóa hoặc che nội dung màn con ngay, hoặc chấp nhận rủi ro |
| Medium (M3) | `patient_monitor_controller_test.dart:254` | AC2 không được test sẵn có kiểm cho `range`/`interactions`/`food` | Đưa test trong `scratch/review_check_test.dart` vào bộ test |
| Low (L1) | `patient_monitor_controller.dart:100-104` | Bấm back hệ thống khi `_restore` đang chạy vẫn đọc dữ liệu, ghi thêm `access_logs` | Kiểm `_watchId == id` trước `refresh()` |
| Low (L2) | `patient_monitor_controller.dart:85` | Màn theo dõi bị màn khác che vẫn đọc lại khi quay lại app | Chấp nhận hoặc chỉ đọc khi route hiện hành |
| Low (L3) | `patient_monitor_controller.dart:100-104` | Tải danh sách lỗi lúc khôi phục thì không tải lại; tiêu đề giữ "Người bệnh" | Tải lại danh sách trong `refresh` khi thiếu người đó |
| Low (L4) | `patient_monitor_screen.dart:394-401` | Kéo làm mới sau khôi phục lỗi có thể tải lịch sử/tương tác hai lần | Giữ một nơi gọi |
| Low (L5) | các file test | Chưa test: 403 do tắt consent khi còn liên kết; màn con đã đóng ngay lúc không khả dụng; tải lại tab `dose`/`medications`; đường đi qua `app.dart` | Bổ sung khi sửa M1 |
| Low (L6) | `patient_monitor_screen.dart` `PopScope` | Back hệ thống không gọi `leave()`, dữ liệu còn trong RAM tới lúc đổi phiên (có từ trước task) | Task riêng |

## 5. Mô tả PR

Thứ tự merge: `frontend` → `docs` → superproject.

**frontend** — `fix(family): keep monitored patient screen after app resume`
Task adhoc-20261212-family-resume-lost-access. Ra nền rồi quay lại báo sai "đã dừng chia sẻ". Nay controller nhớ người đang xem, vẫn xóa dữ liệu khi ra nền, quay lại thì kiểm quyền và tải lại; màn gợi ý bữa ăn được giữ. Test: AC1–AC7 (T1–T11). Thử tay: mở đa nhiệm rồi quay lại ở màn theo dõi, Lịch sử, gợi ý bữa ăn. Rủi ro: M2. 3 test iOS CI fail trên Windows do CRLF.

**docs** — `test(testcase-book): add family resume cases`
15 test case FAMRESUME (12 Pass, 3 Pending). `Test_Cases.xlsx` có thể xung đột với nhánh `feat/adhoc-20261211-family-missed-popup`; merge sau thì chạy lại `testcase_xlsx.py merge`.

**superproject** — `chore: bump frontend and docs (adhoc-20261212-family-resume-lost-access)`
Kèm `work/adhoc-20261212-family-resume-lost-access/` (trừ `scratch/`). Liên kết hai PR trên.

## 6. Ghi chú cho quy trình

- `04` ghi một test sẵn có phủ AC2 mà không đối chiếu test đó tải những dữ liệu nào.

## Bước tiếp theo

- Đang chờ: người dùng.
- Việc cần làm: duyệt review, rồi commit và mở PR theo mục 5.
- Cập nhật lần cuối: 2026-12-13, Claude Code
