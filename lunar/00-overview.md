# Lunar PHP — Đặc tả nghiệp vụ tổng quan (BA Spec)

> Tài liệu này là điểm vào của bộ đặc tả Lunar PHP. Nó mô tả kiến trúc, service lõi, mô hình tiền tệ, mô hình dữ liệu và các quy ước chung. Các domain chi tiết nằm ở `01-…` đến `08-…`.
>
> **Mục tiêu:** đủ để một coding agent xây dựng lại toàn bộ business logic bằng ngôn ngữ khác mà không cần đọc mã PHP gốc.

---

## 1. Tổng quan hệ thống

Lunar là **bộ package Laravel** (không phải ứng dụng độc lập) cung cấp backend thương mại điện tử kiểu headless: catalog, pricing, cart, checkout, order, payment, tax, discount, multi-channel, multi-language, multi-currency, admin panel.

| Thuộc tính | Giá trị |
|---|---|
| Ngôn ngữ gốc | PHP 8.3+ |
| Framework | Laravel 12/13 |
| Kiến trúc | Package monorepo + Eloquent ORM + Pipeline + Driver/Manager + Filament admin |
| Số package | 8 (`core`, `admin`, `stripe`, `paypal`, `opayo`, `search`, `meilisearch`, `table-rate-shipping`) |
| Số bảng DB | 60 (551 cột) |
| LOC src | ~49.400 |
| Test | 317 file Pest |
| Admin | Filament v3 (Livewire) |
| Search | Laravel Scout + Meilisearch |
| Media | Spatie medialibrary |
| Audit | Spatie activitylog |
| Cache | Spatie blink (in-request memoization) |

### 1.1 Vị trí trong hệ sinh thái

Lunar **không** cung cấp storefront. Nó cung cấp:

```
┌──────────────────────────────────────────────────────────────┐
│ Storefront (BẢN PHẢI TỰ XÂY — Laravel/Livewire/Next/Nuxt...) │
└──────────────────────────┬───────────────────────────────────┘
                           │ gọi Lunar API (PHP) hoặc REST do bạn tự viết
┌──────────────────────────▼───────────────────────────────────┐
│ Lunar core (package)                                         │
│  Models · Managers · Actions · Pipelines · DiscountTypes     │
│  Tax driver · Payment driver · Shipping manifest             │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Laravel (framework) + DB                                     │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ Lunar admin (Filament) — back-office có sẵn                  │
└──────────────────────────────────────────────────────────────┘
```

**Hệ quả khi rebuild:** bạn phải xây **cả storefront** vì Lunar không có. Admin thì có sẵn (Filament) nhưng phải rebuild riêng.

### 1.2 Actors

| Actor | Mô tả | Quyền chính |
|---|---|---|
| **Guest** | Khách chưa đăng nhập | Xem catalog, cart (session), checkout guest (nếu storefront cho) |
| **Customer** | Khách đã đăng nhập, gắn `customer_id` | Cart persist, address book, order history, customer group pricing |
| **User** | Tài khoản Laravel (`auth.providers.users.model`) | Có thể gắn nhiều `Customer` (B2B), dùng cho admin staff |
| **Staff** | Admin user (Filament) | CRUD catalog/order/customer/discount/settings theo permission |
| **Payment gateway** | Stripe/PayPal/Opayo | Webhook/callback |
| **Shipping provider** | Table rate shipping | Quote |
| **Developer** | Tích hợp Lunar vào app | Override model, pipeline, action, driver, addon |

---

## 2. Kiến trúc phân tầng

