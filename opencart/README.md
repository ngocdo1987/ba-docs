# Bộ đặc tả nghiệp vụ OpenCart 5.0.0.0 Alpha (BA Spec Pack)

> Mục đích: đủ để một coding agent/team xây dựng lại toàn bộ business logic của OpenCart bằng ngôn ngữ khác **mà không cần đọc mã PHP gốc**.

---

## 1. Bộ tài liệu gồm những gì

| File | Nội dung | Dòng | Sơ đồ |
|---|---|---:|---:|
| `00-overview.md` | Kiến trúc, vòng đời request, service lõi, data model 159 bảng, NFR, glossary | 607 | 3 |
| `01-catalog.md` | Catalog storefront: product, category, search, manufacturer, review, CMS, SEO, layout | 2.452 | 5 |
| `02-customer.md` | Customer & account: đăng ký, đăng nhập, địa chỉ, wishlist, order history, download, return, GDPR, 2FA | 2.753 | 9 |
| `03-cart-checkout.md` | Cart & checkout: giỏ hàng, coupon, shipping/payment method, confirm, đặt hàng | 2.548 | 7 |
| `04-order-payment-shipping.md` | Order lifecycle, payment, shipping, tax, totals, subscription, email | 2.661 | 10 |
| `05-admin-catalog-sales.md` | Admin: product/category CRUD, order management, customer management, marketing | 3.030 | 9 |
| `05b-admin-cms-mail.md` | Admin CMS (article/topic/comment/antispam/tag) + toàn bộ email admin | 2.171 | 8 |
| `06-admin-settings-design.md` | Admin: settings, localisation, users/permissions, design/layout, reports, maintenance | 3.247 | 11 |
| `07-extension-framework.md` | Extension, event, OCMOD, marketplace, installer, cache/session/template/mail/image | 4.606 | 9 |
| `08-rebuild-guide.md` | **Hướng dẫn rebuild**: scope, kiến trúc đích, phases, ánh xạ, defect register, test strategy | 638 | — |
| `diagrams-index.md` | **Danh mục 70 sơ đồ**: ID, loại, vị trí, mô tả, tra cứu theo tình huống | 300 | — |
| `db_schema.json` | Schema máy đọc được: 159 bảng, 930 cột, primary key, index | — | — |
| `CONTEXT.md` | Context chia sẻ cho các agent phân tích | 49 | — |

**Tổng:** ~25.300 dòng tài liệu, 70 sơ đồ Mermaid (đã index trong `diagrams-index.md`).

---

## 2. Cách dùng

### 2.1 Cho coding agent

1. Đọc `08-rebuild-guide.md` trước — quyết định scope và thứ tự.
2. Đọc `00-overview.md` — hiểu kiến trúc và service lõi.
3. Đọc domain tương ứng khi implement từng phase.
4. Dùng `db_schema.json` để sinh migration/entity.
5. Đối chiếu `Defect register` (§7 của 08) trước khi code từng flow.

### 2.2 Cho human review

- `00-overview.md` §10 (Open Questions) — các quyết định cần stakeholder.
- `08-rebuild-guide.md` §1 (Scope) — tính năng nào bỏ.
- Mỗi domain có mục `Open Questions` / `Defect register` riêng.

---

## 3. Coverage matrix

| Domain | Routes | Use cases | Business rules | State machines | Data model | Sequence | Flowchart | Edge cases | Events |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Catalog | 26 | 12 | ✅ | — | ✅ | ✅ | — | ✅ | ✅ |
| Customer | 45 | 16 | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ |
| Cart/Checkout | 20+ | 12 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Order/Payment | 30+ | 15 | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ |
| Admin catalog/sales | 100+ | 20 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Admin CMS/mail | 11 | 8 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Admin settings/design | 80+ | 18 | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| Extension/framework | 60+ | 25 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 4. Phát hiện quan trọng nhất

### 4.1 Bản Alpha không phải hệ thống hoàn chỉnh

Commit `61f7249729` đã **xoá** rewards, marketing, affiliate. Nhiều chỗ còn tham chiếu bảng/model không tồn tại:

- `customer_reward`, `product_reward`, `product_special` — **không có trong schema**
- `catalog/model/account/reward.php` — **không tồn tại**
- `order_product.reward` — code insert nhưng **cột không tồn tại** → **không tạo được đơn** trên MySQL strict
- `catalog/controller/account/account.php` — **không tồn tại** (dashboard 404)
- `catalog/controller/common/{header,footer,column_left,column_right,content_top,content_bottom}.php` — **không tồn tại** → storefront product page không render được
- `catalog/controller/api/order.php` — **không tồn tại** → admin không tạo/sửa đơn
- OCMOD — chỉ còn language file, không có controller/model
- **8 file `catalog/controller/catalog/*.php` khai báo namespace `...\Controller\Product`** → autoloader tìm sai đường dẫn → product/category/search/review/compare/related/manufacturer/special đều không load được
- `admin/controller/task/catalog/Information.php` viết hoa `I` → autoloader snake_case fail trên Linux
- `admin/controller/task/system/notification.php` thiếu `Task` trong namespace

### 4.2 Storefront đang migrate dở — kiến trúc "static data + web component"

Luồng dữ liệu thực tế của bản 5.x:

```
Admin save product
  → event/product.php enqueue task (bảng `task`)
  → task/catalog/product.info ghi shop/<host>/data/product/product-<id>.json
  → storefront JS (assets/framework) fetch JSON tĩnh
  → .htaccess cố phục vụ HTML tĩnh từ catalog/view/html/<host>/<lang>/
```

Nhưng:

- **Không có** task sinh HTML — chỉ có rule rewrite trong `.htaccess`
- **Không có** `catalog/controller/common/{header,footer,column_left,...}` → PHP render fail
- `assets/framework/library/config.js` còn **hardcode test data**
- 70 template `.html` (web component) + 16 `.twig` (mail); admin vẫn Twig

→ **Chọn một hướng khi rebuild** (SSR truyền thống hoặc SPA + REST API), đừng giữ cả hai.

### 4.3 Kiến trúc event → task → JSON (đặc trưng 5.x)

Đây là pattern quan trọng nhất của 5.x, khác hoàn toàn 4.x:

| Thành phần | Vai trò |
|---|---|
| `admin/controller/event/*` (32 file) | Bắt `model/*/after` → enqueue task |
| `admin/controller/task/*` (44 file) | Sinh JSON tĩnh cho storefront, report, mail, backup |
| `cron` table + `task` table | Hàng đợi và lịch chạy |
| `shop/<host>/data/*` | Output JSON cho storefront |

Khi rebuild, có thể giữ pattern này (nếu chọn static/SSR có cache) hoặc thay bằng cache layer thông thường.

### 4.4 Order state machine phụ thuộc config

```
config_processing_status = [5,1,2,12,3]
config_complete_status   = [5,3]
→ F = {1,2,3,5,12}
```

Vì `1` (Pending) nằm trong `F`, đơn mới ở Pending **đã bị trừ kho**. Khi rebuild nên dùng cờ `stock_deducted` thay vì suy ra từ status group.

### 4.5 Các lỗi bảo mật cần sửa khi rebuild

| Lỗi | Fix |
|---|---|
| Không prepared statement | Parameterized query |
| Session cookie `HttpOnly=false` | `true` |
| Không CSRF token toàn cục | Thêm CSRF middleware |
| `Request::clean()` escape input | Escape on output |
| Download path traversal | `realpath` + prefix check |
| Return không check ownership | Verify `order.customer_id` |
| Admin không có super-user bypass | Thiết kế rõ ràng (role-based) |

---

## 5. Thứ tự đọc đề xuất

```
08-rebuild-guide.md   ← scope + kiến trúc + phases
        ↓
00-overview.md        ← kiến trúc + service lõi + data model
        ↓
db_schema.json        ← sinh migration
        ↓
01-catalog.md         ← Phase 1
02-customer.md        ← Phase 2
03-cart-checkout.md   ← Phase 2-3
04-order-payment-shipping.md ← Phase 3
05-admin-catalog-sales.md    ← Phase 1-3
06-admin-settings-design.md  ← Phase 0-4
07-extension-framework.md    ← Phase 0 + 4
```

---

## 6. Thống kê nguồn

| Chỉ số | Giá trị |
|---|---|
| Phiên bản | 5.0.0.0 Alpha (nhánh `master`) |
| Ngôn ngữ | PHP 8.2+ |
| LOC PHP (không vendor) | ~147.600 |
| Số bảng DB | 159 |
| Số cột DB | 930 |
| Số controller | 397 (catalog 75 + admin 208 + extension 114) |
| Số model | 124 |
| Template | 70 `.html` + 379 `.twig` |
| Test suite | **Không có** (chỉ lint + PHPStan level 6) |
