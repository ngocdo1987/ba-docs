# BA SPEC — Vòng đời Đơn hàng, Thanh toán, Vận chuyển, Thuế, Tổng tiền, Subscription

> **Nguồn:** OpenCart 5.0.0.0 Alpha, base `/home/ubuntu/projects/ECOMMERCE/opencart/upload`
> **Phạm vi:** tạo đơn, lịch sử/trạng thái đơn, hoá đơn, email, extension payment/shipping/total, engine thuế, subscription billing, returns, downloads, customer transaction (credit ledger).
> **Đối tượng đọc:** team rebuild sang ngôn ngữ khác. Tài liệu này phải đủ để KHÔNG cần đọc lại PHP.
> **Quy ước:** mọi đường dẫn tính từ `upload/`. Số trong ngoặc `(file:line)` là vị trí code gốc. Tiền tệ luôn là `decimal(15,4)`; tỷ giá `decimal(15,8)`.

---

## 0. TÓM TẮT ĐIỀU HÀNH (Executive summary)

Hệ thống bán hàng của OpenCart 5 alpha có 5 trục nghiệp vụ độc lập nhưng liên kết lỏng:

1. **Order** là một *snapshot bất biến* (giá, địa chỉ, tiền tệ, ngôn ngữ, IP) được ghi bởi `catalog/model/checkout/order.php::addOrder()`. Không có validate, không transaction DB, không khoá.
2. **Trạng thái đơn** là một state machine *2 bit*: "thuộc tập `processing ∪ complete`" và "thuộc tập `complete`". Mọi side-effect (trừ kho, hoàn kho, tạo subscription, huỷ subscription, redeem coupon/reward/credit) được kích hoạt bởi việc **băng qua biên** của hai tập này — không phải bởi một status id cụ thể.
3. **Tổng tiền** là một pipeline extension (`total` type) sắp theo `sort_order` cấu hình, mỗi extension nhận con trỏ `&$totals, &$taxes, &$total` và tự mutate. Không có engine tính toán trung tâm.
4. **Thuế** là một cache `tax_class_id → tax_rate_id` được nạp theo 3 địa chỉ (store/payment/shipping) và theo customer group; tính theo `priority`, hỗ trợ `F` (fixed) và `P` (percent), **không làm tròn**.
5. **Subscription** là bản sao của order line + plan, được tạo khi đơn vào `complete`, và được "bill" bởi cron → task → tạo order mới. **Trong bản alpha này toàn bộ chuỗi billing bị lỗi/WIP** (xem §10.7 và §21).

Ba cảnh báo lớn nhất cho team rebuild:

- `addProduct()` ghi cột `order_product.reward` **không tồn tại trong schema** → INSERT sẽ fail trên MySQL strict mode. (§3.4)
- `order.custom_field`, `payment_custom_field`, `shipping_custom_field` **có trong schema nhưng `addOrder()` không ghi** → mất dữ liệu custom field. (§3.2)
- Reward points dùng bảng `customer_reward` **không tồn tại** và model `account/reward` **không tồn tại** → toàn bộ reward ledger là dead code. (§14.2)

---

## 1. ACTORS & ENTRY POINTS

### 1.1 Actors

| Actor | Mô tả | Xác thực |
|---|---|---|
| **Guest** | Khách chưa đăng nhập, checkout guest (`config_checkout_guest=1` mặc định) | session (`session_id`) |
| **Customer** | Khách đã đăng nhập | `customer_token` trong session + `account/login.validate` |
| **Payment gateway** | Extension payment (offline: cod/bank_transfer/cheque/free_checkout; gateway: do third-party cung cấp) | session + `payment_method.code` khớp |
| **Admin user** | Nhân viên back-office | `user_token` + `user->hasPermission()` |
| **Cron / Task runner** | Tiến trình nền (`oc_cron` → `oc_task`) | CLI hoặc cron secret |
| **Fraud extension** | `fraud` type extension, được gọi đồng bộ trong `addHistory()` | nội bộ |

### 1.2 Entry points (catalog)

| Route | Method | Auth | Mô tả |
|---|---|---|---|
| `checkout/checkout` | GET | guest/customer | Trang checkout, render tất cả block con |
| `checkout/confirm` / `checkout/confirm.confirm` | GET/POST | guest/customer | **Tạo order như side-effect của việc render** (§3.1) |
| `checkout/payment_method.getMethods` | POST(AJAX) | guest/customer | Liệt kê payment methods |
| `checkout/payment_method.save` | POST(AJAX) | guest/customer | Lưu `session.data.payment_method` |
| `checkout/payment_method.comment` | POST(AJAX) | guest/customer | Lưu comment + `editComment()` |
| `checkout/payment_method.agree` | POST(AJAX) | guest/customer | Lưu `session.data.agree` |
| `extension/opencart/checkout/shipping.quote` | POST(AJAX) | guest/customer | Ước tính phí ship theo postcode/country/zone |
| `extension/opencart/checkout/shipping.save` | POST(AJAX) | guest/customer | Lưu `session.data.shipping_method` |
| `extension/opencart/payment/<code>` | GET | guest/customer | Render form thanh toán (fragment) |
| `extension/opencart/payment/<code>.confirm` | POST(AJAX) | guest/customer | Xác nhận đặt hàng → trả `{redirect}` hoặc `{error}` |
| `checkout/success` | GET | guest/customer | Xoá cart + session order; KHÔNG đổi trạng thái |
| `checkout/failure` | GET | guest/customer | Trang báo lỗi thanh toán |
| `account/order` | GET | customer | Danh sách đơn (10/trang) |
| `account/order.info` | GET | customer | Chi tiết đơn + history + link return |
| `account/order.history` | GET | customer | Fragment history (phân trang 10) |
| `account/subscription` | GET | customer | Danh sách subscription |
| `account/subscription.info` | GET | customer | Chi tiết subscription |
| `account/subscription.cancel` | POST(AJAX) | customer | Huỷ subscription |
| `account/subscription.history` / `.order` | GET | customer | Fragment history / danh sách order con |
| `account/returns` | GET | customer | Danh sách return |
| `account/returns.add` | GET | customer | Form tạo return |
| `account/returns.save` | POST(AJAX) | customer | Tạo return (`return_token` CSRF) |
| `account/returns.info` | GET | customer | Chi tiết return |
| `account/returns.success` | GET | customer | Trang cảm ơn |
| `account/transaction` | GET | customer | Sổ credit (10/trang) |
| `account/download` | GET | customer | Danh sách download |
| `account/download.download` | GET | customer | Tải file (stream) |
| `extension/opencart/api/coupon` | POST | customer session | Áp coupon qua API nội bộ |
| `extension/opencart/api/reward` | POST | customer session | Áp reward points |
| `api/order`, `api/subscription` | POST | HMAC-SHA1 signature | **Route được whitelist nhưng controller KHÔNG tồn tại** (§21.9) |

### 1.3 Entry points (admin)

| Route | Auth | Mô tả |
|---|---|---|
| `sale/order` / `sale/order.list` | `access sale/order` | Danh sách đơn |
| `sale/order.info` | `access sale/order` | Form xem/sửa đơn (không có `save` trong alpha) |
| `sale/order.history` | `access sale/order` | Fragment history |
| `sale/order.invoice` | `access sale/order` | HTML invoice (in được) |
| `sale/order.createInvoiceNo` | `modify sale/order` | Sinh `invoice_no` |
| `sale/order.call` | `modify sale/order` | Bridge sang storefront `api/order` (hỏng — §21.9) |
| `sale/order.delete` | `modify sale/order` | Xoá đơn (void trước) |
| `sale/order.shipping` | `access sale/order` | Form tạo shipment |
| `sale/returns` / `.info` / `.addHistory` | `access|modify sale/returns` | Quản lý return |
| `sale/subscription` | `access sale/subscription` | Quản lý subscription |
| `cron/subscription` | cron | Sinh task billing |
| `task/admin/subscription` | task runner | Xử lý billing (WIP) |
| `task/system/mail` | task runner | Gửi email thật |

---

## 2. DATA MODEL

### 2.1 Bảng cốt lõi

**`order`** (60 cột) — snapshot đơn hàng:

```
order_id AI, subscription_id (0 = đơn thường), invoice_no int default 0, invoice_prefix varchar(26),
transaction_id varchar(100), store_id, store_name, store_url,
customer_id, customer_group_id, firstname, lastname, email, telephone, custom_field text,
payment_address_id, payment_firstname, payment_lastname, payment_company, payment_address_1..2,
payment_city, payment_postcode, payment_country, payment_country_id, payment_zone, payment_zone_id,
payment_address_format text, payment_custom_field text, payment_method text(JSON),
shipping_address_id, shipping_firstname..shipping_address_format, shipping_custom_field text,
shipping_method text(JSON),
comment text, total decimal(15,4), order_status_id int default 0,
language_id, language_code varchar(5), currency_id, currency_code varchar(3), currency_value decimal(15,8),
ip varchar(40), forwarded_ip varchar(40), user_agent varchar(255), accept_language varchar(255),
date_added, date_modified
```

**`order_product`**: `order_product_id AI, order_id, product_id, master_id, name, model, quantity int(4), price dec(15,4), total dec(15,4), tax dec(15,4)`
→ **KHÔNG có cột `reward`** (nhưng code có ghi — §21.1).

**`order_option`**: `order_option_id AI, order_id, order_product_id, product_option_id, product_option_value_id, name, value text, type varchar(32)`

**`order_total`**: `order_total_id AI, order_id, extension varchar(255), code varchar(32), title varchar(255), value dec(15,4), sort_order int(3)`

**`order_history`**: `order_history_id AI, order_id, order_status_id, notify tinyint(1), comment text, date_added`

**`order_subscription`** (dòng subscription *chờ* trong đơn): `order_subscription_id AI, order_product_id, order_id, product_id, quantity, subscription_plan_id, trial_price dec(10,4), trial_tax dec(15,4), trial_frequency enum, trial_cycle smallint, trial_duration smallint, trial_status tinyint, price dec(10,4), tax dec(15,4), frequency enum, cycle smallint, duration smallint`

**`subscription`** (subscription *sống*): `subscription_id AI, order_id, store_id, customer_id, payment_address_id, payment_method text(JSON), shipping_address_id, shipping_method text(JSON), subscription_plan_id, trial_price, trial_tax, trial_frequency, trial_cycle, trial_duration, trial_remaining, trial_status, price, tax, frequency, cycle, duration, remaining, date_next datetime, comment, subscription_status_id, language varchar(5), currency_code, currency_value, date_added, date_modified`

**`subscription_product`**: `subscription_product_id AI, subscription_id, order_id, order_product_id, product_id, name, model, quantity, trial_price, trial_tax, price, tax`
**`subscription_option`**: `subscription_option_id AI, subscription_id, subscription_product_id, product_option_id, product_option_value_id, name, value, type`
**`subscription_history`**: `subscription_history_id AI, subscription_id, subscription_status_id, notify, comment, date_added`
**`subscription_log`**: `subscription_log_id AI, subscription_id, code varchar(128), description text, status tinyint, date_added`
**`subscription_plan`**: `subscription_plan_id AI, trial_frequency enum, trial_duration int, trial_cycle int, trial_status tinyint, frequency enum, duration int, cycle int, status tinyint, sort_order int`
**`subscription_plan_description`**: `(subscription_plan_id, language_id) PK, name`
**`product_subscription`**: `(product_id, subscription_plan_id, customer_group_id) PK, trial_price dec(10,4), price dec(10,4)`

**`return`**: `return_id AI, order_id, customer_id, firstname, lastname, email, telephone, product_id, product varchar(255), model varchar(64), quantity int(4), opened tinyint(1), return_reason_id, return_action_id, return_status_id, comment text, date_ordered date, date_added, date_modified`
**`return_history`**: `return_history_id AI, return_id, return_status_id, notify tinyint(1), comment text, date_added`

**`customer_transaction`** (credit ledger): `customer_transaction_id AI, customer_id, order_id, description text, amount dec(15,4), date_added`
→ **Không có cột balance.** Balance = `SUM(amount)`.

**`download`**: `download_id AI, filename varchar(160), mask varchar(128), date_added`
**`download_report`**: `download_report_id AI, download_id, store_id, ip varchar(40), country varchar(2), date_added`

**`tax_class`**: `tax_class_id AI, title, description`
**`tax_rate`**: `tax_rate_id AI, geo_zone_id, name, rate dec(15,4), type char(1)` (`F`=fixed, `P`=percent)
**`tax_rate_to_customer_group`**: `(tax_rate_id, customer_group_id)`
**`tax_rule`**: `tax_rule_id AI, tax_class_id, tax_rate_id, based varchar(10) ('store'|'payment'|'shipping'), priority int(5) default 1`
**`geo_zone`**: `geo_zone_id AI, name, description`
**`zone_to_geo_zone`**: `zone_to_geo_zone_id AI, geo_zone_id, country_id, zone_id (0 = toàn quốc)`

**`coupon`**: `coupon_id AI, name, code varchar(20), type char(1) ('F'|'P'), discount dec(15,4), logged tinyint, shipping tinyint, total dec(15,4) (subtotal tối thiểu), date_start, date_end, uses_total, uses_customer, status, date_added`
**`coupon_history`**: `coupon_history_id AI, coupon_id, order_id, customer_id, amount dec(15,4), date_added`
**`coupon_product`**, **`coupon_category`**: phạm vi áp dụng.

**`setting`**: `setting_id AI, store_id, code varchar(128), key varchar(128), value mediumtext, serialized tinyint(1)`
**`extension`**: `extension_id AI, extension varchar(255) (vd 'opencart'), type varchar(32) ('payment'|'shipping'|'total'|'fraud'|...), code varchar(128)`
**`task`**: `task_id AI, code varchar(128), action varchar(255), args text(JSON), response text, status enum('pending','processing','paused','complete','failed'), date_added, date_modified`
**`cron`**: `cron_id AI, code, description, cycle varchar(12) ('minute'|'day'|'week'), action text, status tinyint, date_added, date_modified`

### 2.2 Bảng KHÔNG tồn tại (dù code tham chiếu)

| Tham chiếu trong code | Thực tế |
|---|---|
| `customer_reward` (`system/library/cart/customer.php::getRewardPoints()`) | **không có trong schema** |
| `catalog/model/account/reward.php` (`extension/opencart/catalog/model/total/reward.php`) | **file không tồn tại** |
| `voucher` / `voucher_theme` / `voucher_history` | **không có** → không có total extension `voucher`, không có khái niệm gift voucher trong 5.0 |
| `affiliate` / `customer_affiliate` / `commission` | **không có** → không có affiliate/commission trong 5.0 |
| `product_reward` | **không có** (nhưng `system/library/cart/cart.php:222` query nó → luôn trả 0 điểm) |
| `fraud_ip` | **không có** (nhưng `fraud/ip` query) |
| `api/order` controller | route whitelist nhưng **file không tồn tại** |

> **Kết luận cho rebuild:** bỏ reward points, voucher, affiliate khỏi MVP; hoặc thiết kế lại từ đầu (khuyến nghị: thiết kế lại, vì ledger reward trong 5.0 là dead code).

---

## 3. `addOrder()` — CONTRACT TẦNG SÂU

`catalog/model/checkout/order.php:85` — `public function addOrder(array $data): int`

### 3.1 Ai gọi & khi nào

| Caller | Thời điểm | Ghi chú |
|---|---|---|
| `catalog/controller/checkout/confirm.php::index()` | **Mỗi lần render block confirm** (side-effect của GET) | Nếu `session.order_id` chưa có → `addOrder()`. Nếu đã có và `order_status_id == 0` → `editOrder()`. Nếu đã có và status > 0 → không làm gì. |
| `admin/controller/task/admin/subscription.php::confirm()` | Billing cycle | `subscription_id` ≠ 0 |
| `admin/controller/sale/order.php::call()` → `api/order` | Admin tạo/sửa đơn | **controller không tồn tại** |

**Hệ quả quan trọng:** order được tạo **trước khi khách bấm "Confirm Order"**, ngay khi trang checkout render xong block confirm với đủ điều kiện. Đây là "draft order" với `order_status_id = 0`. Nó chỉ trở thành đơn thật khi payment extension gọi `addHistory()`.

### 3.2 Hợp đồng input — từng key

Không có validation nào. Không có `isset()` cho bất kỳ key nào ngoài `products`/`totals` (dùng `!empty()`). Key thiếu → PHP warning + giá trị NULL/0/rỗng.

| Key | Kiểu | Bắt buộc | Ánh xạ cột | Ghi chú |
|---|---|---|---|---|
| `subscription_id` | int | **có** (không default) | `subscription_id` | `(int)`. Đơn thường = 0. Đơn do billing sinh = id subscription. |
| `invoice_prefix` | string | **có** | `invoice_prefix` | Từ `config_invoice_prefix`, mặc định `INV-<YYYY>-00` |
| `store_id` | int | **có** | `store_id` | `config_store_id` |
| `store_name` | string | **có** | `store_name` | `config_name` |
| `store_url` | string | **có** | `store_url` | `config_url` |
| `customer_id` | int | **có** | `customer_id` | 0 = guest |
| `customer_group_id` | int | **có** | `customer_group_id` | từ `session.customer.customer_group_id` |
| `firstname`,`lastname` | string | **có** | cùng tên | từ `session.customer` |
| `email` | string | **có** | `email` | **không validate lại** |
| `telephone` | string | **có** | `telephone` | |
| `payment_address_id` | int | **có** | `payment_address_id` | 0 nếu `config_checkout_payment_address = 0` |
| `payment_firstname` … `payment_address_format` | string | **có** | cùng tên | Snapshot địa chỉ; **không** join lại bảng `address` khi đọc |
| `payment_method` | **array** | **có** | `payment_method` text | `json_encode()`. Array rỗng (`[]`) → chuỗi `''` (vì `[] ? ... : ''` là falsy). |
| `shipping_address_id` … `shipping_address_format` | | **có** | cùng tên | 0/rỗng nếu `!cart->hasShipping()` |
| `shipping_method` | **array** | **có** | `shipping_method` text | `json_encode()`; `[]` → `''` |
| `comment` | string | **có** | `comment` | từ `session.comment` |
| `total` | float | **có** | `total` | `(float)` grand total từ pipeline |
| `language_id` | int | **có** | `language_id` | `config_language_id` |
| `language_code` | string | **có** | `language_code` | `config_language` (vd `en-gb`) |
| `currency_id` | int | **có** | `currency_id` | `currency->getId(session.currency)` |
| `currency_code` | string | **có** | `currency_code` | `session.currency` |
| `currency_value` | float | **có** | `currency_value` | `currency->getValue(session.currency)` — hệ số từ currency gốc sang currency đơn |
| `ip` | string | **có** | `ip` | `oc_get_ip()` = `REMOTE_ADDR` |
| `forwarded_ip` | string | **có** | `forwarded_ip` | `HTTP_X_FORWARDED_FOR` → `HTTP_CLIENT_IP` → `''` |
| `user_agent` | string | **có** | `user_agent` | `HTTP_USER_AGENT` → `''` |
| `accept_language` | string | **có** | `accept_language` | `HTTP_ACCEPT_LANGUAGE` → `''` |
| `products` | array | không | (loop → `addProduct`) | |
| `totals` | array | không | (loop → `addTotal`) | |
| `custom_field` | — | — | **KHÔNG ĐƯỢC GHI** | cột tồn tại nhưng code bỏ qua |
| `payment_custom_field` | — | — | **KHÔNG ĐƯỢC GHI** | idem |
| `shipping_custom_field` | — | — | **KHÔNG ĐƯỢC GHI** | idem |
| `order_status_id` | — | — | **KHÔNG SET** → DB default `0` | |
| `invoice_no` | — | — | **KHÔNG SET** → DB default `0` | |
| `transaction_id` | — | — | **KHÔNG SET** | set sau bởi `editTransactionId()` |
| `date_added` / `date_modified` | — | — | `NOW()` | server time, không timezone-aware |

### 3.3 Câu lệnh INSERT (mô tả hình thức)

