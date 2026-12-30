# 02. Tài khoản, đăng nhập và nhóm

Quy ước đọc: [CONVENTIONS.md](CONVENTIONS.md). Mã rule: `BR-ACC-xxx`.

## 1. Mục đích và phạm vi

Tài liệu này mô tả:

- người dùng, nhóm, người dùng ẩn danh, địa chỉ email, tùy chọn cá nhân;
- đăng ký, kích hoạt, đăng nhập, quên mật khẩu, 2FA, phiên làm việc, tự động đăng nhập;
- xác thực qua LDAP, API key, atom key, HTTP Basic, OAuth2;
- sudo mode, avatar, trang My account và My page;
- quản trị tài khoản và nhóm, xóa tài khoản và dọn tham chiếu.

Thuộc tài liệu khác:

| Nội dung | Xem |
|---|---|
| Role, permission, ai nhìn thấy principal nào (BR-AUTH-044..046), quyền khi dùng OAuth (BR-AUTH-010, 011), phản hồi khi bị từ chối (BR-AUTH-090..096) | [01-authorization.md](01-authorization.md) |
| Role của nhóm truyền sang thành viên trong nhóm | [03-projects.md](03-projects.md) |
| Custom field của user và group | [05-custom-fields.md](05-custom-fields.md) |
| Bộ lọc danh sách user, import user bằng CSV | [06-queries-import-export.md](06-queries-import-export.md) |
| Nội dung và người nhận email, lọc theo `mail_notification` | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| Định dạng request/response của REST API | [12-rest-api.md](12-rest-api.md) |
| Danh sách setting, tác vụ nền | [13-settings-system.md](13-settings-system.md) |
| Kiểu cột vật lý | [14-data-dictionary.md](14-data-dictionary.md) |

**Mức kiểm chứng.** Các hành vi đánh dấu [QUIRK] về HTTP, luồng 2FA, đăng ký, API và OAuth đã được chạy thử trên bản Redmine này. Hai phần sau chỉ dựa trên đọc source vì môi trường thử không có công cụ tương ứng: xác thực với máy chủ LDAP thật (BR-ACC-142..144, 149..151) và xử lý ảnh avatar (BR-ACC-262, 267). BR-ACC-179 cũng chỉ dựa trên đọc source.

## 2. Thực thể và thuộc tính nghiệp vụ

### 2.1 Các loại principal

User và group nằm chung bảng `users`, phân biệt bằng cột `type`. "Principal" là tên gọi chung.

| `type` | Ý nghĩa | `status` hợp lệ |
|---|---|---|
| `User` | Người dùng thật | 1, 2, 3 |
| `AnonymousUser` | Đại diện cho khách chưa đăng nhập. Chỉ có đúng một bản ghi | 0 |
| `Group` | Nhóm người dùng. Tên nhóm lưu ở `lastname` | 1 |
| `GroupAnonymous` | Nhóm builtin "Anonymous users", chỉ dùng để gán role cho khách trong dự án | 1 |
| `GroupNonMember` | Nhóm builtin "Non member users", dùng để gán role cho người đã đăng nhập nhưng không phải thành viên | 1 |

| `status` | Tên |
|---|---|
| 0 | anonymous |
| 1 | active |
| 2 | registered (chờ kích hoạt) |
| 3 | locked |

```mermaid
erDiagram
  USERS ||--o{ EMAIL_ADDRESSES : "có"
  USERS ||--o| USER_PREFERENCES : "có"
  USERS ||--o{ TOKENS : "có"
  USERS }o--o{ GROUPS : "groups_users"
  USERS }o--o| AUTH_SOURCES : "xác thực qua"
  USERS |o--o| ATTACHMENTS : "avatar_id"
  USERS ||--o{ OAUTH_ACCESS_GRANTS : "cấp"
  USERS ||--o{ OAUTH_ACCESS_TOKENS : "cấp"
  OAUTH_APPLICATIONS ||--o{ OAUTH_ACCESS_GRANTS : "nhận"
  OAUTH_APPLICATIONS ||--o{ OAUTH_ACCESS_TOKENS : "nhận"
```

`GROUPS` là các dòng của bảng `users` có `type = Group`.

### 2.2 User (`users`)

| Thuộc tính | Ý nghĩa | Mặc định | Ràng buộc |
|---|---|---|---|
| `login` | Tên đăng nhập | `''` | xem BR-ACC-001..004 |
| `firstname`, `lastname` | Tên, họ | `''` | bắt buộc; tối đa 30 và 255 ký tự |
| `mail` | Email chính. Không phải cột của `users`; là bản ghi `email_addresses` có `is_default = true` | | bắt buộc, xem 2.4 |
| `admin` | Quản trị hệ thống | `false` | chỉ admin sửa được |
| `status` | Trạng thái | 1 | chỉ admin sửa được, xem mục 3 |
| `language` | Mã ngôn ngữ giao diện | `''` | không kiểm tra giá trị |
| `mail_notification` | Mức nhận thông báo | `setting.default_notification_option` khi tạo | `all`, `selected`, `only_my_events`, `only_assigned`, `only_owner`, `only_my_watches`, `none` hoặc rỗng |
| `hashed_password`, `salt` | Mật khẩu đã băm | `''`, `null` | rỗng khi dùng nguồn xác thực ngoài |
| `passwd_changed_on` | Lần đổi mật khẩu gần nhất | `null` | tự ghi |
| `must_change_passwd` | Bắt buộc đổi mật khẩu ở lần đăng nhập tới | `false` | chỉ admin đặt được |
| `auth_source_id` | Nguồn xác thực ngoài; `null` là xác thực nội bộ | `null` | chỉ admin sửa được |
| `last_login_on` | Lần đăng nhập gần nhất | `null` | tự ghi |
| `twofa_scheme` | Phương thức 2FA đang bật; `null` là chưa bật | `null` | hiện chỉ có `totp` |
| `twofa_totp_key` | Khóa bí mật TOTP | `null` | mã hóa nếu có `database_cipher_key` |
| `twofa_totp_last_used_at` | Mốc đầu chu kỳ 30 giây (Unix time) của mã TOTP được chấp nhận gần nhất | `null` | chống dùng lại mã |
| `avatar_id` | File ảnh đại diện | `null` | |

### 2.3 Group (`users`, `type = Group`)

| Thuộc tính | Ý nghĩa | Ràng buộc |
|---|---|---|
| `name` (= `lastname`) | Tên nhóm | bắt buộc, tối đa 255, duy nhất không phân biệt hoa thường |
| `users` | Các user trong nhóm (`groups_users`) | |
| `twofa_required` | Bắt thành viên của nhóm dùng 2FA | chỉ có tác dụng khi 2FA ở chế độ tùy chọn, xem BR-ACC-084 |
| custom field values | | xem 05 |

### 2.4 Email (`email_addresses`)

| Thuộc tính | Ý nghĩa | Mặc định |
|---|---|---|
| `address` | Địa chỉ | |
| `is_default` | Email chính. Mỗi user có đúng một | `false` |
| `notify` | Có gửi thông báo đến địa chỉ này không | `true` |

### 2.5 Tùy chọn cá nhân (`user_preferences`)

`hide_mail` và `time_zone` là cột riêng. Các khóa còn lại lưu trong một map `others`. Giá trị checkbox có thể là chuỗi `'0'`/`'1'`.

| Khóa | Ý nghĩa | Mặc định | Tự sửa |
|---|---|---|---|
| `hide_mail` | Ẩn email với người khác | `setting.default_users_hide_mail` (1) | có |
| `time_zone` | Múi giờ; rỗng là dùng múi giờ máy chủ | `setting.default_users_time_zone` (rỗng) | có |
| `comments_sorting` | `asc` hoặc `desc`; mọi giá trị khác `desc` coi như `asc` | không đặt | có |
| `warn_on_leaving_unsaved` | Cảnh báo khi rời trang chưa lưu | `'1'` | có |
| `no_self_notified` | Không nhận thông báo do chính mình gây ra | `setting.default_users_no_self_notified` (1) | có |
| `notify_about_high_priority_issues` | Nhận thông báo cho issue ưu tiên cao | tắt | có |
| `auto_watch_on` | Danh sách sự kiện tự theo dõi issue: `issue_created`, `issue_contributed_to`, `issue_assigned_to_me` | `setting.default_users_auto_watch_on` (hai giá trị đầu); nếu setting là `null` thì cả ba | có |
| `textarea_font` | rỗng, `monospace`, `proportional` | rỗng | có |
| `recently_used_projects` | Số dự án gần đây hiển thị | 3 | có |
| `history_default_tab` | Tab lịch sử mở sẵn: `notes`, `history`, `properties`, `time_entries`, `changesets`, `last_tab_visited` | không đặt | có |
| `toolbar_language_options` | Danh sách ngôn ngữ tô màu code, phân cách bằng dấu phẩy | `c,cpp,csharp,css,diff,go,groovy,html,java,javascript,objc,perl,php,python,r,ruby,sass,scala,shell,sql,swift,xml,yaml` | có |
| `default_issue_query`, `default_project_query` | Truy vấn mặc định | không đặt | có |
| `my_page_layout`, `my_page_settings` | Bố cục và cấu hình khối của My page | `left: [issuesassignedtome]`, `right: [issuesreportedbyme]` | qua My page |
| `activity_scope` | Loại sự kiện đã chọn ở trang Activity | `[]` | qua trang Activity |
| `bookmarked_project_ids`, `recently_used_project_ids` | Danh sách id dự án, phân cách bằng dấu phẩy | rỗng | qua thao tác trên dự án |

### 2.6 Token (`tokens`)

| Thuộc tính | Ý nghĩa |
|---|---|
| `user_id` | Chủ sở hữu |
| `action` | Loại token |
| `value` | Giá trị, duy nhất toàn bảng, phân biệt hoa thường, lưu **không** mã hóa |
| `created_on`, `updated_on` | Lúc tạo, lần dùng gần nhất |

| `action` | Dùng cho | Số bản tối đa mỗi user | Hạn dùng tính từ `created_on` |
|---|---|---|---|
| `api` | API key | 1 | không hết hạn |
| `feeds` | Atom key | 1 | không hết hạn |
| `session` | Phiên đăng nhập trên trình duyệt | 10 | xem BR-ACC-101 |
| `autologin` | Cookie "stay logged in" | 10 | `setting.autologin` ngày |
| `recovery` | Quên mật khẩu | 1 | 1 ngày |
| `register` | Kích hoạt tài khoản qua email | 1 | 1 ngày |
| `twofa_backup_code` | Mã dự phòng 2FA | 10 | không hết hạn |
| `twofa_session` | Bước chờ nhập mã 2FA khi đăng nhập | 1 (không khai báo) | 1 ngày khi dọn dẹp, nhưng chỉ dùng được khoảng 2 phút (BR-ACC-074) |

### 2.7 Nguồn xác thực ngoài (`auth_sources`)

| Thuộc tính | Ý nghĩa | Mặc định | Ràng buộc |
|---|---|---|---|
| `type` | Loại nguồn, hiện chỉ có `AuthSourceLdap` | | |
| `name` | Tên | | bắt buộc, duy nhất (phân biệt hoa thường), tối đa 60 |
| `host`, `port` | Máy chủ | cổng 0 đổi thành 389 | bắt buộc; `host` tối đa 60; `port` là số nguyên |
| `ldap_mode` | Suy ra từ hai cột `tls`, `verify_peer` | `ldap` | `ldap`, `ldaps_verify_none`, `ldaps_verify_peer` |
| `account`, `account_password` | Tài khoản dùng để tìm kiếm | | tối đa 255; mật khẩu mã hóa nếu có `database_cipher_key` |
| `base_dn` | Gốc tìm kiếm | | tối đa 255; form ghi bắt buộc nhưng server không kiểm tra |
| `filter` | Bộ lọc LDAP bổ sung | | phải đúng cú pháp LDAP, sai thì lỗi `invalid` |
| `timeout` | Thời gian chờ, giây | 20 khi rỗng hoặc `<= 0` | số nguyên |
| `onthefly_register` | Tự tạo user khi đăng nhập lần đầu | `false` | |
| `attr_login`, `attr_firstname`, `attr_lastname`, `attr_mail` | Tên thuộc tính LDAP tương ứng | | tối đa 30; `attr_login` bắt buộc; bỏ khoảng trắng hai đầu |

### 2.8 Ứng dụng OAuth (`oauth_applications`)

`name` (bắt buộc), `uid` (tự sinh, duy nhất), `secret` (tự sinh, chỉ lưu bản băm BCrypt), `redirect_uri` (một hoặc nhiều, cách nhau bằng khoảng trắng), `scopes`, `confidential` (mặc định `true`).

### 2.9 Dữ liệu phiên trình duyệt

Phiên nằm trong cookie đã ký và mã hóa `_redmine_session` (`SameSite=Lax`, path là `relative_url_root` hoặc `/`). **[RAILS]** Có thể lưu ở máy chủ, miễn giữ cùng ý nghĩa các khóa.

| Khóa | Ý nghĩa |
|---|---|
| `user_id`, `tk` | User đang đăng nhập và giá trị token `session` |
| `pwd` | Có mặt: phải đổi mật khẩu trước khi làm việc khác |
| `must_activate_twofa` | Có mặt: phải bật 2FA trước khi làm việc khác |
| `sudo_timestamp` | Lần gần nhất sudo mode được dùng |
| `password_recovery_token` | Token `recovery` đang dùng |
| `auth_source_registration` | `login` và `auth_source_id` chờ bổ sung thông tin |
| `registered_user_id` | User được phép yêu cầu gửi lại email kích hoạt |
| `twofa_session_token`, `twofa_tries_counter`, `twofa_back_url`, `twofa_autologin` | Trạng thái bước nhập mã 2FA |

## 3. Vòng đời tài khoản

