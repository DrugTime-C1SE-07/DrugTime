---
task: adhoc-20261212-family-resume-lost-access
title: Quay lại app khi đang xem người thân thì báo mất quyền sai
type: bug
severity: Medium
stage: requirement
size: M
contract_change: no
affected: [frontend]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-12 23:46 +0700
content_hash: sha256:9d3d943bc9c63fc5
---

# adhoc-20261212-family-resume-lost-access · Quay lại app thì báo "Không còn xem được"

## 1. Triệu chứng

- Mong đợi: theo QD-29 (`docs/Team1_DTU/01_Proposal_&_Planning/drugtime_quyet_dinh_theo_chuc_nang.md`, §8, dòng 204, trạng thái ✅), dữ liệu người thân bị xóa khỏi bộ nhớ khi app vào nền; mở lại thì đọc lại từ server. Chỉ báo mất quyền khi thực sự bị thu hồi.
- Thực tế: mở đa nhiệm rồi vào lại app khi đang ở màn theo dõi người thân thì hiện "Không còn xem được · Bà Ba đã dừng chia sẻ hoặc hủy liên kết", dù quyền không đổi.
- Môi trường: iPhone (ảnh người dùng gửi, 23:21). Code `frontend` 20534335; các file liên quan giống `main`. Không rõ bản build trên thiết bị; nhánh lỗi `_foreground` trong `monitorReady` có từ `dffabec5` (2026-11-19).
- Thông báo lỗi / log: không có exception.

## 2. Tái hiện

| Lệnh / thao tác | Kết quả | Log |
|---|---|---|
| `cd frontend/mobile && flutter test <gốc>/work/adhoc-20261212-family-resume-lost-access/scratch/resume_repro_test.dart` | `ready=true denied=false patientId=null linked=[]`, hiện "Không còn xem được" | `evidence/requirement-repro.log` |

Test giả lập chuyển trạng thái bằng đúng lời gọi `setSession` mà `app.dart` thực hiện; chưa chạy trên thiết bị.

## 3. Nguyên nhân gốc

- Nguyên nhân gốc: `PatientMonitorController.setSession` coi "tạm không khả dụng" (cùng phiên) như "đổi phiên": đặt `patientId = null`, và không có chỗ nào chọn lại người đang xem khi khả dụng trở lại.
- Chuỗi suy luận và bằng chứng:
  1. `frontend/mobile/lib/app/app.dart:518-534`: mọi trạng thái khác `resumed` (kể cả `inactive` khi mở đa nhiệm) đặt `_foreground = false` rồi gọi `_familyChanged()`.
  2. `app.dart` `_familyChanged`: `monitorReady` gồm `_foreground`, gọi `_monitor.setSession(userId, available: false)`.
  3. `patient_monitor_controller.dart` `setSession`: xóa `patientId`, `snapshot`, `linked`, `denied`. Khi `available: true` chỉ gọi `loadHub()` nếu `_hubActive`.
  4. `family_tab_screen.dart` `_openPatient`: `select(id)` chỉ gọi lúc bấm vào thẻ, và đặt `setHubActive(false)` trước khi mở màn chi tiết.
  5. `patient_monitor_screen.dart` `build`: `valid = ready && !denied && patientId == widget.patientId` là false nên hiện `LostAccessView(signedIn: ready)`. `ready = true` nên chữ là "đã dừng chia sẻ hoặc hủy liên kết".

Server không tham gia: `denied = false`, không có 403.

## 4. Phạm vi ảnh hưởng

- Chỗ khác có cùng mẫu lỗi:
  - Mất mạng rồi có lại (`_online` cũng nằm trong `monitorReady`): cùng kết quả (suy từ code, chưa test riêng).
  - Bất kỳ sự kiện gây `inactive`: Trung tâm điều khiển, kéo thông báo, hộp thoại hệ thống, cuộc gọi đến (suy từ code).
  - Màn gợi ý bữa ăn của người thân (`meal_suggestion_screen.dart` `_onExternalAccessChanged`): `isAccessRevoked` trả true khi `!ready`, nên bị đóng khi app ra nền (suy từ code). Xóa dữ liệu là đúng QD-29, nhưng đóng màn thì trái lựa chọn giữ nguyên màn (Q1, AC7).
  - `familyAlertController` và màn tuân thủ cũng bị xóa/tắt khi ra nền: chưa kiểm tra có khôi phục đúng không.
