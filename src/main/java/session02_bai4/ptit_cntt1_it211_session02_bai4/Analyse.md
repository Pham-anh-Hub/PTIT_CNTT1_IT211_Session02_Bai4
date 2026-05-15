# Báo cáo phân tích lựa chọn: SOAP cho Legacy, REST cho Microservices

## 1) Kết luận đề xuất

### Hệ thống Legacy Core Banking
**Khuyến nghị: dùng SOAP**

Lý do chính:
- Phù hợp với môi trường doanh nghiệp truyền thống
- Mạnh về tiêu chuẩn bảo mật và hợp đồng dịch vụ rõ ràng
- Hỗ trợ tốt các yêu cầu giao dịch tài chính nghiêm ngặt
- Dễ tích hợp với các hệ thống cũ, ESB, ERP, hoặc các nền tảng enterprise

### Hệ thống Microservices mới
**Khuyến nghị: dùng REST**

Lý do chính:
- Nhẹ, nhanh, dễ mở rộng
- Phù hợp cho ứng dụng web/mobile
- Phát triển và triển khai nhanh
- Dễ tích hợp với frontend hiện đại và các dịch vụ bên ngoài

---

## 2) Phân tích chi tiết

## A. SOAP phù hợp hơn cho Legacy Core Banking

### 1. Hiệu suất
SOAP thường nặng hơn REST vì:
- Dữ liệu chủ yếu ở dạng XML
- Message có cấu trúc lớn hơn
- Cơ chế xử lý phức tạp hơn

Tuy nhiên, trong core banking, **độ tin cậy và tính chuẩn hóa** thường quan trọng hơn tốc độ thuần túy.  
Với các giao dịch tài chính quan trọng, việc chấp nhận độ “nặng” của SOAP là hợp lý nếu đổi lại có tính ổn định và kiểm soát cao.

### 2. Bảo mật
SOAP có lợi thế lớn trong môi trường tài chính nhờ:
- **WS-Security**
- Hỗ trợ ký số, mã hóa ở cấp message
- Có thể bảo mật chi tiết hơn ở từng thông điệp

Điều này rất phù hợp với các yêu cầu tuân thủ nghiêm ngặt trong ngân hàng, nơi dữ liệu phải được bảo vệ chặt chẽ trong suốt vòng đời truyền nhận.

### 3. Độ phức tạp
SOAP phức tạp hơn REST:
- Phải làm việc với WSDL
- Cấu hình nhiều hơn
- Message format chặt chẽ hơn

Nhưng với hệ thống legacy, sự phức tạp này lại là một **đổi lại có ích** vì:
- Hợp đồng dịch vụ rõ ràng
- Kiểm soát tốt giao tiếp giữa các hệ thống
- Dễ chuẩn hóa tích hợp doanh nghiệp lâu dài

### 4. Khả năng phát triển
SOAP không linh hoạt bằng REST trong việc thay đổi nhanh tính năng mới.  
Tuy nhiên, core banking thường ưu tiên:
- ổn định
- an toàn
- ít thay đổi đột ngột

Nên SOAP vẫn là lựa chọn hợp lý hơn cho phần lõi của hệ thống.

### 5. Khả năng tích hợp
SOAP rất mạnh trong tích hợp enterprise:
- Hệ thống cũ
- Phần mềm ngân hàng truyền thống
- Các dịch vụ nghiệp vụ nội bộ
- Môi trường cần hợp đồng rõ ràng và chuẩn hóa cao

Vì vậy, với legacy banking, SOAP thường là lựa chọn an toàn và đúng bản chất hơn.

---

## B. REST phù hợp hơn cho Microservices mới

### 1. Hiệu suất
REST nhẹ hơn SOAP:
- Thường dùng JSON
- Payload nhỏ hơn XML
- Phù hợp cho nhiều request từ web/mobile

Điều này rất quan trọng với hệ thống hướng người dùng cuối, nơi:
- tốc độ phản hồi tốt
- tiết kiệm băng thông
- khả năng chịu tải cao

### 2. Bảo mật
REST thường dùng:
- HTTPS
- Token-based authentication như JWT, OAuth2

Dù REST không có WS-Security như SOAP, nhưng với microservices hiện đại, mô hình bảo mật bằng token + TLS là đủ mạnh và phổ biến.

### 3. Độ phức tạp
REST đơn giản hơn rất nhiều:
- Dễ thiết kế endpoint
- Dễ debug
- Dễ triển khai
- Dễ học cho team mới