```mermaid
stateDiagram-v2
  [*] --> registered: Tự đăng ký, chế độ 1 hoặc 2
  [*] --> active: Admin tạo, đăng ký chế độ 3, LDAP on-the-fly
  registered --> active: Link kích hoạt, hoặc admin kích hoạt
  registered --> locked: Admin khóa
  active --> locked: Admin khóa
  locked --> active: Admin mở khóa
  registered --> [*]: Tác vụ dọn dẹp sau 30 ngày
  active --> [*]: Admin xóa hoặc tự xóa
  locked --> [*]: Admin xóa
```

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-040 | User chỉ nhận `status` 1, 2, 3. Giá trị khác khi thay đổi `status` báo lỗi `invalid` trên `status`. Group chỉ nhận 1, anonymous chỉ nhận 0. | `app/models/principal.rb:233`, `app/models/user.rb:148` |
| BR-ACC-041 | Không có ràng buộc thứ tự chuyển trạng thái: admin đặt được bất kỳ giá trị hợp lệ nào, kể cả đưa về `registered`, qua form sửa hoặc API. | `app/models/user.rb:922` |
| BR-ACC-042 | User rời trạng thái active (sang 2 hoặc 3): xóa ngay mọi token `recovery`, `autologin`, `session`. Mọi phiên trình duyệt mất hiệu lực, và mở khóa lại không khôi phục chúng. | `app/models/user.rb:1062` |
| BR-ACC-043 | Khóa tài khoản **không** xóa API key, atom key, token OAuth. Chúng không dùng được khi user không active và dùng lại được ngay khi mở khóa. | `app/models/user.rb:551`, `app/models/token.rb:100` |
| BR-ACC-044 | Khóa, mở khóa hàng loạt và nút khóa trong màn hình xóa ghi thẳng `status`, không kiểm tra các thuộc tính khác. User có dữ liệu không hợp lệ vẫn khóa được. | `app/controllers/users_controller.rb:238`, `app/controllers/users_controller.rb:285` |
| BR-ACC-045 | Tác vụ `redmine:users:prune` xóa hẳn các user `registered` có `created_on` cũ hơn `DAYS` ngày (mặc định 30). `DAYS <= 0` hoặc không phải số: dừng, báo lỗi. | `app/models/user.rb:1013`, `lib/tasks/redmine.rake:45` |

## 4. Business rule

### 4.1 Thông tin định danh

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-001 | `login`, `firstname`, `lastname` bắt buộc (lỗi `blank`), trừ user ẩn danh. | `app/models/user.rb:129` |
| BR-ACC-002 | `login` chỉ gồm `a-z`, `A-Z`, `0-9`, `_`, `-`, `@`, `.` (lỗi `invalid`), tối đa 60 ký tự (lỗi `too_long`). | `app/models/user.rb:132` |
| BR-ACC-003 | `login` duy nhất, không phân biệt hoa thường (lỗi `taken`). Chỉ kiểm tra khi `login` thay đổi, để dữ liệu cũ trùng nhau về hoa thường vẫn lưu được. | `app/models/user.rb:130` |
| BR-ACC-004 | Tìm user theo `login`: ưu tiên bản ghi khớp chính xác; không có thì tìm không phân biệt hoa thường. | `app/models/user.rb:621` |
| BR-ACC-005 | Mọi user, trừ user ẩn danh, phải có email chính hợp lệ. Lỗi gắn vào khóa `email_address.address`. | `app/models/user.rb:1038`, `app/models/principal.rb:39` |
| BR-ACC-006 | Khi tạo user mà `mail_notification` rỗng thì gán `setting.default_notification_option`. Giá trị lạ báo lỗi `inclusion`. | `app/models/user.rb:179`, `app/models/user.rb:136` |
| BR-ACC-007 | Thuộc tính user tự sửa được: `firstname`, `lastname`, `mail`, `mail_notification`, `notified_project_ids`, `language`, custom field. `login` chỉ gửi được khi tạo mới. Thuộc tính ngoài danh sách bị bỏ qua, không báo lỗi. | `app/models/user.rb:910` |
| BR-ACC-008 | Chỉ admin gửi được: `status`, `auth_source_id`, `generate_password`, `must_change_passwd`, `login`, `admin`; và `group_ids` nhưng chỉ khi user đã tồn tại (gửi lúc tạo thì bị bỏ qua). | `app/models/user.rb:922` |
| BR-ACC-009 | Tên hiển thị theo `setting.user_format`, xem bảng dưới. Giá trị lạ dùng `firstname_lastname`. | `app/models/user.rb:28`, `app/models/user.rb:272` |
| BR-ACC-010 | `setting.force_default_language_for_loggedin` bật: ngôn ngữ của mọi user luôn là `setting.default_language`, bất kể giá trị đã lưu. | `app/models/user.rb:502` |
| BR-ACC-011 | Ngôn ngữ của mỗi request: ngôn ngữ của user đã đăng nhập; nếu không có thì ngôn ngữ ưu tiên cao nhất trong `Accept-Language` (thử mã đầy đủ rồi mã ngắn), trừ khi `setting.force_default_language_for_anonymous` bật; cuối cùng là `setting.default_language`. | `app/controllers/application_controller.rb:277` |
| BR-ACC-012 | "Hôm nay" và việc đổi thời điểm ra ngày tính theo múi giờ của user; không đặt thì theo múi giờ máy chủ. | `app/models/user.rb:674`, `app/models/user.rb:683` |
| BR-ACC-013 | User ẩn danh tự được tạo khi cần, chỉ một bản ghi, không xóa được, không có email, múi giờ, atom key, custom field; tên hiển thị lấy từ bản dịch. Mỗi lần đọc tùy chọn của họ là một bộ giá trị mặc định mới, không lưu. | `app/models/anonymous_user.rb:20`, `app/models/user.rb:982` |
| BR-ACC-014 | Tìm principal theo chuỗi `q`: khớp một phần `login` hoặc một phần bất kỳ email nào; hoặc mỗi từ trong `q` đều khớp một phần `firstname` hoặc `lastname`. Không phân biệt hoa thường; ký tự `%`, `_` trong `q` là ký tự thường. | `app/models/principal.rb:71` |
| BR-ACC-015 | Nhận diện principal theo từ khóa, dừng ở bước khớp đầu tiên, không phân biệt hoa thường: đúng `login`; đúng email chính; nếu có khoảng trắng thì từ thứ nhất là `firstname` và từ thứ hai là `lastname` (chỉ với user); đúng tên hiển thị. | `app/models/principal.rb:187` |
| BR-ACC-016 | Sắp xếp danh sách principal: user trước group, sau đó theo các trường của định dạng tên. | `app/models/principal.rb:180` |
| BR-ACC-017 | **[QUIRK]** `language` không được kiểm tra: lưu được mã không tồn tại. Khi hiển thị, mã lạ bị bỏ qua theo BR-ACC-011. | `app/models/user.rb:910` |
| BR-ACC-018 | **[QUIRK]** Custom field của user có `editable = false` bị ẩn trên form My account và form đăng ký (trừ khi bắt buộc), nhưng server vẫn ghi giá trị nếu request gửi lên. Bản mới nên chặn ở server. | `app/views/my/account.html.erb:51`, `app/controllers/my_controller.rb:56` |

Định dạng tên. Ví dụ với `firstname = "John Fitzgerald"`, `lastname = "Smith"`, `login = "jfs"`; chữ cái đầu luôn viết hoa.

| `user_format` | Tên | Chữ cái đầu (avatar) | Sắp xếp theo |
|---|---|---|---|
| `firstname_lastname` | John Fitzgerald Smith | JS | firstname, lastname, id |
| `firstname_lastinitial` | John Fitzgerald S. | JS | firstname, lastname, id |
| `firstinitial_lastname` | J. F. Smith (tên "Jean-Philippe" thành "J.-P.") | JS | firstname, lastname, id |
| `firstname` | John Fitzgerald | JO | firstname, id |
| `lastname_firstname` | Smith John Fitzgerald | SJ | lastname, firstname, id |
| `lastnamefirstname` | SmithJohn Fitzgerald | SJ | lastname, firstname, id |
| `lastname_comma_firstname` | Smith, John Fitzgerald | SJ | lastname, firstname, id |
| `lastname` | Smith | SM | lastname, id |
| `username` | jfs | JF | login, id |

Khi `lastname` đứng trước `firstname` trong cột sắp xếp, các form nhập cũng hiện ô họ trước ô tên.

### 4.2 Mật khẩu

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-020 | Băm mật khẩu: `salt` ngẫu nhiên 128 bit (32 ký tự hex), `hashed_password = SHA1(salt + SHA1(password))`, dạng hex chữ thường. Mỗi lần đặt mật khẩu sinh `salt` mới và ghi `passwd_changed_on`. Cần giữ thuật toán này để đọc dữ liệu cũ; hệ thống mới nên chuyển dần sang thuật toán mạnh hơn khi user đăng nhập. | `app/models/user.rb:362`, `app/models/user.rb:1102` |
| BR-ACC-021 | Chỉ băm và lưu mật khẩu khi user không có `auth_source_id`. | `app/models/user.rb:184` |
| BR-ACC-022 | Độ dài tối thiểu `setting.password_min_length` (mặc định 8), lỗi `too_short`. Chuỗi rỗng cũng bị coi là quá ngắn. | `app/models/user.rb:1019` |
| BR-ACC-023 | Phải chứa mỗi nhóm ký tự nằm trong `setting.password_required_char_classes`: `uppercase` `[A-Z]`, `lowercase` `[a-z]`, `digits` `[0-9]`, `special_chars` (ký tự ASCII in được, không phải chữ, số hay khoảng trắng). Lỗi `must_contain_<nhóm>` cho từng nhóm thiếu. | `app/models/user.rb:137`, `app/models/setting.rb:21` |
| BR-ACC-024 | Không được trùng, không phân biệt hoa thường, với `login`, `firstname`, `lastname` hay bất kỳ email nào của user: lỗi `too_simple`. | `app/models/user.rb:1028` |
| BR-ACC-025 | Nếu có gửi `password_confirmation` thì phải bằng `password`, sai thì lỗi `confirmation` trên `password`. Không gửi (null) thì không kiểm tra. | `app/models/user.rb:142` |
| BR-ACC-026 | Các lỗi 022..025 được báo cùng lúc, không dừng ở lỗi đầu. | `app/models/user.rb:137` |
| BR-ACC-027 | **[QUIRK]** Không gửi mật khẩu (null) khi tạo user thì **không** có lỗi: user được tạo với `hashed_password` rỗng và không đăng nhập bằng mật khẩu được. Xảy ra khi form đăng ký để trống cả hai ô, hoặc API tạo user thiếu `password`. | `app/models/user.rb:1019`, `app/controllers/account_controller.rb:153` |
| BR-ACC-028 | `generate_password` bật và user dùng xác thực nội bộ: sinh mật khẩu ngẫu nhiên dài `max(password_min_length + 2, 10)`, bỏ qua kiểm tra độ dài và độ phức tạp của mật khẩu trống. Áp dụng cả khi tạo và khi sửa. | `app/models/user.rb:1051`, `app/models/user.rb:1019` |
| BR-ACC-029 | Mật khẩu ngẫu nhiên luôn có ít nhất một chữ hoa, một chữ thường, một chữ số; thêm ký tự đặc biệt khi setting bắt buộc nhóm đó. Loại các ký tự dễ nhầm: `0 O 1 l \| ' " *` và dấu backtick. Dùng nguồn ngẫu nhiên an toàn. | `app/models/user.rb:393` |
| BR-ACC-030 | Mật khẩu hết hạn khi `setting.password_max_age > 0` và `passwd_changed_on` cũ hơn số ngày đó. `passwd_changed_on = null` coi như đã hết hạn. | `app/models/user.rb:374` |
| BR-ACC-031 | "Phải đổi mật khẩu" = (`must_change_passwd` hoặc mật khẩu hết hạn) **và** tài khoản được phép đổi mật khẩu. | `app/models/user.rb:384` |
| BR-ACC-032 | Được phép đổi mật khẩu khi không có nguồn xác thực ngoài, hoặc nguồn đó cho phép. LDAP không cho phép. | `app/models/user.rb:369`, `app/models/auth_source.rb:98` |
| BR-ACC-033 | `hashed_password` thay đổi: xóa mọi token `recovery`, `autologin`, `session` của user. Người tự đổi được cấp token `session` mới cho phiên hiện tại; các phiên khác bị đăng xuất. API key, atom key, token OAuth không bị ảnh hưởng. | `app/models/user.rb:1062`, `app/controllers/my_controller.rb:118` |
| BR-ACC-034 | Tự đổi mật khẩu (`POST /my/password`): sai mật khẩu hiện tại báo `notice_account_wrong_password`; mật khẩu mới giống hệt hiện tại báo `notice_new_password_must_be_different`; thành công thì đặt `must_change_passwd = false`, gửi email bảo mật, về My account. | `app/controllers/my_controller.rb:101` |
| BR-ACC-035 | Tài khoản không được đổi mật khẩu mà mở trang này: báo `notice_can_t_change_password`, về My account. | `app/controllers/my_controller.rb:103` |
| BR-ACC-036 | Admin mặc định khi cài mới: `login = admin`, mật khẩu `admin`, email `admin@dummy.invalid`, `must_change_passwd = true`. | `db/migrate/001_setup.rb:288`, `db/migrate/20160404080304_force_password_reset_during_setup.rb:3` |