```
INSERT INTO `order` SET
  subscription_id = (int), invoice_prefix = escape, store_id = (int), store_name = escape, store_url = escape,
  customer_id = (int), customer_group_id = (int), firstname, lastname, email, telephone,
  payment_address_id = (int), payment_firstname, ..., payment_address_format,
  payment_method = escape(json_encode(array) ?: ''),
  shipping_address_id = (int), ..., shipping_address_format,
  shipping_method = escape(json_encode(array) ?: ''),
  comment, total = (float),
  language_id = (int), language_code, currency_id = (int), currency_code, currency_value = (float),
  ip, forwarded_ip, user_agent, accept_language,
  date_added = NOW(), date_modified = NOW()
```
`order_id = $this->db->getLastId()`.

**Không có `BEGIN/COMMIT`.** Nếu `addProduct()` fail (xem §21.1) thì `order` đã được insert và **không rollback** → đơn mồ côi.

### 3.4 Ghi bảng con — `addProduct()`

`catalog/model/checkout/order.php:396`

```
INSERT INTO `order_product` SET
  order_id = (int), product_id = <RAW>, master_id = <RAW>, name = escape, model = escape,
  quantity = (int), price = (float), total = (float), tax = (float), reward = (int)
```
- `product_id` và `master_id` **không được cast `(int)`** → SQL injection vector nếu dữ liệu không tin cậy; ở luồng hiện tại dữ liệu đến từ cart nên an toàn về giá trị nhưng vẫn là lỗi kiểu.
- **`reward` column không tồn tại** → `SQLSTATE[42S22] Unknown column 'reward'` trên MySQL strict; trên MySQL non-strict sẽ warning và insert thành công (cột bị bỏ). **Rebuild: bỏ cột `reward` khỏi INSERT hoặc thêm cột.**
- Sau insert: `order_product_id = getLastId()`.
- Nếu `data.option` không rỗng → loop `addOption(order_id, order_product_id, option)`:
  `INSERT order_option SET order_id, order_product_id, product_option_id, product_option_value_id, name, value, type`
- Nếu `data.subscription` không rỗng → `addSubscription(order_id, order_product_id, $data['subscription'] + ['quantity' => $data['quantity']])`:
  `INSERT order_subscription SET order_product_id, order_id, product_id, subscription_plan_id, trial_price, trial_tax, trial_frequency, trial_cycle, trial_duration, trial_status, price, tax, frequency, cycle, duration`
  → **không ghi `quantity`** vào `order_subscription` (cột có, default 1) dù đã merge vào array. Đây là bug nhỏ: số lượng subscription luôn = 1.

### 3.5 Ghi bảng con — `addTotal()`

`catalog/model/checkout/order.php:702`
```
INSERT INTO `order_total` SET order_id=(int), extension=escape, code=escape, title=escape, value=(float), sort_order=(int)
```
Input `totals[]` đến từ chính output pipeline `model_checkout_cart->getTotals()` → mỗi phần tử có đúng 5 key `extension, code, title, value, sort_order`.

### 3.6 `editOrder()` — dùng khi khách quay lại checkout

`catalog/model/checkout/order.php:182`
1. `addHistory(order_id, config_void_status_id)` — **void đơn trước** (side-effect: nếu đơn đang ở processing/complete thì hoàn kho + unconfirm coupon/reward/credit).
2. `getOrder()` để merge: mọi key trong order hiện tại mà `$data` chưa có → copy sang `$data`.
3. `UPDATE order SET ...` tất cả cột trừ `order_status_id`, `invoice_no`, `transaction_id`, `custom_field*`, `ip`, `forwarded_ip`, `user_agent`, `accept_language`, `language_*`, `currency_*`, `date_added` (các cột này KHÔNG có trong câu UPDATE → giữ nguyên giá trị cũ).
4. `deleteProducts(order_id)` (xoá `order_product`, `order_option`, `order_subscription`) → re-insert từ `data.products`.
5. `deleteTotals(order_id)` → re-insert từ `data.totals`.

**Không** reset `order_status_id` về 0 sau void — nó thành `config_void_status_id` (16). Vì vậy `confirm.php` chỉ gọi `editOrder()` khi `order_info['order_status_id']` **== 0**; sau lần void đầu tiên, các lần render confirm tiếp theo sẽ **không cập nhật** order nữa (bug logic: giỏ hàng thay đổi nhưng đơn draft giữ giá cũ).

### 3.7 `deleteOrder()`

`catalog/model/checkout/order.php:~290`
1. `addHistory(order_id, config_void_status_id)` (restock nếu cần).
2. `DELETE FROM order WHERE order_id`.
3. `deleteProducts()` → `order_product`, `order_option`, `order_subscription`.
4. `deleteTotals()`, `deleteHistories()`.
5. `model_account_transaction->deleteTransactionsByOrderId(order_id)` → xoá `customer_transaction` với `amount < 0` của đơn.

### 3.8 `getOrder()` — shape trả về

`SELECT *, (SELECT os.name FROM order_status os WHERE os.order_status_id = o.order_status_id AND os.language_id = o.language_id) AS order_status`

Bổ sung:
- `payment_iso_code_2`, `payment_iso_code_3`, `payment_zone_code`
- `shipping_iso_code_2`, `shipping_iso_code_3`, `shipping_zone_code`
- `payment_method`, `shipping_method` → **decode JSON thành array** (`json_decode(..., true)`)
- `products` = `getProducts(order_id)` (mọi cột `order_product`)
- `totals` = `getTotals(order_id)` ORDER BY `sort_order ASC`

Nếu không tìm thấy → `[]`.

### 3.9 Invoice number generation

**Không xảy ra trong `addOrder()`.** `invoice_no` = 0 khi tạo đơn.

`admin/model/sale/order.php::createInvoiceNo(order_id): string`
```
if order exists AND order.invoice_no == 0:
    max_no = SELECT MAX(invoice_no) FROM order WHERE invoice_prefix = order.invoice_prefix
    invoice_no = max_no ? max_no + 1 : 1
    UPDATE order SET invoice_no = invoice_no, invoice_prefix = invoice_prefix WHERE order_id
    return invoice_prefix . invoice_no
else return ''
```
- Đánh số **độc lập theo từng `invoice_prefix`** (mỗi prefix có dãy 1..N riêng).
- Prefix mặc định: `INV-<năm>-00` (seed `config_invoice_prefix = CONCAT('INV-', YEAR(CURDATE()), '-00')`). Vì prefix đã chứa `-00`, số hoá đơn thực tế là `INV-2025-001`, `INV-2025-002`…
- Không có khoá/transaction → **race condition**: 2 admin bấm đồng thời có thể sinh trùng `invoice_no` (không có UNIQUE index).
- Admin controller `sale/order.createInvoiceNo` chặn nếu `invoice_no` đã có → `error_invoice_no = 'Warning: Invoice No. has already been created!'`.
- Hiển thị: `invoice_prefix . invoice_no` (catalog `account/order.info`, admin invoice).
- **Không có PDF.** Invoice là HTML (`admin/controller/sale/order.php::invoice()` render template `sale/order_invoice`), in qua browser.

### 3.10 Stock decrement rule

**Không trừ kho trong `addOrder()`.** Trừ kho xảy ra trong `addHistory()` khi đơn **băng qua** biên vào tập `processing ∪ complete` (§4.3).

Câu lệnh:
```sql
UPDATE product SET quantity = (quantity - {qty}) WHERE product_id = {product_id} AND subtract = '1'
UPDATE product SET quantity = (quantity - {qty}) WHERE product_id = {master_id} AND subtract = '1'   -- nếu master_id != 0
UPDATE product_option_value SET quantity = (quantity - {qty}) WHERE product_option_value_id = {id} AND subtract = '1'  -- cho mỗi option
```
- Chỉ trừ khi `product.subtract = 1`. Sản phẩm `subtract = 0` (dịch vụ, download) không bị trừ.
- Không kiểm tra tồn kho trước khi trừ → **quantity có thể âm**.
- Không có `WHERE quantity >= qty` → không chống oversell.
- Variant (`master_id != 0`) bị trừ **cả** product con **và** product master.

### 3.11 Reward points

- `order_product.reward` được ghi (nhưng cột không tồn tại — §21.1).
- `cart` tính `reward` = `product_reward.points * quantity`, nhưng bảng `product_reward` không tồn tại → luôn 0.
- Không có cột `order.reward`, không có ledger reward.
- **Không có cộng điểm khi đơn complete** trong code hiện tại (OpenCart 3 có, 5.0 alpha đã bỏ).

### 3.12 Coupon / voucher / reward ledger writes

| Total code | `confirm()` (khi vào processing/complete) | `unconfirm()` (khi ra khỏi) |
|---|---|---|
| `coupon` | Parse mã từ `title` giữa `(` và `)`; `getCouponByCode()`; check `uses_total` (tổng `coupon_history` của coupon) và `uses_customer` (theo customer); nếu OK → `INSERT coupon_history (coupon_id, order_id, customer_id, amount=order_total.value)`; nếu fail → return `config_fraud_status_id` | `DELETE coupon_history WHERE order_id` |
| `reward` | Parse points từ `title` giữa `(` `)`; nếu `customer_id` và `SUM(points) >= points` → `addReward(...)`; else return `config_fraud_status_id` | `deleteRewardByOrderId(order_id)` — **model không tồn tại** |
| `credit` | Nếu `customer_id` → `addTransaction(customer_id, order_id, "Order ID: #N", order_total.value)` với `value` **âm** → giảm balance | `deleteTransactionByOrderId(order_id)` (chỉ xoá `amount < 0`) |
| `voucher` | **không tồn tại** | — |
| `klarna_fee` | **không tồn tại** trong bản alpha | — |

### 3.13 Affiliate / commission

**Không có.** Không có bảng, không có cột, không có total extension. (Template `mail/affiliate*.twig` còn sót nhưng không có controller/model.)

### 3.14 Address snapshotting

- Địa chỉ được **copy nguyên văn** vào `order.payment_*` / `order.shipping_*` tại thời điểm tạo đơn, kèm `*_address_format` (template hiển thị của quốc gia) và `*_custom_field` (không được ghi — bug).
- Khi đọc, `getOrder()` **chỉ** join `country`/`zone` để lấy `iso_code_2/3` và `zone_code`; **không** đọc lại bảng `address`.
- Nếu địa chỉ khách bị sửa/xoá sau đó → đơn vẫn giữ snapshot.
- `config_checkout_payment_address = 0` (mặc định) → `payment_*` toàn bộ rỗng/0; địa chỉ thanh toán = địa chỉ giao hàng (fallback trong `checkout/payment_method.getMethods`).

### 3.15 Currency / language capture

- `language_id`, `language_code` từ `config` của storefront tại thời điểm đặt → **email sau này dùng language này**, không dùng language hiện tại của khách.
- `currency_id`, `currency_code`, `currency_value` từ session currency.
- `order_total.value` và `order.total` lưu **theo currency của đơn** (không quy đổi về currency gốc).
- `currency_value` = `currency.value` (hệ số so với currency gốc của store) → dùng để format: `currency->format(amount, currency_code, currency_value)`.
- **Không có** cột currency riêng cho từng dòng `order_total`; mọi dòng dùng chung currency của order.

### 3.16 IP / forwarded IP / user agent

| Cột | Nguồn | Độ dài |
|---|---|---|
| `ip` | `oc_get_ip()` → `$_SERVER['REMOTE_ADDR']` | 40 (IPv6 OK) |
| `forwarded_ip` | `HTTP_X_FORWARDED_FOR` → `HTTP_CLIENT_IP` → `''` (không parse danh sách, lấy nguyên chuỗi) | 40 |
| `user_agent` | `HTTP_USER_AGENT` → `''` | 255 (cắt bởi DB) |
| `accept_language` | `HTTP_ACCEPT_LANGUAGE` → `''` | 255 |

Dùng cho fraud check (`fraud/ip` so `order.ip` / `customer_ip` với bảng `fraud_ip`).

### 3.17 `date_added`

`NOW()` của MySQL server. Không có timezone conversion, không có UTC. `date_modified` cũng `NOW()` lúc tạo; chỉ được update bởi `editOrder()`.

---

## 4. `addOrderHistory()` — CONTRACT TẦNG SÂU

`catalog/model/checkout/order.php:769`
`public function addHistory(int $order_id, int $order_status_id, string $comment = '', bool $notify = false, bool $override = false): int`

Trả về `order_history_id` (0 nếu order không tồn tại).

### 4.1 Tham số

| Tham số | Ý nghĩa |
|---|---|
| `order_id` | đơn cần đổi trạng thái |
| `order_status_id` | trạng thái **đích** (có thể bị override bởi fraud) |
| `comment` | ghi vào `order_history.comment` (raw HTML, không strip — chỉ return mail mới `strip_tags`) |
| `notify` | `1` → gửi email cập nhật cho khách (chỉ khi đơn **đã có** status trước đó) |
| `override` | `true` → **bỏ qua fraud check** (dùng cho admin/system) |

### 4.2 Luồng đầy đủ (14 bước)

```
1. order_info = getOrder(order_id); nếu rỗng → return 0 (không ghi gì)
2. customer_info = model_account_customer->getCustomer(order_info.customer_id)
   safe = customer_info && customer_info.safe
3. FRAUD: nếu !safe && !override && order_status_id ∈ (processing_status ∪ complete_status):
     for each extension type='fraud' có config fraud_<code>_status:
        model = extension/<extension>/fraud/<code>
        if method check tồn tại:
           fraud_status_id = check(order_info)
           if fraud_status_id → order_status_id = fraud_status_id
4. order_products      = getProducts(order_id)
   order_subscriptions = getSubscriptions(order_id)   -- JOIN order_subscription + order_product
   order_totals        = getTotals(order_id)          -- ORDER BY sort_order
5. TRANSITION A (vào fulfillment):
   if old_status ∉ (processing ∪ complete) AND new_status ∈ (processing ∪ complete):
      5a. for each order_total: model extension/<ext>/total/<code>
            if method confirm tồn tại:
               fraud_status_id = confirm(order_info, order_total)
               if fraud_status_id → order_status_id = fraud_status_id
      5b. for each order_product:
            UPDATE product SET quantity = quantity - qty WHERE product_id AND subtract=1
            if master_id: UPDATE product ... WHERE product_id = master_id AND subtract=1
            for each order_option: UPDATE product_option_value SET quantity = quantity - qty
                                   WHERE product_option_value_id AND subtract=1
6. TRANSITION B (vào complete):
   if old_status ∉ complete AND new_status ∈ complete:
      6a. group order_subscriptions by subscription_plan_id
      6b. for each group:
            subscription_data = {
              trial_price = Σ trial_price, trial_tax = Σ trial_tax,
              price = Σ price, tax = Σ tax,
              subscription_product = [ {option, trial_price, trial_tax, price, tax} + order_subscription ],
              language = order_info.language_code,
              currency_code = order_info.currency_code,
              currency_value = order_info.currency_value
            } + order_info + order_subscription
      6c. subscription_info = getProductByOrderProductId(order_id, order_subscription.order_product_id)
          if !exists → subscription_id = addSubscription(subscription_data)
          else        → editSubscription(subscription_info.subscription_id, subscription_data)
      6d. addHistory(subscription_id, config_subscription_active_status_id)
7. TRANSITION C (ra khỏi fulfillment):
   if old_status ∈ (processing ∪ complete) AND new_status ∉ (processing ∪ complete):
      7a. restock: UPDATE product SET quantity = quantity + qty WHERE ... AND subtract=1
          (product, master product, product_option_value)
      7b. for each order_total: if method unconfirm tồn tại → unconfirm(order_info)
8. TRANSITION D (ra khỏi complete):
   if old_status ∈ complete AND new_status ∉ complete:
      for each order_product:
         subscription_info = getProductByOrderProductId(order_id, order_product_id)
         if exists → addHistory(subscription_id, config_subscription_suspended_status_id)
9. editOrderStatusId(order_id, order_status_id)     -- ghi status (có thể đã bị fraud override)
10. INSERT order_history SET order_id, order_status_id, notify=(int), comment=escape, date_added=NOW()
11. order_history_id = getLastId()
12. cache->delete('product')
13. return order_history_id
```

### 4.3 Quy tắc chuyển trạng thái (chính xác)

Định nghĩa:
- `P = config_processing_status` (seed `["5","1","2","12","3"]`)
- `C = config_complete_status` (seed `["5","3"]`)
- `F = P ∪ C` = `{5,3,1,2,12}` (seed)

| Điều kiện | Hành động |
|---|---|
| `old ∉ F` **và** `new ∈ F` | redeem coupon/reward/credit + **trừ kho** |
| `old ∉ C` **và** `new ∈ C` | **tạo/cập nhật subscription** + set active |
| `old ∈ F` **và** `new ∉ F` | **hoàn kho** + unconfirm |
| `old ∈ C` **và** `new ∉ C` | **suspend subscription** |
| Khác | chỉ ghi history + update status |

**Không có bảng transition được phép.** Bất kỳ status → bất kỳ status đều được chấp nhận. Không có guard "không thể từ Canceled sang Complete".

**Chú ý chồng lấn:** seed có `5` (Complete) trong **cả** `P` và `C`; `3` (Shipped) cũng trong cả hai. Vì vậy:
- `Processing(2) → Complete(5)`: `old=2 ∈ F`, `new=5 ∈ F` → **KHÔNG trừ kho lần nữa** (đúng), `old=2 ∉ C`, `new=5 ∈ C` → tạo subscription (đúng).
- `Pending(1) → Complete(5)`: `old=1 ∈ F` (vì 1 nằm trong P seed), `new=5 ∈ F` → **KHÔNG trừ kho!** Đây là bug nghiêm trọng của seed: đơn Pending → Complete **không trừ kho**. Rebuild phải quyết định: hoặc bỏ 1/5 khỏi `P`, hoặc kiểm tra "đã từng trừ kho" bằng cờ riêng.

### 4.4 Stock restore on cancel/refund

Không có status cụ thể nào là "cancel/refund". Việc hoàn kho phụ thuộc **hoàn toàn** vào việc status đích **không** thuộc `F`. Với seed:
- `2 (Processing) → 7 (Canceled)`: `7 ∉ F` → hoàn kho ✔
- `2 → 11 (Refunded)`: `11 ∉ F` → hoàn kho ✔
- `2 → 16 (Voided)`: `16 ∉ F` → hoàn kho ✔
- `2 → 10 (Failed)`: `10 ∉ F` → hoàn kho ✔
- `2 → 8 (Denied)`: `8 ∉ F` → hoàn kho ✔
- `2 → 9 (Canceled Reversal)`: `9 ∉ F` → hoàn kho ✔
- `2 → 13 (Chargeback)`: `13 ∉ F` → hoàn kho ✔
- `2 → 14 (Expired)`: `14 ∉ F` → hoàn kho ✔
- `2 → 15 (Processed)`: `15 ∉ F` → hoàn kho ✔ (có thể không mong muốn)

### 4.5 Notify email trigger

`addHistory()` **không gửi email**. Email được gửi bởi **event listener** `catalog/model/checkout/order.addHistory/before` (seed `oc_event` code `mail.order` → action `mail/order`, và `mail.order.alert` → `mail/order.alert`).

Vì là `before` hook, listener đọc `getOrder()` và thấy **status CŨ** (chưa update). Logic (`catalog/controller/mail/order.php::index`):

```
if old_status == 0 AND new_status != 0:
    add(order_info, new_status, comment, notify)        → email HTML "đơn hàng mới" (mail/order_add)
if old_status != 0 AND new_status != 0 AND notify:
    history(order_info, new_status, comment, notify)    → email "cập nhật đơn" (mail/order_edit)
```

**Hệ quả:**
- Lần chuyển trạng thái **đầu tiên** (0 → bất kỳ) **luôn** gửi email xác nhận đơn, **bất kể `notify = 0`**. Đây là hành vi có chủ đích.
- Các lần sau chỉ gửi khi `notify = 1`.
- Transition từ status khác về 0 (không xảy ra trong thực tế) không gửi gì.

`mail/order.alert` (`catalog/controller/mail/order.php::alert`): chỉ khi `old_status == 0 && new_status != 0 && 'order' ∈ config_mail_alert` → gửi email cảnh báo cho `config_email` + mọi email hợp lệ trong `config_mail_alert_email` (comma-separated).

### 4.6 Comment

- Lưu **nguyên văn** vào `order_history.comment` (không `strip_tags`, không escape HTML ngoài `db->escape`).
- Hiển thị:
  - Customer (`account/order.getHistory`): chỉ hiện comment nếu `notify = 1` (`'comment' => $result['notify'] ? nl2br($result['comment']) : ''`).
  - Admin (`sale/order.getHistory`): luôn hiện `nl2br(comment)`.
