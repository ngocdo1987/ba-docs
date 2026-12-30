# BA Spec — Domain 02: Customer & Account (OpenCart 5.0.0.0 Alpha)

> Nguồn: reverse-engineering trực tiếp từ mã nguồn tại `upload/`.
> Mọi trích dẫn `file:line` là để dev rebuild đối chiếu, **không bắt buộc đọc PHP**.
> Prefix bảng: `oc_` (configurable). Mọi query storefront lọc `store_id = config_store_id` trừ khi ghi chú khác.

---

## 0. Tổng quan kiến trúc liên quan domain này

### 0.1 Mô hình "PHP endpoint + JS Web Component"

OpenCart 5.0.0.0 Alpha **không còn** render toàn bộ trang account bằng PHP. Có 3 loại route:

| Loại | Đặc điểm | Ví dụ |
|---|---|---|
| **HTML page** | Trả `$this->load->view(...)` đầy đủ layout (header/footer/column) | `account/order`, `account/download` |
| **JSON endpoint** | Trả `Content-Type: application/json`, body `{error:{...}, success, redirect, ...}` | `account/login.login`, `account/register.save` |
| **HTML partial** | Trả fragment HTML, được JS `load()` vào DOM | `account/order.history`, `account/wishlist.list` |
| **Binary** | `header()` + `readfile()` + `exit()` | `account/download.download` |

Danh sách account **không có** `catalog/controller/account/account.php` → route `account/account` (dashboard) **không tồn tại trong snapshot này** dù được link ở ~15 chỗ. Xem §24 Open Questions.

Danh sách `catalog/controller/account/address.php` **chỉ có** `save()` và `delete()` → route `account/address` (danh sách địa chỉ) trả 404; UI danh sách được render bởi `catalog/view/javascript/account/address_list.js` + `catalog/view/template/account/address_list.html`.

### 0.2 Cơ chế auth 2 lớp

1. **Session cookie** (`config session_name`, mặc định `OCSESSID`) → `session.data.customer_id`. Đây là auth thật.
2. **`customer_token`** — một chuỗi `oc_token(26)` sinh khi login/register thành công, lưu **cả** trong `session.data.customer_token` **và** được nhúng vào mọi URL account. `account/login.validate` so khớp cả hai.

`account/login.validate` (dùng làm guard nội bộ, không phải route public):

```php
return !(!$this->customer->isLogged()
      || (!isset($this->request->get['customer_token'])
          || !isset($this->session->data['customer_token'])
          || ($this->request->get['customer_token'] != $this->session->data['customer_token'])));
```

→ Điều kiện pass: `isLogged() === true` **AND** có query `customer_token` **AND** khớp `session.data.customer_token`.

**Hệ quả rebuild:** mọi trang account phải mang `&customer_token=...`; thiếu → redirect `account/login` kèm `session.data.redirect` = URL đích.

### 0.3 Tham số chung trên URL

| Param | Ý nghĩa | Ghi chú |
|---|---|---|
| `route` | `account/login.login` | dấu `.` phân tách controller/method |
| `language` | `en-gb` | luôn được thêm vào mọi `url->link()` |
| `customer_token` | 26 hex chars | bắt buộc với route được bảo vệ |
| `page` | int ≥ 1 | phân trang, limit cố định 10 |
| `register_token` / `login_token` / `reset_token` / `return_token` | 26 hex chars | CSRF token theo form |
| `code` | token trong email | password reset / 2FA unlock / GDPR confirm |

### 0.4 Quy ước lỗi

- JSON: `{"error": {"field": "message"}}` — nhiều field cùng lúc; `"error": "message"` (string) cho lỗi đơn.
- `redirect`: chuỗi URL tuyệt đối; JS **phải** điều hướng khi có key này.
- `success`: chuỗi HTML-safe message.
- Flash: `session.data.success` / `session.data.error` — đọc & xoá ở request kế tiếp.

---

## 1. Ma trận route / endpoint

### 1.1 Registration & session

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/register.token` | GET | none | – | `{"token":"<26hex>"}` |
| `account/register.save` | POST | none | `register_token` (query) | `{"error":{...}}` \| `{"redirect":"..."}` |
| `account/success` | GET | none | – | HTML (common/success) |
| `account/login.token` | GET | none | – | `{"token":"<26hex>"}` |
| `account/login.login` | POST | none | `login_token` (query) | `{"error":{...}}` \| `{"customer":{...},"redirect":"..."}` |
| `account/login.validate` | internal | – | `customer_token` | `bool` |
| `account/logout` | GET | none | – | HTML (sau self-redirect) |

### 1.2 Password

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/forgotten` | GET | none (logged → redirect) | – | HTML |
| `account/forgotten.confirm` | POST | none | – | `{"error":"..."}` \| `{"redirect":"..."}` |
| `account/forgotten.reset` | GET (`email`,`code`) | none | – | HTML \| redirect |
| `account/forgotten.password` | POST (`email`,`code`) | none | `reset_token` (query) | `{"error":{...}}` \| `{"redirect":"..."}` |
| `account/password` | GET | `login.validate` | `customer_token` | HTML |
| `account/password.save` | POST | `login.validate` | `customer_token` | `{"error":{...}}` \| `{"success":"..."}` |

### 1.3 Profile & address

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/edit` | GET | `login.validate` | `customer_token` | HTML |
| `account/edit.save` | POST | `login.validate` | `customer_token` | `{"error":{...}}` \| `{"success":"..."}` |
| `account/address` | GET | – | – | **404 (không có method `index`)** |
| `account/address.save` | POST (`address_id`? query) | `login.validate` | `customer_token` | `{"error":{...}}` \| `{"success":"..."}` \| `{"redirect":"..."}` |
| `account/address.delete` | GET (`address_id`) | `login.validate` | `customer_token` | `{"error":"..."}` \| `{"success":"..."}` |

### 1.4 Wishlist

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/wishlist` | GET | `login.validate` | `customer_token` | HTML |
| `account/wishlist.list` | GET/POST | `login.validate` | `customer_token` | HTML partial |
| `account/wishlist.add` | POST (`product_id`) | **none** (guest → session wishlist) | – | `{"error":...}` \| `{"success":"...","total":"..."}` |
| `account/wishlist.remove` | GET (`product_id`) | login (check thủ công) | – | `{"error":"..."}` \| `{"success":"..."}` |

### 1.5 Orders / downloads / transactions

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/order` | GET (`page`) | `login.validate` | `customer_token` | HTML |
| `account/order.info` | GET (`order_id`) | `login.validate` | `customer_token` | HTML \| `Action('error/not_found')` |
| `account/order.history` | GET (`order_id`,`page`) | `login.validate` | `customer_token` | HTML partial |
| `account/download` | GET (`page`) | `login.validate` | `customer_token` | HTML |
| `account/download.download` | GET (`download_id`) | `login.validate` | `customer_token` | binary stream \| `exit(message)` |
| `account/transaction` | GET (`page`) | `login.validate` | `customer_token` | HTML |

### 1.6 Returns

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/returns` | GET (`page`) | `login.validate` | `customer_token` | HTML |
| `account/returns.info` | GET (`return_id`) | `login.validate` | `customer_token` | HTML \| `error/not_found` |
| `account/returns.add` | GET (`order_id`?,`product_id`?) | **none (guest RMA)** | – | HTML |
| `account/returns.save` | POST | **none (guest RMA)** | `return_token` (query) | `{"error":{...}}` \| `{"redirect":"..."}` |
| `account/returns.success` | GET | none | – | HTML |
| `account/returns.history` | GET (`return_id`,`page`) | `login.validate` | `customer_token` | HTML partial |

### 1.7 Subscriptions

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/subscription` | GET (`page`) | `login.validate` | `customer_token` | HTML |
| `account/subscription.info` | GET (`subscription_id`) | `login.validate` | `customer_token` | HTML \| `error/not_found` |
| `account/subscription.cancel` | GET (`subscription_id`) | `login.validate` | `customer_token` | `{"error":"..."}` \| `{"success":"..."}` |
| `account/subscription.history` | GET | `login.validate` | `customer_token` | HTML partial |
| `account/subscription.order` | GET | `login.validate` | `customer_token` | HTML partial |

### 1.8 Newsletter / payment methods

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/newsletter` | GET | `login.validate` | `customer_token` | HTML |
| `account/newsletter.save` | POST (`newsletter`) | `login.validate` | `customer_token` | `{"error":{...}}` \| `{"success":"..."}` |
| `account/payment_method` | GET | `login.validate` | `customer_token` | HTML |
| `account/payment_method.list` | GET | `login.validate` | `customer_token` | HTML partial |

### 1.9 2FA / Authorize

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `account/authorize` | GET | logged (check thủ công) | – | HTML |
| `account/authorize.send` | POST | logged | – | `{"redirect":"..."}` \| `{"success":"..."}` |
| `account/authorize.save` | POST (`code`,`redirect`) | logged | – | `{"error":"..."}` \| `{"redirect":"..."}` |
| `account/authorize.reset` | GET | logged + `total > 2` | – | HTML |
| `account/authorize.confirm` | POST | logged + `total > 2` | – | `{"redirect":"..."}` \| `{"success":"..."}` |
| `account/authorize.unlock` | GET (`email`,`code`) | **none** (link trong email) | – | HTML |

### 1.10 GDPR

| Route | Method | Auth | Token | Output |
|---|---|---|---|---|
| `information/gdpr` | GET | none | – | HTML \| `error/not_found` |
| `information/gdpr.action` | POST (`email`,`action`) | none | – | `{"error":{...}}` \| `{"success":"..."}` |
| `information/gdpr.success` | GET (`code`) | none | – | HTML \| `error/not_found` |

---

## 2. Data model

### 2.1 `oc_customer` (bảng gốc)

| Cột | Kiểu | Ý nghĩa / quy tắc |
|---|---|---|
| `customer_id` | int AI | PK |
| `customer_group_id` | int | FK `customer_group` |
| `store_id` | int | store đăng ký |
| `language_id` | int | cập nhật mỗi lần login/construct |
| `firstname`, `lastname` | varchar(32) | |
| `email` | varchar(96) | **luôn lưu lowercase** (`oc_strtolower`) |
| `telephone` | varchar(32) | |
| `password` | varchar(255) | `password_hash(..., PASSWORD_DEFAULT)` = bcrypt |
| `custom_field` | text | **KHÔNG dùng** trong 5.0 alpha (legacy) |
| `newsletter` | tinyint(1) | 0/1 |
| `ip` | varchar(40) | IP request gần nhất |
| `status` | tinyint(1) | 1 = active; 0 = chờ duyệt / bị khoá |
| `safe` | tinyint(1) | flag "safe" (expose qua `isSafe()`, không có UI set) |
| `commenter` | tinyint(1) | flag commenter (expose `isCommenter()`) |
| `token` | text | **KHÔNG dùng** (legacy, đã chuyển sang `customer_token`) |
| `code` | varchar(40) | **KHÔNG dùng** (legacy) |
| `date_added` | datetime | |

### 2.2 Các bảng phụ

| Bảng | Cột chính | Vai trò |
|---|---|---|
| `customer_group` | `customer_group_id`, `approval` (0/1), `sort_order` | `approval=1` → đăng ký phải chờ admin duyệt |
| `customer_group_description` | `customer_group_id`,`language_id`,`name`,`description` | tên nhóm theo ngôn ngữ |
| `customer_activity` | `customer_activity_id`,`customer_id`,`key` varchar(64),`data` text(JSON),`ip`,`date_added` | audit log hành vi |
| `customer_approval` | `customer_approval_id`,`customer_id`,`type` varchar(9),`date_added` | `type` ∈ {`customer`,`affiliate`} |
| `customer_authorize` | `customer_authorize_id`,`customer_id`,`token` varchar(96),`total` int(1),`ip`,`user_agent` varchar(255),`status`,`date_added`,`date_expire` | thiết bị tin cậy 2FA |
| `customer_history` | `customer_history_id`,`customer_id`,`comment`,`date_added` | ghi chú admin (không có UI storefront) |
| `customer_login` | `customer_login_id`,`email`,`ip`,`total` int(4),`date_added`,`date_modified` | đếm login fail theo (email, ip) |
| `customer_ip` | `customer_ip_id`,`customer_id`,`store_id`,`ip`,`country` char(2),`date_added` | lịch sử IP đăng nhập |
| `customer_online` | `ip` (PK),`customer_id`,`url`,`referer`,`date_added` | REPLACE INTO, TTL `config_customer_online_expire` giờ |
| `customer_token` | `customer_token_id`,`customer_id`,`code` text,`type` varchar(10),`date_added` | `type` ∈ {`password`,`authorize`} |
| `customer_transaction` | `customer_transaction_id`,`customer_id`,`order_id`,`description`,`amount` decimal(15,4),`date_added` | store credit ledger |
| `customer_search` | `customer_search_id`,`store_id`,`language_id`,`customer_id`,`keyword`,`category_id`,`sub_category`,`description`,`products`,`ip`,`date_added` | log search |
| `customer_wishlist` | `customer_id`,`store_id`,`product_id`,`date_added` | PK tổ hợp logic (customer,store,product) |
| `customer_reward` | `customer_reward_id`,`customer_id`,`order_id`,`description`,`points` decimal(15,4),`date_added` | reward points ledger |
| `address` | `address_id`,`customer_id`,`firstname`,`lastname`,`company` varchar(60),`address_1`,`address_2`,`city`,`postcode` varchar(10),`country_id`,`zone_id`,`custom_field` text (không dùng),`default` tinyint(1) | |
| `country` | `country_id`,`iso_code_2`,`iso_code_3`,`address_format_id`,`postcode_required` tinyint(1),`status` | |
| `zone` | `zone_id`,`country_id`,`code`,`status` | |
| `gdpr` | `gdpr_id`,`store_id`,`language_id`,`code` varchar(40),`email` varchar(96),`action` varchar(6),`status` tinyint(1),`date_added` | `action` ∈ {`export`,`remove`} |
| `return` | xem §11 | |
| `subscription` / `subscription_product` / `subscription_history` / `subscription_status` | xem §13 | |
| `download` / `download_description` / `download_report` | xem §12 | |

### 2.3 Seed mặc định (từ `install/opencart-en-gb.sql`)

```
customer_group: (1,'Default',approval=0,sort=1), (2,'Retail',0,2), (3,'Wholesale',1,3)
order_status:   1 Pending, 2 Processing, 3 Shipped, 5 Complete, 7 Canceled, 8 Denied,
                9 Canceled Reversal, 10 Failed, 11 Refunded, 12 Reversed, 13 Chargeback, 16 Voided
return_status:  1 Pending, 2 Awaiting Products, 3 Complete
return_action:  1 Waiting for return, 2 Credit Issued, 3 Replacement Sent, 4 Refunded
return_reason:  1 Dead On Arrival, 2 Received Wrong Item, 3 Order Error,
                4 Faulty please supply details, 5 Other please supply details
subscription_status: 1 Pending, 2 Active, 3 Expired, 4 Suspended, 5 Cancelled, 6 Failed, 7 Denied
```

### 2.4 Setting liên quan (bảng `oc_setting`, `store_id=0`, `code='config'`)

| Key | Default | Dùng ở |
|---|---|---|
| `config_customer_group_id` | `1` | nhóm mặc định khi đăng ký |
| `config_customer_group_list` | `["1"]` (JSON, serialized=1) | whitelist nhóm được chọn |
| `config_customer_price` | `0` | ẩn giá nếu chưa login |
| `config_customer_activity` | `0` | bật `customer_activity` |
| `config_customer_online` | `0` | bật `customer_online` |
| `config_customer_online_expire` | `1` (giờ) | TTL online |
| `config_customer_search` | `0` | bật `customer_search` |
| `config_login_attempts` | `5` | ngưỡng lockout |
| `config_password_length` | `6` | min length |
| `config_password_uppercase` | `6` | truthy → bắt buộc `[A-Z]` |
| `config_password_lowercase` | `6` | truthy → bắt buộc `[a-z]` |
| `config_password_number` | `6` | truthy → bắt buộc `[0-9]` |
| `config_password_symbol` | `6` | truthy → bắt buộc `[^a-zA-Z0-9]` |
| `config_telephone_status` | `0` | hiển thị field telephone |
| `config_telephone_required` | `0` | bắt buộc telephone |
| `config_account_id` | `3` | information page điều khoản đăng ký |
| `config_return_id` | `0` | information page điều khoản RMA (0 = không cần agree) |
| `config_return_status_id` | `2` | status khởi tạo của return |
| `config_complete_status` | `["5","3"]` | order status cho phép download |
| `config_subscription_canceled_status_id` | `5` | |
| `config_gdpr_id` | `0` | information page GDPR (0 → `information/gdpr` 404) |
| `config_gdpr_limit` | `180` (ngày) | thời gian chờ xoá dữ liệu |
| `config_captcha` | `basic` | captcha engine |
| `config_captcha_page` | `["review","return","contact"]` | trang áp dụng captcha |
| `config_2fa` | *(không có trong seed → off)* | bật 2FA |
| `config_2fa_expire` | `90` | **khai báo nhưng KHÔNG được đọc ở catalog** |
| `config_mail_alert` | `["order"]` | `account` phải được thêm để nhận mail alert đăng ký mới |
| `config_mail_alert_email` | `''` | danh sách email cách nhau dấu phẩy |
| `session_expire` | – | giây, dùng cho cookie + TTL cart guest |
| `session_name` | – | tên cookie session |
| `session_path`, `session_samesite` | – | cookie options |

---

## 3. UC-01 — Đăng ký tài khoản

### 3.1 Preconditions
- Chưa login (controller không chặn nếu đã login — block `if ($this->customer->isLogged()) {}` là dead code).
- `config_customer_group_list` có ít nhất 1 nhóm hợp lệ.

### 3.2 Bước 1 — Lấy CSRF token (`account/register.token`)

```
session.data.register_token = oc_token(26)
→ {"token": "<26 hex chars>"}
```

`oc_token(n)` = `substr(bin2hex(random_bytes(n)), 0, n)` → **n ký tự hex** (26 hex = 104 bit entropy).

### 3.3 Bước 2 — Submit (`account/register.save?register_token=...`)

**Input** (POST body; giá trị mặc định trong ngoặc):

