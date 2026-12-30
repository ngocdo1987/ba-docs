# 06. Query, import và export

Nguồn: Redmine 7.0.4.devel, commit `fa1aa8c1d`. Tiền tố quy tắc: `BR-QRY`.

## 1. Mục đích và phạm vi

Tài liệu gồm ba phần gắn với nhau:

1. **Query**: bộ lọc, cột, nhóm, tổng và sắp xếp dùng chung cho danh sách issue, time entry, dự án, người dùng; gồm cả query lưu sẵn, query mặc định, session và tham số URL.
2. **Import**: nhập CSV cho issue, time entry, user, ngày nghỉ.
3. **Export**: CSV, PDF, Atom, ZIP.

Không nằm ở đây:

- Điều kiện nhìn thấy issue, time entry, dự án (`Issue.visible`, `TimeEntry.visible`, `Project.visible`): xem `01-authorization.md`.
- Định dạng custom field và ép kiểu: xem `05-custom-fields.md`.
- Tìm kiếm toàn văn, Gantt, Calendar: xem `08-planning-activity-search.md`.
- Báo cáo thời gian (timelog report): xem `07-time-tracking.md`.
- Hình dạng JSON/XML của API: xem `12-rest-api.md`.

**Nguyên tắc nền**: mọi query luôn chạy trên tập bản ghi người dùng được thấy. Filter chỉ thu hẹp, không bao giờ mở rộng tập đó.

## 2. Thực thể và thuộc tính nghiệp vụ

```mermaid
erDiagram
  queries }o--o| projects : "project_id (null = toàn cục)"
  queries }o--|| users : "user_id (chủ sở hữu)"
  queries }o--o{ roles : "queries_roles"
  projects }o--o| queries : "default_issue_query_id"
  imports ||--o{ import_items : "mỗi dòng dữ liệu đã xử lý"
  imports }o--|| users : "user_id"
```

### 2.1 `queries`

| Thuộc tính | Ý nghĩa |
|---|---|
| `type` | `IssueQuery`, `TimeEntryQuery`, `ProjectQuery`, `ProjectAdminQuery`, `UserQuery` |
| `name`, `description` | tối đa 255 ký tự; `name` bắt buộc |
| `project_id` | null: dùng cho mọi dự án; có giá trị: chỉ hiện trong dự án đó |
| `user_id` | người tạo |
| `visibility` | `0` riêng tư, `1` theo role, `2` công khai |
| `filters` | ánh xạ `tên filter -> {operator, values[]}`, giữ thứ tự |
| `column_names` | danh sách cột có thứ tự; null = theo cột mặc định hiện hành |
| `sort_criteria` | tối đa 3 cặp `[cột, asc\|desc]` |
| `group_by` | tên một cột nhóm được, hoặc rỗng |
| `options` | `totalable_names`, `display_type`, và cho Gantt: `draw_relations`, `draw_progress_line`, `draw_selected_columns` |

Query chưa lưu (dựng từ URL hoặc session) có cùng cấu trúc, mang tên giữ chỗ `_`.

### 2.2 Năm loại query

| Loại | Đối tượng | Ai dùng | Điều kiện xem query | Filter khởi tạo | Sắp xếp mặc định | Khóa phụ cuối |
|---|---|---|---|---|---|---|
| `IssueQuery` | issue nhìn thấy được | người có `view_issues` | `view_issues` | `status_id` = `o` (đang mở) | `id` giảm | `id` giảm |
| `TimeEntryQuery` | time entry nhìn thấy được | người có `view_time_entries` | `view_time_entries` | `spent_on` = `*` | `spent_on` giảm | `id` tăng |
| `ProjectQuery` | dự án nhìn thấy được | mọi người | `search_project` | `status` = `1` (active) | không có | thứ tự cây (`lft`) |
| `ProjectAdminQuery` | **mọi** dự án | admin | admin | `status` = `1` | không có | `lft` |
| `UserQuery` | người dùng thật (không ẩn danh) | admin | admin | `status` = `1` (active) | `login` tăng | không có |

### 2.3 `imports` và `import_items`

| Thực thể | Thuộc tính |
|---|---|
| `imports` | `type`, `user_id`, `filename` (chuỗi hex ngẫu nhiên, đồng thời là định danh trên URL), `settings`, `total_items`, `finished` |
| `imports.settings` | `separator`, `newline`, `wrapper`, `encoding`, `date_format`, `notifications`, `mapping`, `callbacks` |
| `import_items` | `position` (số thứ tự dòng dữ liệu, bắt đầu 1, không tính dòng tiêu đề), `unique_id`, `obj_id` (null = lỗi), `message` (các lỗi, mỗi lỗi một dòng) |

## 3. Vòng đời của import

```mermaid
stateDiagram-v2
  state "Đã tải file" as Uploaded
  state "Đã đọc được file" as Parsed
  state "Đã ánh xạ cột" as Mapped
  state "Đang chạy từng lô" as Running
  state "Hoàn tất" as Finished
  [*] --> Uploaded: file không rỗng
  Uploaded --> Uploaded: sai mã hóa, sai định dạng, 0 dòng
  Uploaded --> Parsed: total_items lớn hơn 0
  Parsed --> Uploaded: bấm Previous
  Parsed --> Mapped: lưu mapping
  Mapped --> Running: bắt đầu
  Running --> Running: còn dòng, mỗi lần tối đa 5 dòng hoặc 10 giây
  Running --> Finished: hết dòng, xóa file
  Finished --> [*]
```

Chỉ cờ `finished` được lưu; các trạng thái khác suy ra từ dữ liệu. Khi `finished = true`, mọi bước khác chuyển về trang kết quả (`app/controllers/imports_controller.rb:118`).

## 4. Business rule: Query

### 4.1 Kiểm tra khi lưu

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-001 | `name` bắt buộc, tối đa 255 ký tự; `description` tối đa 255. | `app/models/query.rb:271` |
| BR-QRY-002 | `visibility` phải là 0, 1 hoặc 2. Bằng 1 thì phải có ít nhất một role, nếu không lỗi "Roles cannot be blank". | `app/models/query.rb:271-278` |
| BR-QRY-003 | Khi `visibility` đổi sang giá trị khác 1, danh sách role bị xóa. | `app/models/query.rb:280` |
| BR-QRY-004 | `ProjectQuery` (và `ProjectAdminQuery`) không được gắn dự án: lỗi `project_id: exclusion`. | `app/models/project_query.rb:24` |
| BR-QRY-005 | Kiểm tra từng filter theo kiểu và toán tử, chi tiết ở 5.2. Lỗi gắn vào query dạng "`<nhãn filter>` is invalid" hoặc "`<nhãn filter>` cannot be blank". | `app/models/query.rb:496` |
| BR-QRY-006 | Tên query **không** cần duy nhất. | `app/models/query.rb:271` |
| BR-QRY-007 | [QUIRK] Không kiểm tra toán tử có hợp với kiểu filter. Toán tử không tồn tại gây lỗi `QueryError`: trang issue và time entry trả 404, trang khác lỗi 500 không được xử lý. Toán tử tồn tại nhưng sai kiểu (ví dụ `o` cho `subject`) sinh câu truy vấn hỏng: trang issue, time entry, gantt, calendar trả lỗi 500 kèm thông báo và xóa query issue khỏi session. Bản viết lại nên trả lỗi kiểm tra. | `app/models/query.rb:1526`, `app/controllers/issues_controller.rb:31`, `app/controllers/application_controller.rb:812` |

### 4.2 Quyền xem, sửa, lưu query

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-010 | Xem được một query khi: là admin; hoặc (query toàn cục **hoặc** có quyền xem tương ứng trong dự án của query) **và** một trong: query công khai; query theo role và người dùng có role khớp; người dùng là chủ. | `app/models/query.rb:413` |
| BR-QRY-011 | Khớp role: query của dự án xét role trong dự án đó; query toàn cục xét role ở bất kỳ membership nào. | `app/models/query.rb:421` |
| BR-QRY-012 | [QUIRK] Danh sách query liệt kê cho admin **không** gồm query riêng tư của người khác, nhưng admin mở trực tiếp bằng `query_id` thì được. | `app/models/query.rb:390`, `app/models/query.rb:414` |
| BR-QRY-013 | Khi liệt kê, query theo role chỉ xét membership ở dự án không archived. | `app/models/query.rb:392-404` |
| BR-QRY-014 | Sửa/xóa được khi: là admin; là chủ của query riêng tư; hoặc query không riêng tư, **có dự án**, và người dùng có `manage_public_queries` ở dự án đó. Query không riêng tư toàn cục chỉ admin sửa được, kể cả chủ của nó cũng không. | `app/models/query.rb:572` |
| BR-QRY-015 | `UserQuery` và `ProjectAdminQuery`: xem và sửa chỉ dành cho admin, bất kể `visibility`. | `app/models/user_query.rb:77`, `app/models/project_admin_query.rb:36` |
| BR-QRY-016 | Tạo query cần `save_queries` hoặc `manage_public_queries` ở dự án (hoặc ở bất kỳ dự án nào nếu tạo từ trang toàn cục). | `app/controllers/queries_controller.rb:25`, `lib/redmine/preparation.rb:50` |
| BR-QRY-017 | Khi lưu, `visibility` và role chỉ được nhận nếu người lưu là admin hoặc có `manage_public_queries` ở dự án của query. Ngược lại query bị **ép thành riêng tư**, không báo lỗi. Query toàn cục: chỉ admin đặt được công khai. | `app/controllers/queries_controller.rb:139` |
| BR-QRY-018 | Tham số `query_is_for_all` đặt `project_id = null`. `default_columns` đặt `column_names = null` để luôn theo cột mặc định. | `app/controllers/queries_controller.rb:132` |
| BR-QRY-019 | Form của `ProjectQuery` không cho chọn "theo role". | `app/views/queries/_form.html.erb:23` |

### 4.3 Query mặc định, session và tham số

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-025 | Query mặc định của issue, lấy cái đầu tiên hợp lệ: (1) `default_issue_query` trong preference của người dùng, nếu họ xem được; (2) `default_issue_query` của dự án, nếu công khai; (3) `setting.default_issue_query`, nếu công khai; (4) không có. | `app/models/issue_query.rb:85` |
| BR-QRY-026 | Query mặc định của danh sách dự án: preference người dùng, rồi `setting.default_project_query` (phải công khai). Time entry, user, admin project không có query mặc định. | `app/models/project_query.rb:49` |
| BR-QRY-027 | Query đang là mặc định của dự án mà không còn công khai: các dự án liên quan bị bỏ query mặc định. Xóa query cũng vậy. | `app/models/issue_query.rb:81-82` |
| BR-QRY-028 | Không áp dụng query mặc định khi: có `query_id`; có `set_filter`; là yêu cầu API; có `without_default` (khi đó tự coi như `set_filter=1`); hoặc session đang giữ một query đã lưu, còn tồn tại, cùng dự án. | `app/controllers/issues_controller.rb:512` |
| BR-QRY-029 | [QUIRK] Nếu có query mặc định, bộ lọc tùy ý (chưa lưu) trong session bị query mặc định **ghi đè** khi mở lại danh sách không kèm tham số. | `app/controllers/issues_controller.rb:521-528` |
| BR-QRY-030 | `query_id` chỉ tìm trong query toàn cục và query của dự án hiện tại, không thấy thì 404. Thấy nhưng không có quyền: 403, hoặc chuyển tới đăng nhập nếu ẩn danh. Query toàn cục mở trong dự án thì chạy trong phạm vi dự án đó. | `app/helpers/queries_helper.rb:359-366` |
| BR-QRY-031 | Dựng query mới từ tham số khi: là API; có `set_filter`; trang không dùng session; session chưa có gì; hoặc session thuộc dự án khác. | `app/helpers/queries_helper.rb:367` |
| BR-QRY-032 | Session giữ, theo từng loại query: hoặc `{id, project_id}`, hoặc `{project_id, filters, group_by, column_names, totalable_names, sort}`. `display_type` không được giữ. | `app/helpers/queries_helper.rb:366`, `app/helpers/queries_helper.rb:374` |
| BR-QRY-033 | Tham số `sort` luôn ghi đè sắp xếp của query cho lần hiển thị đó. [QUIRK] Giá trị này được lưu vào session nhưng **không** được đọc lại khi session giữ query đã lưu. | `app/helpers/queries_helper.rb:398` |
| BR-QRY-034 | Chỉ danh sách issue, gantt, calendar và danh sách user dùng session. Time entry, dự án, admin project và mọi yêu cầu CSV của issue, user không dùng session: URL phải tự mang đủ tham số. | `app/controllers/issues_controller.rb:46`, `app/controllers/users_controller.rb:45`, `app/controllers/timelog_controller.rb:315`, `app/controllers/projects_controller.rb:342`, `app/controllers/admin_controller.rb:40` |
| BR-QRY-035 | Query từ session lỗi khi chạy: xóa query khỏi session để lần sau mở lại được. | `app/controllers/issues_controller.rb:507`, `app/controllers/application_controller.rb:812` |
| BR-QRY-036 | Trang chi tiết issue lấy issue trước/sau từ query trong session (nếu không có thì query mặc định), xét tối đa 500 issue đầu. Vị trí "n of m" chỉ hiện khi tổng nhỏ hơn 500. | `app/controllers/issues_controller.rb:531` |

