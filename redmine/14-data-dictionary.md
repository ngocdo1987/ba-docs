# 14. Data dictionary

Schema thật, lấy bằng cách chạy toàn bộ migration của commit `fa1aa8c1d` trên SQLite. Kiểu cột ghi theo SQLite: `varchar` không ghi độ dài nghĩa là tối đa 255 ký tự trên MySQL; `text` là văn bản dài; thời gian lưu không có múi giờ.

**Điểm cần lưu ý khi thiết kế lại**

- Hệ thống cũ **không khai báo khóa ngoại ở DB** cho phần lớn quan hệ. Toàn vẹn dữ liệu do nghiệp vụ đảm nhiệm, theo các mục "Tác động phụ và xóa dây chuyền" trong từng tài liệu module.
- Cột *Tham chiếu* bên dưới suy ra từ quan hệ khai báo trong code. `*` là quan hệ đa hình: cột `..._type` đi kèm cho biết bảng đích.
- Bảng có cột `type` chứa nhiều loại thực thể (single table inheritance), liệt kê ở dòng *Loại*.
- Bỏ qua hai bảng kỹ thuật `schema_migrations` và `ar_internal_metadata`.

## `attachments`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `container_id` | INTEGER | có |  | `*` |
| `container_type` | varchar(30) | có |  |  |
| `filename` | varchar | không | `''` |  |
| `disk_filename` | varchar | không | `''` |  |
| `filesize` | integer(8) | không | `0` |  |
| `content_type` | varchar | có |  |  |
| `digest` | varchar(64) | có |  |  |
| `downloads` | INTEGER | không | `0` |  |
| `author_id` | INTEGER | không | `0` | `users` |
| `created_on` | datetime | có |  |  |
| `description` | varchar | có |  |  |
| `disk_directory` | varchar | có |  |  |

Index: (disk_filename); (container_id, container_type); (created_on); (author_id)

## `auth_sources`

Nghiệp vụ: [02-accounts.md](02-accounts.md). *Loại*: `AuthSource`, `AuthSourceLdap`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `type` | varchar(30) | không | `''` |  |
| `name` | varchar(60) | không | `''` |  |
| `host` | varchar(60) | có |  |  |
| `port` | INTEGER | có |  |  |
| `account` | varchar | có |  |  |
| `account_password` | varchar | có | `''` |  |
| `base_dn` | varchar(255) | có |  |  |
| `attr_login` | varchar(30) | có |  |  |
| `attr_firstname` | varchar(30) | có |  |  |
| `attr_lastname` | varchar(30) | có |  |  |
| `attr_mail` | varchar(30) | có |  |  |
| `onthefly_register` | boolean | không | `False` |  |
| `tls` | boolean | không | `False` |  |
| `filter` | TEXT | có |  |  |
| `timeout` | INTEGER | có |  |  |
| `verify_peer` | boolean | không | `True` |  |

Index: (id, type)

## `boards`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không |  | `projects` |
| `name` | varchar | không | `''` |  |
| `description` | varchar | có |  |  |
| `position` | INTEGER | có |  |  |
| `topics_count` | INTEGER | không | `0` |  |
| `messages_count` | INTEGER | không | `0` |  |
| `last_message_id` | INTEGER | có |  | `messages` |
| `parent_id` | INTEGER | có |  | `boards` |

Index: (last_message_id); (project_id)

## `changes`

