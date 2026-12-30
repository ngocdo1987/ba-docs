# OpenCart 5.0.0.0 Alpha — Đặc tả nghiệp vụ tổng quan (BA Spec)

> Tài liệu này là điểm vào của bộ đặc tả. Nó mô tả kiến trúc, vòng đời request, các service lõi, mô hình dữ liệu và các quy ước chung. Các domain chi tiết nằm ở các file `01-…` đến `07-…`.
>
> **Mục tiêu:** đủ để một coding agent xây dựng lại toàn bộ business logic bằng ngôn ngữ khác mà không cần đọc mã PHP gốc.

---

## 1. Tổng quan hệ thống

OpenCart là một nền tảng thương mại điện tử đa cửa hàng (multi-store), đa ngôn ngữ, đa tiền tệ, tự xây dựng framework MVC (không dùng framework ngoài). Phiên bản phân tích: `5.0.0.0 Alpha`, nhánh `master`.

| Thuộc tính | Giá trị |
|---|---|
| Ngôn ngữ gốc | PHP 8.2+ |
| Kiến trúc | MVC + Registry/Service Locator + Event-driven + Extension |
| Số bảng DB | 159 |
| Số cột DB | 930 |
| Số controller (catalog + admin) | 397 |
| Số model | 124 |
| LOC PHP (không tính vendor) | ~147.600 |
| Template engine | Twig (admin + một phần catalog), HTML + web component (catalog 5.x) |
| DB hỗ trợ | MySQL/MariaDB (mysqli, pdo), PostgreSQL (pgsql) |
| Cache | file, apcu, mem, memcached, redis |
| Session | db, file |
| Mail | mail, smtp |

### 1.1 Hai ứng dụng tách biệt

Hệ thống có **hai front controller độc lập**, dùng chung `system/`:

| Ứng dụng | Entry point | Đối tượng | Xác thực |
|---|---|---|---|
| **Catalog** (storefront) | `index.php?route=…` (rewrite qua `.htaccess`) | Khách, khách hàng | Session customer, tùy route |
| **Admin** (back-office) | `admin/index.php?route=…` | Nhân viên | Session user + permission |
| **Installer** | `install/index.php` | Kỹ thuật viên | Không (chỉ chạy khi chưa cài) |
| **CLI** | `install/cli_install.php`, `admin` CLI routes | DevOps | Không / token |

### 1.2 Actors

| Actor | Mô tả | Quyền chính |
|---|---|---|
| **Guest** | Khách chưa đăng nhập | Xem catalog, tìm kiếm, giỏ hàng, checkout guest (nếu bật), gửi review/contact (nếu bật) |
| **Customer** | Khách đã đăng nhập | Toàn bộ guest + tài khoản, địa chỉ, wishlist, đơn hàng, download, return, subscription, GDPR |
| **Admin user** | Nhân viên back-office | Theo `user_group.permission` (route-level) |
| **Super admin** | Nhóm quyền `user_group_id = 1` | Toàn quyền, bypass permission check |
| **API client** | Hệ thống ngoài | API key + IP whitelist, route `api/*` |
| **Payment gateway** | Callback/webhook | Route callback của extension thanh toán |
| **Cron/Task runner** | Tác vụ nền | `cron` table + `task` table |
| **Extension developer** | Bên thứ ba | Đóng gói extension, OCMOD, event |

---

## 2. Kiến trúc phân tầng

```
┌─────────────────────────────────────────────────────────────┐
│ Presentation                                                │
│  Twig templates · HTML web components · JS framework        │
│  (catalog/view, admin/view, extension/*/view)               │
└───────────────────────────┬─────────────────────────────────┘
                            │ $this->load->view(route, data)
┌───────────────────────────▼─────────────────────────────────┐
│ Controller                                                  │
│  catalog/controller/*, admin/controller/*                   │
│  - đọc request, validate, gọi model, gán data cho view      │
│  - trả về Action (redirect/chain) hoặc setOutput            │
└───────────────────────────┬─────────────────────────────────┘
                            │ $this->load->model(route) → Proxy
┌───────────────────────────▼─────────────────────────────────┐
│ Model                                                       │
│  catalog/model/*, admin/model/*                             │
│  - toàn bộ business logic + SQL                             │
│  - mỗi public method được bọc bởi Proxy → event before/after│
└───────────────────────────┬─────────────────────────────────┘
                            │ $this->db->query(sql)
┌───────────────────────────▼─────────────────────────────────┐
│ Library / Engine                                            │
│  system/library: DB, Session, Cache, Template, Language,    │
│  Url, Document, Response, Request, Mail, Image, Log, Curl   │
│  system/library/cart: Cart, Customer, User, Currency, Tax,  │
│  Weight, Length                                             │
│  system/engine: Registry, Loader, Action, Event, Proxy,     │
│  Factory, Autoloader, Config, Controller, Model             │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│ Data                                                        │
│  MySQL/PostgreSQL · 159 tables · prefix oc_                 │
└─────────────────────────────────────────────────────────────┘
```

### 2.1 Nguyên tắc thiết kế cốt lõi

