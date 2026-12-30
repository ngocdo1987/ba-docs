# 04. Issue, tracker, status, workflow, quan hệ, journal

Mã rule: `BR-ISS-xxx`. Quy ước chung xem [CONVENTIONS.md](CONVENTIONS.md). Mã rule được cấp theo cụm chủ đề nên có khoảng trống giữa các cụm.

Ghi chú `(đã chạy thử)` ở một rule nghĩa là hành vi đó đã được kiểm tra bằng cách chạy ứng dụng với dữ liệu mặc định, không chỉ đọc source.

---

## 1. Mục đích và phạm vi

Module này quản lý vòng đời của một **issue**: tạo, xem, sửa, chuyển trạng thái theo workflow, chia subtask, nối quan hệ, dời lịch, sao chép, chuyển project, xóa, và ghi lịch sử thay đổi (journal).

Trong phạm vi:

- `Issue`, `IssueStatus`, `Tracker`, `WorkflowTransition`, `WorkflowPermission`, `IssueRelation`, `Journal`, `JournalDetail`, `NonWorkingDate`.
- Màn hình: chi tiết issue, tạo/sửa, sửa/sao chép/xóa hàng loạt, menu ngữ cảnh, trích dẫn trả lời, autocomplete issue, xem trước nội dung, quản trị tracker/status/workflow/ngày nghỉ.

Thuộc file khác:

| Nội dung | File |
|---|---|
| Vai trò, tổ hợp quyền theo project, `allowed_to?`, ma trận quyền | [01-authorization.md](01-authorization.md) |
| Version, category, priority (enumeration), chia sẻ version | [03-projects.md](03-projects.md) |
| Định dạng, validate, hiển thị custom field | [05-custom-fields.md](05-custom-fields.md) |
| Bộ lọc danh sách issue, export CSV/PDF, import | [06-queries-import-export.md](06-queries-import-export.md) |
| Rule của time entry | [07-time-tracking.md](07-time-tracking.md) |
| Attachment, watcher, reaction, định dạng văn bản | [09-content-collaboration.md](09-content-collaboration.md) |
| Người nhận và nội dung email, webhook | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| Commit tham chiếu/đóng issue | [11-repositories.md](11-repositories.md) |
| Hình dạng request/response REST | [12-rest-api.md](12-rest-api.md) |
| Kiểu cột vật lý | [14-data-dictionary.md](14-data-dictionary.md) |

---

## 2. Thực thể và thuộc tính nghiệp vụ

### 2.1. Sơ đồ quan hệ thực thể

```mermaid
erDiagram
    PROJECT ||--o{ ISSUE : "chứa"
    TRACKER ||--o{ ISSUE : "phân loại"
    TRACKER }o--o{ PROJECT : "projects_trackers"
    ISSUE_STATUS ||--o{ ISSUE : "status_id"
    ISSUE_STATUS ||--o{ TRACKER : "default_status_id"
    ISSUE ||--o{ ISSUE : "parent_id"
    ISSUE ||--o{ ISSUE_RELATION : "issue_from_id"
    ISSUE ||--o{ ISSUE_RELATION : "issue_to_id"
    ISSUE ||--o{ JOURNAL : "journalized_id"
    JOURNAL ||--o{ JOURNAL_DETAIL : "journal_id"
    ISSUE ||--o{ TIME_ENTRY : "issue_id"
    ISSUE }o--o{ CHANGESET : "changesets_issues"
    ISSUE }o--o| VERSION : "fixed_version_id"
    ISSUE }o--o| ISSUE_CATEGORY : "category_id"
    ISSUE }o--o| PRINCIPAL : "assigned_to_id"
    TRACKER ||--o{ WORKFLOW_RULE : "tracker_id"
    ROLE ||--o{ WORKFLOW_RULE : "role_id"
    ISSUE_STATUS ||--o{ WORKFLOW_RULE : "old_status_id, new_status_id"
```

`WORKFLOW_RULE` là một bảng `workflows` chứa hai loại bản ghi, phân biệt bằng cột `type`: `WorkflowTransition` và `WorkflowPermission`. `NonWorkingDate` là bảng độc lập.

### 2.2. Issue

| Thuộc tính | Ý nghĩa | Ràng buộc / mặc định |
|---|---|---|
| `project_id` | Project sở hữu | Bắt buộc |
| `tracker_id` | Loại issue | Bắt buộc; phải thuộc project khi tạo hoặc khi đổi tracker/project |
| `status_id` | Trạng thái | Bắt buộc khi tạo và khi đổi; mặc định là `default_status` của tracker |
| `priority_id` | Độ ưu tiên | Mặc định là `IssuePriority` có `is_default`; không bao giờ rỗng sau validate (BR-ISS-066) |
| `subject` | Tiêu đề | Bắt buộc, tối đa 255 ký tự |
| `description` | Mô tả | Mọi kiểu xuống dòng được chuẩn hóa về CRLF khi gán |
| `author_id` | Người tạo | Bắt buộc; mặc định là người dùng hiện tại |
| `assigned_to_id` | Người được giao: `User` hoặc `Group` | Xem mục 4.6 |
| `category_id` | Category của project | Phải thuộc project |
| `fixed_version_id` | Version đích | Xem mục 4.6 |
| `parent_id` / `parent_issue_id` | Issue cha | `parent_issue_id` là tên dùng ở form/API, `parent_id` là cột và là khóa trong journal |
| `start_date`, `due_date` | Ngày bắt đầu, hạn chót | Có thể rỗng; `due_date >= start_date` |
| `estimated_hours` | Giờ ước lượng | Số `>= 0` hoặc rỗng; chuỗi được phân tích theo định dạng giờ (`1h30` thành `1.5`) |
| `done_ratio` | % hoàn thành | 0..100, mặc định 0 |
| `is_private` | Issue riêng tư | Mặc định `false`, hoặc theo `tracker.private_by_default` |
| `closed_on` | Lần đóng gần nhất | Không xóa khi mở lại |
| `lock_version` | Phiên bản khóa lạc quan | Tăng 1 mỗi lần lưu có thay đổi |
| `root_id`, `lft`, `rgt` | Nested set của cây subtask | Hệ thống tự quản lý |

Giá trị suy ra (không lưu):

| Tên | Công thức |
|---|---|
| `closed?` | Status hiện tại có `is_closed` |
| `overdue?` | Có `due_date`, `due_date < hôm nay theo múi giờ người dùng`, và chưa đóng |
| `behind_schedule?` | Có đủ hai ngày và `start_date + floor((due_date - start_date + 1) * done_ratio / 100) <= hôm nay` |
| `due_before` | `due_date`, nếu rỗng thì `effective_date` của version đích |
| `spent_hours` | Tổng giờ của time entry gắn trực tiếp vào issue |
| `total_spent_hours` | Tổng giờ của issue và mọi hậu duệ |
| `total_estimated_hours` | Issue lá: `estimated_hours`. Issue cha: tổng `estimated_hours` của chính nó và các hậu duệ mà người dùng hiện tại **nhìn thấy** |
| `estimated_remaining_hours` | `estimated_hours * (100 - done_ratio) / 100` |

Nguồn: `app/models/issue.rb:1028`, `app/models/issue.rb:1033`, `app/models/issue.rb:1204`, `app/models/issue.rb:1218`, `app/models/issue.rb:1227`, `app/models/issue.rb:1439`.

### 2.3. IssueStatus

| Thuộc tính | Ràng buộc |
|---|---|
| `name` | Bắt buộc, duy nhất (phân biệt hoa thường), tối đa 30 ký tự |
| `description` | Tối đa 255 ký tự |
| `is_closed` | Status này tính là đã đóng |
| `position` | Thứ tự hiển thị; mọi danh sách status đều sắp theo cột này |
| `default_done_ratio` | Rỗng hoặc 0..100; chỉ có tác dụng khi `setting.issue_done_ratio = issue_status` |

### 2.4. Tracker

| Thuộc tính | Ràng buộc |
|---|---|
| `name` | Bắt buộc, duy nhất (phân biệt hoa thường), tối đa 30 ký tự |
| `default_status_id` | Bắt buộc |
| `description` | Tối đa 255 ký tự |
| `is_in_roadmap` | Có hiện mặc định ở roadmap hay không |
| `private_by_default` | Issue mới của tracker này mặc định là riêng tư |
| `position` | Thứ tự hiển thị; tracker đầu tiên là tracker mặc định của form |
| `fields_bits` | Bitmask các core field **bị tắt** |
| `projects`, `custom_fields` | Quan hệ nhiều-nhiều |

### 2.5. Workflow

| Bản ghi | Cột dùng | Ý nghĩa |
|---|---|---|
| `WorkflowTransition` | `tracker_id`, `role_id`, `old_status_id`, `new_status_id`, `author`, `assignee` | Vai trò được phép chuyển từ status cũ sang status mới. `old_status_id = 0` nghĩa là issue mới |
| `WorkflowPermission` | `tracker_id`, `role_id`, `old_status_id`, `field_name`, `rule` | Ở status này, trường `field_name` là `readonly` hoặc `required` đối với vai trò. `field_name` là tên core field hoặc id custom field dạng chuỗi số |

### 2.6. IssueRelation

`issue_from_id`, `issue_to_id`, `relation_type`, `delay`. Chỉ lưu một chiều; chiều ngược lại được suy ra khi hiển thị.

| `relation_type` | Thứ tự | Nhìn từ `issue_to` | Lưu thành |
|---|---|---|---|
| `relates` | 1 | `relates` | `relates`, luôn có `issue_from_id < issue_to_id` |
| `duplicates` | 2 | `duplicated` | giữ nguyên |
| `duplicated` | 3 | `duplicates` | đảo hai đầu thành `duplicates` |
| `blocks` | 4 | `blocked` | giữ nguyên |
| `blocked` | 5 | `blocks` | đảo hai đầu thành `blocks` |
| `precedes` | 6 | `follows` | giữ nguyên, `delay` mặc định 0 |
| `follows` | 7 | `precedes` | đảo hai đầu thành `precedes` |
| `copied_to` | 8 | `copied_from` | giữ nguyên |
| `copied_from` | 9 | `copied_to` | đảo hai đầu thành `copied_to` |

Nguồn: `app/models/issue_relation.rb:41-70`.

### 2.7. Journal và JournalDetail

| Thuộc tính Journal | Ý nghĩa |
|---|---|
| `journalized_type`, `journalized_id` | Luôn là `Issue` và id issue |
| `user_id` | Người thực hiện |
| `notes` | Ghi chú, có thể rỗng |
| `private_notes` | Ghi chú riêng tư |
| `created_on`, `updated_on`, `updated_by_id` | Lúc tạo, lúc sửa, người sửa ghi chú |

| `JournalDetail.property` | `prop_key` | `old_value` / `value` |
|---|---|---|
| `attr` | Tên cột của issue, hoặc `child_id` | Giá trị cũ / mới |
| `cf` | Id custom field | Giá trị cũ / mới; trường nhiều giá trị có một detail cho mỗi giá trị thêm hoặc bớt |
| `attachment` | Id attachment | Tên file ở `value` khi thêm, ở `old_value` khi xóa |
| `relation` | Loại quan hệ nhìn từ issue này | Id issue kia ở `value` khi thêm, ở `old_value` khi xóa |

Khi lưu detail: `true` thành `"1"`, `false` thành `"0"`, ngày thành `YYYY-MM-DD` (`app/models/journal_detail.rb:39`).

### 2.8. NonWorkingDate

`date` (bắt buộc, duy nhất, đúng định dạng ngày) và `name` (tối đa 255 ký tự, có thể rỗng). Nguồn: `app/models/non_working_date.rb:31-34`.

---

## 3. Vòng đời / trạng thái

### 3.1. Vòng đời theo dữ liệu mặc định

Status và workflow là dữ liệu cấu hình, không cố định trong code. Sơ đồ dưới là workflow mặc định của vai trò **Developer**, giống nhau ở cả 3 tracker (Bug, Feature, Support). Nguồn: `lib/redmine/default_data/loader.rb:155-218`.

```mermaid
stateDiagram-v2
    state "New" as N
    state "In Progress" as P
    state "Resolved" as R
    state "Feedback" as F
    state "Closed (is_closed)" as C
    [*] --> N : tạo mới, default_status của tracker
    N --> P
    N --> R
    N --> F
    N --> C
    P --> R
    P --> F
    P --> C
    R --> P
    R --> F
    R --> C
    F --> P
    F --> R
    F --> C
    C --> [*]
```

| Vai trò | Chuyển trạng thái được phép |
|---|---|
| Manager | Mọi status sang mọi status khác, gồm mở lại và Rejected |
| Developer | {New, In Progress, Resolved, Feedback} sang {In Progress, Resolved, Feedback, Closed}. Không mở lại, không dùng Rejected |
| Reporter | {New, In Progress, Resolved, Feedback} sang Closed; Resolved sang Feedback |
| Non member, Anonymous | Không có transition nào |

Dữ liệu mặc định không có transition từ issue mới (`old_status_id = 0`), nên issue mới luôn nhận `default_status` (New). Rejected (cũng `is_closed`) chỉ Manager đặt được.

### 3.2. Đóng và mở, độc lập với tên status

```mermaid
stateDiagram-v2
    state "Đang mở" as O
    state "Đã đóng" as C
    [*] --> O : tạo với status mở
    [*] --> C : tạo với status đóng, đặt closed_on
    O --> C : không có hậu duệ mở và không bị issue mở chặn, đặt closed_on
    C --> O : mọi tổ tiên đang mở, giữ nguyên closed_on
```

---

## 4. Business rule

### 4.1. Khả năng nhìn thấy và quyền thao tác

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-001 | Người dùng thấy issue khi có `view_issues` trong project của issue **và** thỏa điều kiện theo vai trò ở các rule dưới. Nhiều vai trò thì chỉ cần **một** vai trò thỏa. Pseudocode ở mục 5.1. | `app/models/issue.rb:138`, `app/models/issue.rb:182` |
| BR-ISS-002 | Vai trò có `issues_visibility = all`: thấy mọi issue của project, gồm issue riêng tư. | `app/models/issue.rb:144` |
| BR-ISS-003 | Vai trò có `issues_visibility = default`: thấy issue không riêng tư, cộng issue mà mình là author, assignee, hoặc thuộc group được giao. | `app/models/issue.rb:146` |
| BR-ISS-004 | Vai trò có `issues_visibility = own`: chỉ thấy issue mà mình là author, assignee, hoặc thuộc group được giao. | `app/models/issue.rb:151` |
| BR-ISS-005 | Người dùng ẩn danh chỉ thấy issue không riêng tư, bất kể `issues_visibility` của vai trò Anonymous là gì. | `app/models/issue.rb:158` |
| BR-ISS-006 | Nếu vai trò giới hạn `view_issues` theo tracker, chỉ issue thuộc tracker trong danh sách mới thấy được. Danh sách rỗng thì vai trò đó không thấy issue nào. | `app/models/issue.rb:161` |
| BR-ISS-007 | Admin thấy mọi issue ở project không bị lưu trữ và đang bật module `issue_tracking` (xem 01-authorization.md). | `app/models/issue.rb:139` |
| BR-ISS-008 | Quyền theo tracker: `edit_issues`, `edit_own_issues`, `add_issue_notes`, `delete_issues` thỏa khi có ít nhất một vai trò của người dùng trong project có quyền đó cho mọi tracker hoặc cho đúng tracker của issue. Admin luôn thỏa. | `app/models/issue.rb:1773` |
| BR-ISS-009 | Project không ở trạng thái active: các quyền ở BR-ISS-008 đều bị từ chối, kể cả với admin, vì chúng không phải quyền chỉ đọc. Issue ở project đã đóng vì vậy là chỉ đọc. | `app/models/issue.rb:1774` |
| BR-ISS-010 | **Sửa được thuộc tính** (`attributes_editable?`): có `edit_issues`, hoặc có `edit_own_issues` và là author. | `app/models/issue.rb:217` |
| BR-ISS-011 | **Thêm được ghi chú** (`notes_addable?`): có `add_issue_notes`. | `app/models/issue.rb:233` |
| BR-ISS-012 | **Sửa được** (`editable?`, quyết định hiện form/nút Edit) và **thêm được file** (`attachments_addable?`): thỏa BR-ISS-010 hoặc BR-ISS-011. | `app/models/issue.rb:212`, `app/models/issue.rb:223` |
| BR-ISS-013 | Sửa hoặc xóa file đính kèm: phải thấy issue và thỏa BR-ISS-010. | `app/models/issue.rb:228`, `app/models/issue.rb:243` |
| BR-ISS-014 | **Xóa được** (`deletable?`): có `delete_issues`. Là author không đủ. | `app/models/issue.rb:238` |
| BR-ISS-015 | **Ghi giờ được**: có `log_time`, và issue chưa đóng trừ khi `setting.timelog_accept_closed_issues` bật (mặc định bật). | `app/models/issue.rb:207` |
| BR-ISS-016 | Mở một issue không thấy được: người đã đăng nhập nhận 403, người ẩn danh được chuyển tới trang đăng nhập (API: 401). Id không tồn tại: 404. | `app/controllers/application_controller.rb:418` |
| BR-ISS-017 | Thao tác trên nhiều issue: tất cả phải thấy được, nếu có một issue không thấy thì cả yêu cầu bị từ chối. Danh sách rỗng hoặc toàn id không tồn tại: 404. Id không tồn tại lẫn với id hợp lệ bị bỏ qua. | `app/controllers/application_controller.rb:431` |
| BR-ISS-018 | Action `update`/`edit` mở cho người có một trong `edit_issues`, `edit_own_issues`, `add_issue_notes`. Người chỉ có `add_issue_notes` gửi thuộc tính khác thì các thuộc tính đó bị bỏ qua, không báo lỗi. | `lib/redmine/preparation.rb:68-75` |
| BR-ISS-019 | [QUIRK] Có hai cài đặt của rule nhìn thấy: điều kiện SQL cho danh sách và hàm kiểm tra trên một issue. Bản viết lại phải cho cùng kết quả; nên dùng một nguồn định nghĩa. | `app/models/issue.rb:138`, `app/models/issue.rb:182` |

### 4.2. Thuộc tính người dùng được phép gán (safe attributes)

