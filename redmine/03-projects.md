# 03. Dự án, thành viên, version, category, enumeration

## 1. Mục đích và phạm vi

Tài liệu mô tả dự án (project) và các cấu hình gắn trực tiếp với nó:

- Vòng đời dự án: tạo, sửa, đóng, lưu trữ, sao chép, xóa.
- Cây dự án cha/con và thứ tự hiển thị.
- Module, tracker, custom field được bật theo dự án.
- Thành viên và role, gồm cả kế thừa từ group và từ dự án cha.
- Version: phạm vi chia sẻ, trạng thái, tiến độ.
- Category của issue, enumeration hệ thống và activity riêng theo dự án.
- Dữ liệu cấu hình mặc định khi cài mới.

Không thuộc file này:

| Nội dung | Xem |
|---|---|
| Cách quyết định quyền, role builtin, khả năng nhìn thấy | [01-authorization.md](01-authorization.md) |
| User, group (tạo, khóa, xóa) | [02-accounts.md](02-accounts.md) |
| Issue lấy default version, default assignee, category | [04-issues.md](04-issues.md) |
| Bộ lọc của danh sách dự án | [06-queries-import-export.md](06-queries-import-export.md) |
| Chọn activity mặc định khi ghi thời gian | [07-time-tracking.md](07-time-tracking.md) |
| Trang roadmap, activity, tìm kiếm | [08-planning-activity-search.md](08-planning-activity-search.md) |
| Định dạng JSON/XML | [12-rest-api.md](12-rest-api.md) |

## 2. Thực thể và thuộc tính nghiệp vụ

### 2.1. Sơ đồ quan hệ

```mermaid
erDiagram
  projects ||--o{ projects : "parent_id"
  projects ||--o{ members : "có"
  users ||--o{ members : "là thành viên"
  members ||--|{ member_roles : "có ít nhất 1"
  roles ||--o{ member_roles : "được gán"
  member_roles ||--o{ member_roles : "inherited_from"
  projects ||--o{ enabled_modules : "bật"
  projects }o--o{ trackers : "projects_trackers"
  projects }o--o{ custom_fields : "custom_fields_projects"
  projects ||--o{ versions : "sở hữu"
  projects ||--o{ issue_categories : "có"
  users |o--o{ issue_categories : "assigned_to_id"
  projects |o--o{ enumerations : "activity riêng"
  enumerations |o--o{ enumerations : "parent_id"
  versions |o--o{ projects : "default_version_id"
  users |o--o{ projects : "default_assigned_to_id"
  queries |o--o{ projects : "default_issue_query_id"
```

`users` chứa cả user lẫn group (gọi chung là *principal*), kể cả hai group builtin `GroupNonMember` và `GroupAnonymous`.

### 2.2. Project

| Thuộc tính | Ý nghĩa | Mặc định khi tạo | Ràng buộc |
|---|---|---|---|
| `name` | Tên hiển thị, **không** cần duy nhất | | bắt buộc, tối đa 255 |
| `identifier` | Định danh trên URL | xem BR-PRJ-005 | xem BR-PRJ-001..006 |
| `description` | Mô tả, có định dạng wiki | rỗng | |
| `homepage` | URL trang chủ | rỗng | tối đa 255 |
| `is_public` | Công khai hay riêng tư | `setting.default_projects_public` | |
| `status` | 1 active, 5 closed, 9 archived, 10 scheduled for deletion | 1 | không gán được qua form/API |
| `parent_id` | Dự án cha | null | xem mục 4.2 |
| `lft`, `rgt` | Vị trí trong cây (nested set) | hệ thống tính | |
| `inherit_members` | Kế thừa thành viên của dự án cha | `false` | |
| `default_version_id` | Version gán sẵn cho issue mới | null | xem BR-PRJ-046 |
| `default_assigned_to_id` | Người nhận mặc định của issue mới | null | xem BR-PRJ-046 |
| `default_issue_query_id` | Query mặc định của danh sách issue | null | xem BR-PRJ-046 |
| trackers | Tập tracker dùng được | `setting.default_projects_tracker_ids` | |
| enabled modules | Tập module bật | `setting.default_projects_modules` | |
| issue custom fields | Custom field riêng của dự án, ngoài các field `is_for_all` | rỗng | |

Mười module có sẵn: `issue_tracking`, `time_tracking`, `news`, `documents`, `files`, `wiki`, `repository`, `boards`, `calendar`, `gantt`.

### 2.3. Member và MemberRole

- `members`: một dòng cho mỗi cặp (principal, dự án). `mail_notification` dùng cho tùy chọn nhận email theo dự án, xem [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md).
- `member_roles`: mỗi dòng là một lần gán role. `inherited_from` = null nghĩa là gán trực tiếp; khác null thì trỏ tới `member_roles.id` gốc mà nó được sinh ra từ đó. Một member có thể có nhiều dòng cùng `role_id` nhưng khác nguồn.
- Role thực tế của member là tập **không trùng** các `role_id`.

### 2.4. Version

| Thuộc tính | Ý nghĩa | Mặc định | Ràng buộc |
|---|---|---|---|
| `name` | Tên | | bắt buộc, tối đa 60, duy nhất trong dự án |
| `description` | Mô tả ngắn | rỗng | tối đa 255 |
| `effective_date` | Ngày đến hạn. `due_date` là tên gọi khác của chính trường này | null | ngày hợp lệ |
| `wiki_page_title` | Tên trang wiki liên kết | null | tối đa 255, không kiểm tra trang có tồn tại |
| `status` | `open`, `locked`, `closed` | `open` | thuộc danh sách |
| `sharing` | `none`, `descendants`, `hierarchy`, `tree`, `system` | `none` | thuộc danh sách; xem BR-PRJ-126 |

### 2.5. IssueCategory

`name` (bắt buộc, tối đa 60, duy nhất trong dự án) và `assigned_to_id` (principal nhận mặc định issue thuộc category, có thể là group).

### 2.6. Enumeration

Ba loại, chung bảng `enumerations`, phân biệt bằng `type`:

| `type` | Dùng cho | Đếm "đang dùng" theo |
|---|---|---|
| `IssuePriority` | Độ ưu tiên của issue | số issue |
| `TimeEntryActivity` | Loại công việc khi ghi thời gian | số time entry của nó **và** của các bản ghi đè trực tiếp |
| `DocumentCategory` | Phân loại document | số document |

Thuộc tính: `name` (bắt buộc, tối đa 30), `position`, `is_default`, `active` (mặc định `true`), `position_name` (chỉ priority), `project_id` và `parent_id` (chỉ activity riêng của dự án).

## 3. Vòng đời / trạng thái

### 3.1. Trạng thái dự án

```mermaid
stateDiagram-v2
  state "1 active" as active
  state "5 closed" as closed
  state "9 archived" as archived
  state "10 scheduled for deletion" as deleting
  [*] --> active: tạo hoặc sao chép
  active --> closed: close, kèm con đang active
  closed --> active: reopen, kèm con đang closed
  active --> archived: archive, kèm mọi con
  closed --> archived: archive, kèm mọi con
  archived --> active: unarchive, không có tổ tiên closed
  archived --> closed: unarchive, có tổ tiên closed
  active --> deleting: yêu cầu xóa
  closed --> deleting: yêu cầu xóa
  archived --> deleting: admin yêu cầu xóa
  deleting --> [*]: job nền xóa thành công
  deleting --> deleting: job lỗi hoặc mất quyền
```

| Trạng thái | Đọc | Ghi | Trong danh sách thường | Trong danh sách admin |
|---|---|---|---|---|
| 1 active | theo quyền | theo quyền | có | có |
| 5 closed | theo quyền | không | có (bộ lọc mặc định chỉ hiện active) | có |
| 9 archived | không, kể cả admin | không | không | có |
| 10 scheduled | được nếu biết URL, xem BR-PRJ-066 | không | không | có |

### 3.2. Trạng thái version

```mermaid
stateDiagram-v2
  [*] --> open: tạo
  open --> locked: sửa
  locked --> open: sửa
  open --> closed: sửa hoặc close completed
  locked --> closed: sửa hoặc close completed
  closed --> open: sửa
  closed --> locked: sửa
  open --> [*]: xóa khi deletable
  locked --> [*]: xóa khi deletable
  closed --> [*]: xóa khi deletable
```

Mọi chuyển đổi trạng thái version đều được phép, không có luật workflow. Chỉ version `open` mới gán mới được cho issue; issue đang gắn version `locked`/`closed` vẫn giữ nguyên, xem [04-issues.md](04-issues.md).

## 4. Business rule

### 4.1. Định danh và thuộc tính dự án

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-001 | `identifier` bắt buộc (`blank`), tối đa 100 ký tự, chỉ gồm chữ thường `a-z`, chữ số, `-`, `_`; không được toàn chữ số (`invalid`). Chuỗi `-` hoặc `_` đứng một mình là hợp lệ. | `app/models/project.rb:86` |
| BR-PRJ-002 | `identifier` duy nhất trên toàn hệ thống, phân biệt hoa thường (`taken`), tính cả dự án closed, archived và đang chờ xóa. | `app/models/project.rb:81` |
| BR-PRJ-003 | `identifier` không được là `new`, `autocomplete`, `bulk_destroy` (`exclusion`). | `app/models/project.rb:89` |
| BR-PRJ-004 | Sau khi dự án đã lưu với `identifier` khác rỗng, `identifier` bị khóa: giá trị mới gửi lên bị **bỏ qua im lặng**, các trường khác vẫn lưu. | `app/models/project.rb:150` |
| BR-PRJ-005 | Khi `setting.sequential_project_identifiers` bật và người dùng không truyền `identifier`, điền sẵn giá trị kế tiếp của dự án có `id` lớn nhất, xem 5.1. Chưa có dự án nào thì để trống. | `app/models/project.rb:950` |
| BR-PRJ-006 | Các ràng buộc định dạng, độ duy nhất và từ cấm chỉ kiểm tra khi `identifier` thay đổi, nên dữ liệu cũ không hợp lệ vẫn sửa được các trường khác. | `app/models/project.rb:81` |
| BR-PRJ-007 | `name` bắt buộc, tối đa 255; `homepage` tối đa 255. | `app/models/project.rb:80` |
| BR-PRJ-008 | Tìm dự án theo tham số: chuỗi chỉ gồm chữ số được hiểu là `id`; còn lại hiểu là `identifier` (so khớp chính xác). Không thấy: 404. | `app/models/project.rb:358` |
| BR-PRJ-009 | URL sinh ra dùng `identifier`; riêng dự án cũ có `identifier` toàn chữ số thì dùng `id`. | `app/models/project.rb:398` |
| BR-PRJ-010 | Giá trị mặc định khi tạo chỉ áp dụng cho thuộc tính **không** được truyền: `is_public`, danh sách module, danh sách tracker. `setting.default_projects_tracker_ids` không phải mảng (chưa cấu hình) nghĩa là **tất cả** tracker; mảng rỗng nghĩa là không có tracker nào. | `app/models/project.rb:125` |
| BR-PRJ-011 | Người dùng chỉ gửi và chỉ bị kiểm tra bắt buộc với custom field của dự án mà họ nhìn thấy. Giá trị gửi cho field không nhìn thấy bị bỏ qua. | `app/models/project.rb:1032` |

