# 12. REST API

> Quy ước chung: [CONVENTIONS.md](CONVENTIONS.md). Mã rule của tài liệu này: `BR-API-xxx`.

## 1. Mục đích và phạm vi

REST API cho phép ứng dụng bên ngoài đọc và ghi dữ liệu bằng JSON hoặc XML. Mỗi endpoint API là một biến thể của trang web cùng đường dẫn: **cùng permission, cùng validation, cùng tác động phụ** (journal, email, webhook). Tài liệu này là hợp đồng đầy đủ của API: xác thực, định dạng, danh sách endpoint, tham số, trường trả về, mã lỗi.

Quy tắc nghiệp vụ của từng đối tượng (ví dụ workflow khi đổi status) nằm ở tài liệu module, không lặp lại ở đây.

| Chủ đề | Xem |
|---|---|
| Luồng nhận diện người gọi, API key, OAuth2, đổi user | [02-accounts.md](02-accounts.md), mục 4.9 và 4.10 (BR-ACC-170..203) |
| Permission và cách từ chối (401, 403, 404) | [01-authorization.md](01-authorization.md) (BR-AUTH-010, 011, 090..097) |
| Cú pháp filter, sort | [06-queries-import-export.md](06-queries-import-export.md) |
| Web service `sys`, không thuộc REST API | [11-repositories.md](11-repositories.md) |
| Nhận email qua HTTP (`/mail_handler`), webhook gửi ra | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |

Các mẫu JSON trong tài liệu được lấy từ ứng dụng đang chạy, đã đổi host thành `redmine.example.net` và rút gọn mảng dài.

## 2. Khái niệm và quy ước dữ liệu

### 2.1 Định dạng request

- Định dạng xác định bằng đuôi đường dẫn: `/issues.json`, `/issues.xml`. Trong các bảng dưới đây đuôi được lược bỏ.
- Body: JSON với `Content-Type: application/json`, XML với `Content-Type: application/xml`, hoặc tham số form. Đối tượng được bọc trong tên số ít: `{"issue": {...}}` hoặc `<issue>...</issue>`.
- Trong XML, mảng phải khai báo `type="array"`: `<uploads type="array"><upload><token>…</token></upload></uploads>`.

### 2.2 Định dạng response

| Loại dữ liệu | JSON | XML |
|---|---|---|
| Đối tượng gốc | `{"issue": {…}}` | `<issue>…</issue>` |
| Danh sách | `{"issues": […], "total_count": 3, "offset": 0, "limit": 25}` | `<issues total_count="3" offset="0" limit="25" type="array">…</issues>` |
| Tham chiếu | `"project": {"id": 1, "name": "Demo"}` | `<project id="1" name="Demo"/>` |
| Thời điểm | chuỗi ISO 8601 UTC, độ chính xác giây: `"2026-12-30T12:04:05Z"` | như JSON |
| Ngày | `"2026-12-31"` | như JSON |
| Số thập phân | số: `5.5` | `5.5` |
| Boolean | `true`, `false` | `true`, `false` |
| `null` | khóa vẫn có, giá trị `null` | phần tử rỗng `<start_date/>` |
| Chuỗi rỗng | `""` | `<notes></notes>` |
| Mảng rỗng | `[]` | `<children type="array"></children>` |

Quy ước quan trọng khi cài đặt lại:

- **Trường đơn giản** không có giá trị vẫn xuất hiện với `null`. **Tham chiếu** không có giá trị (`assigned_to`, `category`, `fixed_version`, `parent`…) thì **không xuất hiện**.
- Trong JSON, phần tử mảng không mang tên. Trong XML, phần tử mang tên số ít.
- XML đưa một số trường vào thuộc tính thay vì phần tử con (ví dụ `<journal id="1">`, `<relation id="1" issue_id="1" …/>` bên trong issue). JSON phẳng hóa cả hai thành khóa.

## 4. Quy tắc chung

(Mục 3 "Vòng đời" không áp dụng: API không có trạng thái riêng. Vòng đời file tải lên xem mục 6.2.)

### 4.1 Bật API và xác thực

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-001 | API chỉ nhận diện người gọi khi `setting.rest_api_enabled` bật (mặc định tắt) và action hỗ trợ API | `app/controllers/application_controller.rb:150`, `config/settings.yml:342` |
| BR-API-002 | API tắt: thông tin xác thực bị **bỏ qua**, request được xử lý như Anonymous. Nếu tài nguyên công khai thì vẫn trả 200; nếu cần đăng nhập thì trả 403 | `app/controllers/application_controller.rb:150,312-321`; test `test/integration/api_test/disabled_rest_api_test.rb`; chạy thử |
| BR-API-003 | Thứ tự nhận diện: (1) API key ở tham số `key`; (2) header `X-Redmine-API-Key`; (3) OAuth2 access token; (4) HTTP Basic với login và mật khẩu; (5) HTTP Basic với API key làm username. Có gửi API key mà sai thì dừng, không thử cách khác | `app/controllers/application_controller.rb:132-178,793-799` |
| BR-API-004 | HTTP Basic bằng mật khẩu bị từ chối 401 nếu user bật 2FA; 403 nếu user phải đổi mật khẩu | `app/controllers/application_controller.rb:167-177` |
| BR-API-005 | Admin gửi `X-Redmine-Switch-User: <login>` để thực hiện dưới tên người khác. Login không tồn tại hoặc không active: 412. Người gọi không phải admin: header bị bỏ qua | `app/controllers/application_controller.rb:179-188`; chạy thử |
| BR-API-006 | Request `.json`, `.xml` không dùng phiên và cookie của trình duyệt, không cần CSRF token, không bị yêu cầu xác nhận mật khẩu lại (sudo mode) | `app/controllers/application_controller.rb:43-47,76-88`, `lib/redmine/sudo_mode.rb:158` |
| BR-API-007 | Endpoint cần đăng nhập, gọi không xác thực: 401. Kèm header `WWW-Authenticate: Basic realm="Redmine API"` trừ khi đã gửi API key (sai) | `app/controllers/application_controller.rb:312-321`; chạy thử |
| BR-API-008 | Đã đăng nhập nhưng không đủ quyền: 403. Module của dự án bị tắt hoặc dự án đã archive: 403 | `app/controllers/application_controller.rb:341-361` |
| BR-API-009 | Gọi `.json` tới action không hỗ trợ API: 403 nếu cần đăng nhập; nếu không thì 406 do không có bản hiển thị | `app/controllers/application_controller.rb:319-321,650-654` |

### 4.2 Phân trang, include và meta

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-020 | `limit`: mặc định 25; nhỏ hơn 1 thì 25; lớn hơn 100 thì 100 | `app/controllers/application_controller.rb:735-740` |
| BR-API-021 | `offset`: mặc định 0; số âm thành 0. `page` chỉ dùng khi không có `offset`: `offset = (page - 1) × limit` | `app/controllers/application_controller.rb:729-745` |
| BR-API-022 | Offset vượt tổng số: 200 với mảng rỗng, `total_count` vẫn đúng | Chạy thử |
| BR-API-023 | Danh sách có phân trang trả `total_count`, `offset`, `limit`. Danh sách không phân trang chỉ có `total_count` hoặc không có meta: xem từng endpoint | `app/views/**/index.api.rsb` |
| BR-API-024 | Tham số `nometa` có giá trị, hoặc header `X-Redmine-Nometa`: bỏ toàn bộ meta, kể cả trong XML | `app/helpers/application_helper.rb:1915-1923` |
| BR-API-025 | `include`: danh sách ngăn cách bằng dấu phẩy, hoặc mảng `include[]`. Giá trị lạ bị bỏ qua | `app/helpers/application_helper.rb:1905-1912` |

### 4.3 Kết quả và lỗi

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-030 | Đọc thành công: 200. Tạo thành công: 201, body là đối tượng vừa tạo (định dạng như `show`), header `Location`. Sửa, xóa thành công: 204, không có body. Ngoại lệ ghi rõ ở từng endpoint | `app/controllers/application_controller.rb:826-833` |
| BR-API-031 | Lỗi validation: 422, body `{"errors": ["Subject cannot be blank", …]}`; XML `<errors type="array"><error>…</error></errors>`. Mỗi phần tử là câu đầy đủ theo ngôn ngữ của người gọi, **không** kèm tên trường máy đọc được | `app/controllers/application_controller.rb:837-845`, `app/views/common/error_messages.api.rsb` |
| BR-API-032 | Lỗi 401, 403, 404, 406, 409, 412 và 500 do ứng dụng chủ động trả: **body rỗng** | `app/controllers/application_controller.rb:634-647` |
| BR-API-033 | Bản ghi không tồn tại: 404. Bản ghi tồn tại nhưng không thấy được: 403 (đã đăng nhập) hoặc 401. Ngoại lệ: user không thấy được trả 404; group, journal, query không thấy được trả 404 | [01-authorization.md](01-authorization.md) BR-AUTH-094; `app/controllers/users_controller.rb:90-94`, `groups_controller.rb:168-172`, `journals_controller.rb:102-107` |
| BR-API-034 | Body JSON sai cú pháp: 400 | Chạy thử |
| BR-API-035 | Gọi đường dẫn không có đuôi `.json`/`.xml` nhưng `Accept` là JSON/XML: 406, văn bản "We couldn't handle your request, sorry. If you were trying to access the API, make sure to append .json or .xml to your request URL." | test `test/integration/api_test/api_test.rb`; chạy thử |
| BR-API-036 | Thuộc tính không có trong danh sách được phép, hoặc người gọi không có quyền sửa, bị **bỏ qua im lặng**, không báo lỗi. Ví dụ `status_id` không được workflow cho phép: 204 nhưng status không đổi | `lib/redmine/safe_attributes.rb`, `app/models/issue.rb:636-641`; chạy thử |
| BR-API-037 | **[QUIRK]** Thiếu đối tượng gốc trong body gây lỗi 500 ở: `POST /users`, `PUT /users/:id`, `POST /projects/:id/memberships`, `POST /issues/:id/relations`, `PUT /journals/:id`. Bản mới nên trả 422. Các endpoint khác coi như không có thuộc tính nào: tạo thì 422, sửa thì 204 | Chạy thử; `app/controllers/journals_controller.rb:88-89` |

