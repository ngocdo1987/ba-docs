# 07 — Extension Framework, Event System, Installer/Upgrade, OCMOD, Marketplace, Module/Layout, Cron/Task, API, SSR

> **Phạm vi tài liệu**: Đặc tả nghiệp vụ (BA spec) cho toàn bộ "hạ tầng mở rộng" của OpenCart **5.0.0.0 Alpha** (`define('VERSION', '5.0.0.0 Alpha')`).
> Đây là artifact **duy nhất** mà team rebuild (ngôn ngữ khác) sẽ đọc. Mọi hành vi được mô tả kèm đường dẫn file + số dòng logic để có thể tái tạo chính xác mà **không cần đọc lại PHP**.
>
> **Quy ước**
> - `DIR_*` là hằng số định nghĩa trong `config.php` / `admin/config.php` / `install/index.php`.
> - Bảng DB luôn có prefix `oc_` (cấu hình được, mặc định `oc_`). Tài liệu dùng tên không prefix (`extension`, `event`, …).
> - `route` = chuỗi phân tách bằng `/`, ví dụ `extension/opencart/module/featured`. `route.method` = `extension/opencart/module/featured.save`.
> - "Storefront" = `catalog/`, "Back-office" = `admin/`.
> - Mọi kết luận đều suy ra từ code; chỗ nào code **không** làm (bug/alpha-incomplete) được đánh dấu rõ `⚠ ALPHA GAP`.

---

## 0. Tổng quan kiến trúc hạ tầng mở rộng

### 0.1 Các lớp (layer) và trách nhiệm

| Layer | File | Trách nhiệm |
|---|---|---|
| Autoloader | `system/engine/autoloader.php` | Đăng ký namespace → thư mục; map CamelCase → snake_case |
| Config | `system/engine/config.php` | Nạp `system/config/*.php`, `addPath()` namespace, `get/set/has/load` |
| Registry | `system/engine/registry.php` | DI container đơn giản (key → object) |
| Event | `system/engine/event.php` | Đăng ký + trigger hook theo regex prefix |
| Action | `system/engine/action.php` | Đóng gói `controller[.method]`, thực thi có cache instance |
| Factory | `system/engine/factory.php` | `new` controller/model/library theo route |
| Loader | `system/engine/loader.php` | `controller/model/view/language/library/config/helper/callback` + phát event |
| Proxy | `system/engine/proxy.php` | Bọc model để chèn `model/<route>/before|after` |
| Controller/Model | `system/engine/controller.php`, `model.php` | Base class, magic `__get/__set` lấy service từ Registry |

### 0.2 Boot order (`system/framework.php`) — bắt buộc tái tạo đúng thứ tự

```
1.  Autoloader  → register('Opencart\<APPLICATION>', DIR_APPLICATION)
                → register('Opencart\Extension',     DIR_EXTENSION)
                → register('Opencart\System',        DIR_SYSTEM)
2.  require system/vendor.php   (đăng ký vendor PSR-4 từ DIR_STORAGE/vendor/)
3.  Registry
4.  Config → addPath(DIR_CONFIG) → load('default') → load(strtolower(APPLICATION))
5.  date_default_timezone_set(config.date_timezone)
6.  Log (config.error_filename)
7.  set_error_handler  → throw ErrorException (bỏ qua lỗi bị @ suppress)
8.  set_exception_handler → log nếu error_log; echo nếu error_display; else redirect error_page
9.  Event (registry 'event')
10. Nạp action_event từ config → event->register(trigger, new Action(action), priority)
11. Factory, Loader, Request, Response
12. Nếu không phải CLI: add response_header + CORS headers + no-cache headers + setCompression
13. Nếu config.db_autostart: DB
14. Nếu config.session_autostart: Session + start + setcookie
15. Cache(config.cache_engine, config.cache_expire)
16. Template(config.template_engine) + addPath(DIR_TEMPLATE)
17. Language(config.language_code) + addPath(DIR_LANGUAGE) + load('default')
18. Url(config.site_url)
19. Document
20. error = new Action(config.action_error)
21. Vòng lặp action_pre_action (dừng khi 1 pre-action trả về Action hoặc Exception)
22. route = request.get['route'] ?? config.action_default
23. Nếu route chứa '._' → action = error (chặn gọi method nội bộ)
24. trigger = route; event->trigger('controller/<trigger>/before', [&route, &args])
25. Dispatch loop: action->execute() → nếu trả về Action thì lặp; nếu Exception thì chạy error (1 lần)
26. event->trigger('controller/<trigger>/after', [&route, &args, &output])
27. response->output()
```

**Quy tắc cứng**
- `action_pre_action` **dừng ngay** khi một pre-action trả `Action` (route bị "chiếm quyền") hoặc `Exception`.
- `action_error` chỉ được chạy **một lần** (`$error = ''` sau khi dùng) để tránh vòng lặp vô hạn.
- Route chứa `._` (ví dụ `product/product._save`) bị chặn → luôn trả `error/not_found`.
- `Action::execute()` chặn mọi method bắt đầu bằng `__`.

---

## 1. Mô hình Extension (Extension Model)

### 1.1 Định nghĩa

**Extension** = một gói phần mềm mở rộng, được nhận diện bởi bộ ba `(extension, type, code)`:

| Trường | Ý nghĩa | Ví dụ |
|---|---|---|
| `extension` | **Vendor / package** (thư mục gốc trong `DIR_EXTENSION`) | `opencart` |
| `type` | **Loại chức năng** | `payment`, `module`, … |
| `code` | **Định danh extension trong loại** | `cod`, `featured` |

→ **Naming convention đầy đủ**: `type/code` khi nói về extension, nhưng **route đầy đủ** luôn là `extension/<vendor>/<type>/<code>`.

Ví dụ: payment COD = vendor `opencart`, type `payment`, code `cod` → route `extension/opencart/payment/cod`.

### 1.2 Danh sách `type` hợp lệ

**Nhóm có controller danh sách trong admin** (`admin/controller/extension/<type>.php` — 15 loại):

| `type` | Controller danh sách | Setting prefix | Ghi chú |
|---|---|---|---|
| `analytics` | `extension/analytics.php` | `analytics_<code>_` | Có multi-store; cấu hình theo `store_id` |
| `captcha` | `extension/captcha.php` | `captcha_<code>_` | Có `config_captcha` = captcha mặc định |
| `currency` | `extension/currency.php` | `currency_<code>_` | Có `config_currency_engine` |
| `dashboard` | `extension/dashboard.php` | `dashboard_<code>_` | Có `_width`, `_sort_order` |
| `feed` | `extension/feed.php` | `feed_<code>_` | |
| `fraud` | `extension/fraud.php` | `fraud_<code>_` | |
| `language` | `extension/language.php` | `language_<code>_` | Uninstall chặn nếu là `config_language_admin` |
| `marketplace` | `extension/marketplace.php` | `language_<code>_` ⚠ (bug: dùng nhầm prefix `language_`) | |
| `module` | `extension/module.php` | `module_<code>_` | **Đặc biệt**: có instance (bảng `module`) |
| `other` | `extension/other.php` | `other_<code>_` | |
| `payment` | `extension/payment.php` | `payment_<code>_` | |
| `report` | `extension/report.php` | `report_<code>_` | |
| `shipping` | `extension/shipping.php` | `shipping_<code>_` | |
| `theme` | `extension/theme.php` | `theme_<code>_` | Có multi-store |
| `total` | `extension/total.php` | `total_<code>_` | Có `_sort_order` |

**Nhóm có thư mục nhưng KHÔNG có controller danh sách** (⚠ ALPHA GAP — không thể cài qua UI):
- `api` — `extension/opencart/admin/controller/api/coupon.php`, `extension/opencart/catalog/controller/api/{coupon,reward}.php`
- `task` — `extension/opencart/admin/controller/task/product_viewed.php`
- `promotion` — không có thư mục; chỉ có controller `marketplace/promotion` (khác khái niệm)
- `checkout` — `extension/opencart/catalog/controller/checkout/{coupon,reward,shipping}.php` là helper cho total, **không phải type**

**Type có trong seed data** (`oc_extension`): `currency, module, payment, shipping, theme, total, dashboard, report`.

### 1.3 Layout file của một extension

```
extension/<vendor>/
├── install.json                          ← metadata bắt buộc khi đóng gói .ocmod.zip
├── admin/
│   ├── controller/<type>/<code>.php      ← BẮT BUỘC để cài được (điều kiện validate)
│   ├── controller/<type>/<code>/...      ← sub-controller (không bắt buộc)
│   ├── model/<type>/<code>.php
│   ├── language/en-gb/<type>/<code>.php
│   └── view/template/<type>/<code>.twig
├── catalog/
│   ├── controller/<type>/<code>.php
│   ├── model/<type>/<code>.php
│   ├── language/en-gb/<type>/<code>.php
│   └── view/template/<type>/<code>.twig
└── system/
    ├── config/<type>/<code>.php          ← nạp bằng $this->load->config()
    ├── helper/<name>.php                 ← nạp bằng $this->load->helper('extension/<vendor>/<name>')
    └── library/<Name>.php                ← nạp bằng $this->load->library('extension/<vendor>/<Name>')
```

**Quy tắc namespace (autoloader)**

| Ứng dụng | Namespace đăng ký | Thư mục |
|---|---|---|
| Admin | `Opencart\Admin\Controller\Extension\<Vendor>` | `extension/<vendor>/admin/controller/` |
| Admin | `Opencart\Admin\Model\Extension\<Vendor>` | `extension/<vendor>/admin/model/` |
| Admin | `Opencart\System\Extension\<Vendor>` | `extension/<vendor>/system/` |
| Catalog | `Opencart\Catalog\Controller\Extension\<Vendor>` | `extension/<vendor>/catalog/controller/` |
| Catalog | `Opencart\Catalog\Model\Extension\<Vendor>` | `extension/<vendor>/catalog/model/` |
| Catalog | `Opencart\System\Library\Extension\<Vendor>` | `extension/<vendor>/system/library/` |

⚠ **Bất đối xứng**: admin map `system/` (không có `library`), catalog map `system/library/`. Rebuild nên thống nhất `system/library/` và ghi rõ trong migration guide.

**Công thức chuyển route → class** (`Factory::controller`):
```
class = 'Opencart\' + <Application> + '\Controller\' 
      + str_replace(['_','/'], ['','\\'], ucwords($route, '_/'))
```
Ví dụ: `extension/opencart/module/featured` → `Opencart\Admin\Controller\Extension\Opencart\Module\Featured`.

**Công thức chuyển class → file** (autoloader, non-PSR4):
```
remainder = substr(class, strlen(namespace))
file      = directory
          + strtolower(preg_replace('~([a-z])([A-Z]|[0-9])~', '\1_\2', remainder))
          + '.php'
```
Ví dụ: `...\Extension\Opencart\Module\Featured` với namespace `...\Extension\Opencart` → remainder `\Module\Featured` → `module/featured.php`.

**Đăng ký path runtime** (`catalog/controller/startup/extension.php` + `admin/controller/startup/extension.php`), chạy cho **mọi** record trong `extension_install` (không lọc `status`):
```php
$ext = str_replace(['_','/'], ['','\\'], ucwords($code, '_/'));
autoloader->register('Opencart\<App>\Controller\Extension\' . $ext, DIR_EXTENSION . $code . '/<app>/controller/');
autoloader->register('Opencart\<App>\Model\Extension\'      . $ext, DIR_EXTENSION . $code . '/<app>/model/');
autoloader->register('Opencart\System\Library\Extension\'   . $ext, DIR_EXTENSION . $code . '/<app>/system/library/'); // catalog
autoloader->register('Opencart\System\Extension\'           . $ext, DIR_EXTENSION . $code . '/<app>/system/');         // admin
template->addPath('extension/' . $code, DIR_EXTENSION . $code . '/<app>/view/template/');
language->addPath('extension/' . $code, DIR_EXTENSION . $code . '/<app>/language/');
config->addPath('extension/' . $code,   DIR_EXTENSION . $code . '/system/config/');
```

### 1.4 `install.json` — schema

Đọc bởi `admin/controller/marketplace/installer.php::upload()` và `::getList()`.

```json
{
  "name":        "string (bắt buộc, hiển thị)",
  "description": "string (bắt buộc, HTML bị strip_tags khi upload)",
  "version":     "string",
  "author":      "string",
  "link":        "string (URL)",
  "extension_id":          "int (tùy chọn, id trên marketplace)",
  "extension_download_id": "int (tùy chọn)"
}
```

**Quy tắc đọc**
- File phải nằm ở **root của zip** với tên chính xác `install.json` (`$zip->getFromName('install.json')`).
- Nếu `strlen($content) === 0` → lỗi `error_install` ("Could not find install.json!").
- Nếu `json_decode` fail → lỗi `error_install_invalid` ("Invalid install.json!").
- 8 key `extension_id, extension_download_id, name, description, code, version, author, link` được **fill mặc định `''`** nếu thiếu (không báo lỗi).
- `code` **luôn bị override** bằng `basename($filename, '.ocmod.zip')` — **không** lấy từ `install.json`.
- Khi upload qua UI: `name`/`description` được `strip_tags`; `description` thêm `nl2br`. Khi quét thư mục (`getList`): `name` = `strip_tags`, `description` = `nl2br(strip_tags(...))`.
- **Không có validate độ dài / version format** khi upload dù language file có `error_name`, `error_version`, `error_author`, `error_link` (dead keys).

### 1.5 `install.xml` — KHÔNG tồn tại trong 5.0.0.0 Alpha

`grep` toàn repo: **không** có file/tham chiếu `install.xml`. Xem mục 6.

### 1.6 Lưu trữ settings

**Bảng `setting`**

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `setting_id` | int AI | PK |
| `store_id` | int (def 0) | 0 = default store |
| `code` | varchar(128) | Nhóm setting, **thường = `<type>_<code>`** |
| `key` | varchar(128) | Tên setting, **thường = `<type>_<code>_<field>`** |
| `value` | mediumtext | Chuỗi hoặc JSON |
| `serialized` | tinyint(1) | 1 = `value` là JSON array/object |

**Quy tắc ghi** (`admin/model/setting/setting.php::editSetting`):
```php
editSetting($code, $data, $store_id = 0):
    DELETE FROM setting WHERE store_id = ? AND code = ?
    foreach ($data as $key => $value):
        if (substr($key, 0, strlen($code)) == $code):        // CHỈ key bắt đầu bằng $code
            INSERT INTO setting
                (store_id, code, key, value, serialized)
            VALUES ($store_id, $code, $key,
                    is_array($value) ? json_encode($value) : $value,
                    is_array($value))
```
→ **Key không khớp prefix bị bỏ qua im lặng.**

**Quy tắc đọc**
- `getSettings($store_id)` → `WHERE store_id = ? OR store_id = 0 ORDER BY store_id ASC`. Vì `store_id = 0` được load **sau** (ASC), giá trị của store cụ thể **ghi đè** default → **multi-store override hoạt động đúng**.
- `getSetting($code, $store_id)` → chỉ lấy `store_id` chính xác (không fallback về 0).
- `getValue($key, $store_id)` → trả `''` nếu không có; decode JSON nếu `serialized`.

**Quy ước đặt tên (bắt buộc tuân thủ khi rebuild)**

| Loại | Format | Ví dụ |
|---|---|---|
| Setting của extension | `<type>_<code>_<field>` | `payment_cod_status`, `payment_cod_sort_order`, `payment_cod_geo_zone_id` |
| `code` trong bảng setting | `<type>_<code>` | `payment_cod` |
| Module 1-instance (legacy) | `module_<code>_status` | `module_featured_status` |
| Module nhiều instance | JSON trong `module.setting` | — |
| Marketplace credentials | `opencart_username`, `opencart_secret` (code = `opencart`) | — |
| API mặc định | `config_api_id` | — |

**Xóa settings**: `deleteSettingsByCode($code)` → `DELETE WHERE code = ?` (mọi store). Được gọi tự động trong `Extension::uninstall()` với `code = <type>_<code>`.

### 1.7 Enable / Disable

**Không có cột `status` trong bảng `extension`.** Trạng thái "bật" của extension được suy ra từ:
1. **Có record trong `extension`** = đã cài (installed).
2. **Setting `<type>_<code>_status = 1`** = đang bật (enabled).
3. Với `module`: có ít nhất 1 record trong `module` với `code = <vendor>.<code>` → module đã được "add" instance.

Đọc status trong list controller: `$this->config->get('<type>_' . $code . '_status')`.

⚠ **Hệ quả**: "disable" một extension **không** xóa record `extension`; nó chỉ set setting `..._status = 0` qua form cấu hình của extension đó. Không có API enable/disable chung.

### 1.8 Sort order

- `payment`, `shipping`, `total`, `dashboard`, `report`: có setting `<type>_<code>_sort_order` (int).
- `module`: sort order nằm ở `layout_module.sort_order` (thứ tự hiển thị trong layout), **không** phải setting.
- `event`, `startup`: có cột `sort_order` trong DB.
- `cron`, `ssr`, `task`: **không** có sort order.
- `extension` list trong admin được sort theo `code ASC` (`getExtensionsByType`), riêng `extension/module` sort theo `name ASC` bằng `array_multisort`.

### 1.9 Permissions

**Mô hình**: `user_group.permission` là JSON `{"access": [...routes], "modify": [...routes]}`.

**Kiểm tra** (`Cart\User::hasPermission($type, $route)`):
- Admin: `startup/permission` chặn nếu `!hasPermission('access', $route)` (route đã bỏ `.method`), trừ danh sách `ignore`:
  `common/dashboard, common/login, common/logout, common/forgotten, common/authorize, common/language, error/not_found, error/permission`.
- Mọi action `modify` phải tự kiểm tra: `if (!$this->user->hasPermission('modify', '<route>')) $json['error'] = error_permission;`

**Cấp quyền tự động khi cài extension** (`extension/<type>.php::install()`):
```php
$this->load->model('user/user_group');
$this->model_user_user_group->addPermission($this->user->getGroupId(), 'access', 'extension/<vendor>/<type>/<code>');
$this->model_user_user_group->addPermission($this->user->getGroupId(), 'modify', 'extension/<vendor>/<type>/<code>');
```
`addPermission` đọc JSON hiện tại, `$data[$type][] = $route`, ghi lại (không dedupe → **có thể trùng lặp**).

⚠ **ALPHA GAP**: `uninstall()` **KHÔNG** gọi `removePermission` → quyền bị "rác" sau khi gỡ extension.

---

## 2. Vòng đời Extension (Extension Lifecycle)

### 2.1 Bảng trạng thái

```
                 ┌──────────────┐
   .ocmod.zip ──▶│  DISCOVERED  │  (có file trong DIR_STORAGE/marketplace/, chưa có extension_install)
                 └──────┬───────┘
                        │ upload() / getList() quét thư mục
                        ▼
                 ┌──────────────┐   extension_install.status = 0
                 │   STAGED     │   extension_path = (rỗng)
                 └──────┬───────┘
                        │ installer.install() (theo batch 200 file)
                        ▼
                 ┌──────────────┐   extension_install.status = 1
                 │  FILES_READY │   extension_path = [danh sách path đã tạo]
                 └──────┬───────┘
                        │ extension/<type>.install  (user bấm Install trong tab loại)
                        ▼
                 ┌──────────────┐   INSERT INTO extension (vendor,type,code)
                 │  INSTALLED   │   + user_group permissions
                 └──────┬───────┘   + gọi <route>.install() nếu tồn tại
                        │ form cấu hình → setting <type>_<code>_status = 1
                        ▼
                 ┌──────────────┐
                 │   ENABLED    │
                 └──────┬───────┘
                        │ extension/<type>.uninstall
                        ▼
                 ┌──────────────┐   DELETE FROM extension
                 │ UNINSTALLED  │   DELETE settings code=<type>_<code>
                 └──────┬───────┘   + gọi <route>.uninstall()
                        │ installer.uninstall (xóa file vật lý)
                        ▼
                 ┌──────────────┐   extension_install.status = 0
                 │  FILES_GONE  │   extension_path = (rỗng)
                 └──────┬───────┘
                        │ installer.delete
                        ▼
                 ┌──────────────┐   DELETE extension_install, xóa .ocmod.zip
                 │   DELETED    │
                 └──────────────┘
```

### 2.2 DISCOVER — phát hiện extension có sẵn

**Cơ chế A: quét thư mục** (`extension/<type>.php::getList()`)
```php
$results = oc_directory_read(DIR_EXTENSION, true, '/admin\/controller\/<type>\/.+\.php$/');
// → mọi file .php trong extension/*/admin/controller/<type>/
$available[] = basename($result, '.php');   // chỉ lấy CODE, bỏ vendor!
```
⚠ **Bug thiết kế**: `$available` chỉ chứa `code`, không chứa vendor → nếu 2 vendor cùng có `code = foo` thì so sánh `in_array($extension['code'], $available)` vẫn đúng, nhưng `$extension` (vendor) được suy ra từ `substr($path, 0, strpos($path,'/'))` khi render → **đúng vendor**. Tuy nhiên **auto-uninstall** dùng `code` nên có thể xóa nhầm vendor.

**Đối soát (reconciliation) tự động** — chạy mỗi lần load list:
```php
$extensions = getExtensionsByType($type);
foreach ($extensions as $e):
    if (in_array($e['code'], $available)) $installed[] = $e['code'];
    else uninstall($type, $e['code']);   // ← XÓA record + settings nếu file biến mất
```
→ **Business rule**: file vật lý là "source of truth"; DB record mồ côi sẽ bị dọn.

**Cơ chế B: quét marketplace staging** (`marketplace/installer.php::getList()`)
```php
$files = oc_directory_read(DIR_STORAGE . 'marketplace/', false, '/.+\.ocmod\.zip$/');
foreach ($files as $file):
    $code = basename($file, '.ocmod.zip');
    if (!getInstallByCode($code)):
        mở zip RDONLY → đọc install.json → addInstall([...])
```

### 2.3 UPLOAD — `marketplace/installer.upload` (POST, multipart, có `user_token`)

**Điều kiện tiên quyết**: file `file` trong `request.files`.

| # | Kiểm tra | Lỗi (key => message) |
|---|---|---|
| 1 | `ZipArchive::open($tmp)` phải `=== true` | map mã lỗi: `ER_EXISTS→error_zip_exists`, `ER_INCONS→error_zip_incons`, `ER_INVAL→error_zip_inval`, `ER_MEMORY→error_zip_memory`, `ER_NOENT→error_zip_noent`, `ER_NOZIP→error_zip_nozip`, `ER_OPEN→error_zip_open`, `ER_READ→error_zip_read`, `ER_SEEK→error_zip_seek`, else `error_unknown`. Xóa tmp. `return`. |
| 2 | `oc_validate_length($filename, 5, 128)` | `error_filename` |
| 3 | `substr($filename, -10) === '.ocmod.zip'` | `error_file_type` |
| 4 | `!is_file(DIR_STORAGE.'marketplace/'.$filename)` | `error_file_exists` + `unlink(tmp)` |
| 5 | `files['file']['error'] == UPLOAD_ERR_OK` | `error_upload_<N>` |
| 6 | `!getInstallByCode($code)` | `error_installed` |
| 7 | `move_uploaded_file` → mở zip → `getFromName('install.json')` | `error_install` / `error_install_invalid` / `error_unzip` |

**Ghi DB khi thành công**:
```sql
INSERT INTO extension_install
  (extension_id, extension_download_id, name, description, code, version, author, link, status, date_added)
VALUES (0, 0, :name, :description, :code, :version, :author, :link, 0, NOW());
```
Response: `{"success": "Success: The extension has been uploaded!"}` hoặc `{"error": "..."}`.
⚠ **Lưu ý**: `$json['error']` bị **ghi đè** ở mỗi bước (không tích lũy) → chỉ lỗi cuối cùng được trả.

⚠ **ALPHA GAP**: `installer.index()` sinh link upload `tool/installer.upload` nhưng **không tồn tại** controller `admin/controller/tool/installer.php`. Route đúng là `marketplace/installer.upload`.

### 2.4 INSTALL FILES — `marketplace/installer.install` (GET, batch 200 file/request)

**Tham số**: `extension_install_id` (int), `page` (int, default 1).

**Validate**
| # | Điều kiện | Lỗi |
|---|---|---|
| 1 | `user->hasPermission('modify','marketplace/installer')` | `error_permission` |
| 2 | `getInstall($id)` tồn tại | `error_extension` |
| 3 | `is_file(DIR_STORAGE.'marketplace/'.code.'.ocmod.zip')` | `sprintf(error_file, code.'.ocmod.zip')` |
| 4 | `page == 1` ⇒ `!is_dir(DIR_EXTENSION.code.'/')` | `sprintf(error_directory_exists, code.'/')` |
| 5 | `page > 1` ⇒ `is_dir(DIR_EXTENSION.code.'/')` | `sprintf(error_directory, code.'/')` |

**Giải nén (chunking)**
```
total = zip->numFiles
limit = 200
start = (page-1) * limit
end   = (start > total - limit) ? total : start + limit

for i in [start, end):
    source      = zip->getNameIndex(i)
    destination = str_replace('\\','/', source)
    if '..' in explode('/', destination): continue           // chống path traversal
    if destination starts with 'ocmod/': continue            // BỎ QUA file OCMOD
    path = code . '/' . destination ; base = DIR_EXTENSION ; prefix = ''
    if destination starts with 'image/':                     // ảnh → DIR_IMAGE
        path = destination ; base = substr(DIR_IMAGE, 0, -6)
    if destination starts with 'system/storage/':            // vendor → DIR_STORAGE
        path = substr(destination, 15) ; base = DIR_STORAGE ; prefix = 'system/storage/'

    // tạo từng cấp thư mục, ghi lại path đã tạo
    path_new = ''
    for directory in explode('/', dirname(path)):
        path_new = path_new ? path_new.'/'.directory : directory
        if !is_dir(base.path_new.'/') && mkdir(base.path_new.'/', 0777):
            addPath(extension_install_id, prefix . path_new)

    if source không kết thúc bằng '/':                       // là file
        if !is_file(base.path) && file_put_contents(base.path, zip->getFromIndex(i)) !== false:
            addPath(extension_install_id, prefix . path)
```
**Ghi DB**: mỗi path mới → `INSERT INTO extension_path (extension_install_id, path)`. Sau khi xong batch: `UPDATE extension_install SET status = 1 WHERE extension_install_id = ?` (⚠ set `status=1` **ngay cả khi còn batch tiếp theo**).

**Response**
```json
{
  "text": "Installing files <start> to <end> of <total>",
  "next": "<url tới installer.install&page=N+1>  |  <url tới installer.vendor>"
}
```
`next` dùng `$this->url->link(..., true)` (JS-safe, không escape `&`).

**Quy tắc bảo mật**
- `..` trong path → skip (chống zip-slip).
- Không ghi đè file đã tồn tại (`!is_file`) → extension cài sau **không** ghi đè file của extension trước.
- `ocmod/` bị bỏ qua hoàn toàn.

### 2.5 VENDOR — `marketplace/installer.vendor`

```php
$this->load->helper('vendor');   // system/helper/vendor.php
oc_generate_vendor();            // sinh lại file autoloader vendor từ DIR_STORAGE/vendor/*/*/composer.json
```
Response `{"success": "..."}`. ⚠ `system/helper/vendor.php` **không tồn tại** trong repo (chỉ có `system/vendor.php`) → route này sẽ throw.

### 2.6 INSTALL (đăng ký extension) — `extension/<type>.install`

**Route**: `extension/<type>.install?extension=<vendor>&code=<code>` (GET, JSON response).

**Chuẩn bị**
```php
$extension = basename(request.get['extension']);   // chống traversal
$code      = basename(request.get['code']);
```

**Validate**
| # | Điều kiện | Lỗi |
|---|---|---|
| 1 | `hasPermission('modify', 'extension/<type>')` | `error_permission` |
| 2 | `is_file(DIR_EXTENSION.$extension.'/admin/controller/<type>/'.$code.'.php')` | `error_extension` |

**Thực thi (đúng thứ tự)**
```
1. model_setting_extension->install($type, $extension, $code)
     → SELECT * FROM extension WHERE type = ?
     → nếu code chưa có trong danh sách: INSERT INTO extension (extension, type, code)
2. model_user_user_group->addPermission(groupId, 'access', 'extension/<vendor>/<type>/<code>')
3. model_user_user_group->addPermission(groupId, 'modify', 'extension/<vendor>/<type>/<code>')
4. autoloader->register(...)  (4 namespace như mục 1.3)
5. template->addPath('extension/<vendor>', DIR_EXTENSION.<vendor>/admin/view/template/)
6. language->addPath('extension/<vendor>', DIR_EXTENSION.<vendor>/admin/language/)
7. config->addPath('extension/<vendor>',   DIR_EXTENSION.<vendor>/system/config/)
8. load->controller('extension/<vendor>/<type>/<code>.install')
     → nếu method không tồn tại: Action::execute trả Exception (bị framework bắt, KHÔNG báo lỗi cho user)
9. $json['success'] = text_success
```
Response: `{"success": "Success: You have modified <type>!"}`.

**Trường hợp đặc biệt — `type = module`**: bước 4-8 giống hệt, **nhưng** không tạo instance. Instance được tạo khi user bấm "Add Module" → `extension/<vendor>/module/<code>.add` → `addModule('<vendor>.<code>', ['name' => heading_title])`.

### 2.7 CONFIGURE

Không có endpoint chung. Mỗi extension tự có:
- `extension/<vendor>/<type>/<code>` (GET) → form, `document->setTitle`, `load->view`.
- `extension/<vendor>/<type>/<code>.save` (POST) → JSON `{success}` hoặc `{error: {field: msg}}`.

**Pattern chuẩn của form save** (ví dụ `featured.save`):
```php
if (!hasPermission('modify', 'extension/<vendor>/<type>/<code>')) $json['error']['warning'] = error_permission;
$required = ['module_id' => 0, 'name' => ''];
$post_info = $this->request->post + $required;
if (!oc_validate_length($post_info['name'], 3, 64)) $json['error']['name'] = error_name;
if (!$json) {
    if (!$post_info['module_id']) $json['module_id'] = addModule('opencart.featured', $post_info);
    else editModule($post_info['module_id'], $post_info);
    $json['success'] = text_success;
}
```

