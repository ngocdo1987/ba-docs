# 07 — Admin Panel (Filament) — Đặc tả BA

> **Nguồn:** `packages/admin` (286 file PHP, 20.982 LOC). Tất cả tham chiếu dạng `file:line` là tương đối với `packages/admin/`.
>
> **Lưu ý phiên bản (quan trọng cho team rebuild):** `composer.json` khai báo `filament/filament: ^4.1`, `filament/spatie-laravel-media-library-plugin: ^4.0`, `filament/upgrade: ^4.0`. Code dùng API **Filament v4** (`Filament\Schemas\Schema`, `Filament\Schemas\Components\*`, `Filament\Actions\*`, `Filament\Infolists\Components\*`, `Filament\Auth\MultiFactor\*`). Đề bài gọi là "Filament v3" nhưng thực tế là **Filament v4**. Khi rebuild bằng framework khác, các khái niệm cần bảo toàn là: Schema/Form, Table, Infolist, Action (header/row/bulk), RelationManager, Widget, Cluster, Page, Panel.

---

## 1. Panel configuration

### 1.1 Actor & entry points

| Thành phần | Class | Vai trò |
|---|---|---|
| Service Provider | `src/LunarPanelProvider.php` | Đăng ký container binding, guard, migrations, views, translations, morph map, event listeners, synthesizers |
| Panel Manager | `src/LunarPanelManager.php` | Xây dựng `Filament\Panel`, đăng ký resources/pages/widgets/icons/colors, quản lý extension hooks |
| Panel config | `config/panel.php` (merge vào key `lunar.panel`) | 4 tuỳ chọn hành vi |
| Facade | `Lunar\Admin\Support\Facades\LunarPanel` → `'lunar-panel'` | API công khai cho app host |

### 1.2 Bootstrap flow

`LunarPanelProvider::register()` (`src/LunarPanelProvider.php:43-60`) đăng ký 4 scoped singleton:

| Binding | Class | Facade |
|---|---|---|
| `lunar-panel` | `LunarPanelManager` | `LunarPanel` |
| `lunar-access-control` | `Lunar\Admin\Auth\Manifest` | `LunarAccessControl` |
| `lunar-activity-log` | `Support\ActivityLog\Manifest` | `ActivityLog` |
| `lunar-attribute-data` | `Support\Forms\AttributeData` | `AttributeData` |

`LunarPanelProvider::boot()` (`:62-125`):

1. `loadMigrationsFrom(database/migrations)` — bỏ qua nếu `config('lunar.database.disable_migrations')`.
2. `loadViewsFrom(resources/views, 'lunarpanel')`; `loadTranslationsFrom(resources/lang, 'lunarpanel')`.
3. Publish: views → `resources/views/vendor/lunarpanel`, lang → `lang/vendor/lunarpanel`; tag `lunarpanel.pdf` cho `resources/views/pdf`; tag `public` cho `public/` → `public/vendor/lunarpanel`.
4. `mergeConfigFrom(config/panel.php, 'lunar.panel')`; publish tag `lunar` → `config/lunar/panel.php`.
5. Console: đăng ký command `lunar:create-admin`.
6. `Relation::morphMap(['staff' => Staff::class])`.
7. `Event::listen([...13 event...], fn ($event) => sync_with_search($event->model))`.
8. `registerAuthGuard()`, `registerPermissionManifest()`, `registerStateListeners()`, `registerLunarSynthesizer()`.
9. `registerUpgradedListener()` **bị comment out** (`:124`).

### 1.3 Panel definition (`LunarPanelManager::defaultPanel()`, `src/LunarPanelManager.php:233-330`)

| Thuộc tính | Giá trị | Ghi chú |
|---|---|---|
| ID | `lunar` | `protected string $panelId = 'lunar'` (`:81`) |
| Default panel | `->default()` | Panel mặc định của Filament |
| SPA mode | `->spa()` | Điều hướng không reload |
| Path | `lunar` | URL gốc: `/lunar` |
| Auth guard | `staff` | Guard session, provider eloquent `Staff` |
| Login | `->login()` | Bật trang đăng nhập mặc định Filament |
| Profile | `->profile()` | Trang profile cá nhân (đổi tên/mật khẩu) |
| Topbar | `->topbar(false)` | **Ẩn topbar** — điều hướng hoàn toàn bằng sidebar |
| Brand name | `Lunar` | |
| Brand logo | `lunar-logo.svg` | Nếu `public/vendor/lunarpanel/lunar-logo.svg` tồn tại → `asset()`; nếu không → **base64 data URI** từ `public/lunar-logo.svg` |
| Dark logo | `lunar-logo-dark.svg` | Cùng cơ chế |
| Favicon | `lunar-icon.png` | Cùng cơ chế |
| Logo height | `2rem` | |
| Primary color | `Color::Sky` | |
| Chart colors | `chartPrimary` = Blue, `chartSecondary` = Green | `FilamentColor::register` (`:180-183`) |
| Font | `Poppins` | Google Fonts |
| Avatar provider | `GravatarProvider` | MD5 email → `https://www.gravatar.com/avatar/{hash}?d=mp` |
| Asset CSS | `Css::make('lunar-panel', resources/dist/lunar-panel.css)`, tag `lunarphp/panel` | Tailwind v4 build, 612 KB |
| Asset JS | `resources/dist/lunar-panel.js` — **rỗng 0 byte** | |
| Sidebar | `->sidebarCollapsibleOnDesktop()` | Cho phép thu gọn |
| Plugins | `FilamentApexChartsPlugin::make()` | `leandrocfe/filament-apex-charts` |

### 1.4 Middleware

**Panel middleware** (`:248-258`), áp dụng cho mọi request trong panel:

```
EncryptCookies
AddQueuedCookiesToResponse
StartSession
AuthenticateSession
ShareErrorsFromSession
VerifyCsrfToken
SubstituteBindings
DisableBladeIconComponents
DispatchServingFilamentEvent
```

**Auth middleware**: `Filament\Http\Middleware\Authenticate::class` — chặn request chưa đăng nhập.

> **Lỗ hổng cần lưu ý khi rebuild:** route PDF streaming (`lunar.pdf.download`) chỉ gắn `$panelMiddleware`, **không** gắn `Authenticate`. Bảo vệ duy nhất là `URL::temporarySignedRoute(..., now()->addMinutes(2))` + `hasValidSignature()`.

### 1.5 Discovery

| Cơ chế | Cấu hình |
|---|---|
| Clusters | `discoverClusters(in: src/Filament/Clusters, for: 'Lunar\Admin\Filament\Clusters')` |
| Livewire | `discoverLivewireComponents(src/Livewire, 'Lunar\Admin\Livewire')` |
| Livewire explicit | `OrderItemsTable::class`, `CollectionTreeView::class` |
| Resources | **Danh sách tĩnh** `LunarPanelManager::$resources` (21 class) |
| Pages | **Danh sách tĩnh** `$pages = [Dashboard::class]` |
| Widgets | **Danh sách tĩnh** `$widgets` (7 dashboard widget) |

### 1.6 Global configuration hooks (`register()`, `:189-202`)

```php
Table::configureUsing(fn ($t) => $t->paginationPageOptions([10,25,50,100,250])
                                   ->defaultPaginationPageOption(25));
Section::configureUsing(fn ($s) => $s->columnSpanFull());
Grid::configureUsing(fn ($g) => $g->columnSpanFull());
Fieldset::configureUsing(fn ($f) => $f->columnSpanFull());
TextInput::configureUsing(fn ($i) => $i->trim());
Textarea::configureUsing(fn ($t) => $t->trim());
TagsInput::configureUsing(fn ($t) => $t->trim());
```

Lý do trim: "Livewire skips the TrimStrings middleware, so trim at the form layer instead" (`:199`).

Ngoài ra: `if (request()->is($panel->getPath().'*')) config(['livewire.inject_assets' => true])` (`:185-187`).

### 1.7 Tenancy

**Không có multi-tenancy.** Panel không gọi `->tenant()`. Không có khái niệm "store"/"tenant" trong admin. Cách ly dữ liệu dựa trên: `Channel`, `CustomerGroup`, `Language`, `Currency` (đều là entity toàn cục, không phải tenant).

### 1.8 Config `lunar.panel` (`config/panel.php`)

| Key | Default | Ý nghĩa |
|---|---|---|
| `enable_variants` | `true` | Hiện/ẩn tab & trang Variants. `false` → ẩn `ManageProductVariants`, tab variant attributes của ProductType, cột `variant_attributes_count` |
| `pdf_rendering` | `'download'` | `download` = streamDownload trực tiếp; `stream` = đăng ký route có signed URL mở tab mới |
| `scout_enabled` | `false` | Dùng Laravel Scout cho tìm kiếm bảng/global search nếu model có trait `Searchable` |
| `order_count_statuses` | `['payment-received']` | Trạng thái đơn tính vào badge điều hướng |

### 1.9 PDF route (`:260-263`)

Chỉ đăng ký khi `config('lunar.panel.pdf_rendering') === 'stream'`:

```
GET lunar/pdf/download  →  DownloadPdfController  name=lunar.pdf.download
middleware: $panelMiddleware (KHÔNG có Authenticate)
```

`DownloadPdfController::__invoke()`:
1. `abort(401)` nếu `! hasValidSignature()`.
2. Validate `record` (required), `record_type` (required), `view` (required).
3. `Relation::getMorphedModel(record_type)` → `::find(record)`.
4. `Pdf::loadView($view, ['record' => $model])->stream()`.

---

## 2. Navigation

### 2.1 Nhóm điều hướng (`:313-319`)

```php
->navigationGroups([
    'Catalog',
    'Sales',
    NavigationGroup::make()->label('Settings')->collapsed(),
])
```

| Nhóm | Collapsed | Nguồn label |
|---|---|---|
| Catalog | không | literal `'Catalog'` — **không dịch được** (hard-code) |
| Sales | không | literal `'Sales'` |
| Settings | **có** | `NavigationGroup` object, label `'Settings'` |

> Label nhóm resource lấy từ `__('lunarpanel::global.sections.catalog')` = `'Catalog'`, `...sales` = `'Sales'`, `...settings` = `'Settings'`, `...reports` = `'Reports'` (không dùng). Vì nhóm resource trả về **string đã dịch** nên khớp với literal trong `navigationGroups()` chỉ khi locale = en. Với locale khác, nhóm resource sẽ **không khớp** khai báo → Filament tạo nhóm mới không collapsed. Đây là bug tiềm ẩn cần tránh khi rebuild.

### 2.2 Cấu trúc điều hướng đầy đủ

| # | Nhóm | Sort | Resource | Label (en) | Icon (`FilamentIcon::resolve`) | Permission | Badge |
|---|---:|---|---|---|---|---|---|
| 1 | — | 1 | `Dashboard` (Page) | Dashboard | `lunar::dashboard` | — | — |
| 2 | Catalog | 1 | `ProductResource` | Products | `lunar::products` | `catalog:manage-products` | — |
| 3 | Catalog | 2 | `ProductTypeResource` | Product Types | `heroicon-o-swatch` (property) | `catalog:manage-products` | — |
| 4 | Catalog | 3 | `BrandResource` | Brands | `lunar::brands` | `catalog:manage-products` | — |
| 5 | Catalog | 3 | `CollectionGroupResource` | Collection Groups | `lunar::collections` | `catalog:manage-collections` | — |
| 6 | Sales | 1 | `OrderResource` | Orders | `lunar::orders` | `sales:manage-orders` | count đơn theo `order_count_statuses` |
| 7 | Sales | 2 | `CustomerResource` | Customers | `lunar::customers` | `sales:manage-customers` | — |
| 8 | Sales | 3 | `DiscountResource` | Discounts | `lunar::discounts` | `sales:manage-discounts` | — |
| 9 | Settings | 1 | `AttributeGroupResource` | Attribute Groups | `lunar::attributes` | `settings:manage-attributes` | — |
| 10 | Settings | 1 | `ChannelResource` | Channels | `lunar::channels` | `settings:core` | — |
| 11 | Settings | 1 | `CurrencyResource` | Currencies | `lunar::currencies` | `settings:core` | — |
| 12 | Settings | 1 | `CustomerGroupResource` | Customer Groups | `lunar::customer-groups` | `settings:core` | — |
| 13 | Settings | 1 | `LanguageResource` | Languages | `lunar::languages` | `settings:core` | — |
| 14 | Settings | 1 | `ProductOptionResource` | Product Options | `lunar::product-options` | `settings` | — |
| 15 | Settings | 1 | `StaffResource` | Staff | `lunar::staff` | `settings:manage-staff` | tổng số staff |
| 16 | Settings | 1 | `TagResource` | Tags | `lunar::tags` | `settings` | — |
| 17 | Settings | 1 | `ActivityResource` | Activities | `lunar::activity` | `settings` | — |
| 18 | Settings | 5 | **Cluster `Taxes`** | Taxes | `lunar::tax` | — | — |
| 18a | (Taxes) | 1 | `TaxClassResource` | Tax Classes | `lunar::tax` | `settings:core` | — |
| 18b | (Taxes) | 1 | `TaxRateResource` | Tax Rates | `lunar::tax` | `settings:core` | — |
| 18c | (Taxes) | 1 | `TaxZoneResource` | Tax Zones | `lunar::tax` | `settings:core` | — |

**Không xuất hiện trong nav:**

| Resource | Lý do |
|---|---|
| `CollectionResource` | `getNavigationItems(): array { return []; }` (`CollectionResource.php:42-45`) — truy cập qua cây Collection trong Collection Group |
| `ProductVariantResource` | `shouldRegisterNavigation(): false` (`ProductVariantResource.php:46-49`) — truy cập qua trang Variants của Product |

**Navigation parent item:** `ProductTypeResource::getNavigationParentItem()` = `__('lunarpanel::product.plural_label')` = "Products" (`ProductTypeResource.php:45-48`) → Product Types là **item con** của Products trong sidebar.

### 2.3 Badge

```php
// OrderResource.php:59-62
public static function getNavigationBadge(): ?string
{
    return static::getModel()::whereIn('status', config('lunar.panel.order_count_statuses', 'payment-received'))->count();
}
```

> Chú ý: fallback là **string** `'payment-received'` (không phải array) → nếu config bị xoá, `whereIn` nhận string. Default config là `['payment-received']`.

```php
// StaffResource.php:57-60
public static function getNavigationBadge(): ?string
{
    return static::getModel()::count();
}
```

### 2.4 Icon registry (`LunarPanelManager::register()`, `:132-178`)

```php
FilamentIcon::register([
  // Filament core overrides
  'panels::topbar.global-search.field' => 'lucide-search',
  'actions::view-action'   => 'lucide-eye',
  'actions::edit-action'   => 'lucide-edit',
  'actions::delete-action' => 'lucide-trash-2',
  'actions::make-collection-root-action' => 'lucide-corner-left-up',
  // Lunar aliases
  'lunar::activity' => 'lucide-activity',
  'lunar::attributes' => 'lucide-pencil-ruler',
  'lunar::availability' => 'lucide-calendar',
  'lunar::basic-information' => 'lucide-edit',
  'lunar::brands' => 'lucide-badge-check',
  'lunar::channels' => 'lucide-store',
  'lunar::collections' => 'lucide-blocks',
  'lunar::sub-collection' => 'lucide-square-stack',
  'lunar::move-collection' => 'lucide-move',
  'lunar::currencies' => 'lucide-circle-dollar-sign',
  'lunar::customers' => 'lucide-users',
  'lunar::customer-groups' => 'lucide-users',
  'lunar::dashboard' => 'lucide-bar-chart-big',
  'lunar::discounts' => 'lucide-percent-circle',
  'lunar::discount-limitations' => 'lucide-list-x',
  'lunar::info' => 'lucide-info',
  'lunar::languages' => 'lucide-languages',
  'lunar::media' => 'lucide-image',
  'lunar::orders' => 'lucide-inbox',
  'lunar::product-pricing' => 'lucide-coins',
  'lunar::product-associations' => 'lucide-cable',
  'lunar::product-inventory' => 'lucide-combine',
  'lunar::product-options' => 'lucide-list',
  'lunar::product-shipping' => 'lucide-truck',
  'lunar::product-variants' => 'lucide-shapes',
  'lunar::products' => 'lucide-tag',
  'lunar::staff' => 'lucide-shield',
  'lunar::tags' => 'lucide-tags',
  'lunar::tax' => 'lucide-landmark',
  'lunar::urls' => 'lucide-globe',
  'lunar::product-identifiers' => 'lucide-package-search',
  'lunar::reorder' => 'lucide-grip-vertical',
  'lunar::chevron-right' => 'lucide-chevron-right',
  'lunar::image-placeholder' => 'lucide-image',
  'lunar::trending-up' => 'lucide-trending-up',
  'lunar::trending-down' => 'lucide-trending-down',
  'lunar::exclamation-circle' => 'lucide-alert-circle',
]);
```

> `lunar::trending-neutral` được dùng trong `OrderStatsOverview` (`:102`) nhưng **không đăng ký** → trả `null`.

Package icon: `technikermathe/blade-lucide-icons ^3.0`.

### 2.5 Sub-navigation (tab ngang trong trang resource)

Vị trí: `SubNavigationPosition::End` (bên phải) cho Product, ProductVariant, Brand, Collection, Discount.

| Resource | Sub-navigation items |
|---|---|
| Product | Basic Information, Availability, Media, Pricing, Product Identifiers, Inventory, Shipping, Variants, URLs, Collections, Product Associations |
| ProductVariant | Basic Information (edit), Media, Pricing, Identifiers, Inventory, Shipping |
| Brand | Basic Information (edit), Media, URLs, Products, Collections |
| Collection | Basic Information (edit), Children, Products, Availability, Media, URLs |
| Discount | Basic Information (edit), Availability, Limitations |

Cơ chế: `ExtendsSubnavigation::getRecordSubNavigation()` → `callStaticLunarHook('extendSubNavigation', getDefaultSubNavigation())` → `$page->generateNavigationItems($pages)`.

---

## 3. Resources (21)

### 3.0 Base class & cross-cutting behaviour

`Support\Resources\BaseResource` (`src/Support/Resources/BaseResource.php`):

```php
protected static ?string $permission = null;

public static function registerNavigationItems(): void
{
    if (! static::hasPermission()) return;      // ẩn nav
    parent::registerNavigationItems();
}

public static function can(string $action, ?Model $record = null): bool
{
    return static::hasPermission();             // BỎ QUA record & action
}

protected static function hasPermission(): bool
{
    if (! static::$permission) return true;
    return Filament::auth()->user()->can(static::$permission);
}

public static function getModel(): string
{
    // Nếu $model là interface → resolve từ container (ModelManifest binding)
    $class = new ReflectionClass(static::$model);
    return $class->isInterface() ? app()->get(static::$model)::class : parent::getModel();
}
```

Traits: `CallsHooks`, `ExtendsForms`, `ExtendsPages`, `ExtendsRelationManagers`, `ExtendsSubnavigation`, `ExtendsTables`.

**Hệ quả quan trọng:** mọi action trong resource (view/create/edit/delete/restore/forceDelete) đều được phép **nếu user có permission của resource**. Không có policy per-record, không có ownership check. Xem §25.

**Global search override** (`:74-137`): `applyGlobalSearchAttributeConstraints()`:
- Nếu `lunar.panel.scout_enabled` && model dùng trait `Searchable` → `Model::search($search)->keys()`, strip prefix `Model::`, `whereIn('id', $ids)->orderBySequence($ids)`.
- Ngược lại: tách search theo space, với mỗi word build `where(fn ($q) => ...)` OR các attribute; đồng thời `mapSearchableAttributes()` thêm `attribute_data->{handle}->value` cho mọi `Attribute` có `searchable = true` và `type == TranslatedText`.

### 3.1 ActivityResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Spatie\Activitylog\Models\Activity` (concrete) |
| Permission | `settings` |
| Nav | Settings, sort 1, icon `lunar::activity` |
| Pages | `index` → `ListActivities` (`/`), `view` → `ViewActivity` (`/{record}`) |

**Form** (`ActivityResource.php:49-92`) — dùng cho trang View:

| Field | Type | Label key | Notes |
|---|---|---|---|
| `causer_type` | TextInput | `activity.form.causer_type` | colSpan default 2 / md 1 |
| `causer_id` | TextInput | `activity.form.causer_id` | |
| `subject_type` | TextInput | `activity.form.subject_type` | |
| `subject_id` | TextInput | `activity.form.subject_id` | |
| `description` | TextInput | `activity.form.description` | colSpan 2 |
| `properties.attributes` | KeyValue | `activity.form.attributes` | |
| `properties.old` | KeyValue | `activity.form.old` | |

**Table** (`:94-156`):

| Column | Label | Behaviour |
|---|---|---|
| `id` | ID | sortable |
| `subject_type` | Subject | searchable |
| `description` | Description | searchable |
| `log_name` | Log | |
| `created_at` | Logged At | dateTime |

Filters:
- `SelectFilter::make('event')` multiple, options `created`/`updated`/`deleted` (label giữ nguyên tiếng Anh, **không dịch**).
- `Filter::make('created_at')` với `DatePicker logged_from`, `logged_until`; query `whereDate('created_at','>=',...)` / `'<='`; `indicateUsing` trả indicator "Created from {date}" / "Created until {date}" (hard-code tiếng Anh).

`toolbarActions([])` — không có bulk action. `defaultSort('id','DESC')`.

### 3.2 AttributeGroupResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Lunar\Models\Contracts\AttributeGroup` (interface) |
| Permission | `settings:manage-attributes` |
| Nav | Settings, sort 1, icon `lunar::attributes` |
| Pages | `index`, `create`, `edit` |

**Form** (`AttributeGroupResource.php:58-133`) — 1 Section:

| Field | Type | Validation | Ghi chú |
|---|---|---|---|
| `attributable_type` | Select | `required` | options = `AttributeManifest::getTypes()` map `ModelManifest::getMorphMapKey($type) => class_basename($type)`; autofocus |
| `name` | `Support\Forms\Components\TranslatedText` | `required`, `maxLength(255)` | `live(onBlur)`, on create set `handle = Str::slug($state[defaultLanguageCode])` |
| `handle` | TextInput | `required`, `maxLength(255)` | `live(onBlur)`, on create set `Str::snake(Str::lower($state))` |
| `position` | TextInput | `numeric`, `minValue(1)`, `maxValue(100)`, `required` | |

**Table** (`:135-162`):

| Column | Label |
|---|---|
| `attributable_type` | Attributable Type |
| `name` (TranslatedTextColumn) | Name |
| `handle` | Handle |
| `position` (sortable) | Position |

`defaultSort('position','asc')`, `reorderable('position')`. recordActions: `EditAction`. toolbarActions: `BulkActionGroup[DeleteBulkAction]`.

**Relation managers**: `AttributesRelationManager`.

**Edit page** (`Pages/EditAttributeGroup.php`): `DeleteAction` với `before()` — nếu `record->attributes->count() > 0` → warning notification `attributegroup.action.delete.notification.error_protected` + `$action->cancel()`.

**AttributesRelationManager** (`RelationManagers/AttributesRelationManager.php`):

- relationship `attributes`; `recordTitleAttribute = 'name.en'` (comment: "TODO: localise somehow").
- Form:

| Field | Type | Validation |
|---|---|---|
| `name` | TranslatedText | `required`, `maxLength(255)`, live blur → handle slug |
| `description` | TranslatedText | `maxLength(255)`, `afterStateHydrated` default `[defaultLang => null]` |
| `handle` | TextInput | `required`, `dehydrated()`, snake on blur, `unique(ignoreRecord:true, where attribute_type = ownerRecord->attributable_type)`, `disabled` khi edit |
| `searchable` | Toggle | default `false` |
| `filterable` | Toggle | default `false` |
| `required` | Toggle | default `false` |
| `type` | Select | `required`, live, `disabled` khi edit; options `AttributeData::getFieldTypes()` → key class, label `lunarpanel::fieldtypes.{lowercase class_basename}.label`; `afterStateUpdated` refill container `configuration` |
| `validation_rules` | TextInput | `string`, `nullable` |
| `default_value` | TextInput | `string`, `nullable`, `visible` khi `AttributeData::canHaveDefaultValue(type)`, `rules` = `AttributeData::getDefaultValueValidationRules(type, configuration)` |
| `configuration.*` | dynamic | `AttributeData::getConfigurationFields(type)`, key `configuration`, statePath `configuration` |

- Table: `name` (TranslatedTextColumn), `description.en`, `handle`, `type`. `defaultSort('position','asc')`, `reorderable('position')`.
- `CreateAction::mutateDataUsing`: `configuration ?? []`, `system = false`, `attribute_type = ownerRecord->attributable_type`, `position = ownerRecord->attributes()->count() + 1`.
- `EditAction::mutateRecordDataUsing`: `configuration = AttributeData::mutateConfigurationForForm(type, configuration)`.
- `DeleteAction`, `BulkActionGroup[DeleteBulkAction]`.

### 3.3 BrandResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Lunar\Models\Contracts\Brand` |
| Permission | `catalog:manage-products` |
| Nav | Catalog, sort 3, icon `lunar::brands` |
| SubNav | End |
| Pages | `index`, `create`, `edit`, `media`, `urls`, `products`, `collections` |
| Global search | limit 5; title = `name`; attributes `['name']` |

**Form** (`BrandResource.php:73-105`): Section(`name`) + `Attributes::make()`; columns(1).
- `name`: TextInput, `required`, `maxLength(255)`, autofocus.

**Table** (`:107-143`):

| Column | Notes |
|---|---|
| `thumbnail` (SpatieMediaLibraryImageColumn) | collection `config('lunar.media.collection')` (default `images`), conversion `small`, limit 1, square, label `''` |
| `name` | searchable |
| `products_count` | `counts('products')`, `number_format($state, 0)` |

`->searchable()`. recordActions `EditAction`; bulk `DeleteBulkAction`.

**Pages chi tiết:**

| Page | Relationship | Nội dung |
|---|---|---|
| `ManageBrandMedia` | — | extends `ManageMediasRelatedRecords` |
| `ManageBrandUrls` | — | extends `ManageUrlsRelatedRecords`, `$model = BrandContract` |
| `ManageBrandProducts` | `products` | columns: `ProductResource::getNameTableColumn()` (searchable, url → product edit), `ProductResource::getSkuTableColumn()`; `DetachAction` → set `brand_id = null` + success notification `brand.pages.products.actions.detach.notification.success`; `AttachAction` với Select `recordId` (searchable, `Product::search($search)` **dùng Scout trực tiếp, bỏ qua config `scout_enabled`**) → action `Product::where('id', $data['recordId'])->update(['brand_id' => record->id])` + notification |
| `ManageBrandCollections` | `collections` | column `attribute_data.name` (TranslatedTextColumn, description = breadcrumb); `DetachAction`; `AttachAction` record select dùng `Collection::search($search)` (**Scout trực tiếp**) |

**EditBrand**: `DeleteAction` chặn nếu `record->products->count() > 0` → warning `brand.action.delete.notification.error_protected`.
**CreateBrand**: redirect `index`.

### 3.4 ChannelResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Channel` |
| Permission | `settings:core` |
| Nav | Settings, sort 1, icon `lunar::channels` |
| Pages | `index`, `create`, `edit` |

**Form** (`ChannelResource.php:56-112`):

| Field | Type | Validation |
|---|---|---|
| `name` | TextInput | `required`, `maxLength(255)`, live blur → handle slug, autofocus |
| `handle` | TextInput | `required`, `unique(ignoreRecord:true)`, live blur → snake, `minLength(3)`, `maxLength(255)` |
| `url` | TextInput | `maxLength(255)` |
| `default` | Toggle | |

**Table**: `name` (BadgeableColumn + suffix badge `default` màu gray khi `record->default`), `handle`, `url`.
**Filters**: `TrashedFilter`.
**Query**: `getEloquentQuery()` bỏ `SoftDeletingScope` → hiển thị cả bản ghi đã xoá mềm.
recordActions `EditAction`; bulk `DeleteBulkAction`.

### 3.5 CollectionGroupResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\CollectionGroup` |
| Permission | `catalog:manage-collections` |
| Nav | Catalog, sort 3, icon `lunar::collections` |
| Pages | `index`, `edit` — **KHÔNG có `create`** (class `CreateCollectionGroup` tồn tại nhưng không route) |

**Form** (`CollectionGroupResource.php:50-100`): Section(2 cols):
- `name`: `required`, `maxLength(255)`, autofocus, `unique(ignoreRecord:true)`, live blur → `handle = Str::slug($state)`
- `handle`: `unique(ignoreRecord:true)`, `required`, live blur → snake, `maxLength(255)`

**Table**: `name`, `handle`, `collections_count` (`counts('collections')`, number_format).
recordActions `EditAction`; bulk delete.

**EditCollectionGroup**:
- `DeleteAction` chặn nếu `record->collections->count() > 0` → `collectiongroup.action.delete.notification.error_protected`.
- Footer widget: `CollectionTreeView::class`, `getFooterWidgetsColumns() = 1`.
- Redirect `index`.

**CollectionTreeView** (`Widgets/CollectionTreeView.php`, 244 dòng):

| Thuộc tính | Giá trị |
|---|---|
| Base | `Filament\Widgets\Widget` + `HasActions`, `HasForms` |
| View | `lunarpanel::resources.collectiongroup-resource.widgets.collection-treeview` |
| State | `?Model $record`, `?int $parentId`, `iterable $nodes` |
| isLazy | `false` |

Methods:
- `mount()` → `loadRootNodes()`: `record->collections()->withCount('children')->with(['thumbnail'])->whereIsRoot()->defaultOrder()->get()`.
- `mapCollections($collections)`: `{id, parent_id, name: attr('name'), edit_url: CollectionResource::getUrl('edit'), thumbnail: thumbnail?->getUrl('small'), children: [], children_count}`.
- `sort($movedId, $siblingId, $direction='after')`: DB transaction; `afterNode($sibling)->save()` hoặc `beforeNode`; nếu có parent → `toggleChildren($parent->id, true)`; ngược lại `loadRootNodes()`; notification success `components.collection-tree-view.notifications.collections-reordered.success`.
- `toggleChildren($nodeId, $keepOpen=false)`: tìm index đệ quy; nếu không thấy → danger notification `...node-expanded.danger`; nếu children rỗng hoặc keepOpen → load `Collection::whereParentId($nodeId)->withCount('children')->defaultOrder()`.
- `deleteAction()` → `DeleteCollection` action, `after` pull node khỏi cây.
- `addChildCollectionAction()` → `CreateChildCollection`, `after` toggleChildren keepOpen.
- `makeRootAction()` → `requiresConfirmation()`, `Collection::find(id)->makeRoot()->save()`, reload; `hidden` khi đã là root.
- `createRootCollectionAction()` → `CreateRootCollection`, mutate `collection_group_id = record->id`, after reload.
- `moveAction()` → `MoveCollection` với Select `target_id` (searchable, `get_search_builder(Collection)`, label = breadcrumb + name).
- `getTreeActions()` = `[makeRoot, move, addChild, delete]`.
- `getTreeNodesProperty()`: query Collection filter `collection_group_id` + `parent_id`, `withCount('children')`, `whereIsRoot()`, `defaultOrder()`.

### 3.6 CollectionResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Collection` |
| Permission | `catalog:manage-collections` |
| Nav | **không có** (`getNavigationItems() = []`) |
| SubNav | End |
| Pages | `index` (abort 404), `availability`, `children`, `products`, `edit`, `media`, `urls` |
| Global search | limit 5; title = `translateAttribute('name')`; attributes `['group.name']` (comment: "Needed to trig canGloballySearch()"); eager `group` |

**Form**: chỉ `Attributes::make()` (columns 1). Không có field nào khác — `name` được quản lý như một attribute.

**Breadcrumbs** (`CollectionResource.php:47-70`):

```
CollectionGroupResource index  →  CollectionGroupResource edit(group)  →  ancestors (defaultOrder)  →  current collection edit
```

**EditCollection**:
- `$formActionsAreSticky = true`.
- `DeleteAction` có schema `target_collection` (Select, `model(Collection::modelClass())`, searchable, loại bỏ `isDescendantOf($record)`, helperText hard-code tiếng Anh "Choose which collection the children of this collection should be transferred to.", `hidden` khi không có children).
- `before()`: nếu có `target_collection` → DB transaction, mỗi child `prependToNode($parent)->save()`; ngược lại `$collection->descendants()->delete()`.
- `successRedirectUrl`: parent edit nếu có parent, ngược lại group edit.

**ManageCollectionChildren** (relationship `children`):
- Columns: `attribute_data.name` (formatStateUsing `attr('name')`), `children_count` (`counts('children')`).
- recordActions: `ViewAction` url → collection edit.
- headerActions: `Support\Tables\Actions\Collections\CreateChildCollection` với `after` → `ChildCollectionCreated::dispatch($this->getRecord())`.
- `getBreadcrumbs()` = collection breadcrumbs + `children` label.

**ManageCollectionProducts** (relationship `products`):
- `public ?string $tableSortColumn = 'position'`.
- Columns: `thumbnail` (SpatieMediaLibraryImageColumn, collection, conversion small, limit 1, square), `attribute_data.name` (translateAttribute).
- recordActions: `DetachAction` (after → `CollectionProductDetached`), `EditAction` url → `ProductResource::getUrl('edit')`.
- headerActions: `AttachAction` với Select `recordId` searchable, `get_search_builder($relationModel, $search)`, reject product đã attach; action: `Relation::noConstraints(fn () => $table->getRelationship())`, `attach($product, ['position' => $relationship->count() + 1])`, dispatch `CollectionProductAttached`, `$product->searchable()`.
- `reorderable('position')`; `reorderTable()` override gọi `parent::reorderTable($order)` rồi `searchable()` lại từng product.

**ManageCollectionAvailability**: relationship `channels`; `RelationGroup('Availability')[ChannelRelationManager, CustomerGroupRelationManager::make(['pivots' => ['enabled','visible']])]`.

**ManageCollectionMedia** / **ManageCollectionUrls**: như Product/Brand.

### 3.7 CurrencyResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Currency` |
| Permission | `settings:core` |
| Nav | Settings, sort 1, icon `lunar::currencies` |
| Pages | `index`, `create`, `edit` |

**Form** (`CurrencyResource.php:51-129`) — Section `details`:

| Field | Type | Validation | Ghi chú |
|---|---|---|---|
| `name` | TextInput | `required`, `maxLength(255)` | autofocus |
| `code` | TextInput | `required`, `unique(ignoreRecord:true)`, `minLength(3)`, `maxLength(3)` | ISO 4217 |
| `exchange_rate` | TextInput | `numeric`, `required` | |
| `decimal_places` | TextInput | `numeric`, `required` | |
| `enabled` | Toggle | | |
| `default` | Toggle | | |
| `sync_prices` | Toggle | | `default(true)`, helper `currency.form.sync_prices.helper_text`, `hidden` khi `record->default` |

**Table**: `name` (BadgeableColumn + badge default), `code`, `exchange_rate`, `decimal_places`, `enabled` (IconColumn boolean), `sync_prices` (IconColumn boolean).
Không có filter, không có record action (chỉ vào edit từ row click mặc định? — **không**, table không khai báo `recordActions`; chỉ có thể sửa qua URL trực tiếp hoặc thêm `EditAction` bằng extension).

> **Lưu ý rebuild:** `CurrencyResource` **không có** `recordActions` và **không có** `toolbarActions` → bảng chỉ đọc trong UI. Đây có thể là thiếu sót; cần xác nhận với product owner.

