---
task: adhoc-20261211-catalog-next-status-undefined
stage: review
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 21:46 +0700
content_hash: sha256:ec3f7e68c0d4eb3c
inputs:
  01-requirement.md: sha256:017d55f9f0a92cfd
  03-plan.md: sha256:dd815c1b720867db
  04-impl-notes.md: sha256:86ebee3e5a32dad0
  05-test-report.md: sha256:846e879188baf1f2
---

# adhoc-20261211-catalog-next-status-undefined · Review

## 1. Kết luận

Đạt, kèm lưu ý. 0 Critical, 0 High, 0 Medium, 3 Low. Review do subagent `code-reviewer` (đọc diff và yêu cầu trước, chưa đọc `04`, `05`), tôi đối chiếu lại với log. Hạn chế: reviewer không đọc nguyên văn AC (hook chặn), nên đối chiếu AC theo mô tả task và b73ebd3; không chạy `ruff`.

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| backend | `git -C backend diff -- src/drugtime/modules/catalog tests/unit/test_catalog_*.py tests/unit/test_admin_catalog_sync.py` (chưa commit; chỉ file catalog, bỏ file adherence/fcm của task khác) |
| docs | `git -C docs diff -- "Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx"` (file nhị phân do script sinh) |

Kết quả `scope.py --stage implement`: mọi file catalog `[OK]`; `[NGOÀI]` còn lại là file của task `adhoc-20261211-family-missed-popup`, `.gitignore`, `AGENTS.md` (không thuộc task này).

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | Đạt. `_NEXT_STATUS` (repository.py:38-43) giống từng dòng b73ebd3; `Mapping` (:5); `is_pending_review` (:116) giống b73ebd3; luồng QD-36 trong `run_sync` đúng thứ tự (fencing → `active_refs` → upsert → `plan_removals` → map → ngưỡng → `finish_run_pending` hoặc `apply_removals`+`finish_run`). |
| Phạm vi | Đạt; chỉ file trong bảng của plan (thêm `test_catalog_scheduling.py` đã liệt kê "nếu cần"). |
| Contract | Không đổi (`contract_change: no`); chỉ khôi phục hành vi sẵn có. |
| Bất biến kiến trúc | Không chạm bất biến nào; không import mới giữa module (architecture test pass). |
| Bảo mật | Không có secret; SQL không ghép chuỗi từ dữ liệu ngoài (`_NEXT_STATUS` là hằng, giá trị qua tham số). |
| Xử lý lỗi | Không nuốt lỗi; `apply_removals` và `finish_run` cùng transaction với upsert nên lỗi giữa chừng thì rollback, không gỡ nửa chừng. |
| Hiệu năng | `active_refs` nạp toàn bộ ref active vào bộ nhớ, giống bản gốc; chấp nhận. |
| Chất lượng test | Có ý nghĩa, không nới assert; còn thiếu vài đường (Low 2). |
| Dễ đọc và nhất quán | Theo pattern có sẵn; xem Low 3. |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp: unit 2812 pass/32 fail (`implement-final-backend.log`), tích hợp catalog 20 pass (`implement-P6.log`), tích hợp đầy đủ 1645 pass/28 fail/6 error (`test-integration.log`), spec Excel hợp lệ 9 Pass. Báo cáo nêu rõ 34 mục fail chưa có baseline. |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Low | `catalog/service.py` ~95-104 | Fencing chỉ kiểm một lần ở đầu transaction, không kiểm lại trước `apply_removals`/`finish_run`. Cùng transaction và chỉ commit ở cuối nên rủi ro hẹp, giống cách `main` xử lý upsert. | Không cần sửa trong task này; hoặc kiểm lại fencing trước `apply_removals`. |
| Low | `tests/unit/test_catalog_sync_logging.py` | Chưa có test cho: `report.total > 0` thì `present=None` và không gỡ theo vắng mặt; gỡ do `withdrawn` không do vắng mặt; mất lock thì `active_refs` không được gọi. | Thêm 1-2 test nhỏ trên `_ActiveRefsRepository`. |
| Low | `catalog/repository.py` ~31 | Chỉ một dòng trống giữa `catalog_sync_lock_key` và khối comment `_NEXT_STATUS`. Ruff check trên file này sạch (đã chạy ở implement); `ruff format` báo cả file chưa format nhưng bản gốc cũng vậy. | Không sửa để giữ diff gọn; format cả file ở task riêng. |
| Ghi chú | toàn bộ | Đúng của SQL `CASE`/upsert thật chỉ được bảo đảm bằng việc chuỗi giống b73ebd3 và test tích hợp catalog (20 pass trên DB không sạch); chưa chạy trên DB sạch. | Chạy lại tích hợp sau `supabase db reset` trước khi merge. |

