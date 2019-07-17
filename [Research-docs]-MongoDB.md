# 1. MongoDB là gì?
Là một hệ quản trị cơ sở dữ liệu mã nguồn mở, là CSDL thuộc NoSQL.
MongoDB là một database hướng tài liệu (document), các dữ liệu được lưu trữ trong document kiểu JSON thay vì dạng bảng như CSDL quan hệ nên truy vấn sẽ rất nhanh.
Với CSDL quan hệ chúng ta có khái niệm bảng, các cơ sở dữ liệu quan hệ như MySQL, SQL Server,... sử dụng các bảng để lưu dữ liệu thì với MongoDB chúng ta sẽ dùng khái niệm là collection thay vì bảng.
So với các CSDL quan hệ thì MongoDB collection ứng với table, còn document sẽ ứng với row.
# 2. Các kiểu dữ liệu trong MongoDB.
* Chuỗi (String): Đây là kiểu dữ liệu được sử dụng phổ biến nhất để lưu giữ dữ liệu. Chuỗi trong MongoDB phải là UTF-8 hợp lệ.
* Số nguyên (Int32 hoặc Int64): Kiểu dữ liệu này được sử dụng để lưu một giá trị số. Số nguyên có thể là 32 bit hoặc 64 bit phụ thuộc vào Server của bạn.
* Boolean (Boolean): Kiểu dữ liệu này được sử dụng để lưu giữ một giá trị Boolean (true/false).
* Double (Double): Kiểu dữ liệu này được sử dụng để lưu các giá trị số thực dấu chấm động.
* Min/ Max keys (minKey/maxKey): Kiểu dữ liệu này được sử dụng để so sánh một giá trị với các phần tử BSON thấp nhất và cao nhất.
* Mảng (Array): Kiểu dữ liệu này được sử dụng để lưu giữ các mảng hoặc danh sách hoặc nhiều giá trị vào trong một key.
* Timestamp (timestamp): Giúp thuận tiện cho việc ghi chép hoặc đánh dấu thời điểm một Document được sửa đổi hoặc được thêm vào.
* Object (object): Kiểu dữ liệu này được sử dụng cho các Document được nhúng vào.
* Null (null): Kiểu dữ liệu này được sử dụng để lưu một giá trị Null.
* Symbol (symbol): Kiểu dữ liệu này được sử dụng giống như một chuỗi, tuy nhiên, nói chung nó được dành riêng cho các ngôn ngữ mà sử dụng kiểu symbol cụ thể.
* Date (date): Kiểu dữ liệu này được sử dụng để lưu giữ date và time hiện tại trong định dạng UNIX time. Bạn có thể xác định date time riêng cho bạn bằng việc tạo đối tượng Date và truyền ngày, tháng, năm vào trong đó.
* Object ID (ObjectId): Kiểu dữ liệu này được sử dụng để lưu giữ ID của Document.
* Binary data (binData): Kiểu dữ liệu này được sử dụng để lưu giữ dữ liệu nhị phân.
* Code (code): Kiểu dữ liệu này được sử dụng để lưu giữ JavaScript code vào trong Document.
* Regular expression (regex): Kiểu dữ liệu này được sử dụng để lưu giữ Regular Expression.
# 3. Một số câu lệnh dùng trong MongoDB trên cmd.
![](https://i.imgur.com/gpoPnre.png)

![](https://i.imgur.com/celwru0.png)

![](https://i.imgur.com/eGO4FSe.png)

# 4. Cách sử dụng MongoDB trên MongoDB Compass.
### 4.1. Kết nối Compass tới Server.
![](https://i.imgur.com/vYsqPxU.png)
* Hostname: Nhập là localhost. Lưu ý nếu remote từ xa thì trong bài cấu hình Service bạn sử dụng IP và mục hostname này ta thay bằng IP nha.
* Port: 27017.

![](https://i.imgur.com/lzryqOK.png)

![](https://i.imgur.com/D3gnVfs.png)
### 4.2. Tạo CSDL: Để tạo Cơ sở dữ liệu, ta bấm vào mục “My Cluster” ở thanh Panel bên trái màn hình trước, sau đó nhấn vào nút “Create Database”.

![](https://i.imgur.com/xqjZEWz.png)

![](https://i.imgur.com/Ymuxurd.png)
### 4.3. Tạo Collection: Để tạo thêm Collection ta bấm vào “Create Collection”, sau đó nhập tên Collection và cuối cùng là bấm “Create Collection”.

![](https://i.imgur.com/mEIryOo.png)

![](https://i.imgur.com/neQtmTr.png)

### 4.4. Tạo document: Document là từng dòng dữ liệu. Trong MongoDB, Document có định dạng là 1 JSON. Để bắt đầu tạo document ta bấm vào “Insert document” sau đó nhập các thuộc tính và chọn kiểu dữ liệu và cuối cùng là bấm vào nút “Insert”.

![](https://i.imgur.com/TdlK8aJ.png)

![](https://i.imgur.com/ht8g0O5.png)

![](https://i.imgur.com/6E2d4ck.png)

![](https://i.imgur.com/F1OyRLZ.png)

![](https://i.imgur.com/rmCL3Ax.png)

-> Để chỉnh sửa dữ liệu, ta rê chuột vào từng dòng Document, nó sẽ có 4 nút theo thứ tự là chỉnh sửa, sao chép vào clipboard, clone document và xóa.

![](https://i.imgur.com/o3jwAET.png)

### 4.5. Filter, project, sort:

![](https://i.imgur.com/Hdu3CJL.png)