### 3.8 CustomerGroupResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\CustomerGroup` |
| Permission | `settings:core` |
| Nav | Settings, sort 1, icon `lunar::customer-groups` |
| Pages | `index`, `create`, `edit` |

**Form**:

| Field | Type | Validation |
|---|---|---|
| `name` | TextInput | `required`, `maxLength(255)`, autofocus |
| `handle` | TextInput | `required`, `unique(ignoreRecord:true)`, live blur → snake, `minLength(3)`, `maxLength(255)` |
| `default` | Toggle | |
| `attribute_data.*` | `Attributes::make()` | theo Attribute definition |

**Table**: `name` (BadgeableColumn + badge default gray), `handle`.
`EditCustomerGroup`: `DeleteAction` chặn nếu `record->customers->count() > 0` → `customergroup.action.delete.notification.error_protected`.

### 3.9 CustomerResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Customer` |
| Permission | `sales:manage-customers` |
| Nav | Sales, sort 2, icon `lunar::customers` |
| Pages | `index`, `create`, `edit`, `view` |
| Widgets | `CustomerStatsOverviewWidget` |
| Global search | limit 5 |

**Form** (`CustomerResource.php:51-182`) — layout 6 cột:

```
Group (columnSpan 4)
├── Section id="details" → getMainFormComponents()
│   ├── Group(5 cols): title(1) first_name(2) last_name(2)
│   ├── company_name
│   └── Group(2): account_ref, tax_identifier
└── Attributes::make()          // attribute_data

Section id="details" (columnSpan 2)
└── customerGroups (CheckboxList)
```

| Field | Type | Validation |
|---|---|---|
| `title` | TextInput | `required`, `maxLength(255)`, autofocus |
| `first_name` | TextInput | `required`, `maxLength(255)`, autofocus |
| `last_name` | TextInput | `required`, `maxLength(255)`, autofocus |
| `company_name` | TextInput | `nullable`, `maxLength(255)` |
| `account_ref` | TextInput | `nullable`, `maxLength(255)` |
| `tax_identifier` | TextInput | `nullable`, `maxLength(255)` |
| `customerGroups` | CheckboxList | relationship `customerGroups`/`name`, `modifyQueryUsing: distinct(['id','name','handle','default'])` |

> 3 field cùng `->autofocus()` (title, first_name, last_name) — chỉ field đầu có hiệu lực trên browser.

**Table** (`:184-244`):

| Column | Notes |
|---|---|
| `first_name` | sortable, searchable |
| `last_name` | sortable, searchable |
| `company_name` | sortable, searchable |
| `tax_identifier` | sortable |
| `account_ref` | sortable |
| `customerGroups.name` | badge, `limitList(1)`, tooltip liệt kê tất cả group khi vượt limit |

Filters: `SelectFilter customer_group` (relationship `customerGroups`, multiple, searchable, preload, distinct).
recordActions: `ViewAction`, `DeleteAction`. toolbarActions: `BulkActionGroup[DeleteBulkAction]`. `selectCurrentPageOnly()`.

**Relation managers**: `OrdersRelationManager`, `AddressRelationManager`, `UserRelationManager`.

**ViewCustomer**: heading `"{first_name} {last_name}"`, subheading `company_name`; headerActions `[DeleteAction, EditAction]`; headerWidgets `[CustomerStatsOverviewWidget]`.

**Global search**: title `company_name ?: fullName`; attributes `first_name,last_name,company_name,account_ref,tax_identifier,users.name,users.email`; eager `users`; details: Full Name, Title, Account Reference (nếu có), Email (nếu có user).

**OrdersRelationManager**: relationship `orders`; columns = `OrderResource::getTableColumns()`; `modifyQueryUsing` with `currency`; recordActions `Action::make('viewOrder')->url(ManageOrder::getUrl())`.

**AddressRelationManager** (`RelationManagers/AddressRelationManager.php`):
- relationship `addresses`; `isReadOnly() = false`.
- Columns: `title`, `first_name`, `last_name`, `company_name`, `tax_identifier`, `line_one` (description ghép line_two/line_three), `city`, `state`, `postcode`, `contact_email`, `contact_phone`.
- recordActions:
  - `EditAction::make('editAddress')` — `fillForm` explicit 12 field; schema:
    - Group(5): title(1), first_name(2), last_name(2)
    - company_name, tax_identifier
    - Group(3): line_one, line_two, line_three
    - Group(2): `country_id` Select relationship `country`, option label = `"{emoji} {native ?: name}"`; `state` TextInput với `datalist` = `State::whereCountryId(...)->where('name','LIKE',"%{state}%")`
    - Group(2): city, postcode
    - Group(2): contact_email, contact_phone
    - `after` → `CustomerAddressEdited::dispatch($record)`
  - `DeleteAction::make('deleteAddress')`

**UserRelationManager**:
- relationship `users`; `isReadOnly() = false`.
- Columns: `name`, `email`.
- `EditAction::make('edit')` schema: `email` (required, email, colSpan 2), `password` (password, `minLength(8)`, `required(fn ($record) => blank($record))`, `dehydrateStateUsing(Hash::make)`, `dehydrated(fn ($state) => filled($state))`, `currentPassword(false)`, `confirmed()`), `password_confirmation` (password, minLength 8, `dehydrated(false)`).
- `after` → `CustomerUserEdited::dispatch($record)`.

**CustomerStatsOverviewWidget** (`Widgets/CustomerStatsOverviewWidget.php`):
```php
$avg   = (int) round($record->orders()->average(DB::RAW('sub_total * exchange_rate')));
$total = (int) round($record->orders()->sum(DB::RAW('sub_total * exchange_rate')));
```
3 Stat: Total orders (count), Avg. Spend (`Price($avg, Currency::getDefault())->formatted`), Total Spend.
Không cache, không polling.

### 3.10 DiscountResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Discount` |
| Permission | `sales:manage-discounts` |
| Nav | Sales, sort 3, icon `lunar::discounts` |
| SubNav | End |
| Pages | `index`, `edit` (`/{record}`), `limitations` (`/{record}/limitations`), `availability` (`/{record}/availability`) |

**Form** (`DiscountResource.php:75-118`) — cấu trúc động:

```
Section('')                  → getMainFormComponents()
Section('conditions')        → heading discount.form.conditions.heading
Section('buy_x_get_y')       → visible khi type == BuyXGetY
Section('amount_off')        → visible khi type == AmountOff
...$discountSchemas          → mỗi DiscountType implement LunarPanelDiscountInterface:
                               Section::make(Str::slug(get_class($type)))
                                 ->heading($type->getName())
                                 ->visible(fn (Get $get) => $get('type') == get_class($type))
                                 ->schema($type->lunarPanelSchema())
```

**Main components:**

| Field | Type | Validation | Ghi chú |
|---|---|---|---|
| `name` | TextInput | `required`, `maxLength(255)` | autofocus, `live(onBlur)`, on create `set('handle', Str::slug($state))` |
| `handle` | TextInput | `required`, `unique(ignoreRecord:true)`, `maxLength(255)` | `live(onBlur)`, on create `set('handle', Str::snake(Str::lower($state)))` |
| `starts_at` | DateTimePicker | `required`, `before(fn (Get $get) => $get('ends_at'))` | |
| `ends_at` | DateTimePicker | | |
| `priority` | TextInput | `numeric`, `minValue(1)`, `maxValue(100)` | default `1`, helper text |
| `type` | Select | `required`, `live` | options `Discounts::getTypes()` → `[class => getName()]` |
| `stop` | Toggle | | helper text |

**Conditions components** (`:139-153`):

| Field | Type | Validation |
|---|---|---|
| `coupon` | TextInput | `unique(ignoreRecord:true)`, helper "Enter the coupon required for the discount to apply, if left blank it will apply automatically." |
| `max_uses` | TextInput | helper "Leave blank for unlimited uses." |
| `max_uses_per_user` | TextInput | helper "Leave blank for unlimited uses." |
| `data.min_prices.{CODE}` | TextInput (1 per **enabled** currency) | label = `currency->code`; `afterStateHydrated` → `$state / $currency->factor` |

Fieldset label `discount.form.minimum_cart_amount.label`.

**BuyXGetY components** (`:328-358`):

| Field | Type |
|---|---|
| `data.min_qty` | TextInput numeric |
| `data.reward_qty` | TextInput numeric |
| `data.max_reward_qty` | TextInput numeric |
| `data.automatically_add_rewards` | Toggle |

**AmountOff components** (`:290-326`):

| Field | Type | Visible |
|---|---|---|
| `data.fixed_value` | Toggle, live | luôn |
| `data.percentage` | TextInput numeric | `! $get('data.fixed_value')` |
| `data.fixed_values.{CODE}` | TextInput (1 per **all** currency, không filter enabled) | `(bool) $get('data.fixed_value')`; `afterStateHydrated` → `$state / $currency->factor` |

**Table** (`:360-425`):

| Column | Notes |
|---|---|
| `status` | badge; label `discount.table.status.{state}.label`; colors: `ACTIVE` success, `EXPIRED` danger, `PENDING` gray, `SCHEDULED` info; toggleable |
| `name` | searchable, sortable, toggleable |
| `type` | `(new $state)->getName()`; toggleable |
| `starts_at` | date, sortable, toggleable |
| `ends_at` | date, sortable, toggleable |
| `coupon` | searchable, sortable, toggleable hidden by default |
| `created_at` | date, sortable, toggleable hidden by default |

`->searchable()`. recordActions `EditAction`; bulk `DeleteBulkAction`. Không có filter.

**Relation managers** (`:436-448`): `CollectionLimitation`, `BrandLimitation`, `ProductLimitation`, `ProductVariantLimitation`, `CustomerLimitation`, `ProductReward`, `ProductCondition`, `CollectionCondition`.

**ListDiscounts** — `CreateAction` schema: `Group(2)[name, handle]`, `Group(2)[starts_at, ends_at]`, `type`. Không có `using()` → dùng create mặc định của Filament.

**EditDiscount** (`Pages/EditDiscount.php`):
- `getTitle()` = `discount.pages.edit.title` ("Basic Information").
- headerActions: `DeleteAction`.
- `mutateFormDataBeforeFill`: nếu `class_exists($data['type'])` và type implements `LunarPanelDiscountInterface` → `$type->lunarPanelOnFill($data)`.
- `mutateFormDataBeforeSave`: nếu interface → `lunarPanelOnSave($data)`; ngược lại convert `data.min_prices.{code}` và `data.fixed_values.{code}` từ decimal → int bằng `(int) round($value * $currency->factor)` (chỉ currency enabled).
- `getRelationManagers()`: nếu `record->type == BuyXGetY::class` → `RelationGroup(conditions heading)[ProductCondition, CollectionCondition]` + `ProductReward`; sau đó merge `$type->lunarPanelRelationManagers()` nếu interface.

**ManageDiscountLimitations** (`Pages/ManageDiscountLimitations.php`): `BaseEditRecord` với `form()` rỗng, `getFormActions() = []`, RMs `RelationGroup('Limitations')[Customer, Collection, Brand, Product, ProductVariant]`.

**ManageDiscountAvailability**: relationship `channels`; `RelationGroup('Availability')[ChannelRelationManager, CustomerGroupRelationManager(pivots enabled/visible)]`.

**ManageBuyXGetYDiscount** (`Pages/ManageBuyXGetYDiscount.php`): tồn tại nhưng **không được đăng ký** trong `getDefaultPages()` lẫn subnav → **dead code**.

### 3.11 LanguageResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Language` |
| Permission | `settings:core` |
| Nav | Settings, sort 1, icon `lunar::languages` |
| Pages | `index`, `create`, `edit` |

**Form**: `name` (required, max 255, autofocus), `code` (required, `minLength(2)`, `maxLength(5)`), `default` (Toggle).
**Table**: `name` (BadgeableColumn + badge default), `code`. Không filter, không record action.

### 3.12 OrderResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Order` |
| Permission | `sales:manage-orders` |
| Nav | Sales, sort 1, icon `lunar::orders`, badge |
| Pages | `index`, `order` (`/{record}`), `edit` (`/{record}/edit`) — `create` **comment out** |
| Global search | limit 5 |

**Form**: không có (Order được tạo từ storefront). `CreateOrder` page tồn tại nhưng không route.

**Table** (`OrderResource.php:64-146`):

| Column | Notes |
|---|---|
| `status` | toggleable, `formatStateUsing(OrderStatus::getLabel)`, `color(OrderStatus::getColor)`, badge |
| `reference` | toggleable, searchable |
| `customer_reference` | toggleable, searchable |
| `billingAddress.fullName` | toggleable, `searchable(['first_name','last_name'])` |
| `new_customer` | toggleable, `CustomerStatus::getLabel/getColor/getIcon`, badge |
| `tags.value` | badge, toggleable, `separator(',')` |
| `billingAddress.postcode` | toggleable, searchable |
| `billingAddress.contact_email` | toggleable, `copyable()`, `copyMessage('Email address copied')`, `copyMessageDuration(1500)`, searchable |
| `billingAddress.contact_phone` | toggleable |
| `total` | toggleable, `$state->formatted` |
| `placed_at` | toggleable, dateTime |

**Filters** (`:148-196`):
- `SelectFilter status` multiple, options từ `config('lunar.orders.statuses')` → `[status => label]`.
- `Filter placed_at`: `DatePicker placed_after` (default `now()->subMonths(6)`), `DatePicker placed_before`; query `whereDate('placed_at','>=',...)` / `'<='`; `indicateUsing` → 2 Indicator với `removeField`.
- `SelectFilter tags` multiple, relationship `tags`/`value`.

**Table behaviour**: `modifyQueryUsing(with(['currency']))`, `persistFiltersInSession()`, recordActions `EditAction` url → `ManageOrder`, `recordUrl` → `ManageOrder`, toolbarActions `BulkActionGroup[UpdateStatusBulkAction('update_status')->deselectRecordsAfterCompletion()]`, `defaultSort('id','DESC')`, `selectCurrentPageOnly()`, `deferLoading()`, `poll('60s')`.

**Global search**: title = `reference`; url = `order`; attributes `reference, customer_reference, notes, billingAddress.first_name, billingAddress.last_name, billingAddress.contact_email, tags.value`; eager `billingAddress, tags`; details: Status, Total, Customer, Email (nếu có), Date (nếu có `placed_at`).

**ListOrders**: tabs = `'all'` + mỗi status có `favourite = true` trong config (`awaiting-payment`, `payment-offline`, `payment-received`, `dispatched` — `dispatched` thiếu key `label` → tab label `null`). `getMaxContentWidth() = Width::Full`.

**EditOrder** (`Pages/EditOrder.php`):
- `Action('payment related actions')` color gray, url `'#'` — **placeholder/dead**.
- `Action('update_status')`: Select `status` default `record->status`, options config, required; `Placeholder('additional content and mailer')`; modalWidth `md`, slideOver; action `$record->update(['status' => $data['status']])`; after → success notification `order.action.update_status.notification`.
- `Action('download_pdf')`: notification + `response()->streamDownload(Pdf::loadView('lunarpanel::pdf.order', ['record' => $this->record])->stream(), name: "Order-{reference}.pdf")`.
- redirect → `index`.

**ManageOrder** — xem §11 (Infolists) và §18 (flow).

### 3.13 ProductOptionResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\ProductOption` |
| Permission | `settings` |
| Nav | Settings, sort 1, icon `lunar::product-options` |
| Pages | `index`, `create`, `edit` |

**Form**:

| Field | Type | Validation | Ghi chú |
|---|---|---|---|
| `name` | TranslatedText | `required`, `maxLength(255)` | live blur → handle slug (default lang), autofocus |
| `label` | TranslatedText | `required`, `maxLength(255)` | autofocus |
| `handle` | TextInput | `required`, `maxLength(255)` | live blur → snake; `disabled` khi `operation == 'edit' && ! $record->shared` |

**Table**: `name` (TranslatedTextColumn searchable), `label` (TranslatedTextColumn searchable), `handle` (searchable), `shared` (BooleanColumn).
**Filters**: `Filter('shared')` → `where('shared', true)`.
`->searchable()`. recordActions `EditAction`; bulk delete.

**CreateProductOption**: `mutateFormDataBeforeCreate` → `$data['shared'] = true`.
**EditProductOption**: header `DeleteAction`; `getRelationManagers()` chỉ trả `ValuesRelationManager` khi `record->shared`.

**ValuesRelationManager**: relationship `values`; `getTableRecordTitle` = `translate('name')`; form `name` (TranslatedText, required, max 255); table `name` (TranslatedTextColumn), `position`; `defaultSort('position','asc')`, `reorderable('position')`; Create/Edit/Delete + bulk delete.

### 3.14 ProductResource (resource lớn nhất — 466 dòng)

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Product` |
| Permission | `catalog:manage-products` |
| recordTitleAttribute | `recordTitle` (accessor trên model) |
| Nav | Catalog, sort 1, icon `lunar::products` |
| SubNav | End |
| Global search | limit 5 |
| Widgets | `ProductOptionsWidget`, `VariantSwitcherTable` |
| Pages | 12 (xem dưới) |

**Form** (`:139-182`) — columns(1):

| # | Component | Điều kiện hiển thị |
|---|---|---|
| 1 | `Shout('product-status')` type info, content `product.status.unpublished.content` | `hidden` khi `status === 'published'` |
| 2 | `Shout('product-customer-groups')` type warning, content `product.status.availability.customer_groups` | `hidden` khi `!published || hasEnabledCustomerGroup` |
| 3 | `Shout('product-no-default-customer-group')` type warning | `hidden` khi `!published || !hasEnabledCustomerGroup \|\| CustomerGroup::getDefault()` |
| 4 | `Shout('product-hidden-from-guests')` type warning | `hidden` khi `!published \|\| !hasEnabled \|\| !default \|\| isDefaultGroupVisibleToGuests` |
| 5 | `Shout('product-channels')` type warning | `hidden` khi `!published \|\| channels()->where('enabled',true)->count()` |
| 6 | `Section` → `getMainFormComponents()` | luôn |
| 7 | `Attributes::make()` (product attribute_data) | luôn |
| 8 | `Attributes::make()->using(ProductVariant::class)->relationship('variant')` | `hidden` khi `record->hasVariants` |

**Main form components** (`:184-191`):

| Field | Type | Validation |
|---|---|---|
| `brand_id` | Select relationship `brand`/`name` | searchable, preload, `createOptionForm([TextInput::make('name')->required()])` |
| `product_type_id` | Select relationship `productType`/`name` | searchable, preload, `live`, `required` |
| `tags` | `Support\Forms\Components\Tags` | suggestions = `Tag::all()->pluck('value')`, `splitKeys(['Tab', ','])`, helper text |

> **Quan trọng:** `name`, `sku`, `base_price` **không** nằm trong form edit. `name` được sửa qua `attribute_data` (component `Attributes`). `sku` sửa ở trang Identifiers (nếu 1 variant) hoặc trang Variant. `base_price` sửa ở trang Pricing.

**Helper component getters** (`:193-289`):

| Method | Trả về | Chi tiết |
|---|---|---|
| `getSkuValidation()` | array | hook `extendSkuValidation`, default `['required' => true, 'unique' => true]` |
| `getSkuFormComponent()` | TextInput | `sku`, label, `required($validation['required'])`, nếu unique → `unique(fn () => (new ProductVariant)->getTable())` |
| `getBasePriceFormComponent()` | TextInput | `base_price`, numeric, `prefix(Currency::getDefault()->code)`, rules `min:{1/factor}`, `decimal:0,{decimal_places}`, `required` |
| `getBaseNameFormComponent()` | TranslatedText hoặc TextInput | Chọn theo `Attribute::whereHandle('name')->whereAttributeType(morphName())->first()?->type`; nếu `Text::class` → TextInput; label `product.form.name.label`, `required` |
| `getBrandFormComponent()` | Select | (như trên) |
| `getProductTypeFormComponent()` | Select | (như trên) |
| `getTagsFormComponent()` | Tags | (như trên) |
| `getAttributeDataFormComponent()` | `Attributes::make()` | |
| `getVariantAttributeDataFormComponent()` | `Attributes` với `using(ProductVariant)` + `relationship('variant')` | hidden khi `hasVariants` |

**Table** (`:291-394`):

| Column | Chi tiết |
|---|---|
| `status` | badge; `getStateUsing(deleted_at ? 'deleted' : status)`; `formatStateUsing(product.table.status.states.{state})`; colors: draft warning, published success, deleted danger, else primary |
| `thumbnail` (SpatieMediaLibraryImageColumn) | collection `lunar.media.collection`, conversion `small`, `filterMediaUsing`: nếu có media `custom_properties.primary = true` → chỉ media đó, ngược lại tất cả; limit 1, square, label `''` |
| `attribute_data.name` (TranslatedTextColumn) | `attributeData()`, `limitedTooltip()`, `limit(50)`, searchable |
| `brand.name` | toggleable, searchable |
| `variants.sku` | `tooltip`: nếu `variants->count() > getListLimit()` → liệt kê SKU (cắt còn 30 nếu > 30); `listWithLineBreaks()`, `limitList(1)`, toggleable, searchable |
| `variants_sum_stock` | `sum('variants','stock')` |
| `productType.name` | `limit(30)` + tooltip khi vượt limit, toggleable |

Filters: `SelectFilter brand` (relationship), `TrashedFilter`.
recordActions `EditAction`; bulk `DeleteBulkAction`. `selectCurrentPageOnly()`, `deferLoading()`.

**Relations** (`:396-407`): `RelationGroup('Availability')[ChannelRelationManager, CustomerGroupRelationManager]`, `MediaRelationManager`, `PriceRelationManager`, `CustomerGroupPricingRelationManager`.

**Pages & routes** (`:409-425`):

| Key | Route | Page |
|---|---|---|
| `index` | `/` | `ListProducts` |
| `edit` | `/{record}/edit` | `EditProduct` |
| `availability` | `/{record}/availability` | `ManageProductAvailability` |
| `identifiers` | `/{record}/identifiers` | `ManageProductIdentifiers` |
| `media` | `/{record}/media` | `ManageProductMedia` |
| `pricing` | `/{record}/pricing` | `ManageProductPricing` |
| `inventory` | `/{record}/inventory` | `ManageProductInventory` |
| `shipping` | `/{record}/shipping` | `ManageProductShipping` |
| `variants` | `/{record}/variants` | `ManageProductVariants` |
| `urls` | `/{record}/urls` | `ManageProductUrls` |
| `collections` | `/{record}/collections` | `ManageProductCollections` |
| `associations` | `/{record}/associations` | `ManageProductAssociations` |

**Query**: `getEloquentQuery()` = parent + `withCount('variants')` + `withoutGlobalScopes([SoftDeletingScope::class])`.
**Global search**: title `translateAttribute('name')`; attributes `variants.sku`, `tags.value`; eager `variants, brand, tags`; details = SKU (`variants->first()->getIdentifier()`), Stock, Brand.

**ListProducts** (`Pages/ListProducts.php`):

- headerActions: `CreateAction::make()->createAnother(false)->schema(createActionFormInputs())->using(createRecord)->successRedirectUrl(edit)`.
- `createActionFormInputs()`:
  ```
  Grid(2): [ getBaseNameFormComponent(), getProductTypeFormComponent()->required() ]
  Grid(2): [ getSkuFormComponent(),     getBasePriceFormComponent()            ]
  ```
- `createRecord(array $data, string $model)`:
  ```php
  $currency = Currency::getDefault();
  $nameAttribute = Attribute::whereAttributeType($model::morphName())->whereHandle('name')->first()->type;
  DB::beginTransaction();
  $product = $model::create([
      'status' => 'draft',
      'product_type_id' => $data['product_type_id'],
      'attribute_data' => ['name' => new $nameAttribute($data['name'])],
  ]);
  $variant = $product->variants()->create([
      'tax_class_id' => TaxClass::getDefault()->id,
      'sku' => $data['sku'],
  ]);
  $variant->prices()->create([
      'min_quantity' => 1,
      'currency_id' => $currency->id,
      'price' => (int) bcmul($data['base_price'], $currency->factor),
  ]);
  DB::commit();
  return $product;
  ```
- Tabs: `all`; `published` (`where status = published`); `draft` (`where status = draft`, badge = `Product::query()->where('status','draft')->count()`).
- `getMaxContentWidth() = Width::Full`.

**EditProduct**:
- `$formActionsAreSticky = true`.
- headerActions:
  - `EditAction::make('update_status')` — label `product.actions.edit_status.label`, modalHeading, `->record($this->record)`, schema `Radio('status')` options `published`/`draft` + `descriptions`, `live()`.
  - `DeleteAction`
  - `ForceDeleteAction()->databaseTransaction()`
  - `RestoreAction`
- `getRelationManagers() = []` (RMs chỉ ở các trang con).

**ManageProductIdentifiers** (`BaseEditRecord`):
- public props: `?string $sku, $gtin, $mpn, $ean`.
- `shouldRegisterNavigation()`: `($parameters['record']->variants_count ?? variants()->count()) == 1`.
- `mount()` load từ `variants()->first()`.
- `handleRecordUpdate()`: update **variant** (không update product), return product.
- `form()`: Section với `ProductVariantResource::getSkuFormComponent()->live()->unique(table: variant table, ignorable: $variant, ignoreRecord: true)`, `getGtinFormComponent()`, `getMpnFormComponent()`, `getEanFormComponent()`; `statePath('')`.
- `getFormActions()` = `[getSaveFormAction()]` (không có Cancel).
- `getRelationManagers() = []`.

**ManageProductInventory**:
- public props: `stock`, `backorder`, `purchasable`, `unit_quantity`, `quantity_increment`, `min_quantity`.
- `shouldRegisterNavigation()`: variants count == 1.
- `handleRecordUpdate()`: update variant + `ProductVariantInventoryUpdated::dispatch($variant)`.
- `getDefaultForm()`: `(new ManageVariantInventory)->form($schema)->statePath('')`.

**ManageProductMedia**: extends `ManageMediasRelatedRecords`.

**ManageProductPricing** (`BaseEditRecord` + `ManagesProductPricing`):
- `shouldRegisterNavigation()`: variants count == 1.
- `getOwnerRecord()`: `variants()->first()`.
- `form()`: Section[Group(2)[tax_class_id, tax_ref], `getBasePriceFormSection()`], `statePath('')`, + hook `extendForm`.
- `getRelationManagers()`: `CustomerGroupPricingRelationManager::make(['ownerRecord' => firstVariant])`, `PriceRelationManager::make(['ownerRecord' => firstVariant])`.
- `table()`: price breaks — `modifyQueryUsing(orderBy min_quantity asc)`, columns `price` (formatted), `currency.code`, `min_quantity`, `customerGroup.name`; filters `currency` (relationship preload), `min_quantity` (options từ `Price::where(priceable_id, owner->id)`); `CreateAction`/`EditAction` `mutateDataUsing` → `price = (int)($price * currency->factor)`; `DeleteAction`.

**ManageProductShipping**:
- public `bool $shippable = true`; `?array $dimensions = ['length_value'=>0,'length_unit'=>'mm','width_value'=>0,'width_unit'=>'mm','height_value'=>0,'height_unit'=>'mm','weight_value'=>0,'weight_unit'=>'kg']`.
- `shouldRegisterNavigation()`: variants count == 1.
- `mount()`: merge variant values vào dimensions; `shippable`.
- `handleRecordUpdate()`: update variant với `shippable`, `volume_unit = 'l'`, `volume_value = ManageVariantShipping::getVolume(width, length, height)`, + dimensions.
- `form()`: Toggle `shippable` (colSpan 2) + 4 `TextInputSelectAffix`:
  - `dimensions.length_value` / `width_value` / `height_value` / `weight_value`: numeric, `required`, `minValue(0)`, `maxValue(999999.9999)`, select unit từ `Converter::getMeasurements()['length'|'weight']`, `selectablePlaceholder(false)`.
  - Section columns `['sm' => 1, 'xl' => 2]`.

**ManageProductUrls**: extends `ManageUrlsRelatedRecords`, `$model = ProductContract`.

**ManageProductVariants** (`BaseManageRelatedRecords`):
- relationship `variants`.
- headerWidgets: `[ProductOptionsWidget::class]`.
- `shouldRegisterNavigation()`: `config('lunar.panel.enable_variants', true)`.
- `canAccess()`: false nếu `enable_variants === false`.
- `form()`: `name` TextInput `required`, `maxLength(255)`.
- `table()`: `getDefaultTable()` trả `$table` nguyên bản (không cột) — bảng variant thực chất do `ProductOptionsWidget` render.

**ManageProductAssociations**:
- relationship `associations`.
- form: `product_target_id` (Select, required, searchable, `getSearchResultsUsing` = `get_search_builder(Product::modelClass(), $search)` → `translateAttribute('name')`, `getOptionLabelUsing`), `type` (Select, required, `ProductAssociation::getTypes()`).
- table: `inverseRelationship('parent')`; columns `target` (name, limit 50 + tooltip), `target.variants.sku` (label SKU), `type` (enum label qua `config('lunar.products.association_types_enum')`, fallback raw state).
- headerActions: `CreateAction` after → `ProductAssociationsUpdated`; recordActions `DeleteAction` after event; bulk `DeleteBulkAction` after event.

### 3.15 ProductTypeResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\ProductType` |
| Permission | `catalog:manage-products` |
| Nav | Catalog, sort 2, **parent item = "Products"**, icon = `protected static string\|BackedEnum\|null $navigationIcon = 'heroicon-o-swatch'` (property, kèm comment "TODO: remove me in Filament 3.1") |
| Pages | `index`, `create`, `edit` |

**Form** (`ProductTypeResource.php:55-84`):

```
Section → name (TextInput, required, maxLength 255, autofocus)
Tabs('Attributes')
├── Tab('product_attributes')  → AttributeSelector('mappedAttributes')->withType(Product::morphName())->relationship('mappedAttributes')->label('')->columnSpan(2)
└── Tab('variant_attributes')  → AttributeSelector('mappedAttributes')->withType(ProductVariant::morphName())->relationship('mappedAttributes')->label('')->columnSpan(2)
                                  visible khi config('lunar.panel.enable_variants', true)
```

**Table**: `name`, `products_count` (`counts('products')`), `product_attributes_count` (`counts('productAttributes')`), `variant_attributes_count` (`counts('variantAttributes')`, visible khi enable_variants).

**EditProductType**: `DeleteAction` chặn nếu `record->products->count() > 0` → `producttype.action.delete.notification.error_protected`.

### 3.16 ProductVariantResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\ProductVariant` |
| Permission | `catalog:manage-products` |
| Nav | **không** (`shouldRegisterNavigation(): false`) |
| SubNav | End |
| Pages | `index`, `edit`, `pricing`, `media`, `identifiers`, `inventory`, `shipping` |

**Form**: chỉ `Attributes::make()` (columns 1).
**Table**: `getTableColumns() = []`, filters `[]`, recordActions `[]`, toolbarActions `[]`, `selectCurrentPageOnly()`, `deferLoading()`.

**Component getters** (`:94-291`) — tất cả `public static`, tái sử dụng bởi các trang:

| Method | Type | Chi tiết |
|---|---|---|
| `getSkuFormComponent()` | TextInput | `sku` (không label/validation ở đây) |
| `getGtinFormComponent()` | TextInput | label `productvariant.form.gtin.label` |
| `getMpnFormComponent()` | TextInput | label `...mpn.label` |
| `getEanFormComponent()` | TextInput | label `...ean.label` |
| `getStockFormComponent()` | TextInput | label `...stock.label`, numeric |
| `getBackorderFormComponent()` | TextInput | label `...backorder.label`, numeric |
| `getPurchasableFormComponent()` | Select | options `always`, `in_stock`, `in_stock_or_on_backorder` |
| `getUnitQtyFormComponent()` | TextInput | numeric, `minValue(1)`, helper |
| `getQuantityIncrementFormComponent()` | TextInput | numeric, helper |
| `getMinQuantityFormComponent()` | TextInput | numeric, helper |
| `getTaxClassIdFormComponent()` | Select | `TaxClass::all()->pluck('name','id')`, `required` |
| `getTaxRefFormComponent()` | TextInput | helper `product.pages.pricing.form.tax_ref.helper_text` |
| `getShippableFormComponent()` | Toggle | colSpan 2 |
| `getMeasurements($key)` | array | từ `Converter::getMeasurements()[$key]` |
| `getLengthFormComponent()` | TextInputSelectAffix | `length_value` + select `length_unit` |
| `getWidthFormComponent()` | TextInputSelectAffix | `width_value` + `width_unit` |
| `getHeightFormComponent()` | TextInputSelectAffix | `height_value` + `height_unit` |
| `getWeightFormComponent()` | TextInputSelectAffix | `weight_value` + `weight_unit` |
| `getVariantSwitcherWidget($record)` | Action | label `widgets.variant_switcher.label`, `modalContent` = view `lunarpanel::actions.switch-variant` với `record->product`, `slideOver()` |

**Breadcrumbs** (`getBaseBreadcrumbs`):
```
ProductResource edit(product)  →  ProductResource variants(product)  →  ProductVariantResource edit(variant)
```

**EditProductVariant**:
- `$formActionsAreSticky = true`.
- `mount()`: nếu `variant->mappedAttributes->isEmpty()` → redirect tới `identifiers`.
- `shouldRegisterNavigation()`: `$parameters['record']->mappedAttributes->isNotEmpty()`.
- headerActions: switch variant action.
- `getCancelFormAction()` → url về `ProductResource::getUrl('variants')`.

**ManageVariantIdentifiers**: form Section[sku (live, unique ignoring record), gtin, mpn, ean]; breadcrumbs; icon `lunar::product-identifiers`; header switch variant.

**ManageVariantInventory**: form Section[stock, backorder, purchasable, unit_quantity, quantity_increment, min_quantity] columns `['sm'=>1,'xl'=>3]`; `handleRecordUpdate` → parent + dispatch `ProductVariantInventoryUpdated`.

**ManageVariantMedia** (`BaseManageRelatedRecords`, relationship `images`):
- Table heading `relationmanagers.medias.title`, description `...variant_description`; `modifyQueryUsing(orderBy('position'))`.
- Columns: `image` (ImageColumn, state = small conversion nếu có, ngược lại URL gốc), `file_name` (limit 30), `custom_properties.name`, `primary` (ToggleColumn; `beforeStateUpdated`: nếu `true` → set tất cả media khác `primary = false`).
- headerActions `CreateAction('attach')`:
  - modalWidth Medium.
  - schema: `Shout('no_media_available')` content `relationmanagers.medias.all_media_attached`, visible khi `product->media()->count() <= images()->count()`; `Select('media_id')` options = media của product chưa attach, label HTML `<img src=... style="width:75px">` + name, `disabled` khi hết media, `native(false)`, `allowHtml()`, `required`; `Toggle('primary')` visible khi còn media.
  - `using()`: `isPrimary = $data['primary'] ?? false`; nếu `!isPrimary && images empty` → `isPrimary = true`; `position = images->pluck('pivot.position')->sort()->last() + 1` (nếu có ảnh); nếu primary → clear primary các ảnh khác; `images()->attach([media_id => ['position' => $position, 'primary' => $isPrimary]])`.
- recordActions: `Action('detach')` → `images()->detach($record)`.
- `reorderRecordsTriggerAction(...->button())`, `reorderable('position', true)`.

**ManageVariantPricing**: `ManagesProductPricing`; `getOwnerRecord()` = `$this->getRecord()`; header switch variant; RMs `[CustomerGroupPricingRelationManager, PriceRelationManager]`.