- Email `order_history`: `strip_tags(comment)`.
- Email `order_add` (đơn mới): dùng `order.comment` (comment của đơn), **không** dùng `order_history.comment`.

### 4.7 Order status notification template

| Sự kiện | Template | Language file | Subject |
|---|---|---|---|
| Đơn mới (0 → X) | `catalog/view/template/mail/order_add.twig` | `catalog/language/<code>/mail/order_add.php` | `mail_text_subject = '%s - Order %s'` (store, order_id) |
| Cập nhật (X → Y, notify) | `catalog/view/template/mail/order_history.twig` | `catalog/language/<code>/mail/order_edit.php` | `mail_text_subject = '%s - Order Update %s'` |
| Cảnh báo admin (0 → X) | `catalog/view/template/mail/order_alert.twig` | `catalog/language/<code>/mail/order_alert.php` | `text_subject = '%s - New Order %s'` |

### 4.8 Return handling trong addHistory

**Không có.** `addHistory()` không chạm bảng `return`. Return có luồng riêng (§11).

### 4.9 Ai được set status?

| Actor | Cách | `override` |
|---|---|---|
| Payment extension `confirm()` | `addHistory(order_id, payment_<code>_order_status_id)` | `false` |
| Payment gateway callback (extension tự viết) | thường `addHistory(order_id, <status>, comment, notify)` | tuỳ extension |
| Admin | qua `api/order` bridge (hỏng) hoặc `sale/order` — **không có endpoint save trong alpha** | `false` |
| Fraud extension | override `order_status_id` bên trong `addHistory` | — |
| Total extension `confirm()` | override `order_status_id` = `config_fraud_status_id` | — |
| Billing task | `addOrder()` + `addHistory()` | — |
| System (`editOrder`, `deleteOrder`) | `addHistory(order_id, config_void_status_id)` | `false` |

> **Lưu ý rebuild:** trong alpha **không có** màn hình admin đổi trạng thái đơn (không có `sale/order.save` / `sale/order.addHistory`). Chỉ có `sale/order.info` (read-only form) + `sale/order.call` (bridge tới `api/order` không tồn tại). Đây là tính năng **chưa hoàn thiện**; rebuild cần tự thiết kế endpoint admin.

---

## 5. ORDER STATUS STATE MACHINE

### 5.1 Danh mục trạng thái (seed `install/opencart-en-gb.sql:1987`)

| id | Tên | Ghi chú |
|---|---|---|
| 1 | Pending | `config_order_status_id` mặc định; nằm trong `processing_status` seed |
| 2 | Processing | |
| 3 | Shipped | nằm trong **cả** `processing_status` và `complete_status` |
| 5 | Complete | nằm trong **cả** `processing_status` và `complete_status` |
| 7 | Canceled | `config_failed_status_id` seed = 7 (đặt tên sai — dùng làm "failed") |
| 8 | Denied | `config_fraud_status_id` |
| 9 | Canceled Reversal | |
| 10 | Failed | |
| 11 | Refunded | |
| 12 | Reversed | nằm trong `processing_status` seed |
| 13 | Chargeback | |
| 14 | Expired | |
| 15 | Processed | |
| 16 | Voided | `config_void_status_id` |

**Không có** id 4 và 6 trong seed (khoảng trống lịch sử).

### 5.2 Cấu hình liên quan

| Key | Seed | Ý nghĩa |
|---|---|---|
| `config_order_status_id` | `1` | status mặc định khi admin tạo đơn mới (KHÔNG dùng trong `addOrder`) |
| `config_processing_status` | `["5","1","2","12","3"]` | tập "đang xử lý" (serialized JSON, đọc bằng `(array)`) |
| `config_complete_status` | `["5","3"]` | tập "hoàn tất" |
| `config_void_status_id` | `16` | status khi void/xoá/sửa đơn |
| `config_fraud_status_id` | `8` | status khi fraud/coupon/reward fail |
| `config_failed_status_id` | `7` | status "failed" (dùng cho payment fail) |
| `config_stock_checkout` | `0` | cho phép checkout khi hết hàng |

### 5.3 State machine (dạng 2 bit)

```mermaid
stateDiagram-v2
    [*] --> Draft: addOrder() (order_status_id = 0)
    Draft --> AnyStatus: addHistory() lần đầu
    state "Ngoài F (không thuộc processing∪complete)" as OUT
    state "Trong F \\ C (chỉ processing)" as INF
    state "Trong C (complete)" as COMP

    Draft --> OUT: new ∉ F
    Draft --> INF: new ∈ F \\ C
    Draft --> COMP: new ∈ C

    OUT --> INF: new ∈ F \\ C<br/>+redeem +trừ kho
    OUT --> COMP: new ∈ C<br/>+redeem +trừ kho +tạo subscription
    INF --> COMP: new ∈ C<br/>+tạo subscription
    COMP --> INF: new ∈ F \\ C<br/>+suspend subscription
    COMP --> OUT: new ∉ F<br/>+hoàn kho +unconfirm +suspend subscription
    INF --> OUT: new ∉ F<br/>+hoàn kho +unconfirm
    INF --> INF: new ∈ F \\ C (chỉ ghi history)
    COMP --> COMP: new ∈ C (chỉ ghi history)
    OUT --> OUT: new ∉ F (chỉ ghi history)
```

### 5.4 Transition matrix (seed config)

`old` = dòng, `new` = cột. Ký hiệu: `S`=trừ kho, `R`=hoàn kho, `C`=redeem, `U`=unconfirm, `SUB`=tạo subscription, `SUS`=suspend.

| old \ new | 1 Pending | 2 Proc | 3 Ship | 5 Compl | 7 Cancel | 8 Denied | 11 Refund | 16 Void |
|---|---|---|---|---|---|---|---|---|
| **0 Draft** | S C | S C | S C **SUB** | S C **SUB** | — | — | — | — |
| **1 Pending** | — | — | **SUB** | **SUB** | R U | R U | R U | R U |
| **2 Processing** | — | — | **SUB** | **SUB** | R U | R U | R U | R U |
| **3 Shipped** | — | — | — | — | R U **SUS** | R U **SUS** | R U **SUS** | R U **SUS** |
| **5 Complete** | R U **SUS** | R U **SUS** | — | — | R U **SUS** | R U **SUS** | R U **SUS** | R U **SUS** |
| **7 Cancel** | S C | S C | S C **SUB** | S C **SUB** | — | — | — | — |

> Bảng này cho thấy rủi ro lớn nhất: **Pending → Pending** không làm gì (đúng), nhưng **Cancel → Processing** sẽ **trừ kho lần nữa** dù trước đó đã hoàn kho — dẫn tới trừ 2 lần nếu Cancel → Proc → Cancel. Không có idempotency.

### 5.5 Ai được set?

| Actor | Được set status nào | Ghi chú |
|---|---|---|
| Payment extension | `payment_<code>_order_status_id` (cấu hình) | thường 1 (Pending) |
| Payment gateway callback | bất kỳ | tự do, không guard |
| Admin | bất kỳ (qua bridge — hỏng) | `override` nên `true` |
| Fraud extension | `fraud_<code>_order_status_id` | override trong addHistory |
| Total extension | `config_fraud_status_id` | khi coupon/reward fail |
| System | `config_void_status_id` | edit/delete |
| Cron billing | bất kỳ | |

---

## 6. ORDER TOTALS — PIPELINE EXTENSION

### 6.1 Cơ chế

`catalog/model/checkout/cart.php:100` — `getTotals(array &$totals, array &$taxes, float &$total): void`

```php
$results = model_setting_extension->getExtensionsByType('total');   // SELECT * FROM extension WHERE type='total'
sort $results by config('total_' . code . '_sort_order') ASC
foreach ($results as $result):
    if config('total_' . code . '_status'):
        model = extension/<extension>/total/<code>
        (model->getTotal)($totals, $taxes, $total)     // pass-by-ref
sort $totals by $totals[i]['sort_order'] ASC
```

- **Hai lần sort:** lần 1 theo config để quyết định **thứ tự thực thi** (quan trọng vì `$total` là accumulator), lần 2 theo `sort_order` trả về để **hiển thị**.
- Extension không active (`_status = 0`) bị bỏ qua hoàn toàn.
- Extension không có trong bảng `extension` không bao giờ chạy (kể cả có config).
- `$taxes` là map `tax_rate_id → amount`, được các total `shipping`, `handling`, `low_order_fee` **cộng thêm**, và `coupon`, `reward` **trừ bớt**.

### 6.2 Danh mục total code

| code | extension | sort seed | status seed | Công thức | Dấu | Nguồn |
|---|---|---|---|---|---|---|
| `sub_total` | opencart | 1 | 1 | `cart->getSubTotal()` = Σ `product.total` (giá **chưa thuế**, đã gồm option, đã gồm product discount) | + | `extension/opencart/catalog/model/total/sub_total.php` |
| `shipping` | opencart | 3 | 1 | `session.shipping_method.cost`; đồng thời cộng tax của cost vào `$taxes[tax_rate_id]` | + | `total/shipping.php` |
| `coupon` | opencart | 4 | 1 | xem §6.3 | − | `total/coupon.php` |
| `tax` | opencart | 5 | 1 | với mỗi `tax_rate_id` có `$taxes[id] > 0`: thêm 1 dòng `title = tax_rate.name`, `value = $taxes[id]` | + | `total/tax.php` |
| `credit` | opencart | 7 | 1 | `min(customer.getBalance(), $total)` | − | `total/credit.php` |
| `total` | opencart | 9 | 1 | **chỉ ghi lại** `$total` hiện tại (không mutate) | = | `total/total.php` |
| `handling` | opencart | **null→0** | **null→0** | nếu `sub_total > total_handling_total` **và** `sub_total > 0`: `+ total_handling_fee`; cộng tax của fee vào `$taxes` | + | `total/handling.php` |
| `low_order_fee` | opencart | **null→0** | **null→0** | nếu `sub_total` truthy **và** `sub_total < total_low_order_fee_total`: `+ total_low_order_fee_fee`; cộng tax | + | `total/low_order_fee.php` |
| `reward` | opencart | **null→0** | **null→0** | xem §6.4 | − | `total/reward.php` |
| `voucher` | — | — | — | **không tồn tại** | — | — |
| `klarna_fee` | — | — | — | **không tồn tại** | — | — |

> **Seed thiếu** `total_handling_*`, `total_low_order_fee_*`, `total_reward_*` → `config->get()` trả `null` → `(int)null = 0` → `sort_order = 0` → **chạy TRƯỚC `sub_total`** nếu status được bật. Đây là bẫy cấu hình: bật `handling` mà không set `sort_order` sẽ khiến dòng `handling` xuất hiện **trước** `sub_total` trong danh sách hiển thị. Giá trị tính toán vẫn đúng vì `handling`/`low_order_fee` đọc trực tiếp `cart->getSubTotal()` chứ không dùng `$total`; chỉ thứ tự hiển thị sai.
> `total_reward_status` không có trong seed → **reward luôn tắt** trên store mới.
> `total_shipping_estimator` (seed `1`) chỉ điều khiển widget ước tính phí ship ở giỏ hàng, không ảnh hưởng pipeline.

### 6.3 Coupon — công thức chi tiết

```
if session.coupon tồn tại:
  coupon_info = marketing/coupon->getCoupon(code)      -- validate date, total, uses, logged, product/category scope
  if coupon_info:
    sub_total = coupon_info.product ? Σ product.total của product ∈ coupon_info.product : cart->getSubTotal()
    if type == 'F': coupon_info.discount = min(discount, sub_total)     -- cap fixed discount
    discount_total = 0
    for each cart product:
       status = coupon_info.product ? (product.product_id ∈ coupon_info.product) : true
       if status:
          if type=='F' && sub_total: discount = discount * (product.total / sub_total)     -- phân bổ tỉ lệ
          elif type=='P':            discount = product.total / 100 * discount
          if product.tax_class_id:
             for each tax_rate of getRates(product.total - (product.total - discount), tax_class_id):
                if tax_rate.type == 'P': $taxes[tax_rate_id] -= tax_rate.amount
       discount_total += discount
    if coupon_info.shipping && session.shipping_method.cost && tax_class_id:
       for each tax_rate of getRates(shipping.cost, shipping.tax_class_id):
          if type=='P': $taxes[tax_rate_id] -= tax_rate.amount
       discount_total += shipping.cost
    if discount_total > $total: discount_total = $total       -- cap theo running total
    if discount_total > 0:
       totals[] = {code:'coupon', title: sprintf(text_coupon, code), value: -discount_total, sort_order}
       $total -= discount_total
```
- Title chứa mã trong ngoặc: `sprintf($this->language->get('coupon_text_coupon'), $code)` → `"Coupon (%s)"` → **`confirm()` parse lại mã từ title** bằng `strpos('(')`/`strrpos(')')`. Đây là coupling mong manh: đổi format title sẽ làm hỏng `confirm()`.
- Chỉ giảm tax cho rate type `P`; rate type `F` không được giảm → thuế bị tính thừa trên phần fixed-rate.
- `getRates(product.total - (product.total - discount), ...)` = `getRates(discount, ...)` — viết vòng vo nhưng đúng.

### 6.4 Reward — công thức chi tiết

```
if session.reward tồn tại:
  points = customer.getRewardPoints()
  if session.reward <= points && session.reward > 0:
     points_total = Σ product.points (chỉ product có points)
     points = min(points, points_total)                  -- biến local, KHÔNG dùng lại
     discount_total = 0
     for each cart product:
        discount = 0
        if product.points:
           discount = product.total * (session.reward / points_total)     -- dùng session.reward, KHÔNG dùng points
           if product.tax_class_id:
              for each tax_rate of getRates(discount, tax_class_id):
                 if type=='P': $taxes[tax_rate_id] -= tax_rate.amount
        discount_total += discount
     totals[] = {code:'reward', title: sprintf(text_reward, -session.reward), value: -discount_total}
     $total -= discount_total
```
- **Không cap** `discount_total` theo `$total` → nếu `session.reward > points_total` (session cũ), ratio > 1 → discount > giá trị hàng → **tổng âm**.
- Title chứa **số điểm âm** trong ngoặc → `confirm()` parse `(float)` → ra số âm? `sprintf(text_reward, -$reward)` với `text_reward = 'Reward Points (%s)'` → `"Reward Points (-500)"` → `confirm()` đọc `-500` → `getRewardTotal >= -500` luôn đúng → trừ điểm âm = cộng điểm. **Bug nghiêm trọng** (nếu reward hoạt động, mà nó không hoạt động — §21.2).

### 6.5 Credit

```
balance = customer.getBalance()        -- SUM(customer_transaction.amount)
if (float)balance:
   credit = min(balance, $total)
   if credit > 0:
      totals[] = {code:'credit', title:'Credit', value:-credit}
      $total -= credit
```
- Chỉ áp dụng khi khách đã đăng nhập (balance > 0).
- `confirm()` ghi `customer_transaction` với `amount = order_total.value` = **âm**.
- `unconfirm()` xoá `customer_transaction WHERE order_id AND amount < 0`.

### 6.6 Shipping total

```
if cart.hasShipping() && session.shipping_method:
   totals[] = {code:'shipping', title: session.shipping_method.name, value: session.shipping_method.cost}
   if session.shipping_method.tax_class_id:
      for each tax_rate of getRates(cost, tax_class_id):
         $taxes[tax_rate_id] += tax_rate.amount
   $total += cost
```
- `title` = tên phương thức vận chuyển (do extension shipping trả về), **không** phải tên extension.
- Nếu `cart.hasShipping()` nhưng chưa chọn method → không có dòng shipping (và `confirm` sẽ chặn checkout).

### 6.7 Tax total

```
foreach ($taxes as $tax_rate_id => $value):
   if $value > 0:
      totals[] = {code:'tax', title: tax->getRateName($tax_rate_id), value: $value}
      $total += $value
```
- **Mỗi tax rate = 1 dòng riêng** (không gộp).
- Nếu `$value <= 0` (do coupon/reward giảm quá) → dòng bị **bỏ hoàn toàn**, và phần âm **không** được trừ vào `$total` → khách bị tính thừa.
- `sort_order` giống nhau cho mọi dòng → thứ tự giữa các dòng tax phụ thuộc thứ tự insert (không ổn định).

### 6.8 Hiển thị

- Template `checkout/confirm` render `$data['totals']` (mảng từ pipeline) → mỗi dòng `title` + `value` format qua `currency`.
- `order_total` lưu **đúng** các dòng đã tính, kèm `sort_order` → hiển thị lại trong `account/order.info`, admin invoice, email.
- Giá trị **có thể âm** (coupon, reward, credit) → hiển thị dấu trừ.

### 6.9 Điểm mấu chốt cho rebuild

1. `$total` là **accumulator**, không phải kết quả cuối. Extension `total` chỉ snapshot nó.
2. Thứ tự thực thi quyết định kết quả (coupon cap theo running total, credit cap theo running total).
3. `$taxes` là map dùng chung; tax total phải chạy **sau** mọi thứ có thể thêm/bớt tax.
4. Không có rounding ở bất kỳ bước nào → sai số tích luỹ; chỉ round khi format.
5. Không có "recalculation" server-side khi confirm: order dùng lại `$totals` đã tính lúc render confirm.

---

## 7. TAX ENGINE

`system/library/cart/tax.php` — class `Opencart\System\Library\Cart\Tax`, khởi tạo bởi `catalog/controller/startup/tax.php` (pre-action thứ 6).

### 7.1 Cấu trúc dữ liệu

```
tax_class (tax_class_id, title, description)
tax_rule  (tax_rule_id, tax_class_id, tax_rate_id, based ∈ {store,payment,shipping}, priority default 1)
tax_rate  (tax_rate_id, geo_zone_id, name, rate dec(15,4), type ∈ {F,P})
tax_rate_to_customer_group (tax_rate_id, customer_group_id)
geo_zone (geo_zone_id, name)
zone_to_geo_zone (geo_zone_id, country_id, zone_id)   -- zone_id = 0 nghĩa là "toàn quốc"
```

Quan hệ: `tax_class 1—N tax_rule N—1 tax_rate N—1 geo_zone N—N zone_to_geo_zone`; `tax_rate N—N customer_group`.

### 7.2 Nạp cache — 3 methods

`setShippingAddress(country_id, zone_id)`, `setPaymentAddress(...)`, `setStoreAddress(...)` — cùng 1 query, khác `tr1.based`:

```sql
SELECT tr1.tax_class_id, tr2.tax_rate_id, tr2.name, tr2.rate, tr2.type, tr1.priority
FROM tax_rule tr1
LEFT JOIN tax_rate tr2 ON (tr1.tax_rate_id = tr2.tax_rate_id)
INNER JOIN tax_rate_to_customer_group tr2cg ON (tr2.tax_rate_id = tr2cg.tax_rate_id)
LEFT JOIN zone_to_geo_zone z2gz ON (tr2.geo_zone_id = z2gz.geo_zone_id)
LEFT JOIN geo_zone gz ON (tr2.geo_zone_id = gz.geo_zone_id)
WHERE tr1.based = '<store|payment|shipping>'
  AND tr2cg.customer_group_id = <config_customer_group_id>
  AND z2gz.country_id = <country_id>
  AND (z2gz.zone_id = '0' OR z2gz.zone_id = <zone_id>)
ORDER BY tr1.priority ASC
```
Kết quả ghi vào `$this->tax_rates[tax_class_id][tax_rate_id] = {tax_rate_id, name, rate, type, priority}`.

**Điểm quan trọng:**
- `config_customer_group_id` được set bởi `startup/customer` từ `session.customer.customer_group_id` hoặc `customer->getGroupId()` → **thuế phụ thuộc customer group đang đăng nhập**.
- `INNER JOIN tax_rate_to_customer_group` → rate không gán cho group nào sẽ **không bao giờ áp dụng**.
- `geo_zone_id = 0` trên `tax_rate` → LEFT JOIN trả NULL → `z2gz.country_id = X` fail → **rate bị loại**. Nghĩa là **không có khái niệm "áp dụng toàn cầu"**; phải tạo geo_zone chứa country/zone cụ thể.
- Cả 3 method ghi vào **cùng một mảng** `tax_rates[tax_class_id]` → rate của store/payment/shipping **hợp nhất**. Nếu cùng `tax_rate_id` xuất hiện ở nhiều `based` → **ghi đè** (giá trị cuối thắng, do key là `tax_rate_id`), không cộng dồn.
- `priority` không được dùng để tính toán gì thêm ngoài thứ tự insert vào mảng (và `getRates` cộng dồn theo `tax_rate_id`).

