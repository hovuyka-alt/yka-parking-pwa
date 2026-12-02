GIỮ XE THÔNG MINH YKA – MÃ NGUỒN YKA PWA V27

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


GHI CHÚ V26 – KIỂM SOÁT NHẬN DIỆN HÀNG DƯỚI
- V26 giữ nguyên bố cục giao diện V25 MenuFix.
- OCR vẫn dùng Tesseract.js tổng quát qua CDN; đây chưa phải mô hình phát hiện biển số chuyên dụng.
- Bộ lọc mới chỉ nhận cụm ký tự riêng biệt dài 4–5 ký tự, ưu tiên dòng OCR cuối; không còn tự cắt 4–5 ký tự cuối của toàn bộ văn bản OCR vì có thể lẫn hàng trên.
- Kết quả chỉ tự điền khi được đọc lặp lại ở ít nhất 2 vùng ảnh hoặc có confidence từ 78 trở lên. Nhân viên vẫn phải kiểm tra trước khi lưu/trả xe.
- Mẫu ảnh kiểm thử do người dùng xác nhận mã hàng dưới là 8054. Chưa có kiểm thử tự động OCR trên thiết bị iPhone thực tế; không cam kết nhận diện đúng ảnh mờ/nghiêng.
- OCR cần Internet để tải thư viện/lõi/dữ liệu ngôn ngữ từ CDN ở lần chạy. Gói ZIP này chưa đóng gói đầy đủ OCR offline.


GHI CHÚ V27 – GIẢM NHẬN NHẦM KÝ TỰ
- OCR chỉ được cấu hình đọc chữ số cho mã hàng dưới, không cho phép chữ cái.
- Bộ lọc không lấy riêng chữ số từ chuỗi lẫn chữ (ví dụ A2034 sẽ bị loại).
- Hỗ trợ ghép chữ số ở cùng một dòng có dấu chấm/khoảng trắng, ví dụ 034.23 thành 03423.
- Đây là biện pháp giảm nhận nhầm, không thay thế mô hình phát hiện biển số chuyên dụng.
- Cần kiểm thử lại trên iPhone thật; nếu OCR không tách được hàng dưới thành dòng riêng thì ứng dụng sẽ yêu cầu nhập tay thay vì đoán.


V28 – NHẬP TAY MẶC ĐỊNH / CÔNG TẮC OCR
- Thêm nút ĐÓNG/MỞ ngay dưới ô nhập mã hàng dưới, căn bên phải.
- Mặc định ĐÓNG mỗi lần tải ứng dụng: không chạy OCR sau khi chụp ảnh.
- Khi MỞ: cho phép chạy OCR thử nghiệm; kết quả vẫn cần nhân viên kiểm tra trước khi lưu.
- Tắt trong lúc OCR đang chạy sẽ dừng ở bước quét tiếp theo.
- Không thay đổi quy tắc lưu/tìm xe bằng mã nhập tay và không đổi giao diện tổng thể.


V29 – TÌM XE TƯƠNG TỰ KHI XE RA
- Khi mã số nhập ở XE RA không khớp chính xác, nút TÌM XE TƯƠNG TỰ mới xuất hiện.
- Tìm tối đa 5 xe đang gửi có mã gần giống (khoảng cách chỉnh sửa tối đa 2 ký tự).
- Mỗi kết quả hiển thị mã đã lưu, giờ vào và ảnh xe lúc vào (nếu có).
- Nhân viên phải xác nhận trước khi cho xe ra; không tự động chọn xe gần giống.
- Nếu khớp chính xác, nút tìm tương tự và danh sách kết quả bị ẩn.


CAP NHAT V30 - YKA TOGGLE & BRAND
- Chuyen nut tu doc bien so thanh cong tac gat (OFF mac dinh, ON mau xanh, OFF mau den mo), dat ben phai.
- Ap dung cho man hinh XE VAO/XE RA (dung chung khu nhap bien so).
- Logo dau trang: YKA lon, SMART PARKING nho ben duoi.
- Cap nhat icon PWA va icon iOS theo nhan dien YKA.
- Giu nguyen logic OCR, camera, vao/ra va tim xe tuong tu.


V31 - QUAN LY LICH SU VA HINH ANH
- Bo sung menu Quan ly du lieu & hinh anh.
- Xoa anh cua xe da ra nhung giu lai bien so va thoi gian.
- Xoa lich su xe da ra kem anh, khong anh huong xe dang gui.
- Xoa toan bo du lieu co 2 lan xac nhan.
- Luu anh xe luc ra neu nhan vien chup anh truoc khi ket thuc luot gui.
- Du lieu van duoc luu cuc bo bang localStorage; nen xuat CSV va sao luu truoc khi xoa.
