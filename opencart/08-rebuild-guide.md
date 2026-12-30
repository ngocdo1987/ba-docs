# Hướng dẫn rebuild OpenCart 5.0.0.0 Alpha sang ngôn ngữ khác

> Tài liệu này dành cho coding agent/team sẽ xây dựng lại hệ thống. Nó tổng hợp quyết định phạm vi, kiến trúc đích, thứ tự triển khai, ánh xạ dữ liệu, các quy tắc nghiệp vụ bắt buộc và danh sách defect phải xử lý.
>
> Đọc kèm: `00-overview.md` (kiến trúc), `01…07` (domain), `db_schema.json` (schema máy đọc).

---

## 1. Quyết định phạm vi (scope) — ĐỌC TRƯỚC KHI CODE

Bản `5.0.0.0 Alpha` **không phải** một hệ thống hoàn chỉnh. Nó là một cuộc refactor đang diễn ra. Commit `61f7249729` ghi rõ:

> "removed rewards, marketing, affliate feature. these can be added back at a later stage but also at the moment i prefer a more basic ecommerce and cms system."

### 1.1 Trong phạm vi (phải rebuild)

| Nhóm | Tính năng |
|---|---|
| **Catalog** | Product (variant/master, options, discounts, images, downloads, subscription plans), Category (tree), Manufacturer, Search, Reviews, Compare, Related, Specials, Information pages, CMS (topic/article/comment), SEO URL, Layout |
| **Customer** | Register, login/logout, password reset, address book, wishlist, order history, downloads, returns, transactions (store credit), subscriptions, newsletter, GDPR, 2FA/authorize |
| **Cart** | DB-backed cart, guest→customer merge, options, discounts, stock/minimum checks, coupon |
| **Checkout** | Guest + logged-in, payment address, shipping address, shipping method, payment method, confirm, order placement, success/failure |
| **Order** | Order snapshot, order products/options/totals, status history, stock deduction/restock, invoice number, emails |
| **Payment** | Extension contract: `getMethods`, `index`, `confirm`, callback |
| **Shipping** | Extension contract: `getQuote`, geo-zone/weight/price rules |
| **Totals** | Pipeline: sub_total, shipping, tax, coupon, credit, handling, low_order_fee, total |
| **Tax** | Tax class/rule/rate, geo zone, customer group, inclusive/exclusive |
| **Admin** | Product/category/order/customer CRUD, settings, localisation, users/groups/permissions, design/layout, reports, maintenance, tasks/cron |
| **Extension** | Extension model, event system, startup, module rendering, theme, cache, session, mail, image, API |
| **Installer** | Web + CLI installer, schema creation, seed data |

### 1.2 Ngoài phạm vi (đã bị xoá — không rebuild, hoặc để phase sau)

| Tính năng | Trạng thái | Khuyến nghị |
|---|---|---|
| **Reward points** | Bảng `customer_reward`, `product_reward` không tồn tại; model `account/reward` không tồn tại; `total/reward` là dead code | **Bỏ** khỏi phase 1. Nếu cần, thiết kế lại từ đầu với ledger riêng |
| **Marketing/Affiliate** | Controller/model/view đã bị xoá | **Bỏ** |
| **Marketing tracking** | Bảng `marketing` không tồn tại | **Bỏ** |
| **Customer reward trong admin** | Đã xoá | **Bỏ** |
| **Product special (bảng riêng)** | Không có bảng `product_special`; "special" = `product_discount` với `quantity = 1` | **Giữ cách hiểu mới**: special là discount tier qty=1 |
| **OCMOD** | Vẫn còn code nhưng là cơ chế patch file lõi | **Bỏ khi rebuild** — thay bằng plugin API thực sự |
| **Marketplace** | Còn code nhưng phụ thuộc OpenCart.com API | **Bỏ** hoặc làm sau |

### 1.3 Kiến trúc storefront 5.x — phải hiểu trước khi chọn hướng

Bản 5.x đang chuyển storefront sang mô hình **static data + web component**, nhưng **chưa hoàn chỉnh**:

```
Admin save product
   → event/product.php enqueue task (bảng `task`)
   → task/catalog/product.info generate:
        shop/<host>/data/product/product-<id>.json
        shop/<host>/data/category/...
        shop/<host>/data/manufacturer/...
   → storefront JS (assets/framework) fetch JSON tĩnh
   → .htaccess cố phục vụ HTML tĩnh từ catalog/view/html/<host>/<lang>/
```

