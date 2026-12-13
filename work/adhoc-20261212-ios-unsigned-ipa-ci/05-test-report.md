---
task: adhoc-20261212-ios-unsigned-ipa-ci
stage: test
status: approved
approved_by: phucnguyenngoc
approved_at: 2026-12-12 21:11 +0700
content_hash: sha256:ca09631157e1b635
inputs:
  01-requirement.md: sha256:187a04cb47e2ca3b
  03-plan.md: sha256:8e0bafeeced1a871
  04-impl-notes.md: sha256:692c055a95def9fe
---

# adhoc-20261212-ios-unsigned-ipa-ci · Test tích hợp

## 1. Môi trường

- Lệnh chuẩn bị (reset DB, khởi động service): không reset DB, không khởi động service backend/Supabase/Redis. Task chỉ bổ sung workflow GitHub Actions build `.ipa` chưa ký và cấu hình iOS trong submodule `frontend` (`01-requirement.md` §5–§6, `contract_change: no`), không chạm API, DB hay Worker; `01-requirement.md` không có AC mức `integration` (`03-plan.md` §5).
- Môi trường chạy kiểm chứng trong phiên này: Windows + Git Bash (`GNU bash, version 5.3.15(2)-release`), Python (PyYAML, `plistlib`, `openpyxl 3.1.5`), Flutter SDK (`flutter analyze`, `flutter test`). Các kịch bản thủ công trên GitHub Actions (`macos-15`, `T-M1`) và iPhone thật (`T-M2`) do người kiểm thử (`phucnguyenngoc`) thực hiện và xác nhận **Pass** ngày 2026-12-12 (`evidence/testcase-TC-IOSIPA-19.log`..`22.log`).
- Nhánh của các submodule liên quan:
  - `.` (superproject): `feat/adhoc-20261212-ios-unsigned-ipa-ci`
  - `frontend`: `feat/adhoc-20261212-ios-unsigned-ipa-ci` (8 file đã duyệt ở `implement`, không sửa thêm trong giai đoạn `test`)
  - `docs`: `feat/adhoc-20261212-ios-unsigned-ipa-ci` (tạo mới từ `main` fast-forward tới `origin/main` `cae2665` để gộp sheet mới vào `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` theo `wf-git` và `wf-testcase`)
  - Không sửa file nào trong vùng `integration-test` (`tests`, `backend/tests/integration`, `backend/tests/interaction_scenarios`).

## 2. Kết quả theo tiêu chí chấp nhận