| Field | Default | Bắt buộc |
|---|---|---|
| `customer_group_id` | `0` | không (0 → dùng `config_customer_group_id`) |
| `firstname` | `''` | có |
| `lastname` | `''` | có |
| `email` | `''` | có |
| `telephone` | `''` | chỉ khi `config_telephone_required` |
| `password` | `''` | có |
| `newsletter` | *(không có default)* | không; `(int)` cast, thiếu → 0 |
| `agree` | `0` | có nếu `config_account_id` trỏ tới information tồn tại |

**Thứ tự thực thi (chính xác — quan trọng vì ảnh hưởng enumeration):**

1. **CSRF check**: thiếu/sai `register_token` → `json.redirect = account/register`. Không `return` sớm nhưng mọi block `if (!$json)` sau đó bị skip.
2. **Captcha TRƯỚC validation** (comment trong code: *"Captcha first to prevent probing for registered emails"*):
   - `extension_info = getExtensionByCode('captcha', config_captcha)`
   - Áp dụng nếu `extension_info` **và** `captcha_<code>_status` **và** `'register' ∈ config_captcha_page`
   - → `json.error.captcha`
   - ⚠️ Seed mặc định `config_captcha_page = ["review","return","contact"]` → **captcha KHÔNG chạy cho register** trừ khi admin thêm `register`.
3. **Customer group**:
   ```
   customer_group_id = post.customer_group_id ? (int)post.customer_group_id : (int)config_customer_group_id
   customer_group_info = getCustomerGroup(customer_group_id)   // JOIN description theo language_id
   if (!customer_group_info || customer_group_id ∉ config_customer_group_list)
       → json.error.warning = error_customer_group
   ```
4. `firstname`: `oc_validate_length(x, 1, 32)` → `json.error.firstname = error_firstname`
   `oc_validate_length` = `strlen(trim(x))` trong [min,max] (mb-aware qua `oc_strlen`).
5. `lastname`: `oc_validate_length(x, 1, 32)` → `error_lastname`
6. `email`: `oc_validate_email(x)` → `error_email`
   Thuật toán `oc_validate_email`:
   ```
   if strlen(email) > 96 → false
   if strrpos(email,'@') === false → false
   if function_exists('idn_to_ascii'): domain = idn_to_ascii(domain, IDNA_NONTRANSITIONAL_TO_ASCII, INTL_IDNA_VARIANT_UTS46)
   return filter_var(email, FILTER_VALIDATE_EMAIL)
   ```
7. **Duplicate email**: `getTotalCustomersByEmail(email)` → `SELECT COUNT(*) WHERE LCASE(email) = lower(email)` → nếu > 0 → `json.error.warning = error_exists`
8. `telephone`: nếu `config_telephone_required` → `oc_validate_length(x, 3, 32)` → `error_telephone`
9. **Password**:
   ```
   password = html_entity_decode(post.password, ENT_QUOTES, 'UTF-8')
   if !oc_validate_length(password, config_password_length, 40)
       → error.password = sprintf(error_password_length, config_password_length)
   required = []
   if config_password_uppercase && !preg_match('/[A-Z]/', password) → required[] = error_password_uppercase  ("uppercase")
   if config_password_lowercase && !preg_match('/[a-z]/', password) → required[] = error_password_lowercase  ("lowercase")
   if config_password_number    && !preg_match('/[0-9]/', password) → required[] = error_password_number     ("number")
   if config_password_symbol    && !preg_match('/[^a-zA-Z0-9]/', password) → required[] = error_password_symbol ("symbol")
   if required → error.password = sprintf(error_password, implode(', ', required), config_password_length)
   ```
   ⚠️ Nếu cả length và class đều fail, message của class **ghi đè** message của length (cùng key `error.password`).
10. **Agree**: `information_info = getInformation(config_account_id)`; nếu tồn tại **và** `!post.agree` → `json.error.warning = sprintf(error_agree, information_info.title)`
    ⚠️ `error.warning` bị dùng chung cho customer_group / email exists / agree → **lỗi sau ghi đè lỗi trước**.

**Nhánh thành công:**

11. `customer_id = addCustomer(['customer_group_id' => $customer_group_id] + $post_info)`
    (toán tử `+` của PHP: key bên trái thắng → `customer_group_id` đã chuẩn hoá được dùng)
12. `addCustomer()` **validate lại** group:
    ```
    if (isset(data.customer_group_id) && is_array(config_customer_group_list) && in_array(data.customer_group_id, config_customer_group_list))
        customer_group_id = (int)data.customer_group_id
    else
        customer_group_id = (int)config_customer_group_id
    ```
    rồi INSERT:
    ```sql
    INSERT INTO oc_customer SET
      customer_group_id = <id>,
      store_id          = <config_store_id>,
      language_id       = <config_language_id>,
      firstname         = <esc>,
      lastname          = <esc>,
      email             = <lower(esc)>,
      telephone         = <esc>,
      password          = password_hash(html_entity_decode(pw), PASSWORD_DEFAULT),
      newsletter        = <int(data.newsletter ?? 0)>,
      ip                = oc_get_ip(),
      status            = (int)!customer_group_info.approval,
      date_added        = NOW()
    ```
13. Nếu `customer_group_info.approval` → `addApproval(customer_id, 'customer')` → INSERT `customer_approval`.
14. **Auto-login CHỈ khi `approval == 0`:**
    ```
    customer->login(email, html_entity_decode(password))
    session.data.customer = {customer_id, customer_group_id, firstname, lastname, email, telephone}
    addLogin(customer_id, oc_get_ip())          // INSERT customer_ip
    session.data.customer_token = oc_token(26)
    ```
15. `unset session.data.register_token`
16. `deleteLoginAttempts(email)` — **xoá mọi lockout của email này** (kể cả khi approval=1).
17. Xoá session rác: `order_id`, `guest`, `shipping_method`, `shipping_methods`, `payment_method`, `payment_methods`.
18. `json.redirect = url('account/success', 'language=..' + ('&customer_token='+token nếu có))`

**Response mẫu (thành công, không cần duyệt):**
```json
{"redirect":"https://shop.test/index.php?route=account/success&language=en-gb&customer_token=a1b2...z9"}
```
**Response mẫu (thành công, cần duyệt):**
```json
{"redirect":"https://shop.test/index.php?route=account/success&language=en-gb"}
```
**Response mẫu (lỗi):**
```json
{"error":{"firstname":"First Name must be between 1 and 32 characters!",
          "email":"E-Mail Address does not appear to be valid!",
          "password":"Password must contain a uppercase, number and be between 6 and 40 characters!",
          "warning":"Warning: E-Mail Address is already registered!"}}
```

### 3.4 Side effects (event-driven, xem §19)

| Trigger | Action | Kết quả |
|---|---|---|
| `catalog/model/account/customer.addCustomer/after` | `event/activity.addCustomer` | nếu `config_customer_activity`: INSERT `customer_activity` key=`register`, data=`{customer_id,name}` |
| `catalog/model/account/customer.addCustomer/after` | `mail/register` | task `mail_register` → email "Thank you for registering" (nội dung khác nhau theo `approval`) |
| `catalog/model/account/customer.addCustomer/after` | `mail/register.alert` | nếu `'account' ∈ config_mail_alert`: gửi cho `config_email` + mọi email hợp lệ trong `config_mail_alert_email` |

### 3.5 Trang `account/success`

Không yêu cầu auth. Logic:
```
if (customer.isLogged())  text_message = sprintf(text_success, link information/contact)
else                      text_message = sprintf(text_approval, config_name, link information/contact)
continue = cart.hasProducts() ? link('checkout/cart') : link('account/account' [+customer_token])
```
`text_approval` = *"Thank you for registering with %s! You will be notified by e-mail once your account has been activated by the store owner."*

### 3.6 Sequence diagram — Registration

```mermaid
sequenceDiagram
    autonumber
    actor U as Khách
    participant JS as Web Component
    participant R as account/register
    participant S as Session
    participant DB as MySQL
    participant EV as Event Bus
    participant M as Mail Task

    U->>JS: Mở form đăng ký
    JS->>R: GET account/register.token
    R->>S: data.register_token = oc_token(26)
    R-->>JS: {"token":"abc..."}

    U->>JS: Điền form + submit
    JS->>R: POST account/register.save?register_token=abc...
    R->>S: so khớp register_token
    alt token sai/thiếu
        R-->>JS: {"redirect":".../account/register"}
    else token hợp lệ
        R->>R: captcha (nếu 'register' ∈ config_captcha_page)
        R->>R: validate customer_group / firstname / lastname / email / telephone / password / agree
        R->>DB: SELECT COUNT(*) customer WHERE LCASE(email)=?
        DB-->>R: total
        alt có lỗi
            R-->>JS: {"error":{...}}
        else hợp lệ
            R->>DB: INSERT customer (status = !approval, password=bcrypt)
            DB-->>R: customer_id
            opt approval = 1
                R->>DB: INSERT customer_approval(type='customer')
            end
            R->>EV: trigger customer.addCustomer/after
            EV->>DB: INSERT customer_activity (key='register')
            EV->>M: addTask(mail_register) + addTask(mail_alert)
            opt approval = 0
                R->>DB: SELECT customer WHERE LCASE(email)=? AND status=1
                R->>S: data.customer_id, data.customer{...}, data.customer_token
                R->>DB: INSERT customer_ip
            end
            R->>S: unset register_token, order_id, guest, shipping/payment methods
            R->>DB: DELETE customer_login WHERE LCASE(email)=?
            R-->>JS: {"redirect":".../account/success&customer_token=..."}
        end
    end
    JS->>U: Điều hướng account/success
    M-->>U: Email xác nhận (async task)
```

---

## 4. UC-02 — Đăng nhập

### 4.1 Bước 1 — `account/login.token`

```
session.data.login_token = oc_token(26)
→ {"token":"<26hex>"}
```

### 4.2 Bước 2 — `account/login.login?login_token=...`

**Input POST:** `email`, `password`, `redirect` (default `''`).

**Thứ tự thực thi:**

1. **`$this->customer->logout()` được gọi ĐẦU TIÊN, vô điều kiện.** → mọi request login đều huỷ session customer hiện tại (kể cả khi đang login sẵn). Đây là hành vi có chủ đích (chống session confusion) nhưng cũng là vector DoS nhẹ.
2. **CSRF**: thiếu/sai `login_token` → `json.redirect = account/login`.
3. **Lockout check** (chỉ khi chưa có redirect):
   ```
   login_info = getLoginAttempts(email)
     → SELECT * FROM customer_login WHERE LCASE(email)=lower(email)   [KHÔNG lọc ip, KHÔNG LIMIT]
   if (login_info && login_info.total >= config_login_attempts && strtotime('-1 hour') < strtotime(login_info.date_modified))
       → json.error.warning = error_attempts
   ```
   ⚠️ `getLoginAttempts` trả `$query->row` = **dòng đầu tiên** trong khi `addLoginAttempt` ghi theo **(email, ip)**. Nếu cùng email fail từ nhiều IP → nhiều dòng, chỉ 1 dòng được đọc → ngưỡng có thể không bao giờ đạt. Xem §23.
4. **Status check**:
   ```
   customer_info = getCustomerByEmail(email)        // SELECT * WHERE LCASE(email)=lower(email)
   if (customer_info && !customer_info.status)      → json.error.warning = error_approved
   elseif (!customer->login(email, html_entity_decode(password)))
                                                    → json.error.warning = error_login
                                                      addLoginAttempt(email)
   ```
   - Email không tồn tại → `customer_info` = `[]` → falsy → short-circuit, đi nhánh `elseif` → `error_login` (không lộ email có tồn tại hay không).
   - `error_approved` **lộ** rằng email tồn tại nhưng chưa duyệt (enumeration oracle — xem §23).

### 4.3 `Cart\Customer::login()` — thuật toán hash

```sql
SELECT * FROM oc_customer WHERE LCASE(email) = lower(?) AND status = '1'
```

Nếu không có row → `return false` (email không tồn tại **hoặc** status=0).

Nếu có row và `override === false`:

| Bước | Điều kiện | Hành động |
|---|---|---|
| 1 | `password_verify($password, row.password)` | `rehash = password_needs_rehash(row.password, PASSWORD_DEFAULT)` |
| 2 | `isset(row.salt) && row.password == sha1(row.salt . sha1(row.salt . sha1($password)))` | `rehash = true` (legacy OpenCart 1.x/2.x) |
| 3 | `row.password == md5($password)` | `rehash = true` (legacy) |
| 4 | none | `return false` |

Nếu `rehash` → `UPDATE oc_customer SET password = password_hash($password, PASSWORD_DEFAULT) WHERE customer_id = ?` (transparent upgrade, không cần user làm gì).

**Thuật toán chuẩn để rebuild: bcrypt qua `PASSWORD_DEFAULT`** (PHP hiện tại = bcrypt cost 10, `$2y$`). Hỗ trợ verify legacy SHA1-salted và MD5 để migrate.

Sau khi verify:
```
session.data.customer_id = row.customer_id
$this->customer_id/firstname/lastname/customer_group_id/email/telephone/newsletter/safe/commenter = row.*
UPDATE oc_customer SET language_id = config_language_id, ip = oc_get_ip() WHERE customer_id = ?
return true
```

### 4.4 Nhánh thành công của controller

```
unset session.data.login_token
session.data.customer = {customer_id, customer_group_id, firstname, lastname, email, telephone}
json.customer = session.data.customer            // ⚠️ KHÔNG chứa `token`
unset session.data.order_id, shipping_method, shipping_methods, payment_method, payment_methods

// Merge wishlist guest → DB
if (isset(session.data.wishlist) && is_array(...))
    foreach (session.data.wishlist as k => product_id):
        addWishlist(customer_id, product_id)
        unset(session.data.wishlist[k])

addLogin(customer_id, oc_get_ip())               // INSERT customer_ip
session.data.customer_token = oc_token(26)
deleteLoginAttempts(email)                       // reset bộ đếm fail

redirect = urldecode(html_entity_decode(post.redirect))
if (redirect && str_starts_with(redirect, config_url))
    json.redirect = redirect + '&customer_token=' + customer_token
else
    json.redirect = url('account/account', 'language=..&customer_token=..')
```

**Quy tắc redirect an toàn** (chống open redirect): chỉ chấp nhận `redirect` bắt đầu bằng `config_url` (base store URL). Comment trong code ghi rõ đây là để pass McAfee PCI compliance test.

### 4.5 Cart merge sau login — **không nằm trong controller**

Cart là **DB-backed** (`oc_cart`), key `(store_id, customer_id, session_id)`. Việc merge xảy ra trong constructor `System\Library\Cart\Cart` (chạy ở `startup/application`, tức là request **kế tiếp** sau login):

```sql
-- 1. Dọn cart guest hết hạn
DELETE FROM oc_cart
 WHERE store_id = <store> AND customer_id = 0
   AND date_added < DATE_SUB(NOW(), INTERVAL <session_expire> SECOND);

-- 2. Nếu đã login: gán session_id mới cho toàn bộ cart cũ của customer
UPDATE oc_cart SET session_id = <current_session_id>, date_added = NOW()
 WHERE store_id = <store> AND customer_id = <customer_id>;

-- 3. Claim các dòng guest của session hiện tại
UPDATE oc_cart SET customer_id = <customer_id>, date_added = NOW()
 WHERE store_id = <store> AND customer_id = 0 AND session_id = <current_session_id>;
```

**Hệ quả:** giỏ hàng guest được "nhận" vào tài khoản; giỏ của tài khoản được mang sang session mới. Không có merge theo product (không cộng quantity) — 2 giỏ tồn tại song song thành 2 dòng riêng.

### 4.6 Sequence diagram — Login (kèm 2FA)

```mermaid
sequenceDiagram
    autonumber
    actor U as Khách
    participant JS as Web Component
    participant L as account/login
    participant C as Cart\Customer
    participant DB as MySQL
    participant S as Session
    participant A as startup/authorize
    participant AZ as account/authorize
    participant M as Mail Task

    U->>JS: Mở form login
    JS->>L: GET account/login.token
    L->>S: data.login_token = oc_token(26)
    L-->>JS: {"token":"..."}

    U->>JS: email + password
    JS->>L: POST account/login.login?login_token=...
    L->>C: logout()  (luôn luôn, vô điều kiện)
    L->>S: so khớp login_token
    L->>DB: SELECT * customer_login WHERE LCASE(email)=?
    alt total >= config_login_attempts (5) và date_modified trong 1 giờ
        L-->>JS: {"error":{"warning":"...exceeded allowed number of login attempts..."}}
    else
        L->>DB: SELECT * customer WHERE LCASE(email)=?
        alt customer tồn tại và status = 0
            L-->>JS: {"error":{"warning":"...requires approval before you can login."}}
        else
            L->>C: login(email, password)
            C->>DB: SELECT * customer WHERE LCASE(email)=? AND status=1
            C->>C: password_verify / legacy sha1 / legacy md5
            opt rehash cần thiết
                C->>DB: UPDATE customer SET password = bcrypt
            end
            alt verify fail
                C-->>L: false
                L->>DB: INSERT/UPDATE customer_login (email, ip) total+1
                L-->>JS: {"error":{"warning":"No match for E-Mail Address and/or Password."}}
            else verify ok
                C->>S: data.customer_id
                C->>DB: UPDATE customer SET language_id, ip
                L->>S: data.customer{...}, data.customer_token
                L->>DB: merge session wishlist → customer_wishlist
                L->>DB: INSERT customer_ip
                L->>DB: DELETE customer_login WHERE LCASE(email)=?
                L-->>JS: {"customer":{...},"redirect":"...&customer_token=..."}
            end
        end
    end

    JS->>U: Điều hướng redirect

    Note over A: Request kế tiếp (mọi route)
    A->>S: đọc cookie customer_authorize
    alt config_2fa = 1 và customer đã login
        A->>DB: SELECT * customer_authorize WHERE customer_id=? AND token=?
        alt token.status = 1
            A-->>A: cho qua (return null)
        else token.total > 2
            A-->>U: Action('account/authorize.reset')
        else không có token hoặc total <= 2
            A-->>U: Action('account/authorize')
        end
    end

    U->>AZ: GET account/authorize
    AZ->>S: nếu chưa có token → data.code = oc_token(6), setcookie customer_authorize (90 ngày)
    AZ-->>U: Form nhập security code
    U->>AZ: POST account/authorize.send
    AZ->>S: data.code = oc_token(6)
    AZ-->>U: {"success":"...email sent..."}
    AZ->>M: event authorize.send/after → mail_authorize (chứa code)
    M-->>U: Email chứa 6 ký tự code

    U->>AZ: POST account/authorize.save {code}
    alt code sai
        AZ->>DB: UPDATE customer_authorize SET total = total+1
        alt total <= 2
            AZ-->>U: {"error":"Security code does not match!"}
        else total > 2
            AZ-->>U: {"redirect":".../account/authorize.reset"}
        end
    else code đúng
        AZ->>DB: UPDATE customer_authorize SET status=1, total=0
        AZ-->>U: {"redirect":".../account/account&customer_token=..."}
    end
```

