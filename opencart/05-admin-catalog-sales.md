# 05 — Admin Back-office: Catalog, Sales/Orders, Customers, Marketing

> **Nguồn:** OpenCart 5.0.0.0 Alpha, base `/home/ubuntu/projects/ECOMMERCE/opencart/upload`
> **Phạm vi:** toàn bộ controller/model admin thuộc `catalog/*`, `sale/*`, `customer/*`, `marketing/*`, `startup/*` (auth), `common/*` (dashboard/header/footer/column_left/security), `system/library/cart/user.php`, cùng schema DB liên quan.
> **Đối tượng đọc:** đội rebuild bằng ngôn ngữ khác. Tài liệu này phải đủ để **không cần đọc lại PHP**.
> **Quy ước viết:** mọi route dùng dạng `a/b` hoặc `a/b.method`. Mọi giá trị mặc định lấy từ `install/opencart-en-gb.sql` (bảng `oc_setting`) hoặc từ code. Các chỗ code **không** làm gì (gap) được đánh dấu rõ `⚠ GAP`.

---

## 0. Tổng quan kiến trúc admin & bản đồ route

### 0.1 Chuỗi pre-action của admin (thứ tự tuyệt đối)

```
startup/setting → startup/session → startup/language → startup/application
→ startup/extension → startup/startup → startup/error → startup/event
→ startup/cli → startup/task → startup/login → startup/authorize → startup/permission
```

Bốn bước quyết định bảo mật:

| Bước | File | Trách nhiệm |
|---|---|---|
| `startup/session` | `admin/controller/startup/session.php` | Khởi tạo session engine, đọc cookie `session_name`, set cookie với `session_expire`, `session_path`, `secure=HTTPS`, `httponly=false`, `SameSite=session_samesite` |
| `startup/login` | `admin/controller/startup/login.php` | Khởi tạo `$this->user` (library `Cart\User`), chặn nếu chưa đăng nhập, kiểm tra `user_token` |
| `startup/authorize` | `admin/controller/startup/authorize.php` | 2FA (chỉ khi `config_user_2fa` bật) |
| `startup/permission` | `admin/controller/startup/permission.php` | Kiểm tra quyền `access` theo route |

### 0.2 Bảng route admin của domain này

| Route | Method | Chức năng | Quyền `modify` cần |
|---|---|---|---|
| `catalog/product` | GET | Danh sách sản phẩm | — |
| `catalog/product.list` / `.getList` | GET | Fragment danh sách (AJAX) | — |
| `catalog/product.form` | GET | Form thêm/sửa | — |
| `catalog/product.save` | POST (JSON) | Thêm/sửa | `catalog/product` |
| `catalog/product.copy` | POST (JSON) | Nhân bản | `catalog/product` |
| `catalog/product.enable` / `.disable` | POST (JSON) | Bật/tắt hàng loạt | `catalog/product` |
| `catalog/product.delete` | POST (JSON) | Xoá hàng loạt | `catalog/product` |
| `catalog/product.report` / `.getReport` | GET | Báo cáo lượt xem | — |
| `catalog/product.autocomplete` | GET (JSON) | Autocomplete | — |
| `catalog/category` … `.save` `.delete` `.enable` `.disable` `.repair` `.autocomplete` | | CRUD + rebuild path | `catalog/category` |
| `catalog/manufacturer` … | | CRUD | `catalog/manufacturer` |
| `catalog/review` … + `.rating` | | CRUD + trigger tính lại rating | `catalog/review` |
| `catalog/information` … | | CRUD | `catalog/information` |
| `catalog/filter` … | | CRUD filter group + filter | `catalog/filter` |
| `catalog/attribute` … | | CRUD attribute group + attribute | `catalog/attribute` |
| `catalog/option` … | | CRUD option + option value | `catalog/option` |
| `catalog/download` … + `.report` | | CRUD + báo cáo tải | `catalog/download` |
| `catalog/subscription_plan` … + `.copy` | | CRUD + copy | `catalog/subscription_plan` |
| `sale/order` `.list` `.info` `.delete` `.invoice` `.shipping` `.history` `.createInvoiceNo` `.call` `.autocomplete` | | Xem/xoá/in bill/phiếu giao/đổi trạng thái qua API | `sale/order` |
| `sale/returns` `.form` `.save` `.delete` `.history` `.addHistory` | | CRUD + lịch sử | `sale/returns` |
| `sale/subscription` `.info` `.delete` `.history` `.addHistory` `.order` `.log` `.call` | | Xem/đổi trạng thái/xoá | `sale/subscription` |
| `customer/customer` `.form` `.save` `.delete` `.enable` `.disable` `.unlock` `.login` `.payment` `.deletePayment` `.history` `.addHistory` `.transaction` `.addTransaction` `.ip` `.authorize` `.deleteAuthorize` `.autocomplete` `.customfield` | | CRUD + tab phụ | `customer/customer` |
| `customer/customer_group` `.form` `.save` `.delete` | | CRUD | `customer/customer_group` |
| `customer/customer_approval` `.approve` `.deny` | | Duyệt tài khoản | `customer/customer_approval` |
| `customer/gdpr` `.approve` `.deny` `.delete` | | Duyệt GDPR | `customer/gdpr` |
| `customer/address` `.form` `.save` `.delete` `.address` | | Sổ địa chỉ | `customer/customer` |
| `marketing/coupon` `.form` `.save` `.delete` `.enable` `.disable` `.history` | | CRUD coupon | `marketing/coupon` |
| `marketing/contact` `.send` | | Gửi email hàng loạt | `marketing/contact` |
| `common/dashboard` | GET | Dashboard | — (miễn kiểm tra) |
| `common/login` `.login` `.logout` `.forgotten` `.authorize` | | Auth | miễn kiểm tra |
| `common/security` `.install` `.storage` `.storage_delete` `.admin` `.admin_delete` | | Dọn rác cài đặt | `common/security` |

### 0.3 Quy ước response

- **HTML**: `$this->response->setOutput($this->load->view('<route>', $data))`.
- **JSON**: `$this->response->addHeader('Content-Type: application/json'); $this->response->setOutput(json_encode($json));`
- **Lỗi form**: `$json['error']['<field>'] = 'message'`; luôn kèm `$json['error']['warning'] = error_warning` nếu có bất kỳ lỗi field nào và chưa có `warning`.
- **Lỗi hành động hàng loạt**: `$json['error'] = 'message'` (string, không phải mảng).
- **Thành công**: `$json['success'] = text_success`; khi thêm mới trả thêm `$json['<entity>_id']`.
- **Redirect**: `$json['redirect'] = <url>`.

### 0.4 Cực kỳ quan trọng: KHÔNG có transaction

`system/library/db.php` **chỉ có** `query()`, `escape()`, `countAffected()`, `getLastId()`, `isConnected()`. **Không có** `beginTransaction/commit/rollback`.

⇒ Mọi thao tác "save" nhiều bảng (product, category, order, customer…) là **chuỗi INSERT/UPDATE/DELETE tuần tự, không nguyên tử**. Nếu lỗi giữa chừng, dữ liệu sẽ **nửa vời**. Đây là hành vi gốc cần tái hiện (hoặc cải thiện có chủ đích — xem §17).

### 0.5 Multi-language / multi-store: quy ước chung

- Bảng `*_description` có PK `(entity_id, language_id)`.
- `getDescriptions($id)` trả về mảng **keyed by language `code`** (vd `en-gb`), không phải `language_id`. Riêng `getAttributeDescriptions`, `getFilterDescriptions` cũng keyed by `code`.
- Bảng `*_to_store` (product/category/manufacturer/information) quyết định entity hiển thị ở store nào. `store_id = 0` là store mặc định.
- Bảng `*_to_layout` keyed `(entity_id, store_id) → layout_id`; **chỉ ghi khi layout_id > 0**.
- `seo_url` keyed `(store_id, language_id, key, value)`; `key` ∈ {`product_id`, `category` (`path`), `manufacturer_id`, `information_id`}, `value` là id hoặc path string.

---

## 1. Xác thực Admin (Authentication)

### 1.1 Actors & entry points

| Actor | Entry point | Ghi chú |
|---|---|---|
| Quản trị viên chưa đăng nhập | `GET index.php?route=common/login` | Form login |
| | `POST index.php?route=common/login.login&login_token=<t>` | JSON |
| | `GET/POST common/forgotten`, `.confirm`, `.reset`, `.password` | Quên mật khẩu |
| | `GET/POST common/authorize`, `.send`, `.save`, `.reset`, `.confirm`, `.unlock` | 2FA |
| Quản trị viên đã đăng nhập | `common/logout` | Đăng xuất |

### 1.2 Library `Cart\User` (system/library/cart/user.php)

Đây là "session user" của admin. Trạng thái nội bộ:

```
user_id:int=0, username:string, firstname:string, lastname:string,
email:string, user_group_id:int=0, permission:array<string,string[]>
```

**Constructor** (chạy mỗi request qua `startup/login`):

1. Nếu `session.data['user_id']` tồn tại:
2. `SELECT * FROM oc_user WHERE user_id = ? AND status = '1'`
3. Nếu có row: gán các field; **UPDATE `oc_user`.`ip` = oc_get_ip()** (ghi đè mỗi request).
4. `SELECT permission FROM oc_user_group WHERE user_group_id = ?`
5. `json_decode(permission, true)`; nếu là array thì merge vào `$this->permission`.
6. Nếu **không** có row (user bị xoá hoặc `status=0`): gọi `logout()` → session `user_id` bị unset ⇒ request tiếp theo bị đá về login.

**`login(string $username, string $password): bool`**

```
SELECT * FROM oc_user WHERE username = <escape(username)> AND status = '1'
if num_rows == 0 → return false
if password_verify(password, row.password):
      rehash = password_needs_rehash(row.password, PASSWORD_DEFAULT)
elif row.salt tồn tại AND row.password == sha1(salt . sha1(salt . sha1(password))):
      rehash = true
elif row.password == md5(password):
      rehash = true
else: return false

if rehash: UPDATE oc_user SET password = password_hash(password, PASSWORD_DEFAULT)
session.data['user_id'] = user_id
gán lại toàn bộ property + load permission như constructor
return true
```

- **Thuật toán hash hiện hành:** PHP `password_hash($pw, PASSWORD_DEFAULT)` (bcrypt). Cột `oc_user.password` là `varchar(255)`.
- **Tương thích ngược:** hỗ trợ 2 định dạng legacy (`sha1(salt+sha1(salt+sha1(pw)))` nếu có cột `salt`, và `md5(pw)`). **Lưu ý:** schema `oc_user` **không có** cột `salt` ⇒ nhánh sha1 là dead code trong bản này; chỉ md5 legacy còn hiệu lực.
- **Không** có đếm số lần đăng nhập sai, **không** có lockout, **không** có captcha, **không** có rate limit ở tầng `user->login`.
- **Không** kiểm tra `user_group` tồn tại; nếu group bị xoá, `permission` rỗng ⇒ user đăng nhập được nhưng không vào được trang nào (trừ ignore list).

**`logout()`**: unset `session.data['user_id']`, reset toàn bộ property về rỗng/0. **Không** xoá `user_token` (controller `common/logout` làm việc đó).

**`hasPermission(string $key, string $value): bool`**: `isset($permission[$key]) && in_array($value, $permission[$key])`. Không có wildcard, không có hierarchy, không có super-user bypass.

### 1.3 Use case UC-AUTH-01: Đăng nhập

**Preconditions:** chưa đăng nhập (hoặc token sai).

**Main flow:**

1. `GET common/login`:
   - `load->language('common/login')`, set title, add script `./view/javascript/common/login.js`.
   - Nếu **đã đăng nhập** và `user_token` GET == session `user_token` → redirect `common/dashboard`.
   - Nếu `user_token` GET tồn tại nhưng **khác** session → `error_warning = error_token` ("Invalid token session. Please login again.").
   - Ngược lại nếu `session.data['error']` tồn tại → hiển thị và unset (flash message).
   - Nếu `session.data['success']` tồn tại → hiển thị và unset.
   - **Sinh `session.data['login_token'] = oc_token(32)`** (hex 32 ký tự) → nhúng vào action URL: `common/login.login&login_token=<token>`.
   - `forgotten` link chỉ hiện khi `config_mail_engine` có giá trị.
2. `POST common/login.login&login_token=<t>`:
   - `$post_info = request.post + ['username'=>'', 'password'=>'', 'redirect'=>'']`
   - Nếu đã đăng nhập + token hợp lệ → `json.redirect = dashboard` (nhưng vẫn tiếp tục các bước sau).
   - **Kiểm tra login_token:** nếu `login_token` GET không set, hoặc session không có, hoặc khác nhau → `session.data['error'] = error_login`, `json.redirect = common/login` (full page reload).
   - Nếu chưa có json: `user->login(username, html_entity_decode(password, ENT_QUOTES, 'UTF-8'))`. Thất bại → `json.error = error_login` = **"No match for Username and/or Password."**
   - Thành công:
     - `session.data['user_token'] = oc_token(32)`
     - **unset `session.data['login_token']`** (token dùng 1 lần)
     - `user_login` insert: `{ip: oc_get_ip(), user_agent: HTTP_USER_AGENT}` qua `model_user_user->addLogin`
     - `json.redirect = common/dashboard&user_token=<new token>`
3. Client JS redirect.

**Alternate/Exception:**

| # | Điều kiện | Kết quả |
|---|---|---|
| A1 | login_token sai/thiếu/hết (đã dùng) | flash `error_login` + redirect về form login |
| A2 | username không tồn tại | `json.error = error_login` (không tiết lộ user có tồn tại hay không) |
| A3 | user `status = 0` | Query không trả row ⇒ `error_login` |
| A4 | password legacy md5/sha1 | Verify thành công, **tự động rehash** sang bcrypt |
| A5 | `user_token` GET sai | startup/login đá về `common/login`; controller hiển thị `error_token` |

**Postconditions:** `session.user_id`, `session.user_token` được set; 1 row `oc_user_login`; `oc_user.ip` được cập nhật.

**Ghi chú bảo mật:** `login_token` chỉ chống replay form, **không** chống brute-force (kẻ tấn công chỉ cần GET form mới cho mỗi lần thử). Không có khoá tài khoản admin trong bản alpha.

### 1.4 Use case UC-AUTH-02: Đăng xuất

`GET common/logout`:
1. `user->logout()` (unset `session.user_id`)
2. `unset(session.data['user_token'])`
3. Redirect `common/login`

Không xoá session cookie, không huỷ toàn bộ session data (các flash message còn lại vẫn sống).

### 1.5 Use case UC-AUTH-03: Quên / đặt lại mật khẩu

**Điều kiện tiên quyết chung:** `config_mail_engine` phải truthy, nếu không mọi bước redirect về `common/login`.

**Bước 1 — `common/forgotten` (GET):** nếu đã đăng nhập hoặc mail engine tắt → redirect login. Render form với `confirm = url(common/forgotten.confirm)`, `back = url(common/login)`.

**Bước 2 — `common/forgotten.confirm` (POST JSON):**
```
if user->isLogged() || !config_mail_engine → json.redirect = common/login
user_info = model_user_user->getUserByEmail(post.email)
if !user_info → json.error = error_email  ("The E-Mail Address was not found in our records!")
else:
   session.data['success'] = text_success
   model_user_user->addToken($user_info['customer_id'], 'password', oc_token(40))
   json.redirect = common/login
```
> ⚠ **BUG GỐC (phải quyết định khi rebuild):** `addToken` được gọi với `$user_info['customer_id']` — cột này **không tồn tại** trong `oc_user` (đúng phải là `user_id`). Kết quả: `user_id = 0`, token gắn cho user 0 ⇒ **reset mật khẩu không bao giờ hoạt động đúng** trong bản alpha. Đồng thời email reset được gửi qua event `mail.admin.user.forgotten` (trigger `admin/model/user/user.addToken/after`) nhưng không có token hợp lệ.

**Bước 3 — `common/forgotten.reset` (GET `email`,`code`):**
```
user_info = model_user_user->getTokenByCode(code)
if !user_info || !user_info.email || user_info.email !== email || user_info.type != 'password':
     model_account_customer->deleteTokenByCode(code)   // ⚠ model không tồn tại trong admin → lỗi
     session.data['error'] = error_code
     redirect common/login
session.data['reset_token'] = oc_token(26)
render forgotten_reset với reset = url(common/forgotten.password, email&code&reset_token)
```

**Bước 4 — `common/forgotten.password` (POST JSON):**
- Kiểm tra `reset_token` GET == session → nếu sai: `session.error = error_session`, `json.redirect = account/forgotten` (**route storefront — bug**).
- Kiểm tra lại token/email/type; nếu sai → `error_code`, redirect login.
- Validate mật khẩu (xem §14.3):
  - `oc_validate_length($password, config_user_password_length, 40)` → `error_password_length`
  - `config_user_password_uppercase` && !`/[A-Z]/` → thêm "uppercase"
  - `config_user_password_lowercase` && !`/[a-z]/` → "lowercase"
  - `config_user_password_number` && !`/[0-9]/` → "number"
  - `config_user_password_symbol` && !`/[^a-zA-Z0-9]/` → "symbol"
  - Nếu có danh sách thiếu → `error_password` = "Password must contain %s and be between %d and 40 characters!"
  - `post.confirm != post.password` → `error_confirm`
- Thành công: `session.success = text_reset`; `model_user_user->editPassword(user_id, password)` (hash bcrypt); unset `reset_token`; `deleteTokenByCode(code)` (⚠ lại gọi `model_account_customer` — bug); `json.redirect = common/login`.

### 1.6 Use case UC-AUTH-04: 2FA / Authorize thiết bị

Bật/tắt bằng `config_user_2fa` (⚠ **không có trong seed SQL** ⇒ mặc định OFF).

**Cơ chế cookie:** `admin_authorize` = token 32 hex, `setcookie(..., time() + 60*60*24*90)` = **90 ngày**, không set `httponly`/`secure`/`samesite`.

**`startup/authorize` (mỗi request):**

```
route = get.route (bỏ phần sau dấu '.' cuối)
token = cookie['admin_authorize'] ?? ''

if route == 'common/authorize' && !config_user_2fa:
     redirect common/dashboard

if config_user_2fa:
     token_info = model_user_user->getAuthorizeByToken(user.id, token)
     if token_info && token_info.status: return null        // thiết bị tin cậy
     ignore = [common/authorize, common/login, common/logout, common/forgotten]
     if route not in ignore:
         if token_info && !token_info.status && token_info.attempts > 2:
              → Action('common/authorize.reset')
         if !token_info || (!token_info.status && token_info.attempts <= 2):
              → Action('common/authorize')
```

`getAuthorizeByToken` trả kèm `attempts = SUM(total)` của **tất cả** bản ghi authorize của user (không chỉ token hiện tại).

**`common/authorize.index` (GET):**
1. `token_info = getAuthorizeByToken(user.id, token)`
2. Nếu `token_info.total > 2` → redirect `common/authorize.reset`.
3. Nếu **chưa có** token_info: sinh `token = oc_token(32)`, `addAuthorize(user_id, {token, ip, user_agent})`, `setcookie('admin_authorize', token, +90 ngày)`.
4. `session.data['code'] = oc_token(6)` ← **mã 6 ký tự hex** (chỉ 16^6 = 16.7M khả năng, không giới hạn thời gian sống ngoài session).
5. Tính `redirect`: nếu route hiện tại không phải `common/login`/`common/authorize` thì dựng lại URL từ toàn bộ query (bỏ `route`, `user_token`) → `url->link(route, query)`. Ngược lại → dashboard.
6. Render `common/authorize` với `action = url(common/authorize.save)`.

**`common/authorize.send` (POST JSON):** kiểm tra token_info; nếu không có → redirect `common/authorize`; nếu `total > 2` → redirect `common/authorize.reset`; nếu OK → sinh `session.code = oc_token(6)`, `json.success = text_sent`. (Email thực tế do event `mail.admin.user.authorize` gửi, trigger `admin/controller/common/authorize.send/after`.)

**`common/authorize.save` (POST JSON):**
```
if !token_info → json.redirect = common/authorize
elif token_info.total > 2 → json.redirect = common/authorize.reset
elif post.code != session.code:
     total = token_info.total + 1
     if total <= 2: json.error = error_code  ("Security code does not match!")
     else: unset(session.code); json.redirect = common/authorize.reset
     editAuthorizeTotal(user_authorize_id, total)
else:
     editAuthorizeStatus(user_authorize_id, true)
     editAuthorizeTotal(user_authorize_id, 0)
     redirect = urldecode(html_entity_decode(post.redirect))
     if redirect && str_starts_with(redirect, HTTP_SERVER):
          json.redirect = redirect . '&user_token=' . session.user_token
     else: json.redirect = common/dashboard&user_token=…
```

**`common/authorize.reset` (GET):** nếu không có token_info hoặc `total <= 2` → redirect dashboard. Ngược lại render trang "unlock".

**`common/authorize.confirm` (POST JSON):** nếu `!token_info || total <= 2` → redirect `common/authorize`. Ngược lại `addToken(user_id, 'authorize', oc_token(32))` → `json.success = text_link` (gửi link mở khoá qua email).

**`common/authorize.unlock` (GET `email`,`code`)** — route công khai, không chặn cross-site vì email client:
```
user_info = getTokenByCode(code)
if user_info && user_info.email === email:
     text_unlock = text_unlock ; resetAuthorizes(user_id)   // UPDATE user_authorize SET total=0
else: text_unlock = text_failed
deleteTokenByCode(code)
user->logout(); unset(session.user_token)
render authorize_unlock với login = url(common/login)
```

**Bảng trạng thái 2FA:**

| Trạng thái | Điều kiện | Hành vi |
|---|---|---|
| Chưa có thiết bị | không có row `user_authorize` cho token | Tạo row mới, cookie 90 ngày, hiện form nhập mã |
| Đã xác thực | `status = 1` | Bỏ qua 2FA |
| Đang thử | `status = 0`, `total ≤ 2` | Hiện form nhập mã |
| Khoá | `total > 2` | Bắt buộc unlock qua email |
| Unlock | `resetAuthorizes` | `total = 0`, user bị logout, phải login lại |

### 1.7 `common/security` (dọn rác cài đặt)

Không thuộc auth nhưng nằm trong `common/` và ảnh hưởng vận hành:

- `getList()` phát hiện: thư mục `install/` còn tồn tại; `DIR_STORAGE` vẫn nằm trong `DIR_SYSTEM.'storage/'`; `DIR_APPLICATION` vẫn là `admin/`; thư mục `admin/` cũ còn sau khi đổi tên.
- `install` (POST JSON): yêu cầu `modify common/security`; xoá đệ quy `DIR_OPENCART.'install/'`.
- `storage` (POST JSON): **di chuyển** thư mục storage ra ngoài webroot theo lô **200 file/request** (`page` param, trả `json.next` để client gọi tiếp). Validate: `name` phải bắt đầu bằng `storage`; đường dẫn mới **không** được nằm dưới `DOCUMENT_ROOT/../`; `config.php` (root + admin) phải writable. Khi xong: rewrite `define('DIR_STORAGE', ...)` trong cả 2 file config.
- `admin` (POST JSON): đổi tên thư mục admin theo lô 200 file; `name` chỉ `[a-zA-Z0-9]`; **chặn** các tên `admin, catalog, extension, image, install, system`; rewrite `HTTP_SERVER` và `DIR_APPLICATION` trong `config.php` mới; trả `json.redirect` tới admin mới.
- `storage_delete`, `admin_delete`: xoá thư mục cũ (chỉ khi thư mục hiện tại **khác** thư mục cũ).

---

## 2. Mô hình phân quyền (Permission)

### 2.1 Cấu trúc `user_group.permission`

Cột `oc_user_group.permission` là `TEXT` chứa JSON:

