# 02 — CATALOG DOMAIN (Lunar PHP) — Đặc tả BA đầy đủ

> **Phạm vi:** Product, ProductVariant, ProductType, Attribute, AttributeGroup, Collection, CollectionGroup, Brand, ProductOption, ProductOptionValue, ProductAssociation, Media, Url (SEO), Tag, Channel, Language, CustomerGroup↔Product.
>
> **Nguồn:** `packages/core/src/Models/*`, `packages/core/src/Base/**`, `packages/core/src/Actions/Collections/*`, `packages/core/src/Jobs/{Products,Collections}/*`, `packages/core/src/Observers/*`, `packages/core/src/Search/*`, `packages/core/config/{products,media,urls,search,database}.php`, `packages/core/database/migrations/*`, `packages/core/database/factories/*`, `packages/admin/src/**` (validation + UI flow), `packages/core/src/Console/InstallLunar.php` (default seed data), `tests/core/**`.
>
> **Lưu ý về `.ba/db_schema.json`:** file này là snapshot **cũ** (Lunar 1.x). Ví dụ `products.brand` (string) đã bị thay bằng `products.brand_id` (FK) ở migration `2022_08_09_100002`; `prices.tier` đã đổi thành `prices.min_quantity` ở `2024_01_31_100000`; `channelables.published_at` đã đổi thành `starts_at` ở `2022_01_18_100000`; `product_variants` thiếu `attribute_data`, `min_quantity`, `quantity_increment`; `collections` thiếu `_lft/_rgt/parent_id`. **Migrations là nguồn sự thật** cho spec này.

---

## 0. Quy ước chung

### 0.1 Table prefix & morph map

| Khái niệm | Giá trị | Nguồn |
|---|---|---|
| Table prefix | `lunar_` (config `lunar.database.table_prefix`) | `config/database.php:7` |
| Morph prefix | `null` (config `lunar.database.morph_prefix`) | `config/database.php:18` |
| Connection | `null` = default connection | `config/database.php:5` |
| Morph key của Product | `product` | `Base/ModelManifest::getMorphMapKey()` = `Str::snake(class_basename)` + prefix |
| Morph key của ProductVariant | `product_variant` | nt |
| Morph key của Collection | `collection` | nt |
| Morph key của Brand | `brand` | nt |
| Morph key của ProductOption | `product_option` | nt |
| Morph key của ProductOptionValue | `product_option_value` | nt |
| Morph key của Customer / CustomerGroup | `customer` / `customer_group` | nt |

`BaseModel::__construct()` tự set table = `prefix + getTable()` và set connection nếu config có (`Base/BaseModel.php:16-25`).

`HasModelExtending::morphName()` = `(new (static::modelClass()))->getMorphClass()` — tra `Relation::morphMap()` (`Base/Traits/HasModelExtending.php:179-195`).

### 0.2 Kiểu dữ liệu tiền & measurement

- Mọi giá là **int minor units** (`DataTypes/Price.php:16-26` — ném `InvalidDataTypeValueException` nếu không phải int).
- `Currency.factor = 10^decimal_places`.
- Dimensions lưu dạng `decimal(10,4)` + unit string; accessor trả `MeasurementConverter`.

### 0.3 Attribute `attribute_type` / `attributable_type`

`Attribute.attribute_type` và `AttributeGroup.attributable_type` lưu **morph key** (`product`, `product_variant`, `collection`, `brand`, `customer`, `customer_group`). `AttributeManifest::$baseTypes` = `[Product, ProductVariant, Collection, Customer, Brand, CustomerGroup]` (`Base/AttributeManifest.php:24-32`).

---

## 1. Actors & Entry Points

| Actor | Entry point | Auth |
|---|---|---|
| Storefront visitor | Eloquent query + `scopeChannel()`, `scopeCustomerGroup()`, `scopeStatus()` | public |
| Storefront visitor | `ProductVariant::isPurchasable()`, `canBeFulfilledAtQuantity()` qua `Validation\CartLine\*` | public |
| Storefront visitor | `Url::whereSlug()->first()->element` (route resolution do app tự implement) | public |
| Admin (staff) | Filament `ProductResource` (permission `catalog:manage-products`) | `lunar:admin` guard |
| Admin (staff) | `CollectionResource` (`catalog:manage-collections`), `CollectionGroupResource`, `BrandResource`, `ProductTypeResource`, `AttributeGroupResource`, `ProductOptionResource`, `ProductVariantResource` | nt |
| System (console) | `php artisan lunar:install` — seed Channel/Language/CustomerGroup/CollectionGroup/TaxClass/ProductType/Attributes | CLI |
| System (console) | `php artisan lunar:search:index {models?*}` `--ignore --refresh --flush` | CLI |
| System (queue) | `Jobs\Products\Associations\Associate/Dissociate`, `Jobs\Collections\UpdateProductPositions`, `Jobs\Collections\RebuildCollectionTree`, `Jobs\SyncTags` | queue worker |
| System (observer) | `ProductObserver`, `CollectionObserver`, `UrlObserver`, `ProductVariantObserver`, `ProductOptionObserver`, `ProductOptionValueObserver`, `ChannelObserver`, `LanguageObserver`, `MediaObserver` | Eloquent events |

---

## 2. Data Model — bảng & cột

> Tất cả bảng có prefix `lunar_` (trừ `media` của Spatie). Cột `id` là `bigIncrements` trừ khi ghi chú.

### 2.1 `products`

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint PK AI | |
| `brand_id` | FK → `brands.id`, **nullable** | thêm ở `2022_08_09_100002`; cột `brand` (string) cũ đã bị drop |
| `product_type_id` | FK → `product_types.id`, **NOT NULL** | `2021_07_29_100020` |
| `status` | string, **indexed** | xem §3.2 |
| `attribute_data` | json, NOT NULL | cast `AsAttributeData` |
| `created_at`/`updated_at` | timestamp nullable | |
| `deleted_at` | timestamp nullable | SoftDeletes |

Index: `status`, `brand_id` (FK), `product_type_id` (FK).

### 2.2 `product_variants`

| Cột | Kiểu | Default | Ghi chú |
|---|---|---|---|
| `id` | bigint PK AI | | |
| `product_id` | FK → `products.id` | | NOT NULL |
| `tax_class_id` | FK → `tax_classes.id` | | NOT NULL |
| `attribute_data` | json nullable | null | `2022_01_12_100001` |
| `tax_ref` | string nullable, indexed | null | |
| `unit_quantity` | int unsigned, indexed | 1 | |
| `quantity_increment` | int unsigned, indexed | 1 | `2023_12_18_100000` |
| `min_quantity` | int unsigned, indexed | 1 | `2023_12_18_100000` |
| `sku` | string nullable, indexed | null | |
| `gtin` | string nullable, indexed | null | |
| `mpn` | string nullable, indexed | null | |
| `ean` | string nullable, indexed | null | |
| `length_value` | decimal(10,4) nullable indexed | 0 | macro `dimensions()` |
| `length_unit` | string nullable | `mm` | |
| `width_value` / `width_unit` | nt | 0 / `mm` | |
| `height_value` / `height_unit` | nt | 0 / `mm` | |
| `weight_value` / `weight_unit` | nt | 0 / **`kg`** | `2025_12_14_215636` đổi default weight_unit từ `mm` → `kg` |
| `volume_value` / `volume_unit` | nt | 0 / `mm` | |
| `shippable` | boolean, indexed | `true` | |
| `stock` | int, indexed | 0 | |
| `backorder` | int, indexed | 0 | |
| `purchasable` | string, indexed | `always` | xem §4.4 |
| `created_at`/`updated_at` | timestamp | | |
| `deleted_at` | timestamp | | SoftDeletes |

`dimensions()` macro (`LunarServiceProvider.php:399-414`): mỗi cột `{name}_value` = `decimal(10,4)->default(0)->nullable()->index()`, `{name}_unit` = `string()->default('mm'|'kg')->nullable()`.

### 2.3 `product_types`
`id`, `name` (string), timestamps.

### 2.4 `attribute_groups`
`id`, `attributable_type` (string, indexed), `name` (json), `handle` (string, **unique**), `position` (int, indexed), timestamps.

### 2.5 `attributes`
`id`, `attribute_type` (string, indexed), `attribute_group_id` (FK), `position` (int, indexed), `name` (json), `description` (json, nullable — `2024_01_11`), `handle` (string), `section` (string, **nullable** — `2023_09_21`), `type` (string, indexed), `required` (bool), `default_value` (string, nullable), `configuration` (json), `system` (bool), `searchable` (bool, default **true**, indexed), `filterable` (bool, default **false**, indexed), `validation_rules` (string, nullable), timestamps.
**Unique:** `(attribute_type, handle)`.

### 2.6 `attributables` (pivot đa hình)
`id`, `attributable_type`+`attributable_id` (morphs, indexed), `attribute_id` (FK), timestamps.

### 2.7 `collections`
`id`, `collection_group_id` (FK), `_lft` (int), `_rgt` (int), `parent_id` (int nullable) — bộ ba nested set có index, `type` (string, default `static`, indexed), `attribute_data` (json), `sort` (string, default `custom`, indexed), timestamps, `deleted_at`.

### 2.8 `collection_groups`
`id` (bigIncrements), `name` (string), `handle` (string, **unique** từ `2024_05_25`), timestamps.

### 2.9 `collection_product`
`id`, `collection_id` (FK), `product_id` (FK), `position` (int, default **1**, indexed), timestamps.

### 2.10 `collection_customer_group`
`id`, `collection_id` (FK), `customer_group_id` (FK), `enabled` (bool default false, indexed), `starts_at` (timestamp nullable, indexed), `ends_at` (timestamp nullable, indexed) — từ macro `scheduling()`, `visible` (bool default true, indexed), timestamps.
**Không có `purchasable`.**

### 2.11 `brands`
`id`, `name` (string), `attribute_data` (json nullable — `2023_08_16`), timestamps.

### 2.12 `brand_collection`
`id`, `brand_id` (FK), `collection_id` (FK), timestamps.

### 2.13 `brand_discount`
`id`, `brand_id` (FK, cascade delete), `discount_id` (FK, cascade delete), `type` (string(20), default `limitation` — `2023_10_06`), timestamps.

### 2.14 `collection_discount`
`id`, `discount_id` (FK cascade), `collection_id` (FK cascade), `type` (string(20), default `limitation`), timestamps.

### 2.15 `product_options`
`id` (bigIncrements), `name` (json), `label` (json nullable — `2023_05_26`), `handle` (string nullable, **index thường** — unique đã bị drop ở `2024_01_24`), `shared` (bool default **false**, indexed — `2024_01_16_100030`, backfill toàn bộ = true), `meta` (jsonb nullable — `2025_11_12`), timestamps.
**`position` đã bị xoá** khỏi bảng này (`2024_01_16_100020`), chuyển sang pivot `product_product_option.position`.

### 2.16 `product_option_values`
`id` (bigIncrements), `product_option_id` (FK), `name` (json), `position` (int default 0, indexed), `meta` (jsonb nullable), timestamps.

### 2.17 `product_option_value_product_variant`
`id` (bigIncrements), `value_id` (FK → `product_option_values.id`), `variant_id` (FK → `product_variants.id`), timestamps. **Không có cột `position`.**

### 2.18 `product_product_option`
`id`, `product_id` (FK), `product_option_id` (FK), `position` (smallint, indexed), **không có timestamps**.
**Unique** `(product_id, product_option_id)` từ `2026_04_30_100000` (migration tự dedupe: xoá mọi row có `id > MIN(id)` trong cùng cặp).

### 2.19 `product_associations`
`id`, `product_parent_id` (FK → products), `product_target_id` (FK → products), `type` (string, indexed), timestamps.

### 2.20 `urls`
`id` (bigIncrements), `language_id` (FK), `element_type`+`element_id` (morphs, indexed), `slug` (string, indexed), `default` (bool default false, indexed), timestamps.
**Không có unique index trên `slug`** — uniqueness do `UrlGenerator` + validation admin đảm bảo.

### 2.21 `tags` / `taggables`
`tags`: `id` (bigIncrements), `value` (string, indexed), timestamps.
`taggables`: `id` (bigIncrements), `tag_id` (FK), `taggable_type`+`taggable_id` (morphs), timestamps.

### 2.22 `channels`
`id`, `name`, `handle` (string, **unique**), `default` (bool default false, indexed), `url` (string nullable), timestamps, `deleted_at`.

### 2.23 `channelables`
`id`, `channel_id` (FK), `channelable_type`+`channelable_id` (morphs), `enabled` (bool default **false**), `starts_at` (datetime nullable, indexed — đổi tên từ `published_at`), `ends_at` (datetime nullable, indexed), timestamps.

### 2.24 `languages`
`id`, `code` (string, **unique**), `name` (string), `default` (bool default false, indexed), timestamps.

### 2.25 `media` (Spatie, **không prefix**)
`id`, `model_type`+`model_id` (morphs), `uuid` (uuid unique nullable), `collection_name`, `name`, `file_name`, `mime_type` nullable, `disk`, `conversions_disk` nullable, `size` (bigint unsigned), `manipulations` json, `custom_properties` json, `generated_conversions` json, `responsive_images` json, `order_column` (int unsigned nullable, indexed), timestamps nullable.
Migration chỉ tạo nếu **chưa tồn tại** (`if (! Schema::hasTable('media'))`).

### 2.26 `media_product_variant`
`id`, `media_id` (FK → `media.id`, **cascade delete**), `product_variant_id` (FK → `product_variants.id`, **cascade delete**), `primary` (bool default false, indexed), `position` (smallint default 1, indexed), timestamps.

### 2.27 `assets`
`id`, timestamps. `Asset::file()` = `morphOne(config('media-library.media_model'), 'model')`.

### 2.28 `customer_group_product`
`id`, `customer_group_id` (FK), `product_id` (FK), `enabled` (bool default false, indexed), `starts_at` (timestamp nullable, indexed), `ends_at` (timestamp nullable, indexed), `visible` (bool default **true**, indexed), `purchasable` (bool default **true**, indexed), timestamps.

---

## 3. PRODUCT

### 3.1 Cấu trúc model

`Lunar\Models\Product extends BaseModel implements Contracts\Product, HasThumbnailImage, SpatieHasMedia`

Traits: `HasChannels, HasCustomerGroups, HasFactory, HasMacros, HasMedia, HasTags, HasTranslations, HasUrls, LogsActivity, Searchable, SoftDeletes`.

```php
protected $fillable = ['attribute_data', 'product_type_id', 'status', 'brand_id'];
protected $casts    = ['attribute_data' => AsAttributeData::class];
```

### 3.2 `status` — state machine

| Giá trị | Ý nghĩa | Có trong code? |
|---|---|---|
| `draft` | Chưa publish. Variant **không** purchasable. | ✅ (admin radio, `ProductVariant::isPurchasable()`) |
| `published` | Đang bán. | ✅ |
| `archived` | **KHÔNG tồn tại** trong code Lunar. | ❌ |
| `deleted` | **Không phải status** — là trạng thái `deleted_at != null` (SoftDeletes). Admin hiển thị badge `deleted` bằng `getStateUsing(fn ($record) => $record->deleted_at ? 'deleted' : $record->status)` (`ProductResource.php:317-322`). | ✅ (derived) |

```
[*] --> draft : create (default do admin form)
draft --> published : EditProduct > update_status
published --> draft : EditProduct > update_status
draft --> deleted : DeleteAction (soft delete)
published --> deleted : DeleteAction
deleted --> draft : RestoreAction (deleted_at = null, status giữ nguyên)
deleted --> [*] : ForceDeleteAction
```

**Business rule:** `status` **không** được validate ở tầng core — chỉ là string. Admin chỉ cho phép 2 option (`EditProduct.php:48-55`). Không có enum class. Việc enforce `published` chỉ nằm ở `ProductVariant::isPurchasable()`.

### 3.3 `attribute_data` JSON structure

Đây là **cột json duy nhất** chứa toàn bộ nội dung dịch được (name, description, ...). Định dạng lưu:

```json
{
  "name": {
    "field_type": "Lunar\\FieldTypes\\TranslatedText",
    "value": {
      "en": { "value": "Blue T-Shirt" },
      "fr": { "value": "T-shirt bleu" }
    }
  },
  "description": {
    "field_type": "Lunar\\FieldTypes\\TranslatedText",
    "value": { "en": { "value": "<p>...</p>" } }
  },
  "meta_title": {
    "field_type": "Lunar\\FieldTypes\\Text",
    "value": "Blue T-Shirt | Shop"
  },
  "pack_qty": {
    "field_type": "Lunar\\FieldTypes\\Number",
    "value": 12
  }
}
```

Cơ chế cast `Lunar\Base\Casts\AsAttributeData` (`Base/Casts/AsAttributeData.php`):

- **`get()`**: `json_decode(..., true)`; với mỗi entry: nếu `! class_exists($item['field_type'])` → **bỏ qua entry đó (silently)**; nếu class không implement `Lunar\Base\FieldType` → ném `FieldTypeException('This field type is not supported.')`; ngược lại `new $field_type($item['value'])`. Trả về `Illuminate\Support\Collection`.
- **`set()`**: với mỗi `handle => FieldType instance` → `['field_type' => get_class($item), 'value' => $item->getValue()]`; `json_encode`.
- Nếu `attribute_data` column không tồn tại trong `$attributes` → trả `null`.

**Hệ quả cho rebuild:** `attribute_data` là **map handle → {field_type, value}**. Không có schema cứng; schema đến từ bảng `attributes` + `product_types` mapping. Rebuild team nên dùng JSONB + bảng metadata thay vì hard-code.

### 3.4 Field types (9 loại)

| Class | `getValue()` trả | Ràng buộc `setValue()` | Config options |
|---|---|---|---|
| `Lunar\FieldTypes\Text` | `?string` | phải là string/numeric/bool nếu truthy, ngược lại ném `FieldTypeException('... value must be a string.')` | `richtext` (nullable), `options` (json hợp lệ) |
| `Lunar\FieldTypes\TranslatedText` | `Collection<locale, Text>` | array → collect; phải là `Collection`; mỗi item string/numeric/bool → wrap `Text`; item khác `Text` → `FieldTypeException('... only supports Lunar\FieldTypes\Text field types.')` | `richtext`, `options` |
| `Lunar\FieldTypes\Number` | `int|float` | `! blank && ! is_numeric` → `FieldTypeException('... value must be numeric.')`; blank → `0`; `floor($v)==$v` → int, ngược lại float | `min` (`numeric|min:1`), `max` |
| `Lunar\FieldTypes\Toggle` | `bool` | array → `FieldTypeException`; falsy → `false` | — |
| `Lunar\FieldTypes\Dropdown` | `string|int` | truthy & !is_string → `FieldTypeException('... value must be a string.')` | `lookups` array, `lookups.*.label` (`string|required`), `lookups.*.value` (`nullable|string`) |
| `Lunar\FieldTypes\ListField` | `array` (json_decode) | !is_array → `FieldTypeException('... value must be an array.')` | `max_items` (`numeric|nullable`) |
| `Lunar\FieldTypes\File` | `string|array|null` | blank → null | `file_types`, `multiple`, `max_files`, `min_files`, `disk`, `directory` |
| `Lunar\FieldTypes\YouTube` | `string` | như Text | — |
| `Lunar\FieldTypes\Vimeo` | `string` | như Text | — |

