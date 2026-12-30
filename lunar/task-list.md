# Task List — Rebuild Lunar PHP

> Danh sách công việc chi tiết cho coding agent, chia từ `09-rebuild-guide.md`.
>
> **Cách dùng:** đọc phase theo thứ tự; mỗi task có ID, spec tham chiếu, deliverable, tiêu chí hoàn thành, phụ thuộc và effort. Đánh dấu `[x]` khi xong.
>
> **Quy ước effort:** `S` ≤ 0.5 ngày · `M` 0.5–2 ngày · `L` 2–5 ngày · `XL` > 5 ngày (nên tách).

---

## 0. Tổng quan

| Phase | Tên | Số task | Effort ước tính | Milestone |
|---|---|---:|---:|---|
| -1 | Setup | 5 | 3–5 ngày | M0: repo chạy được |
| 0 | Foundation | 19 | 15–20 ngày | M1: login + config + money |
| 1 | Catalog | 20 | 20–25 ngày | M2: product publish + storefront query |
| 2 | Pricing/Discount/Tax | 18 | 18–22 ngày | M3: giá + thuế + discount đúng |
| 3 | Cart/Checkout | 20 | 20–25 ngày | M4: giỏ hàng tính tiền đúng |
| 4 | Order/Payment | 18 | 15–20 ngày | M5: đặt đơn COD end-to-end |
| 5 | Admin | 15 | 25–30 ngày | M6: admin CRUD đầy đủ |
| 6 | Extension | 12 | 20–25 ngày | M7: thanh toán online + shipping |
| X | Cross-cutting | 10 | 15–20 ngày | M8: production-ready |
| **Tổng** | | **137** | **~150–190 ngày** | |

> Effort là cho **1 dev senior** đã đọc spec. Có thể song song hoá theo bảng §9.

---

## 1. Phase -1 — Setup

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-001** | Chọn ngôn ngữ/framework đích + viết ADR | `09` §2 | `docs/adr/001-stack.md` | ADR ghi rõ: ngôn ngữ, framework, ORM, queue, cache, search, admin UI; lý do; trade-off | — | S |
| **T-002** | Khởi tạo repo + CI | — | Repo + pipeline | CI chạy: lint, typecheck, unit test, build; fail nếu coverage < 80% | T-001 | S |
| **T-003** | Docker compose dev env | — | `docker-compose.yml` | `docker compose up` lên được: DB (Postgres/MySQL), Redis, Meilisearch, mailhog | T-001 | S |
| **T-004** | Cấu trúc thư mục domain | `09` §2.2 | Skeleton | Có thư mục: catalog, pricing, cart, order, payment, customer, admin, shared; mỗi module có `domain/`, `application/`, `infrastructure/` | T-001 | S |
| **T-005** | Quy ước code | — | `docs/conventions.md` | Naming, error format, logging format, commit format, branch strategy, PR template | T-001 | S |

**Milestone M0:** repo clone → `docker compose up` → CI xanh → có thể bắt đầu code.

---

