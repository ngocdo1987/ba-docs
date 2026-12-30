# 08. Lập kế hoạch, hoạt động, tìm kiếm (Gantt, Calendar, Roadmap, Reports, Activity, Search, Menu)

Mã rule: `BR-VIEW-xxx`. Quy ước chung xem [CONVENTIONS.md](CONVENTIONS.md).

## 1. Mục đích và phạm vi

Module này mô tả các màn hình **chỉ đọc**, tổng hợp dữ liệu từ những module khác: biểu đồ Gantt, lịch tháng, roadmap, báo cáo tổng hợp issue, dòng hoạt động (activity), tìm kiếm, trang chào và menu. Phần khó của module là quy tắc chọn dữ liệu, thứ tự, giới hạn và quyền xem, không phải thao tác ghi.

Phần do file khác quản lý:

| Nội dung | File |
|---|---|
| Cơ chế quyền, điều kiện xem project/issue | [01-authorization.md](01-authorization.md) |
| Công thức % hoàn thành của version, trạng thái version, sharing | [03-projects.md](03-projects.md) |
| Issue, relation, journal, private note | [04-issues.md](04-issues.md) |
| Bộ lọc `IssueQuery`, query mặc định, export CSV danh sách issue | [06-queries-import-export.md](06-queries-import-export.md) |
| News, wiki, document, message | [09-content-collaboration.md](09-content-collaboration.md) |
| Changeset | [11-repositories.md](11-repositories.md) |
| Định dạng REST API | [12-rest-api.md](12-rest-api.md) |

## 2. Thực thể và thuộc tính nghiệp vụ

Module không có bảng riêng. Dữ liệu duy nhất nó ghi là tùy chọn cá nhân trong `user_preferences`:

| Tùy chọn | Ý nghĩa | Mặc định |
|---|---|---|
| `gantt_zoom` | Mức zoom Gantt, 1 đến 4 | 2 |
| `gantt_months` | Số tháng hiển thị | 6 |
| `activity_scope` | Các loại hoạt động đã chọn | rỗng (dùng loại mặc định) |

Hai khái niệm dùng chung:

- **Sự kiện hoạt động (event)**: bản ghi của module khác, được quy về một dạng chung gồm `title`, `description`, `author`, `datetime`, `url`, `type`, `group`. Xem 4.6.
- **Kết quả tìm kiếm**: cặp (loại, id) kèm thứ hạng là thời điểm của bản ghi.

## 3. Vòng đời

Không có trạng thái riêng.

## 4. Business rule

### 4.1 Gantt: tham số và dữ liệu

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-001 | Mở Gantt cần quyền `view_gantt` trên project, hoặc ở ít nhất một role khi xem toàn cục. Issue hiển thị theo bộ lọc `IssueQuery` hiện hành (dùng chung session với danh sách issue), luôn bỏ nhóm (`group_by`). | `app/controllers/gantts_controller.rb:33`, `lib/redmine/preparation.rb:167` |
| BR-VIEW-002 | Tháng bắt đầu: có `year > 0` thì dùng `year` và `month` (1 đến 12; sai hoặc thiếu thì tháng 1). Không có `year` hợp lệ thì dùng tháng hiện tại của người xem và **bỏ qua** `month`. | `lib/redmine/helpers/gantt.rb:64` |
| BR-VIEW-003 | `zoom` lấy từ tham số, rồi tùy chọn cá nhân; ngoài khoảng 1 đến 4 thì là 2. `months` tương tự; ngoài khoảng 1 đến `gantt_months_limit` thì là 6. | `lib/redmine/helpers/gantt.rb:75` |
| BR-VIEW-004 | Người đã đăng nhập: `zoom` và `months` đang dùng được lưu vào tùy chọn cá nhân nếu khác giá trị đã lưu, ngay khi mở trang. | `lib/redmine/helpers/gantt.rb:80` |
| BR-VIEW-005 | Khoảng hiển thị: từ ngày 1 của tháng bắt đầu đến ngày cuối của tháng thứ `months`. Nút trước/sau dưới biểu đồ dịch `months` tháng; nút trước/sau cạnh bộ lọc dịch 1 tháng. | `lib/redmine/helpers/gantt.rb:86`, `lib/redmine/helpers/gantt.rb:109`, `app/views/gantts/_query_form.html.erb:97` |
| BR-VIEW-006 | Issue lấy theo thứ tự cây project (`lft`) rồi `id`, tối đa `gantt_items_limit` issue. Giới hạn này cắt **trước** khi sắp xếp để vẽ. | `lib/redmine/helpers/gantt.rb:159` |
| BR-VIEW-007 | Issue không bị lọc theo khoảng ngày: issue ngoài khoảng vẫn chiếm một dòng nhưng không có thanh. | `lib/redmine/helpers/gantt.rb:159` |
| BR-VIEW-008 | Project hiển thị gồm project của các issue và mọi project tổ tiên mà người xem thấy được. | `lib/redmine/helpers/gantt.rb:182` |
| BR-VIEW-009 | Version chỉ hiện nếu có ít nhất một issue đang hiển thị thuộc version đó. | `lib/redmine/helpers/gantt.rb:212` |