**Trạng thái thực tế:**

| Thành phần | Trạng thái |
|---|---|
| Task sinh JSON (`shop/<host>/data/*`) | ✅ Có code, chạy sau install |
| Task sinh HTML tĩnh (`catalog/view/html/*`) | ❌ **Không có** — chỉ có rule rewrite trong `.htaccess` |
| JS web component | ⚠️ Một phần; `assets/framework/library/config.js` còn **hardcode test data** |
| PHP controller render HTML | ⚠️ Còn gọi `common/header`, `common/footer`… nhưng **các controller này không tồn tại** |
| Twig template | ⚠️ Chỉ còn 16 file (mail), 70 template `.html` cho web component |

**Hệ quả:** storefront hiện **không render được** end-to-end. Khi rebuild:

- **Khuyến nghị:** bỏ mô hình static-JSON nửa vời; chọn **một** trong hai:
  - **(A) SSR truyền thống** (server render HTML, có cache) — đơn giản, SEO tốt, dễ rebuild.
  - **(B) SPA + REST API** — nếu cần UX động; API là nguồn sự thật.
- **Không** cố tái tạo song song cả hai như bản alpha.

### 1.4 Tính năng "nửa vời" — phải quyết định

| Tính năng | Vấn đề | Lựa chọn |
|---|---|---|
| **Subscription** | Engine có nhưng billing task hỏng, không payment gateway nào hỗ trợ | (a) Làm đầy đủ với gateway recurring; (b) Bỏ khỏi phase 1, giữ schema |
| **2FA/Authorize** | Có flow nhưng chưa hoàn chỉnh | Làm đầy đủ (khuyến nghị) |
| **API** | `api/order` không tồn tại; API user/key có | Làm đầy đủ nếu cần tích hợp |
| **SSR** | Bảng `ssr` có, mục đích static rendering | Làm nếu cần SEO/performance |
| **Web component storefront** | Đang migrate dở, nhiều trang thiếu controller | Chọn **một** hướng: SSR (Twig) hoặc SPA (web component) |

---

## 2. Kiến trúc đích đề xuất

### 2.1 Nguyên tắc

1. **Tách bounded context rõ ràng** — không dùng một `Model` khổng lồ như OpenCart.
2. **Service layer** — business logic nằm ở service, không ở controller/model.
3. **Repository** — truy cập DB qua repository, dùng parameterized query.
4. **Event bus** — giữ khả năng mở rộng, nhưng typed event thay vì string trigger.
5. **Pricing pipeline** — giữ mô hình `order_total` extension nhưng typed.
6. **Snapshot order** — giữ nguyên tắc "order là ảnh chụp bất biến" (copy địa chỉ, giá, tên).
7. **Idempotency** — order placement và payment callback phải idempotent.
8. **Transaction** — order creation + stock + ledger phải trong một transaction.

### 2.2 Sơ đồ module

```
┌──────────────────────────────────────────────────────────────┐
│ API / Presentation                                           │
│  Storefront (SSR hoặc SPA) · Admin API · Webhooks · CLI      │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Application Services                                         │
│  CatalogService · CartService · CheckoutService ·            │
│  OrderService · PaymentService · ShippingService ·           │
│  CustomerService · AdminService · ExtensionService           │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Domain                                                       │
│  Product · Category · Cart · Order · Payment · Shipping ·    │
│  Tax · Pricing · Customer · Subscription · Return · Coupon   │
│  (entities + value objects + domain events)                  │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Infrastructure                                               │
│  Repository (SQL) · Cache · Session · Mail · Storage ·       │
│  EventBus · ExtensionLoader · PaymentGateway · ShippingRate  │
└──────────────────────────────────────────────────────────────┘
```

### 2.3 Ánh xạ khái niệm

