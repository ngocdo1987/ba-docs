# 03 — Pricing, Discount, Tax, Currency (Money Engine)

> Đặc tả BA reverse-engineer từ Lunar PHP `packages/core`.
> Mọi tham chiếu `file:line` lấy từ source hiện tại. Tài liệu này là đầu vào duy nhất cho team rebuild.

---

## Mục lục

- [0. Tổng quan, actors, entry points, use cases](#0-tổng-quan-actors-entry-points-use-cases)
- [1. Biểu diễn tiền (Money representation)](#1-biểu-diễn-tiền-money-representation)
- [2. Currency](#2-currency)
- [3. Price model](#3-price-model)
- [4. PricingManager](#4-pricingmanager)
- [5. Price breaks (giá theo số lượng)](#5-price-breaks-giá-theo-số-lượng)
- [6. Customer group pricing](#6-customer-group-pricing)
- [7. Discount model](#7-discount-model)
- [8. Discountable](#8-discountable)
- [9. DiscountManager](#9-discountmanager)
- [10. AbstractDiscountType](#10-abstractdiscounttype)
- [11. AmountOff](#11-amountoff)
- [12. BuyXGetY](#12-buyxgety)
- [13. Tax engine](#13-tax-engine)
- [14. Tax inclusive vs exclusive](#14-tax-inclusive-vs-exclusive)
- [15. CouponValidator](#15-couponvalidator)
- [16. Price formatter](#16-price-formatter)
- [17. Validation rules & exception messages](#17-validation-rules--exception-messages)
- [17bis. Data model — bảng & cột](#17bis-data-model--bảng--cột)
- [18. Sequence diagrams](#18-sequence-diagrams)
- [19. Flowcharts](#19-flowcharts)
- [20. State diagram — Discount status](#20-state-diagram--discount-status)
- [21. Edge cases](#21-edge-cases)
- [22. Events & extension points](#22-events--extension-points)
- [23. Open questions](#23-open-questions)

---

## 0. Tổng quan, actors, entry points, use cases

### 0.1 Thành phần của money engine

| Thành phần | Class | Vai trò |
|---|---|---|
| Giá trị tiền | `Lunar\DataTypes\Price` | Value object bất biến (trên thực tế mutable qua clone), bọc `int` minor units + `Currency` + `unitQty` |
| Định dạng | `Lunar\Pricing\DefaultPriceFormatter` | `decimal()`, `unitDecimal()`, `formatted()`, `unitFormatted()` |
| Lưu giá | `Lunar\Models\Price` | Polymorphic price row theo currency / customer group / min_quantity |
| Resolve giá | `Lunar\Managers\PricingManager` | Chọn 1 price row cho purchasable theo currency, group, qty |
| Tiền tệ | `Lunar\Models\Currency` | `decimal_places`, `factor`, `exchange_rate`, default |
| Giảm giá | `Lunar\Managers\DiscountManager` + `Lunar\DiscountTypes\*` | Query discount áp dụng, chạy từng type |
| Thuế | `Lunar\Managers\TaxManager` + `Lunar\Drivers\SystemTaxDriver` | Resolve tax zone, tính breakdown |
| Zone thuế | `Lunar\Actions\Taxes\GetTaxZone*` | postcode → state → country → default |
| Coupon | `Lunar\Base\Validation\CouponValidator` | Validate mã coupon |
| Tổng hợp cart | `Lunar\Pipelines\Cart\*` | Tính line, discount, tax, total |

### 0.2 Actors & entry points

| Actor / Entry point | Kiểu | Ghi chú |
|---|---|---|
| `Lunar\Facades\Pricing` | Facade → `PricingManagerInterface` | `bind` (transient), mỗi lần resolve là instance mới |
| `Lunar\Facades\Discounts` | Facade → `DiscountManagerInterface` | `singleton` — state (memo discount) sống suốt request |
| `Lunar\Facades\Taxes` | Facade → `TaxManagerInterface` | `singleton`, driver `system` |
| `Purchasable::pricing()` | `HasPrices` trait | `Pricing::for($this)` |
| `Cart::calculate()` / `Cart::recalculate()` | Model | Chạy cart pipeline; `calculate()` bỏ qua nếu đã calculated |
| `Cart::setTaxZone(?TaxZone, bool $refresh = true)` | Model | Override tax zone cho toàn cart, lưu `carts.tax_zone_id` |
| `Discounts::apply($cart)` | Manager | Được gọi bởi `ApplyDiscounts` pipeline |
| `Discounts::validateCoupon($code)` | Manager | Dùng khi user nhập coupon |
| `Discount::getType()` | Model | `app($type)->with($discount)` |
| Admin Filament | `packages/admin` | CRUD currency, tax zone/rate, discount; không thuộc engine |

**Auth:** pricing không bắt buộc auth. `PricingManager::__construct()` chỉ tự gán user khi `Auth::check() && is_lunar_user(Auth::user())` (`PricingManager.php:44-49`). `is_lunar_user()` kiểm tra trait `LunarUser` (`helpers.php:7-12`).

### 0.3 Use cases

| ID | Tên | Precondition | Main flow | Postcondition |
|---|---|---|---|---|
| UC-PRC-01 | Lấy giá bán cho purchasable | Purchasable có ≥1 price row cho currency | `Pricing::for($p)->currency($c)->qty($q)->customerGroups($g)->get()` → `PricingResponse` | `matched` là price row thắng |
| UC-PRC-02 | Lấy giá guest | Không user | `get()` fallback default currency + default customer group | `matched` = base/price break |
| UC-PRC-03 | Lấy giá theo customer group | User có customer → customer group | `get()` override groups từ user | Group price thắng base |
| UC-PRC-04 | Lấy giá theo số lượng | `qty >= min_quantity` của break | `get()` chọn break rẻ nhất thoả | `matched` = break |
| UC-PRC-05 | Thiếu giá cho currency | Không có price row `currency_id` | `get()` throw `MissingCurrencyPriceException` | Caller phải xử lý |
| UC-CUR-01 | Tạo currency mới | Admin tạo currency | Observer dispatch job `CreateCurrencyPrices` | Sinh price rows cho currency mới từ default currency |
| UC-CUR-02 | Đổi default currency | Admin set `default=true` | Observer `ensureOnlyOneDefault` | Chỉ 1 default |
| UC-DSC-01 | Liệt kê discount khả dụng cho cart | Cart có lines | `Discounts::getDiscounts($cart)` | Collection discount active/usable/match channel/group/coupon/scope |
| UC-DSC-02 | Áp discount vào cart | Cart đã có line + subTotal | `Discounts::apply($cart)` | `line.discountTotal`, `line.subTotalDiscounted`, `cart.discountBreakdown`, `cart.discounts` |
| UC-DSC-03 | Validate coupon | User nhập coupon | `Discounts::validateCoupon($code)` | bool |
| UC-DSC-04 | Áp fixed amount off | Discount type `AmountOff`, `fixed_value=true` | `applyFixedValue` | Phân bổ đều theo tỷ lệ, spill phần dư |
| UC-DSC-05 | Áp percentage off | Discount type `AmountOff`, `fixed_value=false` | `applyPercentage` | Mỗi line giảm `round(subTotal * pct/100)` |
| UC-DSC-06 | Buy X Get Y | Discount type `BuyXGetY` | `apply` | Reward line được giảm giá, `cart.freeItems` |
| UC-DSC-07 | Tự động thêm reward | `automatically_add_rewards=true` | `processAutomaticRewards` | Tạo/cộng line mới, lưu DB |
| UC-TAX-01 | Tính thuế 1 line | Cart line có purchasable + tax class | `Taxes::...->getBreakdown($subTotal)` | `TaxBreakdown` |
| UC-TAX-02 | Resolve tax zone | Address có postcode/state/country | `GetTaxZone::execute($address)` | `TaxZone` |
| UC-TAX-03 | Override tax zone | Cart có `tax_zone_id` | `setTaxZone($cart->taxZone)` | Driver dùng zone override |
| UC-TAX-04 | Tính thuế shipping | Cart có shipping option | `CalculateTax` gọi driver với `purchasable = shippingOption` | `cart.shippingTaxTotal` |
| UC-ORD-01 | Đánh dấu discount đã dùng | Tạo draft order | `CreateOrder` gọi `markAsUsed` | `discount.uses++`, ghi `discount_user` |

### 0.4 Cấu hình liên quan

`config/pricing.php`:

```php
'stored_inclusive_of_tax' => env('LUNAR_STORE_INCLUSIVE_OF_TAX', false),
'formatter' => DefaultPriceFormatter::class,
'pipelines' => [ /* App\Pipelines\Pricing\Example::class */ ],
```

`config/discounts.php`:

```php
'coupon_validator' => CouponValidator::class,
```

`config/taxes.php`:

```php
'driver' => 'system',
```

Tất cả được merge vào `lunar.*` bởi `LunarServiceProvider` (`mergeConfigFrom(config/$config.php, "lunar.$config")`).

---

## 1. Biểu diễn tiền (Money representation)

### 1.1 Nguyên tắc cốt lõi

- **Mọi giá trị tiền lưu trong DB là `int` minor units** (cents/pence). Không dùng float trong DB.
- `prices.price` và `prices.compare_price` là `unsignedBigInteger` (`2022_11_13_110447_update_prices_on_prices_table.php`).
- `DataTypes\Price` **bắt buộc** `int`, ném `InvalidDataTypeValueException` nếu không phải (`DataTypes/Price.php:16-26`):

```php
if (! is_int($value)) {
    throw new InvalidDataTypeValueException(
        'Value was "'.(gettype($value)).'" expected "int"'
    );
}
```

- `Price` value object **không** tự validate currency hay unitQty.
- `Price` là **mutable** trên thực tế: `Price::priceExTax()` clone rồi gán `->value`, `AmountOff` tạo `new Price(...)` mỗi lần.

### 1.2 `Currency.decimal_places` và `Currency.factor`

`Currency::getFactorAttribute()` (`Currency.php:73-86`):

```php
if ($this->decimal_places < 1) {
    return 1;
}
return sprintf("1%0{$this->decimal_places}d", 0);
```

| `decimal_places` | `factor` (string) | Ý nghĩa |
|---:|---:|---|
| 0 | `"1"` | JPY, KRW, VND (không phần lẻ) |
| 2 | `"100"` | GBP, USD, EUR |
| 3 | `"1000"` | KWD, BHD, TND |
| 4 | `"10000"` | một số tiền tệ siêu lẻ |

Công thức:

```
decimal_value = int_value / factor
int_value     = round(decimal_value * factor)
```

`factor` trả về **string** (trừ trường hợp `< 1` trả `int 1`, PHP weak mode ép về string khi dùng trong phép chia).

### 1.3 `DataTypes\Price` API

`src/DataTypes/Price.php`

| Thành phần | Kiểu | Ghi chú |
|---|---|---|
| `$value` | `int` | minor units |
| `$currency` | `Lunar\Models\Contracts\Currency` | Bắt buộc |
| `$unitQty` | `int` | Mặc định `1`; số đơn vị cơ bản trong 1 đơn giá (ví dụ 1000g) |
| `decimal(bool $rounding = true)` | `float` | `value / factor`, round theo `decimal_places` |
| `unitDecimal(bool $rounding = true)` | `float` | `value / factor / unitQty` |
| `formatted(...)` | `mixed` | Ủy quyền formatter |
| `unitFormatted(...)` | `mixed` | Ủy quyền formatter |
| `__get($name)` | magic | Nếu có method cùng tên → gọi method (cho phép `$price->decimal`) |
| `__toString()` | `string` | Trả `(string) $value` (weak mode ép int → string) |

`Price` lấy formatter qua container:

```php
app(config('lunar.pricing.formatter', DefaultPriceFormatter::class), [
    'value' => $this->value,
    'currency' => $this->currency,
    'unitQty' => $this->unitQty,
]);
```

→ **Extension point:** đổi `lunar.pricing.formatter` để thay toàn bộ cách format.

### 1.4 `Base\Casts\Price` — cast DB ↔ DataTypes

`src/Base/Casts/Price.php:22-60`

```php
public function get($model, $key, $value, $attributes)
{
    $currency = $model->currency ?: Currency::getDefault();

    if (! is_null($value)) {
        $value = preg_replace('/[^0-9]/', '', $value);   // BÓC HẾT ký tự không phải số
    }

    Validator::make([$key => $value], [$key => 'nullable|numeric'])->validate();

    return new PriceDataType(
        (int) $value,
        $currency,
        $model->priceable->unit_quantity ?? $model->unit_quantity ?? 1,
    );
}

public function set($model, $key, $value, $attributes)
{
    return [$key => $value];
}
```

Hệ quả quan trọng:

1. **Dấu âm bị mất**: `preg_replace('/[^0-9]/', '', '-100')` → `'100'`. Giá âm không thể đọc qua cast.
2. Chuỗi `"1,234"` → `"1234"`; `"12.34"` → `"1234"` (dấu chấm bị bỏ). DB phải lưu int thuần.
3. `unitQty` lấy từ `priceable->unit_quantity` trước, rồi `model->unit_quantity`, rồi `1`. Nếu `priceable` null → PHP 8 warning "Attempt to read property on null", trả `null` → fallback `model->unit_quantity` → `1`. Đây là edge case khi load Price row mồ côi (không fatal nhưng bẩn log).
4. `set()` trả nguyên `$value`; caller phải truyền `int` (ví dụ `$price->price = 1000`). Truyền `DataTypes\Price` sẽ lưu object → DB error. Cast này chỉ dùng để `get`.

### 1.5 Quy tắc làm tròn

PHP `round()` mặc định `PHP_ROUND_HALF_UP` (0.5 → lên, xa 0). Không dùng banker's rounding.

| Vị trí | Công thức | File |
|---|---|---|
| Cart line subTotal | `round(unitPrice.unitDecimal(false) * factor * qty, decimal_places)` | `CalculateLines.php:32-34` |
| `Price::priceExTax` | `round(value / (1 + taxRate))` | `Price.php:91` |
| `Price::priceIncTax` | `round(value * (1 + taxRate))` | `Price.php:108` |
| `Price::comparePriceIncTax` | `round(compare_value * (1 + taxRate))` | `Price.php:125` |
| Tax exclusive amount | `round(subTotal * percentage / 100)` | `SystemTaxDriver.php:172` |
| Tax inclusive ex-price | `round(subTotal / (1 + totalPct))` | `SystemTaxDriver.php:127` |
| Tax inclusive non-last amount | `round(priceExTax * percentage / 100)` | `SystemTaxDriver.php:145` |
| Tax inclusive last amount | `subTotal - priceExTax - taxTally` (không round) | `SystemTaxDriver.php:142` |
| AmountOff percentage | `round(subTotal * pct / 100)` | `AmountOff.php:245` |
| AmountOff fixed per line | `floor(subTotal * (value / linesSubtotal))` | `AmountOff.php:75` |
| CreateCurrencyPrices | `ROUND(price * exchange_rate)` (SQL) | `CreateCurrencyPrices.php:16-17` |
| SyncPriceCurrencies | `value * exchange_rate` (không round tường minh, DB int cast) | `SyncPriceCurrencies.php` |

**Nguyên tắc vàng:** làm tròn ở **từng bước nhỏ** (per line, per tax amount), không cộng dồn float rồi round cuối. Vì vậy tổng các phần có thể lệch 1 minor unit so với tính trên tổng — engine bù bằng "last amount correction" trong tax inclusive default zone.

### 1.6 `prices_inc_tax()`

`src/helpers.php:15-20`:

```php
function prices_inc_tax()
{
    return config('lunar.pricing.stored_inclusive_of_tax', false);
}
```

- `true`: giá nhập vào DB **đã bao gồm thuế**.
- `false` (mặc định): giá nhập vào DB **chưa bao gồm thuế**.

Đây là **global switch**, không phải per tax zone. `TaxZone.price_display` (`tax_inclusive` / `tax_exclusive`) chỉ là metadata cho admin, **không được engine đọc** (xem §13.9).

### 1.7 Công thức quy đổi chuẩn

```
int → decimal:        value / currency.factor
decimal → int:        round(decimal * currency.factor)
unit price:           value / unitQty
line subTotal:        round((value / unitQty) * quantity, decimal_places)
price ex tax:         round(value / (1 + totalTaxRate))       // khi prices_inc_tax = true
price inc tax:        round(value * (1 + totalTaxRate))       // khi prices_inc_tax = false
```

`totalTaxRate` = tổng `percentage` của các `TaxRateAmount` thuộc tax class của priceable, giới hạn trong các `TaxRate` của tax zone, chia 100.

### 1.8 `unitQty` (unit quantity)

- `ProductVariant.unit_quantity` (int) — số đơn vị cơ bản trong 1 đơn giá.
- `Price` mang `unitQty` để hiển thị giá trên mỗi đơn vị (ví dụ £/kg).
- `unitDecimal()` = `value / factor / unitQty`.
- `CalculateLines` dùng `unitDecimal(false) * factor` = `value / unitQty` để tính line subTotal.
- Ví dụ: giá £10 cho 1000g, `unit_quantity=1000`, qty=2500 → subTotal = round(1000/1000*2500) = 2500 minor units (£25).

---

## 2. Currency

### 2.1 Bảng `currencies`

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | bigint unsigned | PK, AI | |
| `code` | string | unique | ISO 4217, ví dụ `GBP` |
| `name` | string | | |
| `exchange_rate` | decimal(10,4) | | Tỷ giá so với base/default |
| `decimal_places` | int | default 2, index | 0..n |
| `enabled` | bool | default false, index | |
| `default` | bool | default false, index | Chỉ 1 default |
| `sync_prices` | bool | default false | Tự động sync giá khi default price thay đổi |
| `created_at`, `updated_at` | timestamp | nullable | |

> `format`, `decimal_point`, `thousand_point` đã bị drop (`2022_03_11_100000_remove_formatting_columns_from_currencies_table.php`). Formatting do `NumberFormatter` + locale đảm nhận.

Model: `src/Models/Currency.php`

- `$guarded = []`
- casts: `enabled` bool, `default` bool, `sync_prices` bool, `decimal_places` int.
- `scopeEnabled($query, $enabled = true)` → `whereEnabled($enabled)`.
- `prices(): HasMany` → `Price`.
- `getFactorAttribute(): string` (xem §1.2).
- Dùng trait `HasDefaultRecord` → `Currency::getDefault()`.

### 2.2 `getDefault()` và memoization

`src/Base/Traits/HasDefaultRecord.php`:

```php
public static function getDefault()
{
    $key = 'lunar_default_'.Str::snake(self::class);

    return Blink::once($key, function () {
        return self::query()->default(true)->first();
    });
}
```

- Cache trong **request** (Spatie Blink), key dựa trên class name.
- `Currency::getDefault()` trả `null` nếu không có row `default=true`.
- `scopeDefault($query, $default = true)` → `whereDefault($default)`.

Áp dụng tương tự cho `CustomerGroup`, `TaxClass`, `TaxZone`, `Channel`.

### 2.3 Observer & jobs

`CurrencyObserver`:

| Event | Hành vi |
|---|---|
| `created` | `ensureOnlyOneDefault($currency)`; dispatch `Lunar\Jobs\Currencies\CreateCurrencyPrices($currency)` |
| `updated` | `ensureOnlyOneDefault`; nếu `default && sync_prices` → set `sync_prices = false` quietly (default currency không cần sync chính nó) |
| `deleting` | `$currency->prices()->delete()` — xóa toàn bộ price rows của currency |

`ensureOnlyOneDefault`: nếu currency được set default → set `default=false` cho mọi currency khác (saveQuietly, không trigger observer).

`PriceObserver` (`ShouldHandleEventsAfterCommit`):

- `created`/`updated`: nếu `price.currency.default` và tồn tại currency khác có `sync_prices=true` → dispatch `SyncPriceCurrencies($price)`.

`Jobs\Currencies\CreateCurrencyPrices`:

- Xác định base currency: currency default; nếu currency mới **là** default → tìm currency non-default vừa được update trong 15 giây gần nhất (`whereBetween('updated_at', [now()->subSeconds(15), now()])`).
- Nếu không có base hoặc base trùng currency mới → return.
- Gọi `Actions\Currencies\CreateCurrencyPrices::handle($incoming, $base)`.

`Jobs\Currencies\SyncPriceCurrencies`:

- Với mỗi currency `sync_prices=true` (khác currency của price):
  - Tìm price counterpart theo `priceable_id`, `priceable_type`, `currency_id`, `min_quantity`, `customer_group_id`.
  - Nếu chưa có → tạo mới `forceFill` copy attributes (trừ `id`), `currency_id`, `price = value * exchange_rate`, `compare_price = compare_value * exchange_rate`, `saveQuietly()`.
  - Nếu có → update `price`, `compare_price` tương tự.

### 2.4 `Actions\Currencies\CreateCurrencyPrices`

`src/Actions/Currencies/CreateCurrencyPrices.php:10-39`

```php
$basePrices = DB::table($prefix.'prices')
    ->select(
        DB::raw('ROUND(price * '.$incomingCurrency->exchange_rate.') as price'),
        DB::raw('ROUND(compare_price * '.$incomingCurrency->exchange_rate.') as compare_price'),
        'priceable_type',
        'customer_group_id',
        'min_quantity',
        'priceable_id',
        DB::raw("'".$incomingCurrency->id."' as currency_id"),
        DB::raw("'".now()."' as created_at"),
        DB::raw("'".now()."' as updated_at")
    )
    ->where('currency_id', $baseCurrency->id);

DB::table($prefix.'prices')->insertUsing([...], $basePrices);
```

Đặc điểm:

- **Copy toàn bộ** price rows của base currency sang currency mới.
- `ROUND` SQL — làm tròn theo DB (thường half away from zero với MySQL).
- `compare_price` NULL → `ROUND(NULL)` = NULL → giữ NULL.
- **Không dedupe/upsert**: chạy 2 lần sẽ nhân đôi rows.
- `exchange_rate` được nhúng trực tiếp vào SQL string (không bind) — cần validate là số.
- Không copy `id`, `created_at/updated_at` dùng `now()`.

### 2.5 Conversion semantics

- `exchange_rate` **không** được dùng khi resolve giá bán. Giá bán luôn đọc từ price row của đúng currency.
- `exchange_rate` chỉ dùng khi:
  1. Tạo price rows cho currency mới (`CreateCurrencyPrices`).
  2. Sync price (`SyncPriceCurrencies`).
  3. Admin hiển thị/quy đổi (ngoài engine).
- Vì vậy **đổi `exchange_rate` không tự động đổi giá**; phải chạy sync hoặc sửa price rows.

### 2.6 Edge cases currency

| Case | Hành vi |
|---|---|
| Không có currency default | `Currency::getDefault()` → `null`; `PricingManager` gán `currency = null` → filter `currency_id == null` → không match → `MissingCurrencyPriceException` |
| `decimal_places = 0` | `factor = 1`; mọi tính toán vẫn theo int |
| `decimal_places` âm | `factor = 1` (guard `< 1`) |
| `decimal_places` > 4 | `factor` vẫn đúng theo sprintf, nhưng `exchange_rate` decimal(10,4) có thể mất precision |
| Currency bị xóa | Observer xóa prices; cart/order cũ giữ `currency_id` mồ côi → cast `Price` fallback `Currency::getDefault()` |
| `sync_prices` bật trên default | Observer tự tắt khi update default |

---

## 3. Price model

### 3.1 Bảng `prices`

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | bigint unsigned | PK | |
| `customer_group_id` | FK → `customer_groups` | nullable | NULL = giá cho mọi người |
| `currency_id` | FK → `currencies` | **NOT NULL** (từ 2024_01_29) | |
| `priceable_type` | string | morph | `product_variant` (morph alias) |
| `priceable_id` | bigint | morph | |
| `price` | unsignedBigInteger | index | minor units |
| `compare_price` | unsignedBigInteger | nullable | giá gốc/giá so sánh |
| `min_quantity` | int | default 1, index | trước đây tên `tier` |
| `created_at`, `updated_at` | timestamp | nullable | |

Index: morphs (`priceable_type`,`priceable_id`), `price`, `min_quantity`.

### 3.2 Model `Lunar\Models\Price`

`src/Models/Price.php`

- `$guarded = []`
- casts:
  ```php
  'price' => CastsPrice::class,
  'compare_price' => CastsPrice::class,
  ```
- `priceable(): MorphTo`
- `currency(): BelongsTo`
- `customerGroup(): BelongsTo`
- `newFactory()` → `PriceFactory`

### 3.3 `priceExTax(?TaxZone $taxZone = null)`

`Price.php:83-94`

```php
if (! prices_inc_tax()) {
    return $this->price;                 // đã exclusive → trả nguyên
}

$priceExTax = clone $this->price;
$priceExTax->value = (int) round($priceExTax->value / (1 + $this->getPriceableTaxRate($taxZone)));

return $priceExTax;
```

- Trả `DataTypes\Price`.
- Khi exclusive: trả **cùng instance** `$this->price` (không clone) → caller sửa sẽ ảnh hưởng price gốc.
- Khi inclusive: clone, chia, round.

### 3.4 `priceIncTax(?TaxZone $taxZone = null)`

`Price.php:101-111`

```php
if (prices_inc_tax()) {
    return $this->price;
}

$priceIncTax = clone $this->price;
$priceIncTax->value = (int) round($priceIncTax->value * (1 + $this->getPriceableTaxRate($taxZone)));

return $priceIncTax;
```

- Kiểu trả `int|\Lunar\DataTypes\Price` trên signature nhưng thực tế luôn `DataTypes\Price`.

### 3.5 `comparePriceIncTax(?TaxZone $taxZone = null)`

`Price.php:118-128` — tương tự `priceIncTax` nhưng trên `compare_price`.

- Nếu `compare_price` NULL → cast trả `DataTypes\Price` với value 0? Thực tế cast `get()` với `$value = null` → `preg_replace` bỏ qua → `Validator nullable|numeric` pass → `new PriceDataType((int) null, ...)` = `0`. Vậy `compare_price` NULL đọc ra `Price(0)`.
- `comparePriceIncTax` khi inclusive trả `$this->compare_price` (Price 0 nếu NULL).

### 3.6 `getPriceableTaxRate(?TaxZone $taxZone = null)`

`Price.php:137-152` — `protected`

```php
$taxClass = $this->priceable->getTaxClass();
$taxZone ??= Blink::once('lunar_default_tax_zone', fn () => TaxZone::where('default', '=', 1)->first());
$cacheKey = 'price_tax_rate_'.$taxClass->id.'_'.($taxZone?->id ?? 'none');

return Blink::once($cacheKey, function () use ($taxClass, $taxZone) {
    if ($taxZone && $taxClass) {
        return $taxClass->taxRateAmounts
            ->whereIn('tax_rate_id', $taxZone->taxRates->pluck('id'))
            ->sum('percentage') / 100;
    }
    return 0;
});
```

- Trả **decimal rate** (0.20 cho 20%), không phải percent.
- Memoise theo `taxClassId_taxZoneId`.
- Nếu không có zone hoặc class → `0`.
- `$taxClass->taxRateAmounts` là quan hệ `HasMany` (load toàn bộ amounts của class), rồi lọc theo `tax_rate_id` thuộc zone.
- **Lưu ý:** `$this->priceable` phải tồn tại; nếu Price row mồ côi → lỗi.

### 3.7 Quirks của Price model

| Quirk | Ảnh hưởng |
|---|---|
| `price` unsigned | Không thể lưu giá âm; discount không được ghi vào price row |
| Cast bỏ dấu `-` | Đọc `-100` thành `100` |
| `compare_price` NULL → `Price(0)` | UI phải kiểm tra `value > 0` |
| `priceExTax()` trả cùng instance khi exclusive | Mutation leak nếu caller sửa `->value` |
| `getPriceableTaxRate` cache theo class+zone | Nếu sửa tax rate amount trong cùng request, cache cũ vẫn dùng |
| `unitQty` lấy từ `priceable->unit_quantity` | Price row cho product (không phải variant) có thể lấy unit_quantity của product |

---

## 4. PricingManager

`src/Managers/PricingManager.php` — implements `PricingManagerInterface`.

### 4.1 API

| Method | Mô tả |
|---|---|
| `for(Purchasable $purchasable): self` | Set purchasable |
| `user(?Authenticatable $user): self` | Set user |
| `guest(): self` | Set user = null |
| `currency(?CurrencyContract $currency): self` | Set currency |
| `qty(int $qty): self` | Set quantity |
| `customerGroups(?Collection $customerGroups): self` | Set groups |
| `customerGroup(?CustomerGroupContract $customerGroup): self` | Wrap 1 group thành collection |
| `get(): PricingResponse` | Resolve |

### 4.2 State

| Property | Kiểu | Ghi chú |
|---|---|---|
| `$pricing` | `PricingResponse` | Kết quả lần gần nhất |
| `$purchasable` | `Purchasable` | |
| `$user` | `?Authenticatable` | Constructor tự set nếu auth + `LunarUser` |
| `$currency` | `?CurrencyContract` | |
| `$qty` | `int` | default 1 |
| `$customerGroups` | `?Collection` | |

`get()` kết thúc bằng `reset()` chỉ reset `qty = 1`, `customerGroups = null`. **Không** reset `purchasable`, `currency`, `user`, `pricing`.

`PricingManager` được bind **transient** (`$this->app->bind(...)` trong `LunarServiceProvider.php:188-190`) → mỗi `Pricing::for()` tạo instance mới. Tuy nhiên nếu ai giữ instance và gọi lại `get()` nhiều lần, state cũ (currency/user) vẫn còn.

### 4.3 Thuật toán resolve — thứ tự chính xác

`PricingManager::get()` (`PricingManager.php:139-232`):

```
1. if (! $this->purchasable) throw new \ErrorException('No purchasable set.')

2. if (! $this->currency) $this->currency = Currency::getDefault()

3. if (! $this->customerGroups || ! $this->customerGroups->count())
       $this->customerGroups = collect([CustomerGroup::getDefault()])

4. if ($this->user && $this->user->customers->count())
       $customers = $this->user->customers
       $customerGroups = $customers->pluck('customerGroups')->flatten()
       if ($customerGroups->count()) $this->customerGroups = $customerGroups
   // LƯU Ý: bước này GHI ĐÈ customerGroups truyền vào

5. $currencyPrices = $this->purchasable->getPrices()
       ->filter(fn ($price) => $price->currency_id == $this->currency->id)

6. if (! $currencyPrices->count()) throw new MissingCurrencyPriceException

7. $prices = $currencyPrices
       ->filter(fn ($price) =>
           ! $price->customer_group_id ||
           $this->customerGroups->pluck('id')->contains($price->customer_group_id)
       )
       ->sortBy('price')          // sort theo DataTypes\Price object → thực chất theo value

8. $basePrice = $prices->first(fn ($price) =>
       $price->min_quantity == 1 && ! $price->customer_group_id)

9. $matched = $basePrice

10. $potentialGroupPrice = $prices
        ->filter(fn ($price) => (bool) $price->customer_group_id && ($price->min_quantity == 1))
        ->sortBy('price')
    $matched = $potentialGroupPrice->first() ?: $matched

11. $priceBreaks = $prices
        ->filter(fn ($price) => $price->min_quantity > 1 && $this->qty >= $price->min_quantity)
        ->sortBy('price')
    $matched = $priceBreaks->first() ?: $matched

12. if (! $matched) throw new \ErrorException('No price set.')

13. $this->pricing = new PricingResponse(
        matched: $matched,
        base: $prices->first(fn ($price) => $price->min_quantity == 1),
        priceBreaks: $prices->filter(fn ($price) => $price->min_quantity > 1),
        customerGroupPrices: $prices->filter(fn ($price) => (bool) $price->customer_group_id)
    )

14. $response = app(Pipeline::class)
        ->send($this)
        ->through(config('lunar.pricing.pipelines', []))
        ->then(fn ($pricingManager) => $pricingManager->pricing)

15. $this->reset()   // qty=1, customerGroups=null

16. return $response
```

### 4.4 Thứ tự ưu tiên (priority)

```
price break (qty >= min_quantity, rẻ nhất)
    > customer group price (min_quantity = 1, rẻ nhất)
        > base price (min_quantity = 1, không group)
```

- Price break **luôn thắng** group price, kể cả khi group price rẻ hơn.
- Group price **luôn thắng** base, kể cả khi group price **đắt hơn** base (test `can fetch customer group price`: base 100, group 150 → matched 150).
- Trong cùng nhóm, **rẻ nhất** thắng (`sortBy('price')->first()`), không phải `min_quantity` cao nhất.

### 4.5 `PricingResponse`

`src/Base/DataTransferObjects/PricingResponse.php`

```php
public function __construct(
    public Price $matched,               // Price model thắng
    public Price $base,                  // price min_quantity=1 (xem quirk)
    public Collection $priceBreaks,      // TẤT CẢ price min_quantity>1
    public Collection $customerGroupPrices, // TẤT CẢ price có customer_group_id
) {}
```

Quirk `base`: dùng `$prices->first(fn => min_quantity == 1)` — **không** yêu cầu `customer_group_id = null`. Vì `$prices` đã sort theo giá, `base` có thể là một **group price rẻ hơn** base thật. Muốn lấy base thật phải tự filter `!customer_group_id`.

`priceBreaks` và `customerGroupPrices` **không** phải tập đã match — chúng chứa mọi row tương ứng (sau khi lọc currency + group). UI thường dùng để render bảng giá.

### 4.6 Pipeline hook

- Config: `lunar.pricing.pipelines` (mặc định rỗng).
- Mỗi class nhận `PricingManager` (đã có `$pricing` set) và trả về manager hoặc response.
- `then(fn ($pricingManager) => $pricingManager->pricing)` — pipeline **phải** trả manager (hoặc object có `->pricing`).
- Dùng để: làm tròn giá, thêm phụ phí, override giá theo user segment, A/B test.
- Test `can pipeline purchasable price` xác nhận pipeline có thể sửa `matched->price->value`.

### 4.7 Exceptions

| Exception | Điều kiện | Message |
|---|---|---|
| `\ErrorException` | Không set purchasable | `No purchasable set.` |
| `MissingCurrencyPriceException` | Không có price row cho currency | (rỗng — kế thừa `LunarException`) |
| `\ErrorException` | Không match được price nào | `No price set.` |

`MissingCurrencyPriceException extends LunarException extends \Exception` — không có message mặc định, caller thường catch và hiển thị "sản phẩm chưa có giá".

### 4.8 Memoization

- `PricingManager` **không** memoize kết quả giữa các lần gọi khác nhau (trừ `$this->pricing` bị ghi đè).
- Memoization nằm ở:
  - `Blink::once('currency_'.$cart->currency_id, ...)` trong `GetUnitPrice` (`GetUnitPrice.php:32-34`).
  - `Blink` trong `ProductVariant::getTaxClass()`.
  - `Blink` trong `Price::getPriceableTaxRate()`.
  - `Blink` trong `HasDefaultRecord::getDefault()`.
- Vì `PricingManager` transient, mỗi cart line resolve lại query `purchasable->getPrices()` (trừ khi relation đã eager load qua `lunar.cart.eager_load`).

### 4.9 Quirks PricingManager

| Quirk | Chi tiết |
|---|---|
| User override explicit groups | Bước 4 chạy **sau** bước 3, nên `->customerGroup($g)->user($u)` → groups của user thắng |
| `customerGroup(null)` | Tạo `collect([null])`; count = 1 nên không fallback default; filter group id không match → chỉ base price |
| `base` trong response | Có thể là group price (xem §4.5) |
| Sort `sortBy('price')` | Sort trên object `DataTypes\Price`; PHP so sánh object theo property `value` trước → thực chất sort theo value |
| Price break selection | Chọn break **rẻ nhất** trong các break thoả qty, không phải break có `min_quantity` lớn nhất |
| `reset()` không reset currency | Nếu reuse instance, currency cũ vẫn dùng |
| Không filter `enabled` currency | Có thể resolve giá cho currency `enabled=false` nếu được truyền vào |

---

## 5. Price breaks (giá theo số lượng)

### 5.1 Định nghĩa

Một `prices` row có `min_quantity > 1` là một price break (giá buôn/giá sỉ). `min_quantity` là **ngưỡng số lượng tối thiểu** để áp dụng giá đó, không phải số lượng tối đa.

`HasPrices` trait (`src/Base/Traits/HasPrices.php`):

```php
public function basePrices(): MorphMany
{
    return $this->prices()->whereMinQuantity(1)->whereNull('customer_group_id');
}

public function priceBreaks(): MorphMany
{
    return $this->prices()->where('min_quantity', '>', 1);
}
```

### 5.2 Matching

```
priceBreaks = prices
    .filter(p => p.min_quantity > 1 && qty >= p.min_quantity)
    .sortBy(price)
matched = priceBreaks.first() ?? groupPrice ?? base
```

- Chỉ áp dụng khi `qty >= min_quantity`.
- Nếu nhiều break cùng thoả → **rẻ nhất** thắng.
- Nếu break rẻ nhất đắt hơn base → vẫn thắng (vì đã thoả qty).
- Break **không** cộng dồn/lũy tiến; toàn bộ qty dùng cùng 1 đơn giá.

### 5.3 Ví dụ (từ `PricingManagerTest`)

| Giá | `min_quantity` | `price` |
|---|---:|---:|
| base | 1 | 100 |
| break 10 | 10 | 90 |
| break 20 | 20 | 80 |
| break 30 | 30 | 70 |

| qty | matched |
|---:|---|
| 1 | base (100) |
| 5 | base (100) |
| 10 | break 10 (90) |
| 15 | break 10 (90) |
| 20 | break 20 (80) |
| 25 | break 20 (80) |
| 30 | break 30 (70) |
| 100 | break 30 (70) |

### 5.4 `PricingResponse->priceBreaks`

Chứa **tất cả** price rows `min_quantity > 1` (sau lọc currency + group), không chỉ các break thoả qty. UI dùng để render "mua 10 giá X, mua 20 giá Y".

### 5.5 Tương tác với customer group

- Break có thể gắn `customer_group_id`; nó chỉ vào `$prices` nếu group khớp.
- Break thắng group price ở `min_quantity=1`.
- Không có cơ chế "break riêng cho group" ưu tiên hơn break chung — tất cả cùng pool, rẻ nhất thắng.

---

## 6. Customer group pricing

### 6.1 Nguồn customer group

| Ngữ cảnh | Logic | File |
|---|---|---|
| `PricingManager` explicit | `customerGroups()` / `customerGroup()` | `PricingManager.php:100-121` |
| `PricingManager` user | `user->customers->pluck('customerGroups')->flatten()` nếu có customers | `PricingManager.php:157-166` |
| `PricingManager` fallback | `[CustomerGroup::getDefault()]` | `PricingManager.php:152-156` |
| `GetUnitPrice` (cart) | `cart->customer->customerGroups` nếu có customer; ngược lại `cart->user->customers->pluck('customerGroups')->flatten()` | `GetUnitPrice.php:26-30` |
| `DiscountManager` | `cart->customer?->customerGroups`, fallback default | `DiscountManager.php:127-133` |

**Thứ tự ưu tiên thực tế:** explicit param → user's customers → default group. Nhưng vì user override chạy sau explicit, user thắng explicit.

### 6.2 Bảng `customer_groups`

| Cột | Kiểu | Ràng buộc |
|---|---|---|
| `id` | bigint | PK |
| `name` | string | |
| `handle` | string | unique |
| `default` | bool | default false, index |
| `attribute_data` | json | nullable (thêm 2024_01_04) |
| timestamps | | |

Model `CustomerGroup`:

- `HasAttributes`, `HasDefaultRecord`, `HasFactory`, `HasMacros`, `LogsActivity`.
- `customers(): BelongsToMany` qua `customer_customer_group`.
- `discounts(): BelongsToMany` qua `customer_group_discount`.
- `products(): BelongsToMany` qua `customer_group_product`.
- `collections(): BelongsToMany` qua `collection_customer_group`.
- `mappedAttributes(): MorphToMany`.

### 6.3 Pivot `customer_group_product`

| Cột | Kiểu | Default | Ghi chú |
|---|---|---|---|
| `id` | bigint | | |
| `customer_group_id` | FK | | |
| `product_id` | FK | | |
| `enabled` | bool | false | từ `scheduling()` macro |
| `starts_at` | timestamp | nullable | |
| `ends_at` | timestamp | nullable | |
| `visible` | bool | true | index |
| `purchasable` | bool | true | index |
| timestamps | | | |

**Quan trọng:** PricingManager **không đọc** pivot này. Nó chỉ dùng `prices.customer_group_id`. Pivot này phục vụ:
- `CartLineAvailability` validator (sản phẩm có visible/purchasable với group không).
- Admin hiển thị availability.
- `HasCustomerGroups::scopeCustomerGroup` cho các model khác (discount, collection...).

### 6.4 Pivot `customer_group_discount`

| Cột | Kiểu | Default |
|---|---|---|
| `discount_id` | FK | |
| `customer_group_id` | FK | |
| `enabled` | bool | false |
| `starts_at` | timestamp | nullable |
| `ends_at` | timestamp | nullable |
| `visible` | bool | true |
| timestamps | | |

`HasCustomerGroups::applyCustomerGroupScope` (`HasCustomerGroups.php:97-114`):

```php
$query->whereHas('customerGroups', function ($relation) use ($groupIds, $startsAt, $endsAt) {
    $relation->whereIn('customer_group_id', $groupIds)
        ->where(fn ($q) => $q->whereNull('starts_at')->orWhere('starts_at', '<=', $startsAt))
        ->where(fn ($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>=', $endsAt))
        ->where(fn ($q) => $q->where('enabled', true)->orWhere('visible', true));
});
```

→ Discount hiển thị/áp dụng nếu pivot `enabled = true` **hoặc** `visible = true`, trong khoảng thời gian.

### 6.5 Default group

- `CustomerGroup::getDefault()` (Blink cached).
- Nếu không có default group:
  - `PricingManager` → `collect([null])` → chỉ base price.
  - `DiscountManager` → `customerGroups` rỗng → `scopeCustomerGroup(blank)` → **không filter group** (discount áp cho mọi group).
- `HasCustomerGroups::bootHasCustomerGroups`: khi tạo model mới, sync **tất cả** group với `enabled = group.default`, `starts_at = now()`, `ends_at = null`, `visible = group.default`.

### 6.6 Edge cases

| Case | Hành vi |
|---|---|
| User có nhiều customer, nhiều group | Flatten tất cả group; group price rẻ nhất trong các group khớp thắng |
| Group price đắt hơn base | Vẫn thắng (xem §4.4) |
| Group price không tồn tại cho currency | Chỉ base price được dùng |
| `customer_group_id = 0` | `! $price->customer_group_id` → true → coi như không group |
| Cart có `customer_id` nhưng customer null | `GetUnitPrice` fallback user's groups; `DiscountManager` fallback default |

---

## 7. Discount model

### 7.1 Bảng `discounts`

| Cột | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | bigint | PK | |
| `name` | string | | |
| `handle` | string | unique | |
| `coupon` | string | nullable, unique | Cast uppercase |
| `type` | string | index | FQCN discount type |
| `starts_at` | datetime | index | |
| `ends_at` | datetime | nullable, index | |
| `uses` | unsigned int | default 0, index | |
| `max_uses` | unsigned mediumint | nullable | |
| `max_uses_per_user` | unsigned mediumint | nullable | thêm 2023_03_03 |
| `priority` | unsigned mediumint | default 1, index | |
| `stop` | bool | default false, index | |
| `restriction` | string | nullable, index | **không dùng trong code** |
| `data` | json | nullable | cấu hình type-specific |
| timestamps | | | |

### 7.2 Model `Lunar\Models\Discount`

`src/Models/Discount.php`

Traits: `HasChannels`, `HasCustomerGroups`, `HasFactory`, `HasTranslations`, `LogsActivity`.

Casts:

```php
'starts_at' => 'datetime',
'ends_at' => 'datetime',
'data' => 'array',
'coupon' => CouponString::class,
```

`CouponString` (`Base/Casts/CouponString.php`) uppercase cả `get` và `set` → coupon luôn uppercase trong DB và khi đọc.

Constants: `ACTIVE='active'`, `PENDING='pending'`, `EXPIRED='expired'`, `SCHEDULED='scheduled'`.

### 7.3 Status computed

`getStatusAttribute()` (`Discount.php:73-88`):

```php
$active  = $this->starts_at?->isPast() && ! $this->ends_at?->isPast();
$expired = $this->ends_at?->isPast();
$future  = $this->starts_at?->isFuture();

if ($expired) return EXPIRED;
if ($future)  return SCHEDULED;
return $active ? ACTIVE : PENDING;
```

| `starts_at` | `ends_at` | Status |
|---|---|---|
| null | null | `pending` |
| null | past | `expired` |
| null | future | `pending` |
| past | null | `active` |
| past | past | `expired` |
| past | future | `active` |
| future | null | `scheduled` |
| future | past | `expired` (expired thắng) |
| future | future | `scheduled` |

**Không có cột `status` trong DB** — luôn computed. `scopeActive` khác với status `active`: scope yêu cầu `starts_at` **not null**.

### 7.4 Relations

| Relation | Kiểu | Bảng pivot | Pivot columns |
|---|---|---|---|
| `users()` | BelongsToMany → `auth.providers.users.model` | `discount_user` | timestamps |
| `discountables()` | HasMany → `Discountable` | — | |
| `discountableConditions()` | HasMany where `type='condition'` | — | |
| `discountableExclusions()` | HasMany where `type='exclusion'` | — | |
| `discountableLimitations()` | HasMany where `type='limitation'` | — | |
| `discountableRewards()` | HasMany where `type='reward'` | — | |
| `collections()` | BelongsToMany → `Collection` | `collection_discount` | `type`, timestamps |
| `customers()` | BelongsToMany → `Customer` | `customer_discount` | timestamps |
| `customerGroups()` | BelongsToMany → `CustomerGroup` | `customer_group_discount` | `visible`, `enabled`, `starts_at`, `ends_at`, timestamps |
| `brands()` | BelongsToMany → `Brand` | `brand_discount` | `type`, timestamps |

### 7.5 `getType()`

```php
public function getType(): AbstractDiscountType
{
    return app($this->type)->with($this);
}
```

- `$this->type` là FQCN (ví dụ `Lunar\DiscountTypes\AmountOff`).
- Container resolve → `with($discount)` gán `$this->discount`.
- Nếu class không tồn tại → container exception.
- Nếu class không extends `AbstractDiscountType` → type error.

### 7.6 Scopes

#### `scopeActive`

```php
$query->whereNotNull('starts_at')
    ->where('starts_at', '<=', now())
    ->where(fn ($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>', now()));
```

- `starts_at` null → **không active**.
- `ends_at` null → không giới hạn.
- So sánh `>` cho ends_at (đúng thời điểm `ends_at` → hết hạn).

#### `scopeUsable(iterable $exempt = [])`

```php
$query->where(function ($subQuery) use ($exempt) {
    $subQuery->whereRaw('uses < max_uses')
        ->orWhereNull('max_uses')
        ->when($exempt->isNotEmpty(), fn ($q) => $q->orWhereIn('id', $exempt));
});
```

- `uses < max_uses` HOẶC `max_uses IS NULL` HOẶC `id IN exempt`.
- `exempt` = các discount cart đã "consumed" (đã tạo draft order) → vẫn usable để re-price.

#### `scopeCollections(iterable $collectionIds = [], array|string $types = [])`

```php
$query->where(fn ($subQuery) =>
    $subQuery->whereDoesntHave('collections',
            fn ($q) => $q->when($types, fn ($q) => $q->whereIn("{$prefix}collection_discount.type", $types)))
        ->orWhereHas('collections',
            fn ($r) => $r->whereIn('collection_id', $collectionIds)
                ->when($types, fn ($q) => $q->whereIn("{$prefix}collection_discount.type", $types)))
);
```

Ngữ nghĩa: **discount không có collection restriction (theo type) HOẶC có collection khớp**.

- `$types = []` → discount không có collection nào, hoặc có collection khớp bất kỳ type.
- `$types = ['condition']` → discount không có collection type `condition`, hoặc có collection type `condition` khớp.
- Discount chỉ có `exclusion`/`limitation`/`reward` → `whereDoesntHave` (với type filter) = true → **pass** (không bị loại).
- `collections([])` → chỉ discount không có collection (theo type) pass.

#### `scopeBrands` — cùng logic với `brand_discount.type`.

#### `scopeProducts(iterable $productIds = [], array|string $types = [])`

```php
$query->where(fn ($subQuery) =>
    $subQuery->whereDoesntHave('discountables',
            fn ($q) => $q->whereDiscountableType(Product::morphName())
                ->when($types, fn ($q) => $q->whereIn("{$prefix}discountables.type", $types)))
        ->orWhereHas('discountables',
            fn ($r) => $r->whereIn('discountable_id', $productIds)
                ->whereDiscountableType(Product::morphName())
                ->when($types, fn ($q) => $q->whereIn("{$prefix}discountables.type", $types)))
);
```

- Chỉ xét discountables có `discountable_type = Product`.
- `$types` lọc tiếp theo `discountables.type`.

#### `scopeProductVariants` — tương tự với `ProductVariant::morphName()`.

### 7.7 Observer

`DiscountObserver::deleting`:

```php
$discount->brands()->detach();
$discount->collections()->detach();
$discount->customerGroups()->detach();
$discount->customers()->detach();
$discount->discountables()->delete();
$discount->users()->detach();
```

Không xóa `cart_line_discount` (FK cascade ở DB).

### 7.8 `data` schema theo type

`data` là JSON tự do; engine đọc các key sau:

| Key | Type | Dùng bởi | Ý nghĩa |
|---|---|---|---|
| `fixed_value` | bool | AmountOff | `true` → fixed amount, `false` → percentage |
| `fixed_values` | `{currencyCode: int}` | AmountOff | Số tiền giảm theo currency (minor units) |
| `percentage` | float | AmountOff | Phần trăm giảm (0-100) |
| `min_prices` | `{currencyCode: int}` | AbstractDiscountType | Min spend theo currency (minor units) |
| `min_qty` | int\|null | BuyXGetY | Số lượng tối thiểu của condition products |
| `reward_qty` | int (default 1) | BuyXGetY | Số reward cho mỗi `min_qty` |
| `max_reward_qty` | int\|null | BuyXGetY | Giới hạn tổng reward |
| `automatically_add_rewards` | bool (default false) | BuyXGetY | Tự thêm reward vào cart |

---

## 8. Discountable

### 8.1 Bảng `discountables`

> Trước 2025_06_18 tên là `discount_purchasables`, cột `purchasable_type/id`. Migration rename sang `discountables` / `discountable_type/id`.

| Cột | Kiểu | Ràng buộc |
|---|---|---|
| `id` | bigint | PK |
| `discount_id` | FK → `discounts` | cascadeOnDelete |
| `discountable_type` | string | morph |
| `discountable_id` | bigint | morph |
| `type` | string(255) | default `'condition'`, index |
| timestamps | | |

Index morph: `purchasable_idx` trên (`discountable_type`,`discountable_id`).

### 8.2 Model `Lunar\Models\Discountable`

`src/Models/Discountable.php`

- `$fillable = ['discountable_type','discountable_id','type']`
- `$casts = []`
- `discount(): BelongsTo` → `Discount`
- `discountable(): MorphTo`
- `scopeCondition(Builder $query)` → `whereType('condition')`

### 8.3 Ý nghĩa 4 loại `type`

| `type` | Ý nghĩa | Ai đọc |
|---|---|---|
| `condition` | Điều kiện để discount được xét (sản phẩm/collection/brand phải có trong cart) | `DiscountManager` query pre-filter; `BuyXGetY` chọn condition lines |
| `limitation` | Giới hạn phạm vi áp dụng (chỉ áp cho các item này) | `DiscountManager` query pre-filter (products/variants); `AmountOff::getEligibleLines` |
| `exclusion` | Loại trừ (không áp cho các item này) | `AmountOff::getEligibleLines` (query pre-filter **không** dùng) |
| `reward` | Phần thưởng (Buy X Get Y) | `BuyXGetY` chọn reward lines; `DiscountManager` query pre-filter **không** dùng |

**Bảng tương tác type × engine:**

| Type | `DiscountManager` query | `AmountOff` | `BuyXGetY` |
|---|---|---|---|
| `condition` | Có (products/variants/collections/brands) | **Không** đọc | Có (condition lines) |
| `limitation` | Có (products/variants) | Có (collections/brands/discountable) | **Không** đọc |
| `exclusion` | **Không** | Có (collections/brands/discountable) | **Không** đọc |
| `reward` | **Không** | **Không** | Có (reward lines) |

### 8.4 Polymorphic targets

`discountable_type` có thể là:
- `Lunar\Models\Product` (morph name `product`)
- `Lunar\Models\ProductVariant` (morph name `product_variant`)
- `Lunar\Models\Collection` (morph name `collection`)
- Bất kỳ model nào implement morph map (mở rộng).

`collections()` / `brands()` trên Discount dùng pivot riêng (`collection_discount`, `brand_discount`) với cột `type`, **không** dùng `discountables`. Vì vậy có **2 cách** khai báo collection/brand:
1. Pivot `collection_discount.type` / `brand_discount.type` → dùng bởi `AmountOff::getEligibleLines` và `DiscountManager` query.
2. `discountables` với `discountable_type = Collection` → dùng bởi `BuyXGetY` (condition/reward).

Đây là điểm dễ nhầm khi rebuild: **AmountOff đọc pivot, BuyXGetY đọc discountables** cho collection.

### 8.5 `discount_purchasables` legacy

Nếu DB cũ chưa chạy migration rename, bảng vẫn tên `discount_purchasables` với cột `purchasable_type/id`. Code hiện tại chỉ dùng `discountables` / `discountable_*`. `.ba/db_schema.json` phản ánh schema cũ — **migrations là nguồn chính xác**.

---

## 9. DiscountManager

`src/Managers/DiscountManager.php` — implements `DiscountManagerInterface`, **singleton**.

### 9.1 State

| Property | Kiểu | Ý nghĩa |
|---|---|---|
| `$channels` | `Collection<Channel>` | Mặc định rỗng |
| `$customerGroups` | `Collection<CustomerGroup>` | Mặc định rỗng |
| `$discounts` | `?Collection<Discount>` | Memo kết quả `getDiscounts` |
| `$discountsKey` | `?string` | Key của cart state đã memo |
| `$types` | `array` | `[AmountOff::class, BuyXGetY::class]` |
| `$applied` | `Collection<CartDiscount>` | Các CartDiscount đã add qua `addApplied` |

Constructor: `$applied = collect()`, `$channels = collect()`, `$customerGroups = collect()`.

### 9.2 `channel()` / `customerGroup()`

```php
public function channel(ChannelContract|iterable $channel): self
{
    $channels = collect(! is_iterable($channel) ? [$channel] : $channel);

    if ($nonChannel = $channels->filter(fn ($channel) => ! $channel instanceof ChannelContract)->first()) {
        throw new InvalidArgumentException(
            __('lunar::exceptions.discounts.invalid_type', [
                'expected' => ChannelContract::class,
                'actual' => $nonChannel->getMorphClass(),
            ])
        );
    }

    $this->channels = $channels;
    return $this;
}
```

- Nhận 1 model hoặc iterable.
- Validate từng phần tử `instanceof ChannelContract` / `CustomerGroupContract`.
- Lỗi → `InvalidArgumentException` với message đã dịch: `Collection must only contain ":expected", found ":actual"`.
- `$nonChannel->getMorphClass()` — nếu phần tử không phải Model (ví dụ string) → lỗi `Call to a member function getMorphClass() on string`.

### 9.3 `getDiscounts(?CartContract $cart = null)` — thuật toán đầy đủ

`DiscountManager.php:122-192`

```
1. if ($this->channels->isEmpty() && $defaultChannel = Channel::getDefault())
       $this->channel($defaultChannel);

2. if ($cart && $customerGroups = $cart->customer?->customerGroups)
       $this->customerGroup($customerGroups);

3. if ($this->customerGroups->isEmpty() && $defaultGroup = CustomerGroup::getDefault())
       $this->customerGroup($defaultGroup);

4. return Discount::active()
       ->usable($cart?->consumedDiscountIds() ?? [])
       ->channel($this->channels)
       ->customerGroup($this->customerGroups)
       ->with(['discountables'])
       ->when($cart, function ($query, $cart) {
           return $query->where(function ($query) use ($cart) {
               return $query
                   ->where(fn ($q) => $q->products(
                       $cart->lines->pluck('purchasable.product_id')->filter()->values(),
                       ['condition', 'limitation']
                   ))
                   ->orWhere(fn ($q) => $q->productVariants(
                       $cart->lines->pluck('purchasable.id')->filter()->values(),
                       ['condition', 'limitation']
                   ))
                   ->orWhere(fn ($q) => $q->collections(
                       $cart->lines->map(fn ($line) => $line->purchasable?->product?->collections?->pluck('id'))->flatten()->filter()->values(),
                       ['condition']
                   ))
                   ->orWhere(fn ($q) => $q->brands(
                       $cart->lines->map(fn ($line) => $line->purchasable?->product?->brand_id)->flatten()->filter()->values(),
                       ['condition']
                   ));
           });
       })
       ->when(
           $cart?->coupon_code,
           fn ($query, $value) => $query->where(function ($query) use ($value) {
               $query->where('coupon', $value)
                   ->orWhereNull('coupon')
                   ->orWhere('coupon', '');
           }),
           fn ($query, $value) => $query->whereNull('coupon')->orWhere('coupon', '')
       )
       ->orderBy('priority', 'desc')
       ->orderBy('id')
       ->get();
```

#### Bước 1 — Channel

- Nếu chưa set channel và có default channel → set default.
- `scopeChannel` (`HasChannels.php:97-137`):
  - `blank($channel)` → **không filter** (trường hợp không có default channel, hoặc collection rỗng).
  - Ngược lại: `whereHas('channels', channel_id IN ids, starts_at null/<= now, ends_at null/>= now, enabled=true)`.
- `$startsAt` mặc định `now()`, `$endsAt` mặc định `now()->addSecond()`.
- → Discount phải có pivot `channelables` enabled + trong thời gian.

#### Bước 2 — Customer group từ cart

- `$cart->customer?->customerGroups` — **chỉ customer**, không phải user.
- Nếu cart chưa có customer (guest hoặc chỉ có user) → không set; dùng default ở bước 3.

#### Bước 3 — Default customer group

- Nếu chưa có group và có default group → set default.
- Nếu không có default group → collection rỗng → `scopeCustomerGroup(blank)` → **không filter group**.

#### Bước 4 — Query chính

| Thành phần | Logic |
|---|---|
| `active()` | `starts_at NOT NULL AND starts_at <= now AND (ends_at NULL OR ends_at > now)` |
| `usable(exempt)` | `uses < max_uses OR max_uses NULL OR id IN exempt` |
| `channel(channels)` | Pivot channel enabled + scheduling |
| `customerGroup(groups)` | Pivot group enabled/visible + scheduling |
| `with('discountables')` | Eager load discountables (dùng cho type apply) |

#### Bước 5 — Cart scoping (chỉ khi có cart)

Điều kiện là **OR** của 4 nhánh:

1. `products(productIds, ['condition','limitation'])`
2. `productVariants(variantIds, ['condition','limitation'])`
3. `collections(collectionIds, ['condition'])`
4. `brands(brandIds, ['condition'])`

Trong đó:

- `productIds` = `cart.lines.pluck('purchasable.product_id')` (chỉ ProductVariant có `product_id`).
- `variantIds` = `cart.lines.pluck('purchasable.id')`.
- `collectionIds` = tất cả collection id của product trong cart.
- `brandIds` = tất cả `brand_id` của product trong cart.

**Tại sao types chỉ `condition` (+ `limitation` cho product/variant)?**
Để discount chỉ có `exclusion` hoặc `reward` **không bị loại** bởi pre-filter. Ví dụ discount AmountOff chỉ có `exclusion` brand A: `scopeBrands($ids, ['condition'])` → `whereDoesntHave('brands', type=condition)` = true → pass. Nếu truyền cả `exclusion`, discount sẽ bị loại khi cart không có brand A.

**Hệ quả:** một discount có `condition` trên product A nhưng cart không có A sẽ bị loại; discount có `limitation` trên product B nhưng cart có B sẽ được giữ; discount có `limitation` trên product B nhưng cart không có B sẽ bị loại (vì `whereDoesntHave` false và `whereHas` false).

#### Bước 6 — Coupon

| Cart có `coupon_code` | Điều kiện |
|---|---|
| Có (khác null/rỗng) | `(coupon = code OR coupon IS NULL OR coupon = '')` — **có nhóm ngoặc** |
| Không | `coupon IS NULL OR coupon = ''` — **KHÔNG có nhóm ngoặc** |

→ Discount có coupon chỉ áp khi cart nhập đúng coupon. Discount không coupon luôn áp.

Lưu ý: `coupon` đã được cast uppercase, `cart.coupon_code` cũng uppercase → so sánh case-insensitive.

**Quirk/bug tiềm ẩn (nhánh không coupon):** callback `when` else không wrap trong closure:

```php
fn ($query, $value) => $query->whereNull('coupon')->orWhere('coupon', '')
```

Laravel nối thẳng vào builder → SQL có dạng `... AND coupon IS NULL OR coupon = ''`. Do `AND` ưu tiên hơn `OR`, điều kiện thực tế là `(tất cả điều kiện trước AND coupon IS NULL) OR (coupon = '')`. Nghĩa là **bất kỳ discount nào có `coupon = ''` sẽ lọt qua toàn bộ filter** (active, usable, channel, group, cart scope). Trong thực tế `CouponString` cast biến `''` thành `null` khi ghi, nên DB hiếm khi có `''`; nhưng nếu có (import tay, SQL raw) → leak. **Đề xuất rebuild:** luôn nhóm ngoặc cho cả 2 nhánh.

#### Bước 7 — Ordering

```
ORDER BY priority DESC, id ASC
```

- Priority cao chạy trước.
- Cùng priority → id nhỏ chạy trước (thứ tự tạo).

### 9.4 `apply(CartContract $cart)`

`DiscountManager.php:254-273`

```php
$key = $this->getDiscountsCacheKey($cart);

if ($this->discounts === null || $this->discountsKey !== $key) {
    $this->discounts = $this->getDiscounts($cart);
    $this->discountsKey = $key;
}

foreach ($this->discounts as $discount) {
    $cart = $discount->getType()->apply($cart);

    $wasApplied = (bool) $cart->discounts?->contains(
        fn ($applied) => $applied->discount->is($discount)
    );

    if ($wasApplied && $discount->stop) {
        break;
    }
}

return $cart;
```

- `$cart->discounts` được set `collect([])` bởi `ApplyDiscounts` pipeline trước khi gọi.
- Mỗi type `apply()` trả cart (có thể mutate lines + push `$this` vào `cart->discounts`).
- `$applied->discount` là `Discount` model; `is($discount)` so sánh id.
- `stop` chỉ dừng khi discount **thực sự applied** (có trong `cart->discounts`), không dừng khi conditions fail.

### 9.5 Cache key

`getDiscountsCacheKey` (`DiscountManager.php:281-289`):

```php
return implode('|', [
    $cart->id,
    $cart->coupon_code ?? '',
    $cart->customer_id ?? '',
    $cart->lines->map(fn ($line) => $line->purchasable_type.':'.$line->purchasable_id)->sort()->implode(','),
]);
```

Bao gồm:
- cart id
- coupon code
- customer id
- danh sách purchasable (type:id) đã sort

**Không** bao gồm:
- quantity của line
- channel / customer group đã set
- cart total / subTotal
- brand/collection của product (nếu product đổi brand/collection trong cùng request)
- `uses`/`max_uses` của discount (nếu discount được mark used trong request)

→ Nếu chỉ tăng quantity, memo vẫn dùng lại set cũ (thường đúng vì tập discount không đổi). Nếu thêm line cùng purchasable (quantity change), key không đổi. Nếu thêm purchasable mới → key đổi → re-query.

### 9.6 `resetDiscounts()`

```php
$this->discounts = null;
$this->discountsKey = null;
return $this;
```

Dùng khi muốn force re-query (ví dụ sau khi user nhập coupon, hoặc sau khi tạo order).

### 9.7 `validateCoupon(string $coupon): bool`

```php
return app(
    config('lunar.discounts.coupon_validator', CouponValidator::class)
)->validate($coupon);
```

- Resolve validator từ config mỗi lần gọi.
- Không cache kết quả.

### 9.8 `getTypes()` / `addType()`

```php
public function addType($classname): self
{
    $this->types[] = $classname;
    return $this;
}

public function getTypes(): Collection
{
    return collect($this->types)->map(fn ($class) => app($class));
}
```

- `getTypes()` trả **instance** (chưa `with(discount)`).
- Admin dùng `getTypes()` để render select type.
- `addType()` thêm vào cuối; không dedupe.

### 9.9 `addApplied()` / `getApplied()`

- `addApplied(CartDiscount $cartDiscount)` push vào `$applied`.
- `getApplied()` trả collection.
- `CartDiscount` DTO: `(CartLine|Cart $model, Discount $discount)`.
- Ít được dùng trong engine hiện tại; là extension point cho app.

### 9.10 Quirks DiscountManager

| Quirk | Chi tiết |
|---|---|
| Singleton state | `channels`/`customerGroups` set bởi cart A vẫn còn khi gọi cart B nếu không reset |
| `getDiscounts()` mutate state | Gọi `getDiscounts($cart)` set customerGroups từ cart đó |
| Memo key thiếu quantity | Tăng quantity không re-query |
| Memo key thiếu channel/group | Đổi channel/group giữa request không re-query |
| `stop` chỉ khi applied | Discount `stop=true` fail conditions không chặn discount sau |
| `where('coupon','')` | Coupon chuỗi rỗng được coi như không coupon |
| `products()` với cart không có product_id | `productIds` rỗng → `whereIn` rỗng → nhánh false; các nhánh khác vẫn xét |
| `purchasable.product` null | `collections`/`brands` map ra null → filter bỏ; có thể bỏ sót discount collection/brand |

---

## 10. AbstractDiscountType

`src/DiscountTypes/AbstractDiscountType.php` — implements `DiscountTypeInterface`.

### 10.1 `with(DiscountContract $discount): self`

Gán `$this->discount = $discount`. Trả `$this` để chain.

### 10.2 `markAsUsed(CartContract $cart): self`

`AbstractDiscountType.php:37-47`

```php
$this->discount->uses = $this->discount->uses + 1;

if ($user = $cart->user) {
    $this->discount->users()->attach($user);
}

return $this;
```

- Tăng `uses` **trong memory**; caller phải `save()` (CreateOrder gọi `->discount->save()`).
- Attach user vào `discount_user` nếu cart có user. **Không dedupe** — mỗi lần markAsUsed tạo row mới.
- Nếu cart không có user → không ghi `discount_user`, chỉ tăng `uses`.

### 10.3 `getEligibleLines(CartContract $cart): Collection`

Mặc định trả `$cart->lines`. `AmountOff` override.

### 10.4 `checkDiscountConditions(CartContract $cart): bool`

`AbstractDiscountType.php:63-100`

```
$data = $this->discount->data;

// 1. Customer restriction
$customerIds = $this->discount->customers->pluck('id');
if ((! $customerIds->isEmpty() && ! $cart->customer)
    || (! $customerIds->isEmpty() && ! $customerIds->contains($cart->customer_id))) {
    return false;
}

// 2. Coupon
$cartCoupon = strtoupper($cart->coupon_code ?? '');
$conditionCoupon = strtoupper($this->discount->coupon ?? '');
$validCoupon = filled($conditionCoupon) ? ($cartCoupon === $conditionCoupon) : true;

// 3. Min spend
$minSpend = (int) ($data['min_prices'][$cart->currency->code] ?? 0) / (int) $cart->currency->factor;
$minSpend = (int) bcmul($minSpend, $cart->currency->factor);

$lines = $this->getEligibleLines($cart);
$validMinSpend = $minSpend ? $minSpend < $lines->sum('subTotal.value') : true;

// 4. Already consumed
$alreadyConsumed = $cart->consumedDiscountIds()->contains($this->discount->id);

// 5. Max uses
$validMaxUses = $this->discount->max_uses
    ? ($alreadyConsumed || $this->discount->uses < $this->discount->max_uses)
    : true;

// 6. Max uses per user
if (! $alreadyConsumed && $validMaxUses && $this->discount->max_uses_per_user) {
    $validMaxUses = $cart->user && ($this->usesByUser($cart->user) < $this->discount->max_uses_per_user);
}

return $validCoupon && $validMinSpend && $validMaxUses;
```

Chi tiết từng điều kiện:

| # | Điều kiện | Logic | Ghi chú |
|---|---|---|---|
| 1 | Customer restriction | Nếu discount có `customers` và (cart không có customer HOẶC customer_id không nằm trong danh sách) → false | Chỉ áp cho đúng customer |
| 2 | Coupon | Nếu discount có coupon → cart coupon phải khớp (uppercase) | Discount không coupon → true |
| 3 | Min spend | `min_prices[currency.code]` (minor units) → chuyển qua lại factor → so sánh **strictly less** với tổng `subTotal.value` của eligible lines | `minSpend < sum` — bằng nhau → **false** |
| 4 | Already consumed | Cart đã tạo draft order với discount này → bỏ qua max_uses | Tránh retry bị chặn |
| 5 | Max uses | `uses < max_uses` hoặc đã consumed | |
| 6 | Max uses per user | Nếu chưa consumed và có `max_uses_per_user` → cart **phải có user** và `usesByUser < max` | Guest bị chặn nếu discount có per-user limit |

**Quirk min spend:** `(int) ($minor / factor)` **cắt phần lẻ** trước khi nhân lại. Ví dụ `min_prices.GBP = 5050`, factor 100 → `5050/100 = 50.5` → `(int) 50` → `50*100 = 5000`. Ngưỡng thực tế bị hạ xuống bội số nguyên của currency. Với JPY (factor 1) không bị.

**Quirk coupon:** `checkDiscountConditions` kiểm tra coupon lần nữa dù `getDiscounts` đã filter. Nếu cart coupon thay đổi giữa query và apply (cùng request) → có thể fail.

### 10.5 `addDiscountBreakdown(CartContract $cart, DiscountBreakdown $breakdown)`

```php
if (! $cart->discountBreakdown) {
    $cart->discountBreakdown = collect();
}
$cart->discountBreakdown->push($breakdown);
return $this;
```

- `DiscountBreakdown` value object: `(Price $price, Collection $lines, Discount $discount)`.
- `$lines` là collection `DiscountBreakdownLine(line: CartLine, quantity: int)`.

### 10.6 `usesByUser(Authenticatable $user): int`

```php
return $this->discount->users()
    ->whereUserId($user->getKey())
    ->count();
```

- Đếm **rows** trong `discount_user`, không phải `uses`.
- Vì `markAsUsed` attach mỗi lần → có thể > số order thực tế nếu mark nhiều lần.

---

## 11. AmountOff

`src/DiscountTypes/AmountOff.php`

### 11.1 `getName()`

`__('lunarpanel::discount.form.amount_off.heading')` — chuỗi admin, không ảnh hưởng logic.

### 11.2 `apply(CartContract $cart)`

`AmountOff.php:25-44`

```php
$data = $this->discount->data;

if (! $this->checkDiscountConditions($cart)) {
    return $cart;
}

if ($data['fixed_value'] ?? false) {
    return $this->applyFixedValue(
        values: $data['fixed_values'] ?? [],
        cart: $cart,
    );
}

return $this->applyPercentage(
    value: $data['percentage'] ?? 0,
    cart: $cart
);
```

- `fixed_value` truthy → fixed amount.
- Ngược lại (kể cả `data = []`) → percentage với `0` → không giảm gì.
- `data` NULL → `$data['fixed_value']` trên null → PHP 8 warning/error? `$this->discount->data` cast array; nếu DB NULL → `null`. `$data['fixed_value'] ?? false` trên null → `false` (null coalescing an toàn). `$data['percentage'] ?? 0` → 0. OK.

### 11.3 `applyFixedValue(array $values, CartContract $cart)`

`AmountOff.php:49-160`

```
$currency = $cart->currency;
$decimal = ($values[$currency->code] ?? 0) / $currency->factor;
$value = (int) bcmul($decimal, $currency->factor);

$lines = $this->getEligibleLines($cart);

$linesSubtotal = $lines->sum(fn ($line) => ($line->subTotalDiscounted ?? $line->subTotal)->value);

if (! $value || $linesSubtotal < $value) {
    return $cart;                    // không đủ tiền hoặc value = 0
}

$divisionalAmount = $value / $linesSubtotal;
$remaining = $value;
$affectedLines = collect();

foreach ($lines as $line) {
    $subTotal = ($line->subTotalDiscounted ?? $line->subTotal)->value;
    $amount = (int) floor($subTotal * $divisionalAmount);

    if ($amount > $subTotal) {
        $amount = $subTotal;         // clamp
    }

    if ($line->discountTotal->value > $amount) {
        continue;                    // line đã có discount lớn hơn → bỏ qua
    }

    $remaining -= $amount;

    $line->discountTotal = new Price($amount, $cart->currency, 1);
    $line->subTotalDiscounted = new Price($line->subTotal->value - $amount, $cart->currency, 1);

    $affectedLines->push(new DiscountBreakdownLine($line, $line->quantity));
}

// Spill phần dư
if ($remaining) {
    $lines->filter(fn ($line) => $line->subTotalDiscounted->value > 0)
        ->each(function ($line) use ($affectedLines, $cart, &$remaining) {
            if ($remaining <= 0) return;

            $amountAvailable = min($line->subTotalDiscounted->value, $remaining);
            $remaining -= $amountAvailable;

            $newDiscountTotal = $line->discountTotal->value + $amountAvailable;

            $line->discountTotal = new Price($newDiscountTotal, $cart->currency, 1);
            $line->subTotalDiscounted = new Price($line->subTotal->value - $newDiscountTotal, $cart->currency, 1);

            if (! $affectedLines->first(fn ($b) => $b->line == $line)) {
                $affectedLines->push(new DiscountBreakdownLine($line, $line->quantity));
            }
        });
}

if (! $cart->discounts) $cart->discounts = collect();
$cart->discounts->push($this);

$this->addDiscountBreakdown($cart, new DiscountBreakdown(
    price: new Price($value - $remaining, $cart->currency, 1),
    lines: $affectedLines,
    discount: $this->discount,
));
```

Đặc điểm:

- **Không cộng dồn** với discount trước: `line->discountTotal = $amount` (overwrite).
- `subTotalDiscounted` tính từ `line->subTotal` gốc, không phải từ `subTotalDiscounted` hiện tại.
- Nếu line đã có `discountTotal > amount` → skip hoàn toàn (không nhận phần nào).
- Nếu `amount == discountTotal` → vẫn ghi đè (không skip).
- Spill phần dư: ưu tiên line còn `subTotalDiscounted > 0`, cộng dồn vào `discountTotal` hiện tại.
- `value - remaining` = tổng thực tế đã giảm (có thể < value nếu không đủ line).
- Nếu `value > linesSubtotal` → **không giảm gì** (không clamp xuống subtotal). Đây là quyết định thiết kế: fixed amount lớn hơn giỏ → bỏ qua.
- Nếu `value == linesSubtotal` → proceeds, giảm hết.

**Ví dụ 1 — 3 lines bằng nhau, value = 1000:**

| Line | subTotal | `floor(subTotal * 1/3)` | Sau spill |
|---|---:|---:|---:|
| 1 | 1000 | 333 | 334 |
| 2 | 1000 | 333 | 333 |
| 3 | 1000 | 333 | 333 |

remaining = 1000 - 999 = 1 → spill vào line 1 (subTotalDiscounted 667 > 0) → 334.

**Ví dụ 2 — 5 lines khác nhau, value = 1500:**

| Line | subTotal | floor | spill | final |
|---|---:|---:|---:|---:|
| 1 | 150 | 149 | +1 | 150 |
| 2 | 200 | 198 | +1 | 199 |
| 3 | 400 | 397 | 0 | 397 |
| 4 | 400 | 397 | 0 | 397 |
| 5 | 360 | 357 | 0 | 357 |
| **Tổng** | **1510** | **1498** | **2** | **1500** |

### 11.4 `applyPercentage(float $value, CartContract $cart)`

`AmountOff.php:229-290`

```
$lines = $this->getEligibleLines($cart);
$affectedLines = collect();
$totalDiscount = 0;

foreach ($lines as $line) {
    $subTotal = $line->subTotal->value;
    $subTotalDiscounted = $line->subTotalDiscounted?->value ?: 0;
    $lineDiscount = $line->discountTotal?->value ?: 0;

    if ($subTotalDiscounted) {
        $subTotal = $subTotalDiscounted;     // dùng giá đã giảm trước đó
    }

    $amount = (int) round($subTotal * ($value / 100));

    if ($lineDiscount > $amount) {
        continue;                            // line đã có discount lớn hơn
    }

    $totalDiscount += $amount;

    $line->discountTotal = new Price($lineDiscount + $amount, $cart->currency, 1);
    $line->subTotalDiscounted = new Price($subTotal - $amount, $cart->currency, 1);

    $affectedLines->push(new DiscountBreakdownLine($line, $line->quantity));
}

if (! $cart->discounts) $cart->discounts = collect();

if ($totalDiscount <= 0) {
    return $cart;                            // không push discount
}

$cart->discounts->push($this);

$this->addDiscountBreakdown($cart, new DiscountBreakdown(
    price: new Price($totalDiscount, $cart->currency, 1),
    lines: $affectedLines,
    discount: $this->discount,
));
```

Đặc điểm:

- **Cộng dồn** với discount trước: `lineDiscount + amount`.
- Base tính là `subTotalDiscounted` nếu đã có (giảm trên giá đã giảm) → hiệu ứng lãi kép.
- Skip nếu `lineDiscount > amount` (strict). Nếu bằng → vẫn cộng.
- Nếu `totalDiscount <= 0` → không push `$this` vào `cart->discounts`, không breakdown.
- `subTotalDiscounted = subTotal - amount` (không clamp 0; nếu amount > subTotal có thể âm — nhưng amount = pct% nên ≤ subTotal nếu pct ≤ 100).

**Ví dụ — 10% rồi 20% trên line 1000:**

| Discount | Base | Amount | lineDiscount | subTotalDiscounted |
|---|---:|---:|---:|---:|
| 10% | 1000 | 100 | 100 | 900 |
| 20% | 900 | 180 | 280 | 720 |

Cart discountTotal = 280, subTotalDiscounted = 720. Tax 20% trên 720 = 144, total = 864. (Test `can apply multiple discounts to the same line`.)

**Ví dụ — 10.25% trên 1000:**

`round(1000 * 0.1025) = round(102.5) = 103` → subTotalDiscounted 897 → tax 20% = `round(179.4) = 179` → total 1076.

### 11.5 `getEligibleLines(CartContract $cart)`

`AmountOff.php:165-224`

```
$collectionIds          = $discount->collections->where('pivot.type','limitation')->pluck('id');
$collectionExclusionIds = $discount->collections->where('pivot.type','exclusion')->pluck('id');
$brandIds               = $discount->brands->where('pivot.type','limitation')->pluck('id');
$brandExclusionIds      = $discount->brands->where('pivot.type','exclusion')->pluck('id');

$productIds = $discount->discountableLimitations
    ->reject(fn ($l) => ! $l->discountable)
    ->map(fn ($l) => get_class($l->discountable).'::'.$l->discountable->id);

$productExclusionIds = $discount->discountableExclusions
    ->reject(fn ($l) => ! $l->discountable)
    ->map(fn ($l) => get_class($l->discountable).'::'.$l->discountable->id);

$lines = $cart->lines;

// 1. Collection limitation → chỉ giữ line có product thuộc collection
if ($collectionIds->count()) {
    $lines = $lines->filter(fn ($line) =>
        $line->purchasable->product()->whereHas('collections', fn ($q) =>
            $q->whereIn((new Collection)->getTable().'.id', $collectionIds)
        )->exists()
    );
}

// 2. Collection exclusion → loại line có product thuộc collection
if ($collectionExclusionIds->count()) {
    $lines = $lines->reject(fn ($line) =>
        $line->purchasable->product()->whereHas('collections', fn ($q) =>
            $q->whereIn((new Collection)->getTable().'.id', $collectionExclusionIds)
        )->exists()
    );
}

// 3. Brand limitation → loại line có brand không nằm trong danh sách
if ($brandIds->count()) {
    $lines = $lines->reject(fn ($line) =>
        ! $brandIds->contains($line->purchasable->product->brand_id)
    );
}

// 4. Brand exclusion → loại line có brand trong danh sách
if ($brandExclusionIds->count()) {
    $lines = $lines->reject(fn ($line) =>
        $brandExclusionIds->contains($line->purchasable->product->brand_id)
    );
}

// 5. Product/variant limitation → chỉ giữ line khớp
if ($productIds->count()) {
    $lines = $lines->filter(fn ($line) =>
        $productIds->contains(get_class($line->purchasable).'::'.$line->purchasable->id)
        || $productIds->contains(get_class($line->purchasable->product).'::'.$line->purchasable->product->id)
    );
}

// 6. Product/variant exclusion → loại line khớp
if ($productExclusionIds->count()) {
    $lines = $lines->reject(fn ($line) =>
        $productExclusionIds->contains(get_class($line->purchasable).'::'.$line->purchasable->id)
        || $productExclusionIds->contains(get_class($line->purchasable->product).'::'.$line->purchasable->product->id)
    );
}

return $lines;
```

Thứ tự áp dụng: **limitation → exclusion → limitation → exclusion → limitation → exclusion**. Kết quả cuối là giao của các điều kiện.

**Quirk `get_class()` vs morph alias:** `AmountOff::getEligibleLines` dùng `get_class($model)` ở **cả hai phía** (discountable target và cart line purchasable/product), nên chúng nhất quán với nhau và matching hoạt động (test product/variant limitation pass). Tuy nhiên:

- `get_class()` trả FQCN thật (ví dụ `Lunar\Models\ProductVariant`), **không** dùng morph map alias (`product_variant`).
- Nếu discountable target và line purchasable là **các class khác nhau** nhưng cùng entity (ví dụ custom `App\Models\Product` override vs `Lunar\Models\Product`), so sánh sẽ fail.
- Nếu một bên là contract/alias và bên kia là concrete class → fail.

**Đề xuất rebuild:** dùng `getMorphClass()` (hoặc morph name) thay vì `get_class()` để nhất quán với `discountables.discountable_type` và hỗ trợ model override.

### 11.6 AmountOff quirks summary

| Quirk | Chi tiết |
|---|---|
| Fixed overwrite | Không cộng dồn discount trước; ghi đè `discountTotal` |
| Fixed skip | Line có discount cũ > amount bị bỏ qua hoàn toàn |
| Fixed > subtotal | Bỏ qua toàn bộ, không clamp |
| Fixed spill | Phần dư dồn vào line còn tiền, cộng dồn |
| Percentage additive | Cộng dồn, tính trên `subTotalDiscounted` |
| Percentage skip | Line có discount cũ > amount bị bỏ qua |
| `condition` discountables ignored | AmountOff không đọc `condition`, chỉ `limitation`/`exclusion` |
| `get_class()` | Nhất quán 2 phía nhưng bỏ qua morph map; fail nếu 2 phía khác class |
| `subTotalDiscounted` null | `?->value ?: 0` → 0; `if ($subTotalDiscounted)` false → dùng `subTotal` gốc |
| `discountTotal` null | `?->value ?: 0` |

---

## 12. BuyXGetY

`src/DiscountTypes/BuyXGetY.php`

### 12.1 `getName()`

`__('lunarpanel::discount.form.buy_x_get_y.heading')`.

### 12.2 `getRewardQuantity($linesQuantity, $minQty, $rewardQty, $maxRewardQty = null)`

`BuyXGetY.php:37-46`

```php
if ($linesQuantity < $minQty) {
    return 0;
}

$result = floor(($linesQuantity / ($minQty ?: 1)) * $rewardQty);

return $maxRewardQty ? min($result, $maxRewardQty) : $result;
```

| Input | Output |
|---|---|
| 1, 1, 1, null | 1 |
| 2, 1, 1, null | 2 |
| 2, 2, 1, null | 1 |
| 10, 10, 1, null | 1 |
| 10, 1, 1, null | 10 |
| 10, 1, 1, 5 | 5 |
| 3, 2, 1, 10 | 1 |
| 0, 1, 1, null | 0 |
| 4, 5, 3, null | 0 |
| 5, 5, 3, null | 3 |
| 10, 5, 3, null | 6 |
| 10, 5, 3, 5 | 5 |

Công thức: `floor(linesQty / minQty) * rewardQty`, clamp bởi `maxRewardQty`.

### 12.3 `apply(CartContract $cart)`

`BuyXGetY.php:53-240`

```
1. if (! $this->checkDiscountConditions($cart)) return $cart;

2. $data = $this->discount->data;
   $minQty = $data['min_qty'] ?? null;
   $rewardQty = $data['reward_qty'] ?? 1;
   $maxRewardQty = $data['max_reward_qty'] ?? null;
   $automaticallyAddRewards = $data['automatically_add_rewards'] ?? false;

3. $hasCollectionDiscountables =
       $discount->discountableConditions->where('discountable_type', Collection::morphName())->isNotEmpty()
    || $discount->discountableRewards->where('discountable_type', Collection::morphName())->isNotEmpty();

4. if ($hasCollectionDiscountables) {
       $products = $cart->lines->map(fn ($line) => $line->purchasable->product)->unique('id');
       $products->loadMissing('collections');
       $productCollectionIds = $products->mapWithKeys(fn ($p) => [$p->id => $p->collections->pluck('id')]);
   }

5. $conditions = $cart->lines->reject(function ($line) {
       return ! $discount->discountableConditions->first(function ($item) use ($line) {
           if ($item->discountable_type == Product::morphName()
               && $item->discountable_id == $line->purchasable->product->id) return true;

           if ($item->discountable_type == ProductVariant::morphName()
               && $item->discountable_id == $line->purchasable->id) return true;

           if ($item->discountable_type == Collection::morphName()
               && ($productCollectionIds[$line->purchasable->product->id] ?? collect())->contains($item->discountable_id)) return true;

           return false;
       });
   });

6. $totalQuantity = $conditions->sum('quantity');

7. if (! $conditions->count() || ($minQty && $totalQuantity < $minQty)) return $cart;

8. $totalRewardQty = $this->getRewardQuantity($totalQuantity, $minQty, $rewardQty, $maxRewardQty);

9. if (! $totalRewardQty) return $cart;

10. $remainingRewardQty = $totalRewardQty;
    $affectedLines = collect();
    $discountTotal = 0;

11. $rewardLines = $cart->lines
        ->filter(fn ($line) => $discount->discountableRewards->first(/* same matching */))
        ->sortBy('unitPrice.value');       // rẻ nhất trước

12. foreach ($rewardLines as $rewardLine) {
        if (! $remainingRewardQty) continue;

        $remainder = (int) floor($remainingRewardQty);
        $qtyToAllocate = $remainder;

        if ($rewardLine->quantity < $remainder) {
            $remainder = $rewardLine->quantity % $remainingRewardQty;
            $qtyToAllocate = (int) round(($remainingRewardQty - $remainder) / $rewardLine->quantity);
        }

        if ($rewardLine->quantity == 1 && $remainder) {
            $qtyToAllocate = 1;
            $remainder = $remainder - 1;
        }

        if (! $qtyToAllocate) continue;

        $affectedLines->push(new DiscountBreakdownLine($rewardLine, $qtyToAllocate));

        $conditionQtyToAllocate = $qtyToAllocate * ($minQty - $rewardQty);

        $conditions->each(function ($conditionLine) use (&$conditionQtyToAllocate, $affectedLines) {
            if (! $conditionQtyToAllocate) return;

            $qtyCanBeApplied = min(
                $conditionQtyToAllocate,
                $conditionLine->quantity - ($affectedLines->firstWhere('line', $conditionLine)?->quantity ?? 0)
            );

            if ($qtyCanBeApplied > 0) {
                $conditionQtyToAllocate -= $qtyCanBeApplied;
                $affectedLines->push(new DiscountBreakdownLine($conditionLine, $qtyCanBeApplied));
            }
        });

        $remainingRewardQty -= $qtyToAllocate;

        $subTotal = $rewardLine->subTotal->value;
        $unitPrice = $rewardLine->unitPrice->value;
        $lineDiscountTotal = $unitPrice * $qtyToAllocate;
        $discountTotal += $lineDiscountTotal;

        $rewardLine->discountTotal = new Price($lineDiscountTotal, $cart->currency, 1);
        $rewardLine->subTotalDiscounted = new Price($subTotal - $lineDiscountTotal, $cart->currency, 1);

        if (! $cart->freeItems) $cart->freeItems = collect();
        $cart->freeItems->push($rewardLine->purchasable);
    }

13. if ($automaticallyAddRewards) {
        [$affectedLines, $discountTotal] = $this->processAutomaticRewards($cart, $remainingRewardQty, $affectedLines, $discountTotal);
    }

14. $this->addDiscountBreakdown($cart, new DiscountBreakdown(
        price: new Price($discountTotal, $cart->currency, 1),
        lines: $affectedLines,
        discount: $this->discount,
    ));

15. $cart->discounts->push($this);

16. return $cart;
```

### 12.4 Điều kiện & reward matching

**Condition matching** (bước 5):

| `discountable_type` | Match khi |
|---|---|
| `Product::morphName()` | `discountable_id == line.purchasable.product.id` |
| `ProductVariant::morphName()` | `discountable_id == line.purchasable.id` |
| `Collection::morphName()` | product của line thuộc collection `discountable_id` |

**Reward matching** (bước 11): cùng logic, nhưng dùng `discountableRewards`.

- `BuyXGetY` **không** đọc `limitation`/`exclusion`. Chỉ `condition` + `reward`.
- `checkDiscountConditions` vẫn chạy (source line 55) → min spend, customer restriction, max uses per user được enforce. (Comment trong `BuyXGetYConditionsTest` nói ngược lại là **stale**; test thực tế xác nhận min spend/customer được enforce.)

### 12.5 Phân bổ reward — thuật toán

Mục tiêu: phân bổ `totalRewardQty` đơn vị miễn phí cho các reward line, ưu tiên line **rẻ nhất** (`sortBy('unitPrice.value')`).

Với mỗi reward line:

```
remainder = floor(remainingRewardQty)
qtyToAllocate = remainder

if (rewardLine.quantity < remainder) {
    remainder = rewardLine.quantity % remainingRewardQty
    qtyToAllocate = round((remainingRewardQty - remainder) / rewardLine.quantity)
}

if (rewardLine.quantity == 1 && remainder) {
    qtyToAllocate = 1
    remainder -= 1
}

if (!qtyToAllocate) continue
```

Đây là logic **khá lạ** (chia lấy nguyên + modulo) và có thể phân bổ không đúng kỳ vọng khi nhiều reward line. Ví dụ:

- remaining = 3, reward line qty = 2 → `2 < 3` → remainder = `2 % 3 = 2`; qtyToAllocate = `round((3-2)/2) = round(0.5) = 1`. → chỉ 1 đơn vị.
- remaining = 3, reward line qty = 1 → `1 < 3` → remainder = `1 % 3 = 1`; qtyToAllocate = `round((3-1)/1) = 2`; sau đó `quantity == 1 && remainder` → qtyToAllocate = 1, remainder = 0. → 1 đơn vị.
- remaining = 5, reward line qty = 5 → `5 < 5` false → qtyToAllocate = 5.

**Khuyến nghị rebuild:** thay bằng phân bổ tuần tự đơn giản: lấy `min(remaining, line.quantity)` cho từng line rẻ nhất, lặp đến hết. Ghi chú rõ đây là **hành vi gốc** vs **hành vi nên có**.

### 12.6 Condition quantity breakdown

`conditionQtyToAllocate = qtyToAllocate * (minQty - rewardQty)`

- Mục đích: ghi nhận số lượng condition product "đã dùng" để đổi reward, phục vụ hiển thị breakdown (không ảnh hưởng tiền).
- Nếu `minQty = null` → `null - rewardQty` = `-rewardQty` (PHP 8: null coerced 0) → số âm → `if (! $conditionQtyToAllocate)` truthy? `-1` truthy → vào loop; `qtyCanBeApplied = min(-1, ...)` = -1 → `> 0` false → không push. Kết quả: không có condition breakdown. Không crash.
- Nếu `minQty = rewardQty` → 0 → bỏ qua.

### 12.7 `processAutomaticRewards(...)`

`BuyXGetY.php:242-420` — chỉ chạy khi `automatically_add_rewards = true`.

```
$addedRewardLines = [];   // key = morphClass:id

if ($remainingRewardQty > 0) {
    $fulfillableCollectionProducts = [];

    $fulfillableRewards = $discount->discountableRewards->filter(function ($reward) use (&$fulfillableCollectionProducts) {
        $rewardItem = $reward->discountable;
        if (! $rewardItem) return false;

        if ($rewardItem instanceof Collection) {
            $fulfillableCollectionProducts[$rewardItem->id] = $rewardItem->products()
                ->with('variants')->get()
                ->filter(fn ($p) => $p->variants->first()?->canBeFulfilledAtQuantity(1))
                ->values();
            return $fulfillableCollectionProducts[$rewardItem->id]->isNotEmpty();
        }

        if ($rewardItem instanceof Purchasable) {
            return $rewardItem->canBeFulfilledAtQuantity(1);
        }

        return (bool) $rewardItem->variants->first()?->canBeFulfilledAtQuantity(1);
    });

    if ($fulfillableRewards->isEmpty()) return [$affectedLines, $discountTotal];

    while ($remainingRewardQty > 0) {
        $selectedRewardItem = $fulfillableRewards->random()->discountable;

        if ($selectedRewardItem instanceof Collection) {
            $product = $fulfillableCollectionProducts[$selectedRewardItem->id]->random();
            $purchasable = $product->variants->first();
            $selectedRewardItem = $product;
        } elseif ($selectedRewardItem instanceof Purchasable) {
            $purchasable = $selectedRewardItem;
        } else {
            $purchasable = $selectedRewardItem->variants->first();
        }

        if (! $purchasable) { $remainingRewardQty--; continue; }

        $rewardKey = $purchasable->getMorphClass().':'.$purchasable->id;
        $allocated = $addedRewardLines[$rewardKey]->quantity ?? 0;

        if (! $purchasable->canBeFulfilledAtQuantity($allocated + 1)) {
            $remainingRewardQty--; continue;
        }

        $rewardLine = $addedRewardLines[$rewardKey]
            ?? $cart->lines->first(fn ($line) => $line->purchasable->id == $purchasable->id);

        if ($rewardLine && isset($addedRewardLines[$rewardKey])) {
            $rewardLine->quantity++;
            $lineTotal = $rewardLine->unitPrice->value * $rewardLine->quantity;
            $unitQuantity = $purchasable->getUnitQuantity();
            $rewardLine->subTotal = new Price($lineTotal, $cart->currency, $unitQuantity);
            $rewardLine->total = new Price($lineTotal, $cart->currency, $unitQuantity);
        }

        if (! $rewardLine) {
            $rewardLine = $cart->lines()->make([
                'purchasable_type' => $purchasable->getMorphClass(),
                'purchasable_id' => $purchasable->id,
                'quantity' => 1,
            ]);

            if (! $cart->freeItems) $cart->freeItems = collect();
            if (! $cart->freeItems->contains($selectedRewardItem)) $cart->freeItems->push($selectedRewardItem);

            $rewardLine = app(Pipeline::class)
                ->send($rewardLine)
                ->through(config('lunar.cart.pipelines.cart_lines', []))
                ->thenReturn(function ($cartLine) {
                    $cartLine->cacheProperties();
                    return $cartLine;
                });

            $unitQuantity = $purchasable->getUnitQuantity();
            $rewardLine->subTotal = new Price($rewardLine->unitPrice->value, $cart->currency, $unitQuantity);
            $rewardLine->taxAmount = new Price(0, $cart->currency, $unitQuantity);
            $rewardLine->total = new Price($rewardLine->unitPrice->value, $cart->currency, $unitQuantity);

            $addedRewardLines[$rewardKey] = $rewardLine;
        }

        $meta = $rewardLine->meta ?? json_decode('{}');
        if (! isset($meta->added_by_discount)) $meta->added_by_discount = [];
        if (! isset($meta->added_by_discount[$this->discount->id])) {
            $meta->added_by_discount[$this->discount->id] = 1;
        } else {
            $meta->added_by_discount[$this->discount->id]++;
        }

        $affectedLine = $affectedLines->first(fn ($line) => $line->line == $rewardLine);
        if (! $affectedLine) {
            $affectedLines->push(new DiscountBreakdownLine($rewardLine, 1));
        } else {
            $affectedLine->quantity++;
        }

        $unitPrice = $rewardLine->unitPrice->value;
        $discountTotal += $unitPrice;

        if ($discountTotal > $rewardLine->subTotal->value) {
            $discountTotal = $rewardLine->subTotal->value;
        }

        $rewardLine->discountTotal = new Price($discountTotal, $cart->currency, 1);
        $rewardLine->subTotalDiscounted = new Price(
            max(0, $rewardLine->subTotal->value - $rewardLine->discountTotal->value),
            $cart->currency, 1
        );
        $rewardLine->meta = $meta;
        $rewardLine->save();

        $remainingRewardQty--;
    }
}

return [$affectedLines, $discountTotal];
```

Đặc điểm:

- Chọn reward **random** trong các reward fulfillable.
- Với Collection reward → chọn product random trong collection, lấy variant đầu tiên.
- Nếu reward đã có trong cart (line của shopper) → **không tăng quantity** (giữ quantity shopper chọn), chỉ dùng line đó để discount.
- Nếu reward do chính lượt này thêm → tăng quantity trên line đó.
- Tạo line mới qua `cart->lines()->make()` + chạy `cart_lines` pipeline (`GetUnitPrice`) + set subTotal/taxAmount/total.
- `meta.added_by_discount[discountId]` đếm số lượng reward đã thêm bởi discount.
- `$discountTotal` là **biến toàn cục** cho tất cả reward lines; bị clamp bởi `subTotal` của **line hiện tại** → có thể làm giảm discount của các line trước đó (quirk).
- `save()` line ngay trong `apply()` — khác với các line thường (chỉ mutate memory).
- `canBeFulfilledAtQuantity` kiểm tra tồn kho.

### 12.8 BuyXGetY quirks

| Quirk | Chi tiết |
|---|---|
| Không đọc limitation/exclusion | Chỉ condition + reward |
| `checkDiscountConditions` có chạy | Min spend, customer, per-user được enforce |
| Reward qty phân bổ lạ | Công thức modulo có thể phân bổ thiếu |
| `discountTotal` global + clamp theo line hiện tại | Có thể under-count |
| Push `$this` dù discountTotal = 0 | Nếu có reward qty nhưng không có reward line khớp → breakdown 0 + cart->discounts có discount |
| Reward line shopper có sẵn | Không tăng quantity, chỉ discount |
| Line mới `save()` ngay | Có thể ảnh hưởng cart lines collection |
| Random reward | Không deterministic — test khó, UX không đoán trước |
| `freeItems` push cả purchasable trùng | Không unique ở nhánh chính (chỉ unique ở automatic) |
| `minQty = null` | `conditionQtyToAllocate` âm → không breakdown condition |

---

## 13. Tax engine

### 13.1 `TaxManager`

`src/Managers/TaxManager.php` — extends `Illuminate\Support\Manager`.

```php
public function createSystemDriver()
{
    return $this->buildProvider(SystemTaxDriver::class);
}

public function buildProvider($provider)
{
    return $this->container->make($provider);
}

public function getDefaultDriver()
{
    return config('lunar.taxes.driver', 'system');
}
```

- Driver mặc định `system`.
- Có thể `Taxes::extend('custom', fn () => new CustomDriver)`.
- `Taxes::driver()` resolve theo config.
- Singleton.

`TaxDriver` interface (`src/Base/TaxDriver.php`):

```php
setShippingAddress(?Addressable $address = null): self
setCurrency(Currency $currency): self
setBillingAddress(?Addressable $address = null): self
setPurchasable(Purchasable $purchasable): self
setCartLine(CartLine $cartLine): self
setTaxZone(?TaxZone $taxZone = null): self
getBreakdown($subTotal): TaxBreakdown
```

### 13.2 `SystemTaxDriver`

`src/Drivers/SystemTaxDriver.php`

Properties:

| Property | Kiểu | Ghi chú |
|---|---|---|
| `$shippingAddress` | `?Addressable` | |
| `$billingAddress` | `?Addressable` | Không dùng trong `getBreakdown` hiện tại |
| `$currency` | `Currency` | |
| `$purchasable` | `Purchasable` | |
| `$cartLine` | `?CartLine` | Không dùng trong `getBreakdown` hiện tại |
| `$taxZone` | `?TaxZoneContract` | Override |

### 13.3 `getBreakdown($subTotal)` — thuật toán đầy đủ

`SystemTaxDriver.php:118-189`

```
1. $taxZone = $this->taxZone ?? app(GetTaxZone::class)->execute($this->shippingAddress);
2. $taxClass = $this->purchasable->getTaxClass();

3. $taxAmounts = Blink::once('tax_zone_rates_'.$taxZone->id.'_'.$taxClass->id, function () use ($taxClass, $taxZone) {
       return $taxZone->taxAmounts()->whereTaxClassId($taxClass->id)->get();
   });

4. if (prices_inc_tax()) {
       $totalTaxPercentage = $taxAmounts->sum('percentage') / 100;   // 0.20 cho 20%
       $priceExTax = round($subTotal / (1 + $totalTaxPercentage));

       if ($this->defaultTaxZone()->id === $taxZone->id) {
           $breakdown = new TaxBreakdown;
           $taxTally = 0;

           foreach ($taxAmounts as $key => $amount) {
               if ($taxAmounts->keys()->last() == $key) {
                   $result = $subTotal - $priceExTax - $taxTally;   // last-amount correction
               } else {
                   $result = round($priceExTax * ($amount->percentage / 100));
               }

               $taxTally += $result;

               $breakdown->addAmount(new TaxBreakdownAmount(
                   price: new Price((int) $result, $this->currency, $this->purchasable->getUnitQuantity()),
                   identifier: "tax_rate_{$amount->taxRate->id}",
                   description: $amount->taxRate->name,
                   percentage: $amount->percentage
               ));
           }

           return $breakdown;
       }

       $subTotal = $priceExTax;
   }

5. $breakdown = new TaxBreakdown;

   foreach ($taxAmounts as $amount) {
       $result = round($subTotal * ($amount->percentage / 100));

       $breakdown->addAmount(new TaxBreakdownAmount(
           price: new Price((int) $result, $this->currency, $this->purchasable->getUnitQuantity()),
           identifier: "tax_rate_{$amount->taxRate->id}",
           description: $amount->taxRate->name,
           percentage: $amount->percentage
       ));
   }

6. return $breakdown;
```

### 13.4 Tax zone resolution

`Actions\Taxes\GetTaxZone::execute(?Addressable $address)` (`GetTaxZone.php:10-34`):

```
1. if ($address && $address->postcode) {
       $postcodeZone = app(GetTaxZonePostcode::class)->execute($address->postcode);
       if ($postcodeZone) return $postcodeZone->taxZone;
   }

2. if ($address && $address->state) {
       $stateZone = app(GetTaxZoneState::class)->execute($address->state, $address->country_id);
       if ($stateZone) return $stateZone->taxZone;
   }

3. if ($address && $address->country_id) {
       $countryZone = app(GetTaxZoneCountry::class)->execute($address->country_id);
       if ($countryZone) return $countryZone->taxZone;
   }

4. return TaxZone::getDefault();
```

**Thứ tự ưu tiên:** postcode → state → country → default.

- Postcode chỉ xét nếu `$address->postcode` truthy.
- State chỉ xét nếu `$address->state` truthy; truyền `country_id` để disambiguate.
- Country chỉ xét nếu `country_id` truthy.
- Không có address → default zone.
- Nếu default zone cũng null → trả `null` → `SystemTaxDriver` gọi `$taxZone->id` → **fatal error** (`Attempt to read property "id" on null`).

### 13.5 `GetTaxZonePostcode`

`GetTaxZonePostcode.php:17-96`

```
execute($postcode):
    $postcodeZone = $this->getZoneMatches($postcode);

    if ($postcodeZone instanceof TaxZonePostcode) return $postcodeZone;
    if (! $postcodeZone) return null;

    $match = $postcodeZone->map(fn ($pZone) => [
        'postcode' => $pZone,
        'matches' => $this->matchWildcard($pZone->postcode, $postcode),
    ])->sort(fn ($current, $next) => $current['matches'] < $next['matches'])->first();

    if (! $match) return null;

    return $match['postcode'];

getZoneMatches($postcode):
    $postcode = (string) $postcode;

    $query = TaxZonePostcode::whereHas('taxZone', fn ($q) => $q->where('active', true));

    if ($zone = $query->clone()->wherePostcode($postcode)->first()) {
        return $zone;                                  // exact match
    }

    return $query->clone()->where('postcode', 'LIKE', "{$postcode[0]}%")->get();   // prefix theo ký tự đầu
```

`matchWildcard($wildcard, $haystack)`:

```php
$wildcard = array_map(function ($val) {
    if ($val === '*') return $val;
    return "([{$val}])";                  // mỗi ký tự thành capture group
}, str_split($wildcard));

$regex = implode('', $wildcard);

$regex = str_replace(
    ['*', '\*', '\?'],                   // 3 search
    ['.*', '.'],                         // 2 replace → '?' bị replace bằng ''
    $regex
);

preg_match_all('/^'.$regex.'$/is', $haystack, $matches, PREG_SET_ORDER);

return count($matches[0] ?? []);
```

Đặc điểm:

- Exact match thắng tuyệt đối (query riêng).
- Nếu không exact → lấy các postcode có **cùng ký tự đầu** (`LIKE 'S%'`).
- Mỗi ký tự không phải `*` được escape thành character class `([x])` → regex an toàn với ký tự đặc biệt.
- `*` → `.*`.
- `?` → **literal `?`** (không phải wildcard): mỗi ký tự `?` được wrap thành `([?])` trước, nên search `'\?'` không khớp và không bị thay. Chỉ `*` là wildcard.
- `str_replace` có 3 search nhưng 2 replace; các search không khớp (`'\*'`, `'\?'`) không ảnh hưởng.
- `preg_match_all` với `PREG_SET_ORDER`; `count($matches[0])` = số capture group khớp = số ký tự literal khớp.
- Sort ascending theo số match → chọn **ít match nhất** (nhiều wildcard nhất). Đây là hành vi **ngược với kỳ vọng** (thường muốn match cụ thể nhất). Với 1 wildcard duy nhất trong DB, không lộ. Khuyến nghị rebuild: sort **descending** để chọn match cụ thể nhất.
- Comparator `fn ($current, $next) => $current['matches'] < $next['matches']` trả `bool` thay vì `int` — PHP coerce, sort không ổn định.

**Ví dụ wildcard (từ test):**

| Postcode DB | Input | Kết quả |
|---|---|---|
| `SW*` | `SW1 1TX` | match |
| `SW*` | `SW` | match |
| `SW*` | `SW2` | match |
| `SW*` | `SW3 3TT` | match |
| `90*` | `90210` | match |
| `A9A*` | `A9A-8A8` | match |
| `999*` | `999-98` | match |
| `A9999*` | `A9999BBB` | match |

### 13.6 `GetTaxZoneState`

`GetTaxZoneState.php:16-63`

```
execute($state, $countryId = null):
    $stateZone = TaxZoneState::whereHas('state', function ($query) use ($state, $countryId) {
        $query->where(fn ($q) => $q->where('name', $state)->orWhere('code', $state));

        if ($countryId) {
            $query->where(fn ($q) => $q->whereNull('country_id')->orWhere('country_id', $countryId));
        }
    })->whereHas('taxZone', fn ($q) => $q->where('active', true))->first();

    return $stateZone ?: null;
```

- Match theo **name** hoặc **code** của `states`.
- Nếu có `countryId`: state phải có `country_id` null **hoặc** đúng country → tránh nhầm `WA` (Western Australia vs Washington).
- Chỉ state thuộc tax zone `active=true`.
- Trả `TaxZoneState` hoặc null.

### 13.7 `GetTaxZoneCountry`

`GetTaxZoneCountry.php:10-34`

```php
TaxZoneCountry::whereHas('taxZone', fn (Builder $query) => $query->where('active', true))
    ->whereCountryId($countryId)
    ->first();
```

- Match `country_id`.
- Chỉ zone active.
- Trả `TaxZoneCountry` hoặc null.

### 13.8 `TaxZoneCustomerGroup` — không dùng trong engine

- Bảng `tax_zone_customer_groups` (tax_zone_id, customer_group_id).
- Model `TaxZoneCustomerGroup` có relations.
- **Không có code nào trong `SystemTaxDriver` / `GetTaxZone*` đọc bảng này.**
- Chỉ dùng trong admin (relation manager) và bị xóa cascade khi xóa tax zone.
- → Nếu muốn "tax zone theo customer group", phải custom tax driver hoặc custom `GetTaxZone`.

### 13.9 `TaxZone` model

`src/Models/TaxZone.php`

Fields: `id`, `name`, `zone_type`, `price_display`, `active`, `default`, timestamps.

- casts: `active` bool, `default` bool.
- `HasDefaultRecord` → `TaxZone::getDefault()`.
- `booted()`:
  - `created`/`updated`: nếu `default` → set `default=false` cho zone khác.
  - `deleting`: transaction xóa countries, states, postcodes, customerGroups, taxRates (mỗi taxRate tự xóa amounts qua `TaxRate::booted`).
- Relations:
  - `countries(): HasMany` → `TaxZoneCountry`
  - `states(): HasMany` → `TaxZoneState`
  - `postcodes(): HasMany` → `TaxZonePostcode`
  - `customerGroups(): HasMany` → `TaxZoneCustomerGroup`
  - `taxRates(): HasMany` → `TaxRate`
  - `taxAmounts(): HasManyThrough` → `TaxRateAmount` qua `TaxRate`

`zone_type` (`country`, `states`, `postcodes`) và `price_display` (`tax_inclusive`, `tax_exclusive`) **chỉ là metadata admin**, không ảnh hưởng engine. `price_display` không thay thế `prices_inc_tax()`.

### 13.10 `TaxRate` / `TaxRateAmount` / `TaxClass`

`TaxRate`:

| Cột | Kiểu | Default |
|---|---|---|
| `id` | bigint | |
| `tax_zone_id` | FK nullable | |
| `priority` | tinyint unsigned | 1, index |
| `name` | string | |
| timestamps | | |

- `taxZone(): BelongsTo`
- `taxRateAmounts(): HasMany`
- `booted deleting`: transaction xóa `taxRateAmounts`.

`TaxRateAmount`:

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint | |
| `tax_class_id` | FK nullable | |
| `tax_rate_id` | FK nullable | |
| `percentage` | decimal(7,3) | index; ví dụ 20.000 |
| timestamps | | |

- `taxRate(): BelongsTo`
- `taxClass(): BelongsTo`
- Public property `$total` (không dùng).

`TaxClass`:

| Cột | Kiểu | Default |
|---|---|---|
| `id` | bigint | |
| `name` | string | |
| `default` | bool | false, index (thêm 2022_01_12) |
| timestamps | | |

- `HasDefaultRecord` → `TaxClass::getDefault()`.
- `booted created/updated`: nếu `default` → set default false cho class khác.
- `taxRateAmounts(): HasMany`
- `productVariants(): HasMany`

`ProductVariant.getTaxClass()`:

```php
return Blink::once("tax_class_{$this->tax_class_id}", fn () => $this->taxClass);
```

→ memo theo `tax_class_id`.

### 13.11 Exact math — inclusive

Khi `prices_inc_tax() === true`:

```
totalTaxPercentage = sum(taxAmounts.percentage) / 100
priceExTax        = round(subTotal / (1 + totalTaxPercentage))
```

**Nhánh A — tax zone hiện tại == default zone:**

```
taxTally = 0
for each amount (theo thứ tự id):
    if amount là cuối:
        result = subTotal - priceExTax - taxTally
    else:
        result = round(priceExTax * amount.percentage / 100)
    taxTally += result
    breakdown.add(result, identifier = "tax_rate_{taxRateId}", description = taxRate.name, percentage)
```

- Tổng các amount **luôn bằng** `subTotal - priceExTax` (nhờ last-amount correction).
- Amount cuối có thể lệch 1 minor unit so với công thức thường.

**Nhánh B — tax zone khác default zone:**

```
subTotal = priceExTax
for each amount:
    result = round(priceExTax * amount.percentage / 100)
    breakdown.add(result, ...)
```

- Không có last-amount correction → tổng các amount có thể **không bằng** `subTotal - priceExTax`.
- Lý do: khi zone khác default, engine giả định giá đã bao gồm thuế của zone đó nhưng không có "điểm neo" để bù.

**Ví dụ inclusive đơn rate:**

| subTotal | rate | priceExTax | tax | Ghi chú |
|---:|---:|---:|---:|---|
| 999 | 20% | `round(999/1.2)=833` | `999-833=166` | Test `can get breakdown price inc` |
| 1000 | 20% | `round(833.33)=833` | `167` | |
| 1200 | 20% | `1000` | `200` | |

**Ví dụ inclusive đa rate (default zone):**

subTotal = 1000, rates 10% + 15% (tổng 25%):

- priceExTax = `round(1000/1.25) = 800`
- amount 1 (10%): `round(800*0.10) = 80`
- amount 2 (15%, cuối): `1000 - 800 - 80 = 120`
- Tổng tax = 200 = 25% của 800.

**Ví dụ inclusive đa rate (non-default zone):**

subTotal = 1000, rates 8.25% + 10% (tổng 18.25%):

- priceExTax = `round(1000/1.1825) = round(845.665...) = 846`
- amount 1: `round(846*0.0825) = round(69.795) = 70`
- amount 2: `round(846*0.10) = round(84.6) = 85`
- Tổng tax = 155; `subTotal - priceExTax = 154` → lệch 1.

### 13.12 Exact math — exclusive

Khi `prices_inc_tax() === false`:

```
for each amount:
    result = round(subTotal * amount.percentage / 100)
    breakdown.add(result, ...)
```

- Không có last-amount correction.
- Tổng tax = sum các amount; có thể lệch 1 so với `round(subTotal * totalPct/100)`.

**Ví dụ:**

| subTotal | rate | tax |
|---:|---:|---:|
| 833 | 20% | `round(166.6)=167` (test `can get breakdown`) |
| 1000 | 20% | 200 |
| 1000 | 10% + 15% | 100 + 150 = 250 |
| 999 | 20% | `round(199.8)=200` |

### 13.13 Multi-rate allocation & last-amount correction

- Thứ tự `taxAmounts`: `HasManyThrough` không có `orderBy` → thứ tự DB trả về (thực tế thường theo `tax_rate_amounts.id`, tức thứ tự insert; không được đảm bảo bởi SQL standard).
- "Last" = phần tử cuối của collection theo thứ tự đó.
- Chỉ áp dụng correction khi **inclusive + default zone**.
- Correction đảm bảo `sum(taxBreakdown) == subTotal - priceExTax` tuyệt đối.
- Nếu `taxAmounts` rỗng:
  - inclusive default: breakdown rỗng, không tax.
  - inclusive non-default: `subTotal = priceExTax = subTotal`, breakdown rỗng.
  - exclusive: breakdown rỗng.

### 13.14 Rounding & Blink cache

- `Blink::once('tax_zone_rates_{zoneId}_{classId}', ...)` cache danh sách `TaxRateAmount` trong request.
- Nếu sửa tax rate amount trong cùng request → cache cũ vẫn dùng.
- `Price::getPriceableTaxRate` cache riêng `price_tax_rate_{classId}_{zoneId}`.
- `TaxZone::getDefault()` cache `lunar_default_...`.
- `ProductVariant::getTaxClass()` cache `tax_class_{id}`.

### 13.15 Tax breakdown value objects

`TaxBreakdown`:

```php
public function __construct(public ?Collection $amounts = null)
{
    $this->amounts = $amounts ?: collect();
}

public function addAmount(TaxBreakdownAmount $taxBreakdownAmount)
{
    $this->amounts->push($taxBreakdownAmount);
}
```

`TaxBreakdownAmount`:

```php
public function __construct(
    public Price $price,
    public string $identifier,      // "tax_rate_{taxRateId}"
    public string $description,     // taxRate.name
    public float $percentage,
) {}
```

### 13.16 `CalculateTax` pipeline — tổng hợp

`src/Pipelines/Cart/CalculateTax.php:21-122`

```
$taxBreakDownAmounts = collect();

foreach ($cart->lines as $cartLine) {
    $subTotal = $cartLine->subTotal?->value;
    $unitQuantity = $cartLine->purchasable->getUnitQuantity();

    if (! is_null($cartLine->subTotalDiscounted?->value)) {
        $subTotal = $cartLine->subTotalDiscounted?->value;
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
    $cart->taxTotal = new Price($taxTotal, $cart->currency, 1);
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

    $shippingTaxTotal = $shippingTax->amounts->sum('price.value');
    $shippingTaxTotal = new Price($shippingTaxTotal, $cart->currency, 1);

    $cart->shippingTaxTotal = $shippingTaxTotal;
    $taxTotal += $shippingTaxTotal?->value;

    $taxBreakDownAmounts = $taxBreakDownAmounts->merge($shippingTax->amounts);

    $shippingTotal = $shippingSubTotal;
    if (! prices_inc_tax()) {
        $shippingTotal += $shippingTaxTotal?->value;
    }

    $shippingTotal = new Price($shippingTotal, $cart->currency, 1);
    $cart->shippingTotal = $shippingTotal;

    if ($cart->shippingAddress && ! $cart->shippingOptionOverride) {
        $cart->shippingAddress->taxBreakdown = $shippingTax;
        $cart->shippingAddress->shippingTaxTotal = $shippingTaxTotal;
        $cart->shippingAddress->shippingTotal = $shippingTotal;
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

return $next($cart);
```

Điểm chính:

- Line dùng `subTotalDiscounted` nếu có, ngược lại `subTotal`.
- `cart->taxTotal` set tạm trong loop rồi ghi đè cuối.
- Shipping tax dùng `purchasable = shippingOption` (shipping option phải implement `Purchasable` / có `getTaxClass`).
- Shipping total: inclusive → `subTotal`; exclusive → `subTotal + tax`.
- `cart->taxBreakdown` group theo `identifier` (tax rate id) và cộng dồn line + shipping.
- `cart->taxTotal` = sum(line taxAmount) + shipping tax.
- Nếu `shippingOptionOverride` được set → không gán breakdown vào `shippingAddress`.

---

## 14. Tax inclusive vs exclusive

### 14.1 Switch

`prices_inc_tax()` = `config('lunar.pricing.stored_inclusive_of_tax', false)`.

| Giá trị | Ý nghĩa | Hành vi |
|---|---|---|
| `false` (default) | Giá DB exclusive | Tax cộng thêm vào line total |
| `true` | Giá DB inclusive | Tax tách ra từ line total, line total giữ nguyên |

### 14.2 Cart line

`CalculateLines`:

```php
$unitPrice = $cartLine->unitPrice->unitDecimal(false) * $cart->currency->factor;
$subTotal = (int) round($unitPrice * $cartLine->quantity, $cart->currency->decimal_places);

$cartLine->subTotal = new Price($subTotal, $cart->currency, 1);
$cartLine->taxAmount = new Price(0, $cart->currency, 1);
$cartLine->total = new Price($subTotal, $cart->currency, 1);
$cartLine->subTotalDiscounted = new Price($subTotal, $cart->currency, 1);
$cartLine->discountTotal = new Price(0, $cart->currency, 1);
```

`CalculateTax`:

```php
if (prices_inc_tax()) {
    $cartLine->total = new Price($subTotal, $cart->currency, $unitQuantity);
} else {
    $cartLine->total = new Price($subTotal + $taxTotal, $cart->currency, $unitQuantity);
}
```

| Mode | `subTotal` | `taxAmount` | `total` |
|---|---|---|---|
| Exclusive | giá chưa thuế | tax cộng thêm | `subTotal + tax` |
| Inclusive | giá đã thuế | tax tách ra | `subTotal` (không đổi) |

### 14.3 Cart total

`Calculate`:

```php
$total = $cart->lines->sum('total.value') + $cart->shippingTotal?->value;
$subTotal = $cart->lines->sum('subTotal.value');
$subTotalDiscounted = $cart->lines->sum(fn ($line) => $line->subTotalDiscounted?->value ?? $line->subTotal->value);
$discountTotal = $cart->lines->sum('discountTotal.value');
```

- `cart.total` = sum(line.total) + shippingTotal.
- `cart.subTotal` = sum(line.subTotal) — **chưa discount, chưa tax** (theo mode).
- `cart.subTotalDiscounted` = sum(line.subTotalDiscounted ?? subTotal).
- `cart.discountTotal` = sum(line.discountTotal).

### 14.4 Shipping tax

```
shippingSubTotal = sum(shippingBreakdown.items.price)
shippingTax = driver.getBreakdown(shippingSubTotal)   // purchasable = shippingOption
shippingTaxTotal = sum(shippingTax.amounts.price.value)

if (prices_inc_tax()) shippingTotal = shippingSubTotal
else                   shippingTotal = shippingSubTotal + shippingTaxTotal

cart.shippingTaxTotal = shippingTaxTotal
cart.shippingTotal = shippingTotal
cart.taxTotal += shippingTaxTotal
```

- Shipping option phải cung cấp `getTaxClass()` (qua `Purchasable`).
- Nếu shipping option không có tax class → `getTaxClass()` lỗi hoặc null → `$taxClass->id` lỗi.

### 14.5 Ví dụ đầy đủ

**Exclusive, 1 line £10, qty 2, tax 20%, discount 10%:**

| Bước | Giá trị |
|---|---|
| unitPrice | 1000 |
| subTotal | 2000 |
| discount 10% | 200 |
| subTotalDiscounted | 1800 |
| tax 20% | `round(1800*0.2)=360` |
| line total | 2160 |
| cart total | 2160 |

**Inclusive, cùng dữ liệu:**

| Bước | Giá trị |
|---|---|
| unitPrice | 1000 (đã gồm thuế) |
| subTotal | 2000 |
| discount 10% | 200 |
| subTotalDiscounted | 1800 |
| priceExTax | `round(1800/1.2)=1500` |
| tax | `1800-1500=300` |
| line total | 1800 |
| cart total | 1800 |

### 14.6 Hiển thị

- `unitPriceInclTax` (`GetUnitPrice`) = `matched->priceIncTax($cart->taxZone)->value` — luôn là giá đã gồm thuế để hiển thị.
- `Price::priceExTax()` / `priceIncTax()` dùng tax rate của **default tax zone** nếu không truyền zone.
- `Cart::taxZone` (nếu set) được truyền vào `priceIncTax($cart->taxZone)`.

---

## 15. CouponValidator

`src/Base/Validation/CouponValidator.php`

### 15.1 Interface

```php
interface CouponValidatorInterface
{
    public function validate(string $coupon): bool;
}
```

### 15.2 Default implementation

```php
public function validate(string $coupon): bool
{
    $discount = Discount::query()
        ->active()
        ->where(function ($query) {
            $query->whereNull('max_uses')
                ->orWhereRaw('uses < max_uses');
        })
        ->where('coupon', '=', strtoupper($coupon))
        ->first();

    if (! $discount) {
        return false;
    }

    if ($discount->max_uses_per_user && $user = auth()->user()) {
        $uses = $discount->users()
            ->whereUserId($user->getKey())
            ->count();

        if ($uses >= $discount->max_uses_per_user) {
            return false;
        }
    }

    return true;
}
```

Điều kiện:

1. Discount `active()`: `starts_at NOT NULL AND starts_at <= now AND (ends_at NULL OR ends_at > now)`.
2. `max_uses IS NULL OR uses < max_uses`.
3. `coupon = strtoupper($coupon)` (DB coupon đã uppercase).
4. Nếu `max_uses_per_user` và có auth user:
   - Đếm rows `discount_user` của user.
   - `>= max` → false.
5. Guest: **không** enforce per-user (chỉ cần discount tồn tại + còn lượt).

**Không kiểm tra:**
- channel
- customer group
- customer restriction (`discount.customers`)
- product/collection/brand scoping
- min spend
- currency

→ `validateCoupon` chỉ trả lời "mã có tồn tại và còn hiệu lực dùng chung không". Việc áp dụng thực tế do `DiscountManager` + `checkDiscountConditions` quyết định.

### 15.3 Override

`config/discounts.php`:

```php
'coupon_validator' => CouponValidator::class,
```

Đổi sang class implement `CouponValidatorInterface`. `DiscountManager::validateCoupon()` resolve qua container mỗi lần gọi.

### 15.4 Khác biệt với `checkDiscountConditions`

| Điều kiện | `CouponValidator` | `checkDiscountConditions` |
|---|---|---|
| Date active | Có | Không (đã filter ở query) |
| `max_uses` | Có | Có |
| `max_uses_per_user` | Có (nếu auth) | Có (yêu cầu cart.user) |
| Coupon match | Có | Có |
| Customer restriction | Không | Có |
| Min spend | Không | Có |
| Channel/group | Không | Không (query) |
| Product scope | Không | Không (query) |

---

## 16. Price formatter

### 16.1 `DefaultPriceFormatter`

`src/Pricing/DefaultPriceFormatter.php`

```php
public function __construct(
    public int $value,
    public ?CurrencyContract $currency = null,
    public int $unitQty = 1
) {
    if ($this->unitQty < 1) $this->unitQty = 1;
    if (! $this->currency) $this->currency = Currency::getDefault();
}
```

| Method | Công thức |
|---|---|
| `decimal(bool $rounding = true): float` | `value / factor`; round `decimal_places` nếu `$rounding` |
| `unitDecimal(bool $rounding = true): float` | `value / factor / unitQty`; round |
| `formatted(?string $locale = null, int $formatterStyle = NumberFormatter::CURRENCY, ?int $decimalPlaces = null, bool $trimTrailingZeros = true)` | Format `decimal(false)` |
| `unitFormatted(...)` | Format `unitDecimal(false)` |

`formatValue`:

```php
if (! $locale) $locale = App::currentLocale();

$formatter = new NumberFormatter($locale, $formatterStyle);
$formatter->setTextAttribute(NumberFormatter::CURRENCY_CODE, $this->currency->code);
$formatter->setAttribute(NumberFormatter::FRACTION_DIGITS, $decimalPlaces ?? $this->currency->decimal_places);

$formattedPrice = $formatter->format($value);

if ($trimTrailingZeros) {
    $decimalSeparator = $formatter->getSymbol(NumberFormatter::DECIMAL_SEPARATOR_SYMBOL);
    $formattedPrice = preg_replace(
        '/(\\'.$decimalSeparator.'\d{'.$this->currency->decimal_places.'}\d*?)0+(\s*\D*)$/',
        '$1$2',
        $formattedPrice
    );
}

return $formattedPrice;
```

Đặc điểm:

- Dùng PHP `NumberFormatter` (intl extension) — **bắt buộc ext-intl**.
- Locale mặc định `App::currentLocale()`.
- `CURRENCY_CODE` lấy từ `currency.code`.
- `FRACTION_DIGITS` mặc định `currency.decimal_places`; có thể override.
- Trim trailing zeros: regex `/(\<sep>\d{decimal_places}\d*?)0+(\s*\D*)$/`.
  - Regex yêu cầu **ít nhất `decimal_places` chữ số**, rồi `\d*?` (lazy), rồi `0+` (ít nhất một số 0).
  - Với output mặc định đúng `decimal_places` chữ số (ví dụ GBP `£10.00`), `\d{2}` ăn hết `00`, `0+` không còn gì để ăn → **regex không match** → **không trim**.
  - Regex chỉ trim khi output có **nhiều hơn** `decimal_places` chữ số và có 0 thừa phía sau (ví dụ `£10.000` → `£10.00`).
  - **Kết luận:** `trimTrailingZeros = true` (mặc định) gần như **không có tác dụng** với output chuẩn; `formatted()` trả đúng `decimal_places` chữ số. Đây là quirk cần biết khi rebuild (muốn trim thật phải viết regex khác, ví dụ `/(\.\d*?)0+$/`).
- `decimal()` mặc định round; `formatted()` dùng `decimal(false)` để không mất precision trước khi format.
- `unitQty < 1` → ép 1.

### 16.2 `DataTypes\Price` proxies

```php
private function formatter()
{
    return app(config('lunar.pricing.formatter', DefaultPriceFormatter::class), [
        'value' => $this->value,
        'currency' => $this->currency,
        'unitQty' => $this->unitQty,
    ]);
}

public function decimal(...$arguments): float { return $this->formatter()->decimal(...$arguments); }
public function unitDecimal(...$arguments): float { return $this->formatter()->unitDecimal(...$arguments); }
public function formatted(...$arguments): mixed { return $this->formatter()->formatted(...$arguments); }
public function unitFormatted(...$arguments): mixed { return $this->formatter()->unitFormatted(...$arguments); }
```

- Mỗi lần gọi tạo formatter mới qua container.
- `__get($name)` cho phép `$price->decimal` (property-style).
- Override formatter → đổi toàn bộ output toàn hệ thống.

### 16.3 Ví dụ output

| Currency | value | decimal_places | `decimal()` | `formatted()` (en_GB, mặc định) |
|---|---:|---:|---:|---|
| GBP | 1050 | 2 | 10.5 | `£10.50` (không trim) |
| GBP | 1000 | 2 | 10.0 | `£10.00` (không trim) |
| USD | 999 | 2 | 9.99 | `$9.99` |
| JPY | 1000 | 0 | 1000.0 | `¥1,000` |
| KWD | 1234 | 3 | 1.234 | `KWD 1.234` |

(Output chính xác phụ thuộc ICU version + locale. `trimTrailingZeros` mặc định `true` nhưng regex hiện tại không trim output chuẩn — xem §16.1.)

---

## 17. Validation rules & exception messages

### 17.1 Exceptions trong domain

| Exception | Nơi ném | Điều kiện | Message |
|---|---|---|---|
| `Lunar\Exceptions\MissingCurrencyPriceException` | `PricingManager::get()` | Không có price row cho currency | (rỗng) |
| `\ErrorException` | `PricingManager::get()` | Chưa set purchasable | `No purchasable set.` |
| `\ErrorException` | `PricingManager::get()` | Không match price | `No price set.` |
| `Lunar\Exceptions\InvalidDataTypeValueException` | `DataTypes\Price::__construct` | Value không phải int | `Value was "{type}" expected "int"` |
| `\InvalidArgumentException` | `DiscountManager::channel()` | Phần tử không phải `ChannelContract` | `Collection must only contain "{expected}", found "{actual}"` |
| `\InvalidArgumentException` | `DiscountManager::customerGroup()` | Phần tử không phải `CustomerGroupContract` | `Collection must only contain "{expected}", found "{actual}"` |
| `Illuminate\Validation\ValidationException` | `Base\Casts\Price::get()` | Giá trị sau strip không numeric | Laravel default (`The {key} must be a number.`) |
| `\Exception` | `Base\Casts\TaxBreakdown::set()` | Value không phải `TaxBreakdown` | `Tax breakdown must be instance of Lunar\Base\ValueObjects\Cart\TaxBreakdown` |
| `Lunar\Exceptions\NonPurchasableItemException` | `CartLineObserver` | Purchasable không implement `Purchasable` | (xem class) |
| `Lunar\Exceptions\DisallowMultipleCartOrdersException` | `CreateOrder` | Cart đã có completed order | `Carts can only have one order associated to them.` |
| `\Error` (PHP) | `SystemTaxDriver::getBreakdown` | `$taxZone` null (không có default zone) | `Attempt to read property "id" on null` |
| `\Error` (PHP) | `AmountOff::getEligibleLines` | `$line->purchasable->product` null | `Attempt to read property ... on null` |
| `\TypeError` | `SystemTaxDriver::setShippingAddress` | Truyền string | PHP type error |

### 17.2 Translation key

`resources/lang/{locale}/exceptions.php`:

```php
'discounts.invalid_type' => 'Collection must only contain ":expected", found ":actual"',
```

Các locale có sẵn: en, fr, es, ar, de, pt_BR, vi, bg, hr, pl, nl, hu, ro, mn, tr, fa, ...

### 17.3 Validation rules trong DB / model

| Rule | Nơi | Chi tiết |
|---|---|---|
| `currencies.code` unique | migration | |
| `currencies.decimal_places` default 2 | migration | |
| `discounts.handle` unique | migration | |
| `discounts.coupon` unique nullable | migration | |
| `discounts.starts_at` not null | migration | |
| `prices.price` unsigned | migration | |
| `prices.compare_price` unsigned nullable | migration | |
| `prices.currency_id` not null | migration 2024_01_29 | |
| `prices.min_quantity` default 1 | migration | |
| `tax_rate_amounts.percentage` decimal(7,3) | migration | 0..9999.999 |
| `tax_zones.active` bool | migration | |
| `tax_zones.default` bool | migration | |
| `customer_groups.handle` unique | migration | |
| `customer_groups.default` bool | migration | |

### 17.4 Admin validation (Filament)

`packages/admin/src/Filament/Resources/DiscountResource.php`:

| Field | Rule |
|---|---|
| `name` | required, max 255 |
| `handle` | required, unique (ignore record), max 255 |
| `starts_at` | required, before `ends_at` |
| `ends_at` | nullable |
| `priority` | numeric, min 1, max 100, default 1 |
| `coupon` | unique (ignore record) |
| `max_uses` | nullable |
| `max_uses_per_user` | nullable |
| `type` | required, options từ `Discounts::getTypes()` |
| `data.percentage` | min 1, max 100 |
| `data.min_prices.{code}` | numeric |

`CurrencyResource`: `code` required + unique, `name` required, `exchange_rate` required, `decimal_places` required.

`TaxZoneResource`: `name`, `zone_type`, `price_display`, `active`, `default` required; postcode unique trong zone.

### 17.5 Business validation (không ném exception)

Các trường hợp **không** ném exception mà silently bỏ qua:

| Case | Hành vi |
|---|---|
| Discount fixed value > cart subtotal | Không giảm gì |
| Discount fixed value = 0 / currency không có trong `fixed_values` | Không giảm gì |
| Percentage = 0 | Không giảm gì, không push discount |
| Line đã có discount lớn hơn | Skip line |
| Coupon không khớp | Discount bị filter khỏi query |
| Customer không khớp | `checkDiscountConditions` false |
| Min spend không đạt | `checkDiscountConditions` false |
| `max_uses` hết | `scopeUsable` loại |
| `max_uses_per_user` hết | `checkDiscountConditions` false |
| Reward không fulfillable | Skip reward |
| Tax zone không tìm thấy | Fallback default zone |
| Không có tax amounts | Breakdown rỗng |

---

## 17bis. Data model — bảng & cột

> Nguồn chính xác: `database/migrations/*`. `.ba/db_schema.json` bị stale (thiếu `enabled`, `starts_at`, `ends_at`, `max_uses_per_user`, `sync_prices`, rename `discountables`).

### 17bis.1 `prices`

| Cột | Kiểu | Null | Default | Index/FK |
|---|---|---|---|---|
| `id` | bigint unsigned | no | AI | PK |
| `customer_group_id` | bigint unsigned | yes | | FK `customer_groups` |
| `currency_id` | bigint unsigned | no | | FK `currencies` |
| `priceable_type` | string | no | | morph |
| `priceable_id` | bigint unsigned | no | | morph |
| `price` | bigint unsigned | no | | index |
| `compare_price` | bigint unsigned | yes | | |
| `min_quantity` | int | no | 1 | index |
| `created_at` | timestamp | yes | | |
| `updated_at` | timestamp | yes | | |

### 17bis.2 `currencies`

| Cột | Kiểu | Null | Default | Index |
|---|---|---|---|---|
| `id` | bigint | no | AI | PK |
| `code` | string | no | | unique |
| `name` | string | no | | |
| `exchange_rate` | decimal(10,4) | no | | |
| `decimal_places` | int | no | 2 | index |
| `enabled` | bool | no | false | index |
| `default` | bool | no | false | index |
| `sync_prices` | bool | no | false | |
| `created_at`, `updated_at` | timestamp | yes | | |

### 17bis.3 `discounts`

| Cột | Kiểu | Null | Default | Index |
|---|---|---|---|---|
| `id` | bigint | no | AI | PK |
| `name` | string | no | | |
| `handle` | string | no | | unique |
| `coupon` | string | yes | | unique |
| `type` | string | no | | index |
| `starts_at` | datetime | no | | index |
| `ends_at` | datetime | yes | | index |
| `uses` | int unsigned | no | 0 | index |
| `max_uses` | mediumint unsigned | yes | | |
| `max_uses_per_user` | mediumint unsigned | yes | | |
| `priority` | mediumint unsigned | no | 1 | index |
| `stop` | bool | no | false | index |
| `restriction` | string | yes | | index |
| `data` | json | yes | | |
| `created_at`, `updated_at` | timestamp | yes | | |

### 17bis.4 `discountables`

| Cột | Kiểu | Null | Default | Index/FK |
|---|---|---|---|---|
| `id` | bigint | no | AI | PK |
| `discount_id` | bigint | no | | FK `discounts` cascade |
| `discountable_type` | string | no | | morph (`purchasable_idx`) |
| `discountable_id` | bigint | no | | morph |
| `type` | string | no | `condition` | index |
| `created_at`, `updated_at` | timestamp | yes | | |

### 17bis.5 Pivot tables

| Bảng | Cột chính | Pivot data |
|---|---|---|
| `discount_user` | `discount_id`, `user_id` | timestamps |
| `customer_discount` | `discount_id`, `customer_id` | timestamps |
| `customer_group_discount` | `discount_id`, `customer_group_id` | `enabled` bool default false, `starts_at`, `ends_at`, `visible` bool default true, timestamps |
| `collection_discount` | `discount_id`, `collection_id` | `type` string(20) default `limitation`, timestamps |
| `brand_discount` | `brand_id`, `discount_id` | `type` string(20) default `limitation`, timestamps |
| `cart_line_discount` | `cart_line_id`, `discount_id` | timestamps; cả 2 FK cascadeOnDelete |
| `customer_group_product` | `customer_group_id`, `product_id` | `enabled` bool default false, `starts_at`, `ends_at`, `visible` bool default true, `purchasable` bool default true, timestamps |
| `channelables` | `channel_id`, `channelable_type/id` | `enabled` bool default false, `starts_at`, `ends_at`, timestamps |

### 17bis.6 `customer_groups`

| Cột | Kiểu | Null | Default | Index |
|---|---|---|---|---|
| `id` | bigint | no | AI | PK |
| `name` | string | no | | |
| `handle` | string | no | | unique |
| `default` | bool | no | false | index |
| `attribute_data` | json | yes | | |
| timestamps | | | | |

### 17bis.7 `tax_classes`

| Cột | Kiểu | Null | Default | Index |
|---|---|---|---|---|
| `id` | bigint | no | AI | PK |
| `name` | string | no | | |
| `default` | bool | no | false | index |
| timestamps | | | | |

### 17bis.8 `tax_zones`

| Cột | Kiểu | Null | Default | Index |
|---|---|---|---|---|
| `id` | bigint | no | AI | PK |
| `name` | string | no | | |
| `zone_type` | string | no | | index |
| `price_display` | string | no | | |
| `active` | bool | no | | index |
| `default` | bool | no | | index |
| timestamps | | | | |

### 17bis.9 `tax_zone_countries` / `tax_zone_states` / `tax_zone_postcodes` / `tax_zone_customer_groups`

| Bảng | Cột | Ghi chú |
|---|---|---|
| `tax_zone_countries` | `id`, `tax_zone_id` FK nullable, `country_id` FK nullable, timestamps | |
| `tax_zone_states` | `id`, `tax_zone_id` FK nullable, `state_id` FK nullable, timestamps | |
| `tax_zone_postcodes` | `id`, `tax_zone_id` FK nullable, `country_id` FK nullable, `postcode` string(20) index, timestamps | |
| `tax_zone_customer_groups` | `id`, `tax_zone_id` FK nullable, `customer_group_id` FK nullable, timestamps | Không dùng trong engine |

### 17bis.10 `tax_rates` / `tax_rate_amounts`

| Bảng | Cột | Ghi chú |
|---|---|---|
| `tax_rates` | `id`, `tax_zone_id` FK nullable, `priority` tinyint unsigned default 1 index, `name`, timestamps | |
| `tax_rate_amounts` | `id`, `tax_class_id` FK nullable, `tax_rate_id` FK nullable, `percentage` decimal(7,3) index, timestamps | |

### 17bis.11 `carts` (phần liên quan)

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `currency_id` | FK | |
| `channel_id` | FK | |
| `customer_id` | FK nullable | |
| `user_id` | FK nullable | |
| `coupon_code` | string nullable | cast uppercase |
| `tax_zone_id` | FK nullable | thêm 2026_04_25, `nullOnDelete` |
| `shipping_option` | string nullable | |
| `meta` | json | |

### 17bis.12 `orders` (phần liên quan)

| Cột | Kiểu | Cast |
|---|---|---|
| `sub_total` | int | `Price` |
| `discount_total` | int | `Price` |
| `discount_breakdown` | json | `DiscountBreakdown` |
| `tax_total` | int | `Price` |
| `tax_breakdown` | json | `TaxBreakdown` |
| `shipping_total` | int | `Price` |
| `total` | int | `Price` |
| `currency_code` | string | |
| `exchange_rate` | decimal | |
| `placed_at` | datetime nullable | |

---

## 18. Sequence diagrams

### 18.1 Price resolution

```mermaid
sequenceDiagram
    autonumber
    participant SF as Storefront / Cart
    participant GUP as GetUnitPrice (CartLine pipeline)
    participant PM as PricingManager
    participant DB as DB (prices, currencies, customer_groups)
    participant PL as Pricing Pipeline

    SF->>GUP: calculate() cho từng cart line
    GUP->>GUP: customerGroups = cart.customer.customerGroups<br/>?? cart.user.customers.customerGroups
    GUP->>PM: currency(currency)->qty(qty)->customerGroups(groups)->for(purchasable)
    PM->>PM: nếu currency null -> Currency::getDefault()
    PM->>PM: nếu groups rỗng -> [CustomerGroup::getDefault()]
    PM->>PM: nếu user có customers -> groups = flatten(customers.customerGroups)
    PM->>DB: purchasable.getPrices() filter currency_id
    alt không có price cho currency
        PM-->>GUP: throw MissingCurrencyPriceException
    end
    PM->>PM: filter customer_group_id null OR thuộc groups
    PM->>PM: sortBy(price)
    PM->>PM: basePrice = first(min_quantity=1 AND group null)
    PM->>PM: groupPrice = cheapest(min_quantity=1 AND group != null)
    PM->>PM: priceBreak = cheapest(min_quantity>1 AND qty >= min_quantity)
    PM->>PM: matched = priceBreak ?? groupPrice ?? base
    alt matched null
        PM-->>GUP: throw ErrorException("No price set.")
    end
    PM->>PM: PricingResponse(matched, base, priceBreaks, customerGroupPrices)
    PM->>PL: Pipeline::send(manager)->through(config)
    PL-->>PM: PricingResponse (có thể bị sửa)
    PM->>PM: reset() qty=1, customerGroups=null
    PM-->>GUP: PricingResponse
    GUP->>GUP: unitPrice = Price(matched.price.value, currency, unitQty)
    GUP->>GUP: unitPriceInclTax = Price(matched.priceIncTax(cart.taxZone).value, ...)
```

### 18.2 Discount apply — AmountOff percentage

```mermaid
sequenceDiagram
    autonumber
    participant C as Cart::calculate()
    participant AD as ApplyDiscounts pipeline
    participant DM as DiscountManager
    participant D as Discount model
    participant T as AmountOff
    participant L as CartLine

    C->>AD: cart pipeline
    AD->>AD: cart.discounts = collect([])<br/>cart.discountBreakdown = collect([])
    AD->>DM: apply(cart)
    DM->>DM: key = getDiscountsCacheKey(cart)
    alt memo null hoặc key đổi
        DM->>D: Discount::active()->usable()->channel()->customerGroup()<br/>->products/productVariants/collections/brands->coupon->orderBy(priority desc, id)
        D-->>DM: Collection<Discount>
    end
    loop mỗi discount theo priority
        DM->>D: getType()
        D-->>DM: AmountOff->with(discount)
        DM->>T: apply(cart)
        T->>T: checkDiscountConditions(cart)
        alt conditions fail
            T-->>DM: cart (không đổi)
        else conditions pass
            T->>T: getEligibleLines(cart) (limitation/exclusion)
            loop mỗi eligible line
                T->>L: subTotal = line.subTotalDiscounted ?? line.subTotal
                T->>L: amount = round(subTotal * pct/100)
                alt line.discountTotal > amount
                    T->>T: skip line
                else
                    T->>L: discountTotal = lineDiscount + amount
                    T->>L: subTotalDiscounted = subTotal - amount
                end
            end
            alt totalDiscount <= 0
                T-->>DM: cart
            else
                T->>C: cart.discounts.push(this)
                T->>C: addDiscountBreakdown(price=totalDiscount, lines, discount)
                T-->>DM: cart
            end
        end
        DM->>DM: wasApplied = cart.discounts chứa discount
        alt wasApplied && discount.stop
            DM->>DM: break
        end
    end
    DM-->>AD: cart
    AD-->>C: next pipeline (CalculateTax)
```

### 18.3 Discount apply — BuyXGetY

```mermaid
sequenceDiagram
    autonumber
    participant DM as DiscountManager
    participant B as BuyXGetY
    participant C as Cart
    participant L as CartLine
    participant P as Purchasable

    DM->>B: apply(cart)
    B->>B: checkDiscountConditions(cart)
    alt fail
        B-->>DM: cart
    end
    B->>B: data = {min_qty, reward_qty, max_reward_qty, automatically_add_rewards}
    B->>C: load product collections nếu có collection discountable
    B->>C: conditions = lines khớp discountableConditions
    B->>B: totalQuantity = sum(conditions.quantity)
    alt conditions rỗng hoặc totalQuantity < min_qty
        B-->>DM: cart
    end
    B->>B: totalRewardQty = getRewardQuantity(totalQuantity, minQty, rewardQty, maxRewardQty)
    alt totalRewardQty = 0
        B-->>DM: cart
    end
    B->>C: rewardLines = lines khớp discountableRewards sortBy(unitPrice)
    loop mỗi rewardLine đến khi hết remainingRewardQty
        B->>B: tính qtyToAllocate (floor/modulo)
        B->>B: conditionQtyToAllocate = qtyToAllocate * (minQty - rewardQty)
        B->>C: ghi breakdown condition lines
        B->>L: discountTotal = unitPrice * qtyToAllocate
        B->>L: subTotalDiscounted = subTotal - discountTotal
        B->>C: freeItems.push(rewardLine.purchasable)
        B->>B: remainingRewardQty -= qtyToAllocate
    end
    opt automatically_add_rewards && remainingRewardQty > 0
        loop while remainingRewardQty > 0
            B->>B: chọn reward random trong fulfillable
            B->>P: canBeFulfilledAtQuantity(allocated + 1)
            alt không fulfillable
                B->>B: remainingRewardQty--, continue
            end
            alt reward đã có line
                B->>L: tăng quantity (nếu do lượt này thêm) / discount line
            else
                B->>C: lines()->make(purchasable, qty 1)
                B->>L: chạy cart_lines pipeline, set subTotal/taxAmount/total
                B->>L: save()
            end
            B->>L: meta.added_by_discount[discountId]++
            B->>B: discountTotal += unitPrice, clamp theo line subTotal
            B->>L: discountTotal, subTotalDiscounted
            B->>B: remainingRewardQty--
        end
    end
    B->>C: addDiscountBreakdown(price=discountTotal, lines, discount)
    B->>C: cart.discounts.push(this)
    B-->>DM: cart
```

### 18.4 Tax breakdown — inclusive

```mermaid
sequenceDiagram
    autonumber
    participant CT as CalculateTax pipeline
    participant TX as TaxManager / SystemTaxDriver
    participant GZ as GetTaxZone
    participant DB as DB (tax_zones, tax_rates, tax_rate_amounts)
    participant P as Purchasable

    CT->>CT: subTotal = line.subTotalDiscounted ?? line.subTotal
    CT->>TX: setShippingAddress/setCurrency/setPurchasable/setCartLine/setTaxZone
    CT->>TX: getBreakdown(subTotal)
    alt cart.taxZone override
        TX->>TX: taxZone = override
    else
        TX->>GZ: execute(shippingAddress)
        GZ->>DB: postcode -> state -> country -> default
        DB-->>GZ: TaxZone
        GZ-->>TX: TaxZone
    end
    TX->>P: getTaxClass()
    P-->>TX: TaxClass
    TX->>DB: Blink::once(tax_zone_rates_zone_class)<br/>taxZone.taxAmounts.whereTaxClassId
    DB-->>TX: Collection<TaxRateAmount>
    TX->>TX: totalPct = sum(percentage)/100
    TX->>TX: priceExTax = round(subTotal / (1 + totalPct))
    alt taxZone == default zone
        loop mỗi amount
            alt amount cuối
                TX->>TX: result = subTotal - priceExTax - taxTally
            else
                TX->>TX: result = round(priceExTax * pct/100)
            end
            TX->>TX: taxTally += result
            TX->>TX: breakdown.add(TaxBreakdownAmount)
        end
        TX-->>CT: TaxBreakdown (tổng = subTotal - priceExTax)
    else zone khác default
        TX->>TX: subTotal = priceExTax
        loop mỗi amount
            TX->>TX: result = round(subTotal * pct/100)
            TX->>TX: breakdown.add(...)
        end
        TX-->>CT: TaxBreakdown (có thể lệch 1)
    end
    CT->>CT: line.taxAmount = sum(amounts)<br/>line.total = subTotal (inclusive)
    CT->>CT: cart.taxTotal = sum(line.taxAmount) + shippingTax
```

### 18.5 Tax breakdown — exclusive

```mermaid
sequenceDiagram
    autonumber
    participant CT as CalculateTax pipeline
    participant TX as SystemTaxDriver
    participant GZ as GetTaxZone
    participant DB as DB

    CT->>TX: getBreakdown(subTotal)
    alt không override
        TX->>GZ: execute(shippingAddress)
        GZ->>DB: postcode -> state -> country -> default
        GZ-->>TX: TaxZone
    end
    TX->>DB: taxAmounts cho tax class
    DB-->>TX: Collection<TaxRateAmount>
    loop mỗi amount
        TX->>TX: result = round(subTotal * pct/100)
        TX->>TX: breakdown.add(TaxBreakdownAmount)
    end
    TX-->>CT: TaxBreakdown
    CT->>CT: line.taxAmount = sum(amounts)
    CT->>CT: line.total = subTotal + taxAmount
    CT->>CT: cart.taxTotal = sum(line.taxAmount) + shippingTax
```

### 18.6 Coupon validation

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant API as Storefront API
    participant DM as DiscountManager
    participant V as CouponValidator
    participant DB as DB (discounts, discount_user)

    U->>API: POST coupon_code
    API->>DM: validateCoupon(code)
    DM->>DM: app(config('lunar.discounts.coupon_validator'))
    DM->>V: validate(code)
    V->>DB: Discount::active()<br/>->where(max_uses null OR uses < max_uses)<br/>->where(coupon = UPPER(code))->first()
    alt không tìm thấy
        V-->>DM: false
    else tìm thấy
        alt max_uses_per_user && auth user
            V->>DB: count(discount_user where user_id)
            alt uses >= max_uses_per_user
                V-->>DM: false
            else
                V-->>DM: true
            end
        else
            V-->>DM: true
        end
    end
    DM-->>API: bool
    alt true
        API->>API: cart.coupon_code = code; cart.save(); cart.recalculate()
    else false
        API-->>U: lỗi coupon
    end
```

---

## 19. Flowcharts

### 19.1 Pricing resolution decision tree

```mermaid
flowchart TD
    A["PricingManager::get()"] --> B{"purchasable set?"}
    B -- "không" --> B1["throw ErrorException<br/>No purchasable set."]
    B -- "có" --> C{"currency set?"}
    C -- "không" --> C1["currency = Currency::getDefault()"]
    C -- "có" --> D
    C1 --> D{"customerGroups rỗng?"}
    D -- "có" --> D1["groups = [CustomerGroup::getDefault()]"]
    D -- "không" --> E
    D1 --> E{"user có customers?"}
    E -- "có" --> E1["groups = flatten(customers.customerGroups)<br/>(nếu không rỗng)"]
    E -- "không" --> F
    E1 --> F["currencyPrices = prices.filter(currency_id)"]
    F --> G{"currencyPrices rỗng?"}
    G -- "có" --> G1["throw MissingCurrencyPriceException"]
    G -- "không" --> H["prices = filter(group null OR group in groups)<br/>sortBy(price)"]
    H --> I["basePrice = first(min_quantity=1 AND group null)"]
    I --> J["matched = basePrice"]
    J --> K["groupPrice = cheapest(min_quantity=1 AND group != null)"]
    K --> L{"groupPrice tồn tại?"}
    L -- "có" --> L1["matched = groupPrice"]
    L -- "không" --> M
    L1 --> M["break = cheapest(min_quantity>1 AND qty >= min_quantity)"]
    M --> N{"break tồn tại?"}
    N -- "có" --> N1["matched = break"]
    N -- "không" --> O
    N1 --> O{"matched null?"}
    O -- "có" --> O1["throw ErrorException<br/>No price set."]
    O -- "không" --> P["build PricingResponse"]
    P --> Q["chạy pricing pipeline"]
    Q --> R["reset() qty=1, groups=null"]
    R --> S["return PricingResponse"]
```

### 19.2 Tax zone resolution

```mermaid
flowchart TD
    A["GetTaxZone::execute(address)"] --> B{"address != null?"}
    B -- "không" --> Z["return TaxZone::getDefault()"]
    B -- "có" --> C{"address.postcode truthy?"}
    C -- "có" --> C1["GetTaxZonePostcode(postcode)"]
    C1 --> C2{"tìm thấy?"}
    C2 -- "có" --> C3["return postcodeZone.taxZone"]
    C2 -- "không" --> D
    C -- "không" --> D{"address.state truthy?"}
    D -- "có" --> D1["GetTaxZoneState(state, country_id)"]
    D1 --> D2{"tìm thấy?"}
    D2 -- "có" --> D3["return stateZone.taxZone"]
    D2 -- "không" --> E
    D -- "không" --> E{"address.country_id truthy?"}
    E -- "có" --> E1["GetTaxZoneCountry(country_id)"]
    E1 --> E2{"tìm thấy?"}
    E2 -- "có" --> E3["return countryZone.taxZone"]
    E2 -- "không" --> Z
    E -- "không" --> Z
```

Chi tiết `GetTaxZonePostcode`:

```mermaid
flowchart TD
    A["execute(postcode)"] --> B["query = TaxZonePostcode<br/>whereHas(taxZone.active=true)"]
    B --> C{"exact match postcode?"}
    C -- "có" --> C1["return TaxZonePostcode"]
    C -- "không" --> D["candidates = query.where(postcode LIKE firstChar%)"]
    D --> E{"candidates rỗng?"}
    E -- "có" --> E1["return null"]
    E -- "không" --> F["map candidates -> matchWildcard(postcode, input)"]
    F --> G["sort ascending theo số match"]
    G --> H["return first"]
```

### 19.3 Discount eligibility

**Phần A — query pre-filter (`DiscountManager::getDiscounts`):**

```mermaid
flowchart TD
    A["Discount::query()"] --> B["active()<br/>starts_at not null, <= now,<br/>ends_at null or > now"]
    B --> C["usable(consumedIds)<br/>uses < max_uses OR max_uses null OR id in exempt"]
    C --> D["channel(channels)<br/>pivot enabled + scheduling"]
    D --> E["customerGroup(groups)<br/>pivot enabled/visible + scheduling"]
    E --> F{"cart != null?"}
    F -- "không" --> J
    F -- "có" --> G["OR nhóm:<br/>products(ids, condition+limitation)<br/>productVariants(ids, condition+limitation)<br/>collections(ids, condition)<br/>brands(ids, condition)"]
    G --> H{"cart.coupon_code?"}
    H -- "có" --> H1["coupon = code OR coupon null OR coupon = ''"]
    H -- "không" --> H2["coupon null OR coupon = ''"]
    H1 --> I["orderBy priority desc, id asc"]
    H2 --> I
    I --> J["get()"]
```

**Phần B — type-level apply:**

```mermaid
flowchart TD
    A["discount.getType().apply(cart)"] --> B{"AmountOff?"}
    B -- "có" --> C["checkDiscountConditions"]
    C --> C1{"pass?"}
    C1 -- "không" --> C2["return cart"]
    C1 -- "có" --> C3{"data.fixed_value?"}
    C3 -- "có" --> C4["applyFixedValue"]
    C3 -- "không" --> C5["applyPercentage"]
    C4 --> C6["getEligibleLines:<br/>collection limitation/exclusion<br/>brand limitation/exclusion<br/>product/variant limitation/exclusion"]
    C5 --> C6
    C6 --> C7["loop lines:<br/>skip nếu discountTotal > amount<br/>fixed: overwrite + spill<br/>percentage: additive"]
    C7 --> C8["push cart.discounts + breakdown"]
    B -- "không" --> D{"BuyXGetY?"}
    D -- "có" --> E["checkDiscountConditions"]
    E --> E1{"pass?"}
    E1 -- "không" --> E2["return cart"]
    E1 -- "có" --> E3["conditions = lines khớp discountableConditions"]
    E3 --> E4{"conditions rỗng hoặc qty < min_qty?"}
    E4 -- "có" --> E2
    E4 -- "không" --> E5["totalRewardQty = getRewardQuantity"]
    E5 --> E6{"= 0?"}
    E6 -- "có" --> E2
    E6 -- "không" --> E7["rewardLines = lines khớp discountableRewards<br/>sortBy unitPrice"]
    E7 --> E8["phân bổ qty, discount reward lines"]
    E8 --> E9{"automatically_add_rewards?"}
    E9 -- "có" --> E10["processAutomaticRewards"]
    E9 -- "không" --> E11["push cart.discounts + breakdown"]
    E10 --> E11
```

---

## 20. State diagram — Discount status

```mermaid
stateDiagram-v2
    [*] --> Pending: tạo discount<br/>starts_at = null
    [*] --> Scheduled: tạo discount<br/>starts_at > now
    [*] --> Active: tạo discount<br/>starts_at <= now<br/>và ends_at null/> now

    Pending --> Active: set starts_at <= now
    Pending --> Scheduled: set starts_at > now
    Pending --> Expired: set ends_at <= now

    Scheduled --> Active: now >= starts_at
    Scheduled --> Expired: set ends_at <= now
    Scheduled --> Scheduled: đổi starts_at tương lai

    Active --> Expired: now >= ends_at
    Active --> Active: gia hạn ends_at
    Active --> Scheduled: đổi starts_at tương lai

    Expired --> Active: đổi ends_at tương lai<br/>(hoặc xóa ends_at)
    Expired --> Scheduled: đổi starts_at tương lai

    note right of Pending
        status computed, không lưu DB.
        starts_at null -> không active.
        scopeActive yêu cầu starts_at not null.
    end note

    note right of Expired
        ends_at <= now.
        Ưu tiên cao nhất khi tính status.
    end note
```

Bảng chuyển trạng thái:

| Từ | Điều kiện | Đến |
|---|---|---|
| Pending | set `starts_at <= now` | Active |
| Pending | set `starts_at > now` | Scheduled |
| Pending | set `ends_at <= now` | Expired |
| Scheduled | `now >= starts_at` | Active |
| Scheduled | set `ends_at <= now` | Expired |
| Active | `now >= ends_at` | Expired |
| Active | set `ends_at` tương lai | Active |
| Active | set `starts_at > now` | Scheduled |
| Expired | set `ends_at` null/tương lai | Active (nếu starts_at past) |
| Expired | set `starts_at > now` | Scheduled |

**Lưu ý:** status chỉ là computed attribute. `scopeActive` (dùng để query) **khác** status:
- `scopeActive` yêu cầu `starts_at NOT NULL`.
- Status `active` có thể đạt với `starts_at` null? Không — `$this->starts_at?->isPast()` = null → `$active` false → status `pending`. Vậy nhất quán.

---

## 21. Edge cases

### 21.1 Pricing

| Case | Hành vi | Khuyến nghị rebuild |
|---|---|---|
| Không có price cho currency | `MissingCurrencyPriceException` | Giữ exception; UI bắt và hiển thị "chưa có giá" |
| Không có price nào match | `ErrorException('No price set.')` | Nên đổi thành exception domain |
| `currency` null + không có default | Filter `currency_id == null` → không match → MissingCurrencyPrice | Validate currency trước |
| Group price đắt hơn base | Group price vẫn thắng | Cân nhắc chỉ áp group price nếu rẻ hơn |
| Break rẻ nhất đắt hơn base | Break vẫn thắng | Cân nhắc fallback base |
| Nhiều break cùng thoả | Rẻ nhất thắng | Giữ |
| `qty = 0` | Không break nào thoả (`0 >= min_quantity` false) → base | Validate qty > 0 |
| `qty` âm | Như qty 0 | Validate |
| Price row mồ côi (`priceable` null) | Cast `Price` lỗi khi đọc `unit_quantity` | Thêm guard |
| `compare_price` null | Đọc ra `Price(0)` | UI check `> 0` |
| Giá âm trong DB | Cast bỏ dấu → đọc thành dương | Không cho lưu âm |
| Currency switch mid-cart | `cart.currency_id` đổi → `GetUnitPrice` resolve lại theo currency mới; nếu không có price → exception | Bắt exception, thông báo |
| Currency switch sau khi line đã có unitPrice | `CalculateLines` reset subTotal/tax/discount từ unitPrice mới | Đúng |
| Currency switch sau khi có discount fixed | `fixed_values[newCode]` có thể thiếu → 0 → không giảm | Validate currency support |
| `unit_quantity = 0` | `unitDecimal` chia 0 → DivisionByZeroError | Validate `unit_quantity >= 1` |
| `unit_quantity` âm | subTotal âm | Validate |

### 21.2 Discount

| Case | Hành vi | Khuyến nghị |
|---|---|---|
| Discount > subtotal (fixed) | Bỏ qua toàn bộ | Cân nhắc clamp xuống subtotal |
| Discount = subtotal (fixed) | Áp, giảm hết | Giữ |
| Negative discount (`fixed_values` âm) | `$value` âm → `!$value` false (âm truthy) → `linesSubtotal < value` false → proceeds với `divisionalAmount` âm → `floor(negative)` → amount âm → `discountTotal` âm → `subTotalDiscounted` tăng | Validate `>= 0` |
| Percentage > 100 | `amount > subTotal` → `subTotalDiscounted` âm | Validate 0-100 |
| Percentage âm | `amount` âm → discountTotal giảm | Validate |
| Multiple discounts stacking | Percentage cộng dồn; fixed ghi đè | Document rõ cho rebuild |
| `stop = true` + applied | Dừng loop | Giữ |
| `stop = true` + conditions fail | Không dừng | Giữ |
| `stop = true` + discount applied nhưng 0đ | Vẫn dừng (vì push vào `cart.discounts`) | Cân nhắc chỉ stop khi > 0 |
| Discount hết `max_uses` | `scopeUsable` loại | Giữ |
| Discount hết `max_uses_per_user` | `checkDiscountConditions` false | Giữ |
| Guest + `max_uses_per_user` | false (yêu cầu cart.user) | Cân nhắc cho guest dùng |
| `max_uses` = 0 | `uses < 0` false → loại | Validate `> 0` |
| Coupon rỗng `''` | Coi như không coupon | Giữ |
| Discount có `coupon = ''` trong DB | Nhánh else của `getDiscounts` không nhóm ngoặc → discount lọt qua mọi filter (`... AND coupon IS NULL OR coupon = ''`) | Luôn nhóm ngoặc; cast `''` → null |
| Coupon lowercase | Cast uppercase → match | Giữ |
| Discount `data` null | AmountOff → percentage 0 → không giảm; BuyXGetY → reward_qty 1, min_qty null | Validate data theo type |
| Discount type class không tồn tại | Container exception | Validate type khi lưu |
| `discountable` target bị xóa | `AmountOff::getEligibleLines` reject null; `BuyXGetY` match false | Giữ |
| Collection bị xóa | Pivot cascade | Giữ |
| Brand bị xóa | Pivot cascade | Giữ |
| Cart line product null | `getEligibleLines` lỗi property | Guard |
| Reward line không fulfillable | Skip reward | Giữ |
| Reward random | Không deterministic | Cân nhắc deterministic (rẻ nhất) |
| `automatically_add_rewards` tạo line mới | `save()` ngay, có thể trùng line shopper | Cân nhắc merge |
| Discount đã consumed (draft order) | `alreadyConsumed` bỏ qua max_uses; `scopeUsable` exempt | Giữ |
| Retry order | Không tăng `uses` lần 2 | Giữ |
| `usesByUser` đếm rows | Có thể > số order nếu mark nhiều lần | Cân nhắc dedupe `discount_user` |
| `min_prices` lẻ minor unit | Bị cắt về bội số nguyên currency | Sửa: so sánh trực tiếp minor units |
| `min_prices` = subtotal | Fail (strict `<`) | Cân nhắc `<=` |
| Discount `starts_at` null | Không active | Giữ |
| Discount `ends_at` = now | Expired (`>` strict) | Giữ |

### 21.3 Tax

| Case | Hành vi | Khuyến nghị |
|---|---|---|
| Không tìm thấy tax zone | Fallback `TaxZone::getDefault()` | Giữ |
| Không có default zone | `$taxZone->id` trên null → fatal | Throw exception rõ ràng |
| Address null | Default zone | Giữ |
| Postcode rỗng | Bỏ qua postcode, xét state/country | Giữ |
| Postcode 1 ký tự | `LIKE 'S%'` | Giữ |
| Postcode có ký tự đặc biệt | `matchWildcard` escape bằng `([x])` | Giữ |
| Nhiều wildcard match | Chọn **ít match nhất** (bug) | Sort descending |
| State trùng tên khác country | `country_id` disambiguate; state `country_id` null match mọi country | Giữ |
| State name/code trùng | `first()` theo id | Cân nhắc ưu tiên code |
| Tax zone inactive | Không match | Giữ |
| Không có tax amounts | Breakdown rỗng, tax 0 | Giữ |
| Tax class null | `$taxClass->id` lỗi | Guard |
| `percentage` = 0 | Amount 0 | Giữ |
| `percentage` âm | Tax âm | Validate |
| Inclusive + default zone | Last-amount correction | Giữ |
| Inclusive + non-default zone | Có thể lệch 1 minor unit | Cân nhắc correction cho mọi zone |
| Inclusive + nhiều rate | Tổng đúng ở default zone | Giữ |
| Inclusive + 0 rate | `priceExTax = subTotal`, breakdown rỗng | Giữ |
| Exclusive + nhiều rate | Tổng có thể lệch 1 so với tính trên tổng | Chấp nhận |
| Shipping không có tax class | Lỗi | Guard |
| Shipping option override | Không gán breakdown vào address | Giữ |
| `tax_zone_id` cart bị xóa | `nullOnDelete` → fallback address | Giữ |
| Currency switch + inclusive | `priceIncTax` dùng currency mới | Giữ |
| Tax rate thay đổi giữa request | Blink cache cũ | Clear cache khi cần |

### 21.4 Cart-level edge cases

| Case | Hành vi |
|---|---|
| Zero-price line | `subTotal = 0`; discount percentage 0; tax 0; line vẫn tồn tại |
| Line quantity 0 | `CalculateLines` subTotal 0; validators (`CartLineQuantity`) chặn ở add/update |
| Cart rỗng | `Calculate` total = shippingTotal (hoặc 0); `discountTotal` 0 |
| Discount > cart total | Fixed: bỏ qua; Percentage: giảm tối đa subTotal (nếu pct ≤ 100) |
| Multiple fixed discounts | Cái sau ghi đè cái trước nếu amount ≥; spill cộng dồn |
| Fixed + percentage | Fixed chạy trước (priority) → percentage tính trên `subTotalDiscounted` |
| Percentage + fixed | Percentage chạy trước → fixed ghi đè nếu amount ≥ line discount |
| `stop` + priority | Priority cao chạy trước; stop dừng các priority thấp hơn |
| Cart coupon đổi sau calculate | `DiscountManager` memo key đổi → re-query (nếu qua `apply`) |
| Cart coupon đổi nhưng gọi `getDiscounts` trực tiếp | Luôn re-query |
| Cart customer đổi | Memo key đổi (`customer_id`) → re-query |
| Cart line thêm cùng purchasable | Memo key không đổi → set discount cũ; thường OK |
| Cart line xóa | Memo key đổi → re-query |
| Currency switch mid-cart | Xem §21.1 |
| `cart.taxZone` set | Override toàn bộ line + shipping tax |
| `cart.taxZone` clear | Fallback address/default |

### 21.5 Concurrency & persistence

| Case | Hành vi |
|---|---|
| 2 request cùng mark discount used | `uses++` không atomic (read-modify-write) → có thể mất lượt |
| `discount_user` attach trùng | Không unique constraint → duplicate rows |
| `CreateCurrencyPrices` chạy 2 lần | Duplicate price rows (không upsert) |
| `SyncPriceCurrencies` chạy đồng thời | Có thể tạo duplicate nếu cả 2 thấy chưa có |
| Price cast khi đọc đồng thời | Không lock |
| Order creation transaction | `CreateOrder` wrap DB::transaction; discount mark used trong transaction |
| `cart_line_discount` | Không được engine ghi; chỉ relation |

---

## 22. Events & extension points

### 22.1 Facades / container bindings

| Binding | Kiểu | Ghi chú |
|---|---|---|
| `PricingManagerInterface` → `PricingManager` | `bind` (transient) | Override bằng `app()->bind()` |
| `DiscountManagerInterface` → `DiscountManager` | `singleton` | Override cẩn thận vì state |
| `TaxManagerInterface` → `TaxManager` | `singleton` | |
| `Lunar\Pricing\PriceFormatterInterface` | qua config `lunar.pricing.formatter` | |
| `Lunar\Base\Validation\CouponValidatorInterface` | qua config `lunar.discounts.coupon_validator` | |

### 22.2 Config extension points

| Config | Tác dụng |
|---|---|
| `lunar.pricing.stored_inclusive_of_tax` | Global inclusive/exclusive |
| `lunar.pricing.formatter` | Class format giá |
| `lunar.pricing.pipelines` | Pipeline sau khi resolve giá |
| `lunar.discounts.coupon_validator` | Class validate coupon |
| `lunar.taxes.driver` | Tax driver mặc định |
| `lunar.cart.pipelines.cart` | Thứ tự pipeline cart (có thể chèn custom trước/sau ApplyDiscounts/CalculateTax) |
| `lunar.cart.pipelines.cart_lines` | Pipeline cho cart line (`GetUnitPrice`) |
| `lunar.cart.eager_load` | Eager load relations khi calculate |
| `lunar.database.table_prefix` | Prefix bảng |

### 22.3 Pipelines

**Cart pipeline** (`config/cart.php`):

```
CalculateLines
  → ApplyShipping
  → CalculateShippingSubTotal
  → ApplyDiscounts
  → CalculateTax
  → Calculate
```

Có thể chèn:
- Trước `ApplyDiscounts`: thêm discount tự động, set coupon.
- Sau `ApplyDiscounts`: log, audit.
- Sau `CalculateTax`: rounding tổng, phí.
- Thay `Calculate`: custom total logic.

**Cart line pipeline:** `GetUnitPrice` — có thể thêm pipeline trước/sau để override `unitPrice`, `unitPriceInclTax`.

**Pricing pipeline:** `config('lunar.pricing.pipelines')` — nhận `PricingManager`, có thể sửa `$manager->pricing->matched`.

**Order creation pipeline** (`config/orders.php`): `MapDiscountBreakdown` ghi `discount_breakdown` vào order; `CreateOrderLines` map tax breakdown.

### 22.4 Discount types

`DiscountManager::addType($classname)`:

```php
Discounts::addType(MyDiscountType::class);
```

- Class phải implement `DiscountTypeInterface` (thường extends `AbstractDiscountType`).
- Phải có `getName()` và `apply(Cart $cart): Cart`.
- Admin render select từ `Discounts::getTypes()`.
- `Discount.type` lưu FQCN.

**Tạo type mới:**

```php
class FreeShipping extends AbstractDiscountType
{
    public function getName(): string { return 'Free shipping'; }

    public function apply(CartContract $cart): CartContract
    {
        if (! $this->checkDiscountConditions($cart)) return $cart;

        // custom logic
        return $cart;
    }
}
```

### 22.5 Tax drivers

`Taxes::extend('custom', fn ($app) => new CustomTaxDriver);`

- Driver phải implement `Lunar\Base\TaxDriver`.
- Set `lunar.taxes.driver = 'custom'`.
- Có thể override `createSystemDriver()` hoặc `buildProvider()`.

### 22.6 Model overrides (ModelManifest)

Mỗi model có `static modelClass()` trả class đã đăng ký. Có thể override:
- `Price`, `Discount`, `Discountable`, `Currency`, `CustomerGroup`, `TaxClass`, `TaxRate`, `TaxRateAmount`, `TaxZone`, `TaxZoneCountry/State/Postcode/CustomerGroup`.
- Đăng ký qua `ModelManifest::register(Contracts\Price::class, MyPrice::class)`.

Lưu ý: code dùng `Price::modelClass()`, `Discount::modelClass()`, `TaxZone::modelClass()` ở nhiều nơi; một số chỗ hardcode `Price::class` (ví dụ `HasPrices` dùng `Price::modelClass()` — OK; `SystemTaxDriver` dùng `TaxZone::getDefault()` — hardcode class, không qua contract).

### 22.7 Observers / events

| Observer | Event | Hành vi |
|---|---|---|
| `CurrencyObserver` | created | ensure default + dispatch `CreateCurrencyPrices` job |
| | updated | ensure default + tắt `sync_prices` nếu default |
| | deleting | xóa prices |
| `PriceObserver` | created/updated | dispatch `SyncPriceCurrencies` nếu default currency + có currency sync |
| `DiscountObserver` | deleting | detach relations, xóa discountables |
| `TaxZone` booted | created/updated | ensure only one default |
| | deleting | xóa countries/states/postcodes/customerGroups/taxRates |
| `TaxClass` booted | created/updated | ensure only one default |
| `TaxRate` booted | deleting | xóa taxRateAmounts |
| `ProductVariant` | — | `getTaxClass()` Blink cache |

Không có event `DiscountApplied`, `PriceResolved`, `TaxCalculated` — muốn hook phải dùng pipeline hoặc override manager.

### 22.8 Macros

`HasMacros` trait trên `Price`, `Discount`, `Currency`, `CustomerGroup`, `TaxClass`, `TaxRate`, `TaxRateAmount`, `TaxZone`, `TaxZoneCountry/State/Postcode`, `CartLine`.

```php
Price::macro('myMethod', function () { ... });
```

### 22.9 Jobs

| Job | Trigger | Queue |
|---|---|---|
| `Lunar\Jobs\Currencies\CreateCurrencyPrices` | Currency created | `ShouldQueue`, `tries=1` |
| `Lunar\Jobs\Currencies\SyncPriceCurrencies` | Price created/updated on default currency | `ShouldQueue`, `tries=1` |

### 22.10 DTO / value object mở rộng

- `PricingResponse` — có thể thêm field nếu override `PricingManager`.
- `DiscountBreakdown` / `DiscountBreakdownLine` — thêm metadata.
- `TaxBreakdown` / `TaxBreakdownAmount` — thêm field (cần update cast `TaxBreakdown`).
- `CartDiscount` — DTO cho `addApplied`.

---

## 23. Open questions

1. **`get_class()` vs morph alias trong `AmountOff::getEligibleLines`**: code dùng `get_class()` ở cả 2 phía nên matching nhất quán, nhưng bỏ qua morph map và sẽ fail nếu discountable target và line purchasable là các class khác nhau (model override, contract, custom purchasable). **Đề xuất rebuild:** dùng `getMorphClass()`.

2. **`PricingResponse->base`**: có chủ đích bao gồm group price hay là bug? Ảnh hưởng UI hiển thị "giá gốc". Cần quyết định semantics.

3. **`min_prices` integer truncation**: `(int)($minor / factor) * factor` làm mất phần lẻ. Có chủ đích (chỉ hỗ trợ min spend theo đơn vị tiền tệ nguyên) hay bug? **Đề xuất:** so sánh trực tiếp minor units.

4. **`minSpend < sum` strict**: min spend bằng đúng subtotal không được áp. Có chủ đích?

5. **BuyXGetY reward allocation**: công thức modulo cho kết quả khó đoán. Có test nào cover multi-line reward? Cần spec lại thuật toán phân bổ.

6. **BuyXGetY `discountTotal` global + clamp theo line hiện tại**: có thể under-count khi nhiều reward line. Cần xác nhận expected behavior.

7. **`processAutomaticRewards` `save()` line ngay trong `apply()`**: có thể gây side effect nếu `apply()` được gọi nhiều lần (calculate lặp). Cần idempotency.

8. **`stop` semantics khi discount applied nhưng 0đ**: BuyXGetY push `$this` dù `discountTotal = 0` → `stop` dừng các discount sau dù không giảm gì. Có chủ đích?

9. **`max_uses_per_user` với guest**: hiện tại guest bị chặn nếu discount có per-user limit. Có nên cho guest dùng (không track được) hay bắt buộc login?

10. **`discount_user` duplicate rows**: `markAsUsed` attach mỗi lần, không unique. `usesByUser` đếm rows → có thể vượt limit sớm. Có nên thêm unique constraint?

11. **`uses` race condition**: `uses++` không atomic. Có cần lock/atomic increment?

12. **Tax inclusive non-default zone rounding**: không có last-amount correction → tổng lệch. Có nên áp correction cho mọi zone?

13. **`GetTaxZonePostcode` sort ascending**: chọn match ít cụ thể nhất. Có phải bug? **Đề xuất:** sort descending.

14. **`TaxZoneCustomerGroup` không dùng**: có phải feature chưa hoàn thiện? Có nên implement tax zone theo customer group?

15. **`TaxZone.price_display` không dùng**: có nên cho phép per-zone inclusive/exclusive thay vì global config?

16. **`restriction` column không dùng**: legacy? Có nên xóa?

17. **`discounts.data` không có schema validation**: malformed data có thể gây lỗi (ví dụ `min_qty` string). Có nên validate theo type?

18. **`CreateCurrencyPrices` không dedupe**: chạy lại gây duplicate price rows. Có nên upsert?

19. **`SyncPriceCurrencies` không round**: `value * exchange_rate` có thể là float → DB int cast (truncate?). Cần xác nhận DB behavior (MySQL làm tròn hay truncate khi insert float vào int?).

20. **`Price` cast bỏ dấu âm**: có nên hỗ trợ giá âm (discount line, adjustment)?

21. **`PricingManager` transient nhưng stateful**: nếu ai inject singleton sẽ lỗi. Có nên document rõ?

22. **`DiscountManager` singleton state**: `channels`/`customerGroups` leak giữa các cart trong cùng request. Có nên reset mỗi lần `apply()`?

23. **`DiscountManager` memo key thiếu quantity/channel/group**: có thể stale. Có nên thêm vào key?

24. **`CalculateTax` shipping tax dùng `shippingOption` làm purchasable**: shipping option phải implement `Purchasable`; nếu không → lỗi. Có nên có interface riêng cho shipping tax class?

25. **`cart.taxZone` override và `shippingAddress.taxBreakdown`**: khi override, breakdown không gán vào address. Có ảnh hưởng hiển thị?

---

## Phụ lục A — Bảng đối chiếu nhanh class → file

| Class | File |
|---|---|
| `PricingManager` | `src/Managers/PricingManager.php` |
| `DiscountManager` | `src/Managers/DiscountManager.php` |
| `TaxManager` | `src/Managers/TaxManager.php` |
| `SystemTaxDriver` | `src/Drivers/SystemTaxDriver.php` |
| `Price` (model) | `src/Models/Price.php` |
| `Discount` | `src/Models/Discount.php` |
| `Discountable` | `src/Models/Discountable.php` |
| `DiscountCollection` | `src/Models/DiscountCollection.php` |
| `CustomerGroup` | `src/Models/CustomerGroup.php` |
| `Currency` | `src/Models/Currency.php` |
| `TaxClass` | `src/Models/TaxClass.php` |
| `TaxRate` | `src/Models/TaxRate.php` |
| `TaxRateAmount` | `src/Models/TaxRateAmount.php` |
| `TaxZone` | `src/Models/TaxZone.php` |
| `TaxZoneCountry` | `src/Models/TaxZoneCountry.php` |
| `TaxZoneState` | `src/Models/TaxZoneState.php` |
| `TaxZonePostcode` | `src/Models/TaxZonePostcode.php` |
| `TaxZoneCustomerGroup` | `src/Models/TaxZoneCustomerGroup.php` |
| `AbstractDiscountType` | `src/DiscountTypes/AbstractDiscountType.php` |
| `AmountOff` | `src/DiscountTypes/AmountOff.php` |
| `BuyXGetY` | `src/DiscountTypes/BuyXGetY.php` |
| `GetTaxZone` | `src/Actions/Taxes/GetTaxZone.php` |
| `GetTaxZoneCountry` | `src/Actions/Taxes/GetTaxZoneCountry.php` |
| `GetTaxZoneState` | `src/Actions/Taxes/GetTaxZoneState.php` |
| `GetTaxZonePostcode` | `src/Actions/Taxes/GetTaxZonePostcode.php` |
| `CreateCurrencyPrices` (action) | `src/Actions/Currencies/CreateCurrencyPrices.php` |
| `HasPrices` | `src/Base/Traits/HasPrices.php` |
| `CouponValidator` | `src/Base/Validation/CouponValidator.php` |
| `DefaultPriceFormatter` | `src/Pricing/DefaultPriceFormatter.php` |
| `DataTypes\Price` | `src/DataTypes/Price.php` |
| `Casts\Price` | `src/Base/Casts/Price.php` |
| `Casts\TaxBreakdown` | `src/Base/Casts/TaxBreakdown.php` |
| `Casts\DiscountBreakdown` | `src/Base/Casts/DiscountBreakdown.php` |
| `DiscountBreakdown` (VO) | `src/Base/ValueObjects/Cart/DiscountBreakdown.php` |
| `DiscountBreakdownLine` | `src/Base/ValueObjects/Cart/DiscountBreakdownLine.php` |
| `TaxBreakdown` (VO) | `src/Base/ValueObjects/Cart/TaxBreakdown.php` |
| `TaxBreakdownAmount` | `src/Base/ValueObjects/Cart/TaxBreakdownAmount.php` |
| `PricingResponse` | `src/Base/DataTransferObjects/PricingResponse.php` |
| `CartDiscount` | `src/Base/DataTransferObjects/CartDiscount.php` |
| `CalculateLines` | `src/Pipelines/Cart/CalculateLines.php` |
| `ApplyDiscounts` | `src/Pipelines/Cart/ApplyDiscounts.php` |
| `CalculateTax` | `src/Pipelines/Cart/CalculateTax.php` |
| `Calculate` | `src/Pipelines/Cart/Calculate.php` |
| `GetUnitPrice` | `src/Pipelines/CartLine/GetUnitPrice.php` |
| `MapDiscountBreakdown` | `src/Pipelines/Order/Creation/MapDiscountBreakdown.php` |
| `CouponString` | `src/Base/Casts/CouponString.php` |
| `HasDefaultRecord` | `src/Base/Traits/HasDefaultRecord.php` |
| `HasChannels` | `src/Base/Traits/HasChannels.php` |
| `HasCustomerGroups` | `src/Base/Traits/HasCustomerGroups.php` |
| `CachesProperties` | `src/Base/Traits/CachesProperties.php` |

## Phụ lục B — Công thức tóm tắt

```
factor                = 10^decimal_places
decimal               = int / factor
int                   = round(decimal * factor)

unitDecimal           = int / factor / unitQty
lineSubTotal          = round((unitPrice.value / unitQty) * qty, decimal_places)

priceExTax            = round(value / (1 + totalTaxRate))
priceIncTax           = round(value * (1 + totalTaxRate))
totalTaxRate          = sum(taxRateAmount.percentage trong zone & class) / 100

// Tax exclusive
taxAmount_i           = round(subTotal * pct_i / 100)

// Tax inclusive, default zone
priceExTax            = round(subTotal / (1 + sum(pct)/100))
taxAmount_i           = round(priceExTax * pct_i / 100)          // i != last
taxAmount_last        = subTotal - priceExTax - sum(taxAmount_i) // i != last

// Tax inclusive, non-default zone
priceExTax            = round(subTotal / (1 + sum(pct)/100))
taxAmount_i           = round(priceExTax * pct_i / 100)          // mọi i

// AmountOff fixed
value                 = round(fixed_values[currency.code] / factor * factor)
divisionalAmount      = value / sum(eligibleLine.subTotalDiscounted ?? subTotal)
amount_line           = floor(lineSubTotal * divisionalAmount)   // clamp <= lineSubTotal
remaining             = value - sum(amount_line)
spill                 = min(line.subTotalDiscounted, remaining)  // lặp đến hết

// AmountOff percentage
amount_line           = round((line.subTotalDiscounted ?? line.subTotal) * pct / 100)
newDiscountTotal      = line.discountTotal + amount_line
newSubTotalDiscounted = (line.subTotalDiscounted ?? line.subTotal) - amount_line

// BuyXGetY
totalRewardQty        = floor(totalConditionQty / minQty) * rewardQty
                        (clamp maxRewardQty)
lineDiscountTotal     = rewardLine.unitPrice.value * qtyToAllocate

// Cart totals
cart.subTotal          = sum(line.subTotal)
cart.subTotalDiscounted= sum(line.subTotalDiscounted ?? line.subTotal)
cart.discountTotal     = sum(line.discountTotal)
cart.taxTotal          = sum(line.taxAmount) + shippingTaxTotal
cart.shippingTotal     = shippingSubTotal (+ shippingTax nếu exclusive)
cart.total             = sum(line.total) + cart.shippingTotal
```

---

*Hết tài liệu.*
