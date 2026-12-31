# SOFTWARE REQUIREMENTS SPECIFICATION (SRS) v1.0
## Personal Finance Management System (PFMS) — MVP / P0

| Thuộc tính | Giá trị |
|---|---|
| Tài liệu | Software Requirements Specification |
| Sản phẩm | Personal Finance Management System (PFMS) |
| Phiên bản | 1.0 — Draft for technical review |
| Ngày | 31/12/2026 |
| Nền tảng | Web Responsive |
| Stack | MERN: MongoDB, Express.js, React, Node.js |
| Kiến trúc | Modular Monolith |
| Nguồn chuẩn | `PRD_v1.MD` v1.0; `PLAN.MD` v1.0 |
| Phạm vi | Đúng 8 module P0 |

> **Trạng thái tài liệu:** Bản đặc tả kỹ thuật dự thảo. Những nội dung mang nhãn `[Cần chốt]` là quyết định chưa được phê duyệt trong PRD; giá trị mặc định nêu trong tài liệu chỉ là giả định thiết kế để các nhóm ERD/API/Implementation có cơ sở làm việc, không phải quyết định chính thức.

---

# 0. Quy ước, phạm vi và nguyên tắc chuẩn

## 0.1. Quy ước mã

- Mã nguồn yêu cầu được bảo toàn: `FR-001`–`FR-016`, `BR-001`–`BR-012`, `NFR-001`–`NFR-014`, `US-01`–`US-11`, `TC-001`–`TC-012`, `R01`–`R14`, `PRD-*`, `CD-001`–`CD-020`.
- Mã đặc tả trong tài liệu này dùng tiền tố `SRS-*`, `UC-*`, `API-*`, `DATA-*`, `SEC-*`, `ERR-*`, `DEP-*`, `INV-*`.
- `AC-*` giữ nguyên các Acceptance Criteria được định nghĩa trong PRD; SRS không đổi ý nghĩa của chúng.
- Mỗi yêu cầu kỹ thuật mới phải liên kết tối thiểu một mã PRD/FR/BR/NFR hoặc ghi rõ là quyết định thiết kế bổ sung.

## 0.2. Phạm vi P0

| Module P0 | Nội dung |
|---|---|
| Authentication | Register, Login, Logout, Refresh, Verify Email, Forgot/Reset Password |
| User Profile / Settings | Profile, default currency, timezone, language |
| Wallet | CRUD, archive, opening balance, current balance, history |
| Category | Default/custom, income/expense, archive |
| Transaction | Income, Expense, Transfer, Adjust, Edit, Reverse, search/filter |
| Budget | Create/read/update, period, category, usage |
| Dashboard | Income/expense period, current wallet balances, cash flow |
| Report | Cash flow, category distribution, date range |

**Ngoài phạm vi MVP:** OOS-001–OOS-012 trong PRD, bao gồm kết nối ngân hàng, thanh toán thật, AI Assistant, OCR, import, multi-currency conversion, saving goals, debt management, native mobile, family finance và microservices. `Transfer` chỉ là ghi chép dịch chuyển tiền nội bộ, không phải lệnh chuyển tiền ngân hàng.

## 0.3. Nguyên tắc bất biến

| ID | Quy tắc bắt buộc |
|---|---|
| INV-001 | Transaction và Ledger là nguồn dữ liệu gốc; số dư phải suy ra từ Opening Balance và Ledger Entries. |
| INV-002 | Ledger Entry đã ghi nhận là append-only: không update/delete vật lý. |
| INV-003 | Mọi nghiệp vụ làm thay đổi số dư phải ghi Transaction + Ledger Entry(s) trong cùng MongoDB transaction. |
| INV-004 | `amountMinor` là số nguyên theo đơn vị nhỏ nhất; không dùng JavaScript floating-point `Number` làm nguồn tính tiền. |
| INV-005 | JSON serialize `amountMinor` dưới dạng decimal string. |
| INV-006 | Mọi truy vấn tài nguyên phải scope theo `ownerId/userId`; không truy vấn chỉ bằng `_id`. |
| INV-007 | Request tạo/sửa/transfer/reverse tài chính phải chống thực thi trùng bằng `Idempotency-Key`. |
| INV-008 | Timestamp hệ thống lưu UTC; date filter theo timezone user và khoảng nửa mở `[from,to)`. |
| INV-009 | Audit Log quan trọng được ghi nguyên tử với nghiệp vụ tài chính liên quan. |
| INV-010 | Không có API sửa/xóa Ledger Entry trực tiếp. |

## 0.4. Tiền tệ và số dư

- MVP mặc định chỉ hỗ trợ `VND` ở cấp ví (`CD-013`, `[Cần chốt]`).
- VND dùng đơn vị nhỏ nhất là 1 VND. Dữ liệu ví/giao dịch phải cùng currency.
- Trong Node.js, parse decimal string thành `BigInt` hoặc thư viện integer/decimal an toàn; không ép về `Number` để tính toán.
- MongoDB lưu khuyến nghị bằng BSON `Long` có kiểm tra miền giá trị; API trả string. Nếu giới hạn sản phẩm có thể vượt signed 64-bit, dùng decimal string có schema validation hoặc Decimal128 theo một quyết định thống nhất. **Không trộn nhiều kiểu trong cùng collection/field.**
- `balance = openingBalanceMinor + Σ(ledgerEntries.amountMinor)`.
- Income: `+amountMinor`; Expense: `-amountMinor`; Transfer: source âm, destination dương; Adjust: `actualBalance - currentBalance`; Reverse: bút toán ngược với bút toán gốc.
- `[Cần chốt CD-001]` Mặc định đề xuất không cho phép số dư âm. `[Cần chốt CD-016]` Mặc định đề xuất không cho phép Adjust tạo số dư âm.
- `[Cần chốt CD-020]` Phải chốt maximum amount trước khi khóa BSON type và validator. Thiết kế tạm thời dùng signed 64-bit integer range ở DB và validate sớm ở API; không xem đây là giới hạn sản phẩm đã phê duyệt.

## 0.5. Thời gian

- Lưu `occurredAt`, `createdAt`, `updatedAt`, `reversedAt` ở UTC.
- Mặc định user timezone: `Asia/Ho_Chi_Minh`.
- Với ngày địa phương `[localFrom, localToExclusive)`, backend chuyển hai mốc độc lập sang UTC theo IANA timezone; không cộng cứng 24 giờ.
- Query MongoDB: `occurredAt: {$gte: fromUtc, $lt: toUtc}`.
- Thay đổi timezone không làm thay đổi `occurredAt` lịch sử.

---

# 1. System Overview & Architecture Context

## 1.1. Mục tiêu hệ thống

PFMS là ứng dụng web cho phép một người dùng tự ghi nhận dòng tiền cá nhân, quản lý ví và danh mục, lập ngân sách, xem tổng quan và báo cáo. Hệ thống không kết nối ngân hàng, không giữ tiền và không thực hiện thanh toán.

## 1.2. Actors

| Actor | Loại | Trách nhiệm / quyền |
|---|---|---|
| User | Primary | Đăng ký/xác thực; quản lý profile, ví, category, transaction, budget; xem dashboard/report của chính mình. |
| Admin | Operational | Quản trị vận hành ở mức nền tảng, xử lý trạng thái tài khoản theo quyền được cấp; không mặc định có quyền xem/sửa dữ liệu tài chính cá nhân. Mọi thao tác đặc quyền phải audit. |
| Email Provider | External | Gửi email verification và password recovery; không phải nguồn xác thực cuối cùng. |
| MongoDB Replica Set | Infrastructure | Lưu dữ liệu, hỗ trợ ACID multi-document transaction, replication và failover. |

## 1.3. System context

```mermaid
flowchart LR
    U[User] -->|HTTPS / Web| PFMS[PFMS Web Application]
    A[Admin] -->|Admin access / authorized operations| PFMS
    PFMS -->|Verification / Reset email| EP[Email Provider]
    PFMS -->|ACID transactions / queries| MDB[(MongoDB Replica Set)]
    EP -->|Delivery status / SMTP response| PFMS
```

## 1.4. System boundary

**Bên trong boundary**
- React + Vite responsive web client.
- Express REST API `/api/v1`.
- Authentication, User, Wallet, Category, Transaction, Budget, Dashboard, Report modules.
- Validation, authorization, ownership checks, idempotency, audit.
- MongoDB collections và index.

**Bên ngoài boundary**
- Email Provider.
- Trình duyệt và thiết bị người dùng.
- Hạ tầng TLS/reverse proxy.
- Backup storage/monitoring platform.

Không đưa Redis, BullMQ, OCR, AI, bank API hoặc object storage vào kiến trúc MVP trừ khi có Change Request được duyệt.

## 1.5. Kiến trúc logic Modular Monolith

```mermaid
flowchart TB
    C[React + Vite Client] --> GW[HTTPS / Express API]
    GW --> MW[Middleware: Auth, CSRF, Rate Limit, Request ID]
    MW --> R[Routes]
    R --> CT[Controllers]
    CT --> V[Validators]
    CT --> S[Application Services]
    S --> DOM[Domain Rules / Ledger Engine]
    S --> REP[Repositories]
    REP --> M[Mongoose Models]
    M --> DB[(MongoDB Replica Set)]
    S --> MAIL[Email Adapter]
    MAIL --> EP[Email Provider]
```

### Phân tầng bắt buộc

| Layer | Trách nhiệm | Không được làm |
|---|---|---|
| Routes | Khai báo method/path, middleware, auth requirement, rate limit. | Chứa business logic hoặc Mongo query. |
| Controller | Đọc request, lấy `req.user`, gọi service, map HTTP response. | Tự tính số dư hoặc tự ghi nhiều collection. |
| Service | Điều phối use case, business rules, transaction session, idempotency, audit. | Trả Mongoose document trực tiếp. |
| Repository | Query/persist theo filter có owner scope; nhận session. | Tự quyết định nghiệp vụ. |
| Model | Schema, enum, immutable fields, validators, timestamps. | Chứa workflow đa collection. |
| Validator | Validate shape, enum, length, date, amount string, ObjectId. | Thay thế authorization/business validation. |

**SRS-ARCH-001:** Một backend process triển khai Modular Monolith; module giao tiếp qua service interface nội bộ.  
**SRS-ARCH-002:** Transaction Service là điểm duy nhất được phép ghi Ledger Entries cho nghiệp vụ tài chính.  
**SRS-ARCH-003:** Report/Dashboard chỉ đọc dữ liệu nghiệp vụ; không sửa Ledger.  
**SRS-ARCH-004:** Repository bắt buộc nhận `ownerId`/`userId` cho mọi query thuộc dữ liệu người dùng.

---