| OpenCart | Đích |
|---|---|
| `Action` + dispatch loop | Router + middleware pipeline |
| `Registry` | DI Container |
| `Loader` | Service provider / factory |
| `Proxy` + event | Decorator + middleware |
| `Model` (business + SQL) | Service + Repository |
| `Controller` | HTTP handler / use-case |
| `View` (Twig) | Template engine |
| `Language` | i18n resource bundle |
| `setting` table | Config service (cache) |
| `extension` | Plugin/Module registry |
| `event` table | Event bus subscription |
| `order_total` pipeline | Pricing pipeline (ordered strategies) |
| `cart` table | Cart repository (DB or Redis) |
| `seo_url` | URL rewrite service |
| `layout_module` | Widget/slot registry |

---

## 3. Thứ tự triển khai (phases)

### Phase 0 — Nền tảng (bắt buộc trước mọi thứ)

1. **Data model**: tạo schema từ `db_schema.json` (159 bảng), giữ nguyên tên bảng/cột để dễ migrate.
2. **Config service**: `setting` table, multi-store inheritance, serialization.
3. **i18n**: `language` + `*_description`, fallback chain.
4. **Currency**: `currency` table, format/convert.
5. **Session**: DB hoặc Redis, cookie `OCSESSID`, expiry, GC.
6. **Auth**: customer + user, password hashing (bcrypt/argon2), token, lockout.
7. **Event bus**: typed event, priority, wildcard nếu cần.
8. **Cache**: file/redis, key naming, TTL.
9. **Mail**: SMTP + template.
10. **Storage**: upload/download, path traversal guard.

**Definition of done**: có thể login admin, đọc setting, đổi ngôn ngữ/tiền tệ.

### Phase 1 — Catalog + Admin catalog

1. Product CRUD (variant/master, options, discounts, images, downloads, subscription plans).
2. Category tree (`category_path` rebuild).
3. Manufacturer, attribute, filter, option, information, CMS.
4. SEO URL + rewrite.
5. Layout + module rendering.
6. Storefront product listing/detail/search.
7. Admin product/category forms + validation.

**Definition of done**: admin tạo được product; storefront hiển thị đúng giá/option/tồn kho.

### Phase 2 — Customer + Cart

1. Register/login/logout/password reset.
2. Address book, wishlist.
3. Cart (DB-backed, merge guest→customer, options, discount, stock/minimum).
4. Coupon.
5. Customer account pages (order history, downloads, returns, transactions, newsletter, GDPR).

**Definition of done**: khách đăng ký, thêm giỏ, xem giỏ, áp coupon.

### Phase 3 — Checkout + Order

1. Checkout state machine (address → shipping → payment → confirm).
2. Shipping method discovery + quote.
3. Payment method discovery + confirm.
4. Order creation (snapshot, totals, transaction).
5. Order status history + stock deduction/restock.
6. Emails (order confirmation, status change, invoice).
7. Admin order management.

**Definition of done**: đặt được đơn COD end-to-end; admin đổi status; kho trừ/hoàn đúng.

### Phase 4 — Extension + Advanced

1. Extension model + lifecycle (install/enable/configure/disable/uninstall).
2. Payment gateway thật (Stripe/PayPal) với callback idempotent.
3. Shipping provider thật.
4. Subscription billing (nếu giữ).
5. Reports.
6. Tasks/cron.
7. API.
8. Installer.

**Definition of done**: cài extension mới không sửa lõi; thanh toán online hoạt động.

---

## 4. Ánh xạ dữ liệu

### 4.1 Quy tắc giữ nguyên

- Giữ **tên bảng** và **tên cột** như `db_schema.json` để dễ migrate dữ liệu cũ.
- Giữ **prefix** `oc_` (configurable).
- Giữ **kiểu dữ liệu**: tiền `decimal(15,4)`, tỷ giá `decimal(15,8)`.
- Giữ **multi-store** `store_id`, **multi-language** `language_id`.

### 4.2 Quy tắc đổi

| OpenCart | Đích | Lý do |
|---|---|---|
| `setting.value` text + `serialized` flag | JSONB (Postgres) hoặc JSON | Type-safe |
| `cart.option` JSON text | JSONB | Query được |
| `product.variant` / `override` JSON text | JSONB | Query được |
| `user_group.permission` JSON | JSONB | Query được |
| `order.payment_method` JSON text | JSONB | Query được |
| `order_total` không có cột mã coupon | Thêm `reference`/`meta` JSON | Tránh parse từ `title` |
| `order_product` thiếu `reward` | Thêm nếu giữ reward; bỏ nếu không | Fix bug |
| `customer_reward` không tồn tại | Tạo ledger riêng nếu cần | Fix bug |
| `product_reward` không tồn tại | Tạo bảng nếu cần | Fix bug |

