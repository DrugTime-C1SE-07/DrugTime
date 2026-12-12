---
task: 3.23-adherence-early-confirmation
stage: review
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-12 16:55 +0700
content_hash: sha256:d68d25374ae24342
inputs:
  01-requirement.md: sha256:b7b9a8564bf3de2c
  02-contract.md: sha256:ac72dbb05b4501d9
  03-plan.md: sha256:c1ab54f82f278e91
  04-impl-notes.md: sha256:d8d32dc65162b73a
  05-test-report.md: sha256:494c0e7b4035b398
---

# 3.23-adherence-early-confirmation · Review

## 1. Kết luận

**Đạt, kèm lưu ý**

Không có phát hiện mức **Critical** hoặc **High**. Toàn bộ AC1–AC7, hợp đồng API, bất biến kiến trúc dữ liệu sức khỏe (PEP, rút quyền tức thì, audit fail-closed, múi giờ `Asia/Ho_Chi_Minh`, chỉ đọc) và bộ test case Excel (`21/21 Pass`) đều được chứng minh bằng diff và log thực tế. Có 1 lưu ý mức **Medium** về vệ sinh working tree trước khi commit `frontend` và 3 lưu ý mức **Low** về line ending (`CRLF`), nhánh `frontend` chậm hơn `main` và nhánh superproject.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| `api_contract` | `git -C api_contract diff main` (`openapi.json`, nhánh `fix/3.23-adherence-early-confirmation` tại `2f096d4`, `behind_main=0`) |
| `backend` | `git -C backend diff -w main` (`sql_adherence.py`, `history.py`, `tests/unit/test_adherence_history.py`, `tests/unit/test_get_adherence_history.py`, `tests/integration/test_adherence_history_api.py`, `tests/integration/test_adherence_history_access.py`; nhánh `fix/3.23-adherence-early-confirmation` tại `8ff6a0d`, `behind_main=0`) |
| `frontend` | `git -C frontend diff -w HEAD -- mobile/lib/features/adherence_history/ mobile/test/features/adherence_history/` (`adherence_history_api_mapper.dart`, `adherence_month_screen.dart`, `adherence_history_api_mapper_test.dart`, `adherence_month_screen_test.dart`; nhánh `fix/3.23-adherence-early-confirmation` tại `166118b`, `behind_main=19`, không có commit nào trên `main` chạm 4 file của task) |
| `docs` | `git -C docs diff --stat main` (`Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`; nhánh `fix/3.23-adherence-early-confirmation` tại `2371ff7`, `behind_main=0`) |

