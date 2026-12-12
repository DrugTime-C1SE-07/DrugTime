---
task: 3.23-adherence-early-confirmation
stage: plan
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-10 17:44 +0700
content_hash: sha256:c1ab54f82f278e91
inputs:
  01-requirement.md: sha256:b7b9a8564bf3de2c
  02-contract.md: sha256:ac72dbb05b4501d9
---

# 3.23-adherence-early-confirmation · Plan

## 1. Giải pháp

### Luồng dữ liệu & thay đổi

1. **Backend SQL (`sql_adherence.py::_HISTORY`)**:
   - Giữ nguyên CTE `generated` với điều kiện `AND occ.scheduled_at <= :as_of` để không sinh liều tương lai chưa xác nhận.
   - Mở rộng CTE `recorded` từ `AND dl.scheduled_at <= :as_of` thành:
     ```sql
     AND (
         dl.scheduled_at <= :as_of
         OR (dl.status IN ('da_uong', 'uong_tre') AND dl.taken_at IS NOT NULL)
     )
     ```
   - Khoảng thời gian `dl.scheduled_at >= :start_at AND dl.scheduled_at < :end_at` giữ nguyên nên liều xác nhận sớm xuyên nửa đêm (thuộc ngày `T+1`) không lọt vào truy vấn ngày `T`. Truy vấn vẫn hoàn toàn chỉ đọc (không `INSERT/UPDATE/DELETE`).
2. **Backend Domain (`domain/history.py::build_history`)**:
   - Đổi điều kiện lọc dòng từ `row.scheduled_at <= as_of` thành:
     ```python
     row.scheduled_at <= as_of or row.status in (DoseStatus.TAKEN, DoseStatus.LATE)
     ```
     kết hợp với điều kiện ngày `period.start <= row.scheduled_at.astimezone(VIETNAM).date() <= period.end`.
   - Khi `row.status in (DoseStatus.TAKEN, DoseStatus.LATE)`, `dose_view` tiếp tục kiểm tra bắt buộc `row.taken_at is not None` (nếu thiếu sẽ raise `ValueError("confirmed_dose_missing_timestamp")` thay vì đếm sai).
   - `summarize` giữ nguyên công thức `counted = taken + late + missed`, `total = counted + pending + unverified`, `adherence_rate = round_half_up(100 * (taken + late) / counted, 2)`.
3. **PEP / Bảo mật dữ liệu sức khỏe (`wf-health-endpoint`)**:
   - `history_http.py` và `get_adherence_history.py` giữ nguyên thứ tự `authorize_history (PEP: resolve_access → Consent Guard → Access Log Writer) → reader.read → build_history`, `Cache-Control: no-store`, không cache quyền, route đã đăng ký `openapi_extra={"x-health-scope": "lich_su_tuan_thu", "x-health-audit-self": True}`.
4. **Frontend Mobile (`frontend/mobile`)**:
   - `AdherenceHistoryApiMapper.parse`: chỉ coi `dose.scheduledAt.isAfter(asOf)` là invalid khi liều **không phải** đã xác nhận hợp lệ (`!(dose.status == HistoryDoseStatus.taken || dose.status == HistoryDoseStatus.late) || dose.statusSource != 'recorded' || dose.takenAt == null`).
   - `adherence_month_screen.dart`: tính `remaining` chỉ đếm các liều `dose.scheduledAt.isAfter(controller.history!.asOf)` có trạng thái **chưa xác nhận** (`dose.status != HistoryDoseStatus.taken && dose.status != HistoryDoseStatus.late`).

### Lý do chọn cách này

- Lọc chặt cả ở SQL (`recorded`) lẫn domain (`build_history`) thay vì chỉ lọc ở domain giúp DB không kéo bản ghi `bo_lo` tương lai bất thường lên ứng dụng, đồng thời tầng domain vẫn độc lập và tự bảo vệ khi test với dữ liệu giả.
- Không thêm query parameter hay endpoint mới; giữ nguyên wire schema `AdherenceHistoryResponse` và ranh giới module hiện có (không thêm import chéo module).