**ManageVariantShipping**:
- `handleRecordUpdate()`: tính `volume = static::getVolume(width, length, height)`; `$record->update([...$data, 'volume_unit' => 'l', 'volume_value' => $volume])`.
- `getVolume($width, $length, $height)`: convert từng chiều sang cm qua `Converter::value(...)->from('length.'.$unit)->to('length.cm')->convert()->getValue()`, rồi `Converter::from('volume.ml')->to('volume.l')->value($length * $width * $height)->convert()->getValue()`.
- `form()`: Section[shippable, length, width, height, weight] columns `['sm'=>1,'xl'=>2]`.

### 3.17 StaffResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Lunar\Admin\Models\Staff` (concrete, không phải contract) |
| Permission | `settings:manage-staff` |
| Nav | Settings, sort 1, icon `lunar::staff`, badge = `Staff::count()` |
| Pages | `index`, `acl` (`/access-control`), `create`, `edit` |

**Form** (`StaffResource.php:62-176`):

| Field | Type | Validation | Ghi chú |
|---|---|---|---|
| `first_name` | TextInput | `required`, `maxLength(255)` | autofocus |
| `last_name` | TextInput | `required`, `maxLength(255)` | autofocus |
| `email` | TextInput | `email`, `required`, `unique(ignoreRecord:true)`, `maxLength(255)` | |
| `password` | TextInput | `password`, `required(fn ($record) => blank($record))`, `maxLength(255)` | `dehydrateStateUsing(Hash::make)`, `dehydrated(fn ($state) => filled($state))`, hint `staff.form.password.hint` khi edit |
| `admin` | Toggle | `visible(fn ($record) => $record?->admin)`, `disabled()` | helper "Super admin roles cannot be changed in the hub." |
| `roles` | Select multiple | `dehydrated(false)` | options = `LunarAccessControl::getRoles()`; nếu user hiện tại **không** có role admin → loại bỏ các role admin khỏi options; helper `trans_choice('staff.form.roles.helper', count, ['roles' => ...])` liệt kê role admin đang chọn; `afterStateHydrated` từ `getRoleNames()`; `afterStateUpdated` → set state của `PermissionSelector` = `$permission->getPermissionState()`; `reactive()`; `saveRelationshipsUsing` → `syncRoles($state)` |
| `permissions` | `PermissionSelector` | `dehydrated(false)` | xem §9.4 |
| container | `Grid` | `hidden(fn ($record) => $record?->admin)` | chứa roles + permissions |

**Table**: `first_name`, `last_name`, `email`, `admin` (label `''`, badge, `state = admin ? badge label : ''`).
recordActions `EditAction`; bulk `DeleteBulkAction`.

**ListStaff** headerActions: `Action('access-control')` label `staff.action.acl.label`, `color(Color::Lime)`, url → `StaffResource::getUrl('acl')`; `CreateAction`.

**AccessControl page** (`Pages/AccessControl.php`, 219 dòng):

| Thuộc tính | Giá trị |
|---|---|
| Base | `Filament\Resources\Pages\Page` |
| View | `lunarpanel::resources.staff-resource.pages.access-control` |
| State | `public array $state = []`; `private string $stateSeparator = '#'` |
| Title | `staff.acl.title` ("Access Control") |

Logic:
- `mount()`: với mỗi role trong `$this->roles` → `Role::findByName(handle, guard)` → `syncRolePermissions()` set `state.{role}#{permission} = bool`.
- `getStatePath($role, $permission)` = `"state.{$role}#{$permission}"`.
- `updatedState($value, $path)`:
  - `resolveRolePermissionFromPath()`: explode theo `#`; validate role & permission **vừa đăng ký trong manifest** vừa tồn tại trong DB; lỗi → `no-role` / `no-permission` / `no-role-permission` / `error`; set state false + danger notification.
  - Nếu `$value === true` → `$role->givePermissionTo($permission)`.
  - Nếu `false` → `revokePermissionTo`; nếu permission là **group cha** → revoke toàn bộ children + set state children = false.
  - Notification success `staff.acl.notification.updated` ("Updated").
- `getRolesProperty()`: `LunarAccessControl::getRoles()` **loại bỏ role admin**.
- `getPermissionsProperty()`, `getGroupedPermissionsProperty()`.
- headerActions: `Action('add_role')` label `staff.action.add-role.label` (translateLabel), schema `TextInput('name')` (label `staff.form.role.label`, `unique(table: Role::class)`, `required`), action → `Role::create(['name' => ..., 'guard_name' => guard])` + `syncRolePermissions()`, modalWidth `md`.
- `deleteRoleAction()`: icon trash, color danger, size Small, tooltip `staff.action.delete-role.label`, `iconButton()`, `requiresConfirmation()`, modalHeading `staff.action.delete-role.heading` với `:role` = `transLabel`, action: `Role::findByName(handle)` → `data_forget` state của mọi permission → `$role->delete()`.
- View hiển thị bảng: cột đầu sticky (permission label + description), mỗi role 1 cột với icon check/x circle (Alpine `$wire.$entangle`), row cuối có nút xoá role cho role **không phải first-party**.

### 3.18 TagResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\Tag` |
| Permission | `settings` |
| Nav | Settings, sort 1, icon `lunar::tags` |
| Pages | `index`, `create`, `edit` |

Form: `value` (TextInput, `required`, `maxLength(255)`, autofocus). Table: `value`. recordActions `EditAction`; bulk delete.

### 3.19 TaxClassResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\TaxClass` |
| Cluster | `Taxes` |
| Permission | `settings:core` |
| Nav | (trong cluster Taxes), sort 1, icon `lunar::tax` |
| Pages | `index`, `create`, `edit` |

Form: Section[`name` (required, max 255, autofocus), `default` (Toggle)].
Table: `name` (BadgeableColumn + badge default).
**EditTaxClass**: `DeleteAction->before()` — nếu `record->productVariants()->exists()` → danger notification `taxclass.delete.error.title` + `taxclass.delete.error.body` + `$action->halt()`.

### 3.20 TaxRateResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\TaxRate` |
| Cluster | `Taxes` |
| Permission | `settings:core` |
| Nav | (Taxes), sort 1, icon `lunar::tax` |
| Pages | `index`, `edit`, `create` |

Form: Section[`name` (`unique(column:'name', ignoreRecord:true)`, required, max 255, autofocus), `priority` (required, numeric, `maxLength(255)` — **quirk**, maxLength trên numeric), `tax_zone_id` (Select relationship `taxZone`/`name`, `live`, required)].
Table: `name`, `taxZone.name`, `priority`.
Relations: `TaxRateAmountRelationManager`.

**TaxRateAmountRelationManager** (`RelationManagers/TaxRateAmountRelationManager.php`) — dùng `Filament\Resources\RelationManagers\RelationManager` trực tiếp (không phải `BaseRelationManager`):
- relationship `taxRateAmounts`; `isReadOnly() = false`; `isLazy = false`.
- form: `tax_class_id` (Select, required, `unique(TaxRateAmount::modelClass(), 'tax_class_id', ignoreRecord:true, modifyRuleUsing: where tax_rate_id = owner)`, relationship `taxClass`), `percentage` (TextInput, numeric, required); columns(2).
- table: description `relationmanagers.tax_rate_amounts.table.description`, `paginated(false)`, header `CreateAction('create')`, columns `taxClass.name`, `percentage`; `EditAction`, `DeleteAction`.

### 3.21 TaxZoneResource

| Thuộc tính | Giá trị |
|---|---|
| Model | `Contracts\TaxZone` |
| Cluster | `Taxes` |
| Permission | `settings:core` |
| Nav | (Taxes), sort 1, icon `lunar::tax` |
| Pages | `index`, `edit`, `create` |

**Form** (`TaxZoneResource.php:56-308`) — Section:

| Field | Type | Validation | Visible |
|---|---|---|---|
| `name` | TextInput | `required`, `maxLength(255)` | luôn (autofocus) |
| `price_display` | Select | `required` | luôn; options `tax_inclusive` / `tax_exclusive` |
| `active` | Toggle | | luôn (Group 2 cột với default) |
| `default` | Toggle | | luôn |
| `zone_type` | Select | `required`, `live`, `selectablePlaceholder(false)` | luôn; default `country`; options `country` / `states` / `postcodes` |
| `zone_countries` | Select multiple | `required`, `dehydrated(false)` | `zone_type == 'country'`; options `Country::get()->pluck('name','iso3')`; `loadStateFromRelationshipsUsing` từ `countries.country.iso3`; `getOptionLabelsUsing`; `saveRelationshipsUsing` → `syncCountries(ids)` + `states()->delete()` + `postcodes()->delete()` |
| `zone_country` | Select | `required`, `dehydrated(false)` | `zone_type !== 'country'`; options `Country::get()->pluck('name','id')`, searchable; `afterStateHydrated` từ `countries.country->first()->id` |
| `zone_states` | Select multiple | `required`, `dehydrated(false)` | `zone_type == 'states'`; options `State::where('country_id', $get('zone_country'))->pluck('name','code')`; load/save tương ứng; save → `syncCountries([zone_country])` + `syncStates(ids)` + `postcodes()->delete()` |
| `zone_postcodes` | Textarea rows 10 | `required`, `dehydrated(false)` | `zone_type == 'postcodes'`; helper; load = `postcodes->pluck('postcode')->join("\n")`; save → `syncCountries([zone_country])` + `syncPostcodes()` + `states()->delete()` |

Private sync helpers:
- `syncCountries(TaxZoneContract $tz, $selectedCountries)`: `createMany` cho country chưa có; `whereNotIn('country_id', $selected)->delete()`.
- `syncStates(...)`: tương tự với `state_id`.
- `syncPostcodes($tz, $countryId, $postcodes)`: `explode("\n", str_replace(' ', '', $postcodes))` → `unique()->filter()`; `postcodes()->delete()` rồi `createMany([country_id, postcode])`.

**Table**: `name` (BadgeableColumn + badge default), `zone_type` (translated `taxzone.form.zone_type.options.{state}`), `active` (IconColumn boolean).

---

## 4. Pages

### 4.1 Page inventory

| Page | Loại | Route | Permission | Mục đích |
|---|---|---|---|---|
| `Filament\Pages\Dashboard` | Panel page | `/lunar` | — | Dashboard với 7 widget |
| `StaffResource\Pages\AccessControl` | Resource page (custom view) | `/lunar/staff/access-control` | `settings:manage-staff` | Ma trận role × permission |
| `CollectionGroupResource\Pages\EditCollectionGroup` | Edit page + footer widget | `/lunar/collection-groups/{record}/edit` | `catalog:manage-collections` | Sửa group + cây collection |
| `OrderResource\Pages\ManageOrder` | View page (custom infolist) | `/lunar/orders/{record}` | `sales:manage-orders` | Trang quản lý đơn hàng đầy đủ |

**Không có** các page: Settings tổng hợp, Extensions, Reports, Profile tuỳ biến (dùng profile mặc định Filament), 2FA setup (dùng của Filament).

### 4.2 Base page classes (`src/Support/Pages/`)

| Class | Extends | Traits | Điểm mở rộng |
|---|---|---|---|
| `BasePage` | `Filament\Pages\Page` | — | `$permission`; `mount()` `abort_unless(hasPermission, 403)`; `registerNavigationItems()` ẩn khi không có quyền |
| `BaseDashboard` | `Filament\Pages\Dashboard` | — | như `BasePage` |
| `BaseCreateRecord` | `CreateRecord` | `CallsHooks`, `ExtendsFooterWidgets`, `ExtendsFormActions`, `ExtendsForms`, `ExtendsHeaderActions`, `ExtendsHeaderWidgets`, `ExtendsHeadings` | hooks `beforeCreate`, `beforeCreation`, `afterCreation` |
| `BaseEditRecord` | `EditRecord` | như trên | hooks `beforeFill`, `beforeSave`, `beforeUpdate`, `afterUpdate`; `afterSave()` → `sync_with_search($this->getRecord())` |
| `BaseListRecords` | `ListRecords` | `CallsHooks`, `ExtendsFooterWidgets`, `ExtendsHeaderActions`, `ExtendsHeaderWidgets`, `ExtendsHeadings`, `ExtendsTablePagination`, `ExtendsTabs` | `applySearchToTableQuery` override (Scout-aware) |
| `BaseViewRecord` | `ViewRecord` | `CallsHooks`, `ExtendsFooterWidgets`, `ExtendsHeaderActions`, `ExtendsHeaderWidgets`, `ExtendsHeadings`, `ExtendsInfolist` | hook `extendsInfolist` |
| `BaseManageRelatedRecords` | `ManageRelatedRecords` | `CallsHooks`, `ExtendsFooterWidgets`, `ExtendsHeaderActions`, `ExtendsHeaderWidgets`, `ExtendsHeadings`, `ExtendsTables` | hook `extendTable` |

**`BaseListRecords::applySearchToTableQuery()`** (`:27-62`):
```php
$this->applyColumnSearchesToTableQuery($query);
if (! $scoutEnabled || ! $isScoutSearchable) {
    $this->applyGlobalSearchToTableQuery($query);
}
if (filled($search) && $scoutEnabled && $isScoutSearchable) {
    $trashedFilter = firstWhere(fn ($f) => $f instanceof TrashedFilter);
    $scoutQuery = Model::search($search);
    if (filled($state = $trashedFilter?->getState()['value'])) {
        $state ? $scoutQuery->withTrashed() : $scoutQuery->onlyTrashed();
    }
    $ids = collect($scoutQuery->take(100)->keys())->map(fn ($r) => str_replace(Model.'::', '', $r));
    $query->whereIn('id', $ids)->orderBySequence($ids);
}
```

### 4.3 Dashboard

`Filament\Pages\Dashboard` (`src/Filament/Pages/Dashboard.php`):

```php
protected static ?int $navigationSort = 1;

getWidgets()               → hook 'getWidgets'            → getDefaultWidgets()
getDefaultWidgets()        → overview + charts + tables
getDefaultOverviewWidgets()→ hook 'getOverviewWidgets'    → [OrderStatsOverview]
getDefaultChartsWidgets()  → hook 'getChartWidgets'       → [OrderTotalsChart, OrdersSalesChart,
                                                             AverageOrderValueChart, NewVsReturningCustomersChart]
getDefaultTableWidgets()   → hook 'getTableWidgets'       → [PopularProductsTable, LatestOrdersTable]
getNavigationIcon()        → 'lunar::dashboard'
```

---

## 5. Widgets

### 5.1 Tổng quan

| Widget | Base | Nguồn dữ liệu | Polling | Cache |
|---|---|---|---|---|
| `OrderStatsOverview` | `StatsOverviewWidget` | `orders` (placed_at not null) | `60s` | không |
| `OrderTotalsChart` | `ApexChartWidget` | `orders` group theo tháng | `60s` | không |
| `OrdersSalesChart` | `ApexChartWidget` | `orders` group theo tháng | `60s` | không |
| `AverageOrderValueChart` | `ApexChartWidget` | `orders` group theo tháng × customer group | `60s` | không |
| `NewVsReturningCustomersChart` | `ApexChartWidget` | `orders` group theo tháng | `60s` | không |
| `PopularProductsTable` | `TableWidget` | `order_lines` (12 tháng) | `60s` | không |
| `LatestOrdersTable` | `TableWidget` | `orders` limit 10 | `60s` | không |
| `CustomerStatsOverviewWidget` | `StatsOverviewWidget` | `orders` của customer | không | không |
| `ProductOptionsWidget` | `StatsOverviewWidget` (custom view) | `product_options`, `product_option_values`, `product_variants`, `prices` | không (`isLazy = false`) | không |
| `VariantSwitcherTable` | `TableWidget` | `product_variants` | không | không |
| `CollectionTreeView` | `Widget` (custom view) | `collections` (nested set) | không (`isLazy = false`) | không |

### 5.2 OrderStatsOverview (138 dòng)

`getOrderQuery($from, $to)` = `Order::whereNotNull('placed_at')->whereBetween('placed_at', [$from, $to])`.

6 Stat, mỗi stat so sánh kỳ hiện tại vs kỳ trước:

| Stat | Label key | Current | Previous |
|---|---|---|---|
| `stat_one` | Orders today | today (startOfDay → now) | yesterday (subDay startOfDay → subDay) |
| `stat_two` | Orders past 7 days | subDays(7) → now | subDays(14) → subDays(7) |
| `stat_three` | Orders past 30 days | subDays(30) → now | subDays(60) → subDays(30) |
| `stat_four` | Sales today | như trên, `sum(sub_total)` | |
| `stat_five` | Sales past 7 days | | |
| `stat_six` | Sales past 30 days | | |

`getStatCount()`:
```php
$percentage = $previousCount ? round((($currentCount - $previousCount) / $previousCount) * 100)
                              : ($currentCount ? 100 : 0);
$trend = $percentage === 0 ? 'neutral' : ($percentage > 0 ? 'increase' : 'decrease');
```
Description = `__("...{$reference}.{$trend}", ['percentage' => abs($percentage), 'count' => number_format($previousCount)])`; icon = `lunar::trending-up` / `lunar::trending-down` / `''`; color = success/danger/gray.

`getStatTotal()`: giống nhưng dùng `sum(sub_total)` và `MAX(currency_code)`; `Price` được cast tự động từ model (accessor `sub_total`), `->formatted`.

### 5.3 OrderTotalsChart

- `chart.type = 'area'`, `dataLabels.enabled = false`, `toolbar.show = false`.
- 2 series: "This Period" và "Previous Period", data = `sub_total` theo 12 tháng gần nhất.
- `xaxis.categories` = **tháng của previousPeriod** (bug tiềm ẩn: label lấy từ previous period).
- `yaxis.title.text` = `"Turnover {currency}"`.
- `getTotalsForPeriod($from, $to)`: group theo `month`, `year`, `monthstamp`, `db_date('placed_at','%Y-%m')`; select `MAX(currency_code)`, `SUM(total/shipping_total/discount_total/sub_total/tax_total)`, `db_date(...,'%M','month')`, `db_date(...,'%Y','year')`, `db_date(...,'%Y%m','monthstamp')`.
- `CarbonPeriod::create($from, '1 month', $to)` để fill tháng thiếu với 0.

### 5.4 OrdersSalesChart

- 2 series: `Orders` (count) và `Revenue` (`sub_total` decimal).
- `xaxis.categories` = `db_date('placed_at', '%M %Y')`.
- Dual y-axis: `[{seriesName:'OrderCount', min:0, decimalsInFloat:0, title:'# Orders'}, {seriesName:'SalesRevenue', opposite:true, title:'Total Value'}]`.
- `chart.type = 'area'`, `stacked = false`.

### 5.5 AverageOrderValueChart

- Với mỗi `CustomerGroup` → 1 series `{name: group->name, data: [...]}`; key = `group->handle`.
- Nếu `group->default` → thêm "guest orders" (`whereNull('user_id')->whereNull('customer_id')`).
- Query chính: `whereHas('customer', fn ($r) => $r->whereHas('customerGroups', fn ($sr) => $sr->where("{$group->getTable()}.id", $group->id)))`.
- Select `ROUND(AVG(total),0)`, `ROUND(AVG(shipping_total),0)`, `ROUND(AVG(discount_total),0)`, `ROUND(AVG(sub_total),0)`, `ROUND(AVG(tax_total),0)`, `db_date('placed_at','%Y-%m','date')`; group by `date`.
- Data per month = `sub_total->decimal` (không phải `total` — dù tên widget là "Average Order Value").
- `chart.type = 'area'`.

### 5.6 NewVsReturningCustomersChart

- `SUM(CASE WHEN new_customer THEN 1 ELSE 0 END) as new_customer_count`, `SUM(CASE WHEN NOT new_customer THEN 1 ELSE 0 END) as returning_customer_count`, `COUNT(*) as total`.
- `chart.type = 'bar'`, `stacked = true`.
- 2 series: "New Customers", "Returning Customers".
- `yaxis.title.text = '# Customers'` (hard-code tiếng Anh).

### 5.7 PopularProductsTable

```php
OrderLine::query()->with(['currency'])
  ->whereHas('order', fn ($r) => $r->whereBetween('placed_at', [now()->subYear()->startOfDay(), now()->endOfDay()]))
  ->select(
      DB::RAW('MAX(id) as id'),
      DB::RAW('MAX(order_id) as order_id'),
      DB::RAW('COUNT(id) as quantity'),
      DB::RAW('SUM(sub_total) as sub_total'),
      DB::RAW('MAX(description) as description'),
      'identifier',
  )
  ->groupBy('identifier', 'purchasable_id')
  ->whereType('physical');
```
`columnSpan = 'full'`, `defaultSort('quantity','desc')`, `defaultKeySort(false)`.
Columns: `description`, `identifier`, `quantity`, `sub_total` (formatted).
Heading "Best sellers (last 12 months)", description "These figures are based on the number of times a product appears on an order, not the quantity ordered."

### 5.8 LatestOrdersTable

```php
Order::with(['currency'])->orderBy('placed_at','desc')->orderBy('created_at','desc')->limit(10)
```
Columns = `OrderResource::getTableColumns()`; `paginated(false)`, `searchable(false)`, heading "Latest orders", poll 60s, `columnSpan = 'full'`.

### 5.9 CustomerStatsOverviewWidget

Xem §3.9.

### 5.10 ProductOptionsWidget (499 dòng)

**Trạng thái:**
```php
public ?Model $record;
public array $variants = [];              // danh sách permutation
public array $configuredOptions = [];     // option đang cấu hình
public bool $configuringOptions = false;
protected static bool $isLazy = false;
protected string $view = 'lunarpanel::resources.product-resource.widgets.product-options';
```

**Shape của `configuredOptions[]`:**
```php
[
  'id' => ?int,
  'key' => "option_{id}",        // chỉ khi mapOption()
  'value' => string,             // tên option (translated)
  'position' => int,
  'readonly' => bool,            // true nếu option.shared
  'option_values' => [
    ['id' => ?int, 'value' => string, 'position' => int, 'enabled' => bool],
  ],
]
```

**Shape của `variants[]`** (từ `MapVariantsToProductOptions::map`):
```php
['key' => Str::random(), 'variant_id' => ?int, 'copied_id' => ?int,
 'sku' => ?string, 'price' => float, 'stock' => int, 'values' => [optionName => valueName]]
```

**Methods:**

| Method | Hành vi |
|---|---|
| `mount()` | `configureBaseOptions()` |
| `configureBaseOptions()` | `query()->get()` → map option + values (enabled = true cho value thuộc product); thêm `disabledSharedOptionValues` (value của shared option chưa dùng, enabled = false); sort values theo `position`; `mapVariantPermutations(fillMissing: false)` |
| `query()` | `record->productOptions()->with('values', fn ($q) => $q->whereHas('variants', fn ($r) => $r->whereIn(table.'.id', record->variants()->pluck('id'))))` |
| `cancelOptionConfiguring()` | set `configuringOptions = false`; `configureBaseOptions()` |
| `addRestrictedOption()` | append option mới rỗng với 1 value rỗng |
| `addOptionValue($path)` | append value rỗng nếu option không readonly |
| `removeOptionValue($index, $valueIndex)` | unset |
| `removeOption($index)` | forget + reindex |
| `updateValuePositions($optionKey, $rows)` | gán lại mảng values |
| `updateOptionPositions($rows)` | gán lại `configuredOptions` |
| `removeVariant($key)` | unset `variants[$key]` |
| `updateConfiguredOptions()` | **validate** `configuredOptions` array, `configuredOptions.*.value` required string, `configuredOptions.*.option_values.*.value` required string; loại option không có value enabled; `mapVariantPermutations()`; `configuringOptions = false` |
| `mapVariantPermutations($fillMissing = true)` | build `$optionValues = [optionName => [enabled value names]]`; `$variants` từ `record->variants->load(['basePrices.currency','basePrices.priceable','values.option'])` → `{id, sku, price: basePrices->first()?->price->decimal ?: 0, stock, values: {optionName: valueName}}`; gọi `MapVariantsToProductOptions::map($optionValues, $variants, $fillMissing)` |
| `getHasNewVariantsProperty()` | `collect($variants)->reject(fn ($v) => $v['variant_id'])->isNotEmpty()` |
| `storeConfiguredOptions()` (protected) | Với mỗi option: `new ProductOption(['shared' => false])` nếu chưa có id; nếu `!shared` → set `name[defaultLang]`, `label[defaultLang]`, `handle = Str::slug(value)`, save; nếu `shared` → `continue`; với mỗi value: `new ProductOptionValue(['product_option_id' => id])` hoặc find; set `name[defaultLang]`, `position`, save; ghi lại id vào `configuredOptions` |
| `mapOptionValuesToIds($values)` | map `[optionName => valueName]` → `[valueId]` |
| `getVariantLink($variantId)` | URL `ProductVariantResource::getUrl('edit', ['product' => record, 'record' => variantId])` |
| `mapOptionValue($value, $enabled = true)` | `{id, enabled, value, position}` |
| `mapOption($option, $values)` | `{id, key, value, position: pivot?->position ?: count+1, readonly: shared, option_values}` |

**Actions:**

`addSharedOptionAction()`:
- Options = `ProductOption::whereNotIn('id', configured ids)->shared()->get()`.
- Schema: `Shout('no_shared_components')` visible khi rỗng; `Select('product_option')` options `[id => translate('name')]`, visible khi có; `Toggle('preselect')` default true.
- Action: `ProductOption::with(['values'])->find(id)` → append `mapOption($option, $values->map(fn ($v) => mapOptionValue($v, preselect)))`.
- After: `ProductVariantOptionsUpdated::dispatch($record)`.

`saveVariantsAction()`:
1. `DB::beginTransaction()`.
2. `storeConfiguredOptions()`.
3. **Nếu `count($variants) === 0`**: giữ lại variant đầu tiên; `variant->values()->detach()`; xoá tất cả `productOptions()->exclusive()`; `productOptions()->shared()->detach()`; xoá mọi variant khác; `DB::commit()`; success notification; return.
4. Ngược lại, với mỗi `$variantData`:
   - `$variant = new ProductVariant(['product_id' => record->id])`; `$basePrice = null`.
   - Nếu có `variant_id` → `ProductVariant::find()`; `$basePrice = $variant->basePrices->first()`.
   - Nếu không có `variant_id` và không có `copied_id` → `copied_id = record->variants()->orderBy('id')->value('id')`.
   - Nếu có `copied_id` → `$copiedVariant->replicate()->save()`; `$basePrice = $copiedVariant->basePrices->first()->replicate()` với `priceable_id = $variant->id`.
   - `$variant->sku = $variantData['sku']`; `$variant->stock = $variantData['stock']`; save.
   - `$basePrice->price = (int) bcmul($variantData['price'], $basePrice->currency->factor)`; save.
   - `$variant->values()->sync(mapOptionValuesToIds($variantData['values']))`.
   - Ghi lại `variant_id`.
5. `record->productOptions()->sync([optionId => ['position' => position]])`.
6. Xoá mọi variant không nằm trong danh sách `variant_id`.
7. `DB::commit()`; success notification `productoption.widgets.product-options.notifications.save-variants.success.title`.
8. After: `ProductVariantOptionsUpdated::dispatch($record)`.

> **Rủi ro:** nếu `$basePrice` null (variant mới không có copied variant, hoặc variant cũ không có base price) → fatal error khi `$basePrice->price = ...`. Xem §25.

### 5.11 VariantSwitcherTable

- `getTableQuery()`: `ProductVariant::where('product_id', $this->record->id)`.
- `getTableFilters()`: với mỗi `ProductOptionValue` có variant trong danh sách → `SelectFilter::make($option->handle)->label($option->translate('name'))->options([valueId => translate('name')])->modifyQueryUsing(whereHas('values', where id = value))`.
- Columns: `sku` (searchable), `values` (join `translate('name')` bằng dấu phẩy).
- `getTableRecordUrlUsing()`: `ProductVariantResource::getUrl('edit', ['record' => $record])`.
- `getTableHeading()`: `''`.

### 5.12 CollectionTreeView

Xem §3.5.

---

## 6. Clusters

Chỉ có **1 cluster**: `Lunar\Admin\Filament\Clusters\Taxes` (`src/Filament/Clusters/Taxes.php`).

```php
class Taxes extends Cluster
{
    protected static ?int $navigationSort = 5;
    public static function getNavigationGroup(): ?string { return __('lunarpanel::global.sections.settings'); }
    public static function getNavigationLabel(): string  { return __('lunarpanel::tax.plural_label'); }
    public static function getClusterBreadcrumb(): ?string { return __('lunarpanel::tax.plural_label'); }
    public static function getNavigationIcon(): ?string  { return FilamentIcon::resolve('lunar::tax'); }
}
```

| Thuộc tính | Giá trị |
|---|---|
| Nhóm | Settings |
| Sort | 5 (sau các resource Settings sort 1) |
| Label | "Taxes" |
| Icon | `lunar::tax` (`lucide-landmark`) |
| Thành viên | `TaxClassResource`, `TaxRateResource`, `TaxZoneResource` (mỗi resource khai báo `protected static ?string $cluster = Taxes::class;`) |
| Access | Không có permission riêng ở cluster; mỗi resource có `settings:core` |

Discovery: `->discoverClusters(in: realpath(src/Filament/Clusters), for: 'Lunar\Admin\Filament\Clusters')`.

---

## 7. Relation managers

### 7.1 Danh sách đầy đủ

| Relation manager | Owner | Relationship | Read-only | Lazy | Mục đích |
|---|---|---|---|---|---|
| `Support\RelationManagers\ChannelRelationManager` | Product, Collection, Discount | `channels` | không | không | Bật/tắt + lịch channel (pivot `enabled`, `starts_at`, `ends_at`) |
| `Support\RelationManagers\CustomerGroupRelationManager` (thực chất ở `ProductResource\RelationManagers`) | Product, Collection, Discount | `customerGroups` | không | không | Pivot enabled/visible/purchasable + lịch |
| `Support\RelationManagers\MediaRelationManager` | Product, Brand, Collection | `media` | không | không | Upload/quản lý media theo collection |
| `Support\RelationManagers\PriceRelationManager` | Product (variant), ProductVariant | `prices` | không | mặc định | Price breaks (`min_quantity > 1`) |
| `ProductResource\RelationManagers\CustomerGroupPricingRelationManager` | Product (variant), ProductVariant | `prices` | không | không | Giá theo customer group (`min_quantity = 1`, `customer_group_id != null`) |
| `AttributeGroupResource\RelationManagers\AttributesRelationManager` | AttributeGroup | `attributes` | không | mặc định | CRUD attribute + configuration |
| `CustomerResource\RelationManagers\OrdersRelationManager` | Customer | `orders` | mặc định | mặc định | Danh sách đơn (chỉ xem) |
| `CustomerResource\RelationManagers\AddressRelationManager` | Customer | `addresses` | không | mặc định | CRUD địa chỉ |
| `CustomerResource\RelationManagers\UserRelationManager` | Customer | `users` | không | mặc định | Sửa email/password user |
| `DiscountResource\RelationManagers\CollectionLimitationRelationManager` | Discount | `collections` | không | không | Limitation/exclusion theo collection |
| `DiscountResource\RelationManagers\BrandLimitationRelationManager` | Discount | `brands` | không | không | Limitation/exclusion theo brand |
| `DiscountResource\RelationManagers\ProductLimitationRelationManager` | Discount | `discountables` | không | không | Limitation/exclusion theo product |
| `DiscountResource\RelationManagers\ProductVariantLimitationRelationManager` | Discount | `discountables` | không | không | Limitation/exclusion theo variant |
| `DiscountResource\RelationManagers\CustomerLimitationRelationManager` | Discount | `customers` | không | không | Giới hạn theo customer |
| `DiscountResource\RelationManagers\ProductRewardRelationManager` | Discount | `discountables` | không | không | Reward (BuyXGetY) |
| `DiscountResource\RelationManagers\ProductConditionRelationManager` | Discount | `discountables` | không | không | Condition theo product/variant |
| `DiscountResource\RelationManagers\CollectionConditionRelationManager` | Discount | `discountables` | không | không | Condition theo collection |
| `ProductOptionResource\RelationManagers\ValuesRelationManager` | ProductOption | `values` | không | mặc định | CRUD value (reorderable) |
| `TaxRateResource\RelationManagers\TaxRateAmountRelationManager` | TaxRate | `taxRateAmounts` | không | không | % thuế theo tax class |

### 7.2 Base class

`Support\RelationManagers\BaseRelationManager` (`src/Support/RelationManagers/BaseRelationManager.php`):

```php
#[On('refresh-relation-manager')]
class BaseRelationManager extends RelationManager
{
    use CallsHooks, ExtendsForms, ExtendsTables;

    protected function getForms(): array
    {
        $forms = parent::getForms();
        if (App::runningUnitTests() && ! in_array('form', $forms)) {
            $forms[] = 'form';   // để test assert được form
        }
        return $forms;
    }
}
```

### 7.3 ChannelRelationManager

- relationship `channels`; `isReadOnly() = false`; `isLazy = false`.
- Form inputs (`getFormInputs()`):
  - `enabled` Toggle, label `relationmanagers.channels.form.enabled.label`, `hint` (danger) = `...enabled.helper_text_false` khi false, `live()`, colSpan 2.
  - Grid(2): `starts_at` DateTimePicker (helper "Leave blank to be available from any date."), `ends_at` DateTimePicker (helper "Leave blank to be available indefinitely.").
- Table: description `relationmanagers.channels.table.description`, `paginated(false)`.
  - headerActions: `AttachAction` với record select + form inputs; `recordTitle` = name; `after` → `sync_with_search(ownerRecord)`; `preloadRecordSelect()`; label "Schedule another Channel".
  - Columns: `name`, `enabled` (IconColumn, color success/warning, icon check/x circle), `starts_at` (dateTime), `ends_at` (dateTime).
  - recordActions: `EditAction` after → `ModelChannelsUpdated::dispatch(ownerRecord)`.

### 7.4 CustomerGroupRelationManager

- relationship `customerGroups`; `isReadOnly() = false`; `isLazy = false`; `public ?string $description = null` (override description).
- `getPivotColumns()`: `getRelationship()->getPivotColumns()` **loại bỏ** `created_at`, `updated_at`, `deleted_at`, `ends_at`, `starts_at`.
- Form: `Toggle` cho mỗi pivot column (label `relationmanagers.customer_groups.form.{column}.label`) trong `Grid::make(count)` + `Grid(2)[starts_at, ends_at]`.
- Table: description = `$this->description ?: __('relationmanagers.customer_groups.table.description', ['type' => Str::lower(class_basename(owner))])`; `paginated(false)`.
  - headerActions: `AttachAction` với `$action->getRecordSelect()` + form inputs; `recordTitle` = name; `preloadRecordSelect()`; label "Attach Customer Group"; `after` → `ProductCustomerGroupsUpdated::dispatch(ownerRecord)`.
  - Columns: `name` (description "Default — governs guest access" khi `record->default`), IconColumn cho mỗi pivot (success/warning, check/x circle), `starts_at` (dateTime), `ends_at` (dateTime).
  - recordActions: `EditAction` after event.

> **Quirk:** `CustomerGroupRelationManager::make(['pivots' => ['enabled','visible']])` được dùng ở Collection/Discount nhưng **class không khai báo property `$pivots`** → tham số bị bỏ qua; pivot columns thực tế lấy từ relationship definition.

### 7.5 MediaRelationManager

- relationship `media`; `public string $mediaCollection = 'default'`; `isReadOnly() = false`; `isLazy = false`.
- Form:
  - `custom_properties.name` TextInput, label "Name", `maxLength(255)`.
  - `custom_properties.primary` Toggle, label "Primary", `inline(false)`.
  - `media` FileUpload, label "Image", colSpan 2, `hiddenOn('edit')`, `storeFiles(false)`, `imageEditor()`, `required()`, `imageEditorAspectRatios([null, '16:9', '4:3', '1:1'])`.
