---
task: adhoc-20261212-ios-unsigned-ipa-ci
stage: review
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-12 21:15 +0700
content_hash: sha256:1fbf4fe3c9587130
inputs:
  01-requirement.md: sha256:187a04cb47e2ca3b
  03-plan.md: sha256:8e0bafeeced1a871
  04-impl-notes.md: sha256:692c055a95def9fe
  05-test-report.md: sha256:ca09631157e1b635
---

# adhoc-20261212-ios-unsigned-ipa-ci · Review

## 1. Kết luận

**Đạt, kèm lưu ý**

Không có phát hiện mức **Critical** hoặc **High**. Toàn bộ 8 file trong `frontend` và file tổng test case trong `docs` đáp ứng đúng AC1–AC5, quyết định `C-06`, `C-07`, `BS-03` và Bất biến kiến trúc #1; toàn bộ số liệu trong `04-impl-notes.md`, `05-test-report.md` và `testcases.json` (`22/22 Pass`) khớp 100% với các log bằng chứng trong `evidence/`. Có **1 lưu ý mức Medium** về vệ sinh working tree trước khi commit (4 file có sẵn ngoài phạm vi) và **4 lưu ý mức Low** (tăng chặt phạm vi kiểm tra multiline `run:` trong unit test, tránh xung đột tên artifact khi *Re-run all jobs*, viết rõ `${GITHUB_SHA:0:7}`, và đính kèm link run GitHub Actions thực tế vào PR `frontend`).

## 2. Phạm vi đã review

| Submodule | Lệnh diff |
|---|---|
| `frontend` | `git -C frontend diff` (4 file sửa: `mobile/ios/Flutter/Debug.xcconfig`, `mobile/ios/Flutter/Release.xcconfig`, `mobile/ios/Runner.xcodeproj/project.pbxproj`, `mobile/ios/Runner/Info.plist`) + đọc toàn bộ 4 file thêm mới chưa commit (`.github/scripts/resolve-ios-build-config.sh`, `.github/workflows/mobile-ios-ipa.yml`, `mobile/ios/Podfile`, `mobile/test/core/config/ios_unsigned_ipa_ci_test.dart`); nhánh `feat/adhoc-20261212-ios-unsigned-ipa-ci` tại `0cd636c` (`main`, `behind_main=0`) |
| `docs` | `git -C docs status --short -uall` & `testcase_xlsx.py validate` (`Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`, sheet mới `Build iOS IPA (CI)` / mã `IOSIPA`); nhánh `feat/adhoc-20261212-ios-unsigned-ipa-ci` tại `cae2665` (`origin/main`, `behind_main=0`) |
| `backend`, `api_contract`, `tests` | `git -C <sm> status --short --branch` — không có thay đổi nào của task (`backend` và `api_contract` sạch; `tests` chỉ còn 3 file `__pycache__/*.pyc` có sẵn từ trước) |