Mọi dữ liệu từ form/API đi qua một bộ lọc. Thuộc tính không được phép bị **bỏ qua im lặng**, trừ các trường hợp có báo lỗi ở mục 4.5.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-030 | Gán được khi issue mới hoặc thỏa BR-ISS-010: `project_id`, `tracker_id`, `status_id`, `category_id`, `assigned_to_id`, `priority_id`, `fixed_version_id`, `subject`, `description`, `start_date`, `due_date`, `done_ratio`, `estimated_hours`, `custom_field_values`, `custom_fields`, `lock_version`. | `app/models/issue.rb:512` |
| BR-ISS-031 | `notes`: cần BR-ISS-011. Issue mới không có journal nên ghi chú bị bỏ qua, trừ khi đang tạo bằng sao chép. | `app/models/issue.rb:530` |
| BR-ISS-032 | `private_notes`: issue đã tồn tại và có `set_notes_private`. | `app/models/issue.rb:533` |
| BR-ISS-033 | `watcher_user_ids`: chỉ khi tạo mới và có `add_issue_watchers`. | `app/models/issue.rb:536` |
| BR-ISS-034 | `is_private`: có `set_issues_private`, hoặc là author và có `set_own_issues_private`. Không yêu cầu quyền sửa issue. | `app/models/issue.rb:539` |
| BR-ISS-035 | `parent_issue_id`: (issue mới hoặc BR-ISS-010) và có `manage_subtasks` trong project của issue. | `app/models/issue.rb:545` |
| BR-ISS-036 | `deleted_attachment_ids`: cần BR-ISS-013. | `app/models/issue.rb:551` |
| BR-ISS-037 | Từ tập trên loại bỏ: core field bị tracker tắt; trường `readonly` theo workflow. Sau đó với issue mới, `project_id` luôn được thêm lại. | `app/models/issue.rb:555` |
| BR-ISS-038 | Issue có con: khi `setting.parent_issue_dates = derived` thì không gán được `start_date`, `due_date`; `parent_issue_priority = derived` thì không gán được `priority_id`; `parent_issue_done_ratio = derived` thì không gán được `done_ratio`. | `app/models/issue.rb:563` |
| BR-ISS-039 | Thứ tự gán bắt buộc: `project_id`, `tracker_id`, `status_id`, `is_private` mặc định, `assigned_to_id`, rồi phần còn lại. Mỗi bước tính lại quyền theo giá trị đã gán ở bước trước. Pseudocode ở mục 5.2. | `app/models/issue.rb:579` |
| BR-ISS-040 | Hệ quả của BR-ISS-039: khi đổi status trong cùng yêu cầu, tập `readonly` dùng để lọc các trường còn lại là tập của **status mới** (đã chạy thử). | `app/models/issue.rb:635` |
| BR-ISS-041 | `project_id` nhận id số hoặc identifier. Chỉ gán khi project nằm trong tập đích cho phép (BR-ISS-042); ngược lại bị bỏ qua. | `app/models/issue.rb:592` |
| BR-ISS-042 | Project đích cho phép: project có ít nhất một tracker và người dùng có `add_issues`; cộng thêm project hiện tại nếu issue đã tồn tại. | `app/models/issue.rb:1733` |
| BR-ISS-043 | Tracker đích cho phép: tracker của project, sắp theo `position`. Admin: tất cả. Người khác: hợp các tracker mà vai trò có `add_issues` cho phép; nếu bị giới hạn thì cộng thêm tracker ban đầu của issue. | `app/models/issue.rb:1752` |
| BR-ISS-044 | Gửi `tracker_id` không cho phép và khác tracker hiện tại: ghi nhớ và báo lỗi `inclusion` trên `tracker_id` khi validate. Gán tracker hợp lệ sau đó sẽ xóa lỗi này. | `app/models/issue.rb:610` |
| BR-ISS-045 | Có project mà chưa có tracker: chọn tracker cho phép đầu tiên. Nếu yêu cầu có `parent_issue_id`, ưu tiên tracker cho phép đầu tiên có trường `parent_issue_id` đang bật. | `app/models/issue.rb:619` |
| BR-ISS-046 | `status_id` không nằm trong tập status cho phép (mục 5.3) bị **bỏ qua im lặng**; các thay đổi khác vẫn được lưu, API vẫn trả 204 (đã chạy thử). | `app/models/issue.rb:634` |
| BR-ISS-047 | Issue mới mà status đang có không nằm trong tập cho phép: đặt thành status cho phép đầu tiên theo `position`, nếu tập rỗng thì `default_status`. | `app/models/issue.rb:638` |
| BR-ISS-048 | Issue mới, tracker có `private_by_default`, yêu cầu **không chứa** khóa `is_private`, và người dùng được gán `is_private`: đặt riêng tư. Không có quyền thì issue vẫn công khai (đã chạy thử). | `app/models/issue.rb:643` |
| BR-ISS-049 | `parent_issue_id` nhận dạng `123` hoặc `#123`. Nếu sai định dạng, hoặc issue đó không thấy được và cũng không phải cha hiện tại, báo lỗi `invalid` trên `parent_issue_id`. Giữ nguyên cha hiện tại không thấy được là hợp lệ. | `app/models/issue.rb:656` |
| BR-ISS-050 | Chỉ nhận giá trị custom field mà người dùng nhìn thấy được và không `readonly`; các giá trị khác bị bỏ qua. | `app/models/issue.rb:661` |
| BR-ISS-051 | Khi đổi project, nếu `category_id` gửi lên trùng category cũ thì bỏ giá trị đó, để logic chọn category cùng tên (BR-ISS-082) có hiệu lực. | `app/models/issue.rb:602` |
| BR-ISS-052 | Khi sửa qua web/API, chuỗi `none` ở một thuộc tính nghĩa là xóa trắng; ở custom field dùng `__none__`. | `app/controllers/application_controller.rb:466` |
| BR-ISS-053 | `assigned_to_id = "me"` được đổi thành id người dùng hiện tại ở action tạo, form tạo, và sửa một issue; không áp dụng cho sửa hàng loạt. | `app/controllers/issues_controller.rb:581`, `app/controllers/issues_controller.rb:652` |

### 4.3. Tạo issue và giá trị mặc định

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-060 | Cần `add_issues` trong project; nếu yêu cầu không nêu project thì cần quyền này ở ít nhất một project. | `app/controllers/issues_controller.rb:163` |
| BR-ISS-061 | Form tạo không nêu project: chọn project đích cho phép đầu tiên. Không có project nào: lỗi 403 `error_no_projects_with_tracker_allowed_for_new_issue`. | `app/controllers/issues_controller.rb:629`, `app/controllers/issues_controller.rb:671` |
| BR-ISS-062 | Project không có tracker nào: lỗi `error_no_tracker_in_project`. Project có tracker nhưng người dùng không được dùng tracker nào: 403 `error_no_tracker_allowed_for_new_issue_in_project`. Không xác định được status: `error_no_default_issue_status`. Project không hợp lệ hoặc không được phép mà chỉ nêu trong dữ liệu issue của API: 422 với `blank` trên project, tracker, status (đã chạy thử). | `app/controllers/issues_controller.rb:655` |
| BR-ISS-063 | `start_date` mặc định là hôm nay (theo múi giờ người dùng) chỉ khi `setting.default_issue_start_date_to_creation_date` bật (mặc định tắt). | `app/controllers/issues_controller.rb:633` |
| BR-ISS-064 | `due_date` mặc định = hôm nay + `setting.default_issue_due_date_offset` ngày lịch, khi setting là số nguyên `>= 0`. Rỗng hoặc không hợp lệ: không đặt. Tính từ hôm nay, không từ `start_date`, và không bỏ qua ngày nghỉ. | `app/controllers/issues_controller.rb:634`, `app/models/setting.rb:281` |
| BR-ISS-065 | Hai mặc định trên đặt **trước** khi áp dữ liệu gửi lên, nên gửi giá trị rỗng sẽ xóa mặc định. | `app/controllers/issues_controller.rb:653` |
| BR-ISS-066 | Trước mỗi lần validate (cả tạo và sửa): core field bị tracker tắt được đặt về rỗng; `priority_id` rỗng thì lấy priority mặc định, không có mặc định thì priority active đầu tiên; `done_ratio` rỗng thì về 0. | `app/models/issue.rb:2158` |
| BR-ISS-067 | [QUIRK] Hệ quả: tracker tắt trường priority thì mỗi lần lưu issue bị đặt lại về priority mặc định, kể cả khi trước đó có giá trị khác; thay đổi được ghi journal (đã chạy thử). Xóa trắng `priority_id` không gây lỗi mà về mặc định. | `app/models/issue.rb:2158` |
| BR-ISS-068 | Khi tạo mà không có assignee: dùng `assigned_to` của category nếu còn giao được; nếu không, dùng `default_assigned_to` của project nếu còn giao được; nếu không, để trống. | `app/models/issue.rb:2051` |
| BR-ISS-069 | Issue mới chưa có version: dùng `default_version` của project nếu version đó đang `open` và được chia sẻ với project. | `app/models/issue.rb:470` |
| BR-ISS-070 | Khi tạo, custom field mà **author** không sửa được bị ép về giá trị mặc định của field, kể cả khi sao chép có giá trị khác. | `app/models/issue.rb:2172` |
| BR-ISS-071 | Tạo không ghi journal cho chính issue đó. Nếu có cha, issue cha nhận journal `child_id` (BR-ISS-385). | `app/models/journal.rb:91` |
| BR-ISS-072 | Sau khi tạo và commit, theo thứ tự: thêm watcher tự động (author, assignee, tùy preference), gửi thông báo `issue_added`, ghi journal cho cha. Watcher tự động vì vậy cũng nhận email (đã chạy thử). | `app/models/issue.rb:130-135` |
| BR-ISS-073 | Tạo với status đã đóng: `closed_on = created_on`. | `app/models/issue.rb:2103` |
| BR-ISS-074 | "Create and continue" mở lại form với cùng `tracker_id`, `parent_issue_id`, project. "Create and follow" (chỉ hiện khi tạo subtask có `back_url`) mở issue vừa tạo. | `app/controllers/issues_controller.rb:741` |
| BR-ISS-075 | Form tạo có đề xuất watcher: watcher đang active của bản gốc, cộng toàn bộ thành viên có thể theo dõi của project nếu số lượng không quá 20. | `app/helpers/issues_helper.rb:437` |
| BR-ISS-076 | Khi đổi project/tracker/status/category/issue cha trên form, giao diện gửi lại form để tính lại (không lưu). Đổi project: bỏ version đã chọn để lấy version mặc định của project mới. Status gửi lên bằng status mặc định cũ thì bị bỏ để tính lại. Đổi project hoặc tracker mà `is_private` khác `1`: bỏ giá trị để áp `private_by_default`. | `app/controllers/issues_controller.rb:638-651` |

### 4.4. Tác động khi gán project, tracker, status

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-080 | **Đổi tracker**: nếu status hiện tại là default của tracker cũ, hoặc không được tracker mới dùng, thì chuyển sang default của tracker mới. Ngược lại giữ nguyên. | `app/models/issue.rb:402` |
| BR-ISS-081 | "Status được tracker dùng" = status xuất hiện ở vế cũ hoặc mới của ít nhất một transition có `old_status_id <> new_status_id` của tracker. Nếu issue được tạo từ status 0 thì id 0 cũng nằm trong tập, không ảnh hưởng. | `app/models/tracker.rb:108` |
| BR-ISS-082 | **Đổi project** của issue đã có project: nếu tracker không thuộc project mới thì dùng tracker **đầu tiên** của project mới; category đổi thành category **cùng tên** ở project mới hoặc rỗng; version giữ lại nếu thuộc hoặc được chia sẻ với project mới, ngược lại rỗng; issue cha bị bỏ nếu vi phạm BR-ISS-271; custom field tính lại. | `app/models/issue.rb:437` |
| BR-ISS-083 | Đổi project của issue **mới** (gồm bản sao): assignee không giao được ở project mới thì bị bỏ. Issue đã tồn tại giữ nguyên assignee dù không thuộc project mới. | `app/models/issue.rb:453` |
| BR-ISS-084 | Đổi tracker hoặc project: custom field không áp dụng bị bỏ và việc mất giá trị được ghi journal; custom field mới áp dụng nhận giá trị mặc định. | `app/models/issue.rb:312` |
| BR-ISS-085 | Custom field của issue = giao của (field áp dụng cho project: `is_for_all` hoặc gắn vào project) và (field của tracker). | `app/models/issue.rb:300` |
| BR-ISS-086 | Khi gán hàng loạt trong code, `project`/`tracker` luôn được gán trước các thuộc tính khác. | `app/models/issue.rb:490` |
| BR-ISS-087 | `estimated_hours` dạng chuỗi được phân tích theo định dạng giờ; không phân tích được thì giữ nguyên chuỗi và validate báo lỗi. | `app/models/issue.rb:508` |

### 4.5. Validation