Kết quả `python .agents/scripts/scope.py 3.23-adherence-early-confirmation --stage implement` (`evidence/review-scope.log`):
- **10 file `[OK]`**: `api_contract/openapi.json`, 4 file `backend` (`sql_adherence.py`, `history.py`, `test_adherence_history.py`, `test_get_adherence_history.py`), 4 file `frontend` (`adherence_history_api_mapper.dart`, `adherence_month_screen.dart`, `adherence_history_api_mapper_test.dart`, `adherence_month_screen_test.dart`), và `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`.
- **12 file `[NGOÀI]`**:
  - 2 file test tích hợp `backend` thuộc phạm vi đã duyệt của giai đoạn `test` (`test_adherence_history_api.py`, `test_adherence_history_access.py`).
  - 7 file có sẵn trong working tree từ trước khi tạo task (`Team1_DTU.zip`, 3 file `frontend/mobile/android/`, 3 file `tests/**/__pycache__/*.pyc`, đã ghi nhận ở `01`–`05`).
  - 3 file `frontend/mobile/.../auth/otp_*` mới xuất hiện trong working tree ngoài phạm vi task (xem mục 4, phát hiện M1).

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | Đạt đầy đủ AC1–AC7: `sql_adherence.py:80-83` và `history.py:172-176` trả ngay liều xác nhận sớm hợp lệ trong khoảng `from..to` ở cả `date`/`medication` (AC1, AC5), vẫn loại liều tương lai chưa xác nhận (`generated` giữ `occ.scheduled_at <= :as_of` ở `sql_adherence.py:74`, AC2) và `bo_lo` tương lai bất thường (`dl.status IN ('da_uong', 'uong_tre') AND dl.taken_at IS NOT NULL`, AC3); giữ nguyên kiểm biên 30p/idempotency/chỉ đọc (AC4) và PEP/audit (AC6); mobile `adherence_history_api_mapper.dart:121-127` và `adherence_month_screen.dart:208-211` xử lý đúng liều xác nhận sớm và không đếm vào `remaining` (AC7). Đã kiểm tra thêm `schedule_occurrences.dart:41` (`putIfAbsent` không tạo trùng liều đã xác nhận sớm) và `adherence_api_mapper.dart` (màn hình người thân không chặn `scheduledAt > asOf`). |
| Phạm vi | 12/12 file sửa của task khớp đúng bảng phạm vi ở `03-plan.md` và vai trò `testcase-book`; tuy nhiên working tree còn file ngoài phạm vi (đặc biệt 3 file `frontend/.../auth/otp_*`) cần loại trừ khi commit (xem M1). |
| Contract | Khớp hoàn toàn: `api_contract/openapi.json` (`paths./adherence.get`, dòng 6659 & 6834–6881) cập nhật rõ quy tắc chọn liều xác nhận sớm và ví dụ `family_early_confirmed`; 27/27 test `test_contract_adherence.py` và 72/72 `assert_contract` trong integration test đều pass. |
| Bất biến kiến trúc | Không vi phạm bất biến CD1–CD8 nào. Checklist `wf-health-endpoint` đạt đủ: `history_http.py:38-70` đi qua PEP (`authorize_history` trước `reader.read`), đối chiếu `patient_id`, không cache quyền (`Cache-Control: no-store`), `access_logs` fail-closed & `denied` ở transaction riêng, response tối thiểu, mã lỗi 403/422 khớp contract, route giữ `x-health-scope: lich_su_tuan_thu`, `x-health-audit-self: True`, `tests/architecture` pass, đủ bộ test cross-patient & revocation. Múi giờ `Asia/Ho_Chi_Minh` giữ nguyên; `GET /adherence` hoàn toàn chỉ đọc. |
| Bảo mật | Không có secret/token trong code hay log; SQL dùng bind parameter (`:patient_id`, `:as_of`, `:start_at`, `:end_at`), không ghép chuỗi; không lộ dữ liệu sức khỏe ở các phản hồi 401/403/422/500. |
| Xử lý lỗi | Không nuốt lỗi; `dose_view` (`history.py:72-73`) fail-fast (`ValueError("confirmed_dose_missing_timestamp")`) nếu liều `TAKEN`/`LATE` thiếu `taken_at`; mobile mapper tiếp tục ném `FormatException` cho mọi liều `scheduledAt > asOf` chưa xác nhận (`cho_xac_nhan`, `bo_lo`, `chua_xac_minh`). |
| Hiệu năng | Không phát sinh truy vấn mới hay N+1 (giữ nguyên 1 câu `SELECT` của `_HISTORY` + 1 câu đọc checkpoint); CTE `recorded` vẫn lọc theo `patient_schedules` và `[start_at, end_at)` nên tận dụng được index hiện có của `dose_logs`. |
| Chất lượng test | Đủ bằng chứng đỏ trước / xanh sau (`implement-P1.log` 4 fail → `implement-P2.log` 49 pass; `implement-P4.log` 2 fail → `implement-P5.log` 12 pass). 72/72 test tích hợp `adherence_history` pass trên Postgres thật, có đủ đường thành công, đường lỗi (`taken_at_too_early`, `422`), biên 30p/1µs, xuyên nửa đêm, idempotency, read-only và thu hồi quyền PEP. Bộ test case Excel (`ADHEARLY`: 21/21 Pass, 0 Fail, 0 Pending) hợp lệ qua `testcase_xlsx.py validate`. |
| Dễ đọc và nhất quán | Code ngắn gọn, bám đúng pattern hexagonal ở `backend` và mapper/widget ở `frontend`; không code chết, không `print` debug, không `TODO`. Còn lỗi nhỏ về line ending `CRLF` ở 6 file so với `LF` trên `main` (xem L1). |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp 100% giữa số liệu báo cáo ở `04-impl-notes.md`, `05-test-report.md` và toàn bộ 21 file log trong `evidence/` (`contract-validate.log`: 27 pass; `implement-final-backend.log`: 146 pass; `implement-final-frontend.log`: 172 pass, 1 skip; `test-adherence-integration.log`: 72 pass + ruff pass; `test-integration.log`: 1757 pass / 32 fail / 6 error / 3 skip / 1 xpass — toàn bộ fail/error/skip ngoài phạm vi; `test-frontend-ac7.log`: 12 pass; `testcase-xlsx.log` & `review-testcase-validate.log`: 21 Pass / 0 Fail / 0 Pending; `testcase-TC-ADHEARLY-20.log` & `21.log`: xác nhận chạy tay Pass). |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Medium | `frontend/mobile/lib/features/auth/presentation/screens/otp_verification_screen.dart`, `otp_header.dart`, `mobile/test/features/auth/otp_screen_test.dart` (và 4 file có sẵn ngoài phạm vi: `Team1_DTU.zip`, `frontend/mobile/android/*`) | Working tree hiện chứa các thay đổi ngoài phạm vi task `3.23` (3 file `auth/otp_*` xuất hiện trong lúc chạy giai đoạn `test`). Nếu chạy `git add -A` khi commit `frontend`, PR của task 3.23 sẽ lẫn code OTP không liên quan. | Chỉ `git add` đích danh 4 file thuộc phạm vi task trong `frontend` (và kiểm tra/di chuyển 3 file `auth/otp_*` sang nhánh riêng nếu cần). |
| Low | `backend/src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py`, `domain/history.py`, `tests/unit/test_adherence_history.py`, `tests/unit/test_get_adherence_history.py`; `frontend/mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart`, `mobile/test/features/adherence_history/adherence_history_api_mapper_test.dart` | 6 file này đang có line ending `CRLF` trong khi bản trên `main` dùng `LF`, khiến diff toàn bộ file trên GitHub khó đọc khi review PR. | Chuẩn hóa 6 file về `LF` trước khi commit PR để `git diff` chỉ hiển thị đúng các dòng thay đổi nghiệp vụ. |
| Low | `frontend` nhánh `fix/3.23-adherence-early-confirmation` (`166118b` vs `main` `98418ea`) | Nhánh `frontend` của task hiện chậm hơn `main` 19 commits (chủ yếu ở `adherence_history_controller.dart` và simple mode; không chạm 4 file task này nên không xung đột trực tiếp). | Sau khi commit sạch 4 file task, đồng bộ với `main` mới nhất (hoặc kiểm tra CI PR trên GitHub) để chắc chắn toàn bộ test mobile pass trên nền `main` mới. |
| Low | Superproject `.` (hiện đang đứng ở nhánh `fix/adhoc-20261210-catalog-sync-recovery`) | Chưa chuyển/tạo nhánh `fix/3.23-adherence-early-confirmation` ở superproject theo quy ước `wf-git`. | Tạo/chuyển superproject sang nhánh `fix/3.23-adherence-early-confirmation` từ `main` trước khi commit artifact `work/3.23-adherence-early-confirmation/` và bump con trỏ submodule. |

