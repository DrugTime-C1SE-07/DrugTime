---
task: adhoc-20261130-client-data-cache
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-11-30 22:06 +0700
content_hash: sha256:fbfa3363a668a3b9
inputs:
  01-requirement.md: sha256:acdd69fd526e2482
  03-plan.md: sha256:20936e5ba09bf98d
  04-impl-notes.md: sha256:e997e9594e572398
---

# adhoc-20261130-client-data-cache · Test tích hợp

## 1. Môi trường

- Task chỉ sửa `frontend/mobile`; `contract_change: no`; không đổi backend, schema hay API. Plan (03 §5 "Tích hợp") ghi không có test tích hợp backend: mọi AC ở mức `unit` hoặc `manual`.
- Không chạy được bộ test tích hợp backend trên máy này: `docker` và `supabase` đều báo `command not found`. Vì backend không bị sửa, kết quả bộ đó không phụ thuộc task này. Chưa chạy, không khẳng định pass.
- Kiểm thử ở giai đoạn này: chạy lại toàn bộ `flutter test` của mobile, và chạy riêng 10 file test của task bằng reporter JSON để có kết quả theo tên từng test.
- Vòng 2 (sau review): implement được mở lại để sửa phát hiện M1, M2 của `06-review.md` (bước R1–R3 trong `04`). Giai đoạn test chạy lại toàn bộ; mọi số liệu và log dưới đây là của vòng 2.
- Nhánh: `frontend` `feat/adhoc-20261130-client-data-cache` (code implement chưa commit); `docs` `feat/adhoc-20261130-client-data-cache` (tạo từ `origin/main` `57dd50b`, chứa file test case tổng).

## 2. Kết quả theo tiêu chí chấp nhận

Nguồn: `evidence/test-task-tests.jsonl` (121/121 test success) và `evidence/test-full-mobile.log`.

| AC | Test | Kết quả |
|---|---|---|
| AC1 | `home_screen_test` "returning to Home keeps name, no skeleton, refetches once (AC1)"; `profile_controller_test` "reload keeps profile while loading (AC1)" | pass |
| AC2 | `adherence_history_screen_test` "tab return keeps dose list while refetching (AC2)", "pull to refresh replaces data without load state (AC2)"; `adherence_history_app_lifecycle_test` "leaving tab keeps history in memory"; `adherence_history_controller_test` "refresh keeps history and does not set loading (AC2)" | pass |
| AC3 | `home_schedule_controller_test` "reload keeps today until the result arrives (AC3)", "confirm allowed during background refresh" | pass |
| AC4 | `home_screen_test` "first visit shows skeleton (AC4)"; `adherence_history_screen_test` "first visit shows load state (AC4)"; `adherence_history_controller_test` "refresh without data behaves like load (AC4)" | pass |
| AC5 | `home_schedule_controller_test` "… on reload clears today (AC5)" ×3, "revoking access drops cached day and late result (AC5)"; `adherence_history_controller_test` "refresh … forbidden clears history (AC5)" ×2, "refresh result after revoke is ignored (AC5)"; `adherence_history_screen_test` "forbidden refresh clears history (AC5)"; `profile_controller_test` "forbidden reload clears profile and is not stale (AC5)" | pass |
| AC6 | `home_schedule_controller_test` "switching patient drops cached day and late result (AC6)"; `adherence_history_controller_test` "refresh result after patient switch is ignored (AC6)" | pass |
| AC7 | `client_cache_account_switch_test` "switching account shows none of the previous account data"; `cached_health_setup_repository_test` "clear forces the next read to hit the server (AC7)"; `adherence_history_app_lifecycle_test` các ca `logout`/`401`/`consent` có sẵn | pass |
| AC8 | Grep diff và file mới (SharedPreferences, `dart:io`, `File(`, SQLite, secure storage, `path_provider`, Hive, `writeAsString`): 0 kết quả (`evidence/test-storage-grep.log`); `cached_health_setup_repository_test` "profile reads are never cached" | pass |
| AC9 | `cached_health_setup_repository_test` "two reads within 24h make one request (AC9)", "a read after 24h calls the server again (AC9)", "a failed read is not cached (AC9)" | pass |
| AC10 | `medication_stale_refresh_test` "entering My Medications without a change makes no request", "confirming a Home dose refreshes stock on My Medications (AC10)"; `medication_controller_test` 4 test `refreshIfStale` | pass |
| AC11 | `medication_stale_refresh_test` "returning to the app refreshes stock on next visit (AC11)", "returning to the app while on My Medications refreshes (AC11)" (review M2); `adherence_history_screen_test` "pull to refresh replaces data without load state (AC2)" | pass |
| AC12 | `home_screen_test` "failed refresh keeps name and shows stale notice (AC12)"; `adherence_history_screen_test` "failed background refresh shows stale notice (AC12)"; 3 test controller "network failure … marks stale (AC12)"; `profile_controller_test` "failed save keeps real error and is not stale", "failed save after a stale reload clears stale" (review M1) | pass |
| AC13 | `flutter test -r expanded` toàn bộ mobile: 1993 pass, 2 skip, 15 fail; 15 test fail trùng tên baseline (`evidence/implement-baseline-failures.txt`), không có tên mới | pass |

