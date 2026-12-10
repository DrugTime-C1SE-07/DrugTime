---
task: adhoc-20261210-catalog-withdrawn-warning
stage: implement
owner: Ngọc Việt
started_at: 2026-12-10 15:00
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 21:19 +0700
content_hash: sha256:7f312f3bb79b1638
inputs:
  01-requirement.md: sha256:f760fbb8014c688c
  02-contract.md: sha256:8096b608c9587adb
  03-plan.md: sha256:1de57559220936d9
---

# adhoc-20261210-catalog-withdrawn-warning · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `supabase db reset` exit 0, 2 migration mới áp dụng | `evidence/implement-P1.log` |
| P2 | xong | psql kiểm CHECK từ chối `deleted_at` khi `active`, enum, grant cột `api_role` | `evidence/implement-P2.log` |
| P3 | xong | `pytest tests/unit -k catalog`: 561 passed | `evidence/implement-P3.log` |
| P4 | xong | `pytest tests/unit/test_catalog_removal_plan.py`: 10 passed | `evidence/implement-P4.log` |
| P5 | xong | unit đồng bộ 23 passed; smoke SQL chuyển trạng thái trên DB local OK | `evidence/implement-P5.log` |
| P6 | xong | `pytest` review/history/trigger/scheduling: 33 passed | `evidence/implement-P6.log` |
| P7 | xong | `pytest tests/unit/test_catalog_crud.py`: 24 passed; smoke SQL gỡ/khôi phục OK | `evidence/implement-P7.log` |
| P8 | xong | `pytest tests/unit -k "medication and not contract"`: 354 passed | `evidence/implement-P8.log` |
| P9 | xong | `pytest tests/unit/test_catalog_removed_medications.py`: 8 passed; smoke SQL OK | `evidence/implement-P9.log` |
| P10 | xong | `pytest tests/unit -k "food or interaction"`: 260 passed, 1 fail có sẵn (`test_contract_openapi_semantics`); `tests/interaction_scenarios` chưa có kịch bản (chỉ README) nên chạy thay `test_interaction_matrix_cases.py` + `test_interaction_evaluator.py`: 32 passed | `evidence/implement-P10.log` |
| P11 | xong | `test_notify_catalog_removals.py`: 9 passed; smoke SQL hàng chờ, dedupe, đánh dấu đã báo OK | `evidence/implement-P11-P13.log` |
| P12 | xong | test kiểm quyền lại lúc gửi, thuốc lỗi không chặn thuốc sau; `test_job_runner_catalog_removal.py`: 1 passed | `evidence/implement-P11-P13.log` |
| P13 | xong | test payload `data.type = catalog_removed`, không tên thuốc; payload cũ không đổi; `test_fcm_gateway.py` pass | `evidence/implement-P11-P13.log` |
| P14 | xong | `test_manage_notifications.py`, `test_notification_http.py`, `test_alert_dispatch.py`: 42 passed; smoke SQL lọc loại OK | `evidence/implement-P14.log` |
| P15 | xong | `scratch/openapi_diff.py`: không lệch field/kiểu/mã lỗi trên path task đổi (phân loại trong log); `test_contract_*`: chỉ còn 2 fail có sẵn | `evidence/implement-openapi-diff.log` |
| P16 | xong | `medication_api_mapper_test.dart`: 4 trạng thái, giá trị lạ → `unknown`, thiếu field → `active`, copy giữ trạng thái | `evidence/implement-P16-P18.log` |
| P17 | xong | `catalog_removal_banner_test.dart`: 8 test (2 mức nội dung, ẩn khi `stopped`/`active`, chi tiết thuốc, tủ thuốc người thân, sheet thông tin thuốc `showMedicationInfoSheet`) | `evidence/implement-final-mobile.log` |
| P18 | xong | `family_push_service_test.dart` (10), `notification_service_test.dart`: payload `catalog_removed:<id>` không điều hướng, không rơi vào luồng người thân | `evidence/implement-final-mobile.log` |
| P19 | xong | nhãn/màu `cho_duyet`, `bi_tu_choi`; topbar cảnh báo khi chờ duyệt; nút Duyệt, Từ chối (lý do 1..500, xử lý 409/404/422) bằng server action; `catalog-removal.test.mjs` | `evidence/implement-final-admin.log` |
| P20 | xong | trang `/dashboard/removed-medications` (lọc lý do, cột số người bệnh, phân trang), nút khôi phục ẩn với `rut_so_dang_ky`, 409 báo riêng; link sidebar | `evidence/implement-final-admin.log` |
| P21 | xong | backend: ruff 0 lỗi mới; unit 2775 passed, 5 fail có sẵn. Mobile: `flutter analyze` sạch; `flutter test` 2143 passed, 2 skip. Admin: lint sạch; `npm test` 62/62; `tsc` chỉ còn 13 lỗi có sẵn (thiếu gói `motion`). Scope: không file ngoài phạm vi của task | `evidence/implement-final-*.log`, `evidence/implement-scope*.log` |
| P22 | xong | migration `20261210120000_worker_catalog_search_key_grant.sql`: `GRANT USAGE ON SCHEMA extensions` và `GRANT EXECUTE ON FUNCTION public.catalog_search_key(text)` cho `worker_role`. `supabase db reset` exit 0; 28/28 test tích hợp của task pass với kết nối `worker_role` thật (trước đó 6 fail) | `evidence/implement-P22-db-reset.log`, `evidence/implement-P22-tests.log` |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| api_contract | feat/adhoc-20261210-catalog-withdrawn-warning | `openapi.json`, `README.md` (giai đoạn contract, commit 49e4f47) |
| backend | feat/adhoc-20261210-catalog-withdrawn-warning | migration `20261210073803_catalog_removal_enums.sql`, `20261210073807_catalog_removal_status.sql`, `20261210120000_worker_catalog_search_key_grant.sql` (P22) |
| backend | ″ | catalog: `domain/medication.py`, `domain/sync_run.py`, `domain/removal_plan.py` (mới), `repository.py`, `service.py`, `api.py`, `application/review_sync_run.py` (mới), `application/trigger_sync.py`, `application/service.py`, `adapters/outbound/sql_catalog.py`, `adapters/outbound/sql_sync_runs.py`, `adapters/inbound/http.py`, `adapters/inbound/schemas.py` |
| backend | ″ | medication: `domain/user_medication.py`, `application/ports.py`, `application/list_removed_catalog_medications.py` (mới), `adapters/outbound/other_modules.py`, `adapters/outbound/sql_medication.py`, `adapters/inbound/schemas.py`, `adapters/inbound/admin_catalog_http.py` (mới), `api.py` |
| backend | ″ | interaction: `domain/food_evaluator.py`, `application/lookup_food_interactions.py`, `application/check_food_interactions.py`, `adapters/inbound/schemas.py` |
| backend | ″ | adherence: `domain/alert.py`, `application/notify_catalog_removals.py` (mới), `application/manage_notifications.py`, `application/ports.py`, `adapters/outbound/sql_adherence.py`, `adapters/outbound/other_modules.py`, `adapters/inbound/http.py`, `api.py`; `notification_gateway/fcm.py`; `runtime/job_runner.py` |
| backend | ″ | test unit: `test_catalog_*` (sửa fixture + mới `test_catalog_removal_plan.py`, `test_catalog_sync_review.py`, `test_catalog_removed_medications.py`), `test_admin_catalog_sync.py`, `test_contract_medication.py`, `test_food_interaction_*.py`, `test_alert_dispatch.py`, `test_manage_notifications.py`, `test_notify_catalog_removals.py` (mới), `test_job_runner_catalog_removal.py` (mới); ngoài plan: `test_interaction_checks_api.py`, `test_notification_http.py` (xem Phát sinh) |
| frontend | feat/adhoc-20261210-catalog-withdrawn-warning (worktree `.claude/worktrees/frontend-catalog-removal`) | mobile: `medication.dart`, `medication_api_mapper.dart`, `catalog_removal_banner.dart` (mới), `medication_card.dart`, `medication_detail_screen.dart`, `drug_info_sheet.dart`, `cabinet_view.dart`, `family_push_service.dart`, `notification_service.dart`, `main.dart`; test: `medication_api_mapper_test.dart`, `catalog_removal_banner_test.dart` (mới), `family_push_service_test.dart`, `notification_service_test.dart`. Admin: `lib/api/catalog-sync-client.ts`, `lib/api/catalog-sync.ts`, `lib/api/medications.ts`, `lib/types/medication.ts`, `app/dashboard/scraper-logs/page.tsx`, `sync-logs.module.css`, `app/styles/components.css`, `app/styles/shell.css`, `components/layout/Sidebar.tsx`; mới: `app/dashboard/removed-medications/page.tsx`, `removed.module.css`, `components/medications/RemovedMedicationTable.tsx`, `app/api/session/medications/[id]/restore/route.ts`, `scripts/catalog-removal.test.mjs` |

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| backend | `ruff check .` | 0 lỗi mới (68 lỗi có sẵn trên base) | `evidence/implement-final-backend-ruff.log` |
| backend | `pytest tests/unit tests/architecture` | 2775 pass / 5 fail / 1 skip. 5 fail có sẵn trước task: `test_contract_openapi_semantics` ×2 (đã chạy lại trên base: fail), `test_deletion_lifecycle` ×3 (fail trong baseline trước khi sửa code) | `evidence/implement-final-backend.log` |
| frontend/mobile | `flutter analyze`; `flutter test --reporter failures-only` | sạch; 2143 pass / 0 fail / 2 skip | `evidence/implement-final-mobile-analyze.log`, `evidence/implement-final-mobile.log` |
| frontend/admin | `npm run lint`; `npm test`; `npx tsc --noEmit` | lint sạch; 62 pass / 0 fail; tsc 13 lỗi, tất cả do thiếu gói `motion` trong `node_modules` (có sẵn, không thuộc file task) | `evidence/implement-final-admin.log`, `evidence/implement-final-admin-tsc.log` |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test.