```json
{
  "access": ["catalog/product", "catalog/category", "sale/order", "..."],
  "modify": ["catalog/product", "catalog/category", "sale/order", "..."]
}
```

- **Key ngoài cùng** chỉ có 2 giá trị được dùng: `access`, `modify`.
- **Value** là mảng **route string** (không phải action/method). Ví dụ `catalog/product`, `extension/opencart/payment/paypal`.
- Lưu: `json_encode($data['permission'])` (không có flag, không escape unicode).
- Đọc: `json_decode($permission, true)`; nếu không phải array → bỏ qua (permission rỗng).

**Seed mặc định** (`install/opencart-en-gb.sql`):

| user_group_id | name | permission |
|---|---|---|
| 1 | Administrator | JSON đầy đủ (access + modify cho ~150 route) |
| 2 | Demonstration | `''` (rỗng) |
| 3 | Marketing | `''` |
| 4 | Product Data Entry | `''` |
| 5 | Order Processing | `''` |
| 6 | Accounting | `''` |
| 7 | Customer Service | `''` |

> **Quan trọng:** **KHÔNG có super-user bypass**. `user_group_id = 1` không được đối xử đặc biệt ở bất kỳ đâu trong code. Administrator chỉ có toàn quyền vì JSON của nó liệt kê mọi route. Nếu rebuild, nên giữ nguyên semantics này (hoặc thêm bypass có chủ đích và ghi rõ).

### 2.2 `startup/permission` — kiểm tra theo route

```php
if (isset(get['route'])) {
    pos = strrpos(route, '.');
    route = (pos === false) ? route : substr(route, 0, pos);
    ignore = [
      'common/dashboard','common/login','common/logout','common/forgotten',
      'common/authorize','common/language','error/not_found','error/permission'
    ];
    if (!in_array(route, ignore) && !user->hasPermission('access', route))
        return new Action('error/permission');
}
```

**Điểm cần lưu ý:**
- Cắt tại dấu `.` **cuối cùng** ⇒ `catalog/product.save` → `catalog/product`. Nhưng `catalog/product.getList` → `catalog/product`. Với route chứa nhiều dấu chấm (vd `extension/opencart/payment/paypal.order`) vẫn cắt đúng 1 lần.
- **Chỉ kiểm tra `access`**, không kiểm tra `modify`. `modify` do từng controller tự gọi `hasPermission('modify', '<route>')`.
- Không có route (`route` param không tồn tại) → **bỏ qua toàn bộ** kiểm tra (nhưng `startup/login` vẫn chặn nếu chưa login).
- `error/permission` và `error/not_found` nằm trong ignore để tránh vòng lặp vô hạn.

### 2.3 `startup/login` — kiểm tra đăng nhập + token

```php
route = get.route (bỏ hậu tố sau '.' cuối)

// Bước 1: chưa đăng nhập
ignore_1 = ['common/login','common/forgotten','common/language','common/authorize','cron/cron']
registry.set('user', new Cart\User(registry))
if (!user->isLogged() && !in_array(route, ignore_1)) → Action('common/login')

// Bước 2: đã đăng nhập nhưng thiếu/sai user_token
ignore_2 = ['common/login','common/logout','common/forgotten','common/language',
            'common/authorize','cron/cron','error/not_found','error/permission']
if (!in_array(route, ignore_2) &&
    (!isset(get['user_token']) || !isset(session.user_token) || get['user_token'] != session.user_token))
        → Action('common/login')
```

**Hệ quả:** mọi URL admin (trừ ignore list) **bắt buộc** phải có `&user_token=<session token>`. Thiếu token ⇒ quay về form login (không phải 403). Đây là CSRF-token-kiểu-cũ: token nằm trong query string của **mọi** link và form.

### 2.4 `error/permission`

Route `error/permission` render trang thông báo "You do not have permission to access this page". Nó nằm trong ignore list của cả `startup/login` và `startup/permission` ⇒ có thể hiển thị ngay cả khi user không có quyền gì.

### 2.5 `user/user_permission` — UI cấu hình quyền

- `form()` quét **toàn bộ** file `.php` trong `DIR_APPLICATION.'controller/'` (đệ quy) để sinh danh sách route có thể cấp quyền:

```php
files = oc_directory_read(DIR_APPLICATION.'controller/', true, '/\.php$/')
foreach file:
    controller = substr(file, strlen(DIR_APPLICATION.'controller/'))
    permission = substr(controller, 0, strrpos(controller, '.'))
    if (!in_array(permission, ignore)) permissions[] = permission
```

- `ignore` (không hiển thị trong UI): `common/dashboard, common/startup, common/login, common/logout, common/forgotten, common/authorize, common/footer, common/header, common/column_left, common/language, common/pagination, error/not_found, error/permission, event/currency, event/debug, event/language, event/statistics, startup/application, startup/authorize, startup/error, startup/event, startup/extension, startup/language, startup/login, startup/notification, startup/permission, startup/sass, startup/session, startup/setting, startup/startup`.
- Quyền của extension: quét `DIR_EXTENSION` theo pattern `admin/controller/.+\.php` → route `extension/<vendor>/<...>`.
- `save()`: `name` phải 1..64 (validate `3..64`, xem §14), `permission` là mảng 2 chiều từ form; `addUserGroup` / `editUserGroup` lưu `json_encode(permission)`.
- `delete()`: chỉ `DELETE FROM oc_user_group` — **không** kiểm tra user đang thuộc group, **không** cascade. User thuộc group bị xoá sẽ có permission rỗng.

### 2.6 Bảng quyền thực tế theo màn hình (domain này)

| Màn hình | `access` | `modify` |
|---|---|---|
| Danh sách sản phẩm | `catalog/product` | — |
| Lưu/xoá/copy/bật-tắt sản phẩm | `catalog/product` | `catalog/product` |
| Tương tự cho category/manufacturer/review/information/filter/attribute/option/download/subscription_plan | `catalog/<x>` | `catalog/<x>` |
| Order | `sale/order` | `sale/order` (chỉ delete + createInvoiceNo + call) |
| Returns | `sale/returns` | `sale/returns` |
| Subscription | `sale/subscription` | `sale/subscription` |
| Customer | `customer/customer` | `customer/customer` |
| Customer group | `customer/customer_group` | `customer/customer_group` |
| GDPR | `customer/gdpr` | `customer/gdpr` |
| Coupon | `marketing/coupon` | `marketing/coupon` |
| Contact | `marketing/contact` | `marketing/contact` |
| Dashboard widget | `extension/opencart/dashboard/<code>` | `extension/opencart/dashboard/<code>` |
| Security | `common/security` | `common/security` |

---

## 3. Product CRUD

### 3.1 Bảng `oc_product` — mọi cột

| Cột | Kiểu | Nguồn | Ghi chú |
|---|---|---|---|
| `product_id` | int(11) AI | | PK |
| `master_id` | int(11) | `master_id` | 0 = sản phẩm độc lập; >0 = id sản phẩm master (variant) |
| `model` | varchar(64) | `model` | **Bắt buộc**, 1..64 |
| `location` | varchar(128) | `location` | Tự do |
| `variant` | text (JSON) | `variant[]` | Map `product_option_id → value` (giá trị biến thể) |
| `override` | text (JSON) | `override[]` | Map `field_name → 1` (field nào biến thể ghi đè master) |
| `quantity` | int(4) | `quantity` | Không validate âm/dương |
| `stock_status_id` | int(11) | `stock_status_id` | FK `stock_status` |
| `image` | varchar(255) | `image` | Đường dẫn tương đối trong `DIR_IMAGE` |
| `manufacturer_id` | int(11) | `manufacturer_id` | 0 = không |
| `shipping` | tinyint(1) | `shipping` | Cần ship hay không |
| `price` | decimal(15,4) | `price` | Không validate |
| `points` | int(8) | `points` | Điểm thưởng |
| `tax_class_id` | int(11) | `tax_class_id` | |
| `date_available` | date | `date_available` | Mặc định `date('Y-m-d')` khi thêm mới |
| `weight` | decimal(15,8) | `weight` | |
| `weight_class_id` | int(11) | `weight_class_id` | Mặc định `config_weight_class_id` |
| `length`/`width`/`height` | decimal(15,8) | `length`/`width`/`height` | |
| `length_class_id` | int(11) | `length_class_id` | Mặc định `config_length_class_id` |
| `subtract` | tinyint(1) | `subtract` | Trừ kho khi bán |
| `minimum` | int(11) | `minimum` | SL tối thiểu mỗi lần mua |
| `sales` | int(11) | — | Ghi bởi job/report, không qua form |
| `rating` | int(11) | — | Tính lại từ review (§5.2) |
| `status` | tinyint(1) | `status` | |
| `sort_order` | int(11) | `sort_order` | |
| `date_added` | datetime | NOW() | |
| `date_modified` | datetime | NOW() | |

### 3.2 Các bảng con

| Bảng | PK | Cột | Ý nghĩa |
|---|---|---|---|
| `product_description` | (product_id, language_id) | name varchar(255), description mediumtext, meta_title varchar(255), meta_description varchar(255), meta_keyword varchar(255) | Đa ngôn ngữ |
| `product_code` | product_code_id | product_id, identifier_id varchar(11), value varchar(255) | SKU/UPC/EAN/JAN/ISBN/MPN theo `identifier` |
| `product_to_category` | (product_id, category_id) | | N:N |
| `product_filter` | (product_id, filter_id) | | N:N |
| `product_to_tag` | (product_id, tag_id) | | N:N (tag) |
| `product_to_store` | (product_id, store_id) | | Multi-store |
| `product_to_download` | (product_id, download_id) | | File số |
| `product_related` | (product_id, related_id) | | **Đối xứng 2 chiều** |
| `product_attribute` | (product_id, attribute_id, language_id) | text text | Giá trị attribute theo ngôn ngữ |
| `product_option` | product_option_id | product_id, option_id, value text, required tinyint | Option của SP |
| `product_option_value` | product_option_value_id | product_option_id, product_id, option_id, option_value_id, quantity int(3), subtract tinyint, price decimal(15,4), points int(8), weight decimal(15,8) | Giá trị option + điều chỉnh |
| `product_subscription` | (product_id, subscription_plan_id, customer_group_id) | trial_price decimal(10,4), price decimal(10,4) | Gói định kỳ theo nhóm KH |
| `product_discount` | product_discount_id | customer_group_id, quantity int(4), priority int(5), price decimal(15,4), type char(1), date_start date, date_end date | Giảm giá theo SL |
| `product_image` | product_image_id | image varchar(255), sort_order int(3) | Ảnh phụ |
| `product_to_layout` | (product_id, store_id) | layout_id | Layout override |
| `product_report` | product_report_id | store_id, ip, country, date_added | Lượt xem (storefront ghi) |

### 3.3 Danh sách sản phẩm — filter & sort

**Filter params** (whitelist `allowed`): `filter_name`, `filter_model`, `filter_category_id`, `filter_manufacturer_id`, `filter_price_from`, `filter_price_to`, `filter_quantity_from`, `filter_quantity_to`, `filter_store_id`, `filter_language_id`, `filter_status`, `sort`, `order`, `page`.

**Ngữ nghĩa SQL** (`getProducts`):

| Filter | Điều kiện SQL |
|---|---|
| `filter_name` | `LCASE(pd.name) LIKE '<lower(name)>%'` — **prefix match**, không phải contains |
| `filter_model` | `LCASE(p.model) LIKE '<lower>%' OR LCASE(pc.value) LIKE '<lower>%'` (LEFT JOIN `product_code`) |
| `filter_category_id` | `p2c.category_id = X` (LEFT JOIN `product_to_category`) |
| `filter_manufacturer_id` | `p.manufacturer_id = X` |
| `filter_price_from/to` | `p.price >= / <=` |
| `filter_quantity_from/to` | `p.quantity >= / <=` |
| `filter_store_id` | `p2s.store_id = X` (LEFT JOIN `product_to_store`) |
| `filter_language_id` | `pd.language_id = X` (mặc định `config_language_id`) |
| `filter_status` | `p.status = X` |
| `filter_master_id` | `p.master_id = X` (dùng nội bộ cho `editVariants`) |
| `filter_filter_id` / `filter_tag_id` | join tương ứng |

- Luôn `WHERE pd.language_id = <lang>` + `GROUP BY p.product_id`.
- Sort map: `name→pd.name`, `model→p.model`, `price→p.price`, `quantity→p.quantity`, `status→p.status`, `sort_order→p.sort_order`. Mặc định `pd.name ASC`. `order` chỉ nhận `DESC`, còn lại ASC.
- Phân trang: `start = (page-1) * config_pagination_admin`, `limit = config_pagination_admin` (mặc định **10**). Nếu `limit < 1` → 20; `start < 0` → 0.
- Mỗi row trả thêm `variant`, `override` đã `json_decode`.
- **Cột "special" trong list** không lấy từ `product_special` (bảng này **không tồn tại** trong bản 5.0.0.0): controller lặp `getDiscounts()` và lấy **discount đầu tiên** đang hiệu lực:

```php
foreach (getDiscounts(product_id) as d) {
  if ((d.date_start == '0000-00-00' || strtotime(d.date_start) < time())
   && (d.date_end   == '0000-00-00' || strtotime(d.date_end)   > time())) { special = d.price; break; }
}
```
`getDiscounts` đã `ORDER BY quantity, priority, price` ⇒ "special" = giá của discount có quantity nhỏ nhất đang hiệu lực.

- `edit` link kèm `&master_id=<id>` nếu sản phẩm là variant; `variant` link (`&master_id=<product_id>`) chỉ hiện khi `master_id = 0` (SP gốc).

### 3.4 Form sản phẩm — dữ liệu nạp

`form()` nạp: `product_description` (keyed by language code), `model`, `product_codes` (kèm `code` từ `identifier`), `price`, `tax_classes`, `quantity` (mặc định 1), `minimum` (1), `subtract` (1), `stock_statuses`, `location`, `date_available` (mặc định hôm nay; `0000-00-00` → rỗng), `shipping` (1), `length/width/height`, `length_classes` (mặc định `config_length_class_id`), `weight`, `weight_classes` (mặc định `config_weight_class_id`), `status` (mặc định true), `sort_order` (1), `manufacturer` (autocomplete), `product_categories` (kèm `path` dạng `A &gt; B`), `product_filters` (kèm `group &gt; name`), `stores` (0 + tất cả store), `product_store` (mặc định `[0]`), `product_downloads`, `product_relateds`, `product_attributes` (kèm description theo lang), `customer_groups`, `product_options` (kèm `product_option_value` + `option_values` cho select/radio/checkbox/image), `variant`, `override`, `subscription_plans`, `product_subscriptions`, `product_discounts` (date `0000-00-00` → `''`), `image`+`thumb`, `product_images`, `product_seo_url`, `layouts`, `product_layout`, `report` (10 dòng/trang), `config_file_max_size` (bytes = `config_file_max_size * 1024 * 1024`).

**Variant mode:** nếu GET có `master_id`:
- `text_variant` = thông báo "You are editing a variant of product #N" kèm link về master.
- `options` được nạp từ **master** (không phải variant) để render UI chọn giá trị biến thể.
- `$data['variant'][product_option_id]` và `$data['override']['variant'][product_option_id]` quyết định option nào được override.

### 3.5 Use case UC-PROD-01: Lưu sản phẩm

**Preconditions:** đăng nhập + `modify catalog/product`.

**Input** (`POST`, JSON response) — các key được khai báo trong `$required`:

```
product_id=0, master_id=0, product_description=[], model='', product_code=[],
location='', variant=[], override=[], quantity=0, minimum=0, subtract=0,
stock_status_id=0, date_available='', manufacturer_id=0, shipping=0,
price=0.0, points=0, weight=0.0, weight_class_id=0, length=0.0,
length_class_id=0, status=0, tax_class_id=0, sort_order=0
```
Các key **không** khai báo nhưng được dùng: `image`, `width`, `height`, `product_category`, `product_filter`, `product_tag`, `product_store`, `product_download`, `product_related`, `product_attribute`, `product_option`, `product_subscription`, `product_discount`, `product_image`, `product_seo_url`, `product_layout`.

**Main flow (validate):**

1. `hasPermission('modify','catalog/product')` → nếu sai `error.warning = error_permission`.
2. **Với từng language** trong `product_description`:
   - `oc_validate_length(name, 1, 255)` → `error['name_<language_id>'] = error_name`
   - `oc_validate_length(meta_title, 1, 255)` → `error['meta_title_<language_id>'] = error_meta_title`
3. `oc_validate_length(model, 1, 64)` → `error.model = error_model`.
4. **Product codes:** với mỗi `product_code[i]`:
   - `identifier_info = model_localisation_identifier->getIdentifier(identifier_id)`
   - Nếu `identifier_info.validation` khác rỗng và `!oc_validate_regex(value, validation)` → `error['code_<i>'] = sprintf(error_regex, product_code[i].code)`
5. **Variant required options:** nếu `master_id > 0`:
   ```
   product_options = getOptions(master_id)
   foreach po:
     if isset(post.override.variant[po.product_option_id]) && po.required && empty(post.variant[po.product_option_id]):
         error['option_<product_option_id>'] = sprintf(error_required, po.name)
   ```
6. **SEO URL:** nếu `product_seo_url` truthy, với mỗi `store_id → language_id → keyword`:
   - `oc_validate_length(keyword, 1, 64)` → `error['keyword_<store>_<lang>'] = error_keyword`
   - `oc_validate_path(keyword)` → `error_keyword_character` (regex `/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u` — **cho phép dấu `/`**)
   - `seo_url_info = getSeoUrlByKeyword(keyword, store_id)`; nếu tồn tại **và** (`key != 'product_id'` **hoặc** `value != product_id` hiện tại) → `error_keyword_exists`
7. Nếu có bất kỳ `error` nào và chưa có `error.warning` → thêm `error.warning = error_warning`.

**Main flow (persist):**

```
if !product_id:
    if !master_id: product_id = addProduct(post)
    else:          product_id = addVariant(master_id, post)
else:
    if !master_id: editProduct(product_id, post)
    else:          editVariant(master_id, product_id, post)
    editVariants(product_id, post)     // luôn chạy khi edit, kể cả SP thường
json.product_id = product_id (chỉ khi thêm mới)
json.success = text_success
```

**`addProduct($data)` — thứ tự ghi (không transaction):**

1. `INSERT oc_product SET master_id, model, location, variant=json_encode(variant) (hoặc ''), override=json_encode(override) (hoặc ''), quantity, minimum, subtract=(bool), stock_status_id, date_available, manufacturer_id, shipping=(bool), price=(float), points, weight=(float), weight_class_id, length, width, height, length_class_id, status=(bool), tax_class_id, sort_order, date_added=NOW(), date_modified=NOW()`
2. `product_id = lastId`
3. Nếu `data.image` truthy: `UPDATE oc_product SET image = ?` (ảnh **không** nằm trong INSERT)
4. `product_description[]` → `addDescription` mỗi language
5. `product_code[]` → `addCode` (identifier_id, value)
6. `product_category[]` → `addCategory`
7. `product_filter[]` → `addFilter`
8. `product_tag[]` → `addTag`
9. `product_store[]` → `addStore`
10. `product_download[]` → `addDownload`
11. `product_related[]` → `addRelated` (**2 chiều**, xem dưới)
12. `product_attribute[]`: nếu `attribute_id` truthy → `deleteAttributes(product_id, attribute_id)` rồi `addAttribute(product_id, attribute_id, language_id, {text})` cho từng language
13. `product_option[]` → `addOption`
14. `product_subscription[]` → `addSubscription`
15. `product_discount[]` → `addDiscount`
16. `product_image[]` → `addImage` (image, sort_order)
17. `product_seo_url[store][lang]` → `addSeoUrl('product_id', product_id, keyword, store, lang)`
18. `product_layout[store]` nếu layout_id > 0 → `addLayout`
19. `cache->delete('product')`

**`editProduct($product_id, $data)` — thứ tự:**

1. `UPDATE oc_product SET ... image=?, date_modified=NOW()`
2. `deleteDescriptions` → `addDescription` từng language
3. `deleteCodes` → `addCode`
4. `deleteCategories` → `addCategory`
5. `deleteFilters` → `addFilter`
6. `deleteTags` → `addTag`
7. `deleteStores` → `addStore`
8. `deleteDownloads` → `addDownload`
9. `deleteRelated` → `addRelated`
10. `deleteAttributes(product_id)` → nếu `product_attribute` không rỗng: với mỗi attribute (có `attribute_id`): `deleteAttributes(product_id, attribute_id)` rồi add từng language
11. `deleteOptions` → `addOption`
12. `deleteSubscriptions` → `addSubscription`
13. `deleteDiscounts` → `addDiscount`
14. `deleteImages` → `addImage`
15. `deleteSeoUrlsByKeyValue('product_id', id)` → `addSeoUrl`
16. `deleteLayouts` → `addLayout` (nếu layout_id > 0)
17. `cache->delete('product')`

**Quy tắc `addRelated` (đối xứng):**

```sql
DELETE FROM product_related WHERE product_id = A AND related_id = B;
INSERT INTO product_related SET product_id = A, related_id = B;
DELETE FROM product_related WHERE product_id = B AND related_id = A;
INSERT INTO product_related SET product_id = B, related_id = A;
```
⇒ Quan hệ **luôn 2 chiều**. `deleteRelated(A)` xoá cả `product_id = A` **và** `related_id = A`.

**Quy tắc `addOption`:**

```
if data.product_option_id: INSERT ... SET product_option_id = <id>, product_id
else:                      INSERT ... SET product_id
+ option_id, required=(int)
+ nếu KHÔNG có product_option_value: value = escape(data.value)     // option kiểu text/date/time/…
+ nếu CÓ product_option_value: với mỗi value → addOptionValue(...)
```

**`addOptionValue`:**

```
INSERT product_option_value SET
  [product_option_value_id nếu được truyền],
  product_option_id, product_id, option_id, option_value_id,
  quantity=(int), subtract=(int), price=(float), points=(int), weight=(float)
```

**`addSubscription` (idempotent theo bộ 3):**

```
if NOT EXISTS (product_id, customer_group_id, subscription_plan_id):
    INSERT product_subscription SET product_id, customer_group_id,
        subscription_plan_id, trial_price=(float), price=(float)
```

**`addDiscount`:** `INSERT product_discount SET product_id, customer_group_id, quantity, priority, price=(float), type, date_start, date_end` — **không validate** type ∈ {F,P}, không validate date_start ≤ date_end, không validate quantity ≥ 1.

**`addImage`:** `INSERT product_image SET product_id, image, sort_order`.

### 3.6 Variant / Master product

**Khái niệm:** một sản phẩm "master" (`master_id = 0`) có thể có nhiều "variant" (`master_id = master.product_id`). Variant **kế thừa** mọi field của master trừ những field nằm trong `override`.

**`addVariant(master_id, data)`:**

```
master_info = getProduct(master_id)
override = (array) data.override
ignore = ['product_id','master_id','quantity','override','variant']
product_data = {}
foreach master_info as key => value:
    if !array_key_exists(key, override) && !in_array(key, ignore): product_data[key] = value

// descriptions: kế thừa từng field không bị override
foreach master descriptions[lang][key]:
    if !isset(override.product_description[lang][key]): product_data.product_description[lang][key] = value

// các collection: kế thừa NGUYÊN BỘ nếu key không có trong override
if !isset(override.product_attribute):  product_data.product_attribute  = getAttributes(master)
if !isset(override.product_category):   product_data.product_category   = getCategories(master)
if !isset(override.product_discount):   product_data.product_discount   = getDiscounts(master)
if !isset(override.product_download):   product_data.product_download   = getDownloads(master)
if !isset(override.product_filter):     product_data.product_filter     = getFilters(master)
if !isset(override.product_image):      product_data.product_image      = getImages(master)
if !isset(override.product_layout):     product_data.product_layout     = getLayouts(master)
if !isset(override.product_subscription): product_data.product_subscription = getSubscriptions(master)
if !isset(override.product_related):    product_data.product_related    = getRelated(master)
if !isset(override.product_store):      product_data.product_store      = getStores(master)
// product_option: KHÔNG kế thừa (variant không có option riêng)
// product_seo_url: KHÔNG kế thừa (SEO phải unique)

// POST data thắng nếu key chưa có
foreach data as key => value: if !isset(product_data[key]): product_data[key] = value
foreach data.product_description[lang][key]: if !isset(product_data...): gán

return addProduct(product_data)
```

