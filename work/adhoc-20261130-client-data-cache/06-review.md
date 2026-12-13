---
task: adhoc-20261130-client-data-cache
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-11-30 22:08 +0700
content_hash: sha256:ded5846d8a0ab287
inputs:
  01-requirement.md: sha256:acdd69fd526e2482
  03-plan.md: sha256:20936e5ba09bf98d
  04-impl-notes.md: sha256:e997e9594e572398
  05-test-report.md: sha256:fbfa3363a668a3b9
---

# adhoc-20261130-client-data-cache · Review

## 1. Kết luận

**Đạt, kèm lưu ý.** Không có phát hiện Critical, High hay Medium còn mở. Còn 4 phát hiện Low (mục 4).

Vòng 2: vòng review đầu tìm 2 phát hiện Medium (M1, M2). Người dùng chọn sửa ngay: implement được mở lại (bước R1–R3 trong `04`), test chạy lại (`05` vòng 2). Review vòng 2 đọc lại diff của 2 file sửa và test mới; cả M1, M2 đã được xử lý, không thấy vấn đề mới.

Lưu ý về tính độc lập: review này do cùng agent (Claude Code) đã implement và test thực hiện, trong cùng một chuỗi phiên. Skill `wf-review` khuyên chạy trong phiên mới, tốt nhất trên tool khác. Người review PR theo Definition of Done nên xem lại các vùng ở mục 4.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| `frontend` | `git -C frontend diff main` (code implement chưa commit, trên nhánh `feat/adhoc-20261130-client-data-cache`), cộng các file mới chưa track ở `frontend/mobile` |
| `docs` | `git -C docs diff` (chỉ `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`, sheet mới "Giữ dữ liệu chuyển tab") |
| `backend`, `api_contract`, `tests` | Không đổi |

Đã đọc toàn bộ diff `lib/` và test trước khi đọc `04`, `05`.

Kết quả `scope.py --stage implement`: exit 0. Mọi file đổi đều `[OK]`, không có file `[NGOÀI]`. Chạy lại ở vòng 2: exit 0. Log: `evidence/review-scope.log`.

