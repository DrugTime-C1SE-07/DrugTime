---
task: adhoc-20261211-family-missed-popup
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 22:37 +0700
content_hash: sha256:71dda429f324e291
inputs:
  01-requirement.md: sha256:65392f8a6d37271e
  03-plan.md: sha256:c2a2e4f215108341
  04-impl-notes.md: sha256:a5a998520f24ffad
---

# adhoc-20261211-family-missed-popup · Test tích hợp

## 1. Môi trường

- Postgres Supabase local (container `supabase_db_DrugTime-backend`), không phải DB sạch: CLI `supabase` chưa cài nên không `db reset`; hai migration thiếu (`20261209223800_auth_sessions.sql`, `20261210104300_catalog_sync_worker_grants_and_recovery.sql`) được người dùng áp tay; còn dòng `qd_5948` do test cũ để lại.
- Backend: nhánh `feat/adhoc-20261211-family-missed-popup` dựng trên `4c37639` (bản sửa catalog, PR backend #81) cộng thay đổi chưa commit của task.
- Task không sửa file test tích hợp nào.

## 2. Kết quả theo tiêu chí chấp nhận

| AC | Mức | Test | Kết quả |
|---|---|---|---|
| AC1 | unit | `test_missed_dose_alert_sends_notification_then_high_priority_data_only`, `..._data_send_failure_does_not_block_notification`, `..._unregistered_token_reported_once`, `test_other_alert_types_still_send_one_message` | pass (`implement-P2-nohack.log`) |
| AC2, AC9, AC10 | manual | Người dùng kiểm trên Android thật (2026-12-11) | Người dùng báo ổn; **không có log hay ảnh**, chỉ lời báo |
| AC3, AC4, AC8 | unit | `family_push_service_test.dart`, `notification_service_test.dart` | pass (`implement-final-frontend.log`); AC8 mới chỉ kiểm bằng unit, chưa kiểm máy thật khi tắt quyền |
| AC5 | integration | `test_integration_caregiver_revocation_stops_alert_immediately__AC4`, `test_permission_lost_between_pending_and_verification__AC28` | pass |
| AC6 | integration | `test_overlapping_scans_single_effect__AC24`, `test_verified_missed_creates_one_log_notification_push__AC17` | pass |
| AC7 | unit | không có | **Chưa phủ**: không test tự động nào kiểm công tắc `missed_dose_family_alerts` ảnh hưởng việc gửi (chỉ có test GET/PUT tùy chọn). Logic ở `adherence/adapters/outbound/other_modules.py:67`, task không sửa |

## 3. Kịch bản chất lượng đã phủ

- Rút liên kết rồi quét: không thông báo (AC5, pass).
- Quét chồng lấn: một bản ghi, một thông báo (AC6, pass).
- Truy cập chéo patient (403 + dòng `denied`): không phủ bởi task này vì task không đổi endpoint đọc dữ liệu; nằm ngoài phạm vi.
- Gửi push chỉ mang câu chung và `notification_id` (CD6): đã có trong unit, chưa kiểm lại trên payload thật qua FCM.

## 4. Toàn bộ bộ test tích hợp

- Lệnh: `cd backend && .venv/Scripts/python.exe -m pytest tests/integration -q -p no:cacheprovider`
- Kết quả: **1645 pass, 28 fail, 6 error, 162 skip, 1 xpass**, 12 phút 57 giây. Log `evidence/test-integration.log`, danh sách `evidence/integration-failed.txt` (34 dòng).
- Tập 34 mục fail/error **giống hệt** lần chạy của task `adhoc-20261211-catalog-next-status-undefined` (chạy trước khi có thay đổi của task này): không có fail mới do task.
- Trúng đích: `test_alert_dispatch_api.py` + `test_missed_dose_verification.py`: 28 pass, 3 fail (`evidence/test-integration-targeted-verbose.log`). Ba test fail là `..._inbox_fetch__AC1_AC2_AC6`, `..._patch_notification_marks_as_read__AC7`, `..._alert_timing_and_naming_flow`.
- Baseline: bỏ tạm thay đổi của task (`git stash`), `test_alert_dispatch_api.py` vẫn fail đúng ba test đó (`evidence/test-integration-baseline-nochange.log`): có sẵn, không do task.

## 5. Bộ test case Excel

- Spec `testcases.json` · File task `testcases.xlsx` · File tổng `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (nhánh docs `feat/adhoc-20261211-family-missed-popup`, dựng chồng lên nhánh docs của task catalog vì cùng sửa file Excel; chưa commit)
- Log: `evidence/testcase-xlsx.log`

| Chức năng | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| FAMMISS | 12 | 10 | 0 | 2 |

- Pending cần người chạy: `TC-FAMMISS-07` (AC7, chưa có test) và `TC-FAMMISS-12` (AC8, tắt quyền full-screen-intent trên máy thật).
- `TC-FAMMISS-11` (AC2, AC9, AC10) ghi Pass theo lời người dùng, không có bằng chứng ghi lại.
- Bug Report: không có.

## 5b. Lỗi sản phẩm tìm thấy

Không có lỗi do thay đổi của task. Phát hiện ngoài phạm vi:

- Ba test hộp thư trong `test_alert_dispatch_api.py` hỏng từ trước: fixture `client_as` chỉ override `identity.current_user`, còn `GET/PATCH /notifications` dùng `notification_user` nên trả `401`. Khi thử dùng phiên đăng nhập thật thì còn danh sách rỗng và `403` (nghi do bước PEP, chưa xác minh). Cần task riêng; tôi đã hoàn lại thử nghiệm, không sửa file test.
- 31 mục fail/error khác (xóa tài khoản, đổi email, snapshot thông báo...) có sẵn, không chạm code của task.

## 6. Test không ổn định hoặc bị skip

- 162 test skip có sẵn trong bộ test.
- DB local không sạch (xem mục 1); nên chạy lại sau `supabase db reset`.

## 7. Phát sinh

1. Không có test cho AC7; đề xuất task riêng hoặc bổ sung trước khi merge nếu muốn.
2. Nhánh docs xếp chồng: docs #82 (catalog) phải merge trước, hoặc sẽ xung đột file nhị phân.
3. File `scan_missed_doses.py`, `alert.py`, `fcm.py`, mobile... hiện `[NGOÀI]` ở `scope.py --stage test` vì chỉ giai đoạn implement được sửa chúng; chúng nằm trong bảng file đã duyệt (`evidence/test-scope.log`).

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn test; quyết định có chặn merge vì AC7 chưa có test và AC8 chưa kiểm không.
- Cập nhật lần cuối: 2026-12-11, Claude Code