**`editVariant(master_id, product_id, data)`:** cùng thuật toán, kết thúc bằng `editProduct(product_id, product_data)`.
> ⚠ Bug gốc: vòng lặp descriptions dùng `foreach ($product_descriptions as $product_description)` rồi `$language_id = $product_description['language_id']` — nhưng `getDescriptions` trả keyed by **code**, nên `$product_description['language_id']` vẫn đúng (row có cột đó) ⇒ hoạt động được nhưng khác `addVariant`.

**`editVariants(master_id, data)`** — đồng bộ ngược xuống variant khi sửa master:

```
unset(data.product_option)                       // option không đẩy xuống variant
products = getProducts(['filter_master_id' => master_id])
foreach product:
    override = product.override (đã decode) hoặc []
    replace = ['product_id','master_id','quantity','override','variant']
    product_data = {}
    foreach product as key => value:
        if (array_key_exists(key, override) || in_array(key, replace)): product_data[key] = value
        // ⇒ chỉ giữ field mà variant ĐÃ override (để không ghi đè) + các field định danh

    // descriptions: chỉ giữ field đã override
    foreach product descriptions[lang][key]:
        if isset(override.product_description[lang][key]): product_data...[key] = value

    // collections: nếu variant override thì GIỮ của variant (getX(product.product_id))
    if isset(override.product_code):        product_data.product_code        = getCodes(product.product_id)
    if isset(override.product_attribute):   product_data.product_attribute   = getAttributes(...)
    if isset(override.product_category):    product_data.product_category    = getCategories(...)
    if isset(override.product_discount):    product_data.product_discount    = getDiscounts(...)
    if isset(override.product_download):    product_data.product_download    = getDownloads(...)
    if isset(override.product_filter):      product_data.product_filter      = getFilters(...)
    if isset(override.product_image):       product_data.product_image       = getImages(...)
    if isset(override.product_layout):      product_data.product_layout      = getLayouts(...)
    if isset(override.product_subscription): product_data.product_subscription = getSubscriptions(...)
    if isset(override.product_related):     product_data.product_related     = getRelated(...)
    product_data.product_seo_url = getSeoUrls(product.product_id)   // LUÔN giữ SEO riêng
    if isset(override.product_store):       product_data.product_store       = getStores(...)

    // POST data của master thắng nếu variant chưa có key
    foreach data as key => value: if !isset(product_data[key]): product_data[key] = value
    foreach data.product_description[lang][key]: if !isset(...): gán

    editProduct(product.product_id, product_data)
```

### 3.7 Copy sản phẩm

`copyProduct(product_id)`:

1. `product_info = getProduct(product_id)`; nếu không có → trả 0.
2. `product_data = product_info`; gán `sku=''`, `upc=''`, `rating='0'`, `status='0'`.
3. Nạp toàn bộ collection từ bản gốc: `product_attribute, product_code, product_category, product_description, product_discount, product_download, product_tags, product_filter, product_image, product_layout, product_option, product_subscription, product_related, product_store`.
   > ⚠ **BUG GỐC:** `product_tags` được gán bằng `getFilters()` và `product_filter` được gán bằng `getTags()` — **hoán đổi**. Bản copy sẽ có filter/tag sai.
4. Với mỗi `product_option`: `product_option_id = 0`; với mỗi `product_option_value`: `product_option_value_id = 0` (để INSERT sinh id mới).
5. `addProduct(product_data)`.
6. **Không** copy: `product_seo_url` (SEO phải unique), `product_report`, `product_to_layout` (có copy), `sales`.
7. `status` mới = 0 ⇒ bản copy **luôn bị tắt**.

Controller `copy` nhận `post.selected[]` và lặp `copyProduct` cho từng id; trả `json.success` (không trả id).

### 3.8 Delete sản phẩm

`deleteProduct(product_id)` — thứ tự:

```
DELETE FROM oc_product WHERE product_id = ?
deleteAttributes(product_id)        // product_attribute
deleteCodes(product_id)             // product_code
deleteCategories(product_id)        // product_to_category
deleteDescriptions(product_id)      // product_description
deleteDiscounts(product_id)         // product_discount
deleteDownloads(product_id)         // product_to_download
deleteFilters(product_id)           // product_filter
deleteImages(product_id)            // product_image
deleteLayouts(product_id)           // product_to_layout
deleteOptions(product_id)           // product_option + product_option_value
deleteRelated(product_id)           // cả 2 chiều
deleteReports(product_id)           // product_report
deleteStores(product_id)            // product_to_store
deleteSubscriptions(product_id)     // product_subscription
deleteTags(product_id)              // product_to_tag

// Cross-domain
model_catalog_review->deleteReviewsByProductId(product_id)      // xoá review
model_design_seo_url->deleteSeoUrlsByKeyValue('product_id', id) // xoá SEO
model_marketing_coupon->deleteProductsByProductId(product_id)   // xoá coupon_product

editMasterId(product_id, 0)   // ⚠ UPDATE trên row VỪA XOÁ → no-op
cache->delete('product')
```

**Hệ quả cần biết:**
- **Không** kiểm tra `order_product` ⇒ xoá sản phẩm đã bán vẫn thành công; đơn hàng cũ vẫn hiển thị đúng vì `order_product` lưu **snapshot** `name`, `model`, `price`.
- **Không** xoá `product_report` của các sản phẩm khác, không xoá file ảnh.
- Variant của sản phẩm bị xoá **không** bị xoá và **không** được reset `master_id` (do no-op ở trên) ⇒ **variant mồ côi**. Đây là bug cần xử lý khi rebuild.
- Không xoá `product_viewed`, `customer_wishlist`, `cart` rows liên quan.

### 3.9 Enable / Disable

`editStatus(product_id, bool)` = `UPDATE oc_product SET status = ?`. Không đụng `date_modified`, không xoá cache. Controller lặp `post.selected[]`.

### 3.10 Báo cáo lượt xem sản phẩm

`getReports(product_id, start=0, limit=10)`:
`SELECT ip, store_id, country, date_added FROM product_report WHERE product_id = ? ORDER BY date_added ASC LIMIT start, limit`.
`getTotalReports` = COUNT. Controller map `store_id → store name` (`0` → `config_name`).

### 3.11 Autocomplete sản phẩm (`catalog/product.autocomplete`)

Input: `filter_name`, `filter_model`, `limit` (mặc định `config_autocomplete_limit` = **5**).
Output mỗi item:

```json
{
  "product_id": 1,
  "name": "<strip_tags(html_entity_decode(name))>",
  "model": "...",
  "option": [ { product_option_id, product_option_value: [{product_option_value_id, option_value_id, name, price|false}], option_id, name, type, value, required } ],
  "subscription": [ { subscription_plan_id, customer_group_id, name, description } ],
  "price": "12.0000"
}
```
`description` của subscription dùng template `text_subscription_duration` / `text_subscription_cancel` với `config_currency`.

---
## 4. Category CRUD

### 4.1 Bảng

| Bảng | PK | Cột |
|---|---|---|
| `category` | category_id | image varchar(255), parent_id int(11), status tinyint(1), sort_order int(3) |
| `category_description` | (category_id, language_id) | name varchar(255), description mediumtext, meta_title, meta_description, meta_keyword (đều varchar(255)) |
| `category_path` | (category_id, path_id) | level int(11) — **closure table** |
| `category_filter` | (category_id, filter_id) | |
| `category_to_store` | (category_id, store_id) | |
| `category_to_layout` | (category_id, store_id) | layout_id |

### 4.2 Closure table `category_path` — thuật toán chuẩn

Đây là **MySQL Hierarchical Data Closure Table Pattern**. Mỗi category có N+1 row trong `category_path` (N = số tổ tiên, +1 cho chính nó), `level` bắt đầu từ 0 tại **tổ tiên cao nhất**.

**Ví dụ:** `A` (root) → `B` → `C`

| category_id | path_id | level |
|---|---|---|
| A | A | 0 |
| B | A | 0 |
| B | B | 1 |
| C | A | 0 |
| C | B | 1 |
| C | C | 2 |

**`getPaths(category_id)`**: `SELECT * FROM category_path WHERE category_id = ? ORDER BY level ASC`.
**`getPath(category_id)`**: `implode('_', array_column(getPaths(id), 'path_id'))` ⇒ chuỗi `"A_B_C"`.
**`getPathsByPathId(path_id)`**: `SELECT * FROM category_path WHERE path_id = ? ORDER BY level ASC` ⇒ **tất cả con cháu** (kể cả chính nó).

### 4.3 `addCategory($data)` — rebuild path

```
INSERT oc_category SET image, parent_id, sort_order, status
category_id = lastId

foreach category_description[language_id] → addDescription

level = 0
foreach getPaths(parent_id) as result:          // path của CHA, level 0..k
    addPath(category_id, result.path_id, level)
    level++
addPath(category_id, category_id, level)        // tự trỏ, level = k+1

foreach category_filter[] → addFilter
foreach category_store[]  → addStore

// SEO: keyword phải nối theo cây
parent_path = getPath(parent_id)                // "A_B" hoặc '' nếu root
path = parent_path ? parent_path . '_' . category_id : category_id
foreach category_seo_url[store][lang] as keyword:
    seo_url_info = getSeoUrlByKeyValue('path', parent_path, store, lang)
    if seo_url_info: keyword = seo_url_info.keyword . '/' . keyword
    addSeoUrl('path', path, keyword, store, lang)

foreach category_layout[store] as layout_id:
    if layout_id: addLayout(category_id, store, layout_id)
```

> **Lưu ý:** nếu `parent_id = 0` thì `getPaths(0)` trả **rỗng** (không có row path_id=0) ⇒ category root chỉ có 1 row `(id, id, 0)`.

### 4.4 `editCategory($category_id, $data)` — rebuild path + SEO cây con

Đây là logic phức tạp nhất của domain catalog. Trình tự:

```
1. UPDATE oc_category SET image, parent_id, sort_order, status
2. deleteDescriptions → addDescription từng language

3. path_old = getPath(category_id)                       // "A_B_C"
   path_parent = parent_id ? getPath(parent_id) : ''
   path_new = path_parent ? path_parent . '_' . category_id : (string)category_id

4. deletePaths(category_id)                              // xoá closure rows của CHÍNH nó

5. paths = []
   foreach getPaths(parent_id) as r: paths[] = r.path_id  // tổ tiên mới
   foreach getPaths(category_id) as r: paths[] = r.path_id // ⚠ luôn rỗng vì vừa deletePaths ở bước 4

6. level = 0
   foreach paths as path_id: addPath(category_id, path_id, level); level++
   addPath(category_id, category_id, level)

7. repairCategories(category_id)                          // rebuild toàn bộ cây con

8. SEO:
   keywords_parent = parent_id ? getSeoUrlsByKeyValue('path', path_parent) : []
   seo_urls = []
   foreach category_seo_url[store][lang] as keyword:
       if path_parent: keyword = keywords_parent[store][lang] . '/' . keyword
       seo_urls[store][lang][path_new] = keyword

   keywords_old = getSeoUrlsByKeyValue('path', path_old)
   results = getSeoUrls(['filter_key'=>'path', 'filter_value'=> path_old . '\_%'])   // con cháu
   foreach results as r:
       path    = implode('_', [path_new, substr(r.value, strlen(path_old)+1)])
       keyword = implode('/', [seo_urls[r.store][r.lang][path_new],
                               oc_substr(r.keyword, oc_strlen(keywords_old[r.store][r.lang])+1)])
       seo_urls[r.store][r.lang][path] = keyword
       deleteSeoUrlsByKeyValue('path', str_replace('_','\_', r.value))

   deleteSeoUrlsByKeyValue('path', str_replace('_','\_', path_old))
   foreach seo_urls[store][lang][path] as value => keyword: addSeoUrl('path', value, keyword, store, lang)

9. deleteFilters → addFilter
10. deleteStores  → addStore
11. deleteLayouts → addLayout (nếu layout_id > 0)
```

> ⚠ **Bug gốc:** bước 5 đọc `getPaths(category_id)` **sau khi** đã `deletePaths` ⇒ luôn rỗng ⇒ nhánh "giữ lại phần path còn lại của node hiện tại" không bao giờ chạy. Trên thực tế path mới được xây từ `getPaths(parent_id)` + chính nó, đúng như mong đợi, nhưng code thừa.

### 4.5 `repairCategories($parent_id = 0)` — đệ quy

```
rows = SELECT * FROM oc_category WHERE parent_id = ?
foreach row:
    deletePaths(row.category_id)
    level = 0
    foreach getPaths(parent_id) as path:
        addPath(row.category_id, path.path_id, level); level++
    addPath(row.category_id, row.category_id, level)
    repairCategories(row.category_id)          // đệ quy
```

Gọi từ: `catalog/category.repair` (nút "Repair" trên UI, `modify catalog/category`), và từ `editCategory` với `parent_id = category_id`.

### 4.6 `deleteCategory($category_id)` — cascade

```
DELETE oc_category WHERE category_id = ?
deleteDescriptions, deleteFilters, deleteStores, deleteLayouts
model_catalog_product->deleteCategoriesByCategoryId(category_id)     // product_to_category
model_marketing_coupon->deleteCategoriesByCategoryId(category_id)    // coupon_category

path = getPath(category_id)
deleteSeoUrlsByKeyValue('path', str_replace('_','\_', path))
deleteSeoUrlsByKeyValue('path', str_replace('_','\_', path . '_%'))

// XOÁ ĐỆ QUY CON CHÁU
foreach getPathsByPathId(category_id) as r:
    if r.category_id != category_id: deleteCategory(r.category_id)

deletePaths(category_id)
cache->delete('category')
```

**Hệ quả:** xoá 1 category ⇒ xoá **toàn bộ cây con** và **mọi liên kết product/coupon** tới chúng. Sản phẩm **không** bị xoá, chỉ mất liên kết category.

### 4.7 Validate khi lưu category

1. `modify catalog/category` → `error.warning`.
2. Với từng language: `name` 1..255 → `error['name_<lang>']`; `meta_title` 1..255 → `error['meta_title_<lang>']`.
3. **Chống cycle:** nếu `category_id > 0` và `parent_id > 0`:
   ```
   foreach getPaths(parent_id) as r:
       if r.path_id == category_id: error.parent = error_parent
   ```
   `error_parent` = **"The parent category you have chosen is a child of the current one!"**
4. SEO: `keyword` 1..64, `oc_validate_path`, unique theo `(store_id, keyword)` — nếu trùng: chỉ chấp nhận khi `seo_url_info.key == 'path'` **và** `seo_url_info.value == getPath(category_id)`.
5. Nếu có lỗi và chưa có `warning` → thêm `error_warning`.

### 4.8 Danh sách category — filter đặc biệt

- `filter_name` dùng **HAVING** với tách từ: cắt theo space, thay `' &gt; '`/`' > '` bằng space, mỗi từ thành `LCASE(name) LIKE '%word%'`, nối bằng `AND`, OR với `LCASE(name) LIKE '<lower(filter_name)>'` ⇒ cho phép search theo **path** ("Components > Monitors > test 1").
- `name` trong list là `GROUP_CONCAT(cd1.name ORDER BY cp.level SEPARATOR ' &gt ')` ⇒ hiển thị full path.
- Sort: `name→name`, `status→c1.status`, `sort_order→sort_order`. Mặc định `sort_order ASC`.
- `filter_store_id` → join `category_to_store`.
- `filter_parent_id` (dùng nội bộ) → `c1.parent_id = X`.

### 4.9 Form category

Nạp: `category_description` (keyed by code), `path` (chuỗi `A &gt; B`), `parent_id`, `category_filters` (`group &gt; name`), `stores`, `category_store` (mặc định `[0]`), `image`+`thumb`, `status` (mặc định true), `sort_order` (0), `category_seo_url` — **đặc biệt**: đọc `getSeoUrlsByKeyValue('path', getPath(category_id))` rồi **cắt bỏ mọi thứ trước dấu `/` cuối cùng** để chỉ hiển thị keyword riêng của node, `layouts`, `category_layout`.

---

## 5. Các entity catalog khác

### 5.1 Manufacturer

**Bảng:** `manufacturer` (manufacturer_id, image, status, sort_order), `manufacturer_description` (manufacturer_id, language_id, name varchar(255), meta_title, meta_description, meta_keyword), `manufacturer_to_store`, `manufacturer_to_layout`.

**Validate:**
- `name` **1..64** → `error['name_<lang>']` (message: "Manufacturer Name must be between 1 and 64 characters!")
- `meta_title` 1..255 → `error_meta_title`
- SEO: 1..64, `oc_validate_path`, unique theo store, cho phép trùng nếu `key == 'manufacturer_id'` và `value == manufacturer_id`.

**Persist:** `addManufacturer` ghi: manufacturer → descriptions → stores → SEO → layouts → `cache->delete('manufacturer')`. `editManufacturer` ghi đè tương tự (delete + re-add cho descriptions/stores/SEO/layouts).

**Delete bị chặn:** `getTotalProductsByManufacturerId(id) > 0` → `error = sprintf(error_product, total)` ("Warning: This manufacturer cannot be deleted as it is currently assigned to %s products!").

**Delete thực tế:** xoá manufacturer + descriptions + stores + layouts + SEO. **Không** đụng `product.manufacturer_id` (nhưng đã bị chặn nếu có product).

**Autocomplete:** input `filter_name`; output `[{manufacturer_id, name}]`, sort theo name.

### 5.2 Review

**Bảng:** `review` (review_id, product_id, customer_id, author varchar(64), text text, rating int(1), status tinyint(1), date_added, date_modified).

**Validate:**
- `author` **3..64** → `error.author`
- `product_id` phải truthy → `error.product` ("Product required!")
- `text`: `oc_strlen(text) >= 1` → `error.text`
- `rating`: phải `isset`, `>= 0`, `<= 5` → `error.rating`

**Persist:**
- `addReview`: `INSERT review SET author, product_id, text = strip_tags(text), rating, status, date_added` → `editRating(product_id, getRating(product_id))` → `cache->delete('product')`.
- `editReview`: `UPDATE review SET ..., date_modified = NOW()` → recompute rating.
- `editStatus(review_id, bool)`: **chỉ** `UPDATE review SET status` — **KHÔNG** recompute rating. ⇒ rating có thể lệch sau khi duyệt/từ chối review (bug logic).
- `deleteReview`: đọc review → DELETE → recompute rating cho product → clear cache.
- `deleteReviewsByProductId(product_id)`: `DELETE ... WHERE product_id` + clear cache (không recompute vì product sắp bị xoá).

**Công thức rating:**
```sql
SELECT AVG(rating) AS total FROM oc_review WHERE product_id = ? AND status = '1'
```
Kết quả được **cast `(int)`** ⇒ **cắt phần thập phân** (4.9 → 4). Nếu không có row → 0.

**Trigger tính lại toàn bộ:** `catalog/review.rating` (POST JSON, cần `modify catalog/review`) chỉ **enqueue task** `{code:'review', action:'task/report/rating', args:[]}` — job này chia lô 10 sản phẩm/lần và gọi `task/report/rating.list` để tính lại rating từng sản phẩm.

**Danh sách:** filter `filter_product` (prefix trên `pd.name`), `filter_author` (prefix), `filter_status` (bool), `filter_date_from/to` (DATE so sánh). Sort: `name/author/rating/status/date_added`; mặc định `date_added DESC`. Có `getTotalReviewsAwaitingApproval()` = COUNT `status = 0`.

**Review phía storefront:** chỉ hiển thị khi `review.status = 1` **và** `product.status = 1` **và** `product.date_available <= NOW()`.

### 5.3 Information (trang nội dung)

**Bảng:** `information` (information_id, status, sort_order), `information_description` (information_id, language_id, **title varchar(64)**, description mediumtext, meta_title, meta_description, meta_keyword), `information_to_store`, `information_to_layout`.

**Validate:**
- `title` **1..64** → `error['title_<lang>']`
- `meta_title` 1..255 → `error_meta_title`
- SEO: 1..64, `oc_validate_path`, unique theo store (cho phép trùng khi `key == 'information_id'` và `value == information_id`)

**Persist:** addInformation/editInformation/deleteInformation tương tự manufacturer. `getInformations` **có cache**: `cache->get('information.' . md5($sql))`.

**Delete bị chặn khi:**
| Điều kiện | Error key |
|---|---|
| `config_account_id == information_id` | `error_account` |
| `config_checkout_id == information_id` | `error_checkout` |
| `config_affiliate_id == information_id` | `error_affiliate` |
| `config_return_id == information_id` | `error_return` |
| `getTotalStoresByInformationId(id) > 0` | `error_store` (sprintf với số store) |

### 5.4 Filter (nhóm filter + filter)

**Bảng:** `filter_group` (filter_group_id, sort_order), `filter_group_description` (filter_group_id, language_id, name varchar(64)), `filter` (filter_id, filter_group_id, sort_order), `filter_description` (filter_id, language_id, name varchar(64)).

**Cấu trúc form:** 1 filter_group chứa N filter; mỗi filter có N bản dịch `name`.

**Validate:**
- `filter_group_description[lang].name` **1..64** → `error['name_<lang>']`
- Mỗi filter: `filter_description[lang].name` **1..128** → `error['name_<key>_<lang>']`
  > ⚠ DB là `varchar(64)` nhưng validate tới 128 ⇒ có thể bị truncate/lỗi SQL strict mode.
- Nếu `post.filter` **không tồn tại** → `error.warning = error_filter` ("Filters required!")

**Persist:**
- `addFilterGroup`: INSERT filter_group → descriptions → `foreach data.filter as f: addFilter(group_id, f)` → `cache->delete('filter_group')`
- `addFilter(group_id, data)`: nếu `data.filter_id` truthy → INSERT với id đó (giữ id cũ); ngược lại INSERT mới. Sau đó `addFilterDescription` từng language → `cache->delete('filter')`
- `editFilterGroup`: UPDATE sort_order → delete+add descriptions → `deleteFilters(group_id)` (xoá hết filter + descriptions) → add lại → clear cache

**Delete bị chặn:** với mỗi filter trong group: `getTotalFiltersByFilterId(filter_id) > 0` → `error = sprintf(error_product, total)`.

### 5.5 Attribute (nhóm attribute + attribute)

**Bảng:** `attribute_group`, `attribute_group_description` (name varchar(64)), `attribute` (attribute_id, attribute_group_id, sort_order), `attribute_description` (attribute_id, language_id, name varchar(64)).

**Validate:**
- `attribute_group_description[lang].name` **1..64** → `error['name_<lang>'] = error_attribute_group`
- Mỗi attribute: `attribute_description[lang].name` **1..128** → `error['name_<key>_<lang>'] = error_name`
  > ⚠ Cùng vấn đề DB varchar(64) vs validate 128.
- Không có `post.attribute` → `error.warning = error_attribute` ("Attributes required!")

**Persist:** giống filter (addAttributeGroup / editAttributeGroup / deleteAttributeGroup), `addAttribute` giữ `attribute_id` nếu được truyền.

**Delete bị chặn:** mỗi attribute: `getTotalAttributesByAttributeId(id) > 0` → `error_product`.