## 4. Migration

- `20261210073803_catalog_removal_enums.sql`: thêm giá trị enum `sync_status` (`cho_duyet`, `bi_tu_choi`), `notification_type` (`thuoc_bi_go_khoi_danh_muc`), type mới `catalog_status`.
- `20261210073807_catalog_removal_status.sql`: cột `medications.catalog_status`, `removal_notified_at` + backfill thuốc đã xóa mềm (`removal_notified_at = deleted_at` để không báo lại dữ liệu cũ); CHECK, index; cột duyệt trên `catalog_sync_runs`; unique index một lần chạy mở mỗi nguồn; grant cột cho `api_role`; sửa trigger snapshot notification.
- `20261210120000_worker_catalog_search_key_grant.sql` (P22, thêm sau giai đoạn test, BUG 5b.1 của `05`): cấp `worker_role` USAGE schema `extensions` và EXECUTE `catalog_search_key(text)`. Lỗi gốc có từ migration `20261002101033`, nên sau khi triển khai đồng bộ danh mục chạy bằng Worker hoạt động lại.
- Đã chạy `supabase db reset` từ DB sạch: exit 0 (`evidence/implement-db-reset.log`; sau P22: `evidence/implement-P22-db-reset.log`, Supabase CLI 3.5.0 từ cache npx).

