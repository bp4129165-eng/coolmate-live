# COOLMATE LIVE – CHAT & CHALLENGE
Đồ án sinh viên, không phải website chính thức của Coolmate.

## Cài đặt
1. Đăng nhập email mới tại https://console.firebase.google.com/ và tạo project Spark. Tắt Analytics nếu không cần.
2. Add app > Web (</>) > Register app. Sao chép firebaseConfig vào config.js, giữ `window.FIREBASE_CONFIG = {...};`.
3. Authentication > Sign-in method > Anonymous > Enable > Save.
4. Realtime Database > Create Database > Singapore nếu có > Locked mode > Enable. Chép URL database vào databaseURL trong config.js.
5. Database > Rules > dán toàn bộ database.rules.json > Publish.
6. Đăng nhập GitHub bằng email mới, tạo repository public coolmate-live. Upload các file bên trong thư mục này, không upload ZIP. Commit changes.
7. Settings > Pages > Deploy from a branch > main > / (root) > Save. Kiểm tra Actions và mở URL Pages.
8. Nếu gặp auth/unauthorized-domain, thêm tên miền USERNAME.github.io vào Authentication > Settings > Authorized domains.

## Vận hành
Host tạo phòng, chiếu mã QR hoặc gửi link. Người chơi nhập tên rồi tham gia. Host bấm bắt đầu. Soạn câu hỏi, 4 đáp án, chọn đáp án đúng, thời gian (mặc định 15 giây) và điểm (mặc định 100), phát hành. Người chơi bấm một lần, đáp án hiện công khai trong chat. Hết giờ, tab Host đang mở đọc các câu trả lời hợp lệ và ghi kết quả duy nhất. Người đúng đầu tiên theo timestamp máy chủ thắng. Nếu timestamp trùng, UID được dùng làm tiêu chí phân xử cố định. Host cần giữ tab mở, kết nối mạng; nếu mất mạng, kết nối lại sẽ chốt khi có thể. Host có thể soạn câu tiếp theo trong lúc chờ. Kết thúc chỉ sau khi câu đang mở đã chốt. Bảng xếp hạng và CSV tổng hợp các kết quả đã chốt. Người chơi bằng điểm được sắp theo tên; có thể trao đồng hạng.

## Lưu ý
Cấu hình chưa điền; cần Firebase project mới. Không dùng API key dịch vụ hoặc tài khoản service account. Firebase web config là thông tin client, bảo mật dựa vào Rules. Chỉ Host được ghi kết quả và đọc đáp án riêng; đây là thiết kế tin cậy Host, không phải hệ thống thi có bảo đảm chống gian lận tuyệt đối. Chat công khai đáp án theo yêu cầu. Có thể tắt chat tự do, không ảnh hưởng nút trả lời. Mã phòng không phải mật khẩu; người biết mã có thể tham gia khi phòng chờ. Mỗi trình duyệt dùng anonymous UID, không ngăn được tạo nhiều danh tính trên nhiều trình duyệt. Dữ liệu lưu trong Firebase cho đến khi xóa phòng/secrets bằng Console. Không thu thập thông tin nhạy cảm. Chưa kiểm thử Firebase thực tế hoặc tải 40 thiết bị; hãy thử 2–3 thiết bị trước, rồi thử cả lớp. QR dùng CDN, nếu không tải được hãy dùng link hoặc mã phòng.
