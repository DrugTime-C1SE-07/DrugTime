---
task: adhoc-20261202-ui-flows-and-landing
stage: plan
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-02 20:28 +0700
content_hash: sha256:fda987f478454798
inputs:
  01-requirement.md: sha256:88555f44db54b741
---

# adhoc-20261202-ui-flows-and-landing · Plan

## 1. Giải pháp

### T2 · Đổi Email qua OTP (`frontend/mobile`)

- Tách riêng hợp đồng tầng dữ liệu bằng `EmailChangeRepository` (`start`, `verifyCurrent`, `confirm`) và `RemoteEmailChangeRepository` gọi trực tiếp 3 endpoint đã có trong `api_contract/openapi.json` (`POST /me/email-change/otp`, `POST /me/email-change/verify-current`, `POST /me/email-change/confirm`). Không nhét thêm method bắt buộc vào `ProfileRepository` để không phá các `FakeProfileRepository` trong bộ test hồ sơ hiện có.
- Tạo `EmailChangeController` + `EmailChangeScope` quản lý state 3 bước:
  1. `enterNewEmail`: kiểm tra định dạng email (`ProfileDraft.validateEmail`), khác email hiện tại, gọi `start(newEmail)` → nhận `challengeId` và `expiresAt`.
  2. `verifyCurrentOtp`: nhập OTP 6 số gửi tới email hiện tại (tái sử dụng `OtpPinInput`), đếm ngược gửi lại / hết hạn, gọi `verifyCurrent(challengeId, otp)` → chuyển bước.
  3. `verifyNewOtp`: nhập OTP 6 số gửi tới email mới, gọi `confirm(challengeId, otp)` → hoàn tất, gọi `ProfileScope.read(context).load()` để đồng bộ email mới về `ProfileController`.
- Ánh xạ chính xác mã lỗi từ backend: `422 email_change_otp_invalid` / lỗi validation, `409 email_change_unavailable`, `429 email_change_rate_limited`, `503 service_unavailable`, `401`, mất mạng; không log OTP hay token.
- Trên `PersonalProfileScreen`: khi `profile.email` đã có và `EmailChangeScope.maybeOf(context) != null`, ô Email hiển thị ở chế độ chỉ đọc kèm nút/hành động `"Đổi email"` mở `EmailChangeScreen` (ngăn người dùng sửa trực tiếp rồi bấm `"Lưu thay đổi"` làm server trả `409 email_change_verification_required`). Nếu tài khoản đăng nhập bằng SĐT chưa có email (`profile.email == null`), giữ nguyên form hiện có hoặc hiển thị rõ hướng dẫn khi server yêu cầu xác minh.

### T3 · S06e Lịch sử kiểm tra tương tác (`frontend/mobile`)

- Tách thực thể `InteractionHistoryEntry` (kế thừa/thay thế `InteractionHistoryItem` hiện nằm trong `interaction_history_screen.dart` và giữ tương thích tên class `InteractionHistoryItem` cho test) với `toJson` / `fromJson`, lưu đủ 3 trạng thái `InteractionCheckStatus` (`found`, `noneFound`, `insufficientData`), `insufficientDataMedications`, `findings`, `allMedicationNames`, `userActions`, `disclaimer` (`nfr03Disclaimer`).
- Tạo `InteractionHistoryStore` (`MemoryInteractionHistoryStore` cho preview/test và `SharedPreferencesInteractionHistoryStore` cho app thật) lưu danh sách lịch sử tách riêng theo `patientId` (không bao giờ trộn giữa các bệnh nhân hoặc khi chuyển tài khoản).
- Tạo `InteractionHistoryController` + `InteractionHistoryScope` nối trong `DrugTimeApp`:
  - `setPatient(patientId)` tải lịch sử từ store cục bộ khi đổi người dùng; đăng xuất thì xóa trạng thái trên RAM.
  - `recordCheck(...)` lưu kết quả mới lên đầu danh sách (giới hạn hợp lý, ví dụ 50 bản ghi gần nhất mỗi bệnh nhân).
  - `updateUserActions(id, actions)` lưu lựa chọn người dùng từ `InteractionDetailSheet` (`S06e-1`) xuống store thay vì chỉ giữ trong state tạm của sheet.
  - `recheckNow(...)` gọi `MedicationController.checkInteractions(patientId: ...)` cho danh sách thuốc đang dùng (`isActive`), xử lý trạng thái loading/lỗi rõ ràng và lưu kết quả vào store.
