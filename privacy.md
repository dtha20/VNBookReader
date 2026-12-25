# Chính sách quyền riêng tư – VNBookReader

**Ngày có hiệu lực:** [điền ngày phát hành chính sách]  
**Nhà phát triển/đơn vị chịu trách nhiệm:** [điền tên cá nhân hoặc pháp nhân]  
**Email liên hệ:** [điền email hỗ trợ quyền riêng tư]

Chính sách này áp dụng cho ứng dụng Android **VNBookReader** (`com.dtha20.vnbookreader`). Vui lòng điền các phần trong ngoặc vuông trước khi đưa chính sách lên một địa chỉ web công khai và gửi ứng dụng lên Google Play.

## Tóm tắt

VNBookReader không yêu cầu tạo tài khoản trong ứng dụng và không có máy chủ riêng để nhận nội dung sách hoặc tiến độ đọc. Sách do người dùng chọn, văn bản trích xuất, dấu trang, tùy chọn đọc và dữ liệu giới hạn sử dụng được lưu cục bộ trong vùng dữ liệu của ứng dụng. Ứng dụng kết nối Internet để tải mô hình giọng nói từ Hugging Face và để Google Play Billing hiển thị/xử lý giao dịch mua trong ứng dụng.

## Thông tin được xử lý

### Dữ liệu được lưu trên thiết bị

Ứng dụng có thể lưu các dữ liệu sau trong bộ nhớ riêng của ứng dụng:

- Tệp sách/văn bản đã trích xuất, tên sách, danh mục và thông tin thư viện.
- Vị trí đọc, dấu trang, giọng đọc, tốc độ, cỡ chữ, nền đọc và một số tùy chọn giao diện/điều khiển.
- URI thư mục được dùng gần nhất để khởi tạo lần chọn tệp tiếp theo (nếu nhà cung cấp tài liệu hỗ trợ).
- Thời điểm dùng thử, thời lượng TTS đã dùng và trạng thái mở khóa để thực hiện giới hạn miễn phí.
- Các tệp mô hình TTS đã tải và một số tệp tạm trong cache khi trích xuất tài liệu.

Ứng dụng không dùng các dữ liệu sách hoặc tiến độ này để lập hồ sơ quảng cáo. Tệp tạm được tạo trong quá trình trích xuất sẽ được xóa sau khi xử lý thành công hoặc thất bại; hệ điều hành cũng có thể dọn cache.

### Tệp do người dùng chọn

Người dùng chủ động chọn tài liệu qua bộ chọn tài liệu Android. Ứng dụng đọc các tệp được chọn để trích xuất văn bản và lưu bản văn bản vào thư viện riêng của ứng dụng. Nội dung sách không được gửi đến máy chủ của nhà phát triển. Nhà cung cấp tệp, dịch vụ lưu trữ đám mây hoặc ứng dụng bộ chọn mà người dùng sử dụng có thể áp dụng chính sách riêng của họ.

### Kết nối tải mô hình

Khi cần mô hình TTS, ứng dụng tải các tệp ONNX từ kho VieNeu-TTS v3 Nano trên Hugging Face qua HTTPS. Ứng dụng gửi yêu cầu tải các tệp mô hình; nội dung sách và văn bản người dùng không được đính kèm vào yêu cầu tải này. Hugging Face và hạ tầng mạng liên quan có thể nhận dữ liệu kết nối tiêu chuẩn (ví dụ địa chỉ IP, thời gian và thông tin yêu cầu) theo cách vận hành và chính sách riêng của họ.

Việc tải mô hình chỉ cần thiết khi mô hình chưa có trên thiết bị. Sau khi tải đủ mô hình, chức năng trích xuất sách và tổng hợp TTS hoạt động trên thiết bị mà không cần gửi văn bản sách lên mạng.

### Google Play Billing và giao dịch Donate

