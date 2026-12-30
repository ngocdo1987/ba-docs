# 05b — Admin CMS (Article / Topic / Comment / Anti-Spam) & Admin Mail

> Phần bổ sung cho `05-admin-catalog-sales.md`. Hai mảng còn thiếu:
> **Part A** — CMS back-office (`cms/*`) + hành vi storefront liên quan.
> **Part B** — Mail do admin kích hoạt (`admin/controller/mail/*`).
>
> Base: `upload/`. Mọi đường dẫn tính từ `upload/`.
> Quy ước: `A → B` = gọi trực tiếp; `⇢` = qua event/queue.

---

# PART A — ADMIN CMS

## A0. Tổng quan, route map, quyền

### A0.1 Vị trí trong kiến trúc

CMS trong OpenCart 5 alpha **không** dùng `information` (trang tĩnh) mà là một domain riêng nằm dưới namespace `Cms`:

| Thành phần | Admin | Storefront |
|---|---|---|
| Controller | `admin/controller/cms/{article,topic,comment,antispam}.php` | `catalog/controller/cms/{topic,comment}.php` |
| Model | `admin/model/cms/{article,topic,antispam}.php` | `catalog/model/cms/{article,topic,antispam}.php` |
| View | `admin/view/template/cms/*.twig` | `catalog/view/template/cms/*.html` (chỉ còn `.html`, xem A7.6) |
| Language | `admin/language/en-gb/cms/*.php` | `catalog/language/en-gb/cms/*.php` |
| Menu | `cms` (id 14) → topic(15), article(16) | route `cms/topic`, SEO keyword `cms` |

**Không có** `admin/model/cms/comment.php`. Comment được xử lý bên trong `admin/model/cms/article.php` (các method `*Comment*`). Điều này quan trọng vì seed event có 3 dòng trỏ tới model không tồn tại (xem A12.3).

### A0.2 Bảng route

| Route | Method | Kiểu response | Permission key | Ghi chú |
|---|---|---|---|---|
| `cms/article` | index | HTML | `cms/article` (access) | shell + `getList()` |
| `cms/article.list` | list | HTML fragment | `cms/article` | AJAX reload bảng |
| `cms/article.form` | form | HTML | `cms/article` | thêm/sửa |
| `cms/article.save` | save | JSON | `cms/article` (modify) | |
| `cms/article.rating` | rating | JSON | `cms/article` (modify) | **hỏng** — xem A2.9 |
| `cms/article.enable` | enable | JSON | `cms/article` (modify) | **hỏng** — xem A2.8 |
| `cms/article.disable` | disable | JSON | `cms/article` (modify) | **hỏng** |
| `cms/article.delete` | delete | JSON | `cms/article` (modify) | |
| `cms/topic` | index | HTML | `cms/topic` | |
| `cms/topic.list` | list | HTML fragment | `cms/topic` | |
| `cms/topic.form` | form | HTML | `cms/topic` | |
| `cms/topic.save` | save | JSON | `cms/topic` (modify) | |
| `cms/topic.enable` / `.disable` | | JSON | `cms/topic` (modify) | **hỏng** — model không có `editStatus` |
| `cms/topic.delete` | delete | JSON | `cms/topic` (modify) | |
| `cms/comment` | index | HTML | `cms/comment` | |
| `cms/comment.list` | list | HTML fragment | `cms/comment` | |
| `cms/comment.approve` | approve | JSON | `cms/comment` (modify) | nhận `selected[]` hoặc `?article_comment_id=` |
| `cms/comment.spam` | spam | JSON | `cms/comment` (modify) | |
| `cms/comment.delete` | delete | JSON | `cms/comment` (modify) | |
| `cms/comment.rating` | rating | JSON | `cms/comment` (modify) | batch 100, trả `next` để chạy tiếp |
| `cms/antispam` | index | HTML | `cms/antispam` | |
| `cms/antispam.list` | list | HTML fragment | `cms/antispam` | |
| `cms/antispam.form` | form | HTML | `cms/antispam` | |
| `cms/antispam.save` | save | JSON | `cms/antispam` (modify) | |
| `cms/antispam.delete` | delete | JSON | `cms/antispam` (modify) | |

Permission được kiểm tra 2 tầng:
1. `startup/permission` (pre-action) — cắt route tại dấu `.` cuối cùng rồi `hasPermission('access', $route)`. Ví dụ `cms/article.save` → kiểm `cms/article`. Không có trong `$ignore` → bắt buộc.
2. Trong từng action ghi dữ liệu — `hasPermission('modify', 'cms/article')` → trả `error_permission`.

Không có endpoint `autocomplete` cho article/topic/tag. Không có `copy`. Không có bulk "repair".

### A0.3 Quy ước response

- Action đọc: render view (shell) hoặc fragment (`*_list.twig`).
- Action ghi: `Content-Type: application/json` + `json_encode($json)`.
- Lỗi validate: `$json['error']['<field_key>']` (mảng) cho form; `$json['error']` (string) cho action hàng loạt.
- Thành công: `$json['success'] = text_success`; thêm `$json['article_id']` / `$json['topic_id']` / `$json['antispam_id']` khi tạo mới.
- **Không có CSRF token trong body**. Bảo vệ chỉ dựa vào `user_token` trên query string (do `startup/login` kiểm).

### A0.4 Không có transaction — cực kỳ quan trọng

Toàn bộ domain CMS **không** dùng `$this->db->transaction()`. Mỗi entity là N câu lệnh rời rạc. Nếu câu thứ k bị lỗi, 1..k-1 đã commit. Khi rebuild: **phải bọc transaction** ở tầng service, nếu không sẽ tái tạo đúng lỗi "article không có description" của bản gốc.

---

## A1. Data model

### A1.1 `oc_article`

| Cột | Kiểu | Ghi chú |
|---|---|---|
| `article_id` | int(11) AI | PK |
| `topic_id` | int(11) def 0 | FK mềm → `topic.topic_id`; **0 = không thuộc topic nào**. Không có FK constraint |
| `author` | varchar(64) | chuỗi tự do, không phải user_id |
| `rating` | int(11) def 0 | **cache** của `like - dislike`, có thể âm |
| `status` | tinyint(1) def 0 | 0/1 |
| `date_added` | datetime | `NOW()` khi insert |
| `date_modified` | datetime | `NOW()` khi insert **và** mỗi lần update |

Không có: `image`, `views`, `comment_total`, `sort_order`, `parent_id`.

### A1.2 `oc_article_description` — PK (`article_id`,`language_id`)

| Cột | Kiểu |
|---|---|
| `name` | varchar(255) — index `name` |
| `description` | mediumtext (HTML, CKEditor) |
| `image` | varchar(255) — đường dẫn tương đối trong `DIR_IMAGE`, **per-language** |
| `meta_title` | varchar(255) |
| `meta_description` | varchar(255) |
| `meta_keyword` | varchar(255) |

**Không có cột `tag`.** Đây là điểm khác biệt sống còn so với OC3 (xem A8.4).

### A1.3 Bảng phụ

| Bảng | PK | Cột | Ý nghĩa |
|---|---|---|---|
| `article_to_tag` | (`article_id`,`tag_id`) | — | N:N article ↔ tag |
| `article_to_store` | (`article_id`,`store_id`) | — | phạm vi store; **thiếu dòng = vô hình** |
| `article_to_layout` | (`article_id`,`store_id`) | `layout_id` | override layout theo store |
| `article_comment` | `article_comment_id` | `article_id`, `parent_id` def0, `customer_id` def0, `author` varchar(64), `comment` text, `rating` int def0, `ip` varchar(40), `status` tinyint(1) def0, `date_added` | index: `article_id`, `customer_id`, `parent_id` |
| `article_rating` | `article_rating_id` | `article_comment_id`, `article_id`, `store_id`, `customer_id`, `rating` tinyint(1), `ip` varchar(40), `date_added` | index: `article_comment_id`, `article_id`, `store_id`, `customer_id` |
| `topic` | `topic_id` | `status` tinyint(1), `sort_order` int(3) | **không có `parent_id`** |
| `topic_description` | (`topic_id`,`language_id`) | `name`, `description`, `image`, `meta_title`, `meta_description`, `meta_keyword` | giống hệt article_description |
| `topic_to_store` | (`topic_id`,`store_id`) | — | |
| `topic_to_layout` | (`topic_id`,`store_id`) | `layout_id` | |
| `tag` | `tag_id` | `tag` **text** | không unique, không index |
| `product_to_tag` | (`product_id`,`tag_id`) | — | |
| `antispam` | `antispam_id` | `keyword` varchar(64) — index `keyword` | |

Bảng ngoài domain nhưng bị ghi/đọc: `seo_url` (`key`,`value`,`store_id`,`language_id`,`keyword`,`sort_order`), `customer.commenter`, `customer_history`, `task`, `task_log`, `setting`.

### A1.4 Quan hệ

```
topic 1───n article            (article.topic_id, không cascade)
article 1───n article_description (theo language)
article 1───n article_comment  (article_comment.parent_id → article_comment.article_comment_id, 1 cấp)
article_comment 1───n article_rating (article_comment_id=0 ⇒ rating cấp article)
article 1───n article_rating
article n───n tag              (article_to_tag)
article n───n store            (article_to_store)
article n───n layout           (article_to_layout, theo store)
```

---

## A2. Article CRUD

### A2.1 Danh sách (`cms/article` + `cms/article.list`)

**Filter đọc từ GET** (`admin/controller/cms/article.php:20-60`):

| Tham số | Cast | Mặc định | Có tác dụng? |
|---|---|---|---|
| `filter_name` | string | `''` | Có (nhưng xem lỗi A2.1.3) |
| `filter_store_id` | **int** | `''` | Có, kèm lỗi A2.1.2 |
| `filter_language_id` | raw | `''` | **KHÔNG** — đọc, gán vào `$data`, nhưng không đưa vào `$filter_data` |
| `filter_status` | raw | `''` | Có |
| `sort` | string | `date_added` | Có |
| `order` | string | **`ASC`** | Có |
| `page` | int | 1 | Có |

**A2.1.1 `getArticles($filter_data)`** (`admin/model/cms/article.php:251`):

```sql
SELECT * FROM article a
LEFT JOIN article_description ad ON (a.article_id = ad.article_id)
[LEFT JOIN article_to_store a2s ON (a.article_id = a2s.article_id)]   -- chỉ khi filter_store_id được set
WHERE ad.language_id = :language_id            -- language_id = filter_language_id ?: config_language_id
  [AND LCASE(ad.name) LIKE :name]              -- KHÔNG có wildcard → so khớp CHÍNH XÁC
  [AND a.topic_id = :topic_id]
  [AND a2s.store_id = :store_id]
  [AND a.status = :status]
ORDER BY <sort_map[sort] | a.date_added> <ASC|DESC>
LIMIT start, limit
```

`sort_map` = `{name: ad.name, author: a.author, rating: a.rating, date_added: a.date_added}`.
`start = (page-1) * config_pagination_admin`, `limit = config_pagination_admin`.
`start < 0 → 0`; `limit < 1 → 20`.

**A2.1.2 Lỗi "tất cả store" biến thành store 0**
Controller: `if (isset($_GET['filter_store_id'])) $filter_store_id = (int)$_GET['filter_store_id'];`
Template render `<option value="">` cho "tất cả". Khi submit form filter, `filter_store_id=""` → `isset()` = true → `(int)'' = 0` → model thấy `filter_store_id !== ''` → **lọc `store_id = 0`**. Muốn xem tất cả phải xoá tham số khỏi URL. Rebuild: dùng `null`/bỏ hẳn tham số khi rỗng.

**A2.1.3 Lỗi lệch giữa list và total**
`getArticles` dùng `LIKE '<name>'` (không `%`) → khớp chính xác.
`getTotalArticles` (`:340`) dùng `LIKE '<name>%'` → khớp tiền tố.
Hệ quả: gõ "Sum" → bảng rỗng nhưng "Total: 3". Rebuild: thống nhất `LIKE '%name%'` hoặc tiền tố ở cả hai.

**A2.1.4 Sort link trong template** có `sort=status` (`article_list.twig:10`) nhưng `sort_map` không chứa `status` → rơi về `a.date_added`. Không có lỗi, chỉ là link chết.

**A2.1.5 Dữ liệu trả cho view** — mỗi dòng:

```php
['rating' => (int)r['rating'],
 'date_added' => date(date_format_short, strtotime(r['date_added'])),
 'edit' => url('cms/article.form', 'user_token=..&article_id=..&<url>')] + $result
```
`+ $result` giữ nguyên toàn bộ cột (`article_id`, `name`, `author`, `status`, `description`, `image`, `meta_*`, `topic_id`, `date_modified`, …).

Bổ sung cho shell: `stores` (store 0 = `config_name` + `getStores()`), `languages`, `filter_*`, `sort_*`, `pagination` (URL có `{page}`), `total`, `page`, `limit`, `results` (chuỗi `text_pagination`), `add`, `delete`, `enable`, `disable`, `list`, `user_token`, `header`, `column_left`, `footer`.

**A2.1.6 Công thức `text_pagination`** (dùng chung toàn admin):
```
from  = total ? (page-1)*limit + 1 : 0
to    = ((page-1)*limit) > (total-limit) ? total : (page-1)*limit + limit
pages = ceil(total/limit)
sprintf(text_pagination, from, to, total, pages)
```

### A2.2 Form (`cms/article.form`)

**Dữ liệu nạp** (`admin/controller/cms/article.php:293-390`):

| Key | Nguồn | Mặc định khi thêm mới |
|---|---|---|
| `article_id` | `getArticle()` | `0` |
| `text_form` | `text_add` / `text_edit` | |
| `languages` | `localisation/language->getLanguages()` | |
| `placeholder` | `tool/image->resize('no_image.png', config_image_default_width, config_image_default_height)` | |
| `article_description` | `getDescriptions(article_id)` — **keyed by language CODE** (`en-gb`), không phải language_id | `[]` |
| `article_description[code].thumb` | resize nếu `is_file(DIR_IMAGE . html_entity_decode(image))`, ngược lại `placeholder` | |
| `author` | `article.author` | `$this->user->getFirstName() . ' ' . $this->user->getLastName()` |
| `topics` | `cms/topic->getTopics()` (không filter → mọi topic của `config_language_id`, không lọc store/status) | |
| `topic_id` | `article.topic_id` | `0` |
| `stores` | `[{0, config_name}, ...getStores()]` | |
| `article_store` | `getStores(article_id)` | `[0]` |
| `status` | `article.status` | `true` |
| `article_seo_url` | `design/seo_url->getSeoUrlsByKeyValue('article_id', id)` → `[store_id][language_id] = keyword` | `[]` |
| `layouts` | `design/layout->getLayouts()` | |
| `article_layout` | `getLayouts(article_id)` → `[store_id] = layout_id` | `[]` |

**Trường bắt buộc trong view mà controller KHÔNG cung cấp** (bug, xem A11):
- `article_tags` (mảng `{tag_id,name}`) — `article_form.twig:121` lặp `{% for article_tag in article_tags %}` → luôn rỗng ⇒ **không thể thấy tag đã gán**.
- `master_id`, `override` — chỉ dùng cho master product, không áp dụng.
- `ckeditor` — biến `data-lang` của CKEditor.
- `tab_general`, `tab_data`, `tab_seo`, `tab_design`, `text_none`, `button_save`, `button_edit`, `button_clear`, `button_back` đến từ `admin/language/en-gb/default.php` (đã có).
- `view/javascript/article.js` **không tồn tại** → autocomplete tag không hoạt động.

**Hợp đồng POST** (tên field chính xác):

```
article_id                                  (hidden, 0 = thêm)
article_description[<language_id>][name]
article_description[<language_id>][description]
article_description[<language_id>][image]
article_description[<language_id>][meta_title]
article_description[<language_id>][meta_description]
article_description[<language_id>][meta_keyword]
author
topic_id                                    (select, 0 = none)
tag                                         (text, autocomplete — không dùng ở server)
article_tag[]                               (hidden, tag_id — do JS sinh)
article_store[]                             (checkbox, store_id)
status                                      (switch 0/1)
article_seo_url[<store_id>][<language_id>]  (keyword)
article_layout[<store_id>]                  (layout_id hoặc '')
```

Lưu ý: form gửi `article_description` **keyed by language_id**, nhưng khi nạp lại thì keyed by language **code**. Đây là chủ ý (view tra `article_description[language.code]`), không phải bug — nhưng khi rebuild phải giữ đúng: input dùng `language_id`, output dùng `code`.

### A2.3 `cms/article.save` — validation chính xác

Thứ tự thực thi:

```
1. load language cms/article
2. if !hasPermission('modify','cms/article') → error.warning = error_permission
3. $required = [article_id=>0, article_description=>[], author=>'', status=>0, article_seo_url=>[]]
   $post_info = $_POST + $required          // KHÔNG có topic_id, article_tag, article_store, article_layout
4. foreach article_description as language_id => value:
     a. oc_validate_length(value.name, 1, 255)      else error['name_<lid>']        = error_name
     b. oc_validate_length(value.meta_title,1,255)  else error['meta_title_<lid>']  = error_meta_title
5. oc_validate_length(post.author, 3, 64)           else error['author']            = error_author
6. if post.article_seo_url:
     foreach store_id => language => keyword:
       a. oc_validate_length(keyword,1,64)          else error['keyword_<sid>_<lid>'] = error_keyword
       b. oc_validate_path(keyword)                 else error['keyword_<sid>_<lid>'] = error_keyword_character
       c. seo = getSeoUrlByKeyword(keyword, store_id)
          if seo && (!article_id || seo.key != 'article_id' || seo.value != article_id)
                                                    else error['keyword_<sid>_<lid>'] = error_keyword_exists
7. if isset(error) && !isset(error.warning) → error.warning = error_warning
8. if !$json:
     article_id ? editArticle(id, post) : article_id = addArticle(post)
     json.success = text_success
9. output JSON
```

**Chi tiết từng rule:**

| Rule | Hàm | Định nghĩa chính xác |
|---|---|---|
| Độ dài | `oc_validate_length($s,$min,$max)` | `oc_strlen(trim($s)) >= $min && <= $max`. `oc_strlen` = `mb_strlen(...,'UTF-8')` nếu có mbstring. **Trim trước khi đo.** |
| Đường dẫn SEO | `oc_validate_path($s)` | `!preg_match('/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u', $s)` → cho phép chữ Latin/Cyrillic/Greek, số, `/`, `-`, `_`. **Không** cho phép khoảng trắng, dấu chấm, `%`, emoji. |
| Unique SEO | `getSeoUrlByKeyword($kw,$store_id)` | `WHERE (keyword = :kw OR LCASE(keyword) LIKE '%/:kw') AND store_id = :sid` — **không lọc language_id** ⇒ keyword trùng ở bất kỳ ngôn ngữ nào trong cùng store đều bị chặn. So khớp cả "path tail" (`abc/xyz` chặn `xyz`). |
| Cho phép giữ keyword của chính mình | điều kiện `seo.key == 'article_id' && seo.value == article_id` | |

**Không validate (khoảng trống phải quyết định khi rebuild):**
- `topic_id` có tồn tại không.
- `article_store` rỗng (article không thuộc store nào = vô hình hoàn toàn).
- `article_tag[]` có tồn tại trong `tag` không.
- `article_layout[store_id]` có tồn tại trong `layout` không.
- `meta_description`, `meta_keyword`: **không** kiểm độ dài dù cột là varchar(255) → MySQL non-strict sẽ cắt âm thầm.
- `description` rỗng được chấp nhận.
- Không kiểm `language_id` hợp lệ.

### A2.4 Ranh giới "transaction" của `addArticle`

`admin/model/cms/article.php:32` — tuần tự, **không transaction**:

```sql
-- 1
INSERT INTO article SET topic_id=:topic_id, author=:author, status=:status,
       date_added=NOW(), date_modified=NOW();
-- article_id = LAST_INSERT_ID()
-- 2  (lặp theo language)
INSERT INTO article_description SET article_id, language_id, image, name, description,
       meta_title, meta_description, meta_keyword;
-- 3  (lặp theo article_tag[])
INSERT INTO article_to_tag SET article_id, tag_id;
-- 4  (lặp theo article_store[])
INSERT INTO article_to_store SET article_id, store_id;
-- 5  (lặp theo article_seo_url[store][lang])
INSERT INTO seo_url SET store_id, language_id, key='article_id', value=:article_id,
       keyword, sort_order=0;
-- 6  (lặp theo article_layout[store] — BỎ QUA nếu layout_id rỗng)
INSERT INTO article_to_layout SET article_id, store_id, layout_id;
-- 7
cache->delete('article')
```

Điểm cần lưu ý khi rebuild:
- Bước 6 **bỏ qua** layout rỗng (`if ($layout_id)`), nên "không override" = không có dòng.
- Bước 5 **không bỏ qua** keyword rỗng nếu client gửi chuỗi rỗng? Thực tế validate bước 6 ở controller chặn keyword < 1 ký tự, nên không lọt. Nhưng nếu gọi model trực tiếp (API) thì lọt.
- `topic_id` được dùng **không có `??`** → nếu thiếu key sẽ là PHP warning + `(int)null = 0`.
- `status` ghi bằng `(bool)` rồi nội suy vào SQL: `true → '1'`, `false → ''` (MySQL hiểu là 0).

### A2.5 `editArticle` — replace-toàn-bộ

`admin/model/cms/article.php:102`:

```sql
UPDATE article SET topic_id=:t, author=:a, status=:s, date_modified=NOW() WHERE article_id=:id;
-- date_added KHÔNG đổi
DELETE FROM article_description WHERE article_id=:id;   → re-insert tất cả
DELETE FROM article_to_tag      WHERE article_id=:id;   → re-insert
DELETE FROM article_to_store    WHERE article_id=:id;   → re-insert
DELETE FROM seo_url WHERE key='article_id' AND value LIKE :id; → re-insert
DELETE FROM article_to_layout   WHERE article_id=:id;   → re-insert
cache->delete('article')
```

Hệ quả nghiệp vụ:
- **Mọi** description bị xoá rồi tạo lại ⇒ nếu client chỉ gửi 1 ngôn ngữ, các ngôn ngữ khác **mất**.
- `article_to_store` bị xoá sạch ⇒ nếu form không gửi `article_store[]` (user bỏ tick hết) thì article mất khỏi mọi store.
- SEO URL bị xoá theo `key+value` (LIKE) — nếu `value` là `1` thì `LIKE '1'` cũng khớp `1`, `10`..`19`? Không: `LIKE '1'` không có `%` nên chỉ khớp đúng `'1'`. An toàn.
- `article_rating` và `article_comment` **không** bị chạm.

### A2.6 `deleteArticle` — cascade

`admin/model/cms/article.php:190`:

| Bảng | Hành động |
|---|---|
| `article` | DELETE theo `article_id` |
| `article_description` | DELETE |
| `article_to_tag` | DELETE |
| `article_to_store` | DELETE |
| `article_comment` | DELETE **tất cả comment của article** (`deleteCommentsByArticleId`) |
| `seo_url` | DELETE `key='article_id' AND value=:id` |
| `article_to_layout` | DELETE |
| `article_rating` | **KHÔNG XOÁ** → rác vĩnh viễn |
| `task` | không |
| file JSON SSR | xoá qua event `ssr.article.delete` ⇢ `task/catalog/article.delete` |

`deleteCommentsByArticleId` gọi `cache->delete('topic')` (không phải `'comment'`) — vô hại nhưng sai key.

### A2.7 Kích hoạt / vô hiệu hoá

`cms/article.enable|disable`: đọc `selected[]`, kiểm `modify`, rồi:

```php
foreach ($selected as $topic_id) {                       // tên biến sai (copy-paste)
    $this->model_cms_article->editStatus((int)$topic_id, true|false);
}
```

**`editStatus` không tồn tại trong `admin/model/cms/article.php`** (đã đối chiếu danh sách method). ⇒ gọi method không tồn tại ⇒ `Error: Call to undefined method` ⇒ HTTP 500, không có JSON. Xem A11.

### A2.8 Nút "Calculate Ratings" trên list article

`cms/article.rating`:

```php
$task_data = ['code'=>'article', 'action'=>'task/catalog/article.rating', 'args'=>[]];
$this->model_setting_task->addTask($task_data);   // KHÔNG load->model('setting/task')
```

Hai lỗi độc lập:
1. `model_setting_task` chưa được load ⇒ `__get` ném `Could not call registry key model_setting_task` ⇒ 500.
2. Kể cả load được, `task/catalog/article.rating` **không tồn tại** (`task/catalog/article.php` chỉ có `index`, `list`, `info`, `delete`) ⇒ task `failed`.

Rebuild: đặt rating recalculation ở `cms/comment.rating` (đang hoạt động) và bỏ endpoint này, hoặc implement `task/catalog/article.rating` tính lại toàn bộ.

### A2.9 Hợp đồng model (chữ ký chính xác)

```php
addArticle(array $data): int
editArticle(int $article_id, array $data): void
editRating(int $article_id, int $rating): void
deleteArticle(int $article_id): void
getArticle(int $article_id): array          // JOIN article_description theo config_language_id; KHÔNG lọc status/store
getArticles(array $data = []): array
getTotalArticles(array $data = []): int
addDescription(int $article_id, int $language_id, array $data): void
deleteDescriptions(int $article_id): void
deleteDescriptionsByLanguageId(int $language_id): void
getDescriptions(int $article_id): array     // keyed by language code
getDescriptionsByLanguageId(int $language_id): array
addTag(int $article_id, int $tag_id): void
deleteTags(int $article_id): void
deleteTagsByTagId(int $tag_id): void
getTags(int $article_id): array             // trả về mảng tag_id (int[])
addStore/deleteStores/getStores
addLayout/deleteLayouts/deleteLayoutsByLayoutId/getLayouts/getTotalLayoutsByLayoutId
editCommentStatus(int $article_comment_id, bool $status): void
editCommentRating(int $article_id, int $article_comment_id, int $rating): void
deleteComment(int $article_comment_id): void
deleteCommentsByArticleId(int $article_id): void
getComment(int $article_comment_id): array
getRatings(int $article_id, int $article_comment_id = 0): array
getComments(array $data = []): array
getTotalComments(array $data = []): int
```

`getArticle()` **không lọc `status`** — khác với catalog model (lọc status=1 và store). Điều này cho phép admin sửa article đã tắt.

---

## A3. Topic CRUD

### A3.1 Topic KHÔNG phân cấp

`oc_topic` chỉ có `topic_id`, `status`, `sort_order`. **Không có `parent_id`, không có closure table, không có `topic_path`.** Topic là "blog category" phẳng, một cấp. Mọi giả định "hierarchical" trong yêu cầu là **sai** — cần ghi rõ trong tài liệu rebuild để không ai implement cây.

### A3.2 Danh sách (`cms/topic`)

| Tham số | Cast | Mặc định |
|---|---|---|
| `filter_store_id` | int | `''` |
| `filter_language_id` | raw | `''` (không dùng) |
| `filter_status` | raw | `''` |
| `sort` | string | **`sort_order`** |
| `order` | string | `ASC` |
| `page` | int | 1 |

`getTopics($filter_data)` (`admin/model/cms/topic.php:222`): `WHERE td.language_id = :lid`, optional `filter_name` (LIKE không wildcard — cùng lỗi A2.1.3), `filter_store_id`, `filter_status`. `sort_map = {name: td.name, status: t.status, sort_order: t.sort_order}`. `ORDER BY t.sort_order` mặc định.

**Cache**: `getTopics` và `getTopic` đọc/ghi `cache->get('topic.' . md5($sql))`. `addTopic`/`editTopic`/`deleteTopic` gọi `cache->delete('topic')` (glob `cache.topic.*`). Article save **không** xoá cache topic.

### A3.3 Form (`cms/topic.form`)

Giống article nhưng:

| Key | Ghi chú |
|---|---|
| `topic_description` | keyed by language **code** |
| `topic_store` | mặc định `[0]` |
| `sort_order` | mặc định `0` |
| `status` | mặc định `true` |
| `topic_seo_url` | `[store][language] = keyword` |
| `topic_layout` | `[store] = layout_id` |
| `topics` | không có (topic không lồng nhau) |
| `author`, `article_tag` | không có |

Không có `placeholder` resize cho topic? Có — `placeholder` được set giống article.

**Bug view**: `topic_form.twig:54` dùng `topic_description[language.language_id]` cho `input hidden image`, trong khi thumb dùng `topic_description[language.code]` ⇒ khi sửa topic, ô image **luôn rỗng** ⇒ lưu sẽ **xoá ảnh** của mọi ngôn ngữ (vì `editTopic` xoá + insert lại description).

**Bug CKEditor path**: topic dùng `view/javascript/ckeditor/ckeditor.js`, article dùng `assets/ckeditor/ckeditor.js`. Cả hai **không tồn tại** trong build này (`assets/` chỉ có codemirror, curlytag, fontawesome, framework, markdown, yaml).

### A3.4 `cms/topic.save` — validation

```
1. !hasPermission('modify','cms/topic') → error.warning = error_permission
2. $required = [topic_id=>0, topic_description=>[], sort_order=>0, status=>1,
                topic_store=>[], topic_seo_url=>[], topic_layout=>[]]
3. foreach topic_description[language_id]:
     oc_validate_length(name,1,255)       else error['name_<lid>']
     oc_validate_length(meta_title,1,255) else error['meta_title_<lid>']
4. SEO: giống hệt article nhưng key = 'topic_id'
5. if error && !warning → error.warning = error_warning
6. add/edit; json.topic_id khi thêm; json.success
```

**Khác biệt so với article**: topic **không** validate `author` (không có author). Không có khác biệt nào khác về SEO.

**Lưu ý**: `$required` có `topic_store => []` và `topic_layout => []` nhưng **không** có `topic_description` default — nếu client không gửi, vòng lặp rỗng ⇒ topic không có description ⇒ vô hình ở storefront (mọi query storefront JOIN `topic_description`).

### A3.5 `addTopic` / `editTopic` / `deleteTopic`

```sql
-- addTopic
INSERT INTO topic SET sort_order=:so, status=:st;   -- KHÔNG set date_added/date_modified (không có cột)
-- topic_id = LAST_INSERT_ID()
INSERT topic_description (mỗi language)
INSERT topic_to_store   (mỗi store)
INSERT seo_url (key='topic_id')
INSERT topic_to_layout  (chỉ khi layout_id != 0)
cache->delete('topic')

-- editTopic  (replace-toàn-bộ, giống article)
UPDATE topic SET sort_order, status WHERE topic_id
DELETE+INSERT topic_description / topic_to_store / seo_url / topic_to_layout
cache->delete('topic')

-- deleteTopic
DELETE FROM topic WHERE topic_id
DELETE topic_description / topic_to_store
DELETE seo_url (key='topic_id')
DELETE topic_to_layout
cache->delete('topic')
-- KHÔNG chạm article.topic_id  ⇒ article mồ côi topic_id trỏ vào topic đã xoá
```

`deleteTopic` **không** kiểm tra còn article hay không (khác `deleteCategory` của catalog có kiểm tra). Không có "unassign".

### A3.6 Enable/disable topic

Cùng lỗi A2.7: `model_cms_topic->editStatus()` không tồn tại ⇒ 500.

---

## A4. Article comments (admin)

### A4.1 Danh sách (`cms/comment`)

**Filter GET:**

| Tham số | Truyền vào model là | Model có dùng? |
|---|---|---|
| `filter_keyword` | `filter_keyword` | Có — `LCASE(ac.comment) LIKE '%kw%'` |
| `filter_article` | `filter_article` | Có — `LCASE(ad.name) LIKE 'kw%'` (tiền tố) |
| `filter_customer` | `filter_customer` | **KHÔNG** — model đọc `filter_customer_id` (int) ⇒ filter khách hàng là no-op |
| `filter_status` | `filter_status` | Có — `ac.status = (bool)value` |
| `filter_date_from` | `filter_date_from` | **KHÔNG** — model đọc `filter_date_added` (so sánh `DATE()=DATE()`) |
| `filter_date_to` | `filter_date_to` | **KHÔNG** |
| `page` | | Có |

**Phân trang lệch**: controller đặt `start = (page-1)*10`, `limit = 10` **hardcode**, nhưng `$data['limit'] = config_pagination_admin` (mặc định 20) cho component `<x-pagination>`. ⇒ component tính số trang sai (dùng 20) trong khi query lấy 10. Rebuild: dùng một nguồn duy nhất.

**Query `getComments`** (`admin/model/cms/article.php:913`):

```sql
SELECT *, ac.rating, ac.status, ac.date_added
FROM article_comment ac
LEFT JOIN article a  ON (ac.article_id = a.article_id)
LEFT JOIN article_description ad ON (ac.article_id = ad.article_id)
WHERE ad.language_id = config_language_id
  [AND LCASE(ac.comment) LIKE '%kw%']
  [AND LCASE(ad.name) LIKE 'art%']
  [AND ac.customer_id = :cid]
  [AND LCASE(ac.author) LIKE 'aut%']
  [AND ac.status = :bool]
  [AND DATE(ac.date_added) = DATE(:date)]
ORDER BY ac.date_added DESC          -- LUÔN DESC, bỏ qua sort/order
LIMIT start, limit
```

