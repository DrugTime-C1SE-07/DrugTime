---
task: adhoc-20261212-ios-unsigned-ipa-ci
stage: plan
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-12 20:28 +0700
content_hash: sha256:8e0bafeeced1a871
inputs:
  01-requirement.md: sha256:187a04cb47e2ca3b
---

# adhoc-20261212-ios-unsigned-ipa-ci · Plan

## 1. Giải pháp

Bám theo `01-requirement.md` đã duyệt (giữ giả định mặc định Q1=A, Q2=A, Q3=A), giải pháp bổ sung pipeline build `.ipa` chưa ký trên GitHub Actions (`macos-15`) và chuẩn hóa cấu hình iOS tối thiểu trong submodule `frontend`, không sửa logic nghiệp vụ hay backend.

### Luồng chạy pipeline CI (`frontend/.github/workflows/mobile-ios-ipa.yml`)

```text
workflow_dispatch (inputs: api_base_url?, invite_link_host?)
  │
  ▼
1. actions/checkout@v4
  │
  ▼
2. Resolve & validate config (bash .github/scripts/resolve-ios-build-config.sh)
   - Đọc qua env: INPUT_API_BASE_URL / VAR_API_BASE_URL (vars.DRUGTIME_API_BASE_URL)
   - Trim khoảng trắng, bỏ dấu '/' dư cuối URL, chặn xuống dòng/sai scheme http(s)://
   - Cả hai rỗng hoặc không hợp lệ → fail ngay (exit ≠ 0) TRƯỚC setup Flutter & pod install
   - Tương tự cho invite_link_host (tùy chọn; rỗng thì không truyền --dart-define để app giữ defaultValue)
  │
  ▼
3. subosito/flutter-action@v2 (flutter-version: '3.47.9', channel: 'stable', cache: true)
   với env FLUTTER_SWIFT_PACKAGE_MANAGER: 'false', COCOAPODS_DISABLE_STATS: 'true'
  │
  ▼
4. flutter precache --ios && flutter pub get  (working-directory: mobile)
   - Tải Flutter.xcframework (bắt buộc trước pod install theo podhelper.rb)
   - Sinh ios/Flutter/Generated.xcconfig và .symlinks/plugins/*
  │
  ▼
5. pod install --repo-update  (working-directory: mobile/ios)
   - Dùng mobile/ios/Podfile (platform :ios, '15.5', loại armv7, PERMISSION_CAMERA=1)
  │
  ▼
6. flutter build ios --release --no-codesign --dart-define=DRUGTIME_API_BASE_URL=... [+ DRUGTIME_INVITE_LINK_HOST nếu có]
  │
  ▼
7. Đóng gói Payload/Runner.app thành .ipa:
   - Kiểm tra mobile/build/ios/iphoneos/Runner.app tồn tại
   - Copy bằng `ditto` (bảo toàn symlink/metadata chuẩn macOS) vào build/ios/ipa/Payload/Runner.app
   - Nén bằng `zip -qry` (bảo toàn symlink trong .framework) thành DrugTime-ios-unsigned-<run>-<sha7>.ipa
   - Kiểm tra file .ipa khác rỗng (`test -s`)
  │
  ▼
8. actions/upload-artifact@v4 (retention-days: 14, if-no-files-found: error)
```

### Các quyết định thiết kế chính

1. **Tách script `.github/scripts/resolve-ios-build-config.sh` thay vì viết inline shell trong YAML**:
   - *Chọn*: tách script POSIX/bash (line ending LF), truyền `inputs.*` và `vars.*` qua biến môi trường `env:`.
   - *Bỏ*: nội suy `${{ inputs.* }}` trực tiếp trong `run:` (nguy cơ command injection, khó test).
   - *Lợi ích*: kiểm chứng được thực tế bằng unit test cho mọi nhánh lỗi/biên của AC2; chuẩn hóa cắt dấu `/` cuối URL vì `AuthApiService._post` ghép chuỗi trực tiếp `Uri.parse('$baseUrl$path')` (dấu `/` dư tạo `//auth/...`).
2. **Commit `mobile/ios/Podfile` cùng 2 dòng `#include?` trong `Debug.xcconfig`/`Release.xcconfig` thay vì vá tạm bằng `sed` trên runner**:
   - *Chọn*: commit `Podfile` chuẩn dựa trên template Flutter 3.47 (`Podfile-ios`), đặt `platform :ios, '15.5'`, giữ `use_frameworks!`, `post_install` nâng `IPHONEOS_DEPLOYMENT_TARGET >= 15.5` (có guard `nil`), loại `armv7` theo tài liệu chính thức của `google_mlkit_text_recognition: 0.17.1`, và bật `PERMISSION_CAMERA=1` cho target `permission_handler_apple` (vì app gọi `Permission.camera` tại `camera_permission.dart` và `system_capture_source.dart`).
   - *Bỏ*: để Flutter tự sinh `Podfile` rồi dùng `sed` sửa tạm trên CI (mong manh khi template Flutter thay đổi, máy Mac cục bộ vẫn lỗi `pod install`, và thiếu macro `PERMISSION_CAMERA=1` khiến quyền camera trên iPhone luôn trả `permanentlyDenied`).
