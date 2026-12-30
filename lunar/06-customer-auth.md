# 06 — Customer, CustomerGroup, User, Address, Authentication, Authorization, Staff

> **Phạm vi:** domain khách hàng (B2C + B2B), sổ địa chỉ, phân nhóm khách hàng (customer group), quan hệ User ↔ Customer, tích hợp authentication của Laravel, authorization (Spatie permission) và staff của admin panel.
>
> **Nguyên tắc đọc:** mọi kết luận đều kèm `file:line` để team rebuild đối chiếu. Những chỗ tài liệu yêu cầu khác với code thực tế được đánh dấu **⚠ DISCREPANCY** và tổng hợp ở §18.
>
> **Base path:** `packages/core` = `lunar/packages/core`, `packages/admin` = `lunar/packages/admin`.

---

## 0. Actors & entry points

### 0.1 Actors

| Actor | Định danh trong hệ thống | Quyền trong domain này |
|---|---|---|
| **Guest** | Không có `user_id`, không có `customer_id` | Tạo cart session, nhập địa chỉ dạng array, xem giá theo `CustomerGroup::getDefault()` |
| **User** (storefront account) | Model Laravel tại `config('auth.providers.users.model')`, implement `Lunar\Base\LunarUser` | Sở hữu **nhiều** `Customer`, có `carts`, `orders`, `latestCustomer()` |
| **Customer** (hồ sơ thương mại) | `lunar_customers` | Sở hữu `addresses`, `orders`, `carts`, `customerGroups`, `discounts` |
| **Staff** (admin) | `lunar_staff` + guard `staff` | CRUD customer/group/staff theo permission |
| **Developer** | — | Override model qua `ModelManifest`, override action qua config, mở rộng admin qua `LunarPanel::extensions()` |

**Điểm cực kỳ quan trọng cho team rebuild:** Lunar **tách đôi** khái niệm "người đăng nhập" (User) và "hồ sơ khách hàng" (Customer). Một User có thể gắn N Customer (B2B: một người quản lý nhiều pháp nhân). Giá, địa chỉ, đơn hàng, giỏ hàng đều gắn vào **Customer**, không gắn vào User. User chỉ là "danh tính đăng nhập".

```
User (auth)  ──< customer_user >──  Customer  ──< addresses
   │                                   │──────< orders
   │──────< carts (user_id)            │──────< carts (customer_id)
   │──────< orders (user_id)           │──────< customer_customer_group >── CustomerGroup
```

### 0.2 Entry points (class / method / route)

| Entry point | Loại | Auth yêu cầu | Ghi chú |
|---|---|---|---|
| `Lunar\Models\Customer` | Eloquent model | — | `packages/core/src/Models/Customer.php` |
| `Lunar\Models\CustomerGroup` | Eloquent model | — | |
| `Lunar\Models\Address` | Eloquent model | — | |
| `Lunar\Models\Country`, `Lunar\Models\State` | Eloquent model | — | Dữ liệu tham chiếu |
| `Lunar\Models\UserPermission` | Eloquent model | — | **Không có bảng** — xem §18 |
| `Lunar\Base\Traits\LunarUser` | Trait cho User model | — | `customers()`, `carts()`, `latestCustomer()`, `orders()` |
| `Lunar\Managers\StorefrontSessionManager` | Manager (singleton) | — | Channel/currency/customer group/customer theo session |
| `Lunar\Managers\CartSessionManager` | Manager (singleton) | — | `current()`, `associate()`, `createOrder()` |
| `Lunar\Actions\Carts\AssociateUser` | Action | — | Gắn user vào cart, policy merge/override |
| `Lunar\Actions\Carts\MergeCart` | Action | — | Merge lines |
| `Lunar\Actions\Carts\AddAddress` | Action | — | Copy address → cart_address |
| `Lunar\Listeners\CartSessionAuthListener` | Event listener | — | Hook `Login` / `Logout` |
| `Lunar\Observers\CustomerObserver` | Observer | — | `deleting` — dọn FK |
| `Lunar\Observers\CustomerGroupObserver` | Observer | — | Đảm bảo 1 default |
| `Lunar\Observers\AddressObserver` | Observer | — | Đảm bảo 1 default shipping/billing |
| `Lunar\Admin\Models\Staff` | Eloquent model (admin) | guard `staff` | Filament user |
| `Lunar\Admin\Auth\Manifest` | Permission/role registry | staff | Facade `LunarAccessControl` |
| Filament panel `/lunar` | HTTP | `staff` guard | `LunarPanelManager::defaultPanel()` |

### 0.3 Use case index

| ID | Tên | Actor |
|---|---|---|
| UC-CUS-01 | Tạo customer (admin) | Staff |
| UC-CUS-02 | Sửa customer + gán customer group | Staff |
| UC-CUS-03 | Xoá customer (hard delete, dọn FK) | Staff |
| UC-CUS-04 | Xem customer + thống kê chi tiêu | Staff |
| UC-CUS-05 | Gán customer vào user (B2B) | Developer / storefront |
| UC-CUS-06 | Resolve "current customer" cho storefront | System |
| UC-GRP-01 | Tạo customer group | Staff |
| UC-GRP-02 | Đặt customer group mặc định | Staff |
| UC-GRP-03 | Xoá customer group (chặn nếu còn customer) | Staff |
| UC-GRP-04 | Gán product/collection/discount vào group (có scheduling) | Staff |
| UC-ADR-01 | Thêm địa chỉ cho customer | Staff / storefront |
| UC-ADR-02 | Đặt địa chỉ shipping/billing mặc định | Staff / storefront |
| UC-ADR-03 | Copy địa chỉ customer → cart address | System |
| UC-AUTH-01 | Đăng nhập storefront → merge cart | User |
| UC-AUTH-02 | Đăng xuất → xoá cart session | User |
| UC-AUTH-03 | Đăng nhập admin | Staff |
| UC-AUTH-04 | Tạo admin đầu tiên (CLI) | Developer |
| UC-ACL-01 | Gán role cho staff | Staff (có `settings:manage-staff`) |
| UC-ACL-02 | Sửa permission của role (Access Control matrix) | Staff |
| UC-ACL-03 | Kiểm tra quyền khi vào resource | System |

---

## 1. Customer

### 1.1 Định nghĩa

`Lunar\Models\Customer` — hồ sơ thương mại của khách. Là **chủ thể** của địa chỉ, đơn hàng, giỏ hàng, customer group và discount.

`packages/core/src/Models/Customer.php:33`

```php
class Customer extends BaseModel implements Contracts\Customer
{
    use HasAttributes;        // attribute_data + mappedAttributes
    use HasFactory;
    use HasMacros;            // runtime macro
    use HasPersonalDetails;   // fullName accessor
    use HasTranslations;      // translate()/translateAttribute()/attr()
    use LogsActivity;         // spatie activitylog
    use Searchable;           // Laravel Scout
```

### 1.2 Fields

| Cột | Kiểu DB | Null | Default | Ghi chú nghiệp vụ |
|---|---|---:|---|---|
| `id` | bigint unsigned AI PK | — | — | |
| `title` | string(255) | ✔ | null | "Mr.", "Ms."… **Admin form bắt buộc** (⚠ khác DB) |
| `first_name` | string(255) | ✘ | — | Bắt buộc ở DB level |
| `last_name` | string(255) | ✘ | — | Bắt buộc ở DB level |
| `company_name` | string(255) | ✔ | null | Dùng cho B2B; ưu tiên hiển thị ở global search |
| `tax_identifier` | string(255) | ✔ | null | **Trước 2025 tên là `vat_no`**, rename ở `2025_02_14_100030_rename_vat_no_at_customers_table.php` |
| `account_ref` | string(255) | ✔ | null | Index. Mã khách hàng nội bộ (ERP/CRM) |
| `attribute_data` | json | ✔ | null | Thêm ở `2022_05_19_100000_add_attributes_to_customers_table.php`. Cast `AsAttributeData` |
| `meta` | json | ✔ | null | Cast `AsArrayObject` — túi dữ liệu tự do |
| `created_at`, `updated_at` | timestamp | ✔ | null | |

**Không có** `deleted_at` → Customer **không** dùng soft delete (xem §11).

`$guarded = []` (`Customer.php:50`) → **mọi cột đều mass-assignable**. Đây là chủ ý (package cho phép app tự kiểm soát), nhưng khi rebuild cần bật whitelist ở tầng API.

**Casts** (`Customer.php:53-56`):
```php
'attribute_data' => AsAttributeData::class,  // Lunar\Base\Casts\AsAttributeData
'meta'           => AsArrayObject::class,    // Illuminate\Database\Eloquent\Casts\AsArrayObject
```

### 1.3 Relations

| Method | Kiểu | Bảng/pivot | Cột pivot | Source |
|---|---|---|---|---|
| `customerGroups()` | `BelongsToMany` → `CustomerGroup::modelClass()` | `{prefix}customer_customer_group` | `withTimestamps()` (chỉ `created_at`,`updated_at`) | `Customer.php:60-68` |
| `users()` | `BelongsToMany` → `config('auth.providers.users.model')` | `{prefix}customer_user` | `withTimestamps()` | `Customer.php:70-78` |
| `discounts()` | `BelongsToMany` → `Discount::modelClass()` | `{prefix}customer_discount` | `withTimestamps()` | `Customer.php:80-88` |
| `addresses()` | `HasMany` → `Address::modelClass()` | `{prefix}addresses.customer_id` | — | `Customer.php:90-93` |
| `orders()` | `HasMany` → `Order::modelClass()` | `{prefix}orders.customer_id` | — | `Customer.php:95-98` |
| `carts()` | `HasMany` → `Cart::modelClass()` | `{prefix}carts.customer_id` | — | `Customer.php:100-103` |
| `mappedAttributes()` | `MorphToMany` → `Attribute::modelClass()` | `{prefix}attributables` (`attributable_type`,`attributable_id`) | `withTimestamps()` | `Customer.php:105-112` |

**Lưu ý rebuild:** `mappedAttributes()` **ghi đè** method cùng tên của trait `HasAttributes` (`packages/core/src/Base/Traits/HasAttributes.php:28-31` khai báo `HasMany` theo `attribute_type`). Với Customer/CustomerGroup, quan hệ thật là **morphToMany qua bảng `attributables`**. Đây là điểm dễ implement sai.

`Contracts\Customer` (`packages/core/src/Models/Contracts/Customer.php:9-35`) **chỉ** khai báo: `customerGroups`, `users`, `addresses`, `orders`, `mappedAttributes`. `carts()` và `discounts()` tồn tại trên class nhưng **không** nằm trong contract → nếu app thay model bằng class khác implement contract, 2 quan hệ này có thể mất. Rebuild nên đưa vào contract.

### 1.4 `fullName`

`packages/core/src/Base/Traits/HasPersonalDetails.php:12-21`

```php
public function getFullNameAttribute()
{
    return trim(preg_replace('/\s+/', ' ', "{$this->title} {$this->first_name} {$this->last_name}"));
}
```

Quy tắc:
1. Nối `title + " " + first_name + " " + last_name`.
2. Gộp mọi chuỗi whitespace liên tiếp thành 1 space (`/\s+/` → `' '`).
3. `trim()` hai đầu.

Hệ quả (đã kiểm chứng bằng test `tests/core/Unit/Models/CustomerTest.php:75-107`):
- `title=null, first=Tony, last=Stark` → `"Tony Stark"`
- `title=Mr., first=Tony, last=Stark` → `"Mr. Tony Stark"`
- `first=""` → `"Mr. Stark"` (không có space đôi)
- `last=""` → `"Mr. Tony"`

Accessor name: `fullName` (camelCase) — Laravel map sang `full_name` khi serialize.

### 1.5 `latestCustomer()`

`packages/core/src/Base/Traits/LunarUser.php:25-28`

```php
public function latestCustomer(): ?Customer
{
    return $this->customers()->orderBy('created_at', 'desc')->orderBy('id', 'desc')->first();
}
```

Business rule:
- Sort **`created_at` DESC, sau đó `id` DESC** (tie-break khi cùng timestamp — rất hay xảy ra vì test freeze time).
- `created_at` là **created_at của bảng `customers`**, không phải của pivot.
- Trả `null` nếu user chưa gắn customer nào.

Đây là **quy tắc chọn customer mặc định** cho toàn hệ thống: `AssociateUser`, `CartSessionManager::createNewCart`, `StorefrontSessionManager::initCustomer` đều dùng nó.

### 1.6 Search (Scout)

`Customer` dùng trait `Lunar\Base\Traits\Searchable` → `CustomerIndexer` (`packages/core/src/Search/CustomerIndexer.php`, đăng ký ở `packages/core/config/search.php:63`).

`toSearchableArray()` (dòng 39-59):
```php
[
  'id'             => (string) $model->id,
  'name'           => $model->fullName,
  'company_name'   => $model->company_name,
  'tax_identifier' => $model->tax_identifier,
  'account_ref'    => $model->account_ref,
  'created_at'     => (int) $model->created_at->timestamp,
  ...mapSearchableAttributes($model),   // attribute_data có searchable=true
  ...(array) $model->meta,              // ⚠ mỗi key của meta thành 1 field top-level
  'user_emails'    => $model->users->pluck('email')->toArray(),
]
```

- Sortable: `created_at`, `updated_at`, `name`, `company_name`
- Filterable: `__soft_deleted`, `name`, `company_name` (⚠ `__soft_deleted` vô nghĩa vì Customer không soft delete)
- `makeAllSearchableUsing`: eager load `users` chỉ `id`,`email`

### 1.7 Use cases

#### UC-CUS-01 — Tạo customer (admin)
- **Actor:** Staff có `sales:manage-customers`
- **Precondition:** đã đăng nhập guard `staff`, có permission
- **Main flow:**
  1. `GET /lunar/customers/create` → `CreateCustomer` (extends `BaseCreateRecord`)
  2. Form: `title` (required, max 255, autofocus), `first_name` (required, max 255), `last_name` (required, max 255), `company_name` (nullable, max 255), `account_ref` (nullable, max 255), `tax_identifier` (nullable, max 255), `customerGroups` (CheckboxList, relationship, `distinct(['id','name','handle','default'])`), `Attributes` (attribute_data)
  3. Submit → `Customer::create()` → observer chain không can thiệp
  4. Redirect về index
- **Postcondition:** row mới trong `lunar_customers`; **không** tự gắn customer group nào (khác với Product — Product tự sync group khi `created`)
- **Nguồn:** `packages/admin/src/Filament/Resources/CustomerResource.php:99-197`, `.../Pages/CreateCustomer.php`

#### UC-CUS-02 — Sửa customer + gán group
- **Main flow:** `GET /lunar/customers/{id}/edit` → form prefill → save → `saveRelationshipsUsing` của CheckboxList sync pivot `customer_customer_group`.
- **Postcondition:** pivot được sync (xoá các group không còn chọn). `updated_at` của pivot cập nhật.
- **Lưu ý:** pivot `customer_customer_group` **không có** `enabled`/`visible`/`starts_at`/`ends_at` — gán group cho customer là gán vô điều kiện.

#### UC-CUS-03 — Xoá customer
- Xem §11 (GDPR).

#### UC-CUS-04 — Xem customer
- `ViewCustomer` heading = `"{first_name} {last_name}"`, subheading = `company_name`.
- Header widget `CustomerStatsOverviewWidget` (`.../Widgets/CustomerStatsOverviewWidget.php:18-40`):
  - `total_orders` = `orders()->count()`
  - `avg_spend` = `round(orders()->average(sub_total * exchange_rate))` → `Price($avg, Currency::getDefault())`
  - `total_spend` = `round(orders()->sum(sub_total * exchange_rate))`
  - **Quy tắc:** quy đổi về **default currency** bằng `exchange_rate` đã lưu trên order; làm tròn về int (minor units) trước khi bọc `Price`.

#### UC-CUS-05 — Gán customer cho user
Không có UI trong admin. Storefront/developer phải làm:
```php
$user->customers()->attach($customer->id);      // hoặc sync([...])
```
- Pivot `customer_user`: `customer_id`, `user_id`, timestamps. **Không unique** → có thể attach trùng (tạo 2 row). Rebuild nên thêm unique index `(customer_id, user_id)`.
- Sau khi attach, `latestCustomer()` sẽ trả customer vừa attach (vì `created_at` mới nhất).

#### UC-CUS-06 — Resolve "current customer"
Xem §6.4.

---

## 2. CustomerGroup

### 2.1 Định nghĩa

`Lunar\Models\CustomerGroup` — nhóm khách hàng dùng cho: **pricing theo nhóm**, **availability của product/collection**, **discount theo nhóm**, **tax zone theo nhóm**, và **storefront session** (chọn nhóm để xem giá).

`packages/core/src/Models/CustomerGroup.php:29`

```php
class CustomerGroup extends BaseModel implements Contracts\CustomerGroup
{
    use HasAttributes;      // attribute_data
    use HasDefaultRecord;   // getDefault(), scopeDefault()
    use HasFactory;
    use HasMacros;
    use LogsActivity;
```

### 2.2 Fields

| Cột | Kiểu | Null | Default | Ghi chú |
|---|---|---:|---|---|
| `id` | bigint unsigned AI PK | — | — | |
| `name` | string(255) | ✘ | — | Hiển thị |
| `handle` | string(255) **unique** | ✘ | — | Khoá kỹ thuật; session lưu **handle**, không lưu id |
| `default` | boolean, index | ✘ | `false` | Chỉ **một** group được `true` |
| `attribute_data` | json | ✔ | null | Thêm `2024_01_04_100013_add_attributes_to_customer_groups_table.php` |
| `created_at`, `updated_at` | timestamp | ✔ | null | |

