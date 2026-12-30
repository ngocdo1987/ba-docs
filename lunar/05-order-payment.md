# 05 — Order, Payment, Transaction & Order Lifecycle

> **Domain**: Order / OrderLine / OrderAddress / Transaction / Order creation pipeline / Reference / Statuses / Payment drivers / Fulfillment-Refund hooks
> **Base**: `packages/core` (Lunar PHP)
> **Mục tiêu**: đặc tả đủ chi tiết để team khác rebuild sang ngôn ngữ khác mà **không cần đọc source PHP**.

---

## 0. Actors & Entry Points

| Actor | Entry point | Auth | Ghi chú |
|---|---|---|---|
| Storefront shopper | `Cart::createOrder(bool $allowMultipleOrders = false, ?int $orderIdToUpdate = null)` | session cart | Ủy quyền cho `Actions\Carts\CreateOrder` |
| Storefront shopper | `CartSessionManager::createOrder(bool $forget = true)` | session | Gọi `Cart::createOrder(allowMultipleOrders: $this->allowsMultipleOrdersPerCart())`, sau đó `forget()` session cart |
| Payment driver | `PaymentManager::driver($key)->cart($cart)->withData($data)->authorize()` | — | Trả `PaymentAuthorize` |
| Payment driver | `PaymentManager::driver($key)->order($order)->authorize()` | — | Dùng khi authorize lại một order đã tồn tại |
| Admin | `UpdatesOrderStatus::updateStatus(Order, array $data)` | Filament panel | Đổi status + gửi mailers |
| Admin | `ManageOrder::getCaptureAction()` → `$transaction->capture($amount)` | Filament panel | Capture intent |
| Admin | `ManageOrder::getRefundAction()` → `$transaction->refund($amount, $notes)` | Filament panel | Refund capture |
| Queue worker | `Jobs\Orders\MarkAsNewCustomer` | — | Chạy sau khi tạo order |
| System | `Actions\Orders\GenerateOrderReference` | — | Sinh `reference` |

**Không có** API/route HTTP nào trong `core` cho order — toàn bộ là domain API. Route thuộc về app hoặc `packages/admin`.

---

## 1. `Order` model

`Lunar\Models\Order` — `packages/core/src/Models/Order.php`

```php
class Order extends BaseModel implements Contracts\Order
{
    use HasFactory, HasMacros, HasTags, LogsActivity, Searchable;

    protected $casts = [...];
    protected $guarded = [];          // mass-assignment hoàn toàn mở
    protected static function newFactory() { return OrderFactory::new(); }
}
```

- `BaseModel` (abstract) tự set table = `config('lunar.database.table_prefix') . 'orders'` (mặc định prefix `lunar_`) và connection = `config('lunar.database.connection')`.
- `HasModelExtending` (trong `BaseModel`) cung cấp `static modelClass()` → trả class đã đăng ký trong `ModelManifest` (mặc định chính nó). **Đây là extension point chính để thay model.**
- `$guarded = []` ⇒ mọi cột đều mass-assignable. Đây là chủ ý (admin cần ghi mọi field).

### 1.1 Bảng `lunar_orders` — cột vật lý (sau toàn bộ migration)

| # | Cột | Kiểu | Null | Default | Index/FK | Ghi chú |
|---:|---|---|---|---|---|---|
| 1 | `id` | bigint unsigned AI | no | — | PK | |
| 2 | `customer_id` | bigint unsigned | **yes** | — | FK → `customers.id` | Thêm bởi `2022_01_18_100001`, đặt `after('id')` |
| 3 | `user_id` | bigint unsigned (hoặc uuid/int theo `lunar.database.users_id_type`) | **yes** | — | FK → bảng user của app | Blueprint macro `userForeignKey(nullable: true)` |
| 4 | `cart_id` | bigint unsigned | **yes** | — | FK → `carts.id`, `nullOnDelete` | Thêm bởi `2023_06_07_100000`, `after('user_id')` |
| 5 | `channel_id` | bigint unsigned | **no** | — | FK → `channels.id` | |
| 6 | `new_customer` | boolean | no | `0` | index | `after('channel_id')` |
| 7 | `status` | varchar(255) | **no** | — | index | Không có default ở DB; app luôn set |
| 8 | `reference` | varchar(255) | yes | — | **UNIQUE** | Sinh bởi reference generator |
| 9 | `customer_reference` | varchar(255) | yes | — | — | Do app tự set; pipeline luôn reset `null` |
| 10 | `sub_total` | bigint unsigned | no | — | index | Minor units |
| 11 | `discount_breakdown` | json | yes | — | — | `after('sub_total')` |
| 12 | `discount_total` | bigint unsigned | no | `0` | index | |
| 13 | `shipping_breakdown` | json | yes | — | — | `after('discount_total')` |
| 14 | `shipping_total` | bigint unsigned | no | `0` | index | |
| 15 | `tax_breakdown` | json | **no** | — | — | Bắt buộc có (ít nhất `[]`) |
| 16 | `tax_total` | bigint unsigned | no | — | index | |
| 17 | `total` | bigint unsigned | no | — | index | |
| 18 | `notes` | text | yes | — | — | |
| 19 | `currency_code` | varchar(3) | **no** | — | — | ISO 4217 |
| 20 | `compare_currency_code` | varchar(3) | yes | — | — | Currency mặc định của store |
| 21 | `exchange_rate` | decimal(10,4) | no | `1` | — | |
| 22 | `placed_at` | datetime | yes | — | index | `NULL` = draft, có giá trị = placed |
| 23 | `meta` | json | yes | — | — | |
| 24 | `created_at` / `updated_at` | timestamp | yes | — | — | |
| 25 | `fingerprint` | varchar(255) | yes | — | index | Thêm bởi `2024_07_23_100000` |

> **Lưu ý rebuild**: `tax_breakdown` là `NOT NULL` trong khi `discount_breakdown` / `shipping_breakdown` là nullable. `sub_total`, `tax_total`, `total` là `unsigned` ⇒ **không thể âm** (refund không ghi vào order, chỉ ghi `transactions`).

### 1.2 Casts

| Thuộc tính | Cast | Kiểu trả về khi đọc |
|---|---|---|
| `tax_breakdown` | `Lunar\Base\Casts\TaxBreakdown` | `ValueObjects\Cart\TaxBreakdown` (object chứa `Collection $amounts`) |
| `meta` | `AsArrayObject` | `ArrayObject` (truy cập `->foo`) |
| `placed_at` | `datetime` | `Illuminate\Support\Carbon` |
| `sub_total` | `Lunar\Base\Casts\Price` | `DataTypes\Price` |
| `discount_total` | `Price` | `Price` |
| `discount_breakdown` | `Lunar\Base\Casts\DiscountBreakdown` | `Collection` of object `{discount_id, lines: Collection<{quantity, line: OrderLine}>, total: Price}` |
| `shipping_breakdown` | `Lunar\Base\Casts\ShippingBreakdown` | `ValueObjects\Cart\ShippingBreakdown` (`Collection $items`) |
| `tax_total` | `Price` | `Price` |
| `total` | `Price` | `Price` |
| `shipping_total` | `Price` | `Price` |
| `new_customer` | `boolean` | `bool` |

**KHÔNG cast**: `exchange_rate` (đọc ra string từ decimal), `status`, `reference`, `customer_reference`, `currency_code`, `compare_currency_code`, `notes`, `fingerprint`, `cart_id`.

`Price` cast (`Base/Casts/Price.php`):
- `get()`: lấy `$model->currency ?: Currency::getDefault()`; strip mọi ký tự không phải số (`preg_replace('/[^0-9]/','',$value)`); validate `nullable|numeric`; trả `new Price((int)$value, $currency, $model->priceable->unit_quantity ?? $model->unit_quantity ?? 1)`.
- `set()`: ghi **nguyên giá trị** (không convert). Nếu gán một `Price` object, PHP sẽ gọi `__toString()` của `Price` → trả `$this->value` (int). **Đây là lý do mọi assignment đều dùng `->value` tường minh trong pipeline.**

### 1.3 Quan hệ

| Method | Loại | Định nghĩa chính xác | Ghi chú |
|---|---|---|---|
| `channel()` | BelongsTo | `belongsTo(Channel::modelClass())` | FK `channel_id` |
| `cart()` | BelongsTo | `belongsTo(Cart::modelClass())` | FK `cart_id`; có thể null |
| `lines()` | HasMany | `hasMany(OrderLine::modelClass())->orderBy('id')` | **Luôn order by id ASC** — test khẳng định contract này (Postgres không đảm bảo insertion order) |
| `physicalLines()` | HasMany | `lines()->whereType('physical')` | Kế thừa orderBy id |
| `digitalLines()` | HasMany | `lines()->whereType('digital')` | |
| `shippingLines()` | HasMany | `lines()->whereType('shipping')` | |
| `productLines()` | HasMany | `lines()->where('type','!=','shipping')` | Gồm physical + digital + mọi type khác |
| `currency()` | BelongsTo | `belongsTo(Currency::modelClass(), 'currency_code', 'code')` | **FK nằm trên orders (`currency_code`) trỏ tới `currencies.code`**, không phải `currencies.id` |
| `addresses()` | HasMany | `hasMany(OrderAddress::modelClass(), 'order_id')` | |
| `shippingAddress()` | HasOne | `hasOne(OrderAddress::modelClass(), 'order_id')->whereType('shipping')` | |
| `billingAddress()` | HasOne | `hasOne(OrderAddress::modelClass(), 'order_id')->whereType('billing')` | |
| `transactions()` | HasMany | `hasMany(Transaction::modelClass())->orderBy('created_at','desc')` | **Mới nhất trước** |
| `captures()` | HasMany | `transactions()->whereType('capture')` | Kế thừa orderBy created_at desc |
| `intents()` | HasMany | `transactions()->whereType('intent')` | |
| `refunds()` | HasMany | `transactions()->whereType('refund')` | |
| `customer()` | BelongsTo | `belongsTo(Customer::modelClass())` | |
| `user()` | BelongsTo | `belongsTo(config('auth.providers.users.model'))` | Model user của app, không phải Lunar |
| `tags()` | MorphToMany | `morphToMany(Tag::modelClass(), 'taggable', "{$prefix}taggables")->withTimestamps()` | Từ `HasTags` |

`Contracts\Order` (`src/Models/Contracts/Order.php`) khai báo **tất cả** các quan hệ trên trừ `tags()`, cộng `isDraft()` và `isPlaced()`. Không khai báo kiểu trả về của `getStatusLabelAttribute` (accessor).

### 1.4 Phương thức

```php
public function getStatusLabelAttribute(): string
{
    $statuses = config('lunar.orders.statuses');
    return $statuses[$this->status]['label'] ?? $this->status;
}
```
- Là **accessor**, dùng qua `$order->status_label`.
- Fallback: nếu status không có trong config → trả chính chuỗi status.
- Nếu `config('lunar.orders.statuses')` là `null` → `$statuses[...]` trên null ⇒ PHP 8 warning + null ⇒ trả `$this->status`. (Thực tế config luôn có.)

```php
public function isDraft(): bool  { return ! $this->isPlaced(); }
public function isPlaced(): bool { return ! blank($this->placed_at); }
```
- `blank()` của Laravel: `null`, `''`, `0`, `'0'`, `[]`, `false` đều là blank. `Carbon` object luôn non-blank.
- **Không có** state machine cứng: bất kỳ `status` string nào cũng hợp lệ ở tầng model.

```php
public static function getDefaultLogExcept(): array { return ['status']; }
```
- `status` bị loại khỏi generic activity log; thay đổi status được log riêng bởi `OrderObserver` (xem §16).

### 1.5 Traits

| Trait | Tác dụng cho Order |
|---|---|
| `HasFactory` | `OrderFactory` |
| `HasMacros` | `Order::macro(...)` runtime extension |
| `HasTags` | `tags()`, `syncTags(Collection)` → dispatch `Jobs\SyncTags` |
| `LogsActivity` | Spatie activitylog với `useLogName('lunar')`, `logAll()`, `logExcept(['updated_at', ...static::getActivitylogExcept()])`, `logOnlyDirty()`, `dontSubmitEmptyLogs()` |
| `Searchable` | Laravel Scout; indexer = `Lunar\Search\OrderIndexer` |

`OrderIndexer` (`src/Search/OrderIndexer.php`):
- `getSortableFields()`: `customer_id`, `user_id`, `channel_id`, `created_at`, `updated_at`, `total`
- `getFilterableFields()`: `customer_id`, `user_id`, `status`, `placed_at`, `channel_id`, `tags`, `__soft_deleted`
- `toSearchableArray()`: `id` (string), `channel` (name), `reference`, `customer_reference`, `status`, `placed_at` (timestamp), `created_at` (timestamp), `sub_total`, `total`, `currency_code`, `charges[]` (`reference`), `currency`, `lines[]` (`description`, `identifier`), `{type}_{field}` cho mọi address field + `{type}_country` + `{type}_fullname`, `tags[]`.
- **Rebuild note**: nếu không dùng search engine, có thể bỏ toàn bộ `Searchable` mà không ảnh hưởng domain order.

---

## 2. `OrderLine` model

`Lunar\Models\OrderLine` — `src/Models/OrderLine.php`

```php
class OrderLine extends BaseModel implements Contracts\OrderLine
{
    use HasFactory, HasMacros, LogsActivity;
    protected $guarded = [];
    protected $casts = [...];
}
```

### 2.1 Bảng `lunar_order_lines`

| # | Cột | Kiểu | Null | Default | Index/FK | Ghi chú |
|---:|---|---|---|---|---|---|
| 1 | `id` | bigint unsigned AI | no | — | PK | |
| 2 | `order_id` | bigint unsigned | no | — | FK → `orders.id` | |
| 3 | `purchasable_type` | varchar(255) | **yes** | — | phần của morph index | Trở thành nullable từ `2026_08_26_100000` |
| 4 | `purchasable_id` | bigint unsigned | **yes** | — | morph index | Shipping line dùng `NULL/NULL` |
| 5 | `type` | varchar(255) | no | — | index | `physical` / `digital` / `shipping` |
| 6 | `description` | varchar(255) | no | — | — | snapshot tại thời điểm đặt hàng |
| 7 | `option` | varchar(255) | yes | — | — | snapshot |
| 8 | `identifier` | varchar(255) | no | — | index | SKU/identifier của purchasable hoặc shipping option |
| 9 | `unit_price` | bigint unsigned | no | — | index | Giá 1 đơn vị (minor units) |
| 10 | `unit_quantity` | smallint unsigned | no | `1` | index | Số lượng "đơn vị" trong 1 item (vd 1 gói = 100g) |
| 11 | `quantity` | int unsigned | no | — | — | Đổi từ smallint → int (`2022_03_30_100000`) |
| 12 | `sub_total` | bigint unsigned | no | — | index | Trước giảm giá |
| 13 | `discount_total` | bigint unsigned | no | `0` | index | |
| 14 | `tax_breakdown` | json | **no** | — | — | |
| 15 | `tax_total` | bigint unsigned | no | — | index | |
| 16 | `total` | bigint unsigned | no | — | index | |
| 17 | `notes` | text | yes | — | — | Pipeline luôn ghi `null` |
| 18 | `meta` | json | yes | — | — | Nguồn gốc của line matching |
| 19 | `created_at` / `updated_at` | timestamp | yes | — | — | |

### 2.2 Casts

| Thuộc tính | Cast |
|---|---|
| `unit_quantity` | `integer` |
| `quantity` | `integer` |
| `meta` | `AsArrayObject` |
| `tax_breakdown` | `TaxBreakdown` |
| `unit_price` | `Price` |
| `sub_total` | `Price` |
| `tax_total` | `Price` |
| `discount_total` | `Price` |
| `total` | `Price` |

### 2.3 Quan hệ

| Method | Loại | Định nghĩa |
|---|---|---|
| `order()` | BelongsTo | `belongsTo(Order::modelClass())` |
| `purchasable()` | MorphTo | `morphTo()` — có thể `NULL` với shipping line |
| `currency()` | HasOneThrough | `hasOneThrough(Currency, Order, 'id', 'code', 'order_id', 'currency_code')` |

`currency()` giải thích: through = `Order`, `firstKey` = `orders.id` khớp với `order_lines.order_id`, `secondKey` = `currencies.code` khớp với `orders.currency_code`. ⇒ `$orderLine->currency` trả `Currency` của order cha.

### 2.4 Observer: `OrderLineObserver` (validation)

Chạy ở `creating` và `updating`:
1. Nếu `purchasable_type === null` → **return sớm** (self-describing line: shipping, ad-hoc charge).
2. Resolve class: `class_exists($type) ? $type : Relation::getMorphedModel($type)`.
3. Nếu không resolve được **hoặc** class không implement `Lunar\Base\Purchasable` → throw `NonPurchasableItemException($purchasableModel)`.

Message: `'The ":class" model does not implement the purchasable interface.'` (từ `resources/lang/en/exceptions.php`).

**Đây là validation duy nhất ở tầng model cho OrderLine.** Không có validation số lượng / giá.

---

## 3. `OrderAddress` model

`Lunar\Models\OrderAddress` — `src/Models/OrderAddress.php`

```php
class OrderAddress extends BaseModel implements Addressable, Contracts\OrderAddress
{
    use HasFactory, HasMacros, HasPersonalDetails, LogsActivity;
    protected $fillable = [...];   // KHÔNG dùng $guarded
    protected $casts = ['meta' => AsArrayObject::class];
}
```

