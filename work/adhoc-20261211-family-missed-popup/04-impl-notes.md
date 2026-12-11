---
task: adhoc-20261211-family-missed-popup
stage: implement
owner: Ngọc Việt
started_at: 2026-12-11 20:00
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 21:59 +0700
content_hash: sha256:a5a998520f24ffad
inputs:
  01-requirement.md: sha256:65392f8a6d37271e
  03-plan.md: sha256:c2a2e4f215108341
---

# adhoc-20261211-family-missed-popup · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `pytest tests/unit/test_alert_dispatch.py` fail đúng lý do (3 fail) trước khi sửa | `evidence/implement-P1.log` |
| P2 | xong | 4 test mới pass; `pytest tests/unit tests/architecture`: 44 fail giống hệt trước khi sửa; ruff sạch trên file đã sửa | `evidence/implement-P2.log`, `before.txt`, `after.txt` |
| P3 | xong | test frontend mới fail biên dịch trước khi sửa | `evidence/implement-P3.log` |
| P4 | xong | `flutter test test/core/notification` pass | `evidence/implement-P5.log` |
| P5 | xong | `flutter test test/core/notification` 171 pass; `flutter analyze` sạch | `evidence/implement-P5.log` |
| P6 | xong có điều kiện | tích hợp: 8 fail giống hệt trước khi sửa (401 từ môi trường test) | `evidence/implement-P6.log`, `int-before.txt`, `int-after.txt` |
| P7 | xong (người dùng kiểm tay) | Người dùng báo đã kiểm trên máy Android thật: ổn (2026-12-11). Chưa ghi chi tiết từng ca (AC2, AC8, AC9, AC10) nên chưa có log | |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| backend | `feat/adhoc-20261211-family-missed-popup` | `src/drugtime/modules/adherence/domain/alert.py`, `src/drugtime/modules/adherence/application/scan_missed_doses.py`, `src/drugtime/notification_gateway/fcm.py`, `tests/unit/test_alert_dispatch.py` |
| frontend | `feat/adhoc-20261211-family-missed-popup` | `mobile/lib/core/notification/notification_service.dart`, `mobile/lib/core/notification/family_push_service.dart`, `mobile/lib/main.dart`, `mobile/test/core/notification/family_push_service_test.dart`, `mobile/test/core/notification/notification_service_test.dart` |

Kết quả `python .agents/scripts/scope.py adhoc-20261211-family-missed-popup --stage implement`: mọi file của task `[OK]`; `.gitignore` và `AGENTS.md` báo ngoài phạm vi nhưng đã sửa từ trước phiên; `test_alert_timing_and_naming.py` có trong plan nhưng không cần sửa — log: `evidence/implement-scope.log`

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả | Log |
|---|---|---|---|
| backend | `.venv/Scripts/python.exe -m pytest tests/unit tests/architecture` (kèm plugin tạm, xem Phát sinh) | 2795 pass, 44 fail (có sẵn), 1 skip | `evidence/implement-final-backend.log` |
| frontend | `flutter test` | 2316 pass, 2 skip, 0 fail | `evidence/implement-final-frontend.log` |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- Thứ tự gửi: bản notification (client cũ) trước, bản data-only sau, để thông báo full-screen thay bản của OS (cùng tag `family_alert_<id>`, id 0). Thứ tự đến thực tế không đảm bảo.
- Thêm so với plan: `FamilyPushService` nhớ id đã hiện full-screen (`_missedShown`) để bản notification đến sau lúc app mở không thay lại bằng thông báo thường.
- Gateway so sánh type bằng chuỗi `"missed_dose"` riêng vì chỉ được import qua `adherence.api` (không sửa `api.py`, ngoài plan); test khóa hai giá trị khớp nhau.
- AC đã làm: AC1 (test gateway + scan), AC3, AC4, AC8 (test chi tiết thông báo). AC2, AC9, AC10 cần máy thật. AC5, AC6, AC7 không đổi logic, dùng test tích hợp hiện có.
- `notification_service_test.dart`: kỳ vọng số channel đổi từ 1 lên 2 vì thêm channel `family_alerts_high`.

## 6. Phát sinh

1. **`main` của backend hỏng sẵn**: `catalog/repository.py:49` dùng `_NEXT_STATUS` chưa được định nghĩa ở đâu (commit b73ebd3), nên mọi test import API đều lỗi khi thu thập. Đã sửa ở task `adhoc-20261211-catalog-next-status-undefined` (PR backend #81); nhánh backend của task này đã dựng lại trên commit sửa đó và `test_alert_dispatch.py` + `test_catalog_imports.py` pass không cần plugin (23 pass, `evidence/implement-P2-nohack.log`). Trước đó tôi dùng plugin tạm `work/adhoc-20261211-family-missed-popup/scratch/fixnext.py` (chỉ để kiểm chứng, không nằm trong repo).
2. 44 test unit và 8 test tích hợp fail sẵn trên `main` (cùng tập trước và sau khi sửa).
3. P7 (full-screen khi thông báo cục bộ thay bản của OS, hiện từ isolate nền, quyền full-screen-intent): người dùng báo ổn; không có log chi tiết từng ca.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn implement trong terminal của họ.
- Cập nhật lần cuối: 2026-12-11 (sau khi dựng lại nhánh backend), Claude Code
