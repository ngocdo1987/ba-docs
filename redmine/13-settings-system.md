# 13. Cấu hình hệ thống, tác vụ nền, plugin

## 1. Mục đích và phạm vi

Liệt kê toàn bộ 122 setting do admin thay đổi lúc chạy, cấu hình tĩnh trong file, các tác vụ định kỳ, tác vụ bất đồng bộ và cơ chế mở rộng. Hành vi chi tiết mà mỗi setting điều khiển nằm ở tài liệu module tương ứng.

## 2. Thực thể

`settings(name, value, updated_on)`: mỗi dòng ghi đè một giá trị mặc định khai báo trong `config/settings.yml`. Danh sách, map được lưu dạng chuỗi YAML.

| Kiểu | Cách hiểu giá trị |
|---|---|
| bool | chuỗi `"0"` / `"1"`; bật khi chuyển sang số nguyên lớn hơn 0 |
| int | chuỗi số nguyên |
| string | chuỗi |
| list, map | cấu trúc tuần tự hóa |

## 3. Business rule

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SYS-001 | Tên setting phải nằm trong danh sách khai báo. Đọc một tên không tồn tại là lỗi lập trình, phải báo lỗi. | `app/models/setting.rb:98` |
| BR-SYS-002 | Chưa có dòng trong DB thì dùng giá trị mặc định. | `app/models/setting.rb:420` |
| BR-SYS-003 | Setting khai báo `format: int` chỉ nhận số nguyên. | `app/models/setting.rb:99` |
| BR-SYS-004 | Lưu `null` được chuyển thành chuỗi rỗng. | `app/models/setting.rb:131` |
| BR-SYS-005 | Giá trị được đệm trong bộ nhớ. Đầu mỗi request, nếu `max(settings.updated_on)` mới hơn lần đệm thì xóa toàn bộ đệm. Nhờ vậy nhiều tiến trình cùng thấy thay đổi. | `app/models/setting.rb:329` |
| BR-SYS-006 | Lưu nhiều setting: kiểm tra tất cả trước; có bất kỳ lỗi nào thì **không lưu gì** và hiện lại form kèm lỗi. | `app/models/setting.rb:140` |
| BR-SYS-007 | Phần tử rỗng trong danh sách gửi lên bị loại trước khi lưu. | `app/models/setting.rb:228` |
| BR-SYS-008 | Tên setting lạ trong form bị bỏ qua, không báo lỗi. | `app/models/setting.rb:150` |
| BR-SYS-009 | Nếu có setting đánh dấu 🔒 thực sự đổi giá trị, gửi **một** email cảnh báo bảo mật liệt kê các setting đã đổi, xem [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md). | `app/models/setting.rb:158` |
| BR-SYS-010 | `mail_handler_body_delimiters` (tách theo dòng) và `mail_handler_excluded_filenames` (tách theo dấu phẩy): khi cờ regex tương ứng bật, từng phần tử phải là biểu thức chính quy hợp lệ. Cờ được lấy từ form nếu có gửi, nếu không lấy giá trị đang lưu. | `app/models/setting.rb:164` |
| BR-SYS-011 | `mail_from` phải chứa một địa chỉ email hợp lệ, cho phép dạng `Tên <a@b.c>`. | `app/models/setting.rb:190` |
| BR-SYS-012 | `default_issue_due_date_offset`: rỗng, hoặc số nguyên ≥ 0. Ô kiểm "bật" trong form bằng 0 thì lưu rỗng. | `app/models/setting.rb:198` |
| BR-SYS-013 | `favicon`: tối đa 32 KB, chỉ nhận PNG hoặc ICO (xác định theo **nội dung** file, không theo đuôi). Lưu dạng base64 kèm 8 ký tự đầu của SHA-256 làm mã phiên bản trong URL. | `app/models/setting.rb:214` |
| BR-SYS-014 | Chuyển `twofa` từ giá trị khác 0 về `0`: gỡ ghép nối 2FA của **mọi** người dùng. | `app/models/setting.rb:262` |
| BR-SYS-015 | `commit_update_keywords`: các mảng song song trong form được ghép thành danh sách luật `{keywords, status_id?, done_ratio?, if_tracker_id?...}`; bỏ luật không có từ khóa và bỏ thuộc tính rỗng. | `app/models/setting.rb:245` |
| BR-SYS-016 | `per_page_options`: tách bằng dấu phẩy hoặc khoảng trắng, chỉ giữ số dương, sắp tăng dần. Phần tử nhỏ nhất là cỡ trang mặc định; danh sách rỗng thì dùng 25. | `app/models/setting.rb:304` |
| BR-SYS-017 | `enabled_scm` trả về giao của giá trị lưu với các SCM hệ thống hỗ trợ mà trên máy chủ có lệnh dùng được **và** đã cấu hình `scm_<tên>_path_regexp` (mục 5). | `app/models/setting.rb:391` |
| BR-SYS-018 | Chỉ admin truy cập màn hình cấu hình, và phải qua sudo mode. | `app/controllers/settings_controller.rb:27` |
| BR-SYS-019 | Trang thông tin hệ thống kiểm tra: tài khoản admin mặc định đã đổi, thư mục file ghi được, migration đã chạy đủ, các công cụ ngoài (MiniMagick, convert, Ghostscript, pandoc, mermaid) có sẵn, và ở production hàng đợi tác vụ không phải loại chạy trong bộ nhớ. | `app/controllers/admin_controller.rb:80` |
| BR-SYS-020 | Nút nạp dữ liệu mặc định chỉ thành công khi hệ thống chưa có dữ liệu cấu hình, xem [03-projects.md](03-projects.md). | `app/controllers/admin_controller.rb:58` |