### 3.1 Bảng `lunar_order_addresses`

| # | Cột | Kiểu | Null | Default | Index/FK |
|---:|---|---|---|---|---|
| 1 | `id` | bigint unsigned AI | no | — | PK |
| 2 | `order_id` | bigint unsigned | no | — | FK → `orders.id` |
| 3 | `country_id` | bigint unsigned | yes | — | FK → `countries.id` |
| 4 | `title` | varchar(255) | yes | — | — |
| 5 | `first_name` | varchar(255) | yes | — | — |
| 6 | `last_name` | varchar(255) | yes | — | — |
| 7 | `company_name` | varchar(255) | yes | — | — |
| 8 | `tax_identifier` | varchar(255) | yes | — | — (thêm `2025_02_14_100010`, `after('company_name')`) |
| 9 | `line_one` | varchar(255) | yes | — | — |
| 10 | `line_two` | varchar(255) | yes | — | — |
| 11 | `line_three` | varchar(255) | yes | — | — |
| 12 | `city` | varchar(255) | yes | — | — |
| 13 | `state` | varchar(255) | yes | — | — |
| 14 | `postcode` | varchar(255) | yes | — | — |
| 15 | `delivery_instructions` | varchar(255) | yes | — | — |
| 16 | `contact_email` | varchar(255) | yes | — | — |
| 17 | `contact_phone` | varchar(255) | yes | — | — |
| 18 | `type` | varchar(255) | no | `'shipping'` | index |
| 19 | `shipping_option` | varchar(255) | yes | — | — |
| 20 | `meta` | json | yes | — | — |
| 21 | `created_at` / `updated_at` | timestamp | yes | — | — |

### 3.2 `type` semantics

- Chỉ có **2 giá trị được hệ thống dùng**: `'shipping'` và `'billing'`.
- Không có enum/check constraint ở DB — bất kỳ string nào cũng lưu được, nhưng `shippingAddress()` / `billingAddress()` chỉ tìm đúng 2 giá trị này; `CreateOrderAddresses` match theo `type` nên type lạ sẽ tạo address "mồ côi" (không truy cập được qua 2 relation chuẩn).
- Với cart không shippable (digital-only), **chỉ có address `billing`** được tạo.

### 3.3 Snapshot semantics (rất quan trọng khi rebuild)

`OrderAddress` là **bản sao đông cứng (immutable snapshot)** của `CartAddress` tại thời điểm tạo order:

- `CreateOrderAddresses` copy **toàn bộ** attribute của `CartAddress` (trừ `cart_id`, `id`) và gán `order_id`.
- Sau khi tạo, **không có cơ chế nào** đồng bộ ngược từ `Address` (address book của customer) hay từ `CartAddress` sang `OrderAddress`.
- Sửa địa chỉ trong address book **không** làm thay đổi order cũ.
- `OrderAddress` **không** có `customer_id`, `address_id` hay bất kỳ back-reference nào tới address gốc ⇒ không thể truy vết.
- `country()` là quan hệ duy nhất tới dữ liệu tham chiếu (bảng `countries`), nên nếu country bị xoá/đổi tên thì hiển thị order cũ sẽ đổi theo. Tất cả field text còn lại là snapshot.

### 3.4 Accessor

`HasPersonalDetails::getFullNameAttribute()`:
```php
trim(preg_replace('/\s+/', ' ', "{$this->title} {$this->first_name} {$this->last_name}"))
```
⇒ `$orderAddress->full_name`. Không trim dấu phẩy, chỉ gộp khoảng trắng.

### 3.5 Quan hệ

| Method | Loại |
|---|---|
| `order()` | `belongsTo(Order::modelClass())` |
| `country()` | `belongsTo(Country::modelClass())` |

`Contracts\OrderAddress` chỉ khai báo 2 quan hệ này.

---

## 4. `Transaction` model

`Lunar\Models\Transaction` — `src/Models/Transaction.php`

```php
class Transaction extends BaseModel implements Contracts\Transaction
{
    use HasFactory, HasMacros, LogsActivity;
    protected $guarded = [];
    protected $casts = [
        'refund' => 'bool',          // ⚠ CỘT NÀY ĐÃ BỊ XOÁ — cast là di sản, vô hại
        'amount' => Price::class,
        'meta'   => AsArrayObject::class,
    ];
}
```

`Contracts\Transaction` là **interface rỗng** (`interface Transaction {}`) — không ràng buộc gì.

### 4.1 Bảng `lunar_transactions`

| # | Cột | Kiểu | Null | Default | Index/FK | Ghi chú |
|---:|---|---|---|---|---|---|
| 1 | `id` | bigint unsigned AI | no | — | PK | |
| 2 | `parent_transaction_id` | bigint unsigned | yes | — | FK → `transactions.id` (self) | Thêm `2022_03_17_100000`, `after('id')`. **Không có quan hệ Eloquent nào định nghĩa cho cột này** |
| 3 | `order_id` | bigint unsigned | no | — | FK → `orders.id` | |
| 4 | `success` | boolean | no | — | index | **Không cast** ⇒ đọc ra `int` 0/1 trên MySQL |
| 5 | `type` | enum(`refund`,`intent`,`capture`) | no | `'capture'` | index | `after('success')` |
| 6 | `captured_at` | datetime | yes | — | index | Driver tự set (Stripe/Opayo/PayPal). Không cast, không có trong `$casts` |
| 7 | `driver` | varchar(255) | no | — | — | Key driver thanh toán (`stripe`, `paypal`, `opayo`, ...) |
| 8 | `amount` | int unsigned | no | — | index | Minor units |
| 9 | `reference` | varchar(255) | no | — | index | Charge/intent/refund ID từ provider |
| 10 | `status` | varchar(255) | no | — | — | Trạng thái provider (`settled`, `succeeded`, `requires_capture`, ...) |
| 11 | `notes` | varchar(255) | yes | — | — | |
| 12 | `card_type` | varchar(255) | yes | — | — | Ban đầu varchar(25) NOT NULL → nullable (`2026_03_21_204650`) |
| 13 | `last_four` | varchar(255) | yes | — | — | smallint → varchar(4) → varchar nullable |
| 14 | `meta` | json | yes | — | — | |
| 15 | `created_at` / `updated_at` | timestamp | yes | — | — | |

> ⚠ **Cột `refund` (boolean) đã bị drop** trong `2022_03_17_100000`. Cast `'refund' => 'bool'` còn sót lại chỉ gây đọc `null` → `false`. Khi rebuild: **bỏ cột này**, dùng `type = 'refund'`.

### 4.2 Types (`type`)

| Type | Ý nghĩa | Ai tạo |
|---|---|---|
| `intent` | Ủy quyền/giữ tiền (authorize, chưa capture) | Driver (Stripe `requires_capture`), PayPal, Opayo |
| `capture` | Đã thu tiền | Driver (Stripe `StoreCharges`, PayPal capture, Opayo Payment) |
| `refund` | Hoàn tiền | `driver->refund()` (Stripe tạo row mới với `type='refund'`) |

`OfflinePayment` **không tạo transaction nào** (xem §11).

### 4.3 Quan hệ & phương thức

```php
public function order(): BelongsTo
{
    return $this->belongsTo(Order::modelClass());
}

public function currency(): HasOneThrough
{
    return $this->hasOneThrough(Currency::modelClass(), Order::modelClass(),
        'id', 'code', 'order_id', 'currency_code');
}

public function driver()
{
    return Payments::driver($this->driver);   // Lunar\Facades\Payments
}

public function paymentChecks()
{
    return $this->driver()->getPaymentChecks($this);
}

public function refund(int $amount, $notes = null)
{
    return $this->driver()->refund($this, $amount, $notes);
}

public function capture(int $amount = 0)
{
    return $this->driver()->capture($this, $amount);
}
```

Chi tiết quan trọng:
- `driver()` **resolve lại mỗi lần gọi** qua `PaymentManager` (không cache). `$this->driver` là **key trong `config('lunar.payments.types')` hoặc key đã `Payments::extend()`** — không phải tên class.
- `paymentChecks()` gọi `getPaymentChecks()` — method này **không nằm trong `PaymentTypeInterface`**, chỉ có trên `AbstractPayment`. Driver không extend `AbstractPayment` sẽ fatal.
- `refund()` / `capture()` **không** cập nhật `Transaction` hiện tại; driver tự tạo transaction mới (hoặc không tạo gì với OfflinePayment).
- `amount` cast sang `Price` ⇒ `$transaction->amount->value` là int minor units; `$transaction->amount->formatted` là string đã format.
- Không có `parent()` / `children()` relation dù có `parent_transaction_id`. Khi rebuild nên thêm.

### 4.4 Observer: `TransactionObserver`

Chạy ở `created`:

```php
activity()
    ->causedBy(auth()->user())
    ->performedOn($transaction->order)     // log lên ORDER, không phải transaction
    ->event($transaction->type)            // 'capture' | 'intent' | 'refund'
    ->withProperties([
        'amount'    => $transaction->amount->value,
        'type'      => $transaction->type,
        'status'    => $transaction->status,
        'card_type' => $transaction->card_type,
        'last_four' => $transaction->last_four,
        'reference' => $transaction->reference,
        'notes'     => $transaction->notes ?: '',
    ])->log('created');
```

⇒ Activity log entry: `log_name = 'lunar'`, `subject = Order`, `event = <type>`, `description = 'created'`, `properties` như trên.

---

## 5. Order creation pipeline

### 5.1 `Actions\Carts\CreateOrder`

`src/Actions/Carts/CreateOrder.php` — class `final`, extends `AbstractAction`.

**Signature**
```php
public function execute(
    CartContract $cart,
    bool $allowMultipleOrders = false,
    ?int $orderIdToUpdate = null
): self
```

**Trả về**: `$this` (không trả Order). Lấy Order qua `->then(fn ($order) => ...)` — `AbstractAction::then(Closure $cb)` gọi `$cb($this->passThrough)`.

**Toàn bộ flow (bên trong `Lunar\Facades\DB::transaction`)**

```
1.  $order = $cart->draftOrder($orderIdToUpdate)->first()
             ?: App::make(OrderContract::class);
       // draftOrder() = hasOne(Order)->whereNull('placed_at')
       //   + optional ->where('id', $orderIdToUpdate)
       // ?: nghĩa là nếu không có draft → new instance (chưa save)

2.  $alreadyConsumed = $cart->consumedDiscountIds();
       // ⚠ ĐỌC TRƯỚC PIPELINE — vì MapDiscountBreakdown ghi đè breakdown,
       //   sau pipeline mọi discount sẽ trông như "đã dùng"

3.  if ($cart->hasCompletedOrders() && ! $allowMultipleOrders)
        throw new DisallowMultipleCartOrdersException;
       // hasCompletedOrders() = completedOrders()->count() > 0
       // completedOrders() = hasMany(Order)->whereNotNull('placed_at')

4.  $order->fill([
        'cart_id'     => $cart->id,
        'fingerprint' => $cart->fingerprint(),
    ]);
       // CHƯA save — pipeline FillOrderFromCart sẽ save

5.  $order = app(Pipeline::class)
        ->send($order)
        ->through(config('lunar.orders.pipelines.creation', []))
        ->thenReturn(fn ($order) => $order);
       // 6 bước, xem 5.2 → 5.7

6.  $cart->discounts?->each(function ($discount) use ($cart, $alreadyConsumed) {
        if ($alreadyConsumed->contains($discount->discount->id)) return;
        $discount->markAsUsed($cart)->discount->save();
    });

7.  $cart->forgetConsumedDiscountIds();   // xoá memo

8.  $cart->save();

9.  MarkAsNewCustomer::dispatch($order->id);   // QUEUED

10. $order->refresh();

11. return $order;   // → $this->passThrough
```

**Ghi chú quan trọng**

- `$cart->draftOrder(...)->first()` **không** kiểm tra `fingerprint` hay `total`. Nghĩa là nếu cart đã có draft order (bất kể nội dung), pipeline sẽ **cập nhật lại** draft đó. `Cart::currentDraftOrder()` (khác) mới là method có kiểm tra `fingerprint` + `total`.
- `$orderIdToUpdate` cho phép chỉ định draft order cụ thể; nếu id đó không phải draft (đã placed) → `first()` trả null → tạo order mới.
- `MarkAsNewCustomer::dispatch()` là **queued** (không phải `dispatchSync`) ⇒ trong test phải `Queue::fake()` hoặc `dispatchSync`.
- `$cart->save()` sau pipeline để persist `discounts`/`completed_at`... (thực tế `Cart` không lưu `discounts`; đây là save "cho chắc").
- **Không** set `completed_at` trên cart ở đây.
- `DB::transaction` là `Lunar\Facades\DB` — wrapper tôn trọng `lunar.database.connection`.

**Exception**

```php
class DisallowMultipleCartOrdersException extends LunarException
{
    public function __construct() {
        $this->message = __('lunar::exceptions.disallow_multiple_cart_orders');
    }
}
```
Message: `'Carts can only have one order associated to them.'`

### 5.2 `FillOrderFromCart`

`src/Pipelines/Order/Creation/FillOrderFromCart.php:17-52`

```php
$cart = $order->cart->calculate();   // dùng cache nếu cart đã calculated

$order->fill([
    'user_id'               => $cart->user_id,
    'customer_id'           => $cart->customer_id,
    'channel_id'            => $cart->channel_id,
    'status'                => config('lunar.orders.draft_status'),
    'reference'             => null,
    'customer_reference'    => null,
    'sub_total'             => $cart->subTotal->value,
    'total'                 => $cart->total->value,
    'discount_total'        => $cart->discountTotal?->value,
    'discount_breakdown'    => [],
    'shipping_total'        => $cart->shippingTotal?->value ?: 0,
    'shipping_breakdown'    => $cart->shippingBreakdown,
    'tax_breakdown'         => $cart->taxBreakdown,
    'tax_total'             => $cart->taxTotal->value,
    'currency_code'         => $cart->currency->code,
    'exchange_rate'         => $cart->currency->exchange_rate,
    'compare_currency_code' => App::make(CurrencyContract::class)::getDefault()?->code,
    'meta'                  => $cart->meta,
])->save();

$order->update([
    'reference' => app(GenerateOrderReference::class)->execute($order),
]);
```

**Mutation chính xác**

| Field | Giá trị | Ghi chú |
|---|---|---|
| `user_id` | `cart.user_id` | có thể null |
| `customer_id` | `cart.customer_id` | có thể null |
| `channel_id` | `cart.channel_id` | NOT NULL ở DB |
| `status` | `config('lunar.orders.draft_status')` = `'awaiting-payment'` | **luôn reset** mỗi lần chạy pipeline |
| `reference` | `null` rồi sinh lại ngay sau `save()` | ⚠ **reset mỗi lần chạy** ⇒ chạy lại pipeline sinh reference mới (nhưng vẫn từ cùng `id` nên ra cùng chuỗi) |
| `customer_reference` | `null` | ⚠ **xoá** customer_reference do admin nhập nếu chạy lại pipeline |
| `sub_total` | `cart.subTotal.value` | trước giảm giá |
| `total` | `cart.total.value` | |
| `discount_total` | `cart.discountTotal?->value` | có thể `null` (nếu cart chưa calculate) |
| `discount_breakdown` | `[]` (empty array) | sẽ được `MapDiscountBreakdown` ghi lại |
| `shipping_total` | `cart.shippingTotal?->value ?: 0` | `0` nếu null/0 |
| `shipping_breakdown` | `cart.shippingBreakdown` (VO) | cast serialize |
| `tax_breakdown` | `cart.taxBreakdown` (VO) | |
| `tax_total` | `cart.taxTotal.value` | |
| `currency_code` | `cart.currency.code` | |
| `exchange_rate` | `cart.currency.exchange_rate` | decimal string |
| `compare_currency_code` | `Currency::getDefault()?->code` | **currency mặc định của store**, không phải currency của cart |
| `meta` | `cart.meta` | ArrayObject |

**KHÔNG set**: `new_customer` (DB default `0`), `placed_at` (⇒ draft), `notes`, `fingerprint` (đã set ở `CreateOrder`), `cart_id` (đã set ở `CreateOrder`).

**Điều kiện tiên quyết**: `$order->cart` phải tồn tại (đã set `cart_id` trước). Nếu gọi pipeline trực tiếp mà không set `cart_id` → `$order->cart` null → fatal `Call to a member function calculate() on null`.

### 5.3 `CreateOrderLines`

`src/Pipelines/Order/Creation/CreateOrderLines.php:18-64`

```php
if (! $order->id) { $order->save(); }   // phòng trường hợp pipeline chạy độc lập
$cart = $order->cart;
$cart->recalculate();                    // FORCE recalculate

foreach ($cart->lines as $cartLine) {
    $orderLine = $order->lines->first(function ($line) use ($cartLine) {
        $diff = Arr::diff($line->meta, $cartLine->meta);
        return empty($diff->new) && empty($diff->edited) && empty($diff->removed)
            && $line->purchasable_type == $cartLine->purchasable_type
            && $line->purchasable_id   == $cartLine->purchasable_id;
    }) ?: App::make(OrderLineContract::class);

    $orderLine->fill([...])->save();
}

return $next($order->refresh());
```

