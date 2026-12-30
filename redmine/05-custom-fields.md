# 05. Trường tùy biến (custom field)

Nguồn: Redmine 7.0.4.devel, commit `fa1aa8c1d`. Tiền tố quy tắc: `BR-CF`.

## 1. Mục đích và phạm vi

Custom field cho phép admin thêm trường dữ liệu vào 10 loại đối tượng mà không đổi cấu trúc bảng. Tài liệu này mô tả:

- định nghĩa field, các loại field (`type`), 13 định dạng (`field_format`);
- giá trị: đọc, gán, ép kiểu, kiểm tra, lưu, hiển thị;
- danh sách enumeration riêng của field;
- phạm vi áp dụng (tracker, dự án) và quyền nhìn thấy theo role;
- hậu quả khi sửa hoặc xóa field.

Không nằm ở đây:

- Workflow field permission (`readonly`, `required` theo trạng thái và role), safe attributes của issue, ghi journal: xem `04-issues.md`.
- Mô hình role và quyền: xem `01-authorization.md` (BR-AUTH-048, BR-AUTH-049).
- Toán tử lọc, nhóm, tính tổng trong query: xem `06-queries-import-export.md`.
- Cột vật lý của bảng: xem `14-data-dictionary.md`.
- Enumeration dùng chung toàn hệ thống (`IssuePriority`, `TimeEntryActivity`, `DocumentCategory`) là khái niệm khác với enumeration của custom field: xem `13-settings-system.md`.

## 2. Thực thể và thuộc tính nghiệp vụ

```mermaid
erDiagram
  custom_fields ||--o{ custom_field_enumerations : "danh sách lựa chọn"
  custom_fields ||--o{ custom_values : "giá trị"
  custom_fields }o--o{ roles : "custom_fields_roles"
  custom_fields }o--o{ trackers : "custom_fields_trackers"
  custom_fields }o--o{ projects : "custom_fields_projects"
  custom_values }o--|| customized : "customized_type + customized_id"
  custom_values ||--o| attachments : "format attachment"
```

`customized` là đối tượng bất kỳ trong bảng loại field dưới đây; liên kết đa hình, không có khóa ngoại.

### 2.1 Thuộc tính của `custom_fields`

| Thuộc tính | Mặc định | Ý nghĩa nghiệp vụ |
|---|---|---|
| `type` | bắt buộc | Loại đối tượng mang field, xem 2.2. Không đổi được sau khi tạo |
| `name` | bắt buộc | Tên, tối đa 30 ký tự, duy nhất trong cùng `type` |
| `field_format` | bắt buộc | Một trong 13 định dạng, xem mục 4.6. Không đổi được sau khi tạo |
| `description` | null | Mô tả, hiện dạng chú giải |
| `position` | cuối danh sách | Thứ tự hiển thị, đánh chung cho **mọi** loại field |
| `is_required` | `false` | Bắt buộc có giá trị |
| `default_value` | null | Giá trị mặc định dạng chuỗi |
| `regexp`, `min_length`, `max_length` | `''`, null, null | Ràng buộc cho các format văn bản và số |
| `possible_values` | null | Danh sách chuỗi, chỉ format `list` dùng |
| `multiple` | `false` | Cho phép nhiều giá trị |
| `is_for_all` | `false` | Chỉ IssueCustomField: áp dụng cho mọi dự án |
| `is_filter` | `false` | Dùng được làm bộ lọc trong query |
| `searchable` | `false` | Được tìm kiếm toàn văn |
| `editable` | `true` | Chỉ UserCustomField: người dùng tự sửa được trên giao diện |
| `visible` | `true` | `true`: ai cũng thấy; `false`: giới hạn theo role hoặc chỉ admin |
| `format_store` | `{}` | Tập khóa/giá trị cho tùy chọn riêng của format, xem 2.3 |

### 2.2 Các loại field (`type`)

| `type` | Đối tượng | Áp dụng theo tracker/dự án | Quyền nhìn thấy theo role | Bắt buộc có role khi `visible = false` | Có filter trên form | Có `searchable` trên form |
|---|---|---|---|---|---|---|
| `IssueCustomField` | Issue | có | có | **có** | có | có |
| `TimeEntryCustomField` | TimeEntry | không | có | **có** | có | không |
| `ProjectCustomField` | Project | không | có | không [QUIRK] | có | có |
| `VersionCustomField` | Version | không | có | không [QUIRK] | có | không |
| `UserCustomField` | User | không | không (chỉ cờ `visible`) | không | có | không |
| `GroupCustomField` | Group | không | không | không | có | không |
| `DocumentCustomField` | Document | không | không | không | không | không |
| `DocumentCategoryCustomField` | DocumentCategory | không | không | không | không | không |
| `IssuePriorityCustomField` | IssuePriority | không | không | không | không | không |
| `TimeEntryActivityCustomField` | TimeEntryActivity | không | không | không | không | không |

Nguồn bảng: `app/views/custom_fields/_form.html.erb:37-64`, `app/models/issue_custom_field.rb:38-55`, `app/models/time_entry_custom_field.rb:25-32`, `app/models/project_custom_field.rb:25`, `app/models/version_custom_field.rb:25`.

Người dùng ẩn danh không có custom field (`app/models/anonymous_user.rb:30`).

### 2.3 Khóa trong `format_store`

| Khóa | Format | Giá trị |
|---|---|---|
| `url_pattern` | string, link, list, bool, int, float, date, enumeration | mẫu URL, xem BR-CF-080 |
| `text_formatting` | string, text | `''` hoặc `'full'` (diễn giải wiki markup) |
| `full_width_layout` | text (chỉ Issue) | `'1'` = hiển thị hết chiều ngang |
| `thousands_delimiter` | int, float | `'1'` = thêm dấu phân cách hàng nghìn |
| `default_value_mode` | date | `fixed_date` hoặc `date_offset` |
| `edit_tag_style` | list, enumeration, user, version: `''` \| `check_box`; bool: `''` \| `check_box` \| `radio` | kiểu điều khiển nhập |
| `user_role` | user | mảng id role (chuỗi), rỗng = mọi role |
| `possible_principals` | user | `user` (mặc định), `user_group`, `group` |
| `version_status` | version | mảng con của `open`, `locked`, `closed`; rỗng = mọi trạng thái |
| `extensions_allowed` | attachment | danh sách đuôi file, phân cách bằng dấu phẩy |
| `ratio_interval` | progressbar | bước phần trăm, giao diện cho chọn 5 hoặc 10 |

### 2.4 `custom_field_enumerations` và `custom_values`

- `custom_field_enumerations`: `name`, `active` (mặc định `true`), `position`. Chỉ dùng cho format `enumeration`.
- `custom_values`: mỗi dòng một giá trị dạng chuỗi. Field nhiều giá trị có nhiều dòng cho cùng một đối tượng. Field không có giá trị vẫn có một dòng với `value` rỗng sau khi đối tượng được lưu.
- Với format `enumeration`, `user`, `version`, `attachment`: `value` là id của bản ghi đích, lưu dạng chuỗi, không có khóa ngoại.

## 3. Vòng đời

