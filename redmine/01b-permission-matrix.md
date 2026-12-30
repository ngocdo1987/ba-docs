# 01b. Ma trận permission

Sinh tự động từ ứng dụng đang chạy (định nghĩa tại `lib/redmine/preparation.rb`), kèm quyền mặc định sau khi nạp dữ liệu mặc định (`lib/redmine/default_data/loader.rb`). Cách đánh giá quyền xem [01-authorization.md](01-authorization.md).

Chú giải: **Cấp cho**: `mọi role` là permission public, luôn có; `đã đăng nhập` không cấp được cho Anonymous; `thành viên` không cấp được cho Anonymous và Non member; trống là cấp được cho mọi role. **Đọc**: vẫn dùng được khi dự án đã đóng.

## Không thuộc module nào

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_project` | Xem dự án | mọi role | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `search_project` | Tìm kiếm trong dự án | mọi role | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `add_project` | Tạo dự án gốc | đã đăng nhập |  | ✓ |  |  |  |  |
| `edit_project` | Sửa thông tin dự án | thành viên |  | ✓ |  |  |  |  |
| `close_project` | Đóng và mở lại dự án | thành viên | ✓ | ✓ |  |  |  |  |
| `delete_project` | Xóa dự án | thành viên | ✓ | ✓ |  |  |  |  |
| `select_project_publicity` | Đặt dự án công khai hoặc riêng tư | thành viên |  | ✓ |  |  |  |  |
| `select_project_modules` | Bật/tắt module của dự án | thành viên |  | ✓ |  |  |  |  |
| `view_members` | Xem danh sách thành viên | mọi role | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `manage_members` | Quản lý thành viên | thành viên |  | ✓ |  |  |  |  |
| `manage_versions` | Quản lý version | thành viên |  | ✓ | ✓ |  |  |  |
| `add_subprojects` | Tạo dự án con | thành viên |  | ✓ |  |  |  |  |
| `manage_public_queries` | Tạo và sửa truy vấn dùng chung | thành viên |  | ✓ |  |  |  |  |
| `save_queries` | Lưu truy vấn cá nhân | đã đăng nhập |  | ✓ | ✓ | ✓ | ✓ |  |
| `use_webhooks` | Dùng webhook | thành viên |  | ✓ |  |  |  |  |

## Module `issue_tracking`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_issues` | Xem issue |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `add_issues` | Tạo issue |  |  | ✓ | ✓ | ✓ | ✓ |  |
| `edit_issues` | Sửa mọi issue |  |  | ✓ | ✓ |  |  |  |
| `edit_own_issues` | Sửa issue do mình tạo |  |  | ✓ |  |  |  |  |
| `copy_issues` | Sao chép issue |  |  | ✓ |  |  |  |  |
| `manage_issue_relations` | Quản lý quan hệ giữa các issue |  |  | ✓ | ✓ |  |  |  |
| `manage_subtasks` | Quản lý issue con |  |  | ✓ | ✓ |  |  |  |
| `set_issues_private` | Đặt issue bất kỳ là riêng tư hoặc công khai |  |  | ✓ |  |  |  |  |
| `set_own_issues_private` | Đặt issue của mình là riêng tư hoặc công khai | đã đăng nhập |  | ✓ |  |  |  |  |
| `add_issue_notes` | Thêm ghi chú vào issue |  |  | ✓ | ✓ | ✓ | ✓ |  |
| `edit_issue_notes` | Sửa mọi ghi chú | đã đăng nhập |  | ✓ |  |  |  |  |
| `edit_own_issue_notes` | Sửa ghi chú của mình | đã đăng nhập |  | ✓ |  |  |  |  |
| `view_private_notes` | Xem ghi chú riêng tư | thành viên | ✓ | ✓ | ✓ |  |  |  |
| `set_notes_private` | Đặt ghi chú là riêng tư | thành viên |  | ✓ | ✓ |  |  |  |
| `delete_issues` | Xóa issue | thành viên |  | ✓ |  |  |  |  |
| `view_issue_watchers` | Xem người theo dõi issue |  | ✓ | ✓ |  |  |  |  |
| `add_issue_watchers` | Thêm người theo dõi issue |  |  | ✓ |  |  |  |  |
| `delete_issue_watchers` | Gỡ người theo dõi issue |  |  | ✓ |  |  |  |  |
| `export_issues` | Xuất danh sách issue |  | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| `import_issues` | Nhập issue từ CSV |  |  | ✓ |  |  |  |  |
| `manage_categories` | Quản lý category của issue | thành viên |  | ✓ | ✓ |  |  |  |