3. **Tắt Swift Package Manager trong workflow (`FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'`) thay vì chạy hybrid mặc định của Flutter 3.47.9**:
   - *Chọn*: tắt SwiftPM để 100% plugin iOS đi qua CocoaPods.
   - *Bỏ*: để mặc định `enabledByDefault: true` trên Flutter 3.47 (`features.dart:239`).
   - *Lý do*: `firebase_core: 5.1.0` kéo `firebase-ios-sdk 13.1.1` qua SPM nhưng pin `12.19.3` qua CocoaPods, trong khi `google_mlkit_text_recognition: 0.17.1`, `sqflite_sqlcipher`, `flutter_local_notifications`, `flutter_tts` chỉ có CocoaPods podspec. Chạy hybrid khiến `Firebase` (SPM) và `GoogleMLKit` (CocoaPods) dễ xung đột duplicate symbols (`GoogleUtilities`/`nanopb`/`PromisesObjC`), đồng thời khiến Flutter cố tự sửa `project.pbxproj` trên CI.
4. **Chỉ truyền `--dart-define=DRUGTIME_INVITE_LINK_HOST=...` khi giá trị khác rỗng**:
   - Truyền cờ rỗng sẽ ghi đè `defaultValue: 'drug-time-frontend.vercel.app'` trong `AppConfig.inviteLinkHost` thành chuỗi rỗng `""`. Bỏ qua cờ khi rỗng giữ nguyên mặc định.
5. **Chỉ chạy job `build-unsigned-ipa` trên `macos-15`, không thêm job `ubuntu-latest` chạy lại `analyze`/`test` (theo Q2=A)**:
   - `mobile-ci.yml` đã chạy `analyze` và `test` trên mọi `push`/`pull_request`; workflow `.ipa` giữ gọn nhẹ để xuất bản cài đặt nhanh theo yêu cầu.

### Đối chiếu bất biến kiến trúc (`AGENTS.md`)

- **Bất biến #1 (Client chỉ gọi Backend API, không chứa Supabase key/bí mật)**: Giữ vững. Workflow đặt `permissions: contents: read`, chỉ truyền `DRUGTIME_API_BASE_URL` và tùy chọn `DRUGTIME_INVITE_LINK_HOST`, không nhúng Supabase key, token, chứng chỉ `.p12`, provisioning profile hay `GoogleService-Info.plist`. Unit test `T-U4` kiểm tra chặn các từ khóa nhạy cảm trong workflow và script.
- **Bất biến #2–#7**: Không bị ảnh hưởng (không thay đổi API, phân quyền, `access_logs`, ghi nhận liều, kiểm tra tương tác hay múi giờ).

### Quyết định nghiệp vụ áp dụng

Đã đối chiếu lại nguồn gốc `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`, quy ước trạng thái đầu file, mục 6.3, mục 15, mục 16 và mục 17 #4). Không có thay đổi hay mâu thuẫn nào so với `01-requirement.md`.

