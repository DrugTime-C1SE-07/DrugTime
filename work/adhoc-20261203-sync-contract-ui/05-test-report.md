---
task: adhoc-20261203-sync-contract-ui
stage: test
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-03 08:30 +0700
content_hash: sha256:3de4984416600732
inputs:
  01-requirement.md: sha256:647ec29103a79fd5
  02-contract.md: sha256:0a09534b10b19899
  03-plan.md: sha256:fcc407b5192cc17b
  04-impl-notes.md: sha256:f3d27430052a5591
---

# adhoc-20261203-sync-contract-ui · Test tích hợp

## 1. Môi trường

- Lệnh chuẩn bị (reset DB, khởi động service): Chưa chạy được `supabase start` / `supabase db reset` vì CLI `supabase` không có trên `PATH`, Docker daemon chưa chạy và cổng PostgreSQL local `127.0.0.1:54322` chưa mở.
- Nhánh của vùng test tích hợp (`backend`): `feat/adhoc-20261203-sync-contract-ui` (tạo từ `origin/main` `29d2777`).

## 2. Kết quả theo tiêu chí chấp nhận

| AC | Test | Kết quả |
|---|---|---|
| AC2 | `test_admin_triggers_catalog_sync_returns_202__AC2`, `test_non_admin_and_revoked_admin_receive_403__AC2` (`backend/tests/integration/test_catalog_sync_trigger_api.py`) | **skipped** (Supabase local chưa chạy — xem §6) |
| AC3 | `test_trigger_sync_returns_409_when_run_is_dang_chay__AC3` (`backend/tests/integration/test_catalog_sync_trigger_api.py`) | **skipped** (Supabase local chưa chạy — xem §6) |
| AC4 | `test_admin_lists_filtered_paginated_history__AC7`, `test_history_requires_admin_and_valid_query__AC8` (`backend/tests/integration/test_catalog_sync_history.py`) | **skipped** (Supabase local chưa chạy — xem §6) |
| AC1, AC4–AC9 | Đã phủ ở mức unit / widget / UI audit trong Stage 4 | **pass** (Stage 4: `04-impl-notes.md`) |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Phân quyền Admin (`401`/`403`) và rút quyền (`system_role='user'`) có hiệu lực ngay ở request kế tiếp | `test_non_admin_and_revoked_admin_receive_403__AC2` (`test_catalog_sync_trigger_api.py`) | **skipped** (chờ Supabase local; đã viết xong và thu thập hợp lệ) |
| Tránh trùng lặp tác vụ đang chạy (`409 sync_already_running`) | `test_trigger_sync_returns_409_when_run_is_dang_chay__AC3` (`test_catalog_sync_trigger_api.py`) | **skipped** (chờ Supabase local; đã viết xong và thu thập hợp lệ) |

## 4. Toàn bộ bộ test tích hợp

- Lệnh:
  - `cd backend && .\.venv\Scripts\python.exe -m pytest tests/integration/test_catalog_sync_trigger_api.py tests/integration/test_catalog_sync_history.py -v`
  - `cd backend && .\.venv\Scripts\python.exe -m pytest tests/integration -q`
- Kết quả: **7 skipped** (3.77s) cho 2 file catalog sync; **1779 skipped, 0 passed, 0 failed** (11.81s) cho toàn bộ `tests/integration` (môi trường DB local chưa bật).
- Log: `evidence/test-integration.log`
- `scope.py --stage test`: **1 file Stage 5 (`backend/tests/integration/test_catalog_sync_trigger_api.py`) `[OK]`**; 31 mục `[NGOÀI]` gồm 27 file hợp lệ từ Stage 2 & Stage 4 chưa commit trên nhánh task và 4 file có sẵn của workspace (`Team1_DTU.zip`, 3 file trong `docs/`) — log: `evidence/test-scope.log`.

## 5. Bộ test case Excel

- Spec: `testcases.json` · File task: `testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (**chưa chạy `merge`**, xem §7)
- Log: `evidence/testcase-xlsx.log` (`validate` và `build` exit 0)

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Đồng bộ danh mục & Admin Topbar (`CATSYNC`) | 12 | 10 | 0 | 2 |
| Đồng bộ OpenAPI Contract (`OPENAPI`) | 3 | 3 | 0 | 0 |
| Ẩn placeholder Mobile UI (`MOBUI8`) | 7 | 6 | 0 | 1 |
| **Tổng** | **22** | **19** | **0** | **3** |

- Test case `Pending` cần người chạy:
  - `TC-CATSYNC-11`: Integration DB thật cho `POST /admin/catalog/sync` (`202`, `409`, rút quyền Admin `403`) — chờ `supabase start && supabase db reset && pytest tests/integration`.
  - `TC-CATSYNC-12`: Kiểm thử thủ công Admin Web Topbar trên trình duyệt thật (hiển thị trạng thái sync thật + toast 202/409).
  - `TC-MOBUI8-07`: Kiểm thử trực quan 5 màn hình Mobile trên thiết bị thật ở scale 1.0x và 1.3x.
- Bug đã ghi vào Bug Report: Không có (`0 Fail`).

## 5b. Lỗi sản phẩm tìm thấy

Không có.

## 6. Test không ổn định hoặc bị skip

- Toàn bộ **1779 test** trong `backend/tests/integration` bị skip tự động bởi fixture `admin_engine` (`backend/tests/integration/conftest.py:52`: `Local Supabase is not running; run supabase start`) do Docker Desktop chưa chạy, `supabase` CLI chưa có trên `PATH` và cổng `127.0.0.1:54322` không mở.

## 7. Phát sinh

- **Chưa chạy `testcase_xlsx.py merge` vào `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`**: Submodule `docs` hiện đang đứng ở nhánh `feat/adhoc-20261202-ui-flows-and-landing` (đã merge vào `origin/main` `320fee4`) và có sửa đổi chưa commit không phải của task này (`Product-and-Sprint-backlog-DrugTime.xlsx` kèm file khóa Excel `~$Product-and-Sprint-backlog-DrugTime.xlsx`, và `DrugTime_Architecture.docx`). Theo `wf-git`, agent dừng trước khi sửa/chuyển nhánh trong `docs` để hỏi người dùng quyết định.
- **`scope.py --stage test`**: Ghi nhận 27 file của Stage 2 (`api_contract`) và Stage 4 (`backend`, `frontend`) là `[NGOÀI]` do cùng nằm chưa commit trên nhánh `feat/adhoc-20261203-sync-contract-ui` (sẽ sạch khi bước review/PR và commit theo `wf-git`), cùng 4 file có sẵn từ trước của workspace.

## Bước tiếp theo

- Đang chờ: Người dùng quyết định 2 điểm ở mục §6/§7:
  1. Có bật Docker/Supabase local để chạy lại `pytest tests/integration` ngay hay giữ kết quả skip có lý do ở §6.
  2. Có muốn gộp `testcases.xlsx` vào `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (và xử lý nhánh `docs` có file sửa dở như thế nào) hay giữ `work/adhoc-20261203-sync-contract-ui/testcases.xlsx`.
- Việc cần làm: Sau khi xử lý (hoặc xác nhận bỏ qua 2 mục môi trường trên), người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261203-sync-contract-ui test` rồi chuyển sang Stage 6 (`review`).
- Cập nhật lần cuối: 2026-12-03 08:06, Antigravity
