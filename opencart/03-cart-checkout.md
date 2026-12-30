# BA Spec — Domain 03: Cart & Checkout (OpenCart 5.0.0.0 Alpha)

> Phạm vi: giỏ hàng (CRUD), coupon/voucher/reward, địa chỉ giao dịch & giao hàng, phương thức vận chuyển/thanh toán, bước xác nhận, kích hoạt tạo đơn, đăng ký tài khoản trong checkout, upload file, bootstrap currency/tax/session.
>
> Base path: `opencart/upload`
> Ngôn ngữ đích: bất kỳ (spec này đủ để rebuild, không cần đọc PHP).

---

## 0. Tóm tắt kiến trúc domain

Domain này có **hai tầng song song** trong bản Alpha, cần phân biệt rõ khi rebuild:

| Tầng | Vị trí | Vai trò | Trạng thái |
|---|---|---|---|
| **Server-rendered (PHP)** | `catalog/controller/checkout/*.php`, `catalog/model/checkout/*.php`, `system/library/cart/*.php` | Nguồn sự thật về nghiệp vụ, JSON contract, DB | **Hoàn chỉnh, dùng làm chuẩn** |
| **Client web-component (JS)** | `catalog/view/javascript/checkout/*.js`, `catalog/view/template/checkout/*.html` | UI thế hệ mới, gọi `action.php?route=...` | **Chưa hoàn chỉnh (alpha), lệch contract** |

Khuyến nghị rebuild: **bám theo tầng PHP** cho toàn bộ business rules + JSON shape; tham khảo tầng JS cho UX/luồng màn hình. Các điểm lệch được liệt kê ở §21.

### 0.1. Actors

| Actor | Mô tả | Xác thực |
|---|---|---|
| `guest` | Khách chưa đăng nhập. Định danh bằng `session_id` (cookie `OCSESSID`) | Không |
| `customer` | Khách đã đăng nhập (`customer_id > 0`) | Session `customer_id` |
| `checkout_register` | Guest tạo tài khoản ngay trong checkout | Không (tự login sau khi tạo) |
| `payment_extension` | Controller thanh toán (`extension/<ext>/payment/<code>`) | Không (được gọi nội bộ) |
| `total_extension` | Model tổng tiền (`extension/<ext>/total/<code>`) | Không |
| `shipping_extension` | Model vận chuyển (`extension/<ext>/shipping/<code>`) | Không |

### 0.2. Session keys toàn cục (nguồn sự thật của state machine)

| Key | Kiểu | Ghi bởi | Đọc bởi |
|---|---|---|---|
| `currency` | `string(3)` | `startup/currency` | mọi nơi |
| `customer` | `array{customer_id,customer_group_id,firstname,lastname,email,telephone}` | `checkout/register.save`, `account/login.login` | `startup/customer`, `confirm`, `shipping_method`, `payment_method` |
| `customer_id` | `int` | `Customer::login()` | `Customer::isLogged()` |
| `customer_token` | `string(26)` | `register.save`, `login.login` | URL account/* |
| `payment_address` | `array` (address record đã enrich) | `register.save`, `payment_address.save`, `payment_address.address` | `startup/tax`, `shipping_method.quote`, `payment_method`, `confirm` |
| `shipping_address` | `array` (address record đã enrich) | `register.save`, `shipping_address.save`, `shipping_address.address` | `startup/tax`, `shipping_method.quote`, `confirm` |
| `shipping_methods` | `array<code, quote>` | `shipping_method.quote` | `shipping_method.save` |
| `shipping_method` | `array` (1 quote) | `shipping_method.save` | `total/shipping`, `total/coupon`, `confirm` |
| `payment_methods` | `array<code, method>` | `payment_method.getMethods` | `payment_method.save` |
| `payment_method` | `array` (1 method) | `payment_method.save` | `confirm`, payment extension |
| `order_id` | `int` | `confirm.index` | `confirm`, `payment_method.comment`, payment extension |
| `comment` | `string` | `payment_method.comment` | `confirm` |
| `agree` | `mixed` (truthy) | `payment_method.agree` | `confirm` |
| `coupon` | `string` (code) | `extension/opencart/checkout/coupon.save` | `total/coupon` |
| `reward` | `int` (points) | `extension/opencart/checkout/reward.save` | `total/reward` |
| `upload_token` | `string(32)` | `checkout/register.index` | `tool/upload` |
| `login_token` | `string(26)` | `account/login.token` | `account/login.login` |

**Quy tắc vô hiệu hoá state (invalidation):** mọi thao tác làm thay đổi giỏ hàng / địa chỉ / phương thức đều `unset` các key phụ thuộc:

| Thao tác | unset |
|---|---|
| `checkout/cart.add` (thành công) | `order_id`, `shipping_method`, `shipping_methods`, `payment_method`, `payment_methods` |
| `checkout/cart.edit` | như trên + `reward` |
| `checkout/cart.remove` | như trên + `reward` |
| `common/cart.remove` | như trên + `reward` |
| `payment_address.save` / `.address` | `order_id`, `shipping_method(s)`, `payment_method(s)` |
| `shipping_address.save` / `.address` | `order_id`, `shipping_method(s)`, `payment_method(s)` |
| `shipping_method.save` | `payment_method`, `payment_methods` |
| `register.save` (thành công) | `order_id`, `shipping_method(s)`, `payment_method(s)` |
| `coupon.save` | `payment_method`, `payment_methods` |
| `coupon.remove` | `coupon`, `shipping_method(s)`, `payment_method(s)` |
| `checkout/success` (có `order_id`) | `order_id`, `payment_method(s)`, `shipping_method(s)`, `comment`, `agree`, `coupon`, `reward` (+ `cart->clear()`) |
| `account/login.login` | `order_id`, `shipping_method(s)`, `payment_method(s)`, `coupon`, `reward` |
| `account/logout` | `coupon`, `reward` (+ cart reset theo session) |
| `confirm.index` khi `!hasShipping()` | `order_id`, `shipping_address`, `shipping_method`, `shipping_methods` |

---

## 1. Route / Endpoint Inventory

Quy ước chung:
- Router param: `route=<controller>.<method>` (mặc định method = `index`).
- Mọi response JSON đều set header `Content-Type: application/json`.
- URL nội bộ luôn kèm `language=<config_language>`.
- `$this->url->link(route, args, true)` → URL tuyệt đối (dùng cho `redirect`).

### 1.1. `checkout/cart`

#### `GET checkout/cart` — `index()`
- **Auth:** không. **Output:** JSON.
- **Mục đích:** render dữ liệu giỏ hàng (dùng cho AJAX refresh mini-cart / trang cart).
- **Side effect:** không (chỉ đọc). Có thể xoá row cart nếu sản phẩm không còn hợp lệ (xem §2.4).

```json
{
  "products": [
    {
      "thumb": "http://.../image/cache/...jpg",
      "subscription": "£10.00 every 1 month(s) until canceled",
      "price": 12.5,
      "total": 25.0,
      "href": "index.php?route=product/product&language=en-gb&product_id=42",
      "cart_id": 17,
      "option": [
        { "product_option_id": 11, "product_option_value_id": 33,
          "value": "Red", "option_value_id": 5, "name": "Color",
          "type": "radio", "quantity": 10, "subtract": 1,
          "price": 2.0, "points": 0, "weight": 0.0, "option_id": 3 }
      ],
      "subscription": { "remaining": 12, "subscription_plan_id": 2, "price": 9.0, "trial_price": 0.0, "...": "..." },
      "download": [ { "download_id": 1, "name": "Manual.pdf", "filename": "manual.pdf", "mask": "manual-*.pdf" } ],
      "quantity": 2,
      "minimum_status": true,
      "stock": 50,
      "stock_status": true,
      "price": 12.5,
      "total": 25.0,
      "reward": 20,
      "points": 200,
      "weight": 1.5,
      "product_id": 42,
      "master_id": 0,
      "name": "T-Shirt",
      "model": "TS-001",
      "image": "catalog/demo/tshirt.jpg",
      "shipping": 1,
      "minimum": 1,
      "tax_class_id": 9,
      "subtract": 1,
      "status": 1,
      "date_available": "2024-01-01",
      "date_added": "2024-05-01 10:00:00",
      "date_modified": "2024-05-01 10:00:00",
      "...": "toàn bộ cột bảng product + product_description"
    }
  ],
  "totals": [
    { "extension": "opencart", "code": "sub_total", "title": "Sub-Total", "value": 25.0, "sort_order": 1 },
    { "extension": "opencart", "code": "shipping",  "title": "Flat Rate", "value": 5.0,  "sort_order": 3 },
    { "extension": "opencart", "code": "tax",       "title": "VAT (20%)", "value": 5.0, "sort_order": 5 },
    { "extension": "opencart", "code": "total",     "title": "Total",     "value": 35.0, "sort_order": 9 }
  ],
  "list":     "index.php?route=common/cart.info&language=en-gb",
  "remove":   "index.php?route=common/cart.remove&language=en-gb",
  "cart":     "index.php?route=checkout/cart&language=en-gb",
  "checkout": "index.php?route=checkout/checkout&language=en-gb",
  "currency": "GBP"
}
```

Quy tắc dữ liệu:
- `price` / `total` bị **ghi đè thành chuỗi rỗng `""`** nếu `!customer->isLogged() && config_customer_price` (giá bị ẩn với guest).
- `totals` = `[]` (rỗng) khi giá bị ẩn.
- `option[].value` bị cắt còn 20 ký tự + `".."` nếu dài hơn 20 (`oc_strlen`/`oc_substr`, multibyte-aware). Với option `type == 'file'`, `value` là `upload.name` (tên file gốc) tra theo `upload.code`; nếu không tìm thấy → `""`.
- `subscription` (string hiển thị) dùng language key `text_subscription_duration` hoặc `text_subscription_cancel` (xem §1.1.1).
- **Không** có key `error` / `success` / `error_stock` / `error_minimum` trong response này (dù template cần — xem §21).

##### 1.1.1. Format chuỗi subscription (language en-gb)
| Key | Format | Điều kiện |
|---|---|---|
| `text_subscription_duration` | `%s every %d %s(s) for %d payment(s)` | `subscription.duration > 0` |
| `text_subscription_cancel` | `%s every %d %s(s) until canceled` | `subscription.duration == 0` |
| `text_subscription_trial` | `%s every %d %s(s) for %d payment(s) then ` | chỉ dùng trong `confirm` khi `trial_status` |

Tham số truyền vào `sprintf` (theo đúng thứ tự code):
`text_subscription_duration(currency_code, price, cycle, frequency, duration)`
`text_subscription_cancel(currency_code, price, cycle, frequency)`

`frequency` là 1 trong: `day`, `week`, `semi_month`, `month`, `year` → dịch bằng language key `text_<frequency>`.

> **Bug alpha:** code dùng `$price_status ?? $product['subscription']['price']`. Vì `$price_status` luôn được gán trước đó, giá subscription **luôn hiển thị** kể cả khi giá bị ẩn. Rebuild nên dùng `$price_status ? $product['subscription']['price'] : ''`.

#### `POST checkout/cart.add` — `add()`
- **Auth:** không.
- **Input (POST, `application/x-www-form-urlencoded`):**

| Field | Kiểu | Mặc định | Ghi chú |
|---|---|---|---|
| `product_id` | int | `0` | Bắt buộc |
| `quantity` | int | `1` | |
| `option` | array `product_option_id => value` | `[]` | `array_filter()` → **bỏ mọi giá trị falsy** (`0`, `""`, `"0"`, `null`, `[]`) |
| `subscription_plan_id` | int | `0` | |

- **Output thành công:**
```json
{
  "success": "Success: You have added <a href=\"...product_id=42\">T-Shirt</a> to your <a href=\"...checkout/cart\">shopping cart</a>!",
  "products": [ /* như §1.1 products */ ],
  "totals": 25.0
}
```
> **Bug alpha:** `$json['totals'] = $this->cart->getTotal();` trả về **float**, không phải mảng totals. Rebuild phải trả về mảng `totals` giống `checkout/cart.index`.

- **Output lỗi:**
```json
{
  "error": {
    "option_11": "Color required!",
    "option_12": "Size is not a valid input!",
    "subscription": "Subscription Plan is not valid!",
    "warning": "Warning: Product could not be found!"
  },
  "redirect": "http://host/index.php?route=product/product&language=en-gb&product_id=42"
}
```
- **Side effect:** `cart->add(...)`; unset `order_id`, `shipping_method(s)`, `payment_method(s)`.

#### `POST checkout/cart.edit` — `edit()`
- **Input:** `key` (int, = `cart_id`), `quantity` (int, default 1).
- **Output:** `{"success":"Success: You have modified your shopping cart!"}` hoặc `{"redirect":"<absolute checkout/cart>"}` nếu giỏ trống sau khi sửa.
- **Side effect:** `cart->update(key, quantity)`; unset `order_id`, `shipping_method(s)`, `payment_method(s)`, `reward`.

#### `GET checkout/cart.remove` — `remove()`
- **Input:** `key` trong **query string** (`$this->request->get['key']`), int, default 0.
- **Output:** `{"success":"Success: You have removed an item from your shopping cart!"}` hoặc `{"redirect":"<absolute checkout/cart>"}`.
- **Side effect:** `cart->remove(key)`; unset như `edit`.
- **Không validate** key tồn tại/ thuộc sở hữu — `cart->remove()` tự lọc bằng `WHERE cart_id AND store_id AND customer_id AND session_id` nên xoá key lạ là no-op.

### 1.2. `GET checkout/checkout` — `index()`
- **Auth:** không (guest được phép nếu config cho phép). **Output:** HTML.
- **Gate đầu vào:** nếu `!cart->hasProducts() || (!cart->hasStock() && !config_stock_checkout) || !cart->hasMinimum()` → **redirect** `checkout/cart` (absolute).
- **Data truyền view `checkout/checkout`:**

| Key | Kiểu | Điều kiện |
|---|---|---|
| `breadcrumbs[]` | `{text, href}` | Home → Cart → Checkout |
| `register` | HTML string | `!customer->isLogged()` |
| `payment_address` | HTML string | `customer->isLogged() && config_checkout_payment_address` |
| `shipping_address` | HTML string | `customer->isLogged() && cart->hasShipping()` |
| `shipping_method` | HTML string | `cart->hasShipping()` |
| `payment_method` | HTML string | luôn |
| `confirm` | HTML string | luôn |
| `column_left/right/content_top/content_bottom/header/footer` | HTML | luôn |
| `heading_title` | string | `checkout/checkout` = "Checkout" |

- **Script được nhúng:** `catalog/view/javascript/checkout.js`.

### 1.3. `checkout/confirm`

#### `index()` → `string` (HTML fragment, gọi qua `$this->load->controller('checkout/confirm')`)
Đây là **nơi duy nhất tạo đơn hàng**. Chi tiết §10.

#### `GET checkout/confirm.confirm` — `confirm()`
`$this->response->setOutput($this->index())` — render lại fragment (dùng để refresh sau khi đổi phương thức).

### 1.4. `GET checkout/success`
- **Auth:** không. **Output:** HTML view `common/success`.
- **Side effect quan trọng:** nếu `isset(session.order_id)`:
  - `cart->clear()`
  - unset `order_id`, `payment_method(s)`, `shipping_method(s)`, `comment`, `agree`, `coupon`, `reward`
- **Data:** `text_message` (khác nhau cho logged vs guest — xem language `checkout/success`), `continue` = `common/home`, breadcrumbs Home → Basket → Checkout → Success.

### 1.5. `GET checkout/failure`
- **Auth:** không. **Output:** HTML view `common/success` (dùng lại template success!).
- **Không** clear cart, không unset session. Breadcrumbs Home → Basket → Checkout → Failure.
- `text_message` = language `checkout/failure.text_message` (giải thích lý do thất bại).

### 1.6. `checkout/register`

#### `index()` → `string` (HTML fragment)
- **Side effect:** `session.upload_token = oc_token(32)` — **reset mỗi lần render**.
- **Data:**

| Key | Giá trị |
|---|---|
| `text_login` | `sprintf(text_login, url(account/login &redirect=<absolute checkout/checkout>))` |
| `entry_newsletter` | `sprintf(entry_newsletter, config_name)` |
| `error_upload_size` | `sprintf(error_upload_size, config_file_max_size)` |
| `config_checkout_payment_address` | bool |
| `config_checkout_guest` | `config_checkout_guest && !config_customer_price && !cart->hasDownload() && !cart->hasSubscription()` |
| `config_file_max_size` | `config_file_max_size * 1024 * 1024` (bytes) |
| `config_telephone_status`, `config_telephone_required` | bool |
| `shipping_required` | `cart->hasShipping()` |
| `upload` | `url(tool/upload &upload_token=<session.upload_token>)` |
| `customer_groups[]` | chỉ các group nằm trong `config_customer_group_list` |
| `account` | `session.customer.customer_id ? customer_id : 1` |
| `customer_group_id` | `session.customer.customer_group_id` hoặc `config_customer_group_id` |
| `firstname/lastname/email/telephone` | từ `session.customer` hoặc `""` |
| `payment_*` (firstname, lastname, company, address_1, address_2, postcode, city, country_id, zone_id) | từ `session.payment_address` hoặc `""` / `config_country_id` / `0` |
| `shipping_*` | từ `session.shipping_address` (fallback từng field riêng lẻ) |
| `captcha` | HTML nếu `captcha_<config_captcha>_status && in_array('register', config_captcha_page)` |
| `text_agree` | `sprintf(text_agree, url(information/information.info&information_id=config_account_id), information.title)` nếu `config_account_id` tồn tại, ngược lại `""` |
| `language` | `config_language` |

#### `POST checkout/register.save`
Chi tiết đầy đủ §12.

### 1.7. `checkout/payment_address`

#### `POST checkout/payment_address.save`
- **Auth:** bắt buộc `customer->isLogged()` **và** `isset(session.customer)` **và** `config_checkout_payment_address`.
- **Input:** `firstname, lastname, company, address_1, address_2, city, postcode, country_id, zone_id` (default `""`/`0`).
- **Output thành công:**
```json
{
  "address_id": 12,
  "addresses": [ /* mảng address record của customer */ ],
  "success": "Success: You have changed payment address!"
}
```
- **Output lỗi:** `{"error": {"firstname": "...", "lastname": "...", "address_1": "...", "city": "...", "postcode": "...", "country": "...", "zone": "..."}}`
- **Output redirect:** `{"redirect": "<absolute checkout/cart>"}` hoặc `{"redirect":"<absolute account/login>"}`.
- **Side effect:** `account/address.addAddress()`; nếu customer chưa có default address (`customer->getAddressId() == 0`) → set `default = 1`; `session.payment_address = getAddress(...)`; unset `order_id`, `shipping_method(s)`, `payment_method(s)`.

#### `GET checkout/payment_address.address`
- **Input:** `address_id` (query, int, default 0).
- **Output:** `{"success":"Success: You have changed payment address!"}` hoặc `{"error":"Payment address could not be found!"}` hoặc `{"redirect": ...}`.
- **Side effect:** `session.payment_address = address_info`; unset như trên.

### 1.8. `checkout/shipping_address`

#### `POST checkout/shipping_address.save`
- **Auth:** `customer->isLogged()` && `session.customer` && `cart->hasShipping()`.
- **Input / Output:** giống `payment_address.save` nhưng message `shipping_address`, session key `shipping_address`.
- **Default address:** nếu `customer->getAddressId() == 0` → `default = 1`.

#### `GET checkout/shipping_address.address`
- **Input:** `address_id`. **Output/effect:** như `payment_address.address`, error key `error_address` = "Shipping address could not be found!".

### 1.9. `checkout/shipping_method`

#### `index()` → `string` (HTML fragment)
- **Data:** `shipping_method` (tên hiển thị từ `session.shipping_method.name`), `code` (`session.shipping_method.code`), `language`, `currency`.
- Không tự gọi quote — quote do client gọi `.quote`.

#### `POST checkout/shipping_method.quote`
- **Input:** không bắt buộc field (đọc session).
- **Output thành công:**
```json
{
  "shipping_methods": {
    "flat": {
      "code": "flat",
      "name": "Flat Rate",
      "quote": {
        "flat": {
          "code": "flat.flat",
          "name": "Flat Shipping Rate",
          "cost": 5.0,
          "tax_class_id": 9,
          "total": 6.0
        }
      },
      "sort_order": 1,
      "error": false
    }
  }
}
```
- **Output lỗi:** `{"error":"No Shipping options are available. Please <a href=\"...information/contact\">contact us</a> for assistance!"}` hoặc `{"error":"Customer required!"}` / `"Payment address required!"` / `"Shipping address required!"`.
- **Output redirect:** `{"redirect":"<absolute checkout/cart>"}`.
- **Side effect:** `session.shipping_methods = <quotes>`.

#### `POST checkout/shipping_method.save`
- **Input:** `shipping_method` = `"<code>.<quote_code>"` (ví dụ `"flat.flat"`).
- **Validate:** `explode('.', post)` phải có `[0]` và `[1]`, và `session.shipping_methods[0][quote][1]` phải tồn tại.
- **Output:** `{"success":"Success: You have changed shipping method!"}` hoặc `{"error":"Shipping method required!"}` + các lỗi precondition.
- **Side effect:** `session.shipping_method = session.shipping_methods[code][quote][quote_code]`; unset `payment_method`, `payment_methods`.

### 1.10. `checkout/payment_method`

#### `index()` → `string`
- **Data:** `payment_method` (name), `code`, `comment`, `agree`, `text_agree`, `language`.

#### `POST checkout/payment_method.getMethods`
- **Output thành công:**
```json
{
  "payment_methods": {
    "cod": {
      "code": "cod",
      "name": "Cash On Delivery",
      "option": {
        "cod": { "code": "cod.cod", "name": "Cash On Delivery", "sort_order": 1, "error": false }
      },
      "sort_order": 1,
      "error": false
    }
  }
}
```
- **Output lỗi:** `{"error":"No Payment options are available. Please <a href=\"...\">contact us</a> for assistance!"}` / `"Customer required!"` / `"Payment address required!"` / `"Shipping address required!"` / `"Shipping method required!"`.
- **Side effect:** `session.payment_methods = <methods>`.

#### `POST checkout/payment_method.save`
- **Input:** `payment_method` = `"<code>.<option_code>"`.
- **Validate:** cả 2 phần phải tồn tại trong `session.payment_methods[0]['option'][1]`.
- **Output:** `{"success":"Success: You have changed payment method!"}` / `{"error":"Payment method required!"}`.
- **Side effect:** `session.payment_method = session.payment_methods[code]['option'][option_code]`.

#### `POST checkout/payment_method.comment`
- **Input:** `comment` (string).
- **Validate:** `session.order_id` phải trỏ tới order tồn tại (`model_checkout_order->getOrder`).
- **Output:** `{"success":"Success: Comment added!"}` / `{"error":"Order not found! Please refresh the page."}`.
- **Side effect:** `session.comment = comment`; `order.comment = comment` (UPDATE DB).

#### `POST checkout/payment_method.agree`
- **Input:** `agree` (bất kỳ giá trị).
- **Output:** `{}` (luôn rỗng — không có success/error).
- **Side effect:** có `agree` → `session.agree = value`; không có → `unset(session.agree)`.

### 1.11. `common/cart`

#### `index()` → `string` (HTML fragment mini-cart)
- **Data:** `text_items` (`sprintf(text_items, countProducts(), currency, total)`), `products[]` (như §1.1 + `thumb`), `totals[]`, `list`, `remove`, `cart`, `checkout`, `currency`.
- **Khác `checkout/cart.index`:** tính `getTotals()` **trước** khi build products và chỉ khi `price_status`.

#### `GET common/cart.info`
`$this->response->setOutput($this->index())` — HTML fragment.

#### `POST common/cart.remove`
- **Input:** `key` trong **POST** (khác `checkout/cart.remove` dùng GET).
- **Validate:** `cart->has(key)` phải true, ngược lại `{"error":"Warning: Product could not be found!"}`.
- **Output:** `{"success":"Success: You have removed an item from your shopping cart!"}`.
- **Side effect:** `cart->remove(key)`; unset `order_id`, `shipping_method(s)`, `payment_method(s)`, `reward`.

### 1.12. `POST tool/upload`
- **Auth:** cần `upload_token` khớp session.
- **Input:** `multipart/form-data` với field `file`; query param `upload_token`.
- **Output:** `{"code":"<32 hex>","success":"Your file was successfully uploaded!"}` hoặc `{"error":"..."}`.
- Chi tiết §13.

### 1.13. Startup controllers (pre-actions, không phải route người dùng)

| Route | Nhiệm vụ |
|---|---|
| `startup/session` | Khởi tạo session engine, set cookie `OCSESSID` |
| `startup/currency` | Detect + set `session.currency`, cookie `currency`, registry `currency` |
| `startup/tax` | Registry `tax`, nạp tax rates theo địa chỉ |
| `startup/application` | Registry `weight`, `length`, `cart` |
| `startup/extension` | Đăng ký autoloader + template/language/config path cho mọi extension trong `extension_install` |
| `startup/setting` | Nạp toàn bộ `setting` vào config, set `config_store_id`, timezone |
| `startup/customer` | Registry `customer`; set `config_customer_group_id` từ session/khách |
| `startup/startup` | Chạy các startup action trong bảng `setting/startup` (prefix `catalog/` bị strip) |

---

## 2. Mô hình lưu trữ giỏ hàng (DB-backed)

### 2.1. Bảng `oc_cart`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `cart_id` | `int(11) AI` | PK, cũng là "key" client dùng |
| `store_id` | `int(11) def=0` | Multi-store scoping |
| `customer_id` | `int(11) def=0` | `0` = guest |
| `session_id` | `varchar(32)` | `Session::getId()` |
| `product_id` | `int(11)` | Product gốc (có thể là variant) |
| `subscription_plan_id` | `int(11) def=0` | `0` = không phải subscription |
| `option` | `text` | JSON object `{product_option_id: value}` |
| `quantity` | `int(5)` | |
| `override` | `text` | JSON object — ép giá/field khi đọc (dùng cho order editor & subscription) |
| `price` | `decimal(15,4)` | **Không được library ghi/đọc** — cột chết trong alpha |
| `date_added` | `datetime` | Dùng cho expiry |

### 2.2. Khoá định danh một dòng giỏ hàng (logical key)

```
(store_id, customer_id, session_id, product_id, subscription_plan_id, option_json)
```

- `option_json` = `json_encode($option)` — **so sánh byte-exact trên cột TEXT**.
- Hệ quả: **thứ tự key trong mảng `option` ảnh hưởng tới việc merge**. `{1: "a", 2: "b"}` ≠ `{2: "b", 1: "a"}` → tạo 2 dòng riêng. Rebuild nên **canonicalize** (sort key + sort value mảng checkbox) trước khi hash.
- `array_filter()` ở controller loại bỏ giá trị falsy → option `"0"` hoặc `0` bị mất. Đây là hành vi cần giữ (hoặc fix có chủ đích).

### 2.3. Vòng đời & merge guest → customer

`Cart::__construct()` chạy **mỗi request** (do `startup/application`), theo thứ tự **bắt buộc**:

```sql
-- (1) Dọn cart guest hết hạn
DELETE FROM oc_cart
WHERE store_id = :store
  AND customer_id = 0
  AND date_added < DATE_SUB(NOW(), INTERVAL :session_expire SECOND);