| AC | Test | Kết quả |
|---|---|---|
| AC1 | Kiểm chứng tĩnh cấu trúc workflow (`T-U4`, `evidence/test-task-unit.log`, `evidence/test-qa-probes.log`: `runs-on: macos-15`, `flutter precache --ios`, `flutter pub get`, `pod install --repo-update`, `flutter build ios --release --no-codesign`, đóng gói `ditto` + `zip -qry` `Payload/Runner.app`, kiểm tra `[ ! -s ... ]`, `upload-artifact@v4`, `bash -n` 5/5 bước `run:`) + kiểm thử chạy tay trên runner `macos-15` (`TC-IOSIPA-19`, `evidence/testcase-TC-IOSIPA-19.log`) | **pass** *(tự động + `phucnguyenngoc` xác nhận chạy tay)* |
| AC2 | `ios_unsigned_ipa_ci_test.dart` (`T-U1`, `T-U2`, `T-U2b`, `T-U3`, `T-U4`) + 26 QA probe độc lập (`evidence/test-qa-probes.log`: ưu tiên input, fallback Variable, trim/cắt `/` dư, cảnh báo ATS `http://`, fail sớm khi rỗng/khoảng trắng/sai scheme/thiếu host/khoảng trắng giữa URL/xuống dòng `\n`/`\r`/sai `invite_link_host`, chống tiêm lệnh shell `$(...)`, bước validate đứng trước `Setup Flutter` và `pod install`) + xác nhận chạy tay trên runner thật (`TC-IOSIPA-20`, `evidence/testcase-TC-IOSIPA-20.log`) | **pass** *(26/26 probe, 7/7 test script + `phucnguyenngoc` xác nhận chạy tay)* |
| AC3 | PyYAML `yaml.safe_load` + `bash -n` trên script và 5/5 bước `run:` + kiểm tra LF (0 byte CR trên 7/7 file) + quét 7 từ khóa bí mật/ký Apple trên `git -C frontend diff` và file mới (`evidence/test-qa-probes.log`) + `T-U4` + `flutter analyze --no-fatal-infos` (`No issues found!`, `evidence/test-mobile-analyze.log`) + `flutter test` (`2343 pass / 0 fail / 2 skip`, `evidence/test-integration.log`) | **pass** |
| AC4 | `ios_unsigned_ipa_ci_test.dart` (`T-U4`, `T-U5`) + kiểm tra `project.pbxproj`, `Podfile`, `Debug.xcconfig`, `Release.xcconfig`, `Info.plist` (`evidence/test-task-unit.log`, `evidence/test-qa-probes.log`): `--release --no-codesign`, không có `.p12`/`mobileprovision`/`GoogleService-Info`/`DEVELOPMENT_TEAM`, `IPHONEOS_DEPLOYMENT_TARGET = 15.5` (3/3 build config, không còn `13.0`), `Podfile` `platform :ios, '15.5'` + loại `armv7` + `PERMISSION_CAMERA=1` — nhất quán quyết định `C-06`, `C-07`, `BS-03` | **pass** |
| AC5 | Kiểm tra `Info.plist` qua `plistlib` & `T-U5` (`NSPhotoLibraryUsageDescription` tiếng Việt khác rỗng, giữ nguyên `NSCameraUsageDescription`/`NSFaceIDUsageDescription`, không tắt ATS) + `app_config_test.dart` (`previewFor(debug: false, requested: true) == false`) + cài đặt sideload và mở app/thư viện ảnh/camera trên iPhone thật (`TC-IOSIPA-21`, `TC-IOSIPA-22`, `evidence/testcase-TC-IOSIPA-21.log`, `evidence/testcase-TC-IOSIPA-22.log`) | **pass** *(tự động + `phucnguyenngoc` xác nhận chạy tay)* |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Kịch bản QA.01–QA.11 trong `AGENTS.md` (truy cập chéo patient, rút quyền, idempotency, worker đua, tương tác thuốc) | Không áp dụng | Task không chạm bất kỳ vùng rủi ro nào trong `AGENTS.md` (`01-requirement.md` §7: không đổi endpoint dữ liệu sức khỏe, phân quyền, ghi liều, tương tác thuốc, schema, ranh giới module hay lưu trữ bí mật). |
| Bất biến #1 (Không đưa Supabase key / bí mật hay chứng chỉ ký Apple vào client/workflow) & chống tiêm lệnh CI | `T-U3`, `T-U4` (`evidence/test-task-unit.log`) + QA probes `P19`–`P26` & `[SECURITY]` (`evidence/test-qa-probes.log`): `permissions: contents: read`, mọi input/var đi qua `env:`, chặn `\n`/`\r` vào `$GITHUB_OUTPUT`, không thực thi `$(...)`, 0/7 từ khóa cấm (`SUPABASE_`, `service_role`, `anon_key`, `.p12`, `mobileprovision`, `GoogleService-Info`, `DEVELOPMENT_TEAM`) | **pass** |
| Chống chạy tốn phút macOS ngoài ý muốn & chặn xuất artifact `.ipa` hỏng/rỗng | `T-U4` & `[YAML]` (`evidence/test-task-unit.log`, `evidence/test-qa-probes.log`): chỉ gắn `workflow_dispatch` (không có `push`/`pull_request`), `timeout-minutes: 45`, fail sớm trước `Setup Flutter`/`pod install`, kiểm tra `Runner.app` và `[ ! -s ... ]`, `if-no-files-found: error` | **pass** |

## 4. Toàn bộ bộ test tích hợp

