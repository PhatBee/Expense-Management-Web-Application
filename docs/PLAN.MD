# **KẾ HOẠCH TỔNG THỂ DỰ ÁN**

# **PERSONAL FINANCE MANAGEMENT SYSTEM**

SYSTEM ANALYSIS & BUSINESS ANALYSIS • MERN STACK • PROJECT INITIATION DOCUMENT

MVP + Post-MVP

MERN Stack

Technical Planning

Version 1.0

## **1. Tổng quan dự án**

### **1.1. Giới thiệu**

**Personal Finance Management System (PFMS)** là ứng dụng web quản lý tài chính cá nhân, cho phép người dùng quản lý ví tiền, tài khoản, giao dịch thu – chi, danh mục chi tiêu, ngân sách và theo dõi tình hình tài chính thông qua các báo cáo trực quan.

Hệ thống hướng đến việc giúp người dùng:

- Theo dõi dòng tiền cá nhân một cách tập trung.
- Kiểm soát thu nhập và chi tiêu theo từng danh mục.
- Thiết lập ngân sách và hạn chế chi tiêu vượt mức.
- Phân tích thói quen tài chính dựa trên dữ liệu lịch sử.
- Từng bước ứng dụng AI và tự động hóa để giảm thao tác nhập liệu.

### **1.2. Mục tiêu sản phẩm**

| Mục tiêu           | Mô tả                                                                   |
| ------------------ | ----------------------------------------------------------------------- |
| Financial Tracking | Theo dõi toàn bộ giao dịch thu, chi và chuyển tiền.                     |
| Budget Control     | Thiết lập, theo dõi và kiểm soát ngân sách.                             |
| Financial Insights | Cung cấp báo cáo, thống kê và xu hướng tài chính.                       |
| Data Security      | Bảo vệ dữ liệu tài chính và quyền riêng tư.                             |
| Automation         | Giảm thao tác thủ công bằng OCR, AI và nhắc nhở.                        |
| Scalability        | Có khả năng mở rộng tính năng mà không phải thay đổi toàn bộ kiến trúc. |

### **1.3. Định hướng kiến trúc và phạm vi**

Đề xuất triển khai theo mô hình **Modular Monolith** trên MERN Stack.

- MVP tập trung vào tính chính xác của dữ liệu tài chính và nghiệp vụ cốt lõi.
- Post-MVP bổ sung AI, OCR, phân tích nâng cao và tích hợp bên ngoài.
- Không triển khai microservices, event-driven architecture phức tạp hoặc các hệ thống tài chính có tính chất ngân hàng ngay từ đầu.

**Nguyên tắc thiết kế quan trọng:** Dữ liệu giao dịch là nguồn dữ liệu gốc (Source of Truth). Số dư, báo cáo và ngân sách phải được tính toán nhất quán từ dữ liệu này, không phụ thuộc vào kết quả AI.

## **2. Phạm vi và phân tầng tính năng**

### **2.1. Feature Matrix – MVP vs Post-MVP**

Phân loại theo mức độ ưu tiên:

- **P0:** Bắt buộc để MVP vận hành.
- **P1:** Nên có sau khi MVP ổn định.
- **P2:** Tính năng nâng cao, phụ thuộc dữ liệu và tích hợp bên ngoài.

| Module          | Chức năng                                    | MVP | Post-MVP | Priority |
| --------------- | -------------------------------------------- | --- | -------- | -------- |
| Authentication  | Đăng ký, đăng nhập, đăng xuất                | ✓   |          | P0       |
| Authentication  | Refresh token, xác minh email, quên mật khẩu | ✓   |          | P0       |
| User Profile    | Hồ sơ, thông tin cá nhân, thiết lập tiền tệ  | ✓   |          | P0       |
| Wallet          | Tạo, sửa, xóa, xem ví/tài khoản              | ✓   |          | P0       |
| Wallet          | Tiền mặt, ngân hàng, ví điện tử              | ✓   |          | P0       |
| Transaction     | Ghi nhận thu nhập                            | ✓   |          | P0       |
| Transaction     | Ghi nhận chi tiêu                            | ✓   |          | P0       |
| Transaction     | Chỉnh sửa, xóa, tìm kiếm, lọc                | ✓   |          | P0       |
| Transaction     | Chuyển tiền giữa các ví                      | ✓   |          | P0       |
| Category        | Danh mục thu và chi mặc định                 | ✓   |          | P0       |
| Category        | Danh mục tùy chỉnh                           | ✓   |          | P0       |
| Budget          | Thiết lập ngân sách theo tháng/danh mục      | ✓   |          | P0       |
| Budget          | Theo dõi mức sử dụng ngân sách               | ✓   |          | P0       |
| Dashboard       | Tổng thu, tổng chi, số dư                    | ✓   |          | P0       |
| Report          | Báo cáo thu chi theo thời gian               | ✓   |          | P0       |
| Report          | Biểu đồ theo danh mục                        | ✓   |          | P0       |
| Notification    | Nhắc ngân sách cơ bản                        |     | ✓        | P1       |
| AI              | Gợi ý phân loại giao dịch                    |     | ✓        | P1       |
| AI              | Phân tích và đề xuất tiết kiệm               |     | ✓        | P2       |
| OCR             | Quét hóa đơn, trích xuất thông tin           |     | ✓        | P1       |
| Import          | Import CSV/Excel/Bank Statement              |     | ✓        | P1       |
| Saving Goal     | Mục tiêu tiết kiệm                           |     | ✓        | P1       |
| Debt Management | Quản lý khoản vay và khoản nợ                |     | ✓        | P1       |
| Currency        | Đa tiền tệ và tỷ giá                         |     | ✓        | P1       |
| Analytics       | Cảnh báo giao dịch bất thường                |     | ✓        | P2       |
| Export          | Xuất báo cáo CSV/Excel/PDF                   |     | ✓        | P1       |
| Integration     | Đồng bộ dữ liệu với dịch vụ bên ngoài        |     | ✓        | P2       |
| AI Assistant    | Trợ lý hỏi đáp về tình hình tài chính        |     | ✓        | P2       |

### **2.2. Phạm vi MVP chi tiết**

MVP nên bao gồm 8 module chính.

P0

**Core MVP Modules**

**1. Authentication**

Quản lý tài khoản và xác thực.

**2. Wallet Management**

Quản lý ví và tài khoản.

**3. Transactions**

Quản lý thu, chi, chuyển tiền.

**4. Categories**

Quản lý danh mục thu chi.

**5. Budgets**

Quản lý ngân sách.

**6. Dashboard**

Tổng quan tài chính.

**7. Reports**

Thống kê và báo cáo.

**8. User Settings**

Hồ sơ và thiết lập cá nhân.

**Các màn hình MVP đề xuất:**

1. Landing Page.
2. Register / Login / Forgot Password.
3. Dashboard.
4. Wallet Management.
5. Transaction Management.
6. Category Management.
7. Budget Management.
8. Financial Reports.
9. Profile & Settings.

### **2.3. Out-of-scope**

Để tránh Scope Creep, các chức năng sau không thuộc phạm vi MVP:

| Chức năng                                | Lý do chưa triển khai                                                |
| ---------------------------------------- | -------------------------------------------------------------------- |
| Kết nối trực tiếp tài khoản ngân hàng    | Phụ thuộc API, đối tác và quy trình cấp quyền.                       |
| Thanh toán trực tuyến                    | Phát sinh nghiệp vụ thanh toán, đối soát và yêu cầu bảo mật cao hơn. |
| Chuyển tiền thật giữa các tài khoản      | MVP chỉ mô phỏng chuyển tiền trong hệ thống quản lý cá nhân.         |
| Quản lý chứng khoán, cổ phiếu, Crypto    | Mở rộng thành hệ thống quản lý tài sản đầu tư.                       |
| Tư vấn đầu tư tự động                    | Có rủi ro pháp lý và tài chính.                                      |
| AI Agent tự động thực hiện giao dịch     | Không cần thiết và có rủi ro lớn.                                    |
| Chia sẻ ví và quản lý tài chính gia đình | Cần bổ sung cơ chế phân quyền nhiều người.                           |
| Microservices                            | Tăng độ phức tạp triển khai và vận hành.                             |
| Mobile Application Native                | Ưu tiên Web Responsive trước.                                        |

### **2.4. Feature dependency**

Một số chức năng không nên triển khai độc lập vì phụ thuộc dữ liệu từ module khác.

```mermaid
flowchart TD
    AUTH[Authentication] --> USER[User Profile]
    USER --> WALLET[Wallet Management]
    USER --> CAT[Category Management]
    
    WALLET --> TRANS[Transaction Management]
    CAT --> TRANS
    
    TRANS --> BUDGET[Budget Management]
    TRANS --> DASH[Dashboard]
    TRANS --> REPORT[Financial Reports]
    BUDGET --> DASH
    
    TRANS --> AI[AI Classification]
    TRANS --> OCR[OCR Import]
    TRANS --> GOAL[Saving Goals]
    TRANS --> ANOMALY[Anomaly Detection]

    style AUTH fill:#d1fae5,stroke:#059669,color:#000
    style TRANS fill:#d1fae5,stroke:#059669,color:#000
    style REPORT fill:#dbeafe,stroke:#2563eb,color:#000
```

**Thứ tự phụ thuộc:** Authentication → Wallet/Category → Transaction → Budget → Dashboard/Reports → Automation/AI.

# **3. Phân tích nghiệp vụ (Business Analysis)**

## **3.1. User Personas**

### **Persona 1 – Sinh viên / Người mới đi làm**

