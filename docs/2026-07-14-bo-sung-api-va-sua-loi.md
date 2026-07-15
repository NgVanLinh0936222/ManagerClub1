# Ghi chú thay đổi ngày 2026-07-14 — Bổ sung API backend & sửa lỗi frontend

Xử lý danh sách lỗi QA (icpdp / member / club leader / admin). Gồm 2 đợt:
đợt 1 chỉ sửa frontend, đợt 2 được cấp quyền bổ sung backend.

---

## A. BACKEND — API mới (chỉ thêm, không sửa logic cũ)

### 1. Admin quản lý người dùng (mới hoàn toàn)
**Lỗi gốc:** Trang "Quản Lý Người Dùng" của Admin gọi `GET /api/admin/users` nhưng backend không có endpoint này.

- **File mới** `controller/AdminUserController.java`:
  - `GET /api/admin/users` — danh sách toàn bộ user chưa bị xóa mềm (chỉ Admin)
  - `PUT /api/admin/users/{userId}/suspend` — tạm khóa tài khoản (chặn tự khóa chính mình)
  - `PUT /api/admin/users/{userId}/activate` — mở khóa tài khoản
- **File mới** `dto/response/AdminUserResponse.java` — DTO trả về, không bao giờ lộ password.

### 2. Khai trừ thành viên CLB (Leader)
**Lỗi gốc:** Nút "Khai trừ" và luồng blacklist gọi `DELETE /api/clubs/{clubId}/members/{id}` — endpoint không tồn tại.

- `controller/ClubMemberController.java` — thêm `DELETE /api/clubs/{clubId}/members/{membershipId}` (@PreAuthorize Leader).
- `service/ClubBoardService.java` — thêm `removeMember(clubID, membershipID, actorUserID)`.
- `service/impl/ClubBoardServiceImpl.java` — implement với các ràng buộc:
  - Người thực hiện phải là **Leader đang active của chính CLB đó** (học kỳ Active)
  - Không thể tự khai trừ chính mình
  - Không thể khai trừ Leader (bãi nhiệm Leader vẫn là quyền Admin/ICPDP qua `PUT /board`)
  - Chỉ khai trừ membership thuộc học kỳ Active; xóa mềm (`isDeleted = true`)

### 3. Xóa bản nháp sự kiện
**Lỗi gốc:** Club leader không có cách nào xóa bản nháp; backend không có DELETE event (cancel chỉ nhận Approved/Ongoing).

- `controller/EventController.java` — thêm `DELETE /api/v1/events/{eventId}` (@PreAuthorize Leader/ViceLeader).
- `service/EventService.java` + `impl/EventServiceImpl.java` — `deleteDraftEvent(eventId, currentUser)`:
  - Chỉ trạng thái **Draft hoặc Rejected**
  - Chỉ **người tạo** bản nháp được xóa (dùng lại `assertCanModifyDraft`)
  - Xóa mềm

### 4. Lịch sử sự kiện bị từ chối (ICPDP)
**Lỗi gốc:** Tab "Đã từ chối" chỉ sống trong phiên hiện tại, không có API.

- `controller/ICPDPEventController.java` — thêm `GET /api/icpdp/events/rejected` (@PreAuthorize ICPDP).
- `EventService` + `EventServiceImpl` — `getRejectedEvents()` trả event status REJECTED (kèm sẵn `rejectionReason` trong entity).

### 5. Lịch sử báo cáo đã duyệt/từ chối (ICPDP)
**Lỗi gốc:** Trang "Duyệt Báo Cáo" chỉ tag trạng thái trong phiên, mất khi reload.

- `controller/EventController.java` — thêm `GET /api/v1/events/report-reviewed` (@PreAuthorize ICPDP).
- `EventServiceImpl.getReportReviewedEvents()` — trả event ở các trạng thái:
  `REPORT_APPROVED`, `REPORT_REJECTED`, `CONTRIBUTION_DRAFT`, `CONTRIBUTION_PENDING_APPROVAL`,
  `CONTRIBUTION_APPROVED`, `CONTRIBUTION_SCORING`, `CONTRIBUTION_FINALIZED`, `CLOSED`
  (mọi trạng thái sau REPORT_APPROVED nghĩa là báo cáo đã được duyệt).

### 6. Điều động nhân sự khẩn cấp (ICPDP) — mới hoàn toàn
**Lỗi gốc:** Trang "Điều Động Nhân Sự" báo `NoResourceFoundException: No static resource api/icpdp/personnel-reassign/history` — cả 2 endpoint trang này gọi đều chưa tồn tại.

- **File mới** `entity/PersonnelReassignLog.java` — bảng lịch sử điều động (tự tạo qua `ddl-auto: update`); denormalize tên người/CLB để lịch sử ổn định.
- **File mới** `repository/PersonnelReassignLogRepository.java`.
- **File mới** `dto/request/PersonnelReassignRequest.java` — `{ clubID, position: "leader"|"vice", newUserID, level, reason (≥10 ký tự) }`.
- **File mới** `service/PersonnelReassignService.java` + `impl/PersonnelReassignServiceImpl.java`:
  - Tái sử dụng `ClubBoardService.changeBoardMember` → toàn bộ business rule cũ vẫn áp dụng (BR-A02, BR-A05, chặn kỷ luật Active, tự bãi nhiệm Leader cũ, ghi AuditLog).
  - Với vị trí Phó: tự bãi nhiệm Phó cũ trước khi bổ nhiệm (Leader thì `changeBoardMember` đã tự xử lý). Tất cả trong 1 transaction.
  - Chặn điều động chính người đang giữ vị trí.