### 2.8 DISABLE

Chỉ là `editSetting('<type>_<code>', ['<type>_<code>_status' => 0], $store_id)`. Không có route riêng.

### 2.9 UNINSTALL (gỡ đăng ký) — `extension/<type>.uninstall`

**Route**: `extension/<type>.uninstall?extension=<vendor>&code=<code>` (GET, JSON).

```
1. if (!hasPermission('modify','extension/<type>')) $json['error'] = error_permission;
2. model_setting_extension->uninstall($type, $code):
     DELETE FROM extension WHERE type = ? AND code = ?
     model_setting_setting->deleteSettingsByCode('<type>_<code>')
        → DELETE FROM setting WHERE code = '<type>_<code>'      (mọi store_id)
3. if ($type === 'module'):
     model_setting_module->deleteModulesByCode('<vendor>.<code>')
        → DELETE FROM module WHERE code = '<vendor>.<code>'
        → model_design_layout->deleteModulesByCode('<vendor>.<code>')
             → DELETE FROM layout_module
               WHERE code = '<vendor>.<code>' OR code LIKE '<vendor>.<code>.%'
4. load->controller('extension/<vendor>/<type>/<code>.uninstall')
5. $json['success'] = text_success
```
**Điều kiện chặn đặc biệt**
- `type = language`: nếu bất kỳ language nào của extension này có `code == config_language_admin` → `error_default` ("Default extension could not be uninstalled or deleted!").

⚠ **KHÔNG** xóa: `user_group.permission`, `event` records, `startup` records, `cron` records, `ssr` records, `extension_install`/`extension_path`. Các bước đó thuộc `marketplace/installer.uninstall`.

### 2.10 UNINSTALL FILES — `marketplace/installer.uninstall`

**Validate**
| # | Điều kiện | Lỗi |
|---|---|---|
| 1 | `hasPermission('modify','marketplace/installer')` | `error_permission` |
| 2 | `getInstall($id)` tồn tại | `error_extension` |
| 3 | `code != 'opencart'` | `error_default` |
| 4 | `getTotalExtensionsByExtension($code) == 0` | `sprintf(error_uninstall, total)` — "There are %s extensions that need to be uninstalled before this extension can be safely removed!" |

**Thực thi**
```
1. oc_directory_delete(DIR_EXTENSION . code . '/')          // xóa toàn bộ thư mục extension
2. paths = getPathsByExtensionInstallId(id) ; rsort(paths)   // sắp xếp GIẢM dần để xóa con trước
3. for path in paths:
     target = ''
     if path starts 'image/':          target = DIR_IMAGE . substr(path, 6)
     if path starts 'system/storage/':  target = DIR_STORAGE . substr(path, 15)
     if getTotalPaths(path) < 2:      // refcount: chỉ xóa nếu không extension khác dùng
         if is_file(target) unlink(target)
         if is_dir(target)  rmdir(target)
     deletePath(extension_path_id)
4. editStatus(id, false)             // extension_install.status = 0
5. next = url('marketplace/installer.vendor')
```
**Business rule refcount**: `getTotalPaths($path)` = `COUNT(*) FROM extension_path WHERE path LIKE ?`. Nếu ≥ 2 → có extension khác cũng tạo path này → **không xóa** (chia sẻ file an toàn).

⚠ `LIKE` không có `%` → thực chất là so sánh **bằng** (LIKE exact). Chỉ đếm path trùng khít.

### 2.11 DELETE — `marketplace/installer.delete`

```
1. hasPermission('modify','marketplace/installer')
2. getInstall(id) tồn tại, code != 'opencart'
3. oc_file_delete(DIR_STORAGE.'marketplace/'.code.'.ocmod.zip')
4. deleteInstall(id)   → DELETE FROM extension_install WHERE extension_install_id = ?
```
⚠ **KHÔNG** xóa `extension_path` → orphan rows.

### 2.12 UPGRADE extension

**Không có cơ chế upgrade in-place cho extension.** Quy trình thực tế:
1. `installer.delete` (xóa zip + record) — nhưng phải `uninstall` files trước.
2. Upload zip phiên bản mới.
3. `installer.install` → `extension/<type>.install`.

⚠ Vì `installer.install` **không ghi đè file đã tồn tại** (`!is_file`), upgrade chỉ hoạt động nếu đã `uninstall` files trước đó.

### 2.13 Bảng tổng hợp DB writes theo hành động

| Hành động | INSERT | UPDATE | DELETE |
|---|---|---|---|
| `installer.upload` | `extension_install` | — | — |
| `installer.install` (mỗi batch) | `extension_path` (n lần) | `extension_install.status = 1` | — |
| `extension/<type>.install` | `extension` (nếu chưa có) | `user_group.permission` | — |
| `extension/<type>.save` | `setting` | — | `setting` (cùng code+store) |
| `module.add` | `module` | — | — |
| `module.save` | — | `module` | — |
| `extension/<type>.uninstall` | — | — | `extension`, `setting`, (`module` + `layout_module` nếu module) |
| `installer.uninstall` | — | `extension_install.status = 0` | `extension_path` (từng row) |
| `installer.delete` | — | — | `extension_install` |
| `design/layout.save` | `layout`, `layout_route`, `layout_module` | `layout` | `layout_route`, `layout_module` (khi edit) |

---

## 3. Event System

### 3.1 Bảng `event`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `event_id` | int AI | PK |
| `code` | varchar(128) | Mã logic (dùng để `deleteEventByCode`, `editStatusByCode`) |
| `description` | text | Mô tả |
| `trigger` | text | Chuỗi trigger, hỗ trợ `*` và `?` |
| `action` | text | Route thực thi, ví dụ `event/product.addProduct` |
| `status` | tinyint(1) def 0 | 1 = bật |
| `sort_order` | int(3) def 1 | **priority**, nhỏ chạy trước |

**Không có UNIQUE index** trên `(code, trigger, action)` → có thể trùng.

### 3.2 Cú pháp trigger & matching

**Công thức matching** (`Event::trigger`):
```php
preg_match(
  '/^' . str_replace(['\*', '\?'], ['.*', '.'], preg_quote($trigger, '/')) . '/',
  $event
)
```

Phân rã:
1. `preg_quote($trigger, '/')` → escape mọi ký tự regex đặc biệt. `*` → `\*`, `?` → `\?`.
2. `str_replace` biến `\*` → `.*` (bất kỳ chuỗi, kể cả rỗng) và `\?` → `.` (đúng 1 ký tự bất kỳ).
3. Bọc `^...` — **chỉ neo đầu**, KHÔNG có `$` ở cuối.

**Hệ quả quan trọng (phải tái tạo đúng)**
| Trigger đăng ký | Event | Khớp? | Lý do |
|---|---|---|---|
| `controller/*/before` | `controller/product/product/before` | ✅ | `.*` khớp `product/product` |
| `controller/product/*/before` | `controller/product/product/before` | ✅ | |
| `controller/product/product/before` | `controller/product/product/before` | ✅ | |
| `controller/product/product/before` | `controller/product/product/beforeX` | ✅ | **không có `$`** → prefix match |
| `catalog/model/account/customer.addCustomer/after` | `catalog/model/account/customer.addCustomer/after` | ✅ | |
| `model/account/customer.addCustomer/after` | `catalog/model/account/customer.addCustomer/after` | ❌ | thiếu prefix `catalog/` |
| `controller/*/before` | `model/x/y/before` | ❌ | prefix `controller/` không khớp |
| `?` (1 ký tự) | `controller/a/before` | ✅ | `.` khớp `a` |

⚠ **Cạm bẫy**: trigger chứa `/` không bị escape (không phải ký tự đặc biệt) → an toàn. Trigger chứa `.` bị `preg_quote` escape thành `\.` → khớp literal `.` (đúng như mong đợi cho `route.method`).

### 3.3 Priority ordering

```php
public function register(string $trigger, Action $action, int $priority = 0): void {
    $this->data[] = ['trigger'=>$trigger,'action'=>$action,'priority'=>$priority];
    $sort_order = [];
    foreach ($this->data as $key => $value) $sort_order[$key] = $value['priority'];
    array_multisort($sort_order, SORT_ASC, $this->data);
}
```
- **Sắp xếp lại toàn bộ mảng sau MỖI lần register** → O(n² log n) nhưng đơn giản.
- `SORT_ASC` → priority **nhỏ chạy trước**.
- PHP ≥ 8.0 sort **stable** → cùng priority giữ nguyên thứ tự đăng ký.
- Priority mặc định `0` cho `Event::register`, `1` cho cột DB `sort_order` default.

**Priority trong config tĩnh** (`system/config/catalog.php`):
```php
'controller/*/before' => [0 => 'event/language.before'],
'controller/*/after'  => [0 => 'event/language.after'],
'view/*/before'       => [500 => 'event/theme', 998 => 'event/language.template'],
'language/*/after'    => [0 => 'startup/language.after', 1 => 'event/translation'],
```
Admin:
```php
'controller/*/before' => [0 => 'event/language.before'],
'controller/*/after'  => [0 => 'event/language.after'],
'view/*/before'       => [999 => 'event/language.template'],
'language/*/after'    => [0 => 'startup/language.after'],
```

### 3.4 Register / Unregister / Clear API

```php
register(string $trigger, Action $action, int $priority = 0): void
trigger(string $event, array $args = []): mixed        // LUÔN trả về ''
unregister(string $trigger, string $route): void       // khớp CHÍNH XÁC cả trigger và action->getId()
clear(string $trigger): void                           // khớp CHÍNH XÁC trigger
```
- `unregister` **không** hỗ trợ wildcard: `$trigger == $value['trigger']` là so sánh chuỗi.
- `trigger` **bỏ qua** giá trị trả về của handler; luôn `return ''`.
- `trigger` **không** bắt exception → một handler throw sẽ **làm sập toàn bộ request** (exception handler toàn cục bắt).

### 3.5 Đăng ký từ DB (`startup/event`)

**Admin** (`admin/controller/startup/event.php`):
```php
$results = model_setting_event->getEvents();          // KHÔNG filter status
foreach ($results as $result):
    if (!$result['status']) continue;                 // ← CÓ kiểm tra status
    $part = explode('/', $result['trigger']);
    if ($part[0] === 'admin')  { array_shift($part); register(implode('/',$part), new Action($result['action']), $result['sort_order']); }
    if ($part[0] === 'system') { register($result['trigger'],        new Action($result['action']), $result['sort_order']); }
```

**Catalog** (`catalog/controller/startup/event.php`):
```php
$results = model_setting_event->getEvents();
foreach ($results as $result):
    // ⚠ ALPHA GAP: KHÔNG có if (!$result['status']) continue;
    $part = explode('/', $result['trigger']);
    if ($part[0] === 'catalog') { array_shift($part); register(implode('/',$part), new Action($result['action']), $result['sort_order']); }
    if ($part[0] === 'system')  { register($result['trigger'],        new Action($result['action']), $result['sort_order']); }
```

**Quy tắc namespace trigger theo ứng dụng**

| Ứng dụng | Trigger trong DB | Trigger đăng ký runtime |
|---|---|---|
| Catalog | `catalog/...` | bỏ prefix `catalog/` |
| Catalog | `system/...` | giữ nguyên `system/...` |
| Catalog | `admin/...` | **bỏ qua** |
| Admin | `admin/...` | bỏ prefix `admin/` |
| Admin | `system/...` | giữ nguyên |
| Admin | `catalog/...` | **bỏ qua** |

→ **Business rule**: một event chỉ chạy ở đúng một ứng dụng, trừ khi trigger bắt đầu bằng `system/` (chạy ở cả hai).

⚠ **Catalog bug**: event `status = 0` vẫn được đăng ký → **không thể tắt event ở storefront** trong alpha. Rebuild PHẢI thêm check `status`.

### 3.6 Các trigger chuẩn do framework phát

| Trigger | Tham số (theo thứ tự) | Nơi phát | Có thể sửa gì |
|---|---|---|---|
| `controller/<route>/before` | `&$route, &$args` | `Loader::controller`, `framework.php` | đổi route, đổi args |
| `controller/<route>/after` | `&$route, &$args, &$output` | `Loader::controller`, `framework.php` | đổi output cuối cùng |
| `model/<route>.<method>/before` | `&$route, &$args` | `Loader::callback` | **đổi route/method được gọi**, đổi args |
| `model/<route>.<method>/after` | `&$route, &$args, &$output` | `Loader::callback` | đổi output trả về |
| `view/<route>/before` | `&$route, &$data, &$code, &$output` | `Loader::view` | đổi template, data, code; **set `$output` để bỏ qua render** |
| `view/<route>/after` | `&$route, &$data, &$output` | `Loader::view` | đổi HTML cuối |
| `language/<route>/before` | `&$route, &$prefix, &$code` | `Loader::language` | đổi file ngôn ngữ |
| `language/<route>/after` | `&$route, &$prefix, &$code, &$output` | `Loader::language` | đổi mảng language |
| `config/<route>/before` | `&$route` | `Loader::config` | đổi file config |
| `config/<route>/after` | `&$route, &$output` | `Loader::config` | đổi mảng config |

### 3.7 Before/After semantics & truyền tham số by reference

**Cơ chế then chốt**: PHP spread `...$args` **giữ nguyên reference** nếu phần tử mảng là reference. Vì vậy:
```php
$this->event->trigger('controller/'.$trigger.'/before', [&$route, &$args]);
```
→ handler khai báo `function before(string &$route, array &$args)` sẽ **sửa trực tiếp** biến của caller.

**Hệ quả nghiệp vụ**:
- **Đổi route**: handler set `$route = 'other/route'` trong `controller/<x>/before`. ⚠ Nhưng `Loader::controller` **đã resolve** `$controller`/`$method` **trước** khi trigger → đổi `$route` **không** đổi controller được gọi. Chỉ đổi `$args` là có tác dụng.
  - Ngoại lệ: `framework.php` trigger `controller/<trigger>/before` **trước** khi tạo `Action($route)` → đổi `$route` **có** tác dụng (đổi trang).
- **Đổi args**: hoàn toàn có tác dụng — đây là cách phổ biến để inject dữ liệu.
- **Đổi output**: `controller/<x>/after` nhận `&$output`; handler set `$output = ...` → response cuối bị thay.
- **Chặn render view**: `view/<x>/before` — nếu handler set `$output` khác rỗng, `Loader::view` **bỏ qua** `template->render()`:
  ```php
  if (!$output) { $output = $this->template->render($route, $data, $code); }
  ```
  ⚠ "chỉ event CUỐI được set output" theo comment code, nhưng thực tế **event đầu tiên** set output sẽ chặn các event sau ghi đè? Không — mọi event sau vẫn chạy và có thể ghi đè `$output`. Comment gây nhầm.
- **Đổi model method**: `model/<route>.<method>/before` — handler set `$route = 'other/model.method'` → `Loader::callback` tính lại `$model`/`$method` từ `$route` → **gọi model khác**. Đây là hook mạnh nhất.

### 3.8 Ví dụ event có sẵn trong seed data

```sql
-- Activity log
('activity.customer.add', 'catalog/model/account/customer.addCustomer/after', 'event/activity.addCustomer', 1)
-- Mail
('mail.order', 'catalog/model/checkout/order.addHistory/before', 'mail/order', 1)
-- SSR (Static Site Rendering)
('ssr.product.add', 'admin/model/catalog/product.addProduct/after', 'event/product.addProduct', 1)
-- Statistics
('statistics.review.add', 'catalog/model/catalog/review.addReview/after', 'event/statistics.addReview', 1)
```
Tổng: ~110 event seed, chia 5 nhóm: `activity.*`, `mail.*`, `ssr.*`, `statistics.*`.

### 3.9 Admin UI quản lý event — `marketplace/event`

| Route | Method | Mô tả |
|---|---|---|
| `marketplace/event` | GET | Danh sách + filter `filter_code`, `filter_status`; phân trang |
| `marketplace/event.list` | GET | Chỉ trả HTML list (AJAX) |
| `marketplace/event.enable` | POST `selected[]` | `editStatus(id, true)` |
| `marketplace/event.disable` | POST `selected[]` | `editStatus(id, false)` |
| `marketplace/event.delete` | POST `selected[]` | `deleteEvent(id)` |

**Sắp xếp list**: `ORDER BY code ASC, sort_order ASC`.
**Filter code**: `LCASE(code) LIKE '<lower(filter_code)>'` (⚠ không có `%` → exact match lowercase).
**Phân trang**: `config_pagination_admin` (setting), mặc định trong code fallback 20.

⚠ **Không có form ADD/EDIT event** trong admin UI → event chỉ được tạo bởi extension install hoặc SQL trực tiếp.

---

## 4. Startup System

### 4.1 Bảng `startup`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `startup_id` | int AI | PK |
| `code` | varchar(64) | Mã |
| `description` | text | Mô tả |
| `action` | text | Route, **phải có prefix `admin/` hoặc `catalog/`** |
| `status` | tinyint(1) def 0 | 1 = bật |
| `sort_order` | int(3) def 0 | Thứ tự |

### 4.2 Hai tầng startup

**Tầng 1 — `action_pre_action` (config tĩnh, `system/config/<app>.php`)**
Chạy trong `framework.php` **trước** khi dispatch route. Đây là tầng "bootstrap" cứng.

Catalog:
```
startup/setting → startup/language → startup/session → startup/customer →
startup/currency → startup/tax → startup/application → startup/extension →
startup/startup → startup/error → startup/event → startup/maintenance → startup/authorize
```
Admin:
```
startup/setting → startup/session → startup/language → startup/application →
startup/extension → startup/startup → startup/error → startup/event →
startup/cli → startup/task → startup/login → startup/authorize → startup/permission
```

**Tầng 2 — bảng `startup` (động, do extension cài)**
Được thực thi bởi `startup/startup` (chính nó là pre-action ở vị trí 9/6).

`catalog/controller/startup/startup.php`:
```php
$results = model_setting_startup->getStartups();   // ORDER BY code ASC, sort_order ASC
foreach ($results as $result):
    if (substr($result['action'], 0, 8) === 'catalog/')
        $this->load->controller(substr($result['action'], 8));
```
`admin/controller/startup/startup.php`:
```php
foreach ($results as $result):
    if (substr($result['action'], 0, 6) === 'admin/' && $result['status'])
        $this->load->controller(substr($result['action'], 6));
```

⚠ **Catalog bug**: **không** kiểm tra `$result['status']` → startup `status = 0` vẫn chạy ở storefront.

⚠ **Thứ tự thực tế** = `ORDER BY code ASC, sort_order ASC` → **`code` ưu tiên hơn `sort_order`**. Đây là hành vi bất ngờ; rebuild nên đổi thành `ORDER BY sort_order ASC, code ASC` và ghi rõ trong migration note.

### 4.3 Xử lý lỗi trong pre-action

```php
foreach ($config->get('action_pre_action') as $pre_action) {
    $result = (new Action($pre_action))->execute($registry, $args);
    if ($result instanceof Action) { $action = $result; break; }        // route bị chiếm
    if ($result instanceof Exception) { $action = $error; $error = ''; break; }  // nhảy tới error page
}
```
- Pre-action trả `null`/`void` → tiếp tục.
- Pre-action trả `Action` → **dừng chuỗi**, dispatch sang route đó.
- Pre-action trả `Exception` (bao gồm "Could not load controller") → dispatch `action_error` **một lần**.

### 4.4 `startup/error` — cài error handler runtime

```php
public function index(): void {
    set_error_handler([$this, 'error']);
    set_exception_handler([$this, 'exception']);
}

public function error(int $code, string $message, string $file, int $line): bool {
    if (!(error_reporting() & $code)) return false;   // tôn trọng @
    throw new ErrorException($message, 0, $code, $file, $line);
}

public function exception(object $e): void {
    $message = $e->getMessage() . ' in ' . $e->getFile() . ' on line ' . $e->getLine();
    if ($this->config->get('config_error_log'))     $this->log->write($message);
    if ($this->config->get('config_error_display')) echo $message;
    else { header('Location: ' . $this->config->get('error_page')); exit(); }
}
```
**Business rule**: mọi warning/notice của PHP bị **chuyển thành exception** → fail fast. Không có graceful degradation.

⚠ **Khác biệt key**: `framework.php` dùng `error_log` / `error_display` (từ `system/config/default.php`); `startup/error` dùng `config_error_log` / `config_error_display` (từ bảng `setting`). Hai bộ key khác nhau cho cùng mục đích.

### 4.5 `startup/maintenance` (catalog)

```php
if ($this->config->get('config_maintenance')) {
    $route = request.get['route'] ?? config.action_default;
    $ignore = ['common/language/language', 'common/currency/currency'];
    $user = new Cart\User($registry);
    if (substr($route,0,3) !== 'api' && !in_array($route,$ignore) && !$user->isLogged())
        return new Action('common/maintenance');
}
```
→ **Business rule**: maintenance mode vẫn cho phép: route bắt đầu `api`, 2 route ngôn ngữ/tiền tệ, và **admin đang đăng nhập**.

### 4.6 `startup/api` (catalog) — xem mục 11.

### 4.7 `startup/cli` (admin) — entry point cho task queue

```php
if (php_sapi_name() === 'cli') {
    $argv = request.server['argv'] ?? [];
    array_shift($argv);                       // script path
    $command = array_shift($argv);
    switch ($command) {
        case 'start':  return new Action('marketplace/task.cli', $argv);
        case 'usage':  return new Action('startup/task.usage', $argv);
    }
}
```
→ `php admin/index.php start` chạy task queue.

### 4.8 `startup/task` (admin) — auto-start task queue

```php
public function index(): void {
    if (php_sapi_name() !== 'cli') register_shutdown_function([$this, 'start']);
}

public function start() {
    $task_total = getTotalTasks(['filter_status' => 'processing']);
    if ($task_total) return;                                  // đã có worker chạy
    if (Windows) { popen('start /B php ' . DIR_APPLICATION . 'index.php start', 'r'); ... pclose(); }
    else shell_exec('php ' . DIR_APPLICATION . 'index.php start > /dev/null 2>&1 &');
}
```
**Business rule**: **chỉ 1 worker** tại một thời điểm (guard bằng `status = 'processing'`). Khởi động ở **shutdown** của mỗi request admin (không phải CLI) → task được xử lý gần như ngay sau khi có request tạo task.

### 4.9 `startup/login` (admin) — 2 lớp kiểm tra

```
1. Nếu !user->isLogged() và route ∉ [common/login, common/forgotten, common/language, common/authorize, cron/cron]
   → Action('common/login')
2. Nếu route ∉ [common/login, common/logout, common/forgotten, common/language,
                 common/authorize, cron/cron, error/not_found, error/permission]
   và (!request.get['user_token'] || !session.data['user_token'] || request.get['user_token'] != session.data['user_token'])
   → Action('common/login')
```
→ **CSRF protection** qua `user_token` so sánh session.

### 4.10 `startup/authorize` (admin) — 2FA

Tương tự catalog: nếu `config_2fa` và đã login, kiểm tra token trong cookie `user_authorize`; nếu không hợp lệ → `common/authorize` hoặc `common/authorize.reset` (> 2 lần sai).

---

## 5. SSR (Static Site Rendering) System

### 5.1 Mục đích

SSR = **sinh trước dữ liệu catalog thành file JSON tĩnh** để storefront đọc trực tiếp (giảm query DB). Đây **không phải** server-side rendering HTML; nó là **static data generation**.

### 5.2 Bảng `ssr`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `ssr_id` | int AI | PK |
| `code` | varchar(64) | Mã entity (`article`, `banner`, `category`, …) |
| `description` | text | Mô tả |
| `action` | text | Route task, **luôn dạng `task/catalog/<code>`** |
| `status` | tinyint(1) def 0 | 1 = bật |
| `date_modified` | datetime | Lần chạy gần nhất (`editSsr` chỉ update cột này) |

### 5.3 Seed data (một phần)

```sql
('article',        'Generates article data.',        'task/catalog/article',        1, NOW()),
('banner',         'Generates banner data.',         'task/catalog/banner',         1, NOW()),
('category',       'Generates category data.',       'task/catalog/category',       1, NOW()),
('comment',        'Generates comment data.',        'task/catalog/comment',        1, NOW()),
('country',        'Generates country data.',        'task/catalog/country',        1, NOW()),
('currency',       'Generates currency data.',       'task/catalog/currency',       1, NOW()),
('customer_group', 'Generates customer_group data.', 'task/catalog/customer_group', 1, NOW()),
('filter',         'Generates filter data.',         'task/catalog/filter',         1, NOW()),
('information',    'Generates information data.',    'task/catalog/information',    1, NOW()),
... (product, review, store, tag, tax_rate, topic, translation, weight_class, ...)
```

### 5.4 Cơ chế trigger

**A. Tự động qua event** — mỗi entity có 3 event `ssr.<entity>.{add,edit,delete}` trỏ tới `event/<entity>.<method>`. Ví dụ:
```sql
('ssr.product.add',    'admin/model/catalog/product.addProduct/after',    'event/product.addProduct', 1),
('ssr.product.edit',   'admin/model/catalog/product.editProduct/before',  'event/product.editProduct', 1),
('ssr.product.delete', 'admin/model/catalog/product.deleteProduct/before','event/product.deleteProduct',1)
```
Handler (`admin/controller/event/product.php`) tạo **task** cho từng store:
```php
foreach ($store_ids as $store_id) {
    addTask([
        'code'   => 'product.info.' . $store_id . '.' . $output,   // $output = product_id
        'action' => 'task/catalog/product.info',
        'args'   => ['product_id' => $output, 'store_id' => $store_id]
    ]);
}
```

**B. Thủ công** — `marketplace/ssr.run?ssr_id=<id>&store_id=<id>`:
```php
$task_data = [
    'code'   => 'article.' . $store_id,          // ⚠ hardcode 'article' (bug)
    'action' => $ssr_info['action'],
    'args'   => ['store_id' => $store_id]
];
addTask($task_data);
editSsr($ssr_info['ssr_id']);                     // chỉ update date_modified
```

**C. Hàng loạt** — `common/developer.run` (POST `store_id`, `selected[]` ssr_id):
```php
foreach ($selected as $ssr_id):
    $task_data = ['code' => $ssr_info['code'].'.'.$store_id, 'action' => $ssr_info['action'], 'args' => ['store_id'=>$store_id]];
    addTask(...); editSsr($ssr_id);
```

### 5.5 Output của task SSR

Ví dụ `task/catalog/article.info`:
```php
$directory = DIR_OPENCART . 'shop/' . parse_url($store_info['url'], PHP_URL_HOST) . '/data/article/';
$filename  = 'article-' . $article_id . '.json';
oc_directory_create($directory, 0777);
file_put_contents($directory . $filename, json_encode($article_data));
```
→ **Đường dẫn output**: `shop/<hostname>/data/<entity>/<entity>-<id>.json`
→ Dữ liệu gồm: entity fields + `description` theo **language code** + tags + `comment_total` + dates.

`delete` method xóa file tương ứng.

### 5.6 Admin UI — `marketplace/ssr`

| Route | Method | Mô tả |
|---|---|---|
| `marketplace/ssr` | GET | Danh sách + nút Run |
| `marketplace/ssr.list` | GET | HTML list |
| `marketplace/ssr.run` | GET `ssr_id`, `store_id` | Tạo task |
| `marketplace/ssr.enable` | POST `selected[]` | `editStatus(id, true)` |
| `marketplace/ssr.disable` | POST `selected[]` | `editStatus(id, false)` |
| `marketplace/ssr.delete` | POST `selected[]` | `deleteSsr(id)` |

**Lỗi**: `error_permission`, `error_store`, `error_exists`.

⚠ **ALPHA GAP**: `editSsr($ssr_id)` chỉ `UPDATE ssr SET date_modified = NOW()` — không có cột lưu trạng thái chạy.

---

## 6. OCMOD / Modification System

### 6.1 Kết luận quan trọng: **KHÔNG ĐƯỢC TRIỂN KHAI** trong 5.0.0.0 Alpha

Bằng chứng (đã kiểm tra toàn repo, loại trừ `system/storage/vendor/`):
1. **Không có** `admin/controller/marketplace/modification.php`.
2. **Không có** `admin/model/setting/modification.php` hay `admin/model/design/modification.php`.
3. **Không có** class nào tên `Modification`, `Ocmod`, `Xml` để parse `<modification>`.
4. `grep -rn "modification"` chỉ trả về:
   - `install/controller/upgrade/upgrade_2.php:161` — comment "Clear all modification files"
   - `install/controller/upgrade/upgrade_18.php:309` — seed **menu entry** `code=modification, route=marketplace/modification` (route không tồn tại → menu chết)
   - `admin/language/fr-fr/marketplace/modification.php` — file dịch còn sót
   - `system/helper/db_schema.php` — định nghĩa bảng `modification`
5. `admin/controller/marketplace/installer.php` **chủ động bỏ qua** thư mục `ocmod/` trong zip:
   ```php
   // OCMOD files should not be copied across
   if (substr($destination, 0, 6) == 'ocmod/') continue;
   ```
6. Language file `marketplace/installer.php` có key `text_xml = 'Install OCMOD files'` nhưng **không được dùng ở đâu**.
7. Không có bước "apply modification" nào trong `framework.php`, autoloader, hay template engine.

### 6.2 Bảng `modification` (schema còn lại, không có code sử dụng)

| Cột | Kiểu | Ý nghĩa (theo thiết kế 3.x) |
|---|---|---|
| `modification_id` | int AI | PK |
| `extension_install_id` | int | FK → `extension_install` |
| `name` | varchar(64) | Tên modification |
| `description` | text | Mô tả |
| `code` | varchar(64) | Mã |
| `author` | varchar(64) | Tác giả |
| `version` | varchar(32) | Phiên bản |
| `link` | varchar(255) | URL |
| `xml` | mediumtext | Nội dung XML gốc |
| `status` | tinyint(1) def 0 | 1 = áp dụng |
| `date_added` | datetime | |

### 6.3 Đặc tả XML OCMOD (theo thiết kế 3.x — dùng làm **reference cho rebuild**)

Vì 5.0 alpha không có code, đây là schema **kế thừa** cần quyết định: **hoặc** bỏ hẳn, **hoặc** implement lại đúng như 3.x.

