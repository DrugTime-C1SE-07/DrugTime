---
task: adhoc-20261210-catalog-withdrawn-warning
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 21:40 +0700
content_hash: sha256:9eef529fe87dd1ed
inputs:
  01-requirement.md: sha256:f760fbb8014c688c
  02-contract.md: sha256:8096b608c9587adb
  03-plan.md: sha256:1de57559220936d9
  04-impl-notes.md: sha256:7f312f3bb79b1638
  05-test-report.md: sha256:2753a14e653220bc
---

# adhoc-20261210-catalog-withdrawn-warning · Review

## 1. Kết luận

**Đạt, kèm lưu ý.** Không có Critical hay High. 6 Medium và 5 Low (mục 4).

Hai điểm người duyệt cần quyết:

- **M1 (AC3):** hành vi đúng OpenAPI nhưng khác chữ của AC3 (404 so với 422). Tôi xếp Medium vì code, contract máy đọc được và test thống nhất với nhau, chỉ có `01` và `02` ghi sai. Nếu người duyệt đọc AC theo nghĩa đen thì đây là High và phải reopen requirement.
- **Tính độc lập của review này yếu:** cùng tool và cùng phiên đã làm implement và test (skill khuyên phiên mới, tool khác). Nên có người hoặc tool khác đọc lại diff trước khi merge.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| backend (nhánh `feat/adhoc-20261210-catalog-withdrawn-warning`, chưa commit) | `git -C backend diff HEAD` (30 file `src` đổi, 759 thêm, 120 xóa; 5 file `src` và 3 migration mới), cộng test |
| frontend (worktree `.claude/worktrees/frontend-catalog-removal`, chưa commit) | `git -C .claude/worktrees/frontend-catalog-removal diff HEAD` (21 file đổi, 542 thêm, 9 xóa; 6 file mới) |
| api_contract | commit `49e4f47` trên nhánh task, chưa push |
| docs (worktree `.claude/worktrees/docs-catalog-removal`) | chỉ `Test_Cases.xlsx` (sheet CATRM), chưa commit |

Kết quả `scope.py --stage implement` (`evidence/review-scope.log`): 17 dòng `[NGOÀI]`.

