# 01. Phân quyền và khả năng nhìn thấy dữ liệu

## 1. Mục đích và phạm vi

Tài liệu này mô tả bộ máy quyết định **ai được làm gì, ở dự án nào, và nhìn thấy bản ghi nào**. Mọi module khác đều dựa vào đây, nên cần xây phần này trước tiên.

- Bảng đầy đủ 82 permission và quyền mặc định của 5 role: [01b-permission-matrix.md](01b-permission-matrix.md)
- Đăng nhập, API key, OAuth: [02-accounts.md](02-accounts.md)
- Gán thành viên, kế thừa role từ nhóm và dự án cha: [03-projects.md](03-projects.md)

## 2. Khái niệm

| Khái niệm | Ý nghĩa |
|---|---|
| **Principal** | Người hoặc nhóm, chung bảng `users`, phân biệt bằng cột `type`: `User`, `AnonymousUser`, `Group`, `GroupNonMember`, `GroupAnonymous` |
| **Admin** | Cờ `users.admin`. Bỏ qua kiểm tra role, nhưng **không** bỏ qua trạng thái dự án và module đã tắt |
| **Role** | Tập permission cộng với các mức nhìn thấy. Gán cho principal trong từng dự án thông qua `members` + `member_roles` |
| **Builtin role** | `builtin = 1` là "Non member" (đã đăng nhập nhưng không phải thành viên). `builtin = 2` là "Anonymous" (chưa đăng nhập). Role thường có `builtin = 0` |
| **Permission** | Quyền có tên cố định trong code, gắn với danh sách `controller/action`. Có thể thuộc một *project module* |
| **Project module** | Nhóm chức năng bật/tắt theo dự án (`enabled_modules`). Module tắt thì mọi permission thuộc nó mất hiệu lực, kể cả với admin |

### Thuộc tính của Role

| Thuộc tính | Giá trị | Ý nghĩa |
|---|---|---|
| `name` | bắt buộc, duy nhất (phân biệt hoa thường), tối đa 255 | Hai role builtin luôn hiển thị theo bản dịch, bỏ qua giá trị trong DB |
| `position` | số thứ tự trong cùng `builtin` | Thứ tự hiển thị |
| `assignable` | mặc định `true` | Thành viên mang role này có thể được giao issue |
| `issues_visibility` | `all`, `default`, `own` | Mức nhìn thấy issue, xem mục 4.3 |
| `time_entries_visibility` | `all`, `own` | Mức nhìn thấy time entry |
| `users_visibility` | `all`, `members_of_visible_projects` | Mức nhìn thấy người dùng khác |
| `permissions` | mảng tên permission | Không chứa permission public vì chúng luôn được cấp |
| `settings.permissions_all_trackers` | map `permission → "0"/"1"` | Thiếu khóa được hiểu là `"1"` (mọi tracker) |
| `settings.permissions_tracker_ids` | map `permission → [tracker_id]` | Chỉ dùng khi `permissions_all_trackers[permission] = "0"` |
| `all_roles_managed` / `managed_role_ids` | mặc định `true` | Người có `manage_members` qua role này được gán những role nào |
| `default_time_entry_activity_id` | có thể rỗng | Activity mặc định khi ghi thời gian, xem [07-time-tracking.md](07-time-tracking.md) |

```mermaid
erDiagram
    USERS ||--o{ MEMBERS : "user_id (User hoặc Group)"
    PROJECTS ||--o{ MEMBERS : "project_id"
    MEMBERS ||--|{ MEMBER_ROLES : "member_id"
    ROLES ||--o{ MEMBER_ROLES : "role_id"
    MEMBER_ROLES |o--o{ MEMBER_ROLES : "inherited_from"
    USERS }o--o{ USERS : "groups_users"
    PROJECTS ||--o{ ENABLED_MODULES : "project_id"
    ROLES }o--o{ ROLES : "roles_managed_roles"
```

## 3. Thuộc tính của permission