[portrait of Asian female student studying at university library](https://images.openai.com/static-rsc-4/RpinItWALwcCLGwKZxeA5-1rJgvbLSTSH0twfNlLAIgCJemp5Ln_4Ayv2KrbD8n8rvWzKHpkTlgGCGsDNkxZoe-f7pI4XwEyxNdadYGoLoL_2NIWCGUxD1C6IIXxQ44im2JH0cLLR1m5mB9Dmomgyhu0kZYyqTt0rQYtrduwdbk2WSWuKggCpR1h-BgV8R8M?purpose=inline)

**Basic User**

- Độ tuổi tham khảo: 18–25.
- Thu nhập chưa ổn định.
- Sử dụng tiền mặt, tài khoản ngân hàng và ví điện tử.
- Muốn biết tiền đã chi vào đâu.

**Pain Points:**

- Không nhớ các khoản chi nhỏ hằng ngày.
- Khó kiểm soát chi tiêu cuối tháng.
- Chưa có thói quen lập ngân sách.
- Ghi chép thủ công mất thời gian.

**Nhu cầu:** Ghi nhận giao dịch nhanh, xem số dư và báo cáo chi tiêu đơn giản.

### **Persona 2 – Nhân viên văn phòng**

[Asian businessman male portrait sitting at his desk](https://images.openai.com/static-rsc-4/GP2Ede_AdbxsmEAIufcsEwKFjZIxX4FgGrUq3Z0rLTtycO3XcjPWzQpj-_7wA2suLTwLAKpUGQw2d1geRsCv5pK4Bi5N3-hwonVWtRpsLMMeM5tc6TxZjZhShtj9YLABGFD6P2sXd4t9gVnzuYIQ9-IPRZqy0IQE1oOTI3qsef2H9TY1A1fdCxyMxXuNloCZ?purpose=inline)

**Regular User**

- Độ tuổi tham khảo: 23–35.
- Có thu nhập hằng tháng.
- Có nhiều khoản chi định kỳ.
- Sử dụng nhiều tài khoản thanh toán.

**Pain Points:**

- Khó theo dõi tổng tài sản ở nhiều ví.
- Không kiểm soát được ngân sách theo danh mục.
- Khó so sánh chi tiêu giữa các tháng.
- Không có cảnh báo khi chi tiêu vượt kế hoạch.

**Nhu cầu:** Quản lý nhiều ví, ngân sách theo tháng, báo cáo và nhắc nhở.

### **Persona 3 – Người quản lý tài chính cá nhân**

[How PDs Actually Compare IMGs vs US Grads on Rank List Night](https://images.openai.com/static-rsc-4/jiTgtRcR7nkuOOZ6rHJxHstmYNS0ecWDiXFnf1k-zRa1Mzf-Rc3kKyVxp-iurqfjmZ3mO1CyKKkpMKpjJvnJtY70DjxJn3ukdG8L5RBlWOi0QOY2qfErEaAlHFTBRgTCcZqxz7xd-u4kPSmIb2f0CdajvoFaT1CDpWLHybu9H_8?purpose=inline)

**Advanced User**

- Có nhiều nguồn thu nhập.
- Có mục tiêu tiết kiệm hoặc khoản vay.
- Muốn phân tích tài chính dài hạn.
- Quan tâm đến bảo mật và quyền riêng tư.

**Pain Points:**

- Khó tổng hợp dữ liệu tài chính từ nhiều nguồn.
- Khó theo dõi tiến độ mục tiêu tiết kiệm.
- Không nhận biết kịp thời các giao dịch bất thường.
- Cần khả năng xuất và lưu trữ dữ liệu.

**Nhu cầu:** Báo cáo nâng cao, mục tiêu tiết kiệm, nhập dữ liệu tự động và cảnh báo thông minh.

## **3.2. Functional Requirements (FR)**

Đề xuất mã hóa yêu cầu để thuận tiện chuyển sang SRS.

| Module      | Requirement ID | Functional Requirement                    |
| ----------- | -------------- | ----------------------------------------- |
| Auth        | FR-001         | Đăng ký tài khoản bằng email và mật khẩu. |
| Auth        | FR-002         | Đăng nhập, đăng xuất và refresh token.    |
| Auth        | FR-003         | Xác minh email và khôi phục mật khẩu.     |
| User        | FR-004         | Xem và cập nhật hồ sơ cá nhân.            |
| Wallet      | FR-005         | Tạo, xem, cập nhật và lưu trữ ví.         |
| Wallet      | FR-006         | Xem số dư từng ví.                        |
| Category    | FR-007         | Quản lý danh mục thu và chi.              |
| Transaction | FR-008         | Tạo giao dịch thu nhập.                   |
| Transaction | FR-009         | Tạo giao dịch chi tiêu.                   |
| Transaction | FR-010         | Chuyển tiền giữa hai ví.                  |
| Transaction | FR-011         | Cập nhật, hủy và tra cứu giao dịch.       |
| Budget      | FR-012         | Thiết lập ngân sách theo kỳ và danh mục.  |
| Budget      | FR-013         | Theo dõi mức sử dụng ngân sách.           |
| Dashboard   | FR-014         | Hiển thị tổng quan tài chính.             |
| Report      | FR-015         | Thống kê thu chi theo khoảng thời gian.   |
| Report      | FR-016         | Thống kê chi tiêu theo danh mục.          |

Post-MVP sẽ bổ sung mã FR tiếp theo, không thay đổi các mã đã phát hành.

## **3.3. User Stories và Acceptance Criteria**

### **US-01: Đăng ký tài khoản**

**As a** người dùng mới,

**I want** đăng ký tài khoản bằng email và mật khẩu,

**So that** tôi có thể sử dụng hệ thống để quản lý tài chính cá nhân.

Acceptance Criteria:

- AC1: Email phải đúng định dạng và chưa được đăng ký.
- AC2: Mật khẩu phải đáp ứng chính sách bảo mật.
- AC3: Mật khẩu được hash trước khi lưu vào database.
- AC4: Hệ thống gửi email xác minh.
- AC5: Không cho phép đăng nhập khi chưa đáp ứng điều kiện xác minh tài khoản (theo chính sách được chọn).

### **US-02: Quản lý ví**

**As a** người dùng,

**I want** tạo nhiều ví tài chính,

**So that** tôi có thể theo dõi tiền ở các nguồn khác nhau.

Acceptance Criteria:

- AC1: Người dùng có thể tạo ví tiền mặt, ngân hàng hoặc ví điện tử.
- AC2: Mỗi ví có tên, loại ví, tiền tệ và số dư ban đầu.
- AC3: Người dùng chỉ xem và quản lý ví thuộc quyền sở hữu của mình.
- AC4: Không cho phép xóa ví đang có dữ liệu giao dịch nếu chưa xử lý các ràng buộc liên quan.

### **US-03: Ghi nhận giao dịch chi tiêu**

**As a** người dùng,

**I want** ghi nhận một khoản chi tiêu,

**So that** tôi có thể theo dõi số tiền đã sử dụng.

Acceptance Criteria:

- AC1: Nhập số tiền lớn hơn 0.
- AC2: Chọn ví và danh mục hợp lệ.
- AC3: Ghi nhận ngày giao dịch, mô tả và ghi chú tùy chọn.
- AC4: Số dư ví được cập nhật chính xác.
- AC5: Giao dịch phải thuộc quyền sở hữu của người tạo.

### **US-04: Chuyển tiền giữa các ví**

**As a** người dùng,

**I want** chuyển tiền giữa hai ví của mình,

**So that** tôi có thể quản lý sự dịch chuyển tiền mà không làm sai lệch tổng tài sản.

Acceptance Criteria:

- AC1: Ví nguồn và ví đích phải khác nhau.
- AC2: Hai ví phải thuộc cùng người dùng.
- AC3: Số dư ví nguồn phải đủ.
- AC4: Ghi nhận đồng thời khoản giảm ở ví nguồn và khoản tăng ở ví đích.
- AC5: Nếu một trong hai thao tác thất bại, toàn bộ giao dịch chuyển tiền phải rollback.

### **US-05: Quản lý ngân sách**

**As a** người dùng,

**I want** thiết lập ngân sách cho từng danh mục,

**So that** tôi có thể kiểm soát chi tiêu trong tháng.

Acceptance Criteria:

- AC1: Ngân sách phải lớn hơn 0.
- AC2: Mỗi ngân sách có kỳ áp dụng xác định.
- AC3: Hệ thống tính tổng chi tiêu hợp lệ thuộc ngân sách.
- AC4: Hiển thị số tiền còn lại và tỷ lệ sử dụng.
- AC5: Cập nhật trạng thái khi chi tiêu thay đổi.

### **US-06: Xem Dashboard**

**As a** người dùng,

**I want** xem tổng quan tình hình tài chính,

**So that** tôi có thể nhanh chóng đánh giá tình trạng thu chi.

Acceptance Criteria:

- AC1: Hiển thị tổng thu nhập trong kỳ.
- AC2: Hiển thị tổng chi tiêu trong kỳ.
- AC3: Hiển thị số dư các ví.
- AC4: Có bộ lọc thời gian.
- AC5: Dữ liệu hiển thị phải đồng nhất với dữ liệu giao dịch.

### **US-07: Xem báo cáo**

**As a** người dùng,

**I want** xem báo cáo thu chi theo danh mục và thời gian,

**So that** tôi có thể nhận biết thói quen chi tiêu.

Acceptance Criteria:

- AC1: Có thể chọn ngày bắt đầu và kết thúc.
- AC2: Thống kê tổng thu và tổng chi.
- AC3: Hiển thị phân bổ chi tiêu theo danh mục.
- AC4: Không tính các giao dịch đã hủy hoặc đảo ngược.
- AC5: Kết quả thống kê phải khớp với các giao dịch nguồn.

## **3.4. Business Rules (BR)**

Đây là phần đặc biệt quan trọng đối với hệ thống tài chính. Cần xác định từ đầu để tránh phải thay đổi database và logic nghiệp vụ sau này.

| ID     | Business Rule   | Nội dung                                                     |
| ------ | --------------- | ------------------------------------------------------------ |
| BR-001 | Currency        | Mỗi ví sử dụng một loại tiền tệ cơ sở.                       |
| BR-002 | Positive Amount | Số tiền giao dịch phải lớn hơn 0.                            |
| BR-003 | Income          | Thu nhập làm tăng số dư ví.                                  |
| BR-004 | Expense         | Chi tiêu làm giảm số dư ví.                                  |
| BR-005 | Transfer        | Chuyển tiền không được tính là thu nhập hoặc chi phí.        |
| BR-006 | Ownership       | Người dùng chỉ được truy cập tài nguyên thuộc quyền sở hữu.  |
| BR-007 | Balance         | Số dư được tính từ số dư đầu kỳ và các bút toán hợp lệ.      |
| BR-008 | Budget          | Ngân sách chỉ tính giao dịch chi tiêu thuộc phạm vi áp dụng. |
| BR-009 | Soft Delete     | Không xóa vật lý dữ liệu giao dịch tài chính đã ghi nhận.    |
| BR-010 | Audit           | Thao tác thay đổi giao dịch phải có lịch sử.                 |
| BR-011 | Timezone        | Ngày giao dịch và ngày tạo bản ghi phải được phân biệt.      |
| BR-012 | Reversal        | Hoàn tác giao dịch phải tạo bút toán đảo ngược tương ứng.    |

### **3.4.1. Quy tắc xử lý tiền tệ**

**Không sử dụng JavaScript&#x20;**`Number`**&#x20;với phép tính số thập phân tiền tệ làm nguồn dữ liệu chính xác.**

Ví dụ:

```javascript
0.1 + 0.2 !== 0.3
```

Đề xuất:

- Lưu tiền bằng số nguyên theo đơn vị nhỏ nhất của đồng tiền (`amountMinor`).
- VND: đơn vị nhỏ nhất được sử dụng trong ứng dụng là 1 VND.
- USD: lưu theo cent, 1 USD = 100 cents.
- Lưu mã tiền tệ ISO 4217, ví dụ `VND`, `USD`.
- Sử dụng `BigInt` hoặc thư viện Decimal phù hợp trong tầng xử lý nghiệp vụ.
- Khi truyền dữ liệu qua JSON, serialize số tiền lớn thành chuỗi để tránh mất độ chính xác.
- Khi hiển thị, format theo locale và currency tương ứng.

Ví dụ:

```json
{
  "amountMinor": "1500000",
  "currency": "VND"
}
```

Đây là 1.500.000 VND, không phải 1.500.000 đơn vị tiền có phần thập phân.

### **3.4.2. Quy tắc xử lý múi giờ**

Đề xuất:

- Backend lưu các thời điểm hệ thống bằng UTC.
- Frontend hiển thị theo múi giờ do người dùng thiết lập.
- Mặc định Việt Nam: `Asia/Ho_Chi_Minh`.
- Phân biệt:
  - `occurredAt`: thời điểm giao dịch thực tế.
  - `createdAt`: thời điểm tạo bản ghi.
  - `updatedAt`: thời điểm cập nhật bản ghi.
- Giao dịch được lọc theo ngày phải xác định theo múi giờ của người dùng, sau đó chuyển thành khoảng UTC.

Ví dụ: Người dùng xem báo cáo ngày 29/12/2026 theo múi giờ Việt Nam.

Khoảng truy vấn UTC tương ứng:

```plaintext
From: 2026-12-28T17:00:00.000Z
To:   2026-12-29T17:00:00.000Z
```

Nên dùng khoảng thời gian nửa mở `[from, to)` để tránh lỗi ở ranh giới ngày.

### **3.4.3. Chỉnh sửa và hoàn tác giao dịch**

Đề xuất áp dụng nguyên tắc **Append-only Financial Ledger**.

- Giao dịch đã ghi nhận không nên bị xóa vật lý.
- Khi chỉnh sửa: ghi nhận lịch sử, đảo các bút toán cũ và tạo bút toán mới trong cùng một quy trình nguyên tử.
- Khi hoàn tác: tạo bút toán đảo chiều tương ứng.
- Giao dịch chuyển tiền phải hoàn tác cả hai phía.
- Không cho phép đảo ngược giao dịch đã bị đảo ngược.
- Có cơ chế idempotency để ngăn gửi trùng yêu cầu do người dùng nhấn nút nhiều lần hoặc mạng retry.

### **3.4.4. Quy tắc tính số dư**

Công thức:

$$
Balance = OpeningBalance + \sum LedgerEntries
$$

Trong đó:

- Thu nhập: bút toán dương.
- Chi tiêu: bút toán âm.
- Chuyển tiền: một bút toán âm ở ví nguồn và một bút toán dương ở ví đích.
- Hoàn tác: tạo bút toán ngược với bút toán ban đầu.

Ví dụ:

| Giao dịch           | Số tiền     | Số dư      |
| ------------------- | ----------- | ---------- |
| Số dư ban đầu       | +5.000.000  | 5.000.000  |
| Thu nhập            | +10.000.000 | 15.000.000 |
| Chi tiêu            | -2.000.000  | 13.000.000 |
| Chuyển sang ví khác | -3.000.000  | 10.000.000 |

Tổng tài sản giữa các ví không thay đổi khi thực hiện chuyển tiền nội bộ cùng loại tiền tệ.

# **4. Phân tích hệ thống (System Analysis – MERN)**

## **4.1. Kiến trúc tổng thể**

### **4.1.1. Technology Stack đề xuất**

| Layer             | Technology                   | Vai trò                             |
| ----------------- | ---------------------------- | ----------------------------------- |
| Frontend          | React + Vite                 | Xây dựng giao diện.                 |
| Styling           | Tailwind CSS                 | Thiết kế responsive UI.             |
| State Management  | Redux Toolkit                | Quản lý trạng thái ứng dụng.        |
| API Client        | Axios / Fetch                | Giao tiếp với Backend.              |
| Backend           | Node.js + Express.js         | Xử lý nghiệp vụ và REST API.        |
| Database          | MongoDB                      | Lưu trữ dữ liệu.                    |
| ODM               | Mongoose                     | Quản lý schema và truy vấn.         |
| Authentication    | JWT + Refresh Token          | Xác thực người dùng.                |
| Validation        | Zod / Joi                    | Kiểm tra dữ liệu đầu vào.           |
| Security          | Helmet, Rate Limiting        | Bảo vệ API.                         |
| File Storage      | S3-compatible Object Storage | Lưu hóa đơn và tài liệu ở Post-MVP. |
| Background Jobs   | Redis + BullMQ               | Xử lý tác vụ nền khi cần.           |
| Testing           | Vitest / Jest + Supertest    | Kiểm thử.                           |
| API Documentation | Swagger / OpenAPI            | Đặc tả API.                         |
| Deployment        | Docker + CI/CD               | Đóng gói và triển khai.             |

**Lưu ý kiến trúc:** MVP chưa cần Redis, BullMQ hay Object Storage nếu chưa có chức năng xử lý nền và upload file. Có thể bổ sung khi triển khai OCR, email queue và báo cáo nặng.

### **4.1.2. Sơ đồ kiến trúc hệ thống**

```mermaid
flowchart TB
    U[End User]
    subgraph FE["Frontend Layer"]
        REACT[React + Vite]
        REDUX[Redux Toolkit]
        API[API Client]
        REACT --> REDUX
        REDUX --> API
    end

    subgraph BE["Backend Layer - Express Modular Monolith"]
        MW[Security Middleware]
        AUTH[Auth Module]
        USER[User Module]
        WALLET[Wallet Module]
        TRANS[Transaction Module]
        BUDGET[Budget Module]
        REPORT[Report Module]
        SERVICE[Business Services]
        MW --> AUTH
        MW --> USER
        MW --> WALLET
        MW --> TRANS
        MW --> BUDGET
        MW --> REPORT
        TRANS --> SERVICE
        WALLET --> SERVICE
        BUDGET --> SERVICE
        REPORT --> SERVICE
    end

    subgraph DB["Data Layer"]
        MONGO[(MongoDB)]
        AUDIT[(Audit Logs)]
    end

    subgraph OPTIONAL["Post-MVP Infrastructure"]
        REDIS[(Redis)]
        QUEUE[BullMQ]
        STORAGE[(Object Storage)]
        AI[AI / OCR Provider]
        REDIS --> QUEUE
        QUEUE --> AI
        QUEUE --> STORAGE
    end

    U --> REACT
    API -->|HTTPS REST API| MW
    SERVICE --> MONGO
    AUTH --> MONGO
    MW --> AUDIT
    SERVICE -.-> QUEUE
```

### **4.1.3. Backend Modular Monolith**

Không nên tổ chức backend theo kiểu tất cả logic nằm trong một file `server.js`.

Đề xuất chia module theo nghiệp vụ:

```plaintext
server/
├── src/
│   ├── config/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── wallets/
│   │   ├── categories/
│   │   ├── transactions/
│   │   ├── budgets/
│   │   ├── reports/
│   │   └── notifications/
│   ├── middlewares/
│   ├── services/
│   ├── repositories/
│   ├── validators/
│   ├── utils/
│   ├── jobs/
│   ├── routes/
│   ├── app.js
│   └── server.js
├── tests/
├── .env.example
└── package.json
```

Mỗi module có thể tổ chức theo cấu trúc:

```plaintext
transactions/
├── transaction.model.js
├── transaction.routes.js
├── transaction.controller.js
├── transaction.service.js
├── transaction.repository.js
├── transaction.validation.js
└── transaction.test.js
```

Nguyên tắc phân tầng:

| Layer      | Trách nhiệm                        |
| ---------- | ---------------------------------- |
| Routes     | Định nghĩa endpoint và middleware. |
| Controller | Nhận request, trả response.        |
| Service    | Xử lý nghiệp vụ.                   |
| Repository | Truy vấn MongoDB.                  |
| Model      | Định nghĩa schema.                 |
| Validator  | Kiểm tra dữ liệu đầu vào.          |

## **4.2. Thiết kế Database Schema**

### **4.2.1. Các Collections cốt lõi**

Đề xuất thiết kế theo hướng có thể mở rộng mà không phá vỡ cấu trúc MVP.

| Collection    | Các trường quan trọng                                             | Quan hệ          | Mục đích                 |
| ------------- | ----------------------------------------------------------------- | ---------------- | ------------------------ |
| users         | \_id, email, passwordHash, name, role, status, timezone           | 1-N wallets      | Tài khoản người dùng.    |
| refreshTokens | \_id, userId, tokenHash, expiresAt, revokedAt                     | N-1 users        | Quản lý phiên đăng nhập. |
| wallets       | \_id, userId, name, type, currency, openingBalanceMinor, status   | N-1 users        | Ví và tài khoản.         |
| categories    | \_id, userId, name, type, icon, isDefault                         | N-1 users        | Danh mục thu chi.        |
| transactions  | \_id, userId, type, categoryId, occurredAt, note, status          | N-1 users        | Giao dịch nghiệp vụ.     |
| ledgerEntries | \_id, transactionId, walletId, amountMinor, currency              | N-1 transactions | Bút toán thay đổi số dư. |
| budgets       | \_id, userId, categoryId, amountMinor, period, startDate, endDate | N-1 users        | Ngân sách.               |
| auditLogs     | \_id, userId, action, entityType, entityId, metadata              | N-1 users        | Nhật ký thao tác.        |

Post-MVP bổ sung:

| Collection    | Mục đích                             |
| ------------- | ------------------------------------ |
| notifications | Quản lý thông báo và nhắc nhở.       |
| savingGoals   | Quản lý mục tiêu tiết kiệm.          |
| debts         | Theo dõi khoản nợ.                   |
| exchangeRates | Lưu tỷ giá theo thời điểm.           |
| importJobs    | Quản lý các lần nhập dữ liệu.        |
| attachments   | Metadata hóa đơn và chứng từ.        |
| aiSuggestions | Lưu gợi ý AI và trạng thái xác nhận. |

### **4.2.2. Entity Relationship Diagram**

```mermaid
erDiagram
    USERS ||--o{ WALLETS : owns
    USERS ||--o{ CATEGORIES : creates
    USERS ||--o{ TRANSACTIONS : records
    USERS ||--o{ BUDGETS : defines
    USERS ||--o{ REFRESH_TOKENS : has
    USERS ||--o{ AUDIT_LOGS : generates

    CATEGORIES ||--o{ TRANSACTIONS : classifies
    TRANSACTIONS ||--|{ LEDGER_ENTRIES : generates
    WALLETS ||--o{ LEDGER_ENTRIES : contains
    CATEGORIES ||--o{ BUDGETS : limits

    USERS {
        ObjectId _id PK
        string email UK
        string passwordHash
        string name
        string role
        string timezone
        string status
    }

    WALLETS {
        ObjectId _id PK
        ObjectId userId FK
        string name
        string type
        string currency
        string openingBalanceMinor
        string status
    }

    CATEGORIES {
        ObjectId _id PK
        ObjectId userId FK
        string name
        string type
        boolean isDefault
    }

    TRANSACTIONS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId categoryId FK
        string type
        datetime occurredAt
        string note
        string status
    }

    LEDGER_ENTRIES {
        ObjectId _id PK
        ObjectId transactionId FK
        ObjectId walletId FK
        string amountMinor
        string currency
        datetime createdAt
    }

    BUDGETS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId categoryId FK
        string amountMinor
        datetime startDate
        datetime endDate
    }

    REFRESH_TOKENS {
        ObjectId _id PK
        ObjectId userId FK
        string tokenHash
        datetime expiresAt
        datetime revokedAt
    }

    AUDIT_LOGS {
        ObjectId _id PK
        ObjectId userId FK
        string action
        string entityType
        ObjectId entityId
        datetime createdAt
    }
```

**Lưu ý:** Sơ đồ thể hiện quan hệ logic. MongoDB không tự động thực thi Foreign Key như hệ quản trị quan hệ; Backend phải đảm bảo tính toàn vẹn tham chiếu.

### **4.2.3. Chiến lược lưu trữ số tiền**

Có hai phương án phù hợp:

| Phương án           | Cách lưu                              | Ưu điểm                                   | Hạn chế                                         |
| ------------------- | ------------------------------------- | ----------------------------------------- | ----------------------------------------------- |
| Integer minor units | BSON Long / số nguyên đơn vị nhỏ nhất | Phù hợp tính toán chính xác, dễ tổng hợp. | Cần xử lý BigInt khi làm việc với JavaScript.   |
| Decimal128          | BSON Decimal128                       | Biểu diễn số thập phân chính xác.         | Cần chuyển đổi đúng khi serialize và tính toán. |

**Khuyến nghị:** Sử dụng `amountMinor` kiểu số nguyên 64-bit (BSON Long), quy đổi sang BigInt trong tầng nghiệp vụ và serialize thành chuỗi khi trả JSON.

Ví dụ document:

```json
{
  "_id": "transaction_id",
  "userId": "user_id",
  "type": "expense",
  "amountMinor": "250000",
  "currency": "VND",
  "categoryId": "category_id",
  "walletId": "wallet_id",
  "occurredAt": "2026-12-29T10:00:00.000Z",
  "status": "posted"
}
```

Trong thiết kế Ledger, `amountMinor` mang dấu:

- Chi tiêu: số âm.
- Thu nhập: số dương.
- Chuyển tiền: hai bút toán trái dấu.

Không lưu số dư hiện tại như nguồn dữ liệu duy nhất. Nếu cần tối ưu hiệu năng, có thể bổ sung trường `balanceSnapshot` hoặc `cachedBalanceMinor`, nhưng phải có cơ chế đối soát với Ledger.

### **4.2.4. Index Strategy**

| Collection    | Index đề xuất                                            | Mục đích                         |
| ------------- | -------------------------------------------------------- | -------------------------------- |
| users         | `{ email: 1 }` UNIQUE                                    | Không trùng email.               |
| wallets       | `{ userId: 1, status: 1 }`                               | Truy vấn ví theo người dùng.     |
| categories    | `{ userId: 1, type: 1 }`                                 | Lọc danh mục.                    |
| transactions  | `{ userId: 1, occurredAt: -1 }`                          | Lịch sử giao dịch.               |
| transactions  | `{ userId: 1, categoryId: 1, occurredAt: -1 }`           | Báo cáo theo danh mục.           |
| ledgerEntries | `{ walletId: 1, createdAt: -1 }`                         | Truy vấn bút toán.               |
| ledgerEntries | `{ transactionId: 1 }`                                   | Truy vấn bút toán của giao dịch. |
| budgets       | `{ userId: 1, categoryId: 1, startDate: 1, endDate: 1 }` | Tìm ngân sách áp dụng.           |
| refreshTokens | `{ tokenHash: 1 }` UNIQUE                                | Tìm phiên đăng nhập.             |
| refreshTokens | `{ expiresAt: 1 }` TTL                                   | Tự động dọn token hết hạn.       |

Một số lưu ý:

- Index cần được kiểm chứng bằng truy vấn thực tế và `explain()`.
- Không tạo quá nhiều index vì ảnh hưởng tốc độ ghi.
- Nếu hỗ trợ nhiều ngân sách cùng danh mục, cần quy định rõ kỳ áp dụng có được chồng lấn hay không.
- TTL chỉ phù hợp với dữ liệu có thể tự động hết hạn; không dùng TTL để xóa audit log hoặc giao dịch tài chính.

## **4.3. API Design**

### **4.3.1. Quy ước API**

Đề xuất RESTful API:

```plaintext
Base URL: /api/v1
Content-Type: application/json
Authentication: Bearer Access Token
```

Response thành công:

```json
{
  "success": true,
  "message": "Transaction created successfully",
  "data": {}
}
```

Response lỗi:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "amountMinor",
      "message": "Amount must be greater than zero"
    }
  ]
}
```

### **4.3.2. API Endpoints**

| Module      | Method | Endpoint                    | Mô tả                     |
| ----------- | ------ | --------------------------- | ------------------------- |
| Auth        | POST   | `/auth/register`            | Đăng ký.                  |
| Auth        | POST   | `/auth/login`               | Đăng nhập.                |
| Auth        | POST   | `/auth/refresh`             | Làm mới token.            |
| Auth        | POST   | `/auth/logout`              | Đăng xuất.                |
| Auth        | POST   | `/auth/verify-email`        | Xác minh email.           |
| Auth        | POST   | `/auth/forgot-password`     | Yêu cầu đặt lại mật khẩu. |
| Auth        | POST   | `/auth/reset-password`      | Đặt lại mật khẩu.         |
| User        | GET    | `/users/me`                 | Lấy thông tin cá nhân.    |
| User        | PATCH  | `/users/me`                 | Cập nhật hồ sơ.           |
| Wallet      | GET    | `/wallets`                  | Danh sách ví.             |
| Wallet      | POST   | `/wallets`                  | Tạo ví.                   |
| Wallet      | GET    | `/wallets/:id`              | Chi tiết ví.              |
| Wallet      | PATCH  | `/wallets/:id`              | Cập nhật ví.              |
| Wallet      | DELETE | `/wallets/:id`              | Lưu trữ ví.               |
| Category    | GET    | `/categories`               | Danh sách danh mục.       |
| Category    | POST   | `/categories`               | Tạo danh mục.             |
| Category    | PATCH  | `/categories/:id`           | Sửa danh mục.             |
| Category    | DELETE | `/categories/:id`           | Xóa/lưu trữ danh mục.     |
| Transaction | GET    | `/transactions`             | Danh sách giao dịch.      |
| Transaction | POST   | `/transactions`             | Tạo giao dịch.            |
| Transaction | GET    | `/transactions/:id`         | Chi tiết giao dịch.       |
| Transaction | PATCH  | `/transactions/:id`         | Điều chỉnh giao dịch.     |
| Transaction | POST   | `/transactions/:id/reverse` | Hoàn tác giao dịch.       |
| Transaction | POST   | `/transactions/transfers`   | Chuyển tiền.              |
| Budget      | GET    | `/budgets`                  | Danh sách ngân sách.      |
| Budget      | POST   | `/budgets`                  | Tạo ngân sách.            |
| Budget      | PATCH  | `/budgets/:id`              | Cập nhật ngân sách.       |
| Dashboard   | GET    | `/dashboard/summary`        | Tổng quan tài chính.      |
| Report      | GET    | `/reports/cash-flow`        | Báo cáo dòng tiền.        |
| Report      | GET    | `/reports/categories`       | Báo cáo danh mục.         |
| Report      | GET    | `/reports/trends`           | Xu hướng thu chi.         |

Post-MVP:

| Method | Endpoint                   | Mô tả                     |
| ------ | -------------------------- | ------------------------- |
| POST   | `/imports/upload`          | Upload file nhập dữ liệu. |
| POST   | `/imports/:id/process`     | Xử lý file.               |
| GET    | `/imports/:id/status`      | Trạng thái import.        |
| POST   | `/ai/classify-transaction` | Gợi ý danh mục.           |
| GET    | `/ai/insights`             | Phân tích tài chính.      |
| POST   | `/goals`                   | Tạo mục tiêu tiết kiệm.   |
| GET    | `/notifications`           | Danh sách thông báo.      |
| GET    | `/reports/export`          | Xuất báo cáo.             |

### **4.3.3. Luồng xử lý bảo mật**

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant API as Express API
    participant AUTH as Auth Service
    participant DB as MongoDB

    User->>FE: Login email/password
    FE->>API: POST /auth/login
    API->>AUTH: Validate credentials
    AUTH->>DB: Find user
    DB-->>AUTH: User + passwordHash
    AUTH->>AUTH: Verify password
    AUTH->>AUTH: Generate Access + Refresh Token
    AUTH->>DB: Save refresh token hash
    API-->>FE: Access Token + HttpOnly Refresh Cookie

    FE->>API: Request with Access Token
    API->>API: Verify JWT
    API->>API: Check role + ownership
    API->>DB: Query authorized resource
    DB-->>API: Data
    API-->>FE: Response

    FE->>API: POST /auth/refresh
    API->>AUTH: Validate + rotate refresh token
    AUTH->>DB: Revoke old token / save new hash
    API-->>FE: New access token + refresh cookie
```