-- (2) Nếu đã đăng nhập: gán LẠI toàn bộ cart của customer này về session hiện tại
UPDATE oc_cart
SET session_id = :session, date_added = NOW()
WHERE store_id = :store AND customer_id = :customer;

-- (3) Nếu đã đăng nhập: nhận nuôi cart guest của session hiện tại
UPDATE oc_cart
SET customer_id = :customer, date_added = NOW()
WHERE store_id = :store AND customer_id = 0 AND session_id = :session;

-- (4) Nạp dữ liệu
SELECT * FROM oc_cart
WHERE store_id = :store AND customer_id = :customer AND session_id = :session;
```

Điểm cần hiểu rõ khi rebuild:

1. **Bước (2) là cơ chế "merge" thực sự**: bất kỳ dòng cart nào của customer (từ session cũ, thiết bị khác, sau logout/login) đều bị kéo về `session_id` hiện tại. Vì vậy cart của customer **không** bị mất khi đổi session.
2. **Bước (3) chuyển quyền sở hữu** cart guest của session hiện tại sang customer.
3. **KHÔNG có dedupe/merge theo dòng.** Nếu guest có `product 42 + option {}` và customer đã có `product 42 + option {}`, sau login sẽ tồn tại **2 dòng riêng biệt** với cùng logical key (khác `cart_id`). Số lượng **không** được cộng dồn.
4. **Bước (1) chỉ xoá guest** (`customer_id = 0`). Cart của customer không bao giờ bị dọn tự động → có thể tồn tại vĩnh viễn.
5. `session_expire` mặc định `86400` (giây) trong `system/config/default.php`.
6. `date_added` bị "touch" mỗi request cho cart của customer đã login → cart không bao giờ "cũ" theo nghĩa expiry.
7. Guest **không** có TTL theo `date_added` cập nhật khi thao tác — chỉ `cart->add()` set `date_added = NOW()`; `update()` **không** touch `date_added` → guest cart có thể bị xoá giữa chừng nếu chỉ sửa quantity. (Edge case §19.)

### 2.4. Đọc & tự dọn dòng không hợp lệ (`getProducts`)

Với mỗi dòng cart, query:

```sql
SELECT *
FROM oc_product_to_store p2s
LEFT JOIN oc_product p            ON (p2s.product_id = p.product_id)
LEFT JOIN oc_product_description pd ON (p.product_id = pd.product_id)
WHERE p2s.store_id = :store
  AND p2s.product_id = :product_id
  AND pd.language_id = :language
  AND p.date_available <= NOW()
  AND p.status = 1;
```

- Nếu **không có row** hoặc `cart.quantity <= 0` → `$this->remove($cart['cart_id'])` — **xoá vĩnh viễn khỏi DB**.
- Nghĩa là: sản phẩm bị **xoá**, bị **disable**, **chưa tới `date_available`**, hoặc **không thuộc store hiện tại** sẽ bị **âm thầm loại bỏ** khỏi giỏ ở lần đọc kế tiếp. Không có thông báo cho người dùng.
- `getProducts()` **cache trong `$this->data`** (in-memory per request). `add/update/remove/clear` reset `$this->data = []` để lần đọc sau query lại.

### 2.5. `override` — ngữ nghĩa

- Ghi: chỉ qua `Cart::add(..., array $override = [])`. Controller `checkout/cart.add` **không truyền** `override` → luôn `"[]"` với luồng storefront.
- Đọc: sau khi build toàn bộ dòng, nếu `cart.override` truthy:
  ```php
  $override = json_decode($cart['override']);   // stdClass
  foreach ($override as $key => $value) { $this->data[$cart_id][$key] = $value; }
  ```
- **Override thắng tất cả** (kể cả `price`, `total`, `quantity`, `name`...). Đây là cơ chế để **order editor** (admin) và **subscription renewal** tạo dòng giỏ với giá/field cố định.
- `json_decode` không có `true` → trả về `stdClass`; nếu `override` là JSON array thuần thì `foreach` vẫn chạy trên index `0,1,...` → tạo key số. Không được dùng array thuần.

### 2.6. Subscription plan trên mỗi dòng

- Lưu ở `cart.subscription_plan_id`.
- Khi đọc: join `product_subscription ps` + `subscription_plan sp` + `subscription_plan_description spd` với điều kiện:
  ```
  ps.product_id = cart.product_id
  AND ps.subscription_plan_id = cart.subscription_plan_id
  AND ps.customer_group_id = config_customer_group_id
  AND spd.language_id = config_language_id
  AND sp.status = 1
  ```
- Nếu match: `subscription` = `['remaining' => sp.duration] + row` (row gồm `trial_price, price, trial_frequency, trial_duration, trial_cycle, trial_status, frequency, duration, cycle, ...`).
- **Giá bị thay thế hoàn toàn:** `price = sp.price`; nếu `sp.trial_status` → `price = sp.trial_price`. `option_price` **bị bỏ qua** (không cộng).
- Nếu không match (plan bị xoá/disable/không thuộc group) → `subscription = []`, giá quay về giá thường. **Không** xoá dòng cart.

---

## 3. Tính toán một dòng giỏ hàng (thuật toán chuẩn)

Thứ tự **bắt buộc** (đúng theo `system/library/cart/cart.php::getProducts`):

```
B1. product_options = json_decode(cart.option) ?: {}
B2. variant = json_decode(product.variant) ?: {}
    FOR key => value IN variant: product_options[key] = value      // variant THẮNG cart option
B3. product_id_for_options = product.master_id ? product.master_id : cart.product_id
B4. option_price = option_points = option_weight = 0 ; option_data = []
B5. FOR product_option_id => value IN product_options:
      option = SELECT po.product_option_id, po.option_id, od.name, o.type
               FROM product_option po
               LEFT JOIN option o  ON po.option_id = o.option_id
               LEFT JOIN option_description od ON o.option_id = od.option_id
               WHERE po.product_option_id = :id
                 AND po.product_id = :product_id_for_options
                 AND od.language_id = :lang
      IF !option: CONTINUE
      CASE option.type:
        'select' | 'radio':
            pov = SELECT pov.option_value_id, ovd.name, pov.quantity, pov.subtract,
                         pov.price, pov.points, pov.weight
                  FROM product_option_value pov
                  LEFT JOIN option_value ov ON pov.option_value_id = ov.option_value_id
                  LEFT JOIN option_value_description ovd ON ov.option_value_id = ovd.option_value_id
                  WHERE pov.product_option_value_id = :value
                    AND pov.product_option_id = :product_option_id
                    AND ovd.language_id = :lang
            IF pov:
                option_price  += pov.price
                option_points += pov.points
                option_weight += pov.weight
                IF pov.subtract AND (pov.quantity == 0 OR pov.quantity < cart.quantity):
                    stock_status = FALSE
                option_data[] = {product_option_id, product_option_value_id: value,
                                 value: pov.name} + option_row + pov_row
        'checkbox' (value là array):
            FOR each product_option_value_id IN value:  (lặp lại logic select/radio)
        'text' | 'textarea' | 'file' | 'date' | 'datetime' | 'time':
            option_data[] = {product_option_id, product_option_value_id: 0,
                             option_value_id: 0, value: value, quantity: 0,
                             subtract: 0, price: 0, points: 0, weight: 0} + option_row

B6. product_total = SUM(cart2.quantity) FOR ALL cart2 WHERE cart2.product_id = cart.product_id
    // gộp mọi biến thể option của CÙNG product_id (không phải master_id)

B7. price = product.price + option_price

B8. SUBSCRIPTION (nếu cart.subscription_plan_id > 0 và match — xem §2.6):
      price = sp.price ; IF sp.trial_status: price = sp.trial_price

B9. PRODUCT DISCOUNT:
      d = SELECT * FROM product_discount
          WHERE product_id = cart.product_id
            AND customer_group_id = config_customer_group_id
            AND quantity <= product_total
            AND ((date_start = '0000-00-00' OR date_start < NOW())
             AND (date_end   = '0000-00-00' OR date_end   > NOW()))
          ORDER BY quantity DESC, priority ASC, price ASC
          LIMIT 1
      IF d:
        type 'F': price = d.price + option_price          // giá cố định, CỘNG lại option
        type 'P': price = price - price * (d.price / 100)  // giảm theo %
        type 'S': price = price - d.price                  // trừ tuyệt đối

B10. STOCK: IF product.quantity == 0 OR product.quantity < product_total → stock_status = FALSE
B11. MINIMUM: minimum_status = (product.minimum <= product_total)
B12. REWARD: reward_points = product_reward.points (theo product_id + customer_group) hoặc 0
             reward = reward_points * cart.quantity
B13. POINTS: points = product.points ? (product.points + option_points) * cart.quantity : 0
B14. WEIGHT: weight = (product.weight + option_weight) * cart.quantity
B15. DOWNLOAD: SELECT * FROM product_to_download p2d
               LEFT JOIN download d ON p2d.download_id = d.download_id
               LEFT JOIN download_description dd ON d.download_id = dd.download_id
               WHERE p2d.product_id = cart.product_id AND dd.language_id = :lang