Lỗi gắn vào thuộc tính và mang khóa (key) để dịch. Cột "Điều kiện" nêu khi nào rule chạy.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-110 | `subject`, `project`, `tracker` bắt buộc: `blank`. | `app/models/issue.rb:73` |
| BR-ISS-111 | `priority`, `status`, `author` bắt buộc khi tạo hoặc khi trường tương ứng thay đổi: `blank`. | `app/models/issue.rb:74-76` |
| BR-ISS-112 | `subject` tối đa 255 ký tự: `too_long`. | `app/models/issue.rb:78` |
| BR-ISS-113 | `done_ratio` thuộc 0..100: `inclusion`. Không bắt buộc là bội của `issue_done_ratio_interval`; setting đó chỉ ảnh hưởng danh sách chọn. | `app/models/issue.rb:79` |
| BR-ISS-114 | `estimated_hours` rỗng hoặc là số `>= 0`: `invalid`. | `app/models/issue.rb:80` |
| BR-ISS-115 | `start_date`, `due_date` dạng chuỗi phải khớp `YYYY-MM-DD` và là ngày có thật: `not_a_date`. | `app/validators/date_validator.rb:20` |
| BR-ISS-116 | Khi một trong hai ngày thay đổi và cả hai có giá trị: `due_date >= start_date`, nếu không lỗi `greater_than_start_date` trên `due_date`. Bằng nhau là hợp lệ. | `app/models/issue.rb:791` |
| BR-ISS-117 | Khi `start_date` thay đổi và có giá trị: không được sớm hơn `soonest_start` (mục 5.6), nếu không lỗi `earlier_than_minimum_start_date` trên `start_date`, kèm ngày sớm nhất. Không kiểm tra khi `start_date` không đổi. | `app/models/issue.rb:795` |
| BR-ISS-118 | `fixed_version_id` có giá trị phải thuộc `assignable_versions`: `inclusion` trên `fixed_version_id`. | `app/models/issue.rb:799` |
| BR-ISS-119 | Đang mở lại issue mà version đích có status `closed`: lỗi base `error_can_not_reopen_issue_on_closed_version`. Version `locked` không chặn; đổi sang version khác trong cùng lần lưu cũng không chặn. | `app/models/issue.rb:802` |
| BR-ISS-120 | `category_id` phải là category của project: `inclusion`. | `app/models/issue.rb:807` |
| BR-ISS-121 | Tracker bị từ chối ở BR-ISS-044, hoặc tracker/project thay đổi mà tracker không thuộc project: `inclusion` trên `tracker_id`. Issue đang dùng tracker đã bị gỡ khỏi project vẫn sửa được nếu không đổi hai trường này. | `app/models/issue.rb:814` |
| BR-ISS-122 | `assigned_to_id` thay đổi và có giá trị: phải thuộc `assignable_users`, nếu không `invalid` trên `assigned_to_id`. | `app/models/issue.rb:822` |
| BR-ISS-123 | Giá trị cha không hợp lệ (BR-ISS-049): `invalid` trên `parent_issue_id`. | `app/models/issue.rb:829` |
| BR-ISS-124 | Cha phải ở project hợp lệ theo `setting.cross_project_subtasks` (BR-ISS-271): `invalid` trên `parent_issue_id`. | `app/models/issue.rb:832` |
| BR-ISS-125 | Khi **đổi** cha: bị từ chối (`invalid`) nếu việc dời ngày của issue này có thể dời ngày của cha mới; hoặc nếu cha mới hay tổ tiên của nó `precedes` một issue mà việc dời issue đó có thể dời issue này. Hàm `would_reschedule?` ở mục 5.7. | `app/models/issue.rb:834` |
| BR-ISS-126 | Gán cha đang đóng cho issue đang mở: lỗi base `open_issue_with_closed_parent`. Chỉ kiểm tra khi yêu cầu có gán cha. | `app/models/issue.rb:844` |
| BR-ISS-127 | Issue đã tồn tại không được lấy chính nó hoặc hậu duệ làm cha: `invalid` trên `parent_issue_id`. | `app/models/issue.rb:847`, `lib/redmine/nested_set/issue_nested_set.rb:167` |
| BR-ISS-128 | Các nhánh kiểm tra cha loại trừ nhau theo thứ tự 123, 124, 125, 126, 127: chỉ báo lỗi đầu tiên. | `app/models/issue.rb:829-855` |
| BR-ISS-129 | Trường `required` theo workflow phải có giá trị: `blank`. Người dùng xét là **author** khi tạo, là người của journal khi sửa, không có journal thì là người dùng hiện tại. | `app/models/issue.rb:859` |
| BR-ISS-130 | Ngoại lệ của BR-ISS-129: bỏ qua core field bị tracker tắt; bỏ qua `category_id` khi project không có category; bỏ qua `fixed_version_id` khi không có version nào gán được. | `app/models/issue.rb:869-874` |
| BR-ISS-131 | Custom field `required` theo workflow mà rỗng: lỗi gắn với **tên** custom field. | `app/models/issue.rb:863` |
| BR-ISS-132 | [QUIRK] Trường bị khóa do suy ra từ con (BR-ISS-038) vẫn bị kiểm tra `required`. Cha có `due_date` bắt buộc mà các con không có hạn thì không lưu được cha, dù người dùng không sửa được trường đó (đã chạy thử). | `app/models/issue.rb:859` |
| BR-ISS-133 | Khi tạo bằng sao chép: tracker của bản sao phải nằm trong tracker đích cho phép của người thực hiện, nếu không `invalid` trên `tracker`. | `app/models/issue.rb:880` |
| BR-ISS-134 | Validate custom field chỉ chạy khi tạo hoặc khi có custom field thay đổi, và chỉ cho field mà người dùng (chọn như BR-ISS-129) sửa được. | `app/models/issue.rb:892` |
| BR-ISS-135 | Token file đính kèm không tồn tại: lỗi base "N file không lưu được", chặn lưu issue. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:155` |

### 4.6. Assignee và version có thể chọn

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-150 | Người giao được của project: principal active là thành viên có ít nhất một vai trò `assignable` và vai trò đó có `view_issues` trên tracker của issue. Gồm `User`; thêm `Group` nếu `setting.issue_group_assignment` bật (mặc định tắt). | `app/models/project.rb:625` |
| BR-ISS-151 | Danh sách của một issue = BR-ISS-150, cộng author nếu đang active, cộng assignee trước khi sửa (kể cả đã khóa hoặc rời project). | `app/models/issue.rb:1046` |
| BR-ISS-152 | Form sửa một issue có thêm nhóm "người liên quan": author, assignee ngay trước đó, người viết ghi chú gần nhất mà người dùng thấy được. Ai không giao được thì hiện nhưng bị khóa. Thứ tự nhóm user/group theo `setting.assignee_dropdown_display_format`. | `app/helpers/application_helper.rb:695` |
| BR-ISS-153 | Version chọn được: các version `open` được chia sẻ với project; cộng version hiện tại (kể cả `locked`/`closed`) nếu version không đổi và project không đổi; nếu project đổi thì chỉ cộng khi version vẫn được chia sẻ. | `app/models/issue.rb:1058` |

### 4.7. Chuyển trạng thái

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-160 | Vai trò được xét trong workflow: chỉ vai trò có `add_issues` hoặc `edit_issues`. Vai trò khác không đóng góp transition và cũng không ảnh hưởng quyền trường. | `app/models/role.rb:153`, `app/models/issue.rb:2200` |
| BR-ISS-161 | Admin dùng transition của **tất cả** vai trò được xét, không phụ thuộc thành viên project. Admin **không** được tự do chuyển mọi trạng thái: vẫn phải có transition. | `app/models/issue.rb:2200` |
| BR-ISS-162 | Status xuất phát: issue mới dùng `old_status_id = 0`; issue đã tồn tại dùng status **đang lưu trong DB**, không phải status vừa chọn trên form. | `app/models/issue.rb:1111` |
| BR-ISS-163 | Nếu tracker đang bị đổi: status cũ là default của tracker cũ thì xuất phát từ default của tracker mới; nếu tracker mới có dùng status cũ thì xuất phát từ status cũ; ngược lại từ default của tracker mới. Transition tra theo tracker mới. | `app/models/issue.rb:1115` |
| BR-ISS-164 | Transition có cờ: `author = false, assignee = false` áp dụng cho mọi người có vai trò; `author = true` chỉ khi người dùng là author; `assignee = true` chỉ khi là assignee; cả hai cờ `true` thì là author **hoặc** assignee đều dùng được (đã chạy thử). | `app/models/issue_status.rb:72` |
| BR-ISS-165 | "Là assignee" xét theo assignee **trước khi sửa**, gồm trường hợp người dùng thuộc group được giao. | `app/models/issue.rb:1127` |
| BR-ISS-166 | Nhiều vai trò: hợp các transition. | `app/models/issue_status.rb:68` |
| BR-ISS-167 | Nếu có ít nhất một transition thì thêm status xuất phát vào tập (được giữ nguyên trạng thái). Nếu không có transition nào thì tập **rỗng**: form hiện status dạng chữ, không có ô chọn. | `app/models/issue.rb:1139` |
| BR-ISS-168 | Issue mới không có transition từ 0: tập chỉ gồm `default_status` của tracker. Nếu có transition từ 0 thì `default_status` **không** tự động nằm trong tập; issue nhận status cho phép đầu tiên (đã chạy thử). | `app/models/issue.rb:1140` |
| BR-ISS-169 | Còn hậu duệ đang mở (mọi cấp, kể cả hậu duệ người dùng không thấy): loại mọi status đóng khỏi tập. | `app/models/issue.rb:1083` |
| BR-ISS-170 | Đang bị ít nhất một issue mở chặn (`blocks`): loại mọi status đóng khỏi tập. Issue chặn đã bị xóa thì bỏ qua. | `app/models/issue.rb:1078` |
| BR-ISS-171 | Có tổ tiên bất kỳ cấp nào đang đóng: chỉ giữ status đóng (không mở lại được). | `app/models/issue.rb:1096` |
| BR-ISS-172 | Ba rule trên lọc cả status hiện tại. Ví dụ issue đang đóng mà bị chặn thì status đóng hiện tại cũng biến mất khỏi danh sách chọn. | `app/models/issue.rb:1143` |
| BR-ISS-173 | Khi bị giới hạn bởi 169-171, form hiện cảnh báo lý do (`notice_issue_not_closable_by_open_tasks`, `notice_issue_not_closable_by_blocking_issue`, `notice_issue_not_reopenable_by_closed_parent_issue`). | `app/views/issues/_attributes.html.erb` dòng 11 |
| BR-ISS-174 | [QUIRK] Các rule 169-171 chỉ lọc **danh sách lựa chọn**, không phải validation. Đường đi không qua bộ lọc này (đóng issue trùng ở BR-ISS-352) vẫn đóng được issue đang bị chặn hoặc còn con mở (đã chạy thử). | `app/models/issue.rb:2084` |
| BR-ISS-175 | Tập kết quả sắp theo `position` và không trùng. | `app/models/issue.rb:1142` |

### 4.8. Quyền trường theo workflow

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-180 | Quy tắc tra theo (tracker hiện tại, status hiện tại của đối tượng trong bộ nhớ, các vai trò được xét theo BR-ISS-160). | `app/models/issue.rb:724` |
| BR-ISS-181 | Một trường chỉ có quy tắc khi **mọi** vai trò được xét đều có quy tắc cho trường đó. Chỉ cần một vai trò không có thì trường tự do. | `app/models/issue.rb:759` |
| BR-ISS-182 | Mọi vai trò cùng `readonly`: `readonly`. Mọi vai trò cùng `required`: `required`. Trộn lẫn: `required` (đã chạy thử). | `app/models/issue.rb:761` |
| BR-ISS-183 | Custom field không hiển thị cho một vai trò được coi là `readonly` với vai trò đó, **ghi đè** quy tắc đã cấu hình. Field bị ẩn với mọi vai trò thì thành `readonly`; ẩn với vai trò này nhưng `required` với vai trò kia thì thành `required`. | `app/models/issue.rb:743` |
| BR-ISS-184 | [QUIRK] BR-ISS-183 chỉ chạy khi có ít nhất một `WorkflowPermission` bất kỳ cho (tracker, status, vai trò) đang xét. Không có thì kết quả là rỗng. Không gây lộ dữ liệu vì custom field ẩn còn bị lọc theo khả năng nhìn thấy. | `app/models/issue.rb:736` |
| BR-ISS-185 | Admin bị ràng buộc như người thường, với tập vai trò là mọi vai trò được xét. Thực tế hiếm khi mọi vai trò đều có quy tắc nên admin thường tự do. | `app/models/issue.rb:2200` |
| BR-ISS-186 | Không có vai trò nào được xét: không có quy tắc nào. | `app/models/issue.rb:728` |
| BR-ISS-187 | `readonly`: trường bị loại khỏi tập gán được (BR-ISS-037), không hiện ô nhập. `required`: kiểm tra ở BR-ISS-129. | `app/models/issue.rb:699`, `app/models/issue.rb:711` |

### 4.9. Quản trị workflow (chỉ admin)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-200 | Màn hình sửa chọn một hoặc nhiều vai trò và một hoặc nhiều tracker (`all` = tất cả; với vai trò là các vai trò được xét). | `app/controllers/workflows_controller.rb:140-158` |
| BR-ISS-201 | Mặc định chỉ hiện status có mặt trong transition (cũ khác mới) của các tracker đã chọn với các vai trò được xét. Không có status nào thì hiện tất cả. `used_statuses_only = 0`: hiện tất cả. | `app/controllers/workflows_controller.rb:160` |
| BR-ISS-202 | Có ba bảng: `always` (có hàng "issue mới" với status cũ = 0), `author`, `assignee` (không có hàng này). Đường chéo status cũ = status mới luôn hiện đã chọn và bị khóa, không lưu gì. | `app/helpers/workflows_helper.rb:77`, `app/views/workflows/_form.html.erb` dòng 22 |
| BR-ISS-203 | Khi các tổ hợp (vai trò x tracker) đã chọn có cấu hình khác nhau ở một ô, ô hiện ba lựa chọn Có / Không / Không đổi, mặc định Không đổi. Giá trị `no_change` bị loại trước khi lưu. | `app/helpers/workflows_helper.rb:87`, `app/controllers/workflows_controller.rb:45` |
| BR-ISS-204 | Lưu transition: với mỗi ô và mỗi tổ hợp, `1` tạo nếu chưa có, giá trị khác thì xóa. Bản ghi `always` tách riêng; `author` và `assignee` **dùng chung một bản ghi** với hai cờ, bỏ một cờ khi cờ kia còn thì chỉ sửa cờ. Bản ghi trùng thừa bị xóa. Toàn bộ trong một transaction. | `app/models/workflow_transition.rb:23` |
| BR-ISS-205 | Chỉ những ô có trong yêu cầu bị thay đổi; status không hiển thị giữ nguyên cấu hình. | `app/models/workflow_transition.rb:33` |
| BR-ISS-206 | Bảng quyền trường liệt kê: 4 trường không tắt được và các core field còn bật ở ít nhất một tracker đã chọn, cùng custom field của các tracker. Giá trị: trống, `readonly`, `required`. | `app/controllers/workflows_controller.rb:59` |
| BR-ISS-207 | `required` không được đề xuất cho trường vốn đã bắt buộc: `project_id`, `tracker_id`, `subject`, `priority_id`, `is_private` và custom field `is_required`. | `app/helpers/workflows_helper.rb:45` |
| BR-ISS-208 | Custom field không hiển thị với mọi vai trò đã chọn: ô bị khóa, nhãn "ẩn". | `app/helpers/workflows_helper.rb:64` |
| BR-ISS-209 | Lưu quyền trường: xóa quy tắc cũ của (tracker, vai trò, status, trường) rồi tạo lại nếu giá trị không rỗng. | `app/models/workflow_permission.rb:44` |
| BR-ISS-210 | `WorkflowPermission` hợp lệ khi `rule` là `readonly` hoặc `required`, có status, và `field_name` là một core field hoặc chuỗi toàn chữ số. | `app/models/workflow_permission.rb:21` |
| BR-ISS-211 | **Sao chép workflow**: chọn nguồn (tracker, vai trò) và nhiều đích. Nguồn có thể là `any` = "giống đích", nhưng không được cả hai cùng `any`. Thiếu nguồn: `error_workflow_copy_source`. Thiếu tracker hoặc vai trò đích: `error_workflow_copy_target`. | `app/controllers/workflows_controller.rb:86` |
| BR-ISS-212 | Mỗi cặp (tracker đích, vai trò đích): xóa **toàn bộ** transition và quyền trường hiện có rồi chép từ nguồn. Nguồn trùng đích thì bỏ qua cặp đó. | `app/models/workflow_rule.rb:56` |
| BR-ISS-213 | Trang tổng hợp đếm số transition theo từng cặp tracker và vai trò được xét. | `app/controllers/workflows_controller.rb:27` |

### 4.10. Quản trị status và tracker (chỉ admin)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-220 | Danh sách tracker và status mở qua API cho mọi người gọi được API; trang HTML chỉ cho admin (người đã đăng nhập khác nhận 406). | `app/controllers/application_controller.rb:658` |
| BR-ISS-221 | Đổi status từ mở sang đóng: mọi issue đang ở status đó và chưa có `closed_on` được đặt `closed_on` = thời điểm journal gần nhất chuyển issue **sang** status này; không có journal thì bằng `created_on`. Không ghi journal, không gửi mail. | `app/models/issue_status.rb:97` |
| BR-ISS-222 | Đổi status từ đóng sang mở: không sửa `closed_on` (đã chạy thử). | `app/models/issue_status.rb:98` |
| BR-ISS-223 | Không xóa được status đang được issue dùng (`error_issue_status_in_use_by_issues`) hoặc là default của tracker (`error_issue_status_default_for_trackers`). Hiện lỗi `error_unable_delete_issue_status`. | `app/models/issue_status.rb:115`, `app/controllers/issue_statuses_controller.rb:74` |
| BR-ISS-224 | Xóa status thì xóa mọi quy tắc workflow có status đó ở vế cũ hoặc mới. | `app/models/issue_status.rb:124` |
| BR-ISS-225 | "Cập nhật % theo status" chỉ chạy khi `issue_done_ratio = issue_status`: ghi thẳng `done_ratio` cho mọi issue theo `default_done_ratio` khác rỗng của status. Không ghi journal, không tính lại issue cha. Chế độ khác: báo `error_issue_done_ratios_not_updated`. | `app/models/issue_status.rb:48`, `app/controllers/issue_statuses_controller.rb:82` |
| BR-ISS-226 | Core field **tắt được**, theo đúng thứ tự bit 0..9: `assigned_to_id`, `category_id`, `fixed_version_id`, `parent_issue_id`, `start_date`, `due_date`, `estimated_hours`, `done_ratio`, `description`, `priority_id`. Bit = 1 nghĩa là **tắt**. Trường mới phải thêm vào cuối. | `app/models/tracker.rb:26` |
| BR-ISS-227 | Core field **không tắt được**: `project_id`, `tracker_id`, `subject`, `is_private`. | `app/models/tracker.rb:23` |
| BR-ISS-228 | Trường tắt ở tracker: không hiện, không gán được, bị xóa giá trị ở lần lưu kế tiếp (BR-ISS-066), và không ghi journal trừ khi vừa mất giá trị do đổi tracker. | `app/models/issue.rb:922`, `app/models/journal.rb:274` |
| BR-ISS-229 | Sao chép tracker (form): lấy mọi thuộc tính trừ `name`, `position`, cùng custom field và project. Tạo tracker có thể chép workflow của tracker khác cho **mọi vai trò được xét**. | `app/models/tracker.rb:84`, `app/controllers/trackers_controller.rb:46` |
| BR-ISS-230 | Tracker đang có issue thì không xóa được; hiện `error_can_not_delete_tracker_html` kèm liên kết các project liên quan. Xóa tracker thì xóa mọi quy tắc workflow của nó. | `app/controllers/trackers_controller.rb:89`, `app/models/tracker.rb:34` |
| BR-ISS-231 | Trang "Tổng hợp trường" sửa core field và custom field của nhiều tracker trong một lần lưu. Checkbox bị bỏ chọn nghĩa là tắt. | `app/controllers/trackers_controller.rb:105` |
| BR-ISS-232 | Tracker mới mặc định `default_status` là status có `position` nhỏ nhất. | `app/controllers/trackers_controller.rb:37` |
| BR-ISS-233 | Danh sách tracker người dùng nhìn thấy = tracker gắn với ít nhất một project mà người dùng có `view_issues` trên tracker đó. | `app/models/tracker.rb:58` |

### 4.11. Done ratio và tổng hợp lên issue cha

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-250 | `setting.issue_done_ratio = issue_field` (mặc định): `done_ratio` là giá trị người dùng nhập. | `app/models/issue.rb:786` |
| BR-ISS-251 | `issue_status`: khi status có `default_done_ratio`, giá trị **đọc ra** luôn là giá trị của status, bất kể giá trị lưu. Khi lưu, giá trị này được ghi vào cột. Status không có `default_done_ratio` thì dùng giá trị lưu. | `app/models/issue.rb:774`, `app/models/issue.rb:901` |
| BR-ISS-252 | Ở chế độ `issue_status`, form không có ô nhập `done_ratio`. API vẫn gán được giá trị nhưng sẽ bị giá trị của status ghi đè nếu status có `default_done_ratio`. | `app/views/issues/_attributes.html.erb` dòng 88, `app/models/issue.rb:901` |
| BR-ISS-253 | Ba setting `parent_issue_dates`, `parent_issue_priority`, `parent_issue_done_ratio` nhận `derived` (mặc định) hoặc `independent`. Mỗi setting quyết định riêng việc cha lấy giá trị từ con. | `app/models/issue.rb:1518-1528` |
| BR-ISS-254 | Cha được tính lại sau **mọi** lần lưu của một con (kể cả khi con không đổi trường liên quan) và sau khi xóa con. | `app/models/issue.rb:1917` |
| BR-ISS-255 | Priority của cha = priority có `position` cao nhất trong các con **trực tiếp đang mở**. Mọi con đã đóng: về priority mặc định; không có mặc định thì giữ nguyên. | `app/models/issue.rb:1926` |
| BR-ISS-256 | `start_date` của cha = nhỏ nhất, `due_date` = lớn nhất trong các con trực tiếp (cả con đã đóng). Nếu kết quả có `due_date < start_date` thì hoán đổi hai giá trị. Mọi con không có ngày thì cha cũng bị xóa ngày. | `app/models/issue.rb:1937` |
| BR-ISS-257 | `done_ratio` của cha = trung bình có trọng số theo `total_estimated_hours` của con trực tiếp, làm tròn **xuống**. Con đã đóng tính là 100. Con không có ước lượng dùng trọng số bằng trung bình ước lượng của các con có ước lượng; không con nào có thì trọng số 1. Pseudocode ở mục 5.5. | `app/models/issue.rb:1946` |
| BR-ISS-258 | Phải tính bằng số hữu tỉ chính xác, không dùng số thực: các con đều 100% phải cho đúng 100, không được ra 99. | `app/models/issue.rb:1953` |
| BR-ISS-259 | Bỏ qua tính `done_ratio` cho cha khi chế độ là `issue_status` và status của cha có `default_done_ratio`. | `app/models/issue.rb:1948` |
| BR-ISS-260 | [QUIRK] `total_estimated_hours` của một con có hậu duệ chỉ cộng các issue **người đang thao tác nhìn thấy**. Cùng một cây, `done_ratio` của cha có thể khác nhau tùy ai lưu. | `app/models/issue.rb:1218` |
| BR-ISS-261 | Việc tính lại lưu cha không qua validation, không ghi journal cho cha, nhưng làm thay đổi `updated_on` và tăng `lock_version` của cha (đã chạy thử). Hệ quả: người đang mở form của cha có thể gặp xung đột khi con được sửa. | `app/models/issue.rb:1973` |
| BR-ISS-262 | Lưu cha lại kích hoạt tính lại ông, đệ quy tới gốc. | `app/models/issue.rb:1972` |
| BR-ISS-263 | Khi con cuối cùng bị xóa hoặc chuyển đi, cha thành issue lá: các giá trị **giữ nguyên** kết quả tổng hợp cuối cùng và sửa được trở lại (đã chạy thử). | `app/models/issue.rb:1518` |
| BR-ISS-264 | Việc đóng hết con không tự động đóng cha. | `app/models/issue.rb:1924` |

### 4.12. Cây subtask

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-270 | Mỗi issue có tối đa một cha, độ sâu không giới hạn. Mọi issue thuộc một cây xác định bởi `root_id`; `lft`/`rgt` tính trong phạm vi cây. Issue đứng riêng: `root_id = id, lft = 1, rgt = 2`. | `lib/redmine/nested_set/issue_nested_set.rb:75` |
| BR-ISS-271 | Project hợp lệ của cha theo `setting.cross_project_subtasks` (mặc định `tree`): cùng project luôn hợp lệ; `system` mọi project; `tree` cùng cây project; `hierarchy` project cha là tổ tiên hoặc hậu duệ của project con; `descendants` project cha là tổ tiên của project con; rỗng chỉ cùng project. | `app/models/issue.rb:1610` |
| BR-ISS-272 | Anh em trong cây sắp theo **id tăng dần**: khi chèn hoặc chuyển, issue đứng ngay sau anh em có id lớn nhất nhỏ hơn nó. | `lib/redmine/nested_set/issue_nested_set.rb:38` |
| BR-ISS-273 | Là lá khi `rgt - lft = 1`. Hậu duệ: cùng `root_id`, `lft`/`rgt` nằm trong khoảng. Tổ tiên: ngược lại. | `lib/redmine/nested_set/traversing.rb:41-100` |
| BR-ISS-274 | Chuyển issue sang cha khác mang theo toàn bộ cây con. Thao tác phải khóa các cây liên quan để tránh hỏng `lft`/`rgt` khi chạy đồng thời. | `lib/redmine/nested_set/issue_nested_set.rb:82`, `lib/redmine/nested_set/issue_nested_set.rb:171` |
| BR-ISS-275 | Sau khi đổi cha, mọi quan hệ của issue và hậu duệ được validate lại; quan hệ không còn hợp lệ (ví dụ giữa issue và cha mới của nó) bị **xóa im lặng**, không ghi journal (đã chạy thử). | `app/models/issue.rb:1905` |
| BR-ISS-276 | Sau khi đổi cha, cả cha cũ và cha mới được tính lại theo mục 4.11. | `app/models/issue.rb:1913`, `app/models/issue.rb:1917` |
| BR-ISS-277 | Có thể dựng lại toàn bộ `root_id`/`lft`/`rgt` từ `parent_id` cho tất cả cây hoặc một cây. Bản viết lại có thể dùng cách lưu cây khác nếu giữ được thứ tự và các phép duyệt. [RAILS] | `lib/redmine/nested_set/issue_nested_set.rb:211-231` |

### 4.13. Ngày làm việc và dời lịch

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-290 | Ngày nghỉ = thứ trong tuần thuộc `setting.non_working_week_days` (1 = thứ Hai, 7 = Chủ nhật, mặc định `6, 7`) hoặc ngày có trong `NonWorkingDate`. | `lib/redmine/utils/date_calculation.rb:77` |
| BR-ISS-291 | Nếu cấu hình cả 7 thứ là ngày nghỉ thì coi như không có thứ nào là ngày nghỉ. | `lib/redmine/utils/date_calculation.rb:82` |
| BR-ISS-292 | `working_days(a, b)` = số ngày làm việc trong khoảng (a, b], tức không tính a, có tính b. `b <= a` thì 0. | `lib/redmine/utils/date_calculation.rb:31` |
| BR-ISS-293 | `add_working_days(d, n)`: `n > 0` thì là ngày làm việc thứ n sau d; `n <= 0` thì trả về d **không đổi**, kể cả d là ngày nghỉ. | `lib/redmine/utils/date_calculation.rb:54` |
| BR-ISS-294 | `next_working_date(d)` = ngày làm việc đầu tiên từ d trở đi, có thể là chính d. | `lib/redmine/utils/date_calculation.rb:71` |
| BR-ISS-295 | Thời lượng làm việc của issue = `working_days(next_working_date(start_date), due_date)`; thiếu một trong hai ngày thì 0. Issue bắt đầu và kết thúc cùng ngày có thời lượng 0. | `app/models/issue.rb:1454` |
| BR-ISS-296 | Ngày nghỉ **không** cản người dùng tự nhập ngày rơi vào ngày nghỉ; chỉ dùng khi hệ thống tự dời lịch và tính ngày sớm nhất. | `app/models/issue.rb:1473` |
| BR-ISS-297 | Ngày sớm nhất do một quan hệ `precedes` áp lên issue sau = `add_working_days(due_date hoặc start_date của issue trước, 1 + delay)`. Issue trước không có ngày nào thì không có ràng buộc. | `app/models/issue_relation.rb:193` |
| BR-ISS-298 | `soonest_start` của issue = lớn nhất trong các ngày ở BR-ISS-297 từ mọi issue trước nó, và (khi `parent_issue_dates = derived`) `soonest_start` của cha. | `app/models/issue.rb:1458` |
| BR-ISS-299 | Khi `start_date` hoặc `due_date` của issue thay đổi và được lưu: với mỗi quan hệ `precedes` xuất phát từ nó, dời issue sau tới ngày ở BR-ISS-297. | `app/models/issue.rb:2062` |
| BR-ISS-300 | Dời lịch là "bám sát": issue sau được đặt **đúng** ngày sớm nhất, kể cả khi đang bắt đầu **muộn hơn**. Khi issue trước lùi hạn sớm lên thì issue sau cũng bị kéo sớm lên, nhưng không sớm hơn `soonest_start` tính từ mọi ràng buộc (đã chạy thử). | `app/models/issue.rb:1482` |
| BR-ISS-301 | Tạo quan hệ `precedes`/`follows` cũng dời issue sau ngay lập tức theo cách trên, kể cả khi issue sau đang không có ngày: khi đó `start_date = due_date = ngày sớm nhất` (đã chạy thử). | `app/models/issue_relation.rb:175`, `app/models/issue_relation.rb:186` |
| BR-ISS-302 | Dời issue giữ nguyên thời lượng làm việc: `start_date = next_working_date(ngày)`, `due_date = add_working_days(start_date, thời lượng)`. Hệ quả: issue chỉ có một trong hai ngày sẽ có `due_date = start_date` sau khi dời (đã chạy thử). | `app/models/issue.rb:1473` |
| BR-ISS-303 | Bỏ qua nếu `start_date` đã đúng bằng ngày đích. | `app/models/issue.rb:1486` |
| BR-ISS-304 | Issue sau đã đóng vẫn bị dời lịch (đã chạy thử). | `app/models/issue.rb:1482` |
| BR-ISS-305 | Issue sau là cha có ngày `derived`: không dời cha mà dời các **lá** của nó: lá không có `start_date`; lá có `start_date` bằng `start_date` của cha; lá có `start_date` sớm hơn ngày đích. Lá khác giữ nguyên. | `app/models/issue.rb:1504` |
| BR-ISS-306 | Dời lịch lan truyền: issue sau lưu xong lại dời các issue sau nó. | `app/models/issue.rb:2062` |
| BR-ISS-307 | Issue sau được ghi journal đổi ngày dưới tên người thực hiện khi thao tác gốc có journal. Các lá ở BR-ISS-305 bị dời **không** có journal. | `app/models/issue.rb:1492`, `app/models/issue.rb:1510` |
| BR-ISS-308 | Issue sau được lưu có validation; nếu không hợp lệ thì việc dời bị bỏ im lặng. Nếu bản ghi vừa bị người khác sửa thì đọc lại và thử thêm một lần. | `app/models/issue.rb:1495` |
| BR-ISS-309 | Xóa hết ngày của issue trước, hoặc xóa quan hệ, không thay đổi ngày của issue sau (đã chạy thử). | `app/models/issue_relation.rb:188` |
| BR-ISS-310 | Việc dời ngày bỏ qua quyền: người dùng không cần quyền sửa issue bị dời. | `app/models/issue.rb:1482` |

### 4.14. Quan hệ giữa issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-320 | Liệt kê (`/issues/:id/relations`) và tạo quan hệ cần `manage_issue_relations`. Xem một quan hệ theo id chỉ cần thấy cả hai issue. Ở trang issue, người có `view_issues` vẫn thấy khối quan hệ. | `lib/redmine/preparation.rb:71`, `app/controllers/issue_relations_controller.rb:23`, `app/controllers/issue_relations_controller.rb:38` |
| BR-ISS-321 | Chỉ hiển thị quan hệ mà issue ở đầu kia người dùng nhìn thấy được. | `app/controllers/issue_relations_controller.rb:29`, `app/controllers/issues_controller.rb:113` |
| BR-ISS-322 | Xóa quan hệ: phải thấy cả hai issue và có `manage_issue_relations` ở **ít nhất một** trong hai project. | `app/models/issue_relation.rb:107` |
| BR-ISS-323 | `issue_to_id` nhận `123` hoặc `#123`, có khoảng trắng thừa cũng được. Issue đích phải nhìn thấy được, nếu không coi như không có: `blank` trên `issue_to`. | `app/models/issue_relation.rb:86` |
| BR-ISS-324 | Một yêu cầu tạo được nhiều quan hệ: `issue_to_id` là chuỗi phân cách bằng dấu phẩy. Xử lý độc lập từng issue; issue lỗi không cản issue khác. API chỉ trả kết quả của issue **cuối cùng**. | `app/controllers/issue_relations_controller.rb:46` |
| BR-ISS-325 | `relation_type` mặc định `relates`; phải thuộc danh sách ở mục 2.6: `inclusion`. | `app/models/issue_relation.rb:73`, `app/models/issue_relation.rb:113` |
| BR-ISS-326 | `delay` rỗng hoặc là số: `not_a_number`. Phần lẻ bị cắt khi lưu. Số âm hợp lệ. | `app/models/issue_relation.rb:74` |
| BR-ISS-327 | `delay` chỉ có nghĩa với `precedes`: rỗng thì lưu 0; loại khác luôn lưu rỗng. | `app/models/issue_relation.rb:178` |
| BR-ISS-328 | `delay <= -1` không cho issue sau bắt đầu trước hạn của issue trước: ngày sớm nhất chính là `due_date` (hoặc `start_date`) của issue trước, đẩy tới ngày làm việc (đã chạy thử). | `lib/redmine/utils/date_calculation.rb:54` |
| BR-ISS-329 | Mỗi cặp có thứ tự (`issue_from_id`, `issue_to_id`) chỉ có một quan hệ, **bất kể loại**: `taken`. Trùng do chạy đồng thời cũng trả `taken` nhờ chỉ mục duy nhất trong DB. | `app/models/issue_relation.rb:75`, `app/controllers/issue_relations_controller.rb:59` |
| BR-ISS-330 | Không tự quan hệ với chính mình: `invalid` trên `issue_to_id`. | `app/models/issue_relation.rb:124` |
| BR-ISS-331 | Hai issue khác project: cần `setting.cross_project_issue_relations` (mặc định tắt): `not_same_project`. | `app/models/issue_relation.rb:125` |
| BR-ISS-332 | Không tạo vòng: `precedes`/`follows` theo `would_reschedule?`, `blocks`/`blocked` theo chuỗi chặn, `relates` khi đã có quan hệ bất kỳ theo chiều ngược: lỗi base `circular_dependency`. | `app/models/issue_relation.rb:233` |
| BR-ISS-333 | Không nối issue với tổ tiên hoặc hậu duệ của nó, với mọi loại quan hệ: `cant_link_an_issue_with_a_descendant`. | `app/models/issue_relation.rb:132` |
| BR-ISS-334 | Chuẩn hóa chiều (mục 2.6) làm **sau** validation, để form báo lỗi vẫn hiện đúng như người dùng nhập. | `app/models/issue_relation.rb:220` |
| BR-ISS-335 | [QUIRK] Uniqueness kiểm tra trước khi đảo chiều, nên `follows` trùng với một `precedes` đã có không bị bắt ở bước này. Nó bị bắt bởi kiểm tra vòng hoặc bởi chỉ mục DB. | `app/models/issue_relation.rb:75`, `app/models/issue_relation.rb:220` |
| BR-ISS-336 | Tạo hoặc xóa quan hệ qua giao diện/API ghi journal `relation` cho **cả hai** issue, mỗi bên theo loại nhìn từ phía mình. | `app/models/journal.rb:258`, `app/controllers/issue_relations_controller.rb:57` |
| BR-ISS-337 | `duplicates` và `copied_to` không bị kiểm tra vòng: A `duplicates` B và B `duplicates` A cùng tồn tại được. Hệ quả nghiêm trọng ở BR-ISS-355. | `app/models/issue_relation.rb:233` |

