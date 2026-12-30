# BA Spec — Domain 04: Cart & Checkout (Lunar PHP)

> **Mục đích**: tài liệu đặc tả nghiệp vụ đầy đủ để team rebuild Lunar PHP sang ngôn ngữ khác.
> **Base**: `packages/core` — `/home/ubuntu/projects/ECOMMERCE/lunar/packages/core`
> **Ngày**: reverse-engineer từ source hiện tại (Laravel 12/13, PHP 8.3+)
> **Nguyên tắc**: mọi giá trị tiền tệ là **số nguyên (minor units)**. Không dùng float để lưu. `Currency.factor = 10^decimal_places`.

---

## 0. Tổng quan domain & actors

### 0.1 Actors

| Actor | Mô tả | Xác thực |
|---|---|---|
| **Guest shopper** | Khách chưa đăng nhập, cart gắn với session id | Không |
| **Authenticated shopper** | User implement `LunarUser` (có `carts()`, `customers()`, `latestCustomer()`, `orders()`) | Có |
| **Storefront app** | Ứng dụng gọi `CartSession` facade / `Cart` model | — |
| **Admin / back-office** | Xem cart, prune carts (CLI) | Có |
| **Scheduler** | Chạy `lunar:prune:carts` | CLI |
| **Payment driver** | Gọi `Cart::createOrder()` sau khi thanh toán | — |

### 0.2 Entry points (public API)

| Entry point | Kiểu | File |
|---|---|---|
| `Lunar\Facades\CartSession` | Facade → `CartSessionInterface` | `src/Facades/CartSession.php` |
| `Lunar\Managers\CartSessionManager` | Singleton manager | `src/Managers/CartSessionManager.php` |
| `Lunar\Managers\StorefrontSessionManager` | Singleton (channel/currency/customer group/customer) | `src/Managers/StorefrontSessionManager.php` |
| `Lunar\Models\Cart` | Eloquent model, toàn bộ use case chính | `src/Models/Cart.php` |
| `Lunar\Models\CartLine` | Eloquent model | `src/Models/CartLine.php` |
| `Lunar\Models\CartAddress` | Eloquent model | `src/Models/CartAddress.php` |
| `Lunar\Facades\ShippingManifest` | Đăng ký & resolve shipping option | `src/Base/ShippingManifest.php` |
| `lunar:prune:carts` | Artisan command | `src/Console/Commands/PruneCarts.php` |
| `Illuminate\Auth\Events\Login/Logout` listener | Merge cart khi login, forget khi logout | `src/Listeners/CartSessionAuthListener.php` |

### 0.3 Config files liên quan

| File | Key gốc | Nội dung |
|---|---|---|
| `config/cart.php` | `lunar.cart.*` | fingerprint_generator, auth_policy, pipelines, actions, validators, eager_load, prune_tables |
| `config/cart_session.php` | `lunar.cart_session.*` | session_key, auto_create, allow_multiple_orders_per_cart, delete_on_forget |
| `config/shipping.php` | `lunar.shipping.measurements` | đơn vị đo (không ảnh hưởng cart logic) |
| `config/orders.php` | `lunar.orders.*` | draft_status, pipelines.creation, statuses, reference_format |
| `config/pricing.php` | `lunar.pricing.stored_inclusive_of_tax` | quyết định giá đã gồm thuế hay chưa |

> **Lưu ý rebuild**: `config/*.php` được merge vào namespace `lunar.<filename>` bởi `LunarServiceProvider` (`mergeConfigFrom("{$root}/config/$config.php", "lunar.$config")`). Vậy `config/cart.php` → `lunar.cart`, `config/cart_session.php` → `lunar.cart_session`.

---

## 1. Data model (DB)

Prefix bảng lấy từ `config('lunar.database.table_prefix')` (mặc định rỗng). Tất cả model kế thừa `BaseModel` → tự set table = prefix + table name.

### 1.1 `carts`

| Cột | Kiểu | Null | Ghi chú |
|---|---|---|---|
| `id` | bigIncrements | PK | |
| `user_id` | foreignId → users | yes | FK tới `config('auth.providers.users.model')`. Migration dùng `userForeignKey(nullable: true)` |
| `customer_id` | foreignId → customers | yes | Thêm bởi `2023_05_20_100000_add_customer_id_to_carts_table` |
| `merged_id` | foreignId → carts | yes | Self-reference. Cart đã bị merge vào cart khác |
| `currency_id` | foreignId → currencies | **no** | Bắt buộc |
| `channel_id` | foreignId → channels | **no** | Bắt buộc |
| `tax_zone_id` | foreignId → tax_zones | yes | `nullOnDelete`. Thêm bởi `2026_04_25_100000_add_tax_zone_id_to_carts_table` |
| `order_id` | foreignId → orders | yes | **Legacy — không có code nào đọc/ghi**. Quan hệ thật là `orders.cart_id` |
| `coupon_code` | string, index | yes | Cast `CouponString` → luôn UPPERCASE khi get & set |
| `completed_at` | dateTime, index | yes | **Legacy — không có code nào ghi**. Hoàn tất xác định qua `orders.placed_at` |
| `meta` | json | yes | Cast `AsArrayObject` |
| `created_at`, `updated_at` | timestamp | yes | |
| `deleted_at` | timestamp | yes | SoftDeletes (`2024_04_23_100000`) |

**Indexes**: `coupon_code`, `completed_at`, FK constraints.

### 1.2 `cart_lines`

| Cột | Kiểu | Null | Ghi chú |
|---|---|---|---|
| `id` | bigIncrements | PK | |
| `cart_id` | foreignId → carts | no | |
| `purchasable_type` | string (morph) | no | Morph alias của purchasable |
| `purchasable_id` | bigint (morph) | no | |
| `quantity` | unsignedInteger | no | Ban đầu `smallInteger unsigned`; đổi sang `unsignedInteger` bởi `2022_03_29_100000` |
| `meta` | json | yes | Cast `AsArrayObject`. Dùng để phân biệt 2 line cùng purchasable |
| `created_at`, `updated_at` | timestamp | yes | |

**Index**: composite `(purchasable_type, purchasable_id)` từ `morphs()`.
**Không có soft deletes** → xóa line là xóa cứng.

### 1.3 `cart_addresses`

| Cột | Kiểu | Null | Ghi chú |
|---|---|---|---|
| `id` | bigIncrements | PK | |
| `cart_id` | foreignId → carts | no | |
| `country_id` | foreignId → countries | yes | |
| `title` | string | yes | |
| `first_name` | string | yes | |
| `last_name` | string | yes | |
| `company_name` | string | yes | |
| `tax_identifier` | string | yes | Thêm bởi `2025_02_14_100020` |
| `line_one` | string | yes | |
| `line_two` | string | yes | |
| `line_three` | string | yes | |
| `city` | string | yes | |
| `state` | string | yes | Text tự do, **không** FK tới state |
| `postcode` | string | yes | |
| `delivery_instructions` | string | yes | |
| `contact_email` | string | yes | |
| `contact_phone` | string | yes | |
| `type` | string, default `'shipping'`, index | no | Chỉ 2 giá trị dùng: `shipping`, `billing` |
| `shipping_option` | string | yes | **Identifier** của shipping option (không phải FK) |
| `meta` | json | yes | Cast `AsArrayObject` |
| `created_at`, `updated_at` | timestamp | yes | |

### 1.4 `cart_line_discount` (pivot)

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint PK | |
| `cart_line_id` | foreignId, cascadeOnDelete | **BUG**: migration `constrained($prefix.'carts')` — FK trỏ sai sang bảng `carts` thay vì `cart_lines` |
| `discount_id` | foreignId → discounts, cascadeOnDelete | |
| `created_at`, `updated_at` | timestamp | |

**Quan trọng**: pivot này **không được ghi bởi bất kỳ code nào trong core**. `CartLine::discounts()` relation tồn tại nhưng không có `attach/sync`. Đây là di sản (legacy) — khi rebuild có thể bỏ hoặc giữ để tương thích schema. Việc "discount nào áp cho line nào" thực tế được lưu trong `orders.discount_breakdown` (JSON) và giá trị runtime `cart.discountBreakdown`.

### 1.5 Bảng liên quan (đọc/ghi gián tiếp)

| Bảng | Vai trò trong domain |
|---|---|
| `orders` | `cart_id` FK (nullOnDelete), `fingerprint`, `discount_breakdown`, `shipping_breakdown`, `placed_at` (null = draft) |
| `order_lines` | Sinh ra từ cart lines khi `createOrder` |
| `order_addresses` | Sinh ra từ cart addresses khi `createOrder` |
| `currencies` | `code`, `decimal_places` (default 2), `factor = 10^decimal_places`, `exchange_rate`, `default` |
| `channels` | `handle`, `default` |
| `tax_zones` | `zone_type`, `default`, `active` |
| `discounts` | `coupon`, `uses`, `max_uses`, `priority`, `stop`, `data` |
| `customers`, `customer_groups` | Xác định customer group → giá & discount & availability |

---

## 2. Cart model

**File**: `src/Models/Cart.php` (712 dòng). Implements `Lunar\Models\Contracts\Cart`.
Traits: `CachesProperties`, `HasFactory`, `HasMacros`, `LogsActivity` (Spatie activitylog), `SoftDeletes`.

### 2.1 Cấu hình model

| Thuộc tính | Giá trị | Dòng |
|---|---|---|
| `$guarded` | `[]` (mass-assignable toàn bộ) | 190 |
| `$casts` | `completed_at => datetime`, `meta => AsArrayObject`, `coupon_code => CouponString` | 197–201 |
| `newFactory()` | `CartFactory::new()` | 180 |
| `$consumedDiscountIds` | memoize nội bộ (protected) | 205 |

### 2.2 Fields (DB) — ý nghĩa nghiệp vụ

| Field | Ý nghĩa | Ai ghi |
|---|---|---|
| `user_id` | User sở hữu cart | `AssociateUser` action, `CartSessionManager::createNewCart` |
| `customer_id` | Customer (B2B profile) | `AssociateUser`, `Cart::setCustomer`, `createNewCart` |
| `merged_id` | Cart này đã bị merge vào cart nào | `MergeCart` (source), `AssociateUser` policy `override` (self-merge) |
| `currency_id` | Tiền tệ tính giá | `createNewCart`, `CartSessionManager::setCurrency` |
| `channel_id` | Channel bán hàng | `createNewCart`, `CartSessionManager::setChannel` |
| `tax_zone_id` | Override tax zone | `Cart::setTaxZone`, `Cart::setShippingAddress` (dissociate) |
| `order_id` | Legacy, không dùng | — |
| `coupon_code` | Mã giảm giá, UPPERCASE | Storefront (gán trực tiếp) |
| `completed_at` | Legacy, không dùng | — |
| `meta` | Dữ liệu tùy ý, được copy sang `orders.meta` | Storefront |

### 2.3 Relations

| Method | Kiểu | Định nghĩa | Ghi chú |
|---|---|---|---|
| `lines()` | HasMany `CartLine` | `cart_id`, **`orderBy('id')`** | Thứ tự line ổn định theo id |
| `currency()` | BelongsTo `Currency` | | |
| `user()` | BelongsTo `config('auth.providers.users.model')` | | |
| `customer()` | BelongsTo `Customer` | | |
| `taxZone()` | BelongsTo `TaxZone` | | Override zone |
| `addresses()` | HasMany `CartAddress` | `cart_id` | |
| `shippingAddress()` | HasOne `CartAddress` | `whereType('shipping')` | Trả **1** address đầu tiên loại shipping |
| `billingAddress()` | HasOne `CartAddress` | `whereType('billing')` | |
| `orders()` | HasMany `Order` | FK `orders.cart_id` | |
| `draftOrder(?int $id)` | HasOne `Order` | `whereNull('placed_at')`, optional `where id = ?` | |
| `completedOrder(?int $id)` | HasOne `Order` | `whereNotNull('placed_at')`, optional id | |
| `completedOrders()` | HasMany `Order` | `whereNotNull('placed_at')` | |

### 2.4 Scopes

| Scope | SQL logic | Mục đích |
|---|---|---|
| `active()` | `WHERE (NOT EXISTS orders) OR (EXISTS orders WHERE placed_at IS NULL)` | Cart còn dùng được: chưa có order, hoặc chỉ có draft order |
| `unmerged()` | `WHERE merged_id IS NULL` | Cart chưa bị merge |

`CartSessionManager::fetchOrCreate` dùng `$user->carts()->unmerged()->active()->latest('id')->value('id')` — lấy cart **mới nhất** còn active & chưa merge của user.

### 2.5 Runtime computed properties (KHÔNG lưu DB)

Tất cả là public property kiểu `?Price` / `?Collection` / `?TaxBreakdown`, được pipeline ghi vào, không persist.

| Property | Kiểu | Ý nghĩa | Ai set |
|---|---|---|---|
| `subTotal` | `?Price` | Tổng tiền hàng **trước** tax/shipping/discount | `Calculate` |
| `subTotalDiscounted` | `?Price` | Tổng tiền hàng sau discount cấp line | `Calculate` |
| `shippingSubTotal` | `?Price` | Tổng shipping trước tax | `CalculateShippingSubTotal` |
| `shippingTaxTotal` | `?Price` | Tax của shipping | `CalculateTax` |
| `shippingTotal` | `?Price` | shipping + tax (nếu giá chưa gồm tax) | `CalculateTax` |
| `taxTotal` | `?Price` | Tổng tax của line + shipping | `CalculateTax` |
| `discountTotal` | `?Price` | Tổng discount của các line | `Calculate` |
| `discountBreakdown` | `?Collection<DiscountBreakdown>` | Chi tiết từng discount | `ApplyDiscounts` (reset) + discount types (push) |
| `shippingBreakdown` | `?ShippingBreakdown` | Danh sách shipping item | `ApplyShipping` |
| `total` | `?Price` | Tổng phải trả | `Calculate` |
| `taxBreakdown` | `?TaxBreakdown` | Breakdown tax gộp theo `identifier` | `CalculateTax` |
| `promotions` | `?Collection<Promotion>` | Promotion cấp cart | Discount types (mặc định không dùng) |
| `discounts` | `?Collection` | **Collection các `AbstractDiscountType` instance** đã áp (KHÔNG phải model Discount — docblock ghi `Collection<Discount>` là sai) | `ApplyDiscounts` (reset) + discount types (push `$this`) |
| `freeItems` | `?Collection<FreeItem>` | Free item từ BuyXGetY | `BuyXGetY` |
| `shippingOptionOverride` | `?ShippingOption` | Override shipping option (estimate) | `getEstimatedShipping(setOverride: true)`, `CartSessionManager::estimateShipping` |
| `shippingEstimateMeta` | `array` | Params cho shipping driver (postcode, country...) | `getEstimatedShipping` |

### 2.6 `cachableProperties`

```php
public $cachableProperties = [
    'subTotal', 'shippingSubTotal', 'shippingTaxTotal', 'shippingTotal',
    'taxTotal', 'discounts', 'discountTotal', 'discountBreakdown',
    'total', 'taxBreakdown', 'promotions', 'freeItems',
];
```
(`Cart.php:78-91`)

**Cơ chế cache** (`Base/Traits/CachesProperties.php`):
- `cacheProperties()`: `Blink::put(get_class($this).$this->id.'_'.$property, $this->{$property})` cho từng property. Blink = cache in-request (Spatie LaravelBlink), sống trong 1 request.
- `restoreProperties()`: hook `static::retrieved()` → nếu Blink có key thì gán lại vào instance. Nhờ vậy, load lại cart trong cùng request không mất giá đã tính.
- `refresh()` (override): gọi `parent::refresh()` rồi **reset tất cả cachable properties về default value** qua Reflection. Đây là lý do mọi thao tác mutation đều `refresh()->recalculate()`.

> **Quan sát quan trọng khi rebuild**: `subTotalDiscounted` **không** nằm trong `cachableProperties` (chỉ `subTotal`). Nó vẫn được tính lại mỗi lần pipeline chạy.

### 2.7 `isCalculated()` / `calculate()` / `recalculate()`

```php
public function isCalculated(): bool   // Cart.php:401
{
    return ! blank($this->total) && $this->lines->every(fn (CartLine $line) => ! blank($line->total));
}
```
- Điều kiện: cart có `total` khác null **VÀ** mọi line có `total` khác null.
- Cart rỗng (0 line): `every()` trên collection rỗng = `true` → chỉ cần `total` có giá trị là `isCalculated()` = true.

```php
public function calculate(bool $force = false): Cart   // Cart.php:375
{
    if (! $force && $this->isCalculated()) return $this;   // short-circuit
    $cart = app(Pipeline::class)->send($this)
        ->through(config('lunar.cart.pipelines.cart', [Calculate::class]))
        ->thenReturn();
    return $cart->cacheProperties();
}

public function recalculate(): Cart { return $this->calculate(force: true); }  // Cart.php:396
```

- Fallback pipeline nếu config rỗng: chỉ `Calculate::class` (không tính line/shipping/tax → chỉ cộng các giá trị đã có).
- `cacheProperties()` chỉ cache **cart-level**, không cache line-level (xem mục 8.1).

### 2.8 Draft order & completed order

| Method | Logic | Dòng |
|---|---|---|
| `draftOrder(?int $id = null)` | `hasOne(Order)->when($id, where id)->whereNull('placed_at')` | 284 |
| `completedOrder(?int $id = null)` | `hasOne(Order)->when($id, where id)->whereNotNull('placed_at')` | 353 |
| `completedOrders()` | `hasMany(Order)->whereNotNull('placed_at')` | 361 |
| `hasCompletedOrders()` | `(bool) $this->completedOrders()->count()` — **luôn query DB**, không dùng relation đã load | 367 |
| `currentDraftOrder(?int $id = null)` | `$this->calculate()->draftOrder($id)->where('fingerprint', $this->fingerprint())->when($this->total, where total = total.value)->first()` | 339 |

**Khái niệm draft order**: order có `placed_at = null`. Được tạo bởi `Cart::createOrder()` (lần đầu) và **cập nhật lại** ở các lần gọi sau (retry thanh toán) thay vì tạo order mới. `currentDraftOrder()` trả draft order "khớp trạng thái hiện tại" (cùng fingerprint + cùng total) — dùng để hiển thị "đơn đang chờ thanh toán".

### 2.9 `consumedDiscountIds()` / `forgetConsumedDiscountIds()`

```php
public function consumedDiscountIds(): Collection   // Cart.php:308
{
    if ($this->consumedDiscountIds !== null) return $this->consumedDiscountIds;
    $breakdown = $this->draftOrder()->first()?->getRawOriginal('discount_breakdown');
    return $this->consumedDiscountIds = collect(json_decode($breakdown ?: '[]', true) ?: [])
        ->pluck('discount_id')->filter()->unique()->values();
}
```
- Đọc **raw column** `orders.discount_breakdown` của draft order hiện tại (không hydrate cast) → lấy `discount_id`.
- Memoize per instance. `forgetConsumedDiscountIds()` xóa memo (gọi sau khi tạo order).
- **Mục đích nghiệp vụ**: khi retry thanh toán (thẻ bị từ chối → thử lại), order creation ghi nhận discount đã dùng ngay khi draft order tồn tại. Nếu không loại trừ, coupon của chính cart sẽ bị coi là "đã hết lượt" và bị loại khỏi lần tính giá thứ 2 → giá thay đổi. Vì vậy `DiscountManager::getDiscounts()` nhận `$cart->consumedDiscountIds()` làm danh sách **loại trừ** (usable()).

### 2.10 Các method mutation (public API của Cart)

Tất cả đều theo pattern: **validate (config) → chạy action (config) → `refresh()->recalculate()`** (trừ khi `$refresh = false`).

