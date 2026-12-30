# 10. Thông báo email, nhận email và webhook

## 1. Mục đích và phạm vi

Tài liệu mô tả ba kênh trao đổi với bên ngoài:

1. **Email gửi đi**: khi nào gửi, gửi cho ai, tiêu đề và header ra sao.
2. **Email nhận vào**: biến email thành issue, ghi chú, trả lời forum hoặc bình luận tin tức.
3. **Webhook**: gọi HTTP POST tới địa chỉ ngoài khi dữ liệu thay đổi.

Không mô tả lại ở đây:

- Quyền và khả năng nhìn thấy đối tượng: [01-authorization.md](01-authorization.md) (mục 4.3).
- Token kích hoạt, đặt lại mật khẩu, 2FA: [02-accounts.md](02-accounts.md).
- Quy tắc gán thuộc tính issue, workflow, journal: [04-issues.md](04-issues.md).
- Thao tác thêm/bớt người theo dõi trên giao diện: [09-content-collaboration.md](09-content-collaboration.md).
- Danh sách đầy đủ setting: [13-settings-system.md](13-settings-system.md). Kiểu cột: [14-data-dictionary.md](14-data-dictionary.md).

Ký hiệu dùng trong tài liệu:

| Ký hiệu | Nghĩa |
|---|---|
| **recipient** | Người dùng nhận email. Mỗi recipient nhận **một email riêng** |
| **author** | Người gây ra sự kiện, dùng cho header `From` và quy tắc "không tự gửi cho mình" |
| **PNU** | "Project notified users": thành viên dự án bật nhận mọi email, xem BR-NTF-040 |

## 2. Thực thể và thuộc tính nghiệp vụ

### 2.1. Thuộc tính của người dùng ảnh hưởng tới email

| Thuộc tính | Giá trị | Ý nghĩa |
|---|---|---|
| `users.mail_notification` | `all`, `selected`, `only_my_events`, `only_assigned`, `only_owner`, `only_my_watches`, `none` | Mức nhận email. Khi tạo user mà để trống thì lấy `setting.default_notification_option` (mặc định `only_assigned`) |
| `members.mail_notification` | boolean, mặc định `false` | Cờ theo từng dự án, chỉ đi cùng mức `selected` |
| `email_addresses.is_default` | boolean | Địa chỉ chính, luôn nhận thông báo |
| `email_addresses.notify` | boolean, mặc định `true` | Địa chỉ phụ có nhận thông báo không |
| `users.language` | mã ngôn ngữ hoặc rỗng | Ngôn ngữ của email gửi cho người đó |
| `pref.no_self_notified` | boolean, mặc định lấy `setting.default_users_no_self_notified` (`1`) | Không gửi cho tôi những thay đổi do chính tôi làm |
| `pref.notify_about_high_priority_issues` | boolean, mặc định tắt | Nhận thêm mọi issue có độ ưu tiên cao trong các dự án của tôi |
| `pref.auto_watch_on` | mảng con của `issue_created`, `issue_contributed_to`, `issue_assigned_to_me`; mặc định lấy `setting.default_users_auto_watch_on` = 2 giá trị đầu | Tự động theo dõi issue |

### 2.2. Webhook

| Thuộc tính | Ràng buộc | Mặc định | Ý nghĩa |
|---|---|---|---|
| `url` | bắt buộc, tối đa 2000 ký tự, qua kiểm tra SSRF (mục 4.12) | | Địa chỉ nhận POST |
| `secret` | tối đa 255 ký tự, được để trống | rỗng | Khóa ký HMAC |
| `events` | mảng chuỗi `<loại>.<hành động>`; mọi phần tử phải nằm trong danh sách hỗ trợ | `[]` | Sự kiện đăng ký |
| `active` | boolean | `false` | Đang bật |
| `user_id` | bắt buộc | người tạo | Chủ webhook. Dữ liệu gửi đi là dữ liệu **chủ webhook nhìn thấy** |
| `projects` | nhiều-nhiều qua `projects_webhooks` | rỗng | Dự án áp dụng |

```mermaid
erDiagram
    USERS ||--o{ EMAIL_ADDRESSES : "user_id"
    USERS ||--o| USER_PREFERENCES : "user_id"
    USERS ||--o{ MEMBERS : "mail_notification theo dự án"
    PROJECTS ||--o{ MEMBERS : "project_id"
    USERS ||--o{ WATCHERS : "user_id (User hoặc Group)"
    USERS ||--o{ WEBHOOKS : "user_id (chủ)"
    WEBHOOKS }o--o{ PROJECTS : "projects_webhooks"
```

## 3. Vòng đời

### 3.1. Một lần gửi webhook

```mermaid
stateDiagram-v2
    [*] --> Queued : sự kiện khớp, payload đã chốt
    Queued --> Dropped : webhook đã bị xóa hoặc chủ không còn active
    Queued --> Connecting : job chạy, phân giải lại IP
    Connecting --> Connecting : kết nối lỗi, thử IP kế tiếp
    Connecting --> Failed : hết IP hợp lệ
    Connecting --> Sent : kết nối được, đã POST
    Sent --> Delivered : HTTP 2xx
    Sent --> Failed : mã khác 2xx, timeout, lỗi truyền
    Delivered --> [*]
    Failed --> [*] : chỉ ghi log, không gửi lại
    Dropped --> [*]
```

Không có bảng lịch sử gửi. Kết quả chỉ nằm trong log ứng dụng.

### 3.2. Email gửi đi

Email không được lưu trong DB. Mỗi email là một job; danh sách recipient được chốt **ngay khi sự kiện xảy ra**, còn nội dung (và phần lọc theo quyền nhìn của recipient) được dựng **khi job chạy**.

## 4. Business rule

### 4.1. Cơ chế gửi chung

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-001 | Mỗi recipient nhận một email riêng. Không gộp nhiều người vào `To`, không dùng `Cc`/`Bcc`. | `app/models/mailer.rb:105` |
| BR-NTF-002 | Trường `To` của một email chứa mọi địa chỉ nhận thông báo của recipient: địa chỉ chính cộng các địa chỉ có `notify = true`. | `app/models/mailer.rb:762` |
| BR-NTF-003 | Email được gửi bất đồng bộ qua hàng đợi, mỗi email một job. Ngoại lệ: email thử (BR-NTF-118) gửi đồng bộ. | `app/models/mailer.rb:108`, `:573` |
| BR-NTF-004 | Các tác vụ dòng lệnh (nhắc việc, đọc email) gửi email **đồng bộ** trong tiến trình, để không mất email khi tiến trình kết thúc. | `app/models/mailer.rb:660` |
| BR-NTF-005 | Khi dựng email, hệ thống đóng vai recipient: `currentUser` = recipient, nhờ vậy custom field, liên kết và chi tiết thay đổi được lọc theo quyền của **người nhận**. Xong thì khôi phục người dùng và ngôn ngữ cũ. | `app/models/mailer.rb:43` |
| BR-NTF-006 | Ngôn ngữ email: `users.language` của recipient nếu hợp lệ, nếu không thì `setting.default_language`. Setting `force_default_language_for_loggedin` không có tác dụng với email. | `app/models/mailer.rb:52` |
| BR-NTF-007 | Nếu author là người đã đăng nhập và bật `no_self_notified`: loại **mọi** địa chỉ của author khỏi `To`. Quy tắc này thắng mọi lý do nhận khác (thành viên, theo dõi, được nhắc tên, độ ưu tiên cao). | `app/models/mailer.rb:713` |
| BR-NTF-008 | Email không còn địa chỉ nhận nào thì bỏ qua, không báo lỗi. | `app/models/mailer.rb:741` |
| BR-NTF-009 | Lỗi khi gửi: nếu cấu hình `raise_delivery_errors` bật thì ném lỗi, nếu tắt (mặc định ở production) thì chỉ ghi log `Email delivery error: <lỗi>`. Lỗi gửi mail không làm hỏng thao tác nghiệp vụ. | `app/models/mailer.rb:743` |
| BR-NTF-010 | Mặc định hệ thống **không gửi email**. Chỉ gửi khi file cấu hình có khối `email_delivery`. Khi chưa cấu hình, tab cài đặt thông báo chỉ hiện dòng hướng dẫn. | `config/application.rb:70`, `lib/redmine/configuration.rb:64`, `app/views/settings/_notifications.html.erb:1` |
| BR-NTF-011 | Email có phần `text/plain` và `text/html`. Nếu `setting.plain_text_mail` bật thì chỉ có `text/plain`. CSS được chuyển thành inline trong phần HTML. | `app/models/mailer.rb:733`, `:29` |
| BR-NTF-012 | Nội dung gồm `setting.emails_header`, thân, `setting.emails_footer`. Phần nào trống thì bỏ. Bản HTML render header/footer theo `setting.text_formatting`; bản text để nguyên và đặt dòng `-- ` trước footer. | `app/views/layouts/mailer.html.erb`, `app/views/layouts/mailer.text.erb` |
| BR-NTF-013 | URL trong email dựng từ `setting.protocol` và `setting.host_name`. `host_name` có thể kèm cổng và đường dẫn con (`host:port/prefix`); tiền tố `http://`/`https://` trong đó bị bỏ qua. | `app/models/mailer.rb:65` |
| BR-NTF-014 | Job sửa issue mà journal không còn issue tương ứng khi chạy thì không gửi. | `app/models/mailer.rb:115` |
| BR-NTF-015 | Email thông báo issue, tin tức, diễn đàn liệt kê tên và kích thước file đính kèm kèm link (HTML). Không đính kèm file thật vào email. | `app/views/mailer/_issue.html.erb`, `news_added.html.erb`, `message_posted.html.erb` |

### 4.2. Header và tiêu đề

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-020 | `From` dùng địa chỉ trong `setting.mail_from`. Nếu setting chưa có tên hiển thị thì thêm: tên author (khi author đã đăng nhập), nếu không thì `setting.app_title`. Setting có sẵn tên thì giữ nguyên. Địa chỉ không phân tích được thì dùng nguyên văn. | `app/models/mailer.rb:672` |
| BR-NTF-021 | Header cố định: `X-Mailer: Redmine`, `X-Redmine-Host` = `host_name`, `X-Redmine-Site` = `app_title`, `X-Auto-Response-Suppress: All`, `Auto-Submitted: auto-generated`. | `app/models/mailer.rb:695` |
| BR-NTF-022 | `List-Id` = `<{project_identifier}.{mail_from với "@" thay bằng "."}>`; email ngoài dự án thì bỏ phần dự án. Ví dụ `<ecookbook.redmine.example.net>`. | `app/models/mailer.rb:680` |
| BR-NTF-023 | `X-Redmine-Sender` = login của author khi có author đã đăng nhập. Email bảo mật dùng login của người thực hiện. | `app/models/mailer.rb:719`, `:487` |
| BR-NTF-024 | Header theo loại nội dung, xem bảng 4.3. Giá trị `null` thì không ghi header. | `app/models/mailer.rb:778` |
| BR-NTF-025 | `X-Redmine-Issue-Assignee`: login nếu là user, `Group (<tên>)` nếu là nhóm, không có header nếu chưa giao. | `app/models/mailer.rb:782` |
| BR-NTF-026 | `Message-ID` = `<redmine.{loại}-{id}.{YYYYMMDDHHMMSS UTC}.{recipient_id}@{host}>`. Thời gian là `created_on` của đối tượng, nếu không có thì `updated_on`. `host` là phần sau `@` của `mail_from`; trống thì dùng `<hostname>.redmine`. | `app/models/mailer.rb:793` |
| BR-NTF-027 | `References` có cùng định dạng, trỏ tới **đối tượng gốc của cùng recipient**, để chương trình mail gom thành luồng: journal → issue; comment → news; message → chủ đề gốc; issue và news → chính nó. | `app/models/mailer.rb:88`, `:123`, `:251`, `:278` |
| BR-NTF-028 | Email wiki có `Message-ID` (loại `wiki_content`, dùng `updated_on`) nhưng không có `References`. Email document, file, tài khoản, bảo mật, nhắc việc không có `Message-ID` theo quy tắc trên, để hệ thống gửi mail tự sinh. | `app/models/mailer.rb:306`, `:335`, `:154` |
| BR-NTF-029 | **[QUIRK]** Thời gian trong `Message-ID` chỉ chính xác tới giây. Tạo rồi sửa trang wiki trong cùng một giây tạo ra hai email trùng `Message-ID`. | `app/models/mailer.rb:798` |

### 4.3. Danh mục email theo sự kiện nội dung

`P` = tên dự án. Phần trong dấu nháy lấy theo ngôn ngữ recipient, ở đây ghi bản tiếng Anh.