- **Bộ test tích hợp backend (`backend/tests/integration`, `tests`)**: **không chạy**. Lý do: task chỉ sửa submodule `frontend`, không thay đổi dòng code hay schema nào ở `backend`, `api_contract` hay `tests`, và không có AC mức `integration`.
- **Kiểm chứng độc lập QA (YAML, `bash -n`, LF, `plistlib`, 26 probe đầu vào/bảo mật, quét secret)**:
  - Lệnh: chạy script Python kiểm chứng qua `python -X utf8 - 2>&1 | Tee-Object work/adhoc-20261212-ios-unsigned-ipa-ci/evidence/test-qa-probes.log`
  - Kết quả: **26/26 probes pass**, 7/7 file LF (0 byte CR), `bash -n` 6/6 pass (script + 5 bước `run:`), `yaml.safe_load` pass, `plistlib.load` pass, 0/7 từ khóa cấm (`ruby` chưa cài trên Windows nên bỏ qua `ruby -c` cho `Podfile`).
  - Log: `evidence/test-qa-probes.log`
- **Phân tích tĩnh & Unit test của task (`frontend/mobile`)**:
  - Lệnh: `Push-Location frontend/mobile; flutter analyze --no-fatal-infos; flutter test --no-pub test/core/config/ios_unsigned_ipa_ci_test.dart test/core/config/app_config_test.dart --reporter expanded; Pop-Location`
  - Kết quả: `flutter analyze`: **No issues found! (13.2s)**; unit test task + `AppConfig`: **11 pass / 0 fail / 0 skip (2s)**.
  - Log: `evidence/test-mobile-analyze.log`, `evidence/test-task-unit.log`
- **Toàn bộ bộ test hồi quy Mobile (`frontend/mobile`)**:
  - Lệnh: `Push-Location frontend/mobile; flutter test --no-pub --reporter failures-only; Pop-Location`
  - Kết quả: **2343 pass / 0 fail / 2 skip / 255.18s** (exit code 0).
  - Log: `evidence/test-integration.log`