### 5.6 Option

**Bảng:** `option` (option_id, **type varchar(32)**, validation varchar(255), sort_order), `option_description` (name varchar(128)), `option_value` (option_value_id, option_id, image, sort_order), `option_value_description` (option_value_id, language_id, option_id, name varchar(128)).

**Các `type` được hỗ trợ** (suy ra từ code + view):

| type | Nhóm UI | Cần `option_value`? | Có `value` (text) trên product_option? |
|---|---|---|---|
| `select` | Choose | **Có** | Không |
| `radio` | Choose | **Có** | Không |
| `checkbox` | Choose | **Có** | Không |
| `image` | Choose | Có (kèm ảnh) | Không |
| `text` | Input | Không | Có |
| `textarea` | Input | Không | Có |
| `file` | File | Không | Có (lưu `upload.code`) |
| `date` | Date | Không | Có (format `Y-m-d`) |
| `time` | Date | Không | Có (format `H:i:s`) |
| `datetime` | Date | Không | Có (format `Y-m-d H:i:s`) |

**Validate:**
1. `option_description[lang].name` **1..128** → `error['name_<lang>']`
2. Nếu `type ∈ {select, radio, checkbox}` và `!isset(post.option_value)` → `error.warning = error_type` ("Warning: Option Values required!")
3. **Không cho xoá option_value đang được dùng:** nếu đang edit (`option_id` tồn tại) và có `option_value`:
   ```
   option_value_data = [các option_value_id được gửi]
   foreach getOptionValuesByOptionId(option_id) as pov:
       if !in_array(pov.option_value_id, option_value_data):
           error.warning = sprintf(error_value, getTotalOptionValuesByOptionValueId(pov.option_value_id))
   ```
4. Mỗi `option_value[i].option_value_description[lang].name` **1..128** → `error['option_value_<i>_<lang>'] = error_option_value`

**Persist:**
- `addOption`: INSERT option (type, validation, sort_order) → descriptions → `foreach option_value as v: addValue(option_id, v)`
- `addValue`: nếu `option_value_id` truthy → INSERT giữ id; ngược lại INSERT mới. `image` được `html_entity_decode` trước khi lưu. → `addValueDescription` từng language.
- `editOption`: UPDATE → delete+add descriptions → `deleteValues(option_id)` → add lại values.
- `deleteOption`: DELETE option + descriptions + values.

**Delete bị chặn:** với mỗi value của option: `getTotalOptionsByOptionId(option_id) > 0` → `error_product`.

**Lưu ý logic:** điều kiện chặn dùng `getValues(option_id)` rồi kiểm tra `option['option_id']` (không phải `option_value_id`) ⇒ kiểm tra lặp lại cùng một option_id N lần. Kết quả cuối vẫn đúng.

### 5.7 Download (file số)

**Bảng:** `download` (download_id, filename varchar(160), mask varchar(128), date_added), `download_description` (name varchar(64)), `download_report` (download_id, store_id, ip, country, date_added).

**Validate (thứ tự, ghi đè lên nhau):**
1. `download_description[lang].name` **3..64** → `error['name_<lang>']`
2. `oc_validate_length(filename, 5, 128)` → `error.filename`
3. **Path traversal check:** `substr(str_replace('\\','/', realpath(DIR_DOWNLOAD . filename)), 0, strlen(DIR_DOWNLOAD)) != DIR_DOWNLOAD` → `error.filename = error_directory`
4. `!is_file(DIR_DOWNLOAD . filename)` → `error.filename = error_exists` ("File does not exist!")
5. `!oc_validate_filename(filename)` → `error.filename = error_filename_character` (regex `/[^a-zA-Z\p{Cyrillic}0-9\.\-\_]+/u`)
6. `oc_validate_length(mask, 5, 128)` → `error.mask`
7. `!oc_validate_filename(mask)` → `error.mask_character`

> Lưu ý: các bước 2-5 **ghi đè cùng key** `error.filename` ⇒ user chỉ thấy lỗi cuối cùng.

**Persist:** addDownload/editDownload/deleteDownload. `deleteDownload` xoá thêm descriptions, `download_report`, và `product_to_download` rows.

**Delete bị chặn:** `getTotalDownloadsByDownloadId(id) > 0` → `error_product`.

**Report:** `getReports(download_id, start, limit)` — hiển thị store name + customer + IP + ngày.

### 5.8 Subscription plan

**Bảng:** `subscription_plan` (subscription_plan_id, **trial_frequency enum**, trial_duration int(10), trial_cycle int(10), trial_status tinyint(4), **frequency enum**, duration int(10), cycle int(10), status tinyint(1), sort_order int(3)), `subscription_plan_description` (name varchar(255)).

**Validate:**
- `subscription_plan_description[lang].name` **3..255** → `error['name_<lang>']`
- Nếu `trial_duration` truthy và `(int)trial_duration < 1` → `error.trial_duration` ("Trial duration must be greater than 0!")

**Persist:** `addSubscriptionPlan` INSERT tất cả field (kể cả `duration` — **không** có trong `$required` của controller ⇒ phải có trong POST, nếu thiếu sẽ warning undefined key) → descriptions.

**Copy:** `copySubscriptionPlan(id)` = `addSubscriptionPlan(getSubscriptionPlan(id) + ['subscription_plan_description' => getDescription(id)])`.

**Delete bị chặn:** `getTotalSubscriptionsBySubscriptionPlanId(id) > 0` → `error_product`.

**`frequency`** là `enum` trong DB; giá trị hợp lệ suy ra từ language key `text_day`, `text_week`, `text_semi_month`, `text_month`, `text_year` (dùng trong `sprintf(text_subscription_duration, ...)`).

### 5.9 Identifier (mã sản phẩm)

**Bảng:** `identifier` (identifier_id, name varchar(64), code varchar(48), validation varchar(255), status tinyint(1)).

> ⚠ **GAP:** không có `admin/controller/catalog/identifier.php` và không có `admin/model/catalog/identifier.php`. Module quản lý identifier nằm ở `localisation/identifier` (menu seed: `identifier → localisation/identifier`). Trong domain này, identifier chỉ được **đọc** bởi `catalog/product` qua `model_localisation_identifier->getIdentifiers()` và `getIdentifier(id)`.

**Vai trò:** mỗi `product_code` row tham chiếu `identifier_id`; `identifier.validation` là **regex** dùng để validate `product_code.value` khi lưu sản phẩm (§3.5 bước 4). `identifier.code` là nhãn hiển thị (vd `sku`, `upc`, `ean`, `jan`, `isbn`, `mpn`).

**Quy tắc rebuild:** identifier là **dynamic** — không hard-code 6 loại mã; admin có thể thêm identifier mới với regex riêng. `product_code.identifier_id` là `varchar(11)` (không phải int) — điểm bất thường cần giữ nguyên hoặc sửa có chủ đích.

---

## 6. Order Management

### 6.1 Bảng

| Bảng | PK | Cột chính |
|---|---|---|
| `order` | order_id | subscription_id, invoice_no int(11), invoice_prefix varchar(26), transaction_id, store_id, store_name, store_url, customer_id, customer_group_id, firstname, lastname, email, telephone, custom_field(text JSON), **payment_<…>** (address_id, firstname, lastname, company, address_1, address_2, city, postcode, country, country_id, zone, zone_id, address_format, custom_field, method(text JSON)), **shipping_<…>** (tương tự + method), comment, total decimal(15,4), order_status_id, language_id, language_code, currency_id, currency_code, currency_value decimal(15,8), ip, forwarded_ip, user_agent, accept_language, date_added, date_modified |
| `order_product` | order_product_id | order_id, product_id, **master_id**, name, model, quantity int(4), price decimal(15,4), total decimal(15,4), tax decimal(15,4) |
| `order_option` | order_option_id | order_id, order_product_id, product_option_id, product_option_value_id, name, value text, type varchar(32) |
| `order_total` | order_total_id | order_id, extension varchar(255), code varchar(32), title, value decimal(15,4), sort_order int(3) |
| `order_history` | order_history_id | order_id, order_status_id, notify tinyint(1), comment text, date_added |
| `order_subscription` | order_subscription_id | order_product_id, order_id, product_id, quantity, subscription_plan_id, trial_price, trial_tax, trial_frequency, trial_cycle, trial_duration, trial_status, price, tax, frequency, cycle, duration |

**Snapshot pattern:** `order_product` lưu `name`, `model`, `price` tại thời điểm mua ⇒ xoá/đổi sản phẩm **không** ảnh hưởng hiển thị đơn cũ.

### 6.2 Danh sách đơn — filter & sort

**Filter:** `filter_order_id` (int), `filter_customer_id`, `filter_customer` (LIKE `%lower%` trên `CONCAT(firstname,' ',lastname)`), `filter_store_id`, `filter_order_status` (CSV nhiều id), `filter_order_status_id` (1 id), `filter_total` (= chính xác, float), `filter_date_from/to` (DATE trên `date_added`), `filter_date_modified_from/to`.

**Quy tắc WHERE mặc định (rất quan trọng):**

```
if filter_order_status (CSV) không rỗng:
      WHERE (order_status_id = id1 OR order_status_id = id2 ...)
elif filter_order_status_id được set và !== '':
      WHERE order_status_id = X
else:
      WHERE order_status_id > '0'      // ẩn đơn "missing" (status 0)
```

**Sort map:** `order_id→o.order_id`, `store→o.store_name`, `customer→customer`, `order_status→order_status`, `total→o.total`, `date_added`, `date_modified`. Mặc định `order_id DESC`.

**Hiển thị:** `order_status` = subquery `order_status.name` theo `config_language_id`; nếu rỗng → `text_missing` ("Missing"). `shipping_method` là JSON decode rồi lấy `.name`.

### 6.3 `info()` — trang chi tiết đơn

Nạp: order, invoice_no/prefix, customer (kèm link sửa), customer group, firstname/lastname/email/telephone, `account_custom_field`, **custom_fields** (từ `model_customer_custom_field->getCustomFields(['filter_status'=>1, sort cf.sort_order ASC])` + values), stores, languages, currencies, **order_products** (kèm options; option type `file` → resolve qua `tool/upload.getUploadByCode` để lấy `filename` + link download; kèm mô tả subscription plan dạng text; `subscription_edit` link nếu đã có subscription; `price`/`total` **cộng tax** nếu `config_tax`), order_totals, addresses của customer, payment/shipping address (12 field mỗi bên), payment/shipping method (name/code/cost/tax_class_id), `extensions` (render `extension/<ext>/api/<code>` cho mọi total extension đang bật), comment (`nl2br`), order_statuses, `order_status_id` (mặc định `config_order_status_id`), `complete_status` = `in_array(order_status_id, config_complete_status)`, `tabs` (payment gateway tab `extension/<ext>/payment/<code>.order` nếu có quyền access + fraud tabs), ip/forwarded_ip/user_agent/accept_language/date_added/date_modified, history (10/trang).

### 6.4 Sửa đơn hàng — quan trọng

> ⚠ **GAP LỚN:** `admin/controller/sale/order.php` **KHÔNG có** method `form`, `save`, `edit`, `addProduct`, `updateProduct`, `removeProduct`, `updateQuantity`, `updatePrice`, `updateAddress`, `addOrderHistory`, `updateShipping`, `updatePayment`. Các method duy nhất: `index, list, getList, info, call, delete, invoice, shipping, history, getHistory, createInvoiceNo, autocomplete`.

**Cơ chế thực tế duy nhất để sửa đơn là `sale/order.call`:**

```
GET/POST sale/order.call?call=<x>&store_id=<id>&language=<code>  (cần modify sale/order)
1. api_info = model_user_api->getApi(config_api_id)   // config_api_id = 1
   nếu không có → json.error = error_api
2. store = model_setting_store->createStoreInstance(store_id, language)
   // tạo Registry mới cho Catalog, autoloader đăng ký Opencart\Catalog,
   // config load default + catalog, config_store_id = store_id,
   // đăng ký toàn bộ action_event, tạo request giả (stdClass)
3. request_data = request.get; unset user_token; store->request->get = request_data
   store->request->get['route'] = 'api/order'
4. store->request->post = request.post
5. store->load->controller('api/order')
6. output = store->response->getOutput()
7. store->cart->clear()
8. store->session->destroy()
9. trả nguyên output (JSON) cho client
```

> ⚠ **BUG/GAP:** route `api/order` **không tồn tại** trong bản alpha này. `catalog/controller/startup/api.php` khai báo `allowed = ['api/order','api/subscription']` và yêu cầu các tham số `route, call, username, store_id, language, currency, time, signature` (HMAC-SHA1) nhưng **không có controller** `catalog/controller/api/order.php`. ⇒ **Chức năng sửa đơn hoàn toàn không hoạt động** trong 5.0.0.0 alpha. Khi rebuild, phải tự đặc tả API này (xem §19).

**`sale/subscription.call`** tương tự nhưng route `api/subscription`, thêm `currency` param, `config_store_id` được set, `session.currency = currency`.

### 6.5 Đổi trạng thái đơn — `addOrderHistory` (logic chuẩn nằm ở storefront model)

Admin **không** có UI đổi trạng thái trong bản này, nhưng logic nghiệp vụ nằm ở `catalog/model/checkout/order.php::addHistory(order_id, order_status_id, comment='', notify=false, override=false)` — **đây là spec chuẩn cần tái hiện**:

```
1. order_info = getOrder(order_id); nếu không có → return 0
2. customer_info = model_account_customer->getCustomer(order_info.customer_id)
   safe = customer_info.safe ? true : false

3. FRAUD CHECK (chỉ khi !safe && !override &&
      order_status_id ∈ (config_processing_status ∪ config_complete_status)):
   foreach extension type 'fraud' đang bật:
       fraud_status_id = model.check(order_info)
       if fraud_status_id: order_status_id = fraud_status_id   // ghi đè trạng thái

4. Nạp order_products, order_subscriptions, order_totals

5. NẾU (old_status ∉ P∪C) VÀ (new_status ∈ P∪C):        // "bắt đầu xử lý"
     a. Coupon/reward CONFIRM:
        foreach order_total:
            model_extension_<ext>_total_<code>->confirm(order_info, order_total)
            nếu trả về fraud_status_id → order_status_id = fraud_status_id
     b. TRỪ KHO:
        UPDATE product SET quantity = quantity - <qty>
            WHERE product_id = op.product_id AND subtract = '1'
        nếu op.master_id: UPDATE product ... WHERE product_id = master_id AND subtract='1'
        foreach order_option của op:
            UPDATE product_option_value SET quantity = quantity - <qty>
                WHERE product_option_value_id = ? AND subtract = '1'

6. NẾU (old_status ∉ C) VÀ (new_status ∈ C):             // "hoàn tất"
     Tạo/cập nhật subscription cho mỗi order_subscription:
       - gộp các subscription cùng subscription_plan_id thành 1 subscription
         (cộng trial_price, trial_tax, price, tax)
       - subscription_data = tổng + order_info + order_subscription
       - nếu chưa có → addSubscription; nếu có → editSubscription
       - addHistory(subscription_id, config_subscription_active_status_id)

7. NẾU (old_status ∈ P∪C) VÀ (new_status ∉ P∪C):         // "huỷ xử lý"
     a. HOÀN KHO: UPDATE product SET quantity = quantity + <qty> (subtract='1')
        + master_id + product_option_value tương tự
     b. Coupon/reward UNCONFIRM: model_extension_..._total_...->unconfirm(order_info)

8. NẾU (old_status ∈ C) VÀ (new_status ∉ C):             // "hết hoàn tất"
     với mỗi order_product: nếu có subscription →
        addHistory(subscription_id, config_subscription_suspended_status_id)

9. editOrderStatusId(order_id, order_status_id)            // UPDATE order.order_status_id
10. INSERT order_history SET order_id, order_status_id, notify, comment, date_added=NOW()
11. cache->delete('product')
12. return order_history_id
```

**Hằng số trạng thái (seed):**
- `config_processing_status` = `["5","1","2","12","3"]` (serialized)
- `config_complete_status` = `["5","3"]`
- `config_order_status_id` = `1`
- `config_subscription_active_status_id` = `2`, `suspended` = `4`, `canceled` = `5`, `expired` = `3`, `failed` = `6`, `denied` = `7`

> **Lưu ý:** `5` và `3` nằm trong **cả** processing **và** complete ⇒ chuyển từ 5→3 **không** kích hoạt trừ kho (vì cả 2 đều ∈ P∪C) nhưng **có** kích hoạt tạo subscription (vì 5∉C, 3∈C). Đây là hành vi gốc, cần giữ hoặc làm rõ.

**Email thông báo:** event `mail.order` (trigger `catalog/model/checkout/order.addHistory/before`) và `mail.order.alert`; `notify` được lưu vào `order_history.notify` để mail controller quyết định gửi.

### 6.6 Xoá đơn

`deleteOrder(order_id)`:
```
deleteProducts(order_id)     → DELETE order_product; deleteOptions → DELETE order_option;
                               deleteSubscription → DELETE order_subscription
deleteTotals(order_id)       → DELETE order_total
deleteHistories(order_id)    → DELETE order_history
DELETE FROM oc_order WHERE order_id = ?
```

**KHÔNG** hoàn kho, **KHÔNG** rollback coupon/reward, **KHÔNG** xoá `customer_transaction` liên quan, **KHÔNG** xoá subscription đã sinh. Đây là hành vi gốc (nguy hiểm) — rebuild nên chặn hoặc bổ sung rollback.

### 6.7 Invoice / Shipping label

**`invoice()`** — render HTML in hoá đơn (không phải PDF):
- Nhận `post.selected[]` (in hàng loạt) **hoặc** `get.order_id`.
- Với mỗi order: lấy setting của store (`model_setting_setting->getSetting('config', order.store_id)`; fallback config toàn cục) → `config_address`, `config_email`, `config_telephone`.
- `invoice_no` hiển thị = `invoice_prefix . invoice_no` nếu có, ngược lại `''`.
- **Format địa chỉ:** nếu `payment_address_format`/`shipping_address_format` rỗng → dùng mặc định:
  `"{firstname} {lastname}\n{company}\n{address_1}\n{address_2}\n{city} {postcode}\n{zone}\n{country}"`
- Thay thế placeholder: `{firstname},{lastname},{company},{address_1},{address_2},{city},{postcode},{zone},{zone_code},{country}`.
- Chuẩn hoá xuống dòng: `preg_replace(['/\\s\\s+/','/\r\r+/','/\n\n+/'], '<br/>', ...)` rồi `str_replace(["\r\n","\r","\n"], '<br/>')`.
- Product rows: options (file → tên file), mô tả subscription (trial + duration/cancel), `price`/`total` cộng tax nếu `config_tax`.
- Totals: `getTotals(order_id)` (ORDER BY sort_order).

**`shipping()`** — phiếu giao hàng:
- Chỉ xử lý order có `shipping_method` truthy.
- Với mỗi product: tính `option_weight` bằng cách cộng/trừ `product_option_value.weight` theo `weight_prefix` (`+`/`-`) — **lưu ý:** `getOptionValue()` trả các cột `option_value_id, name, quantity, subtract, price, points, weight` **không có** `weight_prefix` ⇒ nhánh này thực tế không chạy.
- `weight` hiển thị = `weight->format((product.weight + option_weight) * quantity, product.weight_class_id, decimal_point, thousand_point)`.

### 6.8 Tạo số hoá đơn

`createInvoiceNo(order_id)` (cần `modify sale/order`):
```
order_info = getOrder(order_id)
if !order_info → error = error_order
if order_info.invoice_no → error = error_invoice_no ("Invoice No. has already been created!")
else:
   max = SELECT MAX(invoice_no) FROM oc_order WHERE invoice_prefix = <prefix>
   invoice_no = max ? max + 1 : 1
   UPDATE oc_order SET invoice_no, invoice_prefix WHERE order_id
   return invoice_prefix . invoice_no
```
Số hoá đơn **độc lập theo prefix** ⇒ nhiều chuỗi số song song.

### 6.9 Lịch sử đơn

`getHistories(order_id, start, limit)`:
`SELECT *, (SELECT name FROM order_status WHERE order_status_id = oh.order_status_id AND language_id = <lang>) AS order_status FROM order_history oh WHERE order_id = ? ORDER BY date_added DESC LIMIT start, limit`.
Controller hiển thị 10/trang, `comment` qua `nl2br`.

### 6.10 Autocomplete đơn

`GET sale/order.autocomplete&order_id=<id>` → trả nguyên `getOrder(order_id)` dạng JSON; nếu không tồn tại → `{error: error_order}`.

---

## 7. Returns Management

### 7.1 Bảng

`return` (return_id, order_id, customer_id, firstname varchar(32), lastname varchar(32), email varchar(96), telephone varchar(32), product_id, product varchar(255), model varchar(64), quantity int(4), opened tinyint(1), return_reason_id, return_action_id, return_status_id, comment text, date_ordered date, date_added, date_modified).
`return_history` (return_history_id, return_id, return_status_id, notify, comment, date_added).

### 7.2 Danh sách

Filter: `filter_return_id`, `filter_order_id`, `filter_customer` (prefix trên `CONCAT(firstname,' ',lastname)`), `filter_product`, `filter_model`, `filter_return_status_id`, `filter_date_from/to`.

> ⚠ **Bug SQL:** `filter_product` và `filter_model` sinh ra `LCASE(r.product = '<value>'` — **thiếu dấu đóng ngoặc** ⇒ SQL syntax error khi dùng filter này. `getTotalReturns` thì dùng `= '<value>'` (đúng nhưng exact match, không LIKE).

Sort: `return_id, order_id, customer, product, model, return_status, date_added, date_modified`. Mặc định `return_id DESC`. Hiển thị `return_status` qua subquery theo `config_language_id`.

### 7.3 Use case UC-RET-01: Tạo/sửa return

**Validate (`save`):**

| # | Rule | Error key |
|---|---|---|
| 1 | `modify sale/returns` | `error.warning` |
| 2 | `getOrder(order_id)` phải tồn tại | `error.order` = error_order_id |
| 3 | Nếu `customer_id > 0`: `getCustomer` phải tồn tại | `error.customer` |
| 4 | `firstname` 1..32 | `error.firstname` |
| 5 | `lastname` 1..32 | `error.lastname` |
| 6 | `oc_validate_email(email)` | `error.email` |
| 7 | Nếu `config_telephone_required`: `telephone` 3..32 | `error.telephone` |
| 8 | `getProduct(product_id)` phải tồn tại | `error.product` = error_product |
| 9 | `product` (tên) 1..255 | `error.product` = error_name |
| 10 | `model` 1..64 | `error.model` |
| 11 | `quantity >= 1` | `error.quantity` |
| 12 | `getReturnReason(return_reason_id)` phải tồn tại | `error.reason` |
| 13 | `getReturnAction(return_action_id)` phải tồn tại | `error.action` |
| 14 | Nếu có lỗi → thêm `error.warning` | |

**Persist:**
- Thêm mới: `addReturn(post)` → `addHistory(return_id, return_status_id)` (ghi history đầu tiên, **không** comment/notify). Trả `json.return_id`.
- Sửa: `editReturn(return_id, post)` — **không** ghi history, **không** đổi status.

### 7.4 Use case UC-RET-02: Đổi trạng thái

`addHistory(return_id, return_status_id, comment='', notify=false)`:
```
editReturnStatusId(return_id, status)     // UPDATE return SET return_status_id, date_modified=NOW()
INSERT return_history SET return_id, return_status_id, notify=(int), comment=escape(strip_tags(comment)), date_added=NOW()
```
Controller `addHistory` kiểm tra: `modify sale/returns`, `getReturn(return_id)` tồn tại → nếu không `error = error_return`. **Không** validate `return_status_id` có tồn tại (khác với subscription).