## Quyết định nghiệp vụ áp dụng

| Nguồn & mã | Quy tắc cụ thể | Trạng thái | AC | Bước | Test |
|---|---|---|---|---|---|
| `drugtime_quyet_dinh_theo_chuc_nang.md` mục 4 · `QD-01`, `QD-03` | Cho xác nhận sớm tối đa 30 phút (`−30 ≤ Δ ≤ 30` → `da_uong`); xuất hiện ngay trên `GET /adherence` | ✅ | AC1, AC2, AC4 | P1, P2, P3, P6 | `test_early_confirmed_included_immediately_both_group_bys`, `test_early_confirmation_counts_immediately_and_boundaries__AC1_AC2_AC4` |
| `drugtime_quyet_dinh_theo_chuc_nang.md` mục 4 · `QD-02`; mục 3 · `C-10` | Mốc ngày theo `scheduled_at` và múi giờ `Asia/Ho_Chi_Minh` | ✅ / ☑️ | AC5 | P1, P2, P3, P6 | `test_early_confirmation_across_midnight_stays_in_scheduled_date`, `test_early_confirmation_across_midnight__AC5` |
| `drugtime_quyet_dinh_theo_chuc_nang.md` mục 12 · `QD-42` | Liều chưa xác nhận / `bo_lo` tương lai không vào lịch sử và mẫu số | ✅ | AC2, AC3 | P1, P2, P3, P6 | `test_future_unconfirmed_and_future_missed_excluded`, `test_future_missed_row_excluded__AC3` |
| `drugtime_quyet_dinh_theo_chuc_nang.md` mục 9 · `QD-33`, `CS-01`, `CS-04` | PEP, 403 khi thiếu/rút quyền, audit fail-closed `allowed`/`denied` | ✅ / ⏳ | AC6 | P6 | `test_early_confirmation_respects_pep_and_revocation__AC6` + toàn bộ `test_adherence_history_access.py` |
| `02-contract.md` (`GET /adherence`) | Client mobile parse hợp lệ liều xác nhận sớm `scheduled_at > as_of`, từ chối liều tương lai chưa xác nhận | approved | AC7 | P4, P5 | `adherence_history_api_mapper_test.dart`, `adherence_month_screen_test.dart` |

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (mục 3, 4, 9, 12) | Xác nhận `QD-01` (✅, sớm 30p), `QD-02` (✅, mốc `scheduled_at`), `QD-03` (✅, trạng thái), `C-10` (☑️, `Asia/Ho_Chi_Minh`), `QD-33` (✅) / `CS-01`, `CS-04` (⏳, PEP & audit), `QD-42` (✅, mẫu số). |
| `api_contract/openapi.json` (`paths./adherence.get`) | Đã cập nhật ở giai đoạn `contract` với quy tắc xác nhận sớm và ví dụ `family_early_confirmed`. |
| `backend/src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py` | `_HISTORY` có CTE `generated` (dòng 74) và `recorded` (dòng 80) đều lọc `<= :as_of`. |
| `backend/src/drugtime/modules/adherence/domain/history.py` | `build_history` (dòng 172) lọc `row.scheduled_at <= as_of`; `dose_view` (dòng 71-74) đã kiểm `row.taken_at is not None` khi `TAKEN`/`LATE`. |
| `backend/src/drugtime/modules/adherence/adapters/inbound/history_http.py` | Đã đi qua PEP, `Cache-Control: no-store`, đăng ký `x-health-scope: lich_su_tuan_thu`, `x-health-audit-self: True`. |
| `backend/tests/unit/test_adherence_history.py`, `test_get_adherence_history.py` | Có test cũ `test_future_occurrences_including_early_confirmed_are_excluded` cần thay thế; `test_get_adherence_history.py` kiểm tính read-only của SQL. |
| `backend/tests/integration/test_adherence_history_api.py`, `test_adherence_history_access.py` | Có test cũ `test_early_confirmation_is_excluded_until_scheduled_time__AC6_AC18` cần cập nhật; bộ `test_adherence_history_access.py` đã có đủ ca cross-patient/PEP của `wf-health-endpoint`. |
| `frontend/mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart` | Dòng 123 reject `dose.scheduledAt.isAfter(asOf)`. |
| `frontend/mobile/lib/features/adherence_history/presentation/screens/adherence_month_screen.dart` | Dòng 207-210 tính `remaining` chưa loại trừ liều đã xác nhận. |
| `frontend/mobile/test/features/adherence_history/adherence_history_api_mapper_test.dart`, `adherence_month_screen_test.dart` | Có sẵn helper `historyFixture()` và test widget màn hình tháng để bổ sung test cho AC7. |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule; được dùng glob, ví dụ `src/<module>/auth/**`. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| `api_contract` | `openapi.json` | Sửa | Đã cập nhật ở giai đoạn `contract` (quy tắc chọn liều và ví dụ `family_early_confirmed`). |
| `backend` | `src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py` | Sửa | Mở rộng điều kiện lọc ở CTE `recorded` của `_HISTORY` cho phép liều tương lai đã xác nhận hợp lệ (`da_uong`/`uong_tre` có `taken_at`). |
| `backend` | `src/drugtime/modules/adherence/domain/history.py` | Sửa | Mở rộng điều kiện lọc trong `build_history` cho phép liều đã xác nhận hợp lệ có `scheduled_at > as_of`. |
| `backend` | `tests/unit/test_adherence_history.py` | Sửa | Thay thế test cũ và thêm unit test hồi quy cho AC1, AC2, AC3, AC5. |
| `backend` | `tests/unit/test_get_adherence_history.py` | Sửa | Bổ sung unit test kiểm chứng câu SQL `_HISTORY` (CTE `recorded`/`generated`, read-only) và `get_adherence_history` với liều xác nhận sớm. |
| `backend` | `tests/integration/test_adherence_history_api.py` | Sửa | Cập nhật test cũ và thêm test tích hợp DB thật cho AC1–AC5 (cả `date`/`medication`, biên 30p/1µs, xuyên nửa đêm, `bo_lo` tương lai, chỉ đọc). |
| `backend` | `tests/integration/test_adherence_history_access.py` | Sửa | Thêm test tích hợp PEP/cross-patient và rút quyền với dữ liệu liều xác nhận sớm (AC6). |
| `frontend` | `mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart` | Sửa | Cho phép `scheduledAt > asOf` khi `status` là `taken`/`late`, `statusSource == recorded`, `takenAt != null`; giữ từ chối với trạng thái khác. |
| `frontend` | `mobile/lib/features/adherence_history/presentation/screens/adherence_month_screen.dart` | Sửa | Không đếm liều đã xác nhận (`taken`/`late`) vào `remaining`. |
| `frontend` | `mobile/test/features/adherence_history/adherence_history_api_mapper_test.dart` | Sửa | Thêm unit test hồi quy cho `AdherenceHistoryApiMapper.parse` với liều xác nhận sớm và liều tương lai không hợp lệ (AC7). |
| `frontend` | `mobile/test/features/adherence_history/adherence_month_screen_test.dart` | Sửa | Thêm widget test xác nhận `remaining` không đếm trùng liều xác nhận sớm (AC7). |