**Line matching rule** (dùng lại ở `MapDiscountBreakdown`):
- `Arr::diff($orderLine->meta, $cartLine->meta)` phải rỗng ở cả 3 nhánh `new` / `edited` / `removed`
  - `Arr::diff` = `json_decode((new TreeWalker([]))->getDiff($source, $incoming))` — deep diff 2 chiều.
  - `new` = key có trong `incoming` mà không có trong `source`; `removed` = ngược lại; `edited` = khác giá trị.
  - **So sánh lỏng (`==`) về giá trị** ⇒ `"1"` vs `1` được coi là bằng nhau.
- `purchasable_type` và `purchasable_id` phải **bằng nhau (`==`, loose)**.
- **Không** so sánh `quantity`, `unit_price`, `identifier`. ⇒ Nếu shopper đổi quantity của cùng một line, order line **được update in-place** (giữ id), không tạo line mới.
- Nếu không match → tạo `OrderLine` mới (chưa save).

**Field mapping (chính xác)**

| OrderLine field | Nguồn |
|---|---|
| `order_id` | `$order->id` |
| `purchasable_type` | `$cartLine->purchasable_type` |
| `purchasable_id` | `$cartLine->purchasable_id` |
| `type` | `$cartLine->purchasable->getType()` → `'physical'` hoặc `'digital'` |
| `description` | `$cartLine->purchasable->getDescription()` |
| `option` | `$cartLine->purchasable->getOption()` |
| `identifier` | `$cartLine->purchasable->getIdentifier()` |
| `unit_price` | `$cartLine->unitPrice->value` |
| `unit_quantity` | `$cartLine->purchasable->getUnitQuantity()` |
| `quantity` | `$cartLine->quantity` |
| `sub_total` | `$cartLine->subTotal->value` (trước giảm giá) |
| `discount_total` | `$cartLine->discountTotal?->value` |
| `tax_breakdown` | `$cartLine->taxBreakdown` (VO) |
| `tax_total` | `$cartLine->taxAmount->value` |
| `total` | `$cartLine->total->value` |
| `notes` | `null` — ⚠ **reset notes** nếu pipeline chạy lại |
| `meta` | `$cartLine->meta` |

**Không tạo** shipping line ở bước này (do `CreateShippingLine`).

### 5.4 `CreateOrderAddresses`

`src/Pipelines/Order/Creation/CreateOrderAddresses.php:17-39`

```php
$orderAddresses = $order->addresses;

foreach ($order->cart->addresses as $address) {
    $addressModel = $orderAddresses->first(fn ($oa) => $oa->type == $address->type)
        ?: App::make(OrderAddressContract::class);

    $addressModel->fill(
        collect($address->toArray())
            ->except(['cart_id', 'id'])
            ->merge(['order_id' => $order->id])
            ->toArray()
    )->save();
}

return $next($order->refresh());
```

- Match theo **`type`** (không theo id) ⇒ cart có 1 shipping + 1 billing → order có 1 shipping + 1 billing.
- `$address->toArray()` trên `CartAddress` trả **tất cả** attribute thô (kể cả `country_id`, `meta`, `shipping_option`, `type`, timestamps) — nhưng `OrderAddress::$fillable` lọc lại, nên chỉ 19 field trong `$fillable` (gồm `order_id`, `country_id`, `title`, `first_name`, `last_name`, `company_name`, `tax_identifier`, `line_one`, `line_two`, `line_three`, `city`, `state`, `postcode`, `delivery_instructions`, `contact_email`, `contact_phone`, `type`, `shipping_option`, `meta`) được ghi. **`created_at`/`updated_at` của cart address KHÔNG được copy** (không nằm trong `$fillable`).
- Nếu cart có 2 address cùng `type` (dữ liệu bẩn) → address sau ghi đè address đầu (vì `$orderAddresses->first()` trả cùng một model).
- Nếu cart **không có** address nào → order không có address (không throw). Validation đã chặn ở tầng `Cart::createOrder()` (xem §17).
- Nếu cart có address `type` lạ → order address type lạ được tạo, không truy cập được qua `shippingAddress`/`billingAddress`.

### 5.5 `CreateShippingLine`

`src/Pipelines/Order/Creation/CreateShippingLine.php:17-55`

```php
$cart = $order->cart->recalculate();

if (($shippingAddress = $cart->shippingAddress) && ($shippingOption = $cart->getShippingOption())) {
    $shippingLine = $order->lines->first(fn ($ol) =>
        $ol->type == 'shipping' && $ol->identifier == $shippingOption->getIdentifier()
    ) ?: App::make(OrderLineContract::class);

    $shippingLine->fill([
        'order_id'         => $order->id,
        'purchasable_type' => null,
        'purchasable_id'   => null,
        'type'             => 'shipping',
        'description'      => $shippingOption->getName(),
        'option'           => $shippingOption->getOption(),
        'identifier'       => $shippingOption->getIdentifier(),
        'unit_price'       => $shippingOption->price->value,
        'unit_quantity'    => $shippingOption->getUnitQuantity(),
        'quantity'         => 1,
        'sub_total'        => $shippingAddress->shippingSubTotal->value,
        'discount_total'   => $shippingAddress->shippingSubTotal->discountTotal?->value ?: 0,
        'tax_breakdown'    => $shippingAddress->taxBreakdown,
        'tax_total'        => $shippingAddress->shippingTaxTotal->value,
        'total'            => $shippingAddress->shippingTotal->value,
        'notes'            => null,
        'meta'             => $shippingOption->meta,
    ])->save();
}

return $next($order->refresh());
```

**Điều kiện**: phải có **cả** `cart.shippingAddress` **và** `cart.getShippingOption()` (đọc `cart.shippingAddress.shipping_option` rồi resolve qua `ShippingManifest`). Thiếu 1 trong 2 ⇒ **không có shipping line**.

**Đặc điểm**
- `quantity` **luôn = 1** (không phụ thuộc số item).
- `purchasable_type` / `purchasable_id` = `NULL` — shipping option là DTO `Lunar\DataTypes\ShippingOption`, không phải Eloquent model. Migration `2026_08_26_100000` đã chuyển morph sang nullable và null-hoá dữ liệu cũ (`purchasable_type = ShippingOption::class`).
- `sub_total` = `shippingAddress.shippingSubTotal` — được set trong `Pipelines\Cart\ApplyShipping` **chỉ khi** `! $cart->shippingBreakdown` (tức lần calculate đầu). ⚠ Trên cart instance đã calculate trước đó, `shippingSubTotal` **không** được refresh khi đổi shipping option ⇒ `sub_total` của shipping line có thể **stale**. Xem §21.
- `discount_total` = `shippingAddress.shippingSubTotal->discountTotal?->value ?: 0`. `Price` không có property `discountTotal` ⇒ `Price::__get()` trả `null` ⇒ **luôn `0`**.
- `tax_breakdown` / `tax_total` / `total` lấy từ `CartAddress` (được `CalculateTax` set khi `! $cart->shippingOptionOverride`). Nếu có `shippingOptionOverride` ⇒ các property này có thể **null** ⇒ `->value` fatal. Xem §21.
- Shipping line **không** bị `CleanUpOrderLines` xoá (vì `productLines` loại `type='shipping'`).

### 5.6 `CleanUpOrderLines`

`src/Pipelines/Order/Creation/CleanUpOrderLines.php:14-48`

```php
$cart = $order->cart;   // KHÔNG recalculate

$cartSignatures = $cart->lines->map(fn ($line) =>
    $this->signature($line->purchasable_id, $line->purchasable_type, (array) $line->meta, $line->quantity)
)->toArray();

$order->productLines->each(function ($orderLine) use ($cartSignatures) {
    $sig = $this->signature(
        $orderLine->purchasable_id,
        $orderLine->purchasable_type,
        (array) $orderLine->meta,
        $orderLine->quantity,
    );
    if (! in_array($sig, $cartSignatures, true)) {
        $orderLine->delete();
    }
});

return $next($order);

private function signature(string $purchasableId, string $purchasableType, array $meta, int $qty): string
{
    return md5(json_encode([
        'id'   => $purchasableId,
        'type' => $purchasableType,
        'meta' => collect($meta)->sortKeys()->toArray(),
        'qty'  => $qty,
    ]));
}
```

**Signature (chính xác)**
```
md5( json_encode([
    'id'   => (string) purchasable_id,
    'type' => (string) purchasable_type,
    'meta' => meta với key đã sort (chỉ top-level, KHÔNG đệ quy),
    'qty'  => (int) quantity,
]) )
```
- `json_encode` mặc định: key order giữ nguyên sau `sortKeys()`, unicode escape, `/` escape.
- `sortKeys()` chỉ sort **cấp 1**; nested array giữ nguyên thứ tự ⇒ meta lồng nhau khác thứ tự key sẽ tạo signature khác.
- `in_array(..., true)` — so sánh **strict string**.
- So sánh **bao gồm `quantity`** (khác với `CreateOrderLines` matching).

**Hệ quả**: khi shopper **giảm** quantity của một line, `CreateOrderLines` update line đó in-place với quantity mới ⇒ signature khớp ⇒ không xoá. Khi shopper **xoá** line khỏi cart ⇒ `CreateOrderLines` không tạo/không update line đó ⇒ signature cũ không còn trong cart ⇒ **xoá mềm cứng** (`delete()`, không soft delete — bảng không có `deleted_at`).

**Bug tiềm ẩn**: `signature(string $purchasableId, string $purchasableType, ...)` — type-hint `string` không nullable. `productLines` loại trừ `type='shipping'` nên thường an toàn, nhưng nếu có order line `type != 'shipping'` với `purchasable_id = NULL` (dữ liệu bẩn/ad-hoc charge) ⇒ **TypeError**. Khi rebuild nên cho phép null.

### 5.7 `MapDiscountBreakdown`

`src/Pipelines/Order/Creation/MapDiscountBreakdown.php:15-57`

```php
$cart = $order->cart;
$cartLinesMappedToOrderLines = [];

foreach ($order->lines as $orderLine) {
    $cartLine = $cart->lines->first(function ($cartLine) use ($orderLine) {
        $diff = Arr::diff($cartLine->meta, $orderLine->meta);
        return empty($diff->new) && empty($diff->edited) && empty($diff->removed)
            && $cartLine->purchasable_type == $orderLine->purchasable_type
            && $cartLine->purchasable_id   == $orderLine->purchasable_id;
    });

    if ($cartLine) {
        $cartLinesMappedToOrderLines[$cartLine->id] = $orderLine;
    }
}

$discountBreakdown = ($cart->discountBreakdown ?? collect())->map(function ($discount) use ($cartLinesMappedToOrderLines) {
    return (object) [
        'discount_id' => $discount->discount->id,
        'lines' => $discount->lines->map(function ($discountLine) use ($cartLinesMappedToOrderLines) {
            return (object) [
                'quantity' => $discountLine->quantity,
                'line'     => $cartLinesMappedToOrderLines[$discountLine->line->id],
            ];
        }),
        'total' => $discount->price,
    ];
})->values()->all();

$order->update(['discount_breakdown' => $discountBreakdown]);

return $next($order);
```

**Nguồn dữ liệu**: `$cart->discountBreakdown` là `Collection<Lunar\Base\ValueObjects\Cart\DiscountBreakdown>` với `{Price $price, Collection $lines, Discount $discount}`. Mỗi `$discountLine` có `{quantity, line: CartLine}`.

**Chuyển đổi**: cart line id → order line object. Sau đó cast `Casts\DiscountBreakdown::set()` serialize thành JSON:
```json
[
  {
    "discount_id": 12,
    "lines": [ { "id": 501, "qty": 2 }, { "id": 502, "qty": 1 } ],
    "total": 500
  }
]
```
- `"id"` = **order_line id** (không phải cart_line id).
- `"total"` = minor units int.
- `"qty"` = quantity mà discount áp lên line đó.

**Rủi ro**: `$cartLinesMappedToOrderLines[$discountLine->line->id]` — nếu discount áp lên một cart line **không có** order line tương ứng (vd: shipping discount, hoặc line bị `CleanUpOrderLines` xoá trước đó) ⇒ **undefined array key** → PHP warning + `null` → cast `set()` gọi `$orderLine->line->id` trên null ⇒ **fatal**. Xem §21.

### 5.8 Thứ tự & mutation tổng hợp

| # | Pipeline | Ghi vào `orders` | Ghi vào `order_lines` | Ghi vào `order_addresses` | Recalculate cart? |
|---:|---|---|---|---|---|
| 1 | `FillOrderFromCart` | toàn bộ field tài chính + status + reference + meta | — | — | `calculate()` (cached) |
| 2 | `CreateOrderLines` | — | upsert theo (purchasable, meta) | — | `recalculate()` (force) |
| 3 | `CreateOrderAddresses` | — | — | upsert theo `type` | — |
| 4 | `CreateShippingLine` | — | upsert shipping line theo identifier | — | `recalculate()` (force) |
| 5 | `CleanUpOrderLines` | — | delete line không còn trong cart | — | **không** |
| 6 | `MapDiscountBreakdown` | `discount_breakdown` | — | — | **không** |

**Tổng mutation trên `orders`**: `FillOrderFromCart` ghi 18 field + save, sau đó `update(['reference'])`; `MapDiscountBreakdown` ghi `discount_breakdown`. Tổng cộng **2 UPDATE** (sau 1 INSERT) cho một order mới, **3 UPDATE** nếu tính cả `CreateOrder`'s `fill` (chưa save).

---

## 6. Order reference

### 6.1 `Base\OrderReferenceGenerator`

`src/Base/OrderReferenceGenerator.php` — implements `OrderReferenceGeneratorInterface`.

```php
public function generate(OrderContract $order): string
{
    $config = config('lunar.orders.reference_format', []);

    $reference = str_pad(
        $order->id,
        $config['length'] ?? 8,
        $config['padding_character'] ?? 0,
        $config['padding_direction'] ?? STR_PAD_LEFT
    );

    $prefix = $config['prefix'] ?? '';

    return "{$prefix}{$reference}";
}
```

**Config `lunar.orders.reference_format`**

| Key | Default | Ý nghĩa |
|---|---|---|
| `prefix` | `null` | Chuỗi ghép trước, không phân cách |
| `padding_direction` | `STR_PAD_LEFT` | `STR_PAD_LEFT` / `STR_PAD_RIGHT` / `STR_PAD_BOTH` |
| `padding_character` | `'0'` | Ký tự đệm (có thể là `'A'` → `AAAA1965`) |
| `length` | `8` | Độ dài **phần số** (không tính prefix) |

**Ví dụ** (id = 1965):
- `LEFT` + `'0'` + 8 → `00001965`
- `RIGHT` + `'0'` + 8 → `19650000`
- `BOTH` + `'0'` + 8 → `00196500`
- `prefix = 'WEB-'` → `WEB-00001965`

**Quy tắc**
- Nếu độ dài `id` ≥ `length` ⇒ **không padding** (str_pad trả nguyên chuỗi).
- `str_pad` nhận `int` cho `$input` ⇒ PHP tự cast sang string.
- `padding_character` mặc định trong code là `0` (int) — `str_pad` cast sang `'0'`.
- **Không** có retry/collision handling.
- **Không** có transaction/lock — nhưng vì reference suy ra từ `id` (unique PK) nên **unique by construction** (với cùng config). Đổi `prefix`/`length` giữa chừng có thể tạo trùng với order cũ ⇒ **UNIQUE constraint violation** ở DB.
- `reference` có UNIQUE index ở DB ⇒ đây là **lớp bảo vệ cuối cùng**.

### 6.2 `Actions\Orders\GenerateOrderReference`

`src/Actions/Orders/GenerateOrderReference.php`

```php
public function execute(OrderContract $order)
{
    $generator = config('lunar.orders.reference_generator');

    if (! $generator) {
        return null;
    }

    return app($generator)->generate($order);
}
```

- Config `lunar.orders.reference_generator` = `OrderReferenceGenerator::class` (default).
- Nếu set `null` ⇒ **trả `null`** ⇒ `orders.reference` = `NULL` (cột nullable) ⇒ **order không có reference**. Đây là hành vi được test khẳng định.
- Override bằng bất kỳ class nào có `generate(OrderContract): string`.
- **Không** có validation uniqueness, không check null.

---

## 7. Order statuses

### 7.1 Config

`config/orders.php`

```php
'draft_status' => 'awaiting-payment',

'statuses' => [
    'awaiting-payment' => [
        'label' => 'Awaiting Payment',
        'color' => '#848a8c',
        'mailers' => [],
        'notifications' => [],
        'favourite' => true,
    ],
    'payment-offline' => [
        'label' => 'Payment Offline',
        'color' => '#0A81D7',
        'mailers' => [],
        'notifications' => [],
        'favourite' => true,
    ],
    'payment-received' => [
        'label' => 'Payment Received',
        'color' => '#6a67ce',
        'mailers' => [],
        'notifications' => [],
        'favourite' => true,
    ],
    'dispatched' => [
        'label' => 'Dispatched',
        // ⚠ KHÔNG có 'color'
        'mailers' => [],
        'notifications' => [],
        'favourite' => true,
    ],
],
```

### 7.2 Cấu trúc mỗi status

| Key | Kiểu | Ý nghĩa | Ai dùng |
|---|---|---|---|
| `label` | string | Nhãn hiển thị | `Order::getStatusLabelAttribute()`, admin `OrderStatus::label()`, admin Select options |
| `color` | string hex | Màu badge | Admin `OrderStatus::color()` → `Color::generateV3Palette()`. Thiếu ⇒ fallback `'#7C7C7C'` |
| `mailers` | array<class-string> | Danh sách Mailable class sẽ gửi khi đổi sang status này | Admin `UpdatesOrderStatus::updateStatus()` |
| `notifications` | array | **Khai báo nhưng KHÔNG được dùng ở bất kỳ đâu** trong `core` hay `admin` | Reserved / tương lai |
| `favourite` | bool | Hiện tab nhanh ở admin `ListOrders` | `ListOrders` filter `$config['favourite'] ?? false` |