| Thuộc tính | Ý nghĩa |
|---|---|
| `public` | Mọi role đều có, không hiện trong màn hình cấu hình. Gồm `view_project`, `search_project`, `view_members` |
| `require: loggedin` | Không thể cấp cho role Anonymous |
| `require: member` | Không thể cấp cho Anonymous lẫn Non member |
| `read` | Thao tác đọc: vẫn dùng được khi dự án đã đóng |
| `project_module` | Module phải bật thì permission mới có hiệu lực |

## 4. Business rule

### 4.1. Quyết định quyền

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-AUTH-001 | Dự án đã lưu trữ (`status = 9`): từ chối mọi hành động với mọi người, **kể cả admin**. | `app/models/project.rb:774` |
| BR-AUTH-002 | Dự án không ở trạng thái active (`status ≠ 1`): chỉ cho phép permission/action có cờ `read`, kể cả với admin. | `app/models/project.rb:779` |
| BR-AUTH-003 | Module chứa permission chưa bật cho dự án: từ chối, kể cả với admin. Permission không thuộc module nào thì luôn qua bước này. | `app/models/project.rb:784` |
| BR-AUTH-004 | Admin qua được BR-AUTH-001..003 thì được phép, không xét role. | `app/models/user.rb:850` |
| BR-AUTH-005 | Người thường được phép khi **ít nhất một** role của họ trong dự án có permission đó (hợp các role). | `app/models/user.rb:850` |
| BR-AUTH-006 | Khi hành động có thêm điều kiện theo role (ví dụ mức nhìn thấy, giới hạn tracker), điều kiện phải thỏa **trên cùng một role** đã cấp permission. Không được ghép permission của role A với điều kiện của role B. | `app/models/user.rb:862` |
| BR-AUTH-007 | Kiểm tra trên một mảng dự án: phải được phép ở **tất cả** các dự án. Mảng rỗng trả về từ chối. | `app/models/user.rb:865` |
| BR-AUTH-008 | Kiểm tra toàn cục (không có dự án): được phép khi có ít nhất một role, trong mọi dự án chưa lưu trữ mà họ là thành viên **hoặc** role builtin của họ, có permission đó. | `app/models/user.rb:874` |
| BR-AUTH-009 | Không có dự án và không yêu cầu kiểm tra toàn cục: từ chối. | `app/models/user.rb:883` |
| BR-AUTH-010 | Khi đăng nhập bằng OAuth, quyền thực tế là **giao** của quyền theo role và danh sách scope của token. Permission public cũng phải có trong scope. | `app/models/role.rb:304` |
| BR-AUTH-011 | Khi đăng nhập bằng OAuth, người dùng chỉ được coi là admin nếu token có scope `admin`. | `app/models/user.rb:827` |

### 4.2. Xác định role của người dùng trong dự án

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-AUTH-020 | Không có dự án hoặc dự án đã lưu trữ: không có role nào. | `app/models/user.rb:737` |
| BR-AUTH-021 | Là thành viên: dùng đúng các role của membership, **không** cộng thêm role Non member, kể cả khi dự án công khai. | `app/models/user.rb:741` |
| BR-AUTH-022 | Không phải thành viên và dự án công khai: dùng role builtin (Non member hoặc Anonymous). | `app/models/user.rb:743` |
| BR-AUTH-023 | Nếu nhóm builtin tương ứng (`GroupNonMember` / `GroupAnonymous`) được thêm làm thành viên của dự án công khai, các role gán cho nhóm đó **thay thế** role builtin mặc định, chứ không cộng dồn. | `app/models/project.rb:254` |
| BR-AUTH-024 | Không phải thành viên và dự án riêng tư: không có role. Việc gán role cho nhóm builtin trên dự án riêng tư không có tác dụng. | `app/models/user.rb:745` |
| BR-AUTH-025 | Người ẩn danh không bao giờ là thành viên. | `app/models/anonymous_user.rb:52` |
| BR-AUTH-026 | Hai role builtin tự được tạo nếu chưa có trong DB, tên gốc "Non member" và "Anonymous". | `app/models/role.rb:292` |