### **4.3.4. JWT / Refresh Token Strategy**

| Thành phần            | Đề xuất                                                               |
| --------------------- | --------------------------------------------------------------------- |
| Access Token          | JWT thời hạn ngắn, khoảng 5–15 phút [Cần xác nhận].                   |
| Refresh Token         | Thời hạn dài hơn, ví dụ 7–30 ngày [Cần xác nhận].                     |
| Password              | Hash bằng Argon2id.                                                   |
| Refresh Token Storage | Lưu hash, không lưu token gốc.                                        |
| Access Token Storage  | Ưu tiên bộ nhớ ứng dụng, không lưu lâu dài trong localStorage.        |
| Refresh Token Storage | Cookie `HttpOnly`, `Secure`, `SameSite`.                              |
| Rotation              | Mỗi lần refresh phát hành token mới và thu hồi token cũ.              |
| Reuse Detection       | Phát hiện refresh token cũ bị sử dụng lại và thu hồi phiên liên quan. |

Các thông số thời hạn là giá trị đề xuất để bắt đầu thiết kế, không phải cấu hình bắt buộc.

### **4.3.5. Authorization – RBAC và Ownership Check**

Đề xuất phân quyền hai lớp:

**RBAC – Role-Based Access Control**

| Role  | Quyền                                             |
| ----- | ------------------------------------------------- |
| USER  | Quản lý dữ liệu tài chính cá nhân.                |
| ADMIN | Quản lý tài khoản và cấu hình quản trị cần thiết. |

