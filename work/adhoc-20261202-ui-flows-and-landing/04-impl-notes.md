---
task: adhoc-20261202-ui-flows-and-landing
stage: implement
owner: phucnguyenngoc
started_at: 2026-12-02 20:29
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-02 21:57 +0700
content_hash: sha256:1e34d2ca27adcfa6
inputs:
  01-requirement.md: sha256:88555f44db54b741
  03-plan.md: sha256:fda987f478454798
---

# adhoc-20261202-ui-flows-and-landing · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `flutter test test/features/profile/` (194 pass) | `evidence/implement-P5.log` |
| P2 | xong | `flutter test test/features/profile/` (194 pass) | `evidence/implement-P5.log` |
| P3 | xong | `flutter test test/features/profile/` (194 pass) | `evidence/implement-P5.log` |
| P4 | xong | `flutter test test/features/profile/` (194 pass) | `evidence/implement-P5.log` |
| P5 | xong | `flutter test test/features/profile/` (194 pass, 0 fail) | `evidence/implement-P5.log` |
| P6 | xong | `flutter test test/features/interaction_check/` (17 pass) | `evidence/implement-P9.log` |
| P7 | xong | `flutter test test/features/interaction_check/` (17 pass) | `evidence/implement-P9.log` |
| P8 | xong | `flutter test test/features/interaction_check/` (17 pass) | `evidence/implement-P9.log` |
| P9 | xong | `flutter test test/features/interaction_check/` (17 pass, 0 fail) | `evidence/implement-P9.log` |
| P10 | xong | `flutter test test/features/medication/medication_screens_test.dart` (23 pass, 0 fail) | `evidence/implement-P10.log` |
| P11 | xong | `flutter test test/features/adherence_history/` (148 pass, 1 pre-existing skip, 0 fail) | `evidence/implement-P12.log` |
| P12 | xong | `flutter test test/features/adherence_history/` (148 pass, 1 pre-existing skip, 0 fail) | `evidence/implement-P12.log` |
| P13 | xong | `npm ci` + `npm run lint && npm run typecheck && npm test` | `evidence/implement-P13-npm-ci.log` |
| P14 | xong | `npm run lint && npm run typecheck && npm test` (5 files / 25 tests pass) | `evidence/implement-P14.log` |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/profile/domain/entities/email_change.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/profile/domain/repositories/email_change_repository.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/profile/data/repositories/remote_email_change_repository.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/profile/presentation/state/email_change_controller.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/profile/presentation/screens/email_change_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/profile/presentation/screens/personal_profile_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/interaction_check/domain/entities/interaction_history_entry.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/interaction_check/data/repositories/interaction_history_store.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/interaction_check/presentation/state/interaction_history_controller.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/interaction_check/presentation/screens/interaction_history_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/medication/presentation/state/medication_controller.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/medication/presentation/screens/add_medication_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/medication/presentation/screens/edit_medication_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/medication/presentation/screens/my_medications_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/adherence_history/presentation/screens/dose_detail_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/app/app.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/app/router.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/lib/main.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/test/features/profile/email_change_test.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/test/features/profile/profile_screens_test.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/test/features/interaction_check/interaction_history_store_test.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/test/features/interaction_check/interaction_history_screen_test.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/test/features/medication/medication_screens_test.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `mobile/test/features/adherence_history/dose_detail_screen_test.dart` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/lib/seo/metadata.ts` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/lib/legal/content.ts` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/components/ui/StoreButtons.tsx` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/components/layout/Footer.tsx` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/components/sections/CTADownload.tsx` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/app/download/page.tsx` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/app/privacy-policy/page.tsx` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/app/terms/page.tsx` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` | `landing/lib/legal/content.test.ts` |

Kết quả `python .agents/scripts/scope.py adhoc-20261202-ui-flows-and-landing --stage implement`: 34/34 file trong `frontend/` đạt `[OK]`; có 3 file bẩn có sẵn ngoài task trong workspace (`Team1_DTU.zip`, `docs/Team1_DTU/01_Proposal_&_Planning/Product-and-Sprint-backlog-DrugTime.xlsx`, `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx`) — log: `evidence/implement-scope.log`

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| `frontend/mobile` | `flutter analyze && flutter test` | `flutter analyze`: 0 issues; `flutter test`: 2066 pass / 0 fail / 2 pre-existing skip | `evidence/implement-final-frontend-mobile.log` |
| `frontend/landing` | `npm run lint && npm run typecheck && npm test` | `eslint .`: pass; `tsc --noEmit`: pass; `vitest run`: 5 files / 25 tests pass | `evidence/implement-final-frontend-landing.log` |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- **Truy vết quy tắc nghiệp vụ & AC**:
  - **QD-44 & `/me/email-change/*`** (`AC1`, `AC2`, `AC3`): `RemoteEmailChangeRepository`, `EmailChangeController`/`EmailChangeScope`, `EmailChangeScreen` (3 bước OTP email cũ → email mới), `PersonalProfileScreen` (email xác minh hiển thị read-only + nút `"Đổi email"` khi có `EmailChangeScope`, refresh `ProfileController` sau khi hoàn tất). Kiểm chứng bằng `email_change_test.dart` & `profile_screens_test.dart`.
  - **QD-37** (`AC4`, `AC5`): `InteractionHistoryItem`, `SharedPreferencesInteractionHistoryStore` (tách riêng theo `patientId`), `InteractionHistoryController`/`InteractionHistoryScope`, `InteractionHistoryScreen` bỏ `_sampleHistory()`, thêm `S06e-empty`, tách rõ 3 trạng thái (không gộp `insufficientData` vào `"An toàn"`), lưu `userActions`, giữ `nfr03Disclaimer`, và nối `"Kiểm tra lại ngay"` + `MedicationController.onInteractionChecked`. Kiểm chứng bằng `interaction_history_store_test.dart` & `interaction_history_screen_test.dart`.
  - **S06a** (`AC6`): `MyMedicationsScreen` mở `showDrugCatalogSheet` → `showDrugInfoSheet`, xóa `_showNotBuilt`. Kiểm chứng bằng `medication_screens_test.dart`.
  - **QD-01/02/03/10 & QD-27** (`AC7`, `AC8`): `DoseDetailScreen` & `AdherenceHistoryScreen` hiển thị `medication`/`schedule`/hàm lượng/hướng dẫn ăn/`recentDoses` thật, bỏ chuỗi hardcode `'1 viên · Trước ăn tối'` / `'Hôm qua · 20:00'`, chỉ cho xác nhận khi `canConfirm == true` và gọi `HomeScheduleController.confirm` (qua `DoseOutbox` idempotent, bất biến #5). Đặt nút CTA vào `Scaffold.bottomNavigationBar` để `SnackBar` lỗi không che nút thử lại. Kiểm chứng bằng `dose_detail_screen_test.dart`.
  - **Pháp lý & Landing** (`AC9`, `AC10`): bỏ toàn bộ link Free Fire & email cá nhân trong `frontend/landing`, dùng `drugtime@gmail.com` + `/download` (`"Sắp ra mắt"`), đồng bộ nội dung `/privacy-policy` (có `#dong-y`) và `/terms` từ `legal_texts.dart`. Kiểm chứng bằng `content.test.ts` + `lint` + `typecheck`.

## 6. Phát sinh

- Nhánh `feat/4.06-unmock-food-interactions` đã được merge vào `origin/main` ở cả superproject (`84938ad`) và `frontend` (`eb7e96a`), nên đã tạo nhánh `feat/adhoc-20261202-ui-flows-and-landing` từ `origin/main` ở cả hai repo.
- Workspace có sẵn 3 file bẩn ngoài phạm vi task trước/ngoài thao tác của task (`Team1_DTU.zip`, `docs/Team1_DTU/01_Proposal_&_Planning/Product-and-Sprint-backlog-DrugTime.xlsx`, `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx`) làm `scope.py` exit code 1; đã giữ nguyên không chỉnh sửa hay commit kèm.
- `frontend/landing` trước đó chưa có `node_modules` nên đã chạy `npm ci` (gitignored) để chạy được `eslint`, `tsc --noEmit`, `vitest run`.

## Bước tiếp theo

- Đang chờ: người duyệt kiểm tra `04-impl-notes.md` và duyệt giai đoạn `implement`.
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261202-ui-flows-and-landing implement`, sau đó chạy giai đoạn `test` (`wf-test` + `wf-testcase`).
- Cập nhật lần cuối: 2026-12-02 21:01, Antigravity
