---
task: adhoc-20261211-mobile-display-font-scale
title: Giao diện mobile vỡ khi đổi cỡ chữ / kích cỡ hiển thị của điện thoại
type: bug
severity: Medium
stage: requirement
size: L
contract_change: no
affected: [frontend]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-11 10:34 +0700
content_hash: sha256:d5029be636cd7e0b
---

# adhoc-20261211-mobile-display-font-scale · Giao diện mobile vỡ khi đổi cỡ chữ / kích cỡ hiển thị

## 1. Triệu chứng

- Mong đợi: mọi màn hình dùng được (không tràn, không cắt chữ, nút bấm được) khi người dùng đặt cỡ chữ lớn và/hoặc kích cỡ hiển thị (Display size) lớn.
- Thực tế (lời người dùng + 4 ảnh chụp thiết bị, Android, cỡ chữ lớn và/hoặc Display size lớn): chữ phóng to theo cỡ chữ, còn icon, ô chứa, thanh điều hướng giữ cỡ cố định nên các thành phần không còn cân đối với nhau và với màn hình. Biểu hiện thấy trong ảnh:
  - Home: lời chào "Chào buổi sáng..." bị cắt `…`; 3 lối tắt "Thêm th…", "Người th…" bị cắt; thẻ "Liều tiếp theo" chữ rất lớn, ô icon nhỏ.
  - Thuốc: tiêu đề "Thuốc của tôi" rớt 2 dòng; ô tìm kiếm "Tìm theo tên thu…" cắt; mô tả thuốc "1 viên · 2 lần/ngày · Sau ăn" rớt dòng.
  - Lịch nhắc: "Hộp thuốc hôm nay" và chip "Còn 11 liều đang chờ" bị cắt cụt ở đáy thẻ (clip, không phải overflow); tên thuốc "Agi-Tyfe…" cắt; ô giờ/nút "Sắp tới" chật.
  - Hồ sơ: dòng danh sách rớt 2-3 dòng; thanh điều hướng đáy che mất nhãn/tab (tab Lịch nhắc bị viên chọn che phần icon).
  - Đây là cắt chữ bằng ellipsis và clip, không phải sọc vàng nên phép quét overflow không bắt được.
- Môi trường: điện thoại thật của người dùng (chưa biết hệ điều hành, máy, giá trị cài đặt).
- Thông báo lỗi / log: chưa có.

## 2. Tái hiện

| Lệnh / thao tác | Kết quả | Log |
|---|---|---|
| Widget test quét app đã đăng nhập (dữ liệu in-memory rỗng), 3 tab Trang chủ / Lịch nhắc / Hồ sơ, 6 cấu hình: 375x812 và 320x568 với cỡ chữ 1.0 / 1.3 / 1.5 / 2.0 | 0 lỗi RenderFlex overflow ở mọi cấu hình | `evidence/requirement-repro.log` |

**Phép quét overflow không tái hiện được; ảnh chụp thiết bị xác nhận lỗi tồn tại.** Cần phép quét mới bắt ellipsis/clip (xem AC). Script quét: `scratch/scale_repro_test.dart` (khi chạy phải chép tạm vào `frontend/mobile/test/`, đã xóa sau khi chạy). Giới hạn của phép quét: dữ liệu rỗng nên danh sách liều, thẻ thuốc, cảnh báo không xuất hiện; chỉ bắt overflow, không bắt chữ bị cắt/ellipsis hay chồng lấn; không phủ màn ngoài 3 tab (đăng nhập, thêm/sửa thuốc, xác nhận liều, gia đình, chế độ đơn giản, kiểm tra tương tác, cài đặt).

Giả thuyết xếp theo khả năng:
1. Lỗi nằm ở màn có dữ liệu thật hoặc ở màn ngoài 3 tab (thẻ, hàng, dialog, bottom sheet có chiều cao/rộng cố định).
2. Lỗi là cắt/chồng lấn do chiều cao cố định, không phải overflow (vd. `Positioned`, `SizedBox` cố định).
3. Display size lớn làm chiều rộng logic xuống dưới 320dp, thấp hơn các cấu hình đã thử.

## 3. Nguyên nhân gốc