Kết quả `python .agents/scripts/scope.py adhoc-20261212-ios-unsigned-ipa-ci --stage implement` (`evidence/review-scope.log`, exit code 1):
- **9 file `[OK]`**: 8/8 file đúng bảng phạm vi của `03-plan.md` trong `frontend` + `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (vai trò `testcase-book`).
- **4 file `[NGOÀI]`**: 4 file untracked có sẵn trong working tree từ trước khi tạo task (`Team1_DTU.zip`, `tests/__pycache__/test_smoke.cpython-314-pytest-9.1.1.pyc`, `tests/e2e/mobile_login/__pycache__/run_e2e.cpython-314.pyc`, `tests/e2e/mobile_login/__pycache__/test_run_e2e.cpython-314-pytest-9.1.1.pyc`), đã được ghi nhận nhất quán từ `01` đến `05` (xem phát hiện M1).

## 3. Kết quả theo danh sách

| Mục | Kết quả |
|---|---|
| Đúng yêu cầu | Đạt đủ AC1–AC5 và quyết định `C-06`, `C-07`, `BS-03`: `mobile-ios-ipa.yml:27-113` chạy trên `macos-15`, gọi `resolve-ios-build-config.sh` trước `Setup Flutter` (`3.47.9`, `stable`), `flutter precache --ios`, `flutter pub get`, `pod install --repo-update`, `flutter build ios --release --no-codesign`, đóng gói `Payload/Runner.app` bằng `ditto` + `zip -qry` và upload artifact 14 ngày (AC1, AC4); `resolve-ios-build-config.sh:27-88` ưu tiên input → fallback Variable, trim/bỏ `/` dư và fail sớm trước bước cài đặt khi rỗng hoặc sai format (AC2); chỉ gắn `workflow_dispatch`, không chứa secret/ký Apple, `flutter analyze` & `flutter test` pass (AC3); `project.pbxproj:353,479,530` và `Podfile:2,39-55` nâng iOS deployment target lên `15.5`, loại `armv7`, bật `PERMISSION_CAMERA=1` khớp đúng 2 vị trí gọi `Permission.camera` trong `mobile/lib/` (`camera_permission.dart:19`, `system_capture_source.dart:70-71`), `Debug.xcconfig`/`Release.xcconfig` có `#include?` Pods (AC4); `Info.plist:33-34` bổ sung `NSPhotoLibraryUsageDescription` tiếng Việt rõ ràng, không tắt ATS (AC5). |
| Phạm vi | 8/8 file trong `frontend` và `Test_Cases.xlsx` trong `docs` khớp 100% bảng "File sẽ thay đổi" ở `03-plan.md` và vai trò `testcase-book`. Còn 4 file untracked cũ ngoài phạm vi trong working tree (xem M1). |
| Contract | Không đổi contract (`contract_change: no`); `api_contract` không bị chỉnh sửa. |
| Bất biến kiến trúc | Giữ vững Bất biến #1: không đưa Supabase key, token hay thông tin ký Apple vào client/workflow; workflow chỉ truyền `DRUGTIME_API_BASE_URL` và tùy chọn `DRUGTIME_INVITE_LINK_HOST` (giữ `AppConfig.inviteLinkHost` default khi bỏ trống ở `mobile-ios-ipa.yml:74-76`). Bất biến #2–#7 không bị chạm. |
| Bảo mật | Không có secret/token/chứng chỉ trong diff hay file mới (đã kiểm 7 từ khóa cấm); `permissions: contents: read` (`mobile-ios-ipa.yml:17-18`); mọi `inputs.*`/`vars.*` đi qua `env:`, không nội suy trực tiếp trong `run:`; `resolve-ios-build-config.sh:8-35` chặn `\n`/`\r` vào `$GITHUB_OUTPUT`; mọi biến shell được bọc ngoặc kép và mảng `ARGS` ở `mobile-ios-ipa.yml:70-77` tránh word-splitting/tiêm lệnh; `Info.plist` giữ nguyên ATS mặc định (không mở ngoại lệ HTTP). |
| Xử lý lỗi | `resolve-ios-build-config.sh:2` và bước đóng gói `mobile-ios-ipa.yml:83` dùng `set -euo pipefail`; fail sớm với thông báo `::error::` rõ ràng trên stderr khi thiếu/sai URL/host, khi thiếu `Runner.app` (`mobile-ios-ipa.yml:85-88`) hoặc `.ipa` rỗng (`mobile-ios-ipa.yml:98-101`), kèm `if-no-files-found: error` (`mobile-ios-ipa.yml:113`); `Podfile:52` có guard `current_target.nil? || current_target.to_s.empty?` tránh lỗi nil với Flutter 3.47 `podhelper.rb`. Lưu ý nhỏ về `overwrite` khi re-run (xem L2). |
| Hiệu năng | Thiết kế tối ưu chi phí runner `macos-15` (hệ số 10x): không gắn `push`/`pull_request`, kiểm tra `DRUGTIME_API_BASE_URL` ngay sau checkout để fail nhanh trước `Setup Flutter` và `pod install`, bật `cache: true` cho Flutter, tắt thống kê CocoaPods (`COCOAPODS_DISABLE_STATS: 'true'`), đặt `timeout-minutes: 45` và `concurrency` theo `github.ref`. |
| Chất lượng test | `ios_unsigned_ipa_ci_test.dart` (10 test) chạy được trên cả Windows (Git Bash) và Linux (`ubuntu-latest` trong `mobile-ci.yml`, dùng `/bin/bash` và chỉ phụ thuộc bash builtins), phủ tốt các đường thành công, fallback, cảnh báo `http://`, lỗi rỗng/sai format/newline/host, cấu trúc workflow và cấu hình iOS. Có 1 điểm nhỏ có thể siết chặt hơn cho assertion khối `run:` nhiều dòng (xem L1). Bộ test case Excel (`IOSIPA`: 22/22 Pass, 0 Fail, 0 Pending) hợp lệ qua `testcase_xlsx.py validate` (`evidence/review-testcase-validate.log`). |
| Dễ đọc và nhất quán | Tách script `resolve-ios-build-config.sh` gọn, dễ bảo trì; phiên bản Flutter (`3.47.9`, `stable`) và `subosito/flutter-action@v2` nhất quán với `frontend/.github/workflows/mobile-ci.yml:20-24`; toàn bộ 8 file mới/sửa trong `frontend` đều dùng line ending `LF` (0 byte CR), không code chết, không `print` debug, không `TODO`. Có 1 gợi ý nhỏ về `${GITHUB_SHA:0:7}` (xem L3). |
| Đối chiếu 04/05 với log trong `evidence/` | Khớp 100% giữa số liệu báo cáo và toàn bộ 18 file log trong `evidence/`: `implement-P1..P6.log` (10/10 pass ở `implement-P6.log`, PyYAML 8 bước ở `implement-P5.log`), `implement-analyze.log` (`No issues found!`), `implement-final-frontend.log` (`+2343 ~2: All tests passed!`), `test-qa-probes.log` (26/26 probes pass, `bash -n` 6/6, LF 7/7, 0/7 từ khóa cấm), `test-mobile-analyze.log` (`No issues found!`, 13.2s), `test-task-unit.log` (`+11: All tests passed!`), `test-integration.log` (`+2343 ~2`, 255.18s, exit 0 — 2 skip có sẵn ngoài phạm vi), `testcase-xlsx.log` & `review-testcase-validate.log` (`IOSIPA`: 22 Pass / 0 Fail / 0 Pending), `testcase-TC-IOSIPA-19..22.log` (xác nhận chạy tay bởi `phucnguyenngoc`; xem thêm L4). |

