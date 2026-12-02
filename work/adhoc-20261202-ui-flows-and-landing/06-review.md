---
task: adhoc-20261202-ui-flows-and-landing
stage: review
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-02 22:12 +0700
content_hash: sha256:dcc42aedaecf9229
inputs:
  01-requirement.md: sha256:88555f44db54b741
  03-plan.md: sha256:fda987f478454798
  04-impl-notes.md: sha256:1e34d2ca27adcfa6
  05-test-report.md: sha256:807f0197b2020bb4
---

# adhoc-20261202-ui-flows-and-landing · Review

## 1. Kết luận

Đạt, kèm lưu ý (không có phát hiện Critical hoặc High; có 1 lưu ý mức Medium ở biên nửa đêm và 2 lưu ý mức Low).

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| `frontend` | `git -C frontend diff -w origin/main` (22 file sửa) + đọc trực tiếp toàn bộ 12 file mới |
| `docs` | `python .agents/scripts/testcase_xlsx.py validate adhoc-20261202-ui-flows-and-landing` (cập nhật `Test_Cases.xlsx` từ spec `testcases.json`) |

Kết quả `scope.py --stage implement`: toàn bộ 34 file code/test trong `frontend/` và `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` đạt `[OK]`; 6 mục `[NGOÀI]` là 3 file bẩn có sẵn ngoài task trong workspace (`Team1_DTU.zip`, `docs/Team1_DTU/01_Proposal_&_Planning/Product-and-Sprint-backlog-DrugTime.xlsx`, `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx`) và 3 file `.pyc` sinh tự động khi chạy `pytest` trong `tests/__pycache__/` (`evidence/review-scope.log`).

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | Đạt — AC1–AC10 được cài đặt đầy đủ qua T2 (`EmailChangeScreen` / `RemoteEmailChangeRepository` / `PersonalProfileScreen`), T3 (`SharedPreferencesInteractionHistoryStore` / `InteractionHistoryController` / `InteractionHistoryScreen`), T4 (`my_medications_screen.dart:103-107`, `dose_detail_screen.dart`, `adherence_history_screen.dart`), T9 (`frontend/landing`). |
| Phạm vi | Đạt — 34/34 file trong `frontend/` khớp bảng `03-plan.md` §3; `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` hợp lệ theo `wf-testcase`. |
| Contract | Đạt — `contract_change: no`; `RemoteEmailChangeRepository` (`remote_email_change_repository.dart:28-112`) khớp `email_change_http.py` về path (`/me/email-change/otp`, `/verify-current`, `/confirm`), HTTP status (`201`, `200`, `204`) và mã lỗi (`401/403/409/422/429/503`). |
| Bất biến kiến trúc | Đạt — Bất biến #1 (không gọi Supabase trực tiếp từ client), #5 (xác nhận liều trên S09d đi qua `HomeScheduleController.confirm` / `DoseOutbox`), #6 (tách riêng 3 trạng thái tương tác theo QD-37, không gộp `insufficientData` vào `An toàn`, giữ `nfr03Disclaimer`), #7 (hiển thị giờ qua `HistoryFormat.vietnam` / `HistoryFormat.time`). |
| Bảo mật | Đạt — Không có key/secret/token trong code hay log; `EmailChangeFailure.toString()` không đính kèm OTP hay email (`email_change.dart:58`); lịch sử S06e tách riêng theo `patientId` (`interaction_history_store.dart:47`) và dọn trạng thái RAM khi đổi/đăng xuất tài khoản (`app.dart:1047`). |
| Xử lý lỗi | Đạt — `RemoteEmailChangeRepository` map đầy đủ mã lỗi hợp đồng không lộ raw body; `DoseDetailScreen` giữ nút khi `onConfirm` thất bại/ném ngoại lệ và đặt CTA ở `bottomNavigationBar` để SnackBar không che nút; `InteractionHistoryController` chống stale response theo `_generation`. |
| Hiệu năng | Đạt — Không có truy vấn thừa hay đọc/ghi nặng; `SharedPreferencesInteractionHistoryStore` giới hạn 50 bản ghi mỗi bệnh nhân. |
| Chất lượng test | Đạt — Phủ cả nhánh lỗi, trường hợp biên/empty state, lọc 3 trạng thái QD-37, `canConfirm == true/false`, không có test của task bị skip hay nới lỏng khẳng định. |
| Dễ đọc và nhất quán | Đạt — Theo đúng pattern `Controller` + `InheritedNotifier` (`Scope`) + `Repository` của dự án; đã xóa sạch `_sampleHistory()` và `_showNotBuilt()`. |
| Đối chiếu 04/05 với log trong `evidence/` | Đạt — `04-impl-notes.md` (`2066 pass / 0 fail / 2 pre-existing skip`, landing `5 files / 25 tests`) và `05-test-report.md` (`flutter analyze` 0 issues, 4 feature suite mobile `599 pass / 0 fail / 1 pre-existing skip`, landing `5 files / 25 tests`, `tests/` `1 + 17 pass`, `testcase_xlsx.py validate` 25 TC: `20 Pass / 0 Fail / 5 Pending`) khớp hoàn toàn với log trong `evidence/`. |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Medium | `frontend/mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart:213, 257-281` & `home_schedule_controller.dart:122-129` | `_confirmDoseFromDetail` tìm liều mục tiêu trong `home.day?.doses`, trong khi `HomeScheduleController.load()` chỉ nạp lịch của ngày hôm nay (`today`). Nếu người dùng mở liều cuối ngày hôm qua (vd. 23:30 VN) trong khoảng 00:00–01:30 VN hôm nay, `HomeScheduleController.canConfirm` trả `true` nhưng bấm xác nhận sẽ gặp `target == null` và báo lỗi thử lại. | Giữ để xử lý sau hoặc ở PR tiếp theo bổ sung nhánh fallback xác nhận liều qua đêm trực tiếp qua `DoseOutbox` khi `target == null` nhưng `HomeScheduleController.canConfirm` hợp lệ. |
| Low | `frontend/mobile/lib/features/interaction_check/presentation/state/interaction_history_controller.dart:95` | ID bản ghi dùng `'check-${now.microsecondsSinceEpoch}'`; nếu ghi 2 lần trong cùng microsecond (hoặc dùng `clock` cố định trong test) có thể trùng `id`. | Thêm bộ đếm tăng dần vào hậu tố `id`, ví dụ `'check-${now.microsecondsSinceEpoch}-${_seq++}'`. |
| Low | `frontend/mobile/lib/features/profile/presentation/screens/personal_profile_screen.dart:116-120` | Sau khi đổi email OTP thành công, `_onEmailChanged` gọi `await c.load()`; nếu lần tải lại này gặp lỗi mạng thoáng qua, `_email.text` trong form đã cập nhật nhưng `ProfileController.profile?.email` giữ giá trị cũ tới lần tải sau. | Giữ nguyên (trung thực theo dữ liệu server); có thể hiện thêm thông báo nhắc kéo làm mới nếu `c.error != null`. |