| Method | Signature | Validators | Action | Dòng |
|---|---|---|---|---|
| `add` | `(Purchasable $p, int $qty = 1, array $meta = [], bool $refresh = true)` | `lunar.cart.validators.add_to_cart` | `lunar.cart.actions.add_to_cart` | 411 |
| `addLines` | `(iterable $lines)` — mỗi item `['purchasable'=>, 'quantity'=>, 'meta'=>]` | như `add` | như `add` (refresh:false) trong 1 DB transaction, sau đó refresh+recalculate | 429 |
| `remove` | `(int $cartLineId, bool $refresh = true)` | `remove_from_cart` (mặc định `[]`) | `remove_from_cart` | 445 |
| `updateLine` | `(int $cartLineId, int $qty, ?array $meta = null, bool $refresh = true)` | `update_cart_line` | `update_cart_line` | 463 |
| `updateLines` | `(Collection $lines)` — mỗi item `['id'=>, 'quantity'=>, 'meta'=>]` | như `updateLine` | như `updateLine` (refresh:false) trong transaction | 480 |
| `clear` | `()` — `lines()->delete()` rồi refresh+recalculate | — | — | 496 |
| `associate` | `(LunarUser $user, string $policy = 'merge', bool $refresh = true)` | kiểm tra user thuộc customer (nếu cart đã có customer) | `associate_user` | 508 |
| `setCustomer` | `(Customer $customer)` | kiểm tra customer thuộc user (nếu cart đã có user) | trực tiếp `customer()->associate()->save()` | 524 |
| `addAddress` | `(array\|Addressable $address, string $type, bool $refresh = true)` | `add_address` (mặc định `[]`) | `add_address` | 539 |
| `setShippingAddress` | `(array\|Addressable $a, bool $clearTaxZone = true)` | như `addAddress` | dissociate tax zone (nếu clearTaxZone) + `addAddress($a,'shipping')` | 555 |
| `setBillingAddress` | `(array\|Addressable $a)` | như `addAddress` | `addAddress($a,'billing')` | 564 |
| `setShippingOption` | `(ShippingOption $o, bool $refresh = true)` | `set_shipping_option` → `ShippingOptionValidator` | `set_shipping_option` | 569 |
| `getShippingOption` | `(): ?ShippingOption` | — | `ShippingManifest::getShippingOption($this->calculate())` | 584 |
| `isShippable` | `(): bool` | — | `lines->filter(fn => $line->purchasable->isShippable())->count() > 0` | 589 |
| `createOrder` | `(bool $allowMultipleOrders = false, ?int $orderIdToUpdate = null): Order` | `order_create` | `order_create` | 596 |
| `canCreateOrder` | `(): bool` | chạy `order_create`, catch `CartException` → false | — | 622 |
| `validateStock` | `(): void` | `CartLineStock` cho từng line | — | 644 |
| `fingerprint` | `(): string` | — | `config('lunar.cart.fingerprint_generator')` | 657 |
| `checkFingerprint` | `(string $fp): bool` | throw `FingerprintMismatchException` | — | 664 |
| `getEstimatedShipping` | `(array $params, bool $setOverride = false): ?ShippingOption` | — | xem 14.4 | 674 |
| `setTaxZone` | `(?TaxZone $zone, bool $refresh = true): Cart` | — | associate/dissociate + save + recalculate | 696 |

**Chi tiết `associate()`**:
```php
if ($this->customer()->exists()) {
    if (! $user->query()->whereHas('customers', fn($q) => $q->where('customer_id', $this->customer->id))->exists()) {
        throw new Exception('Invalid user');   // Exception base, message tiếng Anh hardcode
    }
}
```
→ Nếu cart đã gắn customer, user được associate **phải** có quan hệ với customer đó, nếu không ném `\Exception('Invalid user')`.

**Chi tiết `setCustomer()`**: ngược lại — nếu cart đã có user, customer phải thuộc user đó, nếu không `\Exception('Invalid customer')`.

---

## 3. CartLine

**File**: `src/Models/CartLine.php`. Implements `Contracts\CartLine`. Traits: `CachesProperties`, `HasFactory`, `HasMacros`, `LogsActivity`. **Không** SoftDeletes.

### 3.1 Fields

| Field | Kiểu | Ý nghĩa |
|---|---|---|
| `id` | int | |
| `cart_id` | int | FK |
| `purchasable_type` | string | Morph alias (`ProductVariant` hoặc morph map alias) |
| `purchasable_id` | int | |
| `quantity` | int | Cast `integer`. Không có ràng buộc DB ngoài unsigned |
| `meta` | array | Cast `AsArrayObject`. **Khóa định danh line** cùng với purchasable |

### 3.2 Relations

| Method | Kiểu | Chi tiết |
|---|---|---|
| `cart()` | BelongsTo `Cart` | |
| `taxClass()` | HasOneThrough `TaxClass` | `hasOneThrough(TaxClass, $this->purchasable_type, 'tax_class_id', 'id')` — through model = class purchasable (VD `ProductVariant`), firstKey = `tax_class_id` trên purchasable, secondKey = `id` trên `tax_classes`. Cho phép `$line->taxClass` mà không cần load purchasable |
| `discounts()` | BelongsToMany `Discount` | pivot `{prefix}cart_line_discount`. **Không được ghi bởi core** |
| `purchasable()` | MorphTo, **`->withTrashed()`** | Vẫn resolve được purchasable đã soft-delete (dùng cho validate "line unavailable") |

### 3.3 Runtime computed properties

| Property | Kiểu | Ý nghĩa | Ai set |
|---|---|---|---|
| `unitPrice` | `?Price` | Giá 1 đơn vị **chưa** tax, đã theo `unitQuantity` | `GetUnitPrice` |
| `unitPriceInclTax` | `?Price` | Giá 1 đơn vị **gồm** tax | `GetUnitPrice` |
| `subTotal` | `?Price` | `unitPrice` (per-unit) × quantity, minor units | `CalculateLines` |
| `subTotalDiscounted` | `?Price` | `subTotal` − `discountTotal` | `CalculateLines` (khởi tạo = subTotal) → discount types ghi đè |
| `discountTotal` | `?Price` | Tổng discount áp cho line | `CalculateLines` (0) → discount types |
| `taxAmount` | `?Price` | Tổng tax của line | `CalculateLines` (0) → `CalculateTax` |
| `total` | `?Price` | `subTotalDiscounted + tax` (hoặc `subTotalDiscounted` nếu giá đã gồm tax) | `CalculateLines` → `CalculateTax` |
| `taxBreakdown` | `TaxBreakdown` (không nullable, **không có default**) | Breakdown tax của line | `CalculateTax` |
| `promotionDescription` | `string` (default `''`) | Mô tả promotion hiển thị | Discount types (BuyXGetY) |

`cachableProperties` của CartLine:
```php
['unitPrice','unitPriceInclTax','subTotal','discountTotal','taxAmount','total','promotionDescription','taxBreakdown']
```
(`CartLine.php:42-51`)

> **Cảnh báo rebuild**: `public TaxBreakdown $taxBreakdown;` là typed property **không có default** và không được khởi tạo trong constructor. Nếu gọi `cacheProperties()` hoặc `refresh()` trên CartLine **trước khi** `CalculateTax` chạy → PHP `Error: Typed property must not be accessed before initialization` / `TypeError`. Trong code hiện tại điều này **không xảy ra** vì các closure `->thenReturn(function ($cartLine) { $cartLine->cacheProperties(); ... })` **không bao giờ được gọi** (xem 8.1). Khi rebuild nên đổi thành `public ?TaxBreakdown $taxBreakdown = null;` hoặc khởi tạo `new TaxBreakdown`.

### 3.4 Công thức (chốt)

```
unitPrice.value       = giá 1 đơn vị (minor units), lấy từ PricingManager (đã chia unitQuantity)
unitPriceInclTax.value = round(unitPrice.value * (1 + taxRate(zone))) nếu giá chưa gồm tax
                       = unitPrice.value nếu giá đã gồm tax

subTotal.value        = truncate( unitPrice.value / unitQuantity * quantity )   // xem 8.1
subTotalDiscounted    = subTotal - discountTotal
taxAmount.value       = Σ taxBreakdown.amounts[].price.value
total.value           = subTotalDiscounted + taxAmount        (giá chưa gồm tax)
                      = subTotalDiscounted                    (giá đã gồm tax)
```

---

## 4. CartAddress

**File**: `src/Models/CartAddress.php`. Implements `Lunar\Base\Addressable` + `Contracts\CartAddress`. Traits: `CachesProperties`, `HasFactory`, `HasMacros`, `LogsActivity`.

### 4.1 `Addressable` interface

```php
interface Addressable { public function only(array $attributes); }
```
Bất kỳ object nào có `only(array)` (Eloquent model, `Address` model, DTO) đều truyền được vào `addAddress()`. `AddAddress` action sẽ `$address->only($fillableAttributes)`.

### 4.2 Fields

Xem bảng 1.3. `$fillable` gồm 19 field (không có `cart_id`, được action gán tay):
```
country_id, title, first_name, last_name, company_name, tax_identifier,
line_one, line_two, line_three, city, state, postcode,
delivery_instructions, contact_email, contact_phone, meta, type, shipping_option
```
Cast: `meta => AsArrayObject`.

### 4.3 Relations

| Method | Kiểu |
|---|---|
| `cart()` | BelongsTo `Cart` |
| `country()` | BelongsTo `Country` |

### 4.4 Runtime properties (gắn khi tính toán)

| Property | Kiểu | Ý nghĩa | Ai set |
|---|---|---|---|
| `shippingOption` | `?ShippingOption` | Object option đang chọn (không persist) | `SetShippingOption` action |
| `shippingSubTotal` | `?Price` | Giá shipping trước tax | `ApplyShipping` (lần đầu) / `CalculateTax` |
| `shippingTaxTotal` | `?Price` | Tax shipping | `CalculateTax` |
| `shippingTotal` | `?Price` | shipping + tax (nếu chưa gồm tax) | `ApplyShipping` / `CalculateTax` |
| `taxBreakdown` | `?TaxBreakdown` | Breakdown tax của shipping | `CalculateTax` |

`cachableProperties`: `['shippingOption','shippingSubTotal','shippingTaxTotal','shippingTotal','taxBreakdown']`.

**Chỉ ghi vào shipping address**, không ghi vào billing address.

### 4.5 `toArray()` trong order creation

`CreateOrderAddresses` pipeline dùng `collect($address->toArray())->except(['cart_id','id'])->merge(['order_id' => $order->id])` → copy toàn bộ field (kể cả `type`, `shipping_option`, `meta`) sang `order_addresses`.

> **Lưu ý**: `toArray()` của Eloquent trả cả các attribute ảo nếu có trong `$appends` (không có). Runtime properties (`shippingSubTotal`...) **không** nằm trong `toArray()` vì không phải attribute.

---

## 5. CartSessionManager

**File**: `src/Managers/CartSessionManager.php`. Singleton, bind vào `CartSessionInterface`.
Constructor inject: `SessionManager`, `AuthManager`, `ChannelContract $channel`, `CurrencyContract $currency`, `public ?CartContract $cart = null`.

### 5.1 Session keys

| Key | Nội dung | Config |
|---|---|---|
| `lunar_cart` | `cart.id` (int) | `lunar.cart_session.session_key` |
| `shipping_estimate_meta` | array params cho shipping estimate | hardcode |

### 5.2 `current(bool $estimateShipping = false, bool $calculate = true): ?Cart`

Delegate sang `fetchOrCreate(config('lunar.cart_session.auto_create', false), estimateShipping, calculate)`.

### 5.3 `fetchOrCreate(bool $create = false, bool $estimateShipping = false, bool $calculate = true): ?Cart` (protected)

Thuật toán (theo đúng thứ tự):

```
1. cartId = session.get('lunar_cart')
2. if (!cartId && user = auth.user()):
       cartId = user.carts()->unmerged()->active()->latest('id')->value('id')
3. if (!cartId):
       return $create ? ($this->cart = createNewCart()) : null
4. cart = ($this->cart?->exists) ? $this->cart
                                 : Cart::with(config('lunar.cart.eager_load'))->find($cartId)
5. if (!cart):
       return $create ? ($this->cart = createNewCart()) : null
6. if (cart.hasCompletedOrders() && !allowsMultipleOrdersPerCart()):
       return $this->cart = createNewCart()          // LUÔN tạo mới, bất kể $create
7. $this->cart = cart
8. if ($calculate): cart.calculate()
9. if ($estimateShipping): $this->estimateShipping()
10. return $this->use($this->cart)     // ghi session + trả cart
```

**Quan sát**:
- Bước 2: chỉ fallback sang cart của user khi **session không có** cartId (không kiểm tra cart trong session có hợp lệ không).
- Bước 6: cart đã có completed order → luôn tạo cart mới (kể cả `auto_create = false`), và ghi session mới.
- Bước 4: dùng `$this->cart` nếu đã có instance trong bộ nhớ (tránh query lại), nhưng **không** kiểm tra cart đó có phải cartId trong session.
- `eager_load` mặc định (config/cart.php:147): `currency`, `lines.purchasable.taxClass`, `lines.purchasable.values`, `lines.purchasable.product.thumbnail`, `lines.purchasable.prices.currency`, `lines.purchasable.prices.priceable`, `lines.purchasable.product`, `lines.cart.currency`.

### 5.4 `manager(): ?Cart`

```php
if (! $this->cart?->exists) { $this->fetchOrCreate(create: true); }
return $this->cart;
```
→ Luôn đảm bảo có cart (dùng bởi `createOrder()`).

### 5.5 `use(CartContract $cart): CartContract`

`session.put('lunar_cart', $cart->id)`; `$this->cart = $cart`; return cart.

### 5.6 `forget(?bool $delete = null): void`

```
delete = is_null($delete) ? config('lunar.cart_session.delete_on_forget', true) : $delete
if (delete): Cart::destroy(session.get('lunar_cart'))      // SoftDeletes → set deleted_at
$this->cart = null
session.forget('shipping_estimate_meta')
session.forget('lunar_cart')
```
- `Cart::destroy(null)` khi session rỗng: Eloquent `destroy(null)` → `whereIn('id', [])` → không làm gì (an toàn).
- `delete = false` → chỉ xóa session, cart còn nguyên.

### 5.7 `associate(CartContract $cart, Authenticatable $user, $policy): void`

`$this->use($cart->associate($user, $policy))` — associate qua model rồi ghi session.

### 5.8 `estimateShippingUsing(array $meta): self` / `getShippingEstimateMeta(): array`

Lưu/đọc `shipping_estimate_meta` trong session.

### 5.9 `estimateShipping(): void`

```php
if (! $this->cart?->exists) return;
$this->cart->calculate();                                       // cần subTotal cho shipping driver
$this->cart->getEstimatedShipping($this->getShippingEstimateMeta(), setOverride: true);
$this->cart->calculate(force: true);                            // tính lại với override
```
Comment trong code: một số driver cần sub-total trước khi estimate; nếu driver tự calculate sẽ gây vòng lặp vô hạn → nên calculate trước.

### 5.10 `getSessionKey(): string` → `config('lunar.cart_session.session_key')` (`'lunar_cart'`).

### 5.11 `setChannel(ChannelContract $channel): void`

```php
$this->channel = $channel;
if ($this->current() && $this->current()->channel_id != $channel->id) {
    $this->cart->update(['channel_id' => $channel->id]);
}
```
- Gọi `current()` (có thể tạo cart nếu `auto_create = true`).
- **Không** recalculate sau khi đổi channel → giá/discount/availability có thể còn theo channel cũ cho đến lần calculate tiếp theo.

### 5.12 `setCurrency(CurrencyContract $currency): void`

```php
$this->currency = $currency;
if ($this->current() && $this->current()->currency_id != $currency->id) {
    $this->cart->update(['currency_id' => $currency->id]);
    $this->cart->unsetRelation('currency');   // bắt buộc: lines.cart.currency đã load
    $this->cart->unsetRelation('lines');
}
```
- Comment trong code: lines mang bản copy cart riêng (qua `lines.cart.currency` eager load); nếu không unset, lần calculate sau vẫn định giá theo currency cũ.
- Không recalculate ngay; test `CartSessionSetCurrencyTest` chứng minh `calculate()` sau đó phải reprice đúng.

### 5.13 `getCurrency(): CurrencyContract` / `getChannel(): ChannelContract`

`$this->currency?->exists ? $this->currency : Currency::getDefault()` (tương tự channel).

### 5.14 `getShippingOptions(): Collection`

`ShippingManifest::getOptions($this->current())`.
> **Rủi ro**: `current()` có thể trả `null` (khi `auto_create = false` và chưa có cart) → `getOptions(Cart $cart)` nhận `null` → `TypeError`. Storefront phải đảm bảo có cart trước khi gọi.

### 5.15 `createOrder(bool $forget = true): Order`

```php
$order = $this->manager()->createOrder(allowMultipleOrders: $this->allowsMultipleOrdersPerCart());
if ($forget) { $this->forget(); }
return $order;
```
- `manager()` đảm bảo cart tồn tại.
- `forget()` mặc định **soft delete** cart → cart của order bị `deleted_at`, nhưng `orders.cart_id` vẫn giữ (FK nullOnDelete chỉ khi hard delete).
- `forget: false` giữ cart trong session (dùng cho flow "đặt lại đơn" / multi-step).

### 5.16 `allowsMultipleOrdersPerCart(): bool`

`config('lunar.cart_session.allow_multiple_orders_per_cart', false)`.

### 5.17 `__call($method, $args)` — proxy

```php
if (! $this->cart?->exists) {
    $this->fetchOrCreate(create: true, calculate: false);
}
return $this->cart->{$method}(...$args);
```
→ `CartSession::add($variant, 2)` tự tạo cart (không calculate trước) rồi gọi `Cart::add`. Cho phép dùng facade như cart object.

### 5.18 `createNewCart(): CartContract` (protected)

```php
$user = $this->authManager->user();
$cart = Cart::create([
    'currency_id' => $this->getCurrency()->id,
    'channel_id'  => $this->getChannel()->id,
    'user_id'     => optional($user)->id,
    'customer_id' => optional($user)->latestCustomer()?->id,
]);
return $this->use($cart);
```
- `user_id`/`customer_id` = null với guest.
- `tax_zone_id`, `meta`, `coupon_code` không set.

### 5.19 StorefrontSessionManager

**File**: `src/Managers/StorefrontSessionManager.php`. Singleton `StorefrontSessionInterface`. Khác với CartSession: quản lý **ngữ cảnh storefront** (channel, currency, customer group, customer) và **khởi tạo ngay trong constructor**.

| Method | Hành vi |
|---|---|
| `__construct` | `initChannel()`, `initCustomerGroups()`, `initCurrency()`, `initCustomer()` |
| `getChannel()` / `setChannel()` | session key `lunar_storefront_channel` lưu **handle** |
| `getCustomerGroups()` / `setCustomerGroups()` | session key `lunar_storefront_customer_groups` lưu **mảng handle** |
| `setCustomerGroup($g)` | = `setCustomerGroups(new Collection([$g]))` |
| `resetCustomerGroups()` | forget session key + collection rỗng |
| `getCurrency()` / `setCurrency()` | session key `lunar_storefront_currency` lưu **code** |
| `getCustomer()` / `setCustomer()` | session key `lunar_storefront_customer` lưu **id**; nếu user đã login và customer không thuộc user → throw `CustomerNotBelongsToUserException` |
| `initChannel()` | session handle → `Channel::where('handle')->firstOrFail()`; nếu không có → `Channel::getDefault()` |
| `initCustomerGroups()` | session handles → `whereIn('handle')`; nếu không có → `CustomerGroup::getDefault()` |
| `initCurrency()` | session code → `where('code')->firstOrFail()`; nếu không có → `Currency::getDefault()` |
| `initCustomer()` | session id → `findOrFail()`; nếu không có + user login → `user->latestCustomer()` |
| `forget()` | forget 4 session keys |
| `getSessionKey()` | `'lunar_storefront'` (hardcode) |

> StorefrontSessionManager **không** tự động đồng bộ sang Cart. Storefront phải gọi `CartSession::setChannel()/setCurrency()` để cart dùng channel/currency mới. Đây là điểm dễ sai khi rebuild.

---

## 6. Cart actions (12 files, `src/Actions/Carts/`)

Tất cả action (trừ `CalculateLine`, `CalculateLineSubtotal`, `GenerateFingerprint`, `MergeCart`) kế thừa `AbstractAction`:
```php
abstract class AbstractAction {
    protected mixed $passThrough = null;
    public static function make();
    public static function run(...$arguments);
    public function then(Closure $callback) { return $callback($this->passThrough); }
}
```
→ `execute()` trả `$this`, sau đó `->then(fn($x) => ...)` nhận `$this->passThrough`.

### 6.1 `AddOrUpdatePurchasable` — `add_to_cart`

```php
public function execute(CartContract $cart, Purchasable $purchasable, int $quantity = 1, array $meta = []): self
{
    throw_if(! $quantity, InvalidCartLineQuantityException::class);      // quantity == 0 → throw (message rỗng)
    $existing = app(config('lunar.cart.actions.get_existing_cart_line', GetExistingCartLine::class))
        ->execute(cart: $cart, purchasable: $purchasable, meta: $meta);
    if ($existing) {
        $existing->update(['quantity' => $existing->quantity + $quantity]);   // CỘNG DỒN
        return $this;
    }
    $cart->lines()->create([
        'purchasable_id'   => $purchasable->id,
        'purchasable_type' => $purchasable->getMorphClass(),
        'quantity'         => $quantity,
        'meta'             => $meta,
    ]);
    return $this;
}
```
- **Merge rule**: cùng `purchasable_type` + `purchasable_id` + **meta giống hệt** → cộng quantity. Khác meta → tạo line mới.
- `! $quantity`: chỉ chặn `0` (và `null`), **không** chặn số âm. Số âm bị chặn bởi validator `CartLineQuantity` (quantity < 1) chạy trước action.
- Override key: `lunar.cart.actions.add_to_cart`, `lunar.cart.actions.get_existing_cart_line`.

