---
task: 3.23-adherence-early-confirmation
title: GET /adherence bỏ sót liều xác nhận sớm hợp lệ
type: bug
severity: Medium
stage: requirement
size: L
contract_change: yes
affected: [api_contract, backend, frontend]
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-10 17:27 +0700
content_hash: sha256:b7b9a8564bf3de2c
---

# 3.23-adherence-early-confirmation · GET /adherence bỏ sót liều xác nhận sớm hợp lệ

## Bối cảnh & nguồn đã đọc

- GitHub Issue: `DrugTime-C1SE-07/DrugTime-backend#40` (`[Medium][3.23][BUG-3.25-01] GET /adherence bỏ sót liều xác nhận sớm hợp lệ`).
- Quyết định nghiệp vụ: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (mục 3, 4, 9, 12).
- API Contract: `api_contract/openapi.json` (`paths./adherence.get`).
- Backend adherence:
  - `backend/src/drugtime/modules/adherence/domain/dose.py`
  - `backend/src/drugtime/modules/adherence/domain/history.py`
  - `backend/src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py`
  - `backend/src/drugtime/modules/adherence/adapters/inbound/history_http.py`
- Backend tests:
  - `backend/tests/unit/test_adherence_history.py`
  - `backend/tests/unit/test_get_adherence_history.py`
  - `backend/tests/unit/test_contract_adherence.py`
  - `backend/tests/integration/test_adherence_history_api.py`
- Frontend mobile:
  - `frontend/mobile/lib/features/adherence/data/models/adherence_api_mapper.dart`
  - `frontend/mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart`
  - `frontend/mobile/lib/features/adherence_history/presentation/screens/adherence_month_screen.dart`
  - `frontend/mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart`

## Quyết định nghiệp vụ áp dụng

| Nguồn & mục | Mã | Quy tắc cụ thể | Trạng thái | AC tương ứng |
|---|---|---|---|---|
| `drugtime_quyet_dinh_theo_chuc_nang.md`, mục 4 | QD-01 | Cho xác nhận sớm tối đa 30 phút trước giờ dự kiến uống. | ✅ | AC1, AC2 |
| `drugtime_quyet_dinh_theo_chuc_nang.md`, mục 4 | QD-02 | Mốc tính là giờ dự kiến uống (`scheduled_at`), không phải giờ thông báo hay giờ đồng bộ. | ✅ | AC1, AC5 |
| `drugtime_quyet_dinh_theo_chuc_nang.md`, mục 4 | QD-03 | `Δ = taken_at − scheduled_at`: `−30 ≤ Δ ≤ 30 phút` → `da_uong`; `30 < Δ ≤ 120 phút` → `uong_tre`; quá 120 phút chưa có xác nhận hợp lệ → `bo_lo`. | ✅ | AC1, AC2 |
| `drugtime_quyet_dinh_theo_chuc_nang.md`, mục 3 | C-10 | Cố định múi giờ `Asia/Ho_Chi_Minh` cho lịch, thứ và hiển thị nghiệp vụ. | ☑️ | AC5 |
| `drugtime_quyet_dinh_theo_chuc_nang.md`, mục 9 | QD-33, CS-01, CS-04 | 100% API y tế đi qua PEP, audit fail-closed; từ chối trả 403 và ghi `denied` ở transaction riêng. | ✅ / ⏳ | AC6 |
| `drugtime_quyet_dinh_theo_chuc_nang.md`, mục 12 | QD-42 | Tỷ lệ tuân thủ = `(da_uong + uong_tre) / counted`; liều đang trong cửa sổ chưa xác nhận ở trạng thái chờ, không vào mẫu số. *(Lưu ý: `GET /adherence` hiện đưa liều đã xác nhận `da_uong`/`uong_tre` vào `counted` ngay thay vì chờ qua cửa sổ 120 phút; bug này giữ nhất quán công thức `counted = taken + late + missed` đã triển khai ở 3.23/3.25.)* | ✅ | AC1, AC2, AC3 |

## 1. Triệu chứng