```xml
<?xml version="1.0" encoding="utf-8"?>
<modification>
  <!-- metadata (tùy chọn, chỉ dùng khi import) -->
  <name>My Modification</name>
  <code>my_modification</code>
  <version>1.0</version>
  <author>Author</author>
  <link>https://example.com</link>

  <!-- một hoặc nhiều file đích -->
  <file path="admin/controller/common/header.php">
    <!-- một hoặc nhiều operation, áp dụng tuần tự -->
    <operation>
      <search><![CDATA[ $data['heading_title'] = ...; ]]></search>
      <add position="after"><![CDATA[ $data['my_var'] = 1; ]]></add>
    </operation>
    <operation error="skip">
      <search><![CDATA[ foo(); ]]></search>
      <add position="before"><![CDATA[ bar(); ]]></add>
    </operation>
  </file>

  <file path="catalog/view/template/common/header.twig">
    <operation>
      <search><![CDATA[<div id="logo">]]></search>
      <add position="replace"><![CDATA[<div id="logo" class="x">]]></add>
    </operation>
  </file>
</modification>
```

**Ngữ nghĩa các thuộc tính (3.x)**
| Thuộc tính | Giá trị | Ý nghĩa |
|---|---|---|
| `<file path>` | đường dẫn **tương đối từ DIR_OPENCART** | file đích. Hỗ trợ wildcard `*` ở 3.x (ví dụ `admin/controller/*.php`) |
| `<operation position>` | `before` (default) | chèn `add` ngay trước `search` |
| | `after` | chèn ngay sau `search` |
| | `replace` | thay `search` bằng `add` |
| `<operation error>` | `skip` (default) | nếu `search` không tìm thấy → bỏ qua operation |
| | `log` | ghi log |
| | `abort` | dừng áp dụng modification này |
| `<search>` | chuỗi (thường CDATA) | có thể có nhiều `<search>` → phải khớp **tuần tự** (multi-line match) |
| `<add>` | chuỗi (thường CDATA) | nội dung chèn |

**Thứ tự áp dụng (3.x)**: sort theo `modification_id ASC` (thứ tự cài), rồi theo thứ tự `<file>` và `<operation>` trong XML.

**Cơ chế cache (3.x)**: sau khi áp dụng, ghi file đã patch vào `DIR_MODIFICATION` (tương đương `DIR_STORAGE/modification/`), và **autoloader ưu tiên đọc file trong cache** trước file gốc. Xóa cache = xóa thư mục.

**Uninstall restore (3.x)**: xóa modification record + xóa toàn bộ cache modification → file gốc **không bao giờ bị sửa** (chỉ file cache bị sửa) → "restore" = rebuild cache.

### 6.4 Khuyến nghị cho rebuild

| Phương án | Ưu | Nhược |
|---|---|---|
| **A. Bỏ OCMOD**, dùng event + template override + extension thuần | An toàn, không patch code, phù hợp ngôn ngữ mới (không có "file PHP để patch") | Mất tương thích extension 3.x |
| **B. Implement OCMOD "ảo"**: chỉ hỗ trợ `<file>` trỏ tới template (`.twig`/`.html`) và patch **in-memory** trước khi render | Không sửa file, an toàn | Giới hạn phạm vi |
| **C. Implement đầy đủ như 3.x** | Tương thích tối đa | Rủi ro cao, khó với ngôn ngữ biên dịch |

→ **Đề xuất**: chọn **A** cho 5.x, giữ bảng `modification` ở trạng thái "reserved" và **ẩn menu** `marketplace/modification` (hiện đang là menu chết trong seed data).

---

## 7. Marketplace

### 7.1 Cấu hình

| Setting key | Ý nghĩa |
|---|---|
| `opencart_username` | Username trên opencart.com |
| `opencart_secret` | Secret key để ký HMAC |

Lưu qua `marketplace/api.save` → `editSetting('opencart', ['opencart_username'=>..., 'opencart_secret'=>...])`.
**Validate**: `error_permission`, `error_username`, `error_secret` (chỉ kiểm tra khác rỗng).
**Constant**: `OPENCART_SERVER = 'https://www.opencart.com/'` (định nghĩa trong `admin/config.php`).

⚠ `marketplace/marketplace` kiểm tra `error_api` nếu thiếu username/secret; nhưng `marketplace/api.save` **không** kiểm tra độ dài/format.

### 7.2 Giao thức ký (signature)

**Công thức chung**:
```
string = <api route> + "\n" + <các tham số, mỗi cái 1 dòng> + "\n"
signature = base64_encode(hash_hmac('sha1', string, secret, true))
url_param = rawurlencode(signature)
```

**Từng endpoint**

| Endpoint | Chuỗi ký (`\n`-separated) |
|---|---|
| `marketplace/list` | `api/marketplace/list`, username, HTTP_HOST, VERSION, time |
| `marketplace/info` | `api/marketplace/info`, username, HTTP_HOST, VERSION, extension_id, time |
| `marketplace/purchase` | `api/marketplace/purchase`, username, HTTP_HOST, VERSION, extension_id, pin, time |
| `marketplace/download` | `api/marketplace/download`, username, HTTP_HOST, VERSION, extension_id, extension_download_id, time |
| `marketplace/addcomment` | `api/marketplace/addcomment`, **urlencode(username)**, HTTP_HOST, **urlencode(VERSION)**, extension_id, parent_id, **urlencode(base64_encode(comment))**, time |

⚠ **Bất đối xứng**: 4 endpoint đầu dùng raw username/VERSION; `addcomment` dùng `urlencode()`. Phải tái tạo chính xác.

**Request**: `POST` tới `OPENCART_SERVER . 'index.php?route=<api route>&username=&domain=&version=&time=&signature=&<filters>`.
`CURLOPT_RETURNTRANSFER=true, FOLLOWLOCATION=true, FORBID_REUSE=true, FRESH_CONNECT=true`.

**Xử lý response**: nếu HTTP 200 → `json_decode`; ngược lại → `[]` (không báo lỗi mạng).

### 7.3 Danh sách extension — `marketplace/marketplace.getList`

**Filter** (whitelist `array_intersect_key`):
`filter_search, filter_category, filter_license, filter_rating, filter_member_type, filter_member, sort, page`

**Giá trị hợp lệ**
- `filter_category`: `''` (all), `theme`, `marketplace`, `language`, `payment`, `shipping`, `module`, `total`, `feed`, `report`, `other`
- `filter_license`: `''` (all), `recommended`, `free`, `paid`, `purchased`
- `sort`: `date_modified` (default), `date_added`, `rating`, `name`, `price`

**Response mong đợi** (từ server):
```json
{
  "extension_total": 123,
  "promotions": [ { "extension_id": 1, "name": "...", "banner": "..." } ],
  "extensions": [ { "extension_id": 1, "name": "...", "image": "...", "price": "...", "rating": 4.5,
                    "rating_total": 10, "downloaded": 100, "date_modified": "..." } ]
}
```
**Pagination**: `limit = 12` (hardcode), link `marketing/marketplace.list` ⚠ (route sai — phải là `marketplace/marketplace.list`).

### 7.4 Chi tiết extension — `marketplace/marketplace.info`

Nếu response rỗng hoặc HTTP != 200 → trả `Action('error/not_found')`.

**Dữ liệu lưu vào session** (quan trọng):
```php
if ($response_info['downloads']) $this->session->data['extension_download'][$extension_id] = $response_info['downloads'];
else                             $this->session->data['extension_download'][$extension_id] = [];
```
Mỗi download item có: `extension_download_id, name, filename, date_added, status`.

**Các field hiển thị**: banner, name, description, documentation, price, license, license_period, purchased, compatibility, rating, rating_total, downloaded, sales, date_added, date_modified, member_username, member_image, member_date_added, comment_total, images[] (thumb, popup), downloads[].

### 7.5 Mua — `marketplace/marketplace.purchase` (POST `pin`)

**Validate**: `error_permission`, `error_api` (thiếu config), `error_pin` (thiếu `pin`).
**Ký** với `pin` trong chuỗi. Response `{success}` → set `status = 1` cho **tất cả** download trong session của extension đó. `{error}` → trả lỗi. Không có → `error_purchase`.

### 7.6 Tải — `marketplace/marketplace.download?extension_id&extension_download_id`

**Validate**: `error_permission`.
**Xử lý**:
```php
if (isset($response_info['download'])) {
    if (substr($response_info['filename'], -10) === '.ocmod.zip') {
        // tải file về DIR_STORAGE/marketplace/<filename>
        $handle = fopen(DIR_STORAGE.'marketplace/'.$response_info['filename'], 'w');
        fwrite($handle, file_get_contents($response_info['download']));
        fclose($handle);

        // tạo extension_install
        $extension_data = [
            'extension_id'          => $extension_id,
            'extension_download_id' => $extension_download_id,
            'name'                  => $response_info['name'],
            'description'           => $response_info['description'] ?? '',
            'code'                  => basename($response_info['filename'], '.ocmod.zip'),
            'author'                => $response_info['author'],
            'version'               => $response_info['version'],
            'link'                  => OPENCART_SERVER . 'index.php?route=marketplace/extension.info&extension_id=' . $extension_id
        ];
        $json['extension_install_id'] = addInstall($extension_data);
        $json['success'] = text_success;
    } else {
        $json['redirect'] = $response_info['download'];    // không phải ocmod → redirect trình duyệt
    }
}
```
→ **Business rule**: chỉ file `.ocmod.zip` mới được cài tự động; loại khác redirect để user tự tải.

⚠ **SSRF risk**: `file_get_contents($response_info['download'])` tải URL bất kỳ do server marketplace trả về.

### 7.7 Bình luận

| Route | Mô tả |
|---|---|
| `marketplace/marketplace.comment` | Proxy GET tới `api/marketplace/comment`; render 20 comment/trang; mỗi comment có `reply_total`; nếu > 5 → link `reply&page=2` |
| `marketplace/marketplace.addcomment` | POST `comment`; ký HMAC; POST tới server |
| `marketplace/marketplace.reply` | Proxy GET reply, 5 reply/trang |

### 7.8 Promotion widget — `marketplace/promotion`

```php
$type = request.get['type'] ?? (route bỏ .method, lấy segment cuối);
$promotion = cache->get('promotion.' . $type);
if (!$promotion) {
    GET OPENCART_SERVER . 'index.php?route=api/recommended&type=' . $type . '&version=' . VERSION
    cache->set('promotion.' . $type, $promotion, 3600 * 24);   // 24h
}
```
**Hiển thị**: chỉ extension **chưa có** `extension_install` HOẶC `status = 0`. Nút: Download / Install / Delete.
Được nhúng vào tất cả trang list extension (`$data['promotion'] = $this->load->controller('marketplace/promotion')`).

### 7.9 Version check & upgrade core — `tool/upgrade`

```
index()   : GET OPENCART_SERVER . 'index.php?route=api/upgrade'
            → {version, date_added, log}
            upgrade = version_compare(VERSION, latest, '<')
download(): validate version mới hơn + regex /^(\d+\.\d+\.\d+\.\d+)$/
            tải https://github.com/opencart/opencart/archive/<version>.zip → DIR_DOWNLOAD
install() : mở zip, chỉ copy các entry bắt đầu bằng 'opencart-<version>/upload/install/'
            → DIR_OPENCART
            redirect: HTTP_CATALOG . 'install/index.php?route=upgrade/upgrade_1&version=<v>&admin=<adminDir>'
```
**Lỗi**: `error_permission`, `error_version`, `error_download`, `error_file`, `error_directory` (sprintf path), `error_copy` (sprintf source, destination), `error_unzip`.

---

## 8. Module Rendering (layout → module → controller → view)

### 8.1 Bảng liên quan

**`layout`**: `layout_id` (PK), `name` varchar(64).

**`layout_route`**: `layout_route_id` (PK), `layout_id`, `store_id` (def 0), `route` varchar(64).

**`layout_module`**: `layout_module_id` (PK), `layout_id`, `code` varchar(64), `position` varchar(14), `sort_order` int(3) def 0.

**`module`**: `module_id` (PK), `name` varchar(64), `code` varchar(64), `setting` mediumtext (JSON).

### 8.2 Chọn layout cho một route

`catalog/model/design/layout.php::getLayout($route)`:
```sql
SELECT * FROM layout_route
WHERE '<route>' LIKE `route`
  AND store_id = <config_store_id>
ORDER BY `route` DESC
LIMIT 1
```
→ trả `layout_id` hoặc `0` nếu không khớp.

**Business rule quan trọng**: `route` trong DB là **pattern SQL LIKE**, và so sánh là `'<route thực tế>' LIKE <pattern>`.
- `%` = wildcard nhiều ký tự.
- `_` = wildcard 1 ký tự (⚠ không escape → route có `_` sẽ khớp sai).
- `ORDER BY route DESC` → pattern **dài nhất / "lớn nhất" theo lexicographic** thắng.

**Ví dụ seed**:
| `route` pattern | `layout_id` | Khớp |
|---|---|---|
| `common/home` | 1 | `common/home` |
| `product/product` | 2 | `product/product` |
| `product/category` | 3 | `product/category` |
| `account/%` | 6 | `account/login`, `account/order`, … |
| `information/gdpr` | 6 | |
| `information/information` | 11 | |
| `checkout/%` | 7 | `checkout/cart`, `checkout/checkout`, … |
| `information/contact` | 8 | |
| `information/sitemap` | 9 | |
| `product/manufacturer` | 5 | |
| `product/compare` | 12 | |
| `product/search` | 13 | |
| `cms/topic`, `cms/article` | 14 | |
| `''` (rỗng) | 4 | **mọi route** (default) |

⚠ **Bug tiềm ẩn**: `ORDER BY route DESC` khiến `'product/product'` (dài) thắng `'product/%'`, nhưng `'product/category'` vs `'product/%'`: so sánh ký tự thứ 9 `'c'(99)` vs `'%'(37)` → `'product/category'` > `'product/%'` → đúng. Tuy nhiên `'checkout/%'` vs `'checkout/checkout'` → `'checkout/checkout'` > `'checkout/%'` → cũng đúng. Nhưng nếu có pattern `'a/b'` và `'a/%'` với route `'a/b/c'`: `'a/b'` không khớp (`LIKE 'a/b'` requires exact) → chỉ `'a/%'` khớp. Hợp lý.

### 8.3 Lấy module theo position

`catalog/model/design/layout.php::getModules($layout_id, $position)`:
```sql
SELECT * FROM layout_module
WHERE layout_id = <id> AND position = '<position>'
ORDER BY sort_order
```
⚠ **Không** `ORDER BY sort_order, layout_module_id` → cùng `sort_order` thứ tự không xác định.

### 8.4 Positions hợp lệ

Từ `admin/view/template/design/layout_form.twig` (4 position được render):
| Position | Mô tả |
|---|---|
| `column_left` | Cột trái |
| `content_top` | Trên nội dung chính |
| `content_bottom` | Dưới nội dung chính |
| `column_right` | Cột phải |

⚠ `header` và `footer` **không** phải position của `layout_module` trong alpha (chúng là template tĩnh). Task brief có nhắc `header`/`footer` — trong 5.0 alpha **không tồn tại**; nếu rebuild cần mở rộng, phải thêm vào whitelist.

### 8.5 Định dạng `code` trong `layout_module`

| Format | Ý nghĩa | Ví dụ |
|---|---|---|
| `<vendor>.<module_code>` | Module **1 instance** (setting nằm ở `setting` table: `module_<code>_*`) | `opencart.account` |
| `<vendor>.<module_code>.<module_id>` | Module **nhiều instance** (setting nằm ở `module.setting`) | `opencart.featured.2`, `opencart.banner.1` |

**Parse** (`admin/controller/design/layout.php::form`):
```php
$part = explode('.', $layout_module['code']);
if (!isset($part[2])) {
    // 1-instance: edit link = extension/<vendor>/module/<code>
} else {
    $module_info = getModule((int)$part[2]);
    if ($module_info) { /* edit link = ...&module_id=<id> */ }
    // nếu module không tồn tại → module KHÔNG được hiển thị (bị ẩn khỏi form)
}
```

### 8.6 Render flow (storefront)

```
1. Controller (ví dụ catalog/controller/catalog/product.php) gọi:
     $data['column_left']   = $this->load->controller('common/column_left');
     $data['content_top']   = $this->load->controller('common/content_top');
     $data['content_bottom']= $this->load->controller('common/content_bottom');
     $data['column_right']  = $this->load->controller('common/column_right');
     $data['header']        = $this->load->controller('common/header');
     $data['footer']        = $this->load->controller('common/footer');

2. common/column_left (tương tự cho 3 position còn lại):
     $layout_id = model_design_layout->getLayout($this->request->get['route']);
     if (!$layout_id) $layout_id = $this->config->get('config_layout_id');
     $modules = model_design_layout->getModules($layout_id, 'column_left');
     foreach ($modules as $module):
         $part = explode('.', $module['code']);
         $output = $this->load->controller('extension/' . $part[0] . '/module/' . $part[1], $setting);

3. Route module: extension/<vendor>/module/<code>
   → Factory tạo Opencart\Catalog\Controller\Extension\<Vendor>\Module\<Code>
   → gọi index(array $setting)

4. Module controller trả string HTML (view đã render) hoặc '' (không hiển thị)
```

**Setting truyền vào module**:
- Nếu `code` có 3 phần → `$setting = model_setting_module->getModule($module_id)` (JSON decode).
- Nếu 2 phần → `$setting = $this->config->get('module_<code>_*')` (từ `setting` table).

⚠ **ALPHA GAP**: `catalog/controller/common/column_left.php`, `content_top.php`, `content_bottom.php`, `column_right.php`, `header.php`, `footer.php` **KHÔNG TỒN TẠI** trong repo (chỉ có `cart.php`, `maintenance.php`, `pagination.php`). Các controller này được gọi ở hầu hết controller storefront → **storefront không render được** trong alpha. Rebuild PHẢI tạo 6 controller này.

### 8.7 Module controller contract

```php
public function index(array $setting): string
```
- Trả **string HTML** (thường `$this->load->view('extension/<vendor>/module/<code>', $data)`).
- Trả `''` nếu không có gì để hiển thị (ví dụ `featured` không có product).
- **Không** set response; chỉ return.

**Ví dụ `featured`**:
```php
$data['axis'] = $setting['axis'];
foreach ($setting['product'] as $product_id) { ... }
if ($data['products']) return $this->load->view('extension/opencart/module/featured', $data);
else return '';
```

### 8.8 Module instance management (admin)

| Route | Method | Mô tả |
|---|---|---|
| `extension/module` | GET | Danh sách tất cả module (mọi vendor), sort theo `name` |
| `extension/module.install?extension&code` | GET | Cài |
| `extension/module.uninstall?extension&code` | GET | Gỡ (xóa `module` + `layout_module`) |
| `extension/<vendor>/module/<code>` | GET | Form (có/không `module_id`) |
| `extension/<vendor>/module/<code>.save` | POST | Tạo/sửa instance |
| `extension/<vendor>/module/<code>.add` | GET | Tạo instance nhanh với `name = heading_title` |
| `extension/<vendor>/module/<code>.delete?module_id` | GET | Xóa instance |

**`extension/module.getList` — logic đặc biệt**:
```php
$results = oc_directory_read(DIR_EXTENSION, true, '/admin\/controller\/module\/.+\.php$/');
// → mọi module của mọi vendor
foreach ($results as $result) {
    $extension = substr($path, 0, strpos($path, '/'));   // vendor
    $code      = basename($result, '.php');
    $controller = $this->factory->controller('extension/'.$extension.'/module/'.$code);
    $callable   = [$controller, 'add'];
    $modules    = getModulesByCode($extension.'.'.$code);
    if ($module_data) $status = false;                     // có instance → status hiển thị false
    else              $status = $this->config->get('module_'.$code.'_status');
    'add' => is_callable($callable) ? url(...'.add') : ''  // chỉ hiện nút Add nếu controller có method add()
}
```

### 8.9 Multi-store

- `layout_route.store_id` → layout có thể khác nhau theo store.
- `layout_module` **không** có `store_id` → module gắn theo layout, layout gắn theo store.
- `module.setting` **không** có `store_id` → **cùng một instance dùng chung cho mọi store**.
- Setting của module 1-instance (`module_<code>_*`) **có** `store_id` trong bảng `setting`.

⚠ **Hệ quả**: module nhiều instance **không** hỗ trợ cấu hình khác nhau theo store trong alpha.

### 8.10 Layout admin CRUD

| Route | Method | Mô tả |
|---|---|---|
| `design/layout` | GET | Danh sách (sort `name`, `order` ASC/DESC, phân trang) |
| `design/layout.list` | GET | HTML list |
| `design/layout.form?layout_id` | GET | Form (routes + modules) |
| `design/layout.save` | POST | Tạo/sửa |
| `design/layout.delete` | POST `selected[]` | Xóa |

**`save` validate**:
- `hasPermission('modify','design/layout')` → `error.warning`
- `oc_validate_length($name, 3, 64)` → `error.name`
- `$required = ['layout_id'=>0, 'name'=>'', 'layout_route'=>[], 'layout_module'=>[]]`
- Nếu `layout_id == 0` → `addLayout()`; ngược lại `editLayout()`.
- `editLayout` **xóa toàn bộ** `layout_route` + `layout_module` rồi insert lại (replace-all).

**`delete` validate** (mọi điều kiện đều ghi vào **cùng một** `$json['error']` → chỉ lỗi cuối hiển thị):
| Điều kiện | Lỗi |
|---|---|
| `config_layout_id == layout_id` | `error_default` |
| `getTotalLayoutsByLayoutId` (product) > 0 | `sprintf(error_product, n)` |
| (category) | `sprintf(error_category, n)` |
| (manufacturer) | `sprintf(error_manufacturer, n)` |
| (information) | `sprintf(error_information, n)` |
| (article) | `sprintf(error_article, n)` |
| (topic) | `sprintf(error_topic, n)` |

**`deleteLayout` cascade**: xóa `layout`, `layout_route`, `layout_module`, và set `layout_id = 0` cho product/category/information/article/topic liên quan.

---

## 9. Theme System

### 9.1 Trạng thái thực tế trong alpha

| Thành phần | Trạng thái |
|---|---|
| `theme` table | **KHÔNG tồn tại** trong schema (chỉ có `template`) |
| `catalog/model/design/theme.php::getTheme($route)` | **Có code** nhưng query bảng `theme` **không tồn tại** → sẽ throw SQL error nếu gọi |
| `catalog/controller/event/theme.php` | **Stub**: toàn bộ logic bị comment out |
| `event/theme` trong `view/*/before` (priority 500) | Được đăng ký nhưng handler **không làm gì** |
| `extension/theme` (admin) | Có, quản lý `theme_<code>_status` theo store; `extension/opencart/admin/controller/theme/basic.php` |
| `config_theme` | **Không được đọc ở đâu** trong code |

⚠ **KẾT LUẬN**: Theme system trong 5.0.0.0 Alpha **chưa hoạt động**. Chỉ có 2 cơ chế override thực sự:
1. **Template path namespace** (mục 9.2)
2. **Bảng `template`** (mục 9.3) — có model admin nhưng **chưa có consumer**

### 9.2 Template override resolution (thực tế hoạt động)

**Cơ chế**: `Template::addPath($namespace, $directory)` + `render()` tìm namespace dài nhất khớp prefix của route.

```php
// system/library/template/twig.php::render
$file = $this->directory . $filename . '.twig';       // DIR_TEMPLATE . route . '.twig'
$namespace = '';
foreach (explode('/', $filename) as $part) {
    $namespace = $namespace ? $namespace.'/'.$part : $part;
    if (isset($this->path[$namespace]))
        $file = $this->path[$namespace] . substr($filename, strlen($namespace) + 1) . '.twig';
}
$file = substr($file, strlen($this->root) + 1);        // bỏ web root
```

**Thứ tự ưu tiên** (namespace dài nhất thắng):
```
1. extension/<vendor>  →  DIR_EXTENSION/<vendor>/catalog/view/template/<rest>.twig
2. DIR_TEMPLATE (base) →  catalog/view/template/<route>.twig
```

**Đăng ký namespace**:
- `framework.php`: `$template->addPath(DIR_TEMPLATE)` — 1 tham số → set `$this->directory` (base).
- `startup/extension`: `$template->addPath('extension/<code>', DIR_EXTENSION.<code>.'/catalog/view/template/')`.

**Ví dụ**: `load->view('extension/opencart/module/featured')`:
- namespace `extension` không có → thử `extension/opencart` → **có** → file = `DIR_EXTENSION/opencart/catalog/view/template/module/featured.twig`.

### 9.3 Bảng `template` (DB override — chưa dùng)

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `template_id` | int AI | PK |
| `store_id` | int def 0 | Store |
| `route` | varchar(64) | Route template cần override |
| `code` | mediumtext | **Toàn bộ nội dung template** (Twig source) |
| `status` | tinyint(1) def 0 | 1 = áp dụng |
| `date_added` | datetime | |

**Model admin**: `admin/model/design/template.php` — `addTemplate, editTemplate, editStatus, deleteTemplate, deleteTemplatesByStoreId, getTemplate, getTemplates, getTotalTemplates`.

**Cách sẽ hoạt động** (theo code bị comment trong `catalog/controller/event/theme.php`):
```php
$this->load->model('design/theme');
$theme_info = $this->model_design_theme->getTheme($route, $this->config->get('config_theme'));
if ($theme_info) $code = html_entity_decode($theme_info['code'], ENT_QUOTES, 'UTF-8');
```
→ Nếu `$code` được set, `Loader::view` truyền `$code` xuống `Template::render($route, $data, $code)`; Twig adaptor dùng `ArrayLoader([$file => $code])` thay vì `FilesystemLoader`.

**Rebuild recommendation**: implement đúng cơ chế này — `view/<route>/before` handler tra bảng `template` theo `(route, store_id, status=1)`, nếu có thì set `$code`.

### 9.4 Asset paths (CSS/JS)

| Loại | Đường dẫn | Cách thêm |
|---|---|---|
| CSS admin | `admin/view/stylesheet/*.css` | `$this->document->addStyle('view/stylesheet/x.css')` |
| JS admin | `admin/view/javascript/*.js` | `$this->document->addScript('view/javascript/x.js')` |
| CSS catalog | `catalog/view/stylesheet/*.css` | `$this->document->addStyle('catalog/view/stylesheet/x.css')` |
| JS catalog | `catalog/view/javascript/*.js` | tương tự |
| Ảnh | `image/` (`DIR_IMAGE`) | `$this->model_tool_image->resize()` |
| Ảnh cache | `image/cache/<path>-<w>x<h>.<ext>` | tự sinh |
| Theme extension assets | `extension/<vendor>/catalog/view/{stylesheet,javascript,image}/` | |

⚠ **Không có** cơ chế asset pipeline/versioning/bundling. `document->addStyle/addScript` chỉ dedupe theo `href` (dùng `href` làm key mảng).

### 9.5 SASS

`admin/model/design/sass.php` — **file rỗng** (0 byte). `admin/view/template/design/sass.twig` tồn tại. ⚠ **Chưa implement**.

---

## 10. Cron / Task System

### 10.1 Kiến trúc 2 tầng

```
┌──────────────────────────────────────────────────────────────┐
│ TẦNG 1: CRON (lịch)                                          │
│  Bảng `cron`: code, cycle (minute|day|week), action, status  │
│  Entry point: GET /admin/index.php?route=cron/cron           │
│  (được miễn login + user_token — xem startup/login ignore)   │
└───────────────────────┬──────────────────────────────────────┘
                        │ nếu đến hạn → load->controller(cron.action, ...)
                        ▼
┌──────────────────────────────────────────────────────────────┐
│ TẦNG 2: TASK QUEUE (công việc)                               │
│  Bảng `task`: code, action, args(JSON), status, response     │
│  Worker: php admin/index.php start                           │
│  → marketplace/task.cli                                      │
└──────────────────────────────────────────────────────────────┘
```

### 10.2 Bảng `cron`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `cron_id` | int AI | PK |
| `code` | varchar(128) | Mã |
| `description` | text | Mô tả |
| `cycle` | varchar(12) | `minute` \| `day` \| `week` |
| `action` | text | Route, ví dụ `cron/currency` |
| `status` | tinyint(1) def 0 | 1 = bật |
| `date_added` | datetime | |
| `date_modified` | datetime | **Mốc tính lần chạy kế tiếp** |

**Seed data**:
| code | cycle | action | status |
|---|---|---|---|
| `task` | minute | `cron/task` | **0** |
| `currency` | day | `cron/currency` | 1 |
| `gdpr` | day | `cron/gdpr` | 1 |
| `subscription` | day | `cron/subscription` | 0 |
| `backup` | day | `cron/backup` | 0 |
| `notification` | week | `cron/notification` | 0 |

### 10.3 Điều kiện chạy cron

`admin/controller/cron/cron.php`:
```php
$time = time();
$results = model_setting_cron->getCrons();          // ORDER BY code ASC
foreach ($results as $result) {
    if ($result['status']
        && strtotime('+1 ' . $result['cycle'], strtotime($result['date_modified'])) < ($time + 10)) {
        $this->load->controller($result['action'],
            $result['cron_id'], $result['code'], $result['cycle'],
            $result['date_added'], $result['date_modified']);
        model_setting_cron->editCron($result['cron_id']);   // date_modified = NOW()
    }
}
```
**Công thức**: `next_run = strtotime('+1 <cycle>', date_modified)`. Chạy nếu `next_run < now + 10` (dung sai 10 giây).

**Giá trị `cycle` → `strtotime`**:
| cycle | `+1 ...` | Ý nghĩa |
|---|---|---|
| `minute` | `+1 minute` | mỗi phút |
| `day` | `+1 day` | mỗi ngày |
| `week` | `+1 week` | mỗi tuần |

⚠ **Không** có `hour`, `month`. `strtotime('+1 hour')` sẽ hoạt động nếu thêm, nhưng UI chỉ có 3 giá trị (`text_minute`, `text_day`, `text_week`).

**Action signature** (`cron/*` controller):
```php
public function index(int $cron_id, string $code, string $cycle, string $date_added, string $date_modified): void
```

