# Đọc tin nhắn Facebook

Trình xem bản sao tin nhắn Facebook, xử lý trực tiếp trong trình duyệt trên thiết bị. File JSON và nội dung chat không được tải lên máy chủ.

## Dùng trên máy tính

Mở `index.html` bằng Chrome, Edge hoặc Firefox rồi chọn JSON cuộc trò chuyện (thường là `message_1.json`). Với cuộc trò chuyện dài, ứng dụng chỉ dựng một phần tin nhắn để giữ giao diện mượt; dùng nút tải tin cũ/mới hơn để xem tiếp. Ô tìm kiếm dò cả cuộc trò chuyện và cho phép nhảy tới tin cùng các tin xung quanh.

Lần đầu dùng media, chọn **Kết nối thư mục media** và chọn thư mục media thuộc đúng bản tải Facebook. Dòng trạng thái cho biết số tệp khớp. Một số trình duyệt không lưu quyền thư mục lâu dài.

## Dùng như app trên iPhone

Để Safari cho phép cài lên Màn hình chính, đặt các file `index.html`, `manifest.webmanifest`, `sw.js`, `apple-touch-icon.png`, `icon-192.png` và `icon-512.png` cùng một thư mục trên một website HTTPS. Sau đó mở địa chỉ website bằng Safari, bấm **Chia sẻ → Thêm vào Màn hình chính**. Mở biểu tượng mới sẽ chạy ở chế độ toàn màn hình và khung ứng dụng có thể mở lại khi offline.

Mở `index.html` trực tiếp từ máy tính hoặc ứng dụng Tệp không tạo được bản cài Safari. Bản iPhone có thanh trên gọn, nút chọn JSON, tìm kiếm và menu `•••` cho TXT/HTML/PDF. Chọn JSON từ ứng dụng Tệp; ứng dụng vẫn xử lý nội dung trên thiết bị. Muốn xem ảnh/video, cần có các tệp media tương ứng trên iPhone và cấp quyền truy cập; bản tải JSON một mình có thể chỉ hiện tên tệp đính kèm.

## Xuất và quyền riêng tư

`TXT` phù hợp để lưu/đọc nhanh trên iPhone; `HTML` tạo bản xem bong bóng riêng; `PDF` dùng hộp thoại in của trình duyệt và có thể mất nhiều thời gian với hội thoại dài. Không tải JSON hoặc thư mục media riêng tư lên website hosting: chỉ triển khai các file ứng dụng ở trên.