| Mã | Quy tắc cụ thể theo nguồn | Trạng thái nguồn | AC | Bước Pn | Test |
|---|---|---|---|---|---|
| `C-06` | Mục 6.3: Chấp nhận giảm phạm vi iOS (Free Apple ID, cài qua Mac, không APNs); kiểm thử đầy đủ thông báo trên Android/FCM. | ☑️ | AC1, AC4, AC5 | P2, P3, P4, P5 | T-U4, T-U5, T-M1, T-M2 |
| `C-07` | Mục 6.3: Người thân dùng iPhone chỉ thấy cập nhật hộp thư khi tự mở app. Push bổ sung và SLO FCM chỉ áp dụng nơi có push. | ☑️ | AC4 | P3, P5 | T-U4, T-U5 |
| `BS-03` | Mục 6.3 & Mục 17 (#4): Không mua tài khoản Apple Developer/APNs; trên iOS chấp nhận hộp thư trong app cập nhật trễ và không áp yêu cầu thời gian thực; đóng BQ-022 theo C-06/C-07. | 🆕 | AC1, AC4 | P3, P5 | T-U4, T-U5, T-M1 |

*Ghi chú*: Mục 6.3 còn `MT-10` (`⏳`, *"Đính chính tiêu chí nghiệm thu cảnh báo người thân theo iOS/Android"*) và mục còn mở `BQ-020` (`❓`) — không thuộc phạm vi CI đóng gói `.ipa`, giữ nguyên trạng thái nguồn và không tự chốt. Quyết định `C-03` (`☑️`, mục 15: triển khai Backend trên Render dùng HTTPS) phù hợp với App Transport Security (ATS) mặc định của iOS nên không tắt ATS trong `Info.plist`.

## 2. Khảo sát

| File đã đọc | Điều rút ra |
|---|---|
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`, quy ước trạng thái, mục 6.3, 15, 16, 17 #4) | Xác nhận `C-06` (`☑️`), `C-07` (`☑️`), `BS-03` (`🆕`) chốt không mua Apple Developer/APNs, dùng Free Apple ID cài bản không APNs; `C-03` (`☑️`) triển khai Backend trên Render. |
| `frontend/.github/workflows/mobile-ci.yml` | CI hiện có dùng `subosito/flutter-action@v2` với `flutter-version: '3.47.9'`, `channel: 'stable'`, `cache: true`, `cd mobile`, chạy `flutter analyze --no-fatal-infos`, `flutter test`, `flutter build apk --debug`. |
| `frontend/mobile/pubspec.yaml` & `pubspec.lock` (+ podspec/Package.swift trong `D:\PubCache`) | `google_mlkit_text_recognition 0.17.1` và `google_mlkit_commons 0.13.0` đòi `platform = :ios, '15.5'`, `static_framework = true`, chỉ có CocoaPods (không có SPM) và README chính thức yêu cầu `platform :ios, '15.5'` + loại `armv7` + nâng `IPHONEOS_DEPLOYMENT_TARGET` cho pod targets. `firebase_core 5.1.0` & `firebase_messaging 17.0.1` pin CocoaPods `12.19.3` (`firebase_sdk_version.rb`) nhưng dùng `13.1.1` ở SPM (`Package.swift`). `image_picker_ios 0.8.13+13` đòi iOS `15.0`. `sqflite_sqlcipher 3.4.1`, `flutter_local_notifications 17.2.4`, `flutter_tts 4.2.5` chỉ có CocoaPods. `permission_handler_apple 9.6.4` yêu cầu macro `PERMISSION_*` trong `Podfile` khi dùng CocoaPods. |
| `frontend/mobile/ios/Runner.xcodeproj/project.pbxproj` | Bundle ID `vn.drugtime.drugtimeMobile`; 3 cấu hình cấp Project (`Profile` dòng 353, `Debug` dòng 479, `Release` dòng 530) đang đặt `IPHONEOS_DEPLOYMENT_TARGET = 13.0;`; target `Runner`/`RunnerTests` kế thừa từ Project; chưa migrate sang SwiftPM; chưa có `DEVELOPMENT_TEAM`. |
| `frontend/mobile/ios/Runner/Info.plist` | Đã có `NSCameraUsageDescription` và `NSFaceIDUsageDescription`; thiếu `NSPhotoLibraryUsageDescription`. |
| `frontend/mobile/ios/Flutter/Debug.xcconfig`, `Release.xcconfig`, `AppFrameworkInfo.plist` | `Debug.xcconfig` và `Release.xcconfig` mới chỉ có `#include "Generated.xcconfig"`, chưa có `#include? "Pods/Target Support Files/Pods-Runner/Pods-Runner.<mode>.xcconfig"`. `AppFrameworkInfo.plist` không khóa cứng `MinimumOSVersion` (chuẩn Flutter mới). |
| `frontend/mobile/ios/Runner/AppDelegate.swift`, `SceneDelegate.swift`, `ios/.gitignore` | `AppDelegate` dùng `FlutterImplicitEngineDelegate` + `GeneratedPluginRegistrant`, không gọi trực tiếp Firebase/APNs. `ios/.gitignore` chỉ bỏ `**/Pods/`, `Flutter/Generated.xcconfig`, `Flutter/Flutter.podspec`, `Flutter/ephemeral/`, không bỏ `ios/Podfile`. |
| `frontend/mobile/lib/core/config/app_config.dart`, `.env.example`, `lib/features/auth/data/sources/auth_api_service.dart` | `AppConfig.apiBaseUrl` đọc `DRUGTIME_API_BASE_URL`; `inviteLinkHost` có `defaultValue: 'drug-time-frontend.vercel.app'`. `AuthApiService._post` (dòng 93) nối chuỗi `Uri.parse('$baseUrl$path')` nên cần cắt dấu `/` dư ở cuối `DRUGTIME_API_BASE_URL`. |
| `frontend/mobile/lib/main.dart`, `lib/features/family_link/data/sources/camera_permission.dart`, `lib/features/medication_capture/data/system_capture_source.dart` | `main.dart:162–163` chỉ gọi `initializeFamilyFirebase()` khi chạy Android → iOS không crash dù chưa có `GoogleService-Info.plist`. App gọi `Permission.camera` (qua `permission_handler`) ở cả quét QR lẫn chụp đơn thuốc, và gọi `ImagePicker().pickImage(source: ImageSource.gallery)` với `CameraController(..., enableAudio: false)`. |
| Flutter SDK (`Podfile-ios`, `cocoapods.dart`, `podhelper.rb`, `features.dart`, `xcode_project.dart`) | Flutter 3.47 bật SwiftPM mặc định (`FLUTTER_SWIFT_PACKAGE_MANAGER` override). `podhelper.rb:55` yêu cầu chạy `flutter precache --ios` trước `pod install` thủ công để có `Flutter.xcframework`. `cocoapods.dart:308` kỳ vọng `#include? "Pods/Target Support Files/Pods-Runner/Pods-Runner.<mode>.xcconfig"` trong `Debug.xcconfig`/`Release.xcconfig`. |
| `frontend/mobile/test/core/config/app_config_test.dart`, `test/core/app_assets_test.dart` | Quy ước unit test Dart thuần đặt trong `mobile/test/core/...`, chạy bằng `flutter test` mà không cần thêm package ngoài `pubspec.yaml`. |

## 3. File sẽ thay đổi (ranh giới phạm vi)

<!-- scope.py đọc bảng này. Đường dẫn tính từ gốc submodule; được dùng glob, ví dụ `src/<module>/auth/**`. -->

| Submodule | Đường dẫn | Thêm / sửa / xóa | Mục đích |
|---|---|---|---|
| `frontend` | `frontend/.github/scripts/resolve-ios-build-config.sh` | Thêm | Script bash (LF) chuẩn hóa và kiểm chứng `DRUGTIME_API_BASE_URL` (ưu tiên input, fallback Repository Variable, fail sớm khi rỗng/sai format) và tùy chọn `DRUGTIME_INVITE_LINK_HOST` *(ghi kèm prefix `frontend/` để `scope.py` không cắt dấu `.` ở đầu `.github/`)* |
| `frontend` | `frontend/.github/workflows/mobile-ios-ipa.yml` | Thêm | Workflow GitHub Actions (`workflow_dispatch`, `macos-15`) kiểm chứng cấu hình, chạy `flutter precache --ios`, `flutter pub get`, `pod install --repo-update`, `flutter build ios --release --no-codesign`, đóng gói `Payload/Runner.app` thành `.ipa` và upload Artifact *(ghi kèm prefix `frontend/` để `scope.py` giữ nguyên `.github/`)* |
| `frontend` | `mobile/ios/Podfile` | Thêm | Cấu hình CocoaPods chuẩn với `platform :ios, '15.5'`, `use_frameworks!`, `post_install` nâng `IPHONEOS_DEPLOYMENT_TARGET >= 15.5`, loại `armv7` theo `google_mlkit_text_recognition` và bật `PERMISSION_CAMERA=1` cho `permission_handler_apple` |
| `frontend` | `mobile/ios/Flutter/Debug.xcconfig` | Sửa | Bổ sung `#include? "Pods/Target Support Files/Pods-Runner/Pods-Runner.debug.xcconfig"` trước `#include "Generated.xcconfig"` |
| `frontend` | `mobile/ios/Flutter/Release.xcconfig` | Sửa | Bổ sung `#include? "Pods/Target Support Files/Pods-Runner/Pods-Runner.release.xcconfig"` trước `#include "Generated.xcconfig"` |
| `frontend` | `mobile/ios/Runner.xcodeproj/project.pbxproj` | Sửa | Nâng `IPHONEOS_DEPLOYMENT_TARGET` từ `13.0` lên `15.5` ở cả 3 cấu hình `Debug`, `Release`, `Profile` |
| `frontend` | `mobile/ios/Runner/Info.plist` | Sửa | Bổ sung key `NSPhotoLibraryUsageDescription` cho tính năng chọn ảnh từ thư viện (`image_picker`) |
| `frontend` | `mobile/test/core/config/ios_unsigned_ipa_ci_test.dart` | Thêm | Unit test chạy cùng `flutter test` kiểm chứng logic `resolve-ios-build-config.sh`, cấu trúc & ràng buộc an toàn của `mobile-ios-ipa.yml`, và cấu hình iOS (`project.pbxproj`, `Podfile`, `xcconfig`, `Info.plist`) |

## 4. Checklist

- [ ] P1 [frontend] Tạo script chuẩn hóa và kiểm chứng cấu hình đầu vào build iOS (line ending LF) — file: `.github/scripts/resolve-ios-build-config.sh` — AC: AC2, AC3 — xong khi: script ưu tiên `INPUT_API_BASE_URL` rồi fallback `VAR_API_BASE_URL`, cắt khoảng trắng hai đầu và dấu `/` cuối URL, trả exit code ≠ 0 kèm thông báo lỗi rõ ràng trên stderr khi cả hai rỗng/chỉ khoảng trắng/thiếu scheme `http(s)://`/thiếu host/chứa khoảng trắng giữa URL hoặc xuống dòng, cảnh báo `::warning::` nếu dùng `http://`, xử lý tùy chọn `invite_link_host`, ghi đúng `$GITHUB_OUTPUT`, và không chứa byte `\r`.
- [ ] P2 [frontend] Nâng `IPHONEOS_DEPLOYMENT_TARGET` lên `15.5` ở cả 3 build config `Debug`, `Release`, `Profile` — file: `mobile/ios/Runner.xcodeproj/project.pbxproj` — AC: AC1, AC4 — xong khi: không còn dòng `IPHONEOS_DEPLOYMENT_TARGET = 13.0;`, có đúng 3 dòng `IPHONEOS_DEPLOYMENT_TARGET = 15.5;`, giữ nguyên bundle ID `vn.drugtime.drugtimeMobile` và không thêm `DEVELOPMENT_TEAM`.
- [ ] P3 [frontend] Thêm `Podfile` chuẩn iOS `15.5` và cập nhật `Debug.xcconfig`, `Release.xcconfig` — file: `mobile/ios/Podfile`, `mobile/ios/Flutter/Debug.xcconfig`, `mobile/ios/Flutter/Release.xcconfig` — AC: AC1, AC4 — xong khi: `Podfile` khai báo `platform :ios, '15.5'`, `use_frameworks!`, `post_install` đặt `EXCLUDED_ARCHS[sdk=*] = 'armv7'`, nâng `IPHONEOS_DEPLOYMENT_TARGET >= 15.5` (có guard giá trị nil/rỗng), bật `'PERMISSION_CAMERA=1'` cho target `permission_handler_apple` giữ `$(inherited)`, và hai file `.xcconfig` đều có `#include? "Pods/Target Support Files/Pods-Runner/Pods-Runner.<mode>.xcconfig"`.
- [ ] P4 [frontend] Bổ sung `NSPhotoLibraryUsageDescription` vào `Info.plist` — file: `mobile/ios/Runner/Info.plist` — AC: AC5 — xong khi: key `NSPhotoLibraryUsageDescription` tồn tại với mô tả tiếng Việt rõ ràng, không làm hỏng XML plist hay sửa các key hiện có (`NSCameraUsageDescription`, `NSFaceIDUsageDescription`).
- [ ] P5 [frontend] Tạo workflow GitHub Actions build `.ipa` chưa ký trên `macos-15` — file: `.github/workflows/mobile-ios-ipa.yml` — AC: AC1, AC2, AC3, AC4 — xong khi: workflow chỉ có trigger `workflow_dispatch` (không có `push`/`pull_request`), `permissions: contents: read`, `timeout-minutes: 45`, `FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'`, chạy `bash .github/scripts/resolve-ios-build-config.sh` (truyền input/var qua `env:`) trước `subosito/flutter-action@v2` (`3.47.9`, `stable`), `flutter precache --ios`, `flutter pub get`, `pod install --repo-update`, `flutter build ios --release --no-codesign`, đóng gói `Payload/Runner.app` bằng `ditto` + `zip -qry`, kiểm tra file `.ipa` khác rỗng (`test -s`) và upload bằng `actions/upload-artifact@v4` (`retention-days: 14`, `if-no-files-found: error`), không chứa bí mật hay thông tin ký Apple, và parse hợp lệ qua `yaml.safe_load`.
- [ ] P6 [frontend] Viết unit test kiểm chứng script đầu vào, workflow YAML và cấu hình iOS — file: `mobile/test/core/config/ios_unsigned_ipa_ci_test.dart` — AC: AC2, AC3, AC4, AC5 — xong khi: `cd frontend/mobile && flutter test test/core/config/ios_unsigned_ipa_ci_test.dart` chạy pass toàn bộ các ca `T-U1`–`T-U5`.
- [ ] P7 [frontend] Chạy kiểm tra YAML, `flutter analyze --no-fatal-infos`, toàn bộ `flutter test` và `scope.py --stage implement` — file: `.github/workflows/mobile-ios-ipa.yml`, `mobile/test/core/config/ios_unsigned_ipa_ci_test.dart` — AC: AC2, AC3, AC4 — xong khi: tất cả lệnh trả exit code 0 và output thô được lưu vào `work/adhoc-20261212-ios-unsigned-ipa-ci/evidence/`.

## 5. Test

### Unit

| Test dự kiến | AC | Submodule |
|---|---|---|
| `T-U1`: `resolve-ios-build-config.sh` — ưu tiên input `api_base_url` hơn Repository Variable, trim khoảng trắng hai đầu, bỏ dấu `/` dư cuối URL, ghi đúng `api_base_url` vào `$GITHUB_OUTPUT` (`mobile/test/core/config/ios_unsigned_ipa_ci_test.dart`) | AC2 | `frontend` |
| `T-U2`: `resolve-ios-build-config.sh` — input `api_base_url` rỗng thì fallback sang `VAR_API_BASE_URL`; `invite_link_host` ưu tiên input → fallback Variable → trả rỗng khi cả hai bỏ trống để giữ `AppConfig.inviteLinkHost` mặc định (`mobile/test/core/config/ios_unsigned_ipa_ci_test.dart`) | AC2 | `frontend` |
| `T-U3`: `resolve-ios-build-config.sh` — các nhánh lỗi & biên: cả input và Variable đều rỗng; chỉ gồm khoảng trắng/tab; thiếu scheme `http://`/`https://`; chỉ có scheme không có host (`https://`); chứa khoảng trắng giữa URL hoặc ký tự xuống dòng `\n` (chặn injection `$GITHUB_OUTPUT`); kiểm tra script dùng LF không chứa `\r` (`mobile/test/core/config/ios_unsigned_ipa_ci_test.dart`) | AC2, AC3 | `frontend` |
| `T-U4`: Rà soát cấu trúc & bảo mật `mobile-ios-ipa.yml` (kèm xác thực `yaml.safe_load` bằng Python) — chỉ kích hoạt `workflow_dispatch` (không có `push`/`pull_request`), `runs-on: macos-15`, Flutter `3.47.9` (`stable`), `FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'`, bước validate nằm trước `pod install` và `flutter build ios`, truyền `inputs.*` qua `env:` (không nội suy trực tiếp trong lệnh shell), có `flutter precache --ios`, `--release --no-codesign`, `ditto` + `zip -qry` cho `Payload/Runner.app`, kiểm tra file `.ipa` khác rỗng, `upload-artifact@v4` (`retention-days: 14`), không chứa từ khóa bí mật/ký Apple (`SUPABASE_`, `service_role`, `anon_key`, `.p12`, `mobileprovision`, `GoogleService-Info`, `DEVELOPMENT_TEAM`) (`mobile/test/core/config/ios_unsigned_ipa_ci_test.dart`) | AC2, AC3, AC4 | `frontend` |
| `T-U5`: Kiểm tra cấu hình iOS — `project.pbxproj` có đủ 3 dòng `IPHONEOS_DEPLOYMENT_TARGET = 15.5;` và không còn `13.0`; `Podfile` có `platform :ios, '15.5'`, `use_frameworks!`, loại `armv7`, nâng deployment target `15.5`, bật `PERMISSION_CAMERA=1`; `Debug.xcconfig`/`Release.xcconfig` có `#include?` trỏ đúng `Pods-Runner.<mode>.xcconfig`; `Info.plist` có `NSPhotoLibraryUsageDescription` khác rỗng và XML hợp lệ (`mobile/test/core/config/ios_unsigned_ipa_ci_test.dart`) | AC4, AC5 | `frontend` |

### Tích hợp

| Test dự kiến | AC / kịch bản chất lượng | Ghi chú |
|---|---|---|
| Không thêm test tích hợp tự động | Không có AC mức `integration` trong `01-requirement.md`; task không chạm vùng rủi ro (dữ liệu sức khỏe, phân quyền người thân, ghi nhận liều/đồng bộ, tương tác thuốc, schema, ranh giới module, bí mật) nên không áp dụng kịch bản QA.01–QA.11 trong `tests/` hay `backend/tests/integration/`. | Ở giai đoạn `wf-test`, chạy lại toàn bộ bộ test mobile + lập test case Excel theo `wf-testcase`. |
| `T-M1` *(manual — runner macOS GitHub Actions)*: Kích hoạt `workflow_dispatch` trên repo `DrugTime-frontend` với `DRUGTIME_API_BASE_URL` hợp lệ (và thử 1 lượt bỏ trống cả input lẫn Variable để xác nhận fail sớm) | AC1 (và kiểm chứng thực tế AC2) | Cần đẩy nhánh lên GitHub và chạy trên runner `macos-15` (máy dev đang chạy Windows). |
| `T-M2` *(manual — iPhone thật)*: Tải artifact `.ipa`, ký tạm bằng Apple ID miễn phí qua Sideloadly / AltStore / SideStore, cài và mở app trên iPhone (iOS ≥ `15.5`), xác nhận kết nối được tới `DRUGTIME_API_BASE_URL` và mở thư viện ảnh chọn ảnh không crash | AC5 | Cần thiết bị iPhone thật + công cụ sideload. |

## 6. Migration

Không có.

## 7. Nhánh git

Theo `wf-git` (`type: feature`, nhánh gốc `main` trong `.gitmodules`):

| Submodule | Nhánh |
|---|---|
| `.` (superproject) | `feat/adhoc-20261212-ios-unsigned-ipa-ci` |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` |

*Lưu ý tiền điều kiện trước `implement`*: Hiện cả superproject và `frontend` đang đứng trên nhánh `fix/adhoc-20261212-otp-keyboard-overflow` (không phải nhánh task này) và có các thay đổi chưa commit của công việc trước (xem mục 9 & 10). Cần xử lý các thay đổi sẵn có và tách nhánh `feat/adhoc-20261212-ios-unsigned-ipa-ci` từ `main` trước khi sửa file trong `frontend`.

## 8. Rủi ro

| Rủi ro | Cách phát hiện | Cách giảm thiểu |
|---|---|---|
| **Không có máy Mac cục bộ để kiểm chứng `pod install` / `xcodebuild` trước khi push** | Lỗi chỉ lộ khi chạy `T-M1` trên runner `macos-15`. | Đã kiểm tra trực tiếp podspec của toàn bộ plugin trong `pubspec.lock`, `podhelper.rb` và `cocoapods.dart`; kiểm tra tự động `Podfile`, `xcconfig`, `project.pbxproj`, `Info.plist`, YAML và shell script qua `T-U1`–`T-U5` trước khi push. |
| **Xung đột dependency Firebase (`5.1.0`) và Google ML Kit (`0.17.1`) khi build iOS** | Lỗi duplicate symbol (`GoogleUtilities`/`nanopb`/`PromisesObjC`) hoặc lỗi `pod install` trên `macos-15`. | Ép `FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'` để gom toàn bộ plugin về một quản lý gói duy nhất là CocoaPods (`firebase-ios-sdk 12.19.3` + `GoogleMLKit ~> 9.0.0`). Nếu CocoaPods vẫn báo xung đột phiên bản pod transitive khi chạy `T-M1`, ghi nhận log và điều chỉnh ở bước theo dõi. |
| **Tiêu tốn phút chạy runner macOS (hệ số 10x trên repo private)** | Tăng phút Actions nếu build chạy ngoài ý muốn hoặc bị treo. | Chỉ kích hoạt qua `workflow_dispatch` (không có `push`/`pull_request`), đặt `timeout-minutes: 45`, và chạy bước kiểm tra `DRUGTIME_API_BASE_URL` ngay sau checkout để fail nhanh trước khi tải Flutter SDK và CocoaPods. |
| **App Transport Security (ATS) trên iOS chặn kết nối `http://`** | Mở app trên iPhone thật không gọi được API nếu truyền URL `http://`. | Backend chạy HTTPS trên Render (`C-03`); không tắt ATS trong `Info.plist` để giữ an toàn dữ liệu sức khỏe; script in `::warning::` nếu phát hiện URL `http://`. |
| **Giới hạn Free Apple ID khi sideload (hết hạn 7 ngày, giới hạn 3 app/thiết bị, không APNs)** | Người thử nghiệm cần gia hạn sau 7 ngày và không nhận push nền trên iOS. | Đã được chấp nhận chính thức bởi `C-06`, `C-07`, `BS-03`; `main.dart:162–163` đã chặn khởi tạo Firebase trên iOS nên app khởi chạy bình thường không cần `GoogleService-Info.plist`. |
| **Line ending CRLF trên Windows làm gãy script `.sh` trên macOS/Linux** | Lỗi `bad interpreter` hoặc `\r` trong giá trị biến khi chạy trên runner. | Lưu `.github/scripts/resolve-ios-build-config.sh` bằng LF, chạy bằng `bash <script>` (không lệ thuộc bit `+x`), và unit test `T-U3` khẳng định file không chứa `\r`. |
| **Working tree đang bẩn từ task trước** | `scope.py` chặn bàn giao giai đoạn và nguy cơ trộn commit giữa các task. | Dừng hỏi người dùng xử lý/tách nhánh `feat/adhoc-20261212-ios-unsigned-ipa-ci` từ `main` trước khi bắt đầu `implement`. |

## 9. Câu hỏi mở

Q1 [chặn trước implement] Hiện cả superproject và `frontend` đang đứng trên nhánh `fix/adhoc-20261212-otp-keyboard-overflow`, và trong working tree có sẵn các file chưa commit của việc khác (`frontend/mobile/android/app/build.gradle.kts`, `proguard-rules.pro`, `key.properties.example`, `Team1_DTU.zip`, và 3 file `__pycache__/*.pyc` trong `tests/`). Trước khi sang giai đoạn `implement`, người dùng muốn tự xử lý (commit/stash/dọn) các file đó rồi tách nhánh mới `feat/adhoc-20261212-ios-unsigned-ipa-ci` từ `main` ở cả superproject và `frontend` đúng không?
- Ảnh hưởng: Đảm bảo lịch sử git sạch theo `wf-git`, không trộn lẫn thay đổi Android signing vào PR iOS CI, và giúp `scope.py --stage implement` pass.
- Giả định mặc định: Có — người dùng tự xử lý thay đổi sẵn có và tách nhánh `feat/adhoc-20261212-ios-unsigned-ipa-ci` từ `main` trước khi bắt đầu `implement` (agent không tự `stash`/`reset`/`clean` thay đổi của người khác).

Q2 [không chặn] Trong plan này có bổ sung thêm `frontend/mobile/ios/Podfile` (kèm `#include?` trong `Debug.xcconfig`/`Release.xcconfig`) để đáp ứng chính thức `google_mlkit_text_recognition: 0.17.1` (`platform :ios, '15.5'`, loại `armv7`) và bật `PERMISSION_CAMERA=1` cho `permission_handler_apple`, đồng thời ép tắt SwiftPM (`FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'`) trong workflow để tránh xung đột với `firebase_core: 5.1.0`. Người dùng đồng ý với thiết kế này chứ?
- Ảnh hưởng: Thêm 3 file cấu hình iOS trong `frontend/mobile/ios/` (đều thuộc phạm vi submodule `frontend` và AC1/AC4 trong `01-requirement.md`).
- Giả định mặc định: Có — ổn định nhất cho cả runner `macos-15` lẫn máy Mac cục bộ; nếu bỏ `Podfile` khỏi repo thì phải vá tạm trên CI bằng `sed` (dễ hỏng và thiếu macro quyền camera cho `permission_handler_apple`).

## 10. Phát sinh

- Kiểm thử trình đọc bảng phạm vi (`.agents/scripts/scope.py:66`) phát hiện `p.lstrip("./")` cắt mất dấu `.` ở đầu các đường dẫn bắt đầu bằng `.github/...` nếu không có prefix submodule; do đó hai dòng `.github/...` trong bảng "File sẽ thay đổi" ghi dạng `frontend/.github/...` để `scope.py --stage implement` đối khớp chính xác.
- Chạy `python .agents/scripts/scope.py adhoc-20261212-ios-unsigned-ipa-ci --stage plan` (log: `work/adhoc-20261212-ios-unsigned-ipa-ci/evidence/plan-scope.log`) trả về exit code 1 do 7 file có sẵn trong working tree từ trước (trùng khớp mục 11 của `01-requirement.md`); trong giai đoạn `plan`, agent không sửa bất kỳ file nào ngoài `work/adhoc-20261212-ios-unsigned-ipa-ci/`:
  - `Team1_DTU.zip`
  - `frontend/mobile/android/app/build.gradle.kts`
  - `frontend/mobile/android/app/proguard-rules.pro`
  - `frontend/mobile/android/key.properties.example`
  - `tests/__pycache__/test_smoke.cpython-314-pytest-9.1.1.pyc`
  - `tests/e2e/mobile_login/__pycache__/run_e2e.cpython-314.pyc`
  - `tests/e2e/mobile_login/__pycache__/test_run_e2e.cpython-314-pytest-9.1.1.pyc`

## Bước tiếp theo

- Đang chờ: người duyệt xem `03-plan.md`, xác nhận Q1–Q2 (và xử lý các file chưa commit sẵn có + tách nhánh `feat/adhoc-20261212-ios-unsigned-ipa-ci` từ `main` trước khi sang `implement`), sau đó duyệt giai đoạn `plan`.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261212-ios-unsigned-ipa-ci plan` trong terminal. (Khuyến nghị commit `work/adhoc-20261212-ios-unsigned-ipa-ci/` trên nhánh task sau khi duyệt để đồng bộ trạng thái.)
- Cập nhật lần cuối: 2026-12-12 20:26, Antigravity