### 7.3 Status mặc định & ý nghĩa nghiệp vụ

| Status | Ý nghĩa | Ai set |
|---|---|---|
| `awaiting-payment` | Order vừa tạo từ cart, chưa thanh toán. **Đây là `draft_status`** | `FillOrderFromCart` |
| `payment-offline` | Đã "authorize" bằng phương thức offline (COD / bank transfer). **Đây là `authorized` của driver `cash-in-hand`** | `OfflinePayment::authorize()` |
| `payment-received` | Đã nhận tiền (dùng cho chuyển khoản, hoặc admin set tay) | Admin / app |
| `dispatched` | Đã gửi hàng | Admin / app |

> **Không có** status `cancelled`, `refunded`, `completed`, `pending` trong config mặc định. App được khuyến khích thêm. Vì `status` là string tự do, mọi giá trị đều hoạt động; chỉ label/color/mailers cần config.

### 7.4 Cách status thay đổi

| Cách | Code | Ghi chú |
|---|---|---|
| Tạo order | `FillOrderFromCart` → `config('lunar.orders.draft_status')` | Luôn reset về draft_status mỗi lần pipeline chạy |
| Authorize offline | `OfflinePayment::authorize()` → `$this->data['authorized'] ?? $this->config['authorized']` | `data['authorized']` override config |
| Authorize online | Driver tự set (Stripe `UpdateOrderFromIntent`) | |
| Admin | `UpdatesOrderStatus::updateStatus()` → `$record->update(['status' => $data['status']])` | Sau đó gửi mailers |
| Bất kỳ | `$order->update(['status' => '...'])` | Không validate |

**Không có state machine** — không có whitelist transition, không có guard. Bất kỳ status → bất kỳ status.

### 7.5 Mailers hook (admin)

`packages/admin/src/Support/Actions/Traits/UpdatesOrderStatus.php`

```
updateStatus(Order $record, array $data):
  1. $record->update(['status' => $data['status']]);
  2. if (isset($data['send_notifications']) && ! $data['send_notifications']) → chỉ notify admin, return
  3. $emails = collect([...$data['email_addresses'] ?? [], $data['additional_email'] ?? null])
                ->filter()->unique();
  4. foreach ($data['mailers'] ?? [] as $mailerClass):
        $mailable = new $mailerClass($record, $data['additional_content']);
        $mailable->with('order', $record)->with('content', $data['additional_content']);
        foreach ($emails as $email):
            Mail::to($email)->queue($mailable);
            $storedPath = 'orders/activity/' . Str::random() . '.html';
            Storage::put($storedPath, $mailable->render());
            activity()->causedBy(auth()->user())->performedOn($record)
                ->event('email-notification')
                ->withProperties([
                    'template' => $storedPath,
                    'email'    => $email,
                    'mailer'   => $mailerClass,
                ])->log('email-notification');
```

- Email mặc định lấy từ `billingAddress.contact_email` + `shippingAddress.contact_email` (unique).
- `$data['mailers']` là **subset do admin chọn** từ `config('lunar.orders.statuses.{status}.mailers')` — không tự động gửi tất cả.
- Mailable contract: constructor `(Order $order, ?string $additionalContent)`, có `with('order')`, `with('content')`.
- Render HTML được lưu vào storage để audit.

### 7.6 `notifications` hook

**Không có implementation.** Config key tồn tại nhưng grep toàn repo không tìm thấy usage. Khi rebuild: có thể bỏ hoặc implement như "Laravel Notification classes" tương tự `mailers`.

---

## 8. Order lifecycle

### 8.1 Draft vs Placed

| Trạng thái | Điều kiện | Ý nghĩa |
|---|---|---|
| **Draft** | `placed_at IS NULL` | Order nháp, gắn với 1 cart đang checkout. Có thể bị ghi đè bởi lần `createOrder()` tiếp theo |
| **Placed** | `placed_at IS NOT NULL` | Order đã chốt. `hasCompletedOrders()` trả true ⇒ chặn tạo order mới cho cùng cart (trừ khi `allowMultipleOrders`) |

- `Cart::draftOrder()` = `hasOne(Order)->whereNull('placed_at')`
- `Cart::completedOrder()` = `hasOne(Order)->whereNotNull('placed_at')`
- `Cart::completedOrders()` = `hasMany(Order)->whereNotNull('placed_at')`
- `Cart::hasCompletedOrders()` = `completedOrders()->count() > 0`
- `Cart::currentDraftOrder()` = `calculate()->draftOrder($id)->where('fingerprint', $this->fingerprint())->when($this->total, fn => where('total', $price->value))->first()` — **có** kiểm tra fingerprint + total (khác `CreateOrder`)

### 8.2 Ai set `placed_at`

| Nguồn | Code |
|---|---|
| `OfflinePayment::authorize()` | `'placed_at' => now()` — **luôn**, kể cả order đã placed |
| Stripe | `UpdateOrderFromIntent` (set khi intent `succeeded`) |
| PayPal / Opayo | Trong `authorize()` của driver |
| Admin / app | `$order->update(['placed_at' => now()])` |

**Không có** pipeline nào trong `core` set `placed_at` khi tạo order ⇒ order luôn bắt đầu là draft.

### 8.3 Payment lifecycle (authorize → capture → refund)

```
[Cart] --createOrder()--> [Order: draft, status=awaiting-payment, placed_at=NULL]
   |
   |-- OfflinePayment::authorize() --> status=payment-offline, placed_at=now(), NO transaction
   |
   |-- Stripe/PayPal/Opayo::authorize() --> transaction(type=intent), order.placed_at=now(), status do driver
   |
   +--> capture:
          Transaction::capture($amount) --> driver->capture($tx, $amount) --> PaymentCapture
          (Stripe tạo transaction type=capture qua StoreCharges; Offline trả success, không tạo gì)
   |
   +--> refund:
          Transaction::refund($amount, $notes) --> driver->refund($tx, $amount, $notes) --> PaymentRefund
          (Stripe tạo transaction type=refund; Offline trả success, không tạo gì)
```

### 8.4 `new_customer` flag

**Job**: `Lunar\Jobs\Orders\MarkAsNewCustomer` (`src/Jobs/Orders/MarkAsNewCustomer.php`)

```php
class MarkAsNewCustomer implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    protected $tries = 1;              // KHÔNG retry
    protected $orderId;

    public function __construct($orderId) { $this->orderId = $orderId; }

    public function handle()
    {
        DB::transaction(function () {
            $order = Order::find($this->orderId);
            if (! $order) return;

            $billingAddress = $order->billingAddress;
            if (! $billingAddress) return;          // không có billing → giữ new_customer = false

            $ordersTable = (new Order)->getTable();

            $previousOrder = OrderAddress::where('order_id', '!=', $order->id)
                ->whereType('billing')
                ->whereContactEmail($billingAddress->contact_email)
                ->whereNotNull('contact_email')
                ->join($ordersTable, "{$ordersTable}.id", '=', 'order_id')
                ->where('placed_at', '<', $order->placed_at ?: $order->created_at)
                ->first();

            $order->new_customer = ! $previousOrder;
            $order->saveQuietly();                  // KHÔNG fire events, KHÔNG activity log
        });
    }
}
```

**Logic chính xác**
1. Tìm order theo id; không có → return (job idempotent, không throw).
2. Không có `billingAddress` → return, `new_customer` giữ nguyên (DB default `false`).
3. Tìm **bất kỳ** order address `type='billing'` khác order hiện tại, cùng `contact_email`, join sang `orders`, có `placed_at < (order.placed_at ?: order.created_at)`.
   - `whereContactEmail(null)` khi email null ⇒ SQL `contact_email = NULL` ⇒ không match (đúng ý).
   - `whereNotNull('contact_email')` là redundant nhưng vô hại.
4. `new_customer = ! $previousOrder` ⇒ **true nếu đây là order đầu tiên của email này**.
5. `saveQuietly()` — không cập nhật `updated_at`? Thực tế `saveQuietly` **vẫn** cập nhật timestamps, chỉ skip model events. ⇒ `updated_at` bị bump, không có activity log.

**Hệ quả / edge cases**
- Vì `CreateOrder` dispatch job **ngay sau khi tạo order** (order còn draft, `placed_at = NULL`), job dùng `created_at`. Hai order cùng email tạo trong **cùng một giây** (precision `timestamp` = giây) ⇒ `placed_at < created_at` false ⇒ **cả hai** đều `new_customer = true`. Xem §21.
- Job chạy **trước** khi `OfflinePayment::authorize()` set `placed_at` (nếu queue worker xử lý nhanh) ⇒ luôn dùng `created_at`. Nếu queue chậm (sau authorize) ⇒ dùng `placed_at`. **Hành vi phụ thuộc timing** — đây là điểm không xác định (non-deterministic).
- Nếu email thay đổi giữa các order (khách dùng email khác) ⇒ luôn `new_customer = true`.
- Nếu billing address bị xoá trước khi job chạy ⇒ return, `new_customer` giữ `false`.
- `$tries = 1` ⇒ lỗi DB là mất luôn, không retry.

### 8.5 Cancellation / Refund

- **Không có** khái niệm "cancel order" trong `core`. Không có `cancelled_at`, không có status `cancelled` mặc định.
- **Không có** restock/inventory adjustment khi cancel/refund (inventory thuộc domain khác).
- Refund chỉ là gọi `Transaction::refund($amount, $notes)` → driver. Kết quả là **một transaction mới** `type='refund'`, **không** sửa order totals, **không** đổi status.
- Partial refund: hoàn toàn do app quyết định; `core` không chặn `sum(refunds) > sum(captures)`. Admin UI có tính `availableToRefund = sum(captures.success) - sum(refunds.success)` và chỉ hiện action khi `> 0`, nhưng **không validate ở backend**.
- Trạng thái thanh toán (admin, computed — không lưu DB):

```php
// ManageOrder::getPaymentStatusProperty()
$total = $this->intentTotal ?: $this->captureTotal;

if (($this->refundTotal && $this->refundTotal < $total) ||
    ($this->captureTotal && $this->captureTotal < $this->intentTotal)) {
    return 'partial-refund';
}
if ($this->refundTotal >= $total) return 'refunded';
if ($this->captureTotal >= $this->intentTotal) return 'captured';
return 'uncaptured';
```

---

## 9. `PaymentManager`

`src/Managers/PaymentManager.php` — extends `Illuminate\Support\Manager`.

```php
class PaymentManager extends Manager
{
    public function createOfflineDriver()
    {
        return $this->buildProvider(OfflinePayment::class);
    }

    protected function createDriver($driver)
    {
        $originalDriver = $driver;

        $type = config("lunar.payments.types.{$driver}");
        $driver = $type['driver'] ?? $originalDriver;

        $driverInstance = null;

        if (isset($this->customCreators[$driver])) {
            $driverInstance = $this->callCustomCreator($driver);
        } else {
            $method = 'create' . Str::studly($driver) . 'Driver';
            if (method_exists($this, $method)) {
                $driverInstance = $this->$method();
            }
        }

        if ($driverInstance) {
            return $driverInstance->setConfig($type ?? []);
        }

        return parent::createDriver($originalDriver);
    }

    public function buildProvider($provider)
    {
        return $this->container->make($provider);
    }

    public function getDefaultDriver()
    {
        return config('lunar.payments.default');
    }
}
```

### 9.1 Config

`config/payments.php`
```php
'default' => env('PAYMENTS_TYPE', 'cash-in-hand'),

'types' => [
    'cash-in-hand' => [
        'driver' => 'offline',
        'authorized' => 'payment-offline',
    ],
],
```

### 9.2 Thuật toán resolve driver (chính xác, theo thứ tự)

```
driver($key):
  1. $originalDriver = $key
  2. $type = config("lunar.payments.types.{$key}")      // null nếu không có
  3. $driver = $type['driver'] ?? $originalDriver       // 'cash-in-hand' → 'offline'
  4. nếu customCreators[$driver] tồn tại:
        $instance = callCustomCreator($driver)          // Payments::extend($driver, Closure)
     ngược lại:
        $method = 'create' . Str::studly($driver) . 'Driver'
        nếu method_exists($this, $method):
            $instance = $this->$method()                // 'offline' → createOfflineDriver()
  5. nếu $instance:
        return $instance->setConfig($type ?? [])        // ⚠ $type là config của ORIGINAL key
  6. return parent::createDriver($originalDriver)       // throw InvalidArgumentException
```

**Điểm quan trọng khi rebuild**
- Bước 3 cho phép **alias**: key config → driver thật.
- Bước 5 truyền `$type` (config của **key gốc**, không phải của driver) vào `setConfig()`. Với `cash-in-hand` → `['driver'=>'offline','authorized'=>'payment-offline']`.
- Nếu `$type` là `null` (key không có trong config) nhưng driver resolve được qua `customCreators` (vd `Payments::extend('stripe', ...)`) ⇒ `setConfig([])` — **config rỗng**, driver dùng config riêng của nó (`config('lunar.stripe.*')`).
- Nếu không resolve được ⇒ `parent::createDriver()` throw `InvalidArgumentException("Driver [{$driver}] not supported.")`.
- `Manager::driver()` cache instance theo key (`$this->drivers[$driver]`). ⇒ **cùng một key trong 1 request trả cùng instance**. Đây là lý do `AbstractPayment::cart()` / `order()` reset state.
- `Manager::extend($driver, Closure)` là API đăng ký driver (dùng bởi `packages/stripe`, `paypal`, `opayo`).
- `getDefaultDriver()` = `config('lunar.payments.default')` = `env('PAYMENTS_TYPE', 'cash-in-hand')`.
- Singleton `PaymentManagerInterface` → `PaymentManager` (đăng ký trong `LunarServiceProvider::register()`).
- Facade: `Lunar\Facades\Payments` (accessor `PaymentManagerInterface::class`).

### 9.3 Đăng ký driver bên thứ ba

```php
// packages/stripe/src/StripePaymentsServiceProvider.php:29
Payments::extend('stripe', fn ($app) => $app->make(StripePaymentType::class));

// packages/paypal/src/PaypalServiceProvider.php:18
Payments::extend('paypal', fn ($app) => $app->make(PaypalPaymentType::class));

// packages/opayo/src/OpayoServiceProvider.php:21
Payments::extend('opayo', fn ($app) => $app->make(OpayoPaymentType::class));
```

⇒ Transaction có `driver = 'stripe'` sẽ resolve đúng dù `lunar.payments.types.stripe` không tồn tại.

---

## 10. `PaymentTypeInterface` & `AbstractPayment`

### 10.1 Contract

`src/Base/PaymentTypeInterface.php`

```php
interface PaymentTypeInterface
{
    public function cart(Cart $cart): self;
    public function order(Order $order): self;
    public function withData(array $data): self;
    public function setConfig(array $config): self;
    public function allowPartialPayment(bool $condition = true): self;

    public function authorize(): ?PaymentAuthorize;
    public function refund(Transaction $transaction, int $amount, $notes = null): PaymentRefund;
    public function capture(Transaction $transaction, $amount = 0): PaymentCapture;
}
```

**KHÔNG có trong interface** (nhưng `Transaction` gọi): `getPaymentChecks(Transaction): PaymentChecks`.

### 10.2 `AbstractPayment`

`src/PaymentTypes/AbstractPayment.php`

```php
abstract class AbstractPayment implements PaymentTypeInterface
{
    protected bool $allowPartialPayment = false;
    protected ?CartContract $cart = null;
    protected ?OrderContract $order = null;
    protected array $config = [];
    protected array $data = [];

    public function cart(CartContract $cart): self
    {
        $this->cart = $cart;
        $this->order = null;      // ⚠ reset order
        return $this;
    }

    public function order(OrderContract $order): self
    {
        $this->order = $order;
        $this->cart = null;       // ⚠ reset cart
        return $this;
    }

    public function withData(array $data): self
    {
        $this->data = $data;      // ⚠ REPLACE, không merge
        return $this;
    }

    public function setConfig(array $config): self
    {
        $this->config = $config;  // ⚠ REPLACE
        return $this;
    }

    public function allowPartialPayment(bool $condition = true): self
    {
        $this->allowPartialPayment = $condition;
        return $this;
    }

    public function getPaymentChecks(TransactionContract $transaction): PaymentChecks
    {
        return new PaymentChecks;   // rỗng mặc định
    }
}
```

**Mutual exclusion**: `cart()` và `order()` loại trừ nhau. Driver phải kiểm tra `$this->order` trước, fallback `$this->cart`.

---

## 11. `OfflinePayment`

`src/PaymentTypes/OfflinePayment.php` — extends `AbstractPayment`. Đây là driver **mặc định** của Lunar (`cash-in-hand`).

### 11.1 `authorize()`

```php
public function authorize(): ?PaymentAuthorize
{
    if (! $this->order) {
        if (! $this->order = $this->cart->draftOrder()->first()) {
            $this->order = $this->cart->createOrder();
        }
    }

    $orderMeta = array_merge(
        (array) $this->order->meta,
        $this->data['meta'] ?? []
    );

    $status = $this->data['authorized'] ?? null;

    $this->order->update([
        'status'    => $status ?? ($this->config['authorized'] ?? null),
        'meta'      => $orderMeta,
        'placed_at' => now(),
    ]);

    $response = new PaymentAuthorize(
        success: true,
        orderId: $this->order->id,
        paymentType: 'offline',
    );

    PaymentAttemptEvent::dispatch($response);

    return $response;
}
```

