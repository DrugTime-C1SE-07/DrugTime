---
task: adhoc-20261212-ios-unsigned-ipa-ci
title: Tạo workflow GitHub Actions build file .ipa chưa ký cho DrugTime Mobile
type: feature
stage: requirement
size: M
contract_change: no
affected: [frontend]
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-12 20:20 +0700
content_hash: sha256:187a04cb47e2ca3b
---

# adhoc-20261212-ios-unsigned-ipa-ci · Tạo workflow GitHub Actions build file .ipa chưa ký cho DrugTime Mobile

## 1. Mục tiêu

Bổ sung workflow GitHub Actions chạy trên runner macOS trong repo `frontend` (`DrugTime-frontend`) để tự động biên dịch bản Release của ứng dụng DrugTime Mobile và đóng gói thành file `.ipa` chưa ký (`--no-codesign`), phục vụ tải về và sideload lên iPhone thật bằng Apple ID miễn phí (qua Sideloadly / AltStore / SideStore) mà không cần máy Mac cục bộ hay tài khoản Apple Developer trả phí. Đồng thời chuẩn hóa tối thiểu cấu hình iOS hiện tại (`IPHONEOS_DEPLOYMENT_TARGET` ≥ 15.5, quyền thư viện ảnh) để build CocoaPods và chạy trên thiết bị thật không gặp lỗi đã nhận diện.

## 2. Phạm vi

### Trong phạm vi

- Thêm workflow GitHub Actions chạy thủ công (`workflow_dispatch`) trong `frontend/.github/workflows/` để build `flutter build ios --release --no-codesign`, đóng gói `Payload/Runner.app` thành file `.ipa` và upload lên GitHub Actions Artifact.
- Truyền cấu hình lúc build (`DRUGTIME_API_BASE_URL`, tùy chọn `DRUGTIME_INVITE_LINK_HOST`) qua `--dart-define`, đồng thời kiểm tra sớm để fail rõ ràng nếu thiếu `DRUGTIME_API_BASE_URL`.
- Đảm bảo tương thích CocoaPods và iOS Deployment Target tối thiểu `15.5` (phù hợp với `google_mlkit_text_recognition: 0.17.1` và `firebase_core: ^5.0.0`).
- Bổ sung mô tả quyền `NSPhotoLibraryUsageDescription` trong `frontend/mobile/ios/Runner/Info.plist` (theo giả định mặc định của Q3) để tính năng chọn ảnh từ thư viện (`image_picker`) không crash trên iOS.

### Ngoài phạm vi