`FieldType` interface (`Base/FieldType.php`): `getValue()`, `setValue($value)`, `getConfig(): array`. `getConfig()` trả `['options' => [...rule strings...]]` — dùng để build form admin.

### 3.5 Quan hệ

| Method | Kiểu | Chi tiết |
|---|---|---|
| `productType()` | BelongsTo | `ProductType::modelClass()` |
| `mappedAttributes()` | Collection | `$this->productType->mappedAttributes` (không phải relation) |
| `images()` | MorphMany | `$this->media()->where('collection_name', config('lunar.media.collection'))` = `images` |
| `variants()` | HasMany | `ProductVariant::modelClass()` |
| `variant()` | HasOne | variant đầu tiên (dùng cho UI single-variant) |
| `hasVariants` (accessor) | bool | `variants()->count() > 1` → `$product->has_variants` |
| `collections()` | BelongsToMany | `collection_product`, `withPivot('position')`, `orderByPivot('position')`, `withTimestamps()` |
| `associations()` | HasMany | `product_associations.product_parent_id` |
| `inverseAssociations()` | HasMany | `product_associations.product_target_id` |
| `customerGroups()` | BelongsToMany | `customer_group_product`, `withPivot('purchasable','visible','enabled','starts_at','ends_at')`, `withTimestamps()` |
| `brand()` | BelongsTo | `Brand::modelClass()` |
| `prices()` | HasManyThrough | `Price` qua `ProductVariant` (`product_id` → `priceable_id`), `wherePriceableType('product_variant')` |
| `productOptions()` | BelongsToMany | `product_product_option`, `withPivot('position')`, `orderByPivot('position')`, **không** `withTimestamps()` |
| `urls()` / `defaultUrl()` / `localeUrl()` | MorphMany/MorphOne | từ `HasUrls` |
| `tags()` | MorphToMany | từ `HasTags` |
| `channels()` / `activeChannels()` | MorphToMany | từ `HasChannels` |
| `thumbnail()` | MorphOne | từ `HasMedia`, `where('custom_properties->primary', true)` |
| `media()` | MorphMany | Spatie `InteractsWithMedia` |

### 3.6 Hành vi đặc thù

- `recordTitle` (accessor) = `translateAttribute('name')` — dùng làm `$recordTitleAttribute` trong Filament global search.
- `scopeStatus($query, string $status)` = `whereStatus($status)`.
- `associate($product, $type)` → `Jobs\Products\Associations\Associate::dispatch($this, $product, $type)`.
- `dissociate($product, $type = null)` → `Jobs\Products\Associations\Dissociate::dispatch(...)`.
- `getExtraCustomerGroupPivotValues(CustomerGroup $cg)` → `['purchasable' => $cg->default]`.
- `getThumbnailImage(): string` → `$this->thumbnail?->getUrl('small') ?? ''`.

### 3.7 Lifecycle

```
CREATE
  Product::create([product_type_id, status, attribute_data, brand_id])
  → Eloquent "created"
    → HasChannels::bootHasChannels: sync TẤT CẢ channels
        enabled = channel.default, starts_at = channel.default ? now() : null, ends_at = null
    → HasCustomerGroups::bootHasCustomerGroups: sync TẤT CẢ customer groups
        enabled = cg.default, starts_at = now(), ends_at = null, visible = cg.default,
        purchasable = cg.default (Product override)
    → HasUrls::bootHasUrls: nếu config('lunar.urls.generator') != null → generator->handle($model)
    → Scout Searchable: makeSearchable (nếu queue driver sync thì index ngay)
  → Attribute data KHÔNG được validate ở core; admin form validate theo attribute.required

UPDATE
  → LogsActivity (spatie/activitylog): logName 'lunar', logAll, logExcept ['updated_at', ...], logOnlyDirty, dontSubmitEmptyLogs
  → Scout reindex
  → KHÔNG có observer updated nào ở core cho Product

PUBLISH  (status: draft → published)
  → chỉ là UPDATE status
  → tác dụng thực: ProductVariant::isPurchasable() trả true
  → Không tự động bật channel/customer group

SOFT DELETE  (deleted_at != null)
  → ProductObserver::deleting:
      - associations()->delete()          (LUÔN)
      - inverseAssociations()->delete()   (LUÔN)
      - KHÔNG detach collections/customerGroups/channels/tags/options
      - KHÔNG xoá urls (HasUrls chỉ xoá khi !deleted_at)
  → NodeTrait không áp dụng cho Product
  → Scout: SoftDeletes + Searchable → `__soft_deleted` được index (search driver tự set)

FORCE DELETE
  → ProductObserver::deleting với isForceDeleting() == true:
      - variants()->withTrashed()->get()->each->forceDelete()   (→ ProductVariantObserver force)
      - collections()->detach()
      - customerGroups()->detach()
      - urls()->delete()
      - productOptions()->detach()
      - channels()->detach()
      - tags()->detach()
  → associations + inverseAssociations delete

RESTORE
  → deleted_at = null. Không có hook phục hồi channel/customer group/collection.
```

### 3.8 Validation (Product)

| Trường | Rule | Nguồn |
|---|---|---|
| `product_type_id` | `required`, exists trong `product_types` | `ProductResource::getProductTypeFormComponent()` |
| `name` (attribute) | `required` | `getBaseNameFormComponent()` |
| `brand_id` | optional; có `createOptionForm` chỉ với `name` required | `getBrandFormComponent()` |
| `status` | `in:draft,published` (radio) | `EditProduct.php:48-55` |
| `sku` (variant) | `required` + `unique:product_variants` | `getSkuValidation()` = `callStaticLunarHook('extendSkuValidation', ['required'=>true,'unique'=>true])` |
| `base_price` | `numeric`, `min:1/{currency.factor}`, `decimal:0,{currency.decimal_places}`, `required` | `getBasePriceFormComponent()` |
| attribute khác | `required` nếu `attribute.required == true` | `AttributeData::getFilamentComponent()` |

**Không có** validation core-level nào cho `status` hay `attribute_data` ngoài admin.

---

## 4. PRODUCT VARIANT

### 4.1 Cấu trúc

`Lunar\Models\ProductVariant extends BaseModel implements Contracts\ProductVariant, HasThumbnailImage, Purchasable`

Traits: `HasAttributes, HasDimensions, HasFactory, HasMacros, HasPrices, HasTranslations, LogsActivity, SoftDeletes`.

```php
protected $guarded = [];   // mass-assignable TẤT CẢ
protected $casts  = ['shippable' => 'bool', 'attribute_data' => AsAttributeData::class];
```

### 4.2 `Purchasable` contract

Interface `Lunar\Base\Purchasable` — 12 method:

```php
getPrices(): Collection          // Collection<Price>
getUnitQuantity(): int
getTaxClass(): TaxClass
getTaxReference(): ?string
getType(): string                // 'physical' | 'digital'
getDescription(): string
getOption(): ?string
getOptions(): Collection
getIdentifier(): string
isShippable(): bool
getThumbnail(): ?Media
canBeFulfilledAtQuantity(int $quantity): bool
isPurchasable(): bool
getTotalInventory(): int
```

### 4.3 Implement chi tiết

| Method | Công thức / hành vi | File:line |
|---|---|---|
| `getPrices()` | `$this->prices` (MorphMany `Price`) | `ProductVariant.php:105-108` |
| `getUnitQuantity()` | `$this->unit_quantity` | `:113-116` |
| `getTaxClass()` | `Blink::once("tax_class_{$this->tax_class_id}", fn () => $this->taxClass)` — cache trong request | `:121-126` |
| `getTaxReference()` | `$this->tax_ref` | `:128-131` |
| `getType()` | `$this->shippable ? 'physical' : 'digital'` | `:136-139` |
| `isShippable()` | `$this->shippable` | `:144-147` |
| `getDescription()` | `$this->product->translateAttribute('name')` | `:152-155` |
| `getOption()` | `$this->values->map(fn($v) => $v->translate('name'))->join(', ')` | `:160-163` |
| `getOptions()` | `$this->values->map(fn($v) => $v->translate('name'))` | `:168-171` |
| `getIdentifier()` | `$this->sku` | `:176-179` |
| `getThumbnail()` | `images->first(fn($m) => (bool) $m->pivot?->primary) ?: $this->product->thumbnail` | `:189-194` |
| `canBeFulfilledAtQuantity($q)` | `purchasable == 'always'` → `true`; ngược lại `$q <= getTotalInventory()` | `:196-203` |
| `isPurchasable()` | `! $this->trashed() && $this->product && ! $this->product->trashed() && $this->product->status === 'published'` | `:205-212` |
| `getTotalInventory()` | `purchasable == 'in_stock'` → `stock`; ngược lại `stock + backorder` | `:214-221` |
| `getThumbnailImage()` | `getThumbnail()?->getUrl('small') ?? ''` | `:223-226` |

### 4.4 `purchasable` — 3 giá trị

| Giá trị | `canBeFulfilledAtQuantity($q)` | `getTotalInventory()` | Ghi chú |
|---|---|---|---|
| `always` | **luôn `true`** (bỏ qua tồn kho) | `stock + backorder` | **default** |
| `in_stock` | `$q <= stock` | `stock` | |
| `in_stock_or_on_backorder` | `$q <= stock + backorder` | `stock + backorder` | |

Nguồn: `ProductVariantResource::getPurchasableFormComponent()` (3 options) + `ProductVariant::getTotalInventory()`.
**Lưu ý rebuild:** `getTotalInventory()` chỉ đặc biệt-hoá `in_stock`; mọi giá trị khác (kể cả `always`) trả `stock + backorder`. Vì vậy `always` vẫn "có tồn kho" để hiển thị, nhưng không bị chặn.

### 4.5 Quan hệ

| Method | Kiểu | Chi tiết |
|---|---|---|
| `product()` | BelongsTo | `Product::modelClass()` **`->withTrashed()`** |
| `taxClass()` | BelongsTo | |
| `values()` | BelongsToMany | `product_option_value_product_variant`, FK `variant_id` → related `value_id`, `withTimestamps()`, `orderBy('position')`, `orderByPivot('id')` |
| `images()` | BelongsToMany | `media_product_variant`, `withPivot('primary','position')`, `orderBy('position')`, `withTimestamps()` |
| `prices()` / `basePrices()` / `priceBreaks()` / `pricing()` | từ `HasPrices` | `basePrices` = `whereMinQuantity(1)->whereNull('customer_group_id')`; `priceBreaks` = `where('min_quantity','>',1)` |
| `length` / `width` / `height` / `weight` / `volume` (accessor) | `MeasurementConverter` | từ `HasDimensions` |

**`values()` ORDER BY:** `orderBy('position')` không qualify table → SQL resolve về `product_option_values.position` (pivot không có cột `position`). Test `ProductVariantTest.php:283-300` xác nhận: attach theo thứ tự [3,1,2] nhưng load ra [1,2,3].

### 4.6 Dimensions

`HasDimensions::bootHasDimensions()` — `retrieved` event merge cast `float` cho `length_value, width_value, height_value, volume_value, weight_value`.

| Accessor | Default unit | Công thức |
|---|---|---|
| `length` | `mm` | `Converter::from("length.{$unit}")->value($value ?: 0)` |
| `width` | `mm` | nt |
| `height` | `mm` | nt |
| `weight` | `kg` | `Converter::from("weight.{$unit}")->value($value ?: 0)` |
| `volume` | — | nếu có `volume_value && volume_unit` → `from("volume.{$unit}")->to("volume.{$unit}")->value(...)`; ngược lại `length(cm) * width(cm) * height(cm)` → `from('volume.ml')->to('volume.l')->convert()` |

Units khả dụng (`config/shipping.php`): `length` = `m, mm, cm, ft, in`; `weight` = (kg, g, lb, oz — xem config); `volume` = `ml, l`; `area` = `sqm`.

### 4.7 Variant creation flow (admin `ProductOptionsWidget`)

```
User mở Product edit → widget ProductOptionsWidget
  configureBaseOptions(): load productOptions của product + values đã gắn với variant của product
  mapVariantPermutations(fillMissing: false)
    → MapVariantsToProductOptions::map($optionValues, $variants, false)
      → Utils\Arr::permutate($optionValues)  (cartesian product)
      → với mỗi permutation: tìm variant khớp values
        - khớp → variant_id, sku, price = basePrices.first()->price.decimal ?: 0, stock
        - không khớp & fillMissing → copied_id = variant có id nhỏ nhất (để copy tax_class_id)
  User bấm "Save variants" → saveVariantsAction():
    DB::beginTransaction
    storeConfiguredOptions():
      - option mới (id null) → new ProductOption(['shared' => false])
          name[defaultLanguage] = value, label[defaultLanguage] = value, handle = Str::slug(value)
      - option shared → skip (không sửa)
      - value mới → new ProductOptionValue, name[defaultLanguage] = value, position = index
    nếu variants rỗng:
      - giữ variant đầu tiên, detach values
      - xoá hết option exclusive của product
      - detach option shared
      - xoá các variant còn lại (soft delete)
    ngược lại: với mỗi variantData:
      - nếu variant_id → load variant + basePrice
      - nếu không có variant_id và copied_id → copied_id = variant id nhỏ nhất
      - nếu copied_id → replicate variant đó rồi save
      - gán sku, values (mapOptionValuesToIds), price (basePrices)
    DB::commit
```

`MapVariantsToProductOptions::map()` (`packages/admin/src/Actions/Products/MapVariantsToProductOptions.php`):

- `Arr::permutate($options)` sinh tổ hợp; nếu chỉ 1 option thì wrap lại thành `[optionName => value]`.
- Match variant: `array_diff_assoc($permutation, $variant['values'])` rỗng → match; hoặc `amountMatched == count($variant['values'])`.
- Nếu permutation trùng variant đã dùng → tạo variant mới với `sku = existing.sku . '-' . implode('-', diff values)`, `variant_id = null`, `copied_id = variant.id`.
- `key` = `Str::random()`.

### 4.8 Validation (Variant)

| Trường | Rule | Nguồn |
|---|---|---|
| `tax_class_id` | `required`, options = `TaxClass::all()->pluck('name','id')` | `getTaxClassIdFormComponent()` |
| `sku` | `unique:product_variants` (khi sửa: `ignoreRecord`) | `ManageProductIdentifiers` |
| `unit_quantity` | `numeric`, `minValue(1)` | `getUnitQtyFormComponent()` |
| `quantity_increment` | `numeric` | `getQuantityIncrementFormComponent()` |
| `min_quantity` | `numeric` | `getMinQuantityFormComponent()` |
| `stock` | `numeric` | `getStockFormComponent()` |
| `backorder` | `numeric` | `getBackorderFormComponent()` |
| `shippable` | Toggle | `getShippableFormComponent()` |
| `length_value`/`width_value`/`height_value`/`weight_value` | `numeric`, `required`, `minValue(0)`, `maxValue(999999.9999)` | `ManageProductShipping::form()` |
| `*_unit` | Select từ `Converter::getMeasurements()`, `selectablePlaceholder(false)` | nt |
| `gtin`/`mpn`/`ean` | không rule | `getGtinFormComponent()` etc |

### 4.9 Cart-line validation (liên quan purchasability)

`Validation\CartLine\CartLineQuantity`:

```
quantity < 1                       → fail('cart', invalid_cart_line_quantity)
quantity > 1_000_000               → fail('cart', maximum_cart_line_quantity)
quantity < purchasable.min_quantity → fail('cart', minimum_quantity)
quantity % (quantity_increment ?? 1) !== 0 → fail('cart', quantity_increment)
```

`Validation\CartLine\CartLineStock`:

```
purchasable.canBeFulfilledAtQuantity(quantity) ? pass : fail('cart', 'Item is not available at this quantity.')
```

`Validation\CartLine\CartLineAvailability`:

```
1. purchasable = param ?? cart.lines[cartLineId].purchasable
2. nếu ! purchasable instanceof Purchasable → pass
3. nếu KHÔNG phải ProductVariant → purchasable.isPurchasable() ? pass : fail
4. channel = Channel::find(cart.channel_id) ?? Channel::getDefault()
5. groups  = cart.customer.customerGroups (nếu không rỗng) ?? [CustomerGroup::getDefault()]
6. nếu ! channel || groups rỗng → pass
7. isProductPurchasable(product_id, channel, groups):
     Product::where('id', productId)
       ->channel(channel)                       // enabled + trong cửa sổ thời gian
       ->whereHas('customerGroups', ...)
          whereIn(customer_group_id, groupIds)
          where enabled = true
          where purchasable = true              // ← STRICT hơn scopeCustomerGroup
          where starts_at null OR <= now
          where ends_at null OR >= now
       ->exists()
8. false → fail('purchasable', __('lunar::exceptions.carts.line_not_purchasable', ['identifier' => getIdentifier()]))
```

Message: `':identifier cannot be purchased in this channel or by your customer group'` (`resources/lang/en/exceptions.php:15`).

**Ghi chú quan trọng:** `scopeCustomerGroup()` dùng `enabled OR visible` (visibility), còn `CartLineAvailability` dùng `enabled AND purchasable` (purchasability). Đây là 2 khái niệm **khác nhau**.

---

## 5. PRODUCT TYPE

`Lunar\Models\ProductType extends BaseModel implements Contracts\ProductType`
Traits: `HasAttributes, HasFactory, HasMacros, LogsActivity`. `$guarded = []`.

| Method | Kiểu | Chi tiết |
|---|---|---|
| `mappedAttributes()` | MorphToMany | `morphToMany(Attribute, 'attributable', 'attributables')->withTimestamps()` |
| `productAttributes()` | MorphToMany | `mappedAttributes()->whereAttributeType(Product::morphName())` = `attribute_type = 'product'` |
| `variantAttributes()` | MorphToMany | `mappedAttributes()->whereAttributeType(ProductVariant::morphName())` = `attribute_type = 'product_variant'` |
| `products()` | HasMany | |

### 5.1 Cách `attribute_data` được validate theo type

**Không có validate tự động ở core.** Cơ chế thực tế (admin):

1. `Attributes` form component (`packages/admin/src/Support/Forms/Components/Attributes.php:110-190`):
   ```
   morphMap = modelClass::morphName()             // 'product'
   attributeQuery = Attribute::where('attribute_type', morphMap)
   if morphMap == 'product':
       productTypeId = record.product_type_id ?: ProductType::first()->id
       if productTypeId: attributeQuery = ProductType::find(id)->productAttributes()
   if morphMap == 'product_variant':
       productTypeId = (record là Product ? record.product_type_id : record.product.product_type_id)
                       ?: ProductType::first()->id
       attributeQuery = ProductType::find(id)->variantAttributes()
   attributes = attributeQuery->orderBy('position')->get()
   groups = AttributeGroup::where('attributable_type', morphMap)->orderBy('position')
              ->map(group => [model, fields = attributes.groupBy(attribute_group_id)[group.id]])
              ->filter(count(fields) > 0)
   → render Section per group, field per attribute
   ```
2. Mỗi field: `AttributeData::getFilamentComponent($attribute)`:
   - `fieldType = $this->fieldTypes[$attribute->type] ?? TextField::class` (map core FieldType → Filament component)
   - `->required($attribute->required)`
   - `->default($fieldType::canHaveDefaultValue() ? $attribute->default_value : null)`
   - `formatStateUsing`: nếu value null → dùng `default_value` (nếu field type hỗ trợ) hoặc `(new $attribute->type)->getValue()`
   - `mutateDehydratedStateUsing`: wrap lại thành `new $attribute->type` + `setValue($state)`