### 4.2 Gantt: thứ tự, giới hạn và cách vẽ

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-010 | Trong mỗi project: dòng project, rồi issue không có version, rồi từng version kèm issue của nó. Project con nằm sau, thụt vào một cấp. | `lib/redmine/helpers/gantt.rb:257` |
| BR-VIEW-011 | Version sắp theo `effective_date`, rồi tên, rồi `id`; version không có ngày nằm cuối. | `lib/redmine/helpers/gantt.rb:808` |
| BR-VIEW-012 | Issue sắp theo cây cha con: so sánh lần lượt cặp (`start_date`, `id`) của từng tổ tiên từ gốc xuống. Không có `start_date` thì coi như sớm nhất. Tổ tiên không hiển thị vẫn được dùng để sắp. | `lib/redmine/helpers/gantt.rb:783` |
| BR-VIEW-013 | Issue con chỉ thụt vào khi issue cha cũng đang hiển thị trong cùng nhóm. | `lib/redmine/helpers/gantt.rb:282` |
| BR-VIEW-014 | Tổng số dòng (project + version + issue) đạt `gantt_items_limit` thì dừng vẽ và hiện cảnh báo bị cắt bớt. [QUIRK] Số dòng vừa đúng bằng giới hạn, không thiếu dòng nào, vẫn hiện cảnh báo. | `lib/redmine/helpers/gantt.rb:322` |
| BR-VIEW-015 | Thanh project: từ ngày bắt đầu sớm nhất đến ngày kết thúc muộn nhất của issue và version chia sẻ cho project; thiếu một đầu thì không vẽ. Không có tiến độ. | `lib/redmine/helpers/gantt.rb:388`, `app/models/project.rb:729` |
| BR-VIEW-016 | Thanh version: từ `start_date` sớm nhất trong các issue của version đến ngày hạn (`effective_date`) của version, nhãn kèm % hoàn thành tính trên issue người xem thấy được. Thiếu ngày thì không vẽ. | `lib/redmine/helpers/gantt.rb:400` |
| BR-VIEW-017 | Thanh issue: từ `start_date` đến `due_date`; không có `due_date` thì dùng ngày hạn của version. Không có ngày kết thúc theo cách trên thì không có thanh lẫn nhãn. Có ngày kết thúc nhưng không có `start_date` thì chỉ có nhãn. | `lib/redmine/helpers/gantt.rb:415`, `app/models/issue.rb:1439` |
| BR-VIEW-018 | Nhãn issue: `<status> <done_ratio>%`; bỏ phần % khi tracker tắt trường `done_ratio`. | `lib/redmine/helpers/gantt.rb:415` |
| BR-VIEW-019 | Vị trí thanh, phần đã hoàn thành và phần trễ tính theo mục 5.1. | `lib/redmine/helpers/gantt.rb:733` |
| BR-VIEW-020 | Quan hệ chỉ vẽ cho loại `blocks` (đỏ) và `precedes` (xanh), và chỉ khi cả hai issue đang hiển thị. Tắt được bằng tùy chọn `draw_relations` (mặc định bật). | `lib/redmine/helpers/gantt.rb:168`, `app/models/issue_query.rb:109` |
| BR-VIEW-021 | Đường tiến độ (`draw_progress_line`) mặc định tắt. Nối, theo thứ tự dòng, điểm tiến độ của từng issue/version: đã đóng thì nằm trên vạch hôm nay; chưa làm tới khoảng hiển thị thì ở mép trái; vượt khoảng thì ở mép phải; còn lại ở cuối phần đã hoàn thành. Không vẽ khi hôm nay nằm ngoài khoảng. | `app/models/issue_query.rb:118`, `app/javascript/controllers/gantt/chart_controller.js:379` |
| BR-VIEW-022 | Hiện thêm cột (`draw_selected_columns`) mặc định tắt; khi bật, hiện các cột của query trừ `tracker`, `id`, `subject`. [QUIRK] Nếu không gửi tham số này, giá trị được lấy nhầm từ tùy chọn `draw_progress_line`. | `app/models/issue_query.rb:147` |
| BR-VIEW-023 | Đánh dấu issue: quá hạn (`due_date` trước hôm nay và chưa đóng); chậm tiến độ khi `start_date + floor((due_date - start_date + 1) * done_ratio / 100) <= hôm nay`; đã đóng. | `app/models/issue.rb:1028`, `app/models/issue.rb:1033` |
| BR-VIEW-024 | Mức chi tiết trục thời gian HTML: `zoom` 1 chỉ có tháng; từ 2 có tuần; từ 3 có ngày; 4 có số ngày. Mỗi ngày rộng 2, 4, 8, 16 px. | `app/helpers/gantt_helper.rb:50`, `app/helpers/gantt_helper.rb:153` |
| BR-VIEW-025 | Ngày không làm việc được tô khác: theo setting `non_working_week_days` và danh sách ngày nghỉ khai báo. Khai báo cả 7 ngày trong tuần đều nghỉ thì coi như không có ngày nghỉ hằng tuần. | `lib/redmine/utils/date_calculation.rb:77` |
| BR-VIEW-026 | Xuất PDF và PNG cần quyền `export_issues` theo cách kiểm tra như BR-TIME-102; thiếu thì 403. PNG chỉ có khi server cài được công cụ xử lý ảnh, nếu không trả 406. Tên file `<identifier>-gantt.<đuôi>`, toàn cục là `gantt.<đuôi>`. | `app/controllers/gantts_controller.rb:40` |

### 4.3 Calendar

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-030 | Cần quyền `view_calendar` trên project hoặc ở ít nhất một role khi xem toàn cục. Dùng bộ lọc `IssueQuery` hiện hành, bỏ nhóm và sắp xếp. | `app/controllers/calendars_controller.rb:31`, `lib/redmine/preparation.rb:163` |
| BR-VIEW-031 | Tháng hiển thị: `year` phải lớn hơn 1900; khi đó `month` từ 1 đến 12 được dùng, sai thì lấy tháng hiện tại. `year` thiếu hoặc sai thì lấy tháng hiện tại và bỏ qua `month`. | `app/controllers/calendars_controller.rb:32` |
| BR-VIEW-032 | Lưới lịch gồm các tuần đầy đủ phủ kín tháng, nên có thể có ngày của tháng trước và sau. | `lib/redmine/helpers/calendar.rb:36` |
| BR-VIEW-033 | Ngày đầu tuần theo setting `start_of_week` (1 = thứ Hai, 6 = thứ Bảy, 7 = Chủ nhật); giá trị khác thì theo ngôn ngữ của người xem. | `lib/redmine/helpers/calendar.rb:85` |
| BR-VIEW-034 | Số tuần là số tuần ISO của ngày thứ Năm thuộc hàng đó: `isoWeek(ngày + (11 - thứ_ISO(ngày)) mod 7)`. | `lib/redmine/helpers/calendar.rb:55` |
| BR-VIEW-035 | Issue hiện ở ngày `start_date` và ngày `due_date` nếu nằm trong lưới; trùng ngày thì chỉ hiện một lần. Các ngày ở giữa không hiện. | `app/controllers/calendars_controller.rb:46`, `lib/redmine/helpers/calendar.rb:74` |
| BR-VIEW-036 | Version hiện ở ngày `effective_date`, chỉ một lần. Version lấy theo phạm vi project của query, không theo các bộ lọc issue khác. | `app/controllers/calendars_controller.rb:57`, `lib/redmine/helpers/calendar.rb:67` |