Hệ quả: comment của article **không có description ở ngôn ngữ admin hiện tại** bị ẩn hoàn toàn (`INNER`-effective do `WHERE ad.language_id`).

**`getTotalComments`** (`:987`) — **thiếu JOIN `article_description`** nhưng vẫn tham chiếu `ad.name` khi có `filter_article` ⇒ **SQL error "Unknown column 'ad.name'"**. Không filter article thì chạy được.

**Dữ liệu trả cho view** mỗi comment:

```php
['article'       => name của article (getArticle() từng dòng — N+1 query),
 'article_edit'  => url('cms/article.form', '...&article_id=..'),
 'customer_edit' => customer_id ? url('customer/customer.form','...&customer_id=..') : '',
 'comment'       => nl2br(comment),
 'date_added'    => date(datetime_format, ...),
 'approve'       => status==0 ? url('cms/comment.approve','...&article_comment_id=..') : '',
 'spam'          => url(...),
 'delete'        => url(...)] + $result
```

### A4.2 Approve

`cms/comment.approve`:

```
selected[] = POST['selected'] ?? []
if GET['article_comment_id'] → selected[] = (int) đó     // dùng cho nút 1 dòng
!hasPermission('modify','cms/comment') → error (string)

foreach selected as id:
    info = getComment(id)                    // KHÔNG lọc status
    if info:
        editCommentStatus(id, true)
        if info.customer_id:
            customer->editCommenter(customer_id, true)          -- customer.commenter = 1
            results = getComments(['filter_customer_id'=>cid, 'filter_status'=>0])
            foreach results: editCommentStatus(id, true)        -- duyệt LUÔN mọi comment đang chờ của khách
json.success = text_success
```

**Quy tắc nghiệp vụ ẩn**: duyệt 1 comment của một khách đã đăng ký ⇒ **duyệt toàn bộ comment đang chờ của khách đó** và set `customer.commenter = 1` (từ đó comment của họ auto-approve, xem A7.4).

`editCommentStatus` gọi `cache->delete('topic')` — sai key (nên là `comment`), nhưng vô hại vì catalog cache key là `comment.<md5>`; **hệ quả thực**: comment vừa duyệt vẫn nằm trong cache cũ tới khi hết TTL ⇒ storefront có thể chưa thấy ngay.

### A4.3 Spam

```
foreach selected as id:
    info = getComment(id)
    if info:
        editCommentStatus(id, false)          -- status = 0 (KHÔNG xoá ngay)
        if info.customer_id:
            customer->editCommenter(customer_id, false)   -- commenter = 0
            customer->addHistory(customer_id, 'SPAMMER!!!')  -- ghi customer_history
            results = getComments(['filter_customer_id'=>cid])   -- KHÔNG lọc status
            foreach results: deleteComment(id)     -- XOÁ VĨNH VIỄN mọi comment của khách
json.success
```

**Đối xứng không hoàn hảo**: approve chỉ duyệt comment `status=0`; spam xoá **tất cả** comment của khách (kể cả đã duyệt). Đây là hành vi phá huỷ — cần xác nhận lại với stakeholder khi rebuild (đề xuất: chỉ soft-flag, không xoá).

`deleteComment` cũng không xoá `article_rating` của comment ⇒ rating mồ côi.

### A4.4 Delete

Chỉ `deleteComment(id)` cho từng id. Không cascade rating, không cascade reply (comment con có `parent_id` trỏ tới comment đã xoá ⇒ reply mồ côi, vẫn hiển thị nếu status=1 nhưng không bao giờ được liệt kê vì list chỉ lấy `parent_id=0`).

### A4.5 Cấu trúc parent/reply

- `article_comment.parent_id` = 0 ⇒ comment gốc; > 0 ⇒ reply **1 cấp** (reply của reply vẫn có `parent_id` = comment gốc nếu UI gửi đúng, nhưng không có ràng buộc).
- Storefront list chỉ lấy `parent_id = 0`; reply lấy theo `parent_id = X`.
- Admin **không** hiển thị cấu trúc cây, không hiển thị `parent_id`, không có filter "chỉ comment gốc".
- Xoá comment cha **không** xoá comment con.

### A4.6 Trường dữ liệu comment

| Cột | Nguồn | Ghi chú |
|---|---|---|
| `author` | khách nhập (`post.author`) | 3..25 ký tự; **không** lấy từ customer.firstname |
| `comment` | khách nhập | 2..1000 theo code (message nói 25..1000) |
| `ip` | `oc_get_ip()` | thứ tự header: `HTTP_CF_CONNECTING_IP` → `HTTP_X_FORWARDED_FOR` → `HTTP_X_REAL_IP` → `HTTP_X_CLIENT_IP` → `HTTP_CLIENT_IP` → `HTTP_X_CLUSTER_CLIENT_IP` → `REMOTE_ADDR`; lấy phần trước dấu `,` đầu tiên |
| `customer_id` | `$this->customer->getId()` | 0 nếu không đăng nhập (nhưng storefront bắt buộc login) |
| `status` | tính toán, xem A7.4 | |
| `rating` | cache `like - dislike` của comment | |

---

## A5. Article rating

### A5.1 Bảng `article_rating` — ghi như thế nào

Chỉ **storefront** ghi (`catalog/model/cms/article.php`):

```php
addRating(article_id, article_comment_id, bool rating):
  INSERT INTO article_rating SET article_comment_id, article_id,
         store_id = config_store_id, customer_id = $this->customer->getId(),
         rating = (bool)rating,        -- 1 = like, 0 = dislike
         ip = oc_get_ip(), date_added = NOW()

deleteRating(article_id, article_comment_id):
  DELETE FROM article_rating
  WHERE article_comment_id = :cid AND article_id = :aid AND customer_id = :me
```

Luồng `cms/comment.rate` (storefront):
1. Kiểm `comment_token` (session) — sai ⇒ `error_token`.
2. Kiểm đăng nhập — sai ⇒ `error_login`.
3. Kiểm article tồn tại (catalog `getArticle` — lọc status=1 + store) — sai ⇒ `error_article`.
4. Nếu `article_comment_id > 0`: kiểm comment tồn tại **và status=1** (catalog `getComment`) — sai ⇒ `error_article_comment`.
5. `deleteRating(aid, cid)` rồi `addRating(aid, cid, rate)` ⇒ **mỗi khách 1 phiếu / article (cid=0) hoặc / comment (cid>0)**.
6. `getRatings(aid, cid)` → đếm `rating=1` (like) và `rating=0` (dislike).
7. `cid == 0` ⇒ `editRating(article_id, like - dislike)` (cập nhật `article.rating`).
   `cid > 0` ⇒ `editCommentRating(article_id, cid, like - dislike)` (cập nhật `article_comment.rating`).
8. `json.success = text_rating`.

### A5.2 Công thức tổng hợp

```
article.rating        = (#like cấp article) − (#dislike cấp article)      -- Ý ĐỊNH
article_comment.rating = (#like của comment) − (#dislike của comment)
```

**Lỗi nghiêm trọng**: `getRatings($article_id, $article_comment_id = 0)` chỉ thêm điều kiện `article_comment_id` **khi tham số khác 0**. Với `cid = 0` (rating cấp article) query **không lọc** ⇒ gộp **toàn bộ** rating của article, kể cả rating của từng comment.

⇒ `article.rating` thực tế = `Σ(like) − Σ(dislike)` trên **mọi** comment + article. Rating article bị "phình" theo số comment. Rebuild phải tách: `WHERE article_comment_id = 0` cho rating cấp article.

### A5.3 Tính lại hàng loạt — `cms/comment.rating`

```
page = GET['page'] ?? 1 ; limit = 100
!hasPermission('modify','cms/comment') → error

filter_data = ['sort'=>'date_added','order'=>'ASC','start'=>(page-1)*100,'limit'=>100]
results = getComments(filter_data)        -- model bỏ qua sort/order ⇒ thực tế DESC
foreach result:
    like=0; dislike=0
    foreach getRatings(article_id, article_comment_id) as r:
        r.rating==1 → like = r.total
        r.rating==0 → dislike = r.total
    editCommentRating(article_id, article_comment_id, like - dislike)

comment_total = getTotalComments()        -- tổng TẤT CẢ comment (mọi status, mọi article)
start = (page-1)*100 ; end = start > total-100 ? total : start+100
if end < total:
    json.text = sprintf(text_next, start ?: 1, end, total)
    json.next = url('cms/comment.rating', '...&page='.(page+1), true)   -- URL tuyệt đối
else:
    json.success = text_success ; json.next = ''
```

Đặc điểm: client phải **lặp** gọi `json.next` cho tới khi nhận `success`. Đây là pattern "batch job qua AJAX" — dùng lại được cho rebuild.

Lưu ý: vì `getComments` lọc `ad.language_id = config_language_id`, comment của article không có description ngôn ngữ đó **không được tính lại**.

### A5.4 Rating ở admin

Admin **không** tạo/sửa `article_rating`. Admin chỉ:
- hiển thị `article.rating` ở list article;
- hiển thị `article_comment.rating` ở list comment;
- tính lại qua `cms/comment.rating`;
- `editRating`/`editCommentRating` trong admin model là **cùng công thức** với catalog.

---

## A6. Anti-spam

### A6.1 CRUD

Bảng `oc_antispam(antispam_id, keyword varchar(64))`, index trên `keyword` (**không unique**).

| Action | Logic |
|---|---|
| `cms/antispam` (index) | filter `filter_keyword`; `add`, `delete`, `list`, `filter_keyword`, `user_token` |
| `cms/antispam.list` | `getAntispams(['filter_keyword','start','limit'])`; mỗi dòng thêm `edit` URL |
| `cms/antispam.form` | `antispam_id` (0 nếu thêm), `keyword` ('' nếu thêm), `text_form`, breadcrumbs, `save`, `back` |
| `cms/antispam.save` | xem dưới |
| `cms/antispam.delete` | `selected[]` → `deleteAntispam(id)` từng dòng |

`cms/antispam.save`:

```
!hasPermission('modify','cms/antispam') → error.warning = error_permission
$required = [antispam_id => 0, keyword => '']
if !oc_validate_length(keyword, 1, 64) → error.keyword = error_keyword
if !$json:
    antispam_id ? editAntispam(id, post) : antispam_id = addAntispam(post)
    json.success
```

**Không** kiểm trùng keyword, dù language file có `error_keyword_exists` (không dùng). Không có `error_warning` fallback (khác article/topic) ⇒ nếu chỉ có `error.keyword`, không có `error.warning` chung.

`getAntispams` (`admin/model/cms/antispam.php:100`):

```sql
SELECT * FROM antispam
[WHERE LCASE(keyword) LIKE :kw]      -- không wildcard ⇒ khớp chính xác
ORDER BY <sort|keyword> <ASC|DESC>
LIMIT start, limit
```
Controller **không** truyền `sort`/`order` ⇒ luôn `ORDER BY keyword ASC`.

**Bug URL phân trang** (`admin/controller/cms/antispam.php:140-146`):
```php
$url = '';
if (isset($_GET['filter_keyword'])) {
    $url = '&filter_keyword' . http_build_query(array_intersect_key($_GET, array_flip($allowed)));
}
```
Thiếu dấu `=` ⇒ URL thành `&filter_keywordfilter_keyword=abc&page=2`. Filter mất khi chuyển trang.

### A6.2 Cách dùng lúc runtime — thuật toán so khớp

`catalog/model/cms/antispam.php`:

```php
public function getSpam(string $comment): int {
    $query = $this->db->query(
      "SELECT COUNT(*) AS total FROM antispam
       WHERE '" . $this->db->escape(str_replace(' ', '', $comment)) . "'
             LIKE CONCAT('%', keyword, '%')"
    );
    return (int)$query->row['total'];
}
```

Diễn giải chính xác:

1. Bỏ **toàn bộ dấu cách** khỏi nội dung người dùng (`str_replace(' ', '', ...)`) — chỉ space `' '`, **không** bỏ tab/newline/nbsp.
2. Escape chuỗi đó và dùng làm **vế trái** của `LIKE`.
3. Pattern = `%<keyword>%` cho **từng** keyword trong bảng.
4. Trả về **số keyword khớp** (không phải boolean).
5. Caller coi `> 0` là spam (`if (... && !$spam)`).

Hệ quả:
- So khớp **substring không phân biệt hoa/thường** (phụ thuộc collation của DB, thường `utf8mb4_general_ci`).
- Bỏ space ở **comment** nhưng **không** bỏ space ở **keyword** ⇒ keyword có space sẽ không bao giờ khớp (vì comment đã bị xoá space). ⇒ **Keyword phải là 1 từ không space**.
- Không có word-boundary: keyword `sex` khớp `sussex`, `Essex`.
- Không dùng cho `review` sản phẩm, `contact`, hay `account` — **chỉ** dùng trong `catalog/controller/cms/comment.add`.

### A6.3 Nơi gọi duy nhất

`catalog/controller/cms/comment.php::add()`:

```php
$this->load->model('cms/antispam');
$spam = $this->model_cms_antispam->getSpam($post_info['comment']);

if ($this->customer->isCommenter())            $status = 1;   // khách đã được duyệt
elseif ($this->config->get('config_comment_approve') && !$spam) $status = 1;
else                                            $status = 0;
```

Không có antispam cho: review sản phẩm (`catalog/controller/product/product.php`), contact form, registration. Nếu yêu cầu nói "contact/review" — **không đúng với build này**.

---

## A7. Hành vi CMS ở storefront (tóm tắt — chi tiết ở `01-catalog.md`)

### A7.1 Route & SEO

| Route | SEO keyword (seed) | Ghi chú |
|---|---|---|
| `cms/topic` | `cms` | trang blog + chi tiết article (delegate) |
| `cms/comment` | — | fragment |
| `cms/comment.list` | — | fragment AJAX |
| `cms/comment.reply` | — | fragment AJAX |
| `cms/comment.add` | — | POST JSON |
| `cms/comment.rate` | — | GET JSON (dùng `comment_token`) |
| `cms/article` | — | **KHÔNG TỒN TẠI** (xem A7.6) |

### A7.2 `cms/topic` — trang blog

```
GET params: search, tag, topic_id, author, sort (date_added|rating), order (ASC|desc), page
```

- Nếu có `article_id` ⇒ `return new Action('cms/article')` — **controller đích không tồn tại**.
- `topic_info = getTopic(topic_id)` (catalog): lọc `language_id`, `store_id = config_store_id`, `status = 1`. Nếu có ⇒ set title/meta từ topic, breadcrumb thêm topic.
- `image` = `config_url . 'image/' . image` nếu file tồn tại, ngược lại `''` (không resize).
- Danh sách article: `getArticles(filter_search, filter_topic_id, filter_author, filter_tag, sort, order, start, limit=config_pagination)`.
- Mỗi article: `description` = `strip_tags(html_entity_decode(...))`, `trim`, cắt tại `config_article_description_length` (mặc định **600**) + `'..'`; `image`; `filter_author` URL; `comment_total = getTotalComments(article_id, ['parent_id'=>0])` (chỉ status=1); `date_added`; `href` = `cms/topic&article_id=..`.
- Sidebar `topics = getTopics()` (status=1, store, language, `ORDER BY sort_order DESC`).
- Sorts: `date_added-ASC`, `date_added-desc`, `rating-ASC`, `rating-desc` (order chữ thường).
- Canonical + `prev`/`next` link theo page.
- `column_left/right/content_top/content_bottom` được nạp.

### A7.3 Tìm kiếm article (catalog model)

`catalog/model/cms/article.php::getArticles`:

```sql
WHERE ad.language_id = :lid AND a2s.store_id = :sid AND a.status = 1
[AND ( (ad.name LIKE '%w1%' OR ad.name LIKE '%w2%' ...)
       OR ad.description LIKE '%<full search>%'
       OR (ad.tag LIKE '%w1%' OR ...) )]
[AND a.topic_id = :tid] [AND a.author = :author]
ORDER BY a.<rating|date_added> <ASC|DESC>
```

- Tách `search` theo space, `preg_replace('/\s+/',' ')` + `trim`, `array_filter`.
- **`ad.tag` không tồn tại** ⇒ mọi tìm kiếm có `filter_search` đều **SQL error** (Unknown column `ad.tag`). Xem A8.4.
- `filter_tag` được truyền vào nhưng **không được dùng** trong SQL.
- Cache: `cache->get('article.'.md5($sql))`.

### A7.4 Gửi comment (`cms/comment.add`)

