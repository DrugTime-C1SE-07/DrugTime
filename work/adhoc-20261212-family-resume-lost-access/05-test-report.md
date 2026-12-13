---
task: adhoc-20261212-family-resume-lost-access
stage: test
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-13 00:44 +0700
content_hash: sha256:5844e79e7064d9a0
inputs:
  01-requirement.md: sha256:9d3d943bc9c63fc5
  03-plan.md: sha256:03850cc63af38701
  04-impl-notes.md: sha256:0cb2ae5677ba325c
---

# adhoc-20261212-family-resume-lost-access · Test tích hợp

## 1. Môi trường

- Lệnh chuẩn bị: không reset DB, không khởi động service (chỉ đổi client, `03` không có test tích hợp).
- Nhánh của vùng test tích hợp: không sửa.

## 2. Kết quả theo tiêu chí chấp nhận

Không AC nào ở mức `integration`. Kết quả widget/unit:

| AC | Test | Kết quả |
|---|---|---|
| AC1 | T1, T7 | pass |
| AC2 | `background offline logout clear all sources and discard delayed reads` | pass |
| AC3 | T3, T10 | pass |
| AC4 | T4 | pass |
| AC5 | T5 | pass |
| AC6 | T6 | pass |
| AC7 | T8, T9, T9b, T10, T11 (M1 từ review) | pass |

## 3. Kịch bản chất lượng đã phủ

| Kịch bản | Test | Kết quả |
|---|---|---|
| Truy cập chéo patient → 403 + dòng `denied` | TC-FAMRESUME-14 | **chưa chạy** (server không đổi) |
| Rút consent / hủy liên kết, request ngay sau đó → 403 | phía client: T3, T10 (giả lập danh sách rỗng); server: TC-FAMRESUME-14 | client pass; server **chưa chạy** |

## 4. Toàn bộ bộ test tích hợp

- Lệnh: **không chạy** bộ `backend/tests/integration`. Lệnh chuẩn cần `supabase db reset`, sẽ xóa dữ liệu DB local đang có; task không sửa backend. Cần người dùng đồng ý nếu muốn chạy.
- Thay vào đó chạy toàn bộ `flutter test` (mobile): 2352 pass, 2 skip, 3 fail (chạy sau khi sửa M1), khoảng 5 phút.
- 3 fail: `test/core/config/ios_unsigned_ipa_ci_test.dart`, do file cấu hình iOS checkout CRLF (`w/crlf`), task không sửa các file đó.
- Log: `evidence/test-mobile-full.log` (không có `test-integration.log`).
- `scope.py --stage test`: báo 10 file ngoài phạm vi: 8 file `frontend` của giai đoạn implement (đã duyệt, chưa commit), và `.gitignore`, `AGENTS.md` có từ trước. Giai đoạn test không sửa file nào trong số đó.

## 5. Bộ test case Excel

- Spec: `testcases.json` · File task: `testcases.xlsx` · File tổng: `docs/Team1_DTU/04_Quality_&_Testing/Test_Cases.xlsx`
- Log: `evidence/testcase-xlsx.log`

| Chức năng (mã) | Tổng | Pass | Fail | Pending |
|---|---|---|---|---|
| Giữ màn người thân khi quay lại app (FAMRESUME) | 15 | 12 | 0 | 3 |

- Test case `Pending` cần người chạy: TC-FAMRESUME-12, 13 (iPhone thật), 14 (backend thật).
- Bug đã ghi vào Bug Report: không.

## 5b. Lỗi sản phẩm tìm thấy

Không có.

## 6. Test không ổn định hoặc bị skip

2 skip có sẵn trong bộ test mobile, không do task này.

## 7. Phát sinh

- Nhánh `docs` local `main` có commit chưa push `ec1d67d`; không đụng. Nhánh task của `docs` tách từ `origin/main`.
- Nhánh `docs` `feat/adhoc-20261211-family-missed-popup` chưa merge cũng sửa `Test_Cases.xlsx`; hai PR sẽ xung đột file nhị phân, merge sau thì chạy lại `testcase_xlsx.py merge`.

## Bước tiếp theo

- Đang chờ: người duyệt.
- Việc cần làm: chạy TC-12–14 nếu được, rồi duyệt giai đoạn `test`.
- Cập nhật lần cuối: 2026-12-13, Claude Code
