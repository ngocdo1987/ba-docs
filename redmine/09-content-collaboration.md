# 09. Nội dung và cộng tác

Mã rule: `BR-CNT-xxx`. Quy ước chung xem [CONVENTIONS.md](CONVENTIONS.md).

## 1. Mục đích và phạm vi

Tài liệu này gồm wiki, news và comment, document, trang Files, forum (board/message), file đính kèm (attachment), người theo dõi (watcher), reaction và mention. Phần định dạng văn bản (Markdown/Textile, link Redmine, macro, mục lục) nằm ở [09b-text-formatting.md](09b-text-formatting.md), dùng chung tiền tố `BR-CNT`, bắt đầu từ `BR-CNT-500`.

| Nội dung do file khác quản lý | File |
|---|---|
| Cách tính `allowed(user, permission, project)`, project đóng/lưu trữ, module tắt | [01-authorization.md](01-authorization.md) |
| Xóa tài khoản và chuyển tác giả nội dung | [02-accounts.md](02-accounts.md) |
| Sao chép project (wiki, board, document) | [03-projects.md](03-projects.md) |
| File đính kèm của issue ghi vào journal, auto-watch gọi từ issue | [04-issues.md](04-issues.md) |
| Activity và search | [08-planning-activity-search.md](08-planning-activity-search.md) |
| Người nhận email, webhook | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| Định dạng REST | [12-rest-api.md](12-rest-api.md) |
| Kiểu cột vật lý | [14-data-dictionary.md](14-data-dictionary.md) |

Quy ước trong file này:

- `can(p)` nghĩa là `allowed(currentUser, p, project)`.
- "Từ chối truy cập" (`deny_access`): người đã đăng nhập nhận 403; người chưa đăng nhập được chuyển tới trang đăng nhập (HTML) hoặc nhận 401 (API/JS).
- "API" là request có định dạng `json` hoặc `xml`. "Form" là request HTML.

## 2. Thực thể và thuộc tính nghiệp vụ

### 2.1 Sơ đồ quan hệ

```mermaid
erDiagram
    PROJECT ||--o| WIKI : "có"
    WIKI ||--o{ WIKI_PAGE : "chứa"
    WIKI ||--o{ WIKI_REDIRECT : "wiki_id"
    WIKI_PAGE |o--o{ WIKI_PAGE : "parent_id"
    WIKI_PAGE ||--o| WIKI_CONTENT : "nội dung hiện tại"
    WIKI_CONTENT ||--o{ WIKI_CONTENT_VERSION : "lịch sử"
    PROJECT ||--o{ NEWS : "có"
    NEWS ||--o{ COMMENT : "commented"
    PROJECT ||--o{ DOCUMENT : "có"
    DOCUMENT_CATEGORY ||--o{ DOCUMENT : "phân loại"
    PROJECT ||--o{ BOARD : "có"
    BOARD |o--o{ BOARD : "parent_id"
    BOARD ||--o{ MESSAGE : "chứa"
    MESSAGE |o--o{ MESSAGE : "parent_id (trả lời)"
```

Ba bảng đa hình (polymorphic), nối bằng cặp `*_type`, `*_id`:

```mermaid
erDiagram
    ATTACHMENT }o--o| CONTAINER : "container_type, container_id"
    WATCHER }o--|| WATCHABLE : "watchable_type, watchable_id"
    REACTION }o--|| REACTABLE : "reactable_type, reactable_id"
    PRINCIPAL ||--o{ WATCHER : "user_id (User hoặc Group)"
    USER ||--o{ REACTION : "user_id"
    USER ||--o{ ATTACHMENT : "author_id"
    CONTAINER {
        string types "Issue, WikiPage, News, Document, Message, Project, Version, CustomValue, User"
    }
    WATCHABLE {
        string types "Issue, WikiPage, Wiki, News, Board, Message, EnabledModule"
    }
    REACTABLE {
        string types "Issue, Journal, News, Comment, Message"
    }
```

### 2.2 Wiki

| Bảng.cột | Ý nghĩa | Ràng buộc / mặc định |
|---|---|---|
| `wikis.start_page` | Tiêu đề trang đầu | Bắt buộc, tối đa 255, không chứa `, . / ? ; \| :`. Mặc định `Wiki` |
| `wiki_pages.title` | Tiêu đề đã chuẩn hóa (dùng làm khóa trong URL) | Bắt buộc, tối đa 255, không chứa `, . / ? ; \|` hay khoảng trắng, duy nhất trong wiki không phân biệt hoa thường |
| `wiki_pages.parent_id` | Trang cha | Cùng wiki, không tạo vòng |
| `wiki_pages.protected` | Trang bị khóa | Mặc định `false`, riêng trang `Sidebar` là `true` |
| `wiki_contents.text` | Nội dung hiện tại | Bắt buộc |
| `wiki_contents.comments` | Ghi chú của lần sửa | Tối đa 1024 |
| `wiki_contents.version` | Số phiên bản, đồng thời là cột khóa lạc quan | Bắt đầu từ 1, tăng 1 mỗi lần sửa |
| `wiki_content_versions.*` | Bản chụp của mỗi phiên bản | `data` là nội dung, `compression` là `gzip` hoặc rỗng |
| `wiki_redirects.*` | Chuyển hướng tiêu đề cũ sang mới | `wiki_id`+`title` là nguồn; `redirects_to_wiki_id`+`redirects_to` là đích |

### 2.3 News, Comment, Document

| Bảng.cột | Ràng buộc / mặc định |
|---|---|
| `news.title` | Bắt buộc, tối đa 60 |
| `news.summary` | Tùy chọn, tối đa 255 |
| `news.description` | Bắt buộc |
| `news.comments_count` | Bộ đếm comment, tự cập nhật |
| `comments.content` | Bắt buộc. Tên tham số khi gửi là `comments` |
| `comments.commented`, `comments.author` | Bắt buộc |
| `documents.title` | Bắt buộc, tối đa 255 |
| `documents.category_id` | Bắt buộc. Mặc định là category có `is_default`; nếu không có thì category đầu tiên |
| `documents.updated_on` | Không phải cột. Là `created_on` của file đính kèm mới nhất, hoặc `created_on` của document nếu không có file |
| `documents` + custom field | `DocumentCustomField`, xem [05-custom-fields.md](05-custom-fields.md) |

### 2.4 Forum

| Bảng.cột | Ràng buộc / mặc định |
|---|---|
| `boards.name` | Bắt buộc, tối đa 30 |
| `boards.description` | Bắt buộc, tối đa 255 |
| `boards.parent_id` | Board cha, cùng project, không phải chính nó hay con cháu của nó |
| `boards.position` | Thứ tự trong nhóm cùng (`project_id`, `parent_id`), bắt đầu từ 1 |
| `boards.topics_count`, `messages_count`, `last_message_id` | Bộ đếm, tính lại theo BR-CNT-183 |
| `messages.subject` | Bắt buộc, tối đa 255 |
| `messages.content` | Bắt buộc |
| `messages.parent_id` | `null` = chủ đề (topic); khác `null` = trả lời, luôn trỏ thẳng tới topic |
| `messages.replies_count`, `last_reply_id` | Chỉ có nghĩa ở topic |
| `messages.locked` | Khóa topic, mặc định `false` |
| `messages.sticky` | `1` = ghim, `0` = không. Giá trị `true` hoặc `"1"` thành 1, mọi giá trị khác thành 0 |

### 2.5 Attachment, Watcher, Reaction

| Bảng.cột | Ý nghĩa / ràng buộc |
|---|---|
| `attachments.container_type`, `container_id` | Đối tượng chứa file. Cả hai `null` = file mồ côi, chờ được gắn |
| `attachments.filename` | Tên hiển thị, bắt buộc, tối đa 255, đã làm sạch |
| `attachments.disk_directory`, `disk_filename` | Vị trí thật trên đĩa. Nhiều bản ghi có thể dùng chung một file |
| `attachments.filesize`, `content_type`, `digest` | Kích thước (byte), MIME type nhận diện từ nội dung, SHA-256 dạng hex (dữ liệu cũ: MD5, dài dưới 64 ký tự) |
| `attachments.downloads` | Số lượt tải, chỉ tăng với file của Project/Version |
| `attachments.description` | Tối đa 255 |
| `attachments.author_id` | Người tải lên, bắt buộc |
| `watchers.user_id` | `User` hoặc `Group`. Duy nhất theo (`watchable_type`, `watchable_id`, `user_id`) |
| `reactions` | Duy nhất theo (`reactable_type`, `reactable_id`, `user_id`), bảo đảm bằng unique index |

## 3. Vòng đời

### 3.1 Trang wiki

```mermaid
stateDiagram-v2
    [*] --> ChuaTonTai
    ChuaTonTai --> HienHanh : lưu nội dung lần đầu (version 1)
    HienHanh --> HienHanh : sửa nội dung (version + 1)
    HienHanh --> HienHanh : xóa phiên bản mới nhất, lùi về phiên bản trước
    HienHanh --> BiKhoa : protect
    BiKhoa --> HienHanh : unprotect
    HienHanh --> ChuaTonTai : xóa trang hoặc xóa phiên bản cuối cùng
    BiKhoa --> ChuaTonTai : người có protect_wiki_pages xóa
```

### 3.2 File đính kèm

```mermaid
stateDiagram-v2
    [*] --> MoCoi : POST uploads, trả về token
    [*] --> DaGan : gửi file trực tiếp trong form
    MoCoi --> DaGan : lưu đối tượng kèm token hợp lệ
    MoCoi --> [*] : tác giả xóa, hoặc prune sau 1 ngày
    DaGan --> [*] : xóa file hoặc xóa đối tượng chứa
```

## 4. Business rule