### 6.2 `GetExistingCartLine`

```php
$lines = $cart->lines()->wherePurchasableType($purchasable->getMorphClass())
                       ->wherePurchasableId($purchasable->id)->get();
return $lines->first(function ($line) use ($meta) {
    $diff = Arr::diff($line->meta, $meta);       // TreeWalker JSON diff
    return empty($diff->new) && empty($diff->edited) && empty($diff->removed);
});
```
- `Arr::diff` dùng `TreeWalker([])->getDiff($source, $incoming)` → JSON decode → object `{new, edited, removed}`.
- So sánh **cấu trúc JSON**, không so sánh thứ tự key.
- Override key: `lunar.cart.actions.get_existing_cart_line`.

### 6.3 `UpdateCartLine` — `update_cart_line`

```php
public function execute(int $cartLineId, int $quantity, $meta = null): self
{
    DB::transaction(function () use (...) {
        $data = ['quantity' => $quantity];
        if ($meta) {
            if (is_object($meta)) $meta = (array) $meta;
            $data['meta'] = $meta;
        }
        CartLine::whereId($cartLineId)->update($data);
    });
    return $this;
}
```
- **Không nhận `$cart`** → không kiểm tra line thuộc cart nào (khác `RemovePurchasable`). Bảo vệ phụ thuộc validator `update_cart_line` (mặc định không kiểm tra ownership).
- `$meta` falsy (`null`, `[]`, `''`) → **không** update meta (giữ nguyên).
- `$meta` là object → cast sang array.
- Dùng query builder `update()` → **không** fire model events, không touch `updated_at`? (`update()` trên builder vẫn set `updated_at` vì Eloquent Builder thêm timestamps).
- Override key: `lunar.cart.actions.update_cart_line`.

### 6.4 `RemovePurchasable` — `remove_from_cart`

```php
DB::transaction(function () {
    $line = $cart->lines()->whereId($cartLineId)->first();
    if (! $line) {
        throw new CartLineIdMismatchException(__('lunar::exceptions.cart_line_id_mismatch'));
    }
    $line->delete();     // hard delete
});
```
- **Có** kiểm tra ownership (query qua `$cart->lines()`).
- Message: `'This cart line does not belong to this cart'`.
- Override key: `lunar.cart.actions.remove_from_cart`.

### 6.5 `AddAddress` — `add_address`

```php
protected $fillableAttributes = [
    'country_id','title','first_name','last_name','company_name','tax_identifier',
    'line_one','line_two','line_three','city','state','postcode',
    'delivery_instructions','contact_email','contact_phone','meta',
];

$cart->addresses()->whereType($type)->delete();          // XÓA HẾT address cùng type
if (is_array($address))       $cartAddress = new CartAddress($address);
if ($address instanceof Addressable) $cartAddress = new CartAddress($address->only($this->fillableAttributes));
$cartAddress->type = $type;                              // force type
$cartAddress->cart_id = $cart->id;
$cartAddress->save();
```
- **Replace semantics**: mỗi cart chỉ có tối đa 1 shipping + 1 billing. Thêm mới = xóa cũ.
- Array đầu vào được mass-assign trực tiếp (`new CartAddress($address)`) → **có thể** set `cart_id`, `type`, `shipping_option` từ array (nhưng `type` bị override, `cart_id` bị override).
- `Addressable` path chỉ lấy 16 field → **không** copy `shipping_option` từ Address gốc (đúng: option là của cart).
- `shipping_option` **không** bị reset khi thay shipping address → nếu address cũ có option, address mới mất option (vì tạo record mới) → shipping option phải set lại.
- Override key: `lunar.cart.actions.add_address`.

### 6.6 `SetShippingOption` — `set_shipping_option`

```php
$cart->shippingAddress->shippingOption = $shippingOption;      // runtime
$cart->shippingAddress->update(['shipping_option' => $shippingOption->getIdentifier()]);
```
- Chỉ lưu **identifier** vào DB; object option được resolve lại từ `ShippingManifest` mỗi lần calculate.
- Nếu `shippingAddress` = null → `Error: Attempt to read property on null` (validator `ShippingOptionValidator` chặn trước).
- Override key: `lunar.cart.actions.set_shipping_option`.

### 6.7 `CreateOrder` — `order_create`

```php
final class CreateOrder extends AbstractAction
{
    public function execute(CartContract $cart, bool $allowMultipleOrders = false, ?int $orderIdToUpdate = null): self
    {
        $this->passThrough = DB::transaction(function () use (...) {
            $order = $cart->draftOrder($orderIdToUpdate)->first() ?: App::make(OrderContract::class);
            $alreadyConsumed = $cart->consumedDiscountIds();          // đọc TRƯỚC pipeline

            if ($cart->hasCompletedOrders() && ! $allowMultipleOrders) {
                throw new DisallowMultipleCartOrdersException;
            }

            $order->fill(['cart_id' => $cart->id, 'fingerprint' => $cart->fingerprint()]);

            $order = app(Pipeline::class)->send($order)
                ->through(config('lunar.orders.pipelines.creation', []))
                ->thenReturn(fn ($order) => $order);

            $cart->discounts?->each(function ($discount) use ($cart, $alreadyConsumed) {
                if ($alreadyConsumed->contains($discount->discount->id)) return;
                $discount->markAsUsed($cart)->discount->save();
            });

            $cart->forgetConsumedDiscountIds();
            $cart->save();
            MarkAsNewCustomer::dispatch($order->id);
            $order->refresh();
            return $order;
        });
        return $this;
    }
}
```
Chi tiết:
- `$cart->draftOrder($orderIdToUpdate)->first()`: tìm draft order (placed_at null) của cart, optional lọc theo id. Nếu có → **update** order đó (idempotent retry). Nếu không → `App::make(OrderContract::class)` (instance mới, chưa save).
- `$alreadyConsumed` đọc trước pipeline vì `MapDiscountBreakdown` ghi lại `discount_breakdown` → sau đó mọi discount sẽ trông như "đã dùng".
- Guard `hasCompletedOrders()` **bên trong** transaction (chống race phần nào).
- `markAsUsed($cart)` (trong `AbstractDiscountType`): `discount.uses += 1`; nếu `cart.user` → `discount.users()->attach($user)`.
- `MarkAsNewCustomer::dispatch($order->id)` — queued job (`ShouldQueue`, `$tries = 1`): nếu billing address có `contact_email` và **không** có order trước đó cùng email với `placed_at` sớm hơn → `order.new_customer = true`.
- Override key: `lunar.cart.actions.order_create`.

### 6.8 `MergeCart`

```php
public function execute(CartContract $target, Cart $source)
{
    if ($target->id == $source->id) return $target;
    DB::transaction(function () use ($target, $source) {
        $source->lines->map(function ($line) use ($target) {
            return [
                'target' => $target->lines->first(fn ($targetLine) =>
                    $targetLine->purchasable_id == $line->purchasable_id &&
                    json_encode($targetLine->meta) == json_encode($line->meta)),
                'source' => $line,
            ];
        })->each(function ($lines) use ($target) {
            if (empty($lines['target'])) {
                $target->lines()->create([... quantity = source.quantity, meta = source.meta]);
                return;
            }
            $newMeta = $lines['target']->meta
                ? array_merge((array) $lines['target']->meta, (array) $lines['source']->meta)
                : $lines['source']->meta;
            $lines['target']->update([
                'quantity' => $lines['target']->quantity + $lines['source']->quantity,
                'meta' => $newMeta,
            ]);
        });
        if ($source->user_id) { $target->update(['user_id' => $source->user_id]); }
        $source->update(['merged_id' => $target->id]);
    });
    return $target;
}
```
Điểm quan trọng:
- **Match rule khác `GetExistingCartLine`**: chỉ so `purchasable_id` + `json_encode(meta)` **nguyên chuỗi** (không so `purchasable_type`, không dùng TreeWalker diff). `json_encode` phụ thuộc **thứ tự key** → meta cùng nội dung khác thứ tự sẽ **không** merge.
- Line mới được copy `purchasable_type` từ source.
- Khi merge: `meta` = `array_merge(target.meta, source.meta)` (source thắng key trùng).
- **Không** merge: addresses, shipping option, coupon_code, currency, tax zone, channel, discount.
- `target.user_id` bị ghi đè bởi `source.user_id` nếu source có.
- Source giữ nguyên lines (không xoá) + `merged_id = target.id` → source trở thành "cart đã merge" (bị `unmerged()` loại).
- Không dispatch event.

### 6.9 `GenerateFingerprint`

```php
$value = $cart->lines->reduce(function (?string $carry, CartLineContract $line) {
    return $carry . $line->purchasable_type . $line->purchasable_id . $line->quantity . $line->subTotal;
});
$value .= $cart->user_id . $cart->currency_id . $cart->coupon_code;
return sha1($value);
```
- `$line->subTotal` là `Price` object → string concat gọi `__toString()` trả `value` (int).
- Không có separator giữa các thành phần → **nguy cơ collision** (VD line `(type=1,id=23,qty=4)` vs `(type=1,id=2,qty=34)`).
- Không bao gồm: shipping option, addresses, tax zone, channel, meta, discounts, quantity_increment.
- `subTotal` null (chưa calculate) → concat null = '' → fingerprint khác.
- Override key: `lunar.cart.fingerprint_generator`.

### 6.10 `CalculateLine` (KHÔNG dùng trong pipeline mặc định)

```php
public function execute(CartLineContract $cartLine, Collection $customerGroups,
                        ?Addressable $shippingAddress = null, ?Addressable $billingAddress = null)
{
    $purchasable = $cartLine->purchasable;
    $cart = $cartLine->cart;
    $unitQuantity = $purchasable->getUnitQuantity();

    $cartLine = app(CalculateLineSubtotal::class)->execute($cartLine, $customerGroups);

    if (! $cartLine->discountTotal) $cartLine->discountTotal = new Price(0, $cart->currency, $unitQuantity);

    $subTotal = $cartLine->subTotal->value - $cartLine->discountTotal->value;

    $taxBreakDown = Taxes::setShippingAddress($shippingAddress)->setBillingAddress($billingAddress)
        ->setCurrency($cart->currency)->setPurchasable($purchasable)->setCartLine($cartLine)
        ->getBreakdown($subTotal);

    $taxTotal = $taxBreakDown->amounts->sum('price.value');

    $cartLine->taxBreakdown = $taxBreakDown;
    $cartLine->taxAmount = new Price($taxTotal, $cart->currency, $unitQuantity);
    $cartLine->total = new Price($subTotal + $taxTotal, $cart->currency, $unitQuantity);
    return $cartLine;
}
```
- Đây là **legacy path**: grep toàn repo cho thấy `CalculateLine` **không được tham chiếu** ở đâu (không có trong config pipeline). Giữ lại như extension point.
- Không xử lý `prices_inc_tax()` (khác `CalculateTax`).

### 6.11 `CalculateLineSubtotal` (được `CalculateLine` gọi; cũng không nằm trong pipeline mặc định)

```php
$priceInclTax = $cartLine->unitPriceInclTax;

if (! ($price = $cartLine->unitPrice) instanceof Price) {
    $priceResponse = Pricing::currency($cart->currency)->qty($cartLine->quantity)
        ->currency($cart->currency)->customerGroups($customerGroups)->for($purchasable)->get();
    $price = new Price($priceResponse->matched->price->value, $cart->currency, $purchasable->getUnitQuantity());
    $priceInclTax = new Price($priceResponse->matched->priceIncTax($cart->taxZone)->value, $cart->currency, $purchasable->getUnitQuantity());
}

$unitPrice = (int) round((($price->decimal / $purchasable->getUnitQuantity()) * $cart->currency->factor), $cart->currency->decimal_places);
$unitPriceInclTax = (int) round((($priceInclTax->decimal / $purchasable->getUnitQuantity()) * $cart->currency->factor), $cart->currency->decimal_places);

$cartLine->subTotal = new Price($unitPrice * $cartLine->quantity, $cart->currency, $unitQuantity);
$cartLine->unitPrice = new Price($unitPrice, $cart->currency, $unitQuantity);
$cartLine->unitPriceInclTax = new Price($unitPriceInclTax, $cart->currency, $unitQuantity);

$pipeline = app(Pipeline::class)->through($this->getModifiers()->toArray());
return $pipeline->send($cartLine)->via('subtotalled')->thenReturn();
```
- **Khác `CalculateLines`**: `subTotal = unitPrice * quantity` (không chia `unitQuantity` lần nữa), và chạy `CartLineModifiers` với method `subtotalled`.
- Nếu `unitPrice` đã được set (VD bởi modifier) → **không** gọi PricingManager, chỉ dùng `unitPriceInclTax` hiện có (có thể null → lỗi).
- `getModifiers()` = `app(CartLineModifiers::class)->getModifiers()`.

### 6.12 `AssociateUser` (file thứ 12)

```php
public function execute(CartContract $cart, LunarUser $user, $policy = 'merge'): self
{
    if ($policy == 'merge') {
        $userCart = Cart::whereUserId($user->getKey())->active()->unMerged()->latest()->first();
        if ($userCart) app(MergeCart::class)->execute($cart, $userCart);   // target = cart hiện tại
    }
    if ($policy == 'override') {
        $userCart = Cart::whereUserId($user->getKey())->active()->unMerged()->latest()->first();
        if ($userCart && $userCart->id != $cart->id) {
            $userCart->update(['merged_id' => $userCart->id]);   // self-merge marker
        }
    }
    $cart->update([
        'user_id' => $user->getKey(),
        'customer_id' => $user->latestCustomer()?->getKey(),
    ]);
    return $this;
}
```
- `merge`: cart hiện tại (guest) **nhận** lines từ cart cũ của user; cart cũ bị đánh `merged_id = cart hiện tại`.
- `override`: cart cũ của user bị "vô hiệu hóa" bằng `merged_id = chính nó` (self-reference) → bị `unmerged()` loại, và **không** merge lines. Cart hiện tại (guest) được giữ nguyên và gán user.
- Policy khác (`'merge'`/`'override'`) → không làm gì với cart cũ, chỉ gán user.
- Luôn ghi đè `customer_id` = `user->latestCustomer()` (có thể null).
- Override key: `lunar.cart.actions.associate_user`.

---

## 7. Cart pipelines

**Config** `lunar.cart.pipelines.cart` (config/cart.php:66):
```
CalculateLines → ApplyShipping → CalculateShippingSubTotal → ApplyDiscounts → CalculateTax → Calculate
```
Mọi class implement `handle(CartContract $cart, Closure $next): mixed`, gọi `$next($cart)` ở cuối. Thứ tự quan trọng: mỗi bước ghi các property mà bước sau đọc.

### 7.1 `CalculateLines` (`src/Pipelines/Cart/CalculateLines.php`)

```php
foreach ($cart->lines as $line) {
    $cartLine = app(Pipeline::class)->send($line)
        ->through(config('lunar.cart.pipelines.cart_lines', []))     // GetUnitPrice
        ->thenReturn(function ($cartLine) { $cartLine->cacheProperties(); return $cartLine; });

    $unitPrice = $cartLine->unitPrice->unitDecimal(false) * $cart->currency->factor;
    $subTotal  = (int) round($unitPrice * $cartLine->quantity, $cart->currency->decimal_places);

    $cartLine->subTotal            = new Price($subTotal, $cart->currency, 1);
    $cartLine->taxAmount           = new Price(0, $cart->currency, 1);
    $cartLine->total               = new Price($subTotal, $cart->currency, 1);
    $cartLine->subTotalDiscounted  = new Price($subTotal, $cart->currency, 1);
    $cartLine->discountTotal       = new Price(0, $cart->currency, 1);
}
```

**Công thức chính xác**:
```
unitDecimal(false) = unitPrice.value / currency.factor / unitQuantity
unitPriceScaled    = unitDecimal * currency.factor = unitPrice.value / unitQuantity
subTotal           = (int) round(unitPriceScaled * quantity, decimal_places)
```
Vì `unitPrice.value` đã ở minor units, `round(x, decimal_places)` với `decimal_places = 2` chỉ làm tròn phần thập phân của minor unit, sau đó `(int)` **cắt** phần đó → thực chất là **truncate** `unitPrice.value / unitQuantity * quantity`.

Ví dụ (từ test `CartTest::can calculate the cart`): variant `unit_quantity = 100`, price = 158 (minor units), quantity = 2
```
unitDecimal = 158 / 100 / 100 = 0.0158
unitPriceScaled = 0.0158 * 100 = 1.58
subTotal = (int) round(1.58 * 2, 2) = (int) round(3.16, 2) = (int) 3.16 = 3
```
→ `line.subTotal = 3` (không phải 316). Đây là **hành vi thực tế** — mất độ chính xác với `unit_quantity > 1`. Khi rebuild nên quyết định: giữ nguyên (bug-compatible) hay sửa thành `round(unitPrice.value * quantity / unitQuantity)`.

**Những gì bị mutate**: `line.subTotal`, `line.taxAmount`, `line.total`, `line.subTotalDiscounted`, `line.discountTotal` (tất cả reset mỗi lần calculate). `line.unitPrice`/`unitPriceInclTax` do pipeline con set.

**Quan trọng**: `->thenReturn(closure)` — Laravel `Pipeline::thenReturn()` **không nhận tham số** (`return $this->then(fn($passable) => $passable)`), nên closure `cacheProperties()` **không bao giờ chạy**. Hệ quả: cart line properties **không** được cache vào Blink; chỉ cart-level được cache (ở `Cart::calculate()`).

### 7.2 `ApplyShipping`

```php
$shippingBreakdown = new ShippingBreakdown;
$shippingOption = $cart->shippingOptionOverride ?: ShippingManifest::getShippingOption($cart);

if ($shippingOption) {
    $shippingBreakdown->items->put($shippingOption->getIdentifier(), new ShippingBreakdownItem(
        name: $shippingOption->getName(),
        identifier: $shippingOption->getIdentifier(),
        price: $shippingOption->price,
    ));

    if ($cart->shippingAddress && ! $cart->shippingBreakdown) {     // chỉ lần tính đầu
        $cart->shippingAddress->shippingTotal    = new Price($shippingOption->price->value, $cart->currency, 1);
        $cart->shippingAddress->shippingSubTotal = new Price($shippingOption->price->value, $cart->currency, 1);
    }
}
$cart->shippingBreakdown = $shippingBreakdown;
```
- `shippingBreakdown.items` là Collection keyed by identifier (chỉ 1 item trong core, nhưng cấu trúc cho phép nhiều).
- `ShippingManifest::getShippingOption($cart)` trả `null` nếu `cart.shippingAddress.shipping_option` rỗng.
- Không set `cart.shippingSubTotal`/`shippingTotal` — việc đó ở bước sau.
- `! $cart->shippingBreakdown` = "chưa từng tính" (vì `refresh()` reset về null).

### 7.3 `CalculateShippingSubTotal`

```php
$cart->shippingSubTotal = new Price(
    $cart->shippingBreakdown?->items->sum('price.value') ?? 0,
    $cart->currency,
    1,
);
```
- Đặt sau `ApplyShipping` để pipeline custom chèn giữa có thể sửa `shippingBreakdown` và subTotal tự tính lại.
- Không có shipping → `Price(0)`.

### 7.4 `ApplyDiscounts`

```php
$cart->discounts = collect([]);
$cart->discountBreakdown = collect([]);
Discounts::apply($cart);
```
- Reset 2 collection rồi để `DiscountManager::apply()` chạy các discount type.
- `DiscountManager::apply()` (trong domain Discount, tóm tắt): lấy discount `active()->usable($cart->consumedDiscountIds())->channel()->customerGroup()->...->orderBy('priority','desc')->orderBy('id')`, mỗi discount gọi `$discount->getType()->apply($cart)`; nếu discount đã applied và `stop = true` → break.
- Discount types mutate: `line.discountTotal`, `line.subTotalDiscounted`, push vào `cart.discounts` (AbstractDiscountType), `cart.discountBreakdown` (DiscountBreakdown), `cart.freeItems`, `cart.promotions`.
- **Không** mutate `cart.discountTotal` (việc đó ở `Calculate`).

### 7.5 `CalculateTax`

