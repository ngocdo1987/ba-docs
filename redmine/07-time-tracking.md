# 07. Ghi nhận thời gian (Time tracking)

Mã rule: `BR-TIME-xxx`. Quy ước chung xem [CONVENTIONS.md](CONVENTIONS.md).

## 1. Mục đích và phạm vi

Module này cho phép người dùng ghi số giờ đã làm (*time entry*) vào một project, có thể gắn với một issue, kèm loại hoạt động (*activity*) và ngày làm. Từ dữ liệu đó hệ thống tính giờ đã dùng trên issue, version, project và lập báo cáo.

Tài liệu này gồm: vòng đời time entry, mọi validation, cách đọc chuỗi giờ, quyền xem/sửa, ghi hộ người khác, activity mặc định và activity riêng theo project, các màn hình danh sách/sửa hàng loạt/báo cáo, và các phép tính giờ.

Phần do file khác quản lý:

| Nội dung | File |
|---|---|
| Cơ chế role, quyền, project đóng/lưu trữ | [01-authorization.md](01-authorization.md) |
| Enumeration nói chung, công thức % hoàn thành của version | [03-projects.md](03-projects.md) |
| Form sửa issue, xóa issue, chuyển issue | [04-issues.md](04-issues.md) |
| Custom field | [05-custom-fields.md](05-custom-fields.md) |
| Bộ lọc, cột, nhóm của `TimeEntryQuery`; import time entry | [06-queries-import-export.md](06-queries-import-export.md) |
| Webhook của time entry | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| Cú pháp ghi giờ trong commit message | [11-repositories.md](11-repositories.md) |
| Định dạng REST API | [12-rest-api.md](12-rest-api.md) |

## 2. Thực thể và thuộc tính nghiệp vụ

### 2.1 `time_entries`

| Thuộc tính | Ý nghĩa | Bắt buộc | Ràng buộc / mặc định |
|---|---|---|---|
| `project_id` | Project nhận giờ | Có | Nếu trống mà có issue thì lấy project của issue |
| `issue_id` | Issue liên quan | Tùy setting `timelog_required_fields` | Phải cùng project với time entry |
| `user_id` | Người **đã làm** việc | Có | Khi tạo qua `create`: mặc định là người đang đăng nhập |
| `author_id` | Người **nhập** bản ghi | Có | Nếu trống khi validate: gán người đang đăng nhập. Không gán được từ request |
| `activity_id` | Loại hoạt động (`TimeEntryActivity`) | Có | Mặc định theo mục 5.3 |
| `hours` | Số giờ, số thực | Có | Lưu giá trị thô, khi đọc làm tròn đến phút (BR-TIME-022) |
| `spent_on` | Ngày làm (chỉ ngày) | Có | `create`/`new`: mặc định là hôm nay theo múi giờ người đăng nhập |
| `comments` | Ghi chú | Tùy setting | Tối đa 1024 ký tự |
| `tyear`, `tmonth`, `tweek` | Năm, tháng dương lịch và **tuần ISO** của `spent_on` | Tự tính | Gán lại mỗi khi gán `spent_on`; `null` nếu ngày không hợp lệ |
| `created_on`, `updated_on` | Thời điểm tạo/sửa | Tự động | |
| custom field | `TimeEntryCustomField` | Theo định nghĩa field | Xem BR-TIME-050 trở đi |

[QUIRK] `tyear` là năm dương lịch còn `tweek` là số tuần ISO. Ngày 2021-01-01 có `tyear=2021`, `tweek=53`, nên sắp xếp danh sách theo cột "tuần" (`tyear`, `tweek`) sẽ đặt ngày này ở cuối năm 2021.

### 2.2 `TimeEntryActivity`

Là một loại `Enumeration` (`type = 'TimeEntryActivity'`). Có hai dạng:

- **Activity hệ thống** (shared): `project_id = null`, dùng cho mọi project.
- **Activity riêng của project** (override): có `project_id`, và `parent_id` trỏ tới activity hệ thống mà nó thay thế trong project đó.

```mermaid
erDiagram
    PROJECT ||--o{ TIME_ENTRY : "nhận giờ"
    ISSUE |o--o{ TIME_ENTRY : "gắn với"
    USER ||--o{ TIME_ENTRY : "user_id (người làm)"
    USER ||--o{ TIME_ENTRY : "author_id (người nhập)"
    TIME_ENTRY_ACTIVITY ||--o{ TIME_ENTRY : "phân loại"
    PROJECT |o--o{ TIME_ENTRY_ACTIVITY : "override riêng"
    TIME_ENTRY_ACTIVITY |o--o{ TIME_ENTRY_ACTIVITY : "parent_id"
    ROLE }o--o| TIME_ENTRY_ACTIVITY : "default_time_entry_activity_id"
```

## 3. Vòng đời

Time entry không có trạng thái. Nó chỉ được tạo, sửa, chuyển project, hoặc xóa hẳn (không có thùng rác, không có journal ghi lại thay đổi).

## 4. Business rule

### 4.1 Validation khi lưu

Mọi lỗi được gom lại và trả về cùng lúc, không dừng ở lỗi đầu tiên.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-001 | Bắt buộc có `author_id`, `user_id`, `activity_id`, `project_id`, `hours`, `spent_on`. Thiếu trường nào báo lỗi `blank` trên trường đó. | `app/models/time_entry.rb:51` |
| BR-TIME-002 | Nếu `timelog_required_fields` chứa `issue_id` thì `issue_id` bắt buộc (`blank`). | `app/models/time_entry.rb:52` |
| BR-TIME-003 | Nếu `timelog_required_fields` chứa `comments` thì `comments` bắt buộc (`blank`). Chuỗi chỉ có khoảng trắng cũng tính là trống. | `app/models/time_entry.rb:53` |
| BR-TIME-004 | `hours` phải là số. Giá trị nhập không đọc được theo bảng 5.1 báo lỗi trên `hours`, nội dung "is invalid". | `app/models/time_entry.rb:54` |
| BR-TIME-005 | `hours < 0` báo lỗi `invalid` trên `hours`. | `app/models/time_entry.rb:190` |
| BR-TIME-006 | `hours = 0` (sau khi làm tròn đến phút) chỉ bị từ chối khi `timelog_accept_0_hours` tắt **và** giá trị `hours` vừa bị thay đổi. Lỗi `invalid` trên `hours`. Bản ghi 0 giờ có sẵn vẫn sửa được các trường khác. | `app/models/time_entry.rb:191` |
| BR-TIME-007 | Giới hạn giờ mỗi ngày: chỉ kiểm tra khi `hours` thay đổi và `timelog_max_hours_per_day > 0`. Tổng giờ của **mọi time entry khác** cùng `user_id` và cùng `spent_on` (mọi project, kể cả project người nhập không thấy được) cộng với `hours` mới mà **lớn hơn** giới hạn thì báo lỗi `error_exceeds_maximum_hours_per_day` trên `base`, kèm số giờ đã ghi và giới hạn (định dạng theo `timespan_format`). Bằng đúng giới hạn thì hợp lệ. | `app/models/time_entry.rb:193`, `app/models/time_entry.rb:299` |
| BR-TIME-008 | [QUIRK] Đổi `spent_on` hoặc `user_id` mà không đổi `hours` thì không kiểm tra giới hạn ngày, nên có thể vượt giới hạn bằng cách này. | `app/models/time_entry.rb:194` |
| BR-TIME-009 | `timelog_max_hours_per_day = 0` hoặc số âm nghĩa là không giới hạn. | `app/models/time_entry.rb:194` |
| BR-TIME-010 | `spent_on` gửi dạng chuỗi phải khớp chính xác `YYYY-MM-DD` (cho phép hậu tố ` 00:00:00`) và là ngày có thật; nếu không báo `not_a_date`. Chuỗi không chuyển được thành ngày còn làm phát sinh thêm lỗi `blank`. | `app/models/time_entry.rb:56`, `app/validators/date_validator.rb:21` |
| BR-TIME-011 | Khi `timelog_accept_future_dates` tắt và `spent_on` vừa thay đổi: ngày lớn hơn hôm nay **theo múi giờ của `user`** (người làm, không phải người nhập) báo lỗi `error_spent_on_future_date` trên `base`. | `app/models/time_entry.rb:211` |
| BR-TIME-012 | Khi `timelog_accept_closed_issues` tắt: nếu issue đang đóng và đã đóng từ trước trong DB thì báo lỗi `error_spent_on_closed_issue` trên `base`. Kiểm tra ở **mọi lần lưu**, kể cả chỉ sửa ghi chú. Ghi giờ trong cùng thao tác vừa đóng issue thì được phép. Xóa time entry không bị chặn. | `app/models/time_entry.rb:214` |
| BR-TIME-013 | `comments` dài tối đa 1024 ký tự (`too_long`). | `app/models/time_entry.rb:55` |
| BR-TIME-014 | Không có project báo lỗi `invalid` trên `project_id`, cùng lúc với `blank` nếu `project_id` trống. | `app/models/time_entry.rb:205` |
| BR-TIME-015 | Issue không tồn tại, hoặc issue thuộc project khác với project của time entry, báo lỗi `invalid` trên `issue_id`. | `app/models/time_entry.rb:209` |
| BR-TIME-016 | Khi `activity_id` thay đổi và có project: activity phải nằm trong danh sách activity **đang bật** của project (BR-TIME-070), nếu không báo `inclusion` trên `activity_id`. Activity không đổi thì không kiểm tra, nên entry cũ dùng activity đã tắt vẫn sửa được. | `app/models/time_entry.rb:210` |