### 4.15. Đóng, mở lại, issue trùng

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-350 | "Đang đóng" = issue mới có status đóng, hoặc status chuyển từ mở sang đóng. Chuyển giữa hai status đóng không tính. | `app/models/issue.rb:1019` |
| BR-ISS-351 | Khi đang đóng: `closed_on = updated_on` của lần lưu đó. Sửa issue đã đóng không đổi `closed_on`. Mở lại giữ nguyên; đóng lần nữa thì cập nhật. | `app/models/issue.rb:2103` |
| BR-ISS-352 | Khi đang đóng và `setting.close_duplicate_issues` bật (mặc định bật): mọi issue `duplicates` issue này mà đang mở được đóng với **cùng status**, cùng người, cùng ghi chú và cùng cờ riêng tư. Chiều ngược lại không xảy ra: đóng bản trùng không đóng bản gốc. | `app/models/issue.rb:2071` |
| BR-ISS-353 | Đóng bản trùng bỏ qua validation, quyền, workflow, việc bị chặn và con đang mở (đã chạy thử). | `app/models/issue.rb:2084` |
| BR-ISS-354 | Lan truyền: đóng bản trùng lại đóng các bản trùng của nó. Có journal thì gửi thông báo cho từng issue. | `app/models/issue.rb:2071` |
| BR-ISS-355 | [QUIRK] Nếu có vòng `duplicates` (A trùng B và B trùng A), đóng một issue gây **đệ quy vô hạn** và yêu cầu lỗi 500 (đã chạy thử). Bản viết lại nên nhớ các issue đã xử lý để dừng vòng. | `app/models/issue.rb:2071` |
| BR-ISS-356 | Đóng bản trùng xảy ra **trước** khi lưu issue gốc, trong cùng transaction. | `app/models/issue.rb:118` |

### 4.16. Journal (lịch sử)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-370 | Mỗi lần sửa issue có người thực hiện tạo **một** journal gồm ghi chú và các thay đổi. Journal rỗng (không ghi chú, không thay đổi) không được lưu. | `app/models/journal.rb:102` |
| BR-ISS-371 | Thuộc tính được ghi: mọi cột của issue trừ `id`, `root_id`, `lft`, `rgt`, `lock_version`, `created_on`, `updated_on`, `closed_on`, và trừ core field bị tracker tắt. Tức gồm: `tracker_id`, `project_id`, `subject`, `description`, `due_date`, `category_id`, `status_id`, `assigned_to_id`, `priority_id`, `fixed_version_id`, `author_id`, `start_date`, `done_ratio`, `estimated_hours`, `parent_id`, `is_private`. | `app/models/issue.rb:922` |
| BR-ISS-372 | So sánh giá trị lúc mở journal với lúc lưu. Bỏ qua nếu bằng nhau hoặc cả hai đều rỗng (`null` và chuỗi rỗng là như nhau). | `app/models/journal.rb:271` |
| BR-ISS-373 | Trường bị mất do đổi tracker vẫn được ghi, vì xét hợp của tập trường trước và sau. | `app/models/journal.rb:274` |
| BR-ISS-374 | Custom field nhiều giá trị: một detail cho mỗi giá trị bị bớt (`old_value`) và mỗi giá trị được thêm (`value`). | `app/models/journal.rb:297` |
| BR-ISS-375 | Thêm file: detail `attachment`; không ghi khi issue đang được tạo bằng sao chép. Xóa file: detail `attachment` với tên file ở `old_value`. | `app/models/issue.rb:2017`, `app/models/issue.rb:2024` |
| BR-ISS-376 | Các thay đổi file, thuộc tính và ghi chú trong cùng một lần gửi form nằm chung một journal. | `app/models/issue.rb:2009` |
| BR-ISS-377 | **Tách ghi chú riêng tư**: tạo journal có `private_notes`, có ghi chú **và** có thay đổi thì tách thành hai journal: journal thứ nhất công khai chỉ chứa thay đổi, journal thứ hai riêng tư chỉ chứa ghi chú, cùng `created_on`. Journal thay đổi có id nhỏ hơn. Mỗi journal gửi thông báo riêng (đã chạy thử). | `app/models/journal.rb:338` |
| BR-ISS-378 | Đánh dấu riêng tư nhưng ghi chú rỗng: cờ riêng tư bị bỏ (đã chạy thử). | `app/models/journal.rb:350` |
| BR-ISS-379 | Người thấy ghi chú riêng tư: người viết ghi chú, hoặc có `view_private_notes` trong project. Thay đổi thuộc tính không bao giờ riêng tư. | `app/models/journal.rb:86`, `app/models/journal.rb:165` |
| BR-ISS-380 | Detail custom field chỉ hiện nếu field còn tồn tại và người xem thấy được. Detail quan hệ chỉ hiện nếu issue kia còn tồn tại và thấy được. Detail khác luôn hiện. | `app/models/journal.rb:122` |
| BR-ISS-381 | Danh sách lịch sử sắp theo `created_on`, `id`. Số thứ tự `#n` gán **trước** khi lọc, nên người không thấy ghi chú riêng tư sẽ thấy số bị nhảy. | `app/models/issue.rb:950` |
| BR-ISS-382 | Sau khi lọc, journal không có ghi chú và không có detail nhìn thấy được thì ẩn hoàn toàn. | `app/models/issue.rb:967` |
| BR-ISS-383 | Thứ tự hiển thị đảo ngược nếu preference người dùng chọn bình luận mới nhất trước. | `app/controllers/issues_controller.rb:110` |
| BR-ISS-384 | **Sửa ghi chú**: phải thấy journal, và có `edit_issue_notes`, hoặc là người viết và có `edit_own_issue_notes`; người ẩn danh không được. Vi phạm: 403. Lưu `updated_by`; giao diện hiện "đã sửa" khi `updated_on` khác `created_on`. | `app/models/journal.rb:150`, `app/controllers/journals_controller.rb:86` |
| BR-ISS-385 | Khi issue đổi cha, được tạo có cha, hoặc bị xóa: cha cũ và cha mới nhận journal `attr/child_id` (cha cũ có `old_value` = id con; cha mới có `value` = id con), sau khi giao dịch đã commit. | `app/models/issue.rb:2117` |
| BR-ISS-386 | [QUIRK] Journal ở BR-ISS-385 chỉ được ghi nếu **người thao tác nhìn thấy** issue cha. Không thấy thì cha không có dấu vết (đã chạy thử). | `app/models/issue.rb:2131`, `app/models/issue.rb:2142` |
| BR-ISS-387 | Con bị xóa kéo theo do xóa cha không ghi journal cho cha đang bị xóa. | `app/models/issue.rb:2119` |
| BR-ISS-388 | Sửa cờ `private_notes` khi sửa ghi chú cần `set_notes_private`; không có quyền thì cờ bị bỏ qua. | `app/models/journal.rb:80` |
| BR-ISS-389 | **"Xóa ghi chú"** trên giao diện là cập nhật ghi chú thành rỗng. Journal **không** bị xóa khỏi DB, kể cả khi không có detail; nó chỉ bị ẩn khỏi lịch sử (BR-ISS-382). | `app/helpers/journals_helper.rb:59`, `app/controllers/journals_controller.rb:86` |
| BR-ISS-390 | Sửa ghi chú không tạo journal mới, không gửi email, không đổi `updated_on` của issue. | `app/models/journal.rb:66` |
| BR-ISS-391 | [QUIRK] Gọi API sửa journal mà thiếu đối tượng `journal` gây lỗi 500 (đã chạy thử). | `app/controllers/journals_controller.rb:88` |
| BR-ISS-392 | Tạo journal tự thêm người viết làm watcher nếu preference `issue_contributed_to` bật, và assignee là `User` nếu preference của họ có `issue_assigned_to_me`. Người đó phải active, thấy được issue và chưa theo dõi. | `app/models/journal.rb:357`, `app/models/concerns/issue/auto_watchable.rb:25` |
| BR-ISS-393 | Xem khác biệt (diff): với `description` theo mặc định, hoặc theo `detail_id`. Custom field không thấy được: từ chối. Không có detail: 404. | `app/controllers/journals_controller.rb:48` |
| BR-ISS-394 | Ghi chú rỗng nhưng có thay đổi, hoặc có ghi chú mà không thay đổi, đều làm mới `updated_on` và tăng `lock_version`. Không có gì thì không đổi (đã chạy thử). | `app/models/issue.rb:2091` |
| BR-ISS-395 | Feed Atom `/issues/changes` trả 25 journal mới nhất khớp bộ lọc hiện tại (bộ lọc: xem 06-queries-import-export.md). | `app/controllers/journals_controller.rb:36` |