### 4.1 Wiki: truy cập và tiêu đề

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-001 | Bật module `wiki` cho project chưa có wiki thì tự tạo wiki với `start_page = "Wiki"`. Không tạo sẵn trang nào. Tắt module không xóa wiki. | `app/models/enabled_module.rb:32`, `app/models/wiki.rb:100` |
| BR-CNT-002 | Mọi action wiki: project không tồn tại hoặc project không có wiki → 404. Sau đó mới kiểm tra quyền theo bảng mục 8. | `app/controllers/wiki_controller.rb:36`, `:359` |
| BR-CNT-003 | Chuẩn hóa tiêu đề (*titleize*): thay mỗi cụm khoảng trắng bằng một `_`; xóa các ký tự `, . / ? ; \| :`; viết hoa ký tự đầu; giữ nguyên phần còn lại. Ví dụ `my page: v1.0` → `My_page_v10`. | `app/models/wiki.rb:105` |
| BR-CNT-004 | Tiêu đề hiển thị (*pretty title*) là tiêu đề với mọi `_` đổi thành dấu cách. | `app/models/wiki_page.rb:189` |
| BR-CNT-005 | Gán `title` luôn qua chuẩn hóa, nên từ khóa trong URL, form và API đều được chuẩn hóa như nhau. | `app/models/wiki_page.rb:93` |
| BR-CNT-006 | Tìm trang: tiêu đề trống thì dùng `start_page`; chuẩn hóa rồi so sánh không phân biệt hoa thường; không thấy thì tìm redirect cùng wiki (cũng không phân biệt hoa thường) và trả về trang đích. Chỉ đi theo **một** bước redirect. | `app/models/wiki.rb:54`, `app/models/wiki_redirect.rb:28` |
| BR-CNT-007 | Tìm theo chuỗi `project:title`: phần trước dấu `:` đầu tiên là identifier, không thấy thì so với tên project. Chỉ trả về trang có content. | `app/models/wiki.rb:86` |
| BR-CNT-008 | Các action `show`, `edit`, `rename`, `protect`, `history`, `diff`, `annotate`, `add_attachment`, `destroy`, `destroy_version` gặp redirect thì trả 302 về cùng action với project và tiêu đề đích, với điều kiện project đích nhìn thấy được. Nếu không → 404. [QUIRK] Địa chỉ 302 không giữ định dạng (`.json`) và các tham số khác. | `app/controllers/wiki_controller.rb:368`, `:387` |
| BR-CNT-009 | [QUIRK] Action `update` (PUT) **không** dừng ở redirect mà sửa thẳng trang đích, kể cả trang đích ở project khác. Quyền `edit_wiki_pages` chỉ được kiểm tra trên project trong URL, còn trên trang đích chỉ kiểm tra trạng thái khóa. Người có quyền ở project A vì vậy sửa được trang đã chuyển sang project B riêng tư (đã chạy thử). Bản làm lại nên kiểm tra quyền trên project của trang đích. | `app/controllers/wiki_controller.rb:156` |

### 4.2 Wiki: xem trang

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-010 | `show` có tham số `version` mà không có `view_wiki_edits` → từ chối truy cập. | `app/controllers/wiki_controller.rb:86` |
| BR-CNT-011 | Trang hoặc phiên bản không tồn tại: nếu không truyền `version`, có `edit_wiki_pages`, trang không bị khóa với người đó, và không phải API → hiện form soạn thảo (tạo mới). Ngược lại → 404. | `app/controllers/wiki_controller.rb:91` |
| BR-CNT-012 | Có `export_wiki_pages` thì `show` nhận thêm `pdf`, `html` (tải về), `txt`. Tên file là `<title>.<ext>`. `txt` là văn bản nguồn; `html` là trang độc lập, link wiki đổi thành `<Title>.html`, link khác là URL tuyệt đối. | `app/controllers/wiki_controller.rb:103` |
| BR-CNT-013 | Không có `export_wiki_pages`: `.html` trả trang web bình thường, `.txt` và `.pdf` trả 406. | `app/controllers/wiki_controller.rb:121` |
| BR-CNT-014 | [QUIRK] `txt` và `html` xuất đúng phiên bản được yêu cầu, còn `pdf` luôn xuất phiên bản hiện tại dù truyền `version`. | `app/views/wiki/show.pdf.erb:1`, `lib/redmine/export/pdf/wiki_pdf_helper.rb:41` |
| BR-CNT-015 | Link "sửa phần này" hiện khi: người xem được sửa trang (BR-CNT-040), có `edit_wiki_pages`, đang xem phiên bản hiện tại, và định dạng văn bản hỗ trợ sửa từng phần (Textile và CommonMark có, chữ thuần không). | `app/controllers/wiki_controller.rb:117` |
| BR-CNT-016 | Sidebar của wiki là nội dung trang tên `Sidebar` (không theo redirect), hiện ở `show`, `index`, `date_index` nếu trang tồn tại. | `app/models/wiki.rb:42`, `app/views/wiki/_sidebar.html.erb:10` |
| BR-CNT-017 | `index`: cây trang theo cha-con, mỗi cấp sắp theo tiêu đề không phân biệt hoa thường. `date_index`: nhóm theo ngày sửa cuối, ngày mới nhất trước. | `app/controllers/wiki_controller.rb:48`, `:60`, `app/models/wiki.rb:23` |
| BR-CNT-018 | [QUIRK] Trang không có content (BR-CNT-028) làm `date_index`, `history`, xuất HTML và ZIP lỗi 500. | `app/controllers/wiki_controller.rb:62`, `:238` |

### 4.3 Wiki: tạo và sửa

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-020 | `new` cần `edit_wiki_pages`. POST chỉ kiểm tra tiêu đề rồi chuyển tới trang đó để soạn, **không lưu gì**. Lỗi khi tiêu đề trống sau chuẩn hóa, quá 255 ký tự hoặc đã tồn tại. Tiêu đề bị khóa với người dùng (ví dụ `Sidebar` mà không có `protect_wiki_pages`) được coi là trống. | `app/controllers/wiki_controller.rb:65` |
| BR-CNT-021 | Nội dung khởi tạo của trang mới: CommonMark `# <pretty title>`, Textile `h1. <pretty title>`, chữ thuần là `<pretty title>`. | `lib/redmine/wiki_formatting/common_mark/helper.rb:36`, `textile/helper.rb:36`, `lib/redmine/wiki_formatting.rb:151` |
| BR-CNT-022 | `edit` với `version` là cách khôi phục phiên bản cũ (*rollback*): form nạp nội dung phiên bản đó nhưng giữ số `version` hiện tại, xóa ghi chú cũ. Lưu lại sẽ tạo phiên bản **mới**. | `app/controllers/wiki_controller.rb:137` |
| BR-CNT-023 | `edit` với `section` không tồn tại hoặc rỗng → 404. | `app/controllers/wiki_controller.rb:147` |
| BR-CNT-024 | `update` nhận nội dung từ `content[text, comments, version]`; nếu không có `content` thì lấy từ `wiki_page[text, comments, version]`. | `app/controllers/wiki_controller.rb:163` |
| BR-CNT-025 | Các trường của trang gán được: `title`, `parent_id`, `parent_title`, `wiki_id`, `redirect_existing_links` khi trang **mới** hoặc có `rename_wiki_pages`; `is_start_page` khi có `manage_wiki`; `deleted_attachment_ids` khi được xóa file của trang. Trường không được phép bị bỏ qua, không báo lỗi. | `app/models/wiki_page.rb:73` |
| BR-CNT-026 | Vì vậy PUT kèm `title` khác sẽ đổi tên trang (nếu có `rename_wiki_pages`), và với trang mới `title` trong body thắng tiêu đề trên URL. | `app/controllers/wiki_controller.rb:160` |
| BR-CNT-027 | Phiên bản mới chỉ tạo khi `text` **thay đổi**. Chỉ đổi ghi chú, trang cha hoặc file thì không tạo phiên bản; ghi chú gửi kèm bị bỏ. | `app/models/wiki_page.rb:256` |
| BR-CNT-028 | Nội dung rỗng → lỗi `text: blank`, không lưu gì. [QUIRK] Tạo trang qua API mà **không gửi** `text` vẫn thành công (201) và để lại trang không có content; GET sau đó trả 404. | `app/models/wiki_page.rb:252`, `app/models/wiki_content.rb:30` |
| BR-CNT-029 | [QUIRK] API sửa trang có sẵn mà không gửi `text` bị 422 "Text cannot be blank", nên muốn chỉ đổi trang cha phải gửi lại nguyên văn `text`. | `app/controllers/wiki_controller.rb:170` |
| BR-CNT-030 | [QUIRK] API trả lỗi của content, không trả lỗi của trang: tiêu đề hoặc `parent_title` sai cho 422 với `errors` rỗng. | `app/controllers/wiki_controller.rb:202` |
| BR-CNT-031 | Trang và nội dung lưu trong một transaction; phần nào lỗi thì hủy cả hai, kể cả việc xóa file đã chọn. | `app/models/wiki_page.rb:254` |
| BR-CNT-032 | Khóa lạc quan: nếu gửi `version` và `text` thay đổi mà `version` khác số hiện tại → xung đột. Form hiện lại nội dung vừa nhập kèm thông báo `notice_locking_conflict` (HTTP 200); API trả 409. | `app/controllers/wiki_controller.rb:176`, `:206` |
| BR-CNT-033 | Không gửi `version` (thường gặp ở API) thì không kiểm tra xung đột, lần ghi sau thắng. Gửi `version` cũ nhưng `text` trùng nội dung hiện tại cũng không xung đột. | `app/models/wiki_content.rb:23` |
| BR-CNT-034 | [QUIRK] Form tạo trang mới gửi `version = 1`. Hai người cùng tạo một trang: người lưu sau ghi đè thành version 2 mà không có cảnh báo. Với trang mới, `version` gửi lên được dùng làm số phiên bản đầu tiên (gửi 7 thì bắt đầu từ 7). | `app/controllers/wiki_controller.rb:176` |
| BR-CNT-035 | Sửa một phần (`section`): bỏ qua `version`, thay phần đó vào nội dung hiện tại. Nếu có `section_hash` và hash khác hash của phần đó lúc lưu → xung đột như BR-CNT-032. Trang đã bị sửa ở **phần khác** thì vẫn lưu được. | `app/controllers/wiki_controller.rb:171`, `lib/redmine/wiki_formatting/section_helper.rb:29` |
| BR-CNT-036 | Gửi phần rỗng khi sửa một phần nghĩa là xóa phần đó. | `lib/redmine/wiki_formatting/section_helper.rb:35` |
| BR-CNT-037 | File đính kèm gửi lên được gắn **sau khi** lưu thành công. File lỗi hoặc token sai không làm hỏng việc lưu trang; file lỗi chỉ tạo cảnh báo `warning_attachments_not_saved`, token sai thì im lặng. | `app/controllers/wiki_controller.rb:182` |
| BR-CNT-038 | Lưu xong form chuyển về trang, thêm `#section-<n>` nếu sửa một phần. API: trang mới 201 kèm nội dung, trang cũ 204. | `app/controllers/wiki_controller.rb:186` |