### 4.2 Nhận dữ liệu từ người dùng (gán có kiểm soát)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-020 | Chỉ nhận từ request: `user_id`, `hours`, `comments`, `project_id`, `issue_id`, `activity_id`, `spent_on`, `custom_field_values`, `custom_fields`. Trường khác (vd `author_id`) bị bỏ qua, không báo lỗi. | `app/models/time_entry.rb:79` |
| BR-TIME-021 | `hours` dạng chuỗi được đọc theo bảng 5.1. Đọc không được thì giữ nguyên chuỗi gốc để báo lỗi. | `app/models/time_entry.rb:219` |
| BR-TIME-022 | Giá trị `hours` khi đọc ra luôn được làm tròn đến phút gần nhất: `round(hours * 60) / 60`, giữ ở dạng phân số chính xác. 59 phút 29 giây thành 59 phút; 59 phút 30 giây thành 60 phút. Nhờ vậy 10 phút + 10 phút + 40 phút cộng đúng 1 giờ. | `app/models/time_entry.rb:223` |
| BR-TIME-023 | [QUIRK] DB lưu giá trị thô chưa làm tròn; các phép `SUM` chạy trên giá trị thô. Tổng có thể lệch nhẹ so với cộng các giá trị đang hiển thị. | `app/models/time_entry.rb:219` |
| BR-TIME-024 | Khi `issue_id` thay đổi và issue tồn tại: người gán phải thấy được issue và có quyền `log_time` trên project của issue; nếu không, đánh dấu issue không hợp lệ (lỗi `invalid` trên `issue_id`). | `app/models/time_entry.rb:132` |
| BR-TIME-025 | Nếu issue hợp lệ, request không gửi `project_id` (hoặc gửi trống) và project của issue khác project hiện tại thì time entry tự chuyển sang project của issue. Nếu request có `project_id` thì giữ nguyên và BR-TIME-015 sẽ báo lỗi khi lệch. | `app/models/time_entry.rb:134` |
| BR-TIME-026 | Ngoại lệ khi vừa đổi người được giao vừa ghi giờ trên form issue: nếu người dùng là người được giao **trước đó** và chỉ mất quyền thấy issue vì đổi người giao, thì xét quyền thấy issue theo người được giao cũ. | `app/models/time_entry.rb:138` |
| BR-TIME-027 | Khi `project_id` thay đổi, người gán phải có quyền `log_time` ở project mới; nếu không báo `invalid` trên `project_id`. | `app/models/time_entry.rb:149` |
| BR-TIME-028 | Custom field mà người dùng không thấy được sẽ giữ giá trị cũ, dù request có gửi giá trị. | `app/models/time_entry.rb:161` |
| BR-TIME-029 | [QUIRK] Gửi `hours` là `"NaN"` hoặc `"Infinity"` làm server lỗi 500 thay vì lỗi validation. Bản mới nên trả lỗi `invalid`. | `app/models/time_entry.rb:223` |

### 4.3 Ghi giờ cho người khác

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-030 | Khi `user_id` thay đổi và khác `author_id`, người gán phải có quyền `log_time_for_other_users` trên project của time entry; nếu không báo `invalid` trên `user_id` (không âm thầm bỏ qua). | `app/models/time_entry.rb:154` |
| BR-TIME-031 | Ngoài ra `user_id` mới (khác `author_id`) phải nằm trong danh sách **người có thể chọn** (BR-TIME-032), nếu không báo `invalid` trên `user_id`. | `app/models/time_entry.rb:206` |
| BR-TIME-032 | Danh sách người có thể chọn: thành viên của project đang hoạt động (không khóa) có ít nhất một role với quyền `log_time`, sắp theo thứ tự tên; cộng thêm người đang đăng nhập nếu chưa có trong danh sách. Không có project thì chỉ gồm người đang đăng nhập. | `app/models/time_entry.rb:283` |
| BR-TIME-033 | Dropdown khi sửa còn thêm người đang gắn với entry, dù người đó đã bị khóa hoặc rời project. Giữ nguyên người này vẫn lưu được vì `user_id` không đổi. | `app/helpers/timelog_helper.rb:43` |
| BR-TIME-034 | [QUIRK] Gán `user_id` bằng `author_id` luôn được chấp nhận, không cần quyền. Vì vậy người có quyền sửa có thể chuyển entry về cho người đã nhập nó. | `app/models/time_entry.rb:154` |
| BR-TIME-035 | Form chỉ hiện ô chọn người khi có quyền `log_time_for_other_users` trên project của trang. Ở trang ghi giờ toàn cục (chưa biết project) ô này không bao giờ hiện, kể cả với admin. Không có quyền thì trang sửa chỉ hiện tên người làm dạng chữ. | `app/views/timelog/_form.html.erb:22` |