Bảng tra cứu nhanh:

| Status | Ý nghĩa |
|---|---|
| 200 | Đọc thành công |
| 201 | Đã tạo |
| 204 | Đã sửa, xóa, hoặc thực hiện xong |
| 302 | `wiki` show: trang đã đổi tên (BR-API-216) |
| 304 | Tải file: nội dung không đổi so với `ETag` |
| 400 | Body sai cú pháp |
| 401 | Chưa xác thực hoặc thông tin xác thực sai |
| 403 | Không đủ quyền, API bị tắt, module tắt, dự án archive |
| 404 | Không tồn tại |
| 406 | Thiếu đuôi định dạng; upload sai `Content-Type`; tham số `todo` không xử lý được |
| 409 | Wiki: xung đột phiên bản |
| 412 | `X-Redmine-Switch-User` không hợp lệ |
| 422 | Dữ liệu không hợp lệ |

### 4.4 JSONP

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-040 | Khi `setting.jsonp_enabled` bật (mặc định tắt) và có tham số `callback` hoặc `jsonp`: body là `<tên>(<json>)`, `Content-Type: application/javascript`. Tên hàm chỉ giữ `a-z A-Z 0-9 _ .`; rỗng sau khi lọc thì trả JSON thường | `lib/redmine/views/builders/json.rb:26-46`; test `jsonp_test.rb` |
| BR-API-041 | JSONP tắt: tham số bị bỏ qua, trả JSON thường. Phản hồi lỗi không được bọc | như trên; chạy thử |

### 4.5 Custom field

