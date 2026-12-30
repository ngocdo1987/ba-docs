# Hướng dẫn rebuild Lunar PHP sang ngôn ngữ khác

> Tài liệu này dành cho coding agent/team sẽ xây dựng lại Lunar. Nó tổng hợp quyết định phạm vi, kiến trúc đích, thứ tự triển khai, ánh xạ dữ liệu, quy tắc nghiệp vụ bắt buộc và danh sách defect phải xử lý.
>
> Đọc kèm: `00-overview.md`, `01…08` (domain), `db_schema.json` (60 bảng / 551 cột), `diagrams-index.md`.

---

## 1. Quyết định phạm vi — ĐỌC TRƯỚC KHI CODE

### 1.1 Lunar là gì (và không là gì)

| Lunar CÓ | Lunar KHÔNG có |
|---|---|
| Catalog (product, variant, attribute, collection, brand, option, media, SEO) | **Storefront** (bạn phải tự xây) |
| Pricing (multi-currency, customer group, price break) | **REST/GraphQL API** (bạn phải tự định nghĩa) |
| Cart + checkout pipeline | **Subscription** native |
| Order + order line + address snapshot | **Fulfillment/shipping label** đầy đủ |
| Payment driver (offline + Stripe/PayPal/Opayo) | **Refund workflow** chuẩn (phụ thuộc driver) |
| Tax engine (zone/rate/class) | **Multi-warehouse inventory** |
| Discount engine (AmountOff, BuyXGetY) | **Loyalty/reward points** |
| Customer + customer group + address | **B2B quote/negotiation** |
| Multi-channel, multi-language, multi-currency | **CMS/blog** |
| Admin panel (Filament v4) | **Email template system** (chỉ có mailer hook) |
| Search (Scout/Meilisearch) | **Analytics/reporting** đầy đủ |
| Activity log | **Webhook outbound** |

### 1.2 Trong phạm vi (phải rebuild)

| Nhóm | Tính năng |
|---|---|
| **Catalog** | Product, ProductVariant, ProductType, Attribute, AttributeGroup, Collection (nested set), CollectionGroup, Brand, ProductOption, ProductOptionValue, ProductAssociation, Media, URL/SEO, Tag, Channel, Language |
| **Pricing** | Price (base, customer group, price break), PricingManager, Currency, Price formatter |
| **Discount** | Discount, Discountable, DiscountManager, AmountOff, BuyXGetY, coupon |
| **Tax** | TaxClass, TaxRate, TaxRateAmount, TaxZone (country/state/postcode/customer group), SystemTaxDriver |
| **Cart** | Cart, CartLine, CartAddress, CartSessionManager, cart pipelines, cart actions, validation, fingerprint, merge, prune |
| **Order** | Order, OrderLine, OrderAddress, order creation pipeline, order reference, statuses |
| **Payment** | PaymentManager, PaymentTypeInterface, OfflinePayment, Transaction |
| **Customer** | Customer, CustomerGroup, Address, Country, State, auth integration |
| **Admin** | Filament resources/pages/widgets/actions (21 resource, 82 page) |
| **Extension packages** | Stripe, PayPal, Opayo, Search/Meilisearch, TableRateShipping |

### 1.3 Ngoài phạm vi (không rebuild hoặc phase sau)

| Tính năng | Trạng thái | Khuyến nghị |
|---|---|---|
| **Storefront** | Không có trong Lunar | Tự xây (SSR hoặc SPA) |
| **REST API** | Không có | Tự định nghĩa contract (xem §5) |
| **Subscription** | Không có | Tự xây nếu cần |
| **Fulfillment** | Chỉ có order line type `shipping` | Tự xây nếu cần |
| **Refund workflow** | Phụ thuộc driver | Chuẩn hóa khi rebuild |
| **Loyalty/reward** | Không có | Tự xây nếu cần |
| **CMS** | Không có | Dùng CMS ngoài |
| **Email template** | Chỉ có mailer hook trong order status | Tự xây |
| **Reporting** | Chỉ có widget admin | Tự xây |
| **Webhook outbound** | Không có | Tự xây |