### 4.3 Đăng nhập

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-050 | `login` được cắt khoảng trắng hai đầu. `login` hoặc mật khẩu rỗng: thất bại ngay. | `app/models/user.rb:234` |
| BR-ACC-051 | User đã có trong DB: kiểm tra mật khẩu bằng nguồn xác thực của chính user (nội bộ hoặc LDAP). User chưa có: thử các nguồn bật `onthefly_register`, xem 4.7. | `app/models/user.rb:241`, `app/models/user.rb:352` |
| BR-ACC-052 | Sai `login` hoặc mật khẩu: cùng một thông báo `notice_account_invalid_credentials`, HTTP 200, hiện lại form. Ghi log cảnh báo kèm IP. Không có cơ chế khóa tài khoản hay giới hạn số lần thử. | `app/controllers/account_controller.rb:366` |
| BR-ACC-053 | Trạng thái chỉ được tiết lộ khi mật khẩu **đúng**: `locked` báo `notice_account_locked`; `registered` báo `notice_account_not_activated_yet` kèm link gửi lại email (khi `setting.self_registration = 1`) hoặc `notice_account_pending`. Đều chuyển về trang đăng nhập. | `app/controllers/account_controller.rb:319`, `app/controllers/account_controller.rb:414` |
| BR-ACC-054 | LDAP lỗi kết nối với user đã có: trang lỗi HTTP 500 kèm nội dung lỗi. | `app/controllers/account_controller.rb:40` |
| BR-ACC-055 | User active có 2FA: chưa mở phiên, chuyển sang bước nhập mã (4.4). Không có 2FA: mở phiên ngay. | `app/controllers/account_controller.rb:308` |
| BR-ACC-056 | Mở phiên: xóa sạch dữ liệu phiên cũ (chống cố định phiên), tạo token `session`, ghi `user_id` và `tk`; đặt cờ `pwd` nếu phải đổi mật khẩu, cờ `must_activate_twofa` nếu phải bật 2FA. | `app/controllers/application_controller.rb:104`, `app/controllers/application_controller.rb:212` |
| BR-ACC-057 | Đăng nhập bằng form xong thì kích hoạt luôn sudo mode. Tự động đăng nhập bằng cookie và đăng ký xong được vào ngay thì **không**. | `app/controllers/account_controller.rb:325` |
| BR-ACC-058 | Sau khi đăng nhập: về `back_url` nếu hợp lệ (4.5), không thì về My page. Trước khi chuyển trang, gọi hook `controller_account_success_authentication_after`. | `app/controllers/account_controller.rb:330` |
| BR-ACC-059 | `last_login_on` ghi khi mật khẩu đúng và user active, hoặc khi dùng cookie tự động đăng nhập. Không ghi lại nếu giá trị cũ mới hơn 1 phút. | `app/models/user.rb:345`, `app/models/user.rb:259` |
| BR-ACC-060 | **[QUIRK]** `last_login_on` đã được ghi ngay sau khi đúng mật khẩu, kể cả khi bước 2FA sau đó thất bại. | `app/models/user.rb:259` |
| BR-ACC-061 | Mở trang đăng nhập khi đã đăng nhập: về `back_url` hợp lệ, không có thì về trang trước (`Referer`), không có nữa thì về trang chủ. | `app/controllers/account_controller.rb:35` |
| BR-ACC-062 | Đăng xuất chỉ thực hiện bằng POST; GET hiện form xác nhận. Đăng xuất xóa cookie và token `autologin` hiện tại, token `session` hiện tại và dữ liệu phiên. Phiên ở thiết bị khác giữ nguyên. Khách mở trang này về trang chủ. | `app/controllers/account_controller.rb:46`, `app/controllers/application_controller.rb:223` |
| BR-ACC-063 | Phiên có cờ `pwd`: mọi trang chuyển đến `/my/password` kèm `error_password_expired`, trừ chính trang đó và các trang `/login`, `/logout`, `/account/*`. Khi điều kiện BR-ACC-031 không còn đúng, cờ tự xóa. | `app/controllers/application_controller.rb:241`, `app/controllers/account_controller.rb:27`, `app/controllers/my_controller.rb:24` |
| BR-ACC-064 | Phiên có cờ `must_activate_twofa`: mọi trang chuyển đến bước bật 2FA, trừ các trang bật 2FA, `/my/password`, `/logout`, `/account/lost_password`. | `app/controllers/application_controller.rb:260`, `app/controllers/twofa_controller.rb:34`, `app/controllers/account_controller.rb:28` |
| BR-ACC-065 | Có cả hai cờ: đổi mật khẩu trước, bật 2FA sau. | `app/controllers/application_controller.rb:64` |
| BR-ACC-066 | **[QUIRK]** Hai cờ chỉ được đặt lúc mở phiên. Admin bật `must_change_passwd` hoặc mật khẩu hết hạn giữa phiên thì phiên đang chạy không bị ảnh hưởng, đến lần đăng nhập sau mới có hiệu lực. | `app/controllers/application_controller.rb:241` |
| BR-ACC-067 | CSRF token sai ở request không phải XML/JSON: xóa cookie `autologin`, đăng xuất, trả 422 `error_invalid_authenticity_token`. Request `.xml`, `.json` không kiểm tra CSRF và không dùng phiên. | `app/controllers/application_controller.rb:43` |

### 4.4 Xác thực hai yếu tố (2FA)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-070 | `setting.twofa`: `0` tắt; `1` tùy chọn (mặc định); `2` bắt buộc mọi người; `3` bắt buộc với admin, tùy chọn với người khác. | `app/models/setting.rb:291` |
| BR-ACC-071 | `setting.twofa = 0`: mọi trang cấu hình 2FA, mã dự phòng và nhập mã khi đăng nhập trả về từ chối quyền. | `app/helpers/twofa_helper.rb:21`, `app/controllers/account_controller.rb:267` |
| BR-ACC-072 | TOTP chuẩn RFC 6238: SHA1, 6 chữ số, chu kỳ 30 giây, khóa Base32 32 ký tự (160 bit). Tên hiển thị trong ứng dụng: issuer là `setting.host_name`, tài khoản là `login`. | `lib/redmine/twofa/totp.rb:25`, `lib/redmine/twofa/totp.rb:67` |
| BR-ACC-073 | Chấp nhận mã của chu kỳ hiện tại và chu kỳ ngay trước (trễ tối đa 30 giây), không chấp nhận mã của tương lai. Mỗi chu kỳ chỉ dùng được một lần: mã của chu kỳ nhỏ hơn hoặc bằng `twofa_totp_last_used_at` bị từ chối. Bỏ qua khoảng trắng trong mã. | `lib/redmine/twofa/totp.rb:39`, `lib/redmine/twofa/base.rb:170` |
| BR-ACC-074 | Bước nhập mã khi đăng nhập dùng token `twofa_session` có hiệu lực 0,0014 ngày (khoảng 121 giây). Quá hạn hoặc user không còn active: hủy bước này, về trang chủ không kèm thông báo. | `app/controllers/account_controller.rb:244` |
| BR-ACC-075 | Mỗi lần nộp mã hoặc bấm gửi lại mã, token `twofa_session` được thay bằng token mới (thời hạn tính lại từ đầu) và bộ đếm tăng 1. Mở trang nhập mã không làm hai việc này. | `app/controllers/account_controller.rb:200`, `app/controllers/account_controller.rb:280` |
| BR-ACC-076 | Mỗi lần nhập đúng mật khẩu được thử tối đa 3 lần, tính chung nộp mã và gửi lại. Lần thứ ba nộp đúng vẫn được vào; nộp sai, hoặc gửi lại lần thứ ba, thì hủy, báo `twofa_too_many_tries`, về trang chủ. | `app/controllers/account_controller.rb:202`, `app/controllers/account_controller.rb:221` |
| BR-ACC-077 | `back_url` và lựa chọn "stay logged in" được giữ qua bước 2FA. | `app/controllers/account_controller.rb:255` |
| BR-ACC-078 | Bật 2FA: tạo khóa mới, hiện QR và khóa dạng chữ, user nộp mã TOTP. Đúng thì đặt `twofa_scheme = totp`, gửi email bảo mật. Mã dự phòng không dùng được ở bước này. | `lib/redmine/twofa/base.rb:45`, `app/controllers/twofa_controller.rb:53` |
| BR-ACC-079 | Vừa bật 2FA: xóa token `recovery`, `autologin`, `session` của user; phiên hiện tại được cấp token mới. | `app/models/user.rb:1062`, `app/controllers/twofa_controller.rb:56` |
| BR-ACC-080 | Đã có 2FA thì không vào được các trang bật 2FA, để không lộ lại khóa: báo `twofa_already_setup`, về My account. | `app/controllers/twofa_controller.rb:123` |
| BR-ACC-081 | Tắt 2FA phải nhập mã TOTP hoặc mã dự phòng. Tắt thì xóa khóa, mốc đã dùng, mọi mã dự phòng và gửi email bảo mật. Không giới hạn số lần thử. | `app/controllers/twofa_controller.rb:78`, `lib/redmine/twofa/base.rb:70` |
| BR-ACC-082 | Admin tắt được 2FA của người khác mà không cần mã. Với chính mình: 403, phải đi theo BR-ACC-081. | `app/controllers/twofa_controller.rb:88` |
| BR-ACC-083 | Chuyển `setting.twofa` sang `0` từ màn hình cấu hình: gỡ 2FA của **tất cả** user ngay lập tức, mỗi người nhận một email. | `app/models/setting.rb:262`, `lib/redmine/twofa.rb:39` |
| BR-ACC-084 | User chưa có 2FA phải bật khi: setting là `2`; hoặc setting là `3` và user là admin; hoặc setting là `1` hay `3` và user thuộc ít nhất một nhóm có `twofa_required`. | `app/models/user.rb:419` |
| BR-ACC-085 | Bị bắt bật 2FA và hệ thống chỉ có một phương thức: vào thẳng bước quét QR của phương thức đó. Có nhiều phương thức (do plugin): hiện trang chọn. | `app/controllers/application_controller.rb:264` |
| BR-ACC-086 | **[QUIRK]** Khi đang bị bắt bật 2FA, mỗi lần mở một trang khác hệ thống tạo khóa TOTP **mới**. QR đã quét trước đó mất hiệu lực. | `app/controllers/application_controller.rb:252`, `lib/redmine/twofa/totp.rb:25` |
| BR-ACC-087 | Mã dự phòng: mỗi lần tạo sinh 10 mã, mỗi mã 12 ký tự hex, xóa toàn bộ mã cũ, gửi email bảo mật. Phải nhập đúng mã TOTP hoặc một mã dự phòng còn hiệu lực trước khi tạo. | `lib/redmine/twofa/base.rb:132`, `app/controllers/twofa_backup_codes_controller.rb:43` |
| BR-ACC-088 | Danh sách mã dự phòng chỉ xem được một lần, ngay sau khi tạo và trong vòng 5 phút. Sau đó báo `twofa_backup_codes_already_shown`. | `app/controllers/twofa_backup_codes_controller.rb:59` |
| BR-ACC-089 | Mã dự phòng dùng một lần, không phân biệt hoa thường và khoảng trắng, chỉ hợp lệ với đúng chủ. Dùng xong gửi email bảo mật. | `lib/redmine/twofa/base.rb:110` |
| BR-ACC-090 | Người có 2FA không dùng được HTTP Basic với `login`/mật khẩu: trả 401. API key, atom key, token OAuth, cookie tự động đăng nhập không đòi mã 2FA. | `app/controllers/application_controller.rb:167` |
| BR-ACC-091 | **[QUIRK]** User **chưa** có 2FA mà gọi trang tắt 2FA hoặc mã dự phòng, hoặc admin tắt 2FA cho người chưa bật: lỗi 500. Bản mới nên trả thông báo bình thường. | `app/controllers/twofa_controller.rb:96`, `app/controllers/twofa_controller.rb:117`, `app/controllers/twofa_backup_codes_controller.rb:79` |

### 4.5 Phiên, tự động đăng nhập, `back_url`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-100 | Mỗi request (trừ `.xml`, `.json`) có `user_id` trong phiên phải có token `session` khớp `user_id` và `tk` còn hiệu lực. | `app/controllers/application_controller.rb:89`, `app/models/user.rb:564` |
| BR-ACC-101 | `setting.session_lifetime > 0`: token phải được tạo trong số phút đó. `setting.session_timeout > 0`: `updated_on` phải trong số phút đó. Cả hai mặc định 0 = không giới hạn. | `app/models/user.rb:568` |
| BR-ACC-102 | `updated_on` của token phiên chỉ được cập nhật khi đã cũ từ 1 phút trở lên. | `app/models/user.rb:577` |
| BR-ACC-103 | Phiên hết hiệu lực: thử cookie tự động đăng nhập. Được thì mở phiên mới và xử lý tiếp request. Không được thì hủy phiên, báo `error_session_expired`, chuyển đến đăng nhập kèm `back_url`. | `app/controllers/application_controller.rb:91` |
| BR-ACC-104 | Mỗi user giữ tối đa 10 token `session`. Tạo token thứ 11 thì xóa token có `updated_on` cũ nhất, tức đăng xuất thiết bị lâu không dùng nhất. `autologin` cũng vậy. | `app/models/token.rb:145`, `app/models/token.rb:40` |
| BR-ACC-105 | `setting.autologin` là số ngày, 0 là tắt. Khi bật, form đăng nhập có ô "stay logged in". Chọn ô này thì tạo token `autologin` và cookie: hạn 1 năm, `HttpOnly`, `SameSite=Lax`, `Secure` theo `autologin_cookie_secure` hoặc theo việc request có dùng HTTPS. | `app/controllers/account_controller.rb:335`, `app/controllers/account_controller.rb:342` |
| BR-ACC-106 | Hạn thực tế của cookie do server quyết định: token chỉ dùng được trong `setting.autologin` ngày kể từ lúc **tạo**. Dùng cookie không gia hạn và không đổi token. | `app/models/user.rb:264`, `app/models/token.rb:129` |
| BR-ACC-107 | Tên và path cookie cấu hình bằng `autologin_cookie_name` (mặc định `autologin`), `autologin_cookie_path`. | `app/controllers/application_controller.rb:195`, `app/controllers/account_controller.rb:351` |
| BR-ACC-108 | Chuyển đến đăng nhập: request GET gửi `back_url` là URL đầy đủ; request khác chỉ dựng lại từ `controller`, `action`, `id`, `project_id`, bỏ các tham số còn lại. | `app/controllers/application_controller.rb:293` |
| BR-ACC-109 | `back_url` chỉ được dùng khi qua hết các kiểm tra ở pseudocode 5.4. Không hợp lệ thì bỏ qua, về trang mặc định, không báo lỗi. | `app/controllers/application_controller.rb:529` |
| BR-ACC-110 | **[QUIRK]** `back_url` bị loại nếu đường dẫn hoặc query chứa `/login`, `/account/register` hay `/account/lost_password` ở **bất kỳ vị trí nào**. Ví dụ `/foo/login_history` bị loại dù là trang hợp lệ. | `app/controllers/application_controller.rb:562` |
| BR-ACC-111 | Trang có dữ liệu nhạy cảm (đăng nhập, đăng ký, đổi/khôi phục mật khẩu, bật 2FA, mã dự phòng, sudo, form user và LDAP) trả header `Cache-Control: no-store`. | `app/controllers/account_controller.rb:39`, `app/controllers/twofa_controller.rb:50`, `lib/redmine/sudo_mode.rb:127` |