Áp dụng cho issue, project, user, group, version, document, time entry, enumeration.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-045 | Khóa `custom_fields` chỉ có khi đối tượng có ít nhất một custom field mà người gọi được xem | `app/helpers/custom_fields_helper.rb:209-227` |
| BR-API-046 | Mỗi phần tử: `id`, `name`, `value`. Field nhiều giá trị thêm `"multiple": true` và `value` là mảng, bỏ phần tử rỗng | như trên |
| BR-API-047 | `value` luôn là chuỗi theo định dạng lưu trữ: `"1"`/`"0"` cho bool, `"2026-12-31"` cho ngày, id dạng chuỗi cho user, version, enumeration, attachment. Không có giá trị: `null` hoặc `""` | như trên; xem [05-custom-fields.md](05-custom-fields.md) |
| BR-API-048 | Ghi bằng một trong hai dạng: `"custom_fields": [{"id": 1, "value": "High"}]` hoặc `"custom_field_values": {"1": "High"}`. Phần tử thiếu `id` hoặc `value` bị bỏ qua | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:57-80` |
| BR-API-049 | Giá trị chấp nhận cả số và chuỗi. Tạo mới mà không gửi field: dùng giá trị mặc định. Gửi rỗng: lưu rỗng, không dùng mặc định | test `custom_fields_attribute_test.rb`, `issues_test.rb:826-907` |

```json
"custom_fields": [
  {"id": 1, "name": "Severity", "value": "High"},
  {"id": 2, "name": "OS", "multiple": true, "value": ["Linux", "Windows"]}
]
```

### 4.6 Bộ lọc, sắp xếp của các danh sách dựa trên query

Áp dụng cho `GET /issues`, `/projects`, `/time_entries`, `/users`.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-055 | Dạng ngắn: `<field>=<toán tử><giá trị>`, nhiều giá trị ngăn bằng dấu gạch đứng. Ví dụ `status_id=*`, `created_on=>=2026-12-01`, `cf_1=High`, `subject=~abc`. Không có toán tử thì là `=`. Field không có trong danh sách filter bị bỏ qua | `app/models/query.rb:450-458,779-789` |
| BR-API-056 | Dạng đầy đủ: `f[]=<field>`, `op[<field>]=<toán tử>`, `v[<field>][]=<giá trị>`. Có `f` thì bỏ qua mọi filter dạng ngắn | `app/models/query.rb:451-453` |
| BR-API-057 | `sort=<cột>[:desc][,<cột>…]`. Cột lạ bị bỏ qua | `app/helpers/queries_helper.rb:398-404`; chạy thử |
| BR-API-058 | `query_id=<id>`: dùng query đã lưu; query không thấy được: 403; không tồn tại: 404 | `app/helpers/queries_helper.rb:359-366` |
| BR-API-059 | Không gửi filter nào thì áp dụng filter mặc định: issue đang mở; project active (`status=1`); user active; time entry không lọc. Gửi bất kỳ filter ngắn nào sẽ **không** xóa filter mặc định của field khác: `GET /issues?tracker_id=1` vẫn chỉ trả issue mở, muốn lấy tất cả phải thêm `status_id=*`. Ngược lại, dạng `f[]` thay **toàn bộ** filter mặc định, nên `f[]=tracker_id…` trả cả issue đã đóng (chạy thử) | `app/models/issue_query.rb:104-107`, `project_query.rb:61-64`, `user_query.rb:46-49`, `time_entry_query.rb:43-46`, `query.rb:450-458` |
| BR-API-060 | "Query mặc định" mà quản trị viên, dự án hoặc user cấu hình **không** áp dụng cho API | `app/controllers/issues_controller.rb:512-514`, `projects_controller.rb:345-347` |
| BR-API-061 | Giá trị filter không hợp lệ: 422, ví dụ `{"errors": ["Created is invalid"]}` (issue, user) | `app/controllers/issues_controller.rb:95`, `users_controller.rb:85`; chạy thử |

Danh sách field và toán tử của từng loại: [06-queries-import-export.md](06-queries-import-export.md).

## 5. Danh mục endpoint

Cách đọc bảng: cột **Quyền** là permission trong dự án liên quan; "admin" là quản trị viên hệ thống; "đăng nhập" là chỉ cần xác thực; "không" là gọi được cả khi chưa xác thực (trừ khi `setting.login_required` bật). Khi không ghi khác, status theo BR-API-030 và lỗi theo mục 4.3. `:project_id` nhận cả id lẫn identifier. `PUT` và `PATCH` tương đương ở mọi endpoint sửa, trừ `/my/account` chỉ nhận `PUT`.

### 5.1 Issues

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-100 | `GET /issues`, `GET /projects/:project_id/issues` | `view_issues` | Filter (4.6), phân trang, `include`: `attachments`, `relations`. Filter không hợp lệ: 422 | `app/controllers/issues_controller.rb:45-99` |
| BR-API-101 | `GET /issues/:id` | `view_issues` và thấy được issue | `include`: `children`, `attachments`, `relations`, `changesets`, `journals`, `watchers`, `allowed_statuses`, `reactions` | `app/controllers/issues_controller.rb:102-150` |
| BR-API-102 | `POST /issues`, `POST /projects/:project_id/issues` | `add_issues` | Body `issue`; xem bảng thuộc tính. 201 | `app/controllers/issues_controller.rb:163-199` |
| BR-API-103 | `PUT /issues/:id` | `edit_issues`, hoặc `edit_own_issues` với issue của mình, hoặc `add_issue_notes` nếu chỉ thêm ghi chú | Body `issue`, thêm `notes`, `private_notes`. 204 | `app/controllers/issues_controller.rb:210-255` |
| BR-API-104 | `DELETE /issues/:id` | `delete_issues` | `todo`, `reassign_to_id`: xem BR-API-111 | `app/controllers/issues_controller.rb:444-493` |
| BR-API-105 | `POST /issues/:id/watchers` | `add_issue_watchers` | `user_id`, hoặc `watcher[user_ids][]` (`user_ids` ở cấp ngoài cùng bị bỏ qua). 204 | `app/controllers/watchers_controller.rb:45-72`, `config/routes.rb:149` |
| BR-API-106 | `DELETE /issues/:id/watchers/:user_id` | `delete_issue_watchers` | User không tồn tại: 404. 204 | `app/controllers/watchers_controller.rb:84-102` |

Thuộc tính ghi được (`app/models/issue.rb:512-553`; điều kiện quyền chi tiết ở [04-issues.md](04-issues.md)):

| Thuộc tính | Kiểu | Điều kiện |
|---|---|---|
| `project_id` | id hoặc identifier | Bắt buộc khi tạo ngoài đường dẫn dự án |
| `tracker_id` | id | Bỏ trống khi tạo: tracker đầu tiên được phép trong dự án. Không hợp lệ: 422 "Tracker is not included in the list" |
| `status_id` | id | Phải được workflow cho phép, nếu không thì bị bỏ qua im lặng |
| `priority_id`, `category_id`, `fixed_version_id` | id | |
| `assigned_to_id` | id của user hoặc group, `"me"`, `""` hoặc `null` để bỏ gán | |
| `subject`, `description` | chuỗi | |
| `start_date`, `due_date` | `YYYY-MM-DD` | |
| `done_ratio` | 0..100 | |
| `estimated_hours` | số, hoặc chuỗi thời gian như `"5h30"`, `"5:30"` | |
| `custom_fields`, `custom_field_values` | mục 4.5 | |
| `parent_issue_id` | id | `manage_subtasks` |
| `is_private` | bool | `set_issues_private` hoặc `set_own_issues_private` |
| `watcher_user_ids` | mảng id | Chỉ khi tạo, `add_issue_watchers` |
| `uploads` | mảng `{token, filename, description}` | Mục 5.14 |
| `notes` | chuỗi | Chỉ có tác dụng khi sửa; quyền thêm ghi chú |
| `private_notes` | bool | Chỉ khi sửa, `set_notes_private` |
| `lock_version` | số | Chỉ khi sửa; xem BR-API-109 |
| `deleted_attachment_ids` | mảng id | Chỉ khi sửa, quyền xóa file |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-107 | Tạo với `project_id` không tồn tại, hoặc thiếu: 422 với "Project cannot be blank", "Tracker cannot be blank", "Status cannot be blank" | Chạy thử; test `issues_test.rb:964` |
| BR-API-108 | Dự án có tracker nhưng người gọi không được dùng tracker nào: 403. Dự án không có tracker hoặc không có status mặc định: 500, body rỗng | `app/controllers/issues_controller.rb:651-671` |
| BR-API-109 | Gửi `lock_version` khác giá trị hiện tại: không lưu, trả 422 với `{"errors": []}`. **[QUIRK]** Danh sách lỗi rỗng, và `lock_version` không xuất hiện trong response nên client khó dùng. Không gửi `lock_version` thì lần ghi sau thắng | `app/controllers/issues_controller.rb:229-252`; chạy thử |
| BR-API-110 | Sửa thành công nhưng không có gì thay đổi vẫn trả 204, không tạo journal | Chạy thử |
| BR-API-111 | Xóa issue có time entry (tính cả issue con). Không gửi `todo`: xóa luôn time entry. `todo=destroy`: như trên. `todo=nullify`: giữ time entry, bỏ liên kết issue. `todo=reassign` với `reassign_to_id`: chuyển sang issue khác trong cùng dự án | `app/controllers/issues_controller.rb:444-481`; chạy thử |
| BR-API-112 | **[QUIRK]** Khi `todo` không thực hiện được (`nullify` nhưng `issue_id` là trường bắt buộc của time entry; `reassign` tới issue không tồn tại, khác dự án hoặc sắp bị xóa): không xóa gì và trả **406** thay vì 422 | Chạy thử |
| BR-API-113 | File đính kèm gửi khi sửa nhưng người gọi không được thêm file: bị bỏ qua im lặng, issue vẫn được sửa | `app/controllers/issues_controller.rb:213-222` |
| BR-API-114 | Thêm watcher: user không tồn tại, không active, không được xem issue, hoặc không gửi `user_id` đều bị bỏ qua và vẫn trả 204 | `app/controllers/watchers_controller.rb:45-60`; chạy thử |
| BR-API-115 | Sao chép issue: `POST /projects/:project_id/issues?copy_from=<id>`, kèm tùy chọn `link_copy`, `copy_attachments`, `copy_subtasks`. Cần thấy issue nguồn (404) và `copy_issues` ở dự án nguồn (403) | `app/controllers/issues_controller.rb:605-630`; test `issues_test.rb:776-796` |

Trường trả về của issue (`app/views/issues/index.api.rsb`, `show.api.rsb`), theo thứ tự:

| Trường | Kiểu | Điều kiện xuất hiện |
|---|---|---|
| `id` | số | luôn có |
| `project`, `tracker`, `priority`, `author` | `{id, name}` | có giá trị |
| `status` | `{id, name, is_closed}` | có giá trị |
| `assigned_to`, `category`, `fixed_version` | `{id, name}` | có giá trị |
| `parent` | `{id}` | là issue con |
| `subject`, `description` | chuỗi | luôn có |
| `start_date`, `due_date` | ngày | luôn có, có thể `null` |
| `done_ratio` | số | luôn có |
| `is_private` | bool | luôn có |
| `estimated_hours`, `total_estimated_hours` | số thập phân | luôn có, có thể `null`; tổng gồm cả issue con |
| `spent_hours`, `total_spent_hours` | số thập phân, `0.0` nếu không có | người gọi có `view_time_entries`; chỉ tính time entry người gọi thấy được |
| `custom_fields` | mục 4.5 | có field xem được |
| `created_on`, `updated_on`, `closed_on` | thời điểm | luôn có; `closed_on` có thể `null` |
| `reactions` | `[{user: {id, name}}]` | show, `include=reactions`, và tính năng reaction bật cho đối tượng; chỉ gồm user thấy được |
| `children` | `[{id, tracker, subject, children?}]` đệ quy | show, `include=children`, issue có con; chỉ gồm issue thấy được |
| `attachments` | mục 5.14 | `include=attachments` |
| `relations` | `[{id, issue_id, issue_to_id, relation_type, delay}]` | `include=relations`; chỉ gồm issue thấy được. Ở show, không có quan hệ thì khóa **không xuất hiện**; ở index là `[]` |
| `changesets` | `[{revision, user?, comments, committed_on}]` | show, `include=changesets`; lọc theo `view_changesets` |
| `journals` | xem dưới | show, `include=journals` |
| `watchers` | `[{id, name}]` | show, `include=watchers` và `view_issue_watchers` |
| `allowed_statuses` | `[{id, name, is_closed}]` | show, `include=allowed_statuses`; các status người gọi chuyển được |

Journal: `id`, `user {id, name}`, `notes`, `created_on`, `updated_on`, `updated_by {id, name}` (nếu đã sửa), `private_notes`, `reactions` (nếu có `include=reactions`), `details[] {property, name, old_value, new_value}`. `property` là `attr`, `cf`, `attachment` hoặc `relation`; `name` là tên cột, id custom field, id attachment hoặc kiểu quan hệ. Ghi chú riêng tư và chi tiết của custom field ẩn bị lọc theo người gọi.

**[QUIRK]** Thứ tự `journals`, `changesets` và comment của news đảo ngược nếu người gọi đặt preference "mới nhất trước" (`app/controllers/issues_controller.rb:110-112,142-145`, `app/controllers/news_controller.rb:70-73`).

```json
{
  "issue": {
    "id": 1,
    "project": {"id": 1, "name": "Demo"},
    "tracker": {"id": 1, "name": "Bug"},
    "status": {"id": 2, "name": "In Progress", "is_closed": false},
    "priority": {"id": 2, "name": "Normal"},
    "author": {"id": 1, "name": "Redmine Admin"},
    "assigned_to": {"id": 5, "name": "John Smith"},
    "category": {"id": 1, "name": "Backend"},
    "fixed_version": {"id": 1, "name": "1.0"},
    "subject": "First",
    "description": "Desc",
    "start_date": null,
    "due_date": null,
    "done_ratio": 0,
    "is_private": false,
    "estimated_hours": 5.5,
    "total_estimated_hours": 5.5,
    "spent_hours": 1.756,
    "total_spent_hours": 1.756,
    "custom_fields": [
      {"id": 1, "name": "Severity", "value": "High"},
      {"id": 2, "name": "OS", "multiple": true, "value": ["Linux", "Windows"]}
    ],
    "created_on": "2026-12-30T12:04:05Z",
    "updated_on": "2026-12-30T12:04:06Z",
    "closed_on": null,
    "reactions": [],
    "children": [
      {"id": 2, "tracker": {"id": 1, "name": "Bug"}, "subject": "Child"}
    ],
    "attachments": [
      {
        "id": 1,
        "filename": "renamed.txt",
        "filesize": 12,
        "content_type": "text/plain",
        "description": "log",
        "content_url": "https://redmine.example.net/attachments/download/1/renamed.txt",
        "author": {"id": 1, "name": "Redmine Admin"},
        "created_on": "2026-12-30T12:04:05Z"
      }
    ],
    "relations": [
      {"id": 1, "issue_id": 1, "issue_to_id": 3, "relation_type": "precedes", "delay": 2}
    ],
    "changesets": [],
    "journals": [
      {
        "id": 1,
        "user": {"id": 1, "name": "Redmine Admin"},
        "notes": "started",
        "created_on": "2026-12-30T12:04:06Z",
        "updated_on": "2026-12-30T12:04:06Z",
        "private_notes": false,
        "reactions": [],
        "details": [
          {"property": "attr", "name": "status_id", "old_value": "1", "new_value": "2"}
        ]
      }
    ],
    "watchers": [{"id": 5, "name": "John Smith"}],
    "allowed_statuses": [{"id": 2, "name": "In Progress", "is_closed": false}]
  }
}
```

Cùng dữ liệu ở dạng XML (rút gọn), minh họa thuộc tính và mảng:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<issue>
  <id>1</id>
  <project id="1" name="Demo"/>
  <status id="2" name="In Progress" is_closed="false"/>
  <subject>First</subject>
  <start_date/>
  <custom_fields type="array">
    <custom_field id="1" name="Severity"><value>High</value></custom_field>
    <custom_field id="2" name="OS" multiple="true">
      <value type="array"><value>Linux</value><value>Windows</value></value>
    </custom_field>
  </custom_fields>
  <relations type="array">
    <relation id="1" issue_id="1" issue_to_id="3" relation_type="precedes" delay="2"/>
  </relations>
  <journals type="array">
    <journal id="1">
      <user id="1" name="Redmine Admin"/>
      <notes>started</notes>
      <details type="array">
        <detail property="attr" name="status_id"><old_value>1</old_value><new_value>2</new_value></detail>
      </details>
    </journal>
  </journals>
</issue>
```

### 5.2 Journals (ghi chú của issue)

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-120 | `PUT /journals/:id` | `edit_issue_notes`, hoặc `edit_own_issue_notes` với journal của mình | `journal[notes]`, `journal[private_notes]` (cần `set_notes_private`). Luôn trả 204, không kiểm tra kết quả lưu. Đặt `notes` rỗng cho journal không có chi tiết thay đổi thì journal bị xóa | `app/controllers/journals_controller.rb:86-99`, `app/models/journal.rb:77-83,150-152` |

Không có endpoint đọc riêng từng journal; đọc qua `GET /issues/:id?include=journals`.

