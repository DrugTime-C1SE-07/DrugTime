---
task: adhoc-20261211-catalog-next-status-undefined
title: Backend không import được sau merge fa426ce: mất mã catalog withdrawn-warning
type: bug
severity: Critical
stage: requirement
size: M
contract_change: no
affected: [backend]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 21:09 +0700
content_hash: sha256:017d55f9f0a92cfd
---

# adhoc-20261211-catalog-next-status-undefined · Backend không import được sau merge fa426ce

## 1. Triệu chứng

- Mong đợi: `import drugtime.modules.catalog.repository` chạy được; API khởi động; đồng bộ danh mục theo QD-36 (rút số đăng ký giữ thuốc dùng được, cảnh báo, giữ lại đợt gỡ hàng loạt chờ duyệt).
- Thực tế: `NameError: name '_NEXT_STATUS' is not defined` khi import `catalog/repository.py`. Mọi module import `drugtime.modules.catalog` (tức cả API) đều lỗi; pytest không thu thập được test nào import API.
- Môi trường: local, Python 3.14.3, `backend` ở `main` (631da0f), cũng đúng với `origin/main`.
- Log: `evidence/requirement-repro.log`.

## 2. Tái hiện

| Lệnh / thao tác | Kết quả | Log |
|---|---|---|
| `cd backend && PYTHONPATH=src .venv/Scripts/python.exe -c "import drugtime.modules.catalog.repository"` | `NameError: name '_NEXT_STATUS' is not defined` (repository.py:49) | `evidence/requirement-repro.log` |
| `ruff check src --select F821` | 5 tên không định nghĩa: `_NEXT_STATUS` (3 chỗ), `Mapping` (2 chỗ) | `evidence/requirement-repro.log` |

## 3. Nguyên nhân gốc

- Nguyên nhân gốc: merge `fa426ce` ("Merge branch 'main' into feat/adhoc-20261210-catalog-withdrawn-warning") giải quyết xung đột trong `catalog/repository.py` và `catalog/service.py` bằng cách giữ phiên bản phía `main` (lock advisory, Celery, `soft_delete_missing`) và bỏ các phần của tính năng withdrawn-warning (b73ebd3), nhưng để sót các chỗ dùng chúng.
- Bằng chứng:
  - `git show fa426ce^1:.../repository.py` có `_NEXT_STATUS =`, `fa426ce^2` và `fa426ce` thì không. `git diff fa426ce^1 fa426ce` cho thấy merge xóa đúng khối `_NEXT_STATUS`, import `Mapping`, `is_pending_review`.
  - `repository.py:49,50,52` còn dùng `_NEXT_STATUS`; `:241,:326` còn dùng `Mapping`.
  - `catalog/api.py:202`, `adapters/inbound/http.py:168`, `application/trigger_sync.py:17,23` gọi `is_pending_review` nhưng `CatalogSyncRepository` không còn phương thức này (AttributeError khi chạy, lỗi 14 test).
  - `service.py:90` gọi `repository.soft_delete_missing`, còn `plan_removals`/`exceeds_removal_threshold` được import nhưng không dùng; `apply_removals` (repository.py:240) không còn ai gọi. Tức đường "gỡ hàng loạt chờ duyệt" của QD-36 không chạy.
- Triệu chứng so với gốc: NameError là triệu chứng; gốc là merge làm lệch hai nửa (repository/service) của tính năng.

## 4. Phạm vi ảnh hưởng

- Chỗ khác có cùng mẫu lỗi: `ruff F821` toàn `src` chỉ báo `repository.py` (5 chỗ). Chưa quét lệch kiểu "hàm không còn được gọi" ở file khác trong merge (33 file); cần kiểm ở plan: `catalog/*`, test của catalog, `adherence/application/notify_catalog_removals.py`.
- Test đang fail liên quan catalog khi đã tạm định nghĩa `_NEXT_STATUS` (mô phỏng, `evidence/sim-unit.txt`): `test_admin_catalog_sync.py` 7, `test_catalog_sync_logging.py` 4, `test_catalog_scheduling.py` 1 — lý do: thiếu `is_pending_review`, `trigger_catalog_sync` thiếu tham số `is_pending_review`, fake repository thiếu `soft_delete_missing`.
- 32 test fail khác (`test_contract_*` 29, `test_deletion_lifecycle` 3) có sẵn và không do lỗi này (cùng tập khi có và không có `_NEXT_STATUS`); có thể do `api_contract` lệch con trỏ. Ngoài phạm vi.
- Dữ liệu: không hỏng (API không khởi động nên không chạy sync). Không cần sửa dữ liệu.
- Vùng rủi ro: "Schema" (cột `catalog_status`, `removal_notified_at` đã có migration b73ebd3, không đổi), "Ranh giới module" (không import mới).

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| backend | Có | `catalog/repository.py`, `catalog/service.py`, test catalog. |
| api_contract | Không | Hình dạng API không đổi. |
| frontend, tests, docs | Không | |