### 7.3 Thứ tự gọi (startup/tax.php)

```
tax = new Tax(registry)
if session.shipping_address:            tax->setShippingAddress(session.shipping_address.country_id, zone_id)
elif config_tax_default == 'shipping':  tax->setShippingAddress(config_country_id, config_zone_id)
if session.payment_address:             tax->setPaymentAddress(session.payment_address.country_id, zone_id)
elif config_tax_default == 'payment':   tax->setPaymentAddress(config_country_id, config_zone_id)
tax->setStoreAddress(config_country_id, config_zone_id)     -- LUÔN gọi
```
- `config_tax_default = 'shipping'` (seed) → nếu chưa có địa chỉ ship, dùng địa chỉ store.
- `config_tax_customer` (seed `'shipping'`) được dùng ở `account/login`: sau khi login, set `session[config_tax_customer . '_address']` từ địa chỉ mặc định của khách.
- `tax->clear()` tồn tại nhưng **không được gọi** ở đâu trong luồng checkout.

### 7.4 `getRates(value, tax_class_id)` — công thức

```php
$tax_rate_data = [];
if isset($this->tax_rates[$tax_class_id]):
   foreach ($this->tax_rates[$tax_class_id] as $tax_rate):
      $amount = $tax_rate_data[$tax_rate_id]['amount'] ?? 0
      if type == 'F': $amount += rate
      elif type == 'P': $amount += ($value / 100 * rate)
      $tax_rate_data[$tax_rate_id] = {tax_rate_id, name, rate, type, amount}
return $tax_rate_data;
```
- `F` = **số tiền tuyệt đối** trên **mỗi đơn vị** (không nhân quantity ở đây).
- `P` = phần trăm trên `value`.
- Cùng `tax_rate_id` xuất hiện nhiều lần (nhiều `tax_rule`) → **cộng dồn** amount.
- **Không làm tròn.** Trả về map keyed by `tax_rate_id`.

### 7.5 `calculate(value, tax_class_id, calculate = true)`

```
if tax_class_id && calculate: return value + Σ getRates(value, tax_class_id).amount
else: return value
```
- `calculate` = `config_tax` ("Display prices with tax"). Nếu `config_tax = 0` → `calculate()` trả nguyên `value` (giá chưa thuế) → hiển thị giá chưa thuế.
- Nếu `config_tax = 1` → trả giá **đã gồm thuế** (dùng để hiển thị).

### 7.6 `getTax(value, tax_class_id)`

`Σ getRates(...).amount` — **không** cộng vào value. Dùng để lưu `order_product.tax` (thuế của **1 đơn vị**).

### 7.7 Inclusive vs exclusive — mô hình thực tế

| Nơi | Giá trị | Có thuế? |
|---|---|---|
| `product.price` (DB) | giá gốc | **chưa thuế** |
| `cart->getProducts()[i].price` (library) | `product.price + option_price` sau discount | **chưa thuế** |
| `cart->getProducts()[i].total` (library) | `price * quantity` | **chưa thuế** |
| `model_checkout_cart->getProducts()[i].price` | `tax->calculate(price, class, config_tax)` | **có thuế nếu config_tax=1** (chỉ dùng để hiển thị) |
| `cart->getSubTotal()` | Σ `total` (library) | **chưa thuế** |
| `cart->getTaxes()` | map tax_rate_id → tiền thuế | — |
| `total` extension `tax` | cộng thuế vào `$total` | → `$total` cuối = **có thuế** |
| `order_product.price` / `.total` | từ library (chưa thuế) | **chưa thuế** |
| `order_product.tax` | `getTax(price, class)` = thuế 1 đơn vị | — |
| `order.total` | `$total` cuối | **có thuế** |
| Email | `price + (config_tax ? tax : 0)`, `total + (config_tax ? tax*qty : 0)` | **có thuế nếu config_tax=1** |

→ Nhất quán. **Ngoại lệ:** `account/order.info` hiển thị `price + (config_tax ? tax : 0)` và `total + (config_tax ? tax*qty : 0)` — giống email. Admin invoice dùng `order_product.price` trực tiếp (không cộng tax) — **không nhất quán** với email.

### 7.8 Per-item vs per-order

- **Per-item**: `cart->getTaxes()` tính theo từng product (dùng `product.price`), nhân `quantity` **chỉ khi** rate type = `P`; rate type `F` chỉ nhân 1 (vì F là phí tuyệt đối cho cả dòng).
- **Per-order**: `shipping`, `handling`, `low_order_fee` tính thuế trên tổng phí (1 lần).
- Không có khái niệm "thuế gộp theo order" — tất cả đều quy về `tax_rate_id` trong `$taxes`.

### 7.9 Rounding

**Không có.** Không `round()`, không `number_format` trong `Tax`. Sai số float tích luỹ tới khi `currency->format()` (round theo `decimal_place` của currency, mặc định 2).

### 7.10 Ví dụ tính toán

Giả sử: product giá 100.00, tax_class 9; tax_rule 9 → rate A (P, 20%, priority 1), rate B (F, 5.00, priority 2); customer group 1; geo_zone khớp.

- `getRates(100, 9)` = `{A: amount=20.00, B: amount=5.00}`
- `getTax(100, 9)` = 25.00
- `calculate(100, 9, true)` = 125.00
- `calculate(100, 9, false)` = 100.00
- Cart 2 sản phẩm: `getTaxes()` = `{A: 20*2=40, B: 5*1=5}` → tax total = 45.00
- Sub total = 200.00; shipping 10.00 (tax_class 9) → `$taxes` += `{A: +2, B: +5}` → `{A:42, B:10}`
- Totals: sub_total 200, shipping 10, tax(A) 42, tax(B) 10, total 262.00

---

## 8. PAYMENT EXTENSION CONTRACT

### 8.1 Kiến trúc

| Thành phần | Đường dẫn | Vai trò |
|---|---|---|
| Model | `extension/<ext>/catalog/model/payment/<code>.php` | `getMethods(array $address): array` — khai báo phương thức khả dụng |
| Controller | `extension/<ext>/catalog/controller/payment/<code>.php` | `index(): string` render form; `confirm(): void` xử lý đặt hàng |
| Admin controller | `extension/<ext>/admin/controller/payment/<code>.php` | `index()` form cấu hình; `save()` lưu settings |
| Language (catalog) | `extension/<ext>/catalog/language/<lang>/payment/<code>.php` | `heading_title`, `text_*`, `error_*` |
| Language (admin) | `extension/<ext>/admin/language/<lang>/payment/<code>.php` | `heading_title`, `entry_*`, `help_*` |
| Template | `extension/<ext>/catalog/view/template/payment/<code>.twig` | form fragment |
| Đăng ký | bảng `extension` (`extension='opencart'`, `type='payment'`, `code`) | phải có row thì mới được load |

**Không có** thư mục `admin/model/payment/` — settings được lưu generic qua `model_setting_setting->editSetting('payment_<code>', $this->request->post)` (mọi key POST có prefix đúng được ghi vào `setting`).

### 8.2 `getMethods()` — request/response

**Request:** `$address` = `session.payment_address` nếu `config_checkout_payment_address = 1`; ngược lại `session.shipping_address` nếu `config_checkout_shipping_address = 1`; ngược lại `[]`.
Các key có thể dùng: `address_id, firstname, lastname, company, address_1, address_2, city, postcode, zone, zone_id, zone_code, country, country_id, iso_code_2, iso_code_3, address_format, custom_field`.

**Response (bắt buộc đúng shape):**
```php
[
  'code'       => 'cod',                                   // = code extension
  'name'       => 'Cash On Delivery',                      // hiển thị
  'option'     => [                                        // map: option_code => option
     'cod' => ['code' => 'cod.cod', 'name' => 'Cash On Delivery']
  ],
  'sort_order' => 5
]
```
- `option` cho phép 1 extension cung cấp nhiều phương thức (vd thẻ tín dụng + thẻ ghi nợ).
- `code` của option **phải** có dạng `<method_code>.<option_code>` vì `checkout/payment_method.save` split theo `.` và tra `session.payment_methods[part0].option[part1]`.
- Trả `[]` = không khả dụng (bị loại khỏi danh sách).
- `sort_order` dùng để `array_multisort` trong `model_checkout_payment_method->getMethods()`.

### 8.3 Controller `index()`

Trả về HTML fragment (view). Dữ liệu thường dùng: `language`, `bank` (bank_transfer), `payable` + `address` (cheque). Không có side-effect.

### 8.4 Controller `confirm()` — contract bắt buộc

```php
$json = [];
// 1. Kiểm tra session.order_id
if (isset($this->session->data['order_id'])) {
    $order_info = model_checkout_order->getOrder(session.order_id);
    if (!$order_info) {
        $json['redirect'] = url('checkout/failure', ..., true);
        unset($this->session->data['order_id']);
    }
} else {
    $json['error'] = language('error_order');
}
// 2. Kiểm tra payment method khớp
if (!isset(session.payment_method) || session.payment_method['code'] != '<code>.<option>') {
    $json['error'] = language('error_payment_method');
}
// 3. Nếu OK
if (!$json) {
    addHistory(session.order_id, config('payment_<code>_order_status_id') [, $comment [, $notify]]);
    $json['redirect'] = url('checkout/success', ..., true);
}
$this->response->addHeader('Content-Type: application/json');
$this->response->setOutput(json_encode($json));
```

**Quy ước response:**
- `{"redirect": "<url>"}` → JS chuyển trang.
- `{"error": "<message>"}` → hiển thị lỗi, giữ nguyên trang.
- Cả hai cùng tồn tại: `redirect` được ưu tiên bởi JS.
- **Không có** `{"success": ...}` trong `confirm()`.

### 8.5 Settings keys — 4 extension core

| Extension | Settings keys | Seed |
|---|---|---|
| `cod` | `payment_cod_status`, `payment_cod_order_status_id`, `payment_cod_geo_zone_id`, `payment_cod_sort_order`, `payment_cod_total` (orphan, không dùng) | status=1, order_status=1, geo_zone=0, sort=5, total=0.01 |
| `bank_transfer` | `payment_bank_transfer_status`, `payment_bank_transfer_order_status_id`, `payment_bank_transfer_geo_zone_id`, `payment_bank_transfer_sort_order`, `payment_bank_transfer_bank_<language_id>` (multi-language, HTML) | **không seed** (phải bật tay) |
| `cheque` | `payment_cheque_status`, `payment_cheque_order_status_id`, `payment_cheque_geo_zone_id`, `payment_cheque_sort_order`, `payment_cheque_payable` | **không seed** |
| `free_checkout` | `payment_free_checkout_status`, `payment_free_checkout_order_status_id`, `payment_free_checkout_sort_order` | status=1, order_status=1, sort=1 |

### 8.6 Eligibility rules (core extensions)

| Extension | Điều kiện bật | Điều kiện tắt |
|---|---|---|
| `cod` | `!cart->hasSubscription()`; nếu `!config_checkout_payment_address` → OK; nếu `payment_cod_geo_zone_id = 0` → OK; ngược lại `geo_zone->getGeoZone(geo_zone_id, address.country_id, address.zone_id)` phải có row. **Yêu cầu `cart->hasShipping()`** (nếu không có shipping → tắt) | subscription trong giỏ, không có shipping, ngoài geo zone |
| `bank_transfer` | `!cart->hasSubscription()`; geo zone như cod (không yêu cầu shipping) | subscription, ngoài geo zone |
| `cheque` | `!cart->hasSubscription()`; geo zone như cod | subscription, ngoài geo zone |
| `free_checkout` | `$total <= 0.00` (grand total sau mọi total) | total > 0, subscription |

> **Hệ quả nghiêm trọng:** cả 4 payment method core đều **tắt khi giỏ có subscription** (`cart->hasSubscription()`). Nghĩa là **không thể mua subscription bằng payment method có sẵn**. Rebuild cần payment gateway hỗ trợ recurring.

### 8.7 Status mapping

`confirm()` gọi `addHistory(order_id, payment_<code>_order_status_id)` **không có comment, không notify** (trừ bank_transfer và cheque có comment + `notify = true`).

| Extension | Status truyền vào | Comment | Notify |
|---|---|---|---|
| `cod` | `payment_cod_order_status_id` (seed 1) | — | false |
| `free_checkout` | `payment_free_checkout_order_status_id` (seed 1) | — | false |
| `bank_transfer` | `payment_bank_transfer_order_status_id` | `text_instruction\n\n<bank details>\n\ntext_payment` | **true** |
| `cheque` | `payment_cheque_order_status_id` | `text_payable\n<payable>\n\ntext_address\n<store address>\n\ntext_payment\n` | **true** |

Vì `notify = true` và đây là transition đầu tiên (0 → 1), listener `mail/order` sẽ gửi **email order_add** (không phải order_history) — vì `old_status == 0`. `notify` không có tác dụng ở lần đầu.

### 8.8 Transaction ID

- Không extension core nào set `transaction_id`.
- API: `catalog/model/checkout/order.php::editTransactionId(order_id, transaction_id)` → `UPDATE order SET transaction_id`.
- Gateway extension tự gọi sau khi có mã giao dịch từ provider.

### 8.9 Callback / webhook

- **Không có route chuẩn** trong core. Không có `callback()`/`webhook()` trong 4 extension core.
- Gateway extension (third-party) tự định nghĩa route, thường `extension/<ext>/payment/<code>.callback` hoặc `.webhook`, và tự gọi `addHistory()`.
- Route `api/order` / `api/subscription` là **API nội bộ** (HMAC-SHA1) cho admin bridge, không phải webhook.
- Không có cơ chế verify signature chuẩn, không có idempotency key, không có replay protection.

### 8.10 Failure handling

- Không có state "payment failed" tự động. Nếu gateway fail, extension tự gọi `addHistory(order_id, config_failed_status_id)` (7) hoặc redirect `checkout/failure`.
- `checkout/failure` chỉ render trang thông báo; **không** đổi status, **không** xoá order, **không** xoá cart.
- Nếu `session.order_id` trỏ tới order không tồn tại → `confirm()` redirect `checkout/failure` + `unset(session.order_id)`.

### 8.11 Sandbox mode

Không có key `sandbox` chung. Mỗi gateway tự định nghĩa (`payment_<code>_sandbox` hoặc `_test_mode`). Core không đọc.

### 8.12 Supported currencies / geo zones / min-max

| Tính năng | Hỗ trợ |
|---|---|
| Geo zone | `payment_<code>_geo_zone_id` (0 = tất cả). Không hỗ trợ nhiều geo zone. |
| Currency | **Không** có ràng buộc currency trong core. Gateway tự kiểm tra. |
| Min/max total | **Không** có trong core (trừ `free_checkout` yêu cầu total ≤ 0). `payment_cod_total` tồn tại trong seed nhưng **không được code đọc** → orphan setting. |
| Customer group | **Không** có ràng buộc. |
| Weight | **Không**. |

---

## 9. SHIPPING EXTENSION CONTRACT

### 9.1 Kiến trúc

| Thành phần | Đường dẫn |
|---|---|
| Model | `extension/<ext>/catalog/model/shipping/<code>.php` — `getQuote(array $address): array` |
| Admin controller | `extension/<ext>/admin/controller/shipping/<code>.php` — `index()` + `save()` |
| Language | `extension/<ext>/catalog/language/<lang>/shipping/<code>.php` |
| Template | `extension/<ext>/catalog/view/template/shipping/<code>.twig` (nếu có UI) |
| Đăng ký | bảng `extension` type = `shipping` |

**Không có** `catalog/controller/shipping/` — shipping là **model-only** (không có UI riêng). UI chọn shipping nằm ở `catalog/controller/checkout/shipping_method.php` + `extension/opencart/catalog/controller/checkout/shipping.php` (estimator).

### 9.2 `getQuote()` — request/response

**Request:** `$address` = `session.shipping_address` (đã validate postcode/country/zone). Key: `postcode, zone_id, zone, zone_code, country_id, country, iso_code_2, iso_code_3`.

**Response:**
```php
[
  'code'       => 'flat',
  'name'       => 'Flat Rate',
  'quote'      => [
     'flat' => [
        'code'         => 'flat.flat',        // <method>.<quote_key>
        'name'         => 'Flat Shipping Rate',
        'cost'         => 5.00,               // CHƯA thuế
        'tax_class_id' => 9,
        'text'         => 6.00                // ĐÃ thuế (calculate với config_tax) — tên key không nhất quán
     ]
  ],
  'sort_order' => 1,
  'error'      => false
]
```
- `quote` là map: key = hậu tố, `code` = `<method>.<key>`.
- `checkout/shipping.save` split `post[shipping_method]` theo `.` → `session.shipping_methods[part0].quote[part1]` → lưu vào `session.shipping_method`.
- Trả `[]` = không khả dụng.
- `sort_order` dùng `array_multisort` trong `model_checkout_shipping_method->getMethods()`.
- **Key hiển thị giá không nhất quán:** `flat` dùng `total`, `item`/`weight`/`free`/`pickup` dùng `text`. Rebuild nên chuẩn hoá thành `text`.

### 9.3 Settings keys — 5 extension core

| Extension | Keys | Seed |
|---|---|---|
| `flat` | `shipping_flat_status`, `shipping_flat_cost`, `shipping_flat_tax_class_id`, `shipping_flat_geo_zone_id`, `shipping_flat_sort_order` | status=1, cost=5.00, tax_class=9, geo_zone=0, sort=1 |
| `free` | `shipping_free_status`, `shipping_free_total` (subtotal tối thiểu), `shipping_free_geo_zone_id`, `shipping_free_sort_order` | **không seed** |
| `item` | `shipping_item_status`, `shipping_item_cost`, `shipping_item_tax_class_id`, `shipping_item_geo_zone_id`, `shipping_item_sort_order` | **không seed** |
| `pickup` | `shipping_pickup_status`, `shipping_pickup_geo_zone_id`, `shipping_pickup_sort_order` | **không seed** |
| `weight` | `shipping_weight_status`, `shipping_weight_tax_class_id`, `shipping_weight_sort_order`, `shipping_weight_<geo_zone_id>_status`, `shipping_weight_<geo_zone_id>_rate` | **không seed** |

### 9.4 Công thức từng phương thức

**flat** — phí cố định:
```
status = (geo_zone_id == 0) ? true : (getGeoZone(geo_zone_id, country_id, zone_id) ? true : false)
quote['flat'] = { cost: (float)shipping_flat_cost, tax_class_id: shipping_flat_tax_class_id,
                  total: tax->calculate(cost, tax_class_id, config_tax) }
```

**free** — miễn phí khi đủ ngưỡng:
```
status = geo zone OK
if cart->getSubTotal() < shipping_free_total: status = false
quote['free'] = { cost: 0.00, tax_class_id: 0, text: 0.00 }
```
- Dùng `getSubTotal()` (chưa thuế), **không** dùng grand total.

**item** — theo số lượng:
```
status = geo zone OK
items = Σ product.quantity với product.shipping = 1
cost  = shipping_item_cost * items
quote['item'] = { cost, tax_class_id: shipping_item_tax_class_id,
                  text: tax->calculate(cost, tax_class_id, config_tax) }
```

**pickup** — miễn phí tại cửa hàng:
```
status = geo zone OK
quote['pickup'] = { cost: 0.00, tax_class_id: 0, text: 0.00 }
```
- Không có địa chỉ cửa hàng trong quote (chỉ tên method).