### 4.17. Cập nhật một issue và khóa lạc quan

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-400 | Form sửa gửi kèm `lock_version` lúc mở form và `last_journal_id`. Nếu `lock_version` khác giá trị trong DB, việc lưu bị hủy toàn bộ và màn hình xung đột hiện ra. | `app/controllers/issues_controller.rb:223` |
| BR-ISS-401 | Yêu cầu không gửi `lock_version` (thường là API) thì không phát hiện xung đột với bản đã mở trước đó: người lưu sau thắng. | `app/models/issue.rb:512` |
| BR-ISS-402 | Màn hình xung đột liệt kê các journal có id lớn hơn `last_journal_id` (gửi giá trị rỗng thì liệt kê tất cả, không gửi tham số thì không liệt kê). Ghi chú riêng tư chỉ hiện khi có `view_private_notes`. | `app/controllers/issues_controller.rb:229`, `app/models/issue.rb:940` |
| BR-ISS-403 | [QUIRK] Ở đây người viết không có `view_private_notes` không thấy ghi chú riêng tư của **chính mình**, khác với BR-ISS-379. | `app/controllers/issues_controller.rb:231` |
| BR-ISS-404 | Người dùng chọn: `overwrite` = áp mọi thay đổi của mình lên bản mới nhất; `add_notes` = chỉ thêm `notes` và `private_notes`, bỏ thay đổi khác (chỉ hiện khi có ghi chú); `cancel` = bỏ tất cả, quay lại trang issue. | `app/controllers/issues_controller.rb:584` |
| BR-ISS-405 | File đã tải lên khi gặp xung đột được giữ lại để gửi lại, không mất. | `app/controllers/issues_controller.rb:227` |
| BR-ISS-406 | [QUIRK] Qua API, xung đột trả về 422 với danh sách lỗi **rỗng** (đã chạy thử). | `app/controllers/issues_controller.rb:250` |
| BR-ISS-407 | Trong cùng form có thể ghi giờ: tạo time entry khi có giờ hoặc bình luận và người dùng có `log_time`; người ghi và người làm là người hiện tại, ngày mặc định hôm nay. Issue và time entry lưu trong một transaction: một bên lỗi thì cả hai không lưu. | `app/controllers/issues_controller.rb:681` |
| BR-ISS-408 | Vừa đóng issue vừa ghi giờ trong cùng lần gửi được chấp nhận; ghi giờ lên issue đã đóng từ trước phụ thuộc `timelog_accept_closed_issues` (xem 07-time-tracking.md). | `test/functional/issues_controller_test.rb:6874` |
| BR-ISS-409 | Gửi file mà không có quyền thêm file: file bị bỏ, hiện cảnh báo số file không lưu; các thay đổi khác vẫn lưu. | `app/controllers/issues_controller.rb:213` |
| BR-ISS-410 | Lưu thành công: về `back_url` nếu hợp lệ (cùng host), ngược lại về trang issue. Không có gì thay đổi thì không hiện thông báo thành công. Giữ thông tin issue trước/sau. | `app/controllers/issues_controller.rb:237` |

### 4.18. Sao chép issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-430 | Cần `copy_issues` ở project **nguồn** và `add_issues` ở project **đích**; issue nguồn phải thấy được (không thấy: 404). | `app/controllers/issues_controller.rb:607`, `app/controllers/issues_controller.rb:163` |
| BR-ISS-431 | Chép mọi thuộc tính trừ `id`, `root_id`, `parent_id`, `lft`, `rgt`, `created_on`, `updated_on`, `status_id`, `closed_on`, `done_ratio`; chép giá trị custom field. Author của bản sao là người thực hiện. | `app/models/issue.rb:317` |
| BR-ISS-432 | Status của bản sao là default của tracker, `done_ratio` = 0 (hoặc theo status ở chế độ `issue_status`). Người dùng có thể chọn status khác trong tập cho phép của issue mới. | `app/models/issue.rb:317` |
| BR-ISS-433 | Sao chép một issue qua form: bản sao có cùng issue cha với bản gốc. Sao chép hàng loạt: bản sao **không** có cha, trừ khi người dùng nhập cha mới. | `app/controllers/issues_controller.rb:622`, `app/models/issue.rb:317` |
| BR-ISS-434 | Chép file: theo `setting.copy_attachments_on_issue_copy`: `yes` luôn chép, `no` không bao giờ, `ask` (mặc định) theo checkbox. Bản sao dùng chung file trên đĩa (xem 09-content-collaboration.md). Không ghi detail `attachment`. | `app/controllers/issues_controller.rb:729` |
| BR-ISS-435 | Tạo quan hệ `copied_to` từ bản gốc sang bản sao theo `setting.link_copied_issue`: `yes`, `no`, `ask` (mặc định, theo checkbox). Chỉ tạo khi cùng project hoặc bật `cross_project_issue_relations`. Lỗi tạo quan hệ chỉ ghi log, bản sao vẫn được lưu. | `app/controllers/issues_controller.rb:716`, `app/models/issue.rb:1829` |
| BR-ISS-436 | Quan hệ được ghi journal ở cả hai issue khi thao tác có người thực hiện (luôn đúng với form). | `app/models/issue.rb:1832` |
| BR-ISS-437 | Chép watcher: cần `add_issue_watchers`; chỉ chép watcher đang active mà người thực hiện nhìn thấy (không có `view_issue_watchers` thì chỉ thấy chính mình). | `app/controllers/issues_controller.rb:618`, `app/models/issue.rb:340` |
| BR-ISS-438 | Chép subtask khi được chọn (form mở lần đầu chọn sẵn): duyệt toàn bộ hậu duệ theo thứ tự cây, chỉ chép hậu duệ mà người thực hiện nhìn thấy và có cha đã được chép. Bỏ một nút thì bỏ cả nhánh. | `app/models/issue.rb:1851` |
| BR-ISS-439 | Subtask được chép: author và project theo bản sao gốc; version bị xóa nếu không còn `open`; assignee bị xóa nếu không active; status về default; các tùy chọn file, watcher, liên kết áp dụng giống issue gốc. | `app/models/issue.rb:1868` |
| BR-ISS-440 | Subtask chép lỗi thì bị bỏ qua, chỉ ghi log, không báo người dùng. Ví dụ: tạo bản sao với status đóng thì các con (đang mở) không chép được vì BR-ISS-126 (đã chạy thử). | `app/models/issue.rb:1880` |
| BR-ISS-441 | Sao chép một issue thành con của chính nó hoặc của hậu duệ nó: bản sao không tự chép chính mình. | `app/models/issue.rb:1853` |
| BR-ISS-442 | Sao chép không chép: journal, time entry, quan hệ khác, changeset, reaction. | `app/models/issue.rb:317` |

### 4.19. Chuyển issue sang project khác

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-450 | Cần quyền sửa issue và project đích thuộc BR-ISS-042. Trường bị điều chỉnh theo BR-ISS-082. | `app/models/issue.rb:592` |
| BR-ISS-451 | Mọi time entry của issue chuyển theo project mới. Activity đổi sang bản riêng của project đích nếu có, ngược lại về activity dùng chung. | `app/models/issue.rb:1790`, `app/models/time_entry_activity.rb:97` |
| BR-ISS-452 | `cross_project_issue_relations` tắt: xóa **mọi** quan hệ của issue, kể cả với issue đã ở sẵn project đích. Không ghi journal. | `app/models/issue.rb:1801` |
| BR-ISS-453 | Con trực tiếp đang ở **cùng project cũ** được chuyển theo, đệ quy. Con giữ nguyên tracker. Con ở project khác không bị chuyển. | `app/models/issue.rb:1807` |
| BR-ISS-454 | Một con không lưu được (thường do tracker không có ở project đích): hủy toàn bộ việc chuyển, lỗi base `error_move_of_child_not_possible`. | `app/models/issue.rb:1810` |
| BR-ISS-455 | Con được chuyển không có journal cho việc đổi project (đã chạy thử). | `app/models/issue.rb:1811` |

### 4.20. Sửa và sao chép hàng loạt

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-460 | Sửa hàng loạt: **mọi** issue đã chọn phải thỏa BR-ISS-010, nếu không từ chối cả yêu cầu. | `app/controllers/issues_controller.rb:284`, `app/controllers/issues_controller.rb:386` |
| BR-ISS-461 | Sao chép hàng loạt: `copy_issues` ở mọi project nguồn; khi lưu cần `add_issues` ở project đích (không chọn đích: ở mọi project nguồn). | `app/controllers/issues_controller.rb:280`, `app/controllers/issues_controller.rb:369` |
| BR-ISS-462 | Form chỉ đề xuất phần **giao**: tracker đích cho phép, status cho phép, assignee, version `open`, category, custom field sửa được và hỗ trợ sửa hàng loạt, và tập trường gán được của mọi issue. | `app/controllers/issues_controller.rb:301-355` |
| BR-ISS-463 | Chọn project, tracker hoặc status đích thì form tính lại các danh sách theo lựa chọn đó. Khi sao chép không hiện ô status. | `app/controllers/issues_controller.rb:302-330` |
| BR-ISS-464 | Cảnh báo những custom field đang có giá trị sẽ bị xóa do đổi project/tracker, kèm số issue bị ảnh hưởng. | `app/controllers/issues_controller.rb:332` |
| BR-ISS-465 | Ô để trống nghĩa là **không đổi**; `none` nghĩa là xóa trắng; custom field `__none__` là xóa trắng. | `app/controllers/application_controller.rb:457` |
| BR-ISS-466 | Mỗi issue được đọc lại từ DB và lưu **độc lập**, không có transaction chung. Issue lỗi không cản issue khác. Vì đọc lại, sửa hàng loạt không phát hiện xung đột khóa. | `app/controllers/issues_controller.rb:400` |
| BR-ISS-467 | Có issue lỗi: hiện lại form với các issue lỗi, số lượng `lỗi/tổng`, và lỗi gộp theo nội dung kèm danh sách id. Issue đã thành công không bị hoàn tác. | `app/controllers/issues_controller.rb:435`, `app/helpers/application_helper.rb:1957` |
| BR-ISS-468 | [QUIRK] Nếu không gán được status cho một issue (không có trong tập cho phép) thì issue đó vẫn tính là thành công (BR-ISS-046). | `app/controllers/issues_controller.rb:414` |
| BR-ISS-469 | Ghi chú nhập trong form được thêm vào mọi issue. Mỗi issue có một journal và thông báo riêng. | `app/controllers/issues_controller.rb:413` |
| BR-ISS-470 | Issue xử lý theo thứ tự cây (`root_id`, `lft`), nên cha trước con. | `app/controllers/issues_controller.rb:362`, `app/models/issue.rb:1530` |
| BR-ISS-471 | Sao chép hàng loạt có chọn chép subtask: issue đã chọn mà là hậu duệ của issue đã chọn khác thì bị loại, để không chép hai lần. | `app/controllers/issues_controller.rb:394` |
| BR-ISS-472 | Khi sao chép: tùy chọn file chỉ hiện nếu setting là `ask` và có issue có file; subtask nếu có issue có con; watcher nếu có `add_issue_watchers` và có watcher. | `app/controllers/issues_controller.rb:346` |
| BR-ISS-473 | "Lưu và theo dõi": một issue thì mở issue đó; nhiều issue cùng project thì mở danh sách của project. | `app/controllers/issues_controller.rb:426` |
| BR-ISS-474 | [QUIRK] "Lưu và theo dõi" với kết quả ở nhiều project không có nhánh chuyển hướng: dữ liệu vẫn được lưu nhưng phản hồi là 204 không nội dung, trình duyệt đứng yên (đã chạy thử). Bản viết lại nên về danh sách issue chung. | `app/controllers/issues_controller.rb:426-431` |

### 4.21. Xóa issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-480 | Mọi issue đã chọn phải thỏa BR-ISS-014. Quyền trên **hậu duệ** không được kiểm tra: hậu duệ bị xóa theo dù người dùng không thấy hoặc không có quyền xóa chúng. | `app/controllers/issues_controller.rb:445` |
| BR-ISS-481 | Hộp xác nhận nêu số hậu duệ sẽ bị xóa kèm. | `app/helpers/issues_helper.rb:424` |
| BR-ISS-482 | Tổng giờ của các issue và hậu duệ > 0 thì phải chọn cách xử lý (`todo`): `destroy` xóa time entry; `nullify` giữ time entry, gỡ khỏi issue; `reassign` chuyển sang issue khác. | `app/controllers/issues_controller.rb:447-478` |
| BR-ISS-483 | Chưa chọn `todo`: giao diện hiện form xác nhận; API coi như `destroy`, xóa cả time entry (đã chạy thử). | `app/controllers/issues_controller.rb:474` |
| BR-ISS-484 | `nullify` bị từ chối khi `setting.timelog_required_fields` có `issue_id`; form cũng không đề xuất lựa chọn này. | `app/controllers/issues_controller.rb:457` |
| BR-ISS-485 | `reassign`: issue đích phải thuộc **project chung** của các issue đang xóa (`error_issue_not_found_in_project`) và không nằm trong nhóm sắp bị xóa (`error_cannot_reassign_time_entries_to_an_issue_about_to_be_deleted`). Các issue thuộc nhiều project thì không có project chung nên không reassign được. | `app/controllers/issues_controller.rb:463` |
| BR-ISS-486 | Time entry có tổng giờ bằng 0 không kích hoạt câu hỏi và bị xóa theo issue. | `app/controllers/issues_controller.rb:452` |
| BR-ISS-487 | [QUIRK] Qua API, các lỗi ở 484, 485 trả về 406 không có nội dung lỗi; issue không bị xóa (đã chạy thử). | `app/controllers/issues_controller.rb:457-470` |
| BR-ISS-488 | `nullify` và `reassign` cập nhật thẳng dữ liệu: không validate, không kích hoạt webhook của time entry. | `app/controllers/issues_controller.rb:461`, `app/controllers/issues_controller.rb:472` |
| BR-ISS-489 | Xóa issue xóa toàn bộ hậu duệ, rồi khép lại khoảng `lft`/`rgt`. Issue đã bị xóa kèm trước đó thì bỏ qua, không lỗi. | `lib/redmine/nested_set/issue_nested_set.rb:134`, `app/controllers/issues_controller.rb:479` |
| BR-ISS-490 | Xóa con: cha được tính lại (mục 4.11) và nhận journal `child_id`. | `app/models/issue.rb:125`, `app/models/issue.rb:2117` |