### 10.4 Bảng `task`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `task_id` | int AI | PK |
| `code` | varchar(128) | Mã duy nhất theo logic (dùng `deleteTaskByCode` trước khi insert) |
| `action` | varchar(255) | Route, ví dụ `task/catalog/product.info` |
| `args` | text | JSON object/array |
| `response` | text | Kết quả / lỗi |
| `status` | enum(`pending`,`processing`,`paused`,`complete`,`failed`) | Trạng thái |
| `date_added` | datetime | |
| `date_modified` | datetime | |

**Bảng `task_log`**: `task_log_id`, `code` varchar(128), `comment` text, `status` tinyint(1), `date_added`.

### 10.5 Tạo task — `addTask`

```php
public function addTask(array $data): int {
    $this->deleteTaskByCode($data['code']);          // ⚠ DEDUPE: xóa task cũ cùng code
    INSERT INTO task (code, action, args, status, date_added, date_modified)
    VALUES (:code, :action, json_encode(:args) || '', 'pending', NOW(), NOW());
    return getLastId();
}
```
**Business rule**: `code` là **khóa logic duy nhất** — tạo task mới cùng `code` sẽ **xóa task cũ** (kể cả đang `processing`). Đây là cơ chế "coalescing" để tránh queue trùng.

### 10.6 Chạy task — `marketplace/task.cli`

```php
public function cli() {
    // 1. Nếu đã có task processing → thoát (chỉ 1 worker)
    if (getTotalTasks(['filter_status' => 'processing'])) return;

    // 2. Lấy 1 task pending
    $filter_data = ['filter_status' => 'pending', 'start' => 0, 'limit' => 1];
    $results = getTasks($filter_data);

    while ($results) {
        $task = array_shift($results);

        // 3. Đánh dấu processing
        editStatus($task['task_id'], 'processing');

        // 4. Thực thi
        try { $output = $this->load->controller($task['action'], $task['args']); }
        catch (\Exception $e) { $output = $e; }

        if ($output instanceof \Exception)
            $output = ['error' => $e->getMessage().' in '.$e->getFile().' on line '.$e->getLine()];

        // 5. Xử lý kết quả
        if (isset($output['error'])) {
            editStatus($task['task_id'], 'failed', $output['error']);
            addLog($task['code'], $output['error'], false);
        }
        if (isset($output['success'])) {
            editStatus($task['task_id'], 'complete', $output['success']);
            deleteTask($task['task_id']);            // ⚠ task complete bị XÓA
            addLog($task['code'], $output['success'], true);
        }

        // 6. Nạp task kế tiếp
        $next = getTasks($filter_data);
        if ($next) array_push($results, $next[0]);

        usleep(2000);   // 2ms
    }
}
```

**Contract của task controller**:
```php
public function <method>(array $args): array
// Trả ['success' => 'message'] hoặc ['error' => 'message']
```
⚠ `$this->load->controller($action, $task['args'])` — `$args` được truyền **theo giá trị** (spread), nhưng `task/catalog/article::index(array &$args)` khai báo by-ref → PHP sẽ warning "Only variables should be passed by reference"? Thực tế spread với array element không phải reference → truyền by value vào tham số by-ref sẽ **fatal error** trong PHP 8. Đây là **bug tiềm ẩn** của alpha.

### 10.7 Trạng thái task (state machine)

```
pending ──(cli pick)──▶ processing ──(success)──▶ complete ──(auto delete)
                            │
                            ├──(error)──▶ failed
                            │
                            └──(admin set status)──▶ paused | pending | complete | failed
                            
paused ──(admin set status)──▶ pending | processing | complete | failed
```
**Transition ai được làm**:
| Transition | Ai |
|---|---|
| `pending → processing` | Worker (`task.cli`) |
| `processing → complete` | Worker (khi `['success']`) |
| `processing → failed` | Worker (khi `['error']` hoặc Exception) |
| `* → pending/paused/processing/complete/failed` | Admin (`marketplace/task.status?status=<s>` POST `selected[]`) |
| `complete → (deleted)` | Worker ngay sau khi set complete |

**Whitelist status** (`editStatus` + `task.status`): `pending, processing, paused, complete, failed`. Giá trị khác → `editStatus` ép về `failed`; `task.status` trả `error_status`.

### 10.8 Admin UI — `marketplace/task`

| Route | Method | Mô tả |
|---|---|---|
| `marketplace/task` | GET | Dashboard: list + log + 5 nút status |
| `marketplace/task.list` | GET | HTML list (filter `filter_code`, `filter_status`, phân trang) |
| `marketplace/task.start` | GET | Khởi động worker (nếu chưa có processing) |
| `marketplace/task.cli` | CLI | Worker thật |
| `marketplace/task.clear` | GET | `TRUNCATE TABLE task` |
| `marketplace/task.delete` | POST `selected[]` | Xóa từng task |
| `marketplace/task.status?status=<s>` | POST `selected[]` | Đổi status hàng loạt |
| `marketplace/task.log` | GET | Log (10/trang) |

**`task.start`**:
```php
if (getTotalTasks(['filter_status'=>'processing'])) { $json['success'] = text_success; }  // đã chạy
else if (Windows) pclose(popen('start /B php '.DIR_APPLICATION.'index.php start', 'r'));
else              shell_exec('php '.DIR_APPLICATION.'index.php start > /dev/null 2>&1 &');
```

### 10.9 Admin UI — `marketplace/cron`

| Route | Method | Mô tả |
|---|---|---|
| `marketplace/cron` | GET | Danh sách + URL mẫu `HTTP_SERVER . 'index.php?route=cron/cron'` |
| `marketplace/cron.list` | GET | HTML list (hiển thị `cycle` đã dịch) |
| `marketplace/cron.run?cron_id` | GET | Chạy thủ công **ngay lập tức** |
| `marketplace/cron.enable/disable/delete` | POST `selected[]` | |

**`cron.run`** — khác biệt quan trọng so với `cron/cron`:
```php
$store = model_setting_store->createStoreInstance(0, $this->config->get('config_language'));
$store->load->controller($cron_info['action'], $cron_id, $cron_info['code'], $cron_info['cycle'],
                         $cron_info['date_added'], $cron_info['date_modified']);
$store->session->destroy();
model_setting_cron->editCron($cron_info['cron_id']);
```
→ Tạo **store instance riêng** (registry/session độc lập) để cron không ảnh hưởng session admin.

**Lỗi**: `error_permission`, `error_exists`.

---

## 11. API System

### 11.1 Bảng

**`api`**: `api_id` (PK), `username` varchar(64), `key` text, `status` tinyint(1) def 0, `date_added`, `date_modified`.

**`api_ip`**: `api_ip_id` (PK), `api_id`, `ip` varchar(40).

**`api_history`**: `api_history_id` (PK), `api_id`, `call` varchar(32), `ip` varchar(40), `date_added`.

### 11.2 Cấu hình mặc định (khi cài)

```sql
INSERT INTO api (username, key, status, date_added, date_modified)
VALUES ('Default', '<oc_token(256)>', 1, NOW(), NOW());
INSERT INTO setting (code, key, value) VALUES ('config', 'config_api_id', '<api_id>');
```
`oc_token(256)` = `substr(bin2hex(random_bytes(256)), 0, 256)` = 256 ký tự hex.

### 11.3 Xác thực API (catalog `startup/api`)

**Route được phép**: `api/order`, `api/subscription` (hardcode whitelist).
**Route bắt đầu `api/` nhưng không trong whitelist** → `Action('startup/api.permission')` → HTTP 403 + `{"error": "..."}`.

**Tham số bắt buộc** (GET): `route, call, username, store_id, language, currency, time, signature`.

**Quy trình xác thực**
```
1. Thiếu bất kỳ tham số bắt buộc → status = false
2. api_info = getApiByUsername(username)
   - không tồn tại → status = false
   - tồn tại:
       ip_data = getIps(api_id)          // mảng ip
       if (!in_array(oc_get_ip(), ip_data)) status = false
3. Kiểm tra time:
       time_start = time() - 450
       time_end   = time() + 450
       if ($time < $time_start && $time > $time_end) status = false
       ⚠ BUG: dùng && thay vì || → điều kiện gần như KHÔNG BAO GIỜ đúng
          (không thể vừa < start vừa > end) → kiểm tra time bị VÔ HIỆU
4. Nếu status:
       string  = route . "\n"
               . call . "\n"
               . api_info['username'] . "\n"
               . HTTP_HOST . "\n"
               . (PHP_SELF ? rtrim(dirname(PHP_SELF),'/').'/' : '/') . "\n"
               . (int)store_id . "\n"
               . language . "\n"
               . currency . "\n"
               . md5(http_build_query(request.post)) . "\n"
               . time . "\n"
       expected = base64_encode(hash_hmac('sha1', string, api_info['key'], true))
       if (!hash_equals(expected, rawurldecode(request.get['signature']))) status = false
5. Nếu status:
       addHistory(api_id, call, oc_get_ip())
   else:
       return Action('startup/api.permission')
```

**Business rules**
- **IP whitelist bắt buộc** — nếu `api_ip` rỗng thì **mọi request fail**.
- **`status` của api KHÔNG được kiểm tra** trong `startup/api` (`getApiByUsername` không filter status) ⚠ → API bị disable vẫn hoạt động.
- **Không có rate limiting**. `api_history` chỉ ghi log, không dùng để chặn.
- **Chống replay**: `time` trong ±450s, nhưng bug `&&` làm mất tác dụng. `call` + `signature` không lưu → **replay được** trong 15 phút (nếu time check hoạt động).
- `hash_equals` chống timing attack — tốt.
- `md5(http_build_query(post))` → **chỉ POST body được ký**, GET ngoài các tham số chuẩn không được ký.

### 11.4 `startup/api.permission`

```php
$this->language->load('error/permission');
$this->response->addHeader($this->request->server['SERVER_PROTOCOL'] . ' 403 Forbidden');
$this->response->setOutput(json_encode(['error' => $this->language->get('text_error')]));
```

### 11.5 API session (catalog `startup/session`)

Nếu route bắt đầu `api/` **và** có `api_token`:
```php
model_setting_api->cleanSessions();
$api_info = model_setting_api->getApiByToken(request.get['api_token']);
if ($api_info) {
    $this->session->start(request.get['api_token']);
    model_setting_api->updateSession($api_info['api_session_id']);
}
return;   // KHÔNG set cookie
```
→ **API dùng `api_token` làm session_id**, không dùng cookie.
⚠ `model/setting/api.php` **không tồn tại** trong repo → route này sẽ throw. ⚠ ALPHA GAP.

### 11.6 Admin CRUD API — `admin/model/user/api.php`

| Method | SQL |
|---|---|
| `addApi($data)` | `INSERT INTO api (username, key, status, date_added, date_modified)` + `addIp` cho mỗi `$data['api_ip'][]` khác rỗng |
| `editApi($id, $data)` | `UPDATE api SET username, key, status, date_modified = NOW()` + `deleteIps()` + `addIp` lại |
| `deleteApi($id)` | `DELETE FROM api` + `deleteIps()` |
| `getApi($id)` | `SELECT * FROM api` |
| `getApis($data)` | sort whitelist `username, status, date_added, date_modified`; default `username ASC`; phân trang |
| `getTotalApis()` | `COUNT(*)` |
| `addIp($api_id, $ip)` | `INSERT INTO api_ip` |
| `deleteIps($api_id)` | `DELETE FROM api_ip WHERE api_id = ?` |
| `getIps($api_id)` | trả **mảng string** IP (không phải rows) |
| `getHistories($api_id, $start, $limit)` | `ORDER BY date_added DESC LIMIT` (default 10) |
| `getTotalHistories($api_id)` | `COUNT(*)` |

**Validate IP**: `oc_validate_ip()` (`filter_var(FILTER_VALIDATE_IP)`) — nhưng **không được gọi** trong `addIp` ⚠.

### 11.7 `oc_get_ip()` — thứ tự ưu tiên header

```php
$headers = [
    'HTTP_CF_CONNECTING_IP',      // CloudFlare
    'HTTP_X_FORWARDED_FOR',       // AWS LB / reverse proxy
    'HTTP_X_REAL_IP',
    'HTTP_X_CLIENT_IP',
    'HTTP_CLIENT_IP',
    'HTTP_X_CLUSTER_CLIENT_IP',
];
foreach ($headers as $h) if (array_key_exists($h, $_SERVER)) {
    return trim(explode(',', $_SERVER[$h])[0]);   // lấy IP đầu tiên
}
return $_SERVER['REMOTE_ADDR'];
```
⚠ **Security**: tin tưởng hoàn toàn header → **IP spoofing** nếu không có proxy tin cậy. Rebuild nên cấu hình `trusted_proxies`.

---

## 12. Cache System

### 12.1 Kiến trúc

```
Cache (system/library/cache.php)  ──factory──▶  Cache\<Engine>
   __construct(string $adaptor, int $expire = 3600)
   get(string $key)
   set(string $key, mixed $value, int $expire = 0)
   delete(string $key)
```
**Engine hợp lệ**: `apcu`, `file`, `mem`, `memcached`, `redis`.
Class: `Opencart\System\Library\Cache\<Ucfirst(engine)>`.
⚠ **Không** hỗ trợ `apc` (chỉ `apcu`), dù comment trong config ghi `apc`.

**Config**: `cache_engine` (default `file`), `cache_expire` (default `3600`).

### 12.2 Key naming & sanitization

| Engine | Key thực tế | Sanitize |
|---|---|---|
| `file` | `DIR_CACHE . 'cache.' . <key> . '.' . (time()+expire)` | `preg_replace('/[^A-Z0-9\._-]/i', '', $key)` |
| `apcu` | `CACHE_PREFIX . <key>` | không |
| `mem` | `CACHE_PREFIX . <key>` | không |
| `memcached` | `CACHE_PREFIX . <key>` | không |
| `redis` | `CACHE_PREFIX . <key>` | không |

**`CACHE_PREFIX`** = hằng số định nghĩa trong `config.php` (thường là hash của đường dẫn cài đặt, để nhiều site dùng chung Redis/Memcached không đụng nhau).

⚠ **File engine sanitize làm mất ký tự** → key `promotion.module` OK, nhưng key có `/` hoặc `:` sẽ bị strip → **va chạm key**. Rebuild nên dùng hash (md5/sha1) thay vì strip.

### 12.3 Hành vi từng engine

**File** (`cache/file.php`)
- `get`: `glob(DIR_CACHE.'cache.<key>.*')`; nếu `substr(strrchr($file,'.'),1) < time()` → `unlink` (lazy expiry); ngược lại `json_decode(file_get_contents(...), true)`. Trả `[]` nếu không có.
- `set`: `delete($key)` trước (xóa mọi version cũ), rồi `file_put_contents(..., json_encode($value))`.
- `delete`: glob + unlink tất cả.
- `__destruct`: **GC xác suất 1/100** (`mt_rand(1,100) == 1`) → quét `cache.*` và xóa file hết hạn.
- ⚠ `get` trả `[]` khi miss, **không phải** `null`/`false` → caller phải kiểm tra `if (!$cache->get(...))`.

**APCu** (`cache/apcu.php`)
- `active = function_exists('apcu_cache_info') && ini_get('apc.enabled')`.
- Nếu `!active` → `get` trả `[]`, `set` no-op, `delete` no-op (silent degradation).
- `delete` duyệt **toàn bộ** `apcu_cache_info()['cache_list']` và xóa entry có `info` bắt đầu bằng `CACHE_PREFIX.$key` → O(n) mỗi lần delete.
- Có `flush()` (không nằm trong interface chung).

**Memcache** (`cache/mem.php`) — extension `memcache` (cũ), `pconnect(CACHE_HOSTNAME, CACHE_PORT)`, `MEMCACHE_COMPRESSED`.
**Memcached** (`cache/memcached.php`) — extension `memcached`, `addServer(CACHE_HOSTNAME, CACHE_PORT)`.
**Redis** (`cache/redis.php`) — `pconnect`, `set` + `expire` (2 lệnh riêng, không atomic), `get` → `json_decode`.

⚠ **Redis `set` không atomic**: nếu `expire` fail, key tồn tại vĩnh viễn.

### 12.4 Xóa cache (admin)

`common/developer.cache`:
```php
$files = oc_directory_read(DIR_CACHE);
foreach ($files as $file)
    if (str_starts_with(basename($file), 'cache.') && is_file($file)) oc_file_delete($file);
```
→ **Chỉ xóa file engine**. Không xóa APCu/Memcached/Redis. Không xóa `DIR_CACHE/template/` (Twig compiled cache).

`common/developer.clear`:
```php
$files = oc_directory_read(DIR_CATALOG . 'view/html/');
foreach ($files as $file) oc_directory_delete($file);
```
⚠ `DIR_CATALOG . 'view/html/'` **không tồn tại** → no-op.

### 12.5 Cache được dùng ở đâu

| Key | Nơi dùng | TTL |
|---|---|---|
| `promotion.<type>` | `marketplace/promotion` | 86400 (24h) |
| `seo_url.<...>` | (không có trong alpha) | — |
| `category.<...>`, `product.<...>` | (không có trong alpha) | — |

⚠ Alpha **rất ít** dùng cache. Rebuild nên thêm cache cho catalog queries.

### 12.6 Template cache (Twig)

- Thư mục: `DIR_CACHE . 'template/'`.
- Twig tự quản lý (compile `.twig` → PHP class file).
- Config: `'cache' => DIR_CACHE.'template/', 'auto_reload' => true, 'debug' => true, 'autoescape' => false, 'charset' => 'utf-8'`.
- ⚠ **`debug => true` và `autoescape => false` trong production là rủi ro XSS**. Rebuild phải tắt.

---

## 13. Session System

### 13.1 Kiến trúc

```
Session (system/library/session.php)
   __construct(string $adaptor, Registry $registry)
   start(string $session_id = ''): string
   close(): void
   destroy(): void
   gc(): void
   getId(): string
   public array $data = []
```
**Engine**: `db`, `file`, `redis`. Class `Opencart\System\Library\Session\<Ucfirst(engine)>`.
**Adaptor contract**: `read(string $id): array`, `write(string $id, array $data): bool`, `destroy(string $id)`, `gc()`.

**Config** (`system/config/default.php`):
| Key | Default | Ý nghĩa |
|---|---|---|
| `session_autostart` | false | `framework.php` tự start nếu true |
| `session_engine` | `file` (default.php) / `db` (admin.php + catalog.php) | |
| `session_name` | `OCSESSID` | Tên cookie |
| `session_domain` | `''` | |
| `session_path` | `dirname(PHP_SELF).'/'` | |
| `session_expire` | `86400` | 24h |
| `session_probability` | `1` | |
| `session_divisor` | `5` | |
| `session_samesite` | `Strict` | `None`/`Lax`/`Strict` |

### 13.2 Session ID

**Sinh**: `substr(bin2hex(openssl_random_pseudo_bytes(26)), 0, 26)` = **26 ký tự hex** (⚠ thực tế 52 ký tự hex vì `bin2hex` của 26 bytes = 52 chars, rồi `substr(...,0,26)` = 26 chars).

Chính xác: `bin2hex(26 bytes)` = 52 hex chars → `substr(..., 0, 26)` = **26 hex chars** = 104 bits entropy.

**Validate**: `preg_match('/^[a-zA-Z0-9,\-]{22,52}$/', $session_id)` — cho phép 22..52 ký tự `[a-zA-Z0-9,-]`.
**Nếu không khớp** → `throw new \Exception('Error: Invalid session ID!')`.

⚠ **`session.session_id` varchar(32)** nhưng ID là 26 chars → OK. Nhưng API dùng `api_token` (có thể dài hơn 32) làm session_id → **bị truncate**.

### 13.3 Cookie params

**Catalog** (`catalog/controller/startup/session.php`):
```php
$option = [
    'expires'  => time() + (int)config.session_expire,
    'path'     => config.session_path,
    'secure'   => request.server['HTTPS'],
    'httponly' => false,
    'SameSite' => config.session_samesite
];
setcookie(config.session_name, $session->getId(), $option);
```
**Admin** (`admin/controller/startup/session.php`):
```php
'expires' => config.session_expire ? time() + (int)config.session_expire : 0
```
**framework.php** (khi `session_autostart`):
```php
'expires' => 0, 'domain' => config.session_domain, ...
```
⚠ **`httponly => false`** → JS đọc được cookie session → **rủi ro XSS session hijack**. Rebuild PHẢI đặt `true`.
⚠ **Không có** `session_regenerate_id` sau login → **session fixation** risk.

### 13.4 Serialization

**Tất cả engine dùng JSON** (`json_encode` / `json_decode(..., true)`), **không** dùng PHP serialize.
- DB adaptor: `data` = `json_encode($data)` hoặc `''` nếu rỗng.
- File adaptor: `file_put_contents(DIR_SESSION.'sess_'.basename($id), json_encode($data))`.
- Redis adaptor: `set(prefix.$id, json_encode($data), expire)`.

**Hệ quả**: session chỉ chứa được dữ liệu JSON-safe (không object, không resource).

### 13.5 DB adaptor

```php
read($id):
    SELECT data FROM session
    WHERE session_id = :id AND expire > :now(gmdate('Y-m-d H:i:s'))
    → json_decode(row.data, true) hoặc []

write($id, $data):
    REPLACE INTO session (session_id, data, expire)
    VALUES (:id, json_encode($data) || '', gmdate('Y-m-d H:i:s', time() + config.session_expire))

destroy($id):
    DELETE FROM session WHERE session_id = :id

gc():
    if (round(mt_rand(1, divisor / probability)) == 1) {
        DELETE FROM session WHERE expire < :now
        OPTIMIZE TABLE session
    }
```
**GC probability** = `1 / (divisor / probability)` = `probability / divisor` = `1/5` = **20%**.

### 13.6 File adaptor

```
DIR_SESSION . 'sess_' . basename($id)
gc(): nếu trúng xác suất → glob('sess_*'), unlink nếu filemtime < time() - session_expire
```
⚠ `basename()` chống traversal nhưng cũng làm 2 ID khác nhau có thể trùng file.

### 13.7 Redis adaptor

```php
prefix = CACHE_PREFIX . '.session.'
read:   redis->get(prefix.$id) → json_decode
write:  redis->set(prefix.$id, json_encode($data) || '', config.session_expire)
destroy: redis->unlink(prefix.$id)
gc:     no-op (Redis TTL tự xử lý)
```

### 13.8 Shutdown hooks

```php
register_shutdown_function([&$this, 'close']);   // ghi session
register_shutdown_function([&$this, 'gc']);      // dọn session hết hạn
```
→ Session được ghi **sau khi** response đã output (thứ tự shutdown: close trước, gc sau).

### 13.9 Session data quan trọng

| Key | Ý nghĩa |
|---|---|
| `user_token` | CSRF token admin (so sánh với `request.get['user_token']`) |
| `currency` | Currency code đã chọn |
| `customer` | `customer_id`, `customer_group_id` |
| `shipping_address`, `payment_address` | `country_id`, `zone_id` |
| `extension_download` | `[extension_id => [download items]]` (marketplace) |
| `error`, `success`, `warning` | Flash messages |
| `debug` | Timing data (event/debug) |

---

## 14. DB Abstraction

### 14.1 Kiến trúc

```
DB (system/library/db.php)
   __construct(array $option)
   query(string $sql): stdClass|bool
   escape(string $value): string
   countAffected(): int
   getLastId(): int
   isConnected(): bool
```
**Engine**: `mysqli`, `pdo`, `pgsql`. Class `Opencart\System\Library\DB\<MySQLi|PDO|PgSQL>`.

**Option bắt buộc** (validate trong `DB::__construct`): `engine, hostname, username, database, port`.
**Option tùy chọn**: `password, ssl_key, ssl_cert, ssl_ca`.

**Lỗi cấu hình**: `throw new \Exception('Error: Database ' . $key . ' required!')`.
**Lỗi engine**: `throw new \Exception('Error: Could not load database adaptor ' . $engine . '!')`.

### 14.2 Result object

```php
$result = new \stdClass();
$result->num_rows = int;     // số dòng
$result->row      = array;   // dòng đầu tiên (hoặc [])
$result->rows     = array;   // tất cả dòng
```
`query()` trả `true` cho INSERT/UPDATE/DELETE/DDL.

### 14.3 MySQLi adaptor

```php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
$this->db->real_connect(hostname, username, password, database, port, null, $ssl);
$this->db->set_charset('utf8mb4');
$this->query("SET SESSION sql_mode = 'NO_ZERO_IN_DATE,NO_ENGINE_SUBSTITUTION'");
$this->query("SET FOREIGN_KEY_CHECKS = 0");
$this->query("SET `time_zone` = '" . $this->escape(date('P')) . "'");
```
**SSL**: ghi `ssl_key`/`ssl_cert`/`ssl_ca` ra temp file (`tempnam(sys_get_temp_dir(), 'mysqli_*_')`), bọc CA bằng `-----BEGIN CERTIFICATE-----`/`-----END CERTIFICATE-----`, rồi `ssl_set()` + `MYSQLI_CLIENT_SSL`.
⚠ **Temp file không bao giờ bị xóa** trong `__destruct` → rò rỉ file.

**Query**:
```php
try {
    $query = $this->db->query($sql);
    if ($query instanceof \mysqli_result) {
        $data = [];
        while ($row = $query->fetch_assoc()) $data[] = $row;
        $result = new \stdClass();
        $result->num_rows = (int)$query->num_rows;
        $result->row = $data[0] ?? [];
        $result->rows = $data;
        $query->close();
        return $result;
    }
    return true;
} catch (\mysqli_sql_exception $e) {
    throw new \Exception('Error: ' . $this->db->error . '<br/>Error No: ' . $this->db->errno . '<br/>' . $sql);
}
```
⚠ **SQL được nhúng vào exception message** → lộ schema/query ra ngoài nếu `error_display = true`.

**escape**: `real_escape_string`.
**getLastId**: `insert_id`. **countAffected**: `affected_rows`.

### 14.4 PDO adaptor

```php
$pdo = new \PDO('mysql:host=...;port=...;dbname=...;charset=utf8mb4', user, pass, [
    \PDO::ATTR_PERSISTENT => false,
    \PDO::MYSQL_ATTR_INIT_COMMAND => 'SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci'
]);
```
**Cơ chế escape độc đáo — named placeholder**:
```php
public function escape(string $value): string {
    $key = ':' . count($this->data);
    $this->data[$key] = $value;
    return $key;                 // trả về ':0', ':1', ...
}
```
→ **`escape()` KHÔNG trả chuỗi đã escape; nó trả placeholder** và lưu giá trị vào `$this->data`. Query sau đó được `prepare()` + `execute($this->data)`.

**Hệ quả CỰC KỲ QUAN TRỌNG cho rebuild**:
- Mọi query phải dùng **cùng một DB instance** và **escape phải được gọi ngay trước query** (thứ tự placeholder phải khớp).
- `preg_replace('/(?:\'\:)([a-z0-9]*.)(?:\')/', ':$1', $sql)` — chuyển `':0'` (trong dấu nháy đơn) thành `:0` (placeholder thật).
- `$this->data` được **reset về `[]`** sau mỗi query.
- Nếu query fail → `$this->data = []` và throw.
- `$this->affected = 0` khi SELECT; `rowCount()` khi non-SELECT.

**getLastId**: `lastInsertId()` → `(int)` hoặc `null`.

### 14.5 PgSQL adaptor

```php
pg_connect('host=... port=... user=... password=... dbname=... options=\'--client_encoding=UTF8\'');
pg_query($db, "SET CLIENT_ENCODING TO 'UTF8'");
pg_query($db, "SET TIMEZONE = '" . $this->escape(date('P')) . "'");
```
**getLastId**: `SELECT LASTVAL() AS id` → `row['id']`.
**countAffected**: `pg_affected_rows($db)`.
⚠ **Không** set `FOREIGN_KEY_CHECKS` (không có trong Postgres).
⚠ **SQL dùng backtick** ở mọi nơi trong code (`" . DB_PREFIX . "table\``) → **không tương thích Postgres**. Rebuild nên chuẩn hóa identifier quoting.

### 14.6 Quy ước viết query trong code

```php
$this->db->query("SELECT * FROM `" . DB_PREFIX . "extension` WHERE `type` = '" . $this->db->escape($type) . "'");
```
- Luôn backtick identifier.
- Luôn `DB_PREFIX`.
- Luôn `escape()` cho string; `(int)` cast cho số.
- Không dùng prepared statement trực tiếp (trừ PDO adaptor ngầm).

---

## 15. Template Engine

### 15.1 Kiến trúc

```
Template (system/library/template.php)
   __construct(string $adaptor)
   addPath(string $namespace, string $directory = '')
   render(string $filename, array $data = [], string $code = ''): string
```
**Adaptor**: `template` (file `.tpl`, PHP thuần) hoặc `twig` (file `.twig`).
**Config**: `template_engine` = `twig` (default), `template_extension` = `.twig` (⚠ **không được đọc ở đâu** — hardcode trong adaptor).

### 15.2 Twig adaptor (`template/twig.php`)

```php
$this->root = substr(DIR_OPENCART, 0, -1);                        // bỏ trailing slash
$this->loader = new \Twig\Loader\FilesystemLoader('./', $this->root);
```
**Render**:
```php
$file = $this->directory . $filename . '.twig';                   // base path
// namespace resolution (dài nhất thắng)
$namespace = '';
foreach (explode('/', $filename) as $part) {
    $namespace = $namespace ? $namespace.'/'.$part : $part;
    if (isset($this->path[$namespace]))
        $file = $this->path[$namespace] . substr($filename, strlen($namespace) + 1) . '.twig';
}
$file = substr($file, strlen($this->root) + 1);                   // Twig cần path tương đối

if ($code) $loader = new \Twig\Loader\ArrayLoader([$file => $code]);
else       $loader = $this->loader;

$config = [
    'charset'     => 'utf-8',
    'autoescape'  => false,
    'debug'       => true,
    'auto_reload' => true,
    'cache'       => DIR_CACHE . 'template/'
];
$twig = new \Twig\Environment($loader, $config);
if ($config['debug']) $twig->addExtension(new \Twig\Extension\DebugExtension());
return $twig->render($file, $data);
```
**Xử lý lỗi**: chỉ bắt `\Twig\Error\SyntaxError` → `throw new \Exception('Error: Could not load template ' . $filename . '!')`.
⚠ **Không bắt** `LoaderError` (template không tồn tại) hay `RuntimeError` → lộ stack trace.