3. **Không** kiểm tra attribute có nằm trong `productType` khi save bằng API — chỉ UI mới lọc. Nếu gọi `Product::create(['attribute_data' => [...]])` trực tiếp, mọi handle đều được lưu.

**Hệ quả rebuild:** cần enforce "attribute phải thuộc product_type" ở tầng application nếu muốn parity với UI; core không enforce.

### 5.2 Default data (`lunar:install`)

```
ProductType::create(['name' => 'Stock'])
  ->mappedAttributes()->attach(Attribute::whereAttributeType('product')->pluck('id'))

AttributeGroup 'details' (attributable_type = 'product', position 1)
AttributeGroup 'collection_details' (attributable_type = 'collection', position 1)

Attribute (product, handle 'name', TranslatedText, required=true, system=true, section 'main', position 1)
Attribute (collection, handle 'name', TranslatedText, required=true, system=true, section 'main', position 1)
Attribute (product, handle 'description', TranslatedText, required=false, configuration.richtext=true, position 2)
Attribute (collection, handle 'description', TranslatedText, required=false, configuration.richtext=true, position 2)
```

---

## 6. ATTRIBUTE & ATTRIBUTE GROUP

### 6.1 `Attribute`

`Lunar\Models\Attribute extends BaseModel implements Contracts\Attribute`
Traits: `HasFactory, HasMacros, HasTranslations`. `$guarded = []`.

```php
protected $casts = [
    'name'          => AsCollection::class,
    'description'   => AsCollection::class,
    'configuration' => AsCollection::class,
];
```

`booted()` — `deleting` hook:
```
DB::connection()->beginTransaction()
  table('lunar_attributables')->where('attribute_id', $attribute->id)->delete()
DB::connection()->commit()
```
→ xoá attribute sẽ **hard-delete** mọi mapping trong `attributables`, nhưng **KHÔNG** xoá key tương ứng trong `attribute_data` của các model. Dữ liệu trở thành "orphan" (vẫn đọc được qua `attr()` nhưng không còn field trong admin).

Quan hệ: `attributable()` MorphTo, `attributeGroup()` BelongsTo, `scopeSystem($query, $type)` = `whereAttributeType($type)->whereSystem(true)`.

`translate('name')` (từ `HasTranslations`) trả name theo locale.

### 6.2 `AttributeGroup`

Traits: `HasFactory, HasMacros, HasTranslations, LogsActivity`. `$guarded = []`. Cast `name` = `AsCollection`.

`attributes()` = `hasMany(Attribute::modelClass())->orderBy('position')`.

### 6.3 `HasTranslations` — chi tiết

```php
translate($attribute, $locale = null)
  $values = $this->getAttribute($attribute)
  if (is_string($values)) return $values
  if (!$values) return null
  $locale = $locale ?: app()->getLocale()
  $value = Arr::accessible($values) ? Arr::get($values, $locale)
                                    : get_object_vars($values)[$locale] ?? null
  return $value ?: Arr::get($values, app()->getLocale(), Arr::first($values))
```
→ fallback chain: **locale yêu cầu → app locale → first value**. Không có fallback về default language của DB.

```php
translateAttribute(string $attribute, ?string $locale = null)
  $field = Arr::get($this->getAttribute('attribute_data'), $attribute)
  if (!$field) return null
  $translations = $field->getValue()
  if (!is_iterable($translations) || !$translations) return $translations
  $value = Arr::get($translations, $locale ?: app()->getLocale(), Arr::first($translations))
  if (!$value) return null
  if (!$value instanceof FieldType) return $field->getValue()      // non-translatable → trả nguyên value
  if (!$value->getValue()) return $translations->first(fn($v) => $v->getValue())?->getValue()
  return $value->getValue()
```

```php
attr(...$params) => $this->translateAttribute(...$params)
```

**Edge case quan trọng:** nếu `attribute_data` chứa `Text` (không phải `TranslatedText`), `translateAttribute` trả `$field->getValue()` — tức string. Nếu `TranslatedText` nhưng locale thiếu → fallback `Arr::first($translations)` (locale đầu tiên theo thứ tự JSON). Nếu locale đó có `Text` với value rỗng → tìm value đầu tiên **không rỗng**; nếu tất cả rỗng → `null`.

### 6.4 `HasAttributes` trait

```php
getAttributableClassnameAttribute() => self::class
getAttributableMorphMapAttribute()  => self::morphName()
mappedAttributes(): HasMany => hasMany(Attribute::modelClass(), 'attribute_type', 'attributable_morph_map')
```

→ `$model->mapped_attributes` trả các `Attribute` có `attribute_type = morphName()`.

### 6.5 `AttributeManifest`

```php
$baseTypes = [Product, ProductVariant, Collection, Customer, Brand, CustomerGroup]
addType($type, $key = null)   // key = Str::lower(class_basename)
getTypes(): Collection
getType($key)
getSearchableAttributes(string $attributeType): Collection
  → cache theo attributeType; query Attribute::whereAttributeType($t)->whereSearchable(true)->get()
```

---

## 7. COLLECTION & COLLECTION GROUP

### 7.1 `Collection`

`Lunar\Models\Collection extends BaseModel implements Contracts\Collection, HasThumbnailImage, SpatieHasMedia`

```php
use HasChannels, HasCustomerGroups, HasFactory, HasMacros, HasMedia, HasTranslations, HasUrls,
    NodeTrait, Searchable {
        NodeTrait::usesSoftDelete insteadof Searchable;
    }
protected $casts   = ['attribute_data' => AsAttributeData::class];
protected $guarded = [];
```

`NodeTrait::usesSoftDelete insteadof Searchable` — trait conflict resolution: `NodeTrait` cung cấp `usesSoftDelete()`, `Searchable` (Scout) cũng có method cùng tên → ưu tiên `NodeTrait`.

### 7.2 Nested set

Package `lunarphp/nestedset ^1.0` (`Lunar\Nestedset\NodeTrait`, `QueryBuilder`, `Collection`).

| Khái niệm | Giá trị |
|---|---|
| Cột | `_lft`, `_rgt`, `parent_id` (`NestedSet::LFT/RGT/PARENT_ID`) |
| Index | composite trên 3 cột (`nestedSet()` macro) |
| Scope | `getScopeAttributes()` → `['collection_group_id']` — **mỗi collection group là một cây riêng** |
| Soft delete | có (`usesSoftDelete() == true`) — `deleting` → `refreshNode()`; `deleted` → `deleteDescendants()`; `restoring`/`restored` → restore descendants |

**API chính (`NodeTrait`)**: `makeRoot()`, `saveAsRoot()`, `appendNode($node)`, `prependNode($node)`, `appendToNode($parent)`, `prependToNode($parent)`, `appendOrPrependTo($parent, $prepend)`, `afterNode($node)`, `beforeNode($node)`, `insertAfterNode`, `insertBeforeNode`, `up($n)`, `down($n)`, `isRoot()`, `isLeaf()`, `isDescendantOf($other)`, `isAncestorOf($other)`, `isChildOf`, `isSiblingOf`, `getNodeHeight()`, `getDescendantCount()`, `hasMoved()`, `getBounds()`.

**Relations**: `parent()` BelongsTo, `children()` HasMany, `descendants()` DescendantsRelation, `ancestors()` AncestorsRelation, `siblings()`, `siblingsAndSelf()`, `nextSiblings()`, `prevSiblings()`, `nextNodes()`, `prevNodes()`.

**QueryBuilder**: `whereIsRoot()`, `defaultOrder($dir = 'asc')` (order by `_lft`), `rebuildTree(array $data, bool $delete = false, $root = null)`, `rebuildSubtree($root, array $data, bool $delete = false)`.

`Collection::newEloquentBuilder($query)` trả `Lunar\Nestedset\QueryBuilder`.

### 7.3 Quan hệ Collection

| Method | Kiểu | Chi tiết |
|---|---|---|
| `group()` | BelongsTo | `CollectionGroup`, FK `collection_group_id` |
| `scopeInGroup($builder, int $id)` | | `where('collection_group_id', $id)` |
| `products()` | BelongsToMany | `collection_product`, `withPivot('position')`, `withTimestamps()`, `orderByPivot('position')` |
| `breadcrumb` (accessor) | `Collection<string>` | `ancestors->map(fn($a) => $a->translateAttribute('name'))` |
| `customerGroups()` | BelongsToMany | `collection_customer_group`, `withPivot('visible','enabled','starts_at','ends_at')`, `withTimestamps()` |
| `discounts()` | BelongsToMany | `collection_discount`, `withPivot('type')`, `withTimestamps()` |
| `brands()` | BelongsToMany | `brand_collection`, `withTimestamps()` |
| `getThumbnailImage()` | string | `thumbnail?->getUrl('small') ?? ''` |

### 7.4 `CollectionGroup`

Traits: `HasFactory, HasMacros, LogsActivity`. `$guarded = []`.
`collections()` = `hasMany(Collection::modelClass())`.

**Business rule:** không thể xoá CollectionGroup nếu còn Collection (`EditCollectionGroup.php:19-27` → notification `collectiongroup.action.delete.notification.error_protected` và `$action->cancel()`).

### 7.5 `sort` — sắp xếp sản phẩm

`collections.sort` là string format `"{strategy}:{direction}"`, default `custom`.

| Giá trị | Hành vi |
|---|---|
| `custom` | **Không** reorder. `UpdateProductPositions` return sớm. Thứ tự do `collection_product.position` thủ công (drag & drop). |
| `min_price:asc` | Sort theo giá thấp nhất của variant trong currency default, tăng dần |
| `min_price:desc` | nt, giảm dần |
| `sku:asc` | Sort theo SKU của variant đầu tiên (orderBy sku asc), tăng dần |
| `sku:desc` | nt, giảm dần |

`Actions\Collections\SortProducts::execute(CollectionContract $collection)`:
```php
[$sort, $direction] = explode(':', $collection->sort);
switch ($sort) {
  case 'min_price': $products = app(SortProductsByPrice::class)->execute($collection->products, Currency::getDefault(), $direction); break;
  case 'sku':       $products = app(SortProductsBySku::class)->execute($collection->products, $direction); break;
  default:          $products = $collection->products;
}
```

`SortProductsByPrice::execute(Collection $products, Currency $currency, $direction = 'asc')`:
```php
$products = $products->load('variants.basePrices');
return $products->sort(function ($current, $next) use ($currency, $direction) {
    $currentPrice = $this->getMinPrice($current, $currency);
    $nextPrice    = $this->getMinPrice($next, $currency);
    return $direction == 'asc' ? ($currentPrice > $nextPrice) : ($currentPrice < $nextPrice);
});
// getMinPrice = variants->map(fn($v) => v.basePrices->filter(currency_id == $c->id)->min('price'))->min()
```
**Lưu ý:** dùng `basePrices` (`min_quantity = 1`, `customer_group_id = null`) — **bỏ qua** giá theo customer group và price break.

`SortProductsBySku::execute(Collection $products, $direction = 'asc')`:
```php
$products->sort(function ($current, $next) use ($direction) {
    $currentVariant = $current->variants()->orderBy('sku', $direction)->first();
    $nextVariant    = $next->variants()->orderBy('sku', $direction)->first();
    return $direction == 'asc' ? ($currentVariant->sku > $nextVariant->sku)
                               : ($currentVariant->sku < $nextVariant->sku);
});
```
**Edge case:** nếu product không có variant → `$currentVariant` null → `->sku` gây lỗi. Không có guard.

### 7.6 Tree move (admin)

Có 3 cơ chế:

1. **Reorder cùng cấp (drag & drop)** — `CollectionTreeView::sort($movedId, $siblingId, $direction = 'after')`:
   ```
   DB::transaction:
     $moved->afterNode($sibling)->save()   // hoặc beforeNode
     reload children của parent (hoặc root nodes)
   ```
2. **Move sang parent khác** — `Support\Actions\Collections\MoveCollection`:
   ```
   DB::beginTransaction
     $target = Collection::find($data['target_id'])
     $record->parent()->associate($target)->save()
   DB::commit
   ```
3. **Make root** — `CollectionTreeView::makeRootAction`:
   ```
   $collection->makeRoot()->save()
   ```

**Xoá collection có children** — `DeleteCollection` chặn (`record->children()->exists()` → `$action->halt()`), nhưng `EditCollection` header DeleteAction cho phép chọn `target_collection` để chuyển children trước:
```
before(collection, data):
  targetId = data.target_collection
  if targetId:
    DB::beginTransaction
      foreach collection.children as child: child.prependToNode($parent)->save()
    DB::commit
  else:
    collection.descendants()->delete()
```
Search results cho `target_collection` **reject** các collection là descendant của record (chống cycle).

### 7.7 Validation (Collection / CollectionGroup)

| Trường | Rule | Nguồn |
|---|---|---|
| `name` (attribute) | `required` | `CreateRootCollection`, `CreateChildCollection`, `Attributes` component |
| `collection_group_id` | required (từ context) | nt |
| CollectionGroup `name` | `required`, `unique(ignoreRecord: true)` | `CollectionGroupResource.php:70-75` |
| CollectionGroup `handle` | `required`, `unique(ignoreRecord: true)` | `CollectionGroupResource.php:87-90` |
| `slug` (url) | `required`, `maxLength(255)`, `Str::slug` dehydrate, `unique` per `(element_type, language_id)` | `ManageUrlsRelatedRecords.php:58-74` |

---

## 8. BRAND

`Lunar\Models\Brand extends BaseModel implements Contracts\Brand, SpatieHasMedia`
Traits: `HasAttributes, HasFactory, HasMacros, HasMedia, HasTranslations, HasUrls, LogsActivity, Searchable`.
`$guarded = []`, cast `attribute_data` = `AsAttributeData`.

### 8.1 `deleting` hook

```php
static::deleting(function (self $brand) {
    DB::beginTransaction();
    $brand->products()->withTrashed()->update(['brand_id' => null]);   // set null, KHÔNG xoá product
    $brand->discounts()->detach();
    $brand->collections()->detach();
    DB::commit();
});
```
**Brand KHÔNG có SoftDeletes** → xoá là hard delete. `products.brand_id` phải nullable (đúng).

### 8.2 Quan hệ

| Method | Kiểu | Chi tiết |
|---|---|---|
| `products()` | HasMany | |
| `discounts()` | BelongsToMany | `brand_discount` (có `type` column nhưng relation **không** `withPivot`) |
| `collections()` | BelongsToMany | `brand_collection` |
| `urls()`, `media()`, `tags()`? | | `tags()` **KHÔNG** có — Brand không dùng `HasTags` |

### 8.3 Validation
`name` — `required` (`BrandResource.php:95-97`). Không unique.

---

## 9. PRODUCT OPTION & PRODUCT OPTION VALUE

### 9.1 `ProductOption`

Traits: `HasFactory, HasMacros, HasMedia, HasTranslations, LogsActivity, Searchable`. `$guarded = []`.

```php
protected $casts = [
    'name'   => AsArrayObject::class,
    'label'  => AsArrayObject::class,
    'shared' => 'boolean',
    'meta'   => AsArrayObject::class,
];
```

| Method | Chi tiết |
|---|---|
| `scopeShared($builder)` | `where('shared', true)` |
| `scopeExclusive($builder)` | `where('shared', false)` |
| `values()` | `hasMany(ProductOptionValue)->orderBy('position')` |
| `products()` | `belongsToMany(Product, 'product_product_option')->withPivot('position')->orderByPivot('position')` |

**`shared` semantics:**
- `shared = true` → option dùng chung toàn hệ thống (Size, Color…), quản lý ở `ProductOptionResource`, không sửa từ product widget.
- `shared = false` → option riêng của product, được tạo/xoá từ `ProductOptionsWidget`.
- Migration `2024_01_16_100030` backfill **tất cả** option cũ thành `shared = true`.

**`handle`** — slug, **không còn unique** (chỉ index) từ `2024_01_24`. Admin set `handle = Str::slug($optionValue)` khi tạo exclusive option.

**`meta`** — jsonb tự do (thêm `2025_11_12`). Không có schema.

### 9.2 `ProductOptionValue`

Traits: `HasFactory, HasMacros, HasMedia, HasTranslations`. `$guarded = []`.
Casts: `name` = `AsArrayObject`, `meta` = `AsArrayObject`.

| Method | Chi tiết |
|---|---|
| `option()` | `belongsTo(ProductOption, 'product_option_id')` |
| `variants()` | `belongsToMany(ProductVariant, 'product_option_value_product_variant', 'value_id', 'variant_id')` — **không** `withTimestamps()`, **không** order |

### 9.3 Mapping value → variant

```
product_option_value_product_variant
  value_id   → product_option_values.id
  variant_id → product_variants.id
```

Một variant có N value (mỗi option 1 value). Ví dụ: Size=M, Color=Red → variant có 2 rows.

`ProductVariant::values()` order by `product_option_values.position` → `getOption()` trả `"M, Red"` theo đúng thứ tự option value, deterministic.

### 9.4 `product_product_option` (product ↔ option)

```
product_id, product_option_id, position
UNIQUE (product_id, product_option_id)
```
`position` quyết định thứ tự hiển thị option trên product page.

Migration `2024_01_16_100010` backfill từ dữ liệu cũ:
```sql
INSERT INTO product_product_option (product_id, product_option_id, position)
SELECT p.id, o.id, o.position
FROM product_option_value_product_variant pov
JOIN product_variants v ON pov.variant_id = v.id
JOIN product_option_values ov ON pov.value_id = ov.id
JOIN product_options o ON ov.product_option_id = o.id
JOIN products p ON v.product_id = p.id
GROUP BY p.id, o.id, o.position
ORDER BY p.id
```

### 9.5 Validation (option widget)

```
configuredOptions                       : array
configuredOptions.*.value               : required|string
configuredOptions.*.option_values.*.value : required|string
```
(`ProductOptionsWidget.php:176-180`)

Option có 0 value được `enabled` → bị loại khỏi `configuredOptions` trước khi save (`updateConfiguredOptions`).

---

## 10. PRODUCT ASSOCIATION

### 10.1 Bảng & model

`Lunar\Models\ProductAssociation extends BaseModel implements Contracts\ProductAssociation`
Traits: `HasFactory, HasMacros`. `$fillable = ['product_parent_id','product_target_id','type']`.
**Không** SoftDeletes.

### 10.2 Types

Enum `Lunar\Base\Enums\ProductAssociation implements ProvidesProductAssociationType`:

| Case | Value | Label key |
|---|---|---|
| `CROSS_SELL` | `cross-sell` | `lunar::base.product-association-types.cross-sell` |
| `UP_SELL` | `up-sell` | `lunar::base.product-association-types.up-sell` |
| `ALTERNATE` | `alternate` | `lunar::base.product-association-types.alternate` |

Constants deprecated trên model (1.2.0): `ProductAssociation::CROSS_SELL`, `::UP_SELL`, `::ALTERNATE`.

**Không có `related`.** Chỉ 3 loại trên + **custom types** (string tự do) — `scopeType()` chấp nhận string bất kỳ; test `product can have custom association types` dùng `'custom-type'`.

Enum có thể override qua `config('lunar.products.association_types_enum')` (`config/products.php:6`).

### 10.3 Quan hệ & scope

