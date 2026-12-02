---
task: adhoc-20261202-ui-flows-and-landing
stage: test
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-02 22:09 +0700
content_hash: sha256:807f0197b2020bb4
inputs:
  01-requirement.md: sha256:88555f44db54b741
  03-plan.md: sha256:fda987f478454798
  04-impl-notes.md: sha256:1e34d2ca27adcfa6
---

# adhoc-20261202-ui-flows-and-landing · Test tích hợp

## 1. Môi trường

- Phạm vi kỹ thuật của task: `affected: [frontend]`, `contract_change: no` — không sửa `backend`, DB migration hay `api_contract`, và `03-plan.md` §5 xác định không có AC mức `integration`.
- Lệnh chuẩn bị & kiểm tra chạy trong phiên:
  - `cd frontend/mobile && flutter analyze`
  - `cd frontend/mobile && flutter test test/features/profile/ test/features/interaction_check/ test/features/medication/ test/features/adherence_history/`
  - `cd frontend/landing && npm run lint && npm run typecheck && npm test`
  - `python -m pytest tests/test_smoke.py` và `cd tests && ../backend/.venv/Scripts/python.exe -m pytest -q`
- Nhánh của các repo liên quan:
  - `superproject`: `feat/adhoc-20261202-ui-flows-and-landing`
  - `frontend`: `feat/adhoc-20261202-ui-flows-and-landing`
  - `docs`: `feat/adhoc-20261202-ui-flows-and-landing` (đã fast-forward lên `origin/main` `b7f958f` trước khi gộp `Test_Cases.xlsx`)
  - `tests`: `main` (chỉ chạy kiểm tra, không sửa file code)

## 2. Kết quả theo tiêu chí chấp nhận

| AC | Test | Kết quả |
|---|---|---|
| AC1 | `email_change_test.dart` (`RemoteEmailChangeRepository`, `EmailChangeController`, `PersonalProfileScreen -> EmailChangeScreen`), `profile_screens_test.dart` | pass |
| AC2 | `email_change_test.dart` (`EmailChangeController` 3 bước OTP, `PersonalProfileScreen -> EmailChangeScreen` refresh `ProfileController`) | pass |
| AC3 | `email_change_test.dart` (ánh xạ 401/403/409/422/429 kèm `Retry-After`/503, lỗi OTP sai & thử lại) | pass |
| AC4 | `interaction_history_screen_test.dart` (`shows empty state (S06e-empty) instead of sample data`) | pass |
| AC5 | `interaction_history_store_test.dart` (`SharedPreferencesInteractionHistoryStore`, `InteractionHistoryController`), `interaction_history_screen_test.dart` (lọc 3 trạng thái, lưu `userActions`, recheck thật) | pass |
| AC6 | `medication_screens_test.dart` (`AC6: chạm Tra cứu danh mục thuốc mở DrugCatalogSheet rồi DrugInfoSheet`) | pass |
| AC7 | `dose_detail_screen_test.dart` (hiển thị metadata thuốc/lịch/ghi chú/lịch sử gần đây thật và fallback trung thực) | pass |
| AC8 | `dose_detail_screen_test.dart` (xác nhận khi `canConfirm == true`, thất bại giữ nút thử lại, ẩn nút khi `canConfirm == false`) | pass |
| AC9 | `content.test.ts` (kiểm tra `siteConfig`, `/download`, `drugtime@gmail.com`, `privacyPolicy` 9 mục có `#dong-y`, `termsOfService` 10 mục) | pass |
| AC10 | `flutter analyze` + `flutter test` 4 phân hệ mobile (`599 pass, 1 pre-existing skip`) + `frontend/landing` (`lint`, `typecheck`, `vitest run`: `5 files / 25 tests`) | pass |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Tách dữ liệu theo `patientId` & giữ đủ 3 trạng thái tương tác thuốc QD-37 (`found`, `noneFound`, `insufficientData`), không gộp `insufficientData` thành `An toàn` | `interaction_history_store_test.dart`, `interaction_history_screen_test.dart` | pass |
| Cửa sổ xác nhận liều `[-30p, +120p]` (QD-01/02/03/10) và ẩn nút xác nhận khi `canConfirm == false` (gồm ngữ cảnh người thân chỉ xem QD-27) | `dose_detail_screen_test.dart` | pass |
| Xử lý lỗi xác nhận liều không đổi trạng thái trước ACK và cho phép thử lại | `dose_detail_screen_test.dart` | pass |
| Xác thực đổi email 2 bước OTP và không log OTP/token trong `EmailChangeFailure` | `email_change_test.dart` | pass |
| Kịch bản E2E nối Backend API + Supabase thật (nhận OTP email thật, `DoseOutbox` idempotency đầu-cuối, chuyển tài khoản người thân thật trên app) | Ghi thành 5 test case `Pending` trong `testcases.xlsx` để kiểm thử thủ công trên thiết bị/môi trường đầy đủ | pending (manual) |

## 4. Toàn bộ bộ test tích hợp

