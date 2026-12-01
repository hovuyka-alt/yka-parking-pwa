GIỮ XE THÔNG MINH YKA – BẢN PWA THỬ NGHIỆM (DỰA TRÊN GIAO DIỆN V21 CAMERA)

MỤC ĐÍCH
- Chạy thử trên iPhone bằng Safari và Thêm vào Màn hình chính.
- Không cần bật Developer Mode, không cần IPA, không cần App Store.
- Dễ thay đổi: chỉ cần sửa index.html và tải lại lên hosting.

CẤU TRÚC CẦN ĐƯA LÊN HOSTING
- index.html
- manifest.webmanifest
- service-worker.js
- thư mục icons/ (đủ 3 ảnh biểu tượng)

CÁCH ĐƯA LÊN GITHUB PAGES MIỄN PHÍ
1. Tạo repository GitHub mới, ví dụ: yka-parking-pwa (Public).
2. Chọn Add file > Upload files.
3. Kéo index.html, manifest.webmanifest, service-worker.js và nguyên thư mục icons/ lên cấp gốc repository.
4. Commit changes.
5. Vào Settings > Pages.
6. Ở Build and deployment, chọn Deploy from a branch.
7. Branch: main; Folder: /(root), rồi Save.
8. Chờ GitHub Pages triển khai. Mở lại Settings > Pages để lấy địa chỉ HTTPS được cấp.

CÀI TRÊN IPHONE
1. Mở địa chỉ HTTPS bằng Safari (không dùng trình duyệt bên trong Facebook/Zalo).
2. Nhấn nút Chia sẻ.
3. Chọn Thêm vào Màn hình chính (Add to Home Screen).
4. Nếu có lựa chọn Open as Web App / Mở dưới dạng ứng dụng web thì bật lên.
5. Nhấn Thêm, rồi mở biểu tượng YKA trên màn hình chính.
6. Khi hỏi quyền camera, chọn Cho phép.

CẬP NHẬT NHANH KHI ĐANG TEST
1. Sửa index.html trên máy tính.
2. Vào GitHub repository, mở index.html > Edit (biểu tượng bút) hoặc Upload files để thay thế.
3. Commit changes.
4. Mở YKA trên iPhone, tải lại trang. Nếu bản cũ còn do cache, đóng hẳn web app rồi mở lại; có thể cần xóa dữ liệu website trong Safari khi đổi lớn.

LƯU Ý QUAN TRỌNG
- Camera trên iPhone cần HTTPS và người dùng cấp quyền.
- Đây là bản PWA thử nghiệm, không phải IPA và không phải bản phát hành App Store.
- Dữ liệu lưu bằng localStorage trên chính trình duyệt/thiết bị. Không tự đồng bộ giữa nhiều máy; xóa dữ liệu Safari có thể làm mất dữ liệu thử nghiệm. Không dùng dữ liệu khách thật nếu chưa có sao lưu.
- OCR và thư viện nhận diện trong bản V21 gốc cần được kiểm tra thực tế. Service worker chỉ cache các tệp giao diện cùng miền; không đảm bảo OCR chạy offline nếu thư viện/model còn tải từ Internet/CDN.
- Chưa xác nhận camera/OCR trên iPhone vật lý. Cần thử XE VÀO, XE RA, chụp ảnh, tải lại ứng dụng và kiểm tra dữ liệu.
- Ảnh xe và người là dữ liệu cá nhân: chỉ thử với dữ liệu được phép, bảo vệ điện thoại và không chia sẻ công khai.