## Module `time_tracking`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_time_entries` | Xem thời gian đã ghi |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `log_time` | Ghi thời gian | đã đăng nhập |  | ✓ | ✓ | ✓ |  |  |
| `edit_time_entries` | Sửa mọi time entry | thành viên |  | ✓ |  |  |  |  |
| `edit_own_time_entries` | Sửa time entry của mình | đã đăng nhập |  | ✓ |  |  |  |  |
| `manage_project_activities` | Quản lý activity riêng của dự án | thành viên |  | ✓ |  |  |  |  |
| `log_time_for_other_users` | Ghi thời gian thay người khác |  |  | ✓ |  |  |  |  |
| `export_time_entries` | Xuất danh sách time entry |  | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| `import_time_entries` | Nhập time entry từ CSV |  |  | ✓ |  |  |  |  |

## Module `news`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_news` | Xem tin |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `manage_news` | Quản lý tin | thành viên |  | ✓ |  |  |  |  |
| `comment_news` | Bình luận tin |  |  | ✓ | ✓ | ✓ | ✓ |  |

## Module `documents`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_documents` | Xem tài liệu |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `add_documents` | Thêm tài liệu | đã đăng nhập |  | ✓ |  |  |  |  |
| `edit_documents` | Sửa tài liệu | đã đăng nhập |  | ✓ |  |  |  |  |
| `delete_documents` | Xóa tài liệu | đã đăng nhập |  | ✓ |  |  |  |  |

## Module `files`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_files` | Xem trang Files |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `manage_files` | Quản lý trang Files | đã đăng nhập |  | ✓ | ✓ |  |  |  |

## Module `wiki`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_wiki_pages` | Xem wiki |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `view_wiki_edits` | Xem lịch sử wiki |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `export_wiki_pages` | Xuất trang wiki |  | ✓ | ✓ |  |  |  |  |
| `edit_wiki_pages` | Sửa trang wiki |  |  | ✓ | ✓ |  |  |  |
| `rename_wiki_pages` | Đổi tên trang wiki | thành viên |  | ✓ |  |  |  |  |
| `delete_wiki_pages` | Xóa trang wiki | thành viên |  | ✓ | ✓ |  |  |  |
| `delete_wiki_pages_attachments` | Xóa file đính kèm của wiki |  |  | ✓ |  |  |  |  |
| `view_wiki_page_watchers` | Xem người theo dõi trang wiki |  | ✓ | ✓ |  |  |  |  |
| `add_wiki_page_watchers` | Thêm người theo dõi trang wiki |  |  | ✓ |  |  |  |  |
| `delete_wiki_page_watchers` | Gỡ người theo dõi trang wiki |  |  | ✓ |  |  |  |  |
| `protect_wiki_pages` | Khóa/mở khóa trang wiki | thành viên |  | ✓ |  |  |  |  |
| `manage_wiki` | Quản lý wiki (đổi trang đầu, xóa wiki) | thành viên |  | ✓ |  |  |  |  |

## Module `repository`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_changesets` | Xem changeset |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `browse_repository` | Duyệt nội dung repository |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `commit_access` | Quyền ghi vào repository |  |  | ✓ | ✓ |  |  |  |
| `manage_related_issues` | Gắn/gỡ issue liên quan đến changeset |  |  | ✓ | ✓ |  |  |  |
| `manage_repository` | Quản lý repository | thành viên |  | ✓ |  |  |  |  |