## 5. Mô tả PR

**Thứ tự merge bắt buộc (theo `wf-git`)**:
`1. api_contract` → `2. backend` → `3. frontend` *(lưu ý: phát hành bản app mobile đồng bộ hoặc trước khi bật backend cho người dùng để tránh bản mobile cũ ném `FormatException` với liều `scheduled_at > as_of`)* → `4. docs` → `5. superproject (DrugTime)`.

---

### PR 1 — Submodule `api_contract` (`fix/3.23-adherence-early-confirmation` → `main`)

- **Tiêu đề**: `fix(adherence): allow valid early-confirmed doses in GET /adherence contract`
- **Task**: `3.23-adherence-early-confirmation` (`BUG-3.25-01`, `DrugTime-C1SE-07/DrugTime-backend#40`)
- **Tóm tắt**:
  - Cập nhật mô tả `GET /adherence` (`operationId: getAdherenceHistory`) trong `openapi.json`: trả về liều thuộc `from..to` đã đến `as_of` **hoặc** đã có xác nhận sớm hợp lệ trong cửa sổ 30 phút trước giờ dự kiến (`scheduled_at > as_of`, `status` là `da_uong`/`uong_tre`, `status_source = recorded`, `taken_at != null`), vẫn loại liều tương lai chưa xác nhận và `bo_lo` tương lai.
  - Thêm ví dụ `family_early_confirmed` (`200 OK`) ở `as_of = 07:30` cho liều `08:00`.