### 4.3 Index bắt buộc

Từ code, các query nóng cần index:

```sql
-- Cart
INDEX (store_id, customer_id, session_id)
INDEX (date_added)

-- Product listing
INDEX (status, date_available)
INDEX (store_id)          -- product_to_store
INDEX (category_id)       -- product_to_category

-- Order
INDEX (customer_id)
INDEX (order_status_id)
INDEX (date_added)
INDEX (invoice_no)

-- Order history
INDEX (order_id)

-- Customer
UNIQUE (email)            -- lowercase
INDEX (status)

-- SEO
UNIQUE (store_id, language_id, keyword)
INDEX (key, value)

-- Session
INDEX (expire)

-- Setting
UNIQUE (store_id, code, key)
```

---

## 5. Hợp đồng API cốt lõi (phải giữ tương đương)

### 5.1 Storefront JSON endpoints

| Route | Method | Input | Output chính |
|---|---|---|---|
| `checkout/cart` | GET | — | `{products[], totals[], cart, checkout, currency}` |
| `checkout/cart.add` | POST | `product_id, quantity, option[], subscription_plan_id` | `{success, products[], totals, redirect?}` hoặc `{error{...}}` |
| `checkout/cart.edit` | POST | `key, quantity` | `{success, redirect?}` |
| `checkout/cart.remove` | GET | `key` | `{success, redirect?}` |
| `checkout/checkout` | GET | — | HTML/JSON state |
| `checkout/register.save` | POST | `customer_group_id, firstname, lastname, email, telephone, password, agree, newsletter` | `{redirect}` hoặc `{error{...}}` |
| `checkout/payment_address.save` | POST | address fields | `{redirect?}` hoặc `{error{...}}` |
| `checkout/shipping_address.save` | POST | address fields | `{redirect?}` hoặc `{error{...}}` |
| `checkout/shipping_method.quote` | GET/POST | address | `{shipping_methods{...}}` |
| `checkout/shipping_method.save` | POST | `shipping_method` code | `{success}` hoặc `{error}` |
| `checkout/payment_method.getMethods` | GET | — | `{payment_methods{...}}` |
| `checkout/payment_method.save` | POST | `payment_method` code, `comment`, `agree` | `{success}` hoặc `{error}` |
| `checkout/confirm` | GET | — | HTML confirm + payment form |
| `checkout/confirm.confirm` | POST | — | HTML |
| `extension/<ext>/payment/<code>.confirm` | POST | — | `{redirect}` hoặc `{error}` |
| `checkout/success` | GET | — | HTML |
| `checkout/failure` | GET | — | HTML |

### 5.2 Admin endpoints

| Route | Method | Permission | Output |
|---|---|---|---|
| `catalog/product.list` | GET | `access` | HTML |
| `catalog/product.getList` | GET | `access` | JSON list |
| `catalog/product.form` | GET | `access` | HTML |
| `catalog/product.save` | POST | `modify` | `{success, redirect?}` / `{error{...}}` |
| `catalog/product.delete` | POST | `modify` | `{success}` |
| `catalog/category.*` | — | — | tương tự |
| `sale/order.list` | GET | `access` | HTML |
| `sale/order.info` | GET | `access` | HTML |
| `sale/order.addHistory` | POST | `modify` | `{success}` (cần implement — xem §7) |
| `customer/customer.*` | — | — | tương tự |
| `setting/setting.*` | — | — | tương tự |

### 5.3 Payment extension contract

```
Model:
  getMethods(address) -> {
    code, name, option: {code, name}, sort_order
  } | {}

Controller:
  index() -> HTML (form thanh toán)
  confirm() -> { redirect } | { error }
    - kiểm tra session.order_id tồn tại và order tồn tại
    - kiểm tra session.payment_method.code == '<code>.<code>'
    - gọi order.addHistory(order_id, config payment_<code>_order_status_id)
    - redirect checkout/success
  callback() -> xử lý IPN/webhook (idempotent)
```

### 5.4 Shipping extension contract

```
Model:
  getQuote(address) -> {
    code, name,
    quote: {
      <quote_code>: { code, name, cost, tax_class_id, total }
    },
    sort_order, error
  } | {}
```