### 1.4 Tính năng "nửa vời" — phải quyết định

| Tính năng | Vấn đề | Lựa chọn |
|---|---|---|
| **`cart_line_discount` pivot** | Có bảng nhưng không ghi | Bỏ hoặc implement |
| **`CartLineModifier`** | `calculating`/`calculated` không được gọi, `remove()` sai | Implement hoặc bỏ |
| **`carts.completed_at` / `carts.order_id`** | Legacy, không dùng | Bỏ khỏi schema |
| **`transactions.refund`** | Cột đã drop nhưng cast còn | Bỏ |
| **`orders.statuses.*.notifications`** | Config có nhưng không dùng | Implement hoặc bỏ |
| **`orders.statuses.*.mailers`** | Config có nhưng không dùng | Implement hoặc bỏ |
| **`prune_tables.enabled`** | Không được đọc | Guard command |
| **`CartLineModifier`/`OrderModifier`** | Singleton nhưng không dùng | Bỏ |
| **`Addons\Manifest`** | Có nhưng ít dùng | Giữ nếu cần plugin |

---

## 2. Kiến trúc đích đề xuất

### 2.1 Nguyên tắc

1. **Tách bounded context** — Catalog, Pricing, Cart, Order, Payment, Customer, Admin.
2. **Service layer** — business logic ở service, không ở controller.
3. **Repository** — truy cập DB qua repository, parameterized query.
4. **Money là integer minor units** — giữ nguyên quy ước của Lunar.
5. **Pipeline** — giữ mô hình chain-of-responsibility cho cart/order calculation.
6. **Snapshot order** — order copy toàn bộ dữ liệu từ cart.
7. **Idempotency** — order creation + payment callback phải idempotent.
8. **Transaction** — order creation + discount consumption + stock trong một transaction.
9. **API-first** — vì Lunar không có API, khi rebuild nên định nghĩa API contract rõ ràng.
10. **Event-driven** — domain event cho side effect (email, search index, webhook).

### 2.2 Sơ đồ module

```
┌──────────────────────────────────────────────────────────────┐
│ Presentation                                                 │
│  Storefront (SSR/SPA) · Admin (React/Refine/custom) · API    │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Application Services                                         │
│  CatalogService · PricingService · CartService ·             │
│  CheckoutService · OrderService · PaymentService ·           │
│  CustomerService · AdminService                              │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Domain                                                       │
│  Product · Variant · Price · Discount · TaxZone · Cart ·     │
│  Order · Transaction · Customer · Address                    │
│  (entities + value objects + domain events)                  │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Infrastructure                                               │
│  Repository (SQL) · Cache · Session · Mail · Storage ·       │
│  EventBus · PaymentGateway · ShippingRate · Search           │
└──────────────────────────────────────────────────────────────┘
```

### 2.3 Ánh xạ khái niệm

| Lunar | Đích |
|---|---|
| Eloquent Model | Entity + Repository |
| Manager | Service |
| Action | Command/UseCase |
| Pipeline | Middleware chain |
| Driver | Strategy |
| Manifest | Registry/Plugin |
| `DataTypes\Price` | Money value object |
| `ValueObjects\Cart\*` | Breakdown value object |
| `Casts\*` | Mapper/Serializer |
| Traits | Mixin/Decorator |
| Facade | DI Container |
| `ModelManifest` | Plugin registry |
| Filament Resource | Admin CRUD page |

---

## 3. Thứ tự triển khai (phases)

> **Task list chi tiết:** xem [`task-list.md`](task-list.md) — 137 task với ID, spec, deliverable, done-when, depends, effort và milestone cho từng phase bên dưới.

### Phase 0 — Nền tảng (bắt buộc trước mọi thứ)