# 2. Use Case Diagram & Specifications

## 2.1. Use Case Diagram tổng thể

```mermaid
flowchart LR
    User((User))
    Admin((Admin))
    Mail[[Email Provider]]
    DB[(MongoDB Replica Set)]

    subgraph PFMS[PFMS MVP]
      UC01([UC-01 Register])
      UC02([UC-02 Verify Email])
      UC03([UC-03 Login / Logout])
      UC04([UC-04 Refresh Session])
      UC05([UC-05 Password Recovery])
      UC06([UC-06 Manage Profile])
      UC07([UC-07 Manage Wallet])
      UC08([UC-08 Manage Category])
      UC09([UC-09 Create Income])
      UC10([UC-10 Create Expense])
      UC11([UC-11 Transfer])
      UC12([UC-12 Adjust Balance])
      UC13([UC-13 Edit Transaction])
      UC14([UC-14 Reverse Transaction])
      UC15([UC-15 Search Transactions])
      UC16([UC-16 Manage Budget])
      UC17([UC-17 View Dashboard])
      UC18([UC-18 View Reports])
    end

    User --> UC01
    User --> UC02
    User --> UC03
    User --> UC04
    User --> UC05
    User --> UC06
    User --> UC07
    User --> UC08
    User --> UC09
    User --> UC10
    User --> UC11
    User --> UC12
    User --> UC13
    User --> UC14
    User --> UC15
    User --> UC16
    User --> UC17
    User --> UC18
    UC01 --> Mail
    UC02 --> Mail
    UC05 --> Mail
    Admin -. authorized account operations .-> UC03
    PFMS -. persist/query .-> DB
```

## 2.2. Quy ước Use Case

- Actor chính là `User`, trừ UC-01/UC-02/UC-05 có Email Provider tham gia.
- Tất cả UC sau xác thực yêu cầu access token hợp lệ, trừ Auth public endpoints.
- Tất cả resource lookup phải dùng `{_id, userId}`; nếu không tìm thấy hoặc không sở hữu, trả `404 RESOURCE_NOT_FOUND`.
- Financial write UC yêu cầu `Idempotency-Key`; cùng key + cùng payload trả lại kết quả cũ; cùng key + payload khác trả `409 IDEMPOTENCY_KEY_REUSED`.
- Transaction DB dùng session; lỗi trước commit abort toàn bộ.

## 2.3. Danh sách Use Case và traceability

| UC | Tên | FR | BR | US |
|---|---|---|---|---|
| UC-01 | Register | FR-001 | BR-006 | US-01 |
| UC-02 | Verify Email | FR-003 | BR-006 | US-01 |
| UC-03 | Login / Logout | FR-002 | BR-006 | US-01 |
| UC-04 | Refresh Session | FR-002 | BR-006 | US-01 |
| UC-05 | Forgot / Reset Password | FR-003 | BR-006 | US-01 |
| UC-06 | Manage Profile / Settings | FR-004 | BR-011 | US-08 |
| UC-07 | Manage Wallet | FR-005, FR-006 | BR-006, BR-007, BR-009 | US-02 |
| UC-08 | Manage Category | FR-007 | BR-006, BR-009 | US-09 |
| UC-09 | Create Income | FR-008 | BR-002, BR-003, BR-007 | US-10 |
| UC-10 | Create Expense | FR-009 | BR-002, BR-004, BR-007 | US-03 |
| UC-11 | Transfer | FR-010 | BR-005, BR-006, BR-007 | US-04 |
| UC-12 | Adjust Balance | FR-011 | BR-007, BR-009, BR-010 | US-11 |
| UC-13 | Edit Transaction | FR-011 | BR-009, BR-010, BR-012 | US-11 |
| UC-14 | Reverse Transaction | FR-011 | BR-009, BR-010, BR-012 | US-11 |
| UC-15 | Search / Filter Transactions | FR-011 | BR-006, BR-011 | US-11 |
| UC-16 | Manage Budget | FR-012, FR-013 | BR-008 | US-05 |
| UC-17 | View Dashboard | FR-014 | BR-007, BR-011 | US-06 |
| UC-18 | View Reports | FR-015, FR-016 | BR-003, BR-004, BR-008, BR-011, BR-012 | US-07 |

## 2.4. UC-01 — Register

- **Actor:** User (guest)
- **Preconditions:** Email hợp lệ; chưa tồn tại sau chuẩn hóa; password đáp ứng policy.
- **Trigger:** User submit register form.
- **Main Flow:**
  1. Client gửi email, password, display name.
  2. Validator kiểm tra format/length và reject field ngoài whitelist.
  3. Auth Service normalize email và kiểm tra unique.
  4. Hash password bằng Argon2id.
  5. Tạo User trạng thái `pending_verification`.
  6. Sinh verification token ngẫu nhiên; DB chỉ lưu hash và expiry.
  7. Gửi email qua Email Provider.
  8. Trả `201`/accepted không tiết lộ secret.
- **Alternative:** Email đã tồn tại → `409 EMAIL_ALREADY_EXISTS`; email provider tạm lỗi → giữ user pending, trả trạng thái gửi email thất bại có thể retry/resend theo policy.
- **Exception:** DB create thất bại → không tạo session; không log password/token.
- **Postconditions:** User pending được tạo; passwordHash lưu; verification token hash lưu.
- **Rollback/idempotency:** Unique index email là hàng rào cuối; registration chưa bắt buộc Idempotency-Key theo PRD. Resend verification phải rate-limit.
- **Trace:** FR-001, FR-003; BR-006; US-01; AUTH-001…AUTH-018.

## 2.5. UC-02 — Verify Email

- **Preconditions:** User pending; token chưa hết hạn/chưa dùng.
- **Main Flow:** User mở link; client gửi token; server hash token và tìm token hợp lệ; atomically set `emailVerifiedAt`, `status=active`, consume token; trả thành công.
- **Alternative:** Token đã dùng → idempotent success nếu policy cho phép và user đã active; token hết hạn → `400 TOKEN_EXPIRED`.
- **Exception:** User disabled/locked → không active; DB error → rollback.
- **Postconditions:** User active; token không thể dùng lại.
- **Rollback/idempotency:** Consume token và activate user cùng transaction.
- **Trace:** FR-003, BR-006, US-01.

## 2.6. UC-03 — Login / Logout

- **Preconditions:** Login: user active, credentials hợp lệ. Logout: session authenticated hoặc refresh cookie tồn tại.
- **Main Flow Login:** Normalize email; verify password hash; check status; issue short-lived access JWT; create refresh session record storing hash; set refresh cookie `HttpOnly; Secure; SameSite`; return user-safe profile and access token.
- **Main Flow Logout:** Revoke current refresh session; clear cookie; return `204`.
- **Alternative:** Sai credentials → generic `401 INVALID_CREDENTIALS`; pending verification → `403 EMAIL_NOT_VERIFIED`; locked/disabled → reject.
- **Exception:** DB unavailable → `503`; không phát hành session nếu chưa lưu refresh hash.
- **Postconditions:** Login có session active; logout session bị revoked.
- **Rollback/idempotency:** Login không dùng Idempotency-Key; logout revoke idempotent.
- **Trace:** FR-002, BR-006, US-01; AUTH-002/003/009–018.

## 2.7. UC-04 — Refresh Session / Rotation / Reuse Detection

- **Preconditions:** Refresh cookie có token opaque hợp lệ; session active.
- **Main Flow:** Parse cookie; hash token; tìm token hash; kiểm tra expiry/status; trong transaction atomically mark old token `rotated`, tạo token hash mới cùng `familyId`, liên kết `replacedBy`; issue new access token; set cookie mới.
- **Alternative:** Token expired/revoked → `401`; token cũ đã rotated được gửi lại → coi là reuse, revoke toàn bộ token family/session liên quan.
- **Concurrent Flow:** Conditional update `status=active` + version/CAS; chỉ một request thắng. Request còn lại không được phát hành refresh token thứ hai; xử lý như reuse/rotation conflict theo policy được duyệt.
- **Exception:** Nếu transaction chưa commit thì không trả cookie mới; nếu response mất sau commit, retry token cũ kích hoạt reuse detection. UX recovery có thể yêu cầu login lại; không được âm thầm tạo hai nhánh.
- **Postconditions:** Tối đa một successor active trong family.
- **Rollback/idempotency:** Atomic rotation; refresh token single-use, không dùng Idempotency-Key thông thường.
- **Trace:** FR-002, FR-003; BR-006; US-01; CD-003/004/005/019.

## 2.8. UC-05 — Forgot / Reset Password

- **Preconditions:** Email format hợp lệ.
- **Main Flow:** Forgot endpoint luôn trả thông điệp trung tính; nếu user tồn tại và đủ điều kiện, tạo reset token hash + expiry và gửi email. Reset endpoint kiểm tra token, hash password mới, đổi password, consume token, revoke refresh sessions.
- **Alternative:** Unknown email → cùng response để chống account enumeration; expired/used token → `400 TOKEN_INVALID_OR_EXPIRED`.
- **Exception:** Email provider lỗi → không lộ user existence; audit sự kiện.
- **Postconditions:** Password mới active; các refresh session cũ revoked.
- **Rollback/idempotency:** Password update, token consume và session revoke trong DB transaction.
- **Trace:** FR-003, BR-006, US-01.

## 2.9. UC-06 — Manage Profile / Settings

- **Preconditions:** Access token hợp lệ.
- **Main Flow:** GET `/users/me` hoặc PATCH profile; validate name, locale, timezone, defaultCurrency; update bằng `version` optimistic concurrency; return safe profile.
- **Alternative:** Timezone không hợp lệ → `422`; currency ngoài allow-list → `422`; version conflict → `409`.
- **Exception:** Không nhận `userId` tùy ý để cập nhật user khác.
- **Postconditions:** Chỉ profile của principal được cập nhật; lịch sử `occurredAt` không đổi.
- **Rollback/idempotency:** Single-document atomic update; `If-Match`/`version` bảo vệ concurrent update.
- **Trace:** FR-004; BR-011; US-08.

## 2.10. UC-07 — Manage Wallet

- **Preconditions:** Authenticated user.
- **Main Flow:** Create wallet với name/type/currency/openingBalance; tạo Opening Balance ledger entry hoặc immutable opening record; list/detail/balance/history; update metadata; archive.
- **Alternative:** Archive wallet giữ nguyên số dư/lịch sử và chặn giao dịch mới; wallet đã có history không physical delete; currency wallet có ledger không được đổi.
- **Exception:** Resource không thuộc user → 404; tạo transaction vào archived wallet → 409.
- **Postconditions:** Wallet owner-scoped; opening balance được ghi nhận một lần.
- **Rollback/idempotency:** Wallet creation + opening ledger record atomically; create wallet nên hỗ trợ idempotency nếu client retry.
- **Trace:** FR-005/006; BR-006/007/009; US-02; CD-009/013/020.

