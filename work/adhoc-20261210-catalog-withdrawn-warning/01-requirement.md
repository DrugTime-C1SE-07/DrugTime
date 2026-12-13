---
task: adhoc-20261210-catalog-withdrawn-warning
title: Cảnh báo khi thuốc đang dùng bị gỡ khỏi danh mục quốc gia
type: feature
stage: requirement
size: L
contract_change: yes
affected: [backend, api_contract, frontend, tests]
status: approved
approved_by: Ngọc Việt
approved_at: 2026-12-10 14:08 +0700
content_hash: sha256:f760fbb8014c688c
---

# adhoc-20261210-catalog-withdrawn-warning · Cảnh báo khi thuốc đang dùng bị gỡ khỏi danh mục quốc gia

## 1. Mục tiêu

Khi đồng bộ với Ngân hàng dữ liệu thuốc quốc gia (DAV) làm một thuốc bị gỡ khỏi danh mục (rút số đăng ký hoặc không còn trong nguồn) mà người bệnh vẫn đang dùng, người bệnh và người thân được biết ngay, bằng push một lần và banner cố định trên thuốc. Lịch uống và nhắc thuốc vẫn giữ nguyên cho tới khi người bệnh tự ngừng thuốc (QD-36: không tự dừng lịch điều trị đang có). Admin thấy được thuốc nào bị gỡ, bao nhiêu người bệnh đang dùng, và được chặn trước các lần đồng bộ gỡ hàng loạt bất thường.

## 2. Phạm vi

### Trong phạm vi

- Lưu riêng trạng thái danh mục của thuốc theo lý do bị gỡ: `rut_so_dang_ky` (cờ `isDaRutSoDangKy` từ DAV), `khong_con_trong_nguon` (thiếu trong lần đồng bộ hợp lệ), `admin_go` (admin xóa tay). Hiện cả ba đang gộp chung vào `medications.deleted_at`.
- Sửa hành vi upsert khi đồng bộ để thời điểm bị gỡ ổn định: không bị đặt lại `now()` mỗi lần đồng bộ, và thuốc admin đã gỡ không bị lần đồng bộ sau tự khôi phục (xem mục 10).
- Response `UserMedication` (danh sách, chi tiết, danh sách thuốc của người bệnh mà người thân xem) có thêm trạng thái danh mục của thuốc.
- Push một lần cho người bệnh và người thân hợp lệ khi thuốc đang dùng chuyển sang trạng thái bị gỡ do đồng bộ. Thêm loại thông báo mới, ghi vào hộp thư thông báo.
- Mobile: banner cố định trên thẻ thuốc và màn chi tiết, cho cả người bệnh lẫn người thân, nội dung theo lý do. Banner mất khi thuốc ở trạng thái `stopped`.
- Chặn gỡ hàng loạt: lần đồng bộ gỡ quá ngưỡng thì chưa gỡ gì, chờ admin duyệt.
- Admin Web: danh sách thuốc bị gỡ (lý do, thời điểm, số người bệnh đang dùng), khôi phục thuốc, duyệt hoặc từ chối lần đồng bộ đang chờ.

### Ngoài phạm vi

- Tự động dừng lịch hoặc nhắc thuốc (trái QD-36).
- Phân loại "thu hồi vì lý do an toàn" (chất lượng, độc tính): DAV chỉ có cờ boolean `isDaRutSoDangKy`, không có lý do. Cần nguồn công văn thu hồi riêng, để task sau.
- Đếm viên còn lại để tự kết thúc liệu trình: `stock_quantity` chỉ do người dùng nhập, không được trừ khi xác nhận liều (xem Q4).
- Gợi ý thuốc thay thế.
- Thay đổi engine kiểm tra tương tác: engine vẫn đọc thuốc đã gỡ qua `include_deleted=True` như hiện nay.
- Local notification phía mobile: nhắc vẫn chạy như cũ, task này không đổi.

## 3. Bối cảnh & nguồn đã đọc