Nếu người dùng chọn Donate/mở khóa, ứng dụng dùng Google Play Billing để truy vấn sản phẩm `donate_10k`, mở giao diện thanh toán của Google Play, kiểm tra quyền mua và khôi phục giao dịch. Google Play xử lý thông tin tài khoản, phương thức thanh toán, đơn hàng và giao dịch theo [Chính sách quyền riêng tư của Google](https://policies.google.com/privacy). VNBookReader không nhận hoặc lưu số thẻ thanh toán.

Ứng dụng lưu cục bộ trạng thái mở khóa để cấp quyền sử dụng sau khi Google Play báo giao dịch đã hoàn tất. Giao dịch đang chờ xử lý không được mở khóa. Việc mua hàng gắn với tài khoản Google Play và tuân theo quy trình/điều khoản của Google Play.

## Mục đích sử dụng

Dữ liệu nêu trên chỉ được dùng để:

- Nhập, hiển thị và đọc sách; lưu tiến độ, dấu trang và thiết lập cá nhân.
- Tải và chạy mô hình TTS.
- Duy trì thời gian dùng thử/giới hạn miễn phí và cấp quyền mở khóa sau giao dịch hợp lệ.
- Cung cấp phát TTS nền và các điều khiển media, bao gồm tích hợp Android Auto.

Ứng dụng hiện không tích hợp SDK quảng cáo hoặc dịch vụ phân tích hành vi của nhà phát triển. Google Play, Hugging Face, Android và nhà cung cấp thiết bị có thể xử lý dữ liệu theo dịch vụ hệ thống của họ như mô tả ở trên.

## Chia sẻ và tiết lộ

Nhà phát triển không vận hành máy chủ nhận nội dung sách hoặc tiến độ đọc và không bán dữ liệu cá nhân. Dữ liệu chỉ rời thiết bị trong các trường hợp cần thiết khi người dùng sử dụng dịch vụ bên thứ ba:

- Yêu cầu tải mô hình tới Hugging Face.
- Giao tiếp mua hàng/khôi phục giao dịch qua Google Play Billing.
- Hoạt động của bộ chọn tài liệu hoặc dịch vụ sao lưu hệ thống do người dùng/thiết bị bật.

Nhà phát triển có thể cung cấp thông tin khi pháp luật yêu cầu hợp lệ hoặc để bảo vệ an toàn, quyền và tuân thủ pháp luật; hiện ứng dụng không có máy chủ riêng để thu thập dữ liệu sách hoặc lịch sử đọc.

## Lưu trữ, sao lưu và xóa dữ liệu

Dữ liệu ứng dụng được lưu trong vùng dữ liệu riêng trên thiết bị. Android hoặc nhà sản xuất có thể sao lưu một số dữ liệu ứng dụng nếu người dùng bật tính năng sao lưu và hệ thống cho phép; ứng dụng khai báo hỗ trợ sao lưu Android. Việc sao lưu/khôi phục do dịch vụ hệ thống hoặc tài khoản Google quản lý, không phải máy chủ VNBookReader.

Người dùng có thể xóa từng sách trong thư viện, xóa dữ liệu ứng dụng trong cài đặt Android hoặc gỡ ứng dụng để xóa dữ liệu cục bộ còn lại (bao gồm mô hình đã tải). Dữ liệu đã được dịch vụ sao lưu hệ thống lưu trước đó có thể tiếp tục tồn tại theo thiết lập và thời hạn của dịch vụ đó. Giao dịch Google Play được lưu trong tài khoản Google Play và không bị xóa khi xóa dữ liệu ứng dụng; có thể khôi phục giao dịch khi cài lại ứng dụng bằng tài khoản phù hợp.

## Bảo mật

Ứng dụng lưu dữ liệu sách và thiết lập trong vùng dữ liệu riêng do Android quản lý, đồng thời dùng HTTPS khi tải mô hình. Không phương thức lưu trữ hoặc truyền dữ liệu nào bảo đảm an toàn tuyệt đối. Người dùng nên bảo vệ khóa màn hình, tài khoản Google và quyền truy cập thiết bị.

## Trẻ em

VNBookReader là tiện ích đọc sách, không được thiết kế để thu thập thông tin cá nhân của trẻ em. Nhà phát triển không cố ý thu thập dữ liệu cá nhân của trẻ em qua máy chủ. Phụ huynh/người giám hộ cần giám sát việc trẻ sử dụng Google Play Billing và dịch vụ bên ngoài theo quy định áp dụng.

## Quyền và lựa chọn của người dùng

Người dùng kiểm soát tài liệu nào được chọn nhập và có thể xóa sách/thiết lập cục bộ như mô tả ở mục lưu trữ. Quyền mua và giao dịch có thể được quản lý trong Google Play. Việc tắt Internet sẽ ngăn tải mô hình khi chưa tải đủ và có thể làm tính năng Google Play Billing không khả dụng; các sách và mô hình đã lưu vẫn có thể dùng ngoại tuyến.

## Thay đổi chính sách

Chính sách này có thể được cập nhật khi tính năng, nhà cung cấp hoặc yêu cầu pháp lý thay đổi. Bản hiện hành sẽ được đăng tại URL chính sách quyền riêng tư trên Google Play Store. Ngày có hiệu lực ở đầu tài liệu sẽ được cập nhật khi có thay đổi quan trọng.

## Liên hệ

Nếu có câu hỏi hoặc yêu cầu liên quan đến quyền riêng tư, liên hệ:

- **Nhà phát triển/đơn vị:** [điền tên cá nhân hoặc pháp nhân]
- **Email:** [điền email hỗ trợ quyền riêng tư]
- **Địa chỉ liên hệ (nếu cần theo yêu cầu pháp lý):** [điền địa chỉ phù hợp]