### 5.3 Issue relations

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-125 | `GET /issues/:issue_id/relations` | `manage_issue_relations` **[QUIRK]** (không phải `view_issues`) | Không phân trang, không meta. Chỉ gồm quan hệ tới issue thấy được | `app/controllers/issue_relations_controller.rb:23,28-35`, `lib/redmine/preparation.rb:71` |
| BR-API-126 | `GET /relations/:id` | thấy được cả hai issue | | `app/controllers/issue_relations_controller.rb:37-44` |
| BR-API-127 | `POST /issues/:issue_id/relations` | `manage_issue_relations` | `relation[issue_to_id]` bắt buộc, `relation[relation_type]` (mặc định `relates`), `relation[delay]` (chỉ `precedes`, `follows`). 201 | `app/controllers/issue_relations_controller.rb:46-82` |
| BR-API-128 | `DELETE /relations/:id` | `manage_issue_relations` ở dự án của một trong hai issue | 204 | `app/controllers/issue_relations_controller.rb:84-98`, `app/models/issue_relation.rb:107-111` |

BR-API-129: `issue_to_id` nhận chuỗi nhiều id ngăn bằng dấu phẩy; mỗi id tạo một quan hệ. **[QUIRK]** Response chỉ phản ánh id **cuối cùng**: id trước lỗi mà id cuối thành công thì vẫn trả 201 (`app/controllers/issue_relations_controller.rb:51-80`).

Trường: `id`, `issue_id`, `issue_to_id`, `relation_type`, `delay` (có thể `null`). Quan hệ được lưu theo chiều chuẩn hóa nên `follows`, `blocked`, `duplicated`, `copied_from` có thể trả về dưới dạng ngược lại; xem [04-issues.md](04-issues.md).

```json
{"relation": {"id": 1, "issue_id": 1, "issue_to_id": 3, "relation_type": "precedes", "delay": 2}}
```

### 5.4 Watchers dùng chung

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-132 | `POST /watchers` | `add_<loại>_watchers` | `object_type` (`issue`, `wiki_page`, `message`; loại khác không có permission tương ứng nên chỉ admin dùng được), `object_id` (một hoặc nhiều), `user_id` hoặc `watcher[user_ids][]`. 204 | `app/controllers/watchers_controller.rb:45-72,256-294`, `config/routes.rb:143` |
| BR-API-133 | `DELETE /watchers` | `delete_<loại>_watchers` | `object_type`, `object_id`, `user_id`. 204 | `app/controllers/watchers_controller.rb:84-102`, `config/routes.rb:145` |

Loại đối tượng không hỗ trợ hoặc thiếu tham số: 403.

### 5.5 Projects

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-140 | `GET /projects` | không; chỉ dự án thấy được | Filter (4.6), phân trang, `include` như dưới | `app/controllers/projects_controller.rb:48-82` |
| BR-API-141 | `GET /projects/:id` | `view_project` | `include` như dưới | `app/controllers/projects_controller.rb:170-198` |
| BR-API-142 | `POST /projects` | `add_project`; dự án con: `add_subprojects` ở dự án cha | Body `project`. 201. Người tạo không phải admin được thêm làm thành viên | `app/controllers/projects_controller.rb:104-139` |
| BR-API-143 | `PUT /projects/:id` | `edit_project` | Body `project`. 204 | `app/controllers/projects_controller.rb:214-233` |
| BR-API-144 | `DELETE /projects/:id` | admin, hoặc `delete_project` với dự án không có con | 204 ngay, việc xóa chạy nền. Không cần tham số xác nhận | `app/controllers/projects_controller.rb:294-316`, `app/models/project.rb:792-798` |
| BR-API-145 | `PUT` hoặc `POST /projects/:id/archive` | admin | 204. Không archive được (có version đang được dự án khác dùng): 422 | `app/controllers/projects_controller.rb:32,235-252` |
| BR-API-146 | `PUT` hoặc `POST /projects/:id/unarchive` | admin | 204 | `app/controllers/projects_controller.rb:254-262` |
| BR-API-147 | `PUT` hoặc `POST /projects/:id/close`, `/reopen` | `close_project` | 204 | `app/controllers/projects_controller.rb:277-292` |

Thuộc tính ghi được (`app/models/project.rb:850-912`): `name`, `identifier` (chỉ khi tạo), `description`, `homepage`, `parent_id`, `tracker_ids`, `issue_custom_field_ids`, `default_version_id`, `default_issue_query_id`, `default_assigned_to_id`, `custom_fields`, `custom_field_values`; `is_public` (`select_project_publicity`); `enabled_module_names` (`select_project_modules`); `inherit_members` (`manage_members`, và dự án cha không có hoặc thấy được). Điều kiện chi tiết: [03-projects.md](03-projects.md).

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-148 | Danh sách mặc định chỉ có dự án active. Muốn có dự án đóng: `status=5`; cả hai: `status=1\|5` | `app/models/project_query.rb:61-64` |
| BR-API-149 | Dự án archive: `GET /projects/:id` trả 403 cho mọi người, kể cả admin. Dự án đang chờ xóa nền vẫn đọc được với `status` 10 | Chạy thử |

Trường (`app/views/projects/index.api.rsb`, `show.api.rsb`):

| Trường | Kiểu | Điều kiện |
|---|---|---|
| `id`, `name`, `identifier` | | luôn có |
| `description`, `homepage` | chuỗi | luôn có, có thể `null` hoặc `""` |
| `parent` | `{id, name}` | có dự án cha và người gọi thấy được |
| `status` | 1 active, 5 closed, 9 archived, 10 chờ xóa | luôn có |
| `is_public`, `inherit_members` | bool | luôn có |
| `default_version`, `default_assignee` | `{id, name}` | chỉ ở show/create, khi đã đặt |
| `custom_fields` | mục 4.5 | |
| `trackers` | `[{id, name}]` | `include=trackers` và `view_issues`; chỉ tracker người gọi thấy được |
| `issue_categories` | `[{id, name}]` | `include=issue_categories` và `view_issues` |
| `time_entry_activities` | `[{id, name}]` | `include=time_entry_activities` và `view_time_entries` |
| `enabled_modules` | `[{id, name}]` | `include=enabled_modules` |
| `issue_custom_fields` | `[{id, name}]` | `include=issue_custom_fields` và `view_issues` |
| `created_on`, `updated_on` | thời điểm | luôn có |

```json
{
  "project": {
    "id": 1,
    "name": "Demo",
    "identifier": "demo",
    "description": "Demo project",
    "homepage": "https://demo.example.net",
    "status": 1,
    "is_public": true,
    "inherit_members": false,
    "trackers": [{"id": 1, "name": "Bug"}, {"id": 2, "name": "Feature"}],
    "issue_categories": [{"id": 1, "name": "Backend"}],
    "time_entry_activities": [{"id": 8, "name": "Design"}],
    "enabled_modules": [{"id": 1, "name": "issue_tracking"}],
    "issue_custom_fields": [{"id": 1, "name": "Severity"}],
    "created_on": "2026-12-30T12:03:53Z",
    "updated_on": "2026-12-30T12:03:53Z"
  }
}
```

### 5.6 Memberships

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-155 | `GET /projects/:project_id/memberships` (hoặc `/members`) | `view_members` (quyền công khai) | Phân trang, xếp theo id. Gồm cả user bị khóa | `app/controllers/members_controller.rb:35-57`; test `memberships_test.rb:62` |
| BR-API-156 | `GET /memberships/:id` | như trên | | `app/controllers/members_controller.rb:59-64` |
| BR-API-157 | `POST /projects/:project_id/memberships` | `manage_members` | `membership[user_id]` hoặc `membership[user_ids][]` (user hoặc group), `membership[role_ids][]`. 201 | `app/controllers/members_controller.rb:70-98` |
| BR-API-158 | `PUT /memberships/:id` | `manage_members` | Chỉ `membership[role_ids][]`. 204 | `app/controllers/members_controller.rb:104-120` |
| BR-API-159 | `DELETE /memberships/:id` | `manage_members` | 204. Có role thừa kế, hoặc có role người gọi không được quản lý: 422, body rỗng | `app/controllers/members_controller.rb:122-137`, `app/models/member.rb:159-165` |

BR-API-160: với `user_ids` nhiều phần tử, response chỉ mô tả và kiểm tra membership **đầu tiên** (`app/controllers/members_controller.rb:89-95`). Role người gọi không được quản lý bị bỏ qua.

Trường: `id`, `project {id, name}`, `user {id, name}` **hoặc** `group {id, name}`, `roles [{id, name, inherited?}]`. `inherited: true` chỉ xuất hiện với role nhận từ group hoặc dự án cha; cùng một role có thể lặp lại nếu vừa gán trực tiếp vừa thừa kế.

```json
{
  "memberships": [
    {
      "id": 1,
      "project": {"id": 1, "name": "Demo"},
      "user": {"id": 5, "name": "John Smith"},
      "roles": [
        {"id": 3, "name": "Manager"},
        {"id": 4, "name": "Developer", "inherited": true}
      ]
    },
    {
      "id": 2,
      "project": {"id": 1, "name": "Demo"},
      "group": {"id": 6, "name": "Dev Team"},
      "roles": [{"id": 4, "name": "Developer"}]
    }
  ],
  "total_count": 2,
  "offset": 0,
  "limit": 25
}
```

### 5.7 Versions

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-165 | `GET /projects/:project_id/versions` | `view_issues` | Không phân trang, chỉ có `total_count`. Gồm cả version được dự án khác chia sẻ tới | `app/controllers/versions_controller.rb:35-66` |
| BR-API-166 | `GET /versions/:id` | `view_issues` | | `app/controllers/versions_controller.rb:68-82` |
| BR-API-167 | `POST /projects/:project_id/versions` | `manage_versions` | Body `version`. 201 | `app/controllers/versions_controller.rb:94-122` |
| BR-API-168 | `PUT /versions/:id` | `manage_versions` | Body `version`. 204 | `app/controllers/versions_controller.rb:127-147` |
| BR-API-169 | `DELETE /versions/:id` | `manage_versions` | 204. Đang có issue, file, hoặc được custom field tham chiếu: 422, body rỗng | `app/controllers/versions_controller.rb:156-172`, `app/models/version.rb:411-413` |