| Nguồn (đường dẫn) | Điều rút ra |
|---|---|
| `backend/src/drugtime/modules/catalog/parsers/dav_drugbank.py:34` | DAV có cờ `isDaRutSoDangKy`, được map thành `withdrawn: bool`. Không có lý do hay ngày rút. |
| `backend/src/drugtime/modules/catalog/repository.py:15-28` | Upsert ghi `deleted_at = CASE WHEN withdrawn THEN now() ELSE NULL END` và `ON CONFLICT ... deleted_at=EXCLUDED.deleted_at`. Thuốc đã rút bị đặt lại `now()` mỗi lần đồng bộ; thuốc admin đã xóa sẽ được khôi phục nếu nguồn còn liệt kê. |
| `backend/src/drugtime/modules/catalog/repository.py:126` (`soft_delete_missing`) | Thuốc vắng mặt trong nguồn bị xóa mềm, chỉ chạy khi lần đồng bộ không có dòng lỗi (`report.total == 0`, `service.py:55`). Không có ngưỡng chặn. |
| `backend/src/drugtime/modules/catalog/adapters/inbound/http.py:236`, `adapters/outbound/sql_catalog.py:300` | Admin xóa thuốc = xóa mềm `deleted_at`. Chưa có endpoint khôi phục. |
| `backend/src/drugtime/modules/medication/application/get_medication.py:14`, `list_patient_schedules.py:40`, `medication/api.py:74` | Thuốc người bệnh đang dùng vẫn hiển thị và có tên trong cảnh báo nhờ `include_deleted=True`. |
| `backend/src/drugtime/modules/medication/api.py:135-147` (`reminder_context`) | Cờ `deleted` của nhắc thuốc chỉ xét `user_medications.deleted_at` và `ended_at`, không xét danh mục, nên nhắc vẫn gửi. |
| `backend/src/drugtime/modules/medication/application/create_medication.py:37` | Thêm mới thuốc đã gỡ trả `CATALOG_NOT_FOUND`; gửi lại cùng `client_uuid` vẫn replay thuốc cũ. |
| `backend/src/drugtime/modules/medication/adapters/inbound/schemas.py:233` | `UserMedication` chưa có trạng thái danh mục; có `stock_quantity` do người dùng nhập. |
| `backend/src/drugtime/modules/adherence/application/scan_missed_doses.py:129` | Mẫu sẵn có để gửi cảnh báo cho người thân: `access.caregivers_of` rồi tạo notification và push. |
| `backend/supabase/migrations/20260927082912_rebuild_schema_v11.sql:31` | Enum `notification_type` chỉ có `nhac_uong_thuoc` và `canh_bao_bo_lo_lieu_nguoi_than`; loại mới cần migration. |
| `frontend/admin/components/medications/MedicationTable.tsx:45-53` | Admin đã có nút "Xóa thuốc khỏi danh mục", chưa có xem thuốc đã gỡ hay khôi phục. |
| `frontend/mobile/lib/features/medication/presentation/widgets/medication_card.dart`, `medication_notices.dart` | Chỗ gắn banner trên mobile. |
| `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md` | Quyết định nghiệp vụ, xem mục 3a. |

### 3a. Quyết định nghiệp vụ áp dụng

Nguồn: `docs/Team1_DTU/02_Requirements/drugtime_quyet_dinh_theo_chuc_nang.md`, baseline `QD-2026-10-03-v1`.

| Mã | Mục nguồn | Quy tắc | TT | AC |
|---|---|---|---|---|
| QD-36 | §2 Danh mục thuốc, dòng 1 | Thuốc mất hoặc đổi ở nguồn thì đánh dấu ngừng chọn mới; không xóa dây chuyền, không tự dừng lịch điều trị đang có. | ✅ | AC1, AC2, AC3 |
| QD-36 | §2 Danh mục thuốc, dòng 2 | Đồng bộ cách ly dòng lỗi, có báo cáo đối soát. | ✅ | AC9, AC10 (ngưỡng gỡ hàng loạt ghi vào báo cáo của lần đồng bộ) |
| QD-39 | §3 Nhập thuốc, dòng 2 | Chỉ tạo lịch cho thuốc có trong danh mục. | ✅ | AC3 |
| QD-28 | §8 Người thân | Chia sẻ cần đồng thời liên kết hoạt động, bật chia sẻ, đồng ý `family_sharing`; kiểm ở mỗi tác vụ gửi. | ✅ | AC6, AC7 |
| QD-29 | §8 Người thân | Kiểm quyền tại CSDL trước khi gửi thông báo; thông báo chỉ chứa nội dung chung. | ✅ | AC7, AC8 |
| QD-26 | §5 Thông báo | Màn hình khóa chỉ hiện nội dung chung; hộp thư tự xóa nội dung sau 30 ngày. | ✅ | AC8 |
| QD-27 | §8 Người thân | Người thân chỉ xem, không sửa hay ngừng thuốc hộ. | ✅ | AC12 |

