---
task: adhoc-20261211-catalog-next-status-undefined
stage: implement
owner: Ngọc Việt
started_at: 2026-12-11 22:00
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 21:26 +0700
content_hash: sha256:86ebee3e5a32dad0
inputs:
  01-requirement.md: sha256:017d55f9f0a92cfd
  03-plan.md: sha256:dd815c1b720867db
---

# adhoc-20261211-catalog-next-status-undefined · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `pytest tests/unit/test_catalog_imports.py` fail đúng `NameError: _NEXT_STATUS` trước khi sửa | `evidence/implement-P1.log` |
| P2 | xong | 3 test import pass; `ruff check src --select F821` sạch | `evidence/implement-P2.log` |
| P3 | xong | 4 test feature-side fail trước (`implement-P3-before.log`), sau sửa `service.py` + fake: 25 pass, gồm 2 test mới nhánh có lock (chờ duyệt, gỡ dưới ngưỡng) | `evidence/implement-P3.log` |
| P4 | xong | `test_admin_catalog_sync.py` + `test_catalog_scheduling.py` + logging + imports: 47 pass | `evidence/implement-P4.log` |
| P5 | xong | `pytest tests/unit tests/architecture`: 2812 pass, 32 fail; so với mô phỏng trước: 12 test catalog được sửa, 0 test mới fail | `evidence/implement-final-backend.log`, `final-failed.txt` |
| P6 | xong | 5 file tích hợp catalog: 20 pass (sau khi áp 2 migration còn thiếu vào DB local) | `evidence/implement-P6.log` |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| backend | `fix/adhoc-20261211-catalog-next-status-undefined` | `src/drugtime/modules/catalog/repository.py`, `src/drugtime/modules/catalog/service.py`, `tests/unit/test_catalog_imports.py` (mới), `tests/unit/test_catalog_sync_logging.py`, `tests/unit/test_admin_catalog_sync.py`, `tests/unit/test_catalog_scheduling.py` |

Kết quả `python .agents/scripts/scope.py adhoc-20261211-catalog-next-status-undefined --stage implement`: mọi file catalog `[OK]`; các dòng `[NGOÀI]` còn lại là file của task `adhoc-20261211-family-missed-popup` (cùng working tree backend) và `.gitignore`, `AGENTS.md` sửa từ trước — log: `evidence/implement-scope.log`

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả | Log |
|---|---|---|---|
| backend | `.venv/Scripts/python.exe -m pytest tests/unit tests/architecture` | 2812 pass, 32 fail (có sẵn: `test_contract_*` 29, `test_deletion_lifecycle` 3), 1 skip | `evidence/implement-final-backend.log` |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test (size M).

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- Hướng B: `service.py` dùng lại `active_refs`, `plan_removals`, `exceeds_removal_threshold`, `finish_run_pending`, `apply_removals` như b73ebd3, trên nền lock/fencing/recovery của `main`; bỏ `soft_delete_missing` (không còn định nghĩa).
- `repository.py`: khôi phục `_NEXT_STATUS` (kèm comment QD-36), import `Mapping`, `is_pending_review`.
- AC: AC1 (test import), AC2 (bảng `_NEXT_STATUS`: test cấu trúc; kiểm hành vi cần tích hợp), AC3 và AC4 (unit nhánh có lock và không lock), AC5 (test `trigger_catalog_sync`, scheduling), AC6 (so sánh trong P5).
- `ruff format --check` báo `repository.py` và `test_catalog_sync_logging.py` chưa format, nhưng bản gốc ở HEAD cũng vậy; không format lại để diff gọn.
- Backend đang chung working tree với task `adhoc-20261211-family-missed-popup` (4 file chưa commit); khi commit phải chọn file theo từng task.

## 6. Phát sinh

1. DB local thiếu 2 migration (`20261209223800_auth_sessions.sql`, `20261210104300_catalog_sync_worker_grants_and_recovery.sql`); người dùng đã áp từng file bằng `docker exec psql` (không qua `supabase db reset`, CLI chưa cài) nên `schema_migrations` không ghi hai bản này.
2. 32 test contract/deletion fail sẵn, ngoài phạm vi (Q2 của `01`).

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn implement trong terminal.
- Cập nhật lần cuối: 2026-12-11, Claude Code