### 4.4 Wiki: khóa trang, cây, đổi tên và chuyển project

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-040 | Trang không khóa: ai có quyền action tương ứng cũng thao tác được. Trang khóa: phải có thêm `protect_wiki_pages`, nếu không → 403. Áp dụng cho `edit`, `update`, `rename`, `destroy`, `destroy_version`, `preview`, `add_attachment` và xóa file của trang. | `app/models/wiki_page.rb:214`, `:218` |
| BR-CNT-041 | Trang tên `sidebar` (không phân biệt hoa thường) mặc định bị khóa khi tạo. | `app/models/wiki_page.rb:71`, `:84` |
| BR-CNT-042 | [QUIRK] Sửa tên/mô tả file của trang khóa không bị chặn: chỉ cần `edit_wiki_pages`. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:78` |
| BR-CNT-043 | `parent_title` khác rỗng mà không tìm thấy trang → lỗi `parent_title: invalid`. Rỗng → bỏ trang cha. | `app/models/wiki_page.rb:226`, `:282` |
| BR-CNT-044 | Trang cha là chính nó hoặc là con cháu của nó → lỗi `parent_title: circular_dependency`. | `app/models/wiki_page.rb:283` |
| BR-CNT-045 | Trang cha ở wiki khác (khi `parent_id` thay đổi) → lỗi `parent_title: not_same_project`. | `app/models/wiki_page.rb:284` |
| BR-CNT-046 | `rename` cần `rename_wiki_pages` hoặc `manage_wiki`, và BR-CNT-040. `redirect_existing_links` mặc định bật; chỉ giá trị chuỗi `"0"` mới tắt. Người chỉ có `manage_wiki` vào được form nhưng chỉ đổi được `is_start_page` (BR-CNT-025). | `app/controllers/wiki_controller.rb:218`, `app/models/wiki_page.rb:128`, `lib/redmine/preparation.rb:131`, `:138` |
| BR-CNT-047 | Chuyển wiki (`wiki_id`) chỉ nhận khi người dùng có `rename_wiki_pages` ở **project đích**; nếu không, giá trị bị bỏ qua. | `app/models/wiki_page.rb:107` |
| BR-CNT-048 | Khi tiêu đề hoặc wiki thay đổi, cập nhật redirect theo thuật toán 5.2. | `app/models/wiki_page.rb:117` |
| BR-CNT-049 | Chuyển sang wiki khác: bỏ trang cha nếu cha không ở wiki đích; chuyển theo toàn bộ trang con (đệ quy) với cùng lựa chọn redirect. Trang con không lưu được (ví dụ trùng tiêu đề ở wiki đích) ở lại wiki cũ và thành trang gốc. | `app/models/wiki_page.rb:135`, `:144` |
| BR-CNT-050 | Đổi tên trang đang là trang đầu thì `wikis.start_page` tự đổi theo. Trang bất kỳ có thể được đặt làm trang đầu bằng `is_start_page` (`"1"` hoặc `true`), cần `manage_wiki`. | `app/models/wiki_page.rb:232`, `:243` |
| BR-CNT-051 | [QUIRK] Xóa trang đầu không đổi `start_page`; mở wiki sẽ vào form tạo trang (hoặc 404 nếu không có quyền sửa). | `app/models/wiki.rb:48` |
| BR-CNT-052 | `protect` (POST) đặt `protected` theo tham số, cần `protect_wiki_pages`. | `app/controllers/wiki_controller.rb:231` |

### 4.5 Wiki: lịch sử, so sánh, xóa, xuất

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-060 | Mỗi lần content được lưu tạo một bản ghi phiên bản chứa tác giả, ghi chú, nội dung, số phiên bản, thời điểm. | `app/models/wiki_content.rb:87` |
| BR-CNT-061 | `wiki_compression = gzip` nén nội dung phiên bản bằng deflate mức cao nhất và ghi `compression = "gzip"`. Đọc theo cột `compression` của từng bản ghi, không theo setting hiện tại. [QUIRK] Dữ liệu là **zlib stream**, không phải định dạng file gzip. | `app/models/wiki_content_version.rb:61`, `:78` |
| BR-CNT-062 | `history` phân trang theo số dòng mỗi trang của người dùng, mới nhất trước. | `app/controllers/wiki_controller.rb:237` |
| BR-CNT-063 | `diff(version, version_from)`: thiếu `version` thì lấy phiên bản hiện tại; thiếu `version_from` thì lấy phiên bản còn tồn tại ngay trước. Tự đảo để so từ cũ sang mới. Thiếu một trong hai phiên bản → 404. | `app/models/wiki_page.rb:170` |
| BR-CNT-064 | Diff so sánh theo **từ**: tách theo khoảng trắng, bỏ các dấu cách đơn, giữ xuống dòng. Từ thêm nằm trong `diff_in`, từ xóa trong `diff_out`. | `lib/redmine/helpers/diff.rb:31` |
| BR-CNT-065 | `annotate`: mỗi dòng ghi phiên bản và tác giả gần nhất đã thêm dòng đó, dò ngược từ phiên bản được xem. Dòng còn lại thuộc phiên bản cũ nhất còn lưu; chỉ ghi tác giả cho chúng nếu phiên bản đó là 1. | `app/models/wiki_annotate.rb:23` |
| BR-CNT-066 | Xóa phiên bản cần `delete_wiki_pages` và BR-CNT-040. Không tìm thấy → 404. | `app/controllers/wiki_controller.rb:299` |
| BR-CNT-067 | Xóa phiên bản mới nhất: nội dung hiện tại quay về phiên bản mới nhất còn lại (tác giả, text, ghi chú, số phiên bản, thời điểm), không gửi thông báo, không tạo phiên bản. Lần sửa kế tiếp dùng lại số phiên bản đã xóa. | `app/models/wiki_content_version.rb:124`, `app/models/wiki_content.rb:73` |
| BR-CNT-068 | Xóa phiên bản duy nhất còn lại thì xóa luôn trang. Giao diện ẩn nút xóa khi chỉ còn 1 phiên bản, nhưng server không chặn. | `app/models/wiki_content_version.rb:128`, `app/views/wiki/history.html.erb:34` |
| BR-CNT-069 | Xóa trang có con cháu phải chọn cách xử lý `todo` theo thuật toán 5.3. | `app/controllers/wiki_controller.rb:264` |
| BR-CNT-070 | Xóa trang xóa theo: content, mọi phiên bản, file đính kèm, watcher, và các redirect trỏ tới trang. | `app/models/wiki_page.rb:26`, `:158` |
| BR-CNT-071 | [QUIRK] `todo=destroy` xóa cả trang con đang khóa dù người dùng không có `protect_wiki_pages`. | `app/controllers/wiki_controller.rb:274` |
| BR-CNT-072 | [QUIRK] `todo=reassign` không kiểm tra trang đích có phải con cháu của trang bị xóa không. Gửi id của một con cháu tạo ra vòng lặp cha-con, các trang đó biến mất khỏi mục lục. Giao diện chỉ đưa ra trang hợp lệ. | `app/controllers/wiki_controller.rb:277` |
| BR-CNT-073 | [QUIRK] `todo=reassign` với `reassign_to_id` không tồn tại: không xóa gì, form trả 500, API trả 406. | `app/controllers/wiki_controller.rb:278` |
| BR-CNT-074 | `export` cả wiki cần `export_wiki_pages`: HTML một file `wiki.html` (mục lục rồi từng trang, link wiki thành anchor `#Title`), PDF `<identifier>.pdf` theo thứ tự cây có bookmark, ZIP `<identifier>-wiki.zip` gồm mỗi trang một file `<title>.txt` là văn bản nguồn. Không nêu định dạng thì là HTML. | `app/controllers/wiki_controller.rb:311` |
| BR-CNT-075 | Tên file trong ZIP: đổi `\` và cụm ký tự `/ ? % * : \| " ' < >`, xuống dòng, NUL thành `_`. Trùng tên thì thêm `(1)`, `(2)`... trước phần mở rộng. Thời điểm sửa ghi theo múi giờ người tải. | `app/controllers/wiki_controller.rb:420`, `lib/redmine/export/zip_archive.rb:29` |
| BR-CNT-076 | Xóa cả wiki: POST `projects/:id/wiki/destroy` kèm `confirm`, cần `manage_wiki`. Xóa mọi trang và redirect (hai chiều) rồi tạo lại wiki rỗng với `start_page = "Wiki"`. GET chỉ hiện xác nhận. | `app/controllers/wikis_controller.rb:25`, `app/models/wiki.rb:76` |
| BR-CNT-077 | Gợi ý trang khi gõ `[[`: tối đa 10 trang có tiêu đề chứa từ khóa (không phân biệt hoa thường), id lớn nhất trước. Không có `view_wiki_pages` → danh sách rỗng. | `app/controllers/auto_completes_controller.rb:45` |

### 4.6 News và comment

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-100 | Xem news cần `view_news`. Danh sách toàn hệ thống chỉ gồm news của project mà người xem có `view_news`. | `app/models/news.rb:46`, `:53` |
| BR-CNT-101 | Danh sách mới nhất trước. HTML và Atom lấy 10 mục mỗi trang; API theo `offset`/`limit` (mặc định 25, tối đa 100). | `app/controllers/news_controller.rb:35` |
| BR-CNT-102 | Project không tồn tại ở `index`/`new`: người đã đăng nhập nhận 404, chưa đăng nhập được chuyển tới đăng nhập. | `app/controllers/application_controller.rb:389` |
| BR-CNT-103 | Tạo, sửa, xóa news cần `manage_news`. Trường gán được: `title`, `summary`, `description`. Tác giả là người tạo, không đổi được. | `app/models/news.rb:51`, `app/controllers/news_controller.rb:84` |
| BR-CNT-104 | Tạo news xong tác giả tự động theo dõi news đó, không phụ thuộc tùy chọn auto-watch. | `app/models/news.rb:43`, `:94` |
| BR-CNT-105 | `News.latest` (trang chủ, tổng quan project, My page): mặc định 5 news mới nhất nhìn thấy được. | `app/models/news.rb:88` |
| BR-CNT-106 | Bình luận cần `comment_news`. Nội dung rỗng: không lưu, vẫn chuyển về trang news, không báo lỗi. | `app/controllers/comments_controller.rb:28` |
| BR-CNT-107 | Xóa comment cần `manage_news`; người viết không tự xóa được. Không có chức năng sửa comment. | `app/controllers/comments_controller.rb:41`, `lib/redmine/preparation.rb:110` |
| BR-CNT-108 | Comment sắp cũ trước; đảo ngược nếu người dùng chọn hiển thị mới nhất trước. | `app/controllers/news_controller.rb:71` |
| BR-CNT-109 | Comment nhìn thấy được khi và chỉ khi news nhìn thấy được. | `app/models/comment.rb:33` |
| BR-CNT-110 | API tạo news trả 204, không trả id. | `app/controllers/news_controller.rb:94` |

### 4.7 Document

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-120 | Xem cần `view_documents`; tạo cần `add_documents`; sửa cần `edit_documents`; xóa cần `delete_documents`. Ba quyền ghi yêu cầu đăng nhập. | `lib/redmine/preparation.rb:115` |
| BR-CNT-121 | Trường gán được: `category_id`, `title`, `description`, custom field. | `app/models/document.rb:52` |
| BR-CNT-122 | Danh sách HTML nhóm theo `sort_by`: `category` (mặc định), `date` (ngày của `updated_on`, mới trước), `title` (chữ cái đầu viết hoa), `author` (tác giả của file cuối; document không có file bị ẩn). Giá trị khác coi như `category`. | `app/controllers/documents_controller.rb:33` |
| BR-CNT-123 | API sắp `created_on` giảm dần, rồi `id` giảm dần. | `app/controllers/documents_controller.rb:52` |
| BR-CNT-124 | File gửi kèm được nhận khi tạo. Khi sửa, chỉ API nhận file; form sửa bỏ qua. Thêm file sau dùng `add_attachment`, cần `add_documents` **hoặc** `edit_documents`. | `app/controllers/documents_controller.rb:108`, `:140`, `lib/redmine/preparation.rb:116` |
| BR-CNT-125 | `add_attachment` gắn được ít nhất một file và sự kiện `document_added` đang bật thì gửi email báo file mới. | `app/controllers/documents_controller.rb:144` |
| BR-CNT-126 | Người "tạo" document trong activity là tác giả của file đính kèm cũ nhất; không có file thì không có tác giả. Bảng `documents` không lưu tác giả. | `app/models/document.rb:31` |