## 4. Danh sách setting

🔒 = đổi giá trị sẽ gửi cảnh báo bảo mật. Nguồn mặc định: `config/settings.yml`. Nhóm theo tab của màn hình quản trị (`app/helpers/settings_helper.rb:21`).

### General

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `app_title` | string | `Redmine` | Tên hệ thống ở tiêu đề trang, feed |
| `welcome_text` | string | đoạn chào | Nội dung trang chủ, có định dạng wiki |
| `per_page_options` | string | `25,50,100` | Các cỡ trang người dùng được chọn, xem BR-SYS-016 |
| `search_results_per_page` | int | `10` | Số kết quả tìm kiếm mỗi trang |
| `activity_days_default` | int | `10` | Số ngày trên một trang Activity |
| `host_name` | string | `localhost:3000` | Host (và đường dẫn con) dùng để tạo link trong email |
| `protocol` 🔒 | string | `http` | `http`, `https`: dùng cho link trong email |
| `text_formatting` | string | `common_mark` | `common_mark`, `textile`, rỗng (chữ thuần) |
| `cache_formatted_text` | bool | `0` | Đệm HTML của văn bản dài hơn 2 KB |
| `wiki_compression` | string | rỗng | `gzip` hoặc rỗng: nén các phiên bản wiki cũ |
| `feeds_limit` | int | `15` | Số mục tối đa trong feed Atom |
| `reactions_enabled` | bool | `1` | Bật tính năng thả cảm xúc |

### Display

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `ui_theme` | string | rỗng | Thư mục theme; rỗng là theme mặc định |
| `favicon` | map | `{}` | Favicon tùy chỉnh, xem BR-SYS-013 |
| `default_language` | string | `en` | Ngôn ngữ mặc định |
| `force_default_language_for_anonymous` | bool | `0` | Bỏ qua `Accept-Language` của trình duyệt |
| `force_default_language_for_loggedin` | bool | `0` | Bỏ qua ngôn ngữ người dùng tự chọn |
| `start_of_week` | string | rỗng | `1` thứ hai, `6` thứ bảy, `7` chủ nhật, rỗng: theo ngôn ngữ |
| `date_format` | string | rỗng | Một trong 9 mẫu: `%Y-%m-%d`, `%d/%m/%Y`, `%d.%m.%Y`, `%d-%m-%Y`, `%m/%d/%Y`, `%d %b %Y`, `%d %B %Y`, `%b %d, %Y`, `%B %d, %Y`; rỗng: theo ngôn ngữ |
| `time_format` | string | rỗng | `%H:%M`, `%I:%M %p`; rỗng: theo ngôn ngữ |
| `timespan_format` | string | `minutes` | `minutes` hiện `0:45`, `decimal` hiện `0.75` |
| `user_format` | symbol | `firstname_lastname` | Cách hiển thị và sắp xếp tên người, xem [02-accounts.md](02-accounts.md) |
| `avatar_enabled` | bool | `1` | Cho phép ảnh đại diện tải lên |
| `gravatar_enabled` | bool | `0` | Dùng Gravatar khi không có ảnh tải lên |
| `gravatar_default` | string | rỗng | Rỗng (chữ cái đầu do hệ thống vẽ), `initials`, `color`, `mm`, `identicon`, `monsterid`, `wavatar`, `retro`, `robohash` |
| `thumbnails_enabled` | bool | `1` | Hiện ảnh thu nhỏ của file đính kèm |
| `thumbnails_size` | int | `100` | Cạnh ảnh thu nhỏ, px |
| `new_item_menu_tab` | int | `2` | `0` không có, `1` tab "New issue", `2` menu "+" |
| `wiki_tablesort_enabled` | bool | `0` | Cho phép sắp xếp bảng trong nội dung wiki |