- Table:
  - heading = `ownerRecord->getMediaCollectionTitle($mediaCollection) ?? Str::ucfirst($mediaCollection)`.
  - description = `ownerRecord->getMediaCollectionDescription($mediaCollection) ?? ''`.
  - `modifyQueryUsing(where('collection_name', $collection)->orderBy('order_column'))`.
  - Columns: `image` (ImageColumn, state = URL `small` nếu conversion tồn tại, ngược lại `''`), `file_name` (limit 30), `custom_properties.name`, `custom_properties.primary` (IconColumn boolean).
  - headerActions: `CreateAction` label "Create Media", `using()`:
    ```php
    $owner->addMediaFromString($data['media']->get())
          ->usingFileName($data['media']->getClientOriginalName())
          ->withCustomProperties($data['custom_properties'] ?? [])
          ->preservingOriginal()
          ->toMediaCollection($this->mediaCollection);
    ```
    after → `ModelMediaUpdated::dispatch(ownerRecord)`.
  - recordActions: `EditAction` (`mutateDataUsing` merge `custom_properties` cũ + mới; after event), `DeleteAction`, `Action('view_open')` (icon `lucide-eye`, url `$record->getUrl()`, `openUrlInNewTab`).
  - toolbarActions: `BulkActionGroup[DeleteBulkAction]` after event.
  - `reorderable('order_column')`.

### 7.6 PriceRelationManager

- relationship `prices`; title = `relationmanagers.pricing.tab_name` ("Price Breaks"); heading = `relationmanagers.pricing.table.heading`.
- Form:
  - Group(3): `currency_id` (Select relationship, default `Currency::getDefault()?->id`, helper, required), `customer_group_id` (Select relationship, placeholder "All Customer Groups", helper), `min_quantity` (TextInput, numeric, `default(2)`, `minValue(2)`, `required`, custom rule unique theo `(currency_id, customer_group_id, min_quantity, priceable_type, priceable_id)` — fail message `relationmanagers.pricing.form.min_quantity.validation.unique`).
  - Group(2): `price` (numeric, required, helper "The purchase price, before discounts."), `compare_price` (numeric, helper "The original price or RRP...").
- Table:
  - `modifyQueryUsing(leftJoinSub(customerGroups, 'cg', on customer_group_id = cg.cg_id)->where(priceTable.min_quantity, '>', 1))`.
  - `defaultSort` → `orderBy('cg.name')->orderBy('min_quantity')`.
  - emptyStateHeading `...empty_state.label` ("No price breaks exist.").
  - Columns: `price` (formatted, sortable), `currency.code` (sortable), `min_quantity` (sortable), `customerGroup.name` (placeholder "All Customer Groups", sortable).
  - Filters: `currency` (relationship preload), `min_quantity` (options từ `Price::where(priceable...)`).
  - headerActions: `CreateAction` label "Add Price Break", `mutateDataUsing` → `price = (int)($price * factor)`; after → `ModelPricesUpdated::dispatch(ownerRecord)`.
  - recordActions: `EditAction` (`mutateRecordDataUsing` unwrap Price → decimal; `mutateDataUsing` × factor; after event), `DeleteAction` (after event).

### 7.7 CustomerGroupPricingRelationManager

- relationship `prices`; `isLazy = false`; title `relationmanagers.customer_group_pricing.title`; heading `...table.heading`.
- Form:
  - Group(2): `currency_id` (Select, default default currency, required, helper), `customer_group_id` (Select, required, helper, `unique(ignoreRecord:true, modifyRuleUsing: where min_quantity = 1, currency_id, priceable_type, priceable_id, customer_group_id (or whereNull))`).
  - Group(2): `price` (numeric, required, helper), `compare_price` (numeric, helper).
- Table:
  - `modifyQueryUsing(leftJoinSub(cg)->where(min_quantity, 1)->whereNotNull(customer_group_id))`.
  - `defaultSort` → `orderBy('cg.name')->orderBy('min_quantity')`.
  - emptyStateHeading/Description `...empty_state.label` / `...description`.
  - Columns: `price` (formatted, sortable), `currency.code` (sortable), `customerGroup.name` (sortable).
  - Filter: `currency` (relationship preload).
  - headerActions: `CreateAction` label "Add Customer Group Price", modalHeading "Create Customer Group Price", `mutateDataUsing` → `min_quantity = 1`, `price`/`compare_price` × factor; after → `ProductPricingUpdated::dispatch(ownerRecord)`.
  - recordActions: `EditAction` (unwrap/× factor; after event), `DeleteAction`.

### 7.8 AttributesRelationManager

Xem §3.2.

### 7.9 Customer relation managers

Xem §3.9.

### 7.10 Discount relation managers

Xem §3.10 và bảng chi tiết dưới đây.

| RM | relationship | modifyQueryUsing | Create/Attach form | Columns |
|---|---|---|---|---|
| `CollectionLimitation` | `collections` | `whereIn(collection_discount.type, ['limitation','exclusion'])`, `with(['group','ancestors'])` | `AttachAction` + `Select('type')` options limitation/exclusion, default limitation; recordTitle = path label; `recordSelectOptionsQuery(with group+ancestors)`; `recordSelectSearchColumns(['attribute_data->name'])`; preload | `attribute_data.name` (description = path), `pivot.type` |
| `BrandLimitation` | `brands` | — | `AttachAction` + `Select('type')`; `recordSelectSearchColumns(['name'])`; preload | `name`, `pivot.type` |
| `ProductLimitation` | `discountables` | `whereIn(type, ['limitation','exclusion'])->whereDiscountableType(Product::morphName())->whereHas('discountable')` | `CreateAction` + `MorphToSelect('discountable')` type Product (searchable, `get_search_builder`) → `mutateDataUsing` type = limitation | `discountable.thumbnail` (SpatieMediaLibraryImageColumn), `discountable.attribute_data.name` (attr name) |
| `ProductVariantLimitation` | `discountables` | `whereIn(type, ['limitation','exclusion'])->whereDiscountableType(ProductVariant::morphName())->whereHas('discountable')` | `CreateAction` + `MorphToSelect` type ProductVariant (`titleAttribute('sku')`, `searchColumns(['sku'])`, search qua product name) → type = limitation | `discountable` (`getDescription()`), `discountable.sku`, `discountable.values` (join translate name) |
| `CustomerLimitation` | `customers` | — | `AttachAction` recordTitle `full_name`, `preloadRecordSelect()`, `recordSelectOptionsQuery` custom search trên `first_name`/`last_name`/`company_name` | `full_name` |
| `ProductReward` | `discountables` | `whereIn(type, ['reward'])->whereIn(discountable_type, [Product, ProductVariant, Collection])->whereHas('discountable')` | `CreateAction` + `MorphToSelect` 3 types → type = reward | `discountable_id` (ThumbnailImageColumn), `discountable.id` (name; variant → "product - sku"), `discountable_type` (morphName → Title Case) |
| `ProductCondition` | `discountables` | `whereIn(type, ['condition'])->whereIn(discountable_type, [Product, ProductVariant])->whereHas('discountable')` | `CreateAction` + `MorphToSelect` 2 types → type = condition | `discountable_id` (ThumbnailImageColumn), `discountable.id` (name), `discountable_type` |
| `CollectionCondition` | `discountables` | `where('type','condition')->where('discountable_type', Collection::morphName())->whereHas('discountable')->with(discountable morphWith ['group','ancestors'])` | `CreateAction` + `Select('discountable_id')` search qua `getCollectionSearchResults` + `Hidden('discountable_type')->default(Collection::morphName())` → type = condition | `discountable.id` (attr name, description = path) |

Tất cả: `isLazy = false`, `isReadOnly() = false`, `paginated(false)`, recordActions `DeleteAction` (hoặc `DetachAction` cho pivot), toolbarActions `DeleteBulkAction`/`DetachBulkAction`.

### 7.11 ValuesRelationManager, TaxRateAmountRelationManager

Xem §3.13, §3.20.

### 7.12 `ManageMediasRelatedRecords` — trang media động

`Support\Resources\Pages\ManageMediasRelatedRecords`:

```php
protected static string $relationship = 'media';

public function getRelationManagers(): array
{
    $mediaCollections = $this->getOwnerRecord()->getRegisteredMediaCollections();
    $relationManagers = [];
    foreach ($mediaCollections as $mediaCollection) {
        $relationManagers[] = MediaRelationManager::make(['mediaCollection' => $mediaCollection->name]);
    }
    return [RelationGroup::make('Media', $relationManagers)];
}
```

→ Mỗi media collection đã đăng ký trên model trở thành **một RelationManager riêng** (tab riêng) trong trang Media. Dùng cho Product, Brand, Collection.

### 7.13 `ManageUrlsRelatedRecords`

`Support\Resources\Pages\ManageUrlsRelatedRecords`:

- relationship `urls`; `$model` (contract) khai báo ở subclass.
- Form:
  - `default` Toggle, label "Default", colSpan 2.
  - Group(2): `slug` (TextInput, required, `dehydrateStateUsing(Str::slug)`, `unique(ignoreRecord:true, modifyRuleUsing: where element_type = ModelManifest::get($model) AND language_id = $get('language_id'))`, `maxLength(255)`), `language_id` (Select relationship `language`/`name`, required, reactive).
- Table: `modifyQueryUsing(orderBy('language_id')->orderBy('default','desc'))`; columns `slug`, `language.name`, `default` (IconColumn boolean); filter `language_id` (relationship).
- Actions: `CreateAction`/`EditAction`/`DeleteAction`/`DeleteBulkAction` — tất cả `after` → `ModelUrlsUpdated::dispatch(ownerRecord)`.

---

## 8. Custom form components

### 8.1 `Support\Forms\AttributeData` — trung tâm của attribute_data

**Map field type core → field type panel** (`AttributeData.php:33-43`):

| Core `Lunar\FieldTypes\*` | Panel `Lunar\Admin\Support\FieldTypes\*` |
|---|---|
| `Dropdown` | `Dropdown` |
| `ListField` | `ListField` |
| `Text` | `TextField` |
| `TranslatedText` | `TranslatedText` |
| `Toggle` | `Toggle` |
| `YouTube` | `YouTube` |
| `Vimeo` | `Vimeo` |
| `Number` | `Number` |
| `File` | `File` |

**API:**

| Method | Mô tả |
|---|---|
| `getFilamentComponent(Attribute $attribute): Component` | Resolve field type (fallback `TextField`), gọi `$fieldType::getFilamentComponent($attribute)`, rồi gắn: `label($attribute->translate('name'))`, `formatStateUsing(...)`, `mutateStateForValidationUsing(unwrapFieldValue)`, `mutateDehydratedStateUsing(...)`, `required($attribute->required)`, `default(canHaveDefaultValue ? default_value : null)` |
| `canHaveDefaultValue(?string $type)` | delegate |
| `getDefaultValueValidationRules(?string $type, array $config)` | delegate |
| `registerFieldType(string $core, string $panel)` | **extension point**: đăng ký field type mới |
| `getFieldTypes(): Collection` | danh sách class core |
| `mutateConfigurationForForm(?string $type, array $config)` | delegate |
| `getConfigurationFields(?string $type)` | delegate |
| `synthesizeLivewireProperties()` | gọi `$fieldType::synthesize()` cho mọi field type → đăng ký Livewire property synthesizer |
| `unwrapFieldValue($value)` (protected) | đệ quy: `FieldType` → `getValue()`; `Arrayable` → `toArray()`; array → map đệ quy |
| `normalizeTranslatedTextValue($value)` (protected) | Trả array `[langCode => string]` cho **mọi** Language (orderBy default desc), fill `''`; nếu value scalar → gán vào default language |
| `normalizeTranslatedTextValueForStorage($value)` (protected) | Nếu item là array (Tiptap JSON) → `(new Editor)->setContent($item)->getHTML()`; ngược lại `$item ?? ''` |

**Cơ chế `formatStateUsing`:**
```php
$value = unwrapFieldValue($state);
if ($value === null) {
    $value = filled($attribute->default_value) && $fieldType::canHaveDefaultValue()
        ? $attribute->default_value
        : unwrapFieldValue((new $attribute->type)->getValue());
}
if ($attribute->type === TranslatedText::class) return normalizeTranslatedTextValue($value);
return is_string($value) && blank($value) ? null : $value;
```

**Cơ chế `mutateDehydratedStateUsing`:**
```php
if ($state instanceof FieldType) return $state;
if ($attribute->type === TranslatedText::class) $state = normalizeTranslatedTextValueForStorage($state);
$instance = new $attribute->type;
if (! blank($state)) $instance->setValue($state);
return $instance;
```
→ `attribute_data` luôn được lưu dưới dạng **map handle → FieldType instance**, đúng như `HasAttributes` mong đợi.

### 8.2 `Support\Forms\Components\Attributes` — component nhóm attribute

```php
class Attributes extends Group
{
    public ?string $modelClassOverride = null;
    protected string|Closure $attributeDataField = 'attribute_data';
}
```

| Method | Hành vi |
|---|---|
| `attributeDataField(string\|Closure)` | Set tên field; nếu chưa có relationship → `statePath($field)` |
| `using(string $modelClass)` | Set override + `key('attributeData'.class_basename($modelClass))` |
| `loadStateFromRelationships(bool $hydrateAll = false)` | Gọi parent; unwrap `FieldType` scalar/blank → null |
| `hydrateState(...)` | Nếu `$hydratedDefaultState === null` → `unwrapFieldTypeState()` rồi parent |
| `hydrateStatePartially(...)` | `unwrapFieldTypeState()` rồi parent |
| `unwrapFieldTypeState()` (protected) | Map `FieldType → getValue()` toàn bộ raw state |
| `setUp()` (protected) | `key('attributeData')`, `statePath('attribute_data')`; nếu chưa có child components → `schema(closure)` |

**Schema closure** (`:111-173`):
1. `$modelClass = $this->modelClassOverride ?: $livewire::getResource()::getModel()`.
2. `$morphMap = $modelClass::morphName()`.
3. `$attributeQuery = Attribute::where('attribute_type', $morphMap)`.
4. Nếu `$morphMap == Product::morphName()`:
   - `$productTypeId = $record?->product_type_id ?: ProductType::first()->id`.
   - Nếu có → `$attributeQuery = ProductType::find($productTypeId)->productAttributes()`.
5. Nếu `$morphMap == ProductVariant::morphName()`:
   - Nếu `$record::class === Product::modelClass()` → `$productTypeId = $record?->product_type_id`.
   - Ngược lại → `$record?->product?->product_type_id`.
   - Fallback `ProductType::first()->id`.
   - Nếu có → `$attributeQuery = ProductType::find($productTypeId)->variantAttributes()`.
6. `$attributes = $attributeQuery->orderBy('position')->get()`.
7. `$groups = AttributeGroup::where('attributable_type', $morphMap)->orderBy('position')->get()` map `{model, fields: attributes->groupBy('attribute_group_id')->get(group->id, [])}`, filter group không rỗng.
8. Mỗi group → `Section::make($group->model->translate('name'))->schema([AttributeData::getFilamentComponent($field), ...])`.

**Validation mutation:**
```php
$this->mutateStateForValidationUsing(function ($state) {
    foreach ($state as $k => $v) if ($v instanceof FieldType) $state[$k] = $v->getValue();
    return $state;
});
```

**Relationship data:**
```php
$this->mutateRelationshipDataBeforeSaveUsing(fn (Attributes $c, array $data) => [$c->getAttributeDataField() => $data]);
$this->mutateRelationshipDataBeforeFillUsing(fn (Attributes $c, array $data) => /* unwrap FieldType */);
```

### 8.3 `Support\Forms\Components\AttributeSelector`

`extends CheckboxList`, view `lunarpanel::forms.components.attribute-selector`.

| Method | Hành vi |
|---|---|
| `withType($type)` | Set `attributableType` |
| `setUp()` | `loadStateFromRelationships()` |
| `relationship($name, $titleAttribute = 'name', $modifyQueryUsing = null)` | Override: query mặc định `Attribute::where('attribute_type', $attributableType)`; `saveRelationshipsUsing`: giữ attribute **khác type** hiện có, merge state mới, `sync()` |
| `getAttributeGroups()` | `AttributeGroup::whereAttributableType($type)->orderBy('position')->get()`; nếu parent là `ProductType` → dùng `Product::morphName()` |
| `getSelectedAttributes($groupId)` | `Attribute::where('attribute_group_id', $groupId)->whereIn('id', $this->getState())->get()` |
| `getAttributes($groupId)` | `Attribute::where('attribute_group_id', $groupId)->orderBy('position')->get()` |
| `getInValidationRuleValues()` | **`null`** — tắt rule `in` vì nhiều `AttributeSelector` chia sẻ cùng state path |

### 8.4 `Support\Forms\Components\PermissionSelector`

`extends Field`, view `lunarpanel::forms.components.permission-selector`.

| Thuộc tính/Method | Mô tả |
|---|---|
| `public Closure $authorize` | Closure trả record cần phân quyền |
| `public string $rolesField = 'roles'` | Tên field chứa roles |
| `setUp()` | `authorize(fn () => $this->getRecord())`, `columnSpanFull()`, `hiddenLabel()`, `afterStateHydrated` → `getPermissionState()`, `saveRelationshipsUsing(...)`, `dehydrated(false)` |
| `saveRelationshipsUsing` | Thu thập permission từ các role (trừ role admin); nếu user có role admin → `$filtered = []`; ngược lại `$filtered` = flatMap group permissions: nếu group !== false thì lấy children có state true; nếu group === true thì prepend group handle; gọi `$component->getAuthorizeRecord()?->syncPermissions($filtered)` |
| `getPermissionState(): array` | Xây state 3 giá trị: `true` (direct permission), `false` (không có), `null` (kế thừa từ role). Logic phức tạp — xem `:94-178`. Điểm chính: nếu state đã được update (`$isUpdated`) thì reconcile group ↔ children; nếu chưa thì derive từ `getDirectPermissions()` và permissions của roles |
| `getGroupedPermissions()` | `LunarAccessControl::getGroupedPermissions()` |
| `authorize(Closure)` | Set closure |
| `getAuthorizeRecord(): ?Authenticatable` | Evaluate closure; nếu record không dùng trait `HasRoles` → `throw new Exception('Not implemented \Spatie\Permission\Traits\HasRoles')` |
| `roles(string $field)` | Đổi tên field roles |
| `getRolesState(): array` | State của field roles |
| `getPermissionRoles(): array` | `[permissionName => [roleHandle => roleLabel]]` cho các role đang chọn (trừ admin) — dùng để render tooltip "included in roles" |

### 8.5 `Support\Forms\Components\Tags`

`extends TagsInput`.

```php
setUp():
  loadStateFromRelationshipsUsing: state = record->tags->pluck('value')->map(Str::upper)
  saveRelationshipsUsing: syncTags($record, $state)
  dehydrated(false)
```

`syncTags(?Model $record, array $state)`:
1. `Str::upper` toàn bộ state (vì `Tag::value` có mutator uppercase nhưng cần match case-sensitive collation).
2. DB transaction:
   - `$databaseTags = Tag::whereIn('value', $state)->get()`.
   - `$newTags` = state values chưa có trong DB.
   - `$currentTags = $record->tags()->pluck('value')`.
   - `$addedTags = state - current`; `$removedTags = current - state`.
   - `$record->tags()->sync($databaseTags)`.
   - Với mỗi `$newTags` → `$record->tags()->create(['value' => $tag])`.
   - Nếu có added/removed → `activity()->causedBy(Filament::auth()->user())->performedOn($record)->event('tags-update')->withProperties(['added' => ..., 'removed' => ...])->log('tags-update')`.

### 8.6 `Support\Forms\Components\TextInputSelectAffix`

`extends TextInput`, view `lunarpanel::forms.components.text-input-select-affix`.

Mục đích: input số + select đơn vị gắn kèm (suffix/prefix).

| Method | Mô tả |
|---|---|
| `select(Closure\|Select $closure)` | Set select component |
| `position(string $position = 'suffix')` | `suffix` / `prefix` |
| `hasSelect(): bool` | |
| `dehydrateValidationAttributes(array &$attributes)` | Đăng ký validation attribute cho cả input và select |
| `dehydrateValidationRules(array &$rules)` | Đăng ký rule cho cả hai state path |
| `hydrateState(...)` | Hydrate cả select |
| `getPosition(): string` | |
| `getSelectComponent(): Schema` | Evaluate closure; throw `RuntimeException('Passed component must be of type Select')` nếu không phải `Select`; ẩn label, strip border/shadow bằng inline style; tạo `Schema::make($livewire)->statePath(dirname(statePath))->components([$select])` |

### 8.7 `Support\Forms\Components\TranslatedText`

`extends TextInput`, view `lunarpanel::forms.components.translated-text`.

| Thuộc tính | Mặc định | Ý nghĩa |
|---|---|---|
| `bool $expanded` | `false` | Mở rộng tất cả locale |
| `bool $optionRichtext` | `false` | Dùng `RichEditor` thay `TextInput` |
| `?array $richtextToolbarButtons` | `null` | |
| `array $richtextDisableToolbarButtons` | `[]` | |
| `bool $richtextDisableAllToolbarButtons` | `false` | |
| `richtextFileAttachments*` | | disk/directory/visibility/url/save closures |
| `Language $defaultLanguage`, `Collection $components`, `Collection $languages` | | |

`setUp()`: `languages = Language::orderBy('default','desc')->get()`; `default(fn ($c) => $c->getLanguageDefaults())`.

`prepareChildComponents()`: với mỗi language → `TranslatedRichEditor` (nếu richtext) hoặc `TranslatedTextInput`, `statePath($langCode)`.

`prepareTranslateLocaleComponent(Component $c, string $locale)`: clone, set name, statePath, `required($this->isRequired && $locale == defaultLanguage->code)` → **chỉ locale mặc định được required**.

`getComponentByLanguage(Language $language): Schema` → Schema chỉ chứa component của locale đó.

`getDefaultLanguage()`: `languages->first(fn ($l) => $l->default)`.
`getMoreLanguages()`: `languages->filter(fn ($l) => ! $l->default)`.
`getLanguageDefaults()`: `[langCode => '']`.

**View** (`resources/views/forms/components/translated-text.blade.php`): render default language input + nút toggle (icon `lunar::languages`, label "Locales") để hiện các locale khác; mỗi locale có badge code (uppercase).

### 8.8 `TranslatedTextInput`, `TranslatedRichEditor`

- `TranslatedTextInput extends TextInput` → `hiddenLabel()`.
- `TranslatedRichEditor extends RichEditor` → `hiddenLabel()`.

### 8.9 `MediaSelect`

`extends Select`, view `lunarpanel::forms.components.media-select`. `setUp()` chỉ gọi parent — hiện **không được dùng** ở đâu trong package (dead code / dành cho extension).

### 8.10 `YouTube`, `Vimeo`

`extends TextInput`, view `lunarpanel::forms.components.youtube` / `.vimeo`. Chỉ render preview video.

### 8.11 FieldTypes (9) — chi tiết

#### `BaseFieldType`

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

#### `TextField`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `TextSynth` |
| `canHaveDefaultValue` | `true` |
| Configuration fields | `Toggle('richtext')` label "Rich Text" |
| Component | Nếu `configuration.richtext` → `RichEditor`; ngược lại `TextInput`. Cả hai: `rules($attribute->validation_rules)` nếu có, `required($attribute->required)`, `helperText(translate('description'))` |

#### `TranslatedText`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `TranslatedTextSynth` |
| `canHaveDefaultValue` | `true` |
| Configuration | kế thừa `TextField::getConfigurationFields()` (`richtext`) |
| Component | `TranslatedText::make(handle)->optionRichtext((bool) config('richtext'))->rules(...)->required(...)->helperText(...)` |

#### `Number`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `NumberSynth` |
| `canHaveDefaultValue` | `true` |
| Default value rules | `['numeric']` |
| Configuration | `Grid(2)[TextInput('min'), TextInput('max')]` |
| Component | `TextInput->numeric()`, `minValue((int) config('min'))` nếu truthy, `maxValue((int) config('max'))` nếu truthy |

#### `Toggle`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `ToggleSynth` |
| `canHaveDefaultValue` | `false` |
| Component | `Toggle->helperText(...)->default(false)->rule('boolean')->required(...)` |

#### `Dropdown`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `DropdownSynth` |
| `canHaveDefaultValue` | `true` |
| Default value rules | `[Rule::in(array_values($lookups))]` |
| `mutateConfigurationForForm` | Normalize `lookups` (array hoặc map) → `[label => value]` |
| Configuration | `KeyValue('lookups')` keyLabel "Label", valueLabel "Value"; `afterStateHydrated` normalize; `mutateDehydratedStateUsing` → `[{label, value}]` |
| Component | `Select->options(collect(config('lookups'))->mapWithKeys(fn ($l) => [$l['value'] => $l['label'] ?? $l['value']]))` |

#### `ListField`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `ListSynth` |
| Component | `KeyValue->reorderable()->dehydrateStateUsing(fn ($s) => $s)` |

#### `File`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `FileSynth` |
| Configuration | `TagsInput('file_types')` (suggestions: `image/*`, `image/jpeg`, `image/png`, `image/gif`, `audio/*`, `audio/mpeg`, `audio/aac`, `audio/wav`, `video/*`, `video/mp4`, `video/mpeg`, `application/msword`, `...wordprocessingml.document`, `application/rtf`, `application/pdf`), `Toggle('multiple')`, `TextInput('min_files')`, `TextInput('max_files')`, `Select('disk')` (từ `config('filesystems.disks')`), `TextInput('directory')` |
| Component | `FileUpload` + `acceptedFileTypes`/`multiple`/`minFiles`/`maxFiles`/`disk`/`directory` theo config |

#### `YouTube`, `Vimeo`

| Aspect | Giá trị |
|---|---|
| Synthesizer | `YouTubeSynth` / `VimeoSynth` |
| Component | `YouTubeInput`/`VimeoInput` + `live(debounce: 200)` + `helperText(translate('description') ?? __('lunarpanel::components.forms.youtube.helperText'))` |

### 8.12 Synthesizers (10) — Livewire property binding

| Synthesizer | `$key` | `$targetClass` | Ghi chú |
|---|---|---|---|
| `AbstractFieldSynth` | `lunar_field` | `Lunar\Base\FieldType` | Base: `dehydrate → [getValue(), []]`; `hydrate → new targetClass + setValue`; `get`/`set` property |
| `TextSynth` | `lunar_text_field` | `Lunar\FieldTypes\Text` | |
| `NumberSynth` | `lunar_number_field` | `Number` | |
| `ToggleSynth` | `lunar_toggle_field` | `Toggle` | override dehydrate/hydrate/get/set |
| `DropdownSynth` | `lunar_dropdown_field` | `Dropdown` | |
| `ListSynth` | `lunar_list_field` | `ListField` | `get` → `(array) getValue()`; `set` → gán key; `unset` → xoá key |
| `FileSynth` | `lunar_file_field` | `File` | `hydrate` → `Arr::wrap($value)`; `set` → `collect(getValue())->put($key,$value)` |
| `TranslatedTextSynth` | `lunar_translatedtext_field` | `TranslatedText` | `dehydrate` → `[langCode => value]` cho mọi Language; `hydrate` → `collect($value)`; `set` → nếu array → `(new Editor)->setContent($value)->getHTML()`; wrap `Text` |
| `YouTubeSynth` | `lunar_youtube_field` | `YouTube` | |
| `VimeoSynth` | `lunar_vimeo_field` | `Vimeo` | |
| `PriceSynth` | `lunar_price` | `Lunar\DataTypes\Price` | `dehydrate → [{value, currency: code, unitQty}, []]`; `hydrate → new Price(value, Currency::where('code')->first(), unitQty)` |

Đăng ký: `LunarPanelProvider::registerLunarSynthesizer()` → `AttributeData::synthesizeLivewireProperties()` (9 field synth) + `Livewire::propertySynthesizer(PriceSynth::class)`.

### 8.13 Cách `attribute_data` được đọc/ghi — tóm tắt

**Đọc (hydrate):**
1. Model cast `attribute_data` → `array<handle, FieldType>` (core `HasAttributes`).
2. `Attributes::hydrateState()` → `unwrapFieldTypeState()` biến thành `array<handle, rawValue>`.
3. `AttributeData::getFilamentComponent()` `formatStateUsing` → unwrap tiếp (nested FieldType), fallback default value, normalize TranslatedText thành `[lang => string]`.
4. `TranslatedText` component tách thành input riêng cho từng locale.

**Ghi (dehydrate):**
1. Mỗi field component dehydrate → raw value (`string`, `int`, `bool`, `array`).
2. `AttributeData` `mutateDehydratedStateUsing` → wrap lại `new $attribute->type` + `setValue()`; TranslatedText → normalize → wrap.
3. `Attributes::mutateRelationshipDataBeforeSaveUsing` → `['attribute_data' => $data]`.
4. Model `HasAttributes` setter lưu vào cột JSON.

---

## 9. Custom table columns & components

### 9.1 `TranslatedTextColumn`

`src/Support/Tables/Columns/TranslatedTextColumn.php` — `extends TextColumn`.

| Method | Hành vi |
|---|---|
| `setUp()` | `state(fn (Model $record) => $record->translate($name))` — dùng `translate()` của core (attribute_data hoặc cột) |
| `attributeData()` | Set `attributeData = true`; `fieldHydrated = Str::replace('attribute_data.', '', getName())`; `state(fn ($record) => $record->translateAttribute($fieldHydrated))` |
| `limitedTooltip()` | Gắn tooltip khi `strlen($state) > getCharacterLimit()`; dùng `translateAttribute` nếu `attributeData`, ngược lại `translate` |
| `fieldHydrated(string)` | Set tên field |
| `getFieldHydrated()`, `getAttributeData()` | Accessors |

Dùng ở: Product name, AttributeGroup name, Attribute name, ProductOption name/label, Collection name, Brand collection name, ProductType? (không).

### 9.2 `ThumbnailImageColumn`

`extends ImageColumn`.

```php
public function getImageUrl(?string $state = null, ?Model $relatedRecord = null): ?string
{
    if ($this->resolveThumbnailUrlUsing) return $this->evaluate($this->resolveThumbnailUrlUsing);
    return $this->getRecord()?->getThumbnailImage();
}
public function resolveThumbnailUrlUsing(Closure $callback): self
```

Dùng ở: `ProductConditionRelationManager`, `ProductRewardRelationManager` (thumbnail của `discountable`).

### 9.3 `Support\Tables\Components\KeyValue`

`extends Column`, view `lunarpanel::tables.components.key-value`.

View render bảng 2 cột key/value; label được dịch qua `lunarpanel::order.infolist.{key}.label` nếu tồn tại, ngược lại hiển thị key; fallback placeholder.

Dùng ở: `OrderItemsTable` cho `price_breakdowns`.

### 9.4 Các column "đặc biệt" không phải custom class

| Column | Nơi dùng | Cấu hình |
|---|---|---|
| `SpatieMediaLibraryImageColumn` | Product thumbnail, Brand thumbnail, Collection products thumbnail, Discount product limitation | `collection(config('lunar.media.collection'))`, `conversion('small')`, `limit(1)`, `square()`, `label('')` |
| `BadgeableColumn` (awcodes) | Channel name, Currency name, CustomerGroup name, Language name, TaxClass name, TaxZone name | `separator('')`, `suffixBadges([Badge::make('default')->label(...)->color('gray')->visible(fn ($record) => $record->default)])` |
| `IconColumn` boolean | Channel `enabled`, Currency `enabled`/`sync_prices`, TaxZone `active`, Media `custom_properties.primary`, URL `default` | |
| `BooleanColumn` | ProductOption `shared` | |
| `ToggleColumn` | Variant media `primary` | `beforeStateUpdated` clear primary các media khác |
| `TextColumn` + `->badge()` | Product status, Order status, Order new_customer, Order tags, Customer customerGroups, Discount status, Staff admin | |

---

## 10. Infolists

### 10.1 Custom infolist components

| Component | Base | View | Mục đích |
|---|---|---|---|
| `Support\Infolists\Components\Livewire` | `Entry` | `lunarpanel::infolists.components.livewire` | Nhúng 1 Livewire component: `content(string $livewireComponent)`, `getContent()` = `ComponentRegistry::getName()`, view `@livewire($getContent(), ['record' => $getRecord()], key('lunar_livewire_'.$name))` |
| `Support\Infolists\Components\Tags` | `TextEntry` | — | `badge()`; `getState()` override → `record->tags->pluck('value')->map(Str::upper)` |
| `Support\Infolists\Components\Timeline` | `Entry` | `lunarpanel::infolists.components.timeline` | `columnSpanFull()`; view render heading + `@livewire('lunar.admin.livewire.components.activity-log-feed', ['subject' => $getRecord()])` |
| `Support\Infolists\Components\Transaction` | `Entry` | `lunarpanel::infolists.components.transaction` | Render card giao dịch; `renderPaymentIcons()` echo `resources/icons/payment_icons.svg` |

**Transaction view chi tiết** (`resources/views/infolists/components/transaction.blade.php`):
- Border color theo type: refund orange, intent sky, capture green, default gray; `!success` → red border + red bg.
- Header: `driver // reference`.
- Body: `status`, SVG icon theo `strtolower($transaction->card_type)` (dùng `<use xlink:href="#{card_type}">` từ payment_icons.svg), `**** **** **** {last_four}`, amount (refund có prefix `-`).
- Footer: `created_at->format('jS F Y h:ia')` + badges từ `$transaction->paymentChecks()` (`{label}: {message}`, icon check/x, color Sky/gray).
- Notes (nếu có) với icon chat bubble.
- Bottom bar: label theo type (`order.transactions.{type}`) hoặc "Failed" nếu `!success`.

### 10.2 Order view (`ManageOrder`) — cấu trúc đầy đủ

```
Group (columns 3)
├── Group (columnSpan lg 2)
│   ├── Group key="shouts"
│   │   ├── Shout('requires_capture')  type danger, content "This order still requires payment to be captured.", visible = requiresCapture
│   │   └── Shout('partially_refunded') key "partially_refunded_notice"
│   │        icon = lunar::exclamation-circle (khi refunded), color = info (partial-refund) / danger (refunded)
│   │        content = "This order has been partially refunded." / "This order has been refunded."
│   │        visible = paymentStatus in [partial-refund, refunded]
│   ├── getShippingInfolist()          → Section + RepeatableEntry(shippingLines)
│   ├── getOrderLinesTable()           → Livewire('lines') → OrderItemsTable
│   ├── getOrderTotalsInfolist()       → Section + Grid(2)
│   ├── getTransactionsInfolist()      → Section('transactions') + RepeatableEntry
│   └── getTimelineInfolist()          → Grid + Timeline
└── Group (columnSpan lg 1)
    ├── getCustomerEntry()             → TextEntry('customer') + suffixAction "view customer"
    ├── getOrderSummaryInfolist()      → Section compact inlineLabel
    ├── getShippingAddressInfolist()   → Section statePath shippingAddress
    ├── getBillingAddressInfoList()    → Section statePath billingAddress
    ├── getTagsSection()               → Section('tags') + Tags entry + edit action
    └── getAdditionalInfoSection()     → Section('additional_info') statePath meta
```

**Order summary entries** (`DisplaysOrderSummary`):