## Module `boards`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_messages` | Xem bài viết trên diễn đàn |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `add_messages` | Gửi bài viết |  |  | ✓ | ✓ | ✓ | ✓ |  |
| `edit_messages` | Sửa mọi bài viết | thành viên |  | ✓ |  |  |  |  |
| `edit_own_messages` | Sửa bài viết của mình | đã đăng nhập |  | ✓ | ✓ | ✓ |  |  |
| `delete_messages` | Xóa mọi bài viết | thành viên |  | ✓ |  |  |  |  |
| `delete_own_messages` | Xóa bài viết của mình | đã đăng nhập |  | ✓ |  |  |  |  |
| `view_message_watchers` | Xem người theo dõi bài viết |  | ✓ | ✓ |  |  |  |  |
| `add_message_watchers` | Thêm người theo dõi bài viết |  |  | ✓ |  |  |  |  |
| `delete_message_watchers` | Gỡ người theo dõi bài viết |  |  | ✓ |  |  |  |  |
| `manage_boards` | Quản lý diễn đàn | thành viên |  | ✓ |  |  |  |  |

## Module `calendar`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_calendar` | Xem lịch |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Module `gantt`

| Permission | Ý nghĩa | Cấp cho | Đọc | Manager | Developer | Reporter | Non member | Anonymous |
|---|---|---|---|---|---|---|---|---|
| `view_gantt` | Xem biểu đồ Gantt |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Mức nhìn thấy mặc định của role

| Role | `issues_visibility` | `time_entries_visibility` | `users_visibility` | `assignable` | `all_roles_managed` |
|---|---|---|---|---|---|
| Manager | `all` | `all` | `all` | true | true |
| Developer | `default` | `all` | `members_of_visible_projects` | true | true |
| Reporter | `default` | `all` | `members_of_visible_projects` | true | true |
| Non member | `default` | `all` | `members_of_visible_projects` | true | true |
| Anonymous | `default` | `all` | `members_of_visible_projects` | true | true |

## Permission mở những chức năng nào

Tên dạng `controller/action` của hệ thống cũ, dùng để đối chiếu với tài liệu module. Một action được phép khi người dùng có ít nhất một permission chứa nó. Permission không có action nào được kiểm tra trực tiếp bằng tên trong nghiệp vụ.