- **File mới** `controller/ICPDPPersonnelReassignController.java`:
  - `POST /api/icpdp/personnel-reassign` (ICPDP/Admin)
  - `GET /api/icpdp/personnel-reassign/history` (ICPDP/Admin) — JSON đúng key trang frontend dùng (`clubName`, `fromName`, `toName`, `by`, `action`...).

---

## B. FRONTEND

### 1. Đồng bộ tag/lĩnh vực CLB (tiếng Việt)
- **File mới** `constants/clubCategories.js` — nguồn duy nhất cho danh mục CLB (`CLUB_CATEGORIES`, `CATEGORY_LABEL`, `displayCategory`).
- `pages/icpdp/ClubRegistrationForm.jsx` — bỏ danh sách tiếng Anh riêng (`IT, Music, Sports...`, default `Academic`), dùng bộ chuẩn.
- `pages/clubs/ClubListPage.jsx`, `pages/club-leader/ClubInfoPage.jsx`, `hooks/usePublicClubs.js` — import từ constant chung.

### 2. Duyệt sự kiện ICPDP (`pages/icpdp/IcpdpEventApproval.jsx`)
- Hiển thị **tên CLB**: backend Event chỉ có `clubID` → gọi thêm `GET /clubs` và map id → tên.
- Tab "Đã từ chối" lấy từ API mới `GET /icpdp/events/rejected` (bản localStorage tạm ở đợt 1 đã được gỡ bỏ).

### 3. Blacklist / khai trừ (`contexts/ClubDataContext.jsx`)
- **Sửa bug thứ tự:** trước đây khai trừ trước rồi mới thêm blacklist → luôn fail vì backend yêu cầu người bị cấm **vẫn là thành viên** khi thêm vào blacklist. Giờ chỉ gọi API blacklist; thành viên vẫn ở danh sách (đúng hành vi backend), UI hiện badge "Đã trong danh sách đen".
- Khai trừ (`expelMember`) giờ hoạt động nhờ endpoint DELETE mới.

### 4. Xóa bản nháp (`pages/club-leader/ClubEventsMgmt.jsx`)
- Thêm nút **"Xóa bản nháp"** (kèm confirm) cho sự kiện trạng thái DRAFT, gọi `eventApi.deleteDraft`.
- Chủ ý **không** hiện nút xóa cho sự kiện REJECTED để ICPDP còn giữ lịch sử từ chối (backend vẫn cho phép nếu cần sau này).

### 5. Duyệt báo cáo (`pages/icpdp/IcpdpReportReview.jsx`)
- Gọi thêm `GET /v1/events/report-reviewed`, phân loại: `REPORT_REJECTED` → tab Từ chối, còn lại → tab Đã duyệt. Lịch sử giữ được qua reload.

### 6. Gửi CV khi ứng tuyển (`components/clubs/ApplyClubModal.jsx`)
- Validate link CV phải là URL http(s) hợp lệ; thêm hướng dẫn mở quyền xem link Drive.
- Không làm upload file CV vì backend upload (`/api/uploads/card-image`) chỉ nhận ảnh JPG/PNG.

### 7. API client (`services/api/events/eventApi.js`)
- Thêm: `deleteDraft`, `getRejectedForIcpdp`, `getReportReviewedEvents`.

### 8. Điều động nhân sự (`pages/icpdp/IcpdpPersonnelReassign.jsx`)
- **Sửa 3 bug mapping** khiến trang không hoạt động từ trước:
  - Dropdown CLB: đọc `c.clubId` trong khi API trả `clubID` → id luôn undefined.
  - Danh sách thành viên: đọc `m.membershipId`/`m.userId` trong khi API trả `membershipID`/`userID`.
  - Nhận diện Phó CLB: thiếu case `"viceleader"` (giá trị thật từ `clubRoleName: "ViceLeader"`).
- Payload gửi lên đổi thành đúng `PersonnelReassignRequest`: `{ clubID, position, newUserID, level, reason }` (trước gửi `newPersonId` = membershipID).

### 7. Cải thiện thông báo trùng lịch khi duyệt sự kiện
**Hiện tượng QA:** Duyệt "test event 6" báo 409 "Event conflicts with another approved event" — không rõ trùng với gì.

Đây là business rule đúng (không cho 2 sự kiện APPROVED trùng địa điểm + chồng lấn thời gian), nhưng thông báo quá mù mờ:
- `repository/EventRepository.java` — thêm `findFirstByLocation...` (bản find của method exists sẵn có).
- `service/impl/EventServiceImpl.java#validateScheduleConflict` — thông báo mới bằng tiếng Việt, nêu rõ **tên sự kiện xung đột, địa điểm, khung giờ**: _"Trùng lịch với sự kiện đã duyệt "X" tại cùng địa điểm [Y] (HH:mm dd/MM/yyyy → ...). Vui lòng yêu cầu CLB đổi thời gian hoặc địa điểm trước khi duyệt."_
- Lưu ý: rule chỉ so với sự kiện đang ở trạng thái APPROVED (chưa tính REGISTRATION_OPEN trở đi) và so sánh địa điểm theo chuỗi chính xác — giữ nguyên hành vi cũ, chỉ đổi thông báo.

---

## C. Kiểm chứng
- Backend: `./mvnw compile` — pass, không lỗi.
- Frontend: `npx vite build` — pass, không lỗi.
- Chưa chạy test end-to-end với database thật — cần chạy app và test tay các luồng: admin khóa/mở tài khoản, leader khai trừ + blacklist, xóa bản nháp, tab lịch sử từ chối sự kiện/báo cáo.

## D. Còn lại / không làm
- "Điều động nhân sự" — mục trong ghi chú QA để trống, chưa rõ yêu cầu.
- Không thêm AuditLog cho thao tác khai trừ (có thể bổ sung sau nếu cần, `ClubBoardServiceImpl` đã có sẵn `auditRepo`).