**Flow chính xác**

| Bước | Hành vi |
|---|---|
| 1 | Nếu chưa có `$this->order`: tìm **draft order đầu tiên** của cart (`cart->draftOrder()->first()`). Nếu không có → `$this->cart->createOrder()` (chạy toàn bộ §5, có thể throw `DisallowMultipleCartOrdersException`) |
| 2 | Merge meta: `array_merge((array) $order->meta, $data['meta'] ?? [])` — **shallow merge**, key của `$data['meta']` thắng |
| 3 | `$status = $data['authorized'] ?? null` — cho phép override status qua `withData(['authorized' => '...'])` |
| 4 | `update(['status' => $status ?? $config['authorized'] ?? null, 'meta' => $orderMeta, 'placed_at' => now()])` |
| 5 | Tạo `PaymentAuthorize(success: true, orderId: order.id, paymentType: 'offline')` |
| 6 | `PaymentAttemptEvent::dispatch($response)` |
| 7 | return response |

**Đặc điểm**
- **KHÔNG tạo Transaction.** Không có `intent`, không có `capture`. Order không có bằng chứng thanh toán nào ngoài `status` + `placed_at`.
- **Luôn `success = true`.** Không có nhánh failure.
- **Luôn `placed_at = now()`** — kể cả khi order đã placed. Gọi lại nhiều lần ⇒ `placed_at` bị **đẩy lùi về hiện tại** (mất mốc thời gian gốc). Đây là bug/idempotency issue.
- `status` có thể là `null` nếu cả `data['authorized']` và `config['authorized']` đều không có ⇒ ghi `NULL` vào cột `NOT NULL` ⇒ **SQL error**. Với default config thì `config['authorized'] = 'payment-offline'` nên an toàn.
- `meta` merge: `(array) $order->meta` — `meta` cast `AsArrayObject`; `(array)` trên `ArrayObject` trả về mảng các property nội bộ? Thực tế `(array)` trên `ArrayObject` trả về **mảng các phần tử** của storage (PHP cast ArrayObject → array trả về storage array). Vậy merge đúng.
- Nếu `$this->cart` là `null` (driver được gọi qua `->order($order)`) ⇒ bỏ qua bước 1, dùng order trực tiếp.
- Nếu `$this->cart` null **và** `$this->order` null ⇒ fatal `Call to a member function draftOrder() on null`.

### 11.2 `capture()`

```php
public function capture(TransactionContract $transaction, $amount = 0): PaymentCapture
{
    return new PaymentCapture(true);
}
```

- **Không** tạo transaction, **không** đổi status order, **không** đổi `placed_at`.
- `$amount` bị **bỏ qua hoàn toàn** (không validate, không dùng).
- `PaymentCapture(true)` ⇒ `message = ''` (default).
- Hệ quả: order dùng offline payment sẽ **không bao giờ** có transaction `capture` ⇒ admin `requiresCapture` = `! $captures` = **true** nếu có intent, nhưng offline không có intent ⇒ action capture bị ẩn (`visible(fn => requiresCapture && intents->count())`).

### 11.3 `refund()`

```php
public function refund(TransactionContract $transaction, int $amount = 0, $notes = null): PaymentRefund
{
    return new PaymentRefund(true);
}
```

- **Không** tạo transaction refund, **không** đổi status.
- `$amount` và `$notes` bị bỏ qua.
- `PaymentRefund(true)` ⇒ `message = null`.
- Hệ quả: refund offline là **ghi nhận thủ công**; không có audit trail trong `transactions`.

### 11.4 `getPaymentChecks()`

Không override ⇒ trả `new PaymentChecks` (rỗng).

---

## 12. Payment DTOs

`src/Base/DataTransferObjects/`

### 12.1 `PaymentAuthorize`

```php
class PaymentAuthorize
{
    public function __construct(
        public bool $success = false,
        public ?string $message = null,
        public ?int $orderId = null,
        public ?string $paymentType = null
    ) {}
}
```

| Field | Kiểu | Default | Ý nghĩa |
|---|---|---|---|
| `success` | bool | `false` | Kết quả authorize |
| `message` | ?string | `null` | Lý do thất bại (hiển thị cho khách) |
| `orderId` | ?int | `null` | Order được authorize (có thể null nếu fail trước khi có order) |
| `paymentType` | ?string | `null` | Key driver (`'offline'`, `'stripe'`, `'paypal'`, `'opayo'`) |

**Không có** `transaction` field (khác với yêu cầu ban đầu của spec — DTO này **không** mang transaction).

### 12.2 `PaymentCapture`

```php
class PaymentCapture
{
    public function __construct(
        public bool $success = false,
        public string $message = ''      // ⚠ non-nullable, default ''
    ) {}
}
```

### 12.3 `PaymentRefund`

```php
class PaymentRefund
{
    public function __construct(
        public bool $success = false,
        public ?string $message = null   // nullable
    ) {}
}
```

### 12.4 `PaymentChecks` / `PaymentCheck`

```php
class PaymentChecks implements \ArrayAccess, \Iterator
{
    private int $position = 0;
    protected array $checks = [];

    public function addCheck(PaymentCheck $check): void { $this->checks[] = $check; }
    public function getChecks(): array { return $this->checks; }
    // + ArrayAccess & Iterator implementations
}

class PaymentCheck
{
    public function __construct(
        public bool $successful,
        public string $label,
        public string $message
    ) {}
}
```

- `PaymentChecks` là collection **có thứ tự**, hỗ trợ `foreach`, `$checks[0]`, `count()` (không implement `Countable` — dùng `count($checks->getChecks())`).
- Stripe tạo 3 check từ meta: `address_line1_check`, `address_postal_code_check`, `cvc_check` (label: `'Address Line 1'`, `'Postal Code'`, `'CVC Check'`; `successful = value == 'pass'`).

---

## 13. Discount consumption (retry semantics)

Đây là phần **tinh tế nhất** của order creation. Mục tiêu: **retry sau khi thẻ bị từ chối không được tiêu 2 lần cùng một coupon**.

### 13.1 Cơ chế "consumed"

`Cart::consumedDiscountIds()` (`src/Models/Cart.php:308-320`)

```php
public function consumedDiscountIds(): Collection
{
    if ($this->consumedDiscountIds !== null) {
        return $this->consumedDiscountIds;      // memoised per instance
    }

    // Đọc RAW column — cast sẽ hydrate 1 OrderLine cho mỗi breakdown line (quá đắt)
    $breakdown = $this->draftOrder()->first()?->getRawOriginal('discount_breakdown');

    return $this->consumedDiscountIds = collect(json_decode($breakdown ?: '[]', true) ?: [])
        ->pluck('discount_id')
        ->filter()
        ->unique()
        ->values();
}

public function forgetConsumedDiscountIds(): void
{
    $this->consumedDiscountIds = null;
}
```

- Nguồn sự thật: **`orders.discount_breakdown` của draft order hiện tại** (raw JSON).
- Memoised trên instance `Cart` (property `protected ?Collection $consumedDiscountIds = null`).
- `filter()` loại `null`/`0`/`''`/`false`.
- `unique()` + `values()`.

### 13.2 Ghi nhận "đã dùng"

`CreateOrder` bước 6:

```php
$cart->discounts?->each(function ($discount) use ($cart, $alreadyConsumed) {
    if ($alreadyConsumed->contains($discount->discount->id)) {
        return;                                        // đã tiêu rồi → bỏ qua
    }
    $discount->markAsUsed($cart)->discount->save();
});
```

`$cart->discounts` là `Collection<Lunar\Base\ValueObjects\Cart\DiscountBreakdown>` (mỗi item có `->discount` là `Discount` model).

`AbstractDiscountType::markAsUsed()` (`src/DiscountTypes/AbstractDiscountType.php:37-47`):

```php
public function markAsUsed(CartContract $cart): self
{
    $this->discount->uses = $this->discount->uses + 1;

    if ($user = $cart->user) {
        $this->discount->users()->attach($user);   // pivot discount_user, KHÔNG unique-check
    }

    return $this;
}
```

- `uses` tăng **1 mỗi lần gọi** (không atomic, không lock ⇒ race condition nếu 2 request đồng thời).
- `users()->attach($user)` — **không** kiểm tra đã tồn tại ⇒ **có thể tạo duplicate row** trong pivot nếu cùng user dùng cùng discount nhiều lần (khác order). Đây là hành vi có chủ ý (đếm số lần dùng per user).
- Nếu cart không có `user` (guest) ⇒ **không** ghi pivot, chỉ tăng `uses`.

### 13.3 Chống double-consume (3 lớp)

**Lớp 1 — đọc `$alreadyConsumed` TRƯỚC pipeline**

```php
// CreateOrder.php:31-34
// Read before the creation pipeline runs: MapDiscountBreakdown
// rewrites the order's breakdown, so afterwards every discount would
// look as though it had already been consumed.
$alreadyConsumed = $cart->consumedDiscountIds();
```

Nếu đọc **sau** pipeline, `discount_breakdown` đã chứa discount ⇒ `$alreadyConsumed` chứa nó ⇒ `markAsUsed` bị skip ⇒ **`uses` không bao giờ tăng**. Đây là lý do thứ tự quan trọng.

**Lớp 2 — `forgetConsumedDiscountIds()` sau pipeline**

```php
// CreateOrder.php:63-66
// The breakdown has been rewritten, so anything still holding this
// cart must not read a set memoised before the order existed.
$cart->forgetConsumedDiscountIds();
```

Nếu không forget: lần gọi `createOrder()` **thứ hai trên cùng instance** (retry trong cùng request) sẽ đọc memo cũ (rỗng) ⇒ tiêu lần 2.

**Lớp 3 — `checkDiscountConditions()` miễn trừ "self-consumption"**

`AbstractDiscountType::checkDiscountConditions()`:

```php
$alreadyConsumed = $cart->consumedDiscountIds()->contains($this->discount->id);

$validMaxUses = $this->discount->max_uses
    ? ($alreadyConsumed || $this->discount->uses < $this->discount->max_uses)
    : true;

if (! $alreadyConsumed && $validMaxUses && $this->discount->max_uses_per_user) {
    $validMaxUses = $cart->user && ($this->usesByUser($cart->user) < $this->discount->max_uses_per_user);
}

return $validCoupon && $validMinSpend && $validMaxUses;
```

- Nếu cart **đã tiêu** discount này (draft order của chính nó có trong breakdown) ⇒ bỏ qua kiểm tra `max_uses` và `max_uses_per_user`.
- **Nhưng** `validCoupon` và `validMinSpend` **vẫn được enforce** ⇒ nếu shopper bỏ bớt hàng xuống dưới min spend, discount bị mất khi retry (đúng nghiệp vụ).

### 13.4 Ma trận hành vi (từ test suite)

| Kịch bản | Kết quả | Test |
|---|---|---|
| Tạo draft order lần 1 | `uses = 1`, `order.discount_total = 500` | `can keep the discount when the draft order is created again` |
| Retry (reload cart, `Discounts::resetDiscounts()`) | Cùng order id, `discount_total = 500`, `uses` **vẫn 1** | idem |
| Retry **cùng instance** (không reload) | Cùng order id, `discount_total = 500`, `uses` **vẫn 1** | `can not consume a discount twice on one cart instance` |
| Retry sau `recalculate()` + `resetDiscounts()` | Cùng order id, `discount_total = 500`, `uses` **vẫn 1** | `keeps its own discount when a cart is priced again after order creation` |
| **Cart khác** dùng coupon đã hết (`max_uses = 1`) | Order mới, `discount_total = 0`, `uses` **vẫn 1** | `can not reuse a discount another cart has exhausted` |
| Retry nhưng giảm quantity xuống dưới min spend | Cùng order id, `discount_total = 0` (discount bị mất) | `can still enforce other conditions on a discount the cart consumed` |

### 13.5 Hệ quả khi rebuild

Phải giữ **đúng 3 lớp** trên, nếu không sẽ gặp 1 trong 2 bug:
- **Bug A** (thiếu lớp 1): `uses` không bao giờ tăng ⇒ coupon vô hạn.
- **Bug B** (thiếu lớp 2 hoặc 3): retry tiêu 2 lần ⇒ coupon single-use bị "cháy" sau 1 lần thử thẻ thất bại, và order retry bị re-price **không có** discount.

---

## 14. Order totals

### 14.1 Chuỗi tính toán (cart → order)

**Bước 1 — `Pipelines\Cart\CalculateLines`**
```
unitPrice  = cartLine.unitPrice.unitDecimal(false) * currency.factor
subTotal   = (int) round(unitPrice * quantity, currency.decimal_places)
taxAmount  = 0
total      = subTotal
subTotalDiscounted = subTotal
discountTotal      = 0
```

**Bước 2 — `Pipelines\Cart\ApplyShipping`**
```
shippingBreakdown = ShippingBreakdown{ items[identifier] = {name, identifier, price} }
nếu cart.shippingAddress && ! cart.shippingBreakdown (lần đầu):
    shippingAddress.shippingTotal    = Price(option.price.value)
    shippingAddress.shippingSubTotal = Price(option.price.value)
```

**Bước 3 — `Pipelines\Cart\CalculateShippingSubTotal`**
```
cart.shippingSubTotal = Price( shippingBreakdown.items.sum(price.value) )
```

**Bước 4 — `Pipelines\Cart\ApplyDiscounts`**
```
mỗi discount type tự sửa: line.discountTotal, line.subTotalDiscounted
cart.discounts = Collection<DiscountBreakdown>
```

**Bước 5 — `Pipelines\Cart\CalculateTax`**
```
với mỗi line:
    base = line.subTotalDiscounted?.value ?? line.subTotal.value
    taxBreakdown = Taxes::...->getBreakdown(base)
    line.taxBreakdown = taxBreakdown
    line.taxAmount    = Price(sum(taxBreakdown.amounts.price.value))
    line.total        = prices_inc_tax() ? base : base + taxAmount

cart.taxTotal = sum(line.taxAmount)

nếu có shippingOption:
    shippingSubTotal = shippingBreakdown.items.sum(price.value)
    shippingTax      = Taxes::...->getBreakdown(shippingSubTotal)
    shippingTaxTotal = Price(sum(shippingTax.amounts.price.value))
    cart.shippingTaxTotal = shippingTaxTotal
    cart.taxTotal += shippingTaxTotal
    shippingTotal = shippingSubTotal + (prices_inc_tax() ? 0 : shippingTaxTotal)
    cart.shippingTotal = Price(shippingTotal)
    nếu cart.shippingAddress && ! cart.shippingOptionOverride:
        shippingAddress.taxBreakdown    = shippingTax
        shippingAddress.shippingTaxTotal = shippingTaxTotal
        shippingAddress.shippingTotal    = shippingTotal

cart.taxBreakdown = TaxBreakdown( amounts.groupBy('identifier').map(sum, first.percentage, first.description) )
```

**Bước 6 — `Pipelines\Cart\Calculate`**
```
cart.subTotal           = Price( sum(line.subTotal.value) )
cart.subTotalDiscounted = Price( sum(line.subTotalDiscounted?.value ?? line.subTotal.value) )
cart.discountTotal      = Price( sum(line.discountTotal.value) )
cart.total              = Price( sum(line.total.value) + cart.shippingTotal?.value )
```

**Bước 7 — `FillOrderFromCart` copy sang order**
```
order.sub_total      = cart.subTotal.value
order.discount_total = cart.discountTotal?.value
order.shipping_total = cart.shippingTotal?.value ?: 0
order.tax_total      = cart.taxTotal.value
order.total          = cart.total.value
```

### 14.2 Công thức tổng hợp

```
order.sub_total      = Σ line.sub_total                          (giá gốc, TRƯỚC giảm giá)
order.discount_total = Σ line.discount_total
order.shipping_total = shippingSubTotal (+ shippingTax nếu giá chưa gồm thuế)
order.tax_total      = Σ line.tax_total + shippingTax
order.total          = Σ line.total + order.shipping_total
```

**Trong đó `line.total`:**
```
nếu prices_inc_tax() == false:   line.total = (line.sub_total - line.discount_total) + line.tax_total
nếu prices_inc_tax() == true:    line.total = (line.sub_total - line.discount_total)
```

### 14.3 Invariant (rất quan trọng khi rebuild)

| Chế độ thuế | Invariant |
|---|---|
| **Exclusive** (`prices_inc_tax() == false`) | `total = sub_total - discount_total + tax_total + shipping_total` |
| **Inclusive** (`prices_inc_tax() == true`) | `total = sub_total - discount_total + shipping_total` và `tax_total` là **thông tin** (đã nằm trong giá) |

⇒ **`total` là nguồn sự thật duy nhất.** `sub_total` là gross list price, **không** phải số tiền phải trả. `tax_total` có thể > 0 ngay cả khi `total` không đổi (inclusive mode).

`prices_inc_tax()` = helper đọc `config('lunar.pricing.stored_inclusive_of_tax')`.

### 14.4 Đơn vị tiền tệ