### 4.2. Cây dự án

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-020 | Dự án có tối đa một cha, không giới hạn độ sâu. Dự án cha phải đang active tại thời điểm gán. Không được là chính nó hoặc con cháu của nó. Vi phạm: lỗi `invalid` trên `parent_id`. | `app/models/project.rb:1107` |
| BR-PRJ-021 | Tập cha được phép với người dùng: mọi dự án active mà họ có `add_subprojects`, trừ chính nó và con cháu. | `app/models/project.rb:476` |
| BR-PRJ-022 | Được chọn "không có cha" khi người dùng có quyền toàn cục `add_project`, hoặc dự án đã tồn tại và hiện đang không có cha. | `app/models/project.rb:481` |
| BR-PRJ-023 | Cha hiện tại luôn được giữ lại trong danh sách, dù người dùng không có `add_subprojects` trên nó, **trừ khi** danh sách đang rỗng. | `app/models/project.rb:484` |
| BR-PRJ-024 | Quyền chọn cha được kiểm tra khi tạo mới (kể cả không truyền `parent_id`) và khi sửa mà `parent_id` gửi lên khác giá trị hiện tại. Gửi lại đúng cha hiện tại không gây lỗi. | `app/models/project.rb:923` |
| BR-PRJ-025 | Hệ quả: người chỉ có `add_subprojects` mà tạo dự án không chỉ định cha thì nhận lỗi `invalid` trên `parent_id`, không phải 403. | `app/models/project.rb:926` |
| BR-PRJ-026 | **[QUIRK]** Người có quyền tạo dự án gốc gửi `parent_id` là một id không tồn tại, hoặc gửi `identifier` thay cho id: hệ thống qua được validation rồi lỗi 500. Bản mới nên trả 422 `invalid`. | `app/models/project.rb:924` |
| BR-PRJ-027 | Anh em cùng cha xếp theo `name` tăng dần theo cách so sánh của database. Trùng tên: dự án thêm sau đứng **trước**. Tạo mới, đổi tên hoặc đổi cha đều xếp lại vị trí. | `lib/redmine/nested_set/project_nested_set.rb:41` |
| BR-PRJ-028 | Cây lưu bằng một nested set chung cho mọi dự án: `lft < rgt`, con nằm trong khoảng của cha, dự án lá có `rgt - lft = 1`. Mọi thao tác thay đổi cây phải khóa toàn bộ bảng dự án và đọc lại `lft`/`rgt` trước khi tính. Phải có cách dựng lại cây từ `parent_id` và `name`. | `lib/redmine/nested_set/project_nested_set.rb:71` |
| BR-PRJ-029 | Đổi cha: tính lại thành viên kế thừa (BR-PRJ-092) và gỡ version không còn được chia sẻ khỏi issue (BR-PRJ-135). | `app/models/project.rb:94` |

### 4.3. Tạo và sửa

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-040 | Mở form và tạo dự án: cần `add_project` hoặc `add_subprojects` ở mức toàn cục (có ở bất kỳ dự án nào hoặc role builtin). Không đủ: 403 hoặc chuyển đến đăng nhập. | `app/controllers/projects_controller.rb:31` |
| BR-PRJ-041 | Sau khi tạo, nếu người tạo không phải admin: thêm họ làm thành viên với role mặc định = `setting.new_project_user_role_id` nếu là role thường hợp lệ, nếu không thì role thường đứng đầu theo `position`. | `app/models/project.rb:601` |
| BR-PRJ-042 | **[QUIRK]** Nếu dự án mới bật `inherit_members` và người tạo đã là thành viên của cha, họ đã có membership kế thừa nên bước BR-PRJ-041 thất bại âm thầm: họ chỉ có role kế thừa, không có role mặc định. | `app/models/project.rb:604` |
| BR-PRJ-043 | **[QUIRK]** Bước BR-PRJ-041 chạy sau khi dự án đã lưu, không cùng transaction. Hệ thống không có role thường nào thì dự án vẫn được tạo nhưng request lỗi. | `app/controllers/projects_controller.rb:110` |
| BR-PRJ-044 | Sửa dự án và mở trang cấu hình (tab `info`, `issues`) cần `edit_project`. Dự án closed: không sửa được, kể cả admin. | `lib/redmine/preparation.rb:40` |
| BR-PRJ-045 | Thuộc tính ai cũng gán được khi đã qua kiểm tra quyền tạo/sửa: `name`, `description`, `homepage`, `identifier`, custom field, `tracker_ids`, `issue_custom_field_ids`, `parent_id`, `default_version_id`, `default_issue_query_id`, `default_assigned_to_id`. | `app/models/project.rb:850` |
| BR-PRJ-046 | **[QUIRK]** Ba thuộc tính `default_*` không được validate ở server: chấp nhận version của dự án không liên quan, người không phải thành viên, query không công khai. Giao diện chỉ đưa ra: version `open` được chia sẻ cho dự án cộng version hiện tại; người gán được cộng giá trị hiện tại; `IssueQuery` công khai toàn cục hoặc của chính dự án. | `app/helpers/projects_helper.rb:108` |
| BR-PRJ-047 | `is_public` chỉ gán được khi có `select_project_publicity`; `enabled_module_names` khi có `select_project_modules`. Với dự án đã có: xét quyền trên dự án. Với dự án mới: admin luôn được, người khác xét **role mặc định** của BR-PRJ-041 (giao với OAuth scope nếu có). | `app/models/project.rb:864` |
| BR-PRJ-048 | `inherit_members` chỉ gán được khi có `manage_members` (cách xét như BR-PRJ-047) **và** dự án không có cha hoặc người dùng nhìn thấy cha. | `app/models/project.rb:896` |
| BR-PRJ-049 | Thuộc tính không được phép gán bị bỏ qua im lặng, không báo lỗi. | `lib/redmine/safe_attributes.rb:84` |
| BR-PRJ-050 | Sau khi tạo qua HTML: về trang cấu hình; nếu chọn "tạo và tiếp tục" thì mở form mới, giữ `parent_id`. API: 201 kèm dự án. Lỗi validation: hiện lại form, API trả 422. | `app/controllers/projects_controller.rb:114` |

### 4.4. Module, tracker, custom field

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-055 | Gán danh sách module là **thay thế toàn bộ**: giữ bản ghi của module đang bật, thêm module mới, xóa module không có trong danh sách. Phần tử rỗng bị bỏ qua. Giá trị null hoặc không phải mảng: tắt hết. | `app/models/project.rb:812` |
| BR-PRJ-056 | Bật module `wiki` khi dự án chưa có wiki: tạo wiki với trang bắt đầu `Wiki` (chưa tạo trang nào). Bật lại sau khi tắt: dùng lại wiki cũ. | `app/models/enabled_module.rb:32` |
| BR-PRJ-057 | Tắt module chỉ ẩn chức năng và chặn quyền, **không xóa dữ liệu**. Bật lại thì dữ liệu hiện lại. | `app/models/project.rb:774` |
| BR-PRJ-058 | **[QUIRK]** Tên module không được đối chiếu với danh sách module có thật; tên lạ vẫn được lưu và không có tác dụng. | `app/models/enabled_module.rb:24` |
| BR-PRJ-059 | Bỏ tracker khỏi dự án không đổi các issue đang dùng tracker đó. | `app/models/project.rb:39` |
| BR-PRJ-060 | Custom field áp dụng cho issue của dự án = field `is_for_all` hợp field được bật riêng cho dự án. Điều kiện thêm theo tracker xem [05-custom-fields.md](05-custom-fields.md). | `app/models/project.rb:663` |
| BR-PRJ-061 | Danh sách tracker gộp của dự án và con cháu: tracker của các dự án chưa archived có bật `issue_tracking`, không trùng, xếp theo `position`. | `app/models/project.rb:512` |