## 2. Phase 0 — Foundation

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-010** | Money value object | `00` §4.3, `03` §2 | `Money` class | `Money(int value, Currency, unitQuantity)`; `decimal()`, `unitDecimal()`, `formatted()`, `add()`, `subtract()`, `multiply()`; test round-trip với 0/1/2/3 decimal places | T-005 | M |
| **T-011** | Currency entity + migration + default | `03` §3 | `currencies` table + `Currency` entity | Cột: code, name, exchange_rate, decimal_places, enabled, default; `getDefault()` memoized; seed USD/EUR/GBP | T-010 | S |
| **T-012** | Currency formatter | `03` §17 | `PriceFormatter` | Format theo locale; `$1,234.56`; test 0/2/3 decimals | T-011 | S |
| **T-013** | Channel + channelables | `02` §12 | `channels`, `channelables` | Cột: name, handle, url, default, enabled; pivot có enabled/starts_at/ends_at; `getDefault()`; scope `channel()` | T-011 | M |
| **T-014** | Language + translations | `02` §13 | `languages` + `HasTranslations` | Cột: code, name, default, enabled; `translate(attr, lang)`, `translateAttribute(handle)`; fallback default; test missing key | T-013 | M |
| **T-015** | Customer group + pivot | `06` §2 | `customer_groups`, `customer_group_product` | Cột: name, handle, default, enabled; pivot: purchasable, visible, enabled, starts_at, ends_at; `getDefault()`; observer đảm bảo 1 default (F-23) | T-014 | M |
| **T-016** | Tax class + rate + rate amount | `03` §13 | `tax_classes`, `tax_rates`, `tax_rate_amounts` | Cột theo schema; `TaxRateAmount` gắn `tax_class_id` + percentage; `getDefault()` cho tax class | T-015 | M |
| **T-017** | Tax zone + 4 bảng con | `03` §13 | `tax_zones`, `tax_zone_countries/states/postcodes/customer_groups` | Cột theo schema; `getDefault()`; relation `taxAmounts()`, `taxRates()` | T-016 | M |
| **T-018** | Config/setting service | `06` §1 | `SettingService` | Key-value theo channel/store; cache; `get(key, default)`, `set(key, value)`; test override | T-014 | M |
| **T-019** | Cache service (in-request memoization) | `01` §7 | `Blink`-like | `once(key, fn)`, `forget(key)`, `flush()`; thread-safe nếu cần | T-018 | S |
| **T-020** | Event bus | `01` §11 | `EventBus` | `dispatch(event)`, `listen(event, handler)`, priority; test order + payload | T-018 | M |
| **T-021** | Activity log | `01` §12 | `activity_log` + `LogsActivity` | Cột: log_name, description, subject, causer, properties, event; log create/update/delete; test | T-020 | M |
| **T-022** | Auth: customer | `06` §8 | Customer auth | Register, login, logout, password reset; session; `latestCustomer()`; test | T-015 | L |
| **T-023** | Auth: staff | `06` §10 | Staff auth | Login, logout, 2FA (TOTP), password reset; guard riêng; test | T-022 | M |
| **T-024** | Permission model | `06` §9 | Permission | Role + permission; `can(permission)`; policy; test deny/allow | T-023 | M |
| **T-025** | Country/State seed | `06` §5 | `countries`, `states` | Seed ISO2/ISO3, states; `postcode_required` nếu có | T-014 | S |
| **T-026** | Base repository/entity pattern | `09` §2.3 | `BaseRepository`, `BaseEntity` | CRUD generic; `find`, `all`, `create`, `update`, `delete`; soft delete; test | T-005 | M |
| **T-027** | Error/exception hierarchy | `01` §15 | Exception classes | `DomainException`, `ValidationException`, `NotFoundException`, `ConflictException`; error code; test | T-026 | S |
| **T-028** | Logging + correlation ID | — | `Logger` | Structured JSON log; correlation id per request; context (user, channel); test | T-027 | S |

**Milestone M1:** login được (customer + staff), đọc/ghi config, money format đúng, tax zone tạo được.

---

## 3. Phase 1 — Catalog

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-030** | ProductType + mapped attributes | `02` §4 | `product_types` + `ProductType` | Cột: name; relation `mappedAttributes`; validate `attribute_data` theo type | T-031 | M |
| **T-031** | Attribute + AttributeGroup + `attribute_data` cast | `02` §5, F-02 | `attributes`, `attribute_groups`, `attributables` + cast | 9 attribute type (Text, TranslatedText, Number, Toggle, Dropdown, ListField, File, YouTube, Vimeo); `attribute_data` JSON `{handle: {lang: value}}`; `translateAttribute()`; test round-trip | T-014 | L |
| **T-032** | Product entity + migration | `02` §2 | `products` + `Product` | Cột: product_type_id, status (draft/published), attribute_data, brand_id, timestamps, deleted_at; soft delete; `recordTitle()` | T-030 | M |
| **T-033** | ProductVariant entity + migration | `02` §3 | `product_variants` + `ProductVariant` | Cột: product_id, tax_class_id, tax_ref, unit_quantity, sku/gtin/mpn/ean, dimensions, shippable, stock, backorder, purchasable, attribute_data, quantity_increment, min_quantity; `Purchasable` contract; `isPurchasable()`, `canBeFulfilledAtQuantity()`, `getTotalInventory()` | T-032 | L |
| **T-034** | ProductOption + ProductOptionValue + pivot | `02` §7 | `product_options`, `product_option_values`, `product_option_value_product_variant`, `product_product_option` | Option type; value position; variant mapping; test | T-033 | M |
| **T-035** | CollectionGroup + Collection (nested set) | `02` §6, F-08 | `collection_groups`, `collections` | Nested set `_lft`/`_rgt`/`parent_id`; `makeRoot`, `appendToNode`, `prependToNode`, `afterNode`, `beforeNode`, `delete`, `restore`; chống cycle; test move | T-032 | L |
| **T-036** | Collection product pivot + sort | `02` §6 | `collection_product` | Pivot position; sort by custom/price/sku; test | T-035 | M |
| **T-037** | Brand + pivots | `02` §6 | `brands`, `brand_collection`, `brand_discount` | Cột theo schema; relation; test | T-032 | S |
| **T-038** | ProductAssociation | `02` §8 | `product_associations` | Type: cross-sell, up-sell, alternate; parent/target; `associate()`, `dissociate()`; test | T-032 | S |
| **T-039** | Media (upload, conversion, primary) | `02` §9, F-19 | `media`, `media_product_variant` | Upload; conversion small/medium/large; primary flag; `media_product_variant` pivot position; fallback thumbnail; test | T-033 | L |
| **T-040** | URL/SEO | `02` §10, F-18 | `urls` + `HasUrls` | Slug generation; uniqueness per language/channel; `UrlObserver`; route resolution; test duplicate slug | T-032 | M |
| **T-041** | Tag + taggables | `02` §11 | `tags`, `taggables` | Polymorphic; `HasTags`; test | T-032 | S |
| **T-042** | Product visibility query | `02` §2, F-06 | Query scope | Status + channel + customer group + scheduling + soft delete; test matrix | T-037 | M |
| **T-043** | Variant purchasability | `02` §3, F-07 | `isPurchasable()` + `canBeFulfilledAtQuantity()` | Test: trashed, draft product, stock 0, backorder, always | T-033 | S |
| **T-044** | Search indexing | `02` §15, F-20 | Indexer | Index product/variant/collection/brand; reindex on save; test | T-042 | M |
| **T-045** | Catalog API: list/detail | `09` §5.1 | `GET /api/products`, `GET /api/products/{id}` | Filter, sort, pagination, channel/language; response shape; test | T-042 | M |
| **T-046** | Catalog API: collection tree | `09` §5.1 | `GET /api/collections` | Tree structure; channel filter; test | T-035 | S |
| **T-047** | Catalog API: search | `09` §5.1 | `GET /api/search` | Keyword, filter, sort; test | T-044 | M |
| **T-048** | Seed data | — | Seeder | 10 product (variant, price break, collection), 3 collection, 2 brand, 5 attribute | T-045 | S |
| **T-049** | Catalog tests | `02` §22 | Test suite | Coverage ≥ 80% cho catalog domain | T-045 | M |

