# 08 — Extension Packages (Stripe · PayPal · Opayo · Search · Table Rate Shipping)

> **Mục đích**: Đặc tả nghiệp vụ (BA spec) cho 6 package mở rộng của Lunar PHP, đủ chi tiết để một team khác **rebuild bằng ngôn ngữ/framework khác** mà không cần đọc lại source PHP.
>
> **Nguồn**: `packages/stripe`, `packages/paypal`, `packages/opayo`, `packages/search`, `packages/meilisearch`, `packages/table-rate-shipping`, `packages/core` (điểm tích hợp), `tests/{stripe,opayo,shipping,search}`.
>
> **Quy ước đọc**:
> - Mọi số tiền trong Lunar là **integer minor units** (cents). `Currency.factor = 10^decimal_places`.
> - `decimal = int / factor`; `int = round(decimal * factor)`.
> - Ký hiệu `→` = gọi tuần tự; `⇒` = kết quả/trả về.
> - Đường dẫn file tính từ `packages/<package>/`.
> - Các nhận xét **[BUG]** / **[QUIRK]** là hành vi thực tế của code, **không phải** ý định thiết kế — team rebuild phải quyết định giữ hay sửa (xem §26).

---

## 0. Bảng tổng hợp 6 package

| Package | composer name | Namespace | LOC src | File src | DB table | Route | Config | UI |
|---|---|---|---:|---:|---|---|---|---|
| Stripe | `lunarphp/stripe` | `Lunar\Stripe\` | 1.672 | 23 | `stripe_payment_intents` | `POST stripe/webhook` | `config/lunar/stripe.php` | Livewire `stripe.payment` + Blade |
| PayPal | `lunarphp/paypal` | `Lunar\Paypal\` | 413 | 7 | **không có** | `POST api/paypal/order` | **không có** (dùng `services.paypal.*`) | không (headless) |
| Opayo | `lunarphp/opayo` | `Lunar\Opayo\` | 1.231 | 11 | `opayo_tokens` | `GET opayo-threedsecure`, `POST opayo-threedsecure-response` | `config/lunar/opayo.php` | Livewire `opayo.payment` + Blade + JS |
| Search | `lunarphp/search` | `Lunar\Search\` | 881 | 16 | — | — | `config/lunar/search.php` (merge) | — |
| Meilisearch | `lunarphp/meilisearch` | `Lunar\Meilisearch\` | 98 | 2 | — | — | — | CLI command |
| Table Rate Shipping | `lunarphp/table-rate-shipping` | `Lunar\Shipping\` | 4.079 | 52 | 10 bảng `shipping_*` + 3 pivot | **không có route** | `config/lunar/shipping-tables.php` | 3 Filament Resource |

**Điểm chung quan trọng**: cả 3 payment package đều **không** tự đăng ký vào `config('lunar.payments.types')`. Ứng dụng phải tự thêm:

```php
// config/lunar/payments.php (app publish)
'types' => [
    'stripe' => ['driver' => 'stripe', 'authorized' => 'payment-received'],
    'paypal' => ['driver' => 'paypal', 'authorized' => 'payment-received'],
    'opayo'  => ['driver' => 'opayo',  'authorized' => 'payment-received'],
],
```

`PaymentManager::createDriver()` (`core/src/Managers/PaymentManager.php:28-53`) đọc `config("lunar.payments.types.{$driver}")`, lấy `$type['driver']` làm tên driver thật, resolve qua `customCreators` (do `Payments::extend()` đăng ký), rồi **luôn** gọi `->setConfig($type ?? [])`. Vì vậy `$this->config['authorized']` chỉ có giá trị nếu app khai báo entry này.

---

# PART A — STRIPE

## A.1 (#1) Cấu trúc package, Service Provider, Config

### A.1.1 Cây file

```
stripe/
├── composer.json                  require: php ^8.3, lunarphp/core self.version, stripe/stripe-php ^16.0
├── config/stripe.php              → merge thành key 'lunar.stripe'
├── database/migrations/
│   └── 2024_07_31_100000_create_stripe_payment_intents_table.php
├── routes/webhooks.php
├── resources/views/stripe/components/payment-form.blade.php
├── resources/responses/*.json     9 fixture JSON (charge, charges, payment_intent_*, payment_method*, refund)
└── src/
    ├── StripePaymentsServiceProvider.php
    ├── StripePaymentType.php                 ← driver chính (implements PaymentTypeInterface qua AbstractPayment)
    ├── StripeManager.php (Managers/)          ← wrapper Stripe SDK + currency rescale
    ├── MockClient.php                         ← test double cho Stripe\HttpClient\ClientInterface
    ├── Models/StripePaymentIntent.php
    ├── Enums/CancellationReason.php
    ├── Facades/Stripe.php                     ← accessor 'lunar:stripe'
    ├── Actions/{ConstructWebhookEvent, ProcessEventParameters, StoreAddressInformation, StoreCharges, UpdateOrderFromIntent}.php
    ├── Concerns/{ConstructsWebhookEvent, ProcessesEventParameters}.php   ← interface
    ├── DataTransferObjects/{EventParameters, OrderIntent}.php
    ├── Events/OrphanedPaymentIntentDetected.php
    ├── Events/Webhook/CartMissingForIntent.php
    ├── Http/Controllers/WebhookController.php
    ├── Http/Middleware/StripeWebhookMiddleware.php
    ├── Jobs/ProcessStripeWebhook.php
    ├── Pipelines/UpdateOrderFromCharges.php   ← STUB rỗng, dead code
    └── Components/PaymentForm.php             ← Livewire
```

### A.1.2 Service provider — `StripePaymentsServiceProvider::boot()`

Thứ tự thực thi (chính xác):

| # | Hành động | Chi tiết |
|---|---|---|
| 1 | `Payments::extend('stripe', fn($app) => $app->make(StripePaymentType::class))` | Đăng ký payment driver tên `stripe` vào `PaymentManager::customCreators` |
| 2 | `Cart::resolveRelationUsing('paymentIntents', fn(CartContract $cart) => $cart->hasMany(StripePaymentIntent::class))` | Thêm quan hệ runtime `cart->paymentIntents` (không sửa model Cart) |
| 3 | `$app->bind(ProcessesEventParameters::class, ProcessEventParameters::class)` | Cho phép app override cách đọc event → (intentId, orderId) |
| 4 | `$app->bind(ConstructsWebhookEvent::class, ConstructWebhookEvent::class)` | Cho phép app override verify signature |
| 5 | `$app->singleton('lunar:stripe', StripeManager::class)` | Container key cho Facade |
| 6 | `Blade::directive('stripeScripts')` → `<script src="https://js.stripe.com/v3/"></script>` | Dùng `@stripeScripts` trong layout |
| 7 | `loadViewsFrom(__DIR__.'/../resources/views', 'lunar')` | View namespace `lunar::stripe.*` |
| 8 | `loadRoutesFrom(__DIR__.'/../routes/webhooks.php')` | Luôn load (không có config bật/tắt) |
| 9 | `loadMigrationsFrom(...)` **nếu** `!config('lunar.database.disable_migrations')` | |
| 10 | `mergeConfigFrom(config/stripe.php, 'lunar.stripe')` | |
| 11 | publish tags: `lunar.stripe.config` → `config/lunar/stripe.php`; `lunar.stripe.components` → `resources/views/vendor/lunar` | |
| 12 | `if (class_exists(Livewire::class)) Livewire::component('stripe.payment', PaymentForm::class)` | Guard để dùng headless không cần Livewire |

`register()` rỗng.

### A.1.3 Config keys — `config('lunar.stripe.*')`

| Key | Kiểu | Default | Ý nghĩa nghiệp vụ |
|---|---|---|---|
| `webhook_path` | string | `'stripe/webhook'` | Path đăng ký trên Stripe Dashboard. Route name `lunar.stripe.webhook` |
| `policy` | `'automatic'` \| `'manual'` | `'automatic'` | **Đồng thời** là `capture_method` gửi Stripe **và** cờ auto-capture nội bộ. `automatic` = charge ngay; `manual` = authorize rồi capture sau |
| `sync_addresses` | bool | `true` | Cho phép ghi đè địa chỉ billing/shipping của Order từ dữ liệu Stripe (hữu ích cho express checkout) |
| `allow_partial_payment` | bool | `false` | Nếu `true`, bỏ qua kiểm tra `intent.amount == order.total` (dùng cho deposit/partial) |
| `status_mapping` | map Stripe status → Lunar order status | xem dưới | Map status của PaymentIntent sang `orders.status` |
| `actions.store_charges` | class-string | `StoreCharges::class` | **Khai báo nhưng KHÔNG được dùng** — `UpdateOrderFromIntent` hardcode `app(StoreCharges::class)` **[BUG/QUIRK]** |

`status_mapping` mặc định:

| Stripe `PaymentIntent::STATUS_*` | giá trị thật | → `orders.status` |
|---|---|---|
| `REQUIRES_CAPTURE` | `requires_capture` | `requires-capture` |
| `CANCELED` | `canceled` | `cancelled` |
| `PROCESSING` | `processing` | `processing` |
| `REQUIRES_ACTION` | `requires_action` | `awaiting-payment` |
| `REQUIRES_CONFIRMATION` | `requires_confirmation` | `auth-pending` |
| `REQUIRES_PAYMENT_METHOD` | `requires_payment_method` | `failed` |
| `SUCCEEDED` | `succeeded` | `payment-received` |

Fallback: nếu status không có trong map ⇒ dùng nguyên status Stripe làm `orders.status`.

### A.1.4 Credentials — đọc từ `config('services.stripe.*')`, KHÔNG phải package config

| Key | Dùng ở đâu |
|---|---|
| `services.stripe.key` | `StripeManager::__construct()` → `Stripe::setApiKey()`; `StripeManager::getClient()` → `new StripeClient(['api_key' => ...])` |
| `services.stripe.public_key` | Blade view `payment-form.blade.php`: `Stripe('{{ config('services.stripe.public_key') }}')` |
| `services.stripe.webhooks.lunar` | Middleware + Controller verify signature |

> **Không có** key `publishable_key` / `secret` trong package config. Team rebuild nên gộp thành `stripe.publishable_key`, `stripe.secret`, `stripe.webhook_secret`.

---

## A.2 (#2) Luồng thanh toán: create intent → confirm → capture → refund

### A.2.1 Use case

| ID | Tên | Actor | Precondition | Postcondition |
|---|---|---|---|---|
| UC-STR-01 | Tạo PaymentIntent cho cart | Storefront (server) | Cart đã `calculate()`, có `total` & `currency` | `stripe_payment_intents` có row `status = intent.status`; trả `client_secret` cho FE |
| UC-STR-02 | Đồng bộ số tiền intent | Storefront | Cart thay đổi (thêm ship, discount) | `paymentIntents.update(id, {amount})` |
| UC-STR-03 | Cập nhật địa chỉ ship lên intent | Storefront | Cart có `shippingAddress` | `paymentIntents.update(id, {shipping})` |
| UC-STR-04 | Huỷ intent | Storefront/Admin | Cart bị bỏ | Stripe intent `canceled`; row local `status=canceled`, `processing_at=processed_at=now` |
| UC-STR-05 | Authorize (confirm + capture + tạo order) | Storefront/Webhook | FE đã `stripe.confirmPayment()` | Order `placed_at` set nếu intent `succeeded`; transaction rows được ghi |
| UC-STR-06 | Capture một transaction (manual policy) | Admin | Transaction type `intent` | Transaction `capture` mới; intent `succeeded` |
| UC-STR-07 | Refund (full/partial) | Admin | Transaction `capture` | Transaction `refund` mới |
| UC-STR-08 | Xem payment checks (AVS/CVC) | Admin | Transaction có `meta` | `PaymentChecks` gồm 0–3 check |

### A.2.2 `StripeManager` — API bề mặt

```php
StripeManager::__construct()                       // Stripe::setApiKey(config('services.stripe.key'))
getClient(): StripeClient                          // new StripeClient(['api_key' => ...])
getCartIntentId(Cart): ?string                     // cart.meta['payment_intent'] ?? cart.paymentIntents()->active()->first()?->intent_id
fetchOrCreateIntent(Cart, array $opts = []): PaymentIntent
getPaymentMethod(string $pmId): ?PaymentMethod      // null nếu ApiErrorException
createIntent(Cart, array $opts = []): PaymentIntent
updateShippingAddress(Cart): void
updateIntent(Cart, array $values): void             // no-op nếu không có intentId
updateIntentById(string $id, array $values): void
syncIntent(Cart): void                              // cart.calculate() rồi update amount
cancelIntent(Cart, CancellationReason): void        // nuốt toàn bộ exception
fetchIntent(string $id, $options = null): ?PaymentIntent   // null nếu InvalidRequestException
getCharges(string $piId): Collection                // [] nếu lỗi
getCharge(string $chargeId): Charge
static toStripeAmount(int $value, Currency): int
static fromStripeAmount(int $amount, Currency): int
protected buildIntent(int $value, string $code, array $opts): PaymentIntent
```

**`createIntent` chi tiết** (`Managers/StripeManager.php:79-104`):

```
1. existingId = getCartIntentId(cart)
2. nếu existingId && fetchIntent(existingId) ⇒ RETURN intent đó (KHÔNG update amount)
3. paymentIntent = buildIntent(toStripeAmount(cart.total.value, cart.currency), cart.currency.code, opts)
4. cart.paymentIntents()->create({intent_id, status})
5. RETURN paymentIntent
```

**`buildIntent` payload** (`:283-296`):

```json
{
  "amount": <int, Stripe sub-unit>,
  "currency": "<ISO code, giữ nguyên case của Currency.code>",
  "automatic_payment_methods": { "enabled": true },
  "capture_method": "automatic" | "manual",     // = config('lunar.stripe.policy','automatic')
  ...$opts                                       // spread sau cùng → opts ghi đè được mọi key
}
```

- **Idempotency**: **KHÔNG** dùng `Idempotency-Key`. Tính idempotent đạt được bằng cách lưu `intent_id` vào `stripe_payment_intents` + `cart.meta['payment_intent']` và luôn `fetchIntent` trước khi tạo. Rủi ro: 2 request đồng thời có thể tạo 2 intent (race condition) → cần unique index hoặc lock khi rebuild.
- **Metadata**: `buildIntent` **không set** `metadata`. Vì vậy `ProcessEventParameters` đọc `metadata.order_id` thường = `null` cho flow cart. Muốn webhook map trực tiếp sang order, app phải tự truyền `['metadata' => ['order_id' => $id]]` qua `$opts`.

**`updateShippingAddress`** map sang Stripe:

```json
{ "shipping": {
    "name": "<first_name> <last_name>",
    "phone": "<contact_phone>",
    "address": { "city","country"(iso2),"line1","line2","postal_code","state" }
}}
```

**`cancelIntent`**: `paymentIntents->cancel($id, ['cancellation_reason' => $reason->value])`; sau đó update local row `status=canceled, processing_at=now, processed_at=now`. Mọi exception bị nuốt (`catch (\Exception $e) {}`) — không log.

`CancellationReason` enum: `duplicate`, `fraudulent`, `requested_by_customer`, `abandoned`.

### A.2.3 `StripePaymentType::authorize()` — thuật toán đầy đủ

Đây là **trái tim** của Stripe driver. Input: `$this->data['payment_intent']` (string), optional `$this->cart`, `$this->order`.

```
B1  paymentIntentId = data['payment_intent']
B2  model = StripePaymentIntent::where('intent_id', id)->first()
B3  IF model EXISTS AND NOT model->isActive():
        FAIL "Payment intent already processed" (dispatch PaymentAttemptEvent)
B4  order = this.order ?: (cart.draftOrder ?: cart.completedOrder)
B5  IF order EXISTS AND order->isPlaced():
        FAIL "Order already placed" (orderId)
B6  intent = stripe->paymentIntents->retrieve(paymentIntentId)
B7  IF intent NULL: FAIL "Unable to locate payment intent"
B8  IF failure = assertIntentMatchesTotal(): RETURN failure
B9  IF model NULL: model = StripePaymentIntent::create({intent_id, cart_id: cart.id ?: order.cart_id, order_id: order?.id})
B10 model->update({processing_at: now()})
B11 IF intent.status == 'requires_capture' AND policy == 'automatic':
        intent = stripe->paymentIntents->capture(paymentIntentId)
B12 model.status = intent.status; model.save()          // sync TRƯỚC khi làm gì tiếp
B13 IF order NULL:
        TRY order = cart->createOrder(); model.order_id = order.id; model.save()
        CATCH (DisallowMultipleCartOrdersException | CartException $e):
            IF intent.status == 'succeeded':
                model.processed_at = now(); model.save()
                dispatch OrphanedPaymentIntentDetected(intentId, cart?.id, e.message)
            FAIL e.getMessage() (orderId)
B14 order = UpdateOrderFromIntent::execute(order, intent)
B15 response = PaymentAuthorize(success: (bool) order.placed_at,
                                message: intent.last_payment_error,
                                orderId: order.id, paymentType: 'stripe')
B16 dispatch PaymentAttemptEvent(response)
B17 model.processed_at = now(); model.save()
B18 RETURN response
```

**Ghi chú thiết kế quan trọng**:
- B12 sync status **trước** B13 là có chủ ý: nếu tạo order fail, row local vẫn phản ánh đúng thực tế Stripe (test `syncs payment intent status when order creation fails on a succeeded stripe intent`).
- `isActive()` = `status != null && status NOT IN ('canceled','succeeded')`. Row `status = null` bị coi là **không active** ⇒ lần authorize đầu tiên sau khi tạo row vẫn OK vì B3 chỉ fail khi `model` tồn tại **và** `!isActive()`; row mới tạo ở B9 có `status = null` nhưng B3 đã chạy trước đó.
- `success` **không** phải `intent.status == 'succeeded'` mà là `order.placed_at != null`. Vì `UpdateOrderFromIntent` chỉ set `placed_at` khi `succeeded`, hai cách tương đương — **trừ** trường hợp order đã có `placed_at` từ trước (B5 chặn) hoặc `charges` rỗng + không `requires_capture` (khi đó `placed_at` không được set dù intent `succeeded`).

**`assertIntentMatchesTotal()`** (`StripePaymentType.php:198-236`):

```
IF allowPartialPayment: RETURN null (pass)
IF this.order:
    expectedAmount = order.total.value
    expectedCurrency = order.currency_code
    currency = order.currency
ELSE:
    calculated = cart.calculate()
    expectedAmount = calculated.total.value
    expectedCurrency = calculated.currency.code
    currency = calculated.currency
amountMatches   = StripeManager::toStripeAmount(expectedAmount, currency) === (int) intent.amount
currencyMatches = lower(expectedCurrency) === lower(intent.currency)
IF both: RETURN null
FAIL "Payment intent amount does not match order total"
```

⇒ **Không** phân biệt lỗi amount vs currency: cả hai đều trả cùng message.

### A.2.4 `capture()` — `StripePaymentType.php:238-270`

```
payload = {}
IF amount > 0: payload.amount_to_capture = toStripeAmount(amount, transaction.order.currency)
charge = Stripe::getCharge(transaction.reference)          // reference = charge id (ch_...)
paymentIntent = Stripe::fetchIntent(charge.payment_intent)
TRY response = stripe->paymentIntents->capture(paymentIntent.id, payload)
CATCH InvalidRequestException e: RETURN PaymentCapture(success:false, message:e.message)
UpdateOrderFromIntent::execute(transaction.order, paymentIntent)   // ⚠ dùng intent TRƯỚC capture
RETURN PaymentCapture(success:true)
```

**[QUIRK]** `UpdateOrderFromIntent` được gọi với `$paymentIntent` **fetch trước** khi capture ⇒ status vẫn có thể là `requires_capture`, nên `orders.status` có thể không chuyển sang `payment-received` ngay. Rebuild nên fetch lại sau capture.
**[QUIRK]** `$response` (kết quả capture) bị bỏ qua hoàn toàn — không set status, không đọc `$response->status`.

### A.2.5 `refund()` — `StripePaymentType.php:272-310`

```
charge = Stripe::getCharge(transaction.reference)
TRY refund = stripe->refunds->create({
        payment_intent: charge.payment_intent,
        amount: toStripeAmount(amount, transaction.order.currency)   // amount=0 ⇒ gửi 0 (!)
    })
CATCH InvalidRequestException e: RETURN PaymentRefund(success:false, message:e.message)

transaction.order.transactions()->create({
    success: refund.status != 'failed',
    type: 'refund',
    driver: 'stripe',
    amount: fromStripeAmount(refund.amount, order.currency),
    reference: refund.payment_intent,        // ⚠ là PI id, KHÔNG phải refund id
    status: refund.status,
    notes: $notes,
    card_type: transaction.card_type,
    last_four: transaction.last_four,
})
RETURN PaymentRefund(success: true)          // ⚠ luôn true kể cả refund.status='failed'
```

**[BUG]** `amount = 0` sẽ gửi `amount: 0` lên Stripe thay vì bỏ key (refund toàn phần). Stripe API coi `amount: 0` là invalid.
**[BUG]** `success: true` bất kể `refund.status`.
**[BUG]** `reference` lưu PI id ⇒ không thể refund lại chính transaction refund đó; cũng không trace được refund id.

### A.2.6 `getPaymentChecks()` — `StripePaymentType.php:312-360`

Đọc `$transaction->meta` (AsArrayObject), map:

| meta key | label | successful |
|---|---|---|
| `address_line1_check` | `Address Line 1` | `== 'pass'` |
| `address_postal_code_check` | `Postal Code` | `== 'pass'` |
| `cvc_check` | `CVC Check` | `== 'pass'` |

`message` = giá trị thô (`pass`/`fail`/`unavailable`/`unchecked`). Key không tồn tại ⇒ bỏ qua check đó.

---

## A.3 (#3) Models — **xác nhận tên thật**

### A.3.1 Kết luận điều tra

| Model được hỏi | Có tồn tại? | Ghi chú |
|---|---|---|
| `StripePaymentIntent` | ✅ **CÓ** | `src/Models/StripePaymentIntent.php` |
| `StripeCustomer` | ❌ **KHÔNG** | Không có file, không có bảng. Stripe customer id không được lưu; `paymentIntent->customer` bị bỏ qua |
| `StripePaymentMethod` | ❌ **KHÔNG** | Không có model/bảng. Payment method chỉ được **đọc tạm** qua `StripeManager::getPaymentMethod()` để lấy `billing_details` rồi discard |

⇒ Rebuild **không cần** 2 bảng customer/payment-method. Nếu cần lưu thẻ để tái sử dụng, phải tự thiết kế (Lunar Stripe không hỗ trợ saved cards — xem §A.5).

### A.3.2 `StripePaymentIntent`

```php
namespace Lunar\Stripe\Models;
class StripePaymentIntent extends BaseModel {
    const FINAL_STATES = [PaymentIntent::STATUS_CANCELED, PaymentIntent::STATUS_SUCCEEDED];
    protected $guarded = [];
    public function cart(): BelongsTo            // belongsTo(Cart::modelClass(), 'cart_id')
    public function scopeActive(Builder $q): Builder   // whereNotIn('status', FINAL_STATES)
    public function isActive(): bool             // $this->status && !in_array($this->status, FINAL_STATES)
}
```

Bảng `{prefix}stripe_payment_intents`:

| Cột | Kiểu | Null | Index/FK | Ý nghĩa |
|---|---|---|---|---|
| `id` | bigint PK | | | |
| `cart_id` | FK → `{prefix}carts` | no | FK | Cart sinh ra intent |
| `order_id` | FK → `{prefix}orders` | **yes** | FK | Order được gán sau khi tạo order thành công |
| `intent_id` | string | no | index | `pi_...` — **không unique** [BUG] |
| `status` | string | yes | | Status Stripe gần nhất (raw, không map) |
| `event_id` | string | yes | index | Stripe `event.id` gần nhất đã nhận |
| `processing_at` | timestamp | yes | | Đánh dấu "đang xử lý" — dùng làm **lock** cho webhook |
| `processed_at` | timestamp | yes | | Đánh dấu "đã xử lý xong" |
| `created_at/updated_at` | timestamp | yes | | |

**Quan hệ ngược**: `Cart::paymentIntents()` được thêm bằng `resolveRelationUsing` trong service provider (không khai báo trong model Cart). Không có quan hệ `order()` trên model này (chỉ có cột `order_id`).

**Vòng đời row**:

| Sự kiện | `status` | `processing_at` | `processed_at` |
|---|---|---|---|
| `createIntent` | = intent.status | null | null |
| `authorize()` B10 | — | now | — |
| `authorize()` B12 | = intent.status | — | — |
| `authorize()` thành công B17 | | | now |
| `authorize()` fail ở B13 (succeeded) | = `succeeded` | | now |
| `cancelIntent` | `canceled` | now | now |
| Webhook nhận | — | (không set) | — |

⇒ Trạng thái "đang xử lý" = `processing_at != null AND processed_at == null`. Webhook dùng đúng điều kiện này để chống chạy song song.

---

## A.4 (#4) Webhook handling

### A.4.1 Route

`routes/webhooks.php`:

```php
Route::post(config('lunar.stripe.webhook_path', 'stripe/webhook'), WebhookController::class)
    ->middleware([StripeWebhookMiddleware::class, 'api'])
    ->withoutMiddleware([VerifyCsrfToken::class])
    ->name('lunar.stripe.webhook');
```

- Method: `POST` only.
- Middleware: `StripeWebhookMiddleware` chạy **trước**, sau đó group `api` (throttle/`SubstituteBindings` tuỳ app).
- CSRF bị loại trừ tường minh.
- **Không có** auth, **không có** IP allowlist — bảo vệ duy nhất là chữ ký HMAC.

### A.4.2 Middleware — `StripeWebhookMiddleware::handle()`

```
secret = config('services.stripe.webhooks.lunar')
sig    = request.header('Stripe-Signature')
TRY event = app(ConstructsWebhookEvent::class)->constructEvent(request.getContent(), sig, secret)
CATCH (UnexpectedValueException | SignatureVerificationException e): abort(400, e.message)
IF event.type NOT IN ['payment_intent.payment_failed', 'payment_intent.succeeded']:
    RETURN response('', 200)          // nuốt mọi event khác, KHÔNG vào controller
RETURN next(request)
```

**Events được subscribe (chỉ 2)**:

| Stripe event | Xử lý |
|---|---|
| `payment_intent.succeeded` | → controller → job → `authorize()` |
| `payment_intent.payment_failed` | → controller → job → `authorize()` (sẽ fail và ghi transaction `success=false`) |
| tất cả event khác | 200 rỗng, bỏ qua |

⇒ **Không** subscribe `charge.refunded`, `charge.dispute.created`, `payment_intent.canceled`, `payment_intent.requires_action`.
⇒ Hệ quả: refund tạo **trực tiếp trên Stripe Dashboard** sẽ **không** đồng bộ về Lunar.

### A.4.3 Signature verification — `ConstructWebhookEvent`

```php
return Stripe\Webhook::constructEvent($jsonPayload, $signature, $secret);
```

Bọc sau interface `ConstructsWebhookEvent` để app override (ví dụ verify bằng SDK version khác, hoặc dùng secret theo channel).

### A.4.4 Controller — `WebhookController::__invoke()` (invokable, `final`)

```
1. secret/sig như middleware; TRY constructEvent
   CATCH → Log::error(message); RETURN 400 {webhook_successful:false, message}
2. params = app(ProcessesEventParameters::class)->handle(event)
       ⇒ EventParameters(paymentIntentId: event.data.object.id,
                          orderId: event.data.object.metadata?.order_id)
3. model = StripePaymentIntent::where('intent_id', params.paymentIntentId)->first()
4. IF NOT model?->processing_at:
       model?->update({event_id: event.id})
       ProcessStripeWebhook::dispatch(params.paymentIntentId, params.orderId)
                              ->delay(now()->addSeconds(5))
5. RETURN 200 {webhook_successful:true, message:'Webook handled successfully'}   // typo "Webook"
```

**Đặc điểm**:
- Verify signature **2 lần** (middleware + controller) — tốn CPU nhưng vô hại.
- **Idempotency webhook** dựa trên `processing_at`: nếu row đã có `processing_at` (đang xử lý) ⇒ **không dispatch lại**. Không dựa trên `event_id` ⇒ event trùng sau khi `processed_at` đã set vẫn dispatch lại (nhưng `authorize()` sẽ fail ở B3 "already processed").
- Nếu **không có row** `stripe_payment_intents` (ví dụ intent tạo ngoài flow) ⇒ `model` null ⇒ vẫn dispatch job (vì `!null?->processing_at` = `!null` = true). Job sẽ tự tìm cart qua `cart.meta`.
- Delay 5 giây: giảm race với FE đang `confirmPayment` và gọi `authorize()` song song.
- Luôn trả 200 cho Stripe (trừ lỗi signature 400) ⇒ Stripe **không retry** khi job nội bộ fail.

### A.4.5 Job — `ProcessStripeWebhook` (ShouldQueue)

```
__construct(public string $paymentIntentId, public ?string $orderId)

handle():
  cart = null; order = null
  IF this.orderId:
      order = Order::find(this.orderId)
      IF order.placed_at: RETURN                       // đã xử lý, bỏ qua
  IF NOT order:
      cart = StripePaymentIntent::where('intent_id', id)->first()?->cart
             ?: Cart::where('meta->payment_intent', '=', id)->first()
  IF NOT cart AND NOT order:
      CartMissingForIntent::dispatch(paymentIntentId)  // broadcast PrivateChannel('stripe-webhooks')
      RETURN
  payment = Payments::driver('stripe')->withData(['payment_intent' => paymentIntentId])
  IF order: payment->order(order)->authorize(); RETURN
  payment->cart(cart->calculate())->authorize()
```

**Quan trọng**:
- `orderId` khai báo `?string` nhưng nhận `?int` từ metadata ⇒ PHP coercion (non-strict) ép int→string. `Order::find('123')` vẫn đúng.
- Job **không** có `$tries`, `$backoff`, `$timeout` ⇒ dùng default queue config. Lỗi ⇒ job failed, không retry logic riêng.
- Không set `processing_at` trước khi chạy ⇒ nếu 2 event đến cách nhau <5s, cả 2 đều dispatch; job thứ 2 sẽ fail ở B3.
- `CartMissingForIntent` implements `ShouldBroadcast` — cần queue + broadcasting config; nếu app không có broadcasting sẽ lỗi khi dispatch.

### A.4.6 `UpdateOrderFromIntent::execute()` — nơi duy nhất đổi status order

```php
final public static function execute(
    OrderContract $order,
    PaymentIntent $paymentIntent,
    string $successStatus = 'paid',   // ⚠ KHÔNG dùng
    string $failStatus = 'failed'     // ⚠ KHÔNG dùng
): OrderContract
```

```
DB::transaction:
  charges = Stripe::getCharges(paymentIntent.id)
  order   = app(StoreCharges::class)->store(order, charges)
  requiresCapture = paymentIntent.status == 'requires_capture'
  statuses = config('lunar.stripe.status_mapping', [])
  placedAt = (paymentIntent.status == 'succeeded') ? now() : null
  IF charges.isEmpty() AND NOT requiresCapture: RETURN order      // ⚠ KHÔNG update status
  IF config('lunar.stripe.sync_addresses', true) AND paymentIntent.payment_method:
      (new StoreAddressInformation)->store(order, paymentIntent)
  order.update({
      status:    statuses[paymentIntent.status] ?? paymentIntent.status,
      placed_at: order.placed_at ?: placedAt,                     // không ghi đè nếu đã có
  })
  RETURN order
```

**Nhánh "charges rỗng + không requires_capture"** là lý do chính khiến `authorize()` trả `success=false` dù intent `succeeded` (ví dụ `requires_action`, `requires_payment_method`, `processing`).

### A.4.7 `StoreCharges::store()` — map Stripe Charge → `transactions`

Với mỗi charge trong collection (upsert theo `transactions.reference == charge.id`):

```
timestamp = now()->createFromTimestamp(charge.created)

type = charge.captured ? 'capture' : 'intent'
IF charge.amount_refunded && charge.amount_refunded < charge.amount: type = 'refund'
IF charge.refunded: type = 'refund'                     // full refund thắng

paymentType    = first key của charge.payment_method_details   // vd 'card', 'link'
paymentDetails = first value của charge.payment_method_details
cardType = paymentType; IF paymentDetails.brand: cardType = brand
lastFour = paymentDetails.last4 ?? null
meta     = paymentDetails.checks ?? {}                  // address_line1_check, ...

fill({
  order_id: order.id,
  success: !charge.failure_code,
  type,
  driver: 'stripe',
  amount: fromStripeAmount(charge.amount, order.currency),
  reference: charge.id,
  status: charge.status,
  notes: charge.failure_message ?: charge.description,
  card_type: cardType,
  last_four: lastFour,
  captured_at: charge.amount_captured ? timestamp : null,
  meta,
})
```

Lưu ý: `charge.amount` là **tổng charge**, không phải `amount_captured` ⇒ partial capture vẫn ghi full amount vào transaction.

### A.4.8 `StoreAddressInformation::store()` — sync địa chỉ

```
billingAddress  = order.billingAddress  ?: new OrderAddress({order_id, type:'billing'})
shippingAddress = order.shippingAddress ?: new OrderAddress({order_id, type:'shipping'})
paymentMethod = Stripe::getPaymentMethod(paymentIntent.payment_method)

IF paymentIntent.shipping?.address:
    country = Country::where('iso2', stripeShipping.country)->first()
    shippingAddress.fill({
        first_name: paymentIntent.shipping.name,      // ⚠ toàn bộ tên gộp vào first_name
        last_name: null,
        line_one, line_two, city, state, postcode,
        country_id: country?.id,
        contact_phone: paymentIntent.shipping.phone,
    }).save()

IF paymentMethod && paymentMethod.billing_details?.address:
    countryCode = billing.country
    IF NOT countryCode AND paymentMethod.type == 'link':
        charge = Stripe::getCharge(paymentIntent.latest_charge)
        countryCode = charge.payment_method_details.link?.country
    country = Country::where('iso2', countryCode)->first()
    billingAddress.fill({
        first_name: billing_details.name,             // ⚠ gộp tên
        last_name: null,
        line_one, line_two, city, state, postcode,
        country_id: country ? country.id : shippingAddress.country_id,   // fallback ship country
        contact_phone: billing_details.phone,
        contact_email: billing_details.email,
    }).save()
```

**[QUIRK]** `first_name` chứa cả họ; `last_name = null`. Rebuild nên tách theo khoảng trắng cuối.
**[QUIRK]** Không bao giờ xoá địa chỉ cũ; chỉ overwrite field có dữ liệu (field null từ Stripe sẽ ghi null).

---

## A.5 (#5) Components: payment form, saved cards, 3DS/SCA

### A.5.1 Livewire `Lunar\Stripe\Components\PaymentForm`

| Thuộc tính | Kiểu | Ý nghĩa |
|---|---|---|
| `$cart` | `CartContract` (public, bắt buộc) | Cart đang thanh toán |
| `$returnUrl` | `?string` | URL Stripe redirect về sau 3DS; fallback `url()->current()` |
| `$policy` | `?string` | `config('stripe.policy', 'capture')` — **[BUG]** đọc sai namespace (thiếu `lunar.`), luôn fallback `'capture'` |
| `$listeners` | `['cardDetailsSubmitted']` | Listener khai báo nhưng không có method tương ứng |

Computed properties:
- `getClientSecretProperty()` → `Stripe::createIntent($this->cart)->client_secret` (gọi API mỗi lần render nếu chưa có intent).
- `getBillingProperty()` → `$this->cart->billingAddress`.
- `render()` → `view('lunar::stripe.components.payment-form')`.

`mount()`: `StripeClient::setApiKey(config('services.stripe.key'))`, set `$policy`.

### A.5.2 Blade — `payment-form.blade.php`

Alpine.js component, dùng **Stripe Payment Element** (không phải Card Element):

```
init():
  stripe = Stripe(public_key)
  elements = stripe.elements({ clientSecret: '{{ $this->clientSecret }}' })
  paymentElement = elements.create('payment', { fields: { billingDetails: 'never' } })
  paymentElement.mount($refs.paymentElement)

handleSubmit():
  processing = true
  address = { city, country: billing.country.iso2, line1, line2, postal_code, state }  // từ Blade, addslashes
  stripe.confirmPayment({
      elements,
      confirmParams: {
        return_url: returnUrl ?: url()->current(),
        payment_method_data: { billing_details: {
            name: 'first last', email: contact_email, phone: contact_phone, address
        }}
      }
  })
  .then(r => { if (r.error) { error = r.error.message; processing = false } })
  .catch(() => processing = false)
```

**Đặc điểm nghiệp vụ**:
- `fields.billingDetails: 'never'` ⇒ **không** để Stripe thu địa chỉ; địa chỉ lấy từ Lunar billing address (đảm bảo tax/shipping đã tính đúng).
- Không có nút "save card", không có danh sách thẻ đã lưu.
- Không hiển thị số tiền trong component (app tự render).
- Sau `confirmPayment`, Stripe redirect về `return_url` với query `payment_intent`, `payment_intent_client_secret`, `redirect_status`. **Component không xử lý callback này** — app phải tự gọi `Payments::driver('stripe')->withData(['payment_intent' => $_GET['payment_intent']])->cart($cart)->authorize()`.

### A.5.3 3DS / SCA

- **Stripe tự xử lý** trong Payment Element + `confirmPayment`. Lunar không có code riêng cho 3DS.
- Khi intent vào `requires_action`, `UpdateOrderFromIntent` map sang `awaiting-payment` và `authorize()` trả `success=false`. FE phải hoàn tất challenge rồi redirect về `return_url` → app gọi `authorize()` lần 2.
- `automatic_payment_methods.enabled = true` ⇒ Stripe tự bật các phương thức phù hợp (card, wallet, BNPL tuỳ dashboard) và tự quyết định SCA.
- Không có webhook riêng cho `payment_intent.requires_action` ⇒ trạng thái "chờ 3DS" chỉ được biết qua response đồng bộ.

### A.5.4 Saved cards

**Không được hỗ trợ.** Không có `StripeCustomer`, không lưu `payment_method_id`, không có `setup_future_usage`. Muốn thêm phải tự xây.

---

## A.6 (#6) Actions / Jobs — cái gì chạy async

| Thành phần | Loại | Async? | Trigger |
|---|---|---|---|
| `ProcessStripeWebhook` | `ShouldQueue` job | ✅ (delay 5s) | Webhook controller |
| `CartMissingForIntent` | event `ShouldBroadcast` | ✅ (broadcast queue) | Job khi không tìm được cart/order |
| `OrphanedPaymentIntentDetected` | event thường | ❌ sync | `authorize()` khi tạo order fail & intent succeeded |
| `PaymentAttemptEvent` | event thường | ❌ sync | Mọi nhánh return của `authorize()` |
| `UpdateOrderFromIntent` | static action | ❌ sync (trong DB transaction) | `authorize()`, `capture()` |
| `StoreCharges` | action | ❌ sync | `UpdateOrderFromIntent` |
| `StoreAddressInformation` | action | ❌ sync | `UpdateOrderFromIntent` |
| `ConstructWebhookEvent` / `ProcessEventParameters` | action (bound interface) | ❌ sync | Middleware/Controller |
| `UpdateOrderFromCharges` (Pipelines) | **stub rỗng** | — | Không được gọi ở đâu |

**Không có** job nào cho: đồng bộ refund, reconcile intent treo, cleanup intent cũ, retry capture.

---

## A.7 (#7) Error handling, retry, logging

### A.7.1 Bảng exception → hành vi

| Nơi | Exception | Hành vi |
|---|---|---|
| `StripePaymentType::authorize` | `DisallowMultipleCartOrdersException`, `CartException` | Bắt; nếu intent `succeeded` ⇒ set `processed_at`, dispatch `OrphanedPaymentIntentDetected`, trả `PaymentAuthorize(success:false, message)` |
| `StripePaymentType::capture` | `InvalidRequestException` | Trả `PaymentCapture(success:false, message)` |
| `StripePaymentType::refund` | `InvalidRequestException` | Trả `PaymentRefund(success:false, message)` |
| `StripeManager::getPaymentMethod` | `ApiErrorException` | Nuốt, trả `null` |
| `StripeManager::fetchIntent` | `InvalidRequestException` | Trả `null` |
| `StripeManager::getCharges` | mọi `\Exception` | Nuốt, trả `collect()` |
| `StripeManager::cancelIntent` | mọi `\Exception` | Nuốt hoàn toàn |
| `WebhookController` | `UnexpectedValueException`, `SignatureVerificationException` | `Log::error`, trả HTTP 400 JSON |
| `StripeWebhookMiddleware` | như trên | `abort(400, message)` |
| `authorize()` không bắt | `Stripe\Exception\ApiErrorException` khi `retrieve` | **Bubble up** → 500 cho caller |

### A.7.2 Logging

- Chỉ **1 chỗ** log: `WebhookController` khi signature sai (`Log::error($e->getMessage())`).
- Không log request/response Stripe, không log amount mismatch, không log orphan intent (chỉ dispatch event).

### A.7.3 Retry

- **Không** có retry ở tầng code. Retry đến từ:
  - Stripe webhook retry (Stripe tự retry nếu response != 2xx — nhưng Lunar luôn trả 200 trừ signature sai).
  - Queue retry (Laravel default `--tries`), nhưng job không khai báo `$tries`/`$backoff`.
- `assertIntentMatchesTotal` là **hard gate**: sai amount/currency ⇒ fail vĩnh viễn, không retry.

### A.7.4 Bảng thông điệp lỗi (dùng để i18n khi rebuild)

| Message | Điều kiện |
|---|---|
| `Payment intent already processed` | intent row đã ở final state |
| `Order already placed` | order có `placed_at` |
| `Unable to locate payment intent` | `retrieve` trả null |
| `Payment intent amount does not match order total` | amount **hoặc** currency mismatch |
| `{e.getMessage()}` | cart/order creation exception |

---

## A.8 (#8) Refund flow — full / partial, transaction records

```
Admin UI (Lunar admin) → Transaction::refund($amount, $notes)
  → Payments::driver($transaction->driver)->refund($transaction, $amount, $notes)
  → StripePaymentType::refund()
```

| Case | `$amount` | Gửi Stripe | Transaction tạo ra |
|---|---|---|---|
| Full refund | `= transaction.amount` | `{payment_intent, amount: full}` | `type=refund`, `amount=refund.amount` (Lunar scale), `reference=pi_id`, `status=refund.status` |
| Partial refund | `< transaction.amount` | `{payment_intent, amount: partial}` | như trên |
| Refund "0" (bug) | `0` | `{payment_intent, amount: 0}` → Stripe 400 | Không tạo; trả `success:false` |

**Ràng buộc nghiệp vụ**:
- Không kiểm tra tổng refund ≤ amount đã capture (Stripe sẽ chặn).
- Không set `parent_transaction_id` (khác Opayo).
- Không đổi `orders.status` sau refund.
- Không có refund note mặc định.
- `card_type`/`last_four` copy từ transaction gốc.

---

## A.9 (#9) Multi-currency & supported payment methods

### A.9.1 Quy tắc rescale (rất quan trọng — dễ sai khi rebuild)

```
stripeDecimalPlaces(currency):
  code = lowercase(currency.code)
  IF code IN {huf, twd, ugx}                          → 2     // special case, ưu tiên cao nhất
  IF code IN {bif,clp,djf,gnf,jpy,kmf,krw,mga,pyg,
              rwf,ugx,vnd,vuv,xaf,xof,xpf}            → 0
  IF code IN {bhd,jod,kwd,omr,tnd}                    → 3
  ELSE                                                → 2

toStripeAmount(value, c)   = rescale(value,  max(c.decimal_places,0), stripeDecimalPlaces(c))
fromStripeAmount(amount,c) = rescale(amount, stripeDecimalPlaces(c), max(c.decimal_places,0))

rescale(v, from, to):
  e = to - from
  IF e >= 0: RETURN v * 10^e
  d = 10^(-e)
  RETURN intdiv(abs(v) + intdiv(d,2), d) * (v < 0 ? -1 : 1)      // half away from zero, integer-only
```

**Vì sao integer-only**: chia float gây sai ở biên nửa đơn vị (145 tại 3dp: `0.145` lưu thành `0.1449…` ⇒ `round()` cho 14 thay vì 15).

**Ví dụ** (từ test `authorizes a cart whose currency needs rescaling for stripe`):
- Currency `HUF`, `decimal_places = 0`. Cart total = `X` (int, HUF).
- `toStripeAmount(X, HUF)` = rescale(X, 0, 2) = `X * 100` (Stripe yêu cầu HUF × 100).
- Charge fixture trả `amount = 1099` ⇒ `fromStripeAmount(1099, HUF)` = rescale(1099, 2, 0) = `11`.
- Test khẳng định `transaction.amount.value === 11`.

### A.9.2 Supported payment methods

- `automatic_payment_methods.enabled = true` ⇒ Stripe Dashboard quyết định danh sách (card, Apple Pay, Google Pay, Link, SEPA, Klarna, …).
- Lunar **không** whitelist/blacklist method nào.
- `payment_method_types` không được set ⇒ không override.
- `PaymentMethod.type == 'link'` được xử lý đặc biệt khi sync địa chỉ (fallback country từ charge).

### A.9.3 Currency mismatch

`assertIntentMatchesTotal` so sánh `lower(order.currency_code) === lower(intent.currency)`. Vì `buildIntent` gửi `currency: cart.currency.code` (không lowercase), Stripe trả về lowercase ⇒ so sánh lowercase là đúng.

---

# PART B — PAYPAL

## B.1 (#10) Cấu trúc, config, payment flow

### B.1.1 Cây file (7 file src)

```
paypal/
├── composer.json              require: php ^8.3, lunarphp/core. KHÔNG require SDK PayPal (dùng Http facade)
├── routes/web.php
└── src/
    ├── PaypalServiceProvider.php
    ├── Paypal.php                 ← HTTP client wrapper
    ├── PaypalInterface.php        ← marker interface rỗng
    ├── PaypalPaymentType.php      ← driver
    ├── Exceptions/RefundFailedException.php   ← khai báo nhưng KHÔNG dùng
    ├── Facades/Paypal.php
    └── Http/Controllers/GetPaypalOrderController.php
```

**Không có**: config file, migration, model, view, component, webhook, job.

### B.1.2 Service provider

```php
boot():
  Payments::extend('paypal', fn($app) => $app->make(PaypalPaymentType::class));
  $app->singleton(PaypalInterface::class, fn($app) => $app->make(Paypal::class));
  $this->loadRoutesFrom(__DIR__.'/../routes/web.php');
```

`register()` rỗng. Không merge config, không load migration, không load view.

### B.1.3 Config — hoàn toàn từ `services.*` + `lunar.payments.*`

| Key | Default | Ý nghĩa |
|---|---|---|
| `services.paypal.env` | `'sandbox'` | `'sandbox'` → `https://api-m.sandbox.paypal.com`; khác → `https://api-m.paypal.com` |
| `services.paypal.client_id` | — | Basic auth username |
| `services.paypal.secret` | — | Basic auth password |
| `lunar.payments.paypal.success_route` | `'checkout.success'` | Route name cho `return_url` & `cancel_url`. **Không tồn tại trong package nào** ⇒ app phải tự định nghĩa route tên này [QUIRK] |
| `lunar.paypal.policy` | `'automatic'` | Đọc trong constructor nhưng **không dùng ở đâu khác** [BUG/dead] |
| `lunar.payments.types.paypal.authorized` | — | Status set cho order sau khi capture thành công |

### B.1.4 Route

```php
Route::group(['prefix' => 'api/paypal', 'middleware' => ['web']], function ($router) {
    $router->post('order', GetPaypalOrderController::class)->name('post.paypal.order');
});
```

- `POST /api/paypal/order`, middleware `web` (session + CSRF!). **Không** `withoutMiddleware(VerifyCsrfToken)` ⇒ FE phải gửi CSRF token.
- Controller: `Paypal::buildInitialOrder(CartSession::current())` ⇒ trả JSON nguyên response PayPal (gồm `id`, `links`, …).

### B.1.5 `Paypal` — HTTP wrapper

```php
baseHttpClient(): PendingRequest        // Http::baseUrl(getApiUrl())
getApiUrl(): string                     // sandbox | live
getAccessToken(): ?string               // cache trong property $accessToken
    POST v1/oauth2/token  (BasicAuth client_id:secret, asForm, grant_type=client_credentials)
    ⇒ json['access_token'] ?? null
getOrder(string $orderId): array        // GET  /v2/checkout/orders/{id}
capture(string $orderId): array         // POST /v2/checkout/orders/{id}/capture  (body rỗng, application/json)
refund($transactionId, string $amount, string $currencyCode): array
    POST /v2/payments/captures/{id}/refund  body {amount:{value,currency_code}}  ->throw()
buildInitialOrder(Cart): array          // POST /v2/checkout/orders
```

**`buildInitialOrder` payload chính xác**:

```json
{
  "intent": "CAPTURE",
  "purchase_units": [{
    "shipping": {
      "type": "SHIPPING" | "PICKUP_IN_PERSON",     // PICKUP nếu không có shippingAddress
      "address": {
        "address_line_1", "address_line_2", "admin_area_2"(city),
        "admin_area_1"(state), "postal_code", "country_code"(iso2)
      }
    },
    "amount": { "currency_code": "<cart.currency.code>", "value": "<string cart.total.decimal>" }
  }],
  "payment_source": {
    "paypal": {
      "user_action": "PAY_NOW",
      "shipping_preference": "SET_PROVIDED_ADDRESS",
      "payment_method_preference": "IMMEDIATE_PAYMENT_REQUIRED",
      "email": "<billing.contact_email>",
      "return_url": "route(checkout.success)",
      "cancel_url": "route(checkout.success, cart.fingerprint())",
      "name": { "given_name": "<billing.first_name>", "surname": "<billing.last_name>" },
      "email_address": "<billing.contact_email>",
      "address": { "address_line_1", "address_line_2", "admin_area_2", "admin_area_1", "postal_code", "country_code" }
    }
  }
}
```

**[QUIRK]** `cancel_url` = cùng route success nhưng thêm `cart.fingerprint()` làm path param ⇒ gần như chắc chắn 404 nếu route không khai báo param.
**[BUG]** `$billingAddress->contact_email` ở `email_address` không có null-check ⇒ exception nếu cart chưa có billing address.
**[QUIRK]** `shippingAddress = cart.shippingAddress ?: billingAddress`; nếu cả hai null ⇒ `shipping.type = PICKUP_IN_PERSON` và toàn bộ address = null.

### B.1.6 `PaypalPaymentType::authorize()` — thuật toán

```
P1 IF NOT this.order:
       this.order = cart.order ?: cart.createOrder()      // ⚠ cart.order (không phải draftOrder)
P2 IF order.placed_at: FAIL "This order has already been placed"
P3 paypalOrder = Paypal::getOrder(data['paypal_order_id'])
P4 IF paypalOrder.name == 'RESOURCE_NOT_FOUND': FAIL (message null)
P5 IF paypalOrder.status == 'APPROVED':
       paypalOrder = Paypal::capture(paypalOrderId)
       IF paypalOrder.status != 'COMPLETED': RETURN failAuthorize()
P6 transactions = []
   FOR EACH purchase_units[] AS pu:
       FOR EACH pu.payments.captures[] AS capture:
           push {
             success: capture.status == 'COMPLETED',
             type: 'capture',
             driver: 'paypal',
             amount: (int)(capture.amount.value * 100),      // ⚠ hardcode ×100
             reference: capture.id,
             status: capture.status,
             card_type: 'paypal',
             captured_at: now().parse(capture.create_time),
           }
P7 order.transactions()->createMany(transactions)
P8 status = data['status'] ?? config['authorized'] ?? null
P9 order.update({status, placed_at: now()})
P10 response = PaymentAuthorize(success: true, orderId, paymentType: 'paypal')
P11 dispatch PaymentAttemptEvent(response); RETURN response
```

**Không có** kiểm tra amount/currency với PayPal order ⇒ **không** chống được việc capture order có amount khác cart total (khác Stripe).
**Không có** kiểm tra trạng thái `COMPLETED` trước khi set `placed_at` — kể cả khi không có capture nào (P6 rỗng) vẫn P8/P9 set `placed_at = now()`.

### B.1.7 `capture()`

```php
public function capture(TransactionContract $transaction, $amount = 0): PaymentCapture
{
    return new PaymentCapture(success: true);      // NO-OP hoàn toàn
}
```

⇒ PayPal dùng `intent: CAPTURE` nên không có bước capture riêng. Gọi capture từ admin sẽ **không** gọi API nào và **không** tạo transaction.

---

## B.2 (#10) Webhook / Models / Refund / Currency / Error

### B.2.1 Webhook

**Không có.** Không route, không verify signature, không handler. Toàn bộ xác nhận thanh toán là **đồng bộ** qua `authorize()` sau khi PayPal redirect về `return_url`.

Hệ quả nghiệp vụ: nếu user đóng browser trước khi redirect về, order **không bao giờ** được place dù tiền đã bị capture.

### B.2.2 Models

**Không có model nào.** Không lưu `paypal_order_id`, không lưu `capture_id` ngoài `transactions.reference`.

### B.2.3 Refund

```php
refund(Transaction $transaction, int $amount = 0, $notes = null): PaymentRefund
  currencyCode = transaction.order.currency_code
  TRY response = Paypal::refund(transaction.reference, (string)($amount / 100), currencyCode)
      //  ⚠ chia 100 float → string, sai với zero-decimal currency
      transaction.order.transactions()->create({
          success: true,
          type: 'refund', driver: 'paypal',
          amount: $amount,                                // Lunar scale
          reference: response['id'] ?? transaction.reference,
          status: response['status'] ?? 'COMPLETED',
          notes: $notes,
          card_type: transaction.card_type,
          last_four: transaction.last_four,
      })
      RETURN PaymentRefund(success: true)
  CATCH HttpClientException e:
      RETURN PaymentRefund(success: false, message: e.message)
```

`Paypal::refund()` dùng `->throw()` ⇒ mọi HTTP 4xx/5xx thành `RequestException` (kế thừa `HttpClientException`) ⇒ được bắt.
**[QUIRK]** `RefundFailedException` được khai báo nhưng không dùng.
**[QUIRK]** Không set `parent_transaction_id`.

### B.2.4 Currency

- `buildInitialOrder` gửi `value = (string) cart.total.decimal` ⇒ dùng `decimal_places` của Lunar, PayPal chấp nhận string thập phân.
- Transaction capture: `(int)(value * 100)` ⇒ **giả định 2 chữ số thập phân**. Với JPY (0dp) hoặc KWD (3dp) sẽ sai.
- Refund: `(string)($amount / 100)` ⇒ cùng giả định.

### B.2.5 Error handling

| Nơi | Exception | Hành vi |
|---|---|---|
| `authorize` | `RESOURCE_NOT_FOUND` (không phải exception) | `PaymentAuthorize(success:false, message:null)` |
| `authorize` | `HttpClientException` từ `getOrder`/`capture` | **Không bắt** → bubble up |
| `refund` | `HttpClientException` | `PaymentRefund(success:false, message)` |
| `buildInitialOrder` | lỗi HTTP | **Không bắt** → controller trả 500 |

**Không có** logging, không retry, không idempotency key.

---

# PART C — OPAYO (Elavon / SagePay)

## C.1 (#11) Cấu trúc, config, payment flow 3DS

### C.1.1 Cây file

```
opayo/
├── composer.json
├── config/opayo.php                     → merge 'lunar.opayo'
├── database/migrations/2024_02_22_100000_create_opayo_tokens_table.php
├── routes/web.php
├── resources/js/opayo.js                → build bằng laravel-mix → dist/opayo.js
├── dist/{opayo.js, mix-manifest.json}
├── resources/views/opayo/
│   ├── components/payment-form.blade.php
│   ├── partials/threed-secure-modal.blade.php
│   ├── threed-secure-iframe.blade.php
│   └── threed-secure-response.blade.php
└── src/
    ├── OpayoServiceProvider.php
    ├── Opayo.php                    ← HTTP client + payload builder
    ├── OpayoInterface.php           ← marker
    ├── OpayoPaymentType.php         ← driver
    ├── Components/PaymentForm.php   ← Livewire
    ├── Concerns/HasOpayoTokens.php  ← trait cho User model
    ├── DataTransferObjects/AuthPayloadParameters.php
    ├── Facades/Opayo.php            ← chứa 5 hằng status
    ├── Models/OpayoToken.php
    └── Responses/{PaymentAuthorize, ThreeDSecureResponse}.php
```

### C.1.2 Service provider

```php
boot():
  Payments::extend('opayo', fn($app) => $app->make(OpayoPaymentType::class));
  $app->singleton(OpayoInterface::class, Opayo::class);
  mergeConfigFrom(config/opayo.php, 'lunar.opayo');
  loadRoutesFrom(routes/web.php);
  if (!config('lunar.database.disable_migrations')) loadMigrationsFrom(...);
  Blade::directive('opayoScripts', ...);           // xem dưới
  loadViewsFrom(resources/views, 'lunar');
  publishes: 'lunar.opayo.config', 'lunar.opayo.components', 'lunar.opayo.public' (dist → public/vendor/lunar)
  Livewire::component('opayo.payment', PaymentForm::class);   // KHÔNG guard class_exists(Livewire)
```

**`@opayoScripts($incVendor = true)`** sinh ra:
- Nếu `$incVendor = false`: chỉ `<script src="{sagepay.js url}">`
- Nếu `true`: `<script src="{asset('/vendor/lunar'.$manifest['/opayo.js'])}" async></script>` + `<script src="{sagepay.js}" async></script>`
- URL sagepay: `https://sandbox.opayo.eu.elavon.com/api/v1/js/sagepay.js` nếu `services.opayo.env` = `test` (default), ngược lại `https://live.opayo.eu.elavon.com/api/v1/js/sagepay.js`.
- **[BUG]** biến `$jsUrl` được tính 2 lần: lần đầu `/vendor/opayo...` (bị ghi đè), lần sau `/vendor/lunar...`.
- **[QUIRK]** đọc `dist/mix-manifest.json` bằng `file_get_contents` mỗi lần render directive.

### C.1.3 Config

| Key | Default | Ý nghĩa |
|---|---|---|
| `lunar.opayo.policy` | `'automatic'` | `'automatic'` ⇒ `transactionType = 'Payment'` (charge ngay). Khác ⇒ `'Deferred'` (authorize rồi release sau) |

Credentials từ `services.opayo.*`:

| Key | Dùng ở đâu |
|---|---|
| `services.opayo.env` | `'test'` (default) → sandbox URL; khác → live URL. So sánh `strtolower(...) == 'test'` |
| `services.opayo.key` | Basic auth username (`base64(key:password)`) |
| `services.opayo.password` | Basic auth password |
| `services.opayo.vendor` | `vendorName` khi tạo merchant session key |

Base URL: `https://sandbox.opayo.eu.elavon.com/api/v1/` hoặc `https://live.opayo.eu.elavon.com/api/v1/`. Header mặc định: `Authorization: Basic ...`, `Content-Type: application/json`, `Cache-Control: no-cache`.

### C.1.4 Routes

| Method | Path | Name | Handler |
|---|---|---|---|
| GET | `opayo-threedsecure` | `opayo.threed.iframe` | closure → `view('lunar::opayo.threed-secure-iframe')` |
| POST | `opayo-threedsecure-response` | `opayo.threed.response` | closure → `view('lunar::opayo.threed-secure-response', {cres, PaRes, md, mdx})` |

Không middleware, không auth, không CSRF exclusion ⇒ **route POST sẽ bị CSRF chặn** nếu app dùng `web` group [QUIRK — thực tế các route này load ngoài group `web` nên không có CSRF].

### C.1.5 `Opayo` — HTTP client

```php
__construct()                             // khởi tạo Http::baseUrl(...)->withHeaders(...)
getMerchantKey(): ?string
    POST merchant-session-keys {vendorName}
    !successful ⇒ null;  else json['merchantSessionKey'] ?? null
api(): PendingRequest
getTransaction(string $id, $attempt = 1): ?object
    GET transactions/{id}
    !successful ⇒ nếu attempt > 4 return null; sleep(1); retry(attempt+1)
    ⇒ tối đa 5 lần gọi, tổng sleep 4s
getAuthPayload(AuthPayloadParameters): array
getCredentials(): string                  // base64(key:password)
getVendor(): string
```

**`getAuthPayload` — payload chính xác** (mọi field string đều bị truncate bằng `Str::take`):

```json
{
  "transactionType": "Payment" | "Deferred" | ...,
  "paymentMethod": { "card": { "merchantSessionKey", "cardIdentifier" } },
  "vendorTxCode": "<random 40>",
  "amount": <int, Lunar minor units>,
  "currency": "<first 3 chars of currency code>",
  "description": "Webstore Transaction",
  "apply3DSecure": "UseMSPSetting",
  "customerFirstName": "<20>",
  "customerLastName": "<20>",
  "billingAddress": {
    "address1": "<50>", "address2": "<50>", "address3": "<50>",
    "city": "<40>", "postalCode": "<10>", "country": "<2 iso2>"
  },
  "strongCustomerAuthentication": {
    "customerMobilePhone": "<19>",
    "transType": "GoodsAndServicePurchase",
    "browserLanguage": "<8>",
    "challengeWindowSize": "<...>",
    "browserIP": "<39>",
    "notificationURL": "route('opayo.threed.response')",
    "browserAcceptHeader": "<2048>",
    "browserJavascriptEnabled": true,
    "browserUserAgent": "<2048>",
    "browserJavaEnabled": bool,
    "browserColorDepth": "<2>",
    "browserScreenHeight": "<6>",
    "browserScreenWidth": "<6>",
    "browserTZ": "<6>"
  },
  "entryMethod": "Ecommerce"
}
```

Bổ sung có điều kiện:

| Điều kiện | Thêm vào payload |
|---|---|
| `shippingAddressLineOne` truthy | `shippingDetails: {recipientFirstName<20>, recipientLastName<20>, shippingAddress1<50>, shippingAddress2<50>, shippingAddress3<50>, shippingCity<40>, shippingPostalCode<10>, shippingCountry<2>}` |
| `saveCard = true` | `credentialType: {cofUsage:'First', initiatedType:'CIT', mitType:'Unscheduled'}` **và** `paymentMethod.card.save = true` |
| `reusable = true` | `credentialType: {cofUsage:'Subsequent', initiatedType:'CIT', mitType:'Unscheduled'}` **và** `paymentMethod.card.reusable = true` |
| `authCode` truthy | `strongCustomerAuthentication.threeDSRequestorPriorAuthenticationInfo.threeDSReqPriorRef = authCode` |

### C.1.6 `OpayoPaymentType::authorize()` — thuật toán

```
O1 IF NOT this.order: this.order = cart.order ?: cart.createOrder()
O2 IF order.placed_at:
       FAIL PaymentAuthorize(success:false, status: ALREADY_PLACED(=10),
                             message:'This order has already been placed', orderId, paymentType:'opayo')
O3 transactionType = (policy == 'automatic') ? 'Payment' : 'Deferred'
O4 payload = getAuthPayload(transactionType)
O5 response = Opayo::api()->post('transactions', payload)
O6 IF NOT response.successful():
       FAIL PaymentAuthorize(success:false, message:'An unknown error occured', orderId, paymentType:'opayo')
O7 response = response.object()
O8 IF response.status == '3DAuth':
       RETURN ThreeDSecureResponse(success:true, status: THREED_AUTH(=20),
              acsUrl, acsTransId, dsTransId, cReq, paReq, transactionId)
O9 successful = (response.status == 'Ok')
O10 IF successful AND response.paymentMethod?.card?.reusable:
        saveCard(order, response.paymentMethod.card, response.acsTransId ?? null)
O11 transaction = Opayo::getTransaction(response.transactionId)
O12 IF transaction NOT empty: storeTransaction(transaction, success: successful)
O13 status = data['status'] ?? config['authorized'] ?? null
O14 IF successful: order.update({status, placed_at: now()})
O15 response = PaymentAuthorize(success: successful,
                  status: successful ? AUTH_SUCCESSFUL(=1) : AUTH_FAILED(=40),
                  orderId, paymentType:'opayo')
O16 dispatch PaymentAttemptEvent; RETURN
```

### C.1.7 `threedsecure()` — bước 2 của 3DS

```
T1 IF NOT this.order: this.order = cart.order ?: cart.createOrder()
T2 path = data['cres'] ? '3d-secure-challenge' : '3d-secure'
T3 payload = {}; if data['pares']: payload.paRes = ...; if data['cres']: payload.cRes = ...
T4 response = Opayo::api()->post("transactions/{data['transaction_id']}/{path}", payload)
T5 IF NOT response.successful():
       FAIL PaymentAuthorize(success:false, orderId, paymentType:'opayo')
T6 data = response.object()
T7 IF data.statusCode == '4026':
       order.transactions()->create({
           success:false, type:'capture', driver:'opayo',
           amount: data.amount?.totalAmount ?: 0,
           reference: data.transactionId,
           status: data.status,
           notes: data.statusDetail,
           card_type: 'unknown',
       })
       FAIL PaymentAuthorize(success:false, status: THREED_SECURE_FAILED(=30), orderId, paymentType:'opayo')
T8 IF data.status == 'NotAuthenticated':
       FAIL PaymentAuthorize(success:false, status: THREED_SECURE_FAILED, orderId, paymentType:'opayo')
T9 transaction = Opayo::getTransaction(data['transaction_id'])
T10 successful = (transaction.status == 'Ok')
T11 IF successful AND data.paymentMethod?.card?.reusable:
        saveCard(order, data.paymentMethod.card, data.acsTransId ?? null)
T12 storeTransaction(transaction, successful)
T13 status = data['status'] ?? config['authorized'] ?? null
T14 IF successful: order.update({status, placed_at: now()})
T15 response = PaymentAuthorize(success: successful,
                   status: successful ? AUTH_SUCCESSFUL : AUTH_FAILED,
                   orderId)                     // ⚠ KHÔNG set paymentType
T16 dispatch PaymentAttemptEvent; RETURN
```

**[BUG]** `T1` dùng `$this->cart` — nếu gọi `->order($order)->threedsecure()` thì `$this->cart` = null ⇒ fatal error.
**[QUIRK]** `T7` hardcode `card_type: 'unknown'` dù đã có `data.paymentMethod`.
**[QUIRK]** `T8` không tạo transaction (khác T7).

### C.1.8 `storeTransaction()` — map response Opayo → `transactions`

```
type        = (transaction.transactionType == 'Payment') ? 'capture' : 'intent'
success     = $success
driver      = 'opayo'
amount      = transaction.amount.totalAmount
reference   = transaction.transactionId
status      = transaction.status
notes       = transaction.statusDetail
card_type   = transaction.paymentMethod.card.cardType
last_four   = transaction.paymentMethod.card.lastFourDigits
captured_at = success ? (transactionType == 'Payment' ? now() : null) : null
meta        = { threedSecure: {
                  status:      transaction.avsCvcCheck.status,
                  address:     transaction.avsCvcCheck.address,
                  postalCode:  transaction.avsCvcCheck.postalCode,
                  securityCode: transaction.avsCvcCheck.securityCode,
              }}
```

Không set `parent_transaction_id`.

### C.1.9 `capture()` — release deferred

```
POST transactions/{transaction.reference}/instructions
     { instructionType: 'release', amount: <int> }
data = response.object()
IF NOT response.successful() OR isset(data.code):
    RETURN PaymentCapture(success:false, message: data.description ?? 'An unknown error occured')
order.transactions()->create({
    parent_transaction_id: transaction.id,
    success: true, type: 'capture', driver: 'opayo',
    amount: $amount,
    reference: transaction.reference,        // ⚠ cùng reference với transaction gốc
    status: transaction.status,              // ⚠ copy status cũ
    notes: null,
    card_type: transaction.card_type,
    last_four: transaction.last_four,
    captured_at: now().parse(data.date),
})
RETURN PaymentCapture(success:true)
```

### C.1.10 `refund()`

```
POST transactions {
    transactionType: 'Refund',
    vendorTxCode: Str::random(40),
    referenceTransactionId: transaction.reference,
    description: $notes ?: 'Refund',
    amount: <int>,
}
data = response.object()
IF NOT response.successful() OR isset(data.code):
    RETURN PaymentRefund(success:false, message: data.description ?? 'An unknown error occured')
order.transactions()->create({
    parent_transaction_id: transaction.id,
    success: true, type: 'refund', driver: 'opayo',
    amount: $amount,
    reference: data.transactionId,           // ✅ refund id riêng
    status: transaction.status,              // ⚠ copy status transaction gốc
    notes: $notes,
    card_type: transaction.card_type,
    last_four: transaction.last_four,
    captured_at: now(),
})
RETURN PaymentRefund(success:true)
```

---

## C.2 (#11) Models, saved cards, currency, error handling

### C.2.1 `OpayoToken` — saved card (COF)

Bảng `{prefix}opayo_tokens`:

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigint PK | |
| `user_id` | `userForeignKey()` | FK → bảng user của app; nullable theo config `lunar.database.users_id_type` |
| `card_type` | string, index | lowercase (`visa`, `mastercard`) |
| `last_four` | string | 4 số cuối |
| `token` | string | `cardIdentifier` từ Opayo |
| `auth_code` | string nullable | `acsTransId` — dùng làm `threeDSReqPriorRef` cho CIT tiếp theo |
| `expires_at` | timestamp | `Carbon::createFromFormat('my', expiryDate)->endOfMonth()` |
| `created_at/updated_at` | | |

Model: `$guarded = []`, `casts: expires_at => datetime`. Không có quan hệ `user()`.

Trait `HasOpayoTokens` (app tự `use` trên User model):
```php
public function opayoTokens(): HasMany   // hasMany(OpayoToken::class)
```

**`saveCard()`** (private, trong `OpayoPaymentType`):
```
IF NOT order.user_id: RETURN                       // guest không lưu thẻ
OpayoToken::where('last_four', details.lastFourDigits)
           ->where('user_id', order.user_id)->delete()      // chỉ giữ 1 thẻ / 4 số cuối / user
create { user_id, card_type: lower(details.cardType), last_four, expires_at, token: cardIdentifier, auth_code }
```
**[BUG]** `Carbon::createFromFormat('my', $details->expiryDate)` — Opayo trả `expiryDate` dạng `MMYY`; nếu format khác (fixture test trả `"Visa"`) sẽ throw.

### C.2.2 Livewire `PaymentForm`

| Thuộc tính | Ý nghĩa |
|---|---|
| `$cart` | CartContract |
| `$returnUrl` | không dùng trong view |
| `$policy` | `config('opayo.policy','capture')` — **[BUG]** thiếu `lunar.` |
| `$identifier` | cardIdentifier (token) |
| `$sessionKey` | merchant session key |
| `$browser` | array browser fingerprint |
| `$threeDSecure` | `{acsUrl, acsTransId, dsTransId, paReq, cReq, transactionId}` |
| `$processing`, `$showChallenge`, `$error`, `$merchantKey` | UI state |

`rules()`: `identifier => 'string|required'`.
`listeners`: `cardDetailsSubmitted`, `opayoThreedSecureResponse`.
`mount()`: set policy, `refreshMerchantKey()`.
`updatedShowChallenge($v)`: nếu `false` → `resetState()`.

**`process()`**:
```
result = Payments::driver('opayo')->cart(cart)->withData(array_merge([
    card_identifier: identifier,
    merchant_key:   sessionKey,
    ip:             request.ip(),
    accept:         request.header('Accept'),
], browser))->authorize()

IF result.success AND result.status == THREED_AUTH:
    threeDSecure = {acsUrl, acsTransId, dsTransId, cReq, paReq, transactionId}
    showChallenge = true; RETURN
IF result.status == ALREADY_PLACED: CartSession::forget()
IF result.status == AUTH_SUCCESSFUL: emit('opayoAuthorizationSuccessful'); RETURN
IF result.status == AUTH_FAILED:     emit('opayoAuthorizationFailed'); RETURN
```

**`processThreed($params)`**:
```
result = Payments::driver('opayo')->cart(cart)->withData({
    cres: params['cres'] ?? null,
    pares: params['pares'] ?? null,
    transaction_id: threeDSecure.transactionId,
})->threedsecure()

IF NOT result.success:
    IF result.status == THREED_SECURE_FAILED: error='You must complete the extra authentication'; resetState(); RETURN
    IF result.status == AUTH_FAILED:          error='Payment failed, please check details and try again'; resetState(); RETURN
IF result.status == AUTH_SUCCESSFUL: emit('opayoAuthorizationSuccessful')
```

`resetState()`: `processing=false`, `showChallenge=false`, xoá `threeDSecure`, `refreshMerchantKey()`.

### C.2.3 Frontend 3DS flow — chi tiết

```
1. Client: sagepayOwnForm({merchantSessionKey}).tokeniseCardDetails({...})
   → result.cardIdentifier  (thẻ KHÔNG bao giờ đi qua server Lunar)
2. Client: $wire.set('browser', {browserLanguage, challengeWindowSize, browserUserAgent,
             browserJavaEnabled, browserColorDepth, browserScreenHeight,
             browserScreenWidth, browserTZ})
   challengeWindowSize: outerWidth < 400 → 'Small'; < 800 → 'Medium'; else 'Large'
   colorDepth: nếu không thuộc [1,4,8,15,16,24,32,48] → 24
3. Client: $wire.set('identifier', cardIdentifier); $wire.set('sessionKey', merchantKey)
4. Client: $wire.call('process')
5. Nếu 3DS: modal hiện <iframe src="{route('opayo.threed.iframe', {acsUrl, paReq, cReq})}">
6. iframe render form POST tới acsUrl với PaReq hoặc creq + TermUrl + MD(random 30) → auto-submit
7. ACS POST về `opayo-threedsecure-response` → view dispatch CustomEvent
   'opayo_threed_secure_response' {PaRes | cres, MD, MDX} lên window.parent
8. JS parent: $wire.call('processThreed', {mdx, md, pares, cres})
9. processThreed → threedsecure() → order placed hoặc lỗi
```

**Lưu ý**: `threed-secure-response.blade.php` đọc `$md`/`$mdx` nhưng route closure truyền `'md' => $request->md`, `'mdx' => $request->mdx`; view dùng `$MD`/`$MDX` (case-sensitive) ⇒ **[BUG]** `$MD`/`$MDX` luôn undefined.

### C.2.4 Status constants (`Lunar\Opayo\Facades\Opayo`)

| Constant | Value | Ý nghĩa |
|---|---:|---|
| `AUTH_SUCCESSFUL` | 1 | Thanh toán OK, order placed |
| `ALREADY_PLACED` | 10 | Order đã placed |
| `THREED_AUTH` | 20 | Cần 3DS challenge |
| `THREED_SECURE_FAILED` | 30 | 3DS fail / không authenticate |
| `AUTH_FAILED` | 40 | Auth fail chung |

`PaymentAuthorize` (Opayo) mở rộng DTO core với `status`, `acsUrl`, `acsTransId`, `dsTransId`, `cReq`, `paReq`, `transactionId`.
`ThreeDSecureResponse extends PaymentAuthorize` (core) — **không** phải `Opayo\Responses\PaymentAuthorize` ⇒ không có `paymentType`.

### C.2.5 `getPaymentChecks()`

Đọc `transaction.meta['threedSecure']`; nếu null ⇒ `PaymentChecks` rỗng. Với mỗi key `address`, `postalCode`, `securityCode`:

| Giá trị | successful | message |
|---|---|---|
| `'Matched'` | true | `'Matched'` |
| `true` (bool) | true | `'Matched'` |
| `'NotMatched'` | false | `'NotMatched'` |
| `false` (bool) | false | `'NotMatched'` |
| khác | false | giá trị thô |

Labels: `Address`, `Postal Code`, `Security Code`.

### C.2.6 Currency

- `amount` gửi Opayo = `order.total.value` (**Lunar minor units**, không rescale).
- `currency` = `Str::take(order.currency_code, 3)`.
- ⇒ Opayo yêu cầu amount theo minor units của currency; Lunar minor units khớp khi `decimal_places = 2`. Với JPY/KWD sẽ sai [QUIRK].

### C.2.7 Error handling

| Nơi | Điều kiện | Hành vi |
|---|---|---|
| `authorize` | HTTP fail | `PaymentAuthorize(success:false, message:'An unknown error occured')` |
| `authorize` | status != 'Ok' & != '3DAuth' | `success:false`, `status: AUTH_FAILED` |
| `threedsecure` | HTTP fail | `PaymentAuthorize(success:false)` — không status |
| `threedsecure` | `statusCode == 4026` | Ghi transaction fail + `THREED_SECURE_FAILED` |
| `threedsecure` | `status == 'NotAuthenticated'` | `THREED_SECURE_FAILED` (không ghi transaction) |
| `capture` | `!successful` hoặc `data.code` | `PaymentCapture(success:false, message)` |
| `refund` | `!successful` hoặc `data.code` | `PaymentRefund(success:false, message)` |
| `Opayo::getTransaction` | HTTP fail | Retry 5 lần, sleep 1s; cuối cùng `null` ⇒ `storeTransaction` không chạy |
| `Opayo::getMerchantKey` | HTTP fail | `null` ⇒ FE không tokenise được |

Không log, không retry ngoài `getTransaction`, không idempotency key (`vendorTxCode` random mỗi lần ⇒ **không** idempotent).

---

# PART D — SEARCH

## D.1 (#12) Scout integration & kiến trúc

### D.1.1 Quan hệ giữa 3 lớp

```
┌─────────────────────────────┐
│ core: Base\Traits\Searchable│  (dùng Laravel\Scout\Searchable)
│  - searchableAs()  → indexer
│  - toSearchableArray() → indexer
│  - getFilterableAttributes() / getSortableAttributes()
│  - searchableUsing() → lunar.search.engine_map
│  - indexer() → lunar.search.indexers[Model] ?? ScoutIndexer
└──────────────┬──────────────┘
               │ Scout engine (config('scout.driver'))
┌──────────────▼──────────────┐        ┌──────────────────────────────┐
│ packages/search             │        │ packages/meilisearch         │
│  SearchManager (Manager)    │        │  lunar:meilisearch:setup     │
│  Engines: database,         │        │  (set filterable/sortable)   │
│           meilisearch,      │        └──────────────────────────────┘
│           typesense         │
│  Data DTOs (spatie/laravel- │
│  data)                      │
└─────────────────────────────┘
```

**Điểm mấu chốt**: `packages/search` **không** thay thế Scout. Nó là **lớp truy vấn hợp nhất** (facets + multi-search + DTO) gọi **qua** Scout engine của từng model. Indexing vẫn do Scout + `ScoutIndexer` của core đảm nhiệm.

### D.1.2 `SearchServiceProvider`

```php
register(): $app->singleton(SearchManagerContract::class, fn($app) => $app->make(SearchManager::class));
boot():     mergeConfigFrom(config/search.php, 'lunar.search');
```

Facade `Lunar\Search\Facades\Search` → accessor `SearchManagerContract::class`.
Helper file `src/helpers.php`: `data_path(): string` → `__DIR__.'/Data'` (dùng cho `spatie/laravel-data`).

### D.1.3 `SearchManager`

```php
class SearchManager extends Manager implements SearchManagerContract {
    protected string $model = Product::class;

    createDatabaseDriver()    → buildProvider(DatabaseEngine::class)
    createMeilisearchDriver() → buildProvider(MeilisearchEngine::class)
    createTypesenseDriver()   → buildProvider(TypesenseEngine::class)
    buildProvider($p)         → container->make($p)
    model(string $model): self                       // set $this->model
    driver($driver = null): AbstractEngine
        IF $driver: RETURN parent::driver($driver)
        $engineMap = config('lunar.search.engine_map')
        $engine = $engineMap[$this->model] ?? $driver       // $driver = null ở nhánh này
        RETURN parent::driver($engine)                      // null ⇒ default
    getDefaultDriver() → config('scout.driver', 'database')
}
```

**Cách dùng điển hình**:
```php
Search::model(Product::class)->query('shirt')->filter(['brand' => ['Acme']])->sort('created_at:desc')->perPage(24)->get();
```

### D.1.4 Config `lunar.search` (merge từ `packages/search/config/search.php` + core `config/search.php`)

| Key | Nội dung | Nguồn |
|---|---|---|
| `lunar.search.facets` | `[ModelClass => [field => config]]` | packages/search |
| `lunar.search.models` | Danh sách model cần index/setup | core |
| `lunar.search.engine_map` | `[ModelClass => driverName]` | core |
| `lunar.search.indexers` | `[ModelClass => IndexerClass]` | core |

`facets` mặc định:
```php
[Product::class => ['brand' => []]]
```
Cấu trúc value của facet config (dùng bởi Meilisearch/Typesense engine):
- `label` (string): nhãn hiển thị
- `values` (map value => `['label' => ..., ...extra]`): metadata cho từng giá trị
- `facet_query` (string): Typesense `facet_query` expression

`engine_map` mặc định rỗng (comment-out) ⇒ tất cả dùng `config('scout.driver')`.

### D.1.5 `AbstractEngine` — builder API

| Method | Ý nghĩa |
|---|---|
| `extendQuery(\Closure)` | Thêm callback biến đổi `$queries` (nhưng xem [BUG] dưới) |
| `filter(array $filters)` | Gọi `addFilter` cho từng cặp |
| `addFilter($key, $value)` | `$filters[$key] = $value` |
| `getFilters(): array` | |
| `perPage(int)` | default 50 |
| `getFacets(): array` / `setFacets(array)` | Facet **đang active** (field => values) |
| `removeFacet(string $field, mixed $value = null)` | Không có value ⇒ bỏ cả field; có value ⇒ loại value đó |
| `sort(string)` | Dạng `field:asc\|desc` |
| `getSort(): ?string` | |
| `sortRaw(string)` | Sort expression thô (Typesense dùng) |
| `query(string)` / `getQuery(): ?string` | |
| `getSearchQueries(): Collection<SearchQuery>` | Xem dưới |
| `sortByIsValid(): bool` | protected |
| `deleteByIds(Collection): array` | default `[]` |
| `get(): mixed` | abstract |
| `getFieldConfig(): array` | abstract, protected |

**`getSearchQueries()`** — chiến lược faceted search:
```
facets = getFacetConfig()                         // tất cả field từ config
queries = [ SearchQuery{query, facets: array_keys(facets), facet_filters: this.facets} ]

FOR EACH (field, values) IN this.facets:          // mỗi facet đang active
    queries[] = SearchQuery{
        query,
        facets: [field],                          // chỉ tính facet này
        facet_filters: this.facets MINUS field,   // bỏ filter của chính nó ⇒ count không bị tự loại
    }

FOR EACH extender IN queryExtenders:
    call_user_func(extender, this, queries)       // ⚠ return value bị BỎ QUA

RETURN collect(queries)
```
⇒ Query #0 = kết quả chính (có facetDistribution đầy đủ). Query #1..n = "nếu bỏ filter của facet X thì còn bao nhiêu" — dùng để hiển thị count kiểu "Brand: Acme (12), Other (30)".

**[BUG]** `$params = call_user_func($extender, $this, $queries);` — không gán lại `$queries`, nên extender chỉ có thể **mutate by reference** (nếu nhận `&$queries`) hoặc vô dụng.

**`sortByIsValid()`**:
```
IF NOT sort: RETURN true
parts = explode(':', sort)
IF NOT isset(parts[1]): RETURN false
IF parts[1] NOT IN ['asc','desc']: RETURN false
config = getFieldConfig()
IF empty(config): RETURN false
field = first(config, fn(f) => f['name'] == parts[0])
RETURN field && (field['sort'] ?? false)
```
⇒ Chỉ Typesense có `getFieldConfig()` thật (đọc `scout.typesense.model-settings.{Model}.collection-schema.fields`). Meilisearch & Database luôn trả `[]` ⇒ `sortByIsValid()` luôn `false`.

**`getRawResults(\Closure $builder)`**:
```php
return $this->modelType::search($this->query, $builder)->paginateRaw(perPage: $this->perPage);
```
⇒ Dùng Scout `Builder` với callback nhận `(engine, query, options)` và trả raw payload; `paginateRaw` bọc thành `LengthAwarePaginator`.

### D.1.6 Data DTOs (`spatie/laravel-data`)

| DTO | Fields |
|---|---|
| `SearchResults` (`#[MapName(SnakeCaseMapper)]`) | `query: ?string`, `count: int`, `page: int`, `perPage: int`, `totalPages: int`, `hits: SearchHit[]`, `facets: SearchFacet[]`, `links: View`. `toArray()` override để `links` = `links->getData()['paginator']->toArray()['links']` |
| `SearchFacet` | `label: string`, `field: string`, `values: SearchFacetValue[]`, `hierarchy: bool = false` |
| `SearchFacetValue` | `label: string`, `value: string`, `count: int = 0`, `active: bool = false`, `children: SearchFacetValue[] = []` |
| `SearchHit` | `highlights: SearchHitHighlight[]`, `document: array` |
| `SearchHitHighlight` | `field: string`, `matches: string[]`, `snippet: ?string` |
| `SearchQuery` (`#[MapName(SnakeCaseMapper)]`) | `query: ?string = ''`, `facets: array = []`, `facetFilters: array = []` |

`SearchFacetValue::additional(array)` (từ `spatie/laravel-data`) được dùng để merge metadata từ config vào từng value.

---

## D.2 (#12) Indexers, searchable attributes, index settings

### D.2.1 `ScoutIndexer` (base, core)

```php
searchableAs(Model $model): string
    tablePrefix = config('lunar.database.table_prefix')
    name = str_replace(tablePrefix, '', model.getTable())
    RETURN config('scout.prefix') . name          // vd "products"

shouldBeSearchable(Model): bool                   // true
makeAllSearchableUsing(Builder): Builder          // identity
getScoutKey(Model): mixed                         // model.getKey()
getScoutKeyName(Model): mixed                     // model.getKeyName()
getSortableFields(): array                        // ['created_at','updated_at']
getFilterableFields(): array                      // ['__soft_deleted']
toSearchableArray(Model): array
    IF NOT model.attribute_data: data = model.toArray()
    ELSE: data = mapSearchableAttributes(model)
    RETURN ['id' => (string) model.id, ...data]
mapSearchableAttributes(Model): array
    attributes = AttributeManifest::getSearchableAttributes(model.getMorphClass())
    FOR EACH attribute:
        value = attribute_data.get(handle)
        IF value instanceof TranslatedText:
            FOR EACH (locale, text): data["{handle}_{locale}"] = text?.getValue()
        ELSE: data[handle] = model.attr(handle)
```

### D.2.2 `ProductIndexer` (core) — dùng cho `Product`

| | Nội dung |
|---|---|
| `getSortableFields()` | `created_at`, `updated_at`, `skus`, `status` |
| `getFilterableFields()` | `__soft_deleted`, `skus`, `status` |
| `makeAllSearchableUsing()` | eager load `thumbnail`, `variants(id,sku,product_id)`, `productType(id,name)`, `brand(id,name)` |
| `toSearchableArray()` | `id` (string), `status`, `product_type` (name), `brand` (name), `created_at` (unix int), + `mapSearchableAttributes()`, + `thumbnail` (url 'small' nếu có), + `skus` (array of variant sku) |

### D.2.3 `OrderIndexer` (core)

| | Nội dung |
|---|---|
| `getSortableFields()` | `customer_id`, `user_id`, `channel_id`, `created_at`, `updated_at`, `total` |
| `getFilterableFields()` | `customer_id`, `user_id`, `status`, `placed_at`, `channel_id`, `tags`, `__soft_deleted` |
| `makeAllSearchableUsing()` | eager load `channel`, `transactions`, `productLines`, `addresses(+country)`, `tags` |
| `toSearchableArray()` | `id`, `channel`, `reference`, `customer_reference`, `status`, `placed_at` (timestamp), `created_at`, `sub_total`, `total`, `currency_code`, `charges[]` (reference), `currency`, `lines[]` (description/identifier), + cho mỗi address: `{type}_{field}` cho 11 field + `{type}_country` + `{type}_fullname` |

### D.2.4 Các indexer khác (core)

`BrandIndexer`, `CollectionIndexer`, `CustomerIndexer`, `ProductOptionIndexer`, `OrderIndexer` — đăng ký trong `lunar.search.indexers`.

### D.2.5 Index settings — Meilisearch

Meilisearch cần **filterable attributes** và **sortable attributes** được khai báo trước khi filter/sort. Package `meilisearch` cung cấp command:

```
php artisan lunar:meilisearch:setup
```

Thuật toán (`src/Console/MeilisearchSetup.php`):
```
engine = EngineManager::createMeilisearchDriver()
FOR EACH searchable IN config('lunar.search.models'):
    model = new searchable
    indexName = model.searchableAs()
    TRY index = engine.getIndex(indexName); warn "Index found"
    CATCH Exception:
        warn message; info "Creating index"
        task = engine.createIndex(indexName); engine.waitForTask(task.taskUid)
        index = engine.getIndex(indexName)
    info "Update filterable fields"
    task = index.updateFilterableAttributes(model.getFilterableAttributes()); waitForTask
    info "Update sortable fields"
    task = index.updateSortableAttributes(model.getSortableAttributes()); waitForTask
```

**Không** set: `searchableAttributes`, `rankingRules`, `stopWords`, `synonyms`, `typoTolerance`, `pagination.maxTotalHits`.

### D.2.6 Index settings — Typesense

Đọc từ `config('scout.typesense.model-settings.{Model}.collection-schema.fields')` (do package `laravel/scout` typesense driver cung cấp). Lunar **không** có command setup riêng cho Typesense.

### D.2.7 Reindex commands

| Command | Nguồn | Việc |
|---|---|---|
| `php artisan scout:import "Lunar\Models\Product"` | Scout | Reindex 1 model |
| `php artisan scout:flush "..."` | Scout | Xoá index |
| `php artisan lunar:meilisearch:setup` | packages/meilisearch | Set filterable/sortable (idempotent) |

Lunar **không** có command `lunar:search:reindex` tổng. `lunar.search.models` chỉ được dùng bởi command Meilisearch setup.

---

## D.3 (#12) Meilisearch driver — chi tiết

### D.3.1 `MeilisearchEngine::get()`

```
paginator = getRawResults(function (Indexes $indexes, string $query, array $options) {
    engine = EngineManager::engine('meilisearch')
    queries = buildSearch($options, $indexes)
    response = engine.multiSearch(queries)

    completeResults = response.results[0]
    otherResults    = response.results[1..]

    facets = collect(completeResults.facetDistribution ?? [])
    FOR EACH otherResult:
        FOR EACH (field, facet) IN otherResult.facetDistribution ?? []:
            facets.put(field, facet)          // ⚠ GHI ĐÈ, không merge count

    RETURN [...completeResults, 'facetDistribution' => facets]
})

results = paginator.items()

RETURN SearchResults{
    query:       results.query,
    total_pages: paginator.lastPage(),
    page:        paginator.currentPage(),
    count:       paginator.total(),
    per_page:    paginator.perPage(),
    hits:        map(results.hits, SearchHit{highlights: collect(), document: hit}),
    facets:      mapFacets(results),
    links:       (clone paginator)->setCollection(collect(results.hits))
                    ->appends(['facets' => this.facets])->links(),
}
```

**Đặc điểm**:
- **Không** map `_formatted` → `highlights` luôn rỗng (khác Typesense).
- `facetDistribution` của các query phụ **ghi đè** lên query chính ⇒ count có thể sai [BUG].
- `hits` là raw document (array) — không hydrate model.

### D.3.2 `buildSearch()`

```
searchQueries = getSearchQueries()
requests = []
facets = getFacetConfig()

FOR EACH searchQuery:
    filters = collect()
    IF config('scout.soft_delete', false): filters.push('__soft_deleted = 0')

    msQuery = new Meilisearch\Contracts\SearchQuery
    msQuery.setIndexUid(indexes.getUid())
    msQuery.setQuery(searchQuery.query)
    msQuery.setFacets(array_keys(facets))            // ⚠ luôn tất cả facet
    msQuery.setHitsPerPage(options.hitsPerPage)
    msQuery.setPage(options.page)
    IF this.sort: msQuery.setSort([this.sort])       // ⚠ không validate

    FOR EACH (field, values) IN this.filters:
        filters.push(mapFilter(field, values))
    FOR EACH (field, values) IN searchQuery.facetFilters:
        filters.push(mapFilter(field, values))

    msQuery.setFilter(filters.toArray())
    requests.push(msQuery)

RETURN requests
```

**`mapFilter(field, value)`**:
```
values = collect(value)
IF values.count() > 1:
    RETURN '(' + values.map(v => '{field} = "{v}"').join(' OR ') + ')'
RETURN '{field} = "' + values.first() + '"'
```

### D.3.3 `mapFacets()`

```
collect(results.facetDistribution ?? {})
  .map((values, field) => SearchFacet{
      label:  getFacetConfig(field)['label'] ?? field,
      field,
      values: collect(values).map((count, value) => SearchFacetValue{
          label: value, value, count,
          active: in_array(value, this.facets[field] ?? []),
      }).values(),
  }).values()

FOR EACH facet:
    facetConfig = getFacetConfig(facet.field)
    FOR EACH facetValue:
        IF empty(facetConfig[facetValue.value]): CONTINUE
        facetValue.additional(facetConfig[facetValue.value])
```

⇒ Config facet dạng `['brand' => ['Acme' => ['hex_value' => '#f00']]]` — key của map là **value**, không phải `['values' => ...]` (khác Typesense).

---

## D.4 (#12) Typesense driver — chi tiết

### D.4.1 `get()`

```
TRY paginator = getRawResults(function (Documents $documents, string $query, array $options) {
    engine = EngineManager::engine('typesense')
    request = { searches: buildSearch($options) }
    response = engine.getMultiSearch()->perform(request, {
        collection: (new modelType).searchableAs()
    })

    completeResults = response.results[0]
    otherResults    = response.results[1..]

    facets = collect(completeResults.facet_counts)
                 .mapWithKeys(f => [f.field_name => f])
    FOR EACH otherResult:
        FOR EACH facet IN otherResult.facet_counts:
            facets.put(facet.field_name, facet)
    RETURN [...completeResults, 'facet_counts' => facets.toArray()]
})
CATCH (ConnectException | ServiceUnavailable e):
    Log::error(e.message)
    paginator = new LengthAwarePaginator(items: {hits: [], facet_counts: []}, total: 0, perPage: this.perPage, currentPage: 1)

results = paginator.items()
documents = map(results.hits, SearchHit{
    highlights: map(hit.highlights ?? [], SearchHitHighlight{field, matches: matched_tokens, snippet}),
    document: hit.document,
})
facets = map(results.facet_counts ?? [], SearchFacet{
    label: getFacetConfig(field_name)['label'] ?? '',
    field: field_name,
    values: map(counts, SearchFacetValue{label: value, value, count}),
})

FOR EACH facet, FOR EACH facetValue:
    valueConfig = facetConfig['values'][facetValue.value] ?? null    // ✅ khác Meilisearch
    IF NOT valueConfig: CONTINUE
    facetValue.label = valueConfig['label'] ?? facetValue.value
    unset(valueConfig['label'])
    facetValue.additional(valueConfig)

RETURN SearchResults{..., links: (clone paginator)->setCollection(collect(results.hits))
        ->appends(['facets' => http_build_query(this.facets)])->links()}
```

### D.4.2 `buildSearch()`

```
searchQueries = getSearchQueries()
facets = getFacetConfig()

FOR EACH searchQuery:
    filters = collect(options.filter_by)

    FOR EACH (key, value) IN this.filters:
        filters.push("{key}:" + collect(value).join(','))

    facetQuery = collect(facets)
        .filter((cfg, field) => in_array(field, searchQuery.facets))
        .map(cfg => cfg['facet_query']).filter()->join(',')

    FOR EACH (field, values) IN searchQuery.facetFilters:
        values = map(v => (v == 'false' || v == 'true') ? v : '`'+v+'`')
        IF values.count() > 1: filters.push("{field}:[" + values.join(',') + "]"); CONTINUE
        filters.push("{field}:=" + values.join(','))

    queryBy = options.query_by
    IF NOT this.query: queryBy = str_replace('embedding,', '', queryBy)

    params = {
        ...options,
        query_by:    queryBy,
        q:           searchQuery.query,
        facet_query: facetQuery,
        prefix:      false,
        exlude_fields: 'embedding',            // ⚠ typo "exlude"
        max_facet_values: 50,
        sort_by:     this.sortRaw ?: (sortByIsValid() ? this.sort : '_text_match:desc'),
        facet_by:    implode(',', searchQuery.facets),
    }
    IF this.query: params.vector_query = 'embedding:([], k: 200)'
    IF filters.count(): params.filter_by = filters.join(' && ')

    requests.push(params)

RETURN requests
```

**Đặc điểm nghiệp vụ**: hỗ trợ **hybrid/vector search** qua field `embedding` — khi có query text thì thêm `vector_query` (k=200) và loại `embedding` khỏi `query_by`; khi query rỗng thì bỏ `embedding` khỏi `query_by`.

### D.4.3 `deleteByIds()`

```php
$typesense = app(EngineManager::class)->engine('typesense');
$index = (new Product)->searchableAs();                    // ⚠ hardcode Product
return $typesense->getCollections()[$index]->documents->delete([
    'filter_by' => 'id: ['.$ids->join(',').']',
]);
```

---

## D.5 (#12) Database driver — fallback

```php
get():
    results = get_search_builder($this->modelType, $this->query)->paginate()   // ⚠ default perPage 15, bỏ qua this.perPage
    documents = map(results.items(), SearchHit{highlights: collect(), document: hit.toSearchableArray()})
    RETURN SearchResults{
        query, total_pages: results.lastPage(), page: results.currentPage(),
        count: results.total(), per_page: results.perPage(),
        hits: documents, facets: collect(),
    }
getFieldConfig(): []
```

`get_search_builder` là helper trong **`packages/admin/src/helpers.php`** (không phải core):
```
IF config('lunar.panel.scout_enabled', false) AND model dùng trait Searchable:
    RETURN model::search($search)
ELSE:
    query = model::query()
    search = generate_search_term_expression(search, true, connection)
    FOR EACH word IN explode(' ', search):
        query.where(fn: OR across attribute_data->{handle}->value của các attribute TranslatedText searchable)
    RETURN query
```
⇒ `DatabaseEngine` **phụ thuộc package admin** (hoặc phải tự cung cấp helper). Rebuild cần tách helper này ra khỏi admin.

---

# PART E — TABLE RATE SHIPPING

## E.1 (#13) Mô hình nghiệp vụ: zone → rate → method

### E.1.1 Khái niệm

```
ShippingZone (vùng địa lý)  ──1:N──  ShippingRate (giá của 1 method trong zone)
       │                                    │
       │ N:M (country/state/postcode)       │ N:1
       ▼                                    ▼
  Country / State /                    ShippingMethod (loại hình giao, driver, schedule,
  ShippingZonePostcode                  weight constraints, customer groups)
                                             │ 1:N
                                             ▼
                                        Price (polymorphic, priceable_type = 'shipping_rate')
                                        [base price + price breaks (tier)]
```

**Điểm cốt lõi cần hiểu**:
- `ShippingMethod` = **định nghĩa** (tên, driver, cấu hình). Không gắn với địa lý.
- `ShippingRate` = **cặp (method, zone)** + giá. Chính là `Purchasable` được đưa vào `ShippingOption`.
- Giá nằm trên `ShippingRate` (bảng `prices` của core, polymorphic), gồm:
  - **Base price**: `min_quantity = 1`, `customer_group_id = null` — 1 row / currency.
  - **Price breaks (tier)**: `min_quantity > 1` — ngưỡng theo **cart total** hoặc **weight** tuỳ `method.data.charge_by`.
  - **Customer group price**: `customer_group_id != null` — ưu tiên hơn price break ở driver ShipBy.

### E.1.2 Các chiều phân giải (dimensions)

| Chiều | Nguồn | Áp dụng ở |
|---|---|---|
| Country | `cart.shippingAddress.country` hoặc `cart.shippingEstimateMeta['country']` | Zone resolver |
| State | `cart.shippingAddress.state` (string → `State::whereName()`) hoặc meta | Zone resolver |
| Postcode | `cart.shippingAddress.postcode` hoặc meta | Zone + Postcode resolver |
| Customer group | `cart.user.customers.first().customerGroups` ?? `[CustomerGroup::getDefault()]` | Rate resolver |
| Cart weight | Σ line weight → kg | Rate resolver (min/max) + ShipBy tier |
| Cart subtotal | Σ `line.subTotal.value` | ShipBy/FlatRate/FreeShipping tier |
| Cart discount total | `cart.discountTotal.value` | FreeShipping (`use_discount_amount`) |
| Stock | `line.purchasable.shippable && stock < quantity` | Rate resolver (`stock_available`) |
| Thời gian | `now()` vs `method.data.schedule` | Rate resolver (`isAvailable`) |
| Currency | `cart.currency` | Pricing + ShippingDiscount |
| Product exclusions | Zone ↔ ExclusionList ↔ Product | Driver `resolve()` |

---

## E.2 (#14) Models, fields, relations

### E.2.1 Bảng DB (10 bảng + 3 pivot)

**`{prefix}shipping_zones`**

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigIncrements | |
| `name` | string | |
| `type` | string, index | `unrestricted` \| `countries` \| `states` \| `postcodes` |
| timestamps | | |

**`{prefix}shipping_methods`**

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigIncrements | |
| `name` | string | |
| `description` | text nullable | RichEditor ở admin |
| `code` | string nullable, index | **Định danh ShippingOption**; phải unique trên thực tế |
| `enabled` | boolean default true | **[QUIRK]** không được check ở resolver (chỉ `ShippingRate.enabled` được check) |
| `stock_available` | boolean default false | Nếu true: chỉ hiện khi mọi item còn hàng |
| `cutoff` | time nullable | **ĐÃ XOÁ** bởi migration `2026_04_07`; migrate sang `data.schedule` |
| `data` | json nullable (jsonb trên PG) | `{charge_by, schedule, minimum_spend, use_discount_amount}` |
| `driver` | string | `free-shipping` \| `flat-rate` \| `ship-by` \| `collection` |
| `min_weight` | decimal(10,3) nullable | |
| `max_weight` | decimal(10,3) nullable | |
| `weight_unit` | string nullable | `kg` \| `g` \| `lbs` |
| timestamps | | |

**`{prefix}shipping_rates`**

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `id` | bigIncrements | |
| `shipping_method_id` | FK | |
| `shipping_zone_id` | FK | |
| `enabled` | boolean default true | Được check đầu tiên trong resolver |
| timestamps | | |

**`{prefix}shipping_exclusion_lists`**: `id`, `name` (string **unique**), timestamps.

**`{prefix}shipping_exclusions`**: `id`, `shipping_exclusion_list_id` (FK), `purchasable_type`+`purchasable_id` (morphs, index `shipping_exclusions_purchasable_type_purchasable_id_index`), timestamps.

**`{prefix}exclusion_list_shipping_zone`** (pivot): `id`, `exclusion_id` (FK → `shipping_exclusion_lists`), `shipping_zone_id` (FK), timestamps.

**`{prefix}country_shipping_zone`** (pivot): `id`, `country_id` (FK), `shipping_zone_id` (FK), timestamps.

**`{prefix}state_shipping_zone`** (pivot): `id`, `state_id` (FK), `shipping_zone_id` (FK), timestamps.

**`{prefix}shipping_zone_postcodes`**: `id`, `shipping_zone_id` (FK), `postcode` (string, index), timestamps.

**`{prefix}order_shipping_zone`** (pivot): `id`, `order_id` (FK), `shipping_zone_id` (FK), timestamps.

**`{prefix}customer_group_shipping_method`** (pivot): `id`, `customer_group_id` (FK), `shipping_method_id` (FK), `enabled` (bool default false, index), `starts_at` (ts nullable, index), `ends_at` (ts nullable, index), `visible` (bool default true, index), timestamps.
> `enabled/starts_at/ends_at` sinh bởi Blueprint macro `scheduling()`.

### E.2.2 `ShippingZone`

```php
class ShippingZone extends BaseModel implements Contracts\ShippingZone {
    use HasFactory, LogsActivity;
    protected $guarded = [];

    booted(): deleting → DB::transaction {
        rates()->delete(); countries()->detach(); orders()->detach();
        states()->detach(); shippingExclusions()->detach(); postcodes()->delete();
    }

    shippingMethods(): HasMany(ShippingMethod)
    countries():  BelongsToMany(Country,  '{prefix}country_shipping_zone')->withTimestamps()
    orders():     BelongsToMany(Order,    '{prefix}order_shipping_zone')->withTimestamps()
    states():     BelongsToMany(State,    '{prefix}state_shipping_zone')->withTimestamps()
    postcodes():  HasMany(ShippingZonePostcode)
    rates():      HasMany(ShippingRate)
    shippingExclusions(): BelongsToMany(ShippingExclusionList,
                            '{prefix}exclusion_list_shipping_zone',
                            'shipping_zone_id', 'exclusion_id')->withTimestamps()
}
```
Không có `scope` nào; `whereType()` là Eloquent mặc định.

### E.2.3 `ShippingMethod`

```php
class ShippingMethod extends BaseModel implements Contracts\ShippingMethod {
    use HasCustomerGroups, HasFactory, LogsActivity;
    protected $guarded = [];
    protected $casts = ['data' => AsArrayObject::class];

    booted(): deleting → DB::transaction {
        customerGroups()->detach(); shippingRates()->delete();
    }

    shippingRates(): HasMany(ShippingRate)

    scopeAvailableAt(Builder $q, Carbon $now): Builder
    isAvailable(?Carbon $now = null): bool
    driver(): ShippingRateInterface               // Shipping::driver($this->driver)
    customerGroups(): BelongsToMany(CustomerGroup, '{prefix}customer_group_shipping_method')
        ->withPivot(['visible','enabled','starts_at','ends_at'])->withTimestamps()
}
```

**`isAvailable()`** — lịch hoạt động:
```
now = $now ?? now()
schedule = this.data['schedule'] ?? null
IF NOT schedule: RETURN true                     // không cấu hình ⇒ luôn available
dayKey = (string) now.isoWeekday()               // 1 = Monday … 7 = Sunday
day = (array) (schedule[dayKey] ?? [])
IF NOT (day['enabled'] ?? false): RETURN false   // ngày không bật ⇒ không available
from = day['from'] ?? null
IF from AND now < now.copy().setTimeFromTimeString(from): RETURN false
to = day['to'] ?? null
IF to AND now > now.copy().setTimeFromTimeString(to): RETURN false
RETURN true
```

**`scopeAvailableAt()`** — phiên bản SQL:
```sql
WHERE (
    data->schedule IS NULL
    OR (
        JSON_CONTAINS(data->schedule->{dayKey}->enabled, true)
        AND (data->schedule->{dayKey}->from IS NULL OR TIME(data->schedule->{dayKey}->from) <= now)
        AND (data->schedule->{dayKey}->to   IS NULL OR TIME(data->schedule->{dayKey}->to)   >= now)
    )
)
```
**[QUIRK]** `scopeAvailableAt` **không** được dùng ở đâu trong package (resolver dùng `isAvailable()`). Cũng có vấn đề precedence: `orWhereJsonContains(...)->where(...)->where(...)` — nhóm OR đầu không được bọc đúng như `isAvailable()`.
**[QUIRK]** `whereTime('data->schedule->1->from', ...)` trên JSON path phụ thuộc driver DB.

**`data` schema thực tế được dùng**:

| Key | Kiểu | Dùng bởi |
|---|---|---|
| `charge_by` | `'cart_total'` \| `'weight'` | ShipBy; admin form |
| `schedule` | `{ "1".."7": {enabled: bool, from: "HH:MM"\|null, to: "HH:MM"\|null} }` | `isAvailable()` |
| `minimum_spend` | number \| `{CURRENCY: number}` | FreeShipping |
| `use_discount_amount` | bool | FreeShipping |

### E.2.4 `ShippingRate`

```php
class ShippingRate extends BaseModel implements Contracts\ShippingRate, Purchasable {
    use HasFactory, HasPrices, LogsActivity;
    protected $guarded = [];
    private ?TaxClass $resolvedTaxClass;             // không khởi tạo — dùng ?? an toàn

    booted(): deleting → DB::transaction { prices()->delete(); }

    shippingZone():   BelongsTo(ShippingZone)
    shippingMethod(): BelongsTo(ShippingMethod)

    // Purchasable
    getPrices(): Collection                  // $this->prices
    getUnitQuantity(): int                   // 1
    getTaxClass(): TaxClassContract          // resolvedTaxClass ?? TaxClass::getDefault()
    getTaxReference(): ?string               // shippingMethod.code
    getType(): string                        // 'shipping'
    isShippable(): bool                      // false
    getDescription(): ?string                // shippingMethod.name ?: driver()->name()   [BUG: driver() không tồn tại]
    getOption(): ?string                     // shippingMethod.code
    getOptions(): Collection                 // collect()
    getIdentifier(): ?string                 // shippingMethod.code
    getThumbnail(): ?string                  // null
    canBeFulfilledAtQuantity(int): bool      // true
    getTotalInventory(): int                 // 1
    isPurchasable(): bool                    // true

    getShippingOption(CartContract $cart): ?ShippingOption
    resolveHighestTaxRateInCart(Cart): ?TaxClass    // private
}
```

**`getShippingOption()`** — điểm vào quan trọng nhất:
```
calculateBy = config('lunar.shipping-tables.shipping_rate_tax_calculation')   // 'default' | 'highest' | callable
IF is_callable(calculateBy):
    resolvedTaxClass = call_user_func(calculateBy, cart)
ELSEIF calculateBy == 'highest':
    resolvedTaxClass = resolveHighestTaxRateInCart(cart)
// 'default' ⇒ không set ⇒ getTaxClass() trả TaxClass::getDefault()

RETURN shippingMethod.driver().resolve(new ShippingOptionRequest(shippingRate: this, cart))
```

**`resolveHighestTaxRateInCart()`**:
```
highestRate = false; highestTaxClass = null
FOR EACH line IN cart.lines:
    IF line.purchasable.taxClass:
        FOR EACH amount IN line.purchasable.taxClass.taxRateAmounts:
            IF highestRate === false OR amount.percentage > highestRate:
                highestRate = amount.percentage
                highestTaxClass = line.purchasable.taxClass
RETURN highestTaxClass
```

### E.2.5 `ShippingZonePostcode`

```php
class ShippingZonePostcode extends BaseModel implements Contracts\ShippingZonePostcode {
    protected $guarded = [];
    shippingZone(): BelongsTo(ShippingZone)
    setPostcodeAttribute(?string $value): void {
        $this->attributes['postcode'] = str_replace(' ', '', $value);   // bỏ mọi space
    }
}
```
⇒ Postcode lưu **không có space**, uppercase hay không là do input (không tự upper) [QUIRK].

### E.2.6 `ShippingExclusionList`

```php
class ShippingExclusionList extends BaseModel implements Contracts\ShippingExclusionList {
    use HasFactory, LogsActivity;
    booted(): deleting { exclusions()->delete(); shippingZones()->detach(); }
    exclusions(): HasMany(ShippingExclusion)
    shippingZones(): BelongsToMany(ShippingZone, '{prefix}exclusion_list_shipping_zone', 'exclusion_id', 'shipping_zone_id')
}
```

### E.2.7 `ShippingExclusion`

```php
class ShippingExclusion extends BaseModel implements Contracts\ShippingExclusion {
    list(): BelongsTo(ShippingZone::modelClass())     // [BUG] FK suy ra 'shipping_zone_id' — cột không tồn tại
                                                      //       đúng phải là ShippingExclusionList + 'shipping_exclusion_list_id'
    purchasable(): MorphTo('purchasable')
}
```

### E.2.8 Morph map (đăng ký trong service provider)

```php
Relation::morphMap([
    'shipping_exclusion'      => ShippingExclusion::modelClass(),
    'shipping_exclusion_list' => ShippingExclusionList::modelClass(),
    'shipping_method'         => ShippingMethod::modelClass(),
    'shipping_rate'           => ShippingRate::modelClass(),
    'shipping_zone'           => ShippingZone::modelClass(),
    'shipping_zone_postcode'  => ShippingZonePostcode::modelClass(),
]);
```
⇒ `prices.priceable_type = 'shipping_rate'`; `shipping_exclusions.purchasable_type = 'product'`.

---

## E.3 (#15) Resolvers — cách resolve shipping option cho cart

### E.3.1 Chuỗi gọi tổng thể

```
ShippingManifest::getOptions($cart)
  → Pipeline(cart) through ShippingModifiers::getModifiers()      // [ShippingModifier]
      → ShippingModifier::handle($cart, $next)
          → Shipping::shippingRates($cart)->get()        = ShippingRateResolver
          → Shipping::shippingOptions($cart)->get(lookup) = ShippingOptionResolver
              → (mỗi rate) rate.getShippingOption(cart) → method.driver().resolve(request)
          → ShippingManifest::addOption($option) cho mỗi option
      → $next($cart)
  → RETURN manifest.options
```

`ShippingManifest` có **re-entrancy guard** `protected bool $resolving`:
```
IF resolving: RETURN this.options          // modifier gọi cart.calculate() → ApplyShipping → getShippingOption → getOptions → trả luôn
resolving = true
TRY  pipeline(...)
FINALLY resolving = false
```

### E.3.2 `ShippingRateResolver` — chi tiết

**Khởi tạo** (`__construct(?CartContract $cart = null)` → `cart($cart)`):

```
cart(cart):
  this.cart = cart
  shippingMeta = cart.shippingEstimateMeta

  allCartItemsAreInStock = NOT cart.lines.first(fn(line) =>
      line.purchasable.shippable && line.purchasable.stock < line.quantity)

  cartWeightKg = Σ over lines:
      value = (float) (line.purchasable.weight_value ?? 0)
      unit  = line.purchasable.weight_unit ?? 'kg'
      Converter::from("weight.{unit}")->to('weight.kg')
               ->value(value * line.quantity)->convert()->getValue()

  customerGroups = collect([CustomerGroup::getDefault()])
  IF user = cart.user:
      customerGroups = user.customers.first()?.customerGroups ?: customerGroups

  IF shippingMeta NOT empty:
      postcode(shippingMeta['postcode'] ?? null)
      country(shippingMeta['country'] ?? null)          // ⚠ là string/country object? — xem dưới
      state(shippingMeta['state'] ?? null)
      RETURN this
  IF shippingAddress = cart.shippingAddress:
      country(shippingAddress.country)
      postcode(shippingAddress.postcode)
      state(shippingAddress.state)
  RETURN this
```

> **`shippingEstimateMeta['country']`**: `Cart::getEstimatedShipping($params)` nhận `$params` từ FE. Resolver truyền thẳng vào `country()`, mà `country()` khai báo `?CountryContract`. Vì vậy FE **phải** truyền `Country` model (hoặc `Country::where('iso2', ...)->first()`). Nếu truyền string ISO2 ⇒ TypeError. **[QUIRK]** cần rebuild cẩn thận.

**`get()`**:

```
G1 IF NOT postcode OR NOT country: RETURN collect()            // ⚠ thiếu 1 trong 2 ⇒ KHÔNG có option nào
G2 zones = Shipping::zones()
              ->country(this.country)
              ->state(State::whereName(this.state)->first())   // null nếu state null/không tìm thấy
              ->postcode(new PostcodeLookup(country, postcode))
              ->get()
G3 shippingRates = collect()
G4 FOR EACH zone IN zones:
       zoneShippingRates = zone.rates
         .reject(rate => !rate.enabled)                                             // (R1)
         .reject(rate => !rate.shippingMethod()->customerGroup(this.customerGroups)->first())  // (R2)
         .reject(rate => { method = rate.shippingMethod
                           IF NOT method: RETURN true
                           RETURN !method.isAvailable() })                          // (R3)
         .reject(rate => { IF allCartItemsAreInStock OR NOT (rate.shippingMethod.stock_available ?? false)
                               RETURN false
                           RETURN true })                                           // (R4)
         .reject(rate => { method = rate.shippingMethod
                           minW = method.min_weight; maxW = method.max_weight
                           IF minW === null AND maxW === null: RETURN false
                           cartWeight = cartWeightIn(method.weight_unit ?? 'kg')
                           IF minW !== null AND cartWeight < (float) minW: RETURN true
                           IF maxW !== null AND cartWeight > (float) maxW: RETURN true
                           RETURN false })                                          // (R5)
       push all zoneShippingRates
G5 RETURN shippingRates.filter().unique(rate => rate.shippingMethod.code)
```

**`cartWeightIn($unit)`**: `'kg'` → `cartWeightKg`; khác → `Converter::from('weight.kg')->to("weight.{$unit}")->value(cartWeightKg)->convert()->getValue()`.

**Giải thích từng reject**:

| # | Điều kiện loại | Nguồn dữ liệu |
|---|---|---|
| R1 | `shipping_rates.enabled = false` | cột `enabled` |
| R2 | Method không thuộc customer group nào của cart **hoặc** pivot không thoả `(enabled OR visible)` + `starts_at <= now <= ends_at` | `applyCustomerGroupScope()` của core |
| R3 | Method không available theo `data.schedule` | `isAvailable()` |
| R4 | Có item shippable hết hàng **và** method yêu cầu `stock_available` | `purchasable.stock`, `purchasable.shippable` |
| R5 | Cart weight ngoài `[min_weight, max_weight]` (theo `weight_unit` của method) | `weight_value/weight_unit` của purchasable |

**R2 chi tiết** — `applyCustomerGroupScope` (core `HasCustomerGroups`):
```sql
whereHas('customerGroups', fn($rel) =>
    $rel->whereIn(pivot.customer_group_id, $groupIds)
        ->where(fn($q) => $q->whereNull('starts_at')->orWhere('starts_at','<=',$startsAt))
        ->where(fn($q) => $q->whereNull('ends_at')->orWhere('ends_at','>=',$endsAt))
        ->where(fn($q) => $q->where('enabled', true)->orWhere('visible', true))
)
```
`$startsAt` default `now()`, `$endsAt` default `now()->addSecond()`.
⇒ Điều kiện `enabled OR visible` là **OR**, không phải AND ⇒ một method `visible=true, enabled=false` **vẫn** được trả về. Đây là thiết kế có chủ ý (visible = hiện cho khách, enabled = cho phép đặt) nhưng resolver không phân biệt.

### E.3.3 `ShippingZoneResolver` — chi tiết

```php
country(?CountryContract): self  → $this->country = ...; $this->types->push('countries')
state(?StateContract): self      → $this->state = ...;   $this->types->push('states')
postcode(PostcodeLookup): self   → $this->postcodeLookup = ...; $this->types->push('postcodes')
```

**`get()`** — SQL logic:
```
query = ShippingZone::query()->whereType('unrestricted')

query->orWhere(function ($builder) {
    IF this.country:
        $builder->orWhere(function ($qb) {
            $qb->whereHas('countries', fn($q) => $q->where('country_id', this.country.id))
               ->whereType('countries');
        });
    IF this.state:
        $builder->orWhere(function ($qb) {
            $qb->whereHas('states', fn($q) => $q->where('state_id', this.state.id))
               ->whereType('states');
        });
    IF this.postcodeLookup:
        $builder->orWhere(function ($qb) {
            $qb->whereHas('postcodes', fn($q) => $q->whereIn('postcode', this.postcodeLookup.getParts()))
               ->where(fn($qb) => $qb->whereHas('countries',
                     fn($q) => $q->where('country_id', this.postcodeLookup.country.id)))
               ->whereType('postcodes');
        })->orWhere(function ($qb) {
            $qb->whereHas('countries', fn($q) => $q->where('country_id', this.postcodeLookup.country.id))
               ->whereType('countries');
        });
});

RETURN query->get()
```

**Diễn giải nghiệp vụ** — một zone khớp nếu:
1. `type = 'unrestricted'` (luôn khớp), **hoặc**
2. `type = 'countries'` và zone có country = country của cart, **hoặc**
3. `type = 'states'` và zone có state = state của cart, **hoặc**
4. `type = 'postcodes'` và zone có postcode ∈ parts **và** zone có country = country của lookup, **hoặc**
5. `type = 'countries'` và zone có country = country của lookup (nhánh OR cuối — dùng khi `postcode` được set)

⇒ **Zone `countries` khớp 2 lần** (nhánh 2 và nhánh 5) khi có postcode ⇒ có thể trả **duplicate zone** trong collection. `ShippingRateResolver` không `unique()` zones ⇒ rate bị xử lý 2 lần, nhưng bước `unique(method.code)` cuối cùng che lỗi này.

**[QUIRK]** `$this->types` được push nhưng **không dùng** để build query.
**[QUIRK]** `State::whereName($this->state)` — nếu `$state` null ⇒ `whereName(null)` ⇒ không match ⇒ `state` = null ⇒ nhánh 3 không chạy.

### E.3.4 `PostcodeResolver` + `PostcodeManager`

**`PostcodeResolverInterface`**:
```php
supportsCountry(CountryContract): bool
getParts(string $postcode, CountryContract): Collection<int,string>
```

**`PostcodeResolver` (default)**:
```php
protected array $countries = [];        // rỗng = match mọi country (catch-all)

supportsCountry(country): empty(countries) || in_array(country.iso2, countries, true)

getParts(postcode, country): Collection {
    p = str_replace(' ', '', strtoupper(postcode))
    RETURN collect([
        p,
        rtrim(substr(p, 0, -3), 'a..zA..Z'),
        rtrim(substr(p, 0, -3), 'a..zA..Z').'*',
        rtrim(p, '0..9'),
        rtrim(p, '0..9').'*',
        substr(p, 0, 2),
        substr(p, 0, 2).'*',
        substr(p, 0, 1),
    ])->filter()->unique()->values()
}
```

**[BUG quan trọng]** `rtrim($s, 'a..zA..Z')` — PHP `rtrim` **không** hỗ trợ range `a..z`; charlist được hiểu là tập ký tự `{a, ., z, A, Z}`. Tương tự `rtrim($s, '0..9')` = `{0, ., 9}`. Vì vậy logic "bỏ 3 ký tự cuối rồi trim chữ cái" thực tế chỉ trim các ký tự `a . z A Z` và `0 . 9`. Ví dụ `SW1A1AA`:
- `p = 'SW1A1AA'`
- `substr(p,0,-3) = 'SW1A'` → `rtrim('SW1A', 'a..zA..Z')` = `'SW1'` (bỏ 'A')
- `rtrim(p,'0..9')` = `'SW1A1AA'` (không ký tự cuối nào thuộc {0,.,9})

Rebuild **phải** quyết định: giữ bug-for-bug hay implement đúng ý định (`[a-z]+$` / `[0-9]+$`).

**`PostcodeManager`**:
```php
protected Collection $resolvers;         // string|PostcodeResolverInterface, theo thứ tự đăng ký

addResolver(string|PostcodeResolverInterface|array $resolver): self
    foreach (is_array ? : [$resolver]) push

country(CountryContract $country): PostcodeResolverInterface
    FOR EACH (index, resolver) IN resolvers.reverse():     // ⚠ đảo ngược: đăng ký sau thắng
        instance = resolveInstance(index, resolver)
        IF instance.supportsCountry(country): RETURN instance
    THROW NoPostcodeResolverException::forCountry(country.iso2)

getResolvers(): Collection
protected resolveInstance(int $index, ...): PostcodeResolverInterface
    IF đã là instance: RETURN
    instance = app().make(resolver)                        // lazy resolve qua container
    IF NOT instance instanceof PostcodeResolverInterface: THROW InvalidArgumentException
    resolvers.put(index, instance)                         // cache in-place
```

**`NoPostcodeResolverException::forCountry($iso2)`** message:
```
No postcode resolver is registered that supports country [{iso2}]. Register a resolver via Postcode::addResolver() or ensure the default PostcodeResolver remains registered.
```

**Đăng ký mặc định** (service provider `register()`):
```php
$this->app->singleton(PostcodeManager::class, function () {
    $manager = new PostcodeManager;
    $manager->addResolver(PostcodeResolver::class);
    return $manager;
});
```

**`PostcodeLookup` DTO**:
```php
__construct(public CountryContract $country, public string $postcode)
getParts(): Collection   // Postcode::country(country)->getParts(postcode, country)
```

### E.3.5 `ShippingOptionResolver`

```php
protected ?CartContract $cart;
__construct(?CartContract $cart = null)
cart(CartContract): self

get(ShippingOptionLookup $lookup): Collection {
    options = collect()
    IF NOT this.cart: RETURN collect()                     // ⚠ không có cart ⇒ rỗng
    FOR EACH rate IN lookup.shippingRates:
        options.push((object) [
            'shippingRate' => rate,
            'option'       => rate.getShippingOption(this.cart),   // có thể null
        ])
    RETURN options
        .filter(fn(o) => (bool) o.option)                  // bỏ null
        .unique(fn(o) => o.option.getIdentifier())         // dedupe theo method code
        .each(fn(o) => ShippingOptionResolvedEvent::dispatch(this.cart, o.shippingRate, o.option))
}
```

**`ShippingOptionLookup` DTO**:
```php
__construct(public Collection $shippingRates) {
    throw_if(
        $this->shippingRates->filter(fn($m) => get_class($m) != ShippingRate::class)->count(),
        InvalidArgumentException::class
    );
}
```
⇒ So sánh `get_class()` với class **cụ thể** `ShippingRate`, không dùng interface ⇒ nếu app override model (ModelManifest) bằng subclass thì **throw** [BUG].

**`ShippingOptionRequest` DTO**: `__construct(public ShippingRate $shippingRate, public CartContract $cart)`.

### E.3.6 `ShippingModifier`

```php
public function handle(Cart $cart, \Closure $next) {
    $shippingRates = Shipping::shippingRates($cart)->get();
    $options = Shipping::shippingOptions($cart)->get(
        new ShippingOptionLookup(shippingRates: $shippingRates)
    );
    foreach ($options as $option) {
        ShippingManifest::addOption($option->option);
    }
    return $next($cart);
}
```
Đăng ký: `$shippingModifiers->add(ShippingModifier::class)` trong `boot()`.
⇒ Đây là **cầu nối duy nhất** giữa table-rate-shipping và core `ShippingManifest`.

---

## E.4 (#16) Drivers `ShippingMethods/*` — từng loại, công thức

Tất cả implement `ShippingRateInterface`:
```php
name(): string
description(): string
on(ShippingRate $shippingRate): self        // set context (KHÔNG được gọi trong flow resolve!)
resolve(ShippingOptionRequest): ?ShippingOption
```

> **[BUG]** `on()` không bao giờ được gọi. `ShippingManager::buildProvider()` chỉ `container->make(Driver::class)`; mỗi driver tự đọc `$request->shippingRate`. Property `public ShippingRate $shippingRate` do đó **uninitialized** nếu ai gọi `name()`/`description()` trước `resolve()`.

### E.4.1 `FreeShipping` (`driver = 'free-shipping'`)

```
name: 'Free Shipping'
description: 'Offer free shipping for your customers'

resolve(request):
  rate = request.shippingRate; method = rate.shippingMethod; zone = rate.shippingZone
  data = method.data; cart = request.cart

  // 1. Exclusions
  productIds = cart.lines.load('purchasable').pluck('purchasable.product_id')
  hasExclusions = zone.shippingExclusions()->whereHas('exclusions', fn($q) =>
      $q->wherePurchasableType(Product::morphName())->whereIn('purchasable_id', productIds)
  )->exists()
  IF hasExclusions: RETURN null

  // 2. Ngưỡng chi tiêu
  subTotal = Σ cart.lines.subTotal.value
  IF data['use_discount_amount'] ?? false: subTotal -= cart.discountTotal.value
  minSpend = data['minimum_spend'] ?? null
  IF is_array(minSpend): minSpend = minSpend[cart.currency.code] ?? null
  IF minSpend IS NULL OR minSpend > subTotal: RETURN null        // ⚠ không cấu hình ⇒ KHÔNG BAO GIỜ free

  RETURN ShippingOption{
      name:        method.name,
      description: method.description,
      identifier:  rate.getIdentifier(),          // = method.code
      price:       new Price(0, cart.currency, 1),
      taxClass:    rate.getTaxClass(),
      option:      zone.name,
      meta:        {shipping_zone: zone.name},
      // ⚠ KHÔNG set taxReference
  }
```

**Công thức**: `price = 0` khi `subTotal' >= minSpend`, với `subTotal' = Σ line.subTotal - (use_discount_amount ? cart.discountTotal : 0)`.
**[QUIRK]** `minimum_spend` là **minor units** (int) khi scalar; khi là map thì value theo currency code cũng là minor units.

### E.4.2 `FlatRate` (`driver = 'flat-rate'`)

```
name: 'Flat Rate Shipping'
description: 'Offer a set price to ship per order total or per line total.'

resolve(request):
  // 1. Exclusions (giống FreeShipping)
  IF hasExclusions: RETURN null

  // 2. Giá
  subTotal = Σ cart.lines.subTotal.value
  pricing = Pricing::for(rate).qty(subTotal).get()
  IF NOT pricing.matched: RETURN null

  RETURN ShippingOption{
      name:        method.name ?: this.name(),
      description: method.description ?: this.description(),
      identifier:  rate.getIdentifier(),
      price:       pricing.matched.price,
      taxClass:    rate.getTaxClass(),
      taxReference: rate.getTaxReference(),
      option:      zone.name,
      meta:        {shipping_zone: zone.name},
  }
```

**Công thức**: dùng `PricingManager::for($rate)->qty($subTotal)` — `qty` = **cart subtotal** (minor units). Vì `min_quantity` của price break được lưu theo minor units cho `charge_by = cart_total`, đây là cách "per order total".
**[QUIRK]** Không truyền `currency()` / `customerGroups()` ⇒ dùng default currency + default customer group, **không** dùng currency của cart.
**[QUIRK]** Driver này **không** xuất hiện trong dropdown admin (chỉ `ship-by`, `collection`).

### E.4.3 `ShipBy` (`driver = 'ship-by'`) — driver chính

```
name: 'Ship By'
description: 'Offer a set price to ship per order total or per line total.'

resolve(request):
  rate = ...; method = ...; zone = ...; data = method.data; cart = ...
  customerGroups = collect([])
  IF user = cart.user: customerGroups = user.customers.pluck('customerGroups').flatten()
  subTotal = Σ cart.lines.subTotal.value

  // 1. Exclusions
  IF hasExclusions: RETURN null

  // 2. Xác định "tier" (giá trị để so với min_quantity)
  chargeBy = data['charge_by'] ?? 'cart_total'          // default cart_total
  tier = subTotal
  IF chargeBy == 'weight':
      weightUnit = method.weight_unit ?: 'kg'
      tier = Σ over lines: line.purchasable.weight.to("weight.{weightUnit}").convert().getValue() * line.quantity

  // 3. Pricing
  TRY pricing = Pricing::for(rate)
                    .currency(cart.currency)
                    .customerGroups(customerGroups)
                    .qty(tier)
                    .get()
  CATCH MissingCurrencyPriceException: RETURN null

  prices = pricing.priceBreaks
  IF pricing.customerGroupPrices NOT empty: prices = pricing.customerGroupPrices    // ưu tiên group price

  matched = prices.filter(p => tier >= p.min_quantity)
                  .sortByDesc('min_quantity')
                  .first()
            ?: pricing.base
  IF NOT matched: RETURN null

  RETURN ShippingOption{
      name: method.name, description: method.description,
      identifier: rate.getIdentifier(), price: matched.price,
      taxClass: rate.getTaxClass(), taxReference: rate.getTaxReference(),
      option: zone.name, meta: {shipping_zone: zone.name},
  }
```

**Công thức chính xác**:

| `charge_by` | `tier` | Đơn vị `min_quantity` |
|---|---|---|
| `cart_total` (default) | `Σ line.subTotal.value` | minor units của currency |
| `weight` | `Σ convert(line.weight, purchasable.unit → method.weight_unit) × line.quantity` | **raw number** theo `method.weight_unit` (integer, không scale) |

Chọn giá: `price = argmax_{p ∈ P} p.min_quantity` với `P = {p : tier >= p.min_quantity}`, fallback `pricing.base`.

**Quy tắc ưu tiên giá**:
1. Nếu có `customerGroupPrices` (bất kỳ) ⇒ **chỉ** xét tập đó (base price bị bỏ, chỉ dùng làm fallback khi `matched` null).
2. Ngược lại xét `priceBreaks`.
3. Fallback cuối: `pricing.base`.
4. Nếu vẫn null ⇒ `RETURN null` (không có option).

**Migration rescale weight tiers** (`2026_05_18_100000_rescale_weight_based_shipping_min_quantity.php`):
```
weightMethodIds = shipping_methods WHERE data->charge_by = 'weight'
rateIds = shipping_rates WHERE shipping_method_id IN weightMethodIds
UPDATE prices
   SET min_quantity = min_quantity / 100
 WHERE priceable_type = 'shipping_rate'
   AND priceable_id IN rateIds
   AND min_quantity > 1
   AND min_quantity % 100 = 0
```
⇒ Legacy lưu kg×100; migration chuyển về raw kg. **Irreversible** (`down()` rỗng). Guard `% 100 = 0` khiến chạy 2 lần là no-op nhưng **không phân biệt** được breakpoint hợp lệ 100/200 kg.

### E.4.4 `Collection` (`driver = 'collection'`)

```
name: 'Collection'
description: 'Allow customers to pick up their orders in store'

resolve(request):
  // 1. Exclusions (giống trên)
  IF hasExclusions: RETURN null

  RETURN ShippingOption{
      name: method.name, description: method.description,
      identifier: rate.getIdentifier(),
      price: new Price(value: 0, currency: cart.currency, unitQty: 1),
      taxClass: rate.getTaxClass(),
      taxReference: rate.getTaxReference(),
      option: zone.name,
      collect: true,                       // ⚠ CỜ QUAN TRỌNG
      meta: {shipping_zone: zone.name},
  }
```

**`collect: true`** ⇒ `Cart::getEstimatedShipping()` **loại bỏ** option này khi estimate (`filter(fn($o) => !$o->collect)`), nhưng vẫn có trong `ShippingManifest::getOptions()` để khách chọn.

### E.4.5 Bảng so sánh 4 driver

| | FreeShipping | FlatRate | ShipBy | Collection |
|---|---|---|---|---|
| `price` | `0` | `pricing.matched.price` | `matched.price` (tier) | `0` |
| Điều kiện giá | `subTotal' >= minimum_spend` (**bắt buộc cấu hình**) | `pricing.matched != null` | có price break/base | luôn |
| `collect` | false | false | false | **true** |
| `taxReference` | **không set** | có | có | có |
| Dùng `cart.currency` | ✅ | ❌ (default) | ✅ | ✅ |
| Customer group price | ❌ | ❌ | ✅ | ❌ |
| Exclusions check | ✅ | ✅ | ✅ | ✅ |
| Có trong admin dropdown | ❌ | ❌ | ✅ | ✅ |

**Công thức exclusion (dùng chung 4 driver)**:
```
productIds = cart.lines.map(line.purchasable.product_id)
hasExclusions = EXISTS (
    zone.shippingExclusions()  -- pivot exclusion_list_shipping_zone
      .exclusions              -- shipping_exclusions
      WHERE purchasable_type = 'product'
        AND purchasable_id IN productIds
)
```
⇒ Exclusion gắn ở **zone** (không phải method/rate). Nếu zone có exclusion list chứa bất kỳ product nào trong cart ⇒ **toàn bộ** rate của zone đó bị loại.

---

## E.5 (#17) `ShippingManifest` registration, `getOptions()`, `getShippingOption()`

### E.5.1 Đăng ký

`ShippingServiceProvider::boot(ShippingModifiers $shippingModifiers)`:
```php
$shippingModifiers->add(ShippingModifier::class);
```

`ShippingManifest` là singleton core (`ShippingManifestInterface` → `ShippingManifest`). Không có method `register()` riêng cho shipping package — chỉ thêm modifier.

### E.5.2 `getOptions(Cart $cart): Collection`

```
IF this.resolving: RETURN this.options            // guard chống đệ quy
this.resolving = true
TRY  app(Pipeline::class)->send(cart)
         ->through(app(ShippingModifiers::class)->getModifiers()->toArray())
         ->thenReturn()
FINALLY this.resolving = false
RETURN this.options
```

`addOption(ShippingOption $option)` — **dedupe theo `identifier`**:
```
exists = options.first(fn(opt) => opt.getIdentifier() == option.getIdentifier())
IF NOT exists: options.push(option)
RETURN this
```
⇒ Nếu 2 zone cùng method code ⇒ chỉ option **đầu tiên** được thêm (thứ tự = thứ tự zone trong query).

Các method khác: `addOptions(Collection)` (merge, **không** dedupe), `clearOptions()`, `getOptionUsing(Closure)`.

### E.5.3 `getShippingOption(Cart $cart): ?ShippingOption`

```
IF NOT cart.shippingAddress?.shipping_option: RETURN null
RETURN ShippingManifest::getOption(cart, cart.shippingAddress.shipping_option)
```

`getOption(Cart, string $identifier)`:
```
IF getOptionUsing closure set:
    option = closure(cart, identifier)
    IF option: RETURN option
RETURN getOptions(cart).where('identifier', identifier).first()
```

### E.5.4 Cách option được chọn và lưu

```
FE chọn option → Actions\Carts\SetShippingOption::execute(cart, shippingOption)
    cart.shippingAddress.shippingOption = shippingOption
    cart.shippingAddress.update({shipping_option: shippingOption.getIdentifier()})   // = method.code
```
Sau đó `Pipelines\Cart\ApplyShipping`:
```
shippingBreakdown = new ShippingBreakdown
shippingOption = cart.shippingOptionOverride ?: ShippingManifest::getShippingOption(cart)
IF shippingOption:
    shippingBreakdown.items.put(identifier, ShippingBreakdownItem{name, identifier, price})
    IF cart.shippingAddress AND NOT cart.shippingBreakdown:
        cart.shippingAddress.shippingTotal    = Price(price.value, currency, 1)
        cart.shippingAddress.shippingSubTotal = Price(price.value, currency, 1)
cart.shippingBreakdown = shippingBreakdown
```

### E.5.5 Estimate shipping (chưa có địa chỉ)

```php
Cart::getEstimatedShipping(array $params, bool $setOverride = false): ?ShippingOption
    this.shippingEstimateMeta = $params
    option = ShippingManifest::getOptions(this)
                .filter(fn($o) => !$o->collect)          // loại Collection
                .sortBy('price.value')
                .first()                                 // rẻ nhất
    IF setOverride AND option: this.shippingOptionOverride = option
    RETURN option
```
`$params` shape: `['country' => CountryContract, 'state' => ?string, 'postcode' => ?string]`.

---

## E.6 (#18) Discount types cho shipping — `ShippingDiscount`

### E.6.1 Đăng ký

```php
Discounts::addType(ShippingDiscount::class);      // trong service provider boot()
```
`getName()` = `__('lunarpanel.shipping::discounts.shipping_discount.name')` → `'Shipping Price'`.
Implements `LunarPanelDiscountInterface` (admin form schema).

### E.6.2 Cấu trúc `discount.data`

```json
{
  "methods": [
    {
      "shipping_method_id": 3,          // null = catch-all
      "type": "fixed" | "percentage",
      "prices": { "GBP": 0, "USD": 0 }, // minor units, chỉ dùng khi type = fixed
      "percentage": 100                  // chỉ dùng khi type = percentage
    }
  ],
  "min_prices": { "GBP": 5000 }          // core: ngưỡng chi tiêu tối thiểu
}
```

### E.6.3 `apply(Cart $cart)` — thuật toán

```
A1 IF NOT checkDiscountConditions(cart): RETURN cart
       // core: customer scope, coupon, min_prices, max_uses, max_uses_per_user
A2 methods = discount.data.methods ?? []
   IF empty(methods): RETURN cart
A3 IF NOT cart.shippingBreakdown OR cart.shippingBreakdown.items.isEmpty(): RETURN cart

A4 codeRules = {}; catchAllRule = null
   FOR EACH methodRule IN methods:
       methodId = methodRule.shipping_method_id ?? null
       IF methodId:
           method = ShippingMethod::find(methodId)
           IF method: codeRules[method.code] = methodRule
       ELSE: catchAllRule = methodRule

A5 breakdown = cart.shippingBreakdown
   originalTotal = Σ breakdown.items.price.value
   newTotal = 0; discountApplied = false

A6 FOR EACH (identifier, item) IN breakdown.items:
       rule = codeRules[identifier] ?? catchAllRule
       IF NOT rule: newTotal += item.price.value; CONTINUE

       type = rule.type ?? 'fixed'
       IF type == 'percentage':
           pct = (float) (rule.percentage ?? 0)
           discountedPrice = max(0, (int) round(item.price.value * (1 - pct/100)))
       ELSE:
           IF NOT isset(rule.prices[cart.currency.code]):
               newTotal += item.price.value; CONTINUE
           discountedPrice = (int) rule.prices[cart.currency.code]

       breakdown.items.put(identifier, new ShippingBreakdownItem{
           name: item.name, identifier, price: new Price(discountedPrice, cart.currency, 1)
       })
       newTotal += discountedPrice
       discountApplied = true

A7 IF NOT discountApplied: RETURN cart

A8 cart.shippingBreakdown = breakdown
   cart.shippingSubTotal   = new Price(newTotal, cart.currency, 1)

A9 IF NOT cart.discounts: cart.discounts = collect()
   cart.discounts.push(this)

A10 savingAmount = originalTotal - newTotal
    IF savingAmount > 0:
        addDiscountBreakdown(cart, new DiscountBreakdown{
            price: new Price(savingAmount, cart.currency, 1),
            lines: collect(),
            discount: this.discount,
        })

A11 RETURN cart
```

**Business rules**:
- Rule khớp theo **method code** (identifier của `ShippingBreakdownItem`), không theo rate/zone.
- `catch-all` (method_id null) áp dụng cho **mọi** method không có rule riêng.
- `fixed` price là **giá mới** (không phải số tiền giảm). `prices[GBP] = 0` ⇒ free shipping; `= 500` ⇒ ship còn 5.00.
- `percentage` không có sàn tối thiểu ngoài `max(0, ...)`.
- Nếu currency không có trong `prices` ⇒ method đó **không** được discount (giữ giá gốc).
- Discount breakdown chỉ ghi **1 dòng tổng** (`lines: collect()`), không phân bổ theo method.
- **Không** đổi `cart.taxBreakdown` / `cart.total` — việc tính lại do pipeline `CalculateTax`/`Calculate` chạy sau (thứ tự: `ApplyDiscounts` trước `CalculateTax`).
- `checkDiscountConditions` của core đảm bảo: coupon khớp, `min_prices[currency] < Σ line.subTotal`, `max_uses`, `max_uses_per_user`, customer scope.

### E.6.4 Admin form (`lunarPanelSchema`)

```
Repeater 'data.methods' (label: Shipping Methods, addAction: Add Rule), columns(2):
  Select 'shipping_method_id'  → options ShippingMethod::pluck('name','id'), nullable, placeholder "Any shipping method"
  Select 'type'                → fixed | percentage, default fixed, live, required
  TextInput 'percentage'       → numeric 0..100, visible khi type = percentage
  Group 'prices'               → 1 TextInput / currency enabled (label = currency.name, helperText = code),
                                 numeric, min 0, visible khi type = fixed
```

`lunarPanelOnFill($data)`: convert `prices[code]` từ int → decimal (`/ currency.factor`) để hiển thị.
`lunarPanelOnSave($data)`:
- `data.min_prices[code]` decimal → int (`round(x * factor)`)
- `data.methods[i].prices[code]` decimal → int (chỉ khi `type = fixed`)
`lunarPanelRelationManagers()`: `[]`.

---

## E.7 (#19) Admin Filament resources

### E.7.1 `ShippingPlugin`

```php
getId(): 'shipping'
register(Panel $panel):
    IF NOT config('lunar.shipping-tables.enabled'): RETURN
    $panel->navigationGroups([ NavigationGroup::make('shipping')
              ->label(fn() => __('lunarpanel.shipping::plugin.navigation.group')) ])
          ->resources([ShippingMethodResource, ShippingZoneResource, ShippingExclusionListResource])
    FilamentIcon::register([
        'lunar::shipping-rates'           => 'lucide-coins',
        'lunar::shipping-zones'           => 'lucide-globe-2',
        'lunar::shipping-methods'         => 'lucide-truck',
        'lunar::shipping-exclusion-lists' => 'lucide-package-minus',
    ])
boot(Panel): TODO (rỗng)
make(): app(static::class)
```

### E.7.2 `ShippingMethodResource`

| Thuộc tính | Giá trị |
|---|---|
| `$model` | `Models\Contracts\ShippingMethod` (interface → ModelManifest) |
| `$permission` | `'shipping:manage'` |
| `$navigationSort` | 1 |
| `$subNavigationPosition` | `End` |
| Label | `lunarpanel.shipping::shippingmethod.label` / `..._plural` |
| Icon | `FilamentIcon::resolve('lunar::shipping-methods')` |
| Navigation group | `lunarpanel.shipping::plugin.navigation.group` |
| Pages | `index /`, `edit /{record}/edit`, `availability /{record}/availability` |
| Sub-navigation | `EditShippingMethod`, `ManageShippingMethodAvailability` |
| Widgets | `AvailabilityScheduleWidget` |

**Form** (`getMainFormComponents`):
1. `Shout 'product-customer-groups'` — warning nếu `record.customerGroups()->where('enabled', true)->count() == 0`, content = `...pages.availability.customer_groups`
2. `Section` chứa:
   - `name` TextInput required max 255 autofocus
   - Group(2 cột): `code` TextInput required unique(ignoreRecord) + `driver` Select
   - Group: `charge_by` Select (`cart_total` | `weight`) required, `statePath('data')`
   - `getWeightConstraintsFormComponent()`: Group(3 cột) `weight_unit` Select (từ `Converter::getMeasurements()['weight']`), `min_weight` numeric min 0 live required nếu có weight_unit, `max_weight` numeric min 0 required nếu có weight_unit + rule `gt:min_weight`
   - `stock_available` Toggle
   - `description` RichEditor
   - `getAvailabilityScheduleFormComponent()`: Section collapsed/collapsible, `statePath('data.schedule')`, 7 Group (mỗi ngày): Checkbox `enabled` live + TimePicker `from` + TimePicker `to` (disabled nếu !enabled, rule `after:from`)

**Driver Select options**: chỉ `ship-by` (label "Standard") và `collection` (label "Collection"). Default `ship-by`.
> `free-shipping` và `flat-rate` **không thể tạo từ admin**.

**Table columns**: `name`, `code`, `driver` (format qua `...table.driver.options.{state}`).
**Actions**: `EditAction`; bulk `DeleteBulkAction`.
**Create form** (`ListShippingMethod`): name + Group(code, driver, charge_by) + description; `after()` hook: sync **tất cả** customer groups với pivot `{visible: true, enabled: true, starts_at: now()}`.

**`ManageShippingMethodAvailability`** (page `BaseManageRelatedRecords`, relationship `customerGroups`):
- Header widget: `AvailabilityScheduleWidget`
- Relation manager: `RelationGroup('Availability', [CustomerGroupRelationManager::make(['description' => ...])])` — tái dùng relation manager của Product.

**`AvailabilityScheduleWidget`** (`shipping::widgets.availability-schedule`, `$isLazy = false`, `columnSpan = 'full'`):
- `mount()`: `form->fill(['schedule' => record.data['schedule'] ?? []])`
- `form()`: Section schedule, cùng cấu trúc 7 ngày như trên, `statePath('schedule')` lồng trong `statePath('data')`
- `save()`: `state = form.getState()`; `data = record.data->toArray()`; `data['schedule'] = state['schedule']`; `record.data = data; record.save()`; notification success.

### E.7.3 `ShippingZoneResource`

| | |
|---|---|
| Pages | `index`, `edit /{record}/edit`, `rates /{record}/rates`, `exclusions /{record}/exclusions` |
| Record sub-nav | Edit, ManageShippingRates, ManageShippingExclusions |

**Form**:
1. `name` required max 255 autofocus
2. `type` Select required live: `unrestricted` | `countries` | `states` | `postcodes`
3. `country` Select — **dehydrated(false)**, visible khi type NOT IN (countries, unrestricted), options all countries, required, searchable; load/save qua quan hệ `countries()->sync([$id])`
4. `countries` Select multiple — visible khi type = countries, dehydrated(false), required, sync `countries()->sync($state)`
5. `states` Select multiple — visible khi type = states, options `State::where('country_id', $get('country'))`, required, sync `states()->sync($state)`
6. `postcodes` Textarea rows 10 — visible khi type = postcodes, dehydrated(false), helper text, required; hydrate = `postcodes.pluck('postcode')->join("\n")`; save = `syncPostcodes()` + `states()->detach()`
7. `Shout 'unrestricted'` — content `...form.unrestricted.content`, visible khi type = unrestricted

**`syncPostcodes(zone, countryId, postcodes)`**:
```
postcodes = collect(explode("\n", str_replace(' ', '', postcodes))).unique()->filter()
zone.postcodes()->delete()
zone.postcodes()->createMany(postcodes.map(pc => ['postcode' => pc]))
```
> `$countryId` được truyền nhưng **không dùng** ⇒ zone postcode **không** tự gắn country. Nhưng `ShippingZoneResolver` yêu cầu zone postcode phải có country ⇒ **admin phải chọn country ở field `country`** (field này visible khi type = postcodes). **[QUIRK]** `get('zone_country')` không tồn tại trong form ⇒ luôn null.

**Table**: `name`, `type` (format `...table.type.options.{state}`).

**`ManageShippingRates`** (relationship `rates`) — trang phức tạp nhất:

Form:
1. `Shout 'pricing_notice'` — nội dung phụ thuộc `config('lunar.pricing.stored_inclusive_of_tax')`
2. `Select 'shipping_method_id'` required live, relationship `shippingMethod` titleAttribute `name`, columnSpan 2
3. `Group` base prices: 1 TextInput / currency enabled (`base_prices.{currency.id}`), numeric, required nếu currency default; hydrate từ `record.basePrices.first(currency_id).price.decimal`
4. `Repeater 'prices'` (Price Breaks), columns 4:
   - `customer_group_id` Select (nullable = Any)
   - `currency_id` Select required default `Currency::getDefault()->id`
   - `price` TextInput numeric required
   - `min_quantity` TextInput numeric required — **label động**: `min_weight` nếu method charge_by = weight, ngược lại `min_spend`; suffix = weight unit; rule `integer` nếu weight
   - hydrate: `record.priceBreaks.map(p => {customer_group_id, price: p.price.decimal, currency_id, min_quantity: chargeBy=='cart_total' ? p.min_quantity / currency.factor : p.min_quantity})`

Table:
- `BadgeableColumn 'shippingMethod.name'` + suffix badge "Disabled" nếu `!record.enabled`
- `TextColumn 'shippingMethod.id'` format = base price (currency default) formatted hoặc `'-'`
- `TextColumn 'price_breaks_count'` counts('priceBreaks')
- Header action `CreateAction` (slideOver) → tạo `ShippingRate` trong relationship rồi `saveShippingRate($record, $data)`
- Row actions: `EditAction` (slideOver) → `saveShippingRate`, `DeleteAction` (requiresConfirmation), `disable` (color warning, hidden nếu đã disabled), `enable` (color success, hidden nếu đã enabled)

**`saveShippingRate($rate, $data)`**:
```
rate.basePrices()->delete()
enabledCurrencies = Currency::whereEnabled(true)->keyBy('id')
FOR EACH (currencyId, priceValue) IN data.base_prices ?? []:
    IF priceValue null/'' : CONTINUE
    IF NOT enabledCurrencies.get(currencyId): CONTINUE
    rate.prices()->create({
        price: (int) round(priceValue * currency.factor),
        currency_id, customer_group_id: null, min_quantity: 1,
    })

rate.priceBreaks()->delete()
currencies = Currency::all(); chargeBy = getShippingChargeBy(rate.shippingMethod)
tiers = collect(data.prices ?? []).map(p => {
    currency = currencies.first(id == p.currency_id)
    IF chargeBy == 'cart_total': p.min_quantity = (int)(p.min_quantity * currency.factor)
    ELSE:                       p.min_quantity = (int) p.min_quantity
    p.price = (int)(p.price * currency.factor)
    RETURN p
})
rate.prices()->createMany(tiers.toArray())
```
> `basePrices()` và `priceBreaks()` là scope/relation của trait `HasPrices` (core): base = `min_quantity = 1 AND customer_group_id IS NULL`, break = `min_quantity > 1`.
**[BUG]** `prices()->createMany($tiers)` — các tier **không** được set `customer_group_id` mặc định? Thực tế `$tiers` giữ nguyên key `customer_group_id` từ form (có thể null). OK.
**[BUG]** Không validate `shipping_method_id` thuộc zone hiện tại.

**`ManageShippingExclusions`** (relationship `shippingExclusions`, `ManageRelatedRecords`):
- Table columns = `ShippingExclusionListResource::getTableColumns()`
- Header action `AttachAction` (preloadRecordSelect, recordTitleAttribute `name`)
- Row action `DetachAction`
- Form rỗng.

### E.7.4 `ShippingExclusionListResource`

| | |
|---|---|
| Pages | `index`, `edit /{record}/edit` |
| Relation managers | `ShippingExclusionRelationManager` |
| Form | `name` required max 255 autofocus |
| Table | `name`; `exclusions_count` (counts('exclusions')) |

**`ShippingExclusionRelationManager`** (relationship `exclusions`):
- Form: `MorphToSelect 'purchasable'` với 1 type = `Product::modelClass()`, titleAttribute `name`, `getOptionLabelUsing` = `translateAttribute('name')`, `getSearchResultsUsing` = `get_search_builder(Product::modelClass(), $search)` (phụ thuộc helper admin), required, searchable
- Table: `SpatieMediaLibraryImageColumn 'purchasable.thumbnail'` (collection = `config('lunar.media.collection')`, conversion `small`, square), `TextColumn 'purchasable'` (attr('name'), limit 50), `TextColumn 'purchasable.variants.sku'` (listWithLineBreaks, limitList 1, tooltip nếu > limit, cắt 30)
- Actions: Create/Edit/Delete + bulk Delete

### E.7.5 Permission

Migration `2026_02_16_100000_add_can_manage_shipping_permission.php`:
```
TRY guard = LunarPanel::getPanel()->getAuthGuard()  CATCH: RETURN (bỏ qua)
IF NOT Schema::hasTable(config('permission.table_names')['permissions']): RETURN
Permission::firstOrCreate(['name' => 'shipping:manage', 'guard_name' => $guard])
```
Lang: `'permissions.shipping:manage.label' => 'Manage Shipping'`, `'...description' => 'Allow the staff member to manage shipping'`.

---

## E.8 (#20) Observers, events, managers, DTOs

### E.8.1 `OrderObserver`

Đăng ký: `Order::observe(OrderObserver::class)`.

```php
updated(Order $order): void  → updateShippingZone($order)
created(Order $order): void  → updateShippingZone($order)

protected updateShippingZone(Order $order):
    shippingAddress = order.shippingAddress ?: order.cart?.shippingAddress
    IF shippingAddress AND shippingAddress.postcode:
        lookup = new PostcodeLookup(shippingAddress.country, shippingAddress.postcode)
        zones = Shipping::zones()->postcode(lookup)->get()      // ⚠ KHÔNG set country()/state()
        IF zone = zones.first():
            Order::withoutSyncingToSearch(fn() => order.shippingZone()->sync([zone.id]))
            meta = (array) order.meta
            meta['shipping_zone'] = zone.name
            order.meta = meta
            order.saveQuietly()                                  // ⚠ không trigger observer lại

indexing(Order $order): void
    order.addSearchableAttribute('shipping_zone', order.meta?->shipping_zone ?? null)
```

**Quan trọng**:
- Chỉ dùng `postcode()` ⇒ zone `unrestricted` và zone `postcodes` (có country khớp) là ứng viên; zone `countries`/`states` **không** khớp vì `ShippingZoneResolver` chỉ thêm nhánh `countries` khi `country()` được gọi.
- `saveQuietly()` tránh vòng lặp observer.
- `withoutSyncingToSearch` tránh reindex khi chỉ sync pivot.
- `indexing()` là hook của Scout (`Searchable` trait) — thêm `shipping_zone` vào document.

### E.8.2 Events

| Event | Payload | Dispatch ở |
|---|---|---|
| `ShippingOptionResolvedEvent` | `CartContract $cart`, `ShippingRate $shippingRate`, `ShippingOption $shippingOption` | `ShippingOptionResolver::get()` — mỗi option sau dedupe |

Traits: `Dispatchable, InteractsWithSockets, SerializesModels`.

### E.8.3 Managers

**`ShippingManager extends Illuminate\Support\Manager implements ShippingMethodManagerInterface`**

| Method | Chi tiết |
|---|---|
| `createFreeShippingDriver()` | `buildProvider(FreeShipping::class)` |
| `createFlatRateDriver()` | `buildProvider(FlatRate::class)` |
| `createShipByDriver()` | `buildProvider(ShipBy::class)` |
| `createCollectionDriver()` | `buildProvider(Collection::class)` |
| `getSupportedDrivers(): Collection` | `['free-shipping','flat-rate','ship-by','collection']` map sang instance, `merge` với `customCreators` |
| `zones(): ShippingZoneResolver` | `app(ShippingZoneResolver::class)` |
| `shippingRates(?Cart): ShippingRateResolver` | `new ShippingRateResolver($cart)` |
| `shippingOptions(?Cart): ShippingOptionResolver` | `new ShippingOptionResolver($cart)` |
| `buildProvider($p)` | `container->make($p)` |
| `getDefaultDriver()` | `'free-shipping'` |

Binding: `$app->bind(ShippingMethodManagerInterface::class, ShippingManager::class)`.
Facade `Shipping` → accessor `ShippingMethodManagerInterface::class`.
⇒ App mở rộng driver: `Shipping::extend('my-driver', fn() => new MyDriver)`; `driver` column = `'my-driver'` ⇒ `createMyDriverDriver()` (Laravel `Str::studly`) hoặc custom creator.

**`PostcodeManager`** — xem §E.3.4.

### E.8.4 DTOs

| DTO | Fields | Ghi chú |
|---|---|---|
| `PostcodeLookup` | `CountryContract $country`, `string $postcode`; `getParts(): Collection` | Delegate cho `Postcode::country()` |
| `ShippingOptionLookup` | `Collection $shippingRates` | `throw_if` nếu phần tử không phải `ShippingRate` (so sánh class cụ thể) |
| `ShippingOptionRequest` | `ShippingRate $shippingRate`, `CartContract $cart` | Input của `driver->resolve()` |

### E.8.5 Traits

**`ExcludesProducts`** (dùng cho Livewire component của admin — **không có trong package**):
```php
public array $lists = [];
mountExcludesProducts(): void       → lists = shippingMethod.shippingExclusions.pluck('id')
updateExcludedLists(): void         → shippingMethod.shippingExclusions()->sync(lists)
getExclusionListsProperty(): Collection → ShippingExclusionList::all()
```
**[BUG]** `ShippingMethod` **không** có quan hệ `shippingExclusions` (chỉ `ShippingZone` có) ⇒ trait này sẽ throw nếu dùng. Dead code.

### E.8.6 State migration (`database/state/MigrateCutoffToSchedule`)

Đăng ký trong provider qua `registerStateListeners()`:
```php
Event::listen([MigrationsStarted::class], [$state, 'prepare'])
Event::listen([MigrationsEnded::class, NoPendingMigrations::class], [$state, 'run'])
```

`prepare()`:
```
IF NOT cutoffColumnExists(): RETURN
FOR EACH method IN shipping_methods WHERE cutoff NOT NULL (chunk 100):
    data = json_decode(method.data ?? '{}', true) ?? []
    IF NOT empty(data['schedule']): CONTINUE
    to = substr(method.cutoff, 0, 5)                 // "H:i:s" → "H:i"
    schedule = { "1".."7": {enabled: true, from: null, to: to} }
    data['schedule'] = schedule
    UPDATE shipping_methods SET data = json(data), updated_at = now() WHERE id
```
`run()`: rỗng.

⇒ Chạy **trước** khi migration `remove_cutoff` xoá cột, để không mất dữ liệu cutoff.

---

## E.9 (#21) Edge cases

| # | Case | Hành vi thực tế | Hệ quả / khuyến nghị |
|---|---|---|---|
| EC-S1 | Không có zone match | `ShippingRateResolver::get()` trả `collect()` ⇒ `ShippingModifier` không add option ⇒ `ShippingManifest::getOptions()` rỗng ⇒ FE không có lựa chọn ship | Cần UX "không giao được tới địa chỉ này". Không có exception |
| EC-S2 | Cart chưa có postcode **hoặc** country | `get()` return `collect()` ngay (G1) — kể cả zone `unrestricted` cũng không trả | **[BUG nghiệp vụ]** zone `unrestricted` bị chặn oan. Rebuild nên cho `unrestricted` hoạt động không cần địa chỉ |
| EC-S3 | Weight = 0 | `cartWeightKg = 0`. Nếu method có `min_weight > 0` ⇒ reject; nếu `min_weight = 0`/null ⇒ pass. ShipBy `charge_by=weight` ⇒ `tier = 0` ⇒ chỉ match price có `min_quantity <= 0` (thường không có) ⇒ fallback `pricing.base` | Cần định nghĩa rõ: weight 0 có được free ship không |
| EC-S4 | `min_weight`/`max_weight` null cả hai | Reject callback return `false` ⇒ **giữ** rate (không giới hạn) | OK |
| EC-S5 | `min_weight = 0`, `max_weight = null` | `minWeight !== null && cartWeight < 0` = false ⇒ pass | OK |
| EC-S6 | `weight_unit` null | `cartWeightIn('kg')` (fallback `?? 'kg'`) | OK |
| EC-S7 | Free shipping không set `minimum_spend` | `minSpend = null` ⇒ `RETURN null` ⇒ **không bao giờ** hiện | **[BUG]** phải set `minimum_spend = 0` để free ship luôn hiện |
| EC-S8 | Free shipping `minimum_spend` là array thiếu currency | `minSpend = null` ⇒ không hiện | Cần fallback |
| EC-S9 | Free shipping + `use_discount_amount` | `subTotal -= cart.discountTotal.value` ⇒ dễ **tụt** dưới ngưỡng ⇒ mất free ship khi có coupon | Cần quyết định nghiệp vụ |
| EC-S10 | Collection option | `collect: true` ⇒ bị loại khỏi `getEstimatedShipping`; vẫn chọn được | Đúng thiết kế |
| EC-S11 | 2 zone cùng method code | `ShippingOptionResolver` dedupe ⇒ **1 option**; `ShippingManifest::addOption` cũng dedupe ⇒ zone đầu tiên thắng | Giá phụ thuộc thứ tự query zone — không deterministic nếu không `orderBy` |
| EC-S12 | Zone `countries` + có postcode | Zone khớp 2 nhánh ⇒ duplicate trong collection ⇒ rate xử lý 2 lần (bị dedupe ở bước cuối) | Tốn query, nên `distinct()` |
| EC-S13 | Method `enabled = false` | **Không** bị check ⇒ vẫn hiện nếu rate enabled | **[BUG]** cột `shipping_methods.enabled` gần như vô dụng |
| EC-S14 | Pivot customer group `enabled=false, visible=true` | Vẫn pass (điều kiện OR) | Cần phân biệt visible vs enabled |
| EC-S15 | Cart user có nhiều customer → nhiều group | `user.customers.first()?->customerGroups` — **chỉ customer đầu tiên** | **[BUG]** bỏ sót group của customer thứ 2+ |
| EC-S16 | Cart không có user | `[CustomerGroup::getDefault()]` | OK |
| EC-S17 | Không có `CustomerGroup::getDefault()` | `getDefault()` có thể throw/trả null ⇒ `collect([null])` ⇒ `pluck('id')` = `[null]` ⇒ scope không match | Cần seed default group |
| EC-S18 | Product hết hàng + method `stock_available` | Reject rate | `stock` là accessor tính từ inventory |
| EC-S19 | Product không shippable (digital) | Không tính vào `allCartItemsAreInStock`; weight vẫn cộng vào `cartWeightKg` nếu có `weight_value` | **[QUIRK]** nên loại digital khỏi weight |
| EC-S20 | Exclusion list chứa 1 product trong cart | **Toàn bộ** rate của zone bị loại (kể cả method khác) | Thiết kế theo zone — cần cân nhắc |
| EC-S21 | Exclusion `purchasable_type` là variant (không phải product) | Không match (`wherePurchasableType(Product::morphName())`) | Chỉ hỗ trợ exclusion ở cấp Product |
| EC-S22 | Tax on shipping | `ShippingRate::getTaxClass()` = `TaxClass::getDefault()` trừ khi config `shipping_rate_tax_calculation` = `'highest'` hoặc callable | Xem dưới |
| EC-S23 | `shipping_rate_tax_calculation = 'highest'` | Chọn tax class của line có `taxRateAmounts.percentage` **cao nhất** trong cart; nếu cart rỗng ⇒ `null` ⇒ fallback default | Có thể gán thuế ship cao hơn thực tế |
| EC-S24 | `shipping_rate_tax_calculation` là callable | `call_user_func($calculateBy, $cart)` — **phải** trả `TaxClass` (hoặc null). Không validate | |
| EC-S25 | Prices stored inclusive of tax | `ShippingRate` giá đã gồm thuế; `CalculateTax` sẽ tách ra. Admin hiển thị notice tương ứng | |
| EC-S26 | Currency không có price cho rate | ShipBy catch `MissingCurrencyPriceException` ⇒ `null` (không hiện). FlatRate: `pricing.matched` null ⇒ `null`. Collection/FreeShipping: luôn có (`Price(0, cart.currency)`) | |
| EC-S27 | Currency của cart ≠ currency của base price | ShipBy truyền `currency(cart.currency)` ⇒ đúng. FlatRate **không** truyền ⇒ có thể lấy default currency ⇒ giá sai đơn vị | **[BUG]** |
| EC-S28 | `ShippingDiscount` khi cart chưa có `shippingBreakdown` | `RETURN cart` (không áp dụng) | Discount phải chạy **sau** `ApplyShipping` — pipeline đảm bảo |
| EC-S29 | `ShippingDiscount` fixed price > giá gốc | `newTotal` **tăng** ⇒ `savingAmount < 0` ⇒ không ghi breakdown, nhưng `shippingSubTotal` vẫn bị tăng | **[BUG]** nên `min(original, fixed)` |
| EC-S30 | `ShippingDiscount` percentage > 100 | `max(0, ...)` chặn âm | OK |
| EC-S31 | Postcode có space | `ShippingZonePostcode::setPostcodeAttribute` bỏ space; `PostcodeResolver::getParts` cũng bỏ space | OK |
| EC-S32 | Postcode lowercase | `getParts` upper; `setPostcodeAttribute` **không** upper ⇒ nếu admin nhập lowercase, không match | **[BUG]** nên upper khi lưu |
| EC-S33 | Postcode ngắn (< 3 ký tự) | `substr($p, 0, -3)` = `''` ⇒ các part rỗng bị `filter()` loại | OK |
| EC-S34 | Postcode rỗng | `getParts` trả `[]` (sau filter) ⇒ `whereIn('postcode', [])` ⇒ không match zone postcode | `ShippingRateResolver` đã chặn ở G1 |
| EC-S35 | Country không có resolver | `PostcodeManager::country()` throw `NoPostcodeResolverException` | Cần catch ở tầng app |
| EC-S36 | `State::whereName(null)` | Không match ⇒ `state = null` ⇒ nhánh states không chạy | OK |
| EC-S37 | Zone `unrestricted` | Luôn khớp (nhưng xem EC-S2) | |
| EC-S38 | Method bị xoá | `booted deleting` xoá rates + detach groups. `ShippingRate` xoá prices. `ShippingZone` xoá rates/countries/states/postcodes/orders/exclusions | Không cascade tới `order_shipping_zone` của order khác? Có — `orders()->detach()` |
| EC-S39 | `ShippingRate` bị xoá khi đang là `shipping_option` của cart address | `shipping_option` là string code, không FK ⇒ cart giữ code cũ; `getShippingOption()` trả null ⇒ không có ship | Cần fallback UX |
| EC-S40 | Order không có shipping address | `OrderObserver` fallback `order.cart?.shippingAddress`; nếu vẫn null ⇒ không sync zone | OK |
| EC-S41 | Order có postcode nhưng zone chỉ `countries` | Không sync được zone (observer chỉ dùng postcode) | **[BUG]** thiếu country/state |
| EC-S42 | Order update nhiều lần | Observer chạy mỗi lần `updated` ⇒ query zone lặp lại; `saveQuietly()` tránh loop | Tốn performance |
| EC-S43 | `ShippingMethod::getDescription()` khi `name` rỗng | Gọi `$this->driver()` — **method không tồn tại** trên `ShippingRate` ⇒ `BadMethodCallException` | **[BUG]** |
| EC-S44 | `ShippingOptionLookup` với subclass `ShippingRate` | `throw InvalidArgumentException` | **[BUG]** chặn ModelManifest override |
| EC-S45 | `ShippingOptionResolver` không có cart | `get()` trả `collect()` | |
| EC-S46 | `ShippingModifier` gọi `cart.calculate()` bên trong | Guard `resolving` trả options hiện có ⇒ không đệ quy vô hạn | Quan trọng khi rebuild |
| EC-S47 | `shipping_methods.data` là `null` | `AsArrayObject` ⇒ `$data['x'] ?? default` an toàn | |
| EC-S48 | PostgreSQL | Migration `2025_08_18` đổi `data` sang `jsonb` (chỉ pgsql) | `whereJsonContains`/`whereTime` hành vi khác MySQL |
| EC-S49 | Weight tier lưu legacy kg×100 | Migration `2026_05_18` chia 100 với guard `% 100 = 0` | Không phân biệt breakpoint 100/200 kg thật |
| EC-S50 | `shipping-tables.enabled = false` | `boot()` return sớm ⇒ **không** migration, **không** modifier, **không** discount type, **không** observer, **không** morph map | Package "tắt mềm" — nhưng `register()` vẫn bind `PostcodeManager` |

---

# PART F — CROSS-CUTTING

## F.1 (#22) Cách mỗi package tự đăng ký

### F.1.1 Bảng đăng ký

| Việc | Stripe | PayPal | Opayo | Search | Meilisearch | Table Rate Shipping |
|---|---|---|---|---|---|---|
| Service provider (auto-discover) | `StripePaymentsServiceProvider` | `PaypalServiceProvider` | `OpayoServiceProvider` | `SearchServiceProvider` | `MeilisearchServiceProvider` | `ShippingServiceProvider` |
| `mergeConfigFrom` | ✅ `lunar.stripe` | ❌ | ✅ `lunar.opayo` | ✅ `lunar.search` | ❌ | ✅ `lunar.shipping-tables` (trong `register()`) |
| `loadMigrationsFrom` | ✅ (guard `disable_migrations`) | ❌ | ✅ (guard) | ❌ | ❌ | ✅ (guard, **sau** khi check `enabled`) |
| `loadRoutesFrom` | ✅ `routes/webhooks.php` | ✅ `routes/web.php` | ✅ `routes/web.php` | ❌ | ❌ | ❌ (**không có file routes**) |
| `loadViewsFrom` | ✅ namespace `lunar` | ❌ | ✅ namespace `lunar` | ❌ | ❌ | ✅ namespace `shipping` |
| `loadTranslationsFrom` | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ `lunarpanel.shipping` + merge thủ công vào `lunarpanel::auth` |
| `publishes` | config, components | ❌ | config, components, **public (dist)** | ❌ | ❌ | ❌ |
| Blade directive | `@stripeScripts` | ❌ | `@opayoScripts` | ❌ | ❌ | ❌ |
| Livewire component | `stripe.payment` (guard `class_exists`) | ❌ | `opayo.payment` (**không guard**) | ❌ | ❌ | ❌ |
| Singleton/bind | `'lunar:stripe'` → StripeManager; bind 2 interface | `PaypalInterface` → Paypal | `OpayoInterface` → Opayo | `SearchManagerContract` → SearchManager | — | `PostcodeManager`; bind `ShippingMethodManagerInterface` |
| Payment driver | `Payments::extend('stripe')` | `Payments::extend('paypal')` | `Payments::extend('opayo')` | — | — | — |
| Discount type | — | — | — | — | — | `Discounts::addType(ShippingDiscount)` |
| Shipping modifier | — | — | — | — | — | `ShippingModifiers::add(ShippingModifier)` |
| ModelManifest | — | — | — | — | — | `ModelManifest::addDirectory(__DIR__.'/Models')` |
| Morph map | — | — | — | — | — | 6 entry |
| Observer | — | — | — | — | — | `Order::observe(OrderObserver)` |
| `resolveRelationUsing` | `Cart::paymentIntents` | — | — | — | — | `Order::shippingZone`, `CustomerGroup::shippingMethods`, `Product::shippingExclusions` |
| Console command | — | — | — | — | `lunar:meilisearch:setup` (guard `runningInConsole`) | — |
| Filament plugin | — | — | — | — | — | `ShippingPlugin` (app tự đăng ký vào panel) |

### F.1.2 Thứ tự boot quan trọng

**Table Rate Shipping** (`boot()`):
```
1. IF NOT config('lunar.shipping-tables.enabled'): RETURN
2. loadTranslationsFrom + mergeTranslationsForPanel()
3. loadMigrationsFrom (guard)
4. loadViewsFrom
5. ShippingModifiers::add(ShippingModifier)
6. Discounts::addType(ShippingDiscount)
7. Order::observe(OrderObserver)
8. resolveRelationUsing × 3
9. bind ShippingMethodManagerInterface
10. ModelManifest::addDirectory(__DIR__.'/Models')
11. registerStateListeners()
12. Relation::morphMap([...])
```
⇒ `ModelManifest::addDirectory` phải chạy **sau** core `ModelManifest::register()` (core provider `register()`), nên đặt trong `boot()`. Morph map phải đăng ký **trước** khi có query dùng morph type.

**`mergeTranslationsForPanel()`** — đặc thù:
```php
$this->app->booted(function ($app) {
    translator = $app['translator']; locale = $app->getLocale()
    group = 'auth'; namespace = 'lunarpanel'
    originalLines = translator->get("lunarpanel::auth", [], locale) ?: []
    langFilePath = __DIR__."/../resources/lang/{locale}/auth.php"
    IF file_exists(langFilePath):
        langLines = require langFilePath
        mergedLines = collect(array_replace_recursive(originalLines, langLines))
            ->mapWithKeys(fn($line, $key) => ["auth.{$key}" => $line])->toArray()
        translator->addLines(mergedLines, locale, namespace)
})
```
⇒ Chỉ merge group `auth` (chứa `permissions.shipping:manage.*`), **không** merge `shippingmethod`, `shippingzone`, `shippingexclusionlist`, `relationmanagers`, `plugin`, `discounts` — các group đó dùng namespace riêng `lunarpanel.shipping::*`.

### F.1.3 Ngôn ngữ (i18n)

`table-rate-shipping/resources/lang/` có 17 locale: `ar, bg, de, en, es, fa, fr, hr, hu, mn, nl, pl, pt_BR, ro, tr, vi` (mỗi locale 6 file: `auth`, `plugin`, `relationmanagers`, `shippingexclusionlist`, `shippingmethod`, `shippingzone`; `en`+`hr`+`mn` có thêm `discounts`).

Stripe/PayPal/Opayo: **không có** file lang — message hardcode tiếng Anh.

---

## F.2 (#23) Cách mỗi package mở rộng core

### F.2.1 `PaymentManager` (Laravel `Manager`)

```
PaymentManager::extend($name, Closure)     → customCreators[$name]
PaymentManager::driver($name)
  → createDriver($name):
      $type = config("lunar.payments.types.{$name}")     // có thể null
      $driver = $type['driver'] ?? $name
      IF customCreators[$driver]: instance = callCustomCreator($driver)
      ELSEIF method_exists(create{Studly}Driver): instance = create{Studly}Driver()
      IF instance: RETURN instance->setConfig($type ?? [])
      RETURN parent::createDriver($name)                  // fallback
  → getDefaultDriver() = config('lunar.payments.default')
```

**Contract** (`PaymentTypeInterface` + `AbstractPayment`):

| Method | Bắt buộc | Ghi chú |
|---|---|---|
| `cart(Cart): self` | ✅ | `AbstractPayment` set `cart`, reset `order = null` |
| `order(Order): self` | ✅ | set `order`, reset `cart = null` |
| `withData(array): self` | ✅ | `$this->data` |
| `setConfig(array): self` | ✅ | `$this->config` |
| `allowPartialPayment(bool = true): self` | ✅ | `$this->allowPartialPayment` |
| `authorize(): ?PaymentAuthorize` | ✅ | |
| `capture(Transaction, int $amount = 0): PaymentCapture` | ✅ | |
| `refund(Transaction, int $amount, $notes = null): PaymentRefund` | ✅ | |
| `getPaymentChecks(Transaction): PaymentChecks` | optional (default rỗng) | |

`Transaction::paymentChecks()/refund()/capture()` delegate sang `Payments::driver($this->driver)`.

### F.2.2 `ModelManifest`

- `register()` (core boot): discover `core/src/Models/**` extending `BaseModel`, map interface → class qua `guessContractClass()`, bind vào container.
- `addDirectory(string $dir)`: discover thêm — **table-rate-shipping dùng** cho 6 model shipping.
- `add(interface, class)` / `replace(interface, class)`: app override.
- Mọi model có `static modelClass()` trả class đã bind ⇒ package luôn dùng `ShippingRate::modelClass()` (không hardcode class).

**Hệ quả cho rebuild**: mọi tham chiếu model trong package shipping đều qua `modelClass()` **trừ**:
- `ShippingOptionLookup` so sánh `get_class($m) != ShippingRate::class` (**hardcode** — bug).
- `ShippingExclusion::list()` hardcode `ShippingZone::modelClass()` (sai quan hệ).
- `ShippingZoneResolver` hardcode `ShippingZone::query()` (dùng class trực tiếp, không qua manifest) — **[BUG]** app override model sẽ không có tác dụng.
- `TypesenseEngine::deleteByIds()` hardcode `new Product`.

### F.2.3 `ShippingManifest` + `ShippingModifiers`

```
ShippingModifiers (singleton)  ← add/remove/getModifiers
ShippingManifest (singleton, implements ShippingManifestInterface)
  options: Collection<ShippingOption>
  getOptionUsing: ?Closure
  resolving: bool
  addOption / addOptions / clearOptions / getOptionUsing
  getOptions(Cart)  → Pipeline(cart) through modifiers
  getOption(Cart, identifier)
  getShippingOption(Cart)
```

`ShippingOption` (core `DataTypes`) implements `Purchasable`:
```php
__construct(
  string $name, ?string $description, string $identifier,
  Price $price, TaxClass $taxClass,
  ?string $taxReference = null, ?string $option = null,
  bool $collect = false, ?array $meta = null
)
getType() => 'shipping'; isShippable() => false; getUnitQuantity() => 1
getOptions() => collect([$this->option])
```

### F.2.4 Pipelines

| Pipeline | Class | Shipping liên quan |
|---|---|---|
| Cart | `Pipelines\Cart\ApplyShipping` | Đọc `ShippingManifest::getShippingOption(cart)`, build `shippingBreakdown` |
| Cart | `Pipelines\Cart\CalculateShippingSubTotal` | `shippingSubTotal = Σ shippingBreakdown.items.price` |
| Cart | `Pipelines\Cart\ApplyDiscounts` | `ShippingDiscount::apply()` sửa `shippingBreakdown` + `shippingSubTotal` |
| Cart | `Pipelines\Cart\CalculateTax` | Tính tax cho shipping dùng `ShippingOption.taxClass` |
| Order creation | `Pipelines\Orders\CreateShippingLine` | Tạo `order_lines` type `shipping` từ `shippingBreakdown` |
| Stripe | `Pipelines\UpdateOrderFromCharges` | **STUB rỗng** — không nằm trong pipeline nào |

### F.2.5 Events

| Event | Package | Ai lắng nghe (mặc định) |
|---|---|---|
| `Lunar\Events\PaymentAttemptEvent` | core (dispatch bởi 3 payment driver) | Không có listener mặc định — app tự hook để log/notify |
| `Lunar\Stripe\Events\OrphanedPaymentIntentDetected` | stripe | App (để alert/refund thủ công) |
| `Lunar\Stripe\Events\Webhook\CartMissingForIntent` | stripe | Broadcast `PrivateChannel('stripe-webhooks')` |
| `Lunar\Shipping\Events\ShippingOptionResolvedEvent` | shipping | App (analytics, debug) |
| `Laravel Scout` model events (`eloquent.saved` → index) | core Searchable | Scout engine |

### F.2.6 Search: mở rộng indexer

```
1. Tạo class implements Lunar\Search\Interfaces\ScoutIndexerInterface (hoặc extends ScoutIndexer)
2. Đăng ký: config('lunar.search.indexers')[MyModel::class] = MyIndexer::class
3. Model dùng trait Lunar\Base\Traits\Searchable
4. Chọn engine: config('lunar.search.engine_map')[MyModel::class] = 'meilisearch'
5. Thêm facets: config('lunar.search.facets')[MyModel::class] = ['field' => [...]]
6. Thêm model vào config('lunar.search.models') để `lunar:meilisearch:setup` cấu hình
```

### F.2.7 Facade & accessor tổng hợp

| Facade | Accessor | Package |
|---|---|---|
| `Lunar\Stripe\Facades\Stripe` | `'lunar:stripe'` (string) | stripe |
| `Lunar\Paypal\Facades\Paypal` | `PaypalInterface::class` | paypal |
| `Lunar\Opayo\Facades\Opayo` | `OpayoInterface::class` | opayo |
| `Lunar\Search\Facades\Search` | `SearchManagerContract::class` | search |
| `Lunar\Shipping\Facades\Shipping` | `ShippingMethodManagerInterface::class` | shipping |
| `Lunar\Shipping\Facades\Postcode` | `PostcodeManager::class` | shipping |

`Stripe::fake(array $data)`:
```php
$mockClient = new MockClient; $mockClient->next($data);
ApiRequestor::setHttpClient($mockClient);
return $mockClient;
```
`MockClient` route theo URL pattern: `charges/CH_LINK`, `charges/{id}`, `charges`, `payment_intents` + các marker `PI_CAPTURE_LINK`, `PI_CAPTURE`, `PI_FAIL`, `PI_REQUIRES_PAYMENT_METHOD`, `PI_REQUIRES_ACTION`, `PI_FIRST_FAIL_THEN_CAPTURE`, `refunds`, `payment_methods` (`PM_LINK` → `payment_method_link`). Ghi lại `requests[]` để assert payload.

---

## F.3 (#24) Sequence diagrams

### F.3.1 Stripe payment (happy path, policy = automatic)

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

### F.3.2 Stripe webhook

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

### F.3.3 PayPal capture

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

### F.3.4 Opayo 3DS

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

### F.3.5 Shipping option resolution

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

### F.3.6 Search indexing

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

## F.4 (#25) Flowcharts

### F.4.1 Payment method selection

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

### F.4.2 Shipping rate resolution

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

### F.4.3 Webhook processing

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

## F.5 (#26) Edge cases & open questions

### F.5.1 Edge cases xuyên suốt

| # | Case | Package | Hành vi |
|---|---|---|---|
| X1 | `config('lunar.payments.types.stripe')` không khai báo | all payments | `Payments::driver('stripe')` vẫn chạy (customCreator), `config = []`. PayPal/Opayo: `$this->config['authorized']` = null ⇒ `orders.status = null` ⇒ **vi phạm NOT NULL** ⇒ exception |
| X2 | Order đã `placed_at` | all payments | Stripe: `success=false, message='Order already placed'`; PayPal: `'This order has already been placed'`; Opayo: `status=ALREADY_PLACED(10)` |
| X3 | Cart có nhiều order (multiple orders per cart) | all payments | `cart.createOrder()` throw `DisallowMultipleCartOrdersException` ⇒ Stripe bắt & dispatch orphan event; PayPal/Opayo **không bắt** ⇒ bubble |
| X4 | Double-submit form thanh toán | Stripe | Chặn bằng `isActive()` + `processing_at`; PayPal/Opayo: **không** chặn (Opayo có `placed_at` check) |
| X5 | Queue worker không chạy | Stripe | Webhook nhận 200 nhưng order không bao giờ placed (im lặng) |
| X6 | Broadcasting không cấu hình | Stripe | `CartMissingForIntent` dispatch lỗi |
| X7 | Livewire không cài | Stripe | Guard `class_exists(Livewire::class)` ⇒ OK. Opayo: **không guard** ⇒ `Class 'Livewire\Livewire' not found` |
| X8 | Currency 0/3 chữ số thập phân | Stripe | Xử lý đúng (rescale). PayPal/Opayo: **sai** (hardcode ×100 / ÷100) |
| X9 | `currency.code` > 3 ký tự | Opayo | `Str::take(..., 3)` cắt |
| X10 | Country không tồn tại trong bảng `countries` | Stripe | `country_id = null` ⇒ address có thể invalid |
| X11 | Refund vượt amount đã capture | Stripe | Stripe API 400 → `PaymentRefund(success:false)` |
| X12 | Refund `amount = 0` | Stripe | Gửi `amount: 0` → 400 |
| X13 | Refund trên Stripe Dashboard | Stripe | **Không** đồng bộ (không subscribe `charge.refunded`) |
| X14 | Dispute/chargeback | Stripe | **Không** xử lý |
| X15 | Partial capture | Stripe | `transactions.amount` = full charge amount (không phải captured) |
| X16 | `shipping_methods.enabled = false` | shipping | Không ảnh hưởng (không được check) |
| X17 | Cart chưa có địa chỉ | shipping | Không có option nào — kể cả `unrestricted` |
| X18 | Free shipping không set `minimum_spend` | shipping | Không bao giờ hiện |
| X19 | Postcode lowercase khi lưu zone | shipping | Không match |
| X20 | `rtrim` charlist bug | shipping | Parts postcode không như ý định |
| X21 | 2 zone cùng method code | shipping | Zone đầu tiên thắng, giá không deterministic |
| X22 | `ShippingDiscount` fixed > giá gốc | shipping | `shippingSubTotal` tăng |
| X23 | `shipping-tables.enabled = false` | shipping | Toàn bộ tính năng tắt, kể cả migration (bảng có thể không tồn tại) |
| X24 | `scout.driver = 'database'` nhưng dùng `Search::driver('meilisearch')` | search | `MeilisearchEngine` gọi `EngineManager::engine('meilisearch')` — cần Scout meilisearch driver được cấu hình |
| X25 | Meilisearch chưa chạy `lunar:meilisearch:setup` | search | Filter/sort fail hoặc trả rỗng (Meilisearch yêu cầu khai báo filterable trước) |
| X26 | Typesense down | search | `ConnectException`/`ServiceUnavailable` → log + `SearchResults` rỗng, `count = 0` |
| X27 | `Search::model(X)` rồi `driver()` không truyền | search | `engine_map[X] ?? null` → `parent::driver(null)` → `scout.driver` |
| X28 | `extendQuery` callback | search | Return value bị bỏ qua — chỉ mutate được nếu tham số by-ref |
| X29 | Meilisearch facet count | search | `facetDistribution` của query phụ **ghi đè** query chính |
| X30 | `DatabaseEngine` `perPage` | search | Bị bỏ qua (luôn 15) |
| X31 | `DatabaseEngine` cần `get_search_builder` | search | Helper nằm ở package **admin** ⇒ phụ thuộc chéo |
| X32 | Model override qua ModelManifest | shipping | `ShippingOptionLookup`, `ShippingZoneResolver`, `ShippingExclusion::list()` hardcode class ⇒ override không hoạt động |

### F.5.2 Danh sách bug/quirks cần quyết định khi rebuild

| ID | Vị trí | Mô tả | Đề xuất |
|---|---|---|---|
| B01 | `StripePaymentType::refund` | `amount=0` gửi lên Stripe; `success` luôn true; `reference` = PI id | Bỏ key `amount` khi 0; `success = refund.status != 'failed'`; lưu `refund.id` |
| B02 | `StripePaymentType::capture` | Gọi `UpdateOrderFromIntent` với intent cũ; bỏ qua response | Fetch lại intent sau capture |
| B03 | `config('lunar.stripe.actions.store_charges')` | Không được dùng | Inject qua container hoặc bỏ key |
| B04 | `updateShippingAddress` | Không được gọi ở đâu | Gọi trong `syncIntent` hoặc trước `confirmPayment` |
| B05 | `StripePaymentIntent.intent_id` | Không unique | Thêm unique index (kèm `cart_id` nếu multi-intent) |
| B06 | `PaymentForm::$policy` | `config('stripe.policy','capture')` | Sửa thành `lunar.stripe.policy` |
| B07 | `PaymentForm` | Không xử lý `return_url` callback | Thêm handler |
| B08 | `StripeManager::createIntent` | Không update amount khi đã có intent | Gọi `syncIntent` hoặc luôn update |
| B09 | `StripeManager::cancelIntent` | Nuốt mọi exception, không log | Log warning |
| B10 | `ProcessStripeWebhook` | Không `$tries`/`$backoff`; không set `processing_at` | Thêm retry + lock |
| B11 | `WebhookController` | Verify signature 2 lần; typo "Webook" | Verify 1 lần |
| B12 | Webhook | Không subscribe `charge.refunded`, `charge.dispute.*`, `payment_intent.canceled` | Thêm nếu cần đồng bộ refund/dispute |
| B13 | `StoreAddressInformation` | Gộp tên vào `first_name`, `last_name = null` | Tách theo space cuối |
| B14 | `StoreCharges` | `amount` = charge.amount (không phải captured) | Dùng `amount_captured` cho partial |
| B15 | `UpdateOrderFromCharges` | Stub rỗng | Xoá hoặc implement |
| B16 | `Paypal::buildInitialOrder` | `cancel_url` = success route + fingerprint param; `contact_email` không null-check | Sửa `cancel_url`; validate billing address |
| B17 | `PaypalPaymentType::authorize` | Không kiểm tra amount/currency; `placed_at` set kể cả không có capture | Thêm `assertIntentMatchesTotal` tương tự Stripe |
| B18 | `PaypalPaymentType::capture` | No-op | Throw `NotSupportedException` hoặc gọi API |
| B19 | `PaypalPaymentType` | `×100` / `÷100` hardcode | Dùng `Currency.factor` |
| B20 | `PaypalPaymentType` | Không có webhook | Thêm webhook `PAYMENT.CAPTURE.COMPLETED` |
| B21 | `lunar.paypal.policy` | Đọc nhưng không dùng | Xoá hoặc implement deferred |
| B22 | `RefundFailedException` | Không dùng | Dùng hoặc xoá |
| B23 | `Opayo::getAuthPayload` | `browserIP` không được set từ `data['ip']` (chỉ `browserIP`) | Map `ip` → `browserIP` |
| B24 | `OpayoPaymentType::threedsecure` | `$this->cart` null khi gọi qua `order()`; `paymentType` không set; `card_type='unknown'` | Sửa |
| B25 | `OpayoPaymentType::saveCard` | `Carbon::createFromFormat('my', expiryDate)` dễ throw | Validate trước |
| B26 | `OpayoPaymentType::getAuthPayload` | `$billingAddress->line_three` — `order_addresses` không có cột `line_three` | **[BUG]** sẽ undefined property |
| B27 | `OpayoServiceProvider` | `$jsUrl` tính 2 lần; đọc manifest mỗi render | Cache |
| B28 | `OpayoServiceProvider` | Livewire component không guard | Thêm guard |
| B29 | `threed-secure-response.blade` | `$MD`/`$MDX` vs `$md`/`$mdx` | Đổi tên biến |
| B30 | Opayo | `vendorTxCode` random mỗi lần ⇒ không idempotent | Dùng cart fingerprint / order reference |
| B31 | `ShippingExclusion::list()` | `belongsTo(ShippingZone)` — FK sai | `belongsTo(ShippingExclusionList)` |
| B32 | `ShippingRate::getDescription()` | Gọi `$this->driver()` không tồn tại | `$this->shippingMethod->driver()` |
| B33 | `ShippingOptionLookup` | So sánh `get_class() == ShippingRate::class` | Dùng `instanceof Contracts\ShippingRate` |
| B34 | `ShippingZoneResolver` | Hardcode `ShippingZone::query()`; `$this->types` unused; duplicate zone | Dùng `modelClass()`; `distinct()` |
| B35 | `ShippingRateResolver` | Yêu cầu postcode+country cho cả `unrestricted` | Cho phép zone không cần địa chỉ |
| B36 | `ShippingRateResolver` | Chỉ `user.customers.first()` | Flatten tất cả customers |
| B37 | `ShippingMethod.enabled` | Không được check | Check ở resolver |
| B38 | `FreeShipping` | `minimum_spend` null ⇒ không bao giờ hiện | Default 0 |
| B39 | `ShippingDiscount` | Fixed > giá gốc làm tăng `shippingSubTotal` | `min(original, fixed)` |
| B40 | `ShippingDiscount` | Không phân bổ discount theo method vào `discountBreakdown.lines` | Thêm nếu cần báo cáo |
| B41 | `PostcodeResolver::getParts` | `rtrim` charlist range sai | Implement regex đúng ý định |
| B42 | `ShippingZonePostcode` | Không uppercase | Uppercase khi lưu |
| B43 | `ExcludesProducts` trait | Gọi `shippingMethod->shippingExclusions` không tồn tại | Xoá hoặc thêm quan hệ |
| B44 | Factories | `namespace Lunar\Shipping\Factories` nhưng autoload map `Lunar\Shipping\Database\Factories` | Sửa namespace |
| B45 | `ShippingMethod::scopeAvailableAt` | Không dùng; precedence OR sai | Xoá hoặc sửa |
| B46 | `MeilisearchEngine` | Facet distribution ghi đè; `setFacets` dùng tất cả; `highlights` rỗng | Merge counts; dùng per-query facets; map `_formatted` |
| B47 | `AbstractEngine::getSearchQueries` | Return của extender bị bỏ qua | Gán lại `$queries` |
| B48 | `DatabaseEngine` | `perPage` bị bỏ qua; phụ thuộc helper admin | Truyền `perPage`; tách helper |
| B49 | `TypesenseEngine::deleteByIds` | Hardcode `Product` | Dùng `$this->modelType` |
| B50 | `TypesenseEngine` | `'exlude_fields'` typo | `exclude_fields` |
| B51 | `SearchManager::driver` | `$engineMap[$model] ?? $driver` — `$driver` null ở nhánh này | Rõ ràng hoá |
| B52 | `meilisearch` setup | Không set `searchableAttributes`, `rankingRules` | Bổ sung nếu cần |
| B53 | `SearchResults::toArray` | `$this->links` bắt buộc `View` | Cho phép null |
| B54 | `OrderObserver` | Chỉ dùng postcode ⇒ zone `countries`/`states` không sync | Thêm country/state |
| B55 | `ShippingServiceProvider` | `mergeTranslationsForPanel` chỉ merge `auth` | Merge tất cả group nếu cần |

### F.5.3 Open questions (cần stakeholder trả lời trước khi rebuild)

**Stripe**
1. Có cần hỗ trợ **saved cards / off-session payment** không? (hiện không có ⇒ phải thiết kế mới: `stripe_customers`, `stripe_payment_methods`, `setup_future_usage`)
2. Có cần đồng bộ **refund/dispute** từ Stripe Dashboard không? (cần subscribe thêm event + idempotency theo `event.id`)
3. Partial payment / deposit: dùng `allow_partial_payment = true` hay xây flow riêng? Nếu bật, cần định nghĩa trạng thái order khi chỉ thu một phần.
4. `policy = 'manual'` có cần auto-capture theo mốc thời gian (ví dụ sau khi dispatch) không?
5. Có cần lưu `payment_method_id` + `customer_id` để hỗ trợ hoàn tiền sau này không?
6. Multi-currency: có cần bảng tỷ giá riêng hay dùng `exchange_rate` của order?

**PayPal**
7. Có cần webhook (`PAYMENT.CAPTURE.COMPLETED`, `CHECKOUT.ORDER.APPROVED`) để xử lý trường hợp user đóng browser? (hiện tại mất đơn)
8. `cancel_url` nên trỏ về đâu? (hiện tại trỏ về success route + fingerprint)
9. Có cần PayPal Subscription / Reference Transaction không?
10. `lunar.payments.paypal.success_route` nên là config của package hay của app?

**Opayo**
11. Có cần hỗ trợ **Deferred + release** (policy manual) đầy đủ, bao gồm partial release và multiple release?
12. Saved cards (COF): có cần hiển thị danh sách thẻ đã lưu ở checkout? (hiện chỉ lưu, không có UI)
13. Có cần hỗ trợ **PayPal qua Opayo**, **Apple Pay**, hoặc **tokenised wallet** không?
14. 3DS: có cần lưu `dsTransId`/`acsTransId` để đối soát không? (hiện chỉ lưu `auth_code` = acsTransId)
15. Có cần xử lý `statusCode` khác 4026 (ví dụ 2007, 2021) theo bảng mã lỗi Opayo không?

**Search**
16. Engine mục tiêu là Meilisearch hay Typesense (hoặc cả hai)? Điều này quyết định có cần port `vector_query`/`embedding` không.
17. Có cần **instant search** (autocomplete) không? (`InstantSearchContract` là interface rỗng, chưa implement)
18. Có cần **hierarchical facets** không? (`SearchFacet.hierarchy` tồn tại nhưng không engine nào set)
19. Có cần **synonyms / stopwords / typo tolerance** cấu hình qua admin không?
20. Có cần index **Order** với PII (tên, địa chỉ, email)? Cần chính sách GDPR/xoá dữ liệu.
21. Reindex strategy: full reindex theo lịch, hay incremental qua Scout observer? Có cần zero-downtime (alias swap) không?
22. `get_search_builder` đang ở package admin — có nên tách thành core utility?

**Table Rate Shipping**
23. `free-shipping` driver: `minimum_spend` null nên là "luôn free" hay "không bao giờ"? (hiện là không bao giờ)
24. Zone `unrestricted` có nên hoạt động khi cart chưa có địa chỉ? (hiện không)
25. Postcode matching: giữ bug `rtrim` (bug-for-bug) hay implement đúng prefix/wildcard? Có cần hỗ trợ range (`AB1-AB10`) không?
26. Có cần **nhiều shipping option cùng lúc** cho 1 order (split shipment) không? (hiện `shippingBreakdown` hỗ trợ nhiều item nhưng UI chỉ chọn 1)
27. Có cần **cutoff time theo múi giờ** khác nhau theo zone không? (hiện `schedule` theo giờ server)
28. Có cần **blackout dates / holidays** không? (hiện chỉ theo thứ trong tuần)
29. Weight: dùng `weight_value` của variant hay tính cả packaging? Có cần volumetric weight (DIM factor)?
30. Tax on shipping: `'default'`, `'highest'`, hay theo tax class riêng của method? Có cần cột `tax_class_id` trên `shipping_methods`?
31. `ShippingDiscount`: có cần giới hạn theo zone/method cụ thể (hiện chỉ theo method code, catch-all)?
32. Có cần **estimated delivery date** hiển thị cho khách? (không có trong data model)
33. Có cần tích hợp carrier API (label, tracking) không? (ngoài scope package)
34. `shipping_methods.enabled` nên có hiệu lực gì? (hiện vô dụng)
35. Có cần multi-currency price cho **mỗi tier** hay chỉ base price? (hiện cả hai đều theo currency)

**Cross-cutting**
36. Có cần giữ tương thích `ModelManifest` (override model) cho shipping? (hiện 3 chỗ hardcode chặn)
37. Có cần giữ Livewire + Blade components, hay chuyển sang headless API + frontend riêng?
38. Queue: dùng queue driver nào, có cần DLQ/monitoring cho webhook job?
39. Observability: có cần structured logging cho mọi payment attempt (hiện gần như không log)?
40. PCI scope: Stripe/Opayo dùng hosted fields (SAQ A/A-EP). PayPal redirect (SAQ A). Có cần thêm 3DS2 native không?

---

## Phụ lục A — Bản đồ file → trách nhiệm

### Stripe

| File | Trách nhiệm |
|---|---|
| `StripePaymentsServiceProvider.php` | Đăng ký driver, facade, relation, view, route, config, Livewire |
| `StripePaymentType.php` | `authorize/capture/refund/getPaymentChecks` + `assertIntentMatchesTotal` |
| `Managers/StripeManager.php` | Wrapper SDK, intent lifecycle, **currency rescale** |
| `Models/StripePaymentIntent.php` | Row theo dõi intent + `active` scope |
| `Actions/UpdateOrderFromIntent.php` | Transaction duy nhất đổi `orders.status`/`placed_at` từ intent |
| `Actions/StoreCharges.php` | Map Charge → `transactions` |
| `Actions/StoreAddressInformation.php` | Map Stripe address → `order_addresses` |
| `Actions/ConstructWebhookEvent.php` | Verify signature (interface) |
| `Actions/ProcessEventParameters.php` | Event → `{intentId, orderId}` (interface) |
| `Http/Middleware/StripeWebhookMiddleware.php` | Verify + whitelist 2 event |
| `Http/Controllers/WebhookController.php` | Verify + dedupe + dispatch job |
| `Jobs/ProcessStripeWebhook.php` | Resolve cart/order → `authorize()` |
| `Components/PaymentForm.php` | Livewire wrapper cho Payment Element |
| `Enums/CancellationReason.php` | Lý do huỷ intent |
| `Events/OrphanedPaymentIntentDetected.php` | Cảnh báo tiền đã thu nhưng không tạo được order |
| `Events/Webhook/CartMissingForIntent.php` | Broadcast khi không tìm được cart |
| `DataTransferObjects/{EventParameters,OrderIntent}.php` | DTO |
| `Pipelines/UpdateOrderFromCharges.php` | **Dead code** |
| `MockClient.php` | Test double |

### PayPal

| File | Trách nhiệm |
|---|---|
| `PaypalServiceProvider.php` | Driver + singleton + route |
| `Paypal.php` | HTTP wrapper (token, order, capture, refund, buildInitialOrder) |
| `PaypalPaymentType.php` | `authorize/refund` (capture no-op) |
| `Http/Controllers/GetPaypalOrderController.php` | `POST /api/paypal/order` → build order |
| `Facades/Paypal.php` | Facade |
| `Exceptions/RefundFailedException.php` | **Không dùng** |

### Opayo

| File | Trách nhiệm |
|---|---|
| `OpayoServiceProvider.php` | Driver + singleton + config + routes + migration + Blade directive + views + Livewire |
| `Opayo.php` | HTTP client, merchant key, getTransaction (retry), build auth payload |
| `OpayoPaymentType.php` | `authorize/threedsecure/capture/refund/getPaymentChecks/saveCard` |
| `Components/PaymentForm.php` | Livewire: tokenise → process → 3DS challenge |
| `Models/OpayoToken.php` | Saved card (COF) |
| `Concerns/HasOpayoTokens.php` | Trait cho User |
| `DataTransferObjects/AuthPayloadParameters.php` | 37 field payload |
| `Responses/PaymentAuthorize.php` | DTO mở rộng có `status` + 3DS field |
| `Responses/ThreeDSecureResponse.php` | DTO cho bước 3DS |
| `Facades/Opayo.php` | Facade + 5 status constant |

### Search / Meilisearch

| File | Trách nhiệm |
|---|---|
| `SearchServiceProvider.php` | Singleton + merge config |
| `SearchManager.php` | Manager 3 driver + `model()` + `engine_map` |
| `Engines/AbstractEngine.php` | Builder API + `getSearchQueries` + `sortByIsValid` |
| `Engines/DatabaseEngine.php` | Fallback qua `get_search_builder` |
| `Engines/MeilisearchEngine.php` | `multiSearch` + facet merge + filter DSL |
| `Engines/TypesenseEngine.php` | `multiSearch` + facet_counts + vector query + deleteByIds |
| `Data/*.php` | 6 DTO (spatie/laravel-data) |
| `Contracts/*.php` | 2 marker interface |
| `helpers.php` | `data_path()` |
| `meilisearch/src/Console/MeilisearchSetup.php` | Set filterable/sortable |

### Table Rate Shipping

| File | Trách nhiệm |
|---|---|
| `ShippingServiceProvider.php` | Toàn bộ đăng ký (xem F.1.2) |
| `ShippingModifier.php` | Cầu nối resolver → `ShippingManifest` |
| `ShippingPlugin.php` | Filament plugin (3 resource + icon + nav group) |
| `Managers/ShippingManager.php` | 4 driver + 3 resolver factory |
| `Managers/PostcodeManager.php` | Resolver registry (reverse order) |
| `Resolvers/ShippingZoneResolver.php` | Zone matching (country/state/postcode/unrestricted) |
| `Resolvers/ShippingRateResolver.php` | Rate filtering (enabled/group/schedule/stock/weight) |
| `Resolvers/ShippingOptionResolver.php` | Option build + dedupe + event |
| `Resolvers/PostcodeResolver.php` | Postcode → parts (có bug rtrim) |
| `Drivers/ShippingMethods/*.php` | 4 loại method + công thức giá |
| `Models/*.php` + `Models/Contracts/*.php` | 6 model + 6 contract |
| `DiscountTypes/ShippingDiscount.php` | Discount theo method code |
| `Observers/OrderObserver.php` | Sync zone vào order + searchable attribute |
| `Events/ShippingOptionResolvedEvent.php` | Event per option |
| `DataTransferObjects/*.php` | 3 DTO |
| `Exceptions/NoPostcodeResolverException.php` | Country không có resolver |
| `Traits/ExcludesProducts.php` | **Dead/broken** |
| `Filament/**` | 3 resource + 8 page + 1 widget + 1 relation manager |
| `database/state/MigrateCutoffToSchedule.php` | Migrate `cutoff` → `data.schedule` |
| `database/migrations/**` | 16 migration (xem E.2.1) |

---

## Phụ lục B — Checklist rebuild theo thứ tự

| Bước | Việc | Phụ thuộc |
|---|---|---|
| 1 | Port `PaymentTypeInterface` + `AbstractPayment` + 5 DTO (`PaymentAuthorize/Capture/Refund/Check/Checks`) | core |
| 2 | Port `PaymentManager` với `extend()` + `types` config + `setConfig` | 1 |
| 3 | Port `Transaction` model (type: capture/intent/refund, parent, captured_at, meta) | core |
| 4 | Port Stripe: `StripeManager` (currency rescale trước!), `StripePaymentIntent`, `authorize`, `UpdateOrderFromIntent`, `StoreCharges` | 1-3 |
| 5 | Port Stripe webhook: middleware → controller → job (idempotency bằng `processing_at`) | 4 |
| 6 | Port Stripe component (hoặc thay bằng FE riêng) | 4 |
| 7 | Port PayPal (đơn giản nhất: 1 HTTP wrapper + 1 driver + 1 route) | 1-3 |
| 8 | Port Opayo: `Opayo` client → `authorize` → `threedsecure` → token/COF → component/JS/iframe | 1-3 |
| 9 | Port `ShippingManifest` + `ShippingModifiers` + `ShippingOption` + `ApplyShipping` pipeline | core |
| 10 | Port shipping data model (10 bảng + 3 pivot + morph map + `ModelManifest::addDirectory`) | core |
| 11 | Port `PostcodeManager` + `PostcodeResolver` (quyết định bug-for-bug hay fix) | 10 |
| 12 | Port `ShippingZoneResolver` → `ShippingRateResolver` → `ShippingOptionResolver` → `ShippingModifier` | 9-11 |
| 13 | Port 4 driver (`FreeShipping`, `FlatRate`, `ShipBy`, `Collection`) + công thức giá | 12 |
| 14 | Port `ShippingDiscount` + `Discounts::addType` | 12 |
| 15 | Port `OrderObserver` + `ShippingOptionResolvedEvent` + `MigrateCutoffToSchedule` | 10 |
| 16 | Port Filament admin (hoặc admin UI tương đương) | 10-14 |
| 17 | Port `Searchable` trait + `ScoutIndexer` + 6 indexer + `lunar.search.*` config | core |
| 18 | Port `SearchManager` + 3 engine + 6 DTO | 17 |
| 19 | Port `lunar:meilisearch:setup` (hoặc setup script tương đương) | 18 |
| 20 | Port Facades + Blade directive + publish tags | all |