1. **Data model**: tạo schema từ `db_schema.json` (60 bảng), giữ tên bảng/cột.
2. **Money**: value object `Money`/`Price` (int minor units + currency + unitQuantity).
3. **Currency**: bảng `currencies`, `getDefault()`, format, convert.
4. **Channel + Language**: `channels`, `channelables`, `languages`.
5. **Customer group**: `customer_groups`, `customer_group_product`.
6. **Tax config**: `tax_classes`, `tax_rates`, `tax_rate_amounts`, `tax_zones` + 4 bảng con.
7. **Event bus**: domain event.
8. **Cache**: in-request memoization (tương đương Blink).
9. **Auth**: customer + staff.
10. **Activity log**.

**Definition of done**: có thể tạo currency/channel/language/tax zone; resolve giá mặc định.

### Phase 1 — Catalog

1. Product + ProductVariant + ProductType.
2. Attribute + AttributeGroup + `attribute_data` JSON.
3. Collection (nested set) + CollectionGroup.
4. Brand.
5. ProductOption + ProductOptionValue.
6. ProductAssociation.
7. Media (upload, conversion, primary image).
8. URL/SEO.
9. Tag.
10. Search indexing.

**Definition of done**: admin tạo product → publish → storefront query được.

### Phase 2 — Pricing + Discount + Tax

1. Price (base, customer group, price break).
2. PricingManager (resolution algorithm).
3. Discount + Discountable + DiscountManager.
4. AmountOff + BuyXGetY.
5. Tax engine (zone resolution, inclusive/exclusive).
6. Price formatter.

**Definition of done**: resolve giá đúng theo customer group + qty; apply discount; tính tax.

### Phase 3 — Cart + Checkout

1. Cart + CartLine + CartAddress.
2. CartSessionManager.
3. Cart actions (add, update, remove, address, shipping option).
4. Cart pipelines (calculate lines, shipping, discount, tax, total).
5. Validation (quantity, stock, availability).
6. Fingerprint.
7. Merge on login.
8. Prune.

**Definition of done**: thêm giỏ, tính tiền đúng, áp coupon, chọn shipping.

### Phase 4 — Order + Payment

1. Order + OrderLine + OrderAddress.
2. Order creation pipeline (6 stage).
3. Order reference.
4. Order statuses.
5. PaymentManager + PaymentTypeInterface + OfflinePayment.
6. Transaction.
7. Discount consumption (idempotent).
8. Order status change + email hook.

**Definition of done**: đặt được đơn COD end-to-end; order snapshot đúng.

### Phase 5 — Admin

1. Auth + permission.
2. 21 resource (product, category/collection, brand, customer, order, discount, tax, currency, channel, language, staff, ...).
3. Product editing flow (attribute → variant → price → media → publish).
4. Order management flow.
5. Discount management flow.
6. Settings.
7. Widgets.

**Definition of done**: admin CRUD đầy đủ.

### Phase 6 — Extension packages

1. Stripe (intent, confirm, webhook, refund).
2. PayPal.
3. Opayo.
4. Search (Scout/Meilisearch).
5. Table rate shipping.

**Definition of done**: thanh toán online hoạt động; shipping quote theo zone/weight.

---

## 4. Ánh xạ dữ liệu

### 4.1 Quy tắc giữ nguyên

- Giữ **tên bảng** và **tên cột** như `db_schema.json`.
- Giữ **prefix** `lunar_` (configurable).
- Giữ **money là int** (minor units).
- Giữ **JSON** cho `attribute_data`, `meta`, `*_breakdown`, `discounts.data`.

### 4.2 Quy tắc đổi

| Lunar | Đích | Lý do |
|---|---|---|
| `attribute_data` JSON | JSONB (Postgres) hoặc giữ JSON | Query được |
| `meta` JSON | JSONB | Query được |
| `*_breakdown` JSON | JSONB | Query được |
| `discounts.data` JSON | JSONB | Query được |
| `transactions.amount` int unsigned | bigint | Tránh tràn ~4.29 tỷ |
| `orders.reference` từ `id` | sequence/ULID | Không lộ số đơn |
| `cart_line_discount` (không dùng) | Bỏ hoặc implement | Tránh dead table |
| `carts.completed_at`/`order_id` | Bỏ | Legacy |
| `transactions.refund` (đã drop) | Bỏ | Dead column |