| Entry | Label | Chi tiết |
|---|---|---|
| `new_customer` | New / Returning | `formatStateUsing` → "New Customer" / "Returning Customer"; alignEnd |
| `status` | Status | `OrderStatus::getLabel`, color, badge, alignEnd |
| `reference` | Reference | alignEnd, icon clipboard (after), copyable |
| `customer_reference` | Customer Reference | như trên |
| `channel.name` | Channel | alignEnd |
| `created_at` | Date Created | `dateTime('Y-m-d h:i a')`, alignEnd, `visible` khi `!placed_at` |
| `placed_at` | Date Placed | `dateTime('Y-m-d h:i a')`, alignEnd, placeholder `'-'` |

**Addresses** (`DisplaysOrderAddresses`):

| Entry | Chi tiết |
|---|---|
| `billing_matches_shipping` | TextEntry "Same as shipping address" khi billing == shipping (so sánh mọi attribute trừ `id, created_at, updated_at, order_id, type, meta, shipping_option`) |
| `{type}_address` | TextEntry `listWithLineBreaks` gồm `company_name, tax_identifier, fullName, line_one, line_two, line_three, city, state, postcode, country.name`; filter: giữ nếu filled hoặc thuộc `[fullName, line_one, postcode, country.name]`; nếu không có address → "No address set" |
| `{type}_phone` | icon phone, `tel:` link, color Sky, iconColor Green, fallback `'-'` |
| `{type}_email` | icon envelope, `mailto:` link, color Sky, iconColor Amber, fallback `'-'` |

**Totals** (`DisplaysOrderTotals`):

| Entry | Label | Chi tiết |
|---|---|---|
| `shippingAddress.delivery_instructions` | Delivery Instructions | hidden khi blank |
| `notes` | Notes | placeholder "No notes on this order" |
| `sub_total` | Sub Total | inlineLabel, alignEnd, formatted |
| `discount_total` | Discount Total | |
| `shipping_breakdown.*` | tên item | Group statePath `shipping_breakdown`, mỗi item 1 TextEntry label = `item->name`, state = `item->price->formatted` |
| `tax_breakdown.*` | `amount->description` | Group statePath `tax_breakdown`, state = `amount->price->formatted` |
| `total` | **Total** (bold HTML) | weight Bold |
| `paid` | Paid | `sum(transactions where type=capture and success)` → `(new Price($paid, $currency))->formatted` |
| `refund` | Refund | `sum(transactions where type=refund)` → formatted, color warning |

**Shipping** (`DisplaysShippingInfo`): Section + `RepeatableEntry('shippingLines')` (`contained(false)`, columns 2, columnSpan 12):
- `description` — icon `heroicon-s-truck` (before), `html()`, hiddenLabel
- `sub_total` — hiddenLabel, alignEnd, formatted
- `notes` — hidden khi blank, placeholder "No notes on this order"

**Transactions** (`DisplaysTransactions`): Section `'transactions'`, heading "Transactions", compact, `collapsed(fn ($state) => filled($state))`, `collapsible(...)`; `RepeatableEntry('transactions')` → `InfolistsTransaction::make('transaction_detail')`; placeholder "No transactions".

**Timeline** (`DisplaysOrderTimeline`): `Grid` + `Timeline::make('timeline')->label('Timeline')`.

### 10.3 Customer view

`ViewCustomer` không khai báo infolist riêng → `ExtendsInfolist::getDefaultInfolist()` trả `$schema` nguyên bản (rỗng) → trang view chỉ hiển thị heading + subheading + header widget `CustomerStatsOverviewWidget` + header actions. **Không có infolist chi tiết customer.**

---

## 11. Actions

### 11.1 `Support\Actions\PdfDownload`

`extends Filament\Actions\Action`.

| Method | Mô tả |
|---|---|
| `pdfView(string $pdfView)` | Set view |
| `filename(Closure\|string\|null)` | Set filename |
| `setUp()` | Nếu `config('lunar.panel.pdf_rendering') == 'stream'` → `url(URL::temporarySignedRoute('lunar.pdf.download', now()->addMinutes(2), ['record' => id, 'record_type' => morphClass, 'view' => view]), shouldOpenInNewTab: true)`; ngược lại → `action()`: success notification + `response()->streamDownload(Pdf::loadView(view, ['record' => $record])->stream(), name: filename)` |

Dùng ở: `ManageOrder` header (`download_pdf`, view `lunarpanel::pdf.order`, filename `Order-{reference}.pdf`).

### 11.2 `Support\Actions\Orders\UpdateStatusAction`

`extends Action`, `use UpdatesOrderStatus`.

```php
setUp():
  label(__('lunarpanel::actions.orders.update_status.label'))   // "Update Status"
  modalWidth(Width::TwoExtraLarge)
  schema($this->getFormSteps())
  action(fn (Order $record, array $data) => $this->updateStatus($record, $data))
```

### 11.3 `Support\Actions\Orders\UpdateStatusBulkAction`

`extends BulkAction`, `use UpdatesOrderStatus`.

```php
setUp():
  label("Update Status")
  modalWidth(Width::TwoExtraLarge)
  form([getStatusSelectInput(), getMailersCheckboxInput(), getAdditionalContentInput(), getAdditionalEmailInput()])
  action(function (Collection $records, array $data) {
      DB::beginTransaction();
      foreach ($records as $record) $this->updateStatus($record, $data);
      DB::commit();
  })
```

Dùng ở: `OrderResource` toolbarActions (label `update_status`, `deselectRecordsAfterCompletion()`).

### 11.4 `Support\Actions\Traits\UpdatesOrderStatus` — chi tiết nghiệp vụ

**Form inputs:**

| Input | Type | Điều kiện |
|---|---|---|
| `status` | Select | options `config('lunar.orders.statuses')` → `[status => label]`; default `record?->status`; required; `live()` |
| `mailers` | CheckboxList | options = `config("lunar.orders.statuses.{$status}.mailers")` → `[class => Str::title(Str::snake(class_basename(class), ' '))]`; `hidden` khi không có mailer; `live()` |
| `additional_content` | Textarea | `hidden` khi không có mailer |
| `email_addresses` | CheckboxList | `hidden` khi `!count(mailers)` hoặc không có email nào ở billing/shipping; `afterStateHydrated` = unique emails từ billing+shipping; options = chính các email đó |
| `additional_email` | TextInput | label "Additional email recipient", placeholder "optional", `hidden` khi không có mailer |

**`getFormSteps()`** (dùng cho single action):
```
[ statusSelect,
  Group([ mailersCheckbox,
          Group([additional_content, email_addresses, additional_email])
            ->hidden(khi !mailers || !statusMailers)
        ])->hidden(khi !statusMailers)
]
```

**`updateStatus(Order $record, array $data)`:**
1. `$record->update(['status' => $data['status']])`.
2. Nếu `isset($data['send_notifications']) && ! $data['send_notifications']` → success notification + return. (**Lưu ý:** field `send_notifications` **không tồn tại** trong form → nhánh này không bao giờ chạy.)
3. `$emails = collect([...$data['email_addresses'] ?? [], $data['additional_email'] ?? null])->filter()->unique()`.
4. Với mỗi `$mailerClass` trong `$data['mailers']`:
   - `$mailable = new $mailerClass($record, $data['additional_content'])`.
   - `$mailable->with('order', $record)->with('content', $data['additional_content'])`.
   - Với mỗi email:
     - `Mail::to($email)->queue($mailable)`.
     - `Storage::put('orders/activity/'.Str::random().'.html', $mailable->render())`.
     - `activity()->causedBy(auth()->user())->performedOn($record)->event('email-notification')->withProperties(['template' => $storedPath, 'email' => $email, 'mailer' => $mailerClass])->log('email-notification')`.
5. Success notification `actions.orders.update_status.notification.label` ("Order status updated").

### 11.5 Collection actions

| Action | Base | Hành vi |
|---|---|---|
| `CreateRootCollection` | `CreateAction` | `action()`: DB transaction; `process()` → `Collection::create(['collection_group_id' => $data['collection_group_id'], 'attribute_data' => ['name' => new $attributeType($data['name'])]])`; nếu `arguments['another']` → callAfter + success notification + reset form + halt; ngược lại `success()`. Schema: `name` (TranslatedText hoặc TextInput tuỳ attribute type của `Collection` morph, label "Name", required). Label "Create Root Collection", modalHeading cùng label |
| `CreateChildCollection` | `CreateAction` | `action()`: `Collection::find($arguments['id'])` → `createChildCollection($parent, $data['name'])` → `success()`. Schema: `name` (TranslatedText/TextInput, required). `createAnother(false)`. Label "Create Child Collection" |
| `Support\Tables\Actions\Collections\CreateChildCollection` | `CreateAction` | Như trên nhưng lấy parent từ `$table->getRelationship()->getParent()`. Schema **luôn** `TranslatedText::make('name')->required()`. Label `collection.pages.children.actions.create_child.label` |
| `DeleteCollection` | `DeleteAction` | `before()`: nếu `record->children()->exists()` → danger notification "Cannot Delete" / "This collection has child collections and cannot be deleted." + `$action->halt()`. `record(fn ($arguments) => Collection::find($arguments['id']))`. Label "Delete" |
| `MoveCollection` | `Action` | `record(fn ($arguments) => Collection::find($arguments['id']))`. `action()`: DB transaction; `$target = Collection::find($data['target_id'])`; `$record->parent()->associate($target)->save()`; commit; `success()`. Label "Move Collection" |

**Trait `CreatesChildCollections::createChildCollection(CollectionContract $parent, array|string $name)`:**
```php
DB::beginTransaction();
$attribute = Attribute::whereHandle('name')->whereAttributeType(Collection::morphName())->first()->type;
$parent->appendNode(Collection::create([
    'collection_group_id' => $parent->collection_group_id,
    'attribute_data' => ['name' => new $attribute($name)],
]));
DB::commit();
```

### 11.6 `Actions\Products\MapVariantsToProductOptions`

`static map(array $options, array $variants, bool $fillMissing = true): array`

Thuật toán:
1. `$permutations = Lunar\Utils\Arr::permutate($options)` — Cartesian product của `[optionName => [valueName...]]`.
2. Nếu `count($options) == 1` → wrap lại mỗi permutation thành `[optionName => $p]` (vì `permutate` trả flat).
3. Với mỗi permutation:
   - Tìm variant khớp: `array_diff_assoc($permutation, $variant['values'])`; khớp nếu diff rỗng **hoặc** `count(permutation) - count(diff) == count(variant.values)`.
   - `$variantId`, `$sku` từ variant khớp.
   - Nếu không khớp và `!$fillMissing` → `shouldFill = false`.
   - Nếu không khớp và `$fillMissing` → `copiedFrom = collect($variants)->min('id')` (variant cũ nhất).
   - Nếu khớp và variant đó **đã xuất hiện** trong `$variantPermutations` → đánh dấu là variant mới: `sku = existing.sku.'-'.implode('-', diff values)`, `variantId = null`, `copiedFrom = variant['id']`.
   - Nếu đã xuất hiện và `!$fillMissing` → `shouldFill = false`.
   - Push `{key: Str::random(), variant_id, copied_id, sku, price, stock, values}`.

### 11.7 Các action "inline" đáng chú ý (không phải class riêng)

| Action | Nơi | Hành vi |
|---|---|---|
| `update_status` (Product) | `EditProduct` header | `EditAction` + `Radio('status')` published/draft + descriptions; `live()`; lưu qua EditAction mặc định |
| `capture` | `ManageOrder` header | Xem §18 |
| `refund` | `ManageOrder` header | Xem §18 |
| `bulk_refund` | `OrderItemsTable` toolbar | Xem §18 |
| `edit_shipping_address` / `edit_billing_address` | `ManageOrder` address sections | Xem §3.12/§10.2 |
| `edit_tags` | `ManageOrder` tags section | **Action body bị comment out → không lưu gì** (`ManageOrder.php:355-357`) |
| `view_open` | `MediaRelationManager` | Mở file media tab mới |
| `access-control` | `ListStaff` header | Điều hướng tới trang ACL |
| `add_role` / `deleteRole` | `AccessControl` page | Xem §3.17 |
| `addSharedOption` / `saveVariants` | `ProductOptionsWidget` | Xem §5.10 |
| `makeRoot` / `move` / `addChildCollection` / `delete` / `createRootCollection` | `CollectionTreeView` | Xem §3.5 |
| `switch_variant` | ProductVariant pages | Modal slideOver chứa `VariantSwitcherTable` |
| `update_status` (Order, EditOrder) | `EditOrder` header | Select status + Placeholder; update trực tiếp, không gửi mailer |

---

## 12. Livewire components

### 12.1 `ActivityLogFeed`

`src/Livewire/Components/ActivityLogFeed.php` (149 dòng).

| Thuộc tính | Giá trị |
|---|---|
| Base | `Livewire\Component` + `HasActions`, `HasForms` |
| Traits | `InteractsWithActions`, `InteractsWithForms`, `WithPagination` |
| Constant | `const UPDATED = 'activityUpdated'` |
| Listeners | `[self::UPDATED => '$refresh']` |
| State | `#[Locked] public Model $subject`; `public ?string $comment = null` |
| View | `lunarpanel::livewire.components.activity-log-feed` |

| Method | Hành vi |
|---|---|
| `form(Schema)` | `Textarea('comment')` placeholder "Add a comment", required, `extraInputAttributes(['style' => 'min-height: 50px'])`, hiddenLabel |
| `addCommentAction(): Action` | label "Add Comment", `action(fn () => $this->addComment())`, size ExtraSmall; `after`: success notification "Comment added", reset comment, `resetPage($this->pageName)` |
| `addComment()` | `$data = $this->form->getState()`; `activity()->useLog('lunarpanel')->performedOn($subject)->causedBy(Filament::auth()->user())->event('comment')->withProperties(['content' => $data['comment']])->log('comment')` |
| `pageName(): string` (computed) | `str(class_basename($subject))->append('Timeline')->camel()` — ví dụ `orderTimeline` |
| `activityLog(): LengthAwarePaginator` (computed) | `$subject->activities()->orderBy('id','desc')->with(['causer','subject'])->paginate(10, ['*'], $pageName)`; sau đó `setCollection(groupBy(created_at->format('Y-m-d'))->map(fn ($logs) => ['date' => startOfDay, 'items' => [...]]))`; mỗi item = `{log, renderers: renderers->filter(event == log->event)->pluck('class')}` |
| `renderers()` (computed) | `ActivityLog::getItems($subject::modelClass())` |
| `userAvatar(): string` (computed) | `Filament::getUserAvatarUrl(Filament::auth()->user())` |
| `getAvatarUrl(string $email): string` | `Filament::getDefaultAvatarProvider()::generateGravatarUrl($email, size: 200)` |

**View** (`resources/views/livewire/components/activity-log-feed.blade.php`):
- Avatar user hiện tại + form comment + action button (absolute right).
- Timeline dọc: đường kẻ dọc `left-5 w-[2px] bg-gray-200`; mỗi ngày 1 `<li>` với heading `F jS, Y`; mỗi log 1 `<li>`:
  - Avatar causer (nếu có email) hoặc dot màu theo `description`: `created` sky, `updated` teal, `status-update` purple, default gray.
  - Tên causer hoặc "System".
  - Renderers: `{{ $class->render($item['log']) }}` cho từng renderer.
  - Giờ `h:ia`.
- Pagination: `links('lunarpanel::components.activity-log.timeline-paginator.index', data: ['scrollTo' => '#lunar-panel-timeline'])`.
- ID anchor: `id="lunar-panel-timeline"`, `scroll-mt-32`.

### 12.2 `TableComponent`

```php
class TableComponent extends Component implements HasActions, HasForms, HasTable
{
    use InteractsWithActions, InteractsWithForms, InteractsWithTable;

    #[Locked] public Model $record;

    public function render() {
        return <<<'HTML'
        <div>{{ $this->table }}</div>
        HTML;
    }
}
```

Base class cho `OrderItemsTable`. Nhận `$record` qua `Livewire::make('lines')->content(OrderItemsTable::class)`.

### 12.3 `OrderItemsTable`

`src/Filament/Resources/OrderResource/Pages/Components/OrderItemsTable.php` (235 dòng) — xem §18.3.

### 12.4 `ProductOptionsWidget` & `CollectionTreeView`

Đăng ký là Livewire component tường minh trong panel (`->livewireComponents([...])`) dù chúng là Filament Widget. Xem §5.10, §3.5.

---

## 13. Auth

### 13.1 Guard & provider

`LunarPanelProvider::registerAuthGuard()` (`:130-141`):

```php
config(['auth.providers.staff' => ['driver' => 'eloquent', 'model' => Staff::class]]);
config(['auth.guards.staff'    => ['driver' => 'session',  'provider' => 'staff']]);
```

Panel dùng `->authGuard('staff')`.

### 13.2 `Staff` model (`src/Models/Staff.php`)

| Aspect | Giá trị |
|---|---|
| Extends | `Illuminate\Foundation\Auth\User` |
| Implements | `FilamentUser`, `HasAppAuthentication`, `HasAppAuthenticationRecovery`, `HasName` |
| Traits | `HasFactory`, `HasRoles` (Spatie), `InteractsWithAppAuthentication`, `InteractsWithAppAuthenticationRecovery`, `LogsActivity`, `Notifiable`, `SoftDeletes` |
| `$guard_name` | `'staff'` |
| `$fillable` | `first_name`, `last_name`, `admin`, `email`, `password` |
| `$casts` | `admin` => bool, `email_verified_at` => datetime, `password` => hashed |
| `$hidden` | `password`, `remember_token` |
| `$appends` | `full_name` |
| Table | `config('lunar.database.table_prefix').'staff'` (constructor) |
| Connection | `config('lunar.database.connection')` nếu có |

**Accessors:**
```php
firstname(): Attribute  // get: $attributes['first_name']; set: ['first_name' => $value]
lastname():  Attribute  // get: $attributes['last_name'];  set: ['last_name'  => $value]
fullName():  Attribute  // get: "{$this->first_name} {$this->last_name}"
```

**`scopeSearch(Builder $query, ?string $terms)`:** với mỗi term trong `explode(' ', $terms)` → `whereAny(['email','first_name','last_name'], 'LIKE', "%{$term}%")`.

**`canAccessPanel(Panel $panel): bool` → luôn `true`.** Không có domain restriction, không có email verification check, không có `is_active`.

**`getFilamentName(): string` → `$this->full_name`.**

### 13.3 Login / password reset / 2FA

| Tính năng | Trạng thái |
|---|---|
| Login | `->login()` — trang login mặc định Filament tại `/lunar/login` |
| Password reset | **Không bật** (`->passwordReset()` không được gọi) |
| Email verification | **Không bật** |
| Registration | **Không bật** |
| Profile | `->profile()` — Filament profile page (đổi tên, email, password) |
| 2FA | `->multiFactorAuthentication(AppAuthentication::make()->recoverable(), isRequired: $this->twoFactorAuthForced)` — TOTP app auth + recovery codes. Mặc định **không bắt buộc**; bật bằng `LunarPanel::forceTwoFactorAuth()`; tắt hẳn bằng `LunarPanel::disableTwoFactorAuth()` |

Cột DB 2FA (sau migration đổi tên): `app_authentication_secret`, `app_authentication_recovery_codes` (cột `two_factor_confirmed_at` đã bị drop).

### 13.4 Permissions & Gate

`LunarPanelProvider::registerPermissionManifest()` (`:146-155`):

```php
Gate::after(function ($user, $ability) {
    $permission = app('lunar-access-control')->getPermissions()
        ->first(fn ($p) => $p->handle === $ability);
    if ($permission) {
        return $user->admin || $user->hasPermissionTo($ability);
    }
});
```

→ Với **bất kỳ ability nào trùng tên một permission đã đăng ký** trong manifest:
- `$user->admin === true` → **luôn true** (super admin bypass).
- Ngược lại → `hasPermissionTo($ability)`.
- Nếu ability **không** khớp permission nào → `null` → Gate tiếp tục xử lý bình thường (không có policy nào được định nghĩa trong package).

### 13.5 Roles & permissions manifest (`src/Auth/Manifest.php`)

**Base roles** (`getBaseRoles()`): `['admin', 'staff']`.

**Base permissions** (`getBasePermissions()`):

| Handle | Label (en) | Description (en) |
|---|---|---|
| `settings` | Settings | Gives access to the settings area of the hub |
| `settings:core` | Core Settings | Access fundamental store settings, such as channels, languages, currencies, etc |
| `settings:manage-staff` | Manage Staff | Allow the staff member to edit other staff |
| `settings:manage-attributes` | Manage Attributes | Allow the staff member to edit and create additional attributes |
| `catalog:manage-products` | Manage Products | Allow the staff member to edit products, product types and brands |
| `catalog:manage-collections` | Manage Collections | Allow the staff member to edit collections and their groups |
| `sales:manage-orders` | Manage Orders | Allow the staff member to manage orders |
| `sales:manage-customers` | Manage Customers | Allow the staff member to manage customers |
| `sales:manage-discounts` | Manage Discounts | Allow the staff member to manage discounts |

**Methods:**

| Method | Hành vi |
|---|---|
| `getRoles(bool $refresh = false)` | Cache trong `$this->roles`; load `SpatieRole::where('guard_name', guard)->get('name')` → `Role::make($name, in_array($name, $baseRoles))`; sort: base role theo index, còn lại = `count(base)+10` |
| `getPermissions(bool $refresh = false)` | Tương tự với `SpatiePermission` |
| `getGroupedPermissions(bool $refresh = false)` | Clone permissions; với mỗi permission có `handle` chứa `:` → tìm parent theo `explode(':')[0]`, `$parent->children->put($handle, $permission)`, forget khỏi collection gốc |
| `getParentPermission(Permission)` | `explode(':', handle)`; nếu không có phần tử [1] → null; ngược lại `permissions->first(handle === crumbs[0])` |
| `getBaseRoles()`, `getBasePermissions()` | arrays ở trên |
| `useRoleAsAdmin(string\|array)` | Thêm role handle vào `$admins` (unique) |
| `getAdmin(): Collection` | Nếu chưa đăng ký → `collect('admin')`; ngược lại `$admins` |
| `getRolesWithoutAdmin(bool $refresh = false)` | `getRoles()->reject(fn ($r) => getAdmin()->contains($r->handle))` |

**DTOs:**

`Support\DataTransferObjects\Permission`:
```php
public Collection $children;
public function __construct(public string $handle, public bool $firstParty = true) { $this->children = collect(); }
public function __call($name, $params)  // set property nếu tồn tại
public function __get($name)            // gọi method nếu tồn tại
public static function make(string $handle, bool $firstParty): static
public function transLabel(): string       // "lunarpanel::auth.permissions.{handle}.label", fallback handle
public function transDescription(): string // "...description", fallback handle
```

`Support\DataTransferObjects\Role`: tương tự, `transLabel()` = `lunarpanel::auth.roles.{handle}.label`.

### 13.6 `EnsureBaseRolesAndPermissions` (database state)

`database/state/EnsureBaseRolesAndPermissions.php`:

- Đăng ký trong `registerStateListeners()`:
  - `MigrationsStarted` → `prepare()` (no-op).
  - `MigrationsEnded`, `NoPendingMigrations` → `run()`.
- `run()`:
  1. `$guard = LunarPanel::getPanel()->getAuthGuard()`.
  2. Nếu bảng `roles` tồn tại → `firstOrCreate` cho mỗi base role.
  3. Nếu bảng `permissions` tồn tại:
     - **Rename** permission cũ: `catalogue:manage-products` → `catalog:manage-products`, `catalogue:manage-collections` → `catalog:manage-collections`, `catalogue:manage-orders` → `sales:manage-orders`, `catalogue:manage-customers` → `sales:manage-customers`, `catalogue:manage-discounts` → `sales:manage-discounts`.
     - `firstOrCreate` cho mỗi base permission.

### 13.7 Command `lunar:create-admin`

`src/Console/Commands/MakeLunarAdminCommand.php`:

```
signature: lunar:create-admin
  {--firstname=} {--lastname=} {--email=} {--password=}
```

- Nếu thiếu option → prompt `text()`/`password()` (Laravel Prompts).
- Validate email: `filter_var($email, FILTER_VALIDATE_EMAIL)` → "The email address must be valid."; `Staff::where('email', $email)->exists()` → "A user with this email address already exists".
- `password` → `Hash::make()`.
- `admin` → `true`.
- `Staff::create($data)`.
- Success message: `"Success! {email} may now log in at {Filament::getLoginUrl()}"`.

### 13.8 Policies

**Không có policy class nào** trong package. Toàn bộ authorization dựa trên:
1. `BaseResource::hasPermission()` (permission của resource).
2. `Gate::after` hook (permission handle → `admin` OR `hasPermissionTo`).
3. `BasePage`/`BaseDashboard` `abort_unless(hasPermission, 403)`.

---

## 14. Activity log

### 14.1 Manifest (`src/Support/ActivityLog/Manifest.php`)

```php
public array $events = [
    Order::morphName() => [
        Comment::class, StatusUpdate::class, Capture::class, Intent::class,
        Refund::class, EmailNotification::class, Address::class, TagsUpdate::class,
    ],
    Product::morphName() => [Comment::class],
    ProductVariant::morphName() => [Comment::class],
];
```

`addRender(string $subject, string $renderer)`:
- Nếu `$subject` là class của `BaseModel` → convert sang `morphName()`.
- Append renderer vào `$events[$subject]`.

`getItems(string $subject): Collection`:
- Convert class → morphName nếu cần.
- `collect($events[$subject] ?? [])->merge([Update::class, Create::class])` → map `{event: $class->getEvent(), class: $class}`.
- → **`Update` và `Create` luôn được thêm vào cuối** cho mọi subject.

### 14.2 Renderers

| Renderer | `getEvent()` | View | Nội dung |
|---|---|---|---|
| `Comment` | `comment` | `partials/activity-log/comment` | Nội dung comment (`properties.content`) |
| `Create` | `created` | `partials/activity-log/create` | `"{Model} created"` (model = class basename snake → ucfirst) |
| `Update` | `updated` | `partials/activity-log/update` | `"{Model} updated"` |
| `TagsUpdate` | `tags-update` | `partials/activity-log/tags-update` | `added` / `removed` từ `getExtraProperty` |
| `Orders\StatusUpdate` | `status-update` | `partials/orders/activity/status-update` | previous/new status + color + label (`OrderStatus`) |
| `Orders\Capture` | `capture` | `partials/orders/activity/capture` | Payment of `:amount` on card ending `:last_four` |
| `Orders\Intent` | `intent` | `partials/orders/activity/intent` | Authorized of `:amount` on card ending `:last_four` |
| `Orders\Refund` | `refund` | `partials/orders/activity/refund` | Refund of `:amount` on card ending `:last_four` |
| `Orders\EmailNotification` | `email-notification` | `partials/orders/activity/email-notification` | Template + email + mailer |
| `Orders\Address` | `order-address-update` | `partials/orders/activity/address` | Diff các field thay đổi; `country_id` được resolve thành tên qua `BlinkFacade::once('lunar_activitylog_country_'.$id, ...)` |

### 14.3 `CanDispatchActivityUpdated` trait

```php
protected function dispatchActivityUpdated(): bool
{
    $this->dispatch(ActivityLogFeed::UPDATED)->to(ActivityLogFeed::class);
    return true;
}
```

Dùng ở `ManageOrder` (sau `UpdateStatusAction`).

### 14.4 ActivityResource (trang xem toàn bộ log)

Xem §3.1. Đây là resource **chỉ đọc** — không có create/edit/delete, không có bulk action.

### 14.5 Nơi ghi activity trong admin

| Nơi | Event | Properties |
|---|---|---|
| `ActivityLogFeed::addComment()` | `comment` | `content`, log name `lunarpanel` |
| `Tags::syncTags()` | `tags-update` | `added`, `removed` |
| `UpdatesOrderStatus::updateStatus()` | `email-notification` | `template`, `email`, `mailer` |
| `DisplaysOrderAddresses::getEditAddressAction()` | `order-address-update` | `fields`, `type`, `new`, `previous` (chỉ khi có diff) |
| Core (ngoài package) | `status-update`, `capture`, `intent`, `refund`, `created`, `updated`, `deleted` | Do core `LogsActivity` trait và `Transaction` model |

---

## 15. Media management

### 15.1 Kiến trúc

- Spatie Laravel Media Library + `filament/spatie-laravel-media-library-plugin`.
- Collection mặc định: `config('lunar.media.collection')` = `'images'`.
- Model đăng ký media collections qua `HasMedia` trait của core (`getRegisteredMediaCollections()`, `getMediaCollectionTitle()`, `getMediaCollectionDescription()`).

### 15.2 Upload (Product/Brand/Collection)

`MediaRelationManager` → `CreateAction`:
```php
$owner->addMediaFromString($data['media']->get())
      ->usingFileName($data['media']->getClientOriginalName())
      ->withCustomProperties($data['custom_properties'] ?? [])
      ->preservingOriginal()
      ->toMediaCollection($this->mediaCollection);
```
- `FileUpload('media')` với `storeFiles(false)` → Filament trả `TemporaryUploadedFile`, không tự lưu.
- `imageEditor()` + `imageEditorAspectRatios([null, '16:9', '4:3', '1:1'])` → **crop** ngay khi upload.
- `hiddenOn('edit')` → không cho thay file khi sửa (chỉ sửa name/primary).
- `required()`.

### 15.3 Upload (Variant)

Variant **không upload** — chỉ **attach** media đã có trên Product:
- `Select('media_id')` options = `product->media` chưa attach, label HTML `<img>` + name.
- `Toggle('primary')`.
- `using()`: attach với pivot `position` + `primary`; nếu primary → clear primary các ảnh khác; nếu ảnh đầu tiên và không chọn primary → tự động primary.

### 15.4 Reorder

| Nơi | Cơ chế |
|---|---|
| Media (Product/Brand/Collection) | `reorderable('order_column')` — Spatie cột `order_column` |
| Variant images | `reorderable('position', true)` (pivot) + `reorderRecordsTriggerAction(...->button())` |

### 15.5 Primary image

| Nơi | Cơ chế |
|---|---|
| Media collection | `custom_properties.primary` (boolean) — Toggle trong form + IconColumn trong table |
| Variant images | pivot `primary` (boolean) — ToggleColumn + toggle trong attach form |
| Product table thumbnail | `filterMediaUsing`: nếu có media `custom_properties.primary = true` → chỉ hiển thị media đó, ngược lại tất cả; `limit(1)` |

> **Lưu ý:** không có cơ chế "duy nhất một primary" ở tầng DB cho `custom_properties.primary` — user có thể bật primary cho nhiều media. Chỉ variant images có logic clear primary.

### 15.6 Conversions

- Conversion `small` được dùng ở mọi nơi hiển thị thumbnail.
- Fallback: nếu `hasGeneratedConversion('small')` false → dùng `getUrl()` gốc (variant media) hoặc `''` (media collection).
- Không có định nghĩa conversion trong package admin — nằm ở core (`StandardMediaDefinitions` / `config('lunar.media.definitions')`).

### 15.7 Xoá media

- `DeleteAction` (đơn) và `DeleteBulkAction` (hàng loạt) — đều `after` → `ModelMediaUpdated::dispatch(ownerRecord)`.
- Không có confirm đặc biệt (dùng confirm mặc định Filament).
- Không có cleanup file vật lý tường minh trong package (Spatie xử lý qua observer).

### 15.8 URL / xem file

`Action('view_open')` → `$record->getUrl()`, `openUrlInNewTab()`.

---

## 16. Product editing flow

### 16.1 Tổng quan các bước

```
1. Tạo product (modal trên ListProducts)
2. Sửa Basic Information (attribute_data: name, description, ...)
3. Gán Availability (channels + customer groups)
4. Upload Media
5. Cấu hình Pricing (tax class, tax ref, base price theo currency)
6. Identifiers (SKU/GTIN/MPN/EAN) — chỉ khi 1 variant
7. Inventory (stock, backorder, purchasable, unit_quantity, increment, min_quantity) — chỉ khi 1 variant
8. Shipping (shippable, dimensions, weight) — chỉ khi 1 variant
9. Variants (ProductOptionsWidget: tạo option + values → sinh permutation → lưu)
10. URLs (slug theo language)
11. Collections (attach + reorder)
12. Associations (product → product)
13. Publish (EditProduct header → update_status → published)
```

### 16.2 Bước 1 — Tạo product

**Entry point:** `ListProducts` header `CreateAction` (`Pages/ListProducts.php:23-48`).

**Form (modal):**

| Field | Component | Validation |
|---|---|---|
| `name` | `ProductResource::getBaseNameFormComponent()` — TranslatedText (hoặc TextInput nếu attribute `name` type = `Text`) | `required` |
| `product_type_id` | `getProductTypeFormComponent()->required()` | `required`, `live` |
| `sku` | `getSkuFormComponent()` | `required`, `unique` trên bảng `product_variants` |
| `base_price` | `getBasePriceFormComponent()` | `required`, `numeric`, `min:{1/factor}`, `decimal:0,{decimal_places}` |

**Layout:** `Grid(2)[name, product_type]` + `Grid(2)[sku, base_price]`.

**`createRecord()` (transaction):**
1. `$currency = Currency::getDefault()` — **null-safe? Không** → nếu không có default currency → fatal.
2. `$nameAttribute = Attribute::whereAttributeType($model::morphName())->whereHandle('name')->first()->type` — **null-safe? Không**.
3. `$product = $model::create(['status' => 'draft', 'product_type_id' => ..., 'attribute_data' => ['name' => new $nameAttribute($data['name'])]])`.
4. `$variant = $product->variants()->create(['tax_class_id' => TaxClass::getDefault()->id, 'sku' => $data['sku']])`.
5. `$variant->prices()->create(['min_quantity' => 1, 'currency_id' => $currency->id, 'price' => (int) bcmul($data['base_price'], $currency->factor)])`.
6. Commit.
7. Redirect → `ProductResource::getUrl('edit', ['record' => $product])`.

**Postcondition:** Product `status = draft`, 1 variant, 1 price (base, min_quantity 1, customer_group_id null).

### 16.3 Bước 2 — Basic Information

**Entry point:** `EditProduct` (route `/{record}/edit`).

**Form:** 5 Shout (cảnh báo) + Section[brand, product_type, tags] + `Attributes` (product) + `Attributes` (variant, hidden khi có variants).

**Validation:** brand nullable; product_type `required`; tags không bắt buộc; attribute theo `Attribute.required`.

**Lưu:** `BaseEditRecord::handleRecordUpdate` → hooks `beforeUpdate`/`afterUpdate` → `afterSave()` → `sync_with_search($record)`.

### 16.4 Bước 3 — Availability

**Entry point:** `ManageProductAvailability` (route `/{record}/availability`).

**Nội dung:** `RelationGroup('Availability')` với 2 RM:
- `ChannelRelationManager`: Attach channel + `enabled`/`starts_at`/`ends_at`.
- `CustomerGroupRelationManager`: Attach customer group + pivot toggles (`enabled`, `visible`, `purchasable` tuỳ relationship) + `starts_at`/`ends_at`.

**Shout cảnh báo ở Basic Information phụ thuộc:** `hasEnabledCustomerGroup()`, `isDefaultGroupVisibleToGuests()`, `channels()->where('enabled', true)->count()`.

### 16.5 Bước 4 — Media

**Entry point:** `ManageProductMedia` (route `/{record}/media`) → `ManageMediasRelatedRecords` → 1 `MediaRelationManager` cho mỗi media collection đã đăng ký.

Xem §15.

### 16.6 Bước 5 — Pricing

**Entry point:** `ManageProductPricing` (route `/{record}/pricing`).

**Điều kiện:** `shouldRegisterNavigation` chỉ khi `variants_count == 1`. Nếu > 1 variant → phải sửa giá ở từng variant (`ManageVariantPricing`).