### 4.3. Khả năng nhìn thấy bản ghi

Tất cả danh sách, tìm kiếm, API, email và feed phải áp dụng cùng quy tắc dưới đây.

| Mã | Đối tượng | Nhìn thấy khi | Nguồn |
|---|---|---|---|
| BR-AUTH-030 | Project | có `view_project` (public) nên thực chất là: dự án công khai **hoặc** là thành viên, và dự án chưa lưu trữ. Danh sách dự án chỉ gồm `status` 1 và 5 | `app/models/project.rb:168` |
| BR-AUTH-031 | Issue | có `view_issues` trên một role thỏa mức `issues_visibility` và giới hạn tracker, xem pseudocode 5.3 | `app/models/issue.rb:182` |
| BR-AUTH-032 | Journal (ghi chú issue) | nhìn thấy issue, **và** ghi chú không riêng tư, hoặc là tác giả ghi chú, hoặc có `view_private_notes` | `app/models/journal.rb:165` |
| BR-AUTH-033 | Chi tiết thay đổi trong journal | thay đổi custom field: phải nhìn thấy field đó; thay đổi quan hệ: phải nhìn thấy issue bên kia; còn lại luôn thấy | `app/models/journal.rb:122` |
| BR-AUTH-034 | Time entry | có `view_time_entries` với `time_entries_visibility = all`, hoặc `own` và là người được ghi thời gian (`user_id`) | `app/models/time_entry.rb:108` |
| BR-AUTH-035 | Version | có `view_issues` trên dự án sở hữu version | `app/models/version.rb:209` |
| BR-AUTH-036 | News | có `view_news` | `app/models/news.rb:53` |
| BR-AUTH-037 | Document | có `view_documents` | `app/models/document.rb:54` |
| BR-AUTH-038 | Board, Message | có `view_messages` | `app/models/message.rb:92` |
| BR-AUTH-039 | Wiki page | có `view_wiki_pages` | `app/models/wiki_page.rb:89` |
| BR-AUTH-040 | Changeset | có `view_changesets` | `app/models/changeset.rb:58` |
| BR-AUTH-041 | Attachment đã gắn vào đối tượng | nhìn thấy đối tượng chứa **và** có permission xem file của loại đó, xem bảng 4.4 | `app/models/attachment.rb:225` |
| BR-AUTH-042 | Attachment chưa gắn vào đâu | chỉ tác giả tải lên | `app/models/attachment.rb:229` |
| BR-AUTH-043 | Tracker | được gắn vào ít nhất một dự án mà người dùng có `view_issues` không bị giới hạn khỏi tracker đó | `app/models/tracker.rb:58` |
| BR-AUTH-044 | Principal (user/group) | admin thấy tất cả, kể cả đã khóa. Người khác chỉ thấy principal đang active, xem BR-AUTH-045 và BR-AUTH-046 | `app/models/principal.rb:46` |
| BR-AUTH-045 | Principal, người xem **có** membership | nếu bất kỳ role nào của họ có `users_visibility = all`: thấy mọi principal active; nếu không: chỉ chính mình và thành viên của các dự án họ thấy | `app/models/principal.rb:53` |
| BR-AUTH-046 | Principal, người xem **không có** membership | xét `users_visibility` của role builtin theo cùng cách | `app/models/principal.rb:56` |
| BR-AUTH-047 | Reaction | chỉ hiện tên người react mà người xem nhìn thấy được | `app/models/reaction.rb:28` |
| BR-AUTH-048 | Custom field của issue, time entry, project, version | field có `visible = true`, hoặc là admin, hoặc role của người dùng **trong dự án đó** nằm trong danh sách role của field | `app/models/issue_custom_field.rb:38` |
| BR-AUTH-049 | Custom field của các loại khác | field có `visible = true`, hoặc là admin | `app/models/custom_field.rb:75` |
| BR-AUTH-050 | Query lưu sẵn | xem [06-queries-import-export.md](06-queries-import-export.md) | `app/models/query.rb:378` |