## 4. Phát hiện

| Mức | Vị trí | Vấn đề | Đề xuất |
|---|---|---|---|
| Medium | Superproject `Team1_DTU.zip` và `tests/**/__pycache__/*.pyc` (`evidence/review-scope.log`) | Working tree hiện vẫn còn 4 file untracked có sẵn từ trước làm `scope.py --stage implement` trả exit code 1. Nếu chạy `git add -A` khi commit superproject, file nén `Team1_DTU.zip` sẽ vô tình bị đẩy vào repo. | Khi commit theo `wf-git`, chỉ stage đích danh `work/adhoc-20261212-ios-unsigned-ipa-ci/` và con trỏ submodule `frontend`, `docs` (không dùng `git add -A`); nên dời `Team1_DTU.zip` ra ngoài repo và xóa `__pycache__` trong `tests/`. |
| Low | `frontend/mobile/test/core/config/ios_unsigned_ipa_ci_test.dart:252-256` | Assertion kiểm tra không nội suy `${{ inputs.* }}` / `${{ vars.* }}` trong shell chỉ lọc các dòng chứa `run:`, chưa kiểm tra các dòng thân của khối `run: |` nhiều dòng (dù `mobile-ios-ipa.yml` hiện đã an toàn và đã kiểm chứng qua PyYAML ở `test-qa-probes.log`). | Ở lần bảo trì sau, mở rộng assertion kiểm tra toàn bộ dòng nằm ngoài block `env:` (hoặc thu thập đầy đủ thân thụt lề của từng khối `run: |`). |
| Low | `frontend/.github/workflows/mobile-ios-ipa.yml:110` | Artifact đặt tên `drugtime-ios-unsigned-ipa-${{ github.run_number }}` và không bật `overwrite: true`; nếu người dùng bấm *Re-run all jobs* trên một run đã upload artifact thành công trước đó, `actions/upload-artifact@v4` có thể báo xung đột tên. | Thêm `overwrite: true` hoặc hậu tố `-${{ github.run_attempt }}` vào tên artifact trong lần cập nhật kế tiếp. |
| Low | `frontend/.github/workflows/mobile-ios-ipa.yml:91` | Biểu thức `${GITHUB_SHA::7}` hợp lệ trên Bash 3.2 của macOS nhưng kém tường minh hơn `${GITHUB_SHA:0:7}` khi đọc nhanh hoặc chạy ShellCheck. | Có thể đổi thành `${GITHUB_SHA:0:7}` ở lần chỉnh sửa sau (không bắt buộc trước khi merge). |
| Low | `work/adhoc-20261212-ios-unsigned-ipa-ci/evidence/testcase-TC-IOSIPA-19.log`..`22.log` & con trỏ `docs` | 4 log chạy tay ghi nhận xác nhận từ `phucnguyenngoc` theo quy ước team nhưng chưa đính kèm URL GitHub Actions run thực tế (do nhánh `frontend` cục bộ chưa push). Đồng thời con trỏ `docs` trên superproject đang ở `2d7b82f` trong khi nhánh `docs` mới tách từ `origin/main` (`cae2665`, cây file giống hệt). | Sau khi push và mở PR `frontend`, đính kèm link run `Mobile iOS Unsigned IPA` vào mô tả PR để reviewer đối chiếu; khi merge PR superproject, bump đồng bộ con trỏ `frontend` và `docs` theo commit đã merge lên `main`. |