Chưa có quyết định nào về việc báo cho người dùng khi thuốc bị gỡ, ngưỡng gỡ hàng loạt, hay khôi phục thuốc. Các điểm này được đưa vào mục 8 dưới dạng câu hỏi, không tự chốt.

## 4. Submodule bị ảnh hưởng

| Submodule | Ảnh hưởng? | Lý do |
|---|---|---|
| `backend` | Có | Migration (trạng thái danh mục, loại thông báo, trạng thái chờ duyệt của lần đồng bộ), sửa đồng bộ, response, push, endpoint admin. |
| `api_contract` | Có | Field mới trên `UserMedication`, endpoint admin mới, trạng thái mới của lần đồng bộ, loại thông báo mới. |
| `frontend` | Có | Mobile: banner và hộp thư. Admin: màn thuốc bị gỡ, khôi phục, duyệt lần đồng bộ. |
| `tests` | Có | Test tích hợp đồng bộ, push, phân quyền người thân. |
| `docs` | Không | Chỉ đọc. Nếu Q1–Q3 được chốt thì nhóm ghi bổ sung vào sổ quyết định; việc đó không thuộc task này. |

## 5. Thay đổi API contract

- `contract_change`: yes
- Lý do: client sẽ đọc field mới và gọi endpoint mới.
- Endpoint liên quan:
  - Sửa (thêm field `medication.catalog_status` gồm `active | rut_so_dang_ky | khong_con_trong_nguon | admin_go` và `catalog_removed_at`): `GET /medications`, `GET /medications/{id}`, danh sách thuốc của người bệnh mà người thân xem (`/{patient_id}/medications`).
  - Sửa: loại thông báo mới trong API hộp thư thông báo.
  - Sửa: trạng thái lần đồng bộ thêm `cho_duyet`.
  - Thêm (admin): danh sách thuốc bị gỡ kèm số người bệnh đang dùng; khôi phục thuốc; duyệt hoặc từ chối lần đồng bộ đang chờ. Tên và hình dạng chốt ở giai đoạn contract.

## 6. Vùng rủi ro và bất biến bị chạm

- **Dữ liệu sức khỏe**: response thuốc của người thân đọc thêm trạng thái mới, phải đi qua PEP và ghi `access_logs` (skill `wf-health-endpoint`).
- **Phân quyền người thân**: push cho người thân phải kiểm liên kết, công tắc chia sẻ và consent ngay lúc gửi; rút quyền có hiệu lực ngay ở lần gửi kế tiếp.
- **Schema**: migration thêm cột trạng thái danh mục, giá trị enum `notification_type`, trạng thái lần đồng bộ; phải chạy lại được từ DB sạch (skill `wf-db-migration`).
- **Bí mật**: không áp dụng.
- Bất biến 4 (đọc quyền từ DB mỗi request) và 7 (múi giờ `Asia/Ho_Chi_Minh` cho `catalog_removed_at`).

## 7. Tiêu chí chấp nhận