## 5. Ghi chú cho người review

- `MedicationInfo.catalog_status`/`catalog_removed_at` có giá trị mặc định (kw_only) thay vì bắt buộc như plan, để không phải sửa `tests/unit/test_ai_meal_cache.py` (ngoài phạm vi). Chỗ dựng duy nhất trong src (`other_modules.py`) truyền giá trị thật. DTO của catalog vẫn bắt buộc.
- Thời điểm gỡ trong response của module medication đổi sang `Asia/Ho_Chi_Minh` như các field thời gian khác của module.
- `MedicationSummary` (interaction, `food_evaluator.py`) cũng thêm field có mặc định, cùng lý do: test ngoài phạm vi dựng lớp này theo vị trí.
- Bỏ người bệnh chờ xóa tài khoản (plan 1.4 bước 3): `medication` không được import `consent`, nên `SqlMedication.active_patients_of` lọc bằng SQL `NOT EXISTS data_deletion_requests` với đúng điều kiện của `consent.is_pending_deletion`. Đã có tiền lệ adherence đọc bảng của module khác bằng SQL; reviewer xem có muốn thay bằng hàm trong `access.api` không (file này ngoài plan).
- Người nhận push được kiểm lại lúc gửi dưới advisory lock `account-deletion:{patient}`: người bệnh phải còn dùng thuốc và không chờ xóa; người thân phải còn trong `access.authorized_caregivers` (không dùng `caregivers_of` vì hàm này áp tùy chọn báo bỏ lỡ liều).
- Notification của người bệnh lưu `about_patient_user_id = user_id`, để PEP vẫn kiểm truy cập chính mình như plan; response trả `null` cho cả `about_patient_user_id` và `about_patient_name`.
- `GET/PATCH /notifications/{id}` nhận cả hai loại thông báo (app mở được push thuốc bị gỡ); danh sách `GET /notifications` mặc định chỉ loại cũ.
- Push người bệnh dùng câu "Một thuốc trong danh sách của bạn có cập nhật danh mục quan trọng"; người thân dùng câu chung có sẵn "Bạn có cảnh báo mới về người thân". Hộp thư người thân: "Một thuốc của người thân có cập nhật danh mục quan trọng". Không có tên thuốc trong push.
- Thuốc lỗi khi tạo thông báo được bỏ qua trong lượt đó và thử lại lượt sau; không chặn các thuốc khác.
- `notification_gateway/mock.py` không cần sửa (gửi mọi `Alert`).

