# Danh mục sơ đồ — Lunar PHP BA Spec

> Tra cứu nhanh toàn bộ **92 sơ đồ Mermaid** trong bộ đặc tả. Mỗi mục có: ID, loại, vị trí (file:dòng + anchor), mô tả.
>
> Cách dùng: mở file tương ứng, dùng anchor để nhảy đúng mục; hoặc dùng cột "Dòng" để tìm trong editor.
>
> **Xem riêng theo loại:**
> - [`flowcharts-only.md`](flowcharts-only.md) — 29 flowchart
> - [`sequences-only.md`](sequences-only.md) — 55 sequence diagram
> - [`states-only.md`](states-only.md) — 4 state diagram

---

## 1. Tổng hợp

| Loại | Ký hiệu | Số lượng | Dùng để |
|---|---|---:|---|
| Sequence diagram | 🔵 `SEQ` | **55** | Luồng xử lý tuần tự giữa các thành phần |
| Flowchart | 🟢 `FLOW` | **29** | Logic rẽ nhánh / quyết định |
| State diagram | 🟠 `STATE` | **4** | Máy trạng thái (discount, cart, order, transaction) |
| ER diagram | 🟣 `ER` | **4** | Quan hệ dữ liệu |
| **Tổng** | | **92** | |

Phân bố theo file:

| File | 🔵 SEQ | 🟢 FLOW | 🟠 STATE | 🟣 ER | Tổng |
|---|---:|---:|---:|---:|---:|
| `00-overview.md` | 1 | 0 | 0 | 1 | 2 |
| `01-core-framework.md` | 6 | 5 | 0 | 0 | 11 |
| `02-catalog.md` | 7 | 3 | 0 | 1 | 11 |
| `03-pricing-discount-tax.md` | 6 | 5 | 1 | 0 | 12 |
| `04-cart-checkout.md` | 10 | 3 | 1 | 0 | 14 |
| `05-order-payment.md` | 6 | 3 | 2 | 0 | 11 |
| `06-customer-auth.md` | 7 | 4 | 0 | 1 | 12 |
| `07-admin-filament.md` | 6 | 3 | 0 | 1 | 10 |
| `08-extension-packages.md` | 6 | 3 | 0 | 0 | 9 |
| **Tổng** | **55** | **29** | **4** | **4** | **92** |

---

