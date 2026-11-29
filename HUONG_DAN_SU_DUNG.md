# 🌱 HƯỚNG DẪN SỬ DỤNG GIA HUY FARM (NỀN TẢNG NÔNG NGHIỆP SỐ, KHẢO SÁT VƯỜN, BLOG MÙA VỤ & CỬA HÀNG)

Ứng dụng **Gia Huy Farm** tích hợp **2 không gian chuyên biệt trên cùng 1 địa chỉ web (`https://kappaitokcr.github.io/giahuyfarm/`)**:
1. **🌐 Website Công khai Gia Huy Farm (Dành cho Khách hàng, Đại lý & Đối tác thu mua):**
   - **Trang chủ Sinh thái (Tùy biến 100% không cần code):** Giới thiệu vùng trồng đất đỏ Bazan Kông Chro, Banner thực địa, 4 trụ cột canh tác Hữu cơ - Sinh học, câu chuyện nhà vườn tiêu điểm và chỉ số trực tuyến từ vườn.
   - **Khảo sát & Hồ sơ Vườn:** Hồ sơ thực địa từng lô canh tác (Đất đai & độ pH, nguồn nước tưới, vi khí hậu, mật độ cây, sức khỏe sinh trưởng, sản lượng dự kiến, chỉ số an toàn cách ly PHI) + Biểu mẫu **Đăng ký Tham quan Khảo sát / Đặt Bao tiêu Mùa vụ**.
   - **Nhật ký Canh tác Trực tuyến:** Theo dõi minh bạch hoạt động tưới nước, bón phân hữu cơ vi sinh, phun thảo mộc theo thời gian thực (tự động ẩn tuyệt đối mọi chi phí, giá vốn & sổ quỹ nội bộ).
   - **Bài viết & Mùa vụ (`POSTS`):** Chuyên mục tạp chí *Câu chuyện Nhà vườn*, *Thông báo Mùa vụ*, *Kỹ thuật Canh tác Sạch* và *Khách thăm & Bao tiêu* — hỗ trợ đọc chi tiết toàn màn hình, xem album ảnh phóng to, phát trực tiếp video YouTube / Shorts (hoặc mở nhanh TikTok / Facebook), liên kết thẳng tới Khu vườn & Sản phẩm đặt mua, và chia sẻ link trực tiếp từng bài (`?post=...`).
   - **Truy xuất Nguồn gốc QR & Cửa hàng Nông sản:** Tra cứu chứng nhận điện tử theo Mã lô / Mã vườn và đặt mua nông sản tươi trực tiếp (COD hoặc chuyển khoản nhanh VietQR).
2. **🔐 Hệ thống Quản trị Nội bộ ERP & CMS Không Cần Code (Dành cho Chủ trại & Nhân sự):**
   - Bấm nút **`🔐 Quản trị`** ở thanh điều hướng trên cùng để đăng nhập, tùy chỉnh toàn bộ Banner/Ảnh Trang chủ & đăng bài viết mới (`🌐 Giao diện & Bài viết Web`), ghi nhật ký 10 giây ngoài vườn, cập nhật khảo sát vườn, quản lý kho vật tư, thu hoạch, đơn hàng, sổ quỹ & Bảo vệ Database 3 Lớp.

---

## 1. Tùy chỉnh Giao diện Trang chủ & Đăng Bài viết / Hình ảnh (0% Code)
1. Vào mục **`🌐 Giao diện & Bài viết Web`** trên thanh menu Quản trị (hoặc bấm nút tắt **`🎨 Sửa Giao diện / Đăng Bài`** ngay trên thanh đầu trang khi đang ở chế độ `🌐 Web Khách xem`).
2. **Tùy chỉnh Banner & Trang chủ:**
   - Sửa trực tiếp dòng nhãn Eyebrow, Tiêu đề chính, Cụm chữ xanh nhấn mạnh, Đoạn mô tả phụ, Ảnh lớn Banner + Nhãn vị trí + Chú thích, 3 thẻ ảnh nhỏ và 4 thẻ Cam kết Sinh thái.
   - Có sẵn nút **`↺ Reset về mặc định`** 1 chạm để khôi phục giao diện gốc bất kỳ lúc nào (hệ thống tự động lưu bản dự phòng vào Hộp đen trước khi reset).
3. **Đăng Bài viết & Tin Mùa vụ (`✍️ + Đăng Bài Viết / Tin Mùa Vụ`):**
   - Viết câu chuyện nhà vườn nhiều đoạn văn, ghim nổi bật (`📌 Tiêu điểm`), bật/tắt công khai, gắn link Video **YouTube / Shorts / TikTok / Facebook**, và liên kết trực tiếp tới **Khu vườn** hoặc **Sản phẩm đang bán**.
4. **Nhập ảnh Kép thông minh & Chống đầy bộ nhớ Cloud 1MB:**
   - Mọi khung chọn ảnh (Trang chủ, Bài viết, Khảo sát vườn, Sản phẩm) đều hỗ trợ **Tải ảnh trực tiếp từ Điện thoại / Máy tính** (tự nén JPEG sắc nét) **HOẶC Dán đường link ảnh ngoài / Link chia sẻ Google Drive** (tự động chuyển `drive.google.com/file/d/<ID>/...` sang link ảnh trực tiếp).
   - Hệ thống tự động tách các ảnh dung lượng lớn sang tài liệu Media phụ trên Cloud kết hợp bộ nhớ đệm `IndexedDB` (`giahuy_farm_media_cache`), giúp đăng hàng trăm ảnh không bao giờ chạm giới hạn 1MB của Firestore nhưng vẫn giữ nguyên vẹn 100% ảnh gốc khi tải file sao lưu `.JSON`.

---

## 2. Cách chia sẻ Website, Bài viết & Mã QR cho Khách hàng / Thương lái
1. **Địa chỉ Website Trực tuyến 24/7:** `https://kappaitokcr.github.io/giahuyfarm/`
2. **Gửi Link / Mã QR Toàn Trang Web (`🔗 Gửi Link Web`):** Lấy đường dẫn hoặc mã QR gắn lên Zalo, Facebook Fanpage, danh thiếp nhà vườn.
3. **Gửi Link Trực tiếp Bài viết Mùa vụ (`🔗 Copy Link` trong bài viết):** Gửi qua Zalo / Facebook để khách bấm vào mở đọc thẳng bài viết hoặc thông báo thu hoạch đó.
4. **Gửi Link / Mã QR Theo dõi Riêng Từng Khu Vườn (`🔗 QR` trên thẻ Lô vườn):** Khách đặt bao tiêu hoặc đặt trước mùa vụ quét mã để xem hồ sơ khảo sát & nhật ký riêng của đúng lô đó.
5. **In Tem QR Dán Bao Bì (`🧺 Thu hoạch & Truy xuất QR`):** In 12 tem QR trên giấy A4/Decal dán lên thùng/hộp nông sản.

---

## 3. Tài khoản Quản trị Mặc định
- **Chủ trang trại (Toàn quyền + CMS Web):** `admin` / `123456`
- **Kỹ thuật / Quản vườn (Ẩn Sổ quỹ tài chính, có quyền CMS & Bài viết):** `kythuat` / `123456`
- **Phụ trách Bán hàng & Đóng gói (Bán hàng + CMS & Bài viết):** `banhang` / `123456`
- **Nhân công làm vườn (Chỉ ghi Nhật ký & Chụp ảnh vườn):** `nhancong` / `123456`
*(Đổi mật khẩu bất kỳ lúc nào trong mục **⚙️ Cài đặt & Bảo vệ DB**).*