| Method | Chi tiết |
|---|---|
| `parent()` | `belongsTo(Product, 'product_parent_id')->withTrashed()` |
| `target()` | `belongsTo(Product, 'product_target_id')->withTrashed()` |
| `scopeCrossSell($q)` | `type(CROSS_SELL)` |
| `scopeUpSell($q)` | `type(UP_SELL)` |
| `scopeAlternate($q)` | `type(ALTERNATE)` |
| `scopeType($q, $type)` | `where('type', is_string($type) ? $type : $type->value)` |
| `getTypes(): array` | `collect($enum::cases())->mapWithKeys(fn($i) => [$i->value => $i->label()])` |

### 10.4 Jobs

**`Jobs\Products\Associations\Associate`** (`ShouldQueue`, `$tries = 1`):
```php
__construct(ProductContract $product, mixed $targets, ProvidesProductAssociationType|string $type)
  // array → collect; non-Collection → collect([$targets])

handle():
  DB::transaction(fn () =>
    $this->product->associations()->createMany(
      $this->targets->map(fn ($model) => [
        'product_target_id' => $model->id,
        'type' => is_string($this->type) ? $this->type : $this->type->value,
      ])
    )
  )
```
**Không** kiểm tra trùng lặp → gọi 2 lần sẽ tạo 2 rows (test `product can get all associations` xác nhận 5 rows cùng cặp).

**`Jobs\Products\Associations\Dissociate`**:
```php
__construct(ProductContract $product, Collection|BaseModel|array $targets, ProvidesProductAssociationType|string|null $type = null)

handle():
  DB::transaction(fn () =>
    $this->product->associations()
      ->whereIn('product_target_id', $this->targets->pluck('id'))
      ->when($this->type, fn ($q) => $q->where('type', is_string($this->type) ? $this->type : $this->type->value))
      ->delete()
  )
```
`$type = null` → xoá **tất cả** association tới target, bất kể type.

### 10.5 Cascade

`ProductObserver::deleting` (cả soft & force) xoá `associations()` + `inverseAssociations()` → soft-delete product sẽ **hard-delete** association rows theo cả 2 chiều. Test `soft deleting a product cleans up its associations` xác nhận.

---

## 11. MEDIA

### 11.1 Kiến trúc

Spatie `laravel-medialibrary`. Lunar bọc qua `Lunar\Base\Traits\HasMedia` (dùng `InteractsWithMedia`).

```php
trait HasMedia {
    use InteractsWithMedia;
    protected array $mediaCollectionTitles = [];
    protected array $mediaCollectionDescriptions = [];

    bootHasMedia(): static::retrieved(fn (Model $model) => load titles/descriptions từ definition class)

    thumbnail(): MorphOne
        => morphOne(config('media-library.media_model'), 'model')
           ->where('custom_properties->primary', true)

    registerMediaCollections(): void  => app(getDefinitionClass())->registerMediaCollections($this)
    registerMediaConversions(?Media $m): void => app(getDefinitionClass())->registerMediaConversions($this, $m)

    getMediaCollectionTitle(string $name): string  => titles[$name] ?? 'Media'
    getMediaCollectionDescription(string $name): string => descriptions[$name] ?? ''

    getDefinitionClass():
        $conversionClasses = config('lunar.media.definitions', [])
        $alias = Str::snake(class_basename(static::class))
        return $conversionClasses[$alias]
            ?? $conversionClasses[static::class]
            ?? $conversionClasses[get_parent_class(static::class)]
            ?? StandardMediaDefinitions::class
}
```

### 11.2 `StandardMediaDefinitions`

**Collections** (`registerMediaCollections`):
```php
$model->mediaCollections = [];   // reset để tránh duplicate
$collection = $model->addMediaCollection(config('lunar.media.collection'));  // 'images'
if (config('lunar.media.fallback.url'))  $collection->useFallbackUrl(...)
if (config('lunar.media.fallback.path')) $collection->useFallbackPath(...)
registerCollectionConversions($collection, $model)
```

**Conversions** (`registerMediaConversions` — conversion "admin"):
```
'small' → Fit::Fill 300x300, border(0, Overlay, '#FFF'), background('#FFF'), sharpen(10), keepOriginalImageFormat()
```

**Collection conversions** (`registerCollectionConversions`):

| Name | Size | Style |
|---|---|---|
| `zoom` | 500 × 500 | Fit::Fill, border overlay #FFF, background #FFF, keepOriginalImageFormat |
| `large` | 800 × 800 | nt |
| `medium` | 500 × 500 | nt |

**Không có** conversion tên `thumbnail`. `small` là conversion được dùng cho thumbnail.

**Titles/Descriptions**: `['images' => __('lunar::base.standard-media-definitions.collection-titles.images')]`, `['images' => '']`.

### 11.3 Config `lunar.media`

```php
'definitions' => [
    'asset'                => StandardMediaDefinitions::class,
    'brand'                => StandardMediaDefinitions::class,
    'collection'           => StandardMediaDefinitions::class,
    'product'              => StandardMediaDefinitions::class,
    'product-option'       => StandardMediaDefinitions::class,
    'product-option-value' => StandardMediaDefinitions::class,
],
'collection' => 'images',
'fallback'   => [
    'url'  => env('FALLBACK_IMAGE_URL', null),
    'path' => env('FALLBACK_IMAGE_PATH', null),
],
```

**⚠️ Bug/quirks cần note khi rebuild:** `getDefinitionClass()` dùng `Str::snake(class_basename())` → `ProductOption` → `product_option` (dấu `_`), nhưng config key là `product-option` (dấu `-`). Vì vậy lookup **trượt** và fallback về `StandardMediaDefinitions::class`. Hành vi cuối cùng giống nhau (mọi entry đều là `StandardMediaDefinitions`), nhưng nếu user override `'product-option' => CustomDefinitions::class` thì **sẽ không có tác dụng**. Rebuild nên chuẩn hoá key.

### 11.4 `media_product_variant` pivot

| Cột | Ý nghĩa |
|---|---|
| `media_id` | FK `media.id`, cascade delete |
| `product_variant_id` | FK `product_variants.id`, cascade delete |
| `primary` | bool default false, indexed — ảnh chính của variant |
| `position` | smallint default 1, indexed — thứ tự |

`ProductVariant::images()` = `belongsToMany(Media, 'media_product_variant')->withPivot(['primary','position'])->orderBy('position')->withTimestamps()`.

**Quy tắc primary (variant)** — admin `ManageVariantMedia`:
```
attach(media_id, primary, position):
  isPrimary = data.primary ?? false
  position  = 0
  if (!isPrimary && record.images.isEmpty()) isPrimary = true          // ảnh đầu tiên luôn primary
  if (record.images.isNotEmpty()):
      position = record.images.pluck('pivot.position')->sort()->last() + 1
      if (isPrimary): mọi image khác → updateExistingPivot(['primary' => false])
  attach([media_id => ['position' => position, 'primary' => isPrimary]])

toggle primary = true:
  beforeStateUpdated: mọi image khác → updateExistingPivot(['primary' => false])
```

**Quy tắc primary (model media)** — `MediaObserver::ensureOnlyOnePrimary`:
```
chỉ áp dụng khi media.collection_name == config('lunar.media.collection') ('images')
owner = media.model
nếu blank(owner) → return

nếu !isDelete && media.custom_properties.primary == true:
    mọi media khác trong collection (trừ media này, trừ media có primary === false)
      → setCustomProperty('primary', false)->saveQuietly()
    return

collection = owner.getMedia(collection_name) trừ media này
primaryCollection = collection.filter(primary === true)

nếu isDelete && collection rỗng → return
nếu collection rỗng → media.setCustomProperty('primary', true)->saveQuietly(); return
nếu primaryCollection rỗng → collection.first().setCustomProperty('primary', true); return
first = primaryCollection.first()
first.setCustomProperty('primary', true)
primaryCollection.reject(id == first.id).each(set primary false)
```

### 11.5 Fallback thumbnail

| Model | `getThumbnailImage()` |
|---|---|
| Product | `$this->thumbnail?->getUrl('small') ?? ''` |
| Collection | `$this->thumbnail?->getUrl('small') ?? ''` |
| ProductVariant | `$this->getThumbnail()?->getUrl('small') ?? ''` |

`ProductVariant::getThumbnail()`:
```php
return $this->images->first(fn ($media) => (bool) $media->pivot?->primary)
    ?: $this->product->thumbnail;
```
→ variant không có ảnh primary → fallback ảnh primary của product → không có nữa → `null` → `''`.

Nếu `config('lunar.media.fallback.url')` được set, Spatie `getUrl()` sẽ trả fallback URL khi media không tồn tại (nhưng `$this->thumbnail` null thì không gọi được `getUrl()`).

### 11.6 Media upload flow (admin)

```
MediaRelationManager (product/collection/brand/option)
  CreateAction:
    ->using(fn (array $data, string $model) =>
        owner->addMediaFromString($data['media']->get())
             ->usingFileName($data['media']->getClientOriginalName())
             ->withCustomProperties($data['custom_properties'] ?? [])
             ->preservingOriginal()
             ->toMediaCollection($this->mediaCollection)   // 'images'
    )->after(fn () => ModelMediaUpdated::dispatch(owner))

  form: custom_properties.name (maxLength 255), custom_properties.primary (Toggle), media (FileUpload, required, storeFiles(false), imageEditor)
  table: modifyQueryUsing where collection_name = mediaCollection orderBy order_column
         columns: image (small conversion nếu có), file_name, custom_properties.name, custom_properties.primary
         reorderable('order_column')
```

---

## 12. URL / SEO

### 12.1 `Url` model

`Lunar\Models\Url extends BaseModel implements Contracts\Url` — Traits `HasFactory, HasMacros`. `$guarded = []`. Cast `default` = boolean.

| Method | Chi tiết |
|---|---|
| `element()` | MorphTo |
| `language()` | BelongsTo |
| `scopeDefault($q)` | `whereDefault(true)` |

### 12.2 `HasUrls` trait

```php
bootHasUrls():
  static::created(fn (Model $model) => {
      $generator = config('lunar.urls.generator', null);
      if ($generator) app($generator)->handle($model);
  })
  static::deleted(fn (Model $model) => {
      if (! $model->deleted_at) { $model->urls()->delete(); }
  })

urls(): MorphMany => morphMany(Url::modelClass(), 'element')
defaultUrl(): MorphOne => morphOne(...)->whereDefault(true)
localeUrl(?string $locale = null): MorphOne => morphOne(...)->whereHas('language', fn ($q) => $q->where('code', $locale ?: app()->getLocale()))
```

**Hành vi soft delete:** `static::deleted` fire cả khi soft delete. Lúc đó `$model->deleted_at` đã có giá trị → **URL được giữ lại**. Khi force delete (trên model chưa từng bị soft delete) → `deleted_at` null → **URL bị xoá**.

Ngoài ra `ProductObserver` force delete cũng gọi `$product->urls()->delete()`; `CollectionObserver::deleting` **luôn** gọi `$collection->urls()->delete()` (kể cả soft delete); `LanguageObserver::deleting` xoá toàn bộ urls của language.

### 12.3 `UrlGenerator`

`Lunar\Generators\UrlGenerator` — constructor inject `Language::getDefault()` (Blink cached).

```php
handle(Model $model):
    $this->model = $model
    if (! $model->urls->count() && $name = ($model->name ?: $model->attr('name'))) {
        $this->createUrl($name)
    }

createUrl($value):
    $uniqueSlug = $this->getUniqueSlug(Str::slug($value))
    $this->model->urls()->create([
        'default'     => true,
        'language_id' => $this->defaultLanguage->id,
        'slug'        => $uniqueSlug,
    ])

getUniqueSlug($slug):
    $separator = '-'
    $slugs = getExistingSlugs($slug, $separator)     // Collection<element_id, slug>
    if (! $slugs->count() || $slugs->contains($slug) === false) return $slug
    if ($slugs->has($this->model->getKey())) {
        $currentSlug = $slugs->get($this->model->getKey());
        if ($currentSlug === $slug || str_starts_with($currentSlug, $slug)) return $currentSlug;
    }
    $suffix = $this->getSuffix($slug, $separator, $slugs)
    return $slug . $separator . $suffix

getExistingSlugs($slug, $separator):
    Url::where(fn ($q) => $q->where('slug', $slug)->orWhere('slug', 'like', $slug . $separator . '%'))
       ->whereLanguageId($this->defaultLanguage->id)
       ->select(['element_id', 'slug'])
       ->get()->toBase()->pluck('slug', 'element_id')

getSuffix($slug, $separator, $slugs):
    $len = strlen($slug . $separator)
    if ($slugs->search($slug) === $this->model->getKey()) {
        $suffix = explode($separator, $slug);
        return end($suffix);
    }
    $slugs->transform(fn ($value, $key) => (int) substr($value, $len));
    $max = $slugs->max();
    return (string) ($max === 0 ? 2 : $max + 1);      // test-product, test-product-2, test-product-3...
```

**Quy tắc slug:**
- Sinh từ `Str::slug(name)`. `name` ưu tiên **column** `$model->name`, fallback `$model->attr('name')` (attribute_data).
- Chỉ sinh khi `urls` **rỗng** (chưa có URL nào).
- Chỉ sinh cho **default language**.
- Uniqueness **global theo language** — không phân biệt `element_type`. Product "Test" và Collection "Test" sẽ có slug `test` và `test-2`.
- Suffix bắt đầu từ `2` (không phải `1`).
- Nếu model đã có slug bắt đầu bằng slug mới (rename) → giữ slug hiện tại (không tạo suffix mới).

### 12.4 `UrlObserver`

```php
created(url)  → ensureOnlyOneDefault(url)
updated(url)  → ensureOnlyOneDefault(url)
deleted(url)  → nếu url.default:
                  tìm Url::whereDefault(false)
                        ->where('id','!=',url.id)
                        ->whereElementType(url.element_type)
                        ->whereElementId(url.element_id)
                        ->whereLanguageId(url.language_id)
                        ->first()
                  nếu tìm được: set default = true, saveQuietly()

ensureOnlyOneDefault(savedUrl):
    if (savedUrl.default):
        tìm Url::whereDefault(true)->where('id','!=',savedUrl.id)
               ->whereElementType/ElementId/LanguageId (cùng bộ)
               ->first()
        nếu có: set default = false, saveQuietly()
```

**Scope của "default":** per `(element_type, element_id, language_id)`. Một product có thể có 1 default URL cho `en` và 1 default URL cho `fr`.

### 12.5 Route resolution

Lunar **không** cung cấp route/controller. App phải tự implement:
```php
$url = Url::whereSlug($slug)->whereHas('language', fn ($q) => $q->where('code', $locale))->firstOrFail();
$element = $url->element;   // Product | Collection | Brand | ...
```
`ModelManifest::bindModel()` đăng ký route model binding theo tên camelCase của class (`Route::model('product', Product::class)`) — `Base/ModelManifest.php:113-117`.

### 12.6 Config `lunar.urls`

```php
'required'  => true,                        // ảnh hưởng validation admin
'generator' => UrlGenerator::class,         // null = tắt auto-generate
```

### 12.7 Validation (URL)

```
slug        : required, maxLength(255), dehydrate qua Str::slug,
              unique trong bảng urls WHERE element_type = ModelManifest::get(static::$model)
                                            AND language_id = $get('language_id')
              (ignoreRecord: true)
language_id : required, relationship('language', 'name')
default     : Toggle
```
(`packages/admin/src/Support/Resources/Pages/ManageUrlsRelatedRecords.php:50-80`)

---

## 13. TAG

`Lunar\Models\Tag extends BaseModel implements Contracts\Tag`
Traits: `HasFactory, HasMacros, LogsActivity`. `$guarded = []`.

```php
booted(): static::deleting(fn (self $tag) =>
    DB::table(config('lunar.database.table_prefix').'taggables')->where('tag_id', $tag->id)->delete()
)

taggable(): MorphTo

protected function value(): Attribute
    set: fn (?string $value) => $value === null ? null : Str::upper($value)
```

**Business rule:** tag value **luôn uppercase** (mutator). `SyncTags` cũng `Str::upper()` trước `firstOrCreate` để tránh duplicate dưới case-sensitive collation.

### 13.1 `HasTags`

```php
tags(): MorphToMany => morphToMany(Tag::modelClass(), 'taggable', "{$prefix}taggables")->withTimestamps()
syncTags(Collection $tags) => SyncTags::dispatch($this, $tags)
```

### 13.2 `Jobs\SyncTags`

```php
__construct(Model $model, Collection $tags)
handle():
  DB::transaction(function () {
      $tagIds = [];
      $this->tags->map(fn ($tag) => Str::upper($tag))
                 ->each(function ($tag) use (&$tagIds) {
                     $model = Tag::firstOrCreate(['value' => $tag]);
                     $tagIds[] = $model->id;
                 });
      $this->model->tags()->sync($tagIds);
  })
```
`sync()` → tag không còn trong danh sách sẽ bị **detach** (không xoá khỏi bảng `tags`).

### 13.3 Validation
`TagsComponent` — `splitKeys(['Tab', ','])`, suggestions = `Tag::all()->pluck('value')`. Không rule bắt buộc.

---

## 14. CHANNEL

`Lunar\Models\Channel extends BaseModel implements Contracts\Channel`
Traits: `HasDefaultRecord, HasFactory, HasMacros, LogsActivity, SoftDeletes`. `$guarded = []`.

```php
public $casts = ['enabled' => 'boolean'];   // ⚠️ không có cột `enabled` — cast vestigial

setHandleAttribute(?string $val): void { $this->attributes['handle'] = Str::slug($val); }
```

| Method | Chi tiết |
|---|---|
| `channelable()` | MorphTo |
| `discounts()` | `morphedByMany(Discount, 'channelable', "{$prefix}channelables")` |
| `products()` | `morphedByMany(Product, 'channelable', ...)` |
| `collections()` | `morphedByMany(Collection, 'channelable', ...)` |

### 14.1 `Channel::getDefault()`

`HasDefaultRecord`:
```php
scopeDefault($query, $default = true) => $query->whereDefault($default)

static getDefault() {
    $key = 'lunar_default_' . Str::snake(self::class);   // 'lunar_default_lunar_models_channel'
    return Blink::once($key, fn () => self::query()->default(true)->first());
}
```
Blink = cache trong **cùng request** (không phải persistent cache).

### 14.2 `HasChannels` trait

```php
bootHasChannels():
  static::created(function (Model $model) {
      $channels = Channel::get()->mapWithKeys(fn ($channel) => [
          $channel->id => [
              'enabled'   => $channel->default,
              'starts_at' => $channel->default ? now() : null,
              'ends_at'   => null,
          ],
      ]);
      $model->channels()->sync($channels);
  })

channels(): MorphToMany
    => morphToMany(Channel::class, 'channelable', "{$prefix}channelables")
       ->withPivot(['enabled','starts_at','ends_at'])->withTimestamps()

scheduleChannel($channel, ?DateTimeInterface $startsAt = null, ?DateTimeInterface $endsAt = null):
    if ($channel instanceof Model) $channel = collect([$channel]);
    DB::transaction(fn () => $this->channels()->sync(
        $channel->mapWithKeys(fn ($c) => [$c->id => [
            'enabled' => true, 'starts_at' => $startsAt, 'ends_at' => $endsAt,
        ]])
    ))

activeChannels(): MorphToMany
    => channels()
       ->where(fn ($q) => $q->whereNull('starts_at')->orWhere('starts_at', '<=', now()))
       ->where(fn ($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>=', now()))
       ->whereEnabled(true)

scopeChannel($query, ChannelContract|iterable|null $channel = null, ?DateTimeInterface $startsAt = null, ?DateTimeInterface $endsAt = null):
    if (blank($channel)) return $query;
    $startsAt = $startsAt ?: now();
    $endsAt   = $endsAt   ?: now()->addSecond();
    $channelIds = collect();
    if (is_a($channel, Channel::modelClass())) $channelIds = collect([$channel->id]);
    if (is_a($channel, Collection::class))      $channelIds = $channel->pluck('id');
    if (is_array($channel))                     $channelIds = collect($channel)->pluck('id');
    return $query->whereHas('channels', fn ($rel) => $rel
        ->whereIn($this->channels()->getTable().'.channel_id', $channelIds)
        ->where(fn ($q) => $q->whereNull('starts_at')->orWhere('starts_at', '<=', $startsAt))
        ->where(fn ($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>=', $endsAt))
        ->whereEnabled(true)
    );
```