## 2. Nhóm A — Nền tảng & kiến trúc (`00-overview.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-01** | 🔵 SEQ | Vòng đời request (Laravel) | [00-overview.md:126](00-overview.md#3-vòng-đời-request-laravel) | Request → router → middleware → controller → manager → pipeline → action → DB → response |
| **D-02** | 🟣 ER | Quan hệ dữ liệu chính | [00-overview.md:369](00-overview.md#53-quan-hệ-chính) | Product, variant, price, cart, order, customer, discount, tax zone, collection |

---

## 3. Nhóm B — Core framework (`01-core-framework.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-03** | 🔵 SEQ | Service boot | [01-core-framework.md:5245](01-core-framework.md#211-service-boot) | `LunarServiceProvider::register()` + `boot()`: 21 binding, 19 observer, 7 command |
| **D-04** | 🔵 SEQ | Model resolution | [01-core-framework.md:5325](01-core-framework.md#212-model-resolution) | `ModelManifest` → interface → class → `modelClass()` |
| **D-05** | 🔵 SEQ | Pipeline execution (cart calculate) | [01-core-framework.md:5367](01-core-framework.md#213-pipeline-execution-cart-calculate) | 6 stage cart pipeline, passable mutation, `thenReturn` |
| **D-06** | 🔵 SEQ | Shipping options resolution | [01-core-framework.md:5455](01-core-framework.md#214-shipping-options-resolution-với-re-entrancy-guard) | `ShippingManifest::getOptions()` + re-entrancy guard |
| **D-07** | 🔵 SEQ | Event dispatch (login → cart associate) | [01-core-framework.md:5493](01-core-framework.md#215-event-dispatch-login--cart-associate) | Laravel `Login` event → `CartSessionAuthListener` |
| **D-08** | 🔵 SEQ | Attribute cast round-trip | [01-core-framework.md:5541](01-core-framework.md#216-attribute-cast-round-trip) | `attribute_data` JSON ↔ `AttributeData` object |
| **D-09** | 🟢 FLOW | Model manifest resolution | [01-core-framework.md:5589](01-core-framework.md#221-model-manifest-resolution) | Interface → registered class → fallback |
| **D-10** | 🟢 FLOW | Attribute cast | [01-core-framework.md:5610](01-core-framework.md#222-attribute-cast) | JSON decode → map attribute type → value object |
| **D-11** | 🟢 FLOW | Cart calculate short-circuit | [01-core-framework.md:5649](01-core-framework.md#223-cart-calculate-short-circuit) | `isCalculated()` → skip hoặc chạy pipeline |
| **D-12** | 🟢 FLOW | Shipping option resolution | [01-core-framework.md:5666](01-core-framework.md#224-shipping-option-resolution) | Override → manifest → null |
| **D-13** | 🟢 FLOW | Login cart association | [01-core-framework.md:5692](01-core-framework.md#225-login-cart-association) | Policy merge/override → merge lines → set user/customer |

---

## 4. Nhóm C — Catalog (`02-catalog.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-14** | 🔵 SEQ | Product create | [02-catalog.md:2110](02-catalog.md#211-product-create) | Admin tạo product: attribute_data, type, status draft, URL |
| **D-15** | 🔵 SEQ | Product publish | [02-catalog.md:2152](02-catalog.md#212-product-publish) | Status draft → published, channel sync, search index |
| **D-16** | 🔵 SEQ | Variant create (ProductOptionsWidget) | [02-catalog.md:2177](02-catalog.md#213-variant-create-từ-productoptionswidget) | Sinh variant từ tổ hợp option value, giá, SKU |
| **D-17** | 🔵 SEQ | Collection tree move | [02-catalog.md:2233](02-catalog.md#214-collection-tree-move) | Nested set move: `_lft`/`_rgt`/`parent_id` rebuild |
| **D-18** | 🔵 SEQ | URL generation | [02-catalog.md:2271](02-catalog.md#215-url-generation) | `HasUrls` → slug → `urls` table, uniqueness per language |
| **D-19** | 🔵 SEQ | Media upload | [02-catalog.md:2312](02-catalog.md#216-media-upload) | Spatie medialibrary: upload → conversion → primary |
| **D-20** | 🔵 SEQ | Search reindex | [02-catalog.md:2349](02-catalog.md#217-search-reindex) | Observer → Scout → Meilisearch |
| **D-21** | 🟢 FLOW | Product visibility resolution | [02-catalog.md:2386](02-catalog.md#221-product-visibility-resolution) | Status + channel + customer group + scheduling |
| **D-22** | 🟢 FLOW | Variant purchasability | [02-catalog.md:2420](02-catalog.md#222-variant-purchasability) | `isPurchasable()` + `canBeFulfilledAtQuantity()` |
| **D-23** | 🟢 FLOW | Collection tree | [02-catalog.md:2465](02-catalog.md#223-collection-tree) | Nested set traversal, sort |
| **D-24** | 🟣 ER | ER catalog | [02-catalog.md:2511](02-catalog.md#23-er-diagram) | 28 bảng catalog |

---

## 5. Nhóm D — Pricing, Discount, Tax (`03-pricing-discount-tax.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-25** | 🔵 SEQ | Price resolution | [03-pricing-discount-tax.md:3334](03-pricing-discount-tax.md#181-price-resolution) | Currency → customer group → base/group/price break → pipeline |
| **D-26** | 🔵 SEQ | Discount apply — AmountOff percentage | [03-pricing-discount-tax.md:3373](03-pricing-discount-tax.md#182-discount-apply--amountoff-percentage) | `checkDiscountConditions` → `getEligibleLines` → loop lines |
| **D-27** | 🔵 SEQ | Discount apply — BuyXGetY | [03-pricing-discount-tax.md:3429](03-pricing-discount-tax.md#183-discount-apply--buyxgety) | Conditions → reward qty → reward lines → free items |
| **D-28** | 🔵 SEQ | Tax breakdown — inclusive | [03-pricing-discount-tax.md:3491](03-pricing-discount-tax.md#184-tax-breakdown--inclusive) | `priceExTax = subTotal / (1 + pct)`, phân bổ amount cuối |
| **D-29** | 🔵 SEQ | Tax breakdown — exclusive | [03-pricing-discount-tax.md:3542](03-pricing-discount-tax.md#185-tax-breakdown--exclusive) | `result = subTotal * pct/100` |
| **D-30** | 🔵 SEQ | Coupon validation | [03-pricing-discount-tax.md:3570](03-pricing-discount-tax.md#186-coupon-validation) | `CouponValidator` → `Discount::active()->where(coupon)` |
| **D-31** | 🟢 FLOW | Pricing resolution decision tree | [03-pricing-discount-tax.md:3612](03-pricing-discount-tax.md#191-pricing-resolution-decision-tree) | base → group → price break → matched |
| **D-32** | 🟢 FLOW | Tax zone resolution | [03-pricing-discount-tax.md:3649](03-pricing-discount-tax.md#192-tax-zone-resolution) | postcode → state → country → default |
| **D-33** | 🟢 FLOW | Postcode matching (wildcard) | [03-pricing-discount-tax.md:3673](03-pricing-discount-tax.md#192-tax-zone-resolution) | Exact → LIKE first char → wildcard match count (cùng heading với D-32) |
| **D-34** | 🟢 FLOW | Discount eligibility — query pre-filter | [03-pricing-discount-tax.md:3690](03-pricing-discount-tax.md#193-discount-eligibility) | active → usable → channel → group → coupon → sort |
| **D-35** | 🟢 FLOW | Discount eligibility — type apply | [03-pricing-discount-tax.md:3709](03-pricing-discount-tax.md#193-discount-eligibility) | AmountOff vs BuyXGetY branch (cùng heading với D-34) |
| **D-36** | 🟠 STATE | Discount status | [03-pricing-discount-tax.md:3744](03-pricing-discount-tax.md#20-state-diagram--discount-status) | pending / scheduled / active / expired |

---

## 6. Nhóm E — Cart & Checkout (`04-cart-checkout.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-37** | 🔵 SEQ | Tạo cart (CartSession::current) | [04-cart-checkout.md:1962](04-cart-checkout.md#171-tạo-cart-cartsessioncurrent-với-auto_create) | session → user cart → create new |
| **D-38** | 🔵 SEQ | Thêm vào cart | [04-cart-checkout.md:2006](04-cart-checkout.md#172-thêm-vào-cart) | Validate → `GetExistingCartLine` → merge/tạo line → recalculate |
| **D-39** | 🔵 SEQ | Cập nhật line | [04-cart-checkout.md:2044](04-cart-checkout.md#173-cập-nhật-line) | Validate → `UpdateCartLine` → recalculate |
| **D-40** | 🔵 SEQ | Xóa line | [04-cart-checkout.md:2074](04-cart-checkout.md#174-xóa-line) | Validate → `RemovePurchasable` → recalculate |
| **D-41** | 🔵 SEQ | Set address | [04-cart-checkout.md:2103](04-cart-checkout.md#175-set-address) | `AddAddress` → xóa address cũ cùng type → tạo mới |
| **D-42** | 🔵 SEQ | Set shipping option | [04-cart-checkout.md:2135](04-cart-checkout.md#176-set-shipping-option) | `SetShippingOption` → lưu `shipping_option` identifier |
| **D-43** | 🔵 SEQ | Calculate | [04-cart-checkout.md:2169](04-cart-checkout.md#177-calculate) | 6 stage pipeline, mutation từng bước |
| **D-44** | 🔵 SEQ | Merge khi login | [04-cart-checkout.md:2237](04-cart-checkout.md#178-merge-khi-login) | `AssociateUser` → `MergeCart` → `merged_id` |
| **D-45** | 🔵 SEQ | Create order | [04-cart-checkout.md:2297](04-cart-checkout.md#179-create-order) | Validate → `CreateOrder` action → transaction → pipeline |
| **D-46** | 🔵 SEQ | Estimate shipping | [04-cart-checkout.md:2366](04-cart-checkout.md#1710-estimate-shipping) | calculate → `getEstimatedShipping` → override → calculate |
| **D-47** | 🟢 FLOW | Cart calculation pipeline | [04-cart-checkout.md:2406](04-cart-checkout.md#181-cart-calculation-pipeline) | 6 stage, dữ liệu vào/ra mỗi stage |
| **D-48** | 🟢 FLOW | Add-to-cart decision | [04-cart-checkout.md:2462](04-cart-checkout.md#182-add-to-cart-decision) | Validate → existing line? → merge/tạo |
| **D-49** | 🟢 FLOW | Order creation guard | [04-cart-checkout.md:2498](04-cart-checkout.md#183-order-creation-guard) | `hasCompletedOrders` + `allowMultipleOrders` |
| **D-50** | 🟠 STATE | Cart lifecycle | [04-cart-checkout.md:2536](04-cart-checkout.md#19-state-diagram--cart-lifecycle) | new → active → calculated → ordered → merged/pruned |

---

## 7. Nhóm F — Order & Payment (`05-order-payment.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-51** | 🔵 SEQ | Tạo order từ cart | [05-order-payment.md:2123](05-order-payment.md#181-tạo-order-từ-cart) | `CreateOrder` → transaction → 6 stage pipeline → mark discount |
| **D-52** | 🔵 SEQ | Offline payment authorize | [05-order-payment.md:2189](05-order-payment.md#182-offline-payment-authorize) | Tạo order nếu chưa có → set status → `placed_at` → event |
| **D-53** | 🔵 SEQ | Payment capture | [05-order-payment.md:2226](05-order-payment.md#183-payment-capture) | Driver `capture()` → transaction record |
| **D-54** | 🔵 SEQ | Refund | [05-order-payment.md:2264](05-order-payment.md#184-refund) | Driver `refund()` → transaction type refund |
| **D-55** | 🔵 SEQ | Status change | [05-order-payment.md:2303](05-order-payment.md#185-status-change) | Update status → mailer/notification hook |
| **D-56** | 🔵 SEQ | New customer job | [05-order-payment.md:2340](05-order-payment.md#186-new-customer-job) | `MarkAsNewCustomer` job → flag `new_customer` |
| **D-57** | 🟢 FLOW | Order creation pipeline | [05-order-payment.md:2375](05-order-payment.md#191-order-creation-pipeline) | 6 stage: fill → lines → addresses → shipping → cleanup → discount |
| **D-58** | 🟢 FLOW | Payment authorize decision | [05-order-payment.md:2431](05-order-payment.md#192-payment-authorize-decision) | Order exists? → status → placed |
| **D-59** | 🟢 FLOW | Draft vs placed | [05-order-payment.md:2477](05-order-payment.md#193-draft-vs-placed) | `placed_at` null → draft |
| **D-60** | 🟠 STATE | Order status | [05-order-payment.md:2507](05-order-payment.md#201-order-status) | awaiting-payment / payment-offline / payment-received / dispatched |
| **D-61** | 🟠 STATE | Transaction type | [05-order-payment.md:2546](05-order-payment.md#202-transaction-type) | intent / capture / refund |

---

## 8. Nhóm G — Customer & Auth (`06-customer-auth.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-62** | 🔵 SEQ | Customer registration | [06-customer-auth.md:1919](06-customer-auth.md#131-customer-registration-storefront--lunar-không-cung-cấp-đây-là-luồng-khuyến-nghị) | Storefront tự xây (Lunar không cung cấp) |
| **D-63** | 🔵 SEQ | Login + cart merge | [06-customer-auth.md:1960](06-customer-auth.md#132-login--cart-merge-chi-tiết) | Laravel auth → `Login` event → cart associate |
| **D-64** | 🔵 SEQ | Address create | [06-customer-auth.md:2029](06-customer-auth.md#133-address-create-customer-address-book) | Validate → default shipping/billing → observer |
| **D-65** | 🔵 SEQ | Customer group assignment | [06-customer-auth.md:2067](06-customer-auth.md#134-customer-group-assignment-product--group-với-scheduling) | Pivot `customer_group_product` với scheduling |
| **D-66** | 🔵 SEQ | Staff login (admin) | [06-customer-auth.md:2101](06-customer-auth.md#135-staff-login-admin-panel) | Filament login → guard `staff` → 2FA |
| **D-67** | 🔵 SEQ | Permission check | [06-customer-auth.md:2136](06-customer-auth.md#136-permission-check-vào-resource) | Policy → `canAccessPanel` → resource |
| **D-68** | 🔵 SEQ | Customer deletion (GDPR) | [06-customer-auth.md:2186](06-customer-auth.md#137-customer-deletion-gdpr-flow) | Soft delete → cascade addresses → giữ orders |
| **D-69** | 🟢 FLOW | Customer resolution | [06-customer-auth.md:2216](06-customer-auth.md#141-customer-resolution-storefront-session) | session → user → latestCustomer |
| **D-70** | 🟢 FLOW | Cart merge policy | [06-customer-auth.md:2241](06-customer-auth.md#142-cart-merge-policy) | merge vs override |
| **D-71** | 🟢 FLOW | Address default rules | [06-customer-auth.md:2279](06-customer-auth.md#143-address-default-rules) | 1 default shipping + 1 default billing |
| **D-72** | 🟢 FLOW | CustomerGroup default uniqueness | [06-customer-auth.md:2302](06-customer-auth.md#144-customergroup-default-uniqueness) | Observer đảm bảo 1 default |
| **D-73** | 🟣 ER | ER customer | [06-customer-auth.md:2316](06-customer-auth.md#15-er-diagram) | customer, group, address, user, country, state |

---

## 9. Nhóm H — Admin Filament (`07-admin-filament.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-74** | 🔵 SEQ | Admin login | [07-admin-filament.md:3644](07-admin-filament.md#231-sequence--admin-login) | Filament login page → guard → 2FA → panel |
| **D-75** | 🔵 SEQ | Product create + publish | [07-admin-filament.md:3693](07-admin-filament.md#232-sequence--product-create--publish) | Form → attribute → variant → price → media → publish |
| **D-76** | 🔵 SEQ | Order capture | [07-admin-filament.md:3762](07-admin-filament.md#233-sequence--order-capture) | Admin action → payment driver capture → transaction |
| **D-77** | 🔵 SEQ | Discount create | [07-admin-filament.md:3813](07-admin-filament.md#234-sequence--discount-create) | Form → type → conditions → limitations → coupon |
| **D-78** | 🔵 SEQ | Media upload | [07-admin-filament.md:3868](07-admin-filament.md#235-sequence--media-upload) | Spatie upload → conversion → primary |
| **D-79** | 🔵 SEQ | Settings save (TaxZone) | [07-admin-filament.md:3920](07-admin-filament.md#236-sequence--settings-save-ví-dụ-taxzone) | Form → model → cache clear |
| **D-80** | 🟢 FLOW | Navigation resolution | [07-admin-filament.md:3956](07-admin-filament.md#237-flowchart--navigation-resolution) | Permission → nav group → item |
| **D-81** | 🟢 FLOW | Permission check | [07-admin-filament.md:3998](07-admin-filament.md#238-flowchart--permission-check) | Policy → `canAccess` |
| **D-82** | 🟢 FLOW | Product form save | [07-admin-filament.md:4029](07-admin-filament.md#239-flowchart--product-form-save) | Validate → save → variant sync → media |
| **D-83** | 🟣 ER | ER admin tables | [07-admin-filament.md:4072](07-admin-filament.md#2310-er-diagram--admin-tables) | staff, permission, activity log |

---

## 10. Nhóm I — Extension packages (`08-extension-packages.md`)

| ID | Loại | Sơ đồ | Vị trí | Mô tả |
|---|---|---|---|---|
| **D-84** | 🔵 SEQ | Stripe payment (happy path) | [08-extension-packages.md:3451](08-extension-packages.md#f31-stripe-payment-happy-path-policy--automatic) | createIntent → confirm → authorize → capture |
| **D-85** | 🔵 SEQ | Stripe webhook | [08-extension-packages.md:3509](08-extension-packages.md#f32-stripe-webhook) | Verify signature → idempotent → order status |
| **D-86** | 🔵 SEQ | PayPal capture | [08-extension-packages.md:3567](08-extension-packages.md#f33-paypal-capture) | createOrder → capture → transaction |
| **D-87** | 🔵 SEQ | Opayo 3DS | [08-extension-packages.md:3615](08-extension-packages.md#f34-opayo-3ds) | 3DS challenge → callback → authorize |
| **D-88** | 🔵 SEQ | Shipping option resolution | [08-extension-packages.md:3680](08-extension-packages.md#f35-shipping-option-resolution) | Zone → rate → option |
| **D-89** | 🔵 SEQ | Search indexing | [08-extension-packages.md:3742](08-extension-packages.md#f36-search-indexing) | Observer → Scout → Meilisearch |
| **D-90** | 🟢 FLOW | Payment method selection | [08-extension-packages.md:3779](08-extension-packages.md#f41-payment-method-selection) | Config → driver → eligibility |
| **D-91** | 🟢 FLOW | Shipping rate resolution | [08-extension-packages.md:3841](08-extension-packages.md#f42-shipping-rate-resolution) | Zone match → weight/price tier → cost |
| **D-92** | 🟢 FLOW | Webhook processing | [08-extension-packages.md:3921](08-extension-packages.md#f43-webhook-processing) | Verify → idempotency → dispatch |

---

## 11. Tra cứu theo tình huống

### Muốn hiểu một request đi qua những đâu?
→ **D-01** (request lifecycle), **D-03** (service boot), **D-05** (pipeline execution)

### Muốn rebuild catalog
→ **D-14** (product create), **D-15** (publish), **D-16** (variant), **D-17** (collection tree), **D-18** (URL), **D-19** (media), **D-21** (visibility), **D-22** (purchasability), **D-24** (ER)

### Muốn rebuild pricing
→ **D-25** (price resolution), **D-31** (decision tree)

### Muốn rebuild discount
→ **D-26** (AmountOff), **D-27** (BuyXGetY), **D-30** (coupon), **D-34/35** (eligibility), **D-36** (status)

### Muốn rebuild tax
→ **D-28** (inclusive), **D-29** (exclusive), **D-32** (zone), **D-33** (postcode)

### Muốn rebuild cart
→ **D-37** (create), **D-38** (add), **D-39** (update), **D-40** (remove), **D-41** (address), **D-42** (shipping), **D-43** (calculate), **D-44** (merge), **D-47** (pipeline), **D-50** (lifecycle)

### Muốn rebuild checkout/order
→ **D-45** (create order), **D-51** (order from cart), **D-57** (pipeline), **D-59** (draft vs placed), **D-60** (status)

### Muốn rebuild payment
→ **D-52** (offline), **D-53** (capture), **D-54** (refund), **D-58** (authorize), **D-61** (transaction), **D-84** (Stripe), **D-85** (webhook), **D-86** (PayPal), **D-87** (Opayo)

### Muốn rebuild customer/auth
→ **D-62** (register), **D-63** (login+merge), **D-64** (address), **D-66** (staff login), **D-67** (permission), **D-68** (GDPR), **D-69** (resolution), **D-70** (merge policy), **D-73** (ER)

### Muốn rebuild admin
→ **D-74** (login), **D-75** (product), **D-76** (order capture), **D-77** (discount), **D-78** (media), **D-79** (settings), **D-80** (nav), **D-81** (permission), **D-82** (form save), **D-83** (ER)

### Muốn rebuild extension
→ **D-03** (service boot), **D-06** (shipping manifest), **D-84→D-92** (packages)

### Muốn hiểu bug/defect
→ **D-11** (cart short-circuit), **D-49** (order guard), **D-58** (authorize decision), **D-70** (merge policy)

---

## 12. Khoảng trống — use case chưa có sơ đồ

| Domain | Use case thiếu sơ đồ | File đặc tả |
|---|---|---|
| Catalog | Product delete/restore, attribute group CRUD, product option CRUD, product association, tag | `02-catalog.md` |
| Pricing | Price break update, currency CRUD, customer group price | `03-pricing-discount-tax.md` |
| Discount | Discount limitation/exclusion UI, coupon generation | `03-pricing-discount-tax.md` |
| Cart | Prune carts, cart line modifier, cart address update | `04-cart-checkout.md` |
| Order | Order line edit, order address edit, order delete | `05-order-payment.md` |
| Customer | Customer update, customer group CRUD, address update/delete | `06-customer-auth.md` |
| Admin | Collection CRUD, brand CRUD, customer CRUD, staff CRUD, tax zone CRUD, currency CRUD, channel CRUD, language CRUD, tag CRUD, attribute CRUD, product option CRUD, activity log view | `07-admin-filament.md` |
| Extension | PayPal webhook, Opayo webhook, Meilisearch config, shipping zone CRUD | `08-extension-packages.md` |

> Nếu cần bổ sung, mỗi sơ đồ mới nên theo cùng format: sequence cho luồng chính, flowchart cho quyết định, state cho vòng đời.

---

## 13. Quy ước đọc sơ đồ

| Ký hiệu | Nghĩa |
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

> Tất cả 92 sơ đồ đã được kiểm tra cú pháp: không có tab, không có `subgraph` thiếu `end`, code fence cân bằng.
>
> **Lưu ý anchor:** một số heading chứa 2 sơ đồ (ví dụ `### 19.2 Tax zone resolution` có D-32 và D-33) — cả hai dùng chung anchor của heading. Dùng cột "Dòng" để phân biệt chính xác.