### 4.3 Index bắt buộc

```sql
-- Catalog
INDEX (status)                    -- products
INDEX (product_id)                -- product_variants
INDEX (priceable_type, priceable_id) -- prices
INDEX (currency_id, customer_group_id, min_quantity) -- prices
INDEX (_lft), INDEX (_rgt), INDEX (parent_id) -- collections
UNIQUE (url)                      -- urls
INDEX (channelable_type, channelable_id) -- channelables

-- Cart
INDEX (user_id), INDEX (customer_id), INDEX (merged_id)
INDEX (cart_id)                   -- cart_lines, cart_addresses
UNIQUE (cart_id) WHERE placed_at IS NULL -- orders (draft)

-- Order
INDEX (customer_id), INDEX (user_id), INDEX (status)
INDEX (placed_at), INDEX (reference)
INDEX (order_id)                  -- order_lines, order_addresses, transactions

-- Discount
INDEX (coupon), INDEX (starts_at, ends_at), INDEX (priority)

-- Tax
INDEX (tax_class_id)              -- tax_rate_amounts
INDEX (tax_zone_id)               -- tax_zone_*
```

---

## 5. API contract đề xuất (vì Lunar không có API)

Khi rebuild, nên định nghĩa API rõ ràng. Gợi ý:

### 5.1 Storefront API

| Endpoint | Method | Input | Output |
|---|---|---|---|
| `/api/products` | GET | `channel`, `language`, `page`, `per_page`, `filter[...]`, `sort` | `{data: Product[], meta: {total, page}}` |
| `/api/products/{id}` | GET | — | `Product` (kèm variants, prices, media, attributes) |
| `/api/collections` | GET | `channel`, `language` | `Collection[]` (tree) |
| `/api/cart` | GET | session | `Cart` (kèm lines, totals, breakdowns) |
| `/api/cart/lines` | POST | `purchasable_id`, `purchasable_type`, `quantity`, `meta` | `Cart` |
| `/api/cart/lines/{id}` | PATCH | `quantity`, `meta` | `Cart` |
| `/api/cart/lines/{id}` | DELETE | — | `Cart` |
| `/api/cart/addresses` | POST | `type`, address fields | `Cart` |
| `/api/cart/shipping-options` | GET | — | `ShippingOption[]` |
| `/api/cart/shipping-option` | POST | `identifier` | `Cart` |
| `/api/cart/coupon` | POST | `code` | `{valid, discount}` |
| `/api/checkout` | POST | `payment_type`, `meta` | `{order_id, redirect?}` |
| `/api/orders` | GET | auth | `Order[]` |
| `/api/orders/{id}` | GET | auth | `Order` |

### 5.2 Admin API

| Endpoint | Method | Permission |
|---|---|---|
| `/api/admin/products` | CRUD | `products.*` |
| `/api/admin/orders` | CRUD | `orders.*` |
| `/api/admin/customers` | CRUD | `customers.*` |
| `/api/admin/discounts` | CRUD | `discounts.*` |
| `/api/admin/tax-zones` | CRUD | `taxes.*` |
| `/api/admin/settings` | CRUD | `settings.*` |

### 5.3 Payment webhook

| Endpoint | Method | Verify |
|---|---|---|
| `/webhooks/stripe` | POST | Stripe signature |
| `/webhooks/paypal` | POST | PayPal signature |
| `/webhooks/opayo` | POST | Opayo signature |

---

## 6. Quy tắc nghiệp vụ bắt buộc (cheat sheet)

### 6.1 Money

```
factor        = 10^decimal_places
decimal       = int_value / factor
int_value     = round(decimal * factor)
unitDecimal   = decimal / unitQuantity
```

### 6.2 Pricing resolution