- **Mong đợi**: Khi bệnh nhân xác nhận uống thuốc sớm hợp lệ trong cửa sổ 30 phút trước giờ dự kiến (ví dụ lịch lúc `08:00`, xác nhận lúc `07:30`, `status = da_uong`), gọi `GET /adherence?from=2026-10-19&to=2026-10-19&group_by=date` hoặc `group_by=medication` tại thời điểm `as_of = 07:30` (bởi bệnh nhân hoặc người thân có quyền hợp lệ) phải trả về ngay liều đó trong `groups` và `summary` có `total=1, taken=1, late=0, missed=0, pending=0, unverified=0, counted=1, adherence_rate=100`.
- **Thực tế**: API trả về `200 OK` nhưng `groups = []` và `summary` là `total=0, taken=0, late=0, missed=0, pending=0, unverified=0, counted=0, adherence_rate=null`. Liều xác nhận sớm bị bỏ sót hoàn toàn cho đến khi `as_of >= scheduled_at` (`08:00`).
- **Môi trường**: Local backend (Python 3.14.7, FastAPI, PostgreSQL/Supabase local), múi giờ `Asia/Ho_Chi_Minh`.
- **Thông báo lỗi / log**: Không phát sinh exception; trả về danh sách rỗng và `adherence_rate: null` sai nghiệp vụ.

## 2. Tái hiện

| Lệnh / thao tác | Kết quả | Log |
|---|---|---|
| `$env:PYTHONPATH="backend/src"; & backend/.venv/Scripts/python.exe -X utf8 work/3.23-adherence-early-confirmation/scratch/repro_early_confirmation.py` | Tái hiện thành công: `status_for_confirmation` lúc `07:30` cho liều `08:00` trả `'da_uong'`, nhưng `build_history` cho cả `group_by=date` và `group_by=medication` trả `groups=0`, `total=0, taken=0, counted=0, adherence_rate=None`; đồng thời xác nhận CTE `recorded` trong SQL `_HISTORY` có điều kiện `AND dl.scheduled_at <= :as_of`. | `evidence/requirement-repro.log` |
| `Push-Location backend; & .\.venv\Scripts\python.exe -X utf8 -m pytest tests/unit/test_adherence_history.py -q; Pop-Location` | 36 passed (trong đó test cũ `test_future_occurrences_including_early_confirmed_are_excluded` đang khẳng định hành vi bỏ sót liều xác nhận sớm). | `evidence/requirement-unit-baseline.log` |

## 3. Nguyên nhân gốc

- **Nguyên nhân gốc**: Cả truy vấn SQL đọc lịch sử và hàm dựng lịch sử ở tầng domain đều áp dụng bộ lọc cứng `scheduled_at <= as_of` cho **mọi** bản ghi (kể cả bản ghi đã có xác nhận sớm hợp lệ trong `dose_logs`), do đặc tả ban đầu của `GET /adherence` quy định "Chỉ trả liều đã đến thời điểm `as_of`" mà chưa xét ngoại lệ xác nhận sớm tối đa 30 phút (`QD-01`).
- **Chuỗi suy luận và bằng chứng**:
  1. `backend/src/drugtime/modules/adherence/domain/dose.py:94-110`: `validate_confirmation` và `status_for_confirmation` cho phép xác nhận sớm khi `taken_at >= scheduled_at - 30 phút` và gán trạng thái `DoseStatus.TAKEN` (`da_uong`), lưu vào `dose_logs` với `scheduled_at > now`.
  2. `backend/src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py:75-80`: Trong câu SQL `_HISTORY`, CTE `recorded` lọc `WHERE dl.scheduled_at >= :start_at AND dl.scheduled_at < :end_at AND dl.scheduled_at <= :as_of`, loại bỏ các dòng `dose_logs` đã xác nhận sớm vì `dl.scheduled_at > :as_of`.
  3. `backend/src/drugtime/modules/adherence/domain/history.py:172`: `build_history` lọc lại lần hai bằng `if row.scheduled_at <= as_of`, nên kể cả khi tầng SQL trả về dòng xác nhận sớm thì tầng domain vẫn loại bỏ.
  4. `api_contract/openapi.json` (`paths./adherence.get.description`): Mô tả contract ghi `"Chỉ trả liều đã đến thời điểm as_of."`, kéo theo test cũ khóa cứng hành vi này:
     - `backend/tests/unit/test_adherence_history.py:106-110` (`test_future_occurrences_including_early_confirmed_are_excluded`)
     - `backend/tests/integration/test_adherence_history_api.py:388-397` (`test_early_confirmation_is_excluded_until_scheduled_time__AC6_AC18`)