> **⚠ DISCREPANCY #1:** Yêu cầu có nhắc field `enabled` trên `CustomerGroup`. **Không tồn tại.** `customer_groups` chỉ có `default`. `enabled` là **cột pivot** (`customer_group_product`, `customer_group_discount`, `collection_customer_group`). Không có khái niệm "group bị tắt" ở cấp group.

### 2.3 `getDefault()`

`packages/core/src/Base/Traits/HasDefaultRecord.php:27-34`

```php
public static function getDefault()
{
    $key = 'lunar_default_'.Str::snake(self::class);   // "lunar_default_lunar_models_customer_group"
    return Blink::once($key, fn () => self::query()->default(true)->first());
}
```

Business rules:
1. Query `WHERE default = 1 LIMIT 1`. **Không** sắp xếp → nếu DB có nhiều row `default=1` (do insert thẳng, bypass observer) thì kết quả **không xác định**.
2. Kết quả được **memoize trong request** bằng `spatie/laravel-blink` (`Blink::once`). Trong 1 request, nếu group default bị đổi thì `getDefault()` vẫn trả giá trị cũ.
3. Trả `null` nếu không có group nào `default = 1`.

`scopeDefault($query, $default = true)` → `$query->whereDefault($default)` (`HasDefaultRecord.php:17-20`).

### 2.4 Observer — đảm bảo duy nhất 1 default

`packages/core/src/Observers/CustomerGroupObserver.php:15-65`

```php
public function created($cg) { $this->ensureOnlyOneDefault($cg); }
public function updated($cg) { $this->ensureOnlyOneDefault($cg); }

protected function ensureOnlyOneDefault($savedCustomerGroup): void
{
    if ($savedCustomerGroup->default) {
        CustomerGroup::withoutEvents(function () use ($savedCustomerGroup) {
            CustomerGroup::whereDefault(true)
                ->where('id', '!=', $savedCustomerGroup->id)
                ->update(['default' => false]);
        });
    }
}
```

Business rules:
- Chỉ chạy khi `default === true` (tránh query vô ích).
- Set **tất cả** group khác về `false` (khác AddressObserver — chỉ unset 1 row).
- `withoutEvents` để tránh đệ quy observer.
- **Không** có logic "nếu xoá group default thì group khác thành default". Xoá default → hệ thống có thể **không còn default** (§16).
- `deleted` / `forceDeleted` là no-op.

### 2.5 Relations

| Method | Kiểu | Bảng/pivot | Pivot columns |
|---|---|---|---|
| `customers()` | `BelongsToMany` → `Customer::modelClass()` | `{prefix}customer_customer_group` | timestamps only |
| `discounts()` | `BelongsToMany` → `Discount::modelClass()` | `{prefix}customer_group_discount` | `visible` (default true), `enabled` (default false), `starts_at`, `ends_at`, timestamps |
| `products()` | `BelongsToMany` → `Product::modelClass()` | `{prefix}customer_group_product` | `purchasable`, `visible`, `enabled`, `starts_at`, `ends_at`, timestamps |
| `collections()` | `BelongsToMany` → `Collection::modelClass()` | `{prefix}collection_customer_group` | `visible`, `enabled`, `starts_at`, `ends_at`, timestamps |
| `mappedAttributes()` | `MorphToMany` → `Attribute` | `{prefix}attributables` | timestamps |

Nguồn: `CustomerGroup.php:56-113`.

`Contracts\CustomerGroup` chỉ khai báo `customers`, `products`, `collections` (thiếu `discounts`, `mappedAttributes`).

### 2.6 `customer_group_product` pivot — chi tiết

Migration `2021_07_29_100041_create_customer_group_product_table.php`:

```php
$table->id();
$table->foreignId('customer_group_id')->constrained(...);
$table->foreignId('product_id')->constrained(...);
$table->scheduling();                 // enabled bool default false index
                                      // starts_at timestamp nullable index
                                      // ends_at   timestamp nullable index
$table->boolean('visible')->default(true)->index();
$table->boolean('purchasable')->default(true)->index();
$table->timestamps();
```

`Blueprint::scheduling()` macro (`packages/core/src/LunarServiceProvider.php:392-398`):
```php
$this->boolean('enabled')->default(false)->index();
$this->timestamp('starts_at')->nullable()->index();
$this->timestamp('ends_at')->nullable()->index();
```

**Ý nghĩa 4 cờ:**

| Cờ | Ý nghĩa | Mặc định khi attach |
|---|---|---|
| `enabled` | Product **được phép bán/active** cho nhóm này (dùng trong scope availability) | `false` khi sync thủ công; `= group.default` khi auto-sync lúc tạo Product |
| `visible` | Product **hiển thị** cho nhóm này | `true` (DB default) |
| `purchasable` | Product **có thể mua** bởi nhóm này | `true` (DB default) |
| `starts_at` / `ends_at` | Cửa sổ hiệu lực | `null` = vô hạn |

**Điểm rất dễ sai:** DB default của `enabled` là `false`, nhưng `HasCustomerGroups::bootHasCustomerGroups` set `enabled = group.default` khi tạo model. Vì vậy:
- Group **default** → product mới **enabled = true**, visible = true, purchasable = true.
- Group **không default** → product mới **enabled = false**, visible = false, purchasable = false (purchasable bị override bởi `getExtraCustomerGroupPivotValues`).

### 2.7 `getExtraCustomerGroupPivotValues`

`packages/core/src/Base/Traits/HasCustomerGroups.php:22-26` (base, trả `[]`):

```php
public static function getExtraCustomerGroupPivotValues(CustomerGroupContract $customerGroup): array
{
    return [];
}
```

`packages/core/src/Models/Product.php:178-183` (override):

```php
public static function getExtraCustomerGroupPivotValues(CustomerGroup $customerGroup): array
{
    return ['purchasable' => $customerGroup->default];
}
```

**Contract cho rebuild:** đây là **hook tĩnh** cho phép model khai báo "khi tôi được tạo, gán giá trị pivot bổ sung theo từng group". Chữ ký: `(CustomerGroupContract $group): array<string,mixed>`.

### 2.8 `bootHasCustomerGroups` — auto-sync khi tạo model

`HasCustomerGroups.php:28-43`

```php
public static function bootHasCustomerGroups(): void
{
    static::created(function (Model $model) {
        $model->customerGroups()->sync(
            CustomerGroup::get()->mapWithKeys(fn ($customerGroup) => [
                $customerGroup->id => [
                    'enabled'   => $customerGroup->default,
                    'starts_at' => now(),
                    'ends_at'   => null,
                    'visible'   => $customerGroup->default,
                    ...static::getExtraCustomerGroupPivotValues($customerGroup),
                ],
            ])
        );
    });
}
```

Business rules:
1. Chạy **sau khi** model được insert (`created`), cho **mọi** model dùng trait: `Product`, `Collection`, `Discount`.
2. Sync **toàn bộ** customer group hiện có (không phải chỉ default).
3. `starts_at = now()` → hiệu lực ngay.
4. `ends_at = null` → vô hạn.
5. `enabled` và `visible` = `group.default`; `purchasable` = `group.default` (chỉ Product).
6. `sync()` **xoá** mọi pivot không nằm trong danh sách → nếu model vừa tạo đã có pivot (không thể, vì vừa tạo) thì an toàn.

**Hệ quả vận hành:** tạo CustomerGroup **sau** khi đã có product → product **không** tự có pivot cho group mới. Phải attach thủ công hoặc chạy backfill.

### 2.9 `scopeCustomerGroup` — lọc theo nhóm + thời gian

`HasCustomerGroups.php:97-152`

```php
public function scopeCustomerGroup($query, CustomerGroupContract|iterable|null $customerGroup = null,
                                   ?DateTimeInterface $startsAt = null, ?DateTimeInterface $endsAt = null)
```

Thuật toán:
1. `blank($customerGroup)` → **trả query nguyên vẹn** (không lọc). Bao gồm `null`, `[]`, `collect()`.
2. Xác định `$groupIds`:
   - instance của `CustomerGroup::modelClass()` → `[id]`
   - `Collection` → `pluck('id')`
   - `array` → `collect(...)->pluck('id')`
   - **Lưu ý:** array các **id số** (vd `[1,2]`) → `pluck('id')` trên scalar trả `[null, null]` → không match gì. Test `HasCustomerGroupsTest.php:105-143` chỉ dùng array **object** hoặc collection **id**; array id thuần là **bẫy**.
3. `$startsAt ??= now()`, `$endsAt ??= now()->addSecond()`.
4. `applyCustomerGroupScope` thêm `whereHas('customerGroups', ...)`:
   - pivot `customer_group_id IN (ids)`
   - `(starts_at IS NULL OR starts_at <= $startsAt)`
   - `(ends_at IS NULL OR ends_at >= $endsAt)`
   - `(enabled = true OR visible = true)`

**Quy tắc nghiệp vụ quan trọng:** điều kiện cuối là **OR** — một product chỉ cần `enabled` **hoặc** `visible` là được trả về. Rebuild nếu muốn "chỉ bán được" thì phải lọc thêm `purchasable`/`enabled` riêng.

### 2.10 Scheduling API

`HasCustomerGroups.php:51-92` + `packages/core/src/Base/Traits/CanScheduleAvailability.php`

```php
$product->scheduleCustomerGroup($models, $starts = null, $ends = null, $pivotData = []);
$product->unscheduleCustomerGroup($models, $pivotData = []);
```

- `schedule` → `syncWithoutDetaching` với `starts_at=$starts`, `ends_at=$ends`, `enabled=true`, merge `$pivotData`.
- `unschedule` → `syncWithoutDetaching` với `starts_at=null`, `ends_at=null`, `enabled=false`.
- `validateScheduling`: mọi phần tử phải là `CustomerGroup` instance, nếu không → `Lunar\Exceptions\SchedulingException`.
- Nhận: single model, array model, `Collection`, array id, `Collection` id.

### 2.11 Admin

`packages/admin/src/Filament/Resources/CustomerGroupResource.php`

| Thuộc tính | Giá trị |
|---|---|
| Permission | `settings:core` (dòng 28) |
| Navigation group | `settings` |
| Navigation sort | 1 |
| Label | `lunarpanel::customergroup.label` = "Customer Group" |

Form:
- `name`: required, max 255, autofocus
- `handle`: required, `unique(ignoreRecord: true)`, `live(onBlur: true)`, `afterStateUpdated` → **chỉ khi operation = create** thì `Str::snake(Str::lower($state))`, `minLength(3)`, `maxLength(255)`
- `default`: Toggle
- `Attributes` (attribute_data)

Table: `name` (BadgeableColumn, suffix badge "Default" nếu `default`), `handle`. Actions: Edit + bulk Delete.

**Xoá group bị chặn nếu còn customer** (`.../Pages/EditCustomerGroup.php:30-44`):
```php
DeleteAction::make()->before(function ($record, DeleteAction $action) {
    if ($record->customers->count() > 0) {
        Notification::make()->warning()
            ->body(__('lunarpanel::customergroup.action.delete.notification.error_protected'))
            ->send();
        $action->cancel();
    }
});
```
Message: `"This customer group can not be deleted as there are customers associated."` (`packages/admin/resources/lang/en/customergroup.php:36`)

---

## 3. Customer ↔ User

### 3.1 Mô hình

| Khái niệm | Bảng | Vai trò |
|---|---|---|
| **User** | bảng của app (`users` mặc định, cấu hình qua `config('auth.providers.users.model')`) | Danh tính đăng nhập |
| **Customer** | `lunar_customers` | Hồ sơ thương mại |
| **Pivot** | `lunar_customer_user` | N:N, có timestamps |

Migration `2021_07_29_100042_create_customer_user_table.php`:
```php
$table->id();
$table->foreignId('customer_id')->constrained($this->prefix.'customers');
$table->userForeignKey();     // user_id, kiểu theo lunar.database.users_id_type
$table->timestamps();
```

`Blueprint::userForeignKey($field_name = 'user_id', $nullable = false)` (`LunarServiceProvider.php:414-437`):
- `lunar.database.users_id_type = 'uuid'` → `foreignUuid`, constrained tới table của `config('auth.providers.users.model')`
- `= 'int'` → `unsignedInteger` + `foreign('user_id')->references('id')->on('users')` (**hardcode `users`**)
- mặc định `'bigint'` → `foreignId()->constrained((new $userModel)->getTable())`

→ Rebuild: kiểu FK của user phải **cấu hình được** (bigint/int/uuid), và tên bảng users lấy từ model.

### 3.2 `LunarUser` contract

`packages/core/src/Base/LunarUser.php:9-18`

```php
interface LunarUser
{
    public function customers(): BelongsToMany;
    public function carts(): HasMany;
    public function latestCustomer(): ?Customer;
    public function orders(): HasMany;
}
```

### 3.3 `LunarUser` trait (implementation mặc định)

`packages/core/src/Base/Traits/LunarUser.php:11-37`

```php
public function customers(): BelongsToMany
{
    return $this->belongsToMany(Customer::class, "{$prefix}customer_user");
}

public function carts(): HasMany { return $this->hasMany(Cart::class); }

public function latestCustomer(): ?Customer
{
    return $this->customers()->orderBy('created_at','desc')->orderBy('id','desc')->first();
}

public function orders(): HasMany { return $this->hasMany(Order::class); }
```

**Chú ý:** trait dùng `Customer::class` (class cụ thể) chứ không phải `Customer::modelClass()` → **không** tôn trọng ModelManifest. Đây là bug tiềm ẩn khi override model. Rebuild nên dùng contract/manifest.

### 3.4 `is_lunar_user()` — chi tiết cực quan trọng

`packages/core/src/helpers.php:6-13`

```php
if (! function_exists('is_lunar_user')) {
    function is_lunar_user($user)
    {
        $traits = class_uses_recursive($user);
        return in_array(LunarUser::class, $traits);   // Lunar\Base\Traits\LunarUser
    }
}
```

> **⚠ DISCREPANCY #2 (rất dễ rebuild sai):** hàm kiểm tra **TRAIT** `Lunar\Base\Traits\LunarUser`, **không** kiểm tra **interface** `Lunar\Base\LunarUser`. Một class implement interface nhưng không `use` trait sẽ **bị coi là không phải lunar user** → cart không merge khi login, storefront session không resolve customer.
>
> Trong thực tế mọi app đều làm cả hai (`implements LunarUser` + `use LunarUser`), nên không lộ. Rebuild nên kiểm tra **interface** (hoặc cả hai) và ghi rõ.

### 3.5 Cách "current customer" được resolve — 3 tầng

| Tầng | Ai quyết định | Code |
|---|---|---|
| 1. Storefront session | `StorefrontSessionManager::initCustomer()` | session key `lunar_storefront_customer` (id) → `Customer::findOrFail`; nếu không có → `auth()->user()->latestCustomer()` |
| 2. Cart | `CartSessionManager::createNewCart()` / `AssociateUser` | `customer_id = optional($user)->latestCustomer()?->id` |
| 3. Pricing | `PricingManager::get()` | `param ?? user.customers.customerGroups ?? [CustomerGroup::getDefault()]` |

**Thứ tự ưu tiên khi resolve customer cho request storefront:**
1. Session `lunar_storefront_customer` (id) — **thắng tất cả**, kể cả khi user đã login.
2. Nếu chưa có & đã login & `is_lunar_user` → `latestCustomer()`.
3. Nếu không → `null` (guest).

**Validate khi set customer:** `StorefrontSessionManager::setCustomer()` (`StorefrontSessionManager.php:118-135`):
```php
if ($this->authManager->check()
    && is_lunar_user($this->authManager->user())
    && ! $this->customerBelongsToUser($customer)) {
    throw new CustomerNotBelongsToUserException;
}
```
- `customerBelongsToUser`: `$customer->query()->whereHas('users', fn($q) => $q->where('user_id', $user->id))->exists()`
- Guest (chưa login) → **không** validate → set customer tuỳ ý (dùng cho B2B "chọn công ty" trước khi login, hoặc impersonation).

### 3.6 Use case UC-CUS-05 (chi tiết) — gán customer cho user

```
1. Storefront tạo User (Laravel chuẩn) — Lunar KHÔNG cung cấp code này.
2. Tạo Customer: Customer::create([...first_name, last_name...])
3. Attach: $user->customers()->attach($customer->id)
4. (Tuỳ chọn) Gán group: $customer->customerGroups()->sync([$groupId])
5. Từ đây latestCustomer() trả customer này.
```

Không có transaction bao ngoài, không có event `CustomerAttached`. Rebuild nên bọc transaction + phát event.

---

## 4. Address

### 4.1 Định nghĩa

`Lunar\Models\Address` — địa chỉ trong **sổ địa chỉ của customer**. Không phải địa chỉ của cart/order (2 model riêng: `CartAddress`, `OrderAddress`).

`packages/core/src/Models/Address.php:45`

```php
class Address extends BaseModel implements Addressable, Contracts\Address
{
    use HasFactory, HasMacros;
```

### 4.2 Fields

Migration `2021_07_30_100002_create_addresses_table.php` + `2025_02_14_100000_add_tax_identifier_to_addresses_table.php`:

| Cột | Kiểu | Null | Default | Ghi chú |
|---|---|---:|---|---|
| `id` | bigint unsigned AI PK | — | — | |
| `customer_id` | FK → `customers` | ✔ | null | Nullable → có thể có address "mồ côi" |
| `country_id` | FK → `countries` | ✔ | null | Nullable → **address không có country là hợp lệ** |
| `title` | string | ✔ | null | "Home", "Office" |
| `first_name` | string | ✘ | — | |
| `last_name` | string | ✘ | — | |
| `company_name` | string | ✔ | null | |
| `tax_identifier` | string | ✔ | null | Thêm 2025 (trước đó không có trên address) |
| `line_one` | string | ✘ | — | |
| `line_two` | string | ✔ | null | |
| `line_three` | string | ✔ | null | |
| `city` | string | ✘ | — | |
| `state` | string | ✔ | null | **Chuỗi tự do**, KHÔNG phải FK |
| `postcode` | string | ✔ | null | |
| `delivery_instructions` | string | ✔ | null | |
| `contact_email` | string | ✔ | null | |
| `contact_phone` | string | ✔ | null | |
| `meta` | json | ✔ | null | Cast `AsArrayObject` |
| `shipping_default` | boolean | ✘ | `false` | Cast bool |
| `billing_default` | boolean | ✘ | `false` | Cast bool |
| `created_at`, `updated_at` | timestamp | ✔ | null | |

> **⚠ DISCREPANCY #3:** Yêu cầu có nhắc `state_id`. **Không tồn tại** trên `addresses`. Chỉ có cột `state` (string). `state_id` chỉ xuất hiện ở bảng `tax_zone_states` (liên kết tax zone với `states`).
>
> Hệ quả nghiệp vụ: địa chỉ **không** liên kết chuẩn hoá tới bảng `states`; admin dùng `datalist` gợi ý từ `State::whereCountryId(...)` nhưng lưu text tự do. Tax resolution theo state phải **match theo tên** (`GetTaxZoneState`), không theo id.

**Casts** (`Address.php:71-75`):
```php
'billing_default'  => 'boolean',
'meta'             => AsArrayObject::class,
'shipping_default' => 'boolean',
```

**Không** `$fillable`/`$guarded` khai báo → mặc định `$guarded = ['*']`? Không: `Address` khai báo `protected $guarded = [];` (dòng 62) → mass-assignable tất cả.

**Không** soft delete.

### 4.3 Relations

```php
public function country(): BelongsTo { return $this->belongsTo(Country::modelClass()); }  // :80-83
public function customer(): BelongsTo { return $this->belongsTo(Customer::class); }        // :88-91
```
`customer()` hardcode `Customer::class` (không dùng `modelClass()`) — cùng vấn đề như trait LunarUser.

### 4.4 `Addressable` contract

`packages/core/src/Base/Addressable.php:5-8`

```php
interface Addressable
{
    public function only(array $attributes);
}
```

**Mục đích:** một object "có thể dùng làm địa chỉ" chỉ cần cung cấp `only(array $attributes)` trả về mảng con của attributes. Nhờ đó `AddAddress` có thể copy **an toàn** mà không cần biết loại address.

Implementors: `Address`, `CartAddress`, `OrderAddress`.

> **Ghi chú rebuild:** `only()` là helper của Eloquent (`Model::only(array $attributes)` trả mảng `attribute => value` đã lọc). Trong .NET/Java/TS, tương đương một method `Pick(keys)` trên entity.

### 4.5 `toArray()` và luồng copy address

`Address` **không override** `toArray()`. `toArray()` là serialization chuẩn của Eloquent:
- gồm tất cả attribute đã cast (`meta` → array, `shipping_default` → bool)
- gồm `appends` (không có)
- gồm loaded relations dưới key snake_case (`country`, `customer`)
- **ẩn** `hidden` (không có)

Luồng copy thật khi thêm địa chỉ vào cart — `packages/core/src/Actions/Carts/AddAddress.php:11-60`:

```php
protected $fillableAttributes = [
    'country_id','title','first_name','last_name','company_name','tax_identifier',
    'line_one','line_two','line_three','city','state','postcode',
    'delivery_instructions','contact_email','contact_phone','meta',
];

public function execute(CartContract $cart, array|Addressable $address, string $type): self
{
    $cart->addresses()->whereType($type)->delete();          // 1. xoá địa chỉ cùng type

    if (is_array($address)) {
        $cartAddress = new CartAddress($address);            // 2a. từ array (KHÔNG lọc key!)
    }
    if ($address instanceof Addressable) {
        $cartAddress = new CartAddress($address->only($this->fillableAttributes)); // 2b. lọc
    }

    $cartAddress->type = $type;                              // 3. force type
    $cartAddress->cart_id = $cart->id;
    $cartAddress->save();
    return $this;
}
```

Business rules:
1. **Mỗi cart chỉ có tối đa 1 address cho mỗi `type`** (`shipping` | `billing`). Thêm mới → xoá cũ (hard delete, `CartAddress` không soft delete).
2. `type` do caller truyền, **luôn bị override** — không tin dữ liệu đầu vào.
3. Nhánh `array` **không lọc** key → nếu array chứa `shipping_default`, `billing_default`, `customer_id`, `id` thì `CartAddress` sẽ nhận (nhưng `$fillable` của CartAddress chặn các key này — xem `CartAddress.php:102-121`).
4. `meta` được copy nguyên.
5. Không validate gì ở tầng action; validation nằm ở `config('lunar.cart.validators.add_address')` (mặc định **rỗng**).

### 4.6 Default shipping/billing — `AddressObserver`

`packages/core/src/Observers/AddressObserver.php`

```php
public function creating($address) { $this->ensureOnlyOneDefaultShipping($a); $this->ensureOnlyOneDefaultBilling($a); }
public function updating($address) { ... same ... }

protected function ensureOnlyOneDefaultShipping($address): void
{
    if ($address->shipping_default) {
        $other = Address::query()
            ->whereCustomerId($address->customer_id)
            ->where('id', '!=', $address->id)
            ->whereShippingDefault(true)
            ->first();
        if ($other) { $other->shipping_default = false; $other->saveQuietly(); }
    }
}
```

Business rules:
1. Phạm vi duy nhất là **`customer_id`** (mỗi customer có ≤1 shipping default và ≤1 billing default).
2. Chỉ **một** row khác bị unset (`->first()`), không phải tất cả. Nếu dữ liệu đã bẩn (2 row cùng default), observer chỉ sửa 1 → vẫn còn trùng.
3. Dùng `saveQuietly()` → **không** chạy lại observer, không phát event, không log activity.
4. `customer_id = null` → `whereCustomerId(null)` → `WHERE customer_id IS NULL` → tất cả address mồ côi chia sẻ cùng "customer null" (có thể unset chéo).
5. Không có ràng buộc DB (không unique partial index) → chỉ đảm bảo ở tầng app.

**Không có quy tắc "address đầu tiên tự thành default".** Nếu storefront không set, customer có thể có 0 default.

### 4.7 Use cases

#### UC-ADR-01 — Thêm địa chỉ cho customer (admin)
- **Entry:** `CustomerResource` → RelationManager `addresses` (`packages/admin/src/Filament/Resources/CustomerResource/RelationManagers/AddressRelationManager.php`)
- **Table columns:** `title`, `first_name`, `last_name`, `company_name`, `tax_identifier`, `line_one` (+ description ghép `line_two`/`line_three`), `city`, `state`, `postcode`, `contact_email`, `contact_phone`
- **Description logic** (dòng 56-65):
  - không có `line_two` và có `line_three` → hiện `line_three`
  - không có `line_three` → hiện `line_two`
  - còn lại → `"{line_two}, {line_three}"`
- **Edit action** `editAddress`:
  - `fillForm` map tường minh 13 field
  - schema: `title`, `first_name`, `last_name` (grid 5 cột), `company_name`, `tax_identifier`, `line_one`/`line_two`/`line_three` (grid 3), `country_id` (Select relationship, label = `"{emoji} {native ?: name}"`), `state` (TextInput + `datalist` từ `State::whereCountryId($record->country_id)->where('name','LIKE',"%{$record->state}%")`), `city`, `postcode`, `contact_email`, `contact_phone`
  - `->after(fn ($record) => CustomerAddressEdited::dispatch($record))`
- **Delete action** `deleteAddress` (hard delete)
- **Không có validation rule** nào trên form → phụ thuộc NOT NULL của DB (`first_name`, `last_name`, `line_one`, `city`)

#### UC-ADR-02 — Đặt default shipping/billing
Không có UI trong admin (không có toggle `shipping_default`/`billing_default` trong AddressRelationManager). Chỉ set được qua code/storefront:
```php
$address->update(['shipping_default' => true]);   // observer tự unset cái cũ
```
> Đây là **gap chức năng** cần bổ sung khi rebuild (nên có toggle trong admin).

#### UC-ADR-03 — Copy address → cart
Xem §4.5. Được gọi qua:
```php
$cart->addAddress($addressOrArray, 'shipping');       // Cart::addAddress → AddAddress
$cart->setShippingAddress($addressOrArray);           // wrapper, clear tax_zone_id nếu có
$cart->setBillingAddress($addressOrArray);
```

---

## 5. Country / State

### 5.1 Country

`packages/core/src/Models/Country.php:31`

| Cột | Kiểu | Null | Unique | Ghi chú |
|---|---|---:|---|---|
| `id` | bigint unsigned AI PK | — | — | |
| `name` | string | ✘ | — | Tên tiếng Anh |
| `iso3` | string | ✘ | **unique** | ISO 3166-1 alpha-3 |
| `iso2` | string | ✔ | **unique** | ISO 3166-1 alpha-2 (nullable nhưng unique) |
| `phonecode` | string | ✘ | — | vd `+44` |
| `capital` | string | ✔ | — | |
| `currency` | string | ✘ | — | Mã tiền tệ (không FK tới `currencies`) |
| `native` | string | ✔ | — | Tên bản địa |
| `emoji` | string | ✘ | — | Cờ dạng emoji |
| `emoji_u` | string | ✘ | — | Codepoint (vd `U+1F1EC U+1F1E7`) |
| `created_at`, `updated_at` | timestamp | ✔ | — | |

Relation: `states(): HasMany` → `State::modelClass()` (`Country.php:56-59`).

**Không có** cột `postcode_required` hay bất kỳ cờ "bắt buộc postcode". > **⚠ DISCREPANCY #4:** yêu cầu hỏi `postcode_required?` → **không tồn tại**. Postcode luôn nullable ở DB và không có validation theo country.

**Tax zone linkage:** `tax_zone_countries` (pivot `tax_zone_id`, `country_id`), `tax_zone_states` (`state_id`), `tax_zone_postcodes` (`postcode`), `tax_zone_customer_groups` (`customer_group_id`). Country **không** có cột `tax_zone_id`.

### 5.2 State

`packages/core/src/Models/State.php:28`

| Cột | Kiểu | Null | Ghi chú |
|---|---|---:|---|
| `id` | bigint unsigned AI PK | — | |
| `country_id` | FK → `countries` | ✔ | **Nullable** |
| `name` | string | ✘ | |
| `code` | string | ✘ | Không unique (⚠ có thể trùng) |
| `created_at`, `updated_at` | timestamp | ✔ | |

Relation: `country(): BelongsTo` → `Country::modelClass()`.

**Không có** quan hệ ngược từ Address tới State (vì Address lưu text).

### 5.3 Use case — quản lý country/state
Không có resource admin cho Country/State. Dữ liệu được seed bằng command `lunar:address-data` (`Lunar\Console\Commands\AddressData`). Test: `tests/core/Unit/Console/Import/AddressDataTest.php`.

Rebuild cần: bảng countries/states là **reference data**, seed từ ISO 3166, không cho user sửa.

---

## 6. StorefrontSessionManager

### 6.1 Định nghĩa

`Lunar\Managers\StorefrontSessionManager` — singleton giữ **ngữ cảnh storefront** trong session: channel, currency, customer groups, customer.

Đăng ký: `LunarServiceProvider.php:160-162`
```php
$this->app->singleton(StorefrontSessionInterface::class, fn ($app) => $app->make(StorefrontSessionManager::class));
```
Facade: `Lunar\Facades\StorefrontSession`.

### 6.2 Session keys

`getSessionKey()` trả **hằng số** `'lunar_storefront'` (`StorefrontSessionManager.php:236-239`).

| Key | Nội dung | Kiểu |
|---|---|---|
| `lunar_storefront_channel` | `channel.handle` | string |
| `lunar_storefront_customer_groups` | mảng `customer_group.handle` | array<string> |
| `lunar_storefront_currency` | `currency.code` | string |
| `lunar_storefront_customer` | `customer.id` | int |

**Quy tắc thiết kế:** lưu **handle/code**, không lưu id → dữ liệu session "đọc được" và ổn định khi migrate DB. Đổi lại, mỗi lần init phải query lại theo handle/code (`firstOrFail`).

### 6.3 Khởi tạo — thứ tự quan trọng

Constructor (`StorefrontSessionManager.php:33-42`):
```php
$this->customerGroups = new Collection;
$this->initChannel();
$this->initCustomerGroups();
$this->initCurrency();
$this->initCustomer();
```

| Init | Logic |
|---|---|
| `initChannel` | có session → `Channel::where('handle',$h)->firstOrFail()`; không → `Channel::getDefault()` |
| `initCustomerGroups` | có session (non-empty) → `CustomerGroup::whereIn('handle',$handles)->get()`; không → `setCustomerGroup(CustomerGroup::getDefault())` |
| `initCurrency` | có session → `Currency::where('code',$code)->firstOrFail()`; không → `Currency::getDefault()` |
| `initCustomer` | có session → `Customer::findOrFail($id)`; không → nếu auth+`is_lunar_user` → `latestCustomer()`; không → null |

**Lưu ý:** `initCustomerGroups` dùng `new Collection($sessionValue)` — nếu session value **không phải array** (vd string do app khác ghi) sẽ tạo Collection của chars/string → `whereIn` sai. Rebuild nên validate kiểu.

**Lưu ý 2:** mỗi `set*` ghi lại session **ngay cả khi giá trị không đổi** → session write mỗi request đầu tiên. Với Redis session driver, đây là 1 write/request.

### 6.4 API

| Method | Hành vi |
|---|---|
| `getChannel(): ChannelContract` | Trả channel đã resolve (không null) |
| `setChannel(ChannelContract $channel): static` | Ghi `handle` vào session, set property |
| `getCustomerGroups(): Collection` | Collection các group đã resolve (luôn ≥1 nếu có default) |
| `setCustomerGroups(Collection $groups): static` | Ghi mảng `handle`, set property |
| `setCustomerGroup(CustomerGroupContract $g): static` | `setCustomerGroups(new Collection([$g]))` |
| `resetCustomerGroups(): static` | `forget` key + set Collection rỗng (**không** fallback về default) |
| `getCurrency(): CurrencyContract` | |
| `setCurrency(CurrencyContract $c): static` | Ghi `code` |
| `getCustomer(): ?CustomerContract` | |
| `setCustomer(CustomerContract $c): static` | Ghi `id`; **throw** `CustomerNotBelongsToUserException` nếu user đã login là lunar user và customer không thuộc user |
| `forget(): void` | Forget 4 key (dùng khi logout / reset ngữ cảnh) |

`resetCustomerGroups()` để Collection **rỗng** → `PricingManager` sẽ dùng `[CustomerGroup::getDefault()]` (vì `customerGroups` rỗng → fallback). Đây là cách "về giá mặc định".

### 6.5 Use case UC-CUS-06 — Resolve current customer (flow)

Xem flowchart §14.1.

### 6.6 Ví dụ tích hợp storefront

```php
// Đổi channel theo domain
StorefrontSession::setChannel(Channel::whereHandle('retail')->firstOrFail());

// B2B: chọn công ty sau khi login
StorefrontSession::setCustomer($company);   // throw nếu không thuộc user

// Giá theo nhóm
$groups = StorefrontSession::getCustomerGroups();  // dùng cho Pricing::get(..., customerGroups: $groups)
```

---

## 7. Cart association & merge

### 7.1 `Cart::associate()`

`packages/core/src/Models/Cart.php:508-522`

```php
public function associate(LunarUser $user, string $policy = 'merge', bool $refresh = true): Cart
{
    if ($this->customer()->exists()) {
        if (! $user->query()->whereHas('customers',
                fn ($query) => $query->where('customer_id', $this->customer->id))->exists()) {
            throw new Exception('Invalid user');            // \Exception, message cố định
        }
    }

    return app(config('lunar.cart.actions.associate_user', AssociateUser::class))
        ->execute($this, $user, $policy)
        ->then(fn () => $refresh ? $this->refresh()->recalculate() : $this);
}
```

Business rules:
1. **Chống chiếm cart:** nếu cart đã gắn customer mà user không sở hữu customer đó → `\Exception('Invalid user')`.
   - Điều kiện: `user` có quan hệ `customers` chứa `customer_id` của cart.
   - **Không** kiểm tra `user_id` hiện tại của cart → user B có thể associate vào cart đang thuộc user A **nếu** cart chưa có `customer_id` (guest cart) — đúng thiết kế.
2. Delegate cho action `config('lunar.cart.actions.associate_user')`, default `AssociateUser`.
3. Sau action: `refresh()` + `recalculate()` (trừ khi `$refresh=false`).

### 7.2 `AssociateUser::execute()`