```
1. currency = param ?? default
2. customerGroups = param ?? user.customers.customerGroups ?? [default]
3. prices = purchasable.prices where currency_id = currency.id
4. if empty → MissingCurrencyPriceException
5. filter: customer_group_id null OR in groups
6. base       = price(min_quantity=1, group=null)
7. groupPrice = cheapest price(group != null, min_quantity=1)
8. priceBreak = cheapest price(min_quantity > 1, qty >= min_quantity)
9. matched    = priceBreak ?? groupPrice ?? base
```

### 6.3 Cart calculation

```
CalculateLines:
  unitPrice = PricingManager(purchasable, currency, qty, groups).matched
  subTotal  = round(unitPrice.decimal * factor * qty, decimal_places)
  discountTotal = 0; taxAmount = 0; total = subTotal
ApplyShipping:
  shippingBreakdown = [shippingOption] nếu có
CalculateShippingSubTotal:
  shippingSubTotal = sum(shippingBreakdown.items.price)
ApplyDiscounts:
  Discounts.apply(cart)
CalculateTax:
  mỗi line: taxBreakdown = Taxes.getBreakdown(subTotalDiscounted ?? subTotal)
            taxAmount = sum(amounts)
            total = prices_inc_tax ? subTotal : subTotal + taxAmount
  shipping: tax riêng
Calculate:
  subTotal = sum(line.subTotal)
  subTotalDiscounted = sum(line.subTotalDiscounted ?? line.subTotal)
  discountTotal = sum(line.discountTotal)
  total = sum(line.total) + cart.shippingTotal
```

### 6.4 Discount

```
getDiscounts(cart):
  Discount.active()
    .usable(cart.consumedDiscountIds)
    .channel(cart.channel)
    .customerGroup(cart.customer.customerGroups ?? default)
    .where(coupon IS NULL OR coupon = '' OR coupon = cart.coupon_code)
    .where(product/variant/collection/brand scoping)
    .orderBy(priority DESC, id ASC)

apply(cart):
  foreach discount:
    discount.type.apply(cart)
    if discount.stop && applied → break

AmountOff:
  fixed_value:
    value = fixed_values[currency] / factor * factor
    if !value || linesSubtotal < value → skip
    divisionalAmount = value / linesSubtotal
    mỗi line: amount = floor(subTotal * divisionalAmount)
              if amount > subTotal → amount = subTotal
              if line.discountTotal > amount → skip
              line.discountTotal = amount
              line.subTotalDiscounted = subTotal - amount
    remaining → phân bổ cho line còn dư
  percentage:
    mỗi line: amount = round(subTotal * pct/100)
              if line.discountTotal > amount → skip
              line.discountTotal += amount
              line.subTotalDiscounted = subTotal - amount

BuyXGetY:
  conditions = lines matching discountableConditions
  totalQty = sum(conditions.quantity)
  if totalQty < minQty → skip
  rewardQty = floor(totalQty / minQty * rewardQty)
  rewardQty = min(rewardQty, maxRewardQty) nếu có
  rewardLines = lines matching discountableRewards, sort by unitPrice ASC
  phân bổ rewardQty cho rewardLines (miễn phí)
  nếu automatically_add_rewards → thêm line mới
```

### 6.5 Tax

```
taxZone = override ?? GetTaxZone(shippingAddress)
  postcode → state → country → default
taxClass = purchasable.taxClass
taxAmounts = taxZone.taxAmounts where tax_class_id = taxClass.id

nếu prices_inc_tax:
  totalPct = sum(percentage) / 100
  priceExTax = round(subTotal / (1 + totalPct))
  nếu taxZone == default:
    phân bổ từng amount; amount cuối = subTotal - priceExTax - tally
  ngược lại: subTotal = priceExTax

mỗi amount: result = round(subTotal * percentage / 100)
```

### 6.6 Order creation