| Email | Tiêu đề | Header riêng | Author | Đối tượng `Message-ID` / `References` |
|---|---|---|---|---|
| `issue_add` | `[P - {tracker} #{id}] ({status}) {subject}`; phần `({status})` chỉ có khi `setting.show_status_changes_in_mail_subject` bật | `Project` (identifier), `Issue-Tracker`, `Issue-Id`, `Issue-Author`, `Issue-Assignee`, `Issue-Priority` | `issue.author` | issue / issue |
| `issue_edit` | như trên, nhưng `({status})` chỉ có khi setting bật **và** journal này đổi `status_id` | như trên | `journal.user` | journal / issue |
| `document_added` | `[P] New document: {title}` | `Project` | người thực hiện | không |
| `attachments_added` | `[P] New file: {file đầu}`; nhiều file thì `{file đầu} and N files` với N = số file − 1 | `Project` | người tải file đầu tiên | không |
| `news_added` | `[P] News: {title}` | `Project` | `news.author` | news / news |
| `news_comment_added` | `Re: [P] News: {title}` | `Project` | `comment.author` | comment / news |
| `message_posted` | `[P - {board} - msg{id chủ đề gốc}] {subject}` | `Project`, `Topic-Id` (= `parent_id`, nếu là chủ đề thì `id`) | `message.author` | message / message gốc |
| `wiki_content_added` | `[P] '{tên trang}' wiki page has been added` | `Project`, `Wiki-Page-Id` | `content.author` | wiki_content / không |
| `wiki_content_updated` | `[P] '{tên trang}' wiki page has been updated` | như trên | `content.author` | wiki_content / không |

Mọi header riêng có tiền tố `X-Redmine-`.

Nội dung thân:

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-030 | Phần thuộc tính issue liệt kê theo thứ tự: `author`, `status`, `priority`, `assigned_to`, `category`, `fixed_version`, `start_date`, `due_date`, `parent_issue`, rồi các custom field recipient nhìn thấy. Bỏ thuộc tính trống và trường chuẩn bị tắt ở tracker. | `app/helpers/issues_helper.rb:446` |
| BR-NTF-031 | Email sửa issue: nhãn "(Private notes)" nếu ghi chú riêng tư, danh sách thay đổi **recipient được thấy**, ghi chú, rồi phần thông tin issue hiện tại và mô tả. Link có neo `#change-{journal_id}`. | `app/views/mailer/issue_edit.html.erb`, `app/models/mailer.rb:132` |
| BR-NTF-032 | Email sửa wiki có link tới trang và link so sánh phiên bản (`diff?version={phiên bản mới}`), không chứa nội dung trang; có `comments` của lần sửa. | `app/views/mailer/wiki_content_updated.html.erb`, `app/models/mailer.rb:342` |
| BR-NTF-033 | Email document gồm tiêu đề, link, tên category, mô tả. Email file gồm tên nơi chứa (`Project: ...`, `Version: ...`, `Document: ...`), link và danh sách tên file. | `app/models/mailer.rb:181`, `app/views/mailer/document_added.html.erb` |

### 4.4. Ai là "người được thông báo"

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-040 | **PNU** của một dự án = user **active** là thành viên dự án, có `members.mail_notification = true` **hoặc** `users.mail_notification = 'all'`. | `app/models/project.rb:657`, `:35` |
| BR-NTF-041 | Issue: recipient mặc định = {author, assignee, assignee trước đó, triển khai nhóm thành user} thỏa `active` và `notify_about?(issue)`; cộng PNU; cộng người nhận issue ưu tiên cao (BR-NTF-044); bỏ trùng; cuối cùng bỏ người không nhìn thấy issue. | `app/models/issue.rb:1174` |
| BR-NTF-042 | "Assignee trước đó" là giá trị `assigned_to_id` trước lần lưu gần nhất, nên người vừa bị thay vẫn nhận email của chính lần đổi đó. Lần lưu tiếp theo thì không còn. | `app/models/issue.rb:1161` |
| BR-NTF-043 | `notify_about?` quyết định theo `users.mail_notification`, xem pseudocode 5.1. | `app/models/user.rb:938` |
| BR-NTF-044 | Issue có độ ưu tiên cao: thêm mọi thành viên active của dự án bật `notify_about_high_priority_issues`. "Cao" nghĩa là `priority.position` lớn hơn `position` của mức mặc định; không có mức mặc định thì so với mức giữa trong danh sách active (chỉ số `(n − 1) / 2`, chia lấy phần nguyên). | `app/models/issue.rb:1183`, `app/models/issue_priority.rb:55`, `:62` |
| BR-NTF-045 | **[QUIRK]** Người đặt mức `none` nhưng bật `notify_about_high_priority_issues` **vẫn nhận** email issue ưu tiên cao. | `app/models/issue.rb:1183` |
| BR-NTF-046 | Journal: như issue, nhưng ghi chú riêng tư thì chỉ giữ người có `view_private_notes` trên dự án. | `app/models/journal.rb:191` |
| BR-NTF-047 | **[QUIRK]** Với ghi chú riêng tư, tác giả ghi chú không có `view_private_notes` sẽ không nhận email của chính ghi chú đó, dù vẫn xem được nó trên web. | `app/models/journal.rb:194`, `:165` |
| BR-NTF-048 | Document, Message, WikiContent: PNU trừ người không nhìn thấy đối tượng. Người ở mức `only_assigned`, `only_my_events`... chỉ nhận qua theo dõi hoặc nhắc tên. | `app/models/document.rb:73`, `app/models/message.rb:136`, `app/models/wiki_content.rb:58` |
| BR-NTF-049 | News: **mọi** thành viên active có `mail_notification` khác `none` và khác rỗng, và có `view_news`. Tức là cả `only_assigned`, `only_owner`, `only_my_watches`, `selected` (kể cả khi chưa chọn dự án này) đều nhận. | `app/models/news.rb:62`, `app/models/user.rb:957` |
| BR-NTF-050 | File thêm vào dự án/version: PNU có `view_files`. File thêm vào document: recipient của document. | `app/models/mailer.rb:208` |
| BR-NTF-051 | Đổi danh sách dự án nhận thông báo: đặt lại mọi `members.mail_notification` của user về `false`, rồi bật `true` cho dự án được chọn, chỉ khi `mail_notification = 'selected'`. Bước này chỉ chạy khi yêu cầu có gửi `notified_project_ids`. | `app/models/user.rb:595` |
| BR-NTF-052 | **[QUIRK]** Đổi mức từ `selected` sang mức khác mà không gửi `notified_project_ids` (ví dụ qua API) thì cờ theo dự án còn nguyên, người đó vẫn thuộc PNU của các dự án cũ, kể cả khi đã chọn `none`. Form web luôn gửi trường này nên không gặp. | `app/models/user.rb:595`, `app/views/users/_mail_notifications.html.erb:22` |
| BR-NTF-053 | Giá trị `selected` chỉ được chào trong giao diện khi user là thành viên của ít nhất một dự án chưa lưu trữ. Validation ở server chỉ kiểm tra giá trị nằm trong 7 mức (cho phép rỗng). | `app/models/user.rb:609`, `:136` |

