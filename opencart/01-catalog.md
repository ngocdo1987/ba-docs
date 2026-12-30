# 01 — Domain: Catalog Storefront (OpenCart 5.0.0.0 Alpha)

> Phạm vi: duyệt sản phẩm, category, search, manufacturer, specials, review, compare, related,
> CMS (topic/article/comment), information (contact/GDPR), SEO URL, pagination, layout resolution.
>
> Nguồn: `upload/catalog/controller/**`, `upload/catalog/model/**`, `upload/catalog/view/template/**`,
> `upload/system/**`, `upload/install/opencart-en-gb.sql`, `.ba/db_schema.json`.
>
> Tài liệu này là **đặc tả duy nhất** cho team rebuild. Mọi con số, regex, tên cột, tên key đều lấy trực tiếp từ code.

---

## 0. Quy ước nền tảng (bắt buộc đọc trước)

### 0.1 Ánh xạ route → class → file

`Factory::controller($route)` sinh class:

```php
$class = 'Opencart\\' . $config->get('application') . '\Controller\\'
       . str_replace(['_', '/'], ['', '\\'], ucwords($route, '_/'));
```

`Autoloader` (non-PSR4) hạ namespace còn lại thành snake_case:

```php
$file = DIR_APPLICATION . strtolower(preg_replace('~([a-z])([A-Z]|[0-9])~', '\1_\2', substr($class, strlen($namespace)))) . '.php';
```

Hệ quả: route `product/category` ⇒ class `Opencart\Catalog\Controller\Product\Category` ⇒ file
`catalog/controller/product/category.php`.

**Trong snapshot này thư mục vật lý là `catalog/controller/catalog/` nhưng namespace khai báo là
`Opencart\Catalog\Controller\Product`.** Đây là lỗi đóng gói của bản alpha: autoloader sẽ **không tìm thấy file**.
Bảng dưới đây là ánh xạ **logic** (route là chân lý, dùng đúng route trong mọi link):

| Route (chuỗi `route=`) | Namespace/Class | File trong snapshot |
|---|---|---|
| `product/product` | `Catalog\Controller\Product\Product` | `catalog/controller/catalog/product.php` |
| `product/category` | `Catalog\Controller\Product\Category` | `catalog/controller/catalog/category.php` |
| `product/search` | `Catalog\Controller\Product\Search` | `catalog/controller/catalog/search.php` |
| `product/manufacturer` | `Catalog\Controller\Product\Manufacturer` | `catalog/controller/catalog/manufacturer.php` |
| `product/manufacturer.info` | (method `info`) | nt |
| `product/special` | `Catalog\Controller\Product\Special` | `catalog/controller/catalog/special.php` |
| `product/review` | `Catalog\Controller\Product\Review` | `catalog/controller/catalog/review.php` |
| `product/review.list` / `.write` | (method `list` / `write`) | nt |
| `product/compare` | `Catalog\Controller\Product\Compare` | `catalog/controller/catalog/compare.php` |
| `product/compare.add` | (method `add`) | nt |
| `product/related` | `Catalog\Controller\Product\Related` | `catalog/controller/catalog/related.php` |
| `product/thumb` | `Catalog\Controller\Product\Thumb` | **KHÔNG TỒN TẠI** (xem D-01) |
| `cms/topic` | `Catalog\Controller\Cms\Topic` | `catalog/controller/cms/topic.php` |
| `cms/article` | `Catalog\Controller\Cms\Article` | **KHÔNG TỒN TẠI** (xem D-02) |
| `cms/comment` | `Catalog\Controller\Cms\Comment` | `catalog/controller/cms/comment.php` |
| `cms/comment.list` / `.getList` / `.reply` / `.getReplies` / `.add` / `.rate` | (method) | nt |
| `information/contact` | `Catalog\Controller\Information\Contact` | `catalog/controller/information/contact.php` |
| `information/contact.send` / `.token` | (method) | nt |
| `information/gdpr` | `Catalog\Controller\Information\Gdpr` | `catalog/controller/information/gdpr.php` |
| `information/gdpr.action` / `.success` | (method) | nt |
| `common/pagination` | `Catalog\Controller\Common\Pagination` | `catalog/controller/common/pagination.php` |
| `startup/seo_url` | `Catalog\Controller\Startup\SeoUrl` | `catalog/controller/startup/seo_url.php` |
| `error/not_found` | `Catalog\Controller\Error\NotFound` | `catalog/controller/error/not_found.php` |

Model tương tự: `Opencart\Catalog\Model\Catalog\Product` ⇒ `catalog/model/catalog/product.php` (ở đây **khớp**).

### 0.2 Entry point

- Front controller là **`action.php`** (không có `index.php` trong `upload/`). Nội dung:
  `define('VERSION','5.0.0.0 Alpha')` → nạp `config.php` → `DIR_SYSTEM/startup.php` → `DIR_SYSTEM/framework.php`.
- `.htaccess.txt` vẫn rewrite về `index.php?_route_=...` ⇒ **lệch** với `action.php` (D-03).
- Biến `_route_` do `.htaccess` sinh ra: `RewriteRule ^(.+)$ index\.php?_route_=%{ENV:REWRITE_PATH} [L,QSA]`
  (path giữ nguyên dấu `/`, **không** có query string).

### 0.3 Vòng đời request (framework)

```
pre_actions (startup/setting → language → session → customer → currency → tax → application
             → extension → startup → error → event → maintenance → authorize)
  ↓
$route = $_GET['route'] ?? config('action_default')      // 'common/home'
if (str_contains($route, '._')) $action = error           // chặn gọi method nội bộ
event('controller/<route>/before')
while ($action) { $out = $action->execute(); if ($out instanceof Action) $action = $out; }
event('controller/<route>/after')
$response->output()
```

Controller có thể `return new Action('error/not_found')` hoặc `return $this->load->controller('...')`
(dispatch loop tiếp tục với Action mới ⇒ URL không đổi, nội dung là của controller kia).

### 0.4 Chuẩn hoá input — `Request::clean()`

`$_GET`, `$_POST`, `$_COOKIE`, `$_FILES`, `$_SERVER` **đều** bị biến đổi ngay khi khởi tạo:

```php
$data = trim(htmlspecialchars($data, ENT_COMPAT, 'UTF-8'));   // mỗi value, đệ quy cả key
```

Hệ quả cho rebuild (rất quan trọng):

1. Mọi giá trị đọc từ `request->get/post` **đã** được HTML-escape và trim.
2. `?search=A&B` ⇒ giá trị nhận được là `A&amp;B` (dấu `&` thành `&amp;`).
3. Key cũng bị escape ⇒ key lạ không ảnh hưởng.
4. Vì vậy khi render lại vào HTML **không** escape lần 2 (template engine tự lo), nhưng khi đưa vào SQL
   vẫn phải `db->escape()` (real_escape_string) — xem §18.4.

### 0.5 Template engine

- View là file `.html` với cú pháp kiểu Twig rút gọn: `{{ var }}`, `{% if %}`, `{% for %}`, `{% assign %}`,
  filter `| currency`, `| tax: tax_class_id, config_tax`, `| truncate: n, '...'`, `| format`, `| batch: n`,
  `| replace`, `| replace_first`, `{% for key, value in map %}`.
- `$this->load->view('product/product', $data)` ⇒ tìm `catalog/view/template/product/product.html`.
  **Không có** file đó; tên thực tế là `catalog/view/template/catalog/product_info.html` (D-04).
- Bên cạnh đó có tầng **JS Web Components** (`catalog/view/javascript/**/*.js`, custom elements
  `<product-list>`, `<product-thumb>`, `<review-form>`, `<review-list>`, `<review-rating>`, `<nav-pagination>`,
  `<article-list>`) đọc dữ liệu qua `loader.storage('product/product-<id>')`, `loader.config('default')`,
  `loader.language('catalog/product_list')`, `loader.template(...)`. Đây là hướng đi mới của 5.0 nhưng
  **chưa hoàn chỉnh** (xem D-05). Đặc tả dưới đây mô tả **luồng server-side** (đang là luồng chạy được),
  và ghi chú hợp đồng dữ liệu cho tầng JS khi liên quan.

### 0.6 Cấu hình mặc định liên quan (seed `oc_setting`, store 0)

| Key | Giá trị seed | Ý nghĩa |
|---|---|---|
| `config_pagination` | `10` | số item/trang mặc định |
| `config_product_description_length` | `100` | độ dài mô tả cắt trong listing |
| `config_article_description_length` | `600` | độ dài mô tả cắt trong blog |
| `config_image_thumb_width` / `_height` | `500` / `500` | ảnh thumb |
| `config_image_popup_width` / `_height` | `800` / `800` | ảnh popup |
| `config_customer_price` | `0` | 0 = hiện giá cho khách chưa login |
| `config_tax` | `1` | 1 = giá đã gồm thuế |
| `config_tax_default` | `shipping` | cơ sở tính thuế mặc định |
| `config_stock_display` | `0` | 0 = không hiện số lượng thật |
| `config_stock_status_id` | `7` | stock status dùng khi còn hàng nhưng ẩn số lượng |
| `config_review_status` | `1` | bật review |
| `config_review_guest` | `1` | cho khách vãng lai review |
| `config_review_purchased` | `1` | bắt buộc đã mua mới được review |
| `config_product_count` | `1` | hiện số sản phẩm cạnh category con |
| `config_customer_search` | `0` | 0 = không ghi lịch sử search |
| `config_comment_status` | `1` | bật comment |
| `config_comment_approve` | `1` | auto-approve comment |
| `config_comment_interval` | `1` | phút chờ giữa 2 comment |
| `config_captcha` | `basic` | captcha mặc định |
| `config_captcha_page` | `["review","return","contact"]` | **không** có `comment` ⇒ comment không bị captcha mặc định |
| `config_gdpr_id` | `0` | 0 ⇒ trang GDPR 404 (D-06) |
| `config_gdpr_limit` | `180` | số ngày trì hoãn xoá dữ liệu |
| `config_seo_url` | `0` | 0 = SEO URL tắt |
| `config_product_report_status` | `5` | truthy ⇒ bật ghi `product_report` |
| `config_language` / `config_language_id` | do `startup/language` set | `en-gb` / `1` |
| `config_customer_group_id` | `1` | nhóm khách mặc định |
| `config_currency` | `USD` | |
| `action_default` | `common/home` | |
| `action_error` | `error/not_found` | |

---

## 1. Actors & entry points

### 1.1 Actors

| Actor | Mô tả | Quyền trong domain |
|---|---|---|
| Guest | khách chưa đăng nhập | xem tất cả listing/detail; review nếu `config_review_guest=1`; **không** comment/rate |
| Customer | đã đăng nhập (`customer->isLogged()`) | + comment, rate, review (kèm điều kiện `config_review_purchased`), compare |
| Store owner (admin) | back-office | duyệt review/comment (ngoài domain này) |
| Search engine bot | | nhận canonical/prev/next, 404 đúng |

### 1.2 Bảng endpoint đầy đủ

Chú thích cột Output: **HTML** = `response->setOutput($this->load->view(...))`; **JSON** = `json_encode`;
**Redirect** = `response->redirect(...)`; **Action** = trả `Action` (dispatch nội bộ, không đổi URL).

| # | Route | Method | Input (GET) | Input (POST) | Auth | Output |
|---|---|---|---|---|---|---|
| 1 | `product/product` | any | `product_id` (int), `path`, `manufacturer_id`, `search`, `tag`, `description`, `category_id`, `sub_category`, `sort`, `order`, `page`, `limit` (chỉ để dựng breadcrumb) | – | none | HTML `product/product` (thiếu file) |
| 2 | `product/category` | any | `path` (bắt buộc, dạng `25_28_35`), `filter` (csv filter_id), `sort`, `order`, `page`, `limit`; **nếu có `product_id` ⇒ delegate `product/product`** | – | none | HTML `product/category` |
| 3 | `product/search` | any | `search`, `description`, `tag`, `category_id`, `sub_category`, `sort`, `order`, `page`, `limit` | – | none | HTML `product/search` |
| 4 | `product/manufacturer` | any | `manufacturer_id` (nếu có ⇒ delegate `.info`) | – | none | HTML `product/manufacturer_list` |
| 5 | `product/manufacturer.info` | any | `manufacturer_id`, `sort`, `order`, `page`, `limit`; nếu có `product_id` ⇒ delegate `product/product` | – | none | HTML `product/manufacturer_info` |
| 6 | `product/special` | any | `sort`, `order`, `page`, `limit`; nếu có `product_id` ⇒ delegate `product/product` | – | none | HTML `product/special` |
| 7 | `product/review` | any | `product_id` | – | none | HTML fragment `product/review` (thiếu file) |
| 8 | `product/review.list` | any | `product_id`, `page` | – | none | HTML fragment `product/review_list` |
| 9 | `product/review.write` | POST | `product_id`, `review_token` | `author`, `text`, `rating` | guest nếu `config_review_guest` | JSON `{error:{...}}` / `{success}` |
| 10 | `product/compare` | any | `remove` (product_id) | – | none (session) | HTML `product/compare`; nếu có `remove` ⇒ **Redirect** 302 về `product/compare` |
| 11 | `product/compare.add` | POST | – | `product_id` | none (session) | JSON `{error}` / `{success, total}` |
| 12 | `product/related` | any | `product_id` | – | none | HTML fragment `product/related` |
| 13 | `cms/topic` | any | `search`, `tag`, `topic_id`, `author`, `sort`, `order`, `page`; nếu có `article_id` ⇒ delegate `cms/article` | – | none | HTML `cms/topic` |
| 14 | `cms/comment` | any | `article_id`, `sort`, `order`, `page` (sort/order chỉ áp dụng khi `route == 'cms/comment'`) | – | none | HTML fragment `cms/comment` |
| 15 | `cms/comment.list` | any | `article_id`, `sort`, `order`, `page` (chỉ áp dụng khi `route == 'cms/comment.list'`) | – | none | HTML fragment `cms/comment_list` |
| 16 | `cms/comment.reply` | any | `article_id`, `parent_id`, `page` | – | none | HTML fragment `cms/comment_reply` |
| 17 | `cms/comment.add` | POST | `article_id`, `parent_id`, `comment_token` | `author`, `comment` | **bắt buộc login** | JSON |
| 18 | `cms/comment.rate` | any | `article_id`, `article_comment_id` (0 = rate bài viết), `rate` (0/1), `comment_token` | – | **bắt buộc login** | JSON `{error}` / `{success}` |
| 19 | `information/contact` | any | – | – | none | **KHÔNG setOutput** (D-07) |
| 20 | `information/contact.send` | POST | – | `name`, `email`, `enquiry`, captcha fields | none | JSON `{error:{...}}` / `{redirect}` |
| 21 | `information/contact.token` | any | – | – | none | JSON `{token}` (26 hex) |
| 22 | `information/gdpr` | any | – | – | none | HTML `information/gdpr` hoặc 404 nếu `config_gdpr_id` không hợp lệ |
| 23 | `information/gdpr.action` | POST | – | `email`, `action` ∈ {export, remove} | none | JSON `{error:{...}}` / `{success}` |
| 24 | `information/gdpr.success` | any | `code` | – | none | HTML `common/success` (thiếu file) hoặc 404 |
| 25 | `common/pagination` | internal | – | – | – | HTML fragment `common/pagination` (thiếu file) |
| 26 | `startup/seo_url` | pre-action | `_route_` | – | – | không output, chỉ mutate `request->get` |

**Không có endpoint nào trong domain này trả JSON cho listing.** Tất cả listing/detail trả HTML.
JSON chỉ có: review.write, compare.add, comment.add, comment.rate, contact.send, contact.token, gdpr.action.

---

## 2. Product listing — quy tắc hiển thị

### 2.1 Điều kiện sản phẩm "visible"

Một product xuất hiện trong **mọi** listing khi và chỉ khi (SQL của `Model\Catalog\Product::getProducts()`):

```sql
FROM oc_product_to_store p2s
LEFT JOIN oc_product p
       ON (p.product_id = p2s.product_id
           AND p.status = '1'
           AND p2s.store_id = <config_store_id>
           AND p.date_available <= NOW())
LEFT JOIN oc_product_description pd ON (p.product_id = pd.product_id)
WHERE pd.language_id = <config_language_id>
```

Suy ra 4 điều kiện **AND**:

1. `product_to_store.store_id = config_store_id` (multi-store).
2. `product.status = 1`.
3. `product.date_available <= NOW()` (hẹn ngày bán).
4. **Tồn tại** `product_description` cho `language_id` hiện tại (vì `pd.language_id = ...` nằm ở `WHERE`,
   biến LEFT JOIN thành INNER). **Thiếu bản dịch ⇒ sản phẩm biến mất**, không phải hiện tên rỗng.

`customer_group_id` **không** phải điều kiện visibility. Nó chỉ ảnh hưởng tới 3 subquery
`discount` / `special` / `reward` (xem §2.5).

### 2.2 Các subquery dùng lại (constructor của model)

Model dựng sẵn 4 chuỗi SQL trong `$this->statement` và chèn vào mọi query:

```php
// discount (qty = 1)
(SELECT (CASE WHEN pd2.type='P' THEN (p.price - (p.price * (pd2.price/100)))
              WHEN pd2.type='S' THEN (p.price - pd2.price)
              ELSE pd2.price END)
 FROM oc_product_discount pd2
 WHERE pd2.product_id = p.product_id
   AND pd2.customer_group_id = <config_customer_group_id>
   AND pd2.quantity = '1'
   AND ((pd2.date_start = '0000-00-00' OR pd2.date_start < NOW())
    AND (pd2.date_end   = '0000-00-00' OR pd2.date_end   > NOW()))
 ORDER BY pd2.priority ASC, pd2.price ASC LIMIT 1) AS discount

// special — Y HỆT discount, chỉ đổi alias ps
... AS special

// reward
(SELECT pr.points FROM oc_product_reward pr
 WHERE pr.product_id = p.product_id
   AND pr.customer_group_id = <config_customer_group_id>) AS reward

// reviews
(SELECT COUNT(*) FROM oc_review r
 WHERE r.product_id = p.product_id AND r.status = '1'
 GROUP BY r.product_id) AS reviews
```

