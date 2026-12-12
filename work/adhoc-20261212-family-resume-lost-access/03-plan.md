---
task: adhoc-20261212-family-resume-lost-access
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-12 23:48 +0700
content_hash: sha256:03850cc63af38701
inputs:
  01-requirement.md: sha256:9d3d943bc9c63fc5
---

# adhoc-20261212-family-resume-lost-access · Plan

## 1. Giải pháp

Q1 (`01`): người dùng chọn giữ nguyên màn, gồm cả màn gợi ý bữa ăn (AC7).

1. `PatientMonitorController` thêm `_watchId` (người mà màn chi tiết đang xem). `select` đặt; `stopWatching()` (mới), `leave`, `revoke` đúng người đó và đổi phiên thì xóa.
2. `setSession` khi không khả dụng: giữ nguyên hành vi hiện tại (xóa hết, `patientId = null`), chỉ còn lại `_watchId`.
3. `setSession` khi khả dụng lại và còn `_watchId`: đặt `patientId`, `reminders.select`, `loading = true`; `await loadHub()` (đọc lại danh sách, người không còn trong danh sách bị `revoke`); rồi `refresh()` nếu trong lúc chờ không có thay đổi phiên/lựa chọn.
4. `family_tab_screen._openPatient`: khi route đóng gọi `stopWatching()`, để thoát bằng vuốt/nút hệ thống không dẫn tới đọc dữ liệu (và ghi `access_logs`) ở lần quay lại sau. Không gọi `leave()` ở đây vì nó làm màn đang đóng nháy sang "Không còn xem được".
5. `PatientMonitorScreen`: sau khi khôi phục và có `snapshot`, tải lại dữ liệu của tab đang mở (`history`, `interactions`/`medications`, `dose`); chỉ cập nhật `_lastName` khi danh sách có người đó.
6. Màn gợi ý bữa ăn: route được bọc bằng widget mới `FamilyMealRoute`, lắng nghe controller.
   - Không khả dụng: bỏ `MealSuggestionScreen` khỏi cây, hiện `LostAccessView(signedIn: false)` ("Cần kết nối lại"); route không bị đóng.
   - Khả dụng lại: dựng một host bữa ăn mới đúng một lần cho mỗi `sessionRevision` (widget con gắn key theo revision), nên đọc lại từ server.
   - `isAccessRevoked` chỉ đúng khi `denied`, hoặc `ready` mà `patientId` khác. Bị rút quyền thì cơ chế sẵn có đóng màn bữa ăn và màn theo dõi hiện "Không còn xem được".
   - `onAccessDenied` chỉ gọi `revoke` khi `ready` và đúng revision của host, để request dở dang lúc ra nền không bị coi là rút quyền.
   - Khi revision đổi: `popUntil` về route bữa ăn trong post-frame, đăng ký từ listener nên chạy sau khi widget con cũ đã gỡ và trước `_boot` của widget con mới.
   - `meal_suggestion_screen.dart` không sửa.

Bỏ cách giữ `patientId` suốt lúc không khả dụng: phải sửa hợp đồng "ra nền là xóa hết" mà test hiện có đang kiểm. Bỏ cách để màn hình tự `select`: phải tự chống chạy đua và xử lý danh sách chưa tải.

Bất biến 2 và 4 giữ nguyên: mọi dữ liệu đọc lại từ server, 403 vẫn đi qua `revoke`.

## 2. Khảo sát

Quyết định nghiệp vụ: `docs/Team1_DTU/01_Proposal_&_Planning/drugtime_quyet_dinh_theo_chuc_nang.md`, §8.