### 4.8 Trang Files

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-140 | File của project gắn vào `Project` hoặc vào một `Version` của project. Xem cần `view_files`, thêm và xóa cần `manage_files`. | `app/models/project.rb:68`, `app/models/version.rb:141` |
| BR-CNT-141 | Danh sách: nhóm file của project trước, sau đó từng version theo thứ tự version giảm dần. Trong nhóm sắp theo `filename` tăng dần (mặc định), hoặc `created_on`, `size`, `downloads`. | `app/controllers/files_controller.rb:31` |
| BR-CNT-142 | Thêm file: `version_id` trống thì gắn vào project. Không có file nào được lưu → form báo lỗi; có file → gửi email nếu bật `file_added`. | `app/controllers/files_controller.rb:52` |
| BR-CNT-143 | [QUIRK] `version_id` không thuộc project → 500. API gửi token sai → 404 (code định trả 400 nhưng thiếu template). | `app/controllers/files_controller.rb:54`, `:76` |
| BR-CNT-144 | File của version nhìn thấy, xóa theo quyền của project, không phụ thuộc module issue. [QUIRK] Nhưng sửa tên/mô tả và tải tất cả yêu cầu version "nhìn thấy được", tức cần `view_issues`; tắt module `issue_tracking` thì hai việc này trả 403. | `app/models/version.rb:209`, `:226`, `app/controllers/attachments_controller.rb:233` |

### 4.9 Forum

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-160 | Xem board và message cần `view_messages`. Tạo/sửa/xóa board cần `manage_boards`. | `app/models/board.rb:34`, `lib/redmine/preparation.rb:150` |
| BR-CNT-161 | Project chỉ có 1 board thì trang danh sách hiện luôn nội dung board đó. | `app/controllers/boards_controller.rb:32` |
| BR-CNT-162 | Board cha phải cùng project và không phải chính nó hoặc con cháu → nếu sai, lỗi `parent_id: invalid`. | `app/models/board.rb:96` |
| BR-CNT-163 | Topic trong board: `sticky` trước, rồi theo cột người dùng chọn. Mặc định `updated_on` giảm dần, thực chất là `last_reply_id` (hoặc `id` nếu chưa có trả lời). `created_on` thực chất là `id`. Còn có `replies`. | `app/controllers/boards_controller.rb:41` |
| BR-CNT-164 | Atom của board: các message mới nhất theo `id`, tối đa `feeds_limit`. | `app/controllers/boards_controller.rb:58` |
| BR-CNT-165 | Xóa board xóa mọi message của nó, board con thành board gốc. [QUIRK] Vị trí board con không được sắp lại, có thể thành 0 hoặc trùng. | `app/models/board.rb:23`, `:25`, `lib/redmine/acts/positioned.rb:92` |
| BR-CNT-166 | Đổi `position` hoặc nhóm: các board khác trong nhóm cũ và mới được dồn lại; dãy bị lệch thì đánh số lại từ 1. | `lib/redmine/acts/positioned.rb:75` |
| BR-CNT-170 | Tạo topic và trả lời cần `add_messages`. Trường gán được: `subject`, `content`; thêm `locked`, `sticky`, `board_id` nếu có `edit_messages`. Trường không được phép bị bỏ qua. | `app/models/message.rb:70` |
| BR-CNT-171 | Trả lời luôn gắn vào topic gốc, kể cả khi trả lời một câu trả lời: forum chỉ có 2 cấp. | `app/controllers/messages_controller.rb:84`, `:150` |
| BR-CNT-172 | Không trả lời được topic bị khóa: lỗi trên `base` "Topic is locked". Vẫn sửa, xóa được message trong topic khóa nếu có quyền. | `app/models/message.rb:96` |
| BR-CNT-173 | [QUIRK] Trả lời không lưu được (nội dung rỗng hoặc topic khóa) vẫn chuyển về topic với thông báo "cập nhật thành công", nội dung bị mất. | `app/controllers/messages_controller.rb:89` |
| BR-CNT-174 | Sửa được message khi đã đăng nhập và (có `edit_messages`, hoặc là tác giả và có `edit_own_messages`). | `app/models/message.rb:128` |
| BR-CNT-175 | Xóa được message khi đã đăng nhập và (có `delete_messages`, hoặc là tác giả và có `delete_own_messages`). Xóa topic xóa mọi trả lời, kể cả của người khác. | `app/models/message.rb:132`, `:26` |
| BR-CNT-176 | Chuyển board chỉ trong cùng project; board khác project bị bỏ qua. Cả topic và mọi trả lời chuyển theo. [QUIRK] Gửi `board_id` khi sửa một trả lời cũng chuyển cả topic. | `app/models/message.rb:79`, `:101` |
| BR-CNT-177 | URL message phải đúng board chứa nó, nếu không → 404. | `app/controllers/messages_controller.rb:149` |
| BR-CNT-178 | Trang topic hiện 25 trả lời mỗi trang, cũ trước. Tham số `r=<id>` mở đúng trang chứa trả lời đó: `trang = 1 + (số trả lời có id nhỏ hơn r) div 25`. | `app/controllers/messages_controller.rb:34`, `:37` |
| BR-CNT-179 | Người tạo topic hoặc trả lời tự động theo dõi **topic**, không phụ thuộc tùy chọn auto-watch. | `app/models/message.rb:142` |
| BR-CNT-180 | Trích dẫn cần `add_messages`, chỉ trả JavaScript (HTML → 404). Tiêu đề là `RE: <subject>` nếu chưa bắt đầu bằng `RE:`. Nội dung theo BR-CNT-181. | `app/controllers/messages_controller.rb:121` |
| BR-CNT-181 | Nội dung trích dẫn: dòng đầu là câu "X wrote:" theo **ngôn ngữ mặc định của hệ thống** (trả lời thì thêm link `message#<id>`), sau đó mỗi dòng có tiền tố `> `, cuối cùng một dòng trống. Có `quote` thì dùng đoạn được chọn; không có thì dùng toàn văn, thay mỗi khối `<pre>...</pre>` bằng `[...]`. | `lib/redmine/quote_reply.rb:59`, `:77` |
| BR-CNT-182 | [QUIRK] `preview` của message không kiểm tra quyền xem board. Người không có quyền gửi `id` của một message riêng tư vẫn biết được tên và id file đính kèm của nó qua `attachment:<tên>` (tải file vẫn bị chặn). Bản làm lại nên thêm kiểm tra quyền. | `app/controllers/messages_controller.rb:26`, `:137` |
| BR-CNT-183 | Sau khi tạo, xóa hoặc chuyển message, tính lại từ dữ liệu: `topics_count` = số message có `parent_id` null; `messages_count` = tổng số message; `last_message_id` = `MAX(id)`. Topic cha có `last_reply_id` = `MAX(id)` của các trả lời; `replies_count` tăng giảm theo từng trả lời. | `app/models/board.rb:68`, `app/models/message.rb:109` |

### 4.10 Attachment: tải lên và lưu trữ

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-200 | Tên file: chỉ giữ phần sau dấu `/` hoặc `\` cuối cùng, rồi thay mỗi cụm ký tự `/ ? % * : \| " ' < >`, xuống dòng, NUL bằng một `_`. Áp dụng cả khi đổi tên. | `app/models/attachment.rb:138`, `:600` |
| BR-CNT-201 | File mới lớn hơn `attachment_max_size` KB (1 KB = 1024 byte) → lỗi trên `base` `error_attachment_too_big`. Bằng đúng giới hạn thì hợp lệ. File rỗng (0 byte) hợp lệ. Sao chép attachment không kiểm tra lại cỡ. | `app/models/attachment.rb:110` |
| BR-CNT-202 | Đuôi file kiểm tra khi `filename` thay đổi (tạo và đổi tên): nằm trong `attachment_extensions_denied` → từ chối; `attachment_extensions_allowed` khác rỗng mà đuôi không nằm trong đó → từ chối. Danh sách cấm được xét trước. Lỗi trên `base` `error_attachment_extension_not_allowed`. | `app/models/attachment.rb:116`, `:519` |
| BR-CNT-203 | Danh sách đuôi cách nhau bằng dấu phẩy, bỏ khoảng trắng và dấu chấm đầu, không phân biệt hoa thường. File không có đuôi bị từ chối khi có danh sách cho phép. | `app/models/attachment.rb:534` |
| BR-CNT-204 | `content_type` do server nhận diện từ nội dung, dùng tên file làm gợi ý; giá trị client khai báo bị bỏ qua. Đổi tên thì nhận diện lại. | `app/models/attachment.rb:143`, `:164` |
| BR-CNT-205 | File lưu ở `<attachments_storage_path>/<YYYY>/<MM>/<disk_filename>`. `disk_filename` = `<yymmddHHMMSS>_<tên>`. `<tên>` là tên gốc nếu chỉ gồm `a-zA-Z0-9_.-` và dài tối đa 50; ngược lại là MD5 của tên cộng đuôi file (nếu đuôi là chữ/số và tổng không quá 50). Trùng thì tăng phần thời gian thêm 1 và thử lại. | `app/models/attachment.rb:609`, `:617` |
| BR-CNT-206 | `digest` là SHA-256 của nội dung, tính trong lúc ghi. | `app/models/attachment.rb:174` |
| BR-CNT-207 | Khử trùng lặp sau khi commit: nếu có attachment khác cùng `digest`, cùng `filesize` và nội dung trên đĩa giống hệt từng byte thì bản ghi mới trỏ về file cũ và xóa file vừa ghi. Lỗi khóa thì bỏ qua, chỉ tốn thêm chỗ. | `app/models/attachment.rb:556` |
| BR-CNT-208 | Xóa bản ghi chỉ xóa file trên đĩa sau khi commit và khi không còn bản ghi nào khác dùng cùng `disk_filename`; xóa kèm thumbnail và bản xem trước đã sinh. Tạo mà rollback thì file cũng bị xóa. | `app/models/attachment.rb:96`, `:198`, `:587` |
| BR-CNT-209 | Tác vụ `redmine:attachments:prune` xóa file mồ côi tạo cách đây hơn 1 ngày. Không tự chạy, phải đặt lịch. | `app/models/attachment.rb:461`, `lib/tasks/redmine.rake:21` |
| BR-CNT-210 | Tên file trong một đối tượng được phép trùng. Khi tham chiếu theo tên (ảnh nội tuyến, `attachment:`, macro thumbnail) lấy file có `created_on` lớn nhất, bằng nhau thì `id` lớn nhất; so tên không phân biệt hoa thường. | `app/models/attachment.rb:453` |