### 4.4 Định dạng tham số URL

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-040 | Dạng đầy đủ: `f[]` (hoặc `fields[]`) danh sách filter; `op[<f>]` (hoặc `operators`) toán tử; `v[<f>][]` (hoặc `values`) giá trị. Khi có `f`, bộ filter cũ bị **thay hoàn toàn**; `f[]=` rỗng nghĩa là không lọc gì. | `app/models/query.rb:450` |
| BR-QRY-041 | Filter không tồn tại trong ngữ cảnh, hoặc giá trị không phải mảng, bị bỏ qua im lặng. Thiếu `op` hoàn toàn: không filter nào được thêm. Có `op` nhưng thiếu cho một filter: filter đó có toán tử rỗng, query không hợp lệ. | `app/models/query.rb:769`, `app/models/query.rb:792` |
| BR-QRY-042 | Dạng ngắn, dùng khi không có `f`: `<filter>=<toán tử><giá trị>`, các giá trị nối bằng `\|`. Tìm toán tử dài/lớn nhất trước trong các toán tử của kiểu filter; không khớp thì là `=`. Filter dạng ngắn **cộng thêm** vào filter mặc định: `?set_filter=1&tracker_id=1` vẫn giữ `status_id = o`. | `app/models/query.rb:779` |
| BR-QRY-043 | `c[]` cột, `t[]` cột tính tổng, `sort` sắp xếp, `group_by`, `display_type`. Với mỗi khóa, thứ tự lấy: tham số ngoài, rồi `query[column_names]`, `query[totalable_names]`, `query[sort_criteria]`, `query[group_by]`, `query[display_type]`, rồi giá trị hiện có. | `app/models/query.rb:460` |
| BR-QRY-044 | `sort` dạng `cột[:desc]`, phân cách bằng dấu phẩy, tối đa 3 cột: `priority:desc,updated_on`. | `lib/redmine/sort_criteria.rb:26` |
| BR-QRY-045 | Time entry nhận thêm `from`, `to`: thành filter `spent_on` với `><`, `>=` hoặc `<=`. | `app/models/time_entry_query.rb:339` |
| BR-QRY-046 | Danh sách user ở dạng API hoặc CSV (không phải HTML) nhận thêm tham số cũ `name` (thành filter `name ~`) và `group_id` (thành `is_member_of_group =`). | `app/controllers/users_controller.rb:48-55` |
| BR-QRY-047 | Chuyển query thành URL: query đã lưu cho `query_id=<id>`; query chưa lưu cho đủ `f, op, v, c, group_by, t, sort, set_filter=1`. | `app/models/query.rb:474` |

Ví dụ dạng ngắn:

| Tham số | Kết quả |
|---|---|
| `status_id=o` | toán tử `o` |
| `status_id=1\|2` | `=` với `[1, 2]` |
| `status_id=!1` | `!` với `[1]` |
| `due_date=><2024-01-01\|2024-02-01` | `><` với hai ngày |
| `due_date=>t-5` | `>t-` với `5` |
| `subject=~foo` | `~` với `foo` |
| `relates==p1` | `=p` với `1` |
| `done_ratio=>=50` | `>=` với `50` |

### 4.5 Cột, nhóm, tổng, sắp xếp

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-050 | Cột hiển thị = cột `frozen` (chỉ `id` của issue, luôn đứng đầu) + các cột đã chọn theo thứ tự chọn. Tên cột không tồn tại hoặc không còn quyền xem bị bỏ qua. | `app/models/query.rb:841` |
| BR-QRY-051 | Tên đặc biệt `all_inline` = mọi cột inline, theo sau là các cột khác đã chọn. | `app/models/query.rb:883` |
| BR-QRY-052 | Nếu danh sách cột chọn trùng khớp cột mặc định (cả thứ tự), lưu `column_names = null`; query khi đó thay đổi theo setting về sau. | `app/models/query.rb:890` |
| BR-QRY-053 | Cột "block" (`description`, `last_notes`, custom field `text` có `full_width_layout`) hiện thành một dòng riêng dưới mỗi bản ghi. | `app/models/query.rb:855`, `app/models/query.rb:142` |
| BR-QRY-054 | Issue và time entry ở trang toàn cục tự thêm cột `project` vào đầu cột mặc định. | `app/models/issue_query.rb:359`, `app/models/time_entry_query.rb:145` |
| BR-QRY-055 | Cột tính tổng chỉ gồm cột có hỗ trợ tổng. Không chọn thì dùng tổng mặc định trong setting. Tổng tính trên **toàn bộ** kết quả, không phải trang hiện tại; khi có nhóm thì có thêm tổng mỗi nhóm. | `app/models/query.rb:911`, `app/models/query.rb:923`, `app/models/query.rb:1104` |
| BR-QRY-056 | Tổng của custom field loại bỏ bản ghi mà người xem không thấy field đó. | `app/models/query.rb:1174` |
| BR-QRY-057 | `group_by` không hợp lệ thì coi như không nhóm. | `app/models/query.rb:977` |
| BR-QRY-058 | Khi có nhóm, cột nhóm đứng đầu thứ tự sắp xếp: hướng lấy từ `sort_criteria` nếu có cột đó, rồi hướng mặc định của cột, rồi `asc`. | `app/models/query.rb:960` |
| BR-QRY-059 | Nhóm theo cột thời điểm (`created_on`, `updated_on`, `closed_on`) là nhóm theo **ngày** ở múi giờ người dùng. Trong một nhóm, giờ không ảnh hưởng thứ tự. SQLite không hỗ trợ [RAILS]. | `app/models/query.rb:91`, `app/models/query.rb:965` |
| BR-QRY-060 | Nhóm theo custom field loại các bản ghi mà người xem không thấy field ở dự án đó. | `app/models/query.rb:1067` |
| BR-QRY-061 | Tiêu chí sắp xếp: bỏ khóa rỗng, bỏ khóa trùng (giữ lần đầu), chỉ `desc` mới là giảm, còn lại là tăng, giữ tối đa 3. Cột không sắp xếp được bị bỏ qua. | `lib/redmine/sort_criteria.rb:91` |
| BR-QRY-062 | Một số cột có phần thứ tự cố định không đổi chiều: sắp theo `parent` thì `root_id` đổi chiều nhưng `lft` luôn tăng. | `lib/redmine/sort_criteria.rb:99`, `app/models/issue_query.rb:31` |
| BR-QRY-063 | Bấm tiêu đề cột: cột đó thành khóa đầu, các khóa cũ lùi xuống. Bấm lại cột đang đứng đầu thì đảo chiều. Hướng lần đầu là hướng mặc định của cột. | `lib/redmine/sort_criteria.rb:44` |

### 4.6 Phân trang

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-065 | `per_page` chỉ nhận giá trị nằm trong `setting.per_page_options`; giá trị nhận được lưu vào session và dùng chung mọi danh sách. Không có thì lấy lựa chọn đầu tiên, hoặc 25. | `app/controllers/application_controller.rb:712` |
| BR-QRY-066 | `page` nhỏ hơn 1 thành 1. Trang vượt quá trang cuối trả danh sách rỗng, không lỗi. | `lib/redmine/pagination.rb:25` |
| BR-QRY-067 | API: `limit` mặc định 25, tối đa 100; `offset` âm thành 0; không có `offset` thì dùng `page`. | `app/controllers/application_controller.rb:728` |

### 4.7 Phạm vi dự án

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-070 | Query trong dự án P, P không có dự án con (không tính con archived): chỉ bản ghi của P. | `app/models/query.rb:1013` |
| BR-QRY-071 | P có dự án con và query có filter `subproject_id`: `=` lấy P và các con được chọn; `!` lấy P và mọi hậu duệ trừ các con được chọn; `!*` chỉ P; `*` P và mọi hậu duệ. | `app/models/query.rb:991` |
| BR-QRY-072 | P có dự án con, không có filter đó: `setting.display_subprojects_issues` bật thì gồm mọi hậu duệ, tắt thì chỉ P. | `app/models/query.rb:1008` |
| BR-QRY-073 | Query toàn cục (không có dự án): mọi dự án nhìn thấy được. | `app/models/query.rb:985` |

### 4.8 Nguyên tắc đánh giá filter

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-080 | Các filter khác nhau nối bằng AND. Nhiều giá trị trong một filter `=` nối bằng OR. Không có OR giữa các filter. | `app/models/query.rb:1075` |
| BR-QRY-081 | Query không hợp lệ thì không chạy: HTML hiện lỗi và không có kết quả; Atom, CSV, PDF trả 422; API trả danh sách lỗi. | `app/controllers/issues_controller.rb:91` |
| BR-QRY-089 | [QUIRK] Time entry và danh sách dự án không chặn query không hợp lệ ở API, Atom, CSV: toàn bộ filter bị bỏ và trả về **mọi** bản ghi nhìn thấy được. Bản viết lại nên trả lỗi như issue. | `app/controllers/timelog_controller.rb:55-77`, `app/controllers/projects_controller.rb:68-81`, `app/models/query.rb:1065` |
| BR-QRY-082 | `me` được thay bằng id người dùng hiện tại ở: `assigned_to_id`, `author_id`, `user_id`, `watcher_id`, `updated_by`, `last_updated_by`. Riêng `assigned_to_id` và `watcher_id` thêm id các group của người đó. Người ẩn danh: thay bằng `0`, không khớp gì. | `app/models/query.rb:1030` |
| BR-QRY-083 | Custom field `user`: `me` thay bằng id người dùng nếu field nhận User, thêm id group nếu field nhận Group. [QUIRK] Với filter bắc cầu `cf_X.cf_Y`, `me` không được thay nên không khớp gì. | `app/models/query.rb:1196`, `app/models/query.rb:1230` |
| BR-QRY-084 | `project_id` nhận thêm `mine` (dự án người dùng là thành viên) và `bookmarks` (dự án đã đánh dấu). Tập rỗng: `=` không khớp gì, `!` khớp tất cả. | `app/models/query.rb:1042` |
| BR-QRY-085 | [QUIRK] Query đã lưu có filter theo custom field không còn hoặc không còn thấy được: filter đó bị bỏ qua, **kết quả rộng hơn dự kiến**. Filter chuẩn không có trong ngữ cảnh (ví dụ `category_id` ở trang toàn cục) vẫn được áp dụng theo tên cột; tên cột không tồn tại gây lỗi truy vấn. | `app/models/query.rb:1194`, `app/models/query.rb:1061` |
| BR-QRY-086 | Các trường chuẩn bị tắt ở **mọi** tracker đang xét thì không có filter và cột tương ứng. | `app/models/issue_query.rb:297`, `app/models/tracker.rb:151` |
| BR-QRY-087 | Danh sách người trong filter gồm thành viên của dự án (và dự án con), chỉ người nhìn thấy được, sắp theo trạng thái rồi tên. `author` thêm mục Anonymous. Người phụ trách gồm cả group khi `setting.issue_group_assignment` bật. | `app/models/query.rb:641-680` |
| BR-QRY-088 | Nếu ô tìm kiếm chữ có quá 5 từ, chỉ 5 từ đầu được dùng và hiện cảnh báo; query vẫn chạy. | `app/models/query.rb:556`, `lib/redmine/search.rb:129` |