Điều này giúp đội phát triển:
- làm nhanh hơn
- giảm chi phí bảo trì
- giảm độ phức tạp khi tách nhỏ dịch vụ

### 4. Khả năng phát triển
REST rất phù hợp với yêu cầu thay đổi nhanh:
- API có thể mở rộng linh hoạt
- Dễ versioning
- Dễ tích hợp CI/CD
- Dễ phối hợp giữa nhiều team

Đây là điểm mạnh lớn nhất của REST trong microservices.

### 5. Khả năng tích hợp
REST tích hợp tốt với:
- web app
- mobile app
- SPA frontend
- hệ thống bên thứ ba

Đặc biệt, JSON rất thân thiện với JavaScript và các nền tảng hiện đại, nên REST là lựa chọn tự nhiên cho các dịch vụ mới.

---

## 3) Bảng so sánh ngắn gọn

| Tiêu chí | SOAP | REST |
|---|---|---|
| Định dạng dữ liệu | XML | JSON chủ yếu, có thể XML |
| Hiệu suất | Nặng hơn | Nhẹ hơn |
| Bảo mật | WS-Security rất mạnh | HTTPS + JWT/OAuth2 |
| Độ phức tạp | Cao | Thấp |
| Tốc độ phát triển | Chậm hơn | Nhanh hơn |
| Phù hợp với | Legacy, enterprise, banking core | Microservices, web/mobile |

---

## 4) Khuyến nghị kiến trúc cho công ty tài chính

### Đối với Legacy Core Banking
Nên tiếp tục dùng **SOAP** cho các nghiệp vụ cốt lõi như:
- chuyển tiền
- xác nhận giao dịch
- đối soát
- xử lý tài khoản tài chính quan trọng

Vì các nghiệp vụ này cần:
- kiểm soát chặt
- tính nhất quán cao
- hợp đồng dịch vụ rõ ràng
- tiêu chuẩn bảo mật mạnh

### Đối với Microservices mới
Nên dùng **REST** cho:
- ứng dụng mobile
- web portal
- tra cứu thông tin
- quản lý khách hàng
- các dịch vụ mở rộng theo nhu cầu thị trường

Vì các dịch vụ này cần:
- phát triển nhanh
- mở rộng dễ
- hiệu suất tốt
- tích hợp thuận tiện

### Mô hình kết hợp đề xuất
Công ty nên dùng mô hình lai:
- **SOAP** ở lõi ngân hàng
- **REST** ở lớp dịch vụ hiện đại
- Có thể dùng một lớp tích hợp hoặc gateway để kết nối hai thế giới này

Đây là hướng đi thực tế nhất trong quá trình chuyển đổi số.

---

## 5) Glossary — Thuật ngữ cốt lõi

### SOAP
- **SOAP (Simple Object Access Protocol)**: Giao thức web service dựa trên XML, có cấu trúc chặt chẽ, thường dùng trong môi trường enterprise.
- **WSDL (Web Services Description Language)**: Tài liệu mô tả service, endpoint, method, input/output.
- **WS-Security**: Bộ tiêu chuẩn bảo mật cho SOAP, hỗ trợ ký số và mã hóa message.
- **XML (eXtensible Markup Language)**: Định dạng dữ liệu dạng cây, nhiều tag, chặt chẽ nhưng nặng.

### REST
- **REST (Representational State Transfer)**: Phong cách kiến trúc dùng HTTP để thao tác tài nguyên.
- **Resource**: Đối tượng dữ liệu được truy cập qua URL, ví dụ `/api/customers/1`.
- **HTTP Methods**: GET, POST, PUT, DELETE dùng để thao tác tài nguyên.
- **Stateless**: Mỗi request độc lập, server không cần giữ trạng thái phiên làm việc.
- **JSON (JavaScript Object Notation)**: Định dạng dữ liệu gọn, dễ đọc, phổ biến trong API hiện đại.
- **Content Negotiation**: Cơ chế client yêu cầu định dạng response như JSON hoặc XML thông qua header `Accept`.

---

## 6) Kết luận

- **SOAP** là lựa chọn phù hợp cho **Legacy Core Banking** vì độ chặt chẽ, bảo mật và khả năng đáp ứng các yêu cầu enterprise.
- **REST** là lựa chọn phù hợp cho **Microservices mới** vì tính nhẹ, dễ mở rộng, dễ phát triển và thân thiện với web/mobile.

Nếu phải chốt một định hướng kiến trúc:
**giữ SOAP cho lõi tài chính, dùng REST cho hệ sinh thái số mới**.