### 4.6 Đăng ký, kích hoạt, quên mật khẩu

`setting.self_registration`: `0` tắt; `1` kích hoạt qua email; `2` admin duyệt (mặc định); `3` kích hoạt ngay.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-120 | Đăng ký tắt (`0`): trang đăng ký chuyển về trang chủ, trừ khi đang bổ sung thông tin cho user LDAP (BR-ACC-147). | `app/controllers/account_controller.rb:131` |
| BR-ACC-121 | Người đăng ký gửi được các thuộc tính ở BR-ACC-007, cộng `login`, mật khẩu và tùy chọn cá nhân. `admin` luôn bị ép về `false`, `status` luôn do chế độ đăng ký quyết định. | `app/controllers/account_controller.rb:136` |
| BR-ACC-122 | Form hiện custom field bắt buộc; các field `editable` khác chỉ hiện khi `setting.show_custom_fields_on_registration` bật. | `app/views/account/register.html.erb:36` |
| BR-ACC-123 | Chế độ 1: lưu `registered`, tạo token `register`, gửi email chứa link kích hoạt, về trang đăng nhập. | `app/controllers/account_controller.rb:374` |
| BR-ACC-124 | Chế độ 2: lưu `registered`, gửi email yêu cầu duyệt đến mọi admin active, báo `notice_account_pending`, về trang đăng nhập. | `app/controllers/account_controller.rb:404`, `app/models/mailer.rb:397` |
| BR-ACC-125 | Chế độ 3: lưu `active`, ghi `last_login_on`, đăng nhập luôn, về My account. | `app/controllers/account_controller.rb:388` |
| BR-ACC-126 | Dữ liệu sai: hiện lại form kèm lỗi, không tạo user, không gửi email. | `app/controllers/account_controller.rb:129` |
| BR-ACC-127 | Link kích hoạt cần: đăng ký đang bật (chế độ bất kỳ khác 0), token `register` còn hạn 1 ngày, user đang `registered`. Thiếu một điều kiện: về trang chủ, không thông báo. Đủ: đặt `active`, xóa token, về trang đăng nhập (không tự đăng nhập). | `app/controllers/account_controller.rb:172` |
| BR-ACC-128 | Gửi lại email kích hoạt: chỉ khi `setting.self_registration = 1` và user vừa đăng nhập đúng mật khẩu trong phiên này. Token cũ bị thay. Mỗi lần đăng nhập chỉ gửi lại được một lần. | `app/controllers/account_controller.rb:187`, `app/controllers/account_controller.rb:425` |
| BR-ACC-129 | `setting.lost_password` tắt: trang quên mật khẩu chuyển về trang chủ, kể cả khi đang có token hợp lệ. | `app/controllers/account_controller.rb:58` |
| BR-ACC-130 | Yêu cầu quên mật khẩu tìm user theo **bất kỳ** email nào của họ, không phân biệt hoa thường, và gửi link đến đúng địa chỉ đã nhập (lấy từ DB, không lấy từ request). | `app/controllers/account_controller.rb:105`, `app/controllers/account_controller.rb:116` |
| BR-ACC-131 | Chỉ gửi link khi user active và được phép đổi mật khẩu. User `registered` trong chế độ 1 nhận lại email kích hoạt. Các trường hợp khác không gửi gì. | `app/controllers/account_controller.rb:111` |
| BR-ACC-132 | Mọi trường hợp đều hiện cùng thông báo `notice_account_lost_email_sent` và về trang đăng nhập, để không lộ tài khoản có tồn tại hay không. | `app/controllers/account_controller.rb:107` |
| BR-ACC-133 | Mở link khôi phục: token chuyển vào phiên rồi tải lại trang không còn token trên URL (tránh lộ qua `Referer`). Token sai: về trang chủ. Token quá 1 ngày: báo `error_token_expired`, cho yêu cầu lại. User không active: về trang chủ. | `app/controllers/account_controller.rb:59` |
| BR-ACC-134 | Đặt mật khẩu mới phải qua mọi kiểm tra ở 4.2. Nếu user đang ở diện phải đổi mật khẩu thì mật khẩu mới phải khác mật khẩu cũ (`notice_new_password_must_be_different`). | `app/controllers/account_controller.rb:84` |
| BR-ACC-135 | Khôi phục thành công: đặt `must_change_passwd = false`, xóa token, gửi email bảo mật, về trang đăng nhập. Không tự đăng nhập và không tắt 2FA. | `app/controllers/account_controller.rb:89` |
| BR-ACC-136 | Mỗi user chỉ có một token `recovery` và một token `register`; yêu cầu mới làm link cũ mất hiệu lực. | `app/models/token.rb:42`, `app/models/token.rb:145` |

### 4.7 LDAP và nguồn xác thực ngoài

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-140 | Chỉ admin quản lý nguồn xác thực. Sửa và xóa phải qua sudo mode; tạo mới thì không. | `app/controllers/auth_sources_controller.rb:25` |
| BR-ACC-141 | Không xóa được nguồn đang có user dùng: báo `error_can_not_delete_auth_source`. | `app/controllers/auth_sources_controller.rb:73` |
| BR-ACC-142 | Xác thực: tìm DN của user theo `attr_login = login` trong `base_dn`, kết hợp `objectClass=*` và `filter`; rồi bind bằng DN đó với mật khẩu user. `login` hoặc mật khẩu rỗng: thất bại, không gọi LDAP. | `app/models/auth_source_ldap.rb:55`, `app/models/auth_source_ldap.rb:223` |
| BR-ACC-143 | Tìm DN bằng `account`/`account_password`. Nếu `account` chứa `$login`, thay `$login` bằng login đã escape theo quy tắc DN và bind bằng chính mật khẩu user. Không có tài khoản: bind ẩn danh. | `app/models/auth_source_ldap.rb:223`, `app/models/auth_source_ldap.rb:189` |
| BR-ACC-144 | Nếu tìm thấy nhiều bản ghi khớp, bản ghi **cuối** được dùng. | `app/models/auth_source_ldap.rb:232` |
| BR-ACC-145 | On-the-fly: `login` chưa có trong DB thì thử lần lượt từng nguồn có `onthefly_register`; nguồn lỗi được ghi log và bỏ qua, dùng nguồn đầu tiên thành công. | `app/models/auth_source.rb:103` |
| BR-ACC-146 | User on-the-fly: `login` như người dùng đã gõ (đã cắt khoảng trắng), họ tên và email từ LDAP, `language = setting.default_language`, `status = 1`, không lưu mật khẩu. Áp dụng cả khi đăng ký tắt. Dữ liệu LDAP không được đồng bộ lại ở các lần đăng nhập sau. | `app/models/user.rb:246` |
| BR-ACC-147 | Dữ liệu LDAP không đủ hợp lệ (thiếu email, email trùng, tên quá dài...): hiện form đăng ký để bổ sung, không có ô `login` và mật khẩu. Nộp hợp lệ thì tạo user `active` với `login` và nguồn đã xác thực, rồi đăng nhập. | `app/controllers/account_controller.rb:360`, `app/controllers/account_controller.rb:142` |
| BR-ACC-148 | Mở lại form đăng ký bằng GET thì hủy trạng thái chờ ở BR-ACC-147. | `app/controllers/account_controller.rb:132` |
| BR-ACC-149 | Kiểm tra kết nối: mở kết nối; nếu có `account` không chứa `$login` và có mật khẩu thì bind thử, sai báo `error_ldap_bind_credentials`. | `app/models/auth_source_ldap.rb:70` |
| BR-ACC-150 | Gợi ý khi admin tạo user: tìm trong các nguồn có đủ bốn `attr_*` và `account` không chứa `$login`, khớp phần đầu của `attr_login`, tối đa 10 kết quả mỗi nguồn. | `app/models/auth_source_ldap.rb:88`, `app/models/auth_source_ldap.rb:93` |
| BR-ACC-151 | `ldaps_verify_peer`: TLS và kiểm tra chứng chỉ. `ldaps_verify_none`: TLS, không kiểm tra. `ldap` hoặc giá trị lạ: không mã hóa. | `app/models/auth_source_ldap.rb:124` |
| BR-ACC-152 | Mật khẩu đã lưu của `account` không bao giờ trả lại trên form; không nhập gì thì giữ nguyên. | `app/views/auth_sources/_form_auth_source_ldap.html.erb:12` |
| BR-ACC-153 | `account_password` và `twofa_totp_key` được mã hóa AES-256-CBC khi cấu hình có `database_cipher_key`, dạng `aes-256-cbc:<base64 dữ liệu>--<base64 iv>`; khóa là 32 ký tự đầu của SHA256 hex. Không có tiền tố này thì coi là chữ thường. Có tác vụ mã hóa và giải mã toàn bộ. | `lib/redmine/ciphering.rb:27`, `lib/tasks/ciphering.rake:20` |

### 4.8 API key, atom key và token nói chung

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-160 | Giá trị token là 40 ký tự hex ngẫu nhiên (160 bit), trừ mã dự phòng 12 ký tự. | `app/models/token.rb:138` |
| BR-ACC-161 | Tạo token mới: loại tối đa 1 bản thì xóa hết token cùng loại của user; loại tối đa N bản thì giữ lại N-1 bản có `updated_on` mới nhất. | `app/models/token.rb:145` |
| BR-ACC-162 | Tra token: khóa phải khớp `[a-zA-Z0-9]+`, khớp chính xác `action` và `value`, chủ sở hữu còn tồn tại. So sánh theo thời gian cố định. | `app/models/token.rb:119` |
| BR-ACC-163 | Khi dùng token để nhận diện user (API key, atom key, autologin, 2FA): user phải active; cập nhật `updated_on` nếu đã cũ từ 1 phút trở lên. | `app/models/token.rb:96` |
| BR-ACC-164 | API key và atom key được tạo lười: lần đầu cần đến thì tạo, các lần sau trả lại giá trị cũ. | `app/models/user.rb:515`, `app/models/user.rb:523` |
| BR-ACC-165 | User tự xem, tạo lại API key và tạo lại atom key ở My account, chỉ bằng POST và phải qua sudo mode. Tạo lại làm khóa cũ mất hiệu lực ngay. Phần API key chỉ hiện khi REST API bật. | `app/controllers/my_controller.rb:129`, `app/controllers/my_controller.rb:146` |
| BR-ACC-166 | My account hiện thời điểm tạo và lần dùng gần nhất của hai khóa. "Đã dùng" = `updated_on > created_on`. | `app/models/token.rb:134` |
| BR-ACC-167 | Tác vụ `redmine:tokens:prune` xóa token hết hạn: `recovery`, `register` sau 1 ngày; `autologin` sau `setting.autologin` ngày; loại không khai báo (`twofa_session`) sau 1 ngày. `api`, `feeds`, `session`, `twofa_backup_code` không bị xóa. | `app/models/token.rb:75` |

### 4.9 Nhận diện người dùng của mỗi request

Thứ tự đầy đủ ở pseudocode 5.1.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-170 | Request `.xml`, `.json` luôn bỏ qua phiên và cookie, kể cả khi trình duyệt đang đăng nhập. | `app/controllers/application_controller.rb:76` |
| BR-ACC-171 | Atom key: chỉ với GET, định dạng `atom`, có tham số `key`, action cho phép, và không có phiên hay cookie tự động đăng nhập hợp lệ. Không mở phiên. | `app/controllers/application_controller.rb:145` |
| BR-ACC-172 | API key, OAuth và HTTP Basic chỉ được xét khi `setting.rest_api_enabled` bật, action hỗ trợ API, và các cách trước đó chưa xác định được user. Không đòi định dạng XML/JSON: trang HTML của action hỗ trợ API cũng nhận API key. | `app/controllers/application_controller.rb:150` |
| BR-ACC-173 | API key lấy từ tham số `key`, không có thì từ header `X-Redmine-API-Key`. Có gửi khóa nhưng sai thì dừng ở đó, không thử OAuth hay Basic. | `app/controllers/application_controller.rb:151`, `app/controllers/application_controller.rb:793` |
| BR-ACC-174 | HTTP Basic: thử `login`/mật khẩu trước, sau đó coi phần username là API key (mật khẩu tùy ý). | `app/controllers/application_controller.rb:162` |
| BR-ACC-175 | HTTP Basic với user phải đổi mật khẩu: 403 `You must change your password`, kể cả khi dùng API key làm username. | `app/controllers/application_controller.rb:174` |
| BR-ACC-176 | **[QUIRK]** API key gửi qua tham số hoặc header, atom key và OAuth **không** kiểm tra điều kiện phải đổi mật khẩu hay phải bật 2FA. | `app/controllers/application_controller.rb:151` |
| BR-ACC-177 | **[QUIRK]** HTTP Basic với `login` chưa có và nguồn LDAP on-the-fly: user mới được tạo như khi đăng nhập web. Nếu dữ liệu LDAP không hợp lệ, user chưa lưu vẫn được coi là người đã đăng nhập (không có `id`) trong request đó. Bản mới nên từ chối. | `app/controllers/application_controller.rb:165`, `app/models/user.rb:260` |
| BR-ACC-178 | Admin xác thực theo BR-ACC-172 được làm việc dưới tên người khác bằng header `X-Redmine-Switch-User: <login>`. Người đó phải tồn tại và active, sai thì 412. Header của người không phải admin bị bỏ qua. Không có tác dụng với phiên trình duyệt. | `app/controllers/application_controller.rb:180` |
| BR-ACC-179 | **[QUIRK]** Đổi user khi đang dùng token OAuth có scope `admin`: user đích không bị giới hạn bởi scope của token. | `app/controllers/application_controller.rb:184` |
| BR-ACC-180 | IP của request được gắn vào user hiện tại để đưa vào email bảo mật, không lưu DB. | `app/controllers/application_controller.rb:191` |

