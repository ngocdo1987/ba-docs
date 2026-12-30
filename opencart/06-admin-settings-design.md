# 06 — Admin Back-Office: Settings · Localisation · Users · Design/Layout · Reports · Maintenance · Tasks/Cron

> **Nguồn:** OpenCart `5.0.0.0 Alpha`, base `upload/`.
> **Phạm vi:** toàn bộ back-office cấu hình & vận hành. Đây là artifact duy nhất team rebuild nhìn thấy cho domain này — mọi bảng, key, regex, thông điệp lỗi đều được trích trực tiếp từ code.
> **Quy ước:** mọi route admin đều yêu cầu `user_token` (query param) + session đăng nhập + quyền `access` trên route. Mọi endpoint ghi (`.save`, `.delete`, `.enable`, `.disable`) yêu cầu quyền `modify`. Toàn bộ endpoint JSON trả `Content-Type: application/json`.

---

## 0. Actors & Entry Points

### 0.1 Actors

| Actor | Mô tả | Quyền |
|---|---|---|
| `Administrator` (user_group_id = 1) | Toàn quyền, permission JSON chứa ~250 route trong cả `access` và `modify` | tất cả |
| `Demonstration` / `Marketing` / `Product Data Entry` / `Order Processing` (id 2..5) | Seed groups với `permission = ''` → **không có quyền gì** cho tới khi admin gán | none |
| `Store owner` / `sysadmin` | Người cấu hình `setting/setting` | `modify setting/setting` |
| `Cron runner` (CLI) | `php admin/index.php start` → chạy task queue | bypass session (CLI) |
| `API consumer` | Dùng `api.username` + `api.key` + IP whitelist | route `api/*` |

### 0.2 Entry points (routes admin)

| Nhóm | Route | Method | Ghi chú |
|---|---|---|---|
| Settings | `setting/setting` (index), `setting/setting.save`, `setting/setting.theme` | GET, POST(JSON), GET | `theme` trả URL ảnh preview theme |
| Stores | `setting/store`, `.list`, `.form`, `.save`, `.delete` | GET/POST | `.form` vừa add vừa edit qua `store_id` |
| Localisation | `localisation/{language,currency,country,zone,geo_zone,order_status,return_status,return_reason,return_action,stock_status,subscription_status,length_class,weight_class,tax_class,tax_rate,address_format,identifier,location}` mỗi cái có `.list .form .save .delete` (+ `.enable .disable` cho language, currency, country, zone) | GET/POST | currency thêm `.refresh` |
| Users | `user/user` (+`.login .logout .authorize .deleteAuthorize`), `user/user_permission`, `user/api`, `user/profile` | GET/POST | `user/user_permission` = nhóm quyền (không phải `user/user_group`) |
| Design | `design/layout`, `design/banner`, `design/seo_url`, `design/seo_regex`, `design/translation`, `design/template`, `design/sass` | GET/POST | |
| Menu | `tool/menu` | GET/POST | menu admin (không phải menu catalog) |
| Reports | `report/report` (hub), `report/online`; các report thật nằm ở `extension/opencart/report/<code>` | GET | xem §7 |
| Tools | `tool/backup`, `tool/upload`, `tool/log`, `tool/notification`, `tool/upgrade` | GET/POST | |
| Marketplace/ops | `marketplace/task`, `marketplace/cron`, `marketplace/event`, `marketplace/startup`, `marketplace/ssr`, `marketplace/extension`, `marketplace/installer` | GET/POST | UI quản trị event/cron/startup/ssr/task |
| Developer | `common/developer` (+`.run .clear`) | GET/POST | sinh static HTML cache |
| Cron entry | `cron/cron` | GET (public, không cần token) | scheduler |

> ⚠️ **Không tồn tại** trong 5.0.0.0 Alpha (dù prompt liệt kê): `admin/controller/setting/{extension,task,cron,api,ssr,startup,event,notification}.php`, `admin/controller/design/menu.php`, `admin/controller/report/{sale,customer,product,marketing,statistics,subscription}.php`, `admin/controller/common/maintenance.php`, `admin/controller/tool/image.php`, `admin/controller/tool/error_log.php`. Chức năng tương ứng đã **dời** sang: `marketplace/{task,cron,event,startup,ssr}.php`, `tool/menu.php`, `extension/opencart/admin/controller/report/*`, `catalog/controller/common/maintenance.php`, `admin/model/tool/image.php` (chỉ model), `tool/log.php`.

---

## 1. SETTINGS (Cấu hình)

### 1.1 Data model

```sql
CREATE TABLE `oc_setting` (
  `setting_id` int(11) NOT NULL AUTO_INCREMENT,
  `store_id`   int(11) NOT NULL DEFAULT 0,
  `code`       varchar(128) NOT NULL,
  `key`        varchar(128) NOT NULL,
  `value`      mediumtext NOT NULL,
  `serialized` tinyint(1) NOT NULL DEFAULT 0,
  PRIMARY KEY (`setting_id`)
);
```

**Không có index nào** (kể cả `store_id`/`code`/`key`). Đây là điểm nghẽn hiệu năng đã biết: mỗi request đều `SELECT * FROM setting WHERE store_id IN (0, N)`. Team rebuild **nên** thêm `KEY (store_id, code, key)`.

`key` là từ khoá MySQL → luôn phải backtick.

### 1.2 Semantics (cực kỳ quan trọng — 5 hàm đọc/ghi khác nhau)

| Hàm | SQL | Ngữ nghĩa |
|---|---|---|
| `getSettings(int $store_id = 0)` | `WHERE store_id = N OR store_id = 0 ORDER BY store_id ASC` | **Có kế thừa**. Trả cả row của store 0 và store N, store 0 trước. |
| `getSetting(string $code, int $store_id = 0)` | `WHERE store_id = N AND code = 'code'` | **KHÔNG kế thừa** — chỉ đúng store đó. Dùng cho form store. |
| `getValue(string $key, int $store_id = 0)` | `WHERE store_id = N AND key = 'key'` | Không kế thừa. Trả `''` nếu không có row; `[]` nếu serialized rỗng. |
| `editSetting(string $code, array $data, int $store_id = 0)` | `DELETE WHERE code+store_id` rồi `INSERT` từng key | **Ghi đè toàn bộ** (destructive replace). |
| `editValue(string $code, string $key, $value, int $store_id = 0)` | `UPDATE ... WHERE code+key+store_id` | Chỉ update row đã tồn tại; **không insert**. |
| `deleteSetting(code, store_id)` / `deleteSettingsByCode(code)` / `deleteSettingsByStoreId(store_id)` | DELETE | |

**Quy tắc prefix trong `editSetting`:**

```php
foreach ($data as $key => $value) {
    if (substr($key, 0, strlen($code)) == $code) {   // ← LỌC THEO PREFIX
        INSERT ...
    }
}
```

→ `editSetting('config', $post)` **chỉ lưu** các key bắt đầu bằng `config`. Mọi field khác trong `$_POST` bị **im lặng bỏ qua**. Đây là cơ chế tách namespace: `config_*` → code `config`; `payment_cod_*` → code `payment_cod`; `module_banner_*` → code `module_banner`.

**Serialization:**

```php
'value'      => $this->db->escape(!is_array($value) ? $value : json_encode($value)),
'serialized' => (bool)is_array($value)
```

- Scalar (string/int/bool) → lưu raw, `serialized = 0`.
- Array (kể cả associative keyed by `language_id`, hoặc list) → `json_encode`, `serialized = 1`.
- Đọc: `serialized ? ($value ? json_decode($value, true) : []) : $value`.
- ⚠️ `(bool)false` được nội suy thành `''` trong SQL → MySQL non-strict lưu `0`. Trong strict mode sẽ **lỗi**. Team rebuild phải bind tham số đúng kiểu.

**Boolean convention:** mọi `config_*` boolean lưu dạng chuỗi `'0'`/`'1'`. Form dùng `<x-switch name="config_x" value="1">`; nếu switch tắt thì field **không được submit** → `editSetting` không insert → key **biến mất** khỏi DB → `config->get()` trả `null`. Đây là lý do `(bool)$this->config->get(...)` và `(array)$this->config->get(...)` xuất hiện khắp nơi. **Rebuild: phải coi "key vắng mặt" == false/[]**.

### 1.3 Multi-store override semantics

**Catalog** (`catalog/controller/startup/setting.php`):

```php
$store_info = $this->model_setting_store->getStoreByHostname($hostname);
if (isset($this->request->get['store_id']))      config_store_id = (int)get['store_id'];
elseif ($store_info)                             config_store_id = $store_info['store_id'];
else                                             config_store_id = 0;

$results = getSettings(config_store_id);   // store 0 rows TRƯỚC, store N rows SAU
foreach ($results as $r) {
    $config->set($r['key'], $r['serialized'] ? json_decode($r['value'], true) : $r['value']);
}
```

→ **Store N thắng store 0** vì `ORDER BY store_id ASC` + ghi đè tuần tự. Không có merge sâu: nếu store N định nghĩa `config_description` thì **toàn bộ** mảng bị thay, không merge từng language.

**Admin** (`admin/controller/startup/setting.php`): chỉ load `getSettings(0)` → admin **luôn** thấy cấu hình store mặc định.

**Hệ quả:** một key chỉ tồn tại ở store 0 sẽ được **mọi** store kế thừa. Một key bị "tắt" ở store N (không có row) sẽ **fallback** về store 0 → **không thể tắt một boolean ở store con nếu store 0 bật**. Đây là bug thiết kế đã biết; rebuild nên thêm cờ "explicit override" hoặc lưu `'0'` thay vì xoá row.

### 1.4 Tab & section structure (`setting/setting`)

View: `admin/view/template/setting/setting.twig`. 5 tab:

| Tab id | Nhãn (biến twig) | Sections (`<legend>`) |
|---|---|---|
| `tab-general` | `tab_general` | `text_general`, `text_store` |
| `tab-local` | `tab_local` | `text_region`, `text_language`, `text_currency`, `text_measurement` |
| `tab-option` | `tab_option` | `text_product`, `text_review`, `text_cms`, `text_legal`, `text_tax`, `text_account`, `text_checkout`, `text_order_status`, `text_subscription_status`, `text_stock_status`, `text_image`, `text_captcha`, `text_security` |
| `tab-mail` | `tab_mail` | `text_general`, `text_smtp`, `text_mail_alert` |
| `tab-server` | `tab_server` | `text_general`, `text_security`, `text_error` |

> ⚠️ **Bug alpha:** `tab_general`, `tab_local`, `tab_option`, `tab_mail`, `tab_server` **không được định nghĩa** trong `admin/language/en-gb/setting/setting.php` và **không được set** trong controller → tab hiển thị **nhãn rỗng**. Rebuild phải bổ sung: General / Local / Option / Mail / Server.

### 1.5 Bảng đầy đủ các key `config_*`

Cột "Mặc định" = giá trị seed trong `install/opencart-en-gb.sql` (store_id = 0, code = `config`).

#### Tab GENERAL — section `text_general`

| Key | Kiểu | Mặc định | Validation | Ghi chú |
|---|---|---|---|---|
| `config_description` | array `[language_id => {meta_title, meta_description, meta_keyword}]` | `{"1":{"meta_title":"Your Store","meta_description":"","meta_keyword":""}}` | `meta_title` 1..64 **bắt buộc** mỗi ngôn ngữ → `error['meta_title_'.$language_id]` | **serialized**. Lưu ý: `config_description` là key **duy nhất** trong tab này không có tiền tố `config_` ở dạng scalar. |
| `config_name` | string | `Your Store` | chỉ check non-empty → `error['name']` | Thông điệp lỗi nói "3 and 32 characters" nhưng **không** enforce độ dài. Cột DB `store.name` = varchar(64). |
| `config_owner` | string | `Your Name` | 3..64 → `error['owner']` | |
| `config_address` | string | `Address 1` | 3..256 → `error['address']` | Thông điệp `setting/store` nói 10..256, `setting/setting` nói 3..256. Code enforce **3**. |
| `config_email` | string | `''` | `oc_strlen ≤ 96` **và** `FILTER_VALIDATE_EMAIL` → `error['email']` | |
| `config_telephone` | string | `123456789` | không validate | |
| `config_theme` | select (code của theme extension) | `basic` | không validate | Nguồn: `model_setting_extension->getExtensionsByType('theme')` |
| `config_layout_id` | int (layout_id) | `4` | không validate | Nguồn: `model_design_layout->getLayouts()` |
| `config_image` | string (path ảnh trong `DIR_IMAGE`) | `''` | không validate | Preview qua `model_tool_image->resize()` |
| `config_open` | textarea | `''` | không | Giờ mở cửa |
| `config_comment` | textarea | `''` | không | Ghi chú cho khách |
| `config_location_list[]` | array int (location_id) | *(không có trong seed)* | không | ⚠️ **Mismatch**: view submit `config_location_list[]`, controller đọc `config_location`. Rebuild chọn **một** tên. |
| `config_country_id` | int (country_id) | `222` (United States) | phải tồn tại: `getCountry()` → `error['country']` | |
| `config_country_list[]` | array int | toàn bộ 240+ country_id | không | **serialized**. Danh sách quốc gia hiển thị ở storefront. |
| `config_zone_id` | int (zone_id) | `3563` | nếu `getTotalZonesByCountryId(config_country_id) > 0` mà rỗng → `error['zone']` | |
| `config_timezone` | select | `UTC` | không | Nguồn: `timezone_identifiers_list()`, label kèm offset `(P)`. Được `date_default_timezone_set()` + `SET time_zone = date('P')` lúc boot. |

#### Tab LOCAL — section `text_region`

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_language_catalog` | select (language.code) | `en-gb` | không |
| `config_language_list[]` | array string (code) | `["en-gb"]` | không, serialized |
| `config_language_admin` | select (language.code) | `en-gb` | không |

#### Tab LOCAL — section `text_language` / `text_currency`

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_currency` | select (currency.code) | `USD` | không |
| `config_currency_list[]` | array string (code) | `["AUD","CNY","EUR","HKD","INR","GBP","RUB","USD"]` | không, serialized |
| `config_currency_engine` | select | `ecb` | Nguồn: currency extensions **đang enabled** (`currency_<code>_status = 1`) |
| `config_currency_auto` | bool | `1` | không |

#### Tab LOCAL — section `text_measurement`

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_length_class_id` | int | `1` (Centimeter) | không |
| `config_weight_class_id` | int | `1` (Kilogram) | không |

#### Tab OPTION — Products

| Key | Kiểu | Mặc định | Validation | Ghi chú |
|---|---|---|---|---|
| `config_product_description_length` | int | `100` | non-empty → `error['product_description_length']` | Giới hạn ký tự mô tả ngắn trong list view |
| `config_pagination` | int | `10` | non-empty → `error['pagination']` | Số item/trang storefront |
| `config_product_count` | bool | `1` | không | Đếm sản phẩm trong subcategory ở menu — **cảnh báo hiệu năng** |
| `config_pagination_admin` | int | `10` | non-empty → `error['pagination_admin']` (dùng chung message `error_pagination`) | Số item/trang admin. **Mọi** controller admin dùng key này. |
| `config_autocomplete_limit` | int | `5` | non-empty → `error['autocomplete_limit']` | |
| `config_product_report_status` | int (order_status_id) | `5` (Complete) | không | Order status dùng để tính "đã mua" cho report; cũng là điều kiện ghi `product_report` |

#### Tab OPTION — Reviews

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_review_status` | bool | `1` | không |
| `config_review_purchased` | bool | `1` | không |
| `config_review_guest` | bool | `1` | không |

#### Tab OPTION — CMS

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_article_description_length` | int | `600` | non-empty → `error['article_description_length']` |
| `config_comment_status` | bool | `1` | không |
| `config_comment_approve` | bool | `1` | không |
| `config_comment_interval` | int (phút) | `1` | không (0 = tắt flood protection) |

#### Tab OPTION — Legal

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_cookie_id` | int (information_id) | `0` | không |
| `config_gdpr_id` | int (information_id) | `0` | không |
| `config_gdpr_limit` | int (ngày) | `180` | không |

#### Tab OPTION — Taxes

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_tax` | bool | `1` | không — "Display Prices With Tax" |
| `config_tax_default` | enum `shipping`\|`payment` | `shipping` | không |
| `config_tax_customer` | enum `shipping`\|`payment` | `shipping` | không |

#### Tab OPTION — Customers

| Key | Kiểu | Mặc định | Validation | Ghi chú |
|---|---|---|---|---|
| `config_customer_online` | bool | `0` | không | Bật ghi `customer_online` |
| `config_customer_online_expire` | int (phút) | `1` | non-empty → `error['customer_online_expire']` | |
| `config_customer_activity` | bool | `0` | không | Ghi `customer_activity` |
| `config_customer_search` | bool | `0` | không | Ghi `customer_search` |
| `config_customer_group_id` | int | `1` (Default) | không | Nhóm khách mặc định |
| `config_customer_group_list[]` | array int | `["1"]` | nếu list non-empty **và** `config_customer_group_id` không nằm trong list → `error['customer_group_display']` | serialized |
| `config_customer_price` | bool | `0` | không | Chỉ hiện giá khi đã đăng nhập |
| `config_telephone_status` | bool | `0` | không | ⚠️ controller đọc `config_telephone_display` (sai) — catalog dùng `config_telephone_status` |
| `config_telephone_required` | bool | `0` | không | |
| `config_2fa` | bool | *(không có trong seed → null)* | không | 2FA cho khách |
| `config_login_attempts` | int | `5` | `< 1` → `error['login_attempts']` | Khoá tài khoản 1 giờ sau N lần sai |
| `config_password_uppercase` | int | `6` | không | Số ký tự uppercase tối thiểu (customer) |
| `config_password_lowercase` | int | `6` | không | |
| `config_password_number` | int | `6` | không | |
| `config_password_symbol` | int | `6` | không | |
| `config_password_length` | int | `6` | không | |

#### Tab OPTION — Account / Checkout

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_account_id` | int (information_id) | `3` | không — "Account Terms" |
| `config_shared` | bool | `0` | không — chia sẻ cart giữa các store khác domain |
| `config_cart_weight` | bool | `1` | không |
| `config_checkout_guest` | bool | `1` | không |
| `config_checkout_payment_address` | bool | `0` | không |
| `config_checkout_shipping_address` | bool | `0` | không |
| `config_checkout_id` | int (information_id) | `0` | không — "Checkout Terms" |
| `config_invoice_prefix` | string | `INV-<YYYY>-00` (SQL: `CONCAT('INV-', YEAR(CURDATE()), '-00')`) | không | Nếu rỗng khi render, controller tự sinh `'INV-' . date('Y') . '-00'`. Invoice number reset về 1 cho mỗi prefix khác nhau. |

#### Tab OPTION — Order Status

| Key | Kiểu | Mặc định | Validation | Ghi chú |
|---|---|---|---|---|
| `config_order_status_id` | int | `1` (Pending) | không | Status mặc định khi tạo order |
| `config_processing_status[]` | array int | `["5","1","2","12","3"]` | **bắt buộc ít nhất 1** (`!isset`) → `error['processing_status']` | serialized. Khi order đạt 1 trong các status này → trừ stock + redeem coupon |
| `config_complete_status[]` | array int | `["5","3"]` | **bắt buộc ít nhất 1** → `error['complete_status']` | serialized. Cho phép tải downloadable + tính doanh thu report |
| `config_failed_status_id` | int | `7` (Failed) | không | |
| `config_void_status_id` | int | `16` (Voided) | không | |
| `config_fraud_status_id` | int | `8` (Fraud) | không | |

#### Tab OPTION — Subscription Status

| Key | Mặc định |
|---|---|
| `config_subscription_status_id` | `1` (Pending) |
| `config_subscription_active_status_id` | `2` |
| `config_subscription_expired_status_id` | `3` |
| `config_subscription_suspended_status_id` | `4` |
| `config_subscription_canceled_status_id` | `5` |
| `config_subscription_failed_status_id` | `6` |
| `config_subscription_denied_status_id` | `7` |

#### Tab OPTION — API / Stock / Affiliate / Return / Captcha

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_api_id` | int (api_id) | `1` | không — API user mặc định admin dùng |
| `config_stock_status_id` | int | `7` (In Stock) | không |
| `config_stock_display` | bool | `0` | không |
| `config_stock_warning` | bool | `0` | không |
| `config_stock_checkout` | bool | `0` | không |
| `config_affiliate_status` | bool | *(không seed)* | không |
| `config_affiliate_approval` | bool | *(không seed)* | không |
| `config_affiliate_auto` | bool | *(không seed)* | ép `(bool)` khi render |
| `config_affiliate_commission` | float | *(không seed)* | ép `(float)` khi render |
| `config_affiliate_id` | int (information_id) | *(không seed)* | không |
| `config_return_status_id` | int | `2` (Pending) | không |
| `config_return_id` | int (information_id) | `0` | không |
| `config_captcha` | select (captcha extension code) | `basic` | Nguồn: captcha extensions **đang enabled** |
| `config_captcha_page[]` | array enum | `["review","return","contact"]` | serialized. Giá trị hợp lệ: `register`, `guest`, `review`, `comment`, `returns`, `contact` |

#### Tab OPTION — Images

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_logo` | string | `catalog/opencart-logo.png` | không |
| `config_icon` | string | `catalog/opencart.ico` | không (help: PNG 16x16) |
| `config_image_default_width` | int | `300` | non-empty (cùng height) → `error['image_default']` (message `error_image_category`) |
| `config_image_default_height` | int | `300` | |
| `config_image_thumb_width` | int | `500` | non-empty → `error['image_thumb']` |
| `config_image_thumb_height` | int | `500` | |
| `config_image_popup_width` | int | `800` | non-empty → `error['image_popup']` |
| `config_image_popup_height` | int | `800` | |

#### Tab MAIL

| Key | Kiểu | Mặc định | Validation |
|---|---|---|---|
| `config_mail_engine` | enum `''`\|`mail`\|`smtp` | `''` | không |
| `config_mail_parameter` | string | `''` | không (vd `-f email@store.com`) |
| `config_mail_smtp_hostname` | string | `''` | không (hỗ trợ prefix `tls://`, `ssl://`) |
| `config_mail_smtp_username` | string | `''` | không |
| `config_mail_smtp_password` | string | `''` | không |
| `config_mail_smtp_port` | int | `25` | không |
| `config_mail_smtp_timeout` | int | `5` | không |
| `config_mail_alert[]` | array enum | `["order"]` | serialized. Giá trị: `account`, `affiliate`, `order`, `review` |
| `config_mail_alert_email` | string | `''` | không (comma separated) |

#### Tab SERVER

