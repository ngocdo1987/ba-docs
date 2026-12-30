# 55 Sequence diagram luồng xử lý — Lunar PHP

> Bộ sưu tập **chỉ các sequence diagram** (luồng tuần tự) trích từ bộ đặc tả BA Lunar, để tra cứu nhanh luồng end-to-end mà không phải mở toàn bộ tài liệu.

> Mỗi diagram giữ nguyên nội dung gốc, kèm link về vị trí nguồn.

---

## Tổng hợp

| Nhóm | Domain | Số sequence |
|---|---|---:|
| A | Nền tảng & kiến trúc | 1 |
| B | Core framework | 6 |
| C | Catalog | 7 |
| D | Pricing, Discount, Tax | 6 |
| E | Cart & Checkout | 10 |
| F | Order & Payment | 6 |
| G | Customer & Auth | 7 |
| H | Admin Filament | 6 |
| I | Extension packages | 6 |
| | **Tổng** | **55** |

> Đây là 55/92 sơ đồ của bộ đặc tả. 29 flowchart xem `flowcharts-only.md`; 4 state diagram xem `states-only.md`; toàn bộ xem `diagrams-index.md`.

---

## Mục lục nhanh

| ID | Sequence | Domain | Nguồn |
|---|---|---|---|
| **S-01** | Vòng đời request (Laravel) | A | [00-overview.md:126](00-overview.md#3-vòng-đời-request-laravel) |
| **S-02** | Service boot | B | [01-core-framework.md:5245](01-core-framework.md#211-service-boot) |
| **S-03** | Model resolution | B | [01-core-framework.md:5325](01-core-framework.md#212-model-resolution) |
| **S-04** | Pipeline execution (cart calculate) | B | [01-core-framework.md:5367](01-core-framework.md#213-pipeline-execution-cart-calculate) |
| **S-05** | Shipping options resolution | B | [01-core-framework.md:5455](01-core-framework.md#214-shipping-options-resolution-với-re-entrancy-guard) |
| **S-06** | Event dispatch (login → cart associate) | B | [01-core-framework.md:5493](01-core-framework.md#215-event-dispatch-login--cart-associate) |
| **S-07** | Attribute cast round-trip | B | [01-core-framework.md:5541](01-core-framework.md#216-attribute-cast-round-trip) |
| **S-08** | Product create | C | [02-catalog.md:2110](02-catalog.md#211-product-create) |
| **S-09** | Product publish | C | [02-catalog.md:2152](02-catalog.md#212-product-publish) |
| **S-10** | Variant create (ProductOptionsWidget) | C | [02-catalog.md:2177](02-catalog.md#213-variant-create-từ-productoptionswidget) |
| **S-11** | Collection tree move | C | [02-catalog.md:2233](02-catalog.md#214-collection-tree-move) |
| **S-12** | URL generation | C | [02-catalog.md:2271](02-catalog.md#215-url-generation) |
| **S-13** | Media upload | C | [02-catalog.md:2312](02-catalog.md#216-media-upload) |
| **S-14** | Search reindex | C | [02-catalog.md:2349](02-catalog.md#217-search-reindex) |
| **S-15** | Price resolution | D | [03-pricing-discount-tax.md:3334](03-pricing-discount-tax.md#181-price-resolution) |
| **S-16** | Discount apply — AmountOff percentage | D | [03-pricing-discount-tax.md:3373](03-pricing-discount-tax.md#182-discount-apply--amountoff-percentage) |
| **S-17** | Discount apply — BuyXGetY | D | [03-pricing-discount-tax.md:3429](03-pricing-discount-tax.md#183-discount-apply--buyxgety) |
| **S-18** | Tax breakdown — inclusive | D | [03-pricing-discount-tax.md:3491](03-pricing-discount-tax.md#184-tax-breakdown--inclusive) |
| **S-19** | Tax breakdown — exclusive | D | [03-pricing-discount-tax.md:3542](03-pricing-discount-tax.md#185-tax-breakdown--exclusive) |
| **S-20** | Coupon validation | D | [03-pricing-discount-tax.md:3570](03-pricing-discount-tax.md#186-coupon-validation) |
| **S-21** | Tạo cart (CartSession::current) | E | [04-cart-checkout.md:1962](04-cart-checkout.md#171-tạo-cart-cartsessioncurrent-với-auto_create) |
| **S-22** | Thêm vào cart | E | [04-cart-checkout.md:2006](04-cart-checkout.md#172-thêm-vào-cart) |
| **S-23** | Cập nhật line | E | [04-cart-checkout.md:2044](04-cart-checkout.md#173-cập-nhật-line) |
| **S-24** | Xóa line | E | [04-cart-checkout.md:2074](04-cart-checkout.md#174-xóa-line) |
| **S-25** | Set address | E | [04-cart-checkout.md:2103](04-cart-checkout.md#175-set-address) |
| **S-26** | Set shipping option | E | [04-cart-checkout.md:2135](04-cart-checkout.md#176-set-shipping-option) |
| **S-27** | Calculate | E | [04-cart-checkout.md:2169](04-cart-checkout.md#177-calculate) |
| **S-28** | Merge khi login | E | [04-cart-checkout.md:2237](04-cart-checkout.md#178-merge-khi-login) |
| **S-29** | Create order | E | [04-cart-checkout.md:2297](04-cart-checkout.md#179-create-order) |
| **S-30** | Estimate shipping | E | [04-cart-checkout.md:2366](04-cart-checkout.md#1710-estimate-shipping) |
| **S-31** | Tạo order từ cart | F | [05-order-payment.md:2123](05-order-payment.md#181-tạo-order-từ-cart) |
| **S-32** | Offline payment authorize | F | [05-order-payment.md:2189](05-order-payment.md#182-offline-payment-authorize) |
| **S-33** | Payment capture | F | [05-order-payment.md:2226](05-order-payment.md#183-payment-capture) |
| **S-34** | Refund | F | [05-order-payment.md:2264](05-order-payment.md#184-refund) |
| **S-35** | Status change | F | [05-order-payment.md:2303](05-order-payment.md#185-status-change) |
| **S-36** | New customer job | F | [05-order-payment.md:2340](05-order-payment.md#186-new-customer-job) |
| **S-37** | Customer registration | G | [06-customer-auth.md:1919](06-customer-auth.md#131-customer-registration-storefront--lunar-không-cung-cấp-đây-là-luồng-khuyến-nghị) |
| **S-38** | Login + cart merge | G | [06-customer-auth.md:1960](06-customer-auth.md#132-login--cart-merge-chi-tiết) |
| **S-39** | Address create | G | [06-customer-auth.md:2029](06-customer-auth.md#133-address-create-customer-address-book) |
| **S-40** | Customer group assignment | G | [06-customer-auth.md:2067](06-customer-auth.md#134-customer-group-assignment-product--group-với-scheduling) |
| **S-41** | Staff login (admin) | G | [06-customer-auth.md:2101](06-customer-auth.md#135-staff-login-admin-panel) |
| **S-42** | Permission check | G | [06-customer-auth.md:2136](06-customer-auth.md#136-permission-check-vào-resource) |
| **S-43** | Customer deletion (GDPR) | G | [06-customer-auth.md:2186](06-customer-auth.md#137-customer-deletion-gdpr-flow) |
| **S-44** | Admin login | H | [07-admin-filament.md:3644](07-admin-filament.md#231-sequence--admin-login) |
| **S-45** | Product create + publish | H | [07-admin-filament.md:3693](07-admin-filament.md#232-sequence--product-create--publish) |
| **S-46** | Order capture | H | [07-admin-filament.md:3762](07-admin-filament.md#233-sequence--order-capture) |
| **S-47** | Discount create | H | [07-admin-filament.md:3813](07-admin-filament.md#234-sequence--discount-create) |
| **S-48** | Media upload | H | [07-admin-filament.md:3868](07-admin-filament.md#235-sequence--media-upload) |
| **S-49** | Settings save (TaxZone) | H | [07-admin-filament.md:3920](07-admin-filament.md#236-sequence--settings-save-ví-dụ-taxzone) |
| **S-50** | Stripe payment (happy path) | I | [08-extension-packages.md:3451](08-extension-packages.md#f31-stripe-payment-happy-path-policy--automatic) |
| **S-51** | Stripe webhook | I | [08-extension-packages.md:3509](08-extension-packages.md#f32-stripe-webhook) |
| **S-52** | PayPal capture | I | [08-extension-packages.md:3567](08-extension-packages.md#f33-paypal-capture) |
| **S-53** | Opayo 3DS | I | [08-extension-packages.md:3615](08-extension-packages.md#f34-opayo-3ds) |
| **S-54** | Shipping option resolution | I | [08-extension-packages.md:3680](08-extension-packages.md#f35-shipping-option-resolution) |
| **S-55** | Search indexing | I | [08-extension-packages.md:3742](08-extension-packages.md#f36-search-indexing) |

---

## Nhóm A — Nền tảng & kiến trúc (`00-overview.md`)

### S-01 — Vòng đời request (Laravel)

**Nguồn:** [`00-overview.md:126`](00-overview.md#3-vòng-đời-request-laravel) · **Heading:** `## 3. Vòng đời request (Laravel)`

**Trả lời câu hỏi:** Request → router → middleware → controller → manager → pipeline → action → DB → response.

**Ngữ cảnh:** Lunar không có front controller riêng — nó chạy trong Laravel:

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

---

## Nhóm B — Core framework (`01-core-framework.md`)

### S-02 — Service boot

**Nguồn:** [`01-core-framework.md:5245`](01-core-framework.md#211-service-boot) · **Heading:** `## 21.1 Service boot`

**Trả lời câu hỏi:** `LunarServiceProvider::register()` + `boot()`: 21 binding, 19 observer, 7 command, 3 publish tag.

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

### S-03 — Model resolution

**Nguồn:** [`01-core-framework.md:5325`](01-core-framework.md#212-model-resolution) · **Heading:** `## 21.2 Model resolution`

**Trả lời câu hỏi:** `ModelManifest::get(contract)` → class → `newModelQuery` / `__callStatic` / `fireModelEvent`.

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

### S-04 — Pipeline execution (cart calculate)

**Nguồn:** [`01-core-framework.md:5367`](01-core-framework.md#213-pipeline-execution-cart-calculate) · **Heading:** `## 21.3 Pipeline execution (cart calculate)`

**Trả lời câu hỏi:** `Cart::calculate()` → `Pipeline::send` → 6 stage → `thenReturn` → `cacheProperties`.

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

### S-05 — Shipping options resolution

**Nguồn:** [`01-core-framework.md:5455`](01-core-framework.md#214-shipping-options-resolution-với-re-entrancy-guard) · **Heading:** `## 21.4 Shipping options resolution (với re-entrancy guard)`

**Trả lời câu hỏi:** `ShippingManifest::getOptions()` với re-entrancy guard + `ShippingModifiers` pipeline.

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

### S-06 — Event dispatch (login → cart associate)

**Nguồn:** [`01-core-framework.md:5493`](01-core-framework.md#215-event-dispatch-login--cart-associate) · **Heading:** `## 21.5 Event dispatch (login → cart associate)`

**Trả lời câu hỏi:** Laravel `Login` event → `CartSessionAuthListener` → associate/use cart.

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

### S-07 — Attribute cast round-trip

**Nguồn:** [`01-core-framework.md:5541`](01-core-framework.md#216-attribute-cast-round-trip) · **Heading:** `## 21.6 Attribute cast round-trip`

**Trả lời câu hỏi:** `attribute_data` JSON → `Collection<FieldType>` → `translateAttribute` → output.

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

## Nhóm C — Catalog (`02-catalog.md`)

### S-08 — Product create

**Nguồn:** [`02-catalog.md:2110`](02-catalog.md#211-product-create) · **Heading:** `### 21.1 Product create`

**Trả lời câu hỏi:** Admin tạo product: `attribute_data`, type, status draft, URL.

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

### S-09 — Product publish

**Nguồn:** [`02-catalog.md:2152`](02-catalog.md#212-product-publish) · **Heading:** `### 21.2 Product publish`

**Trả lời câu hỏi:** draft → published, channel sync, search index.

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

### S-10 — Variant create (ProductOptionsWidget)

**Nguồn:** [`02-catalog.md:2177`](02-catalog.md#213-variant-create-từ-productoptionswidget) · **Heading:** `### 21.3 Variant create (từ ProductOptionsWidget)`

**Trả lời câu hỏi:** Tổ hợp option value → variant + price + SKU.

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

### S-11 — Collection tree move

**Nguồn:** [`02-catalog.md:2233`](02-catalog.md#214-collection-tree-move) · **Heading:** `### 21.4 Collection tree move`

**Trả lời câu hỏi:** Nested set move: `_lft`/`_rgt`/`parent_id` rebuild.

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

### S-12 — URL generation

**Nguồn:** [`02-catalog.md:2271`](02-catalog.md#215-url-generation) · **Heading:** `### 21.5 URL generation`

**Trả lời câu hỏi:** `HasUrls` → slug → `urls` table, uniqueness per language.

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

### S-13 — Media upload

**Nguồn:** [`02-catalog.md:2312`](02-catalog.md#216-media-upload) · **Heading:** `### 21.6 Media upload`

**Trả lời câu hỏi:** Spatie medialibrary: upload → conversion → primary.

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

### S-14 — Search reindex

**Nguồn:** [`02-catalog.md:2349`](02-catalog.md#217-search-reindex) · **Heading:** `### 21.7 Search reindex`

**Trả lời câu hỏi:** Observer → Scout → Meilisearch.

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

## Nhóm D — Pricing, Discount, Tax (`03-pricing-discount-tax.md`)

### S-15 — Price resolution

**Nguồn:** [`03-pricing-discount-tax.md:3334`](03-pricing-discount-tax.md#181-price-resolution) · **Heading:** `### 18.1 Price resolution`

**Trả lời câu hỏi:** Currency → customer group → base/group/price break → pipeline.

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

### S-16 — Discount apply — AmountOff percentage

**Nguồn:** [`03-pricing-discount-tax.md:3373`](03-pricing-discount-tax.md#182-discount-apply--amountoff-percentage) · **Heading:** `### 18.2 Discount apply — AmountOff percentage`

**Trả lời câu hỏi:** `checkDiscountConditions` → `getEligibleLines` → loop lines.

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

### S-17 — Discount apply — BuyXGetY

**Nguồn:** [`03-pricing-discount-tax.md:3429`](03-pricing-discount-tax.md#183-discount-apply--buyxgety) · **Heading:** `### 18.3 Discount apply — BuyXGetY`

**Trả lời câu hỏi:** Conditions → reward qty → reward lines → free items.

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

### S-18 — Tax breakdown — inclusive

**Nguồn:** [`03-pricing-discount-tax.md:3491`](03-pricing-discount-tax.md#184-tax-breakdown--inclusive) · **Heading:** `### 18.4 Tax breakdown — inclusive`

**Trả lời câu hỏi:** `priceExTax = subTotal / (1 + pct)`, phân bổ amount cuối.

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

### S-19 — Tax breakdown — exclusive

**Nguồn:** [`03-pricing-discount-tax.md:3542`](03-pricing-discount-tax.md#185-tax-breakdown--exclusive) · **Heading:** `### 18.5 Tax breakdown — exclusive`

**Trả lời câu hỏi:** `result = subTotal * pct/100`.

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

### S-20 — Coupon validation

**Nguồn:** [`03-pricing-discount-tax.md:3570`](03-pricing-discount-tax.md#186-coupon-validation) · **Heading:** `### 18.6 Coupon validation`

**Trả lời câu hỏi:** `CouponValidator` → `Discount::active()->where(coupon)`.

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

## Nhóm E — Cart & Checkout (`04-cart-checkout.md`)

### S-21 — Tạo cart (CartSession::current)

**Nguồn:** [`04-cart-checkout.md:1962`](04-cart-checkout.md#171-tạo-cart-cartsessioncurrent-với-auto_create) · **Heading:** `### 17.1 Tạo cart (CartSession::current với auto_create)`

**Trả lời câu hỏi:** session → user cart → create new.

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

### S-22 — Thêm vào cart

**Nguồn:** [`04-cart-checkout.md:2006`](04-cart-checkout.md#172-thêm-vào-cart) · **Heading:** `### 17.2 Thêm vào cart`

**Trả lời câu hỏi:** Validate → `GetExistingCartLine` → merge/tạo line → recalculate.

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

### S-23 — Cập nhật line

**Nguồn:** [`04-cart-checkout.md:2044`](04-cart-checkout.md#173-cập-nhật-line) · **Heading:** `### 17.3 Cập nhật line`

**Trả lời câu hỏi:** Validate → `UpdateCartLine` → recalculate.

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

### S-24 — Xóa line

**Nguồn:** [`04-cart-checkout.md:2074`](04-cart-checkout.md#174-xóa-line) · **Heading:** `### 17.4 Xóa line`

**Trả lời câu hỏi:** Validate → `RemovePurchasable` → recalculate.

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

### S-25 — Set address

**Nguồn:** [`04-cart-checkout.md:2103`](04-cart-checkout.md#175-set-address) · **Heading:** `### 17.5 Set address`

**Trả lời câu hỏi:** `AddAddress` → xóa address cũ cùng type → tạo mới.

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

### S-26 — Set shipping option

**Nguồn:** [`04-cart-checkout.md:2135`](04-cart-checkout.md#176-set-shipping-option) · **Heading:** `### 17.6 Set shipping option`

**Trả lời câu hỏi:** `SetShippingOption` → lưu `shipping_option` identifier.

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

### S-27 — Calculate

**Nguồn:** [`04-cart-checkout.md:2169`](04-cart-checkout.md#177-calculate) · **Heading:** `### 17.7 Calculate`

**Trả lời câu hỏi:** 6 stage pipeline, mutation từng bước.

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

### S-28 — Merge khi login

**Nguồn:** [`04-cart-checkout.md:2237`](04-cart-checkout.md#178-merge-khi-login) · **Heading:** `### 17.8 Merge khi login`

**Trả lời câu hỏi:** `AssociateUser` → `MergeCart` → `merged_id`.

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

### S-29 — Create order

**Nguồn:** [`04-cart-checkout.md:2297`](04-cart-checkout.md#179-create-order) · **Heading:** `### 17.9 Create order`

**Trả lời câu hỏi:** Validate → `CreateOrder` action → transaction → pipeline.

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

### S-30 — Estimate shipping

**Nguồn:** [`04-cart-checkout.md:2366`](04-cart-checkout.md#1710-estimate-shipping) · **Heading:** `### 17.10 Estimate shipping`

**Trả lời câu hỏi:** calculate → `getEstimatedShipping` → override → calculate.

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

## Nhóm F — Order & Payment (`05-order-payment.md`)

### S-31 — Tạo order từ cart

**Nguồn:** [`05-order-payment.md:2123`](05-order-payment.md#181-tạo-order-từ-cart) · **Heading:** `### 18.1 Tạo order từ cart`

**Trả lời câu hỏi:** `CreateOrder` → transaction → 6 stage pipeline → mark discount.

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

### S-32 — Offline payment authorize

**Nguồn:** [`05-order-payment.md:2189`](05-order-payment.md#182-offline-payment-authorize) · **Heading:** `### 18.2 Offline payment authorize`

**Trả lời câu hỏi:** Tạo order nếu chưa có → set status → `placed_at` → event.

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

### S-33 — Payment capture

**Nguồn:** [`05-order-payment.md:2226`](05-order-payment.md#183-payment-capture) · **Heading:** `### 18.3 Payment capture`

**Trả lời câu hỏi:** Driver `capture()` → transaction record.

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

### S-34 — Refund

**Nguồn:** [`05-order-payment.md:2264`](05-order-payment.md#184-refund) · **Heading:** `### 18.4 Refund`

**Trả lời câu hỏi:** Driver `refund()` → transaction type refund.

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

### S-35 — Status change

**Nguồn:** [`05-order-payment.md:2303`](05-order-payment.md#185-status-change) · **Heading:** `### 18.5 Status change`

**Trả lời câu hỏi:** Update status → mailer/notification hook.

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

### S-36 — New customer job

**Nguồn:** [`05-order-payment.md:2340`](05-order-payment.md#186-new-customer-job) · **Heading:** `### 18.6 New customer job`

**Trả lời câu hỏi:** `MarkAsNewCustomer` job → flag `new_customer`.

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

## Nhóm G — Customer & Auth (`06-customer-auth.md`)

### S-37 — Customer registration

**Nguồn:** [`06-customer-auth.md:1919`](06-customer-auth.md#131-customer-registration-storefront--lunar-không-cung-cấp-đây-là-luồng-khuyến-nghị) · **Heading:** `### 13.1 Customer registration (storefront — Lunar không cung cấp, đây là luồng khuyến nghị)`

**Trả lời câu hỏi:** Storefront tự xây (Lunar không cung cấp) — luồng khuyến nghị.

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

### S-38 — Login + cart merge

**Nguồn:** [`06-customer-auth.md:1960`](06-customer-auth.md#132-login--cart-merge-chi-tiết) · **Heading:** `### 13.2 Login + cart merge (chi tiết)`

**Trả lời câu hỏi:** Laravel auth → `Login` event → cart associate.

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

### S-39 — Address create

**Nguồn:** [`06-customer-auth.md:2029`](06-customer-auth.md#133-address-create-customer-address-book) · **Heading:** `### 13.3 Address create (customer address book)`

**Trả lời câu hỏi:** Validate → default shipping/billing → observer.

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

### S-40 — Customer group assignment

**Nguồn:** [`06-customer-auth.md:2067`](06-customer-auth.md#134-customer-group-assignment-product--group-với-scheduling) · **Heading:** `### 13.4 Customer group assignment (product ↔ group với scheduling)`

**Trả lời câu hỏi:** Pivot `customer_group_product` với scheduling.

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

### S-41 — Staff login (admin)

**Nguồn:** [`06-customer-auth.md:2101`](06-customer-auth.md#135-staff-login-admin-panel) · **Heading:** `### 13.5 Staff login (admin panel)`

**Trả lời câu hỏi:** Filament login → guard `staff` → 2FA.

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

### S-42 — Permission check

**Nguồn:** [`06-customer-auth.md:2136`](06-customer-auth.md#136-permission-check-vào-resource) · **Heading:** `### 13.6 Permission check (vào resource)`

**Trả lời câu hỏi:** Policy → `canAccessPanel` → resource.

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

### S-43 — Customer deletion (GDPR)

**Nguồn:** [`06-customer-auth.md:2186`](06-customer-auth.md#137-customer-deletion-gdpr-flow) · **Heading:** `### 13.7 Customer deletion (GDPR flow)`

**Trả lời câu hỏi:** Soft delete → cascade addresses → giữ orders.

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

## Nhóm H — Admin Filament (`07-admin-filament.md`)

### S-44 — Admin login

**Nguồn:** [`07-admin-filament.md:3644`](07-admin-filament.md#231-sequence--admin-login) · **Heading:** `### 23.1 Sequence — Admin login`

**Trả lời câu hỏi:** Filament login page → guard → 2FA → panel.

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

### S-45 — Product create + publish

**Nguồn:** [`07-admin-filament.md:3693`](07-admin-filament.md#232-sequence--product-create--publish) · **Heading:** `### 23.2 Sequence — Product create + publish`

**Trả lời câu hỏi:** Form → attribute → variant → price → media → publish.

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

### S-46 — Order capture

**Nguồn:** [`07-admin-filament.md:3762`](07-admin-filament.md#233-sequence--order-capture) · **Heading:** `### 23.3 Sequence — Order capture`

**Trả lời câu hỏi:** Admin action → payment driver capture → transaction.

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

### S-47 — Discount create

**Nguồn:** [`07-admin-filament.md:3813`](07-admin-filament.md#234-sequence--discount-create) · **Heading:** `### 23.4 Sequence — Discount create`

**Trả lời câu hỏi:** Form → type → conditions → limitations → coupon.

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

### S-48 — Media upload

**Nguồn:** [`07-admin-filament.md:3868`](07-admin-filament.md#235-sequence--media-upload) · **Heading:** `### 23.5 Sequence — Media upload`

**Trả lời câu hỏi:** Spatie upload → conversion → primary.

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

### S-49 — Settings save (TaxZone)

**Nguồn:** [`07-admin-filament.md:3920`](07-admin-filament.md#236-sequence--settings-save-ví-dụ-taxzone) · **Heading:** `### 23.6 Sequence — Settings save (ví dụ TaxZone)`

**Trả lời câu hỏi:** Form → model → cache clear.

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

---

## Nhóm I — Extension packages (`08-extension-packages.md`)

### S-50 — Stripe payment (happy path)

**Nguồn:** [`08-extension-packages.md:3451`](08-extension-packages.md#f31-stripe-payment-happy-path-policy--automatic) · **Heading:** `### F.3.1 Stripe payment (happy path, policy = automatic)`

**Trả lời câu hỏi:** createIntent → confirm → authorize → capture.

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant FE as Storefront (Blade/Alpine)
    participant LW as Livewire PaymentForm
    participant APP as App Controller
    participant PM as PaymentManager
    participant SP as StripePaymentType
    participant SM as StripeManager
    participant ST as Stripe API
    participant DB as DB (stripe_payment_intents, orders, transactions)

    C->>FE: Mở trang checkout
    FE->>LW: render (mount)
    LW->>SM: Stripe::createIntent(cart)
    SM->>DB: getCartIntentId(cart) [meta / active row]
    alt Chưa có intent
        SM->>ST: POST /v1/payment_intents {amount, currency, automatic_payment_methods, capture_method}
        ST-->>SM: PaymentIntent {id, client_secret, status}
        SM->>DB: INSERT stripe_payment_intents {intent_id, status, cart_id}
    else Đã có intent
        SM->>ST: GET /v1/payment_intents/{id}
        ST-->>SM: PaymentIntent
    end
    LW-->>FE: client_secret
    FE->>ST: stripe.confirmPayment({elements, return_url, payment_method_data.billing_details})
    ST-->>FE: redirect về return_url?payment_intent=pi_...
    FE->>APP: POST /checkout/complete {payment_intent}
    APP->>PM: Payments::driver('stripe')->cart(cart)->withData({payment_intent})
    PM->>SP: authorize()
    SP->>DB: SELECT stripe_payment_intents WHERE intent_id
    SP->>SP: isActive? order placed? (guard)
    SP->>ST: GET /v1/payment_intents/{id}
    ST-->>SP: PaymentIntent {amount, currency, status, last_payment_error}
    SP->>SP: assertIntentMatchesTotal() [amount + currency]
    SP->>DB: UPDATE processing_at = now
    alt status = requires_capture AND policy = automatic
        SP->>ST: POST /v1/payment_intents/{id}/capture
        ST-->>SP: PaymentIntent (succeeded)
    end
    SP->>DB: UPDATE status = intent.status
    SP->>DB: cart->createOrder() [pipeline: FillOrderFromCart → ... → CreateShippingLine]
    SP->>ST: GET /v1/charges?payment_intent={id}
    ST-->>SP: charges[]
    SP->>DB: UPSERT transactions (type capture/intent/refund, reference=charge.id, meta=checks)
    opt sync_addresses && payment_method
        SP->>ST: GET /v1/payment_methods/{pm}
        SP->>DB: UPSERT order_addresses (billing/shipping)
    end
    SP->>DB: UPDATE orders {status: status_mapping[intent.status], placed_at: now}
    SP->>DB: UPDATE stripe_payment_intents {order_id, processed_at}
    SP-->>APP: PaymentAuthorize{success: true, orderId}
    APP-->>C: Trang cảm ơn / order confirmation
```

### S-51 — Stripe webhook

**Nguồn:** [`08-extension-packages.md:3509`](08-extension-packages.md#f32-stripe-webhook) · **Heading:** `### F.3.2 Stripe webhook`

**Trả lời câu hỏi:** Verify signature → idempotent → order status.

```mermaid
sequenceDiagram
    autonumber
    participant ST as Stripe
    participant MW as StripeWebhookMiddleware
    participant CT as WebhookController
    participant Q as Queue
    participant JB as ProcessStripeWebhook
    participant PM as PaymentManager
    participant SP as StripePaymentType
    participant DB as DB

    ST->>MW: POST /stripe/webhook (Stripe-Signature)
    MW->>MW: constructEvent(payload, sig, secret)
    alt Signature invalid
        MW-->>ST: 400
    end
    alt event.type NOT IN (payment_intent.succeeded, payment_intent.payment_failed)
        MW-->>ST: 200 (empty) — bỏ qua
    end
    MW->>CT: next(request)
    CT->>CT: constructEvent() lại lần 2
    CT->>CT: params = ProcessEventParameters(event) ⇒ {paymentIntentId, orderId?}
    CT->>DB: SELECT stripe_payment_intents WHERE intent_id
    alt processing_at IS NULL (chưa xử lý)
        CT->>DB: UPDATE event_id = event.id
        CT->>Q: dispatch ProcessStripeWebhook(intentId, orderId) delay 5s
    else Đang xử lý
        Note over CT: không dispatch (chống trùng)
    end
    CT-->>ST: 200 {webhook_successful: true}

    Q->>JB: handle()
    alt orderId có giá trị
        JB->>DB: Order::find(orderId)
        alt order.placed_at != null
            JB-->>Q: return (đã xử lý)
        end
    end
    alt Không có order
        JB->>DB: StripePaymentIntent.cart OR Cart WHERE meta->payment_intent
        alt Không tìm được cart & order
            JB->>JB: dispatch CartMissingForIntent (broadcast)
            JB-->>Q: return
        end
    end
    JB->>PM: Payments::driver('stripe')->withData({payment_intent})
    alt Có order
        JB->>SP: order(order)->authorize()
    else Có cart
        JB->>SP: cart(cart.calculate())->authorize()
    end
    SP->>DB: (như F.3.1 từ bước assertIntentMatchesTotal)
    Note over SP: Nếu intent đã final ⇒ FAIL "Payment intent already processed"
```

### S-52 — PayPal capture

**Nguồn:** [`08-extension-packages.md:3567`](08-extension-packages.md#f33-paypal-capture) · **Heading:** `### F.3.3 PayPal capture`

**Trả lời câu hỏi:** createOrder → capture → transaction.

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant FE as Storefront
    participant RT as POST /api/paypal/order
    participant PP as Paypal (HTTP)
    participant PA as PayPal API
    participant PT as PaypalPaymentType
    participant DB as DB

    C->>FE: Bấm "Pay with PayPal"
    FE->>RT: POST /api/paypal/order (CSRF + session)
    RT->>RT: CartSession::current()
    RT->>PP: buildInitialOrder(cart)
    PP->>PA: POST /v1/oauth2/token (BasicAuth, client_credentials)
    PA-->>PP: access_token
    PP->>PA: POST /v2/checkout/orders {intent:CAPTURE, purchase_units, payment_source.paypal}
    PA-->>PP: {id, links[]}
    PP-->>RT: array
    RT-->>FE: JSON {id, links}
    FE->>PA: PayPal JS SDK (approve) → redirect return_url?token={orderId}
    FE->>PT: Payments::driver('paypal')->withData({paypal_order_id})->cart(cart)->authorize()
    PT->>DB: cart.order ?: cart.createOrder()
    alt order.placed_at != null
        PT-->>FE: PaymentAuthorize{success:false, message:'This order has already been placed'}
    end
    PT->>PP: getOrder(orderId)
    PP->>PA: GET /v2/checkout/orders/{id}
    PA-->>PP: order
    alt order.name == 'RESOURCE_NOT_FOUND'
        PT-->>FE: PaymentAuthorize{success:false}
    end
    alt order.status == 'APPROVED'
        PT->>PP: capture(orderId)
        PP->>PA: POST /v2/checkout/orders/{id}/capture
        PA-->>PP: order (status COMPLETED?)
        alt status != 'COMPLETED'
            PT-->>FE: PaymentAuthorize{success:false}
        end
    end
    PT->>DB: INSERT transactions[] (purchase_units[].payments.captures[])
    PT->>DB: UPDATE orders {status: data.status ?? config.authorized, placed_at: now}
    PT-->>FE: PaymentAuthorize{success:true, orderId}
```

### S-53 — Opayo 3DS

**Nguồn:** [`08-extension-packages.md:3615`](08-extension-packages.md#f34-opayo-3ds) · **Heading:** `### F.3.4 Opayo 3DS`

**Trả lời câu hỏi:** 3DS challenge → callback → authorize.

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant FE as Browser (Alpine + sagepay.js)
    participant LW as Livewire PaymentForm
    participant OP as OpayoPaymentType
    participant OA as Opayo API
    participant ACS as ACS (ngân hàng)
    participant DB as DB

    C->>FE: Mở checkout
    LW->>OA: POST /merchant-session-keys {vendorName}
    OA-->>LW: merchantSessionKey
    LW-->>FE: merchantKey

    C->>FE: Nhập số thẻ + CVV + expiry
    FE->>FE: sagepayOwnForm({merchantSessionKey}).tokeniseCardDetails(...)
    FE->>OA: (qua sagepay.js) tokenise
    OA-->>FE: {cardIdentifier}
    FE->>LW: $wire.set(browser{...}); $wire.set(identifier); $wire.set(sessionKey)
    FE->>LW: $wire.call('process')

    LW->>OP: Payments::driver('opayo')->cart(cart)->withData({card_identifier, merchant_key, ip, accept, browser...})->authorize()
    OP->>DB: cart.order ?: cart.createOrder()
    OP->>OP: transactionType = policy=='automatic' ? 'Payment' : 'Deferred'
    OP->>OA: POST /transactions {transactionType, paymentMethod.card, SCA payload, ...}
    alt status == '3DAuth'
        OA-->>OP: {status:'3DAuth', acsUrl, acsTransId, dsTransId, cReq|paReq, transactionId}
        OP-->>LW: ThreeDSecureResponse{status: THREED_AUTH(20), ...}
        LW->>LW: showChallenge = true
        LW-->>FE: modal + iframe src=route(opayo.threed.iframe, {acsUrl, paReq, cReq})
        FE->>ACS: iframe POST acsUrl {PaReq|creq, TermUrl, MD}
        C->>ACS: Xác thực (OTP/app)
        ACS->>FE: POST opayo-threedsecure-response {PaRes|cres, MD, MDX}
        FE->>FE: dispatch CustomEvent('opayo_threed_secure_response')
        FE->>LW: $wire.call('processThreed', {pares, cres, md, mdx})
        LW->>OP: withData({cres, pares, transaction_id})->threedsecure()
        OP->>OA: POST /transactions/{id}/3d-secure-challenge {cRes} (hoặc /3d-secure {paRes})
        OA-->>OP: {statusCode, status, transactionId, paymentMethod, amount}
        alt statusCode == '4026'
            OP->>DB: INSERT transactions (success:false, card_type:'unknown')
            OP-->>LW: PaymentAuthorize{status: THREED_SECURE_FAILED(30)}
        else status == 'NotAuthenticated'
            OP-->>LW: PaymentAuthorize{status: THREED_SECURE_FAILED(30)}
        end
        OP->>OA: GET /transactions/{id} (retry tối đa 5 lần, sleep 1s)
        OA-->>OP: transaction {status:'Ok', avsCvcCheck, paymentMethod.card, amount}
        OP->>DB: INSERT transactions (type capture|intent, meta.threedSecure)
        OP->>DB: UPDATE orders {status: data.status ?? config.authorized, placed_at: now}
        OP-->>LW: PaymentAuthorize{status: AUTH_SUCCESSFUL(1)}
        LW->>LW: emit('opayoAuthorizationSuccessful')
    else status == 'Ok'
        OA-->>OP: transaction (đã authorize)
        OP->>OA: GET /transactions/{id}
        OP->>DB: INSERT transactions + UPDATE orders
        OP-->>LW: PaymentAuthorize{status: AUTH_SUCCESSFUL(1)}
    else khác
        OP-->>LW: PaymentAuthorize{status: AUTH_FAILED(40)}
        LW->>LW: emit('opayoAuthorizationFailed')
    end
```

### S-54 — Shipping option resolution

**Nguồn:** [`08-extension-packages.md:3680`](08-extension-packages.md#f35-shipping-option-resolution) · **Heading:** `### F.3.5 Shipping option resolution`

**Trả lời câu hỏi:** Zone → rate → option.

```mermaid
sequenceDiagram
    autonumber
    participant APP as App / Storefront
    participant SM as ShippingManifest
    participant MOD as ShippingModifier
    participant RR as ShippingRateResolver
    participant ZR as ShippingZoneResolver
    participant PM as PostcodeManager
    participant OR as ShippingOptionResolver
    participant DRV as Driver (ShipBy/...)
    participant PR as PricingManager
    participant DB as DB

    APP->>SM: getOptions(cart)
    alt resolving == true (re-entrant)
        SM-->>APP: options hiện có
    end
    SM->>SM: resolving = true
    SM->>MOD: handle(cart, next) [qua Pipeline]
    MOD->>RR: Shipping::shippingRates(cart)
    RR->>RR: cart(cart): stock, cartWeightKg, customerGroups, postcode/country/state
    RR->>ZR: Shipping::zones()->country()->state()->postcode(lookup)
    ZR->>PM: PostcodeLookup.getParts()
    PM->>PM: Postcode::country(country)->getParts(postcode, country)
    PM-->>ZR: parts[]
    ZR->>DB: SELECT shipping_zones WHERE type='unrestricted' OR (countries|states|postcodes match)
    DB-->>ZR: zones[]
    ZR-->>RR: zones
    RR->>RR: get(): guard postcode+country
    loop mỗi zone
        RR->>DB: zone.rates
        RR->>RR: reject: !enabled
        RR->>DB: rate.shippingMethod()->customerGroup(groups)->first()
        RR->>RR: reject: method null / isAvailable()==false
        RR->>RR: reject: stock_available && !allInStock
        RR->>RR: reject: weight ngoài [min,max] (convert unit)
    end
    RR-->>MOD: shippingRates (unique theo method.code)
    MOD->>OR: Shipping::shippingOptions(cart)->get(ShippingOptionLookup(rates))
    loop mỗi rate
        OR->>DB: rate.getShippingOption(cart)
        Note over OR,DB: tax class = default | highest | callable
        OR->>DRV: shippingMethod.driver().resolve(ShippingOptionRequest)
        DRV->>DB: zone.shippingExclusions()->whereHas(exclusions, productIds)
        alt có exclusion
            DRV-->>OR: null
        end
        DRV->>PR: Pricing::for(rate)->currency()->customerGroups()->qty(tier)->get()
        PR-->>DRV: PricingResponse{matched, base, priceBreaks, customerGroupPrices}
        DRV-->>OR: ShippingOption{identifier, price, taxClass, option: zone.name, collect?}
    end
    OR->>OR: filter(null) → unique(identifier) → dispatch ShippingOptionResolvedEvent
    OR-->>MOD: options
    MOD->>SM: addOption(option) cho mỗi option (dedupe theo identifier)
    MOD->>MOD: next(cart)
    SM->>SM: resolving = false
    SM-->>APP: Collection<ShippingOption>
```

### S-55 — Search indexing

**Nguồn:** [`08-extension-packages.md:3742`](08-extension-packages.md#f36-search-indexing) · **Heading:** `### F.3.6 Search indexing`

**Trả lời câu hỏi:** Observer → Scout → Meilisearch.

```mermaid
sequenceDiagram
    autonumber
    participant APP as App (Product save)
    participant MDL as Model (Searchable trait)
    participant SC as Laravel Scout
    participant IX as ScoutIndexer / ProductIndexer
    participant AM as AttributeManifest
    participant EN as Scout Engine (meilisearch/typesense/database)
    participant IDX as Index

    APP->>MDL: save() / update()
    MDL->>SC: (Scout observer) searchable()
    SC->>MDL: searchableAs()
    MDL->>IX: indexer().searchableAs(model)
    IX-->>MDL: config('scout.prefix') + table name
    SC->>MDL: toSearchableArray()
    MDL->>IX: indexer().toSearchableArray(model, config('scout.driver'))
    IX->>AM: getSearchableAttributes(model.getMorphClass())
    AM-->>IX: attributes[]
    IX->>IX: mapSearchableAttributes: TranslatedText → {handle}_{locale}, else attr(handle)
    IX-->>MDL: {id, status, product_type, brand, created_at, skus, thumbnail, ...attrs}
    SC->>MDL: searchableUsing()
    MDL->>MDL: config('lunar.search.engine_map')[Model] ?? default
    SC->>EN: update(index, id, document)
    EN->>IDX: PUT document
    IDX-->>EN: taskUid
    EN->>EN: waitForTask (meilisearch)
    Note over IDX: filterable/sortable đã được set bởi<br/>php artisan lunar:meilisearch:setup
```

---

## Cách dùng

| Bạn muốn biết | Xem |
|---|---|
| Một request đi qua những đâu | S-01 |
| Service boot làm gì | S-02 |
| Model manifest resolve thế nào | S-03 |
| Pipeline chạy thế nào | S-04 |
| Shipping options lấy thế nào | S-05 |
| Product publish thế nào | S-09 |
| Variant sinh ra sao | S-10 |
| Giá resolve thế nào | S-15 |
| Discount áp thế nào | S-16, S-17 |
| Tax tính thế nào | S-18, S-19 |
| Giỏ hàng tính tiền thế nào | S-27 |
| Cart merge khi login thế nào | S-28 |
| Order tạo thế nào | S-29, S-31 |
| Payment authorize thế nào | S-32 |
| Refund thế nào | S-34 |
| Login + cart merge thế nào | S-38 |
| Admin product create thế nào | S-45 |
| Stripe payment thế nào | S-50, S-51 |
| Shipping rate tính thế nào | S-54 |

## Render

Mermaid render được trên GitHub/GitLab, VS Code (extension Mermaid), Obsidian, [mermaid.live](https://mermaid.live), hoặc `mmdc -i sequences-only.md -o out.svg`.