- Ký `.ipa` bằng Apple Distribution Certificate (`.p12`), Provisioning Profile (`.mobileprovision`), cài Ad Hoc chính thức hay đẩy lên TestFlight / App Store Connect.
- Cấu hình Firebase iOS (`GoogleService-Info.plist`) hoặc push notification qua APNs (nhóm đã chốt không mua Apple Developer / APNs theo C-06, C-07, BS-03).
- Sửa đổi logic nghiệp vụ, giao diện màn hình, luồng OCR iOS chuyên sâu, Backend API hay API contract.
- Chạy build iOS tự động trên mọi `push` hoặc `pull_request` (tránh tốn phút runner macOS 10x trên repo private).

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `frontend/.github/workflows/mobile-ci.yml` | CI hiện có chạy trên `ubuntu-latest`, dùng `subosito/flutter-action@v2` với `flutter-version: '3.47.9'`, `channel: 'stable'`, `working-directory` là `mobile`, chỉ chạy `analyze`, `test` và `flutter build apk --debug`. |
| `frontend/mobile/pubspec.yaml` | App Flutter `drugtime_mobile` (`1.0.0+1`), dùng `google_mlkit_text_recognition: 0.17.1` (yêu cầu iOS ≥ 15.5), `firebase_core: ^5.0.0`, `firebase_messaging: ^17.0.0` (yêu cầu iOS ≥ 15.0), `image_picker: 1.2.4`, `camera: 0.12.2`, `local_auth: ^3.0.2`, `permission_handler: ^12.0.1`, `home_widget: ^0.10.0`. |
| `frontend/mobile/ios/Runner.xcodeproj/project.pbxproj` | Bundle ID là `vn.drugtime.drugtimeMobile`; `IPHONEOS_DEPLOYMENT_TARGET = 13.0` ở 3 build config; `CODE_SIGN_STYLE = Automatic`; chưa có `DEVELOPMENT_TEAM`; chưa có `ios/Podfile` trong repo. |
| `frontend/mobile/ios/Runner/Info.plist` | Đã có `NSCameraUsageDescription` và `NSFaceIDUsageDescription`; chưa có `NSPhotoLibraryUsageDescription` dù `system_capture_source.dart` gọi `ImagePicker` với `ImageSource.gallery`. `CameraController` khởi tạo với `enableAudio: false` nên không cần quyền Microphone. |
| `frontend/mobile/lib/core/config/app_config.dart` | Đọc `DRUGTIME_API_BASE_URL` và `DRUGTIME_INVITE_LINK_HOST` qua `String.fromEnvironment`. Ở bản Release (`kDebugMode == false`), `previewEnabled` luôn là `false`; nếu `DRUGTIME_API_BASE_URL` rỗng, app báo *"Thiếu cấu hình máy chủ"*. |
| `frontend/mobile/lib/main.dart` & `lib/core/notification/family_push_service.dart` | Dòng 162–163 của `main.dart` chỉ gọi `initializeFamilyFirebase()` khi `defaultTargetPlatform == TargetPlatform.android`. Do đó trên iOS, việc chưa có `GoogleService-Info.plist` không gây crash lúc khởi động. |
| `frontend/mobile/firebase.json` & `lib/firebase_options.dart` | Mới chỉ cấu hình Firebase cho Android (`drugtime-f14e8`), chưa cấu hình iOS. |
| `frontend/mobile/ios/.gitignore` | Đã loại trừ `**/Pods/`, `Flutter/Generated.xcconfig`, `Flutter/App.framework`, `Flutter/Flutter.framework`, `Runner/GeneratedPluginRegistrant.*`. |
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` | Mục 6.3 (Phạm vi nền tảng) và Mục 17 (#4): các quyết định `C-06`, `C-07`, `BS-03` chốt không mua tài khoản Apple Developer / APNs cho iOS, chấp nhận dùng Free Apple ID cài bản không APNs. |

## 4. Quyết định nghiệp vụ áp dụng

- **Nguồn:** `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`, mục 6.3 Phạm vi nền tảng & mục 17 mục #4).

| Mã | Quy tắc cụ thể theo nguồn | Trạng thái nguồn | AC tương ứng |
|---|---|---|---|
| `C-06` | Chấp nhận giảm phạm vi iOS (Free Apple ID, cài bản không APNs); kiểm thử đầy đủ thông báo trên Android/FCM. | ☑️ | AC1, AC4, AC5 |
| `C-07` | Người thân dùng iPhone chỉ thấy cập nhật hộp thư khi tự mở app; push bổ sung và SLO FCM chỉ áp dụng nơi có push. | ☑️ | AC4 |
| `BS-03` | Không mua tài khoản Apple Developer/APNs; trên iOS chấp nhận hộp thư trong app cập nhật trễ và không áp yêu cầu thời gian thực; đóng BQ-022 theo C-06/C-07. | 🆕 | AC1, AC4 |

*Ghi chú đối chiếu:* Đã kiểm tra mục lục 1–16 và chi tiết mục 6, 15, 16; không có quyết định nào khác quy định cấu trúc workflow CI hoặc ký `.ipa`. Các quyết định trên hoàn toàn nhất quán với phương án tạo `.ipa` chưa ký (`--no-codesign`) để cài qua Free Apple ID mà không bật APNs.

## 5. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `frontend` | Có | Thêm workflow GitHub Actions tại `frontend/.github/workflows/` và cập nhật cấu hình iOS tối thiểu trong `frontend/mobile/ios/` (nếu giữ mặc định Q3). |
| `backend` | Không | Không thay đổi API, worker hay schema. |
| `api_contract` | Không | Không thay đổi hợp đồng API. |
| `tests` | Không | Không ảnh hưởng bộ test E2E. |
| `docs` | Không | Không sửa tài liệu capstone chính thức. |

## 6. Thay đổi API contract

- `contract_change`: no
- Lý do: Task chỉ thêm pipeline GitHub Actions đóng gói `.ipa` và cập nhật cấu hình build iOS phía client, không thêm/sửa/xóa endpoint, request/response, mã lỗi hay cơ chế xác thực.
- Endpoint liên quan (thêm / sửa / xóa / chỉ dùng): Không có (app iOS sau khi build gọi lại đúng các endpoint hiện có thông qua `DRUGTIME_API_BASE_URL`).

## 7. Vùng rủi ro và bất biến bị chạm

- **Vùng rủi ro theo `AGENTS.md`**: Không chạm các vùng dữ liệu sức khỏe, phân quyền người thân, ghi nhận liều/đồng bộ, tương tác thuốc, schema, ranh giới module hay lưu trữ bí mật ký iOS (workflow build unsigned `--no-codesign`, không dùng chứng chỉ `.p12`, provisioning profile hay Apple key).
- **Bất biến kiến trúc cần giữ vững**:
  - **Bất biến #1 (Không đưa bí mật/Supabase key vào client)**: Workflow chỉ truyền địa chỉ Backend API công khai (`DRUGTIME_API_BASE_URL`) và host link mời (`DRUGTIME_INVITE_LINK_HOST`) vào `--dart-define`; tuyệt đối không nhúng Supabase key, token hay secret khác vào file workflow hoặc artifact `.ipa`.

## 8. Tiêu chí chấp nhận

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given workflow build iOS unsigned IPA trên repo `DrugTime-frontend` được kích hoạt qua `workflow_dispatch` với `DRUGTIME_API_BASE_URL` hợp lệ (từ input hoặc Repository Variable), When job chạy trên runner macOS, Then các bước `flutter pub get`, `pod install` (iOS ≥ `15.5`), `flutter build ios --release --no-codesign` và đóng gói `Payload/Runner.app` hoàn tất với exit code 0 và tải lên artifact chứa file `.ipa` hợp lệ (khác rỗng). | manual *(cần runner macOS của GitHub Actions, máy dev đang chạy Windows)* |
| AC2 | Given cả input `api_base_url` lẫn Repository Variable `DRUGTIME_API_BASE_URL` đều rỗng hoặc chỉ chứa khoảng trắng, When workflow được kích hoạt, Then bước kiểm tra đầu vào dừng ngay với exit code khác 0 kèm thông báo lỗi rõ ràng trước khi chạy `pod install` và `flutter build ios`. | unit *(kiểm tra logic shell kiểm chứng đầu vào + xác nhận trên cấu hình YAML)* |
| AC3 | Given các thay đổi trong submodule `frontend` đã hoàn tất, When kiểm tra cú pháp YAML workflow, chạy `flutter analyze --no-fatal-infos`, `flutter test` và rà soát `git diff`, Then tất cả đều pass, workflow không gắn trigger tự động trên `push`/`pull_request`, và không chứa secret/key Supabase hay thông tin ký Apple. | unit |
| AC4 | Given quyết định `C-06`, `C-07`, `BS-03` (không dùng Apple Developer/APNs cho iOS), When kiểm tra workflow và cấu hình trong `frontend/mobile/ios/`, Then lệnh build dùng `--no-codesign`, không yêu cầu chứng chỉ `.p12`/APNs/`GoogleService-Info.plist`, và target iOS (`IPHONEOS_DEPLOYMENT_TARGET` / `Podfile`) đạt tối thiểu `15.5`. | unit |
| AC5 | Given file `.ipa` tải từ GitHub Actions Artifact đã được ký tạm bằng Apple ID miễn phí (qua Sideloadly / AltStore / SideStore), When cài đặt và mở ứng dụng trên iPhone thật (iOS ≥ `15.5`), Then ứng dụng khởi chạy thành công, kết nối được tới `DRUGTIME_API_BASE_URL` (không hiện màn "Thiếu cấu hình máy chủ") và không crash khi mở thư viện ảnh (`NSPhotoLibraryUsageDescription`). | manual *(cần thiết bị iPhone thật + công cụ sideload)* |

## 9. Câu hỏi mở

Q1 [không chặn] Cách cung cấp `DRUGTIME_API_BASE_URL` khi bấm chạy workflow `workflow_dispatch`?
- Ảnh hưởng: Thay đổi khai báo input `api_base_url` trong workflow YAML và bước kiểm tra fallback sang GitHub Repository Variable.
- Lựa chọn: A (input `api_base_url` không bắt buộc; nếu bỏ trống sẽ tự lấy Repository Variable `DRUGTIME_API_BASE_URL`, nếu cả hai đều trống thì fail sớm) / B (bắt buộc nhập tay `api_base_url` mỗi lần chạy `workflow_dispatch`).
- Giả định mặc định: A — tiện bấm chạy nhanh khi đã cấu hình Variable cố định trên GitHub, vẫn ghi đè được URL khác khi cần và vẫn chặn build nếu thiếu URL.

Q2 [không chặn] Workflow build `.ipa` có cần chạy lại `flutter analyze` và `flutter test` trước khi build không?
- Ảnh hưởng: Thay đổi cấu trúc job và thời gian/phút chạy CI mỗi lần xuất `.ipa`.
- Lựa chọn: A (chỉ chạy bước build & đóng gói `.ipa` trên `macos-15`, dựa vào `mobile-ci.yml` trên `ubuntu-latest` đã kiểm tra lint/test sẵn) / B (thêm job `ubuntu-latest` chạy `analyze` + `test` trước, pass mới chạy job `macos-15`).
- Giả định mặc định: A — tiết kiệm thời gian chờ và giữ workflow xuất `.ipa` độc lập, gọn nhẹ.

Q3 [không chặn] Trong task này có cập nhật luôn `IPHONEOS_DEPLOYMENT_TARGET = 15.5` trong `project.pbxproj` và thêm `NSPhotoLibraryUsageDescription` trong `Info.plist` không, hay chỉ thêm riêng file workflow GitHub Actions?
- Ảnh hưởng: Phạm vi file sửa trong `frontend/mobile/ios/` và tiêu chí AC4/AC5 liên quan tới cấu hình iOS cục bộ.
- Lựa chọn: A (thêm file workflow + cập nhật `IPHONEOS_DEPLOYMENT_TARGET = 15.5` trong `project.pbxproj` + thêm `NSPhotoLibraryUsageDescription` trong `Info.plist`) / B (chỉ thêm duy nhất file workflow trong `frontend/.github/workflows/`, chỉ vá `Podfile` tạm trên runner lúc build).
- Giả định mặc định: A — đồng bộ target iOS `15.5` và quyền thư viện ảnh trong repo để tránh mismatch giữa Xcode project và CocoaPods cũng như tránh crash khi chọn ảnh trên iPhone.

## 10. Giả định

- Phiên bản Flutter trên workflow iOS giữ đồng bộ `3.47.9` (channel `stable`) giống `frontend/.github/workflows/mobile-ci.yml`.
- Tên file workflow dự kiến đặt tại `frontend/.github/workflows/mobile-ios-ipa.yml`, chạy trên `macos-15` (Apple Silicon), lưu artifact trong 14 ngày.
- Trước khi chuyển sang giai đoạn `implement` và sửa file trong `frontend`, sẽ kiểm tra và tách nhánh task riêng theo `wf-git` để không trộn lẫn với các thay đổi hiện đang có trên nhánh hiện tại.

## 11. Phát sinh

- Cả superproject và submodule `frontend` hiện đang đứng trên nhánh `fix/adhoc-20261212-otp-keyboard-overflow` (không phải nhánh riêng của task này).
- Chạy `python .agents/scripts/scope.py adhoc-20261212-ios-unsigned-ipa-ci --stage requirement` (log: `work/adhoc-20261212-ios-unsigned-ipa-ci/evidence/requirement-scope.log`) báo 7 file có sẵn trong working tree từ trước (không do task này tạo/sửa):
  - `Team1_DTU.zip`
  - `frontend/mobile/android/app/build.gradle.kts`
  - `frontend/mobile/android/app/proguard-rules.pro`
  - `frontend/mobile/android/key.properties.example`
  - `tests/__pycache__/test_smoke.cpython-314-pytest-9.1.1.pyc`
  - `tests/e2e/mobile_login/__pycache__/run_e2e.cpython-314.pyc`
  - `tests/e2e/mobile_login/__pycache__/test_run_e2e.cpython-314-pytest-9.1.1.pyc`
- Cần người dùng xác nhận giữ nguyên hay commit/stash/dọn các thay đổi sẵn có này (và tách nhánh mới từ `main` trong `frontend`) trước khi sang giai đoạn `implement`.

## 12. Size

- `size`: M
- Lý do: Tổng khối lượng thay đổi dự kiến vượt ngưỡng 50 dòng của size S (riêng file workflow YAML khoảng 70–85 dòng, cộng thêm cập nhật `project.pbxproj` và `Info.plist` trong `frontend`), nên xếp size M theo quy tắc "không chắc giữa hai mức thì chọn mức lớn hơn". Toàn bộ thay đổi chỉ nằm gọn trong 1 submodule (`frontend`).

## Bước tiếp theo

- Đang chờ: người duyệt xem lại bản phân tích (và trả lời Q1–Q3 nếu muốn đổi giả định mặc định), sau đó duyệt giai đoạn `requirement`.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261212-ios-unsigned-ipa-ci requirement` trong terminal (chưa sửa file nào trong `frontend` cho tới giai đoạn `implement`).
- Cập nhật lần cuối: 2026-12-12 19:18, Antigravity
