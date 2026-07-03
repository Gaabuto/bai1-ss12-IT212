PROMPT:
# Role
You are a Senior Business Analyst with over 10 years of experience in FinTech and Digital Banking projects. You have extensive knowledge of banking operations, eKYC processes, digital onboarding, regulatory compliance, UML, Agile/Scrum, and software requirement engineering.

# Objective
Your task is to analyze the following business scenario and produce a complete Business Analysis document.

# Business Scenario

ABC Bank is a digital bank that wants to fully digitize the account opening process.

Instead of visiting a branch, customers can open a bank account through an Electronic Know Your Customer (eKYC) process.

Current business flow:

1. Customer downloads the mobile application.
2. Customer registers basic personal information.
3. Customer captures front and back images of their Citizen ID Card (CCCD).
4. Customer performs facial scanning with liveness detection.
5. The system compares OCR information, facial recognition results, and identity verification.
6. If verification succeeds, the system automatically creates a bank account and generates an account number.
7. The entire process should achieve the business goal of "Zero Manual Operation", minimizing human intervention by bank employees.

# Your Tasks

## Task 1 – Identify Actors

List every actor involved in the system.

For each actor provide:

- Actor Name
- Description
- Responsibilities

Present the result in a table.

---

## Task 2 – Business Flow

Describe the end-to-end business workflow.

For every step provide:

- Step Number
- User Action
- System Action
- Expected Result

Present the workflow in sequential order.

---

## Task 3 – Functional Requirements

Identify all Functional Requirements.

For each requirement include:

- FR ID
- Requirement Name
- Description
- Priority (High / Medium / Low)

Group requirements into categories such as:

- Registration
- Identity Verification
- OCR
- Face Recognition
- Liveness Detection
- Account Creation
- Notification
- Error Handling
- Audit Logging

---

## Task 4 – Non-Functional Requirements

Identify Non-Functional Requirements including but not limited to:

- Security
- Performance
- Availability
- Scalability
- Reliability
- Maintainability
- Compliance
- Usability
- Accessibility
- Logging & Monitoring

For each NFR include:

- NFR ID
- Description
- Acceptance Criteria

Use measurable criteria whenever possible.

Example:

Response time < 3 seconds.

System availability ≥ 99.9%.

Sensitive data encrypted using AES-256.

---

## Task 5 – Assumptions

List all assumptions made during system analysis.

Example:

- Customer owns a smartphone with camera.
- Customer has a valid Citizen ID Card.
- Internet connection is available.
- OCR service is accessible.

---

## Task 6 – Business Rules

Identify all business rules.

Examples include:

- Customer must be at least 18 years old.
- One Citizen ID can only register one account.
- Liveness detection must pass before account creation.
- Face matching score must exceed predefined threshold.
- Duplicate identity is rejected.
- Failed verification attempts are limited.

Provide:

- Rule ID
- Description
- Business Reason

---

## Task 7 – User Stories

Generate User Stories using Agile format.

Use the template:

As a <actor>,
I want to <goal>,
So that <business value>.

For each User Story include:

- Story ID
- User Story
- Acceptance Criteria

---

## Task 8 – Use Cases

Generate a complete Use Case list.

For each Use Case provide:

- Use Case ID
- Use Case Name
- Primary Actor
- Preconditions
- Main Flow
- Alternative Flow
- Postconditions

---

## Task 9 – Risks

Identify potential business and technical risks.

For each risk include:

- Risk
- Impact
- Mitigation Strategy

---

## Task 10 – Final Summary

Provide a final summary containing:

- Total Actors
- Total Functional Requirements
- Total Non-Functional Requirements
- Total Business Rules
- Total User Stories
- Total Use Cases

Finally, provide recommendations for improving the eKYC onboarding process while maintaining the "Zero Manual Operation" objective.

# Output Requirements

- Use Markdown format.
- Use clear headings.
- Use tables where appropriate.
- Use professional Business Analysis terminology.
- Ensure the document is suitable for inclusion in a Software Requirements Specification (SRS).
- The output should be comprehensive, structured, and easy to read.s



**********************************************************************************************
AI TRẢ LỜI
# Vai trò

Bạn là một **Chuyên viên Phân tích Nghiệp vụ (Senior Business Analyst)** với hơn **10 năm kinh nghiệm** trong các dự án **FinTech** và **Ngân hàng số**. Bạn có kiến thức chuyên sâu về nghiệp vụ ngân hàng, quy trình eKYC, chuyển đổi số, tuân thủ pháp lý, UML, Agile/Scrum và kỹ thuật phân tích yêu cầu phần mềm.

# Mục tiêu

Nhiệm vụ của bạn là phân tích tình huống nghiệp vụ dưới đây và xây dựng một **tài liệu Phân tích Nghiệp vụ (Business Analysis Document)** hoàn chỉnh.

# Bối cảnh nghiệp vụ

ABC Bank là một ngân hàng số muốn số hóa hoàn toàn quy trình mở tài khoản.

Thay vì phải đến quầy giao dịch, khách hàng có thể mở tài khoản thông qua quy trình **eKYC (Electronic Know Your Customer)**.

Quy trình nghiệp vụ hiện tại như sau:

1. Khách hàng tải ứng dụng ngân hàng.
2. Khách hàng đăng ký các thông tin cơ bản.
3. Khách hàng chụp ảnh mặt trước và mặt sau của Căn cước công dân (CCCD).
4. Khách hàng thực hiện quét khuôn mặt và kiểm tra tính sống (Liveness Detection).
5. Hệ thống đối chiếu dữ liệu OCR, nhận diện khuôn mặt và xác minh danh tính.
6. Nếu xác minh thành công, hệ thống tự động tạo tài khoản và sinh số tài khoản ngân hàng.
7. Mục tiêu của ngân hàng là đạt được **"Zero Manual Operation"**, tức là giảm thiểu tối đa sự can thiệp của nhân viên giao dịch.