### 4.5. Đóng, lưu trữ, xóa

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-065 | Quyết định cho phép hành động theo trạng thái và module của dự án: xem BR-AUTH-001..003 trong [01-authorization.md](01-authorization.md). | `app/models/project.rb:774` |
| BR-PRJ-066 | **[QUIRK]** Dự án `status = 10` không có trong danh sách và tìm kiếm, nhưng mở trực tiếp bằng URL/API vẫn đọc được như dự án closed, cho đến khi job xóa xong. | `app/models/project.rb:779` |
| BR-PRJ-067 | Đóng (close): cần `close_project`. Dự án và mọi con cháu đang active chuyển sang closed. Con cháu archived hoặc chờ xóa không đổi. | `app/models/project.rb:466` |
| BR-PRJ-068 | Mở lại (reopen): cần `close_project`. Dự án và mọi con cháu closed chuyển sang active, kể cả con đã bị đóng riêng từ trước. | `app/models/project.rb:470` |
| BR-PRJ-069 | Mở lại một dự án con không kiểm tra cha: con active dưới cha closed là hợp lệ. | `app/models/project.rb:470` |
| BR-PRJ-070 | Lưu trữ (archive): chỉ admin. Bị từ chối nếu có issue thuộc dự án **ngoài** cây con đang gắn version của dự án hoặc của con cháu. Lỗi `error_can_not_archive_project`; API trả 422. | `app/models/project.rb:439` |
| BR-PRJ-071 | Lưu trữ chuyển dự án và **toàn bộ** con cháu sang archived, bất kể trạng thái cũ. Trạng thái cũ không được ghi nhớ. | `app/models/project.rb:1365` |
| BR-PRJ-072 | Bỏ lưu trữ (unarchive): chỉ admin. Chuyển dự án và các tổ tiên đang archived sang active; nếu có bất kỳ tổ tiên nào closed thì tất cả chuyển sang closed. Con cháu **không** được bỏ lưu trữ theo. | `app/models/project.rb:460` |
| BR-PRJ-073 | Bỏ lưu trữ một dự án đang active không làm gì và vẫn báo thành công. | `app/controllers/projects_controller.rb:255` |
| BR-PRJ-074 | **[QUIRK]** Server không chặn archive một dự án đang chờ xóa: `status` bị ghi đè thành 9 nhưng job xóa vẫn chạy. Giao diện ẩn nút này. | `app/models/project.rb:439` |
| BR-PRJ-075 | Xóa: admin xóa được mọi dự án, kể cả archived. Người khác cần `delete_project` **và** dự án không có con. Dự án closed vẫn xóa được. Không đủ điều kiện: 403. | `app/models/project.rb:792` |
| BR-PRJ-076 | Xóa qua HTML phải nhập đúng `identifier` vào ô xác nhận; thiếu hoặc sai thì hiện trang xác nhận kèm tên các dự án con cháu. API không cần xác nhận. | `app/controllers/projects_controller.rb:301` |
| BR-PRJ-077 | Khi xác nhận: đánh dấu `status = 10` cho dự án và mọi con cháu trong một transaction có khóa cây và đọc lại vị trí, rồi đưa việc xóa vào hàng đợi. Phản hồi trả về ngay (API 204), dữ liệu bị xóa sau. | `app/models/project.rb:423` |
| BR-PRJ-078 | Xóa hàng loạt: chỉ admin. Bỏ qua dự án đã `status = 10`; không còn dự án nào thì 404. Phải gõ đúng chữ `general_text_Yes` theo ngôn ngữ hiện tại (`Yes`, tiếng Việt là `Có`). | `app/controllers/projects_controller.rb:318` |
| BR-PRJ-079 | Job xóa kiểm tra lại trước khi xóa: người yêu cầu phải còn active; dự án còn tồn tại; người đó vẫn còn quyền xóa. Job hàng loạt còn yêu cầu người đó vẫn là admin. Không đạt: ghi log và dừng, không gửi email. | `app/jobs/destroy_project_job.rb:11` |
| BR-PRJ-080 | Kết thúc job: gửi email bảo mật cho người yêu cầu, báo thành công (nội dung khác nhau khi có dự án con) hoặc thất bại, theo ngôn ngữ của họ. | `app/jobs/destroy_project_job.rb:53` |
| BR-PRJ-081 | **[QUIRK]** Job dừng hoặc lỗi thì dự án kẹt ở `status = 10`; không có chức năng khôi phục, chỉ có thể yêu cầu xóa lại từng dự án. | `app/jobs/destroy_project_job.rb:45` |
| BR-PRJ-082 | Xóa một dự án và xóa hàng loạt phải qua sudo mode (trừ API). | `app/controllers/projects_controller.rb:35` |

### 4.6. Thành viên và role

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-085 | Mỗi principal có tối đa một membership trong một dự án (`taken` trên `user_id`). Phải có principal (`blank`) và ít nhất một role (`empty` trên `role`). | `app/models/member.rb:27` |
| BR-PRJ-086 | Chỉ gán được role thường (`builtin = 0`); role builtin: `invalid`. | `app/models/member_role.rb:32` |
| BR-PRJ-087 | Thêm, sửa, xóa thành viên trong dự án: cần `manage_members`, dự án active. Role gán được giới hạn theo BR-AUTH-080..082. Role ngoài phạm vi bị bỏ qua im lặng; nếu không còn role nào thì lỗi "Role cannot be empty". | `app/models/member.rb:122` |
| BR-PRJ-088 | Gán role cho **group**: mỗi user của group nhận một dòng `member_roles` cùng role, `inherited_from` trỏ về dòng của group. User chưa có membership thì được tạo. | `app/models/member_role.rb:60` |
| BR-PRJ-089 | Gán role trong dự án có con: mỗi dự án con **trực tiếp** có `inherit_members` nhận một dòng kế thừa cho cùng principal; việc này lặp lại xuống các cấp dưới. Con không kế thừa thì dừng nhánh đó. | `app/models/member_role.rb:70` |
| BR-PRJ-090 | Thêm user vào group: với mọi dự án group có role, user nhận dòng kế thừa tương ứng. Gỡ user khỏi group: xóa mọi dòng kế thừa từ group đó. | `app/models/group.rb:74` |
| BR-PRJ-091 | Bật `inherit_members`: chép mọi dòng role của cha (kể cả dòng cha đang kế thừa) thành dòng kế thừa ở con, gộp với membership sẵn có. Tắt: xóa các dòng kế thừa từ dự án khác; dòng kế thừa từ group ngay trong dự án được giữ. | `app/models/project.rb:1067` |
| BR-PRJ-092 | Đổi cha: xóa hết dòng kế thừa từ cha cũ, rồi nếu `inherit_members` bật và có cha mới thì chép từ cha mới. | `app/models/project.rb:99` |
| BR-PRJ-093 | Xóa một dòng role: xóa mọi dòng có `inherited_from` trỏ tới nó (đệ quy). Membership không còn role nào thì tự bị xóa, kèm tác động BR-PRJ-098. | `app/models/member_role.rb:54` |
| BR-PRJ-094 | Sửa danh sách role của member: dòng kế thừa luôn được giữ. Role mới được thêm trước, role bị bỏ xóa sau, nên đổi hẳn sang role khác không làm mất membership. | `app/models/member.rb:86` |
| BR-PRJ-095 | **[QUIRK]** Role vừa gán trực tiếp vừa kế thừa thì không gỡ được dòng trực tiếp bằng cách sửa danh sách role, và role đang kế thừa thì không gán trực tiếp thêm được. | `app/models/member.rb:89` |
| BR-PRJ-096 | **[QUIRK]** Sửa member với danh sách role rỗng (hoặc chỉ gồm role không được phép gán): membership bị **xóa ngay**, nhưng API vẫn trả 422 "Role cannot be empty". Bản mới nên chọn một trong hai. | `app/controllers/members_controller.rb:104` |
| BR-PRJ-097 | Xóa được member khi **không** có dòng role kế thừa nào và mọi role của họ nằm trong tập người xóa quản lý được. Không đạt: HTML không làm gì, API trả 422. Quy tắc áp dụng cả với admin. | `app/models/member.rb:159` |
| BR-PRJ-098 | Khi membership bị xóa: category của dự án đang gán người đó được đặt `assigned_to_id = null`; `default_assigned_to_id` của dự án được đặt null nếu là người đó. | `app/models/member.rb:183` |
| BR-PRJ-099 | Xóa membership **không** đổi issue đang giao, watcher, time entry hay query. Watcher không còn quyền xem chỉ bị dọn bởi tác vụ `redmine:watchers:prune`. | `app/models/member.rb:31` |
| BR-PRJ-100 | Thêm nhiều người một lần: tất cả hoặc không ai. Một người không hợp lệ (ví dụ đã là thành viên) thì không ai được thêm. | `app/controllers/members_controller.rb:80` |
| BR-PRJ-101 | **[QUIRK]** API thêm nhiều người chỉ xét bản ghi đầu tiên khi trả lời: người đầu hợp lệ nhưng người sau lỗi thì trả 500 thay vì 422. | `app/controllers/members_controller.rb:90` |
| BR-PRJ-102 | Danh sách thành viên: người có `manage_members` thấy cả thành viên bị khóa và lọc được theo trạng thái; người khác chỉ thấy thành viên active. Lọc thêm theo tên và theo role (trực tiếp hoặc kế thừa). API `memberships` luôn trả tất cả, kể cả người bị khóa. | `app/helpers/members_helper.rb:61` |
| BR-PRJ-103 | Xuất CSV thành viên cần `manage_members`, mỗi cặp (thành viên, role) một dòng: tên, loại, role, dự án. | `app/controllers/members_controller.rb:47` |
| BR-PRJ-104 | Danh sách người để thêm: principal active, người dùng nhìn thấy, chưa là thành viên, 100 mỗi trang. **[QUIRK]** Server không kiểm tra lại điều kiện này với id gửi lên. | `app/helpers/members_helper.rb:21` |
| BR-PRJ-105 | Admin quản lý membership từ trang user/group: chọn nhiều dự án **active** và nhiều role một lần. Dự án đã là thành viên thì **cộng thêm** role. Mỗi dự án lưu độc lập. | `app/models/member.rb:226` |
| BR-PRJ-106 | Người gán được issue của dự án: thành viên active có ít nhất một role `assignable`, là user, hoặc group khi bật `setting.issue_group_assignment`. Có tracker cụ thể thì role đó còn phải có `view_issues` với tracker này. | `app/models/project.rb:625` |
| BR-PRJ-107 | Người bị khóa vẫn giữ membership; các danh sách `members`, `users`, `principals` của dự án chỉ gồm người active. | `app/models/project.rb:35` |
| BR-PRJ-108 | Thêm, sửa, xóa thành viên từ dự án phải qua sudo mode (trừ API). **[QUIRK]** Cùng thao tác từ trang user/group của admin thì không yêu cầu. | `app/controllers/members_controller.rb:31` |