**Quy tắc nghiệp vụ quan trọng (D-08):**

- **Không có bảng `product_special`.** Đã kiểm tra `db_schema.json` (159 bảng) và `install/opencart-en-gb.sql`:
  không tồn tại. "Special price" được lưu **trong `product_discount` với `quantity = 1`**.
- `discount` và `special` là **cùng một phép tính** trên cùng một bảng ⇒ **luôn bằng nhau**. Cột `special`
  trong kết quả là bản sao của `discount` (subquery thứ 2). Đây là thiết kế nửa vời của alpha.
- `type` của `product_discount`: `P` = phần trăm (giảm `price * pct/100`), `S` = số tiền trừ thẳng, còn lại
  (`F`) = giá mới tuyệt đối.
- `date_start`/`date_end` = `'0000-00-00'` nghĩa là "không giới hạn".
- `priority ASC, price ASC` ⇒ ưu tiên priority nhỏ, rồi tới giá sau giảm nhỏ nhất.
- `product_reward` **không có** trong `db_schema.json` lẫn `system/helper/db_schema.php` ⇒ trên schema chuẩn
  subquery `reward` gây lỗi SQL. Điểm reward thật nằm ở `product.points`.

### 2.3 Sắp xếp (sorting)

`$sort_data = ['name','model','quantity','price','rating','sort_order','date_added']`.

| `sort` | ORDER BY | Ghi chú |
|---|---|---|
| `name` | `LCASE(pd.name)` | |
| `model` | `LCASE(p.model)` | |
| `quantity` | `p.quantity` | |
| `price` | `(CASE WHEN special IS NOT NULL THEN special WHEN discount IS NOT NULL THEN discount ELSE p.price END)` | giá **sau** giảm |
| `rating` | `rating` | alias của subquery reviews? **Không** — `rating` là `p.rating` (cột thật) |
| `sort_order` | `p.sort_order` | mặc định |
| `date_added` | `p.date_added` | |
| khác / không set | `p.sort_order` | |

Thứ tự phụ (tie-break) **luôn** được nối thêm:

```php
if (isset($data['order']) && ($data['order'] == 'DESC')) {
    $sql .= " DESC, LCASE(`pd`.`name`) DESC";
} else {
    $sql .= " ASC, LCASE(`pd`.`name`) ASC";
}
```

> **D-09 (nghiêm trọng):** so sánh `== 'DESC'` là **case-sensitive**. Các link sort do controller sinh ra dùng
> `&order=desc` (chữ thường) ⇒ **luôn rơi vào nhánh ASC**. Trên thực tế "Name (Z - A)" sắp xếp A→Z.
> Rebuild: dùng `strtoupper($order) === 'DESC'` (giữ đúng ý định) và ghi rõ trong test.

Danh sách `sorts` controller cung cấp (category/search/special/manufacturer):

| value | text key | điều kiện |
|---|---|---|
| `sort_order-asc` | `text_default` | luôn |
| `name-asc` | `text_name_asc` | luôn |
| `name-desc` | `text_name_desc` | luôn |
| `price-asc` | `text_price_asc` | luôn |
| `price-desc` | `text_price_desc` | luôn |
| `rating-desc` | `text_rating_desc` | chỉ khi `config_review_status = 1` |
| `rating-asc` | `text_rating_asc` | chỉ khi `config_review_status = 1` |
| `model-asc` | `text_model_asc` | luôn |
| `model-desc` | `text_model_desc` | luôn |

`product/special` **có** bug riêng: `$sort_data` khai báo trùng key và thiếu `price`:

```php
$sort_data = [
    'name'       => 'pd.name',
    'model'      => 'p.model',
    'sort_order' => 'p.price',     // bị ghi đè bởi dòng dưới
    'rating'     => 'rating',
    'sort_order' => 'p.sort_order',// thắng
];
```

⇒ `sort=price` **không** nằm trong whitelist ⇒ rơi về `ORDER BY p.sort_order`. (D-10)

### 2.4 Pagination — công thức chính xác

**Tham số vào:**

```php
$page  = isset($_GET['page'])  ? (int)$_GET['page'] : 1;                 // không chặn page <= 0
$limit = (isset($_GET['limit']) && (int)$_GET['limit']) ? (int)$_GET['limit'] : (int)config('config_pagination');
$start = ($page - 1) * $limit;
```

- `page` không có cận trên/cận dưới. `page=0` ⇒ `start = -limit` ⇒ model tự kẹp `start < 0 → 0`.
- `limit=0` hoặc `limit=abc` ⇒ dùng `config_pagination`.
- Model kẹp lần nữa: `if ($data['start'] < 0) $data['start'] = 0; if ($data['limit'] < 1) $data['limit'] = 20;`
  → **hai mức mặc định khác nhau** (controller 10, model 20). Luôn set đủ 2 key để tránh nhánh 20.

**Chuỗi "Showing X to Y of Z":**

```php
$data['results'] = sprintf(
    $language->get('text_pagination'),                      // 'Showing %d to %d of %d (%d Pages)'
    $product_total ? (($page - 1) * $limit) + 1 : 0,
    ((($page - 1) * $limit) > ($product_total - $limit))
        ? $product_total
        : ((($page - 1) * $limit) + $limit),
    $product_total,
    ceil($product_total / $limit)
);
```

**Widget `common/pagination`** (`Controller\Common\Pagination::index(array $setting)`):

```php
$total = (int)($setting['total'] ?? 0);
$page  = (isset($setting['page']) && $setting['page'] > 0) ? (int)$setting['page'] : 1;
$limit = (isset($setting['limit']) && (int)$setting['limit']) ? (int)$setting['limit'] : 10;
$url   = str_replace('{page}', '%d', (string)($setting['url'] ?? ''));

$num_links = 8;
$num_pages = ceil($total / $limit);

$back = ($page > 1 && $num_pages < $page);   // đang ở quá trang cuối

// first / prev
if ($page > 1) {
    $first = sprintf($url, 0);                       // ⚠ page 0
    $prev  = ($page - 1 === 1) ? sprintf($url, 0)    // ⚠ page 0
                               : sprintf($url, $page - 1);
} else { $first = $prev = ''; }

// dải link
if ($num_pages > 1) {
    if ($num_pages <= $num_links) { $start = 1; $end = $num_pages; }
    else {
        $start = $page - floor($num_links / 2);      // page - 4
        $end   = $page + floor($num_links / 2);      // page + 4   ⇒ tối đa 9 link
        if ($start < 1) { $end += abs($start) + 1; $start = 1; }   // ⚠ +1 (không đối xứng)
        if ($end > $num_pages) { $start -= ($end - $num_pages); $end = $num_pages; }
    }
    for ($i = $start; $i <= $end; $i++) $links[] = ['page'=>$i, 'href'=>sprintf($url,$i)];
}

// next / last
if ($num_pages > $page) { $next = sprintf($url, $page+1); $last = sprintf($url, $num_pages); }
else { $next = $last = ''; }

return ($num_pages > 1 || $back) ? view('common/pagination', $data) : '';
```

Quy tắc: widget **không render** khi chỉ có 1 trang và không ở trạng thái `back`.

> **D-11 (nghiêm trọng):** mọi controller truyền `'url' => $this->url->link(..., $url . '&page=' . $page)`
> — **không chứa placeholder `{page}`**. Do đó `str_replace('{page}','%d',$url)` không thay gì và
> `sprintf($url, $i)` trả về nguyên chuỗi ⇒ **mọi link phân trang đều trỏ về trang hiện tại**.
> Rebuild phải dùng `...&page={page}` (hoặc tự build URL theo `$i`).

### 2.5 Giá — thuế — tiền tệ

**Bước 1 — giá cơ sở.** `Model::getProduct()` ghi đè `price`:

```php
$product_data['price'] = (float)($query->row['discount'] ?: $query->row['price']);
```

⇒ `price` = giá **đã giảm theo discount qty=1** nếu có, ngược lại giá gốc. `special` vẫn là subquery riêng.

**Bước 2 — thuế.** `Tax::calculate(float $value, int $tax_class_id, bool $calculate = true)`:

```php
if ($tax_class_id && $calculate) {
    $amount = 0;
    foreach ($this->getRates($value, $tax_class_id) as $rate) $amount += $rate['amount'];
    return $value + $amount;
}
return $value;
```

`getRates()`:

```php
if ($rate['type'] == 'F')      $amount += $rate['rate'];              // số tiền cố định
elseif ($rate['type'] == 'P')  $amount += ($value / 100 * $rate['rate']);  // phần trăm
```

Nguồn rate (`startup/tax`):

1. `setShippingAddress(session['shipping_address'].country_id/zone_id)` nếu có; ngược lại nếu
   `config_tax_default == 'shipping'` ⇒ dùng `config_country_id`/`config_zone_id` của store.
2. `setPaymentAddress(...)` tương tự với `'payment'`.
3. `setStoreAddress(config_country_id, config_zone_id)` — **luôn** gọi.

Mỗi query lọc: `tax_rule.based = 'shipping'|'payment'|'store'`,
`tax_rate_to_customer_group.customer_group_id = config_customer_group_id`,
`zone_to_geo_zone.country_id = <country>` và `(zone_id = 0 OR zone_id = <zone>)`,
`ORDER BY tax_rule.priority ASC`.

**Bước 3 — hiển thị.** Controller tính:

```php
if ($this->customer->isLogged() || !$this->config->get('config_customer_price')) {
    $price = $this->tax->calculate($result['price'], $result['tax_class_id'], $this->config->get('config_tax'));
} else {
    $price = false;                       // template: không render khối giá
}

if ((float)$result['special']) {
    $special = $this->tax->calculate($result['special'], $result['tax_class_id'], $this->config->get('config_tax'));
} else {
    $special = false;
}

if ($this->config->get('config_tax')) {
    $tax = (float)$result['special'] ? $result['special'] : $result['price'];   // giá TRƯỚC thuế
} else {
    $tax = false;
}
```

Quy tắc hiển thị (template `product_thumb.html` / `product_info.html`):

| Điều kiện | Render |
|---|---|
| `price == false` | không hiện giá |
| `special == false` | `price` (đã gồm thuế) ở class `price-new` |
| `special != false` | `special` ở `price-new`, `price` gạch ngang ở `price-old` |
| `tax != false` | dòng `Ex Tax: <tax|currency>` — **`tax` là giá chưa thuế**, không phải số tiền thuế |
| `points` | `Price in reward points: <points>` |

**Bước 4 — tiền tệ.** `Currency::format($number, $code, $value = 0, $format = true)`:

```php
$number = round($number, $decimal_place);
$amount = $value ? $number * $value : $number;
$string = $symbol_left . number_format($amount, $decimal_place, decimal_point, thousand_point) . $symbol_right;
```

`$value` = tỷ giá của currency trong bảng `currency` (mặc định lấy theo `$code`). `decimal_point`/`thousand_point`
lấy từ language hiện tại. Currency đang dùng: `session['currency']` (do `startup/currency` chọn:
session → cookie `currency` → `config_currency`).

**Bảng discount số lượng lớn** (`Model::getDiscounts()`):

```sql
SELECT pd.*,
       (CASE WHEN type='P' THEN (p.price - (p.price * (pd.price/100)))
             WHEN pd.type='S' THEN (p.price - pd.price)
             ELSE pd.price END) AS price
FROM oc_product_discount pd LEFT JOIN oc_product p ON (p.product_id = pd.product_id)
WHERE pd.product_id = <id>
  AND pd.customer_group_id = <config_customer_group_id>
  AND pd.quantity > '1'
  AND ((pd.date_start='0000-00-00' OR pd.date_start < NOW())
   AND (pd.date_end  ='0000-00-00' OR pd.date_end  > NOW()))
ORDER BY pd.quantity ASC, pd.priority ASC, pd.price ASC
```

Controller chỉ đưa vào `$data['discounts']` khi được phép xem giá, và **thêm** key `price` đã tính thuế
(`['price' => tax->calculate(...)] + $discount`).

### 2.6 Stock status

Logic **product detail** (`product/product`):

```php
if ($product_info['quantity'] <= 0) {
    $stock_status_id = $product_info['stock_status_id'];   // trạng thái riêng của SP (vd "Out Of Stock")
    $data['stock']   = false;                              // ⇒ text-danger
} elseif (!$this->config->get('config_stock_display')) {
    $stock_status_id = (int)$this->config->get('config_stock_status_id');  // vd "In Stock"
    $data['stock']   = true;
} else {
    $stock_status_id = 0;
    $data['stock']   = true;                               // sẽ hiện số lượng
}

$stock_status_info = $this->model_localisation_stock_status->getStockStatus($stock_status_id);
$data['stock_status'] = $stock_status_info ? $stock_status_info['name'] : $product_info['quantity'];
```

`getStockStatus(0)` luôn rỗng ⇒ khi `config_stock_display = 1` và còn hàng, **hiện số lượng thô**.

Logic **compare** (`product/compare`) giống hệt nhưng dùng sai key: `$this->config->get('stock_status_id')`
(thiếu tiền tố `config_`) ⇒ luôn `null` ⇒ `getStockStatus(0)` rỗng ⇒ `availability = quantity`. (D-12)

`stock_status` là bảng đa ngôn ngữ: `(stock_status_id, language_id, name)`.

### 2.7 Hợp đồng dữ liệu → `product/thumb`

Mỗi item trong listing được tạo bằng:

```php
$data['products'][] = $this->load->controller('product/thumb', $product_data);
```

`$product_data` (union `[...] + $result`, **key của mảng literal thắng**):

| Key | Nguồn | Ghi chú |
|---|---|---|
| `description` | `trim(strip_tags(html_entity_decode(pd.description)))`, cắt `config_product_description_length` + `'..'` | `oc_strlen`/`oc_substr` (mb) |
| `thumb` | `tool/image.resize($image, config_image_thumb_width, config_image_thumb_height)` | `$image = result.image` nếu `is_file(DIR_IMAGE . path)` else `'placeholder.png'` |
| `price` | float đã thuế, hoặc `false` | |
| `special` | float đã thuế, hoặc `false` | |
| `tax` | float chưa thuế, hoặc `false` | |
| `minimum` | `result.minimum > 0 ? result.minimum : 1` | |
| `href` | `url->link(...)` **khác nhau theo controller** | xem dưới |
| + toàn bộ cột `$result` | `product_id`, `name`, `model`, `image`, `manufacturer_id`, `quantity`, `stock_status_id`, `rating`, `reviews`, `tax_class_id`, `weight`, `date_added`, `sort_order`, `price` (ghi đè bởi key literal), `special`, `discount`, `reward`, `description` (ghi đè) | |

`href` theo từng controller:

| Controller | href |
|---|---|
| category | `product/category&path=<path>&product_id=<id>&<sort|order|page|limit|filter>` |
| search | `product/product&product_id=<id>&<search|description|tag|category_id|sub_category|sort|order|page|limit>` |
| manufacturer | `product/manufacturer&manufacturer_id=<result.manufacturer_id>&product_id=<id>&<sort|order|page|limit>` ⚠ dùng `manufacturer_id` của **sản phẩm**, không phải của trang |
| special | `product/special&product_id=<id>&<sort|order|page|limit>` |
| related | `product/product&product_id=<id>` |

Template `product_thumb.html` cần thêm 3 biến **không** có trong `$product_data`:
`config_tax`, `currency`, `config_review_status`, `config_product_description_length`, và các text
`text_tax`, `button_cart`, `button_wishlist`, `button_compare`. ⇒ controller `product/thumb` (khi được viết)
phải bổ sung các key này. (D-01)

---

## 3. Product detail (`product/product`)

### 3.1 Luồng

1. `load->language('product/product')`.
2. `product_id = (int)($_GET['product_id'] ?? 0)`.
3. `product_info = Model\Catalog\Product::getProduct($product_id)`.
   **Rỗng ⇒ `return new Action('error/not_found')`.**
4. Set `document`: title = `meta_title`, description = `meta_description`, keywords = `meta_keyword`;
   `addLink(canonical = product/product&language=<code>&product_id=<id>)`.
5. `addScript('catalog/view/javascript/product.js')`, `addScript('assets/magnific/jquery.magnific-popup.min.js')`,
   `addStyle('assets/view/javascript/jquery/magnific/magnific-popup.css')`.
6. Breadcrumbs: Home → (từng cấp của `path`) → (manufacturer) → (search/tag) → product.
7. Build toàn bộ `$data` (§3.2) và render `product/product`.

### 3.2 Hợp đồng dữ liệu đầy đủ (`$data` cho view)

