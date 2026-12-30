# Bộ đặc tả nghiệp vụ Lunar PHP (BA Spec Pack)

> Mục đích: đủ để một coding agent/team xây dựng lại toàn bộ business logic của Lunar bằng ngôn ngữ khác **mà không cần đọc mã PHP gốc**.

---

## 1. Bộ tài liệu gồm những gì

| File | Nội dung | Dòng | Sơ đồ |
|---|---|---:|---:|
| `00-overview.md` | Kiến trúc, service lõi, money model, data model 60 bảng, NFR, glossary | 537 | 2 |
| `01-core-framework.md` | Service provider, manifest, pipeline, cast, trait, event, observer, job, command, exception, helper, config, addon, telemetry | 6.065 | 11 |
| `02-catalog.md` | Product, variant, type, attribute, collection, brand, option, association, media, URL, tag, channel, language, search | 3.104 | 11 |
| `03-pricing-discount-tax.md` | Price, PricingManager, Discount, AmountOff, BuyXGetY, TaxZone/Rate, Currency | 4.223 | 12 |
| `04-cart-checkout.md` | Cart, CartLine, CartAddress, CartSessionManager, cart pipelines/actions, validation, shipping option | 2.963 | 14 |
| `05-order-payment.md` | Order, OrderLine, OrderAddress, Transaction, order creation pipeline, payment driver, status, reference | 2.789 | 11 |
| `06-customer-auth.md` | Customer, CustomerGroup, User, Address, auth, policy, staff | 2.759 | 12 |
| `07-admin-filament.md` | Filament resources, pages, widgets, forms, tables, actions, Livewire | 4.583 | 10 |
| `08-extension-packages.md` | Stripe, PayPal, Opayo, Search/Meilisearch, TableRateShipping | 4.252 | 9 |
| `09-rebuild-guide.md` | **Hướng dẫn rebuild**: scope, kiến trúc đích, 6 phase, ánh xạ, 40 defect, test strategy | 680 | — |
| `task-list.md` | **137 task chi tiết** cho coding agent: ID, spec, deliverable, done-when, depends, effort, milestone | 419 | — |
| `diagrams-index.md` | **Danh mục 92 sơ đồ**: ID, loại, vị trí, mô tả, tra cứu theo tình huống | 277 | — |
| `flowcharts-only.md` | **29 flowchart duy nhất**: nội dung đầy đủ, link nguồn, tra cứu theo câu hỏi | 1.284 | 29 |
| `sequences-only.md` | **55 sequence diagram duy nhất**: nội dung đầy đủ, link nguồn, tra cứu theo câu hỏi | 2.904 | 55 |
| `states-only.md` | **4 state diagram duy nhất**: vòng đời discount/cart/order/transaction + quy tắc | 300 | 4 |
| `db_schema.json` | Schema máy đọc: 60 bảng, 551 cột, PK | — | — |
| `CONTEXT.md` | Context chia sẻ cho agent phân tích | 194 | — |

**Tổng:** ~37.400 dòng tài liệu, 92 sơ đồ Mermaid (+ 3 file trích xuất: 29 flowchart, 55 sequence, 4 state) + 137 task.

---

## 2. Cách dùng

### 2.1 Cho coding agent

1. Đọc `09-rebuild-guide.md` trước — quyết định scope và thứ tự.
2. Đọc `00-overview.md` — hiểu kiến trúc, money model, service lõi.
3. Đọc domain tương ứng khi implement từng phase.
4. Dùng `db_schema.json` để sinh migration/entity.
5. Đối chiếu `Defect register` (§7 của 09) trước khi code từng flow.

### 2.2 Cho human review

- `00-overview.md` §10 — các quyết định cần stakeholder.
- `09-rebuild-guide.md` §1 (Scope) — tính năng nào bỏ.
- Mỗi domain có mục `Open Questions` / `Defect register` riêng.

---

## 3. Coverage matrix

| Domain | Classes | Use cases | Business rules | State machines | Data model | Sequence | Flowchart | Edge cases | Events |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Core framework | 324 | 25 | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| Catalog | 80+ | 20 | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| Pricing/Discount/Tax | 40+ | 18 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cart/Checkout | 40+ | 16 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Order/Payment | 30+ | 15 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Customer/Auth | 25+ | 12 | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| Admin Filament | 286 | 20 | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| Extension packages | 100+ | 18 | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 4. Phát hiện quan trọng nhất