### 4.22. Trang chi tiết issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-500 | Trường bị tracker tắt không hiện. `category` ẩn khi issue không có category và project không có category nào. `fixed_version` ẩn khi issue không có version và không có version nào chọn được. | `app/views/issues/show.html.erb` dòng 77-101 |
| BR-ISS-501 | "Thời gian đã dùng" chỉ hiện khi có `view_time_entries` và tổng giờ > 0. Tổng chỉ cộng time entry người dùng nhìn thấy. Hiện thêm tổng nếu khác giờ của riêng issue. | `app/controllers/issues_controller.rb:119`, `app/views/issues/show.html.erb` dòng 102 |
| BR-ISS-502 | Cạnh hạn chót hiện khoảng cách bằng chữ (còn/quá hạn bao lâu) khi issue chưa đóng. | `app/helpers/issues_helper.rb:288` |
| BR-ISS-503 | Phía trên tiêu đề hiện chuỗi tổ tiên mà người dùng nhìn thấy. | `app/helpers/issues_helper.rb:81` |
| BR-ISS-504 | Khối subtask hiện khi có con hoặc có `manage_subtasks`: bảng hậu duệ nhìn thấy được, thụt theo cấp, kèm số tổng (mở, đóng). Người có `manage_subtasks` có nút gỡ khỏi cha. | `app/helpers/issues_helper.rb:104`, `app/helpers/issues_helper.rb:156` |
| BR-ISS-505 | Khối quan hệ hiện khi có quan hệ nhìn thấy được hoặc có `manage_issue_relations`. Sắp theo thứ tự loại ở mục 2.6 rồi theo id. Khác 0 thì hiện `delay` theo ngày. | `app/helpers/issues_helper.rb:210`, `app/models/issue_relation.rb:200` |
| BR-ISS-506 | Cột của hai bảng trên theo `setting.related_issues_default_columns` (mặc định `status`, `assigned_to`, `start_date`, `due_date`, `done_ratio`), luôn bỏ `tracker` và `subject` vì đã có trong tiêu đề; dòng tiêu đề bảng theo `setting.display_related_issues_table_headers`. | `app/helpers/issues_helper.rb:94` |
| BR-ISS-507 | Tab lịch sử: `history` khi có journal nhìn thấy được; `notes` khi có ghi chú; `properties` khi có thay đổi; `time_entries` khi có `view_time_entries` và issue có giờ; `changesets` khi có changeset nhìn thấy được. Hai tab cuối tải khi bấm. | `app/helpers/issues_helper.rb:707` |
| BR-ISS-508 | Tab mặc định: tham số `tab`; không có thì theo preference `history_default_tab` (`last_tab_visited` đọc từ cookie); cuối cùng là `notes`. | `app/helpers/issues_helper.rb:764` |
| BR-ISS-509 | Liên kết trước/sau lấy từ bộ lọc danh sách gần nhất trong session. Chỉ xét 500 issue đầu; issue ở vị trí 501 trở đi không có liên kết. Vị trí `n / tổng` chỉ hiện khi kết quả ít hơn 500. Issue không nằm trong bộ lọc: không có liên kết. | `app/controllers/issues_controller.rb:531` |
| BR-ISS-510 | Sau khi lưu, thông tin trước/sau của lần xem trước được giữ, để issue vừa rời khỏi bộ lọc vẫn có liên kết. | `app/controllers/issues_controller.rb:532`, `app/controllers/issues_controller.rb:563` |
| BR-ISS-511 | Khối watcher ở thanh bên hiện khi có `add_issue_watchers`, hoặc issue có watcher và người dùng có `view_issue_watchers`. | `app/views/issues/show.html.erb` dòng 167 |
| BR-ISS-512 | Nút: Sửa (BR-ISS-012), Ghi giờ (BR-ISS-015), Theo dõi, Sao chép (`copy_issues` và có ít nhất một project đích), Xóa (BR-ISS-014). | `app/views/issues/_action_menu.html.erb` dòng 2-15 |
| BR-ISS-513 | Xuất PDF một issue cần `export_issues`. | `app/controllers/issues_controller.rb:103` |
| BR-ISS-514 | Nút thêm subtask điền sẵn `parent_issue_id`, và tracker của cha trừ khi tracker đó tắt trường `parent_issue_id`. | `app/helpers/issues_helper.rb:301` |

### 4.23. Trích dẫn, menu ngữ cảnh, autocomplete, xem trước

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-520 | Trích dẫn cần một trong `edit_issues`, `edit_own_issues`, `add_issue_notes`; nút chỉ hiện khi BR-ISS-011 thỏa. | `lib/redmine/preparation.rb:68-75`, `app/views/issues/show.html.erb` dòng 114 |
| BR-ISS-521 | Nội dung trích: dòng đầu `<tên> wrote:` (mô tả) hoặc `<tên> wrote in #note-<n>:` (ghi chú) theo **ngôn ngữ mặc định của hệ thống**, sau đó mỗi dòng bắt đầu bằng `> `, kết thúc bằng dòng trống. | `lib/redmine/quote_reply.rb:39`, `lib/redmine/quote_reply.rb:77` |
| BR-ISS-522 | Người dùng bôi đen một đoạn thì chỉ trích đoạn đó. Trích toàn bộ thì mỗi khối `<pre>...</pre>` được thay bằng `[...]`. | `lib/redmine/quote_reply.rb:78` |
| BR-ISS-523 | Ghi chú được trích phải nhìn thấy được, nếu không 404. Trích ghi chú riêng tư thì ô "riêng tư" được đánh dấu sẵn. | `app/controllers/journals_controller.rb:67`, `app/views/journals/new.js.erb` dòng 9 |
| BR-ISS-524 | Nội dung trích được nối vào sau ghi chú đang soạn, cách một dòng trống. | `app/views/journals/new.js.erb` dòng 4 |
| BR-ISS-525 | **Menu ngữ cảnh**: chỉ đề xuất phần giao của các issue đã chọn (status, tracker, version `open`, assignee, trường gán được). Thiếu quyền sửa ở một issue thì các mục hiện nhưng bị khóa. | `app/controllers/context_menus/issues_controller.rb:34-53` |
| BR-ISS-526 | Priority bị khóa khi có issue lấy priority từ con; `done_ratio` tương tự, và chỉ hiện ở chế độ `issue_field` với bước `setting.issue_done_ratio_interval` (mặc định 10). | `app/views/context_menus/issues.html.erb` dòng 54, 109-117 |
| BR-ISS-527 | Custom field trong menu: sửa được với mọi issue, không nhiều giá trị, hỗ trợ sửa hàng loạt và có danh sách giá trị. Field bắt buộc không có lựa chọn "không". | `app/controllers/context_menus/issues_controller.rb:78` |
| BR-ISS-528 | Category chỉ hiện khi mọi issue cùng một project. | `app/views/context_menus/issues.html.erb` dòng 94 |
| BR-ISS-529 | "Thêm subtask" chỉ khi chọn một issue, issue đang mở và có `manage_subtasks`. "Ghi giờ" chỉ khi chọn một issue. "Lọc" chỉ khi chọn nhiều. | `app/controllers/context_menus/issues_controller.rb:42`, `app/views/context_menus/issues.html.erb` dòng 154 |
| BR-ISS-530 | Mục Xóa chỉ có khi menu mở từ danh sách issue, Gantt hoặc calendar; không có ở bảng subtask/quan hệ trong trang issue. | `app/controllers/context_menus/issues_controller.rb:57-74` |
| BR-ISS-531 | **Autocomplete issue**: tối đa 10 issue nhìn thấy được, id giảm dần. Từ khóa là số hoặc `#số` thì thêm issue có đúng id đó lên đầu. Từ khóa khác tìm theo `subject`, không phân biệt hoa thường, tách từ. Không có từ khóa: 10 issue mới nhất. | `app/controllers/auto_completes_controller.rb:23` |
| BR-ISS-532 | Phạm vi autocomplete: `scope` = `all`/`system`, `tree`, `hierarchy`, `descendants`, rỗng = project hiện tại; không có project: mọi issue. `status = o` chỉ issue mở, giá trị khác chỉ issue đóng. `issue_id` loại chính issue đó. | `app/models/issue.rb:1628`, `app/controllers/auto_completes_controller.rb:29` |
| BR-ISS-533 | Ô chọn issue cha chỉ gợi ý issue cùng trạng thái mở/đóng với issue đang sửa, theo phạm vi `cross_project_subtasks`. | `app/views/issues/_attributes.html.erb` dòng 69 |
| BR-ISS-534 | **Xem trước**: dựng nội dung văn bản gửi lên theo ngữ cảnh project và file của issue. Issue không thấy được thì bỏ qua ngữ cảnh. Không lưu gì, không yêu cầu quyền riêng. | `app/controllers/previews_controller.rb:24` |

### 4.24. Quản trị ngày nghỉ (chỉ admin)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-540 | Mọi thao tác yêu cầu admin. | `app/controllers/non_working_dates_controller.rb:27` |
| BR-ISS-541 | `date` bắt buộc, duy nhất, hợp lệ; `name` tối đa 255 ký tự. | `app/models/non_working_date.rb:31` |
| BR-ISS-542 | Danh sách theo năm: tham số `year` 4 chữ số, mặc định năm hiện tại. Nút trước/sau chỉ hiện khi có dữ liệu ở năm nhỏ hơn/lớn hơn, và chuyển đúng 1 năm. | `app/controllers/non_working_dates_controller.rb:30` |
| BR-ISS-543 | Xuất CSV luôn gồm **mọi năm**, hai cột ngày và tên. Import: xem 06-queries-import-export.md. | `app/controllers/non_working_dates_controller.rb:42` |
| BR-ISS-544 | Xóa nhiều ngày cùng lúc được; id không tồn tại bị bỏ qua. | `app/controllers/non_working_dates_controller.rb:86` |
| BR-ISS-545 | Thêm, sửa, xóa ngày nghỉ **không** dời lại lịch các issue đang có; chỉ ảnh hưởng những lần tính sau. | `app/models/non_working_date.rb:27` |

### 4.25. Thông báo, watcher, webhook

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-ISS-560 | Tạo issue: gửi `issue_added` nếu `setting.notified_events` có `issue_added`. | `app/models/issue.rb:2152` |
| BR-ISS-561 | Journal mới (đã commit) gửi thông báo nếu thỏa ít nhất một: có `issue_updated`; có `issue_note_added` và có ghi chú; `issue_status_updated` và đổi status; `issue_assigned_to_updated` và đổi assignee (kể cả bỏ giao); `issue_priority_updated` và đổi priority; `issue_fixed_version_updated` và đổi version; `issue_attachment_added` và có thêm file. | `app/models/journal.rb:362` |
| BR-ISS-562 | Người được xét nhận: author, assignee, assignee trước (group thì mọi thành viên) nếu active và preference cho phép; người theo dõi mọi sự kiện của project; người bật nhận issue ưu tiên cao khi priority cao hơn mức mặc định. Tất cả phải thấy được issue. Watcher và người được nhắc tên cộng thêm. Chi tiết xem 10-notifications-mail-webhooks.md. | `app/models/issue.rb:1174`, `app/models/mailer.rb:105` |
| BR-ISS-563 | Journal riêng tư chỉ gửi cho người có `view_private_notes`. Người không thấy detail nào và journal không có ghi chú thì không nhận. | `app/models/journal.rb:191`, `app/models/mailer.rb:143` |
| BR-ISS-564 | Issue bị thay đổi gián tiếp cũng gửi thông báo nếu có journal: cha nhận `child_id`, issue bị dời lịch, bản trùng bị đóng, issue ở đầu kia của quan hệ. Thay đổi do tổng hợp lên cha thì không, vì không có journal. | `app/models/journal.rb:66` |
| BR-ISS-565 | Webhook `issue.created`, `issue.updated`, `issue.deleted` kích hoạt sau commit. Xóa file riêng lẻ cũng kích hoạt `issue.updated`. | `lib/redmine/acts/webhookable.rb:28`, `app/models/issue.rb:2024` |

---

## 5. Thuật toán

### 5.1. Điều kiện nhìn thấy issue

```text
function issueVisibleCondition(user, projectOptions):
  # projectAllowed: khung quyền theo project ở 01-authorization.md. Khung này gọi
  # hàm perRole cho từng vai trò có view_issues và nối kết quả bằng OR
  return projectAllowed(user, "view_issues", projectOptions, perRole)

function perRole(role, user):
  if user đã đăng nhập:
    groupIds = [user.id] + id các group của user
    switch role.issues_visibility:
      "all":     c = TRUE
      "default": c = issue.is_private = false
                     OR issue.author_id = user.id
                     OR issue.assigned_to_id IN groupIds
      "own":     c = issue.author_id = user.id
                     OR issue.assigned_to_id IN groupIds
      khác:      c = FALSE
  else:
    c = issue.is_private = false

  if role giới hạn view_issues theo tracker:
    ids = tracker cho phép của role với view_issues
    if ids rỗng: return FALSE
    c = c AND issue.tracker_id IN ids
  return c
```

### 5.2. Áp dữ liệu người dùng gửi lên issue

```text
function applyUserInput(issue, attrs, user):
  # safe(name): tính lại tại thời điểm gọi, theo project/tracker/status hiện có của issue
  if attrs có project_id and safe("project_id"):
    pid = id số, hoặc tra theo identifier nếu có ký tự không phải số
    if pid thuộc allowedTargetProjects(user): issue.setProject(pid)     # BR-ISS-082
    if project đã đổi and attrs.category_id == category cũ: xóa attrs.category_id

  rejected = null
  if attrs có tracker_id and safe("tracker_id"):
    if tracker_id thuộc allowedTargetTrackers(user): issue.setTracker(tracker_id)   # BR-ISS-080
    else if tracker_id không rỗng and khác tracker hiện tại: rejected = tracker_id
    else: xóa lỗi tracker đã nhớ
  if issue.project != null and issue.tracker == null:
    ts = allowedTargetTrackers(user)
    if attrs.parent_issue_id không rỗng:
      issue.tracker = tracker đầu tiên trong ts có bật parent_issue_id
    if issue.tracker == null: issue.tracker = ts.first
  if rejected != null: nhớ rejected để validate báo lỗi                 # BR-ISS-121

  allowed = newStatusesAllowedTo(issue, user)
  if attrs có status_id and safe("status_id") and status_id thuộc allowed:
    issue.status = status_id                                             # ngược lại: bỏ qua
  if issue mới and issue.status không thuộc allowed:
    issue.status = allowed.first hoặc default_status

  if attrs có khóa is_private: ghi nhớ là đã chỉ định
  if issue mới and tracker.private_by_default and chưa chỉ định and safe("is_private"):
    attrs.is_private = true

  if attrs có assigned_to_id: lấy ra; if safe("assigned_to_id"): issue.assigned_to_id = giá trị

  bỏ khỏi attrs mọi khóa không safe
  if attrs.parent_issue_id không rỗng:
    if sai dạng /^#?\d+$/ or (khác cha hiện tại and user không thấy issue đó):
      nhớ là cha không hợp lệ; xóa khỏi attrs                            # BR-ISS-123
  lọc custom_field_values, custom_fields chỉ còn field user sửa được
  gán các thuộc tính còn lại
```

### 5.3. Tập status được phép chuyển tới

```text
function newStatusesAllowedTo(issue, user):
  if issue mới:
    initial = null                                  # tra bằng old_status_id = 0
  else if tracker đang bị đổi:
    if tracker cũ có default_status == status cũ:       initial = default_status của tracker mới
    else if tracker mới có dùng status cũ:              initial = status cũ
    else:                                               initial = default_status của tracker mới
  else:
    initial = status đang lưu trong DB

  oldAssignee = assigned_to_id trước khi sửa
  isAssignee = oldAssignee != null and (oldAssignee == user.id or user thuộc group oldAssignee)
  isAuthor   = issue.author == user
  roles = rolesForWorkflow(user, project)

  rows = WorkflowTransition với old_status_id = (initial.id hoặc 0),
         tracker_id = tracker hiện tại, role_id thuộc roles
  if isAuthor and isAssignee:   giữ mọi rows
  else if isAuthor:             giữ row có author = true  OR assignee = false
  else if isAssignee:           giữ row có assignee = true OR author = false
  else:                         giữ row có author = false AND assignee = false
  statuses = các new_status của rows
  # không có role nào hoặc không có tracker: statuses rỗng

  if statuses không rỗng: thêm initial (nếu khác null)
  if issue mới and statuses rỗng: thêm default_status của tracker

  bỏ trùng, sắp theo position
  if issue còn hậu duệ mở or bị issue mở chặn: bỏ mọi status is_closed
  if issue có tổ tiên đã đóng:                 chỉ giữ status is_closed
  return statuses

function rolesForWorkflow(user, project):
  base = user.admin ? mọi vai trò : vai trò của user trong project
  return base lọc theo (có add_issues hoặc có edit_issues)
```

Ghi chú về cờ: với người chỉ là author, điều kiện `author = true OR assignee = false` nhận các bản ghi (false, false), (true, false), (true, true) và loại (false, true). Kết quả chạy thử với 4 transition mang 4 tổ hợp cờ:

| Người dùng | (false,false) | (author) | (assignee) | (author và assignee) |
|---|---|---|---|---|
| Không là ai | có | không | không | không |
| Author | có | có | không | có |
| Assignee | có | không | có | có |
| Cả hai | có | có | có | có |

### 5.4. Quyền trường theo workflow

```text
function workflowRuleByAttribute(issue, user):
  roles = rolesForWorkflow(user, issue.project)
  if roles rỗng: return {}
  perms = WorkflowPermission với tracker = issue.tracker, old_status = issue.status, role thuộc roles
  if perms rỗng: return {}                          # BR-ISS-184

  rules = {}                                        # field -> { role_id -> rule }
  for p in perms: rules[p.field_name][p.role_id] = p.rule

  for cf in IssueCustomField có visible = false:    # field chỉ hiện với một số vai trò
    # chỉ xét field đang gắn với ít nhất một vai trò
    for role in roles:
      if cf không hiển thị cho role: rules[cf.id][role.id] = "readonly"     # ghi đè

  result = {}
  for field, byRole in rules:
    if số phần tử của byRole < số phần tử của roles: bỏ qua      # có vai trò tự do
    if mọi giá trị trong byRole giống nhau: result[field] = giá trị đó
    else: result[field] = "required"
  return result
```

| Vai trò A | Vai trò B | Kết quả |
|---|---|---|
| `readonly` | `readonly` | `readonly` |
| `required` | `required` | `required` |
| `readonly` | `required` | `required` |
| `readonly` | không có | tự do |
| `required` | không có | tự do |
| không hiển thị (custom field) | `required` | `required` |

### 5.5. Tính lại issue cha

