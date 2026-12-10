# Đọc tin nhắn Facebook

Trình xem bản sao tin nhắn Facebook chạy hoàn toàn trên thiết bị; nội dung không được tải lên website.

## Mở một file duy nhất

Trong bản tải thông tin Facebook, chọn định dạng JSON và tải đủ **Tin nhắn** cùng **Ảnh và video**. Facebook thường cung cấp các tệp này trong một file ZIP. Mở trang ứng dụng rồi chọn ZIP đó một lần. Nếu ZIP có nhiều cuộc trò chuyện, chọn cuộc trò chuyện muốn xem. Ứng dụng ghép các phần `message_1.json`, `message_2.json`… theo thứ tự và chỉ giải nén media khi cuộn tới.

Nếu đã giải nén bản tải xuống, có thể mở riêng file JSON như trước. JSON đơn lẻ không chứa dữ liệu ảnh/video; muốn xem media thì cần mở ZIP gốc hoặc cấp thư mục media.

## Dùng trên iPhone

1. Mở [Đọc tin nhắn Facebook](https://b4ejji.github.io/facebook-message-reader/) bằng Safari.
2. Chạm nút Chia sẻ → **Thêm vào Màn hình chính** → **Thêm**. Mở biểu tượng mới để dùng như app.
3. Trong ứng dụng, chọn file ZIP Facebook trong ứng dụng Tệp. ZIP lớn có thể mất một lúc để đọc danh mục; ảnh và video được mở dần khi cần.

Safari iOS cần hỗ trợ `DecompressionStream` để mở ZIP nén (iOS/iPadOS 16.4 trở lên thường có hỗ trợ). Nếu ZIP không mở được, cập nhật iOS/Safari hoặc giải nén ZIP trong ứng dụng Tệp rồi chọn JSON.

## Tìm kiếm và lưu

Tìm kiếm dò toàn bộ cuộc trò chuyện đã tải, kể cả tin chưa được vẽ trên màn hình, rồi nhảy tới tin cùng ngữ cảnh. Có thể lưu TXT để đọc nhẹ trên điện thoại, HTML để xem dạng bong bóng hoặc PDF để in.

## Phát triển

GitHub Pages cần các file `index.html`, `manifest.webmanifest`, `sw.js`, `apple-touch-icon.png`, `icon-192.png` và `icon-512.png` cùng ở thư mục gốc. Chỉ triển khai mã ứng dụng; không đưa ZIP, JSON hay media riêng tư lên GitHub.