### 4.9 Toán tử hợp lệ theo kiểu filter

Nguồn: `app/models/query.rb:331`.

| Kiểu | Toán tử (theo thứ tự hiển thị; toán tử đầu là mặc định) |
|---|---|
| `list` | `=` `!` |
| `list_with_history` | `=` `!` `ev` `!ev` `cf` |
| `list_status` | `o` `=` `!` `ev` `!ev` `cf` `c` `*` |
| `list_optional` | `=` `!` `!*` `*` |
| `list_optional_with_history` | `=` `!` `ev` `!ev` `cf` `!*` `*` |
| `list_subprojects` | `*` `!*` `=` `!` |
| `date` | `=` `>=` `<=` `><` `<t+` `>t+` `><t+` `t+` `nd` `t` `ld` `nw` `w` `lw` `l2w` `nm` `m` `lm` `y` `>t-` `<t-` `><t-` `t-` `!*` `*` |
| `date_past` | `=` `>=` `<=` `><` `>t-` `<t-` `><t-` `t-` `t` `ld` `w` `lw` `l2w` `m` `lm` `y` `!*` `*` |
| `string` | `~` `*~` `=` `!~` `!` `^` `$` `!*` `*` |
| `text` | `~` `*~` `!~` `^` `$` `!*` `*` |
| `search` | `~` `*~` `!~` |
| `integer`, `float`, `hour` | `=` `>=` `<=` `><` `!*` `*` |
| `relation` | `=` `=p` `=!p` `!p` `*o` `!o` `!*` `*` |
| `tree` | `=` `~` `!*` `*` |

Ma trận toán tử × kiểu filter (`x` = có):

| Toán tử | list | list_ with_ history | list_ status | list_ optional | list_ optional_ with_ history | list_ subprojects | date | date_ past | string | text | search | int/float/ hour | relation | tree |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `=` | x | x | x | x | x | x | x | x | x | | | x | x | x |
| `!` | x | x | x | x | x | x | | | x | | | | | |
| `!*` | | | | x | x | x | x | x | x | x | | x | x | x |
| `*` | | | x | x | x | x | x | x | x | x | | x | x | x |
| `o`, `c` | | | x | | | | | | | | | | | |
| `ev`, `!ev`, `cf` | | x | x | | x | | | | | | | | | |
| `>=`, `<=`, `><` | | | | | | | x | x | | | | x | | |
| `<t+`, `>t+`, `><t+`, `t+`, `nd`, `nw`, `nm` | | | | | | | x | | | | | | | |
| `>t-`, `<t-`, `><t-`, `t-`, `t`, `ld`, `w`, `lw`, `l2w`, `m`, `lm`, `y` | | | | | | | x | x | | | | | | |
| `~` | | | | | | | | | x | x | x | | | x |
| `*~`, `!~` | | | | | | | | | x | x | x | | | |
| `^`, `$` | | | | | | | | | x | x | | | | |
| `=p`, `=!p`, `!p`, `*o`, `!o` | | | | | | | | | | | | | x | |

### 4.10 Ý nghĩa từng toán tử

Kí hiệu: `x` là giá trị của bản ghi, `V` là danh sách giá trị filter, `N` là số ngày, `today` là ngày hôm nay theo múi giờ người dùng.

| Mã | Toán tử | Nhãn | Ý nghĩa chính xác | Nguồn |
|---|---|---|---|---|
| BR-QRY-100 | `=` | is | `x` thuộc `V`. Số nguyên: nhận danh sách ngăn bằng dấu phẩy trong giá trị đầu (`1,5,9`). `float` và `hour`: sai khác không quá 0.00001. Ngày: cả ngày đó; giá trị có giờ thì khớp đúng giây đó. | `app/models/query.rb:1280` |
| BR-QRY-101 | `!` | is not | `x` rỗng **hoặc** `x` không thuộc `V`. Với custom field nhiều giá trị: không giá trị nào thuộc `V`. | `app/models/query.rb:1317`, `app/models/query.rb:1204` |
| BR-QRY-102 | `!*` | none | `x` là null; với chữ và custom field thì gồm cả chuỗi rỗng. | `app/models/query.rb:1328` |
| BR-QRY-103 | `*` | any | ngược với `!*`. | `app/models/query.rb:1331` |
| BR-QRY-104 | `>=`, `<=` | >=, <= | so sánh số, hoặc từ đầu ngày / đến hết ngày. Bản ghi rỗng không khớp. | `app/models/query.rb:1334`, `app/models/query.rb:1347` |
| BR-QRY-105 | `><` | between | gồm cả hai đầu. Ngày: thiếu giá trị thứ hai thì chỉ xét cận dưới. [QUIRK] Số: thiếu giá trị thứ hai thì cận trên là 0. Cận dưới bắt buộc. | `app/models/query.rb:1360` |
| BR-QRY-106 | `o`, `c` | open, closed | status có `is_closed` là `false` / `true`. Chỉ cho `status_id`. | `app/models/query.rb:1373` |
| BR-QRY-107 | `ev` | has been | giá trị hiện tại thuộc `V`, **hoặc** có journal đổi trường này từ một giá trị thuộc `V`. | `app/models/query.rb:1501` |
| BR-QRY-108 | `!ev` | has never been | phủ định của `ev`. | `app/models/query.rb:1501` |
| BR-QRY-109 | `cf` | changed from | có journal đổi trường này từ một giá trị thuộc `V`, không xét giá trị hiện tại. | `app/models/query.rb:1501` |
| BR-QRY-110 | `ev`, `!ev`, `cf` | | chỉ xét journal người dùng được thấy (theo quy tắc private notes); chỉ có ở IssueQuery. | `app/models/query.rb:1503-1509` |
| BR-QRY-111 | `~` | contains | chứa **mọi** từ khóa, thứ tự bất kỳ. | `app/models/query.rb:1490` |
| BR-QRY-112 | `*~` | contains any of | chứa ít nhất một từ khóa. | `app/models/query.rb:1495` |
| BR-QRY-113 | `!~` | doesn't contain | **không chứa từ khóa nào**. [QUIRK] Trường chuẩn: giá trị null **không** khớp. Custom field: giá trị null khớp. | `app/models/query.rb:1492` |
| BR-QRY-114 | `^`, `$` | starts with, ends with | bắt đầu / kết thúc bằng **một trong** các từ khóa. | `app/models/query.rb:1497` |
| BR-QRY-115 | `t` | today | `x = today`. | `app/models/query.rb:1411` |
| BR-QRY-116 | `ld`, `nd` | yesterday, tomorrow | `today - 1`, `today + 1`. | `app/models/query.rb:1414` |
| BR-QRY-117 | `w` | this week | 7 ngày của tuần chứa `today`. Ngày đầu tuần lấy theo **ngôn ngữ** (`general_first_day_of_week`: `en` Chủ nhật; `vi`, `fr`, `de` thứ Hai). | `app/models/query.rb:1420` |
| BR-QRY-118 | `lw`, `nw` | last week, next week | tuần trước, tuần sau. | `app/models/query.rb:1431`, `app/models/query.rb:1453` |
| BR-QRY-119 | `l2w` | last 2 weeks | 14 ngày ngay trước tuần này, không gồm tuần này. | `app/models/query.rb:1442` |
| BR-QRY-120 | `m`, `lm`, `nm` | this/last/next month | trọn tháng lịch. | `app/models/query.rb:1466-1483` |
| BR-QRY-121 | `y` | this year | trọn năm lịch. | `app/models/query.rb:1484` |
| BR-QRY-122 | `>t-` | less than days ago | `x >= today - N`. [QUIRK] Không có cận trên nên gồm cả ngày tương lai. | `app/models/query.rb:1390` |
| BR-QRY-123 | `<t-` | more than days ago | `x <= today - N`. | `app/models/query.rb:1393` |
| BR-QRY-124 | `><t-` | in the past | `today - N <= x <= today`. | `app/models/query.rb:1387` |
| BR-QRY-125 | `t-` | days ago | `x = today - N`. | `app/models/query.rb:1396` |
| BR-QRY-126 | `<t+` | in less than | `x <= today + N`. [QUIRK] Gồm cả ngày quá khứ. | `app/models/query.rb:1405` |
| BR-QRY-127 | `>t+` | in more than | `x >= today + N`. | `app/models/query.rb:1402` |
| BR-QRY-128 | `><t+` | in the next | `today <= x <= today + N`. | `app/models/query.rb:1399` |
| BR-QRY-129 | `t+` | in | `x = today + N`. | `app/models/query.rb:1408` |
| BR-QRY-130 | `=`, `!*`, `*` | (relation) | có quan hệ loại này với một trong các issue id / không có / có. Không có `!` trong danh sách toán tử hiển thị. | `app/models/issue_query.rb:823`, `app/models/issue_query.rb:830` |
| BR-QRY-131 | `=p`, `=!p`, `!p` | any issues in project, any issues not in project, no issues in project | có quan hệ với issue thuộc dự án V / có quan hệ với issue ngoài dự án V / không có quan hệ nào với issue thuộc V. | `app/models/issue_query.rb:843` |
| BR-QRY-132 | `*o`, `!o` | any open issues, no open issues | có / không có quan hệ với issue đang mở. | `app/models/issue_query.rb:853` |
| BR-QRY-133 | `~` | (tree) contains | trong cây: xem từng filter ở 4.12. | `app/models/issue_query.rb:738` |

**Tách từ khóa** (cho `~ *~ !~ ^ $`): cụm trong dấu nháy kép là một từ; còn lại tách theo khoảng trắng; bỏ từ 1 ký tự (trừ chữ Hán); bỏ trùng; giữ tối đa 5. Không còn từ nào thì dùng nguyên chuỗi. So khớp không phân biệt hoa thường; `%` và `_` là ký tự thường. Nguồn: `app/models/query.rb:1550`, `lib/redmine/search.rb:137`, `lib/redmine/database.rb:73`.

### 4.11 Ngày và múi giờ

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-140 | "Hôm nay" và biên ngày tính theo múi giờ trong preference người dùng; không đặt thì theo múi giờ máy chủ. | `app/models/query.rb:1671`, `app/models/user.rb:674` |
| BR-QRY-141 | Cột thời điểm: khoảng `[từ ngày A, đến ngày B]` là từ 00:00:00 ngày A đến hết ngày B ở múi giờ người dùng, đổi về thời điểm lưu trong DB. | `app/models/query.rb:1680` |
| BR-QRY-142 | Giá trị có giờ dạng ISO (`2024-05-05T10:00:00Z`): `>=` và `<=` so theo thời điểm, chính xác tới giây; `=` khớp đúng giây đó. | `app/models/query.rb:1714`, `app/models/query.rb:1685` |
| BR-QRY-143 | [QUIRK] Cột **chỉ có ngày** (`start_date`, `due_date`, `spent_on`, hạn của version) cũng bị áp phép đổi múi giờ. Nếu người dùng ở múi giờ phía tây máy chủ, kết quả lệch một ngày: máy chủ UTC, người dùng Hawaii, `due_date = 2024-01-02` trả về issue có hạn `2024-01-03`. Phía đông thì đúng. Custom field `date` không bị lỗi này. Bản viết lại nên so ngày với ngày. | `app/models/query.rb:1683-1700` |
| BR-QRY-144 | Trong filter ngày tương đối, `N` phải là số nguyên không âm. | `app/models/query.rb:529` |