```
┌──────────────────────────────────────────────────────────────┐
│ Presentation                                                 │
│  Lunar admin (Filament v3) · Storefront (bạn tự xây)         │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Managers (driver-based service)                              │
│  CartSessionManager · PricingManager · TaxManager ·          │
│  DiscountManager · PaymentManager · StorefrontSessionManager │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Pipelines (business logic mở rộng được)                      │
│  Cart: CalculateLines → ApplyShipping → CalculateShippingSubTotal │
│        → ApplyDiscounts → CalculateTax → Calculate           │
│  Order: FillOrderFromCart → CreateOrderLines →               │
│         CreateOrderAddresses → CreateShippingLine →          │
│         CleanUpOrderLines → MapDiscountBreakdown             │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Actions (single-purpose command)                             │
│  Carts/* · Taxes/* · Orders/* · Collections/*                │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Models (Eloquent) + Traits + Casts + Value Objects           │
│  Product · ProductVariant · Price · Cart · CartLine ·        │
│  Order · OrderLine · Transaction · Discount · TaxZone …      │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│ Data (MySQL/PostgreSQL, 60 bảng)                             │
└──────────────────────────────────────────────────────────────┘
```

### 2.1 Nguyên tắc thiết kế cốt lõi

1. **Package, không phải app.** Mọi thứ cấu hình qua `config/lunar/*.php`; mọi thứ mở rộng qua manifest/pipeline/action.
2. **Money là `int` (minor units).** Không dùng float. `DataTypes\Price` bọc `value` + `Currency` + `unitQuantity`.
3. **Model Manifest.** Mỗi model có interface + `ModelManifest` cho phép thay class. Đây là extension point số 1.
4. **Pipeline thay vì kế thừa.** Business logic nằm trong pipeline stage, có thể chèn/thay/xóa qua config.
5. **Action thay vì method khổng lồ.** Mỗi action 1 việc, override qua config key.
6. **Driver/Manager cho biến thể.** Tax, Payment, Search, Shipping đều là driver.
7. **Snapshot order.** Order copy toàn bộ dữ liệu từ cart (giá, tên, địa chỉ) — không join ngược.
8. **Multi-channel.** Mọi entity hiển thị storefront có `channels` (pivot `channelables` với `starts_at`/`ends_at`).
9. **Multi-language bằng JSON.** `attribute_data` là JSON `{attribute_handle: {language: value}}`.
10. **Draft order.** Order được tạo ở trạng thái draft (`placed_at = null`), chỉ "placed" khi payment authorize.

---

## 3. Vòng đời request (Laravel)

Lunar không có front controller riêng — nó chạy trong Laravel:

```mermaid
sequenceDiagram
    participant B as Browser/API
    participant R as Laravel Router
    participant MW as Middleware
    participant C as Controller/Livewire
    participant M as Manager
    participant P as Pipeline
    participant A as Action
    participant DB as Database

    B->>R: HTTP request
    R->>MW: middleware chain (auth, session, ...)
    MW->>C: dispatch
    C->>M: CartSession / Pricing / Taxes / Discounts / Payments
    M->>P: pipeline stages
    P->>A: action
    A->>DB: Eloquent query
    DB-->>A: models
    A-->>P: result
    P-->>M: mutated passable
    M-->>C: DTO
    C-->>B: response
```

### 3.1 Boot sequence (LunarServiceProvider)

`register()`:
1. `registerAddonManifest()` — `Addons\Manifest` (cache `bootstrap/cache/lunar_addons.php`)
2. Singleton: `MeasurementConverter`, `CartModifiers`, `CartLineModifiers`, `OrderModifiers`
3. Singleton: `CartSessionInterface`, `StorefrontSessionInterface`, `ShippingModifiers`, `ShippingManifestInterface`
4. Singleton: `OrderReferenceGeneratorInterface`, `AttributeManifestInterface`, `FieldTypeManifestInterface`, `ModelManifestInterface`
5. Bind: `PricingManagerInterface` (bind, không singleton — stateful)
6. Singleton: `TaxManagerInterface`, `PaymentManagerInterface`, `DiscountManagerInterface`
7. Singleton: `ProvidesTelemetryInsights`, `TelemetryServiceInterface`
8. `Facades\ModelManifest::register()`

