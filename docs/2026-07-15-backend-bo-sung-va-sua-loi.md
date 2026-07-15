# Ghi chú thay đổi ngày 2026-07-15 — Backend bổ sung & sửa lỗi

Tiếp nối `2026-07-14-bo-sung-api-va-sua-loi.md`. Toàn bộ thay đổi hiện **chưa commit**
(nằm trong working tree). Backend mới `./mvnw compile` pass, **chưa test end-to-end với DB thật**.

---

## 1. Blacklist đồng thời khai trừ + hiển thị đầy đủ

### `service/impl/ClubBlacklistServiceImpl.java`
- `addToBlacklist` giờ là `@Transactional`: sau khi tạo/khôi phục bản ghi blacklist thì
  **đồng thời xóa mềm membership** của người đó ở học kỳ đang Active (khai trừ luôn).
  Khai trừ đơn thuần (không blacklist) vẫn dùng `DELETE /api/clubs/{clubId}/members/{membershipId}`.
- `getBlacklist` không trả entity thô nữa mà map sang DTO mới **`ClubBlacklistResponse`**
  (blacklistID, userID, fullName, studentCode, major, reason, createdAt) — vì người bị cấm
  đã bị khai trừ khỏi danh sách thành viên nên frontend không tự tra được tên/MSSV.

### File mới `dto/response/ClubBlacklistResponse.java`
DTO cho danh sách blacklist kèm thông tin người bị cấm.

---

## 2. Cảnh báo blacklist chéo CLB khi duyệt đơn ứng tuyển

### `service/impl/RecruitmentReviewServiceImpl.java`
- `getClubApplications` gắn thêm `blacklisted` + `blacklistWarning` vào mỗi đơn.
- `buildBlacklistWarning(userId, currentClubId)`: nếu ứng viên đang bị blacklist ở **CLB KHÁC**
  (không phải CLB đang xét) thì trả chuỗi liệt kê `Tên CLB (lý do: ...)`, ngăn cách bằng `;`.
  **Chỉ cảnh báo, KHÔNG chặn** — quyết định vẫn thuộc người duyệt. Chặn cứng khi bị blacklist
  ở chính CLB đang ứng tuyển vẫn giữ nguyên (validate lúc approve).

### `dto/response/ClubApplicationSummaryResponse.java`
- Thêm field `boolean blacklisted` + `String blacklistWarning`.

### `repository/ClubBlacklistRepository.java`
- Thêm `findByUserIDAndIsDeletedFalse(userID)` — lấy mọi blacklist còn hiệu lực của 1 user khắp các CLB.

---

## 3. Upload file CV (PDF) khi ứng tuyển

### `controller/RecruitmentApplicationController.java`
- Thêm `POST /api/recruitment/cv` (multipart, role Student/Admin/ICPDP) — upload CV **trước**
  khi nộp đơn, trả về `url` để gắn vào `cvUrl` khi gọi `/apply`.

### `service/impl/RecruitmentApplicationServiceImpl.java`
- `uploadCv(file)`: mirror theo `ReportUploadServiceImpl` — validate size ≤ 10MB, đuôi `.pdf`,
  magic bytes `%PDF-`, quét ClamAV (`ClamAvScanService`), lưu tên UUID vào thư mục
  `app.reports.storage-dir` (mặc định `reports`). File serve qua `GET /api/uploads/{filename}`.
- (Trước đó chỉ nhận link CV http(s); giờ hỗ trợ upload file thật.)

---

## 4. Leader/ViceLeader hủy đăng ký của KHÁCH

### `controller/EventRegistrationApiController.java`
- Thêm `POST /api/events/{eventId}/registrations/guest/{guestRegistrationId}/cancel`
  (role Leader/ViceLeader).

### `service/impl/EventRegistrationServiceImpl.java`
- `cancelGuestRegistration(eventId, guestRegistrationId, currentUser)`: kiểm tra khách thuộc
  đúng sự kiện, set trạng thái CANCELLED; nếu khách đang giữ chỗ (CONFIRMED_STATUSES) thì
  **giải phóng chỗ và đôn waitlist** lên như hủy member. Idempotent nếu đã CANCELLED.

### `repository/GuestEventRegistrationRepository.java`
- Thêm `countGroupedByEventIDs(eventIDs, statuses)` — đếm gộp theo nhiều sự kiện (cho mục 5).

---

## 5. API lịch sử sự kiện đã duyệt + đếm số người tham gia (batch)

### `controller/ICPDPEventController.java`
- Thêm `GET /api/icpdp/events/approved` — lịch sử event đã phê duyệt (gồm cả đã kết thúc).
- (`GET /api/icpdp/events/rejected` đã có từ 14/07.)

### `service/impl/EventServiceImpl.java`
- `getIcpdpApprovedEvents()` — trả event ở các trạng thái vòng đời sau APPROVED.
- `attachCurrentParticipants(events)` — đếm gộp số người tham gia (member + guest theo
  CONFIRMED_STATUSES) cho danh sách event bằng **2 query group-by** thay vì N+1.

### `entity/Event.java`
- Thêm field transient `Long currentParticipants` để trả kèm response.

### `repository/EventRegistrationRepository.java`
- Thêm `countGroupedByEventIDs(eventIDs, statuses)` (bản member, tương ứng bản guest ở mục 4).

---

## 6. Sửa hạ tầng & thông báo (UX)

### `security/RateLimitFilter.java`
- Đổi giới hạn guest từ **5 req/ngày → 15 req/giờ**, và **chỉ đếm thao tác ghi**
  (POST/PUT...) của `/guest-registrations` + `/otp`; **GET xem trạng thái không bị đếm**.
  Chống brute-force OTP đã có khóa riêng trong service (OTP_LOCKED).
- Tách hàm `writeRateLimitResponse` + set `charset=UTF-8` để **fix mojibake** message tiếng Việt.

### `config/LangChain4jConfig.java` + `resources/application.yml`
- `gemini.api-key` đổi thành `${GEMINI_API_KEY:}` (cho phép rỗng).
- `resolveApiKey()` dùng placeholder `MISSING_GEMINI_API_KEY` + log cảnh báo khi chưa cấu hình,
  để **app boot được ở dev local** không cần chatbot (builder LangChain4j yêu cầu apiKey không rỗng).
  Khi thực sự gọi chatbot mà thiếu key thì Gemini trả 4xx.

### `service/impl/EventNotificationListener.java`
- Chuyển toàn bộ tiêu đề + nội dung thông báo trạng thái sự kiện sang **tiếng Việt**
  (APPROVED/REJECTED/CANCELLED + prefix "Lý do:").

### `service/impl/EventStateMachineServiceImpl.java`
- Message `ensureCanApprove`/`ensureCanReject` rõ ràng hơn:
  _"Chỉ có thể duyệt/từ chối sự kiện đang ở trạng thái chờ duyệt. Sự kiện này có thể đã được xử lý — vui lòng tải lại danh sách."_

---

## 7. Kiểm chứng & còn lại
- Backend: `./mvnw compile` — pass.
- **Chưa test end-to-end với DB thật.** Cần test tay: blacklist → khai trừ tự động, cảnh báo
  blacklist chéo trên đơn ứng tuyển, upload CV PDF, leader hủy đăng ký khách + đôn waitlist,
  danh sách event đã duyệt kèm số người tham gia, rate limit guest write.
- Vẫn **chưa** thêm AuditLog cho thao tác khai trừ.