## 4. Phạm vi ảnh hưởng

- **Chỗ khác có cùng mẫu lỗi**:
  1. `frontend/mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart:123`: Kiểm tra `dose.scheduledAt.isAfter(asOf)` và trả về `_invalid()` (ném `FormatException`). Nếu backend trả liều xác nhận sớm có `scheduled_at > as_of`, màn hình lịch sử tuân thủ của bệnh nhân trên mobile sẽ lỗi parse.
  2. `frontend/mobile/lib/features/adherence_history/presentation/screens/adherence_month_screen.dart:207-210`: Tính số liều `remaining` bằng `group?.doses.where((dose) => dose.scheduledAt.isAfter(controller.history!.asOf)).length` mà không loại trừ liều đã xác nhận (`taken`/`late`), sẽ đếm nhầm liều đã xác nhận sớm vào `remaining`.
  3. `frontend/mobile/lib/features/adherence_history/data/models/adherence_demo_fixtures.dart:166`: Fixture demo lọc `!at.isAfter(clock!)` (cần kiểm tra đồng bộ nếu có fixture xác nhận sớm).
  *(Lưu ý: `frontend/mobile/lib/features/adherence/data/models/adherence_api_mapper.dart` dành cho người thân không chặn `scheduledAt > asOf`.)*
- **Dữ liệu đã bị ảnh hưởng**: Không. Bảng `dose_logs` đã lưu đầy đủ bản ghi xác nhận sớm; lỗi chỉ nằm ở lớp đọc lịch sử, không cần sửa dữ liệu DB.
- **Vùng rủi ro và bất biến bị chạm**:
  - Vùng rủi ro: **Dữ liệu sức khỏe** (`GET /adherence`).
  - Bất biến cần bảo toàn: #2 (đi qua PEP + audit fail-closed, `denied` ở transaction riêng), #4 (không cache quyền), #7 (múi giờ `Asia/Ho_Chi_Minh`). `GET /adherence` phải giữ nguyên tính chỉ đọc (không `INSERT/UPDATE/DELETE` bảng `dose_logs`).

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `api_contract` | Có | Cập nhật mô tả quy tắc chọn liều của `GET /adherence` trong `openapi.json` (cho phép trả liều tương lai đã xác nhận sớm hợp lệ trong khoảng `from..to`, vẫn loại liều tương lai chưa xác nhận). |
| `backend` | Có | Sửa CTE `recorded` trong `sql_adherence.py`, điều kiện lọc trong `domain/history.py::build_history`, cập nhật test cũ và bổ sung test hồi quy unit + integration. |
| `frontend` | Có | Sửa `AdherenceHistoryApiMapper` (cho phép `scheduledAt > asOf` khi `status` là đã xác nhận và `statusSource == recorded`) và `adherence_month_screen.dart` (không đếm liều đã xác nhận vào `remaining`) cùng unit test mobile. |
| `tests` | Không | Chưa có E2E adherence trong submodule `tests` (hiện chỉ có `test_smoke.py`). |
| `docs` | Không | Không sửa tài liệu capstone trong task này. |

## 6. Hướng sửa đề xuất

| Hướng | Đánh đổi |
|---|---|
| **Hướng A (Đề xuất)**: Giữ nguyên `generated` lọc `occ.scheduled_at <= :as_of`; mở rộng CTE `recorded` thành `dl.scheduled_at <= :as_of OR (dl.status IN ('da_uong', 'uong_tre') AND dl.taken_at IS NOT NULL)` và mở rộng `build_history` thành `row.scheduled_at <= as_of or (row.status in (DoseStatus.TAKEN, DoseStatus.LATE) and row.taken_at is not None)` (hoặc `row.status in (DoseStatus.TAKEN, DoseStatus.LATE)` để `dose_view` vẫn bắt lỗi nếu thiếu `taken_at`); đồng bộ `api_contract` và `frontend` mapper/UI. | Chặt chẽ: liều tương lai chưa xác nhận và bản ghi `bo_lo` bất thường ở tương lai vẫn bị loại hoàn toàn; chỉ liều tương lai có xác nhận hợp lệ mới xuất hiện ngay; không ảnh hưởng schema DB hay hiệu năng truy vấn. |
| **Hướng B**: Bỏ hẳn điều kiện `<= :as_of` trong CTE `recorded` và lọc toàn bộ ở `build_history`. | Đơn giản hơn ở SQL nhưng kéo thêm các dòng `bo_lo` tương lai (nếu có dữ liệu bất thường) từ DB lên ứng dụng rồi mới lọc; kém chặt chẽ hơn Hướng A. |