- **`scope.py --stage test`**: Exit code 1 — báo `[OK]` cho `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (file duy nhất giai đoạn `test` sửa ngoài `work/`) cùng 3 file `tests/**/__pycache__/*.pyc` có sẵn; báo 9 file `[NGOÀI]` gồm 8 file đã duyệt ở giai đoạn `implement` trong `frontend` (chưa commit/merge vào `origin/main`) và 1 file có sẵn trước task (`Team1_DTU.zip`). Chi tiết ở mục 7. Log: `evidence/test-scope.log`.

## 5. Bộ test case Excel

- Spec: `work/adhoc-20261212-ios-unsigned-ipa-ci/testcases.json` · File task: `work/adhoc-20261212-ios-unsigned-ipa-ci/testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx` (sheet mới `Build iOS IPA (CI)`, mã `IOSIPA`, trên nhánh `docs` `feat/adhoc-20261212-ios-unsigned-ipa-ci`, chưa commit)
- Log: `evidence/testcase-xlsx.log` (`validate`, `build`, `merge` đều exit 0, không có cảnh báo ghi đè)

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Build iOS IPA chưa ký trên CI (`IOSIPA`) | 22 | 22 | 0 | 0 |

Kỹ thuật đã áp dụng: phân lớp tương đương EP (13 lớp: 1–5 hợp lệ, 6–13 không hợp lệ cho `DRUGTIME_API_BASE_URL`, `DRUGTIME_INVITE_LINK_HOST`, `IPHONEOS_DEPLOYMENT_TARGET`), giá trị biên BVA (độ dài host `0`/`1`, số dấu `/` cuối, target iOS `< 15.5` / `15.5` / `>= 15.5`), 2 bảng quyết định (`DT1` 5 rule cho `DRUGTIME_API_BASE_URL`, `DT2` 4 rule cho `DRUGTIME_INVITE_LINK_HOST`), đoán lỗi và bảo mật (CRLF, tiêm `\n`/`\r` vào `$GITHUB_OUTPUT`, shell metacharacter `$(...)`, không rò rỉ bí mật/ký Apple, không trigger tự động `push`/`pull_request`).

- Test case `Pending` cần người chạy: Không có (4 test case chạy tay `TC-IOSIPA-19`, `TC-IOSIPA-20`, `TC-IOSIPA-21`, `TC-IOSIPA-22` đã được người kiểm thử `phucnguyenngoc` xác nhận **Pass**; log `evidence/testcase-TC-IOSIPA-19.log`, `evidence/testcase-TC-IOSIPA-20.log`, `evidence/testcase-TC-IOSIPA-21.log`, `evidence/testcase-TC-IOSIPA-22.log`).
- Bug đã ghi vào Bug Report: Không có (0 `Fail` trên sheet `IOSIPA`).

## 5b. Lỗi sản phẩm tìm thấy

Không có.

## 6. Test không ổn định hoặc bị skip

- **Skipped trong bộ `flutter test` (2 test, có sẵn ngoài phạm vi task)**:
  - `frontend/mobile/test/features/adherence_history/adherence_history_live_repository_test.dart` (`Skip: Requires local API/DB fixture; run in stage test.`, chỉ chạy khi truyền `DRUGTIME_LIVE_ADHERENCE_TEST`).
  - `frontend/mobile/test/features/medication_capture/ocr_web_id_test.dart` (`skip: !kIsWeb`, chỉ chạy trên nền tảng Web).
  - Không có test nào của task bị skip hay nới lỏng.
- **Kiểm tra `ruby -c` trên `mobile/ios/Podfile`**: không chạy được trên máy dev Windows vì chưa cài `ruby`; nội dung `Podfile` đã được kiểm chứng tĩnh qua `T-U5` và `test-qa-probes.log`, và đã được người kiểm thử xác nhận **Pass** ở `TC-IOSIPA-19` (`evidence/testcase-TC-IOSIPA-19.log`).
- **Không ổn định**: Không ghi nhận test bất ổn trong phiên này (`ios_unsigned_ipa_ci_test.dart` chạy pass cả ở lần chạy mục tiêu `test-task-unit.log` lẫn trong lần chạy toàn bộ `test-integration.log`).

## 7. Phát sinh

1. **`scope.py --stage test` báo 9 file `[NGOÀI]`** (`evidence/test-scope.log`):
   - **8 file thuộc phạm vi đã duyệt của giai đoạn `implement` trong `frontend`** (chưa commit/merge vào `origin/main` nên `scope.py --stage test` báo ngoài vùng `integration-test`/`testcase-book`): `.github/scripts/resolve-ios-build-config.sh`, `.github/workflows/mobile-ios-ipa.yml`, `mobile/ios/Podfile`, `mobile/ios/Flutter/Debug.xcconfig`, `mobile/ios/Flutter/Release.xcconfig`, `mobile/ios/Runner.xcodeproj/project.pbxproj`, `mobile/ios/Runner/Info.plist`, `mobile/test/core/config/ios_unsigned_ipa_ci_test.dart`. Giai đoạn `test` không chỉnh sửa thêm bất kỳ file nào trong `frontend`.
   - **1 file untracked có sẵn từ trước khi bắt đầu task** (đã ghi nhận từ `01`–`04`): `Team1_DTU.zip` (cùng 3 file `tests/**/__pycache__/*.pyc` có sẵn mà `scope.py --stage test` xếp vào nhóm `tests`). Giai đoạn `test` không động tới các file này.
2. **Con trỏ submodule `docs` so với `origin/main` (ghi nhận theo `wf-git`)**: Trước khi sửa `Test_Cases.xlsx`, submodule `docs` đứng ở nhánh `fix/3.23-adherence-early-confirmation` (`2d7b82f`, trùng con trỏ hiện tại trong superproject), trong khi `origin/main` của `docs` đã có thêm commit merge PR #84 (`cae2665`, cây file giống hệt `2d7b82f`, `git -C docs diff 2d7b82f origin/main --stat` rỗng). Đã fast-forward `docs` nhánh `main` lên `cae2665` và tạo nhánh mới `feat/adhoc-20261212-ios-unsigned-ipa-ci` trước khi gộp `Test_Cases.xlsx`.

## Bước tiếp theo

- Đang chờ: người duyệt xem lại `05-test-report.md` và bộ test case Excel (`work/adhoc-20261212-ios-unsigned-ipa-ci/testcases.xlsx` và `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`, đã đạt **22/22 Pass**).
- Việc cần làm: người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261212-ios-unsigned-ipa-ci test` trong terminal, sau đó tiếp tục sang giai đoạn `review` (`wf-review`). (Chưa commit/push `frontend`, `docs` hay `work/` cho tới khi người dùng yêu cầu theo `wf-git`.)
- Cập nhật lần cuối: 2026-12-12 21:10, Antigravity