### 4.4 Quyền xem

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-040 | Xem time entry cần quyền `view_time_entries` trên project. Mức xem do `roles.time_entries_visibility` của từng role quyết định: `all` thấy tất cả; `own` chỉ thấy entry có `user_id` là chính mình. Có nhiều role thì lấy mức rộng nhất. Admin thấy tất cả ở project có bật module `time_tracking`. | `app/models/time_entry.rb:88`, `app/models/time_entry.rb:108` |
| BR-TIME-041 | "Của mình" xét theo `user_id`, không theo `author_id`: người nhập hộ với mức `own` sẽ không thấy entry vừa nhập cho người khác. | `app/models/time_entry.rb:93` |
| BR-TIME-042 | [QUIRK] Khách ẩn danh với mức `own`: truy vấn danh sách trả về rỗng, nhưng kiểm tra từng bản ghi lại cho phép xem entry gán cho user Anonymous (có thể xuất hiện sau khi xóa user). Nên chọn cách chặt hơn: không cho xem. | `app/models/time_entry.rb:92`, `app/models/time_entry.rb:112` |
| BR-TIME-043 | Danh sách và báo cáo chỉ nối thông tin issue khi người xem thấy được issue. Issue không thấy được thì các cột tracker, status, version... để trống và không lọc/sắp xếp theo được; số `#id` vẫn hiện. | `app/models/time_entry.rb:67` |

### 4.5 Quyền sửa, xóa

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-045 | Sửa/xóa được khi **thấy được** entry và: có quyền `edit_time_entries` trên project, hoặc là người làm (`user_id`) và có quyền `edit_own_time_entries`. | `app/models/time_entry.rb:249` |
| BR-TIME-046 | Người nhập hộ (`author_id`) không có quyền sửa chỉ vì đã nhập. Phải có `edit_time_entries`. | `app/models/time_entry.rb:249` |
| BR-TIME-047 | Sửa entry không đòi quyền `log_time`, trừ khi chuyển sang project hoặc issue khác (BR-TIME-024, BR-TIME-027). | `app/models/time_entry.rb:131` |
| BR-TIME-048 | Với project đã đóng, chỉ quyền dạng đọc còn hiệu lực, nên không tạo, sửa, xóa được. Xem [01-authorization.md](01-authorization.md). | `lib/redmine/preparation.rb:93` |

### 4.6 Custom field của time entry

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-050 | Người dùng thấy và sửa được custom field khi field để hiển thị cho mọi người, hoặc là admin, hoặc có một role trên project nằm trong danh sách role của field. Thấy được đồng nghĩa sửa được. | `app/models/time_entry_custom_field.rb:25`, `app/models/time_entry.rb:256` |
| BR-TIME-051 | Chỉ validate custom field mà người dùng hiện tại thấy được, và chỉ khi tạo mới hoặc khi có giá trị custom field thay đổi. Field bắt buộc nhưng bị ẩn không chặn việc lưu. | `app/models/time_entry.rb:276` |
| BR-TIME-052 | Field không hiển thị cho mọi người phải chọn ít nhất một role khi cấu hình. | `app/models/time_entry_custom_field.rb:29` |

### 4.7 Tạo time entry (`new`, `create`)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-055 | Có ba điểm vào: toàn cục (`/time_entries`), theo project (`/projects/:id/time_entries`), theo issue (`/issues/:id/time_entries`). Theo issue thì project lấy từ issue. Issue/project không tồn tại trả 404 (khách ẩn danh với project không tồn tại thì bị chuyển sang đăng nhập). | `app/controllers/timelog_controller.rb:299`, `app/controllers/application_controller.rb:389` |
| BR-TIME-056 | Quyền vào: có project thì cần `log_time` trên project đó; không có project thì cần `log_time` ở ít nhất một role bất kỳ. `log_time` chỉ dành cho người đã đăng nhập. | `app/controllers/timelog_controller.rb:28`, `lib/redmine/preparation.rb:93` |
| BR-TIME-057 | Giá trị khởi tạo khi `create`: `author` và `user` là người đăng nhập, `spent_on` là hôm nay theo múi giờ của họ, `project`/`issue` theo đường dẫn. Dữ liệu request ghi đè lên. | `app/controllers/timelog_controller.rb:115` |
| BR-TIME-058 | Sau khi gán dữ liệu, nếu entry có project mà người dùng không có `log_time` ở đó thì trả 403 ngay, không trả lỗi validation. | `app/controllers/timelog_controller.rb:121` |
| BR-TIME-059 | Form `new` được gọi lại (POST, dạng JS) mỗi khi đổi project hoặc issue để tải lại danh sách activity và activity mặc định. Đổi project thì ô issue bị xóa trắng. | `app/views/timelog/_form.html.erb:46`, `app/views/timelog/new.js.erb:1` |
| BR-TIME-060 | Lưu thành công (HTML): về `back_url` nếu hợp lệ, nếu không về danh sách time entry của project. API: 201 kèm nội dung bản ghi. | `app/controllers/timelog_controller.rb:129` |
| BR-TIME-061 | "Tạo và tiếp tục" (`continue`): mở lại form mới và điền sẵn `project_id` như người dùng đã gửi, `issue_id`, `spent_on`, `activity_id` của entry vừa lưu, và giữ `back_url`. **Không** giữ `hours`, `comments`, `user_id`, custom field. | `app/controllers/timelog_controller.rb:133` |
| BR-TIME-062 | Form tiếp theo của "Tạo và tiếp tục" giữ đúng điểm vào: có `project_id` trên URL thì về form của project (điền thêm `project_id` nếu thiếu); có `issue_id` thì về form của issue; còn lại về form toàn cục. | `app/controllers/timelog_controller.rb:143` |
| BR-TIME-063 | Lưu lỗi: HTML hiện lại form kèm lỗi (HTTP 200); API trả 422 với danh sách lỗi. Issue không được phép thấy thì chỉ báo issue không hợp lệ, không lộ tiêu đề. | `app/controllers/timelog_controller.rb:159`, `app/views/timelog/_form.html.erb:17` |

### 4.8 Activity theo project

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-070 | Activity dùng được trong project = activity hệ thống **không bị override** trong project + activity riêng của project, chỉ lấy loại `active`, sắp theo `position`. Override đã tắt thì activity hệ thống tương ứng cũng không dùng được trong project đó. | `app/models/project.rb:275` |
| BR-TIME-071 | Không có project thì danh sách là các activity hệ thống đang bật. | `app/models/time_entry_activity.rb:36` |
| BR-TIME-072 | Lưu tab "Activities" của project (quyền `manage_project_activities`): với dòng là activity hệ thống, chỉ tạo override khi trạng thái `active` hoặc giá trị custom field khác với bản hệ thống. Override lấy `name` và `position` của bản hệ thống. | `app/models/project.rb:315`, `app/models/enumeration.rb:110` |
| BR-TIME-073 | Khi tạo override, mọi time entry **của project đó** đang dùng activity hệ thống được chuyển sang override (cập nhật trực tiếp, không chạy validation). | `app/models/project.rb:325` |
| BR-TIME-074 | Dòng đã là override thì cập nhật trực tiếp `active` và custom field. Id không thuộc project, hoặc cập nhật không hợp lệ, bị bỏ qua mà không báo lỗi. | `app/models/project.rb:306` |
| BR-TIME-075 | Toàn bộ lần lưu nằm trong một transaction: một override tạo lỗi thì hủy hết, không entry nào bị chuyển. Khi đó không có thông báo thành công nhưng cũng không có thông báo lỗi [QUIRK]. | `app/models/project.rb:290`, `app/controllers/project_enumerations_controller.rb:24` |
| BR-TIME-076 | "Đặt lại" (reset): xóa mọi override của project; time entry đang dùng override được chuyển về activity hệ thống cha. | `app/controllers/project_enumerations_controller.rb:32` |
| BR-TIME-077 | Activity hệ thống được tính là "đang dùng" nếu chính nó hoặc override nào của nó có time entry. Khi xóa kèm chọn activity thay thế, time entry của cả nó và các override được chuyển sang activity thay thế. Đang dùng mà không chọn activity thay thế thì không xóa được. | `app/models/time_entry_activity.rb:48`, `app/models/enumeration.rb:139` |
| BR-TIME-078 | Đổi tên hoặc vị trí activity hệ thống thì các override đang có **cùng tên cũ** được đổi tên theo; vị trí của mọi override luôn theo bản cha. | `app/models/enumeration.rb:143` |
| BR-TIME-079 | Dropdown activity có dòng trống "--- Please select ---" khi entry đang dùng activity đã tắt, hoặc khi danh sách không có activity nào đánh dấu `is_default`. | `app/helpers/timelog_helper.rb:26` |