```
DB.transaction:
  order = draftOrder ?? new Order
  if cart.hasCompletedOrders() && !allowMultiple → throw
  order.fill(cart_id, fingerprint)
  pipeline:
    FillOrderFromCart      → fill từ cart, status = draft_status, reference = null
    CreateOrderLines       → copy cart lines (match meta diff)
    CreateOrderAddresses   → copy cart addresses
    CreateShippingLine     → order line type=shipping, qty=1
    CleanUpOrderLines      → xóa order line không còn trong cart
    MapDiscountBreakdown   → lưu discount_breakdown JSON
  mark discounts as used (trừ đã consumed)
  cart.save()
  dispatch MarkAsNewCustomer
```

### 6.7 Cart merge

```
policy = merge (mặc định) | override
merge:
  foreach source line:
    target line cùng purchasable + meta? → quantity += ; meta merge
    ngược lại → tạo line mới
  source.user_id → target.user_id
  source.merged_id = target.id
override:
  source.merged_id = source.id (đánh dấu đã merge)
  cart.user_id = user.id
  cart.customer_id = user.latestCustomer?.id
```

### 6.8 Fingerprint

```
value = concat(
  line.purchasable_type + line.purchasable_id + line.quantity + line.subTotal
) + cart.user_id + cart.currency_id + cart.coupon_code
fingerprint = sha1(value)
```

### 6.9 Order reference

```
format = prefix + pad(id, length, char, direction)
mặc định: length=8, char='0', direction=STR_PAD_LEFT
ví dụ: 00001965
```

---

## 7. Defect register — phải xử lý khi rebuild

| # | Defect | Ảnh hưởng | Quyết định |
|---|---|---|---|
| 1 | `CalculateLines` truncate `unitPrice/unitQty*qty` | Mất tiền lẻ | Sửa: dùng round thay truncate, hoặc giữ bug-compatible |
| 2 | `allowMultipleOrders` không được truyền vào validator | Flag vô dụng | Truyền flag vào `ValidateCartForOrderCreation` |
| 3 | `carts.completed_at`/`order_id` legacy | Dead column | Bỏ khỏi schema |
| 4 | `cart_line_discount` không ghi | Dead table | Bỏ hoặc implement |
| 5 | `prune_tables.enabled` không đọc | Command luôn chạy | Guard theo flag |
| 6 | `DiscountManager` dùng `Channel::getDefault()` thay vì `cart.channel_id` | Discount sai channel | Sửa: dùng cart channel |
| 7 | `UpdateCartLine` không check ownership | Bảo mật | Thêm validator |
| 8 | `Fingerprint` không có separator/HMAC | Collision | Thêm separator + HMAC |
| 9 | Concurrent order creation không lock | Double order | `lockForUpdate` + unique partial index |
| 10 | `CartLineModifier` không được gọi, `remove()` sai | Dead code | Implement hoặc bỏ |
| 11 | `CartLine::$taxBreakdown` non-nullable | TypeError | Đổi nullable |
| 12 | `thenReturn(closure)` bị bỏ qua | Line không cache | Gọi `cacheProperties()` |
| 13 | `createOrder()` cho phép empty cart | Đơn rỗng | Chặn |
| 14 | `getShippingOptions()` với null cart → TypeError | Crash | Trả collection rỗng |
| 15 | `setChannel` không recalculate | Giá sai | Recalculate |
| 16 | `ShippingManifest` singleton tích lũy | Option trùng | `clearOptions()` đầu mỗi `getOptions()` |
| 17 | `MergeCart` so `json_encode(meta)` | Thứ tự key khác → không merge | Dùng `Arr::diff` |
| 18 | `MergeCart` không so `purchasable_type` | Merge sai | Thêm điều kiện |
| 19 | `validateStock()` không tự gọi trong `createOrder()` | Bán quá tồn | Gọi tự động |
| 20 | `isCalculated()` dựa `total != null` | Stale | Dirty flag |
| 21 | `OfflinePayment` không tạo transaction | Không audit | Tạo transaction `capture` |
| 22 | `placed_at` bị đẩy lùi khi authorize lại | Mất thời điểm | `placed_at ??= now()` |
| 23 | `customer_reference`/`notes` bị reset khi pipeline chạy lại | Mất dữ liệu | Chỉ reset khi tạo mới |
| 24 | `transactions.refund` cast còn, cột đã drop | Dead | Bỏ |
| 25 | `parent_transaction_id` không có relation | Không trace refund | Thêm relation |
| 26 | `transactions.success` không cast bool | API sai | Cast |
| 27 | `DiscountBreakdown` cast N+1 | Chậm | Eager load |
| 28 | `ShippingBreakdown` lưu full Currency | Phình JSON | Chỉ lưu code + value |
| 29 | `MarkAsNewCustomer` phụ thuộc timing queue | Sai flag | Dùng `created_at` + id |
| 30 | Không có state machine transition whitelist | Status tùy ý | Thêm whitelist |
| 31 | Không cascade delete | Orphan | Cascade hoặc soft delete |
| 32 | `reference` từ `id` lộ số đơn | Business | Sequence/ULID |
| 33 | `CleanUpOrderLines` xoá cứng | Mất audit | Soft delete |
| 34 | `transactions.amount` int unsigned | Tràn ~42.9M USD | bigint |
| 35 | `Order` mass-assignable hoàn toàn | Bảo mật | Whitelist |
| 36 | `orders.statuses.*.mailers/notifications` không dùng | Config chết | Implement hoặc bỏ |
| 37 | `products.brand` (string) đã drop nhưng migration cũ còn | Legacy | Bỏ |
| 38 | `prices.tier` đã rename `min_quantity` | Legacy | Bỏ |
| 39 | `channelables.published_at` đã rename `starts_at` | Legacy | Bỏ |
| 40 | `discount_purchasables` đã rename `discountables` | Legacy | Bỏ |

