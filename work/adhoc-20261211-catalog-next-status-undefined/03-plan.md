---
task: adhoc-20261211-catalog-next-status-undefined
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 21:13 +0700
content_hash: sha256:dd815c1b720867db
inputs:
  01-requirement.md: sha256:017d55f9f0a92cfd
---

# adhoc-20261211-catalog-next-status-undefined · Plan

## 1. Giải pháp

So `catalog/` giữa b73ebd3 (tính năng) và HEAD (sau merge fa426ce) cho thấy phạm vi mất mát hẹp hơn dự đoán:

- `repository.py` HEAD đã có `active_refs`, `apply_removals`, `finish_run_pending`, lock advisory, `recover_and_start_run`. **Chỉ thiếu**: `_NEXT_STATUS` (+ comment), import `Mapping`, phương thức `is_pending_review`.
- `service.py` HEAD là bản phía `main`: gọi `soft_delete_missing` (không còn trong repository) và bỏ `active_refs`, `plan_removals`, `exceeds_removal_threshold`, `finish_run_pending`.
- `api.py`, `adapters/inbound/http.py`, `application/trigger_sync.py`, `domain/removal_plan.py` đã đúng b73ebd3, không đụng.

Việc làm (hướng B):

1. `repository.py`: khôi phục `_NEXT_STATUS` và comment đúng như b73ebd3, thêm lại `from collections.abc import Iterable, Mapping`, thêm lại `is_pending_review` (SELECT EXISTS … status='cho_duyet').
2. `service.py`: trong khối ghi (sau kiểm fencing lock), đọc `active_refs` trước upsert; sau upsert tính `removals = plan_removals(active_refs, withdrawn_refs, present)` với `present` chỉ khi `report.total == 0`; `map_ingredients`; nếu `exceeds_removal_threshold(len(removals), len(active_refs))` thì `finish_run_pending(... removals=removals ...)`, ngược lại `apply_removals` + `finish_run`. Giữ nguyên toàn bộ phần lock, recovery, fencing, `fail_run` của `main`. Bỏ gọi `soft_delete_missing`.
3. Test: fake repository có lock (`test_catalog_sync_logging.py`) đổi `soft_delete_missing` thành `active_refs`/`apply_removals`/`finish_run_pending`; test `trigger_catalog_sync` của `test_admin_catalog_sync.py` truyền `is_pending_review`; thêm test hồi quy import và test nhánh tích hợp lock + removal.

Lý do không viết lại `soft_delete_missing`: nó là đường của `main` trước tính năng, ngược QD-36 (xóa mềm thẳng, không có cổng chờ duyệt). Giữ `apply_removals` đã có.

Bất biến: không chạm health data, `access_logs`, ranh giới module (không import mới); không đổi schema.

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `git diff fa426ce^1 fa426ce -- catalog/repository.py` | Merge xóa `_NEXT_STATUS`, import `Mapping`, `is_pending_review`; thêm lock key, `recover_and_start_run`. |
| `git show b73ebd3:catalog/service.py` | Luồng chuẩn: `active_refs` → upsert → `plan_removals` → map → threshold → `finish_run_pending` hoặc `apply_removals`+`finish_run`. |
| `catalog/service.py` (HEAD) | Có lock, fencing, `recover_and_start_run`, `fail_run` kiểm lock; gọi `soft_delete_missing` đã mất. |
| `catalog/repository.py` (HEAD) | Danh sách phương thức: đã có `active_refs`, `apply_removals`, `finish_run_pending`. |
| `ruff check src --select F821` | Chỉ `repository.py`: `_NEXT_STATUS` ×3, `Mapping` ×2. |
| `tests/unit/test_catalog_sync_logging.py:330-412` | Fake có lock thiếu `active_refs`, `apply_removals`, `finish_run_pending`; có `soft_delete_missing`. |
| `tests/unit/test_admin_catalog_sync.py:100-140` | Monkeypatch `is_pending_review`; gọi `trigger_catalog_sync` thiếu `is_pending_review`. |
| `tests/integration/test_catalog_removal_sync.py`, `test_catalog_removal_admin.py` | Phủ trạng thái theo lý do (AC2), gỡ lặp, admin_go. |

Quyết định nghiệp vụ áp dụng: QD-36 (chưa đối chiếu `docs`; lấy từ comment và code của b73ebd3, như `01`). Trạng thái nguồn: không rõ, ghi là giả định.

| Quy tắc (QD-36) | AC | Bước | Test |
|---|---|---|---|
| Bảng chuyển trạng thái `_NEXT_STATUS` (active giữ; dòng rút → `rut_so_dang_ky`; `admin_go` giữ; còn lại về `active`) | AC2 | P2 | `test_catalog_removal_sync.py::test_status_by_reason__AC2`, `test_admin_removed_not_restored_by_sync__AC5` |
| Đợt gỡ vượt ngưỡng chờ duyệt, chặn kích hoạt mới | AC3 | P3, P4 | unit mới + `trigger_sync` |
| Dưới ngưỡng thì áp dụng ngay | AC4 | P3 | unit mới |