### 4.9 Xem, sửa, xóa một entry

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-080 | Mở `show`/`edit`/`update`: không tìm thấy trả 404; không thấy được trả 403 (khách ẩn danh thì chuyển đăng nhập). `edit`/`update` mà không đủ quyền sửa trả 403. | `app/controllers/timelog_controller.rb:272`, `app/controllers/timelog_controller.rb:281` |
| BR-TIME-081 | `show` chỉ có ở API. Yêu cầu HTML trả 406. | `app/controllers/timelog_controller.rb:100` |
| BR-TIME-082 | Cập nhật thành công: HTML về `back_url` hoặc danh sách của project; API trả 204. | `app/controllers/timelog_controller.rb:171`, `app/controllers/application_controller.rb:826` |
| BR-TIME-083 | Khi chuyển entry đã lưu sang project khác mà không chọn activity mới, activity được đổi tự động theo mục 5.4. Chọn activity mới thì giữ lựa chọn đó. | `app/models/time_entry.rb:60`, `app/models/time_entry.rb:184` |
| BR-TIME-084 | Xóa (một hoặc nhiều, qua `id` hoặc `ids[]`): danh sách rỗng trả 404; chỉ cần một entry không sửa được thì từ chối toàn bộ. Xóa trong một transaction: một entry xóa lỗi thì không entry nào bị xóa. | `app/controllers/timelog_controller.rb:242`, `app/controllers/timelog_controller.rb:288` |
| BR-TIME-085 | Id không tồn tại trong `ids[]` bị bỏ qua lặng lẽ, miễn còn ít nhất một id tồn tại. | `app/controllers/timelog_controller.rb:289` |

### 4.10 Sửa hàng loạt và context menu

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-090 | Chỉ mở được khi **mọi** entry đã chọn đều sửa được; nếu không trả 403. | `app/controllers/timelog_controller.rb:292` |
| BR-TIME-091 | Activity đề xuất: nếu đã chọn project đích thì là activity của project đích, nếu chưa thì là **phần giao** activity của các project đang chọn. | `app/controllers/timelog_controller.rb:198` |
| BR-TIME-092 | Project đích có thể chọn: mọi project người dùng có `log_time`. | `app/controllers/timelog_controller.rb:193` |
| BR-TIME-093 | Trường để trống nghĩa là không đổi. Giá trị `none` xóa trắng trường thường (dùng để bỏ issue); `__none__` xóa trắng custom field, với field nhiều giá trị thì `__none__` trong danh sách cũng xóa. | `app/controllers/application_controller.rb:457` |
| BR-TIME-094 | Mỗi entry được lưu độc lập, không có transaction chung: entry hợp lệ vẫn được lưu dù entry khác lỗi. Nếu có lỗi, form hiện lại chỉ với các entry lỗi, kèm số lượng và id. | `app/controllers/timelog_controller.rb:213` |
| BR-TIME-095 | Thành công hết: về `back_url` hoặc danh sách của project đầu tiên trong các entry đã chọn (tính trước khi chuyển project). | `app/controllers/timelog_controller.rb:229` |
| BR-TIME-096 | Context menu chỉ cần quyền xem: nếu có entry không thấy được, hoặc không entry nào tồn tại, trả 404 (để không lộ tên activity của project riêng tư). Mục sửa/xóa bị mờ khi có entry không sửa được. | `app/controllers/context_menus/time_entries_controller.rb:47` |
| BR-TIME-097 | Context menu cho đổi nhanh activity (phần giao activity các project) và custom field đơn giá trị, hỗ trợ sửa hàng loạt, có danh sách giá trị và sửa được ở mọi entry. Field không bắt buộc có thêm lựa chọn "none". | `app/controllers/context_menus/time_entries_controller.rb:25` |

### 4.11 Danh sách và xuất dữ liệu

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-100 | Danh sách và báo cáo cần `view_time_entries` trên project, hoặc ở ít nhất một role khi xem toàn cục. Lọc, cột, nhóm, sắp xếp theo `TimeEntryQuery` (xem [06-queries-import-export.md](06-queries-import-export.md)). Mặc định sắp `spent_on` giảm dần. | `app/controllers/timelog_controller.rb:44`, `app/models/time_entry_query.rb:156` |
| BR-TIME-101 | Truy vấn time entry không được nhớ trong session, khác với truy vấn issue. | `app/controllers/timelog_controller.rb:314` |
| BR-TIME-102 | Xuất CSV (danh sách và báo cáo) cần quyền `export_time_entries`. Ở trang project: phải có quyền trên chính project, và nếu có subproject thì trên project của mọi dòng kết quả. Ở trang toàn cục: có quyền ở ít nhất một role và trên project của mọi dòng kết quả. Thiếu thì 403. Admin luôn được. | `app/controllers/application_controller.rb:586` |
| BR-TIME-103 | Atom: lấy `feeds_limit` entry mới nhất theo `created_on`. | `app/controllers/timelog_controller.rb:68` |
| BR-TIME-104 | API trả `hours` làm tròn 2 chữ số thập phân. | `app/views/timelog/show.api.rsb:7` |
| BR-TIME-105 | Khối "Spent time" ở trang My page: entry của chính mình trong N ngày gần nhất kể cả hôm nay, N mặc định 7; ngoài khoảng 1 đến 365 thì về 7. [QUIRK] Khối này không kiểm tra quyền `view_time_entries`. | `app/helpers/my_helper.rb:166` |