## 3. Kịch bản chất lượng đã phủ

Task chạm vùng "Dữ liệu sức khỏe" và "Phân quyền người thân" ở phía app (giữ dữ liệu trong RAM). PEP, `access_logs` và 403 do backend đảm bảo, không bị sửa.

| Kịch bản | Test | Kết quả |
|---|---|---|
| Rút consent / hủy liên kết, request ngay sau đó → app không còn hiện dữ liệu | `adherence_history_controller_test` "refresh result after revoke is ignored (AC5)"; `home_schedule_controller_test` "revoking access drops cached day and late result (AC5)"; lifecycle ca `consent` | pass |
| Truy cập bị từ chối (403) khi đang giữ dữ liệu → xóa ngay, không hiện dữ liệu cũ | các test AC5 ở mục 2 | pass |
| Đổi patient / đổi tài khoản không lộ dữ liệu cũ | test AC6, AC7 ở mục 2 | pass |
| Phía server (403 + dòng `denied` trong `access_logs`) | Không đổi; test tích hợp backend có sẵn, không chạy được trên máy này (mục 1) | chưa chạy |

Kịch bản idempotent `client_uuid` và chạy đua Worker không áp dụng: task không đổi luồng ghi liều.

## 4. Toàn bộ bộ test

- Lệnh: `cd frontend/mobile && flutter test -r expanded` (khoảng 5 phút 30 giây)
- Kết quả: 1993 pass, 2 skip, 15 fail; 15 fail đều có trong baseline trước khi sửa, không có fail mới. So với vòng 1 (1990 pass), tăng đúng 3 test mới của vòng sửa.
- Log: `evidence/test-full-mobile.log`
- Test của task theo tên: `flutter test --reporter json <10 file>` → 121 success, 0 fail (`evidence/test-task-tests.jsonl`).
- Bộ test tích hợp backend: không chạy (thiếu Docker/Supabase; backend không bị sửa).
- `scope.py --stage test`: exit 1. `Test_Cases.xlsx` là `[OK]`. 23 file `[NGOÀI]` trùng khớp đúng 23 file đã `[OK]` ở `scope.py --stage implement` (đã so bằng `diff`). Script tính mọi thay đổi trên nhánh task, kể cả code implement chưa commit. Giai đoạn test không sửa file nào trong `frontend`. Log: `evidence/test-scope.log`.

## 5. Bộ test case Excel

- Spec: `testcases.json` (sinh bằng `scratch/build_spec.py`; trạng thái test tự động lấy từ `evidence/test-task-tests.jsonl`) · File task: `testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (sheet mới "Giữ dữ liệu chuyển tab")
- `validate`, `build`, `merge`: cả ba exit 0, không có cảnh báo. Log: `evidence/testcase-xlsx.log`

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Giữ dữ liệu khi chuyển tab (CACHE) | 40 | 36 | 0 | 4 |

- Vòng 2 thêm TC-CACHE-38, 39 (review M1: lưu hồ sơ lỗi không bật `stale`) và TC-CACHE-40 (review M2: mở lại app khi đang ở tab Thuốc thì tải lại ngay), cả ba Pass. Không đánh lại số test case cũ.
- Test case `Pending` cần người chạy trên máy Android thật:
  - TC-CACHE-34: chuyển qua lại 4 tab không thấy nháy màn tải.
  - TC-CACHE-35: mất mạng khi quay lại Lịch nhắc thấy thông báo nhẹ, kéo xuống khi có mạng thì hết.
  - TC-CACHE-36: xác nhận liều từ màn nhắc toàn màn hình rồi thấy tồn kho giảm ở Thuốc của tôi.
  - TC-CACHE-37: đăng xuất rồi đăng nhập tài khoản khác, không lúc nào thấy dữ liệu tài khoản cũ.
- Bug đã ghi vào Bug Report: không có.

## 5b. Lỗi sản phẩm tìm thấy

Không có.

## 6. Test không ổn định hoặc bị skip

- Không có test của task bị skip hay chạy không ổn định. 2 test skip trong toàn bộ suite là skip có sẵn trên `origin/main`.
- Reporter `expanded` của `flutter test` không in tên từng test khi chạy song song. Vì vậy kết quả theo tên lấy từ lần chạy riêng bằng reporter JSON, không lấy từ log expanded.

## 7. Phát sinh

- Bộ test tích hợp backend chưa chạy vì máy thiếu Docker/Supabase. Nếu người duyệt cần, chạy trên máy có môi trường: `cd backend && supabase start && supabase db reset && pytest tests/integration`.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261130-client-data-cache test`, chạy 4 test case Pending trên máy thật và cập nhật file tổng, rồi review lại (`wf-review`, cập nhật `06-review.md`). Chưa commit: `frontend` (code implement), `docs` (`Test_Cases.xlsx`), `work/` (artifact).
- Cập nhật lần cuối: 2026-11-30, Claude Code