**weight** — bậc thang theo geo zone:
```
weight = cart->getWeight()   -- Σ weight->convert(product.weight, product.weight_class_id, config_weight_class_id) cho product.shipping=1
for each geo_zone in getGeoZones():
   if !config('shipping_weight_<gz>_status'): continue
   if !getGeoZone(gz, address.country_id, address.zone_id): continue
   rates = explode(',', config('shipping_weight_<gz>_rate'))      -- "10:5.00,25:10.00,50:20.00"
   cost = ''
   for each rate in rates:
      data = explode(':', rate)                                   -- data[0]=ngưỡng weight, data[1]=giá
      if data[0] >= weight: cost = data[1]; break                 -- bậc đầu tiên có ngưỡng >= weight
   if cost != '':
      quote['weight_<gz>'] = { code:'weight.weight_<gz>',
         name: "<geo zone name> (Weight <formatted weight>)",
         cost, tax_class_id: shipping_weight_tax_class_id,
         text: tax->calculate(cost, tax_class_id, config_tax) }
if quote không rỗng → method_data
```
- Bậc thang **tuyến tính**, không cộng dồn: chọn bậc đầu tiên mà `ngưỡng >= weight`.
- Nếu weight vượt mọi ngưỡng → `cost = ''` → không có quote cho geo zone đó.
- Mỗi geo zone = 1 quote riêng (nhiều lựa chọn).

### 9.5 Eligibility summary

| Method | Geo zone | Weight | Subtotal | Quantity | Shipping flag |
|---|---|---|---|---|---|
| flat | ✔ | — | — | — | — |
| free | ✔ | — | ✔ `>= shipping_free_total` | — | — |
| item | ✔ | — | — | ✔ `Σ quantity` | ✔ chỉ product `shipping=1` |
| pickup | ✔ | — | — | — | — |
| weight | ✔ (nhiều zone) | ✔ | — | — | ✔ chỉ product `shipping=1` |

### 9.6 Tax class

- `flat`, `item`, `weight` có `tax_class_id` → thuế được cộng vào `$taxes` bởi total extension `shipping`.
- `free`, `pickup` → `tax_class_id = 0` → không thuế.
- `cost` luôn **chưa thuế**; `text`/`total` là **đã thuế** (nếu `config_tax = 1`).

### 9.7 Sort order

`shipping_<code>_sort_order` — seed: flat=1; free/item/pickup/weight không seed (=0 → chạy trước flat nếu bật).

### 9.8 `cart->hasShipping()`

`true` nếu **bất kỳ** product nào có `product.shipping = 1`. Nếu `false`:
- `checkout/confirm` unset `session.order_id`, `session.shipping_address`, `session.shipping_method`, `session.shipping_methods`.
- `order_data.shipping_*` = rỗng/0, `shipping_method = []`.
- Total extension `shipping` không thêm dòng.
- `cod` payment bị tắt (yêu cầu shipping).

---

## 10. SUBSCRIPTION ENGINE

### 10.1 Mô hình dữ liệu (2 tầng)

| Tầng | Bảng | Vòng đời |
|---|---|---|
| **Chờ** (trong đơn) | `order_subscription` | Tạo cùng `order_product` khi `addOrder()`. Bị xoá khi `deleteProducts()`. |
| **Sống** | `subscription` + `subscription_product` + `subscription_option` | Tạo khi đơn vào `complete`. Tồn tại độc lập với đơn. |
| **Lịch sử** | `subscription_history`, `subscription_log` | Append-only |

### 10.2 Plan resolution (lúc thêm vào giỏ)

`system/library/cart/cart.php::add(product_id, quantity, option, subscription_plan_id, override)` → `INSERT cart`.

Khi `getProducts()`:
```sql
SELECT * FROM product_subscription ps
LEFT JOIN subscription_plan sp ON (ps.subscription_plan_id = sp.subscription_plan_id)
LEFT JOIN subscription_plan_description spd ON (sp.subscription_plan_id = spd.subscription_plan_id)
WHERE ps.product_id = ?
  AND ps.subscription_plan_id = ?
  AND ps.customer_group_id = <config_customer_group_id>
  AND spd.language_id = <config_language_id>
  AND sp.status = '1'
```
Nếu có row:
- `subscription_data = ['remaining' => row.duration] + row` (toàn bộ cột `product_subscription` + `subscription_plan` + description, gồm `trial_price`, `price`, `trial_frequency`, `trial_cycle`, `trial_duration`, `trial_status`, `frequency`, `cycle`, `duration`).
- **Giá được ghi đè:** `price = row.price`; nếu `row.trial_status` → `price = row.trial_price`.
- Sau đó product discount vẫn được áp lên `price` (F/P/S) — có thể làm giá subscription khác plan.

Nếu không có row → `subscription = []` → sản phẩm là mua thường.

### 10.3 Ghi `order_subscription`

`addProduct()` → `addSubscription(order_id, order_product_id, subscription + ['quantity' => qty])`:
```
trial_price, trial_tax, trial_frequency, trial_cycle, trial_duration, trial_status,
price, tax, frequency, cycle, duration
```
- `trial_tax` / `tax` được tính trong `checkout/confirm.php`:
  `trial_tax = tax->getTax(subscription.trial_price, product.tax_class_id)`, `tax = tax->getTax(subscription.price, product.tax_class_id)`.
- `quantity` **không được ghi** (cột default 1) — bug nhỏ.

### 10.4 Tạo `subscription` khi đơn complete

`catalog/model/checkout/order.php::addHistory()` TRANSITION B → `catalog/model/checkout/subscription.php::addSubscription(data)`.

**Tính remaining:**
```
if trial_status && trial_duration:
    trial_remaining = trial_duration - 1
    remaining       = duration
elif duration:
    trial_remaining = 0
    remaining       = duration - 1
else:
    trial_remaining = 0
    remaining       = 0
```

**Tính date_next:**
```
if trial_status && trial_duration:
    date_next = date('Y-m-d', strtotime('+' . trial_cycle . ' ' . trial_frequency))
else:
    date_next = date('Y-m-d', strtotime('+' . cycle . ' ' . frequency))
```
- `frequency ∈ {day, week, semi_month, month, year}` (enum).
- **`semi_month` không được xử lý đúng**: `strtotime('+1 semi_month')` = false → `date_next = 1970-01-01`. Chỉ task billing có xử lý riêng (`strtotime("2 weeks")`), nhưng `addSubscription` thì không. **Bug.**
- `date_next` chỉ có **ngày** (không giờ), format `Y-m-d`.

**Grouping theo plan** (trong `addHistory`):
```
for each order_subscription (key $i):
   subscription_product_data = []
   for each order_subscription $s:
      if $s.subscription_plan_id == $order_subscription.subscription_plan_id:
         subscription_product_data[] = {option: getOptions(order_id, $s.order_product_id),
                                        trial_price, trial_tax, price, tax} + $s
         unset($order_subscriptions[$i])
   subscription_data = {
      trial_price = Σ, trial_tax = Σ, price = Σ, tax = Σ,
      subscription_product = subscription_product_data,
      language = order_info.language_code,
      currency_code, currency_value
   } + order_info + order_subscription
```
→ **1 subscription cho mỗi `subscription_plan_id`**, chứa nhiều product.

**Ghi DB:**
```
INSERT subscription SET order_id, store_id, customer_id, payment_address_id,
  payment_method=json, shipping_address_id, shipping_method=json, subscription_plan_id,
  trial_price, trial_tax, trial_frequency, trial_cycle, trial_duration, trial_remaining, trial_status,
  price, tax, frequency, cycle, duration, remaining, date_next, comment,
  language, currency_code, currency_value, date_added=NOW(), date_modified=NOW()
-- subscription_status_id KHÔNG được set → default 0
for each subscription_product: INSERT subscription_product + subscription_option
```
Sau đó `addHistory(subscription_id, config_subscription_active_status_id)` → set `subscription_status_id = 2` + insert `subscription_history`.

**Idempotency:** trước khi tạo, `getProductByOrderProductId(order_id, order_product_id)` được kiểm tra → nếu đã có thì `editSubscription()` thay vì tạo mới. Nhưng vì `order_subscription` bị xoá/tạo lại mỗi lần `editOrder()`, idempotency chỉ đúng trong 1 lần gọi.

### 10.5 Billing cycle (cron → task → order mới)

```
oc_cron row: code='subscription', cycle='day', action='cron/subscription', status=0 (TẮT mặc định)
  ↓ (cron runner gọi khi status=1)
admin/controller/cron/subscription.index(cron_id, code, cycle, date_added, date_modified)
  → addTask({code:'subscription', action:'task/admin/subscription', args:[]})
  ↓ (task runner)
admin/controller/task/admin/subscription.index()
  → filter: date_next <= NOW() AND subscription_status_id = config_subscription_active_status_id
  → for each: if (trial_status && trial_remaining) || (!duration && remaining):
        addTask({code:'subscription', action:'task/catalog/subscription.confirm',
                 args:{subscription_id}})
  ↓
task/catalog/subscription.confirm   ← **CONTROLLER KHÔNG TỒN TẠI** (chỉ có task/admin/subscription.confirm)
```

`admin/controller/task/admin/subscription.confirm(args.subscription_id)` (WIP — §21.5):
1. Load subscription; nếu không có → `error_subscription`.
2. Load store; không có → `error_store`.
3. Load language theo `subscription.language_id`; không có → `error_language`.
4. Load currency theo `subscription.currency_code`; không có → `error_currency`.
5. Load customer; không có hoặc `customer->login(email, '', true)` fail → `error_customer`.
6. Nếu `payment_address_id` → load address; không có → `error_payment_address`.
7. Nếu `shipping_address_id` → load address; không có → `error_shipping_address`.
8. Validate `shipping_method` có đủ key `name, code, cost, tax_class_id` → else `error_shipping_method`.
9. Validate `payment_method` có `name, code` → else `error_payment_method`.
10. Load `subscription_plan`; không có → `error_subscription_plan`.
11. `createStoreInstance(store_id, language, currency_code)` — tạo storefront instance trong admin process.
12. Set language/currency/customer vào session của instance.
13. Load `subscription_product` + `subscription_option`; rebuild cart:
    - product không tồn tại → `error_product` (kèm tên)
    - option không tồn tại → `error_option`
    - option `required` thiếu → `error_option`
    - `price = trial_status ? trial_price : price`
    - `cart->add(product_id, quantity, option_data, subscription_plan_id, ['price' => price])`
14. Set `session.payment_address`, `session.payment_method`, `session.shipping_address`, `session.shipping_method`.
15. Tính totals qua `model_checkout_cart->getTotals()`.
16. Validate payment extension installed (`getExtensionByCode('payment', code)`); không có → `error_extension`.
17. `store->load->controller('extension/<ext>/cron/<code>')` — **không extension core nào có `cron` method** → không charge được.
18. **Luôn** `addHistory(subscription_id, config_subscription_failed_status_id, text_log)`.
19. `addLog(subscription_id, $key, $value)` — biến không tồn tại.
20. `cart->clear()`, `session->destroy()`.
21. Build `order_data` (đầy đủ như checkout, `subscription_id = subscription_id`, `custom_field` từ customer/address) + `addOrder()`.

→ **Kết luận: billing luôn fail ở bước 17-18.** Không có order mới nào được tạo thành công trong alpha.

### 10.6 Status transitions

| id | Tên | Set bởi |
|---|---|---|
| 1 | Pending | `config_subscription_status_id` (mặc định khi tạo subscription thủ công) |
| 2 | Active | `addHistory(subscription, config_subscription_active_status_id)` khi order vào complete |
| 3 | Expired | không code nào set (dự kiến: khi remaining = 0 và duration > 0) |
| 4 | Suspended | `addHistory(subscription, config_subscription_suspended_status_id)` khi order ra khỏi complete |
| 5 | Cancelled | `account/subscription.cancel` → `addHistory(subscription, config_subscription_canceled_status_id)` |
| 6 | Failed | billing task bước 18 |
| 7 | Denied | không code nào set |

### 10.7 Cancellation

`catalog/controller/account/subscription.php::cancel()`
```
1. login.validate → nếu fail: redirect login
2. subscription_info = account/subscription->getSubscription(subscription_id)   -- WHERE customer_id = current
3. nếu không có → error_subscription
4. nếu trial_remaining > 0 → error_duration với (trial_remaining + remaining)
   elif remaining > 0   → error_duration với remaining
5. nếu status == canceled → error_canceled
6. addHistory(subscription_id, config_subscription_canceled_status_id)
7. success
```
- **Chỉ cho huỷ khi không còn kỳ thanh toán nào** (remaining = 0 và trial_remaining = 0). Đây là quy tắc ngược với kỳ vọng thông thường (thường cho huỷ bất kỳ lúc nào, hiệu lực cuối kỳ).
- Không có refund, không có proration.

### 10.8 Payment failure retry

**Không có.** Không có retry count, không có backoff, không có `attempts` column. Billing fail → status = 6 (Failed) và dừng. Không có cơ chế retry.

### 10.9 Email notifications

| Sự kiện | Listener | Trạng thái |
|---|---|---|
| Tạo subscription (`checkout/subscription.addSubscription/after`) | `catalog/controller/mail/subscription.php::index()` | **Toàn bộ body bị comment-out** → không gửi gì |
| Đổi status subscription (admin) | `admin/controller/mail/subscription.php::history()` | Có code, gửi task `mail_subscription` (template `admin/view/template/mail/subscription_history.twig`) — nhưng event `admin/controller/sale/subscription.addHistory/after` **không có trong seed `oc_event`** → không bao giờ chạy |
| Huỷ subscription | template `admin/view/template/mail/subscription_canceled.twig` tồn tại | **không controller nào dùng** |
| Billing success/fail | — | không có |

### 10.10 Remaining counter

| Cột | Ý nghĩa | Ai giảm |
|---|---|---|
| `trial_remaining` | số kỳ trial còn lại | Không ai (dự kiến: billing task) |
| `remaining` | số kỳ trả phí còn lại | Không ai |
| `duration` | tổng số kỳ (0 = vô hạn) | — |

`account/subscription.info` hiển thị `remaining = trial_remaining + remaining`.

Điều kiện billing trong task index: `(trial_status && trial_remaining) || (!duration && remaining)` → nghĩa là:
- Nếu còn trial → bill.
- Nếu `duration = 0` (vô hạn) **và** còn remaining → bill (nhưng remaining sẽ = 0 khi duration = 0 → **không bao giờ bill**).
→ Logic này sai; dự kiến là `(!duration || remaining)`.

---

## 11. RETURNS

### 11.1 Luồng khách tạo return

`catalog/controller/account/returns.php`

**`add()` (GET)** — render form:
- `return_token = oc_token(26)` lưu vào session (CSRF).
- Prefill từ `?order_id=` (→ `model_account_order->getOrder()`) và `?product_id=` (→ `model_catalog_product->getProduct()`).
- Prefill `firstname/lastname/email/telephone` từ order, fallback `customer->getFirstName()`…
- `date_ordered` = `date('Y-m-d', strtotime(order.date_added))`.
- Load `return_reason` list.
- Captcha nếu `config_captcha` active và `'returns' ∈ config_captcha_page`.
- `config_return_id` → hiển thị checkbox "I agree" với information page.

**`save()` (POST AJAX)** — validation:

| Field | Rule | Error key |
|---|---|---|
| `return_token` | phải khớp `session.return_token` | → `{redirect: account/returns.add}` (không phải error) |
| `order_id` | truthy | `error_order_id` |
| `firstname` | `oc_validate_length(1, 32)` | `error_firstname` |
| `lastname` | `oc_validate_length(1, 32)` | `error_lastname` |
| `email` | `oc_validate_email` | `error_email` |
| `telephone` | nếu `config_telephone_required`: `oc_validate_length(3, 32)` | `error_telephone` |
| `product` | `oc_validate_length(1, 255)` | `error_product` |
| `model` | `oc_validate_length(1, 64)` | `error_model` |
| `return_reason_id` | truthy | `error_reason` |
| captcha | nếu active → `extension/<ext>/captcha/<code>.validate` | `error_captcha` |
| `agree` | nếu `config_return_id` và information tồn tại → phải có | `error_agree` (sprintf với title) |

Response: `{"error": {"field": "message", ...}}` (map theo field) hoặc `{"redirect": "<success url>"}`.

**`addReturn()`** (`catalog/model/account/returns.php`):
```
INSERT return SET
  order_id, product_id, customer_id = customer->getId(),
  firstname, lastname, email, telephone, product, model,
  quantity = (int) (từ POST, mặc định 0),
  opened = (int),
  return_reason_id,
  return_status_id = config_return_status_id,     -- seed = 2 (Awaiting Products)
  comment, date_ordered,
  date_added = NOW(), date_modified = NOW()
```
- **Không** ghi `return_history` khi tạo.
- **Không** gửi email khi tạo.
- **Không** kiểm tra `order_id` có thuộc customer hay không → có thể tạo return cho đơn người khác (chỉ cần biết order_id). **Lỗ hổng phân quyền.**
- `product_id` lấy từ POST (không validate tồn tại).
- `quantity` không validate (có thể 0 hoặc âm).

### 11.2 Luồng admin xử lý

`admin/controller/sale/returns.php::addHistory()`
```
required = { return_status_id: 0, comment: '', notify: 0 }
post_info = post + required
addHistory(return_id, return_status_id, comment, notify)
```
`admin/model/sale/returns.php::addHistory()`
```
1. editReturnStatusId(return_id, return_status_id)   -- UPDATE return SET return_status_id, date_modified=NOW()
2. INSERT return_history SET return_id, return_status_id, notify, comment = strip_tags(comment), date_added=NOW()
```
Event `admin/model/sale/returns.addHistory/after` → `admin/controller/mail/returns.php::index()`:
- Chỉ gửi khi `notify = 1`.
- Load return → load order (để lấy store name/url) → language theo `customer.language_id` (fallback `config_language`).
- Subject: `mail_text_subject = '%s - Return %s'` (store, return_id).
- Data: `return_id, date_added (date_modified), return_status, comment (nl2br), store, store_url`.
- Task `{code:'mail_return', action:'task/system/mail', args:{to: return.email, from: config_email, sender: store_name, subject, content}}`.

### 11.3 Status transitions

| id | Tên | Ai set |
|---|---|---|
| 1 | Pending | admin (thủ công) |
| 2 | Awaiting Products | `config_return_status_id` khi tạo |
| 3 | Complete | admin |

Không có guard transition. Admin có thể set bất kỳ.

### 11.4 Stock / refund effects

**Không có.** Không có cộng kho, không có hoàn tiền, không có `customer_transaction`, không có `order_total` adjustment. `return_action_id` (Waiting for return / Credit Issued / Replacement Sent / Refunded) chỉ là metadata, không trigger gì.

### 11.5 Return actions & reasons (seed)

Actions: 1 Waiting for return, 2 Credit Issued, 3 Replacement Sent, 4 Refunded.
Reasons: 1 Dead On Arrival, 2 Received Wrong Item, 3 Order Error, 4 Faulty please supply details, 5 Other please supply details.

---

## 12. DOWNLOADS

### 12.1 Entitlement

`catalog/model/account/download.php`

```sql
-- getDownloads(start, limit)
SELECT DISTINCT d.download_id, o.order_id, o.date_added, dd.name, d.filename
FROM order o
LEFT JOIN order_product op ON (o.order_id = op.order_id)
LEFT JOIN product_to_download p2d ON (op.product_id = p2d.product_id)
LEFT JOIN download d ON (p2d.download_id = d.download_id)
LEFT JOIN download_description dd ON (d.download_id = dd.download_id)
WHERE o.customer_id = <current>
  AND o.store_id = <config_store_id>
  AND (o.order_status_id = <c1> OR o.order_status_id = <c2> ...)   -- config_complete_status
  AND dd.language_id = <config_language_id>
ORDER BY d.date_added DESC
LIMIT start, limit
```

**Điều kiện có quyền tải:**
1. Đơn thuộc khách đang đăng nhập (`customer_id`).
2. Đơn thuộc store hiện tại (`store_id`) — **chỉ trong `getDownloads`/`getTotalDownloads`**; `getDownload(download_id)` **không** filter store.
3. `order.order_status_id ∈ config_complete_status` (seed `{5, 3}`).
4. Product trong đơn có mapping `product_to_download`.
5. Download có description theo language hiện tại (chỉ để hiển thị tên).

**Không có:**
- Giới hạn số lần tải.
- Thời hạn tải (expiry).
- Tracking "đã tải hay chưa".
- Kiểm tra `order_product.quantity` (mua 1 hay 10 đều tải được).

### 12.2 `download_report`

`addReport(download_id, ip, country = '')` → `INSERT download_report SET download_id, store_id = config_store_id, ip, country, date_added = NOW()`.
- Gọi **sau** khi `readfile()` thành công.
- `country` **luôn rỗng** (controller chỉ truyền `oc_get_ip()`).
- Không có unique constraint → mỗi lần tải = 1 row.