Vòng 2 đọc thêm: `git -C frontend diff` của `mobile/lib/features/profile/presentation/state/profile_controller.dart` và `mobile/lib/features/medication/presentation/screens/my_medications_screen.dart` (49 dòng thêm, 3 dòng xóa), cùng 3 test mới trong `profile_controller_test.dart` và `medication_stale_refresh_test.dart`.

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC1–AC13 đạt bằng code và test. AC11 vòng 1 chỉ đạt một phần (M2); vòng 2 thêm nhánh `didChangeAppLifecycleState` trong `my_medications_screen.dart` nên quay lại app khi đang ở tab Thuốc thì tải lại ngay. Test "returning to the app while on My Medications refreshes (AC11)" pass, và fail khi bỏ nhánh đó. |
| Phạm vi | `scope.py --stage implement` exit 0. Không có mục "Phát sinh" nào cần duyệt thêm. |
| Contract | `contract_change: no`. Client chỉ gọi endpoint có sẵn; không đổi field, mã trạng thái hay cách xử lý lỗi. |
| Bất biến kiến trúc | (1) Client không gọi Supabase; mọi lần tải lại vẫn qua Backend API, nên vẫn qua PEP và có `access_logs`. (2) Không cache quyết định phân quyền (bất biến 4). `CachedHealthSetupRepository` chỉ cache danh mục (`listCatalog`), không cache hồ sơ hay quyền (`cached_health_setup_repository.dart`). (3) Lỗi 401/403/consent xóa dữ liệu ngay: `home_schedule_controller.dart` `_failed(removesAccess)`, `adherence_history_controller.dart` `_dropData()`, `profile_controller.dart` `denied`. (4) Kết quả về muộn sau khi đổi patient hay rút quyền bị bỏ qua nhờ bộ đếm generation/request. (5) Múi giờ và luồng ghi liều không đổi. |
| Bảo mật | Dữ liệu sức khỏe chỉ nằm trong RAM. Grep SharedPreferences, `dart:io`, `File(`, SQLite, secure storage, `path_provider`, Hive, `writeAsString`: 0 kết quả (`evidence/test-storage-grep.log`). Danh mục bị xóa khi đổi tài khoản (`app.dart`, khối `switchedUser`); test đột biến bỏ `catalog.clear()` làm test fail. Không có secret, không log dữ liệu. |
| Xử lý lỗi | Lỗi mạng khi đang giữ dữ liệu thì bật `stale` và hiện `StaleDataNotice`; lỗi mất quyền thì xóa dữ liệu. Không nuốt lỗi. Vòng 2: `ProfileController.stale` chỉ đúng khi lần tải gần nhất lỗi (`_loadFailed`), nên lưu hồ sơ lỗi hiện lại `ProfileNotices` với thông báo thật. Lỗi mất quyền vẫn đi qua `denied`, không tính `stale`. |
| Hiệu năng | Giảm request: vào lại tab không còn hiện màn tải, chỉ tải lại nền; danh mục cache 24 giờ; Thuốc của tôi chỉ tải lại khi `stale`. Không thấy vòng lặp tải lại. `refreshIfStale` có guard `_isLoading`, nên resume và chuyển tab cùng lúc vẫn chỉ gọi API 1 lần. Nhánh resume mới chỉ chạy khi tab Thuốc đang hiện và dữ liệu đã bị đánh dấu cũ. Session hết hạn khi resume thì `app.dart` không `markStale()`, nên không có request thừa. |
| Chất lượng test | 118 test của task pass theo reporter JSON. Có cả đường lỗi: mất quyền, kết quả về muộn, lỗi mạng, đổi tài khoản, TTL. Test đổi tài khoản đã được kiểm bằng đột biến. Vòng 2 có 3 test mới, mỗi test đều fail khi bỏ phần sửa tương ứng (`04` R1, R2). |
| Dễ đọc và nhất quán | Theo pattern `ChangeNotifier` có sẵn. Không có `print` hay TODO. `dart format` định dạng lại vài dòng không liên quan (L1). |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp (vòng 2). `test-full-mobile.log`: 1993 pass, 2 skip, 15 fail; số fail bằng baseline (`implement-baseline-failures.txt`), số pass tăng đúng 3 test mới. `test-task-tests.jsonl`: 121/121 success. `testcase_xlsx.py validate`: OK, 40 test case (36 Pass, 4 Pending, 0 Fail); mỗi AC có test case; mỗi Pass truy được về log (`evidence/review-testcase-validate.log`). Ghi chú "scope test exit 1" ở 05 đã được giải thích và đối chiếu bằng `diff`. |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Medium (M1), **đã sửa ở vòng 2** | `frontend/mobile/lib/features/profile/presentation/state/profile_controller.dart:34` (cùng các chỗ gán `error` ở dòng 199 và 227); `frontend/mobile/lib/features/home/presentation/home_screen.dart:229-232` | `stale => error != null && !denied && profile != null` cũng đúng khi **ghi** hồ sơ thất bại (`_write` gán `error` lúc `profile` vẫn còn). Khi đó Home hiện "Chưa cập nhật được · kéo xuống để thử lại" thay cho `ProfileNotices` với thông báo lỗi thật. Có cách tránh: kéo xuống hoặc mở lại màn hồ sơ. | Dùng cờ `stale` riêng, chỉ bật trong nhánh lỗi của `load()`/`reload()` và xóa khi tải thành công. Thêm test "lưu hồ sơ lỗi không bật stale". |
| Medium (M2), **đã sửa ở vòng 2** | `frontend/mobile/lib/app/app.dart:496`; `frontend/mobile/lib/features/medication/presentation/screens/my_medications_screen.dart:32` | Quay lại app khi đang đứng ở tab Thuốc: `markStale()` được gọi nhưng `refreshIfStale()` chỉ chạy khi `active` chuyển từ false sang true. Tồn kho chỉ cập nhật khi người dùng rời tab rồi quay lại, hoặc kéo xuống. AC11 đạt một phần. | Khi resume, nếu tab Thuốc đang active thì gọi `refreshIfStale()` (ví dụ `MyMedicationsScreen` nghe lifecycle, hoặc `app.dart` gọi thẳng khi `_tab == AppTab.medications`). Thêm test resume khi đang ở tab Thuốc. |
| Low (L1) | `frontend/mobile/lib/app/app.dart` (khoảng dòng 17, 258); `frontend/mobile/lib/features/medication/presentation/state/medication_controller.dart` (khoảng dòng 149, 160, 173) | `dart format` định dạng lại vài dòng không thuộc thay đổi của task, làm diff dài hơn. | Giữ nguyên, hoặc tách thành commit format riêng khi commit. |
| Low (L2) | `frontend/mobile/lib/features/home/presentation/home_schedule_controller.dart:79` | Mở lại app sau nửa đêm: Home vẫn hiện lịch hôm qua tới khi lần tải lại trả về. Thời gian ngắn và tự hết. | Bỏ `day` khi ngày của `day` khác ngày hiện tại theo `Asia/Ho_Chi_Minh`. |
| Low (L3) | `frontend/mobile/lib/features/home/presentation/home_screen.dart` | Git báo cảnh báo chuyển CRLF/LF cho file này. | Kiểm tra `.gitattributes` hoặc chuẩn hóa line ending trước khi commit. |
| Low (L4) | Quy trình | Reviewer chính là agent đã implement và test, nên review không độc lập. | Người review PR đọc kỹ M1, M2 và các nhánh xóa dữ liệu khi mất quyền. |

## 5. Mô tả PR

Thứ tự merge theo `wf-git`: `frontend` (client) → `docs` → superproject (bump con trỏ). Không có PR cho `api_contract`, `backend` hay `tests`.