- 14 dòng là file `backend/tests/integration/*`: thuộc vùng `integration-test` của giai đoạn test, không thuộc bảng implement.
- 2 dòng `api_contract/*`: sản phẩm của giai đoạn contract đã duyệt.
- 1 dòng `.codex/hooks.json`: không thuộc task, đang untracked. Không đưa vào PR.
- Checkout `frontend` chính thuộc task khác nên `scope.py` không thấy file trong worktree; đã đối chiếu bằng `git status` của worktree với bảng file (khớp, kể cả 5 file bổ sung ở lần mở lại plan).

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | AC1, AC2, AC4–AC12 đạt (code và test tích hợp). AC3: đúng hành vi hiện hành nhưng khác chữ (M1). AC13: đạt ở widget test, chờ kiểm trên thiết bị. AC14 và phần push thật của AC8: chưa kiểm (Pending). |
| Phạm vi | Xem mục 2. Các lệch so với plan (không tạo route proxy `catalog-sync`, không sửa `metrics.ts`, danh sách thuốc bị gỡ đọc trực tiếp trong `page.tsx`) đã ghi trong `04` mục 6 và hợp lý; xem L2. |
| Contract | `evidence/implement-openapi-diff.log`: không lệch tên field, kiểu, mã lỗi trên các path task đổi. Đã đọc thêm `MedicationResponse`/`CatalogMedicationSummary` mới ở `sql_catalog.py` và schema HTTP, khớp. AC3 xem M1. |
| Bất biến kiến trúc | (1) client chỉ gọi API: đạt. (2) PEP: `GET /notifications` vẫn đi qua `_authorize` cho từng người bệnh, kể cả loại mới; `/patients/{id}/medications` không đổi đường quyền, test AC12 có dòng `allowed` và `denied`. Endpoint admin danh sách thuốc bị gỡ chỉ trả số đếm, không có danh tính người bệnh. (4) quyền đọc từ DB mỗi request: `may_receive` kiểm lại dưới advisory lock `account-deletion:{patient}` (`notify_catalog_removals.py`). (5) không đụng ghi nhận liều. (6) không đụng engine tương tác, `tests/interaction_scenarios` pass. (7) múi giờ: field mới theo `Asia/Ho_Chi_Minh` như module. Migration theo `wf-db-migration`: file mới, CHECK, index một phần, grant cột hẹp cho `api_role`, `supabase db reset` sạch. |
| Bảo mật | Push không có tên thuốc (`CATALOG_REMOVED_*_TEXT`, `fcm.py` chỉ thêm `data.type`); tên thuốc chỉ nằm trong dòng hộp thư đọc qua PEP. Không SQL ghép chuỗi từ input (tham số hóa; `_TABLE` và `_NEXT_STATUS` là hằng). Server action admin: id kiểm regex, lý do 1–500 ký tự, Next kiểm Origin, backend vẫn chặn non-admin bằng 403 (test). Route restore đi qua `adminRoute` (kiểm Origin, id số dương). Lý do từ chối render qua React (escape). |
| Xử lý lỗi | Job thông báo rollback riêng từng thuốc và thử lại ở lượt sau; lỗi đọc hàng chờ được ném lên cho `tick` ghi. Log chỉ có id thuốc. Điểm yếu: push lỗi bị bỏ (M2). |
| Hiệu năng | Hàng chờ dùng index một phần và `FOR UPDATE SKIP LOCKED`; số đếm admin dùng index `(medication_id, user_id)`. `active_refs` nạp cả tập `source_ref` active vào bộ nhớ mỗi lần đồng bộ (vài chục nghìn dòng, chấp nhận được). `list_removed` đếm và phân trang trên index `medications_removed_idx`. Mỗi thuốc một transaction nên duyệt gỡ hàng trăm thuốc cần nhiều tick (tối đa 50 thuốc mỗi lượt). |
| Chất lượng test | Có cặp đường thành công và từ chối (403, 409, 422, rút consent); test dùng `worker_role` thật nên bắt được lỗi quyền (bug đã sửa ở P22). Test cũ sửa theo bất biến và contract mới, không nới khẳng định (đã đối chiếu từng file ở `05` mục 4). Chưa có integration cho "người bệnh chờ xóa tài khoản thì không nhận" (chỉ có unit, L3). |
| Dễ đọc và nhất quán | Theo pattern hexagonal có sẵn; `medication` không import `consent` nên dùng SQL cho điều kiện chờ xóa (đã ghi trong `04`, xem L4). Ruff trên file đã sửa còn 6 lỗi: 5 lỗi có sẵn ở `schemas.py`/`sql_catalog.py` (baseline `schemas.py` 8 lỗi, `sql_catalog.py` 2 lỗi); riêng `schemas.py:185` quá 100 ký tự cần kiểm xem có phải dòng mới (L5). |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp: unit/architecture chạy lại trong review này `evidence/review-backend-unit.log`: 5 failed, 2775 passed, 1 skipped, đúng số trong `04`; 5 fail là cùng 5 test đã ghi có sẵn. Tích hợp: `test-integration.log` 13 failed, 1637 passed, 162 skipped, 6 errors, `05` ghi đúng, 13+6 fail trùng baseline (`test-integration-baseline.log`). Test của task 28/28 (`test-catalog-removal-verbose.log`). Excel: `testcase_xlsx.py validate` hợp lệ, 25 case (22 Pass, 0 Fail, 3 Pending); mọi AC có test case (AC8 và AC13/AC14 một phần Pending). Mobile: 29 test pass (`test-mobile-catalog-removal.log`). Chưa kiểm lại trong review: `flutter test` toàn bộ và `npm test` admin (tin log `implement-final-*.log`). |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Medium | `01-requirement.md` AC3, `02-contract.md`; code `POST /medications` | M1. AC3 ghi 404 `CATALOG_NOT_FOUND`, nhưng OpenAPI hiện hành và backend trả 422 `catalog_medication_not_found` (404 là `UserMedicationNotFound` khi replay). Test khẳng định 422. | Sửa câu chữ AC3 và `02` ở lần reopen requirement/contract tiếp theo, hoặc người duyệt chấp nhận ngoại lệ ghi trong `05` mục 5b.2. |
| Medium | `notify_catalog_removals.py` `_dispatch` (log `warning` rồi bỏ qua), `record_removal` đánh dấu đã thông báo trước khi gửi | M2. Push chỉ gửi một lần: nếu gửi lỗi (hết hạn khóa 5 giây, FCM lỗi, tiến trình dừng giữa commit và gửi) thì không thử lại vì `removal_notified_at` đã đặt; dòng hộp thư vẫn còn. Một lỗi tạm thời làm mất cảnh báo an toàn thuốc. | Chấp nhận và ghi vào tài liệu vận hành, hoặc cho lượt sau gửi lại các dòng hộp thư chưa đọc không có dấu đã gửi. Cân nhắc mức chấp nhận với Q của sản phẩm. |
| Medium | `catalog/service.py` `run_sync`, `catalog/api.py` `sync_if_due`, `trigger_sync.py` | M3. Một lần đồng bộ `cho_duyet` chặn mọi lần đồng bộ sau của nguồn đó (cả theo lịch lẫn thủ công, 409 `sync_pending_review`) cho tới khi admin quyết. Không có hạn, không nhắc admin ngoài trang "Nhật ký đồng bộ". Nguồn hỏng có thể khiến catalog không cập nhật im lặng. | Hỏi người duyệt: có cần thông báo admin hoặc hạn tự từ chối. Nếu không, ghi vào hướng dẫn vận hành. |
| Medium | `supabase/migrations/20261210120000_worker_catalog_search_key_grant.sql` | M4. Lỗi quyền `worker_role` có từ 2026-10-02 và ảnh hưởng đồng bộ danh mục đã deploy, không chỉ tính năng này. Cấp quyền là sửa lỗi production hiện có, không chỉ phần của task. | Ghi rõ vào mô tả PR và thông báo người triển khai; xác nhận Worker production đã có quyền sau khi áp migration (`SELECT has_function_privilege(...)`). |
| Medium | Excel `Test_Cases.xlsx`, `work/` | M5. `work/` bị `.gitignore:44` bỏ qua nên artifact và evidence phải `git add -f` mới vào commit (các task trước đã có file bị track). File Excel đang ở worktree `docs` chưa commit, nhánh `feat/adhoc-20261210-catalog-withdrawn-warning` từ `origin/main`. | Commit đủ cả hai khi mở PR; ghi vào mô tả PR. |
| Medium | Stash "pre-existing WIP parked for adhoc-20261210-catalog-withdrawn-warning" ở superproject (`stash@{0}`), `.agents` (`stash@{0}`), `docs` (`stash@{0}`) | M6. Thay đổi có sẵn của người dùng (`AGENTS.md`, `07_Final_Docs/`, `DEMO_SCRIPT.md`, `ON_TAP_BAO_VE.md`, `.agents/core.md`, `docs/.../Test_Cases.xlsx` bản cũ) vẫn đang nằm trong stash, chưa trả lại. Stash chung giữa các phiên nên dễ bị `pop` nhầm. | Người dùng chọn lúc nào trả lại, dùng `git stash apply <sha>` thay cho `pop`; không xóa khi chưa kiểm. |
| Low | `supabase/migrations/20261210073807_catalog_removal_status.sql` dòng backfill | L1. Thuốc đã xóa mềm từ trước, có `source`, đều thành `khong_con_trong_nguon`, kể cả thuốc từng rút số đăng ký hoặc admin gỡ. Banner có thể sai lý do tới lần đồng bộ kế tiếp (rút SĐK sẽ tự đúng lại). Không gửi push hồi tố, đúng Q1. | Chấp nhận; ghi vào mô tả PR. |
| Low | `04` mục 6, `scraper-logs/page.tsx` | L2. Lần đầu dùng server action trong admin (nút Duyệt/Từ chối). Hợp lý và an toàn (Origin do Next kiểm, id và lý do kiểm lại), nhưng lệch plan và không có test tự động cho action; chỉ test hàm thuần (`catalog-removal.test.mjs`). Admin chưa chạy thử trên trình duyệt. | Người duyệt chấp nhận lệch plan; kiểm tay trang `/dashboard/scraper-logs` và `/dashboard/removed-medications` trước khi phát hành. |
| Low | `test_catalog_removal_alerts.py` | L3. Không có test tích hợp cho người bệnh đang chờ xóa tài khoản (chỉ unit `test_pending_deletion_patient_skipped`). | Thêm một test tích hợp ở task sau. |
| Low | `sql_medication.py` `active_patients_of` | L4. Lặp điều kiện `consent.is_pending_deletion` bằng SQL vì `medication` không được import `consent`. Hai nơi có thể lệch nhau. | Về lâu dài đưa vào `access.api` hoặc `consent.api` rồi gọi qua port. |
| Low | `schemas.py:185`, `sql_catalog.py:250` | L5. Dòng quá 100 ký tự; `sql_catalog.py:250` có sẵn từ trước task. | Rút gọn `schemas.py:185` nếu là dòng mới. |