B16. total = price * cart.quantity
B17. Áp override (§2.5)
```

### 3.1. Bảng kết quả (data contract 1 dòng)

| Key | Kiểu | Ghi chú |
|---|---|---|
| `cart_id` | int | |
| `option` | array | mỗi phần tử: `product_option_id, product_option_value_id, value, option_value_id, quantity, subtract, price, points, weight, name, type, option_id` |
| `subscription` | array | rỗng `[]` nếu không phải subscription |
| `download` | array | rỗng `[]` nếu không có |
| `quantity` | int | **số lượng trong giỏ** (không phải tồn kho) |
| `minimum_status` | bool | |
| `stock` | int | tồn kho sản phẩm (`product.quantity`) |
| `stock_status` | bool | |
| `price` | float | đơn giá **sau** mọi điều chỉnh, **chưa** có tax |
| `total` | float | `price * quantity`, **chưa** có tax |
| `reward` | int | điểm thưởng nhận được cho dòng này |
| `points` | int | điểm cần để đổi dòng này (dùng cho reward total) |
| `weight` | float | đã nhân quantity, đơn vị = đơn vị sản phẩm |
| `product_id, master_id, model, location, variant, override, image, shipping, price(gốc bị ghi đè), points(gốc bị ghi đè), tax_class_id, weight(gốc bị ghi đè), weight_class_id, length, width, height, length_class_id, subtract, minimum, sales, rating, status, sort_order, date_added, date_modified, name` | | **toàn bộ cột `product` + `product_description.name`** (union `+` với mảng trên; key bên trái thắng) |

> **Quan trọng:** vì dùng `+` (union), các key `price, total, quantity, weight, points, model` từ bảng `product` **bị che** bởi giá trị tính toán. `stock` là key mới chứa `product.quantity`. Rebuild phải giữ đúng tên `stock` (không phải `quantity`).

### 3.2. `product_total` — hệ quả nghiệp vụ

- `product_total` = tổng quantity của **cùng `cart.product_id`**, gộp mọi tổ hợp option.
- Dùng cho: **discount tier**, **stock check**, **minimum quantity**.
- **Không** dùng `master_id` → nếu 2 variant khác nhau của cùng master được thêm vào giỏ, mỗi variant tính `product_total` riêng theo `product_id` của chính nó. Tồn kho cũng check riêng.

---

## 4. Cart operations — hợp đồng

| Method | Signature | Hành vi DB | Trả về |
|---|---|---|---|
| `add` | `add(int $product_id, int $quantity = 1, array $option = [], int $subscription_plan_id = 0, array $override = []): int` | Reset `data`. `SELECT cart_id` theo logical key. Nếu **không có** → `INSERT` (quantity = N, override = json, date_added = NOW()). Nếu **có** → `UPDATE quantity = quantity + N`. | `cart_id` (mới hoặc cũ) |
| `update` | `update(int $cart_id, int $quantity): void` | Reset `data`. `UPDATE quantity = N WHERE cart_id AND store_id AND customer_id AND session_id`. **Không** touch `date_added`. **Không** validate > 0. | — |
| `has` | `has(int $cart_id): bool` | `isset($this->data[$cart_id])` — **chỉ in-memory**, phụ thuộc `getProducts()` đã chạy trong request. | bool |
| `remove` | `remove(int $cart_id): void` | `DELETE ... WHERE cart_id AND store_id AND customer_id AND session_id`; `unset(data[cart_id])` | — |
| `clear` | `clear(): void` | `DELETE ... WHERE store_id AND customer_id AND session_id`; `data = []` | — |
| `getProducts` | `(): array` | Query + tính toán §3; lazy-cache | `array<cart_id, line>` |
| `getSubscriptions` | `(): array` | `array_filter(getProducts(), fn => $p['subscription'])` | array |
| `getWeight` | `(): float` | `Σ weight->convert(p.weight, p.weight_class_id, config_weight_class_id)` **chỉ** cho `p.shipping == 1` | float |
| `getSubTotal` | `(): float` | `Σ p.total` (chưa tax) | float |
| `getTaxes` | `(): array<tax_rate_id, float>` | Với mỗi p có `tax_class_id`: `getRates(p.price, p.tax_class_id)`; với mỗi rate: `qty = (rate.type == 'P') ? p.quantity : 1`; `taxes[rate_id] += rate.amount * qty` | array |
| `getTotal` | `(): float` | `Σ tax->calculate(p.price, p.tax_class_id, config_tax) * p.quantity` | float |
| `countProducts` | `(): int` | `Σ p.quantity` | int |
| `hasProducts` | `(): bool` | `count(getProducts()) > 0` | bool |
| `hasSubscription` | `(): bool` | `count(getSubscriptions()) > 0` | bool |
| `hasStock` | `(): bool` | `∀ p: p.stock_status == true` | bool |
| `hasMinimum` | `(): bool` | `∀ p: p.minimum_status == true` | bool |
| `hasShipping` | `(): bool` | `∃ p: p.shipping == 1` | bool |
| `hasDownload` | `(): bool` | `∃ p: !empty(p.download)` | bool |

### 4.1. `checkout/cart.add` — luồng validate đầy đủ

```
1. product_id   = (int) POST.product_id   ?? 0
2. quantity     = (int) POST.quantity     ?? 1
3. option       = array_filter((array) POST.option) ?? []
4. subscription_plan_id = (int) POST.subscription_plan_id ?? 0

5. product_info = model_catalog_product.getProduct(product_id)   [status=1, date_available<=NOW, store, lang]
6. IF !product_info:
       error.warning = "Warning: Product could not be found!"
   ELSE:
     a. override = product_info.override.variant ?? []
     b. FOR key => value IN product_info.variant:
            IF key IN override: option[key] = value
        // chỉ copy các variant key nằm trong override (whitelist)
     c. IF product_info.master_id: product_id = product_info.master_id
     d. product_options = model_catalog_product.getOptions(product_id)
        FOR po IN product_options:
            IF po.required AND empty(option[po.product_option_id]):
                 error["option_" + po.product_option_id] = sprintf("%s required!", po.name)
            ELSEIF po.type == 'text' AND po.validation AND
                   !oc_validate_regex(option[po.product_option_id], po.validation):
                 error["option_" + po.product_option_id] = sprintf("%s is not a valid input!", po.name)
     e. subscriptions = model_catalog_product.getSubscriptions(product_info.product_id)
        IF subscriptions AND (!subscription_plan_id OR
             subscription_plan_id NOT IN array_column(subscriptions,'subscription_plan_id')):
             error.subscription = "Subscription Plan is not valid!"

7. IF !error:
       success = sprintf(text_success, url(product/product&product_id), name, url(checkout/cart))
       cart.add(product_info.product_id, quantity, option, subscription_plan_id)
       products = cart.getProducts() ; totals = cart.getTotal()
       unset order_id, shipping_method(s), payment_method(s)
   ELSE:
       redirect = absolute url(product/product & product_id = product_id)
```

> Lưu ý: bước 6e dùng `product_info['product_id']` (**variant id**), không phải `master_id` đã gán lại ở 6c. Với sản phẩm variant, `getSubscriptions` nhận variant id.

---

## 5. Coupon

Coupon **không** được xử lý trong `checkout/cart` nữa (khác OpenCart 2.x/3.x). Nó là **total extension** + **checkout extension controller**.

### 5.1. Routes

| Route | Method | Mô tả |
|---|---|---|
| `extension/opencart/checkout/coupon` | GET | Render form nhập coupon (chỉ khi `total_coupon_status`) |
| `extension/opencart/checkout/coupon.save` | POST | Áp coupon |
| `extension/opencart/checkout/coupon.remove` | POST | Bỏ coupon |

### 5.2. `save`
```
coupon = POST.coupon ?? ''
IF !config.total_coupon_status:            error = "Coupon is disabled!" (error_status)
coupon_info = model_marketing_coupon.getCoupon(coupon)
IF !coupon_info:                           error = "Coupon is either invalid, expired or reached its usage limit!" (error_coupon)
IF !error:
    success = "Success: You have used coupon code %s!" (text_success)
    session.coupon = coupon
    unset session.payment_method, session.payment_methods
```

### 5.3. `remove`
```
IF !isset(session.coupon): error = "Coupon cannot be removed because it is not already applied!" (error_remove)
ELSE: success ; unset coupon, shipping_method, shipping_methods, payment_method, payment_methods
```

### 5.4. `model/marketing/coupon::getCoupon(code)` — toàn bộ rule

Điều kiện **tất cả phải đúng**, nếu sai bất kỳ → trả `[]` (coi như không tồn tại):

| # | Rule | Nguồn |
|---|---|---|
| R1 | `code = :code AND status = 1` | `getCouponByCode` |
| R2 | `date_start = '0000-00-00' OR date_start < NOW()` | |
| R3 | `date_end = '0000-00-00' OR date_end > NOW()` | |
| R4 | `coupon.total <= cart.getSubTotal()` — `total` là **giá trị đơn tối thiểu** | |
| R5 | `uses_total = 0 OR count(coupon_history) < uses_total` | `getTotalHistories(coupon_id)` |
| R6 | `logged = 0 OR customer_id > 0` | |
| R7 | `uses_customer = 0 OR count(coupon_history WHERE customer_id) < uses_customer` (chỉ check khi đã login) | |
| R8 | Nếu có `coupon_product` **hoặc** `coupon_category`: giỏ phải chứa ≥ 1 sản phẩm khớp | |

**R8 chi tiết:** với mỗi dòng giỏ:
- nếu `product_id ∈ coupon_product.product_id` → match
- ngược lại, với mỗi `coupon_category.category_id`: `model_catalog_product.getTotalCategoriesByCategoryId(product_id, category_id) > 0` → match (sản phẩm thuộc category đó **hoặc** category con)
- nếu không dòng nào match → invalid

**Kết quả:** `['product' => [product_id...]] + coupon_info`
- `product` = **rỗng** nếu coupon áp cho toàn giỏ.
- `product` = danh sách product_id **được giảm** nếu có restriction.

### 5.5. Áp dụng giảm giá (`extension/opencart/catalog/model/total/coupon::getTotal`)

```
IF !isset(session.coupon): RETURN
coupon_info = getCoupon(session.coupon)
IF !coupon_info: RETURN                       // âm thầm bỏ qua (không xoá session)

products = cart.getProducts()

// 1. base để tính tỷ lệ phân bổ
IF !coupon_info.product:
    sub_total = cart.getSubTotal()
ELSE:
    sub_total = Σ p.total FOR p WHERE p.product_id IN coupon_info.product

// 2. Clamp giá trị giảm tuyệt đối
IF coupon_info.type == 'F':
    coupon_info.discount = min(coupon_info.discount, sub_total)

// 3. Phân bổ giảm giá theo từng dòng
discount_total = 0
FOR p IN products:
    discount = 0
    eligible = !coupon_info.product ? true : (p.product_id IN coupon_info.product)
    IF eligible:
        IF type == 'F' AND sub_total > 0:
            discount = coupon_info.discount * (p.total / sub_total)
        ELSEIF type == 'P':
            discount = p.total / 100 * coupon_info.discount
        // 4. Điều chỉnh tax âm (chỉ rate type P)
        IF p.tax_class_id:
            FOR rate IN tax.getRates(discount, p.tax_class_id):
                IF rate.type == 'P': taxes[rate.tax_rate_id] -= rate.amount
    discount_total += discount

// 5. Free shipping
IF coupon_info.shipping AND isset(session.shipping_method.cost) AND isset(session.shipping_method.tax_class_id):
    IF session.shipping_method.tax_class_id:
        FOR rate IN tax.getRates(cost, tax_class_id):
            IF rate.type == 'P': taxes[rate.tax_rate_id] -= rate.amount
    discount_total += session.shipping_method.cost

// 6. Clamp
IF discount_total > total: discount_total = total

// 7. Ghi total
IF discount_total > 0:
    totals[] = {
      extension : 'opencart',
      code      : 'coupon',
      title     : sprintf("Coupon (%s)", session.coupon),
      value     : -discount_total,
      sort_order: config.total_coupon_sort_order     // seed = 4
    }
    total -= discount_total
```

### 5.6. Thứ tự áp dụng total (pipeline)

`model/checkout/cart::getTotals(&$totals, &$taxes, &$total)`:

```
1. results = model_setting_extension.getExtensionsByType('total')
2. sort results BY config['total_' + code + '_sort_order'] ASC
3. FOR r IN results:
       IF config['total_' + r.code + '_status']:
           model = load model('extension/' + r.extension + '/total/' + r.code)
           (model->getTotal)($totals, $taxes, $total)     // pass-by-ref qua closure
4. sort $totals BY totals[i].sort_order ASC
```

**Sort order seed mặc định** (`install/opencart-en-gb.sql`):

| code | sort_order | status |
|---|---|---|
| `sub_total` | 1 | 1 |
| `shipping` | 3 | 1 |
| `coupon` | 4 | 1 |
| `tax` | 5 | 1 |
| `credit` | 7 | 1 |
| `total` | 9 | 1 |
| `handling` | (không seed → 0) | (không seed → off) |
| `low_order_fee` | (không seed → 0) | (không seed → off) |
| `reward` | **không có trong bảng `extension`** | **không seed** |

> **Quan trọng:** `reward` total **không được đăng ký** trong bảng `oc_extension` seed → `getExtensionsByType('total')` không trả về `reward` → `total/reward::getTotal` **không bao giờ chạy** trên cài đặt mặc định. Đây là lỗi alpha (§21). Rebuild cần bổ sung row `('opencart','total','reward')` + config `total_reward_status`/`total_reward_sort_order`.

### 5.7. Ghi sổ coupon (`coupon_history`)

Xảy ra **khi order status chuyển vào `config_processing_status` hoặc `config_complete_status`** (trong `model/checkout/order::addHistory`), **không** phải lúc đặt hàng.

`extension/opencart/catalog/model/total/coupon::confirm($order_info, $order_total)`:
```
1. Trích code: substring giữa '(' đầu tiên và ')' cuối cùng trong order_total.title
2. IF !code: RETURN 0
3. coupon_info = getCouponByCode(code)          // KHÔNG check status/date ở bước này
4. IF !coupon_info: status = false
   ELSE:
     coupon_total = getTotalHistories(coupon_id)
     IF uses_total > 0 AND coupon_total >= uses_total: status = false
     IF order_info.customer_id:
         customer_total = getTotalHistoriesByCustomerId(coupon_id, customer_id)
         IF uses_customer > 0 AND customer_total >= uses_customer: status = false
5. IF status: addHistory(coupon_id, order_id, customer_id, order_total.value)  → RETURN 0
   ELSE:      RETURN config_fraud_status_id      // order bị chuyển sang trạng thái FRAUD
```

`unconfirm($order_info)`: `deleteHistoriesByOrderId(order_id)` — chạy khi order **rời** khỏi processing/complete.

`coupon_history` columns: `coupon_history_id, coupon_id, order_id, customer_id, amount, date_added`.

---

## 6. Voucher & Reward points

### 6.1. Gift Voucher — **KHÔNG TỒN TẠI** trong 5.0.0.0 Alpha

Bằng chứng:
- Không có bảng `voucher` / `voucher_theme` / `voucher_history` trong `db_schema.json` (159 bảng).
- Không có `extension/opencart/catalog/model/total/voucher.php`.
- Không có `extension/opencart/catalog/controller/checkout/voucher.php`.
- `grep -rln "voucher" catalog/ extension/` → **0 kết quả**.
- Không có route `checkout/voucher.*`, không có session key `voucher`.

**Kết luận cho rebuild:** không implement gift voucher. Chức năng "tiền trả trước" được thay bằng **Store Credit** (§6.3).

### 6.2. Reward points

**Routes:**
| Route | Method | Mô tả |
|---|---|---|
| `extension/opencart/checkout/reward` | GET | Render form (chỉ khi `total_reward_status` **và** `customer.getRewardPoints() > 0` **và** `points_total > 0`) |
| `extension/opencart/checkout/reward.save` | POST | Áp điểm |

**`save` validate:**
```
reward = abs((int)(POST.reward ?? 0))
IF !config.total_reward_status:                error = error_status
available   = customer.getRewardPoints()
points_total = Σ p.points FOR p IN cart.getProducts() WHERE p.points > 0
IF reward > available:                          error = sprintf("You do not have enough reward points...", reward)   // error_points
IF reward > points_total:                       error = sprintf("Maximum points allowed is %s!", points_total)      // error_maximum
IF !error:
    success = text_success
    IF reward > 0: session.reward = reward
    ELSE:          unset(session.reward)
```
> Không có route `.remove` riêng — gửi `reward = 0` để bỏ.

**`total/reward::getTotal`:**
```
IF !isset(session.reward): RETURN
points = customer.getRewardPoints()
IF session.reward > points OR session.reward <= 0: RETURN
discount_total = 0 ; points_total = 0
FOR p IN cart.getProducts(): IF p.points: points_total += p.points
points = min(points, points_total)
FOR p IN cart.getProducts():
    discount = 0
    IF p.points:
        discount = p.total * (session.reward / points_total)
        IF p.tax_class_id:
            FOR rate IN tax.getRates(discount, p.tax_class_id):
                IF rate.type == 'P': taxes[rate.tax_rate_id] -= rate.amount
    discount_total += discount
totals[] = {extension:'opencart', code:'reward',
            title: sprintf("Reward Points (%d)", -session.reward),
            value: -discount_total,
            sort_order: config.total_reward_sort_order}
total -= discount_total
```

**Ledger effects (reward):**
- **Ghi khi:** order status → processing/complete. `reward::confirm`:
  ```
  points = (float) substring giữa '(' và ')' trong order_total.title
  IF order_info.customer_id AND account/reward.getRewardTotal(customer_id) >= points:
      account/reward.addReward(customer_id, order_id, "Order ID: #<id>", (int)points)
  ELSE: RETURN config_fraud_status_id
  ```
  → ghi **âm** (trừ điểm) vào `customer_reward`.
- **Hoàn khi:** order rời processing/complete. `reward::unconfirm` → `deleteRewardByOrderId(order_id)`.
- **Cộng điểm khi mua:** không nằm trong domain này — do cron/`sale/order` admin hoặc `order::addHistory` khi complete (xem domain Order). `product.reward` chỉ dùng để **tính điểm sẽ nhận** (`line.reward`).

### 6.3. Store Credit (thay thế voucher)

`extension/opencart/catalog/model/total/credit.php`:
```
balance = customer.getBalance()
IF balance > 0:
    credit = min(balance, total)
    IF credit > 0:
        totals[] = {code:'credit', title:'Credit', value:-credit, sort_order: config.total_credit_sort_order}  // seed 7
        total -= credit