1. **Registry là service locator toàn cục.** Mọi service (`db`, `config`, `session`, `customer`, `cart`, `tax`, `currency`, `request`, `response`, `url`, `document`, `language`, `load`, `event`, `cache`, `log`, `weight`, `length`) được đăng ký một lần trong `system/framework.php` và truy cập qua magic `__get`.
2. **Model là nơi chứa business logic.** Controller mỏng, model dày. Không có service layer riêng.
3. **Proxy bọc model để phát event.** Mỗi lần gọi `$this->model_x->method()` thực chất đi qua `Proxy::__call()` → trigger `model/<route>/before` → gọi method thật → trigger `model/<route>/after`.
4. **Action là đơn vị thực thi.** Route `folder/file.method` được đóng gói thành `Action`; dispatch loop cho phép controller trả về `Action` khác để chuyển hướng luồng (không cần HTTP redirect).
5. **Extension can thiệp qua event, không sửa lõi.** Event trigger dạng `controller/<route>/before|after`, `model/<route>/before|after`, `view/<route>/before|after`, `language/<route>/before|after`, `config/<route>/before|after`.
6. **Multi-store bằng `store_id`.** Mọi bảng nghiệp vụ có `store_id`; mọi query storefront lọc `store_id = config_store_id`.
7. **Multi-language bằng `language_id`.** Bảng `*_description` có PK `(entity_id, language_id)`.

---

## 3. Vòng đời request

### 3.1 Bootstrap

```mermaid
sequenceDiagram
    participant B as Browser
    participant IDX as index.php / admin/index.php
    participant ST as system/startup.php
    participant FW as system/framework.php
    participant REG as Registry
    participant PA as Pre-actions
    participant CT as Controller
    participant MD as Model
    participant TPL as Template
    participant RES as Response

    B->>IDX: GET /index.php?route=product/product&product_id=42
    IDX->>IDX: define VERSION, require config.php
    IDX->>ST: require startup.php
    ST->>ST: error_reporting, PHP>=8.2 check, HTTPS detect, IP detect
    ST->>ST: require autoloader, config, helper/general
    IDX->>FW: require framework.php
    FW->>REG: new Autoloader → register namespaces
    FW->>REG: new Config → load default + catalog/admin
    FW->>REG: new Log, Event, Factory, Loader, Request, Response, DB, Session, Cache, Template, Language, Url, Document
    FW->>FW: set_error_handler / set_exception_handler
    FW->>FW: register action_event từ config
    FW->>PA: chạy action_pre_action tuần tự
    PA-->>FW: nếu trả về Action → dừng chuỗi, dùng Action đó
    PA-->>FW: nếu trả về Exception → dùng action_error
    FW->>FW: route = request.get.route ?? config.action_default
    FW->>FW: chặn route chứa "._" (magic method)
    FW->>FW: trigger controller/<route>/before
    FW->>CT: Action(route).execute(registry, args)
    CT->>MD: $this->load->model(...) → Proxy
    CT->>MD: gọi method nghiệp vụ
    MD-->>CT: data
    CT->>TPL: $this->load->view(route, data)
    TPL-->>CT: HTML
    CT-->>FW: setOutput(HTML) hoặc trả Action
    FW->>FW: trigger controller/<route>/after
    FW->>RES: output() → headers + (gzip) + echo
    RES-->>B: HTTP response
```

### 3.2 Dispatch loop (điểm rất quan trọng khi rebuild)

`system/framework.php` chạy:

```
action = Action(route)
while (action) {
    output = action.execute(registry, args)
    action = ''
    if (output instanceof Action)  action = output     // chain
    if (output instanceof Exception) action = errorAction // fallback
}
```

Hệ quả nghiệp vụ:
- Một controller có thể **trả về `Action`** để chuyển sang controller khác mà không phát HTTP redirect (ví dụ: pre-action `startup/maintenance` trả về `common/maintenance`).
- Nếu controller trả về `Exception`, framework chạy `action_error` (`error/exception`).
- Route chứa `._` bị chặn để không gọi được method private/magic qua URL.

### 3.3 Pre-action (catalog) — thứ tự bắt buộc

| # | Route | Nhiệm vụ | File |
|---|---|---|---|
| 1 | `startup/setting` | Nạp toàn bộ `setting` vào config, xác định store, theme, language mặc định | `catalog/controller/startup/setting.php` |
| 2 | `startup/language` | Xác định ngôn ngữ (URL → session → cookie → browser → default), nạp file ngôn ngữ | `startup/language.php` |
| 3 | `startup/session` | Khởi động session, set cookie, GC | `startup/session.php` |
| 4 | `startup/customer` | Khôi phục customer từ session, cập nhật IP/language, merge cart | `startup/customer.php` |
| 5 | `startup/currency` | Xác định tiền tệ (session → cookie → geo → default) | `startup/currency.php` |
| 6 | `startup/tax` | Nạp tax rate theo địa chỉ store/payment/shipping + customer group | `startup/tax.php` |
| 7 | `startup/application` | Kiểm tra bảo trì, SSL, SEO URL rewrite | `startup/application.php` |
| 8 | `startup/extension` | Nạp các extension đang bật (payment/shipping/total/module/feed…) | `startup/extension.php` |
| 9 | `startup/startup` | Chạy các startup động từ bảng `startup` | `startup/startup.php` |
| 10 | `startup/error` | Đăng ký error handler cho storefront | `startup/error.php` |
| 11 | `startup/event` | Nạp event động từ bảng `event` | `startup/event.php` |
| 12 | `startup/maintenance` | Nếu store đang bảo trì → trả `Action('common/maintenance')` | `startup/maintenance.php` |
| 13 | `startup/authorize` | Kiểm tra 2FA/authorize cho customer | `startup/authorize.php` |