### 4.7. Version

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-120 | Xem version và roadmap: `view_issues`. Tạo, sửa, đóng hàng loạt, xóa: `manage_versions` trên dự án **sở hữu** version. | `lib/redmine/preparation.rb:47` |
| BR-PRJ-121 | `name` bắt buộc, tối đa 60, duy nhất trong dự án, phân biệt hoa thường. | `app/models/version.rb:149` |
| BR-PRJ-122 | `status` và `sharing` phải thuộc danh sách (`inclusion`); `effective_date` phải là ngày hợp lệ (`not_a_date`). | `app/models/version.rb:153` |
| BR-PRJ-123 | Tạo version với `default_project_version = 1`: đặt làm `default_version_id` của dự án sau khi lưu. Gửi giá trị khác không gỡ mặc định hiện có. | `app/models/version.rb:440` |
| BR-PRJ-124 | Phạm vi chia sẻ quyết định dự án nào dùng được version, xem bảng 5.3. Dự án sở hữu luôn dùng được version của mình. | `app/models/project.rb:556` |
| BR-PRJ-125 | Version thuộc dự án archived không được chia sẻ ra ngoài. Dự án mới chưa lưu chỉ thấy version `system`. | `app/models/project.rb:557` |
| BR-PRJ-126 | `sharing = system`: chỉ admin đặt được. `hierarchy`, `tree`: cần `manage_versions` trên dự án **gốc** của cây. `none`, `descendants`: ai sửa được version đều đặt được. Giá trị hiện tại luôn được giữ. Giá trị không được phép bị bỏ qua im lặng. | `app/models/version.rb:386` |
| BR-PRJ-127 | Xóa được khi: không có issue nào gắn (kể cả issue người xóa không nhìn thấy), không có custom field kiểu `version` nào đang chứa nó, và không có file đính kèm. Không đạt: báo `notice_unable_delete_version`, API trả 422. | `app/models/version.rb:411` |
| BR-PRJ-128 | Xóa version: mọi dự án đang dùng nó làm mặc định được đặt `default_version_id = null`. | `app/models/version.rb:451` |
| BR-PRJ-129 | *Completed*: `status = closed`, hoặc `effective_date` **trước** hôm nay và không còn issue mở. Đến hạn hôm nay thì chưa completed. "Hôm nay" theo múi giờ của người dùng hiện tại. | `app/models/version.rb:279` |
| BR-PRJ-130 | "Close completed versions": đóng các version `open`/`locked` **của chính dự án** (không gồm version được chia sẻ) đang completed. | `app/models/project.rb:534` |
| BR-PRJ-131 | *Overdue*: `effective_date` trước hôm nay và còn issue mở. | `app/models/version.rb:303` |
| BR-PRJ-132 | Ngày bắt đầu của version là `start_date` nhỏ nhất của các issue gắn nó. *Behind schedule* xem 5.4. | `app/models/version.rb:241` |
| BR-PRJ-133 | Tiến độ (`completed_percent`, `closed_percent`) tính theo 5.4. Trang version và roadmap chỉ tính trên issue **người xem nhìn thấy**. | `app/models/version.rb:47` |
| BR-PRJ-134 | Thu hẹp `sharing` (theo thứ tự `none < descendants < hierarchy < tree < system`): gỡ version khỏi các issue thuộc dự án không còn dùng được nó, có ghi journal. Mở rộng thì không làm gì. | `app/models/version.rb:430` |
| BR-PRJ-135 | Đổi cha của dự án: xét lại các issue gắn version **khác dự án** (trừ version `system`), khi issue hoặc version nằm trong cây vừa chuyển; không còn được chia sẻ thì gỡ, có ghi journal. | `app/models/issue.rb:1569` |
| BR-PRJ-136 | **[QUIRK]** Hai rule trên không xét `default_version_id` của dự án, nên dự án có thể giữ version mặc định không còn dùng được. Khi tạo issue, giá trị đó bị bỏ qua. | `app/models/issue.rb:470` |
| BR-PRJ-137 | Thứ tự version: có ngày trước, không ngày sau; theo `effective_date`, rồi `name`, rồi `id`. Khi xếp theo trạng thái: `open`, `locked`, `closed`. | `app/models/version.rb:338` |
| BR-PRJ-138 | Tổng giờ ước lượng = tổng `estimated_hours`; giờ còn lại = tổng `estimated_hours * (100 - done_ratio) / 100` của các issue gắn version, null coi là 0. | `app/models/version.rb:23` |
| BR-PRJ-139 | Giờ đã ghi = tổng time entry của các issue gắn version, **không** lọc theo quyền xem. HTML chỉ hiện khi người xem thấy mọi time entry; **[QUIRK]** API hiện khi chỉ cần có `view_time_entries`. | `app/models/version.rb:266` |

### 4.8. Category của issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-150 | Tạo, sửa, xóa: `manage_categories`. Xem qua API: `view_issues` hoặc `manage_categories`. | `lib/redmine/preparation.rb:88` |
| BR-PRJ-151 | `name` bắt buộc, tối đa 60, duy nhất trong dự án, phân biệt hoa thường. | `app/models/issue_category.rb:26` |
| BR-PRJ-152 | **[QUIRK]** `assigned_to_id` không được kiểm tra ở server; chấp nhận cả người không phải thành viên. | `app/models/issue_category.rb:30` |
| BR-PRJ-153 | Xóa category chưa dùng: xóa ngay. Đang dùng, qua HTML: hỏi chọn "bỏ category khỏi issue" (`todo=nullify`) hoặc "chuyển sang category khác" (`todo=reassign`). | `app/controllers/issue_categories_controller.rb:99` |
| BR-PRJ-154 | Xóa qua API: không hỏi, xóa ngay; `reassign_to_id` là tùy chọn. | `app/controllers/issue_categories_controller.rb:101` |
| BR-PRJ-155 | Category đích phải cùng dự án. Không tìm thấy: issue bị bỏ category, không báo lỗi. | `app/models/issue_category.rb:38` |
| BR-PRJ-156 | Chuyển hoặc bỏ category khi xóa cập nhật thẳng dữ liệu: không ghi journal, không gửi email, không đổi `updated_on` của issue. | `app/models/issue_category.rb:40` |

### 4.9. Enumeration

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-160 | Quản lý enumeration hệ thống: chỉ admin, chỉ qua HTML. API chỉ đọc theo `type`, dành cho mọi người gọi API, trả cả mục không active; `type` sai: 404. | `app/controllers/enumerations_controller.rb:24` |
| BR-PRJ-161 | `name` bắt buộc, tối đa 30, duy nhất trong cùng `type` và cùng `project_id`, phân biệt hoa thường. | `app/models/enumeration.rb:35` |
| BR-PRJ-162 | Mỗi `type` có tối đa một mặc định. Đặt `is_default` cho mục này thì bỏ mặc định của mọi mục cùng `type`, kể cả bản riêng của dự án. Được phép không có mặc định. | `app/models/enumeration.rb:62` |
| BR-PRJ-163 | Mục không active vẫn có thể là mặc định và vẫn giữ trên dữ liệu cũ; chỉ không đưa ra để chọn mới. | `app/models/enumeration.rb:45` |
| BR-PRJ-164 | Xóa mục chưa dùng: xóa ngay. Đang dùng: phải chọn mục thay thế cùng `type`; thiếu hoặc không tìm thấy thì hiện lại trang hỏi. | `app/controllers/enumerations_controller.rb:78` |
| BR-PRJ-165 | Chuyển sang mục thay thế cập nhật thẳng dữ liệu (issue, time entry, document), không ghi journal, không gửi email. | `app/models/issue_priority.rb:41` |
| BR-PRJ-166 | Xóa mục cha thì xóa các bản ghi đè con. Time entry của con cũng được chuyển sang mục thay thế. | `app/models/time_entry_activity.rb:48` |
| BR-PRJ-167 | Tên của mục hệ thống đổi: bản ghi đè nào đang có tên trùng tên cũ thì đổi theo; đã đặt tên khác thì giữ nguyên. | `app/models/enumeration.rb:143` |
| BR-PRJ-168 | Bản ghi đè luôn cùng `position` với mục cha; xóa bản ghi đè không dồn vị trí. | `app/models/enumeration.rb:160` |
| BR-PRJ-169 | `position_name` của priority dùng để tô màu, tính lại khi `position`, `active` hoặc `is_default` đổi và khi xóa, theo 5.5. | `app/models/issue_priority.rb:76` |
| BR-PRJ-170 | **[QUIRK]** Priority bị tắt giữ nguyên `position_name` cũ. Priority mặc định đang tắt vẫn làm mốc, nên có thể không mục active nào mang tên `default`. | `app/models/issue_priority.rb:77` |
| BR-PRJ-171 | Priority mặc định, nếu không có thì mục đứng giữa các mục active (chỉ số `(n-1)/2` làm tròn xuống). "Cao"/"thấp" là so `position` với mục này. | `app/models/issue_priority.rb:55` |
| BR-PRJ-172 | `DocumentCategory` mặc định, nếu không có thì mục đầu tiên theo `position`. | `app/models/document_category.rb:37` |
| BR-PRJ-173 | **[QUIRK]** Xóa activity không dọn `roles.default_time_entry_activity_id` đang trỏ tới nó; giá trị treo này bị bỏ qua khi tính mặc định. | `app/models/role.rb:63` |

### 4.10. Activity riêng theo dự án

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-180 | Sửa tập activity của dự án: `manage_project_activities` (module `time_tracking`). | `lib/redmine/preparation.rb:100` |
| BR-PRJ-181 | Activity của dự án = mục hệ thống chưa bị dự án ghi đè, cộng mục riêng của dự án; mặc định chỉ lấy mục active. Bản ghi đè không active nghĩa là tắt activity đó trong dự án. | `app/models/project.rb:275` |
| BR-PRJ-182 | Lưu form: mục hệ thống chỉ được tạo bản ghi đè khi `active` hoặc giá trị custom field **khác** mục hệ thống. `name` và `position` lấy từ mục hệ thống. | `app/models/project.rb:315` |
| BR-PRJ-183 | Khi tạo bản ghi đè, mọi time entry **của dự án** đang dùng mục hệ thống được chuyển sang bản ghi đè. | `app/models/project.rb:325` |
| BR-PRJ-184 | Cả form là một transaction: một mục tạo lỗi thì hủy toàn bộ và không hiện thông báo thành công. | `app/models/project.rb:290` |
| BR-PRJ-185 | Bản ghi đè đã có được sửa tại chỗ; không tự xóa dù trở lại giống mục hệ thống. | `app/models/project.rb:306` |
| BR-PRJ-186 | "Reset": xóa mọi activity riêng của dự án, chuyển time entry về mục hệ thống tương ứng. | `app/controllers/project_enumerations_controller.rb:32` |