```
- **Tự động áp dụng** — customer không có lựa chọn bật/tắt. `total_credit_status` seed = 1.
- `confirm`: `account/transaction.addTransaction(customer_id, order_id, "Order ID: #<id>", order_total.value)` (value âm).
- Không có `unconfirm` (không hoàn credit khi order bị void — **lỗ hổng thiết kế** cần lưu ý).

---

## 7. Checkout state machine

### 7.1. Các bước & điều kiện hiển thị

| # | Bước | Route | Hiển thị khi | Validate khi submit |
|---|---|---|---|---|
| S0 | Cart | `checkout/cart` | luôn | — |
| S1 | Register / Guest info | `checkout/register` | `!customer->isLogged()` | §12 |
| S2 | Payment address | `checkout/payment_address` | `customer->isLogged() && config_checkout_payment_address` | §1.7 |
| S3 | Shipping address | `checkout/shipping_address` | `customer->isLogged() && cart->hasShipping()` | §1.8 |
| S4 | Shipping method | `checkout/shipping_method` | `cart->hasShipping()` | §9 |
| S5 | Payment method | `checkout/payment_method` | luôn | §10 |
| S6 | Confirm | `checkout/confirm` | luôn | §10 |
| S7 | Success / Failure | `checkout/success` / `checkout/failure` | sau khi payment ext redirect | — |

**Thứ tự thực thi bắt buộc (dependency):**
```
S1 ──► (S2 nếu cần) ──► (S3 nếu cần) ──► S4 ──► S5 ──► S6 ──► S7
```
- Guest: S1 thu thập **cả** customer info + payment address + shipping address trong 1 form (dùng `address_match`).
- Logged-in: S1 ẩn; S2/S3 chọn địa chỉ có sẵn hoặc tạo mới.
- Virtual cart (`!hasShipping()`): S3/S4 ẩn hoàn toàn.

### 7.2. Guest branch vs Logged-in branch

| Khía cạnh | Guest | Logged-in |
|---|---|---|
| Customer info | Form S1, lưu vào `session.customer` với `customer_id = 0` (trừ khi chọn register) | Từ `session.customer` (set bởi `account/login`) |
| Payment address | Thu trong S1, lưu `session.payment_address` (chỉ khi `config_checkout_payment_address`) | S2, lưu `session.payment_address` |
| Shipping address | Thu trong S1 (`address_match` = dùng payment address) | S3, lưu `session.shipping_address` |
| Bắt buộc tạo account | Nếu `cart->hasDownload()` \|\| `cart->hasSubscription()` \|\| `!config_checkout_guest` | — |
| `order.customer_id` | `0` (hoặc id mới nếu register) | `customer_id` thật |
| Reward/credit | Không có | Áp dụng được |
| Giá hiển thị | Bị ẩn nếu `config_customer_price` | Luôn hiện |

### 7.3. Virtual-product branch

Khi `cart->hasShipping() == false`:
- `checkout/checkout` không render `shipping_address` và `shipping_method`.
- `confirm.index` **unset** `order_id`, `shipping_address`, `shipping_method`, `shipping_methods`.
- `order_data` shipping fields = rỗng / `0`, `shipping_method = []`.
- `shipping_method.quote/save` không được gọi; nếu gọi, `error_shipping_address` sẽ được set (vì `session.shipping_address.address_id` không tồn tại) — nhưng điều kiện là `cart->hasShipping() && ...` nên **không** lỗi khi cart virtual.

### 7.4. Persistence của state

State **chỉ** nằm trong session (file/db adaptor). Không có state machine table. Không có "checkout lock". Mọi bước đều **idempotent** theo nghĩa gọi lại sẽ ghi đè session key.
- `order_id` là "con trỏ" tới draft order. Draft order được tạo ngay lần đầu `confirm.index` thành công với `order_status_id = 0`.
- Nếu `order_id` trỏ tới order không tồn tại → `confirm` unset nó và tạo order mới.

---

## 8. Shipping method selection

### 8.1. Discovery

`model/checkout/shipping_method::getMethods(array $shipping_address)`:
```
results = model_setting_extension.getExtensionsByType('shipping')     // SELECT * FROM extension WHERE type='shipping'
FOR r IN results:
    IF config['shipping_' + r.code + '_status']:
        model = load model('extension/' + r.extension + '/shipping/' + r.code)
        IF isset(model->getQuote):
            quote = model->getQuote(shipping_address)
            IF quote: method_data[r.code] = quote
sort method_data BY method_data[i].sort_order ASC
```

### 8.2. Quote shape (hợp đồng bắt buộc cho extension)

```json
{
  "code": "flat",
  "name": "Flat Rate",
  "quote": {
    "flat": {
      "code": "flat.flat",
      "name": "Flat Shipping Rate",
      "cost": 5.0,
      "tax_class_id": 9,
      "total": 6.0
    }
  },
  "sort_order": 1,
  "error": false
}
```
- `quote.<quote_code>.code` **phải** dạng `"<method_code>.<quote_code>"` — client gửi lại đúng chuỗi này.
- `cost` = giá **chưa** tax; `total` = `tax->calculate(cost, tax_class_id, config_tax)`.
- `error` = `false` hoặc string message (hiển thị dưới dạng alert, không cho chọn).

### 8.3. Eligibility — ví dụ `flat` (pattern chuẩn cho mọi shipping ext)

```
results = model_localisation_geo_zone.getGeoZone(shipping_flat_geo_zone_id, address.country_id, address.zone_id)
IF shipping_flat_geo_zone_id == 0:  status = true          // không giới hạn geo
ELSEIF results:                     status = true
ELSE:                               status = false
```
Các ext khác dùng cùng pattern với thêm điều kiện:
- `free`: `cart.getSubTotal() >= shipping_free_total`
- `weight`: `cart.getWeight()` nằm trong `[shipping_weight_weight_from, shipping_weight_weight_to]` (theo `weight_class_id`), + geo zone
- `item`: `cart.countProducts()` trong `[from, to]`, + geo zone
- `pickup`: chỉ geo zone

### 8.4. Session persistence & error

- `quote` → `session.shipping_methods = <toàn bộ method_data>`.
- `save` → `session.shipping_method = session.shipping_methods[code]['quote'][quote_code]` (chỉ 1 object).
- Nếu `getMethods` trả rỗng → `{"error": "No Shipping options are available. Please <a href=\"...\">contact us</a> for assistance!"}`.
- Nếu `save` không match → `{"error":"Shipping method required!"}`.

---

## 9. Payment method selection

### 9.1. Discovery

`model/checkout/payment_method::getMethods(array $payment_address = [])`:
```
results = model_setting_extension.getExtensionsByType('payment')
FOR r IN results:
    IF config['payment_' + r.code + '_status']:
        model = load model('extension/' + r.extension + '/payment/' + r.code)
        IF model->getMethods:                      // property/method check
            methods = model->getMethods(payment_address)
            IF methods: method_data[r.code] = methods
sort method_data BY method_data[i].sort_order ASC
```

### 9.2. Payment address được truyền vào

```
IF config_checkout_payment_address AND isset(session.payment_address):
    payment_address = session.payment_address
ELSEIF config_checkout_shipping_address AND isset(session.shipping_address.address_id):
    payment_address = session.shipping_address
ELSE:
    payment_address = []          // mảng rỗng
```
> Với seed mặc định (`config_checkout_payment_address = 0`, `config_checkout_shipping_address = 0`) → **luôn là `[]`**. Payment extension không nhận được địa chỉ.

### 9.3. Quote shape

```json
{
  "code": "cod",
  "name": "Cash On Delivery",
  "option": {
    "cod": { "code": "cod.cod", "name": "Cash On Delivery", "sort_order": 1, "error": false }
  },
  "sort_order": 1,
  "error": false
}
```

### 9.4. Session & error

- `getMethods` → `session.payment_methods = <method_data>`.
- `save` → `session.payment_method = session.payment_methods[code]['option'][option_code]`.
- Rỗng → `{"error":"No Payment options are available. Please <a href=\"...\">contact us</a> for assistance!"}`.

### 9.5. Terms / agree checkbox

- Hiển thị khi `config_checkout_id` trỏ tới `information` record tồn tại.
- `text_agree` = `sprintf("I have read and agree to the <a href=\"%s\" class=\"modal-link\"><b>%s</b></a>", url(information/information.info&information_id), information.title)`.
- Client gọi `checkout/payment_method.agree` mỗi lần toggle → `session.agree` set/unset.
- `confirm` chặn nếu `config_checkout_id && empty(session.agree)`.
- **Không** có validate phía server trong `payment_method.save` — agree được kiểm ở `confirm`.

### 9.6. Comment

- `checkout/payment_method.comment` yêu cầu `session.order_id` trỏ tới order tồn tại → tức là **phải render confirm ít nhất 1 lần** trước khi comment.
- Ghi cả `session.comment` và `order.comment`.

---

## 10. Confirm step

### 10.1. Điều kiện `$status` (được phép tạo/ cập nhật order)

`$status` khởi tạo = `customer->isLogged() || !config_customer_price`. Sau đó bị **hạ xuống false** nếu bất kỳ điều kiện nào sau sai:

| # | Điều kiện | Nếu sai |
|---|---|---|
| C1 | `isset(session.customer)` | status = false |
| C2 | `cart->hasProducts()` | status = false |
| C3 | `cart->hasStock() \|\| config_stock_checkout` | status = false |
| C4 | `cart->hasMinimum()` | status = false |
| C5 | Nếu `cart->hasShipping()`: `isset(session.shipping_address.address_id)` | status = false |
| C6 | Nếu `cart->hasShipping()`: `isset(session.shipping_method)` | status = false |
| C7 | Nếu `!cart->hasShipping()`: unset `order_id, shipping_address, shipping_method, shipping_methods` | (không hạ status) |
| C8 | Nếu `config_checkout_payment_address`: `isset(session.payment_address)` | status = false |
| C9 | `isset(session.payment_method)` | status = false |
| C10 | Nếu `config_checkout_id`: `!empty(session.agree)` | status = false |

### 10.2. Xử lý `order_id` cũ

```
order_id = session.order_id ?? 0
order_info = model_checkout_order.getOrder(order_id)
IF order_id AND !order_info: unset(session.order_id)      // order bị xoá ngoài luồng
```

### 10.3. Tạo / cập nhật order

```
IF status:
    order_data = <xem §10.4>
    IF !order_id:
        session.order_id = model_checkout_order.addOrder(order_data)
    ELSEIF order_info AND !order_info.order_status_id:      // draft (status 0)
        model_checkout_order.editOrder(order_id, order_data)
    // Nếu order đã có status != 0 → KHÔNG sửa gì (tránh ghi đè đơn đã xử lý)
```

### 10.4. `order_data` — mapping đầy đủ

| Key | Nguồn |
|---|---|
| `invoice_prefix` | `config_invoice_prefix` |
| `subscription_id` | `0` |
| `store_id` | `config_store_id` |
| `store_name` | `config_name` |
| `store_url` | `config_url` |
| `customer_id` | `session.customer.customer_id` |
| `customer_group_id` | `session.customer.customer_group_id` |
| `firstname` / `lastname` / `email` / `telephone` | `session.customer.*` |
| `payment_address_id` | `session.payment_address.address_id` **hoặc** `0` nếu `!config_checkout_payment_address` |
| `payment_firstname` … `payment_address_format` | `session.payment_address.*` (map: `address_format` → `payment_address_format`) hoặc `''`/`0` |
| `payment_method` | `session.payment_method` (array, sẽ `json_encode` khi INSERT) |
| `shipping_address_id` … `shipping_address_format` | `session.shipping_address.*` nếu `hasShipping()`, ngược lại `''`/`0` |
| `shipping_method` | `session.shipping_method` (array → json) hoặc `[]` |
| `comment` | `session.comment ?? ''` |
| `totals` | `$totals` từ `getTotals()` |
| `taxes` | `$taxes` từ `cart->getTaxes()` |
| `total` | `$total` từ `getTotals()` |
| `language_id` / `language_code` | `config_language_id` / `config_language` |
| `currency_id` / `currency_code` / `currency_value` | `currency->getId(session.currency)` / `session.currency` / `currency->getValue(session.currency)` |
| `ip` | `oc_get_ip()` (thứ tự header: CF-Connecting-IP → X-Forwarded-For → X-Real-IP → X-Client-IP → Client-IP → X-Cluster-Client-IP → `REMOTE_ADDR`) |
| `forwarded_ip` | `HTTP_X_FORWARDED_FOR` → `HTTP_CLIENT_IP` → `''` |
| `user_agent` | `HTTP_USER_AGENT` → `''` |
| `accept_language` | `HTTP_ACCEPT_LANGUAGE` → `''` |
| `products[]` | xem §10.5 |

### 10.5. `order_data.products[]`

```
FOR p IN cart.getProducts():
    subscription_data = []
    IF p.subscription:
        subscription_data = {
            quantity  : p.quantity,
            trial_tax : tax.getTax(p.subscription.trial_price, p.tax_class_id),
            tax       : tax.getTax(p.subscription.price, p.tax_class_id)
        } + p.subscription
    products[] = {
        subscription : subscription_data,
        tax          : tax.getTax(p.price, p.tax_class_id)
    } + p
```
> `p` đã chứa `product_id, master_id, name, model, quantity, price, total, reward, option[], download[]` → `addProduct` dùng các key này.

### 10.6. Render fragment

- `products` cho template = `model_checkout_cart.getProducts()` (đã tính tax + format option + format subscription text).
- `totals` = `$totals`.
- `payment` = HTML của payment extension controller nếu `status && extension_info`:
  ```
  code = substr(session.payment_method.code, 0, strpos(code, '.'))    // 'cod.cod' → 'cod'
  extension_info = model_setting_extension.getExtensionByCode('payment', code)
  IF status && extension_info:
      data.payment = load->controller('extension/' + ext + '/payment/' + code)
  ELSE:
      data.payment = ''
  ```
- `currency` = `session.currency`.
- Nếu `data.payment == ''` → template render nút Confirm **disabled**.

### 10.7. Kiểm tra lại (re-check) tại confirm

| Kiểm tra | Nơi thực hiện |
|---|---|
| Stock | `cart->hasStock()` — đọc lại DB mỗi request vì `getProducts` query tươi |
| Minimum | `cart->hasMinimum()` |
| Giá | Tính lại từ DB mỗi request (không cache) |
| Coupon hợp lệ | `total/coupon::getTotal` gọi `getCoupon()` lại → nếu invalid thì **âm thầm bỏ giảm giá**, tổng tăng |
| Reward hợp lệ | `total/reward::getTotal` |
| Shipping method còn hợp lệ | **KHÔNG** re-check quote — dùng session cũ |
| Payment method còn enable | Chỉ check `extension_info` tồn tại, **không** check `payment_<code>_status` |

> **Rủi ro:** nếu admin disable payment method giữa chừng, `confirm` vẫn render payment controller (vì `getExtensionByCode` không check status). Rebuild nên thêm check `config.payment_<code>_status`.

---

## 11. Order placement trigger

### 11.1. Chuỗi gọi chính xác

```
[Client] POST action.php?route=extension/opencart/payment/cod.confirm
   │
   ├─► PaymentExt::confirm()
   │     1. IF !isset(session.order_id):  json.error = "Order not found!..." (error_order)
   │        ELSE:
   │           order_info = model_checkout_order.getOrder(session.order_id)
   │           IF !order_info:
   │               json.redirect = absolute url(checkout/failure)
   │               unset(session.order_id)
   │     2. IF !isset(session.payment_method) OR session.payment_method.code != 'cod.cod':
   │               json.error = "Payment method required!" (error_payment_method)
   │     3. IF !json:
   │           model_checkout_order.addHistory(session.order_id, config.payment_cod_order_status_id)
   │           json.redirect = absolute url(checkout/success)
   │
   ▼
model/checkout/order::addHistory(order_id, order_status_id, comment='', notify=false, override=false)
   │
   ├─ A. order_info = getOrder(order_id); IF !order_info: RETURN 0 (không làm gì)
   ├─ B. customer_info = account/customer.getCustomer(order_info.customer_id)
   │     safe = customer_info.safe ? true : false
   ├─ C. FRAUD CHECK (chỉ khi !safe && !override && new_status ∈ processing∪complete):
   │        FOR ext IN extension(type='fraud') WHERE config.fraud_<code>_status:
   │            fraud_status_id = model->check(order_info)
   │            IF fraud_status_id: order_status_id = fraud_status_id
   ├─ D. Snapshot: order_products, order_subscriptions, order_totals
   ├─ E. NẾU old_status ∉ (processing∪complete) VÀ new_status ∈ (processing∪complete):
   │       E1. FOR total IN order_totals:
   │               model = extension/<ext>/total/<code>
   │               IF model->confirm: fraud_id = model->confirm(order_info, total)
   │                                  IF fraud_id: order_status_id = fraud_id
   │               // coupon → ghi coupon_history ; reward → trừ điểm ; credit → ghi transaction
   │       E2. STOCK SUBTRACTION:
   │               FOR op IN order_products:
   │                   UPDATE product SET quantity = quantity - op.quantity
   │                     WHERE product_id = op.product_id AND subtract = 1
   │                   IF op.master_id: UPDATE product ... WHERE product_id = op.master_id AND subtract = 1
   │                   FOR oo IN getOptions(order_id, op.order_product_id):
   │                       UPDATE product_option_value SET quantity = quantity - op.quantity
   │                         WHERE product_option_value_id = oo.product_option_value_id AND subtract = 1
   ├─ F. NẾU old_status ∉ complete VÀ new_status ∈ complete:
   │       FOR subscription IN order_subscriptions (grouped by subscription_plan_id):
   │           subscription_data = {trial_price, trial_tax, price, tax (sums),
   │                                subscription_product[], language, currency_code,
   │                                currency_value} + order_info + order_subscription
   │           IF chưa có subscription: checkout/subscription.addSubscription(...)
   │           ELSE:                     checkout/subscription.editSubscription(...)
   │           checkout/subscription.addHistory(subscription_id, config_subscription_active_status_id)
   ├─ G. NẾU old_status ∈ (processing∪complete) VÀ new_status ∉ (processing∪complete):
   │       G1. RESTOCK: UPDATE product SET quantity = quantity + op.quantity (product_id + master_id, subtract=1)
   │           + product_option_value tương tự
   │       G2. FOR total IN order_totals: IF model->unconfirm: model->unconfirm(order_info)
   │           // coupon → deleteHistoriesByOrderId ; reward → deleteRewardByOrderId
   ├─ H. NẾU old_status ∈ complete VÀ new_status ∉ complete:
   │       FOR op IN order_products: IF có subscription → addHistory(subscription_id, config_subscription_suspended_status_id)
   ├─ I. UPDATE order SET order_status_id = order_status_id WHERE order_id
   ├─ J. INSERT order_history (order_id, order_status_id, notify, comment, date_added=NOW())
   ├─ K. cache->delete('product')
   └─ RETURN order_history_id