## 3. File sẽ thay đổi (ranh giới phạm vi)

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| backend | `src/drugtime/modules/catalog/repository.py` | sửa | Khôi phục `_NEXT_STATUS`, `Mapping`, `is_pending_review`. |
| backend | `src/drugtime/modules/catalog/service.py` | sửa | Thay `soft_delete_missing` bằng luồng `plan_removals`/ngưỡng/`apply_removals`/`finish_run_pending`. |
| backend | `tests/unit/test_catalog_imports.py` | thêm | Hồi quy import và không còn tên không định nghĩa (AC1). |
| backend | `tests/unit/test_catalog_sync_logging.py` | sửa | Cập nhật fake có lock, thêm test nhánh removal (AC3, AC4). |
| backend | `tests/unit/test_admin_catalog_sync.py` | sửa | Truyền `is_pending_review` (AC5). |
| backend | `tests/unit/test_catalog_scheduling.py` | sửa | Chỉ nếu sau P2 test này còn fail (AC5). |

## 4. Checklist

- [ ] P1 [backend] Viết test hồi quy `test_catalog_imports.py`: import `catalog.repository`, `catalog.service`, app; chạy `ruff check src --select F821` qua subprocess hoặc `compileall`+kiểm tên; xác nhận fail đúng `NameError` — file: `tests/unit/test_catalog_imports.py` — AC: AC1 — xong khi: test fail đúng như mô tả, log `evidence/implement-P1.log`.
- [ ] P2 [backend] Khôi phục `_NEXT_STATUS` (kèm comment QD-36), `Mapping`, `is_pending_review` trong repository — file: `src/drugtime/modules/catalog/repository.py` — AC: AC1, AC2, AC3 — xong khi: test P1 pass, `ruff check src --select F821` sạch.
- [ ] P3 [backend] Viết test fail trước rồi sửa `service.py`: bỏ `soft_delete_missing`, thêm `active_refs`, `plan_removals`, ngưỡng, `finish_run_pending`/`apply_removals`+`finish_run`, giữ lock/fencing; cập nhật fake có lock — file: `service.py`, `tests/unit/test_catalog_sync_logging.py` — AC: AC3, AC4 — xong khi: các test catalog logging pass, gồm nhánh vượt ngưỡng và dưới ngưỡng, fencing mất lock vẫn không ghi.
- [ ] P4 [backend] Sửa test `trigger_catalog_sync` truyền `is_pending_review` và thêm trường hợp `is_pending_review=True` trả Conflict — file: `tests/unit/test_admin_catalog_sync.py`, `tests/unit/test_catalog_scheduling.py` (nếu cần) — AC: AC3, AC5 — xong khi: các test trong hai file pass.
- [ ] P5 [backend] Chạy `pytest tests/unit tests/architecture` và so với danh sách fail trước (`work/.../evidence/sim-failed.txt`): giảm đúng 12 test catalog, không có test mới fail; `ruff` trên file đã sửa — AC: AC6 — xong khi: so sánh nêu trong `04-impl-notes.md`.
- [ ] P6 [backend] Chạy tích hợp `tests/integration/test_catalog_removal_sync.py test_catalog_removal_admin.py test_catalog_sync_scheduling.py test_catalog_sync_logging.py` — AC: AC2, AC3 — xong khi: không có test mới fail so với trước khi sửa.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `test_catalog_modules_import_without_name_errors` | AC1 | backend |
| `test_next_status_defined_with_four_cases` (khớp bảng QD-36) | AC2 | backend |
| `test_sync_over_threshold_marks_run_pending_and_removes_nothing` | AC3 | backend |
| `test_sync_under_threshold_applies_removals` | AC4 | backend |
| `test_sync_lock_lost_before_write_skips_removal_plan` | AC3, AC4 (không hồi quy fencing) | backend |
| `test_trigger_conflict_when_pending_review` | AC3, AC5 | backend |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| Hiện có `test_status_by_reason__AC2`, `test_admin_removed_not_restored_by_sync__AC5` | AC2 | Chạy lại trong `tests/integration/test_catalog_removal_sync.py`; cần Postgres local. |
| Hiện có `test_catalog_sync_scheduling.py` | không hồi quy lock | Chạy lại. |

## 6. Migration

Không có. Cột `catalog_status`, `removal_notified_at` đã có từ b73ebd3.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| (superproject) | `fix/adhoc-20261211-catalog-next-status-undefined` |
| backend | `fix/adhoc-20261211-catalog-next-status-undefined` (tách từ `main`, không từ nhánh missed-popup) |

## 8. Rủi ro

- Nhánh backend đang là `feat/adhoc-20261211-family-missed-popup` với thay đổi chưa commit; phải commit hoặc stash trước khi chuyển nhánh để không lẫn thay đổi (theo `wf-git`).
- Ghép ngưỡng gỡ với luồng lock/fencing: nếu thứ tự sai thì có thể gỡ khi đã mất lock. Giảm thiểu bằng test fencing (P3) và giữ kiểm fencing trước mọi lần ghi.
- `plan_removals`/`exceeds_removal_threshold` quyết định dữ liệu thuốc của bệnh nhân (gỡ khỏi danh mục): sai ngưỡng ảnh hưởng thật. Chỉ dùng lại hàm domain đã có test; không đổi.
- Test integration có thể fail vì môi trường (401 như trước); so sánh trước và sau thay vì chờ xanh toàn bộ.
- 32 test contract/deletion tiếp tục fail (ngoài phạm vi, Q2 của `01`).

## 9. Câu hỏi mở

Không có.

## 10. Phát sinh

Không có.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn plan của task này trong terminal.
- Cập nhật lần cuối: 2026-12-11, Claude Code