### 4.5. Người theo dõi, nhắc tên, tự động theo dõi

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-060 | Người theo dõi được thông báo: lấy watcher active, nhóm thì triển khai thành các user active, bỏ trùng, bỏ người không có email hoặc ở mức `none`, bỏ người không nhìn thấy đối tượng. Các mức còn lại, kể cả `only_assigned`, đều nhận. | `lib/plugins/acts_as_watchable/lib/acts_as_watchable.rb:122` |
| BR-NTF-061 | Người theo dõi issue nhận email ghi chú riêng tư chỉ khi có `view_private_notes`. | `app/models/journal.rb:203` |
| BR-NTF-062 | Theo dõi module tin tức của dự án (watcher trên `EnabledModule` tên `news`): nhận email khi có **tin mới**. Nếu dự án không công khai, chỉ giữ người đang là thành viên. | `app/models/news.rb:71` |
| BR-NTF-063 | Bình luận tin tức thông báo cho người theo dõi **bản tin đó**, không phải người theo dõi module. | `app/models/mailer.rb:267` |
| BR-NTF-064 | Bài diễn đàn thông báo cho người theo dõi chủ đề gốc và người theo dõi board. | `app/models/mailer.rb:291` |
| BR-NTF-065 | Wiki: trang mới thông báo cho người theo dõi cả wiki; trang sửa thông báo cho người theo dõi trang và theo dõi cả wiki. | `app/models/mailer.rb:323`, `:357` |
| BR-NTF-066 | Nhắc tên `@login` được nhận diện trong `issues.description`, `journals.notes`, `wiki_contents.text`. News, document, message, comment không hỗ trợ thông báo khi nhắc tên. | `app/models/issue.rb:62`, `app/models/journal.rb:63`, `app/models/wiki_content.rb:28` |
| BR-NTF-067 | Chỉ tính người **mới** được nhắc: tập login trong nội dung mới trừ tập login trong nội dung cũ. | `lib/redmine/acts/mentionable.rb:66` |
| BR-NTF-068 | Người được nhắc phải active và **người đang thao tác nhìn thấy họ** (quy tắc hiển thị principal). So khớp login theo đúng cách so sánh của DB: SQLite và PostgreSQL phân biệt hoa thường. | `lib/redmine/acts/mentionable.rb:74` |
| BR-NTF-069 | Trước khi tìm nhắc tên: bỏ các dòng trích dẫn (`> ...` đứng giữa hai CRLF) và khối code (`<pre>` với textile; ```` ``` ```` hoặc `~~~` với common_mark). Code trong một dấu nháy ngược không bị bỏ. | `lib/redmine/acts/mentionable.rb:78` |
| BR-NTF-070 | Người được nhắc tên nhận thông báo khi có email, khác mức `none` và nhìn thấy đối tượng; với ghi chú riêng tư phải có thêm `view_private_notes`. | `lib/redmine/acts/mentionable.rb:45`, `app/models/journal.rb:208` |
| BR-NTF-071 | Email sửa issue gửi cả cho người mới được nhắc trong `description` vừa đổi, không chỉ trong ghi chú. | `app/models/mailer.rb:144` |
| BR-NTF-076 | **[QUIRK]** Lỗi lộ dữ liệu: một lần lưu vừa nhắc `@bob` trong `description` vừa kèm ghi chú riêng tư thì Bob nhận cả email chứa **nội dung ghi chú riêng tư**, dù không có `view_private_notes`. Đã chạy thử xác nhận. Bản viết lại nên lọc người được nhắc trong `description` theo quyền này. | `app/models/mailer.rb:144` |
| BR-NTF-072 | Tự theo dõi khi **tạo issue**: author nếu bật `issue_created`; assignee nếu bật `issue_assigned_to_me`. Chạy **trước** khi tính recipient, nên người vừa được thêm nhận luôn email tạo issue. | `app/models/concerns/issue/auto_watchable.rb:35`, `app/models/issue.rb:130` |
| BR-NTF-073 | Tự theo dõi khi **tạo journal**: người viết nếu bật `issue_contributed_to`; assignee hiện tại nếu bật `issue_assigned_to_me`. Cũng chạy trước khi tính recipient. | `app/models/journal.rb:357` |
| BR-NTF-074 | Điều kiện tự theo dõi: là user (không phải nhóm), active, nhìn thấy issue, và chưa theo dõi trực tiếp hoặc qua nhóm. Không cần permission `add_issue_watchers`. | `app/models/concerns/issue/auto_watchable.rb:25` |
| BR-NTF-075 | Tác giả bản tin tự động theo dõi bản tin; tác giả bài diễn đàn tự động theo dõi chủ đề gốc. Không phụ thuộc tùy chọn cá nhân. | `app/models/news.rb:94`, `app/models/message.rb:142` |

Hệ quả thường gặp: với cấu hình mặc định, người dùng ở mức `only_assigned` tạo issue vẫn được thêm làm watcher, nên nhận mọi cập nhật sau đó của issue.

### 4.6. Sự kiện bật/tắt (`setting.notified_events`)

Mặc định chỉ bật `issue_added` và `issue_updated` (`config/settings.yml:205`).

| Sự kiện | Cha | Khi nào gửi |
|---|---|---|
| `issue_added` | | Tạo issue |
| `issue_updated` | | Mọi journal của issue |
| `issue_note_added` | `issue_updated` | Journal có ghi chú |
| `issue_status_updated` | `issue_updated` | Journal đổi status sang một status còn tồn tại |
| `issue_assigned_to_updated` | `issue_updated` | Journal đổi `assigned_to_id`, kể cả bỏ trống |
| `issue_priority_updated` | `issue_updated` | Journal đổi `priority_id`, có giá trị mới |
| `issue_fixed_version_updated` | `issue_updated` | Journal đổi `fixed_version_id`, kể cả bỏ trống |
| `issue_attachment_added` | `issue_updated` | Journal có chi tiết **thêm** file (xóa file không tính) |
| `news_added` | | Tạo tin |
| `news_comment_added` | | Bình luận tin |
| `document_added` | | Tạo document, **và** thêm file vào document qua nút thêm file |
| `file_added` | | Tải file vào mục Files của dự án/version |
| `message_posted` | | Tạo chủ đề hoặc trả lời |
| `wiki_content_added` | | Tạo trang wiki |
| `wiki_content_updated` | | Nội dung trang wiki đổi |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-080 | Các sự kiện con chỉ có ý nghĩa khi sự kiện cha tắt: `issue_updated` bật thì mọi journal đều gửi. Giao diện khóa ô con khi ô cha được chọn. | `app/models/journal.rb:362`, `app/helpers/settings_helper.rb:131` |
| BR-NTF-081 | Thông báo issue còn phụ thuộc cờ `notify` tạm thời trên đối tượng, mặc định bật. Import CSV đặt cờ này theo lựa chọn "gửi thông báo", mặc định tắt. | `app/models/issue.rb:1195`, `:2152`, `app/models/issue_import.rb:116`, `app/models/import.rb:97` |
| BR-NTF-082 | Email sửa issue chỉ gửi cho người mà với họ journal **có nội dung nhìn thấy được**: có ghi chú, hoặc có ít nhất một chi tiết thay đổi họ được thấy (custom field ẩn và quan hệ tới issue không thấy được sẽ không tính). | `app/models/mailer.rb:145` |
| BR-NTF-083 | Ghi chú riêng tư đi kèm thay đổi thuộc tính bị tách thành hai journal, tạo ra **hai lượt email**: một cho thay đổi (công khai), một cho ghi chú (riêng tư). | `app/models/journal.rb:338` |
| BR-NTF-084 | Sửa nội dung một journal đã có **không** gửi email và không thông báo cho người mới được nhắc tên. | `app/models/journal.rb:66` |
| BR-NTF-085 | Wiki: chỉ gửi email sửa khi `text` thật sự đổi. Đổi tên trang, đổi trang cha, thêm file không gửi. | `app/models/wiki_content.rb:99` |
| BR-NTF-086 | Sửa tin tức, document, message, sửa/xóa bất kỳ đối tượng nào: không gửi email. Xóa issue cũng không gửi email. | `app/models/news.rb:44`, `app/models/document.rb:45`, `app/models/message.rb:63` |
| BR-NTF-087 | Thêm file vào document bằng form sửa hoặc API không gửi email; chỉ hành động riêng `add_attachment` mới gửi, dưới sự kiện `document_added`. | `app/controllers/documents_controller.rb:108`, `:144` |
| BR-NTF-088 | Thêm/bớt issue con tạo journal `child_id` trên issue cha, nên cũng gửi email sửa cho issue cha như journal thường. | `app/models/issue.rb:2117` |
| BR-NTF-089 | Sao chép dự án: email chỉ gửi khi người dùng chọn `notifications = 1`. | `app/controllers/projects_controller.rb:149` |
| BR-NTF-090 | **[QUIRK]** Lựa chọn trên được thực hiện bằng cách tắt cờ gửi mail toàn tiến trình trong lúc sao chép. Vì email chạy bất đồng bộ, job chạy sau khi cờ được bật lại vẫn có thể gửi, và email của người khác trong lúc đó có thể bị mất. Bản viết lại nên truyền cờ theo từng thao tác. | `app/models/mailer.rb:647` |

### 4.7. Ma trận: sự kiện × người nhận mặc định × điều kiện

Áp dụng cho mọi dòng: bỏ trùng người nhận, mỗi người một email, trừ author theo BR-NTF-007.

| Sự kiện | Cờ cần bật | Recipient mặc định | Người theo dõi | Nhắc tên | Bộ lọc cuối |
|---|---|---|---|---|---|
| Tạo issue | `issue_added` | author, assignee (theo `notify_about?`) + PNU + ưu tiên cao | của issue | trong `description` | nhìn thấy issue |
| Sửa issue / thêm ghi chú | `issue_updated` hoặc cờ con phù hợp | như trên + assignee trước đó | của issue | trong `notes` và `description` mới đổi | nhìn thấy issue; ghi chú riêng tư cần `view_private_notes` (trừ lỗi BR-NTF-076); journal có nội dung nhìn thấy được |
| Tạo tin | `news_added` | thành viên khác mức `none`, có `view_news` | của module `news` | | dự án riêng tư: watcher phải là thành viên |
| Bình luận tin | `news_comment_added` | như trên | của bản tin | | nhìn thấy tin |
| Tạo document | `document_added` | PNU | | | có `view_documents` |
| Thêm file vào document | `document_added` | PNU | | | có `view_documents` |
| Thêm file vào dự án/version | `file_added` | PNU | | | có `view_files` |
| Bài diễn đàn | `message_posted` | PNU | của chủ đề gốc và của board | | nhìn thấy message |
| Tạo trang wiki | `wiki_content_added` | PNU | của wiki | trong `text` | nhìn thấy trang |
| Sửa trang wiki | `wiki_content_updated` | PNU | của trang và của wiki | tên mới trong `text` | nhìn thấy trang |
| Đăng ký chờ duyệt | luôn gửi | mọi admin active | | | |
| Kích hoạt, mật khẩu, thông tin tài khoản | luôn gửi | chính chủ | | | |
| Sự kiện bảo mật | luôn gửi | theo bảng 4.9 | | | |
| Đổi setting nhạy cảm | luôn gửi | mọi admin active | | | setting có cờ `security_notifications` |
| Nhắc hạn | chạy tác vụ định kỳ | assignee | | | nhìn thấy issue |

### 4.8. Email tài khoản

Các email này không có author nên `From` mang tên ứng dụng, không bị ảnh hưởng bởi `no_self_notified`, `mail_notification` hay `notified_events`.

| Mã | Email | Gửi khi | Gửi tới | Nguồn |
|---|---|---|---|---|
| BR-NTF-100 | `register`: link kích hoạt `account/activate?token=` | Tự đăng ký với `self_registration = 1`; yêu cầu gửi lại; hoặc dùng "quên mật khẩu" khi tài khoản đang chờ kích hoạt | địa chỉ chính | `app/controllers/account_controller.rb:119`, `:374` |
| BR-NTF-101 | `account_activation_request`: có người chờ duyệt, link danh sách user trạng thái đã đăng ký | Tự đăng ký với chế độ quản trị duyệt | mọi admin active | `app/controllers/account_controller.rb:404`, `app/models/mailer.rb:397` |
| BR-NTF-102 | `account_activated` | Admin đổi trạng thái từ `registered` sang `active` | địa chỉ chính | `app/controllers/users_controller.rb:202` |
| BR-NTF-103 | `account_information`: login và mật khẩu dạng rõ (nếu có); tài khoản dùng nguồn xác thực ngoài thì chỉ ghi tên nguồn | Admin tạo user có `send_information`; admin sửa user active **khác mình** có `send_information` và không vừa kích hoạt; import user có bật thông báo; email vào tạo user mới | địa chỉ chính | `app/controllers/users_controller.rb:140`, `:204`, `app/models/user_import.rb:119`, `app/models/mail_handler.rb:130` |
| BR-NTF-104 | `lost_password`: link đặt lại, nhắc link dùng một lần, login | Quên mật khẩu, user active và được đổi mật khẩu | địa chỉ người dùng đã nhập nếu thuộc về tài khoản (không phân biệt hoa thường), nếu không thì địa chỉ chính | `app/controllers/account_controller.rb:104` |

Tiêu đề `register`, `account_information`, `account_activated` giống nhau: `Your {app_title} account activation`. `lost_password`: `Your {app_title} password`. `account_activation_request`: `{app_title} account activation request`.

### 4.9. Email bảo mật

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-105 | Tiêu đề `[{app_title}] Security notification`. Thân: thông điệp, link có nhãn, login người thực hiện, địa chỉ IP, thời điểm. Header `X-Redmine-Sender`, `X-Redmine-Url` (nếu có link). | `app/models/mailer.rb:485` |
| BR-NTF-106 | IP là IP của yêu cầu gây ra sự kiện, phải chốt lúc tạo job vì job không còn ngữ cảnh yêu cầu. | `app/models/mailer.rb:519` |
| BR-NTF-107 | Email bảo mật **không** áp dụng `no_self_notified`: người tự đổi mật khẩu vẫn nhận. | `app/models/mailer.rb:485` |
| BR-NTF-108 | Địa chỉ phụ truyền thêm được đưa vào `To` cùng các địa chỉ nhận thông báo của user. | `app/models/mailer.rb:496` |
| BR-NTF-109 | Đổi setting: so giá trị trước và sau của từng setting; những setting có cờ `security_notifications` thực sự đổi giá trị được gộp thành một email gửi mọi admin active, chỉ liệt kê **tên** setting, không ghi giá trị. | `app/models/setting.rb:139`, `app/models/mailer.rb:542` |

Mọi nơi phát email bảo mật:

| Sự kiện | Người nhận | Thông điệp | Nguồn |
|---|---|---|---|
| Đổi mật khẩu (tự đổi, đặt lại qua token, admin đổi) | chủ tài khoản. Bỏ qua nếu là admin mặc định `admin` / `admin@dummy.invalid` | `mail_body_password_updated` | `app/models/mailer.rb:444`; gọi tại `my_controller.rb:119`, `account_controller.rb:93`, `users_controller.rb:201` |
| Thêm địa chỉ email phụ | chủ tài khoản. Không gửi nếu đó là địa chỉ duy nhất (user vừa tạo) | `mail_body_security_notification_add` | `app/models/email_address.rb:96` |
| Đổi địa chỉ email | chủ tài khoản **và địa chỉ cũ** | `mail_body_security_notification_change_to` | `app/models/email_address.rb:111` |
| Bật/tắt nhận thông báo ở một địa chỉ | chủ tài khoản và địa chỉ đó | `..._notify_enabled` / `..._notify_disabled` | `app/models/email_address.rb:118` |
| Xóa địa chỉ email | chủ tài khoản và địa chỉ bị xóa | `mail_body_security_notification_remove` | `app/models/email_address.rb:129` |
| Có thêm admin: tạo admin active, cấp cờ admin cho user active, mở khóa admin | mọi admin active (gồm cả người mới) | `mail_body_security_notification_add` | `app/models/user.rb:1122` |
| Bớt admin: xóa admin active, gỡ cờ admin, khóa admin | mọi admin active còn lại | `mail_body_security_notification_remove` | `app/models/user.rb:1127` |
| Bật 2FA | chủ tài khoản | `twofa_mail_body_security_notification_paired` | `lib/redmine/twofa/base.rb:56` |
| Tắt 2FA: tự tắt, admin tắt, hoặc đổi setting `twofa` thành tắt (gỡ 2FA của mọi người, **mỗi người nhận một email**, `app/models/setting.rb:262`) | chủ tài khoản | `twofa_mail_body_security_notification_unpaired` | `lib/redmine/twofa/base.rb:85` |
| Dùng mã dự phòng 2FA | chủ tài khoản | `twofa_mail_body_backup_code_used` | `lib/redmine/twofa/base.rb:119` |
| Tạo lại bộ mã dự phòng | chủ tài khoản | `twofa_mail_body_backup_codes_generated` | `lib/redmine/twofa/base.rb:140` |
| Xóa dự án chạy nền: thành công / thành công kèm dự án con / thất bại | người ra lệnh xóa | `mail_destroy_project_successful`, `..._with_subprojects_successful`, `mail_destroy_project_failed` | `app/jobs/destroy_project_job.rb:53` |

Setting có cờ `security_notifications`: `login_required`, `self_registration`, `lost_password`, `twofa`, `password_required_char_classes`, `password_min_length`, `password_max_age`, `session_lifetime`, `session_timeout`, `protocol`, `enabled_scm`, `sys_api_enabled`, `sys_api_key`, `mail_handler_api_enabled`, `mail_handler_api_key`, `rest_api_enabled`, `jsonp_enabled`, `webhooks_enabled` (`config/settings.yml:29`-`350`).

### 4.10. Nhắc hạn và email thử

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-110 | Nhắc hạn là tác vụ chạy từ bên ngoài (cron gọi `redmine:send_reminders`), hệ thống không tự lên lịch. Tham số: `days` (mặc định 7), `project` (id hoặc identifier), `tracker` (id), `users` (danh sách id user/nhóm cách nhau dấu phẩy), `version` (tên). | `lib/tasks/reminder.rake:33`, `app/models/mailer.rb:605` |
| BR-NTF-111 | Chọn issue: đang mở, có assignee, dự án active, có `due_date <= hôm nay + days`. Vậy **issue đã quá hạn cũng được nhắc** mỗi lần chạy. | `app/models/mailer.rb:616` |
| BR-NTF-112 | Lọc `project` chỉ lấy đúng dự án đó, không gồm dự án con. `project` hoặc `tracker` không tồn tại, hoặc không có version nào mang tên đã cho: dừng với lỗi không tìm thấy. `version` khớp tên không phân biệt hoa thường, trên mọi dự án. | `app/models/mailer.rb:607` |
| BR-NTF-113 | `users` lọc theo `assigned_to_id`. Muốn nhắc issue giao cho nhóm phải truyền id nhóm; truyền id user không lấy issue giao cho nhóm của họ. | `app/models/mailer.rb:622` |
| BR-NTF-114 | Issue giao cho nhóm: mọi user trong nhóm nhận. Gộp tất cả issue của một người vào **một** email, xếp theo `due_date` tăng dần rồi `id`. | `app/models/mailer.rb:628`, `:640` |
| BR-NTF-115 | Chỉ gửi cho user active, chỉ gồm issue người đó nhìn thấy; không còn issue nào thì không gửi. | `app/models/mailer.rb:638` |
| BR-NTF-116 | **[QUIRK]** Nhắc hạn không xét `mail_notification`, kể cả mức `none`. | `app/models/mailer.rb:637` |
| BR-NTF-117 | Tiêu đề `{số issue} issue(s) due in the next {days} days`. Thân liệt kê issue kèm khoảng cách tới hạn, link tới danh sách issue đang mở giao cho tôi và tổng số của danh sách đó. | `app/models/mailer.rb:579`, `app/views/mailer/reminder.html.erb` |
| BR-NTF-118 | Email thử: admin gửi cho chính mình từ trang cài đặt, hoặc dòng lệnh `redmine:email:test[login]`. Gửi đồng bộ và **báo lỗi gửi** cho người dùng, bất kể `raise_delivery_errors`. | `app/controllers/admin_controller.rb:70`, `app/models/mailer.rb:569`, `lib/tasks/email.rake:161` |

### 4.11. Nhận email

#### Kênh nhận

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-120 | HTTP: `POST /mail_handler` với `key`, `email` (nội dung thô) và các tùy chọn. Trả `201` nếu xử lý được, `422` nếu không, `403` với nội dung `Access denied. Incoming emails WS is disabled or key is invalid.` khi `setting.mail_handler_api_enabled` tắt hoặc sai key. Không cần CSRF token và không dùng phiên đăng nhập. | `app/controllers/mail_handler_controller.rb:20` |
| BR-NTF-121 | `GET /mail_handler?key=...` hiện form dán email để thử, cùng điều kiện key. | `app/controllers/mail_handler_controller.rb:29` |
| BR-NTF-122 | So sánh key bằng phép so sánh thời gian không đổi. | `app/controllers/mail_handler_controller.rb:72` |
| BR-NTF-123 | **[QUIRK]** Bật API mà để trống `mail_handler_api_key` (giá trị mặc định) thì yêu cầu không kèm key vẫn được chấp nhận. Bản viết lại nên từ chối khi key rỗng. | `app/controllers/mail_handler_controller.rb:72`, `config/settings.yml:221` |
| BR-NTF-124 | Dòng lệnh: `redmine:email:read` (đọc từ stdin), `receive_imap`, `receive_pop3`. Tùy chọn xử lý lấy từ biến môi trường cùng tên. | `lib/tasks/email.rake:27`, `:111`, `:146` |
| BR-NTF-125 | IMAP: `host` mặc định `127.0.0.1`, `port` mặc định `143` **kể cả khi bật `ssl`**, `folder` mặc định `INBOX`. `ssl` có giá trị bất kỳ là bật, `ssl=force` bật nhưng không kiểm tra chứng chỉ. `starttls` có giá trị bất kỳ là bật. Không có `username` thì không đăng nhập. | `lib/redmine/imap.rb:25` |
| BR-NTF-126 | IMAP chỉ đọc thư **chưa đọc**. Xử lý được: chép sang `move_on_success` nếu có, rồi đánh dấu đã đọc và xóa. Không xử lý được: đánh dấu đã đọc; có `move_on_failure` thì chép sang đó và xóa, nếu không thì để lại. Cuối phiên xóa hẳn các thư đã đánh dấu xóa. | `lib/redmine/imap.rb:46` |
| BR-NTF-127 | POP3: cổng mặc định `110`, có `ssl` thì `995`; `ssl=force` như IMAP; `apop=1` dùng APOP. Đọc mọi thư. Xử lý được thì xóa; không được thì để lại, trừ khi `delete_unprocessed=1`. | `lib/redmine/pop3.rb:25` |
| BR-NTF-128 | Kịch bản `extra/mail_handler/rdm-mailhandler.rb` đọc email từ stdin, chuẩn hóa xuống dòng thành CRLF, gửi `POST {url}/mail_handler` dạng form với `User-Agent: Redmine mail handler/0.2.3`. Hỗ trợ Basic Auth trong URL, `--key-file`, `--no-check-certificate`, `--certificate-bundle`. | `extra/mail_handler/rdm-mailhandler.rb:151` |
| BR-NTF-129 | Mã thoát của kịch bản, để mail server biết có gửi lại không: `201` → 0; `403`, `422`, `4xx` khác → 77 (từ chối vĩnh viễn); `5xx` hoặc không kết nối được → 75 (lỗi tạm); mã khác → 1; thiếu `--url`/`--key` → 1. | `extra/mail_handler/rdm-mailhandler.rb:145`, `:178` |
| BR-NTF-130 | Mọi ngoại lệ ngoài dự kiến khi nhận email được bắt lại, ghi log và coi là không xử lý được. | `app/models/mail_handler.rb:58` |

#### Tùy chọn

| Tùy chọn | Giá trị | Ý nghĩa |
|---|---|---|
| `unknown_user` | `ignore` (mặc định, hoặc giá trị lạ), `accept`, `create` | Xử lý người gửi không có tài khoản |
| `default_group` | tên nhóm, cách nhau dấu phẩy | Nhóm cho user vừa tạo |
| `no_account_notice` | `1` | Không gửi thông tin tài khoản cho user vừa tạo |
| `no_notification` | `1` | User vừa tạo có `mail_notification = none` |
| `no_permission_check` | `1` | Bỏ kiểm tra quyền của người gửi |
| `project_from_subaddress` | địa chỉ email | Lấy dự án từ địa chỉ dạng `ten+identifier@domain` |
| `issue[project]` | identifier | Dự án mặc định |
| `issue[status\|tracker\|category\|priority\|assigned_to\|fixed_version]` | tên | Giá trị mặc định cho issue mới |
| `issue[is_private]` (HTTP), `private` (dòng lệnh) | `1` | Tạo issue riêng tư |
| `allow_override` | danh sách thuộc tính cách nhau dấu phẩy, hoặc `all` | Thuộc tính được phép ghi đè bằng từ khóa trong thân email |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-131 | `allow_override` được chuẩn hóa: bỏ khoảng trắng đầu cuối, viết thường, cụm khoảng trắng thành `_`. Không chỉ định `issue[project]` thì `project` tự động được phép ghi đè. | `app/models/mail_handler.rb:38` |
| BR-NTF-132 | Các cờ `no_*` chỉ bật khi giá trị đúng bằng `1`. | `app/models/mail_handler.rb:46` |
| BR-NTF-133 | **[QUIRK]** Ở dòng lệnh, chỉ cần biến `private` **có mặt** là issue thành riêng tư, kể cả `private=0`. | `app/models/mail_handler.rb:75` |
| BR-NTF-134 | **[QUIRK]** Form thử gửi trường `issue[private]` nhưng controller chỉ nhận `issue[is_private]`, nên ô này không có tác dụng. | `app/views/mail_handler/new.html.erb:38`, `app/controllers/mail_handler_controller.rb:56` |

#### Nhận diện người gửi và lọc email

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-140 | Người gửi là địa chỉ `From` đầu tiên. Không có xác thực nào khác: ai giả được `From` thì đóng vai được người đó. | `app/models/mail_handler.rb:96` |
| BR-NTF-141 | Bỏ qua email có người gửi trùng `setting.mail_from` (đã tách phần địa chỉ, không phân biệt hoa thường), để tránh vòng lặp. | `app/models/mail_handler.rb:98` |
| BR-NTF-142 | Bỏ qua email tự động: `Auto-Submitted` bắt đầu bằng `auto-replied` hoặc `auto-generated`, hoặc `X-Autoreply` bằng `yes` (không phân biệt hoa thường). `Auto-Submitted: auto-forwarded` vẫn xử lý. | `app/models/mail_handler.rb:86` |
| BR-NTF-143 | Tìm user theo mọi địa chỉ email của họ (chính và phụ), không phân biệt hoa thường. | `app/models/mail_handler.rb:114`, `app/models/user.rb:170` |
| BR-NTF-144 | User tồn tại nhưng không active: bỏ qua, **không** xét `unknown_user`. | `app/models/mail_handler.rb:115` |
| BR-NTF-145 | `accept`: đóng vai người dùng ẩn danh, áp dụng cả khi email không có `From`. Vẫn phải qua kiểm tra quyền của role Anonymous. | `app/models/mail_handler.rb:122` |
| BR-NTF-146 | `create`: tạo user rồi xử lý tiếp với user đó. Tạo thất bại thì bỏ email. | `app/models/mail_handler.rb:124` |
| BR-NTF-147 | User tạo mới: `mail` = địa chỉ gửi; `login` = địa chỉ cắt còn 60 ký tự; tên lấy từ tên hiển thị (hoặc phần chú thích trong ngoặc), từ đầu là `firstname`, phần còn lại là `lastname`; không có tên thì tách phần trước `@` theo dấu chấm. Mỗi phần tối đa 30 ký tự, `lastname` trống thì `-`. Ngôn ngữ = mặc định, mật khẩu ngẫu nhiên, `mail_notification = only_my_events`, trạng thái active. | `app/models/mail_handler.rb:607` |
| BR-NTF-148 | Nếu `login` không hợp lệ (ví dụ có dấu `+`) hoặc trùng: thay bằng `user` + 12 ký tự hex ngẫu nhiên. `firstname`/`lastname` không hợp lệ thì thay bằng `-`. Các lỗi khác (ví dụ tên miền email bị cấm) làm việc tạo thất bại. | `app/models/mail_handler.rb:622` |
| BR-NTF-149 | Thêm user vào các nhóm `default_group` tìm theo tên không phân biệt hoa thường; nhóm không có thì ghi cảnh báo và bỏ qua. | `app/models/mail_handler.rb:654` |
| BR-NTF-150 | **[QUIRK]** User được tạo **trước** khi kiểm tra quyền và nội dung. Email sau đó bị từ chối thì tài khoản vẫn còn, và email thông tin tài khoản đã gửi. | `app/models/mail_handler.rb:124`, `:143` |

#### Phân loại

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-155 | Xét lần lượt `In-Reply-To` rồi `References`. Giá trị đầu tiên khớp `redmine.{loại}-{id}.{số}[.{hex}]@` quyết định loại xử lý. Phần host không được kiểm tra. Dạng cũ không có phần recipient vẫn được nhận. | `app/models/mail_handler.rb:148`, `:153` |
| BR-NTF-156 | Loại được hỗ trợ: `issue`, `journal`, `message`, `news`, `comment`. Loại khác (ví dụ trả lời email wiki): bỏ qua, trả thất bại, **không** xét tiếp tiêu đề. | `app/models/mail_handler.rb:157` |
| BR-NTF-157 | Không khớp header thì xét tiêu đề: `[...#123]` → trả lời issue 123 (trước `#` phải là khoảng trắng hoặc `[`); sau đó `[...msg45]` → trả lời message 45. Không khớp gì thì tạo issue mới. | `app/models/mail_handler.rb:149`, `:163` |
| BR-NTF-158 | Kết quả thất bại, chỉ ghi log và không phản hồi người gửi: dữ liệu không hợp lệ, không xác định được dự án, đối tượng gốc không tồn tại, không đủ quyền, chủ đề bị khóa. | `app/models/mail_handler.rb:170` |

#### Tạo issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-160 | Tìm dự án theo thứ tự: (1) `project_from_subaddress` khớp trong `To`, `Cc`, `Bcc`; (2) từ khóa `Project` nếu được ghi đè, hoặc giá trị mặc định; (3) giá trị mặc định khi từ khóa không khớp dự án nào. Luôn so bằng **identifier**. Không có thì thất bại. | `app/models/mail_handler.rb:458` |
| BR-NTF-161 | Dự án phải cho phép `add_issues` (đang active, bật module issue tracking), **kể cả** khi `no_permission_check`. | `app/models/mail_handler.rb:194` |
| BR-NTF-162 | Người gửi phải có `add_issues`, trừ khi `no_permission_check`. | `app/models/mail_handler.rb:197` |
| BR-NTF-163 | Khi `no_permission_check`: tracker lấy từ mọi tracker của dự án, không chọn được thì dùng tracker đầu tiên. Khi có kiểm tra: chỉ chọn trong tracker người gửi được phép tạo. Các thuộc tính khác vẫn qua quy tắc "thuộc tính được phép gán" của issue. | `app/models/mail_handler.rb:203`, `:478` |
| BR-NTF-164 | `subject` = tiêu đề email, bỏ khoảng trắng đầu cuối, cắt 255 ký tự. Trống thì `(no subject)` theo ngôn ngữ mặc định. `description` = thân đã làm sạch. | `app/models/mail_handler.rb:211`, `:580` |
| BR-NTF-165 | Chưa có `start_date` và `setting.default_issue_start_date_to_creation_date` bật: lấy hôm nay. Chưa có `due_date` và `setting.default_issue_due_date_offset` có giá trị: lấy hôm nay + số ngày đó. | `app/models/mail_handler.rb:216` |
| BR-NTF-166 | `issue[is_private] = 1` luôn đặt issue riêng tư, thắng cả từ khóa trong thân, không cần permission. | `app/models/mail_handler.rb:219` |
| BR-NTF-167 | Thêm người theo dõi từ `To` và `Cc`: mọi user active có địa chỉ khớp và chưa theo dõi. Cần `add_issue_watchers`, trừ khi `no_permission_check`. Thêm trước khi lưu, nên họ nhận luôn email. | `app/models/mail_handler.rb:379` |
| BR-NTF-168 | **[QUIRK]** File đính kèm được thêm **sau** khi issue/ghi chú đã lưu và thông báo đã phát. Khi gửi mail đồng bộ (dòng lệnh), email báo không liệt kê các file đó. Webhook `issue.created` cũng phát trước khi có file. | `app/models/mail_handler.rb:225` |

#### Trả lời issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-170 | Dự án phải cho phép `add_issue_notes`, kể cả khi `no_permission_check`. Người gửi phải nhìn thấy issue và được thêm ghi chú, trừ khi `no_permission_check`. | `app/models/mail_handler.rb:240` |
| BR-NTF-171 | Giá trị mặc định `issue[...]` bị bỏ qua khi trả lời. Từ khóa trong thân vẫn có tác dụng nếu nằm trong `allow_override`. | `app/models/mail_handler.rb:250` |
| BR-NTF-172 | Trả lời một ghi chú riêng tư (nhận biết qua journal trong header) tạo ghi chú riêng tư. Trả lời dựa trên tiêu đề hoặc header `issue` thì ghi chú công khai. | `app/models/mail_handler.rb:253` |
| BR-NTF-173 | Header trỏ tới journal không còn tồn tại: nếu tiêu đề có `[...#id]` thì dùng issue đó, nếu không thì thất bại. | `app/models/mail_handler.rb:270` |
| BR-NTF-174 | Dữ liệu không hợp lệ thì bỏ toàn bộ: không tạo ghi chú, không đổi thuộc tính, không lưu file. | `app/models/mail_handler.rb:263` |
| BR-NTF-175 | **[QUIRK]** Trả lời chỉ có file, thân trống và không đổi thuộc tính: file được gắn vào issue nhưng **không** tạo journal và không gửi thông báo. | `app/models/mail_handler.rb:263`, `app/models/journal.rb:102` |

#### Trả lời diễn đàn và tin tức

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-180 | Message: luôn gắn trả lời vào **chủ đề gốc**. Cần `add_messages`. Chủ đề khóa thì thất bại. | `app/models/mail_handler.rb:284` |
| BR-NTF-181 | Tiêu đề trả lời = tiêu đề email bỏ phần từ đầu tới `msg{số}]`. | `app/models/mail_handler.rb:299` |
| BR-NTF-182 | **[QUIRK]** Trả lời diễn đàn không hợp lệ (ví dụ thân trống) không được lưu nhưng vẫn báo thành công (`201`, thư bị xóa khỏi hộp thư). | `app/models/mail_handler.rb:303` |
| BR-NTF-183 | News: cần `comment_news`. Nội dung trống thì thất bại. Trả lời một bình luận tạo bình luận mới trên cùng bản tin. File đính kèm bị bỏ qua. | `app/models/mail_handler.rb:312`, `:336` |
| BR-NTF-184 | `no_permission_check` bỏ kiểm tra quyền người gửi nhưng không bỏ kiểm tra trạng thái dự án và module, ở mọi loại. | `app/models/mail_handler.rb:292`, `:320` |

#### Từ khóa trong thân email

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-190 | Từ khóa là một dòng `{Nhãn}: {giá trị}`, không phân biệt hoa thường, cho phép khoảng trắng quanh dấu hai chấm. Chỉ dòng **đầu tiên** khớp được dùng, và dòng đó bị xóa khỏi thân. | `app/models/mail_handler.rb:415` |
| BR-NTF-191 | Nhãn chấp nhận: tên tiếng Anh của thuộc tính (`Assigned to`, `Start date`, `Is private`...), nhãn theo ngôn ngữ người gửi, nhãn theo ngôn ngữ mặc định (`Assignee`, `Mức ưu tiên`...). | `app/models/mail_handler.rb:416` |
| BR-NTF-192 | Từ khóa không nằm trong `allow_override` thì bị bỏ qua và **giữ nguyên trong thân**. | `app/models/mail_handler.rb:398` |
| BR-NTF-193 | Thuộc tính nhận từ khóa: `project`, `tracker`, `status`, `priority`, `category`, `assigned_to`, `fixed_version`, `start_date` và `due_date` (`YYYY-MM-DD`), `estimated_hours`, `done_ratio` (bội của 10, 0..100), `is_private`, `parent_issue`, và mọi custom field của issue. Giá trị sai định dạng thì dòng đó không được coi là từ khóa. | `app/models/mail_handler.rb:477` |
| BR-NTF-194 | `tracker`, `status`, `priority`, `category`, `fixed_version` so theo tên, không phân biệt hoa thường. `fixed_version` tìm trong các version dùng chung được với dự án. | `app/models/mail_handler.rb:485` |
| BR-NTF-195 | Có từ khóa nhưng không tìm thấy giá trị (ví dụ `Priority: nope`): thuộc tính bị bỏ qua, dòng vẫn bị xóa, và **không** quay về giá trị mặc định của tùy chọn. Riêng `project` có quay về (BR-NTF-160). | `app/models/mail_handler.rb:404`, `:485` |
| BR-NTF-196 | `assigned_to` tìm trong những người có thể được giao issue, theo thứ tự: login, địa chỉ email chính, hai từ đầu của giá trị lần lượt khớp `firstname` và `lastname` (chỉ với user), tên hiển thị (kể cả nhóm). Không phân biệt hoa thường. | `app/models/mail_handler.rb:699`, `app/models/principal.rb:187` |
| BR-NTF-197 | `is_private` nhận `1`, `0` và chữ "yes/no" theo ngôn ngữ mặc định hoặc ngôn ngữ người gửi. | `app/models/mail_handler.rb:502` |
| BR-NTF-198 | Custom field: tên trong `allow_override` dùng `_` thay khoảng trắng. **[QUIRK]** Nhãn trong thân là tên field đã "làm đẹp" (dấu `_` thành khoảng trắng, bỏ đuôi `_id`), nên field `My_field` phải viết `My field: ...`. | `app/models/mail_handler.rb:528`, `:416` |
| BR-NTF-199 | Mọi giá trị lấy được vẫn qua quy tắc quyền và workflow của issue. Giá trị không được phép bị bỏ qua, issue vẫn được tạo. | `app/models/mail_handler.rb:209`, `:257` |

#### Thân email và file đính kèm

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-205 | Chọn phần nội dung: `setting.mail_handler_preferred_body_part = plain` (mặc định) thì thử `text/plain` rồi `text/html`; `html` thì ngược lại. Phần rỗng thì thử loại kế tiếp. Email không chia phần thì dùng toàn thân. Không có gì thì thân rỗng. | `app/models/mail_handler.rb:541` |
| BR-NTF-206 | Có nhiều phần cùng loại (không phải file đính kèm) thì nối lại bằng CRLF. | `app/models/mail_handler.rb:564` |
| BR-NTF-207 | Chuyển về UTF-8 theo charset của phần đó. Ký tự không hợp lệ thay bằng `?`. | `app/models/mail_handler.rb:569`, `lib/redmine/codeset_util.rb:28` |
| BR-NTF-208 | Text thuần: bỏ khoảng trắng đầu dòng, trừ dòng mà sau khoảng trắng là `*` hoặc `#` (danh sách). | `app/models/mail_handler.rb:600` |
| BR-NTF-209 | HTML sang text theo bảng chuyển đổi dưới đây; các thẻ khác chỉ giữ chữ, thẻ khối thành xuống dòng, gộp khoảng trắng. | `lib/redmine/wiki_formatting/html_parser.rb:35` |
| BR-NTF-210 | Cắt thân: gặp dòng chỉ chứa một mẫu trong `setting.mail_handler_body_delimiters` (mỗi dòng một mẫu; trước nó cho phép khoảng trắng và `>`) thì bỏ từ dòng đó tới hết. Cắt **trước** khi tìm từ khóa. | `app/models/mail_handler.rb:667` |
| BR-NTF-211 | Mẫu thường: mỗi khoảng trắng trong mẫu khớp cả chỗ xuống dòng kèm dấu trích `>`. Bật `setting.mail_handler_enable_regex_delimiters` thì mỗi dòng là biểu thức chính quy; biểu thức lỗi thì ghi log và so như chuỗi thường. | `app/models/mail_handler.rb:670` |
| BR-NTF-212 | **[QUIRK]** Mẫu nằm ở dòng cuối cùng, không có xuống dòng theo sau, thì không bị cắt. | `app/models/mail_handler.rb:690` |
| BR-NTF-213 | File đính kèm: lưu mọi phần có tên file, kể cả ảnh nhúng `inline` và chữ ký `smime.p7s`. Bỏ file rỗng. Tham chiếu `cid:` trong thân HTML không được chuyển thành ảnh. | `app/models/mail_handler.rb:346` |
| BR-NTF-214 | Bỏ file có tên khớp `setting.mail_handler_excluded_filenames` (cách nhau dấu phẩy, khớp cả tên, không phân biệt hoa thường). Mặc định `*` là đại diện; bật `setting.mail_handler_enable_regex_excluded_filenames` thì là biểu thức chính quy. | `app/models/mail_handler.rb:361` |
| BR-NTF-215 | Khi lưu cài đặt, biểu thức chính quy sai ở hai setting trên bị từ chối với lỗi `not_a_regexp`; `mail_from` không phải địa chỉ email hợp lệ bị từ chối với lỗi `invalid`. | `app/models/setting.rb:164` |

Bảng chuyển HTML (khi `setting.text_formatting` không phải hai loại dưới thì chỉ `br` thành xuống dòng):

| Thẻ | `common_mark` | `textile` |
|---|---|---|
| `b`, `strong` | `**x**` | `*x*` |
| `i`, `em` | `*x*` | `_x_` |
| `u` | `_x_` | `+x+` |
| `strike` | `~~x~~` | `-x-` |
| `h1`..`h6` | `# x` .. `###### x` | `h1. x` .. `h6. x` |
| `th` | `*x*` + xuống dòng | như common_mark |
| `td` | `x` + xuống dòng | như common_mark |
| `a` có `href` | `[x](url)`, không có chữ thì `url` | `"x":url`, không có chữ thì `url` |
| `br` | xuống dòng | xuống dòng |
| `style` | bỏ | bỏ |

### 4.12. Webhook

#### Quản lý

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-220 | Webhook là tài nguyên cá nhân. Trang `/webhooks` chỉ liệt kê webhook của chính người xem, xếp theo `url`, kể cả với admin. | `app/controllers/webhooks_controller.rb:32`, `:79` |
| BR-NTF-221 | Trang `/admin/webhooks` liệt kê webhook của mọi người, xếp theo chủ rồi `url`, chỉ admin vào được. | `app/controllers/admin_controller.rb:52` |
| BR-NTF-222 | Mọi thao tác yêu cầu, theo thứ tự: đã đăng nhập (chưa thì chuyển tới trang đăng nhập); tính năng đang bật (`setting.webhooks_enabled`, sai thì `403`); có `use_webhooks` ở ít nhất một dự án hoặc là admin (sai thì `403`). | `app/controllers/webhooks_controller.rb:23` |
| BR-NTF-223 | Khi tính năng tắt, admin vẫn sửa và xóa được webhook có sẵn, nhưng không tạo mới và không xem được `/webhooks`. | `app/controllers/webhooks_controller.rb:24`, `:91` |
| BR-NTF-224 | Sửa/xóa: chủ webhook hoặc admin. Người khác nhận `404`. Admin sửa không làm đổi chủ. | `app/models/webhook.rb:102`, `app/controllers/webhooks_controller.rb:73` |
| BR-NTF-225 | Tạo, sửa, xóa yêu cầu xác nhận lại mật khẩu (sudo mode). | `app/controllers/webhooks_controller.rb:30` |
| BR-NTF-226 | Trường được gán từ yêu cầu: `url`, `secret`, `active`, `events`, `project_ids`. | `app/models/webhook.rb:111` |
| BR-NTF-227 | `secret` của người khác không hiện trên form. Admin gửi `secret` trống khi sửa webhook người khác thì **giữ nguyên** secret cũ. Chủ webhook gửi trống thì xóa secret. | `app/models/webhook.rb:113`, `app/views/webhooks/_form.html.erb` |
| BR-NTF-228 | Mỗi lần lưu, danh sách dự án bị lọc còn những dự án active mà **chủ webhook** có `use_webhooks`. Dự án không hợp lệ bị bỏ lặng lẽ, không báo lỗi. | `app/models/webhook.rb:128`, `:169` |
| BR-NTF-229 | Phần tử rỗng trong `events` bị bỏ. Có sự kiện không hỗ trợ thì lỗi `invalid` trên `events`. Webhook không có sự kiện hoặc không có dự án vẫn lưu được, chỉ là không bao giờ kích hoạt. | `app/models/webhook.rb:202` |
| BR-NTF-230 | Không có REST API để quản lý webhook. | `config/routes.rb:38`, `app/controllers/webhooks_controller.rb:20` |

#### Kích hoạt

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-235 | Sự kiện hỗ trợ: `created`, `updated`, `deleted` cho 5 loại `issue`, `time_entry`, `news`, `version`, `wiki_page` (15 sự kiện). | `lib/redmine/acts/webhookable.rb:28`; khai báo tại `app/models/issue.rb:63`, `time_entry.rb:49`, `news.rb:40`, `version.rb:144`, `wiki_page.rb:50` |
| BR-NTF-236 | Sự kiện chỉ phát **sau khi giao dịch DB hoàn tất**. Giao dịch bị hủy thì không phát. | `lib/redmine/acts/webhookable.rb:35` |
| BR-NTF-237 | Webhook được chọn khi: tính năng bật; `active`; chủ đang active; webhook gắn với **đúng** dự án của đối tượng (không tính dự án con); có đăng ký sự kiện; chủ **nhìn thấy đối tượng**; chủ có `use_webhooks` trên dự án đó. | `app/models/webhook.rb:139`, `:153` |
| BR-NTF-238 | `use_webhooks` không phải quyền đọc nên dự án đã đóng hoặc lưu trữ không phát webhook. | `app/models/webhook.rb:159`, `app/models/project.rb:774` |
| BR-NTF-239 | Payload được dựng và chốt **ngay lúc phát**, theo quyền nhìn của chủ webhook, mỗi webhook một payload riêng. | `app/models/webhook.rb:142`, `app/models/webhook_payload.rb:64` |
| BR-NTF-240 | Xóa file đính kèm của issue bằng AJAX chỉ lưu journal mà không lưu issue; vẫn phải phát `issue.updated`. | `app/models/issue.rb:2024` |
| BR-NTF-241 | **[QUIRK]** `updated` phát ở mọi lần lưu bản ghi thành công, kể cả khi **không có gì thay đổi**. Một thao tác có thể phát nhiều `issue.updated` (ví dụ thêm issue con phát cho issue cha hai lần, một lần có `journal`, một lần không). Bên nhận phải chịu được trùng lặp. | `lib/redmine/acts/webhookable.rb:37` |
| BR-NTF-242 | Sửa nội dung trang wiki phát `wiki_page.updated`, đổi tên trang cũng vậy. | `app/models/wiki_page.rb:252` |
| BR-NTF-243 | Cập nhật hàng loạt trực tiếp ở DB (bộ đếm bình luận, gỡ category, chuyển activity...) không phát webhook. | `lib/redmine/acts/webhookable.rb:32` |
| BR-NTF-244 | Xóa issue phát `issue.deleted` cho nó và từng issue con, và `time_entry.deleted` cho từng time entry bị xóa theo. | `app/models/issue.rb:42`, `lib/redmine/nested_set/issue_nested_set.rb:134` |
| BR-NTF-245 | **[QUIRK]** Xóa cả dự án **không** phát sự kiện `deleted` nào cho dữ liệu bên trong, vì liên kết dự án-webhook đã bị xóa khi giao dịch hoàn tất. | `app/models/project.rb:63`, `app/models/webhook.rb:153` |
| BR-NTF-246 | Chuyển issue sang dự án khác: chỉ webhook của dự án **mới** nhận `issue.updated`. | `app/models/webhook.rb:157` |

#### Payload

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-250 | Khung: `type`, `timestamp`, `data.{loại}`. `data.{loại}` giống phần thân REST API "xem một đối tượng" của loại đó, **không** có các phần tùy chọn `include` (file đính kèm, journal, watcher...). | `lib/redmine/acts/webhookable.rb:52` |
| BR-NTF-251 | `timestamp` (ISO 8601): `created` → `created_on`; `updated` → `updated_on`; `deleted` → thời điểm phát. News không có `updated_on` nên `updated` dùng thời điểm phát. | `lib/redmine/acts/webhookable.rb:71`, `app/models/concerns/news/webhookable.rb` |
| BR-NTF-252 | `issue.updated` có thêm `data.journal` khi lần lưu tạo journal mà chủ webhook nhìn thấy; khi đó `timestamp` = `journal.created_on`. | `app/models/concerns/issue/webhookable.rb` |
| BR-NTF-253 | `journal.details` chỉ gồm thay đổi chủ webhook nhìn thấy. Giá trị là giá trị thô trong DB (id dạng chuỗi), không phải tên. | `app/models/concerns/issue/webhookable.rb` |
| BR-NTF-254 | Chủ webhook không thấy ghi chú riêng tư: sự kiện vẫn phát, chỉ thiếu khóa `journal`. | `app/models/concerns/issue/webhookable.rb` |
| BR-NTF-255 | **[QUIRK]** Ghi chú riêng tư kèm thay đổi thuộc tính (BR-NTF-083): payload chỉ có journal của ghi chú với `details` rỗng. Chi tiết thay đổi thuộc tính **không** có trong webhook nào. | `app/models/journal.rb:338`, `app/models/concerns/issue/webhookable.rb` |
| BR-NTF-256 | **[QUIRK]** `spent_hours`, `total_spent_hours` của issue và `estimated_hours`, `spent_hours` của version không bao giờ có trong payload, dù chủ webhook có quyền xem, vì phép kiểm tra quyền chạy thiếu ngữ cảnh dự án. | `app/views/issues/show.api.rsb`, `app/views/versions/show.api.rsb`, `app/models/webhook_payload.rb:64` |
| BR-NTF-257 | `wiki_page` không có `id`; nhận diện bằng `title` + `project`. | `app/views/wiki/show.api.rsb` |

Ví dụ `issue.updated` (chạy thật trên hệ thống, đã đổi tên):

```json
{
  "type": "issue.updated",
  "timestamp": "2026-12-30T12:03:31Z",
  "data": {
    "issue": {
      "id": 4,
      "project": {"id": 1, "name": "P1"},
      "tracker": {"id": 1, "name": "Bug"},
      "status": {"id": 2, "name": "In Progress", "is_closed": false},
      "priority": {"id": 1, "name": "Low"},
      "author": {"id": 6, "name": "Alice X"},
      "subject": "WH",
      "description": "d",
      "start_date": null,
      "due_date": null,
      "done_ratio": 0,
      "is_private": false,
      "estimated_hours": null,
      "total_estimated_hours": null,
      "custom_fields": [{"id": 1, "name": "CF1", "value": "v"}],
      "created_on": "2026-12-30T12:03:31Z",
      "updated_on": "2026-12-30T12:03:31Z",
      "closed_on": null
    },
    "journal": {
      "id": 5,
      "created_on": "2026-12-30T12:03:31Z",
      "notes": "note",
      "user": {"id": 6, "name": "Alice X"},
      "details": [
        {"property": "attr", "prop_key": "status_id", "old_value": "1", "value": "2"}
      ]
    }
  }
}
```

Trường của từng loại (khóa liên kết chỉ có khi có giá trị; `custom_fields` chỉ có khi có field nhìn thấy được):

| Loại | Trường |
|---|---|
| `issue` | như ví dụ, thêm `assigned_to{id,name}`, `category{id,name}`, `fixed_version{id,name}`, `parent{id}` |
| `time_entry` | `id`, `project{id,name}`, `issue{id}`, `user{id,name}`, `activity{id,name}`, `hours` (số, làm tròn 2 chữ số), `comments`, `spent_on`, `created_on`, `updated_on`, `custom_fields` |
| `news` | `id`, `project`, `author`, `title`, `summary` (khi có), `description`, `created_on` |
| `version` | `id`, `project`, `name`, `description`, `status`, `due_date`, `sharing`, `wiki_page_title`, `custom_fields`, `created_on`, `updated_on` |
| `wiki_page` | `title`, `parent{title}`, `text`, `version`, `author`, `comments`, `project`, `created_on`, `updated_on` |

#### Gửi đi

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-260 | Job đọc lại webhook lúc chạy: webhook đã xóa hoặc chủ không còn active thì bỏ. `url` và `secret` lấy theo giá trị **hiện tại**, payload theo giá trị đã chốt. | `app/jobs/webhook_job.rb:21` |
| BR-NTF-261 | Job **không** kiểm tra lại `active`, `setting.webhooks_enabled` hay quyền. Tắt webhook không hủy các lần gửi đang chờ. | `app/jobs/webhook_job.rb:21` |
| BR-NTF-262 | Gửi `POST` với `Content-Type: application/json`, `User-Agent: Redmine`, `Accept: */*`. URL có `user:pass@` thì gửi Basic Auth. | `app/models/webhook.rb:28`, `:62` |
| BR-NTF-263 | Có `secret` thì thêm `X-Redmine-Signature-256: sha256=<hex HMAC-SHA256(secret, thân yêu cầu)>`, tính trên đúng chuỗi byte được gửi. | `app/models/webhook.rb:87` |
| BR-NTF-264 | Thời gian chờ kết nối, đọc, ghi: mỗi loại 60 giây. | `app/models/webhook.rb:42` |
| BR-NTF-265 | Phân giải tên miền và kiểm tra SSRF **lại** ngay trước khi gửi, rồi kết nối đúng IP đã kiểm tra (chống đổi DNS). Bất kỳ IP nào không hợp lệ thì không gửi. | `app/models/webhook.rb:36`, `:81` |
| BR-NTF-266 | Thử lần lượt từng IP. Chỉ chuyển sang IP kế tiếp khi **chưa kết nối được** (gồm lỗi TLS). Đã gửi yêu cầu rồi thì không thử IP khác. | `app/models/webhook.rb:36` |
| BR-NTF-267 | Thành công = HTTP 2xx. Mã khác, kể cả chuyển hướng 3xx (không đi theo), là thất bại. | `app/models/webhook.rb:67` |
| BR-NTF-268 | Thất bại chỉ ghi log cảnh báo. **Không có cơ chế gửi lại**, không tự tắt webhook, không báo cho chủ. | `app/models/webhook.rb:192`, `app/jobs/webhook_job.rb:20` |
| BR-NTF-269 | Không bảo đảm thứ tự giữa các lần gửi. | `app/models/webhook.rb:144` |

#### Kiểm tra địa chỉ (chống SSRF)

Áp dụng khi lưu (lỗi `invalid` trên `url`) và trước mỗi lần gửi (phần host/IP).

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-NTF-275 | Chỉ nhận `http` và `https`. | `lib/webhook_endpoint_validator.rb:59` |
| BR-NTF-276 | Cổng trong 1..65535 và không thuộc danh sách "bad ports" của chuẩn WHATWG Fetch. | `lib/webhook_endpoint_validator.rb:55`, `:124` |
| BR-NTF-277 | Tên máy phải phân giải được **lúc lưu**. Mọi IP trả về đều phải hợp lệ; một IP xấu làm hỏng cả địa chỉ. | `lib/webhook_endpoint_validator.rb:96` |
| BR-NTF-278 | Luôn chặn: `0.0.0.0`, `::`, loopback, link-local, và `224.0.0.0/24`. IPv6 ánh xạ IPv4 được quy về IPv4 trước khi xét. Vì xét sau phân giải nên các cách viết lạ (`2130706433`, `0x7f000001`, `127.1`) cũng bị chặn. | `lib/webhook_endpoint_validator.rb:104` |
| BR-NTF-279 | **[QUIRK]** Mạng riêng (`10/8`, `172.16/12`, `192.168/16`, `fc00::/7`) và multicast ngoài `224.0.0.0/24` **không** bị chặn mặc định. Quản trị viên phải khai báo `webhook_blocklist` trong file cấu hình. | `lib/webhook_endpoint_validator.rb:107`, `configuration.yml.example` dòng 229 (thư mục `config`) |
| BR-NTF-280 | `webhook_blocklist` nhận IP, dải CIDR, tên máy chính xác, hoặc `*.example.com` (chặn cả `example.com` và mọi tên con). Không phân biệt hoa thường. | `lib/webhook_endpoint_validator.rb:63` |

Danh sách cổng bị cấm: 1, 7, 9, 11, 13, 15, 17, 19, 20, 21, 22, 23, 25, 37, 42, 43, 53, 69, 77, 79, 87, 95, 101, 102, 103, 104, 109, 110, 111, 113, 115, 117, 119, 123, 135, 137, 139, 143, 161, 179, 389, 427, 465, 512, 513, 514, 515, 526, 530, 531, 532, 540, 548, 554, 556, 563, 587, 601, 636, 989, 990, 993, 995, 1719, 1720, 1723, 2049, 3659, 4045, 4190, 5060, 5061, 6000, 6566, 6665, 6666, 6667, 6668, 6669, 6679, 6697, 10080.

## 5. Thuật toán

### 5.1. `notify_about?(user, object)`

```text
function notifyAbout(user, object):
    m = user.mail_notification
    if m == 'all':               return true
    if m is empty or m == 'none': return false

    if object is News:           return true
    if object is Issue:
        isAuthor   = object.author == user
        isAssignee = user is assignee, or member of the assignee group,
                     same test for object.previousAssignee
        switch m:
            'selected', 'only_my_events': return isAuthor or isAssignee
            'only_assigned':              return isAssignee
            'only_owner':                 return isAuthor
            'only_my_watches':            return object is watched by user or one of user's groups
    return false      // other object types
```

Mức `selected` được xử lý bởi PNU (cờ theo dự án); hàm này chỉ lo phần "issue của tôi" ở các dự án không được chọn.

### 5.2. Người nhận email sửa issue

```text
function recipientsOfJournal(journal):
    issue = journal.issue

    direct = [issue.author, issue.assignee, issue.previousAssignee], drop nulls, expand groups, unique
    direct = direct where user.active and notifyAbout(user, issue)

    users = direct
          + activeMembers(project) where member.mail_notification or user.mail_notification == 'all'
    if issue.priority.isHigh:
        users += activeMembers(project) where user.pref.notify_about_high_priority_issues
    users = unique(users) where issue.visibleTo(user)

    watchers = activeUsers(expandGroups(issue.watchers))
               where hasMail and mail_notification != 'none' and issue.visibleTo(user)

    if journal.private_notes:
        users, watchers = each where user can view_private_notes in project

    noteMentions = newly mentioned in journal.notes
                   where hasMail and mail_notification != 'none' and journal.visibleTo(user)
    if journal.private_notes: noteMentions = where user can view_private_notes
    descMentions = newly mentioned in issue.description by this save
                   where hasMail and mail_notification != 'none' and issue.visibleTo(user)

    // descMentions is NOT filtered by view_private_notes, see BR-NTF-076
    all = unique(users + watchers + noteMentions + descMentions)
    return all where journal.notes not blank or journal.visibleDetails(user) not empty
    // no_self_notified is applied later, when each mail is built
```

### 5.3. Dựng một email

```text
function buildMail(recipient, author, content):
    actAs(recipient); setLanguage(recipient.language or setting.default_language)
    to = [a.address for a in recipient.email_addresses if a.is_default or a.notify]
    if author is logged in and author.pref.no_self_notified:
        to = to - all addresses of author
    if to is empty: discard
    else: set headers (4.2), render text and, unless setting.plain_text_mail, html; deliver
    restore previous user and language
```

### 5.4. Làm sạch thân email nhận

```text
body = first non-empty of preferred mime types, attachments excluded, parts joined by CRLF
       (html converted to text; plain text has leading spaces removed)
delimiters = non-blank lines of setting.mail_handler_body_delimiters
if delimiters not empty:
    if text_formatting == 'common_mark' and config.common_mark_enable_hardbreaks == false:
        append two spaces before every line break (keeps line breaks when rendered)
    remove everything from the first line matching  ^(space|'>')* DELIM space* NEWLINE  to the end
body = trim(body)
// keyword extraction then removes the matched "Label: value" lines from body
```

## 6. Luồng xử lý

### 6.1. Quyết định `notify_about?`

```mermaid
flowchart TD
    A["notify_about?(đối tượng)"] --> B{"mail_notification"}
    B -->|"all"| Y["Có"]
    B -->|"none hoặc rỗng"| N["Không"]
    B -->|"mức khác"| C{"Loại đối tượng"}
    C -->|"News"| Y
    C -->|"loại khác"| N
    C -->|"Issue"| D{"Mức cụ thể"}
    D -->|"selected, only_my_events"| E{"Là author, assignee<br/>hoặc assignee trước đó?"}
    D -->|"only_assigned"| F{"Là assignee<br/>hoặc assignee trước đó?"}
    D -->|"only_owner"| G{"Là author?"}
    D -->|"only_my_watches"| H{"Đang theo dõi<br/>(trực tiếp hoặc qua nhóm)?"}
    E -->|"đúng"| Y
    F -->|"đúng"| Y
    G -->|"đúng"| Y
    H -->|"đúng"| Y
    E -->|"sai"| N
    F -->|"sai"| N
    G -->|"sai"| N
    H -->|"sai"| N
```

"Là assignee" tính cả trường hợp issue giao cho nhóm mà người đó thuộc về.

### 6.2. Thông báo tạo issue

```mermaid
sequenceDiagram
    actor U as Người tạo
    participant I as Issue
    participant W as Tự theo dõi
    participant R as Tính recipient
    participant Q as Hàng đợi
    participant M as Dựng email
    participant S as SMTP
    U->>I: Lưu issue
    I->>I: Tìm người được nhắc trong description
    I->>I: Giao dịch DB hoàn tất
    I->>W: Thêm author, assignee theo auto_watch_on
    alt notify tắt hoặc issue_added không bật
        I-->>U: Kết thúc, không gửi email
    else được phép gửi
        I->>R: Mặc định + người theo dõi + người được nhắc
        R->>R: Bỏ trùng, bỏ người không nhìn thấy issue
        loop mỗi recipient
            R->>Q: Một job
        end
        I-->>U: Trả kết quả, không chờ gửi mail
        loop mỗi job
            Q->>M: Đóng vai recipient, đổi ngôn ngữ
            M->>M: Bỏ địa chỉ author nếu no_self_notified
            opt còn địa chỉ nhận
                M->>S: Gửi
            end
        end
    end
```

### 6.3. Thông báo sửa issue

```mermaid
flowchart TD
    A["Journal được tạo"] --> A1["Ghi chú riêng tư kèm thay đổi:<br/>tách thành 2 journal, mỗi journal chạy luồng này"]
    A1 --> A2["Tự theo dõi: người viết, assignee"]
    A2 --> B{"journal.notify bật?"}
    B -->|"không"| X["Không gửi"]
    B -->|"có"| C{"issue_updated bật?"}
    C -->|"có"| E["Tính recipient"]
    C -->|"không"| D{"Có cờ con bật và khớp<br/>note, status, assignee, priority,<br/>fixed_version, attachment?"}
    D -->|"không"| X
    D -->|"có"| E
    E --> F["Author, assignee, assignee cũ<br/>thỏa notify_about?"]
    E --> G["PNU + thành viên nhận<br/>issue ưu tiên cao"]
    E --> H["Người theo dõi"]
    E --> I["Người mới được nhắc<br/>trong notes, description"]
    F --> J["Hợp lại, bỏ trùng,<br/>phải nhìn thấy issue"]
    G --> J
    H --> J
    I --> J
    J --> K{"Ghi chú riêng tư?"}
    K -->|"có"| L["Giữ người có view_private_notes<br/>(trừ người được nhắc trong description)"]
    K -->|"không"| M
    L --> M{"Với từng người: có ghi chú<br/>hoặc thấy ít nhất 1 thay đổi?"}
    M -->|"không"| X2["Bỏ người đó"]
    M -->|"có"| N["Tạo job email"]
```

Bước lọc `view_private_notes` **không** áp dụng cho người được nhắc trong `description`, xem lỗi lộ dữ liệu ở BR-NTF-076.

### 6.4. Tiếp nhận và phân loại email

```mermaid
flowchart TD
    A["Email thô + tùy chọn"] --> B{"From trùng mail_from?"}
    B -->|"có"| X["Thất bại: bỏ qua"]
    B -->|"không"| C{"Email tự động?<br/>Auto-Submitted, X-Autoreply"}
    C -->|"có"| X
    C -->|"không"| D["Xác định người gửi<br/>(xem 6.5)"]
    D -->|"bị loại"| X
    D -->|"có user"| E{"In-Reply-To / References<br/>khớp redmine.loại-id?"}
    E -->|"issue"| I["Trả lời issue"]
    E -->|"journal"| J{"Journal còn tồn tại?"}
    J -->|"còn"| I
    J -->|"không, tiêu đề có #id"| I
    J -->|"không"| X
    E -->|"message"| M["Trả lời chủ đề gốc"]
    E -->|"news, comment"| N["Thêm bình luận tin"]
    E -->|"loại khác"| X
    E -->|"không khớp"| F{"Tiêu đề"}
    F -->|"[... #123]"| I
    F -->|"[... msg45]"| M
    F -->|"không khớp"| T["Tạo issue mới"]
    I --> P{"Dự án cho phép,<br/>đủ quyền, dữ liệu hợp lệ?"}
    M --> P
    N --> P
    T --> P
    P -->|"không"| X
    P -->|"có"| OK["Lưu, phát thông báo,<br/>thêm file đính kèm"]
```

### 6.5. Người gửi không có tài khoản

```mermaid
flowchart TD
    A["Tìm user theo địa chỉ From"] --> B{"Tìm thấy?"}
    B -->|"có"| C{"active?"}
    C -->|"có"| OK["Đóng vai user, sang bước phân loại"]
    C -->|"không: locked, registered"| X["Bỏ email"]
    B -->|"không"| D{"unknown_user"}
    D -->|"accept"| E["Dùng người ẩn danh"]
    E --> OK
    D -->|"ignore hoặc không đặt"| X
    D -->|"create"| F["Tạo user từ địa chỉ và tên hiển thị"]
    F --> G{"Lưu được?"}
    G -->|"không"| X
    G -->|"có"| H["Thêm vào default_group"]
    H --> I{"no_account_notice?"}
    I -->|"không đặt"| K["Gửi login và mật khẩu"]
    I -->|"= 1"| OK
    K --> OK
```

### 6.6. Tạo issue từ email

```mermaid
flowchart TD
    A["Bắt đầu"] --> B{"project_from_subaddress<br/>khớp To, Cc, Bcc?"}
    B -->|"có"| P["Có dự án"]
    B -->|"không"| C{"Từ khóa Project được phép<br/>và khớp identifier?"}
    C -->|"có"| P
    C -->|"không"| D{"issue[project] hợp lệ?"}
    D -->|"có"| P
    D -->|"không"| X["Thất bại: thiếu thông tin"]
    P --> E{"Dự án active và<br/>bật issue tracking?"}
    E -->|"không"| X2["Thất bại: không được phép"]
    E -->|"có"| F{"no_permission_check<br/>hoặc có add_issues?"}
    F -->|"không"| X2
    F -->|"có"| G["Làm sạch thân, rút từ khóa,<br/>gán thuộc tính theo quyền"]
    G --> H["subject, description,<br/>ngày mặc định, riêng tư"]
    H --> I["Thêm watcher từ To, Cc nếu đủ quyền"]
    I --> J{"Hợp lệ?"}
    J -->|"không"| X3["Thất bại: chỉ ghi log"]
    J -->|"có"| K["Lưu issue, phát thông báo"]
    K --> L["Thêm file, bỏ file rỗng và file bị loại trừ"]
```

### 6.7. Webhook từ lúc phát tới lúc gửi

```mermaid
sequenceDiagram
    participant O as Đối tượng
    participant T as Bộ phát
    participant Q as Hàng đợi
    participant J as Job gửi
    participant E as Máy nhận
    O->>T: created / updated / deleted sau khi DB commit
    alt webhooks_enabled tắt
        T-->>O: Dừng
    else đang bật
        T->>T: Lọc active, chủ active, dự án, sự kiện,<br/>visible?, use_webhooks
        loop mỗi webhook khớp
            T->>T: Dựng payload theo quyền của chủ
            T->>Q: hook_id + payload JSON
        end
    end
    Q->>J: Chạy job
    alt webhook đã xóa hoặc chủ không active
        J-->>Q: Bỏ
    else hợp lệ
        J->>J: Phân giải tên miền, kiểm tra mọi IP
        loop từng IP cho tới khi kết nối được
            J->>E: Mở kết nối, tối đa 60 giây
        end
        alt không kết nối được IP nào
            J->>J: Ghi log lỗi, kết thúc
        else đã kết nối
            J->>E: POST JSON + chữ ký nếu có secret
            alt HTTP 2xx
                E-->>J: Thành công
            else mã khác, timeout, đứt kết nối
                J->>J: Ghi log lỗi, không gửi lại
            end
        end
    end
```

"Thử lại" duy nhất là chuyển sang IP kế tiếp khi chưa kết nối được. Nếu bản viết lại muốn thêm gửi lại theo thời gian, đó là tính năng mới.

### 6.8. Nhắc hạn

```mermaid
flowchart TD
    A["Cron gọi send_reminders"] --> B{"project, tracker, version<br/>đã cho có tồn tại?"}
    B -->|"không"| X["Dừng với lỗi"]
    B -->|"có"| C["Issue mở, có assignee, dự án active,<br/>due_date <= hôm nay + days,<br/>khớp bộ lọc"]
    C --> D["Gom theo assignee"]
    D --> E["Assignee là nhóm:<br/>cộng issue cho từng user trong nhóm"]
    E --> F{"User active và còn issue<br/>nhìn thấy được?"}
    F -->|"không"| G["Bỏ qua"]
    F -->|"có"| H["Xếp theo due_date, id"]
    H --> I["Gửi 1 email cho mỗi người, đồng bộ"]
```

## 7. Tác động phụ và xóa dây chuyền

| Hành động | Hệ quả trong module này |
|---|---|
| Xóa user | Xóa mọi webhook, địa chỉ email, tùy chọn của user đó. Nếu là admin active thì báo mọi admin còn lại |
| Khóa user | Không nhận email thông báo; webhook của họ ngừng phát và các lần đang chờ bị bỏ; email họ gửi tới bị bỏ qua |
| Xóa dự án | Xóa liên kết dự án-webhook, webhook vẫn còn |
| Chủ webhook mất `use_webhooks` | Webhook ngừng phát ngay. Liên kết dự án chỉ bị gỡ ở lần lưu webhook kế tiếp |
| Lưu trữ hoặc đóng dự án | Ngừng nhận email tạo issue/ghi chú, ngừng webhook, ngừng nhắc hạn |
| Xóa đối tượng khi job email còn chờ | Job không nạp lại được đối tượng nên thất bại, không gửi email. **[RAILS]** |
| Đổi địa chỉ email hoặc mật khẩu | Ngoài email bảo mật còn hủy phiên và token, xem [02-accounts.md](02-accounts.md) |
| Nhận email thành công | Phát thông báo và webhook như thao tác trên web |

**[RAILS]** Hàng đợi mặc định chạy trong tiến trình ứng dụng, khởi động lại sẽ mất job đang chờ. Ở production, trang thông tin hệ thống cảnh báo khi vẫn dùng loại này (`app/controllers/admin_controller.rb:91`). Bản viết lại nên dùng hàng đợi bền vững.

## 8. Setting và permission liên quan

| Setting | Mặc định | Dùng ở |
|---|---|---|
| `mail_from` | `redmine@example.net` | From, List-Id, Message-ID, chống vòng lặp |
| `plain_text_mail` | tắt | BR-NTF-011 |
| `show_status_changes_in_mail_subject` | bật | bảng 4.3 |
| `notified_events` | `issue_added`, `issue_updated` | mục 4.6 |
| `emails_header`, `emails_footer` | trống; đoạn văn mẫu | BR-NTF-012 |
| `host_name`, `protocol`, `app_title` | `localhost:3000`, `http`, `Redmine` | URL, header, tiêu đề |
| `default_language` | `en` | ngôn ngữ email, nhãn từ khóa |
| `default_notification_option` | `only_assigned` | user mới |
| `default_users_no_self_notified` | bật | user mới |
| `default_users_auto_watch_on` | `issue_created`, `issue_contributed_to` | user mới |
| `mail_handler_api_enabled`, `mail_handler_api_key` | tắt, trống | BR-NTF-120 |
| `mail_handler_body_delimiters`, `mail_handler_enable_regex_delimiters` | trống, tắt | BR-NTF-210 |
| `mail_handler_excluded_filenames`, `mail_handler_enable_regex_excluded_filenames` | trống, tắt | BR-NTF-214 |
| `mail_handler_preferred_body_part` | `plain` | BR-NTF-205 |
| `webhooks_enabled` | tắt | mục 4.12 |

Cấu hình trong file (không sửa được trên web): `email_delivery` (cách gửi mail), `webhook_blocklist`, `common_mark_enable_hardbreaks`.

| Permission | Dùng để |
|---|---|
| `view_issues`, `view_news`, `view_documents`, `view_files`, `view_messages`, `view_wiki_pages` | lọc người nhận theo khả năng nhìn thấy |
| `view_private_notes` | nhận email và webhook có ghi chú riêng tư |
| `add_issues`, `add_issue_notes`, `add_messages`, `comment_news` | gửi email vào hệ thống |
| `add_issue_watchers` | thêm watcher từ To/Cc |
| `use_webhooks` (chỉ thành viên) | tạo webhook và để webhook phát trên dự án |

## 9. Kịch bản nghiệm thu

### Email gửi đi

| # | Given | When | Then |
|---|---|---|---|
| 1 | Author ở mức `only_my_events`, bật `no_self_notified`; thành viên B mức `all` | Author tạo issue | Chỉ B nhận email |
| 2 | Như trên, issue ưu tiên cao, author bật `notify_about_high_priority_issues` | Author tạo issue | Author vẫn không nhận |
| 3 | Thành viên mức `none`, bật `notify_about_high_priority_issues` | Có issue ưu tiên cao | Người đó nhận email |
| 4 | A, B đều mức `only_assigned` | Đổi assignee từ A sang B | Cả A và B nhận email |
| 5 | Như trên, sau đó | Lưu issue thêm một lần có ghi chú | Chỉ B nhận; A không |
| 6 | User mức `only_assigned` theo dõi issue | Có ghi chú mới | User nhận email |
| 7 | Watcher không còn `view_issues` | Có cập nhật | Không nhận |
| 8 | Nhóm theo dõi issue, trong nhóm có user bị khóa | Có cập nhật | User bị khóa không nhận, người khác nhận |
| 9 | Journal riêng tư; C là thành viên không có `view_private_notes` | Thêm ghi chú riêng tư | C không nhận |
| 10 | Ghi chú riêng tư kèm đổi `subject`; D có `view_private_notes`, mức `all` | Lưu | D nhận 2 email, `Message-ID` theo 2 journal, cùng `References` tới issue |
| 11 | Custom field ẩn với user mức `all` | Chỉ đổi field đó | Journal được tạo, user không nhận email |
| 12 | `notified_events = [issue_status_updated]` | Thêm ghi chú không đổi status | Không gửi email |
| 13 | User có địa chỉ phụ `notify = false` và một địa chỉ phụ `notify = true` | Có thông báo | `To` gồm địa chỉ chính và địa chỉ bật |
| 14 | Recipient dùng tiếng Pháp, author dùng tiếng Anh | Tạo issue | Email cho recipient bằng tiếng Pháp; ngôn ngữ phiên của author không đổi |
| 15 | Mức `only_assigned`, không theo dõi gì | Dự án có tin mới, bật `news_added` | Vẫn nhận email |
| 16 | Dự án riêng tư; user theo dõi module `news` nhưng đã rời dự án | Có tin mới | Không nhận |
| 17 | `mail_from = "Foo <foo@bar.org>"` | Có thông báo ở dự án `p1` | `From` giữ `Foo <foo@bar.org>`, `List-Id: <p1.foo.bar.org>` |
| 18 | Description có `@bob`; sửa thêm `@carol` | Lưu | Chỉ carol được tính là người mới được nhắc |
| 19 | Issue quá hạn 3 ngày, assignee mức `none` | Chạy nhắc hạn | Assignee nhận email có issue đó |
| 20 | Đổi địa chỉ email `a@x` thành `b@x` | Lưu | Email bảo mật gửi tới cả `a@x` |

### Email nhận vào

| # | Given | When | Then |
|---|---|---|---|
| 21 | Không đặt `unknown_user` | Người lạ gửi email | Trả thất bại, không tạo gì |
| 22 | `unknown_user=accept`, dự án riêng tư | Người lạ gửi email | Thất bại; thêm `no_permission_check=1` thì tạo issue với author ẩn danh |
| 23 | `unknown_user=accept, no_permission_check=1`, dự án đã đóng | Gửi email | Vẫn thất bại |
| 24 | `unknown_user=create`, địa chỉ `foo+bar@example.net` | Gửi email | Login dạng `user` + 12 hex, mức `only_my_events` |
| 25 | Tiêu đề `Re: [12345#1][bogus#1][Feature request #2] X` | Gửi | Ghi chú vào issue 2 |
| 26 | Tiêu đề `Re: #2 X` không có ngoặc vuông | Gửi | Tạo issue mới |
| 27 | Trả lời journal đã xóa, tiêu đề không có id | Gửi | Thất bại |
| 28 | Trả lời ghi chú riêng tư | Gửi | Ghi chú mới riêng tư |
| 29 | `allow_override=priority`, `issue[priority]=Urgent`, thân có `Priority: nope` | Gửi | Issue có mức ưu tiên mặc định của hệ thống, không phải `Urgent` |
| 30 | Người gửi dùng tiếng Việt, `allow_override=priority`, thân `Mức ưu tiên: Urgent` | Gửi | `priority = Urgent` |
| 31 | Mẫu cắt `--- Reply above ---`; thân có `> ---  Reply` xuống dòng `> above ---` | Gửi | Thân bị cắt từ dòng đó |
| 32 | `mail_handler_excluded_filenames = "*.vcf, *.jpg"` | Email có `a.JPG` | File bị bỏ, issue vẫn tạo |
| 33 | Người gửi thiếu `add_issue_watchers`, có Cc tới user khác | Gửi | Issue tạo được, Cc không thành watcher |
| 34 | Email có `Auto-Submitted: auto-forwarded` | Gửi | Xử lý bình thường |
| 35 | Trả lời chủ đề đã khóa | Gửi | Thất bại |

### Webhook

| # | Given | When | Then |
|---|---|---|---|
| 36 | Chủ webhook không nhìn thấy issue riêng tư | Issue đó thay đổi | Không phát |
| 37 | Webhook gắn dự án cha | Issue ở dự án con thay đổi | Không phát |
| 38 | `secret = "It's a Secret to Everybody"`, thân `Hello, World!` | Ký | `sha256=757107ea0eb2509fc211221cce984b8a37570b6d7586c22c46f4379c8b043e17` |
| 39 | Máy nhận trả 500, tên miền có 2 IP | Gửi | Gửi đúng 1 lần, ghi log, không thử IP thứ hai |
| 40 | IP thứ nhất từ chối kết nối | Gửi | Dùng IP thứ hai |
| 41 | URL `http://2130706433/`, `http://[::ffff:127.0.0.1]/`, `http://example.com:22` | Lưu | Lỗi `invalid` trên `url` |
| 42 | URL `http://10.0.0.1/`, không cấu hình blocklist | Lưu | Lưu được; có `10.0.0.0/8` trong blocklist thì lỗi |
| 43 | Admin sửa `url` webhook người khác, để trống `secret` | Lưu | `secret` và chủ không đổi |
| 44 | Tắt `webhooks_enabled` | Admin mở `/webhooks` và mở sửa một webhook | `403` với danh sách, `200` với trang sửa |
| 45 | Chủ webhook mất `use_webhooks` | Lưu lại webhook | Danh sách dự án thành rỗng, không báo lỗi |