### 4.12 Filter của `IssueQuery`

"Quy tắc riêng" để trống nghĩa là áp dụng đúng định nghĩa toán tử ở 4.10 lên cột cùng tên. Nguồn danh sách: `app/models/issue_query.rb:152`.

| Mã | Filter | Kiểu | Giá trị chọn / điều kiện có mặt | Quy tắc riêng | Nguồn |
|---|---|---|---|---|---|
| BR-QRY-150 | `status_id` | `list_status` | dự án: status có trong workflow của các tracker; toàn cục: mọi status | | `app/models/query.rb:694` |
| BR-QRY-151 | `project_id` | `list` | chỉ khi toàn cục; `mine`, `bookmarks`, cây dự án nhìn thấy được | BR-QRY-084 | `app/models/query.rb:627` |
| BR-QRY-152 | `tracker_id` | `list_with_history` | tracker nhìn thấy được trong phạm vi | | `app/models/query.rb:582` |
| BR-QRY-153 | `priority_id` | `list_with_history` | mọi priority | | `app/models/issue_query.rb:165` |
| BR-QRY-154 | `author_id` | `list` | `me`, thành viên, Anonymous | | `app/models/query.rb:663` |
| BR-QRY-155 | `author.group` | `list` | group gán được và nhìn thấy | tác giả là group đó hoặc **hiện** là thành viên của group | `app/models/issue_query.rb:629` |
| BR-QRY-156 | `author.role` | `list` | role gán được | tác giả có role đó **trong dự án của issue**; `!` là phủ định | `app/models/issue_query.rb:653` |
| BR-QRY-157 | `assigned_to_id` | `list_optional_with_history` | `me`, thành viên (gồm group nếu setting bật) | `me` gồm cả group của người dùng | `app/models/query.rb:673` |
| BR-QRY-158 | `member_of_group` | `list_optional` | group gán được | người phụ trách là group hoặc thành viên của group; `*`: thuộc bất kỳ group nào; `!*`: chưa giao hoặc không thuộc group nào | `app/models/issue_query.rb:584` |
| BR-QRY-159 | `assigned_to_role` | `list_optional` | role gán được | người phụ trách có role trong dự án của issue; `*`: là thành viên dự án; `!*`, `!`: gồm cả issue chưa giao | `app/models/issue_query.rb:601` |
| BR-QRY-160 | `fixed_version_id` | `list_optional_with_history` | version chia sẻ tới dự án, hoặc mọi version nhìn thấy | | `app/models/query.rb:682` |
| BR-QRY-161 | `fixed_version.due_date` | `date` | | lọc version theo hạn rồi lấy issue thuộc các version đó; `!*` gồm cả issue không có version | `app/models/issue_query.rb:678` |
| BR-QRY-162 | `fixed_version.status` | `list` | open, locked, closed | như trên; `!` gồm cả issue không có version | `app/models/issue_query.rb:669` |
| BR-QRY-163 | `category_id` | `list_optional_with_history` | chỉ khi ở trong dự án; category của dự án đó | | `app/models/issue_query.rb:215` |
| BR-QRY-164 | `subject`, `description` | `text` | | | `app/models/issue_query.rb:220` |
| BR-QRY-165 | `notes` | `text` | | có journal nhìn thấy được với ghi chú thỏa điều kiện; `!~` và `!*`: **không có** journal nào như vậy | `app/models/issue_query.rb:509` |
| BR-QRY-166 | `created_on`, `closed_on` | `date_past` | | | `app/models/issue_query.rb:223` |
| BR-QRY-167 | `updated_on` | `date_past` | | `!*`: chưa từng cập nhật (bằng `created_on`); `*`: đã từng cập nhật | `app/models/issue_query.rb:786` |
| BR-QRY-168 | `start_date`, `due_date` | `date` | | BR-QRY-143 | `app/models/issue_query.rb:226` |
| BR-QRY-169 | `estimated_hours` | `hour` | | nhận `1.5`, `1,5`, `1:30`, `1h30`, `30m` | `app/models/issue_query.rb:538` |
| BR-QRY-170 | `spent_time` | `hour` | cần `view_time_entries` | so tổng giờ của issue, làm tròn 2 số lẻ, không có thì là 0; `*`: lớn hơn 0; `!*`: bằng 0. [QUIRK] Tính **mọi** time entry, kể cả những bản ghi người dùng không được thấy; `=` so bằng tuyệt đối | `app/models/issue_query.rb:542` |
| BR-QRY-171 | `done_ratio` | `integer` | | giá trị lưu, không tính lại | `app/models/issue_query.rb:234` |
| BR-QRY-172 | `is_private` | `list` | cần `set_issues_private` hoặc `set_own_issues_private` ở đâu đó | `1` = Yes, `0` = No | `app/models/issue_query.rb:687` |
| BR-QRY-173 | `attachment` | `text` | | có file có tên thỏa điều kiện; `!~`: không file nào chứa từ khóa; `!*`: không có file | `app/models/issue_query.rb:696` |
| BR-QRY-174 | `attachment_description` | `text` | | [QUIRK] mọi toán tử đều đòi hỏi **có** file: `!~` = có file có mô tả không chứa từ khóa; `!*` = có file không có mô tả | `app/models/issue_query.rb:711` |
| BR-QRY-175 | `watcher_id` | `list` | cần đăng nhập; người khác `me` chỉ hiện khi có `view_issue_watchers` | điều kiện trên người khác chỉ khớp issue ở dự án có `view_issue_watchers`; điều kiện trên chính mình và group của mình luôn được | `app/models/issue_query.rb:559` |
| BR-QRY-176 | `updated_by` | `list` | như `author_id` | người đó có ít nhất một journal nhìn thấy được; `!` là phủ định | `app/models/issue_query.rb:517` |
| BR-QRY-177 | `last_updated_by` | `list` | như `author_id` | journal nhìn thấy được **mới nhất** là của người đó; `!` khớp cả issue chưa có journal | `app/models/issue_query.rb:527` |
| BR-QRY-178 | `subproject_id` | `list_subprojects` | chỉ khi dự án có dự án con | BR-QRY-071 | `app/models/issue_query.rb:266` |
| BR-QRY-179 | `project.status` | `list` | active, closed; toàn cục hoặc dự án có con | | `app/models/issue_query.rb:872` |
| BR-QRY-180 | `cf_<id>` | theo format | field `is_filter`, nhìn thấy được, dùng trong phạm vi | BR-QRY-190 đến BR-QRY-194 | `app/models/query.rb:1190` |
| BR-QRY-181 | `project.cf_<id>`, `author.cf_<id>`, `assigned_to.cf_<id>`, `fixed_version.cf_<id>` | theo format | field `is_filter` của Project, User (và Group cho người phụ trách), Version | áp lên đối tượng liên kết | `app/models/query.rb:1647`, `app/models/query.rb:1211` |
| BR-QRY-182 | `relates`, `duplicates`, `duplicated`, `blocks`, `blocked`, `precedes`, `follows`, `copied_to`, `copied_from` | `relation` | dự án nhìn thấy được (cho `=p`, `=!p`, `!p`) | xét đúng chiều; riêng `relates` xét cả hai chiều. Không kiểm tra quyền xem issue bên kia [QUIRK] | `app/models/issue_query.rb:811` |
| BR-QRY-183 | `parent_id` | `tree` | | `=`: cha trực tiếp là một trong các id; `~`: là hậu duệ (mọi cấp) của một trong các id; `!*`: không có cha; `*`: có cha | `app/models/issue_query.rb:728` |
| BR-QRY-184 | `child_id` | `tree` | | `=`: là cha trực tiếp của một trong các id; `~`: là tổ tiên của id **đầu tiên** (các id sau bị bỏ); `!*`: không có con; `*`: có con | `app/models/issue_query.rb:761` |
| BR-QRY-185 | `issue_id` | `integer` | | `=` nhận danh sách phân cách bằng dấu phẩy | `app/models/issue_query.rb:797` |
| BR-QRY-186 | `any_searchable` | `search` | | chạy bộ tìm kiếm toàn văn trên issue (tiêu đề, mô tả, ghi chú, custom field `searchable`), không tìm file đính kèm; `~` mọi từ, `*~` một trong các từ, `!~` không có từ nào. Nếu `status_id` có toán tử `o` thì chỉ tìm issue mở | `app/models/issue_query.rb:876` |

**Quy tắc riêng cho custom field**

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-190 | Bản ghi chỉ khớp khi field **áp dụng** cho nó (tracker, dự án) và người xem **thấy** field ở dự án đó. Quy tắc này đúng với cả `!*`, `!~`: issue không có field này không khớp `!*`. | `app/models/query.rb:1221`, `app/models/issue_custom_field.rb:42` |
| BR-QRY-191 | [QUIRK] Toán tử `!` là phủ định của `=` nên ngược lại: issue không áp dụng field, hoặc field bị ẩn với người xem, **vẫn khớp** `!`. | `app/models/query.rb:1204` |
| BR-QRY-192 | So sánh số trên custom field bỏ qua giá trị rỗng; so theo số, không theo chuỗi. | `app/models/query.rb:1290`, `app/models/query.rb:1218` |
| BR-QRY-193 | Field `version` của issue thêm hai filter: `cf_<id>.due_date` và `cf_<id>.status`. | `app/models/query.rb:1625` |
| BR-QRY-194 | Filter bắc cầu `cf_<X>.cf_<Y>`: X là field kiểu `user` hoặc `version`, Y là custom field `is_filter` của User hoặc Version; lọc theo giá trị Y của đối tượng mà X trỏ tới. Quyền thấy X xét theo dự án của issue, quyền thấy Y xét theo dự án của version. | `app/models/query.rb:1595`, `app/models/query.rb:1230` |

### 4.13 Cột của `IssueQuery`

`S` sắp xếp, `G` nhóm, `T` tổng. Hướng là hướng mặc định khi bấm lần đầu. Nguồn: `app/models/issue_query.rb:25`.