**⚠️ Lưu ý `sync()`:** `scheduleChannel()` dùng `sync()` → **detach mọi channel không có trong danh sách**. Nếu product đang ở channel A, gọi `scheduleChannel(B)` sẽ **mất** channel A. Đây là hành vi nguy hiểm cần note.

**⚠️ `bootHasChannels` dùng `sync()`** → nếu tạo Product khi **chưa có channel nào**, không có row nào. Nếu tạo channel mới sau đó, product **không** tự có channel mới.

### 14.3 `ChannelObserver`

```php
created(channel) → ensureOnlyOneDefault
updated(channel) → ensureOnlyOneDefault
deleted / forceDeleted → no-op

ensureOnlyOneDefault(savedChannel):
    if (savedChannel.default):
        $channel = Channel::whereDefault(true)->where('id','!=',savedChannel.id)->first();
        if ($channel) { $channel->default = false; $channel->saveQuietly(); }
```

### 14.4 Default seed
`lunar:install` → `Channel::create(['name' => 'Webstore', 'handle' => 'webstore', 'default' => true, 'url' => 'http://localhost'])` (nếu chưa có default).

### 14.5 Admin UI
`ChannelRelationManager` — form: `enabled` (Toggle, live, hint khi false), `starts_at` / `ends_at` (DateTimePicker). Table: name, enabled (IconColumn), starts_at, ends_at. `AttachAction` → `sync_with_search(owner)`. `EditAction` → `ModelChannelsUpdated::dispatch(owner)`.

---

## 15. LANGUAGE

`Lunar\Models\Language extends BaseModel implements Contracts\Language`
Traits: `HasDefaultRecord, HasFactory, HasMacros`. `$guarded = []`. **Không** SoftDeletes.

| Method | Chi tiết |
|---|---|
| `urls()` | HasMany |
| `getDefault()` | `Blink::once('lunar_default_lunar_models_language', fn () => self::query()->default(true)->first())` |

### 15.1 `LanguageObserver`

```php
created(language) → ensureOnlyOneDefault
updated(language) → ensureOnlyOneDefault
deleting(language) → DB::transaction(fn () => $language->urls()->delete())
forceDeleted → no-op

ensureOnlyOneDefault(savedLanguage):
    if (savedLanguage.default):
        Language::withoutEvents(fn () =>
            Language::whereDefault(true)->where('id','!=',savedLanguage.id)->update(['default' => false])
        )
```

### 15.2 `HasTranslations` JSON structure

Cột `name`, `label`, `description` của các model dùng `AsCollection`/`AsArrayObject` lưu:

```json
{ "en": "English name", "fr": "Nom français" }
```

Còn `attribute_data` lưu:

```json
{ "name": { "field_type": "Lunar\\FieldTypes\\TranslatedText",
            "value": { "en": { "value": "..." }, "fr": { "value": "..." } } } }
```

Hai cấu trúc **khác nhau** — cần phân biệt khi rebuild:
- `ProductOption.name`, `ProductOptionValue.name`, `Attribute.name`, `AttributeGroup.name` → `{locale: string}`
- `Product.attribute_data.*` → `{handle: {field_type, value}}`, và nếu `TranslatedText` thì `value` là `{locale: {value: string}}`

### 15.3 Default seed
`Language::create(['code' => 'en', 'name' => 'English', 'default' => true])`.

---

## 16. CUSTOMER GROUP ↔ PRODUCT

### 16.1 Pivot `customer_group_product`

| Cột | Kiểu | Default | Ý nghĩa |
|---|---|---|---|
| `customer_group_id` | FK | | |
| `product_id` | FK | | |
| `enabled` | bool, indexed | **false** | Bật availability cho group này |
| `starts_at` | timestamp nullable, indexed | null | |
| `ends_at` | timestamp nullable, indexed | null | |
| `visible` | bool, indexed | **true** | Hiển thị (nhưng không mua được) |
| `purchasable` | bool, indexed | **true** | Mua được |

### 16.2 `Product::customerGroups()`

```php
belongsToMany(CustomerGroup::modelClass(), "{$prefix}customer_group_product")
    ->withPivot(['purchasable','visible','enabled','starts_at','ends_at'])
    ->withTimestamps()
```

### 16.3 `getExtraCustomerGroupPivotValues`

```php
// HasCustomerGroups (default)
public static function getExtraCustomerGroupPivotValues(CustomerGroupContract $customerGroup): array { return []; }

// Product override
public static function getExtraCustomerGroupPivotValues(CustomerGroup $customerGroup): array
{
    return ['purchasable' => $customerGroup->default];
}
```

→ Khi tạo Product: group **default** → `purchasable = true`; group khác → `purchasable = false`.

### 16.4 `HasCustomerGroups` trait

```php
bootHasCustomerGroups():
  static::created(function (Model $model) {
      $model->customerGroups()->sync(
          CustomerGroup::get()->mapWithKeys(fn ($cg) => [$cg->id => [
              'enabled'   => $cg->default,
              'starts_at' => now(),
              'ends_at'   => null,
              'visible'   => $cg->default,
              ...static::getExtraCustomerGroupPivotValues($cg),
          ]])
      );
  })

scheduleCustomerGroup($models, ?DateTimeInterface $starts = null, ?DateTimeInterface $ends = null, array $pivotData = [])
    => schedule(customerGroups(), $models, $starts, $ends, $pivotData)

unscheduleCustomerGroup($models, array $pivotData = [])
    => unschedule(customerGroups(), $models, $pivotData)

applyCustomerGroupScope(Builder $query, Collection $groupIds, DateTimeInterface $startsAt, DateTimeInterface $endsAt):
    $query->whereHas('customerGroups', fn ($rel) => $rel
        ->whereIn($this->customerGroups()->getTable().'.customer_group_id', $groupIds)
        ->where(fn ($q) => $q->whereNull('starts_at')->orWhere('starts_at', '<=', $startsAt))
        ->where(fn ($q) => $q->whereNull('ends_at')->orWhere('ends_at', '>=', $endsAt))
        ->where(fn ($q) => $q->where('enabled', true)->orWhere('visible', true))
    )

scopeCustomerGroup($query, CustomerGroupContract|iterable|null $customerGroup = null, ?DateTimeInterface $startsAt = null, ?DateTimeInterface $endsAt = null):
    if (blank($customerGroup)) return $query;
    ... normalize to groupIds ...
    $startsAt = $startsAt ?: now();
    $endsAt   = $endsAt   ?: now()->addSecond();
    return $this->applyCustomerGroupScope($query, $groupIds, $startsAt, $endsAt);
```

### 16.5 `CanScheduleAvailability` (dùng chung)

```php
schedule(Relation $relation, $models, ?DateTimeInterface $starts, ?DateTimeInterface $ends, array $pivotData = []):
    normalize $models → Collection
    if (! validateScheduling($models)) throw SchedulingException
    $relation->syncWithoutDetaching(getScheduleMapping($models, array_merge([
        'starts_at' => $starts, 'ends_at' => $ends, 'enabled' => true,
    ], $pivotData)))

unschedule(Relation $relation, $models, array $pivotData = []):
    ... array_merge(['starts_at' => null, 'ends_at' => null, 'enabled' => false], $pivotData)

getScheduleMapping(Collection $models, ?array $pivotData): Collection
    => $models->mapWithKeys(fn ($m) => [(is_int($m) ? $m : $m->id) => $pivotData])
```

**Khác biệt với `scheduleChannel`:** dùng `syncWithoutDetaching` (không detach channel/group khác) — an toàn hơn.

`HasCustomerGroups::validateScheduling()`: mỗi item phải là `CustomerGroup` instance → nếu không, `SchedulingException`.

### 16.6 `collection_customer_group`

| Cột | Default |
|---|---|
| `enabled` | false (indexed) |
| `starts_at` | null |
| `ends_at` | null |
| `visible` | true (indexed) |

**Không có `purchasable`.** `Collection::customerGroups()` withPivot `['visible','enabled','starts_at','ends_at']`.

Admin `ManageCollectionAvailability` dùng `CustomerGroupRelationManager::make(['pivots' => ['enabled','visible']])`.

---

## 17. SEARCH INDEXING

### 17.1 `Searchable` trait

```php
trait Searchable {
    use ScoutSearchable;   // Laravel\Scout\Searchable

    getFilterableAttributes() => $this->indexer()->getFilterableFields()
    searchableAs()            => $this->indexer()->searchableAs($this)
    getSortableAttributes()   => $this->indexer()->getSortableFields()
    getScoutKey()             => $this->indexer()->getScoutKey($this)
    getScoutKeyName()         => $this->indexer()->getScoutKeyName($this)
    shouldBeSearchable()      => $this->indexer()->shouldBeSearchable($this)

    makeAllSearchableUsing(Builder $query) => $this->indexer()->makeAllSearchableUsing($query)

    indexer() {
        $config = config('lunar.search.indexers', []);
        return app($config[self::class] ?? ScoutIndexer::class);
    }

    toSearchableArray() => $this->indexer()->toSearchableArray($this, config('scout.driver'))

    searchableUsing() {
        $engines = config('lunar.search.engine_map', []);
        if (isset($engines[self::class])) return app(EngineManager::class)->engine($engines[self::class]);
        return app(EngineManager::class)->engine();
    }
}
```

Model dùng `Searchable`: **Product, Collection, Brand, ProductOption** (và Customer, Order).

### 17.2 `ScoutIndexer` (base)

```php
searchableAs(Model $model):
    $tablePrefix = config('lunar.database.table_prefix');   // 'lunar_'
    $name = str_replace($tablePrefix, '', $model->getTable());
    return config('scout.prefix') . $name;                  // vd: 'xxx_products'

shouldBeSearchable(Model $model): bool => true

makeAllSearchableUsing(Builder $query): Builder => $query

getScoutKey(Model $model): mixed => $model->getKey()
getScoutKeyName(Model $model): mixed => $model->getKeyName()

getSortableFields(): array => ['created_at', 'updated_at']
getFilterableFields(): array => ['__soft_deleted']

toSearchableArray(Model $model): array
    if (! $model->attribute_data) $data = $model->toArray();
    else                          $data = $this->mapSearchableAttributes($model);
    return array_merge(['id' => (string) $model->id], $data);

mapSearchableAttributes(Model $model): array
    $attributes   = AttributeManifest::getSearchableAttributes($model->getMorphClass());
    $attributeData = $model->attribute_data;
    if (!$attributeData) return [];
    $data = [];
    foreach ($attributes as $attribute) {
        $attributeValue = $attributeData->get($attribute->handle);
        if ($attributeValue instanceof TranslatedText) {
            foreach ($attributeValue->getValue() as $locale => $text) {
                $data[$attribute->handle.'_'.$locale] = $text?->getValue();
            }
            continue;
        }
        $data[$attribute->handle] = $model->attr($attribute->handle);
    }
    return $data;
```

### 17.3 `ProductIndexer`

| Field | Loại |
|---|---|
| **Sortable** | `created_at`, `updated_at`, `skus`, `status` |
| **Filterable** | `__soft_deleted`, `skus`, `status` |
| **Eager load** (`makeAllSearchableUsing`) | `thumbnail`, `variants(id,sku,product_id)`, `productType(id,name)`, `brand(id,name)` |

```php
toSearchableArray(Model $model):
    $data = array_merge([
        'id'           => (string) $model->id,
        'status'       => $model->status,
        'product_type' => $model->productType->name,
        'brand'        => $model->brand?->name,
        'created_at'   => (int) $model->created_at->timestamp,
    ], $this->mapSearchableAttributes($model));

    if ($thumbnail = $model->thumbnail) $data['thumbnail'] = $thumbnail->getUrl('small');
    $data['skus'] = $model->variants->pluck('sku')->toArray();
    return $data;
```

**KHÔNG override `shouldBeSearchable`** → **draft products cũng được index**. Storefront phải tự filter `status = published`.

### 17.4 `CollectionIndexer`

| Field | Loại |
|---|---|
| **Sortable** | `created_at`, `updated_at`, `name` |
| **Filterable** | `__soft_deleted`, `name` |
| **Eager load** | none |

```php
toSearchableArray(Model $model):
    return array_merge([
        'id'         => (string) $model->id,
        'created_at' => (int) $model->created_at->timestamp,
    ], $this->mapSearchableAttributes($model));
```
**`name` không được set tường minh** — đến từ `mapSearchableAttributes` (attribute `name` phải có `searchable = true`, mặc định true). Nếu attribute `name` bị set `searchable = false` → collection **không có** field `name` trong index dù `name` nằm trong `getSortableFields()`.

### 17.5 `BrandIndexer`

| Field | Loại |
|---|---|
| **Sortable** | `created_at`, `updated_at`, `name` |
| **Filterable** | `__soft_deleted`, `name` |

```php
toSearchableArray(Model $model):
    return array_merge([
        'id'         => (string) $model->id,
        'name'       => $model->name,          // ← column, không phải attribute
        'created_at' => (int) $model->created_at->timestamp,
    ], $this->mapSearchableAttributes($model));
```

### 17.6 `ProductOptionIndexer`

| Field | Loại |
|---|---|
| **Sortable** | `created_at`, `updated_at` |
| **Filterable** | `__soft_deleted` |
| **Eager load** | `values(id, product_option_id, name)` |

```php
toSearchableArray(Model $model):
    $data['id'] = (string) $model->id;
    foreach ($model->name  as $locale => $name)  $data['name_'.$locale]  = $name;
    foreach ($model->label as $locale => $label) $data['label_'.$locale] = $label;
    foreach ($model->values as $option)
        foreach ($option->name as $locale => $name)
            $data['option_'.$option->id.'_'.$locale] = $name;
    return $data;
```
**Lưu ý:** `foreach ($model->label ...)` — nếu `label` là `null` (cột nullable) → PHP warning/TypeError. Không có guard.

### 17.7 Config `lunar.search`

```php
'models' => [Brand, Collection, Customer, Order, Product, ProductOption],   // + custom

'engine_map' => [
    // Product::class => 'algolia',
    // Order::class   => 'meilisearch',
    // Collection::class => 'meilisearch',
],

'indexers' => [
    Brand::class         => BrandIndexer::class,
    Collection::class    => CollectionIndexer::class,
    Customer::class      => CustomerIndexer::class,
    Order::class         => OrderIndexer::class,
    Product::class       => ProductIndexer::class,
    ProductOption::class => ProductOptionIndexer::class,
],
```

### 17.8 Khi nào reindex

| Trigger | Cơ chế |
|---|---|
| `Model::save()` / `create()` / `update()` | Scout `Searchable` trait hook (`saved` event) → `makeSearchable` / `removeFromSearch` |
| `Model::delete()` (soft) | Scout → `removeFromSearch` (nếu driver hỗ trợ soft-delete thì đánh dấu `__soft_deleted`) |
| `Model::restore()` | Scout → reindex |
| Admin: attach/detach collection-product | `ManageCollectionProducts::reorderTable` → `$product->searchable()`; `AttachAction` → `$product->searchable()` |
| Admin: channel/customer group/media/price/url thay đổi | `sync_with_search($owner)` helper (ChannelRelationManager) hoặc event admin (không tự reindex) |
| Admin: variant inventory | `ProductVariantInventoryUpdated` event — **không** tự reindex trong core |
| CLI | `php artisan lunar:search:index` (wrapper `scout:flush` + `scout:import`) |

`sync_with_search(?Model $model)` (`packages/admin/src/helpers.php:23-51`):
```php
if (! $model) return;
if (in_array(Searchable::class, class_uses_recursive($model))) { $model->searchable(); return; }
if ($model instanceof ProductVariant) $model->product()->first()->searchable();
if ($model instanceof Address)        $model->customer()->first()->searchable();
if (is_lunar_user($model))            foreach ($model->customers()->get() as $c) $c->searchable();
```

### 17.9 CLI `lunar:search:index`

```
signature: lunar:search:index {models?* : Model or space-separated list}
                            {--ignore : chỉ dùng models trong command, bỏ qua config}
                            {--refresh : xoá records trước khi index; không dùng với --flush}
                            {--flush : chỉ xoá, không index; không dùng với --refresh}

handle():
  nếu cả --flush và --refresh → error "You can't use the [--flush] and [--refresh] options together." + FAILURE
  nếu scout.driver == 'meilisearch' và không có command 'lunar:meilisearch:setup'
      → warn cài lunarphp/meilisearch
  $searchables = --ignore ? $models : config('lunar.search.models', [])
  foreach: nếu --flush || --refresh → scout:flush {model}
           nếu !--flush              → scout:import {model}
```

---

## 18. OBSERVERS

Đăng ký trong `LunarServiceProvider::registerObservers()` (`LunarServiceProvider.php:334-356`):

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
// media model
$mediaModel::observe(MediaObserver::class);
```

**⚠️ `BrandObserver` KHÔNG tồn tại.** Brand cleanup nằm trong `Brand::booted()` `deleting` hook.

### 18.1 Bảng tổng hợp

| Observer | Event | Hành vi |
|---|---|---|
| `ProductObserver` | `deleting` | Nếu `isForceDeleting()`: force delete variants (withTrashed), detach collections/customerGroups/productOptions/channels/tags, delete urls. **Luôn**: delete `associations()` + `inverseAssociations()`. |
| `CollectionObserver` | `updated` | `UpdateProductPositions::dispatch($collection)` |
| `CollectionObserver` | `deleting` | detach products, channels; delete urls; detach customerGroups, discounts. **Không** detach brands. |
| `UrlObserver` | `created`, `updated` | `ensureOnlyOneDefault` per `(element_type, element_id, language_id)` |
| `UrlObserver` | `deleted` | Nếu url default → promote 1 url non-default cùng element+language thành default |
| `ProductVariantObserver` | `deleting` | Nếu `isForceDeleting()`: delete prices, detach values, detach images |
| `ProductOptionObserver` | `deleting` | detach products; `values()->each(fn ($v) => $v->delete())` (soft/hard theo model value — value không có SoftDeletes → hard) |
| `ProductOptionValueObserver` | `deleting` | detach variants |
| `ChannelObserver` | `created`, `updated` | `ensureOnlyOneDefault` |
| `LanguageObserver` | `created`, `updated` | `ensureOnlyOneDefault` (mass update `withoutEvents`) |
| `LanguageObserver` | `deleting` | `DB::transaction(fn () => $language->urls()->delete())` |
| `MediaObserver` | `created`, `updated`, `deleted` | `ensureOnlyOnePrimary` trong collection `images` (chi tiết §11.4) |
| `CustomerGroupObserver` | `created`, `updated` | `ensureOnlyOneDefault` |
| `PriceObserver` (ShouldHandleEventsAfterCommit) | `created`, `updated` | Nếu `price->currency->default` và có currency khác `sync_prices = true` → `SyncPriceCurrencies::dispatch($price)` |

### 18.2 `LogsActivity` (spatie/activitylog)

Dùng bởi: Product, ProductVariant, ProductType, AttributeGroup, CollectionGroup, Brand, ProductOption, Channel, Tag, CustomerGroup.

```php
getActivitylogOptions(): LogOptions
    => LogOptions::defaults()
        ->useLogName('lunar')
        ->logAll()
        ->logExcept(array_merge(['updated_at'], static::getActivitylogExcept()))
        ->logOnlyDirty()
        ->dontSubmitEmptyLogs()