## 5. Mô tả PR

Thứ tự merge theo `wf-git`: `api_contract` → `backend` → `frontend` → `docs` → superproject (bump con trỏ). Chưa có commit nào ngoài `api_contract@49e4f47`; mọi PR cần commit và push trước.

**api_contract** · `feat(contract): catalog withdrawn warning and mass-removal review (adhoc-20261210-catalog-withdrawn-warning)`

- Thêm `catalog_status`, `catalog_removed_at` vào `CatalogMedicationSummary` và các schema nhúng nó; thêm `GET /admin/catalog/removed-medications`, `POST /admin/medications/{id}/restore`, `POST /admin/catalog/sync-runs/{id}/approve|reject`, tham số `type` của `GET /notifications`, trạng thái đồng bộ `cho_duyet`/`bi_tu_choi`, loại thông báo `thuoc_bi_go_khoi_danh_muc`.
- Tất cả không phá vỡ tương thích (thêm field và endpoint).

**backend** · `feat(catalog): keep withdrawn medications usable, warn and hold mass removals (adhoc-20261210-catalog-withdrawn-warning)`

- Thuốc bị gỡ khỏi danh mục không còn xóa mềm âm thầm: có `catalog_status` (`rut_so_dang_ky`, `khong_con_trong_nguon`, `admin_go`), giữ lịch và nhắc của người đang dùng, chặn thêm mới (422), vẫn trả cho replay.
- Đồng bộ gỡ nhiều hơn 500 thuốc hoặc 5% thuốc active thì dừng ở `cho_duyet`; admin duyệt hoặc từ chối (kèm lý do).
- Job Worker `catalog_removal_alerts` gửi push chung (không tên thuốc) và dòng hộp thư cho người bệnh và người thân hợp lệ, kiểm lại quyền lúc gửi.
- Admin xem danh sách thuốc bị gỡ kèm số người đang dùng và khôi phục.
- Migration: `20261210073803_catalog_removal_enums.sql`, `20261210073807_catalog_removal_status.sql`, `20261210120000_worker_catalog_search_key_grant.sql` (sửa quyền `worker_role` có từ 2026-10-02, ảnh hưởng cả đồng bộ danh mục hiện hành).
- Kiểm chứng: `pytest tests/unit tests/architecture` 2775 pass (5 fail có sẵn); tích hợp: 28/28 test của task, toàn bộ bộ 13 fail và 6 error trùng baseline `main`; `tests/interaction_scenarios` pass.
- Rủi ro: ngưỡng 500/5% tính cả rút số đăng ký lẫn vắng mặt; push gửi một lần không retry (M2); lần đồng bộ chờ duyệt chặn đồng bộ sau (M3). Triển khai cần chạy migration trước khi bật Worker.