| Cột | S | G | T | Hướng | Sắp theo / ghi chú |
|---|---|---|---|---|---|
| `id` | x | | | giảm | cố định ở đầu |
| `project` | x | x | | tăng | tên dự án |
| `tracker` | x | x | | tăng | `position` |
| `parent` | x | | | giảm | `root_id`, rồi `lft` tăng: giữ cây cha con liền nhau |
| `parent.subject` | | | | | rỗng nếu không thấy issue cha |
| `status` | x | x | | tăng | `position` |
| `priority` | x | x | | giảm | `position` |
| `subject` | x | | | tăng | |
| `author`, `assigned_to` | x | x | | tăng | tên theo `setting.user_format` |
| `watcher_users` | | | | | rỗng nếu thiếu `view_issue_watchers` ở dự án của issue |
| `updated_on`, `created_on`, `closed_on` | x | x (theo ngày) | | giảm | |
| `category` | x | x | | tăng | tên |
| `fixed_version` | x | x | | tăng | version không có hạn xếp sau, rồi hạn, tên, id |
| `start_date`, `due_date` | x | x | | tăng | |
| `estimated_hours` | x | | x | tăng | |
| `estimated_remaining_hours` | x | | x | tăng | `estimated_hours × (100 − done_ratio) / 100` |
| `total_estimated_hours` | x | | | giảm | tổng trên issue và hậu duệ nhìn thấy được |
| `spent_hours` | x | | x | giảm | cần `view_time_entries`; chỉ time entry nhìn thấy được |
| `total_spent_hours` | x | | | giảm | như trên, gồm hậu duệ |
| `done_ratio` | x | x | | tăng | |
| `last_updated_by` | x | | | tăng | người của journal nhìn thấy được mới nhất |
| `relations` | | | | | chỉ quan hệ tới issue nhìn thấy được |
| `attachments` | | | | | tên file |
| `is_private` | x | x | | tăng | cần `set_issues_private` hoặc `set_own_issues_private` |
| `description`, `last_notes` | | | | | cột block |
| `cf_<id>` | theo format | theo format | theo format | tăng | xem `05-custom-fields.md` mục 4.6 |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-200 | Tắt trường `estimated_hours` ở mọi tracker thì ẩn thêm `total_estimated_hours` và `estimated_remaining_hours`. | `app/models/issue_query.rb:348` |
| BR-QRY-201 | Danh sách issue luôn có `id` giảm làm khóa cuối, trừ khi đã sắp theo `id`. | `app/models/issue_query.rb:410` |
| BR-QRY-202 | Tổng giờ làm tròn 2 chữ số lẻ. `spent_hours` chỉ cộng time entry nhìn thấy được. | `app/models/issue_query.rb:387-402` |
| BR-QRY-203 | Bảng issue thụt lề issue con khi issue cha nằm ngay phía trên trong cùng trang. | `app/helpers/issues_helper.rb:27` |
| BR-QRY-204 | [QUIRK] Tùy chọn Gantt `draw_selected_columns`, khi không có tham số, lấy nhầm giá trị của `draw_progress_line`. | `app/models/issue_query.rb:148` |

### 4.14 `TimeEntryQuery`

Nguồn: `app/models/time_entry_query.rb:48` (filter), `app/models/time_entry_query.rb:24` (cột).

| Mã | Filter | Kiểu | Quy tắc riêng | Nguồn |
|---|---|---|---|---|
| BR-QRY-210 | `spent_on` | `date_past` | | `app/models/time_entry_query.rb:49` |
| BR-QRY-211 | `project_id` (toàn cục), `subproject_id` (dự án có con), `project.status` | `list`, `list_subprojects`, `list` | như issue | `app/models/time_entry_query.rb:50` |
| BR-QRY-212 | `issue_id` | `tree` | `=` **một** id; `~` issue đó và mọi hậu duệ; `!*` không gắn issue; `*` có gắn issue | `app/models/time_entry_query.rb:197` |
| BR-QRY-213 | `issue.tracker_id`, `issue.status_id` | `list` | `!` khớp cả time entry không gắn issue | `app/models/time_entry_query.rb:271` |
| BR-QRY-214 | `issue.parent_id` | `tree` | `=` con trực tiếp; `~` hậu duệ, không gồm chính nó; `!*` issue không có cha hoặc không gắn issue | `app/models/time_entry_query.rb:233` |
| BR-QRY-215 | `issue.fixed_version_id` | `list` | [QUIRK] `!` loại time entry không gắn issue khi version có issue, nhưng giữ khi version không có issue nào | `app/models/time_entry_query.rb:215` |
| BR-QRY-216 | `issue.category_id` (trong dự án) | `list_optional` | | `app/models/time_entry_query.rb:279` |
| BR-QRY-217 | `issue.subject`, `comments` | `text` | | `app/models/time_entry_query.rb:283` |
| BR-QRY-218 | `user_id`, `author_id` | `list_optional` | `me`, thành viên, Anonymous | `app/models/time_entry_query.rb:91` |
| BR-QRY-219 | `user.group`, `user.role` | `list_optional` | như `member_of_group`, `assigned_to_role` của issue, xét `user_id` và dự án của time entry | `app/models/time_entry_query.rb:291`, `app/models/time_entry_query.rb:310` |
| BR-QRY-220 | `activity_id` | `list` | khớp activity đó và mọi bản riêng theo dự án kế thừa từ nó | `app/models/time_entry_query.rb:261` |
| BR-QRY-221 | `hours` | `hour` | nhận các dạng giờ như BR-QRY-169 | `app/models/time_entry_query.rb:257` |
| BR-QRY-222 | `cf_<id>`, `project.cf_<id>`, `issue.cf_<id>`, `user.cf_<id>` | theo format | | `app/models/time_entry_query.rb:126-129` |

| Cột | S | G | T | Hướng |
|---|---|---|---|---|
| `project` | x | x | | tăng |
| `spent_on` (rồi `created_on`) | x | x | | giảm |
| `created_on`, `updated_on` | x | x (theo ngày) | | giảm |
| `tweek` (năm, tuần) | x | | | tăng |
| `author` | x | | | tăng |
| `user`, `activity`, `issue` | x | x | | tăng |
| `issue.tracker`, `issue.status`, `issue.category`, `issue.fixed_version` | x | | | tăng |
| `issue.parent` | x | | | giảm |
| `comments` | | | | |
| `hours` | x | | x | tăng |
| `cf_<id>` | theo format | theo format | theo format | tăng |
| `issue.cf_<id>` | | | không | |
| `project.cf_<id>` | | | theo format | |

Cột mặc định và tổng mặc định: `setting.time_entry_list_defaults` (gốc: `spent_on, user, activity, issue, comments, hours`; tổng `hours`).

### 4.15 `ProjectQuery` và `ProjectAdminQuery`

| Mã | Filter | Kiểu | Quy tắc riêng | Nguồn |
|---|---|---|---|---|
| BR-QRY-230 | `status` | `list_optional` | active `1`, closed `5`; bản admin thêm archived `9` và scheduled for deletion `10` | `app/models/project_query.rb:67`, `app/models/project_admin_query.rb:52` |
| BR-QRY-231 | `id` | `list` | nhận `mine`, `bookmarks` | `app/models/project_query.rb:71` |
| BR-QRY-232 | `name`, `description` | `text` | | `app/models/project_query.rb:75` |
| BR-QRY-233 | `parent_id` | `list_subprojects` | cha **trực tiếp**; nhận `mine`, `bookmarks` | `app/models/project_query.rb:77` |
| BR-QRY-234 | `is_public` | `list` | `1`, `0` | `app/models/project_query.rb:81` |
| BR-QRY-235 | `created_on`, `updated_on` | `date_past` | | `app/models/project_query.rb:86` |
| BR-QRY-236 | `cf_<id>` | theo format | | `app/models/project_query.rb:88` |

| Cột | S | G | Ghi chú |
|---|---|---|---|
| `name`, `status`, `short_description`, `homepage`, `identifier` | x | | `short_description` sắp theo mô tả đầy đủ |
| `parent_id` | x | | luôn theo thứ tự cây tăng |
| `is_public` | x | x | |
| `created_on`, `updated_on` | x | | mặc định giảm |
| `last_activity_date` | | | |
| `cf_<id>` | theo format | theo format | |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-237 | Kiểu hiển thị `board` (cây thẻ, không phân trang) hoặc `list` (bảng có phân trang). Mặc định theo `setting.project_list_display_type`. Giá trị lạ thành `board`. Bản admin chỉ có `list`. | `app/models/project_query.rb:100`, `app/models/query.rb:1122`, `app/controllers/projects_controller.rb:60` |

### 4.16 `UserQuery`

| Mã | Filter | Kiểu | Quy tắc riêng | Nguồn |
|---|---|---|---|---|
| BR-QRY-240 | `status` | `list_optional` | active, registered, locked | `app/models/user_query.rb:52` |
| BR-QRY-241 | `auth_source_id` | `list_optional` | `!*` là xác thực nội bộ | `app/models/user_query.rb:54` |
| BR-QRY-242 | `is_member_of_group` | `list_optional` | `*` thuộc bất kỳ group nào, `!*` không thuộc group nào | `app/models/user_query.rb:153` |
| BR-QRY-243 | `twofa_scheme` | `list_optional` | chỉ khi `setting.twofa` không tắt | `app/models/user_query.rb:59` |
| BR-QRY-244 | `name` | `text` | tìm trong login, tên, họ và **mọi** email. Phủ định: không trường nào chứa. `*` khớp tất cả, `!*` không khớp gì | `app/models/user_query.rb:191` |
| BR-QRY-245 | `login`, `firstname`, `lastname` | `string` | | `app/models/user_query.rb:65` |
| BR-QRY-246 | `mail` | `string` | khớp khi có một email thỏa điều kiện. [QUIRK] `!` và `!~` nghĩa là "có một email **không** khớp", không phải "không email nào khớp" | `app/models/user_query.rb:163` |
| BR-QRY-247 | `created_on`, `last_login_on` | `date_past` | | `app/models/user_query.rb:69` |
| BR-QRY-248 | `admin` | `list` | | `app/models/user_query.rb:140` |
| BR-QRY-249 | `cf_<id>` | theo format | | `app/models/user_query.rb:74` |

Cột, tất cả sắp xếp được, không nhóm, không tổng: `login`, `firstname`, `lastname`, `mail`, `admin`, `created_on`, `updated_on`, `last_login_on`, `passwd_changed_on`, `status`, `auth_source.name`, `twofa_scheme` (khi bật 2FA). Custom field theo format. Mặc định: `login, firstname, lastname, mail, admin, created_on, last_login_on`; đổi chỗ họ và tên khi `setting.user_format` đặt họ trước.

## 5. Thuật toán: Query

### 5.1 Chọn query để chạy

```text
function resolveQuery(type, project, params, session, useSession):
  # chỉ danh sách issue và danh sách dự án có bước mặc định
  if type has default and not params.queryId and not isApi and not params.setFilter:
    if params.withoutDefault: params.setFilter = 1
    else if not (useSession and session holds existing saved query for same project):
      d = defaultQuery(type, project, currentUser)             # BR-QRY-025, BR-QRY-026
      if d: params.queryId = d.id

  if params.queryId:
    q = find query of type where id == queryId and (projectId is null or projectId == project.id)
    if q is null: return 404
    if not q.visibleTo(currentUser): return 403 / đăng nhập
    q.project = project
    if useSession: session[type] = {id: q.id, projectId: q.project.id}
  else if isApi or params.setFilter or not useSession or session[type] is null
          or session[type].projectId != project.id:
    q = new query(type, name "_", project)                      # có filter khởi tạo của loại
    q.applyParams(params)                                       # 4.4
    if useSession: session[type] = snapshot(q)
  else:
    q = load(session[type].id) or newFrom(session[type])
    q.project = project
  if params.sort: q.sortCriteria = params.sort; if useSession: session[type].sort = q.sortCriteria
  return q
```

Danh sách dự án không dùng session và bỏ điều kiện session ở bước mặc định (`app/controllers/projects_controller.rb:345`).

### 5.2 Kiểm tra filter

```text
for (field, {op, values}) in query.filters:
  type = typeOf(field)
  switch type:
    integer: mọi giá trị khác rỗng khớp ^[+-]?\d+(,[+-]?\d+)*$
    float:   khớp ^[+-]?\d+(\.\d*)?$
    hour:    op "><": cả hai giá trị có mặt và đọc được thành giờ
             op "=", ">=", "<=": giá trị khác rỗng đọc được thành giờ
    date, date_past:
             op "=", ">=", "<=", "><": YYYY-MM-DD, có thể kèm T<giờ>[:phút[:giây]][Z|offset], và là ngày có thật
             op tương đối có N: ^\d+$
    khác:    không kiểm tra
  nếu sai -> lỗi "<nhãn> is invalid"
  if values[0] is blank and op not in
     [o, c, !*, *, nd, t, ld, nw, w, lw, l2w, nm, m, lm, y, *o, !o]:
     lỗi "<nhãn> cannot be blank"
```