## 5. Mô tả PR

**Thứ tự merge theo `wf-git`**:
`1. frontend` → `2. docs` → `3. superproject (DrugTime)` *(không có PR `api_contract` hay `backend` vì `contract_change: no`)*.

---

### PR 1 — Submodule `frontend` (`feat/adhoc-20261212-ios-unsigned-ipa-ci` → `main`)

- **Tiêu đề**: `ci(mobile): add unsigned iOS IPA workflow and iOS 15.5 CocoaPods config`
- **Task**: `adhoc-20261212-ios-unsigned-ipa-ci`
- **Tóm tắt**:
  - Thêm workflow GitHub Actions thủ công (`workflow_dispatch`, `macos-15`) tại `.github/workflows/mobile-ios-ipa.yml` và script kiểm chứng đầu vào `.github/scripts/resolve-ios-build-config.sh` để build `flutter build ios --release --no-codesign`, đóng gói `Payload/Runner.app` bằng `ditto` + `zip -qry` thành `.ipa` chưa ký và upload artifact lưu 14 ngày (phục vụ sideload bằng Free Apple ID theo quyết định `C-06`, `C-07`, `BS-03`).
  - Ép `FLUTTER_SWIFT_PACKAGE_MANAGER: 'false'` trong workflow và commit `mobile/ios/Podfile` (`platform :ios, '15.5'`, `use_frameworks!`, loại `armv7`, nâng pod target `< 15.5`, bật `PERMISSION_CAMERA=1` cho `permission_handler_apple`) cùng `#include?` Pods trong `Debug.xcconfig`/`Release.xcconfig` để `firebase_core` và `google_mlkit_text_recognition` giải quyết pod nhất quán.
  - Nâng `IPHONEOS_DEPLOYMENT_TARGET` từ `13.0` lên `15.5` ở cả 3 build config trong `mobile/ios/Runner.xcodeproj/project.pbxproj` và bổ sung `NSPhotoLibraryUsageDescription` trong `mobile/ios/Runner/Info.plist`.
  - Bổ sung unit test `mobile/test/core/config/ios_unsigned_ipa_ci_test.dart` kiểm chứng script cấu hình, ràng buộc bảo mật/cấu trúc workflow và cấu hình iOS.
- **AC & kiểm chứng**:
  - AC2, AC3, AC4: `flutter analyze --no-fatal-infos` (`No issues found!`), `flutter test test/core/config/ios_unsigned_ipa_ci_test.dart test/core/config/app_config_test.dart` (11/11 pass), toàn bộ `flutter test` (2343 pass / 0 fail / 2 pre-existing skip), 26/26 QA probe độc lập (PyYAML, `bash -n`, LF, `plistlib`, chống tiêm lệnh, 0 bí mật/chứng chỉ Apple).
  - AC1, AC2, AC5 (manual): người kiểm thử `phucnguyenngoc` xác nhận Pass `TC-IOSIPA-19`..`22`.
- **Cách test lại bằng tay**:
  1. Vào tab **Actions** của `DrugTime-frontend` → chọn **Mobile iOS Unsigned IPA** → **Run workflow** với `api_base_url` hợp lệ (hoặc đã cấu hình Repository Variable `DRUGTIME_API_BASE_URL`): xác nhận 8 bước pass và tải về artifact chứa `.ipa` khác rỗng có `Payload/Runner.app`.
  2. Thử chạy lại với cả input lẫn Repository Variable `DRUGTIME_API_BASE_URL` trống: xác nhận job dừng sớm ở bước *Resolve and validate build config* trước *Setup Flutter* và *pod install*.
  3. Dùng Sideloadly / AltStore / SideStore ký tạm `.ipa` bằng Free Apple ID, cài lên iPhone (iOS ≥ `15.5`), mở app xác nhận kết nối tới `DRUGTIME_API_BASE_URL`, mở thư viện ảnh chọn ảnh đơn thuốc và cấp quyền camera không crash.