| File đã đọc | Điều rút ra |
|---|---|
| `patient_monitor_controller.dart` | `setSession` xóa lựa chọn; `loadHub` đã tự `revoke` người bị gỡ; `refresh` không cần `linked` |
| `patient_monitor_screen.dart` | `valid` dựa trên `ready`, `denied`, `patientId`; `_view` còn nguyên qua lúc ra nền; `_lastName` cập nhật mỗi lần `valid` |
| `family_tab_screen.dart` | Lối vào duy nhất của màn chi tiết; `.then` chỉ bật lại hub |
| `meal_suggestion_screen.dart` | Tự pop khi `isAccessRevoked` đúng; boot một lần trong `didChangeDependencies`; sau khi màn phân tích trả về có nhánh `pop` nếu không có thực đơn |
| `meal_plan_controller.dart`, `meal_choice_controller.dart` | `_notify` bỏ qua khi đã `dispose` |
| `patient_monitor_meal_entry_test.dart` | TC-01 kiểm rút quyền khi đang ở màn bữa ăn, phải giữ pass |
| `app.dart` (`_familyChanged`, lifecycle) | Ra nền hoặc mất mạng gọi `setSession(available: false)`; không cần sửa |
| `patient_monitor_controller_test.dart` | Test dòng 254 yêu cầu `patientId` null khi không khả dụng; thiết kế này không phá |

### Quyết định nghiệp vụ áp dụng

| Quy tắc (nguồn, trạng thái) | AC | Bước | Test |
|---|---|---|---|
| QD-29 (dòng 204, ✅): xóa khỏi bộ nhớ khi mất mạng, vào nền, đăng xuất, thu hồi | AC1, AC2, AC4, AC6, AC7 | P1, P2, P5 | T1, T2, T4, T5, T8, T9 |
| QD-29 (dòng 205, ✅): kiểm quyền tại CSDL, vô hiệu cache khi thu hồi | AC3, AC7 | P1, P2, P5 | T3, T10 |
| QD-30 (✅): liên kết lại cần yêu cầu mới | không đổi | — | — |

## 3. File sẽ thay đổi (ranh giới phạm vi)

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| frontend | `mobile/lib/features/patient_monitor/presentation/patient_monitor_controller.dart` | sửa | `_watchId`, khôi phục, `stopWatching` |
| frontend | `mobile/lib/features/patient_monitor/presentation/patient_monitor_screen.dart` | sửa | Tải lại tab đang mở, giữ tên, mở màn bữa ăn qua `FamilyMealRoute` |
| frontend | `mobile/lib/features/patient_monitor/presentation/widgets/family_meal_route.dart` | thêm | Giữ route bữa ăn qua lúc ra nền |
| frontend | `mobile/test/features/patient_monitor/patient_monitor_meal_entry_test.dart` | sửa | T8–T10 |
| frontend | `mobile/lib/features/family_link/presentation/screens/family_tab_screen.dart` | sửa | Gọi `stopWatching` khi đóng màn |
| frontend | `mobile/test/features/patient_monitor/patient_monitor_controller_test.dart` | sửa | T2, T4, T6 |
| frontend | `mobile/test/features/patient_monitor/patient_monitor_screen_test.dart` | sửa | T1, T3, T5 |
| frontend | `mobile/test/features/family_link/family_tab_screen_test.dart` | sửa | T7 |

## 4. Checklist

- [ ] P1 [frontend] Viết T1–T5, xác nhận T1, T3, T4, T5 fail trên code hiện tại — file: hai file test `patient_monitor` — AC: AC1–AC6 — xong khi: fail vì hiện `monitor-lost` hoặc không tải lại
- [ ] P2 [frontend] Thêm `_watchId`, khôi phục trong `setSession`, `stopWatching`, T6 — file: controller + test — AC: AC1–AC4, AC6 — xong khi: T2, T4, T6 và test cũ pass
- [ ] P3 [frontend] Tải lại tab đang mở và giữ tên — file: screen + test — AC: AC3, AC5 — xong khi: T1, T3, T5 pass
- [ ] P4 [frontend] Gọi `stopWatching` khi route đóng, viết T7 — file: family tab + test — AC: AC1 — xong khi: T7 pass
- [ ] P5 [frontend] Viết T8–T10 (T8, T9 phải fail trước), thêm `FamilyMealRoute` — file: widget mới, screen, meal entry test — AC: AC7, AC3 — xong khi: T8–T10 và TC-01, TC-UNMOCK pass
- [ ] P6 [frontend] Chạy `flutter test` và `flutter analyze` toàn bộ mobile — AC: tất cả — xong khi: không lỗi mới, log lưu trong `evidence/`