`boot()`:
1. Load migrations (trừ khi `lunar.database.disable_migrations`)
2. `registerObservers()` — 18 observer
3. `registerBuilderMacros()` — `orderBySequence`
4. `registerBlueprintMacros()` — `scheduling`, `dimensions`, `userForeignKey`
5. `registerStateListeners()`
6. `ModelManifest::morphMap()`
7. Publish config/translation/migrations (khi console)
8. Register commands: `InstallLunar`, `AddonsDiscover`, `AddressData`, `ScoutIndexerCommand`, `MigrateGetCandy`, `SyncNewCustomerOrders`, `PruneCarts`
9. Schedule `lunar:prune:carts` daily (nếu bật)
10. Macro `Arr::permutate`, `Str::handle`
11. `Converter::setMeasurements(config('lunar.shipping.measurements'))`
12. Listen `Login`/`Logout` → `CartSessionAuthListener`

---

## 4. Các service lõi

### 4.1 Facades

| Facade | Class | Vai trò |
|---|---|---|
| `Lunar\Facades\CartSession` | `CartSessionManager` | Cart gắn session/user |
| `Lunar\Facades\Pricing` | `PricingManager` | Resolve giá |
| `Lunar\Facades\Taxes` | `TaxManager` | Resolve thuế |
| `Lunar\Facades\Discounts` | `DiscountManager` | Resolve + apply discount |
| `Lunar\Facades\Payments` | `PaymentManager` | Payment driver |
| `Lunar\Facades\ShippingManifest` | `ShippingManifest` | Đăng ký + lấy shipping option |
| `Lunar\Facades\AttributeManifest` | `AttributeManifest` | Đăng ký attribute type |
| `Lunar\Facades\FieldTypeManifest` | `FieldTypeManifest` | Đăng ký admin field type |
| `Lunar\Facades\ModelManifest` | `ModelManifest` | Map interface → model |
| `Lunar\Facades\DB` | `DB` | Transaction helper |
| `Lunar\Facades\Search` | `Search` | Search indexer |
| `Lunar\Facades\StorefrontSession` | `StorefrontSessionManager` | Channel/currency/customer group |

### 4.2 Model Manifest

```php
ModelManifest::register(Contracts\Product::class, Product::class);
ModelManifest::register(Contracts\Order::class, Order::class);
// ...
```

- Mọi model có `static modelClass(): string` trả class đã đăng ký (hoặc chính nó).
- `morphMap()` đăng ký morph alias để lưu `purchasable_type` ngắn gọn.
- Khi rebuild: đây là cách thay model mà không sửa core.

### 4.3 Money representation (BẮT BUỘC hiểu đúng)

```
Currency:
  code            = 'USD'
  decimal_places  = 2
  factor          = 10^decimal_places = 100
  exchange_rate   = 1.0

Price (DataTypes\Price):
  value         = 1999        // int, minor units
  currency      = Currency
  unitQuantity  = 1

  decimal()      = value / factor = 19.99
  unitDecimal()  = decimal / unitQuantity
  formatted()    = '$19.99'
```

**Quy tắc:**
- Mọi cột tiền trong DB là `int` (không `decimal`).
- Mọi phép tính dùng `int` + `round()` ở biên.
- `prices_inc_tax()` = `config('lunar.pricing.stored_inclusive_of_tax')`.
- Không bao giờ cộng float trực tiếp.

### 4.4 Cart pipeline (thứ tự bắt buộc)

| # | Stage | Nhiệm vụ |
|---|---|---|
| 1 | `CalculateLines` | Mỗi line: `unitPrice` (từ `GetUnitPrice`) → `subTotal = round(unitPrice.decimal * factor * qty, decimal_places)`; reset `discountTotal/taxAmount/total` |
| 2 | `ApplyShipping` | `shippingBreakdown` = 1 item từ `shippingOptionOverride ?? ShippingManifest::getShippingOption(cart)` |
| 3 | `CalculateShippingSubTotal` | `shippingSubTotal = sum(shippingBreakdown.items.price)` |
| 4 | `ApplyDiscounts` | `Discounts::apply(cart)` — mỗi discount type sửa `line.discountTotal`, `line.subTotalDiscounted` |
| 5 | `CalculateTax` | Mỗi line: `Taxes::...->getBreakdown(subTotalDiscounted ?? subTotal)` → `line.taxAmount`, `line.total`; shipping tax riêng |
| 6 | `Calculate` | `subTotal = sum(line.subTotal)`, `subTotalDiscounted`, `discountTotal`, `total = sum(line.total) + cart.shippingTotal` |