### 4.4. Permission trên file đính kèm theo loại đối tượng

| Đối tượng chứa | Xem | Sửa thông tin | Xóa | Nguồn |
|---|---|---|---|---|
| Issue | `view_issues` và nhìn thấy issue | nhìn thấy issue và được sửa thuộc tính issue, xem [04-issues.md](04-issues.md) | như cột trái | `app/models/issue.rb:228` |
| Journal | theo issue | theo issue | theo issue | `app/models/journal.rb:170` |
| Project, Version (trang Files) | `view_files` | `manage_files` | `manage_files` | `app/models/project.rb:68`, `app/models/version.rb:141` |
| Document | `view_documents` | `edit_documents` | `delete_documents` | `app/models/document.rb:24` |
| News | `view_news` | `manage_news` | `manage_news` | `app/models/news.rb:32` |
| Message | `view_messages` | `edit_messages` | `edit_messages` | `app/models/message.rb:27` |
| Wiki page | `view_wiki_pages` | `edit_wiki_pages` | `delete_wiki_pages_attachments` | `app/models/wiki_page.rb:31` |

Mọi ô "Sửa" và "Xóa" còn đòi hỏi nhìn thấy đối tượng chứa, trừ khi loại đó có quy tắc riêng. Ngoại lệ của file thuộc version xem BR-CNT-144 trong [09-content-collaboration.md](09-content-collaboration.md).

### 4.5. Quản trị role

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-AUTH-060 | Chỉ admin tạo/sửa/xóa role. Tạo, sửa, xóa phải qua sudo mode. | `app/controllers/roles_controller.rb:24` |
| BR-AUTH-061 | API danh sách role chỉ trả về role gán được (`builtin = 0`). Người thường gọi được qua API, không xem được bằng HTML (trả 406). | `app/controllers/roles_controller.rb:33` |
| BR-AUTH-062 | Form tạo role mới điền sẵn permission của role Non member. | `app/controllers/roles_controller.rb:54` |
| BR-AUTH-063 | Khi sao chép role: chép mọi thuộc tính trừ `id`, `name`, `position`, `builtin`; chép cả `permissions` và `managed_role_ids`. | `app/models/role.rb:114` |
| BR-AUTH-064 | Khi tạo role có thể chọn role nguồn để chép toàn bộ luật workflow. | `app/controllers/roles_controller.rb:66` |
| BR-AUTH-065 | Không xóa được role builtin hoặc role đang có thành viên. Trường hợp sau phải báo lỗi kèm danh sách dự án đang dùng. | `app/models/role.rb:322` |
| BR-AUTH-066 | Xóa role xóa luôn các `workflow_rules` của nó. | `app/models/role.rb:66` |
| BR-AUTH-067 | Màn hình cấu hình chỉ đưa ra permission cấp được: bỏ permission public; với Non member bỏ thêm loại `require: member`; với Anonymous bỏ cả `loggedin` lẫn `member`. | `app/models/role.rb:213` |
| BR-AUTH-068 | **[QUIRK]** Server không từ chối permission nằm ngoài danh sách cấp được nếu request cố tình gửi lên. Bản mới nên chặn. | `app/models/role.rb:124` |
| BR-AUTH-069 | Báo cáo permission xuất được CSV và cập nhật hàng loạt cho nhiều role trong một lần lưu. | `app/controllers/roles_controller.rb:120` |
| BR-AUTH-070 | Role chỉ được xét trong workflow khi có `add_issues` hoặc `edit_issues`. | `app/models/role.rb:153` |

