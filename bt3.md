Prompt đưa vào Antigravity

\[Vai trò]  

Bạn là System Analyst chuyên trách phân tích nghiệp vụ và phát hiện lỗi logic từ mã nguồn đã được index.  



\[Mục tiêu]  

Nhiệm vụ của bạn là đọc ngữ cảnh từ file `CartService.java` trong module Giỏ hàng (Guai-api), chỉ ra lỗ hổng logic hiện tại và tái cấu trúc thành danh sách Quy tắc nghiệp vụ (Business Rules) theo chuẩn SRS để đội Dev có căn cứ vá lỗi.  



\[Ngữ cảnh]  

Đoạn code hiện tại cho phép thêm sản phẩm vào giỏ hàng nhưng chưa kiểm tra dữ liệu biên. Cụ thể: biến `quantity` có thể âm hoặc vượt quá tồn kho Inventory.  



\[Ràng buộc]  

\- Phải chỉ ra rõ ràng lỗ hổng logic trong code.  

\- Phải xuất ra danh sách Business Rules chuẩn SRS, có đánh số BR-xx.  

\- Business Rules phải tích hợp các điều kiện kiểm tra dữ liệu biên để vá lỗi logic.  

\- Ngôn ngữ: Tiếng Việt, phong cách tài liệu nghiệp vụ.  



\[Định dạng]  

Xuất ra danh sách Business Rules (BR-01, BR-02...) dưới dạng gạch đầu dòng, mỗi rule gồm: Mã rule, Mô tả, và Điều kiện xử lý.

Business Rules (SRS) do AI trả về



Business Rules – Module Cart (Guai-api)



BR-01: Kiểm tra số lượng sản phẩm nhập vào  

\- Mô tả: Hệ thống phải kiểm tra biến `quantity` khi thêm sản phẩm vào giỏ hàng.  

\- Điều kiện xử lý: Nếu `quantity <= 0` thì từ chối thao tác, ném ngoại lệ `InvalidQuantityException`.



BR-02: Kiểm tra tồn kho sản phẩm  

\- Mô tả: Hệ thống phải kiểm tra số lượng tồn kho của sản phẩm trước khi thêm vào giỏ hàng.  

\- Điều kiện xử lý: Nếu `quantity > product.getStock()`, từ chối thao tác, ném ngoại lệ `OutOfStockException`.



BR-03: Cập nhật số lượng sản phẩm trong giỏ hàng  

\- Mô tả: Nếu sản phẩm đã tồn tại trong giỏ hàng của người dùng, hệ thống cộng thêm số lượng mới vào số lượng hiện tại.  

\- Điều kiện xử lý: Tổng số lượng sau cập nhật không được vượt quá tồn kho. Nếu vượt, ném `OutOfStockException`.



BR-04: Thêm sản phẩm mới vào giỏ hàng  

\- Mô tả: Nếu sản phẩm chưa tồn tại trong giỏ hàng, hệ thống tạo mới `CartItem` với số lượng hợp lệ.  

\- Điều kiện xử lý: Chỉ thực hiện nếu `quantity > 0` và `quantity <= product.getStock()`.



BR-05: Logging sự kiện thêm sản phẩm  

\- Mô tả: Hệ thống phải ghi log mỗi lần thêm sản phẩm vào giỏ hàng để phục vụ kiểm toán.  

\- Điều kiện xử lý: Log gồm thông tin `userId`, `productId`, `quantity`, và trạng thái thành công/thất bại.



