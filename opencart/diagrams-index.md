# Danh mục sơ đồ — OpenCart 5.0.0.0 Alpha BA Spec

> Tra cứu nhanh toàn bộ **70 sơ đồ Mermaid** trong bộ đặc tả. Mỗi mục có: ID, loại, vị trí (file:dòng + anchor), mô tả, và thành phần chính.
>
> Cách dùng: mở file tương ứng, dùng anchor để nhảy đúng mục; hoặc dùng cột "Dòng" để tìm trong editor.

---

## 1. Tổng hợp

| Loại | Ký hiệu | Số lượng | Dùng để |
|---|---|---:|---|
| Sequence diagram | 🔵 `SEQ` | **51** | Luồng xử lý tuần tự giữa các thành phần (request → controller → model → DB) |
| Flowchart | 🟢 `FLOW` | **11** | Logic rẽ nhánh / quyết định |
| State diagram | 🟠 `STATE` | **7** | Máy trạng thái (order, subscription, return, GDPR) |
| ER diagram | 🟣 `ER` | **1** | Quan hệ dữ liệu |
| **Tổng** | | **70** | |

Phân bố theo file:

| File | 🔵 SEQ | 🟢 FLOW | 🟠 STATE | 🟣 ER | Tổng |
|---|---:|---:|---:|---:|---:|
| `00-overview.md` | 1 | 0 | 0 | 1 | 2 |
| `01-catalog.md` | 5 | 0 | 0 | 0 | 5 |
| `02-customer.md` | 6 | 0 | 3 | 0 | 9 |
| `03-cart-checkout.md` | 6 | 1 | 0 | 0 | 7 |
| `04-order-payment-shipping.md` | 6 | 0 | 4 | 0 | 10 |
| `05-admin-catalog-sales.md` | 5 | 4 | 0 | 0 | 9 |
| `05b-admin-cms-mail.md` | 8 | 0 | 0 | 0 | 8 |
| `06-admin-settings-design.md` | 8 | 3 | 0 | 0 | 11 |
| `07-extension-framework.md` | 6 | 3 | 0 | 0 | 9 |
| **Tổng** | **51** | **11** | **7** | **1** | **70** |

---

