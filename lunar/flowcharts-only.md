# 29 Flowchart luồng xử lý — Lunar PHP

> Bộ sưu tập **chỉ các flowchart** (lưu đồ quyết định) trích từ bộ đặc tả BA Lunar, để tra cứu nhanh logic rẽ nhánh mà không phải mở toàn bộ tài liệu.

> Mỗi flowchart giữ nguyên nội dung gốc, kèm link về vị trí nguồn.

---

## Tổng hợp

| Nhóm | Domain | Số flowchart |
|---|---|---:|
| A | Core framework | 5 |
| B | Catalog | 3 |
| C | Pricing, Discount, Tax | 5 |
| D | Cart & Checkout | 3 |
| E | Order & Payment | 3 |
| F | Customer & Auth | 4 |
| G | Admin Filament | 3 |
| H | Extension packages | 3 |
| | **Tổng** | **29** |

> Đây là 29/92 sơ đồ của bộ đặc tả. 55 sequence diagram và 4 state diagram xem trong `diagrams-index.md`.

---

## Mục lục nhanh

| ID | Flowchart | Domain | Nguồn |
|---|---|---|---|
| **F-01** | Model manifest resolution | A | [01-core-framework.md:5589](01-core-framework.md#221-model-manifest-resolution) |
| **F-02** | Attribute cast | A | [01-core-framework.md:5610](01-core-framework.md#222-attribute-cast) |
| **F-03** | Cart calculate short-circuit | A | [01-core-framework.md:5649](01-core-framework.md#223-cart-calculate-short-circuit) |
| **F-04** | Shipping option resolution | A | [01-core-framework.md:5666](01-core-framework.md#224-shipping-option-resolution) |
| **F-05** | Login cart association | A | [01-core-framework.md:5692](01-core-framework.md#225-login-cart-association) |
| **F-06** | Product visibility resolution | B | [02-catalog.md:2386](02-catalog.md#221-product-visibility-resolution) |
| **F-07** | Variant purchasability | B | [02-catalog.md:2420](02-catalog.md#222-variant-purchasability) |
| **F-08** | Collection tree | B | [02-catalog.md:2465](02-catalog.md#223-collection-tree) |
| **F-09** | Pricing resolution decision tree | C | [03-pricing-discount-tax.md:3612](03-pricing-discount-tax.md#191-pricing-resolution-decision-tree) |
| **F-10** | Tax zone resolution | C | [03-pricing-discount-tax.md:3649](03-pricing-discount-tax.md#192-tax-zone-resolution) |
| **F-11** | Postcode matching (wildcard) | C | [03-pricing-discount-tax.md:3673](03-pricing-discount-tax.md#192-tax-zone-resolution) |
| **F-12** | Discount eligibility — query pre-filter | C | [03-pricing-discount-tax.md:3690](03-pricing-discount-tax.md#193-discount-eligibility) |
| **F-13** | Discount eligibility — type apply | C | [03-pricing-discount-tax.md:3709](03-pricing-discount-tax.md#193-discount-eligibility) |
| **F-14** | Cart calculation pipeline | D | [04-cart-checkout.md:2406](04-cart-checkout.md#181-cart-calculation-pipeline) |
| **F-15** | Add-to-cart decision | D | [04-cart-checkout.md:2462](04-cart-checkout.md#182-add-to-cart-decision) |
| **F-16** | Order creation guard | D | [04-cart-checkout.md:2498](04-cart-checkout.md#183-order-creation-guard) |
| **F-17** | Order creation pipeline | E | [05-order-payment.md:2375](05-order-payment.md#191-order-creation-pipeline) |
| **F-18** | Payment authorize decision | E | [05-order-payment.md:2431](05-order-payment.md#192-payment-authorize-decision) |
| **F-19** | Draft vs placed | E | [05-order-payment.md:2477](05-order-payment.md#193-draft-vs-placed) |
| **F-20** | Customer resolution (storefront session) | F | [06-customer-auth.md:2216](06-customer-auth.md#141-customer-resolution-storefront-session) |
| **F-21** | Cart merge policy | F | [06-customer-auth.md:2241](06-customer-auth.md#142-cart-merge-policy) |
| **F-22** | Address default rules | F | [06-customer-auth.md:2279](06-customer-auth.md#143-address-default-rules) |
| **F-23** | CustomerGroup default uniqueness | F | [06-customer-auth.md:2302](06-customer-auth.md#144-customergroup-default-uniqueness) |
| **F-24** | Navigation resolution | G | [07-admin-filament.md:3956](07-admin-filament.md#237-flowchart--navigation-resolution) |
| **F-25** | Permission check | G | [07-admin-filament.md:3998](07-admin-filament.md#238-flowchart--permission-check) |
| **F-26** | Product form save | G | [07-admin-filament.md:4029](07-admin-filament.md#239-flowchart--product-form-save) |
| **F-27** | Payment method selection | H | [08-extension-packages.md:3779](08-extension-packages.md#f41-payment-method-selection) |
| **F-28** | Shipping rate resolution | H | [08-extension-packages.md:3841](08-extension-packages.md#f42-shipping-rate-resolution) |
| **F-29** | Webhook processing | H | [08-extension-packages.md:3921](08-extension-packages.md#f43-webhook-processing) |

---

## Nhóm A — Core framework (`01-core-framework.md`)

### F-01 — Model manifest resolution

**Nguồn:** [`01-core-framework.md:5589`](01-core-framework.md#221-model-manifest-resolution) · **Heading:** `## 22.1 Model manifest resolution`

**Trả lời câu hỏi:** Làm sao `ModelManifest` map interface → class, và hành vi khác nhau khi có/không override.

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

### F-02 — Attribute cast

**Nguồn:** [`01-core-framework.md:5610`](01-core-framework.md#222-attribute-cast) · **Heading:** `## 22.2 Attribute cast`

**Trả lời câu hỏi:** `attribute_data` JSON → `Collection<handle, FieldType>` → `translateAttribute()`; kèm edge case JSON null.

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

### F-03 — Cart calculate short-circuit

**Nguồn:** [`01-core-framework.md:5649`](01-core-framework.md#223-cart-calculate-short-circuit) · **Heading:** `## 22.3 Cart calculate short-circuit`

**Trả lời câu hỏi:** Khi nào `Cart::calculate()` bỏ qua tính toán (isCalculated) và khi nào chạy pipeline.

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

### F-04 — Shipping option resolution

**Nguồn:** [`01-core-framework.md:5666`](01-core-framework.md#224-shipping-option-resolution) · **Heading:** `## 22.4 Shipping option resolution`

**Trả lời câu hỏi:** `ShippingManifest::getOption()` → `getOptions()` với re-entrancy guard; fallback chain.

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

### F-05 — Login cart association

**Nguồn:** [`01-core-framework.md:5692`](01-core-framework.md#225-login-cart-association) · **Heading:** `## 22.5 Login cart association`

**Trả lời câu hỏi:** Laravel `Login` event → `CartSessionAuthListener` → associate/use cart.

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

## Nhóm B — Catalog (`02-catalog.md`)

### F-06 — Product visibility resolution

**Nguồn:** [`02-catalog.md:2386`](02-catalog.md#221-product-visibility-resolution) · **Heading:** `### 22.1 Product visibility resolution`

**Trả lời câu hỏi:** Product hiển thị được khi nào: status + channel + customer group + scheduling + soft delete.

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

### F-07 — Variant purchasability

**Nguồn:** [`02-catalog.md:2420`](02-catalog.md#222-variant-purchasability) · **Heading:** `### 22.2 Variant purchasability`

**Trả lời câu hỏi:** `isPurchasable()` + `canBeFulfilledAtQuantity()` + `CartLineAvailability` (channel + group).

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

### F-08 — Collection tree

**Nguồn:** [`02-catalog.md:2465`](02-catalog.md#223-collection-tree) · **Heading:** `### 22.3 Collection tree`

**Trả lời câu hỏi:** Nested set: `_lft`/`_rgt`/`parent_id`, các thao tác move, ràng buộc delete.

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

## Nhóm C — Pricing, Discount, Tax (`03-pricing-discount-tax.md`)

### F-09 — Pricing resolution decision tree

**Nguồn:** [`03-pricing-discount-tax.md:3612`](03-pricing-discount-tax.md#191-pricing-resolution-decision-tree) · **Heading:** `### 19.1 Pricing resolution decision tree`

**Trả lời câu hỏi:** base → customer group → price break → matched; các exception.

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

### F-10 — Tax zone resolution

**Nguồn:** [`03-pricing-discount-tax.md:3649`](03-pricing-discount-tax.md#192-tax-zone-resolution) · **Heading:** `### 19.2 Tax zone resolution`

**Trả lời câu hỏi:** postcode → state → country → default.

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

### F-11 — Postcode matching (wildcard)

**Nguồn:** [`03-pricing-discount-tax.md:3673`](03-pricing-discount-tax.md#192-tax-zone-resolution) · **Heading:** `### 19.2 Tax zone resolution`

**Trả lời câu hỏi:** Exact match → LIKE first char → wildcard match count → sort.

**Ngữ cảnh:** Chi tiết `GetTaxZonePostcode`:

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

### F-12 — Discount eligibility — query pre-filter

**Nguồn:** [`03-pricing-discount-tax.md:3690`](03-pricing-discount-tax.md#193-discount-eligibility) · **Heading:** `### 19.3 Discount eligibility`

**Trả lời câu hỏi:** active → usable → channel → customer group → product/variant/collection/brand → coupon → sort.

**Ngữ cảnh:** **Phần A — query pre-filter (`DiscountManager::getDiscounts`):**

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

### F-13 — Discount eligibility — type apply

**Nguồn:** [`03-pricing-discount-tax.md:3709`](03-pricing-discount-tax.md#193-discount-eligibility) · **Heading:** `### 19.3 Discount eligibility`

**Trả lời câu hỏi:** AmountOff (fixed/percentage) vs BuyXGetY branch, conditions, eligible lines.

**Ngữ cảnh:** **Phần B — type-level apply:**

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

## Nhóm D — Cart & Checkout (`04-cart-checkout.md`)

### F-14 — Cart calculation pipeline

**Nguồn:** [`04-cart-checkout.md:2406`](04-cart-checkout.md#181-cart-calculation-pipeline) · **Heading:** `### 18.1 Cart calculation pipeline`

**Trả lời câu hỏi:** 6 stage: CalculateLines → ApplyShipping → CalculateShippingSubTotal → ApplyDiscounts → CalculateTax → Calculate.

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

### F-15 — Add-to-cart decision

**Nguồn:** [`04-cart-checkout.md:2462`](04-cart-checkout.md#182-add-to-cart-decision) · **Heading:** `### 18.2 Add-to-cart decision`

**Trả lời câu hỏi:** Toàn bộ validation: quantity, min, increment, stock, purchasable, channel, group → merge/tạo line.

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

### F-16 — Order creation guard

**Nguồn:** [`04-cart-checkout.md:2498`](04-cart-checkout.md#183-order-creation-guard) · **Heading:** `### 18.3 Order creation guard`

**Trả lời câu hỏi:** `ValidateCartForOrderCreation` + `CreateOrder` transaction + discount consumption.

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

## Nhóm E — Order & Payment (`05-order-payment.md`)

### F-17 — Order creation pipeline

**Nguồn:** [`05-order-payment.md:2375`](05-order-payment.md#191-order-creation-pipeline) · **Heading:** `### 19.1 Order creation pipeline`

**Trả lời câu hỏi:** 6 stage: FillOrderFromCart → CreateOrderLines → CreateOrderAddresses → CreateShippingLine → CleanUpOrderLines → MapDiscountBreakdown.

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

### F-18 — Payment authorize decision

**Nguồn:** [`05-order-payment.md:2431`](05-order-payment.md#192-payment-authorize-decision) · **Heading:** `### 19.2 Payment authorize decision`

**Trả lời câu hỏi:** Offline vs Stripe: order tồn tại? intent đã xử lý? amount/currency khớp? capture?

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

### F-19 — Draft vs placed

**Nguồn:** [`05-order-payment.md:2477`](05-order-payment.md#193-draft-vs-placed) · **Heading:** `### 19.3 Draft vs placed`

**Trả lời câu hỏi:** `placed_at` null = draft; khi nào chuyển placed; retry semantics.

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

## Nhóm F — Customer & Auth (`06-customer-auth.md`)

### F-20 — Customer resolution (storefront session)

**Nguồn:** [`06-customer-auth.md:2216`](06-customer-auth.md#141-customer-resolution-storefront-session) · **Heading:** `### 14.1 Customer resolution (storefront session)`

**Trả lời câu hỏi:** session → user → latestCustomer; exception khi customer không thuộc user.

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

### F-21 — Cart merge policy

**Nguồn:** [`06-customer-auth.md:2241`](06-customer-auth.md#142-cart-merge-policy) · **Heading:** `### 14.2 Cart merge policy`

**Trả lời câu hỏi:** merge vs override: tìm user cart, merge lines, set `merged_id`.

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

### F-22 — Address default rules

**Nguồn:** [`06-customer-auth.md:2279`](06-customer-auth.md#143-address-default-rules) · **Heading:** `### 14.3 Address default rules`

**Trả lời câu hỏi:** Đảm bảo tối đa 1 default shipping + 1 default billing per customer.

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

### F-23 — CustomerGroup default uniqueness

**Nguồn:** [`06-customer-auth.md:2302`](06-customer-auth.md#144-customergroup-default-uniqueness) · **Heading:** `### 14.4 CustomerGroup default uniqueness`

**Trả lời câu hỏi:** Observer đảm bảo chỉ 1 default group.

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

## Nhóm G — Admin Filament (`07-admin-filament.md`)

### F-24 — Navigation resolution

**Nguồn:** [`07-admin-filament.md:3956`](07-admin-filament.md#237-flowchart--navigation-resolution) · **Heading:** `### 23.7 Flowchart — Navigation resolution`

**Trả lời câu hỏi:** Panel boot → resource → permission → nav group → cluster → badge.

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

### F-25 — Permission check

**Nguồn:** [`07-admin-filament.md:3998`](07-admin-filament.md#238-flowchart--permission-check) · **Heading:** `### 23.8 Flowchart — Permission check`

**Trả lời câu hỏi:** Authenticate → canAccess → Gate → `user->admin` bypass → 403.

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

### F-26 — Product form save

**Nguồn:** [`07-admin-filament.md:4029`](07-admin-filament.md#239-flowchart--product-form-save) · **Heading:** `### 23.9 Flowchart — Product form save`

**Trả lời câu hỏi:** mutate data → attribute dehydrate → `attribute_data` → save → search sync.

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

---

## Nhóm H — Extension packages (`08-extension-packages.md`)

### F-27 — Payment method selection

**Nguồn:** [`08-extension-packages.md:3779`](08-extension-packages.md#f41-payment-method-selection) · **Heading:** `### F.4.1 Payment method selection`

**Trả lời câu hỏi:** Stripe / PayPal / Opayo / offline: từng nhánh flow và error.

```mermaid
flowchart TD
    A([Checkout: chọn payment]) --> B{"App đọc<br/>config('lunar.payments.types')"}
    B --> C{Loại nào?}
    C -->|stripe| S1[Render Livewire stripe.payment<br/>@stripeScripts]
    C -->|paypal| P1[FE gọi POST /api/paypal/order<br/>PayPal JS SDK]
    C -->|opayo| O1[Render Livewire opayo.payment<br/>@opayoScripts + merchant session key]
    C -->|cash-in-hand| F1[OfflinePayment<br/>status = payment-offline]

    S1 --> S2[stripe.confirmPayment<br/>Payment Element + automatic_payment_methods]
    S2 --> S3{Kết quả?}
    S3 -->|redirect + payment_intent| S4[authorize: amount/currency match?]
    S4 -->|không| S5[FAIL: Payment intent amount does not match order total]
    S4 -->|có| S6{intent.status}
    S6 -->|succeeded| S7[Order placed: payment-received]
    S6 -->|requires_capture + policy automatic| S8[Capture → UpdateOrderFromIntent]
    S6 -->|requires_action| S9[Order status: awaiting-payment<br/>FE hoàn tất 3DS rồi authorize lại]
    S6 -->|requires_payment_method| S10[Order status: failed<br/>success=false]
    S8 --> S7
    S7 --> Z([Done])
    S5 --> Z
    S9 --> Z
    S10 --> Z

    P1 --> P2[User approve trên PayPal]
    P2 --> P3[Redirect về return_url?token=orderId]
    P3 --> P4[authorize: getOrder]
    P4 --> P5{order.name == RESOURCE_NOT_FOUND?}
    P5 -->|có| P6[FAIL success=false]
    P5 -->|không| P7{status == APPROVED?}
    P7 -->|có| P8[capture → status COMPLETED?]
    P7 -->|không| P10[Đọc captures từ order]
    P8 -->|không| P9[FAIL success=false]
    P8 -->|có| P10
    P10 --> P11[INSERT transactions + order placed_at=now]
    P11 --> Z
    P6 --> Z
    P9 --> Z

    O1 --> O2[sagepay.js tokeniseCardDetails]
    O2 --> O3{tokenise OK?}
    O3 -->|không| O4[Hiện errors, processing=false]
    O4 --> Z
    O3 -->|có| O5[process: POST /transactions]
    O5 --> O6{status?}
    O6 -->|3DAuth| O7[Hiện modal 3DS → iframe ACS]
    O7 --> O8[processThreed: POST /3d-secure-challenge]
    O8 --> O9{statusCode 4026 / NotAuthenticated?}
    O9 -->|có| O10["THREED_SECURE_FAILED: You must complete the extra authentication"]
    O9 -->|không| O11{GET transaction status == Ok?}
    O11 -->|có| O12[AUTH_SUCCESSFUL: order placed]
    O11 -->|không| O13[AUTH_FAILED]
    O6 -->|Ok| O12
    O6 -->|khác| O13
    O10 --> Z
    O12 --> Z
    O13 --> Z
    F1 --> Z
```

### F-28 — Shipping rate resolution

**Nguồn:** [`08-extension-packages.md:3841`](08-extension-packages.md#f42-shipping-rate-resolution) · **Heading:** `### F.4.2 Shipping rate resolution`

**Trả lời câu hỏi:** Zone resolver → rate filter → weight → tax class → driver (free/flat/ship-by/collection).

```mermaid
flowchart TD
    A([Cart cần shipping options]) --> B{postcode AND country?}
    B -->|không| B1([Trả collection rỗng<br/>không có option nào])
    B -->|có| C[Build PostcodeLookup → parts]

    C --> D[ShippingZoneResolver.get]
    D --> D1{zone.type}
    D1 -->|unrestricted| KEEP1[Giữ zone]
    D1 -->|countries + country khớp| KEEP2[Giữ zone]
    D1 -->|states + state khớp| KEEP3[Giữ zone]
    D1 -->|postcodes + postcode ∈ parts + country khớp| KEEP4[Giữ zone]
    D1 -->|countries + country của lookup khớp| KEEP5[Giữ zone]
    D1 -->|không khớp| DROP1[Bỏ]

    KEEP1 --> E[FOR EACH zone → rates]
    KEEP2 --> E
    KEEP3 --> E
    KEEP4 --> E
    KEEP5 --> E
    E --> F{rate.enabled?}
    F -->|false| X1[Bỏ rate]
    F -->|true| G{"method tồn tại VÀ<br/>thuộc customer group<br/>(enabled OR visible)<br/>VÀ trong starts_at..ends_at?"}
    G -->|không| X2[Bỏ rate]
    G -->|có| H{method.isAvailable now?<br/>data.schedule}
    H -->|không| X3[Bỏ rate]
    H -->|có| I{method.stock_available<br/>VÀ có item hết hàng?}
    I -->|có| X4[Bỏ rate]
    I -->|không| J{min_weight/max_weight?}
    J -->|cả hai null| KEEP6[Giữ rate]
    J -->|có| K[cartWeight = convert sang method.weight_unit]
    K --> L{cartWeight < min_weight?}
    L -->|có| X5[Bỏ rate]
    L -->|không| M{cartWeight > max_weight?}
    M -->|có| X6[Bỏ rate]
    M -->|không| KEEP6

    KEEP6 --> N[unique theo method.code]
    N --> O[FOR EACH rate → getShippingOption]
    O --> P{tax calc config}
    P -->|default| Q1[taxClass = TaxClass::getDefault]
    P -->|highest| Q2[taxClass = line có % thuế cao nhất]
    P -->|callable| Q3["taxClass = callable(cart)"]

    Q1 --> R[driver.resolve]
    Q2 --> R
    Q3 --> R
    R --> S{zone có exclusion list<br/>chứa product trong cart?}
    S -->|có| X7[option = null]
    S -->|không| T{driver}
    T -->|free-shipping| T1{"minimum_spend set<br/>VÀ subTotal' >= minSpend?"}
    T1 -->|không| X8[option = null]
    T1 -->|có| OPT0[Price 0, collect=false]
    T -->|flat-rate| T2{"Pricing.for(rate).qty(subTotal).matched?"}
    T2 -->|null| X9[option = null]
    T2 -->|có| OPT1[price = matched.price]
    T -->|ship-by| T3{charge_by}
    T3 -->|cart_total| T4[tier = Σ line.subTotal]
    T3 -->|weight| T5["tier = Σ convert(weight) × qty"]
    T4 --> T6{Pricing matched?}
    T5 --> T6
    T6 -->|MissingCurrencyPriceException|null| X10[option = null]
    T6 -->|có| T7["price = highest min_quantity <= tier<br/>hoặc base"]
    T7 --> OPT2
    T -->|collection| OPT3[Price 0, collect=true]

    OPT0 --> U[filter null → unique identifier → dispatch ShippingOptionResolvedEvent]
    OPT1 --> U
    OPT2 --> U
    OPT3 --> U
    X7 --> U
    X8 --> U
    X9 --> U
    X10 --> U
    U --> V["ShippingManifest.addOption (dedupe identifier)"]
    V --> W(["Collection of ShippingOption"])
```

### F-29 — Webhook processing

**Nguồn:** [`08-extension-packages.md:3921`](08-extension-packages.md#f43-webhook-processing) · **Heading:** `### F.4.3 Webhook processing`

**Trả lời câu hỏi:** Stripe webhook: verify → idempotency → job → authorize → order update.

```mermaid
flowchart TD
    A([POST /stripe/webhook]) --> B[StripeWebhookMiddleware:<br/>constructEvent payload, sig, secret]
    B --> C{Signature OK?}
    C -->|không| C1[abort 400 → Stripe retry]
    C -->|có| D{event.type ∈<br/>payment_intent.succeeded,<br/>payment_intent.payment_failed?}
    D -->|không| D1([200 empty — bỏ qua])
    D -->|có| E[WebhookController:<br/>constructEvent lại]
    E --> F{Signature OK?}
    F -->|không| F1[Log::error + 400 JSON]
    F -->|có| G[ProcessEventParameters:<br/>intentId = data.object.id<br/>orderId = data.object.metadata.order_id]
    G --> H[SELECT stripe_payment_intents<br/>WHERE intent_id]
    H --> I{model.processing_at != null?}
    I -->|có| I1([200 — không dispatch<br/>chống xử lý song song])
    I -->|không| J[UPDATE event_id = event.id]
    J --> K["dispatch ProcessStripeWebhook(intentId, orderId)<br/>delay 5s"]
    K --> L([200 webhook_successful:true])

    K -.-> M[Job handle]
    M --> N{orderId có giá trị?}
    N -->|có| O[Order::find orderId]
    O --> P{order.placed_at != null?}
    P -->|có| P1([return — đã xử lý])
    P -->|không| Q
    N -->|không| Q{cart = StripePaymentIntent.cart<br/>?? Cart WHERE meta->payment_intent}
    Q --> R{cart OR order?}
    R -->|không| R1[dispatch CartMissingForIntent<br/>broadcast PrivateChannel]
    R1 --> R2([return])
    R -->|có| S["Payments::driver('stripe')->withData payment_intent"]
    S --> T{order?}
    T -->|có| U["order(order).authorize"]
    T -->|không| V["cart(cart.calculate()).authorize"]
    U --> W{intent row final state?}
    V --> W
    W -->|có| W1(["FAIL: Payment intent already processed"])
    W -->|không| X{order.placed_at?}
    X -->|có| X1(["FAIL: Order already placed"])
    X -->|không| Y[GET /v1/payment_intents/id]
    Y --> Z{amount + currency khớp?}
    Z -->|không| Z1(["FAIL: Payment intent amount does not match order total"])
    Z -->|có| AA[UPDATE processing_at]
    AA --> AB{requires_capture && policy=automatic?}
    AB -->|có| AC[POST capture]
    AB -->|không| AD
    AC --> AD[UPDATE status]
    AD --> AE{order tồn tại?}
    AE -->|không| AF[cart.createOrder]
    AF --> AF1{Exception?}
    AF1 -->|có + intent succeeded| AF2[processed_at=now<br/>dispatch OrphanedPaymentIntentDetected<br/>FAIL]
    AF1 -->|có + khác| AF3[FAIL e.message]
    AF1 -->|không| AG
    AE -->|có| AG[UpdateOrderFromIntent:<br/>getCharges → StoreCharges → syncAddresses → update status/placed_at]
    AG --> AH[response = PaymentAuthorize success = order.placed_at]
    AH --> AI[dispatch PaymentAttemptEvent<br/>processed_at = now]
    AI --> AJ([return response])
```

---

## Cách dùng

| Bạn muốn biết | Xem |
|---|---|
| Product hiển thị khi nào | F-06, F-07 |
| Giá được resolve thế nào | F-09 |
| Thuế áp thế nào | F-10, F-11 |
| Discount được chọn/áp thế nào | F-12, F-13 |
| Giỏ hàng tính tiền thế nào | F-14 |
| Thêm vào giỏ có những validation gì | F-15 |
| Khi nào được tạo order | F-16 |
| Order được tạo qua những bước nào | F-17 |
| Payment authorize quyết định thế nào | F-18 |
| Draft vs placed khác gì | F-19 |
| Cart merge khi login thế nào | F-21 |
| Admin permission check thế nào | F-25 |
| Product form save làm gì | F-26 |
| Payment method nào được chọn | F-27 |
| Shipping rate tính thế nào | F-28 |
| Webhook xử lý thế nào | F-29 |

## Render

Mermaid render được trên GitHub/GitLab, VS Code (extension Mermaid), Obsidian, [mermaid.live](https://mermaid.live), hoặc `mmdc -i flowcharts-only.md -o out.svg`.