**Custom functions/filters**: **KHÔNG CÓ**. Không `addFunction`, `addFilter`, `addGlobal`. Chỉ dùng Twig built-in + `DebugExtension`.
⚠ Rebuild cần bổ sung: `oc_strlen`-style filters, `trans`/`__()` function, `url` function, `config` global.

### 15.3 PHP-template adaptor (`template/template.php`)

```php
$file = $this->directory . $filename . '.tpl';
// namespace resolution giống Twig
if (!is_file($file)) throw new \Exception('Error: Could not load template ' . $filename . '!');
$code = file_get_contents($file);

ob_start();
extract($data);
include($this->compile($filename, $code));
return ob_get_clean();

// compile()
$file = DIR_CACHE . 'template/' . hash('md5', $filename . $code) . '.php';
if (!is_file($file)) file_put_contents($file, $code, LOCK_EX);
return $file;
```
→ Cache key = `md5(filename + code)` → đổi nội dung = đổi cache file (không cần xóa cache).

### 15.4 Template resolution algorithm (tổng hợp)

```
input: route (ví dụ 'extension/opencart/module/featured')

1. file = DIR_TEMPLATE + route + '.twig'
   (DIR_TEMPLATE = catalog/view/template/ hoặc admin/view/template/)

2. Duyệt từng segment của route:
   namespace = 'extension'                  → nếu path['extension'] tồn tại → file = path['extension'] + 'opencart/module/featured.twig'
   namespace = 'extension/opencart'         → nếu tồn tại → file = DIR_EXTENSION/opencart/catalog/view/template/module/featured.twig
   namespace = 'extension/opencart/module'  → nếu tồn tại → ...
   ...

3. Nếu $code được truyền (từ DB template override) → ArrayLoader thay vì FilesystemLoader

4. Twig render với $data
```

### 15.5 Trạng thái template trong alpha

| Khu vực | `.twig` | `.html` | Ghi chú |
|---|---|---|---|
| `admin/view/template/` | **259** | 0 | Hoàn chỉnh |
| `catalog/view/template/` | 16 (chỉ `mail/`) | **70** | ⚠ **Chưa migrate** |
| `install/view/template/` | ? | ? | |

⚠ **ALPHA GAP NGHIÊM TRỌNG**: 70 template storefront là `.html` nhưng Twig adaptor tìm `.twig` → **storefront không render được**. Rebuild phải chọn 1 định dạng và migrate.

---

## 16. Language System

### 16.1 Kiến trúc

```
Language (system/library/language.php)
   __construct(string $code)
   addPath(string $namespace, string $directory = '')
   get(string $key): string            // trả $key nếu không có
   set(string $key, string $value): void
   all(string $prefix = ''): array     // strip prefix
   clear(): void
   load(string $filename, string $prefix = '', string $code = ''): array
```

### 16.2 File format

`language/<code>/<route>.php` trả về mảng `$_`:
```php
<?php
$_['heading_title']    = 'Modules';
$_['text_success']     = 'Success: You have modified modules!';
$_['error_permission'] = 'Warning: You do not have permission to modify modules!';
```
**Load**:
```php
$_ = [];
require($file);
$this->cache[$code][$filename] = $_;
```
⚠ Dùng `require` (không phải `require_once`) → nạp lại được nhiều lần nhưng `$_` phải được reset trước.

### 16.3 Prefix mechanism

```php
if ($prefix) {
    foreach ($_ as $key => $value) {
        $_[$prefix . '_' . $key] = $value;
        unset($_[$key]);
    }
}
$this->data = array_merge($this->data, $_);
```
**Ví dụ**: `load->language('extension/opencart/module/featured', 'featured')` → key `heading_title` thành `featured_heading_title`.

**Quy ước**: prefix = `code` của extension. Cho phép nhiều extension cùng có key `heading_title` mà không đụng nhau.

### 16.4 Path namespace resolution

```php
$file = $this->directory . $code . '/' . $filename . '.php';      // base
$namespace = '';
foreach (explode('/', $filename) as $part) {
    $namespace = $namespace ? $namespace.'/'.$part : $part;
    if (isset($this->path[$namespace]))
        $file = $this->path[$namespace] . $code . substr($filename, strlen($namespace)) . '.php';
}
```
**Đăng ký path**:
- `framework.php`: `$language->addPath(DIR_LANGUAGE)` (1 tham số → base).
- `startup/extension`: `$language->addPath('extension/<code>', DIR_EXTENSION.<code>.'/catalog/language/')`.
- `startup/language` (catalog): nếu language có `extension` field → `addPath('extension/<ext>', DIR_EXTENSION.<ext>.'/catalog/language/')`.

### 16.5 Language selection (catalog `startup/language`)

```php
$languages = model_localisation_language->getLanguages();   // keyed by code
$code = request.get['language'] ?? '';
if (isset(request.get['_route_']) && preg_match('/^([a-z]{2}-[a-z]{2})/', request.get['_route_'], $m))
    $code = $m[0];                                          // SEO URL: segment đầu là language code
if (!$code) $code = config.config_language_catalog;
if (!isset($languages[$code])) $code = config.config_language_catalog;   // fallback
config.set('config_language_id', $languages[$code]['language_id']);
config.set('config_language',    $languages[$code]['code']);
load->language('default');
```
**Business rule**: language code format `[a-z]{2}-[a-z]{2}` (ví dụ `en-gb`, `fr-fr`).

### 16.6 Language override (2 cấp)

**Cấp 1 — `event/language.after`** (`catalog/controller/startup/language.php::after`):
```php
public function after(&$route, &$prefix, &$code, &$output): void {
    if (!$code) $code = $this->config->get('config_language');
    $this->language->load($route, $prefix, $code);       // nạp lại file ngôn ngữ của route
    if (isset(self::$languages[$code])) {
        $language_info = self::$languages[$code];
        $path = '';
        if ($language_info['extension']) {
            $extension = 'extension/' . $language_info['extension'];
            if (oc_substr($route, 0, strlen($extension)) != $extension) $path = $extension . '/';
        }
        $this->language->load($path . $route, $prefix, $code);   // nạp file của language-extension
    }
}
```
**Mục đích**: nếu ngôn ngữ được cung cấp bởi một extension (`language.extension = 'french'`), nạp file từ `extension/french/catalog/language/<code>/<route>.php` để **ghi đè** bản dịch mặc định.

**Cấp 2 — `event/translation`** (bảng `translation`):
```php
public function index(string &$route, string &$prefix): void {
    $results = model_design_translation->getTranslations($route);
    foreach ($results as $result) {
        if (!$prefix) $this->language->set($result['key'], html_entity_decode($result['value'], ENT_QUOTES, 'UTF-8'));
        else          $this->language->set($prefix.'_'.$result['key'], html_entity_decode($result['value'], ENT_QUOTES, 'UTF-8'));
    }
}
```
**Query**: `SELECT * FROM translation WHERE store_id = ? AND language_id = ? AND route = ?` (⚠ **không** filter `status`).

⚠ **Bug**: `getTranslations($route)` trả rows của bảng `translation` (chỉ có `route`, không có `key`/`value`). `key`/`value` nằm ở `translation_description`. → `$result['key']` **undefined** → **override không hoạt động**. Rebuild phải JOIN 2 bảng.

### 16.7 Admin UI — `design/translation`

| Route | Method | Mô tả |
|---|---|---|
| `design/translation` | GET | List (filter route, store, language, status) |
| `design/translation.form?translation_id` | GET | Form |
| `design/translation.save` | POST | Tạo/sửa (kèm `translation_description[]` = `[{key, value}]`) |
| `design/translation.delete` | POST `selected[]` | |

**Model**: `addTranslation` (insert `translation` + n `translation_description`), `editTranslation` (update + delete/re-insert descriptions), `editStatus`, `deleteTranslation`, `deleteTranslationsByStoreId`, `deleteTranslationsByLanguageId`, `getTranslation`, `getTranslations`, `getTotalTranslations`, `addDescription`, `deleteDescriptions`, `getDescriptions`.

### 16.8 `event/language` (catalog) — backup/restore language state

```php
// controller/*/before  (priority 0)
public function before(&$route, &$args): void {
    $data = $this->language->all();
    if ($data) $this->language->set('backup', json_encode($data));
}

// controller/*/after   (priority 0)
public function after(&$route, &$args, &$output): void {
    $data = json_decode($this->language->get('backup'), true);
    if (is_array($data)) {
        $this->language->clear();
        foreach ($data as $k => $v) $this->language->set($k, $v);
    }
}

// view/*/before        (priority 998 catalog / 999 admin)
public function template(&$route, &$args): void {
    foreach ($this->language->all() as $key => $value)
        if (!isset($args[$key])) $args[$key] = $value;   // inject toàn bộ language vào template
}
```
**Mục đích**: mỗi sub-controller load language riêng; backup/restore đảm bảo language của controller cha không bị "ô nhiễm" bởi controller con. `template()` inject toàn bộ language vars vào `$data` của view → template dùng `{{ heading_title }}` trực tiếp.

⚠ **Rủi ro**: `backup` là **một key trong `$this->data`** → nếu extension có key `backup` sẽ xung đột.

---

## 17. Mail System

### 17.1 Kiến trúc

```
Mail (system/library/mail.php)
   __construct(string $adaptor = 'mail', array $option = [])
   setTo(string|array $to)
   setFrom(string $from)
   setSender(string $sender)
   setReplyTo(string $reply_to)
   setSubject(string $subject)
   setText(string $text)
   setHtml(string $html)
   addAttachment(string $filename)      // ⚠ BUG: ghi vào $this->attachments (không khai báo)
   send(): bool
```
**Adaptor**: `mail` (PHP `mail()`), `smtp` (socket thủ công). Class `Opencart\System\Library\Mail\<Mail|Smtp>`.
**Config**: `mail_engine`, `mail_from`, `mail_sender`, `mail_reply_to`, `mail_smtp_hostname`, `mail_smtp_username`, `mail_smtp_password`, `mail_smtp_port` (25), `mail_smtp_timeout` (5), `mail_verp` (false), `mail_parameter` ('').

### 17.2 Validation (cả 2 adaptor)

| Điều kiện | Exception message |
|---|---|
| `empty($to)` | `Error: E-Mail to required!` |
| `empty($from)` | `Error: E-Mail from required!` |
| `empty($sender)` | `Error: E-Mail sender required!` |
| `empty($subject)` | `Error: E-Mail subject required!` |
| `empty($text) && empty($html)` | `Error: E-Mail message required!` |
| SMTP: `empty($smtp_hostname)` | `Error: SMTP hostname required!` |
| SMTP: `empty($smtp_username)` | `Error: SMTP username required!` |
| SMTP: `empty($smtp_password)` | `Error: SMTP password required!` |
| SMTP: `empty($smtp_port)` | `Error: SMTP port required!` |
| SMTP: `empty($smtp_timeout)` | `Error: SMTP timeout required!` |

### 17.3 Cấu trúc MIME (dùng chung)

```
boundary = '----=_NextPart_' . md5(time())

Header:
  MIME-Version: 1.0
  Date: <D, d M Y H:i:s O>
  From: =?UTF-8?B?<base64(sender)>?= <from>
  Reply-To: =?UTF-8?B?<base64(sender|reply_to)>?= <from|reply_to>
  Return-Path: <from>
  X-Mailer: PHP/<version>
  Content-Type: multipart/mixed; boundary="<boundary>"

Body:
  --<boundary>
  Nếu không có html:
      Content-Type: text/plain; charset="utf-8"
      Content-Transfer-Encoding: base64
      <chunk_split(base64(text))>
  Nếu có html:
      Content-Type: multipart/alternative; boundary="<boundary>_alt"
      --<boundary>_alt
      Content-Type: text/plain; charset="utf-8"
      Content-Transfer-Encoding: base64
      <chunk_split(base64(text || strip_tags(html)))>
      --<boundary>_alt
      Content-Type: text/html; charset="utf-8"
      Content-Transfer-Encoding: base64
      <chunk_split(base64(html))>
      --<boundary>_alt--

  Với mỗi attachment (nếu is_file):
      --<boundary>
      Content-Type: application/octet-stream; name="<basename>"
      Content-Transfer-Encoding: base64
      Content-Disposition: attachment; filename="<basename>"
      Content-ID: <urlencode(basename)>
      X-Attachment-Id: urlencode(basename)
      <chunk_split(base64(content))>

  --<boundary>--
```

### 17.4 `mail` adaptor

```php
ini_set('sendmail_from', $this->from);
mail($to, '=?UTF-8?B?'.base64_encode($subject).'?=', $message, $header, $this->parameter ?: '');
```
⚠ **Không kiểm tra kết quả** `mail()` — trả `bool` của `mail()`.

### 17.5 `smtp` adaptor

```
1. $hostname = (substr(smtp_hostname,0,3)=='tls') ? substr(smtp_hostname,6) : smtp_hostname
2. $handle = fsockopen($hostname, $port, $errno, $errstr, $timeout)
   → fail: throw 'Error: <errstr> (<errno>)'
3. Đọc greeting (bỏ qua 220, chờ 250)
4. EHLO <servername>   (servername = parse_url(HTTP_SERVER, PHP_URL_HOST))
   → phải 250, else 'Error: <reply>'
5. Nếu tls:
     STARTTLS → phải 220, else 'Error: STARTTLS not accepted from server!'
     stream_socket_enable_crypto(STREAM_CRYPTO_METHOD_TLS_CLIENT)
       → fail: 'Error: TLS could not be established!'
     EHLO lại → phải 250, else 'Error: EHLO not accepted from server!'
6. AUTH LOGIN → 334, else 'Error: AUTH LOGIN not accepted from server!'
   base64(username) → 334, else 'Error: Username not accepted from server!'
   base64(password) → 235, else 'Error: Password not accepted from server!'
7. MAIL FROM: <from> [XVERP nếu verp] → 250, else 'Error: MAIL FROM not accepted from server!'
8. RCPT TO: <recipient> cho từng người → phải 250 hoặc 251, else 'Error: RCPT TO not accepted from server!'
9. DATA → 354, else 'Error: DATA not accepted from server!'
10. Gửi message, mỗi dòng ≤ 998 ký tự (str_split), kết thúc bằng '.' → 250
11. fclose
```
**`handleReply($handle, $status_code, $error_text, $counter)`**:
- Đọc đến khi `substr($line,3,1) == ' '` (kết thúc multi-line reply).
- Nếu không có dữ liệu và `counter < max_attempts` (3) → `sleep(1)` và đệ quy.
- Nếu `$status_code` và prefix không khớp → `throw new \Exception($error_text)`.

⚠ **Không hỗ trợ**: SMTP `AUTH PLAIN`, `AUTH XOAUTH2`, SMTPS (port 465 implicit TLS — chỉ STARTTLS).
⚠ **`$this->attachments` không được khai báo property** → PHP 8.2 dynamic property deprecation.

---

## 18. Image System

### 18.1 `Image` library (`system/library/image.php`)

**Yêu cầu**: `extension_loaded('gd')` — nếu không, `exit('Error: PHP GD is not installed!')` (⚠ `exit`, không throw).

**Constructor**:
```php
$info = getimagesize($file);
$this->width = $info[0]; $this->height = $info[1];
$this->bits = $info['bits'] ?? ''; $this->mime = $info['mime'] ?? '';
switch mime:
  image/gif  → imagecreatefromgif
  image/png  → imagecreatefrompng + imageinterlace(false)
  image/jpeg → imagecreatefromjpeg
  image/webp → imagecreatefromwebp
  (khác)     → $this->image = null  (⚠ không throw)
```
**File không tồn tại** → `throw new \Exception('Error: Could not load image ' . $file . '!')`.

### 18.2 `resize($width, $height, $default = '')`

```
$scale_w = $width / orig_width
$scale_h = $height / orig_height

$default == 'w' → $scale = $scale_w
$default == 'h' → $scale = $scale_h
else            → $scale = min($scale_w, $scale_h)      // fit

if ($scale == 1 && $scale_h == $scale_w && mime not in (png, webp)) return;   // không cần resize

$new_width  = (int)(orig_width  * $scale)
$new_height = (int)(orig_height * $scale)
$xpos = (int)(($width  - $new_width)  / 2)              // căn giữa
$ypos = (int)(($height - $new_height) / 2)

imagecreatetruecolor($width, $height)
png/webp: alpha blending off, save alpha, background = imagecolorallocatealpha(255,255,255,127), colortransparent
khác    : background = imagecolorallocate(255,255,255)
imagefilledrectangle(0,0,$width,$height,$background)
imagecopyresampled(...)
```
→ **Luôn tạo ảnh đúng kích thước `$width x $height`** (letterbox với nền trắng/trong suốt). Đây là "fit + pad", **không phải** crop.

### 18.3 `watermark(self $watermark, string $position = 'bottomright')`

9 vị trí: `topleft, topcenter, topright, middleleft, middlecenter, middleright, bottomleft, bottomcenter, bottomright`. Mặc định `bottomright`. Vị trí không hợp lệ → `topleft` (0,0).

```php
imagealphablending($this->image, true);
imagesavealpha($this->image, true);
imagecopy($this->image, $watermark->getImage(), x, y, 0, 0, wm_width, wm_height);
imagedestroy($watermark->getImage());
```
⚠ **Watermark bị destroy** sau khi dùng → không thể tái sử dụng cùng một watermark object.

### 18.4 Các method khác

| Method | Visibility | Mô tả |
|---|---|---|
| `save($file, $quality = 90)` | public | Theo extension: `jpeg/jpg` → `imagejpeg(quality)`, `png` → `imagepng`, `gif` → `imagegif`, `webp` → `imagewebp`. Sau đó `imagedestroy`. |
| `crop($top_x, $top_y, $bottom_x, $bottom_y)` | public | `imagecreatetruecolor(bx-tx, by-ty)` + `imagecopy` |
| `rotate($degree, $color = 'FFFFFF')` | public | `imagerotate` với màu nền |
| `filter()` | **private** | `imagefilter(...func_get_args())` |
| `text($text, $x, $y, $size = 5, $color = '000000')` | **private** | `imagestring` |
| `merge(self $merge, $x, $y, $opacity = 100)` | **private** | `imagecopymerge` |
| `html2rgb($color)` | **private** | Hỗ trợ `#RRGGBB`, `#RGB`, `RRGGBB` |

⚠ `filter`, `text`, `merge` là **private** → **không thể gọi từ ngoài**. Rebuild nên public.

### 18.5 Resize cache — `catalog/model/tool/image.php`

```php
public function resize(string $filename, int $width, int $height, string $default = ''): string {
    $filename = html_entity_decode($filename, ENT_QUOTES, 'UTF-8');

    // 1. Path traversal guard
    if (!is_file(DIR_IMAGE . $filename)
        || substr(str_replace('\\','/', realpath(DIR_IMAGE . $filename)), 0, strlen(DIR_IMAGE)) != DIR_IMAGE)
        return '';

    // 2. Cache path
    $extension  = pathinfo($filename, PATHINFO_EXTENSION);
    $image_old  = $filename;
    $image_new  = 'cache/' . oc_substr($filename, 0, oc_strrpos($filename, '.'))
                . '-' . (int)$width . 'x' . (int)$height . '.' . $extension;

    // 3. Nếu chưa có hoặc ảnh gốc mới hơn → tạo
    if (!is_file(DIR_IMAGE . $image_new) || (filemtime(DIR_IMAGE . $image_old) > filemtime(DIR_IMAGE . $image_new))) {
        [$w0, $h0, $type] = getimagesize(DIR_IMAGE . $image_old);
        if (!in_array($type, [IMAGETYPE_PNG, IMAGETYPE_JPEG, IMAGETYPE_GIF, IMAGETYPE_WEBP]))
            return $this->config->get('config_url') . 'image/' . $image_old;   // không hỗ trợ → trả ảnh gốc

        // tạo thư mục cache/<subdirs>/
        ...
        if ($w0 != $width || $h0 != $height) {
            $image = new Image(DIR_IMAGE . $image_old);
            $image->resize($width, $height, $default);
            $image->save(DIR_IMAGE . $image_new);
        } else {
            copy(DIR_IMAGE . $image_old, DIR_IMAGE . $image_new);
        }
    }

    $image_new = str_replace(' ', '%20', $image_new);   // fix email client
    return $this->config->get('config_url') . 'image/' . $image_new;
}
```
**Business rules**
- Cache path: `image/cache/<original-path-without-ext>-<w>x<h>.<ext>`.
- Invalid path (traversal) → trả `''`.
- Format không hỗ trợ → trả URL ảnh gốc (không cache).
- Ảnh gốc mới hơn cache → **tự động resize lại** (mtime-based invalidation).
- Kích thước trùng ảnh gốc → `copy()` thay vì resize.
- ⚠ **Không** áp dụng watermark. Watermark là tính năng của `Image` library nhưng **không có caller** trong alpha.

---

## 19. URL System

### 19.1 `Url` library

```php
class Url {
    private string $url;      // base URL (config.site_url hoặc config_url)
    private array $rewrite = [];
    public function __construct(string $url) { $this->url = $url; parse_url($url) → gán scheme/host/port/path/query/fragment; }
    public function addRewrite(object $rewrite): void { if (is_callable([$rewrite,'rewrite'])) $this->rewrite[] = $rewrite; }
    public function link(string $route, $args = '', bool $js = false): string
}
```

### 19.2 `link()` — công thức

```php
$url = $this->url . 'index.php?route=' . $route;
if ($args) {
    if (is_array($args)) $url .= '&' . http_build_query($args);
    else                 $url .= '&' . trim($args, '&');
}
foreach ($this->rewrite as $rewrite) $url = $rewrite->rewrite($url);
$url = str_replace('%3F', '?', $url);              // fix 403 khi URL chứa ? encoded
return $js ? $url : str_replace('&', '&amp;', $url);
```
**Quy tắc**
- `$js = false` (default) → escape `&` thành `&amp;` (dùng trong HTML attribute).
- `$js = true` → giữ `&` (dùng trong JS/AJAX URL).
- `$args` array → `http_build_query` (URL-encode).
- `$args` string → trim `&` hai đầu, nối trực tiếp (⚠ **không** encode).

### 19.3 SEO URL rewrite (`catalog/controller/startup/seo_url.php`)

**Kích hoạt**: chỉ khi `config.config_seo_url = 1`.
```php
$this->url->addRewrite($this);                     // đăng ký chính controller này
$this->load->model('design/seo_regex');
$results = $this->model_design_seo_regex->getSeoRegexes();
foreach ($results as $r) $this->regex[$r['key']][] = $r;
```

**A. Decode request → query params** (`index()`):
```php
if (!isset(request.get['_route_'])) return null;
$parts = explode('/', trim(request.get['_route_'], '/'));
foreach ($parts as $key => $value) {
    // 1. Thử seo_url exact
    $info = model_design_seo_url->getSeoUrlByKeyword($value);
    if ($info) { request.get[$info['key']] = $info['value']; unset($parts[$key]); continue; }

    // 2. Thử seo_regex
    foreach ($results as $r) {
        if (preg_match($r['keyword'], $value)) {
            request.get[$r['key']] = preg_replace($r['keyword'], $r['value'], $value);
            unset($parts[$key]);
            continue;   // ⚠ continue chỉ thoát inner foreach, không thoát outer
        }
    }
}
if ($parts) request.get['route'] = config.action_error;      // còn segment lạ → 404
if (!isset(request.get['route'])) request.get['route'] = config.action_default;
if ($parts) request.get['route'] = config.action_error;      // ⚠ lặp lại (dead code)
```

**`getSeoUrlByKeyword($keyword)`**:
```sql
SELECT DISTINCT * FROM seo_url
WHERE (keyword = :keyword OR keyword LIKE '%/:keyword')
  AND store_id = :store_id
LIMIT 1
```

**B. Encode query → URL** (`rewrite($link)`):
```php
$url_info = parse_url(str_replace('&amp;', '&', $link));
$url = scheme + '://' + host + [':' + port] + str_replace('/index.php', '', path);
parse_str($url_info['query'], $query);

$paths = [];
foreach ($query as $key => $value) {
    $index = $key . '=' . $value;
    if (isset($this->data[$index])) { $paths[] = $this->data[$index]; unset($query[$key]); continue; }   // memoize

    $info = model_design_seo_url->getSeoUrlByKeyValue($key, $value);
    if ($info) { $this->data[$index] = $info; $paths[] = $info; unset($query[$key]); continue; }

    if (isset($this->regex[$key])) {
        foreach ($this->regex[$key] as $r) {
            if (preg_match($r['match'], $value)) {
                $this->data[$index] = ['keyword' => preg_replace($r['match'], $r['replace'], $value)] + $r;
                $paths[] = $this->data[$index];
                unset($query[$key]);
                break;
            }
        }
    }
}

// sort theo sort_order ASC
array_multisort($sort_order, SORT_ASC, $paths);

foreach ($paths as $p) $url .= '/' . $p['keyword'];
$url .= '/';
if ($query) $url .= '?' . str_replace(['%2F'], ['/'], http_build_query($query));
```

**`getSeoUrlByKeyValue($key, $value)`**:
```sql
SELECT DISTINCT * FROM seo_url
WHERE key = :key AND value = :value AND store_id = :store_id AND language_id = :language_id
```

### 19.4 Bảng `seo_url`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `seo_url_id` | int AI | PK |
| `store_id` | int def 0 | |
| `language_id` | int | |
| `key` | varchar(64) | Query param name (`product_id`, `category_id`, `route`, …) |
| `value` | varchar(255) | Query param value |
| `keyword` | varchar(768) | URL segment (có thể chứa `/` cho nested path) |
| `sort_order` | int(3) def 0 | Thứ tự ghép segment |

**Index**: `store (store_id)`, `language (language_id)`, `keyword (keyword)`, `query (key, value)`.

### 19.5 Bảng `seo_regex`

| Cột | Kiểu | Ý nghĩa |
|---|---|---|
| `seo_regex_id` | int AI | PK |
| `key` | varchar(64) | Query param name |
| `match` | varchar(255) | Regex match (dùng cho cả 2 chiều) |
| `replace` | varchar(255) | Regex replace |
| `keyword` | varchar(255) | Regex để match segment khi decode |
| `value` | varchar(255) | Replacement khi decode |
| `sort_order` | int(3) def 0 | |

⚠ **Thiết kế mơ hồ**: `match`/`replace` dùng khi encode; `keyword`/`value` dùng khi decode. Cùng một regex nhưng 2 cặp field → dễ cấu hình sai.

### 19.6 SSL & store URL

- `config.site_url` (từ `system/config/default.php`, ghi đè bởi `catalog.php`/`admin.php` = `HTTP_SERVER`).
- `config.config_url` được set trong `catalog/controller/startup/setting.php`:
  ```php
  if (!$store_info) {
      $this->config->set('config_url', defined('HTTP_CATALOG') ? HTTP_CATALOG : HTTP_SERVER);
  }
  ```
  Nếu có store → `config_url` đến từ bảng `setting` của store đó.
- **SSL**: `$_SERVER['HTTPS']` được chuẩn hóa trong `system/startup.php` (hỗ trợ `X-Forwarded-Proto`, `X-Forwarded-Ssl`).
- `Url` object được **tạo lại** trong `startup/setting` với `config_url` (sau khi biết store).
- ⚠ **Không có** `config_ssl` / chuyển hướng HTTPS tự động. Rebuild nên thêm.

### 19.7 Multi-store URL

`catalog/controller/startup/setting.php`:
```php
$hostname = (HTTPS ? 'https://' : 'http://')
          . str_replace('www.', '', HTTP_HOST)
          . rtrim(dirname(PHP_SELF), '/.\\') . '/';
$store_info = model_setting_store->getStoreByHostname($hostname);
if (isset(request.get['store_id']))  config.set('config_store_id', (int)request.get['store_id']);
elseif ($store_info)                 config.set('config_store_id', $store_info['store_id']);
else                                 config.set('config_store_id', 0);
```
**Business rule**: `www.` bị **strip** khi so khớp hostname → `www.example.com` và `example.com` là cùng store.
**Override**: `?store_id=N` **luôn thắng** hostname (⚠ có thể dùng để xem store khác — không phải lỗ hổng vì dữ liệu công khai).

---

## 20. Document System

### 20.1 API

```php
class Document {
    setTitle(string) / getTitle(): string
    setDescription(string) / getDescription(): string
    setKeywords(string) / getKeywords(): string
    addLink(string $href, string $rel): void          / getLinks(): array
    addStyle(string $href, string $rel = 'stylesheet', string $media = 'screen'): void / getStyles(): array
    addScript(string $href): void                     / getScripts(): array
    addMeta(array $attributes): void                  / getMetas(): array
}
```
**Lưu trữ**: tất cả là mảng **keyed theo `href`** (trừ `metas` là list) → **tự động dedupe**, lần add sau ghi đè lần trước.

### 20.2 Cấu trúc dữ liệu

```php
$links   = [ href => ['href'=>..., 'rel'=>...] ]
$styles  = [ href => ['href'=>..., 'rel'=>..., 'media'=>...] ]
$scripts = [ href => ['href'=>...] ]
$metas   = [ ['name'=>'description','content'=>'...'], ['property'=>'og:title','content'=>'...'], ... ]
```

### 20.3 Breadcrumbs

**Không phải** property của Document. Mỗi controller tự build `$data['breadcrumbs']`:
```php
$data['breadcrumbs'] = [];
$data['breadcrumbs'][] = ['text' => $this->language->get('text_home'), 'href' => $this->url->link('common/home')];
$data['breadcrumbs'][] = ['text' => $this->language->get('heading_title'), 'href' => $this->url->link('...', 'user_token=' . $this->session->data['user_token'])];
```
Template render `<nav><ol>` từ mảng này.

### 20.4 Schema.org

⚠ **KHÔNG CÓ** trong alpha. Không có JSON-LD, microdata, hay `addSchema()`. Rebuild cần bổ sung.

### 20.5 `addMeta` — ví dụ

```php
$this->document->addMeta(['name' => 'description', 'content' => 'Page description']);
$this->document->addMeta(['property' => 'og:title', 'content' => 'Page Title']);
$this->document->addMeta(['name' => 'theme-color', 'content' => '#000', 'media' => '(prefers-color-scheme: dark)']);
```
→ Template render `<meta {{ attr }}="{{ value }}">` cho mỗi cặp key/value.

### 20.6 Response headers mặc định (`framework.php`)