**Email:** event `mail.admin.return` (trigger `admin/model/sale/returns.addHistory/after`) gửi mail nếu `notify`.

### 7.5 Xoá

`deleteReturn(return_id)` = DELETE return + `deleteHistories` (DELETE return_history). **Không** hoàn kho, **không** đụng order.

---

## 8. Subscription Management

### 8.1 Bảng

`subscription` (subscription_id, order_id, store_id, customer_id, payment_address_id, payment_method text JSON, shipping_address_id, shipping_method text JSON, subscription_plan_id, trial_price, trial_tax, trial_frequency, trial_cycle, trial_duration, trial_remaining, trial_status, price, tax, frequency, cycle, duration, remaining, date_next datetime, comment, subscription_status_id, language varchar(5), currency_code varchar(3), currency_value, date_added, date_modified).
`subscription_product` (subscription_product_id, subscription_id, order_id, order_product_id, product_id, name, model, quantity, trial_price, trial_tax, price, tax).
`subscription_option` (subscription_option_id, subscription_id, subscription_product_id, product_option_id, product_option_value_id, name, value, type).
`subscription_history` (subscription_history_id, subscription_id, subscription_status_id, notify, comment, date_added).
`subscription_log` (subscription_log_id, subscription_id, code varchar(128), description text, status tinyint(1), date_added).

### 8.2 Danh sách

Filter: `filter_subscription_id`, `filter_order_id`, `filter_customer` (prefix), `filter_subscription_status_id`, `filter_date_from/to`. Model còn hỗ trợ `filter_order_product_id`, `filter_customer_payment_id`, `filter_customer_id`, `filter_date_next`.

> ⚠ **Bug SQL:** `filter_customer` trong `getSubscriptions` dùng alias `o.firstname` nhưng query chỉ LEFT JOIN `customer c` (alias `c`) ⇒ **Unknown column 'o.firstname'** khi dùng filter này. `getTotalSubscriptions` join `order o` nên chạy được.

Sort: `subscription_id, order_id, reference, customer, subscription_status, date_added`. Mặc định `subscription_id DESC`.

### 8.3 `info()`

Nạp: subscription, order (link), customer (firstname/lastname/group/addresses/link), stores, languages (`subscription.language`), currencies (`subscription.currency`), subscription_plans, **subscription_products** (kèm options; file → upload mask; `trial_price`/`price` **nhân quantity**), `date_next` (`Y-m-d`), `remaining`, payment/shipping address (từ `customer/address` theo `payment_address_id`/`shipping_address_id`), payment/shipping method (name/code/cost/tax_class_id), comment, subscription_statuses, history (10), orders (10/trang, `getOrdersBySubscriptionId`), logs (10/trang), `tabs` (payment gateway `.subscription` nếu có quyền access).

### 8.4 Đổi trạng thái

`addHistory(subscription_id, subscription_status_id, comment='', notify=false)`:
```
INSERT subscription_history SET subscription_id, subscription_status_id, comment=escape(comment), notify=(int), date_added=NOW()
UPDATE subscription SET subscription_status_id = ? WHERE subscription_id = ?
```
> Khác returns: comment **không** bị `strip_tags`; thứ tự là INSERT history **trước** rồi UPDATE status.

Controller `addHistory` validate **chặt hơn** returns:
1. `modify sale/subscription` → `error = error_permission`
2. `getSubscription(id)` tồn tại → `error = error_subscription`
3. `getSubscriptionStatus(status_id)` tồn tại → `error = error_subscription_status`

### 8.5 Huỷ subscription

> ⚠ **GAP:** không có method `cancel`. "Huỷ" = đổi `subscription_status_id` sang `config_subscription_canceled_status_id` (seed = **5**) qua `addHistory`. Không có logic hoàn tiền, không dừng `date_next`.

### 8.6 Billing log

`getLogs(subscription_id, start, limit)` = `SELECT * FROM subscription_log WHERE subscription_id = ? ORDER BY date_added DESC LIMIT ...`. Hiển thị `code`, `description`, `status`, `date_added` (10/trang). Log được ghi bởi cron/payment extension, **không** bởi admin.

### 8.7 Xoá

`deleteSubscription(subscription_id)`:
```
DELETE subscription
deleteProducts  → DELETE subscription_product
deleteHistories → DELETE subscription_history
deleteLogs     → DELETE subscription_log
```
> ⚠ **Không** xoá `subscription_option` (bảng bị bỏ sót) ⇒ **orphan rows**. `deleteOptions` tồn tại trong model nhưng **không được gọi**.

---
## 9. Customer Management

### 9.1 Bảng

| Bảng | PK | Cột |
|---|---|---|
| `customer` | customer_id | customer_group_id, store_id, language_id, firstname varchar(32), lastname varchar(32), **email varchar(96)**, telephone varchar(32), password varchar(255), custom_field text JSON, newsletter tinyint(1), ip varchar(40), status tinyint(1), **safe tinyint(1)**, **commenter tinyint(1)**, token text, code varchar(40), date_added |
| `address` | address_id | customer_id, firstname, lastname, company varchar(60), address_1 varchar(128), address_2 varchar(128), city varchar(128), postcode varchar(10), country_id, zone_id, custom_field text JSON, **default tinyint(1)** |
| `customer_history` | customer_history_id | customer_id, comment text, date_added |
| `customer_transaction` | customer_transaction_id | customer_id, order_id, description text, amount decimal(15,4), date_added |
| `customer_ip` | customer_ip_id | customer_id, store_id, ip, country varchar(2), date_added |
| `customer_authorize` | customer_authorize_id | customer_id, token varchar(96), total int(1), ip, user_agent, status, date_added, date_expire |
| `customer_login` | customer_login_id | email, ip, total int(4), date_added, date_modified |
| `customer_token` | customer_token_id | customer_id, code text, type varchar(10), date_added |
| `customer_approval` | customer_approval_id | customer_id, **type varchar(9)**, date_added |
| `customer_wishlist` | | customer_id, product_id, store_id, date_added |
| `customer_activity` | | customer_id, key, data, ip, date_added |

**`customer.email` KHÔNG có unique index trong schema** — uniqueness chỉ được đảm bảo ở tầng ứng dụng (`getCustomerByEmail`). Đây là điểm rủi ro race condition.

### 9.2 Danh sách khách hàng

Filter: `filter_name` (LIKE `%lower%` trên `CONCAT(firstname,' ',lastname)`), `filter_email` (prefix `lower%`), `filter_customer_group_id`, `filter_status` (bool), `filter_ip` (subquery `customer_id IN (SELECT customer_id FROM customer_ip WHERE ip = ?)`), `filter_date_from/to` (DATE trên `date_added`). Model còn hỗ trợ `filter_newsletter`.

Sort: `name, email, customer_group, status, ip, date_added`. Mặc định `name ASC`.

**Cột đặc biệt:**
- `unlock` link chỉ hiện khi `getTotalLoginAttempts(email).total >= config_login_attempts` (mặc định **5**).
- `store` = mảng link "login as customer" cho từng store: `customer/customer.login&customer_id=X&store_id=Y`.

### 9.3 Use case UC-CUST-01: Tạo / sửa khách hàng

**Input `$required`:**
```
customer_id=0, store_id=0, language_id=0, customer_group_id=0,
firstname='', lastname='', email='', telephone='', custom_field=[],
newsletter=0, password='', status=0, safe=0, commenter=0
```

**Validate (thứ tự):**

| # | Rule | Error key | Message |
|---|---|---|---|
| 1 | `modify customer/customer` | `error.warning` | error_permission |
| 2 | `firstname` 1..32 | `error.firstname` | "First Name must be between 1 and 32 characters!" |
| 3 | `lastname` 1..32 | `error.lastname` | |
| 4 | `oc_validate_email(email)` | `error.email` | |
| 5 | Email chưa tồn tại (xem dưới) | `error.warning` | "E-Mail Address is already registered!" |
| 6 | Nếu `config_telephone_required`: `telephone` 3..32 | `error.telephone` | |
| 7 | Custom fields `account` (xem §9.4) | `error.custom_field_<id>` | |
| 8 | Password (nếu có hoặc thêm mới) | `error.password`, `error.confirm` | |
| 9 | Nếu có lỗi → thêm `error.warning` | | |

**Kiểm tra email trùng (logic gốc, có bug):**
```php
$customer_info = getCustomerByEmail(post.email);
if ($customer_info && (!$post_info['customer_id'] && ($post_info['customer_id'] != $customer_info['customer_id']))) {
    error.warning = error_exists;
}
```
> ⚠ Điều kiện là `!customer_id && (customer_id != existing_id)` — vế phải **luôn đúng** khi `customer_id = 0`. Nhưng khi **sửa** (`customer_id > 0`), vế trái `!customer_id` = false ⇒ **không bao giờ báo trùng email khi edit**. Đúng phải là `OR` thay vì `AND`. Rebuild cần sửa: báo lỗi khi `existing.customer_id != post.customer_id`.

**Password validation (chỉ chạy khi `post.password` truthy HOẶC `!isset(post.customer_id)`):**
```
password = html_entity_decode(post.password, ENT_QUOTES, 'UTF-8')
if !oc_validate_length(password, config_password_length, 40)          // config_password_length = 6
     error.password = sprintf(error_password_length, config_password_length)
required = []
if config_password_uppercase && !preg_match('/[A-Z]/', password): required[] = error_password_uppercase
if config_password_lowercase && !preg_match('/[a-z]/', password): required[] = error_password_lowercase
if config_password_number    && !preg_match('/[0-9]/', password): required[] = error_password_number
if config_password_symbol    && !preg_match('/[^a-zA-Z0-9]/', password): required[] = error_password_symbol
if required: error.password = sprintf(error_password, implode(', ', required), config_password_length)
if post.password != post.confirm: error.confirm = error_confirm
```
> **Lưu ý:** `config_password_*` seed = `'6'` (truthy) ⇒ **mặc định bắt buộc đủ 4 loại ký tự**. Đây là điểm khác biệt lớn so với OpenCart 3.x.

**Persist:**
- Thêm mới: `addCustomer(post)` → trả `json.customer_id`.
- Sửa: `editCustomer(customer_id, post)`.

**`addCustomer($data)`:**
```sql
INSERT oc_customer SET store_id, language_id, customer_group_id,
  firstname, lastname, email = lower(email), telephone,
  custom_field = json_encode(custom_field ?? []),
  newsletter = (bool), password = password_hash(html_entity_decode(password), PASSWORD_DEFAULT),
  status = (bool), safe = (bool), commenter = (bool), date_added = NOW()
```
**`editCustomer($customer_id, $data)`:** UPDATE tất cả **trừ password**; nếu `data.password` truthy → UPDATE riêng password (hash bcrypt). Không cập nhật `date_modified` (không có cột này).

### 9.4 Custom fields — trạng thái thực tế

> ⚠ **GAP LỚN:** `admin/controller/customer/custom_field.php` và `admin/model/customer/custom_field.php` **KHÔNG TỒN TẠI**. Không có bảng `custom_field` / `custom_field_description` / `custom_field_customer_group` / `custom_field_value` trong schema (đã kiểm tra 159 bảng).

**Hệ quả:**
- Mọi lời gọi `$this->model_customer_custom_field->…` trong `customer/customer.php`, `customer/address.php`, `sale/order.php` sẽ **fatal error** (`Cannot access property on null`) khi chạy tới nhánh đó.
- `customer.custom_field` và `address.custom_field` vẫn tồn tại dạng **JSON text** — dữ liệu được lưu/đọc nhưng **không có UI định nghĩa field**.
- Event handler `admin/controller/event/custom_field.php` có tồn tại và tham chiếu `model_customer_custom_field` (addCustomField / editCustomField / deleteCustomField + `getCustomerGroups`) ⇒ **hợp đồng model được suy ra** (xem §11).

### 9.5 Address book (sổ địa chỉ)

**Route:** `customer/address` (trả fragment `getAddress`), `.form`, `.save`, `.delete`, `.address`.

**Validate `save` (cần `modify customer/customer`):**

| # | Rule | Error key |
|---|---|---|
| 1 | `getCustomer(customer_id)` tồn tại | `error.warning` = error_customer |
| 2 | `firstname` 1..32 | `error.address_firstname` |
| 3 | `lastname` 1..32 | `error.address_lastname` |
| 4 | `address_1` **3..128** | `error.address_address_1` |
| 5 | `city` **2..128** | `error.address_city` |
| 6 | Nếu `country.postcode_required`: `postcode` 2..10 | `error.address_postcode` |
| 7 | `getCountry(country_id)` phải tồn tại | `error.address_country` |
| 8 | Nếu `getTotalZonesByCountryId(country_id) > 0` và `!zone_id` | `error.address_zone` |
| 9 | Custom fields `address` | `error.address_custom_field_<id>` |

**Persist:**
- `addAddress(customer_id, data)`: INSERT address; nếu `default` truthy → `UPDATE address SET default = 0 WHERE customer_id = ? AND address_id != <new>`.
- `editAddress(customer_id, address_id, data)`: UPDATE theo `address_id` (**không** kiểm tra address thuộc customer!); nếu `default` → reset các address khác.
- `deleteAddresses(customer_id, address_id = 0)`: nếu `address_id = 0` → xoá **tất cả** address của customer.
- `getAddress(address_id)`: trả kèm `zone`, `zone_code`, `country`, `iso_code_2`, `iso_code_3`, `address_format`, `custom_field` (decoded).

### 9.6 Các tab phụ của form customer

| Tab | Route | Nội dung |
|---|---|---|
| History | `customer/customer.history` / `.addHistory` | `customer_history` (10/trang, `comment` qua `nl2br`); `addHistory` **strip_tags** comment |
| Transaction | `customer/customer.transaction` / `.addTransaction` | `customer_transaction` (10/trang) + `balance = SUM(amount)`; `addTransaction(customer_id, description, amount)` — **không validate** amount, không kiểm tra số dư |
| IP | `customer/customer.ip` | `customer_ip` (10/trang) + `account` = `getTotalCustomersByIp(ip)` + `store` name + link `filter_ip` |
| Authorize | `customer/customer.authorize` / `.deleteAuthorize` | `customer_authorize` (10/trang), `date_expire` định dạng ngày; xoá theo `customer_authorize_id` |
| Payment | `customer/customer.payment` / `.deletePayment` | Danh sách subscription của customer (`getSubscriptions(['filter_customer_id'=>id])`), hiển thị `image` (`DIR_IMAGE.'payment/'.image`), `date_expire`; xoá = `deleteSubscriptionByCustomerPaymentId` |

### 9.7 Đăng nhập thay khách hàng (Login as Customer)

`customer/customer.login&customer_id=X&store_id=Y`:
1. Cần `modify customer/customer` → nếu không trả `Action('error/permission')`.
2. Nếu `store_id > 0`: `getStore(store_id)` phải tồn tại → nếu không `Action('error/not_found')`.
3. `getCustomer(customer_id)` phải tồn tại → nếu không `Action('error/not_found')`.
4. `token = oc_token(32)`; `addToken(customer_id, 'login', token)` (xoá token cũ **cùng type** trước).
5. Redirect:
   - `store_id > 0` → `store_info.url . 'index.php?route=account/login.token&email=<urlencode(email)>&code=<token>'`
   - `store_id = 0` → `HTTP_CATALOG . 'index.php?route=account/login.token&email=…&code=…'`

> Đây là **impersonation** — admin đăng nhập vào storefront với tư cách khách. Token dùng 1 lần (storefront xoá sau khi dùng).

### 9.8 Mở khoá đăng nhập khách hàng

`customer/customer.unlock&email=<email>` (POST JSON, cần `modify customer/customer`):
- Nếu `email` rỗng → `error = error_email`.
- `deleteLoginAttempts(email)` = `DELETE FROM customer_login WHERE email = lower(email)`.

**Cơ chế lockout phía storefront (để hiểu ngữ cảnh):** `customer_login` lưu `total` theo email; khi `total >= config_login_attempts` (5) khách bị chặn đăng nhập cho tới khi admin unlock hoặc hết hạn.

### 9.9 Xoá khách hàng

`deleteCustomer(customer_id)` — cascade:
```
DELETE customer
deleteActivities   → customer_activity
deleteAddresses    → address (tất cả)
deleteAuthorizes   → customer_authorize
deleteHistories    → customer_history
deleteTransactions → customer_transaction
deleteWishlists    → customer_wishlist
deleteIps          → customer_ip
deleteTokens       → customer_token
model_customer_customer_approval->deleteApprovalsByCustomerId → customer_approval
```
> **KHÔNG** xoá: `order` (đơn cũ giữ `customer_id` trỏ tới khách đã xoá), `review`, `subscription`, `return`, `coupon_history`, `gdpr`, `customer_login` (theo email). Đây là hành vi gốc.

### 9.10 Customer approval

**Route:** `customer/customer_approval` (list), `.approve`, `.deny`.

**Bảng `customer_approval`:** `(customer_id, type varchar(9))` với `type ∈ {'customer','affiliate'}`.

**Model API:**
- `getCustomerApprovals($data)` — filter `filter_customer`, `filter_email`, `filter_customer_group_id`, `filter_type`, `filter_date_from/to`.
- `getCustomerApproval(id)`, `getTotalCustomerApprovals($data)`.
- `approveCustomer(customer_id)` / `denyCustomer(customer_id)` / `approveAffiliate` / `denyAffiliate` — xoá row approval tương ứng và (cho customer) set `customer.status`.

**Trigger:** khi `customer_group.approval = 1`, đăng ký từ storefront sẽ tạo row `customer_approval` thay vì bật `status`.

**Email:** event `mail.admin.customer.approve` (trigger `admin/model/customer/customer_approval.approveCustomer/after`) và `mail.admin.customer.deny`.

### 9.11 GDPR

**Bảng `gdpr`:** gdpr_id, store_id, language_id, code varchar(40), email varchar(96), **action varchar(6)** (`export`|`remove`), status tinyint(1), date_added.

**State machine (từ comment trong controller):**

```
EXPORT:   unverified=0 → pending=1 → complete=3
REMOVE:   unverified=0 → pending=1 → processing=2 → delete=3
DENY:     unverified=0 → pending=1 → processing=2 → denied=-1
```

**Hành vi admin:**
- `approve`: nếu `action == 'export'` → `editStatus(id, 3)`; ngược lại (`remove`) → `editStatus(id, 2)` (processing, để shop kịp xử lý đơn/hoàn tiền).
- `deny`: `editStatus(id, -1)`.
- `delete`: xoá row gdpr.
- Danh sách: filter `filter_email` (prefix), `filter_action`, `filter_status`, `filter_date_from/to`; ORDER BY `date_added DESC`; 10/trang. Có link tới customer nếu email khớp.

**`getExpires()`** (dùng bởi cron): `SELECT * FROM gdpr WHERE status = '2' AND DATE(date_added) <= DATE(NOW() + config_gdpr_limit days) ORDER BY date_added DESC`. `config_gdpr_limit` = **180** ngày.

**Email:** `mail.admin.gdpr` (trigger `admin/model/customer/gdpr.editStatus/after`) gửi mail approve/deny cho khách.

---

## 10. Customer Groups

### 10.1 Bảng

`customer_group` (customer_group_id, **approval int(1)**, sort_order int(3)) — **KHÔNG có `tax_class_id`** trong 5.0.0.0 (khác OpenCart 3.x). Thuế suất theo nhóm KH được xử lý qua `tax_rate_to_customer_group`.
`customer_group_description` (customer_group_id, language_id, **name varchar(32)**, description text).

### 10.2 Validate

| # | Rule | Error key | Message |
|---|---|---|---|
| 1 | `modify customer/customer_group` | `error.warning` | |
| 2 | `customer_group_description[lang].name` **3..32** | `error['name_<lang>']` | "Customer Group Name must be between 3 and 32 characters!" |

**Không** validate `sort_order`, **không** validate `approval`.

### 10.3 Persist

- `addCustomerGroup`: INSERT customer_group (approval=(bool), sort_order) → descriptions.
- `editCustomerGroup`: UPDATE → `deleteDescriptions` → add lại.
- `deleteCustomerGroup`: DELETE group → descriptions → `model_catalog_product->deleteDiscountsByCustomerGroupId(id)` (xoá **mọi** product_discount của nhóm!) → `model_localisation_tax_rate->deleteCustomerGroupsByCustomerGroupId(id)`.

### 10.4 Delete — 3 điều kiện chặn

```php
foreach selected as customer_group_id:
    if config_customer_group_id == customer_group_id:
         error = error_default
    store_total = getTotalStoresByCustomerGroupId(id)
    if store_total: error = sprintf(error_store, store_total)
    customer_total = getTotalCustomersByCustomerGroupId(id)
    if customer_total: error = sprintf(error_customer, customer_total)
```

> ⚠ **Bug:** các điều kiện này nằm **ngoài** `if (!$json)` ⇒ vẫn chạy dù không có quyền; và chỉ giữ **lỗi cuối cùng** (ghi đè). Nếu nhiều group được chọn, chỉ lỗi của group cuối được báo.

### 10.5 Danh sách

Chỉ phân trang, không filter. Hiển thị `customer_group_id` mặc định (`config_customer_group_id`) để đánh dấu "Default". Sort: `name`, `sort_order`; mặc định `name ASC`.

---

## 11. Custom Fields — đặc tả suy luận (do module bị thiếu)

> ⚠ Toàn bộ section này là **suy luận từ**: (a) các lời gọi `model_customer_custom_field->*` trong code hiện có, (b) `admin/controller/event/custom_field.php`, (c) cột `custom_field` JSON trong `customer`/`address`/`order`. **Không có code gốc để đối chiếu.**

### 11.1 Hợp đồng model bắt buộc

| Method | Chữ ký suy ra | Dùng bởi |
|---|---|---|
| `getCustomFields(array $data)` | filter: `filter_location` (`account`|`address`), `filter_customer_group_id`, `filter_status`, `sort`, `order` | customer form/save, address save, order info |
| `getValues(int $custom_field_id)` | trả mảng value cho select/radio/checkbox | customer form, order info |
| `getCustomerGroups(int $custom_field_id)` | trả `[{customer_group_id}]` | event custom_field edit/delete |
| `addCustomField(array $data)` | — | (UI bị thiếu) |
| `editCustomField(int $id, array $data)` | — | (UI bị thiếu) |
| `deleteCustomField(int $id)` | — | (UI bị thiếu) |

### 11.2 Cấu trúc field (suy ra)

```
custom_field_id, type, location ('account'|'address'), required (bool),
status (bool), sort_order, validation (regex string),
name (đa ngôn ngữ), value (đa ngôn ngữ, cho select/radio/checkbox),
custom_field_customer_group[] (danh sách customer_group_id áp dụng)
```

**`type` khả dĩ** (từ cách validate trong customer/address): `text`, `textarea`, `select`, `radio`, `checkbox`, `file`, `date`, `time`, `datetime`.

### 11.3 Quy tắc validate (đã có trong code gọi)

```php
foreach custom_fields (filter theo location + customer_group_id + status=1) as cf:
    if cf.required && empty(post.custom_field[cf.custom_field_id]):
         error['custom_field_' . cf.custom_field_id] = sprintf(error_custom_field, cf.name)
    elseif cf.type == 'text' && !empty(cf.validation)
           && !oc_validate_regex(post.custom_field[cf.custom_field_id], cf.validation):
         error['custom_field_' . cf.custom_field_id] = sprintf(error_regex, cf.name)
```

**Lưu ý:**
- Regex validation **chỉ áp dụng cho `type == 'text'`**.
- `required` kiểm tra bằng `empty()` ⇒ giá trị `'0'` bị coi là rỗng (bug tiềm ẩn).
- Field được lọc theo **customer group của khách** ⇒ mỗi nhóm KH có bộ field riêng.
- Giá trị lưu vào `customer.custom_field` / `address.custom_field` dạng `{custom_field_id: value}` JSON.