Thuộc tính ghi được (`app/models/version.rb:175-184`): `name`, `description`, `due_date` (hoặc `effective_date`), `status` (`open`, `locked`, `closed`), `sharing` (`none`, `descendants`, `hierarchy`, `tree`, `system`; giá trị không được phép bị bỏ qua), `wiki_page_title`, `default_project_version` (bool), `custom_fields`.

Trường: `id`, `project`, `name`, `description`, `status`, `due_date`, `sharing`, `wiki_page_title`, `custom_fields`, `created_on`, `updated_on`. Ở show và create thêm `estimated_hours`, `spent_hours` nếu người gọi có `view_time_entries`.

```json
{
  "version": {
    "id": 2,
    "project": {"id": 1, "name": "Demo"},
    "name": "2.0",
    "description": "",
    "status": "open",
    "due_date": "2027-01-01",
    "sharing": "none",
    "wiki_page_title": null,
    "estimated_hours": 0.0,
    "spent_hours": 0.0,
    "created_on": "2026-12-30T12:04:33Z",
    "updated_on": "2026-12-30T12:04:33Z"
  }
}
```

### 5.8 Issue categories

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-175 | `GET /projects/:project_id/issue_categories` | `view_issues` hoặc `manage_categories` | Không phân trang, chỉ có `total_count` | `app/controllers/issue_categories_controller.rb:30-35` |
| BR-API-176 | `GET /issue_categories/:id` | như trên | | `app/controllers/issue_categories_controller.rb:37-42` |
| BR-API-177 | `POST /projects/:project_id/issue_categories` | `manage_categories` | `issue_category[name]`, `issue_category[assigned_to_id]`. 201. **[QUIRK]** `Location` là đường dẫn tương đối `/issue_categories/2` | `app/controllers/issue_categories_controller.rb:54-76`; chạy thử |
| BR-API-178 | `PUT /issue_categories/:id` | `manage_categories` | 204 | `app/controllers/issue_categories_controller.rb:81-97` |
| BR-API-179 | `DELETE /issue_categories/:id` | `manage_categories` | `reassign_to_id` (tùy chọn): chuyển issue sang category khác cùng dự án; không có hoặc không hợp lệ thì issue mất category. 204 | `app/controllers/issue_categories_controller.rb:99-114` |

```json
{
  "issue_categories": [
    {
      "id": 1,
      "project": {"id": 1, "name": "Demo"},
      "name": "Backend",
      "assigned_to": {"id": 5, "name": "John Smith"}
    }
  ],
  "total_count": 1
}
```

### 5.9 Time entries

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-185 | `GET /time_entries`, `GET /projects/:project_id/time_entries` | `view_time_entries` | Filter (4.6): `user_id`, `project_id`, `issue_id`, `spent_on`, `activity_id`…; phân trang | `app/controllers/timelog_controller.rb:44-78` |
| BR-API-186 | `GET /time_entries/:id` | `view_time_entries` và thấy được | Không thấy được: 403 | `app/controllers/timelog_controller.rb:100-106,272-279` |
| BR-API-187 | `POST /time_entries`, `POST /projects/:project_id/time_entries`, `POST /issues/:issue_id/time_entries` | `log_time` | Body `time_entry`. 201 | `app/controllers/timelog_controller.rb:115-165` |
| BR-API-188 | `PUT /time_entries/:id` | `edit_time_entries`, hoặc `edit_own_time_entries` với bản ghi của mình | 204 | `app/controllers/timelog_controller.rb:171-190,281-286` |
| BR-API-189 | `DELETE /time_entries/:id` | như sửa | 204 | `app/controllers/timelog_controller.rb:242-268` |

Thuộc tính ghi được (`app/models/time_entry.rb:79-81`): `issue_id` hoặc `project_id` (bắt buộc một), `hours` (số hoặc chuỗi thời gian), `activity_id`, `spent_on` (mặc định hôm nay), `comments`, `user_id` (người khác: `log_time_for_other_users`), `custom_fields`. Quy tắc hợp lệ: [07-time-tracking.md](07-time-tracking.md).

BR-API-190 **[QUIRK]**: trong body, `time_entry[project_id]` chỉ nhận **id số**; gửi identifier trả 422 "Project is invalid". Trên URL thì identifier dùng được. Khác với issue, nơi cả hai đều được (chạy thử).

Trường: `id`, `project`, `issue {id}` (nếu có), `user`, `activity`, `hours` (làm tròn 2 chữ số), `comments`, `spent_on`, `created_on`, `updated_on`, `custom_fields`.

```json
{
  "time_entry": {
    "id": 1,
    "project": {"id": 1, "name": "Demo"},
    "issue": {"id": 1},
    "user": {"id": 1, "name": "Redmine Admin"},
    "activity": {"id": 8, "name": "Design"},
    "hours": 1.75,
    "comments": "x",
    "spent_on": "2026-12-10",
    "created_on": "2026-12-30T12:04:07Z",
    "updated_on": "2026-12-30T12:04:07Z"
  }
}
```

**[QUIRK]** Giờ được làm tròn theo phút khi đọc: ghi `1.756` thì `time_entry.hours` là `1.75`, nhưng `issue.spent_hours` cộng giá trị gốc nên trả `1.756`.

### 5.10 News

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-195 | `GET /news`, `GET /projects/:project_id/news` | `view_news` | Phân trang, mới nhất trước | `app/controllers/news_controller.rb:35-68` |
| BR-API-196 | `GET /news/:id` | `view_news` | `include`: `attachments`, `comments`, `reactions` | `app/controllers/news_controller.rb:70-75` |
| BR-API-197 | `POST /projects/:project_id/news` | `manage_news` | `news[title]`, `news[summary]`, `news[description]`, `news[uploads]`. **[QUIRK]** Trả **204**, không có body và `Location` | `app/controllers/news_controller.rb:83-102` |
| BR-API-198 | `PUT /news/:id` | `manage_news` | Như tạo. 204 | `app/controllers/news_controller.rb:107-125` |
| BR-API-199 | `DELETE /news/:id` | `manage_news` | 204 | `app/controllers/news_controller.rb:127-136` |

Trường ở danh sách: `id`, `project`, `author`, `title`, `summary`, `description`, `created_on`. Ở show: `summary` không xuất hiện nếu rỗng; thêm `reactions`, `attachments`, `comments [{id, author, content, reactions?}]` theo `include`.

```json
{
  "news": {
    "id": 1,
    "project": {"id": 1, "name": "Demo"},
    "author": {"id": 1, "name": "Redmine Admin"},
    "title": "T",
    "summary": "S",
    "description": "D",
    "created_on": "2026-12-30T12:04:33Z",
    "reactions": [],
    "attachments": [],
    "comments": []
  }
}
```

### 5.11 Documents và Files

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-205 | `GET /projects/:project_id/documents` | `view_documents` | Phân trang, mới nhất trước | `app/controllers/documents_controller.rb:33-64` |
| BR-API-206 | `GET /documents/:id` | `view_documents` | `include=attachments` | `app/controllers/documents_controller.rb:66-72` |
| BR-API-207 | `POST /projects/:project_id/documents` | `add_documents` | `document[title]`, `document[category_id]`, `document[description]`, `custom_fields`, `uploads`. 201 | `app/controllers/documents_controller.rb:79-103` |
| BR-API-208 | `PUT /documents/:id` | `edit_documents` | Như tạo. 204 | `app/controllers/documents_controller.rb:108-127` |
| BR-API-209 | `DELETE /documents/:id` | `delete_documents` | 204 | `app/controllers/documents_controller.rb:129-138` |
| BR-API-210 | `GET /projects/:project_id/files` | `view_files` | Không phân trang, không meta. File của dự án trước, rồi của từng version (mới nhất trước) | `app/controllers/files_controller.rb:31-46` |
| BR-API-211 | `POST /projects/:project_id/files` | `manage_files` | `file[token]` bắt buộc, `file[filename]`, `file[description]`, `file[version_id]`. **[QUIRK]** Trả **204**, không có `Location`. Token thiếu hoặc sai: body rỗng, status 404 (mã nguồn dự định 400) | `app/controllers/files_controller.rb:52-80`; chạy thử |

Trường document: `id`, `project`, `category {id, name}`, `title`, `description`, `created_on`, `updated_on`, `custom_fields`, `attachments` (theo `include`). Trường file: như attachment (5.14), thêm `version {id, name}` nếu gắn với version, `digest`, `downloads`.

```json
{
  "files": [
    {
      "id": 2,
      "filename": "b.zip",
      "filesize": 7,
      "content_type": "application/zip",
      "description": "d",
      "content_url": "https://redmine.example.net/attachments/download/2/b.zip",
      "author": {"id": 1, "name": "Redmine Admin"},
      "created_on": "2026-12-30T12:05:14Z",
      "digest": "a1b8b2250981a957cb59f74e9a9eb9f019e94e7e50d28596f6a927112b1ca256",
      "downloads": 0
    }
  ]
}
```

