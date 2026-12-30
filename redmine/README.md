# Đặc tả nghiệp vụ Redmine

Bộ tài liệu này mô tả toàn bộ nghiệp vụ và luồng xử lý của Redmine `7.0.4.devel` (commit `fa1aa8c1d`), viết để một coding agent **không cần đọc source Ruby** vẫn xây lại được hệ thống có cùng hành vi bằng ngôn ngữ khác.

Quy mô: **2193 business rule** có mã và nguồn, **103 sơ đồ** Mermaid, 59 bảng dữ liệu, 82 permission, 122 setting. Không còn mục nào mang nhãn `[CHƯA RÕ]`.

## Cách dùng

1. Đọc [CONVENTIONS.md](CONVENTIONS.md) để hiểu mã rule và các nhãn `[QUIRK]`, `[RAILS]`, `[CHƯA RÕ]`.
2. Đọc file này để nắm toàn cảnh, rồi [01-authorization.md](01-authorization.md) vì mọi module đều dựa vào đó.
3. Xây theo thứ tự ở mục [Thứ tự xây dựng](#thứ-tự-xây-dựng). Mỗi lần chỉ nạp file của module đang làm cộng với 01 và 14.
4. Đặt tên test theo mã rule (ví dụ `BR_ISS_042_...`) để đối chiếu được độ phủ.

## Danh mục tài liệu

| Tài liệu | Nội dung | Rule | Sơ đồ |
|---|---|---|---|
| [01-authorization.md](01-authorization.md) | Phân quyền và khả năng nhìn thấy dữ liệu | 65 | 3 |
| [01b-permission-matrix.md](01b-permission-matrix.md) | Bảng 82 permission và quyền mặc định của 5 role |  |  |
| [02-accounts.md](02-accounts.md) | Tài khoản, đăng nhập, 2FA, nhóm, LDAP, OAuth, sudo mode | 257 | 10 |
| [03-projects.md](03-projects.md) | Dự án, thành viên, version, category, enumeration, dữ liệu mặc định | 151 | 10 |
| [04-issues.md](04-issues.md) | Issue, tracker, workflow, quan hệ, issue con, journal | 343 | 16 |
| [05-custom-fields.md](05-custom-fields.md) | Trường tùy biến, từng kiểu dữ liệu | 140 | 5 |
| [06-queries-import-export.md](06-queries-import-export.md) | Bộ lọc, toán tử, truy vấn lưu sẵn, import, export | 251 | 9 |
| [07-time-tracking.md](07-time-tracking.md) | Ghi thời gian, báo cáo | 121 | 6 |
| [08-planning-activity-search.md](08-planning-activity-search.md) | Gantt, lịch, roadmap, activity, tìm kiếm, menu | 111 | 3 |
| [09-content-collaboration.md](09-content-collaboration.md) | Wiki, tin, tài liệu, file, diễn đàn, watcher, reaction | 184 | 13 |
| [09b-text-formatting.md](09b-text-formatting.md) | CommonMark, Textile, cú pháp link, macro | 69 | 2 |
| [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) | Email ra, email vào, nhắc hạn, webhook | 208 | 10 |
| [11-repositories.md](11-repositories.md) | Repository, changeset, từ khóa trong commit | 118 | 8 |
| [12-rest-api.md](12-rest-api.md) | Hợp đồng REST API | 155 | 4 |
| [13-settings-system.md](13-settings-system.md) | 122 setting, cấu hình tĩnh, tác vụ, plugin | 20 | 1 |
| [14-data-dictionary.md](14-data-dictionary.md) | 59 bảng, cột, index |  |  |

## Hệ thống làm gì

Redmine là hệ thống quản lý dự án nhiều dự án trên một máy chủ. Mỗi dự án có thành viên với role riêng, và bật/tắt từng nhóm chức năng: theo dõi issue, ghi thời gian, wiki, diễn đàn, tin tức, tài liệu, file, repository mã nguồn, lịch và Gantt.

### Tác nhân

| Tác nhân | Làm gì |
|---|---|
| Khách ẩn danh | Xem dự án công khai theo quyền của role Anonymous, đăng ký, đăng nhập |
| Người dùng không phải thành viên | Thao tác trên dự án công khai theo quyền của role Non member |
| Thành viên dự án | Thao tác theo các role được gán trong dự án đó |
| Admin | Quản trị toàn hệ thống |
| Ứng dụng ngoài | Gọi REST API bằng API key, Basic hoặc OAuth 2 |
| Máy chủ email | Nhận thông báo, chuyển email đến thành issue và phản hồi |
| Hệ thống SCM | Cung cấp lịch sử commit, có thể cập nhật issue qua nội dung commit |
| LDAP | Xác thực và tự tạo tài khoản |
| Bộ lập lịch | Chạy tác vụ định kỳ |

```mermaid
flowchart LR
    U["Người dùng (trình duyệt)"] --> R
    C["Ứng dụng ngoài"] -- "REST API, OAuth 2" --> R
    MI["Hộp thư IMAP/POP3"] -- "email đến" --> R
    CR["Cron"] -- "tác vụ định kỳ" --> R
    R(["Redmine"]) --> DB[("CSDL quan hệ")]
    R --> FS[("Kho file đính kèm")]
    R -- "SMTP" --> MO["Người nhận email"]
    R -- "HTTP POST có chữ ký" --> W["Webhook bên ngoài"]
    R -- "xác thực" --> L["LDAP"]
    R -- "đọc lịch sử" --> S["Git, SVN, Hg, CVS, Bzr"]
```

### Quan hệ giữa các module

```mermaid
flowchart TD
    ACC["02 Tài khoản"] --> AUTH["01 Phân quyền"]
    PRJ["03 Dự án, thành viên"] --> AUTH
    AUTH --> ISS["04 Issue, workflow"]
    PRJ --> ISS
    CF["05 Custom field"] --> ISS
    ISS --> TIME["07 Ghi thời gian"]
    AUTH --> CNT["09 Wiki, diễn đàn, file"]
    QRY["06 Truy vấn, import, export"] --> ISS
    QRY --> TIME
    ISS --> VIEW["08 Gantt, lịch, activity, search"]
    CNT --> VIEW
    SCM["11 Repository"] -- "commit cập nhật issue" --> ISS
    ISS --> NTF["10 Email, webhook"]
    CNT --> NTF
    NTF -- "email đến tạo issue" --> ISS
    API["12 REST API"] --> ISS
```

### Mô hình dữ liệu lõi

```mermaid
erDiagram
    PROJECTS ||--o{ PROJECTS : "parent_id"
    PROJECTS ||--o{ ISSUES : "project_id"
    PROJECTS ||--o{ VERSIONS : "project_id"
    PROJECTS ||--o{ MEMBERS : "project_id"
    USERS ||--o{ MEMBERS : "user_id"
    MEMBERS ||--|{ MEMBER_ROLES : "member_id"
    ROLES ||--o{ MEMBER_ROLES : "role_id"
    TRACKERS ||--o{ ISSUES : "tracker_id"
    ISSUE_STATUSES ||--o{ ISSUES : "status_id"
    VERSIONS |o--o{ ISSUES : "fixed_version_id"
    ISSUES ||--o{ ISSUES : "parent_id"
    ISSUES ||--o{ JOURNALS : "journalized_id"
    JOURNALS ||--o{ JOURNAL_DETAILS : "journal_id"
    ISSUES |o--o{ TIME_ENTRIES : "issue_id"
    PROJECTS ||--o{ TIME_ENTRIES : "project_id"
    TRACKERS ||--o{ WORKFLOWS : "tracker_id"
    ROLES ||--o{ WORKFLOWS : "role_id"
```

## Nguyên tắc xuyên suốt

Các nguyên tắc này áp dụng ở mọi module và dễ bị bỏ sót khi viết lại:

1. **Người dùng hiện tại là đầu vào của nghiệp vụ.** Nhiều validation, giá trị mặc định và danh sách lựa chọn phụ thuộc vào người đang thao tác. Tác vụ nền phải đặt đúng người này trước khi chạy.
2. **Thuộc tính không được phép sửa thì bị bỏ qua im lặng**, không báo lỗi. Tập thuộc tính sửa được tùy bản ghi, quyền và workflow. API cũng vậy.
3. **Lọc quyền ngay trong truy vấn.** Danh sách, tổng, đếm, tìm kiếm, feed, email và API dùng cùng điều kiện nhìn thấy, xem [01-authorization.md](01-authorization.md).
4. **Dự án đóng là chỉ đọc, dự án lưu trữ là vô hình**, kể cả với admin.
5. **Toàn vẹn dữ liệu nằm ở nghiệp vụ, không ở DB.** Khi thiết kế mới có thể thêm khóa ngoại, nhưng phải giữ đúng quy tắc xóa, gán lại hoặc bỏ trống của từng module.
6. **Xóa người dùng không xóa nội dung họ tạo**: chuyển sang người ẩn danh.
7. **Cây dự án và cây issue** dùng nested set (`lft`, `rgt`). Có thể thay bằng cấu trúc khác, miễn giữ được truy vấn tổ tiên/con cháu và thứ tự sắp xếp.
8. **Email và webhook chỉ gửi sau khi giao dịch đã commit**, và lọc lại quyền của từng người nhận tại thời điểm gửi.
9. **Danh sách có `position`** (role, tracker, status, custom field, enumeration, board...): đánh số từ 1 trong phạm vi của nó; thêm mới vào cuối; di chuyển thì dồn các phần tử ở giữa; xóa thì dồn lên (`lib/redmine/acts/positioned.rb`).

## Thứ tự xây dựng

| Đợt | Nội dung | Tài liệu | Điều kiện hoàn thành |
|---|---|---|---|
| 1 | Schema, setting, người dùng, phiên đăng nhập | 14, 13, 02 | Đăng nhập, đăng ký, quên mật khẩu chạy được |
| 2 | Phân quyền, dự án, thành viên, module | 01, 01b, 03 | Mọi kịch bản nghiệm thu của 01 qua |
| 3 | Tracker, status, workflow, issue, journal | 04 | Tạo, sửa, chuyển trạng thái, issue con, quan hệ |
| 4 | Custom field | 05 | Áp dụng cho issue trước, rồi các loại khác |
| 5 | Truy vấn, danh sách, export | 06 (phần query) | Mọi toán tử lọc có test |
| 6 | File đính kèm, watcher, email ra | 09 (phần chung), 10 | Tính đúng người nhận |
| 7 | Ghi thời gian, báo cáo | 07 | |
| 8 | Wiki, tin, tài liệu, diễn đàn, định dạng văn bản | 09 | |
| 9 | Gantt, lịch, roadmap, activity, search | 08 | |
| 10 | REST API | 12 | Làm dần cùng từng module nếu client cũ cần tương thích |
| 11 | Repository, email vào, webhook, import | 11, 10, 06 | |
| 12 | 2FA, LDAP, OAuth, sudo mode | 02 | |

Đợt 1 đến 6 tạo thành bản dùng được tối thiểu.

## Quyết định cần chốt trước khi code

| Câu hỏi | Vì sao quan trọng |
|---|---|
| Có dùng lại CSDL Redmine đang chạy không? | Nếu có, phải giữ nguyên schema, định dạng tuần tự hóa (YAML trong `roles.permissions`, `settings.value`, `queries.filters`...) và cách băm mật khẩu cũ |
| Có cần client REST API cũ chạy tiếp không? | Quyết định có phải giữ các `[QUIRK]` ở tài liệu 12 |
| Giữ hay sửa các `[QUIRK]`? | Mặc định nên giữ, rồi sửa có chủ đích |
| Có cần plugin, CVS/Bazaar, Textile không? | Đây là các phần tốn công mà ít dùng |
| Giấy phép | Redmine phát hành theo GPL v2 trở lên (`doc/COPYING`). Nếu sản phẩm mới không định dùng GPL, nên hỏi người phụ trách pháp lý trước khi phân phối |

## Lỗi có sẵn, không nên sao chép

Các lỗi bảo mật và phân quyền tập trung ở mục "Lỗ hổng phân quyền có sẵn" trong [01-authorization.md](01-authorization.md#7-tác-động-phụ). Ngoài ra nên quyết định sớm về các lỗi ảnh hưởng dữ liệu hoặc độ ổn định sau:

| Lỗi | Rule |
|---|---|
| Hai issue đánh dấu trùng lẫn nhau: đóng một cái gây đệ quy vô hạn | BR-ISS-355 |
| Cập nhật issue qua API với `status_id` không được phép: bị bỏ qua nhưng vẫn báo thành công | BR-ISS-046 |
| % hoàn thành của issue cha phụ thuộc người đang thao tác nhìn thấy issue con nào | BR-ISS-260 |
| Hai người cùng tạo một trang wiki: người sau ghi đè người trước, không báo xung đột | BR-CNT-034 |
| Trả lời diễn đàn thất bại vẫn báo thành công, mất nội dung | BR-CNT-173 |
| Lọc theo ngày lệch một ngày khi múi giờ người dùng ở phía tây máy chủ | BR-QRY-143 |
| Truy vấn không hợp lệ trên time entry, dự án qua API trả về toàn bộ thay vì báo lỗi | BR-QRY-089 |
| Giới hạn giờ mỗi ngày bị bỏ qua khi chỉ đổi ngày hoặc người | BR-TIME-008 |
| Báo cáo thời gian quá 100 kỳ bị cắt tổng, không cảnh báo | BR-TIME-116 |
| Webhook gửi lỗi không được gửi lại | BR-NTF-268 |

## Độ tin cậy

- Schema và ma trận permission được trích từ ứng dụng chạy thật. Tên, kiểu và mặc định của 122 setting đã được đối chiếu tự động với `config/settings.yml`.
- Mỗi rule trỏ về file và dòng trong source. Mọi tham chiếu đã được kiểm tra tồn tại; nội dung được đối chiếu theo mẫu, không phải toàn bộ.
- Nhiều hành vi khó đã được chạy thử trên SQLite. Các phần **chỉ đọc từ code**, chưa chạy: Subversion, Mercurial, CVS, Bazaar, máy chủ LDAP thật, tạo ảnh thu nhỏ, xem trước bằng Pandoc, khác biệt giữa MySQL và PostgreSQL, vẽ Gantt trong trình duyệt.
- Kịch bản nghiệm thu là đặc tả để viết test, chưa được chạy như một bộ test trên hệ thống cũ. Bộ test gốc trong `test/` là nguồn đối chiếu bổ sung tốt.