**Form:**
- `tax_class_id` (Select, `TaxClass::all()`, required).
- `tax_ref` (TextInput, helper "Optional, for integration with 3rd party systems.").
- `basePrices.{index}.value` + `basePrices.{index}.compare_price` cho **mỗi currency enabled** (orderBy `default desc`, `name`):
  - `value` disabled khi `currency->sync_prices === true`.
  - `compare_price` disabled khi `sync_prices === true`.
  - Hint icon `lunar::info` + tooltip:
    - `sync_prices` → "Price is synced with the default currency."
    - chưa có id (giá mới) → "Automatically generated based on currency exchange rates."

**`getBasePrices()`** (`ManagesProductPricing::getBasePrices()`, `:194-253`):
1. `$currencies = Currency::whereEnabled(true)->orderBy('default','desc')->orderBy('name')->get()`.
2. `$basePrices = ownerRecord->basePrices()->with('currency')->get()->sortByDesc(fn ($p) => (int) $p->currency->default)`.
3. Với mỗi price → `[id, original_value, value, original_compare_price, compare_price, factor, label, currency_code, default_currency, sync_prices, currency_id]` (decimal, `rounding: false`).
4. `$defaultCurrencyPrice = đầu tiên có default_currency`.
5. Với mỗi currency enabled chưa có price → sinh `value = round(defaultValue * exchange_rate, decimal_places)`, `compare_price = round(defaultCompare * exchange_rate, decimal_places)`, `id = null`.

**`handleRecordUpdate()`** (`:48-92`):
1. Hook `beforeUpdate`.
2. Merge `$data['basePrices']` (từ form) vào `$this->basePrices` (giữ metadata `id`, `currency_id`, `factor`, `original_*`).
3. `unset($data['basePrices'])`; `$variant->update($data)`.
4. Với price **chưa có id** và có `value` + `currency_id` → `$variant->prices()->create(['currency_id', 'price' => (int) round(value * factor), 'compare_price' => (int) round(compare * factor), 'min_quantity' => 1, 'customer_group_id' => null])`.
5. Với price **có id** và `value != original_value` hoặc `compare_price != original_compare_price` → `Price::find(id)->update([...])`.
6. `$this->basePrices = $this->getBasePrices()`; `$this->dispatch('refresh-relation-manager')`.
7. Hook `afterUpdate`.

**Relation managers:** `CustomerGroupPricingRelationManager` + `PriceRelationManager` (ownerRecord = variant đầu tiên).

### 16.7 Bước 6 — Identifiers

**Entry point:** `ManageProductIdentifiers` (route `/{record}/identifiers`).
**Điều kiện:** 1 variant.
**Fields:** `sku` (live, unique ignoring variant), `gtin`, `mpn`, `ean`.
**Lưu:** `handleRecordUpdate()` → `$variant->update($data)`; trả về `$record` (product) để Filament không update product.

### 16.8 Bước 7 — Inventory

**Entry point:** `ManageProductInventory` (route `/{record}/inventory`).
**Điều kiện:** 1 variant.
**Fields:** `stock` (numeric), `backorder` (numeric), `purchasable` (Select always/in_stock/in_stock_or_on_backorder), `unit_quantity` (numeric min 1), `quantity_increment` (numeric), `min_quantity` (numeric).
**Lưu:** `$variant->update($data)` + `ProductVariantInventoryUpdated::dispatch($variant)`.

### 16.9 Bước 8 — Shipping

**Entry point:** `ManageProductShipping` (route `/{record}/shipping`).
**Điều kiện:** 1 variant.
**Fields:** `shippable` (Toggle), `dimensions.length_value/unit`, `width_value/unit`, `height_value/unit`, `weight_value/unit`.
**Validation:** numeric, required, min 0, max 999999.9999.
**Lưu:** `$variant->update([...dimensions, 'shippable', 'volume_unit' => 'l', 'volume_value' => getVolume(...)])`.

### 16.10 Bước 9 — Variants (quan trọng nhất)

**Entry point:** `ManageProductVariants` (route `/{record}/variants`), header widget `ProductOptionsWidget`.

**Điều kiện:** `config('lunar.panel.enable_variants') === true`.

**Flow chi tiết:**

```
[A] Xem trạng thái hiện tại
    configuredOptions = productOptions đã gán (với values có variant)
    variants = permutation hiện có (fillMissing = false → chỉ permutation đã tồn tại)

[B] Nhấn "Configure Options" → configuringOptions = true
    - Thêm option restricted (addRestrictedOption) hoặc shared (addSharedOptionAction)
    - Sửa value: addOptionValue / removeOptionValue / removeOption
    - Reorder: updateValuePositions / updateOptionPositions
    - Nhấn "Update" → updateConfiguredOptions()
        validate: configuredOptions array; *.value required string; *.option_values.*.value required string
        loại option không có value enabled
        mapVariantPermutations(fillMissing = true) → sinh permutation mới
        configuringOptions = false

[C] Chỉnh variants trong bảng
    - sku, price, stock (inline)
    - removeVariant(key)

[D] Nhấn "Save Variants" → saveVariantsAction()
    DB transaction
    storeConfiguredOptions()   // tạo ProductOption + ProductOptionValue mới
    nếu variants rỗng → giữ 1 variant, detach values, xoá exclusive options, detach shared, xoá variant khác
    ngược lại: với mỗi variant
        - variant_id có → load; basePrice = basePrices->first()
        - không có variant_id & không copied_id → copied_id = variant cũ nhất
        - có copied_id → replicate variant + replicate basePrice (priceable_id mới)
        - set sku, stock, save
        - basePrice->price = (int) bcmul(price, currency->factor), save
        - values()->sync(optionValueIds)
    productOptions()->sync([optionId => position])
    xoá variant không có trong danh sách
    commit + success notification
    dispatch ProductVariantOptionsUpdated
```

**Validation bổ sung:** `MapVariantsToProductOptions::map()` đảm bảo mỗi permutation có `sku` (nếu trùng variant → `sku` = `existingSku-{diffValues}`).

### 16.11 Bước 10 — URLs

**Entry point:** `ManageProductUrls` (route `/{record}/urls`) → `ManageUrlsRelatedRecords`.
**Fields:** `default` (Toggle), `slug` (required, auto-slug, unique theo `element_type` + `language_id`), `language_id` (Select, required, reactive).
**Lưu:** `after` mỗi action → `ModelUrlsUpdated::dispatch(product)`.

### 16.12 Bước 11 — Collections

**Entry point:** `ManageProductCollections` (route `/{record}/collections`).
**Attach:** `AttachAction` với record select search qua `get_search_builder(Collection)`; label = breadcrumb + name.
**Reorder:** `reorderable('position')` trên pivot.
**Detach:** `DetachAction` + `DetachBulkAction`; after → `ProductCollectionsUpdated::dispatch`.

### 16.13 Bước 12 — Associations

**Entry point:** `ManageProductAssociations` (route `/{record}/associations`).
**Fields:** `product_target_id` (Select, required, searchable), `type` (Select, required, `ProductAssociation::getTypes()`).
**Table:** `inverseRelationship('parent')`; columns target name, target SKU, type.

### 16.14 Bước 13 — Publish

**Entry point:** `EditProduct` header `EditAction('update_status')`.

**Form:** `Radio('status')` options `published` / `draft` + `descriptions`:
- published: "This product will be available across all enabled customer groups and channels"
- draft: "This product will be hidden across all channels and customer groups"

**Lưu:** EditAction mặc định của Filament (fill record, save).

**Điều kiện hiển thị sau khi publish (Shout):**

| Shout | Điều kiện hiện |
|---|---|
| `product-status` (info) | `status !== 'published'` |
| `product-customer-groups` (warning) | `published && !hasEnabledCustomerGroup` |
| `product-no-default-customer-group` (warning) | `published && hasEnabledCustomerGroup && !CustomerGroup::getDefault()` |
| `product-hidden-from-guests` (warning) | `published && hasEnabledCustomerGroup && default exists && !isDefaultGroupVisibleToGuests` |
| `product-channels` (warning) | `published && channels()->where('enabled', true)->count() === 0` |

> **Không có validation chặn publish.** Product có thể publish mà không có channel, không có customer group, không có giá, không có media.

---

## 17. Order management flow

### 17.1 List → View

```
ListOrders (/lunar/orders)
  tabs: All + mỗi status có favourite = true
  columns: status, reference, customer_reference, customer, new_customer, tags,
           postcode, email, phone, total, placed_at
  filters: status (multi), placed_at (default from = now-6 months), tags (multi)
  poll 60s, filters persist trong session
  row click → ManageOrder
```

### 17.2 ManageOrder — layout

Xem §10.2.

### 17.3 Capture payment

**Điều kiện hiển thị:** `requiresCapture && intents->count()`.

```php
requiresCapture = intents->count() > 0 && captures->count() === 0
intents  = transactions where type = 'intent'  and success = true
captures = transactions where type = 'capture' and success = true
```

**Form:**

| Field | Chi tiết |
|---|---|
| `transaction` | Select, required, default = `intents->first()->id`, options `[id => "{amount->formatted} - {driver}"]`, `live()` |
| `amount` | TextInput, required, suffix = `record->currency->code`, default = `number_format(record->total->decimal, decimal_places, '.', '')`, `live()`, `minValue(1/factor)`, `numeric()`, `autocomplete(false)`, helperText: `Shout('alert')` type danger icon `lunar::exclamation-circle` content "You're about to capture an amount less than the total transaction value" khi `transaction->amount->decimal > $state` |
| `confirm` | Toggle, label "Confirm", helper "Please confirm you want to capture this payment", rule: nếu `$value !== true` → fail "Confirmation required" |

**Action:**
```php
$transaction = Transaction::findOrFail($data['transaction']);
$response = $transaction->capture(bcmul($data['amount'], $record->currency->factor));
if (! $response->success) {
    $action->failureNotification(fn () => Notification::make('capture_failure')->color('danger')->title($response->message));
    $action->failure();
    $action->halt();
    return;
}
$action->success();
```

**Notification:** success "Capture successful", failure "There was a problem with the capture".

**Postcondition:** Transaction `capture` mới (do core tạo); `captureTotal` tăng; `paymentStatus` có thể chuyển `captured`; Shout `requires_capture` biến mất.

### 17.4 Refund

**Điều kiện hiển thị:** `charges->count() && canBeRefunded` (`availableToRefund > 0`).

```php
charges          = transactions where type = 'capture' and success = true
refunds          = transactions where type = 'refund'  and success = true
availableToRefund = charges->sum('amount.value') - refunds->sum('amount.value')
canBeRefunded     = availableToRefund > 0
```

**Form:**

| Field | Chi tiết |
|---|---|
| `transaction` | Select, required, default = `charges->first()->id`, options `[id => "{amount->formatted} - {driver} // {reference}"]`, `live()` |
| `amount` | TextInput, required, suffix currency, default = `number_format(availableToRefund / factor, decimal_places, '.', '')`, `live()`, `minValue(1/factor)`, `numeric()`, `autocomplete(false)` |
| `notes` | Textarea, label "Notes", `maxLength(255)`, `autocomplete(false)` |
| `confirm` | Toggle + rule fail "Confirmation required", helper "Please confirm you wish to refund this amount." |

**Action:** `$transaction->refund(bcmul($data['amount'], factor), $data['notes'])`; failure → failureNotification + halt; success → success.

**Notification:** success "Refund successful", failure "There was a problem with the refund". Color `warning`, icon `heroicon-o-backward`.

### 17.5 Bulk refund (theo order line)

**Entry point:** `OrderItemsTable` toolbar `BulkAction('bulk_refund')`.

- Chọn các line (checkbox trong table).
- Form giống refund nhưng `amount` default = `sum(total.value của các line đã chọn) / factor`.
- `visible($this->charges->count() && $this->canBeRefunded)`.
- `deselectRecordsAfterCompletion()`.

> **Hạn chế:** refund theo line **không** map line → transaction; chỉ refund 1 amount trên 1 transaction. Không có partial refund theo line ở tầng dữ liệu.

### 17.6 Change status

**Entry point:** header `UpdateStatusAction('update_status')` (dùng `UpdatesOrderStatus`).

Xem §11.4. Sau khi action chạy → `dispatchActivityUpdated()` refresh timeline.

**Bulk:** `UpdateStatusBulkAction` ở `ListOrders` toolbar — cùng form nhưng dùng `form()` (không phải `schema()`), và lặp trong 1 transaction.

### 17.7 Add note / comment

**Entry point:** Timeline section → `ActivityLogFeed` textarea + "Add Comment".

Xem §12.1. Note được lưu như **activity** (`event = comment`, `log_name = lunarpanel`, `properties.content`), **không** phải cột `orders.notes`.

> **Phân biệt:** `orders.notes` là cột DB (hiển thị ở `getOrderNotesEntry()`), được set từ storefront/checkout, **không sửa được từ admin**.

### 17.8 Resend email / gửi mailer

**Cơ chế:** chọn status có `mailers` trong config → hiện CheckboxList mailers → chọn mailer → hiện `additional_content`, `email_addresses`, `additional_email` → submit.

Mỗi email × mỗi mailer:
1. `Mail::to($email)->queue($mailable)`.
2. Render HTML → lưu `orders/activity/{random}.html`.
3. Ghi activity `email-notification` với `template`, `email`, `mailer`.

> **Không có** "resend order confirmation" độc lập; phải thông qua update status (có thể chọn lại cùng status).

### 17.9 Edit address

Xem §10.2. Ghi activity `order-address-update` khi có diff.

### 17.10 Download PDF

Header `PdfDownload('download_pdf')`:
- `pdfView('lunarpanel::pdf.order')`, label "Download PDF", filename `Order-{reference}.pdf`.
- Nếu `pdf_rendering = download` → streamDownload ngay + notification "Order PDF downloading".
- Nếu `stream` → mở tab mới với signed URL (hết hạn sau 2 phút).

### 17.11 Payment status state machine

```
offline       ← không có intent và không có capture
uncaptured    ← có intent nhưng captureTotal < intentTotal
captured      ← captureTotal >= intentTotal
partial-refund← refundTotal < total  HOẶC  captureTotal < intentTotal (khi cả 2 khác 0)
refunded      ← refundTotal >= total
```

Thứ tự kiểm tra trong `paymentStatus()`:
1. `$total = intentTotal ?: captureTotal`; nếu `!$total` → `offline`.
2. Nếu `(refundTotal && refundTotal < total) || (captureTotal && captureTotal < intentTotal)` → `partial-refund`.
3. Nếu `refundTotal >= total` → `refunded`.
4. Nếu `captureTotal >= intentTotal` → `captured`.
5. Ngược lại → `uncaptured`.

---

## 18. Discount management flow

### 18.1 Tạo discount

**Entry point:** `ListDiscounts` header `CreateAction`.

**Form (modal):**

```
Group(2): name, handle
Group(2): starts_at, ends_at
type
```

- `name` → live blur → `handle = Str::slug(name)` (chỉ khi create).
- `handle` → live blur → `handle = Str::snake(Str::lower(handle))`.
- `starts_at` required, `before(ends_at)`.
- `type` required, live.

**Postcondition:** Discount mới với `status` được core tính (`active`/`pending`/`scheduled`/`expired` dựa trên `starts_at`/`ends_at`), redirect mặc định của Filament (edit page).

### 18.2 Cấu hình chi tiết (EditDiscount)

**Sections:**

| Section | Nội dung | Điều kiện |
|---|---|---|
| (main) | name, handle, starts_at, ends_at, priority, type, stop | luôn |
| `conditions` | coupon, max_uses, max_uses_per_user, min_prices per currency | luôn |
| `buy_x_get_y` | min_qty, reward_qty, max_reward_qty, automatically_add_rewards | `type == BuyXGetY::class` |
| `amount_off` | fixed_value Toggle, percentage, fixed_values per currency | `type == AmountOff::class` |
| (dynamic) | `$type->lunarPanelSchema()` | `type == get_class($type)` cho mỗi type implement `LunarPanelDiscountInterface` |

**Xử lý tiền tệ:**

| Field | Hydrate | Dehydrate |
|---|---|---|
| `data.min_prices.{CODE}` | `$state / $currency->factor` | `(int) round($value * $factor)` |
| `data.fixed_values.{CODE}` | `$state / $currency->factor` | `(int) round($value * $factor)` |

Nếu type implement `LunarPanelDiscountInterface` → **bỏ qua** xử lý trên, dùng `lunarPanelOnSave()`.

### 18.3 Limitations / exclusions

**Entry point:** `ManageDiscountLimitations` (subnav "Limitations") — `BaseEditRecord` với form rỗng.

5 relation managers:

| RM | Loại | Cách thêm | `type` được set |
|---|---|---|---|
| `CustomerLimitation` | Pivot `discount_customer` | Attach customer | — (pivot) |
| `CollectionLimitation` | Pivot `collection_discount` | Attach collection + chọn `type` (limitation/exclusion) | từ form |
| `BrandLimitation` | Pivot `brand_discount` | Attach brand + chọn `type` | từ form |
| `ProductLimitation` | `discountables` morph | Create + MorphToSelect product | `limitation` (hard-code) |
| `ProductVariantLimitation` | `discountables` morph | Create + MorphToSelect variant | `limitation` (hard-code) |

> **Bất đối xứng cần lưu ý:** collection/brand cho phép chọn `exclusion`, nhưng product/variant **luôn** là `limitation` (không có UI chọn exclusion). Query lại filter `whereIn('type', ['limitation','exclusion'])` → exclusion có thể tồn tại từ nguồn khác (API/import) nhưng không tạo được từ UI.

### 18.4 Conditions (BuyXGetY)

**Entry point:** `EditDiscount` → `getRelationManagers()` khi `type == BuyXGetY`:

```
RelationGroup('Conditions')[ProductCondition, CollectionCondition]
ProductReward
```

| RM | Cách thêm | `type` |
|---|---|---|
| `ProductCondition` | Create + MorphToSelect (Product hoặc ProductVariant) | `condition` |
| `CollectionCondition` | Create + Select collection | `condition` |
| `ProductReward` | Create + MorphToSelect (Product / ProductVariant / Collection) | `reward` |

### 18.5 Coupon

Field `coupon` trong section `conditions`:
- `unique(ignoreRecord: true)`.
- Helper: "Enter the coupon required for the discount to apply, if left blank it will apply automatically."
- Không uppercase/normalize (khác với `Tags`).
- Không có giới hạn số ký tự.

### 18.6 Schedule

`starts_at` (required) + `ends_at` (optional):
- Validation: `starts_at` phải `before(ends_at)`.
- `status` (computed bởi core `Discount` model): `active` / `pending` / `expired` / `scheduled`.
- Badge màu: active success, expired danger, pending gray, scheduled info.

### 18.7 Availability

`ManageDiscountAvailability` (subnav "Availability") — `RelationGroup('Availability')[ChannelRelationManager, CustomerGroupRelationManager(pivots enabled/visible)]`.

### 18.8 Priority & stop

| Field | Ý nghĩa |
|---|---|
| `priority` (1–100, default 1) | Discount ưu tiên cao hơn (số lớn hơn) được áp dụng trước |
| `stop` (Toggle) | Khi discount này áp dụng → bỏ qua mọi discount có priority thấp hơn |

Helper text (en): priority "A higher number means higher priority. Discounts with a higher priority are applied first. Must be between 1 and 100."; stop "When this discount applies, any discount with a lower priority will be skipped. Give discounts different priorities to control the order they apply in."

### 18.9 Discount type extension contract

`src/Base/LunarPanelDiscountInterface.php`:

```php
interface LunarPanelDiscountInterface
{
    public function lunarPanelSchema(): array;              // Filament schema cho form
    public function lunarPanelOnFill(array $data): array;   // mutate trước khi fill form
    public function lunarPanelOnSave(array $data): array;   // mutate trước khi save
    public function lunarPanelRelationManagers(): array;    // RM bổ sung
}
```

---

## 19. Settings pages

Không có "trang Settings" tổng hợp. Nhóm **Settings** trong sidebar là tập hợp các resource:

| Resource | Cấu hình gì | Bảng DB (core) |
|---|---|---|
| `ChannelResource` | Tên, handle, URL, default | `channels` |
| `CurrencyResource` | Tên, code (3 ký tự), exchange_rate, decimal_places, enabled, default, sync_prices | `currencies` |
| `LanguageResource` | Tên, code (2–5 ký tự), default | `languages` |
| `CustomerGroupResource` | Tên, handle, default, attribute_data | `customer_groups` |
| `ProductOptionResource` | Tên, label, handle, shared; values (reorderable) | `product_options`, `product_option_values` |
| `AttributeGroupResource` | Attributable type, tên, handle, position; attributes (type, searchable, filterable, required, validation_rules, default_value, configuration) | `attribute_groups`, `attributes` |
| `TagResource` | Value | `tags` |
| `StaffResource` | Nhân viên, roles, permissions, super admin flag; trang ACL | `staff`, Spatie tables |
| `ActivityResource` | Chỉ xem log | `activity_log` |
| `TaxClassResource` (cluster Taxes) | Tên, default | `tax_classes` |
| `TaxRateResource` (cluster Taxes) | Tên, priority, tax zone; amounts (% theo tax class) | `tax_rates`, `tax_rate_amounts` |
| `TaxZoneResource` (cluster Taxes) | Tên, price_display (inclusive/exclusive), active, default, zone_type + countries/states/postcodes | `tax_zones`, `tax_zone_countries`, `tax_zone_states`, `tax_zone_postcodes` |

**Không cấu hình được từ admin:**

| Cấu hình | Nơi cấu hình |
|---|---|
| `lunar.pricing.stored_inclusive_of_tax` | `config/lunar/pricing.php` |
| Cart/order pipelines | `config/lunar/cart.php`, `config/lunar/orders.php` |
| Order statuses (label/color/mailers/favourite) | `config/lunar/orders.php` |
| Payment drivers | `config/lunar/payments.php` + `PaymentManager` |
| Shipping methods | `config/lunar/shipping.php` + `ShippingManifest` |
| Search driver | `config/lunar/search.php` |
| Media conversions/definitions | `config/lunar/media.php` |
| URL/route mapping | `config/lunar/urls.php` |
| Discount types | `DiscountManager::addType()` (code) |
| Tax driver | `TaxManager` (code) |
| Panel behaviour | `config/lunar/panel.php` |
| 2FA bắt buộc | `LunarPanel::forceTwoFactorAuth()` (code) |
| Admin roles | `LunarPanel::useRoleAsAdmin()` (code) |

---

## 20. Theming

### 20.1 Asset pipeline

| Asset | Nguồn | Publish | Tag |
|---|---|---|---|
| `lunar-panel.css` | `resources/dist/lunar-panel.css` (612 KB, Tailwind v4.2.0) | — (load trực tiếp từ package) | `lunarphp/panel` |
| `lunar-panel.js` | `resources/dist/lunar-panel.js` (**0 byte**) | — | — |
| `lunar-logo.svg` | `public/lunar-logo.svg` | `public/vendor/lunarpanel` | `public` |
| `lunar-logo-dark.svg` | `public/lunar-logo-dark.svg` | `public/vendor/lunarpanel` | `public` |
| `lunar-icon.png` | `public/lunar-icon.png` | `public/vendor/lunarpanel` | `public` |
| `payment_icons.svg` | `resources/icons/payment_icons.svg` | — (inline qua `File::get`) | — |

**Brand asset resolution** (`LunarPanelManager.php:235-246`):
```php
$brandAsset = function ($asset) {
    $vendorPath = 'vendor/lunarpanel/';
    if (file_exists(public_path($vendorPath.$asset))) {
        return asset($vendorPath.$asset);
    }
    $type = str($asset)->endsWith('.png') ? 'image/png' : 'image/svg+xml';
    return "data:{$type};base64,".base64_encode(file_get_contents(__DIR__.'/../public/'.$asset));
};
```
→ Cho phép override logo **không cần publish** bằng cách đặt file vào `public/vendor/lunarpanel/`.

### 20.2 Colors

| Token | Giá trị | Nơi |
|---|---|---|
| `primary` | `Color::Sky` (Filament palette) | Panel |
| `chartPrimary` | `Color::Blue` | `FilamentColor::register` |
| `chartSecondary` | `Color::Green` | `FilamentColor::register` |
| Order status colors | `config('lunar.orders.statuses.{status}.color')` → `Color::generateV3Palette(hex)`, fallback `#7C7C7C` | `Support\OrderStatus` |
| Customer status colors | `success` (new) / `gray` (returning) | `Support\CustomerStatus` |
| Transaction card colors | refund orange, intent sky, capture green, failed red | `infolists/components/transaction.blade.php` |
| Activity dot colors | created sky, updated teal, status-update purple, default gray | `livewire/components/activity-log-feed.blade.php` |

### 20.3 Font

`->font('Poppins')` — Google Fonts.

### 20.4 Layout

- **Không có topbar** (`->topbar(false)`).
- Sidebar collapsible on desktop.
- `Section`, `Grid`, `Fieldset` mặc định `columnSpanFull()`.
- `ProductResource`, `ListOrders`, `ListProducts` dùng `Width::Full`; `ManageOrder` dùng `'screen-2xl'`.

### 20.5 Custom Blade views (structure)

```
resources/views/
├── actions/
│   └── switch-variant.blade.php
├── components/
│   ├── activity-log/timeline-paginator/{index,item}.blade.php
│   ├── collections/{nested-set-item,nested-set-tree}.blade.php
│   └── products/variants/{product-option-list-values,product-options-list}.blade.php
├── forms/components/
│   ├── attribute-selector.blade.php
│   ├── media-select.blade.php
│   ├── permission-selector.blade.php
│   ├── text-input-select-affix.blade.php
│   ├── translated-text.blade.php
│   ├── vimeo.blade.php
│   └── youtube.blade.php
├── infolists/components/{livewire,timeline,transaction}.blade.php
├── livewire/components/{activity-log-feed,navigation-tree-item}.blade.php
├── partials/
│   ├── activity-log/{comment,create,tags-update,update}.blade.php
│   ├── mail/mail-preview.blade.php
│   └── orders/activity/{address,capture,email-notification,intent,refund,status-update}.blade.php
├── pdf/order.blade.php
├── resources/
│   ├── collectiongroup-resource/widgets/collection-treeview.blade.php
│   ├── order-resource/pages/manage-order.blade.php
│   ├── product-resource/widgets/product-options.blade.php
│   └── staff-resource/pages/access-control.blade.php
├── tables/components/key-value.blade.php
└── widgets/apex-chart/chart.blade.php
```

**Publish views:** `php artisan vendor:publish` → `resources/views/vendor/lunarpanel`. Override bằng cách tạo file cùng đường dẫn.

### 20.6 Translation

- Namespace `lunarpanel`.
- 30 file ngôn ngữ × 30 locale (ar, bg, de, en, es, fa, fr, hr, hu, mn, ...).
- Publish: `lang/vendor/lunarpanel`.
- Locale nào thiếu key → fallback sang key string (Laravel mặc định) hoặc sang `en` nếu có fallback locale.

---

## 21. Extensions

### 21.1 Cơ chế extension (hook system)

**Định nghĩa:** `LunarPanelManager::extensions(array $extensions)` (`:332-350`):

```php
public function extensions(array $extensions): self
{
    foreach ($extensions as $class => $extension) {
        if (! is_array($extension)) $extension = [$extension];
        $this->extensions[$class] = [
            ...$this->extensions[$class] ?? [],
            ...collect($extension)
                ->reject(fn ($e) => ! class_exists($e))   // bỏ qua class không tồn tại
                ->map(fn ($e) => app($e))                 // resolve qua container
                ->values()->toArray(),
        ];
    }
    return $this;
}
```

**Gọi hook:** `LunarPanelManager::callHook()` (`:388-400`):

```php
public function callHook(string $class, ?object $caller, string $hookName, ...$args): mixed
{
    if (isset($this->extensions[$class])) {
        foreach ($this->extensions[$class] as $extension) {
            if (method_exists($extension, $hookName)) {
                $extension->setCaller($caller);
                $args[0] = $extension->{$hookName}(...$args);   // chain: output → input của extension kế
            }
        }
    }
    return $args[0];
}
```

**Gọi từ code:** trait `CallsHooks`:
```php
protected function callLunarHook(...$args)       { return LunarPanel::callHook(static::class, $this, ...$args); }
protected static function callStaticLunarHook(...$args) { return LunarPanel::callHook(static::class, null, ...$args); }
```

**Đăng ký:** trong `PanelProvider` của app host:
```php
LunarPanel::extensions([
    ProductResource::class => MyProductResourceExtension::class,
    EditProduct::class     => [Ext1::class, Ext2::class],   // nhiều extension, chạy theo thứ tự
]);
```

### 21.2 Extension base classes (`src/Support/Extending/`)

| Class | Hook methods | Áp dụng cho |
|---|---|---|
| `BaseExtension` | `headerActions(array $actions): array` | Tất cả |
| `ResourceExtension` | `getRelations(array): array`, `extendTable(Table): Table` | Resource |
| `ListPageExtension` | `heading($title)`, `subheading($title)`, `getTabs(array)`, `relationManagers(array)` | List page |
| `CreatePageExtension` | `heading($title)`, `subheading($title)`, `formActions(array)`, `extendForm(Schema)`, `beforeCreate(array)`, `beforeCreation(array)`, `afterCreation(Model, array)` | Create page |
| `EditPageExtension` | `heading($title, Model)`, `subheading($title, Model)`, `formActions(array)`, `extendForm(Schema)`, `beforeFill(array)`, `beforeSave(array)`, `beforeUpdate(array, Model)`, `afterUpdate(Model, array)` | Edit page |
| `ViewPageExtension` | `heading($title, Model)`, `subheading($title, Model)` | View page |
| `RelationManagerExtension` | `extendForm(Schema)`, `extendTable(Table)` | RelationManager |
| `RelationPageExtension` | `extendTable(Table)`, `heading($title, Model)`, `subheading($title, Model)` | ManageRelatedRecords page |

### 21.3 Danh sách hook đầy đủ

| Hook name | Nơi gọi | Chữ ký |
|---|---|---|
| `extendForm` | `Resources/Concerns/ExtendsForms::form()`, `Pages/Concerns/ExtendsForms::form()`, `RelationManagers/ExtendsForms::form()`, `ManagesProductPricing::form()` | `(Schema) => Schema` |
| `extendTable` | `Resources/Concerns/ExtendsTables::table()`, `Pages/Concerns/ExtendsTables::table()`, `RelationManagers/ExtendsTables::table()`, `OrderItemsTable::table()` | `(Table) => Table` |
| `extendPages` | `Resources/Concerns/ExtendsPages::getPages()` | `(array) => array` |
| `getRelations` | `Resources/Concerns/ExtendsRelationManagers::getRelations()` | `(array) => array` |
| `extendSubNavigation` | `Resources/Concerns/ExtendsSubnavigation::getRecordSubNavigation()` | `(array) => array` |
| `extendsInfolist` | `Pages/Concerns/ExtendsInfolist::infolist()` | `(Schema) => Schema` |
| `heading`, `subHeading` | `Pages/Concerns/ExtendsHeadings` | `($title, ?Model)` |
| `headerActions` | `Pages/Concerns/ExtendsHeaderActions` | `(array) => array` |
| `footerWidgets` | `Pages/Concerns/ExtendsFooterWidgets` | `(array) => array` |
| `headerWidgets` | `Pages/Concerns/ExtendsHeaderWidgets` | `(array) => array` |
| `formActions` | `Pages/Concerns/ExtendsFormActions` | `(array) => array` |
| `getTabs` | `Pages/Concerns/ExtendsTabs` | `(array) => array` |
| `paginateTableQuery` | `Pages/Concerns/ExtendsTablePagination` | `(Builder, $perPage) => Builder\|Paginator` |
| `beforeCreate`, `beforeCreation`, `afterCreation` | `BaseCreateRecord` | |
| `beforeFill`, `beforeSave`, `beforeUpdate`, `afterUpdate` | `BaseEditRecord` | |
| `extendSkuValidation` | `ProductResource::getSkuValidation()` | `(array) => array` |
| `extendInfolistSchema` | `ManageOrder::getInfolistSchema()` | `(array) => array` |
| `extendInfolistAsideSchema` | `ManageOrder::getInfolistAsideSchema()` | `(array) => array` |
| `extendCustomerEntry` | `ManageOrder::getCustomerEntry()` | `(Component) => Component` |
| `extendTagsSection` | `ManageOrder::getTagsSection()` | `(Component) => Component` |
| `extendAdditionalInfoSection` | `ManageOrder::getAdditionalInfoSection()` | `(Component) => Component` |
| `extendOrderSummaryNewCustomerEntry` / `StatusEntry` / `ReferenceEntry` / `CustomerReferenceEntry` / `ChannelEntry` / `CreatedAtEntry` / `PlacedAtEntry` | `DisplaysOrderSummary` | `(Entry) => Entry` |
| `extendOrderSummarySchema` | `DisplaysOrderSummary::getOrderSummarySchema()` | `(array) => array` |
| `extendOrderSummaryInfolist` | `DisplaysOrderSummary::getOrderSummaryInfolist()` | `(Section) => Section` |
| `extendShippingAddressInfolist` / `extendBillingAddressInfolist` | `DisplaysOrderAddresses` | `(Component) => Component` |
| `extendAddressEditSchema` | `DisplaysOrderAddresses::getAddressEditSchema()` | `(array) => array` |
| `extendDeliveryInstructionsEntry` / `NotesEntry` / `SubTotalEntry` / `DiscountTotalEntry` / `ShippingBreakdownGroup` / `TaxBreakdownGroup` / `TotalEntry` / `PaidEntry` / `RefundEntry` | `DisplaysOrderTotals` | `(Component) => Component` |
| `extendOrderTotalsAsideSchema` / `extendOrderTotalsSchema` | `DisplaysOrderTotals` | `(array) => array` |
| `extendOrderTotalsInfolist` | `DisplaysOrderTotals` | `(Section) => Section` |
| `extendShippingInfolist` | `DisplaysShippingInfo` | `(Section) => Section` |
| `extendTransactionsRepeatableEntry` / `extendTransactionsInfolist` | `DisplaysTransactions` | `(Component) => Component` |
| `extendTimelineInfolist` | `DisplaysOrderTimeline` | `(Component) => Component` |
| `extendOrderLinesTableColumns` | `OrderItemsTable::getOrderLinesTableColumns()` | `(array) => array` |
| `getWidgets`, `getOverviewWidgets`, `getChartWidgets`, `getTableWidgets` | `Dashboard` | `(array) => array` |

### 21.4 Các extension point khác (không qua hook system)

| Extension point | Cơ chế | Ghi chú |
|---|---|---|
| **Resource list** | `LunarPanelManager::$resources` là `protected static` — **không có setter công khai**. Muốn thêm resource phải: (a) sửa package, (b) `LunarPanel::panel(fn (Panel $p) => $p->resources([...]))` — nhưng `defaultPanel()` đã gọi `->resources(static::getResources())` trước closure, nên closure chạy **sau** và có thể override | Closure nhận `Panel` đã cấu hình |
| **Panel tuỳ biến** | `LunarPanel::panel(fn (Panel $p) => $p->brandName(...)->colors([...]))` | Chạy sau `defaultPanel()`, trước `Filament::registerPanel()` |
| **2FA** | `forceTwoFactorAuth()`, `disableTwoFactorAuth()` | Phải gọi **trước** `register()` |
| **Admin roles** | `LunarPanel::useRoleAsAdmin('supervisor')` | Ảnh hưởng `Gate::after` bypass + options của role select |
| **Field types** | `AttributeData::registerFieldType(CoreType::class, PanelType::class)` | Thêm loại attribute mới |
| **Activity renderers** | `ActivityLog::addRender($subject, $rendererClass)` | Thêm cách hiển thị log |
| **Discount types** | Implement `LunarPanelDiscountInterface` + `Discounts::addType()` | Form + RMs + onFill/onSave tự động |
| **Model override** | `ModelManifest::register(Contract::class, MyModel::class)` | `BaseResource::getModel()` resolve interface qua container |
| **Icons** | `FilamentIcon::register([...])` | Override alias `lunar::*` |
| **Colors** | `FilamentColor::register([...])` | |
| **Navigation groups** | `LunarPanel::panel(fn ($p) => $p->navigationGroups([...]))` | |
| **Views** | Publish + override `resources/views/vendor/lunarpanel/**` | |
| **Translations** | Publish + override `lang/vendor/lunarpanel/**` | |
| **Assets** | Đặt file vào `public/vendor/lunarpanel/` | Logo/favicon override không cần code |