### 4.12 Báo cáo thời gian

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-110 | Tiêu chí nhóm (`criteria`), tối đa 3, theo thứ tự người dùng chọn. Tiêu chí lạ và trùng lặp bị bỏ; quá 3 thì lấy 3 cái đầu. Không có tiêu chí nào thì không tính báo cáo. | `lib/redmine/helpers/time_report.rb:28` |
| BR-TIME-111 | Tiêu chí có sẵn: `project`, `status`, `version`, `category`, `user`, `tracker`, `activity`, `issue`. | `lib/redmine/helpers/time_report.rb:106` |
| BR-TIME-112 | Thêm tiêu chí `cf_<id>` cho custom field kiểu `list` hoặc `bool`, đơn giá trị, mà người dùng thấy được, của: time entry, project, issue (project cụ thể: field của project; toàn cục: chỉ field `is_for_all`), activity. | `lib/redmine/helpers/time_report.rb:133` |
| BR-TIME-113 | Tiêu chí `activity` gộp override của project vào activity hệ thống cha. | `lib/redmine/helpers/time_report.rb:125` |
| BR-TIME-114 | Cột thời gian (`columns`): `year`, `month`, `week`, `day`. Giá trị khác hoặc thiếu thì là `month`. | `lib/redmine/helpers/time_report.rb:33` |
| BR-TIME-115 | Nhãn cột: năm `2020`; tháng `2020-1` (không có số 0 đứng đầu); tuần `<năm ISO>-<tuần ISO>`; ngày `YYYY-MM-DD`. Các cột liên tục từ ngày nhỏ nhất đến lớn nhất có dữ liệu, cột không có giờ vẫn hiện. | `lib/redmine/helpers/time_report.rb:62` |
| BR-TIME-116 | Tối đa 100 cột thời gian. [QUIRK] Giờ nằm ngoài 100 cột bị bỏ khỏi mọi tổng mà không có cảnh báo. | `lib/redmine/helpers/time_report.rb:86` |
| BR-TIME-117 | Tiêu chí của issue mà người xem không thấy được cho giá trị trống, hiện là `[none]`. Riêng tiêu chí `issue` hiện `#id` không kèm tiêu đề. | `app/helpers/timelog_helper.rb:71` |
| BR-TIME-118 | Mỗi nhóm có một dòng tổng; nhóm con lặp lại ở dòng dưới, thụt một cột. Ô có tổng bằng 0 để trống. Cuối bảng có dòng tổng chung. | `app/views/timelog/_report_criteria.html.erb:1` |
| BR-TIME-119 | CSV báo cáo: cùng cấu trúc bảng. Giờ luôn là số thập phân 2 chữ số theo dấu thập phân của ngôn ngữ, không phụ thuộc `timespan_format`. Tên file `timelog.csv`. | `app/helpers/timelog_helper.rb:92`, `lib/redmine/export/csv.rb:44` |
| BR-TIME-120 | Thứ tự các dòng trong báo cáo không được quy định trong source (theo thứ tự DB trả về sau `GROUP BY`). Bản mới nên chọn một thứ tự cố định, ví dụ theo tên nhóm. | `lib/redmine/helpers/time_report.rb:50` |

### 4.13 Tính giờ trên issue, version, project

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-130 | `spent_hours` của issue = tổng giờ time entry gắn trực tiếp với issue. Trên trang issue, danh sách issue và API, chỉ cộng entry người xem thấy được. | `app/models/issue.rb:1267` |
| BR-TIME-131 | `total_spent_hours` = tổng giờ của issue và mọi issue con cháu. Khi hiển thị cũng chỉ cộng entry thấy được. | `app/models/issue.rb:1277` |
| BR-TIME-132 | `total_estimated_hours`: issue không có con thì bằng `estimated_hours` (có thể `null`); có con thì là tổng `estimated_hours` của chính nó và mọi con cháu mà người xem thấy được. | `app/models/issue.rb:1218` |
| BR-TIME-133 | `estimated_remaining_hours` = `(estimated_hours hoặc 0) * (100 - (done_ratio hoặc 0)) / 100`. | `app/models/issue.rb:1227` |
| BR-TIME-134 | Trang issue: dòng "Spent time" chỉ hiện khi có `view_time_entries` và `total_spent_hours > 0`. Nếu tổng khác giờ của riêng issue thì hiện `X h (Total: Y h)`. Dòng ước tính theo cùng cách nhưng không cần quyền giờ, và ẩn khi tracker tắt `estimated_hours`. | `app/views/issues/show.html.erb:99`, `app/helpers/issues_helper.rb:257` |
| BR-TIME-135 | Giờ đã dùng của version = tổng giờ mọi time entry của issue có `fixed_version_id` là version đó, **không** lọc theo người xem. Trang version chỉ hiện khi người xem có `view_time_entries` với mức `all`. | `app/models/version.rb:266`, `app/views/versions/show.html.erb:32` |
| BR-TIME-136 | [QUIRK] API version trả `spent_hours` chỉ với quyền `view_time_entries`, không đòi mức `all`, nên người có mức `own` vẫn biết tổng giờ của mọi người. | `app/views/versions/show.api.rsb:11` |
| BR-TIME-137 | Giờ ước tính và còn lại của version là tổng trên các issue của version mà người xem thấy được. | `app/models/version.rb:23` |
| BR-TIME-138 | Trang tổng quan project hiện tổng giờ ước tính và tổng giờ đã dùng khi người xem có `view_time_entries` mức `all` trên project. Có gồm subproject hay không theo setting `display_subprojects_issues`; ở subproject vẫn áp dụng quyền xem từng entry/issue. | `app/controllers/projects_controller.rb:189` |

### 4.14 Định dạng giờ khi hiển thị

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-140 | `timespan_format = 'minutes'` (mặc định): dạng `H:MM`, phút làm tròn, giờ không giới hạn 24 (`100:00`), số âm có dấu trừ phía trước (`-0:15`). | `lib/redmine/i18n.rb:92` |
| BR-TIME-141 | `timespan_format = 'decimal'`: làm tròn đến phút rồi in 2 chữ số thập phân, dấu thập phân theo ngôn ngữ, không có dấu phân cách hàng nghìn. | `lib/redmine/i18n.rb:101` |
| BR-TIME-142 | Dạng dài dùng số ít khi giá trị nhỏ hơn 2 (`1:30 hour`), từ 2 trở lên dùng số nhiều (`2:00 hours`). Dạng ngắn là `1:30 h`. | `lib/redmine/i18n.rb:52` |

## 5. Thuật toán

### 5.1 Đọc chuỗi giờ

Dùng chung cho `time_entries.hours`, `issues.estimated_hours` và bộ lọc kiểu giờ. Các bước, sau khi bỏ khoảng trắng hai đầu (`lib/redmine/core_ext/string/conversions.rb:29`):

```text
function parseHours(s):
  s = trim(s)
  if s khớp /^(\d+([.,]\d+)?)h?$/:            # chữ h thường, dính liền số
      s = nhóm 1
  else:
      if s khớp /^(\d+):(\d+)$/:              # giờ:phút, phút không giới hạn 59
          s = giờ + phút / 60
      if s khớp /^((\d+)\s*(h|hour|hours))?\s*((\d+)\s*(m|min)?)?$/i và có ít nhất một nhóm:
          s = giờ + phút / 60                 # thiếu nhóm nào thì tính là 0
  s = thay ',' bằng '.'
  return số thực đọc nghiêm ngặt từ s, hoặc null nếu không đọc được
```

