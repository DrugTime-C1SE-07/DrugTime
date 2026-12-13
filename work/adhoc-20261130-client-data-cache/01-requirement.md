---
task: adhoc-20261130-client-data-cache
title: Mobile giữ dữ liệu đã tải khi chuyển tab, tải lại ngầm
type: feature
stage: requirement
size: M
contract_change: no
affected: [frontend]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-11-30 20:07 +0700
content_hash: sha256:acdd69fd526e2482
---

# adhoc-20261130-client-data-cache · Mobile giữ dữ liệu đã tải khi chuyển tab, tải lại ngầm

## 1. Mục tiêu

Khi người dùng chuyển qua lại giữa các tab, dữ liệu đã tải trong phiên hiện ngay, không nháy placeholder hay vòng xoay. Việc làm mới diễn ra ngầm. Dữ liệu ít thay đổi và không nhạy cảm (danh mục dị ứng, bệnh nền) thì không gọi lại API trong phiên. Quyền truy cập dữ liệu sức khỏe vẫn được kiểm ở mỗi request, rút quyền có hiệu lực ngay.

## 2. Phạm vi

### Trong phạm vi

- **Hồ sơ của chính mình** (`ProfileController`, `GET /profile`): đã có hồ sơ thì giữ hiện khi tải lại; Trang chủ và tab Hồ sơ không còn placeholder mỗi lần vào tab.
- **Lịch nhắc** (`AdherenceHistoryController`, `GET` lịch sử liều): đã có dữ liệu của ngày/tháng đang xem thì giữ danh sách liều khi tải lại, không thay bằng `HistoryLoadState`.
- **Lịch hôm nay ở Trang chủ** (`HomeScheduleController`): như trên.
- **Danh sách thuốc của chính mình** (`MedicationController`, `GET /medications`): giữ cách hiện tại (tải một lần, cập nhật theo thao tác của chính người dùng); bổ sung làm mới sau khi xác nhận liều làm đổi tồn kho, và khi app quay lại từ nền.
- **Danh mục không nhạy cảm** (`GET /allergens`, `GET /conditions` dạng danh mục trong `RemoteHealthSetupRepository`): giữ trong bộ nhớ suốt phiên, tối đa 24 giờ.
- Xóa toàn bộ dữ liệu giữ lại khi đăng xuất, đổi tài khoản, rút consent dữ liệu sức khỏe, hoặc nhận 403.
- Hiển thị khi làm mới ngầm thất bại: giữ dữ liệu cũ, báo nhẹ (xem giả định Q3).

### Ngoài phạm vi