| Key | Kiểu | Mặc định | Validation | Ghi chú |
|---|---|---|---|---|
| `config_maintenance` | bool | `0` | không | Bật → `startup/maintenance` chặn storefront trả `503` + `Retry-After: 3600`, trừ khi đăng nhập admin |
| `config_seo_url` | bool | `0` | không | Cần mod_rewrite + `.htaccess` |
| `config_user_2fa` | bool | *(không seed)* | nếu bật **và** `config_mail_engine` rỗng → `error['warning'] = error_user_2fa` | 2FA cho admin user |
| `config_2fa_expire` | int (ngày) | `90` | không | |
| `config_user_password_uppercase` | int | `6` | không | |
| `config_user_password_lowercase` | int | `6` | không | |
| `config_user_password_number` | int | `6` | không | |
| `config_user_password_symbol` | int | `6` | không | |
| `config_user_password_length` | int | `5` | không | Dùng làm min length khi validate password admin |
| `config_error_display` | bool | `1` | không | |
| `config_error_log` | bool | `1` | không | |

#### Extension-level settings (cùng bảng `setting`, khác `code`)

Mọi extension lưu theo pattern `<type>_<code>_<key>` với `code = <type>_<code>`:

- `currency_ecb` → `currency_ecb_status`
- `dashboard_activity` → `dashboard_activity_status`, `dashboard_activity_sort_order`, `dashboard_activity_width`
- `module_category` → `module_category_status`
- `payment_cod` → `payment_cod_status`, `payment_cod_sort_order`, `payment_cod_order_status_id`, `payment_cod_geo_zone_id`, `payment_cod_total`
- `report_sale_order` → `report_sale_order_status`, `report_sale_order_sort_order`
- `captcha_basic` → `captcha_basic_status`

Quy ước: `_status` (bool), `_sort_order` (int), `_width` (int, dashboard), phần còn lại tuỳ extension. `model_setting_extension->uninstall($type, $code)` gọi `deleteSettingsByCode($type . '_' . $code)` → **xoá sạch** setting của extension.

### 1.6 Settings save — validation order & error keys

Thứ tự kiểm tra trong `Setting::save()` (dừng tích luỹ, không dừng sớm — **tất cả** lỗi được trả):

1. `hasPermission('modify','setting/setting')` → `error['warning'] = error_permission`
2. `config_name` non-empty → `error['name']`
3. từng `config_description[lang].meta_title` 1..64 → `error['meta_title_<lang>']`
4. `config_owner` 3..64 → `error['owner']`
5. `config_address` 3..256 → `error['address']`
6. `config_email` ≤96 & valid → `error['email']`
7. `config_country_id` tồn tại → `error['country']`
8. `zone_total && !config_zone_id` → `error['zone']`
9. `config_product_description_length` → `error['product_description_length']`
10. `config_pagination` → `error['pagination']`
11. `config_pagination_admin` → `error['pagination_admin']`
12. `config_autocomplete_limit` → `error['autocomplete_limit']`
13. `config_article_description_length` → `error['article_description_length']`
14. customer_group_list non-empty && default ∉ list → `error['customer_group_display']`
15. `config_login_attempts < 1` → `error['login_attempts']`
16. `config_customer_online_expire` → `error['customer_online_expire']`
17. `!isset(config_processing_status)` → `error['processing_status']`
18. `!isset(config_complete_status)` → `error['complete_status']`
19. image_default w/h → `error['image_default']`
20. image_thumb w/h → `error['image_thumb']`
21. image_popup w/h → `error['image_popup']`
22. `config_user_2fa && !config_mail_engine` → `error['warning'] = error_user_2fa`
23. Nếu có `error` mà chưa có `error['warning']` → `error['warning'] = error_warning`

Thành công: `editSetting('config', $post)` (store 0) → `{"success": "Success: You have modified settings!"}`.

> **Không** có validation nào cho: `config_timezone`, `config_language_*`, `config_currency*`, `config_length_class_id`, `config_weight_class_id`, `config_theme`, `config_layout_id`, `config_tax*`, `config_order_status_id`, `config_stock_status_id`, `config_captcha*`, `config_mail_*`, `config_error_*`, `config_seo_url`, `config_maintenance`. Đây là lỗ hổng: có thể lưu `config_country_id` không tồn tại qua đường khác (vd `editValue`).

---

## 2. STORE MANAGEMENT (Đa cửa hàng)

### 2.1 Data model

```sql
CREATE TABLE `oc_store` (
  `store_id` int(11) NOT NULL AUTO_INCREMENT,
  `name`     varchar(64) NOT NULL,
  `url`      varchar(255) NOT NULL,
  PRIMARY KEY (`store_id`)
);
```

Chỉ 3 cột. **Tất cả** cấu hình của store nằm ở `setting` với `store_id = store.store_id`. `store_id = 0` là store mặc định và **không có row** trong bảng `store` (được tổng hợp từ `config_name` + `HTTP_CATALOG`).

### 2.2 List

`setting/store.getList()`:
- Nếu `page == 1` → chèn dòng ảo `store_id = 0`, `name = config_name`, `url = HTTP_CATALOG`, `edit = setting/setting`.
- Cộng `getStores()` (ORDER BY `url` ASC) + `getTotalStores()`.
- `total = 1 + getTotalStores()`.
- Phân trang bằng `config_pagination_admin`.

### 2.3 Create / Edit

`Store::save()`:
- Nếu `!post['store_id']` → `addStore($post)` rồi `editSetting('config', $post, $new_store_id)`; trả `json['store_id']`.
- Ngược lại → `editStore($store_id, $post)` + `editSetting('config', $post, $store_id)`.

**`addStore()` side effects (rất quan trọng):**

```php
INSERT INTO store SET name = $data['config_name'], url = $data['config_url'];

// 1. Copy layout_route từ store 0
foreach (getRoutesByStoreId(0) as $r)
    addRoute($r['layout_id'], ['store_id' => $new_id] + $r);

// 2. Copy seo_url từ store 0
foreach (getSeoUrlsByStoreId(0) as $r)
    addSeoUrl($r['key'], $r['value'], $r['keyword'], $new_id, $r['language_id'], $r['sort_order']);

cache->delete('store');
```

→ Store mới **kế thừa toàn bộ layout assignment + SEO URL** của store mặc định. Đây là hành vi then chốt: nếu không copy, store mới sẽ không có layout nào (`getLayout()` trả 0) và không có SEO keyword.

`editStore()` chỉ `UPDATE store SET name, url` + `cache->delete('store')`. **Không** đụng `setting`.

### 2.4 Delete

`Store::delete()` kiểm tra tuần tự cho **từng** store_id trong `selected`:

| Điều kiện | Lỗi |
|---|---|
| `!$store_id` (tức store 0) | `error['error'] = error_default` ("You cannot delete your default store!") |
| `getTotalOrdersByStoreId($id) > 0` | `error['error'] = sprintf(error_store, $order_total)` |
| `getTotalSubscriptionsByStoreId($id) > 0` | `error['error'] = sprintf(error_store, $subscription_total)` |

> ⚠️ Cả hai dùng chung message `error_store` = `'Warning: Store %s cannot be found!'` — **sai ngữ nghĩa** (đáng lẽ là `error_order` / `error_subscription`). Rebuild nên sửa.

Nếu pass → `deleteStore($id)` + `deleteSetting('config', $id)`.

**`deleteStore()` cascade (đầy đủ):**

```
DELETE FROM store WHERE store_id = N
catalog_category    -> deleteLayoutsByStoreId(N), deleteStoresByStoreId(N)
catalog_information -> deleteLayoutsByStoreId(N), deleteStoresByStoreId(N)
catalog_manufacturer-> deleteLayoutsByStoreId(N), deleteStoresByStoreId(N)
catalog_product     -> deleteLayoutsByStoreId(N), deleteStoresByStoreId(N)
customer_gdpr       -> deleteGdprsByStoreId(N)
design_template     -> deleteTemplatesByStoreId(N)
design_translation  -> deleteTranslationsByStoreId(N)
design_seo_url      -> deleteSeoUrlsByStoreId(N)
setting             -> deleteSettingsByStoreId(N)
cache->delete('store')
```

> ⚠️ **Thiếu:** `layout_route` của store N **không** bị xoá (chỉ `catalog_*_to_layout` bị xoá). Row mồ côi trong `layout_route` sẽ khiến `getLayout()` trả layout_id không tồn tại. Rebuild phải thêm `deleteRoutesByStoreId(N)` (hàm này **đã có** trong model nhưng không được gọi).

### 2.5 Store form fields

`setting/store.form` render **3 tab** (`tab-general`, `tab-local`, `tab-option`) — **không** có Mail/Server/Security/Error. Các key được submit:

```
config_url, config_description[lang][meta_title|meta_description|meta_keyword],
config_theme, config_layout_id, config_name, config_owner, config_address,
config_email, config_telephone, config_image, config_open, config_comment,
config_location_list[], config_country_id, config_zone_id,
config_language_catalog, config_currency,
config_product_description_length, config_pagination, config_product_count,
config_article_description_length, config_cookie_id, config_gdpr_id,
config_tax, config_tax_default, config_tax_customer,
config_customer_group_id, config_customer_group_list[], config_customer_price,
config_account_id, config_cart_weight, config_checkout_guest, config_checkout_id,
config_stock_display, config_stock_checkout,
config_logo, config_icon,
config_image_thumb_width, config_image_thumb_height,
config_image_popup_width, config_image_popup_height
```

**Fallback khi form trống** (giá trị mặc định cứng trong controller — khác seed SQL):

| Key | Fallback form |
|---|---|
| `config_country_id` | `config->get('config_country_id')` (kế thừa store 0) |
| `config_zone_id` | `config->get('config_zone_id')` |
| `config_language_catalog` | `config->get('config_language_catalog')` |
| `config_currency` | `config->get('config_currency')` |
| `config_product_description_length` | `100` |
| `config_pagination` | `15` ← **khác seed (10)** |
| `config_product_count` | `10` ← **khác seed (1)** |
| `config_article_description_length` | `100` ← **khác seed (600)** |
| `config_image_thumb_width/height` | `228` / `228` ← khác seed (500) |
| `config_image_popup_width/height` | `500` / `500` ← khác seed (800) |

→ Rebuild nên **thống nhất** một bộ default duy nhất (khuyến nghị dùng seed SQL) và bỏ các literal rải rác.

### 2.6 Store URL & SSL

- `config_url` **bắt buộc** (`error['url'] = error_url` "Store URL required!"). Không validate format URL.
- Help text: phải có `/` ở cuối, **không** dùng subdirectory, phải trỏ domain/subdomain riêng.
- SSL: `store` table **không** có cột SSL. SSL được suy ra từ `$this->request->server['HTTPS']` khi tính `$hostname` trong `catalog/startup/setting.php`:
  ```php
  $hostname = ($request->server['HTTPS'] ? 'https://' : 'http://')
            . str_replace('www.', '', $request->server['HTTP_HOST'])
            . rtrim(dirname($request->server['PHP_SELF']), '/.\\') . '/';
  ```
  → `getStoreByHostname($hostname)` match **chính xác** `store.url`. Hệ quả: `www.` bị strip, trailing slash bắt buộc, scheme phải khớp. Nếu không match → store 0.
- **Không** có cờ "default store" trong DB — store 0 luôn là default.
- Override qua `?store_id=N` trên query string catalog (dùng cho preview).

---

## 3. LOCALISATION

### 3.1 Language

```sql
CREATE TABLE `oc_language` (
  `language_id` int(11) AI,
  `name`        varchar(32),
  `code`        varchar(5),
  `locale`      varchar(255),
  `extension`   varchar(255),
  `status`      tinyint(1) DEFAULT 0,
  `sort_order`  int(3) DEFAULT 0,
  PRIMARY KEY (`language_id`), KEY `name` (`name`)
);
```

| Field | Validation | Error key |
|---|---|---|
| `name` | 1..32 | `error['name']` = "Language Name must be between 1 and 32 characters!" |
| `code` | 2..5 | `error['code']` |
| `locale` | 2..255 | `error['locale']` = "Locale required!" |
| `extension` | không validate | — (rỗng = language core trong `catalog/language/`) |
| `sort_order` | không, default 1 khi add | — |
| `status` | không, default 1 khi add | — |
| `code` unique | `getLanguageByCode` + `(info && (!id \|\| info.id != id))` | `error['code'] = error_exists` |

**`addLanguage()` side effects — copy toàn bộ description từ `config_language_id`:**

Model lặp qua **25 nhóm** và copy bản ghi description của ngôn ngữ mặc định sang `language_id` mới:

```
catalog/attribute        (getDescriptionsByLanguageId → addDescription)
catalog/attribute_group
design/banner            (getImagesByLanguageId → addImage)
catalog/category
localisation/country
customer/customer_group
customer/custom_field    (+ custom_field_value)
catalog/download
catalog/filter           (+ filter_group)
catalog/information
localisation/length_class
catalog/manufacturer
catalog/option           (+ option_value)
localisation/order_status
catalog/product          (getDescriptionsByLanguageId → addDescription)
catalog/product          (getAttributesByLanguageId → addAttribute)
localisation/return_action
localisation/return_reason
localisation/return_status
localisation/stock_status
catalog/subscription_plan
localisation/subscription_status
design/seo_url           (getSeoUrlsByLanguageId → addSeoUrl)
cms/topic
localisation/weight_class
localisation/zone
```

Sau đó tạo SEO keyword cho chính ngôn ngữ:

```php
// store 0
foreach (getLanguages() as $language)
    addSeoUrl('language', $data['code'], $data['code'], 0, $language['language_id'], -2);

// mỗi store khác
foreach (getStores() as $store)
  foreach (getLanguages() as $language)
    addSeoUrl('language', $data['code'], $data['code'], $store['store_id'], $language['language_id'], -2);
```

→ `sort_order = -2` là sentinel cho "keyword ngôn ngữ tự sinh" (không cho sửa qua UI SEO URL thường).

Cuối cùng `cache->delete('language')`.

**`deleteLanguage()` cascade** — xoá description ở **tất cả** bảng có `language_id`, và **đặc biệt**:

```php
deleteSeoUrlsByLanguageId($language_id);
deleteSeoUrlsByKeyValue('language', $language_info['code']);   // xoá cả keyword 'language' ở mọi store
```

> ⚠️ Bug: `subscription_status` gọi `deleteStockStatusesByLanguageId()` (copy-paste từ stock_status) — may mắn là hàm tồn tại và xoá đúng bảng `subscription_status`? Không: `model_localisation_subscription_status->deleteStockStatusesByLanguageId()` là method riêng của SubscriptionStatus model, xoá `subscription_status`. Chỉ tên hàm sai.

**Delete guards** (`Language::delete()`):

| Guard | Lỗi |
|---|---|
| `config_language` == code | `error['error'] = error_default` |
| `config_language_admin` == code | `error['error'] = error_admin` |
| `getTotalStoresByLanguage(code) > 0` | `sprintf(error_store, $store_total)` |
| `getTotalOrdersByLanguageId($id) > 0` | `sprintf(error_order, $order_total)` |

> ⚠️ Guard dùng `config_language` nhưng key thực tế là `config_language_catalog` → guard **không bao giờ** trigger. Rebuild phải dùng `config_language_catalog`.
> ⚠️ `getTotalStoresByLanguage` query `key = 'config_language'` (legacy key) → luôn trả 0. Phải đổi thành `config_language_catalog`.

**List:** sort mặc định `ORDER BY sort_order, name`; cho phép sort `name|code|sort_order`. Cache key `language.<md5(sql)>`. Trả mảng **keyed by `language_id`** (không phải list) + field `image` = URL cờ:
- không extension → `HTTP_CATALOG . 'catalog/language/<code>/<code>.png'`
- có extension → `HTTP_CATALOG . 'extension/<ext>/catalog/language/<code>/<code>.png'`

**Enable/Disable:** bulk qua `selected[]`, gọi `editStatus(id, true|false)`.

### 3.2 Currency

```sql
CREATE TABLE `oc_currency` (
  `currency_id` int(11) AI,
  `title` varchar(32), `code` varchar(3),
  `symbol_left` varchar(12), `symbol_right` varchar(12),
  `decimal_place` int(1) DEFAULT 2,
  `value` double(15,8),
  `status` tinyint(1) DEFAULT 0,
  `date_modified` datetime,
  PRIMARY KEY (`currency_id`)
);
```

| Field | Validation | Error |
|---|---|---|
| `title` | 3..32 | `error['title']` |
| `code` | `oc_strlen == 3` **chính xác** | `error['code']` = "Currency Code must contain 3 characters!" |
| `code` unique | `getCurrencyByCode` | `error['code'] = error_exists` |
| `symbol_left/right` | không | — |
| `decimal_place` | không | — |
| `value` | không (ép `(float)`) | — |
| `status` | không | — |

`date_modified = NOW()` mỗi lần add/edit.

**`value` semantics:** tỷ giá **so với currency mặc định** (`config_currency`). Currency mặc định phải có `value = 1.00000000`. Seed: GBP 0.61250001, EUR 0.92000002, USD 1.0, ...

**Conversion (`system/library/cart/currency.php`):**

```php
convert($value, $from, $to):
    $from = currencies[$from]['value'] ?? 1;
    $to   = currencies[$to]['value']   ?? 1;
    return $value * ($to / $from);

format($number, $currency, $value = 0, $format = true):
    if (!isset(currencies[$currency])) return '';
    $value = $value ?: currencies[$currency]['value'];
    $number = round($number, decimal_place);
    $amount = $value ? (float)$number * $value : (float)$number;
    if (!$format) return $amount;
    return symbol_left . number_format($amount, decimal_place, decimal_point, thousand_point) . symbol_right;
```

Toàn bộ bảng `currency` được load **1 lần** trong constructor (không cache DB, không filter status). `has($code)` kiểm tra tồn tại.

**Auto-update:** `config_currency_auto = 1` + `cron/currency` (cycle `day`) → tạo task `task/admin/currency.refresh` → `extension/<vendor>/currency/<config_currency_engine>.currency(config_currency)` → sau đó task `task/admin/currency` ghi `admin/view/data/localisation/currency.json`.

`Currency::refresh()` (nút "Refresh" thủ công) cũng chỉ tạo task:
```php
$task = ['code' => 'currency', 'action' => 'task/admin/currency.refresh', 'args' => []];
```

**Delete guards:**

| Guard | Lỗi |
|---|---|
| `config_currency == code` | `error['error'] = error_default` |
| `getTotalStoresByCurrency(code) > 0` | `sprintf(error_store, $n)` |
| `getTotalOrdersByCurrencyId($id) > 0` | `sprintf(error_order, $n)` |

> ⚠️ `getTotalStoresByCurrency` query `key = 'config_currency'` — key này **đúng** (không có hậu tố `_list`). OK.
> ⚠️ `error_exists` message = "Currency does not exist!" — ngược nghĩa (dùng khi **đã tồn tại**). Rebuild phải sửa.

**List:** sort `title|code|value|date_modified`, default `ORDER BY title`. Cache `currency.<md5(sql)>`. Trả mảng **keyed by `code`**.

### 3.3 Country

```sql
CREATE TABLE `oc_country` (
  `country_id` int(11) AI, `iso_code_2` varchar(2), `iso_code_3` varchar(3),
  `address_format_id` int(11) DEFAULT 0, `postcode_required` tinyint(1),
  `status` tinyint(1) DEFAULT 1, PRIMARY KEY (`country_id`)
);
CREATE TABLE `oc_country_description` (
  `country_id` int(11), `language_id` int(11), `name` varchar(255),
  PRIMARY KEY (`country_id`,`language_id`), KEY `name` (`name`)
);
```

| Field | Validation | Error |
|---|---|---|
| `country_description[lang].name` | 1..128 | `error['name_<lang>']` |
| `iso_code_2` | `oc_strlen == 2` | `error['iso_code_2']` |
| `iso_code_3` | `oc_strlen == 3` | `error['iso_code_3']` |
| `address_format_id` | không | — |
| `postcode_required` | không | — |
| `status` | không | — |

**Delete guards:** `config_country_id == id` → `error_default`; `getTotalAddressesByCountryId` → `error_address`; `getTotalZonesByCountryId` → `error_zone`; `getTotalZoneToGeoZoneByCountryId` → `error_zone_to_geo_zone`.

**AJAX helper:** `localisation/country.country&country_id=N` → JSON `{country fields..., zone: [zones]}` (dùng cho dropdown phụ thuộc ở form store/setting).

### 3.4 Zone

```sql
CREATE TABLE `oc_zone` (
  `zone_id` int(11) AI, `country_id` int(11), `code` varchar(32),
  `status` tinyint(1) DEFAULT 1, PRIMARY KEY (`zone_id`)
);
CREATE TABLE `oc_zone_description` (
  `zone_id` int(11), `language_id` int(11), `name` varchar(255),
  PRIMARY KEY (`zone_id`,`language_id`), KEY `name` (`name`)
);
```

| Field | Validation | Error |
|---|---|---|
| `zone_description[lang].name` | 1..128 | `error['name_<lang>']` |
| `country_id` | không | — |
| `code` | không | — |

**Delete guards:** `config_zone_id == id` → `error_default`; `getTotalStoresByZoneId` → `error_store`; `getTotalAddressesByZoneId` → `error_address`; `getTotalZoneToGeoZoneByZoneId` → `error_zone_to_geo_zone`.

### 3.5 Geo Zone (composition)

```sql
CREATE TABLE `oc_geo_zone` (
  `geo_zone_id` int(11) AI, `name` varchar(32), `description` varchar(255),
  PRIMARY KEY (`geo_zone_id`)
);
CREATE TABLE `oc_zone_to_geo_zone` (
  `zone_to_geo_zone_id` int(11) AI,
  `geo_zone_id` int(11), `country_id` int(11), `zone_id` int(11) DEFAULT 0,
  PRIMARY KEY (`zone_to_geo_zone_id`)
);
```

| Field | Validation | Error |
|---|---|---|
| `name` | 3..32 | `error['name']` |
| `description` | 3..255 | `error['description']` |
| `zone_to_geo_zone[]` | **không validate** (khối `if (!isset(...)) { }` rỗng trong controller) | — |

**Composition semantics:**
- Một geo zone = tập hợp các cặp `(country_id, zone_id)`.
- `zone_id = 0` → **toàn bộ quốc gia** đó.
- `zone_id > 0` → chỉ tỉnh/bang đó.
- Cùng một geo zone có thể chứa nhiều nước và nhiều zone.
- `editGeoZone()` → `deleteZoneToGeoZones($geo_zone_id)` rồi insert lại toàn bộ (destructive replace).

**Delete guard:** `getTotalTaxRatesByGeoZoneId($id) > 0` → `sprintf(error_tax_rate, $n)` = "Warning: This geo zone cannot be deleted as it is currently assigned to one or more tax rates!" (message **không** có `%s` nhưng dùng `sprintf` → PHP 8 trả nguyên chuỗi, an toàn).

### 3.6 Order / Return / Subscription Status (description-in-same-table)

Đây là pattern **khác** với country/zone: bảng status **chứa luôn** `language_id` trong PK, không có bảng `_description` riêng.

