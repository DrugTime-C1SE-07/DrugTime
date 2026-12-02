---
task: adhoc-20261202-ui-flows-and-landing
title: Hoàn thiện Đổi Email OTP (T2), S06e (T3), S09d & S06a (T4) và Landing (T9)
type: feature
stage: requirement
size: L
contract_change: no
affected: [frontend]
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-02 20:22 +0700
content_hash: sha256:88555f44db54b741
---

# adhoc-20261202-ui-flows-and-landing · Hoàn thiện Đổi Email OTP (T2), S06e (T3), S09d & S06a (T4) và Landing (T9)

## 1. Mục tiêu

Hoàn thiện 4 hạng mục còn dang dở/mock trên `frontend` theo đúng kế hoạch đã chốt:
1. **T2 — Đổi Email qua OTP (Mobile)**: Người dùng có thể đổi email đăng nhập từ màn `Thông tin cá nhân` qua quy trình xác thực OTP 2 bước (email cũ → email mới) bằng các endpoint `/me/email-change/*` có sẵn trên backend, thay vì bị lỗi 409 khi bấm "Lưu thay đổi".
2. **T3 — S06e Lịch sử kiểm tra tương tác (Mobile)**: Thay dữ liệu mẫu `_sampleHistory()` và thông báo giả ở `InteractionHistoryScreen` bằng lịch sử kiểm tra lưu cục bộ trên máy (mỗi lần kiểm tra thuốc–thuốc / kiểm tra lại tủ thuốc) và nối nút "Kiểm tra lại ngay" với `MedicationController.checkInteractions` thật.
3. **T4 — S06a & S09d (Mobile)**: Bỏ `_showNotBuilt('Danh mục thuốc')` tại `my_medications_screen.dart:137` để mở tra cứu danh mục `DrugCatalogSheet` → `DrugInfoSheet`; đồng thời thay dữ liệu hardcode và nút xác nhận giả trên `DoseDetailScreen` (S09d) bằng thông tin liều/lịch thực tế, lịch sử gần đây thực tế của thuốc và thao tác xác nhận liều thật.
4. **T9 — Landing (`frontend/landing`)**: Gỡ toàn bộ link/email placeholder (Free Fire store URLs, email cá nhân) để dùng email `drugtime@gmail.com` và trạng thái `/download` ("Sắp ra mắt"), đồng thời điền đầy đủ nội dung `/privacy-policy` và `/terms` đồng bộ với `legal_texts.dart`.

## 2. Phạm vi

### Trong phạm vi

- **T2 (Đổi Email OTP — `frontend/mobile`)**:
  - Thêm layer repository/model gọi `POST /me/email-change/otp`, `POST /me/email-change/verify-current`, `POST /me/email-change/confirm` (và giữ ánh xạ lỗi 401/403/409/422/429/503 theo contract).
  - Thêm luồng UI nhập email mới + xác thực 6 số OTP của email hiện tại + xác thực 6 số OTP của email mới, khởi chạy từ `PersonalProfileScreen` (nút/hành động "Đổi email" bên cạnh hoặc từ trường Email; trường Email trên form hồ sơ không cho sửa trơn rồi gửi `PUT /profile` làm văng 409).
  - Cập nhật lại `ProfileController` / hồ sơ sau khi đổi email thành công.
  - Trường hợp tài khoản chưa có email xác minh (`profile.email == null` — đăng nhập bằng SĐT): xử lý rõ ràng theo hành vi backend (`email_change_unavailable` / giữ khả năng bổ sung nếu contract hỗ trợ hoặc báo hướng dẫn rõ ràng).