- Mọi cột tiền là **`bigint unsigned`, minor units** (cents).
- `Price` datatype: `value` (int) + `currency` + `unitQty`.
- `Currency.decimal_places` (default 2), `Currency.factor = 10^decimal_places`.
- Chuyển đổi: `decimal = value / factor`; `value = round(decimal * factor)`.
- **Không dùng float ở bất kỳ đâu trong storage.** Pipeline dùng `bcmul` (admin) và `round()` (cart) khi cần.
- `order.exchange_rate` lưu decimal(10,4) nhưng **không** được dùng trong bất kỳ phép tính order nào trong `core` — chỉ là metadata để hiển thị giá quy đổi.

### 14.5 Edge: `discount_total` có thể NULL

`FillOrderFromCart` ghi `'discount_total' => $cart->discountTotal?->value` — nếu cart chưa calculate (không có `discountTotal`), giá trị là `null`. Nhưng cột là `NOT NULL DEFAULT 0` ⇒ MySQL sẽ **coerce** `NULL` → lỗi strict mode, hoặc → `0` ở non-strict. Thực tế `FillOrderFromCart` gọi `$order->cart->calculate()` trước nên `discountTotal` luôn tồn tại. **Rebuild nên dùng `?? 0`.**

---

## 15. Breakdowns — cấu trúc JSON

### 15.1 `tax_breakdown`

**Cast**: `Lunar\Base\Casts\TaxBreakdown` (implements `CastsAttributes`, `SerializesCastableAttributes`)

**Storage JSON** (mảng, **không** phải object):
```json
[
  {
    "description": "VAT",
    "identifier": "VAT",
    "percentage": 20,
    "value": 200,
    "currency_code": "GBP"
  }
]
```

| Field | Kiểu | Ghi chú |
|---|---|---|
| `description` | string | Từ `TaxRateAmount.description` |
| `identifier` | string | Từ `TaxRate.identifier` (dùng để group) |
| `percentage` | float | `20` (không phải `0.2`) |
| `value` | int | Minor units |
| `currency_code` | string | **Có** trong JSON (test khẳng định `tax_breakdown` KHÔNG chứa key `"currency"`, nhưng **có** `"currency_code"`) |

**Hydrate** (`get()`):
```php
$breakdown = new TaxBreakdown;   // amounts = collect()
$breakdown->amounts = collect(json_decode($value, false))->mapWithKeys(function ($amount, $key) {
    $currency = Blink::once("currency_{$amount->currency_code}", fn() => Currency::whereCode($amount->currency_code)->first());
    return [$key => new TaxBreakdownAmount(
        price: new Price($amount->value, $currency),
        identifier: $amount->identifier,
        description: $amount->description,
        percentage: $amount->percentage,
    )];
});
```
- Dùng `Blink` cache (Spatie) để tránh query Currency lặp lại trong 1 request.
- `Price` được tạo với `unitQty = 1` (default).
- Nếu `$value` là `null` → `json_decode(null)` = `null` → `collect(null)` = empty collection ⇒ `amounts` rỗng. An toàn.

**Serialize** (`set()`):
- Nếu `$value` không phải `TaxBreakdown` instance và không null → **throw `\Exception('Tax breakdown must be instance of Lunar\Base\ValueObjects\Cart\TaxBreakdown')`**.
- Nếu `$value` falsy → trả `[]` (**không ghi gì** — Laravel hiểu là "không set attribute"). ⚠ Điều này nghĩa là gán `null`/`[]` **không** xoá cột; cột giữ giá trị cũ.
- Ngược lại: `json_encode` mảng như trên.

**Value objects**
```php
class TaxBreakdown {
    public function __construct(public ?Collection $amounts = null) {
        $this->amounts = $amounts ?: collect();
    }
    public function addAmount(TaxBreakdownAmount $a) { $this->amounts->push($a); }
}

class TaxBreakdownAmount {
    public function __construct(
        public Price $price,
        public string $identifier,
        public string $description,
        public float $percentage,
    ) {}
}
```

### 15.2 `shipping_breakdown`

**Cast**: `Lunar\Base\Casts\ShippingBreakdown`

**Storage JSON**:
```json
[
  {
    "name": "Basic Delivery",
    "identifier": "BASDEL",
    "value": 500,
    "formatted": "£5.00",
    "currency": {
      "id": 1, "code": "GBP", "name": "British Pound", "exchange_rate": 1,
      "format": "{value}", "decimal_point": ".", "thousand_point": ",",
      "decimal_places": 2, "enabled": true, "default": true,
      "created_at": "...", "updated_at": "..."
    }
  }
]
```

| Field | Ghi chú |
|---|---|
| `name` | Tên shipping option |
| `identifier` | Mã option |
| `value` | Minor units |
| `formatted` | **Chuỗi đã format** — snapshot, có thể lệch nếu đổi locale/currency format sau này |
| `currency` | **Toàn bộ** `Currency::toArray()` — snapshot nặng, có thể lệch |

**Hydrate**: `Currency::whereCode($shipping->currency->code)->first()` (query mỗi item, **không** cache) ⇒ nếu currency bị xoá ⇒ `$currency` null ⇒ `new Price(..., null)` ⇒ **TypeError** (Price yêu cầu `Currency`). Đây là rủi ro.

**Serialize**: throw `\Exception('Shipping breakdown must be instance of Lunar\Base\ValueObjects\Cart\ShippingBreakdown')` nếu sai kiểu; falsy → `[]`.

**Value objects**
```php
class ShippingBreakdown {
    public function __construct(public ?Collection $items = null) {
        $this->items = $items ?: collect();
    }
    public function __toString() { return $this->items->toJson(); }
}

class ShippingBreakdownItem {
    public function __construct(
        public string $name,
        public string $identifier,
        public Price $price
    ) {}
}
```
- `items` là `Collection` **keyed by identifier** (do `ApplyShipping` dùng `->put($identifier, ...)`).
- Cast `get()` dùng `mapWithKeys` giữ nguyên key ⇒ key vẫn là identifier.

### 15.3 `discount_breakdown`

**Cast**: `Lunar\Base\Casts\DiscountBreakdown`

**Storage JSON**:
```json
[
  {
    "discount_id": 12,
    "lines": [
      { "id": 501, "qty": 2 },
      { "id": 502, "qty": 1 }
    ],
    "total": 500
  }
]
```

| Field | Ghi chú |
|---|---|
| `discount_id` | FK → `discounts.id` |
| `lines[].id` | **order_line id** (không phải cart_line id) |
| `lines[].qty` | Số lượng được giảm trên line đó |
| `total` | Tổng tiền giảm (minor units) |

**Hydrate** (`get()`):
```php
$currency = $model->currency ?: Currency::getDefault();

return collect(json_decode($value, false))->map(function ($breakdown) use ($currency) {
    $breakdown->total = new Price($breakdown->total, $currency, 1);
    $breakdown->lines = collect($breakdown->lines)->map(function ($line) {
        return (object) [
            'quantity' => $line->qty,       // ⚠ rename qty → quantity
            'line'     => OrderLine::find($line->id),   // ⚠ N+1 query, có thể null
        ];
    });
    return $breakdown;
});
```
- **N+1 query**: mỗi line là một `OrderLine::find()`. Không eager load.
- Nếu order line đã bị xoá ⇒ `line = null` ⇒ consumer phải handle null.
- `$breakdown` là `stdClass`, không phải VO.
- `$currency` lấy từ `$model->currency` (quan hệ `currency()` của Order) — nếu `currency_code` không khớp `currencies.code` ⇒ `Currency::getDefault()`.

**Serialize** (`set()`):
```php
return [$key => collect($value)->map(function ($discountLine) {
    return [
        'discount_id' => $discountLine->discount_id,
        'lines' => $discountLine->lines->map(function ($orderLine) {
            return ['id' => $orderLine->line->id, 'qty' => $orderLine->quantity];
        })->values(),
        'total' => $discountLine->total->value,
    ];
})->toJson()];
```
- **Không** validate kiểu (khác 2 cast kia).
- `$orderLine->line->id` — nếu `line` null ⇒ fatal.

### 15.4 Tóm tắt so sánh

| Breakdown | Kiểu JSON gốc | Nullable | Validate kiểu khi set | Có currency snapshot | Query khi get |
|---|---|---|---|---|---|
| `tax_breakdown` | array of objects | **no** | ✅ throw | `currency_code` (string) | `Blink::once` per currency_code |
| `shipping_breakdown` | array of objects | yes | ✅ throw | **full Currency object** | `Currency::whereCode` mỗi item |
| `discount_breakdown` | array of objects | yes | ❌ | không (dùng `$model->currency`) | `OrderLine::find` mỗi line |

---

## 16. Activity log

### 16.1 `LogsActivity` trait

`src/Base/Traits/LogsActivity.php`

```php
trait LogsActivity
{
    use SpatieLogsActivity;

    public static array $logExcept = [];

    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()
            ->useLogName('lunar')
            ->logAll()
            ->logExcept(array_merge(['updated_at'], static::getActivitylogExcept()))
            ->logOnlyDirty()
            ->dontSubmitEmptyLogs();
    }

    public static function addActivitylogExcept(array|string $fields)
    {
        static::$logExcept = array_merge(static::$logExcept, Arr::wrap($fields));
    }

    public static function getDefaultLogExcept(): array { return []; }

    public static function getActivitylogExcept(): array
    {
        return array_merge(static::getDefaultLogExcept(), static::$logExcept);
    }
}
```

**Cấu hình chung cho mọi model dùng trait**
| Option | Giá trị |
|---|---|
| `log_name` | `'lunar'` |
| fields | **tất cả** (`logAll()`) |
| except | `['updated_at']` + `getActivitylogExcept()` |
| chỉ ghi field thay đổi | `logOnlyDirty()` |
| không tạo log rỗng | `dontSubmitEmptyLogs()` |

`addActivitylogExcept()` là **static** ⇒ thay đổi áp dụng cho **mọi instance & mọi request** trong process (kể cả test). Đây là global mutable state — cần cẩn thận khi rebuild.

### 16.2 `Order` — `getDefaultLogExcept() = ['status']`

⇒ Với `Order`:
- Field được log: tất cả trừ `updated_at` và `status`.
- **`status` KHÔNG được log bởi trait** — thay vào đó `OrderObserver` log riêng.

### 16.3 `OrderObserver::updating`

`src/Observers/OrderObserver.php`

```php
public function updating(OrderContract $order)
{
    if ($order->getOriginal('status') != $order->status) {
        activity()
            ->causedBy(auth()->user())
            ->performedOn($order)
            ->event('status-update')
            ->withProperties([
                'new'      => $order->status,
                'previous' => $order->getOriginal('status'),
            ])->log('status-update');
    }
}
```

- Chạy trên event `updating` (trước khi ghi DB) ⇒ `$order->status` là giá trị **mới**, `getOriginal('status')` là giá trị **cũ**.
- `log_name = 'lunar'`, `event = 'status-update'`, `description = 'status-update'`, `subject = Order`.
- `causedBy(auth()->user())` — null nếu chạy từ queue/CLI.
- So sánh `!=` (loose) — `'0'` vs `0` được coi là bằng.

### 16.4 Tổng hợp các loại activity log liên quan order

| Event | Subject | Trigger | Properties |
|---|---|---|---|
| `created` / `updated` (default) | Order | `LogsActivity` trait, mọi update trừ status | tất cả field dirty (trừ `updated_at`, `status`) |
| `status-update` | Order | `OrderObserver::updating` | `new`, `previous` |
| `created` / `updated` (default) | OrderLine | `LogsActivity` trait (không except gì) | tất cả field dirty trừ `updated_at` |
| `created` / `updated` (default) | OrderAddress | `LogsActivity` trait | idem |
| `created` / `updated` (default) | Transaction | `LogsActivity` trait | idem |
| `capture` / `intent` / `refund` | **Order** | `TransactionObserver::created` | `amount`, `type`, `status`, `card_type`, `last_four`, `reference`, `notes` |
| `email-notification` | Order | Admin `UpdatesOrderStatus` | `template`, `email`, `mailer` |

**Không log**: `MarkAsNewCustomer` (`saveQuietly()`), `CleanUpOrderLines` delete (không có observer `deleted` trên OrderLine).

---

## 17. Validation & exception messages

### 17.1 Validation trước khi tạo order

`Cart::createOrder()` chạy **validators** trước action:

```php
foreach (config('lunar.cart.validators.order_create', [ValidateCartForOrderCreation::class]) as $action) {
    app($action)->using(cart: $cart)->validate();
}
```

`ValidateCartForOrderCreation` (`src/Validation/Cart/ValidateCartForOrderCreation.php`) — kiểm tra theo thứ tự:

| # | Điều kiện fail | Message (en) | Field |
|---:|---|---|---|
| 1 | `$cart->completedOrder` tồn tại | `'An order for this cart already exists'` | `cart` |
| 2 | Có line mà `! $line->purchasable` hoặc `! $line->purchasable->isPurchasable()` | `'A line in this cart is no longer available (:identifier)'` | `cart` |
| 3 | `! $cart->billingAddress` | `'A billing address is required'` | `cart` |
| 4 | Billing address thiếu field bắt buộc | mảng lỗi của Laravel Validator | `cart` |
| 5 | `$cart->isShippable()` **và** `! $cart->getShippingOption()` | `'Missing Shipping Option'` | `cart` |
| 6 | `$cart->isShippable()` **và** `! $shippingOption->collect` **và** `! $cart->shippingAddress` | `'A shipping address is required'` | `cart` |
| 7 | Shipping address thiếu field bắt buộc | mảng lỗi | `cart` |

**Address rules** (dùng cho cả billing & shipping):
```php
[
    'country_id' => 'required',
    'first_name' => 'required',
    'line_one'   => 'required',
    'city'       => 'required',
    'postcode'   => 'required',
]
```

`$cart->isShippable()` = có **ít nhất 1** line với `$line->purchasable->isShippable() === true`.

`$shippingOption->collect` = shipping option không cần địa chỉ (vd "collect in store") ⇒ bỏ qua check shipping address.

**Lưu ý**: validator dùng `$cart` **đã refresh + recalculate** (`Cart::createOrder()` gọi `$this->refresh()->recalculate()` trước).

**Không validate**: currency tồn tại, stock (`validateStock()` là method riêng, **không** được gọi trong `createOrder`), tổng tiền > 0, payment driver tồn tại.

### 17.2 Exceptions

| Exception | File | Message | Khi nào |
|---|---|---|---|
| `DisallowMultipleCartOrdersException` | `Exceptions/DisallowMultipleCartOrdersException.php` | `'Carts can only have one order associated to them.'` | `CreateOrder` khi `hasCompletedOrders() && !allowMultipleOrders` |
| `NonPurchasableItemException` | `Exceptions/NonPurchasableItemException.php` | `'The ":class" model does not implement the purchasable interface.'` | `OrderLineObserver` creating/updating |
| `FingerprintMismatchException` | `Exceptions/FingerprintMismatchException.php` | *(rỗng — không có message)* | `Cart::checkFingerprint()` |
| `InvalidPaymentTypeException` | `Exceptions/InvalidPaymentTypeException.php` | *(rỗng)* | **Khai báo nhưng KHÔNG được throw ở đâu trong repo** |
| `\InvalidArgumentException` | Laravel `Manager` | `'Driver [{$driver}] not supported.'` | `PaymentManager` không resolve được driver |
| `\Exception` | `Casts\TaxBreakdown::set` | `'Tax breakdown must be instance of Lunar\Base\ValueObjects\Cart\TaxBreakdown'` | Gán sai kiểu |
| `\Exception` | `Casts\ShippingBreakdown::set` | `'Shipping breakdown must be instance of Lunar\Base\ValueObjects\Cart\ShippingBreakdown'` | Gán sai kiểu |
| `InvalidDataTypeValueException` | `Exceptions/InvalidDataTypeValueException.php` | `'Value was "<type>" expected "int"'` | `new Price($nonInt, ...)` |
| `\TypeError` | PHP native | — | `CleanUpOrderLines::signature()` nhận null; `Price` nhận null currency |
| `\ErrorException` / fatal | PHP | `Call to a member function ... on null` | `$order->cart` null; `shippingAddress->shippingSubTotal` null |
| `\Illuminate\Database\QueryException` | DB | UNIQUE violation trên `orders.reference` | Reference trùng (khi đổi config prefix/length) |

**Base exception**: `Lunar\Exceptions\LunarException extends \Exception`.

**Translation namespace**: `lunar::exceptions.*` → `packages/core/resources/lang/{locale}/exceptions.php`. Các locale có sẵn: xem `packages/core/resources/lang/`.

### 17.3 Validation ở tầng admin (Filament)

| Field | Rule |
|---|---|
| `status` | `required`, options từ `config('lunar.orders.statuses')` |
| `amount` (capture) | `required`, `numeric`, `minValue(1 / currency.factor)` |
| `amount` (refund) | `required`, `numeric`, `minValue(1 / currency.factor)`, default = `availableToRefund` |
| `notes` (refund) | `maxLength(255)` |
| `confirm` (capture/refund) | phải `=== true` (custom rule) |
| `transaction` (capture/refund) | `required`, phải tồn tại trong `transactions` |

**Không validate**: `amount <= availableToRefund` (chỉ cảnh báo UI), `amount <= transaction.amount`.

---

## 18. Sequence diagrams

### 18.1 Tạo order từ cart