```sql
oc_order_status        (order_status_id AI, language_id, name varchar(32),  PK(order_status_id, language_id))
oc_return_status       (return_status_id AI, language_id, name varchar(32), PK(...))
oc_return_reason       (return_reason_id AI, language_id, name varchar(128),PK(...))
oc_return_action       (return_action_id AI, language_id, name varchar(64), PK(...))
oc_stock_status        (stock_status_id AI, language_id, name varchar(32),  PK(...))
oc_subscription_status (subscription_status_id AI, language_id, name varchar(32), PK(...))
```

**Cơ chế `addOrderStatus` (đại diện cho cả 6):**

```php
$order_status_id = 0;
foreach ($data['order_status'] as $language_id => $order_status) {
    if (!$order_status_id) {
        INSERT INTO order_status SET language_id = $language_id, name = $order_status['name'];
        $order_status_id = getLastId();       // ← ID lấy từ dòng ĐẦU TIÊN
    } else {
        addDescription($order_status_id, $language_id, $order_status);
    }
}
```

→ ID được sinh từ language đầu tiên trong mảng POST; các ngôn ngữ còn lại insert cùng ID. **Thứ tự mảng POST quyết định** giá trị ID.

**`editOrderStatus`:** `deleteOrderStatus($id)` (xoá **tất cả** ngôn ngữ) rồi insert lại toàn bộ → ID **giữ nguyên** vì dùng `addDescription($id, ...)` với ID tường minh.

| Entity | Name validation | Error |
|---|---|---|
| order_status | 3..32 | `error['name_<lang>']` |
| return_status | 3..32 | `error['name_<lang>']` |
| return_reason | 3..128 | `error['name_<lang>']` |
| return_action | 3..64 | `error['name_<lang>']` |
| stock_status | 3..32 | `error['name_<lang>']` |
| subscription_status | 3..32 | `error['name_<lang>']` |

**`getOrderStatuses()`** filter theo `config_language_id` (hoặc `filter_language_id`), cache `order_status.<md5(sql)>`.

**Delete guards:**

| Entity | Guards |
|---|---|
| order_status | `config_order_status_id == id` → `error_default`; `getTotalOrdersByOrderStatusId` → `error_order`; `getTotalHistoriesByOrderStatusId` → `error_order` |
| return_status | `config_return_status_id == id` → `error_default`; `getTotalReturnsByReturnStatusId` → `error_return`; `getTotalHistoriesByReturnStatusId` → `error_return` |
| return_reason | `getTotalReturnsByReturnReasonId` → `error_return` |
| return_action | `getTotalReturnsByReturnActionId` → `error_return` |
| stock_status | `getTotalProductsByStockStatusId` → `error_product` |
| subscription_status | `config_subscription_status_id == id` → `error_default`; `getTotalSubscriptionsBySubscriptionStatusId` → `error_subscription`; `getTotalHistoriesBySubscriptionStatusId` → `error_subscription` |

> ⚠️ `order_status` chỉ guard `config_order_status_id`, **không** guard `config_failed_status_id` / `config_void_status_id` / `config_fraud_status_id` / `config_processing_status` / `config_complete_status`. Cùng với `subscription_status` (chỉ guard 1 trong 7 key). Rebuild phải guard **tất cả** key tham chiếu.

### 3.7 Length / Weight Class

```sql
oc_length_class (length_class_id AI, value decimal(15,8), PK)
oc_length_class_description (length_class_id, language_id, title varchar(32), unit varchar(4), PK(length_class_id, language_id))
oc_weight_class (weight_class_id AI, value decimal(15,8) DEFAULT 0, PK)
oc_weight_class_description (weight_class_id, language_id, title varchar(32), unit varchar(4), PK)
```

| Field | Validation | Error |
|---|---|---|
| `*_class_description[lang].title` | 3..32 | `error['title_<lang>']` |
| `*_class_description[lang].unit` | non-empty **và** `oc_strlen ≤ 4` | `error['unit_<lang>']` |
| `value` | không (ép `(float)`) | — |

**`value` semantics:** hệ số quy đổi **về đơn vị gốc**. Seed: length 1 = Centimeter (value 1.0), 2 = Inch (2.54), 3 = Millimeter (0.1). Weight 1 = Kilogram (1.0), 2 = Gram (0.001), 3 = Pound (0.45359237), 4 = Ounce (0.0283495).

**Conversion (`system/library/cart/{length,weight}.php`):**

```php
convert($value, $from, $to):
    if ($from == $to) return $value;
    $from = classes[$from]['value'] ?? 1;
    $to   = classes[$to]['value']   ?? 1;
    return $value * ($to / $from);

format($value, $id, $dp = '.', $tp = ','):
    return number_format($value, 2, $dp, $tp) . classes[$id]['unit'];   // hoặc không unit nếu không tồn tại
```

Load 1 lần trong constructor, filter theo `config_language_id`.

**Delete guards:** `config_length_class_id`/`config_weight_class_id == id` → `error_default`; `getTotalProductsByLengthClassId`/`getTotalProductsByWeightClassId` → `error_product`.

---

## 4. TAX CONFIGURATION & ENGINE

### 4.1 Data model

```sql
oc_tax_class (tax_class_id AI, title varchar(32), description varchar(255), PK)

oc_tax_rate (tax_rate_id AI, geo_zone_id int DEFAULT 0, name varchar(32),
             rate decimal(15,4) DEFAULT 0, type char(1), PK)

oc_tax_rate_to_customer_group (tax_rate_id, customer_group_id, PK(tax_rate_id, customer_group_id))

oc_tax_rule (tax_rule_id AI, tax_class_id, tax_rate_id,
             based varchar(10), priority int(5) DEFAULT 1, PK)
```

`based` ∈ `{'store','payment','shipping'}`. `type` ∈ `{'F','P'}`.

### 4.2 Tax Class CRUD

| Field | Validation | Error |
|---|---|---|
| `title` | 3..32 | `error['title']` |
| `description` | 3..255 | `error['description']` |
| `tax_rule[]` | **không validate** | — |

`addTaxClass` → INSERT class, rồi `foreach ($data['tax_rule'] as $rule) addTaxRule($id, $rule)`.
`editTaxClass` → UPDATE, `deleteTaxRules($id)`, re-insert toàn bộ (destructive replace).
`deleteTaxClass` → DELETE class + `deleteTaxRules` + `cache->delete('tax_class')`.

`addTaxRule`:
```php
INSERT INTO tax_rule SET tax_class_id, tax_rate_id, based = $data['based'], priority = (int)$data['priority'];
```

`getTaxRules($tax_class_id)` → `ORDER BY priority ASC`.

**Delete guard:** `getTotalProductsByTaxClassId($id) > 0` → `sprintf(error_product, $n)`.

### 4.3 Tax Rate CRUD

| Field | Validation | Error |
|---|---|---|
| `name` | 3..32 | `error['name']` |
| `rate` | non-empty (`!$post['rate']`) | `error['rate']` = "Tax Rate required!" |
| `type` | không | — |
| `geo_zone_id` | không | — |
| `tax_rate_customer_group[]` | không; mặc định `[config_customer_group_id]` khi add | — |

`addTaxRate` → INSERT rate, rồi `foreach ($data['tax_rate_customer_group'] as $cg) addCustomerGroup($rate_id, $cg)`.
`editTaxRate` → UPDATE, `deleteCustomerGroups($id)`, re-insert.
`deleteTaxRate` → DELETE rate + `deleteCustomerGroups($id)`.

`getTaxRate` / `getTaxRates` LEFT JOIN `geo_zone` để lấy `geo_zone` name.

**Delete guard:** `getTotalTaxRulesByTaxRateId($id) > 0` → `sprintf(error_tax_rule, $n)` = "Warning: This tax rate cannot be deleted as it is currently assigned to %s tax classes!". Query dùng `COUNT(DISTINCT tax_class_id)`.

### 4.4 Tax engine — resolution at runtime

**Bước 1 — khởi tạo** (`catalog/controller/startup/tax.php`, pre-action thứ 6):

```php
$registry->set('tax', new Tax($registry));

if (isset($session->data['shipping_address']))
    $tax->setShippingAddress(session.shipping_address.country_id, session.shipping_address.zone_id);
elseif ($config->get('config_tax_default') == 'shipping')
    $tax->setShippingAddress($config->get('config_country_id'), $config->get('config_zone_id'));

if (isset($session->data['payment_address']))
    $tax->setPaymentAddress(session.payment_address.country_id, session.payment_address.zone_id);
elseif ($config->get('config_tax_default') == 'payment')
    $tax->setPaymentAddress($config->get('config_country_id'), $config->get('config_zone_id'));

$tax->setStoreAddress($config->get('config_country_id'), $config->get('config_zone_id'));
```

→ Cả 3 loại địa chỉ **luôn** được nạp (store luôn nạp; shipping/payment nạp có điều kiện).

**Bước 2 — query cho mỗi `based`** (giống hệt nhau, chỉ khác `tr1.based`):

```sql
SELECT tr1.tax_class_id, tr2.tax_rate_id, tr2.name, tr2.rate, tr2.type, tr1.priority
FROM oc_tax_rule tr1
LEFT  JOIN oc_tax_rate tr2                    ON tr1.tax_rate_id = tr2.tax_rate_id
INNER JOIN oc_tax_rate_to_customer_group tr2cg ON tr2.tax_rate_id = tr2cg.tax_rate_id
LEFT  JOIN oc_zone_to_geo_zone z2gz           ON tr2.geo_zone_id = z2gz.geo_zone_id
LEFT  JOIN oc_geo_zone gz                     ON tr2.geo_zone_id = gz.geo_zone_id
WHERE tr1.based = '<store|payment|shipping>'
  AND tr2cg.customer_group_id = <config_customer_group_id>
  AND z2gz.country_id = <country_id>
  AND (z2gz.zone_id = '0' OR z2gz.zone_id = <zone_id>)
ORDER BY tr1.priority ASC
```

**Bước 3 — lưu trữ:**

```php
$tax_rates[$tax_class_id][$tax_rate_id] = [
  'tax_rate_id', 'name', 'rate', 'type', 'priority'
];
```

→ **Keyed by `tax_rate_id`** ⇒ nếu cùng một rate xuất hiện ở nhiều `based` type hoặc nhiều `zone_to_geo_zone` row, chỉ **một** entry tồn tại (lần ghi sau thắng). Priority **không** dùng để cộng dồn.

**Bước 4 — tính toán:**

```php
calculate($value, $tax_class_id, $calculate = true):
    if ($tax_class_id && $calculate) {
        $amount = 0;
        foreach (getRates($value, $tax_class_id) as $r) $amount += $r['amount'];
        return $value + $amount;
    }
    return $value;

getTax($value, $tax_class_id):      // chỉ trả phần thuế
    $amount = 0;
    foreach (getRates(...) as $r) $amount += $r['amount'];
    return $amount;

getRates($value, $tax_class_id):
    foreach ($tax_rates[$tax_class_id] as $tax_rate) {
        $amount = $tax_rate_data[$tax_rate['tax_rate_id']]['amount'] ?? 0;
        if     ($tax_rate['type'] == 'F') $amount += $tax_rate['rate'];              // FIXED
        elseif ($tax_rate['type'] == 'P') $amount += ($value / 100 * $tax_rate['rate']); // PERCENT
        $tax_rate_data[$id] = [..., 'amount' => $amount];
    }
```

**Công thức chính thức:**

```
tax_amount(class, value) = Σ_{rate ∈ class}  ( type == 'F' ? rate : value × rate / 100 )
price_with_tax           = value + tax_amount
```

Trong đó `value` là **giá gốc** cho **mọi** rate — không compounding giữa các priority. `priority` chỉ ảnh hưởng thứ tự `ORDER BY` và (gián tiếp) rate nào "thắng" khi trùng `tax_rate_id`.

**Bước 5 — hiển thị:** `config_tax = 1` → hiện giá đã gồm thuế; `0` → hiện giá chưa thuế. `config_tax_customer` quyết định dùng địa chỉ nào của khách (shipping/payment) khi đã đăng nhập.

### 4.5 Tax resolution — ví dụ

Cấu hình:
- `tax_class` "Taxable Goods" (id 1)
- `tax_rate` A: name "VAT", rate 20, type P, geo_zone "UK"
- `tax_rate` B: name "Eco Fee", rate 5, type F, geo_zone "UK"
- `tax_rule`: (class 1, rate A, based=store, priority=1), (class 1, rate B, based=store, priority=2)
- `tax_rate_to_customer_group`: A→[1], B→[1]
- `zone_to_geo_zone`: geo_zone "UK" ← (country 222, zone 0)

Khách ở US/zone 3563, `config_customer_group_id = 1`, `config_country_id = 222`:

```
setStoreAddress(222, 3563):
  match: z2gz.country_id = 222 ✓, z2gz.zone_id = 0 → điều kiện (0 OR 3563) ✓
  → tax_rates[1][A] = {rate:20, type:P, priority:1}
  → tax_rates[1][B] = {rate:5,  type:F, priority:2}

calculate(100, 1) → getRates(100, 1):
  A: amount = 100/100*20 = 20
  B: amount = 5
  Σ = 25 → return 125.00
```

### 4.6 Tax — edge cases then chốt

| Tình huống | Hành vi |
|---|---|
| `tax_rate.geo_zone_id = 0` | **Rate KHÔNG BAO GIỜ áp dụng.** `LEFT JOIN zone_to_geo_zone` không match → `z2gz.country_id = NULL` → `NULL = X` là NULL → row bị lọc. Muốn "áp dụng toàn cầu" phải tạo geo zone chứa mọi quốc gia với `zone_id = 0`. |
| Tax rate không có row trong `tax_rate_to_customer_group` | `INNER JOIN` → rate **không bao giờ** áp dụng. Form add mặc định gán `[config_customer_group_id]`. |
| `tax_class_id = 0` (sản phẩm không chịu thuế) | `calculate()` trả nguyên `$value`. |
| `calculate = false` | Trả nguyên `$value` (dùng khi đã hiển thị giá gồm thuế). |
| Cùng `tax_rate_id` ở cả `store` và `shipping` | Chỉ 1 entry; `priority` bị ghi đè bởi lần set sau (`setStoreAddress` chạy cuối). |
| `priority` khác nhau | Không cộng dồn — chỉ thứ tự. |
| 2 rate cùng `tax_rate_id` trong 2 geo zone cùng match | Chỉ 1 entry (keyed by tax_rate_id) → **không** bị tính 2 lần. |
| `config_customer_group_id` không có trong `tax_rate_to_customer_group` | Rate bị loại. |

---

## 5. USERS & GROUPS

### 5.1 Data model

```sql
oc_user (user_id AI, user_group_id int DEFAULT 0, username varchar(20),
         password varchar(255), firstname varchar(32), lastname varchar(32),
         email varchar(96), image varchar(255) DEFAULT '', ip varchar(40) DEFAULT '',
         status tinyint(1) DEFAULT 0, date_added datetime, PK(user_id))

oc_user_group (user_group_id AI, name varchar(64), permission text, PK)

oc_user_login (user_login_id AI, user_id, ip varchar(40), user_agent varchar(255), date_added, PK)

oc_user_token (user_token_id AI, user_id, code text, type varchar(10), date_added, PK)

oc_user_authorize (user_authorize_id AI, user_id, token varchar(96), total int(1) DEFAULT 0,
                   ip varchar(40), user_agent varchar(255), status tinyint(1) DEFAULT 0,
                   date_added datetime, date_expire datetime, PK)
```

> **Không có** bảng IP whitelist cho admin user. Cột `user.ip` chỉ **ghi lại** IP đăng nhập gần nhất (`UPDATE user SET ip = oc_get_ip()` mỗi request có session). IP whitelist **chỉ** tồn tại cho **API user** (`api_ip`).

### 5.2 User CRUD

| Field | Validation | Error key | Message |
|---|---|---|---|
| `username` | 3..20 | `error['username']` | "Username must be between 3 and 20 characters!" |
| `username` unique | `getUserByUsername` + `(info && (!id \|\| id != info.id))` | `error['warning']` | `error_username_exists` |
| `firstname` | 1..32 | `error['firstname']` | |
| `lastname` | 1..32 | `error['lastname']` | |
| `email` | `oc_validate_email` (≤96, có `@`, IDN→ASCII nếu có `idn_to_ascii`, `FILTER_VALIDATE_EMAIL`) | `error['email']` | |
| `email` unique | `getUserByEmail` | `error['warning']` | `error_email_exists` |
| `password` | xem §5.3 | `error['password']` | |
| `confirm` | phải == `password` | `error['confirm']` | "Password and password confirmation do not match!" |
| `user_group_id` | không | — | |
| `image` | không | — | |
| `status` | không | — | |

**Password chỉ validate khi** `$post['password']` khác rỗng **hoặc** `!isset($post['user_id'])` (tức là tạo mới).
→ Edit user mà để trống password = **không đổi mật khẩu**.

**Hash:** `password_hash(html_entity_decode($password, ENT_QUOTES, 'UTF-8'), PASSWORD_DEFAULT)` (bcrypt).

`editUser` UPDATE các field thường, rồi **nếu** `$data['password']` khác rỗng → UPDATE riêng password.

**Delete:** `deleteUser` → DELETE user + `deleteAuthorizes($id)` + `deleteLogins($id)`.
Guard: `$this->user->getId() == $user_id` → `error['warning'] = error_account` ("You cannot delete your own account!").

### 5.3 Password policy (admin user)

```php
if (!oc_validate_length($password, (int)$config->get('config_user_password_length'), 40))
    $json['error']['password'] = error_password;

$required = [];
if ($config->get('config_user_password_uppercase') && !preg_match('/[A-Z]/', $password))          $required[] = error_password_uppercase;  // 'uppercase'
if ($config->get('config_user_password_lowercase') && !preg_match('/[a-z]/', $password))          $required[] = error_password_lowercase;  // 'lowercase'
if ($config->get('config_user_password_number')    && !preg_match('/[0-9]/', $password))          $required[] = error_password_number;     // 'number'
if ($config->get('config_user_password_symbol')    && !preg_match('/[^a-zA-Z0-9]/', $password))   $required[] = error_password_symbol;     // 'symbol'

if ($required)
    $json['error']['password'] = sprintf(error_password, implode(', ', $required), (int)$config->get('config_user_password_length'));
```

**Regex chính xác:**

| Yêu cầu | Regex |
|---|---|
| Uppercase | `/[A-Z]/` |
| Lowercase | `/[a-z]/` |
| Number | `/[0-9]/` |
| Symbol | `/[^a-zA-Z0-9]/` |
| Length | `oc_strlen(trim(pw)) >= config_user_password_length && <= 40` |

Message template: `'Password must contain a %s and be between %d and 20 characters!'` → ví dụ: "Password must contain a uppercase, number and be between 5 and 20 characters!" (message cứng "20" nhưng code enforce **40** — mismatch).

**Password policy cho customer** (`config_password_*`) là bộ key riêng, cùng pattern regex, dùng ở `catalog/controller/account/register.php`.

### 5.4 Login flow (`system/library/cart/user.php`)

```php
login($username, $password):
    $q = SELECT * FROM user WHERE username = ? AND status = '1';
    if (!$q->num_rows) return false;
    if (password_verify($password, $q->row['password']))
        $rehash = password_needs_rehash($q->row['password'], PASSWORD_DEFAULT);
    elseif (isset($q->row['salt']) && $q->row['password'] == sha1(salt . sha1(salt . sha1($password))))
        $rehash = true;                                  // legacy OpenCart 1.x/2.x
    elseif ($q->row['password'] == md5($password))
        $rehash = true;                                  // legacy OpenCart 1.x
    else return false;

    if ($rehash) UPDATE user SET password = password_hash($password, PASSWORD_DEFAULT);

    session->data['user_id'] = user_id;
    // nạp username/firstname/lastname/email/user_group_id
    // nạp permission JSON từ user_group
```

**Constructor (mỗi request):** nếu `session->data['user_id']` tồn tại → `SELECT * FROM user WHERE user_id = ? AND status = '1'`; nếu không có row → `logout()`. Nếu có → `UPDATE user SET ip = oc_get_ip()` và nạp permission.

`logout()`: `unset(session->data['user_id'])`, reset toàn bộ property về 0/''.

### 5.5 Group permission JSON structure

```json
{
  "access": ["catalog/product", "setting/setting", "extension/opencart/payment/cod", ...],
  "modify": ["catalog/product", "setting/setting", ...]
}
```

- Lưu ở `user_group.permission` (TEXT), `json_encode` khi ghi, `json_decode(..., true)` khi đọc.
- Group mới tạo mặc định `permission = ''` → **không có quyền gì**.
- `addPermission($group_id, $type, $route)` → append vào `$data[$type][]` (không dedupe).
- `removePermission($group_id, $type, $route)` → `array_diff($data[$type], [$route])`.
- Seed `Administrator` (id 1) chứa **~250 route** trong cả `access` và `modify`, bao gồm:
  - core admin routes: `catalog/*`, `cms/*`, `common/developer`, `common/filemanager`, `common/security`, `cron/*`, `customer/*`, `design/*`, `error/exception`, `event/*`, `extension/*` (theo type), `localisation/*`, `mail/*`, `marketing/*`, `marketplace/*`, `report/online`, `report/report`, `sale/*`, `setting/setting`, `setting/store`, `startup/*`, `task/*`, `tool/*`, `user/*`
  - extension routes: `extension/opencart/api/coupon`, `extension/opencart/captcha/basic`, `extension/opencart/currency/{ecb,fixer}`, `extension/opencart/dashboard/*`, `extension/opencart/fraud/{ddos,ip}`, `extension/opencart/module/*`, `extension/opencart/payment/*`, `extension/opencart/report/*`, `extension/opencart/shipping/*`, `extension/opencart/task/product_viewed`, `extension/opencart/theme/basic`, `extension/opencart/total/*`

**Nguồn danh sách route cho form** (`user/user_permission.form`):

```php
// Core
$files = oc_directory_read(DIR_APPLICATION . 'controller/', true, '/\.php$/');
foreach ($files as $file) {
    $controller = substr($file, strlen(DIR_APPLICATION . 'controller/'));
    $permission = substr($controller, 0, strrpos($controller, '.'));   // bỏ ".php"
    if (!in_array($permission, $ignore)) $permissions[] = $permission;
}

// Extension
$files = oc_directory_read(DIR_EXTENSION, true, '/admin\/controller\/.+\.php$/');
foreach ($files as $file) {
    $controller = substr($file, strlen(DIR_EXTENSION));
    $extensions[] = 'extension/' . str_replace('admin/controller/', '', substr($controller, 0, strrpos($controller, '.')));
}
```

**Ignore list của FORM** (không hiện checkbox):