| ID | Given / When / Then | Mức test |
|---|---|---|
| AC1 | Given người bệnh có thuốc đang dùng (`user_medications` chưa ngừng) với lịch bật nhắc, When lần đồng bộ nhận thuốc đó có `isDaRutSoDangKy = true`, Then lịch và `reminder_enabled` không đổi, và Worker vẫn tạo nhắc cho các lần uống kế tiếp. | integration |
| AC2 | Given như AC1, When người bệnh gọi `GET /medications/{id}`, Then response có `medication.catalog_status = "rut_so_dang_ky"` và `catalog_removed_at` khác null. Thuốc vắng mặt trong nguồn thì là `khong_con_trong_nguon`; admin xóa tay thì là `admin_go`. | integration |
| AC3 | Given thuốc đã bị gỡ khỏi danh mục, When người bệnh tạo thuốc mới với `medication_id` đó và `client_uuid` mới, Then trả 404 `CATALOG_NOT_FOUND`; gửi lại `client_uuid` cũ vẫn nhận lại đúng thuốc cũ. | integration |
| AC4 | Given thuốc đã ở trạng thái `rut_so_dang_ky` từ lần đồng bộ trước, When đồng bộ chạy lại với cùng dữ liệu, Then `catalog_removed_at` giữ nguyên và không có push mới. | integration |
| AC5 | Given thuốc admin đã gỡ (`admin_go`) mà nguồn vẫn liệt kê và không rút, When đồng bộ chạy, Then thuốc vẫn ở trạng thái `admin_go`. | integration |
| AC6 | Given thuốc đang dùng chuyển sang bị gỡ trong một lần đồng bộ, When lần đồng bộ hoàn tất, Then người bệnh và mỗi người thân hợp lệ (liên kết hoạt động, bật chia sẻ, `family_sharing` còn hiệu lực) nhận đúng một push và một dòng trong hộp thư; thuốc đã ngừng (`stopped`) thì không gửi. | integration |
| AC7 | Given người thân không có liên kết hoặc đã rút consent ngay trước lúc gửi, When gửi push cho thuốc bị gỡ, Then người thân đó không nhận push và không có dòng hộp thư. | integration |
| AC8 | Given push thuốc bị gỡ, Then nội dung trên màn hình khóa là câu chung, không có tên thuốc; tên thuốc chỉ hiện sau khi mở app và đã kiểm quyền. | unit |
| AC9 | Given lần đồng bộ hợp lệ sẽ gỡ số thuốc vượt ngưỡng (Q2), When đồng bộ chạy, Then không thuốc nào bị gỡ, lần đồng bộ ở trạng thái `cho_duyet` kèm số thuốc dự kiến gỡ, và không có push. | integration |
| AC10 | Given lần đồng bộ `cho_duyet`, When admin duyệt, Then thuốc được gỡ như AC2 và push gửi như AC6; When admin từ chối, Then không gỡ thuốc nào và lần đồng bộ ghi lý do từ chối. Người không phải admin gọi thì trả 403. | integration |
| AC11 | Given admin mở màn thuốc bị gỡ, Then thấy từng thuốc kèm lý do, thời điểm gỡ và số người bệnh đang dùng; When admin khôi phục thuốc `admin_go` hoặc `khong_con_trong_nguon`, Then `catalog_status = "active"`, thuốc tìm và thêm mới được, banner mất ở request kế tiếp. | integration |
| AC12 | Given người thân xem thuốc của người bệnh qua `/{patient_id}/medications` có thuốc bị gỡ, Then response có `catalog_status` và có dòng `allowed` trong `access_logs`; người thân không có liên kết thì trả 403 và có dòng `denied`. | integration |
| AC13 | Given thuốc đang dùng có `catalog_status` khác `active`, When mở danh sách thuốc hoặc chi tiết thuốc trên mobile (người bệnh và người thân), Then thấy banner cảnh báo theo lý do, khuyên hỏi bác sĩ hoặc dược sĩ; thuốc `stopped` hoặc `active` thì không có banner. | unit (widget test) |
| AC14 | Given banner đang hiện, When người bệnh bấm ngừng thuốc, Then banner mất và nhắc thuốc đó dừng như luồng ngừng thuốc hiện có. | manual (thiết bị thật, kiểm local notification bị hủy) |

## 8. Câu hỏi mở