### 4.5 Order creation pipeline (thứ tự bắt buộc)

| # | Stage | Nhiệm vụ |
|---|---|---|
| 1 | `FillOrderFromCart` | Fill order từ cart (user, customer, channel, status=draft, sub_total, total, discount_total, shipping_total, tax_total, currency, exchange_rate, meta); sinh `reference` |
| 2 | `CreateOrderLines` | Tạo/cập nhật `order_lines` từ `cart_lines` (match theo meta diff + purchasable); copy unit_price, quantity, sub_total, discount_total, tax_breakdown, tax_total, total |
| 3 | `CreateOrderAddresses` | Copy `cart_addresses` → `order_addresses` (bỏ `cart_id`, `id`) |
| 4 | `CreateShippingLine` | Nếu có shipping address + option → tạo `order_line` type=`shipping`, quantity=1 |
| 5 | `CleanUpOrderLines` | Xóa order line không còn trong cart (signature md5 của id+type+meta+qty) |
| 6 | `MapDiscountBreakdown` | Map cart line → order line, lưu `discount_breakdown` JSON |

### 4.6 Pricing resolution (PricingManager::get)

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
11. chạy pricing pipeline (config('lunar.pricing.pipelines'))
```

### 4.7 Tax resolution (SystemTaxDriver)

```
taxZone = override ?? GetTaxZone(shippingAddress)
  GetTaxZone: postcode → state → country → TaxZone::getDefault()
taxClass = purchasable.getTaxClass()
taxAmounts = taxZone.taxAmounts where tax_class_id = taxClass.id

nếu prices_inc_tax:
  totalPct = sum(percentage)/100
  priceExTax = round(subTotal / (1 + totalPct))
  nếu taxZone == default zone:
    phân bổ từng amount; amount cuối = subTotal - priceExTax - tally
  ngược lại: subTotal = priceExTax

mỗi amount: result = round(subTotal * percentage/100)
```

### 4.8 Discount engine

```
getDiscounts(cart):
  Discount::active()
    ->usable(cart.consumedDiscountIds())
    ->channel(channels)
    ->customerGroup(groups)
    ->where(coupon match: null/empty hoặc = cart.coupon_code)
    ->where(product/variant/collection/brand scoping)
    ->orderBy(priority desc, id)
apply(cart):
  foreach discount:
    discount.getType().apply(cart)
    nếu discount.stop và đã applied → break
