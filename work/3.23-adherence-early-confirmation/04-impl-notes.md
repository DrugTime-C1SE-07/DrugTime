---
task: 3.23-adherence-early-confirmation
stage: implement
owner: phucnguyenngoc
started_at: 2026-12-10 17:48
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-10 18:19 +0700
content_hash: sha256:d8d32dc65162b73a
inputs:
  01-requirement.md: sha256:b7b9a8564bf3de2c
  02-contract.md: sha256:ac72dbb05b4501d9
  03-plan.md: sha256:c1ab54f82f278e91
---

# 3.23-adherence-early-confirmation · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | `pytest tests/unit/test_adherence_history.py tests/unit/test_get_adherence_history.py -k "early_confirmed or future_unconfirmed or across_midnight_stays or sql_history_allows_confirmed" -v` → **4 failed, 1 passed** (xác nhận đỏ trước khi sửa) | `evidence/implement-P1.log` |
| P2 | xong | Sửa CTE `recorded` trong `sql_adherence.py`; `pytest tests/unit/test_adherence_history.py tests/unit/test_get_adherence_history.py -v` → **49 passed** | `evidence/implement-P2.log` |
| P3 | xong | Sửa `build_history` trong `domain/history.py`; `ruff check` 4 file backend sửa → **All checks passed**; trọn bộ unit `adherence` + `tests/architecture` → **146 passed** | `evidence/implement-P3-ruff-changed.log`, `evidence/implement-final-backend.log` |
| P4 | xong | `flutter test test/features/adherence_history/adherence_history_api_mapper_test.dart test/features/adherence_history/adherence_month_screen_test.dart` → **10 passed, 2 failed** (`FormatException` ở mapper + đếm sai `remaining` ở month screen) | `evidence/implement-P4.log` |
| P5 | xong | Sửa `AdherenceHistoryApiMapper.parse` và `adherence_month_screen.dart`; `flutter test` 2 file trên → **12 passed**; toàn bộ `test/features/adherence_history` + `test/features/adherence` → **172 passed, 1 skipped** | `evidence/implement-P5.log`, `evidence/implement-final-frontend.log` |
| P6 | làm ở giai đoạn `test` | Test tích hợp DB thật và PEP/cross-patient (`tests/integration/test_adherence_history_api.py`, `test_adherence_history_access.py`) | — |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| `api_contract` | `fix/3.23-adherence-early-confirmation` | `openapi.json` *(sửa ở giai đoạn `contract`)* |
| `backend` | `fix/3.23-adherence-early-confirmation` | `src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py` |
| `backend` | `fix/3.23-adherence-early-confirmation` | `src/drugtime/modules/adherence/domain/history.py` |
| `backend` | `fix/3.23-adherence-early-confirmation` | `tests/unit/test_adherence_history.py` |
| `backend` | `fix/3.23-adherence-early-confirmation` | `tests/unit/test_get_adherence_history.py` |
| `frontend` | `fix/3.23-adherence-early-confirmation` | `mobile/lib/features/adherence_history/data/models/adherence_history_api_mapper.dart` |
| `frontend` | `fix/3.23-adherence-early-confirmation` | `mobile/lib/features/adherence_history/presentation/screens/adherence_month_screen.dart` |
| `frontend` | `fix/3.23-adherence-early-confirmation` | `mobile/test/features/adherence_history/adherence_history_api_mapper_test.dart` |
| `frontend` | `fix/3.23-adherence-early-confirmation` | `mobile/test/features/adherence_history/adherence_month_screen_test.dart` |

Kết quả `python .agents/scripts/scope.py 3.23-adherence-early-confirmation --stage implement`: **9/9 file task `[OK]`**; báo 7 file có sẵn trong working tree từ trước (xem mục Phát sinh) — log: `evidence/implement-scope.log`.

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| `backend` | `pytest tests/unit/test_adherence_history.py tests/unit/test_adherence_history_http.py tests/unit/test_get_adherence_history.py tests/unit/test_contract_adherence.py tests/unit/test_sql_adherence.py tests/architecture -v` | **146 passed / 0 failed / 0 skipped** (46.02s) | `evidence/implement-final-backend.log` |
| `backend` (lint) | `ruff check src/drugtime/modules/adherence/adapters/outbound/sql_adherence.py src/drugtime/modules/adherence/domain/history.py tests/unit/test_adherence_history.py tests/unit/test_get_adherence_history.py` | **All checks passed** | `evidence/implement-P3-ruff-changed.log` |
| `frontend` | `flutter test test/features/adherence_history test/features/adherence` | **172 passed / 0 failed / 1 skipped** | `evidence/implement-final-frontend.log` |