## 4. Checklist

- [ ] P1 [backend] Viết unit test hồi quy cho liều xác nhận sớm (AC1, AC2, AC3, AC5) và kiểm chứng SQL CTE `recorded`, chạy pytest xác nhận FAIL trên code hiện tại — file: `tests/unit/test_adherence_history.py`, `tests/unit/test_get_adherence_history.py` — AC: AC1, AC2, AC3, AC5 — xong khi: các test hồi quy mới fail đúng triệu chứng (trả rỗng / thiếu điều kiện `recorded`) và log được lưu.
- [ ] P2 [backend] Sửa CTE `recorded` trong `_HISTORY` (cho phép `dl.status IN ('da_uong', 'uong_tre') AND dl.taken_at IS NOT NULL`, giữ nguyên CTE `generated` lọc `occ.scheduled_at <= :as_of`) — file: `src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py` — AC: AC1, AC2, AC3, AC4, AC5 — xong khi: SQL chỉ đọc và đúng điều kiện lọc.
- [ ] P3 [backend] Sửa `build_history` cho phép dòng đã xác nhận hợp lệ (`row.status in (DoseStatus.TAKEN, DoseStatus.LATE)`) có `scheduled_at > as_of` trong `period.start..period.end`, chạy `pytest tests/unit tests/architecture` và `ruff check .` — file: `src/drugtime/modules/adherence/domain/history.py` — AC: AC1, AC2, AC3, AC5 — xong khi: toàn bộ unit test, architecture test và ruff check pass.
- [ ] P4 [frontend] Viết unit test mapper và widget test month screen cho liều xác nhận sớm `scheduled_at > as_of` và liều tương lai chưa xác nhận, chạy `flutter test` xác nhận FAIL trên code hiện tại — file: `mobile/test/features/adherence_history/adherence_history_api_mapper_test.dart`, `mobile/test/features/adherence_history/adherence_month_screen_test.dart` — AC: AC7 — xong khi: test mới fail đúng lỗi `FormatException` / đếm sai `remaining`.
- [ ] P5 [frontend] Sửa `AdherenceHistoryApiMapper.parse` và `adherence_month_screen.dart` để chấp nhận liều xác nhận sớm hợp lệ và không đếm vào `remaining`, chạy `flutter test` — file: `mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart`, `mobile/lib/features/adherence_history/presentation/screens/adherence_month_screen.dart` — AC: AC7 — xong khi: toàn bộ `flutter test` pass.
- [ ] P6 [backend] *(Giai đoạn `test`)* Cập nhật/thêm test tích hợp DB thật cho AC1–AC6 (gồm `date`/`medication`, biên 30p/1µs, xuyên nửa đêm, `bo_lo` tương lai, GET chỉ đọc, PEP/cross-patient & rút quyền trên liều xác nhận sớm), chạy `supabase db reset` và `pytest tests/integration` — file: `tests/integration/test_adherence_history_api.py`, `tests/integration/test_adherence_history_access.py` — AC: AC1, AC2, AC3, AC4, AC5, AC6 — xong khi: toàn bộ integration test pass.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `test_early_confirmed_included_immediately_both_group_bys` (07:30 cho liều 08:00, cả `date` và `medication`, `total=1, taken=1, counted=1, adherence_rate=100`) | AC1 | `backend` (`tests/unit/test_adherence_history.py`) |
| `test_future_unconfirmed_and_future_missed_excluded` (liều tương lai `status=None` và `status=MISSED` bị loại, không vào `total`/`counted`) | AC2, AC3 | `backend` (`tests/unit/test_adherence_history.py`) |
| `test_early_confirmation_across_midnight_stays_in_scheduled_date` (liều `00:15` ngày `20/10` xác nhận `23:50` ngày `19/10` không lọt vào ngày `19/10`, xuất hiện ở ngày `20/10`) | AC5 | `backend` (`tests/unit/test_adherence_history.py`) |
| `test_sql_history_allows_confirmed_future_rows_only_and_is_read_only` (kiểm tra SQL `_HISTORY`: `recorded` cho phép `da_uong`/`uong_tre` có `taken_at`, `generated` giữ `<= :as_of`, không ghi DB) | AC1, AC2, AC3, AC4 | `backend` (`tests/unit/test_get_adherence_history.py`) |
| `parses early-confirmed dose with scheduled_at after as_of` & `rejects future unconfirmed/missed/unverified dose` | AC7 | `frontend` (`mobile/test/features/adherence_history/adherence_history_api_mapper_test.dart`) |
| `month screen does not count early-confirmed dose as remaining` | AC7 | `frontend` (`mobile/test/features/adherence_history/adherence_month_screen_test.dart`) |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| `test_family_early_confirmation_counts_immediately__AC1` (cả `date` và `medication`, patient và family) | AC1 | `backend/tests/integration/test_adherence_history_api.py` |
| `test_early_confirmation_excludes_future_unconfirmed_and_future_missed__AC2_AC3` | AC2, AC3 | `backend/tests/integration/test_adherence_history_api.py` |
| `test_early_confirmation_boundaries_and_read_only__AC4` (biên `-30m`, `-1µs`, đọc trước và sau `scheduled_at` không trùng, không ghi `dose_logs`) | AC4 + idempotency | `backend/tests/integration/test_adherence_history_api.py` |
| `test_early_confirmation_across_midnight__AC5` (xác nhận `23:50` cho liều `00:15` hôm sau, `Asia/Ho_Chi_Minh`) | AC5 | `backend/tests/integration/test_adherence_history_api.py` |
| `test_early_confirmation_respects_pep_and_revocation__AC6` (truy cập chéo không liên kết/thiếu consent → 403 + audit `denied`, rút quyền có hiệu lực ngay, truy cập hợp lệ có `allowed`) | AC6 + kịch bản chất lượng PEP/rút quyền (`wf-health-endpoint`) | `backend/tests/integration/test_adherence_history_access.py` |
| Chạy lại toàn bộ `tests/integration/test_adherence_history_api.py` và `test_adherence_history_access.py` | Kịch bản chất lượng race/idempotency/audit | Đảm bảo không hồi quy các ca sẵn có |