Điều kiện & thứ tự:

| # | Điều kiện | Lỗi |
|---|---|---|
| 1 | `comment_token` GET == `session.data['comment_token']` | `error.warning = error_token` |
| 2 | `$this->customer->isLogged()` | `error.warning = error_login` |
| 3 | `getArticle(article_id)` (status=1, đúng store) | `error.warning = error_article` |
| 4 | `oc_validate_length(author, 3, 25)` | `error.author = error_author` |
| 5 | `oc_validate_length(comment, 2, 1000)` | `error.comment = error_comment` (message: "between 25 and 1000") |
| 6 | Nếu `config_comment_interval > 0`: lấy comment gần nhất của **customer** trên **article này** (`limit 1`, sort date_added desc); nếu `date_added + interval minutes >= now()` | `error.warning = sprintf(error_interval, interval)` |
| 7 | Captcha (nếu `config_captcha` bật và `'comment' in config_captcha_page`) | `error.captcha` |
| 8 | `config_comment_status == 1` | `error.warning = error_status` |
| 9 | Antispam + auto-approve (A6.3) | — |

Ghi chú: `comment_token` được sinh mỗi lần render `cms/comment.index` = `oc_token(32)` và lưu `session.data['comment_token']` ⇒ **một token dùng cho cả add/rate/reply**; mở tab khác sẽ ghi đè token cũ.

`addComment` (catalog model) ghi: `article_id`, `parent_id`, `customer_id`, `author`, `comment`, `ip`, `status`, `date_added=NOW()`; `cache->delete('comment')`.

Kết quả: `status=1` ⇒ `json.success = text_success`; `status=0` ⇒ `json.success = text_queue` (vẫn HTTP 200, không phải error).

### A7.5 Hiển thị & trả lời

- `cms/comment.getList`: `parent_id=0`, `status=1`, `sort` ∈ {rating, date_added}, `order` ∈ {ASC, DESC}, `limit = 5` hardcode.
- `cms/comment.getReplies`: `parent_id = X`, `sort=date_added`, `order=ASC`, `limit=5`, trả `next` nếu còn.
- Mỗi comment có URL `like`, `dislike`, `reply`, `reply_add`, `reply_total`.
- `cms/comment.list` dựng URL phân trang có `customer_token=` — **key không tồn tại** trong session ⇒ PHP warning + tham số rỗng.

### A7.6 Trạng thái storefront CMS trong build này (rất quan trọng)

| Hạng mục | Trạng thái |
|---|---|
| `catalog/controller/cms/topic.php` | Có, hoạt động (trừ nhánh `article_id`) |
| `catalog/controller/cms/article.php` | **KHÔNG CÓ** ⇒ trang chi tiết article không tồn tại; `cms/topic&article_id=..` ném lỗi |
| `catalog/view/template/cms/article_info.html`, `article_list.html` | Có file nhưng **không được dùng** (và là `.html`, engine Twig tìm `.twig`) |
| `catalog/view/template/cms/topic.html`, `comment*.html` | Có, nhưng engine render tìm `*.twig` ⇒ cần xác nhận fallback |
| `catalog/language/en-gb/cms/article_info.php`, `article_list.php` | Có (dùng cho view không tồn tại) |
| `catalog/model/cms/article.php::getArticles` | Hỏng khi có `filter_search` (cột `ad.tag`) |

⇒ Khi rebuild: **phải tự thiết kế trang article detail** (route `cms/article`), không có reference code.

---

## A8. Tags

### A8.1 Mô hình

| Bảng | Cột | Ghi chú |
|---|---|---|
| `tag` | `tag_id` AI, `tag` **text** | không unique, không index, không `language_id` |
| `product_to_tag` | (`product_id`,`tag_id`) | |
| `article_to_tag` | (`article_id`,`tag_id`) | |

Tag là **toàn cục**, không theo ngôn ngữ, không theo store.

### A8.2 Không có UI quản trị tag

- `admin/controller/catalog/tag.php` chỉ chứa `<?php` (file rỗng 1 dòng).
- `admin/language/en-gb/catalog/tag.php` **không tồn tại**.
- `admin/model/catalog/tag.php` có `addTag/editTag/deleteTag/getTag/getTags/getTotalTags` nhưng **getTag có lỗi cú pháp SQL**: `SELECT * FROM tag WHERE = '..'` (thiếu tên cột).
- Không có route `catalog/tag.*` ⇒ tag chỉ được tạo qua code (model) hoặc seed.

### A8.3 Luồng gán tag (dở dang)

Form article/product có:
```html
<input type="text" name="tag" id="input-tag">
<ul id="autocomplete-tag" class="dropdown-menu"></ul>
<table id="article-tag"> ... <input type="hidden" name="article_tag[]" value="{{ article_tag.tag_id }}"> ...
```
Nhưng:
- `admin/view/javascript/article.js` và `product.js` (phần tag) **không tồn tại** ⇒ không có autocomplete, không có cách thêm dòng vào bảng tag.
- Endpoint dự kiến `task/catalog/tag.autocomplete` **tồn tại nhưng là stub rỗng** (`admin/controller/task/catalog/tag.php:311` — `public function autocomplete() {}`) ⇒ xác nhận thiết kế có chủ đích nhưng chưa làm.
- Controller không nạp `article_tags` ⇒ bảng luôn rỗng khi sửa.
- Server chỉ đọc `article_tag[]` nếu client gửi ⇒ thực tế **không bao giờ** gửi.

⇒ Trong build này, gán tag qua UI là **bất khả thi**. API/model vẫn hoạt động (`addTag`, `deleteTags`, `getTags`).

### A8.4 Đọc tag — nơi hỏng

| Nơi đọc | Cột dùng | Tồn tại? |
|---|---|---|
| `catalog/model/cms/article.php` search | `ad.tag` (`article_description.tag`) | **KHÔNG** |
| `catalog/model/catalog/product.php` search (2 chỗ) | `pd.tag` (`product_description.tag`) | **KHÔNG** |
| `task/catalog/article.info` | `tag` table qua `getTags()` + `getTag()` | Có, nhưng `getTag()` SQL hỏng |
| `task/catalog/tag.*` | `tag` + `product_to_tag` | Một phần |

⇒ Hệ thống tag trong 5.0 alpha là **di trú dở**: đã chuẩn hoá sang `tag` + `*_to_tag` nhưng các đường đọc vẫn dùng cột `*.description.tag` của OC3 (đã bị xoá khỏi schema).

### A8.5 Trang tag / tìm theo tag

- Storefront `cms/topic?tag=xxx`: `filter_tag` được nhận, đưa vào `$filter_data`, **model bỏ qua** ⇒ tag không lọc được gì.
- Không có route `product/search&tag=`; `product/search` không tồn tại dưới dạng controller riêng trong build này (xem `01-catalog.md`).

### A8.6 Khuyến nghị rebuild

1. Tạo bảng `tag(tag_id, name, language_id?)` + unique (`name`,`language_id`).
2. Bỏ mọi tham chiếu `*.description.tag`.
3. Đọc tag qua JOIN `article_to_tag` → `tag`.
4. Cung cấp endpoint `cms/tag.autocomplete` + `catalog/tag.autocomplete` trả JSON `[{tag_id,name}]`.
5. Form phải nạp `article_tags` = `SELECT t.tag_id, t.tag FROM article_to_tag a2t JOIN tag t ...`.

---

## A9. Bảng validation tổng hợp (chính xác)

### A9.1 Hàm dùng chung

| Hàm | Định nghĩa |
|---|---|
| `oc_validate_length($s,$min,$max)` | `mb_strlen(trim($s),'UTF-8')` trong `[min,max]` |
| `oc_validate_path($s)` | `!preg_match('/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u',$s)` |
| `oc_validate_email($s)` | `strlen<=96` ∧ có `@` ∧ (idn_to_ascii nếu có) ∧ `filter_var(FILTER_VALIDATE_EMAIL)` |
| `oc_get_ip()` | chuỗi IP, ưu tiên header proxy |

### A9.2 Theo entity

| Entity | Trường | Rule | Error key | Thông điệp |
|---|---|---|---|---|
| Article | `article_description[*].name` | 1..255 | `error.name_<lid>` | "Article Name must be between 1 and 255 characters!" |
| Article | `article_description[*].meta_title` | 1..255 | `error.meta_title_<lid>` | "Meta Title must be greater than 1 and less than 255 characters!" |
| Article | `author` | 3..64 | `error.author` | "Author must be between 3 and 64 characters!" |
| Article | `article_seo_url[s][l]` | 1..64 | `error.keyword_<sid>_<lid>` | "SEO URL must be between 1 and 64 characters!" |
| Article | `article_seo_url[s][l]` | charset | `error.keyword_<sid>_<lid>` | "Keyword can only use characters a-z, 0-9, - and _!" |
| Article | `article_seo_url[s][l]` | unique/store | `error.keyword_<sid>_<lid>` | "SEO URL must be unique!" |
| Article | (tổng) | có lỗi | `error.warning` | "Warning: Please check the form carefully for errors!" |
| Article | permission | modify | `error.warning` | "Warning: You do not have permission to modify articles!" |
| Topic | `topic_description[*].name` | 1..255 | `error.name_<lid>` | "Topic Name must be between 1 and 255 characters!" |
| Topic | `topic_description[*].meta_title` | 1..255 | `error.meta_title_<lid>` | như trên |
| Topic | SEO | như article, key `topic_id` | `error.keyword_*` | như trên |
| Topic | permission | modify | `error.warning` | "... modify topics!" |
| Antispam | `keyword` | 1..64 | `error.keyword` | "Keyword must be between 1 and 64 characters!" |
| Antispam | permission | modify | `error.warning` | "... modify anti-spam!" |
| Comment (storefront) | `author` | 3..25 | `error.author` | "Your Name must be between 3 and 25 characters!" |
| Comment (storefront) | `comment` | 2..1000 | `error.comment` | "Comment must be between 25 and 1000 characters!" ← **mâu thuẫn** |
| Comment (storefront) | token | == session | `error.warning` | "Warning: Comment token invalid!" |
| Comment (storefront) | login | bắt buộc | `error.warning` | "You must login to comment on the article or rate it!" |
| Comment (storefront) | article | tồn tại + status | `error.warning` | "Warning: Article could not be found!" |
| Comment (storefront) | interval | >= N phút | `error.warning` | "Warning: you must wait %s minutes before making another comment!" |
| Comment (storefront) | status | `config_comment_status` | `error.warning` | "Comments are disabled!" |
| Comment (storefront) | captcha | extension | `error.captcha` | do extension trả |
| Comment (admin) | permission | modify | `error` (string) | "... modify article comments!" |

### A9.3 Giá trị cấu hình liên quan (seed)

| Key | Mặc định | Ý nghĩa |
|---|---|---|
| `config_article_description_length` | `600` | độ dài mô tả tóm tắt ở blog list |
| `config_comment_status` | `1` | bật/tắt comment toàn cục |
| `config_comment_approve` | `1` | auto-approve khi không spam |
| `config_comment_interval` | `1` | số phút tối thiểu giữa 2 comment (cùng khách, cùng article) |
| `config_pagination` | — | storefront |
| `config_pagination_admin` | — | admin |
| `config_image_default_width/height` | — | resize thumb |
| `config_language_id` / `config_language` | — | admin ngôn ngữ |
| `config_store_id` | `0` | storefront |

---

## A10. Sequence diagrams

### A10.1 Lưu article

```mermaid
sequenceDiagram
    autonumber
    actor U as Admin
    participant V as article_form.twig
    participant C as Cms\Article::save
    participant L as Language
    participant S as design/seo_url
    participant M as cms/article (model)
    participant DB as MySQL
    participant EV as event/article
    participant Q as task queue

    U->>V: submit form-article (data-oc-toggle=ajax)
    V->>C: POST cms/article.save?user_token=..
    C->>C: hasPermission('modify','cms/article')?
    alt không có quyền
        C-->>V: {error:{warning:error_permission}}
    end
    C->>C: $post_info = POST + {article_id:0, article_description:[], author:'', status:0, article_seo_url:[]}
    loop mỗi language_id trong article_description
        C->>C: oc_validate_length(name,1,255) / oc_validate_length(meta_title,1,255)
    end
    C->>C: oc_validate_length(author,3,64)
    loop mỗi store_id / language_id trong article_seo_url
        C->>C: oc_validate_length(kw,1,64) + oc_validate_path(kw)
        C->>S: getSeoUrlByKeyword(kw, store_id)
        S-->>C: row | empty
        C->>C: nếu trùng và không phải của article này → error_keyword_exists
    end
    alt có error
        C->>C: error.warning = error_warning (nếu chưa có)
        C-->>V: {error:{...}}
    else hợp lệ
        alt article_id == 0
            C->>M: addArticle($post_info)
            M->>DB: INSERT article (topic_id, author, status, date_added, date_modified)
            M->>DB: article_id = LAST_INSERT_ID()
        else article_id > 0
            C->>M: editArticle(article_id, $post_info)
            M->>DB: UPDATE article SET topic_id, author, status, date_modified=NOW()
        end
        loop mỗi language
            M->>DB: (edit) DELETE article_description WHERE article_id
            M->>DB: INSERT article_description
        end
        M->>DB: DELETE/INSERT article_to_tag (nếu có article_tag[])
        M->>DB: DELETE/INSERT article_to_store
        M->>DB: DELETE/INSERT seo_url (key='article_id')
        M->>DB: DELETE/INSERT article_to_layout (bỏ qua layout rỗng)
        M->>M: cache->delete('article')
        Note over M,DB: KHÔNG có transaction — lỗi giữa chừng để lại dữ liệu dở
        M-->>EV: event admin/model/cms/article.addArticle/after | editArticle/before
        EV->>Q: addTask(task/catalog/article.info, topic.article, tag.article) cho từng store
        M-->>C: article_id
        C-->>V: {success:text_success, article_id:n}
    end
    V->>U: toast + redirect/danh sách
```

### A10.2 Duyệt comment

```mermaid
sequenceDiagram
    autonumber
    actor U as Admin
    participant V as comment_list.twig
    participant C as Cms\Comment::approve
    participant MA as cms/article (model)
    participant MC as customer/customer (model)
    participant DB as MySQL
    participant CA as catalog cache

    U->>V: click "Approve" (1 dòng) hoặc chọn nhiều + action
    V->>C: POST cms/comment.approve?user_token=..&article_comment_id=n
    C->>C: selected[] = POST.selected ; nếu có GET.article_comment_id thì append
    C->>C: hasPermission('modify','cms/comment')?
    alt không có quyền
        C-->>V: {error: error_permission}
    end
    loop mỗi article_comment_id
        C->>MA: getComment(id)
        MA->>DB: SELECT * FROM article_comment WHERE article_comment_id=id
        MA-->>C: comment_info | empty
        alt comment tồn tại
            C->>MA: editCommentStatus(id, true)
            MA->>DB: UPDATE article_comment SET status=1
            MA->>CA: cache->delete('topic')   %% sai key, nên là 'comment'
            alt comment_info.customer_id > 0
                C->>MC: editCommenter(customer_id, true)
                MC->>DB: UPDATE customer SET commenter=1
                C->>MA: getComments({filter_customer_id, filter_status:0})
                MA->>DB: SELECT ... WHERE customer_id=.. AND status=0
                MA-->>C: danh sách comment chờ khác
                loop mỗi comment chờ
                    C->>MA: editCommentStatus(id, true)
                    MA->>DB: UPDATE article_comment SET status=1
                end
            end
        end
    end
    C-->>V: {success:text_success}
    V->>U: reload #list
```

### A10.3 Kiểm tra antispam khi gửi comment

```mermaid
sequenceDiagram
    autonumber
    actor KH as Khách (đã login)
    participant V as cms/comment form
    participant C as Catalog\Cms\Comment::add
    participant CFG as config
    participant MA as cms/article (catalog model)
    participant MS as cms/antispam (catalog model)
    participant DB as MySQL

    KH->>V: nhập author + comment, submit
    V->>C: POST cms/comment.add?article_id=..&comment_token=..
    C->>C: token == session.comment_token ?
    C->>C: customer->isLogged() ?
    C->>MA: getArticle(article_id)
    MA->>DB: SELECT ... WHERE article_id=.. AND language_id=.. AND store_id=.. AND status=1
    MA-->>C: article_info
    C->>C: validate author 3..25, comment 2..1000
    opt config_comment_interval > 0
        C->>MA: getComments(article_id, {customer_id, sort:date_added, order:desc, limit:1})
        MA-->>C: comment gần nhất
        C->>C: nếu date_added + interval phút >= now() → error_interval
    end
    opt captcha bật cho 'comment'
        C->>C: extension/captcha.validate
    end
    C->>CFG: config_comment_status
    alt = 0
        C-->>V: {error:{warning:error_status}}
    end
    C->>MS: getSpam(comment)
    MS->>DB: SELECT COUNT(*) FROM antispam WHERE '<comment đã bỏ space>' LIKE CONCAT('%',keyword,'%')
    MS-->>C: spam_total
    C->>C: status = isCommenter() ? 1 : (config_comment_approve && !spam ? 1 : 0)
    C->>MA: addComment(article_id, {parent_id, author, comment, status})
    MA->>DB: INSERT article_comment (customer_id, ip, status, date_added)
    MA->>MA: cache->delete('comment')
    alt status == 1
        C-->>V: {success:text_success}
    else status == 0
        C-->>V: {success:text_queue}
    end
    V->>KH: thông báo (chờ duyệt hoặc đã đăng)
```

