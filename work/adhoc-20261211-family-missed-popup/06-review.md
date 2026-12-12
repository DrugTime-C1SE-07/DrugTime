---
task: adhoc-20261211-family-missed-popup
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 22:43 +0700
content_hash: sha256:67d891f5ed12200d
inputs:
  01-requirement.md: sha256:65392f8a6d37271e
  03-plan.md: sha256:c2a2e4f215108341
  04-impl-notes.md: sha256:a5a998520f24ffad
  05-test-report.md: sha256:71dda429f324e291
---

# adhoc-20261211-family-missed-popup · Review

## 1. Kết luận

Đạt, kèm lưu ý. 0 Critical, 0 High, 4 Medium, 6 Low. Review do hai subagent độc lập (`python-reviewer` cho backend, `flutter-reviewer` cho mobile), đọc diff trước khi đọc `04`, `05`; tôi đối chiếu lại với log. Hạn chế: hook chặn reviewer backend đọc `git diff` và `01`/`03` nguyên văn nên họ đối chiếu AC theo mô tả; không ai chạy trên thiết bị. Mức Medium của "AC7/AC8 chưa có test" là nhận định của tôi: nếu người duyệt coi "AC mức unit chưa có test" là High thì phải reopen implement.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| backend | `git -C backend diff` (4 file chưa commit: `scan_missed_doses.py`, `alert.py`, `fcm.py`, `test_alert_dispatch.py`; nhánh dựng trên `4c37639`) |
| frontend | `git -C frontend diff` (5 file mobile: `family_push_service.dart`, `notification_service.dart`, `main.dart` và 2 test) |
| docs | `Test_Cases.xlsx` (nhị phân do script sinh) |

