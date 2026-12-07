# LEGAL AI ASSISTANT — Frontend & Quản lý 23 Phiên bản Giao diện (`UI_01` – `UI_23`)

Thư mục `frontend/` quản lý mã nguồn giao diện Next.js đang chạy chính thức và kho lưu trữ **tối đa 23 phiên bản giao diện độc lập** theo quy định phát triển dự án **Trợ lý tra cứu pháp luật sử dụng RAG và Agent**.

## 1. Cấu trúc thư mục

```text
frontend/
├── versions/
│   ├── UI_01/          # Phiên bản giao diện gốc (BẤT BIẾN - KHÔNG ĐƯỢC SỬA/XÓA)
│   ├── UI_02/          # Tạo tự động ở lần chỉnh sửa thứ 2
│   ├── ...
│   └── UI_23/          # Giới hạn tối đa 23 phiên bản
├── src/
│   └── app/
│       └── page.tsx    # Giao diện Next.js chính thức đang sử dụng
├── public/
├── package.json
└── README.md
```

## 2. Quy tắc bắt buộc

1. **Bảo vệ `UI_01`:** `versions/UI_01/` là phiên bản giao diện gốc. Tuyệt đối không chỉnh sửa, ghi đè hoặc xóa.
2. **Không ghi đè phiên bản cũ:** Mỗi yêu cầu chỉnh sửa tạo một thư mục mới `UI_XX` chứa **toàn bộ mã nguồn đầy đủ** của phiên bản đó (kế thừa mọi chức năng hoạt động của phiên bản trước).
3. **Kiểm tra trước khi cập nhật chính thức:** Luôn kiểm tra lỗi code, hiển thị, chức năng cũ/mới và đảm bảo không ảnh hưởng Backend FastAPI trước khi cập nhật giao diện chính.
4. **Quy trình GitHub:**
   - Commit riêng từng phiên bản theo chuẩn: `feat(ui): create UI_01`, `feat(ui): create UI_02`, ..., `feat(ui): create UI_23`.
   - Chỉ push lên nhánh `feature/frontend` của repository `legal-ai-world-3d` (`world3d`) — **không push trực tiếp lên `main`**.
5. **Giới hạn 23 phiên bản:** Khi đạt đến `UI_23`, dừng tạo tự động và hỏi người dùng cách quản lý tiếp theo.

## 3. Lịch sử phiên bản giao diện

| Phiên bản | Trạng thái | Mô tả | Commit |
|---|---|---|---|
| **UI_01** | Bất biến (Baseline) | Khởi tạo giao diện gốc đầy đủ (Next.js `src/` + LEGAL AI WORLD 3D `world-3d/` + kết nối FastAPI) | `feat(ui): create UI_01` |
| **UI_02** | Đã lưu trữ | Galaxy Splash (Cân tách nền) + Trang Intro, 11 mô hình 3D chân thực, định nghĩa + link Google, 5 Video 3D, Chatbot Galaxy kiểu ChatGPT, Admin đo độ chính xác & Swagger Explorer | `feat(ui): create UI_02` |
| **UI_03** | Đã lưu trữ | Đổi sang Hân (Sinh viên Thăng Long), xóa nhãn Nhân vật Khối 3D, xây dựng trọn bộ kịch bản 3D xuyên suốt "Một Hành Trình – 11 Câu Chuyện Pháp Luật" liên kết 11 bục 3D | `feat(ui): create UI_03` |
| **UI_04** | Đã lưu trữ | Đọc trọn vẹn 100% nguyên văn cả 11 câu chuyện + Lời kết (khóa chuyển cảnh chờ đọc hết sạch từng câu), xóa hoàn toàn nhãn Hân (Sinh viên Thăng Long) → Người dẫn chuyện | `feat(ui): create UI_04` |
| **UI_05** | Đã lưu trữ | Lời thoại đọc liền mạch không ngắt quãng bằng 12 tệp MP3 giọng nữ MC truyền cảm (`vi-VN-HoaiMyNeural`), tự động preload cảnh kế tiếp và đồng bộ thanh tua âm thanh | `feat(ui): create UI_05` |
| **UI_06** | Đang sử dụng | Redesign toàn bộ Quảng trường Pháp luật 3D & UI/UX sang phong cách **Mystical Dark Fantasy** (`#080B1E`, `#21123F`, `#8B5CF6`, `#35D9F2`, `#D946EF`, `#D6B36A`), Volumetric Lighting, Selective Bloom, `focusDomain()` chiếu sáng & bay camera tới từng bục 3D, Dark Glassmorphism đồng bộ | `feat(ui): create UI_06` |