### 5.12 Wiki

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-215 | `GET /projects/:project_id/wiki/index` | `view_wiki_pages` | Không phân trang, không meta, không có nội dung trang | `app/controllers/wiki_controller.rb:48-58` |
| BR-API-216 | `GET /projects/:project_id/wiki/:title` | `view_wiki_pages` | `include=attachments`. Trang đã đổi tên: 302 tới tên mới; **[QUIRK]** `Location` mất đuôi `.json`, client tự đi theo sẽ nhận HTML | `app/controllers/wiki_controller.rb:85-126,368-374` |
| BR-API-217 | `GET /projects/:project_id/wiki/:title/:version` | `view_wiki_edits` | Nội dung ở phiên bản đó | `app/controllers/wiki_controller.rb:86-89` |
| BR-API-218 | `PUT /projects/:project_id/wiki/:title` | `edit_wiki_pages` | `wiki_page[text]`, `[comments]`, `[version]`, `[uploads]`, và `[parent_title]` hoặc `[parent_id]` (trang mới, hoặc có `rename_wiki_pages`). Chưa có trang: **tạo**, 201. Đã có: 204 | `app/controllers/wiki_controller.rb:155-216`, `app/models/wiki_page.rb:73-80` |
| BR-API-219 | `DELETE /projects/:project_id/wiki/:title` | `delete_wiki_pages` | `todo` cho trang con: `nullify` (mặc định: trang con thành trang gốc), `destroy` (xóa cả cây), `reassign` với `reassign_to_id`. 204 | `app/controllers/wiki_controller.rb:264-297` |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-220 | Gửi `version` khác phiên bản hiện tại: 409, body rỗng. Không gửi `version`: ghi đè | `app/controllers/wiki_controller.rb:204-214`; chạy thử |
| BR-API-221 | Trang được bảo vệ (`protected`) mà người gọi không có `protect_wiki_pages`: sửa, xóa trả 403 | `app/controllers/wiki_controller.rb:157,265,396-398` |
| BR-API-222 | Trang chưa có khi `GET`: 404 | Chạy thử |
| BR-API-224 | **[QUIRK]** Token không hợp lệ trong `wiki_page[uploads]` bị bỏ qua im lặng, trang vẫn được lưu (khác BR-API-262) | `app/controllers/wiki_controller.rb:182-185`; chạy thử |
| BR-API-223 | **[QUIRK]** `todo=reassign` với trang đích không tồn tại: không xóa, trả 406 | Chạy thử |

Trường ở danh sách: `title`, `parent {title}` (nếu có), `version`, `project`, `created_on`, `updated_on`. Ở show: `title`, `parent`, `text`, `version`, `author` (không có nếu tác giả rỗng), `comments`, `project`, `created_on` (của trang), `updated_on` (của phiên bản), `attachments`.

```json
{
  "wiki_page": {
    "title": "Kid",
    "parent": {"title": "Home"},
    "text": "kid",
    "version": 1,
    "author": {"id": 1, "name": "Redmine Admin"},
    "comments": null,
    "project": {"id": 1, "name": "Demo"},
    "created_on": "2026-12-30T12:05:14Z",
    "updated_on": "2026-12-30T12:05:14Z",
    "attachments": []
  }
}
```

### 5.13 Users, groups và My account

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-230 | `GET /users` | admin | Filter (4.6); tham số cũ `name` (chứa, trong login, tên, email) và `group_id`; `include=auth_source`; phân trang. Mặc định chỉ user active | `app/controllers/users_controller.rb:44-88` |
| BR-API-231 | `GET /users/:id`, `GET /users/current` | thấy được user; `current` cần đăng nhập | `include`: `memberships`, `groups` (admin), `auth_source` (admin). User không thấy được: 404 | `app/controllers/users_controller.rb:90-117,272-283` |
| BR-API-232 | `POST /users` | admin | Body `user` và `pref`; `send_information` gửi email tài khoản. 201 | `app/controllers/users_controller.rb:128-172` |
| BR-API-233 | `PUT /users/:id` | admin | Như tạo. 204. Đổi mật khẩu gửi email cảnh báo; kích hoạt tài khoản gửi email | `app/controllers/users_controller.rb:181-231` |
| BR-API-234 | `DELETE /users/:id` | admin | 204. Tự xóa mình mà không đủ điều kiện: 422, body rỗng. Có tham số `lock`: khóa thay vì xóa | `app/controllers/users_controller.rb:233-249` |
| BR-API-235 | `GET /my/account` | đăng nhập | | `app/controllers/my_controller.rb:52-81` |
| BR-API-236 | `PUT /my/account` | đăng nhập | Body `user` và `pref`. 204. Gọi bằng OAuth: 403 | `app/controllers/my_controller.rb:52-81,215-217` |
| BR-API-237 | `GET /users/:user_id/avatar/:avatar_key(/:size)` | không (khóa trong URL thay cho quyền) | Trả ảnh. Lấy URL từ trường `avatar_url`. Khóa sai: 404 | `app/controllers/avatars_controller.rb:31-48,74-81`, `config/routes.rb:135` |
| BR-API-240 | `GET /groups` | admin | Không phân trang, không meta. `builtin=1`: gồm cả nhóm hệ thống Anonymous, Non member | `app/controllers/groups_controller.rb:33-50` |
| BR-API-241 | `GET /groups/:id` | thấy được group | `include`: `users` (không có với nhóm hệ thống), `memberships` | `app/controllers/groups_controller.rb:52-59` |
| BR-API-242 | `POST /groups` | admin | `group[name]`, `group[user_ids][]`, `group[twofa_required]`, `group[custom_fields]`. 201 | `app/controllers/groups_controller.rb:65-84`, `app/models/group.rb:42-48` |
| BR-API-243 | `PUT /groups/:id` | admin | Như tạo. Với nhóm hệ thống, mọi thuộc tính bị bỏ qua. 204 | `app/controllers/groups_controller.rb:89-102` |
| BR-API-244 | `DELETE /groups/:id` | admin | 204 | `app/controllers/groups_controller.rb:104-111` |
| BR-API-245 | `POST /groups/:id/users` | admin | `user_id` hoặc `user_ids[]`. 204. Không có user nào thêm được (không tồn tại hoặc đã trong nhóm): 422 "User is invalid" | `app/controllers/groups_controller.rb:116-133` |
| BR-API-246 | `DELETE /groups/:id/users` | admin | `user_id` hoặc `user_ids[]`. 204. Không có user nào thuộc nhóm: 404 | `app/controllers/groups_controller.rb:135-153` |
| BR-API-247 | `DELETE /groups/:id/users/:user_id` | admin | Như trên. **Deprecated**, dự kiến bỏ ở bản 8.0; dùng BR-API-246 | `app/controllers/groups_controller.rb:155-158` |

Thuộc tính ghi được của `user` (`app/models/user.rb:910-932`):

| Thuộc tính | Admin (`/users`) | Tự sửa (`/my/account`) |
|---|---|---|
| `firstname`, `lastname`, `mail`, `language`, `mail_notification`, `notified_project_ids`, `custom_fields` | có | có |
| `login`, `status`, `admin`, `auth_source_id`, `generate_password`, `must_change_passwd` | có | không, trừ khi người gọi là admin |
| `password`, `password_confirmation` | có | không |
| `group_ids` | chỉ khi sửa, không có tác dụng khi tạo | không, trừ admin |

`pref` (`app/models/user_preference.rb:30-43`): `hide_mail`, `time_zone`, `comments_sorting`, `warn_on_leaving_unsaved`, `no_self_notified`, `notify_about_high_priority_issues`, `textarea_font`, `recently_used_projects`, `history_default_tab`, `default_issue_query`, `default_project_query`, `toolbar_language_options`, `auto_watch_on`. API không có cách đọc lại `pref`.

Trường của user (`app/views/users/show.api.rsb`):

| Trường | `GET /users` (admin) | `GET /users/:id` | `GET /my/account` |
|---|---|---|---|
| `id`, `login`, `firstname`, `lastname`, `created_on`, `last_login_on` | có | có | có |
| `updated_on`, `passwd_changed_on` | có | có | không |
| `admin` | có | admin hoặc chính mình | có |
| `mail` | có | admin, hoặc user không bật `hide_mail` | có |
| `avatar_url` | nếu có ảnh hoặc bật Gravatar | như bên trái | không |
| `twofa_scheme` | có | admin hoặc chính mình | không |
| `api_key` | không | admin, hoặc chính mình khi không gọi bằng OAuth | có, trừ OAuth |
| `status` (1 active, 2 registered, 3 locked) | có | chỉ admin | không |
| `custom_fields` | có | có | có |
| `auth_source` `{id, name}` | `include` | admin + `include` | không |
| `groups` `[{id, name}]` | không | admin + `include` | không |
| `memberships` `[{id, project, roles}]` | không | `include`; chỉ dự án thấy được | không |

**[QUIRK]** Preference `hide_mail` cũng ẩn `mail` khi user (không phải admin) đọc chính mình qua `GET /users/current`; `GET /my/account` luôn trả `mail`. Admin đọc được `api_key` của mọi user, kể cả lần đọc đầu tiên sẽ tạo khóa nếu chưa có.

```json
{
  "user": {
    "id": 5,
    "login": "jsmith",
    "admin": false,
    "firstname": "John",
    "lastname": "Smith",
    "mail": "jsmith@example.net",
    "created_on": "2026-12-30T12:03:52Z",
    "updated_on": "2026-12-30T12:03:52Z",
    "last_login_on": "2026-12-30T12:04:29Z",
    "passwd_changed_on": "2026-12-30T12:03:52Z",
    "twofa_scheme": null,
    "api_key": "<40 ký tự hex>",
    "status": 1,
    "groups": [{"id": 6, "name": "Dev Team"}],
    "memberships": [
      {
        "id": 1,
        "project": {"id": 1, "name": "Demo"},
        "roles": [
          {"id": 3, "name": "Manager"},
          {"id": 4, "name": "Developer", "inherited": true}
        ]
      }
    ]
  }
}
```

Trường của group: `id`, `name`, `builtin` (`anonymous` hoặc `non_member`, chỉ với nhóm hệ thống), `custom_fields`, `users [{id, name}]`, `memberships [{id, project, roles}]`.

```json
{
  "group": {
    "id": 6,
    "name": "Dev Team",
    "users": [{"id": 5, "name": "John Smith"}],
    "memberships": [
      {
        "id": 2,
        "project": {"id": 1, "name": "Demo"},
        "roles": [{"id": 4, "name": "Developer"}]
      }
    ]
  }
}
```