## 5. Mô tả PR

**Thứ tự merge (theo `wf-git`):**
1. Merge PR submodule `frontend` (`feat/adhoc-20261202-ui-flows-and-landing` → `main`) và PR submodule `docs` (`feat/adhoc-20261202-ui-flows-and-landing` → `main`).
2. Cập nhật con trỏ `frontend` và `docs` trên superproject tới commit đã merge trên `main` của từng submodule (nếu dùng squash/rebase merge), rồi merge PR superproject (`feat/adhoc-20261202-ui-flows-and-landing` → `main`).

### PR 1 · Submodule `frontend` (`feat/adhoc-20261202-ui-flows-and-landing` → `main`)

- **Task**: `adhoc-20261202-ui-flows-and-landing`
- **Tóm tắt**:
  - **T2 (Đổi Email qua OTP)**: Thêm `EmailChangeRepository` / `RemoteEmailChangeRepository`, `EmailChangeController` / `EmailChangeScope`, `EmailChangeScreen` (3 bước: nhập email mới → OTP email hiện tại → OTP email mới) nối từ `PersonalProfileScreen` (ô Email chỉ đọc + nút `"Đổi email"`).
  - **T3 (S06e Lịch sử kiểm tra tương tác)**: Thay `_sampleHistory()` và snackbar giả bằng `SharedPreferencesInteractionHistoryStore` tách theo `patientId`, `InteractionHistoryController` / `InteractionHistoryScope`, hỗ trợ trạng thái rỗng `S06e-empty`, đủ 3 trạng thái QD-37 (`found`, `noneFound`, `insufficientData`), lưu `userActions`, tự động ghi khi `MedicationController.checkInteractions` chạy và nút `"Kiểm tra lại ngay"`.
  - **T4 (S06a & S09d)**: Nối `"Tra cứu danh mục thuốc"` (`my_medications_screen.dart`) sang `showDrugCatalogSheet` → `showDrugInfoSheet`; cập nhật `DoseDetailScreen` và `AdherenceHistoryScreen` hiển thị dữ liệu thuốc/lịch/ghi chú/lịch sử gần đây thật và xác nhận liều thật qua `HomeScheduleController` / `DoseOutbox` trong cửa sổ `[-30p, +120p]`.
  - **T9 (Landing)**: Gỡ URL Free Fire và email cá nhân khỏi `metadata.ts`, trỏ tải ứng dụng về `/download` (`"Sắp ra mắt"`), email `drugtime@gmail.com`, và bổ sung đầy đủ `/privacy-policy` (có `#dong-y`) và `/terms` đồng bộ `legal_texts.dart`.