### 4.4 Roadmap

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-040 | Roadmap thuộc project và cần quyền `view_issues`. | `app/controllers/versions_controller.rb:27`, `lib/redmine/preparation.rb:61` |
| BR-VIEW-041 | Tracker được chọn: theo `tracker_ids` nếu có gửi (kể cả gửi rỗng = không chọn gì), nếu không thì các tracker của project có `is_in_roadmap`. | `app/controllers/versions_controller.rb:183` |
| BR-VIEW-042 | Có gồm subproject hay không: theo `with_subprojects`, nếu không gửi thì theo setting `display_subprojects_issues`. | `app/controllers/versions_controller.rb:40` |
| BR-VIEW-043 | Version hiển thị: version chia sẻ cho project, cộng version của subproject thấy được khi gồm subproject; bỏ trùng; sắp theo thứ tự version (BR-VIEW-011). | `app/controllers/versions_controller.rb:43` |
| BR-VIEW-044 | Mặc định ẩn version đã hoàn thành và liệt kê chúng ở cột bên theo thứ tự ngược. Có tham số `completed` thì hiện tất cả. Version đã hoàn thành khi `status = closed`, hoặc `effective_date` trước hôm nay và không còn issue mở. | `app/controllers/versions_controller.rb:46`, `app/models/version.rb:279` |
| BR-VIEW-045 | Issue dưới mỗi version: issue thấy được, thuộc tracker đã chọn và các project đang xét; sắp theo cây project, vị trí tracker, `id`. | `app/controllers/versions_controller.rb:53` |
| BR-VIEW-046 | Version chia sẻ từ project ngoài phạm vi đang xét bị ẩn nếu không có issue nào được liệt kê. | `app/controllers/versions_controller.rb:60` |
| BR-VIEW-047 | Thanh tiến độ và số issue mở/đóng của version tính trên **mọi** issue người xem thấy được của version, không theo tracker đã chọn. Công thức ở [03-projects.md](03-projects.md). | `app/views/versions/_overview.html.erb:18` |
| BR-VIEW-048 | Mỗi version hiện: ngày hạn và còn/quá bao nhiêu ngày, mô tả, custom field, tiến độ, nội dung trang wiki gắn với version, danh sách issue. | `app/views/versions/index.html.erb:31` |
| BR-VIEW-049 | API trả mọi version chia sẻ cho project, không áp dụng các bộ lọc trên. | `app/controllers/versions_controller.rb:62` |

### 4.5 Báo cáo tổng hợp issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-050 | Cần quyền `view_issues` trên project. Chỉ đếm issue người xem thấy được; gồm subproject theo setting `display_subprojects_issues`. | `app/controllers/reports_controller.rb:25`, `app/models/issue.rb:1691` |
| BR-VIEW-051 | Bảy bảng: tracker, version, priority, category, người được giao, tác giả, subproject. Trang tổng hợp có cột Mở, Đóng, Tổng; trang chi tiết có thêm một cột cho mỗi status. | `app/controllers/reports_controller.rb:25`, `app/controllers/reports_controller.rb:45` |
| BR-VIEW-052 | Dòng của mỗi bảng: tracker đang dùng thấy được; version chia sẻ; mọi priority theo thứ tự ngược, kể cả đã tắt; category của project; thành viên (gồm nhóm nếu `issue_group_assignment` bật); tác giả là thành viên; subproject thấy được. | `app/controllers/reports_controller.rb:27` |
| BR-VIEW-053 | Bảng version, category, người được giao có thêm dòng cuối `[none]` cho issue không có giá trị. | `app/controllers/reports_controller.rb:28` |
| BR-VIEW-054 | [QUIRK] Dòng chỉ gồm giá trị hiện có của project. Issue giao cho người không còn là thành viên không nằm ở dòng nào nhưng vẫn được cộng vào tổng cuối bảng. | `app/helpers/reports_helper.rb:21` |
| BR-VIEW-055 | Bảng subproject luôn gồm mọi subproject, không phụ thuộc setting, và không có dòng của chính project. | `app/models/issue.rb:1679` |
| BR-VIEW-056 | Ô bằng 0 hiện `-`; ô khác 0 liên kết tới danh sách issue đã lọc tương ứng. | `app/helpers/reports_helper.rb:37` |
| BR-VIEW-057 | Các cột status là những status xuất hiện trong workflow của tracker thuộc project và project con đang dùng. | `app/controllers/reports_controller.rb:104`, `app/models/project.rb:521` |
| BR-VIEW-058 | CSV trang chi tiết cần `export_issues`; không có dòng tổng. Tên file `report-<loại>.csv`. Loại không hợp lệ trả 404. | `app/controllers/reports_controller.rb:47`, `app/controllers/reports_controller.rb:90`, `app/helpers/reports_helper.rb:47` |

### 4.6 Activity (dòng hoạt động)

**Nguồn sự kiện.** Mỗi loại (type) có một hoặc nhiều provider. "Mặc định" nghĩa là được chọn sẵn khi người dùng chưa chọn gì.

| Type | Bản ghi | Mốc thời gian | Lọc theo tác giả bằng | Quyền | Mặc định |
|---|---|---|---|---|---|
| `issues` | `Issue` (tạo issue) | `created_on` | `author_id` | Issue thấy được | Có |
| `issues` | `Journal` của issue, chỉ khi có đổi status hoặc có ghi chú | `created_on` | `user_id` | Issue thấy được + quy tắc private note | Có |
| `changesets` | `Changeset` | `committed_on` | `user_id` | `view_changesets` | Có |
| `news` | `News` | `created_on` | `author_id` | `view_news` | Có |
| `documents` | `Document` | `created_on` | không hỗ trợ | `view_documents` | Có |
| `documents` | Tệp đính kèm của document | `created_on` | `author_id` | `view_documents` | Có |
| `files` | Tệp đính kèm của version hoặc project | `created_on` | `author_id` | `view_files` | Có |
| `wiki_edits` | Từng phiên bản nội dung wiki | `updated_on` | `author_id` | `view_wiki_edits` | Không |
| `messages` | Bài viết và trả lời trên board | `created_on` | `author_id` | `view_messages` | Không |
| `time_entries` | Time entry | `created_on` | `user_id` | Theo BR-TIME-040 | Không |