```

### 11.2. Transaction boundaries

- **Không có transaction nào.** `addOrder` / `addHistory` / `addProduct` / `addTotal` đều là các `INSERT`/`UPDATE` độc lập trên `$this->db->query()`.
- Không có `START TRANSACTION` / `COMMIT` / `ROLLBACK` trong toàn bộ `catalog/model/checkout/*`.
- **Hệ quả:** nếu `addProduct` fail giữa chừng, order header đã tồn tại nhưng thiếu dòng sản phẩm. Nếu `addHistory` fail sau khi trừ stock, stock đã bị trừ nhưng status không đổi.
- **Khuyến nghị rebuild:** bọc `addOrder` (header + products + totals) và `addHistory` (stock + totals confirm + status + history) trong transaction riêng biệt.

### 11.3. Failure rollback behavior

| Tình huống | Hành vi thực tế |
|---|---|
| Payment ext trả `error` | Không có gì bị rollback; draft order vẫn tồn tại với `order_status_id = 0` |
| Payment ext trả `redirect` → `checkout/failure` | Draft order vẫn tồn tại (status 0); cart **không** bị clear; session `order_id` bị unset |
| Fraud check trả status | Order chuyển sang `config_fraud_status_id`; **stock đã bị trừ**, coupon/reward đã ghi |
| Coupon hết lượt tại confirm | `order_status_id = config_fraud_status_id`; stock vẫn bị trừ |
| Reward không đủ điểm tại confirm | `order_status_id = config_fraud_status_id` |
| `checkout/success` không được gọi | Cart **không** clear; user có thể submit lại → tạo order thứ 2 (draft mới) vì `order_id` đã bị unset ở nhánh failure |

---

## 12. Checkout register (tạo tài khoản trong checkout)

### 12.1. `POST checkout/register.save` — input

| Field | Default | Ghi chú |
|---|---|---|
| `account` | `0` | `1` = tạo tài khoản, `0` = guest |
| `customer_group_id` | `0` | fallback `config_customer_group_id` |
| `firstname` | `''` | |
| `lastname` | `''` | |
| `email` | `''` | |
| `telephone` | `''` | |
| `payment_company` | `''` | |
| `payment_address_1` | `''` | |
| `payment_address_2` | `''` | |
| `payment_city` | `''` | |
| `payment_postcode` | `''` | |
| `payment_country_id` | `0` | |
| `payment_zone_id` | `0` | |
| `address_match` | `0` | `1` = shipping = payment |
| `shipping_firstname` | `''` | |
| `shipping_lastname` | `''` | |
| `shipping_company` | `''` | |
| `shipping_address_1` | `''` | |
| `shipping_address_2` | `''` | |
| `shipping_city` | `''` | |
| `shipping_postcode` | `''` | |
| `shipping_country_id` | `0` | |
| `shipping_zone_id` | `0` | |
| `password` | `''` | |
| `agree` | `0` | |
| `newsletter` | (không trong `$required`) | truyền thẳng vào `addCustomer` |
| `captcha` | — | nếu captcha bật |

### 12.2. Force account

```
IF cart->hasDownload() OR cart->hasSubscription() OR !config_checkout_guest:
    post_info.account = 1
```

### 12.3. Luồng validate (thứ tự chính xác)

```
V0. IF !cart->hasProducts() OR (!cart->hasStock() && !config_stock_checkout) OR !cart->hasMinimum():
        json.redirect = absolute url(checkout/cart) ; DỪNG

V1. IF !account AND (!config_checkout_guest OR config_customer_price):
        error.warning = "Warning: Items in your shopping cart require you to register for an account!"   (error_guest)

V2. customer_group_id = post.customer_group_id ?: config_customer_group_id
    customer_group_info = model_account_customer_group.getCustomerGroup(customer_group_id)
    IF !customer_group_info OR customer_group_id NOT IN config_customer_group_list:
        error.warning = "Customer Group does not appear to be valid!"    (error_customer_group)

V3. firstname: oc_validate_length(1, 32)   else error.firstname = "First Name must be between 1 and 32 characters!"
V4. lastname : oc_validate_length(1, 32)   else error.lastname  = "Last Name must be between 1 and 32 characters!"
V5. email    : oc_validate_email()         else error.email     = "E-Mail address does not appear to be valid!"
V6. IF account AND model_account_customer.getTotalCustomersByEmail(email) > 0:
        error.warning = "Warning: E-Mail Address is already registered!"   (error_exists)
V7. IF customer->isLogged():
        ci = getCustomerByEmail(email)
        IF ci.customer_id != customer->getId(): error.warning = error_exists
V8. IF config_telephone_required AND !oc_validate_length(telephone, 3, 32):
        error.telephone = "Telephone must be between 3 and 32 characters!"

V9. IF config_checkout_payment_address:
      V9a. payment_address_1: oc_validate_length(3, 128)  else error.payment_address_1 = "Address 1 must be between 3 and 128 characters!"
      V9b. payment_city     : oc_validate_length(2, 128)  else error.payment_city      = "City must be between 2 and 128 characters!"
      V9c. payment_country_info = model_localisation_country.getCountry(payment_country_id)
           IF country_info AND country_info.postcode_required AND !oc_validate_length(payment_postcode, 2, 10):
               error.payment_postcode = "Postcode must be between 2 and 10 characters!"
           IF !country_info: error.payment_country = "Please select a country!"
      V9d. zone_total = model_localisation_zone.getTotalZonesByCountryId(payment_country_id)
           IF zone_total AND !payment_zone_id: error.payment_zone = "Please select a region / state!"

V10. IF cart->hasShipping() AND !address_match:
      V10a. IF config_checkout_payment_address:
              shipping_firstname: oc_validate_length(1, 32)  else error.shipping_firstname
              shipping_lastname : oc_validate_length(1, 32)  else error.shipping_lastname
      V10b. shipping_address_1: oc_validate_length(3, 128)   else error.shipping_address_1
      V10c. shipping_city     : oc_validate_length(2, 128)   else error.shipping_city
      V10d. shipping_country_info = getCountry(shipping_country_id)
            IF postcode_required AND !oc_validate_length(shipping_postcode, 2, 10): error.shipping_postcode
            IF !shipping_country_info: error.shipping_country
      V10e. zone_total = getTotalZonesByCountryId(shipping_country_id)
            IF zone_total AND !shipping_zone_id: error.shipping_zone

V11. IF account:
      V11a. password = html_entity_decode(post.password, ENT_QUOTES, 'UTF-8')
            IF !oc_validate_length(password, config_password_length, 40):
                error.password = sprintf("Password must be between %d and 40 characters!", config_password_length)   // error_password_length
      V11b. required = []
            IF config_password_uppercase AND !preg_match('/[A-Z]/', password): required[] = "uppercase"
            IF config_password_lowercase AND !preg_match('/[a-z]/', password): required[] = "lowercase"
            IF config_password_number    AND !preg_match('/[0-9]/', password): required[] = "number"
            IF config_password_symbol    AND !preg_match('/[^a-zA-Z0-9]/', password): required[] = "symbol"
            IF required:
                error.password = sprintf("Password must contain a %s and be between %d and 40 characters!",
                                         implode(', ', required), config_password_length)   // error_password
      V11c. information_info = model_catalog_information.getInformation(config_account_id)
            IF information_info AND !agree:
                error.warning = sprintf("Warning: You must agree to the %s!", information_info.title)   // error_agree

V12. IF !customer->isLogged() AND captcha bật cho page 'register':
        captcha = load->controller('extension/<ext>/captcha/<code>.validate')
        IF captcha: error.captcha = captcha
```

### 12.4. Luồng ghi khi `!$json` (tất cả validate pass)

```
1. customer_data = {customer_id: 0, customer_group_id, firstname, lastname, email, telephone}

2. IF account:
       customer_data.customer_id = model_account_customer.addCustomer(post_info)
       // addCustomer: hash password bằng PASSWORD_DEFAULT, status = !customer_group_info.approval,
       //               store_id, language_id, newsletter, ip, date_added

3. IF customer->isLogged():
       model_account_customer.editCustomer(customer->getId(), post_info)

4. IF !customer_group_info.approval:
       session.customer = customer_data
   // Nếu group cần approval → KHÔNG set session.customer

5. PAYMENT ADDRESS (chỉ khi config_checkout_payment_address):
   a. address_id = session.payment_address.address_id ?? 0
   b. country/iso/address_format từ payment_country_info (hoặc '' / 0)
   c. address_format_text = model_localisation_address_format.getAddressFormat(address_format_id).address_format ?? ''
   d. zone/zone_code từ model_localisation_zone.getZone(payment_zone_id) (hoặc '')
   e. payment_address_data = {address_id, firstname: post.firstname, lastname: post.lastname,
                              company: post.payment_company, address_1: post.payment_address_1,
                              address_2: post.payment_address_2, city: post.payment_city,
                              postcode: post.payment_postcode, zone_id: post.payment_zone_id,
                              zone, zone_code, country_id: post.payment_country_id,
                              country, iso_code_2, iso_code_3, address_format}
      // LƯU Ý: firstname/lastname lấy từ CUSTOMER, không phải payment_*
   f. IF account:
          payment_address_data.default = 1
          payment_address_data.address_id = model_account_address.addAddress(customer_data.customer_id, payment_address_data)
   g. IF customer->isLogged() AND payment_address_data.address_id:
          model_account_address.editAddress(customer->getId(), address_id, payment_address_data)
   h. IF !customer_group_info.approval:
          session.payment_address = payment_address_data

6. SHIPPING ADDRESS (chỉ khi cart->hasShipping()):
   a. IF !address_match:
        address_id = session.shipping_address.address_id ?? 0
        IF !config_checkout_payment_address: firstname/lastname = post.firstname/lastname
        ELSE:                                firstname/lastname = post.shipping_firstname/lastname
        ... build shipping_address_data như payment (dùng shipping_* fields)
        IF account:
            IF !config_checkout_payment_address: shipping_address_data.default = 1
            shipping_address_data.address_id = model_account_address.addAddress(customer_data.customer_id, shipping_address_data)
        IF customer->isLogged() AND shipping_address_data.address_id:
            model_account_address.editAddress(customer->getId(), address_id, shipping_address_data)
        IF !customer_group_info.approval:
            session.shipping_address = shipping_address_data
   b. ELSEIF !customer_group_info.approval AND config_checkout_payment_address:
        session.shipping_address = session.payment_address
        session.shipping_address.address_id = 0        // để nếu đổi ý sẽ tạo address mới

7. AUTO-LOGIN & RESPONSE:
   IF !customer_group_info.approval:
       IF account:
           customer->login(post.email, password)
           session.customer_token = oc_token(26)
           json.success = "Success: Your account has been created!"          (text_success_add)
       ELSEIF customer->isLogged():
           json.success = "Success: Your account has been successfully updated."  (text_success_edit)
       ELSE:
           json.success = "Success: Your guest account information has been saved!"  (text_success_guest)
   ELSE:
       json.redirect = absolute url(account/success)     // chờ duyệt

8. unset session.order_id, shipping_method, shipping_methods, payment_method, payment_methods
9. model_account_customer.deleteLoginAttempts(post.email)
```

### 12.5. Address reuse rules

| Tình huống | Hành vi |
|---|---|
| Guest (account=0) | **Không** ghi vào bảng `address`. Chỉ lưu session. `address_id = 0`. |
| Register (account=1) | Tạo `address` với `customer_id` mới. Payment address → `default = 1`. Shipping address → `default = 1` **chỉ khi** `!config_checkout_payment_address`. |
| Logged-in, tạo mới | `addAddress` (không set default trừ khi customer chưa có default) → `session.*_address = getAddress(...)` |
| Logged-in, chọn có sẵn | `payment_address.address` / `shipping_address.address` → chỉ set session, **không** tạo address |
| Logged-in, sửa | `register.save` gọi `editAddress` nếu `session.*_address.address_id > 0` |
| `address_match = 1` | `session.shipping_address = session.payment_address` với `address_id = 0` (tránh ghi đè address cũ) |

### 12.6. Order association

- Guest: `order.customer_id = 0`, `order.email = post.email`.
- Register: `order.customer_id = <new customer_id>` (vì `session.customer.customer_id` đã set).
- Approval required: `session.customer` **không** được set → `confirm` không thể chạy (C1 fail) → user bị đẩy sang `account/success`. **Không** có order.

---

## 13. Upload tool

### 13.1. `POST tool/upload?upload_token=<token>`

**Validate (theo thứ tự):**

```
U1. TOKEN
    IF !isset(GET.upload_token) OR !isset(session.upload_token) OR
       session.upload_token != GET.upload_token:
        error = "Warning: upload token invalid!"          (error_token)

U2. FILE PRESENT
    IF empty(FILES.file.name) OR !is_file(FILES.file.tmp_name):
        error = "Upload required!"                         (error_upload)

U3. FILENAME SANITIZE
    filename = basename(preg_replace('/[^a-zA-Z0-9\.\-\s+]/', '',
                     html_entity_decode(FILES.file.name, ENT_QUOTES, 'UTF-8')))
    // giữ: chữ, số, '.', '-', khoảng trắng, '+'

U4. FILENAME LENGTH
    IF !oc_validate_length(filename, 3, 64):
        error = "Filename must be between 3 and 64 characters!"   (error_filename)

U5. EXTENSION
    ext = strtolower(substr(strrchr(filename, '.'), 1))
    IF ext NOT IN config.upload_type_allowed:
        error = "Invalid file type!"                       (error_file_type)

U6. MIME
    IF FILES.file.type NOT IN config.upload_mime_allowed:
        error = "Invalid file type!"                       (error_file_type)
    // Dùng client-supplied MIME — CÓ THỂ GIẢ MẠO

U7. PHP UPLOAD ERROR
    IF FILES.file.error != UPLOAD_ERR_OK:
        error = language("error_upload_<code>")            // vd error_upload_1
```

**Lưu file:**
```
stored_filename = filename . '.' . oc_token(32)
move_uploaded_file(FILES.file.tmp_name, DIR_UPLOAD . stored_filename)
code = model_tool_upload.addUpload(filename, stored_filename)
     → INSERT INTO oc_upload (name, filename, code, date_added) VALUES (?, ?, oc_token(32), NOW())
json = { code: <code>, success: "Your file was successfully uploaded!" }
```

### 13.2. Cấu hình mặc định (`system/config/default.php`)

| Key | Giá trị |
|---|---|
| `upload_max_size` | `20` (MB) — **không được enforce ở controller** |
| `upload_type_allowed` | `txt, zip, png, webp, jpe, jpeg, jpg, gif, bmp, svg, svgz, zip, rar, mp3, mp4, mov, pdf` |
| `upload_mime_allowed` | `text/plain, image/png, image/webp, image/jpeg, image/gif, image/bmp, image/svg+xml, application/zip, application/x-zip, application/x-zip-compressed, application/rar, application/x-rar, application/x-rar-compressed, audio/mpeg, video/mp4, application/pdf` |

> `config_file_max_size` (setting DB) chỉ dùng để render message `error_upload_size` ở form register; **không** được kiểm tra server-side. Chỉ giới hạn của PHP (`upload_max_filesize`, `post_max_size`) có hiệu lực.

### 13.3. Bảng `oc_upload`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `upload_id` | int AI | PK |
| `name` | varchar(255) | Tên file gốc (đã sanitize) — hiển thị cho user |
| `filename` | varchar(255) | Tên file vật lý trên đĩa (`<name>.<token32>`) |
| `code` | varchar(255) | Token tra cứu (32 hex) — lưu vào `cart.option` cho option type `file` |
| `date_added` | datetime | |

### 13.4. Truy vết

- `cart.option[<product_option_id>]` = `upload.code` (string).
- `checkout/cart.index` và `common/cart.index` tra `model_tool_upload.getUploadByCode(code)` để hiển thị `upload.name` (cắt 20 ký tự).
- `model/checkout/cart.getProducts` trả `option.value = upload.code` (không phải name) — để `order_option.value` lưu code.
- `order_option` lưu `value` = code → admin download dùng code để tìm file.

---

## 14. Currency bootstrap

### 14.1. Detection order (`startup/currency`)

```
1. code = ''
2. currencies = model_localisation_currency.getCurrencies()
      → SELECT * FROM oc_currency WHERE status = '1' ORDER BY title ASC
      → cache key: 'currency.' + md5(sql)
      → trả về map: { code => row }
3. IF isset(session.currency):                       code = session.currency
4. IF isset(cookie.currency) AND !array_key_exists(code, currencies):
                                                     code = cookie.currency
5. IF !array_key_exists(code, currencies):           code = config.config_currency
6. IF !isset(session.currency) OR session.currency != code:
                                                     session.currency = code
7. IF !isset(cookie.currency) OR cookie.currency != code:
        setcookie('currency', code, {expires: now + 30 days, path: '/', SameSite: 'Lax'})
8. registry.set('currency', new Currency(registry))
```

**Thứ tự ưu tiên thực tế:** `session` → `cookie` (chỉ khi session không hợp lệ) → `config_currency`.

> **Không có geo-IP detection.** Không có `config_currency_auto` trong code path này. (Khác OpenCart 2.x.)

### 14.2. `Currency` library

**Constructor:** `SELECT * FROM oc_currency` — **KHÔNG filter `status`**. Nạp TẤT CẢ vào `$this->currencies[code] = {currency_id, title, symbol_left, symbol_right, decimal_place, value}`.
→ Hệ quả: một currency bị disable vẫn `format()`/`convert()` được nếu được set vào session (nhưng `startup` đã validate qua `getCurrencies()` nên thực tế không xảy ra).

**`format(float $number, string $currency, float $value = 0, bool $format = true): float|string`**
```
IF !isset(currencies[currency]): RETURN ''
symbol_left  = currencies[currency].symbol_left
symbol_right = currencies[currency].symbol_right
decimal_place = currencies[currency].decimal_place
IF !value: value = currencies[currency].value
number = round(number, decimal_place)
amount = value ? (float)number * value : (float)number
IF !format: RETURN amount
string = symbol_left
       + number_format(amount, decimal_place, language.decimal_point, language.thousand_point)
       + symbol_right
RETURN string
```
> `value` là **hệ số quy đổi về currency gốc** (thường base = 1.0). `amount = number * value` → tức `number` được hiểu là **giá trị trong currency gốc**, và `format` chuyển sang currency đích. Đây là quy ước quan trọng: **mọi giá trong DB đều ở base currency**.

**`convert(float $value, string $from, string $to): float`**
```
from = isset(currencies[from]) ? currencies[from].value : 1
to   = isset(currencies[to])   ? currencies[to].value   : 1
RETURN value * (to / from)
```

**Accessors:** `getId(code): int` (0 nếu không có), `getSymbolLeft`, `getSymbolRight`, `getDecimalPlace` (int), `getValue` (0.0 nếu không có), `has(code): bool`.

### 14.3. Bảng `oc_currency`

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `currency_id` | int AI | |
| `title` | varchar(32) | |
| `code` | varchar(3) | ISO 4217 |
| `symbol_left` / `symbol_right` | varchar(12) | |
| `decimal_place` | int(1) def=2 | |
| `value` | double(15,8) | Hệ số về base |
| `status` | tinyint(1) | |
| `date_modified` | datetime | |

---

## 15. Tax bootstrap

### 15.1. `startup/tax` — thứ tự set

```
1. registry.set('tax', new Tax(registry))
2. SHIPPING:
     IF isset(session.shipping_address):
         tax.setShippingAddress(session.shipping_address.country_id, session.shipping_address.zone_id)
     ELSEIF config.config_tax_default == 'shipping':
         tax.setShippingAddress(config.config_country_id, config.config_zone_id)
3. PAYMENT:
     IF isset(session.payment_address):
         tax.setPaymentAddress(session.payment_address.country_id, session.payment_address.zone_id)
     ELSEIF config.config_tax_default == 'payment':
         tax.setPaymentAddress(config.config_country_id, config.config_zone_id)
4. STORE (luôn):
     tax.setStoreAddress(config.config_country_id, config.config_zone_id)
```

Seed: `config_tax_default = 'shipping'`, `config_tax = 1` (hiển thị giá đã gồm tax).

### 15.2. Query nạp tax rate (giống nhau cho shipping/payment/store, chỉ khác `based`)

```sql
SELECT *, tr1.tax_class_id, tr2.tax_rate_id, tr2.name, tr2.rate, tr2.type, tr1.priority
FROM oc_tax_rule tr1
LEFT JOIN oc_tax_rate tr2                ON (tr1.tax_rate_id = tr2.tax_rate_id)
INNER JOIN oc_tax_rate_to_customer_group tr2cg ON (tr2.tax_rate_id = tr2cg.tax_rate_id)
LEFT JOIN oc_zone_to_geo_zone z2gz       ON (tr2.geo_zone_id = z2gz.geo_zone_id)
LEFT JOIN oc_geo_zone gz                 ON (tr2.geo_zone_id = gz.geo_zone_id)
WHERE tr1.based = '<shipping|payment|store>'
  AND tr2cg.customer_group_id = :config_customer_group_id
  AND z2gz.country_id = :country_id
  AND (z2gz.zone_id = 0 OR z2gz.zone_id = :zone_id)
ORDER BY tr1.priority ASC
```

**Lưu vào:** `tax_rates[tax_class_id][tax_rate_id] = {tax_rate_id, name, rate, type, priority}`

> **Quan trọng:** `LEFT JOIN zone_to_geo_zone` + `WHERE z2gz.country_id = :country` biến LEFT JOIN thành **INNER JOIN** về mặt hiệu lực. Do đó:
> - Tax rate có `geo_zone_id = 0` (không gắn geo zone) → **KHÔNG BAO GIỜ được áp dụng**.
> - Tax rate có geo zone nhưng country không khớp → không áp dụng.
> - `zone_id = 0` trong `zone_to_geo_zone` = áp cho **toàn quốc**.
> Rebuild phải giữ đúng ngữ nghĩa này (hoặc fix có chủ đích + migration).

**Customer group resolution:** `config_customer_group_id` được set bởi `startup/customer`:
```
IF isset(session.customer):        config_customer_group_id = session.customer.customer_group_id
ELSEIF customer.isLogged():        config_customer_group_id = customer.getGroupId()
ELSE:                              config_customer_group_id = giá trị từ setting (mặc định 1)
```

### 15.3. `getRates(float $value, int $tax_class_id): array`

```
tax_rate_data = {}
IF !isset(tax_rates[tax_class_id]): RETURN {}
FOR tax_rate IN tax_rates[tax_class_id]:
    amount = tax_rate_data[tax_rate.tax_rate_id].amount ?? 0
    IF tax_rate.type == 'F': amount += tax_rate.rate
    ELSEIF tax_rate.type == 'P': amount += (value / 100 * tax_rate.rate)
    tax_rate_data[tax_rate.tax_rate_id] = {tax_rate_id, name, rate, type, amount}
RETURN tax_rate_data
```
- `type = 'F'` → **Fixed**, số tiền tuyệt đối (không phụ thuộc value).
- `type = 'P'` → **Percent**, `value * rate / 100`.
- Nhiều `tax_rule` cùng `tax_rate_id` (khác `priority`) → **cộng dồn** vào cùng entry.

### 15.4. `calculate` vs `getTax`

```
calculate(value, tax_class_id, calculate = true):
    IF tax_class_id AND calculate:
        RETURN value + Σ getRates(value, tax_class_id).amount
    ELSE:
        RETURN value

getTax(value, tax_class_id):
    RETURN Σ getRates(value, tax_class_id).amount
```

### 15.5. Inclusive vs Exclusive — cách `config_tax` hoạt động

`config_tax` **không** chuyển đổi giá; nó chỉ quyết định **giá trong DB đã bao gồm tax hay chưa**:

| `config_tax` | Ý nghĩa | Công thức hiển thị |
|---|---|---|
| `1` (inclusive, seed) | Giá trong DB **đã bao gồm** tax | `display = price` (không cộng thêm) |
| `0` (exclusive) | Giá trong DB **chưa** có tax | `display = tax.calculate(price, tax_class_id, true) = price + tax` |

Nơi áp dụng:
- `model/checkout/cart.getProducts`: `price = tax.calculate(p.price, p.tax_class_id, config_tax)`, `total = price * quantity`.
- `cart.getTotal()`: `Σ tax.calculate(p.price, p.tax_class_id, config_tax) * quantity`.
- `total/tax::getTotal`: cộng **tất cả** `taxes[tax_rate_id] > 0` vào `$total` như **dòng riêng**.

> **Hệ quả (quan trọng cho rebuild):** khi `config_tax = 1`, `total/sub_total` đã bao gồm tax, và `total/tax` **vẫn cộng thêm** taxes vào `$total` → **double counting**. Trong OpenCart, `taxes` được tính từ `getRates(price)` (tax trên giá đã inclusive) nên `total/tax` chỉ là **dòng hiển thị breakdown**, không nên cộng vào total. Nhưng code hiện tại **có** cộng (`$total += $value`). Đây là điểm cần xác minh khi rebuild — xem §21.

### 15.6. Bảng liên quan

| Bảng | Cột chính |
|---|---|
| `oc_tax_class` | `tax_class_id, title, description` |
| `oc_tax_rate` | `tax_rate_id, geo_zone_id, name, rate decimal(15,4), type char(1) ['P','F']` |
| `oc_tax_rule` | `tax_rule_id, tax_class_id, tax_rate_id, based varchar(10) ['shipping','payment','store'], priority` |
| `oc_tax_rate_to_customer_group` | `tax_rate_id, customer_group_id` (composite PK) |
| `oc_geo_zone` | `geo_zone_id, name, description` |
| `oc_zone_to_geo_zone` | `zone_to_geo_zone_id, geo_zone_id, country_id, zone_id def=0` |

---

## 16. Toàn bộ validation rules & error message keys

### 16.1. Helper validation (chuẩn dùng chung)

| Helper | Định nghĩa |
|---|---|
| `oc_validate_length($s, $min, $max)` | `mb_strlen(trim($s)) >= $min && mb_strlen(trim($s)) <= $max` |
| `oc_validate_email($email)` | `strlen <= 96` AND có `@` AND (nếu có `idn_to_ascii` → chuyển domain) AND `filter_var(FILTER_VALIDATE_EMAIL)` |
| `oc_validate_regex($s, $pattern)` | `filter_var($s, FILTER_VALIDATE_REGEXP, ['options' => ['regexp' => html_entity_decode($pattern)]])` |
| `oc_token($len = 32)` | `substr(bin2hex(random_bytes($len)), 0, $len)` — **hex**, không phải base64 |
| `oc_strlen` / `oc_substr` | `mb_strlen` / `mb_substr` (UTF-8 safe) |

### 16.2. Bảng lỗi đầy đủ

| Route | Error key (JSON) | Language key | Message (en-gb) |
|---|---|---|---|
| `checkout/cart.add` | `error.warning` | `checkout/cart.error_product` | `Warning: Product could not be found!` |
| `checkout/cart.add` | `error.option_<id>` | `checkout/cart.error_required` | `%s required!` |
| `checkout/cart.add` | `error.option_<id>` | `checkout/cart.error_regex` | `%s is not a valid input!` |
| `checkout/cart.add` | `error.subscription` | `checkout/cart.error_subscription` | `Subscription Plan is not valid!` |
| `common/cart.remove` | `error` | `checkout/cart.error_product` | `Warning: Product could not be found!` |
| `checkout/register.save` | `error.warning` | `checkout/register.error_guest` | `Warning: Items in your shopping cart require you to register for an account!` |
| `checkout/register.save` | `error.warning` | `checkout/register.error_customer_group` | `Customer Group does not appear to be valid!` |
| `checkout/register.save` | `error.warning` | `checkout/register.error_exists` | `Warning: E-Mail Address is already registered!` |
| `checkout/register.save` | `error.warning` | `checkout/register.error_agree` | `Warning: You must agree to the %s!` |
| `checkout/register.save` | `error.firstname` | `checkout/register.error_firstname` | `First Name must be between 1 and 32 characters!` |
| `checkout/register.save` | `error.lastname` | `checkout/register.error_lastname` | `Last Name must be between 1 and 32 characters!` |
| `checkout/register.save` | `error.email` | `checkout/register.error_email` | `E-Mail address does not appear to be valid!` |
| `checkout/register.save` | `error.telephone` | `checkout/register.error_telephone` | `Telephone must be between 3 and 32 characters!` |
| `checkout/register.save` | `error.password` | `checkout/register.error_password_length` | `Password must be between %d and 40 characters!` |
| `checkout/register.save` | `error.password` | `checkout/register.error_password` | `Password must contain a %s and be between %d and 40 characters!` |
| `checkout/register.save` | `error.password` (thành phần) | `error_password_uppercase` | `uppercase` |
| `checkout/register.save` | `error.password` (thành phần) | `error_password_lowercase` | `lowercase` |
| `checkout/register.save` | `error.password` (thành phần) | `error_password_number` | `number` |
| `checkout/register.save` | `error.password` (thành phần) | `error_password_symbol` | `symbol` |
| `checkout/register.save` | `error.payment_address_1` | `checkout/register.error_address_1` | `Address 1 must be between 3 and 128 characters!` |
| `checkout/register.save` | `error.payment_city` | `checkout/register.error_city` | `City must be between 2 and 128 characters!` |
| `checkout/register.save` | `error.payment_postcode` | `checkout/register.error_postcode` | `Postcode must be between 2 and 10 characters!` |
| `checkout/register.save` | `error.payment_country` | `checkout/register.error_country` | `Please select a country!` |
| `checkout/register.save` | `error.payment_zone` | `checkout/register.error_zone` | `Please select a region / state!` |
| `checkout/register.save` | `error.shipping_firstname` / `.shipping_lastname` / `.shipping_address_1` / `.shipping_city` / `.shipping_postcode` / `.shipping_country` / `.shipping_zone` | như trên | như trên |
| `checkout/register.save` | `error.captcha` | (captcha ext) | (do extension trả) |
| `checkout/payment_address.save` | `error.firstname` | `checkout/payment_address.error_firstname` | `First Name must be between 1 and 32 characters!` |
| `checkout/payment_address.save` | `error.lastname` | `checkout/payment_address.error_lastname` | `Last Name must be between 1 and 32 characters!` |
| `checkout/payment_address.save` | `error.address_1` | `checkout/payment_address.error_address_1` | `Address 1 must be between 3 and 128 characters!` |
| `checkout/payment_address.save` | `error.city` | `checkout/payment_address.error_city` | `City must be between 2 and 128 characters!` |
| `checkout/payment_address.save` | `error.postcode` | `checkout/payment_address.error_postcode` | `Postcode must be between 2 and 10 characters!` |
| `checkout/payment_address.save` | `error.country` | `checkout/payment_address.error_country` | `Please select a country!` |
| `checkout/payment_address.save` | `error.zone` | `checkout/payment_address.error_zone` | `Please select a region / state!` |
| `checkout/payment_address.address` | `error` | `checkout/payment_address.error_address` | `Payment address could not be found!` |
| `checkout/shipping_address.save` | `error.*` | `checkout/shipping_address.*` | như payment address |
| `checkout/shipping_address.address` | `error` | `checkout/shipping_address.error_address` | `Shipping address could not be found!` |
| `checkout/shipping_method.quote` | `error` | `checkout/shipping_method.error_customer` | `Customer required!` |
| `checkout/shipping_method.quote` | `error` | `error_payment_address` | `Payment address required!` |
| `checkout/shipping_method.quote` | `error` | `error_shipping_address` | `Shipping address required!` |
| `checkout/shipping_method.quote` | `error` | `error_no_shipping` | `No Shipping options are available. Please <a href="%s">contact us</a> for assistance!` |
| `checkout/shipping_method.save` | `error` | `error_shipping_method` | `Shipping method required!` |
| `checkout/payment_method.getMethods` | `error` | `checkout/payment_method.error_customer` | `Customer required!` |
| `checkout/payment_method.getMethods` | `error` | `error_payment_address` | `Payment address required!` |
| `checkout/payment_method.getMethods` | `error` | `error_shipping_address` | `Shipping address required!` |
| `checkout/payment_method.getMethods` | `error` | `error_shipping_method` | `Shipping method required!` |
| `checkout/payment_method.getMethods` | `error` | `error_no_payment` | `No Payment options are available. Please <a href="%s">contact us</a> for assistance!` |
| `checkout/payment_method.save` | `error` | `error_payment_method` | `Payment method required!` |
| `checkout/payment_method.comment` | `error` | `checkout/payment_method.error_order` | `Order not found! Please refresh the page.` |
| `extension/opencart/checkout/coupon.save` | `error` | `extension/opencart/checkout/coupon.error_status` | (xem language file) |
| `extension/opencart/checkout/coupon.save` | `error` | `error_coupon` | (xem language file) |
| `extension/opencart/checkout/coupon.remove` | `error` | `error_remove` | (xem language file) |
| `extension/opencart/checkout/reward.save` | `error` | `error_status` / `error_points` / `error_maximum` | (xem language file) |
| `tool/upload` | `error` | `tool/upload.error_token` | `Warning: upload token invalid!` |
| `tool/upload` | `error` | `error_filename` | `Filename must be between 3 and 64 characters!` |
| `tool/upload` | `error` | `error_file_type` | `Invalid file type!` |
| `tool/upload` | `error` | `error_upload` | `Upload required!` |
| `tool/upload` | `error` | `error_upload_<N>` | (theo PHP UPLOAD_ERR_*) |

### 16.3. Redirect responses (JSON `redirect`)

| Route | Điều kiện | Đích |
|---|---|---|
| `checkout/cart.add` (lỗi) | có error | absolute `product/product&product_id=<id>` |
| `checkout/cart.edit` / `.remove` | giỏ trống sau thao tác | absolute `checkout/cart` |
| `checkout/register.save` | approval required | absolute `account/success` |
| `checkout/register.save` | cart invalid | absolute `checkout/cart` |
| `checkout/payment_address.save` | cart invalid | absolute `checkout/cart` |
| `checkout/payment_address.save` | !logged / !session.customer | absolute `account/login` |
| `checkout/payment_address.save` | !config_checkout_payment_address | absolute `checkout/cart` |
| `checkout/shipping_address.save` | cart invalid / !hasShipping | absolute `checkout/cart` |
| `checkout/shipping_address.save` | !logged / !session.customer | absolute `account/login` |
| `checkout/shipping_method.quote` / `.save` | cart invalid | absolute `checkout/cart` |
| `checkout/payment_method.getMethods` / `.save` | cart invalid | absolute `checkout/cart` |
| payment ext `confirm` | order không tồn tại | absolute `checkout/failure` |
| payment ext `confirm` | thành công | absolute `checkout/success` |

---

## 17. Mermaid — Sequence diagrams

### 17.1. Add to cart

```mermaid
sequenceDiagram
    autonumber
    actor U as Guest/Customer
    participant JS as product_info.js
    participant C as Checkout\\Cart::add
    participant PM as catalog/product model
    participant CL as Cart library
    participant DB as MySQL

    U->>JS: click "Add to Cart"
    JS->>C: POST checkout/cart.add {product_id, quantity, option[], subscription_plan_id}
    C->>PM: getProduct(product_id)
    PM->>DB: SELECT product JOIN product_to_store JOIN product_description
    alt product not found / disabled / not available
        PM-->>C: []
        C-->>JS: {error:{warning:"Product could not be found!"}, redirect}
        JS-->>U: redirect to product page
    else product found
        PM-->>C: product_info (variant, override, master_id)
        C->>C: option += variant[key] for key in override.variant
        C->>C: product_id = master_id ?: product_id
        C->>PM: getOptions(product_id)
        PM-->>C: product_options[]
        loop each required option
            alt missing value
                C->>C: error["option_<id>"] = "%s required!"
            else text + validation regex fails
                C->>C: error["option_<id>"] = "%s is not a valid input!"
            end
        end
        C->>PM: getSubscriptions(product_info.product_id)
        PM-->>C: subscriptions[]
        alt subscription required but invalid
            C->>C: error.subscription
        end
        alt no error
            C->>CL: add(product_id, quantity, option, subscription_plan_id)
            CL->>DB: SELECT cart_id WHERE store+customer+session+product+plan+option
            alt row exists
                CL->>DB: UPDATE cart SET quantity = quantity + N
            else new row
                CL->>DB: INSERT cart (..., override='[]', date_added=NOW())
            end
            CL->>DB: SELECT * FROM cart WHERE store+customer+session
            loop each cart row
                CL->>DB: SELECT product + description (status=1, date_available<=NOW)
                alt invalid
                    CL->>DB: DELETE FROM cart WHERE cart_id
                else valid
                    CL->>CL: compute option_price/points/weight, subscription, discount, stock, minimum
                end
            end
            CL-->>C: products[]
            C->>C: unset order_id, shipping_method(s), payment_method(s)
            C-->>JS: {success, products[], totals}
            JS-->>U: success toast + refresh mini-cart
        else has error
            C-->>JS: {error{}, redirect}
        end
    end
```

### 17.2. Update cart quantity

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant JS as checkout/cart.js
    participant C as Checkout\\Cart::edit
    participant CL as Cart library
    participant DB as MySQL

    U->>JS: change qty + click update
    JS->>C: POST checkout/cart.edit {key: cart_id, quantity}
    C->>CL: update(cart_id, quantity)
    CL->>DB: UPDATE cart SET quantity=N WHERE cart_id AND store AND customer AND session
    Note over CL: date_added NOT touched
    CL->>DB: SELECT * FROM cart WHERE store+customer+session
    CL->>CL: recompute lines (discount tier, stock, minimum)
    CL-->>C: hasProducts()
    alt cart still has products
        C-->>JS: {success:"Success: You have modified your shopping cart!"}
    else cart empty
        C-->>JS: {redirect: absolute checkout/cart}
    end
    C->>C: unset order_id, shipping_method(s), payment_method(s), reward
    JS-->>U: refresh totals
```

### 17.3. Apply coupon

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant JS as coupon form
    participant CC as Ext\\Checkout\\Coupon
    participant MC as marketing/coupon model
    participant DB as MySQL
    participant CT as total/coupon model
    participant CL as Cart library

    U->>JS: enter code + submit
    JS->>CC: POST extension/opencart/checkout/coupon.save {coupon}
    CC->>CC: check config.total_coupon_status
    alt disabled
        CC-->>JS: {error:"Coupon is disabled!"}
    end
    CC->>MC: getCoupon(code)
    MC->>DB: SELECT * FROM coupon WHERE code=? AND status=1
    alt no row
        MC-->>CC: []
        CC-->>JS: {error:"Coupon is invalid/expired/limit reached"}
    else row found
        MC->>MC: check date_start / date_end
        MC->>CL: getSubTotal()
        MC->>MC: coupon.total <= sub_total
        MC->>DB: SELECT COUNT(*) coupon_history (uses_total)
        MC->>MC: logged flag vs customer_id
        MC->>DB: SELECT COUNT(*) coupon_history WHERE customer_id (uses_customer)
        MC->>DB: SELECT coupon_product / coupon_category
        alt restrictions exist
            MC->>CL: getProducts()
            MC->>DB: product.getTotalCategoriesByCategoryId per product/category
            MC->>MC: require >= 1 matching product
        end
        alt all checks pass
            MC-->>CC: {product:[ids], ...coupon}
            CC->>CC: session.coupon = code
            CC->>CC: unset session.payment_method, payment_methods
            CC-->>JS: {success}
        else any check fails
            MC-->>CC: []
            CC-->>JS: {error:"Coupon is invalid/expired/limit reached"}
        end
    end
    Note over CT: On next totals recompute
    CT->>CL: getProducts(), getSubTotal()
    CT->>CT: distribute discount per line (F proportional / P percent)
    CT->>CT: adjust taxes for P-type rates
    CT->>CT: add free shipping if coupon.shipping
    CT->>CT: clamp discount_total to total
    CT-->>CL: totals[] += {code:'coupon', value:-discount_total}
    Note over CT: coupon_history written later, in order.addHistory
```

### 17.4. Full guest checkout

```mermaid
sequenceDiagram
    autonumber
    actor G as Guest
    participant CO as checkout/checkout
    participant RG as checkout/register
    participant SM as checkout/shipping_method
    participant PMT as checkout/payment_method
    participant CF as checkout/confirm
    participant OM as checkout/order model
    participant PE as payment extension
    participant SU as checkout/success
    participant DB as MySQL

    G->>CO: GET checkout/checkout
    CO->>CO: gate: hasProducts && (hasStock||config_stock_checkout) && hasMinimum
    alt gate fails
        CO-->>G: 302 checkout/cart
    end
    CO->>RG: load controller (guest: !isLogged)
    RG->>RG: session.upload_token = oc_token(32)
    RG-->>CO: HTML register form
    CO->>SM: load controller (hasShipping)
    CO->>PMT: load controller
    CO->>CF: load controller
    CF->>CF: status = false (no session.customer)
    CF-->>CO: HTML confirm (payment button disabled)
    CO-->>G: full checkout page

    G->>RG: POST checkout/register.save {account:0, firstname, lastname, email, telephone, payment_*, shipping_*, address_match}
    RG->>RG: force account=1 if hasDownload||hasSubscription||!config_checkout_guest
    RG->>RG: validate V1..V12
    alt validation error
        RG-->>G: {error:{...}}
    else valid
        RG->>RG: session.customer = {customer_id:0, ...}
        RG->>RG: session.payment_address = {...} (if config_checkout_payment_address)
        RG->>RG: session.shipping_address = {...} (or copy of payment if address_match)
        RG->>RG: unset order_id, shipping_method(s), payment_method(s)
        RG-->>G: {success:"guest account information saved"}
    end

    G->>SM: POST checkout/shipping_method.quote
    SM->>SM: validate session.customer, session.shipping_address.address_id
    SM->>DB: extension(type=shipping) + config status
    SM->>DB: geo_zone check per extension
    SM-->>G: {shipping_methods:{...}} + session.shipping_methods
    G->>SM: POST checkout/shipping_method.save {shipping_method:"flat.flat"}
    SM->>SM: validate session.shipping_methods[flat][quote][flat]
    SM->>SM: session.shipping_method = quote
    SM->>SM: unset payment_method(s)
    SM-->>G: {success}

    G->>PMT: POST checkout/payment_method.getMethods
    PMT->>PMT: validate customer, payment_address?, shipping_address, shipping_method
    PMT->>DB: extension(type=payment) + config status
    PMT-->>G: {payment_methods:{...}} + session.payment_methods
    G->>PMT: POST checkout/payment_method.save {payment_method:"cod.cod"}
    PMT->>PMT: session.payment_method = method
    PMT-->>G: {success}
    G->>PMT: POST checkout/payment_method.agree {agree:1}
    PMT->>PMT: session.agree = 1

    G->>CF: GET checkout/confirm.confirm
    CF->>CF: status = all C1..C10 pass
    CF->>OM: addOrder(order_data)
    OM->>DB: INSERT order (order_status_id=0)
    OM->>DB: INSERT order_product per line
    OM->>DB: INSERT order_option per option
    OM->>DB: INSERT order_total per total
    OM-->>CF: order_id
    CF->>CF: session.order_id = order_id
    CF->>CF: code = payment_method.code split '.' [0]
    CF->>DB: extension(type=payment, code)
    CF->>PE: load->controller(extension/opencart/payment/cod)
    PE-->>CF: HTML with confirm button
    CF-->>G: HTML confirm + payment button

    G->>PE: POST extension/opencart/payment/cod.confirm
    PE->>DB: getOrder(session.order_id)
    alt order missing
        PE->>PE: unset session.order_id
        PE-->>G: {redirect: checkout/failure}
    else payment_method mismatch
        PE-->>G: {error:"Payment method required!"}
    else ok
        PE->>OM: addHistory(order_id, payment_cod_order_status_id)
        OM->>OM: fraud check
        OM->>DB: total ext confirm (coupon_history, reward, credit transaction)
        OM->>DB: UPDATE product quantity -= qty (subtract=1)
        OM->>DB: UPDATE product_option_value quantity -= qty
        OM->>DB: UPDATE order SET order_status_id
        OM->>DB: INSERT order_history
        PE-->>G: {redirect: checkout/success}
    end

    G->>SU: GET checkout/success
    SU->>SU: cart.clear()
    SU->>SU: unset order_id, payment_method(s), shipping_method(s), comment, agree, coupon, reward
    SU-->>G: HTML success page
```

### 17.5. Full logged-in checkout

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant CO as checkout/checkout
    participant PA as checkout/payment_address
    participant SA as checkout/shipping_address
    participant SM as checkout/shipping_method
    participant PMT as checkout/payment_method
    participant CF as checkout/confirm
    participant CL as Cart library
    participant DB as MySQL

    C->>CO: GET checkout/checkout
    CO->>CO: gate hasProducts/hasStock/hasMinimum
    Note over CO: register NOT loaded (isLogged)
    CO->>PA: load (isLogged && config_checkout_payment_address)
    CO->>SA: load (isLogged && hasShipping)
    CO->>SM: load (hasShipping)
    CO->>PMT: load
    CO->>CF: load
    CO-->>C: checkout page with address selectors

    Note over CL: On every request, Cart ctor runs merge:
    CL->>DB: DELETE expired guest carts (customer_id=0, date_added < now - session_expire)
    CL->>DB: UPDATE cart SET session_id=:sess, date_added=NOW() WHERE customer_id=:cid
    CL->>DB: UPDATE cart SET customer_id=:cid, date_added=NOW() WHERE customer_id=0 AND session_id=:sess

    alt use existing address
        C->>PA: GET checkout/payment_address.address {address_id}
        PA->>DB: address.getAddress(customer_id, address_id)
        alt not found
            PA-->>C: {error:"Payment address could not be found!"}
        else found
            PA->>PA: session.payment_address = address_info
            PA->>PA: unset order_id, shipping_method(s), payment_method(s)
            PA-->>C: {success}
        end
    else create new address
        C->>PA: POST checkout/payment_address.save {firstname,...,country_id,zone_id}
        PA->>PA: validate lengths/country/zone
        PA->>DB: address.addAddress(customer_id, data) (default=1 if no default yet)
        PA->>PA: session.payment_address = getAddress(customer_id, new_id)
        PA-->>C: {address_id, addresses[], success}
    end

    C->>SA: POST checkout/shipping_address.save / GET .address
    SA->>SA: same validation + require hasShipping
    SA->>SA: session.shipping_address = ...
    SA-->>C: {success}

    C->>SM: POST checkout/shipping_method.quote
    SM->>SM: validate customer, payment_address?, shipping_address.address_id
    SM->>DB: extension(type=shipping) + config + geo zone
    SM->>SM: session.shipping_methods = quotes
    SM-->>C: {shipping_methods}
    C->>SM: POST checkout/shipping_method.save
    SM->>SM: session.shipping_method = quote
    SM-->>C: {success}

    C->>PMT: POST checkout/payment_method.getMethods
    PMT->>PMT: payment_address = payment_address ?: shipping_address ?: []
    PMT->>DB: extension(type=payment) + config status
    PMT->>PMT: session.payment_methods = methods
    PMT-->>C: {payment_methods}
    C->>PMT: POST checkout/payment_method.save
    PMT->>PMT: session.payment_method = method
    PMT-->>C: {success}
    C->>PMT: POST checkout/payment_method.comment {comment}
    PMT->>DB: order.editComment(order_id, comment)
    PMT-->>C: {success}

    C->>CF: GET checkout/confirm.confirm
    CF->>CF: status = C1..C10
    alt status true and no order_id
        CF->>DB: addOrder(order_data) -> order_id
        CF->>CF: session.order_id = order_id
    else status true and draft order exists
        CF->>DB: editOrder(order_id, order_data)
    end
    CF->>CF: load payment extension controller
    CF-->>C: confirm HTML + payment button

    C->>CF: POST extension/<ext>/payment/<code>.confirm
    CF->>DB: addHistory(order_id, status)
    CF-->>C: redirect checkout/success
```

### 17.6. Virtual-product checkout (no shipping)

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant CO as checkout/checkout
    participant RG as checkout/register
    participant PMT as checkout/payment_method
    participant CF as checkout/confirm
    participant CL as Cart library
    participant DB as MySQL

    C->>CO: GET checkout/checkout
    CO->>CO: gate hasProducts/hasStock/hasMinimum
    CO->>CL: hasShipping()
    CL-->>CO: false (all products shipping=0)
    Note over CO: shipping_address NOT loaded<br/>shipping_method NOT loaded
    CO->>RG: load if !isLogged
    CO->>PMT: load
    CO->>CF: load
    CF->>CF: hasShipping() == false
    CF->>CF: unset order_id, shipping_address, shipping_method, shipping_methods
    CO-->>C: page with register + payment method + confirm only

    alt guest with downloadable / subscription product
        CF->>CF: status = false (register forced account=1)
        C->>RG: POST checkout/register.save {account:1, password, agree}
        RG->>RG: validate password rules + agree
        RG->>DB: customer.addCustomer
        RG->>DB: address.addAddress (if config_checkout_payment_address)
        RG->>RG: customer.login(email, password)
        RG->>RG: session.customer_token = oc_token(26)
        RG-->>C: {success}
    end

    C->>PMT: POST checkout/payment_method.getMethods
    PMT->>PMT: hasShipping()==false -> skip shipping validations
    PMT->>DB: extension(type=payment)
    PMT-->>C: {payment_methods}
    C->>PMT: POST checkout/payment_method.save
    PMT-->>C: {success}

    C->>CF: GET checkout/confirm.confirm
    CF->>CF: status = C1,C2,C3,C4,C8,C9,C10 (C5,C6 skipped)
    CF->>DB: addOrder(order_data with shipping_* = '' / 0, shipping_method = [])
    CF->>CF: session.order_id = order_id
    CF-->>C: confirm + payment button

    C->>CF: POST extension/<ext>/payment/<code>.confirm
    CF->>DB: addHistory(order_id, status)
    Note over DB: no shipping line in order_total<br/>no shipping address stored
    CF-->>C: redirect checkout/success
```

---

## 18. Mermaid — Flowchart: checkout step router

```mermaid
flowchart TD
    A[GET checkout/checkout] --> B{cart.hasProducts?}
    B -- no --> Z1[302 checkout/cart]
    B -- yes --> C{cart.hasStock OR config_stock_checkout?}
    C -- no --> Z1
    C -- yes --> D{cart.hasMinimum?}
    D -- no --> Z1
    D -- yes --> E{customer.isLogged?}

    E -- no --> F[Render REGISTER step<br/>collect customer + payment addr + shipping addr]
    E -- yes --> G{config_checkout_payment_address?}
    G -- yes --> H[Render PAYMENT ADDRESS step]
    G -- no --> I
    H --> I{cart.hasShipping?}
    I -- yes --> J[Render SHIPPING ADDRESS step]
    I -- no --> K

    F --> L{cart.hasShipping?}
    L -- yes --> M[Render SHIPPING METHOD step]
    L -- no --> N
    J --> M
    M --> N[Render PAYMENT METHOD step]
    K --> N

    N --> O[Render CONFIRM step]
    O --> P{status = logged OR !config_customer_price}
    P --> Q{session.customer set?}
    Q -- no --> R1[status = false]
    Q -- yes --> S{cart valid: products + stock + minimum?}
    S -- no --> R1
    S -- yes --> T{cart.hasShipping?}
    T -- yes --> U{session.shipping_address.address_id set?}
    U -- no --> R1
    U -- yes --> V{session.shipping_method set?}
    V -- no --> R1
    V -- yes --> W
    T -- no --> T1[unset order_id, shipping_address,<br/>shipping_method, shipping_methods]
    T1 --> W{config_checkout_payment_address<br/>AND !session.payment_address?}
    W -- yes --> R1
    W -- no --> X{session.payment_method set?}
    X -- no --> R1
    X -- yes --> Y{config_checkout_id<br/>AND empty session.agree?}
    Y -- yes --> R1
    Y -- no --> Z[status = TRUE]

    Z --> AA{session.order_id set AND order exists?}
    AA -- no, no order_id --> AB[addOrder order_data<br/>session.order_id = new id]
    AA -- yes, draft status 0 --> AC[editOrder order_id, order_data]
    AA -- yes, status != 0 --> AD[do nothing]
    AB --> AE
    AC --> AE
    AD --> AE

    AE[code = payment_method.code before '.'] --> AF{extension payment code exists<br/>AND status TRUE?}
    AF -- yes --> AG[data.payment = load payment ext controller]
    AF -- no --> AH[data.payment = empty string<br/>Confirm button DISABLED]

    R1 --> AI[Render confirm with products/totals<br/>payment area empty]
    AG --> AJ[Render confirm + payment button]
    AH --> AJ
```

---

## 19. Edge cases & error handling

| # | Tình huống | Hành vi hiện tại | Hệ quả / khuyến nghị |
|---|---|---|---|
| E1 | **Cart row hết hạn (guest)** | `DELETE` khi `customer_id=0 AND date_added < NOW() - session_expire` (mặc định 86400s) | Guest mất giỏ sau 24h không thao tác. `cart.update()` **không** touch `date_added` → sửa quantity không gia hạn. Rebuild nên touch `date_added` mọi mutation. |
| E2 | **Cart row của customer** | **Không bao giờ** bị dọn tự động; `date_added` được touch mỗi request | Rác vĩnh viễn trong bảng `cart`. Cần job dọn riêng. |
| E3 | **Sản phẩm bị xoá** | `getProducts` không tìm thấy row → `remove(cart_id)` xoá khỏi DB | Im lặng, không thông báo. `cart_id` client đang giữ trở nên vô hiệu. |
| E4 | **Sản phẩm bị disable (`status=0`)** | Như E3 | Như E3 |
| E5 | **`date_available > NOW()`** | Như E3 | Như E3 |
| E6 | **Sản phẩm không thuộc store** | `product_to_store` không match → như E3 | Như E3 |
| E7 | **`cart.quantity <= 0`** | `remove(cart_id)` | `cart.edit` với quantity 0 = xoá dòng. Không có validate quantity > 0. |
| E8 | **Giá thay đổi giữa cart và checkout** | Không lưu snapshot. `confirm` tính lại **hoàn toàn** từ DB mỗi request | User thấy giá mới ở bước confirm. `order_product.price` = giá tại thời điểm `addOrder`. Nếu giá đổi **giữa** `addOrder` và `addHistory` → order giữ giá cũ (đúng). |
| E9 | **Out-of-stock tại confirm** | `cart.hasStock()` = false → `status = false` → confirm render nút disabled, không tạo order | Không có error message rõ ràng cho user. Rebuild nên trả message. |
| E10 | **Out-of-stock SAU khi confirm nhưng TRƯỚC khi payment confirm** | `addHistory` **không** re-check stock. Stock có thể âm. | Lỗ hổng oversell. Rebuild nên re-check trong transaction. |
| E11 | **Duplicate submit (double click confirm)** | Lần 1: `addOrder` → `session.order_id = N`. Lần 2: `order_id = N`, `order_info.order_status_id == 0` → `editOrder(N, ...)` (idempotent-ish). Nếu payment đã confirm (status != 0) → không sửa. | Tương đối an toàn cho confirm. **Không** an toàn cho payment confirm: 2 request song song có thể tạo 2 `order_history` + trừ stock 2 lần. Cần idempotency key. |
| E12 | **Session hết hạn giữa checkout** | Session mới → `session.customer` mất → `confirm` status=false. Cart của guest mất (E1). Cart của customer được phục hồi qua bước (2) của Cart ctor. | Customer phải login lại. Guest mất toàn bộ. |
| E13 | **`order_id` trỏ tới order đã bị xoá** | `confirm` unset `order_id`, tạo order mới | OK |
| E14 | **`session.payment_method` set nhưng extension bị disable** | `getExtensionByCode` không check `status` → vẫn load controller. Nếu extension đã bị xoá khỏi bảng `extension` → `extension_info` rỗng → `data.payment = ''` → nút disabled | Nên check `config.payment_<code>_status` |
| E15 | **`session.shipping_method` cũ, quote không còn hợp lệ** | Không re-quote. `total/shipping` dùng cost cũ | Giá ship có thể sai. Rebuild nên re-quote tại confirm. |
| E16 | **Coupon hết lượt giữa chừng** | `total/coupon::getTotal` gọi `getCoupon()` lại → invalid → **âm thầm bỏ** dòng coupon, `$total` tăng | User thấy tổng tăng đột ngột. Không có error. |
| E17 | **Coupon hết lượt tại `addHistory`** | `coupon::confirm` → `config_fraud_status_id` | Order bị đánh dấu fraud, stock **đã** bị trừ |
| E18 | **Reward points không đủ tại `addHistory`** | `reward::confirm` → `config_fraud_status_id` | Như E17 |
| E19 | **Reward total extension không được đăng ký** | Không có row trong `oc_extension` → `total/reward::getTotal` không chạy → `session.reward` bị bỏ qua hoàn toàn | **Bug alpha.** Xem §21 |
| E20 | **Coupon + reward + credit cùng lúc** | Áp tuần tự theo sort_order (coupon=4, tax=5, credit=7). `credit = min(balance, $total)` tại thời điểm chạy | Credit luôn là "người trả cuối" → có thể che coupon. |
| E21 | **Tổng âm** | Không có guard. `coupon` clamp `discount_total <= total` nhưng `total` tại thời điểm đó chưa trừ các total sau. `credit` clamp theo `total`. | Có thể âm nếu nhiều total giảm cùng lúc. Cần clamp cuối. |
| E22 | **`option` JSON key order khác nhau** | Tạo 2 dòng cart riêng cho cùng sản phẩm/option | Cần canonicalize (§2.2) |
| E23 | **`array_filter` loại option value `"0"`** | Option value `0` bị coi là "không chọn" → `error_required` | Cần dùng `array_filter($opt, fn($v) => $v !== '' && $v !== null)` |
| E24 | **Guest login sau khi đã có cart** | Bước (2) + (3) của Cart ctor. Không dedupe → có thể có 2 dòng cùng logical key | Cần merge/dedupe tường minh |
| E25 | **`address_match = 1` cho guest** | `session.shipping_address = session.payment_address` với `address_id = 0` | Đúng ý đồ (tránh ghi đè address) |
| E26 | **`config_checkout_payment_address = 0`** | `order.payment_*` toàn rỗng/0. `payment_address_id = 0` | Payment extension không nhận được địa chỉ |
| E27 | **Customer group cần approval** | `session.customer` không được set → `confirm` fail → redirect `account/success` | Không thể đặt hàng cho tới khi admin duyệt |
| E28 | **`password` không set khi `account = 0`** | `$password` undefined trong block `if ($post_info['account'])`; `customer->login()` chỉ gọi khi `account = 1` | OK, nhưng PHP sẽ warning nếu static analysis |
| E29 | **Upload file `.php`** | Extension không nằm trong `upload_type_allowed` → reject. Nhưng `svg` được cho phép → **XSS risk** nếu serve trực tiếp | Cần serve qua controller có `Content-Disposition` |
| E30 | **Upload MIME giả mạo** | Dùng `$_FILES['type']` (client) | Cần `finfo_file()` server-side |
| E31 | **Upload không giới hạn size** | `config_file_max_size` không được kiểm | Chỉ PHP limit |
| E32 | **`upload_token` bị reset mỗi lần render register** | Upload trước khi render lại form → token invalid | UX issue |
| E33 | **`checkout/cart.remove` dùng GET** | CSRF-able (xoá item qua `<img src>`) | Cần POST + token |
| E34 | **`checkout/cart.add` không có CSRF token** | Có thể bị lạm dụng | Cần token |
| E35 | **`payment_method.agree` trả `{}`** | Client không nhận feedback | OK (fire-and-forget) |
| E36 | **`checkout/failure` render `common/success` template** | Dùng lại template success | Chỉ là naming, không phải bug |
| E37 | **Currency bị disable nhưng có trong cookie** | `startup` validate qua `getCurrencies()` (status=1) → fallback `config_currency`. Library thì load tất cả | Nhất quán ở runtime |
| E38 | **Tax rate `geo_zone_id = 0`** | Không bao giờ áp dụng (INNER JOIN hiệu lực) | Cần biết khi cấu hình |
| E39 | **`config_tax = 1` + `total/tax` cộng vào total** | Có thể double-count | Cần xác minh nghiệp vụ (§21) |
| E40 | **`product_total` tính theo `product_id`, không theo `master_id`** | Variant khác nhau tính tier/stock riêng | Có thể không như mong đợi |
| E41 | **Subscription price bỏ qua `option_price`** | `price = sp.price` hoặc `sp.trial_price` | Option price biến mất khi chọn subscription |
| E42 | **Discount type `F` cộng lại `option_price`** | `price = d.price + option_price` | Option vẫn được tính (khác P/S) |
| E43 | **`cart.price` column không dùng** | Dead column | Có thể bỏ khi rebuild |
| E44 | **`checkout/cart.list` không tồn tại** | JS gọi route này → 404 | Xem §21 |
| E45 | **`checkout/register.token` không tồn tại** | JS gọi → 404 | Xem §21 |
| E46 | **`common/cart.info` trả HTML, JS expect JSON** | `cart.js` dùng `cart.getProducts()` client-side | Hai mô hình song song |

---

## 20. Events & extension points

### 20.1. Framework event triggers

Mọi route/model/view/language/config đều phát event:

| Trigger | Tham số | Ví dụ |
|---|---|---|
| `controller/<route>/before` | `(string &$route, array &$args, mixed &$output)` | `controller/checkout/checkout/before` |
| `controller/<route>/after` | `(string &$route, array &$args, mixed &$output)` | `controller/checkout/confirm/after` |
| `model/<route>/before` | `(string &$route, array &$args, mixed &$output)` | `model/checkout/cart/getProducts/before` |
| `model/<route>/after` | idem | `model/checkout/order/addOrder/after` |
| `view/<route>/before` / `after` | `(string &$route, array &$data, string &$output)` | `view/checkout/checkout/before` |
| `language/<route>/before` / `after` | `(string &$route, array &$data)` | |
| `config/<route>/before` / `after` | `(string &$route, array &$data)` | |

> **Quan trọng:** model methods được **proxy** — mọi public method của model đều bọc `before`/`after`. Vì vậy `model/checkout/cart/add` có thể bị intercept.

### 20.2. Extension discovery points (data-driven)

| Loại | Bảng | Config gate | Contract |
|---|---|---|---|
| `total` | `oc_extension` type=`total` | `total_<code>_status` | `getTotal(array &$totals, array &$taxes, float &$total): void`; optional `confirm(array $order_info, array $order_total): int`; optional `unconfirm(array $order_info): void` |
| `shipping` | `oc_extension` type=`shipping` | `shipping_<code>_status` | `getQuote(array $address): array` |
| `payment` | `oc_extension` type=`payment` | `payment_<code>_status` | `getMethods(array $address): array`; controller `index(): string`, `confirm(): void` |
| `fraud` | `oc_extension` type=`fraud` | `fraud_<code>_status` | `check(array $order_info): int` (trả `order_status_id` hoặc 0) |
| `captcha` | `oc_extension` type=`captcha` | `captcha_<code>_status` + `in_array('<page>', config_captcha_page)` | controller `index(): string`, `validate(): string` |
| `currency` | `oc_extension` type=`currency` | (cron/manual) | `editValueByCode` |

### 20.3. `extension_install` — autoloader registration

`startup/extension` chạy mỗi request:
```
FOR row IN SELECT * FROM oc_extension_install:
    ext = str_replace(['_','/'], ['','\\'], ucwords(row.code, '_/'))
    autoloader.register('Opencart\Catalog\Controller\Extension\<ext>', DIR_EXTENSION . row.code . '/catalog/controller/')
    autoloader.register('Opencart\Catalog\Model\Extension\<ext>',      DIR_EXTENSION . row.code . '/catalog/model/')
    autoloader.register('Opencart\System\Library\Extension\<ext>',     DIR_EXTENSION . row.code . '/system/library/')
    template.addPath('extension/' . row.code, DIR_EXTENSION . row.code . '/catalog/view/template/')
    language.addPath('extension/' . row.code, DIR_EXTENSION . row.code . '/catalog/language/')
    config.addPath('extension/' . row.code,   DIR_EXTENSION . row.code . '/system/config/')
```

### 20.4. `setting/startup` — startup actions

Bảng `oc_startup` (model `setting/startup`). `startup/startup` chạy tuần tự mọi action có prefix `catalog/` (prefix bị strip). Đây là điểm chèn logic khởi động của extension (ví dụ: đăng ký event, set config).

### 20.5. Hooks nghiệp vụ cụ thể trong domain

| Điểm chèn | Cách | Ứng dụng |
|---|---|---|
| Trước khi tạo order | `model/checkout/order/addOrder/before` | Validate bổ sung, gắn metadata |
| Sau khi tạo order | `model/checkout/order/addOrder/after` | Sync ERP, gửi webhook |
| Trước khi đổi status | `model/checkout/order/addHistory/before` | Chặn/hạ status |
| Sau khi đổi status | `model/checkout/order/addHistory/after` | Email, fulfillment |
| Thay đổi tổng tiền | total extension (`getTotal`) | Thêm dòng giảm giá/phí |
| Thay đổi quote ship | shipping extension (`getQuote`) | |
| Thêm phương thức thanh toán | payment extension (`getMethods`) | |
| Render confirm | `view/checkout/confirm/before` | Thêm block |
| Trước khi thêm vào giỏ | `controller/checkout/cart/add/before` | Chặn sản phẩm |
| Sau khi thêm vào giỏ | `controller/checkout/cart/add/after` | Analytics |
| Validate checkout | `controller/checkout/checkout/before` | Redirect theo điều kiện |

### 20.6. `config` cascade

`startup/setting` nạp **toàn bộ** `oc_setting` cho `config_store_id` vào `Config`. Key serialized (`serialized = 1`) được `json_decode`. Config có thể bị override bởi `config/<route>/before` event và bởi `config.addPath()` của extension.

---

## 21. Sai lệch / lỗi trong bản Alpha (phải quyết định khi rebuild)

| # | Vấn đề | Bằng chứng | Khuyến nghị |
|---|---|---|---|
| A1 | `checkout/cart.add` trả `totals` là **float**, không phải mảng | `$json['totals'] = $this->cart->getTotal();` | Trả mảng totals giống `checkout/cart.index` |
| A2 | `checkout/cart.index` không set `error_stock` / `error_minimum` dù template cần | `checkout/cart.html` dùng `{% if error_stock %}` | Thêm `error_stock` khi `!hasStock()`, `error_minimum` khi `!hasMinimum()` |
| A3 | `checkout/cart.list` được JS/PHP tham chiếu nhưng **không tồn tại** | `coupon.php`/`reward.php` `$data['list'] = url('checkout/cart.list')`; `cart.js` gọi | Thêm `list()` alias cho `index()` |
| A4 | `checkout/register.token` được JS gọi nhưng **không tồn tại** | `register.js` `ajax.get('action.php?route=checkout/register.token')` | Thêm `token()` trả `{token}` |
| A5 | `payment_method.js` POST tới `checkout/payment_method` (index) thay vì `.save` | `payment_method.js` | Sửa route |
| A6 | `confirm.js` POST tới `checkout/cart.add` (sai hoàn toàn) | `confirm.js` `handleSubmit` | Sửa thành payment ext confirm |
| A7 | `checkout/checkout.html` dùng custom elements, không dùng `{{ register }}` / `{{ payment_address }}`... mà PHP truyền vào | So sánh template vs controller | Chọn 1 mô hình: SSR (dùng `{{ register }}`) hoặc CSR (bỏ data PHP) |
| A8 | `checkout/confirm.html` dùng `currency_code`, controller set `currency` | Template vs controller | Thống nhất 1 key |
| A9 | `checkout/cart.html` dùng `product.product` (đơn giá) và `product.minimum` (message) | Template | Controller trả `price` và `minimum_status` → cần map |
| A10 | `common/cart.html` dùng filter `replace_first` trên `text_items`, controller đã `sprintf` sẵn | Template vs controller | Chọn 1 |
| A11 | `total/reward` **không có row** trong `oc_extension` seed | `install/opencart-en-gb.sql` | Thêm `('opencart','total','reward')` + config |
| A12 | `total/handling` và `total/low_order_fee` có row trong `extension` nhưng **không có** config `_status`/`_sort_order` seed | Seed | Thêm config hoặc bỏ row |
| A13 | `$price_status ?? $product['subscription']['price']` — `??` không bao giờ fallback | `checkout/cart.php`, `common/cart.php` | Dùng ternary |
| A14 | `cart.price` column là dead column | `system/library/cart/cart.php` không ghi/đọc | Bỏ khỏi schema |
| A15 | `total/tax` cộng `taxes` vào `$total` ngay cả khi `config_tax = 1` (inclusive) | `extension/opencart/catalog/model/total/tax.php` | **Cần xác minh nghiệp vụ.** Nếu `config_tax = 1`, `sub_total` đã gồm tax → cộng thêm là double-count. Kiểm tra bằng dữ liệu seed: `config_tax = 1`, `total_tax_status = 1`, `total_tax_sort_order = 5`. |
| A16 | `coupon::confirm` không check `status`/date của coupon | `getCouponByCode` chỉ `WHERE code AND status=1` — **có** check status nhưng **không** check date | Thêm date check |
| A17 | `credit` không có `unconfirm` → không hoàn tiền khi void order | `total/credit.php` | Thêm `unconfirm` |
| A18 | `register.save` dùng `$password` ngoài scope | `if ($post_info['account'])` block | Khởi tạo `$password = ''` trước |
| A19 | `checkout/cart.remove` dùng GET (CSRF) | `$this->request->get['key']` | Chuyển sang POST |
| A20 | Không có transaction trong order placement | `model/checkout/order.php` | Bọc transaction |
| A21 | Không re-check stock trong `addHistory` | `addHistory` | Thêm re-check + `FOR UPDATE` |
| A22 | `payment_method` không check `payment_<code>_status` | `confirm.index` | Thêm check |
| A23 | `shipping_method` không re-quote tại confirm | `confirm.index` | Thêm re-quote |
| A24 | `upload` không enforce `config_file_max_size` | `tool/upload.php` | Thêm check `$_FILES['file']['size']` |
| A25 | `upload` dùng client MIME | `$_FILES['file']['type']` | Dùng `finfo_file()` |
| A26 | `svg` trong `upload_type_allowed` | `system/config/default.php` | Cân nhắc XSS |
| A27 | `cart->update()` không touch `date_added` | `system/library/cart/cart.php` | Thêm `date_added = NOW()` |
| A28 | Không dedupe cart khi merge guest→customer | Cart ctor bước (2)(3) | Thêm merge logic |
| A29 | `array_filter` loại option value `"0"` | `checkout/cart/add` | Dùng filter tường minh |
| A30 | `option` JSON so sánh byte-exact | `cart->add` | Canonicalize trước khi hash |

---

## 22. Open questions (cần stakeholder xác nhận)

1. **`config_tax` inclusive + `total/tax`**: với seed mặc định (`config_tax = 1`), `sub_total` đã gồm tax, nhưng `total/tax` vẫn cộng `taxes` vào `$total`. Đây có phải double-count ngoài ý muốn? Hay `taxes` tại thời điểm đó chỉ là phần tax **ẩn** (không nằm trong giá) và cần cộng? → Cần test với dữ liệu thật.
2. **Reward total không được đăng ký**: đây là bug seed hay tính năng bị bỏ? Nếu bỏ, tại sao vẫn còn controller/model?
3. **Gift voucher**: xác nhận đã bị loại bỏ hoàn toàn khỏi 5.0.0.0 (không có schema, không có code). Store Credit là replacement chính thức?
4. **Cart merge không dedupe**: chấp nhận 2 dòng cùng sản phẩm sau login, hay cần merge số lượng?
5. **`product_total` theo `product_id` thay vì `master_id`**: với sản phẩm variant, tier discount và stock check tính riêng từng variant. Đúng ý đồ?
6. **Subscription price bỏ qua `option_price`**: nếu sản phẩm subscription có option tính phí, phí đó biến mất. Đúng ý đồ?
7. **`config_checkout_payment_address = 0`** (mặc định): payment extension không nhận địa chỉ. Có extension nào cần địa chỉ để tính phí không?
8. **Không có CSRF token** trên `checkout/cart.add/edit/remove`, `payment_method.save`, `shipping_method.save`. Có yêu cầu bảo mật nào cho rebuild không?
9. **`order_status_id = 0`** cho draft order: có cần dọn định kỳ không? Bao lâu?
10. **`checkout/failure` không clear cart / không unset `order_id`**: user retry sẽ tạo order mới hay dùng lại draft cũ? (Hiện tại: `order_id` bị unset bởi payment ext → tạo order mới.)