- Giả thuyết (khớp ảnh, chưa chứng minh bằng test): app không có chính sách chung cho `textScaler`. Chữ theo `textScaler` hệ thống, nhưng icon, ô chứa, nút, `NavigationBar` (`app_nav_bar.dart:115-117`, `_barHeight` cố định, `labelBehavior: alwaysHide`) và các vùng cố định không co giãn theo; nhiều `Text` đặt `maxLines: 1` + `TextOverflow.ellipsis` (vd. `greeting_name.dart:69-71`, `home_shortcuts.dart:88-89` chỉ nới khi `large`). Điều người dùng nhận xét "mỗi thành phần tự to theo kích cỡ riêng" là đúng cơ chế này.
- Bằng chứng (chỉ gián tiếp):
  - `MaterialApp` không đặt `builder` giới hạn cỡ chữ; `grep textScaler` trong `lib` chỉ thấy xử lý cục bộ ở `adherence_calendar.dart:96`, `dose_history_tile.dart:125`, `edit_medication_screen.dart:981`.
  - Home đã có vá riêng: `HomeLayout.bannerHeightFor` và `fixedTextScale = 1.3` (`frontend/mobile/lib/features/home/presentation/home_screen.dart:359-367`), nghĩa là vấn đề đã từng gặp ở từng màn.
  - Khoảng 225 chỗ kích thước cố định `height:`/`width:` 2-3 chữ số và 42 `Positioned(` trong `lib/features` (đếm bằng grep, chưa phân loại chỗ nào rủi ro).
  - Test hiện có chỉ phủ vài màn ở cỡ chữ lớn (adherence_history, login hero, mascot).

- Yêu cầu bổ sung của người dùng (đã xác nhận): UI không được đồng bộ theo font chữ của điện thoại; dùng kiểu chữ riêng của app, và chấp nhận mất khả năng phóng chữ theo hệ thống.
  - **Kiểu chữ, nguyên nhân gốc (có bằng chứng):** font Inter đã đóng gói (`pubspec.yaml`, `assets/fonts/Inter-*.ttf`, đủ glyph tiếng Việt) nhưng gần như không được dùng. `ThemeData` ở `app_theme.dart:199` và `simple_mode_theme.dart` không đặt `fontFamily`; `AppTextStyles` (`app_theme.dart:109`, 445 chỗ dùng) không có `fontFamily`; lớp `AppTypography` có Inter nhưng 0 chỗ dùng ngoài file định nghĩa. Kết quả: hầu hết `Text` rơi về font hệ thống (Roboto/font máy), đúng như ảnh. Chỉ một số màn (OTP, welcome, xóa tài khoản) đặt Inter thủ công.
  - **Cỡ chữ:** app theo cỡ chữ hệ thống, chỉ chặn trên ở `maxAppTextScale = 1.5` (`app_theme.dart:182`, dùng ở `app.dart:1261-1262` và `reminder_launch_app.dart:138`). Dưới 1.5 chữ vẫn đổi theo máy trong khi icon, ô chứa không đổi theo.
  - **Display size:** đổi `devicePixelRatio` và thu chiều rộng logic; không tắt gọn được trong Flutter, chỉ làm bố cục co giãn xuống 320dp.

## 4. Phạm vi ảnh hưởng

- Chỗ khác có cùng mẫu lỗi: chưa liệt kê được, cần biết màn lỗi trước (xem Q1).
- Dữ liệu đã bị ảnh hưởng: không.
- Vùng rủi ro và bất biến bị chạm: không chạm dữ liệu sức khỏe, PEP hay schema. Rủi ro an toàn dùng thuốc gián tiếp: nút xác nhận liều hoặc giờ uống bị che/cắt trên màn Home và xác nhận liều.

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| frontend | Có | `frontend/mobile` (Flutter) |
| backend, api_contract, tests, docs | Không | Chỉ lỗi bố cục UI |

## 6. Hướng sửa đề xuất