Nguồn: `lib/redmine/preparation.rb:412`; khai báo từng model ở `app/models/issue.rb:59`, `app/models/journal.rb:53`, `app/models/changeset.rb:50`, `app/models/news.rb:37`, `app/models/document.rb:40`, `app/models/attachment.rb:43`, `app/models/wiki_content_version.rb:44`, `app/models/message.rb:53`, `app/models/time_entry.rb:46`.

**Cách trình bày sự kiện.**

| Bản ghi | `title` | `description` | `type` | Nhóm (`group`) |
|---|---|---|---|---|
| Issue | `<tracker> #<id> (<status>): <subject>` | mô tả | `issue` hoặc `issue-closed` theo trạng thái **hiện tại** | chính nó |
| Journal | `<tracker> #<id> (<status mới>): <subject>`, bỏ phần status nếu không đổi | ghi chú | `issue-closed` / `issue-edit` / `issue-note` | issue |
| Changeset | mã revision và dòng đầu commit | phần còn lại của commit message | `changeset` | chính nó |
| News | tiêu đề | mô tả | `news` | chính nó |
| Document | `Document: <title>`; tác giả là người tải tệp đính kèm **sớm nhất**, có thể trống | mô tả | `document` | chính nó |
| Attachment | tên tệp | mô tả tệp | `attachment` | chính nó |
| Phiên bản wiki | `Wiki edit: <trang> (#<phiên bản>)` | ghi chú khi sửa | `wiki-page` | trang wiki |
| Message | `<board>: <subject>` | nội dung | `message` hoặc `reply` | bài gốc |
| Time entry | `<giờ> (<issue nếu thấy được, nếu không là project>)` | ghi chú | `time-entry` | issue |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-060 | Xem activity cần quyền `view_project`; mỗi loại lại lọc theo quyền riêng ở bảng trên. | `app/controllers/activities_controller.rb:22`, `lib/redmine/preparation.rb:37` |
| BR-VIEW-061 | Mỗi trang phủ `activity_days_default` ngày (mặc định 10). `from` là **ngày cuối** của trang; thiếu hoặc không đọc được thì là hôm nay theo múi giờ người xem. | `app/controllers/activities_controller.rb:26` |
| BR-VIEW-062 | Nút trước/sau dịch đúng một trang. Ẩn nút sau khi trang đang xem đã chứa hôm nay. | `app/views/activities/index.html.erb:15` |
| BR-VIEW-063 | [QUIRK] Hai biên ngày được so sánh như 00:00 theo múi giờ của DB (UTC), không theo múi giờ người xem, trong khi việc nhóm theo ngày lại dùng múi giờ người xem. Vì vậy ngày đầu trang có thể thiếu hoặc thừa vài giờ. Biên cuối tính cả sự kiện đúng 00:00:00 của ngày kế tiếp. | `lib/plugins/acts_as_activity_provider/lib/acts_as_activity_provider.rb:67` |
| BR-VIEW-064 | Có gồm subproject hay không: theo `with_subprojects`, nếu không gửi thì theo `display_subprojects_issues`. | `app/controllers/activities_controller.rb:34` |
| BR-VIEW-065 | Lọc theo người: `user_id` phải là user đang hoạt động và người xem thấy được, nếu không trả 404. Provider không hỗ trợ lọc theo tác giả (`Document`) thì không trả sự kiện nào. | `app/controllers/activities_controller.rb:35`, `lib/plugins/acts_as_activity_provider/lib/acts_as_activity_provider.rb:71` |
| BR-VIEW-066 | Loại được đề xuất trong project: những loại mà người xem có quyền ở project hoặc ít nhất một project con. Ở trang toàn cục: mọi loại. | `lib/redmine/activity/fetcher.rb:36` |
| BR-VIEW-067 | Chọn loại bằng tham số `show_<type>`. [QUIRK] Chỉ xét tham số có mặt hay không, nên `show_issues=0` vẫn là chọn. | `app/controllers/activities_controller.rb:43` |
| BR-VIEW-068 | Không gửi `show_<type>` nào: nếu đang lọc theo người thì chọn mọi loại; nếu không thì dùng lựa chọn đã lưu (giao với loại được đề xuất), rỗng thì dùng loại mặc định. | `app/controllers/activities_controller.rb:50` |
| BR-VIEW-069 | Lựa chọn loại được lưu vào `activity_scope` chỉ khi gửi form bằng nút Apply (`submit`). | `app/controllers/activities_controller.rb:45` |
| BR-VIEW-070 | [QUIRK] Khách ẩn danh gửi form cũng lưu lựa chọn vào user Anonymous dùng chung, nên ảnh hưởng mọi khách ẩn danh khác. Bản mới chỉ nên lưu cho người đã đăng nhập. | `app/controllers/activities_controller.rb:46` |
| BR-VIEW-071 | [QUIRK] Loại mặc định không giao với loại được đề xuất trong project. Dữ liệu vẫn lọc đúng quyền nên không lộ thông tin. | `lib/redmine/activity/fetcher.rb:81` |
| BR-VIEW-072 | Sự kiện sắp theo thời gian giảm dần, nhóm theo ngày của người xem. Trong một ngày, sự kiện cùng nhóm (`group`) đứng liền nhau: nhóm nào có sự kiện mới nhất lên trước; các sự kiện sau trong nhóm hiện thụt vào. | `app/helpers/activities_helper.rb:23`, `app/controllers/activities_controller.rb:68` |
| BR-VIEW-073 | Mô tả rút gọn: chỉ xét 10240 ký tự đầu, gộp các dòng trích dẫn liên tiếp thành `> ...`, bỏ mọi thứ từ thẻ `<pre>` hoặc `<code>` đầu tiên, cắt còn 240 ký tự. | `app/helpers/application_helper.rb:435` |
| BR-VIEW-074 | Atom: bỏ qua khoảng ngày, lấy `feeds_limit` sự kiện mới nhất của các loại đã chọn. Tiêu đề feed là `<project hoặc tên hệ thống>: <tên người lọc \| tên loại nếu chỉ chọn một \| Activity>`. Xác thực được bằng `key` (atom key). | `app/controllers/activities_controller.rb:60`, `app/controllers/activities_controller.rb:71` |
| BR-VIEW-075 | Atom: mỗi mục có thêm tên project ở tiêu đề khi khác project của feed; email tác giả chỉ có khi người đó không ẩn email. | `app/views/common/feed.atom.builder:16`, `app/views/common/feed.atom.builder:27` |
| BR-VIEW-076 | Danh sách chọn người: "tôi" và các user đang hoạt động là thành viên của project (toàn cục: của các project thấy được). | `app/helpers/activities_helper.rb:36` |
| BR-VIEW-077 | Khối Activity ở My page: 10 sự kiện gần nhất do chính người xem tạo, thuộc mọi loại. | `app/helpers/my_helper.rb:182` |