- Nối `MedicationController.checkInteractions` với callback `onInteractionChecked` trong `DrugTimeApp` để mọi lần kiểm tra thuốc–thuốc (thêm thuốc, sửa thuốc, kiểm tra lại) đều tự động ghi lịch sử.
- Trên `InteractionHistoryScreen`: bỏ hoàn toàn `_sampleHistory()`. Dùng dữ liệu từ `InteractionHistoryScope.maybeOf(context)` (hoặc `initialItems` nếu test truyền trực tiếp). Bổ sung trạng thái rỗng toàn màn `S06e-empty` khi chưa có lần kiểm tra nào, hiển thị đúng kết quả `insufficientData` (không gộp thành `"An toàn"` theo QD-37), và giữ nguyên disclaimer NFR03.

### T4 · S06a & S09d (`frontend/mobile`)

- **S06a (`my_medications_screen.dart:137`)**:
  - Thay `_showNotBuilt('Danh mục thuốc')` bằng `_openDrugCatalog()`: gọi `showDrugCatalogSheet(context)` có sẵn; khi người dùng chọn một `DrugCatalogItem`, gọi `showDrugInfoSheet(context, item)` để xem thông tin chi tiết từ `GET /catalog/medications/{id}`. Xoá helper `_showNotBuilt`.
