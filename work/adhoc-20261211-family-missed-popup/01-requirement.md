---
task: adhoc-20261211-family-missed-popup
title: Thông báo liều bỏ lỡ cho người thân bung lên như thông báo nhắc uống thuốc
type: feature
stage: requirement
size: L
contract_change: no
affected: [backend, frontend, tests]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 20:22 +0700
content_hash: sha256:65392f8a6d37271e
---

# adhoc-20261211-family-missed-popup · Thông báo liều bỏ lỡ cho người thân bung lên như thông báo nhắc uống thuốc

## 1. Mục tiêu

Khi Worker ghi liều `bo_lo` của bệnh nhân, người thân đã liên kết nhận thông báo nổi bật (heads-up) bung lên màn hình, có âm thanh và rung, hiển thị như thẻ thông báo nhắc uống thuốc. Hiện thông báo này chỉ là thông báo thường, dễ bị bỏ qua.

## 2. Phạm vi

### Trong phạm vi

- Thông báo "liều bỏ lỡ" gửi cho người thân (cả khi app đóng, nền, đang mở) hiện heads-up với mức quan trọng cao, cùng kiểu với thông báo nhắc thuốc.
- Nội dung vẫn là câu chung theo CD6 (không đưa tên thuốc, giờ vào push).
- Trả lời câu hỏi: màn nhắc uống thuốc không thao tác thì bao lâu tự tắt (xem mục 3).

### Ngoài phạm vi

- Đổi thời gian tự tắt của màn nhắc uống thuốc (chỉ báo cáo hiện trạng).
- Thông báo catalog bị gỡ (`catalog_removed`) và lời nhắc người thân gửi (`dose_reminder`).
- Màn hình hộp thư cảnh báo người thân (chi tiết sau khi bấm).
- iOS.

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `frontend/mobile/lib/features/reminder/presentation/screens/dose_reminder_screen.dart:28-107` | **Màn nhắc uống thuốc không có hẹn giờ tự tắt khi chưa thao tác.** Chỉ tự đóng sau khi đã uống đủ: `Timer(celebrateDuration)` = 2,6 s (1,5 s nếu tắt animation), có `assert(delay <= maxAutoCloseDelay)` trần 5 s. |
| `frontend/mobile/lib/features/simple_mode/presentation/screens/simple_mode_reminder_screen.dart:65-66` | Chế độ đơn giản cùng quy tắc: chỉ tự đóng 2,6 s sau khi xác nhận. |
| `frontend/mobile/lib/core/notification/reminder_notification_scheduler.dart:61-89` | Thông báo nhắc thuốc: `Importance.max`, `Priority.high`, `fullScreenIntent: true`, category `alarm`, không có `timeoutAfter` nên nằm tới khi người dùng xử lý; có nút "Đã uống". |
| `frontend/mobile/lib/core/notification/notification_service.dart:100-112,152-154` | Thông báo người thân: channel `family_alerts` tạo với `Importance.defaultImportance`, `fullScreenIntent: false`, `visibility: private`. Không heads-up. |
| `frontend/mobile/lib/core/notification/family_push_service.dart:65-75,114-151` | Push người thân (không có `type`) lúc app nền do OS tự hiện khối `notification`; lúc app mở thì `showForeground` → `showFamily`. Handler nền không tự hiện gì. |
| `backend/src/drugtime/notification_gateway/fcm.py:20-45` | Payload FCM: khối `notification` + `android.notification.channel_id: family_alerts`, không đặt `priority`; data chỉ có `notification_id` (+`type`). |
| `frontend/mobile/android/app/src/main/AndroidManifest.xml:22-24` | Channel FCM mặc định `family_alerts`. |
| `backend/src/drugtime/modules/adherence/domain/alert.py:45-47`, `application/scan_missed_doses.py:144` | Khóa idempotency `bo_lo:{dose_log_id}:{recipient_id}`; Worker tạo `Alert` cho từng người nhận. |

Chưa đọc: `reminder_launch_app.dart` (màn nhắc mở từ full-screen intent khi app đóng), nên chưa khẳng định nó không có hẹn giờ riêng.

Quyết định nghiệp vụ áp dụng: Không áp dụng. Chưa đối chiếu `docs` (QD, CD6) trong phiên này; CD6 (push chỉ có câu chung + `notification_id`) được suy từ docstring `fcm.py`. Cần người duyệt xác nhận khi plan.

## 4. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| backend | Có | Liều bỏ lỡ gửi hai message FCM mỗi token: data-only `priority: HIGH` với `type` mới (client mới) và payload `notification` cũ (client cũ). |
| frontend | Có | Handler nền và handler foreground hiện local notification `fullScreenIntent` trên channel mới `Importance.max`; xin quyền full-screen-intent; bấm vào vẫn mở hộp thư. |
| api_contract | Không | Không đổi endpoint hay schema HTTP. |
| tests | Có (nhẹ) | Kịch bản Worker quét bỏ lỡ gửi đúng payload. |
| docs | Không | Không ghi artifact ở đây. |

## 5. Thay đổi API contract