### 5.14 Attachments và upload

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-250 | `POST /uploads` | Có ở ít nhất một dự án một trong: `add_issues`, `edit_issues`, `edit_own_issues`, `copy_issues`, `add_issue_notes`, `manage_news`, `add_documents`, `edit_documents`, `manage_files`, `edit_wiki_pages`, `add_messages`, `edit_messages`, `edit_own_messages` | Body là nội dung file thô, `Content-Type: application/octet-stream`; `filename` trên URL. 201 `{"upload": {"id", "token"}}` | `app/controllers/attachments_controller.rb:30,106-132`, `lib/redmine/preparation.rb:67-153` |
| BR-API-251 | `GET /attachments/:id` | thấy được đối tượng chứa file | 200, siêu dữ liệu | `app/controllers/attachments_controller.rb:38-74,287-289` |
| BR-API-252 | `GET /attachments/download/:id(/:filename)` | như trên | Nội dung file, có `ETag`. `filename` sai: 404. File trên đĩa không còn: 404 | `app/controllers/attachments_controller.rb:76-89,214-222,278-285` |
| BR-API-253 | `GET /attachments/thumbnail/:id(/:size)` | như trên | Ảnh thu nhỏ; không tạo được: 404 | `app/controllers/attachments_controller.rb:91-104` |
| BR-API-254 | `PUT` hoặc `PATCH /attachments/:id` | quyền sửa file của đối tượng chứa | `attachment[filename]`, `attachment[description]`. 204 | `app/controllers/attachments_controller.rb:161-174`, `app/models/attachment.rb:100` |
| BR-API-255 | `DELETE /attachments/:id` | quyền xóa file của đối tượng chứa | 204. Với issue: ghi journal | `app/controllers/attachments_controller.rb:176-192` |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-API-256 | `Content-Type` khác `application/octet-stream`: 406 | `app/controllers/attachments_controller.rb:109-112` |
| BR-API-257 | Không gửi `filename`: hệ thống đặt tên ngẫu nhiên 16 ký tự hex. Tham số `content_type` bị bỏ qua; kiểu file được xác định từ nội dung và tên | `app/controllers/attachments_controller.rb:114-119` |
| BR-API-258 | File vượt `setting.attachment_max_size`, hoặc phần mở rộng không được phép: 422. File 0 byte được chấp nhận | `app/models/attachment.rb:110-121`; test `attachments_test.rb:241` |
| BR-API-259 | Token có dạng `<id>.<sha256 của nội dung>`, dùng được **một lần**: khi file đã gắn vào đối tượng thì token hết hiệu lực. Token không gắn với người tải lên: ai có token đều dùng được | `app/models/attachment.rb:398-411` |
| BR-API-260 | File chưa gắn vào đối tượng nào sau 1 ngày bị tác vụ dọn dẹp xóa. Trước đó chỉ người tải lên xem, sửa được | `app/models/attachment.rb:233-239,461-463` |
| BR-API-261 | Đối tượng nhận `uploads`: `issue`, `news`, `document`, `wiki_page`. Files nhận một token trực tiếp (BR-API-211). Mỗi phần tử: `token`, `filename` (thay tên), `description` | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:96-141` |
| BR-API-262 | Token không hợp lệ trong `uploads` của issue, news, document: không tạo, không sửa, trả 422 "1 file(s) could not be saved." | Chạy thử |

Thuộc tính: `id`, `filename`, `filesize` (byte), `content_type`, `description`, `content_url`, `thumbnail_url` (chỉ khi tạo được ảnh thu nhỏ), `author {id, name}`, `created_on`.

```json
{"upload": {"id": 1, "token": "1.a948904f2f0f479b8f8197694b30184b0d2ed1c1cd2a1ec0fb85d299a192a447"}}
```

### 5.15 Danh mục cấu hình

| Mã | Endpoint | Quyền | Ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-270 | `GET /trackers` | không | Toàn bộ tracker của hệ thống, không meta. **[QUIRK]** Anonymous đọc được khi `login_required` tắt; tương tự cho BR-API-271..274 | `app/controllers/trackers_controller.rb:25-34`, `app/controllers/application_controller.rb:656-664` |
| BR-API-271 | `GET /issue_statuses` | không | Không meta | `app/controllers/issue_statuses_controller.rb:25-34` |
| BR-API-272 | `GET /enumerations/:type` | không | `type`: `issue_priorities`, `time_entry_activities`, `document_categories`. Loại khác: 404. Chỉ giá trị cấp hệ thống, gồm cả giá trị không active. Khóa gốc trùng `type` | `app/controllers/enumerations_controller.rb:32-44` |
| BR-API-273 | `GET /roles` | không | Role gán được cho thành viên (không gồm Anonymous, Non member) | `app/controllers/roles_controller.rb:33-43` |
| BR-API-274 | `GET /roles/:id` | không | Đọc được cả role hệ thống (id 1, 2) và toàn bộ permission | `app/controllers/roles_controller.rb:45-49` |
| BR-API-275 | `GET /custom_fields` | admin | Mọi loại custom field, không meta | `app/controllers/custom_fields_controller.rb:24,29-45` |
| BR-API-276 | `GET /queries` | theo khả năng thấy query | Phân trang, xếp theo tên. `type`: `IssueQuery` (mặc định), `TimeEntryQuery`, `ProjectQuery`, `UserQuery`… | `app/controllers/queries_controller.rb:31-50,197-199` |

| Đối tượng | Trường |
|---|---|
| tracker | `id`, `name`, `default_status {id, name}`, `description`, `enabled_standard_fields` (mảng tên cột) |
| issue_status | `id`, `name`, `is_closed`, `description` |
| enumeration | `id`, `name`, `is_default`, `active`, `custom_fields` |
| role (danh sách) | `id`, `name` |
| role (chi tiết) | thêm `assignable`, `issues_visibility`, `time_entries_visibility`, `users_visibility`, `permissions` (mảng tên) |
| query | `id`, `name`, `is_public`, `project_id` (`null` nếu dùng chung) |
| custom_field | `id`, `name`, `description`, `customized_type`, `field_format`, `regexp`, `min_length`, `max_length`, `is_required`, `is_for_all`, `is_filter`, `searchable`, `multiple`, `default_value`, `default_value_mode` (chỉ `date`), `visible`, `editable`, `possible_values [{value, label}]` (nếu có danh sách), `projects`, `trackers` (chỉ field của issue), `roles` (issue, time entry, project, version) |

```json
{
  "trackers": [
    {
      "id": 1,
      "name": "Bug",
      "default_status": {"id": 1, "name": "New"},
      "description": null,
      "enabled_standard_fields": ["assigned_to_id", "category_id", "fixed_version_id",
        "parent_issue_id", "start_date", "due_date", "estimated_hours", "done_ratio",
        "description", "priority_id"]
    }
  ]
}
```

```json
{
  "issue_priorities": [
    {"id": 1, "name": "Low", "is_default": false, "active": true},
    {"id": 2, "name": "Normal", "is_default": true, "active": true}
  ]
}
```

```json
{
  "role": {
    "id": 3,
    "name": "Manager",
    "assignable": true,
    "issues_visibility": "all",
    "time_entries_visibility": "all",
    "users_visibility": "all",
    "permissions": ["add_project", "edit_project", "view_issues"]
  }
}
```

```json
{
  "custom_fields": [
    {
      "id": 1,
      "name": "Severity",
      "description": null,
      "customized_type": "issue",
      "field_format": "list",
      "regexp": "",
      "min_length": null,
      "max_length": null,
      "is_required": false,
      "is_for_all": true,
      "is_filter": true,
      "searchable": false,
      "multiple": false,
      "default_value": null,
      "visible": true,
      "editable": true,
      "possible_values": [
        {"value": "Low", "label": "Low"},
        {"value": "High", "label": "High"}
      ],
      "projects": [],
      "trackers": [{"id": 1, "name": "Bug"}],
      "roles": []
    }
  ]
}
```

```json
{
  "queries": [{"id": 1, "name": "Issues assigned to me", "is_public": true, "project_id": null}],
  "total_count": 4,
  "offset": 0,
  "limit": 25
}
```

### 5.16 Search

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-285 | `GET /search`, `GET /projects/:id/search` | `search_project` (quyền công khai); kết quả lọc theo quyền xem từng loại | Phân trang; xem tham số dưới | `app/controllers/search_controller.rb:21-96`, `config/routes.rb:392` |

| Tham số | Ý nghĩa |
|---|---|
| `q` | Từ khóa. Rỗng hoặc không có token hợp lệ: 200, `results: []`, `total_count: null` |
| `scope` | Khi tìm toàn hệ thống: `all`, `my_projects`, `bookmarks`. Khi tìm trong dự án: `subprojects` để gồm dự án con |
| `all_words` | Mặc định đúng. Gửi chuỗi rỗng để tìm bất kỳ từ nào |
| `titles_only`, `open_issues` | Có giá trị là bật |
| `attachments` | `0` không tìm trong file (mặc định), `1` tìm cả file, `only` chỉ tìm file |
| `issues`, `news`, `documents`, `changesets`, `wiki_pages`, `messages`, `projects` | Có giá trị thì chỉ tìm các loại được chọn; không gửi thì tìm mọi loại |

BR-API-286: khác với giao diện web, `q=123` hoặc `q=#123` không nhảy thẳng tới issue mà tìm bình thường (`app/controllers/search_controller.rb:39-42`).

```json
{
  "results": [
    {
      "id": 3,
      "title": "Bug #3 (New): Third",
      "type": "issue",
      "url": "https://redmine.example.net/issues/3",
      "description": null,
      "datetime": "2026-12-30T12:04:06Z"
    }
  ],
  "total_count": 1,
  "offset": 0,
  "limit": 25
}
```

### 5.17 Issue liên quan của revision