addActivitylogExcept(array|string $fields)   // static, merge vào $logExcept
getDefaultLogExcept(): array => []
getActivitylogExcept(): array => array_merge(getDefaultLogExcept(), static::$logExcept)
```

Bảng `activity_log`: `id, log_name, description, subject_type, subject_id, causer_type, causer_id, properties json, batch_uuid, event, timestamps`.

**Không** log: Collection (không dùng trait), Url, Attribute, ProductAssociation, ProductOptionValue, Language, Asset.

---

## 19. JOBS & ACTIONS

### 19.1 `Jobs\Products\Associations\Associate`
`ShouldQueue`, `Dispatchable, InteractsWithQueue, Queueable, SerializesModels`, `$tries = 1`.
Chi tiết §10.4.

### 19.2 `Jobs\Products\Associations\Dissociate`
`ShouldQueue`, `$tries = 1`. Chi tiết §10.4.

### 19.3 `Jobs\Collections\UpdateProductPositions`

```php
ShouldQueue, $tries = 1
public CollectionContract $collection;

__construct(CollectionContract $collection)

handle():
    if ($this->collection->sort == 'custom') return;
    DB::transaction(function () {
        $products = app(SortProducts::class)->execute($this->collection);
        $productSync = $products->values()->mapWithKeys(
            fn ($product, $index) => [$product->id => ['position' => $index + 1]]
        );
        $this->collection->products()->sync($productSync);
    });
```
**⚠️ `sync()`** → detach mọi product không có trong `$products`. Vì `$products` = `$collection->products` (đã load), không mất dữ liệu — nhưng nếu collection có product bị soft-delete (không load được) thì sẽ bị detach.

**Trigger:** `CollectionObserver::updated` → mỗi lần update bất kỳ field nào của collection (kể cả `sort`) đều dispatch job.

### 19.4 `Jobs\Collections\RebuildCollectionTree`

```php
ShouldQueue, $tries = 1
protected array $newTree = [];
protected array $currentTree = [];
protected ?CollectionContract $parent;

__construct(array $newTree, array $currentTree, ?CollectionContract $parent = null)

handle():
    DB::transaction(function () {
        if ($this->parent) {
            Collection::rebuildSubtree($this->parent, collect($this->newTree)->map(fn ($v) => ['id' => $v['id']])->toArray());
            return;
        }
        foreach ($this->newTree as $row) {
            $index = collect($this->currentTree)->search(fn ($node) => $node['id'] == $row['id']);
            $out = array_splice($this->currentTree, $index, 1);
            array_splice($this->currentTree, $row['order'] - 1, 0, $out);
        }
        Collection::rebuildTree($this->currentTree);
    });
```

### 19.5 `Jobs\SyncTags`
Chi tiết §13.2.

### 19.6 `Actions\Collections\SortProducts` / `SortProductsByPrice` / `SortProductsBySku`
Chi tiết §7.5.

**Extension point:** 3 action này được resolve qua container (`app(...)`) → có thể bind override trong service provider.

---

## 20. VALIDATION RULES — BẢNG TỔNG HỢP

### 20.1 Product / Variant (admin)

| Entity | Field | Rule | Nguồn |
|---|---|---|---|
| Product | `product_type_id` | `required` | `ProductResource::getProductTypeFormComponent()` |
| Product | `name` (attr) | `required` | `getBaseNameFormComponent()` |
| Product | `brand_id` | optional | `getBrandFormComponent()` |
| Product | `status` | `in:draft,published` | `EditProduct.php:48-55` |
| Product | `base_price` | `required`, `numeric`, `min:{1/factor}`, `decimal:0,{decimal_places}` | `getBasePriceFormComponent()` |
| Variant | `sku` | `required`, `unique:product_variants` | `getSkuValidation()` |
| Variant | `tax_class_id` | `required` | `getTaxClassIdFormComponent()` |
| Variant | `unit_quantity` | `numeric`, `min:1` | `getUnitQtyFormComponent()` |
| Variant | `quantity_increment` | `numeric` | `getQuantityIncrementFormComponent()` |
| Variant | `min_quantity` | `numeric` | `getMinQuantityFormComponent()` |
| Variant | `stock` | `numeric` | `getStockFormComponent()` |
| Variant | `backorder` | `numeric` | `getBackorderFormComponent()` |
| Variant | `length_value`/`width_value`/`height_value`/`weight_value` | `numeric`, `required`, `min:0`, `max:999999.9999` | `ManageProductShipping::form()` |

### 20.2 Collection / Brand / Option / Association (admin)

| Entity | Field | Rule |
|---|---|---|
| Collection | `name` (attr) | `required` |
| Collection | `collection_group_id` | required (context) |
| CollectionGroup | `name` | `required`, `unique(ignoreRecord)` |
| CollectionGroup | `handle` | `required`, `unique(ignoreRecord)` |
| Brand | `name` | `required` |
| ProductOption (widget) | `configuredOptions` | `array` |
| ProductOption (widget) | `configuredOptions.*.value` | `required|string` |
| ProductOption (widget) | `configuredOptions.*.option_values.*.value` | `required|string` |
| ProductAssociation | `product_target_id` | `required` |
| ProductAssociation | `type` | `required`, `in:array_keys(ProductAssociation::getTypes())` |
| Url | `slug` | `required`, `maxLength:255`, `unique` per `(element_type, language_id)` ignoreRecord |
| Url | `language_id` | `required` |

### 20.3 Cart-line (core, runtime)

| Validator | Rule | Message |
|---|---|---|
| `CartLineQuantity` | `quantity >= 1` | `lunar::exceptions.invalid_cart_line_quantity` |
| | `quantity <= 1_000_000` | `lunar::exceptions.maximum_cart_line_quantity` |
| | `quantity >= purchasable.min_quantity` | `lunar::exceptions.minimum_quantity` |
| | `quantity % quantity_increment == 0` | `lunar::exceptions.quantity_increment` |
| `CartLineStock` | `purchasable.canBeFulfilledAtQuantity(quantity)` | `'Item is not available at this quantity.'` |
| `CartLineAvailability` | product phải ở channel + customer group với `enabled && purchasable` trong cửa sổ thời gian | `lunar::exceptions.carts.line_not_purchasable` |

### 20.4 Field type validation (runtime, khi set value)

| FieldType | Điều kiện fail | Exception message |
|---|---|---|
| `Text` | truthy & !string & !numeric & !bool | `Lunar\FieldTypes\Text value must be a string.` |
| `TranslatedText` | !Collection (sau khi wrap array) | `Lunar\FieldTypes\TranslatedText value must be a collection.` |
| `TranslatedText` | item không phải `Text` | `Lunar\FieldTypes\TranslatedText only supports Lunar\FieldTypes\Text field types.` |
| `Number` | !blank & !is_numeric | `Lunar\FieldTypes\Number value must be numeric.` |
| `Toggle` | truthy & is_array | `Lunar\FieldTypes\Toggle value must be a string or boolean.` |
| `Dropdown` | truthy & !is_string | `Lunar\FieldTypes\Dropdown value must be a string.` |
| `ListField` | !is_array | `Lunar\FieldTypes\ListField value must be an array.` |
| `AsAttributeData` cast | `field_type` không implement `FieldType` | `FieldTypeException('This field type is not supported.')` |

### 20.5 Core validation rules classes

| Class | Mục đích |
|---|---|
| `Lunar\Rules\MaxDecimalPlaces($maxDecimals = 2)` | Fail nếu số chữ số thập phân > max. Message: `'The :attribute must be no more than {n} decimal place(s).'` |
| `Lunar\Rules\ValidCoupon` | Resolve `config('lunar.discounts.coupon_validator')` → `validate($value)`. Fail: `'The :attribute is not valid or has been used too many times'` |

---

## 21. SEQUENCE DIAGRAMS

### 21.1 Product create

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant UI as Filament ProductResource
    participant P as Product (Eloquent)
    participant CH as HasChannels
    participant CG as HasCustomerGroups
    participant UR as HasUrls
    participant GEN as UrlGenerator
    participant SC as Scout/Searchable
    participant AL as activitylog

    Admin->>UI: submit form (product_type_id, status, brand_id, attribute_data)
    UI->>UI: validate product_type_id required, name required, attributes required
    UI->>P: Product::create(fillable)
    P->>P: INSERT lunar_products
    P-->>CH: "created" event
    CH->>CH: channels = Channel::all() mapTo [id => {enabled: default, starts_at: default?now:null, ends_at:null}]
    CH->>P: channels()->sync(channels)
    P-->>CG: "created" event
    CG->>CG: groups = CustomerGroup::all() mapTo [id => {enabled: default, starts_at: now, ends_at: null, visible: default, purchasable: default}]
    CG->>P: customerGroups()->sync(groups)
    P-->>UR: "created" event
    alt config('lunar.urls.generator') != null
        UR->>GEN: app(generator)->handle($product)
        GEN->>GEN: if urls empty and (name || attr('name'))
        GEN->>GEN: slug = getUniqueSlug(Str::slug(name))
        GEN->>P: urls()->create({slug, default:true, language_id: defaultLanguage.id})
    else generator null
        UR->>UR: no-op
    end
    P-->>SC: "saved" event
    SC->>SC: toSearchableArray() -> ProductIndexer
    SC->>SC: push to Scout engine (sync or queue)
    P-->>AL: "created" event
    AL->>AL: INSERT activity_log (log_name=lunar, event=created, properties=all attrs)
    UI-->>Admin: redirect to edit page
```

### 21.2 Product publish

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant UI as EditProduct
    participant P as Product
    participant SC as Scout
    participant AL as activitylog
    participant V as ProductVariant

    Admin->>UI: EditAction "update_status" -> Radio status = published
    UI->>P: update({status: 'published'})
    P->>P: UPDATE lunar_products SET status='published'
    P-->>AL: "updated" event -> activity_log (old vs new, logOnlyDirty)
    P-->>SC: "saved" event -> reindex (status field)
    Note over P: Không có hook nào bật channel / customer group
    Admin->>UI: (tuỳ chọn) ManageProductAvailability -> bật channel + customer group
    UI->>P: channels()->updateExistingPivot(id, {enabled: true, starts_at, ends_at})
    UI->>P: customerGroups()->updateExistingPivot(id, {enabled: true, visible: true, purchasable: true})
    Note over V: Sau khi published, V::isPurchasable() trả true
    V->>V: !trashed && product && !product.trashed && product.status=='published'
```

### 21.3 Variant create (từ ProductOptionsWidget)

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant W as ProductOptionsWidget
    participant DB as Database
    participant PO as ProductOption
    participant POV as ProductOptionValue
    participant PV as ProductVariant
    participant MAP as MapVariantsToProductOptions
    participant P as Product

    Admin->>W: mở widget -> mount() -> configureBaseOptions()
    W->>P: productOptions()->with('values')
    W->>MAP: map(optionValues, variants, fillMissing:false)
    MAP->>MAP: Arr::permutate(optionValues)
    MAP-->>W: permutations [{key, variant_id, copied_id, sku, price, stock, values}]
    Admin->>W: thêm/sửa option + value, bấm "Save variants"
    W->>W: validate configuredOptions.*.value required|string
    W->>DB: beginTransaction
    W->>W: storeConfiguredOptions()
    loop mỗi configuredOption
        alt option mới (id null)
            W->>PO: new ProductOption({shared:false}); name[lang]=value; label[lang]=value; handle=Str::slug(value); save()
        else option shared
            W->>W: skip (không sửa)
        end
        loop mỗi optionValue
            W->>POV: new/find ProductOptionValue; name[lang]=value; position=index; save()
        end
    end
    alt variants rỗng
        W->>PV: giữ variant đầu, values()->detach()
        W->>PO: xoá các option exclusive của product
        W->>P: productOptions()->shared()->detach()
        W->>PV: soft delete các variant còn lại
    else có variants
        loop mỗi variantData
            alt có variant_id
                W->>PV: find(variant_id)
            else có copied_id
                W->>PV: find(copied_id)->replicate(); save()
            else
                W->>PV: copied_id = product.variants min(id) -> replicate; save()
            end
            W->>PV: update(sku, attribute_data)
            W->>PV: values()->sync(mapOptionValuesToIds(values))
            W->>PV: basePrices()->updateOrCreate(price)
        end
    end
    W->>DB: commit
    W->>P: ProductVariantOptionsUpdated::dispatch(product)
```

### 21.4 Collection tree move

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant TV as CollectionTreeView
    participant C as Collection
    participant NS as Nestedset NodeTrait
    participant DB as Database
    participant OBS as CollectionObserver
    participant JOB as UpdateProductPositions

    Admin->>TV: drag node A after node S (cùng cấp)
    TV->>DB: beginTransaction
    TV->>C: Collection::find(movedId), Collection::find(siblingId)
    TV->>NS: $moved->afterNode($sibling)->save()
    NS->>NS: actionAfter -> shift _lft/_rgt trong scope collection_group_id
    NS->>DB: UPDATE lunar_collections SET _lft, _rgt, parent_id
    TV->>TV: reload children của parent (hoặc root nodes)
    TV->>DB: commit
    TV-->>Admin: notification "collections-reordered success"

    Note over Admin,C: Move sang parent khác (MoveCollection)
    Admin->>C: parent()->associate($target)->save()
    C->>NS: saving -> callPendingAction -> actionMove
    NS->>DB: rebuild subtree bounds

    Note over Admin,C: Make root
    Admin->>C: makeRoot()->save()
    NS->>DB: set parent_id=null, _lft/_rgt mới

    C-->>OBS: "updated" event
    OBS->>JOB: UpdateProductPositions::dispatch(collection)
    JOB->>JOB: if sort == 'custom' return
    JOB->>JOB: else SortProducts -> sync positions
```

### 21.5 URL generation

```mermaid
sequenceDiagram
    autonumber
    participant M as Model (Product/Collection/Brand)
    participant UR as HasUrls
    participant GEN as UrlGenerator
    participant L as Language
    participant U as Url
    participant OBS as UrlObserver

    M->>M: INSERT / created
    M-->>UR: "created" event
    UR->>UR: $generator = config('lunar.urls.generator')
    alt generator == null
        UR-->>M: no-op
    else generator != null
        UR->>GEN: handle($model)
        GEN->>L: Language::getDefault() (Blink cached)
        L-->>GEN: defaultLanguage
        GEN->>GEN: if (! $model->urls->count() && $name = ($model->name ?: $model->attr('name')))
        GEN->>GEN: slug = Str::slug($name)
        GEN->>U: Url::where(slug = slug OR slug LIKE 'slug-%')->whereLanguageId(default)->select(element_id, slug)->pluck(slug, element_id)
        U-->>GEN: slugs
        alt không collision
            GEN->>GEN: uniqueSlug = slug
        else collision & model đã có slug bắt đầu bằng slug
            GEN->>GEN: uniqueSlug = currentSlug
        else collision
            GEN->>GEN: suffix = max(numeric suffix) + 1 (bắt đầu 2)
            GEN->>GEN: uniqueSlug = slug . '-' . suffix
        end
        GEN->>M: urls()->create({slug: uniqueSlug, default: true, language_id: defaultLanguage.id})
        M->>U: INSERT lunar_urls
        U-->>OBS: "created" event
        OBS->>OBS: ensureOnlyOneDefault(url) per (element_type, element_id, language_id)
        OBS->>U: url khác default=true -> default=false, saveQuietly()
    end
```

### 21.6 Media upload

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant MRM as MediaRelationManager
    participant M as Model (Product/Collection/Brand)
    participant SP as Spatie MediaLibrary
    participant MED as media table
    participant OBS as MediaObserver
    participant DEF as StandardMediaDefinitions

    Admin->>MRM: CreateAction (FileUpload media, custom_properties.name, custom_properties.primary)
    MRM->>MRM: validate media required
    MRM->>M: addMediaFromString($data['media']->get())
    MRM->>SP: ->usingFileName(originalName)
    MRM->>SP: ->withCustomProperties(custom_properties)
    MRM->>SP: ->preservingOriginal()
    MRM->>SP: ->toMediaCollection('images')
    SP->>DEF: registerMediaCollections(model)
    DEF->>DEF: mediaCollections = []; addMediaCollection('images'); fallback url/path
    DEF->>DEF: registerCollectionConversions: zoom 500, large 800, medium 500
    SP->>MED: INSERT media {model_type, model_id, collection_name:'images', custom_properties, ...}
    SP->>SP: generate conversions (small 300x300, zoom, large, medium) theo queue config
    MED-->>OBS: "created" event
    OBS->>OBS: ensureOnlyOnePrimary(media)
    alt media.custom_properties.primary == true
        OBS->>MED: mọi media khác (primary !== false) -> primary = false
    else collection rỗng
        OBS->>MED: media.primary = true
    else chưa có primary nào
        OBS->>MED: collection.first().primary = true
    end
    MRM->>MRM: ModelMediaUpdated::dispatch(owner)
```

### 21.7 Search reindex

```mermaid
sequenceDiagram
    autonumber
    participant M as Model
    participant S as Searchable trait
    participant IDX as Indexer (ProductIndexer...)
    participant AM as AttributeManifest
    participant SC as Laravel Scout
    participant ENG as Engine (meilisearch/algolia/database)

    M->>M: save() / create() / update() / delete() / restore()
    M-->>S: "saved" / "deleted" event
    S->>S: searchableUsing() -> config('lunar.search.engine_map')[class] ?? default engine
    S->>IDX: indexer() -> config('lunar.search.indexers')[class] ?? ScoutIndexer
    S->>IDX: shouldBeSearchable($model)
    IDX-->>S: true (mặc định)
    S->>IDX: searchableAs($model) -> config('scout.prefix') + table (bỏ lunar_)
    S->>IDX: toSearchableArray($model, config('scout.driver'))
    IDX->>AM: getSearchableAttributes($model->getMorphClass())
    AM-->>IDX: Collection<Attribute> (whereSearchable(true), cached)
    IDX->>IDX: mapSearchableAttributes: TranslatedText -> handle_locale; khác -> attr(handle)
    IDX-->>S: array
    S->>SC: makeSearchable / removeFromSearch
    SC->>ENG: index / delete document

    Note over M,ENG: CLI full reindex
    Note over M: php artisan lunar:search:index
    Note over M: -> scout:flush {model} (nếu --flush hoặc --refresh)
    Note over M: -> scout:import {model} (nếu không --flush)
```

---

## 22. FLOWCHARTS

### 22.1 Product visibility resolution