```mermaid
stateDiagram-v2
  state "Chọn loại đối tượng" as Pick
  state "Đang soạn" as Draft
  state "Đang dùng" as Active
  state "Đã xóa" as Gone
  [*] --> Pick
  Pick --> Draft: type hợp lệ
  Pick --> Pick: thiếu type hoặc type sai
  Draft --> Draft: lưu lỗi
  Draft --> Active: lưu thành công (khóa type và field_format)
  Active --> Active: sửa tùy chọn, tracker, dự án, role
  Active --> Gone: xóa (mất toàn bộ giá trị)
  Gone --> [*]
```

Định nghĩa field không có trạng thái "ngừng dùng". Muốn ngừng dùng field của issue thì bỏ tracker hoặc dự án khỏi field; field của loại khác chỉ có thể xóa. Riêng từng enumeration có cờ `active`.

## 4. Business rule

### 4.1 Định nghĩa field

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-001 | `name` và `field_format` bắt buộc. | `app/models/custom_field.rb:36` |
| BR-CF-002 | `name` duy nhất trong cùng `type`, có phân biệt hoa thường. Hai loại field khác nhau được trùng tên. | `app/models/custom_field.rb:37` |
| BR-CF-003 | `name` tối đa 30 ký tự; `regexp` tối đa 255 ký tự. | `app/models/custom_field.rb:38` |
| BR-CF-004 | `field_format` phải nằm trong 13 format đã đăng ký. | `app/models/custom_field.rb:40` |
| BR-CF-005 | `field_format` bất biến sau khi tạo. Yêu cầu đổi bị **bỏ qua im lặng**, không báo lỗi. | `app/models/custom_field.rb:144` |
| BR-CF-006 | Trước khi kiểm tra: ép `searchable = false` nếu format không hỗ trợ tìm kiếm; ép `multiple = false` nếu format không hỗ trợ nhiều giá trị. Không báo lỗi. | `app/models/custom_field.rb:152` |
| BR-CF-007 | `regexp` có giá trị thì phải biên dịch được, nếu không lỗi `regexp: invalid`. Đây là biểu thức chính quy của ngôn ngữ nền (cú pháp Ruby). | `app/models/custom_field.rb:165` |
| BR-CF-008 | `default_value` có giá trị và `regexp` không lỗi: `default_value` phải qua đúng bộ kiểm tra giá trị của field (BR-CF-040). Lỗi gắn vào `default_value`. `default_value` rỗng luôn hợp lệ, kể cả khi `is_required`. | `app/models/custom_field.rb:175` |
| BR-CF-009 | `url_pattern` có giá trị (trừ format `list`): bỏ các token rồi kiểm tra scheme; chỉ nhận `http`, `https`, `ftp`, `mailto` hoặc không có scheme. Chuỗi không phân tích được thành URI (ví dụ có dấu cách) cũng lỗi `url_pattern: invalid`. | `lib/redmine/field_format.rb:219`, `lib/redmine/field_format.rb:314` |
| BR-CF-010 | [QUIRK] Format `list` thay thế hoàn toàn bộ kiểm tra cấu hình của lớp cha nên **không** kiểm tra `url_pattern`: nhận cả `javascript:...`. Khi hiển thị, link được làm sạch và mất `href`, nên không thành lỗ hổng. | `lib/redmine/field_format.rb:726` |
| BR-CF-011 | Không có ràng buộc `min_length <= max_length`. Cấu hình min 5, max 2 lưu được, và mọi giá trị khác rỗng khi đó đều lỗi. | `app/models/custom_field.rb:36-42` |
| BR-CF-012 | IssueCustomField và TimeEntryCustomField có `visible = false` thì phải chọn ít nhất một role, nếu không lỗi chung "Roles cannot be blank". ProjectCustomField và VersionCustomField không kiểm tra điều này [QUIRK]: field khi đó chỉ admin thấy. | `app/models/issue_custom_field.rb:52`, `app/models/time_entry_custom_field.rb:29` |
| BR-CF-013 | Khi `visible` chuyển thành `true`, danh sách role của field bị xóa. | `app/models/custom_field.rb:49` |
| BR-CF-014 | `position` đánh số chung cho toàn bộ bảng, không tách theo `type`. Field mới xếp cuối; di chuyển và xóa làm dồn các vị trí khác. | `app/models/custom_field.rb:32` |
| BR-CF-015 | `possible_values` nhận mảng hoặc chuỗi nhiều dòng. Chuỗi được tách theo ký tự xuống dòng; mỗi phần tử bị cắt khoảng trắng hai đầu; phần tử rỗng bị bỏ. Giữ thứ tự và **không** loại trùng. Ví dụ `"a\n\n b \r\na\nA"` thành `[a, b, a, A]`. | `app/models/custom_field.rb:216` |
| BR-CF-016 | Sao chép field (`copy`): lấy mọi thuộc tính trừ `id`, `name`, `position`; sao chép toàn bộ enumeration; nếu có enumeration thì xóa `default_value`; sao chép role (4 loại có quyền theo role), tracker và dự án (IssueCustomField). | `app/models/custom_field.rb:110` |

### 4.2 Phạm vi áp dụng

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-020 | Field áp dụng cho một **issue** khi đồng thời: (a) field gắn với tracker của issue; (b) `is_for_all = true` hoặc field được bật cho đúng dự án của issue. Thiếu dự án hoặc tracker thì không có field nào. | `app/models/issue.rb:300`, `app/models/project.rb:663` |
| BR-CF-021 | Việc bật field cho dự án không kế thừa xuống dự án con ở lúc dùng. Dự án con mới tạo từ giao diện hay bản sao lấy danh sách field thế nào: xem `03-projects.md`. | `app/models/project.rb:663` |
| BR-CF-022 | Với loại khác, mọi field cùng `type` đều áp dụng cho mọi đối tượng, sắp theo `position`. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:51` |
| BR-CF-023 | Field "cuộn lên" của dự án (dùng cho filter và cột khi xem dự án cùng dự án con): field `is_for_all`, hoặc field bật ở dự án này hay hậu duệ của nó. | `app/models/project.rb:679` |
| BR-CF-024 | Dự án chọn field issue qua `issue_custom_field_ids`. Trên form dự án, field `is_for_all` hiện đã chọn và bị khóa. | `app/models/project.rb:858` |
| BR-CF-025 | Bỏ field khỏi tracker hoặc dự án **không xóa ngay** giá trị cũ. Giá trị chỉ không hiện và không lọc được nữa. Nếu gắn lại field trước lần lưu kế tiếp của issue thì giá trị xuất hiện trở lại. | `app/models/issue.rb:300` |
| BR-CF-026 | [QUIRK] Ở lần lưu kế tiếp của đối tượng (kể cả chỉ sửa tiêu đề), giá trị của các field không còn áp dụng bị **xóa vĩnh viễn**. Nếu field mất hiệu lực do admin đổi cấu hình từ trước thì journal không ghi gì. Nếu mất hiệu lực vì chính lần sửa này đổi tracker hoặc dự án thì journal ghi `giá trị cũ -> rỗng`. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:133-150`, `app/models/journal.rb:284-292` |