```php
$taxBreakDownAmounts = collect();

foreach ($cart->lines as $cartLine) {
    $subTotal = $cartLine->subTotal?->value;
    $unitQuantity = $cartLine->purchasable->getUnitQuantity();

    if (! is_null($cartLine->subTotalDiscounted?->value)) {
        $subTotal = $cartLine->subTotalDiscounted?->value;        // LUÔN dùng discounted
    }

    $taxBreakDownResult = Taxes::setShippingAddress($cart->shippingAddress)
        ->setBillingAddress($cart->billingAddress)
        ->setCurrency($cart->currency)
        ->setPurchasable($cartLine->purchasable)
        ->setCartLine($cartLine)
        ->setTaxZone($cart->taxZone)
        ->getBreakdown($subTotal);

    $taxBreakDownAmounts = $taxBreakDownAmounts->merge($taxBreakDownResult->amounts);
    $taxTotal = $taxBreakDownResult->amounts->sum('price.value');

    $cartLine->taxBreakdown = $taxBreakDownResult;
    $cart->taxTotal = new Price($taxTotal, $cart->currency, 1);       // tạm, ghi đè mỗi vòng
    $cartLine->taxAmount = new Price($taxTotal, $cart->currency, $unitQuantity);

    if (prices_inc_tax()) {
        $cartLine->total = new Price($subTotal, $cart->currency, $unitQuantity);
    } else {
        $cartLine->total = new Price($subTotal + $taxTotal, $cart->currency, $unitQuantity);
    }
}

$taxBreakDown = new TaxBreakdown($taxBreakDownAmounts);
$taxTotal = $cart->lines->sum('taxAmount.value');
$taxBreakDownAmounts = $taxBreakDown->amounts->filter()->flatten();

$shippingOption = $cart->shippingOptionOverride ?: ShippingManifest::getShippingOption($cart);

if ($shippingOption) {
    $shippingSubTotal = $cart->shippingBreakdown->items->sum('price.value');

    $shippingTax = Taxes::setShippingAddress($cart->shippingAddress)
        ->setCurrency($cart->currency)
        ->setPurchasable($shippingOption)
        ->setTaxZone($cart->taxZone)
        ->getBreakdown($shippingSubTotal);

    $shippingTaxTotal = new Price($shippingTax->amounts->sum('price.value'), $cart->currency, 1);
    $cart->shippingTaxTotal = $shippingTaxTotal;
    $taxTotal += $shippingTaxTotal?->value;

    $taxBreakDownAmounts = $taxBreakDownAmounts->merge($shippingTax->amounts);

    $shippingTotal = $shippingSubTotal;
    if (! prices_inc_tax()) { $shippingTotal += $shippingTaxTotal?->value; }
    $shippingTotal = new Price($shippingTotal, $cart->currency, 1);
    $cart->shippingTotal = $shippingTotal;

    if ($cart->shippingAddress && ! $cart->shippingOptionOverride) {
        $cart->shippingAddress->taxBreakdown     = $shippingTax;
        $cart->shippingAddress->shippingTaxTotal = $shippingTaxTotal;
        $cart->shippingAddress->shippingTotal    = $shippingTotal;
    }
}

$cart->taxTotal = new Price($taxTotal, $cart->currency, 1);

$cart->taxBreakdown = new TaxBreakdown(
    $taxBreakDownAmounts->groupBy('identifier')->map(function ($amounts) use ($cart) {
        return new TaxBreakdownAmount(
            price: new Price($amounts->sum('price.value'), $cart->currency, 1),
            percentage: $amounts->first()->percentage,
            description: $amounts->first()->description,
            identifier: $amounts->first()->identifier
        );
    })
);
```

**Công thức**:
```
line.taxAmount     = Σ taxAmounts(taxZone, taxClass(purchasable), line.subTotalDiscounted)
line.total         = line.subTotalDiscounted                        nếu prices_inc_tax
                   = line.subTotalDiscounted + line.taxAmount       nếu không
shippingTaxTotal   = Σ taxAmounts(taxZone, taxClass(shippingOption), shippingSubTotal)
shippingTotal      = shippingSubTotal                               nếu prices_inc_tax
                   = shippingSubTotal + shippingTaxTotal            nếu không
cart.taxTotal      = Σ line.taxAmount + shippingTaxTotal
cart.taxBreakdown  = group by tax identifier: Σ price, percentage/description/identifier của phần tử đầu
```
**Lưu ý**:
- `$cart->taxTotal` bị ghi đè trong vòng lặp line (giá trị cuối cùng = tax của line cuối) rồi mới được set đúng sau vòng lặp. Nếu code custom đọc `taxTotal` bên trong vòng lặp sẽ sai.
- Shipping tax **không** set `billingAddress`, **không** set `cartLine`.
- Khi có `shippingOptionOverride` → **không** ghi tax breakdown vào shipping address (vì đó chỉ là estimate, chưa phải option thật).
- `taxBreakdown` gộp cả line + shipping theo `identifier` (`tax_rate_{taxRateId}`).

### 7.6 `Calculate`

```php
$discountTotal = $cart->lines->sum('discountTotal.value');
$subTotal      = $cart->lines->sum('subTotal.value');
$total         = $cart->lines->sum('total.value') + $cart->shippingTotal?->value;

$subTotalDiscounted = $cart->lines->sum(function ($line) {
    return $line->subTotalDiscounted ? $line->subTotalDiscounted->value : $line->subTotal->value;
});

$cart->subTotal           = new Price($subTotal, $cart->currency, 1);
$cart->subTotalDiscounted = new Price($subTotalDiscounted, $cart->currency, 1);
$cart->discountTotal      = new Price($discountTotal, $cart->currency, 1);
$cart->total              = new Price($total, $cart->currency, 1);
```

**Công thức chốt**:
```
cart.subTotal           = Σ line.subTotal.value
cart.subTotalDiscounted = Σ (line.subTotalDiscounted ?? line.subTotal).value
cart.discountTotal      = Σ line.discountTotal.value
cart.total              = Σ line.total.value + cart.shippingTotal.value (0 nếu null)
```
- `cart.total` **đã bao gồm** shipping và tax (vì `line.total` gồm tax, `shippingTotal` gồm tax nếu chưa inclusive).
- Không trừ `discountTotal` lần nữa (discount đã nằm trong `line.total`).
- `unitQty` của 4 Price cart-level = `1`.

### 7.7 Ví dụ số (từ test `CartTest::can calculate shipping`)

Giả thiết: 1 line price 100, tax 20%, shipping option 500, tax 20%, `prices_inc_tax = false`:
```
line.subTotal = 100, line.taxAmount = 20, line.total = 120
shippingSubTotal = 500, shippingTaxTotal = 100, shippingTotal = 600
cart.subTotal = 100
cart.taxTotal = 20 + 100 = 120
cart.total = 120 + 600 = 720
```
Với `prices_inc_tax = true` (cùng dữ liệu):
```
line.subTotal = 100, line.taxAmount = 20 (tách từ giá), line.total = 100
shippingSubTotal = 500, shippingTaxTotal = 83 (500 - 500/1.2 = 83.33 → 83), shippingTotal = 500
cart.total = 100 + 500 = 600
```
(Test khẳng định đúng các số này.)

---

## 8. Cart line pipeline

**Config** `lunar.cart.pipelines.cart_lines` = `[GetUnitPrice::class]`.

### 8.1 `GetUnitPrice` (`src/Pipelines/CartLine/GetUnitPrice.php`)

```php
$purchasable = $cartLine->purchasable;
$cart = $cartLine->cart;

if ($customer = $cart->customer) {
    $customerGroups = $customer->customerGroups;
} else {
    $customerGroups = $cart->user?->customers->pluck('customerGroups')->flatten();
}

$currency = Blink::once('currency_'.$cart->currency_id, fn () => $cart->currency);

$priceResponse = Pricing::currency($currency)
    ->qty($cartLine->quantity)
    ->currency($cart->currency)
    ->customerGroups($customerGroups)
    ->for($purchasable)
    ->get();

$cartLine->unitPrice = new Price(
    $priceResponse->matched->price->value,
    $cart->currency,
    $purchasable->getUnitQuantity()
);

$cartLine->unitPriceInclTax = new Price(
    $priceResponse->matched->priceIncTax($cart->taxZone)->value,
    $cart->currency,
    $purchasable->getUnitQuantity()
);

return $next($cartLine);
```

Chi tiết:
- **Customer groups resolution**: ưu tiên `cart.customer.customerGroups`; nếu không có customer → flatten tất cả `customerGroups` của tất cả `customers` của `cart.user`; nếu không có cả hai → `null`/rỗng → `PricingManager` tự fallback `CustomerGroup::getDefault()`.
- **Currency** được memoize bằng Blink key `currency_{currency_id}` trong request (tránh N+1 khi load relation).
- `Pricing::qty($line.quantity)` → price break theo quantity của **line** (không phải tổng quantity của purchasable trong cart).
- `PricingManager::get()` có thể throw `MissingCurrencyPriceException` nếu purchasable không có giá cho currency.
- `unitPrice.value` là giá **per unit** (đã chia `unitQuantity` bởi PricingManager? — Không: `Price.value` = `matched.price.value` nguyên bản; `unitQty` được truyền vào Price để format. Việc chia `unitQuantity` xảy ra ở `CalculateLines` thông qua `unitDecimal()`).
- `priceIncTax($taxZone)` (Models/Price.php:101):
  - `prices_inc_tax()` true → trả `$this->price` (chính nó).
  - false → clone, `value = round(value * (1 + taxRate))`, trong đó `taxRate = Σ percentage của taxRateAmounts thuộc taxClass của priceable, giới hạn trong taxZone / 100`. `taxZone` = param (`cart.taxZone`, có thể null) → fallback `TaxZone::where('default',1)->first()`. Memoize Blink key `price_tax_rate_{taxClassId}_{zoneId|none}`.
- `unitPriceInclTax` **không** phải `unitPrice + tax` chính xác tuyệt đối (dùng rate tổng, không phân bổ từng amount).

### 8.2 `prices_inc_tax` handling — tổng hợp

| Nơi xử lý | Hành vi khi `true` | khi `false` |
|---|---|---|
| `GetUnitPrice` → `unitPriceInclTax` | = `unitPrice` | = `round(unitPrice * (1+rate))` |
| `CalculateTax` → `line.total` | = `subTotalDiscounted` | = `subTotalDiscounted + taxAmount` |
| `CalculateTax` → `shippingTotal` | = `shippingSubTotal` | = `shippingSubTotal + shippingTaxTotal` |
| `SystemTaxDriver::getBreakdown` | tách tax ra khỏi giá: `priceExTax = round(subTotal / (1 + Σpct))`; nếu zone = default zone → phân bổ từng amount, amount cuối = `subTotal - priceExTax - tally`; nếu khác default zone → `subTotal = priceExTax` rồi tính từng amount | `amount = round(subTotal * pct/100)` |

---

## 9. Validation

**Base**: `src/Validation/BaseValidator.php`
```php
abstract class BaseValidator {
    protected array $parameters;
    public function using(...$args): self { $this->parameters = $args; return $this; }
    public function fail($where, $reason): bool {
        $messages = new MessageBag(is_array($reason) ? $reason : [$where => $reason]);
        throw_if($messages->isNotEmpty(), CartException::class, $messages);
        return false;
    }
    public function pass(): bool { return true; }
    abstract public function validate(): bool;
}
```
- `using(...)` dùng **named arguments** ở call site (`using(cart: $this, purchasable: $p, quantity: $q, meta: $m)`) → PHP giữ tên key trong `$parameters`.
- `fail()` **luôn throw** `CartException` (trừ khi MessageBag rỗng).
- `CartException` (`Exceptions/Carts/CartException.php`) extends `LunarException`; constructor nhận `MessageBag`, message tóm tắt = message đầu tiên + `" (and N more errors)"` nếu nhiều; `errors()` trả MessageBag. Nếu message đầu không phải string → `'The cart action was invalid'`.

### 9.1 `CartLineQuantity` (`Validation/CartLine/CartLineQuantity.php`)

Chạy cho `add_to_cart` và `update_cart_line`. Params: `quantity`, `purchasable?`, `cartLineId?`, `cart?`.

```php
if ($cartLineId && ! $purchasable && $cart) {
    $purchasable = $cart->lines->first(fn ($l) => $l->id == $cartLineId)?->purchasable;
}
if ($quantity < 1)        fail('cart', __('lunar::exceptions.invalid_cart_line_quantity', ['quantity' => $quantity]));
if ($quantity > 1000000)  fail('cart', __('lunar::exceptions.maximum_cart_line_quantity', ['quantity' => 1000000]));
if ($purchasable && $quantity < $purchasable->min_quantity)
                          fail('cart', __('lunar::exceptions.minimum_quantity', ['quantity' => $purchasable->min_quantity]));
if ($purchasable && ($quantity % ($purchasable->quantity_increment ?? 1)) !== 0)
                          fail('cart', __('lunar::exceptions.quantity_increment', ['quantity' => $quantity, 'increment' => $purchasable->quantity_increment]));
return $this->pass();
```

| Rule | Ngưỡng | Message |
|---|---|---|
| Min quantity | `< 1` | `Expected quantity to be at least "1", ":quantity" found.` |
| Max quantity | `> 1_000_000` | `Quantity cannot exceed :quantity.` (hiển thị 1000000) |
| Purchasable min | `< purchasable.min_quantity` (default 1) | `You must add a minimum of :quantity items.` |
| Increment | `quantity % quantity_increment != 0` (default 1) | `Quantity :quantity must be in increments of :increment` |

**Lưu ý**:
- `min_quantity` / `quantity_increment` là **cột DB** trên `product_variants` (migration `2023_12_18_100000`), default 1, unsigned.
- Validator chỉ kiểm tra **quantity truyền vào**, không kiểm tra `existing.quantity + quantity` (add dồn có thể vượt max/min/increment).
- Với `update_cart_line`, `quantity` là **giá trị tuyệt đối mới** (không phải delta).

### 9.2 `CartLineStock` (`Validation/CartLine/CartLineStock.php`)

```php
if ($cartLineId && ! $purchasable && $cart) {
    $purchasable = $cart->lines->first(fn ($l) => $l->id == $cartLineId)?->purchasable;
}
return $purchasable->canBeFulfilledAtQuantity($quantity)
    ? $this->pass()
    : $this->fail('cart', 'Item is not available at this quantity.');
```
- Message **hardcode tiếng Anh**, không có trong lang file, không có placeholder.
- `ProductVariant::canBeFulfilledAtQuantity($q)`:
  - `purchasable == 'always'` → `true` (bỏ qua stock).
  - ngược lại → `$q <= getTotalInventory()`.
- `getTotalInventory()`: `purchasable == 'in_stock'` → `stock`; ngược lại → `stock + backorder`.
- **Không** kiểm tra stock đã bị chiếm bởi cart/order khác (không reserve).
- Nếu `$purchasable` null → `Error` (call on null). Xảy ra khi line trỏ purchasable đã hard-delete.

### 9.3 `CartLineAvailability` (`Validation/CartLine/CartLineAvailability.php`)

```php
$purchasable = params.purchasable ?? (params.cartLineId ? cart.lines.first(id)->purchasable : null);

if (! $purchasable instanceof Purchasable) return $this->pass();          // không có → pass

if (! $purchasable instanceof ProductVariantContract) {
    return $purchasable->isPurchasable() ? pass() : failForPurchasable($purchasable);
}

$channel = resolveChannel($cart);              // cart.channel_id ? Channel::find : Channel::getDefault()
$groups  = resolveCustomerGroups($cart);       // cart.customer.customerGroups (nếu not empty) ?? [CustomerGroup::getDefault()]

if (! $channel || $groups->isEmpty()) return $this->pass();                // không xác định được → pass

return isProductPurchasable($purchasable->product_id, $channel, $groups)
    ? pass()
    : failForPurchasable($purchasable);
```

`isProductPurchasable`:
```php
Product::query()->where('id', $productId)
    ->channel($channel)                        // scope: product thuộc channel (enabled)
    ->whereHas('customerGroups', function ($relation) use ($groups, $pivotTable, $now) {
        $relation->whereIn("{$pivotTable}.customer_group_id", $groups->pluck('id'))
            ->where("{$pivotTable}.enabled", true)
            ->where("{$pivotTable}.purchasable", true)                  // STRICT hơn scopeCustomerGroup
            ->where(fn ($q) => $q->whereNull("{$pivotTable}.starts_at")->orWhere("{$pivotTable}.starts_at", '<=', $now))
            ->where(fn ($q) => $q->whereNull("{$pivotTable}.ends_at")->orWhere("{$pivotTable}.ends_at", '>=', $now));
    })->exists();
```
- Comment trong code: rule ở đây **chặt hơn** `HasCustomerGroups::scopeCustomerGroup` (chỉ cần `enabled OR visible`); purchasability yêu cầu thêm `purchasable = true`.
- Message: `:identifier cannot be purchased in this channel or by your customer group`.
- `getIdentifier()` của ProductVariant = `sku` (hoặc id nếu không có sku — xem `ProductVariant::getIdentifier`).
- **Không** kiểm tra `isPurchasable()` (trashed/unpublished) cho ProductVariant — việc đó do `ValidateCartForOrderCreation` làm.

### 9.4 `ShippingOptionValidator` (`Validation/Cart/ShippingOptionValidator.php`)

```php
$cart = $this->parameters['cart'] ?? null;
if (! $cart)                  return $this->fail('cart', 'Unable to set shipping option on null');
if (! $cart->shippingAddress) return $this->fail('cart', 'No shipping address on cart');
return $this->pass();
```
- Chỉ 2 rule, message hardcode tiếng Anh.
- **Không** kiểm tra option có tồn tại trong manifest, có thuộc channel, có `collect`, hay price hợp lệ.

### 9.5 `ValidateCartForOrderCreation` (`Validation/Cart/ValidateCartForOrderCreation.php`)

Thứ tự kiểm tra (dừng ở lỗi đầu tiên):

| # | Điều kiện fail | Key | Message |
|---|---|---|---|
| 1 | `$cart->completedOrder` tồn tại | `cart` | `An order for this cart already exists` (`carts.order_exists`) |
| 2 | Có line mà `! $line->purchasable \|\| ! $line->purchasable->isPurchasable()` | `cart` | `A line in this cart is no longer available (:identifier)` — identifier = `purchasable->getIdentifier()` hoặc `#lineId`, nối bằng `, ` |
| 3 | `! $cart->billingAddress` | `cart` | `A billing address is required` (`carts.billing_missing`) |
| 4 | Billing address không pass rules | `cart` | MessageBag từ Laravel Validator (key `country_id`, `first_name`, ...) |
| 5 | `$cart->isShippable()` && `! $cart->getShippingOption()` | `cart` | `Missing Shipping Option` (`carts.shipping_option_missing`) |
| 6 | `isShippable()` && option `! collect` && `! $cart->shippingAddress` | `cart` | `A shipping address is required` (`carts.shipping_missing`) |
| 7 | Shipping address không pass rules | `cart` | MessageBag |

**Address rules** (áp cho cả billing & shipping):
```php
['country_id' => 'required', 'first_name' => 'required', 'line_one' => 'required',
 'city' => 'required', 'postcode' => 'required']
```
- `last_name`, `contact_email`, `contact_phone`, `state` **không** bắt buộc.
- Nếu option `collect = true` (khách tự đến lấy) → **không** cần shipping address, nhưng **vẫn** cần billing address.
- `isShippable()` = có ít nhất 1 line với `purchasable->isShippable() === true`.
- `getShippingOption()` gọi `ShippingManifest::getShippingOption($this->calculate())` → chạy cả pipeline (có thể đắt).

**Mâu thuẫn cần lưu ý khi rebuild**: `Cart::createOrder(allowMultipleOrders: true)` vẫn **fail** ở rule #1 (`completedOrder` tồn tại), vì validator chạy trước action và không nhận `$allowMultipleOrders`. Muốn cho phép nhiều order/cart phải override/remove `ValidateCartForOrderCreation` khỏi `lunar.cart.validators.order_create`.

### 9.6 Bảng tổng hợp validators theo action (config/cart.php:111)

| Action | Validators mặc định |
|---|---|
| `add_to_cart` | `CartLineQuantity`, `CartLineStock`, `CartLineAvailability` |
| `update_cart_line` | `CartLineQuantity`, `CartLineStock`, `CartLineAvailability` |
| `remove_from_cart` | `[]` |
| `add_address` | `[]` (không có key trong config → `config()` trả `[]` nhờ default param) |
| `set_shipping_option` | `ShippingOptionValidator` |
| `order_create` | `ValidateCartForOrderCreation` |

---

## 10. Fingerprint

### 10.1 Mục đích

Chống **price tampering**: client gửi lên fingerprint của cart tại thời điểm hiển thị/thanh toán; server so sánh với fingerprint hiện tại. Nếu giá/quantity/purchasable/coupon/user/currency đã đổi → mismatch → từ chối.

### 10.2 Algorithm (`Actions/Carts/GenerateFingerprint.php`)

```
value = ""
for each cart.lines (order by id):
    value += purchasable_type + purchasable_id + quantity + subTotal.value
value += user_id + currency_id + coupon_code
fingerprint = sha1(value)
```

### 10.3 `Cart::checkFingerprint(string $fingerprint): bool`