Nghiệp vụ: [11-repositories.md](11-repositories.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `changeset_id` | INTEGER | không |  | `changesets` |
| `action` | varchar(1) | không | `''` |  |
| `path` | TEXT | không |  |  |
| `from_path` | TEXT | có |  |  |
| `from_revision` | varchar | có |  |  |
| `revision` | varchar | có |  |  |
| `branch` | varchar | có |  |  |

Index: (changeset_id)

## `changeset_parents`

Nghiệp vụ: [11-repositories.md](11-repositories.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `changeset_id` | INTEGER | không |  |  |
| `parent_id` | INTEGER | không |  |  |

Index: (parent_id); (changeset_id)

## `changesets`

Nghiệp vụ: [11-repositories.md](11-repositories.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `repository_id` | INTEGER | không |  | `repositories` |
| `revision` | varchar | không |  |  |
| `committer` | varchar | có |  |  |
| `committed_on` | datetime | không |  |  |
| `comments` | TEXT | có |  |  |
| `commit_date` | date | có |  |  |
| `scmid` | varchar | có |  |  |
| `user_id` | INTEGER | có |  | `users` |

Index: (repository_id, scmid); (committed_on); (repository_id); (user_id); **unique** (repository_id, revision)

## `changesets_issues`

Nghiệp vụ: [11-repositories.md](11-repositories.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `changeset_id` | INTEGER | không |  |  |
| `issue_id` | INTEGER | không |  |  |

Index: (issue_id); **unique** (changeset_id, issue_id)

## `comments`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `commented_type` | varchar(30) | không | `''` |  |
| `commented_id` | INTEGER | không | `0` | `*` |
| `author_id` | INTEGER | không | `0` | `users` |
| `content` | TEXT | có |  |  |
| `created_on` | datetime | không |  |  |
| `updated_on` | datetime | không |  |  |

Index: (author_id); (commented_id, commented_type)

## `custom_field_enumerations`

Nghiệp vụ: [05-custom-fields.md](05-custom-fields.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `custom_field_id` | INTEGER | không |  | `custom_fields` |
| `name` | varchar | không |  |  |
| `active` | boolean | không | `True` |  |
| `position` | INTEGER | không | `1` |  |

## `custom_fields`

Nghiệp vụ: [05-custom-fields.md](05-custom-fields.md). *Loại*: `CustomField`, `DocumentCategoryCustomField`, `DocumentCustomField`, `GroupCustomField`, `IssueCustomField`, `IssuePriorityCustomField`, `ProjectCustomField`, `TimeEntryActivityCustomField`, `TimeEntryCustomField`, `UserCustomField`, `VersionCustomField`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `type` | varchar(30) | không | `''` |  |
| `name` | varchar(30) | không | `''` |  |
| `field_format` | varchar(30) | không | `''` |  |
| `possible_values` | TEXT | có |  |  |
| `regexp` | varchar | có | `''` |  |
| `min_length` | INTEGER | có |  |  |
| `max_length` | INTEGER | có |  |  |
| `is_required` | boolean | không | `False` |  |
| `is_for_all` | boolean | không | `False` |  |
| `is_filter` | boolean | không | `False` |  |
| `position` | INTEGER | có |  |  |
| `searchable` | boolean | có | `False` |  |
| `default_value` | TEXT | có |  |  |
| `editable` | boolean | có | `True` |  |
| `visible` | boolean | không | `True` |  |
| `multiple` | boolean | có | `False` |  |
| `format_store` | TEXT | có |  |  |
| `description` | TEXT | có |  |  |

Index: (id, type)

## `custom_fields_projects`

Nghiệp vụ: [05-custom-fields.md](05-custom-fields.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `custom_field_id` | INTEGER | không | `0` |  |
| `project_id` | INTEGER | không | `0` |  |

Index: **unique** (custom_field_id, project_id)

## `custom_fields_roles`

Nghiệp vụ: [05-custom-fields.md](05-custom-fields.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `custom_field_id` | INTEGER | không |  |  |
| `role_id` | INTEGER | không |  |  |

Index: **unique** (custom_field_id, role_id)

## `custom_fields_trackers`

Nghiệp vụ: [05-custom-fields.md](05-custom-fields.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `custom_field_id` | INTEGER | không | `0` |  |
| `tracker_id` | INTEGER | không | `0` |  |

Index: **unique** (custom_field_id, tracker_id)

## `custom_values`

Nghiệp vụ: [05-custom-fields.md](05-custom-fields.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `customized_type` | varchar(30) | không | `''` |  |
| `customized_id` | INTEGER | không | `0` | `*` |
| `custom_field_id` | INTEGER | không | `0` | `custom_fields` |
| `value` | TEXT | có |  |  |

Index: (customized_type, customized_id, custom_field_id); (custom_field_id)

## `documents`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không | `0` | `projects` |
| `category_id` | INTEGER | không | `0` | `enumerations` |
| `title` | varchar | không | `''` |  |
| `description` | TEXT | có |  |  |
| `created_on` | datetime | có |  |  |

Index: (created_on); (category_id); (project_id)

## `email_addresses`

Nghiệp vụ: [02-accounts.md](02-accounts.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `user_id` | INTEGER | không |  | `users` |
| `address` | varchar | không |  |  |
| `is_default` | boolean | không | `False` |  |
| `notify` | boolean | không | `True` |  |
| `created_on` | datetime | không |  |  |
| `updated_on` | datetime | không |  |  |

Index: (user_id)

## `enabled_modules`

Nghiệp vụ: [03-projects.md](03-projects.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | có |  | `projects` |
| `name` | varchar | không |  |  |

Index: (project_id)

## `enumerations`

Nghiệp vụ: [03-projects.md](03-projects.md). *Loại*: `DocumentCategory`, `Enumeration`, `IssuePriority`, `TimeEntryActivity`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `name` | varchar(30) | không | `''` |  |
| `position` | INTEGER | có |  |  |
| `is_default` | boolean | không | `False` |  |
| `type` | varchar | có |  |  |
| `active` | boolean | không | `True` |  |
| `project_id` | INTEGER | có |  | `projects` |
| `parent_id` | INTEGER | có |  | `enumerations` |
| `position_name` | varchar(30) | có |  |  |

Index: (id, type); (project_id)

## `groups_users`

Nghiệp vụ: [02-accounts.md](02-accounts.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `group_id` | INTEGER | không |  |  |
| `user_id` | INTEGER | không |  |  |

Index: **unique** (group_id, user_id)

## `import_items`

Nghiệp vụ: [06-queries-import-export.md](06-queries-import-export.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `import_id` | INTEGER | không |  | `imports` |
| `position` | INTEGER | không |  |  |
| `obj_id` | INTEGER | có |  |  |
| `message` | TEXT | có |  |  |
| `unique_id` | varchar | có |  |  |

Index: (import_id, unique_id)

## `imports`

Nghiệp vụ: [06-queries-import-export.md](06-queries-import-export.md). *Loại*: `Import`, `IssueImport`, `NonWorkingDateImport`, `TimeEntryImport`, `UserImport`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `type` | varchar | có |  |  |
| `user_id` | INTEGER | không |  | `users` |
| `filename` | varchar | có |  |  |
| `settings` | TEXT | có |  |  |
| `total_items` | INTEGER | có |  |  |
| `finished` | boolean | không | `False` |  |
| `created_at` | datetime | không |  |  |
| `updated_at` | datetime | không |  |  |

## `issue_categories`

Nghiệp vụ: [03-projects.md](03-projects.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không | `0` | `projects` |
| `name` | varchar(60) | không | `''` |  |
| `assigned_to_id` | INTEGER | có |  | `users` |

Index: (assigned_to_id); (project_id)

## `issue_relations`

Nghiệp vụ: [04-issues.md](04-issues.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `issue_from_id` | INTEGER | không |  | `issues` |
| `issue_to_id` | INTEGER | không |  | `issues` |
| `relation_type` | varchar | không | `''` |  |
| `delay` | INTEGER | có |  |  |

Index: **unique** (issue_from_id, issue_to_id); (issue_to_id); (issue_from_id)

## `issue_statuses`

Nghiệp vụ: [04-issues.md](04-issues.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `name` | varchar(30) | không | `''` |  |
| `is_closed` | boolean | không | `False` |  |
| `position` | INTEGER | có |  |  |
| `default_done_ratio` | INTEGER | có |  |  |
| `description` | varchar | có |  |  |

Index: (is_closed); (position)

## `issues`

Nghiệp vụ: [04-issues.md](04-issues.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `tracker_id` | INTEGER | không |  | `trackers` |
| `project_id` | INTEGER | không |  | `projects` |
| `subject` | varchar | không | `''` |  |
| `description` | TEXT | có |  |  |
| `due_date` | date | có |  |  |
| `category_id` | INTEGER | có |  | `issue_categories` |
| `status_id` | INTEGER | không |  | `issue_statuses` |
| `assigned_to_id` | INTEGER | có |  | `users` |
| `priority_id` | INTEGER | không |  | `enumerations` |
| `fixed_version_id` | INTEGER | có |  | `versions` |
| `author_id` | INTEGER | không |  | `users` |
| `lock_version` | INTEGER | không | `0` |  |
| `created_on` | datetime | có |  |  |
| `updated_on` | datetime | có |  |  |
| `start_date` | date | có |  |  |
| `done_ratio` | INTEGER | không | `0` |  |
| `estimated_hours` | float | có |  |  |
| `parent_id` | INTEGER | có |  | `issues` |
| `root_id` | INTEGER | có |  |  |
| `lft` | INTEGER | có |  |  |
| `rgt` | INTEGER | có |  |  |
| `is_private` | boolean | không | `False` |  |
| `closed_on` | datetime | có |  |  |

Index: (parent_id); (root_id, lft, rgt); (created_on); (author_id); (priority_id); (tracker_id); (fixed_version_id); (assigned_to_id); (category_id); (status_id); (project_id)

## `journal_details`

Nghiệp vụ: [04-issues.md](04-issues.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `journal_id` | INTEGER | không | `0` | `journals` |
| `property` | varchar(30) | không | `''` |  |
| `prop_key` | varchar(30) | không | `''` |  |
| `old_value` | TEXT | có |  |  |
| `value` | TEXT | có |  |  |

Index: (journal_id)

## `journals`

Nghiệp vụ: [04-issues.md](04-issues.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `journalized_id` | INTEGER | không | `0` | `issues` |
| `journalized_type` | varchar(30) | không | `''` |  |
| `user_id` | INTEGER | không | `0` | `users` |
| `notes` | TEXT | có |  |  |
| `created_on` | datetime | không |  |  |
| `private_notes` | boolean | không | `False` |  |
| `updated_on` | datetime | có |  |  |
| `updated_by_id` | INTEGER | có |  | `users` |

Index: (created_on); (journalized_id); (user_id); (journalized_id, journalized_type)

## `member_roles`

Nghiệp vụ: [03-projects.md](03-projects.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `member_id` | INTEGER | không |  | `members` |
| `role_id` | INTEGER | không |  | `roles` |
| `inherited_from` | INTEGER | có |  |  |

Index: (inherited_from); (role_id); (member_id)

## `members`

Nghiệp vụ: [03-projects.md](03-projects.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `user_id` | INTEGER | không | `0` | `users` |
| `project_id` | INTEGER | không | `0` | `projects` |
| `created_on` | datetime | có |  |  |
| `mail_notification` | boolean | không | `False` |  |

Index: **unique** (user_id, project_id); (project_id); (user_id)

## `messages`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `board_id` | INTEGER | không |  | `boards` |
| `parent_id` | INTEGER | có |  | `messages` |
| `subject` | varchar | không | `''` |  |
| `content` | TEXT | có |  |  |
| `author_id` | INTEGER | có |  | `users` |
| `replies_count` | INTEGER | không | `0` |  |
| `last_reply_id` | INTEGER | có |  | `messages` |
| `created_on` | datetime | không |  |  |
| `updated_on` | datetime | không |  |  |
| `locked` | boolean | có | `False` |  |
| `sticky` | INTEGER | có | `0` |  |

Index: (created_on); (author_id); (last_reply_id); (parent_id); (board_id)

## `news`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | có |  | `projects` |
| `title` | varchar(60) | không | `''` |  |
| `summary` | varchar(255) | có | `''` |  |
| `description` | TEXT | có |  |  |
| `author_id` | INTEGER | không | `0` | `users` |
| `created_on` | datetime | có |  |  |
| `comments_count` | INTEGER | không | `0` |  |

Index: (created_on); (author_id); (project_id)

## `non_working_dates`

Nghiệp vụ: [04-issues.md](04-issues.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `date` | date | không |  |  |
| `name` | varchar | có |  |  |

Index: **unique** (date)

## `oauth_access_grants`

Nghiệp vụ: [02-accounts.md](02-accounts.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `resource_owner_id` | INTEGER | không |  |  |
| `application_id` | INTEGER | không |  |  |
| `token` | varchar | không |  |  |
| `expires_in` | INTEGER | không |  |  |
| `redirect_uri` | TEXT | không |  |  |
| `created_at` | datetime(6) | không |  |  |
| `revoked_at` | datetime(6) | có |  |  |
| `scopes` | TEXT | có |  |  |
| `code_challenge` | varchar | có |  |  |
| `code_challenge_method` | varchar | có |  |  |

Index: **unique** (token); (application_id)

## `oauth_access_tokens`

Nghiệp vụ: [02-accounts.md](02-accounts.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `resource_owner_id` | INTEGER | có |  |  |
| `application_id` | INTEGER | có |  |  |
| `token` | varchar | không |  |  |
| `refresh_token` | varchar | có |  |  |
| `expires_in` | INTEGER | có |  |  |
| `revoked_at` | datetime(6) | có |  |  |
| `created_at` | datetime(6) | không |  |  |
| `scopes` | TEXT | có |  |  |
| `previous_refresh_token` | varchar | không | `''` |  |

Index: **unique** (refresh_token); (resource_owner_id); **unique** (token); (application_id)

## `oauth_applications`

Nghiệp vụ: [02-accounts.md](02-accounts.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `name` | varchar | không |  |  |
| `uid` | varchar | không |  |  |
| `secret` | varchar | không |  |  |
| `redirect_uri` | TEXT | không |  |  |
| `scopes` | TEXT | không |  |  |
| `confidential` | boolean | không | `True` |  |
| `created_at` | datetime(6) | không |  |  |
| `updated_at` | datetime(6) | không |  |  |

Index: **unique** (uid)

## `projects`

Nghiệp vụ: [03-projects.md](03-projects.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `name` | varchar | không | `''` |  |
| `description` | TEXT | có |  |  |
| `homepage` | varchar | có | `''` |  |
| `is_public` | boolean | không | `True` |  |
| `parent_id` | INTEGER | có |  | `projects` |
| `created_on` | datetime | có |  |  |
| `updated_on` | datetime | có |  |  |
| `identifier` | varchar | có |  |  |
| `status` | INTEGER | không | `1` |  |
| `lft` | INTEGER | có |  |  |
| `rgt` | INTEGER | có |  |  |
| `inherit_members` | boolean | không | `False` |  |
| `default_version_id` | INTEGER | có |  | `versions` |
| `default_assigned_to_id` | INTEGER | có |  | `users` |
| `default_issue_query_id` | INTEGER | có |  | `queries` |

Index: **unique** (identifier); (rgt); (lft)

## `projects_trackers`

Nghiệp vụ: [03-projects.md](03-projects.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `project_id` | INTEGER | không | `0` |  |
| `tracker_id` | INTEGER | không | `0` |  |

Index: **unique** (project_id, tracker_id); (project_id)

## `projects_webhooks`

Nghiệp vụ: [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không |  |  |
| `webhook_id` | INTEGER | không |  |  |

Index: (webhook_id); (project_id)

## `queries`

Nghiệp vụ: [06-queries-import-export.md](06-queries-import-export.md). *Loại*: `IssueQuery`, `ProjectAdminQuery`, `ProjectQuery`, `Query`, `TimeEntryQuery`, `UserQuery`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | có |  | `projects` |
| `name` | varchar | không | `''` |  |
| `filters` | TEXT | có |  |  |
| `user_id` | INTEGER | không | `0` | `users` |
| `column_names` | TEXT | có |  |  |
| `sort_criteria` | TEXT | có |  |  |
| `group_by` | varchar | có |  |  |
| `type` | varchar | có |  |  |
| `visibility` | INTEGER | có | `0` |  |
| `options` | TEXT | có |  |  |
| `description` | varchar | có |  |  |

Index: (user_id); (project_id)

## `queries_roles`

Nghiệp vụ: [06-queries-import-export.md](06-queries-import-export.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `query_id` | INTEGER | không |  |  |
| `role_id` | INTEGER | không |  |  |

Index: **unique** (query_id, role_id)

## `reactions`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `reactable_type` | varchar | không |  |  |
| `reactable_id` | INTEGER | không |  | `*` |
| `user_id` | INTEGER | không |  | `users` |
| `created_at` | datetime(6) | không |  |  |
| `updated_at` | datetime(6) | không |  |  |

Index: (reactable_type, reactable_id, id); **unique** (reactable_type, reactable_id, user_id); (user_id); (reactable_type, reactable_id)

## `repositories`

Nghiệp vụ: [11-repositories.md](11-repositories.md). *Loại*: `Repository`, `Repository::Bazaar`, `Repository::Cvs`, `Repository::Filesystem`, `Repository::Git`, `Repository::Mercurial`, `Repository::Subversion`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không | `0` | `projects` |
| `url` | varchar | không | `''` |  |
| `login` | varchar(60) | có | `''` |  |
| `password` | varchar | có | `''` |  |
| `root_url` | varchar(255) | có | `''` |  |
| `type` | varchar | có |  |  |
| `path_encoding` | varchar(64) | có |  |  |
| `log_encoding` | varchar(64) | có |  |  |
| `extra_info` | TEXT | có |  |  |
| `identifier` | varchar | có |  |  |
| `is_default` | boolean | có | `False` |  |
| `created_on` | datetime(6) | có |  |  |

Index: (project_id)

## `roles`

Nghiệp vụ: [01-authorization.md](01-authorization.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `name` | varchar(255) | có | `''` |  |
| `position` | INTEGER | có |  |  |
| `assignable` | boolean | có | `True` |  |
| `builtin` | INTEGER | không | `0` |  |
| `permissions` | TEXT | có |  |  |
| `issues_visibility` | varchar(30) | không | `default` |  |
| `users_visibility` | varchar(30) | không | `members_of_visible_projects` |  |
| `time_entries_visibility` | varchar(30) | không | `all` |  |
| `all_roles_managed` | boolean | không | `True` |  |
| `settings` | TEXT | có |  |  |
| `default_time_entry_activity_id` | INTEGER | có |  | `enumerations` |

## `roles_managed_roles`

Nghiệp vụ: [01-authorization.md](01-authorization.md). Bảng không có khóa chính.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `role_id` | INTEGER | không |  |  |
| `managed_role_id` | INTEGER | không |  |  |

Index: **unique** (role_id, managed_role_id)

## `settings`

Nghiệp vụ: [13-settings-system.md](13-settings-system.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `name` | varchar(255) | không | `''` |  |
| `value` | TEXT | có |  |  |
| `updated_on` | datetime(6) | có |  |  |

Index: (name)

## `time_entries`

Nghiệp vụ: [07-time-tracking.md](07-time-tracking.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không |  | `projects` |
| `user_id` | INTEGER | không |  | `users` |
| `issue_id` | INTEGER | có |  | `issues` |
| `hours` | float | không |  |  |
| `comments` | varchar(1024) | có |  |  |
| `activity_id` | INTEGER | không |  | `enumerations` |
| `spent_on` | date | không |  |  |
| `tyear` | INTEGER | không |  |  |
| `tmonth` | INTEGER | không |  |  |
| `tweek` | INTEGER | không |  |  |
| `created_on` | datetime | không |  |  |
| `updated_on` | datetime | không |  |  |
| `author_id` | INTEGER | có |  | `users` |

Index: (created_on); (user_id); (activity_id); (issue_id); (project_id)

## `tokens`

Nghiệp vụ: [02-accounts.md](02-accounts.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `user_id` | INTEGER | không | `0` | `users` |
| `action` | varchar(30) | không | `''` |  |
| `value` | varchar(40) | không | `''` |  |
| `created_on` | datetime | không |  |  |
| `updated_on` | datetime(6) | có |  |  |

Index: **unique** (value); (user_id)

## `trackers`

Nghiệp vụ: [04-issues.md](04-issues.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `name` | varchar(30) | không | `''` |  |
| `position` | INTEGER | có |  |  |
| `is_in_roadmap` | boolean | không | `True` |  |
| `fields_bits` | INTEGER | có | `0` |  |
| `default_status_id` | INTEGER | có |  | `issue_statuses` |
| `description` | varchar | có |  |  |
| `private_by_default` | boolean | không | `False` |  |

## `user_preferences`

Nghiệp vụ: [02-accounts.md](02-accounts.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `user_id` | INTEGER | không | `0` | `users` |
| `others` | TEXT | có |  |  |
| `hide_mail` | boolean | có | `True` |  |
| `time_zone` | varchar | có |  |  |

Index: (user_id)

## `users`

Nghiệp vụ: [02-accounts.md](02-accounts.md). *Loại*: `AnonymousUser`, `Group`, `GroupAnonymous`, `GroupBuiltin`, `GroupNonMember`, `Principal`, `User`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `login` | varchar | không | `''` |  |
| `hashed_password` | varchar(40) | không | `''` |  |
| `firstname` | varchar(30) | không | `''` |  |
| `lastname` | varchar(255) | không | `''` |  |
| `admin` | boolean | không | `False` |  |
| `status` | INTEGER | không | `1` |  |
| `last_login_on` | datetime | có |  |  |
| `language` | varchar(5) | có | `''` |  |
| `auth_source_id` | INTEGER | có |  | `auth_sources` |
| `created_on` | datetime | có |  |  |
| `updated_on` | datetime | có |  |  |
| `type` | varchar | có |  |  |
| `mail_notification` | varchar | không | `''` |  |
| `salt` | varchar(64) | có |  |  |
| `must_change_passwd` | boolean | không | `False` |  |
| `passwd_changed_on` | datetime | có |  |  |
| `twofa_scheme` | varchar | có |  |  |
| `twofa_totp_key` | varchar | có |  |  |
| `twofa_totp_last_used_at` | INTEGER | có |  |  |
| `twofa_required` | boolean | có | `False` |  |
| `avatar_id` | INTEGER | có |  | `attachments` |

Index: (login); ((lower(login))); (type); (auth_source_id); (id, type)

## `versions`

Nghiệp vụ: [03-projects.md](03-projects.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không | `0` | `projects` |
| `name` | varchar | có |  |  |
| `description` | varchar | có | `''` |  |
| `effective_date` | date | có |  |  |
| `created_on` | datetime | có |  |  |
| `updated_on` | datetime | có |  |  |
| `wiki_page_title` | varchar | có |  |  |
| `status` | varchar | có | `open` |  |
| `sharing` | varchar | không | `none` |  |

Index: (sharing); (project_id)

## `watchers`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `watchable_type` | varchar | không | `''` |  |
| `watchable_id` | INTEGER | không | `0` | `*` |
| `user_id` | INTEGER | có |  | `users` |

Index: (watchable_id, watchable_type); (user_id); (user_id, watchable_type)

## `webhooks`

Nghiệp vụ: [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `url` | varchar(2000) | không |  |  |
| `secret` | varchar | có |  |  |
| `events` | TEXT | có |  |  |
| `user_id` | INTEGER | không |  | `users` |
| `active` | boolean | không | `False` |  |
| `created_at` | datetime(6) | không |  |  |
| `updated_at` | datetime(6) | không |  |  |

Index: (active); (user_id)

## `wiki_content_versions`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `wiki_content_id` | INTEGER | không |  |  |
| `page_id` | INTEGER | không |  | `wiki_pages` |
| `author_id` | INTEGER | có |  | `users` |
| `data` | BLOB | có |  |  |
| `compression` | varchar(6) | có | `''` |  |
| `comments` | varchar(1024) | có | `''` |  |
| `updated_on` | datetime | không |  |  |
| `version` | INTEGER | không |  |  |

Index: (updated_on); (wiki_content_id)

## `wiki_contents`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `page_id` | INTEGER | không |  | `wiki_pages` |
| `author_id` | INTEGER | có |  | `users` |
| `text` | TEXT | có |  |  |
| `comments` | varchar(1024) | có | `''` |  |
| `updated_on` | datetime | không |  |  |
| `version` | INTEGER | không |  |  |

Index: (author_id); (page_id)

## `wiki_pages`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `wiki_id` | INTEGER | không |  | `wikis` |
| `title` | varchar(255) | không |  |  |
| `created_on` | datetime | không |  |  |
| `protected` | boolean | không | `False` |  |
| `parent_id` | INTEGER | có |  | `wiki_pages` |

Index: (parent_id); (wiki_id); (wiki_id, title)

## `wiki_redirects`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `wiki_id` | INTEGER | không |  | `wikis` |
| `title` | varchar | có |  |  |
| `redirects_to` | varchar | có |  |  |
| `created_on` | datetime | không |  |  |
| `redirects_to_wiki_id` | INTEGER | không |  |  |

Index: (wiki_id); (wiki_id, title)

## `wikis`

Nghiệp vụ: [09-content-collaboration.md](09-content-collaboration.md).

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `project_id` | INTEGER | không |  | `projects` |
| `start_page` | varchar(255) | không |  |  |
| `status` | INTEGER | không | `1` |  |

Index: (project_id)

## `workflows`

Nghiệp vụ: [04-issues.md](04-issues.md). *Loại*: `WorkflowPermission`, `WorkflowRule`, `WorkflowTransition`.

| Cột | Kiểu | Null | Mặc định | Tham chiếu |
|---|---|---|---|---|
| `id` | INTEGER | không |  |  |
| `tracker_id` | INTEGER | không | `0` | `trackers` |
| `old_status_id` | INTEGER | không | `0` | `issue_statuses` |
| `new_status_id` | INTEGER | không | `0` | `issue_statuses` |
| `role_id` | INTEGER | không | `0` | `roles` |
| `assignee` | boolean | không | `False` |  |
| `author` | boolean | không | `False` |  |
| `type` | varchar(30) | có |  |  |
| `field_name` | varchar(30) | có |  |  |
| `rule` | varchar(30) | có |  |  |

Index: (tracker_id); (new_status_id); (role_id); (old_status_id); (role_id, tracker_id, old_status_id)