---

## A11. Edge cases & lỗi của bản alpha (danh sách kiểm tra khi rebuild)

| # | Vị trí | Hiện tượng | Mức | Xử lý khi rebuild |
|---|---|---|---|---|
| 1 | `cms/article.enable/disable` | `model_cms_article->editStatus` không tồn tại ⇒ 500 | **Blocker** | Thêm `editStatus(int,bool)` vào model |
| 2 | `cms/topic.enable/disable` | như trên | **Blocker** | |
| 3 | `cms/article.rating` | `model_setting_task` chưa load ⇒ 500; action `task/catalog/article.rating` không tồn tại | Cao | Bỏ hoặc implement |
| 4 | `getTotalComments` + `filter_article` | SQL "Unknown column ad.name" | Cao | Thêm JOIN `article_description` |
| 5 | `getArticles` vs `getTotalArticles` | `LIKE` không wildcard vs có `%` ⇒ list rỗng, total > 0 | Cao | Thống nhất |
| 6 | `filter_store_id` rỗng | `(int)'' = 0` ⇒ lọc store 0 | Cao | Dùng `null` |
| 7 | `filter_language_id` article | không truyền vào model | Trung | Truyền hoặc bỏ UI |
| 8 | `filter_customer` comment | model đọc `filter_customer_id` | Cao | Map đúng |
| 9 | `filter_date_from/to` comment | model đọc `filter_date_added` | Trung | Hỗ trợ range |
| 10 | Comment list phân trang | query `limit 10`, component `limit 20` | Trung | Một nguồn |
| 11 | `article_tags` không được nạp | không thấy tag khi sửa | Cao | Nạp từ `getTags()` + JOIN `tag` |
| 12 | `article.js`/`comment.js` không tồn tại | autocomplete/nút hàng loạt không chạy | Cao | Viết lại |
| 13 | `ad.tag` / `pd.tag` trong search | SQL error | **Blocker** | Bỏ, dùng `article_to_tag` |
| 14 | `admin/controller/catalog/tag.php` rỗng | không có UI tag | Cao | Xây UI |
| 15 | `admin/model/catalog/tag.php::getTag` | `WHERE = '..'` | Cao | Sửa `WHERE tag_id = ..` |
| 16 | `deleteArticle` | không xoá `article_rating` | Trung | Cascade |
| 17 | `deleteComment` | không xoá `article_rating` của comment | Trung | Cascade |
| 18 | `deleteTopic` | không xử lý `article.topic_id` | Cao | Set 0 hoặc chặn |
| 19 | `getRatings(aid, 0)` | gộp cả rating comment vào `article.rating` | **Cao (sai số liệu)** | `WHERE article_comment_id = 0` |
| 20 | `comment.spam` | xoá vĩnh viễn **mọi** comment của khách | Cao | Soft-flag + audit |
| 21 | `topic_form.twig` image key | dùng `language_id` thay `language.code` ⇒ mất ảnh khi lưu | Cao | Sửa key |
| 22 | CKEditor path | `assets/ckeditor` và `view/javascript/ckeditor` đều không tồn tại | Trung | Bổ sung asset |
| 23 | `cms/antispam` pagination URL | `'&filter_keyword' . http_build_query(...)` thiếu `=` | Thấp | Sửa |
| 24 | `catalog/controller/cms/article.php` | không tồn tại | **Blocker** | Viết mới |
| 25 | `catalog/view/template/cms/*.html` | engine tìm `.twig` | Cao | Đổi đuôi/kiểm fallback |
| 26 | `error_comment` message | nói 25..1000 nhưng code 2..1000 | Thấp | Thống nhất |
| 27 | `cms/comment.list` URL | `session.data['customer_token']` không tồn tại | Thấp | Bỏ |
| 28 | `task/catalog/article.info` | `getTotalComments(['filter_article_id'=>..])` sai chữ ký ⇒ trả tổng mọi comment | Trung | Sửa |
| 29 | `editCommentStatus` | `cache->delete('topic')` thay vì `'comment'` | Trung | Sửa key |
| 30 | Article save | không kiểm store rỗng ⇒ article vô hình | Cao | Validate ≥1 store |
| 31 | Article/Topic save | không transaction | Cao | Bọc transaction |
| 32 | `getComments` admin | ẩn comment của article không có description ngôn ngữ admin | Trung | LEFT JOIN + `COALESCE` |
| 33 | `article_comment.rating` | có thể âm (int) | — | Giữ, hiển thị đúng dấu |
| 34 | `article.rating` | có thể âm | — | Giữ |
| 35 | `editArticle` | xoá description ngôn ngữ không gửi | Cao | Merge thay replace |
| 36 | Topic list `filter_name` | không có UI filter name nhưng model hỗ trợ | Thấp | Thêm UI hoặc bỏ |

---

## A12. Events & extension points

### A12.1 Event trigger của domain CMS

| Trigger | Action | Nguồn |
|---|---|---|
| `admin/model/cms/article.addArticle/after` | `event/article.addArticle` | `ssr.article.add` |
| `admin/model/cms/article.editArticle/before` | `event/article.editArticle` | `ssr.article.edit` |
| `admin/model/cms/article.deleteArticle/before` | `event/article.deleteArticle` | `ssr.article.delete` |
| `admin/model/cms/topic.addTopic/after` | `event/topic.addTopic` | `ssr.topic.add` |
| `admin/model/cms/topic.editTopic/before` | `event/topic.editTopic` | `ssr.topic.edit` |
| `admin/model/cms/topic.deleteTopic/before` | `event/topic.deleteTopic` | `ssr.topic.delete` |
| `admin/model/catalog/tag.addTag/after` | `event/tag.addTag` | `ssr.tag.add` |
| `admin/model/catalog/tag.editTag/before` | `event/tag.editTag` | `ssr.tag.edit` |
| `admin/model/catalog/tag.deleteTag/before` | `event/tag.deleteTag` | `ssr.tag.delete` |

### A12.2 Task sinh ra (SSR JSON — kiến trúc "static data" của 5.0)

`event/article.addArticle` (mỗi store trong `article_store`):

| Task code | Action | Args |
|---|---|---|
| `article.info.<store>.<id>` | `task/catalog/article.info` | article_id, store_id |
| `topic.article.<store>.<topic_id>` | `task/catalog/topic.article` | topic_id, store_id |
| `tag.article.<store>.<tag_id>` | `task/catalog/tag.article` | tag_id, store_id |

`event/article.editArticle` thêm:
- task cho topic **cũ** nếu `topic_id` đổi;
- task `article.delete.<store>.<id>` cho store bị **bỏ** khỏi `article_store` (nhưng code ghi đè `$task_data` bằng topic task — xem bug dưới);
- task tag cho cả tag cũ ∪ tag mới.

`event/article.deleteArticle`: `article.delete.*`, `topic.article.*`, `tag.article.*` cho từng store cũ.

`task/catalog/article.info` ghi file:
```
DIR_OPENCART . 'shop/' . host(store.url) . '/data/article/article-<id>.json'
```
nội dung:
```json
{"article_id":n,
 "description":{"<code>":{"name","description","image","meta_title","meta_description","meta_keyword"}},
 "topic_id":n,"author":"..","rating":n,"tags":["tag1","tag2"],
 "comment_total":n,"status":1,"date_added":"..","date_modified":".."}
```
Điều kiện: article tồn tại, `status=1`, `store_id ∈ getStores(article_id)`; ngược lại trả `error_article`.

**Lưu ý kiến trúc**: thư mục `shop/` **không tồn tại** trong repo `upload/`. Catalog model vẫn đọc DB trực tiếp, không đọc JSON. ⇒ Đây là hạ tầng SSR **chưa hoàn thiện**; khi rebuild có thể bỏ toàn bộ nhánh task này nếu không cần static generation.

**Bug** trong `event/article.editArticle` (dòng ~170): trong vòng lặp `$remove_ids`, `$task_data` bị **gán đè** bằng topic task trước khi `addTask` ⇒ task `article.delete` không bao giờ được tạo (dead code).

### A12.3 Event trỏ tới model không tồn tại

```
ssr.comment.add    → catalog/model/cms/comment.addComment/after   (không có model cms/comment)
ssr.comment.edit   → admin/model/cms/comment.editComment/after    (không có)
ssr.comment.delete → admin/model/cms/comment.deleteComment/after  (không có)
```
Các event này **không bao giờ fire**. `event/comment.php` tồn tại nhưng là dead code. Nếu rebuild tách model comment, phải đăng ký lại đúng trigger.

### A12.4 Điểm mở rộng hữu ích

- `model/cms/article/*` before/after — chặn/sửa dữ liệu article trước khi ghi.
- `view/cms/article_form/before` — chèn field tuỳ biến vào form.
- `language/cms/article/before` — đổi nhãn.
- `controller/cms/comment/after` — hook sau khi duyệt/spam.

---
---

# PART B — ADMIN MAIL

## B0. Kiến trúc mail: hàng đợi, không gửi đồng bộ

### B0.1 Đường đi của một email

```
[trigger: event admin/model/... hoặc admin/controller/.../after]
        │
        ▼
admin/controller/mail/<x>.php  ── render Twig ──►  HTML string
        │
        ▼
model/setting/task->addTask([
    code:   '<mail_xxx>',           // KHOÁ DUY NHẤT THEO LOẠI MAIL
    action: 'task/system/mail',
    args:   [to, from, sender, subject, content, (reply_to)]
])
        │
        ▼
INSERT INTO oc_task (code, action, args=JSON, status='pending', date_added, date_modified)
        │
        ▼  (startup/task pre-action đăng ký shutdown function)
shell_exec('php <admin>/index.php start > /dev/null 2>&1 &')
        │
        ▼
marketplace/task.cli()  (vòng lặp)
   → editStatus(task,'processing')
   → $output = load->controller('task/system/mail', args)
   → error   ⇒ status='failed' + task_log(status=0)
   → success ⇒ status='complete' + deleteTask + task_log(status=1)
```

### B0.2 Ba đặc tính phải giữ khi rebuild

**(1) Gửi là BẤT ĐỒNG BỘ.** Controller mail **không** gửi mail; nó chỉ render HTML và đẩy vào queue. Request admin trả về ngay. Mail thực sự đi ở tiến trình CLI riêng.

**(2) `code` là khoá dedupe (chỉ ở admin).** `admin/model/setting/task.php::addTask` gọi `deleteTaskByCode($code)` **trước** khi insert ⇒ **mỗi `code` chỉ tồn tại tối đa 1 task pending**. Vì tất cả mail admin dùng code cố định (`mail_authorize`, `mail_customer`, `mail_forgotten`, `mail_gdpr`, `mail_return`, `mail_subscription`, `mail_transaction`), **hai email cùng loại trong cùng khoảng thời gian sẽ ghi đè nhau** — email thứ nhất bị xoá khỏi queue và **không bao giờ gửi**.

Ví dụ: duyệt 5 khách hàng liên tiếp ⇒ chỉ khách cuối nhận mail "account activated".

`catalog/model/setting/task.php::addTask` **không** dedupe (chỉ có `addTask`) ⇒ mail storefront không bị mất.

**(3) Không retry.** Task `failed` nằm lại với `response` = message lỗi; không có cơ chế thử lại. Admin xem ở `marketplace/task`.

### B0.3 `task/system/mail` — hợp đồng chính xác

`admin/controller/task/system/mail.php`:

| Kiểm tra | Điều kiện | Trả về |
|---|---|---|
| Mail engine | `!config_mail_engine` | `['error' => error_engine]` |
| `to` | rỗng | `['error' => error_to]` |
| `to` | string hoặc array; **mọi** phần tử phải `oc_validate_email` | `['error' => error_to]` |
| `from` | rỗng hoặc không hợp lệ | `['error' => error_from]` |
| `sender` | rỗng | `['error' => error_sender]` |
| `reply_to` | có và không hợp lệ | `['error' => error_reply_to]` |
| `subject` | rỗng | `['error' => error_subject]` |
| `content` | rỗng | `['error' => error_content]` |

Sau đó:

```php
$mail_option = [
  'parameter'     => config_mail_parameter,
  'smtp_hostname' => config_mail_smtp_hostname,
  'smtp_username' => config_mail_smtp_username,
  'smtp_password' => html_entity_decode(config_mail_smtp_password),
  'smtp_port'     => config_mail_smtp_port,
  'smtp_timeout'  => config_mail_smtp_timeout,
];
$mail = new \Opencart\System\Library\Mail(config_mail_engine, $mail_option);
$mail->setTo($recipients); $mail->setFrom($from); $mail->setSender($sender);
if (isset($reply_to)) $mail->setReplyTo($reply_to);
$mail->setSubject($subject); $mail->setHtml($content); $mail->send();
return ['success' => text_success];   // 'Success: E-Mail sent!'
```

**Không có attachment** trong bất kỳ mail nào của cả admin và catalog (`setAttachment` tồn tại trong library nhưng không được dùng).

**Không có `setText`** ⇒ mail chỉ có phần HTML (multipart/alternative với text rỗng).

`config_mail_engine` ∈ {`mail`, `smtp`} (`system/library/mail/{mail,smtp}.php`). Adaptor không tồn tại ⇒ `Mail::__construct` ném `Exception('Error: Could not load mail adaptor X!')`. `send()` ném Exception khi thiếu to/from/sender/subject/message. Exception được `marketplace/task.cli` bắt và biến thành `['error' => msg + file + line]`.

**Lỗi language key**: task dùng `error_content` nhưng file language chỉ có `error_message` ⇒ khi `content` rỗng, message trả về là chuỗi `error_content` (fallback `Language::get` trả chính key).

### B0.4 Bảng `oc_task` / `oc_task_log`

| Bảng | Cột |
|---|---|
| `task` | `task_id` AI, `code` varchar(128), `action` varchar(255), `args` text (JSON), `response` text, `status` enum(`pending`,`processing`,`paused`,`complete`,`failed`), `date_added`, `date_modified` |
| `task_log` | `task_log_id` AI, `code`, `comment`, `status` tinyint(1), `date_added` |

`editStatus` chỉ chấp nhận 5 giá trị trên; giá trị khác ⇒ `'failed'`.

### B0.5 Ai chạy queue?

| App | `startup/task` trong pre-action? | Hệ quả |
|---|---|---|
| admin | **Có** (`system/config/admin.php:37`) | mỗi request admin đăng ký shutdown function; nếu không có task `processing` thì spawn CLI |
| catalog | **Không** | mail storefront chỉ được xử lý khi có request admin hoặc cron CLI |

Ngoài ra `admin/controller/cron/task.php` và `marketplace/cron` có thể kích hoạt. Điều kiện spawn: `getTotalTasks(['filter_status'=>'processing']) == 0` (chống chạy song song).

---

## B1. Danh mục email admin (đầy đủ)