Kết quả `scope.py --stage implement` (`evidence/review-scope.log`): file của task `[OK]`; `[NGOÀI]` còn lại là file của task catalog, `.gitignore`, `AGENTS.md`, một file docs không do task này sửa.

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC1 đạt (`fcm.py:104-121`: legacy gửi trước, rồi data-only HIGH; loại alert khác vẫn một message). AC3, AC4 đạt. AC8 đạt ở mức hành vi OS, không có test (Medium 3). AC2, AC9, AC10 chỉ có lời người dùng. AC5, AC6 đạt (tích hợp). AC7 không có test (Medium 3). |
| Phạm vi | Đạt; chỉ file trong bảng đã duyệt. |
| Contract | Không đổi (`contract_change: no`). Payload FCM không thuộc OpenAPI. |
| Bất biến kiến trúc | CD6 giữ: data-only chỉ có `notification_id` và `type` (`fcm.py:49-58`), body hằng số, `visibility: private`. Không import module mới. |
| Bảo mật | Log chỉ có `notification_id` và tên lớp lỗi, không lộ token hay payload. Không secret. |
| Xử lý lỗi | Lỗi một message không chặn message kia; UNREGISTERED báo đúng một lần (`or`). Không nuốt lỗi. |
| Hiệu năng | Thêm một request FCM mỗi token cho liều bỏ lỡ (Low 7). |
| Chất lượng test | Có ý nghĩa nhưng thiếu vài đường (Medium 2, 3). |
| Dễ đọc và nhất quán | Dùng chung `missedFamilyNotificationDetails` cho foreground và nền; hằng `"missed_dose"` lặp hai nơi (Low 5). |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp: frontend 2316 pass/2 skip/0 fail (`implement-final-frontend.log`); backend 23 pass không cần plugin (`implement-P2-nohack.log`); tích hợp 1645 pass/34 fail giống hệt trước thay đổi (`test-integration.log`, `integration-failed.txt`). `04` còn ghi 44 fail unit và dùng plugin tạm: đã lỗi thời vì bản sửa catalog (PR backend #81) làm còn 32. |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Medium | `family_push_service.dart:78-83,176` | Race ở nền: bản legacy do OS hiện, không qua `_missedShown`. Nếu legacy đến SAU bản cục bộ, OS thay bản full-screen bằng bản thường (channel `family_alerts`, importance thấp hơn); vẫn chỉ một thông báo nhưng mất full-screen. Backend gửi legacy trước nên giảm khả năng, không loại bỏ. Người dùng kiểm máy thật báo ổn nhưng không ghi thứ tự. | Ghi giới hạn vào tài liệu; kiểm tay thứ tự ngược khi mạng chậm. |
| Medium | `tests/unit/test_alert_dispatch.py:522-535,556-564` | Thiếu test chiều ngược (legacy lỗi, data-only vẫn gửi); test UNREGISTERED mock `_post` nên không đi qua logic 404 thật; chưa có ca chỉ một message báo UNREGISTERED. | Thêm `fail_legacy`; mock `client.post` trả 404 kèm body `UNREGISTERED`. |
| Medium | test mobile; AC7, AC8 | AC7 (công tắc `missed_dose_family_alerts`) và AC8 (tắt full-screen-intent) là mức `unit` nhưng không test nào kiểm. Thiếu test: `clear()` xóa `_missedShown`; thứ tự legacy-rồi-missed ở foreground; `showMissedFamilyInBackground` và nhánh `missed_dose` của `familyPushBackgroundHandler`. Cả hai ca đang `Pending` trong Excel. | Bổ sung test trước khi merge, hoặc chấp nhận có ghi nhận. |
| Medium | `family_push_service.dart:71-83` | Handler nền không kiểm đăng nhập (`main.dart` chỉ chặn foreground). Chấp nhận được vì token bị xóa khi đăng xuất và bản legacy của OS cũng hiện không kiểm. | Thêm một dòng ghi chú trong code. |
| Low | `fcm.py:114-120` | Legacy đã trả UNREGISTERED vẫn gửi tiếp message thứ hai tới token chết. | Chấp nhận. |
| Low | `fcm.py:12` và `alert.py:51` | Chuỗi `"missed_dose"` lặp hai nơi. | Test khẳng định hai hằng bằng nhau, hoặc export qua `api.py`. |
| Low | `fcm.py:49-58` | Data-only không có `tag`, `collapse_key`, `ttl`: máy offline sẽ nhận cả hai khi có mạng; client cũ nhận data-only không `type`. | Xác nhận handler cũ bỏ qua an toàn. |
| Low | `family_push_service.dart:108,165` | `_missedShown` chỉ tăng theo số liều bỏ lỡ trong phiên, xóa ở `clear()`; `.add(id)` xảy ra trước kiểm đăng nhập. Vô hại. | Không cần sửa. |
| Low | `notification_service.dart:29-42` | Isolate nền init plugin và tạo channel mỗi lần (idempotent); không đăng ký callback tap, tap vẫn do isolate chính xử lý. | Không cần sửa. |
| Low | `notification_service.dart:17` | Không có `publicVersion`, màn khóa dùng chuỗi mặc định của Android. Đạt AC9, đã có lời người dùng kiểm. | Không cần sửa. |
| Ghi chú | toàn bộ | `TC-FAMMISS-11` (AC2, AC9, AC10) ghi Pass chỉ theo lời người dùng, không log hay ảnh. Tích hợp chạy trên DB không sạch. | Chụp lại bằng chứng nếu cần; chạy lại sau `supabase db reset`. |

## 5. Mô tả PR

**backend** — `feat(adherence): send data-only high-priority push for missed doses` (nhánh `feat/adhoc-20261211-family-missed-popup`, dựng trên fix catalog #81)
- Task `adhoc-20261211-family-missed-popup`. Liều bỏ lỡ gửi hai message FCM mỗi token: bản legacy có khối `notification` (tag `family_alert_<id>`) trước, rồi bản data-only `{notification_id, type:"missed_dose"}` ưu tiên HIGH. Loại alert khác giữ một message.
- Test: 4 unit mới trong `test_alert_dispatch.py` (AC1); AC5, AC6 do test tích hợp hiện có (`caregiver_revocation_stops_alert_immediately`, `overlapping_scans_single_effect`).
- Rủi ro: thứ tự đến của hai message trên máy thật; 3 test hộp thư hỏng từ trước (fixture `client_as` thiếu override `notification_user`), không do PR này.

**frontend** — `feat(mobile): full-screen local notification for missed-dose family push`
- Thông báo cục bộ trên channel `family_alerts_high` (max, fullScreenIntent, private, tag `family_alert_<id>`, id 0, payload `family:<id>`), thay bản OS. Foreground và isolate nền; `main.dart` chặn khi chưa đăng nhập hoặc đang đăng xuất.
- Test: `flutter test` 2316 pass, 0 fail; `flutter analyze` sạch.
- Test lại bằng tay (AC2, AC8, AC9, AC10): Android thật, khóa máy, app đóng, làm bệnh nhân bỏ lỡ liều; thử cả khi tắt quyền full-screen-intent.

**docs** — `test(testcase-book): add family missed popup cases`: sheet `Family missed popup` (12 ca, 10 Pass, 2 Pending). Nhánh dựng chồng lên docs #82, phải merge sau #82.

**superproject** — artifact `work/adhoc-20261211-family-missed-popup/` và bump `backend`, `frontend`, `docs`.

Thứ tự merge: backend #81 (catalog) → backend PR này → frontend → docs #82 → docs PR này → superproject. Nếu squash-merge, trỏ lại submodule tới commit đã merge trước khi merge superproject.

## 6. Ghi chú cho quy trình

- Hook chặn subagent đọc `01`/`03` và `git diff`, nên review độc lập thiếu AC nguyên văn và diff thô; cân nhắc cho phép trong giai đoạn review.
- Hai task dùng chung working tree `backend` và `docs` (file Excel nhị phân), phải xếp nhánh chồng; nên dùng worktree riêng ngay từ đầu.
- AC mức `unit` (AC7, AC8) bị bỏ sót ở plan: bảng test của plan không liệt kê test nào cho chúng, nên đến giai đoạn test mới lộ.
- `04-impl-notes.md` chưa cập nhật số liệu sau khi bản sửa catalog làm hết cần plugin tạm.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn review; quyết định có bổ sung test AC7/AC8 (reopen implement) trước khi commit và mở PR theo mục 5.
- Cập nhật lần cuối: 2026-12-11, Claude Code
