# Lunar PHP — Shared BA Context

## Repo layout
- Base: `/home/ubuntu/projects/ECOMMERCE/lunar`
- `packages/core/` — domain chính (Models, Actions, Managers, Pipelines, DiscountTypes, FieldTypes, DataTypes, Base, Search, Validation, Console, Jobs, Observers, Events, Facades, Addons, Generators, Utils)
- `packages/admin/` — admin panel dùng Filament v3 (Resources, Pages, Widgets, Clusters, RelationManagers, Forms, Tables, Infolists, Actions, Livewire)
- `packages/stripe/`, `packages/paypal/`, `packages/opayo/` — payment drivers
- `packages/search/` + `packages/meilisearch/` — search drivers (Laravel Scout)
- `packages/table-rate-shipping/` — shipping driver
- `tests/` — Pest, 317 file
- `packages/core/config/` — 13 file config (cart, cart_session, database, discounts, media, orders, payments, pricing, products, search, shipping, taxes, urls)

## Stack
- PHP 8.3+, Laravel 12/13
- Eloquent ORM, migrations (119 file trong core)
- Spatie: medialibrary, activitylog, blink (cache), structure-discoverer
- Laravel Scout (search), Filament v3 (admin)
- Pest (test)

## Quy mô
| Package | LOC src | File |
|---|---:|---:|
| admin | 20.982 | 286 |
| core | 20.047 | 324 |
| table-rate-shipping | 4.079 | 52 |
| stripe | 1.672 | 23 |
| opayo | 1.231 | 11 |
| search | 881 | 16 |
| paypal | 413 | 7 |
| meilisearch | 98 | 2 |

- 60 bảng DB, 551 cột. Schema máy đọc: `.ba/db_schema.json`
- 317 file test (Pest)

## Kiến trúc cốt lõi

### 1. Service Provider + Facades
`LunarServiceProvider` đăng ký singleton cho: `CartSession`, `Pricing`, `Taxes`, `Discounts`, `Payments`, `ShippingManifest`, `AttributeManifest`, `FieldTypeManifest`, `ModelManifest`, `DB`, `Search`.
Truy cập qua `Lunar\Facades\*` hoặc helper `lunar()`.

### 2. Model Manifest (quan trọng — cho phép override model)
Mỗi model có `ModelManifest` map interface → class:
```php
ModelManifest::register(Contracts\Product::class, Product::class);
```
Model nào cũng có `static modelClass()` trả class đã đăng ký. Khi rebuild, đây là **extension point** chính để thay model.

### 3. Pipeline (business logic mở rộng được)
- **Cart pipeline** (`config('lunar.cart.pipelines.cart')`): `CalculateLines → ApplyShipping → CalculateShippingSubTotal → ApplyDiscounts → CalculateTax → Calculate`
- **Cart line pipeline**: `GetUnitPrice`
- **Order creation pipeline**: `FillOrderFromCart → CreateOrderLines → CreateOrderAddresses → CreateShippingLine → CleanUpOrderLines → MapDiscountBreakdown`
- **Pricing pipeline**: rỗng mặc định, chạy sau khi resolve giá
- **Cart prune pipeline**: `PruneAfter → WithoutOrders → WhereNotMerged`

### 4. Actions (single-purpose command)
`Lunar\Actions\*` — mỗi action 1 method `execute()`. Có thể override qua config:
```php
'lunar.cart.actions.add_to_cart' => AddOrUpdatePurchasable::class,
```
Actions chính: `Carts\{AddOrUpdatePurchasable, UpdateCartLine, RemovePurchasable, AddAddress, SetShippingOption, CreateOrder, MergeCart, GenerateFingerprint, GetExistingCartLine, CalculateLine, CalculateLineSubtotal}`, `Taxes\{GetTaxZone, GetTaxZoneCountry, GetTaxZoneState, GetTaxZonePostcode}`, `Orders\GenerateOrderReference`, `Collections\SortProducts*`.

### 5. Managers (driver-based)
| Manager | Vai trò | Driver mặc định |
|---|---|---|
| `CartSessionManager` | Cart gắn session/user, tạo cart, estimate shipping, create order | — |
| `PricingManager` | Resolve giá theo currency/customer group/qty | — |
| `TaxManager` | Resolve tax zone + rate | `system` → `SystemTaxDriver` |
| `DiscountManager` | Resolve + apply discount | types: `AmountOff`, `BuyXGetY` |
| `PaymentManager` | Payment driver | `offline` → `OfflinePayment` |
| `StorefrontSessionManager` | Channel/currency/customer group cho storefront | — |

### 6. Base classes & traits
- `BaseModel` — base Eloquent model, có `modelClass()`
- `Purchasable` interface — `ProductVariant` implement: `getUnitQuantity()`, `getTaxClass()`, `getTaxReference()`, `getType()`, `isShippable()`, `getDescription()`, `getOption()`, `getIdentifier()`
- Traits: `HasPrices`, `HasAttributes`, `HasDimensions`, `HasMedia`, `HasUrls`, `HasTags`, `HasChannels`, `HasCustomerGroups`, `HasTranslations`, `CachesProperties`, `LogsActivity`, `Searchable`, `HasMacros`

### 7. Money representation (rất quan trọng)
- **Mọi giá lưu dạng `int`** (minor units, ví dụ cents). Không dùng float.
- `DataTypes\Price` bọc `value` (int) + `Currency` + `unitQuantity`.
- `Currency` có `decimal_places` và `factor` = `10^decimal_places`.
- Công thức: `decimal = int_value / factor`; `int_value = round(decimal * factor)`.
- `prices_inc_tax()` helper đọc `config('lunar.pricing.stored_inclusive_of_tax')`.