- **T3 (S06e — `frontend/mobile`)**:
  - Tạo store cục bộ bền vững theo `patientId` (ví dụ `SharedPreferences` hoặc SQLite/local store) lưu danh sách `InteractionHistoryItem` khi app thực hiện kiểm tra tương tác (`MedicationController.checkInteractions`, từ luồng thêm/sửa thuốc hoặc nút "Kiểm tra lại ngay" trên S06e).
  - Cập nhật `InteractionHistoryScreen` (Figma `846:17942`, `846:18119`, `846:18296` và tương thích Simple Mode `1081:21920`) đọc từ store cục bộ thay `_sampleHistory()`, hỗ trợ trạng thái rỗng (`S06e-empty`), lọc (`Tất cả`, `Cần theo dõi`, `An toàn`), nhóm theo tháng, mở `InteractionDetailSheet` (`S06e-1`), lưu lựa chọn hành động người dùng (`userActions`) nếu có, và nối "Kiểm tra lại ngay" tới kiểm tra tương tác thật của tủ thuốc đang dùng.
- **T4 (S06a & S09d — `frontend/mobile`)**:
  - **S06a**: Tại `my_medications_screen.dart:137`, thay `_showNotBuilt('Danh mục thuốc')` bằng mở `showDrugCatalogSheet(context)` có sẵn; khi người dùng chọn một `DrugCatalogItem`, mở `showDrugInfoSheet(context, item)` để xem thông tin chi tiết từ danh mục (`GET /catalog/medications/{id}`), kèm tùy chọn hoặc điều hướng thêm thuốc nếu phù hợp (giữ `DrugCatalogSheet` hoạt động bình thường cho luồng thêm/quét thuốc).
  - **S09d**: Cập nhật `DoseDetailScreen` (Figma `74:7713` / `1081:22619`) và nơi gọi (`adherence_history_screen.dart`) để hiển thị dữ liệu thật: hàm lượng/đơn vị/số lượng mỗi liều & quan hệ bữa ăn (`mealRelation`) & ghi chú (`notes`) từ `LocalMedicationSchedule` / `Medication`; danh sách "Lịch sử gần đây" lấy từ các liều gần nhất của cùng thuốc/lịch trong `AdherenceHistory` (ẩn hoặc hiện trạng thái trống nếu chưa có); và nút "Xác nhận đã uống" gọi xác nhận liều thật (qua `HomeScheduleController` / `DoseOutbox`) trong đúng cửa sổ xác nhận hợp lệ (hoặc ẩn/vô hiệu khi đang xem dữ liệu người thân / đã xác nhận / quá hạn hoặc chưa tới cửa sổ).
- **T9 (Landing — `frontend/landing`)**:
  - Sửa `frontend/landing/lib/seo/metadata.ts`: bỏ link Free Fire khỏi `appStore`/`googlePlay`, thay `contactEmail` thành `mailto:drugtime@gmail.com`.
  - Cập nhật `StoreButtons.tsx`, `Footer.tsx`, `app/download/page.tsx`, `CTADownload.tsx` để liên kết tải App Store / Google Play trỏ về `/download` và hiển thị rõ trạng thái "Sắp ra mắt" (vô hiệu hóa liên kết store ngoài giả, không dẫn nhầm tới ứng dụng khác).
  - Cập nhật `app/privacy-policy/page.tsx` và `app/terms/page.tsx` với đầy đủ nội dung tiếng Việt lấy từ `frontend/mobile/lib/features/consent/presentation/widgets/legal_texts.dart` (bao gồm anchor `#dong-y` trên `/privacy-policy`).
- **Tests**: Unit/widget tests trong `frontend/mobile/test/` và tests/lint/typecheck trong `frontend/landing`.

### Ngoài phạm vi