- `contract_change`: no
- Lý do: chỉ đổi payload push FCM (kênh ngoài OpenAPI) và cấu hình channel phía app; hình dạng HTTP API giữ nguyên.
- Endpoint liên quan: chỉ dùng endpoint hiện có để lấy chi tiết cảnh báo sau khi bấm.

## 6. Vùng rủi ro và bất biến bị chạm

- **Dữ liệu sức khỏe / quyền riêng tư**: nội dung push hiện trên màn khóa. Giữ `visibility: private` và câu chung, không đưa tên thuốc/giờ/tên bệnh nhân vào push.
- **Phân quyền người thân**: người đã bị rút liên kết/consent không được nhận push (Worker đã lọc người nhận; không đổi).
- **Ghi nhận liều và Worker quét bỏ lỡ**: không đổi logic quét; giữ idempotency một thông báo cho mỗi liều và người nhận.
- Android: channel đã tạo không đổi được importance → phải dùng channel id mới. Máy cũ vẫn giữ channel cũ.

## 7. Tiêu chí chấp nhận

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given Worker ghi liều `bo_lo` và có người thân liên kết với consent, When gửi push, Then mỗi token nhận hai message FCM: (a) data-only, `priority` HIGH, data gồm `notification_id` và `type` liều bỏ lỡ; (b) có khối `notification` câu chung, `tag` `family_alert_<id>`, cho client cũ. Cả hai không chứa tên thuốc/giờ/tên bệnh nhân. | unit |
| AC10 | Given client mới nhận cả hai message, When hiện thông báo cục bộ cùng `tag` và id 0 với bản của OS, Then người dùng chỉ thấy một thông báo (bản cục bộ thay bản OS). | manual (thiết bị thật) |
| AC2 | Given máy khóa hoặc app đóng/nền, và đã cấp quyền full-screen-intent, When nhận push liều bỏ lỡ, Then thông báo bung full-screen, có âm và rung, như nhắc thuốc. | manual (thiết bị thật) |
| AC3 | Given app đang mở, When nhận push liều bỏ lỡ, Then hiện thông báo cục bộ `fullScreenIntent` trên channel mức cao mới. | unit |
| AC8 | Given chưa cấp quyền full-screen-intent, When nhận push liều bỏ lỡ, Then vẫn hiện heads-up thường (không mất thông báo). | unit |
| AC9 | Given thông báo full-screen hiện, When màn khóa, Then nội dung chỉ là câu chung (`visibility: private`). | manual |
| AC4 | Given thông báo hiện, When người thân bấm, Then mở hộp thư cảnh báo như hiện tại (không đổi luồng). | unit |
| AC5 | Given người thân rút liên kết, When liều bỏ lỡ xảy ra, Then không gửi push cho người đó. | integration |
| AC6 | Given cùng một liều bị quét hai lần, When Worker chạy chồng, Then người thân chỉ nhận một thông báo. | integration |
| AC7 | Given người thân tắt công tắc `missed_dose_family_alerts`, When liều bỏ lỡ, Then không có thông báo. | unit |

## 8. Câu hỏi mở

Đã trả lời: Q1 = B, bung full-screen (người dùng chọn 2026-12-11). Hệ quả: push data-only, local notification `fullScreenIntent`, xin quyền full-screen-intent.

Đã trả lời: Q4 = gửi cả hai (người dùng chọn 2026-12-11): client cũ vẫn nhận thông báo thường nhờ message có khối `notification`; client mới thay nó bằng thông báo full-screen cùng tag. Chưa chắc Android có bung full-screen khi thông báo cục bộ thay bản OS cùng tag; kiểm ở AC10/AC2 trên máy thật, nếu không được thì mở lại Q.

Q2 [không chặn] "Các thẻ thông báo" là thẻ trong hộp thư cảnh báo người thân hiện có, hay thẻ mới trên màn hình chính?
- Ảnh hưởng: nếu thẻ mới thì thêm phạm vi frontend.
- Lựa chọn: hộp thư hiện có / thẻ mới.
- Giả định mặc định: hộp thư hiện có (ngoài phạm vi, không đổi).

Q3 [không chặn] Thông báo có cần tự biến mất sau một thời gian (`timeoutAfter`) không?
- Ảnh hưởng: nhắc thuốc hiện không tự tắt.
- Lựa chọn: không tự tắt / tự tắt sau N phút.
- Giả định mặc định: không tự tắt, giống nhắc thuốc.

## 9. Giả định

- Chỉ Android.
- Người thân đã được cấp quyền thông báo.
- Channel mới đặt tên `family_alerts_high`; channel cũ giữ nguyên để không phá cài đặt người dùng.

## 10. Phát sinh

Không có.

## 11. Size

- `size`: L
- Lý do: chạm hai submodule và Worker/push liều bỏ lỡ (vùng rủi ro "Ghi nhận liều và đồng bộ", dữ liệu sức khỏe trên màn khóa), nên không xếp S.

## Bước tiếp theo

- Đang chờ: người dùng duyệt lại (Q1 đã chọn B; Q2, Q3 theo giả định mặc định).
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261211-family-missed-popup requirement`.
- Cập nhật lần cuối: 2026-12-11, Claude Code