## 2. Nhóm A — Nền tảng & kiến trúc (`00-overview.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-01** | 🔵 SEQ | Bootstrap request lifecycle | [00-overview.md:109](00-overview.md#31-bootstrap) | Toàn bộ vòng đời 1 request: entry point → startup → framework → pre-actions → dispatch → controller → model → template → response | Browser, index.php, startup, framework, Registry, pre-actions, Controller, Model, Template, Response |
| **D-02** | 🟣 ER | Quan hệ dữ liệu chính | [00-overview.md:452](00-overview.md#53-quan-hệ-chính) | Quan hệ giữa customer, order, product, category, subscription, return, coupon, tax, layout, user, extension | 20+ entity |

---

## 3. Nhóm B — Catalog storefront (`01-catalog.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-03** | 🔵 SEQ | Product listing request | [01-catalog.md:1930](01-catalog.md#161-product-listing-request-productcategorypath25_28) | `product/category&path=25_28`: phân giải category path, filter, sort, pagination, render list | Browser, Filter, Product, Category, Model, Manufacturer, Template, View |
| **D-04** | 🔵 SEQ | Product detail request | [01-catalog.md:1981](01-catalog.md#162-product-detail-request-productproductproduct_id48) | `product/product&product_id=48`: load product, option, discount, related, review, SEO | Browser, Controller, Product, Category, Manufacturer, Special, Template, Review, Related |
| **D-05** | 🔵 SEQ | Search request | [01-catalog.md:2028](01-catalog.md#163-search-request-productsearchsearchipoddescription1category_id34sub_category1) | `product/search`: keyword, description flag, sub_category, ghi search history | Browser, Controller, Category, Product, Search |
| **D-06** | 🔵 SEQ | Review submission | [01-catalog.md:2063](01-catalog.md#164-review-submission-productreviewwrite) | `product/review.write`: validate, captcha, moderation, rating aggregation | Browser, Controller, Session, Config, Product, Order, Review, Extension |
| **D-07** | 🔵 SEQ | SEO URL rewrite (decode + encode) | [01-catalog.md:2116](01-catalog.md#165-seo-url-rewrite-decode--encode) | `startup/seo_url`: decode keyword → route, encode route → keyword, precedence seo_url/seo_regex | Browser, HT access, SEO URL, Url, Model, Rewrite, Controller |

---

## 4. Nhóm C — Customer & Account (`02-customer.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-08** | 🔵 SEQ | Registration | [02-customer.md:421](02-customer.md#36-sequence-diagram--registration) | Đăng ký: token, captcha, validate, tạo customer, approval, auto-login, email | User, JS, Register, Session, DB, Event, Mail |
| **D-09** | 🔵 SEQ | Login (kèm 2FA) | [02-customer.md:589](02-customer.md#46-sequence-diagram--login-kèm-2fa) | Đăng nhập: lockout, password verify, session, wishlist merge, 2FA/authorize | User, JS, Login, Customer, DB, Session, Authorize, Mail |
| **D-10** | 🔵 SEQ | Password reset | [02-customer.md:827](02-customer.md#66-sequence-diagram--password-reset) | Quên mật khẩu: token, email link, expiry, reset | User, Forgotten, DB, Session, Event, Mail |
| **D-11** | 🔵 SEQ | Thêm địa chỉ | [02-customer.md:1016](02-customer.md#83-sequence-diagram--thêm-địa-chỉ) | Address book: validate country/zone/postcode, default flag | User, Address Form, Session, DB, Event |
| **D-12** | 🟠 STATE | Return state machine | [02-customer.md:1304](02-customer.md#115-state-machine--return) | Vòng đời RMA: Pending → Awaiting Products → Complete | Return status |
| **D-13** | 🔵 SEQ | Yêu cầu trả hàng | [02-customer.md:1329](02-customer.md#116-sequence-diagram--yêu-cầu-trả-hàng) | Tạo return: validate order ownership, quantity, reason/action, history | User, Order Info, Return Action, Return Status, Session, DB, Event |
| **D-14** | 🟠 STATE | Subscription state machine | [02-customer.md:1577](02-customer.md#144-state-machine--subscription) | Vòng đời subscription: Pending → Active → Suspended/Cancelled/Expired/Failed | Subscription status |
| **D-15** | 🟠 STATE | GDPR state machine | [02-customer.md:1689](02-customer.md#164-state-machine--gdpr) | Yêu cầu GDPR: Pending → Confirmed → Processing → Complete | GDPR status |
| **D-16** | 🔵 SEQ | GDPR request | [02-customer.md:1711](02-customer.md#165-sequence-diagram--gdpr-request) | Export/erase: token, email confirm, action, status | User, GDPR, GDPR Service, DB, Event, Mail, Admin, Cron |

---

## 5. Nhóm D — Cart & Checkout (`03-cart-checkout.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-17** | 🔵 SEQ | Add to cart | [03-cart-checkout.md:1912](03-cart-checkout.md#171-add-to-cart) | `checkout/cart.add`: validate product/option/subscription, merge dòng, invalidate checkout state | User, JS, Cart, Product Model, Cart Library, DB |
| **D-18** | 🔵 SEQ | Update cart quantity | [03-cart-checkout.md:1977](03-cart-checkout.md#172-update-cart-quantity) | `checkout/cart.edit`: update quantity, unset order/shipping/payment/reward | User, JS, Cart, Cart Library, DB |
| **D-19** | 🔵 SEQ | Apply coupon | [03-cart-checkout.md:2005](03-cart-checkout.md#173-apply-coupon) | `coupon.save`: lookup code, validate, lưu session, tính lại total | User, JS, Coupon Controller, Coupon Model, DB, Coupon Total, Cart Library |
| **D-20** | 🔵 SEQ | Full guest checkout | [03-cart-checkout.md:2062](03-cart-checkout.md#174-full-guest-checkout) | Guest: register → shipping address → shipping method → payment → confirm → order → success | Guest, Checkout, Register, Shipping, Payment, Confirm, Order Model, Payment Ext, Success, DB |
| **D-21** | 🔵 SEQ | Full logged-in checkout | [03-cart-checkout.md:2166](03-cart-checkout.md#175-full-logged-in-checkout) | Customer: payment address → shipping address → shipping → payment → confirm → order | Customer, Checkout, Payment Address, Shipping Address, Shipping, Payment, Confirm, Cart Library, DB |
| **D-22** | 🔵 SEQ | Virtual-product checkout | [03-cart-checkout.md:2256](03-cart-checkout.md#176-virtual-product-checkout-no-shipping) | Không shipping: bỏ bước địa chỉ giao hàng, chỉ payment | Customer, Checkout, Register, Payment, Confirm, Cart Library, DB |
| **D-23** | 🟢 FLOW | Checkout step router | [03-cart-checkout.md:2313](03-cart-checkout.md#18-mermaid--flowchart-checkout-step-router) | Quyết định bước tiếp theo dựa trên logged/shipping/payment/agree | 12 node quyết định |

---

## 6. Nhóm E — Order, Payment, Shipping, Tax, Subscription (`04-order-payment-shipping.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-24** | 🟠 STATE | Order state machine (2-bit) | [04-order-payment-shipping.md:605](04-order-payment-shipping.md#53-state-machine-dạng-2-bit) | Mô hình 2 bit: `in_processing` × `in_complete` quyết định side effect | Processing/Complete flags |
| **D-25** | 🔵 SEQ | Đặt hàng đầy đủ (happy path, COD) | [04-order-payment-shipping.md:1871](04-order-payment-shipping.md#171-đặt-hàng-đầy-đủ-happy-path-cod) | End-to-end: confirm → addOrder → addHistory → trừ kho → email → task | Customer, Checkout, Confirm, Payment, Shipping, Cart, Tax, Order, DB, COD, Event, Task Queue |
| **D-26** | 🔵 SEQ | Payment callback thành công | [04-order-payment-shipping.md:1940](04-order-payment-shipping.md#172-payment-callback-thành-công-gateway) | Gateway IPN: verify → addHistory(processing) → stock → subscription → email | Gateway, Callback, Order Model, DB, Event, Task Queue, Subscription |
| **D-27** | 🔵 SEQ | Payment callback thất bại | [04-order-payment-shipping.md:1980](04-order-payment-shipping.md#173-payment-callback-thất-bại) | Gateway IPN fail → status failed → không trừ kho | Gateway, Callback, Order Model, DB, Customer |
| **D-28** | 🔵 SEQ | Admin đổi status với notify | [04-order-payment-shipping.md:2008](04-order-payment-shipping.md#174-admin-đổi-status-với-notify) | Admin addHistory: fraud check → confirm/unconfirm → stock → email | Admin, Admin Controller, Order Model, DB, Event, Task Queue, Transaction, Mail |
| **D-29** | 🔵 SEQ | Subscription billing cycle | [04-order-payment-shipping.md:2043](04-order-payment-shipping.md#175-subscription-billing-cycle) | Cron → task → charge → addHistory → date_next | Cron, Cron Service, Task Admin, Task Catalog, Order Model, DB |
| **D-30** | 🔵 SEQ | Return request (order side) | [04-order-payment-shipping.md:2080](04-order-payment-shipping.md#176-return-request) | Customer tạo return → admin xử lý → history → email | Customer, Return Controller, Return Model, DB, Admin, Admin Return, Event, Task Queue |
| **D-31** | 🟠 STATE | Order status | [04-order-payment-shipping.md:2128](04-order-payment-shipping.md#181-order-status) | 14 trạng thái: Draft, Pending, Processing, Shipped, Complete, Canceled, Denied, Failed, Refunded, Reversed, Chargeback, Expired, Processed, Voided | 14 state |
| **D-32** | 🟠 STATE | Subscription status | [04-order-payment-shipping.md:2178](04-order-payment-shipping.md#182-subscription-status) | Pending → Active → Suspended/Cancelled/Expired/Failed/Denied + Billing | 7 state + Billing |
| **D-33** | 🟠 STATE | Return status | [04-order-payment-shipping.md:2203](04-order-payment-shipping.md#183-return-status) | Pending → Awaiting Products → Complete | 3 state |

---

## 7. Nhóm F — Admin catalog/sales (`05-admin-catalog-sales.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-34** | 🔵 SEQ | Đăng nhập admin | [05-admin-catalog-sales.md:2133](05-admin-catalog-sales.md#151-đăng-nhập-admin) | Login: token, lockout, user_token, 2FA, permission load | Admin, Browser, 3 startup, Controller, User, DB, Mail |
| **D-35** | 🔵 SEQ | Lưu sản phẩm | [05-admin-catalog-sales.md:2203](05-admin-catalog-sales.md#152-lưu-sản-phẩm) | Product save: validate → transaction (không có) → description/option/discount/image → event → task | Admin, Controller, Product, Image, SEO, DB, Cache |
| **D-36** | 🔵 SEQ | Đổi trạng thái đơn hàng | [05-admin-catalog-sales.md:2297](05-admin-catalog-sales.md#153-đổi-trạng-thái-đơn-hàng) | Admin addHistory: fraud, confirm, stock, subscription, email | Admin, Controller, Customer, Event, Task, DB, Subscription |
| **D-37** | 🔵 SEQ | Tạo khách hàng | [05-admin-catalog-sales.md:2377](05-admin-catalog-sales.md#154-tạo-khách-hàng) | Admin customer create: validate, custom field, approval, email | Admin, Controller, Model, Custom Field, DB |
| **D-38** | 🔵 SEQ | Tạo coupon | [05-admin-catalog-sales.md:2428](05-admin-catalog-sales.md#155-tạo-coupon) | Coupon create: validate, product/category restriction, usage limits | Admin, Controller, Model, DB |
| **D-39** | 🟢 FLOW | Kiểm tra quyền (permission check) | [05-admin-catalog-sales.md:2478](05-admin-catalog-sales.md#161-kiểm-tra-quyền-permission-check) | `startup/permission`: route → ignore list → hasPermission → error | 12 node |
| **D-40** | 🟢 FLOW | Product save — transaction boundary | [05-admin-catalog-sales.md:2524](05-admin-catalog-sales.md#162-product-save--transaction-boundary-không-có-transaction) | Chỉ ra **không có transaction**: nếu bước giữa fail → dữ liệu rác | 12 node |
| **D-41** | 🟢 FLOW | Category path rebuild | [05-admin-catalog-sales.md:2582](05-admin-catalog-sales.md#163-category-path-rebuild) | `getPaths` → `addPath` → rebuild `category_path` (level, path) | 12 node |
| **D-42** | 🟢 FLOW | Order status transition | [05-admin-catalog-sales.md:2613](05-admin-catalog-sales.md#164-order-status-transition) | Quyết định side effect theo cặp (old, new) status | 12 node |

---

## 8. Nhóm G — Admin CMS & Mail (`05b-admin-cms-mail.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-43** | 🔵 SEQ | Lưu article | [05b-admin-cms-mail.md:1033](05b-admin-cms-mail.md#a101-lưu-article) | Article save: validate, description, topic, tag, store, layout, event → task | User, View, Controller, Language, Session, Model, DB, Event, Queue |
| **D-44** | 🔵 SEQ | Duyệt comment | [05b-admin-cms-mail.md:1095](05b-admin-cms-mail.md#a102-duyệt-comment) | Approve comment: status, rating recalc, cache | User, View, Controller, Article Model, Comment Model, DB, Cache |
| **D-45** | 🔵 SEQ | Kiểm tra antispam khi gửi comment | [05b-admin-cms-mail.md:1140](05b-admin-cms-mail.md#a103-kiểm-tra-antispam-khi-gửi-comment) | Antispam: keyword list, match trên chuỗi bỏ space | Customer, View, Controller, Config, Article, Antispam, DB |
| **D-46** | 🔵 SEQ | Admin gửi mail cho khách (approve account) | [05b-admin-cms-mail.md:1859](05b-admin-cms-mail.md#b61-admin-gửi-mail-cho-khách-hàng-approve-account) | Mail queue: event → task → template → mail library | Admin, Controller, Event, Customer Model, Setting, Language, Template, Task Queue, DB, CLI, Mail Service, Mail Library |
| **D-47** | 🔵 SEQ | Admin gửi mail GDPR | [05b-admin-cms-mail.md:1915](05b-admin-cms-mail.md#b62-admin-gửi-mail-gdpr) | GDPR mail: token, action, template | Admin, GDPR Controller, Event, GDPR Model, DB, Task Queue |
| **D-48** | 🔵 SEQ | Mail cập nhật trạng thái return | [05b-admin-cms-mail.md:1959](05b-admin-cms-mail.md#b63-mail-cập-nhật-trạng-thái-return) | Return status mail: history, notify, template | Admin, Return Controller, Return Model, Event, Mail Model, DB, Task Queue |
| **D-49** | 🔵 SEQ | Mail subscription | [05b-admin-cms-mail.md:1996](05b-admin-cms-mail.md#b64-mail-subscription) | Subscription mail: status, history, template | Admin, Subscription Controller, Event, Subscription Model, Subscription Mail, DB, Task Queue |
| **D-50** | 🔵 SEQ | Mail transaction (credit) | [05b-admin-cms-mail.md:2047](05b-admin-cms-mail.md#b65-mail-transaction-credit) | Transaction mail: amount, currency, template | Admin, Transaction Controller, Transaction Model, Event, Transaction Mail, DB, Currency, Task Queue |

---

## 9. Nhóm H — Admin settings/design (`06-admin-settings-design.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-51** | 🔵 SEQ | Settings save | [06-admin-settings-design.md:2445](06-admin-settings-design.md#121-settings-save) | Lưu setting: serialize, multi-store, cache | Admin, Controller, User, Model, DB, Config |
| **D-52** | 🔵 SEQ | Store create | [06-admin-settings-design.md:2488](06-admin-settings-design.md#122-store-create) | Tạo store: setting copy, layout, SEO URL, cache | Admin, Controller, User, Store Model, Layout Model, Setting Model, DB, Cache |
| **D-53** | 🔵 SEQ | Language add | [06-admin-settings-design.md:2536](06-admin-settings-design.md#123-language-add) | Thêm ngôn ngữ: file, DB, setting, cache | Admin, Controller, Language Model, DB, Translation, Setting Model, Cache |
| **D-54** | 🔵 SEQ | Tax class setup | [06-admin-settings-design.md:2587](06-admin-settings-design.md#124-tax-class-setup) | Tax class → rule → rate → geo zone → customer group | Admin, Tax Class, Tax Model, Tax Rate, DB, Cache |
| **D-55** | 🔵 SEQ | User group permission save | [06-admin-settings-design.md:2629](06-admin-settings-design.md#125-user-group-permission-save) | Lưu permission JSON `{access[], modify[]}` | Admin, Controller, User, Group Model, DB |
| **D-56** | 🔵 SEQ | Layout assignment | [06-admin-settings-design.md:2668](06-admin-settings-design.md#126-layout-assignment) | Gán layout cho route/store, module position | Admin, Controller, Layout Model, DB, View |
| **D-57** | 🔵 SEQ | Report generation | [06-admin-settings-design.md:2713](06-admin-settings-design.md#127-report-generation) | Report: filter, SQL aggregate, output | Admin, HTTP, Controller, Model, DB |
| **D-58** | 🔵 SEQ | Backup / Restore | [06-admin-settings-design.md:2753](06-admin-settings-design.md#128-backup--restore) | Backup: dump table → file; restore: đọc file → import | Admin, Backup Controller, Table Model, Table Row, Backup Tool, Backup Model, FS, DB |
| **D-59** | 🟢 FLOW | Tax resolution | [06-admin-settings-design.md:2825](06-admin-settings-design.md#131-tax-resolution) | Phân giải tax rate: based → geo zone → customer group → priority | 12 node |
| **D-60** | 🟢 FLOW | Permission check | [06-admin-settings-design.md:2872](06-admin-settings-design.md#132-permission-check) | `hasPermission`: key, value, in_array | 12 node |
| **D-61** | 🟢 FLOW | Layout resolution | [06-admin-settings-design.md:2898](06-admin-settings-design.md#133-layout-resolution) | `getLayout`: route match → store → default | 12 node |

---

## 10. Nhóm I — Extension & framework (`07-extension-framework.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả | Thành phần |
|---|---|---|---|---|---|
| **D-62** | 🔵 SEQ | Extension install (upload → enabled) | [07-extension-framework.md:3650](07-extension-framework.md#251-extension-install-từ-upload-đến-enabled) | Upload zip → giải nén → validate → DB → permission → event | User, Controller, Zip, DB, FS, Extension, User Group, Autoloader |
| **D-63** | 🔵 SEQ | Event trigger | [07-extension-framework.md:3732](07-extension-framework.md#252-event-trigger) | `trigger()`: regex match → priority → execute Action → by-ref args | Framework, Loader, Event, Action, Factory, Registry, Handler, Model |
| **D-64** | 🔵 SEQ | OCMOD apply — **KHÔNG TỒN TẠI** | [07-extension-framework.md:3805](07-extension-framework.md#253-ocmod-apply--không-tồn-tại-mô-tả-thiết-kế-3x-để-tham-chiếu) | Mô tả thiết kế 3.x để tham chiếu — 5.x không có | User, Modification, Parser, DB, FS, Autoloader |
| **D-65** | 🔵 SEQ | Module render | [07-extension-framework.md:3843](07-extension-framework.md#254-module-render) | `layout_module` → controller → view, position, sort | View, Framework, Page Controller, Column Left, Layout Model, Module Model, Module Controller, Template |
| **D-66** | 🔵 SEQ | Installer step flow | [07-extension-framework.md:3886](07-extension-framework.md#255-installer-step-flow) | Bước 1-4: requirement → DB → admin user → finish | User, index.php, Framework, Pre-actions, Step 1-4, DB, FS |
| **D-67** | 🔵 SEQ | Cron execution | [07-extension-framework.md:3949](07-extension-framework.md#256-cron-execution) | OS cron → CLI → login → cron controller → action → task queue | OS, Framework, Login, Cron Controller, DB, Action, Task Queue, Worker |
| **D-68** | 🟢 FLOW | Extension lifecycle | [07-extension-framework.md:4011](07-extension-framework.md#261-extension-lifecycle) | Discover → install → enable → configure → disable → uninstall | 12 node |
| **D-69** | 🟢 FLOW | Event matching | [07-extension-framework.md:4050](07-extension-framework.md#262-event-matching) | `preg_quote` → `str_replace` `*`/`?` → `preg_match` | 12 node |
| **D-70** | 🟢 FLOW | Template resolution | [07-extension-framework.md:4080](07-extension-framework.md#263-template-resolution) | `view` → `preg_replace` → trigger → render | 12 node |

---

## 11. Tra cứu theo tình huống

### Muốn hiểu một request đi qua những đâu?
→ **D-01** (bootstrap), **D-63** (event trigger), **D-70** (template resolution)

### Muốn rebuild catalog
→ **D-03** (listing), **D-04** (detail), **D-05** (search), **D-06** (review), **D-07** (SEO), **D-41** (category path)

### Muốn rebuild customer
→ **D-08** (register), **D-09** (login), **D-10** (password), **D-11** (address), **D-13** (return), **D-16** (GDPR)

### Muốn rebuild cart/checkout
→ **D-17** (add), **D-18** (update), **D-19** (coupon), **D-20/21/22** (3 loại checkout), **D-23** (step router)

### Muốn rebuild order
→ **D-24** (2-bit model), **D-25** (placement), **D-26/27** (callback), **D-28** (admin status), **D-31** (state), **D-42** (transition)

### Muốn rebuild payment/shipping
→ **D-25** (COD), **D-26/27** (callback), **D-59** (tax)

### Muốn rebuild admin
→ **D-34** (login), **D-35** (product save), **D-36** (order status), **D-37** (customer), **D-38** (coupon), **D-39/60** (permission), **D-51** (settings), **D-55** (permission save), **D-56** (layout), **D-57** (report), **D-58** (backup)

### Muốn rebuild CMS
→ **D-43** (article), **D-44** (comment), **D-45** (antispam)

### Muốn rebuild email
→ **D-46** (customer), **D-47** (GDPR), **D-48** (return), **D-49** (subscription), **D-50** (transaction)

### Muốn rebuild extension
→ **D-62** (install), **D-63** (event), **D-65** (module), **D-66** (installer), **D-67** (cron), **D-68** (lifecycle), **D-69** (event matching)

### Muốn hiểu bug/defect
→ **D-40** (product save không transaction), **D-64** (OCMOD không tồn tại), **D-24** (2-bit status bug), **D-27** (callback fail)

---

## 12. Khoảng trống — use case chưa có sơ đồ

Các luồng sau **chưa được vẽ sơ đồ** (đã có đặc tả text trong file domain, nhưng nếu cần hình ảnh thì phải bổ sung):

| Domain | Use case thiếu sơ đồ | File đặc tả |
|---|---|---|
| Catalog | Manufacturer page, Specials, Compare, Related, Information/contact, CMS topic page | `01-catalog.md` §6-§12 |
| Customer | Wishlist, Download, Newsletter, Transactions (store credit), 2FA chi tiết, Customer activity | `02-customer.md` §9, §12-§13, §17, §19 |
| Cart | Remove item, Reward points (dead code) | `03-cart-checkout.md` §4, §6 |
| Order | Invoice number generation, Download entitlement, Stock restore chi tiết | `04-order-payment-shipping.md` §3, §12 |
| Admin | Category CRUD, Manufacturer CRUD, Review moderation, Filter/Attribute/Option CRUD, Download CRUD, Subscription plan CRUD, Report chi tiết từng loại | `05-admin-catalog-sales.md` §4-§5, §13 |
| Admin CMS | Topic CRUD, Article rating aggregation | `05b-admin-cms-mail.md` A3, A5 |
| Settings | Currency CRUD, Country/Zone CRUD, Geo zone, Order/Return status CRUD, SEO URL CRUD, Translation CRUD, Task/Cron CRUD | `06-admin-settings-design.md` §3, §6, §9 |
| Extension | Marketplace install, Theme override, API auth, Cache engines, Session engines, DB drivers, Mail SMTP, Image resize | `07-extension-framework.md` §7-§18 |

> Nếu cần bổ sung, mỗi sơ đồ mới nên theo cùng format: sequence cho luồng chính, flowchart cho quyết định, state cho vòng đời.

---

## 13. Quy ước đọc sơ đồ

| Ký hiệu trong sơ đồ | Nghĩa |
|---|---|
| `A->>B: message` | Gọi đồng bộ |
| `A-->>B: message` | Trả về / async |
| `alt` / `else` / `end` | Rẽ nhánh |
| `loop` / `end` | Lặp |
| `opt` / `end` | Tùy chọn |
| `Note over A,B: text` | Ghi chú |
| `A[text]` (flowchart) | Hành động |
| `A{text}` (flowchart) | Quyết định |
| `A([text])` (flowchart) | Bắt đầu/kết thúc |
| `[*] --> State` (state) | Trạng thái đầu |
| `State --> [*]` (state) | Trạng thái cuối |

---

## 14. Cách render

Các sơ đồ dùng cú pháp **Mermaid**. Render được trên:
- GitHub / GitLab (tự động)
- VS Code + extension "Markdown Preview Mermaid Support"
- Obsidian, Notion (paste)
- [mermaid.live](https://mermaid.live) (paste trực tiếp)
- CLI: `mmdc -i file.md -o out.svg` (mermaid-cli)

> Tất cả 70 sơ đồ đã được kiểm tra cú pháp: không có tab, không có `subgraph` thiếu `end`, code fence cân bằng.