```mermaid
flowchart TD
    A["Storefront query Product"] --> B{"scopeStatus được gọi?"}
    B -- "có" --> B1["WHERE status = X"]
    B -- "không" --> C{"scopeChannel được gọi?"}
    B1 --> C
    C -- "không" --> D{"scopeCustomerGroup được gọi?"}
    C -- "có" --> C1["whereHas channels:<br/>channel_id IN ids<br/>AND enabled = true<br/>AND (starts_at IS NULL OR starts_at &lt;= startsAt)<br/>AND (ends_at IS NULL OR ends_at &gt;= endsAt)"]
    C1 --> D
    D -- "không" --> E["Product::get()"]
    D -- "có" --> D1["whereHas customerGroups:<br/>customer_group_id IN ids<br/>AND (starts_at IS NULL OR starts_at &lt;= startsAt)<br/>AND (ends_at IS NULL OR ends_at &gt;= endsAt)<br/>AND (enabled = true OR visible = true)"]
    D1 --> E
    E --> F{"deleted_at != null?"}
    F -- "có" --> F1["SoftDeletes global scope loại bỏ<br/>(trừ khi withTrashed)"]
    F -- "không" --> G{"Product.status"}
    F1 --> G
    G -- "draft" --> H["Hiển thị được nhưng variant KHÔNG purchasable"]
    G -- "published" --> I{"Variant.isPurchasable()?"}
    I --> J["!variant.trashed<br/>AND product exists<br/>AND !product.trashed<br/>AND product.status == published"]
    J -- "true" --> K["canBeFulfilledAtQuantity(q)"]
    J -- "false" --> L["Không thể thêm vào cart"]
    K --> M{"purchasable == always?"}
    M -- "có" --> N["Cho phép mọi quantity"]
    M -- "không" --> O{"purchasable == in_stock?"}
    O -- "có" --> P{"q &lt;= stock?"}
    O -- "không" --> Q{"q &lt;= stock + backorder?"}
    P -- "có" --> N
    P -- "không" --> L
    Q -- "có" --> N
    Q -- "không" --> L
```

### 22.2 Variant purchasability

```mermaid
flowchart TD
    START(["Variant được xét purchasable"]) --> A{"variant.trashed?"}
    A -- "có" --> FAIL["isPurchasable = false"]
    A -- "không" --> B{"variant.product != null?"}
    B -- "không" --> FAIL
    B -- "có" --> C{"product.trashed?"}
    C -- "có" --> FAIL
    C -- "không" --> D{"product.status == published?"}
    D -- "không" --> FAIL
    D -- "có" --> PASS["isPurchasable = true"]

    PASS --> E["canBeFulfilledAtQuantity(q)"]
    E --> F{"purchasable == always?"}
    F -- "có" --> OK["true"]
    F -- "không" --> G{"purchasable == in_stock?"}
    G -- "có" --> H{"q &lt;= stock?"}
    G -- "không" --> I{"q &lt;= stock + backorder?"}
    H -- "có" --> OK
    H -- "không" --> NOK["false"]
    I -- "có" --> OK
    I -- "không" --> NOK

    OK --> J["CartLineAvailability"]
    J --> K{"cart.channel_id?"}
    K -- "có" --> L["Channel::find(cart.channel_id)"]
    K -- "không" --> M["Channel::getDefault()"]
    L --> N{"channel null?"}
    M --> N
    N -- "có" --> PASS2["pass (không enforce)"]
    N -- "không" --> O{"cart.customer.customerGroups rỗng?"}
    O -- "không rỗng" --> P["dùng groups đó"]
    O -- "rỗng" --> Q["CustomerGroup::getDefault()"]
    Q --> R{"default null?"}
    R -- "có" --> PASS2
    R -- "không" --> S["dùng default group"]
    P --> T["Query Product"]
    S --> T
    T --> U{"Product tồn tại với:<br/>channel(channel) AND<br/>customerGroups: id IN groups,<br/>enabled = true, purchasable = true,<br/>starts_at null/&lt;=now, ends_at null/&gt;=now"}
    U -- "có" --> PASS3["pass"]
    U -- "không" --> FAIL2["fail: line_not_purchasable"]
```

### 22.3 Collection tree

```mermaid
flowchart TD
    G["CollectionGroup"] --> R1["Root A<br/>_lft=1 _rgt=10 parent_id=null"]
    R1 --> C1["Child A1<br/>_lft=2 _rgt=5 parent_id=A"]
    R1 --> C2["Child A2<br/>_lft=6 _rgt=9 parent_id=A"]
    C1 --> D1["Grandchild A1a<br/>_lft=3 _rgt=4 parent_id=A1"]
    R1 --> R2["Root B<br/>_lft=11 _rgt=12 parent_id=null"]

    subgraph SG1["Scope: collection_group_id"]
        R1
        C1
        C2
        D1
        R2
    end

    subgraph SG2["Thao tác nested set"]
        OP1["makeRoot()<br/>parent_id=null, rebuild bounds"]
        OP2["appendToNode(parent)<br/>chèn cuối children"]
        OP3["prependToNode(parent)<br/>chèn đầu children"]
        OP4["afterNode(sibling)<br/>chèn sau sibling"]
        OP5["beforeNode(sibling)<br/>chèn trước sibling"]
        OP6["delete()<br/>refreshNode rồi deleteDescendants"]
        OP7["restore()<br/>restoreDescendants(deletedAt)"]
    end

    OP1 -.-> R1
    OP2 -.-> R1
    OP3 -.-> R1
    OP4 -.-> C2
    OP5 -.-> C1
    OP6 -.-> D1
    OP7 -.-> D1

    subgraph SG3["Ràng buộc"]
        X1["DELETE bị chặn nếu children()->exists()<br/>(DeleteCollection action)"]
        X2["EditCollection: chọn target_collection<br/>rồi prependToNode(target) cho từng child<br/>hoặc descendants()->delete()"]
        X3["Target không được là descendant của record<br/>(chống cycle)"]
        X4["CollectionGroup không xoá được nếu còn collections"]
    end
```

---

## 23. ER DIAGRAM

```mermaid
erDiagram
    PRODUCT_TYPES ||--o{ PRODUCTS : "product_type_id"
    BRANDS ||--o{ PRODUCTS : "brand_id (nullable)"
    PRODUCTS ||--o{ PRODUCT_VARIANTS : "product_id"
    TAX_CLASSES ||--o{ PRODUCT_VARIANTS : "tax_class_id"

    PRODUCT_TYPES ||--o{ ATTRIBUTABLES : "attributable (morph)"
    PRODUCTS ||--o{ ATTRIBUTABLES : "attributable (morph)"
    PRODUCT_VARIANTS ||--o{ ATTRIBUTABLES : "attributable (morph)"
    COLLECTIONS ||--o{ ATTRIBUTABLES : "attributable (morph)"
    BRANDS ||--o{ ATTRIBUTABLES : "attributable (morph)"
    CUSTOMER_GROUPS ||--o{ ATTRIBUTABLES : "attributable (morph)"
    ATTRIBUTES ||--o{ ATTRIBUTABLES : "attribute_id"
    ATTRIBUTE_GROUPS ||--o{ ATTRIBUTES : "attribute_group_id"

    COLLECTION_GROUPS ||--o{ COLLECTIONS : "collection_group_id"
    COLLECTIONS ||--o{ COLLECTIONS : "parent_id (nested set _lft/_rgt)"
    COLLECTIONS ||--o{ COLLECTION_PRODUCT : "collection_id"
    PRODUCTS ||--o{ COLLECTION_PRODUCT : "product_id"

    BRANDS ||--o{ BRAND_COLLECTION : "brand_id"
    COLLECTIONS ||--o{ BRAND_COLLECTION : "collection_id"
    BRANDS ||--o{ BRAND_DISCOUNT : "brand_id"
    COLLECTIONS ||--o{ COLLECTION_DISCOUNT : "collection_id"

    PRODUCT_OPTIONS ||--o{ PRODUCT_OPTION_VALUES : "product_option_id"
    PRODUCTS ||--o{ PRODUCT_PRODUCT_OPTION : "product_id"
    PRODUCT_OPTIONS ||--o{ PRODUCT_PRODUCT_OPTION : "product_option_id"
    PRODUCT_OPTION_VALUES ||--o{ POV_VARIANT : "value_id"
    PRODUCT_VARIANTS ||--o{ POV_VARIANT : "variant_id"

    PRODUCTS ||--o{ PRODUCT_ASSOCIATIONS : "product_parent_id"
    PRODUCTS ||--o{ PRODUCT_ASSOCIATIONS : "product_target_id"

    PRODUCTS ||--o{ MEDIA : "model (morph)"
    COLLECTIONS ||--o{ MEDIA : "model (morph)"
    BRANDS ||--o{ MEDIA : "model (morph)"
    PRODUCT_OPTIONS ||--o{ MEDIA : "model (morph)"
    PRODUCT_OPTION_VALUES ||--o{ MEDIA : "model (morph)"
    ASSETS ||--o{ MEDIA : "model (morph)"
    MEDIA ||--o{ MEDIA_PRODUCT_VARIANT : "media_id"
    PRODUCT_VARIANTS ||--o{ MEDIA_PRODUCT_VARIANT : "product_variant_id"

    PRODUCTS ||--o{ URLS : "element (morph)"
    COLLECTIONS ||--o{ URLS : "element (morph)"
    BRANDS ||--o{ URLS : "element (morph)"
    LANGUAGES ||--o{ URLS : "language_id"

    PRODUCTS ||--o{ TAGGABLES : "taggable (morph)"
    TAGS ||--o{ TAGGABLES : "tag_id"

    CHANNELS ||--o{ CHANNELABLES : "channel_id"
    PRODUCTS ||--o{ CHANNELABLES : "channelable (morph)"
    COLLECTIONS ||--o{ CHANNELABLES : "channelable (morph)"
    DISCOUNTS ||--o{ CHANNELABLES : "channelable (morph)"

    CUSTOMER_GROUPS ||--o{ CUSTOMER_GROUP_PRODUCT : "customer_group_id"
    PRODUCTS ||--o{ CUSTOMER_GROUP_PRODUCT : "product_id"
    CUSTOMER_GROUPS ||--o{ COLLECTION_CUSTOMER_GROUP : "customer_group_id"
    COLLECTIONS ||--o{ COLLECTION_CUSTOMER_GROUP : "collection_id"

    PRODUCT_VARIANTS ||--o{ PRICES : "priceable (morph)"

    PRODUCT_TYPES {
        bigint id PK
        string name
    }
    PRODUCTS {
        bigint id PK
        bigint brand_id FK "nullable"
        bigint product_type_id FK
        string status "indexed"
        json attribute_data
        timestamp deleted_at
    }
    PRODUCT_VARIANTS {
        bigint id PK
        bigint product_id FK
        bigint tax_class_id FK
        json attribute_data "nullable"
        string tax_ref "nullable"
        int unit_quantity "default 1"
        int quantity_increment "default 1"
        int min_quantity "default 1"
        string sku "nullable"
        string gtin "nullable"
        string mpn "nullable"
        string ean "nullable"
        decimal length_value
        string length_unit
        decimal width_value
        string width_unit
        decimal height_value
        string height_unit
        decimal weight_value
        string weight_unit "default kg"
        decimal volume_value
        string volume_unit
        bool shippable "default true"
        int stock "default 0"
        int backorder "default 0"
        string purchasable "default always"
        timestamp deleted_at
    }
    ATTRIBUTE_GROUPS {
        bigint id PK
        string attributable_type
        json name
        string handle UK
        int position
    }
    ATTRIBUTES {
        bigint id PK
        string attribute_type
        bigint attribute_group_id FK
        int position
        json name
        json description
        string handle
        string section
        string type
        bool required
        string default_value
        json configuration
        bool system
        bool searchable
        bool filterable
        string validation_rules
    }
    ATTRIBUTABLES {
        bigint id PK
        string attributable_type
        bigint attributable_id
        bigint attribute_id FK
    }
    COLLECTION_GROUPS {
        bigint id PK
        string name
        string handle UK
    }
    COLLECTIONS {
        bigint id PK
        bigint collection_group_id FK
        int _lft
        int _rgt
        int parent_id "nullable"
        string type "default static"
        json attribute_data
        string sort "default custom"
        timestamp deleted_at
    }
    COLLECTION_PRODUCT {
        bigint id PK
        bigint collection_id FK
        bigint product_id FK
        int position "default 1"
    }
    COLLECTION_CUSTOMER_GROUP {
        bigint id PK
        bigint collection_id FK
        bigint customer_group_id FK
        bool enabled
        timestamp starts_at
        timestamp ends_at
        bool visible
    }
    BRANDS {
        bigint id PK
        string name
        json attribute_data
    }
    BRAND_COLLECTION {
        bigint id PK
        bigint brand_id FK
        bigint collection_id FK
    }
    BRAND_DISCOUNT {
        bigint id PK
        bigint brand_id FK
        bigint discount_id FK
        string type "default limitation"
    }
    COLLECTION_DISCOUNT {
        bigint id PK
        bigint discount_id FK
        bigint collection_id FK
        string type "default limitation"
    }
    PRODUCT_OPTIONS {
        bigint id PK
        json name
        json label
        string handle "indexed"
        bool shared "default false"
        jsonb meta
    }
    PRODUCT_OPTION_VALUES {
        bigint id PK
        bigint product_option_id FK
        json name
        int position "default 0"
        jsonb meta
    }
    PRODUCT_PRODUCT_OPTION {
        bigint id PK
        bigint product_id FK
        bigint product_option_id FK
        smallint position
    }
    POV_VARIANT {
        bigint id PK
        bigint value_id FK
        bigint variant_id FK
    }
    PRODUCT_ASSOCIATIONS {
        bigint id PK
        bigint product_parent_id FK
        bigint product_target_id FK
        string type "indexed"
    }
    MEDIA {
        bigint id PK
        string model_type
        bigint model_id
        uuid uuid
        string collection_name
        string name
        string file_name
        string mime_type
        string disk
        bigint size
        json custom_properties
        json generated_conversions
        int order_column
    }
    MEDIA_PRODUCT_VARIANT {
        bigint id PK
        bigint media_id FK
        bigint product_variant_id FK
        bool primary "default false"
        smallint position "default 1"
    }
    ASSETS {
        bigint id PK
    }
    URLS {
        bigint id PK
        bigint language_id FK
        string element_type
        bigint element_id
        string slug "indexed"
        bool default "default false"
    }
    TAGS {
        bigint id PK
        string value "indexed, UPPERCASE"
    }
    TAGGABLES {
        bigint id PK
        bigint tag_id FK
        string taggable_type
        bigint taggable_id
    }
    CHANNELS {
        bigint id PK
        string name
        string handle UK
        bool default "default false"
        string url
        timestamp deleted_at
    }
    CHANNELABLES {
        bigint id PK
        bigint channel_id FK
        string channelable_type
        bigint channelable_id
        bool enabled "default false"
        datetime starts_at
        datetime ends_at
    }
    LANGUAGES {
        bigint id PK
        string code UK
        string name
        bool default "default false"
    }
    CUSTOMER_GROUP_PRODUCT {
        bigint id PK
        bigint customer_group_id FK
        bigint product_id FK
        bool enabled "default false"
        timestamp starts_at
        timestamp ends_at
        bool visible "default true"
        bool purchasable "default true"
    }
    PRICES {
        bigint id PK
        bigint customer_group_id FK
        bigint currency_id FK
        string priceable_type
        bigint priceable_id
        int price
        int compare_price
        int min_quantity "default 1"
    }
```

---

## 24. EDGE CASES & ERROR HANDLING

### 24.1 Product đã bị xoá nhưng còn trong cart

| Tình huống | Hành vi |
|---|---|
| Product soft-deleted, cart line còn | `ProductVariant::isPurchasable()` → `$this->product` load qua `withTrashed()` → `product->trashed()` true → **false**. `CartLineAvailability` → `fail('purchasable', line_not_purchasable)`. |
| Variant soft-deleted | `$this->trashed()` true → `isPurchasable()` false. `CartLineAvailability` bước 3: `$purchasable instanceof ProductVariantContract` → đi vào nhánh channel/group, **không** gọi `isPurchasable()` trực tiếp! ⚠️ Nhánh `isProductPurchasable()` chỉ query `Product` theo id — **không** kiểm tra variant trashed. Vì vậy variant soft-deleted vẫn **pass** `CartLineAvailability` nếu product còn published. `CartLineStock` vẫn chạy (`canBeFulfilledAtQuantity` không check trashed). |
| Product force-deleted, cart line còn | `ProductVariant` cũng bị force delete → `cart.lines.purchasable` morphTo trả `null` → `CartLineAvailability` bước 2 `! $purchasable instanceof Purchasable` → **pass** (không chặn). `CartLineStock` → `$purchasable->canBeFulfilledAtQuantity()` → **fatal error** (null method call). ⚠️ **Bug cần fix khi rebuild.** |
| Product draft, cart line còn | `isPurchasable()` false. Nhưng `CartLineAvailability` (nhánh ProductVariant) **không** gọi `isPurchasable()` → vẫn pass nếu channel/group OK. Chỉ chặn ở `ValidateCartForOrderCreation` nếu có dùng `isPurchasable()` (không có trong core). ⚠️ |

**Khuyến nghị rebuild:** luôn kiểm tra `purchasable != null && purchasable.isPurchasable()` ở mọi validator.

### 24.2 Variant không có price

| Tình huống | Hành vi |
|---|---|
| Variant không có `Price` cho currency | `PricingManager::get()` → `MissingCurrencyPriceException` |
| Variant không có price nào | nt |
| `SortProductsByPrice` gặp variant không price | `getMinPrice` trả `null` (min của collection rỗng) → so sánh `null > null` = false → giữ nguyên thứ tự |
| Variant không có `tax_class_id` | FK NOT NULL → insert fail ở DB |
| Variant không có `sku` | `getIdentifier()` trả `null` → `getOption()` OK nhưng order line `identifier` null. Không có validation core. |
| `SortProductsBySku` gặp product không variant | `$current->variants()->orderBy(...)->first()` = null → `->sku` **fatal error** |

### 24.3 Thiếu translation

| Tình huống | Hành vi |
|---|---|
| `attribute_data.name` thiếu locale `fr` | `translateAttribute('name', 'fr')` → `Arr::get($translations, 'fr', Arr::first($translations))` → fallback locale đầu tiên |
| Locale đầu tiên có `Text` value rỗng | `$value->getValue()` falsy → tìm `$translations->first(fn ($v) => $v->getValue())` → value không rỗng đầu tiên, hoặc `null` |
| `attribute_data` không có handle `name` | `translateAttribute('name')` → `null` |
| `ProductOption.name` thiếu locale | `translate('name')` → `Arr::get($values, $locale, Arr::first($values))` |
| `ProductOption.label` null | `ProductOptionIndexer::toSearchableArray` `foreach ($model->label ...)` → **TypeError/warning** |
| `name` attribute type là `Text` thay vì `TranslatedText` | `translateAttribute` trả string trực tiếp (`! $value instanceof FieldType` → `return $field->getValue()`) |
| `Language::getDefault()` null (chưa seed) | `UrlGenerator::__construct` → `$this->defaultLanguage = null`; `createUrl` → `$this->defaultLanguage->id` → **fatal error**. Không có guard. |

### 24.4 Duplicate slug