- Lệnh:
  - `python -m pytest tests/test_smoke.py` và `cd tests && ../backend/.venv/Scripts/python.exe -m pytest -q` → Log: `evidence/test-integration.log`
  - `cd frontend/mobile && flutter analyze` → Log: `evidence/test-frontend-mobile-analyze.log`
  - `cd frontend/mobile && flutter test test/features/profile/ test/features/interaction_check/ test/features/medication/ test/features/adherence_history/` → Log: `evidence/test-frontend-mobile-features.log`
  - `cd frontend/landing && npm run lint && npm run typecheck && npm test` → Log: `evidence/test-frontend-landing.log`
- Kết quả:
  - `tests/`: `1 passed` (`test_smoke.py`, `0.07s`) + `17 passed` (`tests/e2e/mobile_login/test_run_e2e.py`, `0.10s`), `0 fail`.
  - `frontend/mobile`: `flutter analyze` `0 issues` (`105.9s`); 4 feature test suites `599 pass / 0 fail / 1 pre-existing skip` (`02:02`).
  - `frontend/landing`: `eslint .` pass, `tsc --noEmit` pass, `vitest run` `5 files / 25 tests pass` (`3.77s`).
- `scope.py --stage test`: exit code 1 do 34 file của giai đoạn `implement` đang nằm trên nhánh task trong `frontend/` và 3 file bẩn có sẵn ngoài task (`Team1_DTU.zip`, `docs/Team1_DTU/01_Proposal_&_Planning/Product-and-Sprint-backlog-DrugTime.xlsx`, `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx`); file `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` đạt `[OK]` — Log: `evidence/test-scope.log`.

## 5. Bộ test case Excel

- Spec: `work/adhoc-20261202-ui-flows-and-landing/testcases.json` · File task: `work/adhoc-20261202-ui-flows-and-landing/testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`
- Log: `evidence/testcase-xlsx.log`

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---:|---:|---:|---:|
| Đổi email qua OTP (Mobile) (`EMAILOTP`) | 9 | 7 | 0 | 2 |
| Lịch sử kiểm tra tương tác (S06e) (`DDIHIST`) | 6 | 5 | 0 | 1 |
| Danh mục S06a & Chi tiết liều S09d (`DOSEDETAIL`) | 6 | 5 | 0 | 1 |
| Landing tải ứng dụng & Pháp lý (`LANDLEGAL`) | 4 | 3 | 0 | 1 |
| **Tổng cộng** | **25** | **20** | **0** | **5** |

- Test case `Pending` cần người chạy:
  - `TC-EMAILOTP-08`: Kiểm tra tài khoản đăng nhập bằng SĐT chưa có email (`profile.email == null`) không mở nhầm luồng OTP.
  - `TC-EMAILOTP-09`: Kiểm thử luồng đổi email OTP đầu-cuối với Backend API và 2 hộp thư thật.
  - `TC-DDIHIST-06`: Thêm hoặc sửa thuốc trên app thật nối Backend API để kiểm tra tự động ghi bản ghi mới vào S06e.
  - `TC-DOSEDETAIL-06`: Xác nhận liều từ S09d trên app thật đi qua `DoseOutbox` idempotent và ẩn nút khi đăng nhập tài khoản người thân (QD-27).
  - `TC-LANDLEGAL-04`: Kiểm tra trực quan `/download`, `/privacy-policy#dong-y`, `/terms` và các nút tải từ Hero/Footer/CTA trên trình duyệt.
- Bug đã ghi vào Bug Report: Không có (`0 Fail`).

## 5b. Lỗi sản phẩm tìm thấy

Không có.

## 6. Test không ổn định hoặc bị skip

- `frontend/mobile/test/features/adherence_history/adherence_history_live_repository_test.dart`: `live_repository_reads_both_groupings_and_observes_revoke` bị skip sẵn từ trước với lý do `Skip: Requires local API/DB fixture; run in stage test.` (không thuộc phạm vi thay đổi của task `frontend` này; xem thêm tại `evidence/test-frontend-mobile-features.log` dòng 495–496).

## 7. Phát sinh

- `scope.py --stage test` báo `[NGOÀI]` đối với 34 file trong `frontend/` thuộc giai đoạn `implement` (vì nhánh `feat/adhoc-20261202-ui-flows-and-landing` chưa merge `implement` vào `main`), cùng 3 file bẩn có sẵn ngoài task trong workspace (`Team1_DTU.zip`, `docs/Team1_DTU/01_Proposal_&_Planning/Product-and-Sprint-backlog-DrugTime.xlsx`, `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx`). Ngoài ra khi chạy `pytest` trong `tests/` đã sinh 3 file `.pyc` trong `__pycache__`.
- Submodule `docs` trước đó ở nhánh `main` chậm `origin/main` 14 commit và có 2 file bẩn ngoài task; theo xác nhận của người dùng, đã giữ nguyên 2 file bẩn, fast-forward `docs` lên `origin/main` (`b7f958f`) và tạo nhánh `feat/adhoc-20261202-ui-flows-and-landing` để gộp `Test_Cases.xlsx`.

## Bước tiếp theo

- Đang chờ: người duyệt kiểm tra `05-test-report.md` và bộ test case Excel, đồng thời chạy 5 test case `Pending` trên môi trường thật nếu cần trước khi duyệt.
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261202-ui-flows-and-landing test`, sau đó chạy giai đoạn `review` (`wf-review`).
- Cập nhật lần cuối: 2026-12-02 22:09, Antigravity