### 4.7 Bảng trạng thái đăng nhập

| Điều kiện | Kết quả | Message key |
|---|---|---|
| `customer_login.total >= config_login_attempts` và `date_modified` trong 1 giờ | chặn | `error_attempts` |
| email tồn tại, `status = 0` | chặn | `error_approved` |
| email không tồn tại | chặn | `error_login` |
| email tồn tại, `status = 1`, sai password | chặn + tăng counter | `error_login` |
| email tồn tại, `status = 1`, đúng password | cho vào | – |
| `config_2fa = 1`, không có cookie / token không tồn tại | redirect `account/authorize` | – |
| `config_2fa = 1`, token tồn tại, `status = 0`, `total <= 2` | redirect `account/authorize` | – |
| `config_2fa = 1`, token tồn tại, `status = 0`, `total > 2` | redirect `account/authorize.reset` | – |
| `config_2fa = 1`, token `status = 1` | cho qua | – |

---

## 5. UC-03 — Đăng xuất

`account/logout` (GET, không auth):

```
if (customer.isLogged()):
    customer->logout()                       // unset session.data.customer_id + reset in-memory props
    unset session.data: order_id, customer, customer_token,
                       shipping_address, shipping_method, shipping_methods,
                       payment_address, payment_method, payment_methods,
                       comment, coupon, reward
    redirect( url('account/logout') )        // self-redirect → request thứ 2 render trang
else:
    render common/success view:
      breadcrumbs: Home → Account → Logout
      continue = url('common/home')
```

**Điểm quan trọng:**
- **KHÔNG** gọi `session->destroy()`. Session ID và toàn bộ dữ liệu khác (currency, language, wishlist guest, `redirect`) **vẫn tồn tại**.
- **KHÔNG** xoá `oc_cart` — giỏ hàng DB được giữ (message `text_message` nói rõ: *"Your shopping cart has been saved, the items inside it will be restored whenever you log back into your account."*).
- `customer_token` bị xoá → mọi URL account cũ trở nên vô hiệu.
- Redirect là **self-redirect** (2 request) để tránh refresh POST.

---

## 6. UC-04 — Quên / đặt lại mật khẩu

### 6.1 `account/forgotten` (GET)

Nếu đã login → redirect `account/account&customer_token=...`. Ngược lại render form với:
- `confirm = url('account/forgotten.confirm')`
- `back = url('account/login')`

### 6.2 `account/forgotten.confirm` (POST `email`)

```
if (customer.isLogged()) → json.redirect = account/account&customer_token=...
customer_info = getCustomerByEmail(email)
if (!customer_info) → json.error = error_not_found          // ⚠️ KHÔNG validate format email
else:
    session.data.success = text_sent
    addToken(customer_info.customer_id, 'password', oc_token(40))
    json.redirect = url('account/login')
```

`addToken(customer_id, type, code)`:
```sql
DELETE FROM oc_customer_token WHERE customer_id = ? AND type = ?;
INSERT INTO oc_customer_token SET customer_id=?, code=?, type=?, date_added=NOW();
```
→ **chỉ 1 token/type/customer** tại một thời điểm (yêu cầu mới vô hiệu hoá yêu cầu cũ).

**Email** được gửi bởi event `catalog/model/account/customer.addToken/after` → `mail/forgotten` (chỉ xử lý khi `args[1] === 'password'`):

```
data.reset = url('account/forgotten.reset', 'language=..&email=' + urlencode(customer.email) + '&code=' + code, secure=true)
data.ip    = oc_get_ip()
subject    = sprintf('%s - Password reset request', store_name)
```
Nội dung: *"A new password was requested for %s customer account. To reset your password click on the link below. The IP used to make this request was: %s"*

### 6.3 `account/forgotten.reset` (GET `email`, `code`)

```
if (customer.isLogged()) → redirect account/account&customer_token=...
customer_info = getTokenByCode(code)
if (!customer_info || !customer_info.email || customer_info.email != email || customer_info.type != 'password'):
    session.data.error = error_code
    deleteTokenByCode(code)
    redirect( url('account/login') )
else:
    render form forgotten_reset
    session.data.reset_token = oc_token(26)
    save = url('account/forgotten.password', 'language=..&email='+urlencode(email)+'&code='+code+'&reset_token='+reset_token)
```

`getTokenByCode(code)`:
```sql
-- GC toàn cục: xoá MỌI token cũ hơn 10 phút (không chỉ token đang xét)
DELETE FROM oc_customer_token WHERE DATE_ADD(date_added, INTERVAL 10 MINUTE) < NOW();

SELECT * FROM oc_customer_token ct
  LEFT JOIN oc_customer c ON ct.customer_id = c.customer_id
 WHERE ct.code = ?
```

**→ Hạn dùng token = 10 phút** (tính từ `date_added`), được enforce gián tiếp qua cơ chế GC khi có bất kỳ ai gọi `getTokenByCode`.

### 6.4 `account/forgotten.password` (POST `email`, `code`, `reset_token`)

```
email = urldecode(GET.email);  code = GET.code
if (customer.isLogged()) → json.redirect = account/account&customer_token=...
if (reset_token thiếu/sai) → session.data.error = error_session; json.redirect = account/forgotten
customer_info = getTokenByCode(code)
if (!customer_info || !email || customer_info.email !== email || customer_info.type != 'password'):
    session.data.error = error_code; deleteTokenByCode(code); json.redirect = account/forgotten

// Validate password (giống register)
password = html_entity_decode(post.password)
oc_validate_length(password, config_password_length, 40) → error.password = sprintf(error_password_length, len)
class rules (uppercase/lowercase/number/symbol) → error.password = sprintf(error_password, implode(', ', required), len)
if (post.confirm != post.password) → error.confirm = error_confirm      // so sánh RAW, không decode

if (!json):
    session.data.success = text_reset
    editPassword(customer_info.email, post.password)
    unset session.data.reset_token
    deleteTokenByCode(code)
    json.redirect = url('account/login')
```

`editPassword`:
```sql
UPDATE oc_customer
   SET password = password_hash(html_entity_decode(pw), PASSWORD_DEFAULT)
 WHERE LCASE(email) = lower(?)
```

### 6.5 Token invalidation — tổng hợp

| Sự kiện | Token bị xoá |
|---|---|
| Yêu cầu reset mới (`addToken`) | mọi token `type='password'` của customer đó |
| Reset thành công | token vừa dùng (`deleteTokenByCode`) |
| `code` không hợp lệ ở `reset` | token đó |
| `code` không hợp lệ ở `password` | token đó |
| Bất kỳ ai gọi `getTokenByCode` sau 10 phút | mọi token > 10 phút (global GC) |

### 6.6 Sequence diagram — Password reset

```mermaid
sequenceDiagram
    autonumber
    actor U as Khách
    participant F as account/forgotten
    participant DB as MySQL
    participant S as Session
    participant EV as Event Bus
    participant M as Mail Task

    U->>F: GET account/forgotten
    F-->>U: Form nhập email (confirm → account/forgotten.confirm)

    U->>F: POST account/forgotten.confirm {email}
    F->>DB: SELECT * customer WHERE LCASE(email)=?
    alt không tìm thấy
        F-->>U: {"error":"...E-Mail Address was not found in our records!"}
    else tìm thấy
        F->>DB: DELETE customer_token (customer_id, type='password')
        F->>DB: INSERT customer_token (code=oc_token(40), type='password')
        F->>EV: trigger customer.addToken/after
        EV->>M: addTask(mail_forgotten) chứa link reset
        F->>S: data.success = "email sent"
        F-->>U: {"redirect":".../account/login"}
        M-->>U: Email: link account/forgotten.reset?email=..&code=..
    end

    U->>F: GET account/forgotten.reset?email=..&code=..
    F->>DB: DELETE customer_token WHERE date_added < NOW()-10min
    F->>DB: SELECT token JOIN customer WHERE code=?
    alt token sai / hết hạn / type≠password / email≠
        F->>DB: DELETE customer_token WHERE code=?
        F->>S: data.error = "Password reset code is invalid or was used previously!"
        F-->>U: redirect account/login
    else hợp lệ
        F->>S: data.reset_token = oc_token(26)
        F-->>U: Form đặt mật khẩu mới (action chứa email+code+reset_token)
    end

    U->>F: POST account/forgotten.password?email=..&code=..&reset_token=..
    F->>S: so khớp reset_token
    F->>DB: kiểm tra lại code + email + type
    F->>F: validate password + confirm
    alt lỗi
        F-->>U: {"error":{"password":..,"confirm":..}}
    else hợp lệ
        F->>DB: UPDATE customer SET password = bcrypt WHERE LCASE(email)=?
        F->>DB: DELETE customer_token WHERE code=?
        F->>S: unset reset_token, data.success
        F-->>U: {"redirect":".../account/login"}
    end
```

### 6.7 UC-04b — Đổi mật khẩu khi đã login (`account/password`)

- `index`: guard `login.validate`; fail → `session.data.redirect = url('account/order')` (**bug: trỏ tới order chứ không phải password**) + redirect login.
- `save`: guard `login.validate`; fail → `session.data.redirect = url('account/password')` + `json.redirect`.
- Validate: cùng bộ rule password + `confirm != password` → `error_confirm`.
- Thành công: `editPassword(customer->getEmail(), post.password)` → `json.success = text_success`.
- **Không** yêu cầu mật khẩu hiện tại. **Không** invalidate session khác. **Không** xoá `customer_token`.

---

## 7. UC-05 — Sửa thông tin tài khoản (`account/edit`)

**`index`**: guard `login.validate`; fail → `session.data.redirect = url('account/edit')` + redirect login.
Render: `firstname`, `lastname`, `email`, `telephone` từ `getCustomer(customer_id)`.
Tạo `session.data.upload_token = oc_token(32)` và `upload = url('tool/upload&upload_token=...')` (dùng cho upload file tuỳ biến — không có field nào trong form hiện tại).
Expose: `config_telephone_status`, `config_telephone_required`, `config_file_max_size` (MB → bytes: `* 1024 * 1024`).

**`save`** (POST `firstname`,`lastname`,`email`,`telephone`):

| Field | Rule | Error key |
|---|---|---|
| `firstname` | `oc_validate_length(1,32)` | `error_firstname` |
| `lastname` | `oc_validate_length(1,32)` | `error_lastname` |
| `email` | `oc_validate_email` | `error_email` |
| `email` | nếu `email != customer.getEmail()` **và** `getTotalCustomersByEmail(email) > 0` | `error.warning = error_exists` |
| `telephone` | nếu `config_telephone_required`: `oc_validate_length(3,32)` | `error_telephone` |

Thành công:
```
editCustomer(customer_id, post_info)
  → UPDATE oc_customer SET firstname, lastname, email=lower(email), telephone WHERE customer_id=?
json.success = text_success
session.data.customer = {customer_id, customer_group_id, firstname, lastname, email, telephone}
unset session.data.order_id, shipping_method, shipping_methods, payment_method, payment_methods
```
Event: `catalog/model/account/customer.editCustomer/after` → `event/activity.editCustomer` → `customer_activity` key=`edit`.

---

## 8. UC-06 — Sổ địa chỉ

### 8.1 `account/address.save`

**Input POST** (default trong ngoặc):

| Field | Default | Validate |
|---|---|---|
| `firstname` | `''` | `oc_validate_length(1,32)` → `error_firstname` |
| `lastname` | `''` | `oc_validate_length(1,32)` → `error_lastname` |
| `company` | *(không có default)* | **không validate** — thiếu → PHP warning + lưu `''` |
| `address_1` | `''` | `oc_validate_length(3,128)` → `error_address_1` |
| `address_2` | `''` | không validate |
| `city` | `''` | `oc_validate_length(2,128)` → `error_city` |
| `postcode` | `''` | chỉ khi `country.postcode_required`: `oc_validate_length(2,10)` → `error_postcode` |
| `country_id` | `0` | phải tồn tại trong `oc_country` → `error_country` |
| `zone_id` | `0` | nếu `getTotalZonesByCountryId(country_id) > 0` thì phải `!= 0` → `error_zone` |
| `default` | *(không có default)* | nếu đang sửa **địa chỉ default hiện tại** và `!default` → `error.warning = error_default` |

**Query param:** `address_id` (có → edit, không có → add).

**Nhánh Add:**
```
addAddress(customer_id, post_info):
  INSERT INTO oc_address SET customer_id, firstname, lastname, company, address_1, address_2,
                             postcode, city, zone_id, country_id, default
  address_id = lastInsertId
  if (data.default) UPDATE oc_address SET default=0 WHERE address_id != new AND customer_id = ?
session.data.success = text_add
json.redirect = url('account/address&customer_token=..')
```

**Nhánh Edit:**
```
editAddress(customer_id, address_id, post_info):
  UPDATE oc_address SET ... WHERE address_id = ? AND customer_id = ?     // ownership enforced ở SQL
  if (data.default) UPDATE oc_address SET default=0 WHERE address_id != ? AND customer_id = ?
if (session.data.shipping_address.address_id == address_id):
    session.data.shipping_address = getAddress(customer_id, address_id)
    unset order_id, shipping_method, shipping_methods, payment_method, payment_methods
if (session.data.payment_address.address_id == address_id):
    session.data.payment_address = getAddress(customer_id, address_id)
    unset order_id, shipping_method, shipping_methods, payment_method, payment_methods
json.success = text_edit
```

**Quy tắc "default address":**
- Chỉ **một** `address.default = 1` cho mỗi customer (enforce bằng UPDATE clear-others, không có unique constraint).
- `customer->getAddressId()` = `SELECT * FROM oc_address WHERE customer_id=? AND default=1` → `address_id` hoặc `0`.
- **Không thể bỏ default** của địa chỉ đang là default (lỗi `error_default`).
- Địa chỉ mới **không** tự thành default (trừ khi client gửi `default=1`).

**Address format rendering** (`getAddress` / `getAddresses` trả về thêm):
```php
[
  'zone'           => zone.name,
  'zone_code'      => zone.code,
  'country'        => country.name,
  'iso_code_2'     => country.iso_code_2,
  'iso_code_3'     => country.iso_code_3,
  'address_format' => address_format.address_format,   // theo country.address_format_id
] + address_row
```
Placeholder hỗ trợ: `{firstname} {lastname} {company} {address_1} {address_2} {city} {postcode} {zone} {zone_code} {country}`.

Format mặc định khi country không có `address_format`:
```
{firstname} {lastname}\n{company}\n{address_1}\n{address_2}\n{city} {postcode}\n{zone}\n{country}
```
Render ra HTML (dùng trong `order.info` và `subscription.info`):
```php
$pattern_1 = ["\r\n", "\r", "\n"];                    // → '<br/>'
$pattern_2 = ["/\s\s+/", "/\r\r+/", "/\n\n+/"];       // → '<br/>'
str_replace($pattern_1, '<br/>', preg_replace($pattern_2, '<br/>', trim(str_replace($find, $replace, $format))))
```

### 8.2 `account/address.delete` (GET `address_id`)

Guard `login.validate`. Kiểm tra theo thứ tự (lỗi sau **ghi đè** lỗi trước vì dùng chung key `error`):

| # | Điều kiện | Error |
|---|---|---|
| 1 | `customer.getAddressId() == address_id` | `error_default` = "Warning: Default address required!" |
| 2 | `getTotalAddresses(customer_id) == 1` | `error_delete` = "Warning: You must have at least one address!" |
| 3 | `getTotalSubscriptionByShippingAddressId(address_id) > 0` | `sprintf(error_subscription, total)` |
| 4 | `getTotalSubscriptionByPaymentAddressId(address_id) > 0` | `sprintf(error_subscription, total)` |

Thành công:
```
deleteAddresses(customer_id, address_id)   // DELETE ... WHERE customer_id=? AND address_id=?
if session.shipping_address.address_id == address_id → unset order_id, shipping_address, shipping/payment methods
if session.payment_address.address_id  == address_id → unset order_id, payment_address, shipping/payment methods
json.success = text_delete
```

### 8.3 Sequence diagram — Thêm địa chỉ

```mermaid
sequenceDiagram
    autonumber
    actor U as Khách đã login
    participant AF as account/address.save
    participant S as Session
    participant DB as MySQL
    participant EV as Event Bus

    U->>AF: POST account/address.save?customer_token=.. {firstname,lastname,company,address_1,address_2,city,postcode,country_id,zone_id,default}
    AF->>S: login.validate (isLogged + customer_token khớp)
    alt không hợp lệ
        AF->>S: data.redirect = account/address
        AF-->>U: {"redirect":".../account/login"}
    else hợp lệ
        AF->>AF: validate firstname/lastname/address_1/city
        AF->>DB: SELECT * country WHERE country_id=?
        alt country không tồn tại
            AF-->>U: {"error":{"country":"Please select a country!"}}
        else country tồn tại
            opt country.postcode_required
                AF->>AF: postcode phải 2..10 ký tự
            end
            AF->>DB: SELECT COUNT(*) zone WHERE country_id=?
            opt có zone và zone_id = 0
                AF-->>U: {"error":{"zone":"Please select a region / state!"}}
            end
            opt đang sửa địa chỉ default và default = 0
                AF-->>U: {"error":{"warning":"Warning: Default address required!"}}
            end
            AF->>DB: INSERT oc_address (...)
            DB-->>AF: address_id
            opt default = 1
                AF->>DB: UPDATE oc_address SET default=0 WHERE address_id != new AND customer_id=?
            end
            AF->>EV: trigger address.addAddress/after
            EV->>DB: INSERT customer_activity (key='address_add')
            AF->>S: data.success = "Your address has been successfully added!"
            AF-->>U: {"redirect":".../account/address&customer_token=.."}
        end
    end
```