### Authentication

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `login_required` 🔒 | bool | `0` | Bắt buộc đăng nhập để xem mọi trang |
| `autologin` | int | `0` | Số ngày ghi nhớ đăng nhập: `0` tắt, giao diện cho 1, 7, 30, 365 |
| `self_registration` 🔒 | string | `2` | `0` tắt, `1` kích hoạt qua email, `2` admin duyệt, `3` tự động |
| `show_custom_fields_on_registration` | bool | `1` | Hiện custom field của user ở form đăng ký |
| `password_min_length` 🔒 | int | `8` | Độ dài tối thiểu |
| `password_required_char_classes` 🔒 | list | `[]` | `uppercase`, `lowercase`, `digits`, `special_chars` |
| `password_max_age` 🔒 | int | `0` | Số ngày phải đổi mật khẩu: `0` tắt, giao diện cho 7, 30, 60, 90, 180, 365 |
| `lost_password` 🔒 | bool | `1` | Cho phép tự lấy lại mật khẩu |
| `twofa` 🔒 | string | `1` | `0` tắt, `1` tùy chọn, `3` bắt buộc với admin, `2` bắt buộc với mọi người |
| `session_lifetime` 🔒 | int | `0` | Tuổi thọ tối đa của session, phút; `0` không giới hạn |
| `session_timeout` 🔒 | int | `0` | Hết hạn khi không hoạt động, phút; `0` không giới hạn |

### API

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `rest_api_enabled` 🔒 | bool | `0` | Bật REST API, kể cả OAuth |
| `jsonp_enabled` 🔒 | bool | `0` | Cho phép bọc JSON trong callback |
| `webhooks_enabled` 🔒 | bool | `0` | Bật webhook |

### Projects

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `default_projects_public` | bool | `1` | Dự án mới là công khai |
| `default_projects_modules` | list | cả 10 module | Module bật sẵn cho dự án mới |
| `default_projects_tracker_ids` | list | null | Tracker bật sẵn; `null` nghĩa là mọi tracker |
| `sequential_project_identifiers` | bool | `0` | Tự đề xuất identifier kế tiếp |
| `new_project_user_role_id` | int | rỗng | Role gán cho người không phải admin khi họ tạo dự án |
| `project_list_display_type` | string | `board` | `board`, `list` |
| `project_list_defaults` | map | cột `name, identifier, short_description` | Cột mặc định của danh sách dự án |
| `default_project_query` | string | rỗng | ID truy vấn dự án mặc định (phải công khai) |