### 4.3 Quyền nhìn thấy và quyền sửa

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-030 | Quy tắc chung: field thấy được khi `visible = true` hoặc người xem là admin. | `app/models/custom_field.rb:75` |
| BR-CF-031 | Field của Issue, TimeEntry, Project, Version thấy được thêm khi một trong các role của người dùng **trong dự án của đối tượng** nằm trong danh sách role của field. Role tính theo `rolesForProject` ở `01-authorization.md`, nên có thể gồm role Non member và Anonymous nếu được gán. | `app/models/issue_custom_field.rb:38`, `app/models/time_entry_custom_field.rb:25`, `app/models/project_custom_field.rb:25`, `app/models/version_custom_field.rb:25` |
| BR-CF-032 | [QUIRK] Dạng truy vấn tập hợp (dùng để lọc, sắp xếp, tổng, tìm kiếm) **chỉ** tính role lấy từ bảng thành viên. Người dùng ẩn danh luôn bị loại. Vì vậy kết quả lọc có thể hẹp hơn quyền xem trên trang chi tiết. | `app/models/custom_field.rb:279` |
| BR-CF-033 | Khi chọn field nào **có mặt** trong danh sách filter hoặc cột (chưa xét từng dự án): admin thấy tất cả; người có ít nhất một membership thấy field `visible` hoặc field có role trùng với role của họ ở **bất kỳ** dự án nào; người khác chỉ thấy field `visible`. | `app/models/custom_field.rb:56` |
| BR-CF-034 | Issue: field sửa được = field nhìn thấy được, trừ field bị workflow đặt `readonly` cho người đó. Giá trị gửi lên cho field không sửa được bị **bỏ qua im lặng**. | `app/models/issue.rb:661`, `app/models/issue.rb:679` |
| BR-CF-035 | TimeEntry, Project, Version: field sửa được = field nhìn thấy được. Giá trị cho field khác bị bỏ qua. | `app/models/time_entry.rb:256`, `app/models/project.rb:1040`, `app/models/version.rb:214` |
| BR-CF-036 | Khi tạo issue có gán custom field: field mà tác giả không sửa được bị đặt về `default_value`, kể cả khi issue là bản sao có giá trị khác. | `app/models/issue.rb:2172` |
| BR-CF-037 | `editable` chỉ dành cho UserCustomField và **chỉ tác động lên giao diện**: trang "My account" chỉ hiện field `editable`; form đăng ký hiện field bắt buộc, hoặc field `editable` khi `setting.show_custom_fields_on_registration` bật. | `app/views/my/account.html.erb:51`, `app/views/account/register.html.erb:36` |
| BR-CF-038 | [QUIRK] Máy chủ không kiểm tra `editable`: người dùng gửi trực tiếp tham số cho field `editable = false` của chính mình vẫn được lưu. Bản viết lại nên chặn, nhưng phải ghi nhận đây là thay đổi hành vi. | `app/models/user.rb:917` |

