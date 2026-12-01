# FashionShop – Website bán quần áo

Bài tập lớn môn **Công nghệ phần mềm (CSE1531)**. Website bán quần áo đơn giản, làm theo quy trình Scrum.

- **Công nghệ:** HTML + CSS + JavaScript thuần (không framework, không cần build).
- **Không dùng cơ sở dữ liệu:** dữ liệu được lưu trong **localStorage** của trình duyệt. Lần đầu mở web, dữ liệu mẫu trong `js/data/sample-data.js` được chép vào localStorage; sau đó mọi thay đổi (đăng ký, giỏ hàng, đơn hàng, sửa sản phẩm...) đều ghi vào localStorage và vẫn còn khi tải lại trang.

## 1. Cách chạy

**Cách 1 – Mở trực tiếp:** nhấp đúp vào file `index.html` (Chrome, Edge hoặc Firefox).

**Cách 2 – VS Code + Live Server (khuyên dùng khi lập trình):**
1. Cài tiện ích *Live Server* trong VS Code.
2. Mở thư mục dự án, nhấp chuột phải vào `index.html` → **Open with Live Server**.
3. Sửa code và lưu, trang tự tải lại.

> Lưu ý: dữ liệu localStorage gắn với từng địa chỉ. Mở bằng `file://` và bằng Live Server (`http://127.0.0.1:5500`) là hai kho dữ liệu riêng.

## 2. Tài khoản demo

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Quản trị viên (Admin) | `admin@shop.vn` | `admin123` |
| Khách hàng | `khach@shop.vn` | `123456` |

Có thể tự đăng ký thêm tài khoản khách hàng ở trang **Đăng ký**.

## 3. Khôi phục dữ liệu mẫu

Bấm nút **"Khôi phục dữ liệu mẫu"** ở chân trang. Mọi thay đổi bị xóa và dữ liệu mẫu được nạp lại.
(Cách khác: F12 → Application → Local Storage → xóa các key bắt đầu bằng `shop_`.)

## 4. Chức năng

| Chức năng | Use case | Trang | Ai dùng |
|---|---|---|---|
| Đăng ký tài khoản | UC07 | `register.html` | Khách vãng lai |
| Đăng nhập / đăng xuất, phân quyền | UC01, UC08 | `login.html`, nút Đăng xuất | Khách hàng, Admin |
| Xem danh sách / chi tiết sản phẩm | UC09 | `index.html`, `product.html` | Mọi người |
| Tìm kiếm, lọc theo danh mục, size, sắp xếp giá | UC02 | `index.html` | Mọi người |
| Thêm vào giỏ, cập nhật số lượng, xóa khỏi giỏ | UC03, UC10 | `product.html`, `cart.html` | Khách hàng |
| Đặt hàng, thanh toán khi nhận hàng (COD) | UC04 | `checkout.html` | Khách hàng |
| Xem lịch sử đơn hàng, hủy đơn đang chờ | – | `my-orders.html` | Khách hàng |
| Thêm / sửa / xóa sản phẩm | UC05, UC11 | `admin-products.html` | Admin |
| Cập nhật trạng thái đơn hàng | UC06 | `admin-orders.html` | Admin |

**Quy tắc nghiệp vụ đã cài đặt** (khớp với báo cáo):
- Mật khẩu dài 6–32 ký tự; số điện thoại đúng 10 chữ số, bắt đầu bằng 0; email không trùng.
- Mỗi sản phẩm (theo size) trong giỏ có số lượng 1–10 và không vượt tồn kho.
- Trạng thái đơn chỉ đi một chiều: Chờ xác nhận → Đang giao → Đã giao, hoặc Chờ xác nhận → Đã hủy (hủy thì hoàn lại tồn kho).
- Đặt hàng thì trừ tồn kho. Xóa sản phẩm là xóa mềm (ẩn khỏi cửa hàng, đơn cũ vẫn xem được).
- Tìm kiếm không phân biệt chữ hoa/thường, gõ không dấu vẫn tìm được, tối đa 100 ký tự.
- Khách hàng vào trang quản trị sẽ bị chặn và chuyển về trang chủ.

## 5. Cấu trúc thư mục

```
web/
├── index.html              Trang chủ: danh sách + tìm kiếm, lọc sản phẩm
├── product.html            Chi tiết sản phẩm, thêm vào giỏ
├── login.html              Đăng nhập
├── register.html           Đăng ký
├── cart.html               Giỏ hàng
├── checkout.html           Đặt hàng (COD)
├── my-orders.html          Đơn hàng của tôi
├── admin-products.html     Quản trị: sản phẩm
├── admin-orders.html       Quản trị: đơn hàng
├── css/style.css           Giao diện chung
├── js/                     Các module xử lý nghiệp vụ (không đụng tới giao diện)
│   ├── data/sample-data.js Dữ liệu mẫu (18 sản phẩm, 4 danh mục, 2 tài khoản, 1 đơn hàng)
│   ├── storage.js          Store: load/save localStorage, seedData, resetData
│   ├── validation.js       Validation: kiểm tra mật khẩu, SĐT, email
│   ├── auth.js             Auth: đăng ký, đăng nhập, đăng xuất, phân quyền
│   ├── products.js         Products: sản phẩm, danh mục, tìm kiếm/lọc, tồn kho
│   ├── cart.js             Cart: thêm/sửa/xóa giỏ, tính tổng tiền
│   ├── orders.js           Orders: đặt hàng, lịch sử, trạng thái đơn
│   ├── admin.js            Admin: thêm/sửa/xóa sản phẩm
│   ├── common.js           UI: header, footer, hàm tiện ích dùng chung
│   └── pages/              Script riêng của từng trang (gắn sự kiện, vẽ HTML)
├── tests/                  Unit test (chạy bằng Jest hoặc mở test.html)
└── package.json            Khai báo Jest để chạy "npm test"
```