### 4.7 Tìm kiếm: phạm vi và tham số

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-080 | Cần quyền `search_project`. Từ khóa được bỏ khoảng trắng hai đầu. | `app/controllers/search_controller.rb:21`, `lib/redmine/preparation.rb:38` |
| BR-VIEW-081 | Nhảy nhanh: từ khóa là số, có thể kèm `#` ở đầu, và issue đó tồn tại, thấy được thì chuyển thẳng tới issue, bất kể phạm vi project đang chọn. Không thấy được thì tìm kiếm bình thường. API không nhảy. | `app/controllers/search_controller.rb:40` |
| BR-VIEW-082 | Tham số: `all_words` mặc định bật; `titles_only`, `open_issues` mặc định tắt. Gửi tham số với giá trị rỗng là tắt, có giá trị bất kỳ là bật. `attachments`: `0` không tìm trong tệp (mặc định), `1` có tìm, `only` chỉ tìm tệp. | `app/controllers/search_controller.rb:26` |
| BR-VIEW-083 | Phạm vi (`scope`): `all` là mọi project; `my_projects` là project mình là thành viên; `bookmarks` là project đã đánh dấu; `subprojects` là project hiện tại và mọi con cháu; giá trị khác là project hiện tại, hoặc mọi project nếu không ở trong project. Phạm vi rỗng (vd chưa đánh dấu project nào) cho 0 kết quả. | `app/controllers/search_controller.rb:47` |
| BR-VIEW-084 | Loại tìm được: `issues`, `news`, `documents`, `changesets`, `wiki_pages`, `messages`, `projects`. Khi phạm vi là đúng một project thì bỏ `projects` và bỏ loại mà người dùng không có quyền `view_<type>`. | `app/controllers/search_controller.rb:60` |
| BR-VIEW-085 | Chọn loại bằng tham số cùng tên có giá trị khác rỗng; không chọn loại nào thì tìm mọi loại. | `app/controllers/search_controller.rb:68` |
| BR-VIEW-086 | Ô tìm kiếm ở đầu trang gửi `scope = subprojects` khi project hiện tại có project con, và chọn sẵn loại theo trang đang đứng (trang issue, news/bình luận, document, repository, wiki, board/message). | `app/helpers/application_helper.rb:569`, `lib/redmine/search.rb:192` |
| BR-VIEW-087 | Mỗi trang `search_results_per_page` kết quả (`0` coi như 10). API dùng `offset`/`limit`, mặc định 25, tối đa 100. | `app/controllers/search_controller.rb:36` |