---

## 9. UC-07 — Wishlist

### 9.1 `account/wishlist.add` (POST `product_id`) — **không cần login**

```
product_id = (int)post.product_id
product_info = getProduct(product_id)               // model catalog/product
if (!product_info) → json.error = error_product      // "Warning: Product could not be found!"

if (!isset(session.data.wishlist)) session.data.wishlist = []
session.data.wishlist[] = product_id
session.data.wishlist = array_unique(session.data.wishlist)

if (customer.isLogged()):
    addWishlist(customer_id, product_id)
    json.success = sprintf(text_success, product_url, product_name, wishlist_url)
    json.total   = sprintf(text_wishlist, getTotalWishlist(customer_id))
else:
    json.error = sprintf(text_login, login_url, register_url, product_url, product_name, wishlist_url)
    json.total = sprintf(text_wishlist, count(session.data.wishlist))
```

**Quy tắc chống trùng (duplicate):** `addWishlist` thực hiện **DELETE rồi INSERT**:
```sql
DELETE FROM oc_customer_wishlist WHERE customer_id=? AND store_id=? AND product_id=?;
INSERT INTO oc_customer_wishlist SET customer_id=?, store_id=?, product_id=?, date_added=NOW();
```
→ mỗi (customer, store, product) chỉ có **1 dòng**; thêm lại sẽ refresh `date_added`. Không có UNIQUE constraint ở DB — tính idempotent nằm ở code.

**Store scoping:** mọi method wishlist đều lọc `store_id = config_store_id` → wishlist **độc lập theo store**.

### 9.2 `account/wishlist.remove` (GET `product_id`)

```
if (!customer.isLogged()) → json.error = sprintf(error_login, login_url, register_url, product_url, wishlist_url)
else:
    deleteWishlists(customer_id, product_id)   // DELETE WHERE customer_id AND store_id AND product_id
    json.success = text_remove
```

### 9.3 `account/wishlist` / `.list` — hiển thị

Guard `login.validate`. Với mỗi dòng wishlist:

```
product_info = getProduct(product_id)
if (!product_info):
    deleteWishlists(customer_id, product_id)      // AUTO-PRUNE sản phẩm đã bị xoá
    continue
thumb = product.image && is_file(DIR_IMAGE.image)
        ? resize(image, config_image_thumb_width, config_image_thumb_height)
        : ''
stock = quantity <= 0            ? stock_status(product.stock_status_id).name
      : !config_stock_display    ? stock_status(config_stock_status_id).name
      : (stock_status_info ? name : product.quantity)
price   = (customer.isLogged() || !config_customer_price)
          ? tax.calculate(product.price, product.tax_class_id, config_tax) : false
special = product.special > 0 ? tax.calculate(...) : false
minimum = product.minimum > 0 ? product.minimum : 1
```

Entry trả về: `thumb, stock, price, special, minimum, href (product/product), remove (account/wishlist.remove + customer_token)` + toàn bộ `product_info`.

### 9.4 Merge khi login

Xem §4.4 — `session.data.wishlist` (guest) được đẩy vào DB rồi `unset` từng phần tử. **Không** merge ngược DB → session.

---

## 10. UC-08 — Lịch sử đơn hàng

### 10.1 `account/order` (list)

Guard `login.validate`. `page` mặc định 1, `limit = 10`.

```sql
SELECT * FROM oc_order
 WHERE customer_id = <id>
   AND order_status_id > 0
   AND store_id = <config_store_id>
 ORDER BY order_id DESC
 LIMIT (page-1)*10, 10
```
`order_status_id > 0` = ẩn đơn chưa được gán trạng thái (đơn nháp / chưa thanh toán).

Mỗi dòng trả về: `status` (tên từ `order_status` theo `config_language_id`), `date_added` (format `date_format_short`), `product_total = COUNT(order_product WHERE order_id)`, `total`, `currency_code`, `currency_value`, `view = url('account/order.info&order_id=..')` + toàn bộ row.

Tổng: `getTotalOrders()` cùng WHERE. Phân trang qua `common/pagination`; `results` = `sprintf(text_pagination, from, to, total, ceil(total/10))`.

### 10.2 `account/order.info` (chi tiết)

Guard `login.validate`, `order_id` từ GET.

```sql
SELECT * FROM oc_order
 WHERE order_id = ?
   AND customer_id = <id>
   AND customer_id != '0'          -- chặn đơn guest
   AND order_status_id > '0'
```
⚠️ **Không lọc `store_id`** ở đây (khác với list) → xem được đơn của store khác nếu biết `order_id`.

Không tìm thấy → `return new Action('error/not_found')` (HTTP 404 page).

Dữ liệu render:
- `invoice_no` = `invoice_prefix . invoice_no` (rỗng nếu `invoice_no = 0`)
- `order_status` (tên theo language)
- `date_added`
- `payment_address` (render theo `payment_address_format`, fallback format mặc định)
- `payment_method` = `json_decode(order.payment_method).name`
- `shipping_address` + `shipping_method` — chỉ khi `order.shipping_method` khác rỗng
- `products[]`: mỗi `order_product` + `option[]` (option type `file` → tra `tool/upload.getUploadByCode(value)` lấy `name`; value > 20 ký tự → cắt `..`), `subscription_plan` (text mô tả trial/duration/cancel), `subscription` (link `account/subscription.info` nếu có `subscription_product`), `price = price + (config_tax ? tax : 0)`, `total = total + (config_tax ? tax*quantity : 0)`, `view` (product), `return = url('account/returns.add&order_id=..&product_id=..')`
- `totals` = `SELECT * FROM oc_order_total WHERE order_id=? ORDER BY sort_order`
- `comment` = `nl2br(order.comment)`
- `history` = partial `account/order_history`
- `currency_code`, `currency_value`, `language`

### 10.3 `account/order.history`

Guard `login.validate`; `order_id` phải thuộc customer (kiểm tra lại qua `getOrder`).

```sql
SELECT oh.date_added, os.name AS status, oh.comment, oh.notify
  FROM oc_order_history oh
  LEFT JOIN oc_order_status os ON oh.order_status_id = os.order_status_id
 WHERE oh.order_id = ? AND os.language_id = <config_language_id>
 ORDER BY oh.date_added
```
Hiển thị: `comment` **chỉ khi `notify = 1`** (admin chọn "notify customer"), `date_added`, `status`.

⚠️ `getHistories` **không có LIMIT** dù controller tính `page`/`limit=10` → phân trang không hoạt động, luôn trả toàn bộ lịch sử.

### 10.4 Reorder

**Không có endpoint `reorder` trong 5.0.0.0 Alpha.** Nút "Buy Again" (`button_reorder`) chỉ tồn tại trong language file; JS `order_list.js` còn sót code jQuery cũ post tới `checkout/cart.add` (đã comment out). Xem §24.

---

## 11. UC-09 — Yêu cầu trả hàng (RMA)

### 11.1 `account/returns.add` — **public (guest RMA)**

Không guard. Các bước:
```
session.data.return_token = oc_token(26)
data.save = url('account/returns.save&return_token=..')

if GET.order_id:  order_info = account/order.getOrder(order_id)   // yêu cầu customer_id khớp
if GET.product_id: product_info = catalog/product.getProduct(product_id)

Prefill (order ưu tiên, fallback customer, fallback ''):
  order_id, product_id, date_ordered (Y-m-d từ order.date_added), firstname, lastname,
  email, telephone, product (product.name), model (product.model)

data.return_reasons = localisation/return_reason.getReturnReasons()
data.captcha = captcha widget nếu ('returns' ∈ config_captcha_page)
data.text_agree = sprintf(text_agree, info_url(config_return_id), information.title) nếu config_return_id != 0
```

### 11.2 `account/returns.save` (POST, `return_token` query)

**Input** (default trong ngoặc; **in đậm** = có trong `$required`):

| Field | Default | Validate | Error |
|---|---|---|---|
| **`order_id`** | `0` | phải `!= 0` | `error_order_id` |
| **`firstname`** | `''` | `1..32` | `error_firstname` |
| **`lastname`** | `''` | `1..32` | `error_lastname` |
| **`email`** | `''` | `oc_validate_email` | `error_email` |
| **`telephone`** | `''` | nếu `config_telephone_required`: `3..32` | `error_telephone` |
| **`product`** | `''` | `1..255` | `error_product` |
| **`model`** | `''` | `1..64` | `error_model` |
| **`return_reason_id`** | `0` | `!empty()` | `error_reason` |
| **`agree`** | `0` | nếu `config_return_id != 0` và information tồn tại: phải set | `error.warning = sprintf(error_agree, title)` |
| `product_id` | *(không default)* | **không validate** | – |
| `quantity` | *(không default)* | **không validate** | – |
| `opened` | *(không default)* | **không validate** | – |
| `comment` | *(không default)* | **không validate** | – |
| `date_ordered` | *(không default)* | **không validate** | – |

⚠️ **Không có kiểm tra quantity ≤ số lượng đã mua**, không kiểm tra `order_id` thuộc customer, không kiểm tra product có trong order. Đây là lỗ hổng nghiệp vụ — xem §23.

Captcha: nếu `'returns' ∈ config_captcha_page` (mặc định **có**) → `json.error.captcha`.

**`addReturn`**:
```sql
INSERT INTO oc_return SET
  order_id         = <int>,
  product_id       = <int>,
  customer_id      = <customer->getId()>,      -- 0 nếu guest
  firstname, lastname, email, telephone,
  product, model,
  quantity         = <int>,
  opened           = <int>,
  return_reason_id = <int>,
  return_status_id = <config_return_status_id>,   -- mặc định 2 = "Awaiting Products"
  comment          = <esc>,
  date_ordered     = <esc>,
  date_added       = NOW(),
  date_modified    = NOW()
```
`return_action_id` **không được set** (mặc định 0).

Thành công: `unset session.data.return_token`; `json.redirect = url('account/returns.success')`.

### 11.3 `account/returns` (list) & `account/returns.info`

`returns.index` (guard `login.validate`, limit 10):
```sql
SELECT r.return_id, r.order_id, r.firstname, r.lastname, rs.name AS status, r.date_added
  FROM oc_return r
  LEFT JOIN oc_return_status rs ON r.return_status_id = rs.return_status_id
 WHERE r.customer_id = ? AND rs.language_id = <config_language_id>
 ORDER BY r.return_id DESC
 LIMIT ?, 10
```
⚠️ Không lọc `store_id`.

`returns.info` (guard `login.validate`):
```sql
SELECT *,
  (SELECT name FROM oc_return_reason rr WHERE rr.return_reason_id = r.return_reason_id AND rr.language_id = ?) AS reason,
  (SELECT name FROM oc_return_action ra WHERE ra.return_action_id = r.return_action_id AND ra.language_id = ?) AS action,
  (SELECT name FROM oc_return_status rs WHERE rs.return_status_id = r.return_status_id AND rs.language_id = ?) AS status,
  r.comment, r.date_ordered, r.date_added, r.date_modified
FROM oc_return r
WHERE r.return_id = ? AND r.customer_id = ?
```
Không tìm thấy → `Action('error/not_found')`.

Hiển thị: `opened` → `text_yes`/`text_no`, `comment` → `nl2br`, history partial.

### 11.4 `account/returns.history` — **có bug**

```php
$subscription_info = $this->model_account_returns->getReturns($return_id);   // SAI: getReturns($start,$limit)
if (!$subscription_info) return '';                                          // luôn truthy (array rows)
$results = getHistories($return_id, ($page-1)*10, 10);
```
Ngoài ra `$this->load->language('account/return')` — file language **không tồn tại** (`account/returns.php` mới đúng). Rebuild cần sửa: dùng `getReturn($return_id)` để kiểm tra ownership.

### 11.5 State machine — Return

```mermaid
stateDiagram-v2
    [*] --> AwaitingProducts: customer tạo RMA<br/>return_status_id = config_return_status_id (2)
    AwaitingProducts --> Pending: admin đổi status (1)
    Pending --> AwaitingProducts: admin (2)
    AwaitingProducts --> Complete: admin nhận hàng (3)
    Pending --> Complete: admin (3)
    Complete --> [*]
    note right of AwaitingProducts
        return_action_id do admin set:
        1 Waiting for return
        2 Credit Issued
        3 Replacement Sent
        4 Refunded
        (0 = chưa set)
    end note
```

- **Ai được đổi trạng thái:** chỉ admin (`admin/controller/sale/returns`). Storefront **không có** endpoint đổi status.
- Mỗi lần admin đổi status → INSERT `oc_return_history` (`return_id`, `return_status_id`, `notify`, `comment`, `date_added`).
- Event `admin/model/sale/returns.addHistory/after` → `mail/returns` gửi email cho khách nếu `notify = 1`.
- Customer chỉ **đọc**: `getHistories` join `return_status` theo `config_language_id`, `ORDER BY date_added ASC`.

### 11.6 Sequence diagram — Yêu cầu trả hàng

```mermaid
sequenceDiagram
    autonumber
    actor U as Khách (có thể là guest)
    participant OI as account/order.info
    participant RA as account/returns.add
    participant RS as account/returns.save
    participant S as Session
    participant DB as MySQL
    participant EV as Event Bus

    U->>OI: Xem chi tiết đơn (đã login)
    OI-->>U: Nút "Return" → account/returns.add?order_id=..&product_id=..
    U->>RA: GET account/returns.add?order_id=..&product_id=..
    RA->>DB: SELECT order (customer_id khớp) + product
    RA->>S: data.return_token = oc_token(26)
    RA->>DB: SELECT return_reason (theo language)
    RA-->>U: Form RMA (prefill từ order, có captcha)

    U->>RS: POST account/returns.save?return_token=.. {order_id,firstname,lastname,email,telephone,product,model,product_id,quantity,opened,return_reason_id,comment,date_ordered,agree}
    RS->>S: so khớp return_token
    alt token sai
        RS-->>U: {"redirect":".../account/returns.add"}
    else token đúng
        RS->>RS: validate order_id≠0, names, email, telephone, product, model, reason
        RS->>RS: captcha (nếu 'returns' ∈ config_captcha_page)
        RS->>DB: SELECT information WHERE information_id = config_return_id
        opt có điều khoản và chưa agree
            RS-->>U: {"error":{"warning":"You must agree to the ..."}}
        end
        RS->>DB: INSERT oc_return (return_status_id = config_return_status_id, customer_id = current hoặc 0)
        RS->>S: unset return_token
        RS->>EV: trigger account/returns.addReturn/after
        EV->>DB: INSERT customer_activity (key='return_account' hoặc 'return_guest')
        RS-->>U: {"redirect":".../account/returns.success"}
    end
    Note over U,DB: Admin xử lý: đổi return_status_id → INSERT return_history → mail/returns
    U->>RA: GET account/returns (đã login) → danh sách RMA
```

---

## 12. UC-10 — Downloads

### 12.1 `account/download` (list)

Guard `login.validate`, `limit = 10`.

```sql
SELECT DISTINCT d.download_id, o.order_id, o.date_added, dd.name, d.filename
  FROM oc_order o
  LEFT JOIN oc_order_product op       ON o.order_id = op.order_id
  LEFT JOIN oc_product_to_download p2d ON op.product_id = p2d.product_id
  LEFT JOIN oc_download d             ON p2d.download_id = d.download_id
  LEFT JOIN oc_download_description dd ON d.download_id = dd.download_id
 WHERE o.customer_id = ?
   AND o.store_id = <config_store_id>
   AND (o.order_status_id = <s> OR ...)          -- mỗi phần tử config_complete_status
   AND dd.language_id = <config_language_id>
 ORDER BY d.date_added DESC
 LIMIT ?, 10
```

**Điều kiện cấp quyền tải: `order.order_status_id ∈ config_complete_status`** (mặc định `[5,3]` = Complete, Shipped). Nếu `config_complete_status` rỗng → trả `[]` (không ai tải được).

Hiển thị kích thước file:
```
size = filesize(DIR_DOWNLOAD . filename)
i = 0; suffix = [B,KB,MB,GB,TB,PB,EB,ZB,YB]
while (size / 1024 > 1) { size /= 1024; i++ }
display = round(substr(size, 0, strpos(size,'.')+4), 2) . suffix[i]
```
Chỉ liệt kê file **tồn tại trên đĩa** (`is_file`). `getTotalDownloads` đếm không lọc `is_file` → tổng phân trang có thể lệch.

### 12.2 `account/download.download` (GET `download_id`)

Guard `login.validate`.

```sql
-- getDownload: KHÔNG lọc store_id, KHÔNG lọc language
SELECT d.filename, d.mask
  FROM oc_order o
  LEFT JOIN oc_order_product op        ON o.order_id = op.order_id
  LEFT JOIN oc_product_to_download p2d ON op.product_id = p2d.product_id
  LEFT JOIN oc_download d              ON p2d.download_id = d.download_id
 WHERE o.customer_id = ?
   AND (o.order_status_id = <complete_status> OR ...)
   AND d.download_id = ?
```

Nếu tìm thấy:
```
file = DIR_DOWNLOAD . filename
mask = basename(download.mask)
if (!headers_sent()):
    if (is_file(file)):
        Content-Type: application/octet-stream
        Content-Disposition: attachment; filename="<mask ? mask : basename(file)>"
        Expires: 0
        Cache-Control: must-revalidate, post-check=0, pre-check=0
        Pragma: public
        Content-Length: filesize(file)
        if (ob_get_level()) ob_end_clean()
        readfile(file)
        addReport(download_id, oc_get_ip())      // INSERT oc_download_report
        exit()
    else:
        exit(sprintf(error_not_found, basename(file)))     // "Error: Could not find file %s !"
else:
    exit(error_headers_sent)                               // "Error: Headers already sent out!"
else:
    redirect( url('account/download&customer_token=..') )
```

**Filename masking:** `download.mask` là tên file "hiển thị" khi tải (admin đặt). Nếu rỗng → dùng `basename(filename)` thật. `basename()` được áp dụng để chống path traversal trong header.

**Download report / abuse rules:**
- Mỗi lần tải thành công → 1 dòng `oc_download_report` (`download_id`, `store_id`, `ip`, `country` = `''`, `date_added`).
- **KHÔNG có** giới hạn số lần tải, không có expiry, không có max-downloads-per-order, không rate limit. `country` luôn rỗng vì controller không truyền tham số thứ 3.
- `download` table có `filename` varchar(160) và `mask` varchar(128).