Admin pre-actions: `setting → session → language → application → extension → startup → error → event → cli → task → login → authorize → permission`.

---

## 4. Các service lõi (hợp đồng nghiệp vụ)

### 4.1 Registry

- `set(key, object)`, `get(key)`, `has(key)`, `unset(key)`.
- `Controller`/`Model` expose qua `__get`; nếu key không tồn tại → ném exception `Error: Could not call registry key <key>!`.

### 4.2 Loader

| Method | Hợp đồng |
|---|---|
| `controller(route, ...args)` | Sanitize route (`[^a-zA-Z0-9_\/\.]`), tách `controller.method`, chặn method bắt đầu `__`, cache instance theo `fallback_controller_<route>`, trigger `controller/<route>/before|after`, trả output hoặc `Exception`. |
| `model(route)` | Sanitize (`[^a-zA-Z0-9_\/]`), cache instance `fallback_model_<route>`, tạo `Proxy` bọc tất cả public method (trừ `__*`), đăng ký `model_<route>` trong registry. |
| `view(route, data, code)` | Sanitize, trigger `view/<route>/before` (có thể override output), render template, trigger `view/<route>/after`. |
| `language(route, prefix, code)` | Sanitize, trigger `language/<route>/before`, load file ngôn ngữ, trigger `after`. |
| `library(route, ...args)` | Sanitize, cache instance `library_<route>`, khởi tạo qua Factory. |
| `config(route)` | Load file config, trigger `config/<route>/before|after`. |
| `helper(route)` | Include file helper; hỗ trợ `extension/<code>/...`. |

### 4.3 Factory — quy tắc ánh xạ route → class

```
class = 'Opencart\\' + APPLICATION + '\\Controller\\' + ucwords(route, '_/')  // '_' và '/' bị bỏ, chữ hoa đầu từ
```

Ví dụ: `product/product` → `Opencart\Catalog\Controller\Product\Product`; `checkout/cart.add` → `Opencart\Catalog\Controller\Checkout\Cart::add`.

Model tương tự với `\Model\`; Library với `Opencart\System\Library\`.

**Autoloader** (`system/engine/autoloader.php`) chuyển namespace → đường dẫn file bằng cách snake_case hoá từng segment:

```
Opencart\Catalog\Controller\Product\Product
  → catalog/controller/product/product.php

Opencart\Admin\Controller\Catalog\Product
  → admin/controller/catalog/product.php