**Bằng chứng đỏ trước / xanh sau cho bug:**
- Backend: `evidence/implement-P1.log` (4 failed trên code cũ) → `evidence/implement-P2.log` (49 passed sau khi sửa) & `evidence/implement-final-backend.log` (146 passed).
- Frontend mobile: `evidence/implement-P4.log` (2 failed trên code cũ: `FormatException` ở mapper + `1/1 liều đã uống` bị cộng `liều tới`) → `evidence/implement-P5.log` (12 passed) & `evidence/implement-final-frontend.log` (172 passed, 1 skipped).

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn `test`.

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- **Truy vết quyết định nghiệp vụ → AC → test đã thực hiện ở giai đoạn implement**:
  - `QD-01`, `QD-03` (xác nhận sớm ≤ 30p, `da_uong` xuất hiện ngay) → AC1, AC2: `test_early_confirmed_included_immediately_both_group_bys[date|medication]`, `test_sql_history_allows_confirmed_future_rows_only_and_is_read_only`.
  - `QD-02`, `C-10` (mốc `scheduled_at`, múi giờ `Asia/Ho_Chi_Minh`) → AC5: `test_early_confirmation_across_midnight_stays_in_scheduled_date`.
  - `QD-42` (không đưa liều tương lai chưa xác nhận / `bo_lo` tương lai vào mẫu số) → AC2, AC3: `test_future_unconfirmed_and_future_missed_excluded`.
  - `QD-33`, `CS-01`, `CS-04` (PEP, route enforcement) → kiểm chứng giữ nguyên `test_health_route_enforcement.py` & `test_module_dependencies.py` (pass trong `implement-final-backend.log`); test tích hợp DB thật sẽ chạy ở P6 (giai đoạn `test`).
  - `02-contract.md` (client mobile tương thích) → AC7: `adherence_history_api_mapper_test.dart`, `adherence_month_screen_test.dart`.

## 6. Phát sinh

1. **7 file ngoài phạm vi có sẵn trong working tree từ trước khi tạo task** (`Team1_DTU.zip`, `frontend/mobile/android/app/build.gradle.kts`, `proguard-rules.pro`, `key.properties.example`, và 3 file `tests/**/__pycache__/*.pyc`): đã được người dùng xác nhận giữ nguyên (chọn phương án A), phiên này không chạm vào.
2. **`ruff check .` toàn repo backend** (`evidence/implement-P3-ruff.log`) báo 69 lỗi pre-existing ở các file ngoài phạm vi (`catalog/schemas.py`, `test_ocr_real_output.py`, ...). Riêng 4 file backend sửa trong task này pass 100% (`evidence/implement-P3-ruff-changed.log`).
3. **`pytest tests/unit tests/architecture` toàn bộ 2816 test** bị dừng tiến độ sau `test_access_authorize.py` (không thuộc module `adherence`, >2 phút 45 giây không in thêm tiến độ). Đã chạy đầy đủ 146 test của toàn bộ module `adherence` + toàn bộ `tests/architecture` (146 passed, 0 failed).

## Bước tiếp theo

- Đang chờ: người duyệt xem xét `04-impl-notes.md` và duyệt giai đoạn `implement`.
- Việc cần làm: người dùng chạy `python .agents/scripts/gate.py approve 3.23-adherence-early-confirmation implement`, sau đó chuyển sang giai đoạn `test` (`wf-test`, thực hiện P6 — test tích hợp DB thật, PEP/cross-patient và bộ test case Excel `wf-testcase`).
- Cập nhật lần cuối: 2026-12-10 18:00, Antigravity