### 11.4 Side effect khi thay đổi custom field

`admin/controller/event/custom_field.php` enqueue task SSR cho **mỗi cặp (store_id, customer_group_id)** bị ảnh hưởng:
```
task_data = { code: 'customer_group.info.<store>.<group>',
              action: 'task/catalog/customer_group.info',
              args: { customer_group_id, store_id } }
```
- `addCustomField`: chỉ dùng `args[1]['custom_field_customer_group']`.
- `editCustomField`: hợp của (group cũ từ `getCustomerGroups`) ∪ (group mới từ POST).
- `deleteCustomField`: chỉ group cũ.

---

## 12. Marketing

### 12.1 Coupon

**Bảng `coupon`:** coupon_id, name varchar(128), **code varchar(20)**, **type char(1)**, discount decimal(15,4), logged tinyint(1), shipping tinyint(1), total decimal(15,4), date_start date, date_end date, uses_total int(11), uses_customer int(11), status tinyint(1), date_added.
`coupon_product` (coupon_product_id, coupon_id, product_id), `coupon_category` (coupon_id, category_id), `coupon_history` (coupon_history_id, coupon_id, order_id, customer_id, amount decimal(15,4), date_added).

**`type`:**
| Giá trị | Ý nghĩa | Công thức |
|---|---|---|
| `F` | Fixed amount | giảm `discount` (tiền tuyệt đối) |
| `P` | Percentage | giảm `discount`% trên subtotal |

**Validate:**

| # | Rule | Error key | Message |
|---|---|---|---|
| 1 | `modify marketing/coupon` | `error.warning` | |
| 2 | `name` **3..128** | `error.name` | "Coupon Name must be between 3 and 128 characters!" |
| 3 | `code` **3..20** | `error.code` | "Code must be between 3 and 20 characters!" |
| 4 | `code` chưa tồn tại (hoặc thuộc chính coupon này) | `error.code` | "Warning: Coupon code is already in use!" |

**Kiểm tra trùng code:**
```php
coupon_info = getCouponByCode(post.code)          // SELECT ... WHERE code = '<escape(code)>'  (case-sensitive theo collation)
if coupon_info && (!post.coupon_id || coupon_info.coupon_id != (int)post.coupon_id):
     error.code = error_exists
```
> Khác customer: điều kiện này **đúng** (dùng `||`).

**Không validate:** `discount` (âm/0 được chấp nhận), `total` (ngưỡng đơn tối thiểu), `date_start <= date_end`, `uses_total`/`uses_customer` ≥ 0, `type ∈ {F,P}`.

**Persist:**
- `addCoupon`: INSERT coupon (name, code, discount, type, total, logged=(bool), shipping=(bool), date_start, date_end, uses_total, uses_customer, status=(bool), date_added=NOW()) → `coupon_product[]` → `coupon_category[]`.
- `editCoupon`: UPDATE (không cập nhật `date_added`) → `deleteProducts` → add lại → `deleteCategories` → add lại.
- `editStatus(coupon_id, bool)`.
- `deleteCoupon`: DELETE coupon → deleteProducts → deleteCategories → deleteHistories.

**Giá trị mặc định trên form thêm mới:** `date_start = today`, `date_end = today + 1 month`, `uses_total = 1`, `uses_customer = 1`, `status = true`.

**History:** `getHistories(coupon_id, start, limit)` join `customer` để lấy tên; ORDER BY `date_added ASC` (cũ nhất trước). Hiển thị `order_id`, `customer`, `amount`, `date_added`.

> ⚠ **BUG GỐC:** `marketing/coupon.disable` gọi `$this->model_marketing_affiliate->editStatus(...)` — model **không tồn tại** trong admin ⇒ **fatal error**. Chức năng "Disable" coupon không hoạt động. Rebuild phải gọi `model_marketing_coupon->editStatus`.

**Cách coupon được áp dụng (storefront, để hiểu ngữ nghĩa):** coupon là một `order_total` extension; khi confirm đơn (`addHistory` bước 5a) nó gọi `confirm(order_info, order_total)` để trừ lượt dùng và ghi `coupon_history`; khi unconfirm (bước 7b) hoàn lại.

### 12.2 Marketing tracking

> ⚠ **GAP:** `admin/controller/marketing/marketing.php` và `admin/model/marketing/marketing.php` **KHÔNG TỒN TẠI**. Menu seed vẫn có `(38, 'marketing_2', 'link', 'marketing/marketing', 'marketing', 2)` ⇒ **link chết**.

Không có bảng tracking trong schema (không có `marketing`, `marketing_click`, `marketing_order`). ⇒ Tính năng "Marketing Tracking" (code/clicks/orders/revenue) **chưa được implement** trong 5.0.0.0 alpha. Xem §19 để biết đề xuất đặc tả.

### 12.3 Contact / Newsletter

**Route:** `marketing/contact` (form), `.send` (POST JSON, cần `modify marketing/contact`).

**Input:**
```
store_id=0, to='', subject='', message='',
customer=[], customer_group_id=0, affiliate=[], product=[]
```

**Validate:**
| Rule | Error key |
|---|---|
| `subject` rỗng | `error.subject` = "E-Mail Subject required!" |
| `message` rỗng | `error.message` = "E-Mail Message required!" |
| Không có email nào | `error.warning` = "No E-Mail recipients!" |

**`to` — các chế độ:**

| `to` | Nguồn email | Total |
|---|---|---|
| `newsletter` | `getCustomers(['filter_newsletter'=>1])` | `getTotalCustomers` cùng filter |
| `customer_all` | `getCustomers()` | `getTotalCustomers()` |
| `customer_group` | `getCustomers(['filter_customer_group_id'=>X])` | tương ứng |
| `customer` | `post.customer[]` (mảng customer_id) → `getCustomer(id).email` | `count(post.customer)` |
| `affiliate_all` | `model_marketing_affiliate->getAffiliates()` | `getTotalAffiliates()` |
| `affiliate` | `post.affiliate[]` | `count(post.affiliate)` |
| `product` | `model_sale_order->getEmailsByProductsOrdered(post.product, start, limit)` | `getTotalEmailsByProductsOrdered(post.product)` |

**Batch gửi:** `limit = 200` email/request. `page` param điều khiển lô:
```
start = (page-1) * 200
end   = start > (email_total - 200) ? email_total : start + 200
if end < email_total:
     json.text = sprintf(text_sent, start ?: 1, end, email_total)
     json.next = url(marketing/contact.send&page=<page+1>)
else:
     json.success = text_success ; json.next = ''
```

**Nội dung email:** HTML wrapper:
```html
<html dir="ltr" lang="<language code>">
  <head><title><subject></title><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"></head>
  <body><html_entity_decode(message, ENT_QUOTES, 'UTF-8')></body>
</html>
```

**Gửi thực tế:** enqueue task (không gửi同步):
```
task_data = { code: 'mail_affiliate', action: 'task/system/mail',
              args: { to: trim(email), from: store_email,
                      sender: html_entity_decode(store_name),
                      subject: html_entity_decode(subject),
                      content: message } }
```
Chỉ email `filter_var($email, FILTER_VALIDATE_EMAIL)` hợp lệ mới được enqueue.

**Store email:** `getSetting('config', store_id)['config_email']` hoặc fallback `config_email` toàn cục.

---

## 13. Dashboard

### 13.1 `common/dashboard`

```
extensions = model_setting_extension->getExtensionsByType('dashboard')
foreach extension:
    if config->get('dashboard_<code>_status')
       && user->hasPermission('access', 'extension/<ext>/dashboard/<code>'):
         output = load->controller('extension/<ext>/dashboard/<code>.dashboard')
         if output không phải Exception:
             dashboards[] = { code, width: config dashboard_<code>_width,
                              sort_order: config dashboard_<code>_sort_order, output }

array_multisort(sort_order ASC, dashboards)

// chia thành các "row" sao cho tổng width mỗi row >= 12
width = 0; column = []; rows = []
foreach dashboards as d:
    column[] = d; width += d.width
    if width >= 12: rows[] = column; width = 0; column = []
if column: rows[] = column
```

Ngoài ra: `developer_status` = `hasPermission('access','common/developer')`; `security` = output của `common/security` (cảnh báo install/storage/admin chưa dọn).

### 13.2 Các widget mặc định (`extension/opencart/admin/controller/dashboard/*`)

| Widget | Query chính | Nội dung |
|---|---|---|
| `order` | `getTotalOrders(['filter_date_added' => today-1])` vs `today-2`; `getTotalOrders()` | Tổng đơn + % thay đổi so với hôm qua. **Lưu ý:** `getTotalOrders` **không** hỗ trợ `filter_date_added` ⇒ `$today`/`$yesterday` thực chất trả cùng một số (tổng tất cả đơn `status>0`) ⇒ `percentage = 0` luôn. Format số: `>1e12 → T`, `>1e9 → B`, `>1e6 → M`, `>1000 → K` |
| `sale` | `model_extension_opencart_report_sale->getTotalSales([...])` | Tổng doanh thu + % |
| `customer` | `getTotalCustomers(['filter_date_added'=>...])`, `getTotalCustomers()` | Tổng KH + % (cùng bug `filter_date_added` không được hỗ trợ) |
| `online` | `model_report_online->getTotalOnline()` | Số khách đang online |
| `recent` | `getOrders(['start'=>0,'limit'=>5, 'sort'=>'o.date_added','order'=>'DESC'])` | 5 đơn gần nhất |
| `activity` | `customer_activity` gần nhất | Hoạt động gần đây |
| `chart` | `report_sale->getTotalOrdersByDay/Week/Month/Year`, `report_customer->getTotalCustomersByDay/...` | Chart line/bar |
| `map` | `model_extension_opencart_dashboard_map->getTotalOrdersByCountry()` | Bản đồ đơn theo nước |

### 13.3 `common/column_left` — menu + thống kê

- Menu lấy từ **bảng `oc_menu`** qua `model_tool_menu->getMenus()` (không hard-code). Cấu trúc row: `(menu_id, code, type ('link'|'dropdown'), route, parent, sort_order)`.
- Build cây bằng reference/stack; chỉ render các nhánh gốc thuộc `paths` = `catalog, cms, extension, design, sale, customer, marketing, system, report`.
- Mục `dashboard` được thêm thủ công ở đầu.
- **Anti-Fraud submenu:** liệt kê các fraud extension đang bật (`fraud_<code>_status`), label lấy từ language key `<code>_heading_title`.
- **Thống kê đơn (progress bar):**
  ```
  order_total      = model_sale_order->getTotalOrders()
  complete_total   = model_report_statistics->getValue('order_complete')
  processing_total = model_report_statistics->getValue('order_processing')
  other_total      = model_report_statistics->getValue('order_other')
  complete_status   = order_total ? round(complete_total   / order_total * 100) : 0
  processing_status = order_total ? round(processing_total / order_total * 100) : 0
  other_status      = order_total ? round(other_total      / order_total * 100) : 0
  ```
  `oc_statistics` là bảng cache số liệu được cron/event cập nhật.
- Nếu không có `user_token` khớp → `statistics_status = false` và menu **không render**.

### 13.4 `common/header` / `common/footer`

**Header:** `logged` = (user_token GET == session user_token). Khi đã đăng nhập: language selector, **notifications** (5 gần nhất từ `model_tool_notification->getNotifications(['start'=>0,'limit'=>5])` + `getTotalNotifications(['filter_status'=>0])`), profile link, user firstname/lastname, avatar (`resize(image,45,45)`, fallback `profile.png`), **danh sách store** (`[{store_id:0, name:config_name}] + getStores()`), logout link.

**Footer:** `text_version` chỉ hiện khi đã đăng nhập + token khớp; render `document->getScripts()`.

---

## 14. Bảng validation tổng hợp (chính xác)

### 14.1 Hàm validate toàn cục (`system/helper/general.php`)

| Hàm | Định nghĩa | Ghi chú |
|---|---|---|
| `oc_token(int $length = 32)` | `substr(bin2hex(random_bytes($length)), 0, $length)` | **hex**, độ dài ký tự = `$length`. `oc_token(6)` = 6 hex chars |
| `oc_validate_length($s, $min, $max)` | `oc_strlen(trim($s)) >= $min && <= $max` | **trim trước khi đo** |
| `oc_validate_email($email)` | `strlen <= 96` && có `@` && `idn_to_ascii(domain)` (nếu có) && `filter_var(FILTER_VALIDATE_EMAIL)` | |
| `oc_validate_regex($s, $pattern)` | `filter_var($s, FILTER_VALIDATE_REGEXP, ['options'=>['regexp'=>html_entity_decode($pattern)]])` | Pattern lưu dạng HTML-encoded |
| `oc_validate_filename($f)` | `!preg_match('/[^a-zA-Z\p{Cyrillic}0-9\.\-\_]+/u', $f)` | Cho phép chữ, số, `.`, `-`, `_`, Cyrillic |
| `oc_validate_path($k)` | `!preg_match('/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u', $k)` | Cho phép **`/`** (SEO path nhiều cấp) |
| `oc_validate_ip($ip)` | `filter_var($ip, FILTER_VALIDATE_IP)` | |
| `oc_validate_url($url)` | `filter_var($url, FILTER_VALIDATE_URL)` | |
| `oc_get_ip()` | đọc lần lượt `HTTP_CF_CONNECTING_IP, HTTP_X_FORWARDED_FOR, HTTP_X_REAL_IP, HTTP_X_CLIENT_IP, HTTP_CLIENT_IP, HTTP_X_CLUSTER_CLIENT_IP`, lấy phần trước dấu `,` đầu tiên | |

### 14.2 Bảng rule theo entity

| Entity | Field | Rule | Error key | Message |
|---|---|---|---|---|
| Product | `product_description[].name` | 1..255 | `name_<lang>` | Product Name must be greater than 1 and less than 255 characters! |
| Product | `product_description[].meta_title` | 1..255 | `meta_title_<lang>` | Meta Title must be greater than 1 and less than 255 characters! |
| Product | `model` | 1..64 | `model` | Product Model must be greater than 1 and less than 64 characters! |
| Product | `product_code[].value` | regex của identifier | `code_<i>` | `%s is not a valid input!` |
| Product | `variant[po_id]` (khi override + required) | not empty | `option_<po_id>` | `%s required!` |
| Product | `product_seo_url[store][lang]` | 1..64 | `keyword_<s>_<l>` | SEO URL must be between 1 and 64 characters! |
| Product | | `oc_validate_path` | `keyword_<s>_<l>` | Keyword can only use characters a-z, 0-9, - and _! |
| Product | | unique `(store, keyword)` | `keyword_<s>_<l>` | SEO URL must be unique! |
| Category | `category_description[].name` | 1..255 | `name_<lang>` | Category Name must be between 1 and 255 characters! |
| Category | `category_description[].meta_title` | 1..255 | `meta_title_<lang>` | |
| Category | `parent_id` | không được là con của chính nó | `parent` | The parent category you have chosen is a child of the current one! |
| Category | SEO | như Product | | |
| Manufacturer | `manufacturer_description[].name` | **1..64** | `name_<lang>` | Manufacturer Name must be between 1 and 64 characters! |
| Manufacturer | `meta_title` | 1..255 | `meta_title_<lang>` | |
| Manufacturer | SEO | như Product | | |
| Review | `author` | **3..64** | `author` | Author must be between 3 and 64 characters! |
| Review | `product_id` | truthy | `product` | Product required! |
| Review | `text` | `oc_strlen >= 1` | `text` | Review Text must be at least 1 character! |
| Review | `rating` | isset && 0..5 | `rating` | Review rating required! |
| Information | `information_description[].title` | **1..64** | `title_<lang>` | Information Title must be between 1 and 64 characters! |
| Information | `meta_title` | 1..255 | `meta_title_<lang>` | |
| Information | SEO | như Product | | |
| Filter | `filter_group_description[].name` | **1..64** | `name_<lang>` | Filter Group Name must be between 1 and 64 characters! |
| Filter | `filter[].filter_description[].name` | **1..128** | `name_<key>_<lang>` | Filter Name must be between 1 and 64 characters! |
| Filter | `filter` (mảng) | phải tồn tại | `warning` | Filters required! |
| Attribute | `attribute_group_description[].name` | **1..64** | `name_<lang>` | Attribute Group Name must be between 1 and 64 characters! |
| Attribute | `attribute[].attribute_description[].name` | **1..128** | `name_<key>_<lang>` | Attribute Name must be between 1 and 64 characters! |
| Attribute | `attribute` (mảng) | phải tồn tại | `warning` | Attributes required! |
| Option | `option_description[].name` | **1..128** | `name_<lang>` | Option Name must be between 1 and 128 characters! |
| Option | `type ∈ {select,radio,checkbox}` | phải có `option_value` | `warning` | Warning: Option Values required! |
| Option | không được bỏ option_value đang dùng | — | `warning` | This option value cannot be deleted as it is currently assigned to %s products! |
| Option | `option_value[].option_value_description[].name` | **1..128** | `option_value_<i>_<lang>` | Option Value Name must be between 1 and 128 characters! |
| Download | `download_description[].name` | **3..64** | `name_<lang>` | Download Name must be between 3 and 64 characters! |
| Download | `filename` | 5..128 | `filename` | Filename must be between 5 and 128 characters! |
| Download | `filename` | phải nằm trong `DIR_DOWNLOAD` | `filename` | Downloads need to be within the storage/download directory! |
| Download | `filename` | file phải tồn tại | `filename` | File does not exist! |
| Download | `filename` | `oc_validate_filename` | `filename` | Filename can only use characters a-Z, 0-9, - and _! |
| Download | `mask` | 5..128 | `mask` | Mask must be between 5 and 128 characters! |
| Download | `mask` | `oc_validate_filename` | `mask` | Mask can only use characters a-Z, 0-9, - and _! |
| Subscription plan | `subscription_plan_description[].name` | **3..255** | `name_<lang>` | Subscription Plan Name must be greater than 3 and less than 255 characters! |
| Subscription plan | `trial_duration` | nếu truthy thì `>= 1` | `trial_duration` | Trial duration must be greater than 0! |
| Customer | `firstname` | 1..32 | `firstname` | First Name must be between 1 and 32 characters! |
| Customer | `lastname` | 1..32 | `lastname` | |
| Customer | `email` | `oc_validate_email` | `email` | E-Mail Address does not appear to be valid! |
| Customer | `email` | unique | `warning` | Warning: E-Mail Address is already registered! |
| Customer | `telephone` | 3..32 (chỉ khi `config_telephone_required`) | `telephone` | Telephone must be between 3 and 32 characters! |
| Customer | `password` | `config_password_length`..40 | `password` | Password must be between %d and 40 characters! |
| Customer | `password` | uppercase/lowercase/number/symbol theo config | `password` | Password must contain %s and be between %d and 40 characters! |
| Customer | `confirm` | == `password` | `confirm` | Password and password confirmation do not match! |
| Address | `firstname`/`lastname` | 1..32 | `address_firstname`/`address_lastname` | |
| Address | `address_1` | **3..128** | `address_address_1` | Address 1 must be between 3 and 128 characters! |
| Address | `city` | **2..128** | `address_city` | City must be between 2 and 128 characters! |
| Address | `postcode` | 2..10 (chỉ khi country.postcode_required) | `address_postcode` | Postcode must be between 2 and 10 characters for this country! |
| Address | `country_id` | phải tồn tại | `address_country` | Please select a country! |
| Address | `zone_id` | bắt buộc nếu country có zone | `address_zone` | Please select a region / state! |
| Customer group | `customer_group_description[].name` | **3..32** | `name_<lang>` | Customer Group Name must be between 3 and 32 characters! |
| Coupon | `name` | **3..128** | `name` | Coupon Name must be between 3 and 128 characters! |
| Coupon | `code` | **3..20** | `code` | Code must be between 3 and 20 characters! |
| Coupon | `code` | unique | `code` | Warning: Coupon code is already in use! |
| Return | `firstname`/`lastname` | 1..32 | `firstname`/`lastname` | |
| Return | `email` | `oc_validate_email` | `email` | |
| Return | `telephone` | 3..32 (nếu config) | `telephone` | |
| Return | `product` (tên) | 1..255 | `product` | Product Name must be greater than 1 and less than 255 characters! |
| Return | `model` | 1..64 | `model` | Product Model must be greater than 1 and less than 64 characters! |
| Return | `quantity` | `>= 1` | `quantity` | Return quantity must be at least 1! |
| Return | `return_reason_id` | phải tồn tại | `reason` | You must select a return reason! |
| Return | `return_action_id` | phải tồn tại | `action` | You must select a return action! |
| Contact | `subject` | truthy | `subject` | E-Mail Subject required! |
| Contact | `message` | truthy | `message` | E-Mail Message required! |
| Contact | (danh sách email) | không rỗng | `warning` | No E-Mail recipients! |
| User group | `name` | 3..64 | `name` | |
| Login | `login_token` | khớp session | flash `error_login` | No match for Username and/or Password. |
| Login | `user_token` | khớp session | `error_token` | Invalid token session. Please login again. |
| Forgotten | `email` | phải tồn tại | `error_email` | Warning: The E-Mail Address was not found in our records! |
| Forgotten | `code` | phải khớp + type=password | flash `error_code` | Reset code does not match! |
| Authorize | `code` | khớp session.code | `error_code` | Security code does not match! |

### 14.3 Giá trị config mặc định liên quan

| Key | Default | Ý nghĩa |
|---|---|---|
| `config_pagination_admin` | `10` | Số dòng/trang toàn admin |
| `config_autocomplete_limit` | `5` | Số gợi ý autocomplete |
| `config_login_attempts` | `5` | Ngưỡng lockout khách hàng |
| `config_password_length` | `6` | Độ dài tối thiểu mật khẩu khách |
| `config_password_uppercase/lowercase/number/symbol` | `6` | Truthy ⇒ bắt buộc |
| `config_user_password_length` | `5` | Độ dài tối thiểu mật khẩu admin |
| `config_user_password_uppercase/lowercase/number/symbol` | `6` | Truthy ⇒ bắt buộc |
| `config_user_2fa` | **(không có)** | 2FA OFF |
| `config_gdpr_limit` | `180` | Số ngày trước khi xoá dữ liệu GDPR |
| `config_telephone_required` | `0` | |
| `config_file_max_size` | — | MB, dùng cho upload |
| `config_account_id` | `3` | Information page cho điều khoản tài khoản |
| `config_checkout_id` | `0` | |
| `config_return_id` | `0` | |
| `config_customer_group_id` | `1` | Nhóm KH mặc định |
| `config_order_status_id` | `1` | Trạng thái đơn mặc định |
| `config_processing_status` | `["5","1","2","12","3"]` | Serialized |
| `config_complete_status` | `["5","3"]` | Serialized |
| `config_stock_status_id` | `7` | |
| `config_api_id` | `1` | API dùng cho `sale/order.call` |
| `config_subscription_status_id` | `1` | |
| `config_subscription_active_status_id` | `2` | |
| `config_subscription_expired_status_id` | `3` | |
| `config_subscription_suspended_status_id` | `4` | |
| `config_subscription_canceled_status_id` | `5` | |
| `config_subscription_failed_status_id` | `6` | |
| `config_subscription_denied_status_id` | `7` | |

---
## 15. Sequence Diagrams