| Chuỗi nhập | Kết quả (giờ) | Ghi chú |
|---|---|---|
| `2`, `2h`, `2 h`, `2H`, `2 hours`, `2 hour` | 2 | |
| `21.1`, `2,1`, `1,5h` | 21.1; 2.1; 1.5 | Dấu phẩy hoặc chấm |
| `7:12`, `0:05`, `100:00` | 7.2; 0.0833; 100 | |
| `1:90` | 2.5 | Phút trên 59 vẫn nhận |
| `45m`, `45 m`, `45min`, `12 Min` | 0.75; 0.75; 0.75; 0.2 | |
| `3h15`, `3h 15`, `3 h 15 m`, `1 hour 15 min`, `2hours30` | 3.25; 3.25; 3.25; 1.25; 2.5 | |
| `2h60` | 3 | |
| `30` | 30 | Số trần là giờ, không phải phút |
| `.5`, `5.`, `+2`, `1e2`, `0x10`, `1_000` | 0.5; 5; 2; 100; 16; 1000 | [QUIRK] [RAILS] do cú pháp số của Ruby; không cần giữ |
| `-1`, `-1.5` | -1; -1.5 | Đọc được nhưng bị BR-TIME-005 từ chối |
| `1.5 h`, `2.5H`, `7:12h`, `1.5h30` | không hợp lệ | Có phần thập phân thì `h` phải là chữ thường và dính liền |
| `45 mins`, `45 minutes`, `1h15minutes`, `2d`, `2 30`, `2:30:15`, `1,234.5`, `abc` | không hợp lệ | Lỗi trên `hours` |
| chuỗi trống | `null` | Lỗi `blank` |

Bảng trên đã được kiểm chứng bằng cách chạy source. Với giá trị không hợp lệ, form hiện lại đúng chuỗi người dùng đã gõ.

[QUIRK] Với chuỗi không hợp lệ bắt đầu bằng số (vd `45 mins`), hệ thống vẫn tạm hiểu là 45 giờ khi kiểm tra giới hạn ngày, nên có thể xuất hiện thêm lỗi vượt giới hạn cạnh lỗi `hours`.

### 5.2 Gán dữ liệu và đánh dấu tham chiếu không hợp lệ

```text
function assign(entry, attrs, actor):
  gán các trường cho phép (BR-TIME-020)
  if issue_id đổi và issue tồn tại:
      if actor thấy issue và actor có log_time trên issue.project:
          if attrs.project_id trống và issue.project_id != entry.project_id:
              entry.project_id = issue.project_id
          invalidIssue = false
      elif actor có log_time trên issue.project
           và issue đang đổi người giao trong cùng thao tác
           và người giao cũ == currentUser:
          if actor không thấy issue khi xét với người giao cũ:
              invalidIssue = true
      else:
          invalidIssue = true
  invalidProject = project_id đổi và project tồn tại và actor không có log_time trên project
  invalidUser = user_id đổi và user_id != author_id
                và actor không có log_time_for_other_users trên project
  khôi phục giá trị cũ của custom field actor không thấy
```

Tham số `project_id` phải được nhận ra dù khóa là chuỗi hay ký hiệu. [RAILS] Trong source, lời gọi nội bộ dùng khóa dạng chuỗi thuần sẽ bị coi như không có `project_id`, và entry tự chuyển sang project của issue.

### 5.3 Chọn activity mặc định

```text
function defaultActivityId(user, project):
  available = project ? activity đang bật của project : activity hệ thống đang bật   # theo position
  if available rỗng: return null
  if available có đúng 1 phần tử: return phần tử đó

  function match(ids):          # khớp chính nó hoặc override của nó
      for id in ids:
          a = phần tử đầu tiên của available có a.id == id hoặc a.parent_id == id
          if a: return a.id
      return null

  if project và user:
      m = tư cách thành viên của user trong project
      if m:
          ids = default_time_entry_activity_id của các role của m,
                bỏ null, theo thứ tự role (builtin, rồi position)
          if match(ids): return kết quả
      d = activity is_default; nếu không có trong available thì lấy override của nó trong project
      if d và match([d.id]): return kết quả
  g = activity hệ thống có is_default
  if g và match([g.id]): return kết quả
  return null
```

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-150 | Activity mặc định được tính **ngay lúc khởi tạo** entry chưa có activity, dùng người đang đăng nhập và project đã biết tại thời điểm đó. | `app/models/time_entry.rb:120` |
| BR-TIME-151 | [QUIRK] Nếu project chỉ đến từ thân request (`POST /time_entries` với `time_entry[project_id]` hoặc `time_entry[issue_id]`), activity mặc định được tính như chưa có project: bỏ qua mặc định theo role, và nếu project có override cho activity mặc định thì lưu sẽ lỗi `inclusion`. Người gọi API nên gửi `activity_id`, hoặc dùng `/projects/:id/time_entries`. | `app/controllers/timelog_controller.rb:115`, `app/models/time_entry.rb:123` |
| BR-TIME-152 | Trên form toàn cục, khi đổi project, activity mặc định được tính lại theo project vừa chọn. Trên form của project thì giữ activity đang chọn. | `app/helpers/timelog_helper.rb:51` |
| BR-TIME-153 | Người không phải thành viên (chỉ có role Non member) không dùng mặc định theo role, đi thẳng tới mặc định của project. | `app/models/time_entry_activity.rb:74` |
| BR-TIME-154 | Mặc định theo role chỉ chọn được từ activity hệ thống đang bật. Role có nhiều thì role vị trí cao hơn (position nhỏ hơn) được ưu tiên. | `app/models/time_entry_activity.rb:75`, `app/views/roles/_form.html.erb:43` |

### 5.4 Đổi activity khi chuyển project

```text
function activityIdForProject(activityId, project):
  a = tìm activity theo id; nếu không có: return activityId
  shared = a.parent_id hoặc a.id
  return id của override trong project có parent_id == shared, hoặc shared nếu không có
```

Kết quả này không xét activity đích còn bật hay không: khi lưu, BR-TIME-016 sẽ báo `inclusion` nếu override đích đang tắt. Khi chuyển issue (mục 7) thì không kiểm tra.

### 5.5 Dựng báo cáo

```text
function buildReport(project, criteria, columns, scope):
  rows = SUM(hours) từ scope, nhóm theo criteria + (tyear, tmonth, tweek, spent_on)
  mỗi row gắn nhãn kỳ theo columns:
      year: tyear;  month: tyear-tmonth;  week: năm ISO(spent_on)-tweek;  day: spent_on
  from = min(spent_on) hoặc hôm nay;  to = max(spent_on) hoặc hôm nay
  d = from
  while d <= to và số kỳ < 100:
      thêm nhãn kỳ chứa d
      d = ngày đầu của kỳ kế tiếp
  return rows, periods

function render(rows, level):
  for each value khác nhau của criteria[level] trong rows:
      group = các row có giá trị đó (giá trị rỗng gộp thành [none])
      in dòng: tên giá trị, tổng từng kỳ, tổng các kỳ
      if còn criteria kế tiếp: render(group, level + 1)
```

## 6. Luồng xử lý

### 6.1 Tạo time entry

```mermaid
flowchart TD
    A["Gửi form hoặc POST API"] --> B{"Có issue_id hoặc project_id trên URL?"}
    B -->|"Có, không tồn tại"| E404["404 (ẩn danh: đăng nhập)"]
    B -->|"Có"| C{"log_time trên project đó?"}
    B -->|"Không"| D{"log_time ở ít nhất một role?"}
    C -->|"Không"| E403["403 (ẩn danh: đăng nhập)"]
    D -->|"Không"| E403
    C -->|"Có"| F["Khởi tạo: author = user = tôi, spent_on = hôm nay"]
    D -->|"Có"| F
    F --> G["Tính activity mặc định (6.3)"]
    G --> H["Gán dữ liệu request, đánh dấu tham chiếu sai (5.2)"]
    H --> I{"Entry có project mà tôi không có log_time?"}
    I -->|"Có"| E403
    I -->|"Không"| J["Hook controller_timelog_edit_before_save"]
    J --> K{"Validate (6.2)"}
    K -->|"Lỗi"| L["Hiện lại form kèm lỗi, hoặc API 422"]
    K -->|"Đạt"| M["Lưu"]
    M --> N{"Có tham số continue?"}
    N -->|"Có"| O["Mở form mới, giữ project, issue, ngày, activity"]
    N -->|"Không"| P["Về back_url hoặc danh sách của project; API 201"]
```