### 4.4 Gán, mặc định, kiểm tra và lưu giá trị

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-040 | Kiểm tra giá trị theo thứ tự: chạy kiểm tra của format; **chỉ khi không có lỗi** mới kiểm tra số lượng và tính bắt buộc. Giá trị mảng cho field không `multiple` lỗi `invalid`. Field bắt buộc mà mọi phần tử rỗng lỗi `blank`. | `app/models/custom_field.rb:322` |
| BR-CF-041 | Kiểm tra của format bỏ qua giá trị rỗng: field không bắt buộc luôn cho phép rỗng dù có `min_length` hay `regexp`. | `lib/redmine/field_format.rb:231` |
| BR-CF-042 | Giá trị chỉ gồm khoảng trắng **không** được coi là rỗng ở bước format, nhưng được coi là rỗng ở bước bắt buộc. | `lib/redmine/field_format.rb:232`, `app/models/custom_field.rb:335` |
| BR-CF-043 | Custom field chỉ được kiểm tra khi đối tượng mới, hoặc khi có thao tác gán custom field trong lần sửa này. Vì vậy issue cũ thiếu field bắt buộc mới thêm vẫn sửa được tiêu đề, miễn là yêu cầu không kèm giá trị custom field nào. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:127` |
| BR-CF-044 | Issue, TimeEntry, Project, Version chỉ kiểm tra field mà người đang thao tác **sửa được**. Field bắt buộc nhưng ẩn hoặc readonly không cản việc lưu. Người dùng để xét: tác giả khi tạo issue, người ghi journal khi sửa issue. | `app/models/issue.rb:892`, `app/models/time_entry.rb:276`, `app/models/project.rb:1032` |
| BR-CF-045 | Lỗi được gắn theo **tên** field: "`<tên field>` `<thông báo>`". | `app/models/custom_field_value.rb:66` |
| BR-CF-046 | Giá trị mặc định chỉ tự điền cho đối tượng mới. Với issue đã có, mặc định cũng được điền cho field vừa trở nên áp dụng do đổi dự án hoặc tracker. Đối tượng cũ không tự nhận mặc định khi field mới được thêm. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:113`, `app/models/issue.rb:312` |
| BR-CF-047 | Nếu yêu cầu gửi rõ giá trị rỗng cho field thì giá trị rỗng được giữ, không thay bằng mặc định. | `app/models/custom_value.rb:26` |
| BR-CF-048 | Field nhiều giá trị: mảng được chuyển thành chuỗi, bỏ phần tử rỗng, bỏ trùng, giữ thứ tự. Mảng rỗng được lưu thành một dòng `value = ''`. | `lib/redmine/field_format.rb:127` |
| BR-CF-049 | Lưu là thay thế toàn bộ: tập dòng `custom_values` của đối tượng trở thành đúng tập giá trị hiện tại; dòng không còn dùng bị xóa. Dòng có giá trị không đổi được giữ nguyên id. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:133` |
| BR-CF-050 | Nếu chỉ custom field thay đổi, `updated_on` của đối tượng vẫn được cập nhật. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:151` |
| BR-CF-051 | Khi đổi tracker hoặc dự án của issue, giá trị của field chung giữa hai bên được giữ. | `app/models/issue.rb:412`, `app/models/issue.rb:466` |
| BR-CF-052 | Có hai dạng đầu vào tương đương: `custom_field_values = {id: value}` và `custom_fields = [{id, value}]`. Phần tử thiếu `id` hoặc thiếu khóa `value` bị bỏ qua; id của field không áp dụng cũng bị bỏ qua. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:57-80` |
| BR-CF-053 | Sửa hàng loạt: chuỗi rỗng nghĩa là "không đổi"; giá trị đặc biệt `__none__` nghĩa là "xóa giá trị". Lựa chọn xóa không hiện với field bắt buộc. Format `attachment` không sửa hàng loạt được. | `app/controllers/application_controller.rb:457-478`, `lib/redmine/field_format.rb:331` |

### 4.5 Enumeration của field

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-060 | `name` bắt buộc, tối đa 255 ký tự; `position` là số nguyên. Tên **không** cần duy nhất. | `app/models/custom_field_enumeration.rb:23-25` |
| BR-CF-061 | Khi tạo, `position` luôn là số lớn nhất hiện có cộng 1, bỏ qua giá trị gửi lên. | `app/models/custom_field_enumeration.rb:80` |
| BR-CF-062 | Chỉ enumeration `active` được đưa ra để chọn. Giá trị không active mà đối tượng đang giữ vẫn hợp lệ và vẫn hiện trong ô chọn của đối tượng đó. | `lib/redmine/field_format.rb:804`, `lib/redmine/field_format.rb:875` |
| BR-CF-063 | Cập nhật danh sách là một giao dịch: một dòng lỗi thì hủy toàn bộ. Id không thuộc field bị bỏ qua. [QUIRK] Khi bị hủy vẫn chuyển hướng về danh sách mà không có thông báo lỗi. | `app/models/custom_field_enumeration.rb:54`, `app/controllers/custom_field_enumerations_controller.rb:44` |
| BR-CF-064 | Xóa enumeration đang được dùng mà không chọn giá trị thay thế: không xóa, hiện trang xác nhận yêu cầu chọn giá trị thay thế. Giá trị thay thế phải thuộc cùng field. | `app/controllers/custom_field_enumerations_controller.rb:52` |
| BR-CF-065 | Xóa có thay thế: mọi `custom_values` bằng id cũ được đổi sang id mới, rồi xóa. Không ghi journal, không đổi `updated_on` của đối tượng. | `app/models/custom_field_enumeration.rb:43` |
| BR-CF-066 | [QUIRK] Xóa enumeration đang là `default_value` không dọn `default_value`. Sau đó field không qua kiểm tra (`default_value` không nằm trong danh sách) cho đến khi admin chọn lại mặc định. | `app/models/custom_field_enumeration.rb:43`, `app/models/custom_field.rb:175` |
| BR-CF-067 | Field `enumeration` mới tạo chưa có lựa chọn nào. Sau khi tạo field, admin thêm lựa chọn ở trang riêng rồi mới đặt được mặc định. | `app/views/custom_fields/formats/_enumeration.erb:1` |

### 4.6 Bảng khả năng của 13 format

| Format | Nhiều giá trị | Filter | Kiểu filter | `searchable` | Sắp xếp | Nhóm | Tổng | Sửa hàng loạt | Dùng cho loại đối tượng |
|---|---|---|---|---|---|---|---|---|---|
| `string` | không | có | `string` | có | có | không | không | có | mọi loại |
| `text` | không | có | `text` | có | có | không | không | có | mọi loại |
| `link` | không | có | `string` | không | có | không | không | có | mọi loại |
| `int` | không | có | `integer` | không | có | có | có | có | mọi loại |
| `float` | không | có | `float` | không | có | không | có | có | mọi loại |
| `date` | không | có | `date` | không | có | có | không | có | mọi loại |
| `list` | có | có | `list_optional` | có | có | có | không | có | mọi loại |
| `bool` | không | có | `list_optional` | không | có | có | không | có | mọi loại |
| `enumeration` | có | có | `list_optional` | không | có | có | không | có | mọi loại |
| `user` | có | có | `list_optional` | không | có | có | không | có | Issue, TimeEntry, Version, Document, Project |
| `version` | có | có | `list_optional` | không | có | có | không | có | Issue, TimeEntry, Version, Document, Project |
| `attachment` | không | **không** | (không có) | không | có [QUIRK] | không | không | **không** | mọi loại |
| `progressbar` | không | có | `integer` | không | có | có | không | có | mọi loại |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-070 | Field đang bật `multiple` không sắp xếp và không nhóm được, bất kể format. | `app/models/custom_field.rb:261`, `app/models/custom_field.rb:269` |
| BR-CF-071 | Sắp xếp coi giá trị rỗng và không có giá trị là như nhau: chuỗi rỗng cho format văn bản, ngày, list; số 0 cho format số. | `lib/redmine/field_format.rb:357`, `lib/redmine/field_format.rb:493` |
| BR-CF-072 | Khi sắp xếp, giá trị của field mà người xem không được thấy ở dự án đó được coi là rỗng, tránh lộ thông tin qua thứ tự. | `lib/redmine/field_format.rb:369` |
| BR-CF-073 | Các tổng loại bỏ giá trị rỗng; ép giá trị về số thập phân 3 chữ số lẻ rồi cộng. | `lib/redmine/field_format.rb:505` |
| BR-CF-074 | [QUIRK] Format `attachment` sắp theo id file dạng chuỗi, không có ý nghĩa nghiệp vụ. Giao diện không cho bật `is_filter`, nhưng máy chủ không chặn: đặt `is_filter` trực tiếp thì field hiện thành filter kiểu `string`. | `lib/redmine/field_format.rb:1073`, `app/views/custom_fields/_form.html.erb:45` |

### 4.7 Chi tiết từng format

Quy ước: "rỗng" là chuỗi rỗng. "Ép kiểu" là giá trị dùng để hiển thị và so sánh trong ứng dụng; giá trị lưu trong DB luôn là chuỗi gốc. Các lỗi `invalid`, `too_short`, `too_long`, `not_a_number`, `not_a_date`, `inclusion`, `blank` là khóa thông báo.

#### 4.7.1 `string`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-100 | Kiểm tra, gom tất cả lỗi theo thứ tự: không khớp `regexp` thì `invalid`; ngắn hơn `min_length` thì `too_short`; `max_length > 0` và dài hơn thì `too_long`. `max_length = 0` nghĩa là không giới hạn. Độ dài tính theo ký tự, không theo byte. | `lib/redmine/field_format.rb:390` |
| BR-CF-101 | `regexp` khớp **bất kỳ đâu** trong chuỗi; admin phải tự thêm neo. | `lib/redmine/field_format.rb:394` |
| BR-CF-102 | Hiển thị HTML theo ưu tiên: có `url_pattern` thì là link; `text_formatting = 'full'` thì diễn giải wiki markup; còn lại là văn bản thuần (đã escape). | `lib/redmine/field_format.rb:413` |

Tùy chọn: `min_length`, `max_length`, `regexp`, `text_formatting`, `default_value`, `url_pattern`. Trên form, bật `text_formatting` sẽ khóa ô `url_pattern`.

#### 4.7.2 `text`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-105 | Kiểm tra giống `string`. Nhập bằng ô nhiều dòng. | `lib/redmine/field_format.rb:428` |
| BR-CF-106 | Hiển thị: `text_formatting = 'full'` thì diễn giải wiki markup; còn lại escape rồi chuyển dòng trống thành đoạn, xuống dòng thành ngắt dòng. Không có `url_pattern` trên form. | `lib/redmine/field_format.rb:434` |
| BR-CF-107 | Lịch sử thay đổi hiện dạng "đã cập nhật (diff)", không in giá trị cũ và mới. | `lib/redmine/field_format.rb:432` |
| BR-CF-108 | `full_width_layout = '1'` (chỉ issue): giá trị tách khỏi bảng thuộc tính, hiện thành khối riêng dưới phần mô tả; trong bản PDF cũng là khối riêng. | `app/models/custom_field.rb:246`, `app/helpers/issues_helper.rb:372` |

#### 4.7.3 `link`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-110 | Kiểm tra giống `string`. **Không** kiểm tra giá trị có phải URL hợp lệ. | `lib/redmine/field_format.rb:465` |
| BR-CF-111 | URL đích: có `url_pattern` thì thay token; không có thì dùng giá trị, thêm `http://` nếu giá trị không bắt đầu bằng `<chữ cái>://`. Vì vậy `javascript:alert(1)` thành `http://javascript:alert(1)`. | `lib/redmine/field_format.rb:470` |
| BR-CF-112 | Nhãn link là giá trị cắt còn 40 ký tự (kể cả dấu `...`). | `lib/redmine/field_format.rb:481` |