### 4.11. Bookmark, dự án gần đây, danh sách, trang tổng quan

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-190 | Người đã đăng nhập nhìn thấy dự án thì đánh dấu/bỏ đánh dấu được. Lưu trong preference của user: chuỗi id cách nhau dấu phẩy, không trùng. | `lib/redmine/project_jump_box.rb:54` |
| BR-PRJ-191 | Sau mỗi request có ngữ cảnh dự án mà người đăng nhập xem được: đưa dự án lên đầu danh sách gần đây, trừ khi đã đánh dấu. Giữ tối đa `recently_used_projects` mục (preference, mặc định 3). | `app/controllers/application_controller.rb:497` |
| BR-PRJ-192 | Đánh dấu một dự án thì bỏ nó khỏi danh sách gần đây. | `lib/redmine/project_jump_box.rb:55` |
| BR-PRJ-193 | Ô chuyển dự án hiện ba nhóm: đã đánh dấu, gần đây (mới nhất trước), dự án active của tôi. Hai nhóm đầu lọc theo dự án còn nhìn thấy. | `app/helpers/application_helper.rb:584` |
| BR-PRJ-194 | Gõ tìm trong ô: mọi dự án nhìn thấy có `identifier` hoặc `name` chứa chuỗi, không phân biệt hoa thường, ký tự đại diện được thoát. Để trống: dự án tôi là thành viên. | `app/controllers/projects_controller.rb:85` |
| BR-PRJ-195 | Danh sách dự án chỉ gồm dự án nhìn thấy, bộ lọc mặc định `status = 1`, áp dụng **cả với API**. API muốn lấy cả dự án closed phải truyền `status=*` hoặc `status=5`. | `app/models/project_query.rb:61` |
| BR-PRJ-196 | Query mặc định của danh sách (HTML): preference của user nếu nhìn thấy query đó, rồi `setting.default_project_query` nếu query công khai. API bỏ qua query mặc định. | `app/models/project_query.rb:49` |
| BR-PRJ-197 | Kiểu hiển thị `board` hoặc `list` theo `setting.project_list_display_type`; `board` không phân trang. | `app/controllers/projects_controller.rb:60` |
| BR-PRJ-198 | Danh sách admin gồm mọi trạng thái và lọc được theo cả `9` và `10`; mặc định vẫn chỉ hiện active. | `app/models/project_admin_query.rb:52` |
| BR-PRJ-199 | Trang tổng quan hiện: mô tả, homepage, custom field nhìn thấy; số issue mở/đóng/tổng theo tracker; tổng giờ; 5 news mới nhất; thành viên active theo role; dự án con trực tiếp nhìn thấy. | `app/controllers/projects_controller.rb:170` |
| BR-PRJ-200 | Số liệu issue và giờ gộp dự án con khi `setting.display_subprojects_issues` bật. Tổng giờ ước lượng và đã ghi chỉ hiện khi người xem thấy mọi time entry của dự án. | `app/controllers/projects_controller.rb:181` |
| BR-PRJ-201 | Tiến độ dự án = trung bình cộng `completed_percent` của các version thuộc dự án; không có version: 100. Gộp con: trung bình các dự án trong cây. | `app/models/project.rb:754` |
| BR-PRJ-202 | Ngày bắt đầu/kết thúc dự án: nhỏ nhất/lớn nhất trong ngày của issue thuộc dự án, `effective_date` của version dùng được, và ngày của các issue gắn những version đó. Quá hạn khi dự án active và ngày kết thúc trước hôm nay. | `app/models/project.rb:729` |

### 4.12. Tab trong trang cấu hình dự án

Mỗi tab hiện khi có permission tương ứng; vào được trang khi có ít nhất một permission trong bảng (`app/helpers/projects_helper.rb:21`).

| Tab | Permission | Nội dung |
|---|---|---|
| `info` | `edit_project` | Thuộc tính chung, module |
| `members` | `manage_members` | Thành viên |
| `issues` | `edit_project` và module `issue_tracking` | Tracker, custom field, ba giá trị mặc định |
| `versions` | `manage_versions` | Version dùng được, lọc theo `status` (mặc định `open`) và tên. Chỉ sửa/xóa được version của chính dự án |
| `categories` | `manage_categories` | Category |
| `repositories` | `manage_repository` | Repository |
| `boards` | `manage_boards` | Forum |
| `activities` | `manage_project_activities` | Activity riêng |

## 5. Thuật toán

### 5.1. Identifier kế tiếp

Lấy `identifier` của dự án có `id` lớn nhất (không xét trạng thái) rồi tăng một đơn vị theo kiểu "chuỗi kế tiếp":

```text
next(s):                            // chỉ xét ký tự chữ-số [a-z0-9], ký tự khác giữ nguyên
  đi từ phải sang trái; last = null; gap = false
  for mỗi ký tự ch tại vị trí i:
    if ch không phải chữ-số: gap = true nếu last != null; bỏ qua
    if last != null và gap và (một trong hai ch, s[last] là chữ số, cái kia là chữ cái): dừng vòng lặp
    gap = false; last = i
    '0'..'8' và 'a'..'y': tăng 1, return s
    '9' -> '0', 'z' -> 'a', rồi nhớ sang ký tự tiếp theo bên trái
  // vẫn còn nhớ
  chèn '1' (nếu s[last] là chữ số) hoặc 'a' (nếu là chữ cái) ngay trước vị trí last
```

Giá trị đã chạy thử trên hệ thống gốc:

| Vào | Ra | Vào | Ra |
|---|---|---|---|
| `project-1` | `project-2` | `zz` | `aaa` |
| `foo-9` | `foo-10` | `z9` | `aa0` |
| `ab_12` | `ab_13` | `9z` | `10a` |
| `a99` | `b00` | `foo-z` | `fop-a` |
| `az` | `ba` | `a-b-` | `a-c-` |

Kết quả chỉ là giá trị điền sẵn. Nếu trùng `identifier` đã có thì validation báo `taken`; hệ thống không tự tìm giá trị trống tiếp theo.

### 5.2. Kế thừa role

```text
onCreateMemberRole(mr):
  m = mr.member
  if mr.inherited_from is null and m.principal là Group:
    for user in m.principal.users:
      addInherited(m.project, user, mr)
  for child in m.project.children where child.inherit_members:
    addInherited(child, m.principal, mr)

addInherited(project, principal, source):
  member = tìm hoặc tạo Member(project, principal)
  tạo MemberRole(member, role = source.role, inherited_from = source.id)
  // lại kích hoạt onCreateMemberRole, nên lan xuống các cấp dưới

onDeleteMemberRole(mr):
  if member không còn role nào và việc xóa không xuất phát từ xóa member:
    xóa member                       // kèm BR-PRJ-098
  xóa mọi MemberRole có inherited_from = mr.id   // đệ quy

setRoles(member, roleIds, actor):    // sửa từ trang thành viên của dự án
  editable = các role actor được quản lý trong dự án (BR-AUTH-080..081)
  target   = (role hiện có - editable) + (roleIds giao editable) + (role đang kế thừa)
  thêm role trong target mà member chưa có (inherited_from = null)
  xóa các dòng có role không nằm trong target
```

Lưu ý: với group trong dự án cha, user ở dự án con nhận role qua dòng của **chính user** ở dự án cha, không qua dòng kế thừa của group ở dự án con (vì dòng của group ở con đã có `inherited_from`). Nếu user được thêm vào group sau đó, họ nhận cả hai đường nên có hai dòng trùng role; kết quả quyền không đổi.

### 5.3. Phạm vi chia sẻ version

Cho cây: `R` là gốc, có con `A` và `B`; `A` có con `A1`; `X` là gốc của cây khác. Version thuộc `A`:

| `sharing` | R | A | A1 | B | X |
|---|---|---|---|---|---|
| `none` | | có | | | |
| `descendants` | | có | có | | |
| `hierarchy` | có | có | có | | |
| `tree` | có | có | có | có | |
| `system` | có | có | có | có | có |

```text
versionUsableIn(version, project):
  owner = version.project
  if owner == project: return true
  if owner.status == 9: return false
  switch version.sharing:
    system:      return true
    tree:        return owner.root == project.root
    hierarchy:   return owner là tổ tiên hoặc con cháu của project
    descendants: return owner là tổ tiên của project
    none:        return false
```

### 5.4. Tiến độ version

```text
total(issue)  = issue là lá ? issue.estimated_hours
                            : tổng estimated_hours của nó và con cháu mà người xem nhìn thấy
issues        = các issue gắn trực tiếp version (trang version: chỉ issue nhìn thấy)
n             = số issue
avg           = trung bình total(i) của các i có total(i) > 0;  không có issue nào như vậy: 1
weight(i)     = total(i) > 0 ? total(i) : avg

closed_percent:
  if n == 0: 0
  if không còn issue mở: 100
  return Σ(i đã đóng) weight(i) * 100 / (avg * n)

completed_percent:
  if n == 0: 0
  if không còn issue mở: 100
  return closed_percent + Σ(i đang mở) weight(i) * done_ratio(i) / (avg * n)

behind_schedule:
  if effective_date null, hoặc không issue nào có start_date, hoặc completed_percent == 100: false
  days      = effective_date - start_date + 1
  done_date = start_date + floor(days * completed_percent / 100)
  return done_date <= hôm nay
```

- Issue đã đóng luôn tính 100%, bất kể `done_ratio`.
- `done_ratio` null tính là 0. `estimated_hours = 0` coi như chưa ước lượng.
- Issue cha và issue con cùng gắn version thì giờ của con được tính ở cả hai.
- Giao diện hiển thị phần nguyên (cắt bỏ phần thập phân).

### 5.5. Tên vị trí của priority

```text
list = các priority active, xếp theo position; n = số phần tử
base = position của priority mặc định, nếu không có thì của list[(n-1)/2]
for i, p in list (i từ 0):
  if p.position == base: "default"
  if p.position <  base: i == 0     ? "lowest"  : "low"  + (i + 1)
  if p.position >  base: i == n - 1 ? "highest" : "high" + (n - i)
```

Với dữ liệu mặc định: Low `lowest`, Normal `default`, High `high3`, Urgent `high2`, Immediate `highest`.

### 5.6. Danh sách có thứ tự (`position`)

Quy tắc chung cho role, tracker, issue status, custom field, forum, enumeration (`lib/redmine/acts/positioned.rb:27`). Mỗi loại có *phạm vi danh sách* riêng; với enumeration là cùng `type`, `project_id`, `parent_id`.

