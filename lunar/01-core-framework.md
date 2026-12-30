# BA SPEC — LUNAR CORE: Framework, Container, Manifests, Pipelines, Field Types, Addons, Events, Observers, Helpers, Config

> **Phạm vi tài liệu**: `packages/core` — lớp "hạ tầng" của Lunar PHP. Đây là tài liệu DUY NHẤT mà team rebuild (ngôn ngữ khác) sẽ đọc cho domain này. Mọi hành vi đều được trích từ source thật, kèm `file:line`.
>
> **Base path**: `/home/ubuntu/projects/ECOMMERCE/lunar/packages/core`
> **Ngôn ngữ đích khi rebuild**: bất kỳ (khuyến nghị giữ nguyên semantics của int-minor-units cho tiền).
> **Đọc kèm**: `.ba/CONTEXT.md` (kiến trúc tổng), `.ba/db_schema.json` (schema máy đọc).

---

## MỤC LỤC

1. [Service Provider — vòng đời, binding, boot order](#1-service-provider)
2. [Model Manifest — cơ chế override model](#2-model-manifest)
3. [Attribute Manifest & Attribute Types](#3-attribute-manifest--attribute-types)
4. [Field Type Manifest & Admin Field Types](#4-field-type-manifest--admin-field-types)
5. [Shipping Manifest & Modifiers](#5-shipping-manifest--modifiers)
6. [Pipelines — toàn bộ stage, thứ tự, contract](#6-pipelines)
7. [Casts — định dạng serialization chính xác](#7-casts)
8. [Value Objects](#8-value-objects)
9. [Data Transfer Objects](#9-data-transfer-objects-dto)
10. [Traits — hành vi chính xác từng cái](#10-traits)
11. [Events](#11-events)
12. [Observers](#12-observers)
13. [Jobs](#13-jobs)
14. [Console Commands](#14-console-commands)
15. [Exceptions](#15-exceptions)
16. [Helpers](#16-helpers)
17. [Config — toàn bộ key, default, tác động](#17-config)
18. [Addons](#18-addons)
19. [Telemetry](#19-telemetry)
20. [Validation](#20-validation)
21. [Sequence Diagrams](#21-sequence-diagrams)
22. [Flowcharts](#22-flowcharts)
23. [Edge Cases & Open Questions](#23-edge-cases--open-questions)

---

# 1. SERVICE PROVIDER

**File**: `src/LunarServiceProvider.php` (class `Lunar\LunarServiceProvider extends Illuminate\Support\ServiceProvider`)

## 1.1 Actors & Entry points

| Actor | Entry point | Ghi chú |
|---|---|---|
| Laravel framework | `register()` → `boot()` | Auto-discover qua `composer.json` `extra.laravel.providers` |
| Developer (host app) | `Lunar\Facades\*` | 13 facade |
| Developer | `config('lunar.*')` | 13 config file merge |
| Developer | `vendor:publish --tag=lunar` | Publish config |
| Developer | `vendor:publish --tag=lunar.migrations` | Publish migrations |
| Developer | `vendor:publish --tag=lunar.translation` | Publish lang |

`composer.json` khai báo:
```json
"extra": { "laravel": { "providers": ["Lunar\\LunarServiceProvider"] } }
```
→ Không cần đăng ký thủ công trong `config/app.php`.

## 1.2 Trạng thái tĩnh của provider

```php
protected $configFiles = [
    'cart', 'cart_session', 'database', 'discounts', 'media', 'orders',
    'payments', 'pricing', 'products', 'search', 'shipping', 'taxes', 'urls',
];   // LunarServiceProvider.php:113-127
protected $root = __DIR__.'/..';   // :129
```

## 1.3 `register()` — thứ tự thực thi CHÍNH XÁC

Thứ tự này quan trọng vì `ModelManifest::register()` phụ thuộc `App::isBooted()`.

| # | Hành động | Chi tiết | Line |
|---|---|---|---|
| R1 | Merge 13 config file | `collect($configFiles)->each(fn($c) => $this->mergeConfigFrom("{$root}/config/$c.php", "lunar.$c"))` | 134-136 |
| R2 | Load translations | `loadTranslationsFrom(__DIR__.'/../resources/lang', 'lunar')` → namespace `lunar::` | 138 |
| R3 | Đăng ký Addon Manifest | `$this->app->instance(Manifest::class, new Manifest(new Filesystem, $this->app->basePath(), $this->app->bootstrapPath().'/cache/lunar_addons.php'))` | 140, 293-300 |
| R4 | Singleton `MeasurementConverter` | `new MeasurementConverter` (không truyền measurements — measurements set sau ở boot) | 142-144 |
| R5 | Singleton `CartModifiers` | `new CartModifiers` | 146-148 |
| R6 | Singleton `CartLineModifiers` | `new CartLineModifiers` | 150-152 |
| R7 | Singleton `OrderModifiers` | `new OrderModifiers` | 154-156 |
| R8 | Singleton `CartSessionInterface` | `$app->make(CartSessionManager::class)` | 158-160 |
| R9 | Singleton `StorefrontSessionInterface` | `$app->make(StorefrontSessionManager::class)` | 162-164 |
| R10 | Singleton `ShippingModifiers` | `new ShippingModifiers` | 166-168 |
| R11 | Singleton `ShippingManifestInterface` | `$app->make(ShippingManifest::class)` | 170-172 |
| R12 | Singleton `OrderReferenceGeneratorInterface` | `$app->make(OrderReferenceGenerator::class)` | 174-176 |
| R13 | Singleton `AttributeManifestInterface` | `$app->make(AttributeManifest::class)` | 178-180 |
| R14 | Singleton `FieldTypeManifestInterface` | `$app->make(FieldTypeManifest::class)` | 182-184 |
| R15 | Singleton `ModelManifestInterface` | `$app->make(ModelManifest::class)` | 186-188 |
| R16 | **BIND (transient)** `PricingManagerInterface` | `$app->bind(...)` — **KHÔNG phải singleton**; mỗi `app(PricingManagerInterface::class)` tạo instance mới | 190-192 |
| R17 | Singleton `TaxManagerInterface` | `$app->make(TaxManager::class)` | 194-196 |
| R18 | Singleton `PaymentManagerInterface` | `$app->make(PaymentManager::class)` | 198-200 |
| R19 | Singleton `DiscountManagerInterface` | `$app->make(DiscountManager::class)` | 202-204 |
| R20 | Singleton `ProvidesTelemetryInsights` | `$app->make(TelemetryInsights::class)` | 206-208 |
| R21 | Singleton `TelemetryServiceInterface` | `$app->make(TelemetryService::class)` | 210-212 |
| R22 | Terminating callback | `if (! app()->runningInConsole()) Telemetry::run();` | 214-218 |
| R23 | `Facades\ModelManifest::register()` | Discover + bind toàn bộ model (xem §2) | 220 |

### Bảng binding đầy đủ

| Abstract (container key) | Concrete | Lifecycle |
|---|---|---|
| `Lunar\Utils\MeasurementConverter` | self | singleton |
| `Lunar\Base\CartModifiers` | self | singleton |
| `Lunar\Base\CartLineModifiers` | self | singleton |
| `Lunar\Base\OrderModifiers` | self | singleton |
| `Lunar\Base\CartSessionInterface` | `Managers\CartSessionManager` | singleton |
| `Lunar\Base\StorefrontSessionInterface` | `Managers\StorefrontSessionManager` | singleton |
| `Lunar\Base\ShippingModifiers` | self | singleton |
| `Lunar\Base\ShippingManifestInterface` | `Base\ShippingManifest` | singleton |
| `Lunar\Base\OrderReferenceGeneratorInterface` | `Base\OrderReferenceGenerator` | singleton |
| `Lunar\Base\AttributeManifestInterface` | `Base\AttributeManifest` | singleton |
| `Lunar\Base\FieldTypeManifestInterface` | `Base\FieldTypeManifest` | singleton |
| `Lunar\Base\ModelManifestInterface` | `Base\ModelManifest` | singleton |
| `Lunar\Base\PricingManagerInterface` | `Managers\PricingManager` | **bind (transient)** |
| `Lunar\Base\TaxManagerInterface` | `Managers\TaxManager` | singleton |
| `Lunar\Base\PaymentManagerInterface` | `Managers\PaymentManager` | singleton |
| `Lunar\Base\DiscountManagerInterface` | `Managers\DiscountManager` | singleton |
| `Lunar\Base\ProvidesTelemetryInsights` | `Base\TelemetryInsights` | singleton |
| `Lunar\Base\TelemetryServiceInterface` | `Base\TelemetryService` | singleton |
| `Lunar\Addons\Manifest` | instance (không phải class binding) | instance |
| `Lunar\Models\Contracts\*` (41 contract) | `Lunar\Models\*` | `App::bind` (transient) — xem §2 |

> **Lưu ý rebuild**: `PricingManager` là transient vì nó giữ state (`$purchasable`, `$qty`, `$customerGroups`) và tự `reset()` sau mỗi `get()`. Nếu làm singleton sẽ rò state giữa các lần gọi.

## 1.4 `boot()` — thứ tự thực thi CHÍNH XÁC

| # | Hành động | Chi tiết | Line |
|---|---|---|---|
| B1 | Load migrations | `if (! config('lunar.database.disable_migrations', false)) $this->loadMigrationsFrom(__DIR__.'/../database/migrations')` | 227-229 |
| B2 | `registerObservers()` | 18 observer + MediaObserver có điều kiện | 231 |
| B3 | `registerBuilderMacros()` | `Builder::macro('orderBySequence', ...)` | 232 |
| B4 | `registerBlueprintMacros()` | `Blueprint::macro('scheduling'/'dimensions'/'userForeignKey')` | 233 |
| B5 | `registerStateListeners()` | 9 database state class, hook vào 3 migration event | 234 |
| B6 | `Facades\ModelManifest::morphMap()` | Đăng ký `Relation::morphMap()` toàn cục | 236 |
| B7 | Nếu `runningInConsole()`: publish + commands + schedule | xem dưới | 238-267 |
| B8 | `Arr::macro('permutate', [Utils\Arr::class, 'permutate'])` | | 269 |
| B9 | `Str::macro('handle', fn($s) => Str::slug($s, '_'))` | | 271-275 |
| B10 | `Converter::setMeasurements(config('lunar.shipping.measurements', []))` | | 277-279 |
| B11 | `Event::listen(Login::class, [CartSessionAuthListener::class, 'login'])` | | 281-284 |
| B12 | `Event::listen(Logout::class, [CartSessionAuthListener::class, 'logout'])` | | 286-289 |

### B7 chi tiết (chỉ khi console)

```
publishes(config/$c.php → config_path("lunar/$c.php"))        tag: 'lunar'
publishes(resources/lang → lang_path('vendor/lunar'))         tag: 'lunar.translation'
publishes(database/migrations/ → database_path('migrations')) tag: 'lunar.migrations'

commands([
  InstallLunar::class,            // lunar:install
  AddonsDiscover::class,          // lunar:addons:discover
  AddressData::class,             // lunar:import:address-data
  ScoutIndexerCommand::class,     // lunar:search:index
  MigrateGetCandy::class,         // lunar:migrate:getcandy
  SyncNewCustomerOrders::class,   // lunar:orders:sync-new
  PruneCarts::class,              // lunar:prune:carts
])

if (config('lunar.cart.prune_tables.enabled', false)):
    callAfterResolving(Schedule::class, fn($s) => $s->command('lunar:prune:carts')->daily())
```

### `registerStateListeners()` chi tiết (LunarServiceProvider.php:302-330)

9 state class, mỗi class được `new` và đăng ký 2 listener:

```php
$states = [
  ConvertProductTypeAttributesToProducts::class,
  EnsureDefaultTaxClassExists::class,
  EnsureBrandsAreUpgraded::class,
  EnsureMediaCollectionsAreRenamed::class,
  PopulateProductOptionLabelWithName::class,
  MigrateCartOrderRelationship::class,
  ConvertTaxbreakdown::class,
  ConvertBackOrderPurchasability::class,
  UpdateWeightUnitToKg::class,
];

Event::listen([MigrationsStarted::class], [$instance, 'prepare']);
Event::listen([MigrationsEnded::class, NoPendingMigrations::class], [$instance, 'run']);
```

**Hợp đồng state class** (xem `database/state/*.php`):
- `prepare(): void` — chạy TRƯỚC khi migrate (ví dụ `EnsureBrandsAreUpgraded::prepare()` dump brand cũ ra `storage/app/tmp/state/legacy_brands.json`).
- `run(): void` — chạy SAU khi migrate. Mẫu chung: `if ($this->canRun() && $this->shouldRun()) { ... }`, trong đó `canRun()` = `Schema::hasTable(...)`, `shouldRun()` = kiểm tra dữ liệu cũ còn tồn tại.
- Luôn bọc `DB::usingConnection(config('lunar.database.connection') ?: DB::getDefaultConnection(), ...)`.

### `registerObservers()` chi tiết (LunarServiceProvider.php:335-360)

```php
Address::observe(AddressObserver::class);
CartLine::observe(CartLineObserver::class);
Channel::observe(ChannelObserver::class);
Collection::observe(CollectionObserver::class);
Currency::observe(CurrencyObserver::class);
Customer::observe(CustomerObserver::class);
CustomerGroup::observe(CustomerGroupObserver::class);
Discount::observe(DiscountObserver::class);
Language::observe(LanguageObserver::class);
Order::observe(OrderObserver::class);
OrderLine::observe(OrderLineObserver::class);
Price::observe(PriceObserver::class);
Product::observe(ProductObserver::class);
ProductOption::observe(ProductOptionObserver::class);
ProductOptionValue::observe(ProductOptionValueObserver::class);
ProductVariant::observe(ProductVariantObserver::class);
Transaction::observe(TransactionObserver::class);
Url::observe(UrlObserver::class);

if ($mediaModel = config('media-library.media_model')) {
    $mediaModel::observe(MediaObserver::class);   // 19th, conditional
}
```

> **Quan trọng**: observer được gắn vào **concrete Lunar model** (`Lunar\Models\Product`), nhưng `HasModelExtending::observe()` (xem §10) sẽ redirect sang `static::modelClass()` nếu class hiện tại không phải là class đã đăng ký trong manifest. Nhờ vậy override model vẫn nhận observer.

### `registerBuilderMacros()` — `orderBySequence`

```
Builder::macro('orderBySequence', function (iterable $ids) {
    $driver = $this->getConnection()->getDriverName();
    if (blank($ids)) return $this;
    if driver in ('mysql','mariadb'):
        return $this->orderByRaw("FIELD(id, ?,?,...)", $ids);
    if driver === 'pgsql':
        return $this->orderByRaw("CASE WHEN id = 1 THEN 0 WHEN id = 2 THEN 1 ... ELSE count END");
    return $this;   // sqlite: no-op
});
```
Dùng để sắp xếp theo đúng thứ tự ID truyền vào (ví dụ khi sync collection products).

### `registerBlueprintMacros()`

**`scheduling()`** — dùng cho mọi bảng có lịch (channelables, customer_group_product, collection_customer_group, discounts, ...):
```
enabled    boolean default false index
starts_at  timestamp nullable index
ends_at    timestamp nullable index
```

**`dimensions()`** — dùng cho product_variants:
```
length_value decimal(10,4) default 0 nullable index;  length_unit string default 'mm' nullable
width_value  ...                                      width_unit  default 'mm'
height_value ...                                      height_unit default 'mm'
weight_value ...                                      weight_unit default 'kg'
volume_value ...                                      volume_unit default 'mm'
```

**`userForeignKey($field_name = 'user_id', $nullable = false)`** — polymorphic theo `lunar.database.users_id_type`:
| `users_id_type` | Cột tạo ra |
|---|---|
| `uuid` | `foreignUuid($field)->nullable($nullable)->constrained(users table)` |
| `int` | `unsignedInteger($field)->nullable($nullable)` + `foreign($field)->references('id')->on('users')` |
| `bigint` (default) | `foreignId($field)->nullable($nullable)->constrained(users table)` |

`users table` lấy từ `config('auth.providers.users.model')` → `(new $userModel)->getTable()`.

## 1.5 Blade / Livewire / Route

**Core package KHÔNG đăng ký**:
- Blade component nào
- Livewire component nào
- Route nào (không có `loadRoutesFrom`)

Đây là điểm khác biệt so với nhiều package Laravel khác. Toàn bộ UI nằm ở `packages/admin` (Filament v4). Route model binding thì được đăng ký gián tiếp qua `ModelManifest::bindModel()` → `Route::model(camel(shortName), modelClass)`.

## 1.6 Facades (13)

| Facade | Accessor | Ghi chú |
|---|---|---|
| `Lunar\Facades\AttributeManifest` | `AttributeManifestInterface` | |
| `Lunar\Facades\CartSession` | `CartSessionInterface` | |
| `Lunar\Facades\Converter` | `MeasurementConverter::class` | |
| `Lunar\Facades\DB` | extends `Illuminate\Support\Facades\DB` | **Override `connection()`**: `parent::connection(config('lunar.database.connection'))` → mọi query Lunar đi đúng connection riêng nếu cấu hình |
| `Lunar\Facades\Discounts` | `DiscountManagerInterface` | |
| `Lunar\Facades\FieldTypeManifest` | `FieldTypeManifestInterface` | |
| `Lunar\Facades\ModelManifest` | `ModelManifestInterface` | |
| `Lunar\Facades\Payments` | `PaymentManagerInterface` | |
| `Lunar\Facades\Pricing` | `PricingManagerInterface` | |
| `Lunar\Facades\ShippingManifest` | `ShippingManifestInterface` | |
| `Lunar\Facades\StorefrontSession` | `StorefrontSessionInterface` | |
| `Lunar\Facades\Taxes` | `TaxManagerInterface` | |
| `Lunar\Facades\Telemetry` | `TelemetryServiceInterface` | |

> `Lunar\Facades\DB` là bắt buộc dùng thay cho `Illuminate\Support\Facades\DB` ở mọi nơi trong Lunar để đảm bảo `lunar.database.connection` được tôn trọng. Xem `Base\Migration::getConnection()` cũng làm điều tương tự.

## 1.7 Sequence — Service boot

Xem §21.1.

---

# 2. MODEL MANIFEST

**Files**: `src/Base/ModelManifest.php`, `src/Base/ModelManifestInterface.php`, `src/Base/Traits/HasModelExtending.php`, `src/Base/BaseModel.php`

## 2.1 Mục đích

Cho phép host app **thay thế bất kỳ model nào** của Lunar bằng class riêng mà không phải fork package. Đây là extension point quan trọng nhất của toàn bộ hệ thống.

## 2.2 API công khai (`ModelManifestInterface`)

```php
public function register(): void;                                    // discover toàn bộ src/Models
public function addDirectory(string $dir): void;                     // discover 1 thư mục bất kỳ
public function add(string $interfaceClass, string $modelClass): void;
public function replace(string $interfaceClass, string $modelClass): void;   // alias của add()
public function get(string $interfaceClass): ?string;
public function guessContractClass(string $modelClass): string;
```

Bổ sung (không nằm trong interface nhưng public):
```php
public function guessModelClass(string $modelContract): string;
public function findLunarModel(string|BaseModel $model): ?string;
public function isLunarModel(string|BaseModel $model): bool;
public function morphMap(): void;
public function getMorphMapKey($className): string;
```

## 2.3 `register()` — discovery

```php
$modelClasses = Discover::in(__DIR__.'/../Models')     // spatie/php-structure-discoverer
    ->classes()
    ->extending(BaseModel::class)
    ->get();

foreach ($modelClasses as $modelClass) {
    $interfaceClass = $this->guessContractClass($modelClass);
    $this->models[$interfaceClass] = $modelClass;
    $this->bindModel($interfaceClass, $modelClass);
}
```
(ModelManifest.php:24-37)

**Business rule**: discovery dựa trên **filesystem scan + reflection**, không dựa trên config. Nếu thêm model mới vào `src/Models` và nó extends `BaseModel`, nó tự động được đăng ký.

## 2.4 `guessContractClass()` — thuật toán

```
1. $shortName = reflection short name của $modelClass      // "ProductVariant"
2. $namespace = namespace của $modelClass                  // "Lunar\Models"
3. $lunarContract = first(interfaceNames) where
       str_contains("Lunar\\Models\\Contracts\\{$shortName}", $contract)
4. return $lunarContract ?: "{$namespace}\\Contracts\\$shortName"
```
(ModelManifest.php:123-137)

**Ví dụ**:
| Model | Interface tìm được |
|---|---|
| `Lunar\Models\Product` | `Lunar\Models\Contracts\Product` |
| `Lunar\Models\ProductVariant` | `Lunar\Models\Contracts\ProductVariant` |
| `App\Models\CustomProduct` (extends Lunar Product, implements `Lunar\Models\Contracts\Product`) | `Lunar\Models\Contracts\Product` (nhờ bước 3) |
| `App\Models\Foo` (không implement gì) | `App\Models\Contracts\Foo` (fallback — thường không tồn tại) |

**Điểm tinh tế**: bước 3 dùng `str_contains` với chuỗi kỳ vọng là **tiền tố**, nên interface `Lunar\Models\Contracts\Product` khớp với `Lunar\Models\Contracts\ProductVariant`? → **KHÔNG**, vì chuỗi kỳ vọng được build từ `$shortName` của chính model đang xét. Với `ProductVariant`, chuỗi kỳ vọng là `Lunar\Models\Contracts\ProductVariant`, và `str_contains($expected, $contract)` kiểm tra `$contract` có nằm trong `$expected` — nên `Lunar\Models\Contracts\Product` (nếu được implement) sẽ khớp trước `ProductVariant` nếu thứ tự interface names đặt nó trước. **Đây là edge case cần bảo toàn thứ tự interface khi rebuild.**

## 2.5 `bindModel()` — 3 việc

```php
protected function bindModel(string $interfaceClass, string $modelClass): void
{
    App::bind($interfaceClass, $modelClass);                    // (a) container
    Route::model($this->bindingName($modelClass), $modelClass); // (b) route model binding
    if (App::isBooted()) {                                      // (c) morph map
        Relation::morphMap([
            $this->getMorphMapKey($this->findLunarModel($modelClass) ?? $modelClass) => $modelClass,
        ]);
    }
}
```
(ModelManifest.php:100-114)

**(a)** `App::bind` → `app(Lunar\Models\Contracts\Product::class)` trả về instance mới của `Lunar\Models\Product` (hoặc class override).

**(b)** `bindingName()` = `Str::camel(shortName)` → `productVariant`, `cartLine`, `orderAddress`. Cho phép route `/products/{product}`.

**(c)** Điều kiện `App::isBooted()`: trong `register()` (provider register phase) Laravel **chưa booted**, nên nhánh này **không chạy** lúc đăng ký ban đầu. Morph map thật được đăng ký ở `boot()` qua `Facades\ModelManifest::morphMap()`.

**Morph map key**:
```php
$prefix = config('lunar.database.morph_prefix', null);   // default null
$key = Str::snake(class_basename($className));           // "product_variant"
return "{$prefix}{$key}";
```
→ Với `morph_prefix = 'lunar_'`: `lunar_product_variant`. Với default: `product_variant`.

## 2.6 `morphMap()` — đăng ký toàn cục

```php
$modelClasses = collect(Discover::in(__DIR__.'/../Models')->classes()->extending(BaseModel::class)->get())
    ->mapWithKeys(fn($class) => [$this->getMorphMapKey($class) => $class::modelClass()]);

Relation::morphMap($modelClasses->toArray());
```
(ModelManifest.php:174-188)

→ Key dùng **Lunar class gốc** (`Lunar\Models\Product` → `product`), value dùng **class đã override** (`$class::modelClass()`). Nhờ vậy DB luôn lưu morph alias `product`, không bao giờ lưu FQCN — và việc override model không làm hỏng dữ liệu morph cũ.

## 2.7 `modelClass()` — trái tim của cơ chế override

Trong `HasModelExtending` (traits/HasModelExtending.php:125-130):

```php
public static function modelClass(): string
{
    $contractClass = ModelManifest::guessContractClass(static::class);
    return ModelManifest::get($contractClass) ?? static::class;
}
```

**Giải thích**: gọi trên bất kỳ class nào trong cây kế thừa (kể cả class gốc `Lunar\Models\Product`), nó:
1. Suy ra contract của `static::class`
2. Tra manifest
3. Trả class đã đăng ký, hoặc fallback `static::class`

**Ví dụ**:
```php
// app đã gọi: ModelManifest::replace(Contracts\Product::class, App\Models\Product::class);
Lunar\Models\Product::modelClass();     // → App\Models\Product
App\Models\Product::modelClass();       // → App\Models\Product
Lunar\Models\ProductVariant::modelClass(); // → Lunar\Models\ProductVariant (không bị ảnh hưởng)
```

## 2.8 Precedence & override semantics

| Thao tác | Hành vi |
|---|---|
| `add(I, C)` | `$models[I] = C` — **ghi đè** entry cũ. Lần gọi cuối thắng. |
| `replace(I, C)` | Gọi `add()` — **giống hệt**, chỉ khác ngữ nghĩa tài liệu |
| `addDirectory($dir)` | Discover các class extends `BaseModel` trong `$dir`, ghi đè theo cùng quy tắc. Nuốt `DirectoryNotFoundException` và chỉ `Log::error()` |
| `register()` | Chạy **một lần** trong `register()` của provider. Nếu app gọi `add()` trước khi provider register → bị ghi đè bởi `register()`. **Thứ tự khuyến nghị**: gọi `ModelManifest::replace()` trong `boot()` của AppServiceProvider. |
| `get(I)` | `$models[I] ?? null` |

**Không có validate contract**: `add()` chỉ validate `is_subclass_of($modelClass, Model::class)`, **không** validate `$modelClass` có implement `$interfaceClass`. Nếu sai, lỗi chỉ xuất hiện lúc runtime (type error).

**Exception khi validate thất bại**:
```
InvalidArgumentException: Given [App\Foo] is not a subclass of [Illuminate\Database\Eloquent\Model].
```
(ModelManifest.php:93-98)

## 2.9 `HasModelExtending` — các method quan trọng

### `newModelQuery()` (HasModelExtending.php:16-34)
```php
$concreteClass = static::modelClass();
$parentClass = get_parent_class($concreteClass);

if ($parentClass == BaseModel::class || $this instanceof $concreteClass) {
    return parent::newModelQuery();
}

return $this->newEloquentBuilder($this->newBaseQueryBuilder())
    ->setModel(static::withoutEvents(fn() => $this->replicateInto($concreteClass)));
```
**Mục đích**: khi gọi `Lunar\Models\Product::query()` mà app đã override, builder phải trả về `App\Models\Product` instances. Nó "replicate" instance hiện tại sang class concrete (không fire event).

### `replicateInto($newClass)` (36-57)
Loại bỏ khỏi attributes: `getKeyName()`, `created_at`, `updated_at`, `uniqueIds()`, `laravel_through_key`. Sau đó `setRawAttributes()` + `setRelations()`.

### `getForeignKey()` (59-65)
```
parent là BaseModel  → parent::getForeignKey()          // "product_id"
ngược lại            → snake(parent basename).'_'.keyName  // "product_id" cho ProductVariant
```

### `getTable()` (67-82)
```
parent === BaseModel  → parent::getTable()
$this->table không rỗng → $this->table
ngược lại → resolveRootModelClass() rồi resolveBaseTableName()
```
`resolveRootModelClass()` đi ngược lên đến class con trực tiếp của `BaseModel`. `resolveBaseTableName()` đọc default property `table` của class đó, hoặc `newInstanceWithoutConstructor()->getTable()`.

→ **Hệ quả**: `App\Models\Product extends Lunar\Models\Product` tự động dùng bảng `lunar_products` mà không cần khai báo `$table`.

### `__callStatic()` (111-120)
```php
if (! static::isLunarInstance()) {
    return (new (static::modelClass()))->$method(...$parameters);
}
return (new static)->$method(...$parameters);
```
→ `Lunar\Models\Product::where(...)` khi đã override sẽ thực thi trên `App\Models\Product`.

### `morphName()` / `getMorphClass()` (135-151)
```php
morphName() = (new (static::modelClass()))->getMorphClass()
getMorphClass(): search morphMap for static::modelClass() hoặc bất kỳ class_parents nào
```

### `isLunarInstance()` (153-156)
`static::class == static::modelClass()` — true nếu không có override.

### `observe()` (158-171)
Nếu `! isLunarInstance()` → `new (static::modelClass())` rồi `registerObserver()`. Đảm bảo observer gắn đúng concrete class.

### `fireModelEvent()` (176-190)
```php
$result = parent::fireModelEvent($event, $halt);
$lunarClass = str_replace('Contracts\\', '', ModelManifest::guessContractClass(static::class));
// "Lunar\Models\Contracts\Product" → "Lunar\Models\Product"
if ($lunarClass == static::class) return $result;
return static::$dispatcher->{($halt ? 'until' : 'dispatch')}("eloquent.{$event}: ".$lunarClass, $this);
```
→ **Dual dispatch**: khi `App\Models\Product` fire `created`, Laravel dispatch `eloquent.created: App\Models\Product` VÀ Lunar dispatch thêm `eloquent.created: Lunar\Models\Product`. Nhờ vậy listener cũ đăng ký trên class gốc vẫn hoạt động sau khi override.

## 2.10 `BaseModel`

```php
abstract class BaseModel extends Model
{
    use HasModelExtending;

    public function __construct(array $attributes = [])
    {
        parent::__construct($attributes);
        $this->setTable(config('lunar.database.table_prefix').$this->getTable());   // "lunar_" + "products"
        if ($connection = config('lunar.database.connection')) {
            $this->setConnection($connection);
        }
    }

    public function resolveCollectionFromAttribute()  // đọc PHP attribute #[CollectedBy]
}
```
(BaseModel.php:9-44)

**Business rule cực quan trọng**: prefix bảng được **prepend trong constructor**, không phải trong `$table` property. Vì vậy:
- `$table` property của model = tên **không prefix** (`products`)
- `getTable()` sau khi construct = `lunar_products`
- Nếu gọi `getTable()` trước construct (ví dụ qua reflection default properties) sẽ ra `products` — đây chính là cách `resolveBaseTableName()` hoạt động để tránh prefix 2 lần.

## 2.11 Danh sách 41 model + contract (mapping mặc định)

| Contract | Model | Morph key (default) |
|---|---|---|
| `Contracts\Address` | `Address` | `address` |
| `Contracts\Asset` | `Asset` | `asset` |
| `Contracts\Attribute` | `Attribute` | `attribute` |
| `Contracts\AttributeGroup` | `AttributeGroup` | `attribute_group` |
| `Contracts\Brand` | `Brand` | `brand` |
| `Contracts\Cart` | `Cart` | `cart` |
| `Contracts\CartAddress` | `CartAddress` | `cart_address` |
| `Contracts\CartLine` | `CartLine` | `cart_line` |
| `Contracts\Channel` | `Channel` | `channel` |
| `Contracts\Collection` | `Collection` | `collection` |
| `Contracts\CollectionGroup` | `CollectionGroup` | `collection_group` |
| `Contracts\Country` | `Country` | `country` |
| `Contracts\Currency` | `Currency` | `currency` |
| `Contracts\Customer` | `Customer` | `customer` |
| `Contracts\CustomerGroup` | `CustomerGroup` | `customer_group` |
| `Contracts\Discount` | `Discount` | `discount` |
| `Contracts\DiscountCollection` | `DiscountCollection` | `discount_collection` |
| `Contracts\Discountable` | `Discountable` | `discountable` |
| `Contracts\Language` | `Language` | `language` |
| `Contracts\Order` | `Order` | `order` |
| `Contracts\OrderAddress` | `OrderAddress` | `order_address` |
| `Contracts\OrderLine` | `OrderLine` | `order_line` |
| `Contracts\Price` | `Price` | `price` |
| `Contracts\Product` | `Product` | `product` |
| `Contracts\ProductAssociation` | `ProductAssociation` | `product_association` |
| `Contracts\ProductOption` | `ProductOption` | `product_option` |
| `Contracts\ProductOptionValue` | `ProductOptionValue` | `product_option_value` |
| `Contracts\ProductType` | `ProductType` | `product_type` |
| `Contracts\ProductVariant` | `ProductVariant` | `product_variant` |
| `Contracts\State` | `State` | `state` |
| `Contracts\Tag` | `Tag` | `tag` |
| `Contracts\TaxClass` | `TaxClass` | `tax_class` |
| `Contracts\TaxRate` | `TaxRate` | `tax_rate` |
| `Contracts\TaxRateAmount` | `TaxRateAmount` | `tax_rate_amount` |
| `Contracts\TaxZone` | `TaxZone` | `tax_zone` |
| `Contracts\TaxZoneCountry` | `TaxZoneCountry` | `tax_zone_country` |
| `Contracts\TaxZoneCustomerGroup` | `TaxZoneCustomerGroup` | `tax_zone_customer_group` |
| `Contracts\TaxZonePostcode` | `TaxZonePostcode` | `tax_zone_postcode` |
| `Contracts\TaxZoneState` | `TaxZoneState` | `tax_zone_state` |
| `Contracts\Transaction` | `Transaction` | `transaction` |
| `Contracts\Url` | `Url` | `url` |
| `Contracts\UserPermission` | `UserPermission` | `user_permission` |

## 2.12 Flowchart — model resolution

Xem §22.1.

---

# 3. ATTRIBUTE MANIFEST & ATTRIBUTE TYPES

**Files**: `src/Base/AttributeManifest.php`, `src/Base/AttributeManifestInterface.php`, `src/Models/Attribute.php`, `src/Base/Casts/AsAttributeData.php`, `src/Base/Traits/HasAttributes.php`

## 3.1 `AttributeManifest`

### Base types (AttributeManifest.php:24-32)
```php
protected $baseTypes = [
    Product::class,
    ProductVariant::class,
    ModelsCollection::class,     // Lunar\Models\Collection
    Customer::class,
    Brand::class,
    CustomerGroup::class,
    // Order::class,             // ← bị comment out
];
```

### API
| Method | Hành vi |
|---|---|
| `__construct()` | `$this->types = collect(); $this->searchableAttributes = collect();` rồi `addType()` cho từng base type |
| `addType($type, $key = null)` | `$this->types->prepend($type, $key ?: Str::lower(class_basename($type)))` — **prepend** (không phải push) → type thêm sau nằm ĐẦU collection |
| `getTypes(): Collection` | Trả collection keyed by handle: `['product' => Product::class, 'productvariant' => ProductVariant::class, ...]` |
| `getType($key)` | `$this->types[$key] ?? null` |
| `getSearchableAttributes(string $attributeType): Collection` | Memoize theo `$attributeType`; nếu chưa có → `Attribute::whereAttributeType($t)->whereSearchable(true)->get()` |

### Key naming
`Str::lower(class_basename($type))` → `product`, `productvariant`, `collection`, `customer`, `brand`, `customergroup`.

> **BUG/EDGE CASE đáng chú ý**: key là `productvariant` (không có dấu `_`), nhưng `Attribute::$attribute_type` trong DB lưu **morph name** (`product_variant`). Vì vậy `getType('product_variant')` sẽ trả `null`. Xem §23.

### `getSearchableAttributes()` — memoization
```php
$attributes = $this->searchableAttributes->get($attributeType, null);
if ($attributes) return $attributes;              // ← note: empty Collection cũng falsy? Không — Collection rỗng là truthy object
$attributes = Attribute::whereAttributeType($attributeType)->whereSearchable(true)->get();
$this->searchableAttributes->put($attributeType, $attributes);
return $attributes;
```
(AttributeManifest.php:70-88)

Được dùng bởi `Search\ScoutIndexer::mapSearchableAttributes()` với `$model->getMorphClass()`.

## 3.2 Model `Attribute`

**Bảng**: `lunar_attributes`

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint PK | |
| `attribute_type` | string | morph name của model sở hữu (`product`, `product_variant`, `collection`, ...) |
| `attribute_group_id` | FK → `attribute_groups` | |
| `position` | int | thứ tự hiển thị |
| `name` | json | `AsCollection` cast — đa ngôn ngữ `{"en": "Name"}` |
| `description` | json | `AsCollection` cast |
| `handle` | string | key trong `attribute_data` |
| `section` | string nullable | nhóm UI (`main`, `details`, ...) |
| `type` | string | FQCN của FieldType, ví dụ `Lunar\FieldTypes\TranslatedText` |
| `required` | bool | |
| `default_value` | string nullable | |
| `configuration` | json | `AsCollection` cast — schema tuỳ field type |
| `system` | bool | attribute hệ thống, không xoá được qua UI |
| `searchable` | bool default **true** | index vào Scout |
| `filterable` | bool default **false** | |
| `validation_rules` | string nullable | chuỗi rule Laravel, ví dụ `max:255` |
| `created_at`/`updated_at` | timestamps | |

**Casts** (Attribute.php:75-79):
```php
'name'          => AsCollection::class,
'description'   => AsCollection::class,
'configuration' => AsCollection::class,
```

**Booted hook** (Attribute.php:42-52): khi `deleting`, xoá rows trong bảng `lunar_attributables` có `attribute_id` tương ứng (trong transaction thủ công).

**Scopes**: `scopeSystem($query, $type)` → `whereAttributeType($type)->whereSystem(true)`.

**Quan hệ**: `attributable(): MorphTo`, `attributeGroup(): BelongsTo`.

## 3.3 `HasAttributes` trait

```php
public function getAttributableClassnameAttribute()  { return self::class; }
public function getAttributableMorphMapAttribute()   { return self::morphName(); }

public function mappedAttributes(): HasMany
{
    return $this->hasMany(Attribute::modelClass(), 'attribute_type', 'attributable_morph_map');
}
```
(Traits/HasAttributes.php:8-32)

**Cơ chế**: `hasMany(Attribute, foreignKey: 'attribute_type', localKey: 'attributable_morph_map')`.
- `localKey = 'attributable_morph_map'` là **accessor** (`getAttributableMorphMapAttribute()`) trả `morphName()` (ví dụ `product_variant`).
- `foreignKey = 'attribute_type'` trong bảng `lunar_attributes`.

→ `$productVariant->mappedAttributes` = tất cả attribute definitions áp dụng cho product variant.

> **Lưu ý**: đây là quan hệ theo **string**, không phải theo FK. Nếu đổi `morph_prefix`, `attribute_type` trong DB phải đổi theo.

## 3.4 Attribute types (9 FieldTypes trong core)

Tất cả implement `Lunar\Base\FieldType`:
```php
interface FieldType {
    public function getValue();
    public function setValue($value);
    public function getConfig(): array;
}
```

### 3.4.1 `Text` (`src/FieldTypes/Text.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `string` (chấp nhận string, numeric, bool) |
| Constructor default | `''` |
| `setValue()` | Throw `FieldTypeException("Lunar\FieldTypes\Text value must be a string.")` nếu value truthy và không phải string/numeric/bool |
| `getValue()` | raw value |
| `__toString()` | `getValue() ?? ''` |
| `jsonSerialize()` | raw value |
| `getConfig()` | `['options' => ['richtext' => 'nullable', 'options' => ['nullable', Closure(json check)]]]` |

**Config schema** (dùng cho admin form): `richtext` (bool). `configuration` lưu `{"richtext": true|false}`.

### 3.4.2 `TranslatedText` (`src/FieldTypes/TranslatedText.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `Illuminate\Support\Collection<locale, Text>` |
| Constructor | `null` → `new Collection`; có value → `setValue()` |
| `setValue()` | Array → `collect()`. Nếu không phải Collection → throw `FieldTypeException("... value must be a collection.")`. Mỗi item: nếu string/numeric/bool → wrap `new Text($item)`; nếu object không phải `Text` → throw `FieldTypeException("... only supports Lunar\FieldTypes\Text field types.")` |
| `getValue()` | Collection |
| `jsonSerialize()` | Collection (→ JSON object `{"en": "..."}`) |
| `getConfig()` | giống `Text`: `richtext` + json validation |

**Serialization trong `attribute_data`**:
```json
{
  "name": {
    "field_type": "Lunar\\FieldTypes\\TranslatedText",
    "value": { "en": {"field_type": "Lunar\\FieldTypes\\Text", "value": "Shoe"}, "fr": {...} }
  }
}
```
> **Chú ý**: `TranslatedText::getValue()` trả `Collection<Text>` — nên khi JSON-encode qua `getValue()`, mỗi phần tử `Text` tự serialize thành string qua `jsonSerialize()`. Nhưng khi `AsAttributeData::set()` gọi `$item->getValue()`, nó trả **Collection of Text objects**, và `json_encode` sẽ gọi `jsonSerialize()` của `Text` → ra string. Kết quả cuối là `{"en": "Shoe", "fr": "Chaussure"}` — **KHÔNG** có nested `field_type`. Xem §23 để biết chi tiết.

### 3.4.3 `Number` (`src/FieldTypes/Number.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `int` hoặc `float` |
| Constructor default | `0` |
| `setValue()` | Throw `FieldTypeException("... value must be numeric.")` nếu value không blank và `!is_numeric`. Blank → `0`. Nếu `floor($value) == $value` → `(int)`, ngược lại `(float)` |
| `getConfig()` | `['options' => ['min' => 'numeric|min:1', 'max' => 'numeric']]` |

### 3.4.4 `Toggle` (`src/FieldTypes/Toggle.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `bool` (thực tế lưu bất kỳ truthy) |
| Constructor default | `false` |
| `setValue()` | Throw `FieldTypeException("... value must be a string or boolean.")` nếu value truthy và là array. Cuối cùng `$this->value = $value ?: false` |
| `__toString()` | `(int) ($this->getValue() ?? false)` → `"1"` hoặc `"0"` |
| `getConfig()` | `[]` — không có config |

### 3.4.5 `Dropdown` (`src/FieldTypes/Dropdown.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `string|int` |
| Constructor default | `''` |
| `setValue()` | Throw `FieldTypeException("... value must be a string.")` nếu value truthy và `!is_string` |
| `getConfig()` | `['options' => ['lookups' => 'array', 'lookups.*.label' => 'string|required', 'lookups.*.value' => 'nullable|string']]` |

**Config schema thực tế** (admin lưu):
```json
{ "lookups": [ {"label": "Red", "value": "red"}, {"label": "Blue", "value": "blue"} ] }
```

### 3.4.6 `ListField` (`src/FieldTypes/ListField.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `array` (lưu dưới dạng JSON string trong property nội bộ) |
| Constructor default | `[]` |
| `setValue()` | Throw `FieldTypeException("... value must be an array.")` nếu `!is_array`. Lưu `json_encode($value)` |
| `getValue()` | `json_decode($this->value ?? '[]')` — trả **object/array** (không assoc) |
| `toArray()` | `Arr::wrap((array) json_decode($this->value ?? '[]', associative: true))` — cho Filament 4 |
| `getConfig()` | `['options' => ['max_items' => 'numeric|nullable']]` |
| Implements | `Arrayable`, `FieldType`, `JsonSerializable` |

> **CẢNH BÁO rebuild**: `getValue()` trả `json_decode()` **không assoc** → array of `stdClass` nếu phần tử là object, array of scalar nếu là scalar. `toArray()` trả assoc. Hai method không đối xứng.

### 3.4.7 `File` (`src/FieldTypes/File.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `string|array|null` (path hoặc list path) |
| Constructor default | `null` |
| `setValue()` | `blank($value)` → `null` |
| `getValue()` | raw |
| `__toString()` | Array → `implode(', ', ...)`; ngược lại `getValue() ?? ''` |
| `getConfig()` | `['options' => ['file_types' => 'array', 'multiple' => 'boolean', 'max_files' => 'numeric', 'min_files' => 'numeric', 'disk' => 'string', 'directory' => 'string']]` |

### 3.4.8 `YouTube` (`src/FieldTypes/YouTube.php`)

| Khía cạnh | Chi tiết |
|---|---|
| Value type | `string` (video ID hoặc URL) |
| Constructor default | `''` |
| `setValue()` | Throw nếu value truthy và không phải string/numeric/bool |
| `getConfig()` | `[]` |
| `__toString()` | `getValue()` |

### 3.4.9 `Vimeo` (`src/FieldTypes/Vimeo.php`)

Giống hệt `YouTube` (cùng logic, cùng config `[]`).

> **QUAN TRỌNG**: `Vimeo` **KHÔNG** có trong danh sách mặc định của `FieldTypeManifest` (xem §4). Nó tồn tại trong code nhưng phải được đăng ký thủ công. Xem §23.

## 3.5 `AsAttributeData` cast — định dạng JSON chính xác

**File**: `src/Base/Casts/AsAttributeData.php`

### Định dạng lưu trong DB (`attribute_data` column, json/jsonb)

```json
{
  "<handle>": {
    "field_type": "Lunar\\FieldTypes\\TranslatedText",
    "value": <giá trị đã qua getValue()>
  },
  "<handle2>": {
    "field_type": "Lunar\\FieldTypes\\Text",
    "value": "Hello"
  }
}
```

### `set($model, $key, $value, $attributes)` (AsAttributeData.php:45-57)
```php
$data = [];
foreach ($value ?? [] as $handle => $item) {
    $data[$handle] = [
        'field_type' => get_class($item),
        'value'      => $item->getValue(),
    ];
}
return [$key => json_encode($data)];
```
→ **Không** validate `$item` là `FieldType` khi set. Nếu truyền object không phải FieldType, `getValue()` sẽ lỗi hoặc lưu rác.

### `get($model, $key, $value, $attributes)` (22-43)
```php
if (! isset($attributes[$key])) return null;
$data = json_decode($attributes[$key], true);
$returnData = new Collection;
foreach ($data as $key => $item) {
    if (! class_exists($item['field_type'])) continue;                        // (1) bỏ qua im lặng
    if (! in_array(FieldType::class, class_implements($item['field_type']))) {
        throw new FieldTypeException('This field type is not supported.');    // (2)
    }
    $returnData->put($key, new $item['field_type']($item['value']));          // (3)
}
return $returnData;
```

**Business rules**:
1. Field type class không tồn tại (ví dụ sau khi xoá package) → **bỏ qua im lặng**, key đó không có trong Collection. Không throw.
2. Class tồn tại nhưng không implement `FieldType` → **throw `FieldTypeException`** với message cứng `'This field type is not supported.'` (không dùng translation).
3. Value được pass thẳng vào constructor của FieldType. Vì vậy **constructor phải chấp nhận raw value** — đây là lý do mọi FieldType có `__construct($value = default)` gọi `setValue()`.
4. Trả `Illuminate\Support\Collection` keyed by handle, **không bao giờ null** nếu column tồn tại (có thể là Collection rỗng).

**Edge case**: `isset($attributes[$key])` — nếu column là `null` trong DB, `isset` trả `false` → trả `null`. Nếu column là `'null'` (JSON null string), `json_decode` trả `null` → `foreach (null)` → warning/TypeError.

## 3.6 Flowchart — attribute cast

Xem §22.2.

---

# 4. FIELD TYPE MANIFEST & ADMIN FIELD TYPES

## 4.1 `FieldTypeManifest` (core)

**File**: `src/Base/FieldTypeManifest.php`

### Danh sách mặc định (FieldTypeManifest.php:26-38)
```php
$this->fieldTypes = collect([
    Dropdown::class,        // Lunar\FieldTypes\Dropdown
    ListField::class,       // Lunar\FieldTypes\ListField
    Number::class,          // Lunar\FieldTypes\Number
    Text::class,            // Lunar\FieldTypes\Text
    Toggle::class,          // Lunar\FieldTypes\Toggle
    TranslatedText::class,  // Lunar\FieldTypes\TranslatedText
    YouTube::class,         // Lunar\FieldTypes\YouTube
    File::class,            // Lunar\FieldTypes\File
]);
```
**8 loại** — `Vimeo` KHÔNG có mặt.

### `add($classname)` (FieldTypeManifest.php:46-57)
```php
if (! class_exists($classname))       throw new FieldTypeMissingException($classname);
if (! (app()->make($classname) instanceof FieldType))
                                      throw new InvalidFieldTypeException($classname);
$this->fieldTypes->push($classname);
```
- `app()->make($classname)` → **phải resolve được không cần tham số**. FieldType có constructor optional nên OK.
- `push` → **append** (khác `AttributeManifest::addType` dùng `prepend`).

### `getTypes()` (64-67)
```php
return $this->fieldTypes->map(fn($type) => app()->make($type));
```
→ Trả **instances**, không phải class names. Mỗi lần gọi tạo instance mới.

### Exceptions
| Exception | Message (lang key) |
|---|---|
| `Lunar\Exceptions\FieldTypes\FieldTypeMissingException` | `lunar::exceptions.fieldtype_missing` → `FieldType ":class" does not exist` |
| `Lunar\Exceptions\FieldTypes\InvalidFieldTypeException` | `lunar::exceptions.invalid_fieldtype` → `Class ":class" does not implement the FieldType interface.` |

## 4.2 Admin Field Types (packages/admin — KHÔNG thuộc core nhưng là phần của contract)

> Đây là điểm dễ nhầm: **core** có `Lunar\Base\FieldType` (data type, `getConfig()` trả validation rules). **Admin** có `Lunar\Admin\Support\FieldTypes\BaseFieldType` (UI type, `getConfigurationFields()` trả Filament components). Hai hệ thống **song song**, map 1-1 theo tên class ngắn.

### `Lunar\Admin\Support\FieldTypes\BaseFieldType` (abstract)

```php
abstract class BaseFieldType
{
    protected static string $synthesizer = TextSynth::class;
    public static function mutateConfigurationForForm(array $configuration): array { return $configuration; }
    public static function getConfigurationFields(): array { return []; }
    public static function canHaveDefaultValue(): bool { return false; }
    public static function getDefaultValueValidationRules(array $configuration): array { return []; }
    abstract public static function getFilamentComponent(Attribute $attribute): Component;
    public static function synthesize() { Livewire::propertySynthesizer(static::$synthesizer); }
}
```

### Bảng mapping: core FieldType ↔ admin FieldType ↔ synthesizer ↔ `getConfigurationFields()`

| Core `Lunar\FieldTypes\*` | Admin `Lunar\Admin\Support\FieldTypes\*` | Synthesizer | `canHaveDefaultValue` | `getConfigurationFields()` trả về |
|---|---|---|---|---|
| `Text` | `TextField` | `TextSynth` | **true** | `[Toggle::make('richtext')]` |
| `TranslatedText` | `TranslatedText` (extends `TextField`) | `TextSynth` | true (kế thừa) | `TextField::getConfigurationFields()` = `[Toggle::make('richtext')]` |
| `Number` | `Number` | `NumberSynth` | **true** | `[Grid::make(2)->schema([TextInput::make('min')->numeric(), TextInput::make('max')->numeric()])]` |
| `Dropdown` | `Dropdown` | `DropdownSynth` | **true** | `[KeyValue::make('lookups')->keyLabel(...)->valueLabel(...)]` |
| `ListField` | `ListField` | `ListSynth` | false | `[]` (kế thừa base) |
| `Toggle` | `Toggle` | (admin Toggle) | false | `[]` |
| `File` | `File` | `FileSynth` | false | `[TagsInput::make('file_types'), Toggle::make('multiple'), TextInput::make('min_files'), TextInput::make('max_files'), Select::make('disk'), TextInput::make('directory')]` |
| `YouTube` | (admin YouTube) | — | false | `[]` |
| `Vimeo` | (admin Vimeo) | — | false | `[]` |

### `getConfigurationFields()` — cơ chế dispatch

`Lunar\Admin\Support\Forms\AttributeData::getConfigurationFields(?string $type = null): array` (admin/.../Forms/AttributeData.php:140-145):
```php
$fieldType = $type ? AttributeData::getFieldType($type) : null;
return $fieldType ? $fieldType::getConfigurationFields() : [];
```
→ Resolve admin field type từ **FQCN core field type** (`$attribute->type`), rồi gọi static method.

**Vì vậy**: khi rebuild, cần một registry map `core field type FQCN → admin field type class`, và mỗi admin field type cung cấp:
- `getConfigurationFields()` — schema config (form components)
- `getFilamentComponent(Attribute)` — component render giá trị
- `getDefaultValueValidationRules(array $configuration)` — rule cho `default_value`
- `mutateConfigurationForForm(array $configuration)` — chuẩn hoá config cũ → mới
- `canHaveDefaultValue()` — có cho phép `default_value` không

### `Dropdown` admin — chi tiết chuẩn hoá config

`mutateConfigurationForForm()` (admin Dropdown.php:36-62) chấp nhận **2 format**:
```php
// Format cũ (map label => value):
["Red" => "red", "Blue" => "blue"]
// Format mới (list of objects):
[["label" => "Red", "value" => "red"], ["label" => "Blue", "value" => "blue"]]
```
Chuẩn hoá về format map `label => value`. `getFilamentComponent()` đọc `$attribute->configuration->get('lookups')` và build `Select::options()` từ `lookup['value'] => lookup['label'] ?? lookup['value']`.

`getDefaultValueValidationRules()` → `[Rule::in(array_values($lookups))]`.

### `File` admin — `getFilamentComponent`

Đọc `configuration`: `file_types` (array), `multiple` (bool), `min_files`, `max_files`, `disk`, `directory`. Áp dụng tuần tự lên `FileUpload`:
```
acceptedFileTypes($file_types) nếu non-blank array
multiple()                     nếu $multiple
minFiles($min_files)           nếu truthy
maxFiles($max_files)           nếu truthy
disk($disk)                    nếu truthy
directory($directory)          nếu truthy
rules($attribute->validation_rules)  nếu filled
required((bool)$attribute->required)
helperText($attribute->translate('description'))
```

`getConfigurationFields()` — `disk` options lấy từ `array_keys(config('filesystems.disks', []))`.

### `Number` admin
`getFilamentComponent` → `TextInput::numeric()` + `minValue((int)$config['min'])` nếu truthy + `maxValue((int)$config['max'])` nếu truthy.

### `Text` admin
`richtext = true` → `RichEditor`, ngược lại `TextInput`. Cả hai đều áp `rules($attribute->validation_rules)`, `required()`, `helperText($attribute->translate('description'))`.

### `ListField` admin
`KeyValue::make($handle)->reorderable()->dehydrateStateUsing(fn($state) => $state)`.

## 4.3 Sequence — đăng ký field type

Xem §21.5 (không có sequence riêng; nằm trong boot).

---

# 5. SHIPPING MANIFEST & MODIFIERS

**Files**: `src/Base/ShippingManifest.php`, `src/Base/ShippingManifestInterface.php`, `src/Base/ShippingModifiers.php`, `src/Base/ShippingModifier.php`, `src/DataTypes/ShippingOption.php`

## 5.1 `ShippingManifest`

### State
```php
public Collection $options;              // keyed by index, không phải identifier
public ?Closure $getOptionUsing = null;
protected bool $resolving = false;       // re-entrancy guard
```

### `addOption(ShippingOption $option): self` (ShippingManifest.php:36-48)
```php
$exists = $this->options->first(fn($opt) => $opt->getIdentifier() == $option->getIdentifier());
if (! $exists) $this->options->push($option);
return $this;
```
**Business rule**: dedupe theo `identifier`. **Option đầu tiên thắng** — option thêm sau với cùng identifier bị bỏ qua **im lặng**.

### `addOptions(Collection $options): self` (53-58)
```php
$this->options = $this->options->merge($options);
```
**KHÔNG dedupe**. Nếu merge 2 collection có cùng identifier → cả 2 tồn tại. Khác biệt hành vi so với `addOption`.

### `clearOptions(): self` (63-68)
`$this->options = collect();`

### `getOptionUsing(Closure $closure): self` (73-78)
Đăng ký closure override cho `getOption()`. Signature closure: `fn(Cart $cart, string $identifier): ?ShippingOption`.

### `getOptions(Cart $cart): Collection` (83-105)
```php
if ($this->resolving) return $this->options;     // ← re-entrancy guard
$this->resolving = true;
try {
    app(Pipeline::class)->send($cart)
        ->through(app(ShippingModifiers::class)->getModifiers()->toArray())
        ->thenReturn();
} finally {
    $this->resolving = false;
}
return $this->options;
```

**Business rule quan trọng**: `getOptions()` chạy **pipeline của shipping modifiers**, không đọc từ DB. Modifiers tự gọi `ShippingManifest::addOption()` để đăng ký option.

**Re-entrancy guard** (`$resolving`): nếu một modifier gọi `$cart->calculate()` (mà `calculate()` chạy `ApplyShipping` → `getShippingOption()` → `getOption()` → `getOptions()`), guard trả về `$this->options` hiện tại thay vì đệ quy vô hạn. Đây là fix cho infinite loop.

### `getOption(Cart $cart, string $identifier): ?ShippingOption` (110-123)
```php
if (filled($this->getOptionUsing)) {
    $shippingOption = ($this->getOptionUsing)($cart, $identifier);
    if ($shippingOption) return $shippingOption;
}
return $this->getOptions($cart)->where('identifier', $identifier)->first();
```
→ Closure override được ưu tiên. Nếu closure trả null → fallback về manifest.

### `getShippingOption(Cart $cart): ?ShippingOption` (128-136)
```php
if (! $cart->shippingAddress?->shipping_option) return null;
return ShippingManifest::getOption($cart, $cart->shippingAddress->shipping_option);
```
→ Option đang chọn được lưu ở **`cart_addresses.shipping_option`** (string identifier), không phải FK.

## 5.2 `ShippingOption` — contract Purchasable

**File**: `src/DataTypes/ShippingOption.php`

### Constructor (promoted properties)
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
)
```

| Property | Ý nghĩa |
|---|---|
| `name` | Tên hiển thị ("Standard Delivery") |
| `description` | Mô tả |
| `identifier` | **Khoá duy nhất** — lưu vào `cart_addresses.shipping_option` |
| `price` | `DataTypes\Price` (int minor units) |
| `taxClass` | `Models\TaxClass` — dùng để tính thuế |
| `taxReference` | Mã tham chiếu thuế |
| `option` | Nhãn phụ (ví dụ "Next Day") |
| `collect` | `true` = click-and-collect → **không cần shipping address** khi tạo order |
| `meta` | Dữ liệu tuỳ ý, được copy vào `order_lines.meta` |

### Purchasable implementation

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
| `canBeFulfilledAtQuantity(int $q)` | `true` |
| `getTotalInventory()` | `1` |
| `isPurchasable()` | `true` |

## 5.3 `ShippingModifiers`

```php
class ShippingModifiers
{
    protected Collection $modifiers;
    public function __construct() { $this->modifiers = collect(); }
    public function getModifiers() { return $this->modifiers; }
    public function add($modifier) { $this->modifiers->push($modifier); }
    public function remove($modifier) { $this->modifiers = $this->modifiers->reject(fn($v) => $v == $modifier); }
}
```
(ShippingModifiers.php:7-53)

- `add()` nhận **class string** (không phải instance) — pipeline sẽ `app()->make()` nó.
- `remove()` dùng `==` (loose comparison) trên **giá trị** — với class string thì so sánh string.
- Không có thứ tự ưu tiên; thứ tự = thứ tự `add()`.

**Đăng ký điển hình** (trong `AppServiceProvider::boot()`):
```php
app(ShippingModifiers::class)->add(MyShippingModifier::class);
```

## 5.4 `ShippingModifier` (abstract)

```php
abstract class ShippingModifier
{
    public function handle(Cart $cart, Closure $next)
    {
        //
    }
}
```
(ShippingModifier.php:8-19)

> **BUG NGHIÊM TRỌNG cần bảo toàn hoặc fix có chủ đích**: default implementation **KHÔNG gọi `$next($cart)`** và trả `void`. Nếu một subclass không override `handle()`, pipeline sẽ dừng và `thenReturn()` trả `null`. Mọi modifier thực tế **phải** override và `return $next($cart);`. Xem §23.

## 5.5 Luồng `getOptions()` — sequence

Xem §21.4.

---

# 6. PIPELINES

## 6.1 Contract chung

Mọi pipeline stage trong Lunar dùng `Illuminate\Pipeline\Pipeline` (Laravel), với contract:

```php
public function handle($passable, Closure $next): mixed
{
    // ... mutate $passable ...
    return $next($passable);   // BẮT BUỘC
}
```

- `$passable` là object được truyền qua `->send($x)`.
- `$next` là `Closure($passable): mixed`.
- Stage **phải** trả về kết quả của `$next()` (hoặc giá trị cuối nếu là terminal).
- `->thenReturn()` trả về passable sau stage cuối; `->then(fn($p) => ...)` cho phép transform cuối.

## 6.2 Bảng tổng hợp 6 pipeline

| Pipeline | Config key | Mặc định | Passable | Terminal |
|---|---|---|---|---|
| **Cart** | `lunar.cart.pipelines.cart` | 6 stage | `Models\Cart` | `thenReturn()` |
| **Cart line** | `lunar.cart.pipelines.cart_lines` | 1 stage | `Models\CartLine` | `thenReturn(fn)` có cache |
| **Order creation** | `lunar.orders.pipelines.creation` | 6 stage | `Models\Order` | `thenReturn()` |
| **Pricing** | `lunar.pricing.pipelines` | **rỗng** | `Managers\PricingManager` | `then(fn($pm) => $pm->pricing)` |
| **Cart prune** | `lunar.cart.prune_tables.pipelines` | 3 stage | `Eloquent\Builder` | `then(fn($q) => chunk...)` |
| **Shipping** | `ShippingModifiers::getModifiers()` | rỗng | `Models\Cart` | `thenReturn()` |

## 6.3 Cart pipeline — chi tiết từng stage

**Trigger**: `Cart::calculate(bool $force = false)` (Models/Cart.php:375-392)

```php
public function calculate(bool $force = false): Cart
{
    if (! $force && $this->isCalculated()) return $this;   // short-circuit
    $cart = app(Pipeline::class)->send($this)
        ->through(config('lunar.cart.pipelines.cart', [Calculate::class]))
        ->thenReturn();
    return $cart->cacheProperties();
}

public function isCalculated(): bool
{
    return ! blank($this->total) && $this->lines->every(fn(CartLine $l) => ! blank($l->total));
}
```

**Short-circuit rule**: nếu `$cart->total` đã có VÀ mọi line đã có `total` → **không tính lại**. Đây là lý do `recalculate()` tồn tại (`calculate(force: true)`).

### Stage 1 — `CalculateLines` (`src/Pipelines/Cart/CalculateLines.php`)

```
foreach ($cart->lines as $line):
    $cartLine = Pipeline::send($line)
        ->through(config('lunar.cart.pipelines.cart_lines', []))
        ->thenReturn(function ($cartLine) {
            $cartLine->cacheProperties();
            return $cartLine;
        });

    $unitPrice = $cartLine->unitPrice->unitDecimal(false) * $cart->currency->factor;
    $subTotal  = (int) round($unitPrice * $cartLine->quantity, $cart->currency->decimal_places);

    $cartLine->subTotal            = new Price($subTotal, $cart->currency, 1);
    $cartLine->taxAmount           = new Price(0, $cart->currency, 1);
    $cartLine->total               = new Price($subTotal, $cart->currency, 1);
    $cartLine->subTotalDiscounted  = new Price($subTotal, $cart->currency, 1);
    $cartLine->discountTotal       = new Price(0, $cart->currency, 1);
return $next($cart);
```

**Công thức**:
```
unitPriceDecimal = unitPrice.value / currency.factor / unitQty   (không round)
subTotal         = round(unitPriceDecimal * currency.factor * quantity, currency.decimal_places)
```

> **Lưu ý**: `unitDecimal(false)` không round, rồi nhân lại `factor` — tức là gần như `unitPrice.value / unitQty`, nhưng qua float. Với `unitQty > 1` (ví dụ bán theo lốc 6), `subTotal = round(price/6 * qty)`.

### Stage 2 — `ApplyShipping` (`src/Pipelines/Cart/ApplyShipping.php`)

```
$shippingBreakdown = new ShippingBreakdown;
$shippingOption = $cart->shippingOptionOverride ?: ShippingManifest::getShippingOption($cart);

if ($shippingOption):
    $shippingBreakdown->items->put(
        $shippingOption->getIdentifier(),
        new ShippingBreakdownItem(
            name: $shippingOption->getName(),
            identifier: $shippingOption->getIdentifier(),
            price: $shippingOption->price,
        )
    );
    if ($cart->shippingAddress && ! $cart->shippingBreakdown):
        $cart->shippingAddress->shippingTotal    = new Price($shippingOption->price->value, $cart->currency, 1);
        $cart->shippingAddress->shippingSubTotal = new Price($shippingOption->price->value, $cart->currency, 1);
    endif;
endif;

$cart->shippingBreakdown = $shippingBreakdown;
return $next($cart);
```

**Business rules**:
- `shippingOptionOverride` (property runtime, không persist) **thắng** `ShippingManifest::getShippingOption()`.
- `items` keyed by **identifier** (khác `getOptions()` keyed by index).
- Chỉ set `shippingAddress->shippingTotal/SubTotal` khi `$cart->shippingBreakdown` **chưa có** (tức lần tính đầu tiên trong request).
- Nếu không có shipping option → `shippingBreakdown` là object rỗng, `items` = empty Collection.

### Stage 3 — `CalculateShippingSubTotal` (`src/Pipelines/Cart/CalculateShippingSubTotal.php`)

```php
$cart->shippingSubTotal = new Price(
    $cart->shippingBreakdown?->items->sum('price.value') ?? 0,
    $cart->currency,
    1,
);
return $next($cart);
```
Tách riêng khỏi `ApplyShipping` để pipeline stage chèn giữa 2 stage có thể mutate `shippingBreakdown` và subtotal tự tính lại.

### Stage 4 — `ApplyDiscounts` (`src/Pipelines/Cart/ApplyDiscounts.php`)

```php
$cart->discounts = collect([]);
$cart->discountBreakdown = collect([]);
Discounts::apply($cart);
return $next($cart);
```
**Reset trước khi apply** — quan trọng vì `DiscountManager` là singleton và `$cart->discounts` có thể còn dữ liệu từ lần tính trước.

`Discounts::apply()` (Managers/DiscountManager.php:226-248):
```
$key = implode('|', [cart.id, coupon_code, customer_id, sorted("type:id" của lines)]);
if ($this->discounts === null || $this->discountsKey !== $key):
    $this->discounts = $this->getDiscounts($cart);
    $this->discountsKey = $key;
foreach ($this->discounts as $discount):
    $cart = $discount->getType()->apply($cart);
    $wasApplied = $cart->discounts?->contains(fn($a) => $a->discount->is($discount));
    if ($wasApplied && $discount->stop) break;
```

`getDiscounts()` filter chain:
```
Discount::active()
  ->usable($cart->consumedDiscountIds() ?? [])
  ->channel($this->channels)              // default = Channel::getDefault()
  ->customerGroup($this->customerGroups)  // default = CustomerGroup::getDefault()
  ->with(['discountables'])
  ->when($cart, fn => products|productVariants|collections|brands match)
  ->when($cart->coupon_code,
        fn => where(coupon = code OR coupon IS NULL OR coupon = ''),
        fn => where(coupon IS NULL OR coupon = ''))
  ->orderBy('priority', 'desc')
  ->orderBy('id')
```
**Chi tiết đầy đủ về discount engine** thuộc domain khác (`02-discounts.md`), nhưng contract ở đây là: `ApplyDiscounts` chỉ reset + delegate.

### Stage 5 — `CalculateTax` (`src/Pipelines/Cart/CalculateTax.php`)

Phức tạp nhất. Chi tiết:

```
$taxBreakDownAmounts = collect();

// (A) Per cart line
foreach ($cart->lines as $cartLine):
    $subTotal = $cartLine->subTotal?->value;
    $unitQuantity = $cartLine->purchasable->getUnitQuantity();
    if (! is_null($cartLine->subTotalDiscounted?->value)):
        $subTotal = $cartLine->subTotalDiscounted?->value;      // ưu tiên giá đã giảm
    endif;

    $taxBreakDownResult = Taxes::setShippingAddress($cart->shippingAddress)
        ->setBillingAddress($cart->billingAddress)
        ->setCurrency($cart->currency)
        ->setPurchasable($cartLine->purchasable)
        ->setCartLine($cartLine)
        ->setTaxZone($cart->taxZone)                             // override nếu có
        ->getBreakdown($subTotal);

    $taxBreakDownAmounts = $taxBreakDownAmounts->merge($taxBreakDownResult->amounts);
    $taxTotal = $taxBreakDownResult->amounts->sum('price.value');

    $cartLine->taxBreakdown = $taxBreakDownResult;
    $cart->taxTotal         = new Price($taxTotal, $cart->currency, 1);       // ← bị ghi đè mỗi vòng!
    $cartLine->taxAmount    = new Price($taxTotal, $cart->currency, $unitQuantity);

    if (prices_inc_tax()):
        $cartLine->total = new Price($subTotal, $cart->currency, $unitQuantity);
    else:
        $cartLine->total = new Price($subTotal + $taxTotal, $cart->currency, $unitQuantity);
    endif;

// (B) Aggregate
$taxBreakDown = new TaxBreakdown($taxBreakDownAmounts);
$taxTotal = $cart->lines->sum('taxAmount.value');
$taxBreakDownAmounts = $taxBreakDown->amounts->filter()->flatten();

// (C) Shipping tax
$shippingOption = $cart->shippingOptionOverride ?: ShippingManifest::getShippingOption($cart);
if ($shippingOption):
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
    if (! prices_inc_tax()) $shippingTotal += $shippingTaxTotal?->value;
    $shippingTotal = new Price($shippingTotal, $cart->currency, 1);
    $cart->shippingTotal = $shippingTotal;

    if ($cart->shippingAddress && ! $cart->shippingOptionOverride):
        $cart->shippingAddress->taxBreakdown     = $shippingTax;
        $cart->shippingAddress->shippingTaxTotal = $shippingTaxTotal;
        $cart->shippingAddress->shippingTotal    = $shippingTotal;
    endif;

// (D) Final
$cart->taxTotal = new Price($taxTotal, $cart->currency, 1);
$cart->taxBreakdown = new TaxBreakdown(
    $taxBreakDownAmounts->groupBy('identifier')->map(fn($amounts) =>
        new TaxBreakdownAmount(
            price: new Price($amounts->sum('price.value'), $cart->currency, 1),
            percentage: $amounts->first()->percentage,
            description: $amounts->first()->description,
            identifier: $amounts->first()->identifier
        )
    )
);
return $next($cart);
```

**Business rules rút ra**:
1. `subTotalDiscounted` **luôn** được ưu tiên nếu non-null (kể cả `0`).
2. `cartLine->taxAmount` có `unitQty = purchasable->getUnitQuantity()` — nên `taxAmount->value` là **tổng thuế cho line**, không phải per-unit. `unitDecimal()` chia lại.
3. `cart->taxTotal` bị **ghi đè** trong vòng lặp (line cuối thắng) — nhưng sau đó được tính lại ở (B)/(D). Đây là dead code về mặt logic.
4. `taxBreakdown` được **group by `identifier`** và cộng dồn — nên nhiều line cùng tax class → 1 entry.
5. `prices_inc_tax()` quyết định `line.total` và `shippingTotal` có cộng thuế hay không.
6. `cart->shippingAddress->taxBreakdown` chỉ set khi **không** dùng `shippingOptionOverride` (vì override không persist vào address).

### Stage 6 — `Calculate` (`src/Pipelines/Cart/Calculate.php`)

```php
$discountTotal      = $cart->lines->sum('discountTotal.value');
$subTotal           = $cart->lines->sum('subTotal.value');
$total              = $cart->lines->sum('total.value') + $cart->shippingTotal?->value;
$subTotalDiscounted = $cart->lines->sum(fn($line) =>
    $line->subTotalDiscounted ? $line->subTotalDiscounted->value : $line->subTotal->value);

$cart->subTotal           = new Price($subTotal, $cart->currency, 1);
$cart->subTotalDiscounted = new Price($subTotalDiscounted, $cart->currency, 1);
$cart->discountTotal      = new Price($discountTotal, $cart->currency, 1);
$cart->total              = new Price($total, $cart->currency, 1);
return $next($cart);
```

**Công thức tổng**:
```
cart.subTotal           = Σ line.subTotal.value
cart.subTotalDiscounted = Σ (line.subTotalDiscounted ?? line.subTotal).value
cart.discountTotal      = Σ line.discountTotal.value
cart.total              = Σ line.total.value + cart.shippingTotal.value
```

## 6.4 Cart line pipeline — `GetUnitPrice`

**File**: `src/Pipelines/CartLine/GetUnitPrice.php`

```php
$purchasable = $cartLine->purchasable;
$cart = $cartLine->cart;

if ($customer = $cart->customer):
    $customerGroups = $customer->customerGroups;
else:
    $customerGroups = $cart->user?->customers->pluck('customerGroups')->flatten();
endif;

$currency = Blink::once('currency_'.$cart->currency_id, fn() => $cart->currency);

$priceResponse = Pricing::currency($currency)
    ->qty($cartLine->quantity)
    ->currency($cart->currency)          // ← gọi 2 lần, lần sau thắng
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

**Business rules**:
- Customer groups ưu tiên: `cart.customer.customerGroups` → `cart.user.customers.*.customerGroups` (flatten) → `PricingManager` default (`CustomerGroup::getDefault()`).
- `Blink::once('currency_'.$cart->currency_id, ...)` — cache `Currency` model trong request theo ID.
- `unitPriceInclTax` dùng `Price::priceIncTax($taxZone)` (method trên `Models\Price`, không phải `DataTypes\Price`).

## 6.5 Order creation pipeline — chi tiết

**Trigger**: `Actions\Carts\CreateOrder::execute()` (domain khác), chạy trong `DB::transaction`.

### Stage 1 — `FillOrderFromCart` (`src/Pipelines/Order/Creation/FillOrderFromCart.php`)

```php
$cart = $order->cart->calculate();

$order->fill([
    'user_id'               => $cart->user_id,
    'customer_id'           => $cart->customer_id,
    'channel_id'            => $cart->channel_id,
    'status'                => config('lunar.orders.draft_status'),   // 'awaiting-payment'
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

$order->update(['reference' => app(GenerateOrderReference::class)->execute($order)]);
return $next($order);
```

**Business rules**:
- `status` = `config('lunar.orders.draft_status')` = `'awaiting-payment'` (default).
- `reference` set **sau** khi `save()` (cần `id`).
- `discount_breakdown` khởi tạo `[]` — được fill ở stage 6.
- `compare_currency_code` = default currency (dùng để so sánh giá).

### Stage 2 — `CreateOrderLines` (`src/Pipelines/Order/Creation/CreateOrderLines.php`)

```php
if (! $order->id) $order->save();
$cart = $order->cart;
$cart->recalculate();                         // ← force recalc

foreach ($cart->lines as $cartLine):
    $orderLine = $order->lines->first(function ($line) use ($cartLine) {
        $diff = Arr::diff($line->meta, $cartLine->meta);
        return empty($diff->new) && empty($diff->edited) && empty($diff->removed)
            && $line->purchasable_type == $cartLine->purchasable_type
            && $line->purchasable_id   == $cartLine->purchasable_id;
    }) ?: App::make(OrderLineContract::class);

    $orderLine->fill([
        'order_id'         => $order->id,
        'purchasable_type' => $cartLine->purchasable_type,
        'purchasable_id'   => $cartLine->purchasable_id,
        'type'             => $cartLine->purchasable->getType(),
        'description'      => $cartLine->purchasable->getDescription(),
        'option'           => $cartLine->purchasable->getOption(),
        'identifier'       => $cartLine->purchasable->getIdentifier(),
        'unit_price'       => $cartLine->unitPrice->value,
        'unit_quantity'    => $cartLine->purchasable->getUnitQuantity(),
        'quantity'         => $cartLine->quantity,
        'sub_total'        => $cartLine->subTotal->value,
        'discount_total'   => $cartLine->discountTotal?->value,
        'tax_breakdown'    => $cartLine->taxBreakdown,
        'tax_total'        => $cartLine->taxAmount->value,
        'total'            => $cartLine->total->value,
        'notes'            => null,
        'meta'             => $cartLine->meta,
    ])->save();
return $next($order->refresh());
```

**Business rules**:
- **Idempotent**: tìm order line cũ khớp `(purchasable_type, purchasable_id, meta diff rỗng)` → update; không có → tạo mới. Cho phép re-run pipeline trên draft order.
- `Arr::diff()` dùng `lukascivil/treewalker` → trả object `{new, edited, removed}`.
- Luôn `recalculate()` cart trước khi map.

### Stage 3 — `CreateOrderAddresses` (`src/Pipelines/Order/Creation/CreateOrderAddresses.php`)

```php
$orderAddresses = $order->addresses;
foreach ($order->cart->addresses as $address):
    $addressModel = $orderAddresses->first(fn($oa) => $oa->type == $address->type)
        ?: App::make(OrderAddressContract::class);

    $addressModel->fill(
        collect($address->toArray())->except(['cart_id', 'id'])->merge(['order_id' => $order->id])->toArray()
    )->save();
return $next($order->refresh());
```
- Match theo `type` (`billing` / `shipping`).
- Copy toàn bộ attribute trừ `cart_id`, `id`.

### Stage 4 — `CreateShippingLine` (`src/Pipelines/Order/Creation/CreateShippingLine.php`)

```php
$cart = $order->cart->recalculate();

if (($shippingAddress = $cart->shippingAddress) && ($shippingOption = $cart->getShippingOption())):
    $shippingLine = $order->lines->first(fn($ol) =>
        $ol->type == 'shipping' && $ol->identifier == $shippingOption->getIdentifier()
    ) ?: App::make(OrderLineContract::class);

    $shippingLine->fill([
        'order_id'         => $order->id,
        'purchasable_type' => null,          // ← self-describing line
        'purchasable_id'   => null,
        'type'             => 'shipping',
        'description'      => $shippingOption->getName(),
        'option'           => $shippingOption->getOption(),
        'identifier'       => $shippingOption->getIdentifier(),
        'unit_price'       => $shippingOption->price->value,
        'unit_quantity'    => $shippingOption->getUnitQuantity(),   // 1
        'quantity'         => 1,
        'sub_total'        => $shippingAddress->shippingSubTotal->value,
        'discount_total'   => $shippingAddress->shippingSubTotal->discountTotal?->value ?: 0,
        'tax_breakdown'    => $shippingAddress->taxBreakdown,
        'tax_total'        => $shippingAddress->shippingTaxTotal->value,
        'total'            => $shippingAddress->shippingTotal->value,
        'notes'            => null,
        'meta'             => $shippingOption->meta,
    ])->save();
return $next($order->refresh());
```

**Business rules**:
- Shipping line có `purchasable_type = null` / `purchasable_id = null` — **self-describing**. Đây là lý do `OrderLineObserver` phải skip validation morph khi `purchasable_type === null`.
- `meta` = `shippingOption->meta`.
- `discount_total` fallback `0`.

### Stage 5 — `CleanUpOrderLines` (`src/Pipelines/Order/Creation/CleanUpOrderLines.php`)

```php
$cart = $order->cart;
$cartSignatures = $cart->lines->map(fn($line) =>
    $this->signature($line->purchasable_id, $line->purchasable_type, (array)$line->meta, $line->quantity)
)->toArray();

$order->productLines->each(function ($orderLine) use ($cartSignatures) {
    $sig = $this->signature($orderLine->purchasable_id, $orderLine->purchasable_type,
                           (array)$orderLine->meta, $orderLine->quantity);
    if (! in_array($sig, $cartSignatures, true)) $orderLine->delete();
});

// signature = md5(json_encode(['id','type','meta'(sorted keys),'qty']))
```

**Business rule**: xoá các order line **không còn tồn tại** trong cart (draft order được tạo lại). Chỉ áp dụng cho `productLines` (không phải shipping line).

### Stage 6 — `MapDiscountBreakdown` (`src/Pipelines/Order/Creation/MapDiscountBreakdown.php`)

```php
$cart = $order->cart;
$cartLinesMappedToOrderLines = [];

foreach ($order->lines as $orderLine):
    $cartLine = $cart->lines->first(fn($cl) => meta-diff-rỗng && type/id khớp);
    if ($cartLine) $cartLinesMappedToOrderLines[$cartLine->id] = $orderLine;

$discountBreakdown = ($cart->discountBreakdown ?? collect())->map(fn($discount) => (object)[
    'discount_id' => $discount->discount->id,
    'lines' => $discount->lines->map(fn($discountLine) => (object)[
        'quantity' => $discountLine->quantity,
        'line'     => $cartLinesMappedToOrderLines[$discountLine->line->id],
    ]),
    'total' => $discount->price,
])->values()->all();

$order->update(['discount_breakdown' => $discountBreakdown]);
return $next($order);
```

**Business rule**: chuyển `DiscountBreakdown` (VO, tham chiếu `CartLine`) → cấu trúc lưu DB tham chiếu `OrderLine`. Định dạng khớp với `Casts\DiscountBreakdown::set()`.

## 6.6 Pricing pipeline

**Trigger**: `PricingManager::get()` (Managers/PricingManager.php:139-231)

```php
$response = app(Pipeline::class)
    ->send($this)
    ->through(config('lunar.pricing.pipelines', []))
    ->then(fn($pricingManager) => $pricingManager->pricing);

$this->reset();   // qty = 1, customerGroups = null
return $response;
```

- Passable = **`PricingManager` instance** (không phải `PricingResponse`).
- Stage có thể mutate `$pricingManager->pricing` (property `PricingResponse`).
- Terminal trả `$pricingManager->pricing`.
- **Mặc định rỗng** — không có stage nào.

## 6.7 Cart prune pipeline

**Trigger**: `lunar:prune:carts` command (Console/Commands/PruneCarts.php:30-47)

```php
$query = Cart::withTrashed();

$carts = app(Pipeline::class)->send($query)
    ->through(config('lunar.cart.prune_tables.pipelines', []))
    ->then(function ($query) {
        $query->chunk(200, fn($carts) => $carts->each(fn($cart) => $this->pruneCart($cart)));
    });
```

### Stage 1 — `PruneAfter` (Pipelines/CartPrune/PruneAfter.php)
```php
$days = config('lunar.cart.prune_tables.prune_interval', 90);
$query->where('updated_at', '<=', now()->subDays($days))
      ->whereDoesntHave('lines', fn($q) => $q->where('updated_at', '>', now()->subDays($days)));
```
→ Cart không update trong N ngày VÀ không có line nào update trong N ngày.

### Stage 2 — `WithoutOrders`
```php
$query->whereDoesntHave('orders');
```
→ Chỉ prune cart không có order.

### Stage 3 — `WhereNotMerged`
```php
$query->unmerged();
```
→ Chỉ prune cart không phải là kết quả merge (`merged_id` null).

### `pruneCart(Cart $cart)` (PruneCarts.php:49-56)
```php
Cart::withTrashed()->where('merged_id', $cart->id)->get()->each(fn($merged) => $this->pruneCart($merged));
$cart->lines()->delete();
$cart->addresses()->delete();
$cart->delete();     // soft delete
```
**Đệ quy** xuống các cart đã merge vào cart này.

## 6.8 Cách chèn / thay thế pipeline stage

| Nhu cầu | Cách làm |
|---|---|
| **Chèn trước** stage X | Publish `config/lunar/cart.php`, thêm class vào mảng trước `X::class` |
| **Chèn sau** stage X | Thêm class sau `X::class` |
| **Thay thế** stage X | Đổi `X::class` → `MyStage::class` trong config |
| **Xoá** stage X | Bỏ khỏi mảng config |
| **Shipping modifier** | `app(ShippingModifiers::class)->add(MyModifier::class)` — không cần publish config |
| **Thêm stage vào pricing** | Publish `config/lunar/pricing.php`, thêm vào `pipelines` |
| **Thêm stage vào cart prune** | Publish `config/lunar/cart.php`, thêm vào `prune_tables.pipelines` |
| **Thay action** (không phải pipeline) | `config('lunar.cart.actions.*')` |

**Lưu ý**: config array được đọc **mỗi lần** pipeline chạy (`config(...)` call), nên có thể override runtime bằng `config(['lunar.cart.pipelines.cart' => [...]])` — hữu ích cho test.

---

# 7. CASTS

## 7.1 `AsAttributeData` — xem §3.5 (đã trình bày đầy đủ)

## 7.2 `Lunar\Base\Casts\Price`

**File**: `src/Base/Casts/Price.php`

### `get($model, $key, $value, $attributes): DataTypes\Price`

```php
$currency = $model->currency ?: Currency::getDefault();

if (! is_null($value)) {
    $value = preg_replace('/[^0-9]/', '', $value);     // ← strip MỌI ký tự không phải 0-9
}

Validator::make([$key => $value], [$key => 'nullable|numeric'])->validate();

return new PriceDataType(
    (int) $value,
    $currency,
    $model->priceable->unit_quantity ?? $model->unit_quantity ?? 1,
);
```

**Business rules**:
1. Currency: `$model->currency` relation → fallback `Currency::getDefault()`.
2. **Sanitize**: `preg_replace('/[^0-9]/', '', $value)` — xoá mọi ký tự không phải digit. **Hệ quả**: giá trị âm (`-100`) → `100`. Dấu thập phân (`12.34`) → `1234`. Dấu phẩy ngăn cách nghìn (`1,234`) → `1234`.
3. Validate `nullable|numeric` sau sanitize → luôn pass (vì chỉ còn digits) trừ khi `null`.
4. Unit quantity: `priceable.unit_quantity` → `model.unit_quantity` → `1`.
5. **Không bao giờ throw** với dữ liệu DB bình thường.

### `set($model, $key, $value, $attributes): array`
```php
return [$key => $value];
```
→ Trả **nguyên object `Price`**. Eloquent sẽ gọi `__toString()` khi bind → `Price::__toString()` trả `$this->value` (int). Vậy DB lưu **int**.

> **CẢNH BÁO**: `Price::__toString()` khai báo return type `string` nhưng trả `$this->value` (int). PHP sẽ coerce. Nếu `value` là `null` (không thể vì constructor validate int) → `""`.

### Áp dụng cho
- `lunar_prices.price`, `lunar_prices.compare_price`
- `lunar_orders.sub_total`, `total`, `discount_total`, `shipping_total`, `tax_total`
- `lunar_order_lines.unit_price`, `sub_total`, `discount_total`, `tax_total`, `total`
- `lunar_transactions.amount`, `amount_refunded`
- `lunar_cart_addresses.shipping_total`, `shipping_sub_total`, `shipping_tax_total`
- `lunar_order_addresses.*` tương tự

## 7.3 `Lunar\Base\Casts\TaxBreakdown`

**File**: `src/Base/Casts/TaxBreakdown.php`

### Định dạng JSON trong DB
```json
[
  {
    "description": "VAT",
    "identifier": "vat_20",
    "percentage": 20.0,
    "value": 1667,
    "currency_code": "GBP"
  },
  {
    "description": "Duty",
    "identifier": "duty",
    "percentage": 5.5,
    "value": 458,
    "currency_code": "GBP"
  }
]
```

### `set()` (TaxBreakdown.php:59-80)
```php
if ($value && ! is_a($value, \Lunar\Base\ValueObjects\Cart\TaxBreakdown::class)) {
    throw new \Exception('Tax breakdown must be instance of Lunar\Base\ValueObjects\Cart\TaxBreakdown');
}
if (! $value) return [];          // ← null → KHÔNG set key (giữ nguyên DB)

return [$key => $value->amounts->map(fn($item) => [
    'description'   => $item->description,
    'identifier'    => $item->identifier,
    'percentage'    => $item->percentage,
    'value'         => $item->price->value,
    'currency_code' => $item->price->currency->code,
])->toJson()];
```

**Business rules**:
- Sai type → `\Exception` với message cứng (không phải `LunarException`).
- `null`/falsy → trả `[]` → Eloquent **không update** column đó.
- `percentage` là `float` — lưu dạng số, không phải string.
- `currency_code` là **string code**, không phải `currency_id` FK.

### `get()` (24-46)
```php
$breakdown = new TaxBreakdown;
$breakdown->amounts = collect(json_decode($value, false))->mapWithKeys(function ($amount, $key) {
    $currency = BlinkFacade::once("currency_{$amount->currency_code}", fn() =>
        Currency::whereCode($amount->currency_code)->first()
    );
    return [$key => new TaxBreakdownAmount(
        price: new Price($amount->value, $currency),
        identifier: $amount->identifier,
        description: $amount->description,
        percentage: $amount->percentage,
    )];
});
return $breakdown;
```

**Business rules**:
- `json_decode($value, false)` → array of `stdClass`.
- Currency lookup **memoized** qua `Blink::once("currency_{code}")` — 1 query / currency / request.
- `Price` tạo với `unitQty = 1` (default).
- Key giữ nguyên **index số** của JSON array.
- Nếu `currency_code` không tìm thấy → `$currency = null` → `Price` constructor type-hint `Currency` → **TypeError**. Xem §23.

### `serialize()` (90-95)
```php
return json_encode($this->set($model, $key, $value, $attributes));
```
**Hành vi**: `set()` trả `[$key => jsonString]`, rồi `json_encode` bọc ngoài → ra `{"tax_breakdown":"[...]"}`. **Đây là double-encoding** — khi `toArray()`/`toJson()` trên model, `tax_breakdown` sẽ là **string** chứ không phải array.

## 7.4 `Lunar\Base\Casts\DiscountBreakdown`

**File**: `src/Base/Casts/DiscountBreakdown.php`

### Định dạng JSON trong DB
```json
[
  {
    "discount_id": 5,
    "lines": [
      { "id": 1024, "qty": 2 },
      { "id": 1025, "qty": 1 }
    ],
    "total": 1500
  }
]
```

### `set()` (51-67)
```php
return [$key => collect($value)->map(fn($discountLine) => [
    'discount_id' => $discountLine->discount_id,
    'lines' => $discountLine->lines->map(fn($orderLine) => [
        'id'  => $orderLine->line->id,
        'qty' => $orderLine->quantity,
    ])->values(),
    'total' => $discountLine->total->value,
])->toJson()];
```
**Lưu ý**: input structure là `[{discount_id, lines: [{line: OrderLine, quantity}], total: Price}]`.

### `get()` (23-40)
```php
$currency = $model->currency ?: Currency::getDefault();

return collect(json_decode($value, false))->map(function ($breakdown) use ($currency) {
    $breakdown->total = new Price($breakdown->total, $currency, 1);
    $breakdown->lines = collect($breakdown->lines)->map(fn($line) => (object)[
        'quantity' => $line->qty,
        'line'     => OrderLine::find($line->id),      // ← N+1 query!
    ]);
    return $breakdown;
});
```

**Business rules**:
- Trả `Collection<stdClass>` — **không** phải VO `DiscountBreakdown`.
- `total` được **thay thế** bằng `DataTypes\Price`.
- `lines` được thay bằng `Collection<{quantity, line}>` — `line` là `OrderLine` model (query riêng từng cái → **N+1**).
- `OrderLine::find()` có thể trả `null` nếu line đã bị xoá.

## 7.5 `Lunar\Base\Casts\ShippingBreakdown`

**File**: `src/Base/Casts/ShippingBreakdown.php`

### Định dạng JSON trong DB
```json
[
  {
    "name": "Standard Delivery",
    "identifier": "standard",
    "value": 499,
    "formatted": "£4.99",
    "currency": { "id": 1, "code": "GBP", "name": "Pound", "exchange_rate": 1, "decimal_places": 2, "enabled": true, "default": true, "created_at": "...", "updated_at": "..." }
  }
]
```

### `set()` (54-75)
```php
if ($value && ! is_a($value, \Lunar\Base\ValueObjects\Cart\ShippingBreakdown::class)) {
    throw new \Exception('Shipping breakdown must be instance of Lunar\Base\ValueObjects\Cart\ShippingBreakdown');
}
if (! $value) return [];

return [$key => $value->items->map(fn($item) => [
    'name'       => $item->name,
    'identifier' => $item->identifier,
    'value'      => $item->price->value,
    'formatted'  => $item->price->formatted,
    'currency'   => $item->price->currency->toArray(),    // ← snapshot toàn bộ Currency
])->toJson()];
```

**Business rules**:
- Lưu **snapshot** của Currency (`toArray()`), không chỉ code. Khác `TaxBreakdown`.
- `formatted` là string đã format (locale-dependent) — lưu vào DB để hiển thị lại không cần recalc.
- `formatted` là `mixed` — có thể là `false` nếu `NumberFormatter` fail.

### `get()` (24-43)
```php
$breakdown = new ShippingBreakdown;
$breakdown->items = collect(json_decode($value, false))->mapWithKeys(function ($shipping, $key) {
    $currency = Currency::whereCode($shipping->currency->code)->first();   // ← query mỗi item
    return [$key => new ShippingBreakdownItem(
        name: $shipping->name,
        identifier: $shipping->identifier,
        price: new Price($shipping->value, $currency, 1),
    )];
});
return $breakdown;
```

**Business rules**:
- Key = **index số** (không phải identifier) — khác với `ApplyShipping` dùng `put(identifier, ...)`.
- Currency lookup **không memoize** (khác TaxBreakdown) → N query.
- `formatted` trong JSON **bị bỏ qua** khi `get()` — Price được tạo lại từ `value` + Currency.

### `serialize()` (85-90)
```php
return json_encode($this->set($model, $key, $value, $attributes));
```
Cùng double-encoding như `TaxBreakdown`.

## 7.6 `Lunar\Base\Casts\CouponString`

**File**: `src/Base/Casts/CouponString.php`

```php
public function get($model, $key, $value, $attributes): ?string
{
    return $value ? $this->makeValue($value) : null;
}

public function set($model, $key, $value, $attributes): ?string
{
    return $value ? $this->makeValue($value) : null;
}

protected function makeValue(string $value): string
{
    return Str::upper($value);
}
```

**Business rules**:
- **Chuẩn hoá 2 chiều**: đọc và ghi đều uppercase.
- Falsy (`null`, `''`, `'0'`) → `null`.
- Áp dụng cho `lunar_carts.coupon_code`.
- Nhờ vậy `CouponValidator` so sánh `strtoupper($coupon)` với DB luôn khớp.

## 7.7 Bảng tổng hợp casts

| Cast | Column(s) | Format DB | Round-trip đối xứng? |
|---|---|---|---|
| `AsAttributeData` | `attribute_data` | `{"handle":{"field_type":FQCN,"value":mixed}}` | Có (trừ khi class không tồn tại) |
| `Casts\Price` | `price`, `total`, `sub_total`, ... | int | Có (nhưng mất dấu âm) |
| `Casts\TaxBreakdown` | `tax_breakdown` | JSON array of `{description,identifier,percentage,value,currency_code}` | Có; `serialize()` double-encode |
| `Casts\DiscountBreakdown` | `discount_breakdown` | JSON array of `{discount_id,lines:[{id,qty}],total}` | **Không** (get trả stdClass, set nhận VO) |
| `Casts\ShippingBreakdown` | `shipping_breakdown` | JSON array of `{name,identifier,value,formatted,currency:{...}}` | Có; `serialize()` double-encode |
| `CouponString` | `coupon_code` | UPPERCASE string | Có |

---

# 8. VALUE OBJECTS

## 8.1 `Lunar\DataTypes\Price`

**File**: `src/DataTypes/Price.php`

```php
class Price
{
    public function __construct(
        public mixed $value,          // PHẢI là int
        public Currency $currency,    // Lunar\Models\Contracts\Currency
        public int $unitQty = 1
    ) {
        if (! is_int($value)) {
            throw new InvalidDataTypeValueException('Value was "'.gettype($value).'" expected "int"');
        }
    }
```

| Method | Signature | Hành vi |
|---|---|---|
| `__get($name)` | | Nếu `method_exists($this, $name)` → `$this->{$name}()`; ngược lại `null` (im lặng) |
| `__toString()` | `: string` | Trả `$this->value` (int → coerce string) |
| `decimal(...$args)` | `: float` | `formatter()->decimal(...)` |
| `unitDecimal(...$args)` | `: float` | `formatter()->unitDecimal(...)` |
| `formatted(...$args)` | `: mixed` | `formatter()->formatted(...)` |
| `unitFormatted(...$args)` | `: mixed` | `formatter()->unitFormatted(...)` |
| `formatValue(int\|float, ...$args)` | `: mixed` (protected) | `formatter()->formatValue(...)` |
| `formatter()` | private | `app(config('lunar.pricing.formatter', DefaultPriceFormatter::class), ['value'=>..., 'currency'=>..., 'unitQty'=>...])` |

**Magic property access**: `$price->decimal` → gọi `decimal()`. `$price->formatted` → `formatted()`. `$price->unitDecimal` → `unitDecimal()`.

**Formatter resolution**: `config('lunar.pricing.formatter')` — có thể override bằng class khác implement `PriceFormatterInterface`.

### `Lunar\Pricing\DefaultPriceFormatter`

```php
public function __construct(public int $value, public ?Currency $currency = null, public int $unitQty = 1)
{
    if ($this->unitQty < 1) $this->unitQty = 1;
    if (! $this->currency) $this->currency = Currency::getDefault();
}

decimal(bool $rounding = true): float
    = round($value / $currency->factor, $currency->decimal_places)   nếu $rounding
    = $value / $currency->factor                                     nếu không

unitDecimal(bool $rounding = true): float
    = round($value / $currency->factor / $unitQty, $currency->decimal_places)  nếu $rounding
    = $value / $currency->factor / $unitQty                                    nếu không

formatted(?string $locale = null, int $formatterStyle = NumberFormatter::CURRENCY,
          ?int $decimalPlaces = null, bool $trimTrailingZeros = true): mixed
    = formatValue($this->decimal(false), ...)

unitFormatted(...)  = formatValue($this->unitDecimal(false), ...)

formatValue(int|float $value, ...):
    locale = $locale ?? App::currentLocale()
    formatter = new NumberFormatter($locale, $formatterStyle)
    formatter->setTextAttribute(NumberFormatter::CURRENCY_CODE, $currency->code)
    formatter->setAttribute(NumberFormatter::FRACTION_DIGITS, $decimalPlaces ?? $currency->decimal_places)
    result = formatter->format($value)
    if ($trimTrailingZeros):
        decimalSeparator = formatter->getSymbol(NumberFormatter::DECIMAL_SEPARATOR_SYMBOL)
        result = preg_replace('/(\\.<sep>\\d{<decimal_places>}\\d*?)0+(\\s*\\D*)$/', '$1$2', result)
    return result
```

**Business rule**: `decimal()` mặc định **round**; `formatted()` dùng `decimal(false)` (**không round**) để `NumberFormatter` tự xử lý.

## 8.2 `Lunar\DataTypes\ShippingOption` — xem §5.2

## 8.3 `Lunar\Base\ValueObjects\Cart\TaxBreakdown`

```php
class TaxBreakdown
{
    public function __construct(public ?Collection $amounts = null)
    {
        $this->amounts = $amounts ?: collect();
    }

    public function addAmount(TaxBreakdownAmount $taxBreakdownAmount)  // push
}
```
- `amounts`: `Collection<TaxBreakdownAmount>`
- `addAmount()` **mutate** collection (không immutable)

## 8.4 `Lunar\Base\ValueObjects\Cart\TaxBreakdownAmount`

```php
class TaxBreakdownAmount
{
    public function __construct(
        public Price $price,
        public string $identifier,
        public string $description,
        public float $percentage,
    ) {}
}
```

| Field | Kiểu | Ý nghĩa |
|---|---|---|
| `price` | `DataTypes\Price` | Số tiền thuế (int minor units) |
| `identifier` | string | Khoá gộp (ví dụ `vat_20`); dùng để `groupBy` trong `CalculateTax` |
| `description` | string | Nhãn hiển thị ("VAT 20%") |
| `percentage` | float | % thuế |

## 8.5 `Lunar\Base\ValueObjects\Cart\DiscountBreakdown`

```php
class DiscountBreakdown
{
    public function __construct(
        public Price $price,
        public Collection $lines,        // Collection<DiscountBreakdownLine>
        public Discount $discount,       // Models\Contracts\Discount
    ) {}
}
```

## 8.6 `Lunar\Base\ValueObjects\Cart\DiscountBreakdownLine`

```php
class DiscountBreakdownLine
{
    public function __construct(
        public CartLine $line,       // Models\Contracts\CartLine
        public int $quantity,
    ) {}
}
```

## 8.7 `Lunar\Base\ValueObjects\Cart\ShippingBreakdown`

```php
class ShippingBreakdown
{
    public function __construct(public ?Collection $items = null)
    {
        $this->items = $items ?: collect();
    }

    public function __toString()   // $this->items->toJson()
}
```
- `items`: `Collection<string|int, ShippingBreakdownItem>` — key là identifier (khi từ `ApplyShipping`) hoặc index (khi từ cast `get()`).

## 8.8 `Lunar\Base\ValueObjects\Cart\ShippingBreakdownItem`

```php
class ShippingBreakdownItem
{
    public function __construct(
        public string $name,
        public string $identifier,
        public Price $price
    ) {}
}
```

## 8.9 `Lunar\Base\ValueObjects\Cart\Promotion`

```php
class Promotion
{
    public string $description = '';
    public string $reference = '';
    public Price $amount;          // không có default → phải set trước khi dùng
}
```
**Không có constructor** — khởi tạo rồi gán property. `amount` là **uninitialized** → truy cập trước khi gán sẽ throw `Error: Typed property must not be accessed before initialization`.

## 8.10 `Lunar\Base\ValueObjects\Cart\FreeItem`

```php
class FreeItem
{
    public ProductVariant $productVariant;    // uninitialized
    public int $available = 1;
    public string $group = '';                // để group các free item cùng promotion
}
```
**Không có constructor**.

## 8.11 Bảng tổng hợp VO

| VO | Fields | Constructor | Methods |
|---|---|---|---|
| `DataTypes\Price` | `value:int`, `currency:Currency`, `unitQty:int` | có (validate int) | `decimal`, `unitDecimal`, `formatted`, `unitFormatted`, `formatValue`, `__get`, `__toString` |
| `DataTypes\ShippingOption` | `name, description, identifier, price, taxClass, taxReference, option, collect, meta` | có | 15 method Purchasable |
| `VO\Cart\TaxBreakdown` | `amounts:Collection` | có | `addAmount` |
| `VO\Cart\TaxBreakdownAmount` | `price, identifier, description, percentage` | có | — |
| `VO\Cart\DiscountBreakdown` | `price, lines, discount` | có | — |
| `VO\Cart\DiscountBreakdownLine` | `line, quantity` | có | — |
| `VO\Cart\ShippingBreakdown` | `items:Collection` | có | `__toString` |
| `VO\Cart\ShippingBreakdownItem` | `name, identifier, price` | có | — |
| `VO\Cart\Promotion` | `description, reference, amount` | **không** | — |
| `VO\Cart\FreeItem` | `productVariant, available, group` | **không** | — |

---

# 9. DATA TRANSFER OBJECTS (DTO)

Tất cả trong `src/Base/DataTransferObjects/`.

## 9.1 `PricingResponse`

```php
class PricingResponse
{
    public function __construct(
        public Price $matched,                    // Models\Contracts\Price — giá được chọn
        public Price $base,                       // Models\Contracts\Price — giá base (min_quantity=1, không group)
        public Collection $priceBreaks,           // Collection<Price> — min_quantity > 1
        public Collection $customerGroupPrices,   // Collection<Price> — customer_group_id != null
    ) {}
}
```

**Nguồn** (PricingManager::get, Managers/PricingManager.php:196-201):
```php
$this->pricing = new PricingResponse(
    matched: $matched,
    base: $prices->first(fn($p) => $p->min_quantity == 1),
    priceBreaks: $prices->filter(fn($p) => $p->min_quantity > 1),
    customerGroupPrices: $prices->filter(fn($p) => (bool) $p->customer_group_id),
);
```

## 9.2 `CartDiscount`

```php
class CartDiscount
{
    public function __construct(
        public CartLine|Cart $model,     // đối tượng được giảm giá
        public Discount $discount,
    ) {}
}
```
**Dùng bởi**: `DiscountManager::addApplied()` — ghi lại discount đã áp dụng trong request.

## 9.3 `PaymentAuthorize`

```php
class PaymentAuthorize
{
    public function __construct(
        public bool $success = false,
        public ?string $message = null,
        public ?int $orderId = null,
        public ?string $paymentType = null,
    ) {}
}
```
**Dùng bởi**: `PaymentTypeInterface::authorize()`, `Events\PaymentAttemptEvent`.

## 9.4 `PaymentCapture`

```php
class PaymentCapture
{
    public function __construct(
        public bool $success = false,
        public string $message = '',
    ) {}
}
```

## 9.5 `PaymentRefund`

```php
class PaymentRefund
{
    public function __construct(
        public bool $success = false,
        public ?string $message = null,
    ) {}
}
```

## 9.6 `PaymentCheck`

```php
class PaymentCheck
{
    public function __construct(
        public bool $successful,
        public string $label,
        public string $message,
    ) {}
}
```

## 9.7 `PaymentChecks`

```php
class PaymentChecks implements \ArrayAccess, \Iterator
{
    private int $position = 0;
    protected array $checks = [];

    public function addCheck(PaymentCheck $check): void;       // append
    public function getChecks(): array;
    // Iterator: current(), next(), key(), valid(), rewind()
    // ArrayAccess: offsetExists, offsetGet, offsetSet (null offset → append), offsetUnset
}
```
**Không có** `Countable`, `JsonSerializable`, `IteratorAggregate` — chỉ `ArrayAccess` + `Iterator`.

---

# 10. TRAITS

Tất cả trong `src/Base/Traits/`.

## 10.1 `CachesProperties` — cache trong request

**File**: `src/Base/Traits/CachesProperties.php`

### Cơ chế
Dùng `spatie/laravel-blink` (in-memory cache theo request, tự flush cuối request).

```php
public static function bootCachesProperties()
{
    static::retrieved(function ($model) {
        $model->restoreProperties();
    });
}

public function refresh()
{
    parent::refresh();
    $ro = new ReflectionClass($this);
    foreach ($this->cachableProperties as $property) {
        $defaultValue = $ro->getProperty($property)->getDefaultValue();
        $this->{$property} = $defaultValue;      // reset về default
    }
    return $this;
}

protected function cachePropertiesPrefix()
{
    return get_class($this).$this->id.'_';       // "Lunar\Models\Cart42_"
}

public function cacheProperties()
{
    foreach ($this->cachableProperties as $property) {
        Blink::put($this->cachePropertiesPrefix().$property, $this->{$property});
    }
    return $this;
}

public function restoreProperties()
{
    foreach ($this->cachableProperties as $property) {
        if (Blink::has($this->cachePropertiesPrefix().$property)) {
            $this->{$property} = Blink::get($this->cachePropertiesPrefix().$property);
        }
    }
}
```

### Hành vi chính xác

| Sự kiện | Hành vi |
|---|---|
| Model được `retrieved` từ DB | `restoreProperties()` — nếu Blink có giá trị cho `(class, id, property)` → gán lại. Nhờ vậy 2 instance cùng ID trong 1 request chia sẻ kết quả tính toán. |
| `cacheProperties()` được gọi | Ghi **tất cả** property trong `$cachableProperties` vào Blink (kể cả `null`) |
| `refresh()` | `parent::refresh()` (reload từ DB) **rồi** reset mọi cachable property về **default value khai báo trong class** (thường `null`) |
| Cuối request | Blink tự flush (không persist) |

### `$cachableProperties` của `Models\Cart` (Cart.php:78-91)
```php
public $cachableProperties = [
    'subTotal', 'shippingSubTotal', 'shippingTaxTotal', 'shippingTotal',
    'taxTotal', 'discounts', 'discountTotal', 'discountBreakdown',
    'total', 'taxBreakdown', 'promotions', 'freeItems',
];
```

### Cache invalidation — CỰC KỲ QUAN TRỌNG

**Không có invalidation tự động.** Blink chỉ sống trong 1 request. Trong cùng request:

| Tình huống | Kết quả |
|---|---|
| `Cart::find(42)` lần 1, `calculate()` | `cacheProperties()` ghi kết quả |
| `Cart::find(42)` lần 2 (instance mới) | `retrieved` → `restoreProperties()` → có ngay totals đã tính |
| `$cart->refresh()` | Reset về `null` → phải `calculate()` lại |
| `$cart->recalculate()` | `calculate(force: true)` → chạy pipeline lại → `cacheProperties()` ghi đè |
| `$cart->update([...])` (không refresh) | Cache **vẫn giữ giá trị cũ** → bug tiềm ẩn |
| Line thay đổi | Cart cache **không** bị xoá → phải `recalculate()` |

**Đây là lý do** mọi action trong `Models\Cart` (`add()`, `updateLine()`, `remove()`, ...) đều kết thúc bằng `->then(fn() => $refresh ? $this->refresh()->recalculate() : $this)`.

### Prefix collision risk
`get_class($this).$this->id.'_'` — nếu 2 app/model trùng FQCN + id (không thể trong 1 app), hoặc `$this->id` là `null` (model chưa save) → prefix `Class_` → **tất cả instance chưa save chia sẻ cache**. Xem §23.

## 10.2 `HasMacros`

**File**: `src/Base/Traits/HasMacros.php`

```php
trait HasMacros
{
    use Macroable { __call as macroCall; }

    public function __call($method, $parameters)
    {
        if (static::hasMacro($method)) {
            return $this->macroCall($method, $parameters);
        }
        return parent::__call($method, $parameters);
    }

    public static function __callStatic($method, $parameters)
    {
        return parent::__callStatic($method, $parameters);
    }
}
```

**Business rules**:
- `__call`: ưu tiên macro → fallback Eloquent `__call` (relations, scopes, `whereXxx`).
- `__callStatic`: **KHÔNG** kiểm tra macro — delegate thẳng `parent::__callStatic` (Eloquent `Model::__callStatic` → `(new static)->$method(...)`).
  - **Hệ quả**: `Product::myMacro()` sẽ **không** chạy macro mà tạo instance rồi gọi `myMacro()` → rơi vào `__call` → chạy macro. Vậy vẫn hoạt động, nhưng qua 2 bước.
- `Macroable::$macros` là **static per-class** — macro đăng ký trên `Lunar\Models\Product` **không** áp dụng cho `App\Models\Product` (subclass có static riêng).

**Đăng ký macro điển hình**:
```php
Lunar\Models\Product::macro('inStock', function () { return $this->variants()->where('stock', '>', 0); });
```

## 10.3 `HasTranslations` — JSON đa ngôn ngữ

**File**: `src/Base/Traits/HasTranslations.php`

### `translate($attribute, $locale = null)`

```php
$values = $this->getAttribute($attribute);

if (is_string($values)) return $values;              // (1) đã là string → trả luôn
if (! $values) return null;                          // (2) null/false/[] → null

$locale = $locale ?: app()->getLocale();

$value = Arr::accessible($values)
    ? Arr::get($values, $locale)
    : get_object_vars($values)[$locale] ?? null;     // (3) stdClass

return $value ?: Arr::get($values, app()->getLocale(), Arr::first($values));   // (4) fallback
```

**Business rules**:
1. Nếu attribute là string thuần → trả nguyên (không translate).
2. Nếu falsy → `null`.
3. Hỗ trợ cả array/Collection (`Arr::accessible`) và object (`get_object_vars`).
4. Fallback chain: `$locale` → `app()->getLocale()` → **phần tử đầu tiên**.

### `translateAttribute(string $attribute, ?string $locale = null): mixed`

Dùng cho `attribute_data` (Collection of FieldTypes):

```php
$field = Arr::get($this->getAttribute('attribute_data'), $attribute);
if (! $field) return null;

$translations = $field->getValue();

if (! is_iterable($translations) || ! $translations) return $translations;   // (1) non-translatable

$value = Arr::get($translations, $locale ?: app()->getLocale(), Arr::first($translations));

if (! $value) return null;                                                   // (2)
if (! $value instanceof FieldType) return $field->getValue();                // (3) không phải FieldType → trả raw

if (! $value->getValue()) {                                                  // (4) rỗng → tìm locale đầu có giá trị
    return $translations->first(fn($v) => $v->getValue())?->getValue();
}

return $value->getValue();
```

**Business rules**:
1. `attribute_data` là `Collection<handle, FieldType>`. Lấy field theo handle.
2. `$field->getValue()`:
   - Với `TranslatedText` → `Collection<locale, Text>` → iterable → đi tiếp.
   - Với `Text` → string → không iterable → trả string.
3. Nếu giá trị locale cụ thể không phải `FieldType` (dữ liệu cũ/lạ) → trả `$field->getValue()`.
4. Nếu `Text` rỗng → tìm **locale đầu tiên** có giá trị non-empty.

### `attr(...$params)`
Shorthand: `$this->translateAttribute(...$params)`.

**Dùng phổ biến**: `$product->attr('name')` → tên đã dịch theo locale hiện tại.

## 10.4 `HasUrls`

**File**: `src/Base/Traits/HasUrls.php`

```php
public static function bootHasUrls()
{
    static::created(function (Model $model) {
        $generator = config('lunar.urls.generator', null);
        if ($generator) app($generator)->handle($model);
    });

    static::deleted(function (Model $model) {
        if (! $model->deleted_at) {          // ← chỉ khi hard delete
            $model->urls()->delete();
        }
    });
}

public function urls(): MorphMany           // morphMany(Url::modelClass(), 'element')
public function defaultUrl(): MorphOne      // ->whereDefault(true)
public function localeUrl(?string $locale = null): MorphOne
    // ->whereHas('language', fn($q) => $q->where('code', $locale ?: app()->getLocale()))
```

**Business rules**:
- **Auto-generate URL khi `created`** — qua `config('lunar.urls.generator')` (default `Generators\UrlGenerator`).
- **Auto-delete URL khi hard delete** (`deleted_at` null). Soft delete → giữ URL.
- `localeUrl()` trả **MorphOne** (1 URL cho locale đó) — nếu có nhiều URL cùng locale, chỉ lấy cái đầu.

### `Generators\UrlGenerator`

```php
public function __construct()
{
    $this->defaultLanguage = Language::getDefault();     // ← có thể null nếu chưa seed
}

public function handle(Model $model)
{
    $this->model = $model;
    if (! $model->urls->count() && $name = $model->name ?: $model->attr('name')) {
        $this->createUrl($name);
    }
}

protected function createUrl($value)
{
    $uniqueSlug = $this->getUniqueSlug(Str::slug($value));
    $this->model->urls()->create([
        'default'     => true,
        'language_id' => $this->defaultLanguage->id,
        'slug'        => $uniqueSlug,
    ]);
}
```

**Thuật toán unique slug** (`getUniqueSlug`, UrlGenerator.php:74-96):
```
$slugs = Url::where(slug = $slug OR slug LIKE "$slug-%")
            ->whereLanguageId($defaultLanguage->id)
            ->select(['element_id','slug'])->get()->pluck('slug','element_id');

1. Nếu $slugs rỗng HOẶC không chứa $slug → trả $slug
2. Nếu $slugs có key = model->getKey() (URL của chính model này):
     $currentSlug = $slugs->get(key)
     nếu $currentSlug === $slug HOẶC str_starts_with($currentSlug, $slug) → trả $currentSlug
3. $suffix = getSuffix($slug, '-', $slugs)
   - nếu $slugs->search($slug) === model->getKey() → suffix = phần cuối sau '-' của $slug
   - ngược lại: transform mỗi slug thành (int)substr(slug, len("$slug-")) → max → suffix = max === 0 ? 2 : max+1
4. trả "$slug-$suffix"
```
→ Bắt đầu từ `-2`: `test-product`, `test-product-2`, `test-product-3`.

## 10.5 `HasMedia`

**File**: `src/Base/Traits/HasMedia.php`

```php
trait HasMedia
{
    use InteractsWithMedia;      // spatie/laravel-medialibrary

    protected array $mediaCollectionTitles = [];
    protected array $mediaCollectionDescriptions = [];

    protected static function bootHasMedia(array $attributes = []): void
    {
        static::retrieved(function (Model $model) {
            $mediaDefinition = app($model->getDefinitionClass());
            $model->mediaCollectionTitles = $mediaDefinition->getMediaCollectionTitles();
            $model->mediaCollectionDescriptions = $mediaDefinition->getMediaCollectionDescriptions();
        });
    }

    public function thumbnail(): MorphOne
    {
        return $this->morphOne(config('media-library.media_model'), 'model')
            ->where('custom_properties->primary', true);
    }

    public function registerMediaCollections(): void    // delegate sang definition class
    public function registerMediaConversions(?Media $media = null): void   // delegate
    public function getMediaCollectionTitle(string $name): string          // fallback 'Media'
    public function getMediaCollectionDescription(string $name): string    // fallback ''

    protected function getDefinitionClass()
    {
        $conversionClasses = config('lunar.media.definitions', []);
        $alias = Str::snake(class_basename(static::class));

        return $conversionClasses[$alias]
            ?? $conversionClasses[static::class]                    // fallback published config
            ?? $conversionClasses[get_parent_class(static::class)]  // fallback parent
            ?? StandardMediaDefinitions::class;
    }
}
```

**Business rules resolution order** (getDefinitionClass):
1. `config('lunar.media.definitions')[Str::snake(class_basename(static::class))]` — ví dụ `product_option_value`
2. `config('lunar.media.definitions')[static::class]` — FQCN (config đã publish cũ)
3. `config('lunar.media.definitions')[get_parent_class(static::class)]` — parent FQCN
4. `StandardMediaDefinitions::class`

**`thumbnail()`**: morph one trên media model, filter `custom_properties->primary = true`. Được duy trì bởi `MediaObserver`.

### `StandardMediaDefinitions`

```php
registerMediaConversions(HasMedia $model, ?Media $media = null):
    $model->addMediaConversion('small')
        ->fit(Fit::Fill, 300, 300)
        ->border(0, BorderType::Overlay, color: '#FFF')
        ->background('#FFF')
        ->sharpen(10)
        ->keepOriginalImageFormat();

registerMediaCollections(HasMedia $model):
    $model->mediaCollections = [];                        // reset tránh duplicate
    $collection = $model->addMediaCollection(config('lunar.media.collection'));   // 'images'
    if (config('lunar.media.fallback.url'))  $collection->useFallbackUrl(...);
    if (config('lunar.media.fallback.path')) $collection->useFallbackPath(...);
    registerCollectionConversions($collection, $model);

registerCollectionConversions:  // 3 conversion
    'zoom'   => 500x500
    'large'  => 800x800
    'medium' => 500x500
    // tất cả: Fit::Fill, border overlay #FFF, background #FFF, keepOriginalImageFormat

getMediaCollectionTitles(): ['images' => __('lunar::base.standard-media-definitions.collection-titles.images')]
getMediaCollectionDescriptions(): ['images' => '']
```

**Tổng cộng 4 conversion**: `small` (300x300, sharpen 10), `zoom`, `large`, `medium`.

## 10.6 `HasChannels` — pivot với scheduling

**File**: `src/Base/Traits/HasChannels.php`

### Boot
```php
public static function bootHasChannels()
{
    static::created(function (Model $model) {
        $channels = Channel::get()->mapWithKeys(fn($channel) => [
            $channel->id => [
                'enabled'   => $channel->default,
                'starts_at' => $channel->default ? now() : null,
                'ends_at'   => null,
            ],
        ]);
        $model->channels()->sync($channels);
    });
}
```
**Business rule**: khi tạo model mới, **sync TẤT CẢ channel**:
- Channel `default = true` → `enabled = true`, `starts_at = now()`
- Channel khác → `enabled = false`, `starts_at = null`

→ Model mới **chỉ hiển thị ở channel default**.

### Quan hệ
```php
public function channels()
{
    $prefix = config('lunar.database.table_prefix');
    return $this->morphToMany(Channel::class, 'channelable', "{$prefix}channelables")
        ->withPivot(['enabled', 'starts_at', 'ends_at'])
        ->withTimestamps();
}
```

**Pivot table `lunar_channelables`**:
| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint PK | |
| `channel_id` | FK → channels | |
| `channelable_type` | string | morph alias (`product`, ...) |
| `channelable_id` | bigint | |
| `enabled` | bool default false | |
| `starts_at` | datetime nullable | (đổi tên từ `published_at`) |
| `ends_at` | datetime nullable | |
| `created_at`, `updated_at` | timestamps | |

### `scheduleChannel($channel, $startsAt = null, $endsAt = null)`
```php
if ($channel instanceof Model) $channel = collect([$channel]);
DB::transaction(function () use (...) {
    $this->channels()->sync($channel->mapWithKeys(fn($c) => [
        $c->id => ['enabled' => true, 'starts_at' => $startsAt, 'ends_at' => $endsAt],
    ]));
});
```
> **LƯU Ý**: dùng `sync()` (không phải `syncWithoutDetaching()`) → **xoá các channel không có trong danh sách**.

### `activeChannels()`
```php
$this->channels()
    ->where(fn($q) => $q->whereNull('starts_at')->orWhere('starts_at', '<=', now()))
    ->where(fn($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>=', now()))
    ->whereEnabled(true);
```

### `scopeChannel($query, $channel = null, $startsAt = null, $endsAt = null)`
```php
if (blank($channel)) return $query;
if (! $startsAt) $startsAt = now();
if (! $endsAt)   $endsAt = now()->addSecond();     // ← +1s để tránh race

$channelIds = collect();
if (is_a($channel, Channel::modelClass())) $channelIds = collect([$channel->id]);
if (is_a($channel, Collection::class))     $channelIds = $channel->pluck('id');
if (is_array($channel))                    $channelIds = collect($channel)->pluck('id');

return $query->whereHas('channels', function ($relation) use ($channelIds, $startsAt, $endsAt) {
    $relation->whereIn($this->channels()->getTable().'.channel_id', $channelIds)
        ->where(fn($q) => $q->whereNull('starts_at')->orWhere('starts_at', '<=', $startsAt))
        ->where(fn($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>=', $endsAt))
        ->whereEnabled(true);
});
```

**Business rule**: `$endsAt = now()->addSecond()` — cửa sổ hiệu lực là `[now, now+1s]`. Nghĩa là một channel có `ends_at = now()` (vừa hết hạn) vẫn được coi là active trong 1 giây.

## 10.7 `HasCustomerGroups` — pivot với purchasable/visible

**File**: `src/Base/Traits/HasCustomerGroups.php`

### Boot
```php
public static function bootHasCustomerGroups(): void
{
    static::created(function (Model $model) {
        $model->customerGroups()->sync(
            CustomerGroup::get()->mapWithKeys(fn($cg) => [$cg->id => [
                'enabled'   => $cg->default,
                'starts_at' => now(),
                'ends_at'   => null,
                'visible'   => $cg->default,
                ...static::getExtraCustomerGroupPivotValues($cg),
            ]])
        );
    });
}
```
**Business rule**: sync **tất cả** customer group. Group `default = true` → `enabled = true, visible = true`. Group khác → `enabled = false, visible = false`. `starts_at = now()` cho **mọi** group.

### `getExtraCustomerGroupPivotValues(CustomerGroupContract $cg): array` (static, overridable)
Default: `[]`. Cho phép model thêm pivot value riêng (ví dụ `purchasable`).

### Pivot table `lunar_customer_group_product` (migration `2021_07_29_100041`)

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint PK | |
| `customer_group_id` | FK → customer_groups | |
| `product_id` | FK → products | |
| `enabled` | bool default false | từ `scheduling()` |
| `starts_at` | timestamp nullable | từ `scheduling()` |
| `ends_at` | timestamp nullable | từ `scheduling()` |
| `visible` | bool default **true** | |
| `purchasable` | bool default **true** | |
| `created_at`, `updated_at` | timestamps | |

> **Chú ý mâu thuẫn**: migration default `visible = true`, `purchasable = true`, nhưng `bootHasCustomerGroups` ghi `visible = $cg->default` (false cho non-default). Vậy giá trị thực tế do trait quyết định.

### `scheduleCustomerGroup($models, $starts = null, $ends = null, array $pivotData = [])`
Delegate sang `CanScheduleAvailability::schedule($this->customerGroups(), ...)`:
```php
$relation->syncWithoutDetaching(
    $this->getScheduleMapping($models, array_merge([
        'starts_at' => $starts,
        'ends_at'   => $ends,
        'enabled'   => true,
    ], $pivotData))
);
```
→ `syncWithoutDetaching` (KHÔNG xoá cái khác).

### `unscheduleCustomerGroup($models, array $pivotData = [])`
```php
syncWithoutDetaching([... ['starts_at' => null, 'ends_at' => null, 'enabled' => false], ...$pivotData])
```

### `validateScheduling(Collection $models): bool`
```php
foreach ($models as $model) {
    if (is_object($model) && ! ($model instanceof CustomerGroup)) return false;
}
return true;
```
→ Throw `SchedulingException` nếu fail.

### `applyCustomerGroupScope(Builder $query, Collection $groupIds, $startsAt, $endsAt): Builder`
```php
return $query->whereHas('customerGroups', function ($relation) use (...) {
    $relation->whereIn($this->customerGroups()->getTable().'.customer_group_id', $groupIds)
        ->where(fn($q) => $q->whereNull('starts_at')->orWhere('starts_at', '<=', $startsAt))
        ->where(fn($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>=', $endsAt))
        ->where(fn($q) => $q->where('enabled', '=', true)->orWhere('visible', '=', true));   // ← OR
});
```

**Business rule**: visibility = `enabled OR visible`. Đây là scope **hiển thị**, không phải scope **mua được**. `CartLineAvailability` dùng rule **chặt hơn** (`enabled AND purchasable AND trong thời hạn`).

### `scopeCustomerGroup($query, $customerGroup = null, $startsAt = null, $endsAt = null)`
Giống `scopeChannel` về cấu trúc: blank → no-op; default `$startsAt = now()`, `$endsAt = now()->addSecond()`.

## 10.8 `Searchable` — Laravel Scout integration

**File**: `src/Base/Traits/Searchable.php`

```php
trait Searchable
{
    use ScoutSearchable;      // Laravel\Scout\Searchable

    public function getFilterableAttributes()  { return $this->indexer()->getFilterableFields(); }
    public function searchableAs()             { return $this->indexer()->searchableAs($this); }
    public function getSortableAttributes()    { return $this->indexer()->getSortableFields(); }
    public function getScoutKey(): mixed       { return $this->indexer()->getScoutKey($this); }
    public function getScoutKeyName(): mixed   { return $this->indexer()->getScoutKeyName($this); }
    public function shouldBeSearchable()       { return $this->indexer()->shouldBeSearchable($this); }
    protected function makeAllSearchableUsing(Builder $query): Builder
                                               { return $this->indexer()->makeAllSearchableUsing($query); }

    public function indexer()
    {
        $config = config('lunar.search.indexers', []);
        return app($config[self::class] ?? ScoutIndexer::class);
    }

    public function toSearchableArray()
    {
        return $this->indexer()->toSearchableArray($this, config('scout.driver'));
    }

    public function searchableUsing()
    {
        $engines = config('lunar.search.engine_map', []);
        if (isset($engines[self::class])) {
            return app(EngineManager::class)->engine($engines[self::class]);
        }
        return app(EngineManager::class)->engine();
    }
}
```

**Business rules**:
- Mọi hành vi Scout được **delegate** cho "indexer" class.
- Indexer resolution: `config('lunar.search.indexers')[self::class]` → fallback `Lunar\Search\ScoutIndexer`.
  - **Chú ý**: `self::class` trong trait = class dùng trait (ví dụ `Lunar\Models\Product`), KHÔNG phải subclass. Nếu override model → `App\Models\Product` không có trong config → fallback `ScoutIndexer`.
- `searchableUsing()`: per-model engine override qua `config('lunar.search.engine_map')`.
- `toSearchableArray()` truyền thêm `config('scout.driver')` — nhưng `ScoutIndexer::toSearchableArray(Model $model)` chỉ nhận 1 tham số (tham số thứ 2 bị bỏ qua trong PHP).

### `Lunar\Search\ScoutIndexer` (default indexer)

```php
searchableAs(Model $model): string
    $tablePrefix = config('lunar.database.table_prefix');
    $name = str_replace($tablePrefix, '', $model->getTable());
    return config('scout.prefix').$name;

shouldBeSearchable(Model $model): bool           → true
makeAllSearchableUsing(Builder $query): Builder  → $query
getScoutKey(Model $model): mixed                 → $model->getKey()
getScoutKeyName(Model $model): mixed             → $model->getKeyName()
getSortableFields(): array                       → ['created_at', 'updated_at']
getFilterableFields(): array                     → ['__soft_deleted']

toSearchableArray(Model $model): array
    if (! $model->attribute_data) $data = $model->toArray();
    else                          $data = $this->mapSearchableAttributes($model);
    return array_merge(['id' => (string)$model->id], $data);

mapSearchableAttributes(Model $model): array
    $attributes = AttributeManifest::getSearchableAttributes($model->getMorphClass());
    $attributeData = $model->attribute_data;
    if (! $attributeData) return [];
    $data = [];
    foreach ($attributes as $attribute):
        $attributeValue = $attributeData->get($attribute->handle);
        if ($attributeValue instanceof TranslatedText):
            foreach ($attributeValue->getValue() as $locale => $text):
                $data[$attribute->handle.'_'.$locale] = $text?->getValue();
            continue;
        $data[$attribute->handle] = $model->attr($attribute->handle);
    return $data;
```

**Business rules**:
- Index name = `scout.prefix` + tên bảng **không prefix Lunar** → `products`, `product_variants`.
- `id` luôn là **string**.
- Nếu model có `attribute_data` → chỉ index các attribute **searchable**, với `TranslatedText` tách thành `{handle}_{locale}`.
- Nếu không có `attribute_data` → index toàn bộ `toArray()`.

## 10.9 `LogsActivity`

**File**: `src/Base/Traits/LogsActivity.php`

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

**Business rules**:
- Log name = `'lunar'` (tất cả activity của Lunar dùng chung).
- Log **tất cả** attribute trừ `updated_at` + `getDefaultLogExcept()` + `addActivitylogExcept()`.
- Chỉ log attribute **thay đổi** (`logOnlyDirty`).
- **Không** tạo log nếu không có thay đổi (`dontSubmitEmptyLogs`).
- `static::$logExcept` là **static per-class** — `addActivitylogExcept` gọi trên subclass không ảnh hưởng parent.

## 10.10 `HasPrices`

```php
public function prices(): MorphMany
    → morphMany(Price::modelClass(), 'priceable')

public function basePrices(): MorphMany
    → prices()->whereMinQuantity(1)->whereNull('customer_group_id')

public function priceBreaks(): MorphMany
    → prices()->where('min_quantity', '>', 1)

public function pricing(): PricingManager
    → Pricing::for($this)          // ← trả PricingManager (facade), không phải PricingResponse
```
**Chú ý**: `pricing()` trả `PricingManager` — phải gọi `->get()` để có `PricingResponse`.

## 10.11 `HasTags`

```php
public function tags(): MorphToMany
    → morphToMany(Tag::modelClass(), 'taggable', "{$prefix}taggables")->withTimestamps()

public function syncTags(Collection $tags)
    → SyncTags::dispatch($this, $tags)      // ← QUEUED, không sync ngay
```
**Business rule**: `syncTags()` **dispatch job** (bất đồng bộ). Nếu queue driver = `sync` thì chạy ngay; nếu không, tags chỉ được sync sau khi worker xử lý.

## 10.12 `HasDimensions`

```php
bootHasDimensions():
    self::retrieved(fn($model) => $model->mergeCasts([
        'length_value' => 'float', 'width_value' => 'float', 'height_value' => 'float',
        'volume_value' => 'float', 'weight_value' => 'float',
    ]));

getLengthAttribute()  → Converter::from("length.{$this->length_unit ?: 'mm'}")->value($this->length_value ?: 0)
getWidthAttribute()   → Converter::from("length.{$this->width_unit ?: 'mm'}")->value($this->width_value ?: 0)
getHeightAttribute()  → Converter::from("length.{$this->height_unit ?: 'mm'}")->value($this->height_value ?: 0)
getWeightAttribute()  → Converter::from("weight.{$this->weight_unit ?: 'kg'}")->value($this->weight_value ?: 0)
getVolumeAttribute():
    if ($this->volume_value && $this->volume_unit):
        return Converter::from("volume.{$this->volume_unit}")->to("volume.{$this->volume_unit}")->value($this->volume_value);
    // fallback: tính từ L×W×H (cm) → ml → l
    $length = $this->length->to('length.cm')->convert()->getValue();
    $width  = $this->width->to('length.cm')->convert()->getValue();
    $height = $this->height->to('length.cm')->convert()->getValue();
    return Converter::from('volume.ml')->to('volume.l')->value($length * $width * $height)->convert();
```

**Business rules**:
- Accessor `length` (không phải `length_value`) trả `MeasurementConverter` instance (fluent), không phải float.
- `volume` fallback: `L*W*H` (cm³ = ml) → convert sang lít.
- Cast float được merge **lúc retrieved** (không khai báo trong `$casts` của model).

## 10.13 `CanScheduleAvailability`

```php
abstract protected function validateScheduling(Collection $models);

protected function schedule(Relation $relation, mixed $models,
    ?DateTimeInterface $starts = null, ?DateTimeInterface $ends = null, array $pivotData = []): void
{
    $models = is_array($models) ? collect($models) : $models;
    if (! is_iterable($models)) $models = collect([$models]);
    if (! $this->validateScheduling($models)) throw new SchedulingException;

    $relation->syncWithoutDetaching($this->getScheduleMapping($models, array_merge([
        'starts_at' => $starts, 'ends_at' => $ends, 'enabled' => true,
    ], $pivotData)));
}

protected function unschedule(Relation $relation, mixed $models, array $pivotData = []): void
    // giống schedule nhưng starts_at = null, ends_at = null, enabled = false

private function getScheduleMapping(Collection $models, ?array $pivotData = null): Collection
    → $models->mapWithKeys(fn($m) => [(is_int($m) ? $m : $m->id) => $pivotData])
```

## 10.14 `HasDefaultRecord`

```php
public function scopeDefault($query, $default = true)  → $query->whereDefault($default)

public static function getDefault()
{
    $key = 'lunar_default_'.Str::snake(self::class);
    return Blink::once($key, fn() => self::query()->default(true)->first());
}
```
**Business rule**: `getDefault()` memoize trong request qua Blink. Key = `lunar_default_lunar_models_currency`. Nếu default record thay đổi trong request → cache cũ vẫn trả về.

**Áp dụng cho**: `Channel`, `Currency`, `Language`, `CustomerGroup`, `TaxClass`, `TaxZone` (những model có cột `default`).

## 10.15 `HasPersonalDetails`

```php
public function getFullNameAttribute()
{
    return trim(preg_replace('/\s+/', ' ', "{$this->title} {$this->first_name} {$this->last_name}"));
}
```
→ `$customer->full_name` = `"Mr John Smith"` (whitespace đã normalize).

## 10.16 `Traits\LunarUser` (khác `Base\LunarUser` interface)

```php
public function customers(): BelongsToMany
    → belongsToMany(Customer::class, "{$prefix}customer_user")

public function carts(): HasMany          → hasMany(Cart::class)
public function orders(): HasMany         → hasMany(Order::class)

public function latestCustomer(): ?Customer
    → customers()->orderBy('created_at','desc')->orderBy('id','desc')->first()
```

**Business rule**: `latestCustomer()` dùng `orderBy created_at DESC, id DESC` — không dùng pivot `created_at`.

## 10.17 Bảng tổng hợp traits

| Trait | Áp dụng cho | Boot hook | Tác động DB |
|---|---|---|---|
| `CachesProperties` | Cart | `retrieved` | Không (Blink in-memory) |
| `HasMacros` | hầu hết model | — | Không |
| `HasTranslations` | Product, ProductVariant, Collection, Customer, Brand, Attribute, ... | — | Không (đọc `attribute_data`) |
| `HasUrls` | Product, Collection, Brand, ... | `created`, `deleted` | INSERT/DELETE `lunar_urls` |
| `HasMedia` | Product, Collection, Brand, Asset, ProductOption, ProductOptionValue | `retrieved` | `lunar_media` |
| `HasChannels` | Product, Collection, Brand, CustomerGroup, Discount, ... | `created` | SYNC `lunar_channelables` |
| `HasCustomerGroups` | Product, Collection, Customer, CustomerGroup, Discount, ... | `created` | SYNC pivot |
| `Searchable` | Product, Collection, Brand, Customer, Order, ProductOption | Scout hooks | Search index |
| `LogsActivity` | Product, ProductVariant, Order, Cart, Discount, ... | Spatie hooks | `lunar_activity_log` |
| `HasPrices` | ProductVariant | — | Đọc `lunar_prices` |
| `HasTags` | Product | — | Dispatch job |
| `HasDimensions` | ProductVariant | `retrieved` | Không |
| `CanScheduleAvailability` | (dùng bởi HasCustomerGroups) | — | Pivot |
| `HasDefaultRecord` | Channel, Currency, Language, CustomerGroup, TaxClass, TaxZone | — | Không |
| `HasPersonalDetails` | Customer, OrderAddress, CartAddress | — | Không |
| `Traits\LunarUser` | User model của host app | — | Không |
| `HasAttributes` | Product, ProductVariant, Collection, Customer, Brand, CustomerGroup | — | Đọc `lunar_attributes` |
| `HasModelExtending` | `BaseModel` | — | Không |

---

# 11. EVENTS

## 11.1 Event class trong core (CHỈ 1)

### `Lunar\Events\PaymentAttemptEvent`

```php
class PaymentAttemptEvent
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public function __construct(
        public PaymentAuthorize $paymentAuthorize
    ) {}
}
```
**File**: `src/Events/PaymentAttemptEvent.php`

| Khía cạnh | Chi tiết |
|---|---|
| Khi nào dispatch | Sau khi payment driver `authorize()` trả `PaymentAuthorize` (trong `Managers\PaymentManager` / `PaymentTypes\AbstractPayment` — domain payments) |
| Payload | `PaymentAuthorize` DTO (`success`, `message`, `orderId`, `paymentType`) |
| Queued? | Không (event đồng bộ) |
| SerializesModels | Có — có thể queue listener |

## 11.2 Laravel framework events được Lunar lắng nghe

| Event | Listener | Hành vi |
|---|---|---|
| `Illuminate\Auth\Events\Login` | `CartSessionAuthListener::login` | Xem §11.3 |
| `Illuminate\Auth\Events\Logout` | `CartSessionAuthListener::logout` | Xem §11.3 |
| `Illuminate\Database\Events\MigrationsStarted` | 9 state class `->prepare()` | Chuẩn bị migrate |
| `Illuminate\Database\Events\MigrationsEnded` | 9 state class `->run()` | Chạy data migration |
| `Illuminate\Database\Events\NoPendingMigrations` | 9 state class `->run()` | Chạy data migration (khi không có migration mới) |

## 11.3 `CartSessionAuthListener`

**File**: `src/Listeners/CartSessionAuthListener.php`

### `login(Login $event)`
```php
if (! is_lunar_user($event->user)) return;                    // (1) guard

$currentCart = CartSession::current();

if ($currentCart && ! $currentCart->user_id) {                // (2) guest cart → associate
    CartSession::associate($currentCart, $event->user, config('lunar.cart.auth_policy'));
}

if (! $currentCart) {                                          // (3) không có cart → tìm cart của user
    $userCart = Cart::whereUserId($event->user->getKey())->active()->first();
    if ($userCart) CartSession::use($userCart);
}
```

**Business rules**:
1. Guard: user phải dùng trait `Lunar\Base\Traits\LunarUser` (kiểm tra qua `is_lunar_user()` helper → `class_uses_recursive`).
2. Guest cart (chưa có `user_id`) → `associate()` với policy từ `config('lunar.cart.auth_policy')` = `'merge'` (default) hoặc `'override'`.
3. Nếu **không** có current cart → tìm cart `active()` đầu tiên của user và set vào session.

### `logout(Logout $event)`
```php
if (is_null($event->user) || ! is_lunar_user($event->user)) return;
CartSession::forget();
```
→ `forget()` xoá cart khỏi session VÀ **soft delete cart trong DB** nếu `config('lunar.cart_session.delete_on_forget')` = true (default).

## 11.4 Model events — dual dispatch

Xem §2.9 `fireModelEvent()`. Tóm tắt:

| Model event | Dispatch 1 (Eloquent) | Dispatch 2 (Lunar) |
|---|---|---|
| `created` trên `App\Models\Product` | `eloquent.created: App\Models\Product` | `eloquent.created: Lunar\Models\Product` |
| `updated` trên `Lunar\Models\Product` (không override) | `eloquent.updated: Lunar\Models\Product` | (không dispatch thêm — `$lunarClass == static::class`) |

**Hệ quả**: listener đăng ký trên `Lunar\Models\Product` **luôn** hoạt động, bất kể app có override model hay không.

## 11.5 Events được dispatch bởi Lunar (không phải event class riêng)

Lunar dùng **observer + activity log + job dispatch** nhiều hơn là event class. Danh sách các "sự kiện nghiệp vụ" quan trọng (thuộc domain khác nhưng cần biết khi rebuild):

| Sự kiện | Cơ chế | Domain |
|---|---|---|
| Order status thay đổi | `OrderObserver::updating` → activity log `status-update` | orders |
| Transaction tạo | `TransactionObserver::created` → activity log | payments |
| Order được tạo từ cart | `CreateOrder` action (domain carts) | orders |
| Cart được merge | `MergeCart` action | carts |
| Payment authorize | `PaymentAttemptEvent` | payments |
| Product variant stock thay đổi | Không có observer (do app tự xử lý) | inventory |

---

# 12. OBSERVERS

19 observer trong `src/Observers/`. Đăng ký tại `LunarServiceProvider::registerObservers()` (18 unconditional + `MediaObserver` conditional).

## 12.1 `AddressObserver`

| Hook | Hành vi |
|---|---|
| `creating` | `ensureOnlyOneDefaultShipping()` + `ensureOnlyOneDefaultBilling()` |
| `updating` | Giống `creating` |

**`ensureOnlyOneDefaultShipping(AddressContract $address)`**:
```php
if ($address->shipping_default) {
    $other = Address::whereCustomerId($address->customer_id)
        ->where('id', '!=', $address->id)
        ->whereShippingDefault(true)->first();
    if ($other) { $other->shipping_default = false; $other->saveQuietly(); }
}
```
**Business rule**: chỉ **1** địa chỉ shipping default / customer. Địa chỉ cũ bị unset qua `saveQuietly()` (không fire event → không đệ quy).

`ensureOnlyOneDefaultBilling` tương tự với `billing_default`.

## 12.2 `CartLineObserver`

| Hook | Hành vi |
|---|---|
| `creating` | Throw `NonPurchasableItemException($cartLine->purchasable_type)` nếu `! $cartLine->purchasable instanceof Purchasable` |
| `updating` | Giống `creating` |

**Message**: `The ":class" model does not implement the purchasable interface.`

## 12.3 `ChannelObserver`

| Hook | Hành vi |
|---|---|
| `created` | `ensureOnlyOneDefault()` |
| `updated` | `ensureOnlyOneDefault()` |
| `deleted` | no-op |
| `forceDeleted` | no-op |

`ensureOnlyOneDefault`: nếu `$channel->default` → tìm channel khác `default = true` → set `false` + `saveQuietly()`.

## 12.4 `CollectionObserver`

| Hook | Hành vi |
|---|---|
| `updated` | `UpdateProductPositions::dispatch($collection)` |
| `deleting` | `products()->detach()`, `channels()->detach()`, `urls()->delete()`, `customerGroups()->detach()`, `discounts()->detach()` |

**Business rule**: mọi update collection (kể cả đổi tên) đều dispatch job sắp xếp lại product positions — **trừ khi** `collection.sort == 'custom'` (job tự check).

## 12.5 `CurrencyObserver`

| Hook | Hành vi |
|---|---|
| `created` | `ensureOnlyOneDefault()` + `CreateCurrencyPrices::dispatch($currency)` |
| `updated` | `ensureOnlyOneDefault()`; nếu `$currency->default && $currency->sync_prices` → `updateQuietly(['sync_prices' => false])` |
| `deleted` | no-op |
| `deleting` | `$currency->prices()->delete()` |
| `forceDeleted` | no-op |

**Business rule đặc biệt**: currency **default** không được có `sync_prices = true` — observer tự tắt. Lý do: default currency là nguồn, không phải đích sync.

## 12.6 `CustomerGroupObserver`

| Hook | Hành vi |
|---|---|
| `created` | `ensureOnlyOneDefault()` |
| `updated` | `ensureOnlyOneDefault()` |
| `deleted`/`forceDeleted` | no-op |

Dùng `CustomerGroup::withoutEvents(fn() => ...->update(['default' => false]))` — mass update, không fire event.

## 12.7 `CustomerObserver`

| Hook | Hành vi |
|---|---|
| `deleting` | `carts()->update(['customer_id' => null])`; `orders()->update(['customer_id' => null])`; `addresses()->delete()`; `customerGroups()->detach()`; `discounts()->detach()`; `users()->detach()` |

**Business rule**: xoá customer **KHÔNG** xoá cart/order — chỉ null hoá FK. Address thì **xoá thật** (thuộc sở hữu customer).

## 12.8 `DiscountObserver`

| Hook | Hành vi |
|---|---|
| `deleting` | `brands()->detach()`, `collections()->detach()`, `customerGroups()->detach()`, `customers()->detach()`, `discountables()->delete()`, `users()->detach()` |

## 12.9 `LanguageObserver`

| Hook | Hành vi |
|---|---|
| `created` | `ensureOnlyOneDefault()` |
| `updated` | `ensureOnlyOneDefault()` |
| `deleting` | `DB::transaction(fn() => $language->urls()->delete())` |
| `forceDeleted` | no-op |

**Business rule**: xoá language → xoá **tất cả URL** thuộc language đó (trong transaction).

## 12.10 `MediaObserver`

**Đăng ký có điều kiện**: chỉ khi `config('media-library.media_model')` tồn tại.

| Hook | Hành vi |
|---|---|
| `created` | `ensureOnlyOnePrimary($media)` |
| `updated` | `ensureOnlyOnePrimary($media)` |
| `deleted` | `ensureOnlyOnePrimary($media, isDelete: true)` |

**`ensureOnlyOnePrimary(Media $media, bool $isDelete = false)`** (MediaObserver.php:24-74):

```
1. if (config('lunar.media.collection') !== $media->collection_name) return;   // chỉ áp dụng collection 'images'
2. $owner = $media->model()->first(); if (blank($owner)) return;
3. if (! $isDelete && $media->getCustomProperty('primary')):
       // media này vừa được set primary → unset primary của tất cả media khác
       $owner->getMedia($collection)
           ->reject(fn($m) => $m->id == $media->id || $m->getCustomProperty('primary') === false)
           ->each(fn($m) => $m->setCustomProperty('primary', false)->saveQuietly());
       return;
4. $collection = $owner->getMedia($collection)->reject(fn($m) => $m->id == $media->id);
   $primaryCollection = $collection->filter(fn($m) => $m->getCustomProperty('primary') === true);
5. if ($isDelete && $collection->isEmpty()) return;
6. if ($collection->isEmpty()):
       $media->refresh()->setCustomProperty('primary', true)->saveQuietly();
       return;
7. if ($primaryCollection->isEmpty()):
       $collection->first()->setCustomProperty('primary', true)->saveQuietly();
       return;
8. $first = $primaryCollection->first();
   $first->setCustomProperty('primary', true)->saveQuietly();
   $primaryCollection->reject(fn($m) => $m->id == $first->id)
       ->each(fn($m) => $m->setCustomProperty('primary', false)->saveQuietly());
```

**Business rules**:
- Chỉ áp dụng cho collection `config('lunar.media.collection')` (default `'images'`).
- Luôn đảm bảo **đúng 1** media `primary = true` trong collection.
- Khi xoá media primary → promote media khác lên primary.
- Khi collection rỗng → set media hiện tại làm primary.

## 12.11 `OrderLineObserver`

| Hook | Hành vi |
|---|---|
| `creating` | Validate purchasable morph |
| `updating` | Validate purchasable morph |

```php
if ($orderLine->purchasable_type === null) return;     // ← self-describing line (shipping, ad-hoc)

$purchasableModel = class_exists($orderLine->purchasable_type)
    ? $orderLine->purchasable_type
    : Relation::getMorphedModel($orderLine->purchasable_type);

if (! $purchasableModel || ! in_array(Purchasable::class, class_implements($purchasableModel, true))) {
    throw new NonPurchasableItemException($purchasableModel);
}
```
**Business rule**: `purchasable_type === null` → bỏ qua (dùng cho shipping line và ad-hoc charge line).

## 12.12 `OrderObserver`

| Hook | Hành vi |
|---|---|
| `updating` | Nếu `status` thay đổi → activity log |

```php
if ($order->getOriginal('status') != $order->status) {
    activity()
        ->causedBy(auth()->user())
        ->performedOn($order)
        ->event('status-update')
        ->withProperties(['new' => $order->status, 'previous' => $order->getOriginal('status')])
        ->log('status-update');
}
```

## 12.13 `PriceObserver`

**Implements `ShouldHandleEventsAfterCommit`** → chạy sau khi transaction commit.

| Hook | Hành vi |
|---|---|
| `created` | Nếu `$price->currency->default && hasCurrenciesToSync($price)` → `SyncPriceCurrencies::dispatch($price)` |
| `updated` | Giống `created` |

```php
protected function hasCurrenciesToSync(Price $price): bool
{
    return Currency::where('id', '!=', $price->currency_id)
        ->where('sync_prices', true)->exists();
}
```

**Business rule**: chỉ sync khi giá thuộc **default currency** VÀ có ít nhất 1 currency khác bật `sync_prices`.

## 12.14 `ProductObserver`

| Hook | Hành vi |
|---|---|
| `deleting` | Nếu `isForceDeleting()`: force delete variants (withTrashed), detach collections/customerGroups/productOptions/channels/tags, delete urls. Luôn: `associations()->delete()`, `inverseAssociations()->delete()` |

**Business rule**: soft delete product **KHÔNG** xoá gì ngoài associations. Force delete → xoá toàn bộ graph.

## 12.15 `ProductOptionObserver`

| Hook | Hành vi |
|---|---|
| `deleting` | `products()->detach()`; `values()->each(fn($v) => $v->delete())` |

## 12.16 `ProductOptionValueObserver`

| Hook | Hành vi |
|---|---|
| `deleting` | `variants()->detach()` |

## 12.17 `ProductVariantObserver`

| Hook | Hành vi |
|---|---|
| `deleting` | Nếu `isForceDeleting()`: `prices()->delete()`, `values()->detach()`, `images()->detach()` |

## 12.18 `TransactionObserver`

| Hook | Hành vi |
|---|---|
| `created` | Activity log trên `$transaction->order` |

```php
activity()
    ->causedBy(auth()->user())
    ->performedOn($transaction->order)
    ->event($transaction->type)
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

## 12.19 `UrlObserver`

| Hook | Hành vi |
|---|---|
| `created` | `ensureOnlyOneDefault()` |
| `updated` | `ensureOnlyOneDefault()` |
| `deleted` | Nếu `$url->default` → promote URL khác cùng `(element_type, element_id, language_id)` lên default |

**`ensureOnlyOneDefault`**: scope theo `(element_type, element_id, language_id)` — **không** phải global. Mỗi element có thể có 1 default URL **cho mỗi language**.

## 12.20 Bảng tổng hợp observers

| Observer | Model | Hooks | Tác động |
|---|---|---|---|
| `AddressObserver` | Address | creating, updating | Unset default khác |
| `CartLineObserver` | CartLine | creating, updating | Throw nếu không Purchasable |
| `ChannelObserver` | Channel | created, updated | Unset default khác |
| `CollectionObserver` | Collection | updated, deleting | Dispatch job; detach |
| `CurrencyObserver` | Currency | created, updated, deleting | Unset default; dispatch job; xoá prices |
| `CustomerGroupObserver` | CustomerGroup | created, updated | Unset default khác |
| `CustomerObserver` | Customer | deleting | Null FK; xoá address; detach |
| `DiscountObserver` | Discount | deleting | Detach/delete relations |
| `LanguageObserver` | Language | created, updated, deleting | Unset default; xoá urls |
| `MediaObserver` | media model | created, updated, deleted | Duy trì primary |
| `OrderLineObserver` | OrderLine | creating, updating | Throw nếu không Purchasable |
| `OrderObserver` | Order | updating | Activity log status |
| `PriceObserver` | Price | created, updated | Dispatch sync job (after commit) |
| `ProductObserver` | Product | deleting | Force-delete graph |
| `ProductOptionObserver` | ProductOption | deleting | Detach + xoá values |
| `ProductOptionValueObserver` | ProductOptionValue | deleting | Detach variants |
| `ProductVariantObserver` | ProductVariant | deleting | Force-delete graph |
| `TransactionObserver` | Transaction | created | Activity log |
| `UrlObserver` | Url | created, updated, deleted | Duy trì default per language |

---

# 13. JOBS

9 file trong `src/Jobs/`. Tất cả implement `ShouldQueue`, dùng `Dispatchable`, `InteractsWithQueue`, `Queueable`, `SerializesModels`, và **`protected $tries = 1`**.

> **Không job nào override `$queue`** → tất cả dùng queue default của app.
> **Không job nào override `$backoff`/`$timeout`/`$maxExceptions`**.

## 13.1 `Lunar\Jobs\SyncTags`

```php
class SyncTags implements ShouldQueue
{
    protected $tries = 1;
    protected Model $model;
    protected Collection $tags;

    public function __construct(Model $model, Collection $tags)
    public function handle()
    {
        DB::transaction(function () {
            $tagIds = [];
            $this->tags->map(fn($tag) => Str::upper($tag))
                ->each(function ($tag) use (&$tagIds) {
                    $model = Tag::firstOrCreate(['value' => $tag]);
                    $tagIds[] = $model->id;
                });
            $this->model->tags()->sync($tagIds);
        });
    }
}
```

| Khía cạnh | Chi tiết |
|---|---|
| Dispatch từ | `Traits\HasTags::syncTags(Collection $tags)` |
| Payload | `Model $model`, `Collection $tags` (array of string) |
| Retry | 1 lần |
| Transaction | Có |
| Business rule | Uppercase tag trước `firstOrCreate` để khớp collation case-sensitive; `sync()` xoá tag cũ không có trong list |

## 13.2 `Lunar\Jobs\Collections\RebuildCollectionTree`

```php
public function __construct(array $newTree, array $currentTree, ?CollectionContract $parent = null)
public function handle()
{
    DB::transaction(function () {
        if ($this->parent) {
            Collection::rebuildSubtree($this->parent, collect($this->newTree)->map(fn($v) => ['id' => $v['id']])->toArray());
            return;
        }
        foreach ($this->newTree as $row) {
            $index = collect($this->currentTree)->search(fn($node) => $node['id'] == $row['id']);
            $out = array_splice($this->currentTree, $index, 1);
            array_splice($this->currentTree, $row['order'] - 1, 0, $out);
        }
        Collection::rebuildTree($this->currentTree);
    });
}
```
| Khía cạnh | Chi tiết |
|---|---|
| Dispatch từ | Admin panel (drag-drop collection tree) |
| Payload | `newTree: [{id, order}]`, `currentTree: [{id, ...}]`, `parent?: Collection` |
| Business rule | `$parent` có → rebuild subtree; không → sắp xếp lại `currentTree` theo `order` rồi rebuild toàn bộ |

## 13.3 `Lunar\Jobs\Collections\UpdateProductPositions`

```php
public function __construct(CollectionContract $collection)
public function handle()
{
    if ($this->collection->sort == 'custom') return;      // ← skip
    DB::transaction(function () {
        $products = app(SortProducts::class)->execute($this->collection);
        $productSync = $products->values()->mapWithKeys(fn($p, $i) => [$p->id => ['position' => $i + 1]]);
        $this->collection->products()->sync($productSync);
    });
}
```
| Khía cạnh | Chi tiết |
|---|---|
| Dispatch từ | `CollectionObserver::updated` |
| Payload | `CollectionContract $collection` |
| Business rule | Skip nếu `sort == 'custom'`; position bắt đầu từ **1**; `sync()` xoá product không còn trong collection |

## 13.4 `Lunar\Jobs\Currencies\CreateCurrencyPrices`

```php
public function __construct(public Currency $currency)
public function handle()
{
    $default = \Lunar\Models\Currency::where('default', true)->first();

    if ($default->id == $this->currency->id) {
        // currency mới được set default → tìm currency vừa bị unset default
        $default = \Lunar\Models\Currency::whereBetween('updated_at', [now()->subSeconds(15), now()])
            ->whereDefault(false)->first();
    }

    if (! $default || $default->id == $this->currency->id) return;

    (new \Lunar\Actions\Currencies\CreateCurrencyPrices)->handle($this->currency, $default);
}
```
| Khía cạnh | Chi tiết |
|---|---|
| Dispatch từ | `CurrencyObserver::created` |
| Payload | `Currency $currency` |
| Business rule | Nếu currency mới là default → tìm currency vừa bị unset default trong **15 giây** gần nhất để làm nguồn giá |
| Edge case | `$default` có thể `null` → `$default->id` gây **Error**. Xem §23. |

## 13.5 `Lunar\Jobs\Currencies\SyncPriceCurrencies`

```php
public function __construct(protected Price $price)
public function handle()
{
    $currencies = Currency::where('id', '!=', $this->price->currency_id)->where('sync_prices', true)->get();

    foreach ($currencies as $currency) {
        $priceCounterpart = \Lunar\Models\Price::where('priceable_id', $this->price->priceable_id)
            ->where('priceable_type', $this->price->priceable_type)
            ->where('currency_id', $currency->id)
            ->where('id', '!=', $this->price->id)
            ->where('min_quantity', $this->price->min_quantity)
            ->where('customer_group_id', $this->price->customer_group_id)
            ->first();

        if (! $priceCounterpart) {
            $priceCounterpart = (new \Lunar\Models\Price)->forceFill([
                ...Arr::except($this->price->getAttributes(), ['id']),
                'currency_id' => $currency->id,
                'price' => $this->price->price->value * $currency->exchange_rate,
                'compare_price' => $this->price->compare_price->value * $currency->exchange_rate,
            ]);
            $priceCounterpart->saveQuietly();
            continue;
        }

        $priceCounterpart->price = $this->price->price->value * $currency->exchange_rate;
        $priceCounterpart->compare_price = $this->price->compare_price->value * $currency->exchange_rate;
        $priceCounterpart->saveQuietly();
    }
}
```
| Khía cạnh | Chi tiết |
|---|---|
| Dispatch từ | `PriceObserver::created`/`updated` |
| Payload | `Price $price` |
| Business rule | Match counterpart theo `(priceable_id, priceable_type, currency_id, min_quantity, customer_group_id)`; giá = `value * exchange_rate` (**không round**) |
| `saveQuietly()` | Không fire observer → tránh vòng lặp vô hạn |

## 13.6 `Lunar\Jobs\Orders\MarkAsNewCustomer`

```php
public function __construct($orderId)
public function handle()
{
    DB::transaction(function () {
        $order = Order::find($this->orderId);
        if (! $order) return;

        $billingAddress = $order->billingAddress;
        if (! $billingAddress) return;

        $ordersTable = (new Order)->getTable();

        $previousOrder = OrderAddress::where('order_id', '!=', $order->id)
            ->whereType('billing')
            ->whereContactEmail($billingAddress->contact_email)
            ->whereNotNull('contact_email')
            ->join($ordersTable, "{$ordersTable}.id", '=', 'order_id')
            ->where('placed_at', '<', $order->placed_at ?: $order->created_at)
            ->first();

        $order->new_customer = ! $previousOrder;
        $order->saveQuietly();
    });
}
```
| Khía cạnh | Chi tiết |
|---|---|
| Dispatch từ | `Actions\Carts\CreateOrder` (domain carts) + `lunar:orders:sync-new` command |
| Payload | `$orderId` (int) |
| Business rule | `new_customer = true` nếu **không** tìm thấy order trước đó cùng `billing.contact_email` với `placed_at` sớm hơn |
| Fallback | `$order->placed_at ?: $order->created_at` nếu order là draft |

## 13.7 `Lunar\Jobs\Products\Associations\Associate`

```php
public function __construct(ProductContract $product, mixed $targets, ProvidesProductAssociationType|string $type)
public function handle()
{
    DB::transaction(function () {
        $this->product->associations()->createMany(
            $this->targets->map(fn($model) => [
                'product_target_id' => $model->id,
                'type' => is_string($this->type) ? $this->type : $this->type->value,
            ])
        );
    });
}
```
| Khía cạnh | Chi tiết |
|---|---|
| Dispatch từ | Admin product association form |
| Payload | `Product`, `targets` (model|array|Collection), `type` (enum hoặc string) |
| Business rule | Không dedupe — gọi 2 lần sẽ tạo 2 row |

## 13.8 `Lunar\Jobs\Products\Associations\Dissociate`

```php
public function __construct(ProductContract $product, Collection|BaseModel|array $targets, ProvidesProductAssociationType|string|null $type = null)
public function handle()
{
    DB::transaction(function () {
        $query = $this->product->associations()->whereIn('product_target_id', $this->targets->pluck('id'))
            ->when($this->type, fn($q) => $q->where('type', is_string($this->type) ? $this->type : $this->type->value));
        $query->delete();
    });
}
```
| Khía cạnh | Chi tiết |
|---|---|
| Payload | `Product`, `targets`, `type?` (null = xoá mọi type) |

## 13.9 `Lunar\Jobs\SendOrderConfirmation` — **STUB**

**File**: `src/Jobs/SendOrderConfirmation.php`
```php
// Holding file, just to remember project structure ideas.
```
**Không phải class PHP hợp lệ.** Không được dispatch ở đâu. Đây là file placeholder.

## 13.10 Bảng tổng hợp jobs

| Job | Queue | Tries | Transaction | Dispatch từ |
|---|---|---|---|---|
| `SyncTags` | default | 1 | có | `HasTags::syncTags()` |
| `Collections\RebuildCollectionTree` | default | 1 | có | Admin |
| `Collections\UpdateProductPositions` | default | 1 | có | `CollectionObserver::updated` |
| `Currencies\CreateCurrencyPrices` | default | 1 | không | `CurrencyObserver::created` |
| `Currencies\SyncPriceCurrencies` | default | 1 | không | `PriceObserver` |
| `Orders\MarkAsNewCustomer` | default | 1 | có | `CreateOrder`, `lunar:orders:sync-new` |
| `Products\Associations\Associate` | default | 1 | có | Admin |
| `Products\Associations\Dissociate` | default | 1 | có | Admin |
| `SendOrderConfirmation` | — | — | — | **STUB, không dùng** |

---

# 14. CONSOLE COMMANDS

7 command đăng ký trong `LunarServiceProvider::boot()`.

## 14.1 `lunar:install` — `Console\InstallLunar`

**Signature**: `lunar:install`
**Description**: Install the Lunar

### Flow
```
1. info('Installing Lunar...')
2. info('Publishing configuration...')
   if (! configExists('lunar')):
       publishConfiguration()                        // vendor:publish --tag=lunar
   else if (confirm('Config file already exists. Do you want to overwrite it?', false)):
       publishConfiguration(forcePublish: true)      // + --force
   else:
       info('Existing configuration was not overwritten')

3. if (confirm('Run database migrations?')): $this->call('migrate')

4. DB::transaction(...):
   a. if (class_exists(Staff::class) && ! Staff::whereAdmin(true)->exists()):
          info('First create a lunar admin user'); call('lunar:create-admin')
   b. if (! Country::count()):      call('lunar:import:address-data')
   c. if (! Channel::whereDefault(true)->exists()):
          Channel::create(['name'=>'Webstore','handle'=>'webstore','default'=>true,'url'=>'http://localhost'])
   d. if (! Language::count()):
          Language::create(['code'=>'en','name'=>'English','default'=>true])
   e. if (! Currency::whereDefault(true)->exists()):
          Currency::create(['code'=>'USD','name'=>'US Dollar','exchange_rate'=>1,
                            'decimal_places'=>2,'default'=>true,'enabled'=>true])
   f. if (! CustomerGroup::whereDefault(true)->exists()):
          CustomerGroup::create(['name'=>'Retail','handle'=>'retail','default'=>true])
   g. if (! CollectionGroup::count()):
          CollectionGroup::create(['name'=>'Main','handle'=>'main'])
   h. if (! TaxClass::count()):
          TaxClass::create(['name'=>'Default Tax Class','default'=>true])
   i. if (! TaxZone::count()):
          $taxZone = TaxZone::create(['name'=>'Default Tax Zone','zone_type'=>'country',
                                      'price_display'=>'tax_exclusive','default'=>true,'active'=>true])
          $taxZone->countries()->createMany(Country::get()->map(fn($c) => ['country_id' => $c->id]))
   j. if (! Attribute::count()):
          - AttributeGroup 'Details' cho Product (handle 'details', position 1)
          - AttributeGroup 'Details' cho Collection (handle 'collection_details', position 1)
          - Attribute product/name (TranslatedText, required, system, section 'main', position 1, richtext false)
          - Attribute product/description (TranslatedText, not required, section 'main', position 2, richtext true)
          - Attribute collection/name (TranslatedText, required, system, section 'main', position 1, richtext false)
          - Attribute collection/description (TranslatedText, not required, section 'main', position 2, richtext true)
   k. if (! ProductType::count()):
          $type = ProductType::create(['name' => 'Stock'])
          $type->mappedAttributes()->attach(Attribute::whereAttributeType(Product::morphName())->pluck('id'))

5. info('Publishing Filament assets'); call('filament:assets')
6. info('Lunar is now installed 🚀')
7. if (confirm('Would you like to show some love by giving us a star on GitHub?')):
       open https://github.com/lunarphp/lunar theo OS (Darwin/Linux/Windows)
```

### Helper methods
| Method | Hành vi |
|---|---|
| `configExists($fileName): bool` | `File::isDirectory(config_path($fileName))` và có ít nhất 1 file |
| `shouldOverwriteConfig(): bool` | `confirm('Config file already exists. Do you want to overwrite it?', false)` |
| `publishConfiguration(bool $forcePublish = false)` | `call('vendor:publish', ['--tag' => 'lunar', '--force' => true nếu force])` |

> **Lưu ý**: `Staff` là class của `packages/admin` (`Lunar\Admin\Models\Staff`). Nếu admin package không cài → `class_exists` false → bỏ qua bước tạo admin.

## 14.2 `lunar:addons:discover` — `Console\Commands\AddonsDiscover`

```php
protected $signature = 'lunar:addons:discover';
protected $description = 'Rebuild the cached addon package manifest';

public function handle(Manifest $manifest)
{
    $manifest->build();
    foreach (array_keys($manifest->manifest) as $package) {
        $this->components->info("Discovered Addon: <info>{$package}</info>");
    }
    $this->components->info('Addon manifest generated successfully.');
    return self::SUCCESS;
}
```
→ Rebuild `bootstrap/cache/lunar_addons.php`.

## 14.3 `lunar:import:address-data` — `Console\Commands\Import\AddressData`

```php
protected $signature = 'lunar:import:address-data';
protected $description = 'Import address data';

public function handle()
{
    $existing = Country::pluck('iso3');

    // HTTP (không phải HTTPS) do thiếu CA certs ở một số môi trường
    $countries = Http::get('http://data.lunarphp.io/countries+states.json')->object();

    $newCountries = collect($countries)->filter(fn($c) => ! $existing->contains($c->iso3));
    if (! $newCountries->count()) { info('There are no new countries to import'); return SUCCESS; }

    progress('Importing Countries and States', $newCountries, function ($country, Progress $progress) {
        $model = Country::create([
            'name' => $country->name, 'iso3' => $country->iso3, 'iso2' => $country->iso2,
            'phonecode' => $country->phone_code, 'capital' => $country->capital,
            'currency' => $country->currency, 'native' => $country->native,
            'emoji' => $country->emoji, 'emoji_u' => $country->emojiU,
        ]);
        $states = collect($country->states)->map(fn($s) => ['name' => $s->name, 'code' => $s->state_code]);
        $model->states()->createMany($states->toArray());
        $progress->advance();
    });

    info('Countries and States imported successfully');
    return SUCCESS;
}
```

**Business rules**:
- **Idempotent**: chỉ import country có `iso3` chưa tồn tại.
- Dùng **HTTP** (không HTTPS) — quyết định có chủ đích do thiếu CA bundle.
- Không update country đã tồn tại (chỉ insert mới).

## 14.4 `lunar:search:index` — `Console\Commands\ScoutIndexerCommand`

```php
protected $signature = 'lunar:search:index
    {models?* : Model or space-separated list of Models for indexing.}
    {--ignore : If informed, only uses the models listed in the command call for indexing, ignoring the Models present in the config file.}
    {--refresh : If informed, the records will be delete before indexing. Can\'t be used with the [--flush] option.}
    {--flush : If informed, does not index the records, just deletes them. Can\'t be used with the [--refresh] option.}';
```

### Flow
```
1. if (--flush && --refresh): error("You can't use the [--refresh] and [--flush] options together."); return FAILURE
2. if (config('scout.driver') == 'meilisearch'):
       if (! app has 'lunar:meilisearch:setup'):
           warn('Laravel scout config to use meilisearch driver, you would like to install and setup lunarphp/meilisearch package.')
3. $searchables = config('lunar.search.models', [])
4. if (--ignore):
       if (empty(models argument)): error('No model passed on call') + info(...); return FAILURE
       else: indexer(models)
   else:
       $diff = array_diff(models, $searchables)
       $models = array_merge($diff, $searchables)
       indexer($models)
5. return SUCCESS
```

### `indexer(array $models)`
```php
foreach ($models as $model) {
    if (--flush || --refresh):
        warn("Deleting [$model] records from the index.");
        call('scout:flush', ['model' => $model]);
    if (! --flush):
        call('scout:import', ['model' => $model]);
}
```

**Business rules**:
- `--refresh` = flush + import
- `--flush` = chỉ flush
- Không option = chỉ import (upsert)
- `--ignore` yêu cầu ít nhất 1 model argument

## 14.5 `lunar:migrate:getcandy` — `Console\Commands\MigrateGetCandy`

```php
protected $signature = 'lunar:migrate:getcandy';
protected $description = 'Migrate GetCandy into Lunar';
```

### Flow
```
1. $tableNames = Schema::getTableListing()
   $tables      = filter(str_contains('getcandy_'))
   $lunarTables = filter(str_contains('lunar_'))

2. if ($tables->count() && ! $lunarTables->count()):
       migrateTableNames($tables)

3. info('Updating Polymorphic relationships')
   $prefix = config('lunar.database.table_prefix')
   $tables = [
       'media'                    => ['model_type'],
       "{$prefix}urls"            => ['element_type'],
       "{$prefix}taggables"       => ['taggable_type'],
       "{$prefix}prices"          => ['priceable_type'],
       "{$prefix}order_lines"     => ['purchasable_type'],
       "{$prefix}channelables"    => ['channelable_type'],
       "{$prefix}cart_lines"      => ['purchasable_type'],
       "{$prefix}attributes"      => ['attribute_type', 'type'],
       "{$prefix}attribute_groups"=> ['attributable_type'],
       "{$prefix}attributables"   => ['attributable_type'],
   ]
   foreach: DB::transaction(update column = REPLACE(column, 'GetCandy', 'Lunar'))

4. info('Updating attribute data')
   foreach (['products','product_variants','customers','collections'] as $table):
       DB::table($prefix.$table)->update(['attribute_data' => REPLACE(attribute_data, 'GetCandy', 'Lunar')])

5. return SUCCESS
```

### `migrateTableNames($tables)`
```
1. Đọc migration filenames từ core + admin (nếu tồn tại)
2. DB::table('migrations')->whereIn('migration', $migrations)->delete()   // xoá record migration cũ
3. call('migrate')                                                        // chạy lại
4. Schema::disableForeignKeyConstraints()
5. foreach ($tables as $old):
       $new = str_replace('getcandy_', 'lunar_', $old)
       if (! Schema::hasTable($old) || ! Schema::hasTable($new)) continue
       if ($old == 'getcandy_products' && hasColumn('getcandy_products','brand')):
           insert distinct brands vào lunar_brands
       chunk(100) copy rows từ $old → $new, map 'brand' → 'brand_id'
6. Schema::enableForeignKeyConstraints()
7. info('Migration finished, you can safely delete the old getcandy_ tables.')
```

## 14.6 `lunar:orders:sync-new` — `Console\Commands\Orders\SyncNewCustomerOrders`

```php
protected $signature = 'lunar:orders:sync-new';
protected $description = 'Updates historic orders to whether they were a new customer or not.';

public function handle(): void
{
    Order::orderBy('id')->chunk(500, function ($orders) {
        foreach ($orders as $order) {
            MarkAsNewCustomer::dispatch($order->id);
        }
    });
    exit(self::SUCCESS);      // ← dùng exit() thay vì return
}
```
**Business rule**: dispatch job cho **mọi** order, chunk 500. Dùng `exit()` (không phải `return`) — chấm dứt process ngay.

## 14.7 `lunar:prune:carts` — `Console\Commands\PruneCarts`

```php
protected $signature = 'lunar:prune:carts';
protected $description = 'Prune the carts table';

public function handle()
{
    info('Beginning prune');
    $query = Cart::withTrashed();
    app(Pipeline::class)->send($query)
        ->through(config('lunar.cart.prune_tables.pipelines', []))
        ->then(function ($query) {
            $query->chunk(200, fn($carts) => $carts->each(fn($cart) => $this->pruneCart($cart)));
        });
    info('Prune complete');
}

public function pruneCart(Cart $cart)
{
    Cart::withTrashed()->where('merged_id', $cart->id)->get()
        ->each(fn($merged) => $this->pruneCart($merged));       // đệ quy
    $cart->lines()->delete();
    $cart->addresses()->delete();
    $cart->delete();                                            // soft delete
}
```

**Business rule**: chỉ chạy tự động nếu `config('lunar.cart.prune_tables.enabled')` = true (schedule daily). Nếu không, phải gọi thủ công.

## 14.8 Bảng tổng hợp commands

| Command | Class | Signature args | Idempotent | Auto-scheduled |
|---|---|---|---|---|
| `lunar:install` | `InstallLunar` | — | Có | Không |
| `lunar:addons:discover` | `AddonsDiscover` | — | Có | Không |
| `lunar:import:address-data` | `Import\AddressData` | — | Có | Không |
| `lunar:search:index` | `ScoutIndexerCommand` | `{models?*}`, `--ignore`, `--refresh`, `--flush` | Có | Không |
| `lunar:migrate:getcandy` | `MigrateGetCandy` | — | Không (destructive) | Không |
| `lunar:orders:sync-new` | `Orders\SyncNewCustomerOrders` | — | Có | Không |
| `lunar:prune:carts` | `PruneCarts` | — | Có | **Có** (daily, nếu enabled) |

---

# 15. EXCEPTIONS

22 file trong `src/Exceptions/`.

## 15.1 Hierarchy

```
\Exception
└── Lunar\Exceptions\LunarException                    (base, không override gì)
    ├── CartLineIdMismatchException
    ├── CustomerNotBelongsToUserException
    ├── DisallowMultipleCartOrdersException            (__construct() set message)
    ├── FieldTypeException
    ├── FingerprintMismatchException
    ├── InvalidCartLineQuantityException
    ├── InvalidDataTypeValueException
    ├── InvalidPaymentTypeException
    ├── MaximumCartLineQuantityException
    ├── MissingCurrencyPriceException
    ├── NonPurchasableItemException                    (__construct(string $classname))
    ├── SchedulingException
    ├── Carts\CartException                            (__construct(MessageBag))
    │   ├── BillingAddressIncompleteException
    │   ├── BillingAddressMissingException
    │   ├── OrderExistsException
    │   ├── ShippingAddressIncompleteException
    │   ├── ShippingAddressMissingException
    │   └── ShippingOptionMissingException
    └── FieldTypes\FieldTypeMissingException           (__construct(string $classname))
    └── FieldTypes\InvalidFieldTypeException           (__construct(string $classname))
```

## 15.2 Bảng đầy đủ: class → khi nào throw → message

| Exception | Throw ở đâu | Message |
|---|---|---|
| `LunarException` | (base, không throw trực tiếp) | — |
| `CartLineIdMismatchException` | `Actions\Carts\UpdateCartLine` (domain carts) khi `$cartLine->cart_id != $cart->id` | `lunar::exceptions.cart_line_id_mismatch` = `This cart line does not belong to this cart` |
| `CustomerNotBelongsToUserException` | `Models\Cart::associate($user, $policy)` khi policy yêu cầu customer thuộc user | (không có message mặc định — throw không message) |
| `DisallowMultipleCartOrdersException` | `Actions\Carts\CreateOrder` khi `cart.hasCompletedOrders() && ! allowMultiple` | `lunar::exceptions.disallow_multiple_cart_orders` = `Carts can only have one order associated to them.` |
| `FieldTypeException` | `FieldTypes\*::setValue()` khi sai kiểu; `Casts\AsAttributeData::get()` khi class không implement FieldType | Nhiều message khác nhau, xem §3.4 |
| `FingerprintMismatchException` | `Actions\Carts\CreateOrder` khi `order.fingerprint != cart.fingerprint()` | (không message mặc định) |
| `InvalidCartLineQuantityException` | (không dùng trực tiếp — `CartLineQuantity` validator dùng translation) | `lunar::exceptions.invalid_cart_line_quantity` |
| `InvalidDataTypeValueException` | `DataTypes\Price::__construct()` khi `! is_int($value)` | `Value was "<type>" expected "int"` |
| `InvalidPaymentTypeException` | `Managers\PaymentManager` khi driver không hợp lệ | (không message mặc định) |
| `MaximumCartLineQuantityException` | (không dùng trực tiếp) | `lunar::exceptions.maximum_cart_line_quantity` |
| `MissingCurrencyPriceException` | `Managers\PricingManager::get()` khi không có price cho currency | `lunar::exceptions.missing_currency_price` = `No price for currency ":currency" exists` (message không được set trong exception — chỉ có key) |
| `NonPurchasableItemException` | `Observers\CartLineObserver`, `Observers\OrderLineObserver` | `lunar::exceptions.non_purchasable_item` = `The ":class" model does not implement the purchasable interface.` |
| `SchedulingException` | `Traits\CanScheduleAvailability::schedule()/unschedule()` khi `validateScheduling()` false | (không message mặc định) |
| `Carts\CartException` | `Validation\BaseValidator::fail()` | Tổng hợp từ MessageBag, xem §15.3 |
| `Carts\BillingAddressIncompleteException` | (không dùng trực tiếp — reserved) | `lunar::exceptions.carts.billing_incomplete` |
| `Carts\BillingAddressMissingException` | (không dùng trực tiếp — reserved) | `lunar::exceptions.carts.billing_missing` |
| `Carts\OrderExistsException` | (không dùng trực tiếp — reserved) | `lunar::exceptions.carts.order_exists` |
| `Carts\ShippingAddressIncompleteException` | (không dùng trực tiếp — reserved) | (không có key riêng) |
| `Carts\ShippingAddressMissingException` | (không dùng trực tiếp — reserved) | `lunar::exceptions.carts.shipping_missing` |
| `Carts\ShippingOptionMissingException` | (không dùng trực tiếp — reserved) | `lunar::exceptions.carts.shipping_option_missing` |
| `FieldTypes\FieldTypeMissingException` | `Base\FieldTypeManifest::add()` | `lunar::exceptions.fieldtype_missing` = `FieldType ":class" does not exist` |
| `FieldTypes\InvalidFieldTypeException` | `Base\FieldTypeManifest::add()` | `lunar::exceptions.invalid_fieldtype` = `Class ":class" does not implement the FieldType interface.` |

**Ghi chú quan trọng**: Nhiều exception class là **reserved** — được định nghĩa nhưng validation hiện tại throw `Carts\CartException` chung với MessageBag. Đây là refactor dở dang; cần bảo toàn hành vi (throw `CartException`) khi rebuild.

## 15.3 `Carts\CartException` — chi tiết

```php
class CartException extends LunarException
{
    protected MessageBag $messageBag;

    public function __construct(MessageBag $messageBag)
    {
        parent::__construct(static::summarize($messageBag));
        $this->messageBag = $messageBag;
    }

    protected static function summarize(MessageBag $messageBag): string
    {
        $messages = $messageBag->all();

        if (! count($messages) || ! is_string($messages[0])) {
            return __('lunar::exceptions.carts.invalid_action');       // "The cart action was invalid"
        }

        $message = array_shift($messages);

        if ($count = count($messages)) {
            $pluralized = $count === 1 ? 'error' : 'errors';
            $message .= ' '.__("(and :count more $pluralized)", compact('count'));
        }

        return $message;
    }

    public function errors(): MessageBag { return $this->messageBag; }
}
```

**Business rules**:
- Message = **message đầu tiên** trong bag.
- Nếu còn message khác → append `" (and N more error(s))"`.
- Bag rỗng hoặc message đầu không phải string → `'The cart action was invalid'`.
- `errors()` cho phép caller lấy toàn bộ bag (dùng trong admin form validation).

## 15.4 Translation file đầy đủ (`resources/lang/en/exceptions.php`)

```php
return [
    'non_purchasable_item'          => 'The ":class" model does not implement the purchasable interface.',
    'cart_line_id_mismatch'         => 'This cart line does not belong to this cart',
    'invalid_cart_line_quantity'    => 'Expected quantity to be at least "1", ":quantity" found.',
    'maximum_cart_line_quantity'    => 'Quantity cannot exceed :quantity.',
    'carts.invalid_action'          => 'The cart action was invalid',
    'carts.shipping_missing'        => 'A shipping address is required',
    'carts.billing_missing'         => 'A billing address is required',
    'carts.billing_incomplete'      => 'The billing address is incomplete',
    'carts.order_exists'            => 'An order for this cart already exists',
    'carts.shipping_option_missing' => 'Missing Shipping Option',
    'carts.line_unavailable'        => 'A line in this cart is no longer available (:identifier)',
    'carts.line_not_purchasable'    => ':identifier cannot be purchased in this channel or by your customer group',
    'missing_currency_price'        => 'No price for currency ":currency" exists',
    'minimum_quantity'              => 'You must add a minimum of :quantity items.',
    'quantity_increment'            => 'Quantity :quantity must be in increments of :increment',
    'fieldtype_missing'             => 'FieldType ":class" does not exist',
    'invalid_fieldtype'             => 'Class ":class" does not implement the FieldType interface.',
    'discounts.invalid_type'        => 'Collection must only contain ":expected", found ":actual"',
    'disallow_multiple_cart_orders' => 'Carts can only have one order associated to them.',
];
```

**22 ngôn ngữ** có sẵn: `ar, bg, de, en, es, fa, fr, hr, hu, mn, nl, pl, pt_BR, ro, tr, vi`.

---

# 16. HELPERS

**File**: `src/helpers.php` — autoload qua `composer.json` `autoload.files`.

**CHỈ CÓ 3 HÀM.** Không có `lunar()` helper (dù CONTEXT.md đề cập — đó là nhầm lẫn; kiểm tra `grep "function lunar("` trả về rỗng).

## 16.1 `is_lunar_user($user): bool`

```php
if (! function_exists('is_lunar_user')) {
    function is_lunar_user($user)
    {
        $traits = class_uses_recursive($user);
        return in_array(LunarUser::class, $traits);
    }
}
```
Trong đó `LunarUser::class` = `Lunar\Base\Traits\LunarUser` (import ở đầu file: `use Lunar\Base\Traits\LunarUser;`).

| Khía cạnh | Chi tiết |
|---|---|
| Input | Bất kỳ (object, class string, null) |
| Output | `bool` |
| Cơ chế | `class_uses_recursive()` — Laravel helper, đệ quy qua toàn bộ trait của class **và parent class** |
| Dùng ở | `Listeners\CartSessionAuthListener`, `Managers\PricingManager::__construct()` |
| Edge case | `$user = null` → `class_uses_recursive(null)` → PHP 8 sẽ throw `TypeError`? Thực tế Laravel `class_uses_recursive` gọi `class_uses($class)` → `class_uses(null)` deprecated/TypeError. Trong `CartSessionAuthListener::logout()` có guard `is_null($event->user)` trước. |

**Business rule**: chỉ user model dùng trait `Lunar\Base\Traits\LunarUser` mới được Lunar xử lý (associate cart, pricing theo customer groups).

## 16.2 `prices_inc_tax(): bool`

```php
if (! function_exists('prices_inc_tax')) {
    function prices_inc_tax()
    {
        return config('lunar.pricing.stored_inclusive_of_tax', false);
    }
}
```

| Khía cạnh | Chi tiết |
|---|---|
| Output | `bool` (thực tế là giá trị config — có thể truthy non-bool) |
| Config nguồn | `lunar.pricing.stored_inclusive_of_tax` ← `env('LUNAR_STORE_INCLUSIVE_OF_TAX', false)` |
| Default | `false` |
| Dùng ở | `Pipelines\Cart\CalculateTax` (2 chỗ), bất kỳ logic tax nào khác |

**Tác động**:
| Giá trị | `cartLine->total` | `cart->shippingTotal` |
|---|---|---|
| `true` | `subTotal` (đã gồm thuế) | `shippingSubTotal` |
| `false` | `subTotal + taxTotal` | `shippingSubTotal + shippingTaxTotal` |

## 16.3 `can_drop_foreign_keys(): bool`

```php
if (! function_exists('can_drop_foreign_keys')) {
    function can_drop_foreign_keys(): bool
    {
        // FK dropping in SQLite was added in this version.
        return DB::getDriverName() !== 'sqlite' || app()->version() >= '11.15.0';
    }
}
```
Trong đó `DB` = `Lunar\Facades\DB` (import ở đầu file).

| Khía cạnh | Chi tiết |
|---|---|
| Output | `bool` |
| Logic | `true` nếu driver ≠ sqlite; nếu sqlite thì phụ thuộc Laravel version ≥ 11.15.0 |
| Dùng ở | `Base\Migration::canDropForeignKeys()` |

**Business rule**: SQLite trước Laravel 11.15 không hỗ trợ `dropForeign` → migration phải skip. Đây là shim tương thích.

## 16.4 Macro toàn cục (không phải function nhưng cùng vai trò)

Đăng ký trong `boot()`:

| Macro | Đăng ký | Hành vi |
|---|---|---|
| `Arr::permutate($setTuples, $isRecursiveStep = false)` | `Arr::macro('permutate', [Utils\Arr::class, 'permutate'])` | Sinh mọi tổ hợp từ nhiều tập (dùng cho product variant generation) |
| `Str::handle($string)` | `Str::macro('handle', fn($s) => Str::slug($s, '_'))` | Slug với `_` thay vì `-` |
| `Builder::orderBySequence(iterable $ids)` | `registerBuilderMacros()` | Sắp xếp theo thứ tự ID |
| `Blueprint::scheduling()` | `registerBlueprintMacros()` | 3 cột enabled/starts_at/ends_at |
| `Blueprint::dimensions()` | `registerBlueprintMacros()` | 10 cột dimension |
| `Blueprint::userForeignKey($field, $nullable)` | `registerBlueprintMacros()` | FK tới users theo `users_id_type` |

## 16.5 `Utils\Arr`

```php
class Arr
{
    public static function diff($source, $incoming)
    {
        return json_decode((new TreeWalker([]))->getDiff($source, $incoming));
    }

    public static function permutate(array $setTuples, $isRecursiveStep = false)
    {
        $countTuples = count($setTuples);
        if ($countTuples === 1) return reset($setTuples);
        if ($countTuples === 0) return [];

        foreach ($setTuples as $tuple) {
            if (! is_array($tuple)) {
                throw new \InvalidArgumentException('The set builder requires a single array of one or more array sets.');
            }
        }

        $keys = array_keys($setTuples);
        $a = array_shift($setTuples);
        $k = array_shift($keys);
        $b = self::permutate($setTuples, true);

        $result = [];
        foreach ($a as $valueA) {
            if ($valueA) {
                foreach ($b as $valueB) {
                    if ($isRecursiveStep) {
                        $result[] = array_merge([$valueA], (array) $valueB);
                    } else {
                        $result[] = [$k => $valueA] + array_combine($keys, (array) $valueB);
                    }
                }
            }
        }
        return $result;
    }
}
```

**`diff()`**: trả `stdClass` với 3 property `new`, `edited`, `removed`. Dùng ở `CreateOrderLines`, `MapDiscountBreakdown`, `CleanUpOrderLines`.

**`permutate()`**: sinh cartesian product. **Bỏ qua giá trị falsy** (`if ($valueA)`) — nếu một option value là `0` hoặc `''` → bị skip. Xem §23.

## 16.6 `Utils\MeasurementConverter`

```php
class MeasurementConverter
{
    protected array $measurements = [];
    protected ?string $fromMeasurement = null;
    protected ?string $toMeasurement = null;
    protected float $value = 0;

    public function __construct(array $measurements = [])
    public function setMeasurements(array $measurements): void
    public function getMeasurements(): array
    public function from(string $measurement): static      // clone + set fromMeasurement
    public function to(string $measurement): static        // mutate + set toMeasurement
    public function value(float $value): static            // mutate
    public function convert(): static                      // value = value / fromFactor * toFactor
    public function getValue(): float
    public function format(?string $formatString = null): string
    protected function getFactor(string $measurement): float   // throw InvalidArgumentException nếu unknown
}
```

**`from()` clone, `to()`/`value()` mutate** — không đối xứng. `Converter::from('length.mm')` trả instance mới, các method sau mutate instance đó.

**`format()`** (MeasurementConverter.php:69-114):
```
1. $measurement = toMeasurement ?? fromMeasurement
2. nếu không có formatString: lấy $this->measurements[$type][$unit]['format']
3. nếu vẫn không có → (string)$this->value
4. Xử lý dấu âm: tách dấu, format trị tuyệt đối, prepend '-'
5. preg_match_all('/[,.!]/', $formatString) → separators
   $thousand = separators[0] ?? null; nếu '!' → ''
   $decimal  = separators[1] ?? null
6. preg_match('/([0-9].*|)[0-9]/', $formatString) → $valFormat
   $decimals = $decimal ? strlen(substr(strrchr($valFormat, $decimal), 1)) : 0
7. number_format($value, $decimals, $decimal, $thousand)
8. preg_replace('/([0-9].*|)[0-9]/', $formatted, $formatString)
```

**Format string convention**:
| Ký tự | Ý nghĩa |
|---|---|
| `,` | Thousands separator |
| `.` | Decimal separator |
| `!` | **Không** dùng thousands separator |
| Số `0` sau dấu | Số chữ số thập phân |

Ví dụ: `'1,0.00 kg'` → `1,234.56 kg`; `'1!0 cm'` → `1234 cm`.

## 16.7 `Rules\MaxDecimalPlaces`

```php
class MaxDecimalPlaces implements ValidationRule
{
    protected $maxDecimals = 2;
    public function __construct($maxDecimals = 2) { $this->maxDecimals = $maxDecimals; }

    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if ((int) strpos(ltrim(strrev($value), '0'), '.') > $this->maxDecimals) {
            $fail('The :attribute must be no more than '.$this->maxDecimals.' decimal place(s).');
        }
    }
}
```
**Thuật toán**: reverse string, strip trailing zeros, tìm vị trí dấu `.` → số đó = số chữ số thập phân. Nếu > max → fail.

## 16.8 `Rules\ValidCoupon`

```php
class ValidCoupon implements ValidationRule
{
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        $isValid = app(config('lunar.discounts.coupon_validator', CouponValidator::class))->validate($value);
        if (! $isValid) {
            $fail('The :attribute is not valid or has been used too many times');
        }
    }
}
```

---

# 17. CONFIG

13 file trong `packages/core/config/`, tất cả merge với prefix `lunar.`.

## 17.1 `config/cart.php`

| Key | Default | Tác động |
|---|---|---|
| `fingerprint_generator` | `Actions\Carts\GenerateFingerprint::class` | Class sinh fingerprint cart (dùng để match draft order) |
| `auth_policy` | `'merge'` | Policy khi login: `'merge'` hoặc `'override'`. Dùng trong `CartSessionAuthListener::login()` |
| `pipelines.cart` | `[CalculateLines, ApplyShipping, CalculateShippingSubTotal, ApplyDiscounts, CalculateTax, Calculate]` | Pipeline tính cart |
| `pipelines.cart_lines` | `[GetUnitPrice]` | Pipeline tính cart line |
| `actions.add_to_cart` | `AddOrUpdatePurchasable::class` | Action thêm vào cart |
| `actions.get_existing_cart_line` | `GetExistingCartLine::class` | |
| `actions.update_cart_line` | `UpdateCartLine::class` | |
| `actions.remove_from_cart` | `RemovePurchasable::class` | |
| `actions.add_address` | `AddAddress::class` | |
| `actions.set_shipping_option` | `SetShippingOption::class` | |
| `actions.order_create` | `CreateOrder::class` | |
| `validators.add_to_cart` | `[CartLineQuantity, CartLineStock, CartLineAvailability]` | |
| `validators.update_cart_line` | `[CartLineQuantity, CartLineStock, CartLineAvailability]` | |
| `validators.remove_from_cart` | `[]` | |
| `validators.set_shipping_option` | `[ShippingOptionValidator]` | |
| `validators.order_create` | `[ValidateCartForOrderCreation]` | |
| `eager_load` | 8 quan hệ (xem dưới) | Eager load khi `CartSessionManager` fetch cart |
| `prune_tables.enabled` | `false` | Bật schedule `lunar:prune:carts` daily |
| `prune_tables.pipelines` | `[PruneAfter, WithoutOrders, WhereNotMerged]` | |
| `prune_tables.prune_interval` | `90` (ngày) | |

**`eager_load` giá trị**:
```php
['currency', 'lines.purchasable.taxClass', 'lines.purchasable.values',
 'lines.purchasable.product.thumbnail', 'lines.purchasable.prices.currency',
 'lines.purchasable.prices.priceable', 'lines.purchasable.product', 'lines.cart.currency']
```

## 17.2 `config/cart_session.php`

| Key | Default | Tác động |
|---|---|---|
| `session_key` | `'lunar_cart'` | Session key lưu cart ID |
| `auto_create` | `false` | Tự tạo cart khi `CartSession::current()` không tìm thấy |
| `allow_multiple_orders_per_cart` | `false` | Nếu `false` và cart đã có completed order → tạo cart mới |
| `delete_on_forget` | `true` | Soft delete cart khi `forget()` (gọi từ logout) |

## 17.3 `config/database.php`

| Key | Default | Tác động |
|---|---|---|
| `connection` | `null` | Connection name cho mọi query Lunar (`Lunar\Facades\DB` override) |
| `table_prefix` | `'lunar_'` | Prefix **prepend trong `BaseModel::__construct`** và trong `Migration::$prefix` |
| `morph_prefix` | `null` | Prefix cho morph map key (`lunar_product` thay vì `product`) |
| `users_id_type` | `'bigint'` | `'bigint'` \| `'int'` \| `'uuid'` — quyết định `Blueprint::userForeignKey()` |
| `disable_migrations` | `false` | Nếu `true` → không `loadMigrationsFrom()` |

> **Lưu ý**: `morph_prefix` thay đổi **sau khi đã có dữ liệu** sẽ làm hỏng toàn bộ morph relation (`channelable_type`, `priceable_type`, ...). Phải migrate dữ liệu.

## 17.4 `config/discounts.php`

| Key | Default | Tác động |
|---|---|---|
| `coupon_validator` | `Base\Validation\CouponValidator::class` | Class validate coupon. Dùng bởi `Rules\ValidCoupon` và `DiscountManager::validateCoupon()` |

## 17.5 `config/media.php`

| Key | Default | Tác động |
|---|---|---|
| `definitions.asset` | `StandardMediaDefinitions::class` | |
| `definitions.brand` | `StandardMediaDefinitions::class` | |
| `definitions.collection` | `StandardMediaDefinitions::class` | |
| `definitions.product` | `StandardMediaDefinitions::class` | |
| `definitions.product-option` | `StandardMediaDefinitions::class` | |
| `definitions.product-option-value` | `StandardMediaDefinitions::class` | |
| `collection` | `'images'` | Tên media collection chính. Dùng bởi `MediaObserver` filter và `StandardMediaDefinitions` |
| `fallback.url` | `env('FALLBACK_IMAGE_URL', null)` | URL ảnh fallback |
| `fallback.path` | `env('FALLBACK_IMAGE_PATH', null)` | Path ảnh fallback |

**Lưu ý key naming**: `product-option` (dấu `-`) khớp với `Str::snake(class_basename(ProductOption::class))` = `product_option`? **KHÔNG** — `Str::snake('ProductOption')` = `product_option` (underscore), nhưng config key là `product-option` (hyphen). → **Không khớp**! `getDefinitionClass()` sẽ fallback qua bước 2/3/4 → `StandardMediaDefinitions`. Xem §23.

## 17.6 `config/orders.php`

| Key | Default | Tác động |
|---|---|---|
| `reference_format.prefix` | `null` | Prefix reference |
| `reference_format.padding_direction` | `STR_PAD_LEFT` | `STR_PAD_LEFT` \| `STR_PAD_RIGHT` \| `STR_PAD_BOTH` |
| `reference_format.padding_character` | `'0'` | Ký tự pad |
| `reference_format.length` | `8` | Độ dài tối thiểu |
| `reference_generator` | `Base\OrderReferenceGenerator::class` | Class sinh reference (interface `OrderReferenceGeneratorInterface`) |
| `draft_status` | `'awaiting-payment'` | Status khi tạo draft order |
| `statuses.awaiting-payment` | `{label:'Awaiting Payment', color:'#848a8c', mailers:[], notifications:[], favourite:true}` | |
| `statuses.payment-offline` | `{label:'Payment Offline', color:'#0A81D7', ...}` | |
| `statuses.payment-received` | `{label:'Payment Received', color:'#6a67ce', ...}` | |
| `statuses.dispatched` | `{label:'Dispatched', mailers:[], notifications:[], favourite:true}` (**không có color**) | |
| `pipelines.creation` | `[FillOrderFromCart, CreateOrderLines, CreateOrderAddresses, CreateShippingLine, CleanUpOrderLines, MapDiscountBreakdown]` | |

**`OrderReferenceGenerator::generate()`**:
```php
$config = config('lunar.orders.reference_format', []);
$reference = str_pad($order->id, $config['length'] ?? 8, $config['padding_character'] ?? 0, $config['padding_direction'] ?? STR_PAD_LEFT);
$prefix = $config['prefix'] ?? '';
return "{$prefix}{$reference}";
```
→ Với `id = 1965`, `length = 8`, `padding_character = '0'`, `STR_PAD_LEFT` → `"00001965"`.

## 17.7 `config/payments.php`

| Key | Default | Tác động |
|---|---|---|
| `default` | `env('PAYMENTS_TYPE', 'cash-in-hand')` | Driver mặc định (`PaymentManager::getDefaultDriver()`) |
| `types.cash-in-hand.driver` | `'offline'` | Map type → driver |
| `types.cash-in-hand.authorized` | `'payment-offline'` | Status order sau khi authorize |

**`PaymentManager::createDriver($driver)`**:
```php
$type = config("lunar.payments.types.{$driver}");
$driver = $type['driver'] ?? $originalDriver;

if (isset($this->customCreators[$driver])) $driverInstance = $this->callCustomCreator($driver);
else {
    $method = 'create'.Str::studly($driver).'Driver';
    if (method_exists($this, $method)) $driverInstance = $this->$method();
}

if ($driverInstance) return $driverInstance->setConfig($type ?? []);
return parent::createDriver($originalDriver);
```

## 17.8 `config/pricing.php`

| Key | Default | Tác động |
|---|---|---|
| `stored_inclusive_of_tax` | `env('LUNAR_STORE_INCLUSIVE_OF_TAX', false)` | Đọc bởi `prices_inc_tax()` |
| `formatter` | `Pricing\DefaultPriceFormatter::class` | Class format `DataTypes\Price` |
| `pipelines` | `[]` (rỗng) | Pipeline chạy sau khi resolve giá |

## 17.9 `config/products.php`

| Key | Default | Tác động |
|---|---|---|
| `association_types_enum` | `Base\Enums\ProductAssociation::class` | Enum cho product association type |

**Enum `ProductAssociation`**:
```php
enum ProductAssociation: string implements ProvidesProductAssociationType
{
    case CROSS_SELL = 'cross-sell';
    case UP_SELL    = 'up-sell';
    case ALTERNATE  = 'alternate';

    public function label(): string  // __('lunar::base.product-association-types.{value}')
}
```
Labels: `Cross Sell`, `Up Sell`, `Alternate`.

## 17.10 `config/search.php`

| Key | Default | Tác động |
|---|---|---|
| `models` | `[Brand, Collection, Customer, Order, Product, ProductOption]` | Models được index bởi `lunar:search:index` |
| `engine_map` | `[]` (comment ví dụ) | Override Scout engine per model |
| `indexers` | `{Brand: BrandIndexer, Collection: CollectionIndexer, Customer: CustomerIndexer, Order: OrderIndexer, Product: ProductIndexer, ProductOption: ProductOptionIndexer}` | Map model → indexer class |

## 17.11 `config/shipping.php`

Chỉ có key `measurements` — định nghĩa đơn vị đo:

| Type | Unit | Format | Factor |
|---|---|---|---|
| `length` | `m` | `'1,0.000 m'` | `1.00` |
| `length` | `mm` | `'1,0.000 mm'` | `1000` |
| `length` | `cm` | `'1!0 cm'` | `100` |
| `length` | `ft` | `'1,0.00 ft.'` | `3.28084` |
| `length` | `in` | `'1,0.00 in.'` | `39.3701` |
| `area` | `sqm` | `'1,00.00 sq m'` | `1` |
| `weight` | `kg` | `'1,0.00 kg'` | `1.00` |
| `weight` | `g` | `'1,0.00 g'` | `1000.00` |
| `weight` | `lbs` | `'1,0.00 lbs'` | `2.20462` |
| `volume` | `l` | `'1,00.00l'` | `1` |
| `volume` | `ml` | `'1,00.000ml'` | `1000` |
| `volume` | `gal` | `'1,00.000gal'` | `0.264172` |
| `volume` | `floz` | `'1,00.000Fl oz.'` | `33.814` |

**Business rule**: `unit` = **hệ số so với đơn vị gốc** (factor 1.0). `convert()` = `value / fromFactor * toFactor`.

## 17.12 `config/taxes.php`

| Key | Default | Tác động |
|---|---|---|
| `driver` | `'system'` | Driver name cho `TaxManager::getDefaultDriver()` |

**`TaxManager::createSystemDriver()`** → `buildProvider(SystemTaxDriver::class)`.

## 17.13 `config/urls.php`

| Key | Default | Tác động |
|---|---|---|
| `required` | `true` | URL có bắt buộc không (validation admin). **Vô hiệu** nếu `generator` được set |
| `generator` | `Generators\UrlGenerator::class` | Class sinh URL tự động khi model `created`. `null` = tắt |

## 17.14 Config KHÔNG tồn tại nhưng được code tham chiếu

| Key được đọc | Ở đâu | Giá trị thực tế |
|---|---|---|
| `lunar.addons.{package}` | `Addons\Manifest::formatPackage()` | **Không có config file**. Luôn fallback `['license' => null]` |
| `lunar.cart.prune_tables.enabled` | ServiceProvider | Có (trong `cart.php`) |

---

# 18. ADDONS

**File**: `src/Addons/Manifest.php` — extends `Illuminate\Foundation\PackageManifest`.

## 18.1 Khởi tạo

`LunarServiceProvider::registerAddonManifest()` (LunarServiceProvider.php:293-300):
```php
$this->app->instance(Manifest::class, new Manifest(
    new Filesystem,
    $this->app->basePath(),
    $this->app->bootstrapPath().'/cache/lunar_addons.php'
));
```

| Tham số | Giá trị | Ý nghĩa |
|---|---|---|
| `$files` | `new Filesystem` | |
| `$basePath` | `base_path()` | |
| `$manifestPath` | `bootstrap/cache/lunar_addons.php` | Cache file |

## 18.2 `build()` — discovery

```php
public function build()
{
    $this->manifest = null;
    $packages = [];

    if ($this->files->exists($path = $this->vendorPath.'/composer/installed.json')) {
        $installed = json_decode($this->files->get($path), true);
        $packages = $installed['packages'] ?? $installed;
    }

    $this->write(
        collect($packages)
            ->filter(fn($package) => Arr::has($package, 'extra.lunar'))     // ← chỉ package có extra.lunar
            ->keyBy('name')
            ->map(fn($package) => $this->formatPackage($package))
            ->filter()                                                       // ← loại null
            ->all()
    );

    $this->getManifest();
}
```

**Business rule**: chỉ package có `composer.json` key `extra.lunar` mới được coi là addon.

## 18.3 `formatPackage($package)` — chi tiết

```php
if (! $provider = $package['extra']['laravel']['providers'][0] ?? null) return;   // (1) cần provider

$reflector = new ReflectionClass($provider);
$providerParts = explode('\\', $provider, -1);
$namespace = implode('\\', $providerParts);
$autoload = $package['autoload']['psr-4'][$namespace.'\\'];

$directory = Str::remove(rtrim($autoload, '/'), dirname($reflector->getFileName()));
$json = json_decode(File::get($directory.'composer.json'), true);

$lunar = $json['extra']['lunar'] ?? [];
$author = $json['authors'][0] ?? null;

$config = config('lunar.addons.'.$package['name'], ['license' => null]);

return [
    'id'         => base64_encode($package['name']),
    'slug'       => $lunar['slug'] ?? null,
    'editions'   => $lunar['editions'] ?? [],
    'github_url' => $package['source']['url'] ?? '',
    'version'    => $package['version'],
    'namespace'  => $namespace,
    'autoload'   => $autoload,
    'provider'   => $provider,
    'name'       => $lunar['name'] ?? Arr::last($providerParts),
    'author'     => $author['name'] ?? null,
    'email'      => $package['support']['email'] ?? null,
];
```

| Field | Nguồn | Fallback |
|---|---|---|
| `id` | `base64_encode($package['name'])` | — |
| `slug` | `composer.json extra.lunar.slug` | `null` |
| `editions` | `composer.json extra.lunar.editions` | `[]` |
| `github_url` | `$package['source']['url']` | `''` |
| `version` | `$package['version']` | (không có) |
| `namespace` | Namespace của provider (bỏ segment cuối) | — |
| `autoload` | `$package['autoload']['psr-4'][$namespace.'\\']` | (không có — sẽ lỗi nếu thiếu) |
| `provider` | `$package['extra']['laravel']['providers'][0]` | (return null nếu thiếu) |
| `name` | `composer.json extra.lunar.name` | `Arr::last(explode('\\', $provider))` |
| `author` | `composer.json authors[0].name` | `null` |
| `email` | `$package['support']['email']` | `null` |

**`$config` được tính nhưng KHÔNG được dùng** trong return array — dead code. Xem §23.

## 18.4 `addons(): Collection`

```php
public function addons(): Collection
{
    return collect($this->getManifest());
}
```
→ Trả Collection keyed by package name.

## 18.5 Command

`lunar:addons:discover` → `$manifest->build()` → in danh sách package name.

## 18.6 Ví dụ addon hợp lệ

```json
{
  "name": "acme/lunar-blog",
  "extra": {
    "lunar": { "slug": "blog", "name": "Blog", "editions": ["standard"] },
    "laravel": { "providers": ["Acme\\LunarBlog\\ServiceProvider"] }
  },
  "autoload": { "psr-4": { "Acme\\LunarBlog\\": "src/" } },
  "authors": [{ "name": "Acme" }],
  "support": { "email": "dev@acme.com" },
  "version": "1.2.3",
  "source": { "url": "https://github.com/acme/lunar-blog" }
}
```

---

# 19. TELEMETRY

**Files**: `src/Base/TelemetryService.php`, `src/Base/TelemetryInsights.php`, `src/Base/ProvidesTelemetryInsights.php`, `src/Facades/Telemetry.php`

## 19.1 Cơ chế

**Opt-out** (không phải opt-in). Mặc định **BẬT**.

```php
class TelemetryService implements TelemetryServiceInterface
{
    protected bool $shouldRun = true;

    public function __construct(protected ProvidesTelemetryInsights $insights) {}

    public function optOut(): void { $this->shouldRun = false; }

    public function getInsightsUrl(): string { return 'https://stats.lunarphp.io/api/insights'; }

    public function getCacheKey(): string { return 'lunar_telemetry_last_attempt'; }

    public function shouldRun(): bool
    {
        if (! $this->shouldRun || Cache::getStore() instanceof NullStore) return false;
        $lastAttempt = Cache::get($this->getCacheKey());
        return ! $lastAttempt || ! now()->parse($lastAttempt)->isToday();
    }

    public function getInsightsPayload(): array
    {
        return [
            'domain_hash'     => $this->insights->domainHash(),
            'environment'     => $this->insights->environment(),
            'laravel_version' => $this->insights->laravelVersion(),
            'lunar_version'   => $this->insights->lunarVersion(),
            'db_driver'       => $this->insights->dbDriver(),
            'php_version'     => $this->insights->phpVersion(),
            'product_count'   => $this->insights->productCount(),
            'variant_count'   => $this->insights->productVariantCount(),
            'order_count'     => $this->insights->orderCount(),
            'order_total'     => $this->insights->orderTotal(),
            'currencies'      => $this->insights->currencies()->join(','),
            'languages'       => $this->insights->languages()->join(','),
        ];
    }

    public function run(): void
    {
        if (! $this->shouldRun()) return;

        // Ghi nhận attempt TRƯỚC khi gọi HTTP để request fail/chậm vẫn tính vào daily limit
        Cache::put($this->getCacheKey(), now()->toIso8601String(), now()->endOfDay());

        try {
            Http::withHeader('Accept', 'application/json')
                ->timeout(3)
                ->retry(3, 100)
                ->post($this->getInsightsUrl(), $this->getInsightsPayload());
        } catch (\Throwable $e) {
            // Telemetry không bao giờ được ảnh hưởng request
        }
    }
}
```

## 19.2 Khi nào chạy

`LunarServiceProvider::register()` (LunarServiceProvider.php:214-218):
```php
$this->app->terminating(function () {
    if (! app()->runningInConsole()) {
        Telemetry::run();
    }
});
```

**Business rules**:
1. Chạy ở **`terminating`** — sau khi response đã gửi cho user.
2. **KHÔNG** chạy trong console (queue worker, artisan command, scheduler).
3. Chạy tối đa **1 lần/ngày** (cache key `lunar_telemetry_last_attempt`, TTL đến cuối ngày).
4. **Không** chạy nếu cache store là `NullStore` (test env, `CACHE_DRIVER=null`).
5. Cache được ghi **trước** HTTP call → nếu request fail, không retry trong ngày.

## 19.3 Dữ liệu thu thập

| Field | Nguồn | Ví dụ |
|---|---|---|
| `domain_hash` | `md5(config('app.url'))` | `d41d8cd98f00b204e9800998ecf8427e` |
| `environment` | `app()->environment()` | `production` |
| `laravel_version` | `app()->version()` | `12.0.0` |
| `lunar_version` | `InstalledVersions::getPrettyVersion('lunarphp/core') ?? 'dev'` | `1.0.0` |
| `db_driver` | `config('database.default')` | `mysql` |
| `php_version` | `phpversion()` | `8.3.0` |
| `product_count` | `Product::count()` | `1500` |
| `variant_count` | `ProductVariant::count()` | `4200` |
| `order_count` | `Order::whereBetween('placed_at', [now()->subHours(24), now()])->count()` | `12` |
| `order_total` | `Order::whereBetween('placed_at', [...])->sum('total')` | `1250000` |
| `currencies` | `Currency::where('enabled', true)->pluck('code')->join(',')` | `GBP,USD,EUR` |
| `languages` | `Language::all()->pluck('code')->join(',')` | `en,fr,de` |

**KHÔNG thu thập**: tên khách hàng, email, địa chỉ, sản phẩm cụ thể, doanh thu tuyệt đối (chỉ tổng 24h), URL cụ thể (chỉ hash).

## 19.4 Opt-out

```php
Lunar\Facades\Telemetry::optOut();
```
Gọi ở đâu? Thường trong `AppServiceProvider::boot()`. Vì `TelemetryServiceInterface` là singleton, `optOut()` set `$shouldRun = false` cho cả request.

**Không có config key** để tắt telemetry — chỉ có API.

## 19.5 HTTP details

| Setting | Giá trị |
|---|---|
| Method | `POST` |
| URL | `https://stats.lunarphp.io/api/insights` |
| Header | `Accept: application/json` |
| Timeout | `3` giây |
| Retry | `3` lần, `100` ms giữa các lần |
| Error handling | `catch (\Throwable)` — nuốt hoàn toàn |

## 19.6 `ProvidesTelemetryInsights` — extension point

Interface cho phép app override nguồn dữ liệu:
```php
interface ProvidesTelemetryInsights
{
    public function domainHash(): string;
    public function environment(): string;
    public function laravelVersion(): string;
    public function lunarVersion(): string;
    public function dbDriver(): string;
    public function phpVersion(): string;
    public function productCount(): int;
    public function productVariantCount(): int;
    public function orderCount(): int;
    public function orderTotal(): int;
    public function currencies(): Collection;   // Collection<string>
    public function languages(): Collection;    // Collection<string>
}
```
Override: `$this->app->singleton(ProvidesTelemetryInsights::class, MyInsights::class)` trong `AppServiceProvider::register()` — phải đăng ký **sau** Lunar provider.

---

# 20. VALIDATION

## 20.1 Kiến trúc

```
Lunar\Validation\BaseValidator (abstract)
├── Cart\ShippingOptionValidator
├── Cart\ValidateCartForOrderCreation
├── CartLine\CartLineAvailability
├── CartLine\CartLineQuantity
└── CartLine\CartLineStock
```

### `BaseValidator`

```php
abstract class BaseValidator
{
    protected array $parameters;

    public function using(...$args): self
    {
        $this->parameters = $args;
        return $this;
    }

    public function fail($where, $reason): bool
    {
        $messages = new MessageBag(
            is_array($reason) ? $reason : [$where => $reason]
        );

        throw_if($messages->isNotEmpty(), CartException::class, $messages);

        return false;
    }

    public function pass(): bool { return true; }

    abstract public function validate(): bool;
}
```

**Business rules**:
- `using(...$args)` nhận **named arguments** (ví dụ `using(cart: $this, purchasable: $p, quantity: $q)`).
- `fail($where, $reason)`:
  - `$reason` là array → dùng trực tiếp làm MessageBag data
  - `$reason` là string → wrap `[$where => $reason]`
  - **Luôn throw** `CartException` nếu bag không rỗng
  - Trả `false` (dead code vì đã throw)
- `pass()` trả `true`.

## 20.2 `CartLineQuantity`

```php
public function validate(): bool
{
    $quantity    = $this->parameters['quantity'] ?? 0;
    $purchasable = $this->parameters['purchasable'] ?? null;
    $cartLineId  = $this->parameters['cartLineId'] ?? null;
    $cart        = $this->parameters['cart'] ?? null;

    if ($cartLineId && ! $purchasable && $cart) {
        $purchasable = $cart->lines->first(fn($l) => $l->id == $cartLineId)?->purchasable;
    }

    if ($quantity < 1) {
        $this->fail('cart', __('lunar::exceptions.invalid_cart_line_quantity', ['quantity' => $quantity]));
    }

    if ($quantity > 1000000) {
        $this->fail('cart', __('lunar::exceptions.maximum_cart_line_quantity', ['quantity' => 1000000]));
    }

    if ($purchasable && $quantity < $purchasable->min_quantity) {
        $this->fail('cart', __('lunar::exceptions.minimum_quantity', ['quantity' => $purchasable->min_quantity]));
    }

    if ($purchasable && ($quantity % ($purchasable->quantity_increment ?? 1)) !== 0) {
        $this->fail('cart', __('lunar::exceptions.quantity_increment', [
            'quantity' => $quantity, 'increment' => $purchasable->quantity_increment,
        ]));
    }

    return $this->pass();
}
```

**Rules**:
| Rule | Điều kiện | Message |
|---|---|---|
| Min quantity | `quantity >= 1` | `Expected quantity to be at least "1", ":quantity" found.` |
| Max quantity | `quantity <= 1_000_000` | `Quantity cannot exceed :quantity.` |
| Purchasable min | `quantity >= purchasable->min_quantity` | `You must add a minimum of :quantity items.` |
| Increment | `quantity % (purchasable->quantity_increment ?? 1) === 0` | `Quantity :quantity must be in increments of :increment` |

**Hằng số**: `1000000` (1 triệu) — hardcoded, không config.

## 20.3 `CartLineStock`

```php
public function validate(): bool
{
    $quantity    = $this->parameters['quantity'] ?? 0;
    $purchasable = $this->parameters['purchasable'] ?? null;
    $cartLineId  = $this->parameters['cartLineId'] ?? null;
    $cart        = $this->parameters['cart'] ?? null;

    if ($cartLineId && ! $purchasable && $cart) {
        $purchasable = $cart->lines->first(fn($l) => $l->id == $cartLineId)?->purchasable;
    }

    return $purchasable->canBeFulfilledAtQuantity($quantity)
        ? $this->pass()
        : $this->fail('cart', 'Item is not available at this quantity.');
}
```

**Business rules**:
- Delegate hoàn toàn cho `Purchasable::canBeFulfilledAtQuantity()`.
- Message **hardcoded tiếng Anh**, không translate: `'Item is not available at this quantity.'`
- **Edge case**: nếu `$purchasable` là `null` → `Error: Call to a member function on null`. Không có guard.

## 20.4 `CartLineAvailability`

```php
public function validate(): bool
{
    $cart        = $this->parameters['cart'] ?? null;
    $cartLineId  = $this->parameters['cartLineId'] ?? null;
    $purchasable = $this->parameters['purchasable'] ?? null;

    if (! $purchasable && $cartLineId && $cart) {
        $purchasable = $cart->lines->first(fn($l) => $l->id == $cartLineId)?->purchasable;
    }

    if (! $purchasable instanceof Purchasable) return $this->pass();          // (1)

    if (! $purchasable instanceof ProductVariantContract) {                    // (2)
        return $purchasable->isPurchasable() ? $this->pass() : $this->failForPurchasable($purchasable);
    }

    $channel = $this->resolveChannel($cart);
    $groups  = $this->resolveCustomerGroups($cart);

    if (! $channel || $groups->isEmpty()) return $this->pass();                // (3)

    return $this->isProductPurchasable($purchasable->product_id, $channel, $groups)
        ? $this->pass()
        : $this->failForPurchasable($purchasable);
}
```

**Business rules**:
1. Không phải `Purchasable` → pass (để validator khác xử lý).
2. Không phải `ProductVariant` (ví dụ `ShippingOption`) → chỉ check `isPurchasable()`.
3. Không resolve được channel hoặc customer group → **pass** (fail-open).
4. Với `ProductVariant` → check product có trong channel VÀ customer group **purchasable**.

### `isProductPurchasable()`
```php
$productClass::query()
    ->where('id', $productId)
    ->channel($channel)
    ->whereHas('customerGroups', $this->purchasableForGroups($groups))
    ->exists();
```

### `purchasableForGroups(Collection $groups): Closure`
```php
$pivotTable = (new Product::modelClass())->customerGroups()->getTable();   // lunar_customer_group_product
$now = now();

return function (Builder $relation) use ($groups, $pivotTable, $now) {
    $relation->whereIn("{$pivotTable}.customer_group_id", $groups->pluck('id'))
        ->where("{$pivotTable}.enabled", true)
        ->where("{$pivotTable}.purchasable", true)
        ->where(fn($q) => $q->whereNull("{$pivotTable}.starts_at")->orWhere("{$pivotTable}.starts_at", '<=', $now))
        ->where(fn($q) => $q->whereNull("{$pivotTable}.ends_at")->orWhere("{$pivotTable}.ends_at", '>=', $now));
};
```

**Business rule CỰC QUAN TRỌNG**: đây là rule **chặt hơn** `HasCustomerGroups::scopeCustomerGroup`:
| Scope | Điều kiện |
|---|---|
| `scopeCustomerGroup` (visibility) | `enabled OR visible` |
| `purchasableForGroups` (purchasability) | `enabled AND purchasable` |

→ Một product có `visible = true, enabled = false` **hiển thị** nhưng **không mua được**.

### `resolveChannel(?CartContract $cart): ?ChannelContract`
```php
if ($cart?->channel_id) return $channelClass::find($cart->channel_id);
return $channelClass::getDefault();
```

### `resolveCustomerGroups(?CartContract $cart): Collection`
```php
if ($cart?->customer) {
    $groups = $cart->customer->customerGroups;
    if ($groups->isNotEmpty()) return $groups;
}
$default = CustomerGroup::modelClass()::getDefault();
return $default ? new Collection([$default]) : new Collection;
```

### `failForPurchasable(Purchasable $p): bool`
```php
return $this->fail('purchasable', __('lunar::exceptions.carts.line_not_purchasable', [
    'identifier' => $p->getIdentifier(),
]));
```
**Message**: `:identifier cannot be purchased in this channel or by your customer group`

## 20.5 `ShippingOptionValidator`

```php
public function validate(): bool
{
    $cart = $this->parameters['cart'] ?? null;

    if (! $cart) return $this->fail('cart', 'Unable to set shipping option on null');
    if (! $cart->shippingAddress) return $this->fail('cart', 'No shipping address on cart');

    return $this->pass();
}
```
**Messages hardcoded tiếng Anh** (không translate).

## 20.6 `ValidateCartForOrderCreation`

```php
public function validate(): bool
{
    $cart = $this->parameters['cart'];

    // (1) Cart đã có order?
    if ($cart->completedOrder) {
        return $this->fail('cart', __('lunar::exceptions.carts.order_exists'));
    }

    // (2) Line không còn purchasable?
    $unavailableLines = $cart->lines->filter(
        fn($line) => ! $line->purchasable || ! $line->purchasable->isPurchasable()
    );
    if ($unavailableLines->isNotEmpty()) {
        return $this->fail('cart', __('lunar::exceptions.carts.line_unavailable', [
            'identifier' => $unavailableLines->map($this->cartLineLabel(...))->implode(', '),
        ]));
    }

    // (3) Billing address tồn tại?
    if (! $cart->billingAddress) {
        return $this->fail('cart', __('lunar::exceptions.carts.billing_missing'));
    }

    // (4) Billing address hợp lệ?
    $billingValidator = Validator::make($cart->billingAddress->toArray(), $this->getAddressRules());
    if ($billingValidator->fails()) {
        return $this->fail('cart', $billingValidator->errors()->getMessages());
    }

    // (5) Nếu cart shippable
    if ($cart->isShippable()) {
        if (! $shippingOption = $cart->getShippingOption()) {
            return $this->fail('cart', __('lunar::exceptions.carts.shipping_option_missing'));
        }

        // (6) Nếu không phải collect → cần shipping address
        if (! $shippingOption->collect) {
            if (! $cart->shippingAddress) {
                return $this->fail('cart', __('lunar::exceptions.carts.shipping_missing'));
            }

            $shippingValidator = Validator::make($cart->shippingAddress->toArray(), $this->getAddressRules());
            if ($shippingValidator->fails()) {
                return $this->fail('cart', $shippingValidator->errors()->getMessages());
            }
        }
    }

    return $this->pass();
}
```

### `getAddressRules()` — rule chính xác
```php
return [
    'country_id' => 'required',
    'first_name' => 'required',
    'line_one'   => 'required',
    'city'       => 'required',
    'postcode'   => 'required',
];
```
**5 field bắt buộc**. Không yêu cầu `last_name`, `telephone`, `state`, `line_two`, `line_three`, `delivery_instructions`.

### `cartLineLabel(CartLineContract $line): string`
```php
return $line->purchasable?->getIdentifier() ?? "#{$line->id}";
```

## 20.7 `CouponValidator`

**File**: `src/Base/Validation/CouponValidator.php`

```php
public function validate(string $coupon): bool
{
    $discount = Discount::query()
        ->active()
        ->where(function ($query) {
            $query->whereNull('max_uses')->orWhereRaw('uses < max_uses');
        })
        ->where('coupon', '=', strtoupper($coupon))
        ->first();

    if (! $discount) return false;

    if ($discount->max_uses_per_user && $user = auth()->user()) {
        $uses = $discount->users()->whereUserId($user->getKey())->count();
        if ($uses >= $discount->max_uses_per_user) return false;
    }

    return true;
}
```

**Business rules**:
1. `active()` scope: `enabled = true` VÀ trong khoảng `starts_at`/`ends_at`.
2. `max_uses` null HOẶC `uses < max_uses`.
3. `coupon` so sánh **uppercase** (khớp với `Casts\CouponString`).
4. `max_uses_per_user`: nếu có VÀ user đã login → đếm `discount->users()` (pivot `lunar_discount_user`) → nếu `>= max` → false.
5. **Không check**: channel, customer group, min_prices, product/collection/brand limitation. Đây là validator "thô" — kiểm tra đầy đủ xảy ra khi `DiscountManager::getDiscounts()` chạy.

## 20.8 Bảng tổng hợp validators

| Validator | Config key | Parameters | Rules |
|---|---|---|---|
| `CartLineQuantity` | `validators.add_to_cart`, `validators.update_cart_line` | `cart`, `purchasable`, `quantity`, `cartLineId` | `1 <= qty <= 1000000`; `qty >= min_quantity`; `qty % quantity_increment == 0` |
| `CartLineStock` | nt | nt | `purchasable->canBeFulfilledAtQuantity(qty)` |
| `CartLineAvailability` | nt | nt | Channel + customer group purchasable |
| `ShippingOptionValidator` | `validators.set_shipping_option` | `cart` | Cart non-null, có shipping address |
| `ValidateCartForOrderCreation` | `validators.order_create` | `cart` | Không có completed order; mọi line purchasable; billing address + 5 field; shipping option; shipping address + 5 field (trừ collect) |
| `CouponValidator` | `discounts.coupon_validator` | `string $coupon` | Active, còn lượt, uppercase match, max_uses_per_user |

---

# 21. SEQUENCE DIAGRAMS

## 21.1 Service boot

```mermaid
sequenceDiagram
    autonumber
    participant L as Laravel
    participant P as LunarServiceProvider
    participant C as Container
    participant M as ModelManifest
    participant E as Event Dispatcher
    participant S as Schedule
    participant T as Telemetry

    L->>P: register()
    loop 13 config files
        P->>C: mergeConfigFrom(config/X.php, "lunar.X")
    end
    P->>L: loadTranslationsFrom(resources/lang, 'lunar')
    P->>C: instance(Addons\Manifest, new Manifest(fs, basePath, bootstrap/cache/lunar_addons.php))
    P->>C: singleton(MeasurementConverter)
    P->>C: singleton(CartModifiers)
    P->>C: singleton(CartLineModifiers)
    P->>C: singleton(OrderModifiers)
    P->>C: singleton(CartSessionInterface → CartSessionManager)
    P->>C: singleton(StorefrontSessionInterface → StorefrontSessionManager)
    P->>C: singleton(ShippingModifiers)
    P->>C: singleton(ShippingManifestInterface → ShippingManifest)
    P->>C: singleton(OrderReferenceGeneratorInterface → OrderReferenceGenerator)
    P->>C: singleton(AttributeManifestInterface → AttributeManifest)
    P->>C: singleton(FieldTypeManifestInterface → FieldTypeManifest)
    P->>C: singleton(ModelManifestInterface → ModelManifest)
    P->>C: bind(PricingManagerInterface → PricingManager)  Note over P,C: TRANSIENT, not singleton
    P->>C: singleton(TaxManagerInterface → TaxManager)
    P->>C: singleton(PaymentManagerInterface → PaymentManager)
    P->>C: singleton(DiscountManagerInterface → DiscountManager)
    P->>C: singleton(ProvidesTelemetryInsights → TelemetryInsights)
    P->>C: singleton(TelemetryServiceInterface → TelemetryService)
    P->>L: terminating(fn() => Telemetry::run() nếu không console)
    P->>M: register()
    M->>M: Discover::in(src/Models).classes().extending(BaseModel)
    loop mỗi model class
        M->>M: guessContractClass(modelClass)
        M->>C: App::bind(contract, modelClass)
        M->>L: Route::model(camel(shortName), modelClass)
        alt App::isBooted()
            M->>L: Relation::morphMap([key => modelClass])
        end
    end

    L->>P: boot()
    alt ! config('lunar.database.disable_migrations')
        P->>L: loadMigrationsFrom(database/migrations)
    end
    P->>P: registerObservers()  Note over P: 18 observers + MediaObserver conditional
    P->>P: registerBuilderMacros()  Note over P: Builder::orderBySequence
    P->>P: registerBlueprintMacros()  Note over P: scheduling, dimensions, userForeignKey
    P->>E: registerStateListeners()  Note over E: 9 state classes × 3 events
    P->>L: ModelManifest::morphMap()
    alt runningInConsole()
        P->>L: publishes(config, tag 'lunar')
        P->>L: publishes(lang, tag 'lunar.translation')
        P->>L: publishes(migrations, tag 'lunar.migrations')
        P->>L: commands([7 commands])
        alt config('lunar.cart.prune_tables.enabled')
            P->>S: callAfterResolving(Schedule) → command('lunar:prune:carts')->daily()
        end
    end
    P->>L: Arr::macro('permutate', ...)
    P->>L: Str::macro('handle', slug with '_')
    P->>C: Converter::setMeasurements(config('lunar.shipping.measurements'))
    P->>E: listen(Login, CartSessionAuthListener@login)
    P->>E: listen(Logout, CartSessionAuthListener@logout)

    Note over L,T: ... request handled ...
    L->>T: terminating → Telemetry::run() (nếu không console)
    T->>T: shouldRun()? (opt-out flag, NullStore, đã chạy hôm nay?)
    T->>T: Cache::put('lunar_telemetry_last_attempt', now, endOfDay)
    T->>T: Http::timeout(3)->retry(3,100)->post(stats.lunarphp.io/api/insights, payload)
```

## 21.2 Model resolution

```mermaid
sequenceDiagram
    autonumber
    participant App as App Code
    participant LM as Lunar\Models\Product
    participant HME as HasModelExtending
    participant MM as ModelManifest
    participant Concrete as App\Models\Product

    Note over App: App đã gọi ModelManifest::replace(Contracts\Product, App\Models\Product)
    App->>LM: Product::modelClass()
    LM->>HME: modelClass() (static)
    HME->>MM: guessContractClass("Lunar\Models\Product")
    MM->>MM: shortName = "Product", namespace = "Lunar\Models"
    MM->>MM: tìm interface chứa "Lunar\Models\Contracts\Product"
    MM-->>HME: "Lunar\Models\Contracts\Product"
    HME->>MM: get("Lunar\Models\Contracts\Product")
    MM-->>HME: "App\Models\Product"
    HME-->>App: "App\Models\Product"

    App->>LM: Product::where('status','published')->get()
    LM->>HME: __callStatic('where', [...])
    HME->>HME: isLunarInstance()? false (modelClass != static::class)
    HME->>Concrete: (new App\Models\Product)->where(...)
    Concrete->>HME: newModelQuery()
    HME->>HME: concreteClass = App\Models\Product, parentClass = Lunar\Models\Product
    HME->>HME: parentClass != BaseModel && ! $this instanceof App\Models\Product
    HME->>HME: replicateInto(App\Models\Product) trong withoutEvents()
    HME->>HME: newEloquentBuilder(...)->setModel(replicated)
    Concrete-->>App: Collection<App\Models\Product>

    App->>Concrete: $product->save()
    Concrete->>HME: fireModelEvent('saved')
    HME->>HME: parent::fireModelEvent → dispatch("eloquent.saved: App\Models\Product")
    HME->>HME: lunarClass = str_replace('Contracts\\','', guessContractClass) = "Lunar\Models\Product"
    alt lunarClass != static::class
        HME->>HME: dispatch("eloquent.saved: Lunar\Models\Product")
    end
```

## 21.3 Pipeline execution (cart calculate)

```mermaid
sequenceDiagram
    autonumber
    participant App as App Code
    participant Cart as Models\Cart
    participant P as Illuminate\Pipeline
    participant S1 as CalculateLines
    participant PL as CartLine Pipeline
    participant S2 as ApplyShipping
    participant SM as ShippingManifest
    participant S3 as CalculateShippingSubTotal
    participant S4 as ApplyDiscounts
    participant DM as DiscountManager
    participant S5 as CalculateTax
    participant TX as TaxManager
    participant S6 as Calculate
    participant BP as Blink

    App->>Cart: calculate($force = false)
    alt ! $force && isCalculated()
        Cart-->>App: $this (short-circuit)
    else
        Cart->>P: send($cart)->through(config('lunar.cart.pipelines.cart'))->thenReturn()

        P->>S1: handle($cart, $next)
        loop mỗi cart line
            S1->>PL: send($line)->through(config('lunar.cart.pipelines.cart_lines'))
            PL->>PL: GetUnitPrice::handle($line, $next)
            PL->>PL: Pricing::currency()->qty()->customerGroups()->for()->get()
            PL-->>S1: $line với unitPrice, unitPriceInclTax
            S1->>BP: $cartLine->cacheProperties()
            S1->>S1: subTotal = round(unitPrice->unitDecimal(false) * factor * qty, decimal_places)
            S1->>S1: taxAmount=0, total=subTotal, subTotalDiscounted=subTotal, discountTotal=0
        end
        S1->>P: $next($cart)

        P->>S2: handle($cart, $next)
        S2->>SM: getShippingOption($cart) (nếu không có override)
        SM->>SM: getOption($cart, shippingAddress->shipping_option)
        SM->>SM: getOptions($cart) nếu cần
        SM-->>S2: ?ShippingOption
        S2->>S2: shippingBreakdown->items->put(identifier, ShippingBreakdownItem)
        S2->>P: $next($cart)

        P->>S3: handle($cart, $next)
        S3->>S3: shippingSubTotal = Price(sum(shippingBreakdown.items.price))
        S3->>P: $next($cart)

        P->>S4: handle($cart, $next)
        S4->>S4: cart.discounts = collect([]), cart.discountBreakdown = collect([])
        S4->>DM: apply($cart)
        DM->>DM: getDiscounts($cart) (memoized theo cache key)
        loop mỗi discount (priority desc, id asc)
            DM->>DM: discount->getType()->apply($cart)
            alt discount.stop && wasApplied
                DM->>DM: break
            end
        end
        DM-->>S4: $cart
        S4->>P: $next($cart)

        P->>S5: handle($cart, $next)
        loop mỗi cart line
            S5->>TX: setShippingAddress/setBillingAddress/setCurrency/setPurchasable/setCartLine/setTaxZone
            TX->>TX: getBreakdown($subTotalDiscounted ?? $subTotal)
            TX-->>S5: TaxBreakdown
            S5->>S5: line.taxBreakdown, line.taxAmount, line.total (tùy prices_inc_tax)
        end
        S5->>SM: getShippingOption($cart)
        alt có shipping option
            S5->>TX: getBreakdown(shippingSubTotal)
            S5->>S5: cart.shippingTaxTotal, cart.shippingTotal
        end
        S5->>S5: cart.taxTotal, cart.taxBreakdown (groupBy identifier)
        S5->>P: $next($cart)

        P->>S6: handle($cart, $next)
        S6->>S6: subTotal, subTotalDiscounted, discountTotal, total = Σ lines (+ shippingTotal)
        S6->>P: $next($cart)

        P-->>Cart: $cart
        Cart->>BP: $cart->cacheProperties()
        Cart-->>App: $cart (đã có totals)
    end
```

## 21.4 Shipping options resolution (với re-entrancy guard)

```mermaid
sequenceDiagram
    autonumber
    participant App as App Code
    participant SM as ShippingManifest
    participant P as Pipeline
    participant Mod as ShippingModifier
    participant Cart as Models\Cart

    App->>SM: getOptions($cart)
    alt $this->resolving === true
        SM-->>App: $this->options (guard, không chạy lại)
    else
        SM->>SM: $this->resolving = true
        SM->>P: send($cart)->through(ShippingModifiers::getModifiers())->thenReturn()
        loop mỗi modifier
            P->>Mod: handle($cart, $next)
            Mod->>Mod: tính toán (query DB, table rate, ...)
            opt cần subtotal
                Mod->>Cart: $cart->calculate()
                Cart->>Cart: chạy cart pipeline
                Cart->>SM: (qua ApplyShipping) getShippingOption($cart)
                SM->>SM: getOption → getOptions
                SM-->>Cart: $this->options (guard active)
                Cart-->>Mod: $cart với totals
            end
            Mod->>SM: addOption(new ShippingOption(...))
            SM->>SM: dedupe theo identifier, push nếu chưa có
            Mod->>P: $next($cart)
        end
        P-->>SM: $cart
        SM->>SM: $this->resolving = false (finally)
        SM-->>App: $this->options
    end
```

## 21.5 Event dispatch (login → cart associate)

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant Auth as Laravel Auth
    participant E as Event Dispatcher
    participant L as CartSessionAuthListener
    participant CS as CartSessionManager
    participant Cart as Models\Cart
    participant DB as Database

    U->>Auth: login(credentials)
    Auth->>Auth: authenticate
    Auth->>E: dispatch(Login)
    E->>L: login(Login $event)
    L->>L: is_lunar_user($event->user)?
    alt không phải Lunar user
        L-->>E: return (no-op)
    else
        L->>CS: current()
        CS->>CS: fetchOrCreate(auto_create, estimateShipping, calculate)
        alt session có cart_id
            CS->>DB: Cart::with(eager_load)->find(cart_id)
        else user có cart
            CS->>DB: user->carts()->unmerged()->active()->latest('id')->value('id')
        else
            CS->>DB: Cart::create([currency_id, channel_id, user_id, customer_id])
        end
        CS-->>L: ?Cart $currentCart

        alt $currentCart && ! $currentCart->user_id
            L->>CS: associate($currentCart, $event->user, config('lunar.cart.auth_policy'))
            CS->>Cart: $cart->associate($user, $policy)
            Note over Cart: policy 'merge' → merge guest cart vào user cart<br/>policy 'override' → gán user_id
            CS->>CS: use($cart) → session->put('lunar_cart', cart.id)
        end

        alt ! $currentCart
            L->>DB: Cart::whereUserId(user)->active()->first()
            alt tìm thấy
                L->>CS: use($userCart) → session->put('lunar_cart', id)
            end
        end
    end
```

## 21.6 Attribute cast round-trip

```mermaid
sequenceDiagram
    autonumber
    participant DB as Database
    participant M as Eloquent Model
    participant C as Casts\AsAttributeData
    participant FT as FieldType Instance
    participant App as App Code

    Note over DB: attribute_data = '{"name":{"field_type":"Lunar\\FieldTypes\\TranslatedText","value":{"en":"Shoe"}}}'

    App->>M: $product->attribute_data
    M->>C: get($model, 'attribute_data', $raw, $attributes)
    C->>C: isset($attributes['attribute_data'])?
    C->>C: json_decode($raw, true)
    C->>C: $returnData = new Collection
    loop mỗi (handle => item)
        C->>C: class_exists($item['field_type'])?
        alt không tồn tại
            C->>C: continue (bỏ qua im lặng)
        end
        C->>C: in_array(FieldType::class, class_implements($item['field_type']))?
        alt không implement
            C->>App: throw FieldTypeException('This field type is not supported.')
        end
        C->>FT: new $item['field_type']($item['value'])
        FT->>FT: setValue($item['value'])
        C->>C: $returnData->put($handle, $FT)
    end
    C-->>M: Collection<handle, FieldType>
    M-->>App: Collection

    App->>M: $product->attribute_data = collect(['name' => new TranslatedText(collect(['en' => 'Shoe']))])
    M->>C: set($model, 'attribute_data', $collection, $attributes)
    C->>C: $data = []
    loop mỗi (handle => $item)
        C->>C: $data[$handle] = ['field_type' => get_class($item), 'value' => $item->getValue()]
    end
    C-->>M: ['attribute_data' => json_encode($data)]
    M->>DB: UPDATE products SET attribute_data = '...'
```

---

# 22. FLOWCHARTS

## 22.1 Model manifest resolution

```mermaid
flowchart TD
    A["Gọi static::modelClass()"] --> B["ModelManifest::guessContractClass(static::class)"]
    B --> C["Reflection: shortName, namespace, interfaceNames"]
    C --> D{"Có interface nào chứa<br/>'Lunar\\Models\\Contracts\\{shortName}'?"}
    D -->|Có| E["contract = interface đó"]
    D -->|Không| F["contract = '{namespace}\\Contracts\\{shortName}'"]
    E --> G["ModelManifest::get(contract)"]
    F --> G
    G --> H{"Entry tồn tại trong $models?"}
    H -->|Có| I["return class đã đăng ký"]
    H -->|Không| J["return static::class (fallback)"]

    I --> K{"static::class == modelClass()?"}
    J --> K
    K -->|Có, không override| L["newModelQuery() → parent::newModelQuery()<br/>__callStatic → (new static)->method()<br/>fireModelEvent → chỉ dispatch class hiện tại"]
    K -->|Không, có override| M["newModelQuery() → replicateInto(concreteClass)<br/>__callStatic → (new concreteClass)->method()<br/>fireModelEvent → dispatch cả 2 class"]
```

## 22.2 Attribute cast

```mermaid
flowchart TD
    A["Đọc $model->attribute_data"] --> B{"isset($attributes['attribute_data'])?"}
    B -->|Không| C["return null"]
    B -->|Có| D["json_decode($raw, true)"]
    D --> E{"$data là array?"}
    E -->|Không (null/invalid)| F["foreach (null) → PHP warning/TypeError<br/>⚠ EDGE CASE"]
    E -->|Có| G["$returnData = new Collection"]
    G --> H["foreach ($data as $handle => $item)"]
    H --> I{"class_exists($item['field_type'])?"}
    I -->|Không| J["continue — BỎ QUA IM LẶNG"]
    I -->|Có| K{"in_array(FieldType::class,<br/>class_implements($item['field_type']))?"}
    K -->|Không| L["throw FieldTypeException<br/>'This field type is not supported.'"]
    K -->|Có| M["new $item['field_type']($item['value'])"]
    M --> N["$returnData->put($handle, $instance)"]
    J --> H
    N --> H
    H -->|hết| O["return Collection<handle, FieldType>"]

    O --> P["App: $product->attr('name')"]
    P --> Q["translateAttribute('name', $locale)"]
    Q --> R["$field = attribute_data->get('name')"]
    R --> S{"$field tồn tại?"}
    S -->|Không| T["return null"]
    S -->|Có| U["$translations = $field->getValue()"]
    U --> V{"is_iterable($translations) && $translations?"}
    V -->|Không| W["return $translations (raw)"]
    V -->|Có| X["$value = Arr::get($translations, $locale, Arr::first($translations))"]
    X --> Y{"$value truthy?"}
    Y -->|Không| Z["return null"]
    Y -->|Có| AA{"$value instanceof FieldType?"}
    AA -->|Không| AB["return $field->getValue() (raw)"]
    AA -->|Có| AC{"$value->getValue() truthy?"}
    AC -->|Không| AD["return $translations->first(fn($v) => $v->getValue())?->getValue()"]
    AC -->|Có| AE["return $value->getValue()"]
```

## 22.3 Cart calculate short-circuit

```mermaid
flowchart TD
    A["Cart::calculate($force = false)"] --> B{"$force === false?"}
    B -->|Không| F["Chạy pipeline"]
    B -->|Có| C{"isCalculated()?"}
    C --> D{"! blank($cart->total)"}
    D -->|Không| F
    D -->|Có| E{"Mọi line có ! blank($line->total)?"}
    E -->|Không| F
    E -->|Có| G["return $this (KHÔNG tính lại)"]
    F --> H["Pipeline::send($this)->through(config('lunar.cart.pipelines.cart'))->thenReturn()"]
    H --> I["$cart->cacheProperties() → Blink"]
    I --> J["return $cart"]
```

## 22.4 Shipping option resolution

```mermaid
flowchart TD
    A["ShippingManifest::getOption($cart, $identifier)"] --> B{"getOptionUsing closure được set?"}
    B -->|Có| C["$option = closure($cart, $identifier)"]
    C --> D{"$option truthy?"}
    D -->|Có| E["return $option"]
    D -->|Không| F["Fallback xuống getOptions()"]
    B -->|Không| F
    F --> G["getOptions($cart)"]
    G --> H{"$this->resolving?"}
    H -->|Có| I["return $this->options (guard)"]
    H -->|Không| J["$this->resolving = true"]
    J --> K["Pipeline::send($cart)->through(ShippingModifiers)"]
    K --> L["finally: $this->resolving = false"]
    L --> M["return $this->options"]
    M --> N["->where('identifier', $identifier)->first()"]
    E --> O["return ?ShippingOption"]
    N --> O

    P["ShippingManifest::getShippingOption($cart)"] --> Q{"$cart->shippingAddress?->shipping_option?"}
    Q -->|Không| R["return null"]
    Q -->|Có| S["getOption($cart, $cart->shippingAddress->shipping_option)"]
```

## 22.5 Login cart association

```mermaid
flowchart TD
    A["Login event"] --> B{"is_lunar_user($event->user)?"}
    B -->|Không| C["return (no-op)"]
    B -->|Có| D["$cart = CartSession::current()"]
    D --> E{"$cart tồn tại?"}
    E -->|Có| F{"$cart->user_id là null?"}
    F -->|Có| G["CartSession::associate($cart, $user, config('lunar.cart.auth_policy'))"]
    F -->|Không| H["Không làm gì"]
    E -->|Không| I["$userCart = Cart::whereUserId(user)->active()->first()"]
    I --> J{"Tìm thấy?"}
    J -->|Có| K["CartSession::use($userCart)"]
    J -->|Không| L["Không làm gì"]
    G --> M["session->put('lunar_cart', cart.id)"]
    K --> M
```

---

# 23. EDGE CASES & OPEN QUESTIONS

## 23.1 Edge cases trong code (đã xác nhận từ source)

### E1 — `ShippingModifier::handle()` default không gọi `$next`
**File**: `src/Base/ShippingModifier.php:15-18`
```php
public function handle(Cart $cart, Closure $next)
{
    //
}
```
**Vấn đề**: nếu subclass không override, pipeline dừng và `thenReturn()` trả `null`. Mọi modifier thực tế phải override và `return $next($cart);`.
**Khuyến nghị rebuild**: hoặc (a) giữ nguyên để tương thích, hoặc (b) đổi thành `return $next($cart);` và document là breaking change.

### E2 — `Vimeo` field type không được đăng ký
**File**: `src/FieldTypes/Vimeo.php` tồn tại nhưng `FieldTypeManifest::__construct()` (FieldTypeManifest.php:28-37) không có `Vimeo::class`.
**Hệ quả**: `FieldTypeManifest::getTypes()` không trả Vimeo → admin không hiển thị option này. Nếu DB có attribute `type = Lunar\FieldTypes\Vimeo`, cast `AsAttributeData` vẫn hoạt động (vì `class_exists` + implement `FieldType`).
**Khuyến nghị**: thêm vào manifest khi rebuild, hoặc document là deprecated.

### E3 — `AttributeManifest` key không khớp `attribute_type` trong DB
`addType()` dùng `Str::lower(class_basename($type))` → `productvariant` (không underscore). Nhưng `Attribute::$attribute_type` lưu morph name `product_variant`.
**Hệ quả**: `AttributeManifest::getType('product_variant')` → `null`.
**Ai bị ảnh hưởng**: bất kỳ code nào gọi `getType()` với morph name. `getSearchableAttributes()` không bị ảnh hưởng (nhận morph name trực tiếp).
**Khuyến nghị rebuild**: dùng morph name làm key, hoặc chuẩn hoá cả 2.

### E4 — `config/media.php` key `product-option` không khớp `Str::snake()`
`Str::snake('ProductOption')` = `product_option` (underscore), config key = `product-option` (hyphen).
**Hệ quả**: `HasMedia::getDefinitionClass()` bước 1 fail → fallback bước 2/3/4 → `StandardMediaDefinitions`.
**Tác động thực tế**: **không có** vì cả 2 đều trỏ `StandardMediaDefinitions`. Nhưng nếu app override `product-option` → **không có hiệu lực**.
**Khuyến nghị**: sửa key thành `product_option` (breaking) hoặc hỗ trợ cả 2.

### E5 — `AsAttributeData::get()` không handle JSON `null`
```php
if (! isset($attributes[$key])) return null;
$data = json_decode($attributes[$key], true);
foreach ($data as $key => $item) { ... }     // ← nếu $data = null → warning
```
**Trigger**: column có giá trị string `'null'` (JSON null) thay vì SQL NULL.
**Khuyến nghị**: thêm `if (! is_array($data)) return new Collection;`.

### E6 — `Casts\Price::get()` mất dấu âm
`preg_replace('/[^0-9]/', '', $value)` xoá dấu `-`.
**Trigger**: giá âm (refund, credit, discount line).
**Hệ quả**: `-1500` → `1500`.
**Khuyến nghị**: dùng `preg_replace('/[^0-9\-]/', '', $value)` hoặc validate trước.

### E7 — `Casts\TaxBreakdown::get()` TypeError nếu currency không tồn tại
```php
$currency = Blink::once("currency_{$amount->currency_code}", fn() => Currency::whereCode(...)->first());
return [$key => new TaxBreakdownAmount(price: new Price($amount->value, $currency), ...)];
```
`Price::__construct(..., Currency $currency, ...)` — nếu `$currency = null` → TypeError.
**Trigger**: currency bị xoá sau khi order được tạo.
**Khuyến nghị**: fallback `Currency::getDefault()` hoặc throw exception rõ ràng.

### E8 — `Casts\ShippingBreakdown::get()` cùng vấn đề E7
`Currency::whereCode($shipping->currency->code)->first()` có thể `null` → TypeError.

### E9 — Double-encoding trong `serialize()` của `TaxBreakdown`/`ShippingBreakdown`
```php
public function serialize($model, $key, $value, $attributes)
{
    return json_encode($this->set($model, $key, $value, $attributes));
}
```
`set()` trả `[$key => jsonString]` → `json_encode` → `{"tax_breakdown":"[...]"}`.
**Hệ quả**: `$order->toArray()['tax_breakdown']` là **string**, không phải array.
**Khuyến nghị**: `return $this->set(...)[$key];` (chỉ trả JSON string của value).

### E10 — `Casts\DiscountBreakdown::get()` N+1 query
`OrderLine::find($line->id)` trong vòng lặp → N query.
**Khuyến nghị**: eager load hoặc batch query.

### E11 — `Casts\DiscountBreakdown` không round-trip
`get()` trả `Collection<stdClass>`, `set()` nhận `Collection<{discount_id, lines, total}>`.
**Hệ quả**: không thể `$order->discount_breakdown = $order->discount_breakdown` (sẽ lỗi vì stdClass không có `discount_id`).
**Khuyến nghị**: document rõ hoặc tạo VO tương ứng.

### E12 — `CachesProperties` prefix collision khi `id` null
`get_class($this).$this->id.'_'` → nếu `$this->id = null` → prefix `Class_`.
**Hệ quả**: mọi instance chưa save chia sẻ cache.
**Trigger**: `new Cart` rồi gọi `calculate()` trước khi `save()`.
**Khuyến nghị**: dùng `spl_object_id($this)` khi `id` null.

### E13 — `CachesProperties` không invalidate khi update
`$cart->update(['coupon_code' => 'X'])` không xoá Blink cache → `calculate()` short-circuit trả totals cũ.
**Khuyến nghị**: gọi `recalculate()` sau mọi mutation, hoặc thêm hook `updating` để flush Blink.

### E14 — `ShippingManifest::addOptions()` không dedupe
Khác `addOption()`. Merge 2 collection cùng identifier → 2 option.
**Khuyến nghị**: document rõ hoặc dedupe.

### E15 — `ShippingBreakdown` key không nhất quán
- `ApplyShipping` dùng `put(identifier, item)` → key = identifier
- `Casts\ShippingBreakdown::get()` dùng `mapWithKeys(fn($s, $key) => [$key => ...])` → key = index số

**Hệ quả**: code đọc `$breakdown->items->get('standard')` hoạt động trên cart nhưng **không** trên order đọc từ DB.
**Khuyến nghị**: chuẩn hoá dùng identifier.

### E16 — `Arr::permutate()` bỏ qua giá trị falsy
```php
foreach ($a as $valueA) {
    if ($valueA) { ... }     // ← skip 0, '', '0', false, null
}
```
**Trigger**: product option value có ID `0` (không thể) hoặc label rỗng.
**Hệ quả**: tổ hợp bị thiếu.
**Khuyến nghị**: dùng `if ($valueA !== null)`.

### E17 — `Jobs\Currencies\CreateCurrencyPrices` null dereference
```php
$default = Currency::where('default', true)->first();
if ($default->id == $this->currency->id) { ... }   // ← $default có thể null
```
**Trigger**: không có currency default (DB chưa seed).
**Khuyến nghị**: `if (! $default) return;` trước.

### E18 — `Jobs\Orders\MarkAsNewCustomer` join không định nghĩa alias
```php
->join($ordersTable, "{$ordersTable}.id", '=', 'order_id')
```
`'order_id'` không có table prefix → ambiguous nếu join nhiều bảng. Thực tế chỉ join 1 bảng nên OK, nhưng fragile.

### E19 — `Validation\CartLine\CartLineStock` null dereference
```php
return $purchasable->canBeFulfilledAtQuantity($quantity) ? ...
```
Nếu `$purchasable = null` (không tìm thấy cart line) → Error.
**Khuyến nghị**: guard `if (! $purchasable) return $this->pass();`.

### E20 — `Validation\CartLine\CartLineQuantity` tiếp tục sau `fail()`
`fail()` throw exception, nên các `if` sau không chạy. Nhưng nếu ai đó refactor `fail()` để không throw → logic sẽ chạy tiếp và có thể throw nhiều message.
**Khuyến nghị**: document rằng `fail()` **luôn throw**.

### E21 — `Addons\Manifest::formatPackage()` — `$config` dead code
```php
$config = config('lunar.addons.'.$package['name'], ['license' => null]);
// $config KHÔNG được dùng trong return
```
**Hệ quả**: không thể override license/edition qua config. Config key `lunar.addons` không tồn tại trong core.

### E22 — `Addons\Manifest::formatPackage()` — `$autoload` có thể undefined
```php
$autoload = $package['autoload']['psr-4'][$namespace.'\\'];
```
Nếu package không khai báo PSR-4 cho namespace của provider → **undefined array key** + `Str::remove(null)` → TypeError.
**Khuyến nghị**: guard.

### E23 — `ModelManifest::add()` không validate contract
Chỉ validate `is_subclass_of($modelClass, Model::class)`. Không validate `$modelClass implements $interfaceClass`.
**Hệ quả**: `ModelManifest::replace(Contracts\Product::class, App\Models\Order::class)` sẽ "thành công" nhưng gây type error runtime.

### E24 — `ModelManifest::register()` chạy 1 lần, không idempotent
Nếu provider register 2 lần (hiếm) → `$models` bị reset? Không — `register()` chỉ gán lại từng key, không reset mảng. Nhưng nếu app gọi `add()` **trước** `register()` → bị ghi đè.

### E25 — `HasModelExtending::getTable()` khi `$this->table` được set
```php
if (! empty($this->table)) return $this->table;
```
Nếu subclass set `$table = 'custom_products'` → trả `'custom_products'` (**không** prefix). Nhưng `BaseModel::__construct` đã prepend prefix vào `$this->table` → lần gọi sau trả `'lunar_custom_products'`. **Hành vi phụ thuộc thời điểm gọi**.

### E26 — `Casts\Price` unit quantity fallback chain
```php
$model->priceable->unit_quantity ?? $model->unit_quantity ?? 1
```
Nếu `$model` là `OrderLine` (không có `priceable` relation) → `$model->priceable` là `null` → `null->unit_quantity` → **Error** trong PHP 8 (nullsafe không được dùng). Thực tế `OrderLine` có `purchasable` morph, không phải `priceable` → `$model->priceable` trả `null` qua `__get` → `null->unit_quantity` → **Error: Attempt to read property on null**? 

Kiểm tra lại: `$model->priceable` trên `OrderLine` — Eloquent `__get` gọi `getAttribute('priceable')` → không có attribute, không có relation → trả `null`. Rồi `null->unit_quantity` → PHP 8 throw `Error: Attempt to read property "unit_quantity" on null`. Nhưng `??` không bắt được lỗi này (chỉ bắt null).

**Kết luận**: `Casts\Price` **chỉ an toàn** khi model có `priceable` relation HOẶC có attribute `unit_quantity`. `OrderLine` có `unit_quantity` attribute nhưng vẫn lỗi trước khi tới đó.

**Khuyến nghị**: dùng `optional($model->priceable)->unit_quantity ?? $model->unit_quantity ?? 1`.

### E27 — `Traits\HasChannels::scheduleChannel()` dùng `sync()`
Xoá các channel không có trong danh sách. Không phải "thêm" mà là "thay thế".
**Khuyến nghị**: document rõ, hoặc đổi sang `syncWithoutDetaching()`.

### E28 — `HasCustomerGroups::bootHasCustomerGroups()` set `starts_at = now()` cho mọi group
Kể cả group `enabled = false`. Không nhất quán với `HasChannels` (chỉ default mới có `starts_at`).

### E29 — `scopeChannel()`/`scopeCustomerGroup()` cửa sổ 1 giây
`$endsAt = now()->addSecond()` → một entity hết hạn ngay bây giờ vẫn active thêm 1s.
**Khuyến nghị**: document hoặc dùng `now()`.

### E30 — `OrderReferenceGenerator` dùng `$order->id` trước khi save
`FillOrderFromCart` gọi `$order->save()` trước, rồi `update(['reference' => ...])`. Nhưng `CreateOrderLines` có `if (! $order->id) $order->save();` — nếu pipeline chạy trên order chưa save, `reference` sẽ dựa trên `id = null` → `str_pad(null, 8, '0')` → `"00000000"`.

### E31 — `TelemetryService::shouldRun()` — `Cache::get()` trả string
`now()->parse($lastAttempt)` — `$lastAttempt` là ISO8601 string. `now()->parse()` là method trên Carbon instance → OK. Nhưng nếu cache driver serialize khác → có thể fail.
**Khuyến nghị**: dùng `Carbon::parse()`.

### E32 — `TelemetryService` ghi cache trước HTTP → mất telemetry nếu request fail
Có chủ đích (comment trong code), nhưng nghĩa là 1 lần fail = mất 1 ngày dữ liệu.

### E33 — `LunarServiceProvider` không đăng ký `lunar()` helper
CONTEXT.md đề cập `helper lunar()` nhưng **không tồn tại** trong `src/helpers.php`. Chỉ có 3 function.

### E34 — `Facades\DB::connection()` override không nhận tham số
```php
public static function connection()
{
    return parent::connection(config('lunar.database.connection'));
}
```
Signature gốc là `connection($name = null)`. Override này **bỏ tham số** → `DB::connection('mysql')` sẽ bị ignore và luôn dùng `lunar.database.connection`. **Breaking** so với Laravel DB facade.

### E35 — `HasMedia::bootHasMedia(array $attributes = [])`
Signature có tham số `$attributes` nhưng không dùng. Laravel gọi `boot{Trait}()` không tham số → OK, nhưng không nhất quán.

### E36 — `MediaObserver` query `$media->model()->first()`
`$media->model()` là `MorphTo`. `.first()` trên MorphTo → query model. Nếu model đã bị xoá → `blank($owner)` → return. OK.

### E37 — `ProductObserver::deleting` — force delete variants
```php
$product->variants()->withTrashed()->get()->each->forceDelete();
```
`forceDelete()` trên mỗi variant → trigger `ProductVariantObserver::deleting` với `isForceDeleting() = true` → xoá prices/values/images. Đúng.

### E38 — `CurrencyObserver::updated` tự tắt `sync_prices`
```php
if ($currency->default && $currency->sync_prices) {
    $currency->updateQuietly(['sync_prices' => false]);
}
```
`updateQuietly` không fire observer → không đệ quy. Nhưng nếu user set `default = true, sync_prices = true` cùng lúc → `sync_prices` bị tắt **âm thầm**.

### E39 — `PriceObserver` implements `ShouldHandleEventsAfterCommit`
Job `SyncPriceCurrencies` chỉ dispatch sau commit. Nếu transaction rollback → không dispatch. Đúng.

### E40 — `Jobs\Currencies\SyncPriceCurrencies` nhân `exchange_rate` không round
```php
'price' => $this->price->price->value * $currency->exchange_rate,
```
Kết quả là `float` → gán vào cột int → MySQL truncate, Postgres có thể lỗi.
**Khuyến nghị**: `(int) round(...)`.

## 23.2 Open Questions (cần stakeholder trả lời trước khi rebuild)

| # | Câu hỏi | Ảnh hưởng |
|---|---|---|
| Q1 | `Vimeo` field type có cần đăng ký mặc định không? (E2) | Admin UX |
| Q2 | `ShippingModifier::handle()` default có nên gọi `$next`? (E1) | Breaking change cho app hiện có |
| Q3 | `Casts\Price` có cần hỗ trợ số âm? (E6) | Refund/credit note |
| Q4 | `serialize()` double-encoding có phải bug cần fix? (E9) | API response shape |
| Q5 | `DiscountBreakdown` cast có nên round-trip được? (E11) | Re-save order |
| Q6 | `CachesProperties` có nên invalidate khi model update? (E13) | Correctness |
| Q7 | `ShippingBreakdown` key nên là identifier hay index? (E15) | API contract |
| Q8 | `ModelManifest::add()` có nên validate contract? (E23) | Fail-fast vs linh hoạt |
| Q9 | `Facades\DB::connection()` có nên nhận tham số? (E34) | Backward compat |
| Q10 | `AttributeManifest` key nên là morph name hay class basename? (E3) | Extension API |
| Q11 | `config/media.php` key `product-option` có phải typo? (E4) | Config override |
| Q12 | Telemetry có cần config key để tắt (thay vì chỉ `optOut()`)? | Ops |
| Q13 | `lunar.addons` config có cần tồn tại (hiện dead code)? (E21) | Addon licensing |
| Q14 | `SyncPriceCurrencies` có nên round giá trị? (E40) | Data integrity |
| Q15 | `CartLineStock`/`CartLineQuantity` có nên guard null purchasable? (E19) | Robustness |
| Q16 | `CreateOrderLines` có nên dùng `Arr::diff` (treewalker) hay so sánh hash? | Performance |
| Q17 | `Casts\DiscountBreakdown::get()` N+1 có cần fix? (E10) | Performance |
| Q18 | `scopeChannel`/`scopeCustomerGroup` cửa sổ 1s có phải intentional? (E29) | Availability semantics |
| Q19 | `HasChannels::scheduleChannel()` dùng `sync()` (xoá) có phải intentional? (E27) | Data loss risk |
| Q20 | `ProductAssociation` enum có cần thêm type mới (bundle, related)? | Product features |

## 23.3 Ghi chú cho team rebuild

1. **Ưu tiên bảo toàn hành vi hơn là "sửa bug"**: đây là package đang chạy production với hàng nghìn install. Mọi thay đổi hành vi cần migration path.

2. **`Casts` là contract dữ liệu, không phải implementation detail**: định dạng JSON trong DB (`attribute_data`, `tax_breakdown`, `shipping_breakdown`, `discount_breakdown`) phải giữ **byte-for-byte tương thích** nếu muốn migrate dữ liệu cũ.

3. **`ModelManifest` là extension point #1**: nếu rebuild không có cơ chế này, mọi app đang override model sẽ phải fork.

4. **Pipeline order là business logic**: `CalculateLines → ApplyShipping → CalculateShippingSubTotal → ApplyDiscounts → CalculateTax → Calculate` — đổi thứ tự sẽ đổi kết quả tính tiền.

5. **`prices_inc_tax()` là global switch**: ảnh hưởng `line.total`, `cart.shippingTotal`, và mọi phép tính tax. Phải implement đúng ở mọi nơi.

6. **Int minor units**: không dùng float cho tiền ở bất kỳ đâu. `Price::value` là `int`, `Currency::factor` là `10^decimal_places`.

7. **`Blink` (request-scoped cache)** là dependency ẩn: `HasDefaultRecord::getDefault()`, `CachesProperties`, `Casts\TaxBreakdown`, `Pipelines\CartLine\GetUnitPrice` đều dùng. Rebuild cần cơ chế tương đương (request-scoped memoization) hoặc bỏ và chấp nhận N+1.

8. **`spatie/laravel-activitylog`** là dependency cứng cho `LogsActivity` trait + `OrderObserver` + `TransactionObserver`. Rebuild cần bảng `activity_log` tương đương.

9. **`spatie/laravel-medialibrary`** là dependency cứng cho `HasMedia` + `MediaObserver` + `StandardMediaDefinitions`.

10. **`lukascivil/treewalker`** là dependency cho `Utils\Arr::diff()` — dùng trong 3 pipeline order creation. Rebuild cần thuật toán diff tương đương (trả `{new, edited, removed}`).

---

## Phụ lục A — Bảng file ↔ mục

| File | Mục |
|---|---|
| `src/LunarServiceProvider.php` | §1 |
| `src/helpers.php` | §16 |
| `src/Base/BaseModel.php` | §2.10 |
| `src/Base/ModelManifest.php` | §2 |
| `src/Base/ModelManifestInterface.php` | §2.2 |
| `src/Base/AttributeManifest.php` | §3.1 |
| `src/Base/AttributeManifestInterface.php` | §3.1 |
| `src/Base/FieldTypeManifest.php` | §4.1 |
| `src/Base/FieldTypeManifestInterface.php` | §4.1 |
| `src/Base/FieldType.php` | §3.4 |
| `src/Base/ShippingManifest.php` | §5.1 |
| `src/Base/ShippingManifestInterface.php` | §5.1 |
| `src/Base/ShippingModifiers.php` | §5.3 |
| `src/Base/ShippingModifier.php` | §5.4 |
| `src/Base/Purchasable.php` | §5.2 |
| `src/Base/CartSessionInterface.php` | §1.3 |
| `src/Base/PaymentTypeInterface.php` | §9.3-9.5 |
| `src/Base/PricingManagerInterface.php` | §9.1 |
| `src/Base/DiscountManagerInterface.php` | §6.3 |
| `src/Base/TaxDriver.php` | §6.3 |
| `src/Base/Migration.php` | §1.4 |
| `src/Base/CartLineModifier.php` | §1.3 |
| `src/Base/CartModifiers.php` | §1.3 |
| `src/Base/OrderModifier.php` | §1.3 |
| `src/Base/StandardMediaDefinitions.php` | §10.5 |
| `src/Base/TelemetryService.php` | §19 |
| `src/Base/TelemetryInsights.php` | §19.3 |
| `src/Base/ProvidesTelemetryInsights.php` | §19.6 |
| `src/Base/Addressable.php` | §10.16 |
| `src/Base/LunarUser.php` | §10.16 |
| `src/Base/Enums/ProductAssociation.php` | §17.9 |
| `src/Base/Casts/AsAttributeData.php` | §3.5 |
| `src/Base/Casts/Price.php` | §7.2 |
| `src/Base/Casts/TaxBreakdown.php` | §7.3 |
| `src/Base/Casts/DiscountBreakdown.php` | §7.4 |
| `src/Base/Casts/ShippingBreakdown.php` | §7.5 |
| `src/Base/Casts/CouponString.php` | §7.6 |
| `src/Base/ValueObjects/Cart/*` | §8.3-8.10 |
| `src/Base/DataTransferObjects/*` | §9 |
| `src/Base/Traits/*` | §10 |
| `src/Base/Validation/*` | §20.7 |
| `src/Addons/Manifest.php` | §18 |
| `src/FieldTypes/*` | §3.4 |
| `src/DataTypes/Price.php` | §8.1 |
| `src/DataTypes/ShippingOption.php` | §5.2 |
| `src/Events/PaymentAttemptEvent.php` | §11.1 |
| `src/Observers/*` | §12 |
| `src/Listeners/CartSessionAuthListener.php` | §11.3 |
| `src/Facades/*` | §1.6 |
| `src/Exceptions/*` | §15 |
| `src/Jobs/*` | §13 |
| `src/Console/*` | §14 |
| `src/Generators/UrlGenerator.php` | §10.4 |
| `src/Utils/Arr.php` | §16.5 |
| `src/Utils/MeasurementConverter.php` | §16.6 |
| `src/Rules/*` | §16.7-16.8 |
| `src/Validation/*` | §20 |
| `src/Pipelines/*` | §6 |
| `src/Managers/*` | §1.3, §6.3, §6.6 |
| `src/Pricing/DefaultPriceFormatter.php` | §8.1 |
| `src/Search/ScoutIndexer.php` | §10.8 |
| `config/*.php` | §17 |
| `composer.json` | §1.1 |

**Hết tài liệu.**