`packages/core/src/Actions/Carts/AssociateUser.php:17-42`

```php
public function execute(CartContract $cart, LunarUser $user, $policy = 'merge'): self
{
    if ($policy == 'merge') {
        $userCart = Cart::whereUserId($user->getKey())->active()->unMerged()->latest()->first();
        if ($userCart) {
            app(MergeCart::class)->execute($cart, $userCart);
        }
    }

    if ($policy == 'override') {
        $userCart = Cart::whereUserId($user->getKey())->active()->unMerged()->latest()->first();
        if ($userCart && $userCart->id != $cart->id) {
            $userCart->update(['merged_id' => $userCart->id]);   // self-merge marker
        }
    }

    $cart->update([
        'user_id'     => $user->getKey(),
        'customer_id' => $user->latestCustomer()?->getKey(),
    ]);

    return $this;
}
```

**Query chọn "user cart":**
```sql
WHERE user_id = :userId
  AND merged_id IS NULL                       -- scopeUnMerged
  AND (NOT EXISTS (orders) OR EXISTS (orders WHERE placed_at IS NULL))  -- scopeActive
ORDER BY <latest()>                            -- mặc định created_at DESC
LIMIT 1
```

`scopeActive` (`Cart.php:270-279`):
```php
$q->whereDoesntHave('orders')
  ->orWhereHas('orders', fn ($sub) => $sub->whereNull('placed_at'));
```
→ Cart "active" = **chưa có order nào** HOẶC **chỉ có draft order** (`placed_at IS NULL`).

`scopeUnmerged` (`Cart.php:245-248`): `whereNull('merged_id')`.

**Policy `merge` (default):**
- Tìm cart active/unmerged mới nhất của user.
- Nếu có → `MergeCart::execute(target: $cart, source: $userCart)`.
- Nghĩa là: **cart hiện tại (guest) là target**, cart cũ của user là source → lines của user được đổ vào guest cart.
- Sau đó `$cart->user_id = user`, `$cart->customer_id = latestCustomer()->id`.
- Cart cũ của user bị set `merged_id = $cart->id` → không còn `unmerged` → biến mất khỏi query.

**Policy `override`:**
- Tìm cart active/unmerged của user.
- Nếu khác cart hiện tại → set `userCart.merged_id = userCart.id` (**self-reference**).
- **Không** copy line nào. Cart cũ bị "đánh dấu chết" bằng chính id của nó.
- Đây là cách "bỏ cart cũ, dùng cart mới" mà không xoá dữ liệu.

> **⚠ Lưu ý rebuild:** `merged_id = id` (self-reference) là **sentinel value** cho "cart bị override". Nếu rebuild dùng FK constraint, self-reference hợp lệ. Nếu dùng `deleted_at`/`status` thì sạch hơn. Nhưng phải giữ tương thích dữ liệu cũ.

**Edge case trong test** (`tests/core/Unit/Actions/Carts/AssociateUserTest.php:70-110`): nếu cart cũ của user **đã có order placed** → `scopeActive` loại nó → `$userCart = null` → **không merge, không override** → cart guest chỉ được gán user_id. Đây là hành vi đúng: không merge vào cart đã checkout.

### 7.3 `MergeCart::execute()`

`packages/core/src/Actions/Carts/MergeCart.php:16-67`

```php
public function execute(CartContract $target, Cart $source)
{
    if ($target->id == $source->id) return $target;      // 1. no-op

    DB::transaction(function () use ($target, $source) {
        $source->lines->map(fn ($line) => [
            'target' => $target->lines->first(fn ($targetLine) =>
                $targetLine->purchasable_id == $line->purchasable_id &&
                json_encode($targetLine->meta) == json_encode($line->meta)
            ),
            'source' => $line,
        ])->each(function ($lines) use ($target) {
            if (empty($lines['target'])) {
                $target->lines()->create([                // 2a. tạo line mới
                    'purchasable_id'   => $lines['source']->purchasable_id,
                    'purchasable_type' => $lines['source']->purchasable_type,
                    'quantity'         => $lines['source']->quantity,
                    'meta'             => $lines['source']->meta,
                ]);
                return;
            }

            $newMeta = $lines['target']->meta
                ? array_merge((array) $lines['target']->meta, (array) $lines['source']->meta)
                : $lines['source']->meta;

            $lines['target']->update([                    // 2b. gộp
                'quantity' => $lines['target']->quantity + $lines['source']->quantity,
                'meta'     => $newMeta,
            ]);
        });

        if ($source->user_id) {                           // 3. kế thừa user_id
            $target->update(['user_id' => $source->user_id]);
        }

        $source->update(['merged_id' => $target->id]);     // 4. đánh dấu source
    });

    return $target;
}
```

**Quy tắc match line (rất quan trọng):**
```
targetLine.purchasable_id == sourceLine.purchasable_id
AND json_encode(targetLine.meta) === json_encode(sourceLine.meta)
```
- **Không** so sánh `purchasable_type` (!) → nếu 2 morph type khác nhau nhưng cùng id (hiếm nhưng có thể với bảng id trùng), sẽ gộp sai.
- So sánh `meta` bằng **JSON string chính xác** → thứ tự key quan trọng. `{"a":1,"b":2}` ≠ `{"b":2,"a":1}` → tạo line riêng (test `MergeCartTest.php:91-164` xác nhận: 2 line cùng purchasable nhưng meta khác → 3 line tổng).
- `null` meta vs `{}` meta → `json_encode(null) = "null"`, `json_encode([]) = "[]"` → khác nhau → không gộp.

**Quy tắc gộp:**
- Quantity: **cộng dồn** (`target.qty + source.qty`).
- Meta: `array_merge(target, source)` → **source thắng** khi trùng key.
- Nếu target meta falsy (`null`/`[]`) → lấy nguyên source meta.

**Điều KHÔNG được merge:**
- `cart_addresses` (địa chỉ) — **không** copy. Cart guest giữ địa chỉ của nó; cart cũ của user giữ địa chỉ của nó (nhưng bị `merged_id` nên không dùng nữa).
- `coupon_code` — không copy.
- `currency_id`, `channel_id` — không copy (target giữ nguyên).
- `customer_id` — không copy trong MergeCart (được set sau bởi AssociateUser).
- `order_id`, `completed_at` — không.
- `meta` của cart — không.

**Kết quả:**
- `target` có toàn bộ line (gộp hoặc mới), `user_id` = source.user_id nếu source có.
- `source.merged_id = target.id`.
- Source **không bị xoá** (có thể prune sau bằng pipeline `WhereNotMerged`).

### 7.4 `CartSessionManager::associate()`

`packages/core/src/Managers/CartSessionManager.php:107-115`

```php
public function associate(CartContract $cart, Authenticatable $user, $policy): void
{
    $this->use($cart->associate($user, $policy));
}

public function use(CartContract $cart): CartContract
{
    $this->sessionManager->put($this->getSessionKey(), $cart->id);   // "lunar_cart"
    return $this->cart = $cart;
}
```

→ Sau associate, session cart id **vẫn là cart cũ** (target), không đổi sang cart của user. Đúng vì target đã nhận toàn bộ line.

### 7.5 `CartSessionManager::createNewCart()`

`CartSessionManager.php:277-289`

```php
$user = $this->authManager->user();

$cart = Cart::create([
    'currency_id' => $this->getCurrency()->id,
    'channel_id'  => $this->getChannel()->id,
    'user_id'     => optional($user)->id,
    'customer_id' => optional($user)->latestCustomer()?->id,
]);
```

- Guest → `user_id = null`, `customer_id = null`.
- Logged-in lunar user → cả hai được set.
- Logged-in **không phải** lunar user (vd admin staff dùng guard khác) → `optional($user)->latestCustomer()` gọi method không tồn tại → **fatal error**. Trên thực tế guard mặc định là `web` với User model có trait, nên an toàn. Rebuild phải guard bằng `is_lunar_user`.

### 7.6 `Cart::setCustomer()`

`Cart.php:524-537`
```php
if ($this->user()->exists()) {
    if (! $customer->query()->whereHas('users', fn ($q) => $q->where('user_id', $this->user->id))->exists()) {
        throw new Exception('Invalid customer');
    }
}
$this->customer()->associate($customer)->save();
return $this->refresh()->recalculate();
```
- Nếu cart đã có user → customer **phải** thuộc user đó.
- Nếu cart chưa có user (guest) → set customer tự do.

---

## 8. Authentication

### 8.1 Tổng quan — Lunar KHÔNG có auth storefront

> **Kết luận quan trọng:** Lunar **không** cung cấp guard, controller, route, view cho register/login/logout/password-reset/email-verification của storefront. Nó **tích hợp** với auth có sẵn của Laravel.

Những gì Lunar cung cấp:

| Thành phần | Vai trò |
|---|---|
| `Lunar\Base\LunarUser` (interface) | Hợp đồng cho User model |
| `Lunar\Base\Traits\LunarUser` (trait) | Implementation mặc định |
| `is_lunar_user($user)` helper | Kiểm tra trait |
| `Lunar\Listeners\CartSessionAuthListener` | Hook `Login`/`Logout` để merge/forget cart |
| Guard `staff` (admin) | Riêng cho Filament panel |

### 8.2 Cấu hình auth cần thiết

**Guard storefront:** dùng guard mặc định của Laravel (`web`), **không** có config riêng của Lunar.

**Provider:**
```php
// config/auth.php (app)
'providers' => [
    'users' => ['driver' => 'eloquent', 'model' => App\Models\User::class],
],
```

Lunar đọc provider này ở **4 chỗ**:
1. `Customer::users()` → `belongsToMany(config('auth.providers.users.model'), ...)` (`Customer.php:74`)
2. `Cart::user()` → `belongsTo(config('auth.providers.users.model'))` (`Cart.php:230-233`)
3. `Order::user()` → `belongsTo(config('auth.providers.users.model'))` (`Order.php:169-174`)
4. `UserPermission::user()` → `belongsTo(config('auth.providers.users.model'))` (`UserPermission.php:17-20`)
5. Migration `userForeignKey()` → `(new $userModel)->getTable()` (`LunarServiceProvider.php:414-437`)

**User model bắt buộc:**
```php
namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Lunar\Base\LunarUser;            // interface
use Lunar\Base\Traits\LunarUser as LunarUserTrait;

class User extends Authenticatable implements LunarUser
{
    use LunarUserTrait;              // BẮT BUỘC (vì is_lunar_user check trait)
}
```

**ID type:** `config('lunar.database.users_id_type')` ∈ `bigint` (default) | `int` | `uuid`.

### 8.3 `CartSessionAuthListener` — tích hợp login/logout

Đăng ký: `LunarServiceProvider.php:280-289`
```php
Event::listen(Login::class,  [CartSessionAuthListener::class, 'login']);
Event::listen(Logout::class, [CartSessionAuthListener::class, 'logout']);
```

#### `login(Login $event)` — `packages/core/src/Listeners/CartSessionAuthListener.php:27-51`

```
1. Nếu !is_lunar_user($event->user) → RETURN (không làm gì)
2. $currentCart = CartSession::current()
   (current() → fetchOrCreate(auto_create) → có thể null)
3. Nếu $currentCart && !$currentCart->user_id:
      CartSession::associate($currentCart, $user, config('lunar.cart.auth_policy'))
   → policy mặc định 'merge' (packages/core/config/cart.php:48)
4. Nếu !$currentCart:
      $userCart = Cart::whereUserId($user->id)->active()->first()
      nếu có → CartSession::use($userCart)      // gắn cart cũ vào session
```

Business rules:
- **Chỉ merge khi cart hiện tại là guest cart** (`user_id` null). Nếu session đang trỏ vào cart của user khác (đã login trước đó) → **không** merge, không override.
- Nếu không có cart trong session → **khôi phục** cart active của user (không tạo mới).
- Bước 4 dùng `active()` nhưng **không** dùng `unMerged()` → có thể chọn phải cart đã merged. Đây là **bug tiềm ẩn** (khác với `AssociateUser` có `unMerged()`).
- `CartSession::current()` có thể **tạo cart mới** nếu `lunar.cart_session.auto_create = true` → khi đó bước 3 merge vào cart mới rỗng (vô hại) nhưng tốn 1 INSERT.

#### `logout(Logout $event)` — dòng 58-65

```
1. Nếu user null HOẶC !is_lunar_user → RETURN
2. CartSession::forget()
   → forget($delete = config('lunar.cart_session.delete_on_forget', true))
   → nếu $delete: Cart::destroy(session cart id)   // SOFT delete (Cart dùng SoftDeletes)
   → forget session key 'lunar_cart' + 'shipping_estimate_meta'
   → $this->cart = null
```

**Hệ quả:** logout **xoá cart** (soft) theo mặc định. Cart của user **không** được giữ lại để login lại. Đây là quyết định thiết kế (tránh cart rác), nhưng gây mất giỏ hàng nếu user logout giữa chừng.

Cấu hình: `config/lunar/cart_session.php:47` → `'delete_on_forget' => true`.

### 8.4 Registration — không có trong Lunar

Không có code. Storefront phải tự làm. **Luồng khuyến nghị** cho rebuild (dựa trên các ràng buộc thực tế):

```
1. Validate input (email unique, password min 8 confirmed)
2. DB::transaction:
   a. User::create([...])                     # Laravel
   b. Customer::create([                       # Lunar
        first_name, last_name, title?, company_name?, tax_identifier?
      ])
   c. $user->customers()->attach($customer->id)
   d. $customer->customerGroups()->sync([CustomerGroup::getDefault()?->id])
      # ⚠ optional: Lunar KHÔNG tự làm. Nếu không gán, customer không thuộc group nào
      #   → PricingManager fallback về [CustomerGroup::getDefault()] nên giá vẫn đúng.
3. event(new Registered($user)) / login($user)
4. Login event → CartSessionAuthListener::login → merge guest cart
```

**Điểm cần quyết định khi rebuild:** có auto-gán default customer group cho customer mới không? Lunar **không** làm (khác Product). Nếu muốn B2B mặc định giá retail, nên gán.

### 8.5 Password reset — không có trong Lunar

Không có route/controller/notification. Dùng chuẩn Laravel (`Password::sendResetLink`, `password_reset_tokens`). Test admin set `auth.passwords.users.table = 'password_reset_tokens'` (`tests/admin/TestCase.php:78`).

### 8.6 Email verification — không có trong Lunar

Cột `customers` **không** có `email_verified_at`. Cột `staff` **có** `email_verified_at` nhưng panel **không** bật `->emailVerification()` (xem `LunarPanelManager::defaultPanel()` — không có call này).

### 8.7 Admin authentication (Filament)

`LunarPanelProvider::registerAuthGuard()` (`packages/admin/src/LunarPanelProvider.php:145-155`):
```php
config(['auth.providers.staff' => ['driver' => 'eloquent', 'model' => Staff::class]]);
config(['auth.guards.staff'    => ['driver' => 'session', 'provider' => 'staff']]);
```

Panel config (`LunarPanelManager.php:269-320`):
```php
Panel::make()
    ->spa()->default()->id('lunar')
    ->path('lunar')
    ->authGuard('staff')
    ->login()                    // Filament login page có sẵn
    ->profile()                  // trang profile (đổi tên/mật khẩu/2FA)
    ->defaultAvatarProvider(GravatarProvider::class)
    ->authMiddleware([Authenticate::class])
    ->multiFactorAuthentication(AppAuthentication::make()->recoverable(), isRequired: false)
```

| Tính năng | Có? | Ghi chú |
|---|---|---|
| Login page | ✔ | Filament built-in, route `/lunar/login` |
| Logout | ✔ | Filament built-in |
| Register | ✘ | Không bật |
| Password reset (self-service) | ✘ | Không bật `->passwordReset()` |
| Email verification | ✘ | Không bật |
| Profile page | ✔ | `->profile()` |
| 2FA (TOTP) | ✔ | `AppAuthentication::make()->recoverable()` |
| 2FA bắt buộc | Cấu hình được | `LunarPanel::forceTwoFactorAuth()` |
| Tắt 2FA | Cấu hình được | `LunarPanel::disableTwoFactorAuth()` |
| Avatar | Gravatar | `GravatarProvider` |

**Tạo admin đầu tiên:** CLI `php artisan lunar:create-admin` (`packages/admin/src/Console/Commands/MakeLunarAdminCommand.php`)
```
Signature: lunar:create-admin
  {--firstname=} {--lastname=} {--email=} {--password=}
```
- Prompt nếu thiếu option.
- Validate email: `filter_var($email, FILTER_VALIDATE_EMAIL)` → `"The email address must be valid."`
- Validate unique: `Staff::where('email',$email)->exists()` → `"A user with this email address already exists"`
- `password` → `Hash::make(...)`
- `admin => true` (luôn super admin)
- Thông báo: `"Success! {email} may now log in at {loginUrl}"`

### 8.8 2FA — chi tiết

`Staff` implements:
- `Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication`
- `Filament\Auth\MultiFactor\App\Contracts\HasAppAuthenticationRecovery`
- traits: `InteractsWithAppAuthentication`, `InteractsWithAppAuthenticationRecovery`

Cột DB (sau migration 2025):
- `app_authentication_secret` (text, nullable)
- `app_authentication_recovery_codes` (text, nullable)