**frontend** · `feat(medication): catalog withdrawn banner and admin review (adhoc-20261210-catalog-withdrawn-warning)`

- Mobile: banner cố định trên thẻ, chi tiết và tủ thuốc (cả sheet của người thân) khi thuốc đang dùng đã bị gỡ; xử lý push `catalog_removed` (foreground, không điều hướng).
- Admin: nút Duyệt/Từ chối trên "Nhật ký đồng bộ" (server action), trang "Thuốc bị gỡ" có lọc lý do, số người bệnh và nút khôi phục.
- Kiểm chứng: 29 test mobile liên quan pass (`evidence/test-mobile-catalog-removal.log`); admin `npm test` 62/62, lint sạch. Chưa kiểm tay trên thiết bị và trình duyệt: AC13, AC14, AC8 (xem `testcases.xlsx` TC-CATRM-23/24/25).
- Lưu ý: nhánh này được tạo từ `origin/main` trong worktree riêng; đừng lẫn với nhánh task `adhoc-20261210-interaction-warning-tts`.

**docs** · `docs(test): add CATRM test cases for catalog withdrawn warning (adhoc-20261210-catalog-withdrawn-warning)`

- Thêm sheet "Thuốc bị gỡ khỏi danh mục" (25 case: 22 Pass, 3 Pending) vào `Test_Cases.xlsx`.