### 4.1 Lunar là package, không phải ứng dụng

- **Không có storefront** — phải tự xây.
- **Không có REST/GraphQL API** — phải tự định nghĩa contract (gợi ý ở `09-rebuild-guide.md` §5).
- **Không có subscription, fulfillment, refund workflow, loyalty, CMS, email template, reporting, webhook outbound** — phải tự xây nếu cần.

### 4.2 Money là integer minor units

Mọi cột tiền là `int` (cents). `DataTypes\Price` bọc `value` + `Currency` + `unitQuantity`. `Currency.factor = 10^decimal_places`. **Không dùng float.**

### 4.3 Pipeline là trái tim của business logic

- **Cart**: `CalculateLines → ApplyShipping → CalculateShippingSubTotal → ApplyDiscounts → CalculateTax → Calculate`
- **Order**: `FillOrderFromCart → CreateOrderLines → CreateOrderAddresses → CreateShippingLine → CleanUpOrderLines → MapDiscountBreakdown`

Thứ tự **bắt buộc** — đổi thứ tự sẽ sai tiền.

### 4.4 Model Manifest là extension point số 1

Mỗi model có interface + `ModelManifest` cho phép thay class. Khi rebuild, đây là cách thay model mà không sửa core.

### 4.5 Các defect quan trọng (chi tiết ở `09-rebuild-guide.md` §7)

| # | Defect | Ảnh hưởng |
|---|---|---|
| 1 | `CalculateLines` truncate thay vì round | Mất tiền lẻ |
| 2 | `DiscountManager` dùng `Channel::getDefault()` thay vì `cart.channel_id` | Discount sai channel |
| 3 | `UpdateCartLine` không check ownership | Bảo mật |
| 4 | `Fingerprint` không có separator/HMAC | Collision |
| 5 | Concurrent order creation không lock | Double order |
| 6 | `OfflinePayment` không tạo transaction | Không audit |
| 7 | `placed_at` bị đẩy lùi khi authorize lại | Mất thời điểm |
| 8 | `CleanUpOrderLines` xoá cứng | Mất audit |
| 9 | `transactions.amount` int unsigned | Tràn ~42.9M USD |
| 10 | `Order` mass-assignable hoàn toàn | Bảo mật |

### 4.6 Bản chất "đơn giản" của Lunar

Lunar đơn giản vì **ít code** (49,4k LOC) và **theo convention Laravel** — nhưng đơn giản đó đến từ việc **delegate cho Laravel** (auth, ORM, migration, queue, cache, session, validation). Khi rebuild sang ngôn ngữ khác, bạn phải tự cung cấp tất cả những thứ Laravel làm sẵn.

---

## 5. Thứ tự đọc đề xuất

```
09-rebuild-guide.md   ← scope + kiến trúc + 6 phase
        ↓
00-overview.md        ← kiến trúc + money model + data model
        ↓
db_schema.json        ← sinh migration
        ↓
01-core-framework.md  ← Phase 0
02-catalog.md         ← Phase 1
03-pricing-discount-tax.md ← Phase 2
04-cart-checkout.md   ← Phase 3
05-order-payment.md   ← Phase 4
06-customer-auth.md   ← Phase 0-3
07-admin-filament.md  ← Phase 5
08-extension-packages.md ← Phase 6
```

---

## 6. Thống kê nguồn

| Chỉ số | Giá trị |
|---|---|
| Phiên bản | Lunar 1.x (nhánh `1.x`) |
| Ngôn ngữ | PHP 8.3+ |
| Framework | Laravel 12/13 |
| LOC src (8 package) | ~49.400 |
| Số bảng DB | 60 |
| Số cột DB | 551 |
| Số migration | 144 (core 119 + admin 6 + shipping 17 + stripe 1 + opayo 1) |
| Số test | 317 file Pest |
| Admin | Filament v4.1 (21 resource, 82 page, 20 relation manager, 11 widget) |
| Search | Scout + Meilisearch |
| Media | Spatie medialibrary |
| Audit | Spatie activitylog |
