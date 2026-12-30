# **PRODUCT REQUIREMENTS DOCUMENT (PRD) v1.0**

## **Personal Finance Management System (PFMS)**

MVP – P0

Version 1.0

Draft for Review

| Thuộc tính         | Nội dung                           |
| ------------------ | ---------------------------------- |
| Tên dự án          | Personal Finance Management System |
| Tên tài liệu       | Product Requirements Document      |
| Phiên bản          | 1.0                                |
| Ngày lập           | 30/12/2026                         |
| Nền tảng           | Web Responsive                     |
| Công nghệ          | MERN Stack                         |
| Kiến trúc          | Modular Monolith                   |
| Database           | MongoDB                            |
| Phạm vi            | 8 module MVP – P0                  |
| Tài liệu nguồn     | PLAN.MD – Version 1.0              |
| Tài liệu tiếp theo | SRS v1.0                           |

**Nguyên tắc phát triển cốt lõi: Financial Data Integrity First.**

Tính chính xác, nhất quán và khả năng truy vết dữ liệu tài chính được ưu tiên hơn các tính năng nâng cao hoặc tối ưu giao diện.

Tài liệu này chuyển hóa Project Initiation Plan thành yêu cầu sản phẩm có thể kiểm thử và truy vết sang SRS, ERD, API Specification và Test Plan.

**Quy ước truy vết:**

- `FR-xxx`: Functional Requirement – giữ nguyên mã từ PLAN.MD.
- `BR-xxx`: Business Rule – giữ nguyên mã từ PLAN.MD.
- `NFR-xxx`: Non-Functional Requirement – giữ nguyên mã từ PLAN.MD.
- `US-xxx`: User Story.
- `AC-xxx`: Acceptance Criteria.
- `TC-xxx`: Test Case – giữ nguyên mã từ PLAN.MD.
- `Rxx`: Risk ID – giữ nguyên mã từ PLAN.MD.
- `PRD-xxx`: Yêu cầu chi tiết bổ sung trong PRD.
- `[Cần chốt]`: Nội dung chưa được quyết định chính thức trong PLAN.MD.

Nguồn yêu cầu và các mã gốc được bảo toàn từ PLAN.MD.&#x20;

PLAN.MD.txt



# **1. PRODUCT OVERVIEW & TRACEABILITY**

## **1.1. Product Vision**

PFMS là ứng dụng web quản lý tài chính cá nhân, giúp người dùng ghi nhận, quản lý và phân tích dòng tiền từ nhiều nguồn tài chính trên một nền tảng tập trung.

Sản phẩm cho phép:

1. Quản lý các ví tiền mặt, tài khoản ngân hàng và ví điện tử.
2. Ghi nhận thu nhập, chi tiêu và chuyển tiền nội bộ.
3. Quản lý danh mục thu – chi.
4. Thiết lập và theo dõi ngân sách.
5. Theo dõi tổng quan tài chính qua Dashboard.
6. Phân tích tình hình tài chính thông qua Reports.
7. Bảo vệ dữ liệu tài chính bằng cơ chế xác thực và phân quyền.

### **1.1.1. Product Goals**

| ID     | Mục tiêu           | Kết quả mong muốn                                     |
| ------ | ------------------ | ----------------------------------------------------- |
| PG-001 | Financial Tracking | Ghi nhận và quản lý đầy đủ dòng tiền cá nhân.         |
| PG-002 | Budget Control     | Kiểm soát chi tiêu theo danh mục và kỳ ngân sách.     |
| PG-003 | Financial Insights | Cung cấp báo cáo tài chính chính xác.                 |
| PG-004 | Data Security      | Đảm bảo quyền riêng tư và quyền sở hữu dữ liệu.       |
| PG-005 | Data Integrity     | Đảm bảo số dư và Ledger nhất quán.                    |
| PG-006 | Maintainability    | Phát triển theo Modular Monolith, thuận tiện mở rộng. |

## **1.2. Target Users & Personas**

### **Persona 01 – Basic User**