**superproject** · `chore: bump submodules and add task artifacts for catalog withdrawn warning`

- Bump `api_contract`, `backend`, `frontend`, `docs` tới commit đã merge; thêm `work/adhoc-20261210-catalog-withdrawn-warning/` (dùng `git add -f` vì `.gitignore:44`).
- Cách test lại bằng tay (AC13, AC14, AC8): xem 3 test case Pending ở `testcases.xlsx`.

## 6. Ghi chú cho quy trình

- Skill `wf-test` và `wf-testcase` chưa nói rõ khi `testcase_xlsx.py merge` cảnh báo `file đích đang là Fail` mà `Fail` đó do chính lần merge trước của agent tạo ra: ở task này tôi coi là an toàn ghi đè và ghi vào `05`; nên có quy tắc rõ.
- Plan đã khẳng định "`worker_role` đã có UPDATE trên `medications`" mà không kiểm hàm trong index biểu thức. Với task chạm bảng mà Worker ghi, plan nên có bước kiểm quyền bằng chính role Worker (như `test_worker_role_can_mark_removal_notified`).
- `AGENTS.md` ghi lệnh `npx --no-install supabase ...` nhưng máy hiện tại đòi `supabase@3.6.0` chưa tải; làm 162 test tích hợp bị skip lặng lẽ. Cần cách ghi rõ số skip và nguyên nhân trong báo cáo test.
- Stash dùng chung giữa các phiên đã được dùng để cất thay đổi có sẵn (đã ghi nhãn); nên có bước trả lại ở cuối task.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: đọc M1–M6 và chọn xử lý; nếu chấp nhận thì chạy `python .agents/scripts/gate.py approve adhoc-20261210-catalog-withdrawn-warning review`, rồi commit theo mục 5 (agent chỉ commit khi được yêu cầu). Nếu coi M1 là High, reopen requirement. Nên có người hoặc tool khác đọc lại diff, và kiểm tay AC13, AC14, AC8 trên thiết bị.
- Cập nhật lần cuối: 2026-12-10 18:25, Claude Code