| Key | Kiểu | Công thức / nguồn |
|---|---|---|
| `breadcrumbs[]` | `{text, href}` | Home; mỗi `path_id` trong `path` (chỉ khi `getCategory` tồn tại); category cuối; `text_brand`+manufacturer nếu có `manufacturer_id`; `text_search` nếu có `search`/`tag`; product |
| `heading_title` | string | `product_info.name` |
| `text_minimum` | string | `sprintf(text_minimum, product.minimum)` |
| `text_login` | string | `sprintf(text_login, url(account/login), url(account/register))` |
| `text_reviews` | string | `sprintf(text_reviews, (int)reviews)` |
| `tab_review` | string | `sprintf(tab_review, reviews)` |
| `error_upload_size` | string | `sprintf(error_upload_size, config_file_max_size)` |
| `config_file_max_size` | int | `config_file_max_size * 1024 * 1024` (bytes) |
| `upload` | url | `tool/upload&upload_token=<session.upload_token>` |
| `product_id` | int | |
| `manufacturer` | string | tên hãng hoặc `''` |
| `manufacturers` | url | `product/manufacturer.info&manufacturer_id=<product.manufacturer_id>` |
| `model` | string | `product.model` |
| `product_codes[]` | `{code, value, status}` | `getCodes()` **lọc `status == 1`** |
| `reward` | int | `product.reward` (subquery `product_reward`) |
| `points` | int | `product.points` |
| `description` | html | `html_entity_decode(description, ENT_QUOTES, 'UTF-8')` |
| `stock` | bool | xem §2.6 |
| `stock_status` | string | xem §2.6 |
| `rating` | int | `(int)product.rating` |
| `review_status` | int | `config_review_status` |
| `review` | html | `load->controller('product/review')` |
| `wishlist_add` | url | `account/wishlist.add` |
| `compare_add` | url | `product/compare.add` |
| `popup`, `thumb` | url/'' | resize ảnh chính theo `config_image_popup_*` / `config_image_thumb_*`; `''` nếu file không tồn tại |
| `images[]` | `{popup, thumb}` | `getImages()` (ORDER BY sort_order ASC), **bỏ** ảnh không tồn tại |
| `price` | float/false | §2.5 |
| `special` | float/false | §2.5 |
| `tax` | float/false | §2.5 |
| `discounts[]` | `{...product_discount, price}` | §2.5 |
| `options[]` | `{...product_option, product_option_value[]}` | §3.3 |
| `subscription_plans[]` | `{...plan, description}` | §3.4 |
| `minimum` | int | `product.minimum ?: 1` |
| `share` | url | `product/product&product_id=<id>` |
| `attribute_groups[]` | `{attribute_group_id, name, attribute[]}` | §3.5 |
| `related` | html | `load->controller('product/related')` |
| `tags[]` | `{tag, href}` | `explode(',', product.tag)` + `trim`; href = `product/search&tag=<tag>` |
| `language` | string | `config_language` |
| `currency` | string | `session.currency` |
| `column_left/right/content_top/content_bottom/footer/header` | html | `load->controller('common/...')` — **các controller này không tồn tại** (D-13) |

### 3.3 Product options

**Nguồn dữ liệu:**

```sql
-- getOptions($product_id)
SELECT * FROM oc_product_option po
LEFT JOIN oc_option o            ON (po.option_id = o.option_id)
LEFT JOIN oc_option_description od ON (o.option_id = od.option_id)
WHERE po.product_id = <id> AND od.language_id = <lang>
ORDER BY o.sort_order

-- getOptionValues($product_id, $product_option_id)
SELECT * FROM oc_product_option_value pov
LEFT JOIN oc_option_value ov              ON (pov.option_value_id = ov.option_value_id)
LEFT JOIN oc_option_value_description ovd ON (ov.option_value_id = ovd.option_value_id)
WHERE pov.product_id = <id> AND pov.product_option_id = <po_id> AND ovd.language_id = <lang>
ORDER BY ov.sort_order
```

**Loại option** (`option.type`, giá trị chuỗi tự do nhưng UI chỉ sinh 8 loại):

| `type` | Control HTML | name attribute | Ghi chú |
|---|---|---|---|
| `select` | `<select>` | `option[<product_option_id>]` | option đầu `value=""` + text `text_select` |
| `radio` | radio group | `option[<product_option_id>]` | hiện `option_value.image` (50×50) nếu có |
| `checkbox` | checkbox group | `option[<product_option_id>][]` | nhiều giá trị |
| `text` | `<input type="text">` | `option[<product_option_id>]` | `required` theo `product_option.required` |
| `textarea` | `<textarea rows=5>` | nt | |
| `file` | nút upload + hidden input | nt | upload qua `tool/upload` với `upload_token`; giới hạn `config_file_max_size` (MB→bytes) |
| `date` | `<input type="date">` | nt | |
| `time` | `<input type="time">` | nt | |
| `datetime` | `<input type="datetime-local">` | nt | |

**Quy tắc lọc & tính giá (controller):**

```php
$master_id = $product_info['master_id'] ? (int)$product_info['master_id'] : (int)$product_id;
$product_options = $this->model_catalog_product->getOptions($master_id);

foreach ($product_options as $option) {
    // Bỏ option đã bị variant override
    if ($product_id && !isset($product_info['override']['variant'][$option['product_option_id']])) {
        foreach ($option['product_option_value'] as $option_value) {
            // 1) Ẩn value hết hàng nếu value đó có subtract
            if (!$option_value['subtract'] || ($option_value['quantity'] > 0)) {
                // 2) Giá hiển thị
                if ((($this->config->get('config_customer_price') && $this->customer->isLogged())
                     || !$this->config->get('config_customer_price'))
                    && (float)$option_value['price']) {
                    $price = $this->tax->calculate($option_value['price'], $product_info['tax_class_id'], $this->config->get('config_tax'));
                } else {
                    $price = false;
                }
                // 3) Ảnh
                $image = ($option_value['image'] && is_file(DIR_IMAGE . html_entity_decode($option_value['image']))) ? $option_value['image'] : '';
                $product_option_value_data[] = [
                    'image' => $this->model_tool_image->resize($image, 50, 50),
                    'price' => $price
                ] + $option_value;
            }
        }
        $data['options'][] = ['product_option_value' => $product_option_value_data] + $option;
    }
}
```

**Quy tắc nghiệp vụ rút ra:**

1. **Không cộng giá option vào giá sản phẩm ở server.** Controller chỉ hiển thị `option_value.price` (đã tính thuế).
   Việc cộng giá/points/weight là của `system/library/cart/cart.php` (ngoài domain này).
2. `option_value.price` **không có dấu** trong schema — template dùng `option_value.price_prefix` nhưng
   **cột này không tồn tại** ⇒ prefix luôn rỗng, không phân biệt `+`/`-`/`=` (D-14).
3. Ẩn option value khi `subtract = 1 AND quantity <= 0`. Nếu `subtract = 0` thì luôn hiện (không quản tồn kho).
4. `option_value.points` và `option_value.weight` **không** được dùng ở storefront.
5. `product_option.value` (giá trị mặc định cho text/textarea) được template dùng: `value="{{ option.value }}"`.
6. `product_option.required` → class `required` + attribute `required` trên input.
7. **Variant:** nếu `product.master_id != 0` thì option lấy từ **master**; option nào có trong
   `product.override.variant[product_option_id]` thì bị bỏ (variant tự định nghĩa).
   `product.variant` / `product.override` là cột JSON.

### 3.4 Subscription plans

**Truy vấn:**

```sql
SELECT * FROM oc_product_subscription ps
LEFT JOIN oc_subscription_plan sp            ON (ps.subscription_plan_id = sp.subscription_plan_id)
LEFT JOIN oc_subscription_plan_description spd ON (sp.subscription_plan_id = spd.subscription_plan_id)
WHERE ps.product_id = <id>
  AND ps.customer_group_id = <config_customer_group_id>
  AND spd.language_id = <lang>
  AND sp.status = '1'
ORDER BY sp.sort_order ASC
```

**Tính mô tả (controller):**

```php
$base = $product_info['special'] ?: $product_info['price'];     // ưu tiên special
$price = $result['duration'] ? ($base / $result['duration']) : $base;
$price = $this->tax->calculate($price, $product_info['tax_class_id'], $this->config->get('config_tax'));
$frequency = $this->language->get('text_' . $result['frequency']);   // text_day|text_week|text_semi_month|text_month|text_year

if ($result['duration']) {
    $description = sprintf(text_subscription_duration, $price, $result['cycle'], $frequency, $result['duration']);
    // '%s every %d %s(s) for %d payment(s)'
} else {
    $description = sprintf(text_subscription_cancel, $price, $result['cycle'], $frequency);
    // '%s every %d %s(s) until canceled'
}
```

- `description` = `''` nếu không được xem giá (`config_customer_price && !logged`).
- `price` trong `description` là **giá mỗi kỳ** = giá sản phẩm / `duration`.
- Template **option label** lại dùng `subscription_plan.price` (giá trong `product_subscription`), **không** dùng
  `description` — hai nguồn giá khác nhau (D-15).
- `subscription_plan` cột: `trial_frequency, trial_duration, trial_cycle, trial_status, frequency, duration, cycle, status, sort_order`.
- `product_subscription` cột: `product_id, subscription_plan_id, customer_group_id, trial_price, price`.

### 3.5 Attributes, codes, images, tags, report

**Attributes** (`getAttributes`):

```sql
-- nhóm
SELECT ag.attribute_group_id, agd.name
FROM oc_product_attribute pa
LEFT JOIN oc_attribute a              ON (pa.attribute_id = a.attribute_id)
LEFT JOIN oc_attribute_group ag       ON (a.attribute_group_id = ag.attribute_group_id)
LEFT JOIN oc_attribute_group_description agd ON (ag.attribute_group_id = agd.attribute_group_id)
WHERE pa.product_id = <id> AND agd.language_id = <lang>
GROUP BY ag.attribute_group_id
ORDER BY ag.sort_order, agd.name

-- từng attribute trong nhóm
SELECT a.attribute_id, ad.name, pa.text
FROM oc_product_attribute pa
LEFT JOIN oc_attribute a            ON (pa.attribute_id = a.attribute_id)
LEFT JOIN oc_attribute_description ad ON (a.attribute_id = ad.attribute_id)
WHERE pa.product_id = <id>
  AND a.attribute_group_id = <group>
  AND ad.language_id = <lang>
  AND pa.language_id = <lang>
ORDER BY a.sort_order, ad.name
```

Trả về `[{attribute_group_id, name, attribute: [{attribute_id, name, text}]}]`.

**Codes** (`getCodes`): `product_code` JOIN `identifier` — `identifier` có `name, code, validation, status`.
Chỉ hiện khi `identifier.status = 1` và `product_code.value != ''`.

**Images**: `product_image` ORDER BY `sort_order ASC`; controller bỏ ảnh không tồn tại trên đĩa.

**Tags**: `explode(',', product.tag)` — **cột `product_description.tag` không tồn tại** (D-16) ⇒ `$product_info['tag']`
luôn `null` ⇒ `$data['tags']` luôn rỗng.

**Report**: nếu `config_product_report_status` truthy ⇒
`addReport($product_id, oc_get_ip())` → `INSERT INTO oc_product_report (product_id, store_id, ip, country, date_added)`.
Không dedupe ⇒ **mỗi lượt xem 1 dòng** (dùng cho thống kê "viewed").

### 3.6 `getProduct()` — SQL chính xác

```sql
SELECT DISTINCT *, pd.name, p.image,
       <discount subquery>, <special subquery>, <reward subquery>, <review subquery>
FROM oc_product_to_store p2s
LEFT JOIN oc_product p
       ON (p.product_id = p2s.product_id AND p.status = '1' AND p.date_available <= NOW())
LEFT JOIN oc_product_description pd ON (p.product_id = pd.product_id)
WHERE p2s.store_id = <config_store_id>
  AND p2s.product_id = <id>
  AND pd.language_id = <config_language_id>
```

Hậu xử lý:

```php
$product_data['variant']  = $row['variant']  ? json_decode($row['variant'], true)  : [];
$product_data['override'] = $row['override'] ? json_decode($row['override'], true) : [];
$product_data['price']    = (float)($row['discount'] ?: $row['price']);
$product_data['rating']   = (int)$row['rating'];
$product_data['reviews']  = (int)$row['reviews'] ?: 0;
```

Trả `[]` nếu không có dòng ⇒ 404.

---

## 4. Category tree

### 4.1 `category_path` — ngữ nghĩa

Bảng `category_path(category_id, path_id, level)` — **một dòng cho mỗi tổ tiên, bao gồm chính nó**.

Dữ liệu seed:

```
(25, 25, 0)                      -- 25 là root
(28, 25, 0), (28, 28, 1)         -- 28 con của 25
(35, 25, 0), (35, 28, 1), (35, 35, 2)   -- 35 con của 28
```

Quy tắc:

- `path_id` = id của tổ tiên (hoặc chính nó).
- `level` = độ sâu của `path_id` tính từ root (0-based). Dòng có `category_id == path_id` có
  `level` = độ sâu của chính category đó.
- `path` trên URL = chuỗi id từ root → lá, nối bằng `_`: `25_28_35`.
- **Không** có ràng buộc FK; phải tự duy trì khi thêm/xoá/di chuyển category (admin).

### 4.2 Truy vấn

```sql
-- getCategory($id)  (1 category, có kiểm tra store + status + language)
SELECT DISTINCT * FROM oc_category c
LEFT JOIN oc_category_description cd ON (c.category_id = cd.category_id)
LEFT JOIN oc_category_to_store c2s   ON (c.category_id = c2s.category_id)
WHERE c.category_id = <id>
  AND cd.language_id = <lang>
  AND c2s.store_id   = <store>
  AND c.status = '1'

-- getCategories($parent_id)  (con trực tiếp)
SELECT * FROM oc_category c
LEFT JOIN oc_category_description cd ON (c.category_id = cd.category_id)
LEFT JOIN oc_category_to_store c2s   ON (c.category_id = c2s.category_id)
WHERE c.parent_id = <parent_id>
  AND cd.language_id = <lang>
  AND c2s.store_id   = <store>
  AND c.status = '1'
ORDER BY c.sort_order, LCASE(cd.name)
```

`getCategory()` trả `$query->row` — nếu không có dòng thì `row` là `[]` (falsy) ⇒ controller trả 404.

### 4.3 Product count của category con

```php
$filter_data = ['filter_category_id' => $result['category_id'], 'filter_sub_category' => false];
$name = $result['name'] . ($this->config->get('config_product_count') ? ' (' . getTotalProducts($filter_data) . ')' : '');
```

⇒ đếm **chỉ sản phẩm trực tiếp** trong category con (không cộng con cháu). Mỗi category con = 1 query đếm
(N+1; với cây lớn là vấn đề hiệu năng).

### 4.4 Lọc theo category (kể cả sub-category)

Nhánh `filter_category_id` của `getProducts`:

```sql
FROM oc_category_to_store c2s
LEFT JOIN oc_category_path cp
       ON (cp.category_id = c2s.category_id AND c2s.store_id = <store>)      -- khi filter_sub_category = true
LEFT JOIN oc_product_to_category p2c
       ON (p2c.category_id = cp.category_id)                                  -- hoặc (p2c.category_id = c2s.category_id AND c2s.store_id=<store>)
LEFT JOIN oc_product_to_store p2s ON (p2s.product_id = p2c.product_id AND p2s.store_id = <store>)
LEFT JOIN oc_product p ON (p.product_id = p2s.product_id AND p.status='1' AND p.date_available <= NOW())
...
WHERE pd.language_id = <lang>
  AND cp.path_id = <category_id>          -- sub-category
  -- hoặc
  AND p2c.category_id = <category_id>     -- chỉ category đó
```

⇒ `filter_sub_category = true` dùng `cp.path_id = <id>`: lấy mọi sản phẩm thuộc category đó **hoặc bất kỳ
category con/cháu nào** (vì mọi category con đều có dòng `path_id = tổ tiên`).

**Lưu ý:** `product/category` **luôn** truyền `filter_sub_category => false` — nghĩa là trang category
**chỉ hiện sản phẩm trực tiếp**, không gộp con. Chỉ `product/search` mới dùng `sub_category` từ query string.

### 4.5 Filters (thuộc tính lọc)

`getFilters($category_id)`:

```sql
SELECT filter_id FROM oc_category_filter WHERE category_id = <id>
-- rồi:
SELECT DISTINCT f.filter_group_id, fgd.name, fg.sort_order
FROM oc_filter f
LEFT JOIN oc_filter_group fg ON (f.filter_group_id = fg.filter_group_id)
LEFT JOIN oc_filter_group_description fgd ON (fg.filter_group_id = fgd.filter_group_id)
WHERE f.filter_id IN (<ids>) AND fgd.language_id = <lang>
GROUP BY f.filter_group_id ORDER BY fg.sort_order, LCASE(fgd.name)
-- rồi cho mỗi group:
SELECT DISTINCT f.filter_id, fd.name FROM oc_filter f
LEFT JOIN oc_filter_description fd ON (f.filter_id = fd.filter_id)
WHERE f.filter_id IN (<ids>) AND f.filter_group_id = <gid> AND fd.language_id = <lang>
ORDER BY f.sort_order, LCASE(fd.name)
```

Trả `[{filter_group_id, name, sort_order, filter: [{filter_id, name}]}]`.

**Lọc sản phẩm theo filter** (`filter` = csv `filter_id`):

```php
$filters = explode(',', $data['filter_filter']);
foreach ($filters as $filter_id) $implode[] = (int)$filter_id;
$sql .= " AND pf.filter_id IN (" . implode(',', $implode) . ")";
```

⇒ **OR trong tập filter** (sản phẩm khớp **ít nhất 1** filter), không phải AND.
Join thêm `LEFT JOIN oc_product_filter pf ON (pf.product_id = p2s.product_id)`.

**Lưu ý:** `product/category` **không** gọi `getFilters()` ⇒ không có UI filter trong controller này;
`filter` chỉ được truyền qua nếu client tự gửi.

### 4.6 Cây category trong search

`product/search` dựng **3 cấp**:

```php
$categories_1 = getCategories(0);
foreach ($categories_1 as $category_1) {
    $categories_2 = getCategories($category_1['category_id']);
    foreach ($categories_2 as $category_2) {
        $level_3_data[] = ['category_id'=>..., 'name'=>..., 'children'=> getCategories($category_2['category_id'])];
    }
    $data['categories'][] = ['children' => $level_2_data] + $category_1;
}
```

⇒ 1 + N + N×M query. Cấp 4 trở đi **không** hiện.

---

## 5. Search (`product/search`)

### 5.1 Tham số

| GET | Mặc định | Kiểu |
|---|---|---|
| `search` | `''` | string (đã htmlspecialchars) |
| `description` | `''` | truthy ⇒ tìm cả description |
| `tag` | `''` | string |
| `category_id` | `0` | int |
| `sub_category` | `0` | **string, không cast** (dùng `!empty`) |
| `sort` | `sort_order` | string |
| `order` | `asc` | string |
| `page` | `1` | int |
| `limit` | `config_pagination` | int nếu `(int)` khác 0 |

### 5.2 Thuật toán khớp (chính xác)

Chỉ chạy khi `$filter_search || $filter_tag`. Trong controller:

```php
'filter_tag' => $filter_tag ? $filter_tag : $filter_search,
```

⇒ **Search thường cũng tìm trong tag** (vì `filter_tag` được gán = `search`).

SQL sinh ra (nhánh `filter_search || filter_tag`):

```php
$sql .= " AND (";
if ($filter_search) {
    $words = explode(' ', trim(preg_replace('/\s+/', ' ', $filter_search)));
    $words = array_filter($words);                       // bỏ phần tử rỗng
    foreach ($words as $word) $implode[] = "pd.name LIKE '" . escape('%'.$word.'%') . "'";
    if ($implode) $sql .= " (" . implode(" OR ", $implode) . ")";

    if ($filter_description) $sql .= " OR pd.description LIKE '" . escape('%'.$filter_search.'%') . "'";
}
if ($filter_search && $filter_tag) $sql .= " OR ";
if ($filter_tag) {
    $words = explode(' ', trim(preg_replace('/\s+/', ' ', $filter_tag)));
    foreach ($words as $word) $implode[] = "pd.tag LIKE '" . escape('%'.$word.'%') . "'";
    if ($implode) $sql .= " (" . implode(" OR ", $implode) . ")";
}
if ($filter_search) {
    $sql .= " OR LCASE(p.model) = '" . escape(strtolower($filter_search)) . "'"
          . " OR pc.value LIKE '" . escape($filter_search . '%') . "'";
}
$sql .= ")";
```

**Ngữ nghĩa:**

| Thành phần | Toán tử | Khớp |
|---|---|---|
| `pd.name` | LIKE `%word%` cho **từng từ**, nối bằng **OR** | tên chứa bất kỳ từ nào |
| `pd.description` | LIKE `%<toàn bộ chuỗi search>%` | **chỉ** khi `description` truthy; dùng nguyên chuỗi, không tách từ |
| `pd.tag` | LIKE `%word%` từng từ, OR | **cột không tồn tại** (D-16) |
| `p.model` | `LCASE(model) = lower(search)` | **khớp chính xác toàn chuỗi** model |
| `pc.value` | LIKE `search%` | prefix của bất kỳ `product_code.value` (SKU/EAN/... trong bảng `identifier`) |

Toàn bộ được bọc `AND ( ... )` nên **OR nội bộ**, AND với các điều kiện khác (store/status/language/category/manufacturer).

**Chuẩn hoá keyword:** chỉ `trim` + gộp khoảng trắng (`preg_replace('/\s+/', ' ')`), tách theo space, bỏ token rỗng.
**Không** lower-case keyword cho name/tag (phụ thuộc collation MySQL, mặc định `utf8mb4_general_ci` ⇒ không phân biệt hoa thường).
**Không** hỗ trợ `+`/`-`/`"`/wildcard của người dùng (`%` và `_` trong keyword **sẽ** hoạt động như wildcard — D-17).

### 5.3 Lịch sử search

```php
if (isset($_GET['search']) && $this->config->get('config_customer_search')) {
    $this->load->model('account/search');
    $search_data = [
        'keyword'      => $filter_tag ?: $filter_search,
        'description'  => $filter_description,
        'category_id'  => $filter_category_id,
        'sub_category' => $filter_sub_category,
        'products'     => $product_total,          // tổng kết quả
        'customer_id'  => $this->customer->isLogged() ? $this->customer->getId() : 0,
        'ip'           => oc_get_ip()
    ];
    $this->model_account_search->addSearch($search_data);
}
```

Bảng `customer_search(store_id, language_id, customer_id, keyword, category_id, sub_category, description, products, ip, date_added)`.
Chỉ ghi khi có `search` trên URL (search theo `tag` thuần **không** ghi) và `config_customer_search = 1` (mặc định **0**).

### 5.4 Hiển thị