```text
function recalculateAttributesFor(parentId, currentUser):
  p = đọc lại issue từ DB; if không có: return

  if p có con and setting.parent_issue_priority == "derived":
    pos = max(position của priority) trong các con trực tiếp ĐANG MỞ
    if pos != null:                      p.priority = priority có position đó
    else if có priority mặc định:        p.priority = priority mặc định
    # ngược lại giữ nguyên

  if p có con and setting.parent_issue_dates == "derived":
    p.start_date = min(start_date của con trực tiếp)      # bỏ qua null; tất cả null thì null
    p.due_date   = max(due_date của con trực tiếp)
    if cả hai khác null and p.due_date < p.start_date: hoán đổi

  if p có con and setting.parent_issue_done_ratio == "derived":
    if not (setting.issue_done_ratio == "issue_status" and p.status.default_done_ratio != null):
      children = con trực tiếp (cả mở và đóng)
      withEst = con có totalEstimatedHours(currentUser) > 0
      average = withEst rỗng ? 1 : tổng(totalEstimatedHours của withEst) / số lượng(withEst)
      done = 0
      for c in children:
        w = totalEstimatedHours(c) > 0 ? totalEstimatedHours(c) : average
        r = c đã đóng ? 100 : c.done_ratio            # done_ratio hiệu lực, BR-ISS-251
        done += w * r
      p.done_ratio = floor(done / (average * số lượng(children)))     # số hữu tỉ chính xác

  lưu p, bỏ qua validation, không journal    # việc lưu này lại tính tiếp cha của p
```

Ví dụ đã chạy thử:

| Các con (done_ratio, giờ ước lượng) | Kết quả ở cha |
|---|---|
| (33, -), (33, -), (34, -) | 33 |
| (0, 10), (100, -) | 50 |
| (0, 0), (100, 4) | 50, vì 0 giờ được coi như không có ước lượng |
| (đã đóng, 10%), (0, -) | 50, vì con đã đóng tính 100 |
| (20, 0.7), (50, 3), (90, -) | 59 |

### 5.6. Ngày làm việc, ngày sớm nhất, dời lịch

```text
function addWorkingDays(d, n):
  if n <= 0: return d
  repeat: d = d + 1 ngày; if d là ngày làm việc: n = n - 1; until n == 0
  return d

function workingDays(a, b):                       # khoảng (a, b]
  return b <= a ? 0 : số ngày làm việc x với a < x <= b

function successorSoonestStart(relation):
  a = relation.issue_from
  if relation.type != "precedes" or relation.delay == null: return null
  base = a.due_date nếu có, ngược lại a.start_date
  return base == null ? null : addWorkingDays(base, 1 + relation.delay)

function soonestStart(issue):
  dates = [successorSoonestStart(r) với mọi r có issue_to = issue]
  p = cha đang được gán, nếu không có thì cha hiện tại
  if p != null and setting.parent_issue_dates == "derived": dates.add(soonestStart(p))
  return max(dates khác null), hoặc null

function rescheduleOn(issue, date):               # chỉ tính, không lưu
  wd = (issue có đủ hai ngày) ? workingDays(nextWorkingDate(issue.start_date), issue.due_date) : 0
  issue.start_date = nextWorkingDate(date)
  issue.due_date   = addWorkingDays(issue.start_date, wd)

function rescheduleOnAndSave(issue, date, journal):
  if date == null: return
  if issue là lá or setting.parent_issue_dates != "derived":
    if issue.start_date == date: return
    if issue.start_date != null and issue.start_date > date:
      date = max(soonestStart(issue) đọc lại từ DB, date)      # không kéo sớm quá các ràng buộc khác
    if journal != null: mở journal cho issue với journal.user
    rescheduleOn(issue, date)
    lưu issue có validation; lỗi thì bỏ qua
    nếu xung đột khóa: đọc lại issue, rescheduleOn(issue, date), lưu lại một lần
  else:
    for leaf in các lá của issue:
      if leaf.start_date == null
         or leaf.start_date == issue.start_date
         or leaf.start_date < date:
        rescheduleOnAndSave(leaf, date, null)
```

Ví dụ đã chạy thử, tuần làm việc thứ Hai tới thứ Sáu, 05/01/2026 là thứ Hai:

| Issue trước | `delay` | Issue sau, trước khi nối | Issue sau, sau khi nối |
|---|---|---|---|
| 05/01 - 08/01 | 0 | không có ngày | 09/01 - 09/01 |
| 05/01 - 09/01 | 0 | chỉ có `start_date` 01/01 | 12/01 - 12/01 |
| 05/01 - 08/01 | 2 | 01/01 - 05/01 (2 ngày làm việc) | 13/01 - 15/01 |
| 05/01 - 08/01 | -3 | 01/01 - 05/01 | 08/01 - 12/01 |
| 05/01 - 08/01 | 0 | 02/02 - 06/02 | 09/01 - 15/01 (kéo sớm lên) |

### 5.7. Kiểm tra vòng phụ thuộc

```text
function wouldReschedule(self, other):
  # true nếu đổi ngày của self có thể làm đổi ngày của other
  visited = [self]; frontier = [self]
  while frontier không rỗng:
    next = {}
    for i in frontier:
      next += issue_to của mọi quan hệ precedes xuất phát từ i
      next += mọi lá trong cây con của i
      for a in tổ tiên của i:
        next += issue_to của mọi quan hệ precedes xuất phát từ a
    next = next - visited
    if other thuộc next: return true
    frontier = next; visited += next
  return false

function blocks(self, other):
  # duyệt theo chiều rộng như trên, chỉ theo quan hệ "blocks" xuất phát từ i

function circularDependency(from, to, type):        # trước khi đảo chiều
  switch type:
    "follows":  return wouldReschedule(from, to)
    "precedes": return wouldReschedule(to, from)
    "blocked":  return blocks(from, to)
    "blocks":   return blocks(to, from)
    "relates":  return tồn tại quan hệ bất kỳ loại có issue_from = to và issue_to = from
    khác:       return false
```

### 5.8. Tạo journal

```text
function initJournal(issue, user, notes):
  if issue đã có journal đang mở: return journal đó          # chỉ một journal cho mỗi lần thao tác
  j = Journal(issue, user, notes)
  if issue chưa lưu: j.notify = false
  else: j.before = ảnh chụp mọi thuộc tính ghi journal và mọi custom field của issue
  return j

function createJournal(issue):                      # chạy sau khi lưu issue, trong cùng transaction
  j = journal đang mở; if j == null: return
  for name in hợp(tên thuộc tính ghi journal hiện tại, tên trong j.before):
    if before[name] != after[name] and not (cả hai rỗng):
      j.details.add("attr", name, before[name], after[name])
  for cf in hợp(custom field trước, custom field hiện tại):
    b, a = giá trị trước, giá trị sau (không còn áp dụng thì null)
    if b == a or cả hai rỗng: bỏ qua
    if một bên là mảng:
      for v in b - a, v không rỗng: j.details.add("cf", cf.id, v, null)
      for v in a - b, v không rỗng: j.details.add("cf", cf.id, null, v)
    else: j.details.add("cf", cf.id, b, a)
  chụp lại j.before                                  # lưu lần hai không ghi trùng

  if j chưa lưu and j.notes rỗng and j.details rỗng: return      # không lưu journal rỗng

  if j mới and j.private_notes:
    if j.notes rỗng: j.private_notes = false
    else if j.details không rỗng:
      j2 = Journal(issue, j.user, notes = null, private_notes = false, details = j.details)
      lưu j2                                          # công khai, id nhỏ hơn, thông báo riêng
      j.details = []; j.created_on = j2.created_on
  thêm watcher tự động                                # BR-ISS-392
  lưu j
  sau commit: gửi thông báo nếu thỏa BR-ISS-561
```

### 5.9. Thứ tự xử lý khi lưu issue

Chỉ liệt kê những bước mà thứ tự làm thay đổi kết quả.

```text
transaction:
  1. (tạo) gán assignee mặc định; ép giá trị mặc định cho custom field không sửa được
  2. xóa giá trị core field bị tắt; điền priority, done_ratio nếu rỗng
  3. validate; lỗi thì dừng, không lưu gì
  4. chốt parent_id
  5. nếu đang đóng: đóng các issue trùng                       # trước khi issue này được lưu
  6. done_ratio theo status (chế độ issue_status)
  7. updated_on = bây giờ nếu có thay đổi hoặc journal không rỗng; đang đóng thì closed_on = updated_on
  8. cập nhật nested set; ghi bản ghi issue (kiểm tra lock_version)
  9. lưu custom field
 10. (sửa, đổi project) chuyển time entry, xóa quan hệ, chuyển con
 11. dời lịch các issue sau nếu ngày thay đổi
 12. (đổi cha) xóa quan hệ không hợp lệ, tính lại cha cũ
 13. tính lại cha hiện tại
 14. xóa file được chọn
 15. lưu journal
 16. (sao chép) tạo quan hệ copied_to, chép subtask
sau commit:
 17. (tạo) thêm watcher tự động, rồi gửi issue_added
 18. ghi journal child_id cho cha cũ/cha mới
```

---

## 6. Luồng xử lý

### 6.1. Tạo issue

```mermaid
flowchart TD
    A["Yêu cầu tạo issue"] --> B{"Có add_issues trong project (hoặc ở project bất kỳ)?"}
    B -- Không --> B1["403 hoặc yêu cầu đăng nhập"]
    B -- Có --> C{"Có copy_from?"}
    C -- Có --> C1["Kiểm tra thấy issue gốc và quyền copy_issues, chép dữ liệu (6.7)"]
    C -- Không --> D["Đặt author, start_date, due_date mặc định"]
    C1 --> D
    D --> E["Áp dữ liệu gửi lên (5.2)"]
    E --> F{"Có project?"}
    F -- Không --> K
    F -- Có --> G{"Xác định được tracker và status?"}
    G -- Không --> G1["403 hoặc trang lỗi (BR-ISS-062)"]
    G -- Có --> H["Nhận file đính kèm"]
    H --> I["Gán assignee mặc định, xóa trường bị tắt"]
    I --> K{"Validate đạt?"}
    K -- Không --> K1["Hiện lại form kèm lỗi, API 422; file đã tải được giữ"]
    K -- Có --> L["Lưu issue, đặt vào cây, tính lại cha"]
    L --> M["Dời lịch issue sau, chép subtask nếu là bản sao"]
    M --> N["Commit"]
    N --> O["Thêm watcher tự động"]
    O --> P["Gửi issue_added, webhook, ghi journal child_id cho cha"]
    P --> Q["Chuyển tới issue, form mới, hoặc back_url; API 201"]
```

### 6.2. Cập nhật issue: cổng quyền, workflow, xung đột

```mermaid
flowchart TD
    A["Yêu cầu sửa issue"] --> B{"Issue tồn tại và nhìn thấy được?"}
    B -- Không --> B1["404 hoặc 403"]
    B -- Có --> C{"Có edit_issues, edit_own_issues hoặc add_issue_notes?"}
    C -- Không --> C1["403"]
    C -- Có --> D["Mở journal với người hiện tại"]
    D --> E{"conflict_resolution?"}
    E -- cancel --> E1["Quay lại trang issue, không lưu"]
    E -- overwrite --> E2["Bỏ lock_version khỏi dữ liệu"]
    E -- add_notes --> E3["Chỉ giữ notes, private_notes"]
    E -- "không có" --> F
    E2 --> F
    E3 --> F["Lọc theo quyền, tracker, readonly của workflow; status phải thuộc tập cho phép"]
    F --> G["Nhận file, chuẩn bị time entry"]
    G --> H{"Validate issue và time entry đạt?"}
    H -- Không --> H1["Hủy tất cả, hiện lại form, API 422"]
    H -- Có --> I{"lock_version khớp DB?"}
    I -- Không --> I1["Hủy tất cả, hiện màn hình xung đột cùng các journal mới"]
    I1 --> I2["Người dùng chọn cách xử lý rồi gửi lại"]
    I2 --> A
    I -- Có --> J["Lưu issue và các tác động (5.9)"]
    J --> K{"Journal rỗng?"}
    K -- Có --> K1["Không lưu journal, không thông báo"]
    K -- Không --> L["Lưu journal, gửi thông báo"]
    K1 --> M["Chuyển hướng, API 204"]
    L --> M
```

### 6.3. Trình tự khi hai người sửa cùng lúc

```mermaid
sequenceDiagram
    participant A as Người A
    participant S as Hệ thống
    participant B as Người B
    A->>S: Mở form (lock_version = 5, last_journal_id = 40)
    B->>S: Mở form (lock_version = 5)
    B->>S: Lưu
    S-->>B: Thành công, lock_version = 6, journal 41
    A->>S: Lưu với lock_version = 5
    S-->>A: Xung đột, hiện journal 41 và 3 lựa chọn
    alt overwrite
        A->>S: Gửi lại, bỏ kiểm tra phiên bản
        S-->>A: Lưu mọi thay đổi của A lên bản mới
    else add_notes
        A->>S: Gửi lại
        S-->>A: Chỉ thêm ghi chú của A
    else cancel
        A->>S: Gửi lại
        S-->>A: Quay về trang issue
    end
```

### 6.4. Tính tập status được phép

```mermaid
flowchart TD
    A["Issue, người dùng"] --> B{"Issue mới?"}
    B -- Có --> C["Xuất phát từ status 0"]
    B -- Không --> D{"Tracker đang bị đổi?"}
    D -- Không --> E["Xuất phát từ status trong DB"]
    D -- Có --> F{"Status cũ là default của tracker cũ, hoặc tracker mới không dùng?"}
    F -- Có --> G["Xuất phát từ default của tracker mới"]
    F -- Không --> E
    C --> H["Lấy transition của các vai trò có add_issues hoặc edit_issues; admin: mọi vai trò"]
    E --> H
    G --> H
    H --> I["Lọc theo cờ author, assignee"]
    I --> J{"Có transition?"}
    J -- Có --> K["Thêm status xuất phát"]
    J -- Không --> L{"Issue mới?"}
    L -- Có --> M["Chỉ gồm default_status"]
    L -- Không --> N["Tập rỗng: không đổi được status"]
    K --> O{"Có hậu duệ mở hoặc bị issue mở chặn?"}
    M --> O
    O -- Có --> P["Bỏ các status đóng"]
    O -- Không --> Q{"Có tổ tiên đã đóng?"}
    P --> Q
    Q -- Có --> R["Bỏ các status mở"]
    Q -- Không --> S["Trả về, sắp theo position"]
    R --> S
```

### 6.5. Tổng hợp lên issue cha

```mermaid
flowchart TD
    A["Con được lưu, xóa, hoặc đổi cha"] --> B{"Có cha (mới hoặc cũ)?"}
    B -- Không --> Z["Kết thúc"]
    B -- Có --> C{"Cha còn con?"}
    C -- Không --> C1["Giữ nguyên giá trị; trường sửa được trở lại"]
    C -- Có --> D{"parent_issue_priority = derived?"}
    D -- Có --> D1["Priority = cao nhất trong con đang mở; hết con mở thì về mặc định"]
    D -- Không --> E
    D1 --> E{"parent_issue_dates = derived?"}
    E -- Có --> E1["start_date = min, due_date = max của các con"]
    E -- Không --> F
    E1 --> F{"parent_issue_done_ratio = derived?"}
    F -- Không --> H
    F -- Có --> G{"Chế độ issue_status và status của cha có default_done_ratio?"}
    G -- Có --> H
    G -- Không --> G1["done_ratio = trung bình có trọng số, làm tròn xuống"]
    G1 --> H["Lưu cha, bỏ qua validation, không journal"]
    H --> I["Cha có ngày mới: dời lịch các issue sau của cha"]
    I --> B2["Lặp lại với cha của cha"]
    B2 --> B
```

### 6.6. Dời lịch qua quan hệ precedes

```mermaid
flowchart TD
    A["Ngày của issue X đổi, hoặc quan hệ precedes được tạo"] --> B["Với mỗi issue Y đứng sau X"]
    B --> C{"X có due_date hoặc start_date?"}
    C -- Không --> C1["Không làm gì"]
    C -- Có --> D["D = ngày làm việc thứ (1 + delay) sau due_date của X"]
    D --> E{"Y có con và ngày derived?"}
    E -- Có --> E1["Chọn các lá của Y: không có start_date, trùng start_date của Y, hoặc sớm hơn D"]
    E1 --> E2["Dời từng lá, không ghi journal"]
    E2 --> E3["Ngày của Y được tính lại từ các con"]
    E -- Không --> F{"start_date của Y = D?"}
    F -- Có --> C1
    F -- Không --> G{"start_date của Y muộn hơn D?"}
    G -- Có --> G1["D = muộn nhất trong mọi ràng buộc của Y và của cha Y"]
    G -- Không --> H
    G1 --> H["start_date = D, due_date giữ nguyên số ngày làm việc"]
    H --> I{"Lưu Y hợp lệ?"}
    I -- Không --> I1["Bỏ qua im lặng"]
    I -- Có --> J["Ghi journal cho Y nếu thao tác gốc có journal"]
    J --> K["Tiếp tục với các issue đứng sau Y"]
```

### 6.7. Đóng và mở lại

```mermaid
flowchart TD
    A["Status thay đổi khi lưu"] --> B{"Mở sang đóng?"}
    B -- Có --> C{"close_duplicate_issues bật?"}
    C -- Có --> D["Mỗi issue đang mở mà duplicates issue này: đóng với cùng status, người, ghi chú"]
    D --> D1["Lặp lại với bản trùng của bản trùng"]
    D1 --> E
    C -- Không --> E["closed_on = updated_on"]
    E --> F["Cha tính issue này là 100%; priority của cha tính lại"]
    F --> G["Issue bị chặn bởi issue này có thể đóng được"]
    B -- Không --> H{"Đóng sang mở?"}
    H -- Không --> I["Không có tác động đặc biệt"]
    H -- Có --> J{"Version đích đã closed?"}
    J -- Có --> J1["Lỗi error_can_not_reopen_issue_on_closed_version"]
    J -- Không --> K["Giữ nguyên closed_on; cha dùng lại done_ratio thật"]
```

### 6.8. Sao chép issue