```text
tạo, không truyền position:  position = max(position trong phạm vi) + 1
tạo, có position:            các mục có position >= giá trị đó +1
đổi position từ a sang b:    các mục nằm giữa a và b dịch 1 về phía a
                             nếu số mục bị dịch != |a - b| (danh sách có lỗ/trùng):
                               đánh số lại 1..n theo (position, id)
đổi phạm vi:                 rút khỏi danh sách cũ, chèn vào danh sách mới
xóa:                         các mục đứng sau -1
```

### 5.7. Activity mặc định khi ghi thời gian

```text
defaultActivity(user, project):
  avail = project ? activity active của dự án (BR-PRJ-181) : activity hệ thống active
  if avail rỗng: null
  if avail có đúng 1: trả về mục đó
  if user và project:
    if user là thành viên:
      for role của user theo position, có default_time_entry_activity_id:
        nếu có a trong avail với a.id == id hoặc a.parent_id == id: return a
    d = activity mặc định của hệ thống, hoặc bản ghi đè của nó trong dự án
    nếu khớp trong avail: return
  nếu activity mặc định hệ thống (hoặc bản ghi đè của nó) có trong avail: return
  return null
```

Nguồn: `app/models/time_entry_activity.rb:60`.

### 5.8. Chuyển activity giữa các dự án

Khi time entry sang dự án khác: lấy mục hệ thống gốc của activity (`parent_id` nếu có, không thì chính nó), rồi dùng bản ghi đè của dự án đích nếu có, không thì dùng mục hệ thống. Id không tồn tại thì giữ nguyên (`app/models/time_entry_activity.rb:97`).

### 5.9. Sao chép dự án

Chỉ admin, chỉ qua HTML (`app/controllers/projects_controller.rb:141`). Gồm hai bước tách biệt:

**Bước 1, mở form.** Điền sẵn từ dự án nguồn mọi thuộc tính trừ `id`, `name`, `identifier`, `status`, `parent_id`, `lft`, `rgt`; kèm module, tracker, giá trị custom field, custom field của issue. `identifier` điền theo 5.1 nếu `setting.sequential_project_identifiers` bật (`app/models/project.rb:998`).

**Bước 2, gửi form.** Dự án mới chỉ lấy giá trị **từ form**, không đọc lại thuộc tính của nguồn. Vì vậy `default_version_id` và `default_assigned_to_id` không được chép (form không có hai trường này).

```text
copyProject(source, form, only):
  parts = [members, wiki, versions, issue_categories, issues, queries, boards, documents]
  if only được truyền: parts = các mục của parts có trong only    // giữ nguyên thứ tự trên
  transaction:
    if lưu dự án mới thất bại: return false        // hiện lại form kèm lỗi
    chép mọi file của trang Files (attachment của dự án)          // luôn chép, không phụ thuộc only
    for part in parts: copy(part)
    lưu lại dự án; return kết quả
```

Thứ tự quan trọng: `versions` và `issue_categories` phải có trước `issues`, vì issue tìm bản sao của chúng theo tên.

| Phần | Chép | Không chép hoặc thay đổi |
|---|---|---|
| `members` | Membership có ít nhất một role gán trực tiếp, chỉ các role đó, kèm `mail_notification`; user trước, group sau. Role từ group sinh lại từ group | Role kế thừa. Principal đã có membership ở dự án mới (do kế thừa từ cha) thì bỏ qua, role riêng bị mất |
| `wiki` | Wiki, các trang có nội dung, trạng thái khóa, cây trang, file đính kèm, tác giả nội dung. Chép cả khi module `wiki` tắt | Chỉ phiên bản hiện hành, thành phiên bản 1; trang không có nội dung; redirect |
| `versions` | Mọi thuộc tính (gồm `status`, `sharing`), file đính kèm | **[QUIRK]** Giá trị custom field không được chép |
| `issue_categories` | Tên và `assigned_to_id` | |
| `issues` | Mọi issue kể cả đã đóng, theo thứ tự cha trước con; giữ status, `done_ratio`, tracker, priority, custom field, file đính kèm, watcher active | `author` = người sao chép (có thể tự thành watcher theo tùy chọn auto-watch của họ); ngày tạo là hiện tại; journal và time entry không chép. Quy tắc ánh xạ ở dưới |
| `queries` | Mọi query của dự án, giữ chủ sở hữu, mức hiển thị, role, sắp xếp. Nếu query mặc định của nguồn là query **của dự án nguồn** thì bản sao thành query mặc định | **[QUIRK]** Nguồn dùng query toàn cục làm mặc định thì không được giữ |
| `boards` | Tên, mô tả, vị trí | Không chép bài viết. **[QUIRK]** Forum con không chép được vì `parent_id` còn trỏ về forum của nguồn |
| `documents` | Mọi thuộc tính (giữ `created_on` gốc), file đính kèm | **[QUIRK]** Giá trị custom field không được chép |

Không bao giờ chép: news, repository, activity riêng, webhook, bookmark, dự án con.

Ánh xạ khi chép issue:

```text
copyIssues(source, dest):
  tạm mở (open) mọi version locked/closed của dest; khôi phục status sau khi chép xong
  for issue in source.issues theo (root_id, lft):
    new = bản sao của issue; new.project = dest
    tracker:    không có trong dest -> tracker đầu tiên của dest
    assignee:   không gán được trong dest -> bỏ trống
    version:    của source -> version cùng tên của dest, không có thì bỏ trống
                của dự án khác -> giữ nếu còn được chia sẻ cho dest, không thì bỏ trống
    category:   category cùng tên của dest, không có thì bỏ trống
    custom field kiểu version: đổi sang version cùng tên như trên; giá trị không ánh xạ được bị bỏ
    parent:     bản sao của issue cha, nếu cha đã được chép; không thì là issue gốc
    lưu; lỗi validation -> ghi log, bỏ qua issue này
  for issue đã chép, for mỗi relation (hai chiều):
    đầu kia cũng được chép -> nối tới bản sao
    đầu kia ở ngoài -> nối tới issue gốc nếu setting.cross_project_issue_relations bật, không thì bỏ
```

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-210 | Danh sách phần cần chép không được truyền: chép tất cả. Truyền danh sách chỉ có giá trị rỗng: không chép phần nào, trừ file của dự án. | `app/models/project.rb:973` |
| BR-PRJ-211 | Email phát sinh khi sao chép chỉ được gửi khi người dùng chọn `notifications = 1`. | `app/controllers/projects_controller.rb:149` |
| BR-PRJ-212 | **[QUIRK]** Có phần con không lưu được (tracker không có, custom field bắt buộc của version, forum con, thành viên trùng...): dự án vẫn được tạo, phần lỗi bị thiếu, người dùng được đưa đến trang cấu hình **không** kèm thông báo thành công hay lỗi. | `app/controllers/projects_controller.rb:155` |
| BR-PRJ-213 | Issue được ánh xạ version và category theo **tên**, không theo id. | `app/models/project.rb:1200` |
| BR-PRJ-214 | Issue gắn version `locked`/`closed` vẫn giữ được version tương ứng sau khi chép. | `app/models/project.rb:1181` |
| BR-PRJ-215 | Dự án nguồn không tồn tại: 404. Nguồn ở trạng thái nào cũng chép được; dự án mới luôn active. | `app/controllers/projects_controller.rb:144` |

## 6. Luồng xử lý

### 6.1. Tạo dự án

```mermaid
flowchart TD
  A["Gửi form hoặc API tạo dự án"] --> B{"Có add_project hoặc add_subprojects ở bất kỳ đâu?"}
  B -- Không --> X["403 hoặc trang đăng nhập"]
  B -- Có --> C["Điền giá trị mặc định cho thuộc tính không truyền"]
  C --> D["Bỏ các thuộc tính không được phép gán"]
  D --> E{"parent_id thuộc tập cha được phép?"}
  E -- Không --> Y["Lỗi parent_id invalid"]
  E -- Có --> F{"Validation đạt?"}
  F -- Không --> Y2["HTML hiện lại form, API 422"]
  Y --> Y2
  F -- Có --> G["Chèn vào cây theo tên, lưu dự án"]
  G --> H{"Module wiki bật?"}
  H -- Có --> I["Tạo wiki, trang bắt đầu Wiki"]
  H -- Không --> J
  I --> J{"inherit_members và có cha?"}
  J -- Có --> K["Chép role từ cha"]
  J -- Không --> L
  K --> L{"Người tạo là admin?"}
  L -- Có --> Z["HTML về trang cấu hình, API 201"]
  L -- Không --> M{"Đã có membership kế thừa?"}
  M -- Có --> Z
  M -- Không --> N["Thêm người tạo với role mặc định"]
  N --> Z
```

### 6.2. Sao chép dự án

```mermaid
flowchart TD
  A["Admin mở form copy"] --> B{"Dự án nguồn tồn tại?"}
  B -- Không --> X["404"]
  B -- Có --> C["Form điền sẵn từ nguồn, tick 8 phần"]
  C --> D["Gửi form"]
  D --> E{"Lưu dự án mới được?"}
  E -- Không --> C2["Hiện lại form kèm lỗi, giữ các phần đã chọn"]
  E -- Có --> F["Chép file của dự án"]
  F --> G["Lần lượt, nếu được chọn: members, wiki, versions, issue_categories"]
  G --> H{"Chép issues?"}
  H -- Có --> I["Tạm mở version locked và closed"]
  I --> J["Chép từng issue, cha trước con, ánh xạ theo tên"]
  J --> K["Khôi phục status version"]
  K --> L["Chép relation"]
  H -- Không --> M
  L --> M["Chép queries, boards, documents nếu được chọn"]
  M --> N{"Mọi phần con hợp lệ?"}
  N -- Có --> O["Trang cấu hình, báo tạo thành công"]
  N -- Không --> P["Trang cấu hình, không thông báo"]
```

### 6.3. Xóa dự án