### PR 1: `frontend` (`feat/adhoc-20261130-client-data-cache` → `main`)

**Tiêu đề:** `feat(mobile): keep loaded data across tab switches`

- Task: `adhoc-20261130-client-data-cache`.
- Tóm tắt:
  - Home, Lịch nhắc và hồ sơ giữ dữ liệu đã tải khi chuyển tab và tải lại nền (stale-while-revalidate). Chỉ lần đầu mới hiện màn tải.
  - Lỗi mạng khi tải lại thì giữ dữ liệu và hiện `StaleDataNotice`. 401/403/consent thì xóa dữ liệu ngay.
  - `CachedHealthSetupRepository` cache danh mục thuốc trong RAM 24 giờ, không cache lỗi, và bị xóa khi đổi tài khoản.
  - Thuốc của tôi chỉ tải lại khi bị đánh dấu `stale`: sau khi xác nhận liều, hoặc khi quay lại app.
  - Không ghi dữ liệu sức khỏe ra đĩa.
- AC và test: xem `work/adhoc-20261130-client-data-cache/05-test-report.md` mục 2. 121 test của task pass. Toàn bộ `flutter test`: 1993 pass, 2 skip, 15 fail, cả 15 fail đều có từ trước (baseline).
- Test lại bằng tay trên Android thật:
  - TC-CACHE-34: chuyển qua lại 4 tab, không thấy nháy màn tải.
  - TC-CACHE-35: tắt mạng rồi quay lại Lịch nhắc thì thấy thông báo nhẹ; bật mạng, kéo xuống thì thông báo hết.
  - TC-CACHE-36: xác nhận liều từ màn nhắc toàn màn hình, rồi thấy tồn kho giảm ở Thuốc của tôi.
  - TC-CACHE-37: đăng xuất rồi đăng nhập tài khoản khác, không lúc nào thấy dữ liệu của tài khoản cũ.
- Rủi ro đã biết, không chặn merge: chỉ còn phát hiện Low (`06-review.md` mục 4). Hai phát hiện Medium của vòng review đầu đã được sửa và có test.
- Liên kết: PR `docs` (test case), PR superproject (bump).

### PR 2: `docs` (`feat/adhoc-20261130-client-data-cache` → `main`)

**Tiêu đề:** `docs(testing): add client data cache test cases`

- Task: `adhoc-20261130-client-data-cache`.
- Tóm tắt: thêm sheet "Giữ dữ liệu chuyển tab" (mã CACHE) vào `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`. Có 40 test case: 36 Pass, 4 Pending (chạy tay trên máy thật). Sheet `Report` được dựng lại.
- Sau khi chạy 4 test case Pending, cập nhật trạng thái trong file này.
- Liên kết: PR `frontend`, PR superproject.

### PR 3: superproject (`feat/adhoc-20261130-client-data-cache` → `main`)

**Tiêu đề:** `chore: bump frontend and docs for client data cache`

- Task: `adhoc-20261130-client-data-cache`.
- Nội dung:
  - Bump con trỏ `frontend` và `docs` tới commit đã push.
  - Thêm artifact `work/adhoc-20261130-client-data-cache/` (01, 03–06, test case, evidence).
- Merge sau cùng. Nếu PR submodule được squash hoặc rebase merge, cập nhật con trỏ tới commit đã merge trên `main` trước khi merge PR này.
- Liên kết: PR `frontend`, PR `docs`.

## 6. Ghi chú cho quy trình

- `scope.py --stage test` tính mọi thay đổi trên nhánh, kể cả code implement chưa commit. Vì vậy nó báo `[NGOÀI]` cho file implement đã hợp lệ. Nên so với commit cuối của implement, hoặc bỏ qua các file đã `[OK]` ở stage implement.
- `flutter test -r expanded` không in tên từng test khi chạy song song, nên không truy được kết quả theo tên. Skill `wf-test` và `wf-testcase` nên gợi ý dùng `--reporter json` cho test của task.
- Sửa phát hiện Medium sau review cần reopen implement rồi reopen test, nên người dùng phải chạy 2 lệnh reopen và 3 lệnh duyệt lại. Chuỗi này đúng quy trình nhưng dài; có thể ghi sẵn trong `wf-review` các bước khi người dùng chọn "sửa ngay".
- Sửa `04` sau khi đã duyệt làm approval hết hiệu lực. Agent đã mắc lỗi này một lần trong task, phải nhờ người dùng duyệt lại.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm:
  - Người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261130-client-data-cache review`.
  - Chạy 4 test case Pending trên máy thật.
  - Khi người dùng yêu cầu: commit và push `frontend`, `docs`, rồi bump con trỏ và đưa `work/` lên superproject, mở PR theo mục 5.
  - Hiện chưa commit gì.
- Cập nhật lần cuối: 2026-11-30, Claude Code