| # | Template Twig | Language file | Subject (chuỗi chính xác) | Người nhận | Trigger |
|---|---|---|---|---|---|
| 1 | `mail/authorize.twig` | `mail/authorize.php` | `Security` (không có `%s`) | user admin | `admin/controller/common/authorize.send/after` |
| 2 | `mail/authorize_reset.twig` | `mail/authorize_reset.php` | `Reset security code attempts` | user admin | `admin/model/user/user.addToken/after` với `type='authorize'` |
| 3 | `mail/customer_approve.twig` | `mail/customer_approve.php` | `%s - Your Account has been activated!` | customer | `admin/model/customer/customer_approval.approveCustomer/after` |
| 4 | `mail/customer_deny.twig` | `mail/customer_deny.php` | `%s - Your Account has been denied!` | customer | `admin/model/customer/customer_approval.denyCustomer/after` |
| 5 | `mail/forgotten.twig` | `mail/forgotten.php` | `%s - Password reset request` | user admin | `admin/model/user/user.addToken/after` với `type='password'` |
| 6 | `mail/gdpr_approve.twig` | `mail/gdpr_approve.php` | `%s - GDPR request approved!` | email trong `gdpr` | `admin/model/customer/gdpr.editStatus/after` với `action=='approve' && status==2` — **DEAD CODE**, `gdpr.action` không bao giờ = `approve` ⇒ mail này không bao giờ gửi (xem B2.4) |
| 7 | `mail/gdpr_delete.twig` | `mail/gdpr_delete.php` | `%s - GDPR request has been processed!` | email trong `gdpr` | `.../editStatus/after` (action=`remove`, status=3) |
| 8 | `mail/gdpr_deny.twig` | `mail/gdpr_deny.php` | `%s - GDPR request denied!` | email trong `gdpr` | `.../editStatus/after` (status=-1) |
| 9 | `mail/gdpr_export.twig` | `mail/gdpr_export.php` | `%s - GDPR export request completed!` | email trong `gdpr` | `.../editStatus/after` (action=`export`, status=3) |
| 10 | `mail/returns.twig` | `mail/returns.php` | `%s - Return Update %s` | `return.email` | `admin/model/sale/returns.addHistory/after` với `notify=true` |
| 11 | `mail/subscription_history.twig` | `mail/subscription.php` | `%s - Subscription` | `customer.email` | `admin/controller/sale/subscription.addHistory/after` |
| 12 | `mail/subscription_canceled.twig` | `mail/subscription.php` | `%s - Subscription` | **`config_email` (cửa hàng)** | `admin/controller/sale/subscription.addTransaction/after` |
| 13 | `mail/transaction.twig` | `mail/transaction.php` | `%s - Affiliate Credit` | `customer.email` | `admin/model/customer/customer.addTransaction/after` |

**Template không có controller (dead)**: `mail/affiliate_approve.twig`, `mail/affiliate_deny.twig`, `mail/reward.twig`.

---

## B2. Đặc tả từng controller

### B2.1 `mail/authorize.php`

**Method `index`** — hook `admin/controller/common/authorize.send/after`
Signature: `index(string &$route, array &$args, mixed &$output): void`

| Bước | Logic |
|---|---|
| 1 | `if (!isset(session.data['code'])) return;` — session code do `common/authorize.send` sinh (`oc_token(6)`) |
| 2 | `getUser($this->user->getId())`; không có ⇒ `return` |
| 3 | `load->language('mail/authorize')` (**không prefix**) |
| 4 | `$data = [username => user->getUsername(), code => session code, ip => oc_get_ip(), store => html_entity_decode(config_name)]` |
| 5 | Đẩy task |

**Args queue**: `to = $this->user->getEmail()`, `from = config_email`, `sender = config_name`, `subject = text_subject` = `"Security"`, `content = view('mail/authorize', $data)`.

**Template** (`authorize.twig`) dùng: `username`, `text_code`, `code`, `text_ip`, `ip`, `text_regards`, `store`.

**Method `reset`** — hook `admin/model/user/user.addToken/after`
Args: `[0]=user_id`, `[1]=type`, `[2]=code`. Chỉ chạy khi `type == 'authorize'`.

| Bước | Logic |
|---|---|
| 1 | `getUser(user_id)`; không có ⇒ return |
| 2 | `load->language('mail/authorize_reset')` (không prefix) |
| 3 | `$data = [username => $this->user->getUsername(), reset => url('common/authorize.unlock', 'email=<user.email>&code=<code>', true), ip, store]` |
| 4 | task `code='mail_authorize'` (⚠ trùng code với mail authorize thường) |

**Lưu ý**: `username` lấy từ **user đang đăng nhập** (`$this->user->getUsername()`), không phải user bị reset (`$user_info['username']`) — bug khi admin reset cho user khác.

**Template** dùng: `username`, `text_reset`, `text_link`, `reset`, `text_ip`, `ip`, `text_regards`, `store`.

---

### B2.2 `mail/customer.php`

#### `approve` — hook `admin/model/customer/customer_approval.approveCustomer/after`
Args: `[0] = customer_id`.

| Bước | Logic |
|---|---|
| 1 | `getCustomer(customer_id)`; không có ⇒ return |
| 2 | Xác định store: `getStore(customer.store_id)`; nếu có ⇒ `store_logo = setting->getValue('config_logo', store_id)`, `store_name = store.name`, `store_url = store.url`; nếu không ⇒ `config_logo`, `config_name`, `HTTP_CATALOG` |
| 3 | Language: `getLanguage(customer.language_id)`; nếu có ⇒ `code`; **không có ⇒ fallback `config_language`** |
| 4 | `load->language('default', 'mail', code)` + `load->language('mail/customer_approve', 'mail', code)` ⇒ key có tiền tố `mail_` |
| 5 | `$this->language->all('mail')` → bỏ tiền tố → `$data[text_subject]`, `$data[text_welcome]`, `$data[text_login]`, `$data[text_service]`, `$data[text_thanks]`, `$data[button_login]` |
| 6 | `logo = is_file(DIR_IMAGE . store_logo) ? store_url.'image/'.store_logo : ''` |
| 7 | `subject = sprintf(language->get('mail_text_subject'), store_name)` |
| 8 | `text_welcome = sprintf(language->get('mail_text_welcome'), store_name)` |
| 9 | `login = store_url . 'index.php?route=account/login'` (**URL không SEO, không language param**) |
| 10 | `store = store_name`, `store_url` |
| 11 | task `code='mail_customer'`, `to=customer.email`, `from=config_email`, `sender=store_name` |

**Template** (`customer_approve.twig`) dùng: `logo`, `store_url`, `store`, `text_welcome`, `text_login`, `login`, `button_login`, `text_service`, `text_thanks`. Có `{% if logo %}` fallback text.

#### `deny` — hook `.../denyCustomer/after`
Khác `approve`:
- Nếu `!$language_info` ⇒ **`return` ngay** (không fallback) — bất đối xứng với approve.
- `contact = store_url . 'index.php?route=information/contact'`.
- `load->language('mail/customer_deny', 'mail', code)`.
- task `code='mail_customer'` (⚠ trùng code với approve).

**Template** dùng: `logo`, `store_url`, `store`, `text_welcome`, `text_denied`, `contact`, `button_contact`, `text_thanks`.

**Cả hai** đều `load->model('tool/image')` nhưng **không dùng**.

---

### B2.3 `mail/forgotten.php`

Hook: `admin/model/user/user.addToken/after`. Args `[0]=user_id`, `[1]=type`, `[2]=code`.
Điều kiện: `isset(args[0])`, `args[1] === 'password'`, `isset(args[2])`; ngược lại return.

| Bước | Logic |
|---|---|
| 1 | `getUser(user_id)`; không có ⇒ return |
| 2 | `load->language('mail/forgotten')` (**không prefix**) |
| 3 | `store_name = html_entity_decode(config_name)` |
| 4 | `subject = sprintf(text_subject, store_name)` |
| 5 | `text_greeting = sprintf(text_greeting, store_name)` |
| 6 | `reset = url('common/forgotten.reset', 'email=<user.email>&code=<code>', true)` — email **không** `urlencode` (khác catalog có `urlencode`) |
| 7 | `ip = oc_get_ip()` |
| 8 | `store = store_name`, `store_url = config->get('config_store_url')` ← **key không tồn tại** ⇒ chuỗi rỗng |
| 9 | task `code='mail_forgotten'`, `to=user.email` |

**Template** (`forgotten.twig`, plain text-ish): `text_greeting`, `text_change`, `reset`, `text_ip`, `ip`, `store`, `store_url`.

**Language**: `text_subject='%s - Password reset request'`, `text_greeting='A new password was requested for %s administration.'`, `text_change='To reset your password click on the link below:'`, `text_ip='The IP used to make this request was:'`.

---

### B2.4 `mail/gdpr.php` — 4 nhánh

Hook: `admin/model/customer/gdpr.editStatus/after`. Args `[0]=gdpr_id`, `[1]=status`.

```
gdpr_info = getGdpr(gdpr_id)
if gdpr_info:
    if action=='export'  && status==3  → export(gdpr_info)
    if action=='approve' && status==2  → approve(gdpr_info)     ← DEAD CODE (action không bao giờ = 'approve')
    if action=='remove'  && status==3  → remove(gdpr_info)
    if status == -1                    → deny(gdpr_info)
```

**Giá trị `gdpr.action` thực tế**: chỉ `export` | `remove` (validate ở `catalog/controller/information/gdpr.php::action`, cột `varchar(6)`).
⇒ Nhánh `approve` **không bao giờ chạy**. Mail "GDPR request approved" (`gdpr_approve.twig`) chỉ được gửi khi `action=='remove' && status==2`… nhưng điều kiện code là `action=='approve'` ⇒ **mail gdpr_approve không bao giờ được gửi**. Đây là bug nghiệp vụ.

**Bảng trạng thái GDPR** (`gdpr.status`, từ `admin/view/template/customer/gdpr_list.twig`):

| status | Nhãn | Ai set |
|---|---|---|
| `-1` | Denied | `cms`... → `customer/gdpr.deny` |
| `0` | Unverified | `addGdpr` (mặc định) |
| `1` | Pending | storefront `information/gdpr.success` khi khách bấm link xác nhận |
| `2` | Processing | `customer/gdpr.approve` khi `action != 'export'` |
| `3` | Complete | `customer/gdpr.approve` khi `action == 'export'`; cron `task/admin/gdpr` khi hết `config_gdpr_limit` ngày (action `remove`) |

**Chuỗi hành vi thực tế:**

| Hành động admin | `action` | status mới | Mail gửi |
|---|---|---|---|
| Approve | `export` | 3 | `gdpr_export` ✔ |
| Approve | `remove` | 2 | **không có** (bug) |
| Deny | bất kỳ | -1 | `gdpr_deny` ✔ |
| Cron (sau N ngày) | `remove` | 3 | `gdpr_delete` ✔ |

#### Dùng chung cho cả 4 nhánh

| Bước | Logic |
|---|---|
| Store | `getStore(gdpr.store_id)`; có ⇒ `setting->getValue('config_logo', store_id)`, `store.name`, `store.url`; không ⇒ `config_logo`, `config_name`, `HTTP_CATALOG` |
| Language | `getLanguage(gdpr.language_id)`; có ⇒ code; không ⇒ `config_language` |
| Language load | `load->language('default','mail',code)` + `load->language('mail/gdpr_<x>','mail',code)`; `all('mail')` → `$data` |
| Subject | `sprintf(language->get('mail_text_subject'), store_name)` |
| Logo | `is_file(DIR_IMAGE . store_logo) ? store_url.'image/'.store_logo : ''` |
| Customer | `getCustomerByEmail(gdpr.email)` |
| `text_hello` | có customer ⇒ `sprintf(mail_text_hello, html_entity_decode(customer.firstname))`; không ⇒ `sprintf(mail_text_hello, mail_text_user)` = "Hello **User**," |
| Task | `code='mail_gdpr'`, `to = gdpr.email`, `from = config_email`, `sender = store_name` |

#### `export($gdpr_info)` — mail dữ liệu cá nhân

Ngoài phần chung, dựng thêm:

| Key | Nội dung |
|---|---|
| `customer_id`, `firstname`, `lastname`, `email`, `telephone` | từ customer (chỉ khi tìm thấy) |
| `addresses[]` | `{firstname,lastname,address_1,address_2,city,postcode,country,zone}` — từ `customer->getAddresses()` **+** địa chỉ payment/shipping của **mọi** order có `filter_email = gdpr.email`; **khử trùng lặp** bằng `in_array($address, $addresses)` (so sánh mảng đầy đủ) |
| `ips[]` | `{ip, date_added (mail_datetime_format)}` từ `customer->getIps()` |
| `store_name`, `store_url` | |

**Không** có `company` trong mảng address, nhưng `gdpr_export.twig` có `{% if address.company %}` ⇒ luôn false.

**Không** có đơn hàng/sản phẩm trong export (chỉ địa chỉ + IP).

**Template** dùng: `logo`, `store_url`, `store_name`, `text_request`, `text_hello`, `text_gdpr`, `customer_id`, `text_customer`, `text_name`, `firstname`, `lastname`, `text_email`, `email`, `text_telephone`, `telephone`, `addresses`, `text_addresses`, `text_address`, `text_recipient`, `text_company`, `address.company`, `text_address_1`, `address.address_1`, `text_address_2`, `text_city`, `text_postcode`, `text_zone`, `text_country`, `ips`, `text_history`, `text_ip`, `text_date_added`, `text_contact`, `text_thanks`.

#### `approve($gdpr_info)`

Thêm: `text_gdpr = sprintf(mail_text_gdpr, config_gdpr_limit)`, `text_a = sprintf(mail_text_a, config_gdpr_limit)`, `store_name`, `store_url`.
Template: `logo`, `store_url`, `store_name`, `text_request`, `text_hello`, `text_gdpr`, `text_q`, `text_a`, `text_delete`, `text_thanks`.

#### `deny($gdpr_info)`

Thêm: `text_request = language->get('mail_text_' . gdpr.action)` → `mail_text_export` ("Account Export Data Request") hoặc `mail_text_remove` ("Account Deletion Request"); `contact = store_url.'index.php?route=information/contact'`.
Template: `logo`, `store_url`, `store_name`, `text_request`, `text_hello`, `text_contact`, `contact`, `button_contact`, `text_thanks`.

#### `remove($gdpr_info)`

Thêm: `contact`; template `gdpr_delete` dùng `logo`, `store_url`, `store_name`, `text_request`, `text_hello`, `text_delete`, `text_contact`, `contact`, `button_contact`, `text_thanks`.

---

### B2.5 `mail/returns.php`

Hook: `admin/model/sale/returns.addHistory/after`. Args: `[0]=return_id`, `[1]=return_status_id`, `[2]=comment`, `[3]=notify`.

| Bước | Logic |
|---|---|
| 1 | `if (!$notify) return;` — **chỉ gửi khi admin tick "Notify customer"** |
| 2 | `getReturn(return_id)`; không có ⇒ return |
| 3 | `getOrder(return.order_id)`; có ⇒ `store_name = html_entity_decode(order.store_name)`, `store_url = order.store_url`; không ⇒ `config_name`, `HTTP_CATALOG` |
| 4 | Language: `getLanguage(return.language_id)`; có ⇒ code; không ⇒ `config_language` |
| 5 | `load->language('default','mail',code)` + `load->language('mail/returns','mail',code)` |
| 6 | `subject = sprintf(mail_text_subject, store_name, return_id)` |
| 7 | `$data = [return_id, date_added = date(date_format_short, return.date_modified), return_status = return.return_status, comment = nl2br(comment), store, store_url]` |
| 8 | task `code='mail_return'`, `to = return.email`, `from = config_email`, `sender = store_name` |

**Thiếu `all('mail')`** ⇒ template `returns.twig` dùng `{{ text_return_id }}`, `{{ text_date_added }}`, `{{ text_return_status }}`, `{{ text_comment }}`, `{{ text_footer }}` — **tất cả rỗng** (Twig không strict). Email gửi đi chỉ có giá trị, không có nhãn:

```
 Return ID: 12          ← thực tế: " 12"
  12/03/2024
  Complete
  ...
```

Đây là **bug hiển thị nghiêm trọng**. Rebuild: phải set `text_*` (thêm `all('mail')` hoặc gán tay 5 key).

`return.return_status` lấy từ JOIN `return_status` theo `config_language_id` (admin), không theo `return.language_id` ⇒ nếu khách dùng ngôn ngữ khác, tên trạng thái vẫn là tiếng của admin.

---

### B2.6 `mail/subscription.php`

#### `history` — hook `admin/controller/sale/subscription.addHistory/after`
Args: `[0]=subscription_id`, `[1]=subscription_status_id`, `[2]=comment`, `[3]=notify`.

Logic (rất nhiều điều kiện lồng nhau):

```
1. filter_data = {filter_subscription_id, filter_subscription_status_id, filter_date_next = date('Y-m-d H:i:s')}
2. subscriptions = sale/subscription->getSubscriptions(filter_data)
   ⚠ filter_date_next dùng "DATE(s.date_next) = DATE(NOW)" ⇒ CHỈ khớp subscription có date_next là HÔM NAY
3. foreach subscription:
     history_total = getTotalHistoriesBySubscriptionStatusId(status_id)
     if history_total && subscription.subscription_status_id == status_id:
         status_info = localisation/subscription_status->getSubscriptionStatus(status_id)
         if status_info:
             customer_payment_info = getSubscriptions({filter_customer_id, filter_customer_payment_id})
             if customer_payment_info:
                 customer_info = customer/customer->getCustomer(subscription.customer_id)
                 if customer_info:
                     store_info = setting->getSetting('config', customer.store_id)
                     from/store_name/store_url/alert_email = store_info[...] hoặc config_*
                     language_info = getLanguage(customer.language_id)
                     if language_info:
                         comment = (comment && notify) ? nl2br(comment) : ''
                         subscription_status = status_info.name
                         language_code = language_info.code ?: config_language
                         load language default+mail/subscription với prefix 'mail'
                         date_added = date(mail_date_format_short, subscription.date_added)
                         text_comment/text_date_added/text_footer/text_subscription_status
                         task code='mail_subscription', to=customer.email,
                              from=from, sender=html_entity_decode(store_name),
                              subject=html_entity_decode(sprintf(mail_text_subject, store_name))
```