- **AC & kiểm chứng**: AC1–AC7 · `pytest tests/unit/test_contract_adherence.py` (27 passed).
- **Rủi ro**: Thay đổi ngữ nghĩa phản hồi (không đổi wire schema): client cũ chặn cứng `scheduled_at > as_of` cần nâng cấp đồng bộ qua PR `frontend`.
- **PR liên quan**: `<link PR backend>`, `<link PR frontend>`, `<link PR docs>`, `<link PR superproject>`.

---

### PR 2 — Submodule `backend` (`fix/3.23-adherence-early-confirmation` → `main`)

- **Tiêu đề**: `fix(adherence): include valid early-confirmed doses immediately in GET /adherence`
- **Task**: `3.23-adherence-early-confirmation` (`BUG-3.25-01`, `DrugTime-C1SE-07/DrugTime-backend#40`)
- **Tóm tắt**:
  - Mở rộng CTE `recorded` trong `SqlAdherenceHistory` (`sql_adherence.py`) thành `dl.scheduled_at <= :as_of OR (dl.status IN ('da_uong', 'uong_tre') AND dl.taken_at IS NOT NULL)`; giữ nguyên CTE `generated` (`occ.scheduled_at <= :as_of`) và khoảng ngày `start_at..end_at`.
  - Mở rộng bộ lọc trong `build_history` (`domain/history.py`) tương ứng; giữ nguyên `dose_view` fail-fast khi thiếu `taken_at`, công thức tỷ lệ `QD-42`, PEP & audit fail-closed (`wf-health-endpoint`) và tính chỉ đọc.
  - Bổ sung unit test (`test_adherence_history.py`, `test_get_adherence_history.py`) và test tích hợp DB thật cho AC1–AC6 (`test_adherence_history_api.py`, `test_adherence_history_access.py`).
- **AC & kiểm chứng**:
  - AC1–AC6: 72/72 test `tests/integration/test_adherence_history_api.py` + `test_adherence_history_access.py` pass trên Supabase local; 146/146 unit + architecture tests pass; `ruff check` các file sửa pass.
- **Rủi ro**: Không thay đổi schema DB/migration; phát hành đồng bộ cùng PR `frontend` để mobile patient parse được `scheduled_at > as_of`.
- **PR liên quan**: Merge sau `<link PR api_contract>`; liên kết `<link PR frontend>`, `<link PR docs>`, `<link PR superproject>`.

---

### PR 3 — Submodule `frontend` (`fix/3.23-adherence-early-confirmation` → `main`)

- **Tiêu đề**: `fix(adherence): support early-confirmed doses in mobile adherence history`
- **Task**: `3.23-adherence-early-confirmation` (`BUG-3.25-01`)
- **Tóm tắt**:
  - Cập nhật `AdherenceHistoryApiMapper.parse` (`adherence_history_api_mapper.dart`) chấp nhận liều `scheduledAt > asOf` khi `status` là `taken`/`late`, `statusSource == 'recorded'` và `takenAt != null`; giữ từ chối (`FormatException`) đối với `cho_xac_nhan`, `bo_lo`, `chua_xac_minh` ở tương lai.
  - Cập nhật `AdherenceMonthScreen` (`adherence_month_screen.dart`) loại trừ liều đã xác nhận (`taken`/`late`) khỏi bộ đếm `remaining` (`liều tới`).
  - Bổ sung unit test mapper và widget test month screen (`adherence_history_api_mapper_test.dart`, `adherence_month_screen_test.dart`).
- **AC & kiểm chứng**:
  - AC7: `flutter test test/features/adherence_history/adherence_history_api_mapper_test.dart test/features/adherence_history/adherence_month_screen_test.dart` (12/12 passed); 172 passed, 1 skipped trên toàn bộ `adherence_history` + `adherence`.
  - Test tay E2E (`TC-ADHEARLY-20`, `TC-ADHEARLY-21`): người dùng đã xác nhận Pass trên app thật (bệnh nhân xác nhận sớm 15–30 phút và người thân xem ngay trên màn hình lịch sử).