## 6. Hướng sửa đề xuất

| Hướng | Đánh đổi |
|---|---|
| A. Chỉ khôi phục tên bị mất (`_NEXT_STATUS`, import `Mapping`, `is_pending_review`) | Nhỏ, API chạy lại. Nhưng `service.py` vẫn gọi `soft_delete_missing` và bỏ `plan_removals`: tính năng gỡ hàng loạt chờ duyệt và cảnh báo vẫn không hoạt động. |
| B. Khôi phục đầy đủ tích hợp b73ebd3 vào `service.py`/`repository.py` trên nền lock và Celery của `main` (dùng `plan_removals`, `apply_removals`, giữ đợt vượt ngưỡng ở `cho_duyet`), cập nhật test fake theo | Đúng ý đồ QD-36, vẫn trong một submodule. Phải đối chiếu kỹ hai nửa nên lớn hơn; cần plan và test. |

Đề xuất: B.

## 7. Thay đổi API contract

- `contract_change`: no
- Lý do: khôi phục lại hành vi đã có trong b73ebd3 và contract hiện hành; không thêm hay đổi endpoint, field, mã lỗi.

## 8. Tiêu chí chấp nhận (gồm test hồi quy)

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given `main` hiện tại, When import `drugtime.modules.catalog.repository` và `drugtime.main` (app), Then không có `NameError`; `ruff check src --select F821` sạch. Test này fail trên code hiện tại. | unit |
| AC2 | Given đồng bộ gặp mục đang `active` và dòng nguồn `rut_so_dang_ky`, When upsert, Then trạng thái theo bảng `_NEXT_STATUS` ban đầu (active giữ active; rút → `rut_so_dang_ky`; `admin_go` giữ; còn lại về `active`). | integration |
| AC3 | Given đợt đồng bộ vượt ngưỡng gỡ hàng loạt, When chạy, Then run ở `cho_duyet`, không gỡ mục nào, và kích hoạt đồng bộ mới bị chặn (`is_pending_review`). | unit + integration |
| AC4 | Given đợt đồng bộ dưới ngưỡng, When chạy, Then các mục biến mất khỏi nguồn được chuyển `khong_con_trong_nguon` qua `apply_removals`. | unit |
| AC5 | Given `trigger_catalog_sync` có tham số `is_pending_review`, When test và adapter gọi, Then không còn `TypeError` ở `test_catalog_scheduling.py`, `test_admin_catalog_sync.py`. | unit |
| AC6 | Given toàn bộ `tests/unit tests/architecture`, When chạy, Then số fail giảm đúng bằng 12 test catalog nêu ở mục 4 và không có test mới fail. | unit |

## 9. Câu hỏi mở

Đã trả lời: Q1 = B, khôi phục đầy đủ tích hợp b73ebd3 trên nền lock và Celery của `main` (người dùng chọn 2026-12-11). Hướng sửa chốt là B ở mục 6.

Q2 [không chặn] Có sửa luôn 32 test fail về contract/deletion (có sẵn, không do lỗi này) không?
- Ảnh hưởng: mở rộng phạm vi sang `api_contract` (con trỏ lệch).
- Lựa chọn: không, tách task riêng / có.
- Giả định mặc định: không.

## 10. Giả định

- Chưa đối chiếu `docs` (QD-36); hành vi lấy từ comment và code của b73ebd3.
- Phía `main` (lock advisory, Celery, `is_lock_held_by_current_session`) được giữ nguyên.

## 11. Phát sinh

Phát hiện khi làm task `adhoc-20261211-family-missed-popup`; task đó không bị chặn vì dùng plugin tạm.

## 12. Size

- `size`: M
- Lý do: một submodule (backend), nhưng chạm module catalog và đồng bộ danh mục nên không xếp S; chưa đổi contract hay schema.

## Bước tiếp theo

- Đang chờ: người duyệt (Q1 đã chọn B; Q2 theo giả định mặc định: không sửa test contract/deletion).
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn requirement của task này trong terminal.
- Cập nhật lần cuối: 2026-12-11, Claude Code