Nguồn: `app/models/query.rb:496`.

### 5.3 Dựng điều kiện

```text
function buildCondition(query):
  clauses = []
  if query.isValid:
    for (field, {op, values}) in query.filters where field != "subproject_id":
      if values is empty: continue
      values = replaceKeywords(field, values)     # me, mine, bookmarks
      if field like cf_X.cf_Y:      clauses.add(chainedCustomField)
      else if field ends with cf_X: clauses.add(customField)        # bỏ qua nếu field không còn
      else if field like cf_X.attr: clauses.add(customFieldVersionAttribute)
      else if field có quy tắc riêng: clauses.add(rule(field, op, values))
      else: clauses.add(genericOperator(field, op, values))
  if groupBy is a custom field: clauses.add(customFieldVisible(groupBy))
  clauses.add(projectScope(query))                # 4.7
  return AND(clauses)

results = visibleRecords(currentUser) where buildCondition(query)
          order by [groupColumn], sortCriteria (tối đa 3), tieBreaker
```

### 5.4 Phạm vi tuần

```text
first = locale.generalFirstDayOfWeek          # 1 = thứ Hai ... 7 = Chủ nhật
dow   = isoWeekday(today)                     # 1..7
back  = dow >= first ? dow - first : dow + 7 - first
w   = [today - back,      today - back + 6]
lw  = [today - back - 7,  today - back - 1]
l2w = [today - back - 14, today - back - 1]
nw  = [today - back + 7,  today - back + 13]
```

## 6. Business rule: Import

### 6.1 Khung chung

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-300 | Bốn loại import và quyền: issue cần `import_issues` **và** `add_issues` ở đâu đó; time entry cần `import_time_entries` **và** `log_time`; user và ngày nghỉ chỉ admin. Loại không tồn tại: 404; thiếu quyền: 403. | `app/models/issue_import.rb:52`, `app/models/time_entry_import.rb:34`, `app/models/user_import.rb:42`, `app/models/non_working_date_import.rb:34`, `app/controllers/imports_controller.rb:151` |
| BR-QRY-301 | Mỗi import chỉ người tạo truy cập được, kể cả admin khác cũng nhận 404. Import đã xong thì mọi bước chuyển về trang kết quả. | `app/controllers/imports_controller.rb:118` |
| BR-QRY-302 | File rỗng hoặc thiếu: lỗi "File cannot be blank". File lưu tạm với tên hex ngẫu nhiên 32 ký tự, tên gốc không được giữ. | `app/models/import.rb:59`, `app/models/import.rb:312` |
| BR-QRY-303 | Tự đoán từ 4096 byte đầu (cắt tại dấu xuống dòng cuối): dấu phân cách là `,` hoặc `;` cái nào nhiều hơn; dấu bao là `"` hoặc `'` cái nào nhiều hơn; xuống dòng `\r\n` nếu có. | `app/models/import.rb:66-86`, `app/models/import.rb:257` |
| BR-QRY-304 | Mã hóa: thử lần lượt `setting.repositories_encodings` (rỗng thì UTF-8), lấy mã hóa đầu tiên hợp lệ và được hỗ trợ; không có thì theo ngôn ngữ người dùng. | `app/models/import.rb:78`, `lib/redmine/codeset_util.rb:89` |
| BR-QRY-305 | Định dạng ngày, chọn một trong 6: `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY`, `YYYY/MM/DD`, `DD.MM.YYYY`, `DD-MM-YYYY`. Mặc định theo ngôn ngữ nếu nằm trong danh sách, không thì cái đầu. | `app/models/import.rb:32`, `app/models/import.rb:88` |
| BR-QRY-306 | Dòng đầu luôn là tiêu đề. `total_items` = số dòng còn lại. Dòng trống vẫn được tính là một dòng và sẽ lỗi do thiếu trường bắt buộc. | `app/models/import.rb:138` |
| BR-QRY-307 | Bước settings báo lỗi: file không có dữ liệu, CSV sai cấu trúc, sai mã hóa, không đọc được file. Người dùng ở lại bước này. | `app/controllers/imports_controller.rb:51` |
| BR-QRY-308 | Tự ánh xạ khi mở bước mapping: cột có tiêu đề trùng tên kỹ thuật của trường hoặc nhãn đã dịch, không phân biệt hoa thường; custom field theo `cf_<id>` hoặc tên. Ánh xạ đã có không bị đổi. | `app/controllers/imports_controller.rb:173` |
| BR-QRY-309 | Giá trị ánh xạ: chỉ số cột từ 0, hoặc `value:<id>` để dùng giá trị cố định cho mọi dòng (chỉ tracker, activity, user). | `app/models/import.rb:287`, `app/models/issue_import.rb:79` |
| BR-QRY-310 | [QUIRK] `value:<id>` không hợp lệ bị hiểu là cột 0: hệ thống đọc cột đầu tiên như tên tracker/activity/user. Bản viết lại nên báo lỗi. | `app/models/import.rb:289` |
| BR-QRY-311 | Ô rỗng coi như không có giá trị. Ngày không đọc được theo định dạng đã chọn thì giữ nguyên chuỗi để bước kiểm tra báo lỗi. | `app/models/import.rb:289`, `app/models/import.rb:297` |
| BR-QRY-312 | Giá trị đúng/sai: đúng khi bằng chữ "yes" theo ngôn ngữ của **người import** hoặc `1`; còn lại là sai. | `app/models/import.rb:328` |
| BR-QRY-313 | Mỗi dòng lưu độc lập, không có giao dịch chung. Dòng lỗi ghi thông báo và tiếp tục. | `app/models/import.rb:217-226` |
| BR-QRY-314 | Mỗi yêu cầu xử lý tối đa 5 dòng hoặc 10 giây; trình duyệt tự gọi tiếp đến khi xong. Lần sau chạy tiếp từ sau dòng lớn nhất đã xử lý. | `app/controllers/imports_controller.rb:89`, `app/models/import.rb:203` |
| BR-QRY-315 | Hết file (hoặc một lượt không xử lý dòng nào): đánh dấu `finished` và xóa file. | `app/models/import.rb:234` |
| BR-QRY-316 | Import theo đúng quyền của người dùng: mọi trường gán qua safe attributes của người import. | `app/models/issue_import.rb:136`, `app/models/issue_import.rb:232` |
| BR-QRY-317 | [QUIRK] Import bỏ dở không bao giờ được dọn: bản ghi và file tạm còn mãi. Bản viết lại nên có tác vụ dọn. | `app/models/import.rb:317` |
| BR-QRY-318 | Thông báo email mặc định **tắt**; bật bằng `notifications`. | `app/models/import.rb:97` |
| BR-QRY-319 | Tên cột bắt buộc hiển thị trên form: issue `tracker`, `subject`; time entry `activity`, `user`, `spent_on`, `hours`; user `login`, `firstname`, `lastname`; ngày nghỉ `date`. Đây là gợi ý, không chặn: thiếu ánh xạ thì từng dòng sẽ lỗi. | `app/views/imports/_issues_fields_mapping.html.erb:9` |

### 6.2 Import issue

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-330 | Danh sách dự án đích: dự án có `import_issues`. Tracker đích: tracker người đó được tạo issue trong dự án. | `app/models/issue_import.rb:64`, `app/models/issue_import.rb:75` |
| BR-QRY-331 | [QUIRK] Khi tạo issue chỉ kiểm tra `add_issues` ở dự án đích: gửi thẳng `project_id` của dự án có `add_issues` nhưng không có `import_issues` vẫn import được. Bản viết lại nên kiểm tra lại quyền. | `app/models/issue_import.rb:126` |
| BR-QRY-332 | Tracker: giá trị cố định hoặc tìm theo tên. Không khớp hoặc không được phép: tracker để trống, dòng lỗi "Tracker cannot be blank". | `app/models/issue_import.rb:118`, `app/models/issue_import.rb:234` |
| BR-QRY-333 | `status` tìm theo tên; `priority` theo tên trong các priority active. Không tìm thấy thì **bỏ qua im lặng** và dùng mặc định. Tên so không phân biệt hoa thường, bỏ khoảng trắng hai đầu. | `app/models/issue_import.rb:131`, `app/models/issue_import.rb:139` |
| BR-QRY-334 | `category`: tìm theo tên trong dự án. Không có thì tạo mới nếu chọn `create_categories` và có `manage_categories`; ngược lại bỏ qua. | `app/models/issue_import.rb:144`, `app/models/issue_import.rb:87` |
| BR-QRY-335 | `fixed_version`: tìm theo tên trong version của dự án, rồi version được chia sẻ tới. Không có thì tạo nếu chọn `create_versions` và có `manage_versions`; ngược lại bỏ qua. | `app/models/issue_import.rb:160`, `app/models/issue_import.rb:93` |
| BR-QRY-336 | `assigned_to`: tìm trong những người gán được theo login, email, "tên họ", tên hiển thị. Không thấy thì bỏ qua. | `app/models/issue_import.rb:155`, `app/models/principal.rb:187` |
| BR-QRY-337 | Tác giả luôn là người import. | `app/models/issue_import.rb:115` |
| BR-QRY-338 | `parent_issue_id`: `#123` = issue đã có; có ánh xạ `unique_id` thì giá trị là unique id của dòng khác; nếu không, số nguyên là **số thứ tự dòng**; dạng khác báo lỗi "Parent task is invalid". | `app/models/issue_import.rb:177` |
| BR-QRY-339 | Cha nằm ở dòng sau: ghi hẹn (callback) và gán khi dòng đó xong. Cha là dòng trước đã lỗi, là chính nó, hoặc unique id không bao giờ xuất hiện: issue được tạo **không có cha, không báo lỗi**. | `app/models/issue_import.rb:187-198` |
| BR-QRY-340 | Quan hệ: mỗi loại một cột, nhiều giá trị cách nhau bằng dấu phẩy. Cú pháp mỗi giá trị: `#id`, số dòng, hoặc unique id, kèm tùy chọn `Nd` hoặc `-Nd` (độ trễ, chỉ `precedes` và `follows`). Ví dụ `#12 3d, 4`. | `app/models/issue_import.rb:301` |
| BR-QRY-341 | Quan hệ sai cú pháp, có độ trễ ở loại không hỗ trợ, trỏ tới issue không thấy được, hoặc vi phạm quy tắc quan hệ đều bị **bỏ qua im lặng**; issue vẫn được tạo. Quy tắc quan hệ: xem `04-issues.md`. | `app/models/issue_import.rb:245-296` |
| BR-QRY-342 | [QUIRK] Hẹn chạy sau có thể làm hỏng lượt chạy: dòng cha được hẹn mà lưu lỗi, hoặc quan hệ hẹn không hợp lệ (vòng lặp) gây lỗi 500 **sau khi** dòng đã được ghi nhận. Chạy lại thì đi tiếp dòng kế, việc hẹn đó mất. Bản viết lại nên bỏ qua và ghi thông báo. | `app/models/issue_import.rb:359`, `app/models/issue_import.rb:371` |
| BR-QRY-343 | Custom field: giá trị đi qua phép tìm theo từ khóa (BR-CF-085); ngày theo định dạng đã chọn. | `app/models/issue_import.rb:218` |