### 4.11 Attachment: token và gắn vào đối tượng

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-220 | `POST /uploads` cần ít nhất một quyền có kèm `attachments/upload` ở **bất kỳ** project nào: `add_issues`, `edit_issues`, `edit_own_issues`, `copy_issues`, `add_issue_notes`, `manage_news`, `add_documents`, `edit_documents`, `manage_files`, `edit_wiki_pages`, `add_messages`, `edit_messages`, `edit_own_messages`. | `app/controllers/attachments_controller.rb:30`, `lib/redmine/preparation.rb:67` |
| BR-CNT-221 | Content-Type của request phải là `application/octet-stream`, nếu không → 406. Body là nội dung file, `filename` là query param; thiếu thì đặt tên ngẫu nhiên 32 ký tự hex. | `app/controllers/attachments_controller.rb:106` |
| BR-CNT-222 | Thành công → 201 với `id` và `token` = `<id>.<digest>`. Lỗi kiểm tra → 422. | `app/models/attachment.rb:398`, `app/views/attachments/upload.api.rsb:1` |
| BR-CNT-223 | Token hợp lệ khi khớp `^\d+\.[0-9a-f]+$`, đúng `id` và `digest`, và file chưa có đối tượng chứa. Mỗi token dùng được một lần. Hệ thống **không** kiểm tra người dùng token có phải người tải lên; tác giả file giữ là người tải lên. | `app/models/attachment.rb:403` |
| BR-CNT-224 | Danh sách file gửi kèm là mảng hoặc map. Map được sắp: khóa không phải số dương trước (theo chữ), khóa số sau (theo số). Mỗi phần tử có `file` (tải trực tiếp) hoặc `token`, kèm `description` và `filename` tùy chọn. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:96` |
| BR-CNT-225 | Token sai làm **đối tượng chứa** không hợp lệ (lỗi trên `base`: `warning_attachments_not_saved`) nếu file được nhận trước khi lưu: issue, news, document, message. Với wiki và `add_attachment`, xem BR-CNT-037. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:125`, `:155` |
| BR-CNT-226 | File tải trực tiếp mà không hợp lệ (quá cỡ, đuôi cấm) **không** chặn việc lưu đối tượng; chỉ hiện cảnh báo số file không lưu được. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:133`, `app/controllers/application_controller.rb:807` |
| BR-CNT-227 | Đối tượng lưu thất bại thì file đã tải lên vẫn còn ở dạng mồ côi; form giữ token để gửi lại. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:149`, `app/views/attachments/_form.html.erb:31` |
| BR-CNT-228 | Giới hạn phía trình duyệt: `max_attachments_at_once` file mỗi lần (mặc định 50, giá trị không hợp lệ → 10), `max_concurrent_ajax_uploads` luồng song song (mặc định 2). Server không kiểm tra số file. | `app/views/attachments/_form.html.erb:6`, `lib/redmine/configuration.rb:28` |

### 4.12 Attachment: quyền, xem, tải

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-240 | File mồ côi: chỉ tác giả xem, sửa, xóa được. | `app/models/attachment.rb:225` |
| BR-CNT-241 | File đã gắn: quyền do đối tượng chứa quyết định, theo bảng 5.5. Mặc định = đối tượng nhìn thấy được **và** có quyền tương ứng ở project. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:73` |
| BR-CNT-242 | File thiếu hoặc không đọc được trên đĩa → 404 cho xem, tải, thumbnail. Kiểm tra này chạy **trước** kiểm tra quyền. | `app/controllers/attachments_controller.rb:27`, `:278` |
| BR-CNT-243 | URL có tên file mà tên không khớp chính xác `filename` → 404. | `app/controllers/attachments_controller.rb:214` |
| BR-CNT-244 | Tải file của Project/Version tăng `downloads` thêm 1, kể cả khi trả 304 do ETag khớp. File của đối tượng khác không đếm. | `app/controllers/attachments_controller.rb:76` |
| BR-CNT-245 | Tải file luôn là `Content-Disposition: attachment`. Chỉ khi có `disposition=inline` **và** file là PDF hoặc ảnh raster (avif, bmp, gif, jpeg, png, webp theo `content_type`) mới trả inline. SVG và HTML không bao giờ inline (chống XSS). | `app/controllers/attachments_controller.rb:318`, `app/models/attachment.rb:344` |
| BR-CNT-246 | Mọi response gửi file kèm header `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; sandbox`. | `app/controllers/attachments_controller.rb:341` |
| BR-CNT-247 | `Content-Type` khi tải: dùng `content_type` đã lưu; nếu trống hoặc `application/octet-stream` thì đoán theo đuôi file. | `app/controllers/attachments_controller.rb:299` |
| BR-CNT-248 | Trang xem file chọn kiểu hiển thị theo thứ tự ở 5.6. | `app/controllers/attachments_controller.rb:38` |
| BR-CNT-249 | Tải tất cả (`download_all`): đối tượng phải nhìn thấy được (403) và file xem được (từ chối truy cập); chỉ lấy file đọc được; không có file → 404; tổng cỡ lớn hơn `bulk_download_max_size` KB → chuyển về trang đối tượng kèm lỗi. Tên ZIP: `<lớp viết thường>-<id>-attachments.zip`; tên trùng xử lý như BR-CNT-075. | `app/controllers/attachments_controller.rb:146`, `:244` |
| BR-CNT-250 | Sửa hàng loạt (`edit_all`/`update_all`): chỉ gồm file người dùng sửa được, không có file nào → 404. Một file lỗi thì không lưu file nào. Chỉ sửa được `filename`, `description`. | `app/controllers/attachments_controller.rb:138`, `:224`, `app/models/attachment.rb:434` |
| BR-CNT-251 | `object_type` hợp lệ: `issues`, `versions`, `news`, `messages`, `wiki_pages`, `projects`, `documents`, `journals`; giá trị khác → 404. Plugin có thể đăng ký thêm. | `lib/plugins/acts_as_attachable/lib/acts_as_attachable.rb:24` |
| BR-CNT-252 | Xóa file khỏi issue ghi vào journal của issue (xem [04-issues.md](04-issues.md)). Đối tượng khác không có lịch sử. | `app/controllers/attachments_controller.rb:176` |

### 4.13 Attachment: thumbnail và xem trước

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-260 | Có thumbnail khi có ImageMagick và file là ảnh theo đuôi (`avif bmp gif jpg jpe jpeg png webp`), hoặc là PDF/Illustrator khi có thêm Ghostscript. | `app/models/attachment.rb:249`, `:253` |
| BR-CNT-261 | Cỡ thumbnail: làm tròn **lên** bội số 50, tối đa 800. Không truyền cỡ thì dùng `thumbnails_size`; vẫn không dương thì 100. Ảnh giữ tỉ lệ, không phóng to ảnh nhỏ. | `app/models/attachment.rb:265`, `lib/redmine/thumbnail.rb:51` |
| BR-CNT-262 | Trước khi tạo, nhận diện lại loại file từ **nội dung**: chỉ chấp nhận avif, bmp, gif, jpeg, png, webp, pdf; PDF phải bắt đầu bằng `%PDF-` (có thể có BOM). | `lib/redmine/thumbnail.rb:33`, `:42`, `:128` |
| BR-CNT-263 | Thumbnail lưu cache theo `<digest>_<filesize>_<size>.thumb`. Tạo quá `thumbnails_generation_timeout` giây (mặc định 10) thì hủy tiến trình. Thất bại → 404. | `app/models/attachment.rb:595`, `lib/redmine/thumbnail.rb:67` |
| BR-CNT-264 | Thumbnail của file không phải ảnh có `Content-Type: image/png`. | `app/controllers/attachments_controller.rb:307` |
| BR-CNT-265 | Dải thumbnail dưới danh sách file chỉ hiện khi `thumbnails_enabled` bật và trang có hỗ trợ: issue, wiki, document, message; news không có. | `app/helpers/attachments_helper.rb:39`, `app/views/news/show.html.erb:34` |
| BR-CNT-266 | Xem trước tài liệu văn phòng cần Pandoc: `.docx`, `.odt` luôn được; `.rtf` từ Pandoc 2.14.2; `.xlsx`, `.pptx` từ 3.8.3. File nguồn tối đa 10 MB, quá 10 giây thì hủy, kết quả cắt ở 100 KB. Kết quả là Markdown, hiển thị bằng bộ định dạng CommonMark. | `lib/redmine/markdownizer.rb:38`, `:96`, `lib/redmine/configuration.rb:33` |

### 4.14 Watcher

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-280 | Đối tượng theo dõi được: `issue`, `wiki_page`, `wiki`, `news`, `board`, `message`, `enabled_module` (giao diện chỉ dùng với module `news`, nghĩa là "theo dõi mọi news mới của project"). | `app/models/issue.rb:50`, `app/models/enabled_module.rb:22`, `app/views/news/index.html.erb:6` |
| BR-CNT-281 | Tự theo dõi/bỏ theo dõi: cần đăng nhập, không cần quyền riêng. `object_type` không hợp lệ hoặc không tìm thấy đối tượng → 404. Chỉ cần một đối tượng không nhìn thấy được → từ chối truy cập cả yêu cầu. | `app/controllers/watchers_controller.rb:23`, `:256` |
| BR-CNT-282 | "Nhìn thấy được" dùng `visible?` của đối tượng; `enabled_module` không có nên dùng khả năng nhìn thấy project. | `app/controllers/watchers_controller.rb:273` |
| BR-CNT-283 | Theo dõi vẫn được phép ở project đã đóng. Theo dõi lần hai không tạo bản ghi trùng và không báo lỗi. | `app/models/watcher.rb:25`, `lib/plugins/acts_as_watchable/lib/acts_as_watchable.rb:73` |
| BR-CNT-284 | Thêm người khác: cần `add_<loại>_watchers`; bớt người khác: cần `delete_<loại>_watchers`, trên project của **mọi** đối tượng được chọn. Chỉ tồn tại cho `issue`, `wiki_page`, `message`; loại khác → 403, kể cả admin. | `app/controllers/watchers_controller.rb:285`, `lib/redmine/preparation.rb:83`, `:135`, `:157` |
| BR-CNT-285 | Người được thêm phải là `User` hoặc `Group` đang hoạt động và người thao tác nhìn thấy được. `User` không xem được đối tượng bị bỏ qua, không báo lỗi. `Group` luôn được nhận. | `app/controllers/watchers_controller.rb:55`, `lib/plugins/acts_as_watchable/lib/acts_as_watchable.rb:65`, `app/models/principal.rb:119` |
| BR-CNT-286 | Bản ghi watcher chỉ hợp lệ khi principal là `User` đang hoạt động hoặc `Group` gán được (không phải nhóm built-in). | `app/models/watcher.rb:56` |
| BR-CNT-287 | Bớt watcher làm được cả với tài khoản đã khóa. `user_id` không tồn tại → 404. | `app/controllers/watchers_controller.rb:84` |
| BR-CNT-288 | [QUIRK] `create` với `object_type` không hợp lệ → 500; id không tồn tại → 403. | `app/controllers/watchers_controller.rb:116` |
| BR-CNT-289 | Xem danh sách watcher cần `view_<loại>_watchers`. Không có quyền thì chỉ thấy chính mình (nếu đang theo dõi). | `lib/plugins/acts_as_watchable/lib/acts_as_watchable.rb:55` |
| BR-CNT-290 | Một người được coi là đang theo dõi nếu chính họ hoặc một nhóm của họ là watcher. [QUIRK] Nút "Theo dõi" trên giao diện chỉ xét bản ghi trực tiếp của người đó. | `lib/plugins/acts_as_watchable/lib/acts_as_watchable.rb:112`, `app/models/watcher.rb:29` |
| BR-CNT-291 | Danh sách chọn watcher: không gõ từ khóa thì lấy thành viên project (hoặc hợp các project); có từ khóa thì tìm mọi `User` và `Group` đang hoạt động mà người thao tác nhìn thấy. Loại người đang theo dõi (khi chỉ có 1 đối tượng) và người không xem được đối tượng. Mỗi lần 100 người, có "xem thêm". | `app/controllers/watchers_controller.rb:154` |
| BR-CNT-292 | Người nhận thông báo từ watcher: user đang hoạt động, nhóm được mở ra thành thành viên, bỏ trùng, bỏ người không có email, người chọn không nhận email (`none`), và người không còn xem được đối tượng. | `lib/plugins/acts_as_watchable/lib/acts_as_watchable.rb:122` |
| BR-CNT-293 | Mất quyền xem **không** tự xóa watcher. Tác vụ `redmine:watchers:prune` xóa watcher của user không còn xem được đối tượng; giữ `Group`, và đối tượng không có `visible?` (`enabled_module`). Danh sách hiển thị biểu tượng cảnh báo cạnh người đó. | `app/models/watcher.rb:42`, `:61`, `lib/tasks/redmine.rake:59`, `app/helpers/watchers_helper.rb:57` |
| BR-CNT-294 | Auto-watch chỉ áp dụng cho issue, theo tùy chọn `auto_watch_on` của từng user: `issue_created`, `issue_contributed_to`, `issue_assigned_to_me`. Chỉ thêm khi user hoạt động, xem được issue và chưa theo dõi (kể cả qua nhóm). News và forum tự theo dõi vô điều kiện (BR-CNT-104, 179). | `app/models/concerns/issue/auto_watchable.rb:25`, `app/models/user_preference.rb:47` |
| BR-CNT-295 | Xóa đối tượng xóa mọi watcher của nó. Xóa user hoặc nhóm xóa các watcher của họ. | `lib/plugins/acts_as_watchable/lib/acts_as_watchable.rb:33`, `app/models/user.rb:1093`, `app/models/group.rb:120` |

### 4.15 Reaction

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-310 | Chỉ có một loại reaction ("like"), dùng cho `Journal`, `Issue`, `Message`, `News`, `Comment`. Loại khác → 403. | `lib/redmine/reaction.rb:23`, `app/controllers/reactions_controller.rb:51` |
| BR-CNT-311 | Nhìn thấy reaction khi `reactions_enabled` bật và đối tượng nhìn thấy được. Không có permission riêng. | `lib/redmine/reaction.rb:26` |
| BR-CNT-312 | Thêm/bỏ reaction cần đăng nhập, nhìn thấy reaction, và project **đang hoạt động** (không đóng). Sai → 403; chưa đăng nhập → 401. | `lib/redmine/reaction.rb:31`, `app/controllers/reactions_controller.rb:62` |
| BR-CNT-313 | Mỗi người tối đa một reaction trên một đối tượng; thêm lần nữa không đổi gì. | `app/controllers/reactions_controller.rb:29` |
| BR-CNT-314 | Bỏ reaction chỉ tác động lên bản ghi của chính mình; id của người khác bị bỏ qua, vẫn trả 200. | `app/controllers/reactions_controller.rb:38` |
| BR-CNT-315 | Số đếm và danh sách chỉ gồm người mà người xem **nhìn thấy được**, nên hai người có thể thấy số khác nhau. Mới nhất trước. | `app/models/reaction.rb:28`, `:44` |
| BR-CNT-316 | Tooltip hiện tối đa 10 tên, phần còn lại ghi "và x người khác". Không có ai thì không có tooltip. | `app/helpers/reactions_helper.rb:22` |
| BR-CNT-317 | Reaction không gửi email và không ghi activity. | `app/models/reaction.rb:20` |
| BR-CNT-318 | Xóa đối tượng xóa reaction của nó. [QUIRK] Xóa news xóa comment bằng lệnh hàng loạt nên reaction của các comment đó còn lại mồ côi. | `lib/redmine/reaction.rb:39`, `app/models/news.rb:26` |

### 4.16 Mention (`@login`)

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-330 | Mention tạo thông báo ở: `text` của wiki, `description` của issue, `notes` của journal. Ở nơi khác (news, forum, document) `@login` chỉ thành link. | `app/models/wiki_content.rb:28`, `app/models/issue.rb:62`, `app/models/journal.rb:63` |
| BR-CNT-331 | Chỉ tính người **mới** được nhắc: các login có trong nội dung mới mà không có trong nội dung cũ. | `lib/redmine/acts/mentionable.rb:66` |
| BR-CNT-332 | Người được nhắc phải đang hoạt động và người sửa nhìn thấy được. Khi gửi còn loại người không có email, chọn `none`, hoặc không xem được đối tượng. | `lib/redmine/acts/mentionable.rb:45`, `:74` |
| BR-CNT-333 | Cú pháp: `@` đứng đầu dòng hoặc sau ký tự không phải chữ/số/`_`, theo sau là `A-Z a-z 0-9 _ - @ .`. Dấu câu ngay sau login không thuộc login. | `lib/redmine/acts/mentionable.rb:96` |
| BR-CNT-334 | Trước khi quét, bỏ đoạn trích dẫn (`>`), và khối `<pre>` (Textile) hoặc khối rào ` ``` `/`~~~` (CommonMark). | `lib/redmine/acts/mentionable.rb:78` |
| BR-CNT-335 | [QUIRK] Trích dẫn chỉ được bỏ khi xuống dòng là CRLF và không nằm ở dòng đầu, nên trích dẫn gửi qua API (LF) vẫn tạo mention. Login trong code nội tuyến `` `@dev` `` cũng tạo thông báo dù không thành link. | `lib/redmine/acts/mentionable.rb:82` |
| BR-CNT-336 | Gợi ý khi gõ `@`: cần một trong các quyền `add_<loại>_watchers`. Không từ khóa: tối đa 100 thành viên project; có từ khóa: tối đa 10 user trong toàn hệ thống. Chỉ `User`, chỉ người xem được đối tượng. | `app/controllers/watchers_controller.rb:220`, `lib/redmine/preparation.rb:83` |