[College students are turning to AI for money advice — and many say it’s paying off](https://images.openai.com/static-rsc-4/-2gSZcwx_m3k3MOjVNspGrguEh0LwbAyKzZ5h3U7zn_iCJIPRAurE8lrwA_n5w1qs1Um_47hs2eLYBTl74m7kXiMoKi0pGXgkugShqO4oCjO61Hq2Q-d3pFatx11qwy7Ydz1dKEvF_jcvNnjRPgwHItvASUMC2lNK7hfC66OCMc?purpose=inline)

**Sinh viên / Người mới đi làm**

- Có thu nhập chưa ổn định.
- Sử dụng tiền mặt, ngân hàng và ví điện tử.
- Muốn ghi nhận chi tiêu hằng ngày.
- Quan tâm số dư và các khoản chi nhỏ.

**Primary Needs:** Ghi nhận giao dịch nhanh, quản lý ví và xem tổng chi tiêu.

### **Persona 02 – Regular User**

[Sếp tinh mắt nhận ra 3 “tướng” này ở nhân viên: Toàn cao thủ âm thầm, càng giữ càng phát tài](https://images.openai.com/static-rsc-4/VnEBIh0LJAujYan-7zMHKJzuGBJ__oaqPdsE-QgHypONjjgbpRdaPTt2i-L-TJEMxn46azXelSJAGBSrI1vUd1bKtqQPdxjBPrpibw-ZcRC4XrhaDzrME9euH3lVAiHvRxVF5Ql4rGs2P6fvBUKhhf-M_S97OyGU8CWOHSZ08HE?purpose=inline)

**Nhân viên văn phòng**

- Có thu nhập hằng tháng.
- Sử dụng nhiều tài khoản tài chính.
- Có các khoản chi thường xuyên.
- Muốn kiểm soát ngân sách.

**Primary Needs:** Quản lý nhiều ví, thiết lập ngân sách và so sánh thu chi.

### **Persona 03 – Advanced User**

[Plantilla para controlar tus finanzas personales](https://images.openai.com/static-rsc-4/kNGrUrZP-UxSxbITzd_p5BqLMtWOvOgatj_G1f_UKgqsGIe5Ohp4DzJ_G9IS5NUWOUGb9rySjH4bFLBDvJlmJTEZALGhC2rQexWH745EIixKCt0sHyI172YF00nA4K9O6scccPC-JYOG1jtImyvENi9sSdhDgmx3QGwFGY94jMU?purpose=inline)

**Người quản lý tài chính cá nhân**

- Có nhiều nguồn thu nhập.
- Quan tâm lịch sử tài chính.
- Muốn phân tích xu hướng chi tiêu.
- Đề cao bảo mật dữ liệu.

**Primary Needs:** Báo cáo theo thời gian, phân tích danh mục và truy xuất lịch sử giao dịch.

## **1.3. MVP Scope**

MVP bao gồm đúng 8 module P0:

| STT | Module                  | Chức năng chính                                                   | Priority |
| --- | ----------------------- | ----------------------------------------------------------------- | -------- |
| 01  | Authentication          | Register, Login, Logout, Refresh, Verification, Password Recovery | P0       |
| 02  | User Profile / Settings | Hồ sơ, tiền tệ, timezone                                          | P0       |
| 03  | Wallet Management       | CRUD, lưu trữ ví, số dư                                           | P0       |
| 04  | Categories              | Danh mục thu và chi                                               | P0       |
| 05  | Transactions            | Income, Expense, Transfer, Adjust, Reverse                        | P0       |
| 06  | Budgets                 | Ngân sách theo kỳ và danh mục                                     | P0       |
| 07  | Dashboard               | Tổng quan tài chính                                               | P0       |
| 08  | Reports                 | Báo cáo thu chi, phân bổ danh mục                                 | P0       |

**Lưu ý:** Adjust và Reverse là các nghiệp vụ thuộc Transaction Management, không phải module P0 độc lập.

## **1.4. Out-of-Scope**

| ID      | Chức năng                             | Phạm vi          |
| ------- | ------------------------------------- | ---------------- |
| OOS-001 | Kết nối tài khoản ngân hàng trực tiếp | Post-MVP         |
| OOS-002 | Thanh toán trực tuyến                 | Post-MVP         |
| OOS-003 | Chuyển tiền thật giữa các tài khoản   | Không triển khai |
| OOS-004 | AI Financial Assistant                | Post-MVP         |
| OOS-005 | OCR hóa đơn                           | Post-MVP         |
| OOS-006 | Import CSV/Excel                      | Post-MVP         |
| OOS-007 | Multi-currency conversion             | Post-MVP         |
| OOS-008 | Saving Goals                          | Post-MVP         |
| OOS-009 | Debt Management                       | Post-MVP         |
| OOS-010 | Native Mobile Application             | Không thuộc MVP  |
| OOS-011 | Quản lý tài chính gia đình            | Post-MVP         |
| OOS-012 | Microservices                         | Không triển khai |

MVP chỉ quản lý dòng tiền được người dùng tự ghi nhận, không thực hiện giao dịch ngân hàng thực tế.&#x20;

PLAN.MD.txt



## **1.5. Product Architecture Principles**

| ID     | Nguyên tắc                | Quy định                                               |
| ------ | ------------------------- | ------------------------------------------------------ |
| PA-001 | Modular Monolith          | Một backend application, phân chia module nghiệp vụ.   |
| PA-002 | Ledger as Source of Truth | Ledger là nguồn xác định biến động số dư.              |
| PA-003 | Transaction Integrity     | Transaction và Ledger phải được ghi nhận nguyên tử.    |
| PA-004 | Append-only Ledger        | Không sửa hoặc xóa vật lý Ledger Entry đã ghi nhận.    |
| PA-005 | Idempotency               | Request tài chính có cơ chế chống thực hiện trùng.     |
| PA-006 | Ownership                 | Mọi tài nguyên phải được kiểm tra quyền sở hữu.        |
| PA-007 | Integer Money             | Không dùng floating-point để tính tiền.                |
| PA-008 | UTC Storage               | Lưu thời điểm hệ thống theo UTC.                       |
| PA-009 | Auditability              | Lưu lịch sử các thao tác quan trọng.                   |
| PA-010 | API Security              | Áp dụng OWASP ASVS 5.0.0 và OWASP API Security Top 10. |

## **1.6. Traceability Matrix: FR ↔ BR ↔ US ↔ TC**

Bảng sau là ma trận truy vết nghiệp vụ cấp sản phẩm. Một yêu cầu có thể liên kết với nhiều User Story và Test Case.

| FR     | Functional Requirement                | BR liên quan                   | User Story   | Test Case              |
| ------ | ------------------------------------- | ------------------------------ | ------------ | ---------------------- |
| FR-001 | Đăng ký email/password                | BR-006                         | US-01        | TC-005\*               |
| FR-002 | Login, Logout, Refresh                | BR-006                         | US-01        | TC-005\*               |
| FR-003 | Email Verification, Password Recovery | BR-006                         | US-01        | TC-005\*               |
| FR-004 | Xem và cập nhật Profile               | BR-011                         | US-08        | TC-009\*               |
| FR-005 | Tạo, xem, cập nhật, lưu trữ ví        | BR-006, BR-009                 | US-02        | TC-005                 |
| FR-006 | Xem số dư ví                          | BR-007                         | US-02, US-03 | TC-007, TC-011         |
| FR-007 | Quản lý danh mục thu/chi              | BR-006, BR-009                 | US-09        | TC-005\*               |
| FR-008 | Tạo giao dịch thu nhập                | BR-002, BR-003, BR-007         | US-10        | TC-001, TC-006         |
| FR-009 | Tạo giao dịch chi tiêu                | BR-002, BR-004, BR-007         | US-03        | TC-001, TC-002, TC-011 |
| FR-010 | Chuyển tiền giữa hai ví               | BR-005, BR-006, BR-007         | US-04        | TC-003, TC-004         |
| FR-011 | Cập nhật, hủy, tra cứu giao dịch      | BR-009, BR-010, BR-012         | US-11        | TC-006, TC-007, TC-008 |
| FR-012 | Thiết lập ngân sách                   | BR-008                         | US-05        | TC-010\*               |
| FR-013 | Theo dõi ngân sách                    | BR-008                         | US-05        | TC-010\*               |
| FR-014 | Dashboard                             | BR-007, BR-011                 | US-06        | TC-009, TC-010\*       |
| FR-015 | Báo cáo thu chi theo thời gian        | BR-003, BR-004, BR-011, BR-012 | US-07        | TC-009                 |
| FR-016 | Báo cáo theo danh mục                 | BR-008, BR-012                 | US-07        | TC-010                 |

`*` TC được đánh dấu là kiểm thử bổ sung trong PRD, chưa phải test case chuyên biệt đã được định nghĩa trong PLAN.MD. TC gốc vẫn giữ nguyên nội dung và mã.

**Nguyên tắc:** Không thay đổi mã FR, BR hoặc TC hiện có. Những AC mới phải được ánh xạ tới các mã hiện hữu hoặc sử dụng mã bổ sung có tiền tố PRD/AC.

# **2. MODULE REQUIREMENTS – MVP P0**

## **2.1. Module 01 – Authentication**

**Requirement Mapping:** FR-001, FR-002, FR-003.

### **2.1.1. Mục tiêu**

Cung cấp cơ chế xác thực tài khoản an toàn, đảm bảo người dùng chỉ truy cập được dữ liệu cá nhân sau khi đáp ứng chính sách xác minh.

### **2.1.2. Functional Scope**

| ID       | Chức năng          | Mô tả                                        |
| -------- | ------------------ | -------------------------------------------- |
| AUTH-001 | Register           | Đăng ký email/password.                      |
| AUTH-002 | Login              | Xác thực thông tin tài khoản.                |
| AUTH-003 | Logout             | Thu hồi refresh token/session.               |
| AUTH-004 | Refresh            | Phát hành access token và refresh token mới. |
| AUTH-005 | Email Verification | Xác minh email.                              |
| AUTH-006 | Forgot Password    | Gửi yêu cầu khôi phục mật khẩu.              |
| AUTH-007 | Reset Password     | Thiết lập mật khẩu mới.                      |
| AUTH-008 | Reuse Detection    | Phát hiện refresh token bị tái sử dụng.      |

### **2.1.3. Trạng thái tài khoản**

| Entity        | State                  | Ý nghĩa                                    |
| ------------- | ---------------------- | ------------------------------------------ |
| User          | `pending_verification` | Đã đăng ký, chưa xác minh email.           |
| User          | `active`               | Tài khoản hoạt động.                       |
| User          | `disabled`             | Tài khoản bị vô hiệu hóa.                  |
| User          | `locked`               | Tài khoản bị khóa theo chính sách bảo mật. |
| Refresh Token | `active`               | Token còn hiệu lực.                        |
| Refresh Token | `rotated`              | Token đã được thay thế.                    |
| Refresh Token | `revoked`              | Token đã bị thu hồi.                       |
| Refresh Token | `expired`              | Token hết hạn.                             |

### **2.1.4. Business Validation**

- `AUTH-009`: Email phải đúng định dạng.
- `AUTH-010`: Email phải duy nhất, không phân biệt chữ hoa/thường theo quy tắc chuẩn hóa email.
- `AUTH-011`: Password phải đáp ứng chính sách bảo mật.
- `AUTH-012`: Password phải được hash bằng Argon2id trước khi lưu.
- `AUTH-013`: Không trả passwordHash hoặc tokenHash về frontend.
- `AUTH-014`: Refresh token được lưu dưới dạng hash.
- `AUTH-015`: Refresh token sử dụng cookie HttpOnly, Secure và SameSite phù hợp.
- `AUTH-016`: Mỗi lần refresh thành công phải rotation token.
- `AUTH-017`: Token cũ không được sử dụng lại sau khi rotation.
- `AUTH-018`: Thực hiện rate limiting đối với login, verification và password recovery.

### **2.1.5. Edge Cases & Error Conditions**

| ID       | Tình huống                    | Kết quả                                                  |
| -------- | ----------------------------- | -------------------------------------------------------- |
| AUTH-E01 | Email đã tồn tại              | Reject registration.                                     |
| AUTH-E02 | Email không hợp lệ            | Validation error.                                        |
| AUTH-E03 | Password sai                  | Authentication error.                                    |
| AUTH-E04 | Email chưa xác minh           | Xử lý theo chính sách verification.                      |
| AUTH-E05 | Refresh token hết hạn         | Reject, yêu cầu đăng nhập lại.                           |
| AUTH-E06 | Refresh token bị reuse        | Thu hồi phiên liên quan theo chính sách bảo mật.         |
| AUTH-E07 | Hai request refresh đồng thời | Không được phát hành hai phiên rotation không kiểm soát. |
| AUTH-E08 | Reset token hết hạn           | Reject password reset.                                   |
| AUTH-E09 | Token bị thu hồi              | Reject request.                                          |

**[Cần chốt AUTH-CD01] Chính sách email verification khi đăng nhập.**

- Phương án A: Cho phép đăng nhập nhưng hạn chế chức năng.
- Phương án B: Không cho đăng nhập khi chưa xác minh email.

**Đề xuất mặc định:** Phương án B. Tài khoản chỉ được chuyển sang trạng thái `active` sau khi xác minh email.

**[Cần chốt AUTH-CD02] TTL token.**

Đề xuất:

| Token                    | TTL đề xuất |
| ------------------------ | ----------- |
| Access Token             | 15 phút     |
| Refresh Token            | 7 ngày      |
| Email Verification Token | 15 phút     |
| Password Reset Token     | 10 phút     |

Các giá trị là đề xuất cấu hình, chưa phải quyết định được phê duyệt.

### **2.1.6. Business Flow – Register & Verify**

```mermaid
%%{init: {"maxTextSize": 500000}}%%
sequenceDiagram
    actor U as User
    participant FE as React
    participant API as Express API
    participant AUTH as Auth Service
    participant DB as MongoDB
    participant MAIL as Email Provider

    U->>FE: Submit registration
    FE->>API: POST /auth/register
    API->>AUTH: Validate registration
    AUTH->>DB: Check email uniqueness
    DB-->>AUTH: Email available
    AUTH->>AUTH: Hash password
    AUTH->>DB: Create pending user
    AUTH->>AUTH: Generate verification token
    AUTH->>MAIL: Send verification email
    API-->>FE: Registration accepted

    U->>FE: Click verification link
    FE->>API: POST /auth/verify-email
    API->>AUTH: Validate token
    AUTH->>DB: Update account status
    DB-->>AUTH: User active
    API-->>FE: Verification successful

### **2.1.7. Business Flow – Refresh Token Rotation**

```mermaid
%%{init: {"maxTextSize": 500000}}%%
sequenceDiagram
    actor U as User
    participant FE as Frontend
    participant API as Express
    participant AUTH as Auth Service
    participant DB as MongoDB

    U->>FE: Continue session
    FE->>API: POST /auth/refresh
    API->>AUTH: Validate refresh cookie
    AUTH->>DB: Find token hash

    alt Token active and valid
        AUTH->>DB: Atomic revoke old token
        AUTH->>DB: Save new token hash
        AUTH->>AUTH: Generate new access token
        API-->>FE: New access token + cookie
    else Token expired or revoked
        API-->>FE: 401 Unauthorized
    else Token reuse detected
        AUTH->>DB: Revoke related session
        API-->>FE: 401 Session revoked
    end

**Atomicity:** Việc thu hồi token cũ và tạo token mới phải được thực hiện trong cùng một transaction hoặc cơ chế atomic tương đương.

**Idempotency:** Refresh token không được phép sử dụng nhiều lần. Trường hợp request timeout sau khi server đã rotation cần chính sách xử lý retry và đồng thời được đặc tả trong SRS.

## **2.2. Module 02 – User Profile / Settings**

**Requirement Mapping:** FR-004.

### **2.2.1. Mục tiêu**

Cho phép người dùng quản lý thông tin cá nhân và các thiết lập ảnh hưởng đến việc hiển thị, thống kê tài chính.

### **2.2.2. Functional Requirements**

| ID       | Chức năng         | Mô tả                                    |
| -------- | ----------------- | ---------------------------------------- |
| USER-001 | View Profile      | Xem hồ sơ cá nhân.                       |
| USER-002 | Update Profile    | Cập nhật tên và thông tin được cho phép. |
| USER-003 | Currency Settings | Thiết lập tiền tệ mặc định.              |
| USER-004 | Timezone Settings | Thiết lập múi giờ.                       |
| USER-005 | Language Settings | Ngôn ngữ giao diện mặc định.             |

### **2.2.3. Trạng thái và dữ liệu**

- `USER-006`: Email được sử dụng làm định danh đăng nhập.
- `USER-007`: User mặc định sử dụng `Asia/Ho_Chi_Minh`.
- `USER-008`: Thay đổi timezone không được thay đổi `occurredAt` đã lưu.
- `USER-009`: Thay đổi currency mặc định không được tự động chuyển đổi tiền tệ của ví.
- `USER-010`: User chỉ cập nhật được hồ sơ của chính mình.

### **2.2.4. Edge Cases**

| ID       | Tình huống                 | Xử lý                                          |
| -------- | -------------------------- | ---------------------------------------------- |
| USER-E01 | Tên rỗng                   | Reject.                                        |
| USER-E02 | Timezone không hợp lệ      | Reject.                                        |
| USER-E03 | Currency không được hỗ trợ | Reject.                                        |
| USER-E04 | User sửa hồ sơ người khác  | Reject ownership.                              |
| USER-E05 | Hai lần cập nhật đồng thời | Kiểm soát version hoặc optimistic concurrency. |

**[Cần chốt USER-CD01]** MVP sử dụng VND làm tiền tệ mặc định và chỉ hỗ trợ VND ở cấp ví. USD chỉ được định nghĩa trong quy tắc lưu trữ tổng quát để chuẩn bị cho Post-MVP.

## **2.3. Module 03 – Wallet Management**

**Requirement Mapping:** FR-005, FR-006.

### **2.3.1. Mục tiêu**

Quản lý các nguồn tiền cá nhân và xác định số dư chính xác của từng ví dựa trên Ledger.

### **2.3.2. Functional Requirements**

| ID      | Chức năng      | Mô tả                                |
| ------- | -------------- | ------------------------------------ |
| WAL-001 | Create Wallet  | Tạo ví.                              |
| WAL-002 | View Wallet    | Xem danh sách và chi tiết ví.        |
| WAL-003 | Update Wallet  | Cập nhật tên và thông tin được phép. |
| WAL-004 | Archive Wallet | Lưu trữ ví.                          |
| WAL-005 | Wallet Balance | Xem số dư ví.                        |
| WAL-006 | Wallet History | Xem lịch sử giao dịch của ví.        |

### **2.3.3. Wallet Types**

| Type       | Ý nghĩa                                    |
| ---------- | ------------------------------------------ |
| `cash`     | Tiền mặt                                   |
| `bank`     | Tài khoản ngân hàng được ghi chép thủ công |
| `e_wallet` | Ví điện tử được ghi chép thủ công          |

### **2.3.4. Wallet Status**

| Status     | Ý nghĩa           | Cho phép giao dịch mới |
| ---------- | ----------------- | ---------------------- |
| `active`   | Ví đang hoạt động | Có                     |
| `archived` | Ví đã lưu trữ     | Không                  |

### **2.3.5. Validation Rules**

- `WAL-007`: Tên ví bắt buộc.
- `WAL-008`: Loại ví phải thuộc danh sách hợp lệ.
- `WAL-009`: Currency phải hợp lệ.
- `WAL-010`: Số dư ban đầu phải được biểu diễn bằng `amountMinor`.
- `WAL-011`: Số dư ban đầu phải được ghi nhận như Opening Balance, không được tạo giao dịch thu nhập giả.
- `WAL-012`: Người dùng chỉ được truy cập ví thuộc quyền sở hữu.
- `WAL-013`: Không cho phép tạo giao dịch mới vào ví archived.
- `WAL-014`: Không xóa vật lý ví đã có lịch sử tài chính.

### **2.3.6. Edge Cases**

| ID      | Tình huống                               | Xử lý                         |
| ------- | ---------------------------------------- | ----------------------------- |
| WAL-E01 | Tên ví rỗng                              | Reject.                       |
| WAL-E02 | Số dư ban đầu sai định dạng              | Reject.                       |
| WAL-E03 | Truy cập ví người khác                   | Reject.                       |
| WAL-E04 | Tạo giao dịch vào ví archived            | Reject.                       |
| WAL-E05 | Lưu trữ ví còn số dư                     | Theo chính sách được chốt.    |
| WAL-E06 | Lưu trữ ví đang được sử dụng             | Giữ nguyên Ledger và lịch sử. |
| WAL-E07 | Cập nhật currency của ví đã có giao dịch | Reject.                       |

**[Cần chốt WAL-CD01] Chính sách lưu trữ ví còn số dư.**

Đề xuất:

- Không xóa dữ liệu ví.
- Không cho phép ghi nhận giao dịch mới.
- Giữ nguyên số dư và lịch sử.
- Khuyến nghị người dùng chuyển hết số dư sang ví khác trước khi lưu trữ.

Không tự động tạo bút toán điều chỉnh khi lưu trữ ví.

## **2.4. Module 04 – Categories**

**Requirement Mapping:** FR-007.

### **2.4.1. Mục tiêu**

Cung cấp danh mục phân loại thu nhập và chi tiêu để hỗ trợ quản lý giao dịch, ngân sách và báo cáo.

### **2.4.2. Functional Requirements**

| ID      | Chức năng          | Mô tả                    |
| ------- | ------------------ | ------------------------ |
| CAT-001 | Default Categories | Danh mục mặc định.       |
| CAT-002 | Create Category    | Tạo danh mục tùy chỉnh.  |
| CAT-003 | View Categories    | Xem danh mục.            |
| CAT-004 | Update Category    | Cập nhật danh mục.       |
| CAT-005 | Archive Category   | Lưu trữ danh mục.        |
| CAT-006 | Filter by Type     | Lọc theo income/expense. |

### **2.4.3. Category Types**

- `income`
- `expense`

Không sử dụng Category cho Transfer vì chuyển tiền nội bộ không được tính là thu nhập hoặc chi phí.

### **2.4.4. Category Status**

| Status     | Ý nghĩa                              |
| ---------- | ------------------------------------ |
| `active`   | Được phép sử dụng                    |
| `archived` | Không được sử dụng cho giao dịch mới |

### **2.4.5. Business Validation**

- `CAT-007`: Tên danh mục bắt buộc.
- `CAT-008`: Type phải là income hoặc expense.
- `CAT-009`: Danh mục phải thuộc user hoặc là danh mục mặc định hệ thống được phép sử dụng.
- `CAT-010`: Category type phải tương thích với transaction type.
- `CAT-011`: Không cho phép sử dụng category archived trong giao dịch mới.
- `CAT-012`: Không xóa vật lý danh mục đã được tham chiếu trong giao dịch.
- `CAT-013`: Không cho phép sửa loại danh mục làm sai lệch lịch sử phân loại giao dịch.

### **2.4.6. Edge Cases**

| ID      | Tình huống                           | Xử lý                                           |
| ------- | ------------------------------------ | ----------------------------------------------- |
| CAT-E01 | Danh mục trùng tên trong cùng loại   | Reject hoặc áp dụng quy tắc uniqueness đã chốt. |
| CAT-E02 | Category thuộc user khác             | Reject.                                         |
| CAT-E03 | Category type không tương thích      | Reject.                                         |
| CAT-E04 | Category đang được giao dịch sử dụng | Archive, giữ nguyên lịch sử.                    |
| CAT-E05 | Xóa category mặc định                | Không cho phép xóa vật lý.                      |

**[Cần chốt CAT-CD01]** Có cho phép nhiều danh mục trùng tên trong cùng loại hay không.

Đề xuất mặc định: Không cho phép trùng tên sau chuẩn hóa trong phạm vi một người dùng và một loại danh mục.

## **2.5. Module 05 – Transactions**

Critical Financial Module

**Requirement Mapping:** FR-008, FR-009, FR-010, FR-011.

Đây là module quan trọng nhất của MVP vì mọi biến động số dư đều phải đi qua Transaction và Ledger.

### **2.5.1. Mục tiêu**

Cho phép người dùng ghi nhận và quản lý các nghiệp vụ tài chính cá nhân.

### **2.5.2. Transaction Types**

| Type       | Mô tả            | Ledger Effect         |
| ---------- | ---------------- | --------------------- |
| `income`   | Thu nhập         | Dương                 |
| `expense`  | Chi tiêu         | Âm                    |
| `transfer` | Chuyển tiền      | Hai bút toán trái dấu |
| `adjust`   | Điều chỉnh số dư | Theo chênh lệch       |
| `reverse`  | Hoàn tác         | Đảo dấu bút toán gốc  |

### **2.5.3. Transaction Status**

| Status     | Ý nghĩa                     |
| ---------- | --------------------------- |
| `posted`   | Giao dịch đã ghi nhận.      |
| `reversed` | Giao dịch đã được hoàn tác. |

Đối với giao dịch đã ghi nhận, không cung cấp thao tác xóa vật lý.

**PRD-TR-001:** Giao dịch và Ledger Entry phải được tạo trong cùng một database transaction.

**PRD-TR-002:** Một giao dịch thu/chi thông thường phải tạo bút toán tương ứng.

**PRD-TR-003:** Một giao dịch chuyển tiền phải tạo đúng hai bút toán.

**PRD-TR-004:** Mọi bút toán phải tham chiếu đến giao dịch nguồn.

**PRD-TR-005:** Mọi thao tác điều chỉnh hoặc hoàn tác phải có Audit Log.

**PRD-TR-006:** Mọi request tạo, sửa, chuyển hoặc hoàn tác giao dịch phải có cơ chế idempotency phù hợp.

### **2.5.4. Income**

**Luồng nghiệp vụ:**

1. Người dùng chọn loại Income.
2. Chọn ví nhận tiền.
3. Chọn danh mục Income.
4. Nhập số tiền.
5. Nhập ngày giao dịch.
6. Nhập mô tả hoặc ghi chú.
7. Xác nhận.

**Validation:**

- Amount lớn hơn 0.
- Ví active.
- Ví thuộc user.
- Category thuộc loại income.
- Currency trùng currency của ví.
- `occurredAt` hợp lệ.

Ledger Entry:

$$
\text{LedgerEntry.amountMinor} = +\text{AmountMinor}
$$

### **2.5.5. Expense**

**Luồng nghiệp vụ:**

1. Chọn loại Expense.
2. Chọn ví chi tiền.
3. Chọn danh mục Expense.
4. Nhập số tiền.
5. Nhập ngày giao dịch.
6. Nhập mô tả.
7. Xác nhận.

**Validation:**

- Amount lớn hơn 0.
- Ví active.
- Category thuộc loại expense.
- Số dư đủ theo chính sách số dư âm.
- Giao dịch thuộc user hiện tại.

Ledger Entry:

$$
\text{LedgerEntry.amountMinor} = -\text{AmountMinor}
$$

### **2.5.6. Transfer**

**Quy tắc:**

- Ví nguồn và ví đích phải khác nhau.
- Hai ví phải thuộc cùng người dùng.
- Hai ví phải active.
- Hai ví phải cùng currency trong MVP.
- Ví nguồn phải đủ số dư theo chính sách đã chốt.
- Chuyển tiền không được tính là income hoặc expense.

Ledger:

$$
\text{SourceEntry} = -\text{AmountMinor}
$$

$$
\text{DestinationEntry} = +\text{AmountMinor}
$$

**PRD-TR-007:** Hai Ledger Entry phải được ghi nhận nguyên tử.

**PRD-TR-008:** Nếu một bút toán thất bại, toàn bộ transaction phải rollback.

**PRD-TR-009:** Không được tạo giao dịch chuyển tiền chỉ có một bút toán.

#### **Sequence Diagram – Transfer**

```mermaid
%%{init: {"maxTextSize": 500000}}%%
sequenceDiagram
    actor U as User
    participant FE as React
    participant API as Express API
    participant S as Transaction Service
    participant DB as MongoDB

    U->>FE: Submit transfer
    FE->>API: POST /transactions/transfers
    API->>S: Validate request
    S->>DB: Check source and destination ownership
    DB-->>S: Wallet information

    S->>DB: Start database transaction
    S->>DB: Check source balance
    S->>DB: Create transfer transaction
    S->>DB: Create source ledger (-amount)
    S->>DB: Create destination ledger (+amount)

    alt All operations successful
        S->>DB: Commit transaction
        API-->>FE: Transfer successful
    else Any operation fails
        S->>DB: Abort transaction
        API-->>FE: Transfer failed
    end

### **2.5.7. Adjust – Điều chỉnh số dư**

Adjust dùng khi người dùng cần điều chỉnh số dư ví để khớp với số tiền thực tế.

Ví dụ:

- Số dư hệ thống: 1.000.000 VND.
- Số dư thực tế: 950.000 VND.
- Chênh lệch: -50.000 VND.

Hệ thống ghi nhận:

$$
\text{Adjustment} = \text{ActualBalance} - \text{CurrentBalance}
$$

$$
\text{Adjustment} = 950000 - 1000000 = -50000
$$

**PRD-TR-010:** Adjust phải tạo Ledger Entry mới, không được ghi đè số dư hoặc sửa Ledger Entry cũ.

**PRD-TR-011:** Adjust phải có lý do/mô tả bắt buộc để phục vụ Audit.

**[Cần chốt TR-CD01]** Có cho phép điều chỉnh làm số dư âm hay không. Đề xuất mặc định không cho phép.

### **2.5.8. Edit Transaction**

Chỉnh sửa giao dịch đã ghi nhận không được cập nhật trực tiếp các bút toán cũ.

Quy trình:

1. Kiểm tra quyền sở hữu.
2. Kiểm tra trạng thái giao dịch.
3. Kiểm tra dữ liệu mới.
4. Đảo bút toán cũ.
5. Tạo bút toán mới.
6. Cập nhật thông tin giao dịch.
7. Ghi Audit Log.
8. Commit toàn bộ.

**PRD-TR-012:** Toàn bộ quy trình Edit phải nguyên tử.

**PRD-TR-013:** Nếu không thể tạo bút toán mới, phải rollback cả thao tác đảo bút toán cũ.

**PRD-TR-014:** Không cho phép chỉnh sửa giao dịch đã reversed.

### **2.5.9. Reverse Transaction**

Reverse là nghiệp vụ hoàn tác giao dịch đã ghi nhận.

Ví dụ:

Giao dịch chi tiêu ban đầu:

$$
-200000
$$

Bút toán hoàn tác:

$$
+200000
$$

Tổng tác động:

$$
-200000 + 200000 = 0
$$

Đối với Transfer, Reverse phải đảo cả hai phía.

**PRD-TR-015:** Không được xóa vật lý giao dịch gốc.

**PRD-TR-016:** Không cho phép reverse giao dịch đã reversed.

**PRD-TR-017:** Reverse phải tạo bút toán đảo chiều và lưu quan hệ với giao dịch gốc.

**PRD-TR-018:** Reverse phải nguyên tử.

#### **Sequence Diagram – Edit / Reverse**

```mermaid
%%{init: {"maxTextSize": 500000}}%%
sequenceDiagram
    actor U as User
    participant API as Express API
    participant S as Transaction Service
    participant DB as MongoDB

    U->>API: Request Edit / Reverse
    API->>S: Validate authentication
    S->>DB: Check transaction ownership
    S->>DB: Check transaction status

    alt Edit transaction
        S->>DB: Begin transaction
        S->>DB: Reverse original ledger entries
        S->>DB: Validate new financial impact
        S->>DB: Create replacement ledger entries
        S->>DB: Save audit history
        alt All successful
            S->>DB: Commit
            API-->>U: Edit successful
        else Failure
            S->>DB: Rollback
            API-->>U: Edit failed
        end
    else Reverse transaction
        S->>DB: Begin transaction
        S->>DB: Check reversal not already performed
        S->>DB: Create reversal ledger entries
        S->>DB: Update original status
        S->>DB: Save audit history
        alt All successful
            S->>DB: Commit
            API-->>U: Reverse successful
        else Failure
            S->>DB: Rollback
            API-->>U: Reverse failed
        end
    end

### **2.5.10. Edge Cases**

| ID     | Tình huống                           | Expected Result                                                                       |
| ------ | ------------------------------------ | ------------------------------------------------------------------------------------- |
| TR-E01 | Amount bằng 0                        | Reject.                                                                               |
| TR-E02 | Amount âm                            | Reject.                                                                               |
| TR-E03 | Amount sai định dạng                 | Reject.                                                                               |
| TR-E04 | Wallet không tồn tại                 | Reject.                                                                               |
| TR-E05 | Wallet thuộc user khác               | Reject.                                                                               |
| TR-E06 | Wallet archived                      | Reject.                                                                               |
| TR-E07 | Category không phù hợp               | Reject.                                                                               |
| TR-E08 | Currency không trùng                 | Reject.                                                                               |
| TR-E09 | Số dư không đủ                       | Reject theo chính sách mặc định.                                                      |
| TR-E10 | Request gửi trùng                    | Trả lại kết quả của request gốc.                                                      |
| TR-E11 | Database thất bại giữa Transfer      | Rollback.                                                                             |
| TR-E12 | Reverse hai lần                      | Lần thứ hai bị reject hoặc trả kết quả idempotent theo cùng key.                      |
| TR-E13 | Edit giao dịch đã reversed           | Reject.                                                                               |
| TR-E14 | Hai request đồng thời chi cùng số dư | Chỉ cho phép các request thỏa điều kiện sau khi kiểm tra số dư nguyên tử.             |
| TR-E15 | Không thể ghi Audit Log              | Không commit thao tác tài chính nếu Audit Log là thành phần bắt buộc của transaction. |

## **2.6. Module 06 – Budgets**

**Requirement Mapping:** FR-012, FR-013.

### **2.6.1. Mục tiêu**

Cho phép người dùng thiết lập hạn mức chi tiêu theo danh mục và kỳ ngân sách.

### **2.6.2. Functional Requirements**

| ID      | Chức năng         | Mô tả                  |
| ------- | ----------------- | ---------------------- |
| BUD-001 | Create Budget     | Tạo ngân sách.         |
| BUD-002 | View Budget       | Xem ngân sách.         |
| BUD-003 | Update Budget     | Cập nhật ngân sách.    |
| BUD-004 | Budget Usage      | Theo dõi mức sử dụng.  |
| BUD-005 | Remaining Budget  | Xem ngân sách còn lại. |
| BUD-006 | Budget Percentage | Xem tỷ lệ sử dụng.     |

### **2.6.3. Budget Data**

- `userId`
- `categoryId`
- `amountMinor`
- `period`
- `startDate`
- `endDate`
- `status`

### **2.6.4. Budget Period**

| Period    | Mô tả                  |
| --------- | ---------------------- |
| `monthly` | Ngân sách tháng        |
| `custom`  | Kỳ ngân sách tùy chỉnh |

### **2.6.5. Calculation Rules**

$$
\text{Spent} = \sum \text{ValidExpenseTransactions}
$$

$$
\text{Remaining} = \text{BudgetAmount} - \text{Spent}
$$

$$
\text{UsagePercentage} = \frac{\text{Spent}}{\text{BudgetAmount}} \times 100
$$

### **2.6.6. Validation**

- `BUD-007`: Budget Amount lớn hơn 0.
- `BUD-008`: Category phải thuộc loại expense.
- `BUD-009`: Category phải thuộc user.
- `BUD-010`: Kỳ ngân sách phải hợp lệ.
- `BUD-011`: End Date phải lớn hơn Start Date.
- `BUD-012`: Chỉ tính Expense hợp lệ.
- `BUD-013`: Không tính Income và Transfer.
- `BUD-014`: Không tính giao dịch đã hoàn tác.
- `BUD-015`: Khi giao dịch được Edit hoặc Reverse, mức sử dụng ngân sách phải phản ánh Ledger hợp lệ mới nhất.

### **2.6.7. Budget Status**

| Status     | Điều kiện                   |
| ---------- | --------------------------- |
| `normal`   | Usage dưới 80%.             |
| `warning`  | Usage từ 80% đến dưới 100%. |
| `exceeded` | Usage từ 100% trở lên.      |

**[Cần chốt BUD-CD01]** Ngưỡng cảnh báo 80% là đề xuất mới trong PRD, PLAN.MD chưa quy định tỷ lệ cụ thể.

### **2.6.8. Budget Overlap**

**[Cần chốt BUD-CD02]** Có cho phép hai ngân sách cùng danh mục chồng lấn thời gian hay không.

Đề xuất mặc định:

- Không cho phép hai ngân sách cùng user, cùng category có khoảng thời gian giao nhau.
- Ngân sách thuộc hai category khác nhau có thể cùng tồn tại.
- Không cho phép hai ngân sách cùng category cùng kỳ nếu khoảng thời gian chồng lấn.

Điều kiện kiểm tra:

$$
\text{Existing.startDate} < \text{New.endDate}
$$

và

$$
\text{New.startDate} < \text{Existing.endDate}
$$

Nếu cả hai điều kiện đúng, hai kỳ có giao nhau.

### **2.6.9. Edge Cases**

| ID      | Tình huống                | Xử lý                                            |
| ------- | ------------------------- | ------------------------------------------------ |
| BUD-E01 | Amount bằng 0             | Reject.                                          |
| BUD-E02 | Category Income           | Reject.                                          |
| BUD-E03 | Category của user khác    | Reject.                                          |
| BUD-E04 | End Date trước Start Date | Reject.                                          |
| BUD-E05 | Ngân sách chồng lấn       | Theo chính sách đã chốt.                         |
| BUD-E06 | Expense được Reverse      | Giảm mức sử dụng ngân sách tương ứng.            |
| BUD-E07 | Expense được Edit         | Tính lại theo giao dịch mới.                     |
| BUD-E08 | Chi tiêu vượt ngân sách   | Hiển thị exceeded, không tự động chặn giao dịch. |

**Phân biệt quan trọng:** Budget vượt mức không đồng nghĩa với số dư ví âm. Đây là hai quy tắc nghiệp vụ độc lập.

## **2.7. Module 07 – Dashboard**

**Requirement Mapping:** FR-014.

### **2.7.1. Mục tiêu**

Cung cấp cái nhìn tổng quan về tình hình tài chính tại một thời điểm hoặc trong một khoảng thời gian.

### **2.7.2. Functional Requirements**

| ID       | Thành phần       | Nội dung                 |
| -------- | ---------------- | ------------------------ |
| DASH-001 | Total Income     | Tổng thu nhập trong kỳ.  |
| DASH-002 | Total Expense    | Tổng chi tiêu trong kỳ.  |
| DASH-003 | Total Balance    | Tổng số dư các ví.       |
| DASH-004 | Wallet Summary   | Số dư từng ví.           |
| DASH-005 | Cash Flow        | Chênh lệch thu và chi.   |
| DASH-006 | Time Filter      | Lọc theo thời gian.      |
| DASH-007 | Category Summary | Tổng quan theo danh mục. |

### **2.7.3. Calculation**

$$
\text{NetCashFlow} = \text{TotalIncome} - \text{TotalExpense}
$$

$$
\text{TotalBalance} = \sum \text{BalanceOfActiveWallets}
$$

Dashboard phải sử dụng dữ liệu được tính từ Transaction và Ledger.

### **2.7.4. Validation & Edge Cases**

- `DASH-008`: Không hiển thị dữ liệu của user khác.
- `DASH-009`: Không tính giao dịch đã hoàn tác.
- `DASH-010`: Không tính Transfer vào Income/Expense.
- `DASH-011`: Lọc theo timezone của user.
- `DASH-012`: Nếu không có dữ liệu, hiển thị giá trị 0 và trạng thái Empty.
- `DASH-013`: Dashboard phải phản ánh dữ liệu mới sau khi Transaction được ghi nhận thành công.

**Lưu ý:** Tổng số dư ví là số dư hiện tại, trong khi tổng thu và tổng chi là số liệu trong kỳ. Không được cộng hoặc trộn hai loại chỉ số này.

## **2.8. Module 08 – Reports**

**Requirement Mapping:** FR-015, FR-016.

### **2.8.1. Mục tiêu**

Cung cấp dữ liệu phân tích tài chính dựa trên lịch sử giao dịch hợp lệ.

### **2.8.2. Functional Requirements**

| ID      | Chức năng             | Mô tả                       |
| ------- | --------------------- | --------------------------- |
| REP-001 | Cash Flow Report      | Báo cáo thu chi.            |
| REP-002 | Category Report       | Báo cáo theo danh mục.      |
| REP-003 | Time Filter           | Lọc thời gian.              |
| REP-004 | Income Summary        | Tổng thu.                   |
| REP-005 | Expense Summary       | Tổng chi.                   |
| REP-006 | Net Cash Flow         | Chênh lệch thu chi.         |
| REP-007 | Category Distribution | Tỷ trọng chi tiêu.          |
| REP-008 | Period Comparison     | So sánh các kỳ được hỗ trợ. |

### **2.8.3. Calculation Rules**

$$
\text{TotalIncome} = \sum \text{IncomeEntries}
$$

$$
\text{TotalExpense} = \sum |\text{ExpenseEntries}|
$$

$$
\text{NetCashFlow} = \text{TotalIncome} - \text{TotalExpense}
$$

$$
\text{CategoryShare} = \frac{\text{CategoryExpense}}{\text{TotalExpense}} \times 100
$$

### **2.8.4. Validation**

- `REP-009`: From phải nhỏ hơn To.
- `REP-010`: Chỉ lấy giao dịch thuộc user hiện tại.
- `REP-011`: Sử dụng khoảng thời gian nửa mở.
- `REP-012`: Không tính Transfer vào thu chi.
- `REP-013`: Không tính giao dịch đã hoàn tác.
- `REP-014`: Phân loại theo category tại trạng thái nghiệp vụ hợp lệ.
- `REP-015`: Tổng số liệu phải khớp với dữ liệu nguồn.

### **2.8.5. Edge Cases**

| ID      | Tình huống                     | Xử lý                                                                            |
| ------- | ------------------------------ | -------------------------------------------------------------------------------- |
| REP-E01 | From lớn hơn To                | Reject.                                                                          |
| REP-E02 | Không có giao dịch             | Trả về dữ liệu rỗng và tổng bằng 0.                                              |
| REP-E03 | Ngày giao dịch trùng ranh giới | Xử lý theo `[from,to)`.                                                          |
| REP-E04 | Giao dịch đã Reverse           | Không tính ảnh hưởng giao dịch đã hoàn tác.                                      |
| REP-E05 | Category archived              | Vẫn giữ trong lịch sử báo cáo.                                                   |
| REP-E06 | User thay đổi timezone         | Truy vấn theo timezone hiện tại hoặc timezone được truyền rõ ràng trong request. |

**PRD-REP-001:** Báo cáo không được lấy cached balance làm nguồn dữ liệu tính thu chi.

**PRD-REP-002:** Báo cáo phải được đối chiếu với Ledger và Transaction hợp lệ.

# **3. BUSINESS FLOWS – LUỒNG NGHIỆP VỤ**

Phần này mô tả luồng nghiệp vụ ở mức sản phẩm, chưa đi sâu vào cấu trúc Controller, Repository hoặc MongoDB Schema. Những chi tiết triển khai sẽ được chuyển sang SRS.

## **3.1. Luồng tạo ví và lưu trữ ví**

**Business Flow ID:** `BF-001`

```mermaid
%%{init: {"maxTextSize": 500000}}%%
flowchart TD
    A[User opens Wallet Management] --> B[Select Create Wallet]
    B --> C[Enter wallet information]
    C --> D{Valid input?}
    D -->|No| E[Return validation error]
    E --> C
    D -->|Yes| F[Check ownership and currency]
    F --> G[Create wallet]
    G --> H[Initialize Opening Balance]
    H --> I[Save wallet and opening balance]
    I --> J[Return wallet information]

    J --> K[User requests Archive]
    K --> L{Can archive?}
    L -->|No| M[Return business error]
    L -->|Yes| N[Change status to archived]
    N --> O[Preserve ledger and history]

**Preconditions:**

- User đã xác thực.
- User có quyền tạo ví.
- Currency được hỗ trợ.

**Postconditions:**

- Ví được tạo với trạng thái active.
- Opening Balance được ghi nhận.
- Số dư ví được tính chính xác.
- Ví archived không thể nhận giao dịch mới.

**Rollback:**

Nếu tạo ví thành công nhưng không thể ghi nhận Opening Balance, toàn bộ thao tác phải rollback.

## **3.2. Luồng ghi nhận Income**

**Business Flow ID:** `BF-002`

```mermaid
%%{init: {"maxTextSize": 500000}}%%
flowchart TD
    A[Create Income] --> B[Select wallet]
    B --> C[Select income category]
    C --> D[Enter amount and date]
    D --> E[Validate ownership]
    E --> F{Valid?}
    F -->|No| G[Return validation error]
    F -->|Yes| H[Check Idempotency Key]
    H --> I{Duplicate request?}
    I -->|Yes| J[Return original result]
    I -->|No| K[Begin DB transaction]
    K --> L[Create Income Transaction]
    L --> M[Create positive Ledger Entry]
    M --> N[Commit]
    N --> O[Update Dashboard and Reports]

**Postconditions:**

- Transaction được ghi nhận.
- Ledger Entry có giá trị dương.
- Số dư ví tăng tương ứng.
- Audit Log được ghi nhận theo chính sách.

## **3.3. Luồng ghi nhận Expense**

**Business Flow ID:** `BF-003`

```mermaid
%%{init: {"maxTextSize": 500000}}%%
flowchart TD
    A[Create Expense] --> B[Select wallet]
    B --> C[Select expense category]
    C --> D[Enter amount]
    D --> E[Validate request]
    E --> F{Valid?}
    F -->|No| G[Reject]
    F -->|Yes| H[Check current balance]
    H --> I{Sufficient balance?}
    I -->|No| J[Reject insufficient balance]
    I -->|Yes| K[Atomic balance validation]
    K --> L[Create Transaction]
    L --> M[Create negative Ledger Entry]
    M --> N[Commit]
    N --> O[Recalculate Budget]
    O --> P[Refresh Dashboard and Reports]

**Lưu ý:** Kiểm tra số dư ở bước H chỉ là kiểm tra nghiệp vụ sơ bộ. Kiểm tra cuối cùng phải được thực hiện trong vùng xử lý nguyên tử để tránh race condition.

## **3.4. Luồng Transfer**

**Business Flow ID:** `BF-004`

Transfer phải thỏa mãn:

$$
\text{SourceBalance}' = \text{SourceBalance} - \text{Amount}
$$

$$
\text{DestinationBalance}' = \text{DestinationBalance} + \text{Amount}
$$

$$
\text{TotalAssets}' = \text{TotalAssets}
$$

Điều kiện cuối chỉ áp dụng khi hai ví cùng currency và không có phí hoặc điều chỉnh khác.

**Failure Scenarios:**

| ID         | Failure                          | Expected Result             |
| ---------- | -------------------------------- | --------------------------- |
| BF-004-E01 | Source Wallet không tồn tại      | Reject.                     |
| BF-004-E02 | Destination Wallet không tồn tại | Reject.                     |
| BF-004-E03 | Hai ví giống nhau                | Reject.                     |
| BF-004-E04 | Khác chủ sở hữu                  | Reject.                     |
| BF-004-E05 | Không đủ số dư                   | Reject.                     |
| BF-004-E06 | Tạo Source Entry thất bại        | Rollback.                   |
| BF-004-E07 | Tạo Destination Entry thất bại   | Rollback toàn bộ.           |
| BF-004-E08 | Request bị retry                 | Không tạo Transfer thứ hai. |

## **3.5. Luồng Edit / Reverse**

**Business Flow ID:** `BF-005`

### **Edit**

Ví dụ giao dịch Expense ban đầu là 100.000 VND, người dùng sửa thành 150.000 VND.

| Ledger Event         | Amount   |
| -------------------- | -------- |
| Original Expense     | -100.000 |
| Reversal of Original | +100.000 |
| New Expense          | -150.000 |
| Net Impact           | -150.000 |

Kết quả cuối cùng phải tương đương một giao dịch chi tiêu 150.000 VND, đồng thời vẫn bảo toàn lịch sử.

### **Reverse**

Ví dụ Expense 100.000 VND:

| Ledger Event     | Amount   |
| ---------------- | -------- |
| Original Expense | -100.000 |
| Reverse Entry    | +100.000 |
| Net Impact       | 0        |

Đối với Transfer:

| Wallet      | Original | Reversal |
| ----------- | -------- | -------- |
| Source      | -100.000 | +100.000 |
| Destination | +100.000 | -100.000 |

**PRD-BF-005:** Không cho phép Reverse một phần Transfer trong MVP.

**PRD-BF-006:** Việc Edit/Reverse phải có transaction boundary rõ ràng, không được để dữ liệu ở trạng thái một phần.

## **3.6. Luồng thiết lập và tính ngân sách**

**Business Flow ID:** `BF-006`

```mermaid
%%{init: {"maxTextSize": 500000}}%%
flowchart TD
    A[User creates Budget] --> B[Select Expense Category]
    B --> C[Enter Amount and Period]
    C --> D[Validate Budget]
    D --> E{Valid?}
    E -->|No| F[Return validation error]
    E -->|Yes| G[Check overlapping periods]
    G --> H{Overlap exists?}
    H -->|Yes| I[Reject according to policy]
    H -->|No| J[Save Budget]
    J --> K[Retrieve valid Expense transactions]
    K --> L[Calculate Spent]
    L --> M[Calculate Remaining and Usage]
    M --> N[Determine Budget Status]
    N --> O[Display Budget]

### **Tính ngân sách khi Transaction thay đổi**

| Event            | Budget Impact                  |
| ---------------- | ------------------------------ |
| Create Expense   | Tăng Spent                     |
| Edit Expense     | Điều chỉnh Spent               |
| Reverse Expense  | Giảm Spent                     |
| Create Income    | Không thay đổi                 |
| Create Transfer  | Không thay đổi                 |
| Reverse Transfer | Không thay đổi                 |
| Archive Category | Giữ lịch sử, không mất dữ liệu |

## **3.7. Luồng truy vấn báo cáo theo timezone**

**Business Flow ID:** `BF-007`

```mermaid
%%{init: {"maxTextSize": 500000}}%%
sequenceDiagram
    actor U as User
    participant FE as React
    participant API as Express
    participant R as Report Service
    participant DB as MongoDB

    U->>FE: Select report date range
    FE->>API: Request report with timezone
    API->>R: Validate date and timezone
    R->>R: Convert local dates to UTC
    R->>R: Build half-open interval [from,to)
    R->>DB: Query valid transactions
    DB-->>R: Transaction data
    R->>R: Exclude reversed transactions
    R->>R: Calculate income and expense
    R->>R: Group by category
    R-->>API: Report result
    API-->>FE: Return report
    FE-->>U: Display report

**Ví dụ:**

Người dùng chọn ngày 29/12/2026 theo timezone `Asia/Ho_Chi_Minh`.

| Parameter  | Value                |
| ---------- | -------------------- |
| Local From | 2026-12-29 00:00:00  |
| Local To   | 2026-12-30 00:00:00  |
| UTC From   | 2026-12-28T17:00:00Z |
| UTC To     | 2026-12-29T17:00:00Z |

Điều kiện truy vấn:

$$
\text{occurredAt} \geq \text{from}
$$

$$
\text{occurredAt} < \text{to}
$$

Giao dịch đúng tại `from` được tính; giao dịch đúng tại `to` không được tính vào ngày đang truy vấn.

# **4. USER STORIES & ACCEPTANCE CRITERIA**

## **4.1. Danh sách User Stories**

| ID    | User Story                      | FR             |
| ----- | ------------------------------- | -------------- |
| US-01 | Đăng ký và xác thực tài khoản   | FR-001–003     |
| US-02 | Quản lý ví                      | FR-005, FR-006 |
| US-03 | Ghi nhận chi tiêu               | FR-009         |
| US-04 | Chuyển tiền giữa hai ví         | FR-010         |
| US-05 | Quản lý ngân sách               | FR-012, FR-013 |
| US-06 | Xem Dashboard                   | FR-014         |
| US-07 | Xem báo cáo                     | FR-015, FR-016 |
| US-08 | Quản lý hồ sơ và thiết lập      | FR-004         |
| US-09 | Quản lý danh mục                | FR-007         |
| US-10 | Ghi nhận thu nhập               | FR-008         |
| US-11 | Chỉnh sửa và hoàn tác giao dịch | FR-011         |

Các US-01 đến US-07 được giữ nguyên mã và mục tiêu từ PLAN.MD. US-08 đến US-11 là phần bổ sung để bao phủ đầy đủ phạm vi P0.

## **4.2. US-01 – Authentication**

**As a** người dùng mới,

**I want** đăng ký, xác minh email và đăng nhập,

**So that** tôi có thể sử dụng hệ thống an toàn.

| AC ID    | Given                         | When                   | Then                                            |
| -------- | ----------------------------- | ---------------------- | ----------------------------------------------- |
| AC-01-01 | Email hợp lệ và chưa tồn tại  | Đăng ký                | Tạo tài khoản pending verification.             |
| AC-01-02 | Email đã tồn tại              | Đăng ký                | Reject.                                         |
| AC-01-03 | Password không đạt chính sách | Đăng ký                | Reject validation.                              |
| AC-01-04 | User đăng ký thành công       | Hệ thống xử lý         | Password được hash bằng Argon2id.               |
| AC-01-05 | Verification token hợp lệ     | User xác minh email    | Account chuyển active.                          |
| AC-01-06 | Verification token hết hạn    | User xác minh          | Reject.                                         |
| AC-01-07 | Account chưa xác minh         | User login             | Reject theo chính sách mặc định.                |
| AC-01-08 | Refresh token hợp lệ          | User refresh           | Rotation thành công.                            |
| AC-01-09 | Refresh token đã revoked      | User refresh           | Reject.                                         |
| AC-01-10 | Refresh token cũ bị reuse     | Hệ thống phát hiện     | Thu hồi phiên liên quan.                        |
| AC-01-11 | Hai refresh request đồng thời | Cùng sử dụng một token | Không cho phép hai rotation độc lập thành công. |
| AC-01-12 | User logout                   | Hệ thống xử lý         | Refresh session bị thu hồi.                     |

## **4.3. US-02 – Wallet Management**

**As a** người dùng,

**I want** tạo và quản lý nhiều ví tài chính,

**So that** tôi có thể theo dõi tiền ở các nguồn khác nhau.

| AC ID    | Given                        | When                      | Then                                       |
| -------- | ---------------------------- | ------------------------- | ------------------------------------------ |
| AC-02-01 | User đã đăng nhập            | Tạo ví với dữ liệu hợp lệ | Ví được tạo.                               |
| AC-02-02 | Số dư ban đầu hợp lệ         | Tạo ví                    | Opening Balance được ghi nhận chính xác.   |
| AC-02-03 | User yêu cầu xem ví          | Truy vấn danh sách        | Chỉ trả về ví của user.                    |
| AC-02-04 | Wallet thuộc user B          | User A truy cập           | Reject.                                    |
| AC-02-05 | Wallet có giao dịch          | User archive              | Giữ nguyên lịch sử Ledger.                 |
| AC-02-06 | Wallet archived              | User tạo giao dịch        | Reject.                                    |
| AC-02-07 | Wallet có Ledger             | User yêu cầu xóa vật lý   | Reject.                                    |
| AC-02-08 | Hai request sửa ví đồng thời | Cùng cập nhật dữ liệu     | Không ghi đè ngoài chính sách concurrency. |

## **4.4. US-03 – Expense Management**

**As a** người dùng,

**I want** ghi nhận khoản chi tiêu,

**So that** tôi theo dõi được số tiền đã sử dụng.

| AC ID    | Given                                  | When               | Then                                       |
| -------- | -------------------------------------- | ------------------ | ------------------------------------------ |
| AC-03-01 | Amount lớn hơn 0                       | Tạo Expense        | Request hợp lệ.                            |
| AC-03-02 | Amount bằng 0 hoặc âm                  | Tạo Expense        | Reject.                                    |
| AC-03-03 | Wallet active thuộc user               | Tạo Expense        | Cho phép tiếp tục.                         |
| AC-03-04 | Wallet thuộc user khác                 | Tạo Expense        | Reject BOLA.                               |
| AC-03-05 | Category là Income                     | Tạo Expense        | Reject.                                    |
| AC-03-06 | Số dư không đủ                         | Tạo Expense        | Reject theo chính sách số dư mặc định.     |
| AC-03-07 | Expense hợp lệ                         | Commit transaction | Tạo Ledger Entry âm.                       |
| AC-03-08 | Tạo Ledger thất bại                    | Ghi Expense        | Rollback toàn bộ.                          |
| AC-03-09 | Hai request đồng thời dùng chung số dư | Cùng tạo Expense   | Không được chi vượt số dư theo chính sách. |
| AC-03-10 | Request retry với cùng key             | Gửi lại request    | Không tạo giao dịch trùng.                 |

## **4.5. US-04 – Transfer Management**

**As a** người dùng,

**I want** chuyển tiền giữa hai ví của mình,

**So that** tôi quản lý sự dịch chuyển tiền mà không làm sai lệch tổng tài sản.

| AC ID    | Given                            | When                  | Then                                      |
| -------- | -------------------------------- | --------------------- | ----------------------------------------- |
| AC-04-01 | Hai ví hợp lệ                    | Chuyển tiền           | Transfer được tạo.                        |
| AC-04-02 | Source và Destination giống nhau | Chuyển tiền           | Reject.                                   |
| AC-04-03 | Hai ví thuộc hai user            | Chuyển tiền           | Reject.                                   |
| AC-04-04 | Source không đủ số dư            | Chuyển tiền           | Reject.                                   |
| AC-04-05 | Hai ví khác currency             | Chuyển tiền           | Reject trong MVP.                         |
| AC-04-06 | Hai bút toán thành công          | Commit                | Số dư hai ví thay đổi chính xác.          |
| AC-04-07 | Một bút toán thất bại            | Commit Transfer       | Rollback toàn bộ.                         |
| AC-04-08 | Gửi hai request cùng key         | Transfer              | Không tạo Transfer trùng.                 |
| AC-04-09 | Hai Transfer đồng thời           | Cùng dùng số dư nguồn | Không phát sinh chi tiêu vượt chính sách. |

## **4.6. US-05 – Budget Management**

**As a** người dùng,

**I want** thiết lập ngân sách cho từng danh mục,

**So that** tôi kiểm soát chi tiêu trong tháng.

| AC ID    | Given                                  | When        | Then                                     |
| -------- | -------------------------------------- | ----------- | ---------------------------------------- |
| AC-05-01 | Budget Amount lớn hơn 0                | Tạo Budget  | Thành công.                              |
| AC-05-02 | Budget Amount không hợp lệ             | Tạo Budget  | Reject.                                  |
| AC-05-03 | Category là Expense                    | Tạo Budget  | Cho phép.                                |
| AC-05-04 | Category là Income                     | Tạo Budget  | Reject.                                  |
| AC-05-05 | Kỳ ngân sách hợp lệ                    | Tạo Budget  | Lưu kỳ chính xác.                        |
| AC-05-06 | Ngân sách chồng lấn                    | Tạo Budget  | Xử lý theo chính sách overlap.           |
| AC-05-07 | Expense được ghi nhận                  | Tính Budget | Spent tăng.                              |
| AC-05-08 | Expense được Reverse                   | Tính Budget | Spent giảm.                              |
| AC-05-09 | Expense vượt hạn mức                   | Tính Budget | Trạng thái exceeded.                     |
| AC-05-10 | Hai request tạo ngân sách cùng phạm vi | Đồng thời   | Không vi phạm uniqueness/overlap policy. |

## **4.7. US-06 – Dashboard**

**As a** người dùng,

**I want** xem tổng quan tình hình tài chính,

**So that** tôi đánh giá được tình trạng thu chi.

| AC ID    | Given                          | When               | Then                                        |
| -------- | ------------------------------ | ------------------ | ------------------------------------------- |
| AC-06-01 | Có giao dịch Income            | Xem Dashboard      | Hiển thị tổng thu đúng.                     |
| AC-06-02 | Có giao dịch Expense           | Xem Dashboard      | Hiển thị tổng chi đúng.                     |
| AC-06-03 | Có nhiều ví                    | Xem Dashboard      | Hiển thị số dư từng ví.                     |
| AC-06-04 | Chọn kỳ khác                   | Lọc Dashboard      | Kết quả thay đổi đúng.                      |
| AC-06-05 | Có Transfer                    | Xem tổng thu/chi   | Không tính Transfer là thu/chi.             |
| AC-06-06 | Có giao dịch reversed          | Xem Dashboard      | Không tính ảnh hưởng giao dịch đã hoàn tác. |
| AC-06-07 | User không có dữ liệu          | Xem Dashboard      | Hiển thị trạng thái Empty.                  |
| AC-06-08 | Hai request truy vấn khác user | Truy vấn đồng thời | Không rò rỉ dữ liệu.                        |

## **4.8. US-07 – Reports**

**As a** người dùng,

**I want** xem báo cáo thu chi theo danh mục và thời gian,

**So that** tôi nhận biết thói quen chi tiêu.

| AC ID    | Given                             | When             | Then                                 |
| -------- | --------------------------------- | ---------------- | ------------------------------------ |
| AC-07-01 | From nhỏ hơn To                   | Truy vấn báo cáo | Thành công.                          |
| AC-07-02 | From lớn hơn hoặc bằng To         | Truy vấn báo cáo | Reject.                              |
| AC-07-03 | Có giao dịch hợp lệ               | Truy vấn         | Tổng thu và chi chính xác.           |
| AC-07-04 | Có nhiều danh mục                 | Truy vấn         | Hiển thị phân bổ theo category.      |
| AC-07-05 | Giao dịch đã reversed             | Truy vấn         | Không tính giao dịch đã hoàn tác.    |
| AC-07-06 | Ngày giao dịch tại ranh giới      | Truy vấn         | Áp dụng `[from,to)`.                 |
| AC-07-07 | User A truy vấn tài nguyên user B | Truy vấn         | Reject.                              |
| AC-07-08 | Có nhiều request cùng lúc         | Truy vấn         | Kết quả nhất quán với dữ liệu nguồn. |

## **4.9. US-08 – Profile / Settings**

**As a** người dùng,

**I want** cập nhật hồ sơ và timezone,

**So that** hệ thống hiển thị thông tin phù hợp với thiết lập cá nhân.

| AC ID    | Given                          | When             | Then                                    |
| -------- | ------------------------------ | ---------------- | --------------------------------------- |
| AC-08-01 | User đã xác thực               | Xem profile      | Trả về hồ sơ của chính mình.            |
| AC-08-02 | Dữ liệu hợp lệ                 | Cập nhật profile | Lưu thành công.                         |
| AC-08-03 | Timezone hợp lệ                | Cập nhật         | Các truy vấn ngày sử dụng timezone mới. |
| AC-08-04 | Timezone không hợp lệ          | Cập nhật         | Reject.                                 |
| AC-08-05 | User thay đổi timezone         | Xem lịch sử cũ   | `occurredAt` không thay đổi.            |
| AC-08-06 | User A cập nhật profile user B | Request          | Reject BOLA.                            |

## **4.10. US-09 – Category Management**

**As a** người dùng,

**I want** tạo và quản lý danh mục thu chi,

**So that** tôi phân loại giao dịch chính xác.

| AC ID    | Given                                 | When              | Then                                               |
| -------- | ------------------------------------- | ----------------- | -------------------------------------------------- |
| AC-09-01 | Category hợp lệ                       | Tạo               | Thành công.                                        |
| AC-09-02 | Tên rỗng                              | Tạo               | Reject.                                            |
| AC-09-03 | Category trùng theo uniqueness policy | Tạo               | Reject.                                            |
| AC-09-04 | Category thuộc user khác              | Truy cập          | Reject.                                            |
| AC-09-05 | Category đã được sử dụng              | Archive           | Lịch sử được bảo toàn.                             |
| AC-09-06 | Category archived                     | Tạo giao dịch mới | Reject.                                            |
| AC-09-07 | Hai request tạo cùng danh mục         | Đồng thời         | Không tạo bản ghi trùng nếu uniqueness policy cấm. |

## **4.11. US-10 – Income Management**

**As a** người dùng,

**I want** ghi nhận khoản thu nhập,

**So that** tôi theo dõi các nguồn tiền nhận được.

| AC ID    | Given                   | When       | Then                |
| -------- | ----------------------- | ---------- | ------------------- |
| AC-10-01 | Amount lớn hơn 0        | Tạo Income | Thành công.         |
| AC-10-02 | Amount bằng 0 hoặc âm   | Tạo Income | Reject.             |
| AC-10-03 | Category thuộc Expense  | Tạo Income | Reject.             |
| AC-10-04 | Wallet không thuộc user | Tạo Income | Reject.             |
| AC-10-05 | Income hợp lệ           | Commit     | Ledger Entry dương. |
| AC-10-06 | Request retry cùng key  | Tạo Income | Không tạo trùng.    |

## **4.12. US-11 – Edit / Reverse Transaction**

**As a** người dùng,

**I want** chỉnh sửa hoặc hoàn tác giao dịch đã ghi nhận,

**So that** tôi có thể sửa sai dữ liệu mà không làm mất lịch sử tài chính.

| AC ID    | Given                             | When            | Then                                                     |
| -------- | --------------------------------- | --------------- | -------------------------------------------------------- |
| AC-11-01 | Transaction thuộc user            | Edit            | Cho phép tiếp tục.                                       |
| AC-11-02 | Transaction thuộc user khác       | Edit            | Reject BOLA.                                             |
| AC-11-03 | Transaction posted                | Edit hợp lệ     | Đảo bút toán cũ và tạo bút toán mới.                     |
| AC-11-04 | Edit thất bại giữa chừng          | Xử lý           | Rollback toàn bộ.                                        |
| AC-11-05 | Transaction posted                | Reverse         | Tạo bút toán đảo.                                        |
| AC-11-06 | Transaction đã reversed           | Reverse lần nữa | Không tạo thêm bút toán đảo.                             |
| AC-11-07 | Transfer được Reverse             | Xử lý           | Cả hai phía được đảo.                                    |
| AC-11-08 | Hai request Reverse cùng key      | Gửi đồng thời   | Chỉ có một kết quả nghiệp vụ.                            |
| AC-11-09 | Hai request Edit cùng transaction | Gửi đồng thời   | Kiểm soát optimistic concurrency/version.                |
| AC-11-10 | Ledger đã ghi nhận                | Edit            | Không sửa hoặc xóa Ledger cũ.                            |
| AC-11-11 | Audit Log không thể ghi           | Edit/Reverse    | Không commit nếu Audit là phần bắt buộc của transaction. |

# **5. FINANCIAL CALCULATION & DATA CONSTRAINTS**

## **5.1. Financial Source of Truth**

**ID:** `BR-007`, `PRD-FIN-001`.

Transaction và Ledger là nguồn dữ liệu gốc của hệ thống.

- Transaction thể hiện nghiệp vụ người dùng thực hiện.
- Ledger Entry thể hiện tác động tài chính lên ví.
- Wallet Balance là kết quả tổng hợp từ Opening Balance và Ledger.
- Dashboard, Budget và Reports là các dữ liệu được tính từ nguồn tài chính hợp lệ.

Không được sử dụng số dư cache làm nguồn dữ liệu chính xác duy nhất.

## **5.2. Balance Calculation**

Công thức chuẩn:

$$
\boxed{\text{Balance} = \text{OpeningBalance} + \sum \text{LedgerEntries}}
$$

Trong đó:

| Transaction Type     | Ledger Amount                    |
| -------------------- | -------------------------------- |
| Income               | `+amountMinor`                   |
| Expense              | `-amountMinor`                   |
| Transfer Source      | `-amountMinor`                   |
| Transfer Destination | `+amountMinor`                   |
| Adjust               | `actualBalance - currentBalance` |
| Reverse              | `-originalLedgerAmount`          |

### **Ví dụ**

| Nghiệp vụ        | Ledger      | Balance    |
| ---------------- | ----------- | ---------- |
| Opening Balance  | +5.000.000  | 5.000.000  |
| Income           | +10.000.000 | 15.000.000 |
| Expense          | -2.000.000  | 13.000.000 |
| Transfer         | -3.000.000  | 10.000.000 |
| Reverse Transfer | +3.000.000  | 13.000.000 |

Đối với ví nhận tiền, Transfer và Reverse Transfer phải tạo các bút toán đối ứng.

## **5.3. Money Representation – amountMinor**

**ID:** `BR-001`, `BR-002`, `PRD-FIN-002`.

Không sử dụng JavaScript floating-point làm nguồn tính toán tiền tệ.

### **5.3.1. Currency Precision**

| Currency | Minor Unit | Quy đổi                 |
| -------- | ---------- | ----------------------- |
| VND      | 1 VND      | 1 VND = 1 minor unit    |
| USD      | 1 cent     | 1 USD = 100 minor units |

MVP chỉ triển khai VND.

USD là quy tắc tham chiếu để mở rộng Post-MVP, chưa cho phép tạo ví USD trong phạm vi MVP.

### **5.3.2. Data Format**

Ví dụ:

```json
{
  "amountMinor": "1500000",
  "currency": "VND"
}
```

Ý nghĩa: 1.500.000 VND.

### **5.3.3. Data Constraints**

- `FIN-003`: Amount phải được lưu dưới dạng integer minor units.
- `FIN-004`: Không sử dụng `Number` để tính toán số tiền có phần thập phân.
- `FIN-005`: Sử dụng BigInt trong tầng nghiệp vụ hoặc giải pháp integer chính xác tương đương.
- `FIN-006`: JSON phải serialize số tiền lớn dưới dạng string.
- `FIN-007`: Không cộng tiền của hai currency khác nhau nếu chưa có quy đổi hợp lệ.
- `FIN-008`: Không tự động làm tròn số tiền VND vì đơn vị ứng dụng là 1 VND.

### **5.3.4. Rounding Policy**

| Currency | Precision        | Rounding                                   |
| -------- | ---------------- | ------------------------------------------ |
| VND      | 0 decimal places | Không làm tròn khi lưu số tiền nguyên VND. |
| USD      | 2 decimal places | Chưa triển khai trong MVP.                 |

**[Cần chốt FIN-CD01]** Giới hạn số tiền tối đa của một giao dịch, một ví và toàn bộ hệ thống.

Đề xuất mặc định: Giới hạn theo khả năng lưu trữ an toàn của BSON Long/BigInt và quy định validation cụ thể trong SRS.

## **5.4. Negative Balance Policy**

**ID:** `BR-007`, `PRD-FIN-009`.

**[Cần chốt FIN-CD02]** PLAN.MD chưa cho phép chi tiêu vượt số dư nhưng yêu cầu xác nhận chính thức.

Đề xuất mặc định:



Recommended

&#x20;Không cho phép số dư âm.



Quy tắc:

$$
\text{AvailableBalance} \geq \text{TransactionAmount}
$$

Nếu:

$$
\text{AvailableBalance} < \text{TransactionAmount}
$$

thì hệ thống từ chối giao dịch Expense hoặc Transfer.

**Ngoại lệ cần phân biệt:**

- Opening Balance âm: không cho phép theo chính sách mặc định.
- Adjust âm: chỉ cho phép nếu số dư cuối cùng không âm.
- Reverse: phải kiểm tra ảnh hưởng của bút toán đảo và tính nhất quán nghiệp vụ.
- Transfer: phải kiểm tra số dư ví nguồn.

**Concurrency Requirement:** Kiểm tra số dư và ghi Ledger phải được bảo vệ trước các request đồng thời. Không được chỉ kiểm tra số dư ngoài transaction rồi mới ghi.

## **5.5. Ledger Append-only**

**ID:** `BR-009`, `BR-010`, `BR-012`.

Quy tắc:

1. Ledger Entry đã ghi nhận không được sửa.
2. Ledger Entry đã ghi nhận không được xóa vật lý.
3. Mọi điều chỉnh tạo bút toán mới.
4. Mọi hoàn tác tạo bút toán đảo.
5. Edit tạo reversal của bút toán cũ và bút toán mới.
6. Mọi nghiệp vụ tài chính có Audit Log.
7. Transaction và các Ledger Entry liên quan phải nguyên tử.

### **Ledger Integrity Constraints**

| ID      | Constraint                                                   |
| ------- | ------------------------------------------------------------ |
| LED-001 | Mỗi Ledger Entry phải có transactionId hợp lệ.               |
| LED-002 | Ledger Entry phải tham chiếu ví hợp lệ.                      |
| LED-003 | Ledger Entry phải thuộc cùng user với transaction và wallet. |
| LED-004 | Transfer phải có đúng hai bút toán đối ứng.                  |
| LED-005 | Reverse phải tham chiếu giao dịch gốc.                       |
| LED-006 | Không được tạo reversal trùng cho cùng một nghiệp vụ.        |
| LED-007 | Currency của Ledger Entry phải trùng currency của Wallet.    |
| LED-008 | Không được sửa số tiền của Ledger Entry đã commit.           |

## **5.6. Atomicity & Idempotency**

**ID:** `PRD-FIN-010`.

### **Atomicity**

Các thao tác sau phải nằm trong một transaction boundary:

- Tạo Transaction + Ledger.
- Transfer + hai Ledger Entries.
- Edit + reversal cũ + Ledger mới + Audit.
- Reverse + reversal entries + cập nhật trạng thái.
- Adjust + Ledger Entry + Audit.

### **Idempotency**

Client gửi header:

```http
Idempotency-Key: unique-request-id
```

Quy tắc:

| ID       | Điều kiện                                | Kết quả                        |
| -------- | ---------------------------------------- | ------------------------------ |
| IDEM-001 | Key mới                                  | Xử lý request.                 |
| IDEM-002 | Key cũ, payload giống                    | Trả lại kết quả cũ.            |
| IDEM-003 | Key cũ, payload khác                     | Reject conflict.               |
| IDEM-004 | Request đang xử lý                       | Không xử lý trùng đồng thời.   |
| IDEM-005 | Request thất bại trước commit            | Có thể retry theo chính sách.  |
| IDEM-006 | Request đã commit nhưng response timeout | Retry không tạo nghiệp vụ mới. |

**[Cần chốt IDEM-CD01]** Thời gian lưu idempotency key.

Đề xuất mặc định: 24 giờ cho các request tài chính, nhưng cần xác định thêm cách bảo vệ chống trùng lâu dài bằng unique reference và quan hệ nghiệp vụ.

## **5.7. Timezone & Date Range**

**ID:** `BR-011`, `PRD-FIN-011`.

### **5.7.1. Date Fields**

| Field        | Ý nghĩa                     |
| ------------ | --------------------------- |
| `occurredAt` | Thời điểm nghiệp vụ xảy ra. |
| `createdAt`  | Thời điểm tạo bản ghi.      |
| `updatedAt`  | Thời điểm cập nhật bản ghi. |
| `reversedAt` | Thời điểm hoàn tác, nếu có. |

### **5.7.2. Storage Policy**

- Backend lưu timestamp theo UTC.
- Mặc định timezone: `Asia/Ho_Chi_Minh`.
- Frontend hiển thị theo timezone người dùng.
- Không thay đổi timestamp lịch sử khi timezone thay đổi.

### **5.7.3. Half-open Interval**

Tất cả truy vấn ngày phải sử dụng:

\\[ [from,to) \\]

Tương đương:

```javascript
{
  occurredAt: {
    $gte: fromUtc,
    $lt: toUtc
  }
}
```

`fromUtc` và `toUtc` phải được tính từ ngày địa phương và timezone, không được cộng cố định 24 giờ nếu xử lý timezone có DST trong tương lai.

## **5.8. Budget Period Constraints**

**ID:** `BR-008`, `PRD-FIN-012`.

- Budget chỉ tính Expense hợp lệ.
- Không tính Income.
- Không tính Transfer.
- Không tính tác động của Expense đã hoàn tác.
- Khi Edit hoặc Reverse, số liệu ngân sách phải được tính lại.
- Mỗi budget phải có khoảng thời gian rõ ràng.
- Không được sử dụng giao dịch thuộc user khác.

## **5.9. Data Ownership & Integrity**

**ID:** `BR-006`, `PRD-SEC-001`.

Mọi truy vấn tài nguyên phải kiểm tra đồng thời:

- Resource ID.
- Owner/User ID.
- Resource Status nếu nghiệp vụ yêu cầu.

Không chỉ tìm tài nguyên theo `_id` rồi mới tin rằng người dùng có quyền truy cập.

Đặc biệt kiểm tra ownership cho:

- Wallet.
- Category.
- Transaction.
- Ledger Entry.
- Budget.
- User Profile.

Đối với tài nguyên không tồn tại hoặc không thuộc quyền sở hữu, có thể trả về `404 Not Found` để hạn chế tiết lộ sự tồn tại của tài nguyên.

# **6. NON-FUNCTIONAL REQUIREMENTS & RELEASE READINESS**

## **6.1. Non-Functional Requirements – NFR Mapping**

Giữ nguyên 14 mã NFR từ PLAN.MD.

| NFR     | Nhóm            | Yêu cầu sản phẩm                                                   | Mức ưu tiên |
| ------- | --------------- | ------------------------------------------------------------------ | ----------- |
| NFR-001 | Performance     | API thông thường phải phản hồi nhanh trong điều kiện tải xác định. | High        |
| NFR-002 | Performance     | Backend hỗ trợ phân trang và lọc.                                  | High        |
| NFR-003 | Security        | Truyền dữ liệu qua HTTPS/TLS.                                      | Critical    |
| NFR-004 | Security        | Hash mật khẩu bằng Argon2id hoặc thuật toán phù hợp.               | Critical    |
| NFR-005 | Security        | Authentication và Authorization phía Backend.                      | Critical    |
| NFR-006 | Security        | Phòng chống XSS, CSRF, NoSQL Injection, brute-force.               | Critical    |
| NFR-007 | Privacy         | Thu thập dữ liệu cá nhân tối thiểu.                                | High        |
| NFR-008 | Integrity       | Transaction và Ledger nhất quán.                                   | Critical    |
| NFR-009 | Availability    | Có backup và recovery.                                             | Critical    |
| NFR-010 | Scalability     | Hỗ trợ tăng trưởng dữ liệu và người dùng.                          | Medium      |
| NFR-011 | Maintainability | Backend phân module và có kiểm thử.                                | High        |
| NFR-012 | Compatibility   | Responsive trên trình duyệt phổ biến.                              | High        |
| NFR-013 | Usability       | Ghi nhận giao dịch đơn giản, dễ hiểu.                              | High        |
| NFR-014 | Observability   | Có log, monitoring và cảnh báo lỗi.                                | High        |

Nguồn: PLAN.MD, mục Non-Functional Requirements.&#x20;

PLAN.MD.txt



### **6.1.1. Security Standards**

**PRD-NFR-001:** Sử dụng OWASP ASVS 5.0.0 làm cơ sở xây dựng checklist bảo mật.

**PRD-NFR-002:** Rà soát OWASP API Security Top 10.

**PRD-NFR-003:** Kiểm tra BOLA trên tất cả endpoint có truy cập tài nguyên theo ID.

**PRD-NFR-004:** Refresh Token phải được hash khi lưu trữ.

**PRD-NFR-005:** Không lưu JWT/Refresh Token, password hoặc OTP trong application log.

**PRD-NFR-006:** Áp dụng rate limiting cho các endpoint nhạy cảm.

**PRD-NFR-007:** Kiểm soát CSRF khi sử dụng cookie authentication.

**PRD-NFR-008:** Có cơ chế chống NoSQL Injection và validation dữ liệu đầu vào.

### **6.1.2. Performance**

PLAN.MD đề xuất các mục tiêu ban đầu sau, nhưng chưa phải benchmark đã xác nhận:

| Metric                 | Proposed Target |
| ---------------------- | --------------- |
| API Read p95           | ≤ 500 ms        |
| API Write p95          | ≤ 800 ms        |
| Dashboard p95          | ≤ 1.500 ms      |
| First Contentful Paint | ≤ 2 giây        |
| Default Page Size      | 20 records      |

Concurrent Users và Data Volume vẫn cần xác nhận. Không sử dụng các con số này làm cam kết SLA khi chưa kiểm thử tải thực tế.

### **6.1.3. Backup & Recovery**

**[Cần chốt NFR-CD01]** RPO.

**[Cần chốt NFR-CD02]** RTO.

**[Cần chốt NFR-CD03]** Backup Retention.

Đề xuất mặc định để đưa vào thảo luận:

- Backup tự động hằng ngày.
- Mã hóa backup.
- Kiểm soát quyền truy cập backup.
- Có bản backup trước khi nâng cấp hệ thống lớn.
- Thực hiện kiểm thử Restore.
- Chưa công bố RPO/RTO như cam kết production cho đến khi xác nhận khả năng vận hành thực tế.

## **6.2. Risk Traceability – R01 đến R14**

| Risk ID | Rủi ro                             | Biện pháp                                 | Phạm vi Release                     |
| ------- | ---------------------------------- | ----------------------------------------- | ----------------------------------- |
| R01     | Sai số tính toán tiền tệ           | Integer minor units, BigInt, validation   | P0 – Gate                           |
| R02     | Số dư không đồng nhất              | Ledger, ACID, reconciliation              | P0 – Gate                           |
| R03     | BOLA / truy cập dữ liệu người khác | Ownership check mọi API                   | P0 – Gate                           |
| R04     | Refresh Token bị đánh cắp          | Rotation, hash, HttpOnly, reuse detection | P0 – Gate                           |
| R05     | MongoDB transaction cấu hình sai   | Replica set và kiểm thử ACID              | P0 – Gate                           |
| R06     | Giao dịch trùng khi retry          | Idempotency-Key, unique constraint        | P0 – Gate                           |
| R07     | Query MongoDB chậm                 | Index, pagination, aggregation            | P0 – Gate                           |
| R08     | Scope Creep                        | Change Request và Product Backlog         | P0 – Gate                           |
| R09     | OCR nhận diện sai                  | Preview và xác nhận OCR                   | Post-MVP                            |
| R10     | AI phân loại sai                   | AI chỉ gợi ý, user xác nhận               | Post-MVP                            |
| R11     | Rò rỉ dữ liệu qua log/AI           | Mask dữ liệu và kiểm soát log             | P0 đối với log; Post-MVP đối với AI |
| R12     | Backup không thể Restore           | Kiểm thử khôi phục và chốt RPO/RTO        | P0 – Gate                           |
| R13     | Tỷ giá làm sai báo cáo lịch sử     | Lưu tỷ giá lịch sử                        | Post-MVP                            |
| R14     | Phụ thuộc dịch vụ bên thứ ba       | Timeout, retry, circuit breaker khi cần   | Theo dịch vụ sử dụng                |

**Nguyên tắc:** R09, R10 và R13 là các rủi ro gắn với tính năng chưa thuộc MVP. Không được mở rộng scope P0 chỉ để triển khai biện pháp dành cho các chức năng Post-MVP.

R11 vẫn là rủi ro P0 đối với log, thông tin xác thực và dữ liệu cá nhân.&#x20;

PLAN.MD.txt



## **6.3. Test Case Traceability – TC-001 đến TC-012**

Đây là danh sách test case gốc, không thay đổi mã và nội dung nghiệp vụ.

| Test ID | Test Scenario                                          | Expected Result                                          | PRD Mapping            |
| ------- | ------------------------------------------------------ | -------------------------------------------------------- | ---------------------- |
| TC-001  | Tạo giao dịch với số tiền âm                           | Reject                                                   | BR-002, FR-008, FR-009 |
| TC-002  | Chi tiêu vượt số dư ví                                 | Theo chính sách số dư âm đã xác định                     | BR-007, FR-009         |
| TC-003  | Chuyển tiền giữa hai ví                                | Cả hai số dư cập nhật chính xác                          | BR-005, FR-010         |
| TC-004  | Chuyển tiền nhưng một thao tác database thất bại       | Rollback toàn bộ                                         | BR-007, FR-010         |
| TC-005  | Người A truy cập ví người B                            | Không được phép                                          | BR-006, FR-005         |
| TC-006  | Gửi API tạo giao dịch hai lần với cùng Idempotency Key | Không tạo giao dịch trùng                                | BR-010, FR-008, FR-009 |
| TC-007  | Hoàn tác giao dịch                                     | Số dư được phục hồi chính xác                            | BR-012, FR-011         |
| TC-008  | Sửa giao dịch đã ghi nhận                              | Ledger và Audit History nhất quán                        | BR-009, BR-010, FR-011 |
| TC-009  | Giao dịch vào thời điểm chuyển ngày                    | Báo cáo đúng múi giờ                                     | BR-011, FR-015         |
| TC-010  | Báo cáo theo danh mục                                  | Tổng số liệu khớp với Ledger                             | BR-007, BR-008, FR-016 |
| TC-011  | Hai request đồng thời sử dụng cùng số dư               | Không phát sinh chi tiêu vượt giới hạn do race condition | BR-007, FR-009         |
| TC-012  | Khôi phục database từ backup                           | Dữ liệu phục hồi đáp ứng RPO/RTO đã thống nhất           | NFR-009                |

Nguồn: PLAN.MD – Testing Strategy.&#x20;

PLAN.MD.txt



## **6.4. Go / No-Go Criteria**

### **6.4.1. Go Criteria**

MVP chỉ được phép Release khi đáp ứng toàn bộ điều kiện quan trọng:

| ID     | Điều kiện                                                   | Evidence                       |
| ------ | ----------------------------------------------------------- | ------------------------------ |
| GO-001 | FR-001 đến FR-016 được triển khai và kiểm thử theo scope    | Requirement Test Report        |
| GO-002 | BR-001 đến BR-012 được thực thi đúng                        | Business Rule Validation       |
| GO-003 | NFR-003 đến NFR-009 đạt yêu cầu bảo mật và toàn vẹn         | Security/Integrity Report      |
| GO-004 | Không có lỗi nghiêm trọng liên quan số dư                   | TC-001, TC-002, TC-007, TC-011 |
| GO-005 | Transfer đảm bảo hai bút toán nguyên tử                     | TC-003, TC-004                 |
| GO-006 | Không có BOLA đã biết chưa được xử lý                       | TC-005                         |
| GO-007 | Idempotency hoạt động đúng                                  | TC-006                         |
| GO-008 | Edit và Reverse bảo toàn lịch sử                            | TC-007, TC-008                 |
| GO-009 | Báo cáo đúng timezone                                       | TC-009                         |
| GO-010 | Báo cáo đối chiếu đúng Ledger                               | TC-010                         |
| GO-011 | Không xảy ra race condition làm sai số dư                   | TC-011                         |
| GO-012 | Database có thể khôi phục                                   | TC-012                         |
| GO-013 | MongoDB production-like environment hỗ trợ ACID transaction | Deployment Validation          |
| GO-014 | Audit Log và monitoring hoạt động                           | Audit/Monitoring Evidence      |

### **6.4.2. No-Go Criteria**

Release Blocker

Không được phát hành MVP nếu xảy ra một trong các trường hợp:

1. Số dư ví không khớp với Ledger.
2. Transfer chỉ ghi nhận một phía.
3. Có thể tạo giao dịch trùng do retry.
4. Người dùng truy cập được dữ liệu tài chính của người khác.
5. Có thể sửa hoặc xóa vật lý Ledger Entry đã ghi nhận.
6. Edit/Reverse không bảo đảm atomicity.
7. Race condition làm phát sinh chi tiêu vượt giới hạn đã chốt.
8. Báo cáo sai số liệu do timezone hoặc giao dịch đã hoàn tác.
9. Không có khả năng khôi phục dữ liệu.
10. Có lỗ hổng bảo mật nghiêm trọng chưa được xử lý.

**Điều kiện quan trọng:** TC-002 và TC-012 không thể được nghiệm thu cuối cùng khi chính sách số dư âm hoặc RPO/RTO chưa được thống nhất.

## **6.5. Open Decisions – Các vấn đề cần chốt**

Đây là danh sách quyết định quan trọng cần Product Owner/Stakeholder phê duyệt trước khi khóa PRD.

| ID     | Vấn đề                  | Phương án mặc định đề xuất                            | Priority |
| ------ | ----------------------- | ----------------------------------------------------- | -------- |
| CD-001 | Negative Balance        | Không cho phép số dư âm                               | Critical |
| CD-002 | Budget Overlap          | Không cho phép overlap cùng user/category             | High     |
| CD-003 | Access Token TTL        | 15 phút                                               | High     |
| CD-004 | Refresh Token TTL       | 7 ngày                                                | High     |
| CD-005 | Email Verification      | Bắt buộc trước login                                  | High     |
| CD-006 | RPO                     | Chưa xác định, cần thống nhất                         | Critical |
| CD-007 | RTO                     | Chưa xác định, cần thống nhất                         | Critical |
| CD-008 | Backup Retention        | Đề xuất 30 ngày để thảo luận                          | High     |
| CD-009 | Wallet Archive          | Giữ nguyên số dư và lịch sử, chặn giao dịch mới       | High     |
| CD-010 | Category Duplicate      | Không cho phép trùng tên cùng loại trong một user     | Medium   |
| CD-011 | Budget Warning          | 80%                                                   | Medium   |
| CD-012 | Budget Exceeded         | Cho phép ghi nhận chi tiêu nếu ví đủ số dư            | High     |
| CD-013 | Currency MVP            | Chỉ VND                                               | High     |
| CD-014 | Idempotency TTL         | Đề xuất 24 giờ                                        | High     |
| CD-015 | Transfer Currency       | Chỉ cùng currency                                     | High     |
| CD-016 | Adjust Negative Balance | Không cho phép                                        | High     |
| CD-017 | Audit Log Failure       | Rollback nghiệp vụ tài chính liên quan                | Critical |
| CD-018 | Concurrent Edit         | Optimistic concurrency/version control                | High     |
| CD-019 | Concurrent Refresh      | Atomic rotation và reuse detection                    | High     |
| CD-020 | Maximum Amount          | Xác định giới hạn theo BSON Long/BigInt và validation | High     |

### **6.5.1. Các quyết định cần ưu tiên**

**Nhóm 1 – Financial Integrity**

- CD-001: Negative Balance.
- CD-002: Budget Overlap.
- CD-016: Adjust Negative Balance.
- CD-018: Concurrent Edit.

**Nhóm 2 – Security**

- CD-003: Access Token TTL.
- CD-004: Refresh Token TTL.
- CD-005: Email Verification.
- CD-019: Concurrent Refresh.

**Nhóm 3 – Operations**

- CD-006: RPO.
- CD-007: RTO.
- CD-008: Backup Retention.

**Nhóm 4 – Product Behavior**

- CD-009: Wallet Archive.
- CD-010: Category Duplicate.
- CD-011: Budget Warning.
- CD-012: Budget Exceeded.
- CD-013: Currency MVP.

# **7. HANDOFF CHECKLIST SANG SRS v1.0**

## **7.1. Mục tiêu chuyển giao**

Sau khi PRD được phê duyệt, tài liệu SRS sẽ chuyển các yêu cầu sản phẩm thành đặc tả hệ thống có thể triển khai trực tiếp.

Quan hệ tài liệu:

PLAN.MD v1.0PRD v1.0SRS v1.0Use Case SpecificationActivity DiagramsSequence DiagramsERD and MongoDB SchemaOpenAPI SpecificationDevelopmentTest Plan and QAMVP Release

## **7.2. Checklist nghiệm thu PRD**

**PRD Approval Checklist**

# **30/30**

100% hoàn thành

**A. Product Requirements**

Product Vision và Product Goals được xác nhận.

8 module P0 được xác định đầy đủ.

Out-of-Scope được thống nhất.

FR-001 đến FR-016 được bảo toàn.

BR-001 đến BR-012 được bảo toàn.

NFR-001 đến NFR-014 được bảo toàn.

**B. Business Requirements**

US-01 đến US-07 được giữ nguyên.

US-08 đến US-11 được bổ sung.

Acceptance Criteria có Given/When/Then.

Business Flow cho Income, Expense và Transfer hoàn chỉnh.

Edit, Adjust và Reverse được đặc tả.

Các edge cases và rollback được xác định.

**C. Financial Integrity**

Ledger là Source of Truth.

Append-only Ledger được xác nhận.

amountMinor và BigInt được xác định.

Opening Balance và Balance Formula được xác định.

Atomicity và Idempotency được xác định.

Concurrency và Negative Balance Policy được chốt.

Timezone và khoảng [from,to) được chốt.

**D. Security & Operations**

Ownership Check và BOLA được đặc tả.

Authentication và Refresh Token Rotation được đặc tả.

OWASP ASVS 5.0.0 được đưa vào security checklist.

Audit Log được xác định.

Backup và Restore được xác định.

RPO/RTO được phê duyệt.

**E. Release Readiness**

TC-001 đến TC-012 được giữ nguyên.

R01 đến R14 được truy vết.

Critical risks có biện pháp kiểm soát.

Go/No-Go criteria được phê duyệt.

Không còn quyết định Critical chưa chốt.

Reset checklist

## **7.3. Deliverables cần xây dựng trong SRS**

| STT | Deliverable              | Nội dung                                                    |
| --- | ------------------------ | ----------------------------------------------------------- |
| 01  | System Overview          | System Context, Actors, System Boundary                     |
| 02  | Use Case Diagram         | Các Use Case của 8 module                                   |
| 03  | Use Case Specification   | Main Flow, Alternative Flow, Exception Flow                 |
| 04  | Activity Diagram         | Luồng nghiệp vụ quan trọng                                  |
| 05  | Sequence Diagram         | API interaction và transaction flow                         |
| 06  | ERD                      | Quan hệ User, Wallet, Category, Transaction, Ledger, Budget |
| 07  | MongoDB Schema           | Collection, Field, Data Type, Validation                    |
| 08  | Index Specification      | Unique Index, Compound Index, TTL Index                     |
| 09  | API Specification        | RESTful API và OpenAPI 3.x                                  |
| 10  | Error Handling           | HTTP Status, Error Code, Validation                         |
| 11  | Security Specification   | Authentication, Authorization, BOLA, CSRF                   |
| 12  | Test Specification       | Unit, Integration, API, E2E, Security                       |
| 13  | Deployment Specification | MongoDB Replica Set, Environment, Backup                    |
| 14  | Requirement Traceability | FR ↔ SRS ↔ API ↔ ERD ↔ TC                                   |

## **7.4. Định hướng ERD cho SRS**

Các Entity cần được đặc tả:

| Entity       | Vai trò             | Quan hệ chính                             |
| ------------ | ------------------- | ----------------------------------------- |
| User         | Tài khoản           | 1-N Wallet, Category, Transaction, Budget |
| RefreshToken | Phiên đăng nhập     | N-1 User                                  |
| Wallet       | Ví tài chính        | N-1 User                                  |
| Category     | Danh mục            | N-1 User                                  |
| Transaction  | Nghiệp vụ tài chính | N-1 User                                  |
| LedgerEntry  | Bút toán            | N-1 Transaction, N-1 Wallet               |
| Budget       | Ngân sách           | N-1 User, N-1 Category                    |
| AuditLog     | Nhật ký nghiệp vụ   | N-1 User                                  |

**Các điểm phải làm rõ trong ERD:**

1. Quan hệ giữa Transaction và LedgerEntry.
2. Cấu trúc liên kết Original Transaction và Reversal Transaction.
3. Cách lưu Transfer với hai Ledger Entries.
4. Cách lưu Adjust.
5. Cách bảo toàn lịch sử khi Archive Wallet hoặc Category.
6. Cách lưu Audit History của Edit.
7. Cách chống trùng Idempotency Key.
8. Cơ chế kiểm soát concurrency.

## **7.5. Định hướng OpenAPI cho SRS**

Các nhóm endpoint kế thừa từ PLAN.MD:

| Module      | Endpoint Group            | Operations                                      |
| ----------- | ------------------------- | ----------------------------------------------- |
| Auth        | `/auth/*`                 | Register, Login, Refresh, Logout, Verify, Reset |
| User        | `/users/me`               | GET, PATCH                                      |
| Wallet      | `/wallets/*`              | GET, POST, PATCH, Archive                       |
| Category    | `/categories/*`           | GET, POST, PATCH, Archive                       |
| Transaction | `/transactions/*`         | GET, POST, PATCH, Reverse                       |
| Transfer    | `/transactions/transfers` | POST                                            |
| Budget      | `/budgets/*`              | GET, POST, PATCH                                |
| Dashboard   | `/dashboard/summary`      | GET                                             |
| Report      | `/reports/*`              | GET                                             |

**API Design Requirements:**

- `API-001`: Tất cả API sử dụng prefix `/api/v1`.
- `API-002`: API tài chính yêu cầu Bearer Access Token.
- `API-003`: Request tài chính hỗ trợ `Idempotency-Key`.
- `API-004`: API phải có input validation.
- `API-005`: Response tiền tệ sử dụng string cho `amountMinor`.
- `API-006`: API có quy ước Error Response thống nhất.
- `API-007`: Resource ID phải được kiểm tra ownership.
- `API-008`: API truy vấn danh sách hỗ trợ pagination.
- `API-009`: API thời gian phải thống nhất timezone và date-range convention.
- `API-010`: API không cung cấp thao tác sửa/xóa trực tiếp Ledger Entry.

# **8. PRD APPROVAL & VERSION CONTROL**

## **8.1. Approval Status**

| Vai trò            | Trách nhiệm                             | Trạng thái |
| ------------------ | --------------------------------------- | ---------- |
| Product Owner      | Phê duyệt phạm vi và nghiệp vụ          | Pending    |
| Business Analyst   | Xác nhận Business Rules và AC           | Pending    |
| System Analyst     | Xác nhận tính khả thi kỹ thuật          | Pending    |
| Backend Developer  | Review Ledger, Transaction và API       | Pending    |
| Frontend Developer | Review UX và nghiệp vụ UI               | Pending    |
| QA Engineer        | Review Acceptance Criteria và Test Case | Pending    |

## **8.2. Version History**

| Version | Date       | Description                |
| ------- | ---------- | -------------------------- |
| 1.0     | 30/12/2026 | Initial PRD draft – MVP P0 |

## **8.3. Kết luận và khuyến nghị**

PRD v1.0 đã thiết lập phạm vi sản phẩm PFMS theo 8 module P0, giữ nguyên hệ thống mã yêu cầu gốc và bổ sung các đặc tả cần thiết để chuyển tiếp sang SRS.

Ba quyết định kiến trúc nghiệp vụ quan trọng nhất cần được bảo vệ trong toàn bộ quá trình phát triển:

**1. Financial Data Integrity**

Transaction và Ledger là nguồn dữ liệu gốc. Không sửa hoặc xóa vật lý bút toán tài chính đã ghi nhận.

**2. Atomicity & Idempotency**

Tất cả nghiệp vụ làm thay đổi số dư phải bảo đảm tính nguyên tử, chống thực hiện trùng và kiểm soát concurrency.

**3. Security & Ownership**

Mọi tài nguyên tài chính phải được bảo vệ bằng Authentication, Authorization và Ownership Check ở Backend.

### **Thứ tự triển khai tài liệu tiếp theo**

1. **PRD v1.0 – Product Requirements**

   Current document

   Xác định sản phẩm cần làm gì và điều kiện nghiệm thu.
2. **SRS v1.0 – Software Requirements Specification**

   Đặc tả hệ thống hoạt động như thế nào, các Use Case, luồng xử lý và yêu cầu kỹ thuật.
3. **Database Design & ERD**

   Hoàn thiện MongoDB Schema, quan hệ dữ liệu, Index và Ledger Model.
4. **API Specification – OpenAPI 3.x**

   Đặc tả endpoint, Request, Response, Validation, Authentication và Error Codes.
5. **Technical Design & Sprint Backlog**

   Chia module, thiết kế cấu trúc MERN, phân công công việc và kế hoạch kiểm thử.

**Khuyến nghị cuối cùng:** Chưa nên bắt đầu triển khai Transaction API hoặc thiết kế ERD chi tiết trước khi chốt Negative Balance, Budget Overlap, Token TTL và cách xử lý Edit/Reverse. Đây là những quyết định có ảnh hưởng trực tiếp đến mô hình dữ liệu và tính đúng đắn tài chính.

PRD này là bản dự thảo để review; chỉ chuyển trạng thái thành Approved v1.0 sau khi các quyết định Critical được xác nhận.

*End of Document – Personal Finance Management System PRD v1.0.*