**Đề xuất**: Chọn **Hướng A** — lọc chặt cả ở SQL (`recorded`) lẫn domain (`build_history`), đồng bộ contract và mobile mapper để đảm bảo tính nhất quán toàn luồng.

## 7. Thay đổi API contract

- `contract_change`: `yes`
- **Lý do**: Tuy hình dạng JSON schema (`AdherenceHistoryResponse`) và mã trạng thái HTTP không đổi, nhưng ngữ nghĩa response của `GET /adherence` thay đổi trực tiếp trên hành vi mà client (`AdherenceHistoryApiMapper`) đang kiểm chứng: trước đây contract quy định `"Chỉ trả liều đã đến thời điểm as_of"`, nay cho phép trả thêm liều có `scheduled_at > as_of` nằm trong khoảng `from..to` khi đã có xác nhận sớm hợp lệ (`status` là `da_uong`, `status_source = recorded`, `taken_at != null`).

## 8. Tiêu chí chấp nhận (gồm test hồi quy)

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | **Given** patient P có lịch lúc `08:00` ngày `2026-10-19` và đã xác nhận sớm lúc `07:30` (`status=da_uong`, `taken_at=07:30`), người thân F có liên kết, chia sẻ và consent hợp lệ, **When** tại `as_of=07:30`, F (hoặc chính P) gọi `GET /adherence?from=2026-10-19&to=2026-10-19` với `group_by=date` và `group_by=medication`, **Then** cả hai trả `200`, nhóm chứa đúng 1 liều (`status=da_uong`, `status_source=recorded`, `taken_at=2026-10-19T07:30:00+07:00`) và `summary` có `total=1, taken=1, late=0, missed=0, pending=0, unverified=0, counted=1, adherence_rate=100`. *(Test hồi quy: fail trên code hiện tại, pass sau khi sửa.)* | unit + integration |
| AC2 | **Given** patient P có 2 lịch ngày `2026-10-19`: liều A lúc `08:00` đã xác nhận sớm lúc `07:30`, liều B lúc `08:00` (hoặc `09:00`) chưa xác nhận, **When** gọi `GET /adherence` tại `as_of=07:30`, **Then** chỉ liều A xuất hiện; liều B chưa đến giờ và chưa xác nhận không xuất hiện trong `groups` và không vào `total`/`pending`/`counted`. | unit + integration |
| AC3 | **Given** có một bản ghi `dose_logs` bất thường với `scheduled_at > as_of` nhưng `status = bo_lo` (`taken_at = null`), **When** gọi `GET /adherence` tại `as_of`, **Then** bản ghi đó không xuất hiện trong lịch sử và không làm sai mẫu số `counted`. | unit + integration |
| AC4 | **Given** patient P xác nhận sớm ở biên `scheduled_at - 30 phút` và `scheduled_at - 1 micro giây`, **When** gọi `GET /adherence` trước `scheduled_at` và sau `scheduled_at`, **Then** cả hai thời điểm đều trả về cùng 1 liều `da_uong` (`recorded`), không trùng lặp và `GET /adherence` không ghi/sửa `dose_logs`. | integration |
| AC5 | **Given** patient P có lịch lúc `00:15` ngày `2026-10-20` (`Asia/Ho_Chi_Minh`) và xác nhận sớm lúc `23:50` ngày `2026-10-19`, **When** gọi `GET /adherence?from=2026-10-19&to=2026-10-19` tại `as_of=23:50 ngày 2026-10-19`, **Then** liều `00:15 ngày 2026-10-20` không bị gộp nhầm sang ngày `2026-10-19`; khi sang ngày `2026-10-20` (`from=2026-10-20&to=2026-10-20`), liều xuất hiện ở nhóm ngày `2026-10-20`. | unit + integration |
| AC6 | **Given** truy cập `GET /adherence` có liều xác nhận sớm bởi người thân không có liên kết/consent hoặc sau khi rút quyền, **When** gọi API, **Then** trả `403`, không lộ dữ liệu liều xác nhận sớm và có dòng `denied` trong `access_logs`; truy cập hợp lệ vẫn có dòng `allowed`. | integration |
| AC7 | **Given** `AdherenceHistoryApiMapper.parse` trên mobile nhận payload `GET /adherence` chứa liều có `scheduled_at > as_of` với `status=da_uong`, `status_source=recorded`, `taken_at != null`, **When** parse và hiển thị trên màn hình tháng, **Then** parse thành công không ném lỗi và `remaining` không đếm liều đã xác nhận đó; ngược lại, liều `scheduled_at > as_of` với `status=cho_xac_nhan`/`bo_lo`/`chua_xac_minh` vẫn bị từ chối là invalid. | unit (flutter) |