- Server chủ động báo thay đổi (FCM data message, SSE, WebSocket).
- ETag / `If-None-Match` / `304`, hay bất kỳ thay đổi backend hoặc API contract nào.
- Ghi dữ liệu sức khỏe xuống bộ nhớ máy (file, SQLite, secure storage).
- Ghi sự kiện "xem ngoại tuyến" lưu cục bộ rồi gửi sau (QD-33).
- Tab Gia đình, màn theo dõi patient của người thân (`PatientMonitorController`, `CaregiversController`, `LinkedPatientsController`): giữ nguyên, luôn tải lại.
- Tìm kiếm danh mục thuốc theo từ khóa (kết quả phụ thuộc từ khóa, giữ cache ít lợi).
- Admin Web.

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `frontend/mobile/lib/core/motion/shared_axis.dart:91,366` | Tab giữ sống bằng `Offstage` + `TickerMode` như `IndexedStack`; state và vị trí cuộn còn nguyên khi chuyển tab |
| `frontend/mobile/lib/app/app_shell.dart:154-226` | `_select` gọi `_reloadHealthSetup()` khi vào Trang chủ; truyền `active` cho từng tab |
| `frontend/mobile/lib/features/home/presentation/home_screen.dart:78-92,114-122` | Vào tab gọi `ProfileScope.load()` + `HomeScheduleScope.load()`; `loading = !_started \|\| profile.loading` thay chip/tiêu đề bằng `_Placeholder` |
| `frontend/mobile/lib/features/profile/presentation/state/profile_controller.dart:111-123` | `load()` luôn đặt `loading = true`, kể cả khi đã có `profile` |
| `frontend/mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart:139,168,403` | Vào tab gọi `_controller.load()`; khi `c.loading` danh sách bị thay bằng `HistoryLoadState` |
| `frontend/mobile/lib/features/adherence_history/presentation/state/adherence_history_controller.dart:138,159,195,305` | Có `_generation` chống kết quả cũ; ghi chú "Local consent grants never authorize cached data: the next load calls PEP" |
| `frontend/mobile/lib/features/home/presentation/home_schedule_controller.dart:20-106` | `setAccess(patient, allowed)`; kiểm `result.patientId != patient` trước khi nhận kết quả |
| `frontend/mobile/lib/features/family_link/presentation/screens/family_tab_screen.dart:73-80`, `profile/presentation/screens/profile_screen.dart:53-60` | Gia đình và Hồ sơ cũng tải lại mỗi lần vào tab |
| `frontend/mobile/lib/features/medication/presentation/state/medication_controller.dart:25-55` | Danh sách thuốc tải một lần, không tải lại khi vào tab; danh sách thay bằng list mới, không sửa tại chỗ |
| `frontend/mobile/lib/app/app.dart:600-630,890-910` | Đổi tài khoản: `_medications.clear()`, `_consents.clear()`; rút consent sức khỏe: `_profiles.revoke()`, `_healthSetup.clear()`, `_history.revoke()` |
| `frontend/mobile/lib/features/profile/data/repositories/remote_profile_repository.dart:26`, `remote_health_setup_repository.dart:11,76,93` | Endpoint dùng: `/profile`, `/profile/health-setup`, `/allergens`, `/conditions` |
| `frontend/mobile/lib/features/medication/data/repositories/remote_medication_repository.dart:18` | `GET /medications` (chỉ của chính mình, không có `patient_id`) |
| `backend/src/drugtime/modules/medication/adapters/inbound/http.py:49,100,398-426` | `GET /medications` qua `AccessGuardAdapter`; người thân đọc qua `/patients/{patient_id}/medications` (chỉ GET, `x-health-audit-self: True`) |
| `backend/src/drugtime/modules/medication/adapters/inbound/profile_http.py:36,59,70-86` | `GET /profile` là hồ sơ sức khỏe, chỉ chính mình (`_self_only`), qua access guard |
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` §7.4, §9, §11 | QD-29, QD-33, QD-41, QD-35, SY-13 (chi tiết mục dưới) |
| `AGENTS.md` (Bất biến 2, 4; Vùng rủi ro; Kịch bản chất lượng) | PEP mỗi request; không cache quyết định phân quyền; rút quyền có hiệu lực ở request kế tiếp |

## 3a. Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md`, baseline `QD-2026-10-03-v1`.

| Mã | Mục | Quy tắc áp dụng | TT | AC |
|---|---|---|---|---|
| QD-29 | §8/§9 (phân quyền) | Kiểm quyền tại CSDL trước khi trả dữ liệu; khi thu hồi phải vô hiệu cache | ✅ | AC5, AC6 |
| QD-33 (audit) | §9 | Ghi audit cả cho truy cập của chính bệnh nhân | ✅ | AC1–AC3 (vẫn gọi API khi vào tab, xem giả định Q1) |
| QD-33 (ngoại tuyến) | §9 | Sự kiện xem ngoại tuyến lưu cục bộ, gửi khi có mạng | ✅ | Ngoài phạm vi; tránh bằng cách luôn gọi API (giả định Q1) |
| QD-41 | §11 | Cache riêng theo tài khoản tối đa 24 giờ, vô hiệu khi dữ liệu/đồng ý đổi (nguồn nói về Redis gợi ý món; áp dụng tương tự làm giới hạn cho cache danh mục phía app) | ✅ | AC7, AC9 |
| QD-35 | §10 | Xóa tài khoản thì xóa cả cache | ✅ | AC7 |
| SY-13 | §7.4 | Bắt buộc mã hóa CSDL cục bộ | ⏳ | Tránh bằng cách không ghi dữ liệu sức khỏe xuống máy (AC8) |