### 4.8 Tìm kiếm: khớp và kết quả

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-090 | Từ khóa tách theo khoảng trắng; cụm trong dấu nháy kép là một từ. Bỏ trùng, bỏ từ dài 1 ký tự (trừ chữ Hán), chỉ lấy 5 từ đầu. | `lib/redmine/search.rb:129` |
| BR-VIEW-091 | Không còn từ hợp lệ: hiện lại form trống, không báo lỗi. API trả danh sách rỗng, không có `total_count`. | `app/controllers/search_controller.rb:77` |
| BR-VIEW-092 | Khớp dạng "chứa chuỗi con", không phân biệt hoa thường. Ký tự `%` và `_` do người dùng nhập được hiểu theo nghĩa đen. Bỏ dấu tiếng Việt hay không phụ thuộc DB: PostgreSQL có `unaccent` thì bỏ dấu. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:162`, `lib/redmine/database.rb:73` |
| BR-VIEW-093 | Một từ khớp khi có ở bất kỳ cột nào của nguồn. `all_words` đòi mọi từ đều khớp; tắt thì chỉ cần một từ. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:162` |
| BR-VIEW-094 | Có bốn nguồn tìm độc lập: cột chính, custom field, ghi chú journal, tệp đính kèm. Kết quả là hợp của các nguồn. [QUIRK] Với `all_words`, mọi từ phải nằm trong **cùng một nguồn** (cùng một giá trị custom field, cùng một ghi chú, cùng một tệp); một từ ở tiêu đề và một từ ở ghi chú thì không khớp. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:84` |
| BR-VIEW-095 | Cột chính: issue `subject`, `description`; news `title`, `summary`, `description`; document `title`, `description`; changeset `comments`; wiki `title`, nội dung hiện tại; message `subject`, `content`; project `name`, `identifier`, `description`. | `app/models/issue.rb:51`, `app/models/news.rb:34`, `app/models/document.rb:27`, `app/models/changeset.rb:45`, `app/models/wiki_page.rb:45`, `app/models/message.rb:30`, `app/models/project.rb:73` |
| BR-VIEW-096 | `titles_only`: chỉ tìm cột đầu tiên, không tìm custom field, journal. Tệp chỉ được tìm khi `attachments = only`. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:89` |
| BR-VIEW-097 | Custom field: chỉ field có `searchable`, và chỉ trên project mà người dùng được thấy field đó (field cho mọi người, admin, hoặc có role phù hợp). | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:101`, `app/models/custom_field.rb:279` |
| BR-VIEW-098 | Ghi chú riêng tư chỉ tìm được khi có `view_private_notes`. [QUIRK] Người viết không có quyền này vẫn đọc được ghi chú riêng tư của mình trên trang issue nhưng không tìm ra nó. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:134`, `app/models/journal.rb:86` |
| BR-VIEW-099 | Tệp đính kèm tìm theo tên tệp và mô tả, áp dụng cho mọi loại có đính kèm; quyền xem theo bản ghi chứa tệp. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:142` |
| BR-VIEW-100 | `open_issues` chỉ lọc loại `issues`; các loại khác không đổi. | `app/models/issue.rb:51` |
| BR-VIEW-101 | Chỉ trả bản ghi người dùng thấy được theo quy tắc của từng loại. | `lib/plugins/acts_as_searchable/lib/acts_as_searchable.rb:186` |
| BR-VIEW-102 | Sắp xếp chung mọi loại theo thời điểm giảm dần (`created_on`, riêng changeset là `committed_on`), rồi `id` giảm dần. Không có điểm liên quan. | `lib/redmine/search.rb:122` |
| BR-VIEW-103 | Danh sách kết quả (chỉ cặp loại, id) được lưu cache trong bộ nhớ của tiến trình; chỉ đọc cache khi có tham số `page`, còn lại luôn tính mới. [QUIRK] Khóa cache gồm cả số trang nên trang 2 không dùng lại được kết quả của trang 1; cache không có hạn dùng. Bản mới có thể bỏ cache. | `lib/redmine/search.rb:100`, `app/controllers/search_controller.rb:74` |
| BR-VIEW-104 | Hiển thị: tiêu đề và đoạn mô tả có tô từ khớp, đoạn không khớp dài hơn 100 ký tự rút còn 45 đầu và 45 cuối, tổng phần xem trước khoảng 1200 ký tự. Có số kết quả theo loại, nhiều nhất trước. | `app/helpers/search_helper.rb:21`, `app/helpers/search_helper.rb:57` |
| BR-VIEW-105 | Khi có kết quả issue và không tìm trong tệp, có liên kết mở danh sách issue với bộ lọc tương đương: `any_searchable` (hoặc `subject`) với toán tử chứa mọi từ `~` hay chứa một trong các từ `*~`, trạng thái, phạm vi project, sắp `updated_on` giảm dần. | `app/helpers/search_helper.rb:75` |

### 4.9 Trang chào và robots

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-110 | Trang chủ hiện `welcome_text` và 5 news mới nhất trong các project thấy được. Không có menu chính. | `app/controllers/welcome_controller.rb:21`, `app/models/news.rb:88` |
| BR-VIEW-111 | `robots.txt` xem được không cần đăng nhập. Nếu `login_required` bật: cấm toàn bộ. Nếu tắt: cấm repository, danh sách issue, activity của từng project công khai (theo cả identifier và id), cùng Gantt, calendar, activity, search, các URL sắp xếp/lọc issue, PDF, trang đăng nhập, đăng ký, quên mật khẩu. | `app/controllers/welcome_controller.rb:29`, `app/views/welcome/robots.text.erb:1` |

### 4.10 Menu

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-120 | Trang của một project đã lưu dùng menu project. Trang khác dùng menu ứng dụng, trừ trang chào, đăng nhập, quản trị và tài khoản cá nhân thì không có menu chính. | `lib/redmine/menu_manager.rb:60` |
| BR-VIEW-121 | Mục menu project hiện khi: (1) người dùng có quyền khai báo của mục, hoặc nếu không khai báo thì có quyền mở URL của mục (gồm cả việc module đã bật); (2) điều kiện riêng của mục đúng. | `lib/redmine/menu_manager.rb:496` |
| BR-VIEW-122 | Mục không có URL (vd nút "+") chỉ hiện khi có ít nhất một mục con được phép. | `lib/redmine/menu_manager.rb:497` |
| BR-VIEW-123 | Ngoài project, menu chỉ xét điều kiện riêng của mục. | `lib/redmine/menu_manager.rb:505` |
| BR-VIEW-124 | Menu ứng dụng: Projects và Activity luôn hiện; Issues, Spent time, Gantt, Calendar, News hiện khi người dùng có quyền xem tương ứng ở ít nhất một role **và** có ít nhất một project thấy được bật module đó. | `lib/redmine/preparation.rb:196` |
| BR-VIEW-125 | `new_item_menu_tab`: `0` không có nút tạo; `1` có mục "New issue"; `2` (mặc định) có nút "+" với các mục tạo issue, category, version, time entry, news, document, trang wiki, tệp. | `lib/redmine/preparation.rb:316`, `lib/redmine/preparation.rb:371` |
| BR-VIEW-126 | Mục tạo issue cần `add_issues` và có ít nhất một tracker được phép tạo trong project. | `lib/redmine/preparation.rb:322` |
| BR-VIEW-127 | Roadmap hiện khi project có version chia sẻ, hoặc `display_subprojects_issues` bật và subproject có version. | `lib/redmine/preparation.rb:356` |
| BR-VIEW-128 | Wiki hiện khi project đã có wiki; Forums khi có ít nhất một board; Repository khi có repository thuộc loại SCM đang bật trong `enabled_scm`. | `lib/redmine/preparation.rb:392` |
| BR-VIEW-129 | Thứ tự menu project: "+", Overview, Activity, Roadmap, Issues, New issue, Spent time, Gantt, Calendar, News, Documents, Wiki, Forums, Files, Repository, Settings. | `lib/redmine/preparation.rb:314` |
| BR-VIEW-130 | Menu trên cùng: Home; My page (đã đăng nhập); Projects; Administration (admin); Help. Menu tài khoản: Sign in và Register (khách, Register chỉ khi cho tự đăng ký); hồ sơ, tài khoản, Sign out (đã đăng nhập). | `lib/redmine/preparation.rb:171`, `lib/redmine/preparation.rb:182` |
| BR-VIEW-131 | Khi đổi project bằng ô chọn nhanh, hệ thống mở đúng mục đang xem ở project mới nếu mục đó được phép, nếu không thì mở Overview. | `lib/redmine/menu_manager.rb:82` |

## 5. Thuật toán

### 5.1 Vị trí thanh Gantt

Đơn vị là ngày tính từ `from`; vẽ HTML thì nhân `2^zoom` px rồi làm tròn xuống.

```text
function coordinates(start, end, progress):        # from, to: khoảng hiển thị; today: theo người xem
  c = {}
  if start null hoặc end null hoặc start > to hoặc end < from: return c      # không có thanh
  last = to - from + 1
  if start >= from: c.start = c.bar_start = start - from
  else:             c.bar_start = 0                      # không có c.start: không vẽ mốc đầu
  if end <= to:     c.end = c.bar_end = end - from + 1
  else:             c.bar_end = last

  if progress != null:
      progressDate = start + (end - start + 1) * progress / 100       # có phần lẻ của ngày
      if progressDate > from và progressDate > start:
          c.bar_progress_end = progressDate < to ? progressDate - from : last
      if progressDate <= today:
          lateDate = min(today, end) + 1
          if lateDate > from và lateDate > start:
              c.bar_late_end = lateDate < to ? lateDate - from : last
  return c