### 5.5 Total extension contract

```
Model:
  getTotal(&totals, &taxes, &total) -> void
    - append { extension, code, title, value, sort_order }
    - cộng/trừ vào total
  confirm(order_info, order_total) -> int   // 0 = ok, khác = fraud status
  unconfirm(order_info) -> void
```

---

## 6. Quy tắc nghiệp vụ bắt buộc (cheat sheet)

### 6.1 Giá và thuế

```
price_base        = product.price
price_option      = Σ option_value.price
price_line        = price_base + price_option
price_discount    = theo product_discount (customer_group, quantity <= product_total, date range)
                    type F: price = discount.price + price_option
                    type P: price = price - price * discount.price / 100
                    type S: price = price - discount.price
price_subscription= plan.price hoặc plan.trial_price nếu trial_status
price_final       = discount nếu có, ngược lại subscription nếu có, ngược lại price_line

tax_rate          = tax_rule (based: store|payment|shipping, priority ASC)
                    join tax_rate (geo_zone khớp country/zone)
                    join tax_rate_to_customer_group (customer_group_id)
tax_amount        = F: rate
                    P: value / 100 * rate
tax_inclusive     = config_tax = 1 → giá đã gồm thuế
                    config_tax = 0 → giá chưa gồm thuế
total_line        = tax.calculate(price_final, tax_class_id, config_tax) * quantity
```

### 6.2 Giỏ hàng

```
cart_key = (store_id, customer_id, session_id)
add: nếu tồn tại (product_id, subscription_plan_id, option JSON) → quantity += qty
     ngược lại → insert
guest→customer merge: khi login, gán customer_id cho cart cùng session
expiry: xóa cart guest có date_added < NOW() - session_expire
stock_status = product.quantity >= product_total (nếu subtract)
minimum_status = product.minimum <= product_total
```

### 6.3 Đặt hàng

```
1. confirm.index:
   - kiểm tra status:
     customer logged OR !config_customer_price
     session.customer tồn tại
     cart.hasProducts() && (cart.hasStock() || config_stock_checkout) && cart.hasMinimum()
     nếu cart.hasShipping(): session.shipping_address.address_id && session.shipping_method
     nếu config_checkout_payment_address: session.payment_address
     session.payment_method tồn tại
     nếu config_checkout_id: session.agree
   - tính totals qua pipeline
   - nếu chưa có order_id → addOrder(order_data) → session.order_id
   - nếu có order_id và order_status_id == 0 → editOrder
2. payment extension confirm():
   - addHistory(order_id, payment_<code>_order_status_id)
3. checkout/success:
   - clear cart + session checkout state
```

### 6.4 Order status state machine

```
F = config_processing_status ∪ config_complete_status
    seed: processing = [5,1,2,12,3], complete = [5,3]
    → F = {1,2,3,5,12}

addHistory(order_id, new_status):
  if old ∉ F and new ∈ F:
      - fraud check (nếu customer không safe và !override)
      - total.confirm() cho từng order_total
      - trừ kho product, master, product_option_value (nếu subtract)
  if old ∉ complete and new ∈ complete:
      - tạo/cập nhật subscription, set active status
  if old ∈ F and new ∉ F:
      - hoàn kho
      - total.unconfirm()
  if old ∈ complete and new ∉ complete:
      - set subscription suspended
  update order.order_status_id
  insert order_history
  clear product cache
```

> **CẢNH BÁO:** seed mặc định có `1` (Pending) trong `config_processing_status`, nghĩa là đơn mới ở Pending đã bị trừ kho. Khi rebuild nên tách cờ `stock_deducted` thay vì suy ra từ status group.

### 6.5 Coupon

```
getCoupon(code):
  - status = 1
  - date_start <= NOW() <= date_end (hoặc 0000-00-00)
  - uses_total == 0 hoặc total_histories < uses_total
  - uses_customer == 0 hoặc total_histories_by_customer < uses_customer
  - nếu logged == 1 → chỉ customer đã đăng nhập
  - product/category restriction
discount:
  F: min(discount, sub_total_eligible)
  P: product.total / 100 * discount
  shipping: cộng cost shipping vào discount
  clamp: discount_total <= total
confirm: ghi coupon_history
```