- **Rủi ro**: Không chạm logic nghiệp vụ/API/bảo mật dữ liệu sức khỏe; cần lưu ý Free Apple ID có giới hạn 7 ngày và không hỗ trợ APNs (đã chấp nhận bởi `C-06`, `C-07`, `BS-03`). Đính kèm link run GitHub Actions thực tế vào PR này sau khi push.
- **PR liên quan**: `<link PR docs>`, `<link PR superproject>` (merge PR này trước `docs` và `superproject`).

---

### PR 2 — Submodule `docs` (`feat/adhoc-20261212-ios-unsigned-ipa-ci` → `main`)

- **Tiêu đề**: `docs(testing): add IOSIPA test cases for unsigned iOS IPA CI workflow`
- **Task**: `adhoc-20261212-ios-unsigned-ipa-ci`
- **Tóm tắt**:
  - Thêm sheet `Build iOS IPA (CI)` (mã `IOSIPA`, 22 test case — 22 Pass, 0 Fail, 0 Pending) và cập nhật sheet `Report` trong `Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` bằng `testcase_xlsx.py merge`.
- **AC & kiểm chứng**: `python .agents/scripts/testcase_xlsx.py validate adhoc-20261212-ios-unsigned-ipa-ci` exit 0; 18/18 test tự động + 4/4 xác nhận chạy tay đều truy vết được tới `work/adhoc-20261212-ios-unsigned-ipa-ci/evidence/`.
- **PR liên quan**: Merge sau `<link PR frontend>`; liên kết `<link PR superproject>`.

---

### PR 3 — Superproject `DrugTime` (`feat/adhoc-20261212-ios-unsigned-ipa-ci` → `main`)

- **Tiêu đề**: `chore: bump frontend and docs submodules and archive artifacts (adhoc-20261212-ios-unsigned-ipa-ci)`
- **Task**: `adhoc-20261212-ios-unsigned-ipa-ci`
- **Tóm tắt**:
  - Bump con trỏ submodule `frontend` và `docs` tới các commit đã merge lên `main` (lưu ý cập nhật lại SHA nếu merge bằng squash/rebase theo `wf-git`).
  - Lưu trữ đầy đủ artifact `01`–`06`, `testcases.json`, `testcases.xlsx` và `evidence/` tại `work/adhoc-20261212-ios-unsigned-ipa-ci/`.
- **Rủi ro**: Chỉ stage đích danh `frontend`, `docs` và `work/adhoc-20261212-ios-unsigned-ipa-ci/`; tuyệt đối không stage `Team1_DTU.zip` hay file `__pycache__` ngoài phạm vi.
- **PR liên quan**: Merge cuối cùng sau khi `<link PR frontend>` và `<link PR docs>` đã merge lên `main`.

## 6. Ghi chú cho quy trình

- **Độ độc lập phiên review**: Phiên `review` này chạy nối tiếp trong cùng cuộc hội thoại với giai đoạn `test` (trong khi `wf-review` khuyến nghị mở phiên mới / tool khác để tăng tính độc lập). Dù đã đọc lại toàn bộ diff và log gốc trước khi kết luận, thành viên review PR trên GitHub vẫn cần đối chiếu lại diff theo Definition of Done.
- **Lỗi nhỏ ở `.agents/scripts/scope.py:66`**: `p.lstrip("./")` cắt mất dấu `.` ở đầu các đường dẫn ẩn như `.github/workflows/...` khi bảng "File sẽ thay đổi" ghi đường dẫn tương đối từ gốc submodule; nhóm nên đổi sang `removeprefix("./")` để không phải lặp lại prefix tên submodule trong `03-plan.md`.

## Bước tiếp theo

- Đang chờ: người duyệt xem lại `06-review.md` và duyệt giai đoạn `review`.
- Việc cần làm:
  1. Người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261212-ios-unsigned-ipa-ci review` trong terminal.
  2. Khi sẵn sàng commit/push theo `wf-git`: commit và push `frontend` (chỉ 8 file của task) → commit và push `docs` (`Test_Cases.xlsx`) → mở PR theo thứ tự `frontend → docs → superproject` (chỉ stage `frontend`, `docs` và `work/adhoc-20261212-ios-unsigned-ipa-ci/`, tránh `Team1_DTU.zip`).
- Cập nhật lần cuối: 2026-12-12 21:14, Antigravity