---

## 13. UC-11 — Transactions (store credit)

### 13.1 `account/transaction` (list, read-only)

Guard `login.validate`, `limit = 10`.

```
filter_data = { sort: 'date_added', order: 'desc', start: (page-1)*10, limit: 10 }
getTransactions(customer_id, filter_data)
```

`getTransactions` SQL:
```sql
SELECT * FROM oc_customer_transaction WHERE customer_id = ?
-- sort whitelist: amount | description | date_added (mặc định date_added)
-- order: chỉ 'DESC' (UPPERCASE) → DESC, còn lại ASC
LIMIT ?, ?
```
⚠️ Controller truyền `'desc'` (lowercase) → so sánh `$data['order'] == 'DESC'` **fail** → thực tế **luôn ASC**. Rebuild cần chuẩn hoá.

Hiển thị: `amount` (decimal 15,4), `date_added` (format `date_format_short`), `description`. `data.total = customer->getBalance()`.

### 13.2 Balance calculation

```sql
-- Cart\Customer::getBalance()
SELECT SUM(amount) AS total FROM oc_customer_transaction WHERE customer_id = ?
→ (float)
```
Không có cột "balance" — **balance là tổng ledger**. Âm/dương tuỳ dấu `amount`.

`account/transaction.getTransactionTotal(customer_id)`:
```sql
SELECT SUM(amount) AS total FROM oc_customer_transaction WHERE customer_id = ? GROUP BY customer_id
```
⚠️ Trả `(int)` → **mất phần thập phân**. Không dùng trong storefront (chỉ `getBalance()` được dùng) nhưng phải sửa khi rebuild.

### 13.3 Ai được tạo transaction

| Actor | Endpoint | Ghi chú |
|---|---|---|
| **Admin** | `admin/model/customer/customer.addTransaction(customer_id, description, amount, order_id)` | `INSERT ... date_added=NOW()`. Có permission `modify` trên `customer/customer`. |
| **Checkout** | `extension/opencart/total/credit` | trừ credit khi đặt hàng (amount âm) |
| **Order edit** | `admin/model/customer/customer.deleteTransactionsByOrderId(order_id)` | xoá các dòng `amount < 0` của order khi huỷ |
| **Storefront** | **KHÔNG có** endpoint tạo transaction | `account/transaction` chỉ đọc |

**Storefront tuyệt đối read-only.** Không có route nào cho customer tự thêm/sửa credit.

### 13.4 Reward points (khác ledger)

`Cart\Customer::getRewardPoints()`:
```sql
SELECT SUM(points) AS total FROM oc_customer_reward WHERE customer_id = ?
```
Bảng `oc_customer_reward` **không có** controller storefront trong snapshot (`account/reward` được link trong `module/account` nhưng file `catalog/controller/account/reward.php` không tồn tại). Language file `account/reward.php` có tồn tại. Xem §24.

---

## 14. UC-12 — Subscriptions

### 14.1 `account/subscription` (list)

Guard `login.validate`, `limit = 10`.

```sql
SELECT * FROM oc_subscription
 WHERE customer_id = ?
   AND subscription_status_id > 0
   AND store_id = <config_store_id>
 ORDER BY subscription_id DESC
 LIMIT ?, 10
```

Mô tả gói (dùng `<x-currency code amount value>` component):

| Điều kiện | Template |
|---|---|
| `trial_status = 1` | `text_subscription_trial` = `<x-currency .../> every %d %s(s) for %d payment(s) then ` |
| `duration > 0` | `text_subscription_duration` = `<x-currency .../> every %d %s(s) for %d payment(s)` |
| `duration = 0` | `text_subscription_cancel` = `<x-currency .../> every %d %s(s) until canceled` |

`frequency` ∈ {`day`,`week`,`semi_month`,`month`,`year`} → label lấy từ `text_<frequency>`.

Mỗi dòng: `product_total = COUNT(subscription_product)`, `description`, `status` (tên `subscription_status`), `date_added`, `view`.

### 14.2 `account/subscription.info`

Guard `login.validate`; `getSubscription(subscription_id)`:
```sql
SELECT * FROM oc_subscription WHERE subscription_id = ? AND customer_id = ?
```
Không tìm thấy → `Action('error/not_found')`.

Decode `payment_method` / `shipping_method` từ JSON (lưu dạng `{"name":"...","code":"..."}`).

Render: payment/shipping address (qua `account/address.getAddress` + address format), methods, products (`subscription_product` + `subscription_option`), description, `date_next`, `duration`, `trial_duration`, `remaining = trial_remaining + remaining`, history, orders, `order_link`.

⚠️ Bug: `getOptions($result['product_id'], $result['subscription_product_id'])` — tham số 1 phải là `subscription_id` (model query `WHERE subscription_id = ? AND subscription_product_id = ?`). → options luôn rỗng.
⚠️ Bug: `$this->model_tool_upload` không được `$this->load->model('tool/upload')` trong `info()` → fatal nếu có option type `file`.

### 14.3 `account/subscription.cancel`

Guard `login.validate`; `subscription_id` từ GET.

```
subscription_info = getSubscription(subscription_id)
if (!subscription_info):
    json.error = error_subscription            // "Subscription could not be found!"
else:
    if (trial_remaining)      json.error = sprintf(error_duration, trial_remaining + remaining)
    elseif (remaining)        json.error = sprintf(error_duration, remaining)
    if (subscription_status_id == config_subscription_canceled_status_id)
        json.error = error_canceled            // ghi đè error_duration

if (!json):
    model_checkout_subscription->addHistory(subscription_id, config_subscription_canceled_status_id)
    json.success = text_success
```

`error_duration` = *"Subscription can not be canceled until %s more orders!"*

**Quy tắc nghiệp vụ:** không thể huỷ khi còn `remaining > 0` hoặc `trial_remaining > 0` (còn kỳ thanh toán chưa thực hiện). Chỉ huỷ được khi đã hết hạn mức hoặc đã huỷ rồi (nhưng đã huỷ → lỗi `error_canceled`).

### 14.4 State machine — Subscription

```mermaid
stateDiagram-v2
    [*] --> Pending1: tạo từ checkout<br/>config_subscription_status_id = 1
    Pending1 --> Active: thanh toán OK<br/>config_subscription_active_status_id = 2
    Active --> Expired: hết duration<br/>config_subscription_expired_status_id = 3
    Active --> Suspended: thanh toán fail / admin<br/>config_subscription_suspended_status_id = 4
    Suspended --> Active: admin phục hồi
    Active --> Cancelled: customer cancel (khi remaining=0)<br/>config_subscription_canceled_status_id = 5
    Active --> Failed: config_subscription_failed_status_id = 6
    Active --> Denied: config_subscription_denied_status_id = 7
    Cancelled --> [*]
    Expired --> [*]
    Failed --> [*]
    Denied --> [*]
```

- **Ai được đổi:** admin (mọi transition), cron/task (`task/admin/subscription` — charge định kỳ), customer (chỉ → Cancelled, qua `account/subscription.cancel`).
- Mỗi transition → INSERT `oc_subscription_history` (`subscription_id`, `subscription_status_id`, `notify`, `comment`, `date_added`).
- `date_next` = thời điểm charge kế tiếp; được cron cập nhật sau mỗi lần charge thành công.
- `remaining` / `trial_remaining` = số kỳ còn lại; giảm dần mỗi lần charge.

---

## 15. UC-13 — Newsletter

### 15.1 Customer (đã login)

`account/newsletter` (GET): guard `login.validate`; `data.newsletter = (int)customer.getNewsletter()`.

`account/newsletter.save` (POST `newsletter`):
```
if (!login.validate) → session.data.redirect = url('account/newsletter'); json.redirect = login
editNewsletter(customer_id, !empty(post.newsletter))
  → UPDATE oc_customer SET newsletter = (bool) WHERE customer_id = ?
json.success = text_success    // "Your newsletter subscription has been successfully updated!"
```
`(bool)` trong MySQL = `1`/`0` (chuỗi `'1'`/`''`).

### 15.2 Guest

**Không có** endpoint subscribe cho guest trong domain account. Guest chỉ có thể opt-in **lúc đăng ký** (field `newsletter` trong `account/register.save` → `oc_customer.newsletter`).

### 15.3 Unsubscribe

Cùng endpoint `account/newsletter.save` với `newsletter` absent/`0`. **Không có** unsubscribe link 1-click trong email (không có token unsubscribe). Đây là gap GDPR/CAN-SPAM — xem §24.

---

## 16. UC-14 — GDPR

### 16.1 `information/gdpr` (GET)

```
information_info = getInformation(config_gdpr_id)
if (!information_info) → Action('error/not_found')      // mặc định config_gdpr_id = 0 → 404
```
Render: `action = url('information/gdpr.action')`, `title`, `gdpr` (link tới information page), `email = customer.getEmail()` (rỗng nếu guest), `store = config_name`, `limit = config_gdpr_limit` (180), `cancel = url('account/account')`.

### 16.2 `information/gdpr.action` (POST `email`, `action`)

```
if (!oc_validate_email(email))            → json.error.email  = error_email
if (action ∉ {'export','remove'})         → json.error.action = error_action

if (!json):
    status = true
    results = getGdprsByEmail(email)                       // SELECT * WHERE email = ? (case-sensitive!)
    foreach (results as r):
        if (r.action == action) { status = false; break }   // đã có request cùng loại → bỏ qua
    if (status):
        addGdpr(oc_token(32), email, action)
          → INSERT oc_gdpr SET store_id, language_id, code, email, action, date_added=NOW()
          -- status mặc định 0 (unverified)
    json.success = text_success     // LUÔN trả success dù có tạo mới hay không (chống enumeration)
```

**Chống spam:** nếu email đã có request **cùng `action`** (bất kể status) → **không tạo mới**, nhưng vẫn trả `success`. Điều này vừa chống spam vừa chống enumeration.

**Email** gửi bởi event `catalog/model/account/gdpr.addGdpr/after` → `mail/gdpr`:
```
data.text_request   = text_<action>          // "Export Data Request" / "Account Deletion Request"
data.button_confirm = button_<action>        // "I confirm export my data" / "I confirm delete my account"
data.confirm        = url('information/gdpr.success&code=<code>', secure=true)
data.ip             = oc_get_ip()
subject             = sprintf('%s - GDPR Export/Deletion Request!', store_name)
```

### 16.3 `information/gdpr.success` (GET `code`)

```
gdpr_info = getGdprByCode(code)
if (!gdpr_info) → Action('error/not_found')
if (gdpr_info.status == 0) editStatus(gdpr_id, 1)         // 0 unverified → 1 pending
text_message = (action == 'export')
             ? text_export                                 // "A request to export your account data has been received."
             : sprintf(text_remove, config_gdpr_limit)      // "...will process after %s days..."
render common/success
```

### 16.4 State machine — GDPR

```
EXPORT:
  unverified(0) --customer click link--> pending(1) --admin approve--> complete(3)
  pending(1) --admin deny--> denied(-1)

REMOVE:
  unverified(0) --customer click link--> pending(1) --admin approve--> processing(2)
  processing(2) --cron sau config_gdpr_limit ngày--> delete(3)
  pending(1) --admin deny--> denied(-1)
```

```mermaid
stateDiagram-v2
    [*] --> unverified: POST gdpr.action<br/>status = 0
    unverified --> pending: khách click link trong email<br/>status = 1
    pending --> complete: admin approve (action=export)<br/>status = 3
    pending --> processing: admin approve (action=remove)<br/>status = 2
    processing --> delete: cron sau config_gdpr_limit ngày<br/>status = 3
    pending --> denied: admin deny<br/>status = -1
    complete --> [*]
    delete --> [*]
    denied --> [*]
```

- **Ai đổi status:** khách (0→1 qua link), admin (`approve`/`deny`), cron (`getExpires()` → status 2 quá `config_gdpr_limit` ngày → xoá dữ liệu + status 3).
- `getExpires()`: `SELECT * FROM oc_gdpr WHERE status = '2' AND DATE(date_added) <= DATE(NOW() + INTERVAL config_gdpr_limit DAY) ORDER BY date_added DESC`
- Event `catalog/model/account/gdpr.editStatus/after` → `mail/gdpr.remove` (chỉ khi `action='remove'` **và** `status == 3`) → gửi email "GDPR request has been processed", load language theo `gdpr.language_id`, logo theo `gdpr.store_id`.
- Admin `approve` (export) → status 3 ngay; (remove) → status 2 để chờ refund/chargeback.
- Admin `deny` → status -1.
- Event `admin/model/customer/gdpr.editStatus/after` → `mail/gdpr` (admin) gửi mail approve/deny/export cho khách.

### 16.5 Sequence diagram — GDPR request

```mermaid
sequenceDiagram
    autonumber
    actor U as Khách
    participant G as information/gdpr
    participant GS as gdpr.success
    participant DB as MySQL
    participant EV as Event Bus
    participant M as Mail Task
    actor A as Admin
    participant CR as Cron

    U->>G: GET information/gdpr
    G->>DB: SELECT information WHERE information_id = config_gdpr_id
    alt không có
        G-->>U: 404 error/not_found
    else có
        G-->>U: Form (email + radio export/remove)
    end

    U->>G: POST information/gdpr.action {email, action}
    G->>G: validate email format + action ∈ {export, remove}
    G->>DB: SELECT * gdpr WHERE email = ?
    alt đã có request cùng action
        G-->>U: {"success":"...email has been sent..."} (không tạo mới)
    else chưa có
        G->>DB: INSERT gdpr (code=oc_token(32), status=0)
        G->>EV: trigger gdpr.addGdpr/after
        EV->>M: addTask(mail_gdpr) chứa link confirm
        G-->>U: {"success":"...email has been sent..."}
        M-->>U: Email xác nhận (export/remove)
    end

    U->>GS: GET information/gdpr.success?code=..
    GS->>DB: SELECT * gdpr WHERE code = ?
    alt không tìm thấy
        GS-->>U: 404
    else tìm thấy
        opt status = 0
            GS->>DB: UPDATE gdpr SET status = 1
        end
        GS-->>U: Trang xác nhận (text_export / text_remove)
    end

    A->>DB: admin approve
    alt action = export
        A->>DB: UPDATE gdpr SET status = 3
        A->>M: mail/gdpr (export data)
    else action = remove
        A->>DB: UPDATE gdpr SET status = 2 (processing)
    end

    CR->>DB: SELECT * gdpr WHERE status=2 AND date_added <= NOW()-config_gdpr_limit
    CR->>DB: xoá dữ liệu khách + UPDATE gdpr SET status = 3
    CR->>EV: trigger gdpr.editStatus/after
    EV->>M: addTask(mail_gdpr_delete)
    M-->>U: Email "GDPR request has been processed"
```

---

## 17. UC-15 — 2FA / Authorize (thiết bị tin cậy)

### 17.1 Khái niệm

- Bật/tắt bằng `config_2fa` (không có trong seed → **mặc định OFF**).
- "Thiết bị tin cậy" = cookie `customer_authorize` (32 hex chars) ↔ 1 dòng `oc_customer_authorize`.
- Sau khi verify code 6 ký tự gửi qua email, dòng đó có `status = 1` → các request sau **bỏ qua** 2FA.
- Không có khái niệm "remember this device for N days" trong code; cookie sống **90 ngày** (`time() + 60*60*24*90`), nhưng `date_expire` **không bao giờ được kiểm tra**.

### 17.2 `startup/authorize` — chặn mọi route

Chạy sau `startup/maintenance` trong pipeline pre-action.

```
route = GET.route  (bỏ phần sau dấu '.' cuối cùng)
token = cookie['customer_authorize'] ?? ''

1. Nếu route == 'account/authorize' && !config_2fa → redirect common/home
2. Nếu config_2fa && customer.isLogged():
     token_info = getAuthorizeByToken(customer_id, token)
     if (token_info && token_info.status) → return null            // đã verify, cho qua
     ignore = ['account/authorize', 'account/logout']
     if (route ∉ ignore):
         if (token_info && !token_info.status && token_info.total > 2)
             → return Action('account/authorize.reset')
         if (!token_info || (!token_info.status && token_info.total <= 2))
             → return Action('account/authorize')
3. return null
```

`getAuthorizeByToken(customer_id, token)`:
```sql
SELECT *,
       (SELECT SUM(total) FROM oc_customer_authorize WHERE customer_id = ?) AS attempts
  FROM oc_customer_authorize
 WHERE customer_id = ? AND token = ?
```
⚠️ `attempts` = tổng `total` của **mọi** thiết bị (không dùng trong controller — controller dùng `token_info.total` của riêng thiết bị).

### 17.3 `account/authorize` (GET) — trang nhập code

```
token = cookie['customer_authorize'] ?? ''
if (!customer.isLogged()) → redirect account/login
token_info = getAuthorizeByToken(customer_id, token)
if (token_info && token_info.total > 2) → redirect account/authorize.reset

render form (action = account/authorize.save)
if (!token_info):
    token = oc_token(32)
    addAuthorize(customer_id, {token, ip: oc_get_ip(), user_agent: HTTP_USER_AGENT})
      → INSERT oc_customer_authorize SET customer_id, token, ip, user_agent,
              date_added=NOW(), date_expire=NOW()      -- ⚠️ BUG: hết hạn ngay
    setcookie('customer_authorize', token, time() + 60*60*24*90)   -- 90 ngày

session.data.code = oc_token(6)          -- mã hiển thị trong email
data.redirect = nếu GET.route không bắt đầu bằng 'account/authorize'
                → url(route, các GET args trừ route & customer_token)
```

### 17.4 `account/authorize.send` (POST)

```
if (customer.isLogged()):
    token_info = getAuthorizeByToken(customer_id, token)
    if (!token_info)      → json.redirect = account/authorize
    elseif (total > 2)    → json.redirect = account/authorize.reset
else:
    json.redirect = account/login

if (!json):
    session.data.code = oc_token(6)
    json.success = text_sent
```
Event `catalog/controller/account/authorize.send/after` → `mail/authorize`:
```
if (!isset(session.data.code)) return
data.code = session.data.code
data.ip   = oc_get_ip()
subject   = 'Security'
```

### 17.5 `account/authorize.save` (POST `code`, `redirect`)