```php
foreach (config.response_header as $header) $response->addHeader($header);   // ['Content-Type: text/html; charset=utf-8']
$response->addHeader('Access-Control-Allow-Origin: *');
$response->addHeader('Access-Control-Allow-Credentials: true');
$response->addHeader('Access-Control-Max-Age: 1000');
$response->addHeader('Access-Control-Allow-Headers: X-Requested-With, Content-Type, Origin, Cache-Control, Pragma, Authorization, Accept, Accept-Encoding');
$response->addHeader('Access-Control-Allow-Methods: PUT, POST, GET, OPTIONS, DELETE');
$response->addHeader('Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0');
$response->addHeader('Pragma: no-cache');
$response->setCompression((int)config.response_compression);   // default 0
```
⚠ **`Access-Control-Allow-Origin: *` + `Allow-Credentials: true`** là cấu hình CORS **không hợp lệ** theo spec (browser sẽ từ chối). Rebuild phải chọn 1.

---

## 21. Response System

### 21.1 API

```php
class Response {
    addHeader(string $header): void              // append vào mảng
    getHeaders(): array
    redirect(string $url, int $status = 302): void   // header('Location: ...', true, $status); exit();
    setCompression(int $level): void
    setOutput(string $output): void
    getOutput(): string
    output(): void
}
```

### 21.2 `output()`

```php
if ($this->output) {
    $output = $this->level ? $this->compress($this->output, $this->level) : $this->output;
    if (!headers_sent()) foreach ($this->headers as $header) header($header, true);
    echo $output;
}
```
⚠ **Không** set `Content-Length`. **Không** gọi `flush()`.

### 21.3 `compress($data, $level)`

```
1. Nếu HTTP_ACCEPT_ENCODING chứa 'gzip'  → $encoding = 'gzip'
2. Nếu chứa 'x-gzip'                     → $encoding = 'x-gzip'    (ghi đè)
3. Nếu !isset($encoding) || $level < -1 || $level > 9 → trả nguyên
4. Nếu !extension_loaded('zlib') || ini_get('zlib.output_compression') → trả nguyên
5. Nếu headers_sent() → trả nguyên
6. Nếu connection_status() → trả nguyên
7. addHeader('Content-Encoding: ' . $encoding)
8. return gzencode($data, $level)
```
**Level hợp lệ**: `-1` (default zlib) đến `9`. `0` = không nén (nhưng `$this->level = 0` → không vào `compress`).

### 21.4 Redirect

```php
public function redirect(string $url, int $status = 302): void {
    header('Location: ' . str_replace(['&amp;', "\n", "\r"], ['&', '', ''], $url), true, $status);
    exit();
}
```
**Business rule**: tự động decode `&amp;` → `&` (vì `url->link()` escape `&`). Loại bỏ CRLF (chống header injection).

### 21.5 JSON response pattern

```php
$this->response->addHeader('Content-Type: application/json');
$this->response->setOutput(json_encode($json));
```
⚠ **Không** set charset. **Không** có helper `json()`.

### 21.6 HTML response pattern

```php
$this->response->setOutput($this->load->view('<route>', $data));
```

### 21.7 HTTP status codes được dùng

| Code | Nơi dùng |
|---|---|
| 302 | `Response::redirect` default |
| 403 | `startup/api.permission` |
| 200 | mặc định |
| 404 | `error/not_found` controller (⚠ **không** set status code, chỉ render template) |

⚠ **Không** có `setStatus()` method. Muốn set status phải `addHeader('HTTP/1.1 404 Not Found')`.

---

## 22. Request System

### 22.1 API

```php
class Request {
    public array $get = [];
    public array $post = [];
    public array $cookie = [];
    public array $files = [];
    public array $server = [];

    __construct()   // $this->get = clean($_GET); ... $this->server = clean($_SERVER);

    get(string $key, string $type = ''): mixed
    post(string $key, string $type = ''): mixed
    clean($data)
}
```

### 22.2 `clean()` — sanitization

```php
public function clean($data) {
    if (is_array($data)) {
        foreach ($data as $key => $value) {
            unset($data[$key]);
            $data[$this->clean($key)] = $this->clean($value);
        }
    } else {
        $data = trim(htmlspecialchars($data, ENT_COMPAT, 'UTF-8'));
    }
    return $data;
}
```
**Business rules**
- **Đệ quy** toàn bộ mảng (kể cả key).
- Mỗi scalar: `trim()` + `htmlspecialchars(ENT_COMPAT, 'UTF-8')`.
- `ENT_COMPAT` = escape `"` nhưng **không** escape `'`.
- **Áp dụng cho CẢ `$_SERVER`** ⚠ → `HTTP_HOST`, `PHP_SELF`, `REQUEST_URI` bị HTML-escape → có thể gây lỗi logic (ví dụ hostname chứa `&`).
- **Xóa key cũ và ghi key mới** → nếu 2 key clean về cùng giá trị, key sau ghi đè.

### 22.3 Typed accessors

```php
$request->get('page', 'int')       // (int)
$request->get('name', 'string')    // (string)
$request->get('price', 'float')    // (float)
$request->get('flag', 'bool')      // (bool)
$request->get('ids', 'array')      // (array)
$request->get('raw')               // nguyên giá trị (đã clean)
```
**Không có** `$type` cho `cookie`, `files`, `server` (phải truy cập trực tiếp).

### 22.4 Hệ quả bảo mật

⚠ **Double-encoding risk**: vì `clean()` đã `htmlspecialchars`, khi lưu DB rồi render lại template (Twig `autoescape=false`) → dữ liệu đã escape 1 lần. Nếu template escape thêm → **double escape** hiển thị `&amp;amp;`.
⚠ **Không có** CSRF token trong `Request` — CSRF được xử lý riêng qua `user_token` (admin) và không có ở catalog.
⚠ **Không có** rate limiting, IP blocking ở tầng Request.

---

## 23. Installer

### 23.1 Entry point

`install/index.php`:
```
define APPLICATION = 'Install'
define HTTP_SERVER   = <protocol>://<host><dir install/>
define HTTP_OPENCART = <protocol>://<host><dir gốc/>
define DIR_*         (DIR_OPENCART, DIR_APPLICATION=install/, DIR_SYSTEM, DIR_EXTENSION, DIR_IMAGE, DIR_STORAGE,
                      DIR_LANGUAGE, DIR_TEMPLATE, DIR_CONFIG, DIR_CACHE, DIR_DOWNLOAD, DIR_LOGS, DIR_SESSION, DIR_UPLOAD)
require system/startup.php
require system/framework.php
```
`system/config/install.php` định nghĩa `action_pre_action`:
```
startup/database → startup/install → startup/upgrade
```
(và `action_default = 'install/step_1'`).

### 23.2 Pre-actions

**`install/controller/startup/database.php`**
```php
if (is_file(DIR_OPENCART.'config.php') && filesize(...) > 0) {
    // đọc config.php bằng regex define('X', 'Y')
    foreach (lines as $line)
        if (strpos(strtoupper($line), 'DB_') !== false
            && preg_match('/define\(\'(.*)\',\s+["\'](.*)["\']\)/', $line, $m, PREG_OFFSET_CAPTURE))
            define($m[1][0], $m[2][0]);
    // DB_SSL_KEY/CERT/CA fallback ''
    // DB_PORT fallback ini_get('mysqli.default_port')
    $this->registry->set('db', new DB($option));
}
```
⚠ **Không** kiểm tra kết nối thành công; nếu DB sai → exception toàn cục.

**`install/controller/startup/install.php`**
```php
registry->set('document', new Document());
registry->set('url', new Url(HTTP_SERVER));
// language từ ?language= nếu có trong DIR_LANGUAGE/*
$language = new Language(config.language_code);
$language->addPath(DIR_LANGUAGE);
$language->load('default');
registry->set('language', $language);
```

**`install/controller/startup/upgrade.php`**
```php
$upgrade = is_file(DIR_OPENCART.'config.php') && filesize(...) > 0;
if (isset(request.get['route'])
    && (substr(route,0,8) === 'upgrade/' || substr(route,0,14) === 'install/step_4'))
    $upgrade = false;
if ($upgrade) $this->response->redirect($this->url->link('upgrade/upgrade'));
```
→ **Business rule**: nếu đã có `config.php` (đã cài) và không đang trong luồng upgrade/step_4 → **tự chuyển sang trang upgrade**.

### 23.3 Step 1 — License (`install/install.step_1`)

Chỉ render template `install/step_1` với `text_terms`, nút Continue → `install/step_2?language=<code>`.
**Không có validate** — user tự chấp nhận.

### 23.4 Step 2 — Requirements check (`install/install.step_2`)

**Hiển thị (`index`)**:
| Mục | Kiểm tra | Key |
|---|---|---|
| PHP version | `PHP_VERSION`, `version_compare(PHP_VERSION,'8.0','>=')` | `php_version` |
| open_basedir | `ini_get('open_basedir')` phải bắt đầu bằng thư mục cha của DIR_OPENCART | `open_basedir`, `open_basedir_current`, `open_basedir_required` |
| register_globals | `ini_get` | `register_globals` |
| magic_quotes_gpc | `ini_get` | `magic_quotes_gpc` |
| file_uploads | `ini_get` | `file_uploads` |
| session.auto_start | `ini_get` | `session_auto_start` |
| DB extension | `array_filter(['mysqli','pdo'], 'extension_loaded')` | `db` |
| GD | `extension_loaded('gd')` | `gd` |
| cURL | `extension_loaded('curl')` | `curl` |
| OpenSSL | `function_exists('openssl_encrypt')` | `openssl` |
| Zip | `PHP < 8.2 || extension_loaded('zip')` | `zip` |
| iconv | `function_exists('iconv')` | `iconv` |
| mbstring | `extension_loaded('mbstring')` | `mbstring` |
| `config.php` | `is_file` + `is_writable` | `error_catalog_config` (`text_missing`/`text_unwritable`) |
| `admin/config.php` | `is_file` + `is_writable` | `error_admin_config` |

**Validate (`save`, JSON)** — thứ tự, mỗi lỗi **ghi đè** lỗi trước:
| # | Điều kiện fail | Lỗi |
|---|---|---|
| 1 | `PHP < 8.0` | `error_version` |
| 2 | `open_basedir` không chứa thư mục cha | `sprintf(error_open_basedir, $required)` |
| 3 | `!ini_get('file_uploads')` | `error_file_upload` |
| 4 | `ini_get('session.auto_start')` | `error_session` |
| 5 | không có `mysqli`/`pdo`/`pgsql` | `error_db` |
| 6 | `!extension_loaded('gd')` | `error_gd` |
| 7 | `!extension_loaded('curl')` | `error_curl` |
| 8 | `!function_exists('openssl_encrypt')` | `error_openssl` |
| 9 | `PHP >= 8.2 && !extension_loaded('zip')` | `error_zip` |
| 10 | `!function_exists('iconv') && !extension_loaded('mbstring')` | `error_mbstring` |
| 11 | `!is_file(config.php)` | `error_catalog_exist` |
| 12 | `!is_writable(config.php)` | `error_catalog_writable` |
| 13 | `!is_file(admin/config.php)` | `error_admin_exist` |
| 14 | `!is_writable(admin/config.php)` | `error_admin_writable` |

Thành công → `{"redirect": "<url install/step_3?language=...>"}` (dùng `$js=true`).

⚠ **Bug**: `$data['open_basedir']` được set trong `save()` nhưng là biến local không dùng; và `$json['error']` bị set **bất kể** `$data['open_basedir']` đúng/sai khi `open_basedir` khác rỗng.

### 23.5 Step 3 — Database + Admin user + config.php (`install/install.step_3`)

**Hiển thị**: form với `db_driver` (chỉ driver đã load: `mysqli`, `pdo`), `db_hostname`, `db_username`, `db_password`, `db_database`, `db_port`, `db_prefix`, `db_ssl_key/cert/ca`, `username`, `password`, `email`.

**Validate (`save`)**:
| # | Điều kiện | Lỗi |
|---|---|---|
| 1 | `!post['db_hostname']` | `error.db_hostname` |
| 2 | `!post['db_username']` | `error.db_username` |
| 3 | `!post['db_database']` | `error.db_database` |
| 4 | `!post['db_port']` | `error.db_port` |
| 5 | `post['db_prefix'] && preg_match('/[^a-z0-9_]/', prefix)` | `error.db_prefix` |
| 6 | `!in_array(post['db_driver'], ['mysqli','pdo','pgsql'])` | `error.db_driver` |
| 7 | `new DB($option)` throw | `error.warning = error_db_connect` |
| 8 | `!post['username']` | `error.username` |
| 9 | `!oc_validate_email(post['email'])` | `error.email` |
| 10 | `!post['password']` | `error.password` |
| 11 | `!is_writable(DIR_OPENCART.'config.php')` | `error.warning = error_config . path` |
| 12 | `!is_writable(DIR_OPENCART.'admin/config.php')` | `error.warning = error_config . path` |

**Thực thi khi pass**:
```
1. model_install_install->database($post)     ← xem 23.6
2. Ghi DIR_OPENCART/config.php   (Catalog)
3. Ghi DIR_OPENCART/admin/config.php (Admin)
4. redirect → install/step_4?language=<code>
```

**Nội dung `config.php` (Catalog)** — thứ tự chính xác:
```php
<?php
// APPLICATION
define('APPLICATION', 'Catalog');

// HTTP
define('HTTP_SERVER', '<HTTP_OPENCART>');

// DIR
define('DIR_OPENCART',   '<DIR_OPENCART>');
define('DIR_APPLICATION',DIR_OPENCART . 'catalog/');
define('DIR_EXTENSION',  DIR_OPENCART . 'extension/');
define('DIR_IMAGE',      DIR_OPENCART . 'image/');
define('DIR_SYSTEM',     DIR_OPENCART . 'system/');
define('DIR_STORAGE',    DIR_SYSTEM . 'storage/');
define('DIR_LANGUAGE',   DIR_APPLICATION . 'language/');
define('DIR_TEMPLATE',   DIR_APPLICATION . 'view/template/');
define('DIR_CONFIG',     DIR_SYSTEM . 'config/');
define('DIR_CACHE',      DIR_STORAGE . 'cache/');
define('DIR_DOWNLOAD',   DIR_STORAGE . 'download/');
define('DIR_LOGS',       DIR_STORAGE . 'logs/');
define('DIR_SESSION',    DIR_STORAGE . 'session/');
define('DIR_UPLOAD',     DIR_STORAGE . 'upload/');

// DB
define('DB_DRIVER',   '<driver>');
define('DB_HOSTNAME', '<hostname>');
define('DB_USERNAME', '<username>');
define('DB_PASSWORD', '<password>');       // html_entity_decode trước addslashes
define('DB_DATABASE', '<database>');
define('DB_PORT',     '<port>');
define('DB_PREFIX',   '<prefix>');
define('DB_SSL_KEY',  '<ssl_key|>');
define('DB_SSL_CERT', '<ssl_cert|>');
define('DB_SSL_CA',   '<ssl_ca|>');
```
**`admin/config.php`** giống hệt nhưng:
- `APPLICATION = 'Admin'`
- `HTTP_SERVER = <HTTP_OPENCART>admin/`
- `HTTP_CATALOG = <HTTP_OPENCART>`
- thêm `DIR_CATALOG = DIR_OPENCART . 'catalog/'`
- thêm cuối: `// OpenCart API` + `define('OPENCART_SERVER', 'https://www.opencart.com/');`

⚠ **`config.php` ghi bằng `fopen('w')` + `fwrite`** — không atomic, không backup. Nếu ghi dở → site chết.

### 23.6 `install/model/install/install.php::database($data)`

```
1. load->helper('db_schema');  $tables = oc_db_schema();      // 159 bảng

2. // (comment) Clear FK constraints — ĐÃ COMMENT OUT

3. // DROP tất cả bảng
   foreach ($tables as $table)
       DROP TABLE IF EXISTS `<prefix><table.name>`

4. // CREATE tất cả bảng
   foreach ($tables as $table):
       CREATE TABLE `<prefix><name>` (
         `<field.name>` <field.type>
             [NOT NULL nếu field.not_null]
             [DEFAULT '<escaped(field.default)>' nếu isset(field.default)]
             [AUTO_INCREMENT nếu field.auto_increment],
         ...
         PRIMARY KEY (`<p1>`,`<p2>`,...),           // nếu isset(table.primary)
         KEY `<index.name>` (`<k1>`,`<k2>`,...),    // cho mỗi index
       ) ENGINE=<table.engine> CHARSET=<table.charset> ROW_FORMAT=DYNAMIC COLLATE=<table.collate>;

5. // (comment) Setup FK — ĐÃ COMMENT OUT

6. // Seed data
   $lines = file(DIR_APPLICATION . 'opencart-<language_code>.sql', FILE_IGNORE_NEW_LINES);
   // parser: gom từ dòng bắt đầu 'INSERT INTO ' đến dòng kết thúc ');'
   // thay 'INSERT INTO `oc_' → 'INSERT INTO `<prefix>'
   // thực thi từng statement

7. SET CHARACTER SET utf8mb4
8. SET @@session.sql_mode = ''

9. // Admin user
   DELETE FROM `<prefix>user` WHERE user_id = 1
   INSERT INTO `<prefix>user`
     (user_id, user_group_id, username, password, firstname, lastname, email, status, date_added)
     VALUES (1, 1, :username, password_hash(:password, PASSWORD_DEFAULT), 'John', 'Doe', :email, 1, NOW())

10. // Language
    UPDATE `<prefix>setting` SET code='config', key='config_language_catalog', value=:language_code WHERE key='config_language_catalog'
    UPDATE `<prefix>setting` SET code='config', key='config_language_admin',   value=:language_code WHERE key='config_language_admin'

11. // Email
    UPDATE `<prefix>setting` SET code='config', key='config_email', value=:email WHERE key='config_email'

12. // API mặc định
    INSERT INTO `<prefix>api` (username, key, status, date_added, date_modified)
    VALUES ('Default', :oc_token(256), 1, NOW(), NOW())
    $api_id = getLastId()
    DELETE FROM `<prefix>setting` WHERE key = 'config_api_id'
    INSERT INTO `<prefix>setting` (code, key, value) VALUES ('config', 'config_api_id', $api_id)

13. // Invoice prefix
    UPDATE `<prefix>setting` SET value = 'INV-<YYYY>-00' WHERE key = 'config_invoice_prefix'
```

⚠ **Khác biệt với `cli_install.php`**: CLI **không** set `config_language_*`, nhưng **có** set `config_encryption` = `oc_token(1024)`. Web installer **không** set `config_encryption` ⚠ → 2 luồng cài cho kết quả khác nhau.

### 23.7 Step 4 — Finish (`install/install.step_4`)

Render template với link tới catalog/admin, `promotion` (curl `https://www.opencart.com/index.php?route=api/install`), và `error_warning` (nhắc xóa thư mục `install/`).
**Không có** validation hay DB write.

### 23.8 CLI installer (`install/cli_install.php`)

**Usage**:
```bash
php install/cli_install.php install \
  --username admin --email email@example.com --password password \
  --http_server http://localhost/opencart/ --language en-gb \
  --db_driver mysqli --db_hostname localhost --db_username root \
  --db_password pass --db_database opencart --db_port 3306 --db_prefix oc_ \
  [--db_ssl_key ...] [--db_ssl_cert ...] [--db_ssl_ca ...]
```
**Defaults**: `username=admin, language=en-gb, db_driver=mysqli, db_hostname=localhost, db_password='', db_port=3306, db_prefix=oc_, db_ssl_*= ''`.

**Parse**: mỗi `--key value`; nếu `--key` không có value → `''`.
**Required**: `username, email, password, http_server, db_driver, db_hostname, db_username, db_password, db_database, db_port, db_prefix`. Thiếu → `ERROR: Following inputs were missing or invalid: <list>`.

**Pre-install checks** (gom tất cả lỗi, không dừng sớm):
| Check | Message |
|---|---|
| `PHP < 8.0` | `ERROR: You need to use PHP8.0+ or above for OpenCart to work!` |
| `!file_uploads` | `ERROR: file_uploads needs to be enabled!` |
| `session.auto_start` | `ERROR: OpenCart will not work with session.auto_start enabled!` |
| không có `mysqli/pdo/pgsql` | `ERROR: A database extension needs to be loaded in the php.ini for OpenCart to work!` |
| `!gd` | `ERROR: GD extension needs to be loaded for OpenCart to work!` |
| `!curl` | `ERROR: CURL extension needs to be loaded for OpenCart to work!` |
| `!iconv && !mbstring` | `ERROR: iconv OR mbstring extension needs to be loaded for OpenCart to work!` |
| `!openssl_encrypt` | `ERROR: OpenSSL extension needs to be loaded for OpenCart to work!` |
| `!is_file(config.php)` | `ERROR: config.php does not exist. You need to rename config-dist.php to config.php!` |
| `!is_writable(config.php)` | `ERROR: config.php needs to be writable for OpenCart to be installed!` |
| `!is_file(admin/config.php)` | `ERROR: admin/config.php does not exist. You need to rename admin/config-dist.php to admin/config.php!` |
| `!is_writable(admin/config.php)` | `ERROR: admin/config.php needs to be writable for OpenCart to be installed!` |

**Input validation**:
| Check | Message |
|---|---|
| `!oc_validate_length(username, 3, 20)` | `ERROR: Username must be between 3 and 20 characters!` |
| `oc_strlen(email) > 96 || !filter_var(email, FILTER_VALIDATE_EMAIL)` | `ERROR: E-Mail Address does not appear to be valid!` |
| `!is_file(install/opencart-<language>.sql)` | `ERROR: Install language not available!` |
| `db_password` khác rỗng && `!oc_validate_length(password, 5, 20)` | `ERROR: Password must be between 5 and 20 characters!` |

⚠ **Bug**: password chỉ được validate khi `db_password` khác rỗng — logic sai (nên validate password luôn).

**Thực thi**: DROP + CREATE bảng (giống `database()` nhưng kiểm tra `information_schema.COLUMNS` trước khi DROP), seed SQL, user, `config_email`, `config_encryption`, API, invoice prefix, ghi 2 config.php.
**Output**: `SUCCESS! OpenCart successfully installed on your server\nStore link: <http_server>\nAdmin link: <http_server>admin/`.

### 23.9 Upgrade path (`install/controller/upgrade/`)

**UI** (`install/upgrade/upgrade`):
```php
$data['server'] = <HTTP_SERVER bỏ segment cuối>;
$data['total']  = count(glob(DIR_APPLICATION . 'controller/upgrade/upgrade_*.php'));
```
→ Số bước upgrade = số file `upgrade_N.php` (hiện có **19** file: `upgrade_1` … `upgrade_19`).

**Mỗi bước** là 1 controller `install/upgrade/upgrade_N` với `index()` trả JSON `{success|error, next}`.
**`upgrade_1`** = migrate `config.php` (thêm `DIR_STORAGE`, `DB_SSL_*`, đổi cấu trúc thư mục).
**`upgrade_2`** = clear modification files (comment), các migration schema/data khác.
**`upgrade_18`** = seed `menu` table (bao gồm entry `marketplace/modification` — route **không tồn tại**).

**Trigger upgrade từ admin** (`tool/upgrade.install`):
```
1. download https://github.com/opencart/opencart/archive/<version>.zip → DIR_DOWNLOAD
2. mở zip, chỉ copy các entry bắt đầu 'opencart-<version>/upload/install/'
3. redirect HTTP_CATALOG . 'install/index.php?route=upgrade/upgrade_1&version=<v>&admin=<adminDir>'
```
→ **Business rule**: upgrade **chỉ thay thư mục `install/`**, không thay code lõi. Code lõi được thay bởi user (git pull / copy file).

### 23.10 Directory permissions yêu cầu

| Thư mục | Quyền | Ghi chú |
|---|---|---|
| `config.php` | **writable** | Installer ghi |
| `admin/config.php` | **writable** | Installer ghi |
| `system/storage/cache/` | writable | Cache file + Twig compile |
| `system/storage/logs/` | writable | `error.log` |
| `system/storage/session/` | writable | File session |
| `system/storage/download/` | writable | Upgrade zip |
| `system/storage/upload/` | writable | Upload tạm |
| `system/storage/marketplace/` | writable | `.ocmod.zip` staging |
| `image/` + `image/cache/` | writable | Resize |
| `extension/` | writable | Cài extension |
| `shop/` (SSR output) | writable | Task SSR tạo |

⚠ **Không có** bước kiểm tra quyền thư mục trong installer (chỉ kiểm tra 2 file `config.php`).

---

## 24. Validation Rules & Error Message Keys (tổng hợp)

### 24.1 Helper validation (`system/helper/general.php`)

| Function | Công thức | Ghi chú |
|---|---|---|
| `oc_token($length = 32)` | `substr(bin2hex(random_bytes($length)), 0, $length)` | ⚠ `$length` bytes → `2*$length` hex → cắt còn `$length` |
| `oc_get_ip()` | 6 header ưu tiên → `REMOTE_ADDR` | Xem 11.7 |
| `oc_strlen` | `mb_strlen` | |
| `oc_strpos` / `oc_strrpos` | `mb_strpos` / `mb_strrpos` | |
| `oc_substr` | `mb_substr` | |
| `oc_strtoupper` / `oc_strtolower` | `mb_strtoupper` / `mb_strtolower` | |
| `oc_validate_length($s, $min, $max)` | `oc_strlen(trim($s)) >= $min && <= $max` | **trim trước khi đo** |
| `oc_validate_email($email)` | `len <= 96` && có `@` && `filter_var(FILTER_VALIDATE_EMAIL)`; có `idn_to_ascii` thì convert domain | |
| `oc_validate_regex($s, $pattern)` | `filter_var($s, FILTER_VALIDATE_REGEXP, ['options'=>['regexp'=>html_entity_decode($pattern)]])` | |
| `oc_validate_ip($ip)` | `filter_var(FILTER_VALIDATE_IP)` | IPv4 + IPv6 |
| `oc_validate_filename($f)` | `!preg_match('/[^a-zA-Z\p{Cyrillic}0-9\.\-\_]+/u', $f)` | Cho chữ Latin + Cyrillic + số + `.-_` |
| `oc_validate_url($url)` | `filter_var(FILTER_VALIDATE_URL)` | |
| `oc_validate_path($keyword)` | `!preg_match('/[^\p{Latin}\p{Cyrillic}\p{Greek}0-9\/\-\_]+/u', $keyword)` | Cho Latin/Cyrillic/Greek + số + `/_-` |

**File/directory helpers**
| Function | Mô tả |
|---|---|
| `oc_file_read($file)` | `file_get_contents` nếu `is_file`, else `false` |
| `oc_file_write($file, $content, $append = false)` | `file_put_contents` (+`FILE_APPEND`) |
| `oc_file_delete($file)` | `unlink` nếu `is_file` |
| `oc_directory_read($dir, $recursive = false, $regex = '')` | BFS bằng stack, `scandir`, `sort()`. Trả path tuyệt đối; thư mục có `/` cuối. `$regex` lọc bằng `preg_match` |
| `oc_directory_create($path, $perm = 0777)` | `mkdir($path, $perm, true)` |
| `oc_directory_delete($dir)` | `oc_directory_read(recursive)` + `rsort` + unlink/rmdir + rmdir gốc |

### 24.2 Error keys theo module

**`marketplace/installer`**
| Key | Message |
|---|---|
| `error_permission` | Warning: You do not have permission to modify extensions! |
| `error_install` | Warning: Could not find install.json! |
| `error_install_invalid` | Warning: Invalid install.json! |
| `error_default` | Default extension could not be uninstalled or deleted! |
| `error_extension` | Installed extension could not be found! |
| `error_installed` | Extension already installed! |
| `error_uninstall` | There are %s extensions that need to be uninstalled before this extension can be safely removed! |
| `error_name` | Name must be between 3 and 128 characters! |
| `error_version` | Version must be between 3 and 128 characters! |
| `error_author` | Author must be between 3 and 128 characters! |
| `error_link` | Link must be between 3 and 128 characters! |
| `error_filename` | Filename must be between 5 and 128 characters! |
| `error_file` | Install file %s could not be found! |
| `error_file_exists` | File already exist! |
| `error_file_type` | Invalid file type! |
| `error_directory` | Install directory %s could not be found! |
| `error_directory_exists` | Path %s already exists! |
| `error_unzip` | Zip file could not be opened! |
| `error_upload` | File could not be uploaded! |
| `error_unknown` | An unknown error occurred! |
| `error_zip_exists` … `error_zip_seek` | (map ZipArchive error codes) |
| `error_upload_<N>` | (map `UPLOAD_ERR_*`) |
| `error_file_size` | (sprintf với `upload_max_filesize`) |

**`extension/<type>` (dùng chung)**
| Key | Message |
|---|---|
| `error_permission` | Warning: You do not have permission to modify <type>! |
| `error_extension` | Warning: Extension does not exist! |
| `error_name` | Module Name must be between 3 and 64 characters! |
| `error_code` | Extension required! |
| `error_default` | (language) Default extension could not be uninstalled or deleted! |

**`design/layout`**
| Key | Message |
|---|---|
| `error_permission` | |
| `error_name` | (3..64) |
| `error_default` | |
| `error_product` / `error_category` / `error_manufacturer` / `error_information` / `error_article` / `error_topic` | `sprintf` với số lượng |

**`marketplace/event` / `marketplace/startup` / `marketplace/ssr` / `marketplace/cron` / `marketplace/task`**
| Key | Message |
|---|---|
| `error_permission` | |
| `error_exists` | (cron, ssr: record không tồn tại) |
| `error_store` | (ssr) |
| `error_status` | (task.status: status không hợp lệ) |

**`marketplace/marketplace`**
| Key | Message |
|---|---|
| `error_permission` | |
| `error_api` | (thiếu opencart_username/secret) |
| `error_opencart` | (addComment: thiếu config) |
| `error_pin` | (purchase: thiếu pin) |
| `error_purchase` | (purchase thất bại) |
| `error_download` | (download thất bại) |
| `error_comment` | (addComment thất bại) |

**`marketplace/api`**
| Key | Message |
|---|---|
| `error_permission` | |
| `error_username` | |
| `error_secret` | |

