GIỮ XE THÔNG MINH YKA – MÃ NGUỒN iOS V21

Gói này dùng để tải lên repository Git kết nối với Codemagic và build IPA.
Đây là MÃ NGUỒN, chưa phải file IPA đã build.

NỘI DUNG
- www/index.html: giao diện và logic từ bản PC V21 đã được anh duyệt tạm thời.
- package.json: Capacitor 8.6.3.
- capacitor.config.json: Bundle ID com.nuicaoli.giuxesmart.
- codemagic.yaml: workflow build unsigned IPA, Node 22 và Xcode mới.
- ios-config/Info.plist.camera-snippet.xml: quyền camera và thư viện ảnh.

CÁCH BUILD IPA BẰNG CODEMAGIC
1. Giải nén ZIP.
2. Đưa toàn bộ nội dung bên trong thư mục GiuXeSmart_YKA_iOS_V21_Source_Codemagic lên một repository Git (GitHub/Bitbucket) mới hoặc repository dự án hiện tại. Đặt codemagic.yaml ở thư mục gốc.
3. Trên Codemagic, thêm/kết nối repository đó.
4. Chọn workflow: giuxesmart-yka-ios.
5. Nhấn Start new build.
6. Khi build thành công, mở Artifacts và tải GIU-XE-THONG-MINH-YKA-V21-unsigned.ipa.
7. Dùng Sideloadly để ký/cài IPA lên iPhone như quy trình anh đã dùng trước đây.

LƯU Ý QUAN TRỌNG
- IPA do workflow này tạo là IPA unsigned. Cần ký bằng Sideloadly hoặc cấu hình ký phân phối hợp lệ trước khi cài.
- Chưa có Xcode trong môi trường tạo ZIP nên em không thể tự build/kiểm thử IPA ở đây. Codemagic sẽ thực hiện build trên máy Mac đám mây.
- OCR dùng Tesseract.js từ CDN; cần Internet để tải bộ OCR. Nếu không đọc được, nhân viên nhập biển số bằng tay.
- Camera trên iPhone cần cấp quyền. Sau khi cài, hãy thử mở camera, chụp ảnh, OCR, xe vào, tìm xe ra, xác nhận xe ra.
- Dữ liệu xe đang lưu cục bộ bằng localStorage với khóa gxs_pc_v2; không đồng bộ lên máy chủ. Không xóa ứng dụng hoặc dữ liệu trình duyệt khi đang có dữ liệu quan trọng. Nên xuất CSV/sao lưu theo quy trình vận hành.
- Bản V21 là bản thử nghiệm thực tế ban đầu, chưa nên dùng làm hệ thống thương mại duy nhất cho đến khi kiểm thử camera, dữ liệu và khôi phục trên iPhone thật.

THÔNG TIN ỨNG DỤNG
- Tên: GIỮ XE SMART (YKA)
- Bundle ID: com.nuicaoli.giuxesmart
- Capacitor: 8.6.3
- Mục tiêu iOS: 15.0 trở lên


OCR V21: Tesseract.js và dữ liệu tiếng Anh được đóng gói vào ứng dụng qua postinstall; nhận dạng thực hiện cục bộ sau khi tài nguyên đã cài trong app. Không dùng YOLO/PP-OCRv5 trong bản này. Đây là bước nâng cấp OCR offline bằng xử lý ảnh nhiều biến thể; độ chính xác với biển số mờ/che khuất cần kiểm thử thực tế. Ảnh gốc lưu hồ sơ không bị chỉnh sửa.
Lưu ý: mã OCR này là bộ đọc ký tự tổng quát, chưa phải mô hình phát hiện/cắt biển số chuyên dụng.