#### 4.7.4 `int`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-115 | Chạy kiểm tra `regexp`/độ dài trước, rồi kiểm tra dạng số: sau khi cắt khoảng trắng phải khớp `[+-]?` và các chữ số, nếu không thì `not_a_number`. Độ dài tính trên chuỗi, không phải giá trị số. | `lib/redmine/field_format.rb:528` |
| BR-CF-116 | [QUIRK] Biểu thức kiểm tra khớp theo **từng dòng**: chuỗi `"12\nabc"` hợp lệ. Bản viết lại nên khớp toàn chuỗi. | `lib/redmine/field_format.rb:530` |
| BR-CF-117 | Ép kiểu về số nguyên. Hiển thị bỏ số 0 đầu (`0012345` thành `12345`); `thousands_delimiter` thêm dấu phân cách theo ngôn ngữ. | `lib/redmine/field_format.rb:524`, `app/helpers/application_helper.rb:341` |

#### 4.7.5 `float`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-120 | Khi gán: nếu dấu thập phân của ngôn ngữ người dùng không phải `.`, thay dấu đó bằng `.`. Tiếng Pháp: `1,5` thành `1.5`; `1.234,5` thành `1.234.5` và lỗi. Tiếng Anh: `1,5` lỗi. | `lib/redmine/field_format.rb:133`, `lib/redmine/i18n.rb:112` |
| BR-CF-121 | Kiểm tra `regexp`/độ dài rồi kiểm tra số thực, sai thì `invalid` (không phải `not_a_number`). Nhận `.5`, `5.`, `1e3`, `1_000`; từ chối `NaN`. | `lib/redmine/field_format.rb:554` |
| BR-CF-122 | [QUIRK] `0x1A` hợp lệ nhưng ép kiểu thành `0.0`. Bản viết lại nên từ chối dạng thập lục phân và dấu `_`. | `lib/redmine/field_format.rb:546` |
| BR-CF-123 | Tổng làm tròn 2 chữ số lẻ. Hiển thị mỗi giá trị 2 chữ số lẻ; `thousands_delimiter` thêm phân cách hàng nghìn (`1234.567` thành `1,234.57`). | `lib/redmine/field_format.rb:550`, `app/helpers/application_helper.rb:310` |

#### 4.7.6 `date`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-125 | Phải đúng dạng `YYYY-MM-DD` và là ngày có thật, nếu không thì `not_a_date`. `2024-2-3` và `2024-02-30` lỗi. | `lib/redmine/field_format.rb:574` |
| BR-CF-126 | [QUIRK] `regexp`, `min_length`, `max_length` bị bỏ qua hoàn toàn dù có lưu. | `lib/redmine/field_format.rb:574` |
| BR-CF-127 | `default_value_mode = fixed_date`: mặc định là ngày cố định. `date_offset`: mặc định = ngày hôm nay theo múi giờ người dùng + N ngày, N có thể âm. | `app/models/custom_field.rb:134` |
| BR-CF-128 | Ở chế độ `date_offset`, `default_value` phải là số nguyên cơ số 10 hoặc rỗng, nếu không lỗi `default_value: not_a_number`. Khi lưu, khoảng trắng hai đầu bị cắt; mode khác `date_offset` được chuẩn hóa thành `fixed_date`. | `app/models/custom_field.rb:182`, `lib/redmine/field_format.rb:595` |

#### 4.7.7 `list`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-130 | `possible_values` phải có ít nhất một phần tử, nếu không lỗi `possible_values: blank`. | `lib/redmine/field_format.rb:726` |
| BR-CF-131 | Mỗi giá trị phải nằm trong `possible_values` **hoặc** trong giá trị đang lưu của đối tượng, nếu không lỗi `inclusion`. So khớp chính xác, có phân biệt hoa thường. Nhờ vậy bỏ một lựa chọn khỏi danh sách không làm hỏng đối tượng cũ, nhưng đối tượng mới không dùng được. | `lib/redmine/field_format.rb:733` |
| BR-CF-132 | Ô chọn gồm `possible_values` theo thứ tự cấu hình, thêm giá trị đang lưu nhưng đã bị gỡ khỏi danh sách. | `lib/redmine/field_format.rb:713` |
| BR-CF-133 | Ô chọn đơn: field không bắt buộc có dòng trống; field bắt buộc chỉ có dòng "Please select" khi không có mặc định. `edit_tag_style = check_box`: nhiều giá trị dùng checkbox, một giá trị dùng radio (thêm lựa chọn "none" nếu không bắt buộc). | `lib/redmine/field_format.rb:646`, `lib/redmine/field_format.rb:685` |
| BR-CF-134 | Đổi tên một lựa chọn trong `possible_values` **không** cập nhật giá trị đã lưu. Muốn đổi tên an toàn phải dùng format `enumeration`. | `app/models/custom_field.rb:216` |
| BR-CF-135 | Sắp xếp và nhóm theo chuỗi giá trị, không theo thứ tự cấu hình. | `lib/redmine/field_format.rb:743` |

#### 4.7.8 `bool`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-140 | Giá trị lưu: `'1'` = Yes, `'0'` = No, rỗng = chưa đặt (ba trạng thái). | `lib/redmine/field_format.rb:757` |
| BR-CF-141 | [QUIRK] Không kiểm tra giá trị: `2`, `yes`, `true` đều lưu được và hiển thị là No. Bản viết lại nên chỉ nhận `'0'`, `'1'`, rỗng. | `lib/redmine/field_format.rb:748` |
| BR-CF-142 | `edit_tag_style = check_box`: một checkbox, bỏ chọn gửi `'0'`, nên không còn trạng thái "chưa đặt". `radio`: nhóm radio. Mặc định: ô chọn. | `lib/redmine/field_format.rb:769` |

#### 4.7.9 `enumeration`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-145 | Giá trị là id enumeration. Hợp lệ khi thuộc các enumeration `active` của field, hoặc là giá trị đang lưu; nếu không thì `inclusion`. | `lib/redmine/field_format.rb:813` |
| BR-CF-146 | Sắp xếp theo `position`; nhóm theo id. | `lib/redmine/field_format.rb:829`, `app/models/custom_field_enumeration.rb:72` |
| BR-CF-147 | [QUIRK] Tìm giá trị theo tên (khi import) dùng `LIKE` không phân biệt hoa thường và không escape: ký tự `%`, `_` có tác dụng đại diện. Tính cả enumeration không active, nhưng giá trị đó sẽ bị BR-CF-145 từ chối. | `lib/redmine/field_format.rb:879` |

#### 4.7.10 `user`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-150 | Giá trị là id principal. Tập chọn được = principal của **dự án của đối tượng** có kiểu theo `possible_principals`: `user` = User; `group` = Group; `user_group` = cả hai. Giá trị lạ được coi là `user`. | `lib/redmine/field_format.rb:902`, `lib/redmine/field_format.rb:924` |
| BR-CF-151 | `user_role` khác rỗng: chỉ giữ principal có membership mang một trong các role đó. | `lib/redmine/field_format.rb:908` |
| BR-CF-152 | Đối tượng không có dự án: tập chọn rỗng, nên mọi giá trị mới đều lỗi `inclusion`. | `lib/redmine/field_format.rb:917` |
| BR-CF-153 | Giá trị đang lưu vẫn hợp lệ dù người đó đã rời dự án hoặc bị khóa. | `lib/redmine/field_format.rb:938` |
| BR-CF-154 | Ô chọn: field một giá trị có dòng "<< me >>" đứng đầu nếu người dùng hiện tại nằm trong tập chọn. Nếu có cả user và group thì chia hai nhóm. | `lib/redmine/field_format.rb:980`, `lib/redmine/field_format.rb:994` |
| BR-CF-155 | Sửa hàng loạt nhiều issue: tập chọn là **giao** của các dự án liên quan. | `lib/redmine/field_format.rb:903` |
| BR-CF-156 | Tìm theo từ khóa (import): so lần lượt login, email, "tên họ", rồi tên hiển thị. | `lib/redmine/field_format.rb:947`, `app/models/principal.rb:187` |