### 4.6. Ai được gán role nào

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-AUTH-080 | Admin gán được mọi role thường. | `app/models/user.rb:808` |
| BR-AUTH-081 | Người khác: xét những role của họ trong dự án có `manage_members`. Nếu một role trong đó có `all_roles_managed`, gán được mọi role thường; nếu không, gán được **hợp** các `managed_roles`. Không có role nào như vậy thì không gán được gì. | `app/models/member.rb:200` |
| BR-AUTH-082 | Khi sửa thành viên, role mà người sửa không quản lý được giữ nguyên, không báo lỗi. | `app/models/member.rb:122` |

### 4.7. Phản hồi khi không đủ quyền

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-AUTH-090 | Từ chối quyền với người **chưa đăng nhập**: chuyển đến trang đăng nhập kèm `back_url`. Với người **đã đăng nhập**: trả 403. | `app/controllers/application_controller.rb:341` |
| BR-AUTH-091 | Dự án đã lưu trữ: 403 kèm thông báo riêng `notice_not_authorized_archived_project`. | `app/controllers/application_controller.rb:351` |
| BR-AUTH-092 | Module bị tắt: luôn 403, kể cả người chưa đăng nhập. | `app/controllers/application_controller.rb:354` |
| BR-AUTH-093 | Yêu cầu đăng nhập với API: 401 (kèm `WWW-Authenticate: Basic realm="Redmine API"` nếu không gửi API key); nếu REST API tắt hoặc action không hỗ trợ API: 403. Với request AJAX: 401. | `app/controllers/application_controller.rb:293` |
| BR-AUTH-094 | Bản ghi tồn tại nhưng không nhìn thấy: xử lý như từ chối quyền (403 hoặc chuyển đăng nhập), không trả 404. Bản ghi không tồn tại: 404. | `app/controllers/application_controller.rb:418` |
| BR-AUTH-095 | URL có `project_id` không tồn tại: người đã đăng nhập nhận 404, người ẩn danh được đưa đến đăng nhập. | `app/controllers/application_controller.rb:389` |
| BR-AUTH-096 | `setting.login_required = 1`: mọi trang đều yêu cầu đăng nhập, trừ các trang tài khoản, `robots.txt`, favicon và các endpoint máy-với-máy dùng khóa riêng (`mail_handler`, `sys`). | `app/controllers/application_controller.rb:234` |
| BR-AUTH-097 | Thao tác trên nhiều issue: nếu có một issue không nhìn thấy, từ chối toàn bộ. | `app/controllers/application_controller.rb:431` |

### 4.8. Quyền xuất dữ liệu

Áp dụng cho `export_issues` và `export_time_entries`.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-AUTH-100 | Admin luôn được xuất. | `app/controllers/application_controller.rb:586` |
| BR-AUTH-101 | Trong một dự án: phải có permission xuất ở chính dự án đó. Nếu dự án không có dự án con, thế là đủ. | `app/controllers/application_controller.rb:590` |
| BR-AUTH-102 | Ngoài dự án: ít nhất một role của người dùng phải có permission xuất. | `app/controllers/application_controller.rb:597` |
| BR-AUTH-103 | Trong các trường hợp còn lại, từ chối nếu tập kết quả chứa **dù chỉ một** bản ghi thuộc dự án mà người dùng không có permission xuất. | `app/controllers/application_controller.rb:602` |

## 5. Thuật toán

### 5.1. Kiểm tra quyền trên một đối tượng