### 6.6 Đăng ký / đăng nhập

```
register:
  - CSRF token (register_token) trong session + query
  - captcha (nếu bật)
  - customer_group hợp lệ và trong config_customer_group_list
  - firstname/lastname: 1..32
  - email: <= 96, có @, FILTER_VALIDATE_EMAIL, chưa tồn tại
  - telephone: nếu config_telephone_required → 3..32
  - password: config_password_length..40
    + uppercase/lowercase/number/symbol theo config
  - agree: nếu config_account_id → phải đồng ý
  - tạo customer: status = !customer_group.approval
  - nếu approval → customer_approval
  - nếu không approval → auto login + session.customer + customer_token
login:
  - CSRF token (login_token)
  - lockout: customer_login.total >= config_login_attempts (5) trong 1 giờ
  - customer.status = 1
  - password_verify; legacy sha1/md5 → rehash
  - session.customer + customer_token
  - migrate session wishlist → DB
  - addLogin (customer_ip)
  - delete login attempts
  - redirect chỉ nếu bắt đầu bằng config_url
```

### 6.7 Storefront data generation (nếu giữ mô hình static)

```
Event (admin save product/category/...) → enqueue task
Task runner (cron/CLI) chạy tuần tự:
  task/catalog/product.info   → shop/<host>/data/product/product-<id>.json
  task/catalog/category.*     → shop/<host>/data/category/*.json
  task/catalog/manufacturer.* → shop/<host>/data/manufacturer/*.json
  task/catalog/search.*       → search index
  ...
Storefront JS fetch JSON tĩnh, render bằng template `.html`
Cache invalidation: task code = '<entity>.<action>.<store>.<id>'
```

> Nếu chọn SSR/SPA truyền thống, **bỏ toàn bộ** tầng task-sinh-JSON này và đọc trực tiếp từ DB/API.

### 6.8 Namespace ↔ path (bắt buộc khi rebuild)

OpenCart autoloader chuyển CamelCase → snake_case:

```
Opencart\Catalog\Controller\Product\Product
  → catalog/controller/product/product.php

Opencart\Admin\Controller\Catalog\Product
  → admin/controller/catalog/product.php
```

Quy tắc: mỗi segment namespace sau `Opencart\{App}\` map 1-1 với thư mục, `Controller`/`Model` giữ nguyên, phần còn lại snake_case.

> **Defect 23e**: 8 file trong `catalog/controller/catalog/` khai báo namespace `...\Controller\Product` → không load được. Khi rebuild, **đặt tên thư mục và namespace khớp nhau**.

### 6.9 SEO URL

```
seo_url: (store_id, language_id, key, value, keyword)
  key = 'product_id' | 'category_id' | 'information_id' | 'manufacturer_id' | ...
  value = entity id
  keyword = slug
rewrite: nếu URL có keyword khớp → thay bằng index.php?route=...&<key>=<value>
seo_regex: (key, match, replace, keyword, value)
  dùng regex để rewrite nâng cao
