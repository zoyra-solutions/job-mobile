# job-mobile

📱 Recruitment Mobile App – Technical & Product Documentation
Mục tiêu tổng thể

Ứng dụng dành cho Freelancer / Agency (Recruiter) – cho phép:

Tìm và ứng tuyển các đơn tuyển (vacancy) do Employer đăng.

Upload hồ sơ ứng viên (Candidate) nhanh chóng (đơn / hàng loạt).

Theo dõi trạng thái tuyển dụng của từng hồ sơ (pipeline).

Nhận hoa hồng tự động khi ứng viên được ký hợp đồng.

Xem KPI, bảng xếp hạng, thành tích, và giao dịch thanh toán.

Hỗ trợ offline mode, upload CV bằng ảnh, và AI gợi ý việc phù hợp.

🔧 1. Kiến trúc & Công nghệ
Thành phần	Công nghệ
Framework	Flutter 3.22+ (Dart SDK ≥ 3.4)
State Management	Riverpod / Bloc (tùy team chọn chuẩn)
Data	REST API (.NET Core backend) + Firebase Realtime Push
Storage	Hive / Isar local DB (offline cache)
Upload	Multipart upload (Dio) + Background upload queue
Notification	Firebase Cloud Messaging (FCM)
Authentication	JWT (Bearer Token), Refresh Token flow
Analytics	Firebase Analytics + Sentry Crashlytics
Deployment	Android (Play Store) / iOS (App Store)
🧭 2. Flow người dùng chính
A. Đăng nhập / Đăng ký

Phương thức: Email / SĐT + OTP / mật khẩu.

Luồng:

Nhập số điện thoại / email

Nhận OTP → xác thực

Tạo hồ sơ recruiter (tên, ảnh, agency name, tài khoản ngân hàng).

API:

POST /api/auth/login

POST /api/auth/register

POST /api/auth/refresh

B. Trang chủ – “Đơn tuyển khả dụng”

Hiển thị danh sách Vacancies khả dụng theo khu vực / ngành nghề.

Bộ lọc:

Khu vực, ngành, mức lương, thời hạn, trạng thái.

Hỗ trợ AI Suggestion:

Gợi ý các job phù hợp với kỹ năng hồ sơ đã upload.

Tác vụ:

Nhấn vào job → Xem chi tiết → Nút "Gửi hồ sơ ứng viên".

API:

GET /api/vacancies

GET /api/vacancies/{id}

C. Upload hồ sơ ứng viên

Tính năng quan trọng nhất.

1. Upload đơn

Nhập thủ công hoặc chọn file:

PDF/DOC → hệ thống tự parse bằng AI CV Parser.

Trường:

name, gender, phone, email, skill_tags, experience, salary_expected, notes.

Upload ảnh CCCD / video giới thiệu.

Submit → POST /api/vacancies/{id}/applications.

2. Bulk Upload

Chọn file .csv hoặc .xlsx + thư mục CV.

Ứng dụng quét và đẩy batch lên server qua background worker.

Khi offline → queue lưu local, tự sync khi có mạng.

API:

POST /api/vacancies/{id}/applications/bulk

POST /api/files/upload

D. Quản lý ứng viên (Pipeline View)

Giao diện Kanban hiển thị pipeline tuyển dụng:

Mới → Đã duyệt → Phỏng vấn → Ký hợp đồng → Nhận hoa hồng


Cho phép kéo thả (drag & drop) để thay đổi trạng thái.

Khi thay đổi: gọi PATCH /api/applications/{id}/status.

Mỗi update có log hiển thị “Ai cập nhật / Lúc nào”.

E. Hoa hồng & Ví nội bộ

Trang “Thu nhập của tôi” hiển thị:

Mục	Mô tả
Hoa hồng đang chờ (Pending)	Commission chưa được duyệt
Đã thanh toán (Paid)	Commission đã chuyển khoản
Đang tạm giữ (Held)	Escrow chưa release
Tổng doanh thu tháng	Tổng earnings theo kỳ