### 15.1 Đăng nhập admin

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant B as Browser
    participant S1 as startup/login
    participant S2 as startup/authorize
    participant S3 as startup/permission
    participant C as common/login
    participant U as Cart\User
    participant DB as MySQL
    participant M as model_user_user

    A->>B: GET ?route=common/login
    B->>S1: dispatch
    S1->>DB: SELECT * FROM user WHERE user_id = session.user_id AND status=1
    DB-->>S1: (rỗng)
    S1-->>B: Action('common/login')
    B->>C: index()
    C->>C: session.login_token = oc_token(32)
    C-->>A: HTML form (action=common/login.login&login_token=…)

    A->>B: POST username + password + login_token
    B->>S1: dispatch (route=common/login.login)
    S1->>DB: SELECT user WHERE user_id=session.user_id AND status=1
    DB-->>S1: (rỗng)
    S1-->>B: Action('common/login')
    B->>C: login()
    C->>C: kiểm tra get.login_token == session.login_token
    alt token sai/thiếu
        C->>C: session.error = error_login
        C-->>B: {redirect: common/login}
    else token đúng
        C->>U: login(username, html_entity_decode(password))
        U->>DB: SELECT * FROM user WHERE username=? AND status='1'
        DB-->>U: row
        U->>U: password_verify() / legacy md5 / sha1
        alt verify fail
            U-->>C: false
            C-->>B: {error: error_login}
        else verify ok
            opt cần rehash
                U->>DB: UPDATE user SET password = password_hash(...)
            end
            U->>DB: SELECT permission FROM user_group WHERE user_group_id=?
            DB-->>U: JSON
            U->>U: json_decode → permission[access|modify]
            U->>U: session.user_id = user_id
            U-->>C: true
            C->>C: session.user_token = oc_token(32)
            C->>C: unset session.login_token
            C->>M: addLogin(user_id, {ip, user_agent})
            M->>DB: INSERT user_login
            C-->>B: {redirect: common/dashboard&user_token=<t>}
        end
    end

    B->>S1: GET dashboard&user_token=<t>
    S1->>S1: route=dashboard; user->isLogged()=true; token khớp
    S1->>S2: (config_user_2fa ?)
    alt 2FA bật và thiết bị chưa xác thực
        S2-->>B: Action('common/authorize')
    else 2FA tắt hoặc thiết bị tin cậy
        S2->>S3: route=common/dashboard ∈ ignore → pass
        S3-->>B: render dashboard
    end
```

### 15.2 Lưu sản phẩm

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as catalog/product
    participant P as model_catalog_product
    participant I as model_localisation_identifier
    participant SE as model_design_seo_url
    participant DB as MySQL
    participant CA as cache

    A->>C: POST catalog/product.save (JSON)
    C->>C: hasPermission('modify','catalog/product')
    Note over C: nếu sai → error.warning, dừng

    loop mỗi language trong product_description
        C->>C: oc_validate_length(name,1,255) → error.name_<lang>
        C->>C: oc_validate_length(meta_title,1,255) → error.meta_title_<lang>
    end
    C->>C: oc_validate_length(model,1,64) → error.model

    loop mỗi product_code
        C->>I: getIdentifier(identifier_id)
        I-->>C: {validation}
        alt validation != '' và regex fail
            C->>C: error.code_<i> = sprintf(error_regex, code)
        end
    end

    opt master_id > 0
        C->>P: getOptions(master_id)
        P-->>C: product_options
        loop mỗi product_option có override.variant[po_id] và required
            alt variant[po_id] rỗng
                C->>C: error.option_<po_id> = sprintf(error_required, name)
            end
        end
    end

    loop mỗi store → language → keyword
        C->>C: oc_validate_length(keyword,1,64)
        C->>C: oc_validate_path(keyword)
        C->>SE: getSeoUrlByKeyword(keyword, store_id)
        SE-->>C: seo_url_info
        alt tồn tại và không phải của product này
            C->>C: error.keyword_<s>_<l> = error_keyword_exists
        end
    end

    alt có error và chưa có error.warning
        C->>C: error.warning = error_warning
    end

    alt json rỗng (hợp lệ)
        alt product_id == 0 và master_id == 0
            C->>P: addProduct(post)
            P->>DB: INSERT product
            P->>DB: UPDATE product SET image (nếu có)
            P->>DB: INSERT product_description[]
            P->>DB: INSERT product_code[]
            P->>DB: INSERT product_to_category[]
            P->>DB: INSERT product_filter[]
            P->>DB: INSERT product_to_tag[]
            P->>DB: INSERT product_to_store[]
            P->>DB: INSERT product_to_download[]
            P->>DB: INSERT product_related[] (2 chiều)
            P->>DB: DELETE+INSERT product_attribute[]
            P->>DB: INSERT product_option[] + product_option_value[]
            P->>DB: INSERT product_subscription[]
            P->>DB: INSERT product_discount[]
            P->>DB: INSERT product_image[]
            P->>SE: addSeoUrl('product_id', …)
            P->>DB: INSERT product_to_layout[]
            P->>CA: delete('product')
            P-->>C: product_id
        else product_id == 0 và master_id > 0
            C->>P: addVariant(master_id, post)
            P->>P: merge master values + override
            P->>P: addProduct(merged)
            P-->>C: product_id
        else product_id > 0
            C->>P: editProduct / editVariant
            P->>DB: UPDATE + DELETE/INSERT toàn bộ bảng con
            C->>P: editVariants(product_id, post)
            P->>DB: đồng bộ từng variant
        end
        C-->>A: {success, product_id}
    else có lỗi
        C-->>A: {error: {warning, …}}
    end
```

### 15.3 Đổi trạng thái đơn hàng

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as checkout/order (model)
    participant CU as model_account_customer
    participant E as fraud extensions
    participant T as total extensions
    participant DB as MySQL
    participant SUB as checkout/subscription

    A->>C: addHistory(order_id, new_status, comment, notify, override=false)
    C->>DB: getOrder(order_id)
    DB-->>C: order_info
    alt không có order
        C-->>A: return 0
    end
    C->>CU: getCustomer(order.customer_id)
    CU-->>C: customer_info
    C->>C: safe = customer_info.safe

    opt !safe && !override && new_status ∈ (P ∪ C)
        loop mỗi fraud extension đang bật
            C->>E: check(order_info)
            E-->>C: fraud_status_id
            opt có fraud_status_id
                C->>C: new_status = fraud_status_id
            end
        end
    end

    C->>DB: getProducts / getSubscriptions / getTotals

    opt old ∉ P∪C và new ∈ P∪C
        loop mỗi order_total
            C->>T: confirm(order_info, order_total)
            T-->>C: fraud_status_id (?) → ghi đè new_status
        end
        loop mỗi order_product
            C->>DB: UPDATE product SET quantity = quantity - qty WHERE subtract=1
            opt order_product.master_id
                C->>DB: UPDATE product (master) SET quantity = quantity - qty
            end
            loop mỗi order_option
                C->>DB: UPDATE product_option_value SET quantity = quantity - qty WHERE subtract=1
            end
        end
    end

    opt old ∉ C và new ∈ C
        loop mỗi order_subscription (gộp theo subscription_plan_id)
            C->>SUB: addSubscription / editSubscription
            C->>SUB: addHistory(sub_id, config_subscription_active_status_id)
        end
    end

    opt old ∈ P∪C và new ∉ P∪C
        loop mỗi order_product
            C->>DB: UPDATE product SET quantity = quantity + qty WHERE subtract=1
            C->>DB: UPDATE product_option_value SET quantity = quantity + qty
        end
        loop mỗi order_total
            C->>T: unconfirm(order_info)
        end
    end

    opt old ∈ C và new ∉ C
        loop mỗi order_product có subscription
            C->>SUB: addHistory(sub_id, config_subscription_suspended_status_id)
        end
    end

    C->>DB: UPDATE order SET order_status_id = new_status
    C->>DB: INSERT order_history (order_id, status, notify, comment, NOW())
    C->>C: cache->delete('product')
    C-->>A: order_history_id
```

### 15.4 Tạo khách hàng

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as customer/customer
    participant M as model_customer_customer
    participant CF as model_customer_custom_field
    participant DB as MySQL

    A->>C: POST customer/customer.save
    C->>C: hasPermission('modify','customer/customer')
    C->>C: firstname 1..32 / lastname 1..32
    C->>C: oc_validate_email(email)
    C->>M: getCustomerByEmail(email)
    M->>DB: SELECT * FROM customer WHERE LCASE(email)=lower(?)
    DB-->>M: row?
    M-->>C: customer_info
    alt tồn tại và là khách khác
        C->>C: error.warning = error_exists
    end
    opt config_telephone_required
        C->>C: telephone 3..32
    end

    C->>CF: getCustomFields({location:'account', customer_group_id, status:1})
    CF-->>C: custom_fields
    loop mỗi custom_field
        alt required && empty(value)
            C->>C: error.custom_field_<id>
        else type=='text' && validation && regex fail
            C->>C: error.custom_field_<id>
        end
    end

    opt password truthy HOẶC thêm mới
        C->>C: validate length/uppercase/lowercase/number/symbol
        C->>C: password == confirm
    end

    alt hợp lệ
        C->>M: addCustomer(post)
        M->>DB: INSERT customer (email=lower, password=bcrypt, custom_field=json)
        M-->>C: customer_id
        C-->>A: {success, customer_id}
    else lỗi
        C-->>A: {error:{warning, …}}
    end
```

### 15.5 Tạo coupon

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant C as marketing/coupon
    participant M as model_marketing_coupon
    participant DB as MySQL

    A->>C: POST marketing/coupon.save
    C->>C: hasPermission('modify','marketing/coupon')
    C->>C: oc_validate_length(name, 3, 128)
    C->>C: oc_validate_length(code, 3, 20)
    C->>M: getCouponByCode(code)
    M->>DB: SELECT * FROM coupon WHERE code = ?
    DB-->>M: row?
    M-->>C: coupon_info
    alt tồn tại và không phải coupon hiện tại
        C->>C: error.code = error_exists
    end
    alt hợp lệ
        alt coupon_id == 0
            C->>M: addCoupon(post)
            M->>DB: INSERT coupon (name, code, discount, type, total, logged, shipping,
                                  date_start, date_end, uses_total, uses_customer, status, NOW())
            loop coupon_product[]
                M->>DB: INSERT coupon_product
            end
            loop coupon_category[]
                M->>DB: INSERT coupon_category
            end
            M-->>C: coupon_id
            C-->>A: {success, coupon_id}
        else coupon_id > 0
            C->>M: editCoupon(coupon_id, post)
            M->>DB: UPDATE coupon
            M->>DB: DELETE coupon_product → INSERT lại
            M->>DB: DELETE coupon_category → INSERT lại
            C-->>A: {success}
        end
    else lỗi
        C-->>A: {error:{warning, name?, code?}}
    end
```

---

## 16. Flowcharts

### 16.1 Kiểm tra quyền (permission check)

```mermaid
flowchart TD
    A[HTTP request vào admin] --> B{startup/setting → session → language → application → extension → startup → error → event → cli → task}
    B --> C[startup/login]
    C --> D[registry.set user = new Cart\User]
    D --> E{session.user_id tồn tại?}
    E -- Không --> F{route ∈ ignore_1?<br/>common/login, common/forgotten,<br/>common/language, common/authorize, cron/cron}
    E -- Có --> G[SELECT user WHERE id=? AND status=1]
    G --> H{row tồn tại?}
    H -- Không --> I[user->logout<br/>unset session.user_id]
    I --> F
    H -- Có --> J[load permission JSON từ user_group]
    J --> K{user.isLogged()?}
    F -- Có --> L[tiếp tục]
    F -- Không --> M[Action common/login]
    K -- Không --> M
    K -- Có --> N{route ∈ ignore_2?<br/>+ common/logout, error/not_found,<br/>error/permission}
    N -- Có --> L
    N -- Không --> O{get.user_token == session.user_token?}
    O -- Không --> M
    O -- Có --> P[startup/authorize]
    P --> Q{config_user_2fa?}
    Q -- Không --> R[startup/permission]
    Q -- Có --> S{route == common/authorize?}
    S -- Có --> R
    S -- Không --> T{token_info && token_info.status?}
    T -- Có --> R
    T -- Không --> U{token_info.total > 2?}
    U -- Có --> V[Action common/authorize.reset]
    U -- Không --> W[Action common/authorize]
    R --> X{route param tồn tại?}
    X -- Không --> Y[dispatch controller]
    X -- Có --> Z[cắt route tại dấu '.' cuối]
    Z --> AA{route ∈ ignore?<br/>common/dashboard, common/login,<br/>common/logout, common/forgotten,<br/>common/authorize, common/language,<br/>error/not_found, error/permission}
    AA -- Có --> Y
    AA -- Không --> AB{user.hasPermission('access', route)?}
    AB -- Có --> Y
    AB -- Không --> AC[Action error/permission]
    Y --> AD{controller gọi hasPermission('modify', route)?}
    AD -- Không gọi --> AE[xử lý bình thường]
    AD -- Gọi và sai --> AF[json.error.warning = error_permission<br/>hoặc Action error/permission]
    AD -- Gọi và đúng --> AE
```

### 16.2 Product save — transaction boundary (không có transaction)

```mermaid
flowchart TD
    A[POST catalog/product.save] --> B{modify catalog/product?}
    B -- Không --> B1[error.warning = error_permission] --> Z[return JSON error]
    B -- Có --> C[Validate: name, meta_title, model, product_code regex,
                variant required options, SEO keyword]
    C --> D{Có lỗi?}
    D -- Có --> D1[thêm error.warning nếu chưa có] --> Z
    D -- Không --> E{product_id?}

    E -- 0 --> F{master_id?}
    F -- 0 --> G[addProduct]
    F -- >0 --> H[addVariant → merge master + override → addProduct]

    E -- >0 --> I{master_id?}
    I -- 0 --> J[editProduct]
    I -- >0 --> K[editVariant → merge → editProduct]
    J --> L[editVariants: đồng bộ xuống từng variant]
    K --> L

    G --> M[[BOUNDARY 1: INSERT product]]
    H --> M
    M --> N[[BOUNDARY 2: UPDATE image]]
    N --> O[[BOUNDARY 3..N: INSERT product_description]]
    O --> P[[product_code]]
    P --> Q[[product_to_category]]
    Q --> R[[product_filter]]
    R --> S[[product_to_tag]]
    S --> T[[product_to_store]]
    T --> U[[product_to_download]]
    U --> V[[product_related 2 chiều]]
    V --> W[[product_attribute: DELETE+INSERT]]
    W --> X[[product_option + product_option_value]]
    X --> Y[[product_subscription]]
    Y --> Y2[[product_discount]]
    Y2 --> Y3[[product_image]]
    Y3 --> Y4[[seo_url]]
    Y4 --> Y5[[product_to_layout]]
    Y5 --> Y6[cache->delete('product')]

    J --> J1[[BOUNDARY: UPDATE product]]
    J1 --> J2[[DELETE+INSERT toàn bộ bảng con — 15 lần DELETE rồi INSERT]]
    J2 --> J3[[DELETE+INSERT seo_url]]
    J3 --> J4[[DELETE+INSERT product_to_layout]]
    J4 --> Y6

    Y6 --> Z1[return JSON success]

    style M fill:#ffe6e6
    style J1 fill:#ffe6e6
    style J2 fill:#ffe6e6
    classDef warn fill:#ffe6e6,stroke:#cc0000
```

> **Đọc flowchart:** mỗi `[[...]]` là một câu SQL riêng biệt, **không** nằm trong transaction. Nếu process chết giữa `product_to_category` và `product_filter`, sản phẩm sẽ tồn tại nhưng thiếu filter. Rebuild cần bọc **toàn bộ** khối này trong 1 transaction (hoặc compensating logic).

### 16.3 Category path rebuild

```mermaid
flowchart TD
    A[addCategory / editCategory] --> B{add hay edit?}
    B -- Add --> C[INSERT category] --> D[INSERT descriptions]
    D --> E[level = 0]
    E --> F[paths = getPaths(parent_id)]
    F --> G{loop path trong paths}
    G --> H[addPath(category_id, path.path_id, level)]
    H --> I[level++] --> G
    G -- hết --> J[addPath(category_id, category_id, level)]
    J --> K[INSERT category_filter / category_store]
    K --> L[SEO: parent_path = getPath(parent_id)<br/>path = parent_path + '_' + category_id]
    L --> M[ghép keyword cha + '/' + keyword con]
    M --> N[addSeoUrl('path', path, keyword)]
    N --> O[INSERT category_to_layout]

    B -- Edit --> P[UPDATE category] --> Q[DELETE+INSERT descriptions]
    Q --> R[path_old = getPath(id)<br/>path_parent = getPath(parent_id)<br/>path_new = path_parent + '_' + id]
    R --> S[deletePaths(id)]
    S --> T[paths = getPaths(parent_id) + getPaths(id)]
    T --> U[level=0; addPath cho từng path; addPath(id,id,level)]
    U --> V[repairCategories(id) — đệ quy toàn bộ cây con]
    V --> W[SEO: rebuild keyword cho chính nó + mọi con cháu<br/>bằng prefix parent keyword]
    W --> X[DELETE+INSERT category_filter, category_to_store, category_to_layout]

    O --> Y[return category_id]
    X --> Y
```

### 16.4 Order status transition

```mermaid
flowchart TD
    A[addHistory order, new_status] --> B[old = order.order_status_id]
    B --> C[P = config_processing_status<br/>C = config_complete_status]
    C --> D{old ∈ P∪C?}
    D -- Không --> E{new ∈ P∪C?}
    D -- Có --> F{new ∈ P∪C?}

    E -- Có --> G[CONFIRM coupon/reward + TRỪ KHO]
    E -- Không --> H[chỉ ghi history]

    F -- Có --> I[giữ nguyên kho]
    F -- Không --> J[UNCONFIRM coupon/reward + HOÀN KHO]

    G --> K{old ∈ C?}
    I --> K
    J --> K
    H --> K

    K -- Không --> L{new ∈ C?}
    K -- Có --> M{new ∈ C?}

    L -- Có --> N[TẠO/CẬP NHẬT subscription<br/>+ addHistory(active)]
    L -- Không --> O[kết thúc]

    M -- Không --> P[SUSPEND subscription<br/>+ addHistory(suspended)]
    M -- Có --> O

    N --> Q[UPDATE order.order_status_id]
    P --> Q
    O --> Q
    Q --> R[INSERT order_history]
    R --> S[cache->delete('product')]