## 5. Test

### Unit và widget

| ID | Test dự kiến | AC | Submodule |
|---|---|---|---|
| T1 | resume hai chu kỳ liên tiếp: không có `monitor-lost`, dữ liệu tải lại | AC1 | frontend |
| T2 | không khả dụng: `snapshot`, `range`, `interactions`, `food` bị xóa | AC2 | frontend |
| T3 | bị rút quyền lúc ở nền (danh sách không còn người đó): hiện "Không còn xem được" đúng tên, không gọi `today` cho người đó | AC3 | frontend |
| T4 | mất mạng rồi có lại: "Cần kết nối lại", sau đó đúng người | AC4 | frontend |
| T5 | đang ở Lịch sử / Tương tác rồi resume: dữ liệu tab được tải lại | AC5 | frontend |
| T6 | đổi tài khoản / đăng xuất / `leave` / `stopWatching`: không khôi phục người cũ | AC6 | frontend |
| T7 | đóng màn bằng pop hệ thống rồi resume: không đọc dữ liệu người đó, không nháy `monitor-lost` | AC1 | frontend |
| T8 | đang ở màn bữa ăn, không khả dụng rồi khả dụng lại: dữ liệu cũ biến mất lúc không khả dụng, màn vẫn mở, gọi lại API và hiện đúng người | AC7 | frontend |
| T9 | ra nền khi màn phân tích hoặc chi tiết món đang mở: quay về màn bữa ăn, không bị đóng, không gọi `revoke` | AC7 | frontend |
| T10 | quyền bị rút lúc ở nền: quay lại hiện "Không còn xem được", màn bữa ăn đóng | AC7, AC3 | frontend |

### Tích hợp

Không có: không AC nào ở mức integration, không đổi backend. Kịch bản phân quyền phía client do T3 phủ.

Kiểm tay trên iPhone (người dùng): mở đa nhiệm rồi quay lại ở tab hôm nay, Lịch sử và màn gợi ý bữa ăn.

## 6. Migration

Không có.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| superproject | `fix/adhoc-20261212-family-resume-lost-access` |
| frontend | `fix/adhoc-20261212-family-resume-lost-access` (tách từ `main`, không phải nhánh `feat/adhoc-20261211-family-missed-popup` đang checkout) |

## 8. Rủi ro

- Mỗi lần quay lại app thêm request đọc và dòng `access_logs`: đúng với việc người thân đang xem lại dữ liệu.
- `inactive` ngắn (kéo thông báo) vẫn xóa và tải lại, thấy thanh tải: chấp nhận theo QD-29.
- Trong lúc tải lại, tiêu đề có thể hiện "Người bệnh" rất ngắn.
- Quay lại màn bữa ăn gọi lại hồ sơ dị ứng và gợi ý; chưa kiểm backend có cache hay tính thêm lượt gọi LLM. Implement phải kiểm và báo.
- Nếu tải danh sách lỗi mà tải dữ liệu thành công, tên giữ là "Người bệnh" tới lần tải sau.

## 9. Câu hỏi mở

Không.

## 10. Phát sinh

- `scope.py --stage plan` báo `.gitignore`, `AGENTS.md`: sửa từ trước phiên này, task không đụng tới. Mặc định để nguyên; người dùng quyết.

- Chưa kiểm tra bottom sheet chi tiết thuốc có đóng khi app ra nền hay không.
- Chưa kiểm tra `familyAlertController` và màn tuân thủ có khôi phục đúng sau khi ra nền (`01` mục 4).

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: xem mục 1.6 và rủi ro, rồi chạy `python .agents/scripts/gate.py approve adhoc-20261212-family-resume-lost-access plan`.
- Cập nhật lần cuối: 2026-12-13 00:10, Claude Code