**Milestone M2:** admin tạo product → publish → storefront query được; collection tree hoạt động; search trả kết quả.

---

## 4. Phase 2 — Pricing, Discount, Tax

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-050** | Price entity + migration | `03` §4 | `prices` + `Price` | Cột: priceable_type/id, currency_id, customer_group_id, price, compare_price, min_quantity; `priceExTax()`, `priceIncTax()`, `comparePriceIncTax()`; test | T-033 | M |
| **T-051** | Pricing resolution algorithm | `03` §5, F-09 | `PricingService` | base → group → price break → matched; `MissingCurrencyPriceException`; `PricingResponse`; test 6 case | T-050 | L |
| **T-052** | Price break | `03` §6 | Price break | `min_quantity`; qty ảnh hưởng matched; test | T-051 | S |
| **T-053** | Customer group pricing | `03` §7 | Group price | Cheapest group price; resolve groups từ user → customers → default; test | T-051 | M |
| **T-054** | Pricing pipeline hook | `03` §5 | Pipeline | Chèn stage sau resolve; test | T-051 | S |
| **T-055** | Discount entity + discountable | `03` §8, §9 | `discounts`, `discountables`, `discount_purchasables`, `discount_user`, `customer_discount`, `customer_group_discount`, `collection_discount`, `brand_discount`, `cart_line_discount` | Cột theo schema; `discountable` polymorphic type condition/exclusion/limitation/reward; test | T-015 | L |
| **T-056** | Discount status computation | `03` §8, ST-01 | `getStatusAttribute()` | active/pending/expired/scheduled; test mọi cặp date | T-055 | S |
| **T-057** | Discount scopes | `03` §8 | Query scopes | `active`, `usable`, `products`, `productVariants`, `collections`, `brands`, `channel`, `customerGroup`; test | T-056 | M |
| **T-058** | DiscountManager: getDiscounts | `03` §10, F-12 | `getDiscounts(cart)` | Full query logic; coupon match; priority order; cache key; test | T-057 | L |
| **T-059** | DiscountManager: apply | `03` §10, F-13 | `apply(cart)` | Loop discount; `stop` semantics; `markAsUsed`; test | T-058 | M |
| **T-060** | AmountOff: fixed | `03` §11 | `applyFixedValue` | Per-currency; proportional distribution; spillover; clamp; skip if bigger discount; test | T-059 | L |
| **T-061** | AmountOff: percentage | `03` §11 | `applyPercentage` | `round(subTotal * pct/100)`; skip if bigger; test | T-059 | M |
| **T-062** | BuyXGetY | `03` §12, F-27 | `BuyXGetY` | Conditions; reward qty; reward lines sort; allocation; auto-add rewards; test | T-059 | XL |
| **T-063** | Coupon validator | `03` §16 | `CouponValidator` | Validate code; test | T-058 | S |
| **T-064** | Tax engine: zone resolution | `03` §13, F-10, F-11 | `GetTaxZone` | postcode → state → country → default; wildcard postcode; test | T-017 | L |
| **T-065** | Tax engine: breakdown | `03` §13, F-28, F-29 | `getBreakdown()` | Inclusive/exclusive; multi-rate; last-amount correction; rounding; test | T-064 | L |
| **T-066** | Price formatter | `03` §17 | `DefaultPriceFormatter` | Locale; symbol left/right; decimal places; test | T-012 | S |
| **T-067** | Pricing/discount/tax tests | `03` §23 | Test suite | Coverage ≥ 80%; test mọi edge case §22 | T-065 | M |