## 4. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `frontend` | Có | Controller và màn hình mobile (Trang chủ, Lịch nhắc, Hồ sơ, form hồ sơ sức khỏe) |
| `backend` | Không | Không đổi endpoint hay hành vi; vẫn nhận request như hiện tại |
| `api_contract` | Không | Không đổi contract |
| `tests` | Không | Không có test E2E cho luồng này |
| `docs` | Không | Bộ test case Excel cập nhật ở giai đoạn test (vai trò `testcase-book`) |

## 5. Thay đổi API contract

- `contract_change`: no
- Lý do: client chỉ đổi thời điểm và cách hiển thị khi gọi các endpoint có sẵn; không thêm, sửa, xóa endpoint, field hay mã lỗi.
- Endpoint liên quan (chỉ dùng): `GET /profile`, `GET /medications`, endpoint lịch sử liều mà `AdherenceHistoryController` và `HomeScheduleController` đang dùng, `GET /allergens`, `GET /conditions`.

## 6. Vùng rủi ro và bất biến bị chạm

- **Dữ liệu sức khỏe**: hồ sơ, lịch sử liều, danh sách thuốc được giữ trong bộ nhớ lâu hơn. Phải giữ: mỗi lần vào tab vẫn gọi API qua PEP (Bất biến 2), không ghi xuống máy.
- **Phân quyền người thân**: dữ liệu giữ lại không được hiện sau khi consent bị rút hay liên kết bị hủy, và không được hiện dữ liệu của patient này khi đang xem patient khác. Phải giữ: rút quyền có hiệu lực ở request kế tiếp (Bất biến 4, QD-29).

## 7. Tiêu chí chấp nhận

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given hồ sơ đã tải thành công trong phiên, When chuyển sang tab khác rồi quay lại Trang chủ hoặc Hồ sơ, Then tên và chip hiện ngay, không có `_Placeholder`; `GET /profile` vẫn được gọi đúng một lần cho lần vào tab đó; khi kết quả mới về thì giao diện hiện giá trị mới | unit |
| AC2 | Given Lịch nhắc đã có dữ liệu ngày đang xem, When quay lại tab Lịch nhắc, Then danh sách liều cũ vẫn hiện (không có `HistoryLoadState`) trong lúc tải; API lịch sử được gọi; kết quả mới thay danh sách | unit |
| AC3 | Given Trang chủ đã có lịch hôm nay, When quay lại Trang chủ, Then dòng liều cũ vẫn hiện trong lúc tải; kết quả mới thay khi về | unit |
| AC4 | Given chưa có dữ liệu (lần đầu mở tab trong phiên), When vào tab, Then hiện trạng thái đang tải như hiện tại | unit |
| AC5 | Given đang hiện dữ liệu giữ lại, When lần làm mới ngầm nhận 403 hoặc consent dữ liệu sức khỏe bị rút, Then dữ liệu giữ lại bị xóa ngay và màn hiện trạng thái bị từ chối/cần đồng ý; không còn dòng liều hay hồ sơ cũ nào trên màn | unit |
| AC6 | Given người dùng là người thân đang xem patient A trên Trang chủ, When chuyển sang patient B (hoặc liên kết với A bị hủy), Then không hiện dữ liệu của A trong lúc tải dữ liệu B; kết quả trễ của A về sau không được hiện | unit |
| AC7 | Given đã có dữ liệu giữ lại của tài khoản X (hồ sơ, lịch sử, thuốc, danh mục), When đăng xuất, đổi sang tài khoản Y hoặc xóa tài khoản, Then mọi dữ liệu giữ lại của X bị xóa và Y không thấy dữ liệu của X ở bất kỳ tab nào | unit |
| AC8 | Given tính năng hoàn tất, When rà code thay đổi, Then không có dữ liệu sức khỏe nào (hồ sơ, liều, thuốc) được ghi vào file, SQLite, `SharedPreferences` hay secure storage bởi task này | manual (review code: không có API lưu trữ mới cho dữ liệu sức khỏe) |
| AC9 | Given danh mục dị ứng/bệnh nền đã tải trong phiên dưới 24 giờ, When mở lại form hồ sơ sức khỏe, Then không gọi lại `GET /allergens` / `GET /conditions` (danh mục); quá 24 giờ hoặc đổi tài khoản thì gọi lại | unit |
| AC10 | Given danh sách thuốc đã tải, When người dùng xác nhận một liều làm giảm tồn kho, hoặc sửa hồ sơ/thuốc, Then dữ liệu giữ lại được cập nhật theo kết quả (tồn kho mới hiện ở "Thuốc của tôi") mà không cần kéo để tải lại | unit |
| AC11 | Given đang hiện dữ liệu giữ lại, When kéo xuống để tải lại hoặc app quay lại từ nền, Then luôn gọi API và thay dữ liệu bằng kết quả mới | unit |
| AC12 | Given đang hiện dữ liệu giữ lại, When làm mới ngầm thất bại do mất mạng/lỗi 5xx, Then dữ liệu cũ vẫn hiện, có thông báo nhẹ không chặn thao tác (giả định Q3), kéo xuống thử lại được | unit |
| AC13 | Given các luồng hiện có (rút consent, đổi tài khoản, chuyển patient), When chạy toàn bộ `flutter test`, Then không có test nào fail thêm so với baseline của nhánh | unit |