- Không thay đổi backend, database migration hay `api_contract/openapi.json`.
- Không làm mới màn hình S06a riêng tách biệt (người dùng đã chọn dùng `DrugCatalogSheet` + `DrugInfoSheet` có sẵn).
- Không sửa layout tổng thể Landing page theo file Figma `Activity` (chỉ cập nhật link, trạng thái `/download`, email liên hệ và nội dung trang pháp lý).
- Không thay đổi màn `S06 · Thuốc của tôi` ngoài dòng `my_medications_screen.dart:137` (task `adhoc-20261127-my-meds-redesign` đang xử lý riêng phần redesign S06).

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `backend/src/drugtime/modules/identity/adapters/inbound/email_change_http.py`, `application/email_change.py`, `application/profile.py` | Backend đã có đủ 3 endpoint `/me/email-change/otp` (201), `/verify-current` (200), `/confirm` (204). `PUT /profile` trả 409 `email_change_verification_required` nếu email đổi; `EmailChange._ready` yêu cầu tài khoản đã có email xác minh khớp `users.email`. |
| `api_contract/openapi.json` | Đã đặc tả đầy đủ request/response/error cho `/me/email-change/*`, `/catalog/medications`, `/catalog/medications/{id}`, `/patients/{patient_id}/interaction-checks`, `/adherence`, `/dose-logs/batch-sync`. |
| `frontend/mobile/lib/features/profile/presentation/screens/personal_profile_screen.dart`, `data/models/profile_api_mapper.dart`, `domain/entities/profile_failure.dart` | `PersonalProfileScreen` đang cho gõ trực tiếp ô Email và gửi `PUT /profile`. `ProfileFailureKind.emailChangeVerification` đã có nhưng chưa có repository/UI cho `/me/email-change/*`. |
| `frontend/mobile/lib/features/auth/presentation/screens/otp_verification_screen.dart` | Mẫu màn hình nhập 6 chữ số OTP + đếm ngược gửi lại mã có sẵn trong app. |
| `frontend/mobile/lib/features/interaction_check/presentation/screens/interaction_history_screen.dart`, `test/features/interaction_check/interaction_history_screen_test.dart` | `InteractionHistoryScreen` đang khởi tạo `_items = widget.initialItems ?? _sampleHistory()` (4 mẫu cứng) và `_handleRecheck()` chỉ hiện `SnackBar`. |
| Figma `Prototype_DrugTime` (`846:17942` S06e, `846:18119` S06e-1, `846:18296` S06e-empty, `1081:21920` SM v3 S06e) | Đặc tả giao diện danh sách lịch sử kiểm tra, chip lọc, empty state, detail sheet, nút "Kiểm tra lại ngay". |
| `frontend/mobile/lib/features/medication/presentation/screens/my_medications_screen.dart:137`, `widgets/drug_catalog_sheet.dart`, `widgets/drug_info_sheet.dart` | Line 137 vẫn gọi `_showNotBuilt('Danh mục thuốc')`. `showDrugCatalogSheet` và `showDrugInfoSheet` đã có sẵn và nối `GET /catalog/medications` + `GET /catalog/medications/{id}`. |
| `frontend/mobile/lib/features/adherence_history/presentation/screens/dose_detail_screen.dart`, `adherence_history_screen.dart:212`, `state/adherence_history_controller.dart`, Figma `74:7713` / `1081:22619` | `DoseDetailScreen` đang hardcode `'1 viên · Trước ăn tối'`, `'Trước ăn tối'`, `'Chưa có ghi chú cho liều này'`, 3 dòng `_RecentHistoryRow` giả, và `adherence_history_screen.dart:212` không truyền `onConfirm` hay dữ liệu thuốc/lịch/lịch sử thật. `AdherenceHistoryController` đã có `scheduleById(id)` và `history`. |
| `frontend/landing/lib/seo/metadata.ts`, `components/ui/StoreButtons.tsx`, `components/layout/Footer.tsx`, `app/download/page.tsx`, `app/privacy-policy/page.tsx`, `app/terms/page.tsx` | `metadata.ts` đang gắn link Free Fire và email cá nhân; `/privacy-policy` ghi "Nội dung đang được cập nhật."; `/terms` trống. |
| `frontend/mobile/lib/features/consent/presentation/widgets/legal_texts.dart` | Nguồn văn bản chính thức `termsOfService` và `privacyPolicy` (hiệu lực `01/10/2026`, liên hệ `drugtime@gmail.com`). |

## 4. Quyết định nghiệp vụ áp dụng

- Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`):
  - **QD-01 / QD-02 / QD-03 / QD-10** (Mục 5 — Xác nhận liều, ✅): Cho xác nhận sớm tối đa 30 phút trước giờ dự kiến; mốc tính là giờ dự kiến; sau 120 phút trạng thái tuân thủ là `bo_lo`. → Áp vào **S09d**: chỉ cho bấm xác nhận trong luồng xác nhận hợp lệ (hoặc dùng đúng điều kiện `HomeScheduleController.canConfirm`), hiển thị đúng trạng thái thực tế của liều.
  - **QD-27** (Mục 8 — Người thân, ✅): Giai đoạn 1 người thân **chỉ xem**, không xác nhận hộ. → Áp vào **S09d**: nếu đang xem lịch của người thân (không phải lịch của chính mình / không có `onConfirm`), ẩn hoặc vô hiệu hóa thao tác xác nhận liều.
  - **QD-37** (Mục 11 — Tương tác thuốc, ✅): Kết quả 3 trạng thái tách rõ ("có tương tác", "đã kiểm tra, chưa thấy tương tác", "chưa đủ dữ liệu") và luôn có disclaimer y khoa tham khảo. → Áp vào **T3 (S06e)**: lưu và hiển thị đúng cả 3 trạng thái kết quả (bao gồm `insufficientData`), không coi "chưa đủ dữ liệu" là "an toàn".
  - **QD-44** (Mục 1 — Tài khoản, ✅) & quy định OTP trong `api_contract/openapi.json`: đổi email phải xác minh OTP email cũ rồi OTP email mới qua `/me/email-change/*`. → Áp vào **T2**.
  - **Pháp lý & PDPL** (`legal_texts.dart` — văn bản đồng bộ với `CURRENT_DOCUMENT_VERSION`): Áp vào **T9 (Landing)** để nội dung `/privacy-policy` và `/terms` khớp hoàn toàn với app.

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `frontend` | Có | Sửa `frontend/mobile` (T2, T3, T4) và `frontend/landing` (T9). |
| `backend` | Không | Dùng các endpoint `/me/email-change/*`, `/catalog/medications*`, `/patients/{id}/interaction-checks`, `/adherence`, `/dose-logs/batch-sync` đã có. |
| `api_contract` | Không | Không thêm/sửa/xóa endpoint hay schema API nào. |
| `tests` | Không | Không thuộc phạm vi E2E xuyên service. |
| `docs` | Không | Chỉ đọc `legal_texts.dart` và tài liệu quyết định. |

## 6. Thay đổi API contract

- `contract_change`: no
- Lý do: T2 dùng bộ endpoint `/me/email-change/*` đã chốt trong `api_contract/openapi.json`; T3 lưu lịch sử cục bộ trên mobile và gọi `POST /patients/{patient_id}/interaction-checks` có sẵn; T4 dùng `GET /catalog/medications`, `GET /catalog/medications/{id}` và luồng xác nhận liều / `GET /adherence` có sẵn; T9 là web tĩnh.
- Endpoint chỉ dùng (có sẵn):
  - `POST /me/email-change/otp`, `POST /me/email-change/verify-current`, `POST /me/email-change/confirm`
  - `GET /catalog/medications`, `GET /catalog/medications/{id}`
  - `POST /patients/{patient_id}/interaction-checks`
  - `GET /adherence`, `POST /dose-logs/batch-sync` (qua `DoseOutbox` / `HomeScheduleController`)

## 7. Vùng rủi ro và bất biến bị chạm

- **Ghi nhận liều và đồng bộ (T4 — S09d)**: Khi người dùng bấm xác nhận liều trên `DoseDetailScreen`, phải đi qua cùng `HomeScheduleController` / `DoseOutbox` idempotent hiện có (bất biến #5, không ghi trực tiếp DB, không tự tạo bản ghi trùng).
- **Tương tác thuốc (T3 — S06e)**: Giữ nguyên kết quả tất định 3 trạng thái và disclaimer bắt buộc từ engine backend (bất biến #6); không gộp trạng thái "chưa đủ dữ liệu" thành "an toàn".
- **Múi giờ `Asia/Ho_Chi_Minh` (T3, T4)**: Hiển thị ngày/giờ kiểm tra và giờ liều dùng theo giờ Việt Nam (`HistoryFormat` / `Asia/Ho_Chi_Minh`, bất biến #7).
- **Bảo mật / xác thực (T2)**: Không log OTP hay token; dữ liệu gửi `/me/email-change/*` qua `ApiClient` có sẵn với Bearer token phiên mobile.

## 8. Tiêu chí chấp nhận

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given người dùng ở `PersonalProfileScreen` đã có email xác minh, When mở luồng "Đổi email", nhập email mới hợp lệ và gửi OTP, Then gọi `POST /me/email-change/otp` và chuyển sang bước nhập OTP 6 số cho email hiện tại. | unit |
| AC2 | Given đang ở bước OTP email hiện tại, When nhập đúng 6 số và xác nhận, Then gọi `POST /me/email-change/verify-current` và chuyển sang bước nhập OTP 6 số gửi tới email mới; When nhập đúng OTP mới và xác nhận, Then gọi `POST /me/email-change/confirm`, cập nhật lại email trong `ProfileController` và đóng luồng với thông báo thành công. | unit |
| AC3 | Given backend trả lỗi ở luồng đổi email (`422 email_change_otp_invalid`, `409 email_change_unavailable`, `429 email_change_rate_limited`, `503 service_unavailable`), When thao tác, Then hiển thị thông báo tiếng Việt rõ ràng và không làm treo trạng thái busy. | unit |
| AC4 | Given người dùng mở S06e khi chưa có lần kiểm tra nào trong store cục bộ, When màn hình dựng xong, Then hiển thị trạng thái rỗng (`S06e-empty`), không hiển thị dữ liệu mẫu `_sampleHistory()` cứng. | unit |
| AC5 | Given người dùng thực hiện kiểm tra tương tác (từ thêm/sửa thuốc hoặc bấm "Kiểm tra lại ngay" trên S06e), When kiểm tra hoàn tất, Then kết quả được lưu vào store cục bộ theo `patientId`, hiển thị đúng ngày/giờ, trạng thái (kể cả `insufficientData`), lọc theo chip, và mở chi tiết (`S06e-1`) hiển thị đúng dữ liệu thực. | unit |
| AC6 | Given màn `S06 · Thuốc của tôi` đang hiển thị thuốc, When bấm `"Tra cứu danh mục thuốc ›"` (`my_medications_screen.dart:137`), Then mở `DrugCatalogSheet` (không còn snackbar `"đang được phát triển"`), và khi chọn một thuốc, Then mở `DrugInfoSheet` hiển thị chi tiết từ danh mục. | unit |
| AC7 | Given một `HistoryDose` mở `DoseDetailScreen` (S09d), When màn hình hiển thị, Then liều lượng/hướng dẫn ăn/ghi chú lấy từ thông tin lịch/thuốc thực tế (hoặc hiển thị fallback trung thực khi thiếu metadata), phần "Lịch sử gần đây" hiển thị các lần uống thực tế gần nhất của thuốc/lịch đó (không còn `'Hôm qua · 20:00'` / `'22/09'` cứng), và không còn chuỗi `'1 viên · Trước ăn tối'` cứng. | unit |
| AC8 | Given `DoseDetailScreen` mở cho liều của chính bệnh nhân đang trong cửa sổ xác nhận (`canConfirm == true`), When bấm "Xác nhận đã uống", Then gọi luồng xác nhận liều thật và cập nhật trạng thái đã xác nhận; Given liều đã uống, bỏ lỡ quá hạn, chưa đến giờ hoặc đang xem dữ liệu người thân (`canConfirm == false` / read-only), Then nút xác nhận không cho bấm xác nhận giả. | unit |
| AC9 | Given `frontend/landing`, When kiểm tra `metadata.ts`, `StoreButtons`, `Footer`, `/download`, `/privacy-policy`, `/terms`, Then không còn URL Free Fire hay email `phucnguyenngoc2005@gmail.com`, liên kết tải ứng dụng dẫn về `/download` với thông tin "Sắp ra mắt", email liên hệ là `drugtime@gmail.com`, và `/privacy-policy` (có `#dong-y`) cùng `/terms` có đầy đủ nội dung pháp lý khớp `legal_texts.dart`. | unit |
| AC10 | Given chạy `flutter test` cho các file test liên quan trong `frontend/mobile` và `npm run lint && npm run typecheck && npm test` (nếu có dependencies) trong `frontend/landing`, When kiểm tra xong, Then tất cả đều pass không lỗi. | unit |

## 9. Câu hỏi mở

Không có — các quyết định về gộp task, lưu lịch sử S06e cục bộ, dùng `DrugCatalogSheet` → `DrugInfoSheet` cho S06a, và nội dung/link Landing đã được người dùng xác nhận.

## 10. Giả định

- **Gộp 1 task duy nhất**: Toàn bộ T2, T3, T4, T9 thực hiện trong task `adhoc-20261202-ui-flows-and-landing` trên một nhánh `feat/adhoc-20261202-ui-flows-and-landing` (ở superproject và submodule `frontend`).
- **T2 với tài khoản chưa có email**: `EmailChange._ready` ở backend yêu cầu tài khoản đã có `verified_email` khớp `profile.email`. Với user đăng nhập bằng SĐT chưa có email, màn `PersonalProfileScreen` vẫn giữ hành vi hiện tại (hoặc báo rõ khi cần thiết lập email) và không mở luồng `/me/email-change/*` khi `profile.email` rỗng.
- **T3 (S06e)**: Lưu lịch sử kiểm tra cục bộ trên thiết bị (`SharedPreferences` theo `patientId` ở dạng JSON); nút "Kiểm tra lại ngay" chạy `MedicationController.checkInteractions` cho danh sách thuốc đang dùng của người bệnh hiện tại. Khi người thân xem hoặc đổi `patientId`, không trộn lịch sử giữa các bệnh nhân.
- **T4 (S06a)**: Bấm `"Tra cứu danh mục thuốc ›"` mở `showDrugCatalogSheet(context)` và khi chọn thuốc thì mở `showDrugInfoSheet(context, item)` (nhấn mạnh chế độ tra cứu; các nơi gọi `showDrugCatalogSheet` khác như thêm/quét thuốc giữ nguyên hành vi trả về `DrugCatalogItem`).
- **T9 (Landing)**: Link App Store / Google Play dẫn về `/download` với nhãn/trạng thái "Sắp ra mắt" cho tới khi có link store phát hành chính thức; email liên hệ dùng `mailto:drugtime@gmail.com`.

## 11. Phát sinh

- Kiểm tra sơ bộ `frontend/landing` cho thấy `node_modules` chưa được cài tại workspace hiện tại (`eslint`/`tsc`/`vitest` chưa có trong PATH). Khi tới giai đoạn implement/test, nếu `node_modules` vẫn thiếu cần báo người dùng hoặc chạy `npm ci` nếu được phép.
- `scope.py` phát hiện 2 file bẩn có sẵn trong workspace từ trước khi bắt đầu task (`Team1_DTU.zip` và `docs/Team1_DTU/03_Design/Architecture/DrugTime_Architecture.docx` trong submodule `docs`, cùng con trỏ `M tests`). Không thuộc phạm vi task này — giữ nguyên, không đụng tới nếu người dùng không yêu cầu.

## 12. Size

- `size`: L
- Lý do: Gộp 4 hạng mục trên 2 app trong `frontend` (`frontend/mobile` qua 4 feature modules + `frontend/landing`), chạm hơn 15 file và vùng rủi ro ghi nhận liều / tương tác thuốc / xác thực.

## Bước tiếp theo

- Đang chờ: người duyệt xem và duyệt bản phân tích yêu cầu.
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261202-ui-flows-and-landing requirement`, sau đó agent chạy `wf-plan` (vì `contract_change: no`, `size: L`).
- Cập nhật lần cuối: 2026-12-02 20:22, Antigravity