- **AC & kiểm chứng**:
  - `AC1`–`AC8`, `AC10`: `flutter analyze` (`0` issues), `flutter test` toàn bộ suite (`2066 pass / 0 fail / 2 pre-existing skip`), 4 feature suite trong giai đoạn test (`599 pass / 0 fail / 1 pre-existing skip`).
  - `AC9`–`AC10`: `npm run lint`, `npm run typecheck`, `npm test` (`5 files / 25 tests pass` gồm `content.test.ts`).
- **Kiểm thử thủ công cần chạy (5 case `Pending` trong `Test_Cases.xlsx`)**:
  - `TC-EMAILOTP-08` (tài khoản SĐT chưa có email), `TC-EMAILOTP-09` (đổi email OTP với Backend & email thật), `TC-DDIHIST-06` (thêm/sửa thuốc ghi lịch sử S06e thật), `TC-DOSEDETAIL-06` (xác nhận liều S09d qua `DoseOutbox` & kiểm tra người thân chỉ xem), `TC-LANDLEGAL-04` (duyệt trình duyệt `/download`, `/privacy-policy#dong-y`, `/terms`).
- **Rủi ro & lưu ý**: Lưu ý biên nửa đêm ở `_confirmDoseFromDetail` (liều 23:xx hôm qua trong cửa sổ +120p sau 00:00 hôm nay).
- **Liên kết PR**: liên kết tới PR `docs` và PR `superproject`.

### PR 2 · Submodule `docs` (`feat/adhoc-20261202-ui-flows-and-landing` → `main`)

- **Task**: `adhoc-20261202-ui-flows-and-landing`
- **Tóm tắt**: Cập nhật `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` thêm 4 sheet (`EMAILOTP`, `DDIHIST`, `DOSEDETAIL`, `LANDLEGAL` — 25 test cases: 20 Pass, 0 Fail, 5 Pending) và dựng lại sheet `Report`.
- **Lưu ý khi commit**: Chỉ stage `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`; không stage 2 file bẩn có sẵn ngoài task (`Product-and-Sprint-backlog-DrugTime.xlsx`, `DrugTime_Architecture.docx`).
- **Liên kết PR**: liên kết tới PR `frontend` và PR `superproject`.

### PR 3 · Superproject (`feat/adhoc-20261202-ui-flows-and-landing` → `main`)

- **Task**: `adhoc-20261202-ui-flows-and-landing`
- **Tóm tắt**: Cập nhật con trỏ submodule `frontend` và `docs` tới các commit đã merge trên `main`; lưu toàn bộ artifact quy trình và evidence log tại `work/adhoc-20261202-ui-flows-and-landing/`.
- **Liên kết PR**: liên kết tới PR `frontend` và PR `docs`.

## 6. Ghi chú cho quy trình

- Khi task chỉ sửa `frontend` (`contract_change: no`, không có AC `integration`) và đã thực hiện toàn bộ code trên nhánh `implement` chưa merge vào `main`, `scope.py --stage test` mặc định đánh dấu toàn bộ file `frontend/` là `[NGOÀI]` vì chỉ cho phép vùng `integration-test` và `testcase-book`. Đây là hành vi dự kiến của `scope.py` khi gộp nhiều giai đoạn trên cùng một nhánh task.

## Bước tiếp theo

- Đang chờ: người duyệt kiểm tra `06-review.md` và duyệt giai đoạn `review`.
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261202-ui-flows-and-landing review`, sau đó thực hiện commit, push và mở PR theo thứ tự trong mục 5 (tuân thủ `wf-git`).
- Cập nhật lần cuối: 2026-12-02 22:13, Antigravity