```

Thứ tự vẽ: cả thanh (phần cần làm), phần trễ, rồi phần đã hoàn thành đè lên trên. Vì vậy issue xong 100% trong quá khứ vẫn có phần trễ nhưng bị che hết.

Ví dụ với khoảng 1/12 đến 31/12, hôm nay 30/12 (đã kiểm chứng):

| start, end, progress | bar | đã làm | trễ |
|---|---|---|---|
| 1/12, 10/12, 0 | 0 đến 10 | không | đến 10 |
| 1/12, 10/12, 50 | 0 đến 10 | đến 5 | đến 10 |
| 29/12, 4/1, 0 | 28 đến 31 | không | đến 31 |
| 29/12, 4/1, 50 | 28 đến 31 | đến 31 | không |
| 26/11, 10/1, 50 | 0 đến 31 | đến 18 | đến 31 |
| 30/12, 30/12, 0 | 29 đến 30 | không | đến 31 [QUIRK] |

[QUIRK] Khi mốc tiến độ hoặc mốc trễ rơi đúng ngày cuối khoảng, nó bị kéo tới mép phải, nên có thể dài hơn cả thanh.

### 5.2 Sắp xếp issue trong một nhóm Gantt

```text
function sortKey(issue):
  keys = []
  cur = issue
  while cur != null:
      keys.addFirst([cur.start_date hoặc ngày rất xa trong quá khứ, cur.id])
      cur = issue cha của cur
  return keys
sắp các issue theo sortKey, so sánh danh sách theo từ điển (danh sách ngắn là tiền tố thì đứng trước)
```

### 5.3 Tách từ khóa tìm kiếm

```text
function tokenize(q):
  parts = mọi đoạn khớp  "[^"]+"  hoặc  chuỗi ký tự liền không phải khoảng trắng
  bỏ dấu nháy kép và khoảng trắng ở đầu/cuối mỗi đoạn
  parts = bỏ trùng(parts), giữ thứ tự
  parts = giữ đoạn dài hơn 1 ký tự, hoặc chứa chữ Hán
  return 5 phần tử đầu
```

| Nhập | Từ khóa |
|---|---|
| `"a b" c dd ee ff gg hh` | `a b`, `dd`, `ee`, `ff`, `gg` |
| `a`, `"x"`, `""` | không có |
| `"unclosed phrase` | `unclosed`, `phrase` |
| `漢` | `漢` |

### 5.4 Nhóm sự kiện trong ngày

```text
function groupDay(events):
  sorted = events sắp theo datetime giảm dần
  out = []
  for e in sorted:
      if nhóm của e chưa được đưa ra:
          for (i, g) in các sự kiện của nhóm trong ngày, datetime giảm dần:
              out.add(g, grouped = i > 0)
          đánh dấu nhóm đã đưa ra
  return out
```

## 6. Luồng xử lý

### 6.1 Dựng Gantt

```mermaid
flowchart TD
    A["Mở Gantt"] --> B{"Có view_gantt?"}
    B -->|"Không"| X["403 hoặc đăng nhập"]
    B -->|"Có"| C["Xác định tháng, zoom, số tháng; lưu tùy chọn cá nhân"]
    C --> D["Đọc IssueQuery, bỏ nhóm"]
    D --> P{"Yêu cầu PDF hoặc PNG mà không được export_issues?"}
    P -->|"Có"| X
    P -->|"Không"| E{"Query hợp lệ?"}
    E -->|"Không"| Y["Hiện lỗi bộ lọc, không có biểu đồ"]
    E -->|"Có"| F["Lấy tối đa gantt_items_limit issue theo cây project, id"]
    F --> G["Xác định project tổ tiên và version cần hiện"]
    G --> H["Duyệt cây project: project, issue không version, version và issue"]
    H --> I{"Số dòng đạt giới hạn?"}
    I -->|"Có"| J["Dừng, đánh dấu bị cắt bớt"]
    I -->|"Không, còn dòng"| K["Tính vị trí thanh (5.1), nhãn, trạng thái"]
    K --> H
    I -->|"Hết dòng"| L["Vẽ quan hệ, đường tiến độ, cột thêm nếu bật"]
    J --> L
    L --> M["Trả HTML, PDF hoặc PNG"]
```

### 6.2 Lấy hoạt động

```mermaid
flowchart TD
    A["Mở Activity"] --> B{"Có view_project?"}
    B -->|"Không"| X["403 hoặc đăng nhập"]
    B -->|"Có"| C{"user_id hợp lệ (nếu có gửi)?"}
    C -->|"Không"| N["404"]
    C -->|"Có"| D["Xác định loại được đề xuất trong project"]
    D --> E{"Có tham số show_type?"}
    E -->|"Có"| F["Dùng các loại đó; có submit thì lưu tùy chọn"]
    E -->|"Không"| G{"Đang lọc theo người?"}
    G -->|"Có"| H["Mọi loại"]
    G -->|"Không"| I["Tùy chọn đã lưu, rỗng thì loại mặc định"]
    F --> J["Với mỗi provider: lọc thời gian, tác giả, quyền, project"]
    H --> J
    I --> J
    J --> K["Gộp, sắp theo thời gian giảm dần"]
    K --> L{"Atom?"}
    L -->|"Có"| M["Lấy feeds_limit sự kiện mới nhất, không giới hạn ngày"]
    L -->|"Không"| O["Nhóm theo ngày người xem, rồi theo nhóm sự kiện (5.4)"]
```

### 6.3 Tìm kiếm

```mermaid
flowchart TD
    A["Nhập từ khóa"] --> B{"Không phải API, là số hoặc #số, issue thấy được?"}
    B -->|"Có"| C["Chuyển tới issue"]
    B -->|"Không"| D["Xác định phạm vi project"]
    D --> E["Xác định loại được phép và loại đã chọn"]
    E --> F["Tách từ khóa (5.3)"]
    F --> G{"Còn từ khóa?"}
    G -->|"Không"| H["Form trống, hoặc API trả rỗng"]
    G -->|"Có"| I["Với mỗi loại, chỉ trong bản ghi thấy được"]
    I --> J{"attachments = only?"}
    J -->|"Không"| K["Tìm cột chính"]
    K --> L{"titles_only?"}
    L -->|"Không"| M["Tìm custom field và ghi chú journal"]
    L -->|"Có"| P["Hợp các nguồn, bỏ trùng"]
    M --> Q{"attachments khác 0?"}
    J -->|"Có"| R["Tìm tên và mô tả tệp"]
    Q -->|"Có"| R
    Q -->|"Không"| P
    R --> P
    P --> S["Sắp chung theo thời điểm, id giảm dần"]
    S --> T["Phân trang, nạp bản ghi, tô từ khớp"]
```