### 21.5 Giới hạn của extension system

1. **Không thể thêm resource/page/widget mới** qua API công khai (chỉ qua `panel()` closure hoặc sửa static array).
2. **Không thể remove** resource/page/widget.
3. **Hook chain chỉ 1 chiều** — extension sau nhận output của extension trước; không có "around" hook (không thể chặn/halt).
4. **`class_exists()` check** khi đăng ký → extension class phải autoload được tại thời điểm gọi `extensions()`.
5. **`app($extension)`** → extension có thể nhận dependency injection qua constructor.
6. **`setCaller($caller)`** → extension có thể truy cập page/resource instance qua `$this->caller` (property `protected ?object $caller`).
7. **Không có hook cho:** table columns (chỉ `extendTable`), form fields (chỉ `extendForm`), navigation items, policies, middleware.

---

## 22. Validation rules & error messages (tổng hợp)

### 22.1 Validation theo resource

| Resource | Field | Rules | Thông báo |
|---|---|---|---|
| AttributeGroup | `attributable_type` | required | mặc định Laravel |
| AttributeGroup | `name` | required, max:255 | |
| AttributeGroup | `handle` | required, max:255 | |
| AttributeGroup | `position` | numeric, min:1, max:100, required | |
| Attribute (RM) | `name` | required, max:255 | |
| Attribute (RM) | `description` | max:255 | |
| Attribute (RM) | `handle` | required, unique(attribute_type), disabled on edit | |
| Attribute (RM) | `type` | required, disabled on edit | |
| Attribute (RM) | `default_value` | rules theo field type (Dropdown: `Rule::in(lookups)`, Number: `numeric`) | |
| Brand | `name` | required, max:255 | |
| Channel | `name` | required, max:255 | |
| Channel | `handle` | required, unique, min:3, max:255 | |
| Channel | `url` | max:255 | |
| CollectionGroup | `name` | required, max:255, unique | |
| CollectionGroup | `handle` | required, unique, max:255 | |
| Currency | `name` | required, max:255 | |
| Currency | `code` | required, unique, min:3, max:3 | |
| Currency | `exchange_rate` | numeric, required | |
| Currency | `decimal_places` | numeric, required | |
| CustomerGroup | `name` | required, max:255 | |
| CustomerGroup | `handle` | required, unique, min:3, max:255 | |
| Customer | `title` | required, max:255 | |
| Customer | `first_name` | required, max:255 | |
| Customer | `last_name` | required, max:255 | |
| Customer | `company_name` | nullable, max:255 | |
| Customer | `account_ref` | nullable, max:255 | |
| Customer | `tax_identifier` | nullable, max:255 | |
| Customer Address (RM) | — | **không có rule nào** (tất cả TextInput không required) | |
| Customer User (RM) | `email` | required, email | |
| Customer User (RM) | `password` | password, min:8, required khi create, confirmed | |
| Discount | `name` | required, max:255 | |
| Discount | `handle` | required, unique, max:255 | |
| Discount | `starts_at` | required, before:ends_at | |
| Discount | `priority` | numeric, min:1, max:100 | |
| Discount | `type` | required | |
| Discount | `coupon` | unique | |
| Language | `name` | required, max:255 | |
| Language | `code` | required, min:2, max:5 | |
| Product (create) | `name` | required | |
| Product (create) | `product_type_id` | required | |
| Product (create) | `sku` | required, unique(product_variants) | |
| Product (create) | `base_price` | required, numeric, min:{1/factor}, decimal:0,{places} | |
| Product | `product_type_id` | required | |
| ProductIdentifiers | `sku` | live, unique(ignoreRecord, ignorable variant) | |
| ProductPricing | `tax_class_id` | required | |
| ProductPricing | `basePrices.*.value` | numeric | |
| ProductPricing | `basePrices.*.compare_price` | numeric | |
| ProductShipping | `dimensions.*_value` | numeric, required, min:0, max:999999.9999 | |
| ProductVariant | `name` (ManageProductVariants) | required, max:255 | |
| ProductOption | `name` | required, max:255 | |
| ProductOption | `label` | required, max:255 | |
| ProductOption | `handle` | required, max:255 | |
| ProductOption Value (RM) | `name` | required, max:255 | |
| ProductAssociation | `product_target_id` | required | |
| ProductAssociation | `type` | required | |
| Staff | `first_name` | required, max:255 | |
| Staff | `last_name` | required, max:255 | |
| Staff | `email` | email, required, unique, max:255 | |
| Staff | `password` | password, required khi create, max:255 | |
| Staff ACL | `name` (role) | unique(Role), required | |
| Tag | `value` | required, max:255 | |
| TaxClass | `name` | required, max:255 | |
| TaxRate | `name` | unique, required, max:255 | |
| TaxRate | `priority` | required, numeric, max:255 (quirk) | |
| TaxRate | `tax_zone_id` | required | |
| TaxRateAmount (RM) | `tax_class_id` | required, unique(tax_rate_id) | |
| TaxRateAmount (RM) | `percentage` | numeric, required | |
| TaxZone | `name` | required, max:255 | |
| TaxZone | `price_display` | required | |
| TaxZone | `zone_type` | required | |
| TaxZone | `zone_countries` | required (khi country) | |
| TaxZone | `zone_country` | required (khi states/postcodes) | |
| TaxZone | `zone_states` | required (khi states) | |
| TaxZone | `zone_postcodes` | required (khi postcodes) | |
| URL (RM) | `slug` | required, max:255, unique(element_type + language_id) | |
| URL (RM) | `language_id` | required | |
| Channel/CustomerGroup (RM) | `starts_at`, `ends_at` | — | |
| PriceBreak (RM) | `currency_id` | required | |
| PriceBreak (RM) | `customer_group_id` | — (nullable) | |
| PriceBreak (RM) | `min_quantity` | numeric, default 2, min:2, required, custom unique | "Customer Group and Minimum Quantity must be unique." |
| PriceBreak (RM) | `price` | numeric, required | |
| PriceBreak (RM) | `compare_price` | numeric | |
| CustomerGroupPricing (RM) | `currency_id` | required | |
| CustomerGroupPricing (RM) | `customer_group_id` | required, unique(currency + min_quantity 1 + priceable) | |
| CustomerGroupPricing (RM) | `price` | numeric, required | |
| CustomerGroupPricing (RM) | `compare_price` | numeric | |
| Media (RM) | `media` | required, image editor | |
| Media (RM) | `custom_properties.name` | max:255 | |
| Order capture | `transaction` | required | |
| Order capture | `amount` | required, numeric, min:1/factor | |
| Order capture | `confirm` | custom rule → "Confirmation required" | |
| Order refund | `transaction` | required | |
| Order refund | `amount` | required, numeric, min:1/factor | |
| Order refund | `notes` | max:255 | |
| Order refund | `confirm` | custom rule → "Confirmation required" | |
| Order address | `first_name` | required, max:255 | |
| Order address | `line_one` | required, max:255 | |
| Order address | `city` | required, max:255 | |
| Order address | `country_id` | required | |
| Order address | `last_name`, `company_name`, `tax_identifier`, `contact_phone`, `contact_email`, `line_two`, `line_three`, `state`, `postcode` | max:255 | |
| Order status | `status` | required | |
| ProductOptionsWidget | `configuredOptions` | array | |
| ProductOptionsWidget | `configuredOptions.*.value` | required, string | |
| ProductOptionsWidget | `configuredOptions.*.option_values.*.value` | required, string | |
| ActivityLogFeed | `comment` | required | |

### 22.2 Thông báo lỗi/nghiệp vụ (không phải validation)

| Ngữ cảnh | Loại | Message key | Nội dung (en) |
|---|---|---|---|
| Xoá AttributeGroup còn attribute | warning | `attributegroup.action.delete.notification.error_protected` | — |
| Xoá Brand còn product | warning | `brand.action.delete.notification.error_protected` | — |
| Xoá CollectionGroup còn collection | warning | `collectiongroup.action.delete.notification.error_protected` | — |
| Xoá CustomerGroup còn customer | warning | `customergroup.action.delete.notification.error_protected` | — |
| Xoá ProductType còn product | warning | `producttype.action.delete.notification.error_protected` | — |
| Xoá TaxClass còn variant | danger | `taxclass.delete.error.title` / `.body` | — |
| Xoá Collection còn children | danger | `actions.collections.delete.notifications.cannot_delete.title` / `.body` | "Cannot Delete" / "This collection has child collections and cannot be deleted." |
| Reorder collection lỗi | danger | `components.collection-tree-view.notifications.node-expanded.danger` | "Unable to load collections" |
| Reorder collection OK | success | `components.collection-tree-view.notifications.collections-reordered.success` | "Collections Reordered" |
| Capture thành công | success | `order.action.capture_payment.notification.success` | "Capture successful" |
| Capture thất bại | danger (title = `$response->message`) | `order.action.capture_payment.notification.error` | "There was a problem with the capture" |
| Refund thành công | success | `order.action.refund_payment.notification.success` | "Refund successful" |
| Refund thất bại | danger (title = `$response->message`) | `order.action.refund_payment.notification.error` | "There was a problem with the refund" |
| Cập nhật status | success | `actions.orders.update_status.notification.label` | "Order status updated" |
| Cập nhật status (EditOrder) | success | `order.action.update_status.notification` | "Order status updated" |
| Download PDF | success | `order.action.download_order_pdf.notification` | "Order PDF downloading" |
| Lưu address | success | `order.action.edit_address.notification.{type}_address.saved` | "Shipping address saved" / "Billing address saved" |
| Address lỗi type | failure | `order.action.edit_address.notification.error` | "Error" |
| Thêm comment | success | `components.activity-log.notification.comment_added` | "Comment added" |
| Lưu variant options | success | `productoption.widgets.product-options.notifications.save-variants.success.title` | — |
| ACL cập nhật | success | `staff.acl.notification.updated` | "Updated" |
| ACL lỗi chung | danger | `staff.acl.notification.error` | "Error" |
| ACL role không đăng ký | danger | `staff.acl.notification.no-role` | "Role not registered in Lunar" |
| ACL permission không đăng ký | danger | `staff.acl.notification.no-permission` | "Permission not registered in Lunar" |
| ACL cả hai | danger | `staff.acl.notification.no-role-permission` | "Role and Permission not registered in Lunar" |
| Attach product vào brand | success | `brand.pages.products.actions.attach.notification.success` | — |
| Detach product khỏi brand | success | `brand.pages.products.actions.detach.notification.success` | — |
| Command email invalid | console | — | "The email address must be valid." |
| Command email trùng | console | — | "A user with this email address already exists" |
| `TextInputSelectAffix` sai type | exception | — | `RuntimeException('Passed component must be of type Select')` |
| `PermissionSelector` record thiếu trait | exception | — | `Exception('Not implemented \Spatie\Permission\Traits\HasRoles')` |
| PDF signature sai | HTTP | — | `abort(401)` |
| ListCollections bị chặn | HTTP | — | `abort(404)` |
| Page không có quyền | HTTP | — | `abort_unless(hasPermission, 403)` |

---

## 23. Mermaid diagrams

### 23.1 Sequence — Admin login

```mermaid
sequenceDiagram
    autonumber
    actor S as Staff
    participant B as Browser
    participant P as Filament Panel (id=lunar)
    participant A as Authenticate middleware
    participant G as Guard "staff"
    participant DB as staff table
    participant T as TOTP App Auth
    participant D as Dashboard

    S->>B: GET /lunar
    B->>P: request
    P->>A: authMiddleware
    A->>G: check()
    G->>DB: session lookup
    DB-->>G: null
    G-->>A: unauthenticated
    A-->>B: 302 /lunar/login

    S->>B: POST /lunar/login (email, password, remember)
    B->>P: Livewire login form
    P->>G: attempt(credentials)
    G->>DB: Staff::where(email)->first()
    DB-->>G: Staff record
    G->>G: Hash::check(password, staff.password)
    alt password sai
        G-->>P: false
        P-->>B: validation error "These credentials do not match our records."
    else password đúng
        G->>G: session regenerate + login
        G-->>P: authenticated
        alt 2FA bật (AppAuthentication)
            P-->>B: redirect /lunar/multi-factor-authentication
            S->>B: nhập TOTP code
            B->>P: verify
            P->>T: validate secret + code
            T-->>P: ok
        end
        P->>P: Staff::canAccessPanel() => true
        P->>D: load Dashboard
        D->>D: getWidgets() qua hooks
        D-->>B: HTML + 7 widgets (poll 60s)
    end
```

### 23.2 Sequence — Product create + publish

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant LP as ListProducts
    participant PR as ProductResource
    participant DB as Database
    participant EP as EditProduct
    participant AT as Attributes component
    participant AD as AttributeData
    participant PV as ProductOptionsWidget

    A->>LP: click "Create"
    LP->>PR: createActionFormInputs()
    PR-->>LP: [name, product_type_id, sku, base_price]
    A->>LP: submit
    LP->>LP: validate (required, unique sku, decimal base_price)
    LP->>DB: BEGIN
    LP->>DB: INSERT products (status=draft, product_type_id, attribute_data.name)
    LP->>DB: INSERT product_variants (tax_class_id=default, sku)
    LP->>DB: INSERT prices (min_quantity=1, currency=default, price=int(base*factor))
    LP->>DB: COMMIT
    LP-->>A: 302 /lunar/products/{id}/edit

    A->>EP: load Basic Information
    EP->>AT: schema(closure)
    AT->>DB: SELECT attributes WHERE attribute_type=product AND id IN (productType->productAttributes())
    AT->>DB: SELECT attribute_groups WHERE attributable_type=product
    AT->>AD: getFilamentComponent(attribute) per field
    AD-->>AT: component (TranslatedText/Text/Number/Toggle/...)
    EP-->>A: form

    A->>EP: sửa name/description, chọn brand, tags
    A->>EP: Save
    EP->>EP: mutateFormDataBeforeSave
    EP->>AT: dehydrate → attribute_data (FieldType instances)
    EP->>DB: UPDATE products
    EP->>EP: afterSave() → sync_with_search(product)
    EP-->>A: success

    A->>PV: mở tab Variants
    PV->>DB: SELECT product_options + values (có variant)
    PV->>PV: mapVariantPermutations(fillMissing=false)
    A->>PV: Configure Options → add option + values
    A->>PV: Update → updateConfiguredOptions()
    PV->>PV: validate + mapVariantPermutations(fillMissing=true)
    A->>PV: Save Variants
    PV->>DB: BEGIN
    PV->>DB: INSERT product_options / product_option_values (mới)
    loop mỗi permutation
        PV->>DB: replicate variant + basePrice (hoặc update)
        PV->>DB: UPDATE product_variants (sku, stock)
        PV->>DB: UPDATE prices (price=int(price*factor))
        PV->>DB: sync product_variant_values
    end
    PV->>DB: sync product_product_option (position)
    PV->>DB: DELETE variants không còn
    PV->>DB: COMMIT
    PV->>PV: dispatch ProductVariantOptionsUpdated

    A->>EP: header "Update Status"
    EP->>EP: Radio status = published
    EP->>DB: UPDATE products SET status=published
    EP->>EP: reload → Shout warnings nếu thiếu channel/customer group
    EP-->>A: product published
```

### 23.3 Sequence — Order capture

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant MO as ManageOrder
    participant TR as Transaction (model)
    participant PM as PaymentManager / driver
    participant DB as Database
    participant AL as ActivityLogFeed

    A->>MO: mở /lunar/orders/{id}
    MO->>DB: SELECT transactions (order_id)
    MO->>MO: computed intents / charges / refunds / totals / paymentStatus
    MO->>MO: requiresCapture = intents>0 && captures==0
    MO-->>A: Shout "requires_capture" + nút "Capture Payment"

    A->>MO: click Capture Payment
    MO->>MO: schema: transaction (default intent đầu), amount (default total), confirm
    A->>MO: chọn transaction, nhập amount, bật confirm
    MO->>MO: validate (required, numeric, min 1/factor, confirm===true)
    alt confirm != true
        MO-->>A: "Confirmation required"
    else hợp lệ
        MO->>TR: Transaction::findOrFail(transaction)
        MO->>TR: capture(bcmul(amount, currency.factor))
        TR->>PM: driver->capture(...)
        PM-->>TR: PaymentAttemptResponse
        alt success = false
            TR-->>MO: response (success=false, message)
            MO->>MO: failureNotification(title=response.message)
            MO->>MO: $action->failure(); $action->halt()
            MO-->>A: "There was a problem with the capture"
        else success = true
            TR->>DB: INSERT transactions (type=capture, success=true, amount)
            TR-->>MO: response (success=true)
            MO->>MO: $action->success()
            MO-->>A: "Capture successful"
            MO->>MO: recompute captureTotal / paymentStatus
            MO-->>A: Shout requires_capture ẩn, status → captured
        end
    end

    A->>MO: Update Status
    MO->>DB: UPDATE orders SET status=...
    MO->>AL: dispatchActivityUpdated() → $refresh
    AL->>DB: SELECT activities (subject=order) order by id desc, paginate 10
    AL-->>A: timeline mới
```

### 23.4 Sequence — Discount create

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant LD as ListDiscounts
    participant DR as DiscountResource
    participant ED as EditDiscount
    participant DT as DiscountType (AmountOff/BuyXGetY/custom)
    participant DB as Database

    A->>LD: click "Create"
    LD->>DR: getNameFormComponent / getHandleFormComponent / getStartsAt / getEndsAt / getDiscountTypeFormComponent
    DR-->>LD: schema
    A->>LD: nhập name → blur → handle = Str::slug(name)
    A->>LD: chọn starts_at, ends_at, type
    LD->>LD: validate (name required, handle unique, starts_at required+before ends_at, type required)
    LD->>DB: INSERT discounts
    LD-->>A: 302 /lunar/discounts/{id}

    A->>ED: mở Basic Information
    ED->>DR: getDefaultForm(schema)
    DR->>DT: Discounts::getTypes() → filter implements LunarPanelDiscountInterface
    DR-->>ED: sections (main, conditions, buy_x_get_y, amount_off, dynamic)
    ED->>ED: mutateFormDataBeforeFill → $type->lunarPanelOnFill($data)
    ED-->>A: form

    A->>ED: chọn type = AmountOff
    ED->>ED: Section amount_off visible
    A->>ED: bật fixed_value → hiện fixed_values per currency
    A->>ED: nhập percentage HOẶC fixed_values
    A->>ED: nhập coupon, max_uses, max_uses_per_user, min_prices
    A->>ED: Save
    ED->>ED: mutateFormDataBeforeSave
    alt type implements LunarPanelDiscountInterface
        ED->>DT: lunarPanelOnSave($data)
    else
        ED->>ED: min_prices[code] = int(round(value * factor))
        ED->>ED: fixed_values[code] = int(round(value * factor))
    end
    ED->>DB: UPDATE discounts (data json)
    ED-->>A: success

    A->>ED: subnav "Limitations"
    ED->>ED: ManageDiscountLimitations (form rỗng)
    A->>ED: Attach Collection + type=limitation
    ED->>DB: INSERT collection_discount (type, position?)
    A->>ED: Add Product (MorphToSelect)
    ED->>DB: INSERT discountables (type=limitation, discountable_type=product)
    A->>ED: subnav "Availability"
    A->>ED: Attach Channel + enabled
    ED->>DB: INSERT channel_discount (enabled, starts_at, ends_at)
```

### 23.5 Sequence — Media upload

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant MP as ManageProductMedia
    participant MRM as MediaRelationManager
    participant FU as FileUpload (imageEditor)
    participant ML as Spatie MediaLibrary
    participant FS as Filesystem
    participant DB as Database

    A->>MP: mở /lunar/products/{id}/media
    MP->>MP: getRegisteredMediaCollections() → 1 RM per collection
    MP-->>A: tabs (mỗi collection 1 tab)

    A->>MRM: click "Create Media"
    MRM-->>A: form (custom_properties.name, custom_properties.primary, media)
    A->>FU: chọn file ảnh
    FU->>FU: imageEditor (crop, aspect 16:9 / 4:3 / 1:1 / free)
    FU->>FU: storeFiles(false) → TemporaryUploadedFile (chưa lưu)
    A->>MRM: submit
    MRM->>MRM: validate (media required, name max 255)
    MRM->>ML: addMediaFromString($data['media']->get())
    ML->>FS: ghi file gốc (preservingOriginal)
    ML->>ML: usingFileName(clientOriginalName)
    ML->>ML: withCustomProperties(name, primary)
    ML->>ML: toMediaCollection(collection)
    ML->>DB: INSERT media (model_type, model_id, collection_name, file_name, custom_properties, order_column)
    ML->>ML: dispatch conversions (small, ...) theo StandardMediaDefinitions
    MRM->>MRM: after → ModelMediaUpdated::dispatch(product)
    MRM-->>A: success + row mới trong table

    opt Đổi primary
        A->>MRM: toggle primary trên row
        MRM->>DB: UPDATE media SET custom_properties.primary = true
        Note over MRM: KHÔNG tự clear primary của media khác
    end

    opt Reorder
        A->>MRM: kéo thả
        MRM->>DB: UPDATE media SET order_column
    end

    opt Xoá
        A->>MRM: Delete
        MRM->>ML: delete media (Spatie xoá file + DB)
        MRM->>MRM: after → ModelMediaUpdated::dispatch(product)
    end
```

### 23.6 Sequence — Settings save (ví dụ TaxZone)

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant TZ as TaxZoneResource
    participant ETZ as EditTaxZone
    participant C as Country/State models
    participant DB as Database

    A->>TZ: mở /lunar/tax-zones/{id}/edit
    ETZ->>ETZ: fill form từ record
    ETZ->>DB: loadMissing countries.country / states.state / postcodes
    ETZ->>ETZ: loadStateFromRelationshipsUsing (iso3 / code / join newline)
    ETZ-->>A: form

    A->>ETZ: đổi zone_type = postcodes
    ETZ->>ETZ: zone_countries hidden, zone_country visible, zone_postcodes visible
    A->>ETZ: chọn zone_country = US
    A->>ETZ: nhập postcodes (mỗi dòng 1)
    A->>ETZ: Save
    ETZ->>ETZ: validate (name required, price_display required, zone_type required, zone_country required, zone_postcodes required)
    ETZ->>DB: UPDATE tax_zones (name, price_display, active, default, zone_type)
    ETZ->>TZ: saveRelationshipsUsing(zone_postcodes)
    TZ->>TZ: syncCountries(record, [zone_country])
    TZ->>DB: INSERT tax_zone_countries (country_id) chưa có
    TZ->>DB: DELETE tax_zone_countries NOT IN [zone_country]
    TZ->>TZ: syncPostcodes(record, countryId, postcodes)
    TZ->>TZ: explode("\n"), str_replace(' ', ''), unique, filter
    TZ->>DB: DELETE tax_zone_postcodes WHERE tax_zone_id
    TZ->>DB: INSERT tax_zone_postcodes (country_id, postcode)
    TZ->>DB: DELETE tax_zone_states WHERE tax_zone_id
    ETZ-->>A: success, redirect /lunar/tax-zones
```

### 23.7 Flowchart — Navigation resolution

```mermaid
flowchart TD
    A[Panel boot: LunarPanel::register] --> B[defaultPanel]
    B --> C[resources: 21 class tĩnh]
    B --> D[pages: Dashboard]
    B --> E[widgets: 7 dashboard]
    B --> F[discoverClusters: Taxes]
    B --> G[discoverLivewireComponents + 2 explicit]
    C --> H[Filament build navigation]
    H --> I{Với mỗi resource<br/>registerNavigationItems}
    I --> J{static::$permission null?}
    J -- có --> K[hasPermission = true]
    J -- không --> L[user = Filament::auth()->user]
    L --> M{user->can permission?}
    M -- không --> N[KHÔNG đăng ký nav item]
    M -- có --> K
    K --> O[parent::registerNavigationItems]
    O --> P[getNavigationGroup]
    P --> Q{group label}
    Q -- Catalog --> R[nhóm Catalog, sort theo navigationSort]
    Q -- Sales --> S[nhóm Sales, sort theo navigationSort]
    Q -- Settings --> T[nhóm Settings, collapsed]
    Q -- null --> U[item cấp 1]
    T --> V{resource có $cluster?}
    V -- Taxes --> W[nằm trong cluster Taxes, sort 5]
    V -- không --> X[item trực tiếp trong Settings]
    R --> Y[Sidebar render]
    S --> Y
    W --> Y
    X --> Y
    U --> Y
    Y --> Z{Badge?}
    Z -- OrderResource --> Z1[count orders status in order_count_statuses]
    Z -- StaffResource --> Z2[count staff]
    Z -- không --> Z3[none]
    Z1 --> AA[Sidebar hoàn chỉnh]
    Z2 --> AA
    Z3 --> AA
```

### 23.8 Flowchart — Permission check

```mermaid
flowchart TD
    A[Request tới /lunar/...] --> B{Authenticate middleware}
    B -- chưa login --> C[302 /lunar/login]
    B -- đã login --> D{Page/Resource canAccess}
    D --> E[BaseResource::can action, record]
    E --> F{static::$permission null?}
    F -- có --> G[return true]
    F -- không --> H[user->can permission]
    H --> I[Gate::check]
    I --> J{Gate::after hook:<br/>ability khớp permission handle?}
    J -- không khớp --> K[Gate xử lý bình thường<br/>không có policy → false]
    J -- khớp --> L{user->admin === true?}
    L -- có --> M[return true]
    L -- không --> N{user->hasPermissionTo ability?}
    N -- có --> O[return true]
    N -- không --> P[return false]
    G --> Q{canAccess = true?}
    O --> Q
    M --> Q
    K --> Q
    P --> Q
    Q -- không --> R[403 Forbidden]
    Q -- có --> S{BasePage / BaseDashboard?}
    S -- có --> T[mount: abort_unless hasPermission, 403]
    S -- không --> U[render page]
    T --> U
```

### 23.9 Flowchart — Product form save

```mermaid
flowchart TD
    A[Admin bấm Save trên EditProduct] --> B[BaseEditRecord::mutateFormDataBeforeFill? không, đây là save]
    B --> C[mutateFormDataBeforeSave]
    C --> D[callLunarHook beforeSave]
    D --> E[handleRecordUpdate]
    E --> F[callLunarHook beforeUpdate data, record]
    F --> G[parent::handleRecordUpdate]
    G --> H[Filament: fill record với data rồi save]
    H --> I{Attributes component dehydrate}
    I --> J[Với mỗi attribute field:<br/>mutateDehydratedStateUsing]
    J --> K{state instanceof FieldType?}
    K -- có --> L[giữ nguyên]
    K -- không --> M{attribute->type == TranslatedText?}
    M -- có --> N[normalizeTranslatedTextValueForStorage<br/>array → Tiptap HTML]
    M -- không --> O[giữ raw]
    N --> P[new attribute->type + setValue]
    O --> P
    L --> Q[attribute_data map handle → FieldType]
    P --> Q
    Q --> R[Attributes::mutateRelationshipDataBeforeSaveUsing<br/>→ attribute_data = data]
    R --> S[Model HasAttributes setter → JSON column]
    S --> T[record->save]
    T --> U[callLunarHook afterUpdate record, data]
    U --> V[afterSave → sync_with_search record]
    V --> W{model dùng trait Searchable?}
    W -- có --> X[model->searchable]
    W -- không --> Y{ProductVariant?}
    Y -- có --> Z[product->searchable]
    Y -- không --> AA{Address?}
    AA -- có --> AB[customer->searchable]
    AA -- không --> AC{is_lunar_user?}
    AC -- có --> AD[loop customers → searchable]
    AC -- không --> AE[bỏ qua]
    X --> AF[success notification + redirect/refresh]
    Z --> AF
    AB --> AF
    AD --> AF
    AE --> AF