```
if (customer.isLogged()):
    token_info = getAuthorizeByToken(customer_id, token)
    if (!token_info)                                        → json.redirect = account/authorize
    elseif (total > 2)                                      → json.redirect = account/authorize.reset
    elseif (!isset(post.code) || !isset(session.data.code) || post.code != session.data.code):
        total = token_info.total + 1
        if (total <= 2)  json.error = error_code            // "Security code does not match!"
        else             unset session.data.code; json.redirect = account/authorize.reset
        editAuthorizeTotal(token_info.customer_authorize_id, total)
else:
    json.redirect = account/login

if (!json):
    unset session.data.code
    editAuthorizeStatus(token_info.customer_authorize_id, true)     // status = 1
    editAuthorizeTotal(token_info.customer_authorize_id, 0)
    redirect = urldecode(html_entity_decode(post.redirect))
    if (redirect && str_starts_with(redirect, config_url))
        json.redirect = redirect + '&customer_token=' + customer_token
    else
        json.redirect = url('account/account', 'customer_token=..')
```

### 17.6 `account/authorize.reset` (GET) — trang "bị khoá"

```
if (!customer.isLogged()) → redirect account/login
token_info = getAuthorizeByToken(customer_id, token)
if (!token_info || token_info.total <= 2) → redirect account/authorize
render authorize_reset (nút "Reset" gọi account/authorize.confirm)
```

### 17.7 `account/authorize.confirm` (POST)

```
if (customer.isLogged()):
    token_info = getAuthorizeByToken(customer_id, token)
    if (!token_info || token_info.total <= 2) → json.redirect = account/authorize
else:
    json.redirect = account/login

if (!json):
    addToken(customer_id, 'authorize', oc_token(32))
    json.success = text_link        // "An email with a reset link has been sent your email address!"
```
Event `customer.addToken/after` → `mail/authorize.reset` (chỉ khi `args[1] === 'authorize'`):
```
data.reset = url('account/authorize.unlock', 'email=' + customer.email + '&code=' + code, secure=true)
subject    = 'Reset security code attempts'
```

### 17.8 `account/authorize.unlock` (GET `email`, `code`) — public

```
customer_info = getTokenByCode(code)
if (customer_info && customer_info.email == email):
    data.text_unlock = text_unlock
    resetAuthorizes(customer_info.customer_id)      // UPDATE oc_customer_authorize SET total = 0 WHERE customer_id = ?
else:
    data.text_unlock = text_failed

deleteTokenByCode(code)                             // luôn xoá, dùng 1 lần

customer->logout()
unset session.data: order_id, customer, shipping_address, shipping_method(s),
                    payment_address, payment_method(s), comment, coupon, reward, customer_token

render authorize_unlock (link tới account/login)
```
**Lưu ý:** unlock **không** reset `status` — chỉ reset `total`. Khách phải login lại và làm lại toàn bộ 2FA (message `text_unlock` nói rõ).

### 17.9 Token lifecycle — bảng tổng hợp

| Sự kiện | `token` | `status` | `total` | Cookie |
|---|---|---|---|---|
| Lần đầu vào `account/authorize` (chưa có cookie) | sinh `oc_token(32)` | 0 | 0 | set 90 ngày |
| `authorize.send` | không đổi | không đổi | không đổi | – |
| `authorize.save` sai code (lần 1, 2) | không đổi | 0 | +1 (≤ 2) | – |
| `authorize.save` sai code (lần 3) | không đổi | 0 | 3 | – |
| `authorize.save` đúng code | không đổi | **1** | **0** | giữ |
| `authorize.confirm` | tạo `customer_token` type=`authorize` | – | – | – |
| `authorize.unlock` (link email) | xoá `customer_token` | không đổi | **0** (toàn bộ thiết bị) | giữ |
| Logout | – | – | – | **không xoá** |
| `date_expire` | **luôn = NOW() khi tạo, không bao giờ đọc** | | | |

**Rate limit:** 3 lần sai / thiết bị (`total > 2`). Không có giới hạn thời gian (không reset theo giờ). Không có giới hạn số thiết bị / customer.

**Binding:** `ip` và `user_agent` được **lưu** nhưng **không bao giờ được so sánh** → không có device fingerprinting thực sự. Chỉ cookie token là định danh.

---

## 18. UC-16 — Bootstrap session & customer

### 18.1 `startup/session`

```
session = new Session(config.session_engine, registry)     // adaptor: db | file | redis ...
registry.set('session', session)

// Nhánh API
if (GET.route bắt đầu bằng 'api/' && có GET.api_token):
    cleanSessions()
    api_info = getApiByToken(api_token)
    if (api_info): session.start(api_token); updateSession(api_session_id)
    return

// Nhánh storefront
session_id = cookie[config.session_name] ?? ''
session.start(session_id)
  → nếu session_id rỗng: substr(bin2hex(openssl_random_pseudo_bytes(26)), 0, 26)
  → validate: preg_match('/^[a-zA-Z0-9,\-]{22,52}$/', session_id) hoặc throw Exception('Error: Invalid session ID!')
  → data = adaptor.read(session_id)

response.addHeader('Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0')
setcookie(config.session_name, session.getId(), {
    expires:  time() + (int)config.session_expire,
    path:     config.session_path,
    secure:   request.server.HTTPS,
    httponly: false,                       // ⚠️ JS đọc được
    SameSite: config.session_samesite
})
```

### 18.2 `startup/customer`

```
registry.set('customer', new Cart\Customer(registry))

if (session.data.customer):
    config.set('config_customer_group_id', session.data.customer.customer_group_id)
elseif (customer.isLogged()):
    config.set('config_customer_group_id', customer.getGroupId())
```

**Hệ quả:** giá/chiết khấu theo nhóm khách hàng được áp **trước** khi controller chạy. `session.data.customer` là **cache** — nếu admin đổi group của khách, giá vẫn theo cache cho tới khi login lại.

### 18.3 `Cart\Customer::__construct` — khôi phục phiên

```
if (session.data.customer_id):
    row = SELECT * FROM oc_customer WHERE customer_id = ? AND status = '1'
    if (row):
        customer_id, firstname, lastname, customer_group_id, email, telephone, newsletter,
        safe=(bool), commenter=(bool)  ← từ row
        UPDATE oc_customer SET language_id = config_language_id, ip = oc_get_ip() WHERE customer_id = ?
    else:
        logout()        // tài khoản bị xoá hoặc bị khoá → tự đăng xuất
```

**Quan trọng:** `status = '1'` trong query → **admin khoá tài khoản (status=0) sẽ đăng xuất khách ngay request kế tiếp**.

### 18.4 Thứ tự pre-action (catalog)

```
startup/setting → startup/language → startup/session → startup/customer
→ startup/currency → startup/tax → startup/application → startup/extension
→ startup/startup → startup/error → startup/event → startup/maintenance → startup/authorize
```

`startup/application` mới tạo `cart` (sau `customer`) → cart merge dùng `customer_id` đã có.

### 18.5 Persist currency

`startup/currency`:
```
currencies = getCurrencies()                        // key = code
code = session.data.currency ?? ''
if (cookie['currency'] && !array_key_exists(code, currencies)) code = cookie['currency']
if (!array_key_exists(code, currencies)) code = config_currency
if (session.data.currency != code) session.data.currency = code
if (cookie['currency'] != code):
    setcookie('currency', code, {expires: +30 ngày, path: '/', SameSite: 'Lax'})
registry.set('currency', new Cart\Currency(registry))
```
**Thứ tự ưu tiên:** session > cookie > `config_currency`. Cookie sống 30 ngày.

### 18.6 Persist language

`startup/language`:
```
languages = getLanguages()                          // key = code, ví dụ 'en-gb'
code = GET.language ?? ''
if (GET._route_ khớp /^([a-z]{2}-[a-z]{2})/) code = matches[0]     // SEO URL prefix
if (!code) code = config_language_catalog
if (!languages[code]) code = config_language_catalog
if (languages[code].extension) language.addPath('extension/<ext>', DIR_EXTENSION/<ext>/catalog/language/)
config.set('config_language_id', languages[code].language_id)
config.set('config_language', languages[code].code)
load->language('default')
```
**Language KHÔNG lưu vào session/cookie** — chỉ qua query `language=` hoặc prefix SEO URL. Rebuild cần quyết định: giữ stateless hay thêm cookie.

### 18.7 Customer online / search tracking

| Bảng | Model | Điều kiện |
|---|---|---|
| `customer_online` | `catalog/model/tool/online.php` | `config_customer_online`; `DELETE` các dòng cũ hơn `config_customer_online_expire` giờ; `REPLACE INTO` theo `ip` (PK) |
| `customer_search` | `catalog/model/account/search.php` | `config_customer_search`; INSERT khi khách search |

`customer_online` dùng `ip` làm PK → mỗi IP chỉ 1 dòng, ghi đè liên tục.

### 18.8 `Cart\User` (admin, tham chiếu)

```
__construct: session.data.user_id → SELECT * FROM oc_user WHERE user_id=? AND status=1
             → nạp user_id, username, firstname, lastname, email, user_group_id
             → UPDATE oc_user SET ip = oc_get_ip()
             → user_group.permission (JSON) → this.permission[key] = value[]
             → nếu không tìm thấy: logout()

login(username, password):
    SELECT * FROM oc_user WHERE username = ? AND status = '1'
    password_verify → password_needs_rehash
    || legacy sha1(salt . sha1(salt . sha1(pw)))
    || legacy md5(pw)
    → rehash nếu cần; session.data.user_id = id; nạp permission

hasPermission(key, value): isset(permission[key]) && in_array(value, permission[key])
```
Không có lockout, không có 2FA ở tầng `User` class (2FA admin do `admin/startup/authorize` + `common/authorize` xử lý — ngoài scope domain này).

---

## 19. Customer activity & search

### 19.1 Activity keys

Ghi bởi `catalog/controller/event/activity.php` khi `config_customer_activity = 1`:

| Key | Trigger | `data` JSON | Điều kiện thêm |
|---|---|---|---|
| `register` | `customer.addCustomer/after` | `{customer_id, name}` | – |
| `edit` | `customer.editCustomer/after` | `{customer_id, name}` | – |
| `password` | `customer.editPassword/after` | `{customer_id, name}` | customer đang login |
| `reset` | `customer.editPassword/after` | `{customer_id, name}` | customer **không** login (tra theo email `args[0]`) |
| `login` | `customer.deleteLoginAttempts/after` | `{customer_id, name}` | route ∈ {`account/login`, `checkout/login.save`} |
| `forgotten` | `customer.addToken/after` | `{customer_id, name}` | route == `account/forgotten` |
| `transaction` | `customer.addTransaction/after` | `{customer_id, name, order_id}` | – |
| `address_add` | `address.addAddress/after` | `{customer_id, name}` | – |
| `address_edit` | `address.editAddress/after` | `{customer_id, name}` | – |
| `address_delete` | `address.deleteAddress/after` | `{customer_id, name}` | – |
| `return_account` | `account/returns.addReturn/after` | `{customer_id, name, return_id}` | customer đang login |
| `return_guest` | `account/returns.addReturn/after` | `{name, return_id}` | guest |
| `order_account` | `checkout/order.addHistory/before` | `{customer_id, name, order_id}` | `order_status_id` cũ = 0 và mới ≠ 0 |
| `order_guest` | `checkout/order.addHistory/before` | `{name, order_id}` | như trên, `customer_id = 0` |

`addActivity(key, data)`:
```sql
INSERT INTO oc_customer_activity SET
  customer_id = (int)(data.customer_id ?? 0),
  key         = <esc(key)>,
  data        = <esc(json_encode(data))>,
  ip          = oc_get_ip(),
  date_added  = NOW()
```

**Xoá activity:** `deleteCustomer()` → `deleteActivities(customer_id)`.

### 19.2 Search log

`addSearch({customer_id, keyword, category_id, sub_category, description, products, ip})`:
```sql
INSERT INTO oc_customer_search SET store_id, language_id, customer_id, keyword, category_id,
       sub_category, description, products, ip, date_added=NOW()
```
Không có UI storefront đọc bảng này (chỉ admin report).

---

## 20. Bảng validation tổng hợp

### 20.1 Field-level

| Ngữ cảnh | Field | Rule chính xác | Error key |
|---|---|---|---|
| register / edit / address / returns | `firstname` | `strlen(trim(x)) ∈ [1,32]` | `error_firstname` |
| register / edit / address / returns | `lastname` | `strlen(trim(x)) ∈ [1,32]` | `error_lastname` |
| register / edit / returns | `email` | `len ≤ 96` ∧ có `@` ∧ `filter_var(FILTER_VALIDATE_EMAIL)` (sau `idn_to_ascii` domain) | `error_email` |
| register / edit | `email` unique | `COUNT(*) WHERE LCASE(email)=lower(x) = 0` (edit: bỏ qua nếu email không đổi) | `error_exists` |
| register / edit / returns | `telephone` | nếu `config_telephone_required`: `[3,32]` | `error_telephone` |
| register / password / forgotten.password | `password` | `[config_password_length, 40]` | `error_password_length` |
| register / password / forgotten.password | `password` | `/[A-Z]/` nếu `config_password_uppercase` | `error_password_uppercase` |
| register / password / forgotten.password | `password` | `/[a-z]/` nếu `config_password_lowercase` | `error_password_lowercase` |
| register / password / forgotten.password | `password` | `/[0-9]/` nếu `config_password_number` | `error_password_number` |
| register / password / forgotten.password | `password` | `/[^a-zA-Z0-9]/` nếu `config_password_symbol` | `error_password_symbol` |
| password / forgotten.password | `confirm` | `confirm === password` (so sánh raw, chưa decode) | `error_confirm` |
| address | `address_1` | `[3,128]` | `error_address_1` |
| address | `city` | `[2,128]` | `error_city` |
| address | `postcode` | nếu `country.postcode_required`: `[2,10]` | `error_postcode` |
| address | `country_id` | phải tồn tại trong `oc_country` | `error_country` |
| address | `zone_id` | nếu `COUNT(zone WHERE country_id) > 0` thì `≠ 0` | `error_zone` |
| address | `default` | không được bỏ default của địa chỉ default hiện tại | `error_default` |
| returns | `order_id` | `≠ 0` | `error_order_id` |
| returns | `product` | `[1,255]` | `error_product` |
| returns | `model` | `[1,64]` | `error_model` |
| returns | `return_reason_id` | `!empty()` | `error_reason` |
| gdpr | `email` | `oc_validate_email` | `error_email` |
| gdpr | `action` | ∈ `{export, remove}` | `error_action` |
| authorize | `code` | `post.code === session.data.code` (6 hex) | `error_code` |
| login | `email` | **không validate format** (chỉ dùng để query) | – |
| forgotten.confirm | `email` | **không validate format** | `error_not_found` (nếu không tìm thấy) |

### 20.2 CSRF token

| Form | Token | Độ dài | Lưu ở | Kiểm tra |
|---|---|---|---|---|
| register | `register_token` (query) | 26 hex | `session.data.register_token` | `==` (loose) |
| login | `login_token` (query) | 26 hex | `session.data.login_token` | `==` |
| password reset step 2 | `reset_token` (query) | 26 hex | `session.data.reset_token` | `==` |
| return request | `return_token` (query) | 26 hex | `session.data.return_token` | `==` |
| file upload | `upload_token` (query) | 32 hex | `session.data.upload_token` | (do `tool/upload` kiểm tra) |
| edit/address/wishlist/newsletter/password/subscription | **`customer_token`** (query) | 26 hex | `session.data.customer_token` | `==` |

⚠️ Dùng `==` (loose comparison) chứ không phải `hash_equals` → không constant-time. Xem §23.

### 20.3 Pagination

| Route | `limit` | `page` mặc định |
|---|---|---|
| `account/order` | 10 | 1 |
| `account/order.history` | 10 | 1 (nhưng SQL không LIMIT) |
| `account/download` | 10 | 1 |
| `account/transaction` | 10 | 1 |
| `account/returns` | 10 | 1 |
| `account/returns.history` | 10 | 1 |
| `account/subscription` | 10 | 1 |
| `account/subscription.history` | 10 | 1 |
| `account/subscription.order` | 10 | 1 |
| `account/wishlist` | không phân trang | – |

---

## 21. Danh mục thông điệp lỗi (language keys → EN)

### 21.1 `account/register`

| Key | Message |
|---|---|
| `error_token` | Warning: Register token invalid! |
| `error_exists` | Warning: E-Mail Address is already registered! |
| `error_customer_group` | Customer Group does not appear to be valid! |
| `error_firstname` | First Name must be between 1 and 32 characters! |
| `error_lastname` | Last Name must be between 1 and 32 characters! |
| `error_email` | E-Mail Address does not appear to be valid! |
| `error_telephone` | Telephone must be between 3 and 32 characters! |
| `error_regex` | %s is not a valid input! |
| `error_password` | Password must contain a %s and be between %d and 40 characters! |
| `error_password_uppercase` | uppercase |
| `error_password_lowercase` | lowercase |
| `error_password_number` | number |
| `error_password_symbol` | symbol |
| `error_password_length` | Password must be between %d and 40 characters! |
| `error_agree` | Warning: You must agree to the %s! |

### 21.2 `account/login`

| Key | Message |
|---|---|
| `error_token` | Warning: Invalid token session. Please login again! |
| `error_login` | Warning: No match for E-Mail Address and/or Password. |
| `error_attempts` | Warning: Your account has exceeded allowed number of login attempts. Please try again in 1 hour. |
| `error_approved` | Warning: Your account requires approval before you can login. |

### 21.3 `account/forgotten`

| Key | Message |
|---|---|
| `error_email` | E-Mail Address does not appear to be valid! |
| `error_not_found` | Warning: The E-Mail Address was not found in our records! |
| `error_password` | Password must contain a %s and be between %d and 20 characters! ⚠️ (text nói 20, code enforce 40) |
| `error_password_length` | Password must be between %d and 20 characters! ⚠️ |
| `error_confirm` | Password and password confirmation do not match! |
| `error_code` | Password reset code is invalid or was used previously! |
| `text_sent` | An email with a confirmation link has been sent to your email address! |
| `text_reset` | Success: Your password has been successfully updated. |

### 21.4 `account/password`