Lịch sử migration (quan trọng nếu migrate dữ liệu cũ):
1. `2025_04_28_100000_add_two_factor_columns_to_staff_table.php`: thêm `two_factor_secret`, `two_factor_recovery_codes`, `two_factor_confirmed_at`
2. `2025_06_20_100000_rename_two_factor_columns_on_staff_table.php`: rename → `app_authentication_secret`, `app_authentication_recovery_codes`; **drop** `two_factor_confirmed_at`

---

## 9. Authorization

### 9.1 Kiến trúc

```
Filament Resource/Page
   │  static::$permission = 'sales:manage-customers'
   ▼
BaseResource::hasPermission()  →  Filament::auth()->user()->can($permission)
   │
   ▼
Laravel Gate
   │  Gate::after(callback)   ← đăng ký bởi LunarPanelProvider
   ▼
Lunar\Admin\Auth\Manifest::getPermissions()  → tìm permission theo handle
   │  nếu tìm thấy: return $user->admin || $user->hasPermissionTo($ability)
   ▼
spatie/laravel-permission  (guard_name = 'staff')
```

### 9.2 `Gate::after` — trái tim của authorization

`packages/admin/src/LunarPanelProvider.php:160-169`

```php
protected function registerPermissionManifest(): void
{
    Gate::after(function ($user, $ability) {
        $permission = $this->app->get('lunar-access-control')
            ->getPermissions()
            ->first(fn ($permission) => $permission->handle === $ability);

        if ($permission) {
            return $user->admin || $user->hasPermissionTo($ability);
        }
        // không return gì → null → Gate tiếp tục xử lý bình thường
    });
}
```

Business rules:
1. **Chỉ áp dụng cho ability trùng tên một permission đã đăng ký** trong manifest (tức là có row trong bảng `permissions` với `guard_name = staff`).
2. Ability không khớp → callback trả `null` → Gate fallback (policy/`Gate::define`). Lunar **không** định nghĩa policy nào cho Customer/Address/Staff → các ability lạ luôn `false`.
3. `$user->admin === true` → **luôn true**, bỏ qua mọi permission. Đây là "super admin" flag trên `staff.admin`.
4. `hasPermissionTo()` của Spatie: check direct permissions + permissions qua roles.
5. **Không** có record-level authorization. `BaseResource::can($action, $record)` bỏ qua `$record` (`BaseResource.php:44-47`) → staff có permission là xem/sửa/xoá **mọi** customer.

### 9.3 Permission & role mặc định

`packages/admin/src/Auth/Manifest.php:127-151`

**Base roles** (luôn tồn tại, không xoá được qua UI):
| Role | Label | Mô tả |
|---|---|---|
| `admin` | Admin | "Admin with full access" |
| `staff` | Staff | "Staff with fundamental access" |

**Base permissions** (9):
| Handle | Label | Mô tả |
|---|---|---|
| `settings` | Settings | Truy cập khu vực settings |
| `settings:core` | Core Settings | Channel, language, currency… |
| `settings:manage-staff` | Manage Staff | Sửa staff khác |
| `settings:manage-attributes` | Manage Attributes | Tạo/sửa attribute |
| `catalog:manage-products` | Manage Products | Product, product type, brand |
| `catalog:manage-collections` | Manage Collections | Collection + group |
| `sales:manage-orders` | Manage Orders | |
| `sales:manage-customers` | Manage Customers | |
| `sales:manage-discounts` | Manage Discounts | |

Nguồn label: `packages/admin/resources/lang/en/auth.php:7-31`.

**Phân cấp permission theo dấu `:`** — `getGroupedPermissions()` (`Manifest.php:94-122`):
- `settings:core` là **child** của `settings` (vì prefix trước `:` = `settings`).
- `catalog:manage-products` là child của `catalog` — nhưng `catalog` **không** nằm trong base permissions → nếu không có row `catalog` trong bảng permissions thì `getParentPermission` trả null → nó là top-level.
- Chỉ hỗ trợ **1 cấp** (`explode(':')` lấy `[0]`).

### 9.4 `Manifest` API

| Method | Hành vi |
|---|---|
| `getRoles(bool $refresh = false)` | Spatie roles với `guard_name = panel guard`; map sang DTO `Role(handle, firstParty)`; sort: base roles trước (theo thứ tự khai báo), còn lại sau (weight = count(base)+10) |
| `getPermissions(bool $refresh = false)` | Tương tự với `Permission` DTO |
| `getGroupedPermissions()` | Clone permissions, gán children theo prefix, xoá child khỏi top-level |
| `getBaseRoles()` | `['admin','staff']` |
| `getBasePermissions()` | 9 handle ở trên |
| `useRoleAsAdmin(string\|array)` | Thêm role vào danh sách "admin roles" |
| `getAdmin()` | Collection các admin role; **default `collect('admin')`** nếu chưa đăng ký |
| `getRolesWithoutAdmin()` | Reject các role trong `getAdmin()` |

Cache: `$roles`/`$permissions` được cache trong property của **scoped** service (`$this->app->scoped('lunar-access-control', ...)`) → cache theo request/vòng đời container.

### 9.5 Permission check ở Resource

`packages/admin/src/Support/Resources/BaseResource.php:33-58`

```php
protected static ?string $permission = null;

public static function registerNavigationItems(): void
{
    if (! static::hasPermission()) return;      // ẩn khỏi sidebar
    parent::registerNavigationItems();
}

public static function can(string $action, ?Model $record = null): bool
{
    return static::hasPermission();             // bỏ qua $action và $record
}

protected static function hasPermission(): bool
{
    if (! static::$permission) return true;     // resource không khai báo → ai cũng vào
    return Filament::auth()->user()->can(static::$permission);
}
```

**Ma trận permission của các resource trong domain này:**

| Resource | Permission | Navigation group |
|---|---|---|
| `CustomerResource` | `sales:manage-customers` | Sales |
| `CustomerGroupResource` | `settings:core` | Settings |
| `StaffResource` | `settings:manage-staff` | Settings |
| `OrderResource` | `sales:manage-orders` | Sales |
| `DiscountResource` | `sales:manage-discounts` | Sales |
| `ProductResource` | `catalog:manage-products` | Catalog |
| `CollectionResource` | `catalog:manage-collections` | Catalog |
| `AttributeGroupResource` | `settings:manage-attributes` | Settings |
| `ChannelResource`, `CurrencyResource`, `LanguageResource`, `TaxZoneResource`, `TaxRateResource`, `TaxClassResource`, `TagResource` | `settings:core` | Settings |

Page-level: `BasePage::mount()` → `abort_unless(static::hasPermission(), 403)` (`packages/admin/src/Support/Pages/BasePage.php:21-24`).

### 9.6 `StaffResource` form — gán role/permission

`packages/admin/src/Filament/Resources/StaffResource.php`

**Role select** (`getRoleFormComponent`, dòng 114-151):
- `multiple()`, options từ `LunarAccessControl::getRoles()`
- Nếu user hiện tại **không** có admin role → **ẩn** các role trong `getAdmin()` (không thể tự phong admin)
- `afterStateHydrated` → `$record->getRoleNames()->toArray()`
- `afterStateUpdated` → cập nhật state của field `permissions` (tính lại inherited)
- `saveRelationshipsUsing` → `$record->syncRoles($state)`
- `dehydrated(false)`
- Helper text: `trans_choice('lunarpanel::staff.form.roles.helper', $count, ['roles' => ...])` → `":roles have full access"`

**Permission selector** (`PermissionSelector`, dòng 153-157): xem §9.7.

**Container ẩn với super admin** (`getRolePermissionContainerFormComponent`, dòng 159-167):
```php
->hidden(fn ($record) => $record ? $record->admin : false)
```
→ Staff có `admin = true` **không** thấy role/permission (vì đã full quyền).

**Super admin toggle** (`getSuperAdminNotice`, dòng 169-176): `Toggle::make('admin')` — `visible` chỉ khi record đã là admin, `disabled()` → **không thể thay đổi** qua UI. Chỉ set được qua CLI/DB.

### 9.7 `PermissionSelector` — logic state phức tạp

`packages/admin/src/Support/Forms/Components/PermissionSelector.php`

**State 3 giá trị** cho mỗi permission handle:
| State | Ý nghĩa |
|---|---|
| `true` | **Direct permission** được gán cho staff |
| `false` | Không có |
| `null` | **Inherited** từ role (staff có role chứa permission này) |

**`getPermissionState()`** (dòng 94-178):
1. Nếu state null → khởi tạo tất cả `false`.
2. Thu thập `$rolesPermissions` từ các role đã chọn (trừ admin roles).
3. Nếu **chưa** updated (`!$isUpdated`):
   - parent: `null` nếu role có, `true` nếu direct có
   - child: `null` nếu role có, ngược lại `= directPermissions->contains(child)`
4. Nếu **đã** updated:
   - parent `groupState` = `null` nếu role có, ngược lại `(bool) state[parent]`
   - `hasChild` = có ít nhất 1 child được role hoặc được tick
   - `state[parent] = ($hasChild && $groupState === false) ? true : $groupState`
   - mỗi child: nếu role có → `null`; ngược lại theo parent: `true` → giữ state, `false` → `false`, `null` → giữ state

**`saveRelationshipsUsing`** (dòng 38-89):
```php
$admins = LunarAccessControl::getAdmin()->intersect($selectedRoles);

if ($admins->count()) {
    $filtered = [];                              // có admin role → xoá hết direct permissions
} else {
    // gom parent + children được tick === true
    // parent === true → prepend parent handle
}
$component->getAuthorizeRecord()?->syncPermissions($filtered);
```
- **Có admin role → `syncPermissions([])`** (xoá mọi direct permission, vì admin đã full).
- Parent tick → tự động gán cả parent + tất cả child được tick.
- `getAuthorizeRecord()` throw `\Exception('Not implemented \Spatie\Permission\Traits\HasRoles')` nếu record không dùng trait `HasRoles` (dòng 200-204).

### 9.8 Access Control page (matrix role × permission)

`packages/admin/src/Filament/Resources/StaffResource/Pages/AccessControl.php`

- Route: `/lunar/staff/access-control` (page `acl`)
- View: `lunarpanel::resources.staff-resource.pages.access-control`
- State path: `state.{role}{#}{permission}` (`$stateSeparator = '#'`)
- `mount()`: sync state từ `$role->getAllPermissions()`
- `updatedState($value, $path)`:
  1. `resolveRolePermissionFromPath` → `[$role, $permission]` hoặc error string
  2. `$value === true` → `$role->givePermissionTo($permission)`
  3. `$value === false` → `$role->revokePermissionTo($permission)` **và** revoke toàn bộ children của parent đó + set state children = false
  4. Notification `lunarpanel::staff.acl.notification.updated` = "Updated"
- `getRolesProperty()`: **reject** admin roles (không hiển thị admin trong matrix)
- Header action `add_role`: TextInput `name` (unique table roles, required) → `Role::create(['name', 'guard_name' => panel guard])`
- `deleteRoleAction`: xoá role + clear state
- Error messages (`lunarpanel::staff.acl.notification.*`):
  - `error` = "Error"
  - `no-role` = "Role not registered in Lunar"
  - `no-permission` = "Permission not registered in Lunar"
  - `no-role-permission` = "Role and Permission not registered in Lunar"

### 9.9 Seed roles/permissions

`packages/admin/database/state/EnsureBaseRolesAndPermissions.php`

Đăng ký (`LunarPanelProvider::registerStateListeners`): chạy `run()` sau `MigrationsEnded` hoặc `NoPendingMigrations`.

```php
$guard = LunarPanel::getPanel()->getAuthGuard();      // 'staff'

// roles
foreach (LunarAccessControl::getBaseRoles() as $role) {
    Role::firstOrCreate(['name' => $role, 'guard_name' => $guard]);
}

// rename legacy permissions
Permission::where('name','catalogue:manage-products')->update(['name' => 'catalog:manage-products']);
Permission::where('name','catalogue:manage-collections')->update(['name' => 'catalog:manage-collections']);
Permission::where('name','catalogue:manage-orders')->update(['name' => 'sales:manage-orders']);
Permission::where('name','catalogue:manage-customers')->update(['name' => 'sales:manage-customers']);
Permission::where('name','catalogue:manage-discounts')->update(['name' => 'sales:manage-discounts']);

// permissions
foreach (LunarAccessControl::getBasePermissions() as $permission) {
    Permission::firstOrCreate(['name' => $permission, 'guard_name' => $guard]);
}
```

**Lưu ý migrate:** 5 permission cũ dùng prefix `catalogue:` đã đổi thành `catalog:`/`sales:`. Rebuild phải map.

### 9.10 `UserPermission` — model chết

`packages/core/src/Models/UserPermission.php`

```php
class UserPermission extends BaseModel implements Contracts\UserPermission
{
    use HasMacros;
    protected $fillable = ['handle'];
    public function user(): BelongsTo { return $this->belongsTo(config('auth.providers.users.model')); }
}
```

> **⚠ DISCREPANCY #5:** **Không có migration** tạo bảng `user_permissions` trong repo. Model chỉ còn được tham chiếu trong `2024_03_15_100000_remap_polymorphic_relations.php:75` (danh sách class để remap morph). Đây là **di sản** của cơ chế permission cũ (trước khi chuyển sang Spatie). Rebuild: **bỏ qua**, hoặc giữ bảng rỗng để tương thích morph map.

---

## 10. Admin Staff

### 10.1 Model

`packages/admin/src/Models/Staff.php:39`

```php
class Staff extends Authenticatable implements FilamentUser, HasAppAuthentication, HasAppAuthenticationRecovery, HasName
{
    use HasFactory, HasRoles, InteractsWithAppAuthentication, InteractsWithAppAuthenticationRecovery,
        LogsActivity, Notifiable, SoftDeletes;

    protected $guard_name = 'staff';
}
```

### 10.2 Fields

| Cột | Kiểu | Null | Default | Ghi chú |
|---|---|---:|---|---|
| `id` | bigint unsigned AI PK | — | — | |
| `admin` | boolean, index | ✘ | `false` | **Super admin** — bypass mọi permission |
| `first_name` | string, index | ✘ | — | Trước 2024 tên `firstname` |
| `last_name` | string, index | ✘ | — | Trước 2024 tên `lastname` |
| `email` | string **unique** | ✘ | — | |
| `email_verified_at` | timestamp | ✔ | null | Không dùng trong panel |
| `password` | string | ✘ | — | Cast `hashed` |
| `remember_token` | string | ✔ | null | |
| `app_authentication_secret` | text | ✔ | null | TOTP secret (2FA) |
| `app_authentication_recovery_codes` | text | ✔ | null | Recovery codes (2FA) |
| `created_at`, `updated_at` | timestamp | ✔ | null | |
| `deleted_at` | timestamp | ✔ | null | **SoftDeletes** |

**Casts** (`Staff.php:59-63`):
```php
'admin'             => 'bool',
'email_verified_at' => 'datetime',
'password'          => 'hashed',      // Laravel 10+ auto-hash
```
**Hidden:** `password`, `remember_token`. **Appends:** `full_name`.

### 10.3 Accessors

```php
protected function firstname(): Attribute   // legacy alias, get + set map sang first_name
protected function lastname(): Attribute    // legacy alias
protected function fullName(): Attribute    // "{$this->first_name} {$this->last_name}"
```
(`Staff.php:74-95`) — 2 alias `firstname`/`lastname` giữ để tương thích code cũ sau khi rename cột.

### 10.4 Behaviours

| Method | Hành vi |
|---|---|
| `canAccessPanel(Panel $panel): bool` | **Luôn `true`** (dòng 124-127). Bất kỳ staff đã đăng nhập đều vào được panel; quyền chi tiết do permission quyết định |
| `getFilamentName(): string` | `full_name` |
| `scopeSearch(Builder $q, ?string $terms)` | Tách theo space, mỗi term `whereAny(['email','first_name','last_name'], 'LIKE', "%term%")` |
| `newFactory()` | `StaffFactory` |
| Constructor | Set table = `{prefix}staff`, set connection nếu `lunar.database.connection` |

`StaffFactory` (`packages/admin/database/factories/StaffFactory.php`): `first_name`, `last_name`, `admin` = `boolean(5)` (5% admin), `email` unique safeEmail, `email_verified_at` = now, `password` = `Hash::make('password')`, `remember_token` = random(10). State `unverified()`.

### 10.5 StaffResource

`packages/admin/src/Filament/Resources/StaffResource.php`

| Thuộc tính | Giá trị |
|---|---|
| Permission | `settings:manage-staff` |
| Navigation group | Settings, sort 1 |
| Navigation badge | `static::getModel()::count()` |
| Pages | `index`, `acl` (`/access-control`), `create`, `edit` |

Form:
| Field | Rules |
|---|---|
| `first_name` | required, max 255, autofocus |
| `last_name` | required, max 255, autofocus |
| `email` | `email()`, required, `unique(ignoreRecord: true)`, max 255 |
| `password` | `password()`, `required(fn ($record) => blank($record))`, `dehydrateStateUsing(fn ($state) => Hash::make($state))`, `dehydrated(fn ($state) => filled($state))`, hint "Reset password" khi edit, max 255 |
| `admin` | Toggle, visible chỉ khi record đã là admin, `disabled()` |
| `roles` | Select multiple, options theo quyền của user hiện tại |
| `permissions` | `PermissionSelector` |

Table: `first_name`, `last_name`, `email`, `admin` (badge "Super Admin"). Actions: Edit; bulk Delete.

**Xoá staff:** `DeleteAction` ở `EditStaff` (dòng 13-18) → **soft delete** (vì model dùng SoftDeletes). Không có chặn "không được xoá chính mình" hay "không xoá admin cuối cùng".