precedence: seo_url trước, seo_regex sau
```

---

## 7. Defect register — phải xử lý khi rebuild

| # | Defect | Ảnh hưởng | Quyết định |
|---|---|---|---|
| 1 | `order_product` thiếu cột `reward` nhưng `addProduct()` insert | **Không tạo được đơn** trên MySQL strict | Bỏ `reward` khỏi insert hoặc thêm cột |
| 2 | `customer_reward`, `product_reward` không tồn tại | Reward points chết | Bỏ reward (phase 1) |
| 3 | `model/account/reward` không tồn tại | `total/reward.confirm()` fatal | Bỏ extension reward |
| 4 | `addOrder()` không ghi custom fields | Mất custom field | Thêm 3 cột JSON |
| 5 | `config_processing_status` chứa Pending/Complete | Trừ kho sai thời điểm | Tách cờ `stock_deducted` |
| 6 | Subscription billing task hỏng | Không bill được | Viết lại hoặc bỏ |
| 7 | `semi_month` không xử lý | `date_next` = 1970 | Map `+2 weeks` |
| 8 | Không có endpoint admin đổi status đơn | Admin không đổi được | Thêm `sale/order.addHistory` |
| 9 | `sale/order.call` trỏ `api/order` không tồn tại | Admin không tạo/sửa đơn | Implement `api/order` |
| 10 | Task dedupe theo `code` | Mất email | Dedupe theo `(code, entity_id)` |
| 11 | `editOrder()` void đơn | Không update được draft | Reset status về 0 sau void |
| 12 | `order_subscription.quantity` không ghi | Subscription qty = 1 | Thêm cột |
| 13 | `getTransactionTotal()` cast `(int)` | Mất phần thập phân | `(float)` |
| 14 | Download path traversal | Bảo mật | `realpath` + prefix check |
| 15 | Return không check ownership | Bảo mật | Verify `order.customer_id` |
| 16 | Không payment gateway nào hỗ trợ subscription | Không mua được subscription | Cần gateway recurring |
| 17 | Thiếu seed `total_*_status` | Total không chạy | Thêm seed/default |
| 18 | Tax rate `geo_zone_id = 0` không khớp | Thuế sai | `LEFT JOIN` + null check |
| 19 | `tax` total bỏ qua giá trị âm | Tổng sai | Xử lý âm |
| 20 | Coupon/reward parse từ `title` | Hỏng khi đổi language | Lưu metadata riêng |
| 21 | Reward title âm | Confirm cộng điểm | Bỏ âm hoặc `abs()` |
| 22 | `account/account` controller không tồn tại | Dashboard 404 | Implement |
| 23 | `account/address` chỉ có save/delete | List 404 | Implement list/form |
| 23b | `common/{header,footer,column_left,column_right,content_top,content_bottom}` không tồn tại | Storefront không render được | Implement hoặc bỏ SSR |
| 23c | Task chỉ sinh JSON, không sinh HTML | `.htaccess` static HTML rule vô dụng | Quyết định hướng storefront |
| 23d | `assets/framework/library/config.js` hardcode test data | JS không lấy config thật | Implement config fetch |
| 23e | 8 file `catalog/controller/catalog/*.php` khai báo namespace `Opencart\Catalog\Controller\Product` | Autoloader tìm `catalog/controller/product/*.php` → **không load được** → product/category/search/review/compare/related/manufacturer/special đều 500 | Đổi namespace thành `...\Controller\Catalog` (hoặc đổi tên thư mục) |
| 23f | `admin/controller/task/system/notification.php` khai báo namespace `Opencart\Admin\Controller\System` (thiếu `Task`) | Task notification không chạy | Sửa namespace |
| 23g | `admin/controller/task/catalog/Information.php` viết hoa `I` | Autoloader snake_case tìm `information.php` → fail trên Linux | Đổi tên file thành `information.php` |
| 24 | `checkout/confirm.js` post sai route | Checkout JS hỏng | Viết lại |
| 25 | Session cookie `HttpOnly=false` | XSS risk | Đổi `true` |
| 26 | Không có CSRF toàn cục | CSRF risk | Thêm CSRF token |
| 27 | Không prepared statement | SQL injection risk | Parameterized query |
| 28 | `Request::clean()` escape input | Double-escape | Escape on output |
| 29 | N+1 query trong `cart.getProducts()` | Chậm | Batch query |
| 30 | `order` không có transaction | Dữ liệu không nhất quán | Transaction |

---

## 8. Chiến lược kiểm thử

### 8.1 Unit test (domain)

- Pricing: discount tier, tax inclusive/exclusive, coupon F/P, shipping cost.
- Cart: add/merge/update/remove, stock/minimum.
- Order state machine: mọi cặp (old_status, new_status) → side effects.
- Validation: từng field, từng error key.

### 8.2 Integration test (DB)

- Order placement end-to-end với DB thật (testcontainers).
- Stock deduction/restock.
- Coupon usage limits.
- Subscription billing cycle.

### 8.3 Contract test (API)

- Mọi JSON endpoint: schema + error shape.
- Payment callback idempotency (gọi 2 lần).
- Shipping quote shape.

### 8.4 E2E test

- Guest checkout COD.
- Logged-in checkout với coupon.
- Virtual product checkout (không shipping).
- Admin product create → storefront hiển thị.
- Admin order status change → email + stock.

### 8.5 Test data

- Seed từ `install/opencart-en-gb.sql`.
- Tạo fixture: 3 customer groups, 2 tax classes, 2 geo zones, 5 products (có option, discount, subscription), 3 shipping methods, 3 payment methods.

---

## 9. Yêu cầu phi chức năng

| Yêu cầu | Mục tiêu |
|---|---|
| **Performance** | Product listing < 200ms (1000 products); cart < 100ms; checkout confirm < 300ms |
| **Concurrency** | Order placement idempotent; stock update atomic (`UPDATE ... WHERE quantity >= ?`) |
| **Security** | OWASP Top 10; CSRF; parameterized query; escape on output; rate limit login |
| **i18n** | Mọi text qua resource; fallback language |
| **Multi-store** | Mọi query storefront lọc `store_id`; setting theo store |
| **Multi-currency** | Giá gốc theo base; format theo currency |
| **Audit** | order_history, customer_login, customer_ip, user_login, api_history |
| **Backup** | Dump/restore theo bảng |
| **Logging** | Structured log; error log |
| **Observability** | Metrics: order rate, cart abandonment, payment success rate |

---

## 10. Migration dữ liệu từ OpenCart cũ

1. **Schema**: dùng `db_schema.json` tạo bảng đích, giữ tên/cột.
2. **Export**: mysqldump từng bảng.
3. **Transform**:
   - `setting.value` → JSON typed.
   - `cart.option`/`product.variant`/`order.payment_method` → JSONB.
   - `user_group.permission` → JSONB.
   - `order_total` → thêm `reference` từ parse `title`.
4. **Validate**: đếm row, checksum, sample.
5. **Cutover**: dual-write hoặc downtime ngắn.

---

## 11. Checklist trước khi coi là "hoàn thành"

- [ ] Tất cả 159 bảng được tạo, có index.
- [ ] Seed data đầy đủ (order status, stock status, tax class, geo zone, currency, language).
- [ ] Admin login + permission hoạt động.
- [ ] Product CRUD + storefront listing/detail hoạt động.
- [ ] Cart add/update/remove + coupon hoạt động.
- [ ] Guest checkout COD end-to-end.
- [ ] Logged-in checkout với address book.
- [ ] Virtual product checkout (không shipping).
- [ ] Order status change → stock + email.
- [ ] Payment gateway callback idempotent.
- [ ] Shipping quote theo geo zone/weight.
- [ ] Tax inclusive/exclusive đúng.
- [ ] Multi-store + multi-language + multi-currency.
- [ ] SEO URL rewrite.
- [ ] Extension install/enable/disable.
- [ ] Event bus hoạt động.
- [ ] Reports cơ bản.
- [ ] Backup/restore.
- [ ] Tất cả defect §7 đã xử lý hoặc có quyết định.
- [ ] Test coverage domain ≥ 80%.

---

## 12. Glossary

| Thuật ngữ | Nghĩa |
|---|---|
| **Store** | Cửa hàng (multi-store) |
| **Customer group** | Nhóm khách (giá/tax/reward khác nhau) |
| **Product variant** | Biến thể sản phẩm (`master_id` trỏ product cha) |
| **Option** | Thuộc tính chọn khi mua (size, color...) |
| **Discount tier** | Giảm giá theo số lượng |
| **Special** | Giá đặc biệt = discount qty=1 (5.x) |
| **Coupon** | Mã giảm giá |
| **Voucher** | Phiếu quà tặng (gift voucher) |
| **Store credit** | Số dư tài khoản (`customer_transaction`) |
| **Reward points** | Điểm thưởng (đã bỏ ở 5.x) |
| **Order total** | Dòng tổng tiền (sub_total, shipping, tax...) |
| **Tax class** | Nhóm thuế |
| **Tax rule** | Quy tắc áp thuế (based + priority) |
| **Tax rate** | Tỷ lệ thuế (geo zone + type P/F) |
| **Geo zone** | Vùng địa lý (country/zone) |
| **Layout** | Bố cục trang |
| **Module** | Widget trong layout |
| **Extension** | Plugin |
| **Event** | Hook |
| **OCMOD** | Patch file lõi (bỏ khi rebuild) |
| **Subscription plan** | Gói định kỳ |
| **Return/RMA** | Trả hàng |
| **GDPR** | Yêu cầu xoá/xuất dữ liệu |
| **SSR** | Static site rendering |
| **Action** | Đơn vị route |
| **Registry** | Service locator |
| **Proxy** | Bọc model để phát event |