---

## 8. Chiến lược kiểm thử

### 8.1 Unit test (domain)

- Money: round, format, convert.
- Pricing: base, customer group, price break, priority, missing currency.
- Discount: AmountOff fixed/percentage, BuyXGetY, conditions, limitations, exclusions, max_uses.
- Tax: inclusive/exclusive, multi-rate, zone resolution (postcode/state/country/default), wildcard postcode.
- Cart: add/merge/update/remove, calculation pipeline, fingerprint.
- Order: creation pipeline, reference, status, discount consumption idempotent.
- Cart merge: merge/override, meta diff.

### 8.2 Integration test (DB)

- Cart → order end-to-end.
- Discount apply → order discount_breakdown.
- Tax zone resolution với DB thật.
- Payment authorize → order placed.
- Concurrent order creation.

### 8.3 Contract test (API)

- Mọi endpoint: schema + error shape.
- Payment webhook idempotency (gọi 2 lần).
- Shipping quote shape.

### 8.4 E2E test

- Guest: add to cart → checkout offline → order placed.
- Customer: login → cart merge → checkout → order.
- Admin: create product → publish → storefront thấy.
- Admin: create discount → apply trong cart.
- Admin: order status change → email.

### 8.5 Test data

- Seed từ `database/factories` + `database/seeders`.
- Fixture: 2 channels, 2 languages, 3 currencies, 3 customer groups, 3 tax zones, 10 products (variant, price break, collection), 3 discounts, 3 shipping methods, 3 payment methods.

---

## 9. Yêu cầu phi chức năng

| Yêu cầu | Mục tiêu |
|---|---|
| **Performance** | Cart calculate < 100ms (50 lines); product listing < 200ms (1000 products); order creation < 300ms |
| **Concurrency** | Order creation idempotent; discount consumption idempotent; stock atomic |
| **Security** | Auth; policy; fingerprint; webhook signature; parameterized query; escape output |
| **Multi-channel** | Mọi query storefront lọc channel + thời gian hiệu lực |
| **Multi-language** | Mọi text qua `translate()`; fallback default |
| **Multi-currency** | Giá theo currency; `exchange_rate` snapshot |
| **Audit** | activity_log cho mọi thay đổi quan trọng |
| **Search** | Scout/Meilisearch; indexer theo model |
| **Observability** | Metrics: cart abandonment, order rate, payment success rate |