| Tình huống | Hành vi |
|---|---|
| 2 product cùng tên | `UrlGenerator` → `test-product`, `test-product-2` |
| 3 product cùng tên | `test-product`, `test-product-2`, `test-product-3` |
| Product tên "Test Product 2" khi đã có "Test Product" | Slug `test-product-2`; nếu đã tồn tại → suffix tính từ `max(substr(slug, len))` → `test-product-2-2`? Không — `getExistingSlugs('test-product-2')` chỉ lấy slug `test-product-2` hoặc `test-product-2-%`; suffix = `2+1 = 3` → `test-product-2-3`. |
| Product và Collection cùng tên | Collision **toàn cục theo language** → 1 trong 2 nhận suffix. |
| Admin tạo URL trùng | Validation `unique` per `(element_type, language_id)` → **chặn** (khác với generator global). ⚠️ Không nhất quán. |
| 2 URL cùng `default = true` cho cùng element+language | `UrlObserver` set cái cũ thành `false` |
| Xoá URL default | `UrlObserver::deleted` promote 1 URL non-default cùng element+language |
| Rename product khi đã có URL | `handle()` return sớm vì `urls->count() > 0` → **slug không đổi** |

### 24.5 Channel scoping

| Tình huống | Hành vi |
|---|---|
| Product tạo khi chưa có channel | `channels()->sync([])` → không có row. Product **vô hình** với `scopeChannel()`. |
| Thêm channel mới sau khi đã có product | Product **không** tự có channel mới (chỉ hook `created`) |
| `scheduleChannel(B)` khi product đang ở A | `sync()` → **mất** channel A. ⚠️ |
| `enabled = false` nhưng trong cửa sổ thời gian | `scopeChannel` yêu cầu `enabled = true` → **không** hiển thị |
| `starts_at` trong tương lai | `starts_at <= now()` false → **không** hiển thị |
| `ends_at` đã qua | `ends_at >= now()` false → **không** hiển thị |
| `scopeChannel(null)` | return query **không filter** (không phải "không có channel nào") |
| `scopeChannel([])` (array rỗng) | `channelIds` rỗng → `whereIn(id, [])` → **không trả gì**. ⚠️ khác `null`. |
| `endsAt` default = `now()->addSecond()` | Cho phép `ends_at` = now vẫn pass (buffer 1 giây) |
| `activeChannels()` vs `scopeChannel()` | `activeChannels` dùng `now()` cho cả 2; `scopeChannel` dùng `endsAt = now+1s` |

### 24.6 Nested set corruption

| Tình huống | Hành vi / cách phục hồi |
|---|---|
| `_lft`/`_rgt` sai do insert/update trực tiếp SQL | `Collection::rebuildTree($tree)` hoặc `rebuildSubtree($root, $data)` |
| Xoá collection có children bằng SQL trực tiếp | Bounds của ancestors/siblings **không** được cập nhật → cây hỏng |
| Soft delete collection | `NodeTrait::deleting` → `refreshNode()`; `deleted` → `deleteDescendants()`. Bounds **vẫn giữ** (soft delete không rebuild). |
| Restore collection | `restoring` lưu `static::$deletedAt`; `restored` → `restoreDescendants($deletedAt)` |
| Move node sang group khác | `getScopeAttributes()` = `['collection_group_id']` → nested set **scoped**; đổi group sẽ làm hỏng bounds vì query scope thay đổi. **Không có code nào làm việc này** — phải rebuild thủ công. |
| `parent_id` trỏ tới node ở group khác | Không validate → cây "ảo". |
| `Collection::create()` không set parent | `NodeTrait::callPendingAction`: `if (! $this->pending && ! $this->exists) $this->makeRoot()` → tự thành root |
| `Collection::create()` với `parent_id` | `setParentIdAttribute` → pending action; `saving` → `callPendingAction` |
| `RebuildCollectionTree` với `parent` | `rebuildSubtree($parent, [{id}])` — **chỉ id**, không có order → thứ tự theo mảng |

### 24.7 Attribute data corruption

| Tình huống | Hành vi |
|---|---|
| `field_type` class không tồn tại | `AsAttributeData::get` → `continue` (bỏ qua entry, không lỗi) |
| `field_type` class tồn tại nhưng không implement `FieldType` | `FieldTypeException('This field type is not supported.')` |
| `attribute_data` là `null` | cast trả `null`; `translateAttribute` → `null` |
| `attribute_data` không phải JSON hợp lệ | `json_decode` trả `null` → `foreach (null)` → **warning/TypeError** |
| Xoá Attribute | `attributables` rows bị xoá; `attribute_data` keys còn lại → orphan, admin không hiển thị nhưng `attr()` vẫn đọc được |
| `configuration` không phải JSON | Cast `AsCollection` → lỗi |
| Attribute `handle` trùng trong cùng `attribute_type` | Unique constraint `(attribute_type, handle)` → DB error |

### 24.8 Media edge cases

| Tình huống | Hành vi |
|---|---|
| Variant không có ảnh primary | `getThumbnail()` → `product->thumbnail` (ảnh primary của product) |
| Product không có ảnh | `thumbnail` null → `getThumbnailImage()` = `''` |
| Xoá media đang là primary | `MediaObserver::deleted` → nếu collection còn → promote `collection.first()` |
| Set 2 media primary cùng lúc | Observer chỉ giữ 1 (media mới nhất set sau sẽ thắng) |
| `primary = false` explicit | Observer **bỏ qua** media đó khi reset primary (`reject(fn ($m) => $m->id == $media->id || $m->getCustomProperty('primary') === false)`) |
| Attach cùng media 2 lần vào variant | Pivot không có unique → 2 rows. `images()` trả duplicate. |
| Xoá variant | `media_product_variant` cascade delete (FK `onDelete('cascade')`) |
| Xoá media | `media_product_variant` cascade delete |
| `config('lunar.media.fallback.url')` set | Spatie trả fallback URL khi media không có file |
| Upload khi chưa có `Language::getDefault()` | Không liên quan media; nhưng `attribute_data` translated text cần locale |

### 24.9 Customer group edge cases

| Tình huống | Hành vi |
|---|---|
| Product tạo khi chưa có CustomerGroup | `sync([])` → không row. `scopeCustomerGroup(default)` → **không khớp** (không có row) → product vô hình với khách. |
| `CustomerGroup::getDefault()` null | `CartLineAvailability::resolveCustomerGroups` → collection rỗng → **pass** (không enforce) |
| `enabled = true, purchasable = false` | `scopeCustomerGroup` pass (enabled OR visible), `CartLineAvailability` **fail** (cần purchasable) |
| `visible = true, enabled = false` | `scopeCustomerGroup` pass, `CartLineAvailability` **fail** |
| `enabled = true, purchasable = true, visible = false` | Cả 2 pass |
| `starts_at` tương lai | Cả 2 fail |
| `scheduleCustomerGroup` với group không phải CustomerGroup instance | `SchedulingException` (không message) |
| `unscheduleCustomerGroup` | set `enabled = false`, `starts_at = null`, `ends_at = null` + pivotData |
| Product `getExtraCustomerGroupPivotValues` cho group không default | `purchasable = false` → phải bật thủ công |

### 24.10 Option/variant edge cases

| Tình huống | Hành vi |
|---|---|
| Product không có variant | `has_variants` = false (`count() > 1`); admin `ManageProductIdentifiers` yêu cầu `variants_count == 1` |
| Product có đúng 1 variant | `has_variants` = false → admin hiển thị trang Identifiers/Inventory/Shipping ở cấp product |
| Product có 2+ variant | `has_variants` = true → phải quản lý per-variant |
| Xoá hết option value | Widget giữ lại 1 variant, detach values, xoá option exclusive, detach option shared, soft delete variant khác |
| Option `shared = true` bị sửa từ widget | `if ($optionModel->shared) continue;` → **không** đổi tên/label/handle |
| Trùng `(product_id, product_option_id)` | Unique constraint từ `2026_04_30` → DB error |
| `ProductOption.label` null | `ProductOptionIndexer` lỗi khi foreach |
| Variant có 2 value cùng 1 option | Không validate → dữ liệu sai (`getOption()` trả "M, L") |
| `ProductOptionValue` bị xoá | `ProductOptionValueObserver` detach variants; pivot rows bị xoá |

### 24.11 Association edge cases

| Tình huống | Hành vi |
|---|---|
| Associate cùng target 2 lần | 2 rows (không unique) |
| Associate product với chính nó | Không validate → self-reference |
| Target product bị soft-delete | `target()` dùng `withTrashed()` → vẫn load được, `trashed()` true |
| Parent product soft-delete | `ProductObserver` xoá associations 2 chiều |
| Type không có trong enum | `scopeType('custom-type')` hoạt động; `ProductAssociation::getTypes()` không có → admin select không cho chọn nhưng API cho phép |
| `Dissociate` với `type = null` | Xoá tất cả association tới target |
| `Associate` với `$targets` là `Collection` của models | OK |
| `Associate` với `$targets` là array of models | OK (wrap collect) |
| `Associate` với `$targets` là 1 model | OK (wrap collect([$model])) |

### 24.12 Tag edge cases

| Tình huống | Hành vi |
|---|---|
| Tag "Foo" và "foo" | Mutator uppercase → cả 2 thành "FOO"; `firstOrCreate` → 1 row |
| `syncTags([])` | detach tất cả tag của model; tag rows vẫn còn trong bảng |
| Xoá Tag | `Tag::booted deleting` xoá `taggables` rows |
| Tag value null | Mutator trả null → DB `value` NOT NULL → lỗi |

### 24.13 Observer/job failure modes

| Tình huống | Hành vi |
|---|---|
| `Collection::update()` bất kỳ field | `UpdateProductPositions::dispatch` mỗi lần → **N+1 job** khi bulk update |
| `UpdateProductPositions` với collection sort `custom` | return sớm (không làm gì) |
| `UpdateProductPositions` `sync()` | detach product không có trong danh sách (kể cả product soft-deleted) |
| `CollectionObserver::deleting` | Luôn `urls()->delete()` kể cả soft delete → **mất URL** khi soft delete collection |
| `ProductObserver` soft delete | **Không** xoá URL (giữ lại) — khác Collection |
| `ProductOption::delete()` | `values()->each->delete()` → hard delete values (không SoftDeletes) |
| `ProductVariant::delete()` (soft) | `ProductVariantObserver::deleting` chỉ chạy nhánh force → **không** xoá prices/values/images |
| `MediaObserver` khi `media.collection_name != 'images'` | return sớm (không set primary) |
| `ChannelObserver::deleted` | no-op → có thể không còn default channel |
| `LanguageObserver::deleting` | xoá tất cả URL của language → `Url.element` mất |

---

## 25. EVENTS & EXTENSION POINTS

### 25.1 Core events

| Event | Namespace | Ghi chú |
|---|---|---|
| `PaymentAttemptEvent` | `Lunar\Events` | **Chỉ có 1 event class trong core** |

Core **không** có event class riêng cho product/collection. Tất cả dùng **Eloquent model events** (`creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `restoring`, `restored`, `retrieved`).

`HasModelExtending::fireModelEvent()` còn dispatch thêm event theo **contract class** khi model bị override:
```php
$lunarClass = str_replace('Contracts\\', '', ModelManifest::guessContractClass(static::class));
if ($lunarClass == static::class) return $result;
return static::$dispatcher->{($halt ? 'until' : 'dispatch')}("eloquent.{$event}: {$lunarClass}", $this);
```
→ nếu user override `Lunar\Models\Product`, listener trên `eloquent.saved: Lunar\Models\Product` vẫn fire.

### 25.2 Admin events (`Lunar\Admin\Events`)

| Event | Dispatch khi |
|---|---|
| `ChildCollectionCreated` | tạo child collection |
| `CollectionProductAttached` | attach product vào collection |
| `CollectionProductDetached` | detach product khỏi collection |
| `ModelChannelsUpdated` | sửa channel pivot |
| `ModelMediaUpdated` | upload/sửa/xoá media |
| `ModelPricesUpdated` | sửa price |
| `ModelUrlsUpdated` | tạo/sửa/xoá URL |
| `ProductAssociationsUpdated` | tạo/xoá association |
| `ProductCollectionsUpdated` | attach/detach collection cho product |
| `ProductCustomerGroupsUpdated` | attach/edit customer group pivot |
| `ProductPricingUpdated` | sửa pricing |
| `ProductVariantInventoryUpdated` | sửa stock/backorder/purchasable/unit_quantity/min_quantity/quantity_increment |
| `ProductVariantOptionsUpdated` | save variants từ ProductOptionsWidget |
| `CustomerAddressEdited`, `CustomerUserEdited` | (customer domain) |

### 25.3 Extension points

| Cơ chế | Cách dùng | File |
|---|---|---|
| **ModelManifest** | `ModelManifest::replace(Contracts\Product::class, MyProduct::class)` — thay model, giữ contract | `Base/ModelManifest.php` |
| **ModelManifest::addDirectory($dir)** | auto-discover models trong thư mục | nt |
| **AttributeManifest::addType($class, $key)** | thêm entity type cho attribute system | `Base/AttributeManifest.php:47-55` |
| **`config('lunar.media.definitions')`** | map class → `MediaDefinitionsInterface` implementation | `config/media.php` |
| **`config('lunar.urls.generator')`** | class có `handle(Model $model)` | `config/urls.php` |
| **`config('lunar.products.association_types_enum')`** | enum implements `ProvidesProductAssociationType` | `config/products.php` |
| **`config('lunar.search.indexers')`** | map model → indexer class | `config/search.php` |
| **`config('lunar.search.engine_map')`** | map model → scout driver | nt |
| **`config('lunar.search.models')`** | danh sách model được `lunar:search:index` | nt |
| **`config('lunar.database.table_prefix')` / `morph_prefix`** | đổi prefix | `config/database.php` |
| **`HasMacros`** (Macroable) | `Product::macro('foo', fn () => ...)` — mở rộng runtime | `Base/Traits/HasMacros.php` |
| **Observers** | `Product::observe(MyObserver::class)` — có thể thêm, không thay thế | `LunarServiceProvider.php:334-356` |
| **Actions override** | `app()->bind(SortProducts::class, MySortProducts::class)` | `Actions/Collections/*` |
| **Admin hooks** (`LunarPanel::callHook`) | `callStaticLunarHook('extendSkuValidation', [...])` — hiện chỉ 1 hook | `Support/Concerns/CallsHooks.php` |
| **Pipelines** | Không có pipeline nào trong catalog domain | — |
| **`MediaDefinitionsInterface`** | 4 method: `registerMediaConversions`, `registerMediaCollections`, `getMediaCollectionTitles`, `getMediaCollectionDescriptions` | `Base/MediaDefinitionsInterface.php` |
| **`HasThumbnailImage`** | interface `getThumbnailImage(): string` — override để đổi logic thumbnail | `Base/HasThumbnailImage.php` |
| **`Purchasable`** | interface — có thể implement cho model khác (không chỉ ProductVariant) | `Base/Purchasable.php` |
| **`config('lunar.pricing.stored_inclusive_of_tax')`** | ảnh hưởng `prices_inc_tax()` | `helpers.php:15-20` |

### 25.4 Interface contracts (cần implement khi rebuild)

`Lunar\Models\Contracts\{Product, ProductVariant, ProductType, Attribute, AttributeGroup, Collection, CollectionGroup, Brand, ProductOption, ProductOptionValue, ProductAssociation, Asset, Url, Tag, Channel, Language}`

Mỗi contract liệt kê **method bắt buộc**. Đây là "port" cho phép thay implementation. Khi rebuild, nên giữ 1 interface layer tương đương.

---

## 26. OPEN QUESTIONS

1. **`Collection.type`** — cột `type` default `static`, indexed, nhưng **không có code nào đọc/ghi** ngoài migration. Có phải dự phòng cho "dynamic/smart collection" (collection tự động theo rule)? Cần xác nhận với product owner trước khi bỏ.

2. **`Channel.enabled` cast** — `public $casts = ['enabled' => 'boolean']` nhưng bảng `channels` **không có cột `enabled`**. Có phải di sản từ version cũ (khi enable nằm trên channel thay vì pivot)? Rebuild có nên bỏ?

3. **`ProductObserver` không xoá URL khi soft delete** nhưng `CollectionObserver` **có**. Đây là inconsistency cố ý hay bug? Ảnh hưởng SEO: product soft-deleted vẫn giữ URL → có thể trả 200 với product đã xoá nếu app không check `deleted_at`.

4. **`CartLineAvailability` không kiểm tra `isPurchasable()`** cho nhánh `ProductVariant`. Variant soft-deleted / product draft vẫn pass availability nếu channel + group OK. Đây có phải lỗ hổng đã biết? (Interface `Purchasable` docblock nói `isPurchasable()` là "last-line defence at order creation" — nhưng core không có chỗ nào gọi nó trong order creation pipeline.)

5. **`UrlGenerator` uniqueness global theo language**, không theo `element_type`. Product "Sale" và Collection "Sale" tranh slug. Có phải mong muốn? Nếu không, cần thêm `element_type` vào query.

6. **`ProductOption` media definition key mismatch** (`product_option` vs `product-option`). Có intentional để tránh override? Nếu không, cần sửa `getDefinitionClass()`.

7. **`ProductIndexer::shouldBeSearchable()` không override** → draft products được index. Storefront phải tự filter. Có nên chỉ index published?

8. **`ProductOption.label` nullable** nhưng `ProductOptionIndexer` foreach không guard. Có nên default `label = name` khi tạo?

9. **`SortProductsBySku` không guard variant null** → fatal error cho product không variant. Có nên skip hoặc sort cuối?

10. **`scheduleChannel()` dùng `sync()`** → detach channel khác. Có nên dùng `syncWithoutDetaching()` như `scheduleCustomerGroup()`?

11. **`Product::hasVariants` = `count() > 1`** — nghĩa là product 1 variant được coi là "simple product" (không có biến thể). Product 0 variant cũng `false`. Có nên phân biệt "0 variant" (lỗi) vs "1 variant" (simple)?

12. **Không có `archived` status** — task brief đề cập `archived` nhưng code không có. Có phải yêu cầu mới cho bản rebuild?

13. **`ProductAssociation` không unique** `(product_parent_id, product_target_id, type)` → duplicate rows. Có nên thêm unique constraint?

14. **`Collection::sort` không có validation** — admin không có UI set `sort` (grep không thấy). Vậy `sort` được set ở đâu? Có phải qua API/seeder? Giá trị hợp lệ chỉ được enforce gián tiếp qua `explode(':')` — nếu thiếu `:` → PHP warning "Undefined array key 1".

15. **`customer_group_product.purchasable` default `true`** nhưng `Product::getExtraCustomerGroupPivotValues` set `purchasable = group.default` → group không default nhận `false` **ghi đè** default `true`. Có phải mong muốn (phải bật thủ công cho group mới)?

16. **`brand_discount.type` / `collection_discount.type`** default `limitation` — giá trị khác là gì? (`condition`? `exclusion`?) Cần đọc discount domain. Không có enum trong catalog domain.

17. **`Asset` model** gần như rỗng (`id`, timestamps, `file()`). Dùng cho đâu? Không có UI/admin resource. Có phải dự phòng cho digital download?

18. **`media` table không có prefix** — nếu app đã có bảng `media` từ Spatie cho entity khác, Lunar dùng chung. Có nên prefix `lunar_media`?

19. **`Product::prices()` HasManyThrough** dùng `wherePriceableType('product_variant')` — hard-code morph key. Nếu `morph_prefix` được set (`lunar_product_variant`), query **sai**. Cần dùng `ProductVariant::morphName()`.

20. **`ProductVariant::values()` `orderBy('position')`** không qualify → phụ thuộc việc pivot không có cột `position`. Nếu sau này thêm `position` vào pivot → query đổi nghĩa âm thầm. Nên qualify `product_option_values.position`.