```

Discount types: `AmountOff` (fixed hoặc percentage), `BuyXGetY`.
Discount status: `active` / `pending` / `expired` / `scheduled`.

### 4.9 CartSessionManager

- Session key: `config('lunar.cart_session.session_key')`
- `current()` → `fetchOrCreate(auto_create, estimateShipping, calculate)`
- `fetchOrCreate()`: session cart_id → user's latest unmerged active cart → create new
- Nếu cart đã `hasCompletedOrders()` và `!allowsMultipleOrdersPerCart()` → tạo cart mới
- `associate(cart, user, policy)`: `merge` (mặc định) hoặc `override`
- `createOrder()`: `manager().createOrder(allowMultipleOrders)` → `forget()`
- `setChannel`/`setCurrency`: update cart + unset relation để tính lại

### 4.10 PaymentManager

- `config('lunar.payments.types')` map type → driver
- Default: `cash-in-hand` → driver `offline` → `OfflinePayment`
- `authorized` key: status set sau khi authorize (mặc định `payment-offline`)
- Custom driver: `PaymentManager::extend('name', fn () => new Driver)`

### 4.11 ShippingManifest

```php
ShippingManifest::addOption(ShippingOption $option);
ShippingManifest::getOptions(Cart $cart): Collection;
ShippingManifest::getShippingOption(Cart $cart): ?ShippingOption;
```

`ShippingOption` fields: `identifier`, `name`, `price` (Price), `option`, `meta`, `taxClass`.

---

## 5. Mô hình dữ liệu (60 bảng)

### 5.1 Nhóm bảng

| Nhóm | Bảng |
|---|---|
| **Catalog** | `products`, `product_variants`, `product_types`, `product_associations`, `product_options`, `product_option_values`, `product_option_value_product_variant`, `product_product_option`, `attributes`, `attribute_groups`, `attributables`, `brands`, `brand_collection`, `brand_discount`, `collections`, `collection_groups`, `collection_product`, `collection_customer_group`, `collection_discount`, `tags`, `taggables`, `assets` |
| **Pricing** | `prices`, `currencies`, `customer_groups`, `customer_group_product`, `customer_group_discount` |
| **Discount** | `discounts`, `discountables`, `discount_purchasables`, `discount_user`, `customer_discount`, `cart_line_discount` |
| **Tax** | `tax_classes`, `tax_rates`, `tax_rate_amounts`, `tax_zones`, `tax_zone_countries`, `tax_zone_states`, `tax_zone_postcodes`, `tax_zone_customer_groups` |
| **Cart** | `carts`, `cart_lines`, `cart_addresses` |
| **Order** | `orders`, `order_lines`, `order_addresses`, `transactions` |
| **Customer** | `customers`, `customer_customer_group`, `customer_user`, `addresses`, `countries`, `states` |
| **Channel/Language** | `channels`, `channelables`, `languages` |
| **URL** | `urls` |
| **Media** | `media`, `media_product_variant` |
| **System** | `activity_log` |

### 5.2 Quy ước chung

- Prefix bảng: `config('lunar.database.table_prefix')` (mặc định rỗng).
- Khóa chính: `bigint unsigned` `id`.
- Timestamps: `created_at`, `updated_at`; soft delete: `deleted_at`.
- Tiền: `int` (minor units).
- JSON: `attribute_data`, `meta`, `tax_breakdown`, `discount_breakdown`, `shipping_breakdown`, `data` (discount).
- Pivot có scheduling: `enabled`, `starts_at`, `ends_at`.

### 5.3 Quan hệ chính

```mermaid
erDiagram
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    PRODUCT }o--|| PRODUCT_TYPE : type
    PRODUCT }o--o| BRAND : brand
    PRODUCT ||--o{ PRICE : "via variant"
    PRODUCT_VARIANT ||--o{ PRICE : has
    PRODUCT_VARIANT }o--|| TAX_CLASS : tax
    PRODUCT_VARIANT }o--o{ PRODUCT_OPTION_VALUE : values
    PRODUCT }o--o{ COLLECTION : collections
    PRODUCT }o--o{ CHANNEL : channels
    PRODUCT }o--o{ CUSTOMER_GROUP : groups
    PRODUCT ||--o{ PRODUCT_ASSOCIATION : associations
    PRODUCT ||--o{ URL : urls
    PRODUCT ||--o{ MEDIA : media
    COLLECTION }o--|| COLLECTION_GROUP : group
    CART ||--o{ CART_LINE : lines
    CART ||--o{ CART_ADDRESS : addresses
    CART }o--|| CURRENCY : currency
    CART }o--|| CHANNEL : channel
    CART }o--o| CUSTOMER : customer
    CART }o--o| USER : user
    CART }o--o| TAX_ZONE : tax_zone
    CART }o--o| ORDER : order
    CART_LINE }o--|| PRODUCT_VARIANT : purchasable
    ORDER ||--o{ ORDER_LINE : lines
    ORDER ||--o{ ORDER_ADDRESS : addresses
    ORDER ||--o{ TRANSACTION : transactions
    ORDER }o--|| CURRENCY : currency
    ORDER }o--|| CHANNEL : channel
    ORDER }o--o| CUSTOMER : customer
    ORDER }o--o| USER : user
    ORDER }o--o| CART : cart
    CUSTOMER }o--o{ CUSTOMER_GROUP : groups
    CUSTOMER }o--o{ USER : users
    CUSTOMER ||--o{ ADDRESS : addresses
    CUSTOMER ||--o{ ORDER : orders
    CUSTOMER ||--o{ CART : carts
    DISCOUNT }o--o{ CHANNEL : channels
    DISCOUNT }o--o{ CUSTOMER_GROUP : groups
    DISCOUNT }o--o{ CUSTOMER : customers
    DISCOUNT }o--o{ COLLECTION : collections
    DISCOUNT }o--o{ BRAND : brands
    DISCOUNT ||--o{ DISCOUNTABLE : discountables
    TAX_ZONE ||--o{ TAX_ZONE_COUNTRY : countries
    TAX_ZONE ||--o{ TAX_ZONE_STATE : states
    TAX_ZONE ||--o{ TAX_ZONE_POSTCODE : postcodes
    TAX_ZONE ||--o{ TAX_ZONE_CUSTOMER_GROUP : groups
    TAX_ZONE ||--o{ TAX_RATE : rates
    TAX_RATE ||--o{ TAX_RATE_AMOUNT : amounts
    TAX_RATE_AMOUNT }o--|| TAX_CLASS : class
```

---

## 6. Multi-channel, multi-language, multi-currency

### 6.1 Multi-channel

- Bảng `channels` (`id`, `name`, `handle`, `url`, `default`, `enabled`).
- Pivot `channelables` (`channel_id`, `channelable_type`, `channelable_id`, `enabled`, `starts_at`, `ends_at`).
- `Channel::getDefault()`.
- Entity hiển thị storefront phải được gắn channel + trong thời gian hiệu lực.

### 6.2 Multi-language

- Bảng `languages` (`id`, `code`, `name`, `default`, `enabled`).
- `attribute_data` JSON: `{attribute_handle: {language_code: value}}`.
- `HasTranslations` trait: `translate($attribute, $language)`, `translateAttribute($handle)`.
- Fallback về default language nếu thiếu.

### 6.3 Multi-currency

- Bảng `currencies` (`code`, `name`, `exchange_rate`, `decimal_places`, `enabled`, `default`).
- `Currency::getDefault()`.
- `Price` gắn `currency_id`; cart/order gắn `currency_code` + `exchange_rate`.
- `compare_currency_code` lưu currency gốc để so sánh.

---

## 7. Extension points (quan trọng nhất khi rebuild)

| Điểm mở rộng | Cách dùng | Khi nào dùng |
|---|---|---|
| **ModelManifest** | `ModelManifest::register(Contract::class, MyModel::class)` | Thay model |
| **AttributeManifest** | `AttributeManifest::register(MyAttributeType::class)` | Thêm attribute type |
| **FieldTypeManifest** | `FieldTypeManifest::register(MyFieldType::class)` | Thêm admin field |
| **ShippingManifest** | `ShippingManifest::addOption($option)` | Thêm shipping method |
| **PaymentManager** | `Payments::extend('name', fn () => new Driver)` | Thêm payment |
| **TaxManager** | `Taxes::extend('name', fn () => new Driver)` | Thêm tax driver |
| **DiscountManager** | `Discounts::addType(MyDiscountType::class)` | Thêm discount type |
| **Pipelines** | `config('lunar.cart.pipelines.cart')` | Chèn/thay logic |
| **Actions** | `config('lunar.cart.actions.*')` | Thay action |
| **Events** | `Event::listen(...)` | Side effect |
| **Observers** | `Model::observe(...)` | Side effect |
| **Macros** | `Product::macro('foo', ...)` | Thêm method runtime |
| **Addons** | `Addons\Manifest` | Đóng gói extension |

---

## 8. Yêu cầu phi chức năng

| Yêu cầu | Chi tiết |
|---|---|
| **Performance** | Cart calculation phải < 100ms với 50 lines; eager load theo `config('lunar.cart.eager_load')`; `Blink` memoize trong request |
| **Concurrency** | Order creation trong `DB::transaction`; discount consumption idempotent (retry không double-consume) |
| **Security** | Laravel auth; policy; fingerprint cart chống sửa giá; payment webhook verify signature |
| **Multi-channel** | Mọi query storefront lọc channel + thời gian hiệu lực |
| **Multi-language** | Mọi text qua `translate()`; fallback default |
| **Multi-currency** | Giá theo currency; `exchange_rate` snapshot trên order |
| **Audit** | `activity_log` (Spatie), `LogsActivity` trait |
| **Search** | Scout + Meilisearch; indexer theo model |
| **Test** | Pest, 317 file |

---

## 9. Quy ước đặt tên & ánh xạ khi rebuild

| Lunar | Ý nghĩa | Gợi ý ánh xạ |
|---|---|---|
| `Model` (Eloquent) | Entity + persistence | Entity + Repository |
| `Manager` | Service điều phối | Service |
| `Action` | Command 1 việc | Command/UseCase |
| `Pipeline` | Chain of responsibility | Middleware/Chain |
| `Driver` | Strategy | Strategy |
| `Manifest` | Registry | Registry |
| `DataTypes\Price` | Value object tiền | Money value object |
| `ValueObjects\Cart\*` | Breakdown | Value object |
| `Casts\*` | Serialization | Mapper |
| `Traits\*` | Cross-cutting | Mixin/Decorator |
| `Facade` | Service locator | DI Container |
| `ModelManifest` | Model override | Plugin registry |

---

## 10. Câu hỏi mở / điểm cần quyết định khi rebuild

1. **Không có storefront** — phải xây mới. Chọn SSR hay SPA?
2. **Không có REST API** — Lunar là PHP package. Nếu rebuild bằng ngôn ngữ khác, phải tự định nghĩa API contract.
3. **Filament admin** — rebuild bằng gì? (React Admin, Refine, custom?)
4. **`attribute_data` JSON** — giữ JSON linh hoạt hay chuyển sang EAV/bảng riêng?
5. **Pipeline pattern** — giữ hay thay bằng middleware/event?
6. **Model Manifest** — cần không nếu không có nhu cầu override?
7. **Multi-channel** — có cần không? Nếu không, bỏ `channelables` để đơn giản.
8. **`prices_inc_tax`** — chọn một chế độ cố định hay giữ cấu hình?
9. **BuyXGetY** — thuật toán phức tạp; cần đặc tả kỹ (xem `03-pricing-discount-tax.md`).
10. **Subscription** — Lunar **không có** subscription native. Nếu cần, phải tự xây.
11. **Fulfillment/shipping label** — Lunar không có fulfillment module đầy đủ; chỉ có order line type `shipping`.
12. **Refund** — phụ thuộc payment driver; không có refund workflow chuẩn.

---

## 11. Bản đồ tài liệu

| File | Nội dung |
|---|---|
| `00-overview.md` | Tài liệu này |
| `01-core-framework.md` | Service provider, manifest, pipeline, cast, trait, event, observer, job, command, exception, helper, config, addon, telemetry |
| `02-catalog.md` | Product, variant, type, attribute, collection, brand, option, association, media, URL, tag, channel, language, search |
| `03-pricing-discount-tax.md` | Price, PricingManager, Discount, DiscountTypes, TaxZone/Rate, Currency |
| `04-cart-checkout.md` | Cart, CartLine, CartAddress, CartSessionManager, cart pipelines/actions, validation, shipping option |
| `05-order-payment.md` | Order, OrderLine, OrderAddress, Transaction, order creation pipeline, payment driver, status, reference |
| `06-customer-auth.md` | Customer, CustomerGroup, User, Address, auth, policy, staff |
| `07-admin-filament.md` | Filament resources, pages, widgets, forms, tables, actions, Livewire |
| `08-extension-packages.md` | Stripe, PayPal, Opayo, Search/Meilisearch, TableRateShipping |
| `09-rebuild-guide.md` | Scope, kiến trúc đích, phases, ánh xạ, defect, test strategy |
| `diagrams-index.md` | Danh mục sơ đồ |
| `db_schema.json` | Schema máy đọc: 60 bảng, 551 cột |
| `CONTEXT.md` | Context chia sẻ cho agent |
