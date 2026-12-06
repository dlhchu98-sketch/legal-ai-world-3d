# CHANGELOG

Mọi thay đổi quan trọng của phần mềm **LEGAL AI ASSISTANT** đều được ghi nhận tại tài liệu này theo chuẩn [Semantic Versioning](https://semver.org/lang/vi/) (`MAJOR.MINOR.PATCH`).

> **Lưu ý phân biệt:** Tài liệu này ghi nhận **Phiên bản Phần mềm (Software Version)**. Phiên bản của từng tệp văn bản pháp luật (**Data Version**: `Version 1`, `Version 2`...) được quản lý độc lập trong cơ sở dữ liệu và bảng `document_versions`.

---

## [1.0.0] - 2026-12-01

### Tính năng mới (Added)
- **Hệ thống Quản lý Phiên bản Dữ liệu bất biến (Immutable Data Versioning):**
  - Tạo phiên bản tự động (`Version 1`, `Version 2`, `Version 3`...) mỗi khi quản trị viên cập nhật tài liệu pháp luật, tuyệt đối không ghi đè tệp vật lý gốc.
  - Quản lý đầy đủ vòng đời trạng thái phiên bản: `PENDING`, `PROCESSING`, `ACTIVE`, `SUPERSEDED`, `FAILED`, `ARCHIVED`.
  - Hỗ trợ xem chi tiết từng phiên bản, tải xuống tệp phiên bản cũ, so sánh khác biệt (`Diff`) theo Điều/Khoản giữa hai phiên bản và khôi phục (`Rollback`) phiên bản cũ mà không xóa phiên bản mới hơn.
  - Bảo toàn phiên bản đang hoạt động (`ACTIVE`) nếu phiên bản cập nhật mới gặp lỗi xử lý hoặc mất kết nối Qdrant.
- **Tích hợp Versioning & Hiệu lực Pháp luật vào RAG / Qdrant:**
  - Gắn metadata `version_id`, `version_number`, `is_active_version`, `legal_status`, `effective_date`, `expiry_date` vào từng chunk trên cơ sở dữ liệu và Qdrant.
  - Truy xuất mặc định chỉ lấy các chunk từ phiên bản `ACTIVE`, không trộn lẫn hai phiên bản khác nhau của cùng một văn bản.
  - Hỗ trợ lọc tra cứu theo thời điểm hiệu lực pháp lý (`as_of_date`).
- **Chuẩn hóa Câu trả lời Pháp lý 6 phần & Citation Validator:**
  - Hiển thị rõ 6 phần: *1. Tóm tắt vấn đề*, *2. Căn cứ pháp lý* (đầy đủ Cơ quan ban hành, Ngày ban hành, Ngày hiệu lực, Phiên bản dữ liệu, Điều/Khoản/Điểm), *3. Phân tích và giải thích*, *4. Kết luận*, *5. Nguồn tham khảo*, *6. Trạng thái kiểm tra trích dẫn* (`PASS` / `FAIL` / `NEEDS_REVIEW` / `UNVERIFIED`).
  - Phân rã câu hỏi đa vấn đề để truy xuất đồng thời trên nhiều văn bản pháp luật.
- **Hoàn thiện Cổng Người dùng (USER) và Cổng Quản trị (ADMIN):**
  - USER Portal: Bổ sung trang *Giới thiệu*, bộ lọc thời điểm hiệu lực trên Chatbot, cảnh báo giới hạn pháp lý chuẩn và cô lập lịch sử tra cứu theo tài khoản.
  - ADMIN Portal: Đầy đủ 10 phân hệ (*Dashboard*, *Quản lý tài liệu pháp luật*, *Thêm tài liệu mới*, *Quản lý phiên bản dữ liệu*, *Quản lý lịch sử cập nhật*, *Quản lý phiên bản phần mềm*, *Quản lý người dùng*, *Nhật ký hoạt động*, *Kiểm tra hệ thống*, *Cấu hình hệ thống*).
- **Quản lý Phiên bản Phần mềm (`Version API`):**
  - Bổ sung `/api/version`, `/api/version/releases`, `/api/version/changelog` và giao diện quản lý Release / `CHANGELOG.md`.

### Sửa lỗi & Bảo mật (Fixed & Security)
- Khắc phục hành vi ghi đè tệp gốc khi tải lên bản cập nhật của văn bản đã tồn tại.
- Khóa chặt kiểm tra phân quyền `RBAC` tại Backend: chặn tài khoản vai trò `USER` gọi trực tiếp các API quản trị hoặc thay đổi kho văn bản (`403 Forbidden`).
- Bổ sung kiểm tra quyền sở hữu trên toàn bộ API xem/xóa lịch sử và hội thoại cá nhân.
- Ghi nhận đầy đủ nhật ký hoạt động (`activity_logs`) cho mọi thao tác quan trọng của quản trị viên.

---

## [0.9.0] - 2026-11-27

### Tính năng mới (Added)
- Điều phối luồng hỏi đáp nhiều bước theo kiến trúc LangGraph Agent kèm vòng lặp `Self-Correction`.
- Kiểm chứng trích dẫn 6 tiêu chí thực tế trên CSDL và kho vector Qdrant.
- Xác thực người dùng bằng `JWT`, thu hồi token khi đăng xuất và phân quyền `USER` / `ADMIN`.
- Tự động chuyển đổi thư mục văn bản (`.doc`, `.docx`, `.pdf`) sang định dạng `.txt` chuẩn UTF-8.

### Sửa lỗi (Fixed)
- Chuyển tác vụ quét thư mục lúc khởi động sang luồng nền và bật chế độ `WAL` cho SQLite tránh khóa CSDL.

---

## [0.5.0] - 2026-11-20

### Tính năng mới (Added)
- Xây dựng pipeline tiền xử lý và chia nhỏ văn bản quy phạm pháp luật Việt Nam theo cấu trúc `Phần -> Chương -> Mục -> Điều -> Khoản -> Điểm` bảo toàn 100% nội dung gốc.
- Nạp 20 văn bản pháp luật thật (`12.679` chunks) và tách biệt bộ 269 câu hỏi kiểm thử khỏi kho vector Qdrant.