**Ownership Check**

Ví dụ truy vấn ví:

```javascript
const wallet = await Wallet.findOne({
  _id: walletId,
  userId: req.user.id,
  status: "active"
});

if (!wallet) {
  throw new NotFoundError("Wallet not found");
}
```

Không được chỉ truy vấn theo `_id` rồi tin rằng người dùng có quyền truy cập.

Phải kiểm tra quyền sở hữu cho tất cả tài nguyên liên quan: ví, giao dịch, danh mục tùy chỉnh, ngân sách, hóa đơn và báo cáo.

Đây là yêu cầu quan trọng để phòng tránh Broken Object Level Authorization (BOLA), một rủi ro được OWASP nhấn mạnh trong API Security Top 10.;

> [!IMPORTANT]
> * <img src="https://www.google.com/s2/favicons?domain=https://api-security.owasp.org\&sz=32" width="14" height="14" alt="OWASP" /> [API1:2023 Broken Object Level Authorization](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/)
> * <img src="https://www.google.com/s2/favicons?domain=https://api-security.owasp.org\&sz=32" width="14" height="14" alt="OWASP" /> [OWASP Top 10 API Security Risks – 2023](https://api-security.owasp.org/editions/2023/en/0x11-t10/)

### **4.3.6. Rate Limiting và Audit Log**

**Rate Limiting:**

- Giới hạn request đăng nhập theo IP và định danh tài khoản.
- Giới hạn gửi email xác minh và đặt lại mật khẩu.
- Giới hạn API upload và import.
- Giới hạn các endpoint AI theo người dùng.
- Sử dụng rate limit phân tán nếu triển khai nhiều instance backend.

**Audit Log:**

Nên ghi lại:

- Đăng nhập, đăng xuất.
- Tạo, chỉnh sửa, hoàn tác giao dịch.
- Thay đổi thông tin ví.
- Thay đổi ngân sách.
- Thay đổi mật khẩu và phiên đăng nhập.

Không ghi log:

- Mật khẩu.
- JWT/Refresh Token.
- OTP.
- Dữ liệu nhạy cảm đầy đủ trong hóa đơn.
- Thông tin bí mật trong request headers.

## **4.4. Data Flow – Luồng tạo giao dịch**

```mermaid
flowchart TD
    A[User enters transaction] --> B[Frontend validation]
    B --> C[POST /api/v1/transactions]
    C --> D[Authentication middleware]
    D --> E[Ownership validation]
    E --> F[Business validation]
    F --> G{Transaction valid?}
    G -->|No| H[Return validation error]
    G -->|Yes| I[Start MongoDB transaction]
    I --> J[Create Transaction document]
    J --> K[Create Ledger Entry]
    K --> L[Commit database transaction]
    L --> M[Update cached balance if enabled]
    M --> N[Return success response]
    N --> O[Refresh Dashboard / Transaction list]
    L --> P[Schedule async notification]
```

**Nguyên tắc:** Tạo Transaction và Ledger Entry phải nằm trong cùng một database transaction. Không được để trường hợp tạo thành công giao dịch nhưng thất bại khi tạo bút toán.

MongoDB hỗ trợ multi-document ACID transactions, tuy nhiên môi trường triển khai phải hỗ trợ replica set hoặc sharded cluster; standalone MongoDB không hỗ trợ multi-document transactions.

> [!IMPORTANT]
> * <img src="https://www.google.com/s2/favicons?domain=https://www.mongodb.com\&sz=32" width="14" height="14" alt="MongoDB" /> [MongoDB Docs: Multi-Document ACID Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
> * <img src="https://www.google.com/s2/favicons?domain=https://www.mongodb.com\&sz=32" width="14" height="14" alt="MongoDB" /> [MongoDB Docs: Production Considerations for Transactions](https://www.mongodb.com/docs/manual/core/transactions-production-consideration/)


## **4.5. Non-Functional Requirements (NFR)**

NFR là các yêu cầu về chất lượng và vận hành, không phải chức năng nghiệp vụ.

| ID      | Category        | Requirement                                                          | Mức ưu tiên |
| ------- | --------------- | -------------------------------------------------------------------- | ----------- |
| NFR-001 | Performance     | API thông thường cần phản hồi nhanh trong điều kiện tải đã xác định. | High        |
| NFR-002 | Performance     | Phân trang và lọc dữ liệu phía Backend.                              | High        |
| NFR-003 | Security        | Mã hóa dữ liệu truyền qua HTTPS/TLS.                                 | Critical    |
| NFR-004 | Security        | Hash mật khẩu bằng thuật toán phù hợp như Argon2id.                  | Critical    |
| NFR-005 | Security        | Kiểm tra Authentication và Authorization ở Backend.                  | Critical    |
| NFR-006 | Security        | Chống XSS, CSRF, NoSQL Injection và brute-force.                     | Critical    |
| NFR-007 | Privacy         | Hạn chế thu thập dữ liệu cá nhân không cần thiết.                    | High        |
| NFR-008 | Integrity       | Đảm bảo giao dịch và bút toán nhất quán.                             | Critical    |
| NFR-009 | Availability    | Có quy trình backup và khôi phục dữ liệu.                            | Critical    |
| NFR-010 | Scalability     | Hỗ trợ tăng số lượng người dùng và dữ liệu.                          | Medium      |
| NFR-011 | Maintainability | Backend phân module và có kiểm thử.                                  | High        |
| NFR-012 | Compatibility   | Hỗ trợ giao diện responsive trên trình duyệt phổ biến.               | High        |
| NFR-013 | Usability       | Các thao tác ghi nhận giao dịch đơn giản, dễ hiểu.                   | High        |
| NFR-014 | Observability   | Có log, monitoring và cảnh báo lỗi.                                  | High        |

### **4.5.1. Hiệu năng**

Đề xuất mục tiêu ban đầu để kiểm thử, cần xác nhận bằng yêu cầu thực tế:

| Chỉ số                 | Mục tiêu đề xuất          |
| ---------------------- | ------------------------- |
| API read thông thường  | p95 ≤ 500 ms              |
| API write thông thường | p95 ≤ 800 ms              |
| Dashboard              | p95 ≤ 1.500 ms            |
| First Contentful Paint | ≤ 2 giây                  |
| Phân trang             | Mặc định 20 bản ghi/trang |
| Concurrent Users       | [Cần xác nhận]            |
| Data Volume            | [Cần xác nhận]            |

Đây là mục tiêu thiết kế ban đầu, không phải benchmark hoặc cam kết hiệu năng. Cần kiểm thử tải trên môi trường triển khai thực tế.

### **4.5.2. Bảo mật**

Tham chiếu triển khai:

- OWASP Application Security Verification Standard (ASVS) 5.0.0 làm cơ sở xây dựng checklist bảo mật.
- OWASP API Security Top 10 để rà soát các rủi ro API.
- Principle of Least Privilege.
- Secure Cookie và Token Rotation.
- Input Validation ở cả Frontend và Backend.
- Không đưa secret vào source code.
- Sử dụng biến môi trường và Secret Manager khi triển khai production.

Tại thời điểm lập kế hoạch, OWASP ASVS 5.0.0 là phiên bản stable được công bố chính thức.&#x20;

> [!NOTE]
> * <img src="https://www.google.com/s2/favicons?domain=https://asvs.owasp.org\&sz=32" width="14" height="14" alt="OWASP ASVS" /> [OWASP Application Security Verification Standard (ASVS)](https://asvs.owasp.org/)
> * <img src="https://www.google.com/s2/favicons?domain=https://asvs.owasp.org\&sz=32" width="14" height="14" alt="GitHub" /> [OWASP ASVS Releases (v5.0.0)](https://github.com/OWASP/ASVS/releases)

Tài liệu tham khảo:

- [OWASP ASVS 5.0](https://asvs.owasp.org/?utm_source=chatgpt.com)
- [OWASP API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/?utm_source=chatgpt.com)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com)

### **4.5.3. Backup và Recovery**

Đề xuất:

- Backup MongoDB tự động.
- Có bản backup định kỳ và bản backup trước khi cập nhật hệ thống lớn.
- Mã hóa backup khi lưu trữ.
- Giới hạn quyền truy cập backup.
- Kiểm thử khôi phục định kỳ.
- Có chính sách lưu trữ và xóa dữ liệu theo yêu cầu pháp lý và chính sách sản phẩm.

Các chỉ số cần xác nhận:

| Chỉ số           | Ý nghĩa                                | Giá trị        |
| ---------------- | -------------------------------------- | -------------- |
| RPO              | Mức dữ liệu tối đa chấp nhận mất       | [Cần xác nhận] |
| RTO              | Thời gian tối đa chấp nhận để phục hồi | [Cần xác nhận] |
| Backup Retention | Thời gian lưu bản backup               | [Cần xác nhận] |

### **4.5.4. Khả năng mở rộng**

- Bắt đầu với một Backend application.
- Tách module nghiệp vụ rõ ràng.
- Tối ưu truy vấn MongoDB và index.
- Dùng background job cho tác vụ nặng.
- Sử dụng Redis khi thực sự cần caching, rate limiting phân tán hoặc queue.
- Khi quy mô tăng, có thể tách các module độc lập thành service mà không phải viết lại toàn bộ nghiệp vụ.

# **5. Phân tích tính năng mở rộng (Post-MVP)**

## **5.1. AI và tự động hóa**

AI nên được triển khai theo hướng hỗ trợ người dùng, không thay thế quyền quyết định tài chính.

| Tính năng              | Cách hoạt động                                             | Giá trị                   |
| ---------------------- | ---------------------------------------------------------- | ------------------------- |
| AI Category Suggestion | Đọc nội dung giao dịch và gợi ý danh mục.                  | Giảm thao tác thủ công.   |
| Spending Insights      | Phân tích thói quen chi tiêu từ dữ liệu lịch sử.           | Hiểu tình hình tài chính. |
| Smart Reminder         | Nhắc ngân sách và các khoản chi định kỳ.                   | Kiểm soát dòng tiền.      |
| Anomaly Detection      | Phát hiện giao dịch có giá trị hoặc tần suất bất thường.   | Cảnh báo rủi ro.          |
| AI Financial Assistant | Trả lời câu hỏi dựa trên dữ liệu tài chính của người dùng. | Tăng trải nghiệm.         |

### **Kiến trúc AI đề xuất**

```plaintext
User Transaction
       |
       v
Transaction Service
       |
       v
AI Classification Service
       |
       v
AI Provider / ML Model
       |
       v
Suggested Category + Confidence
       |
       v
User Confirmation
       |
       v
Update Transaction
```

**Các nguyên tắc bắt buộc:**

1. AI chỉ đề xuất, người dùng quyết định.
2. Không tự động thay đổi giao dịch đã ghi nhận nếu chưa có sự đồng ý.
3. Không gửi toàn bộ dữ liệu tài chính cho AI nếu không cần thiết.
4. Ẩn hoặc loại bỏ thông tin định danh trước khi gửi dữ liệu ra dịch vụ bên ngoài.
5. Có cơ chế ghi nhận người dùng chấp nhận hoặc từ chối đề xuất.
6. AI không được phép tự thực hiện thanh toán hoặc chuyển tiền.

## **5.2. OCR và Import dữ liệu**

[Payfy | Gestão de Despesas com Cartão Corporativo e IA](https://images.openai.com/static-rsc-4/AgYLPxFFdu4pbGhjXQhNa0U2-DEudOgGhOlLs3LCbV1VgvboV4oRpNvP3XcCCHNEEC_GVrHzQ4zkxYE5gWmj5oXE-KLCGF0a7sE2h-8nY10r0fIAAeX9GvFNieYTedVWqlp3FB0Fv9WOVWTR3lgmOZ_oAheXhtiaaJaiPc1Qxr8?purpose=inline)

[How to Use OCR for Invoice Processing: Complete Guide (2026) | FlowParse AI](https://images.openai.com/static-rsc-4/tah4hqUMTH78CIQoZl8j_tSjR4gUTIPBd8LVMQ2DQBmUm_AUk-OMSlPFnP6wnPKBCDTSL6h3JVd06r1hSnGtdQBZ03vDx7JbGYEzFje8RMRG7YsbkNLBynFyvUktyR4fXjXQxhdiesH0q8R1j6ZW-ZoJOL0Js154u9UpiTiJEn8?purpose=inline)

[Collect receipts easily with Spendesk Solution](https://images.openai.com/static-rsc-4/piN--aqotqjybYK-o_6PkrBh_Xt_vNT9w0aQEmehUWv6U9OXKv5Q1ApmvtS0cFGuntNbmI4REkhq3OwOjlVKr-i7gBeGbV8aboipaSBk-AQbxz8Ua6JP7R1kW3qMO5yS2p-780HyDiIUuyiq7bnGKdCU7tGeh0n1CIMrJCK87hk?purpose=inline)

12

### **OCR hóa đơn**

Luồng xử lý:

1. Người dùng upload ảnh hóa đơn.
2. Backend kiểm tra định dạng, dung lượng và loại file.
3. File được lưu ở Object Storage.
4. Job OCR được đưa vào Queue.
5. OCR trích xuất thông tin.
6. AI hoặc rule engine phân tích dữ liệu.
7. Người dùng kiểm tra và xác nhận.
8. Hệ thống tạo giao dịch.

Thông tin cần trích xuất:

- Tên cửa hàng.
- Ngày giao dịch.
- Tổng tiền.
- Thuế và phí nếu có.
- Nội dung mặt hàng.
- Đơn vị tiền tệ.

### **Import Bank Statement**

Ưu tiên hỗ trợ:

- CSV.
- Excel.
- Các định dạng sao kê được xác định trước.

Các bước xử lý:

- Mapping cột dữ liệu.
- Kiểm tra định dạng ngày và tiền tệ.
- Phát hiện bản ghi trùng lặp.
- Xác định giao dịch thu, chi.
- Gợi ý danh mục.
- Cho phép người dùng xem trước trước khi import.

Không nên cam kết hỗ trợ mọi định dạng sao kê ngân hàng ngay từ phiên bản đầu tiên của module Import.

## **5.3. Saving Goals và Debt Management**

### **Saving Goals**

Các trường thông tin:

| Field              | Mô tả                        |
| ------------------ | ---------------------------- |
| name               | Tên mục tiêu.                |
| targetAmountMinor  | Số tiền mục tiêu.            |
| currentAmountMinor | Số tiền đã tích lũy.         |
| targetDate         | Ngày dự kiến hoàn thành.     |
| status             | Active / Completed / Paused. |

Ví dụ:

- Tiết kiệm mua laptop.
- Tiết kiệm du lịch.
- Quỹ dự phòng.
- Tiết kiệm học tập.

### **Debt Management**

Theo dõi:

- Khoản vay.
- Khoản nợ phải trả.
- Chủ nợ/người cho vay.
- Số tiền gốc.
- Lãi suất.
- Ngày đến hạn.
- Lịch trả nợ.
- Số tiền đã thanh toán.

Cần phân biệt rõ giữa việc ghi nhận khoản nợ và giao dịch thanh toán khoản nợ để không ghi nhận trùng dòng tiền.

## **5.4. Multi-currency**

Đề xuất:

- Mỗi ví có một đồng tiền cơ sở.
- Giao dịch phải lưu đồng tiền gốc.
- Lưu tỷ giá áp dụng tại thời điểm quy đổi.
- Báo cáo tổng hợp sử dụng một đồng tiền báo cáo do người dùng chọn.
- Không ghi đè tỷ giá lịch sử khi tỷ giá thị trường thay đổi.

Ví dụ:

```json
{
  "sourceCurrency": "USD",
  "targetCurrency": "VND",
  "sourceAmountMinor": "10000",
  "exchangeRate": "25000",
  "targetAmountMinor": "250000000",
  "rateSource": "external_provider",
  "rateDate": "2026-12-29"
}
```

Đây là ví dụ minh họa cho 100 USD quy đổi thành 2.500.000 VND.

Cần quy định rõ:

- Số chữ số thập phân của từng đồng tiền.
- Quy tắc làm tròn.
- Nguồn tỷ giá.
- Thời điểm lấy tỷ giá.
- Cách xử lý giao dịch chuyển tiền giữa hai ví khác tiền tệ.

# **6. Kế hoạch triển khai (Project Roadmap)**

## **6.1. Giả định lập kế hoạch**

Để ước lượng tiến độ, tạm sử dụng giả định:

- Team gồm 3–4 thành viên.
- Có 1 BA/SA kiêm phân tích nghiệp vụ.
- Có 1–2 Backend Developers.
- Có 1 Frontend Developer.
- Có thể phân công thêm QA/Tester kiêm nhiệm.
- Sprint kéo dài 2 tuần.
- Phạm vi là một ứng dụng web responsive, không bao gồm ứng dụng mobile native.

Nếu chỉ có một thành viên thực hiện, cần điều chỉnh lại thời gian.

## **6.2. Roadmap tổng thể**

## **Project timeline**

1. **Phase 0 – Initiation & Analysis**

   Tuần 1–2

   Phân tích nghiệp vụ, xác định scope, SRS, Use Case, ERD và kiến trúc.
2. **Phase 1 – MVP Development**

   Tuần 3–10

   Authentication, Wallet, Category, Transaction, Ledger, Budget, Dashboard và Reports.
3. **Phase 2 – MVP Testing & Release**

   Tuần 11–12

   Kiểm thử, sửa lỗi, bảo mật, backup, triển khai MVP.
4. **Phase 3 – Post-MVP**

   Tuần 13–18

   OCR, Import, Notification, Saving Goals, Multi-currency và AI.
5. **Phase 4 – Optimization**

   Tuần 19–20

   Tối ưu hiệu năng, hoàn thiện AI, kiểm thử và triển khai bản mở rộng.

**Tổng thời gian dự kiến**

# **20 tuần**

Đây là kế hoạch tham khảo, không phải cam kết tiến độ. Thời gian thực tế phụ thuộc nhân lực, mức độ hoàn thiện và yêu cầu nghiệm thu.

## **6.3. Chi tiết Sprint**

| Sprint   | Thời gian  | Nội dung triển khai                               | Deliverables          |
| -------- | ---------- | ------------------------------------------------- | --------------------- |
| Sprint 0 | Tuần 1–2   | BA/SA, SRS, Use Case, ERD, UI/UX, API Design      | Project Specification |
| Sprint 1 | Tuần 3–4   | Setup MERN, Authentication, User Profile          | Auth Module           |
| Sprint 2 | Tuần 5–6   | Wallet, Category, Database Integration            | Wallet & Category     |
| Sprint 3 | Tuần 7–8   | Transaction, Ledger, Transfer, Audit              | Transaction Module    |
| Sprint 4 | Tuần 9–10  | Budget, Dashboard, Reports                        | Core MVP              |
| Sprint 5 | Tuần 11–12 | Integration Testing, Security Testing, Deployment | MVP Release           |
| Sprint 6 | Tuần 13–14 | Notification, Saving Goals, Debt Management       | Financial Extension   |
| Sprint 7 | Tuần 15–16 | OCR, Import, Multi-currency                       | Automation Module     |
| Sprint 8 | Tuần 17–18 | AI Classification, Insights, Anomaly Detection    | AI Module             |
| Sprint 9 | Tuần 19–20 | Export, Optimization, Regression Testing          | Post-MVP Release      |

## **6.4. Effort Estimation**

Ước lượng effort tương đối theo module, tính bằng Person-days (PD).

| Module                       | Effort dự kiến | Phase      |
| ---------------------------- | -------------- | ---------- |
| BA/SA & Requirements         | 8–12 PD        | Initiation |
| UI/UX Design                 | 5–8 PD         | Initiation |
| Project Setup                | 3–5 PD         | MVP        |
| Authentication               | 5–8 PD         | MVP        |
| Wallet & Category            | 5–8 PD         | MVP        |
| Transaction & Ledger         | 10–15 PD       | MVP        |
| Budget                       | 4–6 PD         | MVP        |
| Dashboard & Reports          | 5–8 PD         | MVP        |
| Testing & Deployment MVP     | 7–10 PD        | MVP        |
| Notification                 | 3–5 PD         | Post-MVP   |
| Saving Goals & Debt          | 5–8 PD         | Post-MVP   |
| OCR & Import                 | 8–14 PD        | Post-MVP   |
| AI Classification & Insights | 8–15 PD        | Post-MVP   |
| Multi-currency               | 5–8 PD         | Post-MVP   |
| Optimization & Testing       | 5–8 PD         | Post-MVP   |

Các ước lượng trên là effort tương đối cho phạm vi tính năng đã mô tả, không phải dự toán nhân công hoặc chi phí. Một số công việc có thể thực hiện song song.

## **6.5. Milestone và tiêu chí nghiệm thu**

| Milestone                    | Điều kiện hoàn thành                                             |
| ---------------------------- | ---------------------------------------------------------------- |
| M0 – Requirement Approved    | Scope, SRS, Use Case, ERD được thống nhất.                       |
| M1 – Authentication Ready    | Đăng ký, đăng nhập, refresh token hoạt động.                     |
| M2 – Core Data Ready         | Wallet và Category hoạt động đúng quyền sở hữu.                  |
| M3 – Transaction Ready       | Thu, chi, chuyển tiền và Ledger nhất quán.                       |
| M4 – MVP Feature Complete    | Budget, Dashboard, Reports hoàn thành.                           |
| M5 – MVP Accepted            | Đạt kiểm thử chức năng, bảo mật cơ bản và triển khai thành công. |
| M6 – Automation Ready        | OCR và Import hoạt động có bước xác nhận của người dùng.         |
| M7 – Product Extension Ready | AI, đa tiền tệ và tính năng mở rộng được kiểm thử.               |

**Điều kiện quan trọng để nghiệm thu MVP:** Không có lỗi nghiêm trọng làm sai số dư, mất dữ liệu giao dịch, truy cập trái phép dữ liệu người khác hoặc tính sai báo cáo tài chính.

# **7. Risk Management – Ma trận rủi ro**

## **7.1. Risk Matrix**

Thang đánh giá:

- Probability: Low / Medium / High.
- Impact: Low / Medium / High.
- Priority: mức độ ưu tiên xử lý.

| ID  | Risk                                           | Probability | Impact | Priority |
| --- | ---------------------------------------------- | ----------- | ------ | -------- |
| R01 | Sai số khi tính toán tiền tệ                   | Medium      | High   | Critical |
| R02 | Số dư không đồng nhất giữa các ví và giao dịch | Medium      | High   | Critical |
| R03 | Người dùng truy cập dữ liệu của người khác     | Medium      | High   | Critical |
| R04 | Refresh Token bị đánh cắp                      | Medium      | High   | High     |
| R05 | MongoDB transaction không được cấu hình đúng   | Medium      | High   | High     |
| R06 | Trùng giao dịch khi retry API                  | High        | Medium | High     |
| R07 | Query MongoDB chậm khi dữ liệu tăng            | Medium      | Medium | Medium   |
| R08 | Scope Creep trong quá trình phát triển         | High        | Medium | High     |
| R09 | OCR nhận diện sai thông tin hóa đơn            | High        | Medium | High     |
| R10 | AI phân loại sai giao dịch                     | Medium      | Medium | Medium   |
| R11 | Rò rỉ dữ liệu tài chính qua log hoặc AI        | Medium      | High   | Critical |
| R12 | Backup không thể khôi phục                     | Low         | High   | High     |
| R13 | Tỷ giá thay đổi gây sai báo cáo lịch sử        | Medium      | High   | High     |
| R14 | Phụ thuộc dịch vụ bên thứ ba                   | Medium      | Medium | Medium   |

## **7.2. Risk Mitigation**

| ID  | Biện pháp giảm thiểu                                                                                      |
| --- | --------------------------------------------------------------------------------------------------------- |
| R01 | Lưu tiền bằng integer minor units hoặc Decimal128; không dùng floating-point làm nguồn dữ liệu tài chính. |
| R02 | Dùng Ledger, ACID transaction, kiểm tra đối soát số dư định kỳ.                                           |
| R03 | Kiểm tra ownership ở mọi API truy cập tài nguyên.                                                         |
| R04 | Refresh Token rotation, hash token, HttpOnly cookie và phát hiện reuse.                                   |
| R05 | Kiểm tra môi trường MongoDB replica set trước khi triển khai.                                             |
| R06 | Sử dụng Idempotency-Key và unique constraint phù hợp.                                                     |
| R07 | Tối ưu index, phân trang, aggregation pipeline và kiểm thử truy vấn.                                      |
| R08 | Áp dụng Change Request, Product Backlog và kiểm soát scope.                                               |
| R09 | Yêu cầu người dùng xem trước và xác nhận kết quả OCR.                                                     |
| R10 | AI chỉ gợi ý, người dùng có quyền xác nhận hoặc từ chối.                                                  |
| R11 | Mask dữ liệu nhạy cảm, kiểm soát quyền truy cập log, giới hạn dữ liệu gửi cho AI.                         |
| R12 | Kiểm thử Restore định kỳ và xác nhận RPO/RTO.                                                             |
| R13 | Lưu tỷ giá tại thời điểm giao dịch, không ghi đè dữ liệu lịch sử.                                         |
| R14 | Có timeout, retry có kiểm soát, circuit breaker khi cần và phương án thay thế nhà cung cấp.               |

## **7.3. Các rủi ro cần ưu tiên xử lý trước khi Release**

**Critical Risks**

1. Sai lệch số dư hoặc mất tính nhất quán của Ledger.
2. Rò rỉ dữ liệu tài chính giữa các tài khoản.
3. Mất dữ liệu và không thể khôi phục.
4. Rò rỉ thông tin xác thực hoặc dữ liệu cá nhân.
5. Sai lệch giao dịch do retry hoặc thao tác đồng thời.

Những rủi ro này phải có biện pháp phòng ngừa và test case tương ứng trước khi đưa MVP vào sử dụng thực tế.

# **8. Định hướng kiểm thử và chất lượng sản phẩm**

Đối với ứng dụng tài chính, kiểm thử không chỉ tập trung vào giao diện mà phải ưu tiên tính chính xác của nghiệp vụ và dữ liệu.

## **8.1. Testing Strategy**

| Testing Type        | Phạm vi                               | Công cụ đề xuất     |
| ------------------- | ------------------------------------- | ------------------- |
| Unit Testing        | Service, tính toán tiền, validation   | Vitest / Jest       |
| Integration Testing | API và MongoDB                        | Supertest           |
| API Testing         | Request/Response, Auth, Authorization | Postman             |
| E2E Testing         | Luồng người dùng từ đầu đến cuối      | Playwright          |
| Security Testing    | XSS, CSRF, BOLA, Injection            | OWASP ZAP           |
| Performance Testing | Tải API, Dashboard, báo cáo           | k6                  |
| Regression Testing  | Kiểm tra chức năng cũ sau cập nhật    | Playwright / Vitest |

## **8.2. Các test case nghiệp vụ quan trọng**

| Test ID | Tình huống kiểm thử                                    | Expected Result                                          |
| ------- | ------------------------------------------------------ | -------------------------------------------------------- |
| TC-001  | Tạo giao dịch với số tiền âm                           | Reject                                                   |
| TC-002  | Chi tiêu vượt số dư ví                                 | Theo chính sách số dư âm đã xác định                     |
| TC-003  | Chuyển tiền giữa hai ví                                | Cả hai số dư cập nhật chính xác                          |
| TC-004  | Chuyển tiền nhưng một thao tác database thất bại       | Rollback toàn bộ                                         |
| TC-005  | Người A truy cập ví của người B                        | Không được phép                                          |
| TC-006  | Gửi API tạo giao dịch hai lần với cùng idempotency key | Không tạo giao dịch trùng                                |
| TC-007  | Hoàn tác giao dịch                                     | Số dư được phục hồi chính xác                            |
| TC-008  | Sửa giao dịch đã ghi nhận                              | Ledger và audit history nhất quán                        |
| TC-009  | Giao dịch vào thời điểm chuyển ngày                    | Báo cáo đúng múi giờ                                     |
| TC-010  | Báo cáo theo danh mục                                  | Tổng số liệu khớp với Ledger                             |
| TC-011  | Hai request đồng thời sử dụng cùng số dư               | Không phát sinh chi tiêu vượt giới hạn do race condition |
| TC-012  | Khôi phục database từ backup                           | Dữ liệu phục hồi đáp ứng RPO/RTO đã thống nhất           |

**Tiêu chí Release:** Tất cả test case liên quan đến tính đúng đắn của giao dịch, quyền truy cập và tính toàn vẹn dữ liệu phải đạt trước khi phát hành.

# **9. Các giả định cần xác nhận**

Trước khi chuyển kế hoạch này thành SRS/PRD chính thức, cần thống nhất các vấn đề sau:

| STT | Vấn đề            | Giả định hiện tại                                 |
| --- | ----------------- | ------------------------------------------------- |
| 1   | Đối tượng sử dụng | Cá nhân, một tài khoản quản lý dữ liệu riêng.     |
| 2   | Ngôn ngữ          | Tiếng Việt là mặc định, có thể mở rộng tiếng Anh. |
| 3   | Tiền tệ MVP       | VND.                                              |
| 4   | Đa tiền tệ        | Chỉ triển khai Post-MVP.                          |
| 5   | Ví                | Tiền mặt, ngân hàng, ví điện tử.                  |
| 6   | Số dư âm          | Chưa cho phép chi tiêu vượt số dư, cần xác nhận.  |
| 7   | Giao dịch         | Thu, chi, chuyển tiền nội bộ.                     |
| 8   | Xác thực          | Email/password và email verification.             |
| 9   | Phân quyền        | USER và ADMIN.                                    |
| 10  | AI                | Chỉ đề xuất, không tự động ghi nhận giao dịch.    |
| 11  | Ngân hàng         | Không kết nối ngân hàng trực tiếp ở MVP.          |
| 12  | Triển khai        | Web responsive, chưa có mobile native.            |

**Một vấn đề cần đặc biệt xác nhận:** Đây là hệ thống ghi chép tài chính cá nhân hay hệ thống có tích hợp tài khoản ngân hàng thực tế? Hai hướng này có phạm vi nghiệp vụ, bảo mật, tích hợp và yêu cầu tuân thủ khác nhau.

Ngoài ra, trước khi triển khai production tại Việt Nam, cần rà soát quy định hiện hành về bảo vệ dữ liệu cá nhân, quyền của chủ thể dữ liệu, lưu trữ và xử lý dữ liệu qua nhà cung cấp bên thứ ba.

# **10. Ba bước tiếp theo để chuyển sang SRS/PRD**

Tôi đề xuất thực hiện theo thứ tự sau:

# **01**

**Hoàn thiện PRD – Product Requirements Document**

- Product Vision và Business Goals.
- Scope MVP và Post-MVP.
- User Personas và User Stories.
- Functional Requirements và Acceptance Criteria.
- Business Rules và Release Criteria.

Ưu tiên thực hiện đầu tiên

# **02**

**Hoàn thiện SRS – Software Requirements Specification**

- System Overview và System Context.
- Use Case Diagram và Use Case Specifications.
- Activity Diagram và Sequence Diagram.
- Database Design và ERD.
- API Specification (OpenAPI).
- Functional và Non-Functional Requirements.

# **03**

**Technical Design & Implementation Plan**

- System Architecture Document.
- MongoDB Schema và Index Design.
- Backend Folder Structure.
- Frontend Component Architecture.
- API Contract.
- Sprint Backlog và Test Plan.

## **Đề xuất thứ tự thực hiện**

Không nên bắt đầu code ngay. Nên hoàn thiện nghiệp vụ, xác định quy tắc tính số dư và mô hình dữ liệu trước, bởi đây là những thành phần khó thay đổi nhất khi hệ thống đã có dữ liệu thực tế.

**Thứ tự tài liệu nên xây dựng:**

`Project Charter → PRD → SRS → UML/ERD → System Design → API Specification → Sprint Backlog → Development`

## **Kết luận**

Với phạm vi đề xuất, Personal Finance Management System nên được phát triển theo hướng:

- **MVP:** Một ứng dụng quản lý thu chi cá nhân hoàn chỉnh, tập trung vào độ chính xác, bảo mật và trải nghiệm.
- **Post-MVP:** Một nền tảng quản lý tài chính thông minh, có AI, OCR, tự động hóa và phân tích dữ liệu.
- **Architecture:** MERN Modular Monolith, MongoDB Ledger-based data model, RESTful API và JWT Authentication.
- **Core principle:** Financial Data Integrity First – tính chính xác và toàn vẹn dữ liệu tài chính phải được ưu tiên trước các tính năng AI hoặc giao diện nâng cao.

Đây là nền tảng phù hợp để phát triển thành đồ án/capstone hoặc sản phẩm web có khả năng mở rộng thực tế.

**Tài liệu tham chiếu kỹ thuật chính:**

- [OWASP Application Security Verification Standard 5.0](https://asvs.owasp.org/?utm_source=chatgpt.com)
- [OWASP API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/?utm_source=chatgpt.com)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com)
- [MongoDB ACID Transactions](https://www.mongodb.com/docs/manual/core/transactions/?tck=docs\&utm_source=chatgpt.com)

*Bước triển khai tiếp theo nên là PRD phiên bản 1.0, trong đó đặc tả đầy đủ từng module MVP, luồng nghiệp vụ, User Stories, Acceptance Criteria và các quy tắc tính toán tài chính trước khi chuyển sang SRS.*