```
common/dashboard, common/startup, common/login, common/logout, common/forgotten,
common/authorize, common/footer, common/header, common/column_left, common/language,
common/pagination, error/not_found, error/permission,
event/currency, event/debug, event/language, event/statistics,
startup/application, startup/authorize, startup/error, startup/event,
startup/extension, startup/language, startup/login, startup/notification,
startup/permission, startup/sass, startup/session, startup/setting, startup/startup
```

**Ignore list của ENFORCEMENT** (`startup/permission.php`):

```
common/dashboard, common/login, common/logout, common/forgotten,
common/authorize, common/language, error/not_found, error/permission
```

> Hai list **khác nhau**. `common/column_left`, `common/header`, `common/footer` có trong ignore của form nhưng **không** trong ignore của enforcement — tuy nhiên chúng được load qua `$this->load->controller(...)` (không qua `route` GET) nên không bị check. An toàn trong thực tế, nhưng là **fragile design**.

**Group CRUD:**

| Field | Validation | Error |
|---|---|---|
| `name` | 3..64 | `error['name']` |
| `permission` | không | — |
| `sort_order` | không (có trong `$required` nhưng **không** dùng — `user_group` table không có cột này) | — |

**Delete guard:** `getTotalUsersByGroupId($id) > 0` → `sprintf(error_user, $n)`.

### 5.6 Route-level permission check

**Enforcement** (`admin/controller/startup/permission.php`, pre-action **cuối cùng**):

```php
if (isset($request->get['route'])) {
    $pos = strrpos($route, '.');
    $route = ($pos === false) ? $route : substr($route, 0, $pos);   // "product/product.add" → "product/product"

    if (!in_array($route, $ignore) && !$this->user->hasPermission('access', $route))
        return new Action('error/permission');
}
```

Chi tiết then chốt:
- Chỉ check **route cấp cao nhất** từ `$_GET['route']`. Sub-request qua `$this->load->controller('x/y')` **không** bị check.
- Cắt tại `.` **cuối cùng** → `localisation/language.save` → `localisation/language`.
- `hasPermission('access', $route)` = `in_array($route, $permission['access'])` — **so khớp chuỗi chính xác**, không wildcard, không prefix.
- Nếu `$_GET['route']` không tồn tại (vd request đầu tiên) → **không check gì** (nhưng `action_default` = `common/dashboard` nằm trong ignore).

**`modify` check** nằm rải trong từng controller (`if (!$this->user->hasPermission('modify', '<route>'))`), **không** tập trung. Mỗi `.save`/`.delete`/`.enable`/`.disable` tự check.

### 5.7 API users

```sql
oc_api (api_id AI, username varchar(64), key text, status tinyint(1) DEFAULT 0,
        date_added, date_modified, PK)
oc_api_ip (api_ip_id AI, api_id, ip varchar(40), PK)
oc_api_history (api_history_id AI, api_id, call varchar(32), ip varchar(40), date_added, PK)
```

| Field | Validation | Error |
|---|---|---|
| `username` | 3..64 | `error['username']` (message nói 3..20 — mismatch) |
| `key` | 64..256 | `error['key']` |
| `api_ip[]` | **bắt buộc ≥ 1** (`!isset($post['api_ip'])`) | `error['warning'] = error_ip` |
| `status` | không | — |

`addApi` → INSERT api, rồi `foreach api_ip as $ip if ($ip) addIp($api_id, $ip)` (bỏ qua IP rỗng).
`editApi` → UPDATE, `deleteIps($api_id)`, re-insert.
`deleteApi` → DELETE api + `deleteIps($api_id)`.

**`api_history`:** ghi lại mỗi lần API được gọi: `(api_id, call, ip, date_added)`. `call` là varchar(32) — tên endpoint (vd `coupon`). Đọc qua `getHistories($api_id, $start, $limit)` ORDER BY `date_added DESC`.

**Xác thực API** (catalog, `catalog/controller/startup/api.php`): kiểm tra `api.username` + `api.key` + `api_ip.ip` ∈ IP request + `api.status = 1`.

---

## 6. DESIGN / LAYOUT

### 6.1 Layout

```sql
oc_layout        (layout_id AI, name varchar(64), PK)
oc_layout_route  (layout_route_id AI, layout_id, store_id int DEFAULT 0, route varchar(64), PK)
oc_layout_module (layout_module_id AI, layout_id int DEFAULT 0, code varchar(64),
                  position varchar(14), sort_order int(3) DEFAULT 0, PK)
```

| Field | Validation | Error |
|---|---|---|
| `name` | 3..64 | `error['name']` |
| `layout_route[]` | không validate | — |
| `layout_module[]` | không validate (`error_module` tồn tại nhưng **không dùng**) | — |

`addLayout` → INSERT layout, `foreach layout_route addRoute`, `foreach layout_module addModule`.
`editLayout` → UPDATE, `deleteRoutes`, re-insert, `deleteModules`, re-insert (destructive replace cả 2).

**`layout_route` semantics:**
- `route` là **prefix pattern** dùng trong `LIKE` (không phải exact match) — xem §6.2.
- `store_id = 0` → áp dụng cho mọi store (nhưng query chỉ match store_id hiện tại → store 0 route **không** áp dụng cho store N! Xem cảnh báo bên dưới).
- Một layout có thể gán cho nhiều store + nhiều route.

**`layout_module` semantics:**
- `code` = `<module_code>` hoặc `<module_code>.<module_id>` (vd `banner`, `banner.42`). `deleteModulesByCode` xoá cả `code = X` **và** `code LIKE 'X.%'`.
- `position` varchar(14) — các giá trị dùng trong theme: `top`, `column_left`, `column_right`, `content_top`, `content_bottom`, `bottom`, `header`, `footer`, `menu`, ...
- `sort_order` int — thứ tự trong cùng position.
- `getModules($layout_id)` → `ORDER BY position ASC, sort_order ASC`.

**Delete guards:** `config_layout_id == id` → `error_default`; `getTotalLayoutsByLayoutId` trên product / category / manufacturer / information / article / topic → `error_product` / `error_category` / `error_manufacturer` / `error_information` / `error_article` / `error_topic`.

`deleteLayout` cascade: DELETE layout, `deleteRoutes`, `deleteModules`, rồi `catalog_category->deleteLayoutsByLayoutId`, `catalog_product->...`, `catalog_information->...`, `cms_article->...`, `cms_topic->...`.

### 6.2 Layout resolution (runtime)

`catalog/model/design/layout.php`:

```php
public function getLayout(string $route): int {
    $query = $this->db->query("SELECT * FROM layout_route
        WHERE '" . $this->db->escape($route) . "' LIKE `route`
          AND `store_id` = '" . (int)$this->config->get('config_store_id') . "'
        ORDER BY `route` DESC LIMIT 1");
    return $query->num_rows ? (int)$query->row['layout_id'] : 0;
}
```

**Thuật toán:**

1. Điều kiện `'<route>' LIKE layout_route.route` — tức `layout_route.route` là **pattern** với `%` và `_` của SQL LIKE.
   - `route = 'product/product'` → match pattern `product/product`, `product/%`, `%`, `product%`, ...
   - `_` trong pattern khớp **bất kỳ 1 ký tự** → `product_category` sẽ match `product/category`! Đây là **lỗi tiềm ẩn**.
2. `ORDER BY route DESC` → pattern **dài nhất / "lớn nhất" theo alphabet** thắng. Vì `%` (0x25) < chữ cái, pattern cụ thể hơn thường thắng. Không đảm bảo tuyệt đối.
3. `LIMIT 1`.
4. Không match → trả `0`.
5. Caller (`0`) → dùng `config_layout_id` làm fallback.

> ⚠️ **Bug thiết kế:** `store_id = config_store_id` **chính xác**. Route được copy sang store N khi `addStore` (xem §2.3) — nếu không copy, store N không có layout. Và `store_id = 0` **không** là wildcard.
> ⚠️ `getLayout()` **không** được gọi ở bất kỳ controller nào trong alpha này (chỉ có trong model). Layout resolution thực tế chưa được nối vào render pipeline. Rebuild phải tự quyết định điểm gọi (khuyến nghị: trong `startup/application` hoặc `common/header`).

`getModules($layout_id, $position)` → `WHERE layout_id = ? AND position = ? ORDER BY sort_order`.

### 6.3 Banner

```sql
oc_banner (banner_id AI, name varchar(64), status tinyint(1) DEFAULT 0, PK)
oc_banner_image (banner_image_id AI, banner_id, language_id, title varchar(64),
                 link varchar(255), image varchar(255), sort_order int(3) DEFAULT 0, PK)
```

| Field | Validation | Error |
|---|---|---|
| `name` | 3..64 | `error['name']` |
| `banner_image[lang][i].title` | 2..64 | `error['image_<lang>_<i>_title']` |
| `banner_image[lang][i].link` | nếu non-empty → `oc_validate_url` (`FILTER_VALIDATE_URL`) | `error['image_<lang>_<i>_link']` |
| `banner_image[lang][i].image` | không | — |
| `status` | không | — |

`addBanner` → INSERT banner, `foreach ($data['banner_image'] as $lang => $images) foreach ($images as $img) addImage($banner_id, $lang, $img)`.
`editBanner` → UPDATE, `deleteImages($banner_id)`, re-insert.
`deleteBanner` → DELETE banner + images.

**Không có delete guard** — banner có thể xoá tự do (module `banner` tham chiếu qua `layout_module.code = 'banner.<id>'` sẽ trỏ vào banner không tồn tại).

**`addLanguage` copy:** banner images của `config_language_id` được **copy** sang ngôn ngữ mới (§3.1) → banner có ảnh riêng cho từng ngôn ngữ.

### 6.4 SEO URL

```sql
oc_seo_url (
  seo_url_id int(11) AI,
  store_id int(11) DEFAULT 0,
  language_id int(11),
  key varchar(64),          -- 'product', 'category', 'information', 'language', 'manufacturer', ...
  value varchar(255),       -- entity id dạng chuỗi, hoặc language code
  keyword varchar(768),     -- có thể chứa '/' cho path nhiều cấp
  sort_order int(3) DEFAULT 0,
  PK(seo_url_id),
  KEY store(store_id), KEY language(language_id), KEY keyword(keyword), KEY query(key, value)
);
```

| Field | Validation | Error |
|---|---|---|
| `key` | 1..64 | `error['key']` |
| `value` | 1..255 | `error['value']` |
| `key`+`value`+`store_id`+`language_id` unique | `getSeoUrlByKeyValue` | `error['value'] = error_value_exists` |
| `keyword` (tách theo `/`) | mỗi segment 1..64 → `error_keyword` | |
| `keyword` charset | `oc_validate_path` = `!preg_match('/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u', $kw)` | `error['keyword'] = error_keyword_character` ("Keyword can only use characters a-z, 0-9, - and _!") |
| `keyword` unique trong store | `getSeoUrlByKeyword($kw, $store_id)`; nếu tồn tại **và** (key hoặc value khác) → lỗi | `error['keyword'] = error_keyword_exists` |

**`getSeoUrlByKeyword` — logic quan trọng:**

```sql
SELECT * FROM seo_url
WHERE (`keyword` = '<kw>' OR LCASE(`keyword`) LIKE '%/<kw>')
  AND `store_id` = <store>
  [AND `language_id` = <lang>]
```

→ Keyword **được phép trùng** nếu nó nằm ở **đoạn cuối** của một path khác (vd `men/shirts` vs `women/shirts`). Chỉ conflict khi cùng segment cuối **và** cùng store.

`getSeoUrlByKeyValue` dùng `value LIKE '<value>'` (không phải `=`), cho phép khớp prefix.

**`sort_order = -2`** = sentinel cho keyword `language` tự sinh (xem §3.1). `sort_order = 0` = mặc định.

**`getSeoUrlsByKeyValue($key, $value)`** trả `[store_id][language_id] => keyword` — dùng để build form SEO cho product/category.

**Delete:** không guard. `deleteSeoUrlsByLanguageId`, `deleteSeoUrlsByStoreId`, `deleteSeoUrlsByKeyValue($key, $value, $store_id = null, $language_id = 0)`.

### 6.5 SEO Regex

```sql
oc_seo_regex (seo_regex_id AI, key varchar(64), match varchar(255), replace varchar(255),
              keyword varchar(255), value varchar(255), sort_order int(3) DEFAULT 0,
              PK, KEY sort_order(sort_order))
```

| Field | Validation |
|---|---|
| tất cả | **KHÔNG có validation nào** (chỉ check permission) |

`save()` chỉ `if (!$json)` rồi add/edit. Không kiểm tra `key`/`match`/`replace` non-empty, không kiểm tra regex hợp lệ. Đây là **rủi ro** (nhập regex sai → lỗi runtime khi resolve SEO).

**Semantics (suy ra từ tên cột + `sort_order` index):** một rule biến đổi URL:
- `match` = regex/pattern áp lên request path
- `replace` = replacement
- `keyword` / `value` = cặp SEO đích
- Áp dụng theo `sort_order ASC`

> ⚠️ **Không có code tiêu thụ `seo_regex`** trong alpha (không có model catalog nào đọc bảng này). Rebuild: coi đây là **tính năng chưa hoàn thiện**, cần đặc tả lại. Đề xuất: pipeline rewrite `request_uri` → `preg_replace(match, replace)` theo `sort_order`, rồi map sang `key`/`value`.

**List:** sort theo `sort_order` (index), mặc định `ORDER BY sort_order ASC`.

### 6.6 Translation (language override)

```sql
oc_translation (
  translation_id int(11) AI,
  store_id int(11) DEFAULT 0,
  language_id int(11),
  route varchar(64),
  status tinyint(1) DEFAULT 0,
  date_added datetime,
  PK(translation_id, store_id, language_id),
  KEY store(store_id), KEY language(language_id), KEY route(route)
);
CREATE TABLE oc_translation_description (
  translation_description_id int(11) AI,
  translation_id int(11),
  key varchar(64),
  value text,
  PK, KEY translation(translation_id)
);
```

| Field | Validation | Error |
|---|---|---|
| `store_id` | nếu `> 0` → `getStore()` phải tồn tại | `error['store']` |
| `language_id` | `getLanguage()` phải tồn tại | `error['language']` |
| `route` | 2..64 | `error['route']` |
| `translation_description[i].key` | 2..64 | `error['key_<i>']` |
| `translation_description[i].value` | không | — |
| `status` | không | — |

**Semantics:** override text của language file tại `route` (vd `product/product`) cho `(store_id, language_id)`. Mỗi translation có nhiều cặp `key` → `value`.

`addTranslation` → INSERT translation + `foreach description addDescription`.
`editTranslation` → UPDATE + `deleteDescriptions($id)` + re-insert.

**PK bất thường:** `PRIMARY KEY (translation_id, store_id, language_id)` — `translation_id` đã là AI nên phần còn lại của PK là **dư thừa**. Nghĩa là **không có ràng buộc unique** trên `(store_id, language_id, route)` → có thể tạo 2 translation trùng route cho cùng store+language. Rebuild nên thêm unique index.

**Delete cascade:** `deleteTranslationsByStoreId`, `deleteTranslationsByLanguageId`.

**Runtime:** `catalog/controller/event/translation.php` (event `language/*/after`) nạp override.

### 6.7 Template (Twig override)

```sql
oc_template (template_id AI, store_id int DEFAULT 0, route varchar(64),
             code mediumtext, status tinyint(1) DEFAULT 0, date_added datetime, PK)
```

| Field | Validation | Error |
|---|---|---|
| `route` | file `DIR_CATALOG . 'view/template/' . route . '.html'` phải tồn tại **và** `realpath()` phải nằm trong `DIR_CATALOG . 'view/template'` (chống path traversal) | `error['error'] = error_file` |
| `route` bắt đầu `extension/` | file `DIR_EXTENSION . part[1] . '/catalog/view/template/' . rest . '.html'` phải tồn tại + realpath check | `error['error'] = error_file` |
| `code` | không | — |
| `status` | không | — |

> ⚠️ **Bất thường:** template file mở rộng là `.html` dù `template_extension` config = `.twig`. Đây là **bug alpha** (view Twig thật dùng `.twig`). Rebuild phải thống nhất: hoặc đổi sang `.twig`, hoặc giữ `.html` và bỏ Twig.

`addTemplate` → INSERT. `editTemplate` → UPDATE (**ghi cả `date_added = NOW()`** — bug, phải là `date_modified`).
`deleteTemplate`, `deleteTemplatesByStoreId`.

**Không có delete guard**, **không** unique trên `(store_id, route)` → nhiều override cho cùng route; cái nào thắng do `getTemplates()` ORDER BY (không xác định rõ).

**Runtime:** `catalog/controller/event/theme.php` (event `view/*/before`) nạp `code` thay cho file.

### 6.8 Menu (admin navigation)

```sql
oc_menu (menu_id AI, code varchar(64), type varchar(8), route varchar(64),
         parent varchar(64), sort_order int(3), PK)
oc_menu_description (menu_id, language_id, name varchar(64), PK(menu_id, language_id))
```

- `type` ∈ `{dropdown, link}` (mặc định `dropdown` từ query `?type=`)
- `parent` = **`code` của menu cha** (không phải `menu_id`) → cây dựa trên code.
- `route` **bắt buộc** khi `type == 'link'` → `error['route']`.

| Field | Validation | Error |
|---|---|---|
| `menu_description[lang].name` | 1..255 | `error['name_<lang>']` |
| `code` | non-empty | `error['code']` |
| `code` không thuộc danh sách bảo vệ | `['catalog','cms','extension','design','sale','customer','marketing','system','report']` | `error['code'] = error_exists` |
| `code` unique | `getMenuByCode` | `error['code'] = error_exists` |
| `route` | nếu `type == 'link'` | `error['route']` |
| `parent` không phải con cháu của chính nó | duyệt cây con của `menu_info['code']`; nếu `post['parent']` ∈ tập con cháu → lỗi | `error['parent']` = "You can not set parent to a child!" |

**Cycle detection (đầy đủ):**

```php
$menu = [];
foreach (getMenus() as $r) $menu[$r['parent']]['children'][] = $r['code'];

$children = $menu[$menu_info['code']] ?? [];
$protect = [];
while ($children) {
    $next = array_shift($children);
    if (isset($menu[$next])) {
        $protect[] = $next;
        foreach ($menu[$next]['children'] as $v) $children[] = $v;
    }
}
if (in_array($post['parent'], $protect)) error_parent;
```

→ BFS từ node hiện tại xuống; nếu parent mới nằm trong tập con cháu → chặn.

**`editMenu` side effect:** nếu `code` đổi, cập nhật `parent` của tất cả con:
```php
if ($data['code'] != $menu_info['code'])
    UPDATE menu SET parent = $data['code'] WHERE parent = $menu_info['code'];
```

**`deleteMenu` side effect:** con được **re-parent** lên `menu_info['parent']` (không bị xoá cascade):
```php
UPDATE menu SET parent = $menu_info['parent'] WHERE parent = $menu_info['code'];
```

---

## 7. REPORTS

### 7.1 Kiến trúc

- **Hub:** `admin/controller/report/report.php` — liệt kê report từ `model_setting_extension->getExtensionsByType('report')`, filter `report_<code>_status = 1` **và** `hasPermission('access', 'extension/<vendor>/report/<code>')`, sort theo `report_<code>_sort_order`, link tới `extension/<vendor>/report/<code>.report`.
- **Report thật:** `extension/opencart/admin/controller/report/*.php` + `extension/opencart/admin/model/report/*.php`.
- **Core-only:** `report/online` (không phải extension).

**13 report controllers / 10 model:**

| Controller | Model | Config status key |
|---|---|---|
| `report/customer` | `report/customer` | `report_customer_status` |
| `report/customer_activity` | `report/activity` | `report_customer_activity_status` |
| `report/customer_order` | `report/customer` | `report_customer_order_status` |
| `report/customer_search` | `report/customer` | `report_customer_search_status` |
| `report/customer_transaction` | `report/customer_transaction` | `report_customer_transaction_status` |
| `report/marketing` | `report/marketing` | `report_marketing_status` |
| `report/product_purchased` | `report/product_purchased` | `report_product_purchased_status` |
| `report/product_viewed` | `report/product_viewed` | `report_product_viewed_status` |
| `report/sale_coupon` | `report/coupon` | `report_sale_coupon_status` |
| `report/sale_order` | `report/sale` | `report_sale_order_status` |
| `report/sale_return` | `report/returns` | `report_sale_return_status` |
| `report/sale_shipping` | `report/sale` | `report_sale_shipping_status` |
| `report/sale_tax` | `report/sale` | `report_sale_tax_status` |
| `report/subscription` | `report/subscription` | `report_subscription_status` |

> ⚠️ **Bug:** `report/sale_order`, `sale_tax`, `sale_shipping` dùng `config_pagination` (storefront) thay vì `config_pagination_admin`. Phải sửa.

### 7.2 Filter chuẩn (mọi report)

| Filter | Mặc định | Ghi chú |
|---|---|---|
| `filter_date_start` | report-dependent (xem bảng) | `YYYY-MM-DD`, so sánh `DATE(col) >= DATE(?)` |
| `filter_date_end` | report-dependent | `DATE(col) <= DATE(?)` |
| `filter_group` | `week` | enum `day`\|`week`\|`month`\|`year` |
| `filter_order_status_id` | `0` | `0` = mọi status `> 0` |
| `filter_customer` | `''` | `CONCAT(firstname,' ',lastname) LIKE '<v>'` — **không** thêm `%` → phải nhập đủ tên |
| `filter_ip` | `''` | `ip LIKE '<v>'` |
| `filter_keyword` | `''` | `keyword LIKE '<v>%'` (prefix) |
| `page` | `1` | offset = `(page-1) * config_pagination` |

**Date defaults theo report:**

| Report | `filter_date_start` default | `filter_date_end` default |
|---|---|---|
| `sale_order` | `date('Y-m-d', strtotime(Y.'-'.m.'-01'))` (đầu tháng) | `date('Y-m-d')` (hôm nay) |
| `sale_tax`, `sale_shipping`, `sale_coupon`, `sale_return` | `''` (không giới hạn) | `''` |
| `customer`, `customer_order`, `customer_activity`, `customer_search`, `customer_transaction` | `''` | `''` |
| `product_purchased`, `product_viewed` | `''` | `''` |
| `marketing` | `''` | `''` |
| `subscription` | `''` | `''` |
| `report/online` | — (không có date filter) | — |

### 7.3 SQL aggregation — `report/sale` model

**`getTotalSales($data)`** — doanh thu:
```sql
SELECT SUM(total) AS total FROM `order`
WHERE order_status_id > '0'
  [AND DATE(date_added) = DATE('<filter_date_added>')]
```