### Users

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `max_additional_emails` | int | `5` | Số email phụ tối đa mỗi người |
| `email_domains_allowed` | string | null | Danh sách domain được phép, tách bằng phẩy hoặc khoảng trắng; rỗng: mọi domain |
| `email_domains_denied` | string | null | Danh sách domain bị cấm; xét **trước** danh sách cho phép |
| `unsubscribe` | bool | `1` | Cho phép tự xóa tài khoản |
| `default_users_hide_mail` | bool | `1` | Mặc định ẩn email |
| `default_notification_option` | string | `only_assigned` | Mức nhận email mặc định, xem [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| `default_users_no_self_notified` | bool | `1` | Mặc định không nhận email về thao tác của chính mình |
| `default_users_time_zone` | string | rỗng | Múi giờ mặc định |
| `default_users_auto_watch_on` | list | `issue_created, issue_contributed_to` | Tự động theo dõi khi tạo hoặc tham gia |

### Issue tracking

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `cross_project_issue_relations` | bool | `0` | Cho quan hệ giữa issue khác dự án |
| `link_copied_issue` | string | `ask` | `yes`, `no`, `ask`: tạo quan hệ `copied_to` khi sao chép |
| `copy_attachments_on_issue_copy` | string | `ask` | `yes`, `no`, `ask`: chép file đính kèm khi sao chép |
| `cross_project_subtasks` | string | `tree` | Issue con được nằm ở: rỗng (cùng dự án), `system`, `tree`, `hierarchy`, `descendants` |
| `close_duplicate_issues` | bool | `1` | Đóng issue gốc thì đóng luôn các issue trùng |
| `issue_group_assignment` | bool | `0` | Cho giao issue cho nhóm |
| `assignee_dropdown_display_format` | string | `users_then_groups` | `users_then_groups`, `groups_then_users`, `users_by_group` |
| `default_issue_start_date_to_creation_date` | bool | `0` | Ngày bắt đầu mặc định là hôm nay |
| `default_issue_due_date_offset` | string | rỗng | Hạn mặc định sau hôm nay bao nhiêu ngày; rỗng là không đặt |
| `display_subprojects_issues` | bool | `1` | Danh sách ở dự án cha gồm cả dự án con |
| `issue_done_ratio` | string | `issue_field` | `issue_field` (nhập tay) hoặc `issue_status` (theo trạng thái) |
| `issue_done_ratio_interval` | int | `10` | Bước chọn % hoàn thành: `5`, `10` |
| `non_working_week_days` | list | `6, 7` | Ngày nghỉ trong tuần, `1` thứ hai đến `7` chủ nhật |
| `issues_export_limit` | int | `500` | Số issue tối đa khi xuất CSV/PDF |
| `gantt_items_limit` | int | `500` | Số dòng tối đa trên Gantt |
| `gantt_months_limit` | int | `24` | Số tháng tối đa trên Gantt |
| `parent_issue_dates` | string | `derived` | `derived` tính từ issue con, `independent` nhập riêng |
| `parent_issue_priority` | string | `derived` | như trên |
| `parent_issue_done_ratio` | string | `derived` | như trên |
| `issue_list_default_columns` | list | `tracker, status, priority, subject, assigned_to, updated_on` | Cột mặc định |
| `issue_list_default_totals` | list | `[]` | Cột tính tổng mặc định |
| `default_issue_query` | string | rỗng | ID truy vấn issue mặc định toàn hệ thống |
| `related_issues_default_columns` | list | `status, assigned_to, start_date, due_date, done_ratio` | Cột ở bảng issue con và issue liên quan |
| `display_related_issues_table_headers` | bool | `0` | Hiện tiêu đề cột ở các bảng đó |

### Time tracking

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `timelog_required_fields` | list | `[]` | `issue_id`, `comments` |
| `timelog_max_hours_per_day` | int | `999` | Tổng giờ tối đa một người một ngày |
| `timelog_accept_0_hours` | bool | `1` | Nhận 0 giờ |
| `timelog_accept_future_dates` | bool | `1` | Nhận ngày tương lai |
| `timelog_accept_closed_issues` | bool | `1` | Nhận thời gian trên issue đã đóng |
| `time_entry_list_defaults` | map | cột `spent_on, user, activity, issue, comments, hours`; tổng `hours` | Cột và tổng mặc định |

### Files

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `attachment_max_size` | int | `5120` | Cỡ file tối đa, KB |
| `bulk_download_max_size` | int | `102400` | Tổng cỡ khi tải tất cả, KB |
| `attachment_extensions_allowed` | string | null | Đuôi file được phép |
| `attachment_extensions_denied` | string | null | Đuôi file bị cấm |
| `file_max_size_displayed` | int | `512` | Cỡ file văn bản tối đa hiển thị trực tiếp, KB |
| `diff_max_lines_displayed` | int | `1500` | Số dòng diff tối đa hiển thị |
| `repositories_encodings` | string | rỗng | Bảng mã thử lần lượt khi chuyển nội dung sang UTF-8, tách bằng phẩy |

### Email notifications

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `mail_from` | string | `redmine@example.net` | Địa chỉ gửi |
| `plain_text_mail` | bool | `0` | Chỉ gửi chữ thuần |
| `show_status_changes_in_mail_subject` | bool | `1` | Thêm trạng thái vào tiêu đề email |
| `notified_events` | list | `issue_added, issue_updated` | Tập con của: `issue_added`, `issue_updated` (cha của `issue_note_added`, `issue_status_updated`, `issue_assigned_to_updated`, `issue_priority_updated`, `issue_fixed_version_updated`, `issue_attachment_added`), `news_added`, `news_comment_added`, `document_added`, `file_added`, `message_posted`, `wiki_content_added`, `wiki_content_updated` |
| `emails_header` | string | rỗng | Đoạn đầu mọi email |
| `emails_footer` | string | đoạn hướng dẫn | Đoạn cuối mọi email |

### Incoming emails

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `mail_handler_body_delimiters` | string | rỗng | Mỗi dòng một dấu cắt nội dung |
| `mail_handler_enable_regex_delimiters` | bool | `0` | Coi dấu cắt là regex |
| `mail_handler_excluded_filenames` | string | rỗng | Tên file bỏ qua, tách bằng phẩy, nhận `*` |
| `mail_handler_enable_regex_excluded_filenames` | bool | `0` | Coi tên file là regex |
| `mail_handler_preferred_body_part` | string | `plain` | `plain`, `html` |
| `mail_handler_api_enabled` 🔒 | bool | `0` | Bật endpoint nhận email |
| `mail_handler_api_key` 🔒 | string | null | Khóa của endpoint đó |

### Repositories

| Setting | Kiểu | Mặc định | Ý nghĩa và giá trị hợp lệ |
|---|---|---|---|
| `enabled_scm` 🔒 | list | `Subversion, Mercurial, Cvs, Bazaar, Git` | Loại repository được dùng; `Filesystem` có hỗ trợ nhưng mặc định tắt |
| `autofetch_changesets` | bool | `1` | Tự lấy commit mới khi mở trang repository |
| `sys_api_enabled` 🔒 | bool | `0` | Bật endpoint quản lý repository |
| `sys_api_key` 🔒 | string | rỗng | Khóa của endpoint đó |
| `repository_log_display_limit` | int | `100` | Số revision tối đa ở lịch sử một file |
| `commit_logs_formatting` | bool | `1` | Định dạng wiki trong nội dung commit |
| `commit_logs_encoding` | string | `UTF-8` | Bảng mã của nội dung commit |
| `commit_ref_keywords` | string | `refs,references,IssueID` | Từ khóa tham chiếu issue; `*` nghĩa là không cần từ khóa |
| `commit_cross_project_ref` | bool | `0` | Cho tham chiếu issue ở mọi dự án |
| `commit_update_keywords` | list | `[]` | Luật đổi trạng thái/% hoàn thành theo từ khóa |
| `commit_logtime_enabled` | bool | `0` | Ghi thời gian từ nội dung commit |
| `commit_logtime_activity_id` | int | `0` | Activity dùng khi ghi; `0` là mặc định |

## 5. Cấu hình tĩnh

Đọc một lần khi khởi động từ file `configuration.yml` trong thư mục `config`, phần `default` rồi ghi đè theo môi trường (`lib/redmine/configuration.rb:25`).

| Khóa | Mặc định | Ý nghĩa |
|---|---|---|
| `email_delivery` | null | Cách gửi email (SMTP, sendmail). Không khai báo thì **không gửi** email |
| `attachments_storage_path` | thư mục `files` | Nơi lưu file |
| `autologin_cookie_name`, `autologin_cookie_path`, `autologin_cookie_secure` | `autologin`, gốc ứng dụng, theo giao thức | Cookie ghi nhớ đăng nhập |
| `scm_<tên>_command` | lệnh chuẩn trên PATH | Đường dẫn lệnh `svn`, `hg`, `git`, `cvs`, `bzr` |
| `scm_<tên>_path_regexp` | rỗng | Regex mà đường dẫn repository phải khớp **toàn bộ**; `%project%` được thay bằng identifier của dự án. **Để rỗng thì loại SCM đó không dùng được** (`app/models/repository.rb:435`), nên cài mới hoàn toàn chưa thêm được repository nào. Regex sai làm ứng dụng không khởi động |
| `scm_<tên>_path_info` | rỗng | Dòng gợi ý hiện ở form repository |
| `scm_stderr_log_file` | theo log ứng dụng | Nơi ghi lỗi của lệnh SCM |
| `database_cipher_key` | null | Khóa mã hóa mật khẩu SCM, LDAP và khóa TOTP trong DB |
| `sudo_mode` | `true` | Bật yêu cầu nhập lại mật khẩu cho thao tác nhạy cảm |
| `sudo_mode_timeout` | `15` | Số phút một lần xác nhận mật khẩu còn hiệu lực |
| `webhook_blocklist` | rỗng | Danh sách host, IP hoặc dải IP không được làm đích webhook, xem [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| `secret_token` | null | Khóa bí mật ký cookie phiên |
| `imagemagick_convert_command`, `gs_command`, `pandoc_command` | `convert`, `gs`, `pandoc` | Đường dẫn công cụ tạo ảnh thu nhỏ và xem trước tài liệu |
| `minimagick_font_path` (tên cũ `rmagick_font_path`) | null | Font dùng khi xuất Gantt ra PNG |
| `avatar_server_url` | `https://www.gravatar.com` | Máy chủ Gravatar |
| `max_concurrent_ajax_uploads` | `2` | Số file tải lên song song |
| `max_attachments_at_once` | `50` | Số file tối đa mỗi lần chọn |
| `common_mark_enable_hardbreaks` | `true` | Xuống dòng trong Markdown thành ngắt dòng |
| `thumbnails_generation_timeout` | `10` | Giây |
| `markdownized_preview_generation_timeout` | `10` | Giây |
| `markdownized_preview_max_source_size` | 10 MB | Cỡ file nguồn tối đa để xem trước dạng Markdown |
| `markdownized_preview_max_output_size` | 100 KB | Cỡ kết quả xem trước tối đa |

**Mã hóa trong DB** (`lib/redmine/ciphering.rb:27`): AES-256-CBC, khóa là 32 ký tự hex đầu của SHA-256(`database_cipher_key`), IV ngẫu nhiên. Giá trị lưu dạng `aes-256-cbc:<base64 bản mã>--<base64 IV>`. Không có tiền tố thì hiểu là chưa mã hóa. Áp dụng cho `repositories.password`, `auth_sources.account_password`, `users.twofa_totp_key`.

## 6. Tác vụ

### 6.1. Định kỳ, do cron bên ngoài gọi

| Tác vụ | Việc làm | Nguồn |
|---|---|---|
| `redmine:attachments:prune` | Xóa file đã tải lên nhưng không gắn vào đâu sau 1 ngày | `lib/tasks/redmine.rake` |
| `redmine:tokens:prune` | Xóa token hết hạn | `lib/tasks/redmine.rake` |
| `redmine:users:prune` | Xóa tài khoản đăng ký chưa kích hoạt sau `DAYS` ngày (mặc định 30; giá trị ≤ 0 báo lỗi) | `lib/tasks/redmine.rake` |
| `redmine:watchers:prune` | Gỡ người theo dõi khỏi những gì họ không còn xem được | `lib/tasks/redmine.rake` |
| `redmine:fetch_changesets` | Lấy commit mới của mọi repository | `lib/tasks/redmine.rake` |
| `redmine:send_reminders` | Gửi email nhắc issue sắp đến hạn | `lib/tasks/reminder.rake` |
| `redmine:email:receive_imap`, `receive_pop3`, `read` | Nhận email | `lib/tasks/email.rake` |

### 6.2. Quản trị, chạy tay

| Tác vụ | Việc làm |
|---|---|
| `redmine:load_default_data` | Nạp cấu hình mặc định |
| `db:encrypt`, `db:decrypt` | Mã hóa hoặc giải mã toàn bộ các cột ở mục 5, tất cả hoặc không gì cả |
| `redmine:attachments:update_digests` | Tính lại mã băm SHA-256 của file |
| `redmine:attachments:move_to_subdirectories` | Chuyển file cũ vào thư mục con theo ngày |
| `redmine:plugins:migrate` | Chạy migration của plugin |
| `redmine:email:test[login]` | Gửi email thử |

### 6.3. Bất đồng bộ trong ứng dụng

| Tác vụ | Kích hoạt khi | Chi tiết |
|---|---|---|
| Gửi email | Mọi thông báo | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| Xóa một hoặc nhiều dự án | Người dùng xóa dự án | [03-projects.md](03-projects.md) |
| Gọi webhook | Issue, version, wiki, news, time entry... thay đổi | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |

Yêu cầu chung: tác vụ xếp hàng **không được làm đổi** người dùng hiện tại của request đang chạy (`lib/redmine/job_wrapper.rb`). Tác vụ phải tự nạp lại người dùng theo ID và kiểm tra lại quyền lúc chạy, vì quyền có thể đã đổi.

## 7. Cơ chế mở rộng

Hệ thống cũ cho phép plugin can thiệp. Có thể bỏ ở phiên bản mới nếu không cần plugin; nếu giữ thì đây là hợp đồng tối thiểu.

| Khả năng | Mô tả | Nguồn |
|---|---|---|
| Khai báo | `id`, tên, tác giả, phiên bản, yêu cầu phiên bản hệ thống hoặc plugin khác (không thỏa thì không khởi động) | `lib/redmine/plugin.rb` |
| Setting riêng | Tự tạo setting `plugin_<id>` dạng map, có màn hình cấu hình riêng | `app/models/setting.rb:343` |
| Permission và module | Thêm permission, project module mới | `lib/redmine/plugin.rb` |
| Menu | Thêm hoặc bỏ mục ở `top_menu`, `account_menu`, `application_menu`, `admin_menu`, `project_menu` | `lib/redmine/menu_manager.rb` |
| Nguồn hoạt động, tìm kiếm, định dạng văn bản, loại đối tượng đính kèm | Đăng ký thêm | `lib/redmine/plugin.rb` |
| Hook | Đăng ký hàm được gọi tại điểm định sẵn; hook giao diện trả về HTML để nối vào trang | `lib/redmine/hook.rb` |

Hook thuộc nghiệp vụ (không tính hơn 60 hook `view_*` chỉ chèn giao diện):

| Hook | Thời điểm |
|---|---|
| `controller_account_success_authentication_after` | Sau khi đăng nhập thành công |
| `controller_issues_new_before_save`, `controller_issues_new_after_save` | Tạo issue |
| `controller_issues_edit_before_save`, `controller_issues_edit_after_save` | Sửa issue |
| `controller_issues_bulk_edit_before_save`, `controller_issues_bulk_edit_after_save` | Sửa hàng loạt, từng issue |
| `controller_journals_edit_post` | Sửa ghi chú |
| `controller_messages_new_after_save`, `controller_messages_reply_after_save` | Diễn đàn |
| `controller_timelog_edit_before_save` | Tạo và sửa time entry |
| `controller_wiki_edit_after_save` | Lưu wiki |
| `controller_custom_fields_new_after_save`, `controller_custom_fields_edit_after_save` | Custom field |
| `model_project_copy_before_save` | Sao chép dự án |
| `model_changeset_scan_commit_for_issue_ids_pre_issue_update` | Commit sắp cập nhật issue |

## 8. Luồng lưu setting

```mermaid
flowchart TD
    A["Admin gửi form"] --> B{"Sudo mode còn hiệu lực?"}
    B -- Không --> C["Yêu cầu nhập lại mật khẩu"] --> B
    B -- Có --> D["Kiểm tra regex, mail_from, due date offset, favicon"]
    D --> E{"Có lỗi?"}
    E -- Có --> F["Không lưu gì, hiện lại form kèm lỗi"]
    E -- Không --> G["Lần lượt từng setting đã khai báo"]
    G --> H["Chuẩn hóa: bỏ phần tử rỗng, chuyển đổi riêng theo setting"]
    H --> I["Lưu và xóa đệm của setting đó"]
    I --> J{"Còn setting?"}
    J -- Có --> G
    J -- Không --> K{"Có setting 🔒 đổi giá trị?"}
    K -- Có --> L["Gửi một email cảnh báo bảo mật"]
    K -- Không --> M["Xong"]
    L --> M
```

## 9. Kịch bản nghiệm thu

1. **Lưu tất cả hoặc không gì cả.** Given form có `app_title` mới và `mail_from = "abc"`, When lưu, Then báo lỗi `mail_from` và `app_title` không đổi.
2. **Cảnh báo bảo mật.** Given `login_required = 0`, When đổi thành `1`, Then đúng một email được gửi; When lưu lại cùng giá trị, Then không gửi.
3. **Tắt 2FA toàn hệ thống.** Given `twofa = 1` và 3 người đã bật 2FA, When đổi thành `0`, Then cả 3 mất ghép nối và mã dự phòng.
4. **Cỡ trang.** Given `per_page_options = "50, 0, abc, 10"`, Then các lựa chọn là `10, 50`, mặc định `10`.
5. **Favicon giả đuôi.** Given file HTML đổi tên thành `icon.png`, When tải lên, Then bị từ chối.
6. **Nhiều tiến trình.** Given hai tiến trình đã đệm `app_title`, When tiến trình A đổi giá trị, Then request kế tiếp ở tiến trình B thấy giá trị mới.