## 6. Migration

Không có. Bảng `dose_logs` đã lưu đầy đủ bản ghi xác nhận sớm và không cần thay đổi schema, index hay RLS.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| superproject | `fix/3.23-adherence-early-confirmation` |
| `api_contract` | `fix/3.23-adherence-early-confirmation` *(đã tạo ở giai đoạn `contract`)* |
| `backend` | `fix/3.23-adherence-early-confirmation` |
| `frontend` | `fix/3.23-adherence-early-confirmation` |

## 8. Rủi ro

- **Tương thích client mobile cũ**: App mobile cũ chưa cập nhật `AdherenceHistoryApiMapper` sẽ ném `FormatException` nếu nhận liều `scheduled_at > as_of`. Giảm thiểu: sửa đồng bộ `frontend` ngay trong task này (P4–P5) và phát hành đồng bộ mobile/backend.
- **Dữ liệu `bo_lo` bất thường ở tương lai**: Nếu lỡ mở rộng `recorded` mà không lọc `status IN ('da_uong', 'uong_tre') AND taken_at IS NOT NULL`, bản ghi `bo_lo` tương lai có thể lọt vào mẫu số `counted`. Giảm thiểu: lọc chặt cả ở SQL lẫn domain và kiểm chứng bằng AC3.
- **Working tree hiện có 7 file ngoài phạm vi** từ trước khi tạo task (`Team1_DTU.zip`, 3 file `frontend/mobile/android/`, 3 file `tests/__pycache__/*.pyc`): cần người dùng dọn/stash trước khi commit hoặc mở PR.

## 9. Câu hỏi mở

Không có câu hỏi chặn mới (Q1 ở `01-requirement.md` và `02-contract.md` giữ theo giả định mặc định: sửa đồng bộ cả `frontend` trong task này).

## 10. Phát sinh

Không có phát sinh mới ngoài 7 file có sẵn trong working tree đã ghi ở `01-requirement.md` và `02-contract.md`.

## Bước tiếp theo

- Đang chờ: người duyệt xem xét và duyệt kế hoạch `03-plan.md`.
- Việc cần làm: người dùng chạy `python .agents/scripts/gate.py approve 3.23-adherence-early-confirmation plan`, sau đó chuyển sang giai đoạn `implement` (`wf-implement`).
- Cập nhật lần cuối: 2026-12-10 17:43, Antigravity