**Milestone M3:** resolve giá đúng theo customer group + qty; apply AmountOff + BuyXGetY; tính tax inclusive/exclusive đúng.

---

## 5. Phase 3 — Cart & Checkout

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-070** | Cart entity + migration | `04` §2 | `carts` + `Cart` | Cột: user_id, customer_id, merged_id, currency_id, channel_id, tax_zone_id, order_id, coupon_code, completed_at, meta; computed properties; `isCalculated()`; `cacheProperties()` | T-051 | L |
| **T-071** | CartLine entity | `04` §3 | `cart_lines` + `CartLine` | Cột: cart_id, purchasable_type/id, quantity, meta; computed: unitPrice, subTotal, discountTotal, taxAmount, total, taxBreakdown | T-070 | M |
| **T-072** | CartAddress entity | `04` §4 | `cart_addresses` + `CartAddress` | Cột: type (shipping/billing), address fields; `toArray()`; tax breakdown runtime | T-070 | M |
| **T-073** | CartSessionManager | `04` §5, F-21 | `CartSessionManager` | `current()`, `fetchOrCreate()`, `manager()`, `use()`, `forget()`, `associate()`, `createOrder()`, `setChannel()`, `setCurrency()`, `getShippingOptions()`, `estimateShipping()`; test | T-070 | L |
| **T-074** | Cart action: add | `04` §6, F-15 | `AddOrUpdatePurchasable` | Validate; `GetExistingCartLine`; merge/tạo; test | T-071 | M |
| **T-075** | Cart action: update/remove | `04` §6, F-22, F-23 | `UpdateCartLine`, `RemovePurchasable` | Validate; update/delete; test | T-074 | S |
| **T-076** | Cart action: address | `04` §6, F-24 | `AddAddress` | Xóa address cũ cùng type; tạo mới; test | T-072 | S |
| **T-077** | Cart action: shipping option | `04` §6, F-25 | `SetShippingOption` | Lưu identifier; test | T-087 | S |
| **T-078** | Cart pipeline: CalculateLines | `04` §7, F-14 | `CalculateLines` | `unitPrice` từ `GetUnitPrice`; `subTotal = round(unitPrice * qty)`; reset discount/tax/total | T-071 | M |
| **T-079** | Cart pipeline: ApplyShipping | `04` §7 | `ApplyShipping` | `shippingBreakdown` từ option; address totals | T-077 | S |
| **T-080** | Cart pipeline: ApplyDiscounts | `04` §7 | `ApplyDiscounts` | Reset; `DiscountManager.apply`; test | T-059 | S |
| **T-081** | Cart pipeline: CalculateTax | `04` §7 | `CalculateTax` | Per line; shipping tax; `taxBreakdown` group by identifier | T-065 | L |
| **T-082** | Cart pipeline: Calculate | `04` §7 | `Calculate` | subTotal, subTotalDiscounted, discountTotal, total | T-081 | S |
| **T-083** | Cart validation | `04` §9 | Validators | Quantity, stock, availability, shipping option, order creation; exception messages; test | T-082 | M |
| **T-084** | Fingerprint | `04` §10 | `GenerateFingerprint` | sha1 của lines + user + currency + coupon; `checkFingerprint()`; test | T-082 | S |
| **T-085** | Cart merge | `04` §11, F-21 | `MergeCart` | merge/override; meta diff; `merged_id`; test | T-073 | M |
| **T-086** | Cart prune | `04` §12 | Prune command | `PruneAfter`, `WithoutOrders`, `WhereNotMerged`; config interval; test | T-073 | S |
| **T-087** | Shipping manifest | `04` §13 | `ShippingManifest` | `addOption`, `getOptions`, `getShippingOption`; re-entrancy guard; test | T-073 | M |
| **T-088** | Cart API | `09` §5.1 | 8 endpoint | GET cart, POST/PATCH/DELETE lines, addresses, shipping options, coupon; test | T-087 | L |
| **T-089** | Cart tests | `04` §23 | Test suite | Coverage ≥ 80%; test pipeline order | T-088 | M |