### 6.2 Validate

Các bước chạy lần lượt nhưng **không dừng** khi gặp lỗi; mọi lỗi được trả về cùng lúc.

```mermaid
flowchart TD
    A["Bắt đầu"] --> B["Điền project từ issue, author từ người đăng nhập nếu trống"]
    B --> C["Đã lưu, đổi project, không đổi activity: đổi activity theo 5.4"]
    C --> D["Kiểm tra trường bắt buộc, kiểu số, độ dài, dạng ngày"]
    D --> E{"hours thay đổi?"}
    E -->|"Có"| F["Kiểm tra 0 giờ và giới hạn ngày"]
    E -->|"Không"| G["Chỉ kiểm tra hours không âm"]
    F --> H["Project tồn tại và được phép"]
    G --> H
    H --> I["User: quyền ghi hộ và nằm trong danh sách chọn được"]
    I --> J["Issue: tồn tại, cùng project, được phép"]
    J --> K["Activity đổi: phải thuộc activity đang bật của project"]
    K --> L["Ngày đổi: kiểm tra ngày tương lai theo múi giờ của user"]
    L --> M["Issue đã đóng: kiểm tra timelog_accept_closed_issues"]
    M --> N["Custom field nhìn thấy được"]
    N --> O{"Có lỗi?"}
    O -->|"Có"| P["Trả toàn bộ lỗi, không lưu"]
    O -->|"Không"| Q["Lưu"]
```

### 6.3 Chọn activity mặc định

```mermaid
flowchart TD
    A["Danh sách activity đang bật của project, hoặc của hệ thống"] --> B{"Số lượng?"}
    B -->|"0"| Z["null"]
    B -->|"1"| Y["Chọn activity duy nhất"]
    B -->|"Từ 2"| C{"Có user, project và là thành viên?"}
    C -->|"Có"| D{"Mặc định của role, theo thứ tự role, có trong danh sách?"}
    D -->|"Có"| R["Chọn activity đó hoặc override của nó"]
    C -->|"Không"| E{"Có project và mặc định của project có trong danh sách?"}
    D -->|"Không"| E
    E -->|"Có"| R
    E -->|"Không"| F{"Mặc định hệ thống có trong danh sách?"}
    F -->|"Có"| R
    F -->|"Không"| Z
```

### 6.4 Quyền sửa hoặc xóa một entry

```mermaid
flowchart TD
    A["Yêu cầu sửa hoặc xóa"] --> B{"Project có bật time_tracking và cho phép ghi?"}
    B -->|"Không"| X["Từ chối"]
    B -->|"Có"| C{"Admin?"}
    C -->|"Có"| OK["Cho phép"]
    C -->|"Không"| D{"view_time_entries thấy được entry (all, hoặc own và user_id là tôi)?"}
    D -->|"Không"| X
    D -->|"Có"| E{"Có edit_time_entries?"}
    E -->|"Có"| OK
    E -->|"Không"| F{"user_id là tôi và có edit_own_time_entries?"}
    F -->|"Có"| OK
    F -->|"Không"| X
```

### 6.5 Dựng báo cáo

```mermaid
flowchart TD
    A["Mở trang report"] --> B{"Có view_time_entries?"}
    B -->|"Không"| X["403 hoặc đăng nhập"]
    B -->|"Có"| C["Đọc bộ lọc TimeEntryQuery"]
    C --> D{"Yêu cầu CSV?"}
    D -->|"Có"| E{"Được phép export_time_entries (BR-TIME-102)?"}
    E -->|"Không"| X
    E -->|"Có"| F{"Bộ lọc hợp lệ?"}
    D -->|"Không"| F
    F -->|"Không"| G["Hiện lỗi bộ lọc, không có bảng"]
    F -->|"Có"| H["Lọc tiêu chí hợp lệ, tối đa 3"]
    H --> I{"Còn tiêu chí?"}
    I -->|"Không"| J["Chỉ hiện form chọn"]
    I -->|"Có"| K["Tính tổng theo tiêu chí và kỳ, tối đa 100 kỳ"]
    K --> L["Xuất bảng HTML hoặc CSV có tổng nhóm và tổng chung"]
```

## 7. Tác động phụ và xóa dây chuyền

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-TIME-160 | Chuyển issue sang project khác: mọi time entry của issue được cập nhật `project_id` mới và đổi activity theo mục 5.4. Cập nhật trực tiếp, không kiểm tra quyền hay validation, không đổi `updated_on`. Issue con chuyển theo cũng áp dụng tương tự. | `app/models/issue.rb:1790` |
| BR-TIME-161 | Xóa issue khi issue và con cháu có tổng giờ > 0 (tính cả entry người xóa không thấy): giao diện hỏi cách xử lý; API không hỏi mà xóa luôn cả time entry nếu không gửi `todo`. | `app/controllers/issues_controller.rb:444` |
| BR-TIME-162 | `todo = destroy`: xóa time entry cùng issue. `todo = nullify`: giữ entry ở project, bỏ `issue_id`; bị từ chối nếu `issue_id` là trường bắt buộc. | `app/controllers/issues_controller.rb:454` |
| BR-TIME-163 | `todo = reassign`: chuyển entry sang issue `reassign_to_id`. Issue đích phải thuộc project đang thao tác (nếu không: `error_issue_not_found_in_project`) và không nằm trong nhóm sắp xóa (`error_cannot_reassign_time_entries_to_an_issue_about_to_be_deleted`). Các issue đang xóa thuộc nhiều project thì không chuyển được. | `app/controllers/issues_controller.rb:463` |
| BR-TIME-164 | Xóa project: xóa mọi time entry và activity riêng của project. | `app/models/project.rb:45`, `app/models/project.rb:47` |
| BR-TIME-165 | Xóa user: `user_id` của time entry chuyển thành user Anonymous, giờ công được giữ lại. | `app/models/user.rb:1091` |
| BR-TIME-166 | [QUIRK] Xóa user **không** cập nhật `author_id`: cột này trỏ tới user không còn tồn tại. Khi lưu lại entry đó, `author_id` vẫn có giá trị nên không lỗi, và không được tự gán lại. | `app/models/user.rb:1070`, `app/models/time_entry.rb:178` |
| BR-TIME-167 | Tắt module `time_tracking`: dữ liệu giữ nguyên nhưng không ai (kể cả admin) xem, sửa hoặc ghi giờ được trong project cho tới khi bật lại. | `app/models/user.rb:852` |
| BR-TIME-168 | Ghi giờ từ form sửa issue: khi cập nhật issue mà có nhập `hours` hoặc `comments` và người dùng có `log_time`, tạo time entry với `author = user = tôi`, `spent_on` là hôm nay, trong cùng transaction với issue; entry lỗi thì issue cũng không được lưu. Luồng đầy đủ ở [04-issues.md](04-issues.md). | `app/controllers/issues_controller.rb:680` |
| BR-TIME-169 | Phần ghi giờ trên form issue chỉ hiện khi có `log_time` và (issue đang mở hoặc `timelog_accept_closed_issues` bật). | `app/models/issue.rb:207` |
| BR-TIME-170 | Ghi giờ từ commit (`commit_logtime_enabled`): `user_id` là committer, `author_id` là người thực hiện, `spent_on` là ngày commit, activity theo `commit_logtime_activity_id` (hoặc override của nó) nếu có, không thì mặc định. Lỗi chỉ ghi log, không chặn việc nhập commit. Luồng đầy đủ ở [11-repositories.md](11-repositories.md). | `app/models/changeset.rb:294`, `app/models/project.rb:334` |