#### 4.7.11 `version`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-160 | Giá trị là id version. Tập chọn được = các version chia sẻ tới dự án của đối tượng (xem `03-projects.md`), lọc theo `version_status` nếu có. | `lib/redmine/field_format.rb:1044`, `lib/redmine/field_format.rb:1059` |
| BR-CF-161 | Khi không có đối tượng (ví dụ filter toàn cục): các version chia sẻ `system` mà người dùng thấy được. | `lib/redmine/field_format.rb:1051` |
| BR-CF-162 | Trong filter, liệt kê version ở **mọi** trạng thái, sắp theo trạng thái (open, locked, closed) rồi theo thứ tự version, nhãn "dự án - tên". | `lib/redmine/field_format.rb:1037` |
| BR-CF-163 | Version đang được dùng làm giá trị của bất kỳ field `version` nào thì không xóa được. | `app/models/version.rb:412`, `app/models/version.rb:446` |

#### 4.7.12 `attachment`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-165 | Giá trị là id attachment. Đầu vào là một trong ba dạng: `{file}` (tải lên trực tiếp), `{token}` (file đã tải trước), `{id}` hoặc chuỗi id (giữ file hiện có). | `lib/redmine/field_format.rb:1078` |
| BR-CF-166 | Dạng id chỉ được nhận khi attachment đang thuộc chính đối tượng đó, nếu không coi như rỗng. Điều này ngăn chiếm file của đối tượng khác. | `lib/redmine/field_format.rb:1116` |
| BR-CF-167 | File hoặc token không hợp lệ: lỗi `invalid`. | `lib/redmine/field_format.rb:1134` |
| BR-CF-168 | Có `extensions_allowed` mà đuôi file không nằm trong danh sách: lỗi `invalid (Allowed extensions: ...)`. [QUIRK] Bản ghi attachment đã được tạo trước bước kiểm tra nên còn lại dạng mồ côi cho tới lần dọn dẹp. Các giới hạn chung về file: xem `09-content-collaboration.md`. | `lib/redmine/field_format.rb:1140`, `lib/redmine/field_format.rb:1098` |
| BR-CF-169 | Sau khi lưu: file mới được gắn vào dòng `custom_values`; file cũ bị **xóa hẳn**. | `lib/redmine/field_format.rb:1153` |
| BR-CF-170 | Lịch sử thay đổi chỉ ghi "đã cập nhật", không hiện giá trị cũ và mới. | `lib/redmine/field_format.rb:1074` |

#### 4.7.13 `progressbar`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-175 | Giá trị là số nguyên 0 đến 100. Không phải chữ số thì `not_a_number`; ngoài khoảng thì `invalid`. `-1` nhận cả hai lỗi. | `lib/redmine/field_format.rb:1211` |
| BR-CF-176 | Máy chủ không yêu cầu giá trị là bội số của `ratio_interval` (giá trị `7` hợp lệ). `ratio_interval` chỉ quyết định các mức trong ô chọn: 0, bước, 2×bước, ..., 100. | `lib/redmine/field_format.rb:1234` |
| BR-CF-177 | `ratio_interval` rỗng khi lưu thì lấy `setting.issue_done_ratio_interval`. | `lib/redmine/field_format.rb:1226` |
| BR-CF-178 | Hiển thị HTML là thanh tiến độ; chữ phần trăm chỉ hiện ở trang chi tiết. Giá trị rỗng hiển thị như 0% trong HTML và rỗng ở dạng văn bản. | `lib/redmine/field_format.rb:1251` |

### 4.8 Mẫu URL, hiển thị, tìm kiếm, từ khóa

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-080 | Token trong `url_pattern`: `%value%` giá trị; `%id%` id đối tượng; `%project_id%`, `%project_identifier%` của dự án chứa đối tượng (rỗng nếu không có); `%m1%`, `%m2%`... nhóm bắt được khi khớp `regexp` với giá trị. Mọi giá trị thay vào được mã hóa phần trăm. | `lib/redmine/field_format.rb:279` |
| BR-CF-081 | `%mN%` chỉ được thay khi field có `regexp`; nhóm không khớp thì thay bằng rỗng. | `lib/redmine/field_format.rb:293` |
| BR-CF-082 | Field nhiều giá trị có `url_pattern`: mỗi giá trị một link, sắp theo chữ hiển thị, nối bằng ", ". HTML sinh ra luôn qua bộ làm sạch. | `lib/redmine/field_format.rb:251` |
| BR-CF-083 | Field nhiều giá trị khi ép kiểu: bỏ giá trị không còn bản ghi đích, rồi sắp theo thứ tự tự nhiên của kiểu. | `lib/redmine/field_format.rb:146` |
| BR-CF-084 | Tìm kiếm toàn văn: field `searchable` được tìm trong trang Search và filter `any_searchable`, chỉ trên các đối tượng mà người tìm thấy được field đó. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:101` |
| BR-CF-085 | Tìm giá trị theo từ khóa (import, mail đến): nếu format có danh sách lựa chọn, so nhãn không phân biệt hoa thường và trả về giá trị lưu; không khớp thì null. Format không có danh sách thì dùng nguyên từ khóa. | `lib/redmine/field_format.rb:175` |
| BR-CF-086 | Từ khóa cho field nhiều giá trị: tách theo dấu phẩy, ưu tiên khớp dài nhất, nên nhãn có dấu phẩy vẫn khớp được. Phần không khớp bị bỏ qua. | `lib/redmine/field_format.rb:192` |
| BR-CF-087 | Chi tiết custom field trong journal bị ẩn với người không thấy được field đó trong dự án của issue; email thông báo cũng áp dụng quy tắc này. | `app/models/journal.rb:122` |

### 4.9 Trang quản trị và API

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CF-090 | Mọi thao tác trên field và enumeration chỉ dành cho admin. API REST chỉ có danh sách field. | `app/controllers/custom_fields_controller.rb:24`, `app/controllers/custom_field_enumerations_controller.rb:24` |
| BR-CF-091 | Tạo mới không có `type` hoặc `type` sai: hiện trang chọn loại đối tượng. Format mặc định của form là `string`. | `app/controllers/custom_fields_controller.rb:47`, `app/controllers/custom_fields_controller.rb:101` |
| BR-CF-092 | Ô chọn format chỉ liệt kê format dùng được cho loại đối tượng. [QUIRK] Model không kiểm tra cặp này: gửi trực tiếp `field_format = user` cho UserCustomField vẫn lưu được. | `app/models/custom_field.rb:40`, `lib/redmine/field_format.rb:95` |
| BR-CF-093 | Bộ chọn role trên form chỉ gồm role gán được cho thành viên (không có Non member, Anonymous). | `app/views/custom_fields/_visibility_by_role_selector.html.erb:1` |
| BR-CF-094 | Tạo xong: "Create and continue" mở form mới cùng loại; ngược lại về danh sách, tab của loại đó. | `app/controllers/custom_fields_controller.rb:52` |
| BR-CF-095 | Xóa lỗi vì bất kỳ lý do gì: thông báo `error_can_not_delete_custom_field`, không xóa. | `app/controllers/custom_fields_controller.rb:88` |
| BR-CF-096 | API danh sách trả về mọi field: id, tên, mô tả, `customized_type`, `field_format`, ràng buộc, các cờ, `default_value` gốc, `possible_values` dạng `{value, label}`, kèm tracker, dự án (field issue) và role (4 loại có quyền theo role). Chi tiết: xem `12-rest-api.md`. | `app/views/custom_fields/index.api.rsb:1` |

## 5. Thuật toán

### 5.1 Đọc giá trị custom field của một đối tượng

```text
function customFieldValues(obj):
  result = []
  for field in applicableFields(obj) sorted by field.position:   # BR-CF-020, BR-CF-022
    rows = obj.customValues where customFieldId == field.id
    if rows is empty:
      initial = (obj.isNew or (obj is Issue and (obj.projectChanged or obj.trackerChanged)))
                ? field.defaultValue() : null
      rows = [initial]
    value = field.multiple ? rows.map(value) : rows.first.value
    result.add({field, value, previousValue: copy(value)})
  return result