### 12.3 Filename masking

```php
$file = DIR_DOWNLOAD . $download_info['filename'];
$mask = basename($download_info['mask']);
header('Content-Disposition: attachment; filename="' . ($mask ?: basename($file)) . '"');
```
- `mask` được `basename()` → chặn path trong tên hiển thị.
- Nếu `mask` rỗng → dùng `basename(filename)`.

### 12.4 Path traversal guard

**KHÔNG CÓ.** `$file = DIR_DOWNLOAD . $download_info['filename']` — không `realpath()`, không kiểm tra prefix. Nếu admin (hoặc kẻ tấn công có quyền sửa `download.filename`) đặt `../../config.php`, file sẽ được stream.

**Khuyến nghị rebuild:** bắt buộc `realpath($file)` và verify `str_starts_with($real, realpath(DIR_DOWNLOAD) . DIRECTORY_SEPARATOR)`, cộng whitelist extension.

### 12.5 Response headers

```
Content-Type: application/octet-stream
Content-Disposition: attachment; filename="<mask>"
Expires: 0
Cache-Control: must-revalidate, post-check=0, pre-check=0
Pragma: public
Content-Length: <filesize>
```
- Nếu `headers_sent()` → `exit(error_headers_sent)`.
- Nếu file không tồn tại → `exit(sprintf(error_not_found, basename($file)))`.
- Nếu không có quyền → redirect `account/download`.

### 12.6 Email download link

`mail/order.add()` kiểm tra `product_to_download` cho từng `order_product`; nếu có ít nhất 1 → `data.download = store_url . 'index.php?route=account/download'`, ngược lại `''`.

---

## 13. CUSTOMER TRANSACTIONS (CREDIT LEDGER)

### 13.1 Ngữ nghĩa

- Bảng `customer_transaction` là **append-only ledger**, không có cột balance.
- `amount > 0` = nạp credit (admin cộng, refund).
- `amount < 0` = tiêu credit (dùng `credit` total khi đặt hàng).
- Balance = `SELECT SUM(amount) FROM customer_transaction WHERE customer_id = ?` (`customer->getBalance()`).

### 13.2 Ghi từ order flow

`extension/opencart/catalog/model/total/credit.php::confirm()`
```php
if (order_info.customer_id) {
    addTransaction(customer_id, order_id,
        sprintf(language('text_order_id'), order_id),     // "Order ID: #123"
        (float)order_total['value']);                      // ÂM, vd -25.0000
}
```
`unconfirm()` → `deleteTransactionByOrderId(order_id)` → `DELETE WHERE order_id AND amount < 0`.

### 13.3 Các API khác

| Method | SQL | Ghi chú |
|---|---|---|
| `addTransaction(customer_id, order_id, description, amount)` | INSERT | `date_added = NOW()` |
| `deleteTransactions(customer_id, order_id = 0)` | DELETE (theo customer, optional order) | |
| `deleteTransactionsByOrderId(order_id)` | `DELETE WHERE order_id AND amount < 0` | chỉ xoá phần âm |
| `getTransactions(customer_id, {sort, order, start, limit})` | SELECT | sort whitelist: `amount`, `description`, `date_added`; default `date_added ASC`; limit default 20 |
| `getTotalTransactions(customer_id)` | COUNT | |
| `getTotalTransactionsByOrderId(order_id)` | COUNT | |
| `getTransactionTotal(customer_id)` | `SUM(amount)` | **cast `(int)`** → mất phần thập phân (bug) |

### 13.4 Order linkage

- `order_id` = 0 cho giao dịch không gắn đơn (admin nạp tiền).
- `deleteOrder()` xoá mọi `customer_transaction` của đơn với `amount < 0` → **không** hoàn lại credit đã dùng? Thực ra xoá dòng âm = hoàn lại credit (vì balance = SUM, bỏ dòng âm làm balance tăng). Đúng về mặt kế toán.
- Không có UNIQUE `(order_id)` → có thể có nhiều dòng credit cho 1 đơn (nếu confirm chạy nhiều lần) → **trừ credit nhiều lần**.

### 13.5 Admin

`admin/model/customer/customer.php::addTransaction()` (không nằm trong phạm vi file này nhưng cùng bảng) → event `mail.admin.customer.transaction` → `mail/transaction`.

---

## 14. COUPON & REWARD POINTS

### 14.1 Coupon

**Validation khi áp dụng** (`catalog/model/marketing/coupon.php::getCoupon(code)`):
1. `getCouponByCode(code)` → `WHERE code = ? AND status = 1`.
2. `date_start` = `0000-00-00` **hoặc** `< now`.
3. `date_end` = `0000-00-00` **hoặc** `> now`.
4. `coupon.total <= cart->getSubTotal()` (subtotal tối thiểu).
5. `uses_total = 0` **hoặc** `COUNT(coupon_history WHERE coupon_id) < uses_total`.
6. `logged = 1` → phải đăng nhập.
7. `uses_customer = 0` **hoặc** `COUNT(coupon_history WHERE coupon_id AND customer_id) < uses_customer`.
8. Nếu có `coupon_product` hoặc `coupon_category`: phải có ít nhất 1 product trong giỏ khớp (product trực tiếp hoặc qua `category_path`).
→ Trả `['product' => [product_id...]] + coupon_info` hoặc `[]`.

**Ghi ledger** (`coupon.confirm()`):
- Parse mã từ `order_total.title` giữa `(` và `)`.
- Re-validate `uses_total` / `uses_customer` (lần 2 — có thể đã bị người khác dùng).
- `INSERT coupon_history (coupon_id, order_id, customer_id, amount = order_total.value)` — `amount` **âm**.
- Fail → return `config_fraud_status_id` → order status bị đổi thành 8 (Denied).

**Xoá ledger** (`coupon.unconfirm()`): `DELETE coupon_history WHERE order_id`.

**API áp dụng:** `extension/opencart/api/coupon` (POST `coupon`) → validate customer session, cart có product, `total_coupon_status` bật, coupon hợp lệ → `session.coupon = code`.

### 14.2 Reward points — DEAD CODE

- `customer->getRewardPoints()` query `customer_reward` — **bảng không tồn tại** → SQL error hoặc 0.
- `total/reward.php::confirm()` load `account/reward` — **model không tồn tại** → fatal error khi đơn vào processing/complete **nếu** có dòng `order_total` code `reward`.
- `cart` query `product_reward` — **bảng không tồn tại** → `reward = 0`.
- `total_reward_status` không có trong seed → extension tắt mặc định.

**Đã kiểm chứng:** `grep -c customer_reward system/helper/db_schema.php` = 0; `grep -c customer_reward .ba/db_schema.json` = 0; `grep -c product_reward system/helper/db_schema.php` = 0; `find . -name reward.php -path "*model*"` chỉ trả `extension/opencart/catalog/model/total/reward.php`.

> **Lưu ý phối hợp tài liệu:** `.ba/03-cart-checkout.md` §6.2 mô tả reward theo **ý định thiết kế** (như thể `customer_reward` tồn tại). Tài liệu này ghi nhận **trạng thái thực tế của code alpha**: reward là dead code. Khi rebuild, hãy dùng 03 làm đặc tả nghiệp vụ mong muốn và 04 làm danh sách lỗi phải sửa.

→ **Khuyến nghị rebuild:** thiết kế lại reward ledger (`customer_reward` với `points`, `order_id`, `description`, `date_added`) và bỏ cơ chế parse title.

---

## 15. EMAILS & NOTIFICATIONS

### 15.1 Cơ chế: task queue, không gửi đồng bộ

Mọi email được **enqueue** vào bảng `task`, không gửi ngay:

```php
$task_data = [
  'code'   => 'mail_order',              // UNIQUE theo code (addTask xoá task cũ cùng code)
  'action' => 'task/system/mail',
  'args'   => ['to'=>..., 'from'=>..., 'sender'=>..., 'subject'=>..., 'content'=>...]
];
model_setting_task->addTask($task_data);
```

`admin/model/setting/task.php::addTask()`:
```
deleteTaskByCode(code)      -- XOÁ task cũ cùng code!
INSERT task SET code, action, args=json_encode, status='pending', date_added=NOW(), date_modified=NOW()
```

> **Hệ quả nghiêm trọng:** vì `code` là duy nhất và task cũ bị xoá, **chỉ 1 email mỗi loại có thể pending tại một thời điểm**. Nếu 2 đơn được đặt trước khi task runner chạy → email của đơn thứ nhất **bị mất**. Đây là bug thiết kế. Rebuild phải dùng queue không dedupe (hoặc dedupe theo `code + entity_id`).

`admin/controller/task/system/mail.php::index(args)`:
- Validate `config_mail_engine` (rỗng → `error_engine`).
- Validate `to` (string hoặc array, mỗi phần tử `oc_validate_email` → `error_to`).
- Validate `from` (`error_from`), `sender` (`error_sender`), `reply_to` (`error_reply_to`), `subject` (`error_subject`), `content` (`error_content`).
- Gửi qua `Opencart\System\Library\Mail(engine, options)` với SMTP options từ config.
- Return `['success' => text_success]` hoặc `['error' => ...]`.

### 15.2 Bảng sự kiện → template

| Event trigger | Listener | Template | Điều kiện | Recipient |
|---|---|---|---|---|
| `catalog/model/checkout/order.addHistory/before` | `mail/order` (`index`) | `mail/order_add.twig` | `old_status == 0 && new_status != 0` | `order.email` |
| `catalog/model/checkout/order.addHistory/before` | `mail/order` (`index`) | `mail/order_history.twig` | `old_status != 0 && new_status != 0 && notify` | `order.email` |
| `catalog/model/checkout/order.addHistory/before` | `mail/order.alert` | `mail/order_alert.twig` | `old_status == 0 && new_status != 0 && 'order' ∈ config_mail_alert` | `config_email` + `config_mail_alert_email` |
| `admin/model/sale/returns.addHistory/after` | `mail/returns` | `mail/returns.twig` (admin) | `notify == 1` | `return.email` |
| `catalog/model/checkout/subscription.addSubscription/after` | `mail/subscription` | — | **body comment-out** | — |
| `catalog/model/account/customer.addTransaction/after` | `mail/transaction` | `mail/transaction.twig` | luôn | `customer.email` |
| `admin/model/customer/customer.addTransaction/after` | `mail/transaction` | `mail/transaction.twig` | luôn | `customer.email` |
| `catalog/model/account/customer.addCustomer/after` | `mail/register` | `mail/register.twig` | `config_customer_approval`? | `customer.email` |
| `catalog/model/account/customer.addCustomer/after` | `mail/register.alert` | `mail/register_alert.twig` | luôn | `config_email` |

### 15.3 Biến template `mail/order_add` (đơn mới)

| Biến | Nguồn |
|---|---|
| `logo` | `store_url . 'image/' . config_logo` nếu file tồn tại, else `''` |
| `title` | `sprintf(mail_text_subject, store_name, order_id)` |
| `text_greeting` | `sprintf(mail_text_greeting, order.store_name)` |
| `store`, `store_url` | store của đơn (multi-store aware) |
| `customer_id` | `order.customer_id` |
| `link` | `order.store_url . 'index.php?route=account/order.info&order_id=N'` |
| `download` | `order.store_url . 'index.php?route=account/download'` nếu có sản phẩm downloadable, else `''` |
| `order_id`, `date_added` | `date(date_format_short, strtotime(order.date_added))` |
| `payment_method`, `shipping_method` | `order.payment_method.name` / `order.shipping_method.name` |
| `email`, `telephone`, `ip` | từ order |
| `order_status` | `order_status.name` theo `order.language_id` |
| `comment` | `nl2br(order.comment)` |
| `payment_address`, `shipping_address` | format theo `*_address_format`, replace `{firstname}{lastname}{company}{address_1}{address_2}{city}{postcode}{zone}{zone_code}{country}`, normalize newline → `<br/>` |
| `products[]` | `order_product` + `option[]` (value cắt 20 ký tự + `..`; type `file` → tên upload) + `subscription` (mô tả trial/duration/cancel) + `price`/`total` format có thuế nếu `config_tax` |
| `totals[]` | `order_total` + `text` format |

### 15.4 Biến template `mail/order_history` (cập nhật)

`order_id`, `date_added`, `order_status` (theo language của order), `link` (chỉ khi `customer_id != 0`), `comment` = `strip_tags(comment)`, `store`, `store_url`.

### 15.5 Biến template `mail/order_alert` (cảnh báo admin)

`order_id`, `date_added`, `order_status` (theo `config_language_id`), `products[]` (option + subscription + `total` html_entity_decode), `totals[]` (`value` html_entity_decode), `comment` = `nl2br(order.comment)`, `store`, `store_url`.

### 15.6 Language & currency của email

- **Language:** luôn theo `order.language_id` (không phải language hiện tại của khách hay admin).
  - `getLanguage(order.language_id)` → `code`; fallback `config_language`.
  - Load với prefix `'mail'`: `load->language('default', 'mail', $code)`, `load->language('mail/order_add', 'mail', $code)` → key thành `mail_text_subject`, `mail_text_greeting`, ...
  - `language->all('mail')` trả toàn bộ biến đã load → merge vào `$data`.
- **Currency:** `currency->format(amount, order.currency_code, order.currency_value)`.
- **Store:** nếu `order.store_id != 0` → load `setting/store` để lấy `config_logo`, `name`, `url` của store đó; `from` = `config_email` của store đó (fallback global).

### 15.7 `notify` flag

| Ngữ cảnh | Ý nghĩa |
|---|---|
| `addHistory(notify)` | Gửi email cập nhật **chỉ khi** đơn đã có status trước đó. Lần đầu luôn gửi. |
| `order_history.notify` | Hiển thị comment cho khách trong `account/order.info` (nếu 0 → comment bị ẩn). |
| `return_history.notify` | Trigger email return. |
| `subscription_history.notify` | Dự kiến trigger email subscription (không hoạt động). |

### 15.8 Failed email

- Nếu `config_mail_engine` rỗng → task trả `error_engine`, task status = `failed` (do runner set), **không retry**.
- Nếu `Mail->send()` throw exception → task runner bắt và set `failed`.
- Không có dead-letter queue, không có alert khi email fail.
- Vì task bị dedupe theo `code`, email fail của đơn A có thể bị xoá bởi task của đơn B → **mất email**.

---

## 16. VALIDATION RULES & ERROR KEYS

### 16.1 Checkout — `checkout/payment_method`

| Điều kiện | Error key | Message (en-gb) |
|---|---|---|
| `!cart->hasProducts()` HOẶC (`!cart->hasStock()` && `!config_stock_checkout`) HOẶC `!cart->hasMinimum()` | `redirect` → `checkout/cart` | — |
| `!session.customer` | `error_customer` | `Customer required!` |
| `config_checkout_payment_address && !session.payment_address` | `error_payment_address` | `Payment address required!` |
| `cart->hasShipping() && !session.shipping_address.address_id` | `error_shipping_address` | `Shipping address required!` |
| `cart->hasShipping() && !session.shipping_method` | `error_shipping_method` | `Shipping method required!` |
| `post.payment_method` không khớp `session.payment_methods[a].option[b]` | `error_payment_method` | `Payment method required!` |
| Không có payment method nào khả dụng | `error_no_payment` | `No Payment options are available. Please <a href="%s">contact us</a> for assistance!` |

### 16.2 Checkout — `extension/opencart/checkout/shipping.quote`

| Điều kiện | Error key | Message |
|---|---|---|
| `!cart->hasProducts()` | `error.warning` | `error_product` |
| `!cart->hasShipping()` | `error.warning` | `error_no_shipping` (sprintf với contact url) |
| `country.postcode_required && !oc_validate_length(postcode, 2, 10)` | `error.postcode` | `error_postcode` |
| `!country_info` | `error.country` | `error_country` |
| `zone_total > 0 && !zone_id` | `error.address_zone` | `error_zone` |
| Không có shipping method nào | `error.warning` | `error_no_shipping` |

### 16.3 Checkout — `extension/opencart/checkout/shipping.save`

| Điều kiện | Error key |
|---|---|
| `post.shipping_method` rỗng hoặc không khớp `session.shipping_methods[a].quote[b]` | `error_shipping` |

### 16.4 Payment `confirm()` (cả 4 extension)

| Điều kiện | Error key | Message |
|---|---|---|
| `!session.order_id` | `error_order` | `Order not found! Please refresh the page.` |
| `session.order_id` nhưng order không tồn tại | `redirect` → `checkout/failure` + unset | — |
| `session.payment_method.code != '<code>.<option>'` | `error_payment_method` | `Payment method required!` |

### 16.5 Returns

Xem §11.1. Error keys: `error_order_id`, `error_firstname`, `error_lastname`, `error_email`, `error_telephone`, `error_product`, `error_model`, `error_reason`, `error_captcha`, `error_agree`.

### 16.6 Subscription cancel

| Điều kiện | Error key |
|---|---|
| `!login.validate` | `redirect` → login |
| subscription không tồn tại / không thuộc customer | `error_subscription` |
| `trial_remaining > 0` | `error_duration` (sprintf với `trial_remaining + remaining`) |
| `remaining > 0` | `error_duration` (sprintf với `remaining`) |
| status đã canceled | `error_canceled` |

### 16.7 Kiểm tra đầu vào checkout (`checkout/confirm.php`)

`$status` (điều kiện tạo order) = AND của:
1. `customer.isLogged() || !config_customer_price`
2. `isset(session.customer)`
3. `cart->hasProducts()`
4. `cart->hasStock() || config_stock_checkout`
5. `cart->hasMinimum()`
6. Nếu `cart->hasShipping()`: `isset(session.shipping_address.address_id)` && `isset(session.shipping_method)`
7. `!config_checkout_payment_address || isset(session.payment_address)`
8. `isset(session.payment_method)`
9. `!config_checkout_id || !empty(session.agree)`

Nếu `$status = false` → **không tạo order**, `data.payment = ''`, template hiển thị nút disabled.

### 16.8 Admin

| Route | Error key |
|---|---|
| `sale/order.createInvoiceNo` | `error_permission`, `error_order`, `error_invoice_no` |
| `sale/order.delete` | `error_permission` |
| `sale/order.call` | `error_permission`, `error_api` |
| `sale/returns.addHistory` | `error_permission`, `error_return` |
| `extension/opencart/payment/*.save` | `error_permission` |
| `extension/opencart/shipping/*.save` | `error_permission` |
| `extension/opencart/total/*.save` | `error_permission` |

### 16.9 Task `task/system/mail`

`error_engine`, `error_to`, `error_from`, `error_sender`, `error_reply_to`, `error_subject`, `error_content`.

### 16.10 Task `task/admin/subscription`

`error_subscription`, `error_store`, `error_language`, `error_currency`, `error_customer`, `error_payment_address`, `error_shipping_address`, `error_shipping_method`, `error_payment_method`, `error_subscription_plan`, `error_product`, `error_option`, `error_extension`.

---

## 17. SEQUENCE DIAGRAMS