- **S09d (`dose_detail_screen.dart` & `adherence_history_screen.dart`)**:
  - Mở rộng `DoseDetailScreen` nhận dữ liệu thực tùy chọn (vẫn giữ default tương thích nếu test gọi tối giản, nhưng bỏ hoàn toàn fallback giả `'1 viên · Trước ăn tối'`, `'Trước ăn tối'`, `'Hôm qua · 20:00'`):
    - `schedule` (`LocalMedicationSchedule?`) và `medication` (`Medication?`) để dựng liều dùng (`strengthText`, `quantityPerDose`, `unit`, `timing.label` nếu có; thiếu thì hiển thị đúng dữ liệu hiện có, không bịa `"Trước ăn tối"`).
    - `recentDoses` (`List<HistoryDose>`): truyền từ lịch sử thực tế trong `AdherenceHistoryController` (các liều gần nhất cùng `medicationId`/`scheduleId` trước `dose.scheduledAt`); nếu rỗng thì hiển thị `'Chưa có lịch sử gần đây'` thay cho 3 dòng giả.
    - `note` (`String?`): truyền ghi chú nếu có, không có thì hiển thị `'Chưa có ghi chú cho liều này'`.
    - `canConfirm` (`bool`) và `onConfirm` (`Future<bool> Function()?`): tại `adherence_history_screen.dart`, tính `canConfirm` bằng `HomeScheduleController.canConfirm(dose, now)` khi đang xem lịch của chính bệnh nhân và `HomeScheduleScope.maybeOf(context)` khả dụng; khi bấm `"Xác nhận đã uống"`, gọi `HomeScheduleController.confirm(dose)` (đi qua `DoseOutbox` idempotent, bất biến #5) và chỉ chuyển trạng thái đã xác nhận khi kết quả thành công/pending đồng bộ; nếu thất bại thì hiện thông báo lỗi và giữ nút để thử lại. Nếu `canConfirm == false` (đã uống, bỏ lỡ quá 120 phút, chưa đến cửa sổ -30 phút, hoặc xem lịch người thân theo QD-27), ẩn hoặc vô hiệu hóa nút xác nhận.

### T9 · Landing (`frontend/landing`)

- Tạo `landing/lib/legal/content.ts` chứa nội dung Chính sách quyền riêng tư và Điều khoản dịch vụ đồng bộ 1-1 từ `frontend/mobile/lib/features/consent/presentation/widgets/legal_texts.dart` (email `drugtime@gmail.com`, hiệu lực `01/10/2026`).
- Sửa `landing/lib/seo/metadata.ts`: bỏ URL Free Fire và email `phucnguyenngoc2005@gmail.com`; đặt `contactEmail: "mailto:drugtime@gmail.com"`, `downloadPath: "/download"`, và xóa `appStore`/`googlePlay` giả.
- Sửa `landing/components/ui/StoreButtons.tsx`, `landing/components/layout/Footer.tsx`, `landing/components/sections/CTADownload.tsx`, `landing/app/download/page.tsx`: mọi CTA tải app trỏ về `/download` với thông điệp rõ ràng iOS & Android `"Sắp ra mắt"` (kèm link liên hệ `drugtime@gmail.com`).
- Sửa `landing/app/privacy-policy/page.tsx` (giữ `id="dong-y"` cho mục sử dụng dữ liệu theo mục đích) và `landing/app/terms/page.tsx` để render nội dung từ `landing/lib/legal/content.ts`.
- Thêm unit test `landing/lib/legal/content.test.ts` (Vitest) kiểm tra metadata, không còn chuỗi placeholder Free Fire/email cá nhân và đủ các mục pháp lý.

### Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`):

| Quy tắc (nguồn) | Trạng thái | AC | Bước checklist | Test dự kiến |
|---|---|---|---|---|
| QD-44 (Mục 1) & `/me/email-change/*` trong `api_contract/openapi.json` | ✅ | AC1, AC2, AC3 | P1–P6 | `email_change_test.dart`, `profile_screens_test.dart` |
| QD-37 (Mục 11): 3 trạng thái kết quả tương tác + disclaimer NFR03 | ✅ | AC4, AC5 | P7–P11 | `interaction_history_store_test.dart`, `interaction_history_screen_test.dart` |
| QD-01, QD-02, QD-03, QD-10 (Mục 5): cửa sổ xác nhận [-30p, +120p] & trạng thái liều | ✅ | AC7, AC8 | P13–P14 | `dose_detail_screen_test.dart` |
| QD-27 (Mục 8): người thân chỉ xem, không xác nhận hộ | ✅ | AC8 | P13–P14 | `dose_detail_screen_test.dart` |
| Văn bản pháp lý đồng bộ `legal_texts.dart` (`CURRENT_DOCUMENT_VERSION`) | ✅ | AC9 | P15–P18 | `content.test.ts` |

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` | Baseline `QD-2026-10-03-v1`: QD-01/02/03/10 (cửa sổ -30/+120 phút), QD-27 (người thân chỉ xem), QD-37 (3 trạng thái tương tác + disclaimer), QD-44 (tài khoản). |
| `backend/src/drugtime/modules/identity/adapters/inbound/email_change_http.py`, `application/email_change.py`, `application/profile.py` | Backend đã có đủ `/me/email-change/otp` (201), `/verify-current` (200), `/confirm` (204); yêu cầu user đã có `verified_email == profile.email`. |
| `frontend/mobile/lib/features/profile/presentation/screens/personal_profile_screen.dart`, `test/features/profile/profile_screens_test.dart` | `PersonalProfileScreen` đang cho sửa email trực tiếp và test cũ ở dòng 84-113 đang giả lập lưu email qua `PUT /profile`; cần đổi theo hợp đồng OTP thật và cập nhật test đó. |
| `frontend/mobile/lib/features/auth/presentation/widgets/otp_pin_input.dart` | Widget nhập OTP 6 số thuần UI, tái sử dụng được trực tiếp cho `EmailChangeScreen`. |
| `frontend/mobile/lib/features/interaction_check/presentation/screens/interaction_history_screen.dart`, `domain/entities/interaction_check_result.dart`, `test/features/interaction_check/interaction_history_screen_test.dart` | Đang khởi tạo `_sampleHistory()` cứng (4 item); `InteractionDetailSheet` giữ `_selectedActions` trong state cục bộ không lưu. |
| `frontend/mobile/lib/features/medication/presentation/state/medication_controller.dart`, `add_medication_screen.dart`, `edit_medication_screen.dart` | `MedicationController.checkInteractions` là điểm gọi chung cho kiểm tra tương tác; có sẵn `medications` để tra tên thuốc. |
| `frontend/mobile/lib/features/medication/presentation/screens/my_medications_screen.dart`, `widgets/drug_catalog_sheet.dart`, `widgets/drug_info_sheet.dart` | Line 137 gọi `_showNotBuilt('Danh mục thuốc')`; `showDrugCatalogSheet` và `showDrugInfoSheet` đã sẵn sàng và được test riêng. |
| `frontend/mobile/lib/features/adherence_history/presentation/screens/dose_detail_screen.dart`, `adherence_history_screen.dart`, `state/adherence_history_controller.dart`, `home/presentation/home_schedule_controller.dart` | `DoseDetailScreen` hardcode `'1 viên · Trước ăn tối'`, `'Trước ăn tối'`, 3 dòng lịch sử giả; `AdherenceHistoryController` đã có `scheduleById` và `history`; `HomeScheduleController` đã có `canConfirm` và `confirm`. |
| `frontend/mobile/lib/app/app.dart`, `app/router.dart`, `main.dart` | Điểm nối scope (`ProfileScope`, `MedicationScope`, `AdherenceHistoryScope`, `HomeScheduleScope`) và khởi tạo repository/store thật. |
| `frontend/landing/lib/seo/metadata.ts`, `components/ui/StoreButtons.tsx`, `components/layout/Footer.tsx`, `components/sections/CTADownload.tsx`, `app/download/page.tsx`, `app/privacy-policy/page.tsx`, `app/terms/page.tsx`, `app/globals.css` | `metadata.ts` chứa link Free Fire và email cá nhân; `/privacy-policy` và `/terms` chưa có nội dung; `.legal` CSS đã có sẵn trong `globals.css`. |
| `frontend/mobile/lib/features/consent/presentation/widgets/legal_texts.dart` | Nguồn văn bản chính thức `termsOfService` và `privacyPolicy` (hiệu lực `01/10/2026`, `drugtime@gmail.com`). |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule; được dùng glob, ví dụ `src/<module>/auth/**`. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| `frontend` | `mobile/lib/features/profile/domain/entities/email_change.dart` | Thêm | Thực thể challenge & lỗi đổi email OTP |
| `frontend` | `mobile/lib/features/profile/domain/repositories/email_change_repository.dart` | Thêm | Interface `EmailChangeRepository` (start, verifyCurrent, confirm) |
| `frontend` | `mobile/lib/features/profile/data/repositories/remote_email_change_repository.dart` | Thêm | Gọi API `/me/email-change/*` và ánh xạ lỗi theo contract |
| `frontend` | `mobile/lib/features/profile/presentation/state/email_change_controller.dart` | Thêm | `EmailChangeController` và `EmailChangeScope` quản lý 3 bước OTP |
| `frontend` | `mobile/lib/features/profile/presentation/screens/email_change_screen.dart` | Thêm | Giao diện đổi email OTP (email mới → OTP cũ → OTP mới) |
| `frontend` | `mobile/lib/features/profile/presentation/screens/personal_profile_screen.dart` | Sửa | Thêm nút/luồng "Đổi email" qua OTP và làm mới hồ sơ sau đổi |
| `frontend` | `mobile/lib/features/interaction_check/domain/entities/interaction_history_entry.dart` | Thêm | Thực thể `InteractionHistoryItem` & `InteractionFilter` có JSON serialization |
| `frontend` | `mobile/lib/features/interaction_check/data/repositories/interaction_history_store.dart` | Thêm | Store cục bộ theo `patientId` (`MemoryInteractionHistoryStore`, `SharedPreferencesInteractionHistoryStore`) |
| `frontend` | `mobile/lib/features/interaction_check/presentation/state/interaction_history_controller.dart` | Thêm | `InteractionHistoryController` & `InteractionHistoryScope` quản lý tải/lưu/kiểm tra lại |
| `frontend` | `mobile/lib/features/interaction_check/presentation/screens/interaction_history_screen.dart` | Sửa | Bỏ `_sampleHistory()`, hỗ trợ `S06e-empty`, `insufficientData`, lưu `userActions`, nối recheck thật |
| `frontend` | `mobile/lib/features/medication/presentation/state/medication_controller.dart` | Sửa | Thêm callback `onInteractionChecked` khi `checkInteractions` chạy |
| `frontend` | `mobile/lib/features/medication/presentation/screens/add_medication_screen.dart` | Sửa | Truyền `candidateMedicationName` khi kiểm tra tương tác để ghi lịch sử đầy đủ tên |
| `frontend` | `mobile/lib/features/medication/presentation/screens/edit_medication_screen.dart` | Sửa | Truyền `candidateMedicationName` khi kiểm tra tương tác lúc sửa thuốc |
| `frontend` | `mobile/lib/features/medication/presentation/screens/my_medications_screen.dart` | Sửa | Nối line 137 sang `showDrugCatalogSheet` → `showDrugInfoSheet`, bỏ `_showNotBuilt` |
| `frontend` | `mobile/lib/features/adherence_history/presentation/screens/dose_detail_screen.dart` | Sửa | Thay dữ liệu hardcode & confirm giả bằng dữ liệu liều/lịch/lịch sử thật và xác nhận thật |
| `frontend` | `mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart` | Sửa | Truyền schedule, medication, recentDoses, `canConfirm` và `onConfirm` thật vào `DoseDetailScreen` |
| `frontend` | `mobile/lib/app/app.dart` | Sửa | Nối `EmailChangeScope`, `InteractionHistoryScope` và callback ghi lịch sử kiểm tra |
| `frontend` | `mobile/lib/app/router.dart` | Sửa | Thêm route `AppRoutes.emailChange` |
| `frontend` | `mobile/lib/main.dart` | Sửa | Khởi tạo `RemoteEmailChangeRepository` và `SharedPreferencesInteractionHistoryStore` |
| `frontend` | `mobile/test/features/profile/email_change_test.dart` | Thêm | Unit/widget tests cho repository, controller và UI đổi email OTP |
| `frontend` | `mobile/test/features/profile/profile_screens_test.dart` | Sửa | Cập nhật test trường email trên `PersonalProfileScreen` khớp luồng OTP |
| `frontend` | `mobile/test/features/interaction_check/interaction_history_store_test.dart` | Thêm | Unit tests store theo `patientId` và `InteractionHistoryController` |
| `frontend` | `mobile/test/features/interaction_check/interaction_history_screen_test.dart` | Sửa | Cập nhật test cho empty state, `insufficientData`, lưu action và recheck thật |
| `frontend` | `mobile/test/features/medication/medication_screens_test.dart` | Sửa | Thêm test chạm `"Tra cứu danh mục thuốc"` mở `DrugCatalogSheet` → `DrugInfoSheet` |
| `frontend` | `mobile/test/features/adherence_history/dose_detail_screen_test.dart` | Sửa | Cập nhật test `DoseDetailScreen` với dữ liệu thật, lịch sử gần đây thật và `canConfirm` |
| `frontend` | `landing/lib/seo/metadata.ts` | Sửa | Gỡ link Free Fire & email cá nhân; dùng `drugtime@gmail.com` và `/download` |
| `frontend` | `landing/lib/legal/content.ts` | Thêm | Dữ liệu Chính sách quyền riêng tư & Điều khoản sử dụng đồng bộ `legal_texts.dart` |
| `frontend` | `landing/components/ui/StoreButtons.tsx` | Sửa | Trỏ nút tải về `/download` với nhãn `"Sắp ra mắt"` |
| `frontend` | `landing/components/layout/Footer.tsx` | Sửa | Thay link store giả bằng liên kết `/download` |
| `frontend` | `landing/components/sections/CTADownload.tsx` | Sửa | Cập nhật mô tả trạng thái phát hành `"Sắp ra mắt trên iOS & Android"` |
| `frontend` | `landing/app/download/page.tsx` | Sửa | Hiển thị trang tải ứng dụng trạng thái `"Sắp ra mắt"` rõ ràng |
| `frontend` | `landing/app/privacy-policy/page.tsx` | Sửa | Render đầy đủ Chính sách quyền riêng tư (giữ `id="dong-y"`) |
| `frontend` | `landing/app/terms/page.tsx` | Sửa | Render đầy đủ Điều khoản dịch vụ |
| `frontend` | `landing/lib/legal/content.test.ts` | Thêm | Unit test kiểm tra metadata sạch và nội dung pháp lý đầy đủ |

## 4. Checklist

- [ ] P1 [frontend] Tạo `email_change.dart` và `email_change_repository.dart` (entity, challenge, failure codes, interface) — file: `mobile/lib/features/profile/domain/entities/email_change.dart`, `mobile/lib/features/profile/domain/repositories/email_change_repository.dart` — AC: AC1, AC2, AC3 — xong khi: compile sạch, đủ các lỗi `401/403/409/422/429/503/network`.
- [ ] P2 [frontend] Tạo `RemoteEmailChangeRepository` gọi `POST /me/email-change/otp`, `/verify-current`, `/confirm` — file: `mobile/lib/features/profile/data/repositories/remote_email_change_repository.dart` — AC: AC1, AC2, AC3 — xong khi: unit test HTTP mock pass đủ nhánh thành công và lỗi.
- [ ] P3 [frontend] Tạo `EmailChangeController` + `EmailChangeScope` và màn `EmailChangeScreen` tái sử dụng `OtpPinInput` — file: `mobile/lib/features/profile/presentation/state/email_change_controller.dart`, `mobile/lib/features/profile/presentation/screens/email_change_screen.dart` — AC: AC1, AC2, AC3 — xong khi: đi hết 3 bước và hiện lỗi rõ khi sai OTP / bị rate-limit / unavailable.
- [ ] P4 [frontend] Cập nhật `PersonalProfileScreen` thêm nút `"Đổi email"` mở luồng OTP và làm mới `ProfileController` sau khi hoàn tất; nối `EmailChangeScope` & route trong `app.dart`, `router.dart`, `main.dart` — file: `mobile/lib/features/profile/presentation/screens/personal_profile_screen.dart`, `mobile/lib/app/app.dart`, `mobile/lib/app/router.dart`, `mobile/lib/main.dart` — AC: AC1, AC2 — xong khi: widget test luồng mở từ `PersonalProfileScreen` pass.
- [ ] P5 [frontend] Cập nhật `profile_screens_test.dart` và viết `email_change_test.dart` — file: `mobile/test/features/profile/email_change_test.dart`, `mobile/test/features/profile/profile_screens_test.dart` — AC: AC1, AC2, AC3, AC10 — xong khi: `flutter test test/features/profile/` pass.
- [ ] P6 [frontend] Tạo `interaction_history_entry.dart` và `interaction_history_store.dart` (`Memory` + `SharedPreferences` tách theo `patientId`) — file: `mobile/lib/features/interaction_check/domain/entities/interaction_history_entry.dart`, `mobile/lib/features/interaction_check/data/repositories/interaction_history_store.dart` — AC: AC4, AC5 — xong khi: đọc/ghi JSON giữ nguyên 3 trạng thái và không lẫn giữa 2 `patientId`.
- [ ] P7 [frontend] Tạo `InteractionHistoryController` + `InteractionHistoryScope` và nối `MedicationController.onInteractionChecked` (cùng tên thuốc ứng viên ở `add_medication_screen.dart` / `edit_medication_screen.dart`) trong `app.dart` và `main.dart` — file: `mobile/lib/features/interaction_check/presentation/state/interaction_history_controller.dart`, `mobile/lib/features/medication/presentation/state/medication_controller.dart`, `mobile/lib/features/medication/presentation/screens/add_medication_screen.dart`, `mobile/lib/features/medication/presentation/screens/edit_medication_screen.dart`, `mobile/lib/app/app.dart`, `mobile/lib/main.dart` — AC: AC5 — xong khi: mọi lần `checkInteractions` đều ghi một bản ghi thực vào controller/store của `patientId` đang chọn.
- [ ] P8 [frontend] Cập nhật `InteractionHistoryScreen` bỏ `_sampleHistory()`, thêm `S06e-empty`, hiển thị đúng trạng thái `insufficientData`, lưu `userActions` qua controller và nối `"Kiểm tra lại ngay"` tới `recheckNow` — file: `mobile/lib/features/interaction_check/presentation/screens/interaction_history_screen.dart` — AC: AC4, AC5 — xong khi: không còn `_sampleHistory()` và snackbar giả.
- [ ] P9 [frontend] Viết/cập nhật test `interaction_history_store_test.dart` và `interaction_history_screen_test.dart` — file: `mobile/test/features/interaction_check/interaction_history_store_test.dart`, `mobile/test/features/interaction_check/interaction_history_screen_test.dart` — AC: AC4, AC5, AC10 — xong khi: `flutter test test/features/interaction_check/` pass.
- [ ] P10 [frontend] Tại `my_medications_screen.dart:137`, nối `_CatalogLink` sang `showDrugCatalogSheet` → `showDrugInfoSheet`, xóa `_showNotBuilt`, và thêm widget test trong `medication_screens_test.dart` — file: `mobile/lib/features/medication/presentation/screens/my_medications_screen.dart`, `mobile/test/features/medication/medication_screens_test.dart` — AC: AC6, AC10 — xong khi: `flutter test test/features/medication/` pass.
- [ ] P11 [frontend] Cập nhật `DoseDetailScreen` và `AdherenceHistoryScreen` để hiển thị liều lượng/lịch/ghi chú/lịch sử gần đây thật và thực hiện xác nhận liều thật qua `HomeScheduleController` khi `canConfirm == true` — file: `mobile/lib/features/adherence_history/presentation/screens/dose_detail_screen.dart`, `mobile/lib/features/adherence_history/presentation/screens/adherence_history_screen.dart` — AC: AC7, AC8 — xong khi: không còn `'1 viên · Trước ăn tối'`, `'Hôm qua · 20:00'` cứng và bấm xác nhận gọi đúng callback thực.
- [ ] P12 [frontend] Cập nhật `dose_detail_screen_test.dart` phủ dữ liệu thật, lịch sử rỗng/có dữ liệu, `canConfirm == true/false` và nhánh xác nhận lỗi — file: `mobile/test/features/adherence_history/dose_detail_screen_test.dart` — AC: AC7, AC8, AC10 — xong khi: `flutter test test/features/adherence_history/` pass.
- [ ] P13 [frontend] Sửa Landing: `metadata.ts`, `StoreButtons.tsx`, `Footer.tsx`, `CTADownload.tsx`, `download/page.tsx` bỏ Free Fire & email cá nhân — file: `landing/lib/seo/metadata.ts`, `landing/components/ui/StoreButtons.tsx`, `landing/components/layout/Footer.tsx`, `landing/components/sections/CTADownload.tsx`, `landing/app/download/page.tsx` — AC: AC9 — xong khi: không còn URL Free Fire hay email cá nhân trong toàn bộ `landing/`.
- [ ] P14 [frontend] Tạo `landing/lib/legal/content.ts`, điền nội dung `/privacy-policy` (có `#dong-y`) và `/terms`, viết test `landing/lib/legal/content.test.ts` — file: `landing/lib/legal/content.ts`, `landing/app/privacy-policy/page.tsx`, `landing/app/terms/page.tsx`, `landing/lib/legal/content.test.ts` — AC: AC9, AC10 — xong khi: kiểm tra nội dung khớp `legal_texts.dart` và test pass (hoặc báo trạng thái cài đặt `node_modules`).

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `RemoteEmailChangeRepository` gửi đúng payload, đọc `challenge_id`/`expires_at`, map đúng 401/403/409/422/429/503 | AC1, AC2, AC3 | `frontend` (`mobile/test/features/profile/email_change_test.dart`) |
| `EmailChangeController` & `EmailChangeScreen` chạy đủ 3 bước OTP, báo lỗi khi OTP sai / hết lượt, refresh profile khi xong | AC1, AC2, AC3 | `frontend` (`mobile/test/features/profile/email_change_test.dart`) |
| `PersonalProfileScreen` hiện trường email xác minh + nút `"Đổi email"` mở `EmailChangeScreen`, vẫn lưu được tên/SĐT khi email không đổi | AC1, AC2 | `frontend` (`mobile/test/features/profile/profile_screens_test.dart`) |
| `SharedPreferencesInteractionHistoryStore` & `InteractionHistoryController` lưu/đọc JSON, giữ đủ 3 trạng thái (`found`/`noneFound`/`insufficientData`), tách theo `patientId`, `recheckNow` gọi repository thật | AC4, AC5 | `frontend` (`mobile/test/features/interaction_check/interaction_history_store_test.dart`) |
| `InteractionHistoryScreen` hiện `S06e-empty` khi rỗng, lọc chip, hiện `insufficientData` tách biệt `"An toàn"`, lưu `userActions`, gọi recheck thật | AC4, AC5 | `frontend` (`mobile/test/features/interaction_check/interaction_history_screen_test.dart`) |
| `MyMedicationsScreen` bấm `"Tra cứu danh mục thuốc"` mở `DrugCatalogSheet` và chọn thuốc mở `DrugInfoSheet` | AC6 | `frontend` (`mobile/test/features/medication/medication_screens_test.dart`) |
| `DoseDetailScreen` hiển thị đúng liều/hướng dẫn/ghi chú/lịch sử gần đây thực tế, xử lý `canConfirm == true/false` và xác nhận thất bại | AC7, AC8 | `frontend` (`mobile/test/features/adherence_history/dose_detail_screen_test.dart`) |
| Landing `content.test.ts` kiểm tra `siteConfig` sạch Free Fire/email cá nhân và nội dung `privacyPolicy`/`termsOfService` | AC9, AC10 | `frontend` (`landing/lib/legal/content.test.ts`) |

### Tích hợp

Không có — toàn bộ thay đổi nằm trên client `frontend` dùng các endpoint API có sẵn (`contract_change: no`), không có AC mức `integration`.

## 6. Migration

Không có — không sửa schema hay backend.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| `superproject` | `feat/adhoc-20261202-ui-flows-and-landing` |
| `frontend` | `feat/adhoc-20261202-ui-flows-and-landing` |

## 8. Rủi ro

- **Nhánh hiện tại của workspace (`4.06-unmock-food-interactions`)**: `4.06-unmock-food-interactions` đang đi trước `main` 1 commit chưa merge; trước khi sửa code ở bước implement cần hỏi/chốt tạo nhánh mới từ `main` hay trên `4.06` theo `wf-git`, và không đụng vào thay đổi bẩn có sẵn ở `docs`, `tests`, `Team1_DTU.zip`.
- **Sửa test cũ trong `profile_screens_test.dart` và `dose_detail_screen_test.dart`**: các test cũ đang assert hành vi placeholder cũ (sửa email trực tiếp qua `PUT /profile`, `'1 viên · Trước ăn tối'` cứng); cần cập nhật rõ ràng để không làm giảm độ phủ test hiện có.
- **`frontend/landing` thiếu `node_modules` trong workspace**: cần `npm ci` (hoặc môi trường có sẵn `eslint`/`tsc`/`vitest`) ở bước verify, nếu không có mạng/lệnh sẽ báo rõ phần chưa chạy được theo nguyên tắc trung thực.
- **Kích thước task gộp (L)**: gồm 4 phần khá độc lập nên cần giữ thay đổi gọn theo từng phần P1–P14, chạy test theo từng feature sau mỗi cụm bước và chạy toàn bộ `flutter test` trước khi kết thúc implement.

## 9. Câu hỏi mở

Không có.

## 10. Phát sinh

- `Team1_DTU.zip`, `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx` và con trỏ `tests` đã bẩn từ trước trong workspace; giữ nguyên, không chỉnh sửa hay commit kèm.

## Bước tiếp theo

- Đang chờ: người duyệt xem và duyệt bản kế hoạch kỹ thuật.
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261202-ui-flows-and-landing plan`, sau đó agent bắt đầu giai đoạn `implement` (`wf-implement`).
- Cập nhật lần cuối: 2026-12-02 20:26, Antigravity