---

## 10. Migration dữ liệu từ Lunar cũ

1. **Schema**: dùng `db_schema.json` tạo bảng đích, giữ tên/cột.
2. **Export**: dump từng bảng.
3. **Transform**:
   - `attribute_data` JSON → JSONB.
   - `meta`/`*_breakdown`/`discounts.data` → JSONB.
   - `transactions.amount` int → bigint.
   - `orders.reference` giữ nguyên (không regenerate).
4. **Validate**: đếm row, checksum, sample.
5. **Cutover**: dual-write hoặc downtime ngắn.

---

## 11. Checklist trước khi coi là "hoàn thành"

- [ ] 60 bảng được tạo, có index.
- [ ] Money là int, format đúng theo currency.
- [ ] Pricing resolution đúng (base, group, price break).
- [ ] Tax engine đúng (inclusive/exclusive, zone).
- [ ] Discount engine đúng (AmountOff, BuyXGetY).
- [ ] Cart pipeline đúng thứ tự.
- [ ] Order creation pipeline đúng thứ tự.
- [ ] Cart merge đúng policy.
- [ ] Fingerprint chống sửa giá.
- [ ] Order snapshot đầy đủ.
- [ ] Payment offline end-to-end.
- [ ] Payment gateway (Stripe) end-to-end.
- [ ] Shipping quote theo zone/weight.
- [ ] Admin CRUD đầy đủ.
- [ ] Multi-channel/language/currency.
- [ ] Search indexing.
- [ ] Activity log.
- [ ] Tất cả defect §7 đã xử lý hoặc có quyết định.
- [ ] Test coverage domain ≥ 80%.

---

## 12. Glossary

| Thuật ngữ | Nghĩa |
|---|---|
| **Channel** | Kênh bán (web, mobile, POS...) |
| **Customer group** | Nhóm khách (giá/discount khác nhau) |
| **Product type** | Loại sản phẩm, quyết định attribute nào dùng |
| **Attribute** | Thuộc tính sản phẩm (chất liệu, kích thước...) |
| **Attribute data** | JSON chứa giá trị attribute theo ngôn ngữ |
| **Collection** | Bộ sưu tập sản phẩm (nested set) |
| **Collection group** | Nhóm collection |
| **Brand** | Thương hiệu |
| **Product option** | Tùy chọn (size, color) |
| **Product option value** | Giá trị tùy chọn |
| **Variant** | Biến thể (SKU) |
| **Price break** | Giá theo số lượng |
| **Customer group price** | Giá riêng cho nhóm khách |
| **Discount** | Giảm giá |
| **Discountable** | Đối tượng áp dụng discount (condition/exclusion/limitation/reward) |
| **AmountOff** | Giảm số tiền hoặc % |
| **BuyXGetY** | Mua X tặng Y |
| **Tax zone** | Vùng thuế (country/state/postcode/customer group) |
| **Tax rate** | Tỷ lệ thuế |
| **Tax rate amount** | Tỷ lệ theo tax class |
| **Tax class** | Nhóm thuế |
| **Cart** | Giỏ hàng |
| **Cart line** | Dòng giỏ hàng |
| **Cart address** | Địa chỉ trong giỏ |
| **Fingerprint** | Hash chống sửa giá |
| **Draft order** | Order chưa placed |
| **Placed order** | Order đã placed (`placed_at`) |
| **Order line** | Dòng đơn hàng |
| **Order address** | Địa chỉ snapshot |
| **Transaction** | Giao dịch thanh toán (capture/intent/refund) |
| **Payment driver** | Cổng thanh toán |
| **Shipping option** | Phương thức vận chuyển |
| **Shipping manifest** | Registry shipping method |
| **Pipeline** | Chain of responsibility |
| **Action** | Command 1 việc |
| **Manager** | Service điều phối |
| **Manifest** | Registry |
| **Addon** | Plugin |