```text
function allowedTo(user, action, context, isGlobal = false, extra = null):
    # action: tên permission, hoặc cặp controller/action
    # extra(role, user): điều kiện bổ sung theo từng role

    if context is Project:
        if not projectAllows(context, action): return false
        if isAdmin(user): return true
        for role in rolesForProject(user, context):
            if (context.is_public or role.builtin == 0)
               and roleAllows(role, action, user.oauthScope)
               and (extra is null or extra(role, user)):
                return true
        return false

    if context is List<Project>:
        if context is empty: return false
        return ALL allowedTo(user, action, p, isGlobal, extra) for p in context

    if isGlobal:
        if isAdmin(user): return true
        for role in distinct(rolesInAllNonArchivedProjects(user) + builtinRole(user)):
            if roleAllows(role, action, user.oauthScope)
               and (extra is null or extra(role, user)):
                return true
        return false

    return false

function projectAllows(project, action):
    if project.status == ARCHIVED(9): return false
    if project.status != ACTIVE(1) and not isReadAction(action): return false
    permissions = những permission không thuộc module nào
                + những permission thuộc module đang bật của project
    return action thuộc permissions   # hoặc thuộc các controller/action của chúng

function roleAllows(role, action, oauthScope):
    granted = role.permissions + publicPermissions
    if oauthScope is not null: granted = granted ∩ oauthScope
    return action thuộc granted       # hoặc thuộc các controller/action của granted

function isReadAction(action):
    # tên permission: xét cờ read của chính nó
    # controller/action: đúng nếu CÓ ÍT NHẤT MỘT permission read chứa action đó
```

`rolesInAllNonArchivedProjects(user)`: các role từ membership của người dùng. Nếu không có role nào, lấy các role gán cho nhóm builtin tương ứng trên các dự án **công khai** chưa lưu trữ (`app/models/user.rb:715`).

### 5.2. Điều kiện lọc theo dự án cho danh sách

Danh sách phải lọc ngay trong truy vấn, không lọc sau khi tải. Điều kiện tương đương với 5.1 (`app/models/project.rb:189`):

```text
function projectCondition(user, permission, extra = null, onlyMemberProjects = false):
    base = permission.read ? project.status IN (1, 5) : project.status == 1
    if permission.projectModule: base AND= module đó đang bật ở project
    if isAdmin(user): return base

    clauses = []
    if not onlyMemberProjects and roleAllows(builtinRole(user), permission):
        clauses += (builtinRole,
                    project.is_public
                    AND project KHÔNG có membership của user
                    AND project KHÔNG có membership của nhóm builtin tương ứng)
    for (role, projectIds) in projectIdsByRole(user):
        if roleAllows(role, permission):
            clauses += (role, project.id IN projectIds)

    if clauses is empty: return FALSE
    # extra chèn điều kiện riêng của role vào đúng mệnh đề của role đó
    return base AND OR(clause AND extra(role, user) for each (role, clause))
```

`projectIdsByRole(user)` gồm dự án chưa lưu trữ mà người dùng là thành viên, cộng dự án **công khai** có gán role cho nhóm builtin tương ứng, trừ những dự án người dùng đã là thành viên (`app/models/user.rb:765`).

### 5.3. Nhìn thấy issue

```text
function issueVisible(user, issue):
    return allowedTo(user, "view_issues", issue.project, extra = (role, user) =>
        related = issue.author == user
                  or issue.assigned_to == user
                  or issue.assigned_to là nhóm có user là thành viên
        if user đã đăng nhập:
            switch role.issues_visibility:
                "all":     ok = true
                "default": ok = (not issue.is_private) or related
                "own":     ok = related
        else:
            ok = not issue.is_private
        if role.permissions_all_trackers["view_issues"] == "0":
            ok = ok and issue.tracker_id thuộc role.permissions_tracker_ids["view_issues"]
        return ok)
```

## 6. Luồng xử lý

### 6.1. Quyết định quyền trên một dự án

```mermaid
flowchart TD
    S["allowedTo(user, action, project)"] --> A{"Dự án đã lưu trữ?"}
    A -- Có --> X["TỪ CHỐI"]
    A -- Không --> B{"Dự án active, hoặc action là read?"}
    B -- Không --> X
    B -- Có --> C{"Module của action đang bật?"}
    C -- Không --> X
    C -- Có --> D{"Là admin?"}
    D -- Có --> Y["CHO PHÉP"]
    D -- Không --> E{"Là thành viên?"}
    E -- Có --> F["Role của membership"]
    E -- Không --> G{"Dự án công khai?"}
    G -- Không --> X
    G -- Có --> H{"Nhóm builtin có role riêng ở dự án?"}
    H -- Có --> I["Role đã gán cho nhóm builtin"]
    H -- Không --> J["Role Non member hoặc Anonymous"]
    F --> K{"Có role nào vừa cấp quyền (trong scope OAuth) vừa thỏa điều kiện phụ?"}
    I --> K
    J --> K
    K -- Có --> Y
    K -- Không --> X
```