```php
return tap($fingerprint == $this->fingerprint(), function ($result) {
    throw_unless($result, FingerprintMismatchException::class);
});
```
- So sánh **string equality** (không dùng `hash_equals` → không constant-time).
- Throw `Lunar\Exceptions\FingerprintMismatchException` (extends `LunarException`, **không có message**).
- Trả `true` nếu khớp (không bao giờ trả `false` vì đã throw).

### 10.4 Nơi fingerprint được dùng

| Nơi | Cách dùng |
|---|---|
| `CreateOrder` action | `$order->fill(['fingerprint' => $cart->fingerprint()])` — lưu vào `orders.fingerprint` |
| `Cart::currentDraftOrder()` | `where('fingerprint', $this->fingerprint())` — tìm draft order khớp trạng thái |
| Storefront (ngoài core) | Gửi fingerprint trong form checkout, gọi `checkFingerprint()` trước khi `createOrder()` |

### 10.5 Hạn chế (quan trọng cho rebuild)

- Không có separator → **collision** khả thi.
- Không bao gồm: shipping option/price, addresses, tax zone, channel, meta, discount đã áp, `subTotalDiscounted`, `total`.
- `subTotal` là giá trị **sau** khi pipeline chạy → fingerprint phụ thuộc thời điểm gọi. Gọi `fingerprint()` trên cart chưa calculate sẽ khác.
- Không ký (HMAC) → client có thể tự tính lại fingerprint nếu biết thuật toán (không bảo vệ thực sự trước attacker có kiến thức).

---

## 11. Cart merge

### 11.1 Config `lunar.cart.auth_policy`

`'merge'` (default) hoặc `'override'`. Được đọc trong `CartSessionAuthListener::login()`:
```php
if (! is_lunar_user($event->user)) return;
$currentCart = CartSession::current();
if ($currentCart && ! $currentCart->user_id) {
    CartSession::associate($currentCart, $event->user, config('lunar.cart.auth_policy'));
}
if (! $currentCart) {
    $userCart = Cart::whereUserId($event->user->getKey())->active()->first();
    if ($userCart) CartSession::use($userCart);
}
```
- Chỉ associate khi cart hiện tại **chưa có** `user_id` (tránh merge lặp).
- Nếu không có cart hiện tại → dùng cart active mới nhất của user (không lọc `unmerged` ở đây!).
- `logout()` → `CartSession::forget()` (soft delete cart + xóa session).

### 11.2 Policy `merge`

1. `$userCart = Cart::whereUserId($user)->active()->unMerged()->latest()->first()` (cart mới nhất của user).
2. Nếu có → `MergeCart::execute($cart, $userCart)`:
   - target = **cart hiện tại** (guest cart).
   - source = **cart của user**.
   - Lines của source được copy/cộng dồn vào target.
   - `target.user_id = source.user_id` (nếu source có).
   - `source.merged_id = target.id`.
3. `$cart->update(['user_id' => $user->id, 'customer_id' => $user->latestCustomer()?->id])`.

Kết quả: guest cart "thắng", hấp thụ cart cũ của user.

### 11.3 Policy `override`

1. `$userCart` như trên.
2. Nếu `$userCart->id != $cart->id` → `$userCart->update(['merged_id' => $userCart->id])` — **self-merge** (đánh dấu chính nó đã merge).
3. `$cart->update(['user_id' => ..., 'customer_id' => ...])`.

Kết quả: cart cũ của user bị vô hiệu hóa (không còn `unmerged`), lines **không** được merge. Guest cart được giữ.

### 11.4 `merged_id` semantics

| Giá trị | Ý nghĩa |
|---|---|
| `NULL` | Cart bình thường, chưa merge |
| `= id của cart khác` | Cart này đã bị merge **vào** cart đó (source) |
| `= id của chính nó` | Cart bị "override" (vô hiệu hóa) — không bao giờ được dùng lại |

`scopeUnmerged()` (`whereNull('merged_id')`) loại **cả hai** trường hợp có `merged_id`.

### 11.5 Những gì được / không được merge

| Thành phần | Merge? | Ghi chú |
|---|---|---|
| Lines | ✅ | Cộng dồn quantity nếu `purchasable_id` + `json_encode(meta)` giống |
| Line meta | ✅ | `array_merge(target.meta, source.meta)` khi merge line |
| `user_id` | ✅ | target nhận `source.user_id` nếu source có |
| Addresses | ❌ | Cart đích giữ address của nó |
| Shipping option | ❌ | |
| `coupon_code` | ❌ | |
| `currency_id` / `channel_id` | ❌ | |
| `tax_zone_id` | ❌ | |
| `meta` (cart) | ❌ | |
| Discounts | ❌ | Tính lại từ đầu |
| `merged_id` | ✅ | source.merged_id = target.id |

### 11.6 Edge cases của merge

- `$target->id == $source->id` → return ngay (no-op).
- Merge cart đã merge: `source` có thể có `merged_id` khác null (nếu gọi trực tiếp, không qua `unmerged()` filter) → vẫn merge được, ghi đè `merged_id`.
- `json_encode(meta)` so sánh **thứ tự key** → meta `{"a":1,"b":2}` vs `{"b":2,"a":1}` **không** merge (tạo line mới).
- Không kiểm tra `purchasable_type` → 2 line cùng `purchasable_id` nhưng khác type (VD ProductVariant id 5 vs Product id 5) có thể bị merge sai. Trong thực tế `purchasable_id` là unique theo bảng nên rủi ro thấp nhưng vẫn là lỗi tiềm ẩn.
- Không merge stock/availability → sau merge có thể vượt tồn kho (không validate lại).
- Không dispatch event.

---

## 12. Cart pruning

### 12.1 Config `lunar.cart.prune_tables`

```php
'prune_tables' => [
    'enabled' => false,
    'pipelines' => [PruneAfter::class, WithoutOrders::class, WhereNotMerged::class],
    'prune_interval' => 90, // days
],
```

### 12.2 Command `lunar:prune:carts`

```php
$query = Cart::withTrashed();                        // bao gồm cart đã soft delete
$carts = app(Pipeline::class)->send($query)
    ->through(config('lunar.cart.prune_tables.pipelines', []))
    ->then(function ($query) {
        $query->chunk(200, function ($carts) {
            $carts->each(fn ($cart) => $this->pruneCart($cart));
        });
    });

public function pruneCart(Cart $cart)
{
    Cart::withTrashed()->where('merged_id', $cart->id)->get()
        ->each(fn ($merged) => $this->pruneCart($merged));   // đệ quy cart đã merge vào
    $cart->lines()->delete();
    $cart->addresses()->delete();
    $cart->delete();                                     // soft delete
}
```
- `chunk(200)` — batch size 200.
- Đệ quy prune các cart có `merged_id = cart.id` (cart đã merge vào cart này) — tránh mồ côi.
- Xóa lines + addresses (hard delete) rồi soft delete cart.
- **Không** xóa orders liên quan.

### 12.3 `PruneAfter`

```php
$days = config('lunar.cart.prune_tables.prune_interval', 90);
$query->where('updated_at', '<=', now()->subDays($days))
    ->whereDoesntHave('lines', function ($query) use ($days) {
        $query->where('updated_at', '>', now()->subDays($days));
    });
```
- Cart phải "cũ": `cart.updated_at` cũ hơn N ngày **VÀ** không có line nào được update trong N ngày.
- Logic: cart được coi là "hoạt động" nếu bản thân hoặc bất kỳ line nào được touch gần đây.

### 12.4 `WithoutOrders`

```php
$query->whereDoesntHave('orders');
```
- Chỉ prune cart **chưa từng** có order nào (kể cả draft). Cart có draft order (khách đang thanh toán) sẽ **không** bị prune.

### 12.5 `WhereNotMerged`

```php
$query->unmerged();   // whereNull('merged_id')
```
- Không prune cart đã merge (chúng được prune qua đệ quy từ cart đích).

### 12.6 `enabled` flag

`prune_tables.enabled = false` mặc định. **Không có code nào đọc flag này** trong core (command không check) → command luôn chạy khi được gọi. Storefront/scheduler phải tự guard theo config. Đây là điểm cần sửa khi rebuild (nên check `enabled` trước khi chạy).

---

## 13. Shipping option

### 13.1 `DataTypes\ShippingOption` (`src/DataTypes/ShippingOption.php`)

Implements `Lunar\Base\Purchasable` (đóng vai purchasable cho shipping line).

```php
public function __construct(
    public string $name,
    public ?string $description,
    public string $identifier,
    public Price $price,
    public TaxClass $taxClass,
    public ?string $taxReference = null,
    public ?string $option = null,
    public bool $collect = false,
    public ?array $meta = null,
) {}
```

| Field | Ý nghĩa |
|---|---|
| `name` | Tên hiển thị ("Standard Delivery") |
| `description` | Mô tả |
| `identifier` | **Khóa duy nhất** — lưu vào `cart_addresses.shipping_option` |
| `price` | `DataTypes\Price` (minor units + currency + unitQty) |
| `taxClass` | `TaxClass` model — quyết định tax rate |
| `taxReference` | Mã tax tùy chọn (dùng cho driver tax ngoài) |
| `option` | Option code (VD `'next-day'`) — copy sang `order_lines.option` |
| `collect` | `true` = khách tự lấy hàng → **không** cần shipping address, **không** được chọn làm estimate |
| `meta` | Dữ liệu tùy ý — copy sang `order_lines.meta` |

Các method `Purchasable`:
| Method | Trả về |
|---|---|
| `getPrice()` | `$this->price` |
| `getPrices()` | `collect([$this->price])` |
| `getUnitQuantity()` | `1` |
| `getTaxClass()` | `$this->taxClass` |
| `getTaxReference()` | `$this->taxReference` |
| `getType()` | `'shipping'` |
| `getName()` | `$this->name` |
| `getDescription()` | `$this->description` |
| `getOption()` | `$this->option` |
| `getOptions()` | `collect([$this->option])` |
| `getIdentifier()` | `$this->identifier` |
| `isShippable()` | `false` |
| `getThumbnail()` | `null` |
| `canBeFulfilledAtQuantity($q)` | `true` |
| `getTotalInventory()` | `1` |
| `isPurchasable()` | `true` |

### 13.2 `ShippingManifest` (`src/Base/ShippingManifest.php`)

Singleton `ShippingManifestInterface`. Trạng thái: `Collection $options`, `?Closure $getOptionUsing`, `bool $resolving`.

| Method | Hành vi |
|---|---|
| `addOption(ShippingOption $o)` | Chỉ push nếu **chưa** có option cùng `identifier` (dedupe theo identifier) |
| `addOptions(Collection $o)` | `merge()` **không** dedupe → có thể trùng identifier |
| `clearOptions()` | reset collection |
| `getOptionUsing(Closure $c)` | Đăng ký resolver custom: `fn(Cart $cart, string $identifier): ?ShippingOption` |
| `getOptions(Cart $cart): Collection` | Chạy pipeline `ShippingModifiers::getModifiers()` với `$cart`; **reentrancy guard** |
| `getOption(Cart $cart, string $identifier): ?ShippingOption` | Nếu có `getOptionUsing` → gọi trước, nếu trả non-null thì dùng; ngược lại `getOptions($cart)->where('identifier', $identifier)->first()` |
| `getShippingOption(Cart $cart): ?ShippingOption` | `null` nếu `cart.shippingAddress.shipping_option` rỗng; ngược lại `getOption($cart, identifier)` |

**Reentrancy guard**:
```php
public function getOptions(Cart $cart): Collection
{
    if ($this->resolving) return $this->options;      // modifier gọi calculate() → ApplyShipping → getShippingOption → getOptions
    $this->resolving = true;
    try {
        app(Pipeline::class)->send($cart)
            ->through(app(ShippingModifiers::class)->getModifiers()->toArray())
            ->thenReturn();
    } finally {
        $this->resolving = false;
    }
    return $this->options;
}
```
- Comment trong code: modifier có thể gọi `calculate()` → chạy `ApplyShipping` → quay lại `getOptions` → trả về options đã resolve một phần thay vì đệ quy vô hạn.
- **Không** clear options trước khi chạy → options tích lũy trong request (singleton). Muốn reset phải gọi `clearOptions()`.

### 13.3 `ShippingModifiers` (`src/Base/ShippingModifiers.php`)

```php
class ShippingModifiers {
    protected Collection $modifiers;
    public function getModifiers();       // Collection<class-string>
    public function add($modifier);       // push
    public function remove($modifier);    // reject theo ==
}
```
- Mỗi modifier là 1 class có `handle(Cart $cart, Closure $next)` và gọi `ShippingManifest::addOption(...)`.
- Đăng ký trong ServiceProvider của app: `app(ShippingModifiers::class)->add(MyShippingModifier::class)`.

### 13.4 `Cart::getEstimatedShipping(array $params, bool $setOverride = false)`

```php
$this->shippingEstimateMeta = $params;
$option = ShippingManifest::getOptions($this)
    ->filter(fn ($option) => ! $option->collect)     // loại option "collect"
    ->sortBy('price.value')                          // rẻ nhất
    ->first();
if ($setOverride && $option) { $this->shippingOptionOverride = $option; }
return $option;
```
- Chọn option **rẻ nhất** không phải `collect`.
- `shippingEstimateMeta` được shipping driver đọc để tính giá (postcode, country...). Core **không** dùng trực tiếp; driver (VD table-rate-shipping) đọc qua `$cart->shippingEstimateMeta`.
- `setOverride = true` → gán `cart.shippingOptionOverride` (runtime, không persist) để `ApplyShipping`/`CalculateTax` dùng thay cho option đã chọn.
- `CartSessionManager::estimateShipping()` = calculate → getEstimatedShipping(meta, setOverride: true) → calculate(force: true).

### 13.5 `Cart::getShippingOption()`

```php
return ShippingManifest::getShippingOption($this->calculate());
```
- Gọi `calculate()` (có short-circuit nếu đã tính) → đảm bảo shipping address đã load.
- Trả `null` nếu chưa set option.

### 13.6 Override vs selected option — tác động

| Biến | Nguồn | Persist | Ưu tiên |
|---|---|---|---|
| `cart.shippingAddress.shipping_option` | `SetShippingOption` action | ✅ DB | Thấp |
| `cart.shippingOptionOverride` | `getEstimatedShipping(setOverride:true)` | ❌ runtime | **Cao** (dùng `?:` trong `ApplyShipping` & `CalculateTax`) |

Khi có override:
- `ApplyShipping` dùng override price.
- `CalculateTax` dùng override cho shipping tax.
- **Không** ghi `shippingSubTotal/shippingTaxTotal/shippingTotal/taxBreakdown` vào `shippingAddress` (vì chỉ là estimate).

---

## 14. Order creation trigger

### 14.1 `Cart::createOrder(bool $allowMultipleOrders = false, ?int $orderIdToUpdate = null): Order`

```php
$cart = $this->refresh()->recalculate();          // luôn refresh + force recalculate

foreach (config('lunar.cart.validators.order_create', [ValidateCartForOrderCreation::class]) as $action) {
    app($action)->using(cart: $cart)->validate();  // throw CartException nếu fail
}

return app(config('lunar.cart.actions.order_create', CreateOrder::class))
    ->execute($cart, $allowMultipleOrders, $orderIdToUpdate)
    ->then(fn ($order) => $order->refresh());
```
- `refresh()` reset runtime props; `recalculate()` force pipeline → giá luôn mới nhất.
- Validators chạy **trước** action.
- `then()` nhận `passThrough` = Order từ transaction → `->refresh()`.
- Override keys: `lunar.cart.validators.order_create`, `lunar.cart.actions.order_create`.

### 14.2 `canCreateOrder(): bool`

```php
$passes = true;
foreach (config('lunar.cart.validators.order_create', [ValidateCartForOrderCreation::class]) as $action) {
    try { app($action)->using(cart: $this)->validate(); }
    catch (CartException $e) { $passes = false; }
}
return $passes;
```
- Dùng để hiển thị nút "Place order" enabled/disabled.
- Chỉ catch `CartException`; exception khác (VD `TypeError`) vẫn bubble.
- **Không** refresh/recalculate trước → kết quả dựa trên state hiện tại (có thể stale).
- Không trả về lý do fail (chỉ bool). Muốn hiển thị lỗi phải tự chạy validator và catch.

### 14.3 `validateStock(): void`

```php
$this->lines->each(fn ($line) => app(CartLineStock::class)->using(
    purchasable: $line->purchasable,
    quantity: $line->quantity,
)->validate());
```
- **Không** được gọi tự động trong `createOrder()`. Storefront phải gọi riêng (thường ngay trước khi thanh toán) nếu muốn chặn bán quá tồn kho.
- Throw `CartException` với message `'Item is not available at this quantity.'` ở line đầu tiên fail.

### 14.4 `DisallowMultipleCartOrdersException`

```php
class DisallowMultipleCartOrdersException extends LunarException {
    public function __construct() {
        $this->message = __('lunar::exceptions.disallow_multiple_cart_orders');
    }
}
```
Message: `'Carts can only have one order associated to them.'`
Throw trong `CreateOrder::execute` khi `$cart->hasCompletedOrders() && ! $allowMultipleOrders`.

### 14.5 `allowMultipleOrders` & `orderIdToUpdate` — ma trận hành vi

| `hasCompletedOrders` | `allowMultipleOrders` | Validator `order_create` | Kết quả |
|---|---|---|---|
| false | false | pass | Tạo/ cập nhật draft order ✅ |
| false | true | pass | Tạo/ cập nhật draft order ✅ |
| true | false | **fail** (`carts.order_exists`) | `CartException` (validator chặn trước) |
| true | true | **fail** (`carts.order_exists`) | `CartException` — `allowMultipleOrders` **không có tác dụng** trừ khi bỏ validator |

| `orderIdToUpdate` | Hành vi |
|---|---|
| `null` | `$cart->draftOrder(null)->first()` → draft order **mới nhất** (không order by → DB mặc định, thường id tăng dần) hoặc new Order |
| `= id` | `$cart->draftOrder($id)->first()` → chỉ update draft order đó; nếu id không phải draft của cart → tạo Order **mới** |

### 14.6 Order creation pipeline (`lunar.orders.pipelines.creation`)

| # | Class | Tác dụng |
|---|---|---|
| 1 | `FillOrderFromCart` | `$cart->calculate()`; fill order: `user_id`, `customer_id`, `channel_id`, `status = config('lunar.orders.draft_status')` (`awaiting-payment`), `reference = null`, `customer_reference = null`, `sub_total`, `total`, `discount_total`, `discount_breakdown = []`, `shipping_total`, `shipping_breakdown`, `tax_breakdown`, `tax_total`, `currency_code`, `exchange_rate`, `compare_currency_code = default currency code`, `meta = cart.meta`; save; sau đó `reference = GenerateOrderReference(order)` |
| 2 | `CreateOrderLines` | Nếu order chưa có id → save. `$cart->recalculate()`. Mỗi cart line → tìm order line khớp (`Arr::diff(meta)` rỗng + cùng `purchasable_type`/`purchasable_id`) hoặc tạo mới. Fill: `type`, `description`, `option`, `identifier` (từ purchasable), `unit_price = line.unitPrice.value`, `unit_quantity`, `quantity`, `sub_total`, `discount_total`, `tax_breakdown`, `tax_total = line.taxAmount.value`, `total`, `notes = null`, `meta` |
| 3 | `CreateOrderAddresses` | Mỗi cart address → tìm order address cùng `type` hoặc tạo mới. Fill `address->toArray()` except `cart_id`,`id` + `order_id` |
| 4 | `CreateShippingLine` | `$cart->recalculate()`. Nếu có shippingAddress + shippingOption: tìm order line `type='shipping'` + `identifier` khớp hoặc tạo mới. Fill: `purchasable_type = null`, `purchasable_id = null`, `type = 'shipping'`, `description = option.name`, `option`, `identifier`, `unit_price = option.price.value`, `unit_quantity`, `quantity = 1`, `sub_total = shippingAddress.shippingSubTotal.value`, `discount_total = shippingAddress.shippingSubTotal.discountTotal?.value ?: 0`, `tax_breakdown = shippingAddress.taxBreakdown`, `tax_total = shippingAddress.shippingTaxTotal.value`, `total = shippingAddress.shippingTotal.value`, `notes = null`, `meta = option.meta` |
| 5 | `CleanUpOrderLines` | Xóa order lines không còn "signature" khớp cart line. Signature = `md5(json_encode(['id'=>purchasable_id,'type'=>purchasable_type,'meta'=>sortKeys(meta),'qty'=>quantity]))`. Dùng khi update draft order sau khi cart thay đổi |
| 6 | `MapDiscountBreakdown` | Map `cart.discountBreakdown` → `order.discount_breakdown` = `[{discount_id, lines: [{quantity, line: orderLine}], total: Price}]`. Line được map qua `Arr::diff(meta)` + purchasable type/id |