```

### 23.10 ER diagram — Admin tables

```mermaid
erDiagram
    STAFF {
        bigint id PK
        boolean admin "default false, indexed"
        varchar first_name "indexed (renamed from firstname)"
        varchar last_name "indexed (renamed from lastname)"
        varchar email UK
        timestamp email_verified_at
        varchar password
        text app_authentication_secret "nullable (renamed from two_factor_secret)"
        text app_authentication_recovery_codes "nullable (renamed)"
        varchar remember_token
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "softDeletes"
    }

    PERMISSIONS {
        bigint id PK
        varchar name
        varchar guard_name
        timestamp created_at
        timestamp updated_at
    }

    ROLES {
        bigint id PK
        varchar name
        varchar guard_name
        timestamp created_at
        timestamp updated_at
    }

    MODEL_HAS_PERMISSIONS {
        bigint permission_id FK
        varchar model_type
        bigint model_id
    }

    MODEL_HAS_ROLES {
        bigint role_id FK
        varchar model_type
        bigint model_id
    }

    ROLE_HAS_PERMISSIONS {
        bigint permission_id FK
        bigint role_id FK
    }

    ACTIVITY_LOG {
        bigint id PK
        varchar log_name "indexed"
        text description
        varchar subject_type "nullable"
        bigint subject_id "nullable"
        varchar causer_type "nullable"
        bigint causer_id "nullable"
        json properties "nullable"
        varchar event "nullable"
        varchar batch_uuid "nullable"
        timestamp created_at
        timestamp updated_at
    }

    MEDIA {
        bigint id PK
        varchar model_type
        bigint model_id
        varchar uuid "nullable"
        varchar collection_name
        varchar name
        varchar file_name
        varchar mime_type "nullable"
        varchar disk
        varchar conversions_disk "nullable"
        bigint size
        json manipulations "nullable"
        json custom_properties "nullable"
        json generated_conversions "nullable"
        json responsive_images "nullable"
        int order_column "nullable"
        timestamp created_at
        timestamp updated_at
    }

    STAFF ||--o{ MODEL_HAS_ROLES : "has roles"
    STAFF ||--o{ MODEL_HAS_PERMISSIONS : "has direct permissions"
    ROLES ||--o{ MODEL_HAS_ROLES : ""
    ROLES ||--o{ ROLE_HAS_PERMISSIONS : ""
    PERMISSIONS ||--o{ ROLE_HAS_PERMISSIONS : ""
    PERMISSIONS ||--o{ MODEL_HAS_PERMISSIONS : ""
    STAFF ||--o{ ACTIVITY_LOG : "causer"
    STAFF ||--o{ MEDIA : "model (không dùng cho staff)"
```

**Ghi chú ER:**

- Tất cả bảng dùng prefix `config('lunar.database.table_prefix')` (mặc định rỗng).
- `activity_log` và `media` do Spatie quản lý (migrations ở core, không ở admin).
- `staff` là bảng **duy nhất** do admin package tạo (cùng `permission_tables`).
- Không có FK constraint giữa `activity_log`/`media` và `staff` (quan hệ polymorphic mềm).
- `guard_name` luôn = `'staff'` cho mọi role/permission do admin tạo.
- `model_type` trong `model_has_roles`/`model_has_permissions` = `'staff'` (nhờ `Relation::morphMap(['staff' => Staff::class])`).

---

## 24. Edge cases

### 24.1 Thiếu permission

| Tình huống | Hành vi | Nguồn |
|---|---|---|
| User không có permission của resource | Nav item **không được đăng ký**; truy cập URL trực tiếp → `canAccess` false → **403** | `BaseResource::registerNavigationItems()`, `can()` |
| User không có permission của page | `mount()` → `abort_unless(hasPermission, 403)` | `BasePage::mount()`, `BaseDashboard::mount()` |
| User có `settings` nhưng không có `settings:core` | Vào được Settings group (thấy Tags, Product Options, Activity) nhưng không thấy Channels/Currencies/Languages/CustomerGroups/Taxes | Resource-level permission |
| User có `catalog:manage-products` | Thấy Products, Product Types, Brands; **không** thấy Collections/Collection Groups | |
| User là `admin = true` | **Bypass mọi permission** qua `Gate::after` | `LunarPanelProvider:148-154` |
| User có role `admin` (không phải cột `admin`) | Chỉ bypass nếu role đó nằm trong `LunarAccessControl::getAdmin()` (default `['admin']`) | `Manifest::getAdmin()` |
| `useRoleAsAdmin('supervisor')` | Role `supervisor` cũng bypass | |
| User không có role & không có permission | `hasPermissionTo` → false → 403 | |
| `Gate::after` trả `null` (ability không khớp permission) | Gate fallback → không có policy → **false** | |
| Staff edit form: user không phải admin | Select roles **loại bỏ** role admin khỏi options | `StaffResource:119-126` |
| ACL page: role admin | Không hiển thị trong ma trận (`getRolesProperty` reject admin) | `AccessControl:152-157` |

### 24.2 Bản ghi đã bị xoá

| Tình huống | Hành vi | Nguồn |
|---|---|---|
| Product bị xoá mềm | Vẫn hiện trong list (bỏ `SoftDeletingScope`), status badge = `deleted` (danger), có thể Restore/ForceDelete | `ProductResource:440-447`, `:316-328` |
| Channel bị xoá mềm | Vẫn hiện, filter `TrashedFilter` để lọc | `ChannelResource:166-172` |
| Resource khác bị xoá mềm | Không hiện (mặc định Filament loại `deleted_at != null`) | |
| Truy cập URL của record đã xoá cứng | Filament `resolveRecord` → **404** | |
| Truy cập URL của record đã xoá mềm (Product) | Vẫn load được (bỏ global scope) → có thể edit/restore | |
| Relation manager trỏ tới record đã xoá | `whereHas('discountable')` → **row bị ẩn** khỏi table (không lỗi) | Discount RMs |
| `Media` record đã xoá nhưng pivot còn | `images` relation trả về media đã xoá → có thể lỗi khi `getUrl()` | Variant media |
| `Collection` cha bị xoá | Nested set `children` mất parent → cây hiển thị sai | `CollectionTreeView` |
| `Price` của variant bị xoá | `ProductOptionsWidget::mapVariantPermutations` → `price = 0`; `saveVariantsAction` → `$basePrice` null → **fatal** | `ProductOptionsWidget:266, 430` |
| `Transaction` bị xoá | `availableToRefund` tính lại → có thể âm → `canBeRefunded` false | |

### 24.3 Concurrent edit

| Tình huống | Hành vi | Rủi ro |
|---|---|---|
| 2 admin sửa cùng 1 product | **Không có optimistic locking.** Save sau ghi đè save trước. | Mất dữ liệu |
| 2 admin sửa cùng 1 order status | Tương tự; activity log ghi cả 2 lần | |
| 2 admin cùng `saveVariantsAction` | Cả 2 chạy transaction; variant có thể bị nhân đôi hoặc xoá nhầm | Cao |
| 2 admin cùng capture 1 payment | Cả 2 gọi `$transaction->capture()`; driver có thể tạo 2 capture | Tuỳ driver |
| 2 admin cùng refund | `availableToRefund` tính tại thời điểm load; cả 2 có thể refund vượt số đã capture | Cao |
| `ProductOptionsWidget` state giữ trong memory | Nếu admin khác sửa variant trong lúc widget đang mở → save ghi đè | |
| `CollectionTreeView::sort()` | DB transaction nhưng không lock; 2 admin kéo thả cùng lúc → nested set có thể hỏng | |
| `TaxZone` sync | `syncCountries`/`syncStates`/`syncPostcodes` không lock; 2 admin cùng save → duplicate hoặc mất | |
| Filter `persistFiltersInSession` (Order) | Filter lưu theo session, không theo user → 2 tab khác filter | Nhầm lẫn |

### 24.4 Media upload failure

| Tình huống | Hành vi | Nguồn |
|---|---|---|
| File quá lớn (vượt `upload_max_filesize`) | Filament validate `maxSize` nếu cấu hình; mặc định không giới hạn → PHP error | |
| MIME không phải ảnh | `FileUpload` không khai báo `acceptedFileTypes` → **chấp nhận mọi file**; `imageEditor()` có thể lỗi | `MediaRelationManager:48-60` |
| Disk hết chỗ / quyền ghi | Exception từ Spatie → Filament hiện 500 hoặc validation error | |
| Conversion fail (thiếu GD/Imagick) | Media vẫn lưu; `hasGeneratedConversion('small')` false → fallback `getUrl()` gốc hoặc `''` | `MediaRelationManager:77-79` |
| Upload variant media: hết media để attach | `Shout` "There are no product images available to attach" + Select disabled | `ManageVariantMedia:110-136` |
| Upload variant media: chọn media đã attach | Select chỉ liệt kê media chưa attach → không thể | |
| Xoá media đang là primary | Không có logic chọn primary mới → product có thể không có thumbnail | |
| Nhiều media cùng `primary = true` | Product table `filterMediaUsing` lấy **tất cả** media primary, `limit(1)` → hiển thị media đầu tiên | `ProductResource:332` |
| Media file bị xoá khỏi storage thủ công | `getUrl()` trả URL 404; `hasGeneratedConversion` có thể true nhưng file không tồn tại | |
| `addMediaFromString` với file rỗng | Spatie có thể throw `FileDoesNotExist` | |

### 24.5 Attribute type mismatch

| Tình huống | Hành vi | Nguồn |
|---|---|---|
| `attribute_data` chứa `Text` nhưng Attribute type đổi sang `TranslatedText` | `formatStateUsing` unwrap → string; `normalizeTranslatedTextValue` gán vào default lang → hiển thị được; save → wrap TranslatedText | `AttributeData:173-199` |
| `attribute_data` chứa `TranslatedText` nhưng Attribute type đổi sang `Text` | `formatStateUsing` unwrap → array; `TextInput` nhận array → **lỗi render/validate** | |
| Attribute type = `Text` và `configuration.richtext = true` | `RichEditor` render; value là string HTML → OK | |
| Attribute type = `TranslatedText` và `richtext = true` | `TranslatedRichEditor`; value array `[lang => html]` → OK | |
| Attribute `required = true` nhưng chưa có giá trị | `required()` trên component → validation fail | |
| Attribute type không có trong `$fieldTypes` map | Fallback `TextField` → `TextInput` | `AttributeData:47-49` |
| Attribute `Dropdown` với `lookups` không phải array | `mutateConfigurationForForm` trả nguyên config; `Select->options` nhận non-array → lỗi | `Dropdown:36-42` |
| Attribute `Number` với `configuration.min = 0` | `if ($min)` → 0 falsy → **không set minValue** | `Number:40-46` |
| Attribute `File` với `multiple = false` nhưng value là array | `FileUpload` single nhận array → lỗi | |
| `AttributeSelector` state chứa attribute của type khác | `saveRelationshipsUsing` giữ lại attribute khác type → không mất dữ liệu | `AttributeSelector:47-58` |
| `AttributeSelector::getInValidationRuleValues()` trả null | Rule `in` bị tắt → có thể lưu attribute id không hợp lệ | `AttributeSelector:98-101` |
| Product không có `product_type_id` | `Attributes` fallback `ProductType::first()->id` → có thể **null** → `ProductType::find(null)` → null → `->productAttributes()` fatal | `Attributes:123-128` |
| Không có `ProductType` nào trong DB | `ProductType::first()->id` → **null pointer** | `Attributes:123` |
| Attribute `name` không tồn tại | `ListProducts::createRecord` → `Attribute::...->first()->type` → **null pointer** | `ListProducts:54-59` |
| Attribute `name` type = `Text` nhưng form dùng `TranslatedText` | `getBaseNameFormComponent` chọn đúng theo type → OK | `ProductResource:228-243` |

### 24.6 Price missing

| Tình huống | Hành vi | Nguồn |
|---|---|---|
| Variant không có `Price` | `PricingManager::get()` → `MissingCurrencyPriceException` (storefront); admin: `basePrices->first()` → null → `price = 0` | |
| `ProductOptionsWidget` variant mới không có base price | `$basePrice->price = ...` → **fatal error** (null) | `ProductOptionsWidget:430` |
| `ManageProductPricing` không có price cho currency enabled | `getBasePrices()` sinh giá mới từ default × exchange_rate; nếu **không có default currency price** → `$defaultCurrencyPrice['value'] ?? 0` → 0 | `ManagesProductPricing:230-249` |
| Không có `Currency::getDefault()` | `getBasePriceFormComponent()` → `$currency->code` → **null pointer** | `ProductResource:218-226` |
| Không có `Currency::getDefault()` | `ListProducts::createRecord` → `$currency->id` → **null pointer** | `ListProducts:52` |
| `Currency` không enabled | Không xuất hiện trong `getBasePrices()` (chỉ `whereEnabled(true)`) → không sửa được giá cho currency đó | |
| `sync_prices = true` | Input price **disabled**; giá sync theo default currency | `ManagesProductPricing:133, 166` |
| `compare_price` null | `$price->compare_price->decimal(...)` → **null pointer** nếu `compare_price` không được cast thành Price | `ManagesProductPricing:218-219` |
| Price break `min_quantity = 1` | Không hiện trong `PriceRelationManager` (filter `> 1`); hiện trong `CustomerGroupPricingRelationManager` (filter `= 1` + `customer_group_id != null`) | |
| Price break trùng `(currency, customer_group, min_quantity)` | Custom validation fail "Customer Group and Minimum Quantity must be unique." | `PriceRelationManager:72-93` |
| Customer group price trùng | `unique` rule fail (message mặc định) | `CustomerGroupPricingRelationManager:65-76` |
| Discount `min_prices` cho currency không enabled | `EditDiscount::mutateFormDataBeforeSave` skip (`if (! $currency) continue`) → giá trị decimal được lưu nguyên (không nhân factor) → **sai đơn vị** | `EditDiscount:64-73` |
| Discount `fixed_values` cho currency không enabled | Như trên | `EditDiscount:75-84` |

### 24.7 Các edge case khác

| Tình huống | Hành vi | Nguồn |
|---|---|---|
| `EditProduct` `update_status` không dispatch event | Không có `sync_with_search`, không có activity log | `EditProduct:38-56` |
| `edit_tags` action trên order | **Body bị comment out** → không lưu gì, không thông báo | `ManageOrder:355-357` |
| `CollectionGroupResource` không có route `create` | Không thể tạo Collection Group từ UI | `CollectionGroupResource:142-148` |
| `OrderResource` không có route `create` | Không thể tạo Order từ admin | `OrderResource:205-213` |
| `ManageBuyXGetYDiscount` không có route | Dead code | `DiscountResource:450-458` |
| `CurrencyResource` không có recordActions | Bảng chỉ đọc | `CurrencyResource:131-156` |
| `ProductVariantResource` table rỗng | Không có cột/action | `ProductVariantResource:312-328` |
| `ManageProductVariants` table rỗng | Bảng variant do widget render | `ManageProductVariants:70-73` |
| `ProductResource::getSkuTableColumn` mutate `$record->variants` | Side effect trên model instance | `ProductResource:382-384` |
| `ProductResource::getGlobalSearchResultDetails` | `variants->first()->getIdentifier()` → **null pointer** nếu product không có variant | `ProductResource:458-464` |
| `ManageProductIdentifiers`/`Inventory`/`Shipping`/`Pricing` với > 1 variant | `shouldRegisterNavigation` false → ẩn khỏi subnav; nhưng URL vẫn truy cập được → sửa variant **đầu tiên** | |
| `ManageOrder` capture: chưa chọn transaction | `Transaction::findOrFail($get('transaction'))` trong `helperText` → **exception** khi render | `ManageOrder:504-518` |
| `ManageOrder` refund: không có charge | `default(fn () => $this->charges->first()->id)` → **null pointer**; nhưng `visible()` chặn | `ManageOrder:391` |
| `ManageOrder` capture amount > transaction amount | Chỉ hiện Shout cảnh báo, **không chặn** | `ManageOrder:504-518` |
| `ManageOrder` refund amount > availableToRefund | `minValue` chỉ chặn > 0; **không chặng vượt available** | `ManageOrder:405-408` |
| `UpdateStatusAction` field `send_notifications` | Không tồn tại trong form → nhánh "không gửi" không bao giờ chạy | `UpdatesOrderStatus:132-138` |
| `UpdatesOrderStatus` mailer class không tồn tại trong config | `new $mailerClass(...)` → **fatal** | `UpdatesOrderStatus:145` |
| `UpdatesOrderStatus` `$mailable->render()` fail | Exception; mail đã queue trước đó → **mail gửi nhưng không có activity** | `UpdatesOrderStatus:149-157` |
| `ListOrders` tab status thiếu `label` | Tab label `null` | `ListOrders:32-37` |
| `OrderResource` `getNavigationBadge` khi config trả string | `whereIn('status', 'payment-received')` → SQL error trên một số driver | `OrderResource:61` |
| `OrderStatsOverview` `getStatTotal` khi không có order | `->first()->sub_total` → **null pointer** (không có row) | `OrderStatsOverview:74-82` |
| `AverageOrderValueChart` customer group mới không có order | `$merged` rỗng → data toàn 0 → OK | |
| `PopularProductsTable` không có order line | Table rỗng | |
| `CollectionTreeView::findIndex` trả `false` | `implode('.children.', false)` → `TypeError` | `CollectionTreeView:118, 143` |
| `CollectionTreeView::toggleChildren` node không tồn tại | Danger notification + return | `CollectionTreeView:107-116` |
| `EditCollection` xoá collection có children, không chọn target | `descendants()->delete()` → xoá toàn bộ cây con | `EditCollection:83-85` |
| `EditCollection` xoá collection có children, chọn target là chính nó | `isDescendantOf($record)` không loại chính nó → có thể chọn chính nó → `prependToNode(self)` → hỏng cây | `EditCollection:57-64` |
| `ManageBrandProducts` attach product đã thuộc brand khác | `Product::where('id', ...)->update(['brand_id' => ...])` → **ghi đè** brand cũ, không cảnh báo | `ManageBrandProducts:87-97` |
| `ManageCollectionProducts` attach product đã có trong collection | `reject` trong search → không hiện; nhưng nếu race condition → attach trùng | |
| `PermissionSelector` record không có trait `HasRoles` | `throw new Exception(...)` | `PermissionSelector:200-208` |
| `AccessControl::deleteRoleAction` xoá role đang được gán cho staff | `$role->delete()` → staff mất role (Spatie cascade) | `AccessControl:208-217` |
| `AccessControl` sửa permission group → children | Group false → revoke tất cả children + set state false | `AccessControl:90-101` |
| `StaffResource` password rỗng khi edit | `dehydrated(fn ($state) => filled($state))` → không ghi đè | |
| `StaffResource` `admin` toggle | `disabled()` + chỉ visible khi đã là admin → **không thể tự phong admin** qua UI | `StaffResource:169-176` |
| `lunar:create-admin` email trùng | Prompt validate → hỏi lại | |
| `lunar:create-admin` không có option | Prompt interactive | |
| Publish product không có channel | Shout warning nhưng **vẫn publish** | `ProductResource:169-173` |
| Publish product không có customer group | Shout warning nhưng **vẫn publish** | `ProductResource:149-153` |
| Publish product không có giá | Không cảnh báo, publish được → storefront lỗi `MissingCurrencyPriceException` | |
| Product bị xoá cứng khi đang có order line | FK constraint (nếu có) chặn; nếu không → order line mồ côi | |
| `ForceDeleteAction` product có variant/price | `databaseTransaction()` nhưng không cascade check → FK có thể chặn | `EditProduct:58-60` |
| `TaxZone` đổi `zone_type` từ `country` sang `states` | `saveRelationshipsUsing(zone_states)` xoá postcodes nhưng **không xoá countries cũ ngoài zone_country** | `TaxZoneResource:187-194` |
| `TaxZone` `zone_postcodes` với dòng trống | `filter()` loại bỏ | `TaxZoneResource:268-273` |
| `TaxZone` `zone_postcodes` có khoảng trắng | `str_replace(' ', '', ...)` → loại bỏ space trong postcode (sai với UK postcode) | `TaxZoneResource:271` |
| `TaxRate` `priority` nhập số thập phân | `numeric()` chấp nhận; `maxLength(255)` không áp dụng cho numeric | |
| `Discount` `handle` có space | `Str::snake(Str::lower(...))` chỉ chạy khi create; edit cho phép space → handle không hợp lệ | `DiscountResource:171-187` |
| `Discount` `ends_at` < `starts_at` | `starts_at` rule `before(ends_at)` → validation fail | |
| `Discount` `ends_at` null | `before(null)` → rule bị bỏ qua → OK | |
| `Discount` `priority` = 0 | `minValue(1)` → fail | |
| `Discount` type không còn tồn tại (class bị xoá) | `new $state` trong table column → **fatal** | `DiscountResource:398-403` |
| `Discount` type không implement `LunarPanelDiscountInterface` | Không có section riêng; chỉ main + conditions | `DiscountResource:77-87` |
| `ActivityLogFeed` subject không có `activities()` | `$subject->activities()` → **fatal** (chỉ Order/Product/ProductVariant dùng) | |
| `ActivityLogFeed` renderer class không tồn tại | `new $subject` → **fatal** | `Manifest:74-81` |
| `Manifest::addRender` với subject class không phải BaseModel | Dùng string như morphName → có thể không khớp | `Manifest:46-59` |
| `PdfDownload` với `pdf_rendering = stream` và route chưa đăng ký | `URL::temporarySignedRoute('lunar.pdf.download')` → **RouteNotFoundException** | `PdfDownload:35-46` |
| `DownloadPdfController` với `record_type` không có trong morph map | `Relation::getMorphedModel()` → null → `->find()` fatal | `DownloadPdfController:23-27` |
| `ManageOrder` in PDF với order không có địa chỉ | View `pdf.order` có thể lỗi null | |
| `ListProducts` `createRecord` khi `bcmul` nhận string không phải số | `bcmul('abc', 100)` → 0 (PHP 8 warning) | |
| `ProductOptionsWidget` `updateConfiguredOptions` với option value rỗng | Validation fail | |
| `ProductOptionsWidget` shared option bị xoá khỏi product | `productOptions()->shared()->detach()` | |
| `ProductOptionsWidget` option restricted không còn value enabled | Option bị loại khỏi `configuredOptions`; nếu không còn option nào → variants rỗng → nhánh "giữ 1 variant" | |
| `MapVariantsToProductOptions` với 0 option | `Arr::permutate([])` → `[[]]`? → permutation rỗng → 1 variant với values rỗng | |
| `MapVariantsToProductOptions` variant trùng permutation | SKU mới = `existingSku-{diff}`; nếu diff rỗng → SKU trùng → **unique violation** | `MapVariantsToProductOptions:66-70` |
| `VariantSwitcherTable` product không có option | Không có filter; chỉ có cột sku/values | |
| `ProductTypeResource` xoá type đang được product dùng | `DeleteAction` chặn | `EditProductType:17-27` |
| `AttributeGroupResource` xoá group đang có attribute | `DeleteAction` chặn | `EditAttributeGroup:17-27` |
| `CustomerGroupResource` xoá group đang có customer | `DeleteAction` chặn | `EditCustomerGroup:17-28` |
| `BrandResource` xoá brand đang có product | `DeleteAction` chặn | `EditBrand:27-37` |
| `TaxClassResource` xoá class đang có variant | `DeleteAction` halt | `EditTaxClass:17-30` |
| `ProductOptionResource` xoá shared option đang dùng | Không chặn → variant mất option | |
| `TagResource` xoá tag đang dùng | Không chặn → pivot bị xoá (cascade) | |
| `LanguageResource` xoá language đang có URL | Không chặn → URL mồ côi | |
| `CurrencyResource` xoá currency đang có price | Không chặn → price mồ côi | |

---

## 25. Extension points (tổng hợp cho team rebuild)

### 25.1 Kiến trúc extension — 3 tầng

```
Tầng 1: Hook system (LunarPanel::extensions)
  → Chain các extension class quanh 1 class đích
  → 40+ hook point
  → Chỉ "around" 1 chiều (output → input)

Tầng 2: Manifest / Registry
  → FieldTypeManifest (core) + AttributeData::registerFieldType (admin)
  → ModelManifest (core)
  → ActivityLog::addRender
  → DiscountManager::addType + LunarPanelDiscountInterface
  → ShippingManifest, PaymentManager, TaxManager (core)

Tầng 3: Config / Publish
  → config/lunar/panel.php
  → Publish views/lang/assets
  → Panel closure (LunarPanel::panel)
```

### 25.2 Bảng extension point đầy đủ

| # | Extension point | API | Ảnh hưởng | File |
|---|---|---|---|---|
| 1 | Resource hook | `LunarPanel::extensions([Resource::class => Ext::class])` | Form, table, pages, relations, subnav | `LunarPanelManager:332-400` |
| 2 | Page hook | `LunarPanel::extensions([Page::class => Ext::class])` | Heading, actions, widgets, form, tabs | |
| 3 | RelationManager hook | `LunarPanel::extensions([RM::class => Ext::class])` | Form, table | |
| 4 | Panel tuỳ biến | `LunarPanel::panel(fn (Panel $p) => ...)` | Bất kỳ thuộc tính Panel (brand, colors, path, middleware, resources, pages, widgets) | `LunarPanelManager:207-212` |
| 5 | 2FA bắt buộc | `LunarPanel::forceTwoFactorAuth()` | `isRequired: true` | `:219-224` |
| 6 | Tắt 2FA | `LunarPanel::disableTwoFactorAuth()` | Không gọi `multiFactorAuthentication()` | `:226-231` |
| 7 | Admin roles | `LunarPanel::useRoleAsAdmin(string\|array)` | Bypass Gate + ẩn khỏi role select | `:381-386` |
| 8 | Field type mới | `AttributeData::registerFieldType(CoreType::class, PanelType::class)` | Thêm loại attribute có thể chọn | `AttributeData:117-122` |
| 9 | Activity renderer | `ActivityLog::addRender($subject, $rendererClass)` | Cách hiển thị log mới | `Manifest:46-59` |
| 10 | Discount type | Implement `LunarPanelDiscountInterface` + `Discounts::addType()` | Form section + RMs + onFill/onSave | `Base/LunarPanelDiscountInterface.php` |
| 11 | Model override | `ModelManifest::register(Contract::class, MyModel::class)` | `BaseResource::getModel()` resolve | `BaseResource:60-69` |
| 12 | Icon override | `FilamentIcon::register(['lunar::x' => '...'])` | Icon toàn panel | `LunarPanelManager:132-178` |
| 13 | Color override | `FilamentColor::register([...])` | Palette | `:180-183` |
| 14 | Config panel | `config/lunar/panel.php` | enable_variants, pdf_rendering, scout_enabled, order_count_statuses | `config/panel.php` |
| 15 | Views | Publish `resources/views` → override | Toàn bộ UI | `LunarPanelProvider:72-79` |
| 16 | Translations | Publish `resources/lang` → override / thêm locale | Toàn bộ text | |
| 17 | Assets | Đặt file vào `public/vendor/lunarpanel/` | Logo, favicon | `LunarPanelManager:235-246` |
| 18 | Table global config | `Table::configureUsing(...)` (đã set sẵn) | Pagination options | `:189-193` |
| 19 | Form global config | `TextInput::configureUsing(...)` (trim) | | `:200-202` |
| 20 | Search | `config('lunar.panel.scout_enabled')` | Dùng Scout cho table + global search | `BaseResource:74-115`, `BaseListRecords:27-62` |
| 21 | PDF rendering | `config('lunar.panel.pdf_rendering')` | `download` vs `stream` | `LunarPanelManager:260-263` |
| 22 | Order count statuses | `config('lunar.panel.order_count_statuses')` | Badge điều hướng | `OrderResource:61` |
| 23 | Order statuses | `config('lunar.orders.statuses')` | Label, color, mailers, notifications, favourite | Core config |
| 24 | Media collections | Model `registerMediaCollections()` | Số tab trong trang Media | `ManageMediasRelatedRecords:31-44` |
| 25 | Command | `lunar:create-admin` | Tạo super admin | `MakeLunarAdminCommand` |
| 26 | Events (admin) | 13 event class trong `src/Events/` | Đồng bộ search | `LunarPanelProvider:101-114` |

### 25.3 Danh sách 13 event admin

| Event | Dispatch ở | Listener |
|---|---|---|
| `ChildCollectionCreated` | `ManageCollectionChildren` header action | `sync_with_search($event->model)` |
| `CollectionProductAttached` | `ManageCollectionProducts` attach action | `sync_with_search` |
| `CollectionProductDetached` | `ManageCollectionProducts` detach action | `sync_with_search` |
| `CustomerAddressEdited` | `AddressRelationManager` edit action | `sync_with_search` |
| `CustomerUserEdited` | `UserRelationManager` edit action | `sync_with_search` |
| `ModelChannelsUpdated` | `ChannelRelationManager` edit action | `sync_with_search` |
| `ModelMediaUpdated` | `MediaRelationManager` create/edit/delete/bulk | `sync_with_search` |
| `ModelPricesUpdated` | `PriceRelationManager` create/edit/delete | `sync_with_search` |
| `ModelUrlsUpdated` | `ManageUrlsRelatedRecords` create/edit/delete/bulk | `sync_with_search` |
| `ProductAssociationsUpdated` | `ManageProductAssociations` create/delete/bulk | `sync_with_search` |
| `ProductCollectionsUpdated` | `ManageProductCollections` attach/detach/bulk | `sync_with_search` |
| `ProductCustomerGroupsUpdated` | `CustomerGroupRelationManager` attach/edit | `sync_with_search` |
| `ProductPricingUpdated` | `CustomerGroupPricingRelationManager` create/edit | `sync_with_search` |
| `ProductVariantInventoryUpdated` | `ManageProductInventory`/`ManageVariantInventory` update | `sync_with_search` |
| `ProductVariantOptionsUpdated` | `ProductOptionsWidget` addSharedOption/saveVariants | `sync_with_search` |

**`sync_with_search(?Model $model)`** (`src/helpers.php:23-52`):
```php
if (! $model) return;
if (in_array(Searchable::class, class_uses_recursive($model))) { $model->searchable(); return; }
if ($model instanceof ProductVariant) { $model->product()->first()->searchable(); }
if ($model instanceof Address) { $model->customer()->first()->searchable(); }
if (is_lunar_user($model)) { foreach ($model->customers()->get() as $customer) $customer->searchable(); }
```

### 25.4 Helpers toàn cục (`src/helpers.php`)

| Helper | Chữ ký | Mô tả |
|---|---|---|
| `price($value, $currency, $unitQty = 1)` | → `Lunar\DataTypes\Price` | Shortcut tạo Price |
| `sync_with_search(?Model $model)` | `void` | Đồng bộ search index theo loại model |
| `db_date($column, $format, $alias = null)` | `string` | SQL date format cross-driver (MySQL `DATE_FORMAT`, PostgreSQL `TO_CHAR`, SQLite `strftime`) |
| `get_search_builder(string $model, string $search)` | `Scout\Builder\|Eloquent\Builder` | Nếu Scout enabled + model Searchable → `Model::search()`; ngược lại build query LIKE trên attribute searchable (TranslatedText) |

### 25.5 Những gì **không** mở rộng được (cần lưu ý khi rebuild)

| Hạn chế | Ảnh hưởng | Workaround |
|---|---|---|
| Không có API thêm resource/page/widget | Phải dùng `panel()` closure hoặc sửa static array | `LunarPanel::panel(fn ($p) => $p->resources([...]))` |
| Không có API remove resource | Phải dùng `panel()` closure override toàn bộ | |
| Hook chain 1 chiều, không có "around" | Không thể chặn/halt từ extension | Kiểm tra điều kiện trong extension rồi trả nguyên input |
| Không có hook cho navigation items | Phải override `getNavigationGroup`/`getNavigationLabel`/`getNavigationSort` qua subclass hoặc extension `ResourceExtension` (không có hook nav) | |
| Không có policy per-record | Mọi action được phép nếu có resource permission | Rebuild nên thêm policy layer |
| Không có optimistic locking | Concurrent edit mất dữ liệu | Rebuild nên thêm `updated_at` check |
| Không có audit cho product status change | `EditProduct::update_status` không log | |
| Không có hook cho `ProductOptionsWidget` | Chỉ có thể override view | |
| Không có hook cho `AccessControl` page | | |
| `AttributeData::registerFieldType` không có unregister | | |
| `ActivityLog::addRender` không có remove | | |

---

## 26. Open questions (cần xác nhận với product owner)

| # | Câu hỏi | Bối cảnh |
|---|---|---|
| 1 | `CurrencyResource` không có `recordActions` — có phải cố ý (chỉ tạo/sửa qua URL trực tiếp) hay thiếu sót? | `CurrencyResource:131-156` |
| 2 | `CollectionGroupResource` không có route `create` — Collection Group được tạo ở đâu? (seeder? storefront?) | `CollectionGroupResource:142-148` |
| 3 | `ManageBuyXGetYDiscount` là dead code — có nên xoá khi rebuild? | `DiscountResource:450-458` |
| 4 | `ManageOrder::getEditTagsActions()` body bị comment out — tags của order có được sửa từ admin không? | `ManageOrder:355-357` |
| 5 | `ProductResource::update_status` không dispatch event/activity — có cần audit trail cho publish/unpublish? | `EditProduct:38-56` |
| 6 | `CustomerGroupRelationManager::make(['pivots' => [...]])` không có tác dụng — Collection/Discount có cần pivot `enabled`/`visible` riêng không? | `CustomerGroupRelationManager:19-43` |
| 7 | Product/variant limitation không cho chọn `exclusion` — có cần bổ sung? | `ProductLimitationRelationManager:64-68` |
| 8 | `MediaRelationManager` không giới hạn `acceptedFileTypes` — có cần chặn non-image? | `MediaRelationManager:48-60` |
| 9 | `custom_properties.primary` không đảm bảo duy nhất — có cần enforce? | `MediaRelationManager:45-47` |
| 10 | `ManageOrder` refund không chặn vượt `availableToRefund` — có cần validation? | `ManageOrder:398-408` |
| 11 | `ManageOrder` capture cho phép amount > transaction amount — có cần chặn? | `ManageOrder:494-519` |
| 12 | `TaxZone` postcode `str_replace(' ', '', ...)` phá UK postcode — có cần sửa? | `TaxZoneResource:271` |
| 13 | `EditCollection` cho phép chọn chính nó làm target khi xoá — có cần loại trừ? | `EditCollection:57-64` |
| 14 | `OrderStatsOverview::getStatTotal` có thể null pointer khi không có order — có cần guard? | `OrderStatsOverview:74-82` |
| 15 | `ProductOptionsWidget` fatal khi variant không có base price — có cần guard? | `ProductOptionsWidget:430` |
| 16 | `Attributes` fallback `ProductType::first()` khi không có product type — có nên chặn tạo product không có type? | `Attributes:123` |
| 17 | `ActivityResource` filter `event` chỉ có 3 option (created/updated/deleted) nhưng có 10+ event thực tế — có cần mở rộng? | `ActivityResource:114-121` |
| 18 | `ProductTypeResource` dùng `$navigationIcon` property thay vì `getNavigationIcon()` — có cần thống nhất? | `ProductTypeResource:31` |
| 19 | `lunar::trending-neutral` chưa đăng ký — icon trend neutral không hiển thị | `OrderStatsOverview:102` |
| 20 | Không có password reset — admin quên mật khẩu thì reset bằng cách nào? (CLI? DB?) | `LunarPanelManager:282` chỉ có `->login()` |
| 21 | `Staff::canAccessPanel()` luôn `true` — có cần chặn theo domain/role/active flag? | `Staff.php:124-127` |
| 22 | `Gate::after` bypass hoàn toàn khi `admin = true` — có cần audit log cho super admin actions? | `LunarPanelProvider:148-154` |
| 23 | `DeleteCollection` chặn xoá collection có children, nhưng `EditCollection` cho phép xoá cả cây — không nhất quán? | `DeleteCollection:15-25` vs `EditCollection:83-85` |
| 24 | `ProductResource::getSkuTableColumn` mutate `$record->variants` — có ảnh hưởng các cột khác? | `ProductResource:382-384` |
| 25 | `Discount` `handle` không được normalize khi edit — có cần `Str::snake` luôn? | `DiscountResource:171-187` |
| 26 | `UpdatesOrderStatus` field `send_notifications` không tồn tại — có phải tính năng bị bỏ dở? | `UpdatesOrderStatus:132-138` |
| 27 | Không có màn hình "Reports" dù `global.sections.reports` tồn tại trong lang | `resources/lang/en/global.php:6` |
| 28 | `MediaSelect` component không được dùng ở đâu — có phải dành cho extension? | `Support/Forms/Components/MediaSelect.php` |
| 29 | `FilamentUpgradedListener` là placeholder rỗng và `registerUpgradedListener()` bị comment — có cần? | `Listeners/FilamentUpgradedListener.php`, `LunarPanelProvider:124` |
| 30 | `ListProductVariants` có `createActionFormInputs()` trả `[]` và `getDefaultTabs()` trả `[]` — có phải stub? | `ListProductVariants:17-26` |

---

## 27. Phụ lục — Bảng đối chiếu nhanh cho team rebuild

### 27.1 Resource → Model → Permission → Pages

| Resource | Model contract | Permission | Số page | Có nav |
|---|---|---|---:|---|
| ActivityResource | `Spatie\Activitylog\Models\Activity` | `settings` | 2 | ✓ |
| AttributeGroupResource | `Contracts\AttributeGroup` | `settings:manage-attributes` | 3 | ✓ |
| BrandResource | `Contracts\Brand` | `catalog:manage-products` | 7 | ✓ |
| ChannelResource | `Contracts\Channel` | `settings:core` | 3 | ✓ |
| CollectionGroupResource | `Contracts\CollectionGroup` | `catalog:manage-collections` | 2 | ✓ |
| CollectionResource | `Contracts\Collection` | `catalog:manage-collections` | 7 | ✗ |
| CurrencyResource | `Contracts\Currency` | `settings:core` | 3 | ✓ |
| CustomerGroupResource | `Contracts\CustomerGroup` | `settings:core` | 3 | ✓ |
| CustomerResource | `Contracts\Customer` | `sales:manage-customers` | 4 | ✓ |
| DiscountResource | `Contracts\Discount` | `sales:manage-discounts` | 4 | ✓ |
| LanguageResource | `Contracts\Language` | `settings:core` | 3 | ✓ |
| OrderResource | `Contracts\Order` | `sales:manage-orders` | 3 | ✓ |
| ProductOptionResource | `Contracts\ProductOption` | `settings` | 3 | ✓ |
| ProductResource | `Contracts\Product` | `catalog:manage-products` | 12 | ✓ |
| ProductTypeResource | `Contracts\ProductType` | `catalog:manage-products` | 3 | ✓ |
| ProductVariantResource | `Contracts\ProductVariant` | `catalog:manage-products` | 7 | ✗ |
| StaffResource | `Staff` (concrete) | `settings:manage-staff` | 4 | ✓ |
| TagResource | `Contracts\Tag` | `settings` | 3 | ✓ |
| TaxClassResource | `Contracts\TaxClass` | `settings:core` | 3 | ✓ (cluster) |
| TaxRateResource | `Contracts\TaxRate` | `settings:core` | 3 | ✓ (cluster) |
| TaxZoneResource | `Contracts\TaxZone` | `settings:core` | 3 | ✓ (cluster) |

**Tổng: 21 resource, 82 page.**

### 27.2 File quan trọng nhất cho rebuild

| Ưu tiên | File | LOC | Lý do |
|---:|---|---:|---|
| 1 | `src/LunarPanelManager.php` | 401 | Toàn bộ cấu hình panel, nav, colors, icons, hooks |
| 2 | `src/Support/Forms/AttributeData.php` | 240 | Cơ chế attribute_data ↔ form (đặc thù nhất của Lunar) |
| 3 | `src/Support/Forms/Components/Attributes.php` | 210 | Cách render attribute theo product type |
| 4 | `src/Filament/Resources/ProductResource.php` | 466 | Resource phức tạp nhất |
| 5 | `src/Filament/Resources/ProductResource/Widgets/ProductOptionsWidget.php` | 499 | Logic variant/option phức tạp nhất |
| 6 | `src/Filament/Resources/OrderResource/Pages/ManageOrder.php` | 562 | Order view + capture/refund |
| 7 | `src/Filament/Resources/DiscountResource.php` | 459 | Form động theo discount type |
| 8 | `src/Support/Concerns/Products/ManagesProductPricing.php` | 254 | Logic giá đa tiền tệ |
| 9 | `src/Support/Actions/Traits/UpdatesOrderStatus.php` | 184 | Mailer + activity cho order status |
| 10 | `src/Auth/Manifest.php` | 193 | Roles/permissions manifest |
| 11 | `src/Support/Forms/Components/PermissionSelector.php` | 252 | Ma trận permission 3 trạng thái |
| 12 | `src/Support/RelationManagers/MediaRelationManager.php` | 144 | Upload media |
| 13 | `src/Support/RelationManagers/PriceRelationManager.php` | 210 | Price breaks |
| 14 | `src/Filament/Resources/ProductResource/RelationManagers/CustomerGroupPricingRelationManager.php` | 179 | Giá theo customer group |
| 15 | `src/Support/ActivityLog/Manifest.php` + renderers | ~250 | Activity log |
| 16 | `src/Filament/Resources/CollectionGroupResource/Widgets/CollectionTreeView.php` | 244 | Nested set UI |
| 17 | `src/Support/Pages/Base*.php` + `Concerns/` | ~300 | Hook system base |
| 18 | `src/Support/Extending/*.php` | ~150 | 8 extension base class |
| 19 | `src/helpers.php` | 135 | `sync_with_search`, `db_date`, `get_search_builder` |
| 20 | `resources/lang/en/*.php` | 2688 | Toàn bộ text/label (dùng làm spec UI) |

### 27.3 Đếm nhanh

| Loại | Số lượng |
|---|---:|
| Resource | 21 |
| Page (resource) | 82 |
| RelationManager | 20 |
| Widget | 11 |
| Cluster | 1 |
| Livewire component | 2 (+ 2 widget đăng ký như Livewire) |
| Custom form component | 11 |
| FieldType | 9 |
| Synthesizer | 11 (gồm Abstract + Price) |
| Custom table column/component | 3 |
| Custom infolist component | 4 |
| Action class | 7 (+ 1 trait) |
| Event | 15 |
| Extension base class | 8 |
| Hook point | 40+ |
| Lang file | 30 × 30 locale |
| Migration | 6 |
| Bảng DB admin | 6 (staff + 5 Spatie) |
