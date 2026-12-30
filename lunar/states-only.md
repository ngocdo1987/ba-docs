# 4 State diagram — Lunar PHP

> Bộ sưu tập **chỉ các state diagram** (máy trạng thái) trích từ bộ đặc tả BA Lunar, để tra cứu nhanh vòng đời của các entity có trạng thái.
>
> Mỗi diagram giữ nguyên nội dung gốc, kèm link về vị trí nguồn.

---

## Tổng hợp

| ID | State machine | Entity | File nguồn |
|---|---|---|---|
| **ST-01** | Discount status | `discounts` (computed) | `03-pricing-discount-tax.md` |
| **ST-02** | Cart lifecycle | `carts` | `04-cart-checkout.md` |
| **ST-03** | Order status | `orders.status` | `05-order-payment.md` |
| **ST-04** | Transaction type | `transactions.type` | `05-order-payment.md` |

> Đây là 4/92 sơ đồ của bộ đặc tả. 55 sequence xem `sequences-only.md`; 29 flowchart xem `flowcharts-only.md`; toàn bộ xem `diagrams-index.md`.

---

## ST-01 — Discount status

**Nguồn:** [`03-pricing-discount-tax.md:3744`](03-pricing-discount-tax.md#20-state-diagram--discount-status) · **Heading:** `## 20. State diagram — Discount status`

**Trả lời câu hỏi:** Discount chuyển giữa các trạng thái `pending` / `scheduled` / `active` / `expired` thế nào? Status là **computed**, không lưu DB — tính từ `starts_at` và `ends_at`.

**Quy tắc tính status (theo thứ tự ưu tiên):**

```
if ends_at <= now                       → expired
else if starts_at > now                 → scheduled
else if starts_at <= now && !ends_at    → active
else                                    → pending
```

**Lưu ý:**
- `starts_at = null` → không bao giờ `active`; `scopeActive()` yêu cầu `starts_at not null`.
- `expired` có ưu tiên cao nhất.
- Có thể "hồi sinh" discount đã expired bằng cách đổi `ends_at` sang tương lai.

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

---

## ST-02 — Cart lifecycle

**Nguồn:** [`04-cart-checkout.md:2536`](04-cart-checkout.md#19-state-diagram--cart-lifecycle) · **Heading:** `## 19. State diagram — Cart lifecycle`

**Trả lời câu hỏi:** Cart đi qua những trạng thái nào từ lúc tạo đến lúc bị prune? Khi nào cart được coi là "đã đặt hàng"?

**Các trạng thái:**
- `Empty` — cart mới, chưa có line
- `Active` — có line, chưa có địa chỉ
- `Addressed` — có shipping + billing address
- `Shippable` — có shipping option
- `Calculated` — đã tính tiền
- `DraftOrdered` — đã tạo draft order (`placed_at = null`)
- `Placed` — đã thanh toán (`placed_at != null`)
- `Merged` — đã bị merge vào cart khác (`merged_id != null`)
- `Forgotten` — soft delete (`deleted_at != null`)

**Lưu ý:**
- Cart `Placed` **không bị prune** vì có order.
- `CartSession::current()` sẽ tạo cart mới nếu cart hiện tại đã `hasCompletedOrders()` và `!allow_multiple_orders_per_cart`.
- Draft order có thể bị `createOrder()` ghi đè (retry) — discount không tính lại.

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

## ST-03 — Order status

**Nguồn:** [`05-order-payment.md:2507`](05-order-payment.md#201-order-status) · **Heading:** `### 20.1 Order status`

**Trả lời câu hỏi:** Order chuyển giữa các status nào? Ai được đổi? Có enforce transition không?

**Các status mặc định** (từ `config('lunar.orders.statuses')`):
- `awaiting-payment` — draft status, `placed_at = null`
- `payment-offline` — offline payment authorized
- `payment-received` — tiền đã về
- `dispatched` — đã gửi hàng

**Lưu ý quan trọng:**
- **Không có transition whitelist** — mọi status → mọi status đều hợp lệ. Đây là defect #30 trong `09-rebuild-guide.md`.
- `awaiting-payment` là `draft_status`; `placed_at` chỉ được set khi payment authorize.
- `payment-offline` **không tạo transaction** — đây là defect #21.
- `dispatched` là trạng thái cuối trong config mặc định, nhưng không bị enforce.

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

---

## ST-04 — Transaction type

**Nguồn:** [`05-order-payment.md:2546`](05-order-payment.md#202-transaction-type) · **Heading:** `### 20.2 Transaction type`

**Trả lời câu hỏi:** Transaction có những loại nào? Quan hệ cha-con giữa chúng ra sao?

**Các loại:**
- `intent` — authorize nhưng chưa capture (Stripe `requires_capture`, PayPal, Opayo)
- `capture` — đã capture tiền
- `refund` — hoàn tiền (tạo transaction **mới**, không sửa transaction cũ)

**Quan hệ:**
- `refund` trỏ `parent_transaction_id` → `capture.id`
- `capture` trỏ `parent_transaction_id` → `intent.id` (nếu driver set)
- `intent` thường `parent_transaction_id = null`

**Lưu ý:**
- Refund **không sửa** transaction gốc — luôn tạo transaction mới type `refund`.
- `intent → refund` không hợp lệ nghiệp vụ nhưng **không bị chặn**.
- `OfflinePayment` **không tạo transaction nào** — đây là defect #21.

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

---

## Cách dùng

| Bạn muốn biết | Xem |
|---|---|
| Discount khi nào active/expired | ST-01 |
| Cart đi qua những trạng thái nào | ST-02 |
| Khi nào cart được coi là đã đặt hàng | ST-02 |
| Order có những status nào | ST-03 |
| Ai được đổi order status | ST-03 |
| Transaction có những loại nào | ST-04 |
| Refund tạo transaction mới hay sửa cũ | ST-04 |

## Render

Mermaid render được trên GitHub/GitLab, VS Code (extension Mermaid), Obsidian, [mermaid.live](https://mermaid.live), hoặc `mmdc -i states-only.md -o out.svg`.