## 8. Setting và permission liên quan

Danh sách setting đầy đủ ở [13-settings-system.md](13-settings-system.md), ma trận quyền ở [01-authorization.md](01-authorization.md).

| Setting | Mặc định | Dùng ở |
|---|---|---|
| `timelog_required_fields` | rỗng | BR-TIME-002, 003, 162 |
| `timelog_accept_0_hours` | bật | BR-TIME-006 |
| `timelog_max_hours_per_day` | `999` | BR-TIME-007 đến 009 |
| `timelog_accept_future_dates` | bật | BR-TIME-011 |
| `timelog_accept_closed_issues` | bật | BR-TIME-012, 169 |
| `timespan_format` | `minutes` | BR-TIME-140, 141 |
| `commit_logtime_enabled`, `commit_logtime_activity_id` | tắt, `0` | BR-TIME-170 |
| `display_subprojects_issues` | bật | BR-TIME-138 |
| `feeds_limit` | `15` | BR-TIME-103 |

| Permission (module `time_tracking`) | Điều kiện | Cho phép |
|---|---|---|
| `view_time_entries` | Đọc | Danh sách, báo cáo, chi tiết, giờ đã dùng |
| `log_time` | Đã đăng nhập | Ghi giờ, chuyển entry tới project/issue |
| `edit_time_entries` | Thành viên | Sửa, xóa mọi entry thấy được |
| `edit_own_time_entries` | Đã đăng nhập | Sửa, xóa entry có `user_id` là mình |
| `log_time_for_other_users` | Thành viên | Đặt `user_id` là người khác |
| `manage_project_activities` | Thành viên | Tab Activities của project |
| `export_time_entries` | Đọc | CSV |
| `import_time_entries` | | Import, xem [06-queries-import-export.md](06-queries-import-export.md) |

Nguồn: `config/settings.yml`, `lib/redmine/preparation.rb:91`.

## 9. Kịch bản nghiệm thu

1. **Giới hạn ngày.** Given giới hạn 10 giờ và user đã có 9 giờ ngày D ở một project khác. When ghi thêm 1 giờ ngày D. Then lưu được. When ghi 2 giờ. Then lỗi vượt giới hạn, không lưu.
2. **Giới hạn chỉ xét khi đổi giờ.** Given giới hạn hạ xuống 5 và entry có sẵn 8 giờ. When chỉ sửa `comments`. Then lưu được.
3. **0 giờ.** Given `timelog_accept_0_hours` tắt. When tạo entry `0h`. Then lỗi `hours`. When bật lại. Then lưu được.
4. **Định dạng giờ.** When nhập lần lượt các chuỗi ở bảng 5.1. Then kết quả đúng như bảng.
5. **Ngày tương lai theo múi giờ.** Given cấm ngày tương lai, và lúc này ở múi giờ của user B đã sang ngày mai còn ở của người nhập A thì chưa. When A ghi hộ B với ngày hôm nay của B. Then lưu được.
6. **Issue đã đóng.** Given `timelog_accept_closed_issues` tắt và issue đã đóng. When ghi giờ hoặc sửa ghi chú entry cũ. Then lỗi "Cannot log time on a closed issue". When xóa entry cũ. Then xóa được.
7. **Issue không được thấy.** Given issue ở project riêng tư. When gửi `issue_id` đó. Then lỗi issue không hợp lệ và phản hồi không chứa tiêu đề issue.
8. **Issue khác project.** When gửi `project_id=1` và issue thuộc project 2. Then lỗi `issue_id`. When chỉ gửi `issue_id`. Then entry thuộc project 2.
9. **Ghi hộ.** Given không có `log_time_for_other_users`. When gửi `user_id` của người khác. Then lỗi `user_id`, không lưu. Given có quyền nhưng người đó không có role nào với `log_time`. Then vẫn lỗi `user_id`.
10. **Người làm đã bị khóa.** Given entry của user bị khóa. When người có `edit_time_entries` sửa ghi chú, giữ nguyên người làm. Then lưu được.
11. **Quyền own.** Given role chỉ có mức `own` và `edit_own_time_entries`. When mở danh sách. Then chỉ thấy entry có `user_id` là mình. When mở sửa entry của người khác. Then 403.
12. **Activity mặc định theo role.** Given user là thành viên với role có activity mặc định X và project override X thành X'. When mở form ghi giờ của project. Then X' được chọn.
13. **Activity bị tắt trong project.** Given project tắt activity X. When ghi giờ với X. Then lỗi `inclusion`. When sửa ghi chú entry cũ đang dùng X. Then lưu được.
14. **Tạo override.** Given project có 3 entry dùng activity 9. When tắt activity 9 trong tab Activities. Then sinh override và cả 3 entry dùng override. When bấm đặt lại. Then 3 entry quay về activity 9 và override bị xóa.
15. **Tạo và tiếp tục.** Given form của project 1. When lưu với `continue`. Then chuyển tới form mới của project 1, điền sẵn issue, ngày, activity; ô giờ và ghi chú trống.
16. **Sửa hàng loạt một phần lỗi.** Given chọn 2 entry, một entry trở nên không hợp lệ. When lưu. Then entry hợp lệ được lưu, form hiện lại với entry lỗi và thông báo số lượng.
17. **Xóa hàng loạt không đủ quyền.** Given chọn 2 entry, một entry không sửa được. When xóa. Then 403 và không entry nào bị xóa.
18. **Chuyển issue.** Given entry của issue dùng override của project A. When chuyển issue sang project B không có override. Then entry thuộc B và dùng activity hệ thống.
19. **Xóa issue có giờ.** Given issue cha không có giờ, issue con có 2 giờ. When xóa issue cha trên giao diện. Then hỏi cách xử lý với tổng 2 giờ. When chọn `nullify` mà `issue_id` bắt buộc. Then báo lỗi, không xóa.
20. **Báo cáo theo tuần qua năm.** Given entry từ cuối 2009 đến đầu 2010. When nhóm cột theo tuần. Then các cột là `2009-52`, `2009-53`, `2010-1`.
21. **Báo cáo gộp activity.** Given hai project có override của cùng activity X. When báo cáo toàn cục theo `activity`. Then giờ của cả hai nằm chung dòng X.
22. **Làm tròn.** Given 3 entry 10 phút, 10 phút, 40 phút. Then tổng hiển thị là `1:00`.

Nguồn: `test/unit/time_entry_test.rb`, `test/unit/time_entry_activity_test.rb`, `test/functional/timelog_controller_test.rb`, `test/functional/timelog_report_test.rb`, `test/functional/project_enumerations_controller_test.rb`, `test/unit/issue_test.rb`.