### 4.10 OAuth2

Redmine là máy chủ ủy quyền OAuth2. Chi tiết không khai báo trong Redmine lấy theo mặc định của thư viện Doorkeeper 5.9.10.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-190 | Toàn bộ tính năng cần `setting.rest_api_enabled`. Tắt thì trang quản lý ứng dụng, trang cấp quyền và trang ứng dụng đã cấp đều trả 403. | `config/initializers/30-redmine.rb:66` |
| BR-ACC-191 | Chỉ admin quản lý ứng dụng. Tạo, xem chi tiết, sửa, xóa phải qua sudo mode. | `config/initializers/30-redmine.rb:76`, `config/initializers/30-redmine.rb:111` |
| BR-ACC-192 | Chỉ hỗ trợ luồng Authorization Code, có refresh token. PKCE (`plain`, `S256`) được chấp nhận nhưng không bắt buộc. Không hỗ trợ token introspection. | `config/initializers/30-redmine.rb:47`, `config/initializers/30-redmine.rb:28`, `config/initializers/30-redmine.rb:58` |
| BR-ACC-193 | Hạn dùng: authorization code 10 phút, dùng một lần; access token 2 giờ. | `config/initializers/30-redmine.rb:30`, `config/initializers/30-redmine.rb:34` |
| BR-ACC-194 | Access token và refresh token lưu dạng băm; client secret băm BCrypt, chỉ hiện một lần ngay sau khi tạo ứng dụng. | `config/initializers/30-redmine.rb:41`, `app/views/doorkeeper/applications/show.html.erb:17` |
| BR-ACC-195 | Scope trùng tên với permission, cộng scope `admin`. Scope lạ báo lỗi `not_match_configured`. | `config/initializers/30-redmine.rb:51` |
| BR-ACC-196 | Ứng dụng luôn được tự thêm scope của mọi permission public. | `app/controllers/oauth2_applications_controller.rb:26` |
| BR-ACC-197 | Client xin scope ngoài danh sách của ứng dụng: từ chối. Không xin scope nào: nhận các permission public. | `config/initializers/30-redmine.rb:51` |
| BR-ACC-198 | `redirect_uri` bắt buộc, phải là HTTPS trừ khi host là `localhost`, `127.0.0.1`, `::1`; cấm scheme `data`, `vbscript`, `javascript`; không có phần fragment. Scheme riêng của ứng dụng (`myapp://cb`) và `urn:ietf:wg:oauth:2.0:oob` được chấp nhận. | `config/initializers/30-redmine.rb:61`, `config/initializers/30-redmine.rb:64` |
| BR-ACC-199 | Người dùng phải đăng nhập và đồng ý trên trang liệt kê các quyền. Đồng ý và từ chối đều qua sudo mode. Nếu đã có access token còn hiệu lực của cùng ứng dụng với đúng tập scope đó thì bỏ qua trang hỏi. | `config/initializers/30-redmine.rb:115` |
| BR-ACC-200 | Access token gửi qua `Authorization: Bearer`, tham số `access_token` hoặc `bearer_token`. Token hết hạn hoặc đã thu hồi: 401 kèm `WWW-Authenticate: Bearer ... error="invalid_token"`. Token không tồn tại: coi như không gửi. User không active: coi như không đăng nhập. | `app/controllers/application_controller.rb:154` |
| BR-ACC-201 | Quyền khi dùng token: xem BR-AUTH-010 và BR-AUTH-011. Danh sách scope rỗng nghĩa là không có quyền nào. | `app/models/user.rb:827`, `app/models/role.rb:304` |
| BR-ACC-202 | Client OAuth không sửa được My account (403) và không đọc được API key của user, để token quyền hẹp không chiếm được tài khoản. | `app/controllers/my_controller.rb:215`, `app/views/users/show.api.rsb:15`, `app/views/my/account.api.rsb:10` |
| BR-ACC-203 | User xem và thu hồi ứng dụng đã cấp quyền ở "Authorized applications"; thu hồi làm mọi token và code của ứng dụng đó với user mất hiệu lực. | `app/views/my/account.html.erb:6` |

### 4.11 Sudo mode

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-210 | Sudo mode bật theo cấu hình `sudo_mode` (mặc định bật), chỉ áp dụng cho người đã đăng nhập. | `lib/redmine/sudo_mode.rb:218`, `lib/redmine/configuration.rb:30` |
| BR-ACC-211 | Thao tác nhạy cảm yêu cầu nhập lại mật khẩu nếu lần dùng sudo gần nhất đã quá `sudo_mode_timeout` phút (mặc định 15; giá trị `<= 0` dùng 15). | `lib/redmine/sudo_mode.rb:146`, `lib/redmine/sudo_mode.rb:237` |
| BR-ACC-212 | Mỗi thao tác cần sudo được thực hiện sẽ gia hạn mốc thời gian. Các request thường không gia hạn. | `lib/redmine/sudo_mode.rb:74`, `lib/redmine/sudo_mode.rb:208` |
| BR-ACC-213 | Chưa đủ điều kiện: hiện form mật khẩu giữ nguyên các tham số của request ban đầu; nhập đúng thì thực hiện luôn thao tác. Sai báo `notice_account_wrong_password`. | `lib/redmine/sudo_mode.rb:104` |
| BR-ACC-214 | Mật khẩu kiểm tra bằng nguồn xác thực của user (LDAP với user LDAP). | `lib/redmine/sudo_mode.rb:38` |
| BR-ACC-215 | Request `.xml`, `.json` được miễn. | `lib/redmine/sudo_mode.rb:158` |
| BR-ACC-216 | **[QUIRK]** Khóa, mở khóa, xóa user **hàng loạt**, admin tắt 2FA của người khác, admin gán dự án và role từ trang user hoặc nhóm, và đổi avatar không qua sudo mode, trong khi sửa, xóa từng user hay sửa thành viên trong dự án thì có. Bản mới nên áp dụng thống nhất. | `app/controllers/users_controller.rb:42`, `app/controllers/twofa_controller.rb:30`, `app/controllers/principal_memberships_controller.rb:26` |

Thao tác cần sudo mode:

| Màn hình | Thao tác |
|---|---|
| My account | lưu thay đổi; xem và tạo lại API key; tạo lại atom key; xóa tài khoản của mình |
| 2FA | chọn phương thức, bật, tắt; tạo và xem mã dự phòng |
| Email phụ | thêm, sửa, xóa |
| User (admin) | tạo, sửa, xóa từng user |
| Nhóm | tạo, sửa, xóa; thêm, bớt user |
| Nguồn xác thực | sửa, xóa |
| OAuth | tạo, xem, sửa, xóa ứng dụng; đồng ý, từ chối cấp quyền |
| Role; thành viên dự án; webhook | tạo, sửa, xóa |
| Dự án | xóa, xóa hàng loạt |
| Cấu hình | mọi thao tác ở màn hình cấu hình và cấu hình plugin |

### 4.12 Địa chỉ email

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-220 | Địa chỉ bắt buộc, đúng cú pháp email HTML5 (`URI::MailTo::EMAIL_REGEXP`), tối đa 254 ký tự, duy nhất trong toàn hệ thống không phân biệt hoa thường, tính cả email phụ của người khác (lỗi `taken`). | `app/models/email_address.rb:32` |
| BR-ACC-221 | Trước khi lưu: cắt khoảng trắng hai đầu và đổi tên miền quốc tế sang Punycode (`marie@société.example` thành `marie@xn--socit-esab.example`). Địa chỉ gốc đã dài quá 254 ký tự hoặc có nhãn tên miền quá dài thì giữ nguyên để bước kiểm tra báo lỗi. | `app/models/email_address.rb:39` |
| BR-ACC-222 | Tên miền bị từ chối khi khớp `setting.email_domains_denied`, hoặc khi `setting.email_domains_allowed` có giá trị mà tên miền không khớp. Danh sách cách nhau bằng dấu phẩy hoặc khoảng trắng, không phân biệt hoa thường. | `app/models/email_address.rb:72` |
| BR-ACC-223 | Mục bắt đầu bằng dấu chấm (`.example.com`) khớp mọi tên miền con nhưng **không** khớp chính `example.com`. Mục không có dấu chấm đầu chỉ khớp chính xác. | `app/models/email_address.rb:85` |
| BR-ACC-224 | Lỗi tên miền: người đã đăng nhập thấy `domain_not_allowed` kèm tên miền; khách chỉ thấy `invalid`. Áp dụng cho mọi cách tạo email, kể cả LDAP on-the-fly. | `app/models/email_address.rb:160` |
| BR-ACC-225 | Email phụ do chính chủ hoặc admin quản lý. Người khác bị từ chối. | `app/controllers/email_addresses_controller.rb:108` |
| BR-ACC-226 | Tối đa `setting.max_additional_emails` email phụ (mặc định 5), kiểm tra có khóa để hai request đồng thời không vượt. | `app/controllers/email_addresses_controller.rb:31` |
| BR-ACC-227 | **[QUIRK]** Vượt giới hạn thì không thêm và cũng **không** báo lỗi. | `app/controllers/email_addresses_controller.rb:35` |
| BR-ACC-228 | Email chính không xóa được và không sửa được qua màn hình email phụ; chỉ đổi ở My account hoặc form user. Không có thao tác "đặt email phụ làm email chính". | `app/models/email_address.rb:62`, `app/controllers/email_addresses_controller.rb:102` |
| BR-ACC-229 | Với email phụ chỉ sửa được `notify` (nhận hay không nhận thông báo). | `app/controllers/email_addresses_controller.rb:59` |
| BR-ACC-230 | Đổi địa chỉ hoặc xóa một email: xóa token `recovery`, `autologin`, `session` của user. Nếu chính chủ thao tác thì phiên hiện tại được cấp token mới. Thêm email hoặc đổi `notify` không ảnh hưởng. | `app/models/email_address.rb:154`, `app/controllers/email_addresses_controller.rb:79` |
| BR-ACC-231 | **[QUIRK]** Gửi `notify` trùng giá trị hiện tại (hoặc không gửi): lỗi 500. Bản mới nên coi là thành công, không gửi email. | `app/models/email_address.rb:110` |
| BR-ACC-232 | **[QUIRK]** Khách chưa đăng nhập mở được trang email phụ của **user ẩn danh** và thêm được địa chỉ vào đó, vì điều kiện "là chính mình" đúng với user ẩn danh. Chỉ xảy ra khi `setting.login_required = 0`. Bản mới phải chặn: yêu cầu đăng nhập trước. | `app/controllers/email_addresses_controller.rb:22`, `app/controllers/email_addresses_controller.rb:108` |

### 4.13 My account và xóa tài khoản của mình

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-240 | Mọi trang `/my/*` yêu cầu đăng nhập. Chỉ `/my/account` có API (GET và PUT). | `app/controllers/my_controller.rb:22` |
| BR-ACC-241 | Lưu My account ghi cả thuộc tính user và tùy chọn cá nhân. User sai thì không ghi gì. | `app/controllers/my_controller.rb:52` |
| BR-ACC-242 | `notified_project_ids`: chỉ có tác dụng khi `mail_notification = selected`; ngược lại, gửi tham số này sẽ xóa hết lựa chọn cũ. Id được đổi sang số, bỏ trùng và bỏ số `<= 0`; chỉ những dự án user là thành viên mới được ghi. | `app/models/user.rb:589`, `app/models/user.rb:595` |
| BR-ACC-243 | Mức `selected` chỉ được đưa ra để chọn khi user có ít nhất một membership ở dự án chưa lưu trữ. Server không chặn giá trị này. | `app/models/user.rb:609` |
| BR-ACC-244 | `toolbar_language_options`: bỏ khoảng trắng và các ngôn ngữ không được hỗ trợ; kết quả rỗng thì dùng mặc định. | `app/models/user_preference.rb:115` |
| BR-ACC-245 | User tự xóa được tài khoản khi `setting.unsubscribe` bật (mặc định) **và** không phải admin active cuối cùng. | `app/models/user.rb:905` |
| BR-ACC-246 | Tự xóa cần POST kèm `confirm` và sudo mode. Xong thì đăng xuất, về trang chủ, báo `notice_account_deleted`. Không đủ điều kiện: về My account, không báo lỗi. | `app/controllers/my_controller.rb:83` |

### 4.14 My page

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-250 | Ba vùng: `top`, `left`, `right`. Các khối và nội dung: xem bảng dưới. Plugin có thể thêm khối. | `lib/redmine/my_page.rb:24`, `lib/redmine/my_page.rb:79` |
| BR-ACC-251 | Mỗi loại khối chỉ có một bản, riêng `issuequery` tối đa 3. Bản đầu tên `issuequery`, các bản sau `issuequery__1`, `issuequery__2` (số lớn nhất đang dùng cộng 1). | `lib/redmine/my_page.rb:48` |
| BR-ACC-252 | Thêm khối: chỉ nhận đúng tên kế tiếp hợp lệ ở BR-ACC-251, đặt lên đầu vùng `top`. Tên khác: 422. | `app/models/user_preference.rb:180`, `app/controllers/my_controller.rb:172` |
| BR-ACC-253 | Sắp xếp một vùng: chỉ nhận khối đang có trên trang; khối được bỏ khỏi vùng cũ và đưa vào vùng này. Vùng lạ hoặc danh sách rỗng: bỏ qua. | `app/models/user_preference.rb:194` |
| BR-ACC-254 | **[QUIRK]** Khối đang ở vùng được sắp xếp mà không có trong danh sách gửi lên thì **bị xóa** khỏi trang. Client luôn phải gửi đủ danh sách. | `app/models/user_preference.rb:199` |
| BR-ACC-255 | Cấu hình từng khối (`columns`, `sort`, `query_id`, `days`) được trộn vào cấu hình cũ. Khi lưu, cấu hình của khối không còn trên trang bị xóa. | `app/models/user_preference.rb:203`, `app/models/user_preference.rb:209` |
| BR-ACC-256 | Khối lạ còn sót trong bố cục (ví dụ plugin đã gỡ) được bỏ qua khi hiển thị. | `app/helpers/my_helper.rb:50` |