### 10.6 Avatar

`packages/admin/src/Filament/AvatarProviders/GravatarProvider.php`
```php
$hash = md5(strtolower(trim($email)));
return "https://www.gravatar.com/avatar/{$hash}?" . http_build_query(array_filter(['d' => 'mp', 's' => $size]));
```
- `d=mp` = mystery person (fallback khi email chưa có Gravatar)
- `s` = size (bỏ nếu null nhờ `array_filter`)

Rebuild: cho phép cấu hình avatar provider (URL/initials/Gravatar).

### 10.7 Use case UC-ACL-01 — gán role cho staff

```
1. EditStaff → form
2. Role select: options = getRoles() (trừ admin roles nếu user hiện tại không phải admin)
3. Chọn role → afterStateUpdated → tính lại permissions state (inherited)
4. Save:
   a. syncRoles($state)
   b. PermissionSelector::saveRelationshipsUsing → syncPermissions($filtered)
      - nếu có admin role → syncPermissions([])
      Nếu không có admin role → gán parent + children được tick
5. Notification (Filament mặc định)
```

### 10.8 Use case UC-ACL-03 — kiểm tra quyền khi vào resource

Xem sequence §13.6.

---

## 11. GDPR & xoá dữ liệu

### 11.1 Soft delete — bảng nào?

| Model | SoftDeletes? | Nguồn |
|---|---|---|
| `Customer` | ✘ | `Customer.php` không `use SoftDeletes` |
| `Address` | ✘ | `Address.php` |
| `CustomerGroup` | ✘ | `CustomerGroup.php` |
| `Order` | ✘ | `Order.php` |
| `Cart` | **✔** | `Cart.php:71`, migration `2024_04_23_100000_add_soft_deletes_to_carts_table.php` |
| `Staff` | **✔** | `Staff.php:47` |
| `Product`, `Collection`, `Discount` | ✔ | (ngoài domain này) |

> **⚠ DISCREPANCY #6:** Yêu cầu nhắc "soft delete" cho Customer và Address. **Không có.** Cả hai là hard delete.

### 11.2 `CustomerObserver::deleting` — cascade thủ công

`packages/core/src/Observers/CustomerObserver.php:16-25`

```php
public function deleting(CustomerContract $customer): void
{
    $customer->carts()->update(['customer_id' => null]);      // 1. GIỮ cart, null FK
    $customer->orders()->update(['customer_id' => null]);     // 2. GIỮ order, null FK
    $customer->addresses()->delete();                         // 3. XOÁ address (hard)
    $customer->customerGroups()->detach();                    // 4. detach pivot
    $customer->discounts()->detach();                         // 5. detach pivot
    $customer->users()->detach();                             // 6. detach pivot
}
```

**Bảng tác động:**

| Bảng | Hành vi | Lý do nghiệp vụ |
|---|---|---|
| `lunar_carts` | `customer_id = NULL` | Giữ dữ liệu phân tích; cart không còn chủ |
| `lunar_orders` | `customer_id = NULL` | **Bắt buộc** — order là chứng từ tài chính, phải giữ; mất liên kết khách |
| `lunar_addresses` | **DELETE** | Dữ liệu cá nhân (PII) — xoá theo GDPR |
| `lunar_customer_customer_group` | detach | |
| `lunar_customer_discount` | detach | |
| `lunar_customer_user` | detach | User không bị xoá |
| `lunar_cart_addresses` | **KHÔNG đụng** | Địa chỉ snapshot trên cart vẫn còn (chứa PII!) |
| `lunar_order_addresses` | **KHÔNG đụng** | Snapshot trên order vẫn còn (chứa PII!) |
| `lunar_transactions` | không đụng | |

**Nhận xét GDPR (quan trọng cho rebuild):**
1. Xoá customer **không** xoá PII trong `order_addresses` / `cart_addresses` (họ tên, email, phone, địa chỉ). Đây là **lỗ hổng GDPR** nếu chủ trương "xoá sạch PII". Lunar chọn bảo toàn chứng từ.
2. `orders.customer_id` null → không thể truy vết đơn của khách đã xoá (trừ khi dùng `order_addresses.contact_email`).
3. Không có anonymization (mask email/phone) — chỉ hard delete address.
4. Không có audit trail cho việc xoá (Spatie activitylog có log **update**, nhưng `deleting` không tạo log delete vì observer chạy trước và Lunar không cấu hình `LogOptions` cho delete... thực tế Spatie log cả `deleted` event nếu `logAll`; nhưng row activity vẫn còn sau khi customer bị xoá).

**Rebuild khuyến nghị:** thêm chính sách rõ ràng:
- Option A (Lunar-like): giữ order, null FK, xoá address.
- Option B (GDPR-strict): anonymize `order_addresses` (mask name/email/phone, giữ country/postcode cho báo cáo thuế).

### 11.3 Xoá CustomerGroup

- Không có observer xử lý `deleted` (no-op).
- Admin chặn xoá nếu `customers->count() > 0`.
- Nếu xoá qua code: pivot `customer_customer_group` **bị xoá theo** nếu FK có `ON DELETE CASCADE`? Migration dùng `constrained()` **không** cascade → **FK violation** nếu còn customer. Tương tự `customer_group_product`, `customer_group_discount`, `collection_customer_group`.
- **Kết luận:** xoá group phải detach thủ công trước, hoặc DB phải có cascade. Rebuild nên set `ON DELETE CASCADE` cho các pivot của group (trừ khi muốn chặn).

### 11.4 Xoá Address

- Hard delete, không cascade gì (CartAddress/OrderAddress là bảng riêng, đã copy dữ liệu).
- Nếu address là default duy nhất → customer còn 0 default.

### 11.5 Xoá Staff

- Soft delete (`deleted_at`).
- **Không** detach roles/permissions (pivot `model_has_roles` vẫn còn).
- **Không** chặn xoá admin cuối cùng → có thể mất toàn bộ quyền admin.
- Staff đã xoá **không** đăng nhập được (Spatie/SoftDeletes loại khỏi query của guard? — Laravel `EloquentUserProvider` dùng `newModelQuery()` có global scope SoftDeletes → **không tìm thấy** → không login được).

### 11.6 Cart pruning

`config/lunar/cart.php:170-186`:
```php
'prune_tables' => [
    'enabled' => false,
    'pipelines' => [PruneAfter::class, WithoutOrders::class, WhereNotMerged::class],
    'prune_interval' => 90,   // days
],
```
- Cart không có order, không merged, cũ hơn 90 ngày → bị prune (hard delete? pipeline `PruneAfter` gọi `delete()` → soft delete vì Cart dùng SoftDeletes).
- Mặc định **tắt**.

---

## 12. Validation rules & exception messages

### 12.1 Admin form validation (Filament)

**Customer** (`CustomerResource.php`):

| Field | Rules |
|---|---|
| `title` | `required`, `maxLength(255)`, `autofocus` |
| `first_name` | `required`, `maxLength(255)`, `autofocus` |
| `last_name` | `required`, `maxLength(255)`, `autofocus` |
| `company_name` | `nullable`, `maxLength(255)` |
| `account_ref` | `nullable`, `maxLength(255)` |
| `tax_identifier` | `nullable`, `maxLength(255)` |
| `customerGroups` | CheckboxList, relationship, không required |

**CustomerGroup**:

| Field | Rules |
|---|---|
| `name` | `required`, `maxLength(255)`, `autofocus` |
| `handle` | `required`, `unique(ignoreRecord: true)`, `minLength(3)`, `maxLength(255)`, auto `Str::snake(Str::lower())` khi create |
| `default` | Toggle |

**Staff**:

| Field | Rules |
|---|---|
| `first_name` | `required`, `maxLength(255)` |
| `last_name` | `required`, `maxLength(255)` |
| `email` | `email`, `required`, `unique(ignoreRecord: true)`, `maxLength(255)` |
| `password` | `password`, required nếu create, `maxLength(255)`, hash trước khi lưu, chỉ dehydrate khi filled |

**Address (Customer RelationManager)**: **không có rule nào** — chỉ TextInput/Select thuần. Ràng buộc thực tế đến từ DB NOT NULL.

**User (Customer RelationManager)**:

| Field | Rules |
|---|---|
| `email` | `required`, `email` |
| `password` | `password`, `minLength(8)`, `required(fn ($record) => blank($record))`, `currentPassword(false)`, `confirmed()` |
| `password_confirmation` | `password`, `minLength(8)`, `dehydrated(false)` |

### 12.2 DB constraints (nguồn sự thật cuối)

| Bảng | Ràng buộc |
|---|---|
| `customers` | `first_name` NOT NULL, `last_name` NOT NULL |
| `customer_groups` | `name` NOT NULL, `handle` NOT NULL **UNIQUE** |
| `customer_customer_group` | FK `customer_id`, FK `customer_group_id` (không unique cặp) |
| `customer_user` | FK `customer_id`, FK `user_id` (không unique cặp) |
| `customer_group_product` | FK cả 2 (không unique cặp) |
| `customer_discount` | FK cả 2 |
| `customer_group_discount` | FK cả 2 |
| `collection_customer_group` | FK cả 2 |
| `addresses` | `first_name`, `last_name`, `line_one`, `city` NOT NULL; `customer_id`, `country_id` nullable |
| `countries` | `iso3` UNIQUE NOT NULL, `iso2` UNIQUE nullable, `name`/`phonecode`/`currency`/`emoji`/`emoji_u` NOT NULL |
| `states` | `name` NOT NULL, `code` NOT NULL (không unique), `country_id` nullable |
| `staff` | `email` UNIQUE NOT NULL, `first_name`/`last_name` NOT NULL, `password` NOT NULL |

> **Lưu ý rebuild:** các bảng pivot **thiếu unique index** trên cặp FK → có thể insert trùng. Nên thêm `UNIQUE(customer_id, customer_group_id)` v.v.

### 12.3 Exception / error messages

| Exception / lỗi | Message | Nguồn |
|---|---|---|
| `\Exception` | `"Invalid user"` | `Cart::associate()` — cart có customer mà user không sở hữu (`Cart.php:514`) |
| `\Exception` | `"Invalid customer"` | `Cart::setCustomer()` — cart có user mà customer không thuộc user (`Cart.php:530`) |
| `Lunar\Exceptions\CustomerNotBelongsToUserException` | *(không có message)* | `StorefrontSessionManager::setCustomer()` (`StorefrontSessionManager.php:130`) |
| `Lunar\Exceptions\SchedulingException` | *(không có message)* | `CanScheduleAvailability::schedule/unschedule` khi phần tử không phải CustomerGroup |
| `Lunar\Exceptions\Carts\CartException` | MessageBag của validator | `BaseValidator::fail()` (`packages/core/src/Validation/BaseValidator.php:33-48`) |
| `\Exception` | `"Not implemented \Spatie\Permission\Traits\HasRoles"` | `PermissionSelector::getAuthorizeRecord()` (`PermissionSelector.php:203`) |
| `ModelNotFoundException` | Laravel mặc định | `Channel::...firstOrFail()`, `Currency::...firstOrFail()`, `Customer::findOrFail()` trong StorefrontSessionManager |
| Notification (không phải exception) | `"This customer group can not be deleted as there are customers associated."` | `EditCustomerGroup.php:34-42` + lang `customergroup.php:36` |
| Notification | `"Role not registered in Lunar"` | `AccessControl.php:137` |
| Notification | `"Permission not registered in Lunar"` | `AccessControl.php:141` |
| Notification | `"Role and Permission not registered in Lunar"` | `AccessControl.php:141` |
| Notification | `"Updated"` | `AccessControl.php:104` |
| CLI validation | `"The email address must be valid."` | `MakeLunarAdminCommand.php:49` |
| CLI validation | `"A user with this email address already exists"` | `MakeLunarAdminCommand.php:50` |
| CLI success | `"Success! {email} may now log in at {loginUrl}"` | `MakeLunarAdminCommand.php:73` |

### 12.4 Validation của cart address

`config/lunar/cart.php:107-141` — `validators.add_address` **không được khai báo** → `Cart::addAddress()` loop qua `config('lunar.cart.validators.add_address', [])` = rỗng → **không validate gì**.

Rebuild nên thêm validator: required `first_name`, `last_name`, `line_one`, `city`, `country_id` (nếu country bắt buộc), email format cho `contact_email`, phone format cho `contact_phone`.

---

## 13. Sequence diagrams

### 13.1 Customer registration (storefront — Lunar không cung cấp, đây là luồng khuyến nghị)

```mermaid
sequenceDiagram
    autonumber
    actor G as Guest
    participant SF as Storefront
    participant U as User (Laravel)
    participant C as Customer
    participant CG as CustomerGroup
    participant L as CartSessionAuthListener
    participant CS as CartSessionManager

    G->>SF: POST /register (name, email, password)
    SF->>SF: validate email unique, password min 8 confirmed
    SF->>U: User::create(...)
    U-->>SF: user
    SF->>C: Customer::create(first_name, last_name, title?)
    C-->>SF: customer
    SF->>C: customer.users().attach(user.id)
    opt Gan default group (khong bat buoc)
        SF->>CG: CustomerGroup::getDefault()
        CG-->>SF: group hoac null
        SF->>C: customer.customerGroups().sync([group.id])
    end
    SF->>U: Auth::login(user)
    U-->>L: event Login(user)
    L->>L: is_lunar_user(user)?
    alt la lunar user
        L->>CS: current()
        CS-->>L: guest cart hoac null
        alt co guest cart va chua co user_id
            L->>CS: associate(cart, user, config('lunar.cart.auth_policy'))
            CS->>CS: MergeCart neu policy = merge
        else khong co cart
            L->>CS: use(user cart active)
        end
    end
    SF-->>G: 302 /account
```

### 13.2 Login + cart merge (chi tiết)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant L as CartSessionAuthListener
    participant CS as CartSessionManager
    participant Cart as Cart
    participant AU as AssociateUser
    participant MC as MergeCart
    participant DB as Database

    U->>L: event Login(user)
    L->>L: is_lunar_user(user)?
    Note over L: false thi RETURN, khong lam gi
    L->>CS: current()
    CS->>CS: fetchOrCreate(auto_create)
    alt session co cart id
        CS->>Cart: Cart::with(eager_load).find(id)
    else khong co va da login
        CS->>Cart: user.carts().unmerged().active().latest('id').value('id')
    else khong co gi
        CS-->>L: null (hoac cart moi neu auto_create)
    end
    CS-->>L: currentCart
    alt currentCart ton tai va user_id = null
        L->>CS: associate(currentCart, user, policy)
        CS->>Cart: associate(user, policy)
        alt cart.customer ton tai va user khong so huu
            Cart-->>CS: throw Exception('Invalid user')
        end
        Cart->>AU: execute(cart, user, policy)
        alt policy = merge
            AU->>Cart: whereUserId(user).active().unMerged().latest().first()
            alt tim thay userCart
                AU->>MC: execute(target=cart, source=userCart)
                MC->>DB: BEGIN TRANSACTION
                loop moi line cua source
                    MC->>MC: tim target line cung purchasable_id + json(meta)
                    alt khong co target line
                        MC->>DB: INSERT cart_line (copy)
                    else co
                        MC->>DB: UPDATE quantity = sum, meta = merge
                    end
                end
                opt source co user_id
                    MC->>DB: UPDATE target.user_id = source.user_id
                end
                MC->>DB: UPDATE source.merged_id = target.id
                MC->>DB: COMMIT
            end
        else policy = override
            AU->>Cart: whereUserId(user).active().unMerged().latest().first()
            opt tim thay va khac cart hien tai
                AU->>DB: UPDATE userCart.merged_id = userCart.id (self)
            end
        end
        AU->>DB: UPDATE cart.user_id, cart.customer_id = latestCustomer()?.id
        CS->>CS: use(cart) -> session['lunar_cart'] = cart.id
        CS->>Cart: refresh().recalculate()
    else khong co currentCart
        L->>Cart: whereUserId(user).active().first()
        opt tim thay
            L->>CS: use(userCart)
        end
    end
```

### 13.3 Address create (customer address book)

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff
    participant R as AddressRelationManager
    participant A as Address
    participant O as AddressObserver
    participant DB as Database
    participant E as Event

    S->>R: Edit action editAddress
    R->>R: fillForm(13 fields)
    S->>R: submit
    R->>A: save()
    A->>O: event creating (hoac updating)
    O->>O: ensureOnlyOneDefaultShipping
    alt shipping_default = true
        O->>DB: SELECT addresses WHERE customer_id = X AND id != this AND shipping_default = 1 LIMIT 1
        opt tim thay
            O->>DB: UPDATE other.shipping_default = 0 (saveQuietly)
        end
    end
    O->>O: ensureOnlyOneDefaultBilling
    alt billing_default = true
        O->>DB: SELECT ... billing_default = 1 LIMIT 1
        opt tim thay
            O->>DB: UPDATE other.billing_default = 0 (saveQuietly)
        end
    end
    O-->>A: tiep tuc save
    A->>DB: INSERT/UPDATE addresses
    R->>E: CustomerAddressEdited::dispatch(record)
    E->>E: sync_with_search(record)
    R-->>S: notification + refresh table
```