### 6.2. Bộ lọc chung của mỗi request

Thứ tự bắt buộc, định nghĩa ở `app/controllers/application_controller.rb:64`:

```mermaid
flowchart TD
    R["Request đến"] --> A1["API (json/xml): bỏ qua session và cookie sẵn có"]
    A1 --> A2{"Có session nhưng token hết hạn, autologin cũng không được?"}
    A2 -- Có --> L["Hủy session, yêu cầu đăng nhập lại"]
    A2 -- Không --> A3["Xác định người dùng hiện tại, xem 02-accounts.md"]
    A3 --> A4{"Chưa đăng nhập và login_required bật?"}
    A4 -- Có --> L2["Yêu cầu đăng nhập"]
    A4 -- Không --> A5["Chọn ngôn ngữ"]
    A5 --> A6{"Session bị đánh dấu phải đổi mật khẩu?"}
    A6 -- Có --> P["Chuyển đến trang đổi mật khẩu"]
    A6 -- Không --> A7{"Session bị đánh dấu phải bật 2FA?"}
    A7 -- Có --> T["Chuyển đến trang bật 2FA"]
    A7 -- Không --> A8["Tìm bản ghi, xác định dự án"]
    A8 --> A9{"Tìm thấy?"}
    A9 -- Không --> N["404"]
    A9 -- Có --> A10{"Đủ quyền?"}
    A10 -- Không --> D["Đã đăng nhập: 403. Chưa: yêu cầu đăng nhập"]
    A10 -- Có --> A11["Thực hiện nghiệp vụ"]
    A11 --> A12["Ghi nhận dự án vừa dùng"]
```

Chọn ngôn ngữ (`app/controllers/application_controller.rb:277`): ngôn ngữ của người dùng đã đăng nhập → header `Accept-Language` (mục có q cao nhất, thử mã đầy đủ rồi mã rút gọn; bỏ qua nếu `force_default_language_for_anonymous`) → `default_language`.

## 7. Tác động phụ

- Đổi role, membership, module hoặc trạng thái dự án có hiệu lực từ request kế tiếp. Bộ nhớ đệm quyền chỉ sống trong một request.
- Mất quyền xem không tự gỡ người theo dõi (watcher) đang có. Tác vụ `redmine:watchers:prune` dọn chúng, và lúc gửi email hệ thống lọc lại theo quyền.
- Issue bị ẩn vẫn được tính trong một số phép cộng dồn, xem [04-issues.md](04-issues.md) và [07-time-tracking.md](07-time-tracking.md).

**[QUIRK]** Dự án đang chờ xóa (`status = 10`) biến mất khỏi mọi danh sách, nhưng truy cập trực tiếp bằng URL vẫn đọc được, vì kiểm tra từng dự án (5.1) chỉ loại trạng thái 9 còn điều kiện danh sách (5.2) chỉ nhận 1 và 5. Đã xác nhận bằng cách chạy thật.

### Lỗ hổng phân quyền có sẵn trong hệ thống cũ

Các điểm dưới đây là lỗi thật của source, đã đối chiếu code. Bản viết lại **nên sửa**, không nên sao chép:

