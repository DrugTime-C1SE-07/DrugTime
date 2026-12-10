---
task: adhoc-20261210-interaction-warning-tts
title: Đọc to cảnh báo tương tác thuốc cho người lớn tuổi
type: feature
stage: requirement
size: M
contract_change: no
affected: [frontend]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 14:31 +0700
content_hash: sha256:fbcc86c8548ca023
---

# adhoc-20261210-interaction-warning-tts · Đọc to cảnh báo tương tác thuốc cho người lớn tuổi

## 1. Mục tiêu

Người bệnh lớn tuổi, mắt kém, khó đọc chữ nhỏ trong hộp thoại cảnh báo tương tác thuốc. Họ bấm một nút loa để app đọc to nội dung cảnh báo bằng tiếng Việt, nhờ vậy hiểu được cảnh báo trước khi quyết định vẫn thêm thuốc hay hủy.

## 2. Phạm vi

### Trong phạm vi

- Nút loa ("Nghe cảnh báo") trong hai hộp thoại của `interaction_warning_dialog.dart`:
  - `InteractionWarningDialog` (có tương tác), gọi từ màn thêm thuốc và sửa thuốc.
  - `InsufficientDataDialog` (chưa đủ dữ liệu).
- Nội dung đọc (thứ tự): câu tóm tắt (số tương tác, mức cao nhất; nói rõ "chống chỉ định" nếu có) → từng tương tác: tên hai thuốc/hoạt chất, mức độ, `warningMessage` → danh sách thuốc chưa đủ dữ liệu → `disclaimer`. Không đọc `description` dài và `source`.
- Bấm lần nữa thì dừng. Tự dừng khi đóng hộp thoại, khi bấm "Hủy"/"Vẫn thêm", khi app xuống nền.
- Giọng `vi-VN`, tốc độ chậm hơn mặc định. Máy không có giọng tiếng Việt hoặc engine lỗi: báo một dòng dễ hiểu, hộp thoại vẫn dùng được bình thường.
- Nâng cỡ chữ nhỏ nhất trong hai hộp thoại này (đang 10–12sp) lên tối thiểu 14sp (xem Q1).
- Thêm một package TTS chạy bằng engine của hệ điều hành (Android/iOS) và cấu hình nền tảng cần thiết.

### Ngoài phạm vi