```
Q1 [chặn] Nội dung cảnh báo phân theo lý do nào?
- Ảnh hưởng: số loại banner, nội dung push, giá trị enum `catalog_status`.
- Lựa chọn: (A) 2 mức: "đã rút số đăng ký" và "không còn trong danh mục"; (B) 3 mức, thêm "thu hồi vì an toàn" (cần nguồn công văn thu hồi, DAV không có).
- Giả định mặc định: A. Mức "thu hồi vì an toàn" để task sau.

Q2 [chặn] Ngưỡng nào thì coi là gỡ hàng loạt bất thường?
- Ảnh hưởng: AC9, AC10.
- Lựa chọn: theo tỉ lệ số thuốc đang hoạt động của nguồn / theo số tuyệt đối / cả hai.
- Giả định mặc định: vượt 5% số thuốc đang hoạt động hoặc quá 500 thuốc trong một lần thì chờ duyệt. Hai con số này do agent đề xuất, chưa có trong sổ quyết định.

Q3 [không chặn] Admin khôi phục thuốc mà lần đồng bộ sau DAV vẫn báo đã rút số đăng ký thì sao?
- Ảnh hưởng: AC11, logic upsert.
- Lựa chọn: (A) nguồn thắng: thuốc bị gỡ lại, admin thấy cảnh báo; (B) admin thắng: giữ khôi phục tới khi admin bỏ ghi đè.
- Giả định mặc định: A. Chỉ cho khôi phục thuốc `admin_go` và `khong_con_trong_nguon`; thuốc `rut_so_dang_ky` không có nút khôi phục.

Q4 [không chặn] Yêu cầu "cho dùng hết liều thuốc đó" hiểu thế nào?
- Ảnh hưởng: có cần logic kết thúc liệu trình không.
- Lựa chọn: (A) giữ lịch và nhắc tới khi người bệnh tự bấm ngừng; (B) tự ngừng khi hết `stock_quantity`.
- Giả định mặc định: A. QD-36 cấm tự dừng lịch điều trị; `stock_quantity` do người dùng tự nhập và không được trừ khi xác nhận liều, nên không dùng để tự ngừng.

Q5 [không chặn] Admin xóa tay có gửi push không?
- Ảnh hưởng: AC6, AC11.
- Lựa chọn: (A) chỉ banner, không push; (B) banner và push như đồng bộ.
- Giả định mặc định: B, vì với người bệnh thì hậu quả giống nhau.
```

## 9. Giả định

- Nhắc thuốc và lịch giữ nguyên khi thuốc bị gỡ; người bệnh tự quyết ngừng (QD-36).
- Người thân nhận push và banner như người bệnh, nhưng không có thao tác ngừng thuốc (QD-27).
- Thuốc đã ở trạng thái `stopped` hoặc người bệnh đã xóa thì không nhận push.
- Push chạy trong Worker sau khi lần đồng bộ commit, theo mẫu `scan_missed_doses`, không gửi trong transaction đồng bộ.
- Engine tương tác thuốc không đổi.

## 10. Phát sinh

- **Lỗi upsert hiện có** (`catalog/repository.py:27`, `deleted_at=EXCLUDED.deleted_at`): mỗi lần đồng bộ (1) đặt lại `deleted_at = now()` cho thuốc đã rút và (2) khôi phục thuốc admin đã xóa nếu nguồn vẫn liệt kê. Task này phải sửa vì AC4 và AC5 phụ thuộc vào nó; đã đưa vào phạm vi.
- **Đính chính phân tích trước trong hội thoại**: trước đó agent nói catalog "không có khái niệm rút số đăng ký". Sai: DAV có cờ `isDaRutSoDangKy` và hệ thống đã đọc cờ này, nhưng gộp chung với các lý do gỡ khác vào `deleted_at`.

## 11. Size

- `size`: L
- Lý do: chạm 4 submodule, cần migration, đổi contract, chạm dữ liệu sức khỏe và phân quyền người thân.

## Bước tiếp theo

- Đang chờ: người dùng trả lời Q1, Q2 (chặn); Q3–Q5 có giả định mặc định.
- Việc cần làm: trả lời câu hỏi, rồi người duyệt chạy `python .agents/scripts/gate.py approve adhoc-20261210-catalog-withdrawn-warning requirement`. Sau đó sang giai đoạn contract (`wf-contract`).
- Cập nhật lần cuối: 2026-12-10, Claude Code
