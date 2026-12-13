---
task: adhoc-20261212-family-resume-lost-access
stage: implement
owner: Ngọc Việt
started_at: 2026-12-13 00:15
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-13 00:42 +0700
content_hash: sha256:0cb2ae5677ba325c
inputs:
  01-requirement.md: sha256:9d3d943bc9c63fc5
  03-plan.md: sha256:03850cc63af38701
---

# adhoc-20261212-family-resume-lost-access · Implement

## 1. Tiến độ

Đường dẫn log tính từ `work/adhoc-20261212-family-resume-lost-access/`.

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `flutter test .../patient_monitor_screen_test.dart`: T1, T4, T5 fail trên code cũ | `evidence/implement-P1.log` |
| P2 | xong | test `patient_monitor` + `family_tab_screen`: pass | `evidence/implement-P2-P4.log` |
| P3 | xong | như trên: T1, T3, T5 pass | `evidence/implement-P2-P4.log` |
| P4 | xong | T7 pass; bỏ tạm `stopWatching()` thì T7 fail (đã khôi phục) | `evidence/implement-P2-P4.log`, `evidence/implement-P4-red.log` |
| P5 | xong | T8, T9 fail trước; sau sửa, thêm T9b (chi tiết món), 92/92 pass | `evidence/implement-P5-red.log`, `evidence/implement-P5.log` |
| P6 | xong | `flutter test`: 2352 pass, 2 skip, 3 fail ngoài task; `flutter analyze`: no issues | `evidence/implement-final-frontend.log`, `evidence/implement-analyze.log` |
| M1 (từ review) | xong | T11 fail trước, pass sau; `patient_monitor` + `family_tab` + `meal_suggestion`: 245 pass | `evidence/implement-M1-red.log`, `evidence/implement-M1.log` |

T3 và T10 pass cả trên code cũ (code cũ luôn hiện R8 hoặc đóng màn), nên chỉ là test giữ hành vi. T2 (AC2) do test sẵn có `background offline logout clear all sources...` phủ. T9b viết sau khi sửa, chưa chạy trên code cũ.

### Truy vết AC → test

| AC | Test |
|---|---|
| AC1 | T1, T7 |
| AC2 | T2: `background offline logout clear all sources...` (sẵn có) |
| AC3 | T3, T10 |
| AC4 | T4 |
| AC5 | T5 |
| AC6 | T6: `quay lại khả dụng chỉ đọc lại người màn chi tiết còn đang xem` |
| AC7 | T8, T9, T9b, T10, T11 |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| frontend | `fix/adhoc-20261212-family-resume-lost-access` (từ `main` 20534335) | 3 file sửa + 1 file mới trong `mobile/lib`, 4 file test (đúng bảng `03`) |

Kết quả `scope.py --stage implement`: chỉ còn `.gitignore`, `AGENTS.md` (sửa từ trước task) — log: `evidence/implement-scope.log`. Chưa commit.

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| frontend | `flutter test` | 2352 / 3 / 2 | `evidence/implement-final-frontend.log` |
| frontend | `flutter analyze` | no issues | `evidence/implement-analyze.log` |

Hồi quy của bug: fail ở `implement-P1.log` và `implement-P5-red.log`, pass ở `implement-P5.log`. Số trên là lần chạy sau khi sửa M1.

3 fail đều ở `test/core/config/ios_unsigned_ipa_ci_test.dart` (ký tự CR trong file cấu hình iOS). Task không sửa file nào trong số đó; các file đó ở working copy là `w/crlf` (index `i/lf`) và `git status` không báo đổi, nên lỗi do checkout CRLF trên Windows. Chưa chạy lại trên `main` sạch.

## 3b. Bộ test case Excel

Làm ở giai đoạn test.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- QD-29 (dòng 204, 205) / AC1–AC7: dữ liệu vẫn bị xóa khi không khả dụng; chỉ `_watchId` được giữ.
- `FamilyMealRoute` đóng màn con trong post-frame; thứ tự này được T9 (màn phân tích) và T9b (chi tiết món) phủ.
- Test gọi thẳng `setSession`, không đi qua `app.dart`. Đã đọc: `_familyChanged` truyền `session.userId` (ổn định qua refresh token), chỉ null khi đăng xuất hoặc hết phiên, lúc đó xóa `_watchId` là đúng.
- Gọi lại gợi ý sau resume không kèm `previous_suggestion_id`: theo `ai_meal/application/suggest_meals.py` không tính lượt "Gợi ý khác" và đi qua cache. Khi Redis lỗi (fail-open) có thể gọi LLM lại, và món có thể khác lần trước.
- Chưa chạy trên thiết bị iOS/Android.

## 6. Phát sinh

- Review M1: `popUntil` đóng cả màn nhắc liều. Nay dừng ở route có tên. Còn lại: màn con bữa ăn nằm dưới một màn của app thì không được đóng.
- M3 (test AC2 yếu) chưa sửa.

- `.gitignore`, `AGENTS.md` ngoài phạm vi: có từ trước, không đụng.
- `dart format` đã đổi định dạng `patient_monitor_lookup_test.dart` (ngoài plan); đã trả về đúng bản gốc.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người dùng thử trên thiết bị, rồi duyệt giai đoạn `implement`.
- Cập nhật lần cuối: 2026-12-13, Claude Code