| Khối | Nội dung |
|---|---|
| `issuesassignedtome` | Issue đang mở giao cho mình (theo bộ lọc `me`, xem 06), dự án active. Sắp xếp `priority` giảm, `updated_on` giảm |
| `issuesreportedbyme` | Issue đang mở do mình tạo, dự án active. `updated_on` giảm |
| `issuesupdatedbyme` | Issue đang mở mình từng cập nhật, dự án active. `updated_on` giảm |
| `issueswatched` | Issue đang mở mình theo dõi, dự án active. `updated_on` giảm |
| `issuequery` | Kết quả của một issue query mình nhìn thấy; chưa chọn hoặc query không còn thì hiện ô chọn |
| `news` | 10 tin mới nhất nhìn thấy được, trong các dự án mình là thành viên |
| `calendar` | Tuần hiện tại: issue nhìn thấy được, thuộc dự án mình là thành viên, có `start_date` hoặc `due_date` trong tuần |
| `documents` | 10 tài liệu mới nhất nhìn thấy được |
| `timelog` | Thời gian mình đã ghi trong `days` ngày gần nhất, tính cả hôm nay. Mặc định 7; giá trị ngoài 1..365 dùng 7 |
| `activity` | 10 hoạt động gần nhất của mình |

Các khối issue hiện 10 dòng, cột mặc định `project`, `tracker`, `status`, `subject`; user đổi được cột và thứ tự (`app/helpers/my_helper.rb:96`).

### 4.15 Avatar

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-260 | Thứ tự chọn hình: khách dùng hình ẩn danh; nhóm dùng hình nhóm; ảnh đã tải lên; Gravatar nếu `setting.gravatar_enabled` (URL dùng SHA256 hex của email chính, đổi sang chữ thường trên web; API băm email nguyên văn); cuối cùng là chữ cái đầu của tên trên nền màu chọn theo `id mod 16`. | `app/helpers/avatars_helper.rb:48`, `lib/plugins/gravatar/lib/gravatar.rb:66` |
| BR-ACC-261 | Ảnh tải lên chỉ dùng được khi `setting.avatar_enabled` bật (mặc định) và máy chủ có công cụ tạo ảnh thu nhỏ. Không thì mọi URL avatar trả 404, trừ trang sửa. | `app/models/user.rb:432`, `app/controllers/avatars_controller.rb:99` |
| BR-ACC-262 | Chấp nhận AVIF, GIF, JPEG, PNG, WebP, xác định theo **nội dung** file. Sai loại hoặc không tạo được ảnh thu nhỏ: lỗi `invalid` trên `avatar`, giữ ảnh cũ. Không gửi file: lỗi `blank`. Đều trả 422. | `app/models/user.rb:124`, `app/models/user.rb:438`, `app/controllers/avatars_controller.rb:53` |
| BR-ACC-263 | Ngoài ra áp dụng các giới hạn chung của attachment, ví dụ `setting.attachment_max_size`. | `app/models/user.rb:446` |
| BR-ACC-264 | Thay hoặc xóa avatar thì xóa luôn file cũ. | `app/models/user.rb:1044` |
| BR-ACC-265 | User đổi avatar của mình; admin đổi được của người khác. | `app/controllers/avatars_controller.rb:83` |
| BR-ACC-266 | URL avatar chứa khóa 16 ký tự hex, là phần đầu của HMAC-SHA256 trên `avatar_id` với bí mật của hệ thống, để không dò được theo id. Khóa sai: 404. Ai có URL đều xem được, không xét quyền nhìn thấy user (vẫn theo `setting.login_required`). | `app/models/user.rb:468`, `app/controllers/avatars_controller.rb:74` |
| BR-ACC-267 | Chỉ phát ảnh vuông thu nhỏ, cạnh làm tròn lên bội số của 50, tối đa 800 điểm ảnh; cache 1 ngày. Ảnh gốc (có thể chứa vị trí chụp) chỉ chính chủ và admin tải được. | `app/controllers/avatars_controller.rb:31`, `app/models/attachment.rb:265`, `app/models/user.rb:481` |

### 4.16 Quản trị user

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-270 | Mọi chức năng quản lý user chỉ dành cho admin, trừ xem hồ sơ. | `app/controllers/users_controller.rb:24` |
| BR-ACC-271 | Danh sách user mặc định chỉ lọc user active, sắp theo `login` tăng dần; không bao giờ gồm user ẩn danh. Cột và bộ lọc 2FA chỉ có khi 2FA bật. Bộ lọc `name` tìm trong `login`, họ, tên và mọi email. | `app/models/user_query.rb:46`, `app/models/user_query.rb:128`, `app/models/user_query.rb:191` |
| BR-ACC-272 | Tạo user: mặc định `status = 1`, `language = setting.default_language`, `mail_notification = setting.default_notification_option`, không phải admin. Có `auth_source_id` thì mật khẩu gửi lên bị bỏ qua. | `app/controllers/users_controller.rb:128` |
| BR-ACC-273 | Tạo user kèm `send_information`: gửi email thông tin tài khoản có **mật khẩu dạng chữ thường** (user LDAP thì chỉ nêu tên nguồn). | `app/controllers/users_controller.rb:140` |
| BR-ACC-274 | Sửa user: để trống mật khẩu thì giữ nguyên. Mật khẩu chỉ được xử lý khi user đang dùng xác thực nội bộ, hoặc request đưa `auth_source_id` về rỗng (chuyển từ LDAP về nội bộ). | `app/controllers/users_controller.rb:182` |
| BR-ACC-275 | Sửa làm `status` từ 2 thành 1: gửi email "tài khoản đã kích hoạt". Nếu không phải vậy, user đang active, có `send_information` và không phải chính mình: gửi email thông tin tài khoản, kèm mật khẩu nếu vừa đặt. | `app/controllers/users_controller.rb:201` |
| BR-ACC-276 | Admin nhập mật khẩu mới cho user: gửi email bảo mật "mật khẩu đã đổi" cho user đó. | `app/controllers/users_controller.rb:201` |
| BR-ACC-277 | **[QUIRK]** Dùng `generate_password` khi sửa mà không chọn `send_information`: mật khẩu đổi, mọi phiên bị đăng xuất, nhưng không ai được báo mật khẩu mới. | `app/controllers/users_controller.rb:182`, `app/models/user.rb:1051` |
| BR-ACC-278 | **[QUIRK]** Gửi `password` cho user LDAP mà không gửi `auth_source_id`: mật khẩu không được lưu nhưng user vẫn nhận email "mật khẩu đã đổi". | `app/controllers/users_controller.rb:182`, `app/models/user.rb:184` |
| BR-ACC-279 | **[QUIRK]** Giao diện không cho admin tự khóa hay tự bỏ quyền admin, nhưng server không chặn. Hệ thống có thể không còn admin nào. Bản mới nên chặn ở server. | `app/views/users/_form.html.erb:26`, `app/controllers/users_controller.rb:181` |
| BR-ACC-280 | Xóa một user trên web: gõ đúng `login` (phân biệt hoa thường) vào ô xác nhận, sai thì hiện lại trang xác nhận. Trang này có nút khóa thay cho xóa. API không cần xác nhận. | `app/controllers/users_controller.rb:233` |
| BR-ACC-281 | Admin xóa chính mình khi không thỏa BR-ACC-245: 422. Xóa admin khác thì luôn được. | `app/controllers/users_controller.rb:234` |
| BR-ACC-282 | Khóa, mở khóa, xóa hàng loạt luôn bỏ qua chính mình và user ẩn danh. Không còn user nào: 404. | `app/controllers/users_controller.rb:252`, `app/controllers/users_controller.rb:285` |
| BR-ACC-283 | Xóa hàng loạt phải gõ đúng chữ "Yes" theo ngôn ngữ hiện tại (`general_text_Yes`). | `app/controllers/users_controller.rb:255` |
| BR-ACC-284 | **[QUIRK]** Mở khóa hàng loạt cũng kích hoạt cả user `registered`, nhưng không gửi email "đã kích hoạt" như BR-ACC-275. | `app/controllers/users_controller.rb:266` |

### 4.17 Nhóm

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-290 | Tên nhóm bắt buộc, tối đa 255, duy nhất không phân biệt hoa thường. | `app/models/group.rb:30` |
| BR-ACC-291 | Chỉ admin tạo, sửa, xóa nhóm và quản lý thành viên nhóm. | `app/controllers/groups_controller.rb:24` |
| BR-ACC-292 | Hai nhóm builtin được tự tạo khi cần, mỗi loại một bản; tên hiển thị theo ngôn ngữ. Không thêm user, không sửa, không xóa được, không gán cho user. | `app/models/group_builtin.rb:20`, `app/models/group.rb:42` |
| BR-ACC-293 | **[QUIRK]** API sửa hoặc xóa nhóm builtin trả 204 thành công nhưng không thay đổi gì. Thêm user vào nhóm builtin gây lỗi 500. | `app/controllers/groups_controller.rb:104`, `app/models/group_builtin.rb:39` |
| BR-ACC-294 | Danh sách nhóm trên web gồm cả nhóm builtin, lọc được theo tên. API chỉ trả nhóm thường, thêm `builtin=1` thì trả cả hai. | `app/controllers/groups_controller.rb:33` |
| BR-ACC-295 | Trang nhóm: ai nhìn thấy nhóm (BR-AUTH-044) thì xem được, không thì 404. Trên web, danh sách thành viên chỉ gồm user người xem nhìn thấy. | `app/controllers/groups_controller.rb:168`, `app/views/groups/show.html.erb:17` |
| BR-ACC-296 | **[QUIRK]** API `GET /groups/:id?include=users` trả **mọi** thành viên, kể cả user người gọi không nhìn thấy. Bản mới nên lọc như trên web. | `app/views/groups/show.api.rsb:8` |
| BR-ACC-297 | Thêm user vào nhóm: bỏ qua người đã có trong nhóm. API không thêm được ai thì trả 422. Màn hình chọn chỉ liệt kê user active, nhưng server nhận cả user không active. | `app/controllers/groups_controller.rb:116`, `app/helpers/groups_helper.rb:29` |
| BR-ACC-298 | Bớt user khỏi nhóm: trên web phải gõ xác nhận như BR-ACC-283; API không cần. Không user nào thuộc nhóm: 404. | `app/controllers/groups_controller.rb:135` |
| BR-ACC-299 | Thêm vào nhóm: user nhận mọi role của nhóm trong mọi dự án. Bớt khỏi nhóm: mất các role đó, giữ role được gán trực tiếp. Chi tiết xem 03. | `app/models/group.rb:74`, `app/models/group.rb:90` |
| BR-ACC-300 | **[QUIRK]** API thêm được cả user ẩn danh vào nhóm thường. Bản mới nên từ chối. | `app/controllers/groups_controller.rb:117` |
| BR-ACC-301 | `user_ids` hoặc `group_ids` chứa id không tồn tại: 404, không lưu gì. | `app/models/group.rb:42`, `app/models/user.rb:930` |

### 4.18 Hồ sơ user

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ACC-310 | Xem hồ sơ theo quy tắc nhìn thấy principal (BR-AUTH-044..046); không thấy thì 404. `id = current` là chính mình và yêu cầu đăng nhập. | `app/controllers/users_controller.rb:90`, `app/controllers/users_controller.rb:272` |
| BR-ACC-311 | Dự án, số issue và hoạt động trên hồ sơ chỉ tính những gì **người xem** nhìn thấy. | `app/controllers/users_controller.rb:96` |
| BR-ACC-312 | `hide_mail` bật: web ẩn email với mọi người, kể cả admin và chính chủ. Tắt: web hiện mọi email. API chỉ trả email chính, và luôn trả cho admin. | `app/views/users/show.html.erb:11`, `app/views/users/show.api.rsb:7` |
| BR-ACC-313 | Danh sách nhóm của user chỉ hiện với chính chủ và admin (API: chỉ admin). | `app/views/users/show.html.erb:102` |
| BR-ACC-314 | API trả `status`, `auth_source` cho admin; `admin`, `twofa_scheme` và `api_key` cho admin và chính chủ (`api_key` trừ khi chính chủ dùng OAuth). | `app/views/users/show.api.rsb:4` |

### 4.19 Email bảo mật

Các thao tác sau gửi email `security_notification` hoặc email tài khoản. Nội dung và cách gửi xem [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md).

| Mã | Sự kiện | Người nhận | Nguồn |
|---|---|---|---|
| BR-ACC-320 | Mật khẩu được đổi (tự đổi, khôi phục, admin nhập). Ngoại lệ: `login = admin`, là admin và email còn là `admin@dummy.invalid` | Chính user | `app/models/mailer.rb:444` |
| BR-ACC-321 | Thêm email, trừ khi đó là email duy nhất (user mới tạo) | Chính user | `app/models/email_address.rb:96` |
| BR-ACC-322 | Đổi địa chỉ email | Chính user và địa chỉ **cũ** | `app/models/email_address.rb:110` |
| BR-ACC-323 | Bật, tắt `notify`; xóa email phụ | Chính user và địa chỉ đó | `app/models/email_address.rb:118`, `app/models/email_address.rb:129` |
| BR-ACC-324 | Bật, tắt 2FA; tạo mã dự phòng; dùng mã dự phòng | Chính user | `lib/redmine/twofa/base.rb:56` |
| BR-ACC-325 | "Thêm admin": có thêm một admin active, do tạo mới, được cấp quyền, hoặc được mở khóa | Mọi admin active, sau khi đổi | `app/models/user.rb:1113` |
| BR-ACC-326 | "Bớt admin": một admin active bị xóa hoặc bị bỏ quyền admin, hoặc `status` của một admin đổi sang giá trị khác active | Mọi admin active còn lại | `app/models/user.rb:1127` |
| BR-ACC-327 | Đăng ký, yêu cầu duyệt, đã kích hoạt, quên mật khẩu, thông tin tài khoản | Xem 4.6 và 4.16 | `app/models/mailer.rb:369` |