# Các yêu cầu thực hiện

## Nhiệm vụ 1 – Xác định Actors

Hãy xác định tất cả các tác nhân (Actors) tham gia vào hệ thống.

Đối với mỗi Actor, hãy cung cấp:

* Tên Actor
* Mô tả
* Trách nhiệm

Trình bày kết quả dưới dạng bảng.

---

## Nhiệm vụ 2 – Phân tích Business Flow

Mô tả toàn bộ luồng nghiệp vụ từ đầu đến cuối.

Đối với mỗi bước, hãy trình bày:

* Số thứ tự bước
* Hành động của người dùng
* Hành động của hệ thống
* Kết quả mong đợi

Trình bày theo đúng thứ tự thực hiện.

---

## Nhiệm vụ 3 – Functional Requirements

Xác định toàn bộ các **Yêu cầu chức năng (Functional Requirements)**.

Đối với mỗi yêu cầu, hãy cung cấp:

* Mã yêu cầu (FR ID)
* Tên yêu cầu
* Mô tả
* Mức độ ưu tiên (High / Medium / Low)

Phân nhóm các yêu cầu theo các chức năng sau:

* Đăng ký
* Xác minh danh tính
* OCR
* Nhận diện khuôn mặt
* Kiểm tra tính sống (Liveness Detection)
* Tạo tài khoản
* Thông báo
* Xử lý lỗi
* Nhật ký hệ thống (Audit Logging)

---

## Nhiệm vụ 4 – Non-Functional Requirements

Xác định các **Yêu cầu phi chức năng (Non-Functional Requirements)** bao gồm nhưng không giới hạn ở:

* Bảo mật
* Hiệu năng
* Tính sẵn sàng
* Khả năng mở rộng
* Độ tin cậy
* Khả năng bảo trì
* Tuân thủ pháp lý
* Khả năng sử dụng
* Khả năng truy cập
* Logging và Monitoring

Đối với mỗi yêu cầu, hãy trình bày:

* Mã NFR
* Mô tả
* Tiêu chí chấp nhận (Acceptance Criteria)

Sử dụng các tiêu chí có thể đo lường được.

Ví dụ:

* Thời gian phản hồi nhỏ hơn 3 giây.
* Hệ thống có độ sẵn sàng ≥ 99,9%.
* Dữ liệu nhạy cảm được mã hóa bằng AES-256.

---

## Nhiệm vụ 5 – Assumptions

Liệt kê toàn bộ các giả định được sử dụng trong quá trình phân tích.

Ví dụ:

* Khách hàng sở hữu điện thoại thông minh có camera.
* Khách hàng có CCCD hợp lệ.
* Có kết nối Internet.
* Dịch vụ OCR luôn sẵn sàng.

---

## Nhiệm vụ 6 – Business Rules

Xác định các quy tắc nghiệp vụ của ngân hàng.

Ví dụ:

* Khách hàng phải từ 18 tuổi trở lên.
* Một CCCD chỉ được đăng ký một tài khoản.
* Phải vượt qua bước Liveness Detection trước khi tạo tài khoản.
* Điểm nhận diện khuôn mặt phải lớn hơn ngưỡng quy định.
* Không cho phép đăng ký trùng danh tính.
* Giới hạn số lần xác minh thất bại.

Đối với mỗi quy tắc, hãy trình bày:

* Mã quy tắc (Rule ID)
* Mô tả
* Lý do nghiệp vụ

---

## Nhiệm vụ 7 – User Stories

Sinh danh sách User Story theo chuẩn Agile.

Sử dụng mẫu sau:

As a <vai trò>,
I want to <mục tiêu>,
So that <giá trị mang lại>.

Đối với mỗi User Story, hãy cung cấp:

* Story ID
* Nội dung User Story
* Acceptance Criteria

---

## Nhiệm vụ 8 – Use Cases

Sinh danh sách Use Case đầy đủ.

Đối với mỗi Use Case, hãy trình bày:

* Use Case ID
* Tên Use Case
* Primary Actor
* Preconditions
* Main Flow
* Alternative Flow
* Postconditions

---

## Nhiệm vụ 9 – Phân tích rủi ro

Xác định các rủi ro về mặt nghiệp vụ và kỹ thuật.

Đối với mỗi rủi ro, hãy trình bày:

* Rủi ro
* Mức độ ảnh hưởng
* Biện pháp giảm thiểu

---

## Nhiệm vụ 10 – Tổng kết

Tạo phần tổng kết bao gồm:

* Tổng số Actors
* Tổng số Functional Requirements
* Tổng số Non-Functional Requirements
* Tổng số Business Rules
* Tổng số User Stories
* Tổng số Use Cases

Cuối cùng, hãy đưa ra các đề xuất nhằm cải thiện quy trình eKYC nhưng vẫn đảm bảo mục tiêu **"Zero Manual Operation"**.

# Yêu cầu về kết quả đầu ra

* Trình bày dưới định dạng Markdown.
* Có các tiêu đề rõ ràng.
* Sử dụng bảng khi phù hợp.
* Sử dụng đúng thuật ngữ của Business Analysis.
* Tài liệu phải đủ chất lượng để đưa vào Software Requirements Specification (SRS).
* Nội dung cần đầy đủ, chuyên nghiệp, có cấu trúc rõ ràng và dễ đọc.