## 5. Thuật toán

### 5.1 Lưu trang wiki (`PUT /projects/:project/wiki/:title`)

```text
page = wiki.findPage(title) ?? new WikiPage(title)      # có đi theo redirect, xem BR-CNT-009
if page.protected and not can(protect_wiki_pages): return 403
wasNew = page.isNew
gán các trường được phép của page từ params.wiki_page    # BR-CNT-025

content = page.content ?? new Content(version = 1)
input = params.content ?? params.wiki_page{text, comments, version} ?? {}
content.comments = input.comments
if params.section có giá trị and định dạng hỗ trợ sửa từng phần:
    parts = tách content.text thành [trước, phần thứ section, sau]
    if params.section_hash có giá trị and params.section_hash != md5(parts[1]): CONFLICT
    if parts[1] không rỗng: parts[1] = input.text
    content.text = nối các phần không rỗng bằng "\n\n"
else:
    if input.version có giá trị: expectedVersion = input.version
    content.text = input.text
content.author = currentUser

transaction:
    validate và lưu page; lỗi -> rollback
    if content.text thay đổi:
        validate content; lỗi -> rollback
        UPDATE wiki_contents SET ..., version = expectedVersion + 1 WHERE version = expectedVersion
        0 dòng bị cập nhật -> rollback, CONFLICT
        thêm bản ghi wiki_content_versions
gắn file đính kèm (sau commit)
gửi thông báo wiki_content_added / wiki_content_updated nếu sự kiện được bật
```

### 5.2 Đổi tên hoặc chuyển trang

```text
# chạy trước khi lưu, khi title hoặc wiki thay đổi; (W0,T0) là vị trí cũ, (W1,T1) là vị trí mới
for r in redirect có đích == (W0, T0):
    r.đích = (W1, T1)
    if r.nguồn == r.đích: xóa r else: lưu r             # không để redirect trỏ về chính nó
xóa redirect có nguồn == (W1, T1)                        # vị trí mới nay là trang thật
if redirect_existing_links != "0":
    tạo redirect (W0, T0) -> (W1, T1)
if W1 != W0 and page.parent.wiki != W1: page.parent = null
if page đang là trang đầu hoặc is_start_page được chọn:
    page.wiki.start_page = T1
lưu page
if W1 != W0:
    for child in page.children:
        child.wiki = W1; lưu child theo cùng thuật toán
        nếu lưu lỗi: child.parent = null, child ở lại W0
```

Nhờ cập nhật redirect cũ ở bước đầu, chuỗi đổi tên A → B → C để lại A → C và B → C, không tạo chuỗi redirect. Đổi tên ngược lại C → A xóa redirect A.

[QUIRK] So sánh tiêu đề trong bước này phân biệt hoa thường. Đổi `Wiki` thành `WIKI` tạo redirect `Wiki → WIKI`; redirect này vô hại vì khi tìm trang luôn ưu tiên trang thật.

[QUIRK] Tạo trang mới đè lên tiêu đề đang có redirect không xóa redirect; trang thật được ưu tiên. Nếu sau này xóa trang mới, redirect cũ có hiệu lực trở lại.

### 5.3 Xóa trang có trang con

```text
if page khóa and not can(protect_wiki_pages): return 403
if page có con cháu:
    switch params.todo:
        "nullify":  không làm gì                         # con trực tiếp thành trang gốc khi xóa
        "destroy":  xóa mọi con cháu
        "reassign": target = trang cùng wiki có id = reassign_to_id
                    if target null: dừng, không xóa      # BR-CNT-073
                    mỗi con trực tiếp: parent = target
        khác:       if là form: hiện trang hỏi, dừng
                    # API không có todo: tiếp tục như "nullify"
xóa page; con trực tiếp còn lại có parent_id = null
```