### 13.4 Customer group assignment (product ↔ group với scheduling)

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff
    participant PR as ProductResource
    participant CRM as CustomerGroupRelationManager
    participant P as Product
    participant CG as CustomerGroup
    participant DB as Database

    S->>PR: mo tab Customer Groups
    PR->>CRM: render table (pivot columns: purchasable, visible)
    S->>CRM: Attach action
    CRM->>CRM: form: record select + purchasable + visible + starts_at + ends_at
    S->>CRM: submit
    CRM->>P: customerGroups().attach(groupId, pivot)
    P->>DB: INSERT customer_group_product
    CRM->>CRM: ProductCustomerGroupsUpdated::dispatch(product)
    CRM-->>S: refresh

    Note over P,DB: Truong hop tao Product moi
    S->>PR: create product
    PR->>P: Product::create()
    P->>P: bootHasCustomerGroups -> event created
    P->>CG: CustomerGroup::get() (tat ca group)
    CG-->>P: collection
    loop moi group
        P->>P: pivot = enabled=group.default, visible=group.default,<br/>starts_at=now(), ends_at=null, purchasable=group.default
    end
    P->>DB: sync(customerGroups) voi pivot
```

### 13.5 Staff login (admin panel)

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff
    participant F as Filament /lunar/login
    participant G as Guard staff
    participant P as EloquentUserProvider
    participant St as Staff
    participant M as 2FA AppAuthentication
    participant Sess as Session

    S->>F: POST email + password
    F->>G: attempt(credentials)
    G->>P: retrieveByCredentials(email)
    P->>St: query (global scope loai deleted_at != null)
    St-->>P: staff hoac null
    alt khong tim thay hoac password sai
        P-->>F: false
        F-->>S: loi "These credentials do not match our records."
    else hop le
        P->>St: validateCredentials (Hash::check)
        G->>Sess: login(staff, remember)
        opt staff co app_authentication_secret
            G->>M: yeu cau TOTP / recovery code
            M-->>F: challenge
            S->>F: nhap ma
            F->>M: verify
        end
        F->>F: canAccessPanel(panel) -> true
        F-->>S: 302 /lunar
    end
```

### 13.6 Permission check (vào resource)

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff
    participant F as Filament Panel
    participant R as BaseResource
    participant Gate as Laravel Gate
    participant M as Auth Manifest
    participant Sp as Spatie Permission
    participant DB as Database

    S->>F: GET /lunar/customers
    F->>F: middleware Authenticate (guard staff)
    alt chua login
        F-->>S: 302 /lunar/login
    end
    F->>R: registerNavigationItems()
    R->>R: hasPermission()
    alt static::$permission = null
        R-->>F: true
    else co permission
        R->>Gate: user.can('sales:manage-customers')
        Gate->>M: getPermissions().first(handle === ability)
        M->>DB: SELECT permissions WHERE guard_name = 'staff'
        DB-->>M: rows
        alt tim thay permission
            alt user.admin = true
                Gate-->>R: true (short-circuit)
            else
                Gate->>Sp: user.hasPermissionTo(ability)
                Sp->>DB: direct permissions + permissions qua roles
                DB-->>Sp: rows
                Sp-->>Gate: bool
                Gate-->>R: bool
            end
        else khong tim thay
            Gate-->>R: null -> fallback (khong co policy -> false)
        end
    end
    alt co quyen
        R-->>F: render resource
        F-->>S: 200 danh sach customer
    else khong co quyen
        R-->>F: bo qua navigation
        F-->>S: 403 (hoac khong thay menu)
    end
```

### 13.7 Customer deletion (GDPR flow)

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff
    participant R as CustomerResource
    participant C as Customer
    participant O as CustomerObserver
    participant DB as Database

    S->>R: DeleteAction
    R->>C: delete()
    C->>O: event deleting
    O->>DB: UPDATE carts SET customer_id = NULL WHERE customer_id = X
    O->>DB: UPDATE orders SET customer_id = NULL WHERE customer_id = X
    O->>DB: DELETE FROM addresses WHERE customer_id = X
    O->>DB: DELETE FROM customer_customer_group WHERE customer_id = X
    O->>DB: DELETE FROM customer_discount WHERE customer_id = X
    O->>DB: DELETE FROM customer_user WHERE customer_id = X
    O-->>C: tiep tuc
    C->>DB: DELETE FROM customers WHERE id = X
    Note over DB: order_addresses va cart_addresses VAN CON (chua PII)
    R-->>S: notification + redirect index
```

---

## 14. Flowcharts

### 14.1 Customer resolution (storefront session)

```mermaid
flowchart TD
    A[Request storefront] --> B{Session co lunar_storefront_customer?}
    B -->|Co| C[Customer::findOrFail id]
    C --> D{Tim thay?}
    D -->|Khong| E[ModelNotFoundException 404]
    D -->|Co| F[setCustomer customer]
    F --> G{Auth check va is_lunar_user?}
    G -->|Co| H{Customer thuoc user?}
    H -->|Khong| I[throw CustomerNotBelongsToUserException]
    H -->|Co| J[Tra customer]
    G -->|Khong| J
    B -->|Khong| K{Auth check?}
    K -->|Khong| L[Tra null - guest]
    K -->|Co| M{is_lunar_user user?}
    M -->|Khong| L
    M -->|Co| N[user.latestCustomer]
    N --> O{Co customer?}
    O -->|Khong| L
    O -->|Co| P[setCustomer + ghi session]
    P --> J
```

### 14.2 Cart merge policy

```mermaid
flowchart TD
    A[Cart::associate user, policy] --> B{Cart da co customer?}
    B -->|Co| C{User so huu customer do?}
    C -->|Khong| D[throw Exception Invalid user]
    C -->|Co| E[Tiep tuc]
    B -->|Khong| E
    E --> F{policy}
    F -->|merge| G[Tim userCart: whereUserId active unMerged latest]
    G --> H{Tim thay?}
    H -->|Khong| M[Gan cart.user_id va customer_id]
    H -->|Co| I{Cung id voi cart hien tai?}
    I -->|Co| M
    I -->|Khong| J[MergeCart target=cart source=userCart]
    J --> J1[DB transaction]
    J1 --> J2[Loop source lines]
    J2 --> J3{Target co line cung purchasable_id va json meta?}
    J3 -->|Co| J4[quantity cong don, meta array_merge source thang]
    J3 -->|Khong| J5[INSERT line moi copy]
    J4 --> J6
    J5 --> J6{Con line?}
    J6 -->|Co| J2
    J6 -->|Khong| J7{source.user_id?}
    J7 -->|Co| J8[target.user_id = source.user_id]
    J7 -->|Khong| J9
    J8 --> J9[source.merged_id = target.id]
    J9 --> M
    F -->|override| K[Tim userCart: whereUserId active unMerged latest]
    K --> L{Tim thay va khac cart hien tai?}
    L -->|Khong| M
    L -->|Co| L1[userCart.merged_id = userCart.id self]
    L1 --> M
    M --> N[refresh + recalculate]
    N --> O[Tra cart]
```

### 14.3 Address default rules

```mermaid
flowchart TD
    A[Address save creating/updating] --> B{shipping_default = true?}
    B -->|Khong| D
    B -->|Co| C[Tim address khac cung customer_id co shipping_default = true]
    C --> C1{Tim thay?}
    C1 -->|Khong| D
    C1 -->|Co| C2[other.shipping_default = false, saveQuietly]
    C2 --> D{billing_default = true?}
    D -->|Khong| F[Luu address]
    D -->|Co| E[Tim address khac cung customer_id co billing_default = true]
    E --> E1{Tim thay?}
    E1 -->|Khong| F
    E1 -->|Co| E2[other.billing_default = false, saveQuietly]
    E2 --> F
    F --> G[INSERT/UPDATE addresses]
    G --> H{Co customer_id?}
    H -->|Khong| I[Khong co default theo customer - chi 1 row toan cuc customer_id NULL]
    H -->|Co| J[Default duoc dam bao toi da 1 shipping va 1 billing]
```

### 14.4 CustomerGroup default uniqueness

```mermaid
flowchart TD
    A[CustomerGroup created/updated] --> B{default = true?}
    B -->|Khong| C[Khong lam gi - co the con 0 default]
    B -->|Co| D[withoutEvents]
    D --> E[UPDATE customer_groups SET default = 0 WHERE default = 1 AND id != this]
    E --> F[Chi con 1 default]
    G[CustomerGroup deleted] --> H[Khong xu ly - co the mat default]
```

---

## 15. ER diagram

```mermaid
erDiagram
    USERS {
        bigint id PK
        string name
        string email UK
        string password
        timestamp email_verified_at
    }

    CUSTOMERS {
        bigint id PK
        string title
        string first_name
        string last_name
        string company_name
        string tax_identifier
        string account_ref
        json attribute_data
        json meta
        timestamp created_at
        timestamp updated_at
    }

    CUSTOMER_GROUPS {
        bigint id PK
        string name
        string handle UK
        boolean default
        json attribute_data
        timestamp created_at
        timestamp updated_at
    }

    CUSTOMER_CUSTOMER_GROUP {
        bigint id PK
        bigint customer_id FK
        bigint customer_group_id FK
        timestamp created_at
        timestamp updated_at
    }

    CUSTOMER_USER {
        bigint id PK
        bigint customer_id FK
        bigint user_id FK
        timestamp created_at
        timestamp updated_at
    }

    CUSTOMER_GROUP_PRODUCT {
        bigint id PK
        bigint customer_group_id FK
        bigint product_id FK
        boolean enabled
        boolean visible
        boolean purchasable
        timestamp starts_at
        timestamp ends_at
        timestamp created_at
        timestamp updated_at
    }

    CUSTOMER_GROUP_DISCOUNT {
        bigint id PK
        bigint discount_id FK
        bigint customer_group_id FK
        boolean enabled
        boolean visible
        timestamp starts_at
        timestamp ends_at
    }

    CUSTOMER_DISCOUNT {
        bigint id PK
        bigint discount_id FK
        bigint customer_id FK
    }

    COLLECTION_CUSTOMER_GROUP {
        bigint id PK
        bigint collection_id FK
        bigint customer_group_id FK
        boolean enabled
        boolean visible
        timestamp starts_at
        timestamp ends_at
    }

    ADDRESSES {
        bigint id PK
        bigint customer_id FK
        bigint country_id FK
        string title
        string first_name
        string last_name
        string company_name
        string tax_identifier
        string line_one
        string line_two
        string line_three
        string city
        string state
        string postcode
        string delivery_instructions
        string contact_email
        string contact_phone
        json meta
        boolean shipping_default
        boolean billing_default
    }

    COUNTRIES {
        bigint id PK
        string name
        string iso3 UK
        string iso2 UK
        string phonecode
        string capital
        string currency
        string native
        string emoji
        string emoji_u
    }

    STATES {
        bigint id PK
        bigint country_id FK
        string name
        string code
    }

    CARTS {
        bigint id PK
        bigint user_id FK
        bigint customer_id FK
        bigint merged_id FK
        bigint currency_id FK
        bigint channel_id FK
        string coupon_code
        datetime completed_at
        datetime deleted_at
    }

    ORDERS {
        bigint id PK
        bigint user_id FK
        bigint customer_id FK
        bigint channel_id FK
        string status
        string reference UK
        boolean new_customer
        datetime placed_at
    }

    STAFF {
        bigint id PK
        boolean admin
        string first_name
        string last_name
        string email UK
        string password
        text app_authentication_secret
        text app_authentication_recovery_codes
        datetime deleted_at
    }

    ROLES {
        bigint id PK
        string name
        string guard_name
    }

    PERMISSIONS {
        bigint id PK
        string name
        string guard_name
    }

    USERS ||--o{ CUSTOMER_USER : "dang nhap"
    CUSTOMERS ||--o{ CUSTOMER_USER : "ho so"
    CUSTOMERS ||--o{ CUSTOMER_CUSTOMER_GROUP : "thuoc nhom"
    CUSTOMER_GROUPS ||--o{ CUSTOMER_CUSTOMER_GROUP : "chua"
    CUSTOMERS ||--o{ ADDRESSES : "so dia chi"
    COUNTRIES ||--o{ ADDRESSES : "quoc gia"
    COUNTRIES ||--o{ STATES : "tinh bang"
    CUSTOMERS ||--o{ CARTS : "so huu"
    USERS ||--o{ CARTS : "phien"
    CUSTOMERS ||--o{ ORDERS : "lich su"
    USERS ||--o{ ORDERS : "dat hang"
    CUSTOMER_GROUPS ||--o{ CUSTOMER_GROUP_PRODUCT : "availability"
    CUSTOMER_GROUPS ||--o{ CUSTOMER_GROUP_DISCOUNT : "discount"
    CUSTOMER_GROUPS ||--o{ COLLECTION_CUSTOMER_GROUP : "collection"
    CUSTOMERS ||--o{ CUSTOMER_DISCOUNT : "discount rieng"
    STAFF }o--o{ ROLES : "model_has_roles"
    ROLES }o--o{ PERMISSIONS : "role_has_permissions"
    STAFF }o--o{ PERMISSIONS : "model_has_permissions"
```

**Ghi chú ER:**
- `USERS` là bảng của app, **không** do Lunar tạo. Kiểu `id` phụ thuộc `lunar.database.users_id_type`.
- `STAFF`, `ROLES`, `PERMISSIONS` là **hệ tách biệt hoàn toàn** với `USERS` (guard `staff` vs `web`).
- `CUSTOMER_GROUP_PRODUCT` là bảng **duy nhất** trong nhóm pivot có `purchasable`.
- Không có FK từ `ADDRESSES.state` → `STATES` (chỉ text).

---

## 16. Edge cases

| # | Tình huống | Hành vi thực tế | Đánh giá / khuyến nghị rebuild |
|---|---|---|---|
| **E1** | Guest thêm hàng → login, đã có cart cũ | `AssociateUser` policy `merge`: lines cart cũ **cộng dồn** vào cart guest; cart cũ `merged_id = cart guest id`; địa chỉ cart cũ **không** copy | ✔ Hợp lý. Nhưng địa chỉ guest thắng — nếu user đã nhập địa chỉ ở cart cũ, phải nhập lại. Rebuild: nên ưu tiên địa chỉ cart có nhiều dữ liệu hơn |
| **E2** | Guest login, cart cũ đã có order placed | `scopeActive` loại cart cũ → **không merge**, cart guest chỉ được gán `user_id`/`customer_id` | ✔ Đúng (không merge vào cart đã checkout). Nhưng user mất cart cũ (vẫn active? không — đã placed) |
| **E3** | Guest login, policy `override` | Cart cũ `merged_id = chính id nó` (self) → biến mất khỏi `unMerged()`. Lines cart cũ **mất** (không xoá, nhưng không truy cập qua query chuẩn) | ⚠ Dữ liệu "mồ côi". Rebuild nên có `override_reason`/`superseded_by` rõ ràng |
| **E4** | User có nhiều Customer | `latestCustomer()` = `created_at DESC, id DESC` → customer **mới gắn gần nhất**. Cart/order mới luôn gắn customer mới nhất | ⚠ Không có UI chọn customer active. Storefront phải `StorefrontSession::setCustomer()` để override. Rebuild nên có `active_customer_id` trên user |
| **E5** | User login, session đang trỏ customer **không thuộc** user | `StorefrontSessionManager::initCustomer` → `setCustomer` → **throw** `CustomerNotBelongsToUserException` (500 nếu không catch) | ⚠ Nên catch và fallback `latestCustomer()` |
| **E6** | Customer bị xoá nhưng còn order | `orders.customer_id = NULL`; order vẫn truy cập được; `order_addresses` còn PII | ⚠ Xem §11.2. Không thể báo cáo "đơn của khách X" sau khi xoá |
| **E7** | Customer bị xoá, cart còn | `carts.customer_id = NULL`; cart vẫn dùng được (guest cart) | ✔ |
| **E8** | Không có CustomerGroup nào `default = 1` | `CustomerGroup::getDefault()` → `null`. `StorefrontSessionManager::initCustomerGroups` → `setCustomerGroup(null)` → **TypeError** (tham số không nullable!) | **BUG thực sự.** `setCustomerGroup(CustomerGroupContract $customerGroup)` không nhận null. → **500**. Rebuild phải xử lý: tạo default group tự động hoặc cho phép rỗng |
| **E9** | Xoá group default duy nhất | Không có observer xử lý → **0 default** → dính E8 | ⚠ Admin chặn xoá nếu còn customer, nhưng group rỗng vẫn xoá được → E8 |
| **E10** | Address không có country | Hợp lệ (`country_id` nullable). Tax resolution: `GetTaxZone` fallback postcode → state → country → `TaxZone::getDefault()` | ✔ Nhưng nếu không có default tax zone → không tính thuế |
| **E11** | Address không có customer (`customer_id = null`) | Hợp lệ. `AddressObserver` so sánh `whereCustomerId(null)` → `IS NULL` → các address mồ côi unset chéo nhau | ⚠ Nên chặn `customer_id = null` ở app level |
| **E12** | 2 address cùng `shipping_default = true` do insert thẳng DB | Observer chỉ unset **1** row (`->first()`) → vẫn còn ≥1 trùng | ⚠ Cần unique partial index hoặc job dọn dữ liệu |
| **E13** | Permission denied khi vào resource | Navigation item **bị ẩn**; truy cập trực tiếp URL → Filament trả **403** (qua `can()`/`canAccess`) | ✔ |
| **E14** | Staff `admin = true` | Bỏ qua mọi permission (`Gate::after` short-circuit). Không thể sửa `admin` qua UI | ✔ Nhưng không có "khoá" chống xoá admin cuối cùng |
| **E15** | Staff bị xoá (soft) | Không login được (global scope). Roles/permissions vẫn còn trong pivot | ⚠ Nên cascade detach hoặc giữ để restore |
| **E16** | Permission không tồn tại trong manifest | `Gate::after` trả `null` → Gate fallback → **false** (không có policy) | ✔ Fail-closed |
| **E17** | `is_lunar_user` trên class implement interface nhưng không `use` trait | Trả **false** → cart không merge, session không resolve customer | **BUG tiềm ẩn** — xem §3.4 |
| **E18** | `lunar.cart_session.auto_create = true` + login | `CartSession::current()` tạo cart mới **trước** khi associate → merge vào cart rỗng | ⚠ Tốn 1 INSERT vô ích mỗi login. Rebuild: check `user_id` trước khi auto-create |
| **E19** | Logout | `CartSession::forget()` → **soft delete cart** (`delete_on_forget = true`) | ⚠ Mất giỏ hàng khi logout. Rebuild: cân nhắc `false` |
| **E20** | Merge 2 line cùng purchasable, meta khác thứ tự key | Không gộp (JSON string khác) → 2 line | ⚠ Nên so sánh meta **deep-equal** không phụ thuộc thứ tự key |
| **E21** | Merge 2 line cùng `purchasable_id` nhưng khác `purchasable_type` | **Gộp sai** (không so type) | **BUG** — rebuild phải so cả type |
| **E22** | Merge cart với chính nó | `if ($target->id == $source->id) return $target;` → no-op | ✔ |
| **E23** | Attach trùng customer cho user | Pivot không unique → 2 row. `latestCustomer()` vẫn đúng (1 customer) nhưng `customers()->count()` sai | ⚠ Thêm unique index |
| **E24** | Customer không thuộc group nào | `PricingManager` fallback `[CustomerGroup::getDefault()]` → giá retail | ✔ |
| **E25** | `handle` customer group trùng | DB unique → `QueryException` (admin form chặn trước bằng `unique()`) | ✔ |
| **E26** | `handle` group đổi sau khi đã có session | Session lưu handle cũ → `whereIn('handle', [...])` trả **rỗng** → `setCustomerGroups(empty)` | ⚠ Nên lưu id hoặc có migration session |
| **E27** | Currency code bị xoá khi session còn | `Currency::where('code',$code)->firstOrFail()` → **404** | ⚠ Nên fallback default |
| **E28** | Channel handle bị xoá khi session còn | `firstOrFail()` → **404** | ⚠ Nên fallback default |
| **E29** | `title` null nhưng admin form required | Không tạo được qua admin; tạo được qua code/import | ⚠ Không nhất quán |
| **E30** | Customer `meta` chứa key trùng field searchable (`name`, `company_name`) | `toSearchableArray` merge `...$model->meta` **sau** các field chuẩn → **meta ghi đè** field chuẩn | **BUG** — rebuild phải whitelist meta keys |