## 5. Mô tả PR

**backend** — `fix(catalog): restore QD-36 removal flow lost in merge fa426ce` (nhánh `fix/adhoc-20261211-catalog-next-status-undefined`)
- Task: `adhoc-20261211-catalog-next-status-undefined`. Sau merge fa426ce, `catalog/repository.py` thiếu `_NEXT_STATUS`, `Mapping`, `is_pending_review`, nên backend không import được. `service.py` còn gọi `soft_delete_missing` đã mất và bỏ luồng ngưỡng gỡ hàng loạt.
- Thay đổi: khôi phục ba thứ trên; `run_sync` dùng lại `active_refs` → `plan_removals` → ngưỡng → `finish_run_pending` hoặc `apply_removals`+`finish_run`, giữ nguyên lock/fencing/recovery. Test: thêm `test_catalog_imports.py`, sửa fake có lock, thêm 2 test nhánh có lock, sửa test trigger và scheduling.
- Chứng minh: AC1 `test_catalog_imports.py`; AC2–AC4 tích hợp `test_catalog_removal_sync.py`, `test_catalog_removal_review.py` và unit `test_run_sync_with_lock_*`; AC5 `test_admin_catalog_sync.py`, `test_catalog_scheduling.py`. Unit: 12 test catalog được sửa, 0 test mới fail; 32 fail còn lại có sẵn (contract, deletion).
- Test lại tay: không có AC `manual`.
- Rủi ro: tích hợp đầy đủ còn 34 fail/error ngoài phạm vi, chưa có baseline; DB local không sạch.

**docs** — `test(testcase-book): add catalog sync QD-36 cases to Test_Cases.xlsx` (nhánh cùng tên task): thêm sheet `Catalog sync QD-36` (9 test case, 9 Pass).

**superproject** — `chore: bump backend and docs, add task artifacts (adhoc-20261211-catalog-next-status-undefined)`: bump con trỏ `backend`, `docs` và `work/adhoc-20261211-catalog-next-status-undefined/`.

Thứ tự merge: backend → docs → superproject (bump sau khi hai PR kia merge). Lưu ý: `backend` đang chung working tree với task `adhoc-20261211-family-missed-popup`; khi commit chỉ `git add` các file catalog của task này.

## 6. Ghi chú cho quy trình

- Hook chặn việc subagent đọc `01`/`03` nên review độc lập không có AC nguyên văn; cân nhắc cho phép đọc `work/<task-id>/01-*.md`, `03-*.md` trong giai đoạn review.
- Hai task cùng sửa `backend` trên một working tree nên khó tách commit; nên dùng worktree hoặc nhánh riêng ngay từ đầu.
- `main` của backend hỏng sẵn sau merge không có test CI bắt được; nên có kiểm import (`ruff F821` hoặc test import) trong CI.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy lệnh duyệt giai đoạn review của task này trong terminal; sau đó commit theo `wf-git` (chọn file theo task) rồi mở PR theo mục 5.
- Cập nhật lần cuối: 2026-12-11, Claude Code