### 5.4 Annotate

```text
lines = mỗi dòng của phiên bản V: {version: null, author: null, text}
cur = V
while tồn tại phiên bản trước P của cur:
    dòng nào xuất hiện ở cur mà không có ở P (theo diff dòng) và chưa có version:
        version = cur.version, author = cur.author
    if mọi dòng đã có version: dừng
    cur = P
dòng chưa có version: version = cur.version; author = cur.author chỉ khi cur.version == 1
```

### 5.5 Quyền trên file đính kèm theo đối tượng chứa

| Đối tượng | Xem | Sửa tên/mô tả | Xóa |
|---|---|---|---|
| (mồ côi) | là tác giả | là tác giả | là tác giả |
| `WikiPage` | `view_wiki_pages` | `edit_wiki_pages` | `delete_wiki_pages_attachments` và qua được khóa trang (BR-CNT-040) |
| `News` | `view_news` | `manage_news` | `manage_news` |
| `Document` | `view_documents` | `edit_documents` | `delete_documents` |
| `Message` | `view_messages` | `edit_messages` | `edit_messages` |
| `Project` | `view_files` | `manage_files` | `manage_files` |
| `Version` | như project | `view_issues` và `manage_files` | như project |
| `Issue` | issue nhìn thấy và `view_issues` | issue nhìn thấy và sửa được thuộc tính | như cột sửa |
| `CustomValue` | field và đối tượng cha nhìn thấy được | xem [05-custom-fields.md](05-custom-fields.md) | xem [05-custom-fields.md](05-custom-fields.md) |
| `User` (ảnh đại diện) | chính người đó hoặc admin | không ai | không ai |

Với mọi dòng dùng quyền project, đối tượng chứa cũng phải nhìn thấy được. Tác giả message chỉ có `edit_own_messages` sửa được nội dung nhưng không xóa được file trong message của mình. Nguồn: `app/models/{wiki_page,news,document,message,project,version,issue,custom_value,user}.rb` (`acts_as_attachable`, `attachments_*?`).

### 5.6 Chọn kiểu hiển thị trang xem file

```text
if đuôi là .patch / .diff:                         hiện diff (inline hoặc side-by-side, nhớ lựa chọn vào preference)
elif MIME theo đuôi là image/*:                    hiện ảnh (SVG cũng vào đây, nhưng tải về chứ không inline)
elif là PDF (theo content_type; nếu trống hoặc octet-stream thì theo đuôi):  hiện khung PDF
elif là văn bản and filesize <= file_max_size_displayed KB:
        .md/.markdown -> CommonMark; .textile -> Textile; khác -> tô màu mã nguồn kèm số dòng
elif chuyển được sang Markdown (BR-CNT-266):       hiện bản Markdown
elif video/* hoặc audio/*:                          trình phát của trình duyệt
else:                                               "không xem trước được" kèm link tải
```

## 6. Luồng xử lý

### 6.1 Lưu trang wiki

```mermaid
flowchart TD
    A["PUT wiki/:title"] --> B{"Có edit_wiki_pages và project đang hoạt động?"}
    B -- không --> X1["Từ chối truy cập"]
    B -- có --> C["Tìm trang (theo cả redirect) hoặc tạo mới"]
    C --> D{"Trang khóa và thiếu protect_wiki_pages?"}
    D -- có --> X2["403"]
    D -- không --> E{"Có section?"}
    E -- có --> F{"section_hash khớp phần hiện tại?"}
    F -- không --> K["Xung đột: form báo notice_locking_conflict, API 409"]
    F -- "có hoặc không gửi hash" --> G["Thay phần đó trong nội dung hiện tại"]
    E -- không --> H["Dùng toàn bộ text và version gửi lên"]
    G --> I{"Trang hợp lệ?"}
    H --> I
    I -- không --> X3["Hiện lại form / API 422"]
    I -- có --> J{"text có thay đổi?"}
    J -- không --> N["Commit, không tạo phiên bản"]
    J -- có --> L{"text không rỗng, ghi chú tối đa 1024?"}
    L -- không --> X3
    L -- có --> M{"version khớp với DB?"}
    M -- không --> K
    M -- có --> O["Lưu content, version + 1, thêm bản ghi phiên bản, commit"]
    O --> P["Gửi thông báo và webhook"]
    N --> Q["Gắn file đính kèm"]
    P --> Q
    Q --> R["Form: về trang; API: 201 hoặc 204"]
```

### 6.2 Hai người cùng sửa

```mermaid
sequenceDiagram
    participant A as Người A
    participant S as Hệ thống
    participant B as Người B
    A->>S: mở form sửa (version 5)
    B->>S: mở form sửa (version 5)
    A->>S: lưu, version=5
    S-->>A: thành công, trang thành version 6
    B->>S: lưu, version=5
    S-->>B: xung đột, form giữ nguyên nội dung B vừa gõ
    Note over B,S: Form vẫn mang version=5, bấm lưu lại sẽ tiếp tục xung đột
    B->>S: mở lại form sửa (version 6), gộp tay
    B->>S: lưu, version=6
    S-->>B: thành công, version 7
```

### 6.3 Đổi tên hoặc chuyển trang

```mermaid
flowchart TD
    A["Gửi form rename"] --> B{"Có rename_wiki_pages hoặc manage_wiki?"}
    B -- không --> X["Từ chối truy cập"]
    B -- có --> C{"Qua được khóa trang?"}
    C -- không --> X2["403"]
    C -- có --> D{"Có đổi wiki_id?"}
    D -- có --> E{"Có rename_wiki_pages ở project đích?"}
    E -- không --> F["Bỏ qua wiki_id"]
    E -- có --> G["Nhận wiki mới"]
    D -- không --> H
    F --> H{"Tiêu đề hợp lệ, không trùng; trang cha hợp lệ?"}
    G --> H
    H -- không --> X3["Hiện lại form với lỗi"]
    H -- có --> I["Trỏ các redirect cũ sang vị trí mới"]
    I --> J["Xóa redirect đang chiếm tiêu đề mới"]
    J --> K{"redirect_existing_links bật?"}
    K -- có --> L["Tạo redirect từ vị trí cũ"]
    K -- không --> M
    L --> M["Cập nhật start_page nếu là trang đầu, lưu trang"]
    M --> N{"Đã đổi wiki?"}
    N -- có --> O["Chuyển trang con đệ quy; con lỗi ở lại và thành trang gốc"]
    N -- không --> P["Chuyển về trang với tiêu đề mới"]
    O --> P
```

### 6.4 Xóa trang có trang con

```mermaid
flowchart TD
    A["DELETE wiki/:title"] --> B{"Có delete_wiki_pages và qua được khóa trang?"}
    B -- không --> X["Từ chối truy cập / 403"]
    B -- có --> C{"Có con cháu?"}
    C -- không --> Z["Xóa trang, phiên bản, file, watcher, redirect trỏ tới"]
    C -- có --> D{"todo"}
    D -- "nullify" --> Z
    D -- "destroy" --> E["Xóa toàn bộ con cháu"] --> Z
    D -- "reassign" --> F{"Trang đích thuộc wiki này?"}
    F -- không --> X2["Không xóa (form 500, API 406)"]
    F -- có --> G["Gán con trực tiếp cho trang đích"] --> Z
    D -- "không có" --> H{"Là API?"}
    H -- không --> I["Hiện trang hỏi cách xử lý trang con"]
    H -- có --> Z
    Z --> W["Con trực tiếp còn lại thành trang gốc"]
    W --> R["Form: về mục lục; API: 204"]
```

### 6.5 Tải file bằng token rồi gắn vào đối tượng

```mermaid
sequenceDiagram
    participant C as Client
    participant U as POST /uploads
    participant D as Kho file
    participant O as Lưu đối tượng
    C->>U: body nhị phân, application/octet-stream, ?filename=
    alt Content-Type khác
        U-->>C: 406
    else không có quyền upload ở project nào
        U-->>C: 401 hoặc 403
    else quá cỡ hoặc đuôi bị cấm
        U-->>C: 422 kèm lỗi
    else hợp lệ
        U->>D: ghi file, tính SHA-256
        U->>D: khử trùng lặp với file giống hệt
        U-->>C: 201 với id và token
    end
    C->>O: tạo issue/news/document... kèm attachments[n][token, filename, description]
    alt token sai hoặc đã dùng
        O-->>C: lỗi warning_attachments_not_saved, đối tượng không được lưu
        Note over C,O: Riêng wiki: trang vẫn lưu, file bị bỏ qua
    else token đúng
        O->>D: gán container cho attachment
        O-->>C: đối tượng đã lưu kèm file
    end
    Note over U,D: File không được gắn sẽ bị tác vụ prune xóa sau 1 ngày
```

### 6.6 Quyết định cho phép truy cập file

```mermaid
flowchart TD
    A["Yêu cầu xem, tải hoặc thumbnail"] --> B{"Attachment tồn tại và tên trong URL khớp?"}
    B -- không --> N["404"]
    B -- có --> C{"File đọc được trên đĩa?"}
    C -- không --> N
    C -- có --> D{"Đã gắn vào đối tượng?"}
    D -- không --> E{"Là tác giả?"}
    E -- không --> F["Từ chối truy cập"]
    E -- có --> H
    D -- có --> G{"Đối tượng cho phép xem file (bảng 5.5)?"}
    G -- không --> F
    G -- có --> H{"Action"}
    H -- "xem" --> I["Chọn kiểu hiển thị (5.6)"]
    H -- "thumbnail" --> J{"Tạo được thumbnail?"}
    J -- không --> N
    J -- có --> K["Gửi ảnh inline"]
    H -- "tải" --> L["Tăng downloads nếu thuộc Project hoặc Version"]
    L --> M{"disposition=inline và là PDF hoặc ảnh raster?"}
    M -- có --> K2["Gửi inline kèm CSP sandbox"]
    M -- không --> K3["Gửi dạng attachment kèm CSP sandbox"]
```

### 6.7 Tạo topic và trả lời

```mermaid
flowchart TD
    A["Gửi message"] --> B{"Board thuộc project, có add_messages?"}
    B -- không --> X["404 hoặc từ chối truy cập"]
    B -- có --> C{"Là trả lời?"}
    C -- không --> D{"subject và content hợp lệ?"}
    D -- không --> E["Hiện lại form với lỗi"]
    D -- có --> F["Lưu topic; locked, sticky, board_id chỉ nhận khi có edit_messages"]
    C -- có --> G["Gán parent = topic gốc, cùng board"]
    G --> H{"Topic không khóa và nội dung hợp lệ?"}
    H -- không --> I["Không lưu, vẫn báo thành công (QUIRK)"]
    H -- có --> J["Lưu trả lời, replies_count + 1"]
    F --> K["Tính lại bộ đếm board, last_message_id"]
    J --> L["Tính lại last_reply_id của topic"] --> K
    K --> M["Tác giả theo dõi topic"]
    M --> N["Gắn file, gửi thông báo message_posted"]
    N --> O["Chuyển về topic, mở đúng trang chứa trả lời"]
```