| Key | Message |
|---|---|
| `error_token` | Warning: Password token invalid! |
| `error_password` | Password must contain a %s and be between %d and 40 characters! |
| `error_password_length` | Password must be between %d and 40 characters! |
| `error_confirm` | Password confirmation does not match password! |
| `text_success` | Success: Your password has been successfully updated. |

### 21.5 `account/edit`

| Key | Message |
|---|---|
| `error_token` | Warning: Edit token invalid! |
| `error_exists` | Warning: E-Mail address is already registered! |
| `error_firstname` / `error_lastname` / `error_email` / `error_telephone` | như §21.1 |
| `text_success` | Success: Your account has been successfully updated. |

### 21.6 `account/address`

| Key | Message |
|---|---|
| `error_token` | Warning: Address token invalid! |
| `error_subscription` | Warning: Address is still being used by %s active subscriptions! |
| `error_default` | Warning: Default address required! |
| `error_delete` | Warning: You must have at least one address! |
| `error_firstname` / `error_lastname` / `error_address_1` / `error_postcode` / `error_city` / `error_country` / `error_zone` | như §20.1 |
| `text_add` / `text_edit` / `text_delete` | (success messages) |

### 21.7 `account/wishlist`

| Key | Message |
|---|---|
| `text_success` | Success: You have added `<a href="%s">%s</a>` to your `<a href="%s">wish list</a>`! |
| `text_login` | You must `<a href="%s">login</a>` or `<a href="%s">create an account</a>` to save `<a href="%s">%s</a>` to your `<a href="%s">wish list</a>`! |
| `text_remove` | Success: You have removed an item from your wishlist |
| `text_wishlist` | Wish List (%s) |
| `error_product` | Warning: Product could not be found! |
| `error_login` | Warning: You must `<a href="%s">login</a>` or `<a href="%s">create an account</a>` to remove items from your `<a href="%s">wish list</a>`! |

### 21.8 `account/returns`

| Key | Message |
|---|---|
| `error_return` | The returns you requested could not be found! |
| `error_token` | Warning: Reset token invalid! |
| `error_order_id` | Order ID required! |
| `error_product` | Product Name must be greater than 3 and less than 255 characters! |
| `error_model` | Product Model must be greater than 3 and less than 64 characters! |
| `error_reason` | You must select a return product reason! |
| `error_agree` | Warning: You must agree to the %s! |

### 21.9 `account/subscription`

| Key | Message |
|---|---|
| `error_subscription` | Subscription could not be found! |
| `error_duration` | Subscription can not be canceled until %s more orders! |
| `error_canceled` | Subscription already canceled! |
| `text_success` | Success: Your subscription has successfully been canceled! |

### 21.10 `account/authorize`

| Key | Message |
|---|---|
| `error_code` | Security code does not match! |
| `text_sent` | Success: An email has been sent to your email account with a security code! |
| `text_link` | Success: An email with a reset link has been sent your email address! |
| `text_unlock` | Your account has been unlocked. You will have to re-login and repeat the 2FA process again to continue. |
| `text_failed` | Could not reset your security code! |
| `text_locked` | Your account has been locked! |
| `text_reset` | Your account has been locked because of to many incorrect attempts at entering the security code. Click the reset button to receive a reset link via your email account. |

### 21.11 `account/download`

| Key | Message |
|---|---|
| `error_not_found` | Error: Could not find file %s ! |
| `error_headers_sent` | Error: Headers already sent out! |

### 21.12 `information/gdpr`

| Key | Message |
|---|---|
| `error_email` | E-Mail Address does not appear to be valid! |
| `error_action` | You must select a valid GDPR action! |
| `text_success` | Success: An email has been sent to your email address! |

### 21.13 `account/newsletter`

| Key | Message |
|---|---|
| `text_success` | Success: Your newsletter subscription has been successfully updated! |

---

## 22. Ma trận ràng buộc dữ liệu (DB-level)

| Bảng | Ràng buộc ngầm định (không có trong schema) | Enforce ở đâu |
|---|---|---|
| `oc_customer.email` | unique (case-insensitive) | **chỉ** ở controller (`getTotalCustomersByEmail`); không có UNIQUE index |
| `oc_address.default` | tối đa 1 dòng `default=1` / customer | `UPDATE ... SET default=0` sau INSERT/UPDATE |
| `oc_customer_wishlist` | unique (customer, store, product) | `DELETE` + `INSERT` |
| `oc_customer_token` | unique (customer, type) | `DELETE WHERE customer_id AND type` trước INSERT |
| `oc_customer_login` | unique (email, ip) | SELECT rồi INSERT/UPDATE |
| `oc_customer_authorize` | unique (customer, token) | không enforce (token random 32 hex) |
| `oc_gdpr` | unique (email, action) đang active | SELECT rồi bỏ qua nếu đã có |
| `oc_customer_online` | PK = `ip` | `REPLACE INTO` |
| `oc_subscription` | – | – |
| `oc_return` | – | – |

**Khuyến nghị rebuild:** thêm UNIQUE index cho `customer.email` (lowercased), `customer_wishlist(customer_id, store_id, product_id)`, `customer_token(customer_id, type)`, `customer_login(email, ip)`.

---

## 23. Edge cases & ghi chú bảo mật

### 23.1 Session fixation — **KHÔNG được xử lý**

- `Cart\Customer::login()` **không** regenerate session ID.
- `startup/session` chỉ `setcookie` lại **cùng** `$session->getId()`.
- Không có `session_regenerate_id()` / `$session->destroy()` ở bất kỳ luồng login nào.
- **Rủi ro:** attacker cố định session ID của nạn nhân trước khi login → sau khi nạn nhân login, attacker dùng cùng ID để chiếm phiên.
- **Khuyến nghị rebuild:** regenerate session ID ngay sau khi `password_verify` thành công, giữ nguyên `customer_id` + cart, xoá session cũ.

### 23.2 CSRF

| Endpoint | Bảo vệ | Đánh giá |
|---|---|---|
| `register.save` | `register_token` (session-bound) | ✅ tốt |
| `login.login` | `login_token` (session-bound) | ✅ tốt (nhưng login CSRF ít nguy hiểm) |
| `forgotten.confirm` | **không có** | ⚠️ có thể spam email reset |
| `forgotten.password` | `reset_token` + email + code | ✅ tốt |
| `edit.save`, `address.save/delete`, `newsletter.save`, `password.save` | `customer_token` (query) | ⚠️ token nằm trong URL → lộ qua Referer / log / history |
| `wishlist.add/remove` | **không có** | ⚠️ CSRF thêm/xoá wishlist |
| `returns.save` | `return_token` | ✅ tốt |
| `subscription.cancel` | `customer_token` (GET) | ⚠️ **GET + token trong URL** → có thể bị prefetch/crawler huỷ subscription |
| `authorize.save/send/confirm` | **không có** + không có `customer_token` | ⚠️ chỉ dựa vào session cookie |
| `gdpr.action` | **không có** | ⚠️ có thể spam request GDPR (nhưng dedupe theo email+action) |
| `download.download` | `customer_token` (GET) | ⚠️ token trong URL |

**So sánh token dùng `!=` / `==` (loose)** chứ không `hash_equals` → timing attack lý thuyết. Ngoài ra `==` với chuỗi hex có thể bị type juggling nếu token là `"0e123..."` (magic hash) — với 26 hex chars random thì xác suất ~0 nhưng vẫn nên sửa.

### 23.3 Brute force / lockout

| Cơ chế | Chi tiết | Lỗ hổng |
|---|---|---|
| `customer_login` | đếm theo (email, ip), ngưỡng `config_login_attempts` (5), cửa sổ 1 giờ | `getLoginAttempts` chỉ đọc **1 dòng đầu** → nhiều IP thì không bao giờ đạt ngưỡng |
| Reset counter | `deleteLoginAttempts(email)` xoá **mọi IP** của email đó | attacker có thể reset counter của nạn nhân bằng cách... không, chỉ reset khi login thành công |
| `customer_authorize.total` | 3 lần sai / thiết bị | không có giới hạn thời gian, không giới hạn số thiết bị |
| Password reset | không rate limit | spam email |
| GDPR | dedupe theo (email, action) | – |
| 2FA email | không rate limit `authorize.send` | spam email |

**Không có** CAPTCHA trên login, forgotten, gdpr (chỉ register/returns/contact/review nếu cấu hình).

### 23.4 Enumeration

| Kênh | Rò rỉ | Ghi chú |
|---|---|---|
| `account/register.save` | `error_exists` "E-Mail Address is already registered!" | ⚠️ **lộ email đã đăng ký**. Code cố ý chạy captcha trước để giảm thiểu, nhưng captcha mặc định **tắt** cho register |
| `account/login.login` | `error_approved` | ⚠️ lộ email tồn tại nhưng chưa duyệt |
| `account/forgotten.confirm` | `error_not_found` | ⚠️ lộ email đã đăng ký; **không** validate format email |
| `information/gdpr.action` | luôn `success` | ✅ tốt |
| `account/authorize.send` | luôn `success` (nếu đã login) | ✅ tốt |
| `account/download.download` | `error_not_found` (file) vs redirect | không lộ |

**Khuyến nghị rebuild:** register → luôn trả cùng một message ("Nếu email hợp lệ, bạn sẽ nhận được email"); forgotten → luôn `text_sent`; login → gộp `error_approved` vào `error_login`.

### 23.5 IDOR / authorization

| Endpoint | Kiểm tra ownership | Đánh giá |
|---|---|---|
| `account/order.info` | `WHERE order_id=? AND customer_id=? AND customer_id!='0'` | ✅ (nhưng không lọc `store_id`) |
| `account/order.history` | qua `getOrder` | ✅ |
| `account/download.download` | `WHERE o.customer_id=? AND order_status_id IN (...)` | ✅ (không lọc `store_id`) |
| `account/returns.info` | `WHERE return_id=? AND customer_id=?` | ✅ |
| `account/returns.history` | **SAI** — dùng `getReturns()` thay vì `getReturn()` | ⚠️ không kiểm tra ownership |
| `account/subscription.info` | `WHERE subscription_id=? AND customer_id=?` | ✅ |
| `account/subscription.cancel` | qua `getSubscription` | ✅ |
| `account/address.save/delete` | `WHERE address_id=? AND customer_id=?` trong SQL | ✅ |
| `account/wishlist.remove` | `WHERE customer_id=? AND store_id=? AND product_id=?` | ✅ |
| `account/transaction` | chỉ đọc theo `customer_id` | ✅ |

### 23.6 Các lỗi logic đã xác nhận trong code

| # | Vị trí | Mô tả | Ảnh hưởng |
|---|---|---|---|
| 1 | `account/forgotten.confirm` | Không validate format email | enumeration + spam |
| 2 | `account/order.getHistories` | Không có `LIMIT` | phân trang history vô hiệu |
| 3 | `account/transaction.getTransactions` | So sánh `order == 'DESC'` trong khi controller truyền `'desc'` | luôn ASC |
| 4 | `account/transaction.getTransactionTotal` | `return (int)` | mất phần thập phân |
| 5 | `account/returns.history` | `getReturns($return_id)` thay vì `getReturn($return_id)`; language `account/return` không tồn tại | không kiểm tra ownership, missing language |
| 6 | `account/subscription.info` | `getOptions(product_id, subscription_product_id)` — sai tham số | options luôn rỗng |
| 7 | `account/subscription.info` | `model_tool_upload` không được load | fatal error nếu có option type `file` |
| 8 | `account/password.index` | `session.data.redirect = url('account/order')` | redirect sai đích sau login |
| 9 | `account/address.save` | `$post_info['default']`, `$post_info['company']` không có trong `$required` | PHP warning nếu client không gửi |
| 10 | `account/returns.save` | `product_id`, `quantity`, `opened`, `comment`, `date_ordered` không có trong `$required` | PHP warning; không validate `quantity` |
| 11 | `account/returns.save` | Không kiểm tra `order_id` thuộc customer, `product_id` thuộc order, `quantity ≤ quantity đã mua` | lỗ hổng nghiệp vụ RMA |
| 12 | `customer.addAuthorize` | `date_expire = NOW()` | trường vô nghĩa |
| 13 | `customer.getLoginAttempts` | chỉ đọc `row` đầu tiên | lockout không hiệu quả với nhiều IP |
| 14 | `customer.getTokenByCode` | GC global > 10 phút | token reset chỉ sống 10 phút (có thể quá ngắn) |
| 15 | `account/register` | `if ($this->customer->isLogged()) {}` rỗng | dead code, không chặn đăng ký khi đã login |
| 16 | `account/address` | không có method `index` | route `account/address` = 404 |
| 17 | `account/account` | controller không tồn tại | dashboard 404 |
| 18 | `account/reward` | controller không tồn tại | link trong `module/account` hỏng |
| 19 | `register.html` | `{% if not config_telephone_status %}` | logic hiển thị field telephone bị đảo |
| 20 | `account/forgotten` language | text nói "20 characters" nhưng code enforce 40 | message sai |
| 21 | `login.login` | `json.customer` không chứa `token` | JS `customer.getToken()` = `undefined` → `customer_token=undefined` trên URL |
| 22 | `register.js` | không xử lý `json.redirect` | form không điều hướng sau đăng ký thành công |
| 23 | `config_password_*` seed = `6` | dùng như boolean, giá trị 6 là dữ liệu sai | mặc định bật cả 4 class requirement |
| 24 | `config_2fa_expire` = 90 | không được đọc ở bất kỳ đâu | setting vô dụng |
| 25 | `customer.custom_field`, `address.custom_field` | cột tồn tại nhưng không code nào đọc/ghi | custom fields đã bị bỏ ở 5.0 |
| 26 | `customer.token`, `customer.code` | cột legacy, không dùng | – |

### 23.7 Các điểm cần siết khi rebuild

1. Regenerate session ID sau login (chống fixation).
2. `hash_equals` cho mọi so sánh token.
3. Chuyển `customer_token` từ query param sang header (`X-Customer-Token`) hoặc cookie `HttpOnly`.
4. Đặt `httponly = true` cho session cookie (hiện `false`).
5. UNIQUE index cho `customer.email` (lowercase).
6. Rate limit theo IP cho login / forgotten / gdpr / authorize.send.
7. Validate `quantity ≤ order_product.quantity` và ownership khi tạo RMA.
8. Enumeration-safe messages cho register / login / forgotten.
9. `store_id` filter nhất quán ở `order.info`, `download.download`, `returns.*`.
10. Sửa `returns.history` để kiểm tra ownership.
11. Thêm endpoint unsubscribe newsletter có token.
12. Xoá/khôi phục `account/account` (dashboard) và `account/reward`.
13. `subscription.cancel` nên là POST.

---

## 24. Events & extension points

### 24.1 Event rows trong seed (`oc_event`), domain customer

| `code` | `trigger` | `action` | Mô tả |
|---|---|---|---|
| `activity.customer.add` | `catalog/model/account/customer.addCustomer/after` | `event/activity.addCustomer` | log đăng ký |
| `activity.customer.edit` | `catalog/model/account/customer.editCustomer/after` | `event/activity.editCustomer` | log sửa profile |
| `activity.customer.password` | `catalog/model/account/customer.editPassword/after` | `event/activity.editPassword` | log đổi/reset password |
| `activity.customer.forgotten` | `catalog/model/account/customer.addToken/after` | `event/activity.forgotten` | log yêu cầu quên MK |
| `activity.customer.login` | `catalog/model/account/customer.deleteLoginAttempts/after` | `event/activity.login` | log đăng nhập |
| `activity.customer.transaction` | `catalog/model/account/customer.addTransaction/after` | `event/activity.addTransaction` | log giao dịch |
| `activity.address.add` | `catalog/model/account/address.addAddress/after` | `event/activity.addAddress` | log thêm địa chỉ |
| `activity.address.edit` | `catalog/model/account/address.editAddress/after` | `event/activity.editAddress` | log sửa địa chỉ |
| `activity.address.delete` | `catalog/model/account/address.deleteAddress/after` | `event/activity.deleteAddress` | log xoá địa chỉ |
| `activity.order.add` | `catalog/model/checkout/order.addHistory/before` | `event/activity.addHistory` | log đơn mới |
| `activity.return.add` | `catalog/model/account/returns.addReturn/after` | `event/activity.addReturn` | log RMA |
| `mail.customer.add` | `catalog/model/account/customer.addCustomer/after` | `mail/register` | email chào mừng |
| `mail.customer.alert` | `catalog/model/account/customer.addCustomer/after` | `mail/register.alert` | email báo admin |
| `mail.customer.transaction` | `catalog/model/account/customer.addTransaction/after` | `mail/transaction` | email biến động số dư |
| `mail.customer.forgotten` | `catalog/model/account/customer.addToken/after` | `mail/forgotten` | email reset MK |
| `mail.customer.authorize` | `catalog/controller/account/authorize.send/after` | `mail/authorize` | email mã 2FA |
| `mail.customer.authorize_reset` | `catalog/model/account/customer.addToken/after` | `mail/authorize.reset` | email unlock 2FA |
| `mail.gdpr` | `catalog/model/account/gdpr.addGdpr/after` | `mail/gdpr` | email xác nhận GDPR |
| `mail.gdpr.delete` | `catalog/model/account/gdpr.editStatus/after` | `mail/gdpr.remove` | email hoàn tất xoá |
| `mail.admin.gdpr` | `admin/model/customer/gdpr.editStatus/after` | `mail/gdpr` | email approve/deny GDPR |
| `mail.admin.customer.approve` | `admin/model/customer/customer_approval.approveCustomer/after` | `mail/customer.approve` | email duyệt tài khoản |
| `mail.admin.customer.deny` | `admin/model/customer/customer_approval.denyCustomer/after` | `mail/customer.deny` | email từ chối |
| `mail.admin.customer.transaction` | `admin/model/customer/customer.addTransaction/after` | `mail/transaction` | email biến động số dư (admin tạo) |
| `mail.admin.return` | `admin/model/sale/returns.addHistory/after` | `mail/returns` | email đổi status RMA |

### 24.2 Event trigger naming convention

```
controller/<route>/before
controller/<route>/after
model/<route>/before
model/<route>/after
view/<route>/before
view/<route>/after
language/<route>/before
language/<route>/after
config/<route>/before
config/<route>/after
```

`<route>` dùng dấu `.` (ví dụ `account/customer.addCustomer`), **không** dùng `/` như phiên bản cũ.