**`getOrders($data)`** — bảng doanh thu theo kỳ:
```sql
SELECT MIN(o.date_added) AS date_start,
       MAX(o.date_added) AS date_end,
       COUNT(*) AS orders,
       SUM((SELECT SUM(op.quantity) FROM order_product op
            WHERE op.order_id = o.order_id GROUP BY op.order_id)) AS products,
       SUM((SELECT SUM(ot.value) FROM order_total ot
            WHERE ot.order_id = o.order_id AND ot.code = 'tax' GROUP BY ot.order_id)) AS tax,
       SUM(o.total) AS total
FROM `order` o
WHERE o.order_status_id = <status>          -- hoặc > '0' nếu filter = 0
  [AND DATE(o.date_added) >= DATE(start)]
  [AND DATE(o.date_added) <= DATE(end)]
GROUP BY <group>
ORDER BY o.date_added DESC
LIMIT start, limit
```

`GROUP BY` theo `filter_group`:

| group | GROUP BY |
|---|---|
| `day` | `YEAR(o.date_added), MONTH(o.date_added), DAY(o.date_added)` |
| `week` (default) | `YEAR(o.date_added), WEEK(o.date_added)` |
| `month` | `YEAR(o.date_added), MONTH(o.date_added)` |
| `year` | `YEAR(o.date_added)` |

**Output columns:** `date_start`, `date_end`, `orders`, `products`, `tax`, `total`.

**`getTotalOrders($data)`** — đếm số kỳ (cho pagination):
```sql
SELECT COUNT(DISTINCT YEAR(date_added), MONTH(date_added), DAY(date_added)) AS total
FROM `order` WHERE ...
```
(tương ứng `day`/`week`/`month`/`year`).

**`getTaxes($data)`** — thuế theo tên:
```sql
SELECT MIN(o.date_added) date_start, MAX(o.date_added) date_end,
       ot.title, SUM(ot.value) total, COUNT(o.order_id) orders
FROM `order` o LEFT JOIN order_total ot ON (ot.order_id = o.order_id)
WHERE ot.code = 'tax'
  [AND o.order_status_id = <status>] [AND o.order_status_id > '0']
  [date range]
GROUP BY <group>, ot.title
LIMIT ...
```
`GROUP BY` thêm `ot.title` vào mỗi nhánh. Output: `date_start`, `date_end`, `title`, `total`, `orders`.

**`getShipping($data)`** — y hệt `getTaxes` nhưng `ot.code = 'shipping'`.

**`getTotalOrdersByCountry()`** — cho dashboard map:
```sql
SELECT COUNT(*) total, SUM(o.total) amount, c.iso_code_2
FROM `order` o LEFT JOIN country c ON (o.payment_country_id = c.country_id)
WHERE o.order_status_id > '0'
GROUP BY o.payment_country_id
```

**`getTotalOrdersByDay/Week/Month/Year()`** — chart dashboard, dùng `config_complete_status`:
- `ByDay`: 24 bucket (0..23), `GROUP BY HOUR(date_added)` với `DATE(date_added) = DATE(NOW())`
- `ByWeek`: 7 bucket (theo `date('w')`), `date_start = strtotime('-'.date('w').' days')`, `GROUP BY DAYNAME(date_added)`
- `ByMonth`: `date('t')` bucket (1..số ngày trong tháng), `GROUP BY DATE(date_added)`
- `ByYear`: 12 bucket, `GROUP BY MONTH(date_added)` với `YEAR(date_added) = YEAR(NOW())`

Mọi bucket được **pre-fill 0** rồi merge kết quả query → chart luôn đủ trục.

### 7.4 `report/customer` model

**`getCustomers($data)`** — số khách đăng ký theo kỳ:
```sql
SELECT MIN(date_added) date_start, MAX(date_added) date_end, COUNT(*) total
FROM customer
[WHERE date range]
GROUP BY <group>
LIMIT ...
```
**Output:** `date_start`, `date_end`, `total`.

**`getOrders($data)`** — top khách theo chi tiêu (2 tầng subquery):
```sql
SELECT t.customer_id, t.customer, t.email, t.customer_group, t.status,
       COUNT(DISTINCT t.order_id) AS orders,
       SUM(t.products) AS products,
       SUM(t.total) AS total
FROM (
    SELECT c.customer_id, CONCAT(c.firstname,' ',c.lastname) customer, c.email,
           cgd.name customer_group, c.status,
           o.order_id, SUM(op.quantity) products, o.total
    FROM `order` o
    LEFT JOIN order_product op ON (o.order_id = op.order_id)
    LEFT JOIN customer c ON (o.customer_id = c.customer_id)
    LEFT JOIN customer_group_description cgd
           ON (c.customer_group_id = cgd.customer_group_id)
    WHERE o.customer_id > '0'
      AND cgd.language_id = <config_language_id>
      [AND date range] [AND customer LIKE] [AND order_status]
    GROUP BY o.order_id
) AS t
GROUP BY t.customer_id
ORDER BY total DESC
LIMIT ...
```
**Output:** `customer_id`, `customer`, `email`, `customer_group`, `status`, `orders`, `products`, `total`.

> ⚠️ `filter_order_status_id = 0` → `o.order_status_id > '0'`. `filter_customer` dùng `LIKE '<v>'` **không** `%` → exact match.

**`getCustomerActivities($data)`** — log hoạt động:
```sql
SELECT ca.customer_activity_id, ca.customer_id, ca.key, ca.data, ca.ip, ca.date_added
FROM customer_activity ca LEFT JOIN customer c ON (ca.customer_id = c.customer_id)
[WHERE date range, customer LIKE, ip LIKE]
ORDER BY ca.date_added DESC LIMIT ...
```

**`getCustomerSearches($data)`** — log tìm kiếm:
```sql
SELECT cs.customer_id, cs.keyword, cs.category_id, cs.products, cs.ip, cs.date_added,
       CONCAT(c.firstname,' ',c.lastname) AS customer
FROM customer_search cs LEFT JOIN customer c ON (cs.customer_id = c.customer_id)
[WHERE ...] ORDER BY cs.date_added DESC LIMIT ...
```

### 7.5 `report/marketing` model

```sql
SELECT m.marketing_id, m.name AS campaign, m.code, m.clicks AS clicks,
  (SELECT COUNT(DISTINCT order_id) FROM `order` o1
   WHERE o1.marketing_id = m.marketing_id [AND order_status] [AND date range]) AS orders,
  (SELECT SUM(total) FROM `order` o2
   WHERE o2.marketing_id = m.marketing_id [AND order_status] [AND date range]
   GROUP BY o2.marketing_id) AS total
FROM marketing m
ORDER BY m.date_added ASC
LIMIT ...
```

**Output:** `marketing_id`, `campaign`, `code`, `clicks`, `orders`, `total`.
`getTotalMarketing()` = `COUNT(*) FROM marketing` (không áp filter).

> ⚠️ Bảng `marketing` **không có** trong `.ba/db_schema.json` (chỉ 159 bảng được liệt kê; `marketing`, `affiliate`, `affiliate_activity` bị thiếu). Rebuild cần bổ sung schema: `marketing(marketing_id, name, code, clicks, date_added)`.

### 7.6 `report/online` (core)

```sql
SELECT co.ip, co.customer_id, co.url, co.referer, co.date_added
FROM customer_online co LEFT JOIN customer c ON (co.customer_id = c.customer_id)
[WHERE co.ip LIKE '<v>']
[WHERE co.customer_id > '0' AND LCASE(CONCAT(c.firstname,' ',c.lastname)) LIKE '<v>']
ORDER BY co.date_added DESC LIMIT ...
```

**Output columns:** `ip`, `customer_id`, `url`, `referer`, `date_added`, + computed `customer` (tên đầy đủ hoặc `text_guest`), `edit` (link tới `customer/customer.form`).

**`customer_online` table:** `PRIMARY KEY (ip)` — **một row / IP**. Ghi đè (`REPLACE`/`UPDATE`) mỗi request. Không có `store_id`. Dọn dẹp theo `config_customer_online_expire` (phút).

**Filters:** `filter_customer`, `filter_ip`, `page`. **Không** có date filter.

### 7.7 `report/statistics` model

```sql
oc_statistics (statistics_id AI, code varchar(64), value decimal(15,4), PK)
```

API:
- `getStatistics()` → tất cả
- `getValue($code)` → `float`, 0 nếu không có
- `addValue($code, $value)` → `UPDATE ... SET value = value + ?`  (**không insert** — row phải tồn tại)
- `removeValue($code, $value)` → `value = value - ?`
- `editValue($code, $value)` → `value = ?`

> ⚠️ `addValue` là `UPDATE` thuần; nếu `code` chưa tồn tại → **im lặng không làm gì**. Rebuild nên dùng upsert.

### 7.8 Drill-down

Không có drill-down thật trong alpha. Các "drill-down" hiện có:
- `report/online` → link `customer/customer.form&customer_id=N`
- `report/customer_order` → cùng pattern
- `report/sale_order` → không có link tới `sale/order` (chỉ hiển thị aggregate)
- `report/product_purchased` / `product_viewed` → link `catalog/product.form&product_id=N`

Rebuild nên bổ sung: click một dòng aggregate → mở danh sách order/product đã lọc theo đúng khoảng thời gian + status.

---

## 8. MAINTENANCE / TOOLS

### 8.1 Backup

**Model** `admin/model/tool/backup.php`:

```php
getTables():
    SHOW TABLES FROM `DB_DATABASE`
    → filter: name bắt đầu bằng DB_PREFIX
```

**Danh sách bảng bị CHẶN (không cho backup):**

```php
$disallowed = [
    DB_PREFIX . 'task',
    DB_PREFIX . 'user',
    DB_PREFIX . 'user_authorize',
    DB_PREFIX . 'user_group',
    DB_PREFIX . 'user_login',
    DB_PREFIX . 'user_token'
];
```

→ Lý do: backup chứa hash mật khẩu + token → không cho export. **Nhưng** `oc_api` (chứa API key) **không** bị chặn — lỗ hổng.

**Validate khi tạo backup:**
```php
foreach ($backup as $table)
    if (!str_starts_with($table, DB_PREFIX) || in_array($table, $disallowed))
        $json['error'] = sprintf(error_table, $table);   // "Table %s is not in the allowed list!"
if (!$backup) $json['error'] = error_backup;              // "You must select at least one table to export!"
```

**Không có nén.** Filename: `date('Y-m-d H.i.s') . '.sql'` (vd `2024-03-15 14.32.07.sql`). Lưu tại `DIR_STORAGE . 'backup/'`.

**Kiến trúc 2 tầng (async qua task queue):**

1. `tool/backup.backup` → validate → `addTask(['code'=>'backup', 'action'=>'task/system/backup', 'args'=>['filename'=>..., 'backup'=>$tables]])` → trả success ngay.
2. `task/system/backup::index($args)`:
   - validate `filename` (5..128) + `backup` non-empty
   - `$limit = 1000`
   - `sort($backup)`
   - với mỗi table: `$record_total = getTotalRecords($table)`; `$page_total = ceil($record_total / 1000)`
   - với mỗi page `i`: `addTask(['code'=>'backup', 'action'=>'task/system/backup.write', 'args'=>['filename', 'table', 'start'=>i*1000, 'limit'=>1000]])`
   - nếu `page_total == 0`: vẫn add 1 task với `start=0, limit=0` (để tạo `TRUNCATE`)
3. `task/system/backup::write($args)`:
   - validate `filename`, `table` (prefix + not disallowed), `start`, `limit` (dùng `array_key_exists` để chấp nhận `0`)
   - nếu `start == 0` → output `TRUNCATE TABLE \`<table>\`;\n\n`
   - `getRecords($table, $start, $limit)` — `SELECT * FROM <table> ORDER BY <PK cols> LIMIT start, limit`
   - escape mỗi value:
     ```
     "\x00","\x0a","\x0d","\x1a"  →  '\0','\n','\r','\Z'
     "\n","\r","\t"               →  '\n','\r','\t'
     '\\'                         →  '\\\\'
     "'"                          →  "\\'"
     '\\\n','\\\r','\\\t'         →  '\n','\r','\t'
     null                         →  NULL (không quote)
     ```
   - `fopen(DIR_STORAGE.'backup/'.$filename, 'a')` + `fwrite` + `fclose`  ← **append mode**
   - progress = `round(($end / $record_total) * 100, 2)` hoặc `100` nếu bảng rỗng
   - return `['success' => sprintf(text_backup, $table, $progress.'%')]`

**Restore:**

1. `tool/backup.restore&filename=X` → `basename(html_entity_decode(...))`, check `is_file(DIR_STORAGE.'backup/'.$filename)` → `addTask(['code'=>'restore', 'action'=>'task/system/restore', 'args'=>['filename'=>X]])`.
2. `task/system/restore::index($args)`:
   - validate filename (5..128) + file tồn tại
   - `$maintenance = config_maintenance; config->set('config_maintenance', true)` ← **bật maintenance mode trong RAM**
   - `addTask(['code'=>'restore', 'action'=>'task/system/restore.read', 'args'=>['filename', 'position'=>0, 'maintenance'=>$maintenance]])`
3. `task/system/restore::read($args)` — đọc file theo `position`, split statement theo `;` (ngoài string), execute từng câu, tự re-queue với `position` mới; kết thúc → restore `config_maintenance`.

**Upload backup:**
```php
$filename = basename(html_entity_decode($_FILES['upload']['name'], ...));
if (!oc_validate_length($filename, 5, 128)) $json['error'] = error_filename;
if (str_ends_with(strtolower($filename), '.sql')) $json['error'] = error_file_type;   // ⚠️ LOGIC ĐẢO
move_uploaded_file(tmp, DIR_STORAGE.'backup/'.$filename);
```
> ⚠️ **Bug nghiêm trọng:** điều kiện `str_ends_with('.sql')` → báo lỗi `error_file_type` khi file **LÀ** `.sql`. Nghĩa là **không thể upload file backup hợp lệ**. Phải là `!str_ends_with(...)`. Rebuild phải sửa.

**Download:** `header('Content-Type: application/octet-stream')` + `Content-Disposition: attachment` + `readfile()` + `exit()`. Nếu `headers_sent()` → `exit(error_headers_sent)`.

**Delete:** `basename()` → `is_file` → `unlink()`.

**History:** `oc_directory_read(DIR_STORAGE.'backup/', false, '/.+\.sql$/')`; size format qua loop `/1024` với suffix `B,KB,MB,GB,TB,PB,EB,ZB,YB`; `date_added` = `filemtime()`.

**Bảo mật path:** mọi nơi dùng `basename(html_entity_decode($x, ENT_QUOTES, 'UTF-8'))` để chặn `../`.

### 8.2 Upload (tool/upload)

```php
if (empty($_FILES['file']['name']) || !is_file($_FILES['file']['tmp_name']))
    $json['error'] = error_upload;

$filename = basename(html_entity_decode($_FILES['file']['name'], ENT_QUOTES, 'UTF-8'));

if (!oc_validate_length($filename, 5, 128))                      $json['error'] = error_filename;

$ext = strtolower(substr(strrchr($filename, '.'), 1));
if (!in_array($ext, config->get('upload_type_allowed')))          $json['error'] = error_file_type;

if (!in_array($_FILES['file']['type'], config->get('upload_mime_allowed')))
                                                                  $json['error'] = error_file_type;

if ($_FILES['file']['error'] != UPLOAD_ERR_OK)
    $json['error'] = language->get('error_upload_' . $_FILES['file']['error']);
```

**`upload_type_allowed`** (default từ `system/config/default.php`):
```
txt, zip, png, webp, jpe, jpeg, jpg, gif, bmp, svg, svgz, zip, rar, mp3, mp4, mov, pdf
```
(`zip` xuất hiện 2 lần — vô hại)

**`upload_mime_allowed`**:
```
text/plain, image/png, image/webp, image/jpeg, image/gif, image/bmp, image/svg+xml,
application/zip, application/x-zip, application/x-zip-compressed,
application/rar, application/x-rar, application/x-rar-compressed,
audio/mpeg, video/mp4, application/pdf
```

**Lưu file:**
```php
$file = $filename . '.' . oc_token(32);            // vd "report.pdf.a1b2c3..."  ← LẠ
move_uploaded_file(tmp, DIR_UPLOAD . $file);
$json['code'] = model_tool_upload->addUpload($filename, $file);
```
→ Tên file vật lý = `<tên gốc>.<32 ký tự random>` (double extension) để **không đoán được URL**. `upload` table lưu `(code, filename, mask, date_added)`; `code` là token trả về client; download qua `tool/upload.download&code=X`.

> ⚠️ `$_FILES['file']['type']` do **client** gửi → không đáng tin. Rebuild phải dùng `finfo`/`mime_content_type()` server-side.

### 8.3 Image resize

`admin/model/tool/image.php::resize($filename, $width, $height)`:

```php
$filename = html_entity_decode($filename, ENT_QUOTES, 'UTF-8');

// 1. Path traversal guard
if (!is_file(DIR_IMAGE . $filename) ||
    substr(str_replace('\\','/', realpath(DIR_IMAGE . $filename)), 0, strlen(DIR_IMAGE)) != DIR_IMAGE)
    return '';

// 2. Cache path
$ext       = pathinfo($filename, PATHINFO_EXTENSION);
$image_new = 'cache/' . oc_substr($filename, 0, oc_strrpos($filename, '.'))
           . '-' . $width . 'x' . $height . '.' . $ext;

// 3. Chỉ resize nếu chưa có hoặc file gốc mới hơn
if (!is_file(DIR_IMAGE.$image_new) || filemtime(DIR_IMAGE.$filename) > filemtime(DIR_IMAGE.$image_new)) {
    [$w0, $h0, $type] = getimagesize(DIR_IMAGE.$filename);

    if (!in_array($type, [IMAGETYPE_PNG, IMAGETYPE_JPEG, IMAGETYPE_GIF, IMAGETYPE_WEBP]))
        return HTTP_CATALOG . 'image/' . $filename;         // không hỗ trợ → trả ảnh gốc

    // tạo thư mục đệ quy 0777
    if ($w0 != $width || $h0 != $height) {
        $image = new Image(DIR_IMAGE.$filename);
        $image->resize($width, $height);
        $image->save(DIR_IMAGE.$image_new);
    } else {
        copy(DIR_IMAGE.$filename, DIR_IMAGE.$image_new);
    }
}

return 'image/' . $image_new;
```

**Quy ước cache:** `image/cache/<path gốc không ext>-<W>x<H>.<ext>`. Ví dụ `catalog/logo.png` @ 300x300 → `image/cache/catalog/logo-300x300.png`.

**Không có** `tool/image` controller — chỉ model. Placeholder: `resize('no_image.png', W, H)`.

### 8.4 Error log

`tool/log`:
- File: `DIR_LOGS . config->get('error_filename')` (default `error.log`).
- Nếu không tồn tại → `file_put_contents($file, '', FILE_APPEND)` để tạo.
- Liệt kê `oc_directory_read(DIR_LOGS, false, '/.+\.log$/')`.
- Nếu `filesize >= 3145728` (3 MB) → cảnh báo `error_size` = "Warning: Error log file %s is %s!".
- Đọc/clear/download từng file.
- `clear()` → truncate tất cả file `.log` (guard `modify tool/log`).

**`config_error_display`** → hiển thị lỗi ra browser. **`config_error_log`** → ghi vào log. Cả hai default `1` (không phù hợp production).

### 8.5 Cache clear

Không có UI "clear cache" riêng. Các điểm xoá cache:

| Hành động | Cache key bị xoá |
|---|---|
| `addStore` / `editStore` / `deleteStore` | `store` |
| `addLanguage` / `editLanguage` / `deleteLanguage` | `language` |
| `addCurrency` / `editCurrency` / `editValueByCode` / `deleteCurrency` | `currency` |
| `addTaxClass` / `editTaxClass` / `deleteTaxClass` | `tax_class` |
| `addOrderStatus` / `editOrderStatus` / `deleteOrderStatus` | `order_status` |
| `addReturnStatus` / `editReturnStatus` / `deleteReturnStatus` | `return_status` |
| `addStockStatus` / `editStockStatus` / `deleteStockStatus` | `stock_status` |
| `addSubscriptionStatus` / ... | `subscription_status` |
| `addLengthClass` / ... | `length_class` |
| `addWeightClass` / ... | `weight_class` |
| `common/developer.clear` | Xoá toàn bộ file trong `DIR_CATALOG . 'view/html/'` (static HTML cache) |

**`common/developer`** (Developer tools):
- `run` → tạo task cho từng `ssr` được chọn + `store_id` → sinh static HTML.
- `clear` → `oc_directory_read(DIR_CATALOG.'view/html/')` + `oc_directory_delete($file)` cho từng file.
- Permission: `modify common/developer`.

**`design/sass`** — CRUD cho Sass compilation configs (route, status). `save`/`enable`/`disable`/`delete`/`template`. Sinh CSS từ SCSS.

---

## 9. TASKS & CRON

### 9.1 Task queue

```sql
CREATE TABLE `oc_task` (
  `task_id` int(11) AI,
  `code` varchar(128),
  `action` varchar(255),
  `args` text,
  `response` text,
  `status` enum('pending','processing','paused','complete','failed'),
  `date_added` datetime,
  `date_modified` datetime,
  PRIMARY KEY (`task_id`)
);
CREATE TABLE `oc_task_log` (
  `task_log_id` int(11) AI, `code` varchar(128), `comment` text,
  `status` tinyint(1) DEFAULT 0, `date_added` datetime, PK
);
```

**`addTask($data)` — đặc biệt:**
```php
$this->deleteTaskByCode($data['code']);        // ← XOÁ TASK CÙNG CODE TRƯỚC KHI THÊM
INSERT INTO task SET code, action, args = json_encode($data['args']) (hoặc ''),
                     status = 'pending', date_added = NOW(), date_modified = NOW();
```
→ **Chỉ 1 task tồn tại cho mỗi `code`**. Đây là cơ chế dedupe: nếu đã có task `currency` pending thì task mới **thay thế**. Hệ quả: task queue **không** hỗ trợ nhiều task song song cùng code (ngoại lệ: backup dùng cùng code `backup` cho **nhiều** task write → mỗi `addTask` xoá task trước! Đây là **bug**: backup nhiều bảng sẽ chỉ còn 1 task write).

> ⚠️ Rebuild **phải** sửa: dedupe chỉ nên áp dụng cho task "singleton" (currency, notification), không cho task "fan-out" (backup.write). Đề xuất thêm cột `unique_key` hoặc dùng `code` + `args` hash.

**`editStatus($task_id, $status, $response = '')`:**
```php
$allowed = ['pending','processing','paused','complete','failed'];
if (!in_array($status, $allowed)) $status = 'failed';    // fallback an toàn
UPDATE task SET response = ?, status = ?, date_modified = NOW() WHERE task_id = ?
```

**`getTasks($data)`:** filter `filter_code` (`LCASE(code) LIKE '<lower>'`), `filter_status` (`status = '<v>'`), `ORDER BY task_id ASC`, `LIMIT`. Mỗi row được thêm `args` đã `json_decode`.

**`clear()`:** `TRUNCATE TABLE task`.