```mermaid
sequenceDiagram
  actor U as Người dùng
  participant C as Hệ thống
  participant Q as Hàng đợi
  participant J as Job xóa
  U->>C: Yêu cầu xóa
  alt không phải admin và (thiếu delete_project hoặc còn dự án con)
    C-->>U: 403
  else HTML, chưa nhập đúng identifier
    C-->>U: Trang xác nhận, liệt kê dự án con
  else hợp lệ
    C->>C: Khóa cây, đặt status = 10 cho dự án và con cháu
    C->>Q: Đưa job (project id, user id, IP)
    C-->>U: Báo thành công ngay, API 204
    Q->>J: Chạy job
    alt user không còn active, dự án đã mất, hoặc hết quyền
      J->>J: Ghi log, dừng. Dự án giữ status = 10
    else
      J->>J: Xóa con cháu trước, rồi dữ liệu của dự án
      alt thành công
        J-->>U: Email báo đã xóa
      else lỗi
        J-->>U: Email báo thất bại. Dự án giữ status = 10
      end
    end
  end
```

### 6.4. Kế thừa role

```mermaid
flowchart LR
  subgraph PA["Dự án cha"]
    GM["Group G: role Dev, gán trực tiếp"]
    UM["User u: role Dev, inherited_from = dòng của G"]
  end
  subgraph CH["Dự án con, inherit_members = true"]
    GC["Group G: role Dev, inherited_from = dòng của G ở cha"]
    UC["User u: role Dev, inherited_from = dòng của u ở cha"]
  end
  subgraph GR["Dự án cháu, inherit_members = true"]
    GG["Group G: role Dev"]
    UG["User u: role Dev"]
  end
  GM -->|"thành viên của group"| UM
  GM -->|"dự án con"| GC
  UM -->|"dự án con"| UC
  GC -->|"dự án con"| GG
  UC -->|"dự án con"| UG
```

Xóa dòng gốc của G ở dự án cha sẽ xóa cả năm dòng còn lại, và xóa luôn các membership không còn role.

### 6.5. Sửa và xóa thành viên

```mermaid
flowchart TD
  A["Sửa role của member"] --> B{"Có manage_members và dự án active?"}
  B -- Không --> X["403"]
  B -- Có --> C["Lọc role gửi lên theo tập được quản lý"]
  C --> D["Giữ role ngoài phạm vi và role kế thừa"]
  D --> E{"Còn role nào không?"}
  E -- Có --> F["Thêm role mới, xóa role bị bỏ, lan truyền"]
  E -- Không --> G["Membership bị xóa, API trả 422"]
  H["Xóa member"] --> B2{"Có manage_members và dự án active?"}
  B2 -- Không --> X
  B2 -- Có --> I{"Có role kế thừa?"}
  I -- Có --> Y["Không xóa, API 422"]
  I -- Không --> J{"Quản lý được mọi role của member?"}
  J -- Không --> Y
  J -- Có --> K["Xóa role và các dòng kế thừa từ nó"]
  K --> L["Gỡ khỏi category và default assignee của dự án"]
```

### 6.6. Version dùng được trong một dự án

```mermaid
flowchart TD
  A["Version V của dự án O, xét cho dự án P"] --> B{"O chính là P?"}
  B -- Có --> Y["Dùng được"]
  B -- Không --> C{"O đang archived?"}
  C -- Có --> N["Không dùng được"]
  C -- Không --> D{"V.sharing"}
  D -- none --> N
  D -- system --> Y
  D -- tree --> E{"Cùng dự án gốc?"}
  D -- hierarchy --> F{"O là tổ tiên hoặc con cháu của P?"}
  D -- descendants --> G{"O là tổ tiên của P?"}
  E -- Có --> Y
  E -- Không --> N
  F -- Có --> Y
  F -- Không --> N
  G -- Có --> Y
  G -- Không --> N
```

### 6.7. Xóa enumeration hoặc category

```mermaid
flowchart TD
  A["Yêu cầu xóa"] --> B{"Đang được dùng?"}
  B -- Không --> D["Xóa"]
  B -- Có --> C{"Loại"}
  C -- Enumeration --> E{"Có mục thay thế hợp lệ cùng type?"}
  E -- Không --> E2["Hiện trang chọn mục thay thế"]
  E -- Có --> E3["Chuyển dữ liệu sang mục thay thế"]
  E3 --> D
  C -- Category --> F{"API hoặc đã chọn todo?"}
  F -- Không --> F2["Hiện trang chọn: bỏ category hoặc chuyển"]
  F -- Có --> G{"Có category đích cùng dự án?"}
  G -- Có --> G2["Chuyển issue sang category đích"]
  G -- Không --> G3["Đặt category_id = null"]
  G2 --> D
  G3 --> D
```

## 7. Tác động phụ và xóa dây chuyền

### 7.1. Xóa dự án

Thứ tự: xóa các dự án con (đệ quy, mỗi con theo đúng quy trình này), sau đó dữ liệu của chính dự án. Kiểm tra `deletable` của version hay "đang dùng" của category **không** áp dụng ở đây.

| Dữ liệu | Xử lý |
|---|---|
| Issue, kèm journal, relation, watcher, file, time entry | xóa |
| Version, kèm file | xóa. Issue của **dự án khác** đang gắn version này bị đặt `fixed_version_id = null`, không ghi journal |
| Time entry, activity riêng của dự án | xóa (time entry trước) |
| Query của dự án | xóa |
| Document, news, comment, forum, bài viết, wiki, file của dự án | xóa |
| Repository, changeset | xóa trong DB, không đụng tới repository thật |
| Category, module bật, membership và role | xóa thẳng, không chạy tác động BR-PRJ-098 |
| Liên kết tracker, custom field, webhook; giá trị custom field | xóa liên kết và giá trị |
| **[QUIRK]** Watcher của module `news` | còn sót trong bảng `watchers` |
| **[QUIRK]** Id trong bookmark và danh sách gần đây của user | còn sót, bị lọc khi hiển thị |

Nguồn: `app/models/project.rb:38`, `app/models/project.rb:615`, `lib/redmine/nested_set/project_nested_set.rb:116`.

### 7.2. Các thao tác khác