### 8. Cart calculation (tóm tắt)
```
CalculateLines:
  mỗi line: unitPrice = GetUnitPrice(line)  (PricingManager)
            subTotal = round(unitPrice.decimal * currency.factor * qty, decimal_places)
            discountTotal = 0, taxAmount = 0, total = subTotal
ApplyShipping:
  shippingBreakdown = [shippingOption] (nếu có)
CalculateShippingSubTotal:
  shippingSubTotal = sum(shippingBreakdown.items.price)
ApplyDiscounts:
  Discounts::apply(cart) → mỗi discount type tự sửa line.discountTotal, line.subTotalDiscounted
CalculateTax:
  mỗi line: Taxes::...->getBreakdown(subTotalDiscounted ?? subTotal) → line.taxAmount, line.total
  shipping: tax riêng
Calculate:
  subTotal = sum(line.subTotal)
  subTotalDiscounted = sum(line.subTotalDiscounted ?? line.subTotal)
  discountTotal = sum(line.discountTotal)
  total = sum(line.total) + cart.shippingTotal
```

### 9. Order creation (tóm tắt)
```
Cart::createOrder() → Actions\Carts\CreateOrder
  DB::transaction:
    order = draftOrder ?? new Order
    if cart.hasCompletedOrders() && !allowMultiple → throw DisallowMultipleCartOrdersException
    order.fill(cart_id, fingerprint)
    pipeline: FillOrderFromCart → CreateOrderLines → CreateOrderAddresses → CreateShippingLine → CleanUpOrderLines → MapDiscountBreakdown
    mark discounts as used (trừ discount đã consumed)
    cart.save()
    dispatch MarkAsNewCustomer
```
- Order status mặc định = `config('lunar.orders.draft_status')` = `awaiting-payment`
- `placed_at` null = draft; có giá trị = placed
- Statuses mặc định: `awaiting-payment`, `payment-offline`, `payment-received`, `dispatched` (mỗi status có `label`, `color`, `mailers`, `notifications`, `favourite`)
- Reference sinh bởi `OrderReferenceGenerator` với format `prefix + pad(id, length, char, direction)`

### 10. Pricing resolution (PricingManager::get)
```
1. currency = param ?? Currency::getDefault()
2. customerGroups = param ?? user.customers.customerGroups ?? [CustomerGroup::getDefault()]
3. prices = purchasable.prices filter currency_id
4. nếu rỗng → MissingCurrencyPriceException
5. filter: customer_group_id null OR in customerGroups
6. base = price(min_quantity=1, customer_group_id=null)
7. groupPrice = cheapest price(customer_group_id != null, min_quantity=1)
8. priceBreak = cheapest price(min_quantity > 1, qty >= min_quantity)
9. matched = priceBreak ?? groupPrice ?? base
10. PricingResponse(matched, base, priceBreaks, customerGroupPrices)
11. chạy pricing pipeline
```

### 11. Tax resolution (SystemTaxDriver)
```
taxZone = override ?? GetTaxZone(shippingAddress)
  GetTaxZone: postcode → state → country → TaxZone::getDefault()
taxClass = purchasable.getTaxClass()
taxAmounts = taxZone.taxAmounts where tax_class_id = taxClass.id
nếu prices_inc_tax:
   totalPct = sum(percentage)/100
   priceExTax = round(subTotal / (1 + totalPct))
   nếu taxZone == default zone: phân bổ từng amount, amount cuối = subTotal - priceExTax - tally
   ngược lại: subTotal = priceExTax
mỗi amount: result = round(subTotal * percentage/100)
```

### 12. Discount engine
```
DiscountManager::apply(cart):
  getDiscounts(cart) = Discount::active()->usable(consumed)->channel()->customerGroup()
                       ->where coupon match (null/empty hoặc = cart.coupon_code)
                       ->orderBy(priority desc, id)
  foreach discount: discount.getType().apply(cart)
    nếu discount.stop và đã applied → break
Discount status: active / pending / expired / scheduled
Discount types:
  AmountOff: fixed_value (theo currency) hoặc percentage
  BuyXGetY: mua X tặng Y
Conditions: min_prices (theo currency), coupon, customers, max_uses, max_uses_per_user
Limitations/exclusions: collection, brand, product, product variant
```

### 13. Extension points
- `ModelManifest` — override model
- `AttributeManifest` — đăng ký attribute type
- `FieldTypeManifest` — field type cho admin
- `ShippingManifest` — đăng ký shipping method
- `PaymentManager` — đăng ký payment driver
- `TaxManager` — đăng ký tax driver
- `DiscountManager::addType()` — đăng ký discount type
- Pipelines (cart, cart_lines, order creation, pricing, cart_prune)
- Actions (override qua config)
- Events: `PaymentAttemptEvent`, order/collection/product events
- Observers: `ProductObserver`, `CollectionObserver`, `UrlObserver`, `CartObserver`, `DiscountObserver`, `CustomerObserver`, ...
- Addons (`Addons\Manifest`) — đăng ký addon
- Macros (`HasMacros` trait) — mở rộng model runtime

## Quy ước output BA
Viết tiếng Việt. Mỗi domain cần:
1. **Actors & entry points** — class/method/route, auth requirement
2. **Use cases** — ID, tên, precondition, main flow, alternate flow, postcondition
3. **Business rules** — công thức, validation, constant. Trích file:line khi không rõ
4. **State machines** — order, cart, discount, transaction
5. **Data model** — bảng + cột + lý do
6. **Sequence diagram** — Mermaid
7. **Flowchart** — Mermaid cho logic rẽ nhánh
8. **Edge cases & error handling** — exception class + message
9. **Events & extension points**
10. **Open questions**