- Title: `heading_title` + `' - ' + search` nếu có `search`; hoặc `heading_title + ' - ' + heading_tag + tag`.
  (`heading_tag` = `'Tag - '` ⇒ chuỗi thành "Search - Tag - <tag>` — thiếu space).
- `$data['products']` rỗng nếu **không** có `search` và **không** có `tag`; khi đó `sorts`, `limits`,
  `pagination`, `results` **không được set** ⇒ template phải chịu được biến undefined.
- Empty result: template hiện `text_no_results` = "There is no product that matches the search criteria."
- `$data['categories']` (cây 3 cấp) **luôn** được dựng, kể cả khi không search.

---

## 6. Manufacturer

### 6.1 `product/manufacturer` (danh sách)

1. Nếu có `manufacturer_id` ⇒ `return load->controller('product/manufacturer.info')`.
2. `getManufacturers()` — **không truyền filter**:

```sql
SELECT * FROM oc_manufacturer m
LEFT JOIN oc_manufacturer_description md ON (m.manufacturer_id = md.manufacturer_id)
LEFT JOIN oc_manufacturer_to_store m2s   ON (m.manufacturer_id = m2s.manufacturer_id)
WHERE m2s.store_id = <store> AND md.language_id = <lang>
ORDER BY name ASC
```

3. Nhóm theo ký tự đầu:

```php
if (is_numeric(oc_substr($result['name'], 0, 1))) $key = '0 - 9';
else $key = oc_substr(oc_strtoupper($result['name']), 0, 1);
```

⇒ key là `'0 - 9'` hoặc 1 ký tự **uppercase** (mb). `$data['categories'][$key] = ['name'=>$key, 'href'=>..., 'manufacturer'=>[...]]`.
Thứ tự nhóm = thứ tự xuất hiện (name ASC ⇒ '0 - 9' đứng đầu vì `'0'` < chữ).

4. View `product/manufacturer_list`.

**Lưu ý:** `manufacturer.status` **không** được kiểm tra trong `getManufacturer(s)` (D-18) — hãng bị disable
vẫn hiện.

### 6.2 `product/manufacturer.info`

1. Có `product_id` ⇒ delegate `product/product`.
2. `manufacturer_id = (int)($_GET['manufacturer_id'] ?? 0)`; `getManufacturer()` rỗng ⇒ **404**.
3. Title = `manufacturer.name` (không dùng meta_title của manufacturer_description).
4. `getProducts(['filter_manufacturer_id' => $id, 'sort','order','start','limit'])`.
5. Sort/limit/pagination/canonical/prev/next giống category.
6. View `product/manufacturer_info`.

`getManufacturer()`:

```sql
SELECT * FROM oc_manufacturer m
LEFT JOIN oc_manufacturer_description md ON (m.manufacturer_id = md.manufacturer_id)
LEFT JOIN oc_manufacturer_to_store m2s   ON (m.manufacturer_id = m2s.manufacturer_id)
WHERE m.manufacturer_id = <id> AND m2s.store_id = <store> AND md.language_id = <lang>
```

---

## 7. Specials (`product/special`)

1. Có `product_id` ⇒ delegate `product/product`.
2. `getSpecials(['sort','order','start','limit'])`:

```sql
SELECT *, p.price, ps.price AS special, <discount>, <reward>, <review>
FROM (
    SELECT DISTINCT * FROM oc_product_discount
    WHERE customer_group_id = <cg>
      AND quantity = '1'
      AND ((date_start='0000-00-00' OR date_start < NOW())
       AND (date_end  ='0000-00-00' OR date_end  > NOW()))
    GROUP BY product_id
    ORDER BY priority ASC
) ps
LEFT JOIN oc_product_to_store p2s ON (ps.product_id = p2s.product_id)
LEFT JOIN oc_product p            ON (p2s.product_id = p.product_id)
LEFT JOIN oc_product_description pd ON (p.product_id = pd.product_id)
WHERE p2s.store_id = <store>
  AND pd.language_id = <lang>
  AND p.status = '1'
  AND p.date_available <= NOW()
```

3. `getTotalSpecials()` — cùng điều kiện, `COUNT(ps.product_id)`.
4. Sort: xem D-10 (`price` không sort được).
5. View `product/special`; empty ⇒ `text_no_results` = "There are no special offer products to list."

**Định nghĩa "special" của storefront = có ít nhất 1 dòng `product_discount` với `quantity = 1` còn hiệu lực
cho customer group hiện tại.** Không có khái niệm special riêng.

---

## 8. Reviews

### 8.1 Hiển thị (`product/review` + `product/review.list`)

`index()`:

- `product_id` từ GET (0 nếu thiếu).
- `$data['list'] = $this->getList()`.
- `review_guest = customer->isLogged() || config_review_guest`.
- `customer` = `firstName . ' ' . lastName` nếu logged, else `''`.
- `review_token = session.review_token = oc_token(32)`.
- Captcha: chỉ khi extension captcha đang bật **và** `'review' ∈ config_captcha_page` (mặc định **có**).
- Render `product/review` (thiếu file; thực tế có `review_form.html`).

`getList()`:

- `limit = 5` **hard-code**.
- `getReviewsByProductId($product_id, ($page-1)*5, 5)`:

```sql
SELECT r.author, r.rating, r.text, r.date_added
FROM oc_review r
LEFT JOIN oc_product p ON (r.product_id = p.product_id)
LEFT JOIN oc_product_description pd ON (p.product_id = pd.product_id)
WHERE r.product_id = <id>
  AND p.date_available <= NOW()
  AND p.status = '1'
  AND r.status = '1'
  AND pd.language_id = <lang>
ORDER BY r.date_added DESC
LIMIT <start>, 5
```

- `getTotalReviewsByProductId()` — cùng điều kiện, COUNT.
- `text = nl2br(review.text)`, `date_added = date(date_format_short, strtotime(...))`.
- Pagination URL: `product/review.list&product_id=<id>&page=<page>` (cùng bug D-11).
- **Rating hiển thị trên product page** lấy từ `product.rating` (cột cache), **không** tính lại từ review.
  `product.reviews` = COUNT review `status=1` (subquery).

### 8.2 Gửi review (`product/review.write`)

Thứ tự kiểm tra (mỗi lỗi ghi vào `$json['error'][<key>]`, **không return sớm** — nhiều lỗi cùng lúc):

| # | Điều kiện | Key | Message key |
|---|---|---|---|
| 1 | `$_GET['review_token']` khác `session.review_token` | `error.warning` | `error_token` = "Warning: Review token invalid!" |
| 2 | `config_review_status` = 0 | `error.warning` | `error_status` = "Reviews are disabled!" |
| 3 | `getProduct($product_id)` rỗng | `error.warning` | `error_product` = "Warning: Product could not be found!" |
| 4 | `!oc_validate_length(author, 3, 25)` | `error.author` | `error_author` = "Review Name must be between 3 and 25 characters!" |
| 5 | `!oc_validate_length(text, 25, 1000)` | `error.text` | `error_text` = "Review Text must be between 25 and 1000 characters!" |
| 6 | `rating < 1 || rating > 5` | `error.rating` | `error_rating` = "Please select a review rating!" |
| 7 | `!logged && !config_review_guest` | `error.warning` | `error_login` = "You must login to review the product!" |
| 8 | `logged && config_review_purchased && !getTotalOrdersByProductId($product_id)` | `error.purchased` | `error_purchased` = "You must have purchased this product before you can write a review!" |
| 9 | captcha (nếu bật cho page `review`) trả chuỗi lỗi | `error.captcha` | message từ extension |

**Thứ tự ghi đè `error.warning`:** 1 → 2 → 3 → 7 (các bước sau ghi đè bước trước). Nếu nhiều lỗi warning,
chỉ lỗi **cuối** còn lại.

Nếu `!$json`: `addReview($product_id, $request->post)`:

```sql
INSERT INTO oc_review SET author = '<author>', customer_id = <customer->getId()>,
       product_id = <id>, text = '<text>', rating = <rating>,
       date_added = NOW(), date_modified = NOW()
```

- **`status` không được set** ⇒ lấy DEFAULT `0` ⇒ review **luôn ở trạng thái chờ duyệt**.
- `customer_id` = 0 nếu guest.
- Success message: `text_success` = "Thank you for your review. It has been submitted to the webmaster for approval."
- Response: `Content-Type: application/json`, body `{"success":"..."}` hoặc `{"error":{...}}`.

> **D-19:** `$required = ['author','text','rating']; $post_info = $this->request->post + $required;`
> — đây là **list** (key 0,1,2), không phải map. Nếu client không POST một trong 3 field ⇒
> `$post_info['author']` undefined ⇒ `ErrorException` (do `set_error_handler` ném lỗi) ⇒ HTTP 500
> thay vì lỗi validate. Rebuild phải dùng `['author'=>'', 'text'=>'', 'rating'=>0]`.

### 8.3 Rating aggregation

- `product.rating` là cột cache (admin cập nhật khi duyệt review) — storefront **chỉ đọc**.
- `product.reviews` = số review `status=1` (subquery `$statement['review']`).
- `text_reviews` = `'%s reviews'`, `tab_review` = `'Reviews (%s)'`.

---

## 9. Compare (session-based)

### 9.1 Lưu trữ

`session.data['compare']` = mảng **indexed** các `product_id` (không phải assoc).

### 9.2 `product/compare.add` (POST `product_id`)

```php
if (!isset($session['compare'])) $session['compare'] = [];
$product_id = (int)($_POST['product_id'] ?? 0);
$product_info = getProduct($product_id);
if (!$product_info) $json['error'] = error_product;      // "Warning: Product could not be found!"
if (!$json) {
    $key = array_search($product_info['product_id'], $session['compare']);
    if ($key !== false) unset($session['compare'][$key]);   // xoá để thêm lại vào cuối
    if (count($session['compare']) >= 4) array_shift($session['compare']);  // giữ tối đa 4
    $session['compare'][] = $product_info['product_id'];
    $json['success'] = sprintf(text_success, url(product/product&product_id=..), name, url(product/compare));
    $json['total']   = sprintf(text_compare, count($session['compare']));
}
```

**Quy tắc:** tối đa **4** sản phẩm; thêm sản phẩm thứ 5 ⇒ **đẩy sản phẩm cũ nhất ra** (FIFO).
Thêm lại sản phẩm đã có ⇒ chuyển xuống cuối (không nhân đôi).
`text_success` = `'Success: You have added <a href="%s">%s</a> to your <a href="%s">product comparison</a>!'`
`text_compare` = `'Product Compare (%s)'`.

### 9.3 `product/compare` (index)

1. Khởi tạo `session.compare = []` nếu chưa có.
2. Nếu có `$_GET['remove']`:

```php
$key = array_search($_GET['remove'], $session['compare']);   // so sánh LỎNG (==)
if ($key !== false) { unset($session['compare'][$key]); $session['success'] = text_remove; }
$this->response->redirect(url('product/compare'), true);     // 302, URL tuyệt đối
```

3. `$data['success']` = flash `session.success` rồi `unset`.
4. Với mỗi `product_id` trong session: `getProduct()`; nếu rỗng ⇒ `unset($session['compare'][$key])`.
5. Build `$data['products'][$product_id]`:

| Key | Nguồn |
|---|---|
| `description` | strip_tags + cắt `config_product_description_length` |
| `thumb` | resize hoặc `''` |
| `price`, `special` | §2.5 |
| `manufacturer` | tên hãng hoặc `''` |
| `availability` | stock status (§2.6, có D-12) |
| `minimum` | `minimum ?: 1` |
| `rating` | `(int)product.rating` |
| `reviews` | `sprintf(text_reviews, reviews)` = "Based on %s reviews." |
| `weight` | `weight->format(weight, weight_class_id, decimal_point, thousand_point)` |
| `length`,`width`,`height` | `length->format(..., length_class_id, ...)` |
| `attribute` | map `attribute_id => text` |
| `href` | `product/product&product_id=<id>` |
| `remove` | `product/compare&remove=<id>` |
| + toàn bộ cột product | |

6. `$data['attribute_groups'][group_id] = ['name'=>..., 'attribute'=>[attr_id => ['name'=>...]]]` — **hợp** các
   attribute của mọi sản phẩm trong compare (để render hàng).
7. `$data['review_status']`, `$data['currency']`, `cart_add = checkout/cart.add`, `cart = common/cart.info`.
8. View `product/compare`; empty ⇒ `text_no_results` = "You have not chosen any products to compare."

**Bảo mật:** `remove` không kiểm tra quyền — bất kỳ ai có session đó cũng xoá được (chấp nhận được vì
session-scoped). So sánh lỏng (`==`) có thể khớp sai (`'4abc' == 4`).

---

## 10. Related (`product/related`)

```php
$product_id = (int)($_GET['product_id'] ?? 0);
$results = $this->model_catalog_product->getRelated($product_id);
```

```sql
SELECT DISTINCT *, pd.name AS name, p.image, <discount>, <special>, <reward>, <review>
FROM oc_product_related pr
LEFT JOIN oc_product_to_store p2s ON (p2s.product_id = pr.product_id AND p2s.store_id = <store>)
LEFT JOIN oc_product p            ON (p.product_id = pr.related_id AND p.status='1' AND p.date_available <= NOW())
LEFT JOIN oc_product_description pd ON (p.product_id = pd.product_id)
WHERE pr.product_id = <id> AND pd.language_id = <lang>
```

**Quy tắc:** quan hệ 1 chiều theo `product_related(product_id, related_id)`. Không giới hạn số lượng,
không phân trang, không sắp xếp (thứ tự do DB trả về).

> **D-20:** join `p2s` dùng `pr.product_id` (sản phẩm **gốc**) thay vì `pr.related_id` ⇒ điều kiện store
> áp lên sản phẩm gốc, **không** lên sản phẩm liên quan. Sản phẩm related thuộc store khác vẫn có thể lọt vào.
> Ngoài ra controller `product/related` **không** `load->model('catalog/product')` — nó dựa vào việc
> controller cha (`product/product`) đã load. Gọi trực tiếp `?route=product/related` ⇒ fatal error.

Controller trả **HTML fragment** `product/related` (không phải trang đầy đủ), được nhúng vào product page
qua `$data['related']`.

---

## 11. CMS: topic / article / comment

### 11.1 `cms/topic` (blog listing)

**Tham số:** `search`, `tag`, `topic_id`, `author`, `sort` (default `date_added`), `order` (default `desc`), `page`.
Nếu có `article_id` ⇒ `return load->controller('cms/article')` (**controller không tồn tại** — D-02).

**Topic hiện tại:**

```php
$topic_info = $this->model_cms_topic->getTopic($filter_topic_id);
```

```sql
SELECT DISTINCT * FROM oc_topic t
LEFT JOIN oc_topic_description td ON (t.topic_id = td.topic_id)
LEFT JOIN oc_topic_to_store t2s   ON (t.topic_id = t2s.topic_id)
WHERE t.topic_id = <id> AND td.language_id = <lang> AND t2s.store_id = <store> AND t.status = '1'
```

`getTopic(0)` ⇒ rỗng ⇒ trang "Blog" tổng (heading = `heading_title` = "Blog", description = `''`).
Nếu có topic: title/description/keywords lấy từ `td.meta_*`, heading = `td.name`, description = html decoded.

**Articles:**

```sql
SELECT * FROM oc_article a
LEFT JOIN oc_article_description ad ON (a.article_id = ad.article_id)
LEFT JOIN oc_article_to_store a2s   ON (a.article_id = a2s.article_id)
WHERE ad.language_id = <lang> AND a2s.store_id = <store> AND a.status = '1'
  [AND ( (ad.name LIKE '%w%' OR ...) OR ad.description LIKE '%<search>%' OR (ad.tag LIKE '%w%' OR ...) )]
  [AND a.topic_id = <topic_id>]
  [AND a.author = '<author>']           -- so sánh CHÍNH XÁC, không LIKE
ORDER BY a.<rating|date_added> <ASC|DESC>
LIMIT <start>, <limit>
```

- `filter_search` áp dụng cho `ad.name` (từng từ, OR), `ad.description` (nguyên chuỗi),
  `ad.tag` (từng từ) — **`article_description.tag` cũng không tồn tại** trong schema (chỉ có
  `name, description, image, meta_*`). ⇒ search blog cũng lỗi SQL (D-16 mở rộng).
- `filter_tag` **được truyền vào nhưng model bỏ qua** ⇒ lọc theo tag là no-op (D-21).
- `filter_author` so sánh `=` chính xác với `article.author` (không phải `customer_id`).
- `sort` whitelist: `rating`, `date_added`; ngoài whitelist ⇒ `date_added`.
- `order` chỉ nhận đúng chuỗi `'DESC'` (case-sensitive) ⇒ `order=desc` (chữ thường) ⇒ ASC (D-09 mở rộng).

**Dữ liệu mỗi article:**

| Key | Nguồn |
|---|---|
| `description` | strip_tags + decode, cắt `config_article_description_length` (600) + `'..'` |
| `image` | `config_url . 'image/' . ad.image` nếu file tồn tại, else `''` (**không resize**) |
| `filter_author` | url `cms/topic&author=<article.author>&<url>` |
| `comment_total` | `getTotalComments(article_id, ['parent_id'=>0])` |
| `date_added` | `date(date_format_short, strtotime(...))` |
| `href` | `cms/topic&article_id=<id>&<url>` |
| + cột article | `article_id, topic_id, author, rating, status, date_added, date_modified` |

**Khác:**

- `$limit = config_pagination` — **không** nhận `limit` từ GET.
- `$data['topics'] = getTopics()` — tất cả topic `status=1` của store, `ORDER BY t.sort_order DESC`.
- `sorts` cố định 4 mục: `date_added-ASC`, `date_added-desc`, `rating-ASC`, `rating-desc`
  (chú ý `value` dùng `ASC`/`desc` lẫn lộn).
- canonical/prev/next giống category.
- View `cms/topic`.

### 11.2 `cms/comment` (bình luận bài viết)

**`index()`** (fragment, nhúng vào article page):

- `article_id` (0 nếu thiếu), `sort`/`order` chỉ đọc khi `$_GET['route'] === 'cms/comment'`, `page`.
- `session.comment_token = oc_token(32)` — **sinh mới mỗi lần render** (không lưu `$data` trực tiếp, chỉ nhúng vào URL).
- `$data['logged']`, `$data['login']` = `account/login&page=<page>&redirect=<urlencode(cms/blog.info&article_id=<id>)>`
  (route `cms/blog.info` **không tồn tại** — D-22).
- `comment_add` = `cms/comment.add&article_id=..&comment_token=..`
- `like` = `cms/comment.rate&article_id=..&rate=1&comment_token=..`
- `dislike` = `cms/comment.rate&article_id=..&rate=0&comment_token=..`
- `$data['list'] = load->controller('cms/comment.getList')`
- `sorts`: 4 mục `date_added-ASC|desc`, `rating-ASC|desc` → link `cms/comment.list&article_id=..&sort=..&order=..`
- Captcha: chỉ khi `'comment' ∈ config_captcha_page` (mặc định **không**).
- View `cms/comment`.

**`getList()`**:

```php
$filter_data = ['parent_id' => 0, 'sort' => $sort, 'order' => $order, 'start' => ($page-1)*5, 'limit' => 5];
$results = $this->model_cms_article->getComments($article_id, $filter_data);
```

```sql
SELECT * FROM oc_article_comment
WHERE article_id = <id> [AND customer_id = <cid>] AND parent_id = <pid> AND status = '1'
ORDER BY <rating|date_added> <ASC|DESC>
LIMIT <start>, 5
```

Mỗi comment:

| Key | Nguồn |
|---|---|
| `comment` | `nl2br(comment)` |
| `date_added` | `date(date_format_short, ...)` |
| `like` | `cms/comment.rate&article_id=..&article_comment_id=<id>&comment_token=..&rate=1` |
| `dislike` | ... `&rate=0` |
| `reply` | `cms/comment.reply&article_id=..&parent_id=<id>` |
| `reply_add` | `cms/comment.add&article_id=..&parent_id=<id>&comment_token=..` |
| `reply_total` | `getTotalComments(article_id, ['parent_id' => <id>])` |
| + cột comment | `article_comment_id, article_id, parent_id, customer_id, author, rating, ip, status, date_added` |

- `limit = 5` hard-code.
- Pagination URL chứa `&customer_token=<session.customer_token>` — key này **không tồn tại** trong session
  của domain này (D-23) ⇒ warning + URL rác.
- `refresh` = `cms/comment.list&article_id=..&page=..` (dùng cho nút refresh AJAX).
- View `cms/comment_list`.

**`getReplies()`** (`cms/comment.reply`):

- `parent_id` (0 nếu thiếu), `page`, `limit = 5`, `sort = date_added`, `order = ASC` (cố định).
- `next` = `cms/comment.reply&article_id=..&parent_id=..&page=<page+1>` nếu `page*5 < reply_total`, else `''`.
- View `cms/comment_reply`.

**`add()`** (POST):

| # | Điều kiện | Key | Message |
|---|---|---|---|
| 1 | `comment_token` GET ≠ `session.comment_token` | `error.warning` | `error_token` |
| 2 | `!customer->isLogged()` | `error.warning` | `error_login` |
| 3 | `getArticle($article_id)` rỗng | `error.warning` | `error_article` |
| 4 | `!oc_validate_length(author, 3, 25)` | `error.author` | `error_author` |
| 5 | `!oc_validate_length(comment, 2, 1000)` | `error.comment` | `error_comment` |
| 6 | interval: comment gần nhất của **customer** trong **article** + `config_comment_interval` phút ≥ now | `error.warning` | `sprintf(error_interval, minutes)` |
| 7 | captcha (nếu bật cho `comment`) | `error.captcha` | từ extension |
| 8 | `config_comment_status = 0` | `error.warning` | `error_status` |

**Lưu ý:** text `error_comment` = "Comment must be between 25 and 1000 characters!" nhưng code kiểm tra **2..1000**
(mâu thuẫn message vs rule — D-24).

**Duyệt tự động (moderation):**

```php
$spam = $this->model_cms_antispam->getSpam($post_info['comment']);

if ($this->customer->isCommenter()) {          // customer.commenter = 1
    $status = 1;
} elseif ($this->config->get('config_comment_approve') && !$spam) {
    $status = 1;
} else {
    $status = 0;
}
```

Anti-spam:

```sql
SELECT COUNT(*) AS total FROM oc_antispam
WHERE '<comment đã bỏ khoảng trắng>' LIKE CONCAT('%', keyword, '%')
```

⇒ nếu comment chứa bất kỳ `antispam.keyword` nào ⇒ coi là spam ⇒ `status = 0` (chờ duyệt).

`addComment($article_id, $data)`:

```sql
INSERT INTO oc_article_comment
SET article_id = <id>, parent_id = <pid>, customer_id = <customer->getId()>,
    author = '<author>', comment = '<comment>', ip = '<oc_get_ip()>',
    status = <0|1>, date_added = NOW()
```

+ `cache->delete('comment')`.

Response: `{success: text_success}` nếu `status=1` ("Success: Thank you for your comment!"),
`{success: text_queue}` nếu `status=0` ("Success: Your comment has been added to our moderation queue!").

**`rate()`** (GET `article_id`, `article_comment_id`, `rate`, `comment_token`):

| # | Điều kiện | Key |
|---|---|---|
| 1 | token sai | `error` (string) |
| 2 | chưa login | `error` |
| 3 | article không tồn tại | `error` |
| 4 | `article_comment_id != 0` và comment không tồn tại (`status=1`) | `error` |

Nếu OK:

```php
deleteRating($article_id, $article_comment_id);          // xoá vote cũ của customer này
addRating($article_id, $article_comment_id, $rating);    // rating = (bool)$_GET['rate']
$like = $dislike = 0;
foreach (getRatings($article_id, $article_comment_id) as $r) {
    if ($r['rating'] == 1) $like = $r['total'];
    if ($r['rating'] == 0) $dislike = $r['total'];
}
if (!$article_comment_id) editRating($article_id, $like - $dislike);                    // article.rating
else                      editCommentRating($article_id, $article_comment_id, $like - $dislike); // article_comment.rating
```

- `rate` = `'0'` ⇒ `(bool)'0'` = **false** ⇒ dislike; `'1'` ⇒ like.
- Một customer chỉ có **1 vote** cho mỗi target (delete-then-insert).
- `article.rating` / `article_comment.rating` = **hiệu số** like − dislike (có thể âm).
- `deleteRating` lọc theo `customer_id` ⇒ với guest (`customer_id = 0`) mọi guest dùng chung 1 "phiếu";
  nhưng `rate()` bắt buộc login nên không xảy ra.

> **D-25:** `getRatings($article_id, 0)` **không** lọc `article_comment_id` (vì `if ($article_comment_id)` false)
> ⇒ khi rate bài viết, `like/dislike` bao gồm **cả** rating của các comment ⇒ `article.rating` bị cộng dồn sai.

---

## 12. Information: contact & GDPR

### 12.1 `information/contact`

`index()`: build `$data` nhưng **không** gọi `setOutput` ⇒ response rỗng (D-07). Dữ liệu dự kiến:

| Key | Nguồn |
|---|---|
| `send` | `information/contact.send` |
| `image` | `tool/image.resize(config_image, thumb_w, thumb_h)` nếu `is_file`, else `''` |
| `store` | `config_name` |
| `address` | `nl2br(config_address)` |
| `map` | `'https://maps.google.com/maps?q=' . urlencode(str_replace("\n", "\s", config_address)) . '&hl=' . config_language . '&t=m&z=15'` |
| `captcha` | nếu extension captcha bật **và** `'contact' ∈ config_captcha_page` (mặc định **có**) |

Template `information/contact.html` còn dùng `config_image`, `config_name`, `config_address`, `config_telephone`,
`config_open`, `config_comment`, `locations[]` — controller **không** set `locations` (D-26), và điều kiện
`{% if not locations %}` bị **đảo** (chỉ render danh sách khi `locations` rỗng).

`send()` (POST `name`, `email`, `enquiry`):

| # | Rule | Key | Message |
|---|---|---|---|
| 1 | `oc_validate_length(name, 3, 32)` | `error.name` | "Name must be between 3 and 32 characters!" |
| 2 | `oc_validate_email(email)` | `error.email` | "E-Mail Address does not appear to be valid!" |
| 3 | `oc_validate_length(enquiry, 10, 3000)` | `error.enquiry` | "Enquiry must be between 10 and 3000 characters!" |
| 4 | captcha (nếu bật cho `contact`) | `error.captcha` | từ extension |

Nếu OK ⇒ tạo **task** (không gửi mail trực tiếp):

```php
$task_data = [
    'code'   => 'mail_alert',
    'action' => 'task/system/mail',
    'args'   => [
        'to'       => config_email,
        'from'     => config_email,
        'reply_to' => $post_info['email'],
        'sender'   => html_entity_decode($post_info['name']),
        'subject'  => html_entity_decode(sprintf(email_subject, $post_info['name'])),  // 'Enquiry %s'
        'content'  => $post_info['enquiry']
    ]
];
$this->model_setting_task->addTask($task_data);
$json['redirect'] = url('information/contact.success', '', true);   // route KHÔNG tồn tại (D-27)
```

`token()`: set `session.register_token = oc_token(26)`, trả `{"token":"<26 hex>"}`.
(Đoạn `if ($this->customer->isLogged()) { }` rỗng — dead code.)

### 12.2 `information/gdpr`

`index()`:

1. `$info = getInformation((int)config_gdpr_id)`; **rỗng ⇒ 404**. Mặc định `config_gdpr_id = 0` ⇒ **luôn 404**
   trên cài đặt mới (D-06).
2. `$data`: `action = information/gdpr.action`, `title = info.title`,
   `gdpr = information/information&information_id=<id>`, `email = customer->getEmail()`,
   `store = config_name`, `limit = config_gdpr_limit`, `cancel = account/account`.
3. View `information/gdpr`.

`action()` (POST `email`, `action`):

| # | Rule | Key | Message |
|---|---|---|---|
| 1 | `oc_validate_email(email)` | `error.email` | "E-Mail Address does not appear to be valid!" |
| 2 | `action ∈ ['export','remove']` | `error.action` | "You must select a valid GDPR action!" |

Nếu OK:

```php
$status = true;
foreach ($this->model_account_gdpr->getGdprsByEmail($email) as $result) {
    if ($result['action'] == $action) { $status = false; break; }   // đã có request cùng loại
}
if ($status) $this->model_account_gdpr->addGdpr(oc_token(32), $email, $action);
$json['success'] = text_success;   // "Success: An email has been sent to your email address!"
```

⇒ **luôn trả success**, kể cả khi bị dedupe (không tiết lộ email có tồn tại hay không — chủ ý bảo mật).

`success()` (GET `code`):

1. `getGdprByCode($code)`; rỗng ⇒ **404**.
2. Nếu `gdpr.status == 0` ⇒ `editStatus(gdpr_id, 1)` (đánh dấu đã xác thực).
3. Message: `action == 'export'` ⇒ `text_export`; else `sprintf(text_remove, config_gdpr_limit)`.
4. View `common/success` (**thiếu file**).

**State machine GDPR** (theo comment trong controller):

```
EXPORT:  unverified(0) → pending(1) → complete(3)
REMOVE:  unverified(0) → pending(1) → processing(2) → delete(3)
DENY:    unverified(0) → pending(1) → processing(2) → denied(-1)
```

`status` chỉ được set = 1 ở storefront; các trạng thái 2/3/−1 do admin.

---

## 13. SEO URL (`startup/seo_url`)

### 13.1 Bảng dữ liệu

`seo_url(seo_url_id, store_id, language_id, key, value, keyword, sort_order)`

| key | value | keyword (seed) | sort_order |
|---|---|---|---|
| `language` | `en-gb` | `en-gb` | **-2** |
| `route` | `information/information` | `information` | **-1** |
| `route` | `product/product` | `product` | -1 |
| `route` | `product/category` | `catalog` | -1 |
| `route` | `product/manufacturer` | `brands` | -1 |
| `route` | `product/special` | `special` | -1 |
| `route` | `product/search` | `search` | -1 |
| `route` | `product/compare` | `compare` | -1 |
| `route` | `cms/topic` | `cms` | -1 |
| `route` | `information/contact` | `contact` | -1 |
| `route` | `information/sitemap` | `sitemap` | -1 |
| `product_id` | `48` | `ipod-classic` | **1** |
| `manufacturer_id` | `8` | `apple` | **0** |
| `path` | `25_28` | `component/monitor` | **0** |
| `information_id` | `3` | `privacy` | 0 |

`seo_regex(seo_regex_id, key, match, replace, keyword, value, sort_order)`

| key | match (encode) | replace | keyword (decode) | value | sort_order |
|---|---|---|---|---|---|
| `page` | `/^(\d+)$/` | `page-$1` | `/^page-(\d+)$/` | `$1` | 10 |
| `limit` | `/^(\d+)$/` | `limit-$1` | `/^limit-(\d+)$/` | `$1` | 11 |
| `filter` | `/^(\d+)$/` | `filter-$1` | `/^filter-(\d+)$/` | `$1` | 0 |
| `filter` | `^/(\d+),(\d+)$/` | `filter-$1-$2` | `/^filter-(\d+)-(\d+)$/` | `$1,$2` | 0 |
| `customer_token` | `/^(\s+)$/` | `customer-token-$1` | `/^customer-token-(\s+)$/` | `$1` | 0 |

### 13.2 Bật/tắt

Toàn bộ cơ chế **chỉ chạy khi** `config_seo_url = 1` (mặc định **0**). Nếu tắt: URL luôn dạng
`action.php?route=product/product&product_id=48&language=en-gb`.

### 13.3 Decode (request → `$_GET`)

```
1. Nếu không có $_GET['_route_'] ⇒ return (không làm gì).
2. $parts = explode('/', trim($_GET['_route_'], '/'))
3. Với mỗi $value trong $parts:
   a. getSeoUrlByKeyword($value):
        SELECT DISTINCT * FROM oc_seo_url
        WHERE (keyword = '<v>' OR keyword LIKE '%/<v>')
          AND store_id = <store>
        LIMIT 1
      → nếu có: $_GET[key] = value; unset($parts[$i]); continue (sang phần tử kế tiếp)
   b. ngược lại, duyệt TOÀN BỘ seo_regex:
        if (preg_match($r['keyword'], $value))
            $_GET[$r['key']] = preg_replace($r['keyword'], $r['value'], $value);
            unset($parts[$i]);
            continue;      // ⚠ continue vòng lặp TRONG ⇒ các regex sau vẫn được thử
4. if ($parts) $_GET['route'] = config('action_error')
5. if (!isset($_GET['route'])) $_GET['route'] = config('action_default')
6. if ($parts) $_GET['route'] = config('action_error')     // kiểm tra lặp lại (vô hại)
```

**Precedence:** `seo_url` (khớp tuyệt đối hoặc khớp hậu tố `%/<value>`) **trước**, `seo_regex` **sau**.
Trong `seo_url`, nếu nhiều dòng cùng khớp (`LIMIT 1`, không ORDER BY) ⇒ **không xác định**.

**Ví dụ decode** `/en-gb/catalog/component/monitor/`:

| part | khớp | kết quả |
|---|---|---|
| `en-gb` | `seo_url` keyword `en-gb` | `$_GET['language']='en-gb'` |
| `catalog` | `seo_url` keyword `catalog` | `$_GET['route']='product/category'` |
| `component` | `seo_url` keyword `component` (path 25) | `$_GET['path']='25'` |
| `monitor` | `seo_url` keyword LIKE `%/monitor` → `component/monitor` (path 25_28) | `$_GET['path']='25_28'` (**ghi đè**) |

⇒ **phần tử cuối thắng** cho cùng một key. Đây là cách hỗ trợ keyword nhiều cấp.

`/en-gb/product/ipod-classic/page-2` ⇒ `language=en-gb`, `route=product/product`, `product_id=48`,
`page=2` (qua regex `page`).

**404:** nếu còn phần tử không map được ⇒ `route = error/not_found` ⇒ `Error\NotFound::index()` set
header `HTTP/1.1 404 Not Found` (dùng `$request->server['SERVER_PROTOCOL']`) và render `error/not_found`.

### 13.4 Encode (`Url::link` → rewrite)

`Url::link($route, $args, $js)`:

```php
$url = $this->url . 'index.php?route=' . $route;
if ($args) $url .= '&' . (is_array($args) ? http_build_query($args) : trim($args, '&'));
foreach ($this->rewrite as $rewrite) $url = $rewrite->rewrite($url);
$url = str_replace('%3F', '?', $url);
return $js ? $url : str_replace('&', '&amp;', $url);
```

`SeoUrl::rewrite($link)`:

```
1. parse_url(str_replace('&amp;','&',$link)); dựng lại scheme://host[:port] + path (bỏ '/index.php')
2. parse_str(query)
3. Với mỗi key=>value:
   a. cache nội bộ $this->data["key=value"] ⇒ dùng lại
   b. getSeoUrlByKeyValue(key, value):
        SELECT DISTINCT * FROM oc_seo_url
        WHERE key='<k>' AND value='<v>' AND store_id=<store> AND language_id=<lang>
      → $paths[] = row; unset($query[$key])
   c. nếu có seo_regex cho key: preg_match($r['match'], $value)
      → $paths[] = ['keyword' => preg_replace($r['match'], $r['replace'], $value)] + $r; unset($query[$key])
   d. ngược lại: giữ trong $query
4. array_multisort(sort_order ASC) trên $paths
5. $url .= '/' . keyword cho từng path; $url .= '/'
6. nếu còn $query: $url .= '?' . str_replace('%2F','/', http_build_query($query))
```

**Thứ tự path** = `sort_order` ASC ⇒ `language` (-2) → `route` (-1) → `product_id` (1) / `path` (0).
Ví dụ `product/product&product_id=48&language=en-gb` ⇒ `/en-gb/product/ipod-classic/`.

**Language/store scoping:**

- Encode: `getSeoUrlByKeyValue` lọc **cả** `store_id` **và** `language_id`.
- Decode: `getSeoUrlByKeyword` lọc **chỉ** `store_id` (không lọc language) ⇒ keyword của ngôn ngữ khác
  vẫn decode được (dùng cho chuyển ngôn ngữ).
- `seo_regex` **không** có store/language ⇒ áp dụng toàn cục.

**Query còn lại** được nối sau `?` và `%2F` được trả về `/` (để `path=25_28` không bị encode thành `25%5F28`…
thực tế `_` không bị encode; mục đích là giữ `/` trong keyword).

---

## 14. Layout resolution

### 14.1 Bảng

`layout(layout_id, name)` — seed: 1 Home, 2 Product, 3 Category, 4 Default, 5 Manufacturer, 6 Account,
7 Checkout, 8 Contact, 9 Sitemap, **11** Information, 12 Compare, 13 Search, 14 Blog (không có 10).

`layout_route(layout_route_id, layout_id, store_id, route)` — seed:

| layout_id | route |
|---|---|
| 6 | `account/%` |
| 6 | `information/gdpr` |
| 3 | `product/category` |
| 1 | `common/home` |
| 2 | `product/product` |
| 11 | `information/information` |
| 7 | `checkout/%` |
| 8 | `information/contact` |
| 9 | `information/sitemap` |
| 4 | `''` |
| 5 | `product/manufacturer` |
| 12 | `product/compare` |
| 13 | `product/search` |
| 14 | `cms/topic` |
| 14 | `cms/article` |

`layout_module(layout_module_id, layout_id, code, position, sort_order)` — seed:
`opencart.account` (column_right, layout 6 & 10), `opencart.featured.2` (content_top, layout 1),
`opencart.banner.1` (column_left, layout 3), `opencart.banner.3` (content_top, 1),
`opencart.banner.4` (content_bottom, 1), `opencart.category` (column_left, 3),
`opencart.topic` (column_left, 14).

### 14.2 Thuật toán

```php
public function getLayout(string $route): int {
    $query = $this->db->query("SELECT * FROM oc_layout_route
        WHERE '" . $this->db->escape($route) . "' LIKE `route`
          AND `store_id` = <store>
        ORDER BY `route` DESC LIMIT 1");
    return $query->num_rows ? (int)$query->row['layout_id'] : 0;
}

public function getModules(int $layout_id, string $position): array {
    // SELECT * FROM oc_layout_module WHERE layout_id=<id> AND position='<pos>' ORDER BY sort_order
}
```

**Quy tắc matching:**

1. So khớp bằng `LIKE` **ngược** (`'<route>' LIKE layout_route.route`) ⇒ `route` trong DB là **pattern**
   (`%` = wildcard nhiều ký tự, `_` = 1 ký tự).
2. `ORDER BY route DESC` ⇒ pattern "cụ thể" nhất thắng theo so sánh chuỗi nhị phân.
   `'product/product'` > `'product/%'` (vì `'p'`(0x70) > `'%'`(0x25)) ⇒ route chính xác thắng wildcard.
3. `store_id` phải khớp chính xác ⇒ phải seed layout_route cho từng store (seed chỉ có store 0).

**Hệ quả / lỗi:**

> **D-28:** dòng `route = ''` (layout 4 "Default") **không bao giờ khớp**: `'product/special' LIKE ''` = false.
> ⇒ mọi route không có layout_route riêng (`product/special`, `product/manufacturer.info`, `cms/comment`,
> `information/contact.success`, …) trả `layout_id = 0` ⇒ không có module nào.
> Rebuild: dùng pattern `'%'` cho default, hoặc fallback `layout_id = 4` khi không tìm thấy.

> **D-13:** `getLayout()`/`getModules()` **không được gọi ở bất kỳ đâu** trong `catalog/`. Các controller
> `common/column_left`, `common/column_right`, `common/content_top`, `common/content_bottom`, `common/header`,
> `common/footer`, `common/menu` **không tồn tại**. Toàn bộ cơ chế render layout/module của storefront
> chưa được implement trong snapshot này — mọi controller trong domain đều gọi
> `$this->load->controller('common/column_left')` ⇒ trả `Exception` ⇒ `framework` chuyển sang `error/not_found`.

**Positions** (giá trị hợp lệ của `layout_module.position`): `column_left`, `column_right`, `content_top`,
`content_bottom`. `layout_module.code` = `<extension>.<module>[.<instance_id>]`, ví dụ `opencart.banner.1`.

---

## 15. Bảng validation tổng hợp (regex / giới hạn / error key)

### 15.1 Hàm dùng chung (`system/helper/general.php`)

```php
function oc_token(int $length = 32): string {
    return substr(bin2hex(random_bytes($length)), 0, $length);   // $length ký tự hex
}

function oc_get_ip(): string {
    foreach (['HTTP_CF_CONNECTING_IP','HTTP_X_FORWARDED_FOR','HTTP_X_REAL_IP',
              'HTTP_X_CLIENT_IP','HTTP_CLIENT_IP','HTTP_X_CLUSTER_CLIENT_IP'] as $h) {
        if (array_key_exists($h, $_SERVER)) return trim(explode(',', $_SERVER[$h])[0]);
    }
    return $_SERVER['REMOTE_ADDR'];
}

function oc_strlen(string $s): int { return mb_strlen($s); }
function oc_substr(string $s, int $o, ?int $l = null): string { return mb_substr($s, $o, $l); }
function oc_strtoupper(string $s): string { return mb_strtoupper($s); }
function oc_strtolower(string $s): string { return mb_strtolower($s); }

function oc_validate_length(string $s, int $min, int $max): bool {
    return oc_strlen(trim($s)) >= $min && oc_strlen(trim($s)) <= $max;
}

function oc_validate_email(string $email): bool {
    if (oc_strlen($email) > 96) return false;
    if (oc_strrpos($email, '@') === false) return false;
    if (function_exists('idn_to_ascii')) {
        $local  = oc_substr($email, 0, oc_strrpos($email, '@'));
        $domain = oc_substr($email, oc_strrpos($email, '@') + 1);
        $email  = $local . '@' . idn_to_ascii($domain, IDNA_NONTRANSITIONAL_TO_ASCII, INTL_IDNA_VARIANT_UTS46);
    }
    return filter_var($email, FILTER_VALIDATE_EMAIL);
}

function oc_validate_path(string $keyword): bool {   // dùng cho SEO keyword (admin)
    return !preg_match('/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u', $keyword);
}
```

`oc_token(32)` = 32 ký tự hex (16 byte entropy). `oc_token(26)` = 26 ký tự hex.

### 15.2 Bảng rule theo endpoint

| Endpoint | Field | Rule | Error key | Message (en-gb) |
|---|---|---|---|---|
| `product/review.write` | `review_token` (GET) | `== session.review_token` | `error.warning` | Warning: Review token invalid! |
| | – | `config_review_status = 1` | `error.warning` | Reviews are disabled! |
| | `product_id` | tồn tại trong store+lang+status+date | `error.warning` | Warning: Product could not be found! |
| | `author` | `oc_validate_length(…, 3, 25)` | `error.author` | Review Name must be between 3 and 25 characters! |
| | `text` | `oc_validate_length(…, 25, 1000)` | `error.text` | Review Text must be between 25 and 1000 characters! |
| | `rating` | `1 ≤ r ≤ 5` | `error.rating` | Please select a review rating! |
| | – | `logged || config_review_guest` | `error.warning` | You must login to review the product! |
| | – | `!config_review_purchased || đã mua` | `error.purchased` | You must have purchased this product before you can write a review! |
| | captcha | nếu `'review' ∈ config_captcha_page` | `error.captcha` | (từ extension) |
| `cms/comment.add` | `comment_token` | `== session.comment_token` | `error.warning` | Warning: Comment token invalid! |
| | – | `customer->isLogged()` | `error.warning` | You must login to comment on the article or rate it! |
| | `article_id` | `getArticle()` khác rỗng | `error.warning` | Warning: Article could not be found! |
| | `author` | `oc_validate_length(…, 3, 25)` | `error.author` | Your Name must be between 3 and 25 characters! |
| | `comment` | `oc_validate_length(…, 2, 1000)` | `error.comment` | Comment must be between 25 and 1000 characters! |
| | – | interval (`config_comment_interval` phút) | `error.warning` | Warning: you must wait %s minutes before making another comment! |
| | captcha | nếu `'comment' ∈ config_captcha_page` | `error.captcha` | (từ extension) |
| | – | `config_comment_status = 1` | `error.warning` | Comments are disabled! |
| `cms/comment.rate` | `comment_token` | `== session.comment_token` | `error` | Warning: Comment token invalid! |
| | – | logged | `error` | You must login to comment on the article or rate it! |
| | `article_id` | tồn tại | `error` | Warning: Article could not be found! |
| | `article_comment_id` | nếu ≠ 0: `getComment()` khác rỗng | `error` | Warning: Article comment could not be found! |
| `information/contact.send` | `name` | `oc_validate_length(…, 3, 32)` | `error.name` | Name must be between 3 and 32 characters! |
| | `email` | `oc_validate_email` | `error.email` | E-Mail Address does not appear to be valid! |
| | `enquiry` | `oc_validate_length(…, 10, 3000)` | `error.enquiry` | Enquiry must be between 10 and 3000 characters! |
| | captcha | nếu `'contact' ∈ config_captcha_page` | `error.captcha` | (từ extension) |
| `information/gdpr.action` | `email` | `oc_validate_email` | `error.email` | E-Mail Address does not appear to be valid! |
| | `action` | `in_array($action, ['export','remove'])` | `error.action` | You must select a valid GDPR action! |
| `product/compare.add` | `product_id` | `getProduct()` khác rỗng | `error` | Warning: Product could not be found! |
| `tool/upload` (option `file`) | `upload_token` | `== session.upload_token` | `error` | (language `tool/upload`) |
| | filename | `oc_validate_length(basename(preg_replace('/[^a-zA-Z0-9\.\-\s+]/','',name)), 3, 64)` | `error` | |
| | extension | ∈ `config('upload_type_allowed')` | `error` | |
| | mime | ∈ `config('upload_mime_allowed')` | `error` | |

**Không có regex validation nào cho `search`, `sort`, `order`, `page`, `limit`, `path`, `filter`** ở storefront.
Bảo vệ chỉ dựa vào: `(int)` cast, whitelist mảng `$sort_data`, `db->escape()`, và `Request::clean()`.

---

## 16. Sequence diagrams

### 16.1 Product listing request (`product/category&path=25_28`)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant F as action.php / framework
    participant P as pre-actions
    participant C as Product\Category
    participant M as Model\Catalog\Category
    participant MP as Model\Catalog\Product
    participant T as Tool\Image
    participant V as view product/category

    B->>F: GET /en-gb/catalog/component/monitor/?page=2
    F->>P: startup/seo_url (config_seo_url=1)
    P-->>F: $_GET[route]=product/category, path=25_28, language=en-gb
    F->>P: setting → language → session → customer → currency → tax → application → …
    F->>C: index()
    C->>C: path=25_28, filter='', sort=sort_order, order=asc, page=2, limit=config_pagination(10)
    C->>C: parts=explode('_', path); category_id=(int)array_pop(parts) = 28
    C->>M: getCategory(28)
    M-->>C: row (status=1, store, lang) | []
    alt category rỗng
        C-->>F: new Action('error/not_found')
        F->>F: render 404
    end
    C->>C: breadcrumbs: home + mỗi path_id (getCategory) + category cuối
    C->>T: resize(category.image, 500, 500)
    C->>M: getCategories(28)  (con trực tiếp)
    loop mỗi category con
        C->>MP: getTotalProducts({filter_category_id, filter_sub_category=false})
        MP-->>C: count  (chỉ khi config_product_count=1)
    end
    C->>MP: getProducts({filter_category_id=28, filter_sub_category=false, filter_filter='', sort, order, start=10, limit=10})
    MP->>MP: cache->get('product.'+md5(sql))
    MP-->>C: rows
    loop mỗi product
        C->>T: resize(image|placeholder, thumb_w, thumb_h)
        C->>C: price/special/tax qua tax->calculate
        C->>C: load->controller('product/thumb', $product_data)
    end
    C->>MP: getTotalProducts(same filter)
    MP-->>C: product_total
    C->>C: load->controller('common/pagination', {total,page,limit,url})
    C->>C: results = sprintf(text_pagination, …)
    C->>C: document.addLink(canonical | prev | next)
    C->>V: load->view('product/category', $data)
    V-->>B: HTML
```

### 16.2 Product detail request (`product/product&product_id=48`)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant C as Product\Product
    participant MP as Model\Catalog\Product
    participant MC as Model\Catalog\Category
    participant MM as Model\Catalog\Manufacturer
    participant MS as Model\Localisation\StockStatus
    participant T as Tool\Image
    participant R as Product\Review
    participant RL as Product\Related

    B->>C: GET product/product&product_id=48
    C->>MP: getProduct(48)
    MP-->>C: row | []
    alt rỗng
        C-->>B: Action('error/not_found') → 404
    end
    C->>C: document title/description/keywords + canonical
    C->>MC: getCategory(path_id) cho từng cấp breadcrumb
    C->>MM: getManufacturer(product.manufacturer_id)
    C->>MP: getCodes(48) → lọc identifier.status=1
    C->>C: stock: quantity<=0 ? product.stock_status_id : (config_stock_display ? 0 : config_stock_status_id)
    C->>MS: getStockStatus(stock_status_id)
    MS-->>C: name | []
    C->>R: load->controller('product/review')  → HTML fragment
    C->>T: resize(image, popup) + resize(image, thumb)
    C->>MP: getImages(48) → resize từng ảnh tồn tại
    C->>C: price = tax->calculate(product.price, tax_class_id, config_tax)
    C->>C: special = tax->calculate(product.special, …)
    C->>MP: getDiscounts(48) → mỗi dòng + price đã thuế
    C->>MP: getOptions(master_id) → getOptionValues cho từng option
    C->>C: lọc option value: !subtract || quantity>0 ; bỏ option bị override.variant
    C->>MP: getSubscriptions(48) → tính description (giá/duration)
    C->>MP: getAttributes(48)
    C->>RL: load->controller('product/related') → HTML fragment
    C->>C: tags = explode(',', product.tag)
    opt config_product_report_status
        C->>MP: addReport(48, oc_get_ip())
    end
    C->>C: load->controller('common/column_left|right|content_top|bottom|header|footer')
    C-->>B: HTML product/product
```

### 16.3 Search request (`product/search&search=ipod&description=1&category_id=34&sub_category=1`)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant C as Product\Search
    participant MC as Model\Catalog\Category
    participant MP as Model\Catalog\Product
    participant MS as Model\Account\Search

    B->>C: GET product/search?search=ipod&description=1&category_id=34&sub_category=1&page=1
    C->>C: filter_search='ipod', filter_description='1', filter_tag='' → filter_tag=filter_search
    C->>C: document.setTitle('Search - ipod')
    C->>MC: getCategories(0) → getCategories(c1) → getCategories(c2)  (cây 3 cấp)
    alt filter_search hoặc filter_tag
        C->>MP: getProducts({filter_search, filter_description, filter_tag, filter_category_id, filter_sub_category, sort, order, start, limit})
        MP->>MP: words = explode(' ', preg_replace('/\s+/',' ',search))
        MP->>MP: AND ( (name LIKE %w1% OR %w2%) [OR description LIKE %search%] OR (tag LIKE %w%) OR LCASE(model)=search OR pc.value LIKE 'search%' )
        MP-->>C: rows
        loop mỗi product
            C->>C: load->controller('product/thumb', $product_data)
        end
        C->>MP: getTotalProducts(same)
        MP-->>C: total
        C->>C: pagination + results
        opt config_customer_search = 1 và có GET search
            C->>MS: addSearch({keyword, description, category_id, sub_category, products, customer_id, ip})
        end
    else không có search và tag
        C->>C: $data['products'] = [] (không set sorts/limits/pagination)
    end
    C-->>B: HTML product/search
```

### 16.4 Review submission (`product/review.write`)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant C as Product\Review
    participant S as Session
    participant CFG as Config
    participant MP as Model\Catalog\Product
    participant MO as Model\Account\Order
    participant MR as Model\Catalog\Review
    participant EXT as Captcha extension

    B->>C: GET product/review&product_id=48  (render form)
    C->>S: review_token = oc_token(32)
    C-->>B: HTML form (author, text, rating, captcha) + token

    B->>C: POST product/review.write&product_id=48&review_token=<t>
    C->>S: so sánh session.review_token
    alt token sai
        C->>C: error.warning = error_token
    end
    C->>CFG: config_review_status
    alt = 0
        C->>C: error.warning = error_status
    end
    C->>MP: getProduct(48)
    alt rỗng
        C->>C: error.warning = error_product
    end
    C->>C: validate author 3..25 / text 25..1000 / rating 1..5
    alt !logged && !config_review_guest
        C->>C: error.warning = error_login
    end
    alt logged && config_review_purchased
        C->>MO: getTotalOrdersByProductId(48)
        alt = 0
            C->>C: error.purchased = error_purchased
        end
    end
    opt captcha bật cho page review
        C->>EXT: captcha/<code>.validate
        EXT-->>C: '' | error text
    end
    alt $json rỗng
        C->>MR: addReview(48, {author, text, rating})
        MR->>MR: INSERT review (status DEFAULT 0 = chờ duyệt)
        C->>C: success = text_success
    end
    C-->>B: application/json {error:{…}} | {success}
```

### 16.5 SEO URL rewrite (decode + encode)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant HT as .htaccess
    participant SU as Startup\SeoUrl
    participant U as Url
    participant MS as Model\Design\SeoUrl
    participant MR as Model\Design\SeoRegex
    participant C as Controller

    Note over B,HT: DECODE (request)
    B->>HT: GET /en-gb/product/ipod-classic/page-2
    HT->>SU: action.php?_route_=en-gb/product/ipod-classic/page-2
    SU->>SU: config_seo_url? (0 ⇒ bỏ qua toàn bộ)
    SU->>MR: getSeoRegexes()  → group theo key
    SU->>SU: parts = explode('/', trim(_route_, '/'))
    loop mỗi part
        SU->>MS: getSeoUrlByKeyword(part)
        MS-->>SU: row | []
        alt có row
            SU->>SU: $_GET[row.key] = row.value; unset(part)
        else
            loop mỗi seo_regex
                SU->>SU: preg_match(r.keyword, part) → $_GET[r.key] = preg_replace(…)
            end
        end
    end
    alt còn part chưa map
        SU->>SU: $_GET[route] = action_error
    else route chưa set
        SU->>SU: $_GET[route] = action_default
    end
    SU->>C: dispatch route

    Note over B,U: ENCODE (render link)
    C->>U: link('product/product', 'product_id=48&language=en-gb')
    U->>U: url = config_url + 'index.php?route=product/product&product_id=48&language=en-gb'
    U->>SU: rewrite(url)
    SU->>MS: getSeoUrlByKeyValue('route','product/product')
    MS-->>SU: keyword 'product', sort_order -1
    SU->>MS: getSeoUrlByKeyValue('product_id','48')
    MS-->>SU: keyword 'ipod-classic', sort_order 1
    SU->>MS: getSeoUrlByKeyValue('language','en-gb')
    MS-->>SU: keyword 'en-gb', sort_order -2
    SU->>SU: sort by sort_order ASC → en-gb, product, ipod-classic
    SU-->>U: https://host/en-gb/product/ipod-classic/
    U-->>C: URL (đã thay & → &amp; nếu $js=false)
```

---

## 17. Edge cases & xử lý lỗi

| # | Tình huống | Hành vi thực tế |
|---|---|---|
| E01 | `product_id` không tồn tại / status=0 / date_available > now / khác store / thiếu bản dịch | `getProduct()` trả `[]` ⇒ `Action('error/not_found')` ⇒ HTTP 404 + view `error/not_found` |
| E02 | `path` không tồn tại / category status=0 / khác store / thiếu bản dịch | `getCategory()` rỗng ⇒ 404 |
| E03 | `path` thiếu hoàn toàn | `$path=''` ⇒ `parts=['']` ⇒ `category_id=0` ⇒ 404 |
| E04 | `path` có id rác ở giữa (`25_999_28`) | breadcrumb của `999` bị **bỏ qua** (chỉ thêm nếu `getCategory` tồn tại); category cuối vẫn là 28 ⇒ trang vẫn chạy |
| E05 | `manufacturer_id` không tồn tại | 404 |
| E06 | `page` > tổng số trang | `start` vượt ⇒ danh sách rỗng; pagination vẫn render nhờ `$back = true`; `results` hiện "Showing 91 to 100 of 50 (5 Pages)" (sai lệch — công thức không kẹp) |
| E07 | `page` = 0 hoặc âm | `start` âm ⇒ model kẹp về 0 ⇒ hiện trang 1; `results` có thể âm |
| E08 | `limit` = 0 / không phải số | fallback `config_pagination` |
| E09 | Hết hàng (`quantity <= 0`) | product detail: hiện `product.stock_status_id` + `text-danger`; option value có `subtract=1` bị **ẩn**; sản phẩm **vẫn hiện** trong listing (không có filter tồn kho) |
| E10 | `subtract = 0` | luôn cho "mua" bất kể `quantity`; option value luôn hiện |
| E11 | Sản phẩm bị disable giữa chừng | biến mất khỏi listing; URL cũ ⇒ 404 |
| E12 | Thiếu bản dịch ngôn ngữ hiện tại | sản phẩm/category/article **biến mất** (không fallback ngôn ngữ mặc định) |
| E13 | `config_customer_price = 1` + guest | `price = false`, `special` vẫn có thể có, `discounts = []`; template chỉ ẩn khối giá |
| E14 | `config_tax = 0` | `tax = false`; giá hiển thị nguyên bản |
| E15 | `tax_class_id = 0` | `tax->calculate` trả nguyên giá |
| E16 | Không có `stock_status` row cho `stock_status_id` | `stock_status` = số lượng thô |
| E17 | Ảnh không tồn tại trên đĩa | listing: dùng `placeholder.png`; detail: `popup/thumb = ''`; compare: `thumb = ''`; article/topic: `image = ''` |
| E18 | `search` rỗng và `tag` rỗng | `products = []`, không set `sorts/limits/pagination` ⇒ template phải chịu undefined |
| E19 | `search` chứa `%` hoặc `_` | trở thành wildcard SQL (không escape) — kết quả rộng bất thường |
| E20 | `search` chứa `&` | `Request::clean` biến thành `&amp;` trước khi search |
| E21 | Review khi `config_review_status = 0` | form vẫn render (`review_status` chỉ dùng để ẩn tab); submit ⇒ `error_status` |
| E22 | Review trùng (cùng customer, cùng product) | **không** chặn — không có unique constraint, không kiểm tra trùng |
| E23 | Comment khi `config_comment_interval = 1` | comment thứ 2 trong vòng 1 phút ⇒ `error_interval` |
| E24 | Comment chứa từ khoá antispam | `status = 0` ⇒ message `text_queue` |
| E25 | `customer.commenter = 1` | luôn `status = 1`, bỏ qua cả antispam |
| E26 | Compare > 4 sản phẩm | `array_shift` đẩy sản phẩm cũ nhất ra |
| E27 | Compare chứa product_id đã bị xoá | `unset` khỏi session khi render |
| E28 | `compare.remove` với id không có trong session | không làm gì, vẫn redirect + không set `session.success` |
| E29 | `cms/topic` có `article_id` | delegate `cms/article` — **controller không tồn tại** ⇒ 404/exception |
| E30 | `information/gdpr` với `config_gdpr_id = 0` | 404 |
| E31 | `information/gdpr.success` với `code` sai | 404 |
| E32 | `information/contact` | **trang trắng** (không setOutput) |
| E33 | `product/review.write` thiếu 1 trong 3 field POST | `ErrorException` ⇒ HTTP 500 (D-19) |
| E34 | `cms/comment.rate` với `article_comment_id` của article khác | `getComment()` chỉ kiểm tra tồn tại + status, **không** kiểm tra `article_id` khớp ⇒ có thể rate chéo (D-29) |
| E35 | `seo_url` decode: 2 keyword trùng | `LIMIT 1` không ORDER BY ⇒ không xác định |
| E36 | `seo_url` decode: part không map được | `route = error/not_found` ⇒ 404 |
| E37 | `config_seo_url = 0` | decode/encode đều bỏ qua; `_route_` bị bỏ qua hoàn toàn ⇒ nếu client gọi URL SEO sẽ nhận `action_default` (trang chủ), **không** 404 |
| E38 | Layout route không khớp | `layout_id = 0` ⇒ không module (D-28) |
| E39 | `product/related` gọi trực tiếp | fatal: model chưa load (D-20) |
| E40 | `product/thumb` được gọi | `Factory` không tìm thấy class ⇒ `Exception` ⇒ 404 (D-01) |

### 17.1 SQL injection guards (thực tế trong code)

| Cơ chế | Áp dụng ở đâu |
|---|---|
| `(int)` cast | mọi id: `product_id`, `category_id`, `manufacturer_id`, `article_id`, `page`, `limit`, `filter_id` |
| Whitelist mảng | `sort` (`in_array`/`array_key_exists`), `order` (so sánh `== 'DESC'`), `action` GDPR |
| `$this->db->escape()` = `real_escape_string` | mọi chuỗi: `search`, `tag`, `author`, `text`, `comment`, `email`, `keyword`, `route`, `position`, `sort`/`order` (manufacturer), `ip` |
| `preg_replace('/[^a-zA-Z0-9_\/\.]/','', $route)` | `Loader::controller`, `Action::__construct`, `Factory::controller/model` |
| `str_contains($route, '._')` | chặn gọi method nội bộ qua URL |
| `Request::clean()` | `htmlspecialchars` + `trim` toàn bộ input |
| `in_array($file_ext, config('upload_type_allowed'))` + mime whitelist | upload option `file` |
| **Không** dùng prepared statement | toàn bộ code dùng string concatenation + escape |

**Rủi ro còn lại:** `LIKE` không escape `%`/`_`; `layout.getLayout` dùng `LIKE` với route người dùng;
`compare.remove` so sánh lỏng; không có CSRF token cho các POST (chỉ có "token" chống brute-force,
không phải CSRF).

---

## 18. Events & extension points trong domain

### 18.1 Event toàn cục (đăng ký trong `system/config/catalog.php`)

```php
'controller/*/before' => [0 => 'event/language.before'],
'controller/*/after'  => [0 => 'event/language.after'],
'view/*/before'       => [500 => 'event/theme', 998 => 'event/language.template'],
'language/*/after'    => [0 => 'startup/language.after', 1 => 'event/translation'],
```

⇒ mọi controller trong domain đều đi qua `event/language.before|after` và mọi view qua `event/theme`
(cho phép theme override template) + `event/language.template`.

### 18.2 Event trong bảng `oc_event` liên quan domain này

| code | trigger | action | Tác dụng |
|---|---|---|---|
| `mail.review` | `catalog/model/catalog/review.addReview/after` | `mail/review` | gửi mail cho store owner khi có review mới |
| `ssr.review.add` | `catalog/model/catalog/review.addReview/after` | `event/review.addReview` | tạo dữ liệu SSR |
| `ssr.review.edit` | `catalog/model/catalog/review.editReview/before` | `event/review.editReview` | |
| `ssr.review.delete` | `catalog/model/catalog/review.deleteReview/before` | `event/review.deleteReview` | |
| `statistics.review.add` | `catalog/model/catalog/review.addReview/after` | `event/statistics.addReview` | `report/statistics.addValue('review', 1)` |
| `ssr.comment.add` | `catalog/model/cms/comment.addComment/after` | `event/comment.addComment` | ⚠ trigger sai: model thật là `cms/article.addComment` (D-30) |
| `mail.gdpr` | `catalog/model/account/gdpr.addGdpr/after` | `mail/gdpr` | gửi mail xác thực GDPR |
| `mail.gdpr.delete` | `catalog/model/account/gdpr.editStatus/after` | `mail/gdpr.remove` | thông báo đã xoá dữ liệu |
| `ssr.article.*`, `ssr.topic.*`, `ssr.category.*`, `ssr.product.*` | `admin/model/...` | `event/...` | tạo dữ liệu SSR khi admin sửa (ảnh hưởng cache storefront) |

`Event\Comment::addComment` (nếu trigger đúng) sẽ tạo task `comment.<article_id>` → `task/catalog/comment`
khi `config_comment_approve` bật.

### 18.3 Extension points khác

| Điểm mở rộng | Cách dùng |
|---|---|
| `model/<route>/before` / `after` | mọi public method của model bị proxy bọc ⇒ có thể chèn logic (ví dụ sửa kết quả `getProducts`) |
| `$this->load->controller('...')` | controller con có thể bị extension ghi đè qua `event/theme` (view) hoặc qua autoloader path |
| Captcha | `setting/extension.getExtensionByCode('captcha', config_captcha)` + `captcha_<code>_status` + `config_captcha_page` |
| Theme | `event/theme` trên `view/*/before` |
| Translation | `event/translation` trên `language/*/after` |
| Modules trong layout | `layout_module.code` = `<extension>.<module>.<instance>` |
| Task queue | `setting/task.addTask(['code','action','args'])` — dùng bởi contact form và comment moderation |

---

## 19. Data model touched

### 19.1 Product

| Bảng | Cột chính | Vai trò |
|---|---|---|
| `product` | `product_id, master_id, model, location, variant(JSON), override(JSON), quantity, stock_status_id, image, manufacturer_id, shipping, price, points, tax_class_id, date_available, weight, weight_class_id, length, width, height, length_class_id, subtract, minimum, sales, rating, status, sort_order, date_added, date_modified` | nguồn chính |
| `product_description` | `product_id, language_id, name, description, meta_title, meta_description, meta_keyword` | **không có `tag`** |
| `product_to_store` | `product_id, store_id` | visibility theo store |
| `product_to_category` | `product_id, category_id` | |
| `product_discount` | `product_discount_id, product_id, customer_group_id, quantity, priority, price, type, date_start, date_end` | **chứa cả "special" (quantity=1)** |
| `product_option` | `product_option_id, product_id, option_id, value, required` | |
| `product_option_value` | `product_option_value_id, product_option_id, product_id, option_id, option_value_id, quantity, subtract, price, points, weight` | **không có `price_prefix`** |
| `option` | `option_id, type, validation, sort_order` | `type` ∈ select/radio/checkbox/text/textarea/file/date/time/datetime |
| `option_description` / `option_value` / `option_value_description` | | đa ngôn ngữ + ảnh value |
| `product_image` | `product_image_id, product_id, image, sort_order` | |
| `product_related` | `product_id, related_id` | 1 chiều |
| `product_filter` | `product_id, filter_id` | |
| `product_attribute` | `product_id, attribute_id, language_id, text` | |
| `product_code` | `product_code_id, product_id, identifier_id, value` | SKU/EAN/… |
| `identifier` | `identifier_id, name, code, validation, status` | |
| `product_subscription` | `product_id, subscription_plan_id, customer_group_id, trial_price, price` | |
| `subscription_plan` | `subscription_plan_id, trial_frequency, trial_duration, trial_cycle, trial_status, frequency, duration, cycle, status, sort_order` | |
| `subscription_plan_description` | `subscription_plan_id, language_id, name` | |
| `product_reward` | `product_reward_id, product_id, customer_group_id, points` | **không có trong db_schema.json** |
| `product_report` | `product_report_id, product_id, store_id, ip, country, date_added` | mỗi view 1 dòng |
| `product_to_layout` | `product_id, store_id, layout_id` | |
| `product_to_download` / `download` / `download_description` | | **không** dùng ở storefront |

### 19.2 Category

| Bảng | Cột | Vai trò |
|---|---|---|
| `category` | `category_id, image, parent_id, status, sort_order` | |
| `category_description` | `category_id, language_id, name, description, meta_title, meta_description, meta_keyword` | |
| `category_path` | `category_id, path_id, level` | tổ tiên + chính nó |
| `category_to_store` | `category_id, store_id` | |
| `category_filter` | `category_id, filter_id` | |
| `category_to_layout` | `category_id, store_id, layout_id` | |
| `filter` / `filter_description` / `filter_group` / `filter_group_description` | | UI lọc |

### 19.3 Manufacturer / review / CMS / information

| Bảng | Cột chính |
|---|---|
| `manufacturer` | `manufacturer_id, image, status, sort_order` (**status không được kiểm tra**) |
| `manufacturer_description` | `manufacturer_id, language_id, name, meta_title, meta_description, meta_keyword` |
| `manufacturer_to_store` | `manufacturer_id, store_id` |
| `manufacturer_to_layout` | `manufacturer_id, store_id, layout_id` |
| `review` | `review_id, product_id, customer_id, author, text, rating(int1), status(tinyint, DEFAULT 0), date_added, date_modified` |
| `article` | `article_id, topic_id, author, rating, status, date_added, date_modified` |
| `article_description` | `article_id, language_id, name, description, image, meta_title, meta_description, meta_keyword` (**không có `tag`**) |
| `article_to_store` / `article_to_layout` | |
| `article_comment` | `article_comment_id, article_id, parent_id(0), customer_id(0), author(varchar 64), comment(text), rating(int, 0), ip(varchar 40), status(tinyint, 0), date_added` |
| `article_rating` | `article_rating_id, article_comment_id, article_id, store_id, customer_id, rating, ip, date_added` |
| `topic` | `topic_id, status, sort_order` |
| `topic_description` | `topic_id, language_id, name, description, image, meta_*` |
| `topic_to_store` / `topic_to_layout` | |
| `information` | `information_id, status, sort_order` |
| `information_description` | `information_id, language_id, title, description, meta_*` |
| `information_to_store` / `information_to_layout` | |
| `antispam` | `antispam_id, keyword` |
| `customer_search` | `customer_search_id, store_id, language_id, customer_id, keyword, category_id, sub_category, description, products, ip, date_added` |

### 19.4 Hạ tầng

| Bảng | Cột | Vai trò |
|---|---|---|
| `seo_url` | `seo_url_id, store_id, language_id, key, value, keyword, sort_order` | rewrite |
| `seo_regex` | `seo_regex_id, key, match, replace, keyword, value, sort_order` | rewrite tham số |
| `layout` | `layout_id, name` | |
| `layout_route` | `layout_route_id, layout_id, store_id, route` | pattern LIKE |
| `layout_module` | `layout_module_id, layout_id, code, position, sort_order` | |
| `stock_status` | `stock_status_id, language_id, name` | |
| `tax_class` / `tax_rate` / `tax_rule` / `tax_rate_to_customer_group` / `zone_to_geo_zone` / `geo_zone` | | tính thuế |
| `customer_group` | `customer_group_id, approval, sort_order` | |
| `weight_class` / `length_class` | `*_class_id, value` | format weight/length |
| `language` | `language_id, name, code, locale, extension, status, sort_order` | |
| `currency` | `currency_id, title, code, symbol_left, symbol_right, decimal_place, value, status, date_modified` | |
| `country` / `country_description` / `zone` / `zone_description` | | địa chỉ thuế |
| `setting` | `setting_id, store_id, code, key, value, serialized` | |
| `store` | `store_id, name, url` | |
| `event` | `code, description, trigger, action, status` | |

---

## 20. Defect register (bắt buộc quyết định khi rebuild)

| ID | Mô tả | Ảnh hưởng | Khuyến nghị |
|---|---|---|---|
| **D-01** | `product/thumb` controller không tồn tại nhưng được gọi ở **5** listing controller | mọi listing không render được | implement `Product\Thumb::index(array $data): string` trả `view('product/thumb')`; bổ sung `currency`, `config_tax`, `config_review_status`, `text_tax`, `button_*` |
| **D-02** | `cms/article` controller không tồn tại; `cms/topic?article_id=` delegate tới nó | blog detail 404 | implement `Cms\Article` (getArticle + comment + rating + related) |
| **D-03** | `.htaccess` rewrite về `index.php`, front controller thật là `action.php` | SEO URL không hoạt động | sửa rewrite target thành `action.php` |
| **D-04** | Controller load view `product/product`, `product/category`, `product/search`, `product/special`, `product/manufacturer_list|_info`, `product/related`, `product/review`, `common/pagination`, `common/success` — **không file nào tồn tại** với tên đó (thực tế nằm trong `catalog/`) | không render được | chuẩn hoá: view path = `catalog/<name>` hoặc đổi tên file |
| **D-05** | Tầng JS Web Components (`loader.storage`, `loader.template`) là hướng mới nhưng chưa có backend cung cấp `storage`/`config`/`language` | không dùng được | chọn 1: (a) hoàn thiện SSR server-side, (b) implement JSON API cho components |
| **D-06** | `config_gdpr_id = 0` mặc định ⇒ `getInformation(0)` rỗng ⇒ GDPR luôn 404 | không truy cập được GDPR | fallback: nếu `config_gdpr_id = 0` thì 404 **có chủ đích** (tài liệu hoá) hoặc seed information_id |
| **D-07** | `information/contact::index()` không `setOutput` | trang liên hệ trắng | thêm `$this->response->setOutput($this->load->view('information/contact', $data))` |
| **D-08** | Không có bảng `product_special`; special = `product_discount.quantity = 1`; `discount` và `special` là 2 subquery giống nhau | "special" và "discount" luôn bằng nhau | giữ nguyên (1 bảng) và đặt tên rõ: `special_price` = discount qty 1; hoặc tách bảng nếu muốn 2 khái niệm |
| **D-09** | `$data['order'] == 'DESC'` case-sensitive; link sinh ra dùng `desc` | sort giảm dần **không bao giờ** chạy | dùng `strtoupper($order) === 'DESC'` |
| **D-10** | `getSpecials()` `$sort_data` trùng key, thiếu `price` | sort theo giá ở trang Specials không hoạt động | sửa map: `'price' => 'p.price'` |
| **D-11** | URL pagination không chứa `{page}` | mọi link phân trang trỏ về trang hiện tại | truyền `...&page={page}` |
| **D-12** | `compare` dùng `config('stock_status_id')` thay vì `config('config_stock_status_id')` | availability hiện số lượng thay vì tên trạng thái | sửa key |
| **D-13** | `common/header|footer|column_left|column_right|content_top|content_bottom|menu` không tồn tại; `getLayout`/`getModules` không được gọi | mọi trang storefront lỗi | implement layout renderer: `getLayout(route)` → `getModules(layout_id, position)` → render từng module |
| **D-14** | `product_option_value` không có `price_prefix` nhưng template dùng | không hiển thị `+/-` cho giá option | thêm cột `price_prefix` (char 1: `+`, `-`, `=`) hoặc bỏ khỏi template |
| **D-15** | Subscription: `description` tính từ `product.price / duration`, template lại hiện `product_subscription.price` | 2 mức giá khác nhau trên cùng UI | chọn 1 nguồn (`product_subscription.price` nên là giá mỗi kỳ) |
| **D-16** | `product_description.tag` và `article_description.tag` không tồn tại nhưng bị query trong search | **mọi keyword search lỗi SQL**; tag product luôn rỗng | thêm cột `tag` (varchar 255) vào 2 bảng description, hoặc bỏ hẳn nhánh tag |
| **D-17** | `LIKE` không escape `%`/`_` | search bị mở rộng ngoài ý muốn | escape `\%`, `\_` trước khi bọc `%...%` |
| **D-18** | `manufacturer.status` không được kiểm tra | hãng bị tắt vẫn hiện | thêm `AND m.status = '1'` |
| **D-19** | `review.write` dùng `$required` là list thay vì map | thiếu field ⇒ HTTP 500 | `['author'=>'','text'=>'','rating'=>0]` |
| **D-20** | `getRelated()` join `p2s` trên `pr.product_id` (sản phẩm gốc) | related xuyên store | join trên `pr.related_id`; thêm `p2s.store_id = <store>` vào điều kiện của `p` |
| **D-21** | `cms/topic` nhận `filter_tag` nhưng `getArticles` bỏ qua | lọc tag blog no-op | implement hoặc bỏ khỏi UI |
| **D-22** | Link login của comment trỏ `cms/blog.info` (route không tồn tại) | redirect sau login 404 | đổi thành `cms/article` |
| **D-23** | Pagination URL comment dùng `session.customer_token` (không tồn tại trong domain này) | warning + URL rác | bỏ khỏi URL |
| **D-24** | `error_comment` nói 25..1000 nhưng code kiểm 2..1000 | message sai | thống nhất 25..1000 |
| **D-25** | `getRatings(article_id, 0)` không lọc comment ⇒ cộng dồn rating comment vào rating bài | `article.rating` sai | thêm `AND article_comment_id = 0` khi rate bài |
| **D-26** | `information/contact` không set `locations`; template điều kiện `{% if not locations %}` bị đảo | không hiện danh sách cửa hàng | set `locations` từ `setting/store` + sửa điều kiện |
| **D-27** | `information/contact.success` không tồn tại | redirect 404 sau khi gửi form | implement hoặc redirect về `information/contact` |
| **D-28** | `layout_route.route = ''` không khớp với `LIKE` | không có layout default | dùng `'%'` hoặc fallback `layout_id = 4` |
| **D-29** | `comment.rate` không kiểm tra `article_comment_id` thuộc `article_id` | rate chéo article | thêm điều kiện `article_id` vào `getComment` |
| **D-30** | Event `ssr.comment.add` trỏ `catalog/model/cms/comment.addComment` (model không tồn tại — thật ra là `cms/article.addComment`) | moderation task không chạy | sửa trigger |
| **D-31** | `getTotalProducts` và `getProducts` join `p2s` khác nhau (thiếu `store_id`) | số đếm ≠ số item | dùng chung 1 builder SQL |
| **D-32** | `getProducts` `GROUP BY p.product_id` + `SELECT DISTINCT *` | lỗi trên MySQL `ONLY_FULL_GROUP_BY` | tắt strict mode hoặc viết lại query |
| **D-33** | `product/category` không gọi `getFilters()` | không có UI lọc thuộc tính | bổ sung nếu cần |
| **D-34** | `product_reward` không có trong schema | subquery `reward` lỗi SQL | dùng `product.points` thay thế |
| **D-35** | `information/contact.send` redirect route không tồn tại + task `mail_alert` | mail có thể không gửi | kiểm tra `task/system/mail` tồn tại |

---

## 21. Câu hỏi mở (cần stakeholder xác nhận)

1. **Special vs Discount:** giữ 1 khái niệm (`product_discount` qty=1) hay tách bảng `product_special`?
   Nếu tách, `getSpecials()` phải đổi nguồn.
2. **Tag:** có cần tính năng tag không? Nếu có phải thêm cột `tag` vào `product_description` /
   `article_description` và cả admin UI.
3. **Review moderation:** hiện luôn `status=0` (chờ duyệt). Có cần auto-approve theo cấu hình
   (giống comment: `config_comment_approve`) không?
4. **Comment cho guest:** hiện bắt buộc login. Có đồng bộ với review (`config_review_guest`) không?
5. **Compare limit 4:** có phải hard-code hay cấu hình?
6. **`config_product_report_status = 5`:** giá trị 5 có nghĩa gì (số ngày giữ log? cờ bật?)? Code chỉ
   kiểm tra truthy.
7. **Layout default:** dùng `layout_id = 4` khi không match, hay bắt buộc mọi route phải có `layout_route`?
8. **`information/contact`:** có cần danh sách `locations` (multi-location) không? Bảng `location` tồn tại
   (`catalog/model/localisation/location.php`) nhưng controller không dùng.
9. **Downloadables:** `product_to_download` tồn tại nhưng product detail không hiển thị download nào.
   Có phải thiếu tính năng?
10. **Tầng JS components:** có phải hướng chính thức của 5.0? Nếu có, cần đặc tả JSON API
    (`loader.storage`, `loader.config`, `loader.language`, `loader.template`) — hiện chưa có backend.

---

## 22. Checklist hành vi tối thiểu để rebuild "đúng"

- [ ] `product/product` trả 404 khi `status=0`, `date_available > now`, khác store, thiếu `product_description` ngôn ngữ.
- [ ] Listing chỉ lấy sản phẩm có `product_to_store` của store hiện tại + `status=1` + `date_available <= now` + có description ngôn ngữ.
- [ ] `sort=price` sắp theo **giá sau giảm** (`special` → `discount` → `price`).
- [ ] `order` so sánh không phân biệt hoa thường; tie-break theo `LCASE(name)`.
- [ ] `limit` mặc định = `config_pagination`; `start = (page-1)*limit`; `start < 0 → 0`.
- [ ] `price` = `tax->calculate(discount ?: price, tax_class_id, config_tax)`; ẩn giá khi `config_customer_price && !logged`.
- [ ] `tax` (Ex Tax) = giá **chưa** thuế; chỉ hiện khi `config_tax`.
- [ ] Stock: qty<=0 → `product.stock_status_id` + đỏ; ngược lại `config_stock_status_id` hoặc số lượng.
- [ ] Option: ẩn value khi `subtract=1 && quantity<=0`; giá option tính thuế riêng, không cộng vào giá SP.
- [ ] Option lấy từ `master_id` nếu có variant; bỏ option trong `override.variant`.
- [ ] `minimum` = `product.minimum ?: 1`.
- [ ] Subscription: `price/duration`, format `'%s every %d %s(s) for %d payment(s)'` / `'… until canceled'`.
- [ ] Category: `path` = `id_id_id`, `category_path.path_id` cho phép lấy cả con cháu.
- [ ] Search: tách từ cho `name`/`tag`, nguyên chuỗi cho `description`, `model` khớp chính xác, `product_code.value` prefix.
- [ ] Search ghi `customer_search` chỉ khi `config_customer_search=1` và có `search`.
- [ ] Review: token, status, product, author 3..25, text 25..1000, rating 1..5, guest, purchased, captcha; insert `status=0`.
- [ ] Comment: bắt buộc login, token, author 3..25, comment 2..1000, interval, antispam, `status = isCommenter || (auto && !spam)`.
- [ ] Rate: delete-then-insert theo customer; `rating = like - dislike`.
- [ ] Compare: session array, tối đa 4, FIFO, thêm lại ⇒ xuống cuối, `remove` ⇒ redirect.
- [ ] Related: 1 chiều, không giới hạn, không sort.
- [ ] SEO: decode `seo_url` trước `seo_regex`; encode sort theo `sort_order`; 404 nếu còn part chưa map.
- [ ] Layout: `'<route>' LIKE layout_route.route` + `store_id`, `ORDER BY route DESC LIMIT 1`.
- [ ] Pagination: `num_links=8`, cửa sổ `page±4`, ẩn khi 1 trang, `{page}` placeholder.
- [ ] Mọi input đi qua `htmlspecialchars` + `trim`; mọi id qua `(int)`; mọi chuỗi SQL qua `real_escape_string`.