```

### 5.2 Kiểm tra giá trị

```text
function validateCustomFields(obj, actingUser):
  if not obj.isNew and not obj.customFieldsAssigned: return           # BR-CF-043
  fields = editableFields(obj, actingUser) nếu obj là Issue/TimeEntry/Project/Version
           mọi field áp dụng nếu là loại khác
  for cfv in customFieldValues(obj) where cfv.field in fields:
    for message in validateValue(cfv): obj.errors.add(cfv.field.name, message)

function validateValue(cfv):
  field = cfv.field
  errors = formatErrors(field, cfv)          # theo từng format, mục 4.7
  if errors not empty: return errors
  if cfv.value is Array:
    if not field.multiple: errors.add("invalid")
    if field.isRequired and every element isBlank: errors.add("blank")
  else if field.isRequired and isBlank(cfv.value): errors.add("blank")
  return errors

function formatErrors(field, cfv):
  values = asArray(cfv.value) without ""     # chỉ bỏ chuỗi rỗng, giữ "  "
  switch field.format:
    string, text, link:  each v -> boundedErrors(field, v)
    int:                 each v -> boundedErrors + (v.trim matches ^[+-]?\d+$ ? [] : ["not_a_number"])
    float:               each v -> boundedErrors + (isFloatLiteral(v) ? [] : ["invalid"])
    progressbar:         each v -> boundedErrors + digits check + range 0..100
    date:                each v -> isRealDate(v, "YYYY-MM-DD") ? [] : ["not_a_date"]
    list:                values - previousValues - field.possibleValues not empty -> ["inclusion"]
    enumeration, user, version:
                         values - (selectableIds(field, obj) + existingIds(previousValues)) not empty -> ["inclusion"]
    bool:                values not in ["1","0"] -> được bỏ qua trong bản gốc (BR-CF-141)
    attachment:          BR-CF-167, BR-CF-168
  return unique(errors)
```

[RAILS] `bool` thừa kế lớp danh sách nhưng lớp đó không định nghĩa bộ kiểm tra, nên không có lỗi nào được sinh ra.

### 5.3 Lưu giá trị

```text
function saveCustomFields(obj):              # chạy sau khi obj đã lưu, cùng giao dịch
  target = []
  for cfv in customFieldValues(obj):
    if cfv.value is Array:
      for v in cfv.value: target.add(existingRow(field, v) or newRow(field, v))
    else:
      row = existingRow(field) or newRow(field); row.value = cfv.value; target.add(row)
  delete rows of obj not in target           # gồm giá trị của field không còn áp dụng
  save all target rows
  for row in target where format == attachment and row.value changed:
    gắn attachment mới vào row; xóa attachment cũ
  if obj has no other change and any row changed: touch obj.updatedOn
```

### 5.4 Khả năng nhìn thấy

```text
function customFieldVisible(field, project, user):
  if field.visible or user.admin: return true
  if field.type in [Issue, TimeEntry, Project, Version]:
    return intersects(field.roles, rolesForProject(user, project))
  return false
```

### 5.5 Đổi `multiple` từ `true` sang `false`

```text
on field saved with multiple: true -> false:
  for each object having several rows of this field:
    keep the row with the highest id; delete the others     # không ghi journal
```

Nguồn: `app/models/custom_field.rb:378`. Giao diện hiện cảnh báo `text_turning_multiple_off` trước khi lưu.

## 6. Luồng xử lý

### 6.1 Kiểm tra giá trị khi lưu đối tượng

```mermaid
flowchart TD
  A["Yêu cầu tạo hoặc sửa đối tượng"] --> B["Lọc bỏ field người dùng không sửa được"]
  B --> C["Chuẩn hóa giá trị theo format"]
  C --> D{"Đối tượng mới, hoặc có gán custom field?"}
  D -- "Không" --> S["Lưu, không kiểm tra custom field"]
  D -- "Có" --> E["Lấy field áp dụng và sửa được"]
  E --> F{"Còn field?"}
  F -- "Hết" --> G{"Có lỗi nào?"}
  F -- "Còn" --> H["Kiểm tra theo format, bỏ qua giá trị rỗng"]
  H --> I{"Format có lỗi?"}
  I -- "Có" --> X["Ghi lỗi theo tên field"]
  I -- "Không" --> J{"Mảng cho field không multiple?"}
  J -- "Có" --> X1["Lỗi invalid"]
  J -- "Không" --> K{"is_required và rỗng?"}
  X1 --> K
  K -- "Có" --> X2["Lỗi blank"]
  K -- "Không" --> F
  X --> F
  X2 --> F
  G -- "Có" --> Z["Từ chối lưu, trả danh sách lỗi"]
  G -- "Không" --> S2["Lưu đối tượng và thay toàn bộ custom_values"]
```

### 6.2 Xóa một lựa chọn enumeration

```mermaid
flowchart TD
  A["Admin bấm xóa lựa chọn"] --> P{"Là admin?"}
  P -- "Không" --> P1["403 hoặc chuyển tới đăng nhập"]
  P -- "Có" --> B{"Field và lựa chọn tồn tại?"}
  B -- "Không" --> B1["404"]
  B -- "Có" --> C{"reassign_to_id thuộc cùng field?"}
  C -- "Có" --> D["Đổi mọi giá trị cũ sang id mới"]
  C -- "Không" --> E{"Lựa chọn đang được dùng?"}
  E -- "Có" --> F["Hiện trang chọn giá trị thay thế"]
  F --> C
  E -- "Không" --> G["Xóa lựa chọn"]
  D --> G
  G --> H["Về danh sách lựa chọn"]