**Dữ liệu trong localStorage** (mỗi key chứa một chuỗi JSON, tương đương một bảng):

| Key | Nội dung |
|---|---|
| `shop_users` | Người dùng: id, fullName, email, password, phone, address, role (`customer`/`admin`), createdAt |
| `shop_categories` | Danh mục: id, name |
| `shop_products` | Sản phẩm: id, categoryId, name, description, price, sizes (mảng), stock, imageUrl, isActive |
| `shop_carts` | Giỏ hàng: id, userId, items [productId, name, size, quantity, unitPrice] |
| `shop_orders` | Đơn hàng: id, userId, orderDate, receiverName, phone, shippingAddress, note, paymentMethod, status, totalAmount, items [productId, productName, size, quantity, unitPrice] |
| `shop_currentUser` | Người đang đăng nhập: id, fullName, role |

**Cách tổ chức code:** mỗi module trong `js/` chia làm 2 phần:
- *Phần 1 – hàm thuần*: chỉ nhận dữ liệu vào và trả kết quả ra (vd `Cart.addItem`, `Orders.canChangeStatus`). Phần này được viết unit test.
- *Phần 2 – đọc/ghi dữ liệu*: gọi `Store` để lưu vào localStorage.

Script trong `js/pages/` chỉ lo giao diện: đọc ô nhập → gọi module → hiện kết quả. Nhờ tách như vậy, sau này muốn đổi sang server + CSDL thật chỉ cần sửa `storage.js` (mọi module chỉ đọc/ghi qua `Store.load()` và `Store.save()`).

Các file được nạp bằng thẻ `<script>` thường (không dùng ES module) để mở trực tiếp bằng `file://` vẫn chạy.

## 6. Chạy unit test

**Cách 1 – Không cần cài gì:** mở `tests/test.html` bằng trình duyệt, kết quả hiện ngay trên trang.

**Cách 2 – Jest (cần Node.js 18+):**
```bash
npm install
npm test
```
Hiện có **50 test** trong 5 file, bao gồm UT01–UT06 của báo cáo:

| Mã | Nội dung | File |
|---|---|---|
| UT01 | Kiểm tra mật khẩu 6–32 ký tự | `tests/validation.test.js` |
| UT02 | Kiểm tra số điện thoại | `tests/validation.test.js` |
| UT03 | `Products.isInStock()` | `tests/products.test.js` |
| UT04 | `Cart.addItem()` với số lượng 0 / 1 / 10 / 11, cộng dồn | `tests/cart.test.js` |
| UT05 | `Cart.getTotal()` / `Orders.calculateTotal()` | `tests/cart.test.js`, `tests/orders.test.js` |
| UT06 | Chuyển trạng thái đơn hàng | `tests/orders.test.js` |

Ngoài ra còn test cho tìm kiếm/lọc, kiểm tra form đăng ký, đăng nhập, đặt hàng và thêm sản phẩm.

## 7. Gợi ý phân công (5 thành viên)

| Thành viên | Phụ trách | File chính |
|---|---|---|
| TV1 | Lưu trữ, dữ liệu mẫu, giao diện chung, README | `storage.js`, `data/sample-data.js`, `common.js`, `style.css` |
| TV2 | Đăng ký, đăng nhập, phân quyền | `auth.js`, `validation.js`, `pages/login.js`, `pages/register.js` |
| TV3 | Sản phẩm, tìm kiếm, lọc | `products.js`, `pages/home.js`, `pages/product-detail.js` |
| TV4 | Giỏ hàng, đặt hàng, lịch sử đơn | `cart.js`, `orders.js`, `pages/cart-page.js`, `pages/checkout.js`, `pages/my-orders.js` |
| TV5 | Quản trị sản phẩm và đơn hàng | `admin.js`, `pages/admin-products.js`, `pages/admin-orders.js` |

Mỗi người viết unit test cho module của mình trong `tests/`. Nhóm 6 người thì tách TV4 thành giỏ hàng và đặt hàng.

## 8. Hạn chế

- Dữ liệu chỉ nằm trên trình duyệt của từng máy, không chia sẻ giữa các máy.
- Mật khẩu lưu dạng chữ thường và việc phân quyền kiểm tra ở phía trình duyệt, chỉ phù hợp cho mục đích học tập. Web thật cần server, CSDL và mã hóa mật khẩu.
- Chưa có thanh toán trực tuyến, chỉ hỗ trợ COD.