### 17.1 Đặt hàng đầy đủ (happy path, COD)

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant CH as checkout/checkout
    participant CF as checkout/confirm
    participant PM as checkout/payment_method
    participant SM as checkout/shipping_method
    participant CART as cart (library)
    participant TAX as tax (library)
    participant OM as model checkout/order
    participant DB as MySQL
    participant COD as payment/cod
    participant EV as event: mail/order
    participant TQ as task queue

    C->>CH: GET checkout/checkout
    CH->>CART: hasProducts / hasStock / hasMinimum
    CH->>SM: render shipping_method block
    SM->>SM: getMethods(shipping_address)
    CH->>PM: render payment_method block
    PM->>PM: getMethods(payment_address)
    CH->>CF: render confirm block

    Note over CF: TẠO ORDER (side-effect)
    CF->>CART: getTotals(&totals,&taxes,&total)
    CART->>TAX: getRates per product
    CF->>CF: build order_data (customer, addresses,<br/>payment_method, shipping_method, currency, ip)
    CF->>OM: addOrder(order_data)
    OM->>DB: INSERT order (order_status_id=0, invoice_no=0)
    OM->>DB: INSERT order_product (+order_option, +order_subscription)
    OM->>DB: INSERT order_total (mỗi dòng)
    OM-->>CF: order_id
    CF->>CF: session.order_id = order_id
    CF-->>C: HTML confirm + payment form

    C->>PM: POST payment_method.save {payment_method: "cod.cod"}
    PM->>PM: validate session.payment_methods["cod"].option["cod"]
    PM->>PM: session.payment_method = option
    PM-->>C: {"success": "..."}

    C->>COD: POST payment/cod.confirm
    COD->>OM: getOrder(session.order_id)
    COD->>COD: validate payment_method.code == "cod.cod"
    COD->>EV: (before hook) addHistory(...)
    EV->>OM: getOrder → old_status = 0
    EV->>EV: old==0 && new!=0 → add()
    EV->>TQ: addTask(mail_order, order_add.twig)
    EV->>TQ: addTask(mail_alert, order_alert.twig)
    COD->>OM: addHistory(order_id, 1)
    OM->>DB: (fraud check: 1 ∈ F → chỉ chạy nếu !safe && !override)
    OM->>DB: (old=0 ∉ F, new=1 ∈ F → TRỪ KHO)  ← lần duy nhất trừ kho
    Note over OM,DB: ⚠ vì 1 ∈ F (seed), lần sau 1→5 sẽ KHÔNG trừ kho nữa
    OM->>DB: UPDATE order SET order_status_id=1
    OM->>DB: INSERT order_history (status=1, notify=0)
    OM-->>COD: history_id
    COD-->>C: {"redirect": "checkout/success"}

    C->>CH: GET checkout/success
    CH->>CART: clear()
    CH->>CH: unset session order_id, payment_method, shipping_method, comment, agree, coupon, reward
    CH-->>C: trang cảm ơn

    TQ->>TQ: task runner → task/system/mail
    TQ-->>C: email order_add
```

### 17.2 Payment callback thành công (gateway)

```mermaid
sequenceDiagram
    autonumber
    participant GW as Payment Provider
    participant CB as extension/<ext>/payment/<code>.callback
    participant OM as model checkout/order
    participant DB as MySQL
    participant EV as event: mail/order
    participant TQ as task queue
    participant SUB as model checkout/subscription

    GW->>CB: POST callback (transaction_id, status, signature)
    CB->>CB: verify signature / amount / currency
    alt signature invalid
        CB-->>GW: 400 / error
    else valid & success
        CB->>OM: getOrder(order_id)
        CB->>OM: editTransactionId(order_id, transaction_id)
        OM->>DB: UPDATE order SET transaction_id
        CB->>EV: (before) addHistory(order_id, 2)
        EV->>OM: getOrder → old_status
        alt old_status == 0
            EV->>TQ: addTask(mail_order, order_add)
            EV->>TQ: addTask(mail_alert, order_alert)
        else old_status != 0 && notify
            EV->>TQ: addTask(mail_history, order_history)
        end
        CB->>OM: addHistory(order_id, 2, comment, notify)
        OM->>DB: fraud check
        OM->>DB: coupon.confirm / reward.confirm / credit.confirm
        OM->>DB: UPDATE product.quantity -= qty (subtract=1)
        OM->>DB: UPDATE product_option_value.quantity -= qty
        OM->>DB: UPDATE order SET order_status_id=2
        OM->>DB: INSERT order_history
        CB-->>GW: 200 OK
    end
```

### 17.3 Payment callback thất bại

```mermaid
sequenceDiagram
    autonumber
    participant GW as Payment Provider
    participant CB as payment callback
    participant OM as model checkout/order
    participant DB as MySQL
    participant C as Customer

    GW->>CB: POST callback (status=failed, reason)
    CB->>OM: getOrder(order_id)
    alt order not found
        CB-->>GW: 404
    else order tồn tại
        CB->>OM: addHistory(order_id, config_failed_status_id=7, "Payment failed: <reason>", notify=true)
        OM->>DB: old_status ∈ F? (nếu đang Processing → 7 ∉ F)
        OM->>DB: HOÀN KHO (+qty, subtract=1)
        OM->>DB: coupon.unconfirm / reward.unconfirm / credit.unconfirm
        OM->>DB: UPDATE order SET order_status_id=7
        OM->>DB: INSERT order_history (status=7, notify=1)
        CB-->>GW: 200 OK
        OM-->>C: (email order_history nếu notify)
    end
    Note over C: Nếu khách quay lại checkout/failure:<br/>chỉ render trang lỗi, KHÔNG đổi status, KHÔNG xoá cart
```

### 17.4 Admin đổi status với notify

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant AC as sale/order (hoặc api/order)
    participant OM as model checkout/order
    participant DB as MySQL
    participant EV as event: mail/order
    participant TQ as task queue
    participant TR as task runner
    participant M as Mail library

    A->>AC: POST đổi status (order_id, order_status_id, comment, notify=1)
    AC->>AC: user->hasPermission('modify','sale/order')
    AC->>EV: addHistory(order_id, new_status, comment, true)
    EV->>OM: getOrder → old_status
    alt old_status == 0
        EV->>TQ: addTask(mail_order, order_add)
    else old_status != 0 && notify
        EV->>TQ: addTask(mail_history, order_history)
    end
    EV-->>AC: (return)
    AC->>OM: addHistory(...)
    OM->>DB: fraud check (nếu new ∈ F và !safe && !override)
    OM->>DB: transition A/B/C/D (trừ/hoàn kho, subscription, redeem)
    OM->>DB: UPDATE order SET order_status_id
    OM->>DB: INSERT order_history
    AC-->>A: {"success": "..."}
    TR->>TQ: poll pending tasks
    TR->>M: send(to, from, sender, subject, content)
    M-->>A: (async)
```

### 17.5 Subscription billing cycle

```mermaid
sequenceDiagram
    autonumber
    participant CRON as cron runner (oc_cron)
    participant CS as cron/subscription
    participant TA as task/admin/subscription
    participant TC as task/catalog/subscription.confirm
    participant OM as model checkout/order
    participant DB as MySQL

    Note over CRON: oc_cron.status = 0 (TẮT mặc định)
    CRON->>CS: index(cron_id, code, cycle, date_added, date_modified)
    CS->>TA: addTask({code:'subscription', action:'task/admin/subscription'})
    TA->>DB: SELECT subscription WHERE date_next <= NOW()<br/>AND subscription_status_id = active
    loop mỗi subscription
        alt (trial_status && trial_remaining) || (!duration && remaining)
            TA->>TC: addTask({code:'subscription', action:'task/catalog/subscription.confirm',<br/>args:{subscription_id}})
        end
    end
    Note over TC: ❌ CONTROLLER KHÔNG TỒN TẠI → task fail
    TC--xTA: (không có gì xảy ra)

    Note over TA: task/admin/subscription.confirm (WIP, không được gọi)
    TA->>DB: validate store/language/currency/customer/addresses/methods/plan
    TA->>TA: createStoreInstance(store_id, language, currency)
    TA->>TA: rebuild cart từ subscription_product + subscription_option
    TA->>TA: getTotals()
    TA->>TA: load extension/<ext>/cron/<code>  ❌ không tồn tại
    TA->>DB: addHistory(subscription, failed_status=6, text_log)  ⚠ luôn fail
    TA->>DB: addLog(subscription, undefined_key, undefined_value)
    TA->>TA: cart.clear(), session.destroy()
    TA->>OM: addOrder(order_data)  (subscription_id != 0)
    OM->>DB: INSERT order + order_product + order_total
```

### 17.6 Return request

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant RC as account/returns
    participant RM as model account/returns
    participant DB as MySQL
    actor A as Admin
    participant ARC as sale/returns
    participant ARM as model sale/returns
    participant EV as event: admin mail/returns
    participant TQ as task queue

    C->>RC: GET account/returns.add?order_id=1&product_id=5
    RC->>RC: return_token = oc_token(26) → session
    RC->>RC: prefill từ order + product + customer
    RC-->>C: form

    C->>RC: POST account/returns.save
    RC->>RC: validate return_token
    RC->>RC: validate order_id, firstname(1..32), lastname(1..32),<br/>email, telephone(3..32 nếu required),<br/>product(1..255), model(1..64), reason, captcha, agree
    alt có lỗi
        RC-->>C: {"error": {field: msg}}
    else hợp lệ
        RC->>RM: addReturn(post_info)
        RM->>DB: INSERT return (return_status_id = config_return_status_id = 2)
        RC->>RC: unset session.return_token
        RC-->>C: {"redirect": "account/returns.success"}
    end

    A->>ARC: POST sale/returns.addHistory {return_status_id, comment, notify}
    ARC->>ARM: addHistory(return_id, status, comment, notify)
    ARM->>DB: UPDATE return SET return_status_id, date_modified=NOW()
    ARM->>DB: INSERT return_history (status, notify, comment=strip_tags, date_added)
    ARM->>EV: (after hook)
    alt notify == 1
        EV->>EV: load return + order + language
        EV->>TQ: addTask({code:'mail_return', action:'task/system/mail',<br/>to: return.email, content: returns.twig})
    end
    ARC-->>A: {"success": "..."}
```

---

## 18. STATE DIAGRAMS

### 18.1 Order status

```mermaid
stateDiagram-v2
    [*] --> Draft: addOrder()
    Draft: Draft (order_status_id = 0)<br/>invoice_no = 0

    state "Ngoài F" as OUT {
        Pending: 1 Pending
        Canceled: 7 Canceled
        Denied: 8 Denied
        CanceledReversal: 9 Canceled Reversal
        Failed: 10 Failed
        Refunded: 11 Refunded
        Chargeback: 13 Chargeback
        Expired: 14 Expired
        Processed: 15 Processed
        Voided: 16 Voided
    }
    state "Trong F \\ C" as INF {
        Processing: 2 Processing
        Reversed: 12 Reversed
    }
    state "Trong C" as COMP {
        Shipped: 3 Shipped
        Complete: 5 Complete
    }

    Draft --> OUT: addHistory (new ∉ F)
    Draft --> INF: addHistory (new ∈ F\\C)<br/>+redeem +trừ kho
    Draft --> COMP: addHistory (new ∈ C)<br/>+redeem +trừ kho +tạo subscription

    OUT --> INF: +redeem +trừ kho
    OUT --> COMP: +redeem +trừ kho +tạo subscription
    INF --> COMP: +tạo subscription
    COMP --> INF: +suspend subscription
    COMP --> OUT: +hoàn kho +unconfirm +suspend
    INF --> OUT: +hoàn kho +unconfirm

    INF --> INF: chỉ ghi history
    COMP --> COMP: chỉ ghi history
    OUT --> OUT: chỉ ghi history

    note right of COMP
        config_complete_status = [5,3]
        config_processing_status = [5,1,2,12,3]
        F = processing ∪ complete = {5,1,2,3,12}
    end note
```

### 18.2 Subscription status

```mermaid
stateDiagram-v2
    [*] --> Pending: tạo subscription (status_id = 0 → chưa set)
    Pending --> Active: order vào complete<br/>addHistory(config_subscription_active_status_id=2)
    Active --> Suspended: order ra khỏi complete<br/>addHistory(config_subscription_suspended_status_id=4)
    Suspended --> Active: order vào complete lại
    Active --> Cancelled: customer cancel<br/>(chỉ khi remaining = 0 và trial_remaining = 0)
    Active --> Failed: billing task fail<br/>addHistory(config_subscription_failed_status_id=6)
    Active --> Expired: (không code nào set) status 3
    Active --> Denied: (không code nào set) status 7
    Cancelled --> [*]
    Failed --> Active: (không có retry)
    Expired --> [*]
    Denied --> [*]

    note right of Active
        Billing: date_next <= NOW()
        và (trial_status && trial_remaining)
        || (!duration && remaining)
        ⚠ logic sai + controller đích không tồn tại
    end note
```

### 18.3 Return status

```mermaid
stateDiagram-v2
    [*] --> AwaitingProducts: addReturn()<br/>return_status_id = config_return_status_id = 2
    AwaitingProducts --> Pending: admin addHistory(1)
    AwaitingProducts --> Complete: admin addHistory(3)
    Pending --> AwaitingProducts: admin addHistory(2)
    Pending --> Complete: admin addHistory(3)
    Complete --> Pending: admin addHistory(1)
    Complete --> AwaitingProducts: admin addHistory(2)
    Complete --> [*]

    note right of AwaitingProducts
        Không có guard transition.
        Không có stock/refund effect.
        notify=1 → email returns.twig
    end note