## 6. Phát sinh

- Chuẩn bị git (người dùng đồng ý 2026-12-10):
  - `api_contract`: commit 49e4f47 trên nhánh task, chưa push.
  - Thay đổi có sẵn không thuộc task được cất bằng stash có nhãn "pre-existing WIP parked for adhoc-20261210-catalog-withdrawn-warning": superproject (`AGENTS.md`, `07_Final_Docs/`, `DEMO_SCRIPT.md`, `ON_TAP_BAO_VE.md`), `.agents` (`core.md`), `docs` (`Test_Cases.xlsx`). Lấy lại bằng `git stash pop` trong từng repo.
  - `backend`, `frontend`: nhánh `feat/adhoc-20261210-catalog-withdrawn-warning` tạo từ `origin/main` (backend 8ff6a0d, frontend 166118b4).
- `work/` bị `.gitignore` của superproject bỏ qua (`.gitignore:44`), nên artifact không commit được theo quy trình nếu không sửa `.gitignore`.
- Sửa ngoài bảng "File sẽ thay đổi" (chỉ sửa fixture/fake do thay đổi chữ ký đã có trong plan, chờ người dùng xác nhận):
  - `backend/tests/unit/test_interaction_checks_api.py`: `CatalogMedication` có 2 field bắt buộc mới, fixture thêm `**ACTIVE_ENTRY`.
  - `backend/tests/unit/test_notification_http.py`: fake repo thêm tham số `types=None` cho `metadata`, `authorized_records`, `mark_as_read`.
- `scope.py` còn báo `api_contract/README.md`, `api_contract/openapi.json`: thay đổi của giai đoạn contract đã duyệt (commit 49e4f47), không phải của implement.
- Checkout `frontend` đang thuộc task `adhoc-20261210-interaction-warning-tts` (có thay đổi chưa commit). Người dùng chọn dùng worktree riêng: phần frontend làm ở `.claude/worktrees/frontend-catalog-removal` trên nhánh `feat/adhoc-20261210-catalog-withdrawn-warning`. `scope.py` đọc checkout `frontend` chính nên không thấy file sửa trong worktree; kiểm phạm vi frontend bằng `git -C .claude/worktrees/frontend-catalog-removal status`.
- Plan đã mở lại và được duyệt lại (2026-12-10) để bổ sung `drug_info_sheet.dart`, `notification_service.dart`, `main.dart`, `notification_service_test.dart`, 2 route proxy admin, `test_notification_http.py`.
- Lệch so với plan đã duyệt lại, cần người review xác nhận:
  - Không tạo `admin/app/api/session/catalog-sync/[id]/[action]/route.ts`. Trang "Nhật ký đồng bộ" là server component; nút Duyệt/Từ chối dùng server action ngay trong `page.tsx` (gọi backend bằng phiên admin ở server, Next tự kiểm Origin). Cách này không cần thêm component client ngoài plan. Codebase chưa có server action nào trước đó.
  - `admin/lib/dashboard/metrics.ts` không sửa: `cho_duyet`, `bi_tu_choi` đã được đếm vào nhóm "other" (biểu đồ hiện "Khác"); thêm nhóm riêng phải sửa `SyncOutcomeDonut.tsx` (ngoài plan). Có test khẳng định hành vi này.
  - Trang thuốc bị gỡ đọc danh sách trực tiếp bằng `apiFetchWithSession` trong `page.tsx`, không thêm hàm server vào `lib/api/medications.ts` (file này được component client import).
- Worktree admin dùng junction `admin/node_modules` trỏ tới `frontend/admin/node_modules` của checkout chính (cùng `package-lock.json`). Thư mục đó thiếu gói `motion` nên `tsc`/`next build` lỗi ở các file có sẵn; chưa chạy `next build`. Junction nằm trong `.gitignore`.
- Integration `tests/integration/test_catalog_sync_logging.py` (AC5/AC6/AC4) fail với code mới: dữ liệu test nhỏ làm lần đồng bộ vượt ngưỡng 5% và kết thúc `cho_duyet`, chặn lần chạy sau. Sửa ở giai đoạn test. Lần chạy `cho_duyet` do test để lại trong DB local đã được đổi sang `bi_tu_choi`.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261210-catalog-withdrawn-warning implement`; sau đó agent chạy lại giai đoạn test (toàn bộ bộ tích hợp, cập nhật `05` và file Excel). Chưa commit: backend, frontend (worktree), docs (worktree) và artifact.
- Cập nhật lần cuối: 2026-12-10, Claude Code