**`tool/upgrade`**
| Key | Message |
|---|---|
| `error_permission` | |
| `error_version` | |
| `error_download` | |
| `error_file` | |
| `error_directory` | `sprintf(path)` |
| `error_copy` | `sprintf(source, destination)` |
| `error_unzip` | |

**`install/step_2`**
`error_version, error_open_basedir, error_file_upload, error_session, error_db, error_gd, error_curl, error_openssl, error_zip, error_mbstring, error_catalog_exist, error_catalog_writable, error_admin_exist, error_admin_writable`

**`install/step_3`**
`error_db_hostname, error_db_username, error_db_database, error_db_port, error_db_prefix, error_db_driver, error_db_connect, error_username, error_email, error_password, error_config`

**Runtime exceptions (không phải language key)**
| Message | Nơi throw |
|---|---|
| `Error: Database <key> required!` | `DB::__construct`, `MySQLi::__construct`, `PDO::__construct`, `PgSQL::__construct` |
| `Error: Could not load database adaptor <engine>!` | `DB::__construct` |
| `Error: Could not connect to the database please make sure the database server, username and password is correct!` | `MySQLi`, `PDO`, `PgSQL` |
| `Error: Could not load cache adaptor <adaptor> cache!` | `Cache::__construct` |
| `Error: Could not load session adaptor <adaptor> session!` | `Session::__construct` |
| `Error: Invalid session ID!` | `Session::start` |
| `Error: Could not load template adaptor <adaptor>!` | `Template::__construct` |
| `Error: Could not load template <filename>!` | `Template\Template::render`, `Template\Twig::render` (SyntaxError) |
| `Error: Could not load mail adaptor <adaptor>!` | `Mail::__construct` |
| `Error: E-Mail <field> required!` | `Mail\Mail::send`, `Mail\Smtp::send` |
| `Error: SMTP <field> required!` | `Mail\Smtp::send` |
| `Error: Could not load image <file>!` | `Image::__construct` |
| `Error: PHP GD is not installed!` | `Image::__construct` (`exit`) |
| `Error: Could not load controller <route>!` | `Factory::controller`, `Action::execute`, `Loader::controller` |
| `Error: Could not call controller <route>!` | `Action::execute`, `Loader::controller` |
| `Error: Could not load model <route>!` | `Factory::model`, `Loader::model`, `Loader::callback` |
| `Error: Could not call model <route>!` | `Loader::callback` |
| `Error: Could not load library <route>!` | `Factory::library`, `Loader::library` |
| `Error: Could not load helper <route>!` | `Loader::helper` |
| `Error: Could not call registry key <key>!` | `Controller::__get`, `Model::__get` |
| `Error: Could not call proxy key <key>!` | `Proxy::__get` |
| `Notice: Undefined property: Proxy::<method> in <file> on line <line>` | `Proxy::__call` |
| `Error: Calls to magic methods are not allowed!` | `Action::execute`, `Loader::controller` |

---

## 25. Sequence Diagrams

### 25.1 Extension install (từ upload đến enabled)

```mermaid
sequenceDiagram
    autonumber
    actor U as Admin
    participant C as marketplace/installer
    participant Z as ZipArchive
    participant DB as MySQL
    participant FS as Filesystem
    participant E as extension/<type>
    participant UG as user_group
    participant AL as Autoloader

    Note over U,FS: PHASE 1 — UPLOAD
    U->>C: POST installer.upload (file)
    C->>Z: open(tmp)
    Z-->>C: true | errorCode
    alt zip invalid
        C-->>U: {error: error_zip_*}
    end
    C->>C: validate length(5..128), suffix .ocmod.zip
    C->>FS: is_file(DIR_STORAGE/marketplace/<filename>)?
    alt đã tồn tại
        C-->>U: {error: error_file_exists}
    end
    C->>DB: getInstallByCode(code)
    alt đã cài
        C-->>U: {error: error_installed}
    end
    C->>FS: move_uploaded_file(tmp → DIR_STORAGE/marketplace/<filename>)
    C->>Z: getFromName('install.json')
    alt không có / invalid
        C-->>U: {error: error_install | error_install_invalid}
    end
    C->>DB: INSERT extension_install (status=0)
    C-->>U: {success: text_upload}

    Note over U,FS: PHASE 2 — GIẢI NÉN (batch 200 file)
    loop page = 1..N
        U->>C: GET installer.install?extension_install_id&page
        C->>DB: getInstall(id)
        C->>FS: is_file(zip) & is_dir(DIR_EXTENSION/code) checks
        C->>Z: open(zip, RDONLY)
        loop i in [start, end)
            C->>C: skip nếu path chứa '..' hoặc bắt đầu 'ocmod/'
            C->>FS: mkdir từng cấp + addPath()
            C->>FS: file_put_contents(nếu chưa tồn tại) + addPath()
            C->>DB: INSERT extension_path
        end
        C->>DB: UPDATE extension_install SET status = 1
        C-->>U: {text, next: page+1 | installer.vendor}
    end
    U->>C: GET installer.vendor
    C->>FS: oc_generate_vendor()
    C-->>U: {success}

    Note over U,FS: PHASE 3 — ĐĂNG KÝ EXTENSION
    U->>E: GET extension/<type>.install?extension&code
    E->>E: hasPermission('modify','extension/<type>')
    E->>FS: is_file(DIR_EXTENSION/<v>/admin/controller/<type>/<code>.php)
    alt thiếu file
        E-->>U: {error: error_extension}
    end
    E->>DB: SELECT extension WHERE type
    E->>DB: INSERT extension (extension, type, code)  [nếu chưa có]
    E->>UG: addPermission(group, 'access', route)
    E->>UG: addPermission(group, 'modify', route)
    E->>AL: register 4 namespace
    E->>E: template/language/config addPath
    E->>E: load->controller(<route>.install)
    E-->>U: {success: text_success}

    Note over U,FS: PHASE 4 — CẤU HÌNH & BẬT
    U->>E: GET extension/<v>/<type>/<code> (form)
    U->>E: POST <route>.save
    E->>DB: DELETE setting WHERE code='<type>_<code>' AND store_id
    E->>DB: INSERT setting (key='<type>_<code>_*', value, serialized)
    E-->>U: {success}
    Note over U,DB: Extension ENABLED khi setting <type>_<code>_status = 1
```

### 25.2 Event trigger

```mermaid
sequenceDiagram
    autonumber
    participant FW as framework.php
    participant L as Loader
    participant EV as Event
    participant A as Action
    participant F as Factory
    participant R as Registry
    participant H as Handler Controller
    participant M as Model (Proxy)

    Note over FW: BOOT
    FW->>EV: new Event(registry)
    FW->>EV: register(trigger, new Action(action), priority) cho mỗi config.action_event
    Note over FW: STARTUP
    FW->>L: controller('startup/event')
    L->>EV: register(...) cho mỗi row event (status=1)

    Note over FW: DISPATCH
    FW->>EV: trigger('controller/<trigger>/before', [&route, &args])
    EV->>EV: foreach data (đã sort priority ASC)
    EV->>EV: preg_match('/^'.pattern.'/', event)
    alt khớp
        EV->>A: execute(registry, args)
        A->>R: has('fallback_controller_<ctrl>')
        alt chưa có
            A->>F: controller(controller)
            F-->>A: new Controller(registry)
            A->>R: set('fallback_controller_<ctrl>', object)
        end
        A->>A: $callable = [object, method]
        A->>H: $callable(...args)   ← args by reference
        H-->>A: mixed
    end
    EV-->>FW: ''   (luôn rỗng)

    FW->>A: new Action(route)
    FW->>A: execute(registry, args)
    A->>H: index(...args)
    H->>L: model('catalog/product')
    L->>F: model(route)
    F-->>L: new Model(registry)
    L->>R: set('fallback_model_...', object)
    L->>L: new Proxy()
    loop mỗi public method
        L->>L: proxy->{method} = callback(route.method)
    end
    L->>R: set('model_catalog_product', proxy)

    H->>M: getProduct(id)
    M->>EV: trigger('model/catalog/product.getProduct/before', [&route, &args])
    EV->>H: (các handler khớp) — có thể đổi route/args
    M->>M: $object = factory->model(model) | registry
    M->>M: $output = $callable(...args)
    M->>EV: trigger('model/catalog/product.getProduct/after', [&route, &args, &output])
    M-->>H: $output

    H->>L: view('catalog/product', data)
    L->>EV: trigger('view/catalog/product/before', [&route, &data, &code, &output])
    alt output rỗng
        L->>L: template->render(route, data, code)
    end
    L->>EV: trigger('view/catalog/product/after', [&route, &data, &output])
    L-->>H: html

    H-->>A: html
    FW->>EV: trigger('controller/<trigger>/after', [&route, &args, &output])
    FW->>FW: response->output()
```

### 25.3 OCMOD apply — **KHÔNG TỒN TẠI** (mô tả thiết kế 3.x để tham chiếu)

```mermaid
sequenceDiagram
    autonumber
    actor U as Admin
    participant M as marketplace/modification
    participant P as XML Parser
    participant DB as MySQL
    participant FS as Filesystem
    participant AL as Autoloader

    Note over U,AL: ⚠ 5.0.0.0 ALPHA KHÔNG CÓ FLOW NÀY
    U->>M: POST modification.upload (xml hoặc .ocmod.zip)
    M->>P: simplexml_load_string(xml)
    P-->>M: DOM <modification>
    M->>DB: INSERT modification (code, name, xml, status=1)
    M->>M: rebuildCache()

    loop mỗi modification status=1, ORDER BY modification_id ASC
        M->>P: đọc <file path="..."> 
        M->>FS: đọc file gốc
        loop mỗi <operation>
            M->>M: tìm <search> trong nội dung
            alt tìm thấy
                M->>M: chèn/thay <add> theo position
            else không tìm thấy
                M->>M: error=skip → bỏ qua | log → ghi log | abort → dừng
            end
        end
        M->>FS: ghi file đã patch vào DIR_MODIFICATION/<path>
    end

    Note over AL: Runtime
    AL->>AL: load(class) → ưu tiên DIR_MODIFICATION/<path> trước DIR_APPLICATION/<path>
    Note over U,AL: Uninstall = xóa modification + xóa DIR_MODIFICATION → file gốc không bị sửa
```

### 25.4 Module render

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant FW as framework.php
    participant PC as product/category (controller)
    participant CL as common/column_left ⚠ missing
    participant LM as model/design/layout
    participant MM as model/setting/module
    participant MC as extension/<v>/module/<code>
    participant T as Template

    V->>FW: GET ?route=product/category&path=20
    FW->>PC: dispatch
    PC->>CL: load->controller('common/column_left')
    CL->>LM: getLayout('product/category')
    LM->>LM: SELECT * FROM layout_route<br/>WHERE 'product/category' LIKE route<br/>AND store_id = ? ORDER BY route DESC LIMIT 1
    LM-->>CL: layout_id = 3
    CL->>LM: getModules(3, 'column_left')
    LM-->>CL: [{code:'opencart.banner.1', position:'column_left', sort_order:2},<br/>{code:'opencart.category', position:'column_left', sort_order:1}]
    loop mỗi module (ORDER BY sort_order)
        CL->>CL: $part = explode('.', code)
        alt có $part[2] (nhiều instance)
            CL->>MM: getModule((int)$part[2])
            MM-->>CL: setting (JSON decoded)
        else 1 instance
            CL->>CL: setting = config.get('module_<code>_*')
        end
        CL->>MC: load->controller('extension/<v>/module/<code>', setting)
        MC->>T: load->view('extension/<v>/module/<code>', data)
        T-->>MC: html
        MC-->>CL: html | ''
        CL->>CL: append vào output
    end
    CL-->>PC: html (column_left)
    PC->>T: load->view('catalog/category', data + column_left + content_top + ...)
    T-->>PC: full html
    PC-->>FW: html
    FW->>V: 200 OK + html
```

### 25.5 Installer step flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant IDX as install/index.php
    participant FW as framework.php
    participant PA as pre-actions
    participant S1 as install/step_1
    participant S2 as install/step_2
    participant S3 as install/step_3
    participant S4 as install/step_4
    participant DB as MySQL
    participant FS as Filesystem

    U->>IDX: GET /install/
    IDX->>IDX: define APPLICATION='Install', HTTP_SERVER, HTTP_OPENCART, DIR_*
    IDX->>FW: require system/startup.php + system/framework.php
    FW->>PA: startup/database
    alt config.php tồn tại & size > 0
        PA->>FS: đọc config.php, define DB_*
        PA->>DB: new DB(option) → registry 'db'
    end
    FW->>PA: startup/install
    PA->>PA: registry document, url, language
    FW->>PA: startup/upgrade
    alt config.php tồn tại && route không phải upgrade/* hay install/step_4
        PA-->>FW: redirect upgrade/upgrade
    end
    FW->>S1: install/step_1 (action_default)
    S1-->>U: HTML license + Continue

    U->>S2: GET install/step_2?language=en-gb
    S2->>S2: kiểm tra PHP/open_basedir/extensions/config writable
    S2-->>U: HTML bảng requirements
    U->>S2: POST install/step_2.save
    alt có lỗi
        S2-->>U: {error: error_*}
    else pass
        S2-->>U: {redirect: install/step_3}
    end

    U->>S3: GET install/step_3
    S3-->>U: HTML form DB + admin user
    U->>S3: POST install/step_3.save
    S3->>DB: new DB(option)  (test connection)
    alt connect fail
        S3-->>U: {error:{warning: error_db_connect}}
    end
    S3->>S3: validate username/email/password
    S3->>S3: validate config.php writable
    S3->>DB: model_install_install->database(post)
    Note over DB: DROP 159 bảng → CREATE 159 bảng → seed SQL → user → setting → api
    S3->>FS: ghi config.php (Catalog)
    S3->>FS: ghi admin/config.php (Admin)
    S3-->>U: {redirect: install/step_4}

    U->>S4: GET install/step_4
    S4->>S4: curl opencart.com/api/install (promotion)
    S4-->>U: HTML "Installation complete" + cảnh báo xóa install/
```

### 25.6 Cron execution

```mermaid
sequenceDiagram
    autonumber
    participant OS as System crontab
    participant FW as framework.php (admin)
    participant LOGIN as startup/login
    participant CC as cron/cron
    participant DB as MySQL
    participant ACT as cron/<action>
    participant TQ as task queue
    participant W as Worker (marketplace/task.cli)

    OS->>FW: GET /admin/index.php?route=cron/cron
    FW->>LOGIN: startup/login
    LOGIN->>LOGIN: route 'cron/cron' nằm trong ignore → không cần login/token
    FW->>CC: dispatch
    CC->>DB: SELECT * FROM cron ORDER BY code ASC
    loop mỗi cron
        alt status = 1<br/>&& strtotime('+1 '.cycle, date_modified) < now + 10
            CC->>ACT: load->controller(action, cron_id, code, cycle, date_added, date_modified)
            alt action = cron/currency
                ACT->>DB: INSERT task (code='currency', action='task/admin/currency.refresh', status='pending')
            else action = cron/task
                ACT->>TQ: nếu không có task 'processing' → spawn worker
            else action = cron/gdpr | cron/subscription | cron/backup | cron/notification
                ACT->>ACT: xử lý nghiệp vụ
            end
            CC->>DB: UPDATE cron SET date_modified = NOW()
        end
    end
    CC-->>OS: 200 OK (rỗng)

    Note over TQ,W: TASK WORKER
    TQ->>W: shell_exec('php admin/index.php start &')
    W->>W: startup/cli → new Action('marketplace/task.cli')
    W->>DB: getTotalTasks(status='processing')
    alt có task processing
        W-->>W: return (chỉ 1 worker)
    end
    loop while còn task pending
        W->>DB: getTasks(status='pending', limit=1)
        W->>DB: UPDATE task SET status='processing'
        W->>ACT: load->controller(task.action, task.args)
        alt output['error']
            W->>DB: UPDATE task SET status='failed', response=error
            W->>DB: INSERT task_log (status=0)
        else output['success']
            W->>DB: UPDATE task SET status='complete', response=success
            W->>DB: DELETE task
            W->>DB: INSERT task_log (status=1)
        end
        W->>DB: getTasks(status='pending', limit=1) → nạp tiếp
        W->>W: usleep(2000)
    end
```

---

## 26. Flowcharts

### 26.1 Extension lifecycle

```mermaid
flowchart TD
    A[.ocmod.zip trong DIR_STORAGE/marketplace/] --> B{Có extension_install<br/>với code này?}
    B -- Không --> C[Đọc install.json<br/>INSERT extension_install status=0]
    B -- Có --> D{status?}
    C --> D
    D -- 0 --> E[installer.install<br/>giải nén batch 200]
    D -- 1 --> F{Đã có record<br/>trong bảng extension?}
    E --> E1{Còn file?}
    E1 -- Có --> E
    E1 -- Không --> G[installer.vendor<br/>oc_generate_vendor]
    G --> F
    F -- Chưa --> H[extension/&lt;type&gt;.install]
    F -- Rồi --> I[Form cấu hình]
    H --> H1{File admin controller<br/>tồn tại?}
    H1 -- Không --> H2[error_extension]
    H1 -- Có --> H3[INSERT extension<br/>+ permissions<br/>+ autoloader paths<br/>+ gọi .install]
    H3 --> I
    I --> J[POST &lt;route&gt;.save]
    J --> K[DELETE + INSERT setting<br/>&lt;type&gt;_&lt;code&gt;_*]
    K --> L{status = 1?}
    L -- Có --> M[ENABLED]
    L -- Không --> N[DISABLED]
    M --> O[extension/&lt;type&gt;.uninstall]
    N --> O
    O --> O1[DELETE extension<br/>DELETE setting code=&lt;type&gt;_&lt;code&gt;<br/>DELETE module + layout_module nếu module<br/>gọi .uninstall]
    O1 --> P[installer.uninstall]
    P --> P1{code == 'opencart'?}
    P1 -- Có --> P2[error_default]
    P1 -- Không --> P3{Còn extension con?}
    P3 -- Có --> P4[error_uninstall n]
    P3 -- Không --> P5[oc_directory_delete DIR_EXTENSION/code<br/>xóa từng extension_path nếu refcount &lt; 2<br/>status = 0]
    P5 --> Q[installer.delete]
    Q --> Q1[oc_file_delete zip<br/>DELETE extension_install]
    Q1 --> R[DELETED]
```

### 26.2 Event matching

```mermaid
flowchart TD
    A[trigger event, args] --> B[foreach data<br/>đã sort priority ASC]
    B --> C{Còn phần tử?}
    C -- Không --> Z[return '']
    C -- Có --> D[Lấy trigger đăng ký]
    D --> E["preg_quote(trigger, '/')"]
    E --> F["str_replace('\\*'→'.*', '\\?'→'.')"]
    F --> G["pattern = '/^' . result . '/'"]
    G --> H{preg_match pattern, event?}
    H -- Không --> C
    H -- Có --> I["action->execute(registry, args)"]
    I --> I1{method bắt đầu '__'?}
    I1 -- Có --> I2[return Exception<br/>magic methods not allowed]
    I1 -- Không --> J{registry có<br/>fallback_controller_&lt;ctrl&gt;?}
    J -- Có --> K[object = registry.get]
    J -- Không --> L[factory->controller]
    L --> M{object instanceof Controller?}
    K --> M
    M -- Không --> M1[return Exception<br/>Could not load controller]
    M -- Có --> N[registry.set fallback_controller]
    N --> O{is_callable [object, method]?}
    O -- Không --> O1[return Exception<br/>Could not call controller]
    O -- Có --> P["output = callable(...args)"]
    P --> Q[Bỏ qua output]
    Q --> C
```

### 26.3 Template resolution

```mermaid
flowchart TD
    A["load->view(route, data, code='')"] --> B["sanitize route: preg_replace('/[^a-zA-Z0-9_\\/]/','',route)"]
    B --> C["event->trigger('view/&lt;route&gt;/before', [&route, &data, &code, &output])"]
    C --> D{output != ''?}
    D -- Có --> E[Bỏ qua render<br/>dùng output từ event]
    D -- Không --> F["template->render(route, data, code)"]
    F --> G{adaptor?}
    G -- template --> H["file = DIR_TEMPLATE . route . '.tpl'"]
    G -- twig --> I["file = DIR_TEMPLATE . route . '.twig'"]
    H --> J[Duyệt segment route]
    I --> J
    J --> K{namespace hiện tại<br/>có trong path[]?}
    K -- Có --> L["file = path[namespace] + rest + ext"]
    K -- Không --> M{Còn segment?}
    L --> M
    M -- Có --> N[namespace += '/' + segment] --> K
    M -- Không --> O{code != ''?}
    O -- Có --> P["ArrayLoader([file => code])"]
    O -- Không --> Q["FilesystemLoader('./', DIR_OPENCART)"]
    P --> R["new Twig\Environment(loader, {charset, autoescape:false, debug:true, auto_reload:true, cache:DIR_CACHE/template/})"]
    Q --> R
    R --> S{Twig\Error\SyntaxError?}
    S -- Có --> T["throw Exception 'Could not load template <route>!'"]
    S -- Không --> U[return html]
    E --> V["event->trigger('view/&lt;route&gt;/after', [&route, &data, &output])"]
    U --> V
    V --> W[return output]
```

---

## 27. Edge Cases & Error Handling

### 27.1 Extension dependency missing

**Hiện trạng**: **KHÔNG CÓ** cơ chế dependency. `install.json` không có field `requires`/`dependencies`. Không có validate version compatibility.

**Hành vi thực tế khi thiếu dependency**:
| Tình huống | Kết quả |
|---|---|
| Extension A gọi `load->model('extension/vendorB/module/x')` nhưng B chưa cài | `Factory::model` trả `Exception` → `Loader::model` **throw** `Error: Could not load model extension/vendorB/module/x!` → **500** |
| Extension A gọi `load->library('extension/vendorB/Foo')` | `Loader::library` throw `Error: Could not load library ...` → **500** |
| Extension A gọi `load->helper('extension/vendorB/helper')` | `Loader::helper` throw `Error: Could not load helper ...` → **500** |
| Extension A gọi `load->controller('extension/vendorB/...')` | `Action::execute` trả `Exception`; `Loader::controller` trả `Exception` (không throw) → caller nhận object Exception → nếu không kiểm tra sẽ lỗi |
| Extension A đăng ký event trỏ tới handler không tồn tại | `Event::trigger` gọi `Action::execute` → trả `Exception`, **bị bỏ qua im lặng** (Event không kiểm tra) |
| Extension A đăng ký startup trỏ tới route không tồn tại | `startup/startup` gọi `load->controller` → trả `Exception`, **bị bỏ qua** |
| Extension A đăng ký cron trỏ tới route không tồn tại | `cron/cron` gọi `load->controller` → trả `Exception`, **bị bỏ qua**, `date_modified` vẫn update |
| Extension A đăng ký task trỏ tới route không tồn tại | `task.cli` bắt `Exception` → `output = ['error' => ...]` → task `failed` |

**Khuyến nghị rebuild**: thêm `requires: [{code, version}]` vào `install.json`, validate trước khi cài, và **fail-fast với thông báo rõ** thay vì silent skip.

### 27.2 Event recursion

**Kịch bản**: handler của `controller/x/before` gọi `load->controller('x')` → trigger lại `controller/x/before` → **đệ quy vô hạn** → stack overflow.

**Không có guard** trong `Event` hay `Loader`. Không có depth counter, không có "currently executing" set.

**Các biến thể recursion**:
| Kịch bản | Kết quả |
|---|---|
| Handler `view/a/before` set `$code` rồi gọi `load->view('a')` | Đệ quy vô hạn |
| Handler `model/x/y/before` đổi `$route` thành `x.y` (chính nó) | Đệ quy vô hạn |
| Handler `language/x/after` gọi `load->language('x')` | `Loader::language` trigger `language/x/before` + `after` → đệ quy |
| `event/language.before` set `language.backup` = JSON của `all()` → nếu `backup` đã có, `all()` chứa `backup` → **phình to theo cấp số nhân** |

**Cách code hiện tại "tránh" recursion**:
- `startup/language.after` dùng `$this->language->load(...)` **trực tiếp** (không qua `Loader::language`) → không trigger event. Comment ghi rõ: *"Use $this->language->load so it's not triggering infinite loops"*.
- `event/language.template` chỉ đọc, không gọi `load->view`.

**Khuyến nghị rebuild**: thêm `Event::$depth` + `Event::$executing[trigger]` set; giới hạn depth (ví dụ 10) và log warning.

### 27.3 OCMOD conflict

**Hiện trạng**: không áp dụng được vì OCMOD không tồn tại.

**Nếu implement (theo 3.x)**, các conflict cần xử lý:
| Conflict | Hành vi 3.x | Khuyến nghị |
|---|---|---|
| 2 modification cùng patch 1 `<search>` | Cả 2 áp dụng tuần tự (theo `modification_id`); modification sau thấy nội dung đã patch của trước | Ghi log "search matched multiple times" |
| `<search>` xuất hiện nhiều lần trong file | 3.x thay **tất cả** (hoặc chỉ lần đầu tùy version) | Chọn rõ: all hay first |
| `<search>` không tìm thấy | `error="skip"` (default) → bỏ qua; `log` → ghi log; `abort` → dừng | Log rõ để debug |
| 2 modification patch cùng file, modification A xóa đoạn mà B cần | B fail | Không thể tránh; cần document thứ tự |
| Modification patch file không tồn tại | Bỏ qua | Log warning |
| XML invalid | Không cài được | Validate schema trước khi lưu |

### 27.4 Failed install rollback

**Hiện trạng**: **KHÔNG CÓ TRANSACTION, KHÔNG CÓ ROLLBACK.**

| Điểm fail | Trạng thái còn lại | Cách khắc phục thủ công |
|---|---|---|
| `installer.upload` fail giữa chừng (sau `move_uploaded_file`, trước `addInstall`) | File zip nằm trong `DIR_STORAGE/marketplace/`, không có record | Xóa file thủ công |
| `installer.install` fail ở batch 3/10 | `extension_install.status = 1` (đã set ở batch 1), `extension_path` có 400 file, thư mục extension **không đầy đủ** | Chạy lại `installer.install` (nhưng `page=1` sẽ fail vì `error_directory_exists`) → phải `installer.uninstall` rồi làm lại |
| `extension/<type>.install` fail sau `INSERT extension` (ví dụ `.install` method throw) | Record `extension` tồn tại, permission đã cấp, nhưng extension chưa cấu hình | Uninstall rồi cài lại |
| `extension/<type>.save` fail giữa `DELETE` và `INSERT` | **Mất toàn bộ setting cũ** | Không thể khôi phục |
| `installer.uninstall` fail giữa chừng | Một số file đã xóa, `extension_path` còn lại, `status` vẫn 1 | Chạy lại |
| `installer.delete` fail sau `oc_file_delete` | Zip đã xóa, record còn | Xóa record thủ công |
| `install/step_3.save` fail sau `database()` (ví dụ không ghi được config.php) | **DB đã bị DROP + CREATE + seed**, config.php cũ | Phải chạy lại step_3 |

**Khuyến nghị rebuild**:
1. Bọc `installer.install` trong transaction DB (chỉ phần DB).
2. Ghi file vào thư mục tạm `DIR_EXTENSION/.tmp_<code>/` rồi `rename()` atomic khi xong.
3. `editSetting` dùng `INSERT ... ON DUPLICATE KEY UPDATE` thay vì DELETE+INSERT.
4. `install/step_3` backup `config.php` trước khi ghi.

### 27.5 Cache corruption

| Kịch bản | Hành vi hiện tại |
|---|---|
| File cache bị cắt cụt (disk full) | `json_decode` trả `null` → `get()` trả `null` (không phải `[]`) → caller `if (!$cache->get())` vẫn đúng (null falsy) |
| File cache chứa JSON không hợp lệ | `json_decode` trả `null` → như trên |
| Tên file cache bị strip ký tự → va chạm | 2 key khác nhau trả cùng dữ liệu → **dữ liệu sai** |
| Twig cache bị hỏng | Twig throw `RuntimeError` (không bị bắt) → **500**. Phải xóa `DIR_CACHE/template/` |
| Redis/Memcached down | `pconnect` throw `RedisException` (bị bắt trong Session\Redis nhưng **không** trong Cache\Redis) → **500** |
| APCu không có | `get` trả `[]`, `set` no-op → **cache không hoạt động nhưng không lỗi** |
| `DIR_CACHE` không writable | `file_put_contents` warning → bị `set_error_handler` biến thành `ErrorException` → **500** |
| Cache key chứa `/` | File engine strip → `cache.<key>.<expire>` có thể trùng; APCu/Redis giữ nguyên |

**Không có** cơ chế checksum/versioning cho cache → khi upgrade code, cache cũ vẫn dùng được → **dữ liệu lỗi thời**.

### 27.6 Session hijack

| Vector | Hiện trạng | Mức độ |
|---|---|---|
| `httponly => false` | JS đọc được `OCSESSID` | **Cao** — XSS → chiếm session |
| Không regenerate ID sau login | Session fixation | **Cao** |
| `SameSite = Strict` (default) | Giảm CSRF nhưng có thể phá flow OAuth/redirect | Trung bình |
| `secure` = `request.server['HTTPS']` | Nếu sau proxy không set `X-Forwarded-Proto` → cookie **không** secure | Trung bình |
| Session ID 26 hex chars (104 bits) | Đủ mạnh | OK |
| Không rotate ID định kỳ | Session tồn tại 24h | Thấp |
| `session.session_id varchar(32)` | API dùng token dài hơn → truncate → **va chạm session** | Trung bình |
| Admin `user_token` trong URL | Lộ qua Referer, log | Trung bình |
| `session_expire = 86400` (24h) | Khá dài cho admin | Thấp |

**Khuyến nghị rebuild**: `httponly=true`, `secure` theo config tường minh, regenerate ID sau login, rotate mỗi 30 phút, lưu `user_token` trong header thay vì URL.

### 27.7 Các edge case khác