## 7. Tác động phụ và xóa dây chuyền

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-VIEW-140 | Module chỉ ghi tùy chọn cá nhân (`gantt_zoom`, `gantt_months`, `activity_scope`) và bộ lọc issue trong session. | `lib/redmine/helpers/gantt.rb:80`, `app/controllers/activities_controller.rb:45` |
| BR-VIEW-141 | Activity và tìm kiếm đọc trực tiếp từ bản ghi gốc, không có bảng nhật ký hay chỉ mục riêng. Xóa bản ghi thì sự kiện và kết quả tìm kiếm cũng mất; sửa tiêu đề issue thì tiêu đề sự kiện cũ cũng đổi theo. | `lib/plugins/acts_as_activity_provider/lib/acts_as_activity_provider.rb:54` |
| BR-VIEW-142 | Ngày hoạt động gần nhất của project ở danh sách project lấy từ cùng bộ provider này, với mọi loại. | `app/models/project.rb:1056` |

## 8. Setting và permission liên quan

| Setting | Mặc định | Dùng ở |
|---|---|---|
| `gantt_items_limit` | `500` | BR-VIEW-006, 014 |
| `gantt_months_limit` | `24` | BR-VIEW-003 |
| `start_of_week` | rỗng (theo ngôn ngữ) | BR-VIEW-033 |
| `non_working_week_days` | thứ Bảy, Chủ nhật | BR-VIEW-025 |
| `display_subprojects_issues` | bật | BR-VIEW-042, 050, 064, 127 |
| `issue_group_assignment` | tắt | BR-VIEW-052 |
| `activity_days_default` | `10` | BR-VIEW-061 |
| `feeds_limit` | `15` | BR-VIEW-074 |
| `search_results_per_page` | `10` | BR-VIEW-087 |
| `new_item_menu_tab` | `2` | BR-VIEW-125 |
| `welcome_text`, `login_required` | rỗng, tắt | BR-VIEW-110, 111 |

Permission được hỏi tới: `view_gantt`, `view_calendar`, `view_issues`, `export_issues`, `view_project`, `search_project`, `view_changesets`, `view_news`, `view_documents`, `view_files`, `view_wiki_pages`, `view_wiki_edits`, `view_messages`, `view_time_entries`, `view_private_notes`, `add_issues`. Ma trận đầy đủ ở [01-authorization.md](01-authorization.md), setting đầy đủ ở [13-settings-system.md](13-settings-system.md).

## 9. Kịch bản nghiệm thu

1. **Gantt, tham số sai.** When mở với `zoom=9`, `months=99`. Then dùng zoom 2 và 6 tháng.
2. **Gantt bị cắt.** Given giới hạn 10 dòng và nhiều issue hơn. Then vẽ 10 dòng và có cảnh báo.
3. **Gantt, issue không có `due_date`.** Given issue có `start_date` và thuộc version có ngày hạn. Then thanh kéo dài đến ngày hạn của version.
4. **Gantt, tính vị trí.** Then kết quả đúng như bảng 5.1.
5. **Gantt, quan hệ.** Given A `precedes` B, B bị bộ lọc loại. Then không vẽ mũi tên. Given quan hệ `relates`. Then không vẽ.
6. **Calendar.** Given `start_of_week = 1`, xem tháng 1/2010. Then lưới từ 28/12/2009 đến 31/1/2010, tuần đầu là tuần 53.
7. **Calendar, issue dài ngày.** Given issue từ 5 đến 20. Then chỉ hiện ở ngày 5 và 20.
8. **Roadmap.** Given version quá ngày hạn, mọi issue đã đóng. Then không nằm trong danh sách chính mà ở mục version đã hoàn thành. When bật `completed`. Then hiện lại.
9. **Báo cáo, loại không hợp lệ.** When mở báo cáo chi tiết với loại lạ. Then 404.
10. **Activity, thời gian.** When mở với `from=2026-02-10`, mặc định 10 ngày. Then hiện từ 2026-02-01 đến 2026-02-10. When `from=garbage`. Then như không gửi `from`.
11. **Activity, lọc theo người.** Given lọc theo user. Then mọi loại được chọn, không có sự kiện tạo document.
12. **Activity, private note.** Given người xem không có `view_private_notes`. Then ghi chú riêng tư của người khác không xuất hiện.
13. **Activity, lưu lựa chọn.** When mở `?show_news=1` không có `submit`. Then lần sau vẫn dùng lựa chọn cũ. When bấm Apply. Then lần sau chỉ có news.
14. **Tìm kiếm, nhảy nhanh.** When tìm `#3` và issue 3 thấy được. Then mở issue 3. When issue 3 không thấy được. Then hiện trang kết quả, không lộ issue.
15. **Tìm kiếm, tất cả từ.** Given issue có "foo" ở tiêu đề và "bar" chỉ ở ghi chú. When tìm `foo bar` với `all_words`. Then không thấy. When tắt `all_words`. Then thấy.
16. **Tìm kiếm, custom field theo role.** Given field chỉ cho role Manager. When người chỉ có role Reporter tìm giá trị của field. Then không có kết quả.
17. **Tìm kiếm, tệp.** Given tệp `report.pdf` ở issue. When tìm `report.pdf` mặc định. Then không thấy theo tệp. When `attachments=1`. Then thấy issue.
18. **Tìm kiếm, phạm vi một project.** Then kết quả không có loại `projects`.
19. **Menu.** Given project tắt module `gantt`. Then menu project không có Gantt, kể cả với admin.
20. **Menu tạo mới.** Given `new_item_menu_tab = 1` và người dùng không có `add_issues`. Then không có mục "New issue".

Nguồn: `test/unit/lib/redmine/helpers/gantt_test.rb`, `test/functional/gantts_controller_test.rb`, `test/unit/lib/redmine/helpers/calendar_test.rb`, `test/functional/reports_controller_test.rb`, `test/functional/activities_controller_test.rb`, `test/unit/activity_test.rb`, `test/unit/search_test.rb`, `test/functional/search_controller_test.rb`.