```mermaid
sequenceDiagram
    autonumber
    actor S as Shopper
    participant CSM as CartSessionManager
    participant C as Cart
    participant V as ValidateCartForOrderCreation
    participant CO as Actions\Carts\CreateOrder
    participant DB as DB transaction
    participant P as Pipeline 6 bước
    participant ORD as Order
    participant J as Queue

    S->>CSM: createOrder()
    CSM->>C: refresh()->recalculate()
    CSM->>C: createOrder(allowMultipleOrders)
    C->>C: refresh()->recalculate()
    C->>V: validate()
    alt cart đã có completedOrder
        V-->>C: fail "An order for this cart already exists"
    else billing thiếu / shippable thiếu shipping option
        V-->>C: fail (message tương ứng)
    else hợp lệ
        V-->>C: pass
    end
    C->>CO: execute(cart, allowMultipleOrders, orderIdToUpdate)
    CO->>DB: begin transaction
    CO->>C: draftOrder(orderIdToUpdate)->first()
    alt có draft
        C-->>CO: Order (draft)
    else không có
        CO->>ORD: App::make(OrderContract::class)
    end
    CO->>C: consumedDiscountIds()  [ĐỌC TRƯỚC PIPELINE]
    alt hasCompletedOrders() && !allowMultipleOrders
        CO-->>S: throw DisallowMultipleCartOrdersException
    end
    CO->>ORD: fill(cart_id, fingerprint)
    CO->>P: send(order)->through(config pipelines)->thenReturn()
    P->>ORD: FillOrderFromCart (calculate, fill 18 field, save, update reference)
    P->>ORD: CreateOrderLines (recalculate, upsert lines)
    P->>ORD: CreateOrderAddresses (upsert theo type)
    P->>ORD: CreateShippingLine (recalculate, upsert shipping line)
    P->>ORD: CleanUpOrderLines (delete line không còn trong cart)
    P->>ORD: MapDiscountBreakdown (update discount_breakdown)
    P-->>CO: order
    loop mỗi cart.discounts
        alt discount đã trong alreadyConsumed
            CO->>CO: skip
        else
            CO->>CO: markAsUsed(cart); discount.save()  [uses++]
        end
    end
    CO->>C: forgetConsumedDiscountIds()
    CO->>C: save()
    CO->>J: MarkAsNewCustomer::dispatch(order.id)
    CO->>ORD: refresh()
    CO->>DB: commit
    CO-->>C: $this (passThrough = order)
    C-->>CSM: order
    CSM->>CSM: forget() session cart
    CSM-->>S: Order (draft, status=awaiting-payment, placed_at=NULL)
```

### 18.2 Offline payment authorize

```mermaid
sequenceDiagram
    autonumber
    actor S as Shopper
    participant PM as PaymentManager
    participant OP as OfflinePayment
    participant C as Cart
    participant CO as Actions\Carts\CreateOrder
    participant O as Order
    participant EV as PaymentAttemptEvent

    S->>PM: Payments::driver('cash-in-hand')
    PM->>PM: config types['cash-in-hand'] = {driver: offline, authorized: payment-offline}
    PM->>OP: make(OfflinePayment)->setConfig({driver, authorized})
    S->>OP: cart($cart)->withData($data)->authorize()
    alt $this->order đã set
        OP->>OP: dùng order đó
    else chưa có order
        OP->>C: draftOrder()->first()
        alt có draft
            C-->>OP: Order (draft)
        else không có draft
            OP->>C: createOrder()
            C->>CO: execute(cart)
            CO-->>OP: Order (draft)
        end
    end
    OP->>OP: orderMeta = merge((array) order.meta, data.meta ?? [])
    OP->>OP: status = data['authorized'] ?? null
    OP->>O: update({status: status ?? config['authorized'], meta: orderMeta, placed_at: now()})
    Note over O: status = 'payment-offline'<br/>placed_at = now() ⇒ ORDER PLACED<br/>KHÔNG tạo transaction
    OP->>EV: dispatch(PaymentAuthorize{success:true, orderId, paymentType:'offline'})
    OP-->>S: PaymentAuthorize(success=true, orderId, 'offline')
```

### 18.3 Payment capture

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant MO as ManageOrder Filament
    participant T as Transaction
    participant PM as PaymentManager
    participant D as Payment driver

    A->>MO: bấm "Capture payment"
    MO->>MO: intents = order.transactions()->whereType('intent')->whereSuccess(true)
    MO->>MO: visible = requiresCapture && intents.count()
    A->>MO: chọn transaction + amount + confirm
    MO->>T: Transaction::findOrFail(transaction)
    MO->>T: capture(bcmul(amount, currency.factor))
    T->>PM: Payments::driver($this->driver)
    PM-->>T: driver instance
    T->>D: capture($transaction, $amount)
    alt Stripe
        D->>D: Stripe::getCharge(reference) → paymentIntent
        D->>D: paymentIntents->capture(intentId, {amount_to_capture?})
        D->>D: UpdateOrderFromIntent::execute(order, intent)
        D-->>T: PaymentCapture(success: true)
    else Offline
        D-->>T: PaymentCapture(true)   [no-op]
    end
    alt success
        T-->>MO: PaymentCapture{success:true}
        MO->>A: notification success
    else failure
        T-->>MO: PaymentCapture{success:false, message}
        MO->>A: failure notification + halt
    end
    Note over T: Transaction hiện tại KHÔNG bị sửa.<br/>Driver có thể tạo transaction mới type=capture.
```

### 18.4 Refund

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant MO as ManageOrder
    participant T as Transaction
    participant D as Payment driver
    participant O as Order

    A->>MO: bấm "Refund"
    MO->>MO: charges = transactions.whereType('capture').whereSuccess(true)
    MO->>MO: refunds = transactions.whereType('refund').whereSuccess(true)
    MO->>MO: availableToRefund = charges.sum(amount) - refunds.sum(amount)
    MO->>MO: visible = charges.count() && availableToRefund > 0
    A->>MO: chọn transaction + amount (default availableToRefund) + notes + confirm
    MO->>T: Transaction::findOrFail(transaction)
    MO->>T: refund(bcmul(amount, factor), notes)
    T->>D: driver->refund($transaction, $amount, $notes)
    alt Stripe
        D->>D: Stripe::getCharge(reference) → paymentIntent
        D->>D: refunds->create({payment_intent, amount})
        D->>O: transactions()->create({success, type:'refund', driver:'stripe', amount, reference, status, notes, card_type, last_four})
        Note over O: TransactionObserver::created<br/>→ activity log event='refund'
        D-->>T: PaymentRefund(success:true)
    else Offline
        D-->>T: PaymentRefund(true)   [no-op, không tạo transaction]
    end
    alt success
        T-->>MO: PaymentRefund{success:true}
        MO->>A: notification success
    else failure
        T-->>MO: PaymentRefund{success:false, message}
        MO->>A: failure notification + halt
    end
    Note over O: order.total KHÔNG đổi.<br/>order.status KHÔNG đổi.
```

### 18.5 Status change

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant U as UpdatesOrderStatus
    participant O as Order
    participant OB as OrderObserver
    participant AL as activity_log
    participant M as Mail
    participant ST as Storage

    A->>U: chọn status mới (+ mailers, emails, content)
    U->>O: update({status: newStatus})
    O->>OB: event 'updating'
    alt getOriginal('status') != status
        OB->>AL: log('status-update', {new, previous}) on Order
    end
    O->>O: save()
    O->>AL: LogsActivity trait (logOnlyDirty, except status)
    alt send_notifications == false
        U->>A: notify admin, return
    else
        U->>U: emails = billing.email + shipping.email + additional (unique)
        loop mỗi mailer được chọn
            U->>M: new $mailerClass($order, $content)->with(order)->with(content)
            loop mỗi email
                U->>M: Mail::to(email)->queue(mailable)
                U->>ST: put('orders/activity/{random}.html', mailable.render())
                U->>AL: log('email-notification', {template, email, mailer})
            end
        end
        U->>A: notify success
    end
```

### 18.6 New customer job

```mermaid
sequenceDiagram
    autonumber
    participant CO as CreateOrder
    participant Q as Queue
    participant J as MarkAsNewCustomer
    participant O as Order
    participant OA as OrderAddress
    participant DB as DB

    CO->>Q: MarkAsNewCustomer::dispatch(order.id)
    Q->>J: handle()
    J->>DB: begin transaction
    J->>O: Order::find(orderId)
    alt order không tồn tại
        J-->>Q: return
    end
    J->>OA: order.billingAddress
    alt không có billing address
        J-->>Q: return (new_customer giữ false)
    end
    J->>OA: query OrderAddress
    Note over OA: where order_id != current<br/>AND type = 'billing'<br/>AND contact_email = billing.contact_email<br/>AND contact_email IS NOT NULL<br/>JOIN orders ON orders.id = order_id<br/>AND orders.placed_at < (order.placed_at ?? order.created_at)
    OA-->>J: previousOrder | null
    J->>O: new_customer = !previousOrder
    J->>O: saveQuietly()   [no events, no activity log]
    J->>DB: commit
```

---

## 19. Flowcharts

### 19.1 Order creation pipeline

```mermaid
flowchart TD
    A[Cart::createOrder] --> B[refresh + recalculate]
    B --> C{ValidateCartForOrderCreation}
    C -->|fail| C1[throw ValidationException]
    C -->|pass| D[Actions\\Carts\\CreateOrder::execute]
    D --> E[DB::transaction]
    E --> F[draftOrder orderIdToUpdate .first]
    F --> G{draft tồn tại?}
    G -->|có| H[dùng draft đó]
    G -->|không| I[new Order instance]
    H --> J[alreadyConsumed = consumedDiscountIds]
    I --> J
    J --> K{hasCompletedOrders && !allowMultiple?}
    K -->|đúng| K1[throw DisallowMultipleCartOrdersException]
    K -->|sai| L[order.fill cart_id + fingerprint]
    L --> M[Pipeline::send order]
    M --> N[1 FillOrderFromCart]
    N --> N1[cart.calculate]
    N1 --> N2[fill 18 field + save]
    N2 --> N3[update reference = generator.execute]
    N3 --> O[2 CreateOrderLines]
    O --> O1[cart.recalculate]
    O1 --> O2{với mỗi cart line: match order line theo meta+purchasable?}
    O2 -->|có| O3[update in-place]
    O2 -->|không| O4[new OrderLine]
    O3 --> P[3 CreateOrderAddresses]
    O4 --> P
    P --> P1{với mỗi cart address: match theo type?}
    P1 -->|có| P2[update in-place]
    P1 -->|không| P3[new OrderAddress]
    P2 --> Q[4 CreateShippingLine]
    P3 --> Q
    Q --> Q1{có shippingAddress && shippingOption?}
    Q1 -->|có| Q2[upsert line type=shipping, qty=1]
    Q1 -->|không| R[5 CleanUpOrderLines]
    Q2 --> R
    R --> R1[build md5 signatures từ cart lines]
    R1 --> R2[delete productLines có signature không khớp]
    R2 --> S[6 MapDiscountBreakdown]
    S --> S1[map cart line id → order line]
    S1 --> S2[update discount_breakdown JSON]
    S2 --> T[quay lại CreateOrder]
    T --> U{với mỗi cart.discounts: đã trong alreadyConsumed?}
    U -->|có| U1[skip]
    U -->|không| U2[markAsUsed → uses++ , attach user]
    U1 --> V[cart.forgetConsumedDiscountIds]
    U2 --> V
    V --> W[cart.save]
    W --> X[MarkAsNewCustomer::dispatch]
    X --> Y[order.refresh]
    Y --> Z[commit + return order]
```

### 19.2 Payment authorize decision

```mermaid
flowchart TD
    A[driver.authorize] --> B{driver nào?}
    B -->|offline| C{this.order đã set?}
    C -->|có| D[dùng order đó]
    C -->|không| E{cart.draftOrder .first?}
    E -->|có| D
    E -->|không| F[cart.createOrder]
    F --> F1{throw DisallowMultiple?}
    F1 -->|có| F2[exception → caller handle]
    F1 -->|không| D
    D --> G[orderMeta = merge order.meta + data.meta]
    G --> H[status = data.authorized ?? config.authorized]
    H --> I[order.update status + meta + placed_at=now]
    I --> J[PaymentAuthorize success=true]
    J --> K[PaymentAttemptEvent::dispatch]
    K --> L[return response]
    B -->|stripe| M{intent đã processed?}
    M -->|có| M1[fail 'Payment intent already processed']
    M -->|không| N{order đã placed?}
    N -->|có| N1[fail 'Order already placed']
    N -->|không| O[retrieve payment intent]
    O --> P{intent null?}
    P -->|có| P1[fail 'Unable to locate payment intent']
    P -->|không| Q{amount + currency khớp?}
    Q -->|không| Q1[fail 'Payment intent amount does not match order total']
    Q -->|không, allowPartialPayment| R
    Q -->|có| R[upsert StripePaymentIntent, set processing_at]
    R --> S{status=requires_capture && policy=automatic?}
    S -->|có| S1[capture intent ngay]
    S -->|không| T
    S1 --> T[sync intent status về DB]
    T --> U{order tồn tại?}
    U -->|không| U1[cart.createOrder]
    U1 --> U2{throw?}
    U2 -->|có + intent succeeded| U3[OrphanedPaymentIntentDetected + fail]
    U2 -->|có| U4[fail với message]
    U2 -->|không| V
    U -->|có| V[UpdateOrderFromIntent]
    V --> W[PaymentAuthorize success = order.placed_at != null]
    W --> X[PaymentAttemptEvent::dispatch]
    X --> Y[set processed_at, return]
```

### 19.3 Draft vs placed

```mermaid
flowchart TD
    A[Order được tạo] --> B[placed_at = NULL]
    B --> C[isDraft = true / isPlaced = false]
    C --> D{Cart::hasCompletedOrders?}
    D -->|không| E[Cart vẫn active]
    D -->|có| F[Cart có completed order]
    E --> G{createOrder gọi lại?}
    G -->|có, allowMultiple=false| H[dùng lại draft order, ghi đè]
    G -->|có, allowMultiple=true| I[tạo order mới]
    G -->|không| J[chờ payment]
    J --> K{payment authorize thành công?}
    K -->|offline| L[status = payment-offline, placed_at = now]
    K -->|stripe/paypal/opayo| M[status do driver, placed_at = now]
    K -->|thất bại| N[giữ draft, retry]
    N --> G
    L --> O[isPlaced = true]
    M --> O
    O --> P{createOrder gọi lại?}
    P -->|allowMultiple=false| Q[throw DisallowMultipleCartOrdersException]
    P -->|allowMultiple=true| R[tạo order mới, độc lập]
    O --> S[Cart.active scope loại cart này ra]
```

---

## 20. State diagrams

### 20.1 Order status

```mermaid
stateDiagram-v2
    [*] --> awaiting_payment : CreateOrder / FillOrderFromCart, placed_at = NULL DRAFT

    awaiting_payment --> payment_offline : OfflinePayment authorize, placed_at = now
    awaiting_payment --> payment_received : admin set / app set
    awaiting_payment --> dispatched : admin set

    payment_offline --> payment_received : admin set, tiền đã về
    payment_offline --> dispatched : admin set, gửi hàng
    payment_offline --> awaiting_payment : retry / reset

    payment_received --> dispatched : admin set
    payment_received --> awaiting_payment : refund toàn phần, app tự quyết

    dispatched --> [*]

    note right of awaiting_payment
        draft_status
        placed_at = NULL
        Có thể bị createOrder() ghi đè
    end note

    note right of payment_offline
        default 'authorized' của driver cash-in-hand
        placed_at = now()
        KHÔNG có transaction
    end note

    note left of payment_received
        Không có transition nào được enforce
        bởi core — mọi status → mọi status đều hợp lệ
    end note
```

**Không có state machine cứng.** Sơ đồ trên là *convention*, không phải *constraint*. Bất kỳ transition nào cũng được phép ở tầng model.

### 20.2 Transaction type

```mermaid
stateDiagram-v2
    [*] --> intent : driver.authorize, Stripe requires_capture / PayPal / Opayo
    [*] --> capture : driver.authorize + auto-capture, Stripe policy=automatic
    [*] --> refund : driver.refund

    intent --> capture : Transaction capture amount → driver.capture
    intent --> refund : không hợp lệ nghiệp vụ nhưng không bị chặn

    capture --> refund : Transaction refund amount notes → driver.refund, tạo transaction MỚI type=refund
    capture --> capture : capture một phần, nhiều lần

    refund --> refund : partial refund, nhiều lần

    note right of intent
        parent_transaction_id thường NULL
        captured_at NULL
        status: requires_capture / requires_action
    end note

    note right of capture
        parent_transaction_id → intent.id (nếu driver set)
        captured_at = thời điểm capture
        status: succeeded / settled
    end note

    note right of refund
        parent_transaction_id → capture.id (nếu driver set)
        amount = số tiền hoàn
        status: succeeded / failed / pending
    end note

    note left of refund
        OfflinePayment KHÔNG tạo transaction nào.
        Order offline chỉ có status + placed_at.
    end note