## 5. Thuật toán

### 5.1 Xác định người dùng của request

```text
function resolveUser(request):
  isApi = request.format in ("xml", "json")
  user = null

  if not isApi:
    if session.user_id and not verifySessionToken(session.user_id, session.tk):
      if not tryAutologin():                     // mở phiên mới nếu thành công
        xóa phiên; báo error_session_expired
        chuyển đến trang đăng nhập; DỪNG

    if session.user_id:
      user = user active có id đó, hoặc null
    else if tryAutologin():
      user = user của cookie
    else if format == "atom" and method == GET and params.key and action nhận atom key:
      user = findActiveUserByToken("feeds", params.key)

  if user == null and setting.rest_api_enabled and action nhận API:
    key = params.key, nếu rỗng thì header X-Redmine-API-Key
    if key:
      user = findActiveUserByToken("api", key)
    else if có access token OAuth tồn tại trong DB:
      if token hết hạn hoặc bị thu hồi: trả 401 invalid_token; DỪNG
      user = user active sở hữu token
      user.oauthScopes = token.scopes
    else if header Authorization bắt đầu bằng "Basic ":
      user = authenticate(username, password, onlyActive = true)   // lỗi LDAP coi như null
      if user and user có 2FA: trả 401; DỪNG
      if user == null: user = findActiveUserByToken("api", username)
      if user and mustChangePassword(user): trả 403; DỪNG

    login = header X-Redmine-Switch-User
    if user and user.isAdmin() and login:
      target = findByLogin(login)
      if target == null or not target.active: trả 412; DỪNG
      user = target

  return user ?? anonymousUser

function tryAutologin():
  if không có cookie autologin or setting.autologin <= 0: return false
  user = findActiveUserByToken("autologin", cookie, maxAgeDays = setting.autologin)
  if user == null: return false
  cập nhật last_login_on; startSession(user)
  return true
```

Sau khi có user, các bước tiếp theo theo đúng thứ tự: kiểm tra `login_required`, chọn ngôn ngữ, kiểm tra cờ đổi mật khẩu, kiểm tra cờ bật 2FA, sudo mode, rồi đến kiểm tra quyền của từng trang (`app/controllers/application_controller.rb:64`).

### 5.2 Xác thực bằng login và mật khẩu

```text
function authenticate(login, password, onlyActive):
  login = trim(login)
  if login == "" or password == "": return null

  user = findByLogin(login)                      // BR-ACC-004
  if user:
    ok = user.auth_source_id ? user.authSource.authenticate(user.login, password)
                             : sha1(user.salt + sha1(password)) == user.hashed_password
    if not ok: return null
    if onlyActive and not user.active: return null
  else:
    attrs = null
    for source in nguồn có onthefly_register:
      attrs = source.authenticate(login, password)   // lỗi: ghi log, thử nguồn kế tiếp
      if attrs: break
    if attrs == null: return null
    user = new User(attrs, login, language = setting.default_language)
    user.save()                                  // có thể thất bại: trả user chưa lưu, BR-ACC-147 và 177

  if user đã lưu and user.active: cập nhật last_login_on
  return user
```

### 5.3 Kiểm tra token phiên

```text
function verifySessionToken(userId, value):
  t = token có action = "session", user_id = userId, value = value
  if t == null: return false
  if setting.session_lifetime > 0 and t.created_on <= now - session_lifetime phút: return false
  if setting.session_timeout  > 0 and t.updated_on <= now - session_timeout phút: return false
  if t.updated_on <= now - 1 phút: t.updated_on = now
  return true
```

### 5.4 Kiểm tra `back_url`

```text
function validateBackUrl(url):                   // trả về đường dẫn tương đối, hoặc false
  if url rỗng hoặc không phải chuỗi: return false
  if urlDecode(url) chứa "..": return false
  u = parse(url); lỗi cú pháp: return false
  for c in (scheme, host, port):
    if u[c] có giá trị and u[c] != request[c]: return false
  path = u bỏ scheme, userinfo, host, port       // giữ path, query, fragment
  if path chứa "\" hoặc ký tự điều khiển 0x00-0x1F: return false
  if path không khớp  ^/([^/]|$) : return false  // chặn "//evil.com" và đường dẫn tương đối
  if path chứa "/login" or "/account/register" or "/account/lost_password": return false
  if ứng dụng chạy dưới thư mục con R and path không bắt đầu bằng R: return false
  return path
```

| `back_url` khi host là `localhost`, `http`, cổng 80 | Kết quả |
|---|---|
| `/projects`, `/`, `/x#frag` | dùng được, giữ nguyên |
| `http://localhost/x?a=1`, `http://localhost:80/x`, `http://user@localhost/x` | `/x?a=1`, `/x`, `/x` |
| `https://localhost/x`, `http://localhost:3000/x`, `//evil.com`, `/\evil`, `projects`, `?a=1`, `http://localhost`, `/a%2e%2e/b` | từ chối |

### 5.5 Kiểm tra mã 2FA

```text
function verify(user, code):
  return verifyTotp(user, code) or verifyBackupCode(user, code)

function verifyTotp(user, code):
  code = bỏ mọi khoảng trắng trong code
  current = floor(now / 30)
  for step in (floor((now - 30) / 30) .. current):
    if user.twofa_totp_last_used_at != null and step <= floor(user.twofa_totp_last_used_at / 30): continue
    if totp(user.twofa_totp_key, step) == code:
      user.twofa_totp_last_used_at = step * 30
      return true
  return false

function verifyBackupCode(user, code):
  code = lowercase(bỏ mọi khoảng trắng trong code)
  t = token có action = "twofa_backup_code", value = code, thuộc về user
  if t == null or not user.active: return false
  xóa t; gửi email bảo mật "backup code used"
  return true
```

### 5.6 Phải bật 2FA

```text
function mustActivateTwofa(user):
  if user.twofa_scheme có giá trị: return false
  if setting.twofa == "2": return true
  if setting.twofa == "3" and user.isAdmin(): return true
  if setting.twofa in ("1", "3") and user thuộc nhóm có twofa_required: return true
  return false
```

## 6. Luồng xử lý

### 6.1 Đăng nhập: kiểm tra tài khoản

```mermaid
flowchart TD
  A["POST /login"] --> B{"login và mật khẩu có giá trị?"}
  B -- Không --> X["Báo sai login hoặc mật khẩu"]
  B -- Có --> C{"User đã có trong DB?"}
  C -- Có --> D{"Có auth_source_id?"}
  D -- Không --> E["So sánh mật khẩu đã băm"]
  D -- Có --> F["Kiểm tra qua LDAP"]
  F -- Lỗi kết nối --> F1["Trang lỗi 500"]
  E --> G{"Đúng?"}
  F --> G
  G -- Không --> X
  G -- Đúng --> H{"Trạng thái user"}
  C -- Không --> I["Thử các nguồn on-the-fly"]
  I -- Không nguồn nào nhận --> X
  I -- Thành công --> J{"Dữ liệu LDAP hợp lệ?"}
  J -- Không --> K["Hiện form đăng ký để bổ sung"]
  J -- Có --> L["Tạo user active"]
  L --> M["Tiếp tục ở sơ đồ 6.2"]
  H -- active --> M
  H -- locked --> N["Báo tài khoản bị khóa"]
  H -- registered --> O["Báo chưa kích hoạt hoặc chờ duyệt"]
```

### 6.2 Đăng nhập: 2FA và mở phiên

```mermaid
flowchart TD
  A["User active, đúng mật khẩu"] --> B{"Đã bật 2FA?"}
  B -- Có --> C["Tạo token twofa_session, bộ đếm = 1"]
  C --> D["Trang nhập mã"]
  D --> E{"Token còn hạn khoảng 2 phút?"}
  E -- Không --> Z["Hủy, về trang chủ"]
  E -- Có --> F["Thay token, bộ đếm + 1"]
  F --> G{"Mã TOTP hoặc mã dự phòng đúng?"}
  G -- Không --> H{"Bộ đếm > 3?"}
  H -- Có --> Y["Báo thử quá nhiều lần, về trang chủ"]
  H -- Không --> D
  G -- Đúng --> I
  B -- Không --> I["Mở phiên mới, ghi token session"]
  I --> J["Tạo cookie autologin nếu được chọn"]
  J --> K["Kích hoạt sudo mode"]
  K --> L["Về back_url hợp lệ hoặc My page"]
  L --> M{"Phiên có cờ pwd?"}
  M -- Có --> N["Bắt đổi mật khẩu tại /my/password"]
  N --> O
  M -- Không --> O{"Phiên có cờ must_activate_twofa?"}
  O -- Có --> P["Bắt bật 2FA, sơ đồ 6.6"]
  O -- Không --> Q["Hiện trang"]
  P --> Q
```

### 6.3 Đăng ký theo từng chế độ

```mermaid
flowchart TD
  A["Mở /account/register"] --> B{"setting.self_registration"}
  B -- "0" --> C["Về trang chủ"]
  B -- "1, 2, 3" --> D["Nộp form"]
  D --> E{"Dữ liệu hợp lệ?"}
  E -- Không --> D
  E -- "Chế độ 1" --> F["Lưu registered, tạo token register"]
  F --> G["Gửi email kích hoạt"]
  G --> H["User mở link"]
  H --> I{"Token còn hạn 1 ngày và user registered?"}
  I -- Không --> J["Về trang chủ, có thể yêu cầu gửi lại"]
  J -. "Đăng nhập đúng mật khẩu rồi bấm gửi lại" .-> G
  I -- Có --> K["Đặt active, xóa token"]
  K --> L["Về trang đăng nhập"]
  E -- "Chế độ 2" --> M["Lưu registered"]
  M --> N["Gửi email cho mọi admin active"]
  N --> O{"Admin kích hoạt?"}
  O -- Có --> P["Đặt active, gửi email đã kích hoạt"]
  O -- "Không, quá 30 ngày" --> Q["Bị tác vụ dọn dẹp xóa"]
  E -- "Chế độ 3" --> R["Lưu active, đăng nhập luôn"]
  R --> S["Về My account"]
```

### 6.4 Quên mật khẩu

```mermaid
flowchart TD
  A["Nhập email tại /account/lost_password"] --> B{"Email thuộc user nào?"}
  B -- "active, được đổi mật khẩu" --> C["Tạo token recovery, gửi link"]
  B -- "registered, chế độ 1" --> D["Gửi lại email kích hoạt"]
  B -- "Trường hợp khác" --> E["Không gửi gì"]
  C --> F["Cùng một thông báo, về trang đăng nhập"]
  D --> F
  E --> F
  C -. "User mở link" .-> G{"Token tồn tại?"}
  G -- Không --> H["Về trang chủ"]
  G -- Có --> I{"Quá 1 ngày?"}
  I -- Có --> J["Báo hết hạn, yêu cầu lại"]
  J --> A
  I -- Không --> K["Chuyển token vào phiên, bỏ khỏi URL"]
  K --> L{"User active?"}
  L -- Không --> H
  L -- Có --> M["Nhập mật khẩu mới"]
  M --> N{"Hợp lệ, và khác mật khẩu cũ nếu bị bắt đổi?"}
  N -- Không --> M
  N -- Có --> O["Lưu, xóa token và mọi phiên, gửi email bảo mật"]
  O --> P["Về trang đăng nhập"]
```

### 6.5 Nhận diện người dùng của request

```mermaid
flowchart TD
  A["Request"] --> B{"Định dạng xml hoặc json?"}
  B -- Không --> C{"Có phiên?"}
  C -- "Có, còn hiệu lực" --> U["Dùng user của phiên"]
  C -- "Hết hiệu lực hoặc không có" --> D{"Cookie autologin hợp lệ?"}
  D -- Có --> D1["Mở phiên mới"]
  D1 --> U
  D -- "Không, và phiên đã hết hiệu lực" --> D2["Về trang đăng nhập"]
  D -- "Không, và không có phiên" --> E{"GET atom có key hợp lệ?"}
  E -- Có --> V["User của atom key, không mở phiên"]
  E -- Không --> F
  B -- Có --> F{"REST API bật và action nhận API?"}
  F -- Không --> Z["Khách ẩn danh"]
  F -- Có --> G{"Có gửi API key?"}
  G -- Có --> G1["User của API key, hoặc ẩn danh nếu sai"]
  G -- Không --> H{"Có token OAuth?"}
  H -- "Hết hạn, thu hồi" --> H1["401"]
  H -- "Còn hạn" --> H2["User của token, giới hạn theo scope"]
  H -- Không --> I{"HTTP Basic?"}
  I -- Không --> Z
  I -- Có --> J["Thử mật khẩu, rồi API key; kiểm tra BR-ACC-090 và 175"]
  G1 --> S{"Admin kèm X-Redmine-Switch-User?"}
  H2 --> S
  J --> S
  S -- Có --> S1["Chuyển sang user đích, sai thì 412"]
  S -- Không --> T["Giữ nguyên user"]
```

### 6.6 Bật 2FA

```mermaid
sequenceDiagram
  actor U as User
  participant S as Hệ thống
  participant A as Ứng dụng TOTP
  U->>S: Chọn bật 2FA (hoặc bị bắt bật)
  S->>S: Kiểm tra setting.twofa khác 0, sudo mode, chưa có 2FA
  S->>S: Tạo khóa TOTP mới, lưu vào user
  S-->>U: Hiện QR và khóa dạng chữ
  U->>A: Quét QR
  A-->>U: Mã 6 chữ số
  U->>S: Nộp mã
  alt Mã sai hoặc quá hạn
    S-->>U: Báo twofa_invalid_code, nhập lại với cùng khóa
  else Mã đúng
    S->>S: Đặt twofa_scheme, xóa token recovery, autologin, session
    S->>S: Cấp token session mới cho phiên hiện tại
    S-->>U: Email bảo mật, về My account, gợi ý tạo mã dự phòng
  end
```