## 2.11. UC-08 — Manage Category

- **Preconditions:** Authenticated user; category type `income` hoặc `expense`.
- **Main Flow:** List default + own categories; create custom category; update name/icon; archive.
- **Alternative:** Category archived không được dùng cho giao dịch mới; lịch sử cũ vẫn hiển thị category archived.
- **Exception:** Category khác owner hoặc type không khớp transaction → reject; duplicate name theo policy → `409`.
- **Postconditions:** Category không làm thay đổi transaction/ledger lịch sử.
- **Rollback/idempotency:** Unique normalized name index theo user/type; archive update nguyên tử.
- **Trace:** FR-007; BR-006/009; US-09; CD-010.

## 2.12. UC-09 — Create Income

- **Preconditions:** Access token hợp lệ; wallet active thuộc user; category active thuộc user hoặc default hợp lệ và type `income`; amount > 0.
- **Main Flow:** Client gửi payload + Idempotency-Key; validate; load wallet/category với owner scope; start DB transaction; claim idempotency key; create posted transaction; append positive ledger entry; create audit event nếu policy yêu cầu; store response; commit.
- **Alternative:** Retry cùng key/payload → trả response gốc; currency mismatch hoặc category type mismatch → reject.
- **Exception:** DB error → abort toàn bộ; duplicate key → load idempotency result.
- **Postconditions:** Một transaction income và đúng một ledger entry dương; balance tăng.
- **Rollback/idempotency:** Atomic transaction; unique `(userId, operation, keyHash)`.
- **Trace:** FR-008; BR-002/003/007/010; US-10; TC-001/006.

## 2.13. UC-10 — Create Expense

- **Preconditions:** Wallet active/owned; expense category hợp lệ; amount > 0.
- **Main Flow:** Validate; begin transaction; atomically kiểm tra/cập nhật concurrency guard của wallet; xác định balance; theo `[Cần chốt CD-001]` reject nếu resulting balance âm (mặc định); create posted expense; append negative ledger; audit/idempotency; commit.
- **Alternative:** Budget exceeded không tự chặn expense nếu ví đủ số dư (mặc định CD-012); budget status cập nhật khi truy vấn hoặc recompute.
- **Exception:** Insufficient balance → `409 INSUFFICIENT_FUNDS`; archived wallet/category → `409`.
- **Postconditions:** Đúng một negative ledger entry; balance giảm; expense được tính vào budget phù hợp.
- **Rollback/idempotency:** Tất cả trong cùng transaction; retry cùng key trả kết quả cũ.
- **Trace:** FR-009; BR-002/004/007/008/010; US-03; TC-001/002/006/011.

## 2.14. UC-11 — Transfer

- **Preconditions:** Hai wallet active, khác nhau, cùng owner, cùng currency; amount > 0; source đủ balance theo CD-001.
- **Main Flow:** Validate ownership và currency; start DB transaction; claim idempotency; lock/CAS wallet versions theo thứ tự ID ổn định; verify source balance; create transfer transaction; append source `-amount` and destination `+amount`; audit; persist idempotency response; commit.
- **Alternative:** Same wallet, cross-owner, currency mismatch, archived wallet → reject.
- **Exception:** Bất kỳ insert/update nào thất bại → abort; tuyệt đối không để một ledger entry tồn tại riêng lẻ.
- **Postconditions:** Hai entries đối dấu; tổng tài sản cùng currency không đổi.
- **Rollback/idempotency:** MongoDB ACID transaction; unique idempotency key; retries do transient transaction error theo bounded retry.
- **Trace:** FR-010; BR-005/006/007/010; US-04; TC-003/004/006/011.

## 2.15. UC-12 — Adjust Balance

- **Preconditions:** Wallet active/owned; `actualBalanceMinor` là integer string hợp lệ; reason bắt buộc.
- **Main Flow:** Đọc balance theo Ledger; tính `delta = actual - current`; nếu delta=0 trả no-op theo policy; kiểm tra CD-016; create adjust transaction; append ledger entry delta (không overwrite); create mandatory audit log; commit.
- **Alternative:** Delta âm nhưng resulting balance không âm → chấp nhận; delta 0 → trả no-op không tạo ledger.
- **Exception:** Audit insert fail → rollback tài chính.
- **Postconditions:** Balance mới bằng actual balance; lịch sử cũ còn nguyên.
- **Rollback/idempotency:** Transaction + ledger + audit + idempotency cùng session.
- **Trace:** FR-011; BR-007/009/010; US-11; PRD-TR-010/011; CD-016/017.

## 2.16. UC-13 — Edit Transaction

- **Preconditions:** Transaction thuộc user, status `posted`, chưa reversed; payload mới hợp lệ; `expectedVersion` khớp.
- **Main Flow:** Load transaction owner-scoped; validate current state/version; start DB transaction; append reversal entries đối với mọi ledger entry cũ; validate impact mới; create replacement transaction/entries hoặc lưu revision link; mark original as superseded/reversed theo schema quyết định; create audit diff; commit.
- **Alternative:** Edit metadata-only vẫn phải audit và version increment; financial edit tạo compensating entries rồi replacement entries.
- **Exception:** Nếu replacement validation/insert/audit fail → rollback cả reversal entries; concurrent version mismatch → 409.
- **Postconditions:** Ledger cũ bất biến; lịch sử chỉnh sửa truy vết được; balance phản ánh impact mới.
- **Rollback/idempotency:** Atomic; bắt buộc Idempotency-Key; optimistic concurrency.
- **Trace:** FR-011; BR-009/010/012; US-11; TC-008; CD-017/018.

## 2.17. UC-14 — Reverse Transaction

- **Preconditions:** Transaction owner-scoped, status `posted`, chưa reversed.
- **Main Flow:** Load transaction + entries; start transaction; CAS status/version; append inverse ledger entry cho từng entry gốc; tạo reversal transaction liên kết `reversalOfTransactionId`; cập nhật original status/reversedAt; audit; commit.
- **Alternative:** Transfer phải tạo đủ hai reversal entries. Expense reversal giảm budget spent tương ứng.
- **Exception:** Already reversed → 409 (hoặc idempotent replay nếu cùng key); audit failure → rollback.
- **Postconditions:** Original transaction giữ lại; net ledger effect của cặp original/reversal bằng 0.
- **Rollback/idempotency:** Atomic + Idempotency-Key; unique constraint chỉ một reversal hợp lệ cho original.
- **Trace:** FR-011; BR-009/010/012; US-11; TC-007/008.

## 2.18. UC-15 — Search / Filter Transactions

- **Preconditions:** Authenticated user.
- **Main Flow:** Query list với cursor/page, type/status/wallet/category/date filters; backend áp owner scope; sort ổn định `occurredAt desc, _id desc`; trả page và cursor.
- **Alternative:** Không có kết quả → items=[]; date range theo timezone `[from,to)`.
- **Exception:** Invalid cursor/filter → 422.
- **Postconditions:** Không lộ dữ liệu người khác; không mutate data.
- **Rollback/idempotency:** Read-only; không cần Idempotency-Key.
- **Trace:** FR-011; BR-006/011; US-11.

## 2.19. UC-16 — Manage Budget

- **Preconditions:** Category expense thuộc user; amount > 0; date range hợp lệ.
- **Main Flow:** Create/update budget; validate overlap; calculate spent from valid expense transactions/ledger; calculate remaining and usage; return status.
- **Alternative:** Overlap cùng user/category reject theo mặc định CD-002; budget exceeded chỉ hiển thị trạng thái, không tự block transaction (CD-012).
- **Exception:** Category income/foreign owner → reject.
- **Postconditions:** Budget scope user/category/period; spent loại trừ income, transfer và reversed expense.
- **Rollback/idempotency:** Single-document update với version; create có thể idempotent.
- **Trace:** FR-012/013; BR-008; US-05; CD-002/011/012.

## 2.20. UC-17 — View Dashboard

- **Preconditions:** Authenticated user.
- **Main Flow:** Resolve date range/timezone; aggregate valid income/expense; read current balances of active wallets; compute net cash flow; category summary; return zero values nếu empty.
- **Alternative:** Empty dataset → totals zero, arrays empty.
- **Exception:** Invalid range/timezone → 422.
- **Postconditions:** Read-only; numbers consistent with ledger and valid transaction states.
- **Rollback/idempotency:** Read-only; cache (nếu bổ sung) không phải source of truth.
- **Trace:** FR-014; BR-007/011; US-06.

## 2.21. UC-18 — View Reports

- **Preconditions:** Authenticated user; `from < to`; timezone IANA hợp lệ.
- **Main Flow:** Convert local date boundaries to UTC; query `[fromUtc,toUtc)`; owner scope; include valid income/expense only; exclude transfer and reversed effects; group expense by category; calculate totals/net/share.
- **Alternative:** No records → zero totals; archived category vẫn hiển thị trong lịch sử.
- **Exception:** Invalid date/timezone → 422.
- **Postconditions:** Report totals reconcile with source transaction/ledger entries.
- **Rollback/idempotency:** Read-only; no ledger mutation.
- **Trace:** FR-015/016; BR-003/004/008/011/012; US-07; TC-009/010.

---

# 3. Behavioral Diagrams (Mermaid)

## 3.1. Activity — Register / Verify

```mermaid
flowchart TD
    A([Start]) --> B[Submit email, password, name]
    B --> C[Validate and normalize email]
    C --> D{Valid and unique?}
    D -- No --> E[Return validation/conflict]
    D -- Yes --> F[Argon2id hash password]
    F --> G[Create pending user + hashed verification token]
    G --> H[Send verification email]
    H --> I{Email request accepted?}
    I -- No --> J[Keep pending; expose resend path]
    I -- Yes --> K[User opens verification link]
    K --> L[Hash token and validate expiry/unused]
    L --> M{Token valid?}
    M -- No --> N[Return invalid/expired]
    M -- Yes --> O[Atomic consume token + activate user]
    O --> P([Verified])
```

## 3.2. Sequence — Register / Verify

```mermaid
sequenceDiagram
    actor U as User
    participant FE as React
    participant API as Express
    participant AS as AuthService
    participant DB as MongoDB RS
    participant EP as Email Provider
    U->>FE: Submit registration
    FE->>API: POST /api/v1/auth/register
    API->>AS: validate + normalize
    AS->>DB: unique email check / create pending user
    AS->>AS: Argon2id + generate raw token
    AS->>DB: store token hash + expiry
    AS->>EP: send verification link
    API-->>FE: 201 registration accepted
    U->>FE: Submit verification token
    FE->>API: POST /api/v1/auth/verify-email
    API->>AS: verify(token)
    AS->>DB: transaction: consume token + activate user
    DB-->>AS: commit
    API-->>FE: 200 verified
```