**Vấn đề**:
- Điều kiện `filter_date_next = now` khiến mail **chỉ gửi khi `date_next` là hôm nay** — gần như không bao giờ đúng khi admin đổi trạng thái thủ công. Nhiều khả năng đây là copy-paste từ cron subscription.
- `getTotalHistoriesBySubscriptionStatusId` đếm **toàn hệ thống** theo status, không theo subscription ⇒ điều kiện gần như luôn đúng sau lần đầu.
- `$data['date_added'] = date(..., $subscription['date_added'])` — truyền **string datetime** vào tham số `int $timestamp` ⇒ PHP 8 TypeError/Deprecated. (Các mail khác dùng `strtotime()`.)
- `store_info['config_url']` có thể không tồn tại ⇒ warning + rỗng (store 0 không có row `config_url`).
- `alert_email` được đọc nhưng không dùng.

#### `transaction` — hook `admin/controller/sale/subscription.addTransaction/after`
Args: `[0]=subscription_id`, `[1]=order_id`, `[2]=comment`, `[3]=amount`, `[4]=type`, `[5]=payment_method`, `[6]=payment_code`.

```
1. filter_data = {filter_subscription_id, filter_subscription_status_id = config_subscription_canceled_status_id,
                  filter_date_next = now}
2. subscriptions = getSubscriptions(filter_data)
3. foreach subscription:
     transaction_total = customer->getTotalTransactionsByOrderId(subscription.order_id)
     if transaction_total:
         order_info = sale/order->getOrder(order_id)
         if order_info && subscription.order_id == order_info.order_id:
           if order_info.payment_method == subscription.payment_method == payment_method:
             if order_info.payment_code == subscription.payment_code == payment_code:
                 load->language('mail/subscription')      ← KHÔNG prefix, KHÔNG theo language khách
                 from = config_email ; store_name = config_name
                 $data = {comment, subscription_id, payment_method, payment_code,
                          date_added = date(date_format_short, subscription.date_added)}
                 task code='mail_subscription_transaction',
                      to   = $from          ← GỬI CHO CỬA HÀNG, KHÔNG PHẢI KHÁCH
                      from = $from
                      sender = store_name
                      subject = sprintf(language->get('text_subject'), store_name)
                      content = view('mail/subscription_canceled', $data)
```

**Đặc điểm nghiệp vụ**: đây là **thông báo nội bộ cho cửa hàng** khi phát hiện subscription bị huỷ do thanh toán thất bại (3 điều kiện khớp: order, payment_method, payment_code). Tên method là `transaction` nhưng nội dung là "subscription canceled".

**Bug**: template `subscription_canceled.twig` dùng `text_subscription_id`, `text_date_added`, `text_payment_method`, `text_payment_code`, `text_comment`, `text_footer`, `store_name`, `store_url` — controller **không set** `text_*`, `store_name`, `store_url` ⇒ email gần như trống. Chỉ `subscription_id`, `payment_method`, `payment_code`, `date_added`, `comment` có giá trị.

**`amount`, `type` không được dùng.**

---

### B2.7 `mail/transaction.php`

Hook: `admin/model/customer/customer.addTransaction/after`.
Args: `[0]=customer_id`, `[1]=description`, `[2]=amount`, `[3]=order_id`.

| Bước | Logic |
|---|---|
| 1 | `getCustomer(customer_id)`; không có ⇒ return |
| 2 | `load->language('mail/transaction')` (không prefix, không theo ngôn ngữ khách) |
| 3 | Store: `getStore(customer.store_id)`; có ⇒ `name`, `url`; không ⇒ `config_name`, `config_url` |
| 4 | Language: `getLanguage(customer.language_id)`; có ⇒ code; không ⇒ `config_language` |
| 5 | `load->language('default','mail',code)` + `load->language('mail/transaction','mail',code)` |
| 6 | `subject = sprintf(mail_text_subject, store_name)` |
| 7 | `text_received = sprintf(mail_text_received, currency->format(amount, config_currency))` |
| 8 | `text_total = sprintf(mail_text_total, currency->format(getTransactionTotal(customer_id), config_currency))` |
| 9 | `store`, `store_url` |
| 10 | task `code='mail_transaction'`, `to = customer.email`, `from = config_email`, `sender = store_name` |

**Currency**: luôn `config_currency` (tiền tệ mặc định của admin), **không** dùng `customer`/`order` currency. `currency->format($value, $currency)` — tham số thứ 2 là code, tham số 3 (value) mặc định 1.0.

**Không** dùng `all('mail')` ⇒ template `transaction.twig` dùng `text_received`, `text_total`, `text_credit`, `store`, `store_url`. `text_received`/`text_total` được set; **`text_credit` rỗng** (không set) ⇒ dòng "Your account credit can deducted from your next purchase." **không xuất hiện**.

**`description` và `order_id` không được dùng** trong email.

---

## B3. Bảng biến template ↔ controller (kiểm tra chéo)

| Template | Biến template | Controller set? |
|---|---|---|
| `authorize` | username, code, ip, store, text_code, text_ip, text_regards | ✔ tất cả |
| `authorize_reset` | username, reset, ip, store, text_reset, text_link, text_ip, text_regards | ✔ tất cả |
| `customer_approve` | logo, store_url, store, text_welcome, text_login, login, button_login, text_service, text_thanks | ✔ tất cả |
| `customer_deny` | logo, store_url, store, text_welcome, text_denied, contact, button_contact, text_thanks | ✔ tất cả |
| `forgotten` | text_greeting, text_change, reset, text_ip, ip, store, store_url | ⚠ `store_url` = rỗng (key sai) |
| `gdpr_approve` | logo, store_url, store_name, text_request, text_hello, text_gdpr, text_q, text_a, text_delete, text_thanks | ✔ (nhưng không bao giờ gửi) |
| `gdpr_delete` | logo, store_url, store_name, text_request, text_hello, text_delete, text_contact, contact, button_contact, text_thanks | ✔ |
| `gdpr_deny` | logo, store_url, store_name, text_request, text_hello, text_contact, contact, button_contact, text_thanks | ✔ |
| `gdpr_export` | + customer_id, firstname, lastname, email, telephone, addresses[*], ips[*], text_* (nhiều) | ⚠ `address.company` không set |
| `returns` | text_return_id, return_id, text_date_added, date_added, text_return_status, return_status, text_comment, comment, text_footer | ✘ **5 key `text_*` rỗng** |
| `subscription_history` | text_date_added, date_added, text_subscription_status, subscription_status, text_comment, comment, store_name, store_url, text_footer | ✔ (trừ khi `store_info` thiếu `config_url`) |
| `subscription_canceled` | text_subscription_id, subscription_id, text_date_added, date_added, text_payment_method, payment_method, text_payment_code, payment_code, text_comment, comment, store_name, store_url, text_footer | ✘ **toàn bộ `text_*` + `store_name` + `store_url` rỗng** |
| `transaction` | text_received, text_total, text_credit, store, store_url | ⚠ `text_credit` rỗng |

---

## B4. Ngôn ngữ, store, tiền tệ — quy tắc phân giải

### B4.1 Ngôn ngữ

```
language_id nguồn:
  customer mail  → customer.language_id
  gdpr mail      → gdpr.language_id
  return mail    → return.language_id
  subscription   → customer.language_id
  transaction    → customer.language_id
  admin user     → KHÔNG có (dùng ngôn ngữ admin hiện tại = config_language)

fallback: getLanguage(id) không có → config_language
ngoại lệ: customer.deny → return ngay nếu không có language_info
```

**Cơ chế prefix** (điểm dễ hiểu sai nhất):

```php
$this->load->language('default', 'mail', $code);          // en-gb/default.php  → mail_date_format_short, ...
$this->load->language('mail/returns', 'mail', $code);     // en-gb/mail/returns.php → mail_text_subject, ...

// Lấy chuỗi:
$this->language->get('mail_text_subject');   // có prefix
$this->language->get('text_subject');        // KHÔNG có (chỉ khi load không prefix)

// Đưa vào template:
$data += $this->language->all('mail');       // key bị CẮT prefix → text_subject, text_hello, ...
```

`Language::load` với `$prefix` **đổi tên** key trong mảng: `text_subject` → `mail_text_subject` (và `unset` key gốc). `Language::all($prefix)` làm ngược lại. Vì vậy template luôn dùng tên **không prefix**.

**Bẫy**: `all('mail')` so khớp `substr($key,0,4) == 'mail'` — key `mailbox_x` cũng bị cắt thành `ox_x`. Không ảnh hưởng thực tế nhưng nên dùng `mail_` + kiểm `_`.

### B4.2 Store

| Mail | Nguồn store |
|---|---|
| customer approve/deny | `customer.store_id` → `getStore()` (store 0 trả `{name: config_name, url: HTTP_CATALOG}`) |
| gdpr (4 nhánh) | `gdpr.store_id` |
| returns | **`order.store_name` / `order.store_url`** (snapshot trên đơn) |
| subscription history | `setting->getSetting('config', customer.store_id)` |
| subscription transaction | `config_email` / `config_name` (không theo store) |
| transaction | `customer.store_id` → `getStore()` |
| authorize / forgotten | `config_name` (admin store) |

`from` **luôn** `config_email` (trừ subscription history dùng `store_info['config_email']`).

### B4.3 Tiền tệ

Chỉ `mail/transaction` format tiền: `currency->format($amount, config_currency)`. Không có mail nào khác format tiền (kể cả subscription — `amount` bị bỏ qua).

### B4.4 Ngày giờ

| Mail | Format key | Nguồn |
|---|---|---|
| returns | `date_format_short` (không prefix) | `return.date_modified` qua `strtotime` |
| subscription history | `mail_date_format_short` | `subscription.date_added` (**không** `strtotime` — bug) |
| subscription canceled | `date_format_short` | `subscription.date_added` (**không** `strtotime` — bug) |
| gdpr export (ips) | `mail_datetime_format` | `ip.date_added` qua `strtotime` |

---

## B5. Khác biệt admin mail vs catalog mail

| Khía cạnh | Admin (`admin/controller/mail/*`) | Catalog (`catalog/controller/mail/*`) |
|---|---|---|
| Số controller | 7 file / 10 method | 8 file (`authorize`, `forgotten`, `gdpr`, `order`, `register`, `review`, `subscription`, `transaction`) |
| Model task | `admin/model/setting/task` — **có** `deleteTaskByCode` | `catalog/model/setting/task` — **chỉ** `addTask` |
| Dedupe theo `code` | **Có** ⇒ mất mail khi trùng code | Không ⇒ mọi mail đều vào queue |
| Chạy queue | `startup/task` là pre-action của admin | catalog **không** có pre-action này ⇒ chờ admin/cron |
| Template dir | `admin/view/template/mail/` | `catalog/view/template/mail/` |
| Language dir | `admin/language/en-gb/mail/` | `catalog/language/en-gb/mail/` |
| Tiền tố key | Hỗn hợp: một số dùng prefix `mail`, một số không | Nhất quán hơn: prefix `mail` cho template theo ngôn ngữ khách |
| Alert mail cho chủ shop | Không có | Có: `mail/register.alert`, `mail/order.alert`, `mail/review` dùng `config_mail_alert` + `config_mail_alert_email` |
| `reply_to` | Không dùng | Không dùng (đều không set) |
| Attachment | Không | Không |
| Đối tượng nhận | user admin, customer, email trong `gdpr`, `return.email`, **và cả store** (subscription canceled) | customer, store owner (alert) |
| Store resolution | theo `customer.store_id` / `gdpr.store_id` / `order.store_*` | theo `config_store_id` / `order.store_*` |
| Ngôn ngữ | theo language_id của đối tượng (trừ transaction/canceled) | theo `order.language_code` hoặc `customer.language_id` |
| Số lượng email/1 request | thường 1 | alert có thể gửi **n** email (tách `config_mail_alert_email` theo dấu `,`) |

### B5.1 Chi tiết catalog mail (để so sánh, không thuộc phạm vi)

| Controller | Method | Trigger | Recipient |
|---|---|---|---|
| `mail/register` | `index` | `catalog/model/account/customer.addCustomer/after` | customer |
| `mail/register` | `alert` | như trên | `config_mail_alert_email` nếu `'account' ∈ config_mail_alert` |
| `mail/review` | `index` | `catalog/model/catalog/review.addReview/after` | `config_mail_alert_email` nếu `'review' ∈ config_mail_alert` |
| `mail/order` | `add` | `catalog/model/checkout/order.addHistory/before` | customer |
| `mail/order` | `history` | như trên | customer (khi notify) |
| `mail/order` | `alert` | như trên | `config_mail_alert_email` nếu `'order' ∈ config_mail_alert` và đơn mới |
| `mail/gdpr` | `index` | `catalog/model/account/gdpr.addGdpr/after` | email yêu cầu |
| `mail/gdpr` | `remove` | `catalog/model/account/gdpr.editStatus/after` | email yêu cầu |
| `mail/authorize` | `index` / `reset` | `catalog/controller/account/authorize.send/after` / `catalog/model/account/customer.addToken/after` | customer |
| `mail/forgotten` | `index` | `catalog/model/account/customer.addToken/after` | customer |
| `mail/transaction` | `index` | `catalog/model/account/customer.addTransaction/after` | customer |
| `mail/subscription` | `index` / `alert` | `catalog/model/checkout/subscription.addSubscription/after` | customer / store |

---

## B6. Sequence diagrams

### B6.1 Admin gửi mail cho khách hàng (approve account)

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant AC as customer/customer_approval
    participant EV as Event
    participant MC as Mail\Customer
    participant ST as setting/store + setting/setting
    participant LG as localisation/language
    participant TPL as Twig mail/customer_approve
    participant TQ as setting/task
    participant DB as MySQL
    participant CLI as marketplace/task.cli
    participant MS as task/system/mail
    participant LIB as Library\Mail

    A->>AC: click Approve (customer_approval.approve)
    AC->>DB: UPDATE customer SET status=1; DELETE customer_approval
    AC-->>EV: trigger admin/model/customer/customer_approval.approveCustomer/after
    EV->>MC: approve(route, args=[customer_id], output)
    MC->>DB: getCustomer(customer_id)
    alt không tìm thấy
        MC-->>EV: return (không gửi)
    end
    MC->>ST: getStore(customer.store_id) + getValue('config_logo', store_id)
    ST-->>MC: store_name, store_url, store_logo
    MC->>LG: getLanguage(customer.language_id)
    alt không có language
        MC->>MC: language_code = config_language
    end
    MC->>MC: load->language('default','mail',code) + ('mail/customer_approve','mail',code)
    MC->>MC: $data = language->all('mail') + logo + text_welcome(sprintf) + login + store + store_url
    MC->>TPL: render
    TPL-->>MC: HTML
    MC->>TQ: addTask({code:'mail_customer', action:'task/system/mail', args:{to,from,sender,subject,content}})
    TQ->>DB: DELETE FROM task WHERE code='mail_customer'   %% dedupe!
    TQ->>DB: INSERT task (status='pending')
    Note over TQ: startup/task shutdown → shell_exec('php index.php start &')
    CLI->>DB: SELECT task WHERE status='pending' LIMIT 1
    CLI->>DB: UPDATE task SET status='processing'
    CLI->>MS: load->controller('task/system/mail', args)
    MS->>MS: validate engine/to/from/sender/reply_to/subject/content
    alt invalid
        MS-->>CLI: ['error'=>...]
        CLI->>DB: status='failed', response=error, task_log(status=0)
    else valid
        MS->>LIB: new Mail(config_mail_engine, options)
        MS->>LIB: setTo/setFrom/setSender/setSubject/setHtml/send()
        LIB-->>MS: true | Exception
        MS-->>CLI: ['success'=>'Success: E-Mail sent!']
        CLI->>DB: status='complete', task_log(status=1), DELETE task
    end