```

**Quan trọng**: mỗi lần capture/refund là **một row mới** trong `transactions`. Không có update in-place (trừ khi driver tự làm). `parent_transaction_id` là cột có sẵn nhưng **không có code core nào set nó** — driver có thể set.

---

## 21. Edge cases

| # | Kịch bản | Hành vi hiện tại | Rủi ro / Khuyến nghị khi rebuild |
|---:|---|---|---|
| 1 | **Tạo order trùng** (gọi `createOrder()` 2 lần, cart chưa placed) | Lần 2 tìm thấy draft order cũ ⇒ **update in-place**, cùng `id`, cùng `reference`. `customer_reference` và `notes` bị **reset null** | ✅ Đúng ý (idempotent). ⚠ Nhưng reset `customer_reference`/`notes` là bug — nên chỉ reset khi tạo mới |
| 2 | **Gọi `createOrder()` sau khi đã placed**, `allowMultiple=false` | throw `DisallowMultipleCartOrdersException` | ✅ Đúng |
| 3 | **Gọi `createOrder()` sau khi đã placed**, `allowMultiple=true` | Tạo order **mới** (draft cũ không còn ⇒ `new Order`) | ✅ Đúng. Cart có N order |
| 4 | **Thẻ bị từ chối, retry** | Draft order được update in-place. Discount **không** bị tiêu 2 lần (nhờ 3 lớp §13). `uses` giữ nguyên | ✅ Đúng — đây là behaviour được test kỹ nhất |
| 5 | **Thẻ bị từ chối, retry, nhưng shopper bỏ bớt hàng** | Order cùng id, `sub_total` mới, discount **bị mất** nếu dưới min spend | ✅ Đúng (điều kiện khác vẫn enforce) |
| 6 | **Partial refund** | `Transaction::refund($amount)` tạo row `type=refund`. `order.total` **không đổi**, `order.status` **không đổi**. Không validate `amount <= captured` | ⚠ Nên validate ở tầng application. Admin UI chỉ cảnh báo |
| 7 | **Refund vượt số đã capture** | Được phép ở tầng core. Driver có thể từ chối (Stripe trả `InvalidRequestException` → `PaymentRefund(success:false)`) | ⚠ Nên chặn sớm |
| 8 | **Nhiều order trên 1 cart** | Chỉ khi `allowMultipleOrders=true`. `CartSessionManager` dùng `$this->allowsMultipleOrdersPerCart()` | ✅ |
| 9 | **Order không có shipping** (digital-only hoặc không set shipping option) | Không có shipping line. `shipping_total = 0`, `shipping_breakdown = []`. Nếu cart shippable mà thiếu option ⇒ validator chặn | ✅ |
| 10 | **Digital-only order** | Chỉ có line `type='digital'`. Không shipping line. Validator chỉ cần billing address (vì `isShippable()` false) | ✅ |
| 11 | **Currency mismatch** (cart currency ≠ default currency) | `order.currency_code = cart.currency.code`, `order.compare_currency_code = Currency::getDefault()->code`. `exchange_rate` copy từ currency | ✅. ⚠ Nếu không có default currency ⇒ `compare_currency_code = NULL` |
| 12 | **Missing payment driver** | `PaymentManager::createDriver` → `parent::createDriver` → `InvalidArgumentException("Driver [x] not supported.")` | ⚠ Nên wrap thành `InvalidPaymentTypeException` (class đã có nhưng không dùng) |
| 13 | **Transaction không có order** | `order_id` NOT NULL + FK ⇒ không thể tạo. `Transaction::factory()` luôn tạo Order | ✅ |
| 14 | **Transaction có `driver` không resolve được** | `Transaction::driver()` throw `InvalidArgumentException` | ⚠ Nên lưu driver config snapshot hoặc fallback |
| 15 | **`OfflinePayment::authorize()` không có `config['authorized']`** | `status = null` ⇒ ghi NULL vào cột NOT NULL ⇒ **QueryException** | ⚠ Nên fallback `draft_status` hoặc throw rõ ràng |
| 16 | **`OfflinePayment::authorize()` gọi 2 lần** | `placed_at` bị **đẩy lùi về now()** mỗi lần. `status` set lại. `meta` merge lại | ⚠ Nên idempotent: chỉ set `placed_at` nếu null |
| 17 | **`OfflinePayment` không tạo transaction** | Order offline không có audit trail thanh toán. Admin không capture/refund được qua UI (không có intent/capture) | ⚠ Nên tạo transaction `capture` với `driver='offline'` |
| 18 | **`OrderLine` shipping có `purchasable_id = NULL`** | `CleanUpOrderLines` loại trừ shipping ⇒ OK. Nhưng nếu có line `type != 'shipping'` với `purchasable_id = NULL` ⇒ `signature(string ...)` **TypeError** | ⚠ Cho phép null trong signature |
| 19 | **Discount áp lên cart line không có order line** | `MapDiscountBreakdown` `$cartLinesMappedToOrderLines[$id]` ⇒ **undefined key** ⇒ `null` ⇒ cast `set()` fatal | ⚠ Filter null trước khi ghi |
| 20 | **`shippingOptionOverride` được set** | `CalculateTax` **không** set `shippingAddress.taxBreakdown/shippingTaxTotal/shippingTotal` ⇒ `CreateShippingLine` gọi `->value` trên null ⇒ **fatal** | ⚠ Fallback về `cart->shippingTotal` |
| 21 | **Đổi shipping option trên cart instance đã calculate** | `ApplyShipping` chỉ set `shippingAddress.shippingSubTotal` khi `! cart.shippingBreakdown` ⇒ `sub_total` của shipping line **stale** | ⚠ Luôn recompute từ `shippingBreakdown.items.sum(price)` |
| 22 | **`orders.reference` NULL** (generator = null) | Order không có reference. Không có validation, không có fallback | ⚠ Nên cho phép nhưng document |
| 23 | **Đổi `reference_format` giữa chừng** | Reference mới có thể trùng order cũ ⇒ **UNIQUE violation** | ⚠ Cần migration/backfill hoặc dùng sequence riêng |
| 24 | **`MarkAsNewCustomer` với 2 order cùng giây** | `placed_at < created_at` false cho cả hai ⇒ cả hai `new_customer = true` | ⚠ Dùng `<=` + tie-break theo `id` |
| 25 | **`MarkAsNewCustomer` chạy trước/sau `authorize()`** | Nếu trước: so với `created_at`. Nếu sau: so với `placed_at`. **Kết quả phụ thuộc timing queue** | ⚠ Nên luôn dùng `created_at` để deterministic |
| 26 | **`MarkAsNewCustomer` khi billing address bị xoá** | Return sớm, `new_customer` giữ `false` | ⚠ Chấp nhận được |
| 27 | **Guest checkout (không user, không customer)** | `user_id = NULL`, `customer_id = NULL`. `markAsUsed` không ghi pivot `discount_user` | ✅ |
| 28 | **`discount_total` NULL** | Cột NOT NULL default 0. MySQL strict mode ⇒ error | ⚠ Dùng `?? 0` |
| 29 | **Xoá Order** | `order_lines`/`order_addresses`/`transactions` **KHÔNG** cascade (FK không có `onDelete('cascade')`) ⇒ orphan rows hoặc FK violation | ⚠ Bật cascade hoặc soft delete |
| 30 | **Xoá Cart** | `orders.cart_id` → `nullOnDelete` ⇒ order giữ nguyên, `cart_id = NULL` | ✅ |
| 31 | **`Order::lines` order** | Luôn `orderBy('id')` — bắt buộc cho hiển thị invoice | ✅ Contract được test |
| 32 | **`Order::transactions` order** | `orderBy('created_at','desc')` — mới nhất trước | ✅ |
| 33 | **Concurrent `createOrder()` cùng cart** | Không có lock (`lockForUpdate`). Hai request có thể cùng tạo draft order ⇒ **2 order draft** | ⚠ Cần `SELECT ... FOR UPDATE` hoặc unique index trên `(cart_id) WHERE placed_at IS NULL` |
| 34 | **`markAsUsed` race** | `uses = uses + 1` không atomic ⇒ lost update | ⚠ Dùng `increment()` |
| 35 | **`PaymentManager` driver instance cache** | `Manager::driver()` cache theo key ⇒ state (`cart`, `order`, `data`) tồn tại giữa các lần gọi trong 1 request | ⚠ Luôn gọi `->cart()` / `->order()` trước `authorize()` |
| 36 | **`withData()` gọi 2 lần** | **Replace**, không merge | ⚠ Document rõ |
| 37 | **`Transaction` không có `success` cast** | `$tx->success` trả `int` 0/1 trên MySQL, `bool` trên Postgres | ⚠ Cast `boolean` |
| 38 | **`Transaction::paymentChecks()` với driver không extend `AbstractPayment`** | Fatal `Call to undefined method` | ⚠ Thêm vào interface |
| 39 | **`orders.tax_breakdown` = `[]`** | Cast `get()` → `collect(json_decode('[]'))` = empty ⇒ `amounts` rỗng | ✅ |
| 40 | **`orders.tax_breakdown` = `null`** | Cột NOT NULL nhưng nếu ghi null ⇒ error. Cast `get()` handle null an toàn | ⚠ |

---

## 22. Events & extension points

### 22.1 Events

| Event | Class | Dispatch từ | Payload | Ai listen |
|---|---|---|---|---|
| `PaymentAttemptEvent` | `Lunar\Events\PaymentAttemptEvent` | Mọi payment driver sau `authorize()` (cả success & failure) | `public PaymentAuthorize $paymentAuthorize` | App (không có listener mặc định trong core) |

```php
class PaymentAttemptEvent
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public function __construct(public PaymentAuthorize $paymentAuthorize) {}
}
```

- **Không** có event `OrderCreated`, `OrderPlaced`, `OrderStatusChanged`, `TransactionCreated` trong core.
- Thay đổi status được quan sát qua **activity log** (`status-update`), không qua event.
- Tạo transaction được quan sát qua **activity log** (`capture`/`intent`/`refund`), không qua event.
- Stripe có thêm `OrphanedPaymentIntentDetected` (package riêng).

**Khuyến nghị khi rebuild**: thêm event `OrderCreated`, `OrderPlaced`, `OrderStatusChanged`, `TransactionRecorded` — đây là thiếu sót lớn của Lunar.

### 22.2 Observers

| Observer | Model | Hook | Tác dụng |
|---|---|---|---|
| `OrderObserver` | `Order` | `updating` | Log activity `status-update` khi status đổi |
| `OrderLineObserver` | `OrderLine` | `creating`, `updating` | Validate `purchasable_type` implement `Purchasable` (skip nếu null) |
| `TransactionObserver` | `Transaction` | `created` | Log activity lên Order với `event = type` |

Đăng ký trong `LunarServiceProvider::registerObservers()`.

### 22.3 Config extension points

| Config key | Default | Tác dụng |
|---|---|---|
| `lunar.orders.reference_generator` | `OrderReferenceGenerator::class` | Class sinh reference; `null` = không sinh |
| `lunar.orders.reference_format` | `{prefix:null, padding_direction:STR_PAD_LEFT, padding_character:'0', length:8}` | Format reference |
| `lunar.orders.draft_status` | `'awaiting-payment'` | Status khi tạo order |
| `lunar.orders.statuses` | 4 status | Label/color/mailers/notifications/favourite |
| `lunar.orders.pipelines.creation` | 6 class | Pipeline tạo order — **có thể chèn/thay/xoá bước** |
| `lunar.payments.default` | `env('PAYMENTS_TYPE', 'cash-in-hand')` | Driver mặc định |
| `lunar.payments.types` | `{'cash-in-hand': {driver:'offline', authorized:'payment-offline'}}` | Map key → driver + config |
| `lunar.cart.actions.order_create` | `CreateOrder::class` | Action tạo order |
| `lunar.cart.validators.order_create` | `[ValidateCartForOrderCreation::class]` | Validator trước khi tạo order |
| `lunar.cart.fingerprint_generator` | `GenerateFingerprint::class` | Sinh fingerprint |
| `lunar.pricing.stored_inclusive_of_tax` | `false` | Ảnh hưởng trực tiếp `line.total` và invariant §14.3 |
| `lunar.database.table_prefix` | `'lunar_'` | Prefix bảng |
| `lunar.database.connection` | `null` | Connection riêng |
| `lunar.database.users_id_type` | `'bigint'` | `bigint` / `uuid` / `int` cho `user_id` |

### 22.4 Model extension (`ModelManifest`)

```php
use Lunar\Facades\ModelManifest;

ModelManifest::replace(Lunar\Models\Contracts\Order::class, App\Models\Order::class);
ModelManifest::replace(Lunar\Models\Contracts\OrderLine::class, App\Models\OrderLine::class);
ModelManifest::replace(Lunar\Models\Contracts\OrderAddress::class, App\Models\OrderAddress::class);
ModelManifest::replace(Lunar\Models\Contracts\Transaction::class, App\Models\Transaction::class);
```

- Mọi chỗ trong core dùng `Order::modelClass()` / `App::make(OrderContract::class)` ⇒ tự động nhận class mới.
- `ModelManifest::morphMap()` đăng ký morph alias cho polymorphic relation.
- Test `can create order` dùng `ModelManifest::replace(Order::class, CustomOrder::class)` để verify.

### 22.5 Payment driver extension

```php
use Lunar\Facades\Payments;

// Cách 1: custom creator (khuyến nghị)
Payments::extend('my-gateway', fn ($app) => $app->make(MyGatewayPayment::class));

// Cách 2: method trên PaymentManager (cần subclass)
class MyPaymentManager extends PaymentManager
{
    public function createMyGatewayDriver() { return $this->buildProvider(MyGatewayPayment::class); }
}

// Cách 3: config alias
// config/lunar/payments.php
'types' => [
    'my-gateway' => ['driver' => 'my-gateway', 'authorized' => 'payment-received'],
],
```

Driver phải implement `PaymentTypeInterface` (và nên extend `AbstractPayment` để có `getPaymentChecks`).

### 22.6 Macros

`HasMacros` cho phép mở rộng runtime:
```php
Order::macro('markAsPaid', function () {
    $this->update(['status' => 'payment-received', 'placed_at' => $this->placed_at ?? now()]);
});
```

### 22.7 Pipeline extension

Thêm bước vào order creation:
```php
// config/lunar/orders.php
'pipelines' => [
    'creation' => [
        FillOrderFromCart::class,
        MyCustomPricingStep::class,       // chèn sau khi fill
        CreateOrderLines::class,
        CreateOrderAddresses::class,
        CreateShippingLine::class,
        CleanUpOrderLines::class,
        MapDiscountBreakdown::class,
        MyCustomNotificationStep::class,  // chèn cuối
    ],
],
```

Mỗi bước: `public function handle(OrderContract $order, Closure $next): mixed` — **phải** gọi `return $next($order)`.

### 22.8 Activity log extension

```php
Order::addActivitylogExcept(['meta', 'fingerprint']);   // loại field khỏi log
```

Static ⇒ áp dụng global trong process.

---

## 23. Open questions / rủi ro cho team rebuild

| # | Câu hỏi | Ghi chú |
|---:|---|---|
| 1 | Có cần giữ hành vi `OfflinePayment` **không tạo transaction**? | Đây là thiếu sót lớn: không có audit trail thanh toán offline. Nên tạo transaction `capture` với `driver='offline'`, `status='settled'` |
| 2 | Có cần giữ việc `placed_at` bị đẩy lùi khi authorize lại? | Nên idempotent: `placed_at = $order->placed_at ?? now()` |
| 3 | Có cần giữ việc `customer_reference`/`notes` bị reset khi pipeline chạy lại? | Nên chỉ reset khi tạo mới (`! $order->exists`) |
| 4 | Có cần giữ `notifications` config (không dùng)? | Nên implement hoặc bỏ hẳn khỏi config để tránh nhầm lẫn |
| 5 | Có cần giữ cột `transactions.refund` (đã drop) và cast? | **Bỏ** — dùng `type` |
| 6 | Có cần giữ `parent_transaction_id` mà không có relation? | Nên **thêm** `parent()` / `children()` relation và set khi tạo refund |
| 7 | Có cần giữ việc `success` không cast boolean? | Nên cast — ảnh hưởng API response |
| 8 | Có cần giữ `PaymentManager` truyền `$type` của key gốc (không phải driver)? | Đây là hành vi có chủ ý để alias hoạt động; document rõ |
| 9 | Có cần giữ `DiscountBreakdown` cast N+1 query? | Nên eager load hoặc denormalize |
| 10 | Có cần giữ `ShippingBreakdown` lưu full Currency object? | Nên chỉ lưu `currency_code` + `value` |
| 11 | Có cần giữ `MarkAsNewCustomer` phụ thuộc timing queue? | Nên luôn dùng `created_at` và tie-break bằng `id` |
| 12 | Có cần giữ việc không có state machine status? | Nên thêm transition whitelist (ít nhất cho `dispatched`) |
| 13 | Có cần giữ việc không cascade delete? | Nên cascade hoặc soft delete |
| 14 | Có cần giữ `reference` sinh từ `id` (lộ số đơn)? | Nhiều business muốn reference không tuần tự; cần config |
| 15 | Có cần giữ việc `CleanUpOrderLines` xoá **cứng**? | Không có `deleted_at` ⇒ mất dữ liệu vĩnh viễn. Nên soft delete để audit |
| 16 | Có cần giữ việc `CreateOrder` không lock draft order? | Nên `lockForUpdate` hoặc unique partial index |
| 17 | Có cần giữ `Order::getStatusLabelAttribute()` fallback về raw status? | Hợp lý; giữ |
| 18 | Có cần giữ `transactions.amount` là `int unsigned` (không phải bigint)? | Giới hạn ~4.29 tỷ minor units (~42.9M USD với 2 decimals) — **nên đổi bigint** |
| 19 | Có cần giữ `order_lines.quantity` là `int unsigned` (đã đổi từ smallint)? | Hợp lý |
| 20 | Có cần giữ việc `Order` mass-assignable hoàn toàn? | Rủi ro bảo mật nếu expose qua API. Nên whitelist ở tầng request |