```

Quy tắc: `preg_replace('~([a-z])([A-Z]|[0-9])~', '\1_\2', segment)` + `strtolower`. Đây là lý do **tên thư mục và namespace phải khớp nhau** — xem defect 23e trong `08-rebuild-guide.md`.

### 4.4 Event

- `register(trigger, Action, priority)` — chèn và sắp xếp theo priority tăng dần.
- `trigger(event, args)` — so khớp trigger bằng regex: `*` → `.*`, `?` → `.`; gọi action với `args` (truyền tham chiếu).
- `unregister(trigger, route)`, `clear(trigger)`.
- Trigger chuẩn: `controller/<route>/before|after`, `model/<route>/before|after`, `view/<route>/before|after`, `language/<route>/before|after`, `config/<route>/before|after`.

### 4.5 Customer (system/library/cart/customer.php)

| Thuộc tính | Ý nghĩa |
|---|---|
| `customer_id` | 0 = guest |
| `firstname`, `lastname`, `email`, `telephone` | Hồ sơ |
| `customer_group_id` | Nhóm giá/tax/reward |
| `newsletter`, `safe`, `commenter` | Cờ hành vi |

Hành vi:
- Khởi tạo: nếu `session.data.customer_id` tồn tại → load customer `status = 1`; nếu không còn → `logout()`. Cập nhật `language_id` + `ip`.
- `login(email, password, override=false)`:
  - Tìm `LCASE(email) = lower(email) AND status = 1`.
  - `password_verify()` (bcrypt/argon của PHP); fallback legacy: `sha1(salt . sha1(salt . sha1(password)))` và `md5(password)` → rehash sang `PASSWORD_DEFAULT`.
  - Set `session.data.customer_id`, cập nhật language + IP.
  - Trả `false` nếu không khớp.
- `logout()`: xóa session key, reset thuộc tính.
- `getAddressId()`: địa chỉ `default = 1`.
- `getBalance()`: `SUM(customer_transaction.amount)`.
- `getRewardPoints()`: `SUM(customer_reward.points)` — **lưu ý: bảng `customer_reward` không tồn tại trong schema 5.x**, đây là lỗi/legacy cần xử lý khi rebuild (xem Open Questions).

### 4.6 User (admin)

- `login(username, password)`: `username` + `status = 1`, cùng cơ chế hash/legacy như customer.
- `hasPermission(key, value)`: `in_array(value, permission[key])`.
- Permission JSON: `{"access": ["route/..."], "modify": ["route/..."]}`.

### 4.7 Cart (system/library/cart/cart.php)

Mô hình: **DB-backed**, bảng `cart`, khóa theo `(store_id, customer_id, session_id)`.

- Constructor:
  1. Xóa cart guest (`customer_id = 0`) cũ hơn `session_expire` giây.
  2. Nếu customer đã đăng nhập: đồng bộ `session_id` của các dòng cũ và gán `customer_id` cho các dòng guest cùng session → **merge cart guest vào customer**.
  3. Nạp `getProducts()`.
- `add(product_id, quantity, option, subscription_plan_id, override)`:
  - Nếu chưa có dòng cùng `(product_id, subscription_plan_id, option JSON)` → INSERT.
  - Nếu có → `quantity += quantity`.
  - Trả `cart_id`.
- `update(cart_id, quantity)`, `remove(cart_id)`, `clear()` — đều lọc theo store/customer/session.
- `getProducts()` — tính toán chi tiết:
  - Join `product_to_store` + `product` + `product_description`; điều kiện `date_available <= NOW()`, `status = 1`, đúng store + language.
  - Nếu product không còn hợp lệ hoặc `quantity <= 0` → `remove(cart_id)`.
  - `variant` JSON merge vào `option`.
  - Với từng option: `select`/`radio` lấy 1 value; `checkbox` lấy mảng; `text/textarea/file/date/datetime/time` lưu value thô. Cộng dồn `option_price`, `option_points`, `option_weight`; kiểm tra `subtract` + `quantity` → `stock_status`.
  - `product_total` = tổng quantity của cùng `product_id` (mọi dòng khác option).
  - `price = product.price + option_price`.
  - Nếu có subscription plan hợp lệ → `price = plan.price` hoặc `plan.trial_price` nếu `trial_status`.
  - Product discount: chọn dòng `product_discount` theo `customer_group_id`, `quantity <= product_total`, trong khoảng `date_start/date_end`, ORDER BY `quantity DESC, priority ASC, price ASC LIMIT 1`.
    - type `F` → `price = discount.price + option_price`
    - type `P` → `price -= price * discount.price / 100`
    - type `S` → `price -= discount.price`
  - Stock: `product.quantity < product_total` → `stock_status = false`.
  - Minimum: `product.minimum > product_total` → `minimum_status = false`.
  - Reward points: `product_reward.points` theo customer group.
  - Downloads: join `product_to_download`.
  - Kết quả mỗi dòng: `cart_id, option[], subscription[], download[], quantity, minimum_status, stock, stock_status, price, total = price*qty, reward = reward*qty, points, weight = (product.weight + option_weight)*qty` + toàn bộ cột product.
  - `override` JSON (dùng cho order editor/subscription) ghi đè từng key.
- `getWeight()`: chỉ tính sản phẩm `shipping = 1`, convert về `config_weight_class_id`.
- `getSubTotal()`: `SUM(total)`.
- `getTaxes()`: với từng sản phẩm có `tax_class_id`, lấy `tax->getRates(price, tax_class_id)`; nếu rate type `P` nhân với quantity, nếu `F` nhân 1; cộng dồn theo `tax_rate_id`.
- `getTotal()`: `SUM(tax->calculate(price, tax_class_id, config_tax) * quantity)`.
- `countProducts()`, `hasProducts()`, `hasSubscription()`, `hasStock()`, `hasMinimum()`, `hasShipping()`, `hasDownload()`.

### 4.8 Currency

- Nạp toàn bộ bảng `currency` vào memory.
- `format(number, currency, value=0, format=true)`:
  - Nếu `value = 0` → dùng `currency.value`.
  - `number = round(number, decimal_place)`; `amount = number * value`.
  - Nếu `format = false` → trả `amount`.
  - Chuỗi: `symbol_left + number_format(amount, decimal_place, decimal_point, thousand_point) + symbol_right`.
- `convert(value, from, to)`: `value * (to.value / from.value)`; nếu code không tồn tại → hệ số 1.
- `getId`, `getSymbolLeft/Right`, `getDecimalPlace`, `getValue`, `has`.

### 4.9 Tax

- `setStoreAddress(country_id, zone_id)`, `setPaymentAddress(...)`, `setShippingAddress(...)`:
  - Query `tax_rule` (`based = store|payment|shipping`) JOIN `tax_rate` JOIN `tax_rate_to_customer_group` (`customer_group_id = config_customer_group_id`) JOIN `zone_to_geo_zone` (`country_id = ?` AND (`zone_id = 0` OR `zone_id = ?`)), ORDER BY `priority ASC`.
  - Lưu vào `tax_rates[tax_class_id][tax_rate_id]`.
- `getRates(value, tax_class_id)`: với mỗi rate, `F` → `amount += rate`; `P` → `amount += value/100*rate`. Trả map `tax_rate_id → {tax_rate_id, name, rate, type, amount}`.
- `calculate(value, tax_class_id, calculate=true)`: nếu có tax class và `calculate` → `value + SUM(amount)`; ngược lại trả `value`.
- `getTax(value, tax_class_id)`: chỉ trả `SUM(amount)`.
- `clear()`: reset cache.

### 4.10 Weight / Length

- Nạp `weight_class` / `length_class` + description theo `config_language_id`.
- `convert(value, from, to)`: nếu `from == to` trả nguyên; ngược lại `value * (to.value / from.value)`.
- `format(value, class_id, decimal_point, thousand_point)`: `number_format(value, 2, …) + unit`.
- `getUnit(class_id)`.

### 4.11 DB

- Adapter pattern: `mysqli`, `pdo`, `pgsql`.
- `query(sql)` trả object `{row, rows, num_rows}`.
- `escape(value)`, `countAffected()`, `getLastId()`, `isConnected()`.
- **Không có prepared statement** — toàn bộ query dùng string concatenation + `escape()`. Khi rebuild nên dùng parameterized query.

### 4.12 Session

- Adapter `db` hoặc `file`.
- `start(session_id)`: nếu rỗng → sinh `substr(bin2hex(random_bytes(26)), 0, 26)`; validate regex `/^[a-zA-Z0-9,\-]{22,52}$/`.
- `close()` ghi data, `destroy()` xóa, `gc()` dọn session hết hạn.
- Cookie: `session_name` (mặc định `OCSESSID`), `expires=0`, `path`, `domain`, `secure = HTTPS`, `httponly=false`, `SameSite`.
- `session_expire` mặc định 86400s; GC probability `session_probability / session_divisor`.

### 4.13 Template

- Adapter `twig` (mặc định) hoặc legacy.
- `addPath(namespace, directory)`, `render(filename, data, code)`.
- Override resolution: extension/theme có thể ghi đè template qua event `view/*/before` hoặc `template` table.

### 4.14 Language

- `load(filename, prefix, code)`: chọn file theo `code`, hỗ trợ namespace path (extension override), cache theo `(code, filename)`, merge vào `data`.
- `get(key)` trả `key` nếu không có (không ném lỗi).
- `all(prefix)` trả toàn bộ hoặc theo prefix.
- Prefix: key được đổi thành `<prefix>_<key>`.

### 4.15 Url

- `link(route, args, js=false)`: `base + 'index.php?route=' + route + '&' + http_build_query(args)`.
- Chạy qua tất cả `rewrite` đã đăng ký (SEO URL).
- `js=false` → escape `&` thành `&amp;`; `js=true` → giữ nguyên.
- `%3F` được chuyển lại thành `?`.

### 4.16 Document

- `setTitle/getTitle`, `setDescription/getDescription`, `setKeywords/getKeywords`.
- `addLink`, `addStyle`, `addScript` (có position), `addMeta`.
- Dùng để render `<head>`.

### 4.17 Response

- `addHeader`, `getHeaders`, `redirect(url, status=302)` (exit ngay), `setCompression(level)`, `setOutput`, `getOutput`, `output()`.
- `output()`: nếu level > 0 và client hỗ trợ gzip/x-gzip và zlib bật → `gzencode`; gửi headers nếu chưa gửi; `echo`.

### 4.18 Request

- `get`, `post`, `cookie`, `files`, `server` — tất cả được `clean()`.
- `clean()`: đệ quy, `trim(htmlspecialchars(value, ENT_COMPAT, 'UTF-8'))`.
- `get(key, type)` / `post(key, type)` ép kiểu `string|int|float|bool|array`.

### 4.19 Cache

- Adapter `file`, `apcu`, `mem`, `memcached`, `redis`.
- `get(key)`, `set(key, value, expire=0)`, `delete(key)`.
- `cache_expire` mặc định 3600s.

### 4.20 Helper functions (system/helper/general.php)

| Hàm | Hành vi |
|---|---|
| `oc_token(length=32)` | `substr(bin2hex(random_bytes(length)), 0, length)` |
| `oc_get_ip()` | Ưu tiên header: `HTTP_CF_CONNECTING_IP`, `HTTP_X_FORWARDED_FOR`, `HTTP_X_REAL_IP`, `HTTP_X_CLIENT_IP`, `HTTP_CLIENT_IP`, `HTTP_X_CLUSTER_CLIENT_IP`; lấy IP đầu tiên trước dấu phẩy; fallback `REMOTE_ADDR` |
| `oc_strlen` | `mb_strlen` |
| `oc_strpos` / `oc_strrpos` | `mb_strpos` / `mb_strrpos` |
| `oc_substr` | `mb_substr` |
| `oc_strtoupper` / `oc_strtolower` | `mb_strtoupper` / `mb_strtolower` |
| `oc_file_read/write/delete` | I/O file |
| `oc_directory_read/create/delete` | I/O thư mục |
| `oc_validate_length(s, min, max)` | `min <= mb_strlen(trim(s)) <= max` |
| `oc_validate_email(email)` | Độ dài ≤ 96, có `@`, IDN → ASCII, `FILTER_VALIDATE_EMAIL` |
| `oc_validate_regex(s, pattern)` | `FILTER_VALIDATE_REGEXP` |
| `oc_validate_ip(ip)` | `FILTER_VALIDATE_IP` |
| `oc_validate_filename(f)` | Không chứa ký tự ngoài `[a-zA-Z\p{Cyrillic}0-9.\-_]` |
| `oc_validate_url(url)` | `FILTER_VALIDATE_URL` |
| `oc_validate_path(keyword)` | Không chứa ký tự ngoài `[\p{Latin}\p{Cyrillic}\p{Greek}0-9/\-_]` |

---

## 5. Mô hình dữ liệu (159 bảng)

### 5.1 Nhóm bảng

| Nhóm | Bảng |
|---|---|
| **Catalog** | `product`, `product_description`, `product_to_store`, `product_to_category`, `product_to_layout`, `product_to_download`, `product_to_tag`, `product_attribute`, `product_code`, `product_discount`, `product_filter`, `product_image`, `product_option`, `product_option_value`, `product_related`, `product_report`, `product_subscription`, `product_viewed` |
| **Category** | `category`, `category_description`, `category_filter`, `category_path`, `category_to_layout`, `category_to_store` |
| **Attribute/Filter/Option** | `attribute`, `attribute_description`, `attribute_group`, `attribute_group_description`, `filter`, `filter_description`, `filter_group`, `filter_group_description`, `option`, `option_description`, `option_value`, `option_value_description` |
| **Manufacturer** | `manufacturer`, `manufacturer_description`, `manufacturer_to_layout`, `manufacturer_to_store` |
| **CMS** | `article`, `article_comment`, `article_description`, `article_rating`, `article_to_layout`, `article_to_store`, `article_to_tag`, `topic`, `topic_description`, `topic_to_layout`, `topic_to_store` |
| **Information** | `information`, `information_description`, `information_to_layout`, `information_to_store` |
| **Cart** | `cart` |
| **Order** | `order`, `order_history`, `order_option`, `order_product`, `order_subscription`, `order_status`, `order_total` |
| **Subscription** | `subscription`, `subscription_history`, `subscription_log`, `subscription_option`, `subscription_product`, `subscription_plan`, `subscription_plan_description`, `subscription_status` |
| **Return** | `return`, `return_action`, `return_history`, `return_reason`, `return_status` |
| **Customer** | `customer`, `customer_activity`, `customer_approval`, `customer_authorize`, `customer_group`, `customer_group_description`, `customer_history`, `customer_login`, `customer_ip`, `customer_online`, `customer_token`, `customer_transaction`, `customer_search`, `customer_wishlist`, `address`, `address_format` |
| **Marketing** | `coupon`, `coupon_category`, `coupon_history`, `coupon_product`, `marketing` (nếu có), `contact` (nếu có), `gdpr` |
| **Localisation** | `country`, `country_description`, `zone`, `zone_description`, `geo_zone`, `zone_to_geo_zone`, `currency`, `language`, `length_class`, `length_class_description`, `weight_class`, `weight_class_description`, `stock_status`, `order_status`, `return_status`, `return_reason`, `return_action`, `subscription_status`, `tax_class`, `tax_rate`, `tax_rate_to_customer_group`, `tax_rule` |
| **Design** | `layout`, `layout_module`, `layout_route`, `banner`, `banner_image`, `seo_url`, `seo_regex`, `translation`, `translation_description`, `template`, `menu`, `menu_description` |
| **Extension** | `extension`, `extension_install`, `extension_path`, `modification`, `module`, `event`, `startup`, `ssr`, `task`, `task_log`, `cron`, `notification` |
| **Setting** | `setting`, `store` |
| **User/API** | `user`, `user_authorize`, `user_group`, `user_login`, `user_token`, `api`, `api_ip`, `api_history` |
| **System** | `session`, `upload`, `statistics`, `download`, `download_description`, `download_report` |

### 5.2 Quy ước chung

- Khóa chính: `int(11) AUTO_INCREMENT`, tên `<entity>_id`.
- Bảng description: PK `(entity_id, language_id)`.
- Bảng `*_to_store`: PK `(entity_id, store_id)`.
- Bảng `*_to_layout`: PK `(entity_id, store_id)`.
- `date_added`, `date_modified`: `datetime`.
- Tiền: `decimal(15,4)`; tỷ giá: `decimal(15,8)`.
- Trạng thái: `tinyint(1)` hoặc bảng `*_status`.
- `setting.value`: `mediumtext`, có cờ `serialized` để biết có `json_decode`/`unserialize` hay không.
- `cart.option`, `cart.override`, `product.variant`, `product.override`: JSON text.
- `user_group.permission`: JSON `{"access": [...], "modify": [...]}`.

### 5.3 Quan hệ chính

```mermaid
erDiagram
    CUSTOMER ||--o{ ADDRESS : has
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ CUSTOMER_TRANSACTION : ledger
    CUSTOMER ||--o{ CUSTOMER_WISHLIST : saves
    CUSTOMER }o--|| CUSTOMER_GROUP : belongs
    ORDER ||--o{ ORDER_PRODUCT : contains
    ORDER ||--o{ ORDER_OPTION : contains
    ORDER ||--o{ ORDER_TOTAL : totals
    ORDER ||--o{ ORDER_HISTORY : history
    ORDER ||--o{ ORDER_SUBSCRIPTION : subscriptions
    ORDER }o--|| ORDER_STATUS : status
    ORDER }o--|| CURRENCY : currency
    ORDER }o--|| LANGUAGE : language
    ORDER }o--|| STORE : store
    PRODUCT ||--o{ PRODUCT_DESCRIPTION : i18n
    PRODUCT ||--o{ PRODUCT_OPTION : has
    PRODUCT_OPTION ||--o{ PRODUCT_OPTION_VALUE : values
    PRODUCT ||--o{ PRODUCT_DISCOUNT : tiers
    PRODUCT ||--o{ PRODUCT_IMAGE : images
    PRODUCT ||--o{ PRODUCT_TO_CATEGORY : categories
    PRODUCT ||--o{ PRODUCT_TO_STORE : stores
    PRODUCT ||--o{ PRODUCT_RELATED : related
    PRODUCT ||--o{ PRODUCT_SUBSCRIPTION : plans
    PRODUCT }o--|| MANUFACTURER : brand
    PRODUCT }o--|| TAX_CLASS : tax
    PRODUCT }o--|| WEIGHT_CLASS : weight
    PRODUCT }o--|| LENGTH_CLASS : length
    PRODUCT }o--|| STOCK_STATUS : stock
    CATEGORY ||--o{ CATEGORY_PATH : tree
    CATEGORY ||--o{ PRODUCT_TO_CATEGORY : products
    SUBSCRIPTION ||--o{ SUBSCRIPTION_PRODUCT : items
    SUBSCRIPTION ||--o{ SUBSCRIPTION_HISTORY : history
    SUBSCRIPTION }o--|| SUBSCRIPTION_PLAN : plan
    SUBSCRIPTION }o--|| SUBSCRIPTION_STATUS : status
    RETURN ||--o{ RETURN_HISTORY : history
    RETURN }o--|| RETURN_STATUS : status
    COUPON ||--o{ COUPON_HISTORY : usage
    COUPON ||--o{ COUPON_PRODUCT : products
    COUPON ||--o{ COUPON_CATEGORY : categories
    TAX_CLASS ||--o{ TAX_RULE : rules
    TAX_RULE }o--|| TAX_RATE : rate
    TAX_RATE }o--|| GEO_ZONE : zone
    GEO_ZONE ||--o{ ZONE_TO_GEO_ZONE : zones
    LAYOUT ||--o{ LAYOUT_MODULE : modules
    LAYOUT ||--o{ LAYOUT_ROUTE : routes
    USER }o--|| USER_GROUP : group
    EXTENSION ||--o{ EXTENSION_INSTALL : installs
    EXTENSION_INSTALL ||--o{ EXTENSION_PATH : paths
```

---

## 6. Multi-store, multi-language, multi-currency

### 6.1 Multi-store

- Bảng `store`: `store_id`, `name`, `url`.
- `store_id = 0` là store mặc định.
- `startup/setting` xác định store hiện tại từ `config_store_id` (dựa trên host/URL) và nạp `setting` theo `store_id`.
- Mọi entity hiển thị storefront phải có dòng trong `*_to_store` tương ứng.
- `setting` có `store_id`: giá trị của store override giá trị global (`store_id = 0`).

### 6.2 Multi-language

- Bảng `language`: `language_id`, `name`, `code`, `locale`, `extension`, `status`, `sort_order`.
- `startup/language` xác định theo thứ tự: URL path (`/en-gb/…`) → `session.data.language` → cookie `language` → `Accept-Language` → `config_language`.
- Bảng `*_description` chứa bản dịch; fallback về language mặc định nếu thiếu.
- `translation` + `translation_description`: override text theo `route` + `key` + language + store.

### 6.3 Multi-currency

- Bảng `currency`: `code`, `symbol_left`, `symbol_right`, `decimal_place`, `value` (tỷ giá so với base), `status`.
- `startup/currency` xác định theo: `session.data.currency` → cookie `currency` → geo-IP → `config_currency`.
- `value` là hệ số nhân từ base currency. `convert(value, from, to) = value * (to.value / from.value)`.

---

## 7. Bảo mật

| Cơ chế | Chi tiết |
|---|---|
| **Password** | `password_hash(PASSWORD_DEFAULT)`; verify `password_verify`; legacy `sha1(salt.sha1(salt.sha1(pwd)))` và `md5` được chấp nhận và rehash |
| **Session** | ID 26 ký tự hex, regex `/^[a-zA-Z0-9,\-]{22,52}$/`, cookie `SameSite`, `HttpOnly=false` (cần lưu ý khi rebuild) |
| **CSRF** | Không có CSRF token toàn cục; dựa vào `SameSite` + kiểm tra method; một số form dùng token riêng |
| **SQL injection** | `$this->db->escape()` + ép kiểu `(int)`; **không dùng prepared statement** |
| **XSS** | `Request::clean()` dùng `htmlspecialchars`; template Twig auto-escape; một số chỗ dùng `|raw` |
| **File upload** | Whitelist extension + MIME + `upload_max_size`; `oc_validate_filename` |
| **Path traversal** | `oc_validate_path`, kiểm tra `realpath` trong download |
| **Admin permission** | Route-level `access`/`modify`; `startup/permission` chặn |
| **API** | `api.username` + `api.key` + IP whitelist; `api_history` ghi log |
| **2FA/Authorize** | `customer_authorize` / `user_authorize`: token, expiry, IP, user-agent, status |
| **Rate limit** | `customer_login` đếm số lần fail theo email+IP; ngưỡng cấu hình |
| **GDPR** | `gdpr` table: yêu cầu export/erase, token xác nhận qua email |

---

## 8. Yêu cầu phi chức năng (suy ra từ code)

| Yêu cầu | Chi tiết |
|---|---|
| **Hiệu năng** | Cache file/redis cho setting, SEO URL, category path; session DB; query N+1 ở nhiều nơi (cần cải thiện khi rebuild) |
| **Khả năng mở rộng** | Extension + event + OCMOD; không sửa lõi |
| **Đa ngôn ngữ** | Mọi text hiển thị phải qua `language->get()`; DB description theo language |
| **Đa tiền tệ** | Mọi giá phải qua `currency->format()`; lưu giá gốc theo base currency |
| **Đa cửa hàng** | Mọi query storefront lọc `store_id`; setting theo store |
| **Audit** | `customer_activity`, `customer_login`, `customer_ip`, `user_login`, `api_history`, `order_history`, `return_history`, `subscription_history`, `task_log` |
| **Logging** | `system/storage/logs/error.log`; `Log::write()` |
| **Backup** | `tool/backup`: dump table, nén, restore |
| **Cron** | `cron` table + `task` table; chạy qua CLI hoặc HTTP cron |
| **SEO** | `seo_url` + `seo_regex`; rewrite URL; meta title/description/keyword; breadcrumb; schema.org |
| **Accessibility/i18n** | Locale theo language; định dạng số/ngày theo language |

---

## 9. Quy ước đặt tên & ánh xạ khi rebuild

| Khái niệm OpenCart | Ý nghĩa | Gợi ý ánh xạ |
|---|---|---|
| `route` | `folder/file.method` | Route/Controller action |
| `Action` | Đơn vị thực thi route | Command/Handler |
| `Registry` | Service locator | DI Container |
| `Loader` | Factory + cache instance | Service provider |
| `Proxy` | Bọc model để phát event | Decorator/Proxy + middleware |
| `Model` | Business logic + SQL | Repository + Service |
| `Controller` | HTTP handler | Controller/Handler |
| `View` | Template | Template engine |
| `Language` | i18n key-value | i18n resource |
| `Setting` | Key-value config theo store | Config table/cache |
| `Extension` | Plugin đóng gói | Plugin/Module |
| `Event` | Hook theo trigger | Event bus |
| `OCMOD` | XML patch file lõi | Patch system (khuyến nghị bỏ khi rebuild) |
| `Cart` (DB) | Giỏ hàng persist | Cart table/Redis |
| `Order total` | Pipeline tính tổng | Pricing pipeline |
| `Tax rule` | Quy tắc thuế | Tax strategy |

---

## 10. Câu hỏi mở / điểm cần quyết định khi rebuild

1. **`customer_reward` không tồn tại** trong schema 5.x nhưng `Customer::getRewardPoints()` vẫn query bảng này. Cần xác nhận: bỏ reward points hay thêm bảng.
2. **Không có CSRF token toàn cục** — khi rebuild nên thêm.
3. **Không dùng prepared statement** — khi rebuild nên dùng parameterized query.
4. **`HttpOnly=false`** cho session cookie — nên đổi thành `true`.
5. **`Request::clean()` dùng `htmlspecialchars`** — có thể double-escape khi lưu DB; cần quyết định chiến lược escape (escape on output).
6. **`getProducts()` gọi DB trong vòng lặp** (N+1) — nên batch khi rebuild.
7. **`cart.override`** cho phép ghi đè giá — cần kiểm soát quyền.
8. **Hai công nghệ UI song song** (Twig + web component) — cần chọn một khi rebuild.
9. **`product.variant` / `master_id`** — mô hình biến thể mới, cần đặc tả riêng (xem `01-catalog.md`).
10. **`subscription`** là domain mới, chưa có nhiều test — cần đặc tả kỹ (xem `04-order-payment-shipping.md`).

---

## 11. Bản đồ tài liệu

| File | Nội dung |
|---|---|
| `00-overview.md` | Tài liệu này — kiến trúc, vòng đời request, service lõi, data model, NFR |
| `01-catalog.md` | Catalog storefront: product, category, search, manufacturer, review, CMS, SEO, layout |
| `02-customer.md` | Customer & account: đăng ký, đăng nhập, địa chỉ, wishlist, order history, download, return, GDPR, 2FA |
| `03-cart-checkout.md` | Cart & checkout: giỏ hàng, coupon, shipping/payment method, confirm, đặt hàng |
| `04-order-payment-shipping.md` | Order lifecycle, payment, shipping, tax, totals, subscription, email |
| `05-admin-catalog-sales.md` | Admin: product/category CRUD, order management, customer management, marketing |
| `05b-admin-cms-mail.md` | Admin CMS (article/topic/comment/antispam/tag) + toàn bộ email admin |
| `06-admin-settings-design.md` | Admin: settings, localisation, users/permissions, design/layout, reports, maintenance |
| `07-extension-framework.md` | Extension, event, OCMOD, marketplace, installer, cache/session/template/mail/image |
| `diagrams-index.md` | Danh mục 70 sơ đồ: ID, loại, vị trí, mô tả, tra cứu theo tình huống |
| `db_schema.json` | Schema máy đọc được của 159 bảng / 930 cột |
| `CONTEXT.md` | Context chia sẻ cho các agent phân tích |
