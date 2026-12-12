---
task: adhoc-20261212-ios-unsigned-ipa-ci
stage: implement
owner: phucnguyenngoc
started_at: 2026-12-12 20:33
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-12 20:51 +0700
content_hash: sha256:692c055a95def9fe
inputs:
  01-requirement.md: sha256:187a04cb47e2ca3b
  03-plan.md: sha256:8e0bafeeced1a871
---

# adhoc-20261212-ios-unsigned-ipa-ci · Implement

## 1. Tiến độ

| Bước | Trạng thái | Lệnh kiểm tra và kết quả | Log |
|---|---|---|---|
| P1 | xong | Kiểm tra LF (0 byte CR), `bash -n`, chạy 10 ca đầu vào/fallback/cảnh báo `http://`/lỗi rỗng/sai scheme/xuống dòng qua Git Bash — pass 10/10 | `evidence/implement-P1.log` |
| P2 | xong | Kiểm tra `project.pbxproj`: 3/3 build config (`Debug`, `Release`, `Profile`) đặt `IPHONEOS_DEPLOYMENT_TARGET = 15.5;`, giữ nguyên bundle ID `vn.drugtime.drugtimeMobile`, không có `DEVELOPMENT_TEAM` (đã chuẩn hóa LF giữ diff `+3/-3`) | `evidence/implement-P2.log` |
| P3 | xong | Kiểm tra `Podfile` (LF, `platform :ios, '15.5'`, `use_frameworks!`, loại `armv7`, guard `current_target.nil?`, bật `PERMISSION_CAMERA=1` với `$(inherited)`) và `#include?` Pods trong `Debug.xcconfig`/`Release.xcconfig` (LF) — pass | `evidence/implement-P3.log` |
| P4 | xong | Parse `Info.plist` bằng `plistlib`: XML hợp lệ, giữ nguyên `NSCameraUsageDescription` và `NSFaceIDUsageDescription`, đã thêm `NSPhotoLibraryUsageDescription` khác rỗng — pass | `evidence/implement-P4.log` |
| P5 | xong | Parse `.github/workflows/mobile-ios-ipa.yml` bằng `yaml.safe_load` (PyYAML 6.0.3): trigger chỉ `workflow_dispatch`, 8 bước đúng thứ tự, `FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'`, `--no-codesign`, `ditto` + `zip -qry`, không nội suy `inputs.*`/`vars.*` vào `run:`, không chứa từ khóa bí mật/ký Apple — pass | `evidence/implement-P5.log` |
| P6 | xong | `cd frontend/mobile && flutter test test/core/config/ios_unsigned_ipa_ci_test.dart` — 10/10 pass (`T-U1`–`T-U5`, chạy lại sau khi chuẩn hóa LF) | `evidence/implement-P6.log` |
| P7 | xong | `flutter analyze --no-fatal-infos` (`No issues found!`), toàn bộ `flutter test` (`+2343 ~2`, 0 fail), `scope.py --stage implement` (8/8 file `frontend` đều `[OK]`; còn 4 file cũ có sẵn từ trước ngoài `frontend` — xem mục 6) | `evidence/implement-analyze.log`, `evidence/implement-final-frontend.log`, `evidence/implement-scope.log` |

### Truy vết quyết định nghiệp vụ & tiêu chí chấp nhận đã thực hiện