**Milestone M4:** thêm giỏ, tính tiền đúng, áp coupon, chọn shipping, merge khi login.

---

## 6. Phase 4 — Order & Payment

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-090** | Order entity + migration | `05` §2 | `orders` + `Order` | Cột: user_id, customer_id, channel_id, new_customer, status, reference, customer_reference, sub_total, discount_total, discount_breakdown, shipping_total, shipping_breakdown, tax_breakdown, tax_total, total, notes, currency_code, compare_currency_code, exchange_rate, placed_at, meta, cart_id, fingerprint; `isDraft()`, `isPlaced()` | T-082 | L |
| **T-091** | OrderLine entity | `05` §3 | `order_lines` + `OrderLine` | Cột: order_id, purchasable_type/id, type, description, option, identifier, unit_price, unit_quantity, quantity, sub_total, discount_total, tax_breakdown, tax_total, total, notes, meta | T-090 | M |
| **T-092** | OrderAddress entity | `05` §4 | `order_addresses` + `OrderAddress` | Snapshot; type shipping/billing | T-090 | S |
| **T-093** | Order pipeline: FillOrderFromCart | `05` §5, F-17 | `FillOrderFromCart` | Fill từ cart; status = draft; reference = null; save; generate reference | T-090 | M |
| **T-094** | Order pipeline: CreateOrderLines | `05` §5 | `CreateOrderLines` | Match meta diff; fill all fields; test | T-093 | M |
| **T-095** | Order pipeline: CreateOrderAddresses | `05` §5 | `CreateOrderAddresses` | Copy cart addresses; test | T-092 | S |
| **T-096** | Order pipeline: CreateShippingLine | `05` §5 | `CreateShippingLine` | type=shipping, qty=1; test | T-094 | S |
| **T-097** | Order pipeline: CleanUpOrderLines | `05` §5 | `CleanUpOrderLines` | Signature md5; delete stale; **dùng soft delete** (defect #33) | T-094 | S |
| **T-098** | Order pipeline: MapDiscountBreakdown | `05` §5 | `MapDiscountBreakdown` | Map cart line → order line; lưu JSON | T-094 | M |
| **T-099** | Order reference generator | `05` §6 | `OrderReferenceGenerator` | Format prefix + pad; **dùng sequence/ULID** (defect #32) | T-093 | S |
| **T-100** | Order statuses | `05` §7, ST-03 | Status config | awaiting-payment, payment-offline, payment-received, dispatched; **thêm transition whitelist** (defect #30) | T-090 | M |
| **T-101** | Payment manager + interface | `05` §9, §10 | `PaymentManager`, `PaymentTypeInterface` | `authorize()`, `capture()`, `refund()`, `getPaymentChecks()`; driver resolution; test | T-090 | M |
| **T-102** | OfflinePayment | `05` §11, F-32 | `OfflinePayment` | Authorize: tạo order nếu chưa; set status; `placed_at`; **tạo transaction** (defect #21) | T-101 | M |
| **T-103** | Transaction entity | `05` §8, ST-04 | `transactions` + `Transaction` | Cột: parent_transaction_id, order_id, success, type, driver, amount, reference, status, notes, card_type, last_four, meta, captured_at; **bigint amount** (defect #34); relation parent/children | T-101 | M |
| **T-104** | Discount consumption (idempotent) | `05` §13 | `markAsUsed` | `alreadyConsumed`; retry không double-consume; test | T-099 | M |
| **T-105** | Order status change + email hook | `05` §7 | Status change | Update status; dispatch event; mailer hook; test | T-100 | M |
| **T-106** | Order API | `09` §5.1 | `GET /api/orders`, `/api/orders/{id}` | Auth; list/detail; test | T-105 | M |
| **T-107** | Order tests | `05` §24 | Test suite | Coverage ≥ 80%; test pipeline order + idempotency | T-106 | M |

**Milestone M5:** đặt được đơn COD end-to-end; order snapshot đúng; retry không double-consume discount.

---

## 7. Phase 5 — Admin

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-110** | Admin auth + permission | `06` §9, §10, F-25 | Admin auth | Login, 2FA, permission check, 403; test | T-024 | M |
| **T-111** | Admin shell | `07` §1, §2, F-24 | Layout + nav | Sidebar, nav group, cluster, badge; responsive | T-110 | M |
| **T-112** | Resource: Product | `07` §3, F-26 | Product CRUD | Form: attribute, variant, price, media, SEO, channel, group; table; filter; action publish/unpublish; test | T-049 | XL |
| **T-113** | Resource: ProductVariant | `07` §3 | Variant CRUD | Form: SKU, price, stock, dimensions, option value; test | T-112 | L |
| **T-114** | Resource: Collection | `07` §3 | Collection CRUD | Tree UI; move; sort products; test | T-036 | L |
| **T-115** | Resource: Brand | `07` §3 | Brand CRUD | Form; media; test | T-037 | S |
| **T-116** | Resource: Customer | `07` §3 | Customer CRUD | Form; address; group; order history; test | T-022 | L |
| **T-117** | Resource: Order | `07` §3, F-33 | Order management | List; view; capture; refund; status change; note; resend email; test | T-105 | XL |
| **T-118** | Resource: Discount | `07` §3, F-34 | Discount CRUD | Type; conditions; limitations; exclusions; coupon; schedule; test | T-062 | L |
| **T-119** | Resource: Tax | `07` §3, F-36 | Tax CRUD | Tax class, rate, zone, country/state/postcode/customer group; test | T-065 | L |
| **T-120** | Resource: Currency/Channel/Language | `07` §3 | CRUD | 3 resource; test | T-014 | M |
| **T-121** | Resource: Staff | `07` §3 | Staff CRUD | Role; permission; 2FA; test | T-023 | M |
| **T-122** | Settings pages | `07` §19 | Settings | Tax, currency, channel, language, payment, shipping; test | T-018 | M |
| **T-123** | Widgets | `07` §5 | Dashboard | Stats, chart, table; cache; test | T-117 | M |
| **T-124** | Admin tests | `07` §26 | Test suite | Coverage ≥ 80%; test permission matrix | T-123 | M |

**Milestone M6:** admin CRUD đầy đủ; product editing flow end-to-end; order management.

---

## 8. Phase 6 — Extension packages

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-130** | Stripe: config + model | `08` A | Config + `stripe_payment_intents` | Config keys; model; migration; test | T-103 | M |
| **T-131** | Stripe: payment intent + confirm | `08` A, F-50 | Payment flow | createIntent → confirm → authorize; amount/currency check; test | T-130 | L |
| **T-132** | Stripe: webhook | `08` A, F-51, F-92 | Webhook | Verify signature; idempotency; job; order update; test replay | T-131 | L |
| **T-133** | Stripe: refund | `08` A | Refund | Full/partial; transaction; test | T-131 | M |
| **T-134** | PayPal | `08` B, F-52 | PayPal driver | createOrder → capture; webhook; refund; test | T-131 | L |
| **T-135** | Opayo | `08` C, F-53 | Opayo driver | 3DS; callback; refund; test | T-131 | L |
| **T-136** | Search: Scout integration | `08` D | Search service | Indexer; searchable attributes; reindex command; test | T-044 | M |
| **T-137** | Search: Meilisearch driver | `08` D | Meilisearch | Index settings; filter/sort; test | T-136 | M |
| **T-138** | Shipping: zone/rate/method models | `08` E | 3 model + migration | Zone (country/state/postcode); rate; method; test | T-087 | L |
| **T-139** | Shipping: resolvers | `08` E, F-91 | Resolver | Zone match; weight; price; customer group; test | T-138 | L |
| **T-140** | Shipping: drivers | `08` E | 4 driver | free-shipping, flat-rate, ship-by (weight/cart_total), collection; test | T-139 | L |
| **T-141** | Extension tests | `08` F | Test suite | Coverage ≥ 80%; test webhook idempotency | T-140 | M |

**Milestone M7:** thanh toán online hoạt động; shipping quote theo zone/weight.

---

## 9. Phase X — Cross-cutting

| ID | Task | Spec | Deliverable | Done when | Depends | Effort |
|---|---|---|---|---|---|---|
| **T-150** | Security hardening | `09` §9 | Checklist | CSRF; parameterized query; escape output; rate limit login; webhook signature; fingerprint HMAC; session secure; test OWASP | T-141 | L |
| **T-151** | Observability | `09` §9 | Metrics + tracing | Order rate, cart abandonment, payment success; structured log; correlation id; dashboard | T-141 | M |
| **T-152** | Performance | `09` §9 | Benchmark | Cart calculate < 100ms (50 lines); product list < 200ms (1000); order create < 300ms; test | T-141 | M |
| **T-153** | Data migration | `09` §10 | Migration script | Export → transform → validate → cutover; test trên dump thật | T-141 | L |
| **T-154** | E2E test suite | `09` §8.4 | E2E | Guest checkout, logged-in checkout, admin product, admin order, discount | T-141 | L |
| **T-155** | Documentation | — | Docs | API docs; runbook; architecture diagram; onboarding | T-154 | M |
| **T-156** | Load test | — | Load test | 100 concurrent users; p95 < 500ms; no error | T-152 | M |
| **T-157** | Backup/restore | — | Script | Dump/restore; test | T-153 | S |
| **T-158** | Feature flags | — | Flags | Bật/tắt payment, shipping, search; test | T-141 | S |
| **T-159** | Release checklist | `09` §11 | Checklist | Tất cả 19 mục §11 pass | T-158 | S |

**Milestone M8:** production-ready.

---

## 10. Defect → Task mapping

40 defect trong `09-rebuild-guide.md` §7 được xử lý ở các task sau:

| Defect | Mô tả | Task xử lý |
|---:|---|---|
| 1 | `CalculateLines` truncate thay vì round | T-078 |
| 2 | `allowMultipleOrders` không truyền vào validator | T-083 |
| 3 | `carts.completed_at`/`order_id` legacy | T-070 (bỏ cột) |
| 4 | `cart_line_discount` không ghi | T-055 (bỏ hoặc implement) |
| 5 | `prune_tables.enabled` không đọc | T-086 |
| 6 | `DiscountManager` dùng `Channel::getDefault()` | T-058 |
| 7 | `UpdateCartLine` không check ownership | T-075 |
| 8 | Fingerprint không separator/HMAC | T-084 |
| 9 | Concurrent order creation không lock | T-093 |
| 10 | `CartLineModifier` không dùng | T-070 (bỏ) |
| 11 | `CartLine::$taxBreakdown` non-nullable | T-071 |
| 12 | `thenReturn(closure)` bị bỏ qua | T-078 |
| 13 | `createOrder()` cho empty cart | T-083 |
| 14 | `getShippingOptions()` null cart → TypeError | T-087 |
| 15 | `setChannel` không recalculate | T-073 |
| 16 | `ShippingManifest` singleton tích lũy | T-087 |
| 17 | `MergeCart` so `json_encode(meta)` | T-085 |
| 18 | `MergeCart` không so `purchasable_type` | T-085 |
| 19 | `validateStock()` không tự gọi | T-083 |
| 20 | `isCalculated()` dựa `total != null` | T-070 |
| 21 | `OfflinePayment` không tạo transaction | T-102 |
| 22 | `placed_at` bị đẩy lùi | T-102 |
| 23 | `customer_reference`/`notes` bị reset | T-093 |
| 24 | `transactions.refund` cast còn | T-103 |
| 25 | `parent_transaction_id` không relation | T-103 |
| 26 | `transactions.success` không cast bool | T-103 |
| 27 | `DiscountBreakdown` cast N+1 | T-098 |
| 28 | `ShippingBreakdown` lưu full Currency | T-079 |
| 29 | `MarkAsNewCustomer` timing | T-105 |
| 30 | Không state machine whitelist | T-100 |
| 31 | Không cascade delete | T-090 |
| 32 | `reference` từ `id` lộ số đơn | T-099 |
| 33 | `CleanUpOrderLines` xoá cứng | T-097 |
| 34 | `transactions.amount` int unsigned | T-103 |
| 35 | `Order` mass-assignable | T-090 |
| 36 | `orders.statuses.*.mailers` không dùng | T-105 |
| 37 | `products.brand` legacy | T-032 |
| 38 | `prices.tier` legacy | T-050 |
| 39 | `channelables.published_at` legacy | T-013 |
| 40 | `discount_purchasables` legacy | T-055 |

---

## 11. Parallelization

Các task có thể chạy song song (không phụ thuộc nhau):

| Song song | Tasks | Điều kiện |
|---|---|---|
| **Lane 1** | T-010 → T-012 (money) | Sau T-005 |
| **Lane 2** | T-013 → T-014 (channel/language) | Sau T-005 |
| **Lane 3** | T-015 → T-017 (customer group/tax) | Sau T-014 |
| **Lane 4** | T-018 → T-021 (config/cache/event/log) | Sau T-005 |
| **Lane 5** | T-030 → T-034 (catalog core) | Sau T-014 |
| **Lane 6** | T-035 → T-041 (collection/brand/media/url/tag) | Sau T-032 |
| **Lane 7** | T-050 → T-054 (pricing) | Sau T-033 |
| **Lane 8** | T-055 → T-063 (discount) | Sau T-015 |
| **Lane 9** | T-064 → T-065 (tax) | Sau T-017 |
| **Lane 10** | T-070 → T-072 (cart core) | Sau T-051 |
| **Lane 11** | T-090 → T-092 (order core) | Sau T-082 |
| **Lane 12** | T-101 → T-103 (payment) | Sau T-090 |

**Gợi ý:** 3–4 dev có thể chạy song song Lane 1–4 ở Phase 0, sau đó Lane 5–9 ở Phase 1–2.

---

## 12. Checkpoint / Definition of Done

### M0 — Setup
- [ ] Repo clone → `docker compose up` → CI xanh
- [ ] ADR stack được approve

### M1 — Foundation
- [ ] Customer + staff login được
- [ ] Config đọc/ghi được
- [ ] Money format đúng 0/2/3 decimals
- [ ] Tax zone tạo được
- [ ] Activity log ghi được

### M2 — Catalog
- [ ] Admin tạo product → publish
- [ ] Storefront query product theo channel/language
- [ ] Collection tree move đúng
- [ ] Search trả kết quả

### M3 — Pricing/Discount/Tax
- [ ] Resolve giá đúng base/group/break
- [ ] AmountOff fixed/percentage đúng
- [ ] BuyXGetY đúng
- [ ] Tax inclusive/exclusive đúng
- [ ] Coupon validate đúng

### M4 — Cart/Checkout
- [ ] Thêm/sửa/xóa giỏ đúng
- [ ] Tính tiền đúng pipeline order
- [ ] Áp coupon đúng
- [ ] Chọn shipping đúng
- [ ] Merge khi login đúng

### M5 — Order/Payment
- [ ] Đặt đơn COD end-to-end
- [ ] Order snapshot đầy đủ
- [ ] Retry không double-consume discount
- [ ] Order status change đúng

### M6 — Admin
- [ ] 21 resource CRUD đầy đủ
- [ ] Product editing flow end-to-end
- [ ] Order management (capture/refund/status)
- [ ] Permission matrix đúng

### M7 — Extension
- [ ] Stripe payment end-to-end
- [ ] Stripe webhook idempotent
- [ ] PayPal + Opayo
- [ ] Shipping quote theo zone/weight

### M8 — Production
- [ ] Security checklist pass
- [ ] Performance benchmark pass
- [ ] E2E suite pass
- [ ] Data migration test pass
- [ ] Release checklist §11 pass

---

## 13. Risk register

| Risk | Xác suất | Ảnh hưởng | Giảm thiểu |
|---|---|---|---|
| BuyXGetY phức tạp, dễ sai | Cao | Cao | T-062 là XL; viết test trước, so sánh với Lunar gốc |
| Tax inclusive rounding sai | Trung bình | Cao | T-065 test với 3 mức decimal; property-based test |
| Order pipeline thứ tự sai | Trung bình | Cao | T-093→T-098 test từng stage; integration test end-to-end |
| Stripe webhook race | Trung bình | Cao | T-132 test replay + concurrent; idempotency key |
| Nested set corruption | Trung bình | Trung bình | T-035 test move/delete/restore; invariant check |
| Multi-channel scoping sót | Cao | Trung bình | T-042 test matrix; lint rule |
| Admin Filament rebuild tốn thời gian | Cao | Trung bình | T-112, T-117 là XL; tách nhỏ theo tab |
| Data migration mất dữ liệu | Thấp | Cao | T-153 test trên dump thật; rollback plan |

---

## 14. Cách tracking

- Mỗi task = 1 issue/PR.
- Commit message: `feat(T-012): currency formatter`.
- PR phải có: link spec, test, screenshot (nếu UI).
- Cập nhật `[x]` trong file này khi merge.
- Review checklist: đúng spec? có test? có edge case? có log? có metric?

---

## 15. Tham chiếu

| Cần gì | Xem |
|---|---|
| Scope & quyết định | `09-rebuild-guide.md` §1 |
| Kiến trúc đích | `09-rebuild-guide.md` §2 |
| Ánh xạ dữ liệu | `09-rebuild-guide.md` §4 |
| API contract | `09-rebuild-guide.md` §5 |
| Business rules | `09-rebuild-guide.md` §6 |
| Defect register | `09-rebuild-guide.md` §7 |
| Test strategy | `09-rebuild-guide.md` §8 |
| NFR | `09-rebuild-guide.md` §9 |
| Domain chi tiết | `01`–`08` |
| Sơ đồ | `flowcharts-only.md`, `sequences-only.md`, `states-only.md`, `diagrams-index.md` |
| Schema | `db_schema.json` |
