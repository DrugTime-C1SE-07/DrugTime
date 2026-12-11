---
task: adhoc-20261211-family-missed-popup
stage: plan
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 20:22 +0700
content_hash: sha256:c2a2e4f215108341
inputs:
  01-requirement.md: sha256:65392f8a6d37271e
---

# adhoc-20261211-family-missed-popup · Plan

## 1. Giải pháp

Luồng hiện tại: Worker `scan_missed_doses` tạo `Alert` (không `data_type`) → `build_fcm_payload` gửi khối `notification` kênh `family_alerts` → OS tự hiện thông báo thường (channel `defaultImportance`, không full-screen).

Luồng mới (cho riêng liều bỏ lỡ):

1. **Backend**: `Alert` của liều bỏ lỡ mang `data_type="missed_dose"`. Với type này `FcmGateway` gửi **hai message** cho mỗi token (người dùng chọn "gửi cả hai"): (a) data-only, `android.priority: HIGH`, data `{notification_id, type}`; (b) payload cũ có khối `notification` câu chung, `tag` `family_alert_<id>`, không `type`, cho client cũ. Thêm hàm `build_missed_dose_data_payload(alert)`; `build_fcm_payload` giữ nguyên cho (b). Alert catalog_removed không đổi. Một lỗi gửi (a) không chặn gửi (b); token UNREGISTERED của message nào cũng được gỡ.
   - Client mới nhận cả hai: thông báo cục bộ dùng cùng `tag` `family_alert_<id>` và id 0 nên thay bản của OS, chỉ thấy một thông báo. Chưa chắc Android có bung full-screen khi thay bản đã có và thứ tự đến của hai message không đảm bảo (bản (b) đến sau có thể thay lại bản full-screen); kiểm ở P7, nếu hỏng thì dừng và hỏi (cần đổi thiết kế).
2. **Mobile**: channel mới `family_alerts_high` (`Importance.max`; channel cũ không đổi importance được). Thêm `showMissedFamily` hiện local notification `fullScreenIntent: true`, category `alarm`, `visibility: private`, tag `family_alert_<id>`, payload `family:<id>`, nên bấm vào đi đúng luồng hộp thư hiện có (AC4, không đổi).
   - App mở: `FamilyPushService.receive` nhận `type == missed_dose` → `showMissedForeground`, có kiểm phiên đăng nhập như các nhánh khác.
   - App nền/đóng: `familyPushBackgroundHandler` nhận `missed_dose` → khởi tạo plugin trong isolate nền rồi gọi cùng hàm hiện thông báo. Token FCM bị gỡ khi đăng xuất nên isolate nền không cần kiểm phiên.
3. Quyền full-screen-intent đã khai manifest và đã được xin ở `app.dart:410`; thiếu quyền thì Android hạ xuống heads-up trên channel `Importance.max` (AC8).

Lý do chọn data-only thay vì khối `notification`: OS không bao giờ bung full-screen từ khối `notification`; chỉ local notification mới có `fullScreenIntent`. Bỏ cách "giữ khối notification + channel cao" vì không đạt AC2.

Bất biến: CD6 (push chỉ câu chung + `notification_id`) giữ nguyên, thậm chí chặt hơn; không đổi phân quyền, idempotency hay Worker.

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `backend/src/drugtime/modules/adherence/domain/alert.py` | `Alert.data_type` đã có; `dedupe_key` đảm bảo một thông báo mỗi liều/người nhận. |
| `backend/src/drugtime/modules/adherence/application/scan_missed_doses.py:142-151` | Chỗ tạo `Alert` liều bỏ lỡ, chưa đặt `data_type`. |
| `backend/src/drugtime/notification_gateway/fcm.py:20-45` | `build_fcm_payload` chung cho mọi alert; luôn có khối `notification`. |
| `backend/src/drugtime/modules/adherence/application/notify_catalog_removals.py:73` | Mẫu dùng `data_type=CATALOG_REMOVED_PUSH_TYPE`. |
| `backend/src/drugtime/modules/adherence/adapters/outbound/other_modules.py:67` | Công tắc `missed_dose_family_alerts` đã được lọc ở backend (AC7 sẵn có). |
| `frontend/mobile/lib/core/notification/family_push_service.dart` | `receive` bỏ qua type lạ (`type != null` return); background handler không hiện gì. |
| `frontend/mobile/lib/core/notification/notification_service.dart:10-26,65-160,286-299` | Mẫu interface nền tảng riêng (`CatalogRemovalNotificationPlatform`), channel tạo trong `initialize`. |
| `frontend/mobile/lib/main.dart:171-194` | Nơi nối callback foreground và đăng ký background handler. |
| `frontend/mobile/android/app/src/main/AndroidManifest.xml:3,10,22` | Đã có `POST_NOTIFICATIONS`, `USE_FULL_SCREEN_INTENT`; channel FCM mặc định `family_alerts`. |
| `frontend/mobile/lib/core/notification/reminder_notification_scheduler.dart:61-89` | Mẫu `NotificationDetails` full-screen. |