| Mã | Endpoint | Quyền | Tham số và ghi chú | Nguồn |
|---|---|---|---|---|
| BR-API-290 | `POST /projects/:id/repository/:repository_id/revisions/:rev/issues` | `manage_related_issues` | `issue_id`, nhận cả `#12`. 204. Không hợp lệ hoặc đã liên kết: 422 "Issue is invalid". Revision không có: 404 | `app/controllers/repositories_controller.rb:244-260`, `config/routes.rb:303` |
| BR-API-291 | `DELETE /projects/:id/repository/:repository_id/revisions/:rev/issues/:issue_id` | `manage_related_issues` | Luôn 204 nếu revision tồn tại | `app/controllers/repositories_controller.rb:264-273`, `config/routes.rb:304` |

Không có endpoint JSON nào để đọc repository hoặc danh sách revision. Changeset chỉ đọc được qua `GET /issues/:id?include=changesets`. Quy tắc nghiệp vụ: [11-repositories.md](11-repositories.md) BR-SCM-090..094.

### 5.18 Những gì API không hỗ trợ

Các chức năng sau chỉ có trên web, gọi `.json` không hoạt động: bulk edit issue, forum (boards, messages), comment của news, tạo/sửa tracker, status, role, enumeration, custom field, query, workflow, setting, plugin, báo cáo thời gian, activity, gantt, calendar, webhook, import, reaction (chỉ đọc), lịch sử wiki, khai báo repository (dùng web service `sys`).

## 6. Luồng xử lý

### 6.1 Đường đi của một request API

Chi tiết bước xác thực: [02-accounts.md](02-accounts.md) mục 4.9.

```mermaid
flowchart TD
    A["Request có đuôi .json hoặc .xml"] --> A1{"Body đúng cú pháp?"}
    A1 -- Không --> E400["400"]
    A1 -- Có --> B["Bỏ phiên, cookie, CSRF"]
    B --> C{"rest_api_enabled bật và<br/>action hỗ trợ API?"}
    C -- Không --> D["Coi là Anonymous"]
    C -- Có --> E["Xác thực: API key,<br/>OAuth, HTTP Basic"]
    E -- "Basic + 2FA" --> E401b["401"]
    E -- "Basic + phải đổi mật khẩu" --> E403b["403"]
    E --> F{"Admin gửi<br/>X-Redmine-Switch-User?"}
    F -- "Có, login sai" --> E412["412"]
    F -- "Có, login đúng" --> G["Đổi người gọi"]
    F -- Không --> H{"login_required bật<br/>và là Anonymous?"}
    G --> H
    D --> H
    H -- Có --> N["401, hoặc 403 nếu API tắt"]
    H -- Không --> I{"Bản ghi, dự án tồn tại?"}
    I -- Không --> E404["404"]
    I -- Có --> J{"Đủ quyền?"}
    J -- "Không, đã đăng nhập" --> E403["403"]
    J -- "Không, Anonymous" --> N
    J -- Có --> K["Thực hiện nghiệp vụ,<br/>bỏ qua thuộc tính không được phép"]
    K --> L{"Hợp lệ?"}
    L -- Không --> E422["422 + errors"]
    L -- Có --> M["200, 201 hoặc 204"]
```

### 6.2 Tải file lên rồi gắn vào issue

```mermaid
sequenceDiagram
    actor C as Client
    participant A as API
    participant S as Lưu trữ file
    participant DB as Database
    C->>A: POST /uploads.json?filename=log.txt (octet-stream)
    alt Content-Type khác application/octet-stream
        A-->>C: 406
    else không có quyền upload ở dự án nào
        A-->>C: 403 (hoặc 401)
    else quá lớn hoặc phần mở rộng bị cấm
        A-->>C: 422 + errors
    else hợp lệ
        A->>S: ghi file, tính SHA-256
        A->>DB: attachment chưa gắn, author = người gọi
        A-->>C: 201 {"upload": {"id": 1, "token": "1.a948…"}}
    end
    C->>A: POST /issues.json, uploads = [{token, filename, description}]
    A->>DB: tìm attachment theo id + digest, chưa gắn
    alt token sai hoặc đã dùng
        A-->>C: 422 "1 file(s) could not be saved."
    else issue không hợp lệ
        A-->>C: 422 + errors (token vẫn dùng lại được)
    else
        A->>DB: lưu issue, gắn attachment, đổi tên và mô tả
        A-->>C: 201 + issue
    end
    Note over DB,S: Tác vụ dọn dẹp xóa attachment<br/>chưa gắn quá 1 ngày
```

```mermaid
stateDiagram-v2
    [*] --> Pending: "POST /uploads"
    Pending --> Attached: "dùng token khi tạo hoặc sửa đối tượng"
    Pending --> [*]: "quá 1 ngày, tác vụ dọn dẹp"
    Pending --> [*]: "người tải lên xóa"
    Attached --> [*]: "xóa file hoặc xóa đối tượng"
```

### 6.3 Sửa trang wiki có kiểm tra xung đột

```mermaid
sequenceDiagram
    actor A as Client A
    actor B as Client B
    participant W as API wiki
    A->>W: GET /projects/demo/wiki/Home.json
    W-->>A: version 1
    B->>W: PUT … {text, version: 1}
    W-->>B: 204 (nay là version 2)
    A->>W: PUT … {text, version: 1}
    W-->>A: 409, body rỗng
    A->>W: GET lại, trộn nội dung
    A->>W: PUT … {text, version: 2}
    W-->>A: 204
```

## 7. Tác động phụ

| Thao tác | Tác động |
|---|---|
| Mọi thao tác ghi | Giống thao tác tương ứng trên web: journal, email, webhook, tính lại issue cha, dời lịch theo quan hệ… Không có cách tắt email qua API |
| Xác thực bằng API key | Cập nhật thời điểm dùng gần nhất của token, tối đa một lần mỗi phút (test `authentication_test.rb`) |
| Xác thực bằng HTTP Basic với mật khẩu | Cập nhật `last_login_on` của user (chạy thử) |
| Tải file (`download`) của dự án hoặc version | Tăng `downloads` |
| `X-Redmine-Switch-User` | Mọi dữ liệu ghi ra mang tên người được đổi sang; người gọi thật chỉ có trong log ứng dụng |

## 8. Setting và permission liên quan

| Setting | Mặc định | Dùng cho |
|---|---|---|
| `rest_api_enabled` | tắt | BR-API-001. Cũng điều khiển OAuth2 |
| `jsonp_enabled` | tắt | BR-API-040 |
| `login_required` | tắt | Bật thì mọi endpoint cần xác thực, kể cả danh mục 5.15 |
| `attachment_max_size`, `attachment_extensions_allowed`, `attachment_extensions_denied` | xem [13-settings-system.md](13-settings-system.md) | BR-API-258 |
| `timelog_required_fields` | rỗng | BR-API-112 |
| `default_language` và ngôn ngữ của user | | Ngôn ngữ của `errors` |

Permission của từng endpoint đã ghi trong mục 5. Khi gọi bằng OAuth, quyền thực tế là giao của quyền theo role và scope của token (BR-AUTH-010); scope thiếu làm **mất trường** chứ không báo lỗi, ví dụ thiếu `view_changesets` thì `changesets` là mảng rỗng (test `issues_test.rb:537-560`).

## 9. Kịch bản nghiệm thu

**Xác thực**

1. Given API bật, When gọi `GET /users/current.json` không xác thực, Then 401 có `WWW-Authenticate: Basic realm="Redmine API"`.
2. When gọi với `X-Redmine-API-Key` sai, Then 401 và **không** có `WWW-Authenticate`.
3. Given trình duyệt đang đăng nhập, When mở `/users/current.json`, Then 401.
4. Given user bật 2FA, When dùng HTTP Basic với mật khẩu, Then 401; When dùng API key, Then 200.
5. Given API tắt, When gọi `GET /projects.json` với key hợp lệ, Then 200 với dữ liệu của Anonymous; When gọi `GET /users.json`, Then 403.
6. Given admin, When gửi `X-Redmine-Switch-User: khong-co`, Then 412. Given user thường gửi cùng header, Then 200 với quyền của chính mình.

**Quy ước chung**

7. Given 3 issue, When `GET /issues.json?limit=1000&page=3`, Then `limit` 100, `offset` 200, `issues` rỗng, `total_count` 3.
8. When `GET /issues.json?limit=1&nometa=1`, Then response chỉ có khóa `issues`.
9. Given issue không có `assigned_to` và `due_date`, When đọc JSON, Then không có khóa `assigned_to`, có `due_date: null`.
10. When `POST /issues.json` thiếu `subject`, Then 422 `{"errors": ["Subject cannot be blank"]}`.

**Issue**

11. Given workflow không cho chuyển từ New sang Closed, When `PUT` với `status_id` Closed, Then 204 và status không đổi.
12. When `PUT` với `assigned_to_id: null`, Then issue bỏ người được gán.
13. When `POST` với `tracker_id` không bật trong dự án, Then 422 "Tracker is not included in the list".
14. Given issue có 2 giờ time entry, When `DELETE` không có `todo`, Then issue và time entry đều bị xóa.
15. Given người gọi không có `view_time_entries`, When đọc issue, Then không có `spent_hours`, `total_spent_hours`; vẫn có `total_estimated_hours`.
16. Given issue con thuộc dự án người gọi không thấy, When `include=children`, Then issue con đó không xuất hiện.

**Upload**

17. When `POST /uploads.json` với `Content-Type: text/plain`, Then 406.
18. Given token đã dùng cho issue 1, When dùng lại cho issue 2, Then 422.
19. When dùng token hợp lệ kèm `filename: "renamed.txt"`, Then file đính kèm có tên mới.

**Khác**

20. When `PUT /projects/demo/wiki/Moi.json` với trang chưa có, Then 201; gọi lại lần hai, Then 204; gửi `version` cũ, Then 409.
21. When `POST /projects/demo/news.json` hợp lệ, Then 204 không có body.
22. Given membership có role thừa kế từ group, When `DELETE /memberships/:id.json`, Then 422.
23. Given `jsonp_enabled` bật, When `GET /trackers.json?callback=+-aA$1_.`, Then body bắt đầu bằng `aA1_.(`.