| Hướng | Đánh đổi |
|---|---|
| A. Sửa từng màn lỗi (bỏ chiều cao cố định, `Flexible`/`Wrap`, cuộn được) | Đúng gốc, nhưng nhiều màn; cần danh sách màn lỗi |
| B. Cố định font và cỡ chữ theo app: đặt `fontFamily: 'Inter'` trong cả hai `ThemeData`; và `MediaQuery(textScaler: TextScaler.noScaling)` ở `MaterialApp.builder` (`app.dart:1261`, `reminder_launch_app.dart:138`), thay clamp 1.5 | Theo đúng yêu cầu "không đồng bộ chữ hệ thống"; một chỗ, hết lệch chữ/ô. Đánh đổi: người dùng đặt chữ lớn vì mắt kém sẽ không được phóng chữ (đối tượng chính là người cao tuổi), nên cần cỡ chữ gốc đủ lớn hoặc có tùy chọn cỡ chữ riêng trong app (Cài đặt / Chế độ đơn giản đã có) |
| C. A + test quét tự động mọi màn chính ở ma trận cỡ chữ x chiều rộng | Chống tái phát; tốn công dựng dữ liệu giả |

Đề xuất: B (theo yêu cầu đã xác nhận) để chữ không phụ thuộc máy, cộng A cho phần còn lại do Display size nhỏ chiều rộng (tới 320dp) và C để chống tái phát. Cỡ chữ lớn cho người cao tuổi giải bằng cài đặt trong app (đã có Chế độ đơn giản), không bằng chữ hệ thống.

## 7. Thay đổi API contract

- `contract_change`: no
- Lý do: chỉ bố cục client.

## 8. Tiêu chí chấp nhận (gồm test hồi quy)

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given màn X (danh sách do Q1 chốt) có dữ liệu mẫu, When render ở chiều rộng 320 và 360dp với cỡ chữ 1.0, 1.3, 2.0, Then không có RenderFlex overflow và chữ chính không bị cắt | widget test (fail trước sửa) |
| AC2 | Given Home có liều, When cỡ chữ 2.0 và màn 320x568, Then nút xác nhận liều và giờ uống vẫn thấy và bấm được (cuộn được nếu cần) | widget test |
| AC3 | Given ma trận cấu hình ở AC1, When quét các tab chính và màn ở danh sách, Then 0 overflow | widget test quét |
| AC6 | Given bất kỳ màn nào và máy bất kỳ, When render `Text` không đặt `fontFamily`, Then font hiệu lực là `Inter` (cả theme thường và Chế độ đơn giản) | widget test (fail trước sửa) |
| AC5 | Given hệ thống đặt cỡ chữ 0.85, 1.0, 1.5, 2.0, When mở bất kỳ màn nào, Then `MediaQuery.textScalerOf` trong app luôn là không phóng (chữ giống nhau ở mọi cấu hình) | widget test (fail trước sửa) |
| AC4 | Given cỡ chữ 1.0 và 375x812, When chạy test hiện có, Then hành vi không đổi, test vẫn pass | widget test hiện có |

## 9. Câu hỏi mở

- Q1 (đã có ảnh): 4 màn tab chính (Home, Thuốc, Lịch nhắc, Hồ sơ) lỗi. Còn màn nào ngoài 4 tab (đăng nhập, thêm thuốc, xác nhận liều, gia đình, chế độ đơn giản)? Giả định: phạm vi đợt này là 4 tab chính + thanh điều hướng.
- Q2: hệ điều hành và giá trị đang đặt (Android: Font size / Display size; iOS: cỡ chữ / Display Zoom)? Giả định: Android, cỡ chữ lớn nhất và Display size lớn nhất.
- Q3, Q4: đã trả lời ("font" là kiểu chữ; chấp nhận mất phóng chữ hệ thống). Gộp cả kiểu chữ lẫn cỡ chữ vào task.

## 10. Giả định

- Chiều rộng logic nhỏ nhất cần hỗ trợ: 320dp; cỡ chữ lớn nhất: 2.0.
- Đối tượng chính gồm người cao tuổi nên không hạ cỡ chữ để "vá" bố cục.

## 11. Phát sinh

Chưa có.

## 12. Size

- `size`: L
- Lý do: nhiều màn, chưa biết danh sách; cần test quét. Có thể chia nhỏ theo nhóm màn sau khi có Q1.

## Bước tiếp theo

- Đang chờ: người duyệt, và (không chặn) Q1-Q2 nếu còn màn lỗi ngoài 4 tab chính.
- Việc cần làm: người dùng trả lời, agent cập nhật mục 3-8, rồi người duyệt chạy lệnh duyệt giai đoạn requirement của task này bằng `gate.py` trong terminal của họ.
- Cập nhật lần cuối: 2026-12-11, Claude Code