Quyết định nghiệp vụ áp dụng: không áp dụng (như `01`; chưa đối chiếu `docs`). QD-26 (thân push là câu chung) được tôn trọng.

## 3. File sẽ thay đổi (ranh giới phạm vi)

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| backend | `src/drugtime/modules/adherence/domain/alert.py` | sửa | Hằng `MISSED_DOSE_PUSH_TYPE = "missed_dose"`. |
| backend | `src/drugtime/modules/adherence/application/scan_missed_doses.py` | sửa | Alert liều bỏ lỡ đặt `data_type`. |
| backend | `src/drugtime/notification_gateway/fcm.py` | sửa | Payload data-only, priority HIGH cho type này. |
| backend | `tests/unit/test_alert_dispatch.py` | sửa | Test payload mới và payload cũ không đổi. |
| backend | `tests/unit/test_alert_timing_and_naming.py` | sửa | Alert liều bỏ lỡ mang `data_type`. |
| frontend | `mobile/lib/core/notification/notification_service.dart` | sửa | Channel `family_alerts_high`, interface và `showMissedFamily`, hàm hiện từ isolate nền. |
| frontend | `mobile/lib/core/notification/family_push_service.dart` | sửa | Nhánh `missed_dose` foreground và background. |
| frontend | `mobile/lib/main.dart` | sửa | Nối `showMissedForeground`. |
| frontend | `mobile/test/core/notification/family_push_service_test.dart` | sửa | Test nhánh mới. |
| frontend | `mobile/test/core/notification/notification_service_test.dart` | sửa | Test chi tiết thông báo full-screen. |
| tests | `backend/tests/integration/test_alert_dispatch_api.py` | sửa | AC5/AC6 giữ đúng sau đổi payload (nếu cần chỉnh kỳ vọng). |

Ghi chú: `backend/tests/integration/*` thuộc vùng integration-test; submodule `tests` chỉ nêu cho đủ, không sửa nếu test hiện có vẫn pass.

## 4. Checklist