```

---

## 19. EDGE CASES

### 19.1 Duplicate order submit

| Kịch bản | Hành vi |
|---|---|
| Khách refresh trang checkout | `confirm.php` thấy `session.order_id` đã có + `order_status_id == 0` → `editOrder()` (void + rebuild). Không tạo đơn mới. |
| Khách bấm "Confirm" 2 lần | Lần 1: `addHistory(order_id, 1)`. Lần 2: `session.order_id` đã bị unset bởi `checkout/success` (nếu đã redirect) → `error_order`. Nếu redirect chưa xảy ra: `addHistory` lần 2 với cùng status `1` → `old=1 ∈ F`, `new=1 ∈ F` → **không trừ kho lần nữa**, nhưng **vẫn tạo thêm 1 dòng `order_history`** và **vẫn gửi email** (nếu `notify`). |
| Payment callback gọi 2 lần (retry) | Nếu status đích ∈ F → idempotent về kho, **không** idempotent về `order_history` và email. Nếu status đích ∉ F (vd 7 Canceled) → **hoàn kho 2 lần**. |
| `editOrder()` sau khi đã void | `order_status_id = 16` → `confirm.php` không gọi `editOrder` nữa → order giữ giá cũ dù giỏ đã đổi. **Bug.** |

### 19.2 Stock race

- Không có `SELECT ... FOR UPDATE`, không có transaction, không có `WHERE quantity >= N`.
- 2 khách mua cùng lúc sản phẩm còn 1 → cả 2 đều thành công, `quantity = -1`.
- `cart->hasStock()` chỉ kiểm tra tại thời điểm render (đọc `product.quantity`), không lock.
- `config_stock_checkout = 0` (seed) → chặn checkout khi `stock_status = false`; nhưng đây là check tại thời điểm render, không phải tại thời điểm trừ kho.
- **Khuyến nghị rebuild:** dùng `UPDATE ... WHERE quantity >= N` + kiểm tra affected rows, hoặc pessimistic lock, hoặc reserve stock.

### 19.3 Price changed after order

- `order_product.price` là snapshot → đơn giữ giá cũ. ✔
- Nhưng `confirm.php` tính lại totals mỗi lần render → nếu giá đổi giữa lúc render confirm và lúc bấm Confirm, order đã tạo với giá cũ (vì `editOrder` không chạy khi status != 0).
- Không có revalidation giá phía server khi payment confirm.

### 19.4 Currency mismatch

- Order lưu `currency_code` + `currency_value` tại thời điểm đặt.
- Nếu tỷ giá đổi sau đó → order vẫn hiển thị theo tỷ giá cũ (đúng).
- Nếu khách đổi currency giữa lúc render confirm và lúc bấm Confirm → order giữ currency cũ; payment gateway có thể charge theo currency mới → **lệch**.
- Không có kiểm tra `session.currency == order.currency_code` trong `confirm()`.

### 19.5 Deleted product

- `order_product` giữ snapshot (name, model, price) → hiển thị OK.
- `account/order.info` link tới `product/product?product_id=X` → 404 nếu product đã xoá.
- `subscription` billing: `model_catalog_product->getProduct(product_id)` fail → `error_product` → subscription không bill được.
- `download`: `product_to_download` bị xoá → mất quyền tải (join fail).

### 19.6 Partial refund

**Không hỗ trợ.** Không có bảng refund, không có `order_product.refunded_quantity`.
- Chỉ có đổi status; hoàn kho **toàn bộ** quantity khi ra khỏi F.
- `Refunded (11)` là status toàn đơn.

### 19.7 Failed email

- Task queue dedupe theo `code` → email có thể bị mất (xem §15.1).
- Không retry, không dead-letter, không alert.
- `config_mail_engine` rỗng (seed) → **tất cả email fail** trên store mới cho tới khi admin cấu hình SMTP/mail.

### 19.8 Order bị xoá khi đang có subscription

`deleteOrder()` không xoá `subscription`. `subscription.order_id` trỏ tới order không tồn tại → `account/subscription.info` hiển thị link hỏng; billing task fail ở `getOrder()`.

### 19.9 Coupon dùng đồng thời

- `coupon.confirm()` re-check `uses_total`/`uses_customer` tại thời điểm confirm → nếu 2 đơn cùng confirm đồng thời, cả 2 có thể pass (race) → vượt `uses_total`.
- Không có UNIQUE constraint trên `coupon_history(order_id)`.

### 19.10 Credit âm

- `credit` total cap `min(balance, $total)` → không thể âm.
- Nhưng nếu `confirm()` chạy nhiều lần (status oscillation) → trừ credit nhiều lần → balance âm.

### 19.11 Tax rate không khớp geo zone

- `tax_rate.geo_zone_id = 0` → **không bao giờ khớp** (xem §7.2) → thuế = 0 dù đã cấu hình.
- `zone_to_geo_zone` không có row cho country → rate bị loại.
- Customer group không có trong `tax_rate_to_customer_group` → rate bị loại.

### 19.12 Subscription với `semi_month`

- `date_next` = `1970-01-01` (strtotime fail) → billing task chọn ngay lập tức (date_next <= NOW).
- `task/admin/subscription.confirm` xử lý `semi_month` = `strtotime("2 weeks")` nhưng không dùng để set `date_next`.

### 19.13 Return cho đơn người khác

- `addReturn()` không kiểm tra `order_id` thuộc customer → bất kỳ khách đăng nhập nào cũng tạo được return cho order_id bất kỳ.

### 19.14 Download path traversal

- `DIR_DOWNLOAD . filename` không `realpath` → có thể đọc file ngoài thư mục download.

### 19.15 Order của guest

- `customer_id = 0`.
- `account/order.getOrder()` yêu cầu `customer_id != 0` → guest **không thể** xem lại đơn.
- `account/order.getOrders()` cũng yêu cầu `customer_id = current` → guest không thấy gì.
- Email `order_add` vẫn gửi link `account/order.info` → khách phải đăng nhập (nhưng không có account) → **link chết**.
- `config_checkout_guest = 1` (seed) → guest checkout được bật nhưng không có cơ chế tra cứu đơn.

### 19.16 Order status 0

- `account/order` filter `order_status_id > 0` → draft order **không hiển thị**.
- `download` filter theo `config_complete_status` → draft không tải được.
- `getTotalOrdersBySubscriptionId` không filter status → đếm cả draft.

---

## 20. EVENTS & EXTENSION POINTS

### 20.1 Event triggers liên quan domain (seed `oc_event`)

| Code | Trigger | Action | Mô tả |
|---|---|---|---|
| `activity.order.add` | `catalog/model/checkout/order.addHistory/before` | `event/activity.addHistory` | Ghi activity log |
| `mail.order` | `catalog/model/checkout/order.addHistory/before` | `mail/order` | Email đơn mới / cập nhật |
| `mail.order.alert` | `catalog/model/checkout/order.addHistory/before` | `mail/order.alert` | Email cảnh báo admin |
| `mail.subscription` | `catalog/model/checkout/subscription.addSubscription/after` | `mail/subscription` | (body comment-out) |
| `activity.return.add` | `catalog/model/account/returns.addReturn/after` | `event/activity.addReturn` | Activity log |
| `mail.admin.return` | `admin/model/sale/returns.addHistory/after` | `mail/returns` | Email return |
| `mail.customer.transaction` | `catalog/model/account/customer.addTransaction/after` | `mail/transaction` | Email biến động credit |
| `mail.admin.customer.transaction` | `admin/model/customer/customer.addTransaction/after` | `mail/transaction` | Email biến động credit (admin) |

### 20.2 Framework event pattern

Mọi public method của Model/Controller đều có thể bị hook:
- `model/<route>/before` — trước khi gọi, args by reference → có thể mutate.
- `model/<route>/after` — sau khi gọi, có `$output` by reference.
- `controller/<route>/before` / `after`
- `view/<route>/before` / `after`
- `language/<route>/before` / `after`
- `config/<route>/before` / `after`

Ví dụ: `catalog/model/checkout/order.addHistory/before` nhận `(&$route, &$args)` với `$args = [order_id, order_status_id, comment, notify, override]`.

### 20.3 Extension points (hợp đồng mở rộng)

| Loại | Contract | Nơi gọi |
|---|---|---|
| `payment` | `getMethods(array $address): array` | `model_checkout_payment_method->getMethods()` |
| `payment` | controller `index(): string`, `confirm(): void` | `checkout/confirm` render + JS |
| `payment` | `cron(subscription_id)` (dự kiến) | `task/admin/subscription.confirm` |
| `shipping` | `getQuote(array $address): array` | `model_checkout_shipping_method->getMethods()` |
| `total` | `getTotal(array &$totals, array &$taxes, float &$total): void` | `model_checkout_cart->getTotals()` |
| `total` | `confirm(array $order_info, array $order_total): int` (optional) | `addHistory` transition A |
| `total` | `unconfirm(array $order_info): void` (optional) | `addHistory` transition C |
| `total` | controller `api/<code>` (optional) | `admin/controller/sale/order.info` (tab) |
| `fraud` | `check(array $order_info): int` (trả status id hoặc 0) | `addHistory` bước 3 |
| `fraud` | controller `order` (optional) | admin order tab |
| `captcha` | controller `index`, `validate` | returns, review, contact |
| `api` | `extension/<ext>/api/<code>` | `startup/api` whitelist |

### 20.4 Đăng ký extension

1. Row trong `oc_extension` (`extension`, `type`, `code`).
2. Row trong `oc_setting` với prefix `<type>_<code>_` (status, sort_order, …).
3. `startup/extension` (catalog) đăng ký autoloader + template + language + config path cho mọi extension trong `oc_extension`:
   ```php
   $extension = str_replace(['_','/'], ['','\\'], ucwords($result['code'], '_/'));
   autoloader->register('Opencart\Catalog\Controller\Extension\\' . $extension, DIR_EXTENSION . $code . '/catalog/controller/');
   autoloader->register('Opencart\Catalog\Model\Extension\\' . $extension, DIR_EXTENSION . $code . '/catalog/model/');
   autoloader->register('Opencart\System\Library\Extension\\' . $extension, DIR_EXTENSION . $code . '/system/library/');
   template->addPath('extension/' . $code, DIR_EXTENSION . $code . '/catalog/view/template/');
   language->addPath('extension/' . $code, DIR_EXTENSION . $code . '/catalog/language/');
   config->addPath('extension/' . $code, DIR_EXTENSION . $code . '/system/config/');
   ```
   → **Mọi row trong `oc_extension` đều được register**, không chỉ extension đã cài. Không có khái niệm "installed" riêng.

---

## 21. LỖI & KHOẢNG TRỐNG CỦA BẢN ALPHA (BẮT BUỘC ĐỌC)

Đây là danh sách các điểm **code không khớp schema / không hoạt động**. Team rebuild phải quyết định: sửa theo ý định, hay bỏ tính năng.

### 21.1 `order_product.reward` không tồn tại

`addProduct()` ghi `reward` nhưng bảng không có cột.
**Ảnh hưởng:** INSERT fail trên MySQL strict → **không thể tạo đơn**.
**Fix:** bỏ `reward` khỏi INSERT, hoặc thêm cột `reward int(11) default 0`.

### 21.2 Reward points là dead code

- Bảng `customer_reward` không tồn tại.
- Model `catalog/model/account/reward.php` không tồn tại.
- Bảng `product_reward` không tồn tại.
- `total_reward_status` không có trong seed.
**Ảnh hưởng:** `getRewardPoints()` SQL error; `total/reward.php::confirm()` fatal error khi đơn vào F **nếu** có dòng `order_total` code `reward`.
**Fix:** thiết kế lại toàn bộ, hoặc xoá extension `reward` khỏi codebase.

### 21.3 `addOrder()` bỏ qua custom fields

`order.custom_field`, `payment_custom_field`, `shipping_custom_field` có trong schema, `editOrder()` cũng không ghi, nhưng `admin/controller/sale/order.php` đọc `$order_info['custom_field']` và `admin/controller/task/admin/subscription.php` truyền `custom_field` vào `order_data`.
**Ảnh hưởng:** custom field của khách và địa chỉ bị mất.
**Fix:** thêm 3 cột vào INSERT/UPDATE với `json_encode`.

### 21.4 Seed `config_processing_status` chứa `1` (Pending) và `5` (Complete)

`config_processing_status = ["5","1","2","12","3"]`, `config_complete_status = ["5","3"]` → `F = {5,1,2,3,12}`.
**Ảnh hưởng:** `Pending → Complete` **không trừ kho** (vì `1 ∈ F`). Đơn COD có status mặc định 1 → khi admin chuyển sang Complete, kho không bị trừ.
**Fix:** `config_processing_status` chỉ nên chứa status "đang xử lý" thực sự (`2`, `12`), không chứa `1`, `3`, `5`. Hoặc dùng cờ `stock_deducted` trên order.

### 21.5 Billing subscription bị hỏng

- `task/admin/subscription.index()` tạo task action `task/catalog/subscription.confirm` — **controller không tồn tại**.
- `task/admin/subscription.confirm()` tham chiếu biến không định nghĩa (`$key`, `$value`, `$payment_info`, `$price`, `$order_data`), gọi `extension/<ext>/cron/<code>` (không extension core nào có), và **luôn** `addHistory(failed)`.
- Điều kiện chọn subscription `(!duration && remaining)` sai logic.
- `oc_cron` row `subscription` có `status = 0` (tắt).
**Ảnh hưởng:** không có subscription nào được bill.
**Fix:** viết lại toàn bộ billing pipeline.

### 21.6 `semi_month` không được xử lý

`strtotime('+1 semi_month')` = false → `date_next = 1970-01-01`.
**Fix:** map `semi_month` → `+2 weeks` (như task billing đã làm).

### 21.7 Không có endpoint admin đổi trạng thái đơn

`admin/controller/sale/order.php` không có `save()` / `addHistory()`. Chỉ có `call()` bridge tới `api/order` (không tồn tại).
**Ảnh hưởng:** admin không thể đổi trạng thái đơn trong alpha.
**Fix:** thêm `sale/order.addHistory` gọi `model_checkout_order->addHistory()`.

### 21.8 `sale/order.call` bridge hỏng

`call()` tạo store instance, set `route = 'api/order'`, nhưng `catalog/controller/api/order.php` không tồn tại. `startup/api` whitelist `api/order` nhưng không có handler.
**Ảnh hưởng:** admin không tạo/sửa được đơn.
**Fix:** implement `api/order` controller với các method `add`, `edit`, `delete`, `history`, `info`.

### 21.9 Task dedupe theo `code` làm mất email

`addTask()` xoá task cũ cùng `code` → chỉ 1 email mỗi loại pending.
**Ảnh hưởng:** mất email khi nhiều đơn cùng lúc.
**Fix:** dedupe theo `(code, entity_id)` hoặc bỏ dedupe.

### 21.10 `editOrder()` void đơn làm mất khả năng cập nhật

Sau lần `editOrder()` đầu tiên, `order_status_id = 16` → `confirm.php` không gọi `editOrder` nữa.
**Ảnh hưởng:** giỏ thay đổi nhưng đơn draft giữ giá cũ.
**Fix:** `editOrder()` nên reset status về 0 sau khi void, hoặc `confirm.php` cho phép edit khi status == void.

### 21.11 `order_subscription.quantity` không được ghi

`addSubscription()` merge `['quantity' => qty]` nhưng INSERT không có cột `quantity` → luôn default 1.
**Ảnh hưởng:** subscription nhiều số lượng bị tính giá 1.
**Fix:** thêm `quantity` vào INSERT.

### 21.12 `getTransactionTotal()` cast `(int)`

`return (int)$query->row['total']` → mất phần thập phân.
**Fix:** `(float)`.

### 21.13 Download path traversal

`DIR_DOWNLOAD . filename` không `realpath`.
**Fix:** `realpath` + prefix check.

### 21.14 Return không kiểm tra quyền sở hữu order

`addReturn()` không verify `order_id` thuộc `customer_id`.
**Fix:** thêm check.

### 21.15 Không có payment method nào hỗ trợ subscription

Cả 4 extension core đều `if (cart->hasSubscription()) $status = false`.
**Ảnh hưởng:** không thể mua subscription.
**Fix:** cần gateway recurring.

### 21.16 `total_reward` / `total_handling` / `total_low_order_fee` không có seed

Thiếu `total_<code>_status` và `sort_order` → sort_order = 0, status = 0.
**Fix:** thêm seed hoặc default trong admin form.

### 21.17 Tax rate với `geo_zone_id = 0` không bao giờ khớp

`INNER JOIN` + `WHERE z2gz.country_id = X` → rate không có geo zone bị loại.
**Fix:** dùng `LEFT JOIN` + `(z2gz.zone_to_geo_zone_id IS NULL OR ...)`.

### 21.18 `tax` total bỏ qua giá trị âm

`if ($value > 0)` → nếu coupon/reward làm tax âm, phần âm không được trừ vào total.
**Fix:** luôn thêm dòng (kể cả âm) hoặc clamp đúng cách.

### 21.19 Coupon/reward parse từ `title`

`confirm()` parse mã/điểm từ chuỗi hiển thị `title` giữa `(` `)`. Đổi format language → hỏng.
**Fix:** lưu `coupon_code` / `reward_points` vào cột riêng của `order_total` (hoặc bảng phụ).

### 21.20 Reward title chứa số âm → confirm cộng điểm

`sprintf(text_reward, -$reward)` → `confirm()` parse số âm → `getRewardTotal >= -N` luôn đúng.
**Fix:** không âm hoá trong title; hoặc parse `abs()`.

### 21.21 `mail/subscription` body comment-out

Không gửi email khi tạo subscription.
**Fix:** implement.

### 21.22 `admin/controller/mail/subscription.php` không có event

Event `admin/controller/sale/subscription.addHistory/after` không có trong seed → không bao giờ chạy.
**Fix:** thêm event row.

### 21.23 Không có invoice PDF

Invoice chỉ là HTML.
**Fix:** thêm PDF renderer nếu cần.

### 21.24 `getDownload()` không filter store_id

Khác với `getDownloads()`.
**Fix:** thêm filter.

### 21.25 `order.total` không được cập nhật khi `editOrder()`

`editOrder()` UPDATE có `total` — OK. Nhưng `editOrder` không cập nhật `order_status_id` về 0 (xem 21.10).

### 21.26 Captcha không bao giờ bật cho returns

Seed `config_captcha_page = ["review","return","contact"]` (số ít `return`), nhưng `catalog/controller/account/returns.php:303,398` kiểm tra `in_array('returns', ...)` (số nhiều) → luôn false.
**Ảnh hưởng:** form return không có captcha dù đã bật.
**Fix:** thống nhất key (`returns`) trong seed và admin form.

### 21.27 `config_telephone_required = 0` mặc định

Trong khi `config_telephone_required` seed = 0, form return vẫn có field telephone nhưng không bắt buộc. Không phải bug, chỉ là cấu hình mặc định cần lưu ý khi test.

### 21.28 Nhiều cột `subscription` được query nhưng không tồn tại

`catalog/model/checkout/subscription.php::getSubscriptions()` và `admin/model/sale/subscription.php` filter/sort theo các cột **không có trong bảng `subscription`**:

| Cột được tham chiếu | Dùng ở | Thực tế |
|---|---|---|
| `s.order_product_id` | `filter_order_product_id` | chỉ có trên `subscription_product` |
| `s.customer_payment_id` | `filter_customer_payment_id` | không tồn tại |
| `s.reference` | `sort_data['reference']` | không tồn tại |
| `s.status` | `mail/subscription` | không tồn tại (dùng `subscription_status_id`) |
| `s.description` | `mail/subscription` | không tồn tại |
| `s.amount`, `s.type`, `s.payment_code` | `mail/subscription` (`addTransaction`) | không tồn tại |

**Ảnh hưởng:** bất kỳ filter/sort nào dùng các key này → SQL error `Unknown column`. `mail/subscription` (dù đã comment-out) sẽ fatal nếu bật.
**Fix:** thêm cột hoặc bỏ filter/sort; map `reference` → `subscription_id`.

### 21.29 `subscription_status_id` không được set khi tạo subscription

`checkout/subscription.addSubscription()` INSERT không có `subscription_status_id` → default 0. Sau đó `addHistory(active)` set = 2. Nếu bước `addHistory` fail (vd exception), subscription tồn tại với status 0 → không hiển thị ở `account/subscription` (filter `subscription_status_id > 0`) và không được billing.

---

## 22. CÂU HỎI MỞ / ĐIỂM CHƯA RÕ

1. **Ai được đổi trạng thái đơn trong production?** Alpha không có UI. Dự kiến: gateway callback + admin endpoint (chưa có). Cần quyết định kiến trúc.
2. **`config_processing_status` / `config_complete_status` nên chứa gì?** Seed hiện tại gây bug trừ kho. Cần định nghĩa lại ngữ nghĩa 2 tập.
3. **Idempotency của `addHistory()`?** Không có. Cần thiết kế (event id / status version / `stock_deducted` flag).
4. **Reward points có thuộc MVP?** Nếu có → thiết kế lại ledger. Nếu không → xoá extension.
5. **Voucher/gift certificate có thuộc MVP?** Không có trong 5.0. Cần quyết định.
6. **Subscription billing dùng payment gateway nào?** Core không có. Cần chọn provider + thiết kế `cron()` contract.
7. **Email queue có cần dedupe?** Hiện tại dedupe theo code làm mất email. Cần thiết kế lại.
8. **Partial refund / partial return?** Không có. Cần thiết kế nếu nghiệp vụ yêu cầu.
9. **Multi-currency payment:** gateway charge theo currency nào khi khách đổi currency giữa checkout? Cần lock currency tại thời điểm tạo order.
10. **Guest order lookup:** guest checkout được bật nhưng không có cách tra cứu. Cần thiết kế (order key + email).
11. **Invoice numbering:** có cần UNIQUE constraint + sequence table? Hiện tại race condition.
12. **Tax inclusive pricing:** `config_tax` chỉ ảnh hưởng hiển thị; giá nhập luôn exclusive. Có cần hỗ trợ nhập giá inclusive?
13. **`semi_month` frequency:** giữ hay bỏ? Nếu giữ, cần định nghĩa chính xác (2 tuần? 15 ngày?).
14. **Subscription cancel policy:** hiện tại chỉ cho huỷ khi remaining = 0. Có đúng nghiệp vụ?
15. **Return → refund tự động?** Hiện tại không. Có cần?

---

## PHỤ LỤC A — BẢNG SETTINGS LIÊN QUAN

| Key | Default | Ý nghĩa |
|---|---|---|
| `config_invoice_prefix` | `INV-<YYYY>-00` | Prefix hoá đơn |
| `config_order_status_id` | `1` | Status mặc định khi admin tạo đơn |
| `config_processing_status` | `["5","1","2","12","3"]` | Tập "đang xử lý" |
| `config_complete_status` | `["5","3"]` | Tập "hoàn tất" |
| `config_void_status_id` | `16` | Status void |
| `config_fraud_status_id` | `8` | Status fraud |
| `config_failed_status_id` | `7` | Status failed |
| `config_subscription_status_id` | `1` | Status subscription mặc định |
| `config_subscription_active_status_id` | `2` | Active |
| `config_subscription_expired_status_id` | `3` | Expired |
| `config_subscription_suspended_status_id` | `4` | Suspended |
| `config_subscription_canceled_status_id` | `5` | Cancelled |
| `config_subscription_failed_status_id` | `6` | Failed |
| `config_subscription_denied_status_id` | `7` | Denied |
| `config_return_status_id` | `2` | Status return khi tạo |
| `config_return_id` | `0` | Information page cho "agree" |
| `config_stock_checkout` | `0` | Cho checkout khi hết hàng |
| `config_stock_display` | `0` | Hiển thị số lượng tồn |
| `config_stock_warning` | `0` | Cảnh báo hết hàng |
| `config_tax` | `1` | Giá hiển thị đã gồm thuế |
| `config_tax_default` | `shipping` | Địa chỉ dùng tính thuế khi chưa có |
| `config_tax_customer` | `shipping` | Địa chỉ mặc định sau login |
| `config_customer_price` | `0` | Yêu cầu đăng nhập để xem giá |
| `config_checkout_guest` | `1` | Cho guest checkout |
| `config_checkout_payment_address` | `0` | Yêu cầu địa chỉ thanh toán riêng |
| `config_checkout_shipping_address` | `0` | Yêu cầu địa chỉ giao hàng riêng |
| `config_checkout_id` | `0` | Information page "terms" |
| `config_mail_engine` | `''` | Rỗng = không gửi email |
| `config_mail_parameter` | `''` | Tham số mail() |
| `config_mail_smtp_*` | `''` | SMTP host/username/password/port/timeout |
| `config_mail_alert` | (serialized) | Loại alert (`order`, `customer`, ...) |
| `config_mail_alert_email` | `''` | Email nhận alert (comma-separated) |
| `config_telephone_required` | `0` | Bắt buộc telephone |
| `config_captcha` | `basic` | Captcha engine |
| `config_captcha_page` | `["review","return","contact"]` | Trang dùng captcha (⚠ dùng `return` số ít, code returns kiểm tra `returns` số nhiều → không bao giờ bật) |
| `config_customer_group_id` | `1` | Group dùng tính thuế/giá |
| `config_store_id` | `0` | Store hiện tại |
| `config_language` / `config_language_id` | `en-gb` / `1` | Ngôn ngữ |
| `config_currency` | `GBP` | Currency gốc |
| `config_country_id` / `config_zone_id` | `222` / `3563` | Địa chỉ store (UK) |
| `config_weight_class_id` | `1` | Đơn vị weight |

## PHỤ LỤC B — BẢNG MÃ LỖI TỔNG HỢP

| Nhóm | Keys |
|---|---|
| Checkout | `error_customer`, `error_payment_address`, `error_shipping_address`, `error_shipping_method`, `error_payment_method`, `error_no_payment`, `error_order`, `error_product`, `error_no_shipping`, `error_postcode`, `error_country`, `error_zone`, `error_shipping` |
| Returns | `error_order_id`, `error_firstname`, `error_lastname`, `error_email`, `error_telephone`, `error_product`, `error_model`, `error_reason`, `error_captcha`, `error_agree` |
| Subscription | `error_subscription`, `error_duration`, `error_canceled` |
| Admin order | `error_permission`, `error_order`, `error_invoice_no`, `error_api` |
| Admin return | `error_permission`, `error_return` |
| Task mail | `error_engine`, `error_to`, `error_from`, `error_sender`, `error_reply_to`, `error_subject`, `error_content` |
| Task subscription | `error_subscription`, `error_store`, `error_language`, `error_currency`, `error_customer`, `error_payment_address`, `error_shipping_address`, `error_shipping_method`, `error_payment_method`, `error_subscription_plan`, `error_product`, `error_option`, `error_extension` |
| Download | `error_not_found`, `error_headers_sent` |

## PHỤ LỤC C — CHECKLIST IMPLEMENTATION CHO TEAM REBUILD

- [ ] Order table + snapshot fields (kể cả 3 cột custom_field)
- [ ] `addOrder()` với transaction DB + rollback
- [ ] `addHistory()` với idempotency (`stock_deducted` flag hoặc event id)
- [ ] State machine 2 tập rõ ràng (`processing` / `complete`), validate transition
- [ ] Stock decrement với `WHERE quantity >= N` + affected rows check
- [ ] Total pipeline với contract `getTotal(&$totals, &$taxes, &$total)`
- [ ] 9 total extension: sub_total, shipping, tax, coupon, credit, total, handling, low_order_fee (+ reward nếu redesign)
- [ ] Tax engine: 3 based, priority, geo zone, customer group, F/P, no rounding
- [ ] Payment extension contract + 4 core methods
- [ ] Shipping extension contract + 5 core methods
- [ ] Invoice number generation với UNIQUE constraint + sequence
- [ ] Email queue không dedupe theo code
- [ ] Return flow với ownership check
- [ ] Download với realpath guard + optional count/expiry
- [ ] Credit ledger với balance check + idempotency
- [ ] Subscription: plan resolution, order_subscription, subscription, date_next (kể cả semi_month), billing cron, cancel policy
- [ ] Admin endpoint đổi trạng thái đơn
- [ ] Guest order lookup
- [ ] Reward/voucher: quyết định có/không