Nguồn đối chiếu: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` (bản 3.1, baseline `QD-2026-10-03-v1`, mục 6.3, 15, 17 #4).

| Quy tắc / AC | Nội dung thực hiện | Test & bằng chứng |
|---|---|---|
| `C-06` (`☑️`), `C-07` (`☑️`), `BS-03` (`🆕`) / **AC4** | Build iOS dùng `--release --no-codesign`, không yêu cầu `.p12`/provisioning profile/APNs/`GoogleService-Info.plist`/`DEVELOPMENT_TEAM`; nâng `IPHONEOS_DEPLOYMENT_TARGET` và `Podfile` lên `15.5`, loại `armv7`, bật `PERMISSION_CAMERA=1` | `T-U4`, `T-U5` (`evidence/implement-P2.log`, `implement-P3.log`, `implement-P5.log`, `implement-P6.log`) |
| **AC2** | Script `.github/scripts/resolve-ios-build-config.sh` ưu tiên input `api_base_url` → fallback `vars.DRUGTIME_API_BASE_URL`, cắt khoảng trắng & dấu `/` cuối, fail ngay (exit ≠ 0 + `::error::`) trước `setup-flutter`/`pod install`/`flutter build ios` khi rỗng, toàn khoảng trắng, sai scheme hoặc có xuống dòng | `T-U1`, `T-U2`, `T-U3`, `T-U4` (`evidence/implement-P1.log`, `implement-P6.log`) |
| **AC3** | Workflow parse hợp lệ qua PyYAML, chỉ gắn `workflow_dispatch` (không có `push`/`pull_request`), `permissions: contents: read`, truyền input qua `env:`, không chứa secret/key Supabase hay thông tin ký Apple; `flutter analyze --no-fatal-infos` và toàn bộ `flutter test` pass | `T-U3`, `T-U4`, lint + full test (`evidence/implement-P5.log`, `implement-analyze.log`, `implement-final-frontend.log`) |
| **AC1** *(manual)* | Đã sẵn sàng pipeline trên `macos-15` (`flutter precache --ios`, `flutter pub get`, `pod install --repo-update`, `flutter build ios --release --no-codesign`, đóng gói `Payload/Runner.app` bằng `ditto` + `zip -qry`, kiểm tra `[ -s ... ]`, `actions/upload-artifact@v4` 14 ngày) | Chờ chạy thử `T-M1` trên GitHub Actions sau khi push nhánh |
| **AC5** *(manual)* | Đã bổ sung `NSPhotoLibraryUsageDescription` trong `Info.plist` và `PERMISSION_CAMERA=1` trong `Podfile`, truyền `DRUGTIME_API_BASE_URL` qua `--dart-define` | `T-U5` (`evidence/implement-P4.log`, `implement-P6.log`); chờ cài đặt sideload thử `T-M2` trên iPhone thật |

## 2. File đã thay đổi

| Submodule | Nhánh | File |
|---|---|---|
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `.github/scripts/resolve-ios-build-config.sh` (thêm) |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `.github/workflows/mobile-ios-ipa.yml` (thêm) |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `mobile/ios/Podfile` (thêm) |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `mobile/ios/Flutter/Debug.xcconfig` (sửa) |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `mobile/ios/Flutter/Release.xcconfig` (sửa) |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `mobile/ios/Runner.xcodeproj/project.pbxproj` (sửa) |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `mobile/ios/Runner/Info.plist` (sửa) |
| `frontend` | `feat/adhoc-20261212-ios-unsigned-ipa-ci` | `mobile/test/core/config/ios_unsigned_ipa_ci_test.dart` (thêm) |

Kết quả `python .agents/scripts/scope.py adhoc-20261212-ios-unsigned-ipa-ci --stage implement`: 8/8 file trong `frontend` đều `[OK]` (0 `[CHƯA SỬA]`, 0 file ngoài phạm vi trong `frontend`); còn 4 file untracked có sẵn từ trước ngoài `frontend` (`Team1_DTU.zip` và 3 file `tests/**/__pycache__/*.pyc` — chi tiết ở mục 6) — log: `evidence/implement-scope.log`

## 3. Kết quả test cuối

| Submodule | Lệnh | Kết quả (pass/fail/skip) | Log |
|---|---|---|---|
| `frontend` | `python` (`yaml.safe_load` + rà soát cấu trúc `mobile-ios-ipa.yml`) | Pass (8 bước đúng thứ tự, chỉ `workflow_dispatch`) | `evidence/implement-P5.log` |
| `frontend` | `cd frontend/mobile && flutter analyze --no-fatal-infos` | Pass (`No issues found!`) | `evidence/implement-analyze.log` |
| `frontend` | `cd frontend/mobile && flutter test test/core/config/ios_unsigned_ipa_ci_test.dart` | 10 pass / 0 fail / 0 skip | `evidence/implement-P6.log` |
| `frontend` | `cd frontend/mobile && flutter test` | 2343 pass / 0 fail / 2 skip *(2 test có sẵn trong repo ghi `Skip: Requires local API/DB fixture; run in stage test.`)* | `evidence/implement-final-frontend.log` |

## 3b. Bộ test case Excel (chỉ task size S)

Làm ở giai đoạn test (task size M).

## 4. Migration

Không có.

## 5. Ghi chú cho người review

- **Tắt Swift Package Manager trong workflow (`FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'`)**: Flutter 3.47.9 bật SwiftPM mặc định; ép dùng CocoaPods giúp `firebase_core` (`12.19.3`) và `google_mlkit_text_recognition` (`~> 9.0.0`) dùng chung một trình quản lý pod, tránh duplicate symbols (`GoogleUtilities`/`nanopb`) và tránh Flutter tự sửa `project.pbxproj` trên runner.
- **`Podfile` an toàn với Flutter 3.47 `podhelper.rb`**: `flutter_additional_ios_build_settings` xóa `IPHONEOS_DEPLOYMENT_TARGET` với các pod < 15, nên block `post_install` có guard `current_target.nil? || current_target.to_s.empty?` trước `Gem::Version.new(...)` và bật `PERMISSION_CAMERA=1` riêng cho target `permission_handler_apple` (giữ `$(inherited)`).
- **Đóng gói `.ipa` chuẩn cho sideload**: dùng `ditto` + `zip -qry` để bảo toàn symlink bên trong các `.framework` của `Payload/Runner.app`, kiểm tra `[ -s ... ]` khác rỗng và chỉ truyền `--dart-define=DRUGTIME_INVITE_LINK_HOST=...` khi khác rỗng (để không ghi đè `defaultValue` trong `AppConfig`).
- **Kiểm tra thủ công sau khi push (`T-M1`, `T-M2`)**: vì máy phát triển chạy Windows nên AC1 (chạy `workflow_dispatch` trên `macos-15`) và AC5 (ký tạm Free Apple ID và mở trên iPhone thật) sẽ xác nhận thực tế sau khi đẩy nhánh lên GitHub.

## 6. Phát sinh

- **Line ending CRLF khi sửa trên Windows**: sau khi chỉnh sửa `Debug.xcconfig`, `Release.xcconfig` và `project.pbxproj`, kiểm tra `git -C frontend diff` thấy 3 file bị đổi sang CRLF; đã chuẩn hóa lại về LF đúng nguyên bản (diff còn gọn đúng `+7/-3` dòng) và chạy lại unit test `implement-P6.log` xác nhận pass 10/10.
- **4 file `[NGOÀI]` có sẵn từ trước trong `scope.py --stage implement`** (`evidence/implement-scope.log`):
  - `Team1_DTU.zip`
  - `tests/__pycache__/test_smoke.cpython-314-pytest-9.1.1.pyc`
  - `tests/e2e/mobile_login/__pycache__/run_e2e.cpython-314.pyc`
  - `tests/e2e/mobile_login/__pycache__/test_run_e2e.cpython-314-pytest-9.1.1.pyc`
  Các file này đã tồn tại sẵn trong working tree từ trước (đã ghi nhận từ `01-requirement.md` mục 11 và `03-plan.md` mục 10), không do giai đoạn `implement` tạo hay sửa; trong submodule `frontend`, 8/8 file thay đổi đều khớp 100% bảng phạm vi của `03-plan.md`. (Nếu người dùng muốn `scope.py` trả exit code 0 tuyệt đối trước khi duyệt, có thể xóa thư mục `__pycache__` trong `tests/` và dời `Team1_DTU.zip` ra ngoài repo.)

## Bước tiếp theo

- Đang chờ: người duyệt xem lại `04-impl-notes.md` và diff trong `frontend`, xử lý/xác nhận 4 file có sẵn ngoài phạm vi (nếu muốn `scope.py` trả exit 0), rồi duyệt giai đoạn `implement`.
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261212-ios-unsigned-ipa-ci implement` trong terminal. (Chưa commit/push cho đến khi người dùng yêu cầu theo `wf-git`.)
- Cập nhật lần cuối: 2026-12-12 20:45, Antigravity