```mermaid
flowchart TD
    A["Sao chép issue X"] --> B{"Thấy X?"}
    B -- Không --> B1["404"]
    B -- Có --> C{"copy_issues ở project nguồn, add_issues ở project đích?"}
    C -- Không --> C1["403"]
    C -- Có --> D["Chép thuộc tính, custom field; status mặc định, done_ratio 0, author = người thực hiện"]
    D --> E["Chép file và watcher theo setting, quyền và lựa chọn"]
    E --> F["Áp thay đổi người dùng nhập; đổi project thì điều chỉnh theo BR-ISS-082, 083"]
    F --> G{"Lưu được bản sao?"}
    G -- Không --> G1["Hiện lỗi"]
    G -- Có --> H{"Chọn liên kết, và cùng project hoặc cho phép quan hệ khác project?"}
    H -- Có --> H1["Tạo quan hệ copied_to, ghi journal hai bên"]
    H -- Không --> I
    H1 --> I{"Chọn chép subtask và X có con?"}
    I -- Không --> Z["Xong"]
    I -- Có --> J["Duyệt hậu duệ theo thứ tự cây"]
    J --> K{"Thấy được và cha đã được chép?"}
    K -- Không --> K1["Bỏ qua cả nhánh"]
    K -- Có --> L["Chép; bỏ version không open, assignee không active"]
    L --> M{"Lưu được?"}
    M -- Không --> K1
    M -- Có --> N["Ghi nhớ cặp cũ, mới; sang hậu duệ kế tiếp"]
    K1 --> N
    N --> Z
```

### 6.9. Chuyển project

```mermaid
flowchart TD
    A["Đổi project_id"] --> B{"Project đích có add_issues và có tracker?"}
    B -- Không --> B1["Bỏ qua thay đổi project"]
    B -- Có --> C["Điều chỉnh tracker, category, version, cha, custom field"]
    C --> D{"Validate đạt?"}
    D -- Không --> D1["Báo lỗi"]
    D -- Có --> E["Lưu issue"]
    E --> F["Chuyển time entry và ánh xạ activity"]
    F --> G{"cross_project_issue_relations bật?"}
    G -- Không --> G1["Xóa mọi quan hệ của issue"]
    G -- Có --> H
    G1 --> H["Với mỗi con cùng project cũ: chuyển, giữ tracker"]
    H --> I{"Con lưu được?"}
    I -- Không --> I1["Hủy toàn bộ, lỗi error_move_of_child_not_possible"]
    I -- Có --> J["Lặp lại với con của con; hết thì commit"]
```

### 6.10. Xóa issue có time entry

```mermaid
flowchart TD
    A["Yêu cầu xóa các issue"] --> B{"Mọi issue nhìn thấy và có delete_issues?"}
    B -- Không --> B1["403"]
    B -- Có --> C["Tính tổng giờ của các issue và mọi hậu duệ"]
    C --> D{"Tổng giờ > 0?"}
    D -- Không --> X
    D -- Có --> E{"todo?"}
    E -- "không có, từ web" --> E1["Hiện form chọn cách xử lý"]
    E1 --> A
    E -- "không có, từ API" --> X
    E -- destroy --> X
    E -- nullify --> F{"issue_id bắt buộc cho time entry?"}
    F -- Có --> F1["Báo lỗi, không xóa"]
    F -- Không --> F2["Gỡ issue khỏi time entry"]
    F2 --> X
    E -- reassign --> G{"Issue đích thuộc project chung và không nằm trong nhóm bị xóa?"}
    G -- Không --> F1
    G -- Có --> G1["Chuyển time entry sang issue đích"]
    G1 --> X["Xóa từng issue cùng hậu duệ"]
    X --> Y["Tính lại cha, ghi journal child_id cho cha, webhook"]
```

### 6.11. Sửa hàng loạt

```mermaid
flowchart TD
    A["Gửi form với ids và thay đổi"] --> B{"Mọi issue nhìn thấy được?"}
    B -- Không --> B1["403"]
    B -- Có --> C{"Đang sao chép?"}
    C -- Có --> C1{"copy_issues ở nguồn, add_issues ở đích?"}
    C -- Không --> C2{"Sửa được thuộc tính của mọi issue?"}
    C1 -- Không --> B1
    C2 -- Không --> B1
    C1 -- Có --> D
    C2 -- Có --> D["Bỏ ô trống, đổi none thành rỗng"]
    D --> E["Lấy issue kế tiếp, đọc lại từ DB, tạo bản sao nếu cần"]
    E --> F["Mở journal với ghi chú, áp thay đổi theo quyền của từng issue"]
    F --> G{"Lưu được?"}
    G -- Có --> G1["Thêm vào danh sách thành công"]
    G -- Không --> G2["Thêm vào danh sách lỗi"]
    G1 --> H{"Còn issue?"}
    G2 --> H
    H -- Có --> E
    H -- Không --> I{"Có lỗi?"}
    I -- Không --> J["Thông báo thành công, chuyển hướng"]
    I -- Có --> K["Hiện lại form với các issue lỗi; issue đã lưu giữ nguyên"]
```

### 6.12. Tạo journal

```mermaid
flowchart TD
    A["Issue vừa được lưu"] --> B{"Có journal đang mở?"}
    B -- Không --> Z["Không ghi lịch sử"]
    B -- Có --> C["So sánh trước và sau, tạo detail"]
    C --> D{"Có ghi chú hoặc detail?"}
    D -- Không --> Z
    D -- Có --> E{"Đánh dấu riêng tư?"}
    E -- Không --> J
    E -- Có --> F{"Có ghi chú?"}
    F -- Không --> F1["Bỏ cờ riêng tư"]
    F1 --> J
    F -- Có --> G{"Có detail?"}
    G -- Không --> J
    G -- Có --> H["Lưu journal công khai chứa detail"]
    H --> I["Journal riêng tư chỉ còn ghi chú, cùng created_on"]
    I --> J["Lưu journal, thêm watcher tự động"]
    J --> K{"Khớp notified_events?"}
    K -- Có --> L["Gửi thông báo sau commit"]
    K -- Không --> M["Kết thúc"]
```

### 6.13. Hiển thị journal cho người xem

```mermaid
flowchart TD
    A["Mọi journal theo created_on, id"] --> B["Gán số thứ tự 1..n"]
    B --> C{"Ghi chú riêng tư?"}
    C -- Có --> D{"Người xem có view_private_notes hoặc là người viết?"}
    D -- Không --> X["Ẩn"]
    D -- Có --> E
    C -- Không --> E["Lọc detail: custom field và quan hệ phải nhìn thấy được"]
    E --> F{"Còn ghi chú hoặc detail?"}
    F -- Không --> X
    F -- Có --> G["Hiện với số thứ tự đã gán"]
```

---

## 7. Tác động phụ và xóa dây chuyền

| Sự kiện | Tác động |
|---|---|
| Xóa issue | Xóa: hậu duệ, journal và detail, time entry (trừ khi đã gỡ/chuyển), quan hệ cả hai chiều, attachment, giá trị custom field, watcher, reaction, liên kết với changeset (không xóa changeset). Issue ở đầu kia của quan hệ **không** có journal về việc này. Nguồn: `app/models/issue.rb:41-50`, `lib/redmine/reaction.rb:39` |
| Xóa issue có cha | Cha tính lại và nhận journal `child_id` |
| Đổi `start_date`/`due_date` | Dời lịch issue sau; tính lại cha |
| Đổi status | `closed_on`, đóng bản trùng, tính lại cha, thông báo |
| Đổi project | Time entry, quan hệ, con (mục 4.19) |
| Đổi cha | Nested set, xóa quan hệ không hợp lệ, tính lại hai cha, journal hai cha |
| Đóng/đổi chia sẻ version, chuyển project trong cây | Issue ở version không còn được chia sẻ bị gỡ version, có journal của người thao tác. Rule thuộc 03-projects.md. Nguồn: `app/models/issue.rb:1562-1577`, `app/models/issue.rb:1981` |
| Xóa version, category | Theo 03-projects.md |
| Xóa status | Xóa quy tắc workflow liên quan; bị chặn nếu đang dùng |
| Xóa tracker | Xóa quy tắc workflow; bị chặn nếu có issue |
| Đổi `is_closed` của status từ sai sang đúng | Điền `closed_on` cho issue đang thiếu |
| Đổi `default_done_ratio` của status | Giá trị đọc ra đổi ngay (BR-ISS-251), cột chỉ đổi khi lưu issue hoặc chạy "cập nhật % theo status". Báo cáo/bộ lọc đọc cột có thể lệch cho tới khi chạy |

Những nơi khác cũng thay đổi issue và kích hoạt cùng bộ callback: email đến (10), commit (11), import (06), sao chép project (03), xóa attachment riêng lẻ (09).

---

## 8. Setting và permission liên quan

### 8.1. Setting

| Setting | Mặc định | Tác dụng |
|---|---|---|
| `cross_project_issue_relations` | `0` | Cho quan hệ giữa hai project (331, 435, 452) |
| `cross_project_subtasks` | `tree` | Phạm vi issue cha (271) |
| `parent_issue_dates` | `derived` | Ngày của cha lấy từ con (256) |
| `parent_issue_priority` | `derived` | Priority của cha lấy từ con (255) |
| `parent_issue_done_ratio` | `derived` | % của cha lấy từ con (257) |
| `issue_done_ratio` | `issue_field` | Nguồn của `done_ratio` (250, 251) |
| `issue_done_ratio_interval` | `10` | Bước trong ô chọn % |
| `close_duplicate_issues` | `1` | Đóng bản trùng (352) |
| `link_copied_issue` | `ask` | Tạo quan hệ khi sao chép (435) |
| `copy_attachments_on_issue_copy` | `ask` | Chép file (434) |
| `issue_group_assignment` | `0` | Cho giao issue cho group (150) |
| `assignee_dropdown_display_format` | `users_then_groups` | Nhóm trong ô chọn assignee (152) |
| `default_issue_start_date_to_creation_date` | `0` | `start_date` mặc định (63) |
| `default_issue_due_date_offset` | rỗng | `due_date` mặc định (64) |
| `non_working_week_days` | `6, 7` | Ngày nghỉ hằng tuần (290) |
| `timelog_accept_closed_issues` | `1` | Ghi giờ lên issue đã đóng (15) |
| `timelog_required_fields` | rỗng | Có `issue_id` thì cấm `nullify` (484) |
| `notified_events` | `issue_added`, `issue_updated` | Sự kiện gửi thông báo (560, 561) |
| `related_issues_default_columns`, `display_related_issues_table_headers` | xem 506 | Bảng subtask, quan hệ |
| `new_item_menu_tab` | `2` | Hiện tab "Issue mới" (`1`) hoặc nút thêm (`2`) |

Số trong ngoặc là phần số của mã `BR-ISS`. Nguồn mặc định: `config/settings.yml`.

### 8.2. Permission

| Permission | Dùng ở |
|---|---|
| `view_issues` | Thấy issue (001-006) |
| `add_issues` | Tạo issue, project/tracker đích (042, 043, 060), vai trò được xét trong workflow (160) |
| `edit_issues`, `edit_own_issues` | Sửa thuộc tính (010); `edit_issues` cũng khiến vai trò được xét trong workflow (160), `edit_own_issues` thì **không** |
| `copy_issues` | Sao chép (430, 461) |
| `manage_issue_relations` | Quan hệ (320, 322) |
| `manage_subtasks` | Gán cha (035) |
| `set_issues_private`, `set_own_issues_private` | Cờ riêng tư (034) |
| `add_issue_notes` | Ghi chú (011) |
| `edit_issue_notes`, `edit_own_issue_notes` | Sửa ghi chú (384) |
| `view_private_notes`, `set_notes_private` | Ghi chú riêng tư (379, 032, 388) |
| `delete_issues` | Xóa (014) |
| `add_issue_watchers`, `view_issue_watchers` | Watcher khi tạo, sao chép (033, 437) |
| `log_time`, `view_time_entries` | Ghi giờ trong form sửa, hiện giờ (407, 501) |
| `export_issues` | PDF, CSV (513) |

[QUIRK] Vai trò chỉ có `edit_own_issues` (không có `add_issues`, `edit_issues`) không được xét trong workflow: người đó sửa được issue của mình nhưng không đổi được status, dù admin có cấu hình transition cho vai trò.

---

## 9. Kịch bản nghiệm thu

Dữ liệu: cấu hình mặc định trừ khi nêu khác. "Dev" là thành viên vai trò Developer.

### Nhìn thấy và quyền

1. **Given** vai trò có `issues_visibility = default`, issue riêng tư do người khác tạo, giao cho group của người dùng. **When** mở issue. **Then** xem được.
2. **Given** project công khai, issue riêng tư. **When** người ẩn danh mở. **Then** bị chuyển tới đăng nhập, và issue không có trong danh sách.
3. **Given** vai trò giới hạn `view_issues` ở tracker Bug. **When** liệt kê issue. **Then** chỉ thấy Bug; ở project khác nơi vai trò không giới hạn thì thấy đủ.
4. **Given** issue ở project đã đóng. **When** admin mở. **Then** xem được, không có nút sửa.
5. **Given** quan hệ tới issue không thấy được. **When** xem issue và lịch sử. **Then** không thấy quan hệ và không thấy detail tương ứng.

### Workflow

6. **Given** Reporter, issue New. **When** lấy status cho phép. **Then** `[New, Closed]`.
7. **Given** Reporter, issue Closed. **Then** tập rỗng, form chỉ hiện chữ.
8. **Given** thêm transition từ 0 sang Feedback cho Reporter. **When** Reporter tạo issue không chọn status. **Then** issue có status Feedback, không phải New.
9. **Given** hai vai trò: A đặt `due_date` readonly, B đặt `due_date` required, và chỉ A đặt `start_date` readonly. **Then** `due_date` là required, `start_date` tự do.
10. **Given** `subject` readonly ở status Closed cho Dev. **When** Dev gửi cùng lúc `status = Closed` và `subject = X`. **Then** status đổi, subject giữ nguyên.
11. **Given** issue có con đang mở. **When** gửi `status = Closed`, `subject = X` qua API. **Then** 204, subject đổi, status giữ nguyên.
12. **Given** issue mở bị issue mở khác chặn. **When** issue chặn được đóng. **Then** các status đóng xuất hiện lại.
13. **Given** `category_id` required, project không có category. **When** tạo issue. **Then** không báo lỗi category.

### Validation

14. **When** `start_date = 2026-01-10`, `due_date = 2026-01-09`. **Then** lỗi `greater_than_start_date` trên `due_date`; cùng ngày thì hợp lệ.
15. **Given** A (05/01 - 08/01/2026) precedes B. **When** đặt `start_date` của B là 08/01. **Then** lỗi, ngày sớm nhất 09/01.
16. **Given** như trên, C là con mới của B. **When** tạo C với `start_date = 05/01`. **Then** lỗi, ngày sớm nhất 09/01.
17. **Given** issue đã đóng, version đích closed. **When** mở lại. **Then** lỗi; đổi sang version open trong cùng lần lưu thì được.
18. **When** gán cha là issue không thấy được hoặc `abc`. **Then** lỗi `invalid` trên `parent_issue_id`; gửi lại đúng cha hiện tại không thấy được thì hợp lệ.
19. **When** API gửi `tracker_id` không thuộc project. **Then** 422 "Tracker is not included in the list".

### Tổng hợp cha

20. **Given** con 8.0h và 8.1h đều 100%. **Then** cha đúng 100.
21. **Given** con (0%, 10h) và (100%, không ước lượng). **Then** cha 50.
22. **Given** mọi con đã đóng, priority mặc định Normal. **Then** cha có priority Normal và `done_ratio` 100, status không đổi.
23. **Given** con duy nhất bị xóa. **Then** cha giữ priority và % đã tổng hợp, sửa được trở lại.

### Dời lịch và quan hệ

24. **Given** A (05/01 - 08/01/2026), B (02/02 - 06/02). **When** tạo A precedes B. **Then** B thành 09/01 - 15/01. **When** A đổi hạn thành 06/01. **Then** B thành 07/01 - 13/01.
25. **Given** B có hai issue trước, hạn 08/01 và 15/01. **When** hạn 15/01 lùi về 06/01. **Then** B bắt đầu 09/01.
26. **When** tạo A follows B, delay 3. **Then** lưu thành B precedes A, delay 3.
27. **Given** A blocks B, B blocks C. **When** tạo C blocks A. **Then** lỗi `circular_dependency`.
28. **When** tạo quan hệ giữa cha và con. **Then** lỗi `cant_link_an_issue_with_a_descendant`.
29. **Given** A blocks B. **When** đặt A làm cha của B. **Then** lưu được, quan hệ bị xóa.

### Đóng, trùng, journal

30. **Given** B duplicates A, C duplicates B. **When** đóng A với ghi chú riêng tư. **Then** cả ba đóng cùng status; mỗi issue có journal đổi status công khai và journal ghi chú riêng tư.
31. **Given** B duplicates A. **When** đóng B. **Then** A vẫn mở.
32. **When** đổi `subject` kèm ghi chú riêng tư. **Then** hai journal cùng `created_on`; người không có `view_private_notes` chỉ thấy journal đổi subject.
33. **When** lưu form không đổi gì, không ghi chú. **Then** không có journal, `updated_on` giữ nguyên.
34. **When** xóa ghi chú của journal không có detail. **Then** journal còn trong DB với ghi chú rỗng và biến mất khỏi lịch sử.
35. **Given** journal 2 riêng tư không thấy được. **Then** người xem thấy #1, #3.
36. **Given** issue đóng rồi mở lại. **Then** `closed_on` giữ giá trị cũ.

### Xung đột, sao chép, chuyển, xóa

37. **Given** form mở ở `lock_version` cũ. **When** lưu. **Then** không lưu gì, hiện các journal mới và ba lựa chọn (hai lựa chọn nếu không có ghi chú).
38. **When** chọn `add_notes`. **Then** chỉ ghi chú được lưu, cờ riêng tư được giữ, file tải lên được giữ để gửi lại.
39. **Given** time entry gửi kèm bị lỗi. **When** lưu. **Then** issue cũng không được lưu.
40. **When** sao chép issue Resolved 50% có hai cấp con, một con đã đóng. **Then** mọi bản sao có status New; con giữ cấu trúc cây.
41. **When** sao chép cha với status Closed và chọn chép subtask. **Then** bản sao Closed không có con, không báo lỗi.
42. **When** chuyển cha sang project không có tracker của con. **Then** không issue nào bị chuyển, lỗi nêu id con.
43. **When** chọn cả cha và con để sao chép hàng loạt kèm subtask. **Then** con chỉ được chép một lần.
44. **Given** issue có 2 giờ. **When** API xóa không kèm `todo`. **Then** issue và time entry đều bị xóa.
45. **When** `reassign` sang issue cũng nằm trong nhóm bị xóa (kể cả là hậu duệ). **Then** báo lỗi, không xóa.
46. **Given** 3 issue, 1 không hợp lệ khi sửa hàng loạt. **Then** 2 issue được lưu, form hiện lại với 1 issue lỗi.