| Lỗi | Rule | Cách sửa đề xuất |
|---|---|---|
| Sửa trang wiki qua PUT đi theo redirect sang dự án khác nhưng chỉ kiểm tra `edit_wiki_pages` ở dự án trong URL | BR-CNT-009 | Kiểm tra quyền trên dự án của trang đích |
| Xem trước bài viết diễn đàn không kiểm tra `view_messages`, làm lộ tên và ID file đính kèm | BR-CNT-182 | Kiểm tra quyền xem board |
| Người được nhắc trong mô tả issue nhận cả nội dung ghi chú riêng tư lưu cùng lúc | BR-NTF-076 | Lọc theo `view_private_notes` trước khi gửi |
| Khách chưa đăng nhập thêm được địa chỉ email vào user ẩn danh khi `login_required = 0` | BR-ACC-232 | Yêu cầu đăng nhập trước khi so sánh "chính mình" |
| API chi tiết nhóm trả cả thành viên mà người gọi không nhìn thấy | BR-ACC-296 | Lọc theo BR-AUTH-044..046 |
| Import issue vào dự án có `add_issues` nhưng không có `import_issues` nếu gửi thẳng `project_id` | BR-QRY-331 | Kiểm tra lại cả hai quyền khi chạy import |
| Bộ lọc `spent_time` tính cả time entry người xem không được thấy, nên dò được tổng giờ | BR-QRY-170 | Lọc theo BR-AUTH-034 |
| Nhiều thao tác hàng loạt của admin bỏ qua sudo mode | BR-ACC-216 | Áp dụng sudo mode thống nhất |
| Bật endpoint nhận email hoặc quản lý repository mà để trống khóa thì request không kèm khóa vẫn được nhận | BR-NTF-123, BR-SCM-131 | Bắt buộc có khóa khi bật |

## 8. Setting liên quan

`login_required`, `rest_api_enabled`, `issue_group_assignment`. Xem [13-settings-system.md](13-settings-system.md).

## 9. Kịch bản nghiệm thu

1. **Admin và dự án lưu trữ.** Given dự án `status = 9`, When admin kiểm tra `view_issues`, Then bị từ chối.
2. **Admin và dự án đóng.** Given dự án `status = 5`, When admin kiểm tra `add_issues`, Then bị từ chối; When kiểm tra `view_issues`, Then được phép.
3. **Admin và module tắt.** Given dự án active không bật `issue_tracking`, When admin kiểm tra `view_issues`, Then bị từ chối.
4. **Thành viên không cộng quyền Non member.** Given dự án công khai, Non member có `add_messages`, user là thành viên với role không có `add_messages`, When user kiểm tra `add_messages`, Then bị từ chối.
5. **Ghi đè role builtin.** Given `GroupNonMember` là thành viên của dự án công khai với role Reporter, When user không phải thành viên truy cập, Then role áp dụng đúng một mình Reporter.
6. **Ghi đè trên dự án riêng tư.** Given như trên nhưng dự án riêng tư, When user không phải thành viên truy cập, Then không có role nào, dự án không nhìn thấy.
7. **Không ghép chéo role.** Given user có role A (`view_issues`, visibility `own`) và role B (không có `view_issues`, visibility `all`), When có issue của người khác, Then không nhìn thấy.
8. **Issue riêng tư giao cho nhóm.** Given issue riêng tư giao cho nhóm G, role có visibility `default`, user thuộc G, Then nhìn thấy.
9. **Giới hạn tracker rỗng.** Given role có `view_issues`, `permissions_all_trackers = "0"` và danh sách tracker rỗng, Then không nhìn thấy issue nào.
10. **Mảng dự án.** Given user có `edit_issues` ở P1 nhưng không ở P2, When sửa hàng loạt issue của cả hai, Then từ chối toàn bộ.
11. **Xuất dữ liệu có dự án con.** Given user có `export_issues` ở dự án cha nhưng không ở dự án con, When kết quả có issue của dự án con, Then không được xuất; When lọc chỉ còn issue của dự án cha, Then được xuất.
12. **OAuth thu hẹp quyền.** Given token chỉ có scope `view_issues`, user là Manager, When kiểm tra `edit_issues`, Then bị từ chối.