### 24.3 Hook signature

```php
// before: có thể sửa $route, $args
public function handler(string &$route, array &$args): void

// after: có thể sửa $route, $args, $output
public function handler(string &$route, array &$args, &$output): void
```

`$output` là giá trị model method trả về (ví dụ `customer_id` từ `addCustomer`, `$customer_id` từ `addToken` args).

### 24.4 Extension points cho rebuild

| Điểm mở rộng | Cách làm |
|---|---|
| Thêm field vào form đăng ký | thêm vào `$required`, validate, mở rộng `addCustomer` + `oc_customer` |
| Thay đổi rule password | override `config_password_*`; hoặc hook `controller/account/register.save/before` |
| Thêm kênh thông báo (SMS, push) | hook `model/account/customer.addCustomer/after` |
| Thay đổi logic lockout | hook `model/account/customer.addLoginAttempt/before` |
| Thêm bước duyệt thủ công | dùng `customer_group.approval` + `customer_approval` |
| Thêm loại token mới | dùng `customer_token.type` (varchar(10)) + `addToken(customer_id, type, code)` |
| Thêm ledger mới | pattern `customer_transaction` / `customer_reward` |
| Thay đổi cách render address | `localisation/address_format` + placeholder |
| Thêm trang account mới | tạo `catalog/controller/account/<name>.php` + guard `login.validate` |

### 24.5 Task queue (email)

Email **không gửi đồng bộ**. Mọi mail controller tạo task:

```php
$task_data = [
    'code'   => 'mail_register' | 'mail_alert' | 'mail_forgotten' | 'mail_authorize' |
                'mail_gdpr' | 'mail_transaction' | ...,
    'action' => 'task/system/mail',
    'args'   => [
        'to'      => <email>,
        'from'    => config_email,
        'sender'  => config_name,
        'subject' => <subject>,
        'content' => <rendered HTML view>
    ]
];
model_setting_task->addTask($task_data);
```

Task được xử lý bởi cron (`task/system/mail`). **Rebuild cần queue worker riêng.**

---

## 25. Open questions / điểm chưa rõ

| # | Câu hỏi | Ghi chú |
|---|---|---|
| 1 | Route `account/account` (dashboard) render gì? | `catalog/controller/account/account.php` **không tồn tại**; ~15 chỗ link tới nó. Có thể dashboard được render bởi `extension/opencart/catalog/controller/module/account.php` (module) hoặc chưa port xong. Language file `account/account.php` có tồn tại. |
| 2 | Route `account/address` (list) render gì? | Không có `index()`. Chỉ có `address_list.html` + `address_list.js` (JS component). Endpoint `.list` cũng không tồn tại. |
| 3 | Route `account/reward` render gì? | Controller không tồn tại; language file có; `module/account` link tới. |
| 4 | Reorder flow? | Không có endpoint. `button_reorder` + `error_reorder` tồn tại trong language. |
| 5 | `config_password_uppercase = 6` nghĩa là gì? | Code dùng như boolean. Giá trị `6` giống `config_password_length` → nghi ngờ lỗi seed. Cần xác nhận với product owner: boolean hay min-count? |
| 6 | `config_2fa_expire = 90` dùng làm gì? | Không được đọc ở catalog. Có thể dự kiến là số ngày sống của cookie `customer_authorize` (hiện hardcode 90). |
| 7 | `customer.safe` / `customer.commenter` được set ở đâu? | Không có UI storefront. Có thể admin set hoặc dự phòng cho module review/comment. |
| 8 | `customer.custom_field` / `address.custom_field` / `order.custom_field` | Cột tồn tại nhưng không code nào dùng → custom fields bị bỏ ở 5.0? Cần xác nhận. |
| 9 | `customer.token` / `customer.code` | Legacy từ 3.x, đã thay bằng `customer_token` table. Có cần migrate? |
| 10 | Guest RMA: khách xem lại RMA ở đâu? | `returns.add/save/success` public nhưng `returns/index/info` yêu cầu login → guest chỉ gửi được, không tra cứu được. |
| 11 | Unsubscribe newsletter 1-click? | Không có. Cần bổ sung cho compliance. |
| 12 | `download` không giới hạn số lần tải | Có phải yêu cầu nghiệp vụ? |
| 13 | `config_gdpr_id = 0` mặc định | Trang GDPR 404 mặc định. Admin phải tạo information page và gán. |
| 14 | `text_subscription_trial` trong `account/subscription.php` language chỉ có 5 placeholder (`%s %f %d %s %d`) nhưng code `sprintf` truyền 6 args (`currency_code, trial_price, currency_value, trial_cycle, trial_frequency, trial_duration`); bản trong `account/order.php` có đủ 6 (`%s %f %f %d %s %d`) | Chuỗi mô tả subscription trong trang list bị lệch tham số — bug template. |
| 15 | `account/returns.history` route name | Code check `$this->request->get['route'] == 'account/return.history'` (số ít) nhưng route thật là `account/returns.history` → điều kiện không bao giờ đúng → luôn page 1. |
| 16 | `customer_history` | Bảng có nhưng không có UI storefront; admin có `customer/customer.history`? Cần kiểm tra domain admin. |
| 17 | `order.info` không lọc `store_id` | Cố ý (multi-store chia sẻ đơn) hay bug? |
| 18 | `session.httponly = false` | Cố ý để JS đọc? (JS framework dùng `sessionStorage`, không đọc cookie session). Có thể là sơ suất. |

---

## 26. Checklist kiểm thử cho đội rebuild

### 26.1 Registration
- [ ] Đăng ký với email đã tồn tại → `error.warning = error_exists`
- [ ] Đăng ký với password thiếu uppercase (khi `config_password_uppercase` bật) → `error.password` chứa "uppercase"
- [ ] Đăng ký với password 5 ký tự (min 6) → `error.password` chứa "between 6 and 40"
- [ ] Đăng ký với `customer_group_id` ngoài whitelist → `error.warning = error_customer_group`
- [ ] Đăng ký vào nhóm `approval=1` → `status=0`, có dòng `customer_approval`, **không** auto-login, redirect không có `customer_token`
- [ ] Đăng ký vào nhóm `approval=0` → `status=1`, auto-login, có `customer_ip`, redirect có `customer_token`
- [ ] Đăng ký thiếu `register_token` → `redirect` về `account/register`
- [ ] Đăng ký không tick `agree` (khi `config_account_id` trỏ tới information tồn tại) → `error_agree`
- [ ] `newsletter=1` → `oc_customer.newsletter = 1`
- [ ] Sau đăng ký, `customer_login` của email đó bị xoá sạch

### 26.2 Login
- [ ] Sai password 5 lần → lần 6 trả `error_attempts`
- [ ] Sau 1 giờ → login lại được
- [ ] `status=0` → `error_approved`
- [ ] Email không tồn tại → `error_login` (không lộ)
- [ ] Login thành công → `customer_ip` có dòng mới, `customer_login` bị xoá, `customer_token` mới
- [ ] Login thành công → `session.data.order_id`, `shipping/payment_method(s)` bị xoá
- [ ] Wishlist guest trong session → được merge vào DB, session wishlist rỗng
- [ ] `redirect` ngoài `config_url` → bị bỏ, dùng `account/account`
- [ ] `redirect` trong `config_url` → giữ nguyên + append `customer_token`
- [ ] Login khi đang login → session cũ bị logout trước
- [ ] Legacy md5/sha1 password → login được + rehash sang bcrypt

### 26.3 Password reset
- [ ] `forgotten.confirm` email không tồn tại → `error_not_found`
- [ ] `forgotten.confirm` email tồn tại → tạo 1 token `type=password`, gửi email
- [ ] Yêu cầu reset lần 2 → token cũ bị xoá, chỉ còn 1 token
- [ ] `reset?code=` sai → `session.error = error_code`, redirect login, token bị xoá
- [ ] `reset?code=` đúng nhưng `email` khác → `error_code`
- [ ] Token > 10 phút → `error_code`
- [ ] `password` thiếu `reset_token` → `session.error = error_session`
- [ ] `confirm != password` → `error.confirm`
- [ ] Reset thành công → password mới login được, token bị xoá

### 26.4 Address
- [ ] Thêm địa chỉ với `country.postcode_required=1` và postcode rỗng → `error_postcode`
- [ ] Thêm địa chỉ với country có zone nhưng `zone_id=0` → `error_zone`
- [ ] Thêm địa chỉ với `default=1` → các địa chỉ khác `default=0`
- [ ] Sửa địa chỉ default và đặt `default=0` → `error.warning = error_default`
- [ ] Xoá địa chỉ default → `error_default`
- [ ] Xoá địa chỉ duy nhất (không phải default) → `error_delete`
- [ ] Xoá địa chỉ đang dùng cho subscription → `error_subscription`
- [ ] Sửa địa chỉ đang là `session.data.shipping_address` → session được refresh + `order_id` bị xoá
- [ ] Customer A không sửa/xoá được địa chỉ của customer B

### 26.5 Wishlist
- [ ] Guest thêm wishlist → `error = text_login`, `total` = số item trong session
- [ ] Guest thêm cùng product 2 lần → session wishlist không nhân đôi (`array_unique`)
- [ ] Login → wishlist guest được merge, session wishlist rỗng
- [ ] Login thêm cùng product 2 lần → chỉ 1 dòng DB, `date_added` refresh
- [ ] Product bị xoá → tự động prune khỏi wishlist khi xem
- [ ] Wishlist store A không hiện ở store B

### 26.6 Order
- [ ] Order `status=0` không hiện trong list
- [ ] Order của customer khác → 404
- [ ] Order guest (`customer_id=0`) → 404
- [ ] `invoice_no=0` → hiển thị rỗng
- [ ] `order_history.notify=0` → comment bị ẩn

### 26.7 Returns
- [ ] Guest tạo RMA được (không cần login), `customer_id=0`
- [ ] RMA có `return_status_id = config_return_status_id`
- [ ] Thiếu `order_id` → `error_order_id`
- [ ] Thiếu `return_reason_id` → `error_reason`
- [ ] Captcha (khi `'returns' ∈ config_captcha_page`) fail → `error.captcha`
- [ ] `config_return_id != 0` và không agree → `error.warning = error_agree`
- [ ] Customer không xem được RMA của người khác

### 26.8 Downloads
- [ ] Order `status=5` (Complete) → file hiện trong list
- [ ] Order `status=1` (Pending) → file không hiện
- [ ] Tải file → `download_report` có dòng mới
- [ ] `mask` rỗng → filename = basename thật
- [ ] `mask` có giá trị → filename = basename(mask)
- [ ] File không tồn tại trên đĩa → không hiện trong list
- [ ] `download_id` của customer khác → redirect về `account/download`

### 26.9 Transactions
- [ ] Balance = `SUM(amount)` của mọi dòng
- [ ] List sắp xếp theo `date_added` (hiện tại ASC do bug — rebuild nên DESC)
- [ ] Customer không có endpoint tạo transaction

### 26.10 Subscriptions
- [ ] `remaining > 0` → cancel trả `error_duration` với số kỳ còn lại
- [ ] `trial_remaining > 0` → `error_duration` với `trial_remaining + remaining`
- [ ] Đã cancelled → `error_canceled`
- [ ] Cancel thành công → `subscription_history` có dòng status = `config_subscription_canceled_status_id`
- [ ] Customer không xem được subscription của người khác

### 26.11 2FA
- [ ] `config_2fa=0` → `account/authorize` redirect `common/home`
- [ ] `config_2fa=1`, login lần đầu → mọi route bị chặn về `account/authorize`
- [ ] `authorize.send` → email chứa code 6 ký tự
- [ ] Nhập sai 1, 2 lần → `error_code`, `total` tăng
- [ ] Nhập sai lần 3 → redirect `account/authorize.reset`
- [ ] Nhập đúng → `status=1`, `total=0`, redirect đích
- [ ] Request tiếp theo → **không** bị chặn (status=1)
- [ ] `authorize.confirm` → email unlock
- [ ] `authorize.unlock` → `total=0` toàn bộ thiết bị, customer bị logout
- [ ] `account/logout` **không** bị chặn bởi 2FA

### 26.12 GDPR
- [ ] `config_gdpr_id=0` → `information/gdpr` 404
- [ ] `action` không hợp lệ → `error.action`
- [ ] Email sai format → `error.email`
- [ ] Request lần 1 → tạo `oc_gdpr` status 0, gửi email
- [ ] Request lần 2 cùng action → không tạo mới, vẫn `success`
- [ ] Click link confirm → status 0 → 1
- [ ] Admin approve export → status 3
- [ ] Admin approve remove → status 2
- [ ] Admin deny → status -1
- [ ] Cron sau `config_gdpr_limit` ngày → status 2 → 3 + email `gdpr_delete`

### 26.13 Session
- [ ] Cookie session có `SameSite` theo config, `HttpOnly=false`, `Secure` khi HTTPS
- [ ] `session_id` không khớp regex `^[a-zA-Z0-9,\-]{22,52}$` → Exception
- [ ] Customer bị admin khoá (`status=0`) → request kế tiếp tự logout
- [ ] Customer bị xoá → request kế tiếp tự logout
- [ ] `session.data.customer.customer_group_id` override `config_customer_group_id`
- [ ] Currency: session > cookie > config; cookie sống 30 ngày
- [ ] Language: query `language=` > SEO prefix > `config_language_catalog`

---

## 27. Phụ lục — Bảng route ↔ model method ↔ bảng DB

| Route | Model methods | Bảng đọc | Bảng ghi |
|---|---|---|---|
| `account/register.save` | `account/customer_group.getCustomerGroup`, `account/customer.getTotalCustomersByEmail`, `account/customer.addCustomer`, `account/customer.addLogin`, `account/customer.deleteLoginAttempts`, `catalog/information.getInformation`, `account/approval.addApproval` | `customer_group`, `customer_group_description`, `customer`, `information` | `customer`, `customer_approval`, `customer_ip` |
| `account/login.login` | `account/customer.getLoginAttempts`, `getCustomerByEmail`, `addLoginAttempt`, `addLogin`, `deleteLoginAttempts`, `account/wishlist.addWishlist` | `customer_login`, `customer`, `customer_wishlist` | `customer_login`, `customer_ip`, `customer_wishlist`, `customer` (lang+ip) |
| `account/logout` | – | – | – |
| `account/forgotten.confirm` | `account/customer.getCustomerByEmail`, `addToken` | `customer` | `customer_token` |
| `account/forgotten.reset` | `account/customer.getTokenByCode`, `deleteTokenByCode` | `customer_token`, `customer` | `customer_token` (delete) |
| `account/forgotten.password` | `getTokenByCode`, `editPassword`, `deleteTokenByCode` | `customer_token`, `customer` | `customer`, `customer_token` |
| `account/password.save` | `editPassword` | – | `customer` |
| `account/edit.save` | `getTotalCustomersByEmail`, `editCustomer` | `customer` | `customer` |
| `account/address.save` | `localisation/country.getCountry`, `localisation/zone.getTotalZonesByCountryId`, `account/address.addAddress/editAddress/getAddress` | `country`, `zone`, `address` | `address` |
| `account/address.delete` | `account/address.getTotalAddresses/deleteAddresses`, `account/subscription.getTotalSubscriptionBy{Shipping,Payment}AddressId` | `address`, `subscription` | `address` |
| `account/wishlist.*` | `account/wishlist.*`, `catalog/product.getProduct`, `tool/image.resize`, `localisation/stock_status.getStockStatus` | `customer_wishlist`, `product`, `stock_status` | `customer_wishlist` |
| `account/order` | `account/order.getOrders/getTotalOrders/getTotalProductsByOrderId`, `localisation/order_status.getOrderStatus` | `order`, `order_product`, `order_status` | – |
| `account/order.info` | `account/order.getOrder/getProducts/getOptions/getSubscription/getTotals/getHistories`, `account/subscription.getProductByOrderProductId`, `tool/upload.getUploadByCode` | `order`, `order_product`, `order_option`, `order_subscription`, `order_total`, `order_history`, `subscription_product`, `upload` | – |
| `account/download` | `account/download.getDownloads/getTotalDownloads` | `order`, `order_product`, `product_to_download`, `download`, `download_description` | – |
| `account/download.download` | `account/download.getDownload/addReport` | `order`, `order_product`, `product_to_download`, `download` | `download_report` |
| `account/transaction` | `account/transaction.getTransactions/getTotalTransactions` | `customer_transaction` | – |
| `account/returns.add` | `account/order.getOrder`, `catalog/product.getProduct`, `localisation/return_reason.getReturnReasons`, `catalog/information.getInformation` | `order`, `product`, `return_reason`, `information` | – |
| `account/returns.save` | `account/returns.addReturn` | – | `return` |
| `account/returns` | `account/returns.getReturns/getTotalReturns` | `return`, `return_status` | – |
| `account/returns.info` | `account/returns.getReturn/getHistories/getTotalHistories` | `return`, `return_reason`, `return_action`, `return_status`, `return_history` | – |
| `account/subscription` | `account/subscription.getSubscriptions/getTotalSubscriptions/getTotalProducts`, `localisation/subscription_status.getSubscriptionStatus` | `subscription`, `subscription_product`, `subscription_status` | – |
| `account/subscription.info` | `account/subscription.getSubscription/getProducts/getOptions/getHistories`, `account/address.getAddress`, `account/order.getOrdersBySubscriptionId` | `subscription`, `subscription_product`, `subscription_option`, `subscription_history`, `address`, `order` | – |
| `account/subscription.cancel` | `account/subscription.getSubscription`, `checkout/subscription.addHistory` | `subscription` | `subscription_history` |
| `account/newsletter.save` | `account/customer.editNewsletter` | – | `customer` |
| `account/authorize*` | `account/customer.getAuthorizeByToken/addAuthorize/editAuthorizeStatus/editAuthorizeTotal/addToken/deleteTokenByCode/resetAuthorizes` | `customer_authorize`, `customer_token`, `customer` | `customer_authorize`, `customer_token` |
| `information/gdpr.action` | `account/gdpr.getGdprsByEmail/addGdpr` | `gdpr` | `gdpr` |
| `information/gdpr.success` | `account/gdpr.getGdprByCode/editStatus` | `gdpr` | `gdpr` |

---

*Hết tài liệu Domain 02 — Customer & Account.*