### 6.3 Import time entry, user, ngày nghỉ

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-350 | Time entry, dự án đích: dự án có `log_time`. Có `issue_id` thì dự án lấy theo issue, và dự án đó cũng phải có `log_time`; không thì lỗi về dự án và issue. | `app/models/time_entry_import.rb:47`, `app/models/time_entry_import.rb:117` |
| BR-QRY-351 | `user`: chỉ người có `log_time_for_other_users` mới dùng cột này; người khác luôn ghi cho chính mình. Tìm trong thành viên active có `log_time`, cộng chính người import. Không thấy: dòng lỗi thiếu user. | `app/models/time_entry_import.rb:96`, `app/models/time_entry_import.rb:55` |
| BR-QRY-352 | `activity`: giá trị cố định hoặc theo tên trong activity của dự án. Không thấy: lỗi thiếu activity (trừ khi có mặc định, xem `07-time-tracking.md`). | `app/models/time_entry_import.rb:89` |
| BR-QRY-353 | User: `language` không hợp lệ hoặc rỗng thì lấy `setting.default_language`; `admin` và `must_change_passwd` theo BR-QRY-312; `auth_source` tìm theo tên chính xác, không thấy thì bỏ qua. | `app/models/user_import.rb:57` |
| BR-QRY-354 | `status` là một trong `active`, `registered`, `locked` (khóa tiếng Anh); giá trị khác bị bỏ qua. | `app/models/user_import.rb:96` |
| BR-QRY-355 | Bật thông báo: gửi email thông tin tài khoản, gồm mật khẩu, cho từng user tạo thành công. | `app/models/user_import.rb:119` |
| BR-QRY-356 | Ngày nghỉ: hai trường `date`, `name`; ngày trùng hoặc sai lỗi từng dòng. Quy tắc ngày nghỉ: xem `13-settings-system.md`. | `app/models/non_working_date_import.rb:49` |

### 6.4 Thuật toán chạy một lô

```text
function runImport(import, maxItems = 5, maxSeconds = 10):
  resumeAfter = max(import.items.position) or 0
  processed = 0; interrupted = false
  for (row, position) in dataRows(import.file):
    if processed >= maxItems or elapsed >= maxSeconds: interrupted = true; break
    if position <= resumeAfter: continue
    item = new ImportItem(position, uniqueId = value(row, mapping.uniqueId))
    object = buildObject(row, item)
    if save(object): item.objId = object.id
    else item.message = join(errors, "\n")
    save(item); processed++
    if object.saved: extendObject(row, item, object)       # quan hệ, email
    runCallbacks(key = uniqueId hoặc position, object)      # gán cha, quan hệ đã hẹn
  if processed == 0 or not interrupted:
    import.finished = true; delete import.file
```

## 7. Business rule: Export

### 7.1 Quyền

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-400 | Xuất CSV/PDF danh sách issue cần `export_issues`; CSV time entry (danh sách và báo cáo) cần `export_time_entries`. Admin luôn được. | `app/controllers/issues_controller.rb:51`, `app/controllers/timelog_controller.rb:46`, `app/controllers/timelog_controller.rb:82` |
| BR-QRY-401 | Trong dự án: phải có quyền ở dự án đó. Toàn cục: có quyền ở ít nhất một dự án. Sau đó, nếu kết quả query chứa **bất kỳ** bản ghi nào thuộc dự án không có quyền xuất thì từ chối toàn bộ (không lọc bớt). Dự án không có con thì không cần bước này. | `app/controllers/application_controller.rb:586` |
| BR-QRY-402 | Thiếu quyền: 403, người ẩn danh chuyển tới đăng nhập. Nút xuất cũng bị ẩn. | `app/controllers/issues_controller.rb:52` |
| BR-QRY-403 | PDF của một issue cần `export_issues` ở dự án. Gantt PDF/PNG cần `export_issues` như BR-QRY-401. | `app/controllers/issues_controller.rb:103`, `app/controllers/gantts_controller.rb:40` |
| BR-QRY-404 | Atom không cần quyền xuất, chỉ cần quyền xem. CSV dự án: mọi người xem được danh sách. CSV user: admin. | `app/controllers/issues_controller.rb:76`, `app/controllers/projects_controller.rb:77`, `app/controllers/users_controller.rb:24` |

### 7.2 Giới hạn và tên file

| Xuất | Giới hạn | Tên file |
|---|---|---|
| Issue CSV, PDF | `setting.issues_export_limit` (500) | tên query hoặc `issues` |
| Time entry CSV | không giới hạn | tên query hoặc `timelog` |
| Báo cáo thời gian CSV | không giới hạn | `timelog.csv` |
| User CSV | không giới hạn | tên query hoặc `users` |
| Dự án CSV | không giới hạn | `projects.csv` |
| Ngày nghỉ CSV | không giới hạn | `non_working_dates.csv` |
| Atom | `setting.feeds_limit` (15) | |

Tên file từ tên query: chuẩn hóa như tiêu đề wiki rồi chuyển chữ thường; query chưa lưu (`_`) dùng tên mặc định (`app/helpers/queries_helper.rb:347`).

### 7.3 Nội dung CSV

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-410 | Dòng đầu là nhãn cột theo ngôn ngữ người dùng. Cột đúng bằng cột của query, gồm cả cột block. Form xuất cho chọn "cột đã chọn" hoặc "mọi cột" (`c[]=all_inline`), và từng cột block. | `app/helpers/queries_helper.rb:334`, `app/views/issues/index.html.erb:49` |
| BR-QRY-411 | Tham số `field_separator` và `encoding`; không có hoặc không hợp lệ thì theo ngôn ngữ (`general_csv_separator`, `general_csv_encoding`). | `lib/redmine/export/csv.rb:33` |
| BR-QRY-412 | UTF-8 có BOM ở đầu. Ký tự không có trong mã hóa đích thành `?`. | `lib/redmine/export/csv.rb:38`, `lib/redmine/codeset_util.rb:75` |
| BR-QRY-413 | Số thực: 2 chữ số lẻ, dấu thập phân theo ngôn ngữ. | `lib/redmine/export/csv.rb:53`, `app/helpers/queries_helper.rb:317` |
| BR-QRY-414 | Giá trị nhiều phần tử nối bằng ", "; file đính kèm và watcher nối bằng xuống dòng; issue trong time entry dạng "`Tracker #id: tiêu đề`", chỉ "`#id`" nếu không thấy được; cột issue khác (ví dụ `parent`) chỉ in id. | `app/helpers/queries_helper.rb:299` |
| BR-QRY-415 | Văn bản dài (mô tả, ghi chú) xuất nguyên dạng markup gốc. Nhóm và tổng không có trong CSV. | `app/helpers/queries_helper.rb:334` |
| BR-QRY-416 | [QUIRK] Không có bảo vệ CSV injection: ô bắt đầu bằng `=`, `+`, `-`, `@` được xuất nguyên. | `lib/redmine/export/csv.rb:48` |

### 7.4 PDF, Atom, ZIP, văn bản

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-QRY-420 | PDF danh sách issue: khổ ngang, tiêu đề là dự án và tên query, dòng tổng, bảng cột inline; mỗi nhóm có dòng tên nhóm, số lượng và tổng; cột block nằm dưới từng issue. Số issue bằng đúng giới hạn xuất thì thêm dòng `...` cuối. | `lib/redmine/export/pdf/issues_pdf_helper.rb:254`, `lib/redmine/export/pdf/issues_pdf_helper.rb:366` |
| BR-QRY-421 | PDF một issue: tổ tiên nhìn thấy được, tiêu đề, tác giả, thuộc tính (bỏ trường bị tắt), custom field nhìn thấy được, mô tả, field hết chiều ngang, issue con, quan hệ với issue nhìn thấy được, changeset (cần `view_changesets`), lịch sử (ghi chú riêng tư có đánh dấu), file đính kèm. | `lib/redmine/export/pdf/issues_pdf_helper.rb:27` |
| BR-QRY-422 | Atom: sắp theo thời điểm sự kiện giảm dần, mỗi mục có tiêu đề (tối đa 300 ký tự, thêm tên dự án khi khác dự án hiện tại), link, thời điểm, tác giả, nội dung HTML. Email tác giả chỉ có khi người đó không ẩn email. | `app/controllers/application_controller.rb:677`, `app/views/common/feed.atom.builder:1` |
| BR-QRY-423 | Atom lấy N bản ghi đầu theo **thứ tự của query** rồi mới sắp theo thời điểm; riêng time entry và dự án lấy theo `created_on` giảm. | `app/controllers/issues_controller.rb:77`, `app/controllers/timelog_controller.rb:69` |
| BR-QRY-424 | Atom chi tiết thay đổi (`/issues/changes.atom`): 25 journal mới nhất của các issue khớp query. | `app/controllers/journals_controller.rb:36-41` |
| BR-QRY-425 | ZIP dùng cho tải mọi file đính kèm của một đối tượng (`<loại>-<id>-attachments.zip`, tổng không quá `setting.bulk_download_max_size`) và xuất wiki (`<dự án>-wiki.zip`). Tên trùng thêm hậu tố `(1)`, `(2)` trước đuôi. | `app/controllers/attachments_controller.rb:152`, `app/controllers/wiki_controller.rb:323`, `lib/redmine/export/zip_archive.rb:37` |
| BR-QRY-426 | Version xuất dạng văn bản Markdown: `# tên`, hạn, mô tả, danh sách `* Tracker #id: tiêu đề` của issue nhìn thấy được. | `lib/redmine/export/text/versions_text_helper.rb:24` |
| BR-QRY-427 | Xuất wiki (HTML, PDF, ZIP) cần `export_wiki_pages`: xem `09-content-collaboration.md`. | `app/controllers/wiki_controller.rb:311` |

## 8. Luồng xử lý

### 8.1 Chọn query

```mermaid
flowchart TD
  A["Mở danh sách issue"] --> B{"Có query_id?"}
  B -- "Có" --> Q{"Query toàn cục hoặc thuộc dự án này?"}
  Q -- "Không" --> Q1["404"]
  Q -- "Có" --> V{"Người dùng xem được?"}
  V -- "Không" --> V1["403 hoặc đăng nhập"]
  V -- "Có" --> R["Dùng query đã lưu, ghi id vào session"]
  B -- "Không" --> C{"API, set_filter hoặc without_default?"}
  C -- "Có" --> P["Dựng query từ tham số, ghi vào session"]
  C -- "Không" --> D{"Session giữ query đã lưu, còn tồn tại, cùng dự án?"}
  D -- "Có" --> S["Dùng lại query đó"]
  D -- "Không" --> E{"Có query mặc định?"}
  E -- "Có" --> R
  E -- "Không" --> F{"Session có bộ lọc cùng dự án?"}
  F -- "Có" --> S2["Dựng lại từ session"]
  F -- "Không" --> P
  R --> Z["Áp tham số sort nếu có"]
  P --> Z
  S --> Z
  S2 --> Z
  Z --> K{"Query hợp lệ?"}
  K -- "Không" --> K1["Hiện lỗi, không chạy"]
  K -- "Có" --> K2["Chạy và hiển thị"]
```

### 8.2 Query mặc định của issue

```mermaid
flowchart TD
  A["Cần query mặc định"] --> B{"Đã đăng nhập và preference có query?"}
  B -- "Có" --> C{"Còn tồn tại và xem được?"}
  C -- "Có" --> R["Dùng query này"]
  C -- "Không" --> D
  B -- "Không" --> D{"Dự án có query mặc định công khai?"}
  D -- "Có" --> R
  D -- "Không" --> E{"setting.default_issue_query tồn tại và công khai?"}
  E -- "Có" --> R
  E -- "Không" --> N["Không có: dùng filter status đang mở"]
```

### 8.3 Đánh giá một filter