```

### 6.3 Tải file vào field `attachment`

```mermaid
sequenceDiagram
  actor U as Người dùng
  participant S as Máy chủ
  participant A as Attachment
  U->>S: Tải file lên trước
  S->>A: Tạo bản ghi chưa có container
  S-->>U: token
  U->>S: Lưu đối tượng với token
  S->>A: Tìm theo token
  alt Token sai
    S-->>U: Lỗi invalid
  else Đuôi file không được phép
    S-->>U: Lỗi invalid kèm danh sách đuôi
  else Hợp lệ
    S->>A: Gắn container là dòng custom_values
    S->>A: Xóa file cũ nếu có
    S-->>U: Lưu thành công
  end
```

## 7. Tác động phụ và xóa dây chuyền

| Mã | Sự kiện | Hậu quả | Nguồn |
|---|---|---|---|
| BR-CF-200 | Xóa field | Xóa toàn bộ `custom_values` và enumeration của field, xóa liên kết role, tracker, dự án. Không hỏi field có đang được dùng không, không ghi journal. | `app/models/custom_field.rb:24-31` |
| BR-CF-201 | Xóa IssueCustomField | Xóa thêm các workflow permission của field đó. | `app/models/issue_custom_field.rb:34` |
| BR-CF-202 | Xóa field `attachment` | [QUIRK] Dòng giá trị bị xóa nhưng file và bản ghi attachment còn lại, trỏ tới container không tồn tại. | `app/models/custom_field.rb:28` |
| BR-CF-203 | Xóa field đang dùng trong query đã lưu | Query giữ nguyên định nghĩa. Filter theo field đó bị **bỏ qua** (kết quả rộng hơn), cột, nhóm và sắp xếp theo field đó cũng bị bỏ qua. | `app/models/query.rb:1190` |
| BR-CF-204 | Lịch sử sau khi xóa field | Journal detail cũ vẫn còn, `prop_key` trỏ tới id không tồn tại. Cách hiển thị: xem `04-issues.md`. | `app/models/journal.rb:122` |
| BR-CF-205 | Tắt `multiple` | Mỗi đối tượng chỉ giữ dòng giá trị có id lớn nhất. | `app/models/custom_field.rb:378` |
| BR-CF-206 | Đổi `regexp`, độ dài, `is_required`, `possible_values`, `extensions_allowed` | Không kiểm tra lại dữ liệu cũ. Dữ liệu cũ chỉ bị kiểm tra ở lần sửa có gán custom field. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:127` |
| BR-CF-207 | Chuyển `visible` thành `true` | Xóa danh sách role. Chuyển lại `false` phải chọn role từ đầu. | `app/models/custom_field.rb:49` |
| BR-CF-208 | Xóa user hoặc group | Xóa mọi giá trị của field `user` bằng id đó, không ghi journal. | `app/models/principal.rb:215` |
| BR-CF-209 | Xóa đối tượng mang field | Xóa mọi `custom_values` của đối tượng và file của field `attachment`. | `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:32-42`, `lib/plugins/acts_as_customizable/lib/acts_as_customizable.rb:181` |
| BR-CF-210 | Sao chép dự án | Issue mới giữ giá trị custom field; giá trị format `version` trỏ tới version của dự án cũ được đổi sang version tương ứng của bản sao. | `app/models/project.rb:1195-1216` |
| BR-CF-211 | Kế thừa enumeration hệ thống theo dự án (TimeEntryActivity) | Hệ thống so custom field để biết bản riêng của dự án có khác bản chung không: xem `07-time-tracking.md`. | `app/models/enumeration.rb:121` |

## 8. Setting và permission liên quan

| Loại | Tên | Dùng ở |
|---|---|---|
| Quyền | admin | mọi thao tác quản trị field |
| Dữ liệu role | `custom_fields_roles` | BR-CF-031 đến BR-CF-033 |
| Workflow permission | `readonly`, `required` theo field | BR-CF-034, xem `04-issues.md` |
| Setting | `show_custom_fields_on_registration` | BR-CF-037 |
| Setting | `issue_done_ratio_interval` | BR-CF-177 |
| Setting | `text_formatting` | diễn giải markup khi `text_formatting = 'full'` |
| Setting | `date_format`, ngôn ngữ, múi giờ người dùng | hiển thị ngày, dấu thập phân, "hôm nay" |

Không có permission riêng cho custom field: ai sửa được đối tượng thì sửa được field mà họ nhìn thấy, trừ giới hạn của workflow.

## 9. Kịch bản nghiệm thu

| # | Given | When | Then |
|---|---|---|---|
| 1 | Field `string`, min 3, max 5, regexp `^[a-z]+$` | gán `AB` | hai lỗi theo thứ tự: `invalid`, `too_short` |
| 2 | Field `string`, `max_length = 0` | gán chuỗi 1000 ký tự | hợp lệ |
| 3 | Field không bắt buộc, `min_length = 3` | gán rỗng | hợp lệ |
| 4 | Field `date` | gán `2024-02-30` | lỗi `not_a_date` |
| 5 | Field `date`, `date_offset`, mặc định `-5`, hôm nay 2024-05-10 theo múi giờ người dùng | mở form tạo mới | ô ngày có sẵn `2024-05-05` |
| 6 | Field `list` `[a, b]`, issue đang có `a`; admin đổi danh sách thành `[b]` | sửa issue, giữ `a` | hợp lệ, ô chọn vẫn có `a` |
| 7 | Như 6 | tạo issue mới với `a` | lỗi `inclusion` |
| 8 | Field `list` nhiều giá trị | gán `[a, b, a, '']` | lưu hai dòng `a`, `b` |
| 9 | Issue có hai dòng giá trị `b` (id 10), `c` (id 11) | tắt `multiple` | còn `c` |
| 10 | Field chỉ gắn tracker Bug, issue Bug có giá trị `D` | đổi issue sang Feature và lưu | dòng giá trị bị xóa; field của Feature nhận mặc định |
| 11 | Thêm field bắt buộc mới, issue cũ chưa có giá trị | sửa tiêu đề, không gửi custom field | lưu được |
| 12 | Như 11 | sửa, có gửi một custom field khác | lỗi "`<tên field>` cannot be blank" |
| 13 | Field issue `visible = false`, role Manager | Developer mở issue | không thấy field; field không có trong form, journal, export |
| 14 | Như 13, field bắt buộc | Developer tạo issue | tạo được; field nhận mặc định |
| 15 | IssueCustomField `visible = false`, không chọn role | lưu | lỗi "Roles cannot be blank" |
| 16 | Enumeration `A` đang dùng ở 3 issue | xóa `A`, chọn thay bằng `B` | 3 issue có `B`, `A` biến mất, không có journal mới |
| 17 | Như 16 | xóa `A` không chọn thay thế | hiện trang xác nhận, chưa xóa |
| 18 | Field `user`, `user_role = [Manager]` | chọn Developer của dự án | lỗi `inclusion` |
| 19 | Field `float`, người dùng tiếng Pháp | nhập `1,5` | lưu `1.5` |
| 20 | Field `string`, `url_pattern = http://x/%value%/%m1%`, `regexp = ^(\w)` | hiển thị `a b` | link `http://x/a%20b/a` |
| 21 | Field `attachment`, `extensions_allowed = txt` | tải `a.png` | lỗi `invalid (Allowed extensions: txt)` |
| 22 | Field đã lưu format `string` | gửi `field_format = int` | lưu thành công, format vẫn là `string` |
| 23 | Version V là giá trị của một field `version` | xóa V | bị từ chối |