**Lưu ý**: `CreateShippingLine` đọc `shippingAddress.shippingSubTotal` — nếu `shippingOptionOverride` đang set, `CalculateTax` **không** ghi các field này vào address → có thể null → `Error`. Trước khi createOrder nên clear override hoặc đảm bảo đã `setShippingOption()` thật.

### 14.7 Sau khi order được tạo

1. Discounts đã áp được `markAsUsed` (trừ discount trong `alreadyConsumed`): `uses += 1`, attach user.
2. `cart.forgetConsumedDiscountIds()`.
3. `cart.save()` (touch `updated_at`; không đổi field nào khác — `order_id` legacy không được set).
4. `MarkAsNewCustomer::dispatch(order.id)` (queued).
5. `order.refresh()`.
6. `CartSessionManager::createOrder()` (nếu dùng manager) → `forget()` → soft delete cart + xóa session.
7. **Cart vẫn tồn tại** (soft deleted) và `orders.cart_id` vẫn trỏ tới → `Cart::completedOrders()` vẫn tìm được nếu query `withTrashed()`.

### 14.8 Ai set `placed_at`?

**Không có code nào trong core** set `placed_at`. Đây là trách nhiệm của payment driver / storefront (VD Stripe webhook → `$order->update(['placed_at' => now()])`). Vì vậy:
- `createOrder()` chỉ tạo **draft** order.
- `hasCompletedOrders()` false cho đến khi `placed_at` được set.
- `ValidateCartForOrderCreation` rule #1 chỉ fail khi đã có order `placed_at != null`.

---

## 15. Tax zone trên cart

### 15.1 `setTaxZone(?TaxZoneContract $taxZone, bool $refresh = true): Cart`

```php
if ($taxZone) { $this->taxZone()->associate($taxZone); }
else          { $this->taxZone()->dissociate(); }

if (! $refresh) { return $this; }      // preview không persist

$this->save();
return $this->refresh()->recalculate();
```
- `$refresh = false` → chỉ set quan hệ trong bộ nhớ, **không** save, **không** recalculate (dùng để preview giá theo zone mà không ghi DB).
- `$refresh = true` → persist `tax_zone_id` + recalculate ngay.

### 15.2 Override vs address-derived

| Trạng thái | Tax zone được dùng |
|---|---|
| `cart.tax_zone_id` có giá trị | **Override** — dùng zone này cho mọi line + shipping |
| `cart.tax_zone_id` null | `GetTaxZone::execute($cart->shippingAddress)` → postcode → state → country → `TaxZone::getDefault()` |

- `CalculateTax` truyền `->setTaxZone($cart->taxZone)` cho **cả line và shipping**.
- `GetUnitPrice` truyền `$cart->taxZone` vào `priceIncTax($taxZone)` → `unitPriceInclTax` cũng theo override.
- `SystemTaxDriver::getBreakdown` dùng `$this->taxZone ?? GetTaxZone::execute($shippingAddress)`.

### 15.3 `setShippingAddress($address, bool $clearTaxZone = true)`

```php
if ($clearTaxZone && $this->tax_zone_id) {
    $this->taxZone()->dissociate()->save();
}
return $this->addAddress($address, 'shipping');
```
- Mặc định **xóa override** khi set shipping address (address trở thành nguồn chính thức).
- `clearTaxZone: false` → giữ override đã pin (VD user đã chọn zone thủ công).
- Test `CartTest::setShippingAddress clears the tax zone override by default` xác nhận `tax_zone_id` = null sau khi set.
- Test `... preserves ... when opted out` xác nhận giữ nguyên.

### 15.4 Blink memo hóa tax zone

`SystemTaxDriver::getBreakdown` memoize `tax_zone_rates_{zoneId}_{taxClassId}` bằng Blink → trong cùng request, đổi zone cho cart khác vẫn đúng (key theo zone id). `Models\Price::getPriceableTaxRate` memoize `price_tax_rate_{taxClassId}_{zoneId|none}`.

---

## 16. Use cases

| ID | Tên | Actor | Precondition | Postcondition |
|---|---|---|---|---|
| UC-C01 | Tạo cart | Shopper/Storefront | — | Cart có `currency_id`, `channel_id`, (optional `user_id`, `customer_id`); session `lunar_cart` = cart.id |
| UC-C02 | Lấy cart hiện tại | Storefront | — | Cart từ session, hoặc cart mới nhất của user, hoặc null |
| UC-C03 | Thêm purchasable | Shopper | Cart tồn tại | Line mới hoặc quantity tăng |
| UC-C04 | Cập nhật quantity line | Shopper | Line thuộc cart | `quantity` = giá trị mới |
| UC-C05 | Xóa line | Shopper | Line thuộc cart | Line bị xóa cứng |
| UC-C06 | Xóa toàn bộ line | Shopper | — | 0 line |
| UC-C07 | Set shipping address | Shopper | — | 1 address `type=shipping`; tax zone override bị clear (mặc định) |
| UC-C08 | Set billing address | Shopper | — | 1 address `type=billing` |
| UC-C09 | Chọn shipping option | Shopper | Có shipping address | `cart_addresses.shipping_option` = identifier |
| UC-C10 | Ước tính shipping | Shopper | Cart có line | Option rẻ nhất (không collect) + optional override |
| UC-C11 | Tính cart | Storefront | — | Tất cả runtime price property được set |
| UC-C12 | Áp coupon | Shopper | — | `coupon_code` UPPERCASE; discount áp khi calculate |
| UC-C13 | Login → merge cart | Shopper | Có guest cart + user cart | Guest cart hấp thụ lines (policy merge) hoặc cart cũ bị vô hiệu (override) |
| UC-C14 | Tạo order | Shopper/Payment | `canCreateOrder()` true | Draft order (placed_at null) + order lines/addresses/shipping line |
| UC-C15 | Retry thanh toán | Shopper | Draft order tồn tại | Draft order được update, discount không bị tính 2 lần |
| UC-C16 | Forget cart | Shopper/Logout | — | Session xóa; cart soft delete (nếu `delete_on_forget`) |
| UC-C17 | Prune carts | Scheduler | — | Cart cũ (không order, không merge, quá N ngày) bị xóa |

### UC-C03 chi tiết (Add to cart)

**Main flow**:
1. Storefront gọi `Cart::add($purchasable, $quantity, $meta)` (hoặc `CartSession::add(...)` → auto tạo cart).
2. Chạy validators: `CartLineQuantity` → `CartLineStock` → `CartLineAvailability`.
3. `AddOrUpdatePurchasable::execute`:
   1. `throw_if(!$quantity, InvalidCartLineQuantityException)`.
   2. `GetExistingCartLine` tìm line cùng purchasable + meta.
   3. Nếu có → `quantity += $quantity`.
   4. Nếu không → tạo line mới.
4. `refresh()->recalculate()` → pipeline tính lại toàn bộ.
5. Trả `$this`.

**Alternate**:
- 2a. Quantity < 1 → `CartException` (`invalid_cart_line_quantity`).
- 2b. Quantity > 1.000.000 → `CartException` (`maximum_cart_line_quantity`).
- 2c. Quantity < `min_quantity` → `CartException` (`minimum_quantity`).
- 2d. Quantity không chia hết `quantity_increment` → `CartException` (`quantity_increment`).
- 2e. Không đủ tồn kho → `CartException` (`Item is not available at this quantity.`).
- 2f. Không bán trong channel/customer group → `CartException` (`line_not_purchasable`).
- 3b. Purchasable không có giá cho currency → `MissingCurrencyPriceException` (từ PricingManager, trong `recalculate`).

**Postcondition**: line tồn tại; cart đã tính lại; `cart.updated_at` mới.

### UC-C14 chi tiết (Create order)

**Main flow**:
1. Storefront kiểm tra `$cart->canCreateOrder()`.
2. (Optional) `$cart->checkFingerprint($clientFingerprint)`.
3. (Optional) `$cart->validateStock()`.
4. Gọi `$cart->createOrder()` hoặc `CartSession::createOrder()`.
5. `refresh()->recalculate()`.
6. Validators `order_create` pass.
7. `CreateOrder::execute` trong DB transaction:
   1. Tìm draft order (hoặc new Order).
   2. Đọc `consumedDiscountIds`.
   3. Guard `hasCompletedOrders && !allowMultiple` → throw.
   4. Fill `cart_id`, `fingerprint`.
   5. Chạy pipeline creation (6 bước).
   6. `markAsUsed` cho discount chưa consumed.
   7. `forgetConsumedDiscountIds`, `cart.save()`.
   8. Dispatch `MarkAsNewCustomer`.
   9. `order.refresh()`.
8. `CartSessionManager` (nếu dùng) → `forget()` → soft delete cart + xóa session.
9. Trả Order.

**Alternate**:
- 6a. `completedOrder` tồn tại → `CartException` (`carts.order_exists`).
- 6b. Line có purchasable không purchasable → `CartException` (`line_unavailable`).
- 6c. Thiếu billing address → `CartException` (`billing_missing`).
- 6d. Billing address thiếu field → `CartException` (MessageBag).
- 6e. Cart shippable nhưng không có shipping option → `CartException` (`shipping_option_missing`).
- 6f. Cart shippable, option không collect, thiếu shipping address → `CartException` (`shipping_missing`).
- 6g. Shipping address thiếu field → `CartException` (MessageBag).
- 7c. Race: 2 request đồng thời cùng pass guard → cả 2 tạo/cập nhật order (xem 20.10).

---

## 17. Sequence diagrams

### 17.1 Tạo cart (CartSession::current với auto_create)

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant F as CartSession Facade
    participant M as CartSessionManager
    participant SS as Session
    participant DB as Database
    participant C as Cart

    S->>F: current()
    F->>M: current(estimateShipping=false, calculate=true)
    M->>M: fetchOrCreate(auto_create, false, true)
    M->>SS: get("lunar_cart")
    SS-->>M: null
    alt User da dang nhap
        M->>DB: user.carts().unmerged().active().latest('id').value('id')
        DB-->>M: cartId hoac null
    end
    alt Khong co cartId
        alt auto_create = true
            M->>M: createNewCart()
            M->>DB: Cart::create(currency_id, channel_id, user_id, customer_id)
            DB-->>M: cart
            M->>SS: put("lunar_cart", cart.id)
        else auto_create = false
            M-->>S: null
        end
    else Co cartId
        M->>DB: Cart::with(eager_load).find(cartId)
        DB-->>M: cart
        alt cart.hasCompletedOrders() va !allowMultiple
            M->>M: createNewCart()
        else
            M->>C: cart.calculate()
            C-->>M: cart (cached)
            M->>SS: put("lunar_cart", cart.id)
            M-->>S: cart
        end
    end
```

### 17.2 Thêm vào cart

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant C as Cart
    participant V as Validators
    participant A as AddOrUpdatePurchasable
    participant G as GetExistingCartLine
    participant DB as Database
    participant P as Cart Pipeline

    S->>C: add(purchasable, qty, meta)
    C->>V: CartLineQuantity.validate()
    V-->>C: pass hoac throw CartException
    C->>V: CartLineStock.validate()
    V-->>C: pass hoac throw
    C->>V: CartLineAvailability.validate()
    V-->>C: pass hoac throw
    C->>A: execute(cart, purchasable, qty, meta)
    A->>A: throw_if(!qty, InvalidCartLineQuantityException)
    A->>G: execute(cart, purchasable, meta)
    G->>DB: cart.lines().wherePurchasableType/Id().get()
    DB-->>G: lines
    G-->>A: line hoac null
    alt Da co line khop meta
        A->>DB: line.update(quantity = existing + qty)
    else Chua co
        A->>DB: cart.lines().create(purchasable_id, type, qty, meta)
    end
    A-->>C: self
    C->>C: refresh()
    C->>P: recalculate() (force)
    P-->>C: cart da tinh
    C-->>S: cart
```

### 17.3 Cập nhật line

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant C as Cart
    participant V as Validators
    participant A as UpdateCartLine
    participant DB as Database
    participant P as Cart Pipeline

    S->>C: updateLine(cartLineId, qty, meta)
    C->>V: CartLineQuantity (resolve purchasable tu cart.lines)
    V-->>C: pass hoac throw
    C->>V: CartLineStock.validate()
    V-->>C: pass hoac throw
    C->>V: CartLineAvailability.validate()
    V-->>C: pass hoac throw
    C->>A: execute(cartLineId, qty, meta)
    A->>DB: transaction
    A->>DB: CartLine.whereId(cartLineId).update(quantity [, meta])
    A-->>C: self
    C->>C: refresh()
    C->>P: recalculate()
    P-->>C: cart
    C-->>S: cart
    Note over A,DB: Khong kiem tra line thuoc cart nao
```

### 17.4 Xóa line

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant C as Cart
    participant A as RemovePurchasable
    participant DB as Database
    participant P as Cart Pipeline

    S->>C: remove(cartLineId)
    Note over C: validators remove_from_cart = [] (mac dinh)
    C->>A: execute(cart, cartLineId)
    A->>DB: transaction
    A->>DB: cart.lines().whereId(cartLineId).first()
    DB-->>A: line hoac null
    alt line = null
        A-->>S: throw CartLineIdMismatchException
    else
        A->>DB: line.delete() (hard delete)
        A-->>C: self
        C->>C: refresh()
        C->>P: recalculate()
        P-->>C: cart
        C-->>S: cart
    end
```

### 17.5 Set address

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant C as Cart
    participant A as AddAddress
    participant DB as Database
    participant P as Cart Pipeline

    S->>C: setShippingAddress(address, clearTaxZone=true)
    alt clearTaxZone va cart.tax_zone_id
        C->>DB: taxZone().dissociate().save()
    end
    C->>C: addAddress(address, 'shipping')
    C->>A: execute(cart, address, type)
    A->>DB: cart.addresses().whereType(type).delete()
    alt address la array
        A->>A: new CartAddress(array)
    else address la Addressable
        A->>A: new CartAddress(address.only(fillableAttributes))
    end
    A->>A: cartAddress.type = type va cartAddress.cart_id = cart.id
    A->>DB: cartAddress.save()
    A-->>C: self
    C->>C: refresh()
    C->>P: recalculate()
    P-->>C: cart
    C-->>S: cart
```

### 17.6 Set shipping option

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant C as Cart
    participant V as ShippingOptionValidator
    participant A as SetShippingOption
    participant DB as Database
    participant SM as ShippingManifest
    participant P as Cart Pipeline

    S->>C: setShippingOption(option)
    C->>V: validate(cart, shippingOption)
    alt cart null
        V-->>S: throw CartException "Unable to set shipping option on null"
    else cart.shippingAddress null
        V-->>S: throw CartException "No shipping address on cart"
    else
        C->>A: execute(cart, option)
        A->>A: cart.shippingAddress.shippingOption = option
        A->>DB: cart.shippingAddress.update(shipping_option = identifier)
        A-->>C: self
        C->>C: refresh()
        C->>P: recalculate()
        P->>SM: getShippingOption(cart)
        SM->>SM: getOption(cart, identifier)
        SM-->>P: ShippingOption
        P-->>C: cart (shippingSubTotal, shippingTotal, tax)
        C-->>S: cart
    end
```

### 17.7 Calculate

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant C as Cart
    participant PL as Pipeline
    participant CL as CalculateLines
    participant GU as GetUnitPrice
    participant PM as PricingManager
    participant AS as ApplyShipping
    participant SM as ShippingManifest
    participant CS as CalculateShippingSubTotal
    participant AD as ApplyDiscounts
    participant DM as DiscountManager
    participant CT as CalculateTax
    participant TM as TaxManager
    participant CC as Calculate
    participant BL as Blink

    S->>C: calculate(force)
    alt !force va isCalculated()
        C-->>S: cart (khong tinh lai)
    else
        C->>PL: send(cart).through(pipelines.cart)
        PL->>CL: handle
        loop moi cart line
            CL->>GU: pipeline cart_lines
            GU->>BL: once("currency_{id}")
            GU->>PM: currency/qty/customerGroups/for(purchasable).get()
            PM-->>GU: matched price
            GU->>GU: unitPrice, unitPriceInclTax
            GU-->>CL: line
            CL->>CL: subTotal = truncate(unitPrice/unitQty*qty)
            CL->>CL: taxAmount=0, total=subTotal, subTotalDiscounted=subTotal, discountTotal=0
        end
        CL->>AS: next
        AS->>SM: getShippingOption(cart) (neu khong co override)
        SM-->>AS: option hoac null
        AS->>AS: shippingBreakdown.items.put(identifier, item)
        AS->>CS: next
        CS->>CS: shippingSubTotal = sum(items.price)
        CS->>AD: next
        AD->>AD: reset discounts, discountBreakdown
        AD->>DM: apply(cart)
        DM->>DM: getDiscounts (active, usable, channel, group, coupon)
        DM->>DM: moi discount.getType().apply(cart)
        DM-->>AD: cart
        AD->>CT: next
        loop moi cart line
            CT->>TM: setShippingAddress/Billing/Currency/Purchasable/CartLine/TaxZone
            CT->>TM: getBreakdown(subTotalDiscounted)
            TM-->>CT: TaxBreakdown
            CT->>CT: line.taxAmount, line.total
        end
        CT->>TM: getBreakdown(shippingSubTotal) cho shipping option
        TM-->>CT: shipping tax
        CT->>CT: shippingTaxTotal, shippingTotal, taxTotal, taxBreakdown
        CT->>CC: next
        CC->>CC: subTotal, subTotalDiscounted, discountTotal, total
        CC-->>PL: cart
        PL-->>C: cart
        C->>BL: cacheProperties() (cart-level)
        C-->>S: cart
    end
```

### 17.8 Merge khi login

```mermaid
sequenceDiagram
    autonumber
    participant L as Login Event
    participant LS as CartSessionAuthListener
    participant CS as CartSession
    participant C as Cart
    participant A as AssociateUser
    participant MC as MergeCart
    participant DB as Database

    L->>LS: login(event)
    alt user khong phai LunarUser
        LS-->>L: return
    end
    LS->>CS: current()
    CS-->>LS: currentCart hoac null
    alt currentCart ton tai va chua co user_id
        LS->>CS: associate(currentCart, user, config('lunar.cart.auth_policy'))
        CS->>C: currentCart.associate(user, policy)
        C->>A: execute(cart, user, policy)
        alt policy = merge
            A->>DB: Cart.whereUserId(user).active().unMerged().latest().first()
            DB-->>A: userCart hoac null
            alt userCart ton tai
                A->>MC: execute(target=cart, source=userCart)
                MC->>DB: transaction
                loop moi source line
                    MC->>MC: tim target line cung purchasable_id + json(meta)
                    alt khong co
                        MC->>DB: target.lines().create(...)
                    else co
                        MC->>DB: targetLine.update(qty += source.qty, meta = merge)
                    end
                end
                MC->>DB: target.update(user_id = source.user_id)
                MC->>DB: source.update(merged_id = target.id)
                MC-->>A: target
            end
        else policy = override
            A->>DB: Cart.whereUserId(user).active().unMerged().latest().first()
            alt userCart ton tai va khac cart
                A->>DB: userCart.update(merged_id = userCart.id)
            end
        end
        A->>DB: cart.update(user_id, customer_id = user.latestCustomer())
        A-->>C: self
        C->>C: refresh().recalculate()
        C-->>CS: cart
        CS->>CS: use(cart) (session put)
    else currentCart null
        LS->>DB: Cart.whereUserId(user).active().first()
        alt co
            LS->>CS: use(userCart)
        end
    end
```

### 17.9 Create order

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant C as Cart
    participant V as ValidateCartForOrderCreation
    participant A as CreateOrder
    participant DB as Database
    participant OP as Order Pipeline
    participant D as Discount
    participant J as MarkAsNewCustomer
    participant CS as CartSessionManager

    S->>C: createOrder(allowMultiple, orderIdToUpdate)
    C->>C: refresh().recalculate()
    C->>V: validate(cart)
    alt completedOrder ton tai
        V-->>S: throw CartException (carts.order_exists)
    else line khong purchasable
        V-->>S: throw CartException (line_unavailable)
    else thieu billing address / field
        V-->>S: throw CartException
    else shippable thieu shipping option
        V-->>S: throw CartException (shipping_option_missing)
    else thieu shipping address / field
        V-->>S: throw CartException
    else pass
        C->>A: execute(cart, allowMultiple, orderIdToUpdate)
        A->>DB: begin transaction
        A->>DB: cart.draftOrder(orderIdToUpdate).first()
        DB-->>A: order hoac null
        A->>A: order = order ?? new Order
        A->>C: consumedDiscountIds()
        C-->>A: collection discount_id
        alt cart.hasCompletedOrders() va !allowMultiple
            A-->>S: throw DisallowMultipleCartOrdersException
        end
        A->>A: order.fill(cart_id, fingerprint)
        A->>OP: pipeline creation
        OP->>OP: FillOrderFromCart (calculate, fill totals, status, reference)
        OP->>OP: CreateOrderLines (recalculate, upsert lines)
        OP->>OP: CreateOrderAddresses (upsert addresses)
        OP->>OP: CreateShippingLine (upsert shipping line)
        OP->>OP: CleanUpOrderLines (xoa line khong con trong cart)
        OP->>OP: MapDiscountBreakdown (cart.discountBreakdown -> order.discount_breakdown)
        OP-->>A: order
        loop moi cart.discounts
            alt discount da consumed
                A->>A: skip
            else
                A->>D: markAsUsed(cart) (uses += 1, attach user)
                A->>DB: discount.save()
            end
        end
        A->>C: forgetConsumedDiscountIds()
        A->>DB: cart.save()
        A->>J: dispatch(order.id)
        A->>DB: order.refresh()
        A->>DB: commit
        A-->>C: self (passThrough = order)
        C-->>S: order
        opt CartSession::createOrder
            CS->>CS: forget() (soft delete cart, xoa session)
        end
    end
```