## 8. Câu hỏi mở

Không có. Q1–Q4 đã được người dùng xác nhận theo giả định mặc định (2026-11-30), chuyển sang mục 9.

## 9. Giả định

- Q1 (đã chốt): vẫn gọi API qua PEP mỗi lần vào tab; dữ liệu giữ lại chỉ để hiện trong lúc chờ. "Thuốc của tôi" giữ như hiện tại (không gọi lại khi vào tab). Không cần audit xem cục bộ, `contract_change: no`.
- Q2 (đã chốt): danh mục dị ứng/bệnh nền giữ trong bộ nhớ theo phiên, tối đa 24 giờ; không ghi xuống máy.
- Q3 (đã chốt): làm mới ngầm thất bại thì hiện dòng nhỏ "Chưa cập nhật được · kéo xuống để thử lại" trên đầu danh sách, tự ẩn khi lần tải sau thành công.
- Q4 (đã chốt): tab Gia đình và màn theo dõi patient của người thân ngoài phạm vi, tách task sau.
- Người thân không sửa được danh sách thuốc của patient qua app (mobile chỉ dùng `GET /patients/{id}/medications` để đọc); danh sách thuốc của patient chỉ đổi do chính patient. Nếu sai, danh sách thuốc chuyển sang cách AC2 (giữ hiện + luôn tải lại khi vào tab).
- Tồn kho có thể đổi khi xác nhận liều; đây là nguồn thay đổi duy nhất ngoài thao tác sửa thuốc.
- Chưa xác minh `GET /medications` (đường tự đọc) có ghi `access_logs` cho lượt tự đọc hay không; với giả định Q1 = A, kết quả không đổi hành vi audit so với hiện tại.

## 10. Phát sinh

- `ProfileController.load()` đặt `loading = true` và xóa `error`/`notice` ngay cả khi chỉ làm mới; là nguyên nhân trực tiếp của placeholder nháy ở Trang chủ. Sửa trong phạm vi task.
- QD-41 trong nguồn nói về Redis cache của gợi ý món ăn; task này mượn giới hạn 24 giờ cho cache danh mục phía app. Cần người duyệt xác nhận cách áp dụng này.

## 11. Size

- `size`: M
- Lý do: chỉ một submodule (`frontend`), không đổi contract, không migration; nhưng chạm hai vùng rủi ro (Dữ liệu sức khỏe, Phân quyền người thân) và nhiều controller (Profile, AdherenceHistory, HomeSchedule, Medication, HealthSetup), nên không xếp S.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261130-client-data-cache requirement`, sau đó agent làm `03-plan.md` (`wf-plan`).
- Cập nhật lần cuối: 2026-11-30, Claude Code