- [ ] P1 [backend] Viết test fail: Alert liều bỏ lỡ có `data_type="missed_dose"`; gateway gửi hai message cho mỗi token (data-only `priority: HIGH` data chỉ `notification_id`+`type`; và payload có khối `notification` kèm tag, không `type`), không tên thuốc/giờ/tên bệnh nhân; lỗi message (a) không chặn (b); payload alert thường và `catalog_removed` không đổi, vẫn một message — file: `tests/unit/test_alert_dispatch.py`, `tests/unit/test_alert_timing_and_naming.py` — AC: AC1 — xong khi: test mới fail đúng lý do.
- [ ] P2 [backend] Thêm hằng và đặt `data_type` trong `scan_missed_doses.py`; thêm `build_missed_dose_data_payload` và cho `FcmGateway` gửi hai message khi `data_type == missed_dose` — file: `alert.py`, `scan_missed_doses.py`, `fcm.py` — AC: AC1 — xong khi: `cd backend && pytest tests/unit tests/architecture` pass, `ruff check .` sạch.
- [ ] P3 [frontend] Viết test fail: `receive({type: missed_dose, notification_id})` foreground gọi `showMissedForeground`; id sai không gọi; không foreground thì không gọi; `NotificationDetails` của `showMissedFamily` có `fullScreenIntent`, `Importance.max`, `visibility private`, channel `family_alerts_high`, payload `family:<id>` — file: hai file test — AC: AC3, AC4, AC8 — xong khi: test fail đúng lý do.
- [ ] P4 [frontend] Thêm interface `MissedFamilyNotificationPlatform`, channel mới trong `initialize`, `showMissedFamily` ở `DefaultNotificationPlatform` và `NotificationService`, hàm `showMissedFamilyInBackground(int id)` — file: `notification_service.dart` — AC: AC2, AC3, AC8, AC9 — xong khi: test P3 phần chi tiết pass.
- [ ] P5 [frontend] Nhánh `missed_dose` trong `FamilyPushService.receive` và `familyPushBackgroundHandler` (khởi tạo plugin nền rồi hiện thông báo); nối callback trong `main.dart` có kiểm `isAuthenticated && !isSigningOut` — file: `family_push_service.dart`, `main.dart` — AC: AC2, AC3 — xong khi: `cd frontend/mobile && flutter test test/core/notification && flutter analyze` pass.
- [ ] P6 [backend] Chạy tích hợp: `supabase start && supabase db reset && pytest tests/integration/test_alert_dispatch_api.py tests/integration/test_missed_dose_verification.py`; chỉnh kỳ vọng nếu test cũ khẳng định có khối `notification` cho liều bỏ lỡ — AC: AC5, AC6, AC7 — xong khi: pass, log lưu `work/<task-id>/evidence/`.
- [ ] P7 [frontend] Kiểm tay trên thiết bị Android thật (khóa máy, app đóng/nền/mở; có và không có quyền full-screen) — AC: AC2, AC8, AC9, AC10 — xong khi: một thông báo duy nhất, full-screen, không bị bản thường thay lại; ghi kết quả vào `04-impl-notes.md`.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `test_missed_alert_sends_data_only_high_priority_and_notification_payloads` | AC1 | backend |
| `test_missed_alert_data_send_failure_does_not_block_notification_send` | AC1 | backend |
| `test_missed_alert_payload_has_no_health_data` | AC1 | backend |
| `test_family_and_catalog_payload_unchanged` | AC1 (không hồi quy) | backend |
| `test_scan_alert_carries_missed_dose_type` | AC1 | backend |
| `missed_dose push in foreground shows full-screen notification` | AC3 | frontend |
| `missed_dose with invalid id shows nothing` | AC3 | frontend |
| `missed_dose not foreground does not show from receive` | AC3 | frontend |
| `showMissedFamily uses max-importance channel, fullScreenIntent, private, payload family:id` | AC3, AC4, AC8 | frontend |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| Hiện có trong `test_alert_dispatch_api.py`: người thân bị rút liên kết không nhận push | AC5 | Chạy lại, không viết mới nếu đã phủ. |
| Hiện có trong `test_missed_dose_verification.py`: quét chồng lấn chỉ một thông báo | AC6 | Như trên. |
| Công tắc `missed_dose_family_alerts` tắt thì không có Alert | AC7 | Kiểm có test chưa; chưa có thì thêm vào `test_alert_dispatch_api.py`. |
| Thủ công trên thiết bị thật | AC2, AC9 | Không tự động hóa được full-screen. |

## 6. Migration

Không có.

## 7. Nhánh git

| Submodule | Nhánh |
|---|---|
| (superproject) | `feat/adhoc-20261211-family-missed-popup` |
| backend | `feat/adhoc-20261211-family-missed-popup` |
| frontend | `feat/adhoc-20261211-family-missed-popup` |

## 8. Rủi ro

- **Client cũ**: giải quyết bằng message (b); client cũ bỏ qua message (a) (type lạ, `family_push_service.dart:142`) và vẫn hiện thông báo thường.
- **Thứ tự và trùng lặp trên client mới**: nếu (b) đến sau (a), OS thay thông báo full-screen bằng thông báo thường; nếu hai bản không cùng tag/id thì hiện đôi. Chỉ phát hiện bằng máy thật (P7). Mỗi liều gửi gấp đôi số message FCM.
- **Isolate nền**: khởi tạo plugin trong isolate nền dễ lỗi (đăng ký plugin, Doze). Phát hiện bằng P7; không có ở unit test.
- **Android 14+** có thể thu hồi quyền full-screen-intent; khi đó chỉ còn heads-up (AC8).
- **Màn khóa** dùng `visibility: private` và câu chung; nếu quên thì lộ dữ liệu (AC9, kiểm tay).
- **FCM data-only** bị hãng máy (Xiaomi, Oppo) chặn ở nền mạnh hơn khối `notification`. Không có cách xử lý trong task.
- Channel cũ `family_alerts` vẫn dùng cho các thông báo khác; không xóa.

## 9. Câu hỏi mở

Đã trả lời: Q1 = backend gửi cả hai message (người dùng chọn 2026-12-11).

## 10. Phát sinh

Không có.

## Bước tiếp theo

- Đang chờ: người duyệt `01` rồi `03` (đã sửa theo "gửi cả hai").
- Việc cần làm: người dùng chạy `gate.py approve adhoc-20261211-family-missed-popup requirement`, rồi `... plan`.
- Cập nhật lần cuối: 2026-12-11, Claude Code