```

---

## 17. Edge cases & xử lý lỗi

### 17.1 Concurrent edit (không có optimistic locking)

**Hiện trạng:** **KHÔNG** có cột `version`, **KHÔNG** có `date_modified` check khi save, **KHÔNG** có `SELECT … FOR UPDATE`.

| Tình huống | Hành vi thực tế |
|---|---|
| 2 admin cùng sửa 1 sản phẩm | Người save sau **ghi đè toàn bộ** (last-write-wins). Vì `editProduct` DELETE+INSERT toàn bộ bảng con, các thay đổi của người trước về option/discount/image/SEO **mất hoàn toàn** |
| Admin A xoá sản phẩm trong khi Admin B đang lưu | `editProduct` UPDATE 0 row (không lỗi), sau đó INSERT descriptions/options… cho product_id **không tồn tại** ⇒ **orphan rows** |
| 2 admin cùng tạo coupon trùng code | Cả 2 `getCouponByCode` đều thấy chưa tồn tại → cả 2 INSERT ⇒ **2 coupon cùng code** (không có unique index) |
| 2 admin cùng tạo customer cùng email | Tương tự ⇒ **2 customer cùng email** |
| Admin sửa category trong khi người khác sửa parent | `repairCategories` chạy đệ quy, có thể ghi đè path của nhánh khác |

**Đề xuất rebuild:** thêm `date_modified`/`version` vào form và `WHERE date_modified = <giá trị cũ>`; bọc save trong transaction; thêm UNIQUE index cho `coupon.code` và `customer.email`.

### 17.2 Xoá sản phẩm đang được order tham chiếu

- `deleteProduct` **không** kiểm tra `order_product`.
- `order_product` giữ `product_id` (dangling) + snapshot `name`, `model`, `price` ⇒ **trang đơn hàng vẫn hiển thị đúng**.
- Link "product_edit" trên trang đơn sẽ trỏ tới sản phẩm không tồn tại ⇒ form trống.
- `product_report`, `product_viewed`, `customer_wishlist`, `cart` rows liên quan **không** bị xoá.
- **Variant mồ côi:** do `editMasterId(product_id, 0)` chạy trên row đã xoá, các variant có `master_id` trỏ tới sản phẩm đã xoá vẫn tồn tại ⇒ khi mở form variant, `getProduct(master_id)` trả `[]` ⇒ master values rỗng.

### 17.3 Stock âm

- `addHistory` bước 5b: `UPDATE product SET quantity = quantity - <qty> WHERE product_id = ? AND subtract = '1'` — **không** có `AND quantity >= <qty>` ⇒ **kho có thể âm**.
- Không có kiểm tra `stock_status_id` sau khi trừ.
- `product_option_value.quantity` cũng bị trừ mà không kiểm tra.
- `minimum` (SL tối thiểu) **không** được kiểm tra ở admin; chỉ storefront kiểm tra.
- `deleteOrder` **không** hoàn kho ⇒ xoá đơn đã trừ kho sẽ mất tồn kho vĩnh viễn.

### 17.4 SEO keyword collision

| Ngữ cảnh | Hành vi |
|---|---|
| 2 sản phẩm cùng keyword trong 1 store+language | Bị chặn bởi `error_keyword_exists` |
| Sản phẩm đổi keyword | Cho phép nếu `seo_url_info.key == 'product_id'` và `value == product_id` hiện tại |
| Category keyword trùng với product keyword | **BỊ CHẶN** (kiểm tra theo `(store_id, keyword)` không phân biệt `key`) — trừ khi `key == 'path'` và `value == getPath(id)` |
| Category đổi parent | Keyword con cháu được **rebuild tự động** bằng prefix keyword cha mới. Nếu keyword cha mới trùng keyword của entity khác ⇒ **KHÔNG được validate** (rebuild chạy sau validate) ⇒ có thể tạo collision |
| Category bị xoá | Xoá `seo_url` theo `path` và `path_%` |
| Keyword chứa `/` | Được phép (`oc_validate_path` cho phép `/`) ⇒ có thể tạo path ảo |
| 2 store khác nhau, cùng keyword | **Được phép** (unique theo `store_id`) |

### 17.5 Multi-store scoping

| Entity | Cơ chế | Hành vi khi store bị xoá |
|---|---|---|
| Product | `product_to_store` | `deleteStoresByStoreId` tồn tại nhưng phải được gọi thủ công (event `ssr.store.delete`) |
| Category | `category_to_store` | tương tự |
| Manufacturer | `manufacturer_to_store` | tương tự |
| Information | `information_to_store` | tương tự |
| Layout | `*_to_layout` (keyed store) | tương tự |
| SEO | `seo_url.store_id` | tương tự |
| Order | `order.store_id` + `store_name`/`store_url` snapshot | Đơn cũ giữ nguyên |
| Customer | `customer.store_id` | |
| Subscription | `subscription.store_id` | |
| Coupon | **KHÔNG** có store scoping ⇒ áp dụng toàn hệ thống | |
| Setting | `setting.store_id` (0 = global) | |

**Quan trọng:** admin **không** lọc theo store đang chọn. Mọi list đều hiển thị **tất cả store**; chỉ có `filter_store_id` (nếu UI cung cấp) mới lọc. `config_store_id` trong admin luôn là `0` (setting load từ `getSettings(0)`).

### 17.6 Các edge case khác

| # | Tình huống | Hành vi |
|---|---|---|
| 1 | `product.width`/`height` không có trong POST | `(float)$data['width']` → PHP warning "Undefined array key", ghi 0 |
| 2 | `product.image` không có trong POST khi thêm mới | warning + không UPDATE image |
| 3 | `subscription_plan.duration` không có trong `$required` | warning nếu thiếu |
| 4 | `filter`/`attribute` gửi mảng rỗng | `error_filter`/`error_attribute` (bắt buộc ≥1) |
| 5 | Xoá option value đang dùng | Bị chặn với `error_value` |
| 6 | Xoá customer group đang là default | `error_default` |
| 7 | Xoá information page đang là `config_account_id` | `error_account` |
| 8 | Xoá manufacturer còn sản phẩm | `error_product` |
| 9 | Xoá category có con | Xoá **toàn bộ cây con** (không cảnh báo) |
| 10 | Xoá product có variant | Variant **mồ côi** |
| 11 | Xoá subscription | `subscription_option` **mồ côi** |
| 12 | `coupon.disable` | **Fatal error** (model affiliate không tồn tại) |
| 13 | `sale/order.call` | **Không hoạt động** (route `api/order` không tồn tại) |
| 14 | `marketing/marketing` | **Link chết** (controller không tồn tại) |
| 15 | `customer/custom_field` | **Fatal error** (model không tồn tại) |
| 16 | `forgotten.confirm` | Token gắn `user_id = 0` ⇒ reset password **không hoạt động** |
| 17 | `customer save` khi edit với email trùng | **Không** báo lỗi (điều kiện `&&` sai) |
| 18 | `returns` filter theo product/model | **SQL syntax error** (thiếu ngoặc) |
| 19 | `subscriptions` filter theo customer | **SQL error** (alias `o` không tồn tại) |
| 20 | Dashboard `order`/`customer` widget | `filter_date_added` không được hỗ trợ ⇒ % luôn 0 |
| 21 | `product.copy` | `product_tags` ↔ `product_filter` **hoán đổi** |
| 22 | Review `editStatus` | Rating **không** được tính lại ⇒ sai lệch |
| 23 | `editCategory` bước 5 | `getPaths` sau `deletePaths` ⇒ luôn rỗng (code thừa) |
| 24 | `customer_group.delete` | Validate chạy **ngoài** `if (!$json)` ⇒ vẫn báo lỗi dù không có quyền |
| 25 | `gdpr` filter `filter_status` | `(bool)$data['filter_status']` ⇒ `status = '1'` hoặc `''`; status `-1`/`2`/`3` **không filter được** |
| 26 | `product.save` với `product_seo_url` rỗng | Bỏ qua toàn bộ validate SEO (không bắt buộc SEO) |
| 27 | `option` type `file` trên order | `order_option.value` = `upload.code`; hiển thị phải resolve qua `tool/upload` |
| 28 | `order.info` khi `payment_method` JSON rỗng | `payment_method_name` = `''`, không lỗi |
| 29 | `order.invoice` khi `payment_method` null | PHP warning khi truy cập `['name']` |
| 30 | `contact.send` khi `to='customer'` và `post.customer` rỗng | `email_total = 0` ⇒ `error_email` |

---

## 18. Events & Extension Points

### 18.1 Cơ chế

- Bảng `oc_event`: `(code, description, trigger, action, status)`.
- Trigger dạng `<area>/<type>/<route>/<position>` với `position ∈ {before, after}`; `area ∈ {admin, catalog}`.
- `action` là route controller (vd `event/product.addProduct`), được gọi với tham số **by reference**: `(string &$route, array &$args, mixed &$output)`.
- **Model** được proxy: mọi public method của model đều fire `model/<route>/before` và `model/<route>/after`.
- Đăng ký event: `marketplace/event` (admin UI) hoặc seed SQL.

### 18.2 Events ảnh hưởng domain này (seed)

| Code | Trigger | Action | Tác dụng |
|---|---|---|---|
| `ssr.product.add` | `admin/model/catalog/product.addProduct/after` | `event/product.addProduct` | Enqueue task SSR `product.info.<store>.<id>`, `category.product`, `manufacturer.product`, `search.product`… |
| `ssr.product.edit` | `admin/model/catalog/product.editProduct/before` | `event/product.editProduct` | Enqueue task SSR (dùng `$args[0]` = product_id) |
| `ssr.product.delete` | `admin/model/catalog/product.deleteProduct/before` | `event/product.deleteProduct` | Enqueue task xoá SSR cache |
| `ssr.category.add/edit/delete` | `admin/model/catalog/category.*` | `event/category.*` | SSR cho category + product trong category |
| `ssr.manufacturer.add/edit/delete` | `admin/model/catalog/manufacturer.*` | `event/manufacturer.*` | SSR |
| `ssr.information.add/edit/delete` | `admin/model/catalog/information.*` | `event/information.*` | SSR |
| `ssr.filter.add/edit/delete` | `admin/model/catalog/filter.*FilterGroup` | `event/filter.*` | SSR |
| `ssr.attribute.edit` | `admin/model/catalog/attribute.editAttribute/before` | `event/attribute.editAttribute` | SSR |
| `ssr.option.edit` | `admin/model/catalog/option.editOption/before` | `event/option.editOption` | SSR |
| `ssr.review.add` | `catalog/model/catalog/review.addReview/after` | `event/review.addReview` | SSR |
| `ssr.review.edit/delete` | `catalog/model/catalog/review.*` | `event/review.*` | SSR |
| `ssr.customer_group.add/edit/delete` | `admin/model/customer/customer_group.*` | `event/customer_group.*` | SSR |
| `ssr.store.add/edit/delete` | `admin/model/setting/store.*` | `event/store.*` | SSR |
| `ssr.setting` | `admin/model/setting/setting.editSetting/after` | `event/setting` | SSR |
| `mail.order` | `catalog/model/checkout/order.addHistory/before` | `mail/order` | Gửi mail xác nhận đơn |
| `mail.order.alert` | `catalog/model/checkout/order.addHistory/before` | `mail/order.alert` | Gửi mail cho shop |
| `mail.admin.return` | `admin/model/sale/returns.addHistory/after` | `mail/returns` | Gửi mail đổi trạng thái return |
| `mail.admin.customer.transaction` | `admin/model/customer/customer.addTransaction/after` | `mail/transaction` | Gửi mail biến động số dư |
| `mail.admin.gdpr` | `admin/model/customer/gdpr.editStatus/after` | `mail/gdpr` | Gửi mail approve/deny GDPR |
| `mail.admin.customer.approve` | `admin/model/customer/customer_approval.approveCustomer/after` | `mail/customer.approve` | |
| `mail.admin.customer.deny` | `admin/model/customer/customer_approval.denyCustomer/after` | `mail/customer.deny` | |
| `mail.admin.user.forgotten` | `admin/model/user/user.addToken/after` | `mail/forgotten` | Gửi link reset mật khẩu admin |
| `mail.admin.user.authorize` | `admin/controller/common/authorize.send/after` | `mail/authorize` | Gửi mã 2FA |
| `mail.admin.user.authorize_reset` | `admin/model/user/user.addToken/after` | `mail/authorize.reset` | Gửi link unlock |
| `activity.customer.*` | `catalog/model/account/customer.*` | `event/activity.*` | Ghi `customer_activity` |
| `activity.order.add` | `catalog/model/checkout/order.addHistory/before` | `event/activity.addHistory` | Ghi activity |
| `activity.return.add` | `catalog/model/account/returns.addReturn/after` | `event/activity.addReturn` | |

### 18.3 Điểm mở rộng không phải event

| Điểm | Cơ chế |
|---|---|
| Dashboard widget | `extension/<vendor>/admin/controller/dashboard/<code>.php` + setting `dashboard_<code>_status/width/sort_order` |
| Order total | `extension/<vendor>/admin/controller/total/<code>.php`; storefront model có `confirm()`, `unconfirm()` |
| Payment gateway tab trên order | `extension/<vendor>/admin/controller/payment/<code>.php::order()` |
| Fraud tab + fraud check | `extension/<vendor>/admin/controller/fraud/<code>.php::order()`; model `check($order_info)` trả `order_status_id` |
| Subscription payment tab | `extension/<vendor>/admin/controller/payment/<code>.php::subscription()` |
| Menu admin | bảng `oc_menu` (không phải code) |
| Task queue | bảng `oc_task` + `admin/controller/task/**` — mọi side-effect nặng (SSR, mail, rating) đều enqueue |
| Security check | `common/security.getList` — phát hiện install/storage/admin chưa dọn |

### 18.4 Hợp đồng event handler (chữ ký)

```php
// before: có thể sửa $route, $args; KHÔNG có $output
public function beforeX(string &$route, array &$args): void

// after: có $output (by reference) để sửa kết quả trả về
public function afterX(string &$route, array &$args, &$output): void
```

- `$args[0]` = tham số thứ nhất của model method (thường là `$product_id`).
- `$args[1]` = tham số thứ hai (thường là `$data`).
- Với `addProduct/after`, `$output` = `product_id` mới.

---

## 19. Open questions / Gaps cần quyết định khi rebuild

### 19.1 Module bị thiếu hoàn toàn (không có code)

| # | Module | Bằng chứng | Đề xuất |
|---|---|---|---|
| G1 | `admin/controller/customer/custom_field.php` + model | File không tồn tại; không có bảng `custom_field*`; nhưng nhiều nơi gọi `model_customer_custom_field` | Đặc tả theo §11; thêm 4 bảng: `custom_field`, `custom_field_description`, `custom_field_value`, `custom_field_value_description`, `custom_field_customer_group` |
| G2 | `admin/controller/marketing/marketing.php` + model | File không tồn tại; menu trỏ tới; không có bảng tracking | Đặc tả mới: `marketing` (marketing_id, name, code, clicks, orders, revenue, status), `marketing_history`, `marketing_click` |
| G3 | `admin/controller/catalog/identifier.php` | Không tồn tại; identifier quản lý ở `localisation/identifier` | Giữ nguyên vị trí `localisation/identifier` |
| G4 | `admin/controller/catalog/attribute_group.php` | Không tồn tại; attribute group + attribute gộp trong `catalog/attribute` | Giữ nguyên (gộp) |
| G5 | `admin/controller/catalog/tag.php` | File rỗng (`<?php`); model `tag.php` có 175 dòng | Cần đặc tả UI quản lý tag; hiện tag chỉ được gán qua product form |
| G6 | `catalog/controller/api/order.php` | Không tồn tại nhưng `sale/order.call` gọi `api/order` | **Bắt buộc** đặc tả: xem §19.2 |
| G7 | `catalog/controller/api/subscription.php` | Không tồn tại nhưng `sale/subscription.call` gọi | Xem §19.2 |
| G8 | `admin/controller/user/user_group.php` | Không tồn tại; UI là `user/user_permission` | Giữ nguyên |
| G9 | `admin/controller/sale/order` form/save | Không tồn tại | Xem §19.3 |

### 19.2 API sửa đơn hàng — cần đặc tả (G6/G7)

`catalog/controller/startup/api.php` yêu cầu các tham số sau cho mọi request `api/*`:

| Param | Bắt buộc | Ghi chú |
|---|---|---|
| `route` | ✓ | `api/order` hoặc `api/subscription` |
| `call` | ✓ | Tên thao tác (vd `order.add`, `order.product.add`, `order.history.add`) |
| `username` | ✓ | API user |
| `store_id` | ✓ | |
| `language` | ✓ | |
| `currency` | ✓ | |
| `time` | ✓ | Unix timestamp |
| `signature` | ✓ | `base64_encode(hash_hmac('sha1', $string, $key, true))` |

Chuỗi ký (theo docblock trong `sale/order.php`):
```
$string  = $call . "\n";
$string .= $username . "\n";
$string .= $domain . "\n";
$string .= $path . "\n";
$string .= $store_id . "\n";
$string .= $language . "\n";
$string .= $currency . "\n";
$string .= json_encode($_POST) . "\n";
$string .= $time . "\n";
```

**Các thao tác cần có** (suy ra từ yêu cầu nghiệp vụ "sửa đơn"):
- `order.add` — tạo đơn mới (admin tạo hộ khách)
- `order.edit` — sửa thông tin chung (customer, address, currency, comment)
- `order.product.add` — thêm dòng sản phẩm
- `order.product.edit` — sửa quantity/price/name/model
- `order.product.remove` — xoá dòng
- `order.product.option` — thêm/sửa option của dòng
- `order.history.add` — đổi trạng thái (gọi `addHistory`)
- `order.total.recalculate` — tính lại `order_total`
- `order.payment.address` / `order.shipping.address` — sửa địa chỉ
- `order.payment.method` / `order.shipping.method`
- `order.reward` / `order.coupon` — áp dụng/hoàn điểm & coupon

**Ghi chú quan trọng:** mọi thao tác phải **recalculate totals** bằng cách gọi lần lượt các `total` extension đang bật theo `sort_order`, rồi UPDATE `order.total` = tổng cuối cùng.

### 19.3 Order editing UI — cần đặc tả (G9)

Nếu rebuild cần UI sửa đơn **native** (không qua API), phải bổ sung:
- `sale/order.form` (thêm) / `sale/order.info` (sửa) với các section: customer, custom fields, payment address, shipping address, products, totals, comment, status.
- `sale/order.save` với transaction bao trọn: order + order_product + order_option + order_total + order_subscription + order_history.
- Quy tắc: khi sửa sản phẩm trong đơn **đã trừ kho** (`status ∈ P∪C`), phải điều chỉnh tồn kho tương ứng.

### 19.4 Câu hỏi nghiệp vụ chưa rõ

| # | Câu hỏi | Ghi chú |
|---|---|---|
| Q1 | `product_special` (giá khuyến mãi) có bị bỏ hẳn không? | Bảng không tồn tại; list dùng discount đầu tiên. Cần xác nhận với product owner |
| Q2 | `config_user_2fa` bật thế nào khi không có trong Settings UI? | Không có `setting/setting` field; phải set trực tiếp DB |
| Q3 | Tại sao `5` và `3` nằm trong cả `processing` và `complete`? | Ảnh hưởng trực tiếp tới trừ/hoàn kho |
| Q4 | `customer.email` không unique — có chấp nhận nhiều tài khoản cùng email? | Ảnh hưởng login/reset |
| Q5 | `coupon.code` không unique index — có cần chặn ở DB? | |
| Q6 | `product_code.identifier_id` là `varchar(11)` thay vì int — cố ý hay lỗi? | |
| Q7 | `subscription_plan.frequency` enum có những giá trị nào? | Không thấy định nghĩa trong schema dump; suy ra từ language keys |
| Q8 | `order.subscription_id` (cột trên `order`) dùng để làm gì? | Không nơi nào trong admin đọc/ghi |
| Q9 | `customer.commenter` dùng để làm gì? | Có `editCommenter()` nhưng không có UI |
| Q10 | `product.sales` được cập nhật bởi job nào? | Có `editSale()` nhưng không thấy nơi gọi |
| Q11 | `customer.token` (text) và `customer.code` (varchar 40) là legacy? | Không dùng; token thực tế ở `customer_token` |
| Q12 | Có cần giữ hành vi "xoá category = xoá cả cây con" không? | Nguy hiểm; nên thêm xác nhận |
| Q13 | Có cần giữ hành vi "xoá order không hoàn kho" không? | Nguy hiểm; nên chặn hoặc rollback |
| Q14 | `tax_class_id` cho customer group bị bỏ — dùng `tax_rate_to_customer_group` thay thế? | Cần xác nhận với kế toán |

### 19.5 Checklist rebuild tối thiểu (domain này)

- [ ] Bảng: `product*` (12 bảng), `category*` (5), `manufacturer*` (4), `review`, `information*` (4), `filter*` (4), `attribute*` (4), `option*` (4), `download*` (3), `subscription_plan*` (2), `identifier`, `seo_url`, `order*` (6), `return*` (2), `subscription*` (5), `customer*` (10), `address`, `coupon*` (4), `gdpr`, `user*` (5), `setting`, `task`, `event`, `menu`, `statistics`.
- [ ] Auth: login + login_token + user_token + 2FA + forgotten (sửa bug token).
- [ ] Permission: JSON `{access, modify}` + route-based check + ignore list.
- [ ] Product: CRUD + variant/master + copy + delete cascade + transaction.
- [ ] Category: closure table + repair + SEO tree rebuild.
- [ ] Order: list/info/invoice/shipping + `addHistory` (kho, coupon, subscription, fraud).
- [ ] Returns + Subscriptions: history + status.
- [ ] Customer: CRUD + address + transaction + IP + authorize + approval + GDPR.
- [ ] Customer groups + custom fields (mới).
- [ ] Coupon + contact/newsletter + marketing tracking (mới).
- [ ] Dashboard widgets + column_left statistics.
- [ ] Events: ít nhất `ssr.*`, `mail.*`, `activity.*`.
- [ ] Task queue cho mail/SSR/rating.

---

## Phụ lục A — Bảng mã lỗi nhanh (tra cứu)

| Key | File language | Message |
|---|---|---|
| `error_warning` | nhiều | Warning: Please check the form carefully for errors! |
| `error_permission` | nhiều | Warning: You do not have permission to modify <entity>! |
| `error_login` | common/login | No match for Username and/or Password. |
| `error_token` | common/login | Invalid token session. Please login again. |
| `error_email` | common/forgotten | Warning: The E-Mail Address was not found in our records! |
| `error_code` | common/forgotten | Reset code does not match! |
| `error_session` | common/forgotten | (không có trong language file — key thiếu) |
| `error_code` | common/authorize | Security code does not match! |
| `error_name` | catalog/product | Product Name must be greater than 1 and less than 255 characters! |
| `error_meta_title` | catalog/product | Meta Title must be greater than 1 and less than 255 characters! |
| `error_model` | catalog/product | Product Model must be greater than 1 and less than 64 characters! |
| `error_keyword` | catalog/product | SEO URL must be between 1 and 64 characters! |
| `error_keyword_exists` | catalog/product | SEO URL must be unique! |
| `error_keyword_character` | catalog/product | Keyword can only use characters a-z, 0-9, - and _! |
| `error_required` | catalog/product | %s required! |
| `error_regex` | catalog/product | %s is not a valid input! |
| `error_parent` | catalog/category | The parent category you have chosen is a child of the current one! |
| `error_product` | catalog/manufacturer | Warning: This manufacturer cannot be deleted as it is currently assigned to %s products! |
| `error_product` | catalog/review | Product required! |
| `error_author` | catalog/review | Author must be between 3 and 64 characters! |
| `error_text` | catalog/review | Review Text must be at least 1 character! |
| `error_rating` | catalog/review | Review rating required! |
| `error_title` | catalog/information | Information Title must be between 1 and 64 characters! |
| `error_account` | catalog/information | Warning: This information page cannot be deleted as it is currently assigned as the store account terms! |
| `error_checkout` | catalog/information | … assigned as the store checkout terms! |
| `error_affiliate` | catalog/information | … assigned as the store affiliate terms! |
| `error_return` | catalog/information | … assigned as the store return terms! |
| `error_store` | catalog/information | Warning: This information page cannot be deleted as it is currently used by %s stores! |
| `error_filter` | catalog/filter | Filters required! |
| `error_attribute` | catalog/attribute | Attributes required! |
| `error_type` | catalog/option | Warning: Option Values required! |
| `error_option_value` | catalog/option | Option Value Name must be between 1 and 128 characters! |
| `error_value` | catalog/option | Warning: This option value cannot be deleted as it is currently assigned to %s products! |
| `error_filename` | catalog/download | Filename must be between 5 and 128 characters! |
| `error_directory` | catalog/download | Downloads need to be within the storage/download directory! |
| `error_exists` | catalog/download | File does not exist! |
| `error_mask` | catalog/download | Mask must be between 5 and 128 characters! |
| `error_trial_duration` | catalog/subscription_plan | Trial duration must be greater than 0! |
| `error_invoice_no` | sale/order | Warning: Invoice No. has already been created! |
| `error_order` | sale/order | Warning: Order does not exist! |
| `error_order_id` | sale/returns | Order ID required! |
| `error_return` | sale/returns | The returns you requested could not be found! |
| `error_quantity` | sale/returns | Return quantity must be at least 1! |
| `error_reason` | sale/returns | You must select a return reason! |
| `error_action` | sale/returns | You must select a return action! |
| `error_subscription` | sale/subscription | Warning: Subscription not yet added! |
| `error_subscription_status` | sale/subscription | Warning: Subscription status needs to be selected! |
| `error_exists` | customer/customer | Warning: E-Mail Address is already registered! |
| `error_customer` | customer/customer | Warning: Customer does not exist! |
| `error_address` | customer/customer | Warning: Address does not exist! |
| `error_firstname` | customer/customer | First Name must be between 1 and 32 characters! |
| `error_lastname` | customer/customer | Last Name must be between 1 and 32 characters! |
| `error_email` | customer/customer | E-Mail Address does not appear to be valid! |
| `error_telephone` | customer/customer | Telephone must be between 3 and 32 characters! |
| `error_password` | customer/customer | Password must contain a %s and be between %d and 40 characters! |
| `error_password_length` | customer/customer | Password must be between %d and 40 characters! |
| `error_confirm` | customer/customer | Password and password confirmation do not match! |
| `error_address_1` | customer/customer | Address 1 must be between 3 and 128 characters! |
| `error_city` | customer/customer | City must be between 2 and 128 characters! |
| `error_postcode` | customer/customer | Postcode must be between 2 and 10 characters for this country! |
| `error_country` | customer/customer | Please select a country! |
| `error_zone` | customer/customer | Please select a region / state! |
| `error_custom_field` | customer/customer | %s required! |
| `error_default` | customer/customer_group | Warning: This customer group cannot be deleted as it is currently assigned as the default store customer group! |
| `error_store` | customer/customer_group | Warning: This customer group cannot be deleted as it is currently assigned to %s stores! |
| `error_customer` | customer/customer_group | Warning: This customer group cannot be deleted as it is currently assigned to %s customers! |
| `error_exists` | marketing/coupon | Warning: Coupon code is already in use! |
| `error_subject` | marketing/contact | E-Mail Subject required! |
| `error_message` | marketing/contact | E-Mail Message required! |
| `error_email` | marketing/contact | No E-Mail recipients! |

---

## Phụ lục B — Ma trận "ai được làm gì"

| Hành động | access | modify | Ghi chú |
|---|---|---|---|
| Xem danh sách sản phẩm | `catalog/product` | — | |
| Thêm/sửa/xoá/copy/bật-tắt sản phẩm | `catalog/product` | `catalog/product` | |
| Xem báo cáo lượt xem SP | `catalog/product` | — | |
| Xem danh sách đơn | `sale/order` | — | |
| Xoá đơn | `sale/order` | `sale/order` | |
| Tạo số hoá đơn | `sale/order` | `sale/order` | |
| In hoá đơn / phiếu giao | `sale/order` | — | |
| Gọi API sửa đơn | `sale/order` | `sale/order` | |
| Xem/đổi trạng thái return | `sale/returns` | `sale/returns` | |
| Xem/đổi trạng thái subscription | `sale/subscription` | `sale/subscription` | |
| Xem khách hàng | `customer/customer` | — | |
| Thêm/sửa/xoá khách hàng | `customer/customer` | `customer/customer` | |
| Đăng nhập thay khách | `customer/customer` | `customer/customer` | |
| Thêm transaction | `customer/customer` | `customer/customer` | |
| Duyệt GDPR | `customer/gdpr` | `customer/gdpr` | |
| Duyệt tài khoản KH | `customer/customer_approval` | `customer/customer_approval` | |
| Quản lý coupon | `marketing/coupon` | `marketing/coupon` | |
| Gửi newsletter | `marketing/contact` | `marketing/contact` | |
| Dọn security | `common/security` | `common/security` | |
| Xem dashboard | — | — | Miễn kiểm tra |
| Xem widget dashboard | `extension/opencart/dashboard/<code>` | — | |
| Cấu hình widget dashboard | `extension/opencart/dashboard/<code>` | `extension/opencart/dashboard/<code>` | |

---

*Hết tài liệu. Mọi số dòng/định danh trong tài liệu này đều truy vết được về file nguồn trong `upload/admin/`, `upload/system/`, `upload/install/opencart-en-gb.sql` và `.ba/db_schema.json`.*