**`addLog($code, $comment, $status)`:** INSERT `task_log` với `status` là `(bool)`.
**`getLogs($start, $limit)`:** `ORDER BY date_added DESC LIMIT`.

### 9.2 Execution cycle (CLI)

**Trigger:** `startup/task` (admin pre-action #10) đăng ký shutdown function:

```php
public function index(): void {
    if (php_sapi_name() !== 'cli') {
        register_shutdown_function([$this, 'start']);
    }
}

public function start() {
    $task_total = getTotalTasks(['filter_status' => 'processing']);
    if ($task_total) return;                       // đã có runner → không spawn

    if (WIN) popen('start /B php ' . DIR_APPLICATION . 'index.php start', 'r');
    else     shell_exec('php ' . DIR_APPLICATION . 'index.php start > /dev/null 2>&1 &');
}
```

→ Mỗi request admin **có thể** spawn một process CLI nếu queue rảnh. Cơ chế "best effort", không đảm bảo.

**CLI dispatch** (`startup/cli`):
```php
if (php_sapi_name() == 'cli') {
    $argv = $request->server['argv'];
    array_shift($argv);            // script path
    $command = array_shift($argv); // 'start' | 'usage'
    switch ($command) {
        case 'start': return new Action('marketplace/task.cli', $argv);
        case 'usage': return new Action('startup/task.usage', $argv);
    }
}
```

**Runner** (`marketplace/task.cli`):

```php
$task_total = getTotalTasks(['filter_status' => 'processing']);
if ($task_total) return;                                    // mutex thô

$filter_data = ['filter_status' => 'pending', 'start' => 0, 'limit' => 1];
$results = getTasks($filter_data);

while ($results) {
    $task = array_shift($results);

    editStatus($task['task_id'], 'processing');             // claim

    try {
        $output = $this->load->controller($task['action'], $task['args']);
    } catch (\Exception $e) {
        $output = $e;
    }

    if ($output instanceof \Exception)
        $output = ['error' => $e->getMessage() . ' in ' . $e->getFile() . ' on line ' . $e->getLine()];

    if (isset($output['error'])) {
        editStatus($task['task_id'], 'failed', $output['error']);
        addLog($task['code'], $output['error'], false);
    }

    if (isset($output['success'])) {
        editStatus($task['task_id'], 'complete', $output['success']);
        deleteTask($task['task_id']);                       // ← task THÀNH CÔNG bị XOÁ
        addLog($task['code'], $output['success'], true);
    }

    $next = getTasks($filter_data);                          // lấy task pending kế tiếp
    if ($next) array_push($results, $next[0]);

    usleep(2000);                                            // 2 ms
}
```

**Đặc điểm then chốt:**

| Khía cạnh | Hành vi |
|---|---|
| Concurrency | Mutex dựa trên "có task `processing` không". **Race condition** giữa check và claim. |
| Task thành công | **Bị xoá** khỏi `task` (chỉ còn trong `task_log`). |
| Task thất bại | Ở lại với `status = 'failed'`, `response` = message. **Không retry tự động.** |
| Retry | **Không có.** Phải `marketplace/task.status&status=pending` để reset thủ công. |
| `paused` | Không có cơ chế pause; status chỉ để lọc UI. |
| Timeout | Không. Task treo → queue treo vĩnh viễn. |
| Order | `ORDER BY task_id ASC` (FIFO). |
| Error isolation | `try/catch(\Exception)` — **không** catch `\Error`/`\Throwable`. PHP fatal error → task kẹt ở `processing`. |
| Progress | `response` chứa text tiến độ (vd `"Table oc_product 45.2%"`). |

**Task types (action → controller):**

| Code | Action | Mục đích |
|---|---|---|
| `currency` | `task/admin/currency` | Sinh `admin/view/data/localisation/currency.json` |
| `currency` | `task/admin/currency.refresh` | Gọi currency engine extension → update `currency.value` |
| `backup` | `task/system/backup` | Fan-out thành nhiều `backup.write` |
| `backup` | `task/system/backup.write` | Ghi 1 page (1000 rows) của 1 bảng |
| `restore` | `task/system/restore` | Bật maintenance + fan-out `restore.read` |
| `restore` | `task/system/restore.read` | Đọc + execute SQL theo position |
| `notification` | `task/system/notification` | Curl `OPENCART_SERVER . 'index.php?route=api/notification'` |
| `mail` | `task/system/mail` | Gửi mail queue |
| `country` | `task/admin/country` | Sinh country JSON |
| `language` | `task/admin/language` | Sinh language JSON |
| `customer_group` | `task/admin/customer_group` | Sinh customer_group JSON |
| `store` | `task/admin/store` | Sinh store JSON |
| `subscription` | `task/admin/subscription` | Xử lý subscription |
| `stylesheet` | `task/admin/stylesheet` | Compile CSS |
| `sass` | `task/admin/sass` | Compile SCSS |
| `article`, `banner`, `category`, `comment`, `filter`, `information`, `location`, `manufacturer`, `product`, `review`, `search`, `setting`, `stock_status`, `tag`, `tax_rate`, `template`, `topic`, `translation`, `weight_class`, `length_class`, `return_reason`, `country`, `currency`, `customer_group`, `language` | `task/catalog/*` | Sinh static data JSON/HTML cho storefront |
| `order`, `rating`, `returns`, `review`, `sale`, `stock` | `task/report/*` | Sinh report cache |
| `product_viewed` | `extension/opencart/task/product_viewed` | Aggregate `product_report` → `product_viewed` |
| `<ssr_code>.<store_id>` | `ssr.action` | SSR render |

### 9.3 Cron

```sql
CREATE TABLE `oc_cron` (
  `cron_id` int(11) AI, `code` varchar(128), `description` text,
  `cycle` varchar(12), `action` text, `status` tinyint(1) DEFAULT 0,
  `date_added` datetime, `date_modified` datetime, PK
);
```

`cycle` ∈ `{minute, hour, day, week, month, year}` (dùng trong `strtotime('+1 ' . $cycle)`).

**Scheduler** (`admin/controller/cron/cron.php` — **public, không cần token**):

```php
$time = time();
foreach (getCrons() as $result) {
    if ($result['status'] &&
        (strtotime('+1 ' . $result['cycle'], strtotime($result['date_modified'])) < ($time + 10))) {
        $this->load->controller($result['action'], $cron_id, $code, $cycle, $date_added, $date_modified);
        editCron($result['cron_id']);      // ← chỉ UPDATE date_modified = NOW()
    }
}
```

**Điều kiện chạy:** `date_modified + 1 <cycle> < now + 10s`. Dùng `date_modified` làm "last run" marker.

**Signature của cron action:** `index(int $cron_id, string $code, string $cycle, string $date_added, string $date_modified)`.

**Seed crons:**

| code | cycle | action | status | Mô tả |
|---|---|---|---|---|
| `task` | minute | `cron/task` | **0** | Spawn task runner nếu queue rảnh |
| `currency` | day | `cron/currency` | 1 | Nếu `config_currency_auto` → add task `task/admin/currency.refresh` |
| `gdpr` | day | `cron/gdpr` | 1 | Xoá/gửi mail GDPR |
| `subscription` | day | `cron/subscription` | **0** | Xử lý subscription |
| `backup` | day | `cron/backup` | **0** | Backup tự động |
| `notification` | week | `cron/notification` | **0** | Hỏi OpenCart server |

**`cron/task`** (spawn runner):
```php
$task_total = getTotalTasks(['filter_status' => 'processing']);
if (!$task_total) {
    if (WIN) pclose(popen('start /B php ' . DIR_APPLICATION . 'index.php start', 'r'));
    else     exec(DIR_APPLICATION . 'index.php start > /dev/null 2>&1 &');
}
```

**`cron/currency`**:
```php
if (!config->get('config_currency_auto')) return;
addTask(['code'=>'currency', 'action'=>'task/admin/currency.refresh', 'args'=>[]]);
```

**`cron/notification`** — ⚠️ **bug**: `'code' => 'currency'` (copy-paste) trong khi action là `task/system/notification`. Phải là `'code' => 'notification'`.

**Manual run** (`marketplace/cron.run&cron_id=N`):
```php
$store = model_setting_store->createStoreInstance(0, config_language);
$store->load->controller($cron_info['action'], $cron_id, $code, $cycle, $date_added, $date_modified);
$store->session->destroy();
editCron($cron_id);
```
→ Chạy trong **registry riêng** (catalog context) để không làm bẩn admin session.

**`createStoreInstance($store_id, $language)`** — hàm quan trọng, tạo registry catalog đầy đủ trong tiến trình admin:
1. `autoloader->register('Opencart\Catalog', DIR_CATALOG)`
2. Registry mới, Config mới, load `default` + `catalog`, set `application = 'Catalog'`, `config_store_id = $store_id`
3. Log, Event (+ register `action_event`), Factory, Loader
4. Request giả (`stdClass` với `get=[]`, `post=[]`, `server`, `cookie=[]`)
5. Response, DB (share), Cache (share), Session (mới, `start()`), Template (`DIR_CATALOG.'view/template/'`), Language, Url, Document
6. Chạy pre-actions: `startup/setting`, `startup/language`, `startup/customer`, `startup/tax`, `startup/currency`, `startup/application`, `startup/extension`, `startup/startup`, `startup/event`
7. Return registry

Dùng bởi: `marketplace/cron.run`, `marketplace/ssr.run`, `common/developer.run`, mail tasks.

### 9.4 Event / Startup / SSR registries

```sql
oc_event (event_id AI, code varchar(128), description text, trigger text,
          action text, status tinyint(1) DEFAULT 0, sort_order int(3) DEFAULT 1, PK)
oc_startup (startup_id AI, code varchar(64), description text, action text,
            status tinyint(1) DEFAULT 0, sort_order int(3) DEFAULT 0, PK)
oc_ssr (ssr_id AI, code varchar(64), description text, action text,
        status tinyint(1) DEFAULT 0, date_modified datetime, PK)
```

**Không có `.save` controller** — các bản ghi này được **seed bởi SQL** hoặc **đăng ký bởi extension installer**. UI (`marketplace/{event,startup,ssr}`) chỉ có `index/list/getList/enable/disable/delete` (+ `.run` cho cron/ssr).

**`event.trigger`** = tên trigger framework: `controller/<route>/before|after`, `model/<route>/before|after`, `view/<route>/before|after`, `language/<route>/before|after`, `config/<route>/before|after`. Hỗ trợ wildcard `*` (vd `controller/*/before`).

**`event.action`** = `Action` string (`<controller route>.<method>`).

**`event.sort_order`** = thứ tự trong cùng trigger (default 1).

**`event.status`** = 0/1.

**`startup.action`** = controller chạy trong pre-action list. `startup.sort_order` default 0.

**`ssr.action`** = task action render static HTML. `ssr.code` + `store_id` tạo task code `<code>.<store_id>`.

**Seed `event` (một phần):**

| code | trigger | action |
|---|---|---|
| `activity.customer.add` | `catalog/model/account/customer.addCustomer/after` | `event/activity.addCustomer` |
| `activity.customer.edit` | `...editCustomer/after` | `event/activity.editCustomer` |
| `activity.customer.password` | `...editPassword/after` | `event/activity.editPassword` |
| `activity.customer.forgotten` | `...addToken/after` | `event/activity.forgotten` |
| `activity.customer.login` | `...deleteLoginAttempts/after` | `event/activity.login` |
| `activity.customer.transaction` | `...addTransaction/after` | `event/activity.addTransaction` |
| `activity.address.add/edit/delete` | `catalog/model/account/address.*/after` | `event/activity.*` |
| `activity.order.add` | `catalog/model/checkout/order.addHistory/before` | `event/activity.addHistory` |
| `activity.return.add` | `catalog/model/account/returns.addReturn/after` | `event/activity.addReturn` |
| `mail.customer.add` | `...addCustomer/after` | `mail/register` |
| `mail.customer.alert` | `...addCustomer/after` | `mail/register.alert` |
| `mail.customer.transaction` | `...addTransaction/after` | `mail/transaction` |
| `mail.customer.forgotten` | `...addToken/after` | `mail/forgotten` |
| `mail.customer.authorize` | `catalog/controller/account/authorize.send/after` | `mail/authorize` |
| `mail.order` | `catalog/model/checkout/order.addHistory/before` | `mail/order` |
| `mail.order.alert` | `...addHistory/before` | `mail/order.alert` |

**Seed `ssr`:** `article, banner, category, comment, country, currency, customer_group, filter, information, language, ...` → `task/catalog/<code>`.

**Seed `startup`:** bảng **rỗng** trong SQL seed (pre-actions được khai báo cứng trong `system/config/{admin,catalog}.php`).

---

## 10. NOTIFICATIONS

```sql
CREATE TABLE `oc_notification` (
  `notification_id` int(11) AI,
  `title` varchar(64),
  `text` text,
  `status` tinyint(11) DEFAULT 0,
  `date_added` datetime,
  PRIMARY KEY (`notification_id`)
);
```

`status` = **đã đọc** (0 = chưa đọc, 1 = đã đọc).

**CRUD:** `addNotification($data)` (title, text, status), `editStatus($id, bool)`, `deleteNotification($id)`, `getNotification($id)`, `getNotifications($data)` filter `filter_status`, `ORDER BY date_added DESC`, `getTotalNotifications`.

**UI** (`tool/notification`):
- `index` → list + pagination.
- `list` → partial.
- **Relative time** (tính trong controller):
  ```php
  $second = time() - strtotime($date_added);
  $ranges = ['second'=>$second, 'minute'=>floor($second/60), 'hour'=>floor($second/3600),
             'day'=>floor($second/86400), 'week'=>floor($second/604800),
             'month'=>floor($second/2629743), 'year'=>floor($second/31556926)];
  $date_added = 0; $code = 'seconds';
  foreach ($ranges as $range => $value) {
      if ($value) { $code = ($value > 1) ? $range.'s' : $range; $date_added = $value; }
  }
  // → language text_<code>_ago, vd text_days_ago = "%s days ago"
  ```
  Đây là **cộng dồn**: range cuối cùng có giá trị khác 0 thắng → đơn vị **lớn nhất**.
- `info&notification_id=N` → render `title` + `text` (đã `html_entity_decode`), đồng thời `editStatus($id, true)` (**tự đánh dấu đã đọc**).
- `delete` → bulk qua `selected[]`.

**Nguồn dữ liệu:** `task/system/notification` curl `OPENCART_SERVER . 'index.php?route=api/notification'`, parse `json['notification']` rồi `foreach ($notification['notifications'] as $result)` → `addNotification($result)`. Đặt cookie `notification=1` với `expires = now + 3600*24*7` (7 ngày) để không gọi lại.

> ⚠️ **Bug:** `$notification_info = addNotification($result['notification_id']);` — truyền ID (int) vào hàm nhận array. Sau đó `if (!$notification_info) addNotification($result)`. Trong PHP 8, `(string)$data['title']` trên int → TypeError. Rebuild phải sửa thành: check `getNotification($result['notification_id'])` trước, nếu chưa có thì `addNotification($result)`.

> ⚠️ `task/system/notification` có `namespace Opencart\Admin\Controller\System;` nhưng file nằm ở `admin/controller/task/system/notification.php` → namespace **sai** (phải là `Opencart\Admin\Controller\Task\System`). Autoloader sẽ không tìm thấy → task luôn fail. Rebuild phải sửa.

---

## 11. VALIDATION RULES — BẢNG TỔNG HỢP

### 11.1 Helper primitives (`system/helper/general.php`)

| Helper | Định nghĩa chính xác |
|---|---|
| `oc_validate_length($s, $min, $max)` | `oc_strlen(trim($s)) >= $min && oc_strlen(trim($s)) <= $max` |
| `oc_validate_email($email)` | `oc_strlen > 96` → false; không có `@` → false; nếu có `idn_to_ascii` → convert domain; `filter_var($email, FILTER_VALIDATE_EMAIL)` |
| `oc_validate_regex($s, $pattern)` | `filter_var($s, FILTER_VALIDATE_REGEXP, ['options'=>['regexp'=>html_entity_decode($pattern, ENT_QUOTES, 'UTF-8')]])` |
| `oc_validate_ip($ip)` | `filter_var($ip, FILTER_VALIDATE_IP)` |
| `oc_validate_filename($filename)` | `!preg_match('/[^a-zA-Z\p{Cyrillic}0-9\.\-\_]+/u', $filename)` |
| `oc_validate_url($url)` | `filter_var($url, FILTER_VALIDATE_URL)` |
| `oc_validate_path($keyword)` | `!preg_match('/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u', $keyword)` |

`oc_strlen` / `oc_substr` / `oc_strrpos` / `oc_strtolower` là wrapper UTF-8 (dùng `mb_*` nếu có).

### 11.2 Bảng validation theo entity

| Entity.field | Min | Max | Regex / Rule | Error key | Message |
|---|---|---|---|---|---|
| setting `config_description[].meta_title` | 1 | 64 | `oc_validate_length` | `meta_title_<lang>` | Title must be between 1 and 64 characters! |
| setting `config_name` | 1 | — | non-empty | `name` | Store Name must be between 3 and 32 characters! |
| setting `config_owner` | 3 | 64 | | `owner` | Store Owner must be between 3 and 64 characters! |
| setting `config_address` | 3 | 256 | | `address` | Store Address must be between 3 and 256 characters! |
| setting `config_email` | — | 96 | `FILTER_VALIDATE_EMAIL` | `email` | E-Mail Address does not appear to be valid! |
| setting `config_login_attempts` | 1 | — | `< 1` → error | `login_attempts` | Login Attempts must be greater than 0! |
| store `config_url` | 1 | — | non-empty | `url` | Store URL required! |
| language `name` | 1 | 32 | | `name` | Language Name must be between 1 and 32 characters! |
| language `code` | 2 | 5 | unique | `code` | Language Code must be between 2 and 5 characters! / You have already added this language! |
| language `locale` | 2 | 255 | | `locale` | Locale required! |
| currency `title` | 3 | 32 | | `title` | Currency Title must be between 3 and 32 characters! |
| currency `code` | 3 | 3 | `oc_strlen == 3`, unique | `code` | Currency Code must contain 3 characters! |
| country `name[lang]` | 1 | 128 | | `name_<lang>` | Country Name must be between 1 and 128 characters! |
| country `iso_code_2` | 2 | 2 | `oc_strlen == 2` | `iso_code_2` | ISO Code 2 must be 2 characters! |
| country `iso_code_3` | 3 | 3 | `oc_strlen == 3` | `iso_code_3` | ISO Code 3 must be between 3 characters! |
| zone `name[lang]` | 1 | 128 | | `name_<lang>` | Zone Name must be between 1 and 128 characters! |
| geo_zone `name` | 3 | 32 | | `name` | Geo Zone Name must be between 3 and 32 characters! |
| geo_zone `description` | 3 | 255 | | `description` | Description Name must be between 3 and 255 characters! |
| order_status `name[lang]` | 3 | 32 | | `name_<lang>` | Order Status Name must be between 3 and 32 characters! |
| return_status `name[lang]` | 3 | 32 | | `name_<lang>` | Return Status Name must be between 3 and 32 characters! |
| return_reason `name[lang]` | 3 | 128 | | `name_<lang>` | Return Reason Name must be between 3 and 128 characters! |
| return_action `name[lang]` | 3 | 64 | | `name_<lang>` | Return Action Name must be between 3 and 64 characters! |
| stock_status `name[lang]` | 3 | 32 | | `name_<lang>` | Stock Status Name must be between 3 and 32 characters! |
| subscription_status `name[lang]` | 3 | 32 | | `name_<lang>` | Subscription Status Name must be between 3 and 32 characters! |
| length_class `title[lang]` | 3 | 32 | | `title_<lang>` | Length Title must be between 3 and 32 characters! |
| length_class `unit[lang]` | 1 | 4 | `!$unit \|\| oc_strlen > 4` | `unit_<lang>` | Length Unit must be between 1 and 4 characters! |
| weight_class `title[lang]` | 3 | 32 | | `title_<lang>` | Weight Title must be between 3 and 32 characters! |
| weight_class `unit[lang]` | 1 | 4 | | `unit_<lang>` | Weight Unit must be between 1 and 4 characters! |
| tax_class `title` | 3 | 32 | | `title` | Tax Class Title must be between 3 and 32 characters! |
| tax_class `description` | 3 | 255 | | `description` | Description must be between 3 and 255 characters! |
| tax_rate `name` | 3 | 32 | | `name` | Tax Name must be between 3 and 32 characters! |
| tax_rate `rate` | — | — | `!$rate` | `rate` | Tax Rate required! |
| user `username` | 3 | 20 | unique | `username` / `warning` | Username must be between 3 and 20 characters! / already in use |
| user `firstname` | 1 | 32 | | `firstname` | First Name must be between 1 and 32 characters! |
| user `lastname` | 1 | 32 | | `lastname` | Last Name must be between 1 and 32 characters! |
| user `email` | — | 96 | `oc_validate_email`, unique | `email` / `warning` | E-Mail Address does not appear to be valid! / already registered |
| user `password` | `config_user_password_length` | 40 | 4 regex (§5.3) | `password` | Password must contain a %s and be between %d and 20 characters! |
| user `confirm` | — | — | `== password` | `confirm` | Password and password confirmation do not match! |
| user_group `name` | 3 | 64 | | `name` | User Group Name must be between 3 and 64 characters! |
| api `username` | 3 | 64 | | `username` | API Username must be between 3 and 20 characters! |
| api `key` | 64 | 256 | | `key` | API Key must be between 64 and 256 characters! |
| api `api_ip[]` | 1 | — | `isset` | `warning` | You must have at least one IP added to the allowed list! |
| layout `name` | 3 | 64 | | `name` | Layout Name must be between 3 and 64 characters! |
| banner `name` | 3 | 64 | | `name` | Banner Name must be between 3 and 64 characters! |
| banner `image[lang][i].title` | 2 | 64 | | `image_<lang>_<i>_title` | Banner Title must be between 2 and 64 characters! |
| banner `image[lang][i].link` | — | — | `oc_validate_url` (nếu non-empty) | `image_<lang>_<i>_link` | Link must be a valid URL! |
| seo_url `key` | 1 | 64 | | `key` | Key must be between 1 and 64 characters! |
| seo_url `value` | 1 | 255 | unique (key+value+store+lang) | `value` / `value_exists` | Value must be between 1 and 255 characters! / Value is already in use! |
| seo_url `keyword` (mỗi segment) | 1 | 64 | `oc_validate_path` | `keyword` / `keyword_character` / `keyword_exists` | Keyword can only use characters a-z, 0-9, - and _! |
| translation `route` | 2 | 64 | | `route` | Route must be between 2 and 64 characters! |
| translation `description[].key` | 2 | 64 | | `key_<i>` | Key must be between 3 and 64 characters! |
| template `route` | — | — | file tồn tại + realpath guard | `error` | Warning: Template file does not exist! |
| menu `name[lang]` | 1 | 255 | | `name_<lang>` | Menu Name must be between 1 and 64 characters! |
| menu `code` | 1 | — | non-empty, unique, not protected | `code` | Code must be between 1 and 64 characters! / Code already in use! |
| menu `route` | 1 | — | nếu `type == 'link'` | `route` | Route required! |
| menu `parent` | — | — | không là con cháu | `parent` | You can not set parent to a child! |
| backup `filename` | 5 | 128 | | `filename` | Filename must be between 5 and 128 characters! |
| backup `backup[]` | 1 | — | prefix + not disallowed | `backup` / `table` | You must select at least one table to export! / Table %s is not in the allowed list! |
| upload `filename` | 5 | 128 | | `filename` | Filename must be between 5 and 128 characters! |
| upload `ext` | — | — | ∈ `upload_type_allowed` | `file_type` | Invalid file type! |
| upload `mime` | — | — | ∈ `upload_mime_allowed` | `file_type` | Invalid file type! |

### 11.3 Error envelope

**Endpoint `.save` (JSON):**
```json
{
  "error": { "field1": "msg1", "field2": "msg2", "warning": "summary" },
  "success": "Success: ..."
}
```

**Endpoint `.delete` / `.enable` / `.disable` (JSON):**
```json
{ "error": "msg" }
{ "success": "Success: ..." }
```
→ `.delete` dùng **string** `error`, không phải object. `error['error']` ở một số controller (`setting/store`, `language`, `currency`, `country`, `zone`, `order_status`, ...) tạo ra `{"error":{"error":"msg"}}` — **không nhất quán**. Rebuild nên chuẩn hoá: `{errors: [{field, message}], success: bool, message}`.

**Quy ước `warning`:** nếu có bất kỳ lỗi field nào mà chưa có `warning` → thêm `warning = error_warning` ("Warning: Please check the form carefully for errors!"). `warning` cũng được dùng cho lỗi "cross-field" (permission, username/email trùng, 2FA thiếu mail engine).

---

## 12. SEQUENCE DIAGRAMS

### 12.1 Settings save

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as Setting Controller
    participant U as User Lib
    participant M as Setting Model
    participant DB as Database
    participant CFG as Config Registry

    A->>C: POST setting/setting.save (config_* fields + user_token)
    C->>U: hasPermission("modify","setting/setting")
    U-->>C: true / false
    alt no permission
        C-->>A: {"error":{"warning":"...permission..."}}
    end
    C->>C: validate config_name, meta_title[lang], owner, address, email
    C->>DB: getCountry(config_country_id)
    DB-->>C: country row / empty
    C->>DB: getTotalZonesByCountryId(config_country_id)
    DB-->>C: n
    C->>C: validate zone required if n > 0
    C->>C: validate pagination, autocomplete, article length, image sizes
    C->>C: validate customer_group_list contains default group
    C->>C: validate login_attempts >= 1, online_expire non-empty
    C->>C: validate processing_status / complete_status present
    C->>C: validate user_2fa implies mail_engine
    alt any error
        C->>C: add warning = error_warning if missing
        C-->>A: {"error":{...}}
    else valid
        C->>M: editSetting("config", post, store_id=0)
        M->>DB: DELETE FROM setting WHERE store_id=0 AND code="config"
        loop each key starting with "config"
            M->>DB: INSERT setting (store_id, code, key, value, serialized)
        end
        C-->>A: {"success":"Success: You have modified settings!"}
        Note over CFG: Next admin request reloads via startup/setting
    end
```

### 12.2 Store create

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as Store Controller
    participant U as User Lib
    participant SM as Store Model
    participant LM as Layout Model
    participant SUM as SeoUrl Model
    participant SET as Setting Model
    participant DB as Database
    participant CA as Cache

    A->>C: POST setting/store.save (store_id=0, config_url, config_name, ...)
    C->>U: hasPermission("modify","setting/store")
    C->>C: validate config_url non-empty
    C->>C: validate meta_title per language (1..64)
    C->>C: validate name, owner(3..64), address(3..256), email
    C->>DB: getCountry(config_country_id)
    C->>C: validate customer_group_list, pagination, image sizes
    alt errors
        C-->>A: {"error":{...}}
    else valid
        C->>SM: addStore(post)
        SM->>DB: INSERT store (name=config_name, url=config_url)
        DB-->>SM: store_id = N
        SM->>LM: getRoutesByStoreId(0)
        LM-->>SM: [{layout_id, route}]
        loop each route
            SM->>LM: addRoute(layout_id, {store_id:N, route})
            LM->>DB: INSERT layout_route
        end
        SM->>SUM: getSeoUrlsByStoreId(0)
        SUM-->>SM: [{key,value,keyword,language_id,sort_order}]
        loop each seo url
            SM->>SUM: addSeoUrl(key,value,keyword,N,language_id,sort_order)
            SUM->>DB: INSERT seo_url
        end
        SM->>CA: delete("store")
        SM-->>C: N
        C->>SET: editSetting("config", post, N)
        SET->>DB: DELETE + INSERT config_* for store N
        C-->>A: {"store_id":N, "success":"..."}
    end
```

### 12.3 Language add

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as Language Controller
    participant LM as Language Model
    participant DB as Database
    participant X as 25 description models
    participant SUM as SeoUrl Model
    participant SM as Store Model
    participant CA as Cache

    A->>C: POST localisation/language.save (name, code, locale, extension, status, sort_order)
    C->>C: hasPermission("modify","localisation/language")
    C->>C: validate name 1..32, code 2..5, locale 2..255
    C->>LM: getLanguageByCode(code)
    alt code exists and different id
        C-->>A: {"error":{"code":"...already added..."}}
    end
    C->>LM: addLanguage(post)
    LM->>DB: INSERT language
    DB-->>LM: language_id = L
    LM->>CA: delete("language")
    loop 25 entity groups
        LM->>X: getDescriptionsByLanguageId(config_language_id)
        X-->>LM: rows
        loop each row
            LM->>X: addDescription(entity_id, L, row)
            X->>DB: INSERT description
        end
    end
    LM->>SUM: getSeoUrlsByLanguageId(config_language_id)
    loop each seo url
        LM->>SUM: addSeoUrl(key,value,keyword,store_id,L,sort_order)
    end
    LM->>LM: getLanguages()
    loop each existing language
        LM->>SUM: addSeoUrl("language", code, code, store_id=0, lang_id, -2)
    end
    LM->>SM: getStores()
    loop each store
        loop each language
            LM->>SUM: addSeoUrl("language", code, code, store_id, lang_id, -2)
        end
    end
    LM-->>C: L
    C-->>A: {"language_id":L, "success":"..."}
```

### 12.4 Tax class setup

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant TC as TaxClass Controller
    participant TM as TaxClass Model
    participant TR as TaxRate Model
    participant DB as Database
    participant CA as Cache

    Note over A: Step 1 - create geo zone first
    A->>A: localisation/geo_zone.form + zone_to_geo_zone rows

    Note over A: Step 2 - create tax rate
    A->>A: localisation/tax_rate.form (name, rate, type F/P, geo_zone_id, customer groups)
    A->>TR: addTaxRate(post)
    TR->>DB: INSERT tax_rate
    DB-->>TR: tax_rate_id = R
    loop each customer_group_id
        TR->>DB: INSERT tax_rate_to_customer_group (R, cg)
    end

    Note over A: Step 3 - create tax class with rules
    A->>TC: POST localisation/tax_class.save (title, description, tax_rule[])
    TC->>TC: hasPermission("modify","localisation/tax_class")
    TC->>TC: validate title 3..32, description 3..255
    TC->>TM: addTaxClass(post)
    TM->>DB: INSERT tax_class
    DB-->>TM: tax_class_id = T
    loop each tax_rule
        TM->>DB: INSERT tax_rule (T, tax_rate_id, based, priority)
    end
    TM->>CA: delete("tax_class")
    TM-->>TC: T
    TC-->>A: {"tax_class_id":T, "success":"..."}

    Note over A: Step 4 - assign to product
    A->>A: catalog/product.form -> tax_class_id = T
```

### 12.5 User group permission save

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as UserPermission Controller
    participant U as User Lib
    participant GM as UserGroup Model
    participant DB as Database

    A->>C: GET user/user_permission.form
    C->>C: scan DIR_APPLICATION/controller/**/*.php
    C->>C: strip prefix + ".php" -> permission route
    C->>C: filter out 30 ignore routes
    C->>C: scan DIR_EXTENSION/**/admin/controller/**/*.php
    C->>C: build "extension/vendor/type/code"
    C->>GM: getUserGroup(id)
    GM->>DB: SELECT user_group
    DB-->>GM: row with permission JSON
    GM-->>C: permission decoded to array
    C-->>A: form with access[] + modify[] checkboxes

    A->>C: POST user/user_permission.save (name, permission{access[], modify[]})
    C->>U: hasPermission("modify","user/user_permission")
    C->>C: validate name 3..64
    alt new group
        C->>GM: addUserGroup(post)
        GM->>DB: INSERT user_group (name, permission=json_encode(post.permission))
        DB-->>GM: group_id
        C-->>A: {"user_group_id":group_id, "success":"..."}
    else edit group
        C->>GM: editUserGroup(id, post)
        GM->>DB: UPDATE user_group SET name, permission=json_encode(...)
        C-->>A: {"success":"..."}
    end
    Note over U: Next login reloads permission JSON into User::permission
```

### 12.6 Layout assignment

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as Layout Controller
    participant LM as Layout Model
    participant DB as Database
    participant V as Storefront

    A->>C: POST design/layout.save (name, layout_route[], layout_module[])
    C->>C: hasPermission("modify","design/layout")
    C->>C: validate name 3..64
    alt new layout
        C->>LM: addLayout(post)
        LM->>DB: INSERT layout
        DB-->>LM: layout_id = L
    else edit
        C->>LM: editLayout(L, post)
        LM->>DB: UPDATE layout SET name
        LM->>DB: DELETE layout_route WHERE layout_id=L
        LM->>DB: DELETE layout_module WHERE layout_id=L
    end
    loop each layout_route
        LM->>DB: INSERT layout_route (L, store_id, route)
    end
    loop each layout_module
        LM->>DB: INSERT layout_module (L, code, position, sort_order)
    end
    C-->>A: {"layout_id":L, "success":"..."}

    Note over V: Runtime resolution
    V->>LM: getLayout(route)
    LM->>DB: SELECT * FROM layout_route WHERE '<route>' LIKE route AND store_id=<cfg> ORDER BY route DESC LIMIT 1
    DB-->>LM: row / empty
    LM-->>V: layout_id or 0
    alt layout_id = 0
        V->>V: fallback to config_layout_id
    end
    V->>LM: getModules(layout_id, position)
    LM->>DB: SELECT * FROM layout_module WHERE layout_id AND position ORDER BY sort_order
    LM-->>V: module list
```

### 12.7 Report generation

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant H as Report Hub
    participant C as Report Controller
    participant M as Report Model
    participant DB as Database

    A->>H: GET report/report
    H->>DB: getExtensionsByType("report")
    DB-->>H: installed report extensions
    loop each extension
        H->>H: config("report_<code>_status") must be 1
        H->>H: hasPermission("access","extension/vendor/report/code")
        H->>H: push {text, code, sort_order, href}
    end
    H->>H: array_multisort by sort_order ASC
    H-->>A: report tile list

    A->>C: GET extension/opencart/report/sale_order.report
    C->>C: read filter_date_start (default first day of month)
    C->>C: read filter_date_end (default today)
    C->>C: read filter_group (default "week")
    C->>C: read filter_order_status_id (default 0)
    C->>C: read page (default 1)
    C->>M: getTotalOrders(filter_data)
    M->>DB: SELECT COUNT(DISTINCT YEAR, WEEK) FROM order WHERE ...
    DB-->>M: n
    M-->>C: n
    C->>M: getOrders(filter_data + start/limit)
    M->>DB: SELECT MIN/MAX/COUNT/SUM ... GROUP BY <group> ORDER BY date_added DESC LIMIT
    DB-->>M: rows
    M-->>C: rows
    C->>C: build pagination string
    C-->>A: HTML table (date_start, date_end, orders, products, tax, total)
```

### 12.8 Backup / Restore

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant BC as Backup Controller
    participant TM as Task Model
    participant TR as Task Runner
    participant BT as Backup Task
    participant BM as Backup Model
    participant FS as Storage
    participant DB as Database

    A->>BC: POST tool/backup.backup (backup[] tables)
    BC->>BC: validate each table has DB_PREFIX and not disallowed
    BC->>BC: validate backup[] non-empty
    BC->>TM: addTask({code:"backup", action:"task/system/backup", args:{filename, backup}})
    TM->>DB: DELETE task WHERE code="backup" then INSERT
    BC-->>A: {"success":"..."}

    Note over TR: spawned by startup/task shutdown hook
    TR->>TM: getTotalTasks(filter_status=processing)
    alt runner already active
        TR-->>TR: return
    end
    TR->>TM: getTasks(pending, limit 1)
    TM-->>TR: task
    TR->>TM: editStatus(task_id, "processing")
    TR->>BT: controller("task/system/backup", args)
    loop each table
        BT->>BM: getTotalRecords(table)
        BM->>DB: SELECT COUNT(*)
        DB-->>BM: n
        BT->>BT: page_total = ceil(n/1000)
        loop each page
            BT->>TM: addTask({code:"backup", action:"task/system/backup.write", args:{filename,table,start,limit}})
        end
    end
    BT-->>TR: {"success":"..."}
    TR->>TM: editStatus(task_id,"complete", msg)
    TR->>TM: deleteTask(task_id)
    TR->>TM: addLog("backup", msg, true)

    Note over TR: next loop iteration picks up backup.write tasks
    TR->>BT: controller("task/system/backup.write", args)
    BT->>BM: getRecords(table, start, limit)
    BM->>DB: SELECT * FROM table ORDER BY PK LIMIT start,limit
    DB-->>BM: rows
    BT->>BT: escape values, build INSERT statements
    BT->>FS: fopen(DIR_STORAGE/backup/filename, "a") + fwrite + fclose
    BT-->>TR: {"success":"Table X 45.2%"}

    Note over A: Restore
    A->>BC: GET tool/backup.restore&filename=X
    BC->>BC: basename + is_file check
    BC->>TM: addTask({code:"restore", action:"task/system/restore", args:{filename}})
    BC-->>A: {"success":"..."}
    TR->>BT: controller("task/system/restore", args)
    BT->>BT: config->set("config_maintenance", true)
    BT->>TM: addTask({code:"restore", action:"task/system/restore.read", args:{filename, position:0, maintenance}})
    TR->>BT: controller("task/system/restore.read", args)
    BT->>FS: read chunk from position
    BT->>DB: execute SQL statements
    BT->>TM: addTask(next position) until EOF
    BT->>BT: restore original config_maintenance
```

---

## 13. FLOWCHARTS

### 13.1 Tax resolution

```mermaid
flowchart TD
    S([startup/tax]) --> A[new Tax registry]
    A --> B{session shipping_address?}
    B -- yes --> C[setShippingAddress session country/zone]
    B -- no --> D{config_tax_default == shipping?}
    D -- yes --> C2[setShippingAddress config country/zone]
    D -- no --> E[skip shipping]
    C --> E
    C2 --> E
    E --> F{session payment_address?}
    F -- yes --> G[setPaymentAddress session country/zone]
    F -- no --> H{config_tax_default == payment?}
    H -- yes --> G2[setPaymentAddress config country/zone]
    H -- no --> I[skip payment]
    G --> I
    G2 --> I
    I --> J[setStoreAddress config country/zone - ALWAYS]
    J --> K["For each based type: query tax_rule JOIN tax_rate JOIN tax_rate_to_customer_group JOIN zone_to_geo_zone"]
    K --> L{tr2cg.customer_group_id == config_customer_group_id?}
    L -- no --> X[skip rate]
    L -- yes --> M{z2gz.country_id == given country?}
    M -- no --> X
    M -- yes --> N{z2gz.zone_id == 0 OR z2gz.zone_id == given zone?}
    N -- no --> X
    N -- yes --> O[store tax_rates tax_class_id tax_rate_id]
    O --> P[calculate value, tax_class_id, calculate flag]
    P --> Q{tax_class_id != 0 AND calculate == true?}
    Q -- no --> R[return value unchanged]
    Q -- yes --> T[getRates value, tax_class_id]
    T --> U{for each rate}
    U --> V{type == F?}
    V -- yes --> W[amount += rate]
    V -- no --> Y{type == P?}
    Y -- yes --> Z[amount += value / 100 * rate]
    Y -- no --> AA[amount += 0]
    W --> AB[accumulate into tax_rate_data]
    Z --> AB
    AA --> AB
    AB --> AC{more rates?}
    AC -- yes --> U
    AC -- no --> AD[sum all amounts]
    AD --> AE[return value + sum]
```

### 13.2 Permission check

```mermaid
flowchart TD
    S([admin request]) --> A[pre-actions run in order]
    A --> B[startup/permission - LAST]
    B --> C{isset GET route?}
    C -- no --> OK1[allow - no route check]
    C -- yes --> D["strip after last '.' -> base route"]
    D --> E{route in ignore list?}
    E -- yes --> OK2[allow]
    E -- no --> F["user->hasPermission('access', route)"]
    F --> G{permission['access'] set?}
    G -- no --> DENY["return Action('error/permission')"]
    G -- yes --> H{in_array route in access list?}
    H -- no --> DENY
    H -- yes --> OK3[allow - dispatch controller]

    OK3 --> I{controller method is save/delete/enable/disable?}
    I -- no --> J[render]
    I -- yes --> K["hasPermission('modify', route)"]
    K --> L{in_array route in modify list?}
    L -- no --> M["json error warning = error_permission"]
    L -- yes --> N[execute write]
```

### 13.3 Layout resolution

```mermaid
flowchart TD
    S([render storefront route]) --> A["getLayout(route)"]
    A --> B["SELECT * FROM layout_route WHERE '<route>' LIKE route AND store_id = config_store_id ORDER BY route DESC LIMIT 1"]
    B --> C{"num_rows > 0?"}
    C -- yes --> D[layout_id = row.layout_id]
    C -- no --> E[layout_id = 0]
    D --> F{"layout_id > 0?"}
    E --> F
    F -- no --> G["fallback: config_layout_id"]
    F -- yes --> H[use layout_id]
    G --> H
    H --> I[for each position in top, column_left, column_right, content_top, content_bottom, bottom]
    I --> J["getModules(layout_id, position)"]
    J --> K["SELECT * FROM layout_module WHERE layout_id AND position ORDER BY sort_order"]
    K --> L{for each module}
    L --> M{code contains '.'?}
    M -- yes --> N["split code into module_code.module_id"]
    M -- no --> O[module_code only, no instance]
    N --> P["load controller extension/vendor/module/module_code with module_id"]
    O --> P
    P --> Q[render module HTML into position]
    Q --> L
    L --> R[output page]
```

---

## 14. EDGE CASES

### 14.1 Xoá ngôn ngữ đang được dùng

| Tình huống | Hành vi hiện tại | Vấn đề | Khuyến nghị rebuild |
|---|---|---|---|
| Xoá ngôn ngữ = `config_language_catalog` | Guard dùng `config_language` (**key không tồn tại**) → **KHÔNG chặn** | Storefront mất ngôn ngữ mặc định → `Language` lib không load được file → trắng trang | Guard `config_language_catalog` |
| Xoá ngôn ngữ = `config_language_admin` | Guard đúng → chặn `error_admin` | OK | Giữ |
| Ngôn ngữ được store khác dùng | `getTotalStoresByLanguage` query `key = 'config_language'` (legacy) → luôn 0 → **KHÔNG chặn** | Store N mất ngôn ngữ | Query `config_language_catalog` |
| Ngôn ngữ có order | `getTotalOrdersByLanguageId` → chặn `error_order` | OK | Giữ |
| Ngôn ngữ có `config_language_list` | Không kiểm tra | Storefront hiển thị language switcher trỏ vào ngôn ngữ đã xoá | Kiểm tra `config_language_list` (JSON array) |
| Xoá ngôn ngữ → cascade | Xoá description ở 25+ bảng + `seo_url` + `seo_url` key `language` | **Mất dữ liệu không hồi phục** | Cân nhắc soft-delete (`status = 0`) thay vì hard delete |

### 14.2 Xoá currency đang được dùng

| Tình huống | Hành vi | Vấn đề |
|---|---|---|
| = `config_currency` | Chặn `error_default` | OK |
| Store khác dùng | `getTotalStoresByCurrency(code)` query `key = 'config_currency'` (**đúng key**) → chặn | OK |
| Có order | `getTotalOrdersByCurrencyId` → chặn | OK |
| Trong `config_currency_list` | **Không kiểm tra** | Currency switcher storefront trỏ vào currency đã xoá → `Currency::format()` trả `''` (trắng) |
| Currency engine đang dùng | **Không kiểm tra** | `config_currency_engine` có thể trỏ vào code đã xoá → cron fail |
| `value = 0` | **Không kiểm tra** | `convert()` chia cho `0` → division by zero / INF. Seed đảm bảo `value > 0` nhưng admin có thể nhập 0. **Phải validate `value > 0`.** |

### 14.3 Xoá status đang được dùng

| Status | Guard hiện có | Guard **thiếu** |
|---|---|---|
| `order_status` | `config_order_status_id`, orders, histories | `config_processing_status`, `config_complete_status`, `config_failed_status_id`, `config_void_status_id`, `config_fraud_status_id`, `config_product_report_status` |
| `return_status` | `config_return_status_id`, returns, histories | — |
| `return_reason` | returns | — |
| `return_action` | returns | — |
| `stock_status` | products | `config_stock_status_id` (**thiếu**) |
| `subscription_status` | `config_subscription_status_id`, subscriptions, histories | `config_subscription_{active,expired,suspended,canceled,failed,denied}_status_id` (**6 key thiếu**) |

**Hệ quả:** xoá `config_stock_status_id` → sản phẩm mới mặc định `stock_status_id` trỏ vào row không tồn tại → storefront hiển thị sai. Xoá `config_processing_status` member → order không bao giờ trừ stock.

**Khuyến nghị rebuild:** trước khi xoá status, query `setting` cho **tất cả** key liên quan và parse JSON array:
```sql
SELECT key, value FROM setting WHERE key IN (
  'config_order_status_id','config_processing_status','config_complete_status',
  'config_failed_status_id','config_void_status_id','config_fraud_status_id',
  'config_stock_status_id','config_return_status_id','config_subscription_status_id', ...
)
```
Nếu `value = <id>` hoặc JSON array chứa `<id>` → chặn.

### 14.4 Xoá geo zone đang được tax rate dùng

| Tình huống | Hành vi | Vấn đề |
|---|---|---|
| Có `tax_rate.geo_zone_id = G` | `getTotalTaxRatesByGeoZoneId` → **chặn** (`error_tax_rate`) | OK |
| Không có tax rate | Xoá geo_zone + `zone_to_geo_zone` | OK |
| `zone_to_geo_zone` mồ côi (geo_zone đã xoá) | Không dọn | Row rác; `LEFT JOIN` không ảnh hưởng kết quả nhưng phình bảng |

**Ngược lại — xoá `zone` đang trong geo zone:** guard `getTotalZoneToGeoZoneByZoneId` → chặn. **Đúng.**
**Xoá `country` đang trong geo zone:** guard `getTotalZoneToGeoZoneByCountryId` → chặn. **Đúng.**

### 14.5 Multi-store setting inheritance

| Tình huống | Kết quả |
|---|---|
| Key chỉ có ở store 0 | Store N kế thừa giá trị store 0 |
| Key có ở cả store 0 và store N | Store N thắng (ghi sau) |
| Key chỉ có ở store N | Store N dùng giá trị riêng; store 0 dùng default cứng trong code |
| Boolean bị tắt ở store N (field không submit) | Row **không** được insert → store N **kế thừa** `true` từ store 0 → **KHÔNG THỂ TẮT** |
| Array (vd `config_language_list`) override | **Thay toàn bộ**, không merge |
| `getSetting('config', N)` (dùng trong form store) | **Không** kế thừa → form hiển thị rỗng cho key chưa set. Controller phải tự fallback (`isset($setting_info['x']) ? ... : $this->config->get('x')`) — và chỉ làm cho **một số** key. |
| Store N bị xoá | `deleteSettingsByStoreId(N)` → mọi override mất |
| Thêm store mới | Chỉ copy `layout_route` + `seo_url`, **không** copy `setting` → store mới dùng 100% giá trị store 0 |

**Khuyến nghị rebuild:** thêm cột `setting.inherited` (bool) hoặc lưu tường minh `'0'` cho boolean tắt. Đồng thời `getSetting()` nên có flag `$inherit = true`.

### 14.6 Các edge case khác

| # | Tình huống | Hành vi / Bug |
|---|---|---|
| 1 | `tax_rate.geo_zone_id = 0` | Rate không bao giờ áp dụng (§4.6) |
| 2 | `tax_rate` không có customer group | Không bao giờ áp dụng (`INNER JOIN`) |
| 3 | `layout_route.route` chứa `_` | `_` khớp 1 ký tự bất kỳ trong LIKE → match sai |
| 4 | `layout_route` chỉ có ở store 0 | Store N không match (`store_id` exact) |
| 5 | `addTask` cùng `code` | Task trước bị **xoá** → backup nhiều bảng chỉ còn 1 task |
| 6 | Task throw `\Error` (không phải `\Exception`) | Task kẹt `processing` vĩnh viễn → queue chết |
| 7 | Task fail | Không retry; phải reset thủ công qua `marketplace/task.status` |
| 8 | `tool/backup.upload` file `.sql` | Bị từ chối `error_file_type` (logic đảo) |
| 9 | `task/system/notification` | Namespace sai → autoload fail |
| 10 | `cron/notification` | `code = 'currency'` (copy-paste) |
| 11 | `config_telephone_display` | Controller đọc key không tồn tại; key thật là `config_telephone_status` |
| 12 | `config_location` vs `config_location_list` | Mismatch controller/view |
| 13 | Tab labels `tab_general`... | Không được định nghĩa → tab trống |
| 14 | `setting/setting.save` `config_name` | Message nói 3..32, code chỉ check non-empty |
| 15 | `api.username` | Message nói 3..20, code enforce 3..64 |
| 16 | `user.password` | Message nói max 20, code enforce max 40 |
| 17 | `editTemplate` | Ghi `date_added = NOW()` thay vì `date_modified` |
| 18 | `translation` PK | `(translation_id, store_id, language_id)` — không unique trên `(store, language, route)` |
| 19 | `template` extension | `.html` trong khi Twig dùng `.twig` |
| 20 | `seo_regex` | Không validation, không có consumer |
| 21 | `statistics.addValue` | UPDATE thuần, không insert nếu code chưa có |
| 22 | `deleteStore` | Không xoá `layout_route` của store |
| 23 | `setting` table | Không có index nào |
| 24 | `deleteLanguage` | Gọi `deleteStockStatusesByLanguageId` cho subscription_status (tên sai, hành vi đúng) |
| 25 | `currency.error_exists` | Message "Currency does not exist!" dùng khi **đã** tồn tại |
| 26 | `store.delete` | Dùng `error_store` ("cannot be found") cho cả orders và subscriptions |
| 27 | `report/*` pagination | Dùng `config_pagination` (storefront) thay vì `config_pagination_admin` |
| 28 | `admin/controller/task/system/notification.php` | `namespace Opencart\Admin\Controller\System` — sai |
| 29 | `config_currency.value = 0` | `convert()` → division by zero |
| 30 | `upload` MIME check | Dùng `$_FILES['type']` (client-controlled) |

---

## 15. EVENTS / EXTENSION POINTS

### 15.1 Framework triggers

Mọi trigger có dạng `<type>/<route>/<before|after>`:

| Trigger | Khi nào | Tham số |
|---|---|---|
| `controller/<route>/before` | Trước khi gọi controller method | `(string $route, array $args, mixed &$output)` |
| `controller/<route>/after` | Sau khi controller method trả về | `(string $route, array $args, mixed &$output)` |
| `model/<route>/before` | Trước mỗi public method của model (nhờ proxy) | `(string $route, array $args, mixed &$output)` |
| `model/<route>/after` | Sau mỗi public method | `(string $route, array $args, mixed &$output)` |
| `view/<route>/before` | Trước khi render template | `(string $route, array $data, string &$output)` |
| `view/<route>/after` | Sau khi render | `(string $route, array $data, string &$output)` |
| `language/<route>/before` | Trước khi load language file | `(string $route, array &$data)` |
| `language/<route>/after` | Sau khi load | `(string $route, array &$data)` |
| `config/<route>/before` | Trước khi load config | `(string $route, array &$data)` |
| `config/<route>/after` | Sau khi load | `(string $route, array &$data)` |

**Wildcard:** `*` khớp một segment. `admin.php` khai báo:
```php
'controller/*/before' => [0 => 'event/language.before'],
'controller/*/after'  => [0 => 'event/language.after'],
'view/*/before'       => [999 => 'event/language.template'],
'language/*/after'    => [0 => 'startup/language.after'],
```

**Priority:** key của mảng = priority; số nhỏ chạy trước. `event.sort_order` (DB) được dùng khi đăng ký từ DB.

**Đăng ký từ DB:** `startup/event` (pre-action #9) đọc bảng `event` (`status = 1`) và `$event->register($trigger, new Action($action), $sort_order)`.

### 15.2 Admin pre-actions (thứ tự cố định)

```
1.  startup/setting       — load config store 0
2.  startup/session       — khởi tạo session
3.  startup/language      — load language admin
4.  startup/application   — (admin: no-op / registry)
5.  startup/extension     — load extension registry
6.  startup/startup       — chạy bảng startup
7.  startup/error         — error/exception handler
8.  startup/event         — đăng ký event từ DB
9.  startup/cli           — CLI dispatch (start/usage)
10. startup/task          — đăng ký shutdown hook spawn task runner
11. startup/login         — kiểm tra đăng nhập, redirect common/login
12. startup/authorize     — 2FA authorize
13. startup/permission    — route-level access check  ← CUỐI
```

### 15.3 Catalog pre-actions

```
1.  startup/setting       — resolve store by hostname, load settings
2.  startup/language      — load language
3.  startup/session
4.  startup/customer
5.  startup/currency
6.  startup/tax           — khởi tạo Tax + set 3 địa chỉ  ← §4.4
7.  startup/application   — khởi tạo Weight, Length, Cart
8.  startup/extension
9.  startup/startup
10. startup/error
11. startup/event
12. startup/maintenance   — chặn nếu config_maintenance && !user->isLogged()
13. startup/authorize
```

### 15.4 Extension points trong domain này

| Điểm mở rộng | Cách dùng |
|---|---|
| **Theme** | Thêm `extension/<vendor>/admin/controller/theme/<code>.php` + `install.json` → xuất hiện trong `config_theme` dropdown. Ảnh preview: `HTTP_CATALOG . 'extension/<vendor>/admin/view/image/<code>.png'` |
| **Currency engine** | `extension/<vendor>/admin/controller/currency/<code>.php` với method `currency(string $default)` → xuất hiện trong `config_currency_engine` nếu `currency_<code>_status = 1` |
| **Captcha** | `extension/<vendor>/admin/controller/captcha/<code>.php` → xuất hiện trong `config_captcha` nếu `captcha_<code>_status = 1` |
| **Report** | `extension/<vendor>/admin/controller/report/<code>.php` + `report_<code>_status` + `report_<code>_sort_order` → xuất hiện trong `report/report` hub |
| **Dashboard widget** | `extension/<vendor>/admin/controller/dashboard/<code>.php` + `dashboard_<code>_status` + `_sort_order` + `_width` |
| **Module** | `extension/<vendor>/admin/controller/module/<code>.php` → `layout_module.code = '<code>'` hoặc `'<code>.<module_id>'`; setting lưu ở bảng `module` (JSON `setting` column) + `setting` code `module_<code>` |
| **Task** | `extension/<vendor>/admin/controller/task/<code>.php` với `index(array $args): array` trả `['success'=>...]` hoặc `['error'=>...]` |
| **Event** | INSERT vào bảng `event` (code, trigger, action, status, sort_order) |
| **Startup** | INSERT vào bảng `startup` (code, action, status, sort_order) |
| **SSR** | INSERT vào bảng `ssr` (code, action, status) + `common/developer.run` để trigger |
| **Cron** | INSERT vào bảng `cron` (code, cycle, action, status) — action phải có signature `index($cron_id, $code, $cycle, $date_added, $date_modified)` |
| **Mail template** | `extension/<vendor>/admin/controller/mail/<code>.php` + event trigger `catalog/model/.../after` |
| **Localisation** | Thêm `catalog/language/<code>/<code>.php` + `admin/language/<code>/<code>.php` + row trong bảng `language` |
| **Menu** | INSERT vào `menu` + `menu_description` (hoặc qua `tool/menu` UI) |

### 15.5 `install.json` schema

```json
{
  "name": "Extension Name",
  "description": "Description",
  "version": "1.0",
  "author": "Author",
  "link": "https://..."
}
```

Đọc bởi `marketplace/installer` + `marketplace/extension`. Extension được ghi vào bảng `extension` (`extension`, `type`, `code`), `extension_install` (`extension_id`, `extension_download_id`, `name`, `description`, `code`, `version`, `author`, `link`, `status`, `date_added`), `extension_path` (`extension_install_id`, `path`).

`uninstall($type, $code)` → DELETE `extension` row + `deleteSettingsByCode($type . '_' . $code)`.

---

## 16. OPEN QUESTIONS / AMBIGUITIES

| # | Câu hỏi | Bằng chứng | Đề xuất |
|---|---|---|---|
| 1 | Layout resolution **chưa được nối** vào render pipeline. `catalog/model/design/layout::getLayout()` không được gọi ở đâu. | `grep -rn "model_design_layout" catalog/` → chỉ chính model | Rebuild: gọi trong `startup/application` hoặc `common/header`, cache theo `(route, store_id)` |
| 2 | `seo_regex` không có consumer. Không rõ format `match`/`replace` là regex hay literal, và `keyword`/`value` dùng thế nào. | Không có model catalog nào đọc bảng | Đặc tả lại: pipeline rewrite request_uri → `preg_replace(match, replace)` theo `sort_order`, kết quả map sang `key`/`value` |
| 3 | `seo_url.sort_order = -2` là sentinel gì? | `addLanguage` dùng `-2` cho keyword `language` | Định nghĩa enum: `-2` = system-generated, `0` = default, `>0` = user priority |
| 4 | `template` dùng `.html` nhưng Twig engine dùng `.twig`. File template override là HTML thuần hay Twig? | `template.php` check `.html`; `default.php` `template_extension = '.twig'` | Chọn `.twig` (nhất quán) |
| 5 | `task.addTask` dedupe theo `code` phá vỡ fan-out (backup nhiều bảng). | `addTask` gọi `deleteTaskByCode` | Thêm `unique_key` hoặc chỉ dedupe khi `code` ∈ whitelist |
| 6 | Task fail không retry. Có cần exponential backoff? | `marketplace/task.cli` không có retry | Thêm `attempts` + `next_attempt_at` |
| 7 | `statistics.addValue` không upsert. | `UPDATE ... SET value = value + ?` | Dùng `INSERT ... ON DUPLICATE KEY UPDATE` |
| 8 | `config_telephone_display` vs `config_telephone_status` — key nào đúng? | Catalog dùng `config_telephone_status` | Dùng `config_telephone_status`, xoá `config_telephone_display` |
| 9 | `config_location` vs `config_location_list` | Controller đọc `config_location`, view submit `config_location_list[]` | Dùng `config_location_list` |
| 10 | Tab labels `tab_general`... không tồn tại | View tham chiếu, language file thiếu | Bổ sung language keys |
| 11 | `user_group.sort_order` có trong `$required` nhưng bảng không có cột. | `user_permission.save` `$required['sort_order']` | Xoá hoặc thêm cột |
| 12 | `store` table không có cột SSL/scheme. SSL suy ra từ request. | `startup/setting` `$request->server['HTTPS']` | Thêm `store.ssl` hoặc `store.scheme` |
| 13 | `store.delete` dùng `error_store` cho orders/subscriptions. | `setting/store.php` | Thêm `error_order` / `error_subscription` |
| 14 | `tax_rate.geo_zone_id = 0` không bao giờ match. Có nên hỗ trợ "all zones"? | `LEFT JOIN` + `z2gz.country_id = X` | Cho phép `geo_zone_id = 0` = "áp dụng mọi nơi" (bỏ điều kiện z2gz khi 0) |
| 15 | `tax_rule.priority` không ảnh hưởng số tiền. Có nên compound? | `getRates` dùng `$value` gốc cho mọi rate | Xác nhận: priority chỉ để ordering. Nếu cần compound, tính lại `$value` sau mỗi priority group |
| 16 | `report/marketing` dùng bảng `marketing` không có trong schema dump. | `.ba/db_schema.json` thiếu `marketing`, `affiliate`, `affiliate_activity` | Bổ sung schema: `marketing(marketing_id, name, code, clicks, date_added)` |
| 17 | `report/*` dùng `config_pagination` thay vì `config_pagination_admin`. | `extension/opencart/admin/controller/report/sale_order.php:207` | Đổi sang `config_pagination_admin` |
| 18 | `order_status` chỉ guard 1/8 config key. | `localisation/order_status.php::delete` | Guard tất cả key tham chiếu |
| 19 | `subscription_status` chỉ guard 1/7 config key. | `localisation/subscription_status.php::delete` | Guard cả 7 |
| 20 | `stock_status` không guard `config_stock_status_id`. | `localisation/stock_status.php::delete` | Thêm guard |
| 21 | `language.delete` guard dùng `config_language` (legacy). | `localisation/language.php::delete` | Đổi sang `config_language_catalog` |
| 22 | `setting` table không có index. | `db_schema.json` `setting.indexes = []` | Thêm `KEY (store_id, code, key)` |
| 23 | `common/security` — không thuộc domain này nhưng ảnh hưởng cài đặt (kiểm tra `install/` tồn tại, `storage/` writable). | `admin/controller/common/security.php` | Xem artifact riêng về security |
| 24 | `design/sass` — CRUD cho Sass configs nhưng không rõ format `code`. | `admin/controller/design/sass.php` | Đặc tả riêng nếu cần |
| 25 | `tool/upgrade` — nâng cấp version, không thuộc domain. | `admin/controller/tool/upgrade.php` | Xem artifact riêng |
| 26 | Không có "clear cache" UI toàn cục. | Không có route | Thêm `tool/cache.clear` xoá `cache_engine` storage + `image/cache` + `view/html` |
| 27 | `error_display` default `1` (production không an toàn). | `system/config/default.php` | Đổi default `0` |
| 28 | `upload` MIME check dùng client header. | `tool/upload.php` | Dùng `finfo_file()` |
| 29 | `tool/backup.upload` logic đảo. | `tool/backup.php` | Sửa `!str_ends_with` |
| 30 | `task/system/notification` namespace sai. | `admin/controller/task/system/notification.php:2` | Sửa thành `Opencart\Admin\Controller\Task\System` |

---

## 17. PHỤ LỤC — Bảng dữ liệu tóm tắt

| Table | PK | Cột chính | Ghi chú |
|---|---|---|---|
| `setting` | `setting_id` | `store_id`, `code`, `key`, `value`, `serialized` | Không index |
| `store` | `store_id` | `name`, `url` | store 0 không có row |
| `language` | `language_id` | `name`, `code`, `locale`, `extension`, `status`, `sort_order` | KEY `name` |
| `currency` | `currency_id` | `title`, `code`, `symbol_left/right`, `decimal_place`, `value`, `status`, `date_modified` | |
| `country` | `country_id` | `iso_code_2/3`, `address_format_id`, `postcode_required`, `status` | |
| `country_description` | `(country_id, language_id)` | `name` | KEY `name` |
| `zone` | `zone_id` | `country_id`, `code`, `status` | |
| `zone_description` | `(zone_id, language_id)` | `name` | KEY `name` |
| `geo_zone` | `geo_zone_id` | `name`, `description` | |
| `zone_to_geo_zone` | `zone_to_geo_zone_id` | `geo_zone_id`, `country_id`, `zone_id` (0 = whole country) | |
| `order_status` | `(order_status_id, language_id)` | `name` | description-in-same-table |
| `return_status` | `(return_status_id, language_id)` | `name` | |
| `return_reason` | `(return_reason_id, language_id)` | `name` | |
| `return_action` | `(return_action_id, language_id)` | `name` | |
| `stock_status` | `(stock_status_id, language_id)` | `name` | |
| `subscription_status` | `(subscription_status_id, language_id)` | `name` | |
| `length_class` | `length_class_id` | `value` | |
| `length_class_description` | `(length_class_id, language_id)` | `title`, `unit` | |
| `weight_class` | `weight_class_id` | `value` | |
| `weight_class_description` | `(weight_class_id, language_id)` | `title`, `unit` | |
| `tax_class` | `tax_class_id` | `title`, `description` | |
| `tax_rate` | `tax_rate_id` | `geo_zone_id`, `name`, `rate`, `type` (`F`/`P`) | |
| `tax_rate_to_customer_group` | `(tax_rate_id, customer_group_id)` | — | |
| `tax_rule` | `tax_rule_id` | `tax_class_id`, `tax_rate_id`, `based`, `priority` | `based` ∈ {store,payment,shipping} |
| `user` | `user_id` | `user_group_id`, `username`, `password`, `firstname`, `lastname`, `email`, `image`, `ip`, `status`, `date_added` | |
| `user_group` | `user_group_id` | `name`, `permission` (JSON) | |
| `user_login` | `user_login_id` | `user_id`, `ip`, `user_agent`, `date_added` | |
| `user_token` | `user_token_id` | `user_id`, `code`, `type`, `date_added` | |
| `user_authorize` | `user_authorize_id` | `user_id`, `token`, `total`, `ip`, `user_agent`, `status`, `date_added`, `date_expire` | 2FA |
| `api` | `api_id` | `username`, `key`, `status`, `date_added`, `date_modified` | |
| `api_ip` | `api_ip_id` | `api_id`, `ip` | |
| `api_history` | `api_history_id` | `api_id`, `call`, `ip`, `date_added` | |
| `layout` | `layout_id` | `name` | |
| `layout_route` | `layout_route_id` | `layout_id`, `store_id`, `route` | LIKE pattern |
| `layout_module` | `layout_module_id` | `layout_id`, `code`, `position`, `sort_order` | |
| `banner` | `banner_id` | `name`, `status` | |
| `banner_image` | `banner_image_id` | `banner_id`, `language_id`, `title`, `link`, `image`, `sort_order` | |
| `seo_url` | `seo_url_id` | `store_id`, `language_id`, `key`, `value`, `keyword`, `sort_order` | 4 index |
| `seo_regex` | `seo_regex_id` | `key`, `match`, `replace`, `keyword`, `value`, `sort_order` | KEY `sort_order` |
| `translation` | `(translation_id, store_id, language_id)` | `route`, `status`, `date_added` | 3 index |
| `translation_description` | `translation_description_id` | `translation_id`, `key`, `value` | KEY `translation` |
| `template` | `template_id` | `store_id`, `route`, `code`, `status`, `date_added` | |
| `menu` | `menu_id` | `code`, `type`, `route`, `parent`, `sort_order` | `parent` = code |
| `menu_description` | `(menu_id, language_id)` | `name` | |
| `statistics` | `statistics_id` | `code`, `value` | |
| `customer_online` | `ip` | `customer_id`, `url`, `referer`, `date_added` | 1 row/IP |
| `customer_activity` | `customer_activity_id` | `customer_id`, `key`, `data`, `ip`, `date_added` | |
| `customer_search` | `customer_search_id` | `store_id`, `language_id`, `customer_id`, `keyword`, `category_id`, `sub_category`, `description`, `products`, `ip`, `date_added` | |
| `task` | `task_id` | `code`, `action`, `args` (JSON), `response`, `status` enum, `date_added`, `date_modified` | |
| `task_log` | `task_log_id` | `code`, `comment`, `status`, `date_added` | |
| `cron` | `cron_id` | `code`, `description`, `cycle`, `action`, `status`, `date_added`, `date_modified` | |
| `event` | `event_id` | `code`, `description`, `trigger`, `action`, `status`, `sort_order` | |
| `startup` | `startup_id` | `code`, `description`, `action`, `status`, `sort_order` | |
| `ssr` | `ssr_id` | `code`, `description`, `action`, `status`, `date_modified` | |
| `notification` | `notification_id` | `title`, `text`, `status`, `date_added` | `status` = read flag |
| `modification` | `modification_id` | `extension_install_id`, `name`, `code`, `version`, `author`, `link`, `xml`, `status`, `date_added` | OCMOD |
| `extension` | `extension_id` | `extension` (vendor), `type`, `code` | |
| `extension_install` | `extension_install_id` | `extension_id`, `extension_download_id`, `name`, `description`, `code`, `version`, `author`, `link`, `status`, `date_added` | |
| `extension_path` | `extension_path_id` | `extension_install_id`, `path` | KEY `path` |
| `module` | `module_id` | `name`, `code`, `setting` (JSON) | |
| `product_report` | `product_report_id` | `product_id`, `store_id`, `ip`, `country`, `date_added` | |
| `product_viewed` | `product_id` | `viewed` | aggregate |
| `marketing` | *(thiếu schema)* | `marketing_id`, `name`, `code`, `clicks`, `date_added` | cần bổ sung |

---

**Hết artifact 06.**