### 17.10 Estimate shipping

```mermaid
sequenceDiagram
    autonumber
    participant S as Storefront
    participant CS as CartSession
    participant C as Cart
    participant SM as ShippingManifest
    participant MOD as ShippingModifiers
    participant P as Cart Pipeline

    S->>CS: estimateShippingUsing(postcode, country...)
    CS->>CS: session.put("shipping_estimate_meta", meta)
    S->>CS: current(estimateShipping=true)
    CS->>C: fetchOrCreate(..., estimateShipping=true)
    CS->>C: cart.calculate()
    C->>P: pipeline (tinh subTotal cho driver)
    P-->>C: cart
    CS->>C: getEstimatedShipping(meta, setOverride=true)
    C->>SM: getOptions(cart)
    SM->>SM: resolving = true
    SM->>MOD: pipeline modifiers (handle)
    MOD->>SM: addOption(ShippingOption) (doc shippingEstimateMeta)
    MOD-->>SM: done
    SM->>SM: resolving = false
    SM-->>C: Collection options
    C->>C: filter(!collect).sortBy(price).first()
    C->>C: shippingOptionOverride = option
    C-->>CS: option
    CS->>C: cart.calculate(force=true)
    C->>P: pipeline (dung override)
    P-->>C: cart (shippingSubTotal, shippingTotal, tax)
    CS-->>S: cart
```

---

## 18. Flowcharts

### 18.1 Cart calculation pipeline

```mermaid
flowchart TD
    A["Cart::calculate(force)"] --> B{"!force && isCalculated()?"}
    B -- "Co" --> Z["return cart (khong tinh lai)"]
    B -- "Khong" --> C["Pipeline: pipelines.cart"]

    C --> D["CalculateLines"]
    D --> D1["Voi moi line: chay pipelines.cart_lines (GetUnitPrice)"]
    D1 --> D2["line.subTotal = truncate(unitPrice/unitQty*qty)"]
    D2 --> D3["line.taxAmount=0, line.total=subTotal"]
    D3 --> D4["line.subTotalDiscounted=subTotal, line.discountTotal=0"]

    D4 --> E["ApplyShipping"]
    E --> E1{"shippingOptionOverride hoac getShippingOption(cart)?"}
    E1 -- "Co" --> E2["shippingBreakdown.items.put identifier, name + price"]
    E1 -- "Khong" --> E3["shippingBreakdown = rong"]
    E2 --> E4{"shippingAddress && !cart.shippingBreakdown?"}
    E4 -- "Co" --> E5["address.shippingSubTotal = address.shippingTotal = option.price"]
    E4 -- "Khong" --> F
    E5 --> F

    F["CalculateShippingSubTotal"] --> F1["cart.shippingSubTotal = sum(items.price) hoac 0"]

    F1 --> G["ApplyDiscounts"]
    G --> G1["reset cart.discounts, cart.discountBreakdown"]
    G1 --> G2["DiscountManager::apply(cart)"]
    G2 --> G3["moi discount: type.apply(cart) -> sua line.discountTotal, line.subTotalDiscounted, push cart.discounts/discountBreakdown"]
    G3 --> G4{"discount.stop && da applied?"}
    G4 -- "Co" --> H
    G4 -- "Khong" --> G3

    H["CalculateTax"] --> H1["Voi moi line: subTotal = subTotalDiscounted ?? subTotal"]
    H1 --> H2["taxBreakdown = Taxes.getBreakdown(subTotal, taxZone, taxClass)"]
    H2 --> H3["line.taxAmount = sum(amounts.price)"]
    H3 --> H4{"prices_inc_tax()?"}
    H4 -- "Co" --> H5["line.total = subTotal"]
    H4 -- "Khong" --> H6["line.total = subTotal + taxAmount"]
    H5 --> H7{"Co shipping option?"}
    H6 --> H7
    H7 -- "Co" --> H8["shippingTax = Taxes.getBreakdown(shippingSubTotal)"]
    H8 --> H9["shippingTaxTotal, shippingTotal ( + tax neu chua inclusive)"]
    H9 --> H10["cart.taxTotal = sum(line.taxAmount) + shippingTaxTotal"]
    H7 -- "Khong" --> H10
    H10 --> H11["cart.taxBreakdown = groupBy(identifier) sum"]

    H11 --> I["Calculate"]
    I --> I1["cart.subTotal = sum(line.subTotal)"]
    I1 --> I2["cart.subTotalDiscounted = sum(line.subTotalDiscounted ?? subTotal)"]
    I2 --> I3["cart.discountTotal = sum(line.discountTotal)"]
    I3 --> I4["cart.total = sum(line.total) + shippingTotal"]
    I4 --> J["cacheProperties() (cart-level, Blink)"]
    J --> Z2["return cart"]
```

### 18.2 Add-to-cart decision

```mermaid
flowchart TD
    A["add(purchasable, qty, meta)"] --> B{"quantity < 1?"}
    B -- "Co" --> BX["CartException: invalid_cart_line_quantity"]
    B -- "Khong" --> C{"quantity > 1.000.000?"}
    C -- "Co" --> CX["CartException: maximum_cart_line_quantity"]
    C -- "Khong" --> D{"purchasable.min_quantity > qty?"}
    D -- "Co" --> DX["CartException: minimum_quantity"]
    D -- "Khong" --> E{"qty % quantity_increment != 0?"}
    E -- "Co" --> EX["CartException: quantity_increment"]
    E -- "Khong" --> F{"canBeFulfilledAtQuantity(qty)?"}
    F -- "Khong" --> FX["CartException: Item is not available at this quantity."]
    F -- "Co" --> G{"purchasable la ProductVariant?"}
    G -- "Khong" --> G1{"purchasable.isPurchasable()?"}
    G1 -- "Khong" --> GX["CartException: line_not_purchasable"]
    G1 -- "Co" --> H
    G -- "Co" --> G2["resolve channel + customer groups"]
    G2 --> G3{"channel && groups khong rong?"}
    G3 -- "Khong" --> H
    G3 -- "Co" --> G4{"product thuoc channel && pivot enabled+purchasable && trong thoi gian?"}
    G4 -- "Khong" --> GX
    G4 -- "Co" --> H

    H{"quantity == 0?"} -- "Co" --> HX["InvalidCartLineQuantityException"]
    H -- "Khong" --> I["GetExistingCartLine: cung purchasable + meta diff rong?"]
    I -- "Co" --> J["existing.quantity += qty"]
    I -- "Khong" --> K["tao line moi (purchasable_type, id, qty, meta)"]
    J --> L["refresh() + recalculate()"]
    K --> L
    L --> M{"PricingManager co gia cho currency?"}
    M -- "Khong" --> MX["MissingCurrencyPriceException"]
    M -- "Co" --> N["return cart"]
```

### 18.3 Order creation guard

```mermaid
flowchart TD
    A["createOrder(allowMultiple, orderIdToUpdate)"] --> B["refresh() + recalculate()"]
    B --> C{"cart.completedOrder ton tai?"}
    C -- "Co" --> CX["CartException: carts.order_exists"]
    C -- "Khong" --> D{"co line purchasable null hoac !isPurchasable()?"}
    D -- "Co" --> DX["CartException: carts.line_unavailable"]
    D -- "Khong" --> E{"cart.billingAddress ton tai?"}
    E -- "Khong" --> EX["CartException: carts.billing_missing"]
    E -- "Co" --> F{"billing pass rules (country_id, first_name, line_one, city, postcode)?"}
    F -- "Khong" --> FX["CartException: MessageBag"]
    F -- "Co" --> G{"cart.isShippable()?"}
    G -- "Khong" --> OK
    G -- "Co" --> H{"getShippingOption() != null?"}
    H -- "Khong" --> HX["CartException: carts.shipping_option_missing"]
    H -- "Co" --> I{"option.collect == true?"}
    I -- "Co" --> OK
    I -- "Khong" --> J{"cart.shippingAddress ton tai?"}
    J -- "Khong" --> JX["CartException: carts.shipping_missing"]
    J -- "Co" --> K{"shipping address pass rules?"}
    K -- "Khong" --> KX["CartException: MessageBag"]
    K -- "Co" --> OK

    OK["CreateOrder::execute (DB transaction)"] --> L{"cart.hasCompletedOrders() && !allowMultiple?"}
    L -- "Co" --> LX["DisallowMultipleCartOrdersException"]
    L -- "Khong" --> M["order = draftOrder(orderIdToUpdate) ?? new Order"]
    M --> N["fill(cart_id, fingerprint)"]
    N --> O["pipeline creation (6 buoc)"]
    O --> P["markAsUsed discount (tru discount da consumed)"]
    P --> Q["forgetConsumedDiscountIds, cart.save()"]
    Q --> R["dispatch MarkAsNewCustomer"]
    R --> S["order.refresh() -> return order"]
```

---

## 19. State diagram — Cart lifecycle

```mermaid
stateDiagram-v2
    [*] --> Empty: CartSession::current(auto_create) / Cart::create
    Empty --> Active: add(purchasable)
    Active --> Active: add / updateLine / remove / addAddress / setShippingOption / calculate
    Active --> Empty: clear() / remove tat ca line
    Active --> Addressed: setShippingAddress + setBillingAddress
    Addressed --> Shippable: setShippingOption
    Shippable --> Calculated: calculate()
    Active --> Calculated: calculate() (khong shipping)
    Calculated --> Calculated: recalculate() (force)
    Calculated --> Merged: MergeCart (source) / AssociateUser override (self)
    Active --> Merged: MergeCart (source)
    Merged --> [*]: prune
    Calculated --> DraftOrdered: createOrder() (placed_at = null)
    DraftOrdered --> DraftOrdered: createOrder() retry (update draft, discount khong tinh lai)
    DraftOrdered --> Placed: payment driver set placed_at
    Placed --> Completed: fulfill / dispatch (ngoai domain)
    DraftOrdered --> Forgotten: CartSession::forget()
    Calculated --> Forgotten: CartSession::forget()
    Forgotten --> [*]: prune (sau prune_interval)
    Placed --> [*]: (cart van ton tai, khong prune vi co order)

    note right of DraftOrdered
        placed_at = null
        fingerprint + total dung de tim draft
        discount da "consumed" theo discount_breakdown
    end note
    note right of Placed
        hasCompletedOrders() = true
        CartSession::current() se tao cart moi
        (neu !allow_multiple_orders_per_cart)
    end note
    note right of Forgotten
        deleted_at != null (soft delete)
        Cart::withTrashed() van thay
    end note
```

---

## 20. Edge cases & error handling

### 20.1 Cart rỗng

| Tình huống | Hành vi |
|---|---|
| `calculate()` trên cart 0 line | Pipeline chạy: `subTotal = 0`, `discountTotal = 0`, `total = 0 + shippingTotal` (0 nếu không shipping), `taxTotal = 0`, `taxBreakdown` rỗng. `isCalculated()` = true |
| `createOrder()` trên cart 0 line | Validator: `completedOrder` null, không line unavailable, billing address vẫn **bắt buộc** → nếu có billing address thì **pass** (không có rule "cart phải có line") → tạo order 0 đồng. **Không có guard cho cart rỗng** |
| `isShippable()` trên cart 0 line | `false` (filter rỗng → count 0) |
| `getEstimatedShipping()` trên cart 0 line | Vẫn trả option rẻ nhất (shipping driver tự quyết định) |
| `fingerprint()` trên cart 0 line | `sha1('' . user_id . currency_id . coupon_code)` |

### 20.2 Quantity 0 / âm

| Input | Kết quả |
|---|---|
| `add($p, 0)` | `CartLineQuantity` fail → `CartException: Expected quantity to be at least "1", "0" found.` |
| `add($p, -1)` | `CartLineQuantity` fail (quantity < 1) → `CartException` |
| `updateLine($id, 0)` | `CartLineQuantity` fail → `CartException` |
| `add($p, 0)` với `validators.add_to_cart = []` (custom) | `AddOrUpdatePurchasable` throw `InvalidCartLineQuantityException` (message rỗng) |
| `add($p, -5)` với validator bị bỏ | Action chấp nhận → quantity âm trong DB (cột unsigned → DB error hoặc wrap tùy DB) |
| `updateLine($id, -5)` với validator bị bỏ | Update trực tiếp → quantity âm (DB unsigned → error) |

### 20.3 Out-of-stock

| Tình huống | Hành vi |
|---|---|
| Thêm quá tồn kho | `CartLineStock` fail → `CartException: Item is not available at this quantity.` |
| `purchasable = 'always'` | Bỏ qua kiểm tra tồn kho |
| `purchasable = 'in_stock'` | `qty <= stock` |
| `purchasable = 'backorder'` | `qty <= stock + backorder` |
| Tồn kho giảm sau khi đã add | `createOrder()` **không** tự kiểm tra stock → phải gọi `validateStock()` riêng |
| Cart có 2 line cùng purchasable (khác meta) | Mỗi line validate riêng với quantity của nó → tổng có thể vượt tồn kho |
| Add dồn (`add` lần 2) | Chỉ validate quantity **mới**, không validate tổng |

### 20.4 Purchasable bị xóa

| Tình huống | Hành vi |
|---|---|
| ProductVariant soft-deleted | `purchasable()` dùng `withTrashed()` → vẫn resolve. `isPurchasable()` false (trashed) → `createOrder` fail `line_unavailable`; `CartLineAvailability` **pass** (không check isPurchasable cho variant) |
| ProductVariant hard-deleted | `$line->purchasable` = null. `CalculateLines` → `$cartLine->unitPrice` null → `Error` (call `unitDecimal()` on null). `ValidateCartForOrderCreation` fail `line_unavailable` với identifier `#lineId`. `CartLineStock` → `Error` (call on null) |
| Product soft-deleted | `isPurchasable()` false → `line_unavailable` |
| Product status != 'published' | `isPurchasable()` false → `line_unavailable` |
| Product bị remove khỏi channel | `CartLineAvailability` fail khi add/update; `createOrder` **không** kiểm tra channel (chỉ `isPurchasable()`) → có thể tạo order cho sản phẩm đã bị remove khỏi channel |

### 20.5 Currency change

| Tình huống | Hành vi |
|---|---|
| `CartSession::setCurrency($usd)` | Update `cart.currency_id`; unset relation `currency` + `lines`; **không** recalculate ngay |
| `cart.calculate()` sau đó | Nếu `isCalculated()` true (total cũ != null) → **short-circuit, không reprice**! Phải gọi `recalculate()` |
| `CartSession::current()` | Gọi `calculate()` (không force) → có thể trả giá cũ |
| Giá không có cho currency mới | `MissingCurrencyPriceException` khi recalculate |
| Discount `fixed_value` theo currency | `AmountOff::applyFixedValue` đọc `$data['fixed_values'][$currency->code]` → 0 nếu không có → discount không áp |
| Test chứng minh | `CartSessionSetCurrencyTest`: sau `setCurrency($usd)` + `calculate()` → `subTotal` = 2500 (đúng). Lý do: `setCurrency` unset relation `lines` → `isCalculated()` đọc `$this->lines` mới (chưa có `total`) → false → tính lại |

> **Quan trọng**: cơ chế "reprice đúng" phụ thuộc **side effect** của `unsetRelation('lines')` khiến `isCalculated()` trả false. Nếu rebuild giữ `isCalculated()` là "cache theo id" thì phải force recalculate khi đổi currency.

### 20.6 Channel change

| Tình huống | Hành vi |
|---|---|
| `CartSession::setChannel($channel)` | Update `channel_id`; **không** unset relation, **không** recalculate |
| `calculate()` sau đó | `isCalculated()` có thể true → **không** reprice/không đổi discount theo channel mới |
| Discount theo channel | `DiscountManager::getDiscounts()` lọc `channel($this->channels)` — `$this->channels` lấy từ `Channel::getDefault()` **không phải** cart channel! (`DiscountManager::getDiscounts` dòng `if ($this->channels->isEmpty() && $defaultChannel = Channel::getDefault())`) → discount áp theo **default channel**, không theo cart channel, trừ khi caller set `Discounts::channel()` trước |
| `CartLineAvailability` | Dùng `cart.channel_id` (đúng) |

> Đây là **bug/limitation** cần quyết định khi rebuild: discount resolution không theo cart channel.

### 20.7 Concurrent order creation

| Tình huống | Hành vi |
|---|---|
| 2 request đồng thời `createOrder()` trên cùng cart | Cả 2 vào `DB::transaction`. Guard `hasCompletedOrders()` chỉ chặn khi đã có order **placed** → cả 2 đều pass. Cả 2 tìm `draftOrder()` — có thể cùng thấy null → cả 2 tạo Order mới → **2 draft order** cho 1 cart. Hoặc cùng thấy 1 draft → cùng update (last write wins) |
| Không có unique constraint | `orders.cart_id` không unique, `orders.fingerprint` không unique |
| Không có row lock | Không `lockForUpdate()` trên cart/order |
| Discount `uses` | 2 request có thể cùng `markAsUsed` → `uses += 2` (không atomic increment, đọc-sửa-ghi) |
| Khuyến nghị rebuild | Dùng unique index `(cart_id) WHERE placed_at IS NULL`, hoặc `SELECT ... FOR UPDATE` trên cart, hoặc idempotency key |

### 20.8 Fingerprint mismatch

| Tình huống | Hành vi |
|---|---|
| Client gửi fingerprint cũ | `checkFingerprint()` throw `FingerprintMismatchException` (message rỗng) |
| Cart chưa calculate khi gọi `fingerprint()` | `subTotal` null → concat '' → fingerprint khác với sau calculate |
| Đổi coupon | Fingerprint đổi (coupon nằm trong hash) |
| Đổi shipping option | Fingerprint **không** đổi (không nằm trong hash) → không phát hiện |
| Đổi address | Fingerprint **không** đổi |
| Đổi tax zone | Fingerprint **không** đổi |
| Đổi meta line | Fingerprint **không** đổi (meta không nằm trong hash) |
| Đổi quantity | Fingerprint đổi |
| Đổi purchasable | Fingerprint đổi |
| Đổi user (login) | Fingerprint đổi |

### 20.9 Cart đã có completed order

| Tình huống | Hành vi |
|---|---|
| `CartSession::current()` với cart có completed order, `allow_multiple_orders_per_cart = false` | Tạo **cart mới** (kể cả `auto_create = false`), ghi session mới. Cart cũ bị bỏ |
| `allow_multiple_orders_per_cart = true` | Dùng lại cart cũ |
| `Cart::createOrder()` trên cart có completed order | Validator `carts.order_exists` → `CartException` (bất kể `allowMultipleOrders`) |
| `Cart::createOrder(allowMultipleOrders: true)` + validator bị bỏ | Pass guard trong action → tạo draft order thứ 2 |
| `Cart::createOrder(orderIdToUpdate: $draftId)` trên cart đã có completed order | Validator vẫn chặn |
| `active()` scope | Cart có completed order **vẫn** được coi là active nếu cũng có draft order (`orWhereHas orders where placed_at null`) |

### 20.10 Merged cart

| Tình huống | Hành vi |
|---|---|
| Truy cập cart đã merge qua session | `fetchOrCreate` **không** kiểm tra `merged_id` → vẫn dùng được nếu session trỏ tới |
| `unmerged()` scope | Loại cart có `merged_id` (kể cả self-merge) |
| Prune | `WhereNotMerged` loại cart đã merge; cart đích prune đệ quy cart merged vào nó |
| Merge cart đã merge | Vẫn merge được (không guard) |
| Merge 2 lần cùng source | Quantity bị cộng 2 lần (không idempotent) |

### 20.11 Các edge case khác