### 6.8 Thêm và bớt watcher

```mermaid
flowchart TD
    A["Yêu cầu watcher"] --> B{"Cho chính mình?"}
    B -- có --> C{"Đã đăng nhập?"}
    C -- không --> X1["Chuyển tới đăng nhập / 401"]
    C -- có --> D{"Loại hợp lệ và tìm thấy đối tượng?"}
    D -- không --> X2["404"]
    D -- có --> E{"Mọi đối tượng đều nhìn thấy được?"}
    E -- không --> X3["403"]
    E -- có --> F["Thêm hoặc xóa bản ghi, cập nhật nút"]
    B -- "không, thêm" --> G{"Có add_loại_watchers trên mọi project?"}
    G -- không --> X3
    G -- có --> H["Lọc principal đang hoạt động và nhìn thấy được"]
    H --> I{"Là User mà không xem được đối tượng?"}
    I -- có --> J["Bỏ qua, không báo lỗi"]
    I -- "không, hoặc là Group" --> K["Thêm nếu chưa có"]
    B -- "không, bớt" --> L{"Có delete_loại_watchers?"}
    L -- không --> X3
    L -- có --> M{"Tìm thấy user_id?"}
    M -- không --> X2
    M -- có --> N["Xóa bản ghi watcher"]
```

### 6.9 Bật/tắt reaction

```mermaid
flowchart TD
    A["POST hoặc DELETE reactions"] --> B{"Đã đăng nhập?"}
    B -- không --> X1["401"]
    B -- có --> C{"reactions_enabled bật và loại được hỗ trợ?"}
    C -- không --> X2["403"]
    C -- có --> D{"Tìm thấy đối tượng?"}
    D -- không --> X3["404"]
    D -- có --> E{"Nhìn thấy đối tượng và project đang hoạt động?"}
    E -- không --> X2
    E -- có --> F{"Phương thức"}
    F -- POST --> G["Tìm hoặc tạo reaction của mình"]
    F -- DELETE --> H{"id là reaction của mình trên đối tượng này?"}
    H -- có --> I["Xóa"]
    H -- không --> J["Không làm gì"]
    G --> K["Vẽ lại nút: số đếm và tooltip theo người xem"]
    I --> K
    J --> K
```

## 7. Tác động phụ và xóa dây chuyền

| Khi xóa | Xóa theo | Giữ lại, đổi giá trị |
|---|---|---|
| Wiki | Trang (kéo theo dòng dưới), redirect hai chiều, watcher | |
| Trang wiki | Content, phiên bản, file, watcher, redirect trỏ tới | Trang con: `parent_id = null` |
| News | Comment, file, watcher, reaction của news | Reaction của comment còn mồ côi |
| Comment | Reaction của comment | Giảm `comments_count` |
| Document | File, giá trị custom field | |
| Board | Message (kéo theo dòng dưới), watcher | Board con: `parent_id = null` |
| Message (topic) | Mọi trả lời, file, watcher, reaction | Tính lại bộ đếm |
| Attachment | File trên đĩa nếu không còn ai dùng chung, thumbnail, bản xem trước | |

Sự kiện thông báo do module này phát ra: `wiki_content_added`, `wiki_content_updated`, `news_added`, `news_comment_added`, `document_added`, `file_added`, `message_posted`. Chỉ gửi khi sự kiện nằm trong setting `notified_events`. Webhook có cho trang wiki (tạo, sửa, xóa). Người nhận và nội dung: [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md). Xóa không gửi email.

## 8. Setting và permission liên quan

### 8.1 Setting và cấu hình

| Tên | Mặc định | Ảnh hưởng |
|---|---|---|
| `wiki_compression` | rỗng | BR-CNT-061 |
| `attachment_max_size` | 5120 (KB) | BR-CNT-201 |
| `bulk_download_max_size` | 102400 (KB) | BR-CNT-249 |
| `attachment_extensions_allowed`, `attachment_extensions_denied` | rỗng | BR-CNT-202 |
| `file_max_size_displayed` | 512 (KB) | Mục 5.6 |
| `thumbnails_enabled`, `thumbnails_size` | 1, 100 | BR-CNT-261, 265 |
| `reactions_enabled` | 1 | BR-CNT-311 |
| `default_users_auto_watch_on` | xem [13-settings-system.md](13-settings-system.md) | BR-CNT-294 |
| `feeds_limit` | 15 | BR-CNT-164 |
| `notified_events` | xem file 13 | Mục 7 |
| `configuration.yml`: `attachments_storage_path`, `imagemagick_convert_command`, `gs_command`, `thumbnails_generation_timeout`, `pandoc_command`, `max_attachments_at_once`, `max_concurrent_ajax_uploads` | `files/`, …, 10 giây, …, 50, 2 | Mục 4.10 đến 4.13 |

### 8.2 Permission

| Chức năng | Permission |
|---|---|
| Xem trang, mục lục | `view_wiki_pages` |
| Xem lịch sử, phiên bản cũ, diff, annotate | `view_wiki_edits` |
| Xuất | `export_wiki_pages` |
| Tạo, sửa, preview, thêm file | `edit_wiki_pages` |
| Đổi tên, đổi trang cha, chuyển project | `rename_wiki_pages` |
| Xóa trang, xóa phiên bản | `delete_wiki_pages` |
| Xóa file của trang | `delete_wiki_pages_attachments` |
| Khóa trang và thao tác trên trang khóa | `protect_wiki_pages` |
| Xóa toàn bộ wiki, đặt trang đầu | `manage_wiki` |
| News | `view_news`, `manage_news`, `comment_news` |
| Document | `view_documents`, `add_documents`, `edit_documents`, `delete_documents` |
| Files | `view_files`, `manage_files` |
| Forum | `view_messages`, `add_messages`, `edit_messages`, `edit_own_messages`, `delete_messages`, `delete_own_messages`, `manage_boards` |
| Watcher | `view_`, `add_`, `delete_` + `issue_watchers`, `wiki_page_watchers`, `message_watchers` |

Điều kiện "phải đăng nhập" hoặc "phải là thành viên" của từng permission: [01b-permission-matrix.md](01b-permission-matrix.md).

## 9. Kịch bản nghiệm thu

| # | Given | When | Then |
|---|---|---|---|
| 1 | Trang `Start` ở version 5, hai người cùng mở form | Cả hai sửa rồi lưu với `version=5` | Người sau bị báo xung đột, nội dung đã gõ còn nguyên trên form, trang ở version 6 |
| 2 | Người B sửa phần 3 trong khi A đã lưu phần 2 | B lưu với `section=3` và hash đúng | Thành công, giữ cả sửa đổi của A |
| 3 | Trang ở version 3 | Lưu với cùng `text`, chỉ đổi ghi chú | Vẫn version 3, ghi chú không được lưu |
| 4 | Trang có version 1, 2, 3 | Xóa version 3 rồi sửa trang | Sau khi xóa nội dung là của version 2; lần sửa tạo lại version 3 |
| 5 | Trang có version 1, 2, 3 | Xóa version 2, xem diff của version 3 | So sánh version 1 với 3 |
| 6 | Trang chỉ có 1 phiên bản | Xóa phiên bản đó | Trang bị xóa |
| 7 | Đổi tên `A` → `B` → `C`, giữ redirect | Mở `A` | Chuyển thẳng tới `C` |
| 8 | Tiếp theo #7 | Đổi `C` → `A` | `A` là trang thật; `B` và `C` chuyển tới `A` |
| 9 | `A` là trang đầu của wiki | Đổi tên thành `Home` | `start_page = Home` |
| 10 | Trang P có con C; wiki đích đã có trang tên C | Chuyển P sang wiki đích | P sang wiki đích, C ở lại wiki cũ và không còn trang cha |
| 11 | Trang A là cha của B | Đặt cha của A là B | Lỗi `circular_dependency` |
| 12 | Trang khóa, người dùng có `edit_wiki_pages` | Gửi PUT | 403 |
| 13 | Người dùng không có `protect_wiki_pages`, wiki chưa có `Sidebar` | Tạo trang `Sidebar` | Bị từ chối |
| 14 | Trang có con | API DELETE không có `todo` | 204, trang con thành trang gốc |
| 15 | `attachment_max_size = 1` | Tải file 1024 byte và 1025 byte | File đầu được nhận, file sau 422 |
| 16 | `attachment_extensions_allowed = "png"` | Tải file `README` (không đuôi) | Bị từ chối |
| 17 | Hai người tải hai file cùng nội dung, khác tên | Xóa một bản ghi | File trên đĩa còn, bản ghi kia vẫn tải được; xóa nốt thì file mất |
| 18 | Token đã gắn vào news A | Tạo news B với cùng token | Lỗi `warning_attachments_not_saved`, B không được tạo |
| 19 | File mồ côi của A | B mở URL tải file | Từ chối truy cập |
| 20 | File `x.svg` đính kèm trong wiki | Tải với `disposition=inline` | Trả dạng attachment |
| 21 | File của version, client gửi ETag khớp | Tải lại | 304 và `downloads` tăng 1 |
| 22 | Hai file cùng tên `a.png` trong một trang | Trang chứa `![](a.png)` | Hiện file tải lên sau |
| 23 | Topic có 2 trả lời, trả lời thứ hai | Trả lời vào trả lời thứ nhất | Trả lời mới có `parent_id` là topic |
| 24 | Topic đã khóa | Gửi trả lời | Không có trả lời mới |
| 25 | Topic có 30 trả lời | Chuyển topic sang board khác cùng project | 31 message chuyển theo, bộ đếm hai board đúng |
| 26 | Người viết có `delete_own_messages`, topic có trả lời của người khác | Người đó xóa topic của mình | Topic và mọi trả lời bị xóa |
| 27 | Issue riêng tư, user U không xem được | Thêm U làm watcher | Không thêm, không báo lỗi |
| 28 | Nhóm G theo dõi trang wiki, thành viên M không xem được trang | Trang được sửa | M không nhận email |
| 29 | Project đã đóng | Bấm theo dõi / bấm reaction | Theo dõi được; reaction bị 403 |
| 30 | X và Y đã "like"; người xem không nhìn thấy Y | Xem đối tượng | Số đếm là 1 |
| 31 | Nội dung wiki đã có `@dev` | Sửa thêm đoạn khác, giữ `@dev` | `dev` không nhận thêm thông báo mention |

Nguồn kịch bản: `test/functional/wiki_controller_test.rb`, `test/unit/wiki_page_test.rb`, `test/unit/attachment_test.rb`, `test/functional/attachments_controller_test.rb`, `test/unit/message_test.rb`, `test/functional/messages_controller_test.rb`, `test/unit/watcher_test.rb`, `test/functional/reactions_controller_test.rb`, và chạy thử trực tiếp trên ứng dụng ở commit `fa1aa8c1d`.