- **Cách test lại bằng tay**:
  1. Tạo lịch uống cách hiện tại 15–30 phút (giờ `Asia/Ho_Chi_Minh`) cho bệnh nhân P có liên kết người thân F đang chia sẻ.
  2. Trên tài khoản P, xác nhận đã uống sớm rồi mở màn hình Lịch sử tuân thủ (danh sách ngày/thuốc và màn hình tháng): xác nhận hiển thị ngay trạng thái `Đã uống`, không lỗi tải dữ liệu và không đếm vào `liều tới`.
  3. Trên tài khoản F, mở màn hình Lịch sử tuân thủ của P trước giờ dự kiến: xác nhận thấy ngay liều đã uống sớm và không thấy liều tương lai chưa xác nhận.
- **Rủi ro**: Khi commit nhánh này, chỉ stage đúng 4 file thuộc `adherence_history`, không lẫn các file `auth/otp_*` hay `android/` ngoài phạm vi.
- **PR liên quan**: Merge sau `<link PR api_contract>` & `<link PR backend>`; liên kết `<link PR docs>`, `<link PR superproject>`.

---

### PR 4 — Submodule `docs` (`fix/3.23-adherence-early-confirmation` → `main`)

- **Tiêu đề**: `docs(testing): add ADHEARLY test cases for early confirmation in adherence history`
- **Task**: `3.23-adherence-early-confirmation`
- **Tóm tắt**:
  - Thêm sheet `Xác nhận liều sớm` (`ADHEARLY`, 21 test case — 21 Pass, 0 Fail, 0 Pending) và cập nhật sheet `Report` trong `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` bằng `testcase_xlsx.py merge`.
- **AC & kiểm chứng**: `testcase_xlsx.py validate 3.23-adherence-early-confirmation` exit 0; 19/19 test tự động + 2/2 test tay có log truy vết trong `work/3.23-adherence-early-confirmation/evidence/`.
- **PR liên quan**: `<link PR api_contract>`, `<link PR backend>`, `<link PR frontend>`, `<link PR superproject>`.

---

### PR 5 — Superproject `DrugTime` (`fix/3.23-adherence-early-confirmation` → `main`)

- **Tiêu đề**: `chore: bump submodules and archive artifacts for 3.23-adherence-early-confirmation`
- **Task**: `3.23-adherence-early-confirmation`
- **Tóm tắt**:
  - Bump con trỏ 4 submodule (`api_contract`, `backend`, `frontend`, `docs`) tới các commit đã merge lên `main` (lưu ý cập nhật lại SHA nếu merge bằng squash/rebase theo `wf-git`).
  - Lưu đầy đủ artifact, spec/file test case và evidence logs tại `work/3.23-adherence-early-confirmation/` (không commit thư mục `scratch/`).
- **PR liên quan**: Merge cuối cùng sau khi 4 PR submodule trên đã merge lên `main`.

## 6. Ghi chú cho quy trình

- Trên Windows, một số thao tác ghi/sửa file của agent chuyển đổi line ending từ `LF` sang `CRLF` trên các file gốc dùng `LF`, làm phình `git diff`. Các skill `wf-implement`/`wf-test` nên nhắc giữ nguyên `LF` (hoặc cấu hình `.gitattributes`) để tránh tạo diff nhiễu trước khi review/PR.
- Khi dùng PowerShell 5.1, `Tee-Object` mặc định ghi log bằng UTF-16 LE; nếu người dùng hoặc script khác đọc log bằng UTF-8 sẽ bị nhiễu byte rỗng — nên cân nhắc chuẩn hóa ghi UTF-8 trong lệnh ví dụ của `AGENTS.md`.

## Bước tiếp theo

- Đang chờ: người duyệt xem xét `06-review.md` và duyệt giai đoạn `review`.
- Việc cần làm:
  1. Người duyệt chạy `python .agents/scripts/gate.py approve 3.23-adherence-early-confirmation review`.
  2. Trước khi commit/push theo `wf-git`: chuẩn hóa `LF` cho 6 file đã nêu ở L1, chỉ stage đúng file thuộc phạm vi (tránh 3 file `auth/otp_*` và các file ngoài phạm vi ở M1), tạo nhánh `fix/3.23-adherence-early-confirmation` ở superproject, rồi mở 5 PR theo đúng thứ tự merge `api_contract → backend → frontend → docs → superproject`.
- Cập nhật lần cuối: 2026-12-12 16:55, Antigravity