## 3.3. Activity — Refresh Rotation + Reuse Detection

```mermaid
flowchart TD
    A([Refresh request]) --> B[Read HttpOnly cookie]
    B --> C[Hash token]
    C --> D[Find token record]
    D --> E{Found?}
    E -- No --> X[401 invalid refresh]
    E -- Yes --> F{Expired?}
    F -- Yes --> X
    F -- No --> G{Status active?}
    G -- No, rotated/revoked --> H[Detect reuse]
    H --> I[Revoke token family/session]
    I --> X
    G -- Yes --> J[CAS active -> rotated]
    J --> K{CAS succeeded?}
    K -- No --> H
    K -- Yes --> L[Create successor hash in same DB transaction]
    L --> M[Issue access JWT + set new cookie]
    M --> N([Success])
```

## 3.4. Sequence — Refresh Token Rotation

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Browser
    participant API as Express
    participant AS as AuthService
    participant DB as MongoDB RS
    U->>FE: Continue session
    FE->>API: POST /api/v1/auth/refresh + cookie
    API->>AS: refresh(rawToken)
    AS->>AS: hash(rawToken)
    AS->>DB: lookup tokenHash
    alt Active and not expired
        AS->>DB: begin transaction
        AS->>DB: CAS status active -> rotated
        AS->>DB: insert successor tokenHash/familyId
        AS->>DB: commit
        AS-->>API: new access + raw refresh token
        API-->>FE: 200 + Set-Cookie
    else Rotated/revoked token reused
        AS->>DB: revoke family/session
        API-->>FE: 401 SESSION_REVOKED
    else Expired/unknown
        API-->>FE: 401 INVALID_REFRESH_TOKEN
    end
```

## 3.5. Activity — Create Expense / Transfer

```mermaid
flowchart TD
    A([Submit financial command]) --> B[Validate schema and Idempotency-Key]
    B --> C[Resolve owner-scoped wallets/category]
    C --> D{Resources valid and active?}
    D -- No --> X[Reject]
    D -- Yes --> E[Begin MongoDB transaction]
    E --> F[Claim idempotency key]
    F --> G{Already completed?}
    G -- Yes --> H[Return stored response]
    G -- No --> I[CAS wallet version / compute balance]
    I --> J{Funds and policy valid?}
    J -- No --> R[Abort transaction]
    J -- Yes --> K[Create Transaction]
    K --> L{Expense or Transfer?}
    L -- Expense --> M[Append one negative LedgerEntry]
    L -- Transfer --> N[Append source negative + destination positive]
    M --> O[Write Audit / idempotency result]
    N --> O
    O --> P[Commit]
    P --> Q([Return success])
    R --> X
```

## 3.6. Sequence — Create Expense / Transfer

```mermaid
sequenceDiagram
    actor U as User
    participant API as Express
    participant TS as TransactionService
    participant WR as WalletRepository
    participant TR as TransactionRepository
    participant LR as LedgerRepository
    participant DB as MongoDB RS
    U->>API: POST transaction + Idempotency-Key
    API->>TS: execute(command, userId)
    TS->>DB: startSession / withTransaction
    TS->>WR: find owned active wallet(s), session
    TS->>TS: validate amount/currency/funds
    TS->>TR: create posted transaction
    alt Expense
        TS->>LR: append -amount entry
    else Transfer
        TS->>LR: append source -amount
        TS->>LR: append destination +amount
    end
    TS->>DB: persist idempotency response + audit
    TS->>DB: commit
    DB-->>API: committed result
    API-->>U: 201 financial transaction
    Note over TS,DB: Any failure before commit aborts all writes.
```

## 3.7. Sequence — Edit / Reverse

```mermaid
sequenceDiagram
    actor U as User
    participant API as Express
    participant TS as TransactionService
    participant DB as MongoDB RS
    U->>API: PATCH transaction / POST reverse
    API->>TS: command + userId + key + expectedVersion
    TS->>DB: begin transaction
    TS->>DB: find transaction by _id + userId
    TS->>DB: CAS status/version
    alt Edit
        TS->>DB: append inverse entries for old effect
        TS->>DB: validate replacement effect
        TS->>DB: create replacement transaction + entries
        TS->>DB: insert audit diff
    else Reverse
        TS->>DB: ensure not already reversed
        TS->>DB: create reversal transaction
        TS->>DB: append inverse entry/entries
        TS->>DB: mark original reversed
        TS->>DB: insert audit event
    end
    alt All writes succeed
        TS->>DB: commit
        API-->>U: success
    else Any write fails
        TS->>DB: abort
        API-->>U: error; original ledger unchanged
    end
```

## 3.8. Sequence — Report theo timezone `[from,to)`

```mermaid
sequenceDiagram
    actor U as User
    participant FE as React
    participant API as Express
    participant RS as ReportService
    participant DB as MongoDB RS
    U->>FE: Select local date range
    FE->>API: GET /reports/cash-flow?from=...&to=...&timezone=...
    API->>RS: validate dates/timezone
    RS->>RS: Convert local boundaries to UTC
    RS->>RS: Build [fromUtc, toUtc)
    RS->>DB: owner-scoped aggregation
    DB-->>RS: valid transaction/ledger rows
    RS->>RS: Exclude reversed/transfer effects
    RS->>RS: Aggregate income, expense, categories
    RS-->>API: report DTO (amountMinor strings)
    API-->>FE: 200 report
    FE-->>U: Render report