## 9. Câu hỏi mở

Q1 [không chặn] Có sửa đồng bộ `frontend` (`AdherenceHistoryApiMapper` và `adherence_month_screen` trên mobile) ngay trong task này không?
- Ảnh hưởng: Nếu giữ trong task này thì `affected` gồm `[api_contract, backend, frontend]` (`size: L`); nếu tách task riêng cho mobile thì task này chỉ chạm `[api_contract, backend]` (`size: M`) nhưng mobile patient có nguy cơ lỗi parse khi gặp liều xác nhận sớm trước giờ uống.
- Lựa chọn: Sửa đồng bộ cả `frontend` ngay trong task này / Tách task riêng cho `frontend`.
- Giả định mặc định: Sửa đồng bộ cả `frontend` ngay trong task này để không làm vỡ màn hình lịch sử trên mobile.

Q2 [không chặn] Với trường hợp xác nhận sớm xuyên nửa đêm (`scheduled_at = 00:15 ngày T+1`, `taken_at = 23:50 ngày T`), có giữ nguyên quy tắc `to <= today` (liều thuộc ngày `T+1`, chỉ xuất hiện khi `today` sang `T+1`) không?
- Ảnh hưởng: Nếu cho phép hiển thị trước `00:00`, phải thay đổi quy tắc validate `to <= today` hoặc gộp nhóm theo `taken_at` (trái `QD-02`).
- Lựa chọn: Giữ nguyên `to <= today` và nhóm theo ngày của `scheduled_at` / Mở rộng `to` hoặc nhóm khác.
- Giả định mặc định: Giữ nguyên `to <= today` và nhóm theo ngày của `scheduled_at` (`Asia/Ho_Chi_Minh`).

## 10. Giả định

- Công thức tỷ lệ tuân thủ của `GET /adherence` tiếp tục giữ `counted = taken + late + missed` (tính ngay liều đã xác nhận) như đã triển khai ở task 3.23 và chốt ngoại lệ AC3 của task 3.25.
- Không có thay đổi schema DB hay migration.

## 11. Phát sinh

- `scope.py --stage requirement` (`evidence/requirement-scope.log`) báo 7 file có sẵn trong working tree trước khi tạo task (không do phiên này sửa): `Team1_DTU.zip`, `frontend/mobile/android/app/build.gradle.kts`, `frontend/mobile/android/app/proguard-rules.pro`, `frontend/mobile/android/key.properties.example`, và 3 file `__pycache__/*.pyc` trong `tests/`. Cần người dùng xác nhận/dọn working tree trước khi commit hoặc chạy giai đoạn sau.

## 12. Size

- `size`: `L`
- **Lý do**: Task chạm vùng rủi ro **Dữ liệu sức khỏe**, có `contract_change: yes`, và ảnh hưởng 3 submodule (`api_contract`, `backend`, `frontend`). Theo quy ước xếp size, task chạm nhiều hơn 2 submodule được xếp `L`.

## Bước tiếp theo

- Đang chờ: người duyệt xác nhận Q1, Q2 (nếu cần điều chỉnh) và duyệt giai đoạn `requirement`.
- Việc cần làm: người dùng chạy `python .agents/scripts/gate.py approve 3.23-adherence-early-confirmation requirement`, sau đó tiếp tục sang giai đoạn `contract` (`wf-contract`).
- Cập nhật lần cuối: 2026-12-10 17:26, Antigravity