| Case | Hành vi |
|---|---|
| 2 extension cùng `code` khác vendor | `getExtensionsByType` trả cả 2; auto-uninstall dùng `code` → **có thể xóa nhầm** |
| `layout_route.route` chứa `_` | `LIKE` coi `_` là wildcard 1 ký tự → khớp sai |
| `layout_module` cùng `sort_order` | Thứ tự không xác định (không có tie-breaker) |
| `module.setting` JSON invalid | `json_decode` trả `null` → `getModule` trả `[]` → module render với setting rỗng |
| `event.trigger` chứa `%` | `preg_quote` escape → an toàn |
| `event.action` rỗng | `new Action('')` → controller = `''`, method = `index` → `Factory::controller('')` → class `Opencart\Admin\Controller\` không tồn tại → Exception bị bỏ qua |
| `cron.cycle` không hợp lệ (ví dụ `hour`) | `strtotime('+1 hour')` hoạt động → cron chạy mỗi giờ (không có trong UI nhưng DB cho phép) |
| `task.code` trùng | `addTask` xóa task cũ (kể cả `processing`) → **worker đang chạy bị mất task** |
| `task` không có `success`/`error` trong output | Task **kẹt ở `processing` vĩnh viễn** → worker không bao giờ chạy tiếp (guard `getTotalTasks(['filter_status'=>'processing'])`) |
| `api_ip` rỗng | Mọi request API fail (403) |
| `api.status = 0` | Vẫn hoạt động (không kiểm tra) |
| `time` check bug `&&` | Không có hiệu lực → replay trong 15 phút |
| `oc_get_ip()` sau proxy | Tin header → spoofable |
| `installer.install` với zip có 0 file | `total = 0`, `end = 0`, vòng lặp không chạy, `status = 1` → extension "cài" nhưng rỗng |
| `installer.install` với zip có file `image/../../etc/passwd` | `..` bị chặn → skip |
| `install/step_3` với `db_prefix` rỗng | Hợp lệ (`preg_match` chỉ chạy nếu prefix khác rỗng) → bảng không prefix |
| `install/step_3` với `db_prefix` chứa `-` | `error_db_prefix` |
| 2 store cùng hostname | `getStoreByHostname` trả row đầu tiên (không ORDER BY) |

---

## 28. Extension Points cho bên thứ ba

### 28.1 Bảng tổng hợp

| # | Extension point | Cách dùng | Quyền năng |
|---|---|---|---|
| 1 | **Event (DB)** | INSERT vào `event` (code, trigger, action, status, sort_order) | Chèn logic vào **bất kỳ** controller/model/view/language/config nào |
| 2 | **Event (config tĩnh)** | Sửa `system/config/<app>.php` → `action_event` | Như trên nhưng cần sửa file (không khuyến khích) |
| 3 | **Startup (DB)** | INSERT vào `startup` (code, action=`admin/...` hoặc `catalog/...`, status, sort_order) | Chạy code **trước** mọi route |
| 4 | **Cron (DB)** | INSERT vào `cron` (code, cycle, action, status) | Chạy code theo lịch |
| 5 | **Task** | `model_setting_task->addTask([code, action, args])` | Chạy code **bất đồng bộ** qua worker |
| 6 | **SSR (DB)** | INSERT vào `ssr` (code, action=`task/catalog/<x>`, status) | Sinh dữ liệu tĩnh |
| 7 | **Module** | Tạo `extension/<v>/admin/controller/module/<code>.php` + `catalog/controller/module/<code>.php` | Thêm khối nội dung vào layout |
| 8 | **Payment** | `extension/<v>/{admin,catalog}/controller/payment/<code>.php` | Thêm phương thức thanh toán |
| 9 | **Shipping** | `extension/<v>/{admin,catalog}/controller/shipping/<code>.php` | Thêm phương thức vận chuyển |
| 10 | **Total** | `extension/<v>/{admin,catalog}/controller/total/<code>.php` | Thêm dòng tính tiền (sub_total, tax, shipping, coupon, …) |
| 11 | **Feed** | `extension/<v>/{admin,catalog}/controller/feed/<code>.php` | Xuất dữ liệu (Google Base, …) |
| 12 | **Fraud** | `extension/<v>/{admin,catalog}/controller/fraud/<code>.php` | Chặn/kiểm tra đơn hàng |
| 13 | **Captcha** | `extension/<v>/{admin,catalog}/controller/captcha/<code>.php` | Thêm CAPTCHA |
| 14 | **Analytics** | `extension/<v>/{admin,catalog}/controller/analytics/<code>.php` | Thêm tracking |
| 15 | **Currency** | `extension/<v>/{admin,catalog}/controller/currency/<code>.php` | Nguồn tỷ giá |
| 16 | **Dashboard** | `extension/<v>/admin/controller/dashboard/<code>.php` | Widget dashboard |
| 17 | **Report** | `extension/<v>/admin/controller/report/<code>.php` | Báo cáo |
| 18 | **Theme** | `extension/<v>/{admin,catalog}/controller/theme/<code>.php` + `catalog/view/template/` | Theme |
| 19 | **Language pack** | `extension/<v>/catalog/language/<code>/...` + record trong `language` với `extension` = `<v>` | Gói ngôn ngữ |
| 20 | **Template override** | `extension/<v>/catalog/view/template/<route>.twig` | Ghi đè template storefront |
| 21 | **DB template override** | INSERT vào `template` (route, code, store_id, status) | Ghi đè template bằng DB (⚠ chưa hoạt động) |
| 22 | **Translation override** | INSERT vào `translation` + `translation_description` | Ghi đè chuỗi dịch (⚠ bug JOIN) |
| 23 | **SEO URL** | INSERT vào `seo_url` | URL thân thiện |
| 24 | **SEO Regex** | INSERT vào `seo_regex` | Pattern URL động |
| 25 | **Layout** | INSERT vào `layout`, `layout_route`, `layout_module` | Bố cục trang |
| 26 | **API** | INSERT vào `api` + `api_ip` | Truy cập API |
| 27 | **Mail template** | `extension/<v>/catalog/view/template/mail/<x>.twig` + event `mail/*` | Mẫu email |
| 28 | **Url rewrite** | `$this->url->addRewrite($object)` với `rewrite(string $url): string` | Tự định nghĩa URL |
| 29 | **Autoloader** | `$this->autoloader->register($namespace, $directory, $psr4)` | Đăng ký namespace mới |
| 30 | **Config path** | `$this->config->addPath($namespace, $directory)` | Thêm thư mục config |
| 31 | **Template path** | `$this->template->addPath($namespace, $directory)` | Thêm thư mục template |
| 32 | **Language path** | `$this->language->addPath($namespace, $directory)` | Thêm thư mục ngôn ngữ |
| 33 | **Registry** | `$this->registry->set($key, $object)` | Chia sẻ service toàn cục |
| 34 | **Document** | `addStyle/addScript/addLink/addMeta` | Thêm asset/meta vào `<head>` |
| 35 | **Response** | `addHeader/setOutput/redirect/setCompression` | Kiểm soát HTTP response |
| 36 | **Cache** | `$this->cache->get/set/delete` | Cache riêng |
| 37 | **Helper** | `extension/<v>/system/helper/<name>.php` + `load->helper('extension/<v>/<name>')` | Hàm tiện ích |
| 38 | **Library** | `extension/<v>/system/library/<Name>.php` + `load->library('extension/<v>/<Name>')` | Class tiện ích |
| 39 | **Vendor (Composer)** | Đặt package vào `system/storage/vendor/` + `oc_generate_vendor()` | Thư viện Composer |
| 40 | **Model override** | Event `model/<route>/before` đổi `$route` | Thay thế model |

### 28.2 Event trigger "catalog" đầy đủ (những gì có thể hook)

**Controller** (mọi controller, kể cả extension):
```
controller/<route>/before   [&$route, &$args]
controller/<route>/after    [&$route, &$args, &$output]
```

**Model** (mọi public method):
```
model/<route>.<method>/before   [&$route, &$args]
model/<route>.<method>/after    [&$route, &$args, &$output]
```

**View**:
```
view/<route>/before   [&$route, &$data, &$code, &$output]
view/<route>/after    [&$route, &$data, &$output]
```

**Language**:
```
language/<route>/before   [&$route, &$prefix, &$code]
language/<route>/after    [&$route, &$prefix, &$code, &$output]
```

**Config**:
```
config/<route>/before   [&$route]
config/<route>/after    [&$route, &$output]
```

### 28.3 Những gì KHÔNG thể hook (giới hạn)

| Không thể | Lý do |
|---|---|
| Thay đổi `action_pre_action` runtime | Đọc 1 lần trong `framework.php` trước khi event sẵn sàng |
| Thay đổi `action_error` / `action_default` runtime | Đọc 1 lần trong `framework.php` |
| Chặn `Response::output()` | Không có event |
| Hook vào `Factory`/`Autoloader` | Không có event |
| Hook vào `Session::start/close` | Không có event |
| Hook vào `Cache` | Không có event |
| Hook vào `DB::query` | Không có event |
| Hook vào `Request::__construct` | Chạy trước event |
| Thay đổi template engine | Không có event |
| Thêm Twig function/filter | Twig adaptor không expose |
| Thay đổi thứ tự `action_pre_action` | Chỉ sửa config file |

### 28.4 Checklist cho third-party developer

```
□ Tạo extension/<vendor>/install.json với name, description, version, author, link
□ Tạo extension/<vendor>/admin/controller/<type>/<code>.php  (BẮT BUỘC)
□ Tạo extension/<vendor>/catalog/controller/<type>/<code>.php (nếu cần storefront)
□ Tạo extension/<vendor>/admin/language/en-gb/<type>/<code>.php
□ Tạo extension/<vendor>/catalog/language/en-gb/<type>/<code>.php
□ Tạo extension/<vendor>/admin/view/template/<type>/<code>.twig
□ Tạo extension/<vendor>/catalog/view/template/<type>/<code>.twig
□ Đặt prefix language key = <code> (load->language(route, <code>))
□ Dùng setting key = <type>_<code>_<field>
□ Nếu cần hook: INSERT event (code, trigger, action, status=1, sort_order)
□ Nếu cần chạy sớm: INSERT startup (code, action='admin/...'|'catalog/...', status=1, sort_order)
□ Nếu cần chạy định kỳ: INSERT cron (code, cycle, action, status)
□ Nếu cần async: dùng addTask
□ Nếu cần hook model: trigger = 'catalog/model/<route>.<method>/after'
□ Đóng gói: zip toàn bộ thư mục extension/<vendor>/ + install.json ở root
□ Đặt tên file: <code>.ocmod.zip
□ Test: upload → install files → install → configure → enable → uninstall
```

---

## 29. Open Questions / Ambiguities

| # | Câu hỏi | Bằng chứng | Đề xuất |
|---|---|---|---|
| 1 | OCMOD có được implement lại ở 5.x không? | Không có code, chỉ có bảng + menu chết + language key | **Quyết định ở cấp kiến trúc**: bỏ hẳn hoặc implement theo mục 6.3 |
| 2 | `theme` table có được tạo lại không? | `catalog/model/design/theme.php` query bảng `theme` không tồn tại; `event/theme` bị comment | Tạo bảng `theme` hoặc xóa model + event stub |
| 3 | Catalog template dùng `.html` hay `.twig`? | 70 file `.html`, 16 file `.twig` (chỉ mail), adaptor tìm `.twig` | **Chọn `.twig`** và migrate 70 file |
| 4 | `catalog/controller/common/{header,footer,column_left,column_right,content_top,content_bottom}.php` ở đâu? | Không tồn tại, nhưng được gọi ở hầu hết controller | **Phải tạo** — đây là blocker của storefront |
| 5 | `admin/controller/tool/installer.php` (route `tool/installer.upload`) | `installer.index` sinh link nhưng controller không tồn tại | Đổi link thành `marketplace/installer.upload` |
| 6 | `system/helper/vendor.php` (`oc_generate_vendor`) | Không tồn tại; `installer.vendor` gọi nó | Tạo helper hoặc bỏ bước vendor |
| 7 | `model/setting/api.php` (dùng trong `startup/session` cho `api_token`) | Không tồn tại | Tạo model hoặc bỏ API session flow |
| 8 | `session.session_id varchar(32)` vs ID 26 chars vs API token dài | Schema 32, sinh 26, API token có thể > 32 | Tăng lên `varchar(64)` |
| 9 | Catalog `startup/event` không check `status` | So sánh với admin có check | **Bug** — thêm check |
| 10 | `startup` sort theo `code ASC, sort_order ASC` | Model `getStartups` | Đổi thành `sort_order ASC, code ASC` |
| 11 | `event/translation` không JOIN `translation_description` | `$result['key']` undefined | Sửa query JOIN |
| 12 | `startup/api` không check `api.status` | `getApiByUsername` không filter | Thêm `AND status = 1` |
| 13 | `startup/api` time check dùng `&&` | `if ($time < $start && $time > $end)` | Đổi thành `\|\|` |
| 14 | `extension/marketplace.php` dùng `language_<code>_status` | Copy-paste từ `extension/language.php` | Đổi thành `marketplace_<code>_status` |
| 15 | `installer.uninstall` không xóa `extension_path` khi `delete` | `delete()` chỉ xóa `extension_install` | Thêm `DELETE extension_path` |
| 16 | `uninstall` không xóa `user_group.permission` | Không có `removePermission` call | Thêm |
| 17 | `installer.install` set `status = 1` ở **mỗi** batch | Không đợi batch cuối | Chỉ set khi `end >= total` |
| 18 | `installer.install` không ghi đè file | `!is_file` guard | Cần cơ chế upgrade (ví dụ `--force` flag) |
| 19 | `editSetting` DELETE+INSERT không transaction | `admin/model/setting/setting.php` | Dùng upsert |
| 20 | `install/step_3` không set `config_encryption` (CLI có set) | So sánh 2 luồng | Thêm vào web installer |
| 21 | `install/step_2.save` set `error_open_basedir` vô điều kiện | Code bug | Sửa logic |
| 22 | `cli_install` chỉ validate password khi `db_password` khác rỗng | Code bug | Validate luôn |
| 23 | `Mail::addAttachment` ghi vào `$this->attachments` không khai báo | Dynamic property | Khai báo `protected array $attachments = []` |
| 24 | `Mail\Smtp` không hỗ trợ SMTPS (465) / AUTH PLAIN | Code | Thêm |
| 25 | `Image::filter/text/merge` là private | Code | Đổi thành public |
| 26 | `Image::resize` luôn letterbox, không crop | Code | Thêm option `crop` |
| 27 | `Document` không có schema.org | Code | Thêm `addSchema()` |
| 28 | `Response` không có `setStatus()` | Code | Thêm |
| 29 | `Request::clean` áp dụng cho `$_SERVER` | Code | Bỏ escape cho SERVER |
| 30 | Twig `autoescape=false` + `debug=true` | `template/twig.php` | Tắt ở production |
| 31 | `Cache\File` strip ký tự key → va chạm | `cache/file.php` | Dùng hash |
| 32 | `Cache\Redis::set` không atomic | `cache/redis.php` | Dùng `setex` |
| 33 | `Session` cookie `httponly=false` | `startup/session` | Đổi `true` |
| 34 | Không regenerate session ID sau login | Không có code | Thêm |
| 35 | `layout_route.route` dùng `LIKE` với `_` wildcard | `model/design/layout.php` | Escape `_` hoặc dùng so sánh khác |
| 36 | `layout_module` không có tie-breaker `sort_order` | `getModules` | Thêm `, layout_module_id` |
| 37 | `module.setting` không có `store_id` | Schema | Thêm nếu cần multi-store per instance |
| 38 | `task.cli` truyền `$args` by-value cho tham số by-ref | `task/cli` + `task/catalog/article` | Đổi signature hoặc truyền biến |
| 39 | Task không có `success`/`error` → kẹt `processing` | `task.cli` | Thêm timeout + reset |
| 40 | `addTask` xóa task `processing` cùng code | `model/setting/task.php` | Chỉ xóa `pending`/`failed` |
| 41 | `cron.cycle` không có whitelist | Schema varchar(12) | Thêm enum |
| 42 | `marketplace/marketplace.getList` pagination link sai route (`marketing/...`) | Code | Đổi `marketplace/marketplace.list` |
| 43 | `marketplace/download` dùng `file_get_contents(URL từ server)` | Code | Whitelist domain, dùng curl có validate |
| 44 | `installer.upload` ghi đè `$json['error']` mỗi bước | Code | Tích lũy lỗi |
| 45 | `extension/module.getList` auto-uninstall theo `code` (bỏ vendor) | Code | So sánh cả vendor + code |
| 46 | `event`/`startup`/`cron`/`ssr` không có UNIQUE constraint | Schema | Thêm unique `(code)` hoặc `(code, trigger)` |
| 47 | `extension` không có UNIQUE `(extension, type, code)` | Schema | Thêm |
| 48 | `installer.install` không kiểm tra `install.json` version compatibility | Code | Thêm `requires` |
| 49 | `common/developer.clear` trỏ `DIR_CATALOG/view/html/` không tồn tại | Code | Sửa path hoặc bỏ |
| 50 | `admin/model/design/sass.php` rỗng | File 0 byte | Implement hoặc xóa |

---

## 30. Phụ lục

### 30.1 Bảng DB liên quan — quick reference

| Bảng | PK | Cột chính | Dùng bởi |
|---|---|---|---|
| `extension` | `extension_id` | extension, type, code | `model/setting/extension` |
| `extension_install` | `extension_install_id` | extension_id, extension_download_id, name, description, code, version, author, link, status, date_added | `marketplace/installer`, `startup/extension` |
| `extension_path` | `extension_path_id` | extension_install_id, path (indexed) | `marketplace/installer` |
| `modification` | `modification_id` | extension_install_id, name, description, code, author, version, link, xml, status, date_added | **KHÔNG DÙNG** |
| `event` | `event_id` | code(128), description, trigger(text), action(text), status, sort_order | `startup/event`, `marketplace/event` |
| `startup` | `startup_id` | code(64), description, action, status, sort_order | `startup/startup`, `marketplace/startup` |
| `ssr` | `ssr_id` | code(64), description, action, status, date_modified | `marketplace/ssr`, `common/developer` |
| `cron` | `cron_id` | code(128), description, cycle(12), action, status, date_added, date_modified | `cron/cron`, `marketplace/cron` |
| `task` | `task_id` | code(128), action(255), args(text), response(text), status(enum), date_added, date_modified | `marketplace/task`, `cron/task` |
| `task_log` | `task_log_id` | code(128), comment(text), status, date_added | `marketplace/task` |
| `setting` | `setting_id` | store_id, code(128), key(128), value(mediumtext), serialized | toàn hệ thống |
| `module` | `module_id` | name(64), code(64), setting(mediumtext) | `setting/module` |
| `layout` | `layout_id` | name(64) | `design/layout` |
| `layout_module` | `layout_module_id` | layout_id, code(64), position(14), sort_order | `design/layout` |
| `layout_route` | `layout_route_id` | layout_id, store_id, route(64) | `design/layout` |
| `template` | `template_id` | store_id, route(64), code(mediumtext), status, date_added | `design/template` (**chưa consumer**) |
| `translation` | (`translation_id`,`store_id`,`language_id`) | route(64), status, date_added | `design/translation` |
| `translation_description` | `translation_description_id` | translation_id, key(64), value(text) | `design/translation` |
| `seo_url` | `seo_url_id` | store_id, language_id, key(64), value(255), keyword(768), sort_order | `design/seo_url` |
| `seo_regex` | `seo_regex_id` | key(64), match(255), replace(255), keyword(255), value(255), sort_order | `design/seo_regex` |
| `api` | `api_id` | username(64), key(text), status, date_added, date_modified | `user/api` |
| `api_ip` | `api_ip_id` | api_id, ip(40) | `user/api` |
| `api_history` | `api_history_id` | api_id, call(32), ip(40), date_added | `user/api` |
| `session` | `session_id` | data(mediumtext), expire(datetime) | `session/db` |
| `user_group` | `user_group_id` | name(64), permission(text JSON) | `user/user_group` |

### 30.2 Route map — Extension framework

**Admin**
```
GET  marketplace/extension                         → trang Extension Marketplace (tabs)
GET  extension/<type>                              → list (JSON-ish HTML)
GET  extension/<type>.getList                      → HTML list
GET  extension/<type>.install?extension&code       → JSON
GET  extension/<type>.uninstall?extension&code     → JSON
GET  extension/module                              → list modules
GET  extension/module.getList                      → HTML
GET  extension/module.install?extension&code       → JSON
GET  extension/module.uninstall?extension&code     → JSON
GET  extension/<v>/<type>/<code>[?module_id]       → form
POST extension/<v>/<type>/<code>.save              → JSON
GET  extension/<v>/module/<code>.add               → JSON
GET  extension/<v>/module/<code>.delete?module_id  → JSON
GET  marketplace/installer                         → trang installer
GET  marketplace/installer.list                    → HTML
POST marketplace/installer.upload                  → JSON
GET  marketplace/installer.install?id&page         → JSON
GET  marketplace/installer.vendor                  → JSON
GET  marketplace/installer.uninstall?id            → JSON
GET  marketplace/installer.delete?id               → JSON
GET  marketplace/marketplace                       → trang marketplace
GET  marketplace/marketplace.list                  → HTML
GET  marketplace/marketplace.info?extension_id     → trang chi tiết
GET  marketplace/marketplace.extension?extension_id→ HTML downloads
POST marketplace/marketplace.purchase              → JSON
GET  marketplace/marketplace.download?ids          → JSON
GET  marketplace/marketplace.comment               → HTML
POST marketplace/marketplace.addcomment            → JSON
GET  marketplace/marketplace.reply                 → HTML
GET  marketplace/api                               → form
POST marketplace/api.save                          → JSON
GET  marketplace/promotion[?type]                  → HTML widget
GET  marketplace/event                             → list
GET  marketplace/event.list                        → HTML
POST marketplace/event.enable|disable|delete       → JSON
GET  marketplace/startup                           → list
GET  marketplace/startup.list                      → HTML
POST marketplace/startup.enable|disable|delete     → JSON
GET  marketplace/ssr                               → list
GET  marketplace/ssr.list                          → HTML
GET  marketplace/ssr.run?ssr_id&store_id           → JSON
POST marketplace/ssr.enable|disable|delete         → JSON
GET  marketplace/cron                              → list
GET  marketplace/cron.list                         → HTML
GET  marketplace/cron.run?cron_id                  → JSON
POST marketplace/cron.enable|disable|delete        → JSON
GET  marketplace/task                              → dashboard
GET  marketplace/task.list                         → HTML
GET  marketplace/task.start                        → JSON
GET  marketplace/task.cli                          → (CLI)
GET  marketplace/task.clear                        → JSON
POST marketplace/task.delete|status                → JSON
GET  marketplace/task.log                          → HTML
GET  design/layout                                 → list
GET  design/layout.list                            → HTML
GET  design/layout.form[?layout_id]                → form
POST design/layout.save                            → JSON
POST design/layout.delete                          → JSON
GET  design/template | translation | seo_url | seo_regex (+ .form/.save/.delete/.list)
GET  common/developer                              → form (run SSR, clear cache)
POST common/developer.run                          → JSON
GET  common/developer.clear|cache|vendor           → JSON
GET  tool/upgrade                                  → trang upgrade
GET  tool/upgrade.download?version                 → JSON
GET  tool/upgrade.install?version                  → JSON
```

**Catalog**
```
GET  cron/cron                                     → chạy cron (không cần auth)
GET  api/order | api/subscription                  → API (cần signature)
```

**Install**
```
GET  install/step_1 | step_2 | step_3 | step_4
POST install/step_2.save | step_3.save
GET  install/promotion                             → HTML (curl opencart.com)
GET  upgrade/upgrade                               → trang upgrade
GET  upgrade/upgrade_1 .. upgrade_19               → từng bước (JSON)
```

### 30.3 Constants & config keys

| Constant | Định nghĩa | Giá trị |
|---|---|---|
| `VERSION` | `admin/index.php`, `action.php` | `'5.0.0.0 Alpha'` |
| `APPLICATION` | `config.php` | `'Catalog'` \| `'Admin'` \| `'Install'` |
| `OPENCART_SERVER` | `admin/config.php` | `'https://www.opencart.com/'` |
| `CACHE_PREFIX` | `config.php` | hash của đường dẫn cài đặt |
| `CACHE_HOSTNAME` | `config.php` | host Redis/Memcached |
| `CACHE_PORT` | `config.php` | port Redis/Memcached |
| `HTTP_SERVER` | `config.php` | URL admin/catalog |
| `HTTP_CATALOG` | `admin/config.php` | URL storefront |
| `HTTP_OPENCART` | `install/index.php` | URL gốc |
| `DIR_OPENCART` | `config.php` | thư mục gốc |
| `DIR_APPLICATION` | `config.php` | `catalog/` hoặc `admin/` |
| `DIR_SYSTEM` | `config.php` | `system/` |
| `DIR_EXTENSION` | `config.php` | `extension/` |
| `DIR_IMAGE` | `config.php` | `image/` |
| `DIR_STORAGE` | `config.php` | `system/storage/` |
| `DIR_LANGUAGE` | `config.php` | `<app>/language/` |
| `DIR_TEMPLATE` | `config.php` | `<app>/view/template/` |
| `DIR_CONFIG` | `config.php` | `system/config/` |
| `DIR_CACHE` | `config.php` | `system/storage/cache/` |
| `DIR_DOWNLOAD` | `config.php` | `system/storage/download/` |
| `DIR_LOGS` | `config.php` | `system/storage/logs/` |
| `DIR_SESSION` | `config.php` | `system/storage/session/` |
| `DIR_UPLOAD` | `config.php` | `system/storage/upload/` |
| `DIR_CATALOG` | `admin/config.php` | `catalog/` |
| `DB_DRIVER` | `config.php` | `mysqli` \| `pdo` \| `pgsql` |
| `DB_HOSTNAME` / `DB_USERNAME` / `DB_PASSWORD` / `DB_DATABASE` / `DB_PORT` / `DB_PREFIX` | `config.php` | |
| `DB_SSL_KEY` / `DB_SSL_CERT` / `DB_SSL_CA` | `config.php` | |

### 30.4 Glossary (Việt — Anh)

| Việt | Anh | Định nghĩa |
|---|---|---|
| Tiện ích mở rộng | Extension | Gói phần mềm mở rộng (vendor + type + code) |
| Loại tiện ích | Extension type | payment, shipping, total, module, … |
| Mã tiện ích | Extension code | Định danh trong loại |
| Nhà cung cấp | Vendor | Thư mục gốc trong `extension/` |
| Sự kiện | Event | Hook theo trigger regex |
| Bộ kích hoạt | Trigger | Chuỗi pattern (`*`, `?`) |
| Hành động | Action | Route thực thi |
| Ưu tiên | Priority / sort_order | Số nhỏ chạy trước |
| Khởi động | Startup | Code chạy trước route |
| Tác vụ | Task | Công việc trong queue |
| Lịch | Cron | Tác vụ theo lịch |
| Bố cục | Layout | Tập hợp module theo position |
| Vị trí | Position | column_left, content_top, content_bottom, column_right |
| Ghi đè | Override | Thay template/translation |
| Chợ ứng dụng | Marketplace | opencart.com extension store |
| Cài đặt | Install | Đăng ký extension vào DB |
| Gỡ cài đặt | Uninstall | Xóa đăng ký + file |
| Kích hoạt | Enable | `status = 1` |
| Vô hiệu | Disable | `status = 0` |
| Phiên | Session | Trạng thái người dùng |
| Bộ nhớ đệm | Cache | Lưu trữ tạm |
| Mẫu | Template | File `.twig` / `.tpl` |
| Ngôn ngữ | Language | File `$_['key'] = 'value'` |
| Đường dẫn | Route | Chuỗi `a/b/c` |

---

**HẾT TÀI LIỆU**

> Tài liệu này bao phủ: extension model & lifecycle, event system, startup, SSR, OCMOD (kết luận không tồn tại), marketplace, module/layout rendering, theme, cron/task, API, cache, session, DB abstraction, template engine, language, mail, image, URL, document, response, request, installer, validation rules, 6 sequence diagrams, 3 flowcharts, 50 edge cases & open questions, 40 extension points.
>
> **3 finding quan trọng nhất cho team rebuild**:
> 1. **OCMOD không tồn tại** — phải quyết định bỏ hay implement lại.
> 2. **Storefront không render được** — thiếu 6 controller `common/*` và 70 template `.html` chưa migrate sang `.twig`.
> 3. **Không có transaction/rollback** ở bất kỳ luồng cài đặt nào — cần thiết kế lại toàn bộ installer theo hướng atomic.

---

## Phụ lục D — Danh mục core module (layout widget)

Mỗi module là một extension `type = module`, code `<vendor>.<code>`, render qua `layout_module` → `load->controller('extension/<vendor>/module/<code>', $setting)`.

| Module | Settings keys | Nguồn dữ liệu | Ghi chú |
|---|---|---|---|
| `account` | — | session customer | Menu tài khoản; link kèm `customer_token` nếu logged |
| `banner` | `banner_id`, `width`, `height`, `items`, `controls`, `indicators`, `interval`, `effect` | `banner` + `banner_image` | Carousel |
| `bestseller` | `axis`, `limit` | `product` ORDER BY `sales DESC` | Chỉ product `status=1`, store, date_available |
| `blog` | `limit`, `sort`, `order` | `article` | Danh sách bài viết |
| `category` | — | `category` tree | Menu danh mục |
| `featured` | `axis`, `product[]` | `product` theo danh sách id | |
| `filter` | — | `filter_group` | Bộ lọc |
| `information` | — | `information` | Menu trang thông tin |
| `latest` | `axis`, `limit` | `product` ORDER BY `date_added DESC` | |
| `special` | `axis`, `limit` | `product_discount` qty=1 | "Special" = discount tier qty=1 |
| `topic` | — | `topic` | Menu chủ đề CMS |

**Quy ước chung của module:**
- `index(array $setting): string` — trả HTML hoặc `''` nếu không có dữ liệu.
- Giá hiển thị: `tax->calculate(price, tax_class_id, config_tax)`; ẩn nếu `!customer->isLogged() && config_customer_price`.
- Ảnh: `tool/image->resize(image, config_image_thumb_width, config_image_thumb_height)`; fallback `placeholder.png`.
- Link sản phẩm: `url->link('product/product', 'language=<lang>&product_id=<id>')`.
- Mô tả ngắn: `oc_substr(strip_tags(html_entity_decode(description)), 0, config_product_description_length) . '..'`.
- Mỗi sản phẩm render qua `load->controller('product/thumb', $product_data)`.