```mermaid
flowchart TD
  A["Filter (field, operator, values)"] --> V{"Giá trị hợp lệ theo kiểu?"}
  V -- "Không" --> V1["Query lỗi, bỏ mọi filter"]
  V -- "Có" --> S{"field là subproject_id?"}
  S -- "Có" --> S1["Xử lý ở phạm vi dự án"]
  S -- "Không" --> M["Thay me, mine, bookmarks"]
  M --> T{"Loại field"}
  T -- "cf_X.cf_Y" --> C1["Lọc qua đối tượng mà X trỏ tới"]
  T -- "cf_X" --> C2{"Field còn dùng được?"}
  C2 -- "Không" --> C3["Bỏ qua filter"]
  C2 -- "Có" --> C4["So giá trị, kèm điều kiện field áp dụng và nhìn thấy"]
  T -- "Có quy tắc riêng" --> C5["Quy tắc riêng ở mục 4.12"]
  T -- "Cột thường" --> O{"Toán tử tồn tại?"}
  O -- "Không" --> O1["404"]
  O -- "Có" --> C6["Toán tử chung ở mục 4.10"]
  C1 --> X["Nối AND với filter khác và quyền xem"]
  C4 --> X
  C5 --> X
  C6 --> X
  S1 --> X
```

### 8.4 Lưu query

```mermaid
flowchart TD
  A["Gửi form lưu query"] --> P{"Có save_queries hoặc manage_public_queries?"}
  P -- "Không" --> P1["403 hoặc đăng nhập"]
  P -- "Có" --> B{"Chọn 'cho mọi dự án'?"}
  B -- "Có" --> B1["project_id = null"]
  B -- "Không" --> B2["project_id = dự án hiện tại"]
  B1 --> C{"Admin, hoặc có manage_public_queries ở dự án của query?"}
  B2 --> C
  C -- "Không" --> C1["Ép visibility = riêng tư"]
  C -- "Có" --> C2["Nhận visibility và role đã chọn"]
  C1 --> D{"Hợp lệ?"}
  C2 --> D
  D -- "Không" --> E["Hiện lại form kèm lỗi"]
  D -- "Có" --> F["Lưu, chuyển tới danh sách với query_id"]
```

### 8.5 Trình tự import

```mermaid
sequenceDiagram
  actor U as Người dùng
  participant B as Trình duyệt
  participant S as Máy chủ
  U->>S: Tải file CSV
  alt Không có quyền
    S-->>U: 403
  else File rỗng
    S-->>U: File cannot be blank
  else Hợp lệ
    S->>S: Đoán phân cách, mã hóa, định dạng ngày
    S-->>U: Bước settings
  end
  U->>S: Lưu settings
  alt Lỗi đọc file hoặc 0 dòng
    S-->>U: Lỗi, ở lại bước settings
  else Đọc được
    S-->>U: Bước mapping, đã tự ánh xạ
  end
  U->>S: Lưu mapping
  S-->>B: Trang tiến độ
  loop Đến khi finished
    B->>S: Chạy lô kế tiếp
    S->>S: Tối đa 5 dòng hoặc 10 giây
    S-->>B: Vị trí hiện tại / tổng
  end
  S->>S: Xóa file tạm
  S-->>U: Kết quả: số đã tạo, bảng dòng lỗi
```

### 8.6 Xử lý một dòng issue

```mermaid
flowchart TD
  A["Đọc dòng kế tiếp"] --> B{"Còn dòng và còn hạn mức?"}
  B -- "Hết hạn mức" --> B1["Dừng, chờ lượt sau"]
  B -- "Hết dòng" --> B2["finished, xóa file"]
  B -- "Còn" --> C["Tìm tracker, status, priority, người phụ trách"]
  C --> D["Tìm hoặc tạo category, version"]
  D --> E{"Có cha?"}
  E -- "Dòng phía sau" --> E1["Hẹn gán cha"]
  E -- "Đã có" --> E2["Gán cha"]
  E -- "Không" --> F
  E1 --> F{"Lưu được?"}
  E2 --> F
  F -- "Không" --> F1["Ghi lỗi vào import_items"]
  F -- "Có" --> G["Ghi obj_id"]
  G --> H["Tạo quan hệ, bỏ qua quan hệ sai"]
  H --> I["Chạy việc đã hẹn cho dòng này"]
  F1 --> I
  I --> A
```

### 8.7 Xuất CSV hoặc PDF

```mermaid
flowchart TD
  A["Yêu cầu xuất"] --> V{"Query hợp lệ?"}
  V -- "Không" --> V1["422"]
  V -- "Có" --> B{"Admin?"}
  B -- "Có" --> OK
  B -- "Không" --> C{"Có quyền xuất ở dự án, hoặc ở đâu đó nếu toàn cục?"}
  C -- "Không" --> X["403 hoặc đăng nhập"]
  C -- "Có" --> D{"Dự án không có con?"}
  D -- "Đúng" --> OK["Lấy bản ghi theo giới hạn"]
  D -- "Sai hoặc toàn cục" --> E{"Kết quả có bản ghi ở dự án không có quyền?"}
  E -- "Có" --> X
  E -- "Không" --> OK
  OK --> F["Sinh file theo mã hóa và phân cách"]
```

## 9. Tác động phụ và xóa dây chuyền

| Mã | Sự kiện | Hậu quả | Nguồn |
|---|---|---|---|
| BR-QRY-450 | Xóa query | Xóa liên kết role; dự án dùng nó làm mặc định bị bỏ mặc định. Preference người dùng và setting vẫn trỏ tới id cũ và bị bỏ qua khi phân giải. | `app/models/issue_query.rb:81`, `app/models/issue_query.rb:85` |
| BR-QRY-451 | Xóa dự án | Xóa mọi query của dự án: xem `03-projects.md`. | `app/models/project.rb:48` |
| BR-QRY-452 | Xóa người dùng | Query riêng tư của họ bị xóa; query khác chuyển cho người dùng ẩn danh: xem `02-accounts.md`. | `app/models/user.rb:1088` |
| BR-QRY-453 | Sao chép dự án | Sao chép mọi query của dự án, giữ nguyên chủ sở hữu và role. Nếu query mặc định thuộc dự án gốc thì bản sao dùng query tương ứng: xem `03-projects.md`. | `app/models/project.rb:1302` |
| BR-QRY-454 | Import issue | Như tạo issue thường: tính ngày cha, thông báo (nếu bật), tạo category và version. Không có lệnh hoàn tác. | `app/models/import.rb:198` |

## 10. Setting và permission liên quan

| Loại | Tên | Mặc định | Dùng ở |
|---|---|---|---|
| Quyền | `view_issues`, `view_time_entries`, `search_project` | | xem query |
| Quyền | `save_queries` (cần đăng nhập), `manage_public_queries` (cần là thành viên) | | BR-QRY-014, BR-QRY-016, BR-QRY-017 |
| Quyền | `export_issues`, `export_time_entries`, `export_wiki_pages` | | mục 7 |
| Quyền | `import_issues`, `add_issues`, `import_time_entries`, `log_time`, `log_time_for_other_users`, `manage_categories`, `manage_versions` | | mục 6 |
| Quyền | `view_issue_watchers`, `view_private_notes`, `set_issues_private`, `set_own_issues_private`, `view_changesets` | | filter và cột |
| Setting | `issue_list_default_columns` | tracker, status, priority, subject, assigned_to, updated_on | cột mặc định |
| Setting | `issue_list_default_totals` | rỗng | tổng mặc định |
| Setting | `time_entry_list_defaults` | xem 4.14 | |
| Setting | `project_list_defaults`, `project_list_display_type` | name, identifier, short_description; `board` | |
| Setting | `default_issue_query`, `default_project_query` | rỗng | BR-QRY-025, BR-QRY-026 |
| Setting | `display_subprojects_issues` | bật | BR-QRY-072 |
| Setting | `issues_export_limit`, `feeds_limit`, `per_page_options`, `bulk_download_max_size` | 500; 15; 25,50,100; 102400 KB | giới hạn |
| Setting | `issue_group_assignment`, `user_format`, `twofa`, `repositories_encodings`, `default_language` | | các quy tắc nêu trên |
| Preference | `default_issue_query`, `default_project_query`, `time_zone` | | |
| Ngôn ngữ | `general_first_day_of_week`, `general_csv_separator`, `general_csv_decimal_separator`, `general_csv_encoding` | `en`: Chủ nhật, `,`, `.`, ISO-8859-1. `vi`: thứ Hai, `,`, `,`, UTF-8 | |

## 11. Kịch bản nghiệm thu

| # | Given | When | Then |
|---|---|---|---|
| 1 | Người dùng mới, không có query mặc định | mở danh sách issue | filter `status_id = o`, sắp `id` giảm |
| 2 | Có query mặc định ở preference, dự án và setting | mở issue của dự án | dùng query của preference |
| 3 | Query mặc định trong setting là riêng tư | mở danh sách | không dùng query đó |
| 4 | Query theo role Manager, thuộc dự án A | người có role Manager ở B nhưng Developer ở A mở | 403 |
| 5 | Như 4 nhưng query toàn cục | cùng người đó mở | thấy được |
| 6 | Người có `save_queries`, không có `manage_public_queries` | lưu query với `visibility = 2` | lưu thành công, `visibility = 0` |
| 7 | Người có `manage_public_queries` ở dự án | sửa query công khai **toàn cục** | 403 |
| 8 | URL `?set_filter=1&tracker_id=1` | mở | hai filter: `status_id = o` và `tracker_id = 1` |
| 9 | URL `?set_filter=1&f[]=` | mở | không có filter nào |
| 10 | `status_id` từng là New, nay là Closed | lọc `ev` New | khớp; `=` New không khớp; `cf` New khớp |
| 11 | Issue chưa giao | lọc `assigned_to_id ! 5` | khớp |
| 12 | Tiêu đề "Fix login page" | lọc `subject ~ "page login"` | khớp; `~ "login crash"` không khớp; `*~ "login crash"` khớp; `!~ "login crash"` không khớp |
| 13 | Hôm nay thứ Tư 2026-12-30, ngôn ngữ `en` | lọc `start_date w` | 2026-12-27 đến 2027-01-02 |
| 14 | Như 13, ngôn ngữ `vi` | lọc `start_date w` | 2026-12-28 đến 2027-01-03 |
| 15 | Người dùng ở Hawaii | lọc `created_on = 2024-05-05` | từ 2024-05-05 10:00 UTC đến trước 2024-05-06 10:00 UTC |
| 16 | A `relates` B | lọc `relates = A` và `relates = B` | lần lượt ra B và A |
| 17 | Cây 1 > 2 > 3 | `parent_id = 1`; `parent_id ~ 1`; `child_id = 3`; `child_id ~ 3` | {2}; {2,3}; {2}; {1,2} |
| 18 | Dự án P có con C1, C2 | `subproject_id ! C1` | issue của P và C2 |
| 19 | `sort=priority:desc,tracker,subject,id` | mở | chỉ dùng 3 tiêu chí đầu |
| 20 | Dự án A có `export_issues`, dự án con B thì không; kết quả gồm issue của B | xuất CSV từ A | 403 |
| 21 | 600 issue khớp, giới hạn 500 | xuất PDF | 500 issue, dòng cuối `...` |
| 22 | CSV 2 dòng: dòng 1 `parent = 2`, dòng 2 hợp lệ | import | issue 1 là con của issue 2 |
| 23 | CSV dòng 1 thiếu tiêu đề, dòng 2 `parent = 1` | import | dòng 1 lỗi "Subject cannot be blank"; dòng 2 tạo được, không có cha |
| 24 | CSV status `zzz` | import | tạo với status mặc định, không báo lỗi |
| 25 | CSV `due_date = 2024/99/99`, định dạng `YYYY-MM-DD` | import | dòng lỗi "Due date is not a valid date" |
| 26 | CSV 6 dòng | import | hai lượt: 5 dòng rồi 1 dòng; xong thì file tạm bị xóa |
| 27 | Category chưa có, không chọn `create_categories` | import | issue không có category |
| 28 | Người B mở URL import của A | | 404 |
| 29 | Xuất CSV `encoding = ISO-8859-1`, tiêu đề có `日` | | ký tự đó thành `?` |
| 30 | Time entry CSV, không có `log_time_for_other_users`, cột user là người khác | import | ghi cho chính người import |