### 6.7 Cấp quyền OAuth2

```mermaid
sequenceDiagram
  actor U as User
  participant C as Ứng dụng client
  participant S as Hệ thống
  C->>U: Chuyển đến /oauth/authorize
  U->>S: Mở trang cấp quyền
  alt Chưa đăng nhập
    S-->>U: Chuyển đến đăng nhập, giữ back_url
  else REST API tắt
    S-->>U: 403
  else client_id, redirect_uri hoặc scope sai
    S-->>U: Trang lỗi 400, không chuyển về client
  else Hợp lệ
    S-->>U: Trang liệt kê quyền
    U->>S: Đồng ý (qua sudo mode)
    S-->>C: redirect_uri kèm code, hạn 10 phút
    C->>S: POST /oauth/token với code và client secret
    S-->>C: access_token 2 giờ, refresh_token
    C->>S: Gọi API với Authorization Bearer
  end
```

### 6.8 Sudo mode

```mermaid
flowchart TD
  A["Gọi thao tác nhạy cảm"] --> B{"xml/json, sudo tắt, hoặc chưa đăng nhập?"}
  B -- Có --> X["Bỏ qua sudo mode"]
  B -- Không --> C{"Lần dùng sudo gần nhất trong 15 phút?"}
  C -- Có --> D["Thực hiện, gia hạn mốc thời gian"]
  C -- Không --> E{"Request có sudo_password?"}
  E -- Không --> F["Hiện form mật khẩu, giữ tham số gốc"]
  F --> A
  E -- Có --> G{"Mật khẩu đúng?"}
  G -- Không --> H["Báo sai mật khẩu"]
  H --> F
  G -- Đúng --> D
```

## 7. Tác động phụ và xóa dây chuyền

### 7.1 Xóa user

Áp dụng cho mọi cách xóa: admin xóa, tự xóa, xóa hàng loạt, tác vụ dọn dẹp. Trong cột "Xử lý", "ẩn danh" nghĩa là chuyển sang user ẩn danh.

| Mã | Dữ liệu | Xử lý | Nguồn |
|---|---|---|---|
| BR-ACC-340 | Issue: `author_id`; attachment, comment, message, news, `wiki_contents`, `wiki_content_versions`: `author_id` | ẩn danh | `app/models/user.rb:1070` |
| BR-ACC-341 | Issue: `assigned_to_id` | `null`, không tạo journal | `app/models/user.rb:1077` |
| BR-ACC-342 | Journal: `user_id`, `updated_by_id` | ẩn danh | `app/models/user.rb:1078` |
| BR-ACC-343 | Chi tiết journal về `assigned_to_id`: `old_value`, `value` | đổi id thành id của user ẩn danh | `app/models/user.rb:1080` |
| BR-ACC-344 | Time entry: `user_id` | ẩn danh, giữ nguyên số giờ | `app/models/user.rb:1091` |
| BR-ACC-345 | Query riêng tư | xóa | `app/models/user.rb:1089` |
| BR-ACC-346 | Query công khai hoặc theo role | ẩn danh | `app/models/user.rb:1090` |
| BR-ACC-347 | Token, watcher, email, tùy chọn cá nhân, reaction, webhook, code và token OAuth, avatar, custom field value của user | xóa | `app/models/user.rb:100`, `app/models/user.rb:1092` |
| BR-ACC-348 | Membership và role trong mọi dự án; quan hệ với nhóm | xóa | `app/models/principal.rb:31`, `app/models/user.rb:95` |
| BR-ACC-349 | `changesets.user_id`; `issue_categories.assigned_to_id`; `projects.default_assigned_to_id` | `null` | `app/models/user.rb:99`, `app/models/principal.rb:37`, `app/models/principal.rb:210` |
| BR-ACC-350 | Giá trị custom field kiểu `user` trỏ đến user này, ở mọi đối tượng | xóa giá trị | `app/models/principal.rb:215` |
| BR-ACC-351 | **[QUIRK]** `time_entries.author_id` và `imports.user_id` không được dọn, còn trỏ đến id đã xóa. Bản mới nên chuyển `author_id` sang user ẩn danh. | giữ nguyên | `app/models/user.rb:1070` |

Các thay đổi này ghi thẳng vào DB: không tạo journal, không gửi thông báo, không cập nhật `updated_on` của issue.

### 7.2 Xóa nhóm

| Mã | Dữ liệu | Xử lý | Nguồn |
|---|---|---|---|
| BR-ACC-355 | Issue giao cho nhóm | `assigned_to_id = null`, không tạo journal | `app/models/group.rb:116` |
| BR-ACC-356 | Watcher là nhóm; giá trị custom field kiểu `user` trỏ đến nhóm | xóa | `app/models/group.rb:120` |
| BR-ACC-357 | Membership của nhóm, kéo theo role mà thành viên nhóm nhận từ đó | xóa, chi tiết xem 03 | `app/models/principal.rb:31` |
| BR-ACC-358 | `issue_categories.assigned_to_id`, `projects.default_assigned_to_id` | `null` | `app/models/principal.rb:37`, `app/models/principal.rb:210` |
| BR-ACC-359 | Chi tiết journal nhắc đến nhóm | giữ nguyên id cũ, khác với khi xóa user | `app/models/group.rb:116` |
| BR-ACC-360 | User trong nhóm | không bị xóa, chỉ rời nhóm | `app/models/group.rb:23` |

### 7.3 Token bị xóa khi tài khoản thay đổi

| Sự kiện | `session`, `autologin`, `recovery` | `api`, `feeds`, OAuth |
|---|---|---|
| Đổi mật khẩu | xóa | giữ |
| Đổi địa chỉ hoặc xóa một email | xóa | giữ |
| Rời trạng thái active | xóa | giữ, nhưng không dùng được cho đến khi active lại |
| Bật 2FA | xóa | giữ |
| Tắt 2FA | giữ | giữ |
| Đăng xuất | chỉ xóa token của phiên và cookie hiện tại | giữ |
| Xóa user | xóa | xóa |

Khi chính chủ là người thao tác (đổi mật khẩu ở My account, đổi email, bật 2FA), phiên hiện tại được cấp lại token nên không bị đăng xuất. Admin đổi mật khẩu của chính mình qua form quản trị user thì **không** được cấp lại và phải đăng nhập lại, trừ khi đổi email cùng lúc (`app/controllers/users_controller.rb:196`).

## 8. Setting và permission liên quan

Module này gần như không dùng permission theo dự án: các thao tác quản trị xét quyền **admin**, các thao tác cá nhân xét **chính chủ**. Ngoại lệ: import user cần `import_users` (xem 06), và việc nhìn thấy user, nhóm dựa vào `users_visibility` của role (xem 01).

| Setting | Mặc định | Dùng ở |
|---|---|---|
| `login_required` | 0 | Bắt đăng nhập mọi trang, trừ `/login`, `/logout`, `/account/*` (BR-AUTH-096) |
| `self_registration` | 2 | 4.6 |
| `show_custom_fields_on_registration` | 1 | BR-ACC-122 |
| `lost_password` | 1 | BR-ACC-129 |
| `unsubscribe` | 1 | BR-ACC-245 |
| `password_min_length`, `password_required_char_classes`, `password_max_age` | 8, rỗng, 0 | 4.2 |
| `twofa` | 1 | 4.4 |
| `session_lifetime`, `session_timeout` | 0, 0 (phút) | BR-ACC-101 |
| `autologin` | 0 (ngày) | BR-ACC-105, 106 |
| `max_additional_emails`, `email_domains_allowed`, `email_domains_denied` | 5, rỗng, rỗng | 4.12 |
| `rest_api_enabled` | 0 | 4.8, 4.9, 4.10 |
| `user_format` | `firstname_lastname` | BR-ACC-009 |
| `default_language`, `force_default_language_for_anonymous`, `force_default_language_for_loggedin` | `en`, 0, 0 | BR-ACC-010, 011 |
| `default_notification_option` | `only_assigned` | BR-ACC-006 |
| `default_users_hide_mail`, `default_users_no_self_notified`, `default_users_time_zone`, `default_users_auto_watch_on` | 1, 1, rỗng, `issue_created` và `issue_contributed_to` | 2.5 |
| `avatar_enabled`, `gravatar_enabled`, `gravatar_default` | 1, 0, rỗng | 4.15 |
| `host_name` | `localhost:3000` | issuer của TOTP |

Cấu hình trong file (không phải setting trong DB): `autologin_cookie_name`, `autologin_cookie_path`, `autologin_cookie_secure`, `database_cipher_key`, `sudo_mode` (mặc định bật), `sudo_mode_timeout` (15 phút), `avatar_server_url`.

## 9. Kịch bản nghiệm thu

**Đăng nhập**

1. Given có user `admin`, When đăng nhập với `" AdMin "` và đúng mật khẩu, Then thành công.
2. Given có cả `admin` và `ADMIN`, When đăng nhập `ADMIN`, Then dùng đúng user `ADMIN`.
3. Given user bị khóa, When sai mật khẩu, Then chỉ thấy "Invalid user or password". When đúng mật khẩu, Then thấy "Your account is locked".
4. Given `must_change_passwd = true` và `setting.twofa = 2`, When đăng nhập rồi mở `/issues`, Then bị chuyển đến `/my/password`; đổi xong thì mọi trang chuyển đến bước bật 2FA.
5. Given user đang đăng nhập, When admin đặt `must_change_passwd = true`, Then phiên đang chạy vẫn dùng bình thường; lần đăng nhập sau mới bị bắt đổi.
6. Given `password_max_age = 7` và mật khẩu đổi 14 ngày trước, When đăng nhập, Then bị bắt đổi mật khẩu.
7. Given `back_url = //evil.com`, When đăng nhập thành công, Then về My page.

**2FA**

8. Given user đã bật 2FA, When nhập sai mã 2 lần rồi đúng ở lần 3, Then đăng nhập thành công và về đúng `back_url`.
9. Given như trên, When sai 3 lần, Then về trang chủ với "Too many tries" và phải nhập lại mật khẩu.
10. Given vừa dùng một mã TOTP, When dùng lại chính mã đó trong 30 giây, Then bị từ chối.
11. Given có mã dự phòng `ab12cd34ef56`, When nhập `AB12 CD34 EF56`, Then đăng nhập được; nhập lần thứ hai thì bị từ chối.
12. Given nhóm G có `twofa_required`, `setting.twofa = 1`, When thành viên của G đăng nhập, Then bị bắt bật 2FA. With `setting.twofa = 0`, Then không.
13. Given admin A và user B có 2FA, When A tắt 2FA của B, Then không cần mã và B nhận email. When A dùng chức năng này với chính mình, Then 403.
14. Given 3 user có 2FA, When admin chuyển `setting.twofa` sang 0, Then cả 3 mất 2FA và mỗi người nhận một email.

**Phiên và token**

15. Given user đăng nhập ở hai trình duyệt, When đổi mật khẩu ở trình duyệt 1, Then trình duyệt 1 vẫn đăng nhập, trình duyệt 2 bị "Your session has expired".
16. Given user đang đăng nhập, When admin khóa rồi mở khóa ngay, Then phiên cũ không dùng lại được, nhưng API key vẫn dùng được (khi REST API bật).
17. Given `session_timeout = 10` và cookie autologin còn hạn, When quay lại sau 15 phút, Then được vào tiếp với phiên mới.
18. Given `autologin = 7`, When dùng cookie mỗi ngày, Then từ ngày thứ 8 sau khi tạo, cookie không còn tác dụng.
19. Given đang đăng nhập trên trình duyệt, When mở `/users/current.json` không kèm khóa, Then 401 (REST API bật) hoặc 403 (REST API tắt).

**Đăng ký và khôi phục**

20. Given chế độ 1, When đăng ký rồi mở link sau 2 ngày, Then về trang chủ, tài khoản vẫn `registered`.
21. Given chế độ 2, When đăng ký, Then mọi admin active nhận email; When admin đặt `status = 1` trên form sửa, Then user nhận email đã kích hoạt.
22. Given email phụ `b@x.org` của user U, When yêu cầu quên mật khẩu với `B@X.org`, Then link gửi đến `b@x.org`.
23. Given user bị khóa hoặc email không tồn tại, When yêu cầu quên mật khẩu, Then thấy cùng thông báo như trường hợp thành công và không có email nào được gửi.
24. Given LDAP trả về thiếu email và đăng ký đang tắt, When đăng nhập lần đầu, Then hiện form bổ sung không có ô `login`; nộp xong thì vào My account với `auth_source_id` đúng.

**API** (REST API đang bật, trừ khi nói khác)

25. Given user có 2FA, When gọi API bằng Basic `login`/mật khẩu, Then 401. When dùng API key làm username, Then 200.
26. Given API key của admin và `X-Redmine-Switch-User` là user bị khóa, Then 412. Given API key của người thường, Then header bị bỏ qua.
27. Given token OAuth chỉ có scope `view_issues`, When gọi `PUT /my/account.json`, Then 403. When `GET /users/current.json`, Then 200 và không có `api_key`.

**Quản trị**

28. Given chỉ có một admin active, When admin đó tự xóa tài khoản, Then không xóa được (My account: về trang cũ; quản trị user: 422).
29. Given user U là tác giả issue #1 và được giao issue #2, When xóa U, Then #1 có tác giả ẩn danh, #2 không còn người được giao, không có journal mới.
30. Given danh sách chọn gồm chính admin và user B, When khóa hàng loạt, Then chỉ B bị khóa.
31. Given U có role Developer trực tiếp và Manager từ nhóm G trong dự án P, When bớt U khỏi G, Then U còn Developer, mất Manager.
32. Given `email_domains_denied = .bad.com`, When đăng ký với `a@bad.com`, Then được chấp nhận; với `a@x.bad.com`, Then bị từ chối.