---

## 17. Events & extension points

### 17.1 Model events (Eloquent)

| Model | Event | Handler | Tác dụng |
|---|---|---|---|
| `Customer` | `deleting` | `CustomerObserver::deleting` | Null FK carts/orders, xoá addresses, detach 3 pivot |
| `CustomerGroup` | `created`, `updated` | `CustomerGroupObserver::ensureOnlyOneDefault` | Đảm bảo 1 default |
| `CustomerGroup` | `deleted`, `forceDeleted` | no-op | — |
| `Address` | `creating`, `updating` | `AddressObserver::ensureOnlyOneDefaultShipping/Billing` | Đảm bảo 1 default/customer |
| `Product`/`Collection`/`Discount` | `created` | `HasCustomerGroups::bootHasCustomerGroups` | Auto-sync tất cả customer group với pivot |

Đăng ký observer: `packages/core/src/LunarServiceProvider.php:334-354`.

### 17.2 Laravel auth events

| Event | Listener | Tác dụng |
|---|---|---|
| `Illuminate\Auth\Events\Login` | `CartSessionAuthListener::login` | Merge/restore cart |
| `Illuminate\Auth\Events\Logout` | `CartSessionAuthListener::logout` | Forget + soft delete cart |

Đăng ký: `LunarServiceProvider.php:280-289`.

### 17.3 Admin events

| Event | Dispatch từ | Payload | Side effect |
|---|---|---|---|
| `Lunar\Admin\Events\CustomerAddressEdited` | `AddressRelationManager` EditAction `->after()` | `Model $model` (Address) | `sync_with_search($model)` |
| `Lunar\Admin\Events\CustomerUserEdited` | `UserRelationManager` EditAction `->after()` | `Model $model` (User) | `sync_with_search($model)` |
| `Lunar\Admin\Events\ProductCustomerGroupsUpdated` | `CustomerGroupRelationManager` attach/edit | `Model $model` (Product) | `sync_with_search($model)` |

Đăng ký listener: `LunarPanelProvider::boot()` — `Event::listen([...], fn ($event) => sync_with_search($event->model))`.

### 17.4 Jobs

| Job | Kích hoạt | Tác dụng |
|---|---|---|
| `Lunar\Jobs\Orders\MarkAsNewCustomer` | Order creation pipeline | Set `orders.new_customer = !previousOrder` dựa trên `order_addresses.contact_email` của các order trước (billing, `placed_at` < order hiện tại) |

Logic (`packages/core/src/Jobs/Orders/MarkAsNewCustomer.php:49-80`):
```php
$billingAddress = $order->billingAddress;
if (!$billingAddress) return;

$previousOrder = OrderAddress::where('order_id','!=',$order->id)
    ->whereType('billing')
    ->whereContactEmail($billingAddress->contact_email)
    ->whereNotNull('contact_email')
    ->join(orders, 'orders.id', '=', 'order_id')
    ->where('placed_at', '<', $order->placed_at ?: $order->created_at)
    ->first();

$order->new_customer = ! $previousOrder;
$order->saveQuietly();
```
- `tries = 1` (không retry).
- Nếu không có billing address → **không set** (giữ giá trị cũ).
- Nếu `contact_email` null → không match → coi là new customer.

### 17.5 Extension points

| Extension point | Cách dùng | File |
|---|---|---|
| **ModelManifest** | `ModelManifest::register(Contracts\Customer::class, MyCustomer::class)` | `Lunar\Facades\ModelManifest` |
| **`lunar.cart.auth_policy`** | `'merge'` hoặc `'override'` | `packages/core/config/cart.php:48` |
| **`lunar.cart.actions.associate_user`** | Override class `AssociateUser` | `Cart.php:519` (config key **chưa** có trong file config — thêm vào là được) |
| **`lunar.cart.actions.add_address`** | Override `AddAddress` | `Cart.php:547` |
| **`lunar.cart.validators.add_address`** | Thêm validator cho address | `Cart.php:543` |
| **`lunar.cart_session.session_key`** | Đổi key session cart | `config/cart_session.php:12` |
| **`lunar.cart_session.auto_create`** | Tự tạo cart | `:24` |
| **`lunar.cart_session.allow_multiple_orders_per_cart`** | Cho 1 cart nhiều order | `:37` |
| **`lunar.cart_session.delete_on_forget`** | Xoá cart khi logout | `:47` |
| **`lunar.database.table_prefix`** | Prefix bảng (default `lunar_`) | `config/database.php:7` |
| **`lunar.database.users_id_type`** | `bigint`/`int`/`uuid` | `:29` |
| **`lunar.database.connection`** | Connection riêng | `:5` |
| **`lunar.search.indexers`** | Map model → indexer | `config/search.php:60-67` |
| **`HasMacros`** | `Customer::macro('foo', fn() => ...)` | trait trên mọi model Lunar |
| **`LunarPanel::extensions([...])`** | Mở rộng Resource/Page/RelationManager | `LunarPanelManager::extensions()` |
| **`LunarPanel::useRoleAsAdmin('supervisor')`** | Thêm role được coi là admin | `LunarPanelManager.php:381-386` |
| **`LunarPanel::forceTwoFactorAuth()` / `disableTwoFactorAuth()`** | Bắt buộc/tắt 2FA | `:219-231` |
| **`LunarPanel::panel(fn (Panel $p) => $p->...)`** | Tuỳ biến panel | `:207-212` |
| **`LunarAccessControl::useRoleAsAdmin()`** | Như trên (facade) | `Auth/Manifest.php:156-171` |
| **`Gate::after`** | App có thể đăng ký thêm rule | `LunarPanelProvider.php:162` |
| **`Addressable`** | Object tự định nghĩa `only()` làm địa chỉ | `Base/Addressable.php` |
| **`LunarUser`** | Object tự định nghĩa `customers/carts/latestCustomer/orders` | `Base/LunarUser.php` |
| **`HasCustomerGroups::getExtraCustomerGroupPivotValues()`** | Thêm pivot value khi auto-sync | `Base/Traits/HasCustomerGroups.php:22` |
| **`LogsActivity::addActivitylogExcept()`** | Loại field khỏi activity log | `Base/Traits/LogsActivity.php:28-33` |

### 17.6 Hooks của admin page (CallsHooks)

| Hook | Page |
|---|---|
| `beforeCreate`, `beforeCreation`, `afterCreation` | `BaseCreateRecord` |
| `beforeFill`, `beforeSave`, `beforeUpdate`, `afterUpdate` | `BaseEditRecord` |

Dùng qua `LunarPanel::extensions([CustomerResource::class => MyExtension::class])`.

---

## 18. Open questions & discrepancies (tổng hợp)

### 18.1 Discrepancies với yêu cầu phân tích

| # | Yêu cầu nói | Thực tế code | Ảnh hưởng rebuild |
|---|---|---|---|
| 1 | `CustomerGroup.enabled` | **Không có**. Chỉ `default`. `enabled` là pivot flag | Không implement field `enabled` trên group |
| 2 | `Address.state_id` | **Không có**. Chỉ `state` (string) | Không có FK tới `states`; tax theo state phải match tên |
| 3 | `Country.postcode_required` | **Không có** | Không có validation postcode theo country |
| 4 | `user_permissions` table | **Không có migration**. Model tồn tại nhưng chết | Bỏ qua hoặc tạo bảng rỗng |
| 5 | Customer/Address soft delete | **Không có**. Hard delete | Phải implement cascade thủ công (đã có observer) |
| 6 | `Customer.toArray()` / `Address.toArray()` custom | **Không override**. Dùng Eloquent mặc định. Copy address dùng `only($fillableAttributes)` | Implement `Pick(keys)` thay vì `toArray()` |
| 7 | `is_lunar_user` check interface | Check **trait** `Lunar\Base\Traits\LunarUser` | Phải `use` trait, không chỉ `implements` |
| 8 | `Address.state_id` trong `AddAddress::fillableAttributes` | Không có; có `state` | |
| 9 | `customer_group_product` có `purchasable` | ✔ Có | |
| 10 | `CustomerGroup` có `enabled` | ✘ | |

### 18.2 Câu hỏi cần product owner quyết định

1. **PII sau khi xoá customer:** giữ `order_addresses`/`cart_addresses` (Lunar-like) hay anonymize (GDPR-strict)?
2. **Auto-gán default customer group** cho customer mới? Lunar **không** làm.
3. **Logout có nên xoá cart?** Lunar mặc định **có** (`delete_on_forget = true`).
4. **User có nhiều Customer:** có cần UI "chọn customer active" không? Lunar chỉ có `latestCustomer()`.
5. **`override` policy:** giữ sentinel `merged_id = id` hay thay bằng `superseded_by` + `status`?
6. **Permission model:** giữ Spatie (role + direct permission + admin bypass) hay đơn giản hoá?
7. **`admin` flag trên Staff:** cho phép sửa qua UI không? Lunar **khoá** (disabled toggle).
8. **Chặn xoá admin cuối cùng?** Lunar **không** chặn.
9. **Unique index trên pivot:** thêm `UNIQUE(customer_id, customer_group_id)`, `UNIQUE(customer_id, user_id)`, `UNIQUE(customer_group_id, product_id)`?
10. **Address default:** có cần unique partial index `WHERE shipping_default = 1` theo customer không?
11. **Merge meta:** deep-equal (bỏ qua thứ tự key) hay JSON string (Lunar)?
12. **Merge line:** có so `purchasable_type` không? (Lunar **không** — bug)
13. **Customer `title` required?** DB nullable, admin required. Chọn 1.
14. **`meta` trong search index:** whitelist key hay cho phép ghi đè field chuẩn (Lunar cho phép — bug)?
15. **2FA bắt buộc cho admin?** Lunar mặc định optional.

### 18.3 Checklist implement cho rebuild

**Data layer**
- [ ] `customers` (id, title?, first_name, last_name, company_name?, tax_identifier?, account_ref?, attribute_data json?, meta json?, timestamps)
- [ ] `customer_groups` (id, name, handle UNIQUE, default bool index, attribute_data json?, timestamps)
- [ ] `customer_customer_group` (id, customer_id FK, customer_group_id FK, timestamps, **UNIQUE pair**)
- [ ] `customer_user` (id, customer_id FK, user_id FK theo `users_id_type`, timestamps, **UNIQUE pair**)
- [ ] `customer_group_product` (id, customer_group_id, product_id, enabled, visible, purchasable, starts_at, ends_at, timestamps, **UNIQUE pair**)
- [ ] `customer_group_discount` (id, discount_id, customer_group_id, enabled, visible, starts_at, ends_at, timestamps)
- [ ] `customer_discount` (id, discount_id, customer_id, timestamps)
- [ ] `collection_customer_group` (id, collection_id, customer_group_id, enabled, visible, starts_at, ends_at, timestamps)
- [ ] `addresses` (đầy đủ 21 cột, **không** state_id, **không** deleted_at)
- [ ] `countries` (iso3 UNIQUE, iso2 UNIQUE nullable, phonecode, capital?, currency, native?, emoji, emoji_u)
- [ ] `states` (country_id? FK, name, code)
- [ ] `staff` (admin, first_name, last_name, email UNIQUE, email_verified_at?, password, remember_token?, app_authentication_secret?, app_authentication_recovery_codes?, timestamps, deleted_at)
- [ ] `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions` (Spatie schema, guard `staff`)

**Domain layer**
- [ ] `Customer` entity + `fullName` + 7 relations
- [ ] `CustomerGroup` entity + `getDefault()` (memoized) + 5 relations
- [ ] `Address` entity + `Addressable.only()` + 2 relations
- [ ] `Country`/`State` reference data
- [ ] `LunarUser` interface + trait (customers, carts, latestCustomer, orders)
- [ ] `is_lunar_user()` check (interface **và** trait)

**Behaviour**
- [ ] `CustomerObserver.deleting` (null FK carts/orders, delete addresses, detach 3 pivot)
- [ ] `CustomerGroupObserver` (single default)
- [ ] `AddressObserver` (single default shipping/billing per customer)
- [ ] `HasCustomerGroups.boot` (auto-sync on create) + `getExtraCustomerGroupPivotValues` hook
- [ ] `scopeCustomerGroup` (enabled OR visible, time window)
- [ ] `scheduleCustomerGroup` / `unscheduleCustomerGroup`
- [ ] `StorefrontSessionManager` (4 session keys, init order, `setCustomer` validation)
- [ ] `CartSessionManager` (current/fetchOrCreate/associate/use/createNewCart)
- [ ] `AssociateUser` (merge/override)
- [ ] `MergeCart` (line matching, qty sum, meta merge, merged_id)
- [ ] `AddAddress` (delete by type, force type, copy fillable)
- [ ] `CartSessionAuthListener` (login/logout)

**Admin**
- [ ] Staff guard + provider + Filament panel `/lunar`
- [ ] `Staff` model (2FA, SoftDeletes, HasRoles, fullName)
- [ ] `Auth\Manifest` (roles, permissions, grouped, admin roles)
- [ ] `Gate::after` permission bridge
- [ ] `EnsureBaseRolesAndPermissions` seed (9 permissions, 2 roles, rename legacy)
- [ ] `CustomerResource` + 4 pages + 3 relation managers + stats widget
- [ ] `CustomerGroupResource` + 3 pages + delete protection
- [ ] `StaffResource` + 4 pages (incl. AccessControl matrix) + `PermissionSelector`
- [ ] `GravatarProvider`
- [ ] `lunar:create-admin` command

**Tests tối thiểu**
- [ ] fullName với title null / rỗng first / rỗng last
- [ ] latestCustomer với nhiều customer cùng timestamp
- [ ] Customer delete: carts/orders null FK, addresses xoá, pivot detach
- [ ] CustomerGroup: chỉ 1 default sau create/update
- [ ] Address: chỉ 1 shipping default, 1 billing default
- [ ] HasCustomerGroups: auto-sync khi tạo Product với group default/không default
- [ ] scopeCustomerGroup: enabled/visible OR, time window, blank → no filter
- [ ] AssociateUser: merge, override, cart đã có order → không merge
- [ ] MergeCart: gộp line cùng meta, tách line khác meta, cộng quantity, meta source thắng
- [ ] AddAddress: override theo type, copy từ Addressable, copy từ array
- [ ] StorefrontSession: init 4 key, setCustomer throw khi không thuộc user
- [ ] CartSessionAuthListener: login merge, logout soft delete theo config
- [ ] Permission: admin bypass, role permission, direct permission, permission không tồn tại → false
- [ ] CustomerGroup delete bị chặn khi còn customer