| Thao tác | Tác động |
|---|---|
| Đổi cha dự án | Tính lại cây, thành viên kế thừa, gỡ version không còn chia sẻ khỏi issue |
| Đổi tên dự án | Xếp lại vị trí trong cây |
| Xóa membership | Category và default assignee của dự án; dòng kế thừa ở con cháu và user của group |
| Xóa user hoặc group | Xóa mọi membership; `default_assigned_to_id` và `issue_categories.assigned_to_id` trỏ tới họ thành null, xem [02-accounts.md](02-accounts.md) |
| Xóa version | `default_version_id` của mọi dự án trỏ tới nó thành null |
| Xóa `IssueQuery` | `default_issue_query_id` của mọi dự án trỏ tới nó thành null |
| Tạo, sửa, xóa version | Kích hoạt webhook, xem [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| Đặt mặc định, bật/tắt, đổi vị trí priority | Tính lại `position_name` của mọi priority active |

## 8. Setting và permission liên quan

| Setting | Mặc định | Dùng ở |
|---|---|---|
| `default_projects_public` | 1 | BR-PRJ-010 |
| `default_projects_modules` | cả 10 module | BR-PRJ-010 |
| `default_projects_tracker_ids` | chưa đặt (tất cả) | BR-PRJ-010 |
| `sequential_project_identifiers` | 0 | BR-PRJ-005 |
| `new_project_user_role_id` | rỗng (role đầu tiên) | BR-PRJ-041, BR-PRJ-047 |
| `issue_group_assignment` | xem [13-settings-system.md](13-settings-system.md) | BR-PRJ-106 |
| `cross_project_issue_relations` | xem [13-settings-system.md](13-settings-system.md) | mục 5.9 |
| `display_subprojects_issues` | 1 | BR-PRJ-200 |
| `project_list_display_type` | `board` | BR-PRJ-197 |
| `project_list_defaults` | cột `name`, `identifier`, `short_description` | danh sách dự án |
| `default_project_query` | rỗng | BR-PRJ-196 |

| Permission | Cho phép |
|---|---|
| `view_project` (public) | Xem dự án, đánh dấu |
| `add_project` | Tạo dự án gốc |
| `add_subprojects` | Tạo dự án con, chuyển dự án khác vào làm con |
| `edit_project` | Sửa dự án |
| `close_project` | Đóng, mở lại |
| `delete_project` | Xóa dự án không có con |
| `select_project_publicity` | Đổi công khai/riêng tư |
| `select_project_modules` | Đổi module |
| `manage_members` | Quản lý thành viên, `inherit_members` |
| `view_members` (public) | Xem danh sách thành viên |
| `manage_versions` | Quản lý version |
| `manage_categories` | Quản lý category |
| `manage_project_activities` | Quản lý activity riêng |
| chỉ admin | Sao chép, archive, unarchive, xóa hàng loạt, xóa dự án có con, enumeration, nạp dữ liệu mặc định |

`close_project` và `delete_project` có cờ `read` nên dùng được trên dự án closed.

## 9. Dữ liệu cấu hình mặc định

### 9.1. Điều kiện nạp

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-PRJ-220 | Trang quản trị gợi ý nạp dữ liệu mặc định khi hệ thống chưa có role thường, tracker, issue status, enumeration và query nào. Còn bất kỳ loại nào thì từ chối nạp và báo lỗi. | `lib/redmine/default_data/loader.rb:30` |
| BR-PRJ-221 | Admin chọn ngôn ngữ; mọi tên được tạo theo ngôn ngữ đó và **cố định** từ lúc nạp (là dữ liệu, không dịch lại khi đổi ngôn ngữ). | `lib/redmine/default_data/loader.rb:40` |
| BR-PRJ-222 | Nạp trong một transaction: lỗi thì hủy toàn bộ. | `lib/redmine/default_data/loader.rb:45` |

### 9.2. Role

Tên dưới đây theo tiếng Anh. Mọi role: `assignable = true`, `time_entries_visibility = all`, `all_roles_managed = true`.

| Role | position | `issues_visibility` | `users_visibility` | Permission |
|---|---|---|---|---|
| Manager | 1 | `all` | `all` | Mọi permission cấp được, gồm cả của plugin đã cài |
| Developer | 2 | `default` | `members_of_visible_projects` | bảng dưới |
| Reporter | 3 | `default` | `members_of_visible_projects` | bảng dưới |

Role builtin Non member và Anonymous đã có sẵn; chỉ được **ghi đè** danh sách permission.

| Permission | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|
| `manage_versions` | có | | | |
| `manage_categories` | có | | | |
| `view_issues` | có | có | có | có |
| `export_issues` | có | có | có | |
| `add_issues` | có | có | có | |
| `edit_issues` | có | | | |
| `view_private_notes` | có | | | |
| `set_notes_private` | có | | | |
| `manage_issue_relations` | có | | | |
| `manage_subtasks` | có | | | |
| `add_issue_notes` | có | có | có | |
| `save_queries` | có | có | có | |
| `view_gantt` | có | có | có | có |
| `view_calendar` | có | có | có | có |
| `log_time` | có | có | | |
| `view_time_entries` | có | có | có | có |
| `export_time_entries` | có | có | có | |
| `view_news` | có | có | có | có |
| `comment_news` | có | có | có | |
| `view_documents` | có | có | có | có |
| `view_wiki_pages` | có | có | có | có |
| `view_wiki_edits` | có | có | có | có |
| `edit_wiki_pages` | có | | | |
| `delete_wiki_pages` | có | | | |
| `view_messages` | có | có | có | có |
| `add_messages` | có | có | có | |
| `edit_own_messages` | có | có | | |
| `view_files` | có | có | có | có |
| `manage_files` | có | | | |
| `browse_repository` | có | có | có | có |
| `view_changesets` | có | có | có | có |
| `commit_access` | có | | | |
| `manage_related_issues` | có | | | |

### 9.3. Status, tracker, enumeration

| Loại | Theo thứ tự `position` |
|---|---|
| Issue status | New, In Progress, Resolved, Feedback (mở); Closed, Rejected (đóng) |
| Tracker | Bug, Feature, Support. Status mặc định đều là New; chỉ Feature có `is_in_roadmap = true` |
| Issue priority | Low, Normal (mặc định), High, Urgent, Immediate |
| Document category | User documentation, Technical documentation (không có mặc định) |
| Time entry activity | Design, Development (không có mặc định) |

Ba tracker được ghi vào `setting.default_projects_tracker_ids`.

### 9.4. Workflow

Áp dụng giống nhau cho cả ba tracker, tổng 144 chuyển đổi:

| Role | Từ | Đến | Số mỗi tracker |
|---|---|---|---|
| Manager | mọi status | mọi status khác | 30 |
| Developer | New, In Progress, Resolved, Feedback | In Progress, Resolved, Feedback, Closed (khác status hiện tại) | 13 |
| Reporter | New, In Progress, Resolved, Feedback | Closed | 4 |
| Reporter | Resolved | Feedback | 1 |

Không tạo chuyển đổi nào cho status ban đầu của issue mới, nên issue mới chỉ dùng status mặc định của tracker, xem [04-issues.md](04-issues.md).

### 9.5. Query công khai

Tất cả là query toàn cục (`project_id` null, `user_id` = 0), `visibility` = công khai.

| Loại | Tên | Bộ lọc | Sắp xếp |
|---|---|---|---|
| `IssueQuery` | Issues assigned to me | status mở; `assigned_to_id = me`; `project.status = 1` | priority giảm, `updated_on` giảm |
| `IssueQuery` | Reported issues | status mở; `author_id = me`; `project.status = 1` | `updated_on` giảm |
| `IssueQuery` | Updated issues | status mở; `updated_by = me`; `project.status = 1` | `updated_on` giảm |
| `IssueQuery` | Watched issues | status mở; `watcher_id = me`; `project.status = 1` | `updated_on` giảm |
| `ProjectQuery` | My projects | `status = 1`; `id = mine` | |
| `ProjectQuery` | My bookmarks | `status = 1`; `id = bookmarks` | |
| `TimeEntryQuery` | Spent time | `spent_on` bất kỳ; `user_id = me` | `spent_on` giảm; hiện tổng `hours` |

## 10. Kịch bản nghiệm thu

### Dự án

1. **Khóa identifier.** Given dự án `abc` đã lưu. When sửa `identifier` thành `xyz` và `name` thành `N`. Then thành công, `name = N`, `identifier` vẫn là `abc`.
2. **Identifier không hợp lệ.** Given form tạo dự án. When nhập `12`, `new`, `autocomplete`, `bulk_destroy`, `Abc` hoặc `a.b`. Then báo lỗi trên `identifier`. When nhập `ab-12` hoặc `ab_12`. Then hợp lệ.
3. **Chỉ có add_subprojects.** Given user có `add_subprojects` trên P và không có `add_project`. When tạo dự án không có cha. Then 422 trên `parent_id`. When tạo với cha là P. Then thành công.
4. **Giữ cha không có quyền.** Given user có `edit_project` trên dự án con, không có quyền trên cha. When chỉ sửa tên. Then thành công, cha không đổi.
5. **Lưu trữ bị chặn.** Given version `system` của P đang gắn issue của dự án Q ngoài cây P. When admin archive P. Then bị từ chối, P vẫn active.
6. **Bỏ lưu trữ con.** Given cha A closed, sau đó A bị archive cùng con B; admin unarchive A (thành active) rồi close A; B vẫn archived. When unarchive B. Then B thành closed.
7. **Đóng rồi lưu trữ.** Given A active, B (con) closed. When archive A rồi unarchive A. Then A active, B vẫn archived.
8. **Dự án closed.** Given P closed. When admin sửa tên hoặc thêm thành viên. Then 403. When người có `close_project` mở lại. Then P active.
9. **Xóa có con.** Given user có `delete_project` trên P và P có con. When xóa. Then 403.
10. **Đánh dấu xóa.** Given P có con cháu, job chưa chạy. When admin xác nhận xóa. Then P và mọi con cháu có `status = 10`, không dự án nào khác bị đánh dấu, dù cây vừa bị sắp xếp lại bởi thao tác đồng thời.
11. **Mất quyền trước khi job chạy.** Given P đã `status = 10`. When người yêu cầu bị gỡ quyền rồi job chạy. Then P không bị xóa, `status` vẫn là 10.

### Thành viên

12. **Group ở dự án cha.** Given P có con C với `inherit_members`; group G có user u. When thêm G vào P với 2 role. Then có thêm 4 membership và 8 dòng role. When xóa membership của G ở P. Then cả 4 và 8 dòng biến mất.
13. **Gộp role.** Given u là thành viên trực tiếp của C với role 1, 2. When thêm u vào P với role 1, 3. Then ở C, u có role 1, 2, 3 trong một membership.
14. **Tắt kế thừa.** Given kịch bản 13. When tắt `inherit_members` ở C. Then u ở C còn role 1, 2.
15. **Role ngoài phạm vi.** Given người quản lý chỉ quản được role Reporter; member có role Developer. When gửi role `[Reporter]`. Then member có Developer và Reporter. When xóa member. Then bị từ chối.
16. **Role kế thừa.** Given u có role từ group. When xóa membership của u. Then API trả 422, membership còn nguyên.
17. **Tác động khi rời dự án.** Given u là người nhận mặc định của category và của dự án, đang được giao issue I. When xóa membership của u. Then hai giá trị mặc định thành null, I vẫn giao cho u.

### Version

18. **Ma trận chia sẻ.** Given cây ở mục 5.3. When đặt lần lượt năm giá trị `sharing`. Then tập dự án dùng được khớp bảng.
19. **Thu hẹp chia sẻ.** Given version `system` của A gắn issue ở X và A1. When đổi thành `descendants`. Then issue ở X bị gỡ version và có thêm 1 journal; issue ở A1 giữ nguyên.
20. **Tiến độ có trọng số.** Given 4 issue: 10h/0%, 20h/30%, 40h/10% đang mở và 25h đã đóng. Then `completed_percent` = (0 + 6 + 4 + 25) / 95 * 100, `closed_percent` = 25 / 95 * 100.
21. **Issue chưa ước lượng.** Given 20% không ước lượng, một issue đã đóng không ước lượng, 10h/30%, 40h/10%. Then trọng số của hai issue đầu là 25, `completed_percent` = 37, `closed_percent` = 25.
22. **Đóng version hoàn thành.** Given ba version đến hạn: hôm qua không issue; hôm nay không issue; hôm qua còn issue mở. When "close completed versions". Then chỉ version đầu bị đóng.
23. **Không xóa được.** Given version có issue, hoặc được một custom field tham chiếu, hoặc có file. When xóa. Then bị từ chối.

### Sao chép

24. **Ánh xạ version và category.** Given issue gắn version `locked` và category của nguồn. When sao chép tất cả. Then issue mới gắn version và category cùng tên của dự án mới, version vẫn `locked`.
25. **Quan hệ chéo.** Given issue nguồn có relation tới issue ở dự án khác và `cross_project_issue_relations` bật. When sao chép. Then bản sao có relation tới chính issue đó.
26. **Chọn phần.** Given chỉ chọn `members` và `issue_categories`. When sao chép. Then dự án mới không có issue.
27. **Không chép member.** Given chỉ chọn `issues`. When sao chép. Then issue mới không có người nhận, version và category.

### Enumeration, category, activity

28. **Priority mặc định.** Given 5 priority mặc định. When bỏ mặc định của Normal. Then mốc là High; tên vị trí lần lượt là `lowest`, `low2`, `default`, `high2`, `highest`.
29. **Xóa enumeration đang dùng.** Given priority có issue. When xóa với `reassign_to_id` rỗng. Then không xóa, hiện trang chọn. When chọn mục khác. Then issue chuyển sang mục đó, priority bị xóa.
30. **Ghi đè activity.** Given dự án có 3 time entry dùng Design. When tắt Design trong dự án. Then có bản ghi đè `active = false`, 3 time entry trỏ sang bản ghi đè, dự án khác không đổi. When reset. Then 3 time entry trở về Design hệ thống.
31. **Không ghi đè thừa.** Given form activity không đổi gì. When lưu. Then không tạo bản ghi nào.
32. **Lỗi giữa chừng.** Given một mục trong form không tạo được bản ghi đè. When lưu. Then không mục nào thay đổi và time entry giữ nguyên.
33. **Category đang dùng.** Given category có issue. When xóa qua HTML không chọn. Then hiện trang hỏi. When `todo = nullify`. Then category bị xóa, issue không còn category.