- Hộp thoại cảnh báo thuốc–thức ăn (`food_warning_dialog.dart`), lịch sử tương tác, màn người thân xem chi tiết tương tác (`interaction_detail_view.dart`).
- Tự động đọc khi mở hộp thoại (xem Q2).
- Xác nhận liều bằng giọng nói (đã hoãn sang giai đoạn 2, QD-20/C-18), nhận lệnh giọng nói.
- Đọc to ở các màn khác (nhắc liều, trang chủ chế độ đơn giản).
- Lưu tùy chọn bật/tắt loa theo tài khoản trên máy chủ.
- TTS trên Admin Web.
- Sửa nội dung cảnh báo hay engine tương tác ở backend.

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `frontend/mobile/lib/features/interaction_check/presentation/widgets/interaction_warning_dialog.dart` (900 dòng) | Ba hộp thoại: `InteractionWarningDialog` (l.20), `InsufficientDataDialog` (l.702), hộp thoại thứ ba ở l.848. Cỡ chữ cứng 10–14sp (l.137, 197, 211, 256, 474, 555, 563, 583…). Chưa có `Semantics`/TTS. |
| `frontend/mobile/lib/features/interaction_check/domain/entities/interaction_check_result.dart` | Dữ liệu sẵn có để đọc: `interactions[]` (`ingredientAName`, `ingredientBName`, `medicationAName/BName`, `severityLevel` 1–4, `warningMessage`, `description`, `source`), `insufficientDataMedications[]` (`medicationName`, `reason`), `disclaimer`, `status`. `severityLevel == 4` là chống chỉ định. |
| `frontend/mobile/lib/features/medication/presentation/screens/add_medication_screen.dart` l.212, 223; `edit_medication_screen.dart` l.508 | Nơi gọi `showInteractionWarningDialog` / `showInsufficientDataDialog`. |
| `frontend/mobile/pubspec.yaml` | Chưa có package TTS hay audio nào. |
| `frontend/mobile/lib/app/app.dart` l.1258, `app/theme/app_theme.dart` l.182 | Cỡ chữ hệ thống bị kẹp tối đa `maxAppTextScale = 1.5`, nên tăng cỡ chữ trên máy chỉ giúp được một phần. |
| `frontend/mobile/lib/app/theme/simple_mode_theme.dart`, `features/simple_mode/` | Đã có Chế độ đơn giản với token QA.03: chữ chính ≥ 18sp, tương phản ≥ 7:1, vùng chạm ≥ 48dp. Hộp thoại tương tác chưa dùng các token này. |
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` §11, §13, dòng 103 | Xem mục "Quyết định nghiệp vụ áp dụng". |

### Quyết định nghiệp vụ áp dụng

| Nguồn | Mã | Quy tắc | TT | AC |
|---|---|---|---|---|
| `drugtime_quyet_dinh_theo_chuc_nang.md` §11 | QD-37 (dòng 2) | Kết quả ba trạng thái tách rõ: chưa đủ dữ liệu / có tương tác / đã kiểm tra chưa thấy. Lời đọc không được gộp hay nói sai trạng thái. | ✅ | AC2, AC3 |
| cùng file, dòng 103 | QD-20 / C-18 | Xác nhận bằng giọng nói đã hoãn sang giai đoạn 2. Task này chỉ đọc ra (output), không nhận giọng nói. | ✅ | Ngoài phạm vi |
| cùng file §11 | QD-41 | Không gửi dữ liệu sức khỏe tới LLM bên ngoài. Không trực tiếp áp cho TTS, nhưng cùng tinh thần: không gửi nội dung cảnh báo tới dịch vụ đám mây (xem Q3). | ✅ | AC8 |
| cùng file §13 | QD-43 | Chế độ đơn giản lưu theo tài khoản. Task không đổi cách lưu; chỉ dùng trạng thái chế độ đơn giản nếu Q2 chọn tự đọc. | ✅ | — |

## 4. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `frontend` | Có | `frontend/mobile`: hộp thoại cảnh báo, package TTS, cấu hình Android/iOS, test widget. |
| `backend` | Không | Nội dung đọc lấy từ response hiện có. |
| `api_contract` | Không | Không đổi API. |
| `tests` | Không | Không có luồng E2E xuyên service mới. |
| `docs` | Không | Cập nhật file test case Excel qua `wf-testcase` ở cuối giai đoạn test, nếu team muốn. |

## 5. Thay đổi API contract

- `contract_change`: no
- Lý do: TTS chạy hoàn toàn trên máy, đọc dữ liệu mà client đã nhận. Hình dạng request/response giữ nguyên.
- Endpoint liên quan (chỉ dùng): endpoint kiểm tra tương tác mà `remote_interaction_check_repository.dart` đang gọi; không đổi.

## 6. Vùng rủi ro và bất biến bị chạm

- Không chạm vùng rủi ro nào trong `AGENTS.md`: không có endpoint mới, không đổi `InteractionEvaluator` hay danh mục, không đổi schema.
- Hai rủi ro riêng của task (không thuộc bảng vùng rủi ro, nhưng plan và test phải xử lý):
  - **An toàn dùng thuốc**: lời đọc sai mức độ, bỏ sót tương tác hoặc bỏ sót "chống chỉ định" thì nguy hiểm hơn chữ nhỏ. Lời đọc phải sinh từ cùng dữ liệu với phần hiển thị, có unit test.
  - **Riêng tư**: đọc to tên thuốc ở nơi công cộng; vài engine TTS dùng giọng qua mạng. Vì vậy không tự đọc (Q2) và ưu tiên giọng ngoại tuyến (Q3).

## 7. Tiêu chí chấp nhận

`unit` ở đây là test Dart/widget test chạy bằng `flutter test`, dùng TTS giả (fake), không cần thiết bị.

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given hộp thoại `InteractionWarningDialog` đang mở, When nhìn hộp thoại, Then có nút loa có nhãn "Nghe cảnh báo" (có `Semantics` label), vùng chạm ≥ 48dp. | unit |
| AC2 | Given kết quả có 2 tương tác, một mức 4 (chống chỉ định) và một mức 2, When bấm nút loa, Then TTS nhận đúng một văn bản: câu tóm tắt nêu "2 tương tác" và "chống chỉ định", rồi tương tác mức 4 trước, mức 2 sau, mỗi mục có tên hai thuốc, nhãn mức độ trùng nhãn hiển thị, và `warningMessage`; cuối là `disclaimer`. | unit |
| AC3 | Given `InsufficientDataDialog` với 2 thuốc chưa đủ dữ liệu, When bấm loa, Then lời đọc nói "chưa đủ dữ liệu" kèm tên 2 thuốc, và không chứa câu "không có tương tác" hay "đã kiểm tra, chưa thấy". | unit |
| AC4 | Given TTS đang đọc, When bấm loa lần nữa, Then gọi `stop()` và nút trở về trạng thái chưa đọc. | unit |
| AC5 | Given TTS đang đọc, When đóng hộp thoại (nút "Hủy", "Vẫn thêm", nút back, chạm ngoài), Then gọi `stop()`; kết quả trả về của hộp thoại (`true`/`false`) giữ nguyên như trước task. | unit |
| AC6 | Given TTS đang đọc, When app chuyển sang nền, Then gọi `stop()`. | unit |
| AC7 | Given máy không có giọng `vi-VN` hoặc engine báo lỗi, When bấm loa, Then hiện thông báo "Máy chưa có giọng đọc tiếng Việt" (hoặc tương đương), không crash, nút "Hủy"/"Vẫn thêm" vẫn bấm được. | unit |
| AC8 | Given điện thoại Android thật (có Google TTS, đã tải giọng tiếng Việt) và iPhone thật, chế độ máy bay, When mở cảnh báo và bấm loa, Then nghe đọc tiếng Việt rõ, tốc độ chậm, đúng nội dung AC2. Lý do manual: cần engine TTS và loa thật. | manual |
| AC9 | Given hộp thoại mở, When đo cỡ chữ, Then không còn chữ nào dưới 14sp trong hai hộp thoại (nếu Q1 giữ giả định). | unit |
| AC10 | Given cỡ chữ hệ thống ở mức tối đa (scale 1.5) trên màn 360dp, When mở hộp thoại có 3 tương tác, Then không tràn layout (không có lỗi overflow), cuộn được tới nút hành động. | unit |
| AC11 | Given không bấm loa, When mở và đóng hộp thoại, Then TTS không được gọi (không tự đọc). | unit |

## 8. Câu hỏi mở

Q1 [không chặn] Có sửa luôn cỡ chữ nhỏ trong hộp thoại, hay chỉ thêm loa?
- Ảnh hưởng: thêm AC9, AC10 và phần sửa style; task tên "chữ nhỏ" nên loa thôi chưa giải quyết người đọc được nhưng khó.
- Lựa chọn: A. Thêm loa + nâng chữ tối thiểu 14sp / B. Chỉ thêm loa / C. Thêm loa + áp toàn bộ token Chế độ đơn giản (≥ 18sp) khi người dùng bật chế độ đơn giản.
- Giả định mặc định: A.

Q2 [không chặn] Có tự động đọc khi hộp thoại mở (ví dụ khi bật Chế độ đơn giản) không?
- Ảnh hưởng: tự đọc cần đọc trạng thái chế độ đơn giản, thêm AC; có rủi ro đọc tên thuốc ở nơi đông người, gây giật mình.
- Lựa chọn: A. Không tự đọc, chỉ khi bấm / B. Tự đọc khi bật Chế độ đơn giản.
- Giả định mặc định: A.

Q3 [không chặn] Có chấp nhận giọng đọc qua mạng của engine hệ điều hành không?
- Ảnh hưởng: Android có thể dùng giọng mạng nếu chưa tải giọng ngoại tuyến, nội dung cảnh báo (tên thuốc) có thể rời máy. Nếu bắt buộc ngoại tuyến thì máy chưa tải giọng sẽ rơi vào AC7.
- Lựa chọn: A. Ưu tiên giọng ngoại tuyến, không chặn nếu engine tự dùng mạng / B. Chỉ cho phép giọng ngoại tuyến.
- Giả định mặc định: A, ghi rõ trong ghi chú bảo mật.

Q4 [không chặn] Hộp thoại cảnh báo thuốc–thức ăn có cần loa trong task này không?
- Ảnh hưởng: thêm một file và bộ AC tương tự; size vẫn M.
- Lựa chọn: A. Để task sau / B. Làm luôn.
- Giả định mặc định: A.

## 9. Giả định

- Dùng engine TTS có sẵn của Android/iOS qua một package Flutter (ví dụ `flutter_tts`; chọn cụ thể ở plan), không dùng dịch vụ TTS đám mây trả phí.
- `warningMessage` và `disclaimer` từ backend đã là tiếng Việt, đọc được nguyên văn.
- Người dùng lớn tuổi có thể chính là patient hoặc người thân; nút loa hiện cho mọi người dùng thấy hộp thoại.
- Nhãn mức độ đọc lên lấy từ cùng hàm map đang dùng để hiển thị, để lời đọc và chữ không lệch nhau.

## 10. Phát sinh

- Môi trường: `.agents doctor` báo các submodule (`backend`, `frontend`, `docs`, `tests`, `api_contract`) đang checkout commit khác con trỏ của superproject. Cần xử lý theo `wf-git` trước khi implement.
- `scope.py --stage requirement` báo 26 file ngoài phạm vi (`AGENTS.md`, `.agents/core.md`, `07_Final_Docs/`, `DEMO_SCRIPT.md`, `ON_TAP_BAO_VE.md`, `api_contract/*`, `Test_Cases.xlsx`). Đây là thay đổi chưa commit có từ trước phiên, không do task này tạo. Cần người dùng quyết định commit, tách nhánh hoặc bỏ qua.
- Màn người thân xem chi tiết tương tác (`interaction_detail_view.dart`) và hộp thoại thuốc–thức ăn cũng có chữ nhỏ; nên làm task riêng nếu cần.

## 11. Size

- `size`: M
- Lý do: chỉ một submodule (`frontend/mobile`), không đổi contract, không migration, không chạm vùng rủi ro trong bảng. Nhưng vượt mức S: thêm dependency mới kèm cấu hình nền tảng (Android `queries` cho dịch vụ TTS từ Android 11, iOS audio session), sửa file 900 dòng, thêm service TTS và hàm dựng lời đọc, khoảng 5–7 file và hơn 50 dòng; lời đọc là nội dung liên quan an toàn dùng thuốc nên cần plan và test riêng.

## Bước tiếp theo

- Đang chờ: người dùng trả lời Q1–Q4 (hoặc xác nhận giả định mặc định), rồi người duyệt duyệt.
- Việc cần làm: chạy `python .agents/scripts/gate.py approve adhoc-20261210-interaction-warning-tts requirement`; sau đó agent làm giai đoạn plan (`wf-plan`).
- Cập nhật lần cuối: 2026-12-10, Claude Code