| Tình huống | Hành vi |
|---|---|
| `CartSession::getShippingOptions()` khi chưa có cart | `current()` → null → `ShippingManifest::getOptions(null)` → `TypeError` |
| `setShippingOption()` khi chưa có shipping address | `ShippingOptionValidator` → `CartException: No shipping address on cart` |
| `addAddress()` với `type` tùy ý (`'foo'`) | Chấp nhận (không validate enum) → tạo address type `foo`; `shippingAddress()`/`billingAddress()` không thấy |
| 2 shipping address (tạo trực tiếp qua `addresses()->create`) | `shippingAddress()` trả address **đầu tiên** (không order by) → không xác định |
| `updateLine()` với `cartLineId` của cart khác | Action update trực tiếp theo id → **có thể sửa cart khác** (validator mặc định không chặn) |
| `remove()` với `cartLineId` của cart khác | `CartLineIdMismatchException` |
| `associate()` user không thuộc customer của cart | `\Exception('Invalid user')` |
| `setCustomer()` customer không thuộc user của cart | `\Exception('Invalid customer')` |
| `setTaxZone(null)` | Dissociate + save + recalculate → quay về address-derived zone |
| `setTaxZone($zone, refresh: false)` | Chỉ set quan hệ in-memory, không save, không recalculate |
| `getEstimatedShipping()` khi tất cả option đều `collect` | `filter()` rỗng → `first()` = null → trả null, không set override |
| `ShippingManifest::addOptions()` trùng identifier | Không dedupe (khác `addOption`) → `getOption()` trả cái đầu tiên khớp |
| `ShippingManifest` singleton tích lũy giữa các cart trong 1 request | Options của cart A vẫn còn khi tính cart B (nếu modifier không clear) |
| `Cart::clear()` | Hard delete lines, không xóa addresses/shipping option/coupon |
| `Cart::forget(delete: false)` | Chỉ xóa session, cart còn `deleted_at = null` |
| `Cart::forget()` khi session trỏ cart đã bị xóa cứng | `Cart::destroy($id)` không tìm thấy → no-op |
| `prices_inc_tax` thay đổi giữa 2 lần calculate | `recalculate()` cho kết quả khác (test shipping chứng minh: total 720 → 600) |
| `unit_quantity > 1` | `subTotal` bị truncate sai (xem 7.1) — mất tiền lẻ |
| `CartLine::refresh()` | `Error` do `taxBreakdown` typed property không default (xem 3.3) |
| Cart có line nhưng `purchasable` null trong `CalculateTax` | `$cartLine->purchasable->getUnitQuantity()` → `Error` |
| `Cart::isShippable()` với purchasable null | `Error` (call `isShippable()` on null) |

---

## 21. Events & extension points

### 21.1 Events (Laravel)

| Event | Nơi phát | Payload |
|---|---|---|
| `Illuminate\Auth\Events\Login` | Laravel auth | `user` → `CartSessionAuthListener::login()` |
| `Illuminate\Auth\Events\Logout` | Laravel auth | `user` → `CartSessionAuthListener::logout()` |
| `eloquent.retrieved: Cart` / `CartLine` / `CartAddress` | Eloquent | `CachesProperties::restoreProperties()` |
| `eloquent.created/updated/deleted/saved` | Eloquent | `LogsActivity` (Spatie) ghi activity log cho Cart/CartLine/CartAddress |
| `Lunar\Events\PaymentAttemptEvent` | Payment domain (ngoài cart) | — |

**Không có** cart-specific event (`CartUpdated`, `CartMerged`, `OrderCreatedFromCart`) trong core. Đây là gap lớn khi rebuild nếu cần hook.

### 21.2 Jobs

| Job | Trigger | Queue |
|---|---|---|
| `Lunar\Jobs\Orders\MarkAsNewCustomer` | `CreateOrder::execute` | `ShouldQueue`, `$tries = 1` |

### 21.3 Extension points (theo thứ tự quan trọng)

| # | Extension point | Cách override | File |
|---|---|---|---|
| 1 | **Model** (Cart, CartLine, CartAddress) | `ModelManifest::replace(Contracts\Cart::class, MyCart::class)` | `Base/ModelManifest.php` |
| 2 | **Cart pipelines** | `config('lunar.cart.pipelines.cart')` | `config/cart.php:66` |
| 3 | **Cart line pipelines** | `config('lunar.cart.pipelines.cart_lines')` | `config/cart.php:78` |
| 4 | **Cart actions** | `config('lunar.cart.actions.*')` (7 key) | `config/cart.php:92` |
| 5 | **Cart validators** | `config('lunar.cart.validators.*')` (6 key) | `config/cart.php:111` |
| 6 | **Order creation pipelines** | `config('lunar.orders.pipelines.creation')` | `config/orders.php:116` |
| 7 | **Cart prune pipelines** | `config('lunar.cart.prune_tables.pipelines')` | `config/cart.php:171` |
| 8 | **Fingerprint generator** | `config('lunar.cart.fingerprint_generator')` | `config/cart.php:36` |
| 9 | **Auth policy** | `config('lunar.cart.auth_policy')` = `merge`/`override` | `config/cart.php:48` |
| 10 | **Eager load** | `config('lunar.cart.eager_load')` | `config/cart.php:147` |
| 11 | **Shipping options** | `app(ShippingModifiers::class)->add(MyModifier::class)` | `Base/ShippingModifiers.php` |
| 12 | **Shipping option resolver** | `ShippingManifest::getOptionUsing(fn($cart, $id) => ...)` | `Base/ShippingManifest.php:73` |
| 13 | **Cart line modifiers** | `app(CartLineModifiers::class)->add(MyModifier::class)` — chỉ chạy qua `CalculateLineSubtotal` (không nằm trong pipeline mặc định) | `Base/CartLineModifiers.php` |
| 14 | **Macros** | `Cart::macro('foo', fn() => ...)` (trait `HasMacros`) | `Base/Traits/HasMacros.php` |
| 15 | **Activity log** | `Cart::addActivitylogExcept([...])` | `Base/Traits/LogsActivity.php` |
| 16 | **Discount types** | `Discounts::addType(MyType::class)` | `Managers/DiscountManager.php` |
| 17 | **Tax driver** | `config('lunar.taxes.driver')` + `TaxManager::extend()` | `Managers/TaxManager.php` |
| 18 | **Pricing pipeline** | `config('lunar.pricing.pipelines')` | `config/pricing.php:37` |

### 21.4 `CartLineModifier` — trạng thái thực tế

```php
abstract class CartLineModifier {
    public function calculating(CartLineContract $cartLine, Closure $next): CartLineContract;
    public function calculated(CartLineContract $cartLine, Closure $next): CartLineContract;
    public function subtotalled(CartLineContract $cartLine, Closure $next): CartLineContract;
}
```
- Chỉ `subtotalled` được gọi, và **chỉ** từ `CalculateLineSubtotal` (action legacy, không nằm trong pipeline mặc định).
- `calculating` / `calculated` **không được gọi ở đâu** trong core.
- `CartLineModifiers::remove($modifier)` dùng `forget($modifier)` — sai (forget theo key, không theo value) → **remove không hoạt động**.
- Khi rebuild: nên implement đầy đủ 3 hook trong pipeline (trước/sau subtotal, sau calculate) hoặc bỏ hẳn.

### 21.5 Observers

`CartObserver` **không tồn tại** trong core (dù CONTEXT.md đề cập). Không có observer nào cho Cart/CartLine/CartAddress. Chỉ có `LogsActivity` + `CachesProperties::retrieved`.

---

## 22. Bảng tra cứu nhanh (rebuild checklist)

### 22.1 Message/exception map

| Exception | Message | Throw từ |
|---|---|---|
| `CartException` | message đầu tiên của MessageBag (+ `" (and N more errors)"`) | `BaseValidator::fail()` |
| `CartLineIdMismatchException` | `This cart line does not belong to this cart` | `RemovePurchasable` |
| `InvalidCartLineQuantityException` | (rỗng) | `AddOrUpdatePurchasable` khi `!$quantity` |
| `MaximumCartLineQuantityException` | (rỗng) | Không dùng trong core (chỉ có class) |
| `DisallowMultipleCartOrdersException` | `Carts can only have one order associated to them.` | `CreateOrder` |
| `FingerprintMismatchException` | (rỗng) | `Cart::checkFingerprint` |
| `CustomerNotBelongsToUserException` | (rỗng) | `StorefrontSessionManager::setCustomer` |
| `MissingCurrencyPriceException` | `No price for currency ":currency" exists` | `PricingManager` |
| `\Exception('Invalid user')` | — | `Cart::associate` |
| `\Exception('Invalid customer')` | — | `Cart::setCustomer` |

### 22.2 Lang keys (`resources/lang/en/exceptions.php`)

| Key | Message |
|---|---|
| `invalid_cart_line_quantity` | `Expected quantity to be at least "1", ":quantity" found.` |
| `maximum_cart_line_quantity` | `Quantity cannot exceed :quantity.` |
| `minimum_quantity` | `You must add a minimum of :quantity items.` |
| `quantity_increment` | `Quantity :quantity must be in increments of :increment` |
| `cart_line_id_mismatch` | `This cart line does not belong to this cart` |
| `carts.invalid_action` | `The cart action was invalid` |
| `carts.shipping_missing` | `A shipping address is required` |
| `carts.billing_missing` | `A billing address is required` |
| `carts.billing_incomplete` | `The billing address is incomplete` |
| `carts.order_exists` | `An order for this cart already exists` |
| `carts.shipping_option_missing` | `Missing Shipping Option` |
| `carts.line_unavailable` | `A line in this cart is no longer available (:identifier)` |
| `carts.line_not_purchasable` | `:identifier cannot be purchased in this channel or by your customer group` |
| `missing_currency_price` | `No price for currency ":currency" exists` |
| `disallow_multiple_cart_orders` | `Carts can only have one order associated to them.` |
| `non_purchasable_item` | `The ":class" model does not implement the purchasable interface.` |

**Hardcode (không i18n)**:
- `Item is not available at this quantity.` (`CartLineStock`)
- `Unable to set shipping option on null` (`ShippingOptionValidator`)
- `No shipping address on cart` (`ShippingOptionValidator`)
- `Invalid user` / `Invalid customer` (`Cart`)

### 22.3 Config keys đầy đủ

| Key | Default | Ý nghĩa |
|---|---|---|
| `lunar.cart.fingerprint_generator` | `GenerateFingerprint::class` | |
| `lunar.cart.auth_policy` | `'merge'` | `merge` \| `override` |
| `lunar.cart.pipelines.cart` | 6 class | |
| `lunar.cart.pipelines.cart_lines` | `[GetUnitPrice::class]` | |
| `lunar.cart.actions.add_to_cart` | `AddOrUpdatePurchasable` | |
| `lunar.cart.actions.get_existing_cart_line` | `GetExistingCartLine` | |
| `lunar.cart.actions.update_cart_line` | `UpdateCartLine` | |
| `lunar.cart.actions.remove_from_cart` | `RemovePurchasable` | |
| `lunar.cart.actions.add_address` | `AddAddress` | |
| `lunar.cart.actions.set_shipping_option` | `SetShippingOption` | |
| `lunar.cart.actions.order_create` | `CreateOrder` | |
| `lunar.cart.actions.associate_user` | `AssociateUser` (không có trong config file, dùng default trong code) | |
| `lunar.cart.validators.add_to_cart` | 3 class | |
| `lunar.cart.validators.update_cart_line` | 3 class | |
| `lunar.cart.validators.remove_from_cart` | `[]` | |
| `lunar.cart.validators.set_shipping_option` | `[ShippingOptionValidator]` | |
| `lunar.cart.validators.order_create` | `[ValidateCartForOrderCreation]` | |
| `lunar.cart.validators.add_address` | (không có key → `[]`) | |
| `lunar.cart.eager_load` | 8 relation | |
| `lunar.cart.prune_tables.enabled` | `false` | **Không được đọc trong code** |
| `lunar.cart.prune_tables.pipelines` | 3 class | |
| `lunar.cart.prune_tables.prune_interval` | `90` | ngày |
| `lunar.cart_session.session_key` | `'lunar_cart'` | |
| `lunar.cart_session.auto_create` | `false` | |
| `lunar.cart_session.allow_multiple_orders_per_cart` | `false` | |
| `lunar.cart_session.delete_on_forget` | `true` | |
| `lunar.pricing.stored_inclusive_of_tax` | `env('LUNAR_STORE_INCLUSIVE_OF_TAX', false)` | |
| `lunar.orders.draft_status` | `'awaiting-payment'` | |
| `lunar.orders.pipelines.creation` | 6 class | |
| `lunar.orders.reference_format` | prefix null, pad left, '0', length 8 | |

### 22.4 Thứ tự thực thi chuẩn (golden path)

```
1. CartSession::current()                    -> cart (create neu can)
2. cart.add(variant, 1)                      -> validate -> action -> refresh -> recalculate
3. cart.setShippingAddress([...])            -> clear tax zone -> delete old -> create
4. cart.setBillingAddress([...])             -> delete old -> create
5. cart.setShippingOption($option)           -> validate -> save identifier -> recalculate
6. cart.getShippingOption()                  -> resolve tu manifest
7. cart.calculate()                          -> pipeline 6 buoc
8. cart.canCreateOrder()                     -> bool
9. cart.checkFingerprint($clientFp)          -> throw neu mismatch
10. cart.validateStock()                     -> throw neu thieu hang
11. cart.createOrder()                       -> draft order
12. (payment driver) order.update(placed_at) -> completed
13. CartSession::createOrder()               -> forget (soft delete cart)
```

---

## 23. Open questions (cần quyết định khi rebuild)

1. **`unit_quantity` truncation**: `CalculateLines` truncate `unitPrice/unitQty*qty` → mất tiền lẻ. Giữ bug-compatible hay sửa? (Ảnh hưởng test `CartTest::can calculate the cart` mong đợi `subTotal = 103`.)
2. **`allowMultipleOrders` vô dụng**: `ValidateCartForOrderCreation` chặn trước. Có nên truyền flag vào validator không?
3. **`completed_at` / `order_id` trên carts**: legacy, không dùng. Bỏ khỏi schema hay giữ để tương thích?
4. **`cart_line_discount` pivot**: không được ghi. Bỏ hay implement (lưu discount theo line)?
5. **`prune_tables.enabled`**: không được đọc. Có nên guard command theo flag?
6. **Discount theo channel**: `DiscountManager` dùng `Channel::getDefault()` thay vì `cart.channel_id`. Sửa hay giữ?
7. **`UpdateCartLine` không kiểm tra ownership**: có nên thêm validator mặc định?
8. **Fingerprint**: thêm separator + HMAC + bao gồm shipping/address/tax zone?
9. **Concurrent order creation**: thêm unique index `(cart_id) WHERE placed_at IS NULL` + row lock?
10. **`CartLineModifier`**: `calculating`/`calculated` không được gọi, `remove()` sai. Implement đầy đủ hay bỏ?
11. **`CartLine::$taxBreakdown` typed non-nullable**: đổi thành nullable để tránh `Error` khi `refresh()`/`cacheProperties()`.
12. **`thenReturn(closure)`**: closure bị bỏ qua — có nên gọi `cacheProperties()` cho line thật không (performance vs correctness)?
13. **Empty cart order**: có nên chặn `createOrder()` khi 0 line?
14. **`CartSession::getShippingOptions()` với null cart**: throw `TypeError` — nên trả collection rỗng?
15. **`setChannel` không recalculate**: có nên recalculate ngay (giống `setCurrency` unset relation)?
16. **`ShippingManifest` singleton tích lũy options**: có nên `clearOptions()` đầu mỗi `getOptions()`?
17. **`MergeCart` so sánh `json_encode(meta)`**: không ổn định theo thứ tự key. Dùng `Arr::diff` như `GetExistingCartLine`?
18. **`MergeCart` không so `purchasable_type`**: có thể merge sai. Thêm điều kiện?
19. **`validateStock()` không tự động**: có nên gọi trong `createOrder()`?
20. **`Cart::isCalculated()` short-circuit**: có nên track "dirty" flag thay vì dựa vào `total != null`?

---

## 24. Phụ lục — mapping file → trách nhiệm

| File | Trách nhiệm |
|---|---|
| `src/Models/Cart.php` | Aggregate root: relations, scopes, mutation API, calculate, createOrder, fingerprint, tax zone |
| `src/Models/CartLine.php` | Line entity: purchasable morph, taxClass through, runtime prices |
| `src/Models/CartAddress.php` | Address entity (shipping/billing), runtime shipping prices |
| `src/Models/Contracts/Cart.php` | Interface Cart (hợp đồng cho override) |
| `src/Models/Contracts/CartLine.php` | Interface CartLine |
| `src/Models/Contracts/CartAddress.php` | Interface CartAddress |
| `src/Managers/CartSessionManager.php` | Session ↔ cart, create, forget, channel/currency, estimate, createOrder, proxy |
| `src/Managers/StorefrontSessionManager.php` | Storefront context (channel/currency/customer group/customer) |
| `src/Base/CartSessionInterface.php` | Interface CartSession |
| `src/Base/StorefrontSessionInterface.php` | Interface StorefrontSession |
| `src/Actions/Carts/AddOrUpdatePurchasable.php` | Thêm/cộng dồn line |
| `src/Actions/Carts/GetExistingCartLine.php` | Match line theo purchasable + meta |
| `src/Actions/Carts/UpdateCartLine.php` | Update quantity/meta |
| `src/Actions/Carts/RemovePurchasable.php` | Xóa line (có ownership check) |
| `src/Actions/Carts/AddAddress.php` | Replace address theo type |
| `src/Actions/Carts/SetShippingOption.php` | Lưu identifier shipping option |
| `src/Actions/Carts/CreateOrder.php` | Transaction tạo/update draft order + pipeline + discount usage |
| `src/Actions/Carts/MergeCart.php` | Merge lines giữa 2 cart |
| `src/Actions/Carts/AssociateUser.php` | Gán user + policy merge/override |
| `src/Actions/Carts/GenerateFingerprint.php` | sha1 hash trạng thái cart |
| `src/Actions/Carts/CalculateLine.php` | Legacy per-line calculator (không dùng) |
| `src/Actions/Carts/CalculateLineSubtotal.php` | Legacy subtotal + CartLineModifiers (không dùng) |
| `src/Pipelines/Cart/CalculateLines.php` | Bước 1: unit price + subtotal |
| `src/Pipelines/Cart/ApplyShipping.php` | Bước 2: shipping breakdown |
| `src/Pipelines/Cart/CalculateShippingSubTotal.php` | Bước 3: shipping sub total |
| `src/Pipelines/Cart/ApplyDiscounts.php` | Bước 4: reset + apply discounts |
| `src/Pipelines/Cart/CalculateTax.php` | Bước 5: tax line + shipping + breakdown |
| `src/Pipelines/Cart/Calculate.php` | Bước 6: tổng hợp cart totals |
| `src/Pipelines/CartLine/GetUnitPrice.php` | Resolve unit price qua PricingManager |
| `src/Pipelines/CartPrune/PruneAfter.php` | Lọc cart cũ |
| `src/Pipelines/CartPrune/WithoutOrders.php` | Lọc cart chưa có order |
| `src/Pipelines/CartPrune/WhereNotMerged.php` | Lọc cart chưa merge |
| `src/Validation/CartLine/CartLineQuantity.php` | Rule quantity |
| `src/Validation/CartLine/CartLineStock.php` | Rule tồn kho |
| `src/Validation/CartLine/CartLineAvailability.php` | Rule channel/customer group |
| `src/Validation/Cart/ShippingOptionValidator.php` | Rule set shipping option |
| `src/Validation/Cart/ValidateCartForOrderCreation.php` | Rule tạo order |
| `src/Validation/BaseValidator.php` | Base validate + fail/pass |
| `src/Base/CartLineModifier.php` | Abstract modifier (3 hook) |
| `src/Base/CartLineModifiers.php` | Registry modifier |
| `src/Base/ShippingManifest.php` | Registry + resolve shipping option |
| `src/Base/ShippingModifiers.php` | Registry shipping modifier |
| `src/DataTypes/ShippingOption.php` | Shipping option như một Purchasable |
| `src/Base/ValueObjects/Cart/*.php` | DiscountBreakdown, DiscountBreakdownLine, FreeItem, Promotion, ShippingBreakdown, ShippingBreakdownItem, TaxBreakdown, TaxBreakdownAmount |
| `src/Exceptions/Carts/*.php` | CartException + 6 subclass (chủ yếu để phân loại) |
| `src/Exceptions/{CartLineIdMismatch,DisallowMultipleCartOrders,InvalidCartLineQuantity,MaximumCartLineQuantity,FingerprintMismatch}Exception.php` | Exception cụ thể |
| `src/Console/Commands/PruneCarts.php` | Command prune |
| `src/Listeners/CartSessionAuthListener.php` | Login/logout hook |
| `src/Jobs/Orders/MarkAsNewCustomer.php` | Đánh dấu khách mới |
| `config/cart.php` | Toàn bộ cấu hình cart |
| `config/cart_session.php` | Cấu hình session |
| `config/orders.php` | Draft status + creation pipeline |
| `config/pricing.php` | `stored_inclusive_of_tax` |