```

### B6.2 Admin gửi mail GDPR

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant GC as customer/gdpr
    participant EV as Event
    participant MG as Mail\Gdpr
    participant DB as MySQL
    participant TQ as setting/task

    A->>GC: Approve / Deny một yêu cầu GDPR
    alt Approve
        GC->>DB: getGdpr(id)
        alt action == 'export'
            GC->>DB: UPDATE gdpr SET status=3
        else action == 'remove'
            GC->>DB: UPDATE gdpr SET status=2
        end
    else Deny
        GC->>DB: UPDATE gdpr SET status=-1
    end
    GC-->>EV: trigger admin/model/customer/gdpr.editStatus/after (gdpr_id, status)
    EV->>MG: index(route, args=[gdpr_id,status], output)
    MG->>DB: getGdpr(gdpr_id)
    alt action=='export' && status==3
        MG->>MG: export(gdpr_info)
        MG->>DB: getCustomerByEmail + getAddresses + getIps + sale/order->getOrders(filter_email)
        MG->>MG: dựng addresses[] (khử trùng lặp) + ips[]
        MG->>TQ: addTask(code='mail_gdpr', content=view('mail/gdpr_export'))
    else action=='remove' && status==3
        MG->>MG: remove(gdpr_info) → view('mail/gdpr_delete')
        MG->>TQ: addTask(code='mail_gdpr')
    else action=='approve' && status==2
        Note over MG: DEAD CODE — gdpr.action không bao giờ = 'approve'
    end
    alt status == -1
        MG->>MG: deny(gdpr_info) → text_request = mail_text_<action>
        MG->>TQ: addTask(code='mail_gdpr', content=view('mail/gdpr_deny'))
    end
    Note over TQ: cả 4 nhánh dùng CHUNG code 'mail_gdpr' ⇒ ghi đè lẫn nhau
```

### B6.3 Mail cập nhật trạng thái return

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant RC as sale/returns
    participant RM as sale/returns (model)
    participant EV as Event
    participant MR as Mail\Returns
    participant DB as MySQL
    participant TQ as setting/task

    A->>RC: đổi trạng thái + comment + tick "Notify"
    RC->>RM: addHistory(return_id, status_id, comment, notify)
    RM->>DB: UPDATE return SET return_status_id, date_modified
    RM->>DB: INSERT return_history (notify, comment strip_tags, date_added)
    RM-->>EV: trigger admin/model/sale/returns.addHistory/after
    EV->>MR: index(route, args=[return_id, status_id, comment, notify], output)
    alt notify == false
        MR-->>EV: return
    end
    MR->>DB: getReturn(return_id)
    MR->>DB: getOrder(return.order_id)
    alt có order
        MR->>MR: store_name/store_url = order.store_name/store_url
    else không
        MR->>MR: config_name / HTTP_CATALOG
    end
    MR->>DB: getLanguage(return.language_id)
    MR->>MR: load language default + mail/returns (prefix 'mail')
    MR->>MR: $data = {return_id, date_added, return_status, comment(nl2br), store, store_url}
    Note over MR: KHÔNG gọi all('mail') ⇒ text_* rỗng trong template
    MR->>TQ: addTask({code:'mail_return', to:return.email, from:config_email, sender:store_name})
    TQ->>DB: DELETE task WHERE code='mail_return'; INSERT task
```

### B6.4 Mail subscription

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant SC as sale/subscription (controller)
    participant EV as Event
    participant MS as Mail\Subscription
    participant SM as sale/subscription (model)
    participant DB as MySQL
    participant TQ as setting/task

    A->>SC: addHistory(subscription_id, status_id, comment, notify)
    SC->>SM: addHistory(...)
    SM->>DB: INSERT subscription_history; UPDATE subscription
    SC-->>EV: trigger admin/controller/sale/subscription.addHistory/after
    EV->>MS: history(route, args=[sub_id, status_id, comment, notify], output)
    MS->>SM: getSubscriptions({filter_subscription_id, filter_subscription_status_id, filter_date_next: now})
    alt không có subscription khớp (date_next != hôm nay)
        MS-->>EV: không gửi gì
    end
    loop mỗi subscription
        MS->>SM: getTotalHistoriesBySubscriptionStatusId(status_id)
        alt history_total > 0 và status khớp
            MS->>DB: getSubscriptionStatus(status_id)
            MS->>SM: getSubscriptions({filter_customer_id, filter_customer_payment_id})
            MS->>DB: getCustomer(customer_id)
            MS->>DB: getSetting('config', customer.store_id)
            MS->>DB: getLanguage(customer.language_id)
            MS->>MS: load language default + mail/subscription (prefix 'mail')
            MS->>MS: $data = {comment(nl2br nếu notify), subscription_status, date_added, text_*}
            MS->>TQ: addTask({code:'mail_subscription', to:customer.email, from:store config_email})
        end
    end

    A->>SC: addTransaction(sub_id, order_id, comment, amount, type, payment_method, payment_code)
    SC-->>EV: trigger admin/controller/sale/subscription.addTransaction/after
    EV->>MS: transaction(route, args=[...], output)
    MS->>SM: getSubscriptions({sub_id, status = config_subscription_canceled_status_id, date_next: now})
    loop mỗi subscription
        MS->>SM: getTotalTransactionsByOrderId(subscription.order_id)
        MS->>DB: getOrder(order_id)
        alt order khớp && payment_method khớp && payment_code khớp
            MS->>MS: load->language('mail/subscription')  %% không prefix, không theo ngôn ngữ khách
            MS->>TQ: addTask({code:'mail_subscription_transaction', to: config_email, ...})
            Note over TQ: gửi cho CỬA HÀNG, không cho khách
        end
    end
```

### B6.5 Mail transaction (credit)

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant CC as customer/customer
    participant CM as customer/customer (model)
    participant EV as Event
    participant MT as Mail\Transaction
    participant DB as MySQL
    participant CUR as Currency
    participant TQ as setting/task

    A->>CC: nhập description + amount, submit addTransaction
    CC->>CM: addTransaction(customer_id, description, amount)   %% order_id mặc định 0
    CM->>DB: INSERT customer_transaction (customer_id, order_id=0, description, amount, date_added)
    CM-->>EV: trigger admin/model/customer/customer.addTransaction/after
    EV->>MT: index(route, args=[customer_id, description, amount, order_id], output)
    MT->>DB: getCustomer(customer_id)
    alt không có customer
        MT-->>EV: return
    end
    MT->>DB: getStore(customer.store_id)
    MT->>DB: getLanguage(customer.language_id)
    MT->>MT: load language default + mail/transaction (prefix 'mail')
    MT->>CUR: format(amount, config_currency)
    MT->>CM: getTransactionTotal(customer_id)
    MT->>CUR: format(total, config_currency)
    MT->>MT: $data = {text_received, text_total, store, store_url}
    MT->>TQ: addTask({code:'mail_transaction', to:customer.email, from:config_email, sender:store_name})
    TQ->>DB: DELETE task WHERE code='mail_transaction'; INSERT task
```

---

## B7. Edge cases (Part B)

| # | Tình huống | Hành vi thực tế | Rebuild nên |
|---|---|---|---|
| 1 | Customer không tồn tại | `return` im lặng, không log | Log warning |
| 2 | Customer không có `language_id` hợp lệ | fallback `config_language` (trừ `customer.deny` → **không gửi**) | Luôn fallback |
| 3 | `customer.email` rỗng/sai | Task được tạo; `task/system/mail` trả `error_to`; task `failed` + `task_log(0)`. Không ai biết | Validate trước khi enqueue |
| 4 | `config_mail_engine` rỗng | `error_engine`; task `failed` | Cảnh báo trong dashboard |
| 5 | SMTP sai mật khẩu | `Mail::send()` ném Exception → `task.cli` bắt → `failed` với message + file + line | Retry có backoff |
| 6 | Hai mail cùng `code` trong 1 request | Mail đầu **bị xoá** khỏi queue (`deleteTaskByCode`) | Code phải unique (thêm id/timestamp) |
| 7 | Mail queue khi catalog-only traffic | Không có request admin ⇒ mail nằm chờ vô hạn | Cron/queue worker độc lập |
| 8 | `task` đang `processing` mà process chết | Không có timeout/reaper ⇒ queue **kẹt vĩnh viễn** (`start()` return nếu có task processing) | Thêm stale-lock timeout |
| 9 | `gdpr.action == 'approve'` | Không tồn tại ⇒ mail approve không bao giờ gửi | Sửa điều kiện thành `action=='remove' && status==2` |
| 10 | GDPR export cho email không có customer | `text_hello` = "Hello **User**,"; `addresses`/`ips` rỗng; vẫn gửi | Giữ (đúng thiết kế) |
| 11 | GDPR export có nhiều order cùng địa chỉ | Khử trùng lặp bằng so sánh mảng đầy đủ (bao gồm `firstname`/`lastname`) ⇒ cùng địa chỉ nhưng tên khác vẫn bị coi là khác | Dedupe theo hash địa chỉ |
| 12 | `gdpr_export.twig` dùng `address.company` | Không bao giờ render | Set `company` hoặc bỏ khỏi template |
| 13 | `return.notify = false` | Không gửi | Giữ |
| 14 | `return.email` rỗng | Task `failed` (`error_to`) | Validate ở form tạo return |
| 15 | Return không có order (`order_id=0`) | `store_name = config_name`, `store_url = HTTP_CATALOG` | Giữ |
| 16 | Return template thiếu `text_*` | Email không có nhãn | Set `all('mail')` |
| 17 | Subscription `date_next != today` | Mail **không gửi** dù admin đổi trạng thái | Bỏ `filter_date_next` cho luồng admin |
| 18 | Subscription history `date_added` | `date($fmt, "2024-01-01 10:00:00")` → TypeError PHP 8 | `strtotime()` |
| 19 | Subscription canceled | `to = config_email` ⇒ khách **không nhận** thông báo huỷ | Xác nhận lại với stakeholder |
| 20 | Subscription canceled template | Toàn bộ `text_*` + `store_name`/`store_url` rỗng | Set đầy đủ |
| 21 | `store_info['config_url']` không tồn tại (store 0) | Warning + chuỗi rỗng | Dùng `HTTP_CATALOG` |
| 22 | `admin/mail/forgotten` `config_store_url` | Key không tồn tại ⇒ `store_url` rỗng | Dùng `config_url`/`HTTP_CATALOG` |
| 23 | `authorize.reset` `username` | Lấy user **đang đăng nhập**, không phải user bị reset | Dùng `$user_info['username']` |
| 24 | Mail `authorize` subject | `"Security"` — không có tên cửa hàng ⇒ dễ bị spam filter | Thêm store name |
| 25 | Mail `transaction` `text_credit` | Rỗng ⇒ mất 1 dòng nội dung | Set hoặc bỏ khỏi template |
| 26 | Currency | Luôn `config_currency`; khách dùng EUR vẫn thấy USD | Dùng `customer`/`order` currency |
| 27 | `reply_to` | Không mail nào set ⇒ reply về `from` (`config_email`) | Cho phép cấu hình |
| 28 | Attachment | Không hỗ trợ (dù library có) | Thêm nếu cần hoá đơn PDF |
| 29 | `task/system/mail` `error_content` | Language chỉ có `error_message` ⇒ message = `"error_content"` | Sửa key |
| 30 | Ngôn ngữ mail | `mail/transaction` và `mail/subscription.transaction` load **không prefix, không theo ngôn ngữ khách** ⇒ luôn là ngôn ngữ admin | Load theo `customer.language_id` |
| 31 | Template `.twig` không tồn tại | Twig ném `SyntaxError` → `Exception('Error: Could not load template ...')` → task `failed` | Kiểm tra file khi deploy |
| 32 | `mail/returns` thiếu trong `modify` permission | Nhóm Administrator mặc định **không** có `mail/returns` trong `modify` (chỉ `access`) ⇒ không ảnh hưởng vì là event, nhưng nếu expose route sẽ 403 | Bổ sung nếu expose |
| 33 | Event subscription mail không được đăng ký | `mail/subscription.history` và `.transaction` **không có** dòng trong `oc_event` seed ⇒ **hai method này không bao giờ chạy** | Đăng ký `admin/controller/sale/subscription.addHistory/after` → `mail/subscription.history` |

> **Điểm 33 là phát hiện quan trọng nhất của Part B**: seed chỉ có `mail.subscription` trỏ tới `catalog/model/checkout/subscription.addSubscription/after` → `mail/subscription` (catalog). Không có event nào trỏ tới `mail/subscription.history` hay `.transaction`. Nghĩa là trong bản alpha này, **mail subscription phía admin là dead code**.

---

## B8. Open questions / bất định

1. **`shop/` directory**: toàn bộ task `task/catalog/*.info` ghi vào `DIR_OPENCART . 'shop/<host>/data/...'` nhưng thư mục không tồn tại và catalog không đọc JSON. Có phải kiến trúc "SSR/static data" bị bỏ dở? → Quyết định: bỏ hay hoàn thiện.
2. **Ai chạy queue mail?** Chỉ admin request (shutdown hook) hoặc `php index.php start` thủ công. Không có cron entry mặc định cho `cron/task`. → Cần worker độc lập.
3. **`mail/subscription.history` có chủ đích bị tắt?** Điều kiện `filter_date_next = today` + không có event row gợi ý đây là code chưa hoàn thiện.
4. **`comment.spam` xoá vĩnh viễn** — có đúng nghiệp vụ? Không có audit trail ngoài `customer_history` "SPAMMER!!!".
5. **`article.rating` gộp rating comment** — bug hay chủ đích "tổng điểm bài viết"?
6. **Topic phẳng** — có cần phân cấp trong tương lai? Schema hiện tại không hỗ trợ; nếu cần phải thêm `parent_id` + closure table như `category_path`.
7. **Tag** — có cần UI quản trị? Hiện chỉ có thể tạo qua code.
8. **Trang article detail** — không có controller; cần spec riêng (route, layout, comment block, related articles, breadcrumb, SEO).
9. **`error_comment` 25 vs 2** — chọn ngưỡng nào?
10. **GDPR export** — có cần bao gồm đơn hàng, review, subscription, download không? Hiện chỉ có account + addresses + IP.
11. **Mail GDPR approve** — sửa điều kiện `action=='approve'` thành `action=='remove' && status==2`?
12. **`mail/returns` trong `modify`** — thêm vào permission mặc định?

---

## B9. Checklist rebuild (rút gọn)

**CMS**
- [ ] Model `editStatus` cho article + topic (hoặc bỏ endpoint enable/disable).
- [ ] Transaction cho `addArticle`/`editArticle`/`addTopic`/`editTopic`.
- [ ] `editArticle` merge description theo language thay vì delete-all.
- [ ] Validate ≥1 store; validate `topic_id`/`tag_id`/`layout_id` tồn tại.
- [ ] Sửa `getTotalComments` (JOIN `ad`), `filter_customer_id`, `filter_date_from/to`.
- [ ] Thống nhất `LIKE` giữa list và total; `filter_store_id` dùng `null`.
- [ ] `getRatings(aid, 0)` lọc `article_comment_id = 0`.
- [ ] Cascade `article_rating` khi xoá article/comment.
- [ ] `deleteTopic` xử lý `article.topic_id`.
- [ ] Nạp `article_tags`; viết `article.js`/`comment.js`; endpoint autocomplete tag.
- [ ] Bỏ mọi `*.description.tag`; đọc tag qua `*_to_tag`.
- [ ] Viết `catalog/controller/cms/article.php` + view `.twig`.
- [ ] Đổi `catalog/view/template/cms/*.html` → `.twig`.
- [ ] Sửa key ảnh trong `topic_form.twig`.
- [ ] Bổ sung CKEditor asset.

**Mail**
- [ ] `code` unique theo từng email (thêm id) HOẶC bỏ dedupe.
- [ ] Worker queue độc lập (cron) + timeout cho task `processing`.
- [ ] Set đầy đủ `text_*` cho `returns`, `subscription_canceled`, `transaction` (`text_credit`).
- [ ] Sửa `config_store_url` → `config_url`/`HTTP_CATALOG` (admin forgotten).
- [ ] `strtotime()` cho `date_added` ở subscription.
- [ ] Load language theo `customer.language_id` cho `transaction` và `subscription.transaction`.
- [ ] Sửa điều kiện GDPR approve (`action=='remove' && status==2`).
- [ ] Đăng ký (hoặc xoá) event cho `mail/subscription.history|transaction`.
- [ ] Xác nhận `subscription_canceled` gửi cho store hay customer.
- [ ] Thêm `error_content` vào language hoặc đổi sang `error_message`.
- [ ] Retry + dead-letter cho mail `failed`.
- [ ] `reply_to` cấu hình được; attachment nếu cần hoá đơn.