Có nút "Rút tiền" → gọi POST /api/commissions/{id}/payout.

Tích hợp API ngân hàng → hệ thống cập nhật trạng thái realtime (webhook).

API:

GET /api/recruiters/{id}/commissions

POST /api/commissions/{id}/payout

F. KPI & Gamification

Dashboard KPI với hiệu ứng gamification:

Chỉ số	Công thức
CV Sent	Tổng hồ sơ gửi trong kỳ
Pass Rate	(Pass / Tổng gửi) × 100%
Earnings	Tổng hoa hồng được thanh toán
Rank	Bronze / Silver / Gold / Diamond

Hiệu ứng “🎉 Confetti” khi đạt KPI.

Badge tự động unlock theo mốc.

Bảng xếp hạng “Top Recruiters of the Week”.

API:

GET /api/reports/kpi?recruiterId=&from=&to=

G. Chat & Thông báo realtime

Chat trực tiếp với Employer qua Firebase Realtime Chat.

Gửi nhanh các template:

“Mời phỏng vấn”, “Đã pass”, “Không phù hợp”.

Push notification (FCM):

Khi employer phản hồi / thay đổi trạng thái / payout hoa hồng.

H. Hồ sơ cá nhân (Profile)

Chỉnh sửa thông tin recruiter: tên, agency, tài khoản ngân hàng, ảnh đại diện.

Tạo QR Profile để chia sẻ → employer quét sẽ thấy danh sách ứng viên đã gửi.

API:

GET /api/users/me

PUT /api/users/me

🧠 3. AI & Automation
Tính năng	Mô tả
AI CV Parsing	Trích xuất thông tin từ PDF/DOC CV (name, phone, skills)
AI Job Matching	Đề xuất job phù hợp khi upload CV
Smart Auto-fill	Tự điền form dựa trên file CV
Recruiter Copilot	Chatbot hỗ trợ thao tác nhanh (“Gửi hồ sơ”, “Thống kê KPI”)
🧩 4. Offline & Performance

Offline-first architecture (Hive / Isar caching).

Background upload queue cho CV & ảnh.

Thao tác mượt ngay cả mạng yếu.

Giới hạn bộ nhớ cache 100MB, tự động xóa sau 7 ngày.

💳 5. Thanh toán & Bảo mật

Tài khoản ngân hàng được mã hóa AES-256.

Không lưu plain text trên device.

Giao dịch qua Bank API → xác thực OAuth2.

Log mọi payment event vào Transactions.

📊 6. Báo cáo

KPI cá nhân: biểu đồ dạng line/bar.

Thu nhập theo tháng: GET /api/reports/kpi

Thống kê pipeline: số ứng viên / trạng thái.

🔐 7. Quyền & Phân vai
Role	Quyền
Recruiter	Upload, xem KPI, nhận hoa hồng
Employer	Duyệt hồ sơ, cập nhật trạng thái
Admin	Xem tất cả, quản lý payout & dispute
🧱 8. Cấu trúc thư mục Flutter (gợi ý)
lib/
 ├─ app/
 │   ├─ main.dart
 │   ├─ router.dart
 │   └─ di/
 ├─ modules/
 │   ├─ auth/
 │   ├─ vacancy/
 │   ├─ application/
 │   ├─ commission/
 │   ├─ profile/
 │   ├─ chat/
 │   ├─ dashboard/
 │   └─ settings/
 ├─ shared/
 │   ├─ widgets/
 │   ├─ theme/
 │   ├─ utils/
 │   ├─ network/
 │   └─ constants/
 └─ data/
     ├─ models/
     ├─ repositories/
     └─ datasources/

9. Acceptance Criteria (Mobile MVP)

 Recruiter đăng nhập / đăng ký được.

 Xem danh sách job từ API.

 Upload hồ sơ ứng viên đơn thành công.

 Pipeline hiển thị trạng thái ứng viên.

 Hoa hồng hiển thị đúng theo commission.

 KPI dashboard hoạt động.

 Push notification nhận được từ backend.