| Permission | Chức năng |
|---|---|
| `view_project` | `projects/show`, `projects/bookmark`, `activities/index` |
| `search_project` | `search/index` |
| `add_project` | `projects/new`, `projects/create` |
| `edit_project` | `projects/settings`, `projects/edit`, `projects/update` |
| `close_project` | `projects/close`, `projects/reopen` |
| `delete_project` | `projects/destroy` |
| `select_project_publicity` | (kiểm tra bằng tên) |
| `select_project_modules` | `projects/modules` |
| `view_members` | `members/index`, `members/show` |
| `manage_members` | `projects/settings`, `members/index`, `members/show`, `members/new`, `members/create`, `members/edit`, `members/update`, `members/destroy`, `members/autocomplete` |
| `manage_versions` | `projects/settings`, `versions/new`, `versions/create`, `versions/edit`, `versions/update`, `versions/close_completed`, `versions/destroy` |
| `add_subprojects` | `projects/new`, `projects/create` |
| `manage_public_queries` | `queries/new`, `queries/create`, `queries/edit`, `queries/update`, `queries/destroy` |
| `save_queries` | `queries/new`, `queries/create`, `queries/edit`, `queries/update`, `queries/destroy` |
| `use_webhooks` | (kiểm tra bằng tên) |
| `view_issues` | `issues/index`, `issues/show`, `issues/issue_tab`, `auto_complete/issues`, `context_menus/issues`, `versions/index`, `versions/show`, `versions/status_by`, `issue_categories/index`, `issue_categories/show`, `journals/index`, `journals/diff`, `queries/index`, `reports/issue_report`, `reports/issue_report_details` |
| `add_issues` | `issues/new`, `issues/create`, `attachments/upload` |
| `edit_issues` | `issues/edit`, `issues/update`, `issues/bulk_edit`, `issues/bulk_update`, `journals/new`, `attachments/upload` |
| `edit_own_issues` | `issues/edit`, `issues/update`, `issues/bulk_edit`, `issues/bulk_update`, `journals/new`, `attachments/upload` |
| `copy_issues` | `issues/new`, `issues/create`, `issues/bulk_edit`, `issues/bulk_update`, `attachments/upload` |
| `manage_issue_relations` | `issue_relations/index`, `issue_relations/show`, `issue_relations/create`, `issue_relations/destroy` |
| `manage_subtasks` | (kiểm tra bằng tên) |
| `set_issues_private` | (kiểm tra bằng tên) |
| `set_own_issues_private` | (kiểm tra bằng tên) |
| `add_issue_notes` | `issues/edit`, `issues/update`, `journals/new`, `attachments/upload` |
| `edit_issue_notes` | `journals/edit`, `journals/update` |
| `edit_own_issue_notes` | `journals/edit`, `journals/update` |
| `view_private_notes` | (kiểm tra bằng tên) |
| `set_notes_private` | (kiểm tra bằng tên) |
| `delete_issues` | `issues/destroy` |
| `view_issue_watchers` | (kiểm tra bằng tên) |
| `add_issue_watchers` | `watchers/new`, `watchers/create`, `watchers/append`, `watchers/autocomplete_for_user`, `watchers/autocomplete_for_mention` |
| `delete_issue_watchers` | `watchers/destroy` |
| `export_issues` | (kiểm tra bằng tên) |
| `import_issues` | (kiểm tra bằng tên) |
| `manage_categories` | `projects/settings`, `issue_categories/index`, `issue_categories/show`, `issue_categories/new`, `issue_categories/create`, `issue_categories/edit`, `issue_categories/update`, `issue_categories/destroy` |
| `view_time_entries` | `timelog/index`, `timelog/report`, `timelog/show` |
| `log_time` | `timelog/new`, `timelog/create` |
| `edit_time_entries` | `timelog/edit`, `timelog/update`, `timelog/destroy`, `timelog/bulk_edit`, `timelog/bulk_update` |
| `edit_own_time_entries` | `timelog/edit`, `timelog/update`, `timelog/destroy`, `timelog/bulk_edit`, `timelog/bulk_update` |
| `manage_project_activities` | `projects/settings`, `project_enumerations/update`, `project_enumerations/destroy` |
| `log_time_for_other_users` | `require/member` |
| `export_time_entries` | (kiểm tra bằng tên) |
| `import_time_entries` | (kiểm tra bằng tên) |
| `view_news` | `news/index`, `news/show` |
| `manage_news` | `news/new`, `news/create`, `news/edit`, `news/update`, `news/destroy`, `comments/destroy`, `attachments/upload` |
| `comment_news` | `comments/create` |
| `view_documents` | `documents/index`, `documents/show`, `documents/download` |
| `add_documents` | `documents/new`, `documents/create`, `documents/add_attachment`, `attachments/upload` |
| `edit_documents` | `documents/edit`, `documents/update`, `documents/add_attachment`, `attachments/upload` |
| `delete_documents` | `documents/destroy` |
| `view_files` | `files/index`, `versions/download` |
| `manage_files` | `files/new`, `files/create`, `attachments/upload` |
| `view_wiki_pages` | `wiki/index`, `wiki/show`, `wiki/special`, `wiki/date_index`, `auto_complete/wiki_pages` |
| `view_wiki_edits` | `wiki/history`, `wiki/diff`, `wiki/annotate` |
| `export_wiki_pages` | `wiki/export` |
| `edit_wiki_pages` | `wiki/new`, `wiki/edit`, `wiki/update`, `wiki/preview`, `wiki/add_attachment`, `attachments/upload` |
| `rename_wiki_pages` | `wiki/rename` |
| `delete_wiki_pages` | `wiki/destroy`, `wiki/destroy_version` |
| `delete_wiki_pages_attachments` | (kiểm tra bằng tên) |
| `view_wiki_page_watchers` | (kiểm tra bằng tên) |
| `add_wiki_page_watchers` | `watchers/new`, `watchers/create`, `watchers/autocomplete_for_user`, `watchers/autocomplete_for_mention` |
| `delete_wiki_page_watchers` | `watchers/destroy` |
| `protect_wiki_pages` | `wiki/protect` |
| `manage_wiki` | `wikis/destroy`, `wiki/rename` |
| `view_changesets` | `repositories/show`, `repositories/revisions`, `repositories/revision` |
| `browse_repository` | `repositories/show`, `repositories/browse`, `repositories/entry`, `repositories/raw`, `repositories/annotate`, `repositories/changes`, `repositories/diff`, `repositories/stats`, `repositories/graph` |
| `commit_access` | (kiểm tra bằng tên) |
| `manage_related_issues` | `repositories/add_related_issue`, `repositories/remove_related_issue` |
| `manage_repository` | `projects/settings`, `repositories/new`, `repositories/create`, `repositories/edit`, `repositories/update`, `repositories/committers`, `repositories/destroy`, `repositories/fetch_changesets` |
| `view_messages` | `boards/index`, `boards/show`, `messages/show` |
| `add_messages` | `messages/new`, `messages/reply`, `messages/quote`, `attachments/upload` |
| `edit_messages` | `messages/edit`, `attachments/upload` |
| `edit_own_messages` | `messages/edit`, `attachments/upload` |
| `delete_messages` | `messages/destroy` |
| `delete_own_messages` | `messages/destroy` |
| `view_message_watchers` | (kiểm tra bằng tên) |
| `add_message_watchers` | `watchers/new`, `watchers/create`, `watchers/autocomplete_for_user`, `watchers/autocomplete_for_mention` |
| `delete_message_watchers` | `watchers/destroy` |
| `manage_boards` | `projects/settings`, `boards/new`, `boards/create`, `boards/edit`, `boards/update`, `boards/destroy` |
| `view_calendar` | `calendars/show`, `calendars/update` |
| `view_gantt` | `gantts/show`, `gantts/update` |

## Chức năng không dùng permission

| Điều kiện | Controller |
|---|---|
| Chỉ admin | `admin`, `auth_sources`, `custom_fields`, `custom_field_enumerations`, `groups` (trừ `show`), `non_working_dates`, `principal_memberships`, `roles` (trừ đọc qua API), `settings`, `trackers`/`issue_statuses`/`enumerations` (trừ `index` qua API), `users` (trừ `show`), `workflows`, `projects/copy`, `projects/archive`, `projects/unarchive`, `projects/bulk_destroy`, `oauth2_applications` |
| Đã đăng nhập | `my`, `twofa`, `twofa_backup_codes`, `reactions`, `watchers/watch`, `watchers/unwatch`, `webhooks` (cộng thêm `use_webhooks`) |
| Chính chủ hoặc admin | `email_addresses`, `avatars` (sửa) |
| Khóa API riêng, không theo người dùng | `mail_handler`, `sys` |
| Công khai | `account`, `welcome/robots`, `favicons`, `help` |
| Theo đối tượng đang thao tác, kiểm tra ngay trong nghiệp vụ | `attachments`, `imports`, `queries`, `previews`, `auto_completes`, `context_menus/issues`, `context_menus/time_entries` (các context menu còn lại chỉ admin) |