- Dữ liệu đã bị ảnh hưởng: không.
- Vùng rủi ro và bất biến bị chạm: phân quyền người thân (bất biến 2, 4). Hướng sửa phải vẫn đọc lại quyền từ server.

- Khóa app (`app_lock_controller.dart`): hộp thoại xác thực thiết bị có thể gây thêm một chu kỳ `inactive`/`resumed` (suy đoán, chưa test).

Mức Medium vì có cách tránh: bấm "Về Người thân" (`_backToHub`), danh sách tải lại, bấm lại vào người thân.

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| frontend | có | controller theo dõi người thân |
| backend | không | không có 403, không đổi API |

## 6. Hướng sửa đề xuất

| Hướng | Đánh đổi |
|---|---|
| A. `setSession`: cùng phiên thì giữ `patientId` (vẫn xóa hết dữ liệu); khi khả dụng lại thì `loadHub()` rồi `refresh()` người đang xem | Sửa một chỗ, giữ QD-29, quyền được đọc lại từ server. Cần giữ tên để không nháy chữ rỗng |
| B. Màn chi tiết tự `select(widget.patientId)` khi `ready` trở lại | Chỉ vá một màn; `select` đòi `linked` đã tải |
| C. Bỏ qua `inactive`, chỉ xử lý `paused` | Không sửa được trường hợp ra nền thật và mất mạng; nội dung còn trong RAM, ảnh đa nhiệm |

Đề xuất: A.

## 7. Thay đổi API contract

- `contract_change`: no
- Lý do: chỉ đổi trạng thái phía app.

## 8. Tiêu chí chấp nhận (gồm test hồi quy)

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Đang xem người thân, còn quyền / app `inactive` rồi `resumed`, kể cả hai chu kỳ liên tiếp / màn tải lại dữ liệu từ server, không hiện `monitor-lost` | widget |
| AC2 | Đang xem / app ra nền / `snapshot`, lịch sử, tương tác bị xóa khỏi bộ nhớ (QD-29) | unit |
| AC3 | Quyền bị rút trong lúc app ở nền / quay lại / hiện "Không còn xem được", không có dữ liệu cũ | widget |
| AC4 | Đang xem / mất mạng rồi có lại / hiện "Cần kết nối lại" khi mất mạng, sau đó tải lại đúng người | widget |
| AC5 | Đang ở tab Lịch sử hoặc Tương tác / quay lại app / dữ liệu tab đó được tải lại, không kẹt trống | widget |
| AC6 | Đang xem / đăng xuất hoặc đổi tài khoản / `patientId` bị xóa, không tải dữ liệu người cũ | unit |
| AC7 | Đang ở màn gợi ý bữa ăn của người thân / app ra nền rồi quay lại / dữ liệu bị xóa khi ở nền, màn vẫn mở và tải lại từ server; quyền đã bị rút thì hiện "Không còn xem được". Màn con bên trong (phân tích, chi tiết món) được đóng, quay về màn gợi ý | widget |

## 9. Câu hỏi mở

- Q1 (đã trả lời): giữ nguyên màn đang xem, tải lại dữ liệu; áp dụng cả màn gợi ý bữa ăn.

## 10. Giả định

- Thao tác trong ảnh đi qua đúng nhánh `_foreground` (chưa lấy log từ thiết bị).

## 11. Phát sinh

- QD-29 bị đánh số trùng cho hai quy tắc khác nhau (dòng 204 và 205).
- `scope.py --stage requirement` báo `.gitignore`, `AGENTS.md` ngoài phạm vi: hai file đã bị sửa từ trước phiên này, task không đụng tới.

## 12. Size

- `size`: M
- Lý do: chạm vùng rủi ro phân quyền người thân nên không được xếp S.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: xem AC7, rồi chạy `python .agents/scripts/gate.py approve adhoc-20261212-family-resume-lost-access requirement`.
- Cập nhật lần cuối: 2026-12-12 23:40, Claude Code