```

---

# 4. Data Model, MongoDB Schema & Index Design

## 4.1. Logical ERD

```mermaid
erDiagram
    USERS ||--o{ REFRESH_TOKENS : owns
    USERS ||--o{ WALLETS : owns
    USERS ||--o{ CATEGORIES : owns
    USERS ||--o{ TRANSACTIONS : creates
    USERS ||--o{ BUDGETS : owns
    USERS ||--o{ AUDIT_LOGS : generates
    TRANSACTIONS ||--|{ LEDGER_ENTRIES : posts
    WALLETS ||--o{ LEDGER_ENTRIES : receives
    CATEGORIES ||--o{ TRANSACTIONS : classifies
    CATEGORIES ||--o{ BUDGETS : scopes
    TRANSACTIONS ||--o| TRANSACTIONS : reversed_by
```

## 4.2. Data type conventions

| Logical type | MongoDB representation | JSON representation |
|---|---|---|
| Identifier | `ObjectId` | string |
| Money minor units | BSON `Long` (provisional) | decimal string |
| Timestamp | BSON `Date` UTC | ISO-8601 UTC string |
| Version | BSON int32 | integer |
| Enum | string + schema enum | string |
| Token secret | SHA-256/HMAC hash string | never returned |
| Optional note | string | string/null |

**DATA-001:** Không lưu tiền bằng BSON double.  
**DATA-002:** Mọi phép cộng/trừ amount thực hiện bằng integer/BigInt.  
**DATA-003:** MongoDB Long phải được serialize qua driver an toàn; không chuyển qua JS Number.  
**DATA-004:** Mọi collection có `createdAt`; mutable documents có `updatedAt` và `version`.

## 4.3. `users`

```javascript
{
  _id: ObjectId,
  email: String,                 // normalized lowercase
  passwordHash: String,          // Argon2id
  name: String,
  role: "user" | "admin",
  status: "pending_verification" | "active" | "disabled" | "locked",
  emailVerifiedAt: Date | null,
  defaultCurrency: "VND",        // [Cần chốt CD-013]
  timezone: "Asia/Ho_Chi_Minh",
  locale: String,
  version: Number,
  createdAt: Date,
  updatedAt: Date
}
```

Indexes:
- `UNIQUE { email: 1 }` (normalized).
- `{ status: 1, createdAt: -1 }` chỉ khi có admin operational query.
- Không index passwordHash.

## 4.4. `refreshTokens`

```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  tokenHash: String,
  familyId: ObjectId,
  status: "active" | "rotated" | "revoked" | "expired",
  replacedByTokenId: ObjectId | null,
  expiresAt: Date,
  rotatedAt: Date | null,
  revokedAt: Date | null,
  revokeReason: String | null,
  userAgentHash: String | null,
  createdAt: Date,
  updatedAt: Date
}
```

Indexes:
- `UNIQUE { tokenHash: 1 }`.
- `{ userId: 1, familyId: 1, status: 1 }`.
- `{ expiresAt: 1 }` TTL có thể dùng dọn token hết hạn, nhưng TTL deletion không thay thế logic expiry/reuse.
- `[Cần chốt]` TTL cleanup phải giữ token rotated/revoked đủ lâu để phát hiện reuse; không TTL xóa ngay sau rotation. Đề xuất giữ tối thiểu đến hết family expiry + security retention.

## 4.5. `wallets`

```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  name: String,
  type: "cash" | "bank" | "e_wallet",
  currency: "VND",
  openingBalanceMinor: Long,
  status: "active" | "archived",
  balanceVersion: Number,
  version: Number,
  createdAt: Date,
  updatedAt: Date,
  archivedAt: Date | null
}
```

Indexes:
- `{ userId: 1, status: 1, createdAt: -1 }`.
- `{ userId: 1, _id: 1 }`.
- Không unique wallet name trừ khi product policy bổ sung.
- Opening balance được ghi nhận một lần như opening ledger entry hoặc immutable opening record; chọn một mô hình thống nhất ở ERD. Khuyến nghị ledger entry loại `opening_balance` để công thức balance có một nguồn thống nhất.

## 4.6. `categories`

```javascript
{
  _id: ObjectId,
  userId: ObjectId | null,       // null = system default
  name: String,
  normalizedName: String,
  type: "income" | "expense",
  icon: String | null,
  isDefault: Boolean,
  status: "active" | "archived",
  version: Number,
  createdAt: Date,
  updatedAt: Date,
  archivedAt: Date | null
}
```

Indexes:
- Partial unique `{ userId: 1, type: 1, normalizedName: 1 }` for custom categories where `userId` exists.
- `{ userId: 1, type: 1, status: 1, name: 1 }`.
- System default uniqueness handled separately (seeded IDs/unique policy).

## 4.7. `transactions`

```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  type: "income" | "expense" | "transfer" | "adjust" | "reverse",
  status: "posted" | "reversed",
  walletId: ObjectId | null,          // income/expense/adjust
  sourceWalletId: ObjectId | null,    // transfer
  destinationWalletId: ObjectId | null,
  categoryId: ObjectId | null,        // income/expense only
  amountMinor: Long,                  // positive magnitude for ordinary transaction
  currency: "VND",
  occurredAt: Date,
  description: String,
  note: String | null,
  reason: String | null,              // mandatory for adjust
  reversalOfTransactionId: ObjectId | null,
  reversedByTransactionId: ObjectId | null,
  replacesTransactionId: ObjectId | null,
  replacedByTransactionId: ObjectId | null,
  version: Number,
  createdAt: Date,
  updatedAt: Date,
  reversedAt: Date | null
}
```

Indexes:
- `{ userId: 1, occurredAt: -1, _id: -1 }`.
- `{ userId: 1, type: 1, occurredAt: -1 }`.
- `{ userId: 1, walletId: 1, occurredAt: -1 }`.
- `{ userId: 1, categoryId: 1, occurredAt: -1 }`.
- Unique partial `{ userId: 1, reversalOfTransactionId: 1 }` where `reversalOfTransactionId` exists, nếu mô hình một reversal record cho mỗi original.
- Không physical delete. `status=reversed` và quan hệ reversal/replacement giữ audit trail.

## 4.8. `ledgerEntries`

```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  transactionId: ObjectId,
  walletId: ObjectId,
  entryType: "opening_balance" | "income" | "expense" |
             "transfer_out" | "transfer_in" | "adjustment" | "reversal",
  amountMinor: Long,              // signed
  currency: "VND",
  occurredAt: Date,
  reversesLedgerEntryId: ObjectId | null,
  createdAt: Date
}
```

Indexes:
- `{ userId: 1, walletId: 1, occurredAt: 1, _id: 1 }` phục vụ balance/history.
- `{ userId: 1, transactionId: 1 }`.
- `{ transactionId: 1, walletId: 1 }`.
- Unique partial `{ reversesLedgerEntryId: 1 }` nếu mỗi entry chỉ được đảo một lần.
- **Append-only:** model middleware và DB role không cấp update/delete; application chỉ insert/find.

## 4.9. `budgets`

```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  categoryId: ObjectId,
  amountMinor: Long,
  currency: "VND",
  period: "monthly" | "custom",
  startDate: Date,
  endDate: Date,                  // exclusive boundary
  status: "active" | "archived",
  version: Number,
  createdAt: Date,
  updatedAt: Date
}
```

Indexes:
- `{ userId: 1, categoryId: 1, startDate: 1, endDate: 1 }`.
- Overlap không thể bảo đảm chỉ bằng unique index thông thường; kiểm tra trong transaction và dùng serialization/guard strategy cho cùng user/category.
- Spent là derived value; không lưu làm source of truth. Có thể cache sau này nhưng phải rebuild từ ledger.

## 4.10. `auditLogs`

```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  actorId: ObjectId,
  actorRole: "user" | "admin" | "system",
  action: String,
  resourceType: String,
  resourceId: ObjectId,
  correlationId: String,
  before: Object | null,         // allow-listed, redacted
  after: Object | null,
  metadata: Object | null,
  createdAt: Date
}
```

Indexes:
- `{ userId: 1, createdAt: -1 }`.
- `{ resourceType: 1, resourceId: 1, createdAt: -1 }`.
- `{ correlationId: 1 }`.
- Không ghi password, raw token, OTP, cookie, Authorization header hoặc dữ liệu nhạy cảm không cần thiết.

## 4.11. `idempotencyRecords` (collection hỗ trợ)

```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  operation: String,
  keyHash: String,
  requestHash: String,
  status: "processing" | "completed",
  resourceType: String | null,
  resourceId: ObjectId | null,
  responseStatus: Number | null,
  responseBody: Object | null,
  expiresAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

Indexes:
- `UNIQUE { userId: 1, operation: 1, keyHash: 1 }`.
- TTL `{ expiresAt: 1 }`.
- `[Cần chốt CD-014]` default đề xuất 24 giờ; TTL chỉ là cửa sổ replay protection. Unique business references và trạng thái transaction vẫn phải ngăn duplicate lâu dài.
- Key lưu hash, không lưu raw key; requestHash chống reuse cùng key với payload khác.

## 4.12. Concurrency / Optimistic Locking

- `version` tăng 1 sau mỗi update mutable document.
- Update filter phải chứa `{_id, userId, version: expectedVersion}`; matchedCount=0 → `409 VERSION_CONFLICT`.
- Wallet balance race: không chỉ read balance rồi write; thực hiện transaction với CAS trên `balanceVersion` hoặc guard document, sau đó tính lại balance trong transaction.
- Với nhiều wallet trong transfer, lock/CAS theo thứ tự ObjectId ổn định để giảm deadlock/write conflict.
- Edit/Reverse dùng CAS trên transaction status/version và unique reversal relationship.
- Ledger Entry không update; concurrency chỉ kiểm soát các aggregate/parent documents.

## 4.13. Data integrity validation

- Transaction `amountMinor > 0` (magnitude); Ledger signed amount có thể âm/dương nhưng không bằng 0, ngoại lệ opening zero nếu product cho phép.
- Transfer có đúng source/destination khác nhau và hai ledger entries.
- Income/Expense có đúng một wallet và category phù hợp.
- Adjust có reason và một ledger delta.
- Reverse phải tham chiếu original transaction và tạo inverse entries.
- Mọi `userId`, `walletId`, `categoryId`, `transactionId` phải cùng owner; validation tại service, không dựa riêng client.
- `currency` của transaction phải khớp wallet(s); MVP chỉ VND theo CD-013.

---

# 5. API Specification & Error Handling

## 5.1. API conventions

- Base path: `/api/v1` (`API-001`).
- HTTPS bắt buộc.
- Auth: `Authorization: Bearer <accessToken>` cho API private (`API-002`).
- Refresh token: cookie HttpOnly, Secure, SameSite phù hợp; không nhận refresh token trong JSON body.
- Financial write: `Idempotency-Key: <opaque-client-key>` (`API-003`).
- `Content-Type: application/json`.
- `X-Request-Id` do server tạo/propagate để correlation; không dùng làm authorization.
- API amount: string decimal, ví dụ `"1500000"` (`API-005`).
- List endpoint có pagination (`API-008`).
- Date range: ISO date local + IANA timezone; server convert UTC half-open (`API-009`).
- Không expose Ledger mutation endpoint (`API-010`).

## 5.2. Pagination

Khuyến nghị cursor pagination:
```json
{
  "data": [],
  "meta": {
    "nextCursor": "opaque-or-null",
    "hasMore": false,
    "limit": 20
  }
}
```
- Default page size: 20 theo PLAN proposal; max page size cấu hình, chưa gắn SLA.
- Stable sort bắt buộc; cursor ký/opaque và bind vào user/filter.
- Không dùng client-supplied Mongo query operators.

## 5.3. Success envelope

```json
{
  "data": {
    "id": "65f000000000000000000001",
    "amountMinor": "1500000",
    "currency": "VND"
  },
  "meta": {
    "requestId": "req_01..."
  }
}
```

## 5.4. Error envelope

```json
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Số dư ví không đủ để thực hiện giao dịch.",
    "details": [
      { "field": "amountMinor", "reason": "exceeds_available_balance" }
    ]
  },
  "meta": {
    "requestId": "req_01..."
  }
}
```

Không trả stack trace, Mongo error, query, secret hoặc internal path ra client.

## 5.5. Error catalog

| HTTP | Error code | Ý nghĩa |
|---:|---|---|
| 400 | `BAD_REQUEST` | JSON/body/query không hợp lệ về cú pháp |
| 401 | `UNAUTHENTICATED` | Thiếu/sai/hết hạn access token |
| 401 | `INVALID_REFRESH_TOKEN` | Refresh token không hợp lệ/hết hạn |
| 401 | `SESSION_REVOKED` | Reuse detection đã thu hồi session |
| 403 | `FORBIDDEN` | Không đủ quyền chức năng |
| 403 | `EMAIL_NOT_VERIFIED` | Email chưa xác minh |
| 404 | `RESOURCE_NOT_FOUND` | Không tồn tại hoặc không thuộc owner |
| 409 | `EMAIL_ALREADY_EXISTS` | Email trùng |
| 409 | `INSUFFICIENT_FUNDS` | Không đủ số dư theo policy |
| 409 | `IDEMPOTENCY_KEY_REUSED` | Key cũ dùng với payload khác |
| 409 | `VERSION_CONFLICT` | Optimistic concurrency conflict |
| 409 | `TRANSACTION_ALREADY_REVERSED` | Đã reverse |
| 409 | `BUDGET_PERIOD_OVERLAP` | Budget overlap bị policy cấm |
| 422 | `VALIDATION_ERROR` | Business/input validation fail |
| 429 | `RATE_LIMITED` | Vượt rate limit |
| 500 | `INTERNAL_ERROR` | Lỗi không dự kiến |
| 503 | `DEPENDENCY_UNAVAILABLE` | DB/email dependency tạm unavailable |

## 5.6. Endpoint inventory

| Method | Endpoint | Auth | Idempotency | FR |
|---|---|---|---|---|
| POST | `/auth/register` | Public | Optional | FR-001 |
| POST | `/auth/verify-email` | Public | Token single-use | FR-003 |
| POST | `/auth/login` | Public | No | FR-002 |
| POST | `/auth/refresh` | Cookie | Rotation | FR-002 |
| POST | `/auth/logout` | Cookie/Access | Idempotent revoke | FR-002 |
| POST | `/auth/forgot-password` | Public | Rate limited | FR-003 |
| POST | `/auth/reset-password` | Public | Token single-use | FR-003 |
| GET/PATCH | `/users/me` | Bearer | Version | FR-004 |
| GET/POST | `/wallets` | Bearer | POST recommended | FR-005/006 |
| GET/PATCH | `/wallets/{walletId}` | Bearer | Version | FR-005/006 |
| POST | `/wallets/{walletId}/archive` | Bearer | Optional | FR-005 |
| GET/POST | `/categories` | Bearer | POST recommended | FR-007 |
| GET/PATCH | `/categories/{categoryId}` | Bearer | Version | FR-007 |
| POST | `/categories/{categoryId}/archive` | Bearer | Optional | FR-007 |
| GET/POST | `/transactions` | Bearer | POST required | FR-008/009/011 |
| GET/PATCH | `/transactions/{transactionId}` | Bearer | PATCH required | FR-011 |
| POST | `/transactions/transfers` | Bearer | Required | FR-010 |
| POST | `/transactions/{transactionId}/reverse` | Bearer | Required | FR-011 |
| POST | `/transactions/adjustments` | Bearer | Required | FR-011 |
| GET/POST | `/budgets` | Bearer | POST recommended | FR-012/013 |
| GET/PATCH | `/budgets/{budgetId}` | Bearer | Version | FR-012/013 |
| GET | `/dashboard/summary` | Bearer | No | FR-014 |
| GET | `/reports/cash-flow` | Bearer | No | FR-015 |
| GET | `/reports/categories` | Bearer | No | FR-016 |

## 5.7. Request / response contracts

### Register

`POST /api/v1/auth/register`
```json
{
  "email": "user@example.com",
  "password": "Strong-password",
  "name": "Nguyen Van A"
}
```
`201`
```json
{
  "data": {
    "message": "Nếu thông tin hợp lệ, hướng dẫn xác minh sẽ được gửi đến email.",
    "status": "pending_verification"
  }
}
```

### Login

`POST /api/v1/auth/login`
```json
{ "email": "user@example.com", "password": "Strong-password" }
```
`200` (refresh token chỉ qua Set-Cookie)
```json
{
  "data": {
    "accessToken": "<short-lived-jwt>",
    "tokenType": "Bearer",
    "expiresIn": 900,
    "user": { "id": "65f...", "name": "Nguyen Van A", "email": "user@example.com" }
  }
}
```
`expiresIn=900` là giả định theo CD-003, chưa được phê duyệt.

### Create Expense

`POST /api/v1/transactions`
Headers: `Authorization`, `Idempotency-Key`
```json
{
  "type": "expense",
  "walletId": "65f000000000000000000010",
  "categoryId": "65f000000000000000000020",
  "amountMinor": "125000",
  "currency": "VND",
  "occurredAt": "2026-12-31T12:30:00.000Z",
  "description": "Groceries",
  "note": null
}
```
`201`
```json
{
  "data": {
    "id": "65f000000000000000000030",
    "type": "expense",
    "status": "posted",
    "amountMinor": "125000",
    "currency": "VND",
    "ledgerEntries": [
      { "walletId": "65f000000000000000000010", "amountMinor": "-125000" }
    ],
    "version": 1
  }
}
```

### Create Transfer

`POST /api/v1/transactions/transfers`
```json
{
  "sourceWalletId": "65f000000000000000000010",
  "destinationWalletId": "65f000000000000000000011",
  "amountMinor": "500000",
  "currency": "VND",
  "occurredAt": "2026-12-31T12:30:00.000Z",
  "description": "Move to bank wallet"
}
```
`201`: response contains transaction ID and exactly two signed ledger effects. Ownership of both wallets is checked server-side.

### Reverse

`POST /api/v1/transactions/{transactionId}/reverse`
Headers: `Idempotency-Key`
```json
{ "reason": "Ghi nhận nhầm giao dịch" }
```
`200`
```json
{
  "data": {
    "originalTransactionId": "65f...",
    "reversalTransactionId": "65e...",
    "status": "reversed"
  }
}
```

### Report

`GET /api/v1/reports/cash-flow?from=2026-12-01&to=2027-01-01&timezone=Asia%2FHo_Chi_Minh`
```json
{
  "data": {
    "from": "2026-12-01",
    "to": "2027-01-01",
    "timezone": "Asia/Ho_Chi_Minh",
    "totalIncomeMinor": "25000000",
    "totalExpenseMinor": "12500000",
    "netCashFlowMinor": "12500000",
    "currency": "VND"
  }
}
```
`to` là exclusive date boundary.

## 5.8. Ownership / BOLA policy

- `API-OWN-001`: mọi detail/update/archive/reverse query dùng `{_id: resourceId, userId: req.user.id}`.
- `API-OWN-002`: nested references (wallet/category/source/destination) phải owner-check riêng.
- `API-OWN-003`: foreign resource trả 404, không xác nhận resource tồn tại.
- `API-OWN-004`: `userId`, role, balance, status, ledger entries không được tin từ client.
- `API-OWN-005`: Admin không có quyền đọc dữ liệu tài chính cá nhân nếu không có policy đặc quyền riêng, purpose limitation và audit.

## 5.9. OpenAPI 3.x skeleton

```yaml
openapi: 3.1.0
info:
  title: PFMS API
  version: 1.0.0
servers:
  - url: https://{host}/api/v1
    variables:
      host:
        default: api.example.com
security:
  - BearerAuth: []
paths:
  /transactions:
    post:
      operationId: createTransaction
      summary: Create income or expense
      parameters:
        - in: header
          name: Idempotency-Key
          required: true
          schema: { type: string, minLength: 16, maxLength: 128 }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTransactionRequest'
      responses:
        '201':
          description: Transaction posted
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TransactionResponse'
        '409':
          description: Conflict / insufficient funds / idempotency conflict
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '422':
          description: Validation error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
  /transactions/transfers:
    post:
      operationId: createTransfer
      parameters:
        - in: header
          name: Idempotency-Key
          required: true
          schema: { type: string, minLength: 16, maxLength: 128 }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTransferRequest'
      responses:
        '201': { description: Transfer committed }
        '409': { description: Insufficient funds or conflict }
  /transactions/{transactionId}/reverse:
    post:
      operationId: reverseTransaction
      parameters:
        - in: path
          name: transactionId
          required: true
          schema: { type: string }
        - in: header
          name: Idempotency-Key
          required: true
          schema: { type: string }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [reason]
              properties:
                reason: { type: string, minLength: 1, maxLength: 500 }
      responses:
        '200': { description: Reversal committed }
        '404': { description: Not found or not owned }
        '409': { description: Already reversed or version conflict }
  /reports/cash-flow:
    get:
      operationId: getCashFlowReport
      parameters:
        - in: query
          name: from
          required: true
          schema: { type: string, format: date }
        - in: query
          name: to
          required: true
          description: Exclusive local date boundary
          schema: { type: string, format: date }
        - in: query
          name: timezone
          required: true
          schema: { type: string, example: Asia/Ho_Chi_Minh }
      responses:
        '200': { description: Aggregated cash flow report }
        '422': { description: Invalid date range or timezone }
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    MoneyMinor:
      type: string
      pattern: '^-?[0-9]+$'
      description: Integer minor units serialized as decimal string.
    CreateTransactionRequest:
      type: object
      additionalProperties: false
      required: [type, walletId, categoryId, amountMinor, currency, occurredAt]
      properties:
        type: { type: string, enum: [income, expense] }
        walletId: { type: string }
        categoryId: { type: string }
        amountMinor: { $ref: '#/components/schemas/MoneyMinor' }
        currency: { type: string, enum: [VND] }
        occurredAt: { type: string, format: date-time }
        description: { type: string, maxLength: 200 }
        note: { type: [string, 'null'], maxLength: 1000 }
    CreateTransferRequest:
      type: object
      additionalProperties: false
      required: [sourceWalletId, destinationWalletId, amountMinor, currency, occurredAt]
      properties:
        sourceWalletId: { type: string }
        destinationWalletId: { type: string }
        amountMinor: { $ref: '#/components/schemas/MoneyMinor' }
        currency: { type: string, enum: [VND] }
        occurredAt: { type: string, format: date-time }
        description: { type: string, maxLength: 200 }
    TransactionResponse:
      type: object
      properties:
        data:
          type: object
          properties:
            id: { type: string }
            type: { type: string }
            status: { type: string }
            amountMinor: { $ref: '#/components/schemas/MoneyMinor' }
            currency: { type: string }
            version: { type: integer }
    ErrorResponse:
      type: object
      required: [error, meta]
      properties:
        error:
          type: object
          required: [code, message]
          properties:
            code: { type: string }
            message: { type: string }
            details: { type: array, items: { type: object } }
        meta:
          type: object
          properties:
            requestId: { type: string }
```

> OpenAPI trên là contract skeleton cho các endpoint tài chính trọng yếu. Trước khi codegen phải bổ sung schema/response đầy đủ cho toàn bộ endpoint inventory, cookie security, headers, pagination và mọi error response.

---

# 6. Security, NFR, Deployment & Traceability

## 6.1. Security specification

### 6.1.1. Authentication

| ID | Kiểm soát |
|---|---|
| SEC-AUTH-001 | Password hash Argon2id; cấu hình cost benchmark trên môi trường triển khai, không hardcode giả định hiệu năng. |
| SEC-AUTH-002 | Không lưu plaintext password, verification token, reset token hoặc refresh token. |
| SEC-AUTH-003 | Access JWT ngắn hạn; verify signature, issuer, audience, expiry, algorithm allow-list. |
| SEC-AUTH-004 | Refresh token random opaque, lưu hash, HttpOnly/Secure/SameSite cookie. |
| SEC-AUTH-005 | Rotation single-use; reuse detection revoke family/session. |
| SEC-AUTH-006 | Login/verify/forgot/reset/refresh có rate limit và generic responses chống enumeration. |
| SEC-AUTH-007 | `[Cần chốt CD-003]` Access TTL mặc định đề xuất 15 phút. |
| SEC-AUTH-008 | `[Cần chốt CD-004]` Refresh TTL mặc định đề xuất 7 ngày. |
| SEC-AUTH-009 | `[Cần chốt CD-005]` Bắt buộc email verification trước login. |

### 6.1.2. Cookie / CSRF / CORS

- Cookie refresh: `HttpOnly`, `Secure` trên production, `SameSite=Lax` hoặc `Strict` theo topology; `Path` giới hạn auth refresh/logout; không expose qua JavaScript.
- Với cookie-authenticated state-changing endpoints, kiểm tra CSRF token hoặc Origin/Referer strict allow-list + SameSite; không dựa duy nhất vào CORS.
- CORS allow-list exact frontend origins; không dùng `*` cùng credentials.
- Không lưu refresh token trong localStorage/sessionStorage.
- Access token lưu phía client theo threat model đã thống nhất; tránh persistent storage nếu không cần.

### 6.1.3. Authorization / OWASP API Security Top 10

| Nhóm | Kiểm soát PFMS |
|---|---|
| API1 BOLA | Owner scope mọi resource ID; negative tests A truy cập B. |
| API2 Broken Authentication | JWT verification, refresh rotation, brute-force limits, session revocation. |
| API3 Broken Object Property Level Authorization | DTO allow-list; không mass assignment `userId`, `role`, `status`, `balance`, `ledger`. |
| API4 Unrestricted Resource Consumption | Pagination cap, query timeout, payload size, rate limits. |
| API5 Broken Function Level Authorization | Role/permission middleware; admin-only operation tách rõ. |
| API6 Sensitive Business Flows | Idempotency, transaction atomicity, amount validation, velocity/rate limit. |
| API7 SSRF | MVP không có URL fetch do user điều khiển; nếu bổ sung email/webhook cần allow-list. |
| API8 Security Misconfiguration | Helmet, TLS, secure cookie, no debug stack, hardened Mongo network. |
| API9 Improper Inventory Management | Versioned `/api/v1`, document endpoint inventory, disable debug/legacy routes. |
| API10 Unsafe Consumption of APIs | Email provider timeout, validate provider response, do not trust external content. |

### 6.1.4. Input / NoSQL Injection

- Dùng Zod/Joi schema strict; `additionalProperties=false` logic tương đương.
- Reject object/array tại scalar fields; không nhận `$where`, `$gt`, `$regex` hoặc Mongo operator từ client.
- Không spread `req.body` trực tiếp vào Mongoose update.
- Build query từ allow-listed filters; sanitize sort fields.
- Validate ObjectId, date, enum, integer-string length/range.
- Output encode ở frontend; CSP phù hợp; tránh `dangerouslySetInnerHTML`.

### 6.1.5. Logging / Privacy

- Redact: `Authorization`, Cookie, Set-Cookie, password, passwordHash, token, tokenHash, OTP, reset/verification token.
- Log `requestId`, actor ID, operation, resource ID, outcome, duration; hạn chế nội dung giao dịch.
- Audit log nghiệp vụ tách khỏi diagnostic log.
- Không gửi dữ liệu tài chính cho AI/third-party trong MVP.
- Thu thập dữ liệu cá nhân tối thiểu (`NFR-007`).

### 6.1.6. Security verification checklist

- [ ] Threat model và data classification.
- [ ] OWASP ASVS 5.0.0 checklist được gắn requirement/evidence.
- [ ] OWASP API Security Top 10 review.
- [ ] BOLA tests cho wallet/category/transaction/budget/profile.
- [ ] CSRF tests cho refresh/logout và cookie-auth routes.
- [ ] NoSQL injection / mass assignment tests.
- [ ] Rate-limit tests cho auth endpoints.
- [ ] Refresh reuse/concurrent refresh tests.
- [ ] Secret/log redaction tests.
- [ ] Dependency audit, TLS/header review, secure configuration review.

## 6.2. Non-Functional Requirements

| ID | Yêu cầu kế thừa PRD | Đặc tả / Evidence |
|---|---|---|
| NFR-001 | Performance | API thông thường phản hồi nhanh trong tải được xác định; đo p50/p95/p99, chưa cam kết SLA. PLAN đề xuất read p95 ≤500ms, write p95 ≤800ms, dashboard p95 ≤1500ms; chỉ là target thử nghiệm, chưa xác nhận benchmark. |
| NFR-002 | Pagination/filter | List API hỗ trợ pagination/filter/sort allow-list; default page size 20 là đề xuất PLAN. |
| NFR-003 | HTTPS/TLS | Production chỉ phục vụ HTTPS; TLS config tại ingress/reverse proxy. |
| NFR-004 | Password hashing | Argon2id; tune theo benchmark thực tế. |
| NFR-005 | Backend authz | Authentication và authorization luôn ở backend; không tin UI state. |
| NFR-006 | Web/API security | XSS, CSRF, NoSQL injection, brute-force protections. |
| NFR-007 | Privacy | Data minimization, access limitation, retention policy. |
| NFR-008 | Integrity | ACID transaction; append-only ledger; reconciliation. |
| NFR-009 | Backup/recovery | Automated backup, encrypted, restore test; RPO/RTO chưa chốt. |
| NFR-010 | Scalability | Index, bounded queries, stateless app; không chuyển microservices trong MVP. |
| NFR-011 | Maintainability | Modular Monolith, testable services, lint/type/schema conventions. |
| NFR-012 | Compatibility | Responsive trên browser phổ biến; kiểm thử browser matrix. |
| NFR-013 | Usability | Tạo giao dịch rõ ràng, validation dễ hiểu, empty/error states. |
| NFR-014 | Observability | Structured logs, metrics, error monitoring, alerting. |

### NFR-009 open parameters

- `[Cần chốt CD-006]` RPO: chưa có giá trị được phê duyệt.
- `[Cần chốt CD-007]` RTO: chưa có giá trị được phê duyệt.
- `[Cần chốt CD-008]` Backup retention: đề xuất 30 ngày để thảo luận, chưa phê duyệt.
- Mặc định vận hành thảo luận: backup tự động hằng ngày, mã hóa, access-controlled, backup trước nâng cấp lớn, restore drill định kỳ.
- Không công bố RPO/RTO như cam kết production trước khi kiểm chứng công cụ, hạ tầng và quy trình.

## 6.3. MongoDB Replica Set / ACID Deployment

### 6.3.1. Topology

- MongoDB chạy Replica Set; standalone MongoDB không đáp ứng multi-document transaction production requirement.
- App kết nối qua replica set URI, bật TLS và authentication.
- Replica set member placement, voting, backup và failover policy phải phù hợp môi trường triển khai.
- Dùng `readPreference=primary` cho read-after-write financial flows; transaction write concern `majority` theo chính sách durability.
- Mongoose session truyền xuyên mọi repository operation trong financial transaction.
- Transaction scope ngắn; không gọi Email Provider trong transaction DB.

### 6.3.2. Transaction handling

- Dùng `session.withTransaction()` hoặc tương đương.
- Retry transient transaction errors có giới hạn; không retry business validation failure.
- `UnknownTransactionCommitResult`: retry commit theo driver guidance, không tự chạy lại business command như một request mới.
- Idempotency claim, transaction, ledger, audit và stored response cùng transaction khi có thể.
- Không thực hiện network call trong DB transaction.
- Reconciliation job/command đối chiếu wallet balance với ledger; nếu phát hiện lệch thì alert và không tự ghi đè Ledger.

### 6.3.3. Backup / Restore

1. Chọn phương án backup phù hợp MongoDB deployment (snapshot/managed backup hoặc `mongodump` có consistency strategy).
2. Mã hóa backup khi truyền và lưu.
3. Giới hạn quyền đọc backup; audit access.
4. Lưu bản backup trước migration/upgrade lớn.
5. Kiểm tra checksum và catalog backup.
6. Restore vào isolated environment; kiểm tra collection counts, indexes, referential consistency, ledger reconciliation và login/API smoke tests.
7. Ghi nhận restore evidence, thời gian thực tế và sai lệch so với RPO/RTO mục tiêu.
8. Không đánh dấu `TC-012` pass cho tới khi RPO/RTO được thống nhất.

## 6.4. Deployment architecture

```mermaid
flowchart TB
    B[Browser] --> TLS[HTTPS Reverse Proxy / TLS]
    TLS --> APP[Node.js Express Modular Monolith]
    APP --> DB[(MongoDB Replica Set)]
    APP --> EMAIL[Email Provider]
    APP --> OBS[Logs / Metrics / Error Monitoring]
    BK[Encrypted Backup Storage] <-->|Scheduled backup / restore| DB
```

### Environments

| Environment | Mục đích | Yêu cầu |
|---|---|---|
| Local | Developer | MongoDB replica set local/dev để test transaction; `.env` riêng. |
| Test/CI | Automated tests | Replica set-like topology; seeded isolated test data. |
| Staging | Production-like validation | TLS, secrets, email sandbox, restore drill. |
| Production | Real users | TLS, auth, monitoring, backup, access control, change management. |

### Configuration / secrets

- `NODE_ENV`, `PORT`, `MONGODB_URI`, `JWT_ACCESS_SECRET`/private key, token pepper, cookie config, email provider credentials, allowed origins.
- Secrets lấy từ secret manager/environment injection; không commit `.env`.
- Separate credentials per environment; least privilege DB role.
- Migration/seed default categories idempotent.
- CI gate: lint, unit, integration, API, security, migration checks.

## 6.5. Risk traceability

| Risk | Nội dung từ PRD | SRS controls | Gate |
|---|---|---|---|
| R01 | Sai số tiền tệ | INV-004/005, DATA-001–003, integer-string validation | P0 |
| R02 | Số dư không đồng nhất | Ledger source of truth, ACID, reconciliation | P0 |
| R03 | BOLA | owner-scoped repositories, 404 masking, security tests | P0 |
| R04 | Refresh token bị đánh cắp | hash, rotation, HttpOnly, reuse detection | P0 |
| R05 | Mongo transaction config sai | Replica Set, ACID integration tests | P0 |
| R06 | Duplicate retry | Idempotency-Key, unique index, request hash | P0 |
| R07 | Query chậm | Compound indexes, pagination, aggregation profiling | P0 |
| R08 | Scope creep | 8 P0 modules only; change request | P0 |
| R09 | OCR sai | Out-of-scope; Post-MVP | Post-MVP |
| R10 | AI classification sai | Out-of-scope; Post-MVP | Post-MVP |
| R11 | Data leakage through logs/AI | redaction, no AI data flow in MVP | P0 logs |
| R12 | Backup restore failure | backup + restore drill + TC-012 | P0 |
| R13 | FX breaks historical report | Multi-currency conversion out-of-scope | Post-MVP |
| R14 | Third-party dependency | Email timeout, bounded retry, monitoring | Email only in MVP |

## 6.6. Test case mapping (preserve original IDs)

| TC | Scenario | Expected result | SRS/UC/API |
|---|---|---|---|
| TC-001 | Create transaction with negative amount | Reject | UC-09/10; POST `/transactions`; INV-004 |
| TC-002 | Expense exceeds wallet balance | Follow approved negative balance policy; default reject | UC-10; CD-001 |
| TC-003 | Transfer between two wallets | Both balances update correctly | UC-11; POST `/transactions/transfers` |
| TC-004 | Transfer one DB operation fails | Full rollback | UC-11; INV-003 |
| TC-005 | User A accesses User B wallet | Denied / 404 | UC-07; API-OWN-001 |
| TC-006 | Same Idempotency-Key submitted twice | No duplicate transaction | UC-09/10/11; idempotencyRecords |
| TC-007 | Reverse transaction | Balance restored correctly | UC-14 |
| TC-008 | Edit posted transaction | Ledger + Audit history consistent | UC-13 |
| TC-009 | Transaction at date boundary | Report follows timezone | UC-18; `[from,to)` |
| TC-010 | Category report | Totals reconcile to ledger | UC-18 |
| TC-011 | Concurrent requests consume same balance | No race-condition overspend | UC-10/11; wallet CAS |
| TC-012 | Restore DB from backup | Meets approved RPO/RTO | DEP backup/restore; CD-006/007 |

## 6.7. Requirement Traceability Matrix — FR ↔ UC ↔ API ↔ Collection ↔ TC

| FR | UC | API | Collection(s) | TC |
|---|---|---|---|---|
| FR-001 | UC-01 | POST `/auth/register` | users, auditLogs | — (PRD marks TC-005* as supplemental mapping) |
| FR-002 | UC-03, UC-04 | login/logout/refresh | users, refreshTokens | — |
| FR-003 | UC-02, UC-05 | verify/forgot/reset | users, refreshTokens | — |
| FR-004 | UC-06 | GET/PATCH `/users/me` | users | — |
| FR-005 | UC-07 | `/wallets` CRUD/archive | wallets, ledgerEntries | TC-005 |
| FR-006 | UC-07 | GET `/wallets/{id}` / history | wallets, ledgerEntries | TC-007, TC-011 |
| FR-007 | UC-08 | `/categories` CRUD/archive | categories | — |
| FR-008 | UC-09 | POST `/transactions` income | transactions, ledgerEntries, idempotencyRecords | TC-001, TC-006 |
| FR-009 | UC-10 | POST `/transactions` expense | transactions, ledgerEntries, idempotencyRecords, wallets | TC-001, TC-002, TC-011 |
| FR-010 | UC-11 | POST `/transactions/transfers` | transactions, ledgerEntries, wallets, idempotencyRecords | TC-003, TC-004 |
| FR-011 | UC-12–UC-15 | adjustments, PATCH transaction, reverse, GET transactions | transactions, ledgerEntries, auditLogs, idempotencyRecords | TC-006, TC-007, TC-008 |
| FR-012 | UC-16 | POST/PATCH `/budgets` | budgets, categories | — |
| FR-013 | UC-16 | GET `/budgets` | budgets, transactions, ledgerEntries | — |
| FR-014 | UC-17 | GET `/dashboard/summary` | wallets, transactions, ledgerEntries | — |
| FR-015 | UC-18 | GET `/reports/cash-flow` | transactions, ledgerEntries | TC-009 |
| FR-016 | UC-18 | GET `/reports/categories` | transactions, ledgerEntries, categories | TC-010 |

`—` nghĩa là PRD không gán test case chuyên biệt gốc cho FR đó; không tự tạo lại mã TC gốc. Có thể bổ sung test case mới ở Test Plan bằng mã `SRS-TC-*`.

---

# 7. Open Decisions Impact Summary (CD-001–CD-020)

| CD | Quyết định chưa chốt | Phương án mặc định dùng trong thiết kế | Ảnh hưởng schema/API/logic |
|---|---|---|---|
| CD-001 | Negative Balance | `[Cần chốt]` Reject nếu balance sau giao dịch âm | wallet balance guard; transaction/transfer validation; `409 INSUFFICIENT_FUNDS`; TC-002/011 |
| CD-002 | Budget Overlap | `[Cần chốt]` Không overlap cùng user/category | budgets compound index + transactional overlap check; POST/PATCH budget |
| CD-003 | Access Token TTL | `[Cần chốt]` 15 phút | JWT `exp`, login/refresh response, auth middleware |
| CD-004 | Refresh Token TTL | `[Cần chốt]` 7 ngày | refreshTokens `expiresAt`, cookie max-age, TTL cleanup policy |
| CD-005 | Email Verification | `[Cần chốt]` Verify trước login | users status, register/verify/login behavior |
| CD-006 | RPO | `[Cần chốt]` Chưa gán số | backup schedule, oplog/PITR choice, TC-012 acceptance |
| CD-007 | RTO | `[Cần chốt]` Chưa gán số | deployment/restore runbook, failover, TC-012 acceptance |
| CD-008 | Backup Retention | `[Cần chốt]` 30 ngày để thảo luận | backup lifecycle/storage policy; chưa phải cam kết |
| CD-009 | Wallet Archive | `[Cần chốt]` Giữ số dư/history, chặn writes mới | wallets.status/archivedAt; transaction validation |
| CD-010 | Category Duplicate | `[Cần chốt]` Unique normalized name theo user/type | categories.normalizedName + partial unique index; create API 409 |
| CD-011 | Budget Warning | `[Cần chốt]` 80% | derived budget status; response fields; no extra collection |
| CD-012 | Budget Exceeded | `[Cần chốt]` Vẫn cho expense nếu wallet đủ tiền | transaction service không chặn theo budget; budget status exceeded |
| CD-013 | Currency MVP | `[Cần chốt]` VND only | enum/validator, wallet/category/transaction/budget currency |
| CD-014 | Idempotency TTL | `[Cần chốt]` 24 giờ | idempotencyRecords.expiresAt TTL; replay behavior |
| CD-015 | Transfer Currency | `[Cần chốt]` Hai ví cùng currency | transfer validator; same currency; MVP VND |
| CD-016 | Adjust Negative Balance | `[Cần chốt]` Không cho phép | adjustment service/balance guard |
| CD-017 | Audit Log Failure | `[Cần chốt]` Rollback financial operation | auditLogs insert cùng DB transaction; UC-12–14 |
| CD-018 | Concurrent Edit | `[Cần chốt]` Optimistic concurrency/version | transactions.version, wallets.version; `409 VERSION_CONFLICT` |
| CD-019 | Concurrent Refresh | `[Cần chốt]` Atomic rotation + reuse detection | refreshTokens family/status/CAS; UC-04 |
| CD-020 | Maximum Amount | `[Cần chốt]` Giới hạn theo BSON Long/BigInt và validation | money storage type, schema validators, API max digits, overflow tests |

**Decision gate:** CD-001, CD-006, CD-007, CD-017 là Critical. Không được coi SRS là baseline implementation-ready cuối cùng cho production cho đến khi các quyết định Critical được phê duyệt. CD-020 phải được chốt trước khi khóa kiểu dữ liệu tiền tệ và validation giới hạn.

---

# 8. Handoff Checklist sang ERD / OpenAPI / Implementation

## 8.1. ERD / Database Design

- [ ] Chốt money representation: BSON Long hay phương án khác; maximum amount CD-020.
- [ ] Chốt cách biểu diễn Opening Balance: opening ledger entry hay immutable opening field (khuyến nghị ledger entry).
- [ ] Chốt transaction/reversal/replacement relationship và cardinality.
- [ ] Chốt Transfer representation: một transaction, đúng hai ledger entries.
- [ ] Chốt Adjust schema, mandatory reason và zero-delta behavior.
- [ ] Chốt idempotency unique key, request hash, replay body, TTL CD-014.
- [ ] Chốt refresh token family retention và TTL cleanup.
- [ ] Thiết kế compound/partial/TTL indexes và explain-plan validation.
- [ ] Thiết kế ownership consistency và migration/seed strategy.
- [ ] Kiểm tra append-only enforcement bằng DB role + application layer.

## 8.2. OpenAPI 3.x

- [ ] Hoàn thiện toàn bộ request/response schema cho endpoint inventory.
- [ ] Chuẩn hóa cookie refresh, CSRF scheme, CORS và logout behavior.
- [ ] Chuẩn hóa pagination cursor, sorting/filter allow-list.
- [ ] Chuẩn hóa `amountMinor` string, max length/range sau CD-020.
- [ ] Định nghĩa đầy đủ error codes/status cho từng operation.
- [ ] Ghi rõ Idempotency-Key required/optional và replay semantics.
- [ ] Ghi rõ owner/BOLA behavior và 404 masking.
- [ ] Định nghĩa date/timezone input và exclusive `to`.
- [ ] Validate OpenAPI bằng linter; generate client/server types nếu phù hợp.

## 8.3. Technical Design / Implementation

- [ ] Tạo module boundaries và service/repository interfaces.
- [ ] Thiết kế Transaction Service duy nhất được phép ghi ledger.
- [ ] Implement BigInt-safe money utility và JSON serializer.
- [ ] Implement MongoDB Replica Set local/test/staging.
- [ ] Implement ACID transaction wrapper và transient retry policy.
- [ ] Implement idempotency middleware/service.
- [ ] Implement wallet CAS/balance guard và transaction version control.
- [ ] Implement refresh rotation/reuse detection.
- [ ] Implement audit log atomicity và redaction.
- [ ] Implement UTC/timezone conversion utility dùng IANA timezone.
- [ ] Implement report/budget aggregation và reconciliation tests.
- [ ] Unit, integration, API, E2E, security và concurrency tests.
- [ ] Restore drill và evidence cho TC-012.

## 8.4. Release Go / No-Go

Release chỉ Go khi:
- FR-001–FR-016 và BR-001–BR-012 được triển khai/kiểm thử.
- NFR-003–NFR-009 có evidence.
- Không có sai lệch balance/ledger.
- Transfer atomic, idempotency, BOLA, edit/reverse, timezone và concurrency tests pass.
- Backup restore thực hiện thành công.
- Audit log, monitoring và alerting hoạt động.
- Không còn lỗ hổng nghiêm trọng chưa xử lý.
- Các quyết định Critical được stakeholder phê duyệt.

No-Go nếu có bất kỳ lỗi release blocker nào nêu tại PRD §6.4.2.

---

# 9. Assumptions, Constraints & Open Items

1. SRS giữ nguyên phạm vi MVP P0 và không mở rộng sang Post-MVP.
2. `Admin` là actor hệ thống nhưng quyền truy cập dữ liệu tài chính người dùng không được mặc định cấp.
3. Email delivery là side effect ngoài MongoDB transaction; trạng thái pending cho phép resend, không rollback user chỉ vì provider tạm lỗi.
4. `amountMinor` API luôn string. BSON Long chỉ là phương án lưu trữ mặc định đề xuất, phụ thuộc CD-020.
5. Balance có thể tính từ ledger; nếu có cached balance, cache không phải source of truth và phải reconciliation được.
6. Report và Dashboard không dùng floating-point để cộng tiền; tỷ lệ phần trăm chỉ là derived display metric, không thay thế amount integer.
7. Ngưỡng budget 80%, budget overlap, negative balance, token TTL, backup RPO/RTO và retention đều là open decisions.
8. Tài liệu chưa phải Security Certification hay SLA; cần test và review trên deployment target.

---

# 10. Source Traceability & Version Control

## 10.1. Nguồn tham chiếu

- `PLAN.MD` v1.0 — Project Initiation / System Analysis Plan.
- `PRD_v1.MD` v1.0 — Product Requirements Document, MVP P0.

## 10.2. Version history

| Version | Date | Description |
|---|---|---|
| 1.0 | 31/12/2026 | Initial SRS draft derived from PRD v1.0 and PLAN.MD v1.0; includes UC, diagrams, MongoDB data model, API contract, security, deployment and traceability. |

## 10.3. Approval status

| Role | Responsibility | Status |
|---|---|---|
| Product Owner | Approve scope and open decisions | Pending |
| Business Analyst | Validate business rules and acceptance criteria | Pending |
| System Analyst / Architect | Validate system design and data integrity | Pending |
| Backend Developer | Review transaction, ledger, auth and API feasibility | Pending |
| Frontend Developer | Review client contracts and UX flows | Pending |
| QA Engineer | Review traceability and test coverage | Pending |
| DevOps / DBA | Review Replica Set, backup and recovery | Pending |

**End of Document — PFMS SRS v1.0 (Draft).**
