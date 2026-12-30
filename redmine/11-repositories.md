# 11. Repository, changeset và liên kết commit

> Quy ước chung: [CONVENTIONS.md](CONVENTIONS.md). Mã rule của tài liệu này: `BR-SCM-xxx`.

## 1. Mục đích và phạm vi

Module repository nối một dự án với kho mã nguồn (SCM) bên ngoài. Hệ thống **không lưu nội dung file**: nội dung được đọc trực tiếp từ kho mỗi khi người dùng xem. Database chỉ lưu bản sao siêu dữ liệu của commit (changeset) để tìm kiếm, thống kê, hiển thị activity và liên kết với issue.

Tài liệu này gồm:

- khai báo repository, kiểm tra hợp lệ, repository mặc định, khác biệt giữa sáu loại SCM;
- thuật toán đồng bộ changeset;
- xử lý commit message: tham chiếu issue, đổi trạng thái issue, ghi thời gian;
- ánh xạ committer sang user;
- duyệt, xem, tải, annotate, diff, thống kê;
- web service `sys` và các công cụ đi kèm (`reposman.rb`, `Redmine.pm`).

Nội dung nằm ở tài liệu khác:

| Chủ đề | Xem |
|---|---|
| Ma trận permission, cách tính quyền theo dự án | [01-authorization.md](01-authorization.md) |
| Quy tắc sửa issue, workflow, journal | [04-issues.md](04-issues.md) |
| Quy tắc hợp lệ của time entry | [07-time-tracking.md](07-time-tracking.md) |
| Changeset trong activity và search | [08-planning-activity-search.md](08-planning-activity-search.md) |
| Cú pháp link `r52`, `commit:`, `source:`, `export:` trong văn bản | [09-content-collaboration.md](09-content-collaboration.md) |
| API thêm/bớt issue liên quan của revision | [12-rest-api.md](12-rest-api.md) |
| Kiểu cột vật lý | [14-data-dictionary.md](14-data-dictionary.md) |

## 2. Thực thể và thuộc tính nghiệp vụ

```mermaid
erDiagram
    projects ||--o{ repositories : "có nhiều"
    repositories ||--o{ changesets : "chứa"
    changesets ||--o{ changes : "file thay đổi"
    changesets }o--o| users : "committer đã ánh xạ"
    changesets ||--o{ changeset_parents : "là con"
    changesets ||--o{ changeset_parents : "là cha"
    changesets ||--o{ changesets_issues : "liên quan"
    issues ||--o{ changesets_issues : "liên quan"
    repositories {
        int project_id
        string type
        string identifier
        bool is_default
        string url
        string root_url
        string login
        string password
        string path_encoding
        string log_encoding
        text extra_info
        datetime created_on
    }
    changesets {
        int repository_id
        string revision
        string scmid
        string committer
        int user_id
        datetime committed_on
        date commit_date
        text comments
    }
    changes {
        int changeset_id
        string action
        text path
        text from_path
        string from_revision
        string revision
        string branch
    }
    changeset_parents {
        int changeset_id
        int parent_id
    }
    changesets_issues {
        int changeset_id
        int issue_id
    }
```

### 2.1 Repository

| Thuộc tính | Ý nghĩa và ràng buộc |
|---|---|
| `type` | Loại SCM. Giá trị lưu là tên class: `Repository::Git`, `Repository::Subversion`, `Repository::Mercurial`, `Repository::Cvs`, `Repository::Bazaar`, `Repository::Filesystem` |
| `identifier` | Tên ngắn trong URL, duy nhất trong dự án, có thể rỗng |
| `is_default` | Repository chính của dự án |
| `url` | Vị trí kho. Riêng CVS: tên module |
| `root_url` | Gốc kho. CVS: giá trị CVSROOT. Loại khác: được điền tự động |
| `login`, `password` | Thông tin truy cập kho. Chỉ Subversion dùng; adapter khác bỏ qua. `password` mã hóa hai chiều nếu cấu hình `database_cipher_key` |
| `path_encoding` | Bảng mã của đường dẫn trong kho (Git, Mercurial, CVS, Filesystem) |
| `log_encoding` | Bảng mã của commit message. Bắt buộc với CVS và Bazaar |
| `extra_info` | Map tự do. Git dùng các khóa `heads`, `branches` (dữ liệu cũ), `db_consistent`, `extra_report_last_commit` |
| `created_on` | Thời điểm khai báo. Quyết định commit nào được phép sửa issue (xem BR-SCM-069) |

### 2.2 Changeset

| Thuộc tính | Ý nghĩa và ràng buộc |
|---|---|
| `revision` | Mã revision, dạng chuỗi. Bắt buộc, duy nhất trong repository (phân biệt hoa thường) |
| `scmid` | Mã nội bộ của SCM (hash). Duy nhất trong repository nếu có giá trị |
| `committer` | Chuỗi tác giả nguyên bản từ SCM |
| `user_id` | User được ánh xạ từ `committer`, có thể `null` |
| `committed_on` | Thời điểm commit. Bắt buộc |
| `commit_date` | Phần ngày của `committed_on`; tự gán mỗi khi gán `committed_on` |
| `comments` | Commit message đã chuyển sang UTF-8 |

### 2.3 Change

Một dòng cho mỗi file thay đổi trong changeset. `action`: `A` (thêm), `M` (sửa), `D` (xóa), và `R` nếu SCM trả về (Subversion: thay thế). `from_path`, `from_revision` có giá trị khi file được sao chép hoặc đổi tên. `revision` và `branch` chỉ dùng cho SCM có revision theo từng file (CVS, Bazaar).

## 3. Vòng đời

Repository không có cột trạng thái. Vòng đời đồng bộ như sau.

```mermaid
stateDiagram-v2
    [*] --> Declared: "khai báo hợp lệ"
    Declared --> Synced: "đồng bộ lần đầu"
    Synced --> Synced: "đồng bộ tăng dần"
    Synced --> Unavailable: "tắt loại SCM hoặc bỏ regexp"
    Declared --> Unavailable: "tắt loại SCM hoặc bỏ regexp"
    Unavailable --> Synced: "bật lại"
    Declared --> [*]: "xóa"
    Synced --> [*]: "xóa kèm toàn bộ changeset"
```

Ở trạng thái Unavailable, dữ liệu changeset vẫn còn trong database, nhưng mọi trang duyệt trả 404 và repository không được đồng bộ (BR-SCM-008).

## 4. Business rule

### 4.1 Loại SCM khả dụng

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-001 | Hệ thống đăng ký sáu loại SCM theo thứ tự cố định: `Subversion`, `Mercurial`, `Cvs`, `Bazaar`, `Git`, `Filesystem`. Chỉ tên đã đăng ký mới tạo được repository | `lib/redmine/preparation.rb:28-33`, `app/models/repository.rb:390-399` |
| BR-SCM-002 | Một loại SCM là "available" khi đồng thời: (a) công cụ dòng lệnh chạy được và đủ phiên bản; (b) cấu hình file có `scm_<loại>_path_regexp` khác rỗng | `app/models/repository.rb:425-442` |
| BR-SCM-003 | `setting.enabled_scm` khi đọc ra = danh sách quản trị viên chọn ∩ đã đăng ký ∩ available. Vì vậy một loại chưa cấu hình regexp thì **không dùng được dù đã bật** | `app/models/setting.rb:391-397` |
| BR-SCM-004 | Danh sách bật mặc định gồm mọi loại trừ `Filesystem` | `config/settings.yml:136-144` |
| BR-SCM-005 | Phiên bản tối thiểu: Subversion 1.3, Mercurial 5.1 (kèm Python 3.5), CVS 1.12. Git, Bazaar chỉ cần chạy được lệnh xem phiên bản. Filesystem luôn chạy được | `lib/redmine/scm/adapters/subversion_adapter.rb:43`, `mercurial_adapter.rb:52`, `cvs_adapter.rb:42`, `git_adapter.rb:49`, `bazaar_adapter.rb:42`, `filesystem_adapter.rb:30` |
| BR-SCM-006 | Đường dẫn công cụ lấy từ cấu hình file `scm_subversion_command`, `scm_mercurial_command`, `scm_git_command`, `scm_cvs_command`, `scm_bazaar_command`; để trống thì dùng `svn`, `hg`, `git`, `cvs`, `bzr` | `configuration.yml.example` (thư mục `config`) dòng 92-102 |
| BR-SCM-007 | Tạo repository với loại chưa bật bị từ chối, lỗi `type` = `invalid`. Kiểm tra này chỉ chạy khi tạo | `app/models/repository.rb:51,66-68` |
| BR-SCM-008 | Repository đã tồn tại mà loại của nó bị tắt: mọi trang duyệt trả 404, và không được đồng bộ qua rake hay `sys` | `app/controllers/repositories_controller.rb:361`, `app/models/repository.rb:369-379,498`, `app/controllers/sys_controller.rb:74` |

### 4.2 Khai báo và kiểm tra hợp lệ

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-010 | Độ dài tối đa: `login` 60; `password` 255; `url` 255; `root_url` 255; `identifier` 255 | `app/models/repository.rb:42-45` |
| BR-SCM-011 | `url` và `root_url` được cắt khoảng trắng hai đầu khi gán | `app/models/repository.rb:79-86` |
| BR-SCM-012 | `identifier` được cắt khoảng trắng, `null` đổi thành chuỗi rỗng trước khi kiểm tra | `app/models/repository.rb:35,516-518` |
| BR-SCM-013 | `identifier` duy nhất trong dự án, phân biệt hoa thường. Do BR-SCM-012, chuỗi rỗng cũng tính: **mỗi dự án chỉ có tối đa một repository không có identifier**. Hai dự án khác nhau được dùng cùng identifier | `app/models/repository.rb:46`; test `test/unit/repository_test.rb:75-113` |
| BR-SCM-014 | `identifier` chỉ gồm `a-z`, `0-9`, `-`, `_` và không được chỉ toàn chữ số (để không lẫn với id) | `app/models/repository.rb:49` |
| BR-SCM-015 | Từ khóa cấm làm `identifier`: `browse`, `show`, `entry`, `raw`, `changes`, `annotate`, `diff`, `statistics`, `graph`, `revisions`, `revision` | `app/models/repository.rb:47` |
| BR-SCM-016 | Khi đã lưu với `identifier` khác rỗng thì không đổi được nữa: giá trị mới bị bỏ qua, không báo lỗi. Repository có identifier rỗng vẫn đặt được sau này | `app/models/repository.rb:125-131` |
| BR-SCM-017 | `url` chỉ nhập được khi tạo, sau đó bị bỏ qua. Với CVS, `root_url` cũng vậy. Các trường luôn sửa được: `login`, `password`, `path_encoding`, `log_encoding`, `is_default`, `identifier` (theo BR-SCM-016), và `report_last_commit` của Git | `app/models/repository.rb:54-64`, `app/models/repository/cvs.rb:26-28` |
| BR-SCM-018 | `url` phải khớp toàn bộ với regexp `scm_<loại>_path_regexp`, phân biệt hoa thường. Chuỗi `%project%` trong regexp được thay bằng identifier của dự án. Không khớp: lỗi `url` = `invalid`. Với CVS, kiểm tra trên `root_url` | `app/models/repository.rb:506-514`, `app/models/repository/cvs.rb:206-208` |
| BR-SCM-019 | Kiểm tra BR-SCM-018 chỉ chạy khi giá trị thay đổi, nên siết regexp sau này không làm hỏng repository cũ | `app/models/repository.rb:508` |
| BR-SCM-020 | Trường bắt buộc theo loại và định dạng URL: xem bảng 4.4 | `app/models/repository/*.rb` |
| BR-SCM-021 | Hệ thống không kiểm tra kho có tồn tại hay không khi lưu | Chạy thử: Git với `url` không tồn tại vẫn lưu được |
| BR-SCM-022 | `root_url` rỗng thì được lấy từ thông tin kho và lưu lại ở lần truy cập đầu tiên | `app/models/repository.rb:100-109` |

### 4.3 Nhiều repository và repository mặc định

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-025 | Một dự án có thể có nhiều repository | `app/models/project.rb:53-55` |
| BR-SCM-026 | Repository đầu tiên của dự án tự động là mặc định, dù người dùng không chọn | `app/models/repository.rb:444-447,520-523` |
| BR-SCM-027 | Đặt một repository làm mặc định thì các repository khác trong dự án mất cờ này | `app/models/repository.rb:524-526` |
| BR-SCM-028 | **[QUIRK]** Có thể bỏ cờ mặc định, hoặc xóa repository mặc định, mà không có repository nào thay thế. Khi đó URL không kèm repository dùng repository đầu tiên | `app/controllers/repositories_controller.rb:359`; chạy thử |
| BR-SCM-029 | Tên hiển thị: `identifier` nếu có; nếu không và là mặc định thì nhãn "Main repository"; còn lại là tên loại SCM | `app/models/repository.rb:115-123` |
| BR-SCM-030 | Thứ tự hiển thị: mặc định đứng đầu, sau đó theo `identifier` tăng dần | `app/models/repository.rb:137-147` |
| BR-SCM-031 | Tham số repository trong URL: toàn chữ số thì tìm theo id, ngược lại tìm theo `identifier`. Khi sinh URL thì dùng `identifier`, nếu rỗng dùng id | `app/models/repository.rb:133-135,149-155` |
| BR-SCM-032 | Changeset "của dự án" (qua quan hệ `project.changesets`) chỉ tính repository mặc định | `app/models/project.rb:53-55` |
| BR-SCM-033 | Mục menu "Repository" của dự án chỉ hiện khi dự án có ít nhất một repository thuộc loại đang bật | `lib/redmine/preparation.rb:402-407` |
| BR-SCM-034 | Form tạo: loại lấy từ tham số `repository_scm`; loại không bật thì 404; không truyền thì dùng loại bật đầu tiên. Ô "mặc định" được chọn sẵn nếu dự án chưa có repository mặc định | `app/controllers/repositories_controller.rb:42-45,328-343` |

### 4.4 Khác biệt giữa các loại SCM

| | Git | Mercurial | Subversion | CVS | Bazaar | Filesystem |
|---|---|---|---|---|---|---|
| Trường bắt buộc | `url` | `url` | `url` | `url`, `root_url`, `log_encoding` | `url`, `log_encoding` | `url` |
| Định dạng `url` | đường dẫn tới thư mục `.git` hoặc bare | đường dẫn | `http`, `https`, `svn`, `svn+xxx`, `file` + `://` | tên module | đường dẫn | đường dẫn thư mục |
| `revision` | hash 40 ký tự | số thứ tự | số | số tự sinh liên tục | số | không có |
| `scmid` | bằng `revision` | hash | `null` | `<branch>-YYYYMMDD-HHMMSS` (UTC) | revision id | không có |
| Mã hiển thị | 8 ký tự đầu | `số:12 ký tự hash` | số | số | số | |
| Mã dùng trong URL | `scmid` | `scmid` | `revision` | `revision` | `revision` | |
| Có lịch sử | có | có | có | có | có | **không** |
| Lịch sử theo thư mục | có | có | có | không | không | không |
| Đồ thị revision (cha/con) | có | có | không | không | không | không |
| Branch, tag | có | có | không | không | không | không |
| Branch mặc định | có | không | không | không | không | không |
| Bảng mã log | luôn UTF-8 | luôn UTF-8 | luôn UTF-8 | `log_encoding` | `log_encoding` | |
| `path_encoding` | có | có | không | có | không | có |
| Dùng `login`/`password` | không | không | có | không | không | không |
| Property | không | không | có (svn ≥ 1.5) | không | không | không |
| annotate | có | có | có | có | có | không |

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-040 | Định dạng `url` của Subversion: khớp `^(http\|https\|svn(\+[^\s:/\\]+)?\|file)://.+$`, không phân biệt hoa thường, không chứa xuống dòng | `app/models/repository/subversion.rb:23-24` |
| BR-SCM-041 | Khai báo Git: tùy chọn `report_last_commit` quyết định danh sách thư mục có hiện commit cuối của từng file hay không. Mặc định tắt vì phải chạy một lệnh cho mỗi file | `app/models/repository/git.rb:42-53,99-101` |
| BR-SCM-042 | Branch mặc định của Git: branch đang là HEAD của kho; nếu không có thì `main` hoặc `master`; nếu không có thì branch đầu tiên. Lỗi khi lấy branch được ghi log và coi như `null` | `lib/redmine/scm/adapters/git_adapter.rb:112-120`, `app/models/repository/git.rb:85-90` |
| BR-SCM-043 | Mercurial sắp changeset theo id giảm dần (thứ tự nhập), không theo ngày. Revision trước/sau cũng theo id | `app/models/repository/mercurial.rb:22-26,131-143` |
| BR-SCM-044 | Kho Mercurial khai báo từ bản rất cũ lưu `scmid` 12 ký tự; hệ thống giữ định dạng cũ cho kho đó và dùng 40 ký tự cho kho mới | `app/models/repository/mercurial.rb:145-155` |
| BR-SCM-045 | Subversion: đường dẫn trong `changes` tính từ gốc kho, nên khi `url` trỏ vào thư mục con phải bỏ phần tiền tố này để tạo link | `app/models/repository/subversion.rb:53-55,119` |
| BR-SCM-046 | Filesystem: không có changeset, không có trang lịch sử, thống kê, annotate, diff. Đường dẫn chứa `..` bị thay bằng thư mục gốc. Bỏ qua file đặc biệt (không phải file thường hay thư mục) | `app/models/repository/filesystem.rb:44-50`, `lib/redmine/scm/adapters/filesystem_adapter.rb:58-120` |
| BR-SCM-047 | CVS và Bazaar có revision theo từng file. Khi xem, annotate, tải một file ở revision R, CVS đổi R thành thời điểm commit rồi lấy bản tại thời điểm đó | `app/models/repository/cvs.rb:48-97` |

### 4.5 Đồng bộ changeset

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-050 | Đồng bộ xảy ra khi: (a) mở trang gốc của repository và `setting.autofetch_changesets` bật; (b) bấm "Fetch commits", chỉ có tác dụng khi autofetch **tắt**, cần `manage_repository`; (c) gọi `sys/fetch_changesets`; (d) chạy tác vụ `redmine:fetch_changesets` | `app/controllers/repositories_controller.rb:90-115`, `app/controllers/sys_controller.rb:56-80`, `lib/tasks/redmine.rake:67-69` |
| BR-SCM-051 | (a) và (b) chỉ chạy khi dự án đang active và đường dẫn rỗng. (c) và (d) chỉ xét dự án active có module `repository`, và chạy cho **mọi** repository của dự án, không chỉ repository mặc định | như trên; `app/models/repository.rb:369-379` |
| BR-SCM-052 | Đồng bộ chạy đồng bộ ngay trong request; lần mở đầu tiên của kho lớn có thể rất lâu | `app/controllers/repositories_controller.rb:91` |
| BR-SCM-053 | Tác vụ (d): lỗi `CommandFailed` của một repository được ghi log rồi chuyển sang repository kế tiếp. **[QUIRK]** (c) không bắt lỗi này: request trả 500 và bỏ dở các repository còn lại | `app/models/repository.rb:369-379`, `app/controllers/sys_controller.rb:72-80` |
| BR-SCM-054 | Changeset đã có không bao giờ được cập nhật. Nếu lịch sử kho bị viết lại, changeset cũ vẫn còn | `app/models/repository/git.rb:191-201`; test `repository_git_test.rb:202` |
| BR-SCM-055 | Changeset và danh sách `changes` của nó được ghi trong một transaction, trừ CVS (toàn bộ lần đồng bộ) và Bazaar (mỗi lô 200 revision) | `app/models/repository/git.rb:203`, `mercurial.rb:209`, `subversion.rb:73`, `cvs.rb:139`, `bazaar.rb:105` |
| BR-SCM-056 | Quan hệ cha/con chỉ ghi với cha đã có trong database tại lúc lưu; cha chưa có bị bỏ qua vĩnh viễn | `app/models/repository/git.rb:215-216`, `mercurial.rb:210-212` |
| BR-SCM-057 | Git dùng ngày commit (`CommitDate`), không dùng ngày tác giả (`AuthorDate`). Người thực hiện là `Author`, cắt còn 255 ký tự | `lib/redmine/scm/adapters/git_adapter.rb:214-340`, `app/models/repository/git.rb:222` |
| BR-SCM-058 | **[QUIRK]** Git không báo lỗi khi `url` sai: lệnh liệt kê branch thất bại, danh sách branch rỗng, lần đồng bộ kết thúc im lặng | `app/models/repository/git.rb:133-134`; chạy thử |

### 4.6 Chuẩn hóa changeset và ánh xạ committer

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-060 | Khi tạo changeset: `committer` và `comments` được chuyển từ bảng mã log của repository (rỗng thì UTF-8) sang UTF-8; ký tự không hợp lệ thay bằng `?`; `comments` cắt khoảng trắng hai đầu | `app/models/changeset.rb:101-106,333-345`, `app/models/repository.rb:361-364` |
| BR-SCM-061 | Đường dẫn trong `changes` có byte UTF-8 không hợp lệ thì thay bằng `?` | `app/models/change.rb:27-30` |
| BR-SCM-062 | Tìm user cho committer theo thứ tự: (1) user đã gắn với một changeset khác cùng chuỗi `committer` trong repository này; (2) tách chuỗi dạng `Tên <email>`, tìm user có `login` = phần tên; (3) tìm user có địa chỉ email = phần email; (4) `null` | `app/models/repository.rb:340-359` |
| BR-SCM-063 | Trang committers cho phép gắn thủ công chuỗi `committer` với user. Danh sách user chọn được: thành viên dự án và user đã được gắn từ trước. Cần `manage_repository` | `app/controllers/repositories_controller.rb:70-83` |
| BR-SCM-064 | Lưu ánh xạ thủ công cập nhật `user_id` của **mọi** changeset cùng committer trong repository đó; giá trị rỗng hoặc 0 thì gỡ ánh xạ. Chỉ cập nhật committer có thay đổi. Ánh xạ này áp dụng cho commit mới nhờ BR-SCM-062 (1), nhưng không quét lại commit message | `app/models/repository.rb:314-338`; test `repository_test.rb:374` |
| BR-SCM-065 | Tác giả hiển thị: user đã ánh xạ, nếu không thì phần chuỗi `committer` đứng trước `<` | `app/models/changeset.rb:97-99` |

### 4.7 Xử lý commit message

Quá trình quét chạy một lần, ngay sau khi changeset được tạo. Pseudocode đầy đủ ở mục 5.2.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-066 | Từ khóa tham chiếu: `setting.commit_ref_keywords`, ngăn cách bằng dấu phẩy, không phân biệt hoa thường. Giá trị `*` nghĩa là chấp nhận `#123` không cần từ khóa | `app/models/changeset.rb:127-129` |
| BR-SCM-067 | Từ khóa "fix": mọi từ khóa trong `setting.commit_update_keywords`. Từ khóa fix cũng đồng thời là từ khóa tham chiếu | `app/models/changeset.rb:131-133` |
| BR-SCM-068 | Một từ khóa áp dụng cho cả danh sách issue theo sau, ngăn cách bằng khoảng trắng, `,`, `;` hoặc `&`. Chữ khác (ví dụ "and") kết thúc danh sách | `app/models/changeset.rb:136-141` |
| BR-SCM-069 | Commit có `committed_on` sớm hơn `created_on` của repository chỉ được tạo liên kết, **không** đổi issue và **không** ghi thời gian. Mục đích: nhập kho cũ không làm thay đổi issue | `app/models/changeset.rb:152-156`; test `changeset_test.rb:586` |
| BR-SCM-070 | Issue được phép tham chiếu: nếu `setting.commit_cross_project_ref` bật thì mọi issue; nếu tắt thì chỉ issue thuộc chính dự án, dự án tổ tiên hoặc dự án con cháu. Issue không hợp lệ bị bỏ qua im lặng | `app/models/changeset.rb:212-227` |
| BR-SCM-071 | Bước tạo liên kết **không kiểm tra quyền** của committer: commit có thể liên kết với issue mà committer không thấy | `app/models/changeset.rb:148-151` |
| BR-SCM-072 | Issue đã liên kết với cùng commit ở một repository khác (cùng `url`, `root_url`, `type`, và cùng `scmid`, hoặc cùng `revision` nếu không có `scmid`) thì bỏ qua hoàn toàn: không liên kết, không sửa, không ghi giờ. Mục đích: hai dự án khai báo cùng một kho | `app/models/changeset.rb:231-235`, `app/models/repository.rb:484-492` |
| BR-SCM-073 | "Người thực hiện" của mọi thay đổi do commit gây ra là user đã ánh xạ; nếu không ánh xạ được thì là Anonymous. Thay đổi chỉ được áp dụng trong phạm vi quyền của người này | `app/models/changeset.rb:237-241` |
| BR-SCM-074 | Đổi issue bằng từ khóa fix bị bỏ qua khi: issue đã đóng; hoặc người thực hiện không thấy issue (ghi log mức info) | `app/models/changeset.rb:253-263` |
| BR-SCM-075 | Chọn rule: rule **đầu tiên** trong `commit_update_keywords` có chứa từ khóa và `if_tracker_id` rỗng hoặc bằng tracker của issue. Không có rule khớp thì issue không đổi, nhưng liên kết vẫn được tạo | `app/models/changeset.rb:269-273`; test `changeset_test.rb:238-292` |
| BR-SCM-076 | Rule gán các thuộc tính `status_id`, `done_ratio` (giá trị rỗng trong rule bị bỏ). Việc gán tuân theo permission và workflow như khi người đó sửa issue bằng tay. Thuộc tính nào không được phép thì bị bỏ, phần còn lại vẫn áp dụng, và ghi log mức info | `app/models/changeset.rb:273-280`, `app/models/setting.rb:309-324`; test `changeset_test.rb:412-456` |
| BR-SCM-077 | Nếu issue có thay đổi thì lưu kèm journal của người thực hiện, ghi chú "Applied in changeset {text_tag}." theo `setting.default_language`. Không có thay đổi thì không tạo journal. Lưu thất bại chỉ ghi log mức warn | `app/models/changeset.rb:265-268,284-290`; test `changeset_test.rb:206-236` |
| BR-SCM-078 | Ghi thời gian bằng `@<thời gian>` ngay sau mã issue, chỉ khi `setting.commit_logtime_enabled` bật. Hoạt động với mọi từ khóa, kể cả từ khóa tham chiếu | `app/models/changeset.rb:155` |
| BR-SCM-079 | Time entry tạo ra: `user_id` = user đã ánh xạ, `author` = người thực hiện, `spent_on` = `commit_date`, `project` và `issue` của issue, `comments` = "Applied in changeset {text_tag}." theo `setting.default_language` | `app/models/changeset.rb:301-315` |
| BR-SCM-080 | Activity của time entry: nếu `setting.commit_logtime_activity_id` > 0 thì lấy activity của dự án có id đó hoặc có cha là id đó. Nếu không cấu hình thì dùng activity mặc định; **không có activity mặc định thì time entry không lưu được** và chỉ ghi log mức warn | `app/models/project.rb:334-340`, `app/models/changeset.rb:316-322`; chạy thử |
| BR-SCM-081 | Time entry tuân theo quy tắc thường: thiếu `log_time`, thiếu trường bắt buộc, vượt giới hạn giờ… thì không lưu, chỉ ghi log. Người thực hiện không thấy issue thì không ghi giờ | `app/models/changeset.rb:294-324`; test `changeset_test.rb:457-583` |
| BR-SCM-082 | Cú pháp thời gian: xem bảng 5.3 | `app/models/changeset.rb:112-122` |
| BR-SCM-083 | **[QUIRK]** Viết cùng issue nhiều lần kèm thời gian trong một commit (`refs #2 @1 #2 @1`) thì ghi nhiều time entry. Liên kết chỉ tạo một | `app/models/changeset.rb:147-161`; chạy thử |
| BR-SCM-084 | Sau khi quét, tập issue liên quan của changeset được **thay** bằng danh sách vừa tìm được, nếu danh sách khác rỗng. Danh sách rỗng thì giữ nguyên | `app/models/changeset.rb:161-162` |
| BR-SCM-085 | Quản trị viên có thể quét lại toàn bộ changeset của mọi repository (`Repository.scan_changesets_for_issue_ids`) sau khi đổi từ khóa. **[QUIRK]** Quét lại không an toàn: issue đang liên kết bị BR-SCM-072 bỏ qua, nên nếu message có thêm một issue mới thì liên kết cũ và liên kết thủ công bị thay thế; đồng thời time entry có thể bị ghi lại cho issue chưa liên kết | `app/models/repository.rb:309-312,382-384`; chạy thử |

### 4.8 Issue liên quan của changeset

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-090 | Người có `manage_related_issues` thêm được issue vào revision bằng tay. Chấp nhận `123` hoặc `#123`. Điều kiện: issue thỏa BR-SCM-070, người dùng thấy được issue, và chưa liên kết. Sai điều kiện: lỗi "Issue is invalid" (API: 422) | `app/controllers/repositories_controller.rb:242-260` |
| BR-SCM-091 | Gỡ liên kết: cần `manage_related_issues` và thấy được issue. Issue không thấy được thì không làm gì, nhưng vẫn báo thành công | `app/controllers/repositories_controller.rb:262-273` |
| BR-SCM-092 | Thêm hoặc gỡ liên kết bằng tay không tạo journal, không gửi email, không đổi issue | `app/controllers/repositories_controller.rb:252-271` |
| BR-SCM-093 | Trang revision chỉ liệt kê issue mà người xem thấy được. Khối "Related issues" hiện khi có issue như vậy hoặc người xem có `manage_related_issues` | `app/views/repositories/_changeset.html.erb:40`, `_related_issues.html.erb:1-12` |
| BR-SCM-094 | Phía issue: tab changeset chỉ hiện các changeset mà người xem có `view_changesets` trong dự án chứa repository | `app/models/changeset.rb:58-61` |

### 4.9 Nhãn và link của changeset

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-095 | `text_tag`: có `scmid` thì `commit:<scmid>`, không có thì `r<revision>`. Nếu repository có identifier: `commit:<identifier>\|<scmid>` hoặc `<identifier>\|r<revision>`. Nếu hiển thị trong ngữ cảnh dự án khác: thêm tiền tố `<project identifier>:` | `app/models/changeset.rb:173-183`; chạy thử |
| BR-SCM-096 | Tiêu đề trong activity và search: `Revision <mã hiển thị> (<identifier>): <dòng đầu của message>`; bỏ phần identifier hoặc message nếu rỗng | `app/models/changeset.rb:186-190` |
| BR-SCM-097 | Message tách làm hai: dòng đầu là phần ngắn, phần còn lại là phần dài. Message chỉ có một dòng thì phần dài rỗng | `app/models/changeset.rb:326-331` |
| BR-SCM-098 | Search tìm theo cột `comments`; activity dùng `committed_on` làm mốc và `user_id` làm người thực hiện. Cả hai yêu cầu `view_changesets` | `app/models/changeset.rb:34-61` |
| BR-SCM-099 | Hiển thị message: `setting.commit_logs_formatting` bật thì định dạng như wiki, tắt thì văn bản thuần | `config/settings.yml:320`, `app/views/repositories/_revisions.html.erb:50`, `app/helpers/application_helper.rb:458` |

### 4.10 Duyệt kho

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-100 | Permission: `browse_repository` cho `show`, `browse`, `entry`, `raw`, `annotate`, `changes`, `diff`, `stats`, `graph`; `view_changesets` cho `show`, `revisions`, `revision`; `manage_related_issues` cho thêm/gỡ issue; `manage_repository` cho khai báo, sửa, xóa, committers, đồng bộ thủ công | `lib/redmine/preparation.rb:141-147` |
| BR-SCM-101 | Trang `show` mở được với một trong hai quyền. Danh sách file chỉ hiện nếu có `browse_repository`; danh sách revision chỉ hiện nếu có `view_changesets` | `app/views/repositories/show.html.erb:10,16` |
| BR-SCM-102 | Tham số `rev`, `rev_to` phải là chuỗi hex hoặc là tên hợp lệ với SCM (tên branch/tag). Sai thì 404 "The entry or revision was not found in the repository." Với Git: không bắt đầu bằng `-`, `/`, `refs/heads/`, `refs/remotes/`; không phải `HEAD`; phải là branch hoặc tag có thật | `app/controllers/repositories_controller.rb:352-373,455-460`, `lib/redmine/scm/adapters/git_adapter.rb:429-440` |
| BR-SCM-103 | Không truyền `rev`: dùng branch mặc định (Git), hoặc phiên bản mới nhất | `app/controllers/repositories_controller.rb:364` |
| BR-SCM-104 | File hoặc revision không tồn tại: 404 với cùng thông báo. Lỗi chạy lệnh SCM: trang lỗi 500 "An error occurred when trying to access the repository: {chi tiết}" | `app/controllers/repositories_controller.rb:382-389` |
| BR-SCM-105 | Danh sách thư mục: thư mục trước, file sau, trong mỗi nhóm xếp theo tên | `lib/redmine/scm/adapters/abstract_adapter.rb:307-315` |
| BR-SCM-106 | Trang `show` hiện 10 revision gần nhất của đường dẫn. Trang `changes` hiện tối đa `setting.repository_log_display_limit` revision (mặc định 100) | `app/controllers/repositories_controller.rb:99,120` |
| BR-SCM-107 | Trang `revisions` phân trang theo tùy chọn số dòng của người dùng, có bản Atom | `app/controllers/repositories_controller.rb:125-140` |
| BR-SCM-108 | Trang `entry` hiện nội dung khi file là văn bản và kích thước ≤ `setting.file_max_size_displayed` KB (mặc định 512). Ngược lại chỉ có link tải. Đường dẫn là thư mục thì hiện như `show` | `app/controllers/repositories_controller.rb:156-200` |
| BR-SCM-109 | File là văn bản nếu phần mở rộng có MIME `text/*`, hoặc nội dung không phải nhị phân. Nhị phân: chứa byte `0x00`, hoặc hơn 10% ký tự là ký tự điều khiển | `app/controllers/repositories_controller.rb:203-213`, `lib/redmine/scm/adapters/abstract_adapter.rb:438-444` |
| BR-SCM-110 | Tải file (`raw`): luôn là tệp đính kèm, trừ PDF được mở trực tiếp. MIME của JavaScript được đổi thành `text/plain` | `app/controllers/repositories_controller.rb:163-177,446-452` |
| BR-SCM-111 | Annotate: không có kết quả thì báo "The entry does not exist or cannot be annotated."; tổng độ dài các dòng vượt `file_max_size_displayed` KB thì báo file quá lớn | `app/controllers/repositories_controller.rb:216-233` |
| BR-SCM-112 | Diff: kiểu `inline` hoặc `sbs` (hai cột); lựa chọn được lưu vào preference `diff_type` của user đã đăng nhập. Hiển thị tối đa `setting.diff_max_lines_displayed` dòng (mặc định 1500) rồi cắt kèm thông báo | `app/controllers/repositories_controller.rb:285-303` |
| BR-SCM-113 | Diff định dạng `.diff`: tải về file `changeset_r<rev>[_r<rev_to>].diff`, kiểu `text/x-patch`, không giới hạn dòng | `app/controllers/repositories_controller.rb:276-283` |
| BR-SCM-114 | Trang revision liệt kê tối đa 1000 file. File `A` có `from_path` hiển thị là `R` (đổi tên) nếu cùng changeset có `D` của đường dẫn nguồn, ngược lại là `C` (sao chép). Dòng `D` tương ứng bị ẩn | `app/helpers/repositories_helper.rb:54-69` |
| BR-SCM-115 | Danh sách file thay đổi chỉ hiện với người có `browse_repository` | `app/views/repositories/_changeset.html.erb:44` |

### 4.11 Thống kê

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-120 | `commits_per_month`: 12 tháng gần nhất tính cả tháng hiện tại; trả nhãn tháng, số commit và số file thay đổi, xếp từ cũ đến mới | `app/controllers/repositories_controller.rb:391-419` |
| BR-SCM-121 | `commits_per_author`: gộp theo user đã ánh xạ, hoặc theo chuỗi committer nếu chưa ánh xạ. Luôn trả ít nhất 10 phần tử (độn chuỗi rỗng và 0). Phần `<email>` bị bỏ khỏi nhãn | `app/controllers/repositories_controller.rb:421-444`, `app/models/repository.rb:456-480` |
| BR-SCM-122 | Dữ liệu biểu đồ là JSON `{labels, commits, changes}`. Loại biểu đồ khác: 404 | `app/controllers/repositories_controller.rb:311-324` |

### 4.12 Web service `sys`

Dành cho script quản trị, không dùng tài khoản người dùng.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-130 | Mọi lời gọi cần `setting.sys_api_enabled` bật và tham số `key` bằng `setting.sys_api_key` (so sánh thời gian hằng). Sai: 403, văn bản "Access denied. Repository management WS is disabled or key is invalid." | `app/controllers/sys_controller.rb:84-90` |
| BR-SCM-131 | **[QUIRK]** Nếu bật web service mà `sys_api_key` để rỗng thì request không có `key` vẫn được chấp nhận. Bản mới nên bắt buộc key khác rỗng | `app/controllers/sys_controller.rb:86`; chạy thử |
| BR-SCM-132 | `GET /sys/projects`: dự án active có module `repository`, xếp theo identifier. Mỗi phần tử: `id`, `identifier`, `name`, `is_public`, `status`, và `repository {id, url}` (repository mặc định) nếu có | `app/controllers/sys_controller.rb:28-35` |
| BR-SCM-133 | `POST /sys/projects/:id/repository` với `vendor`, `repository[url]`: 201 và `{"repository-<loại>": {id, url}}`. Dự án đã có repository mặc định: 409. Loại không bật hoặc dữ liệu không hợp lệ: 422, không kèm chi tiết. Dự án không tồn tại: 404 | `app/controllers/sys_controller.rb:37-54` |
| BR-SCM-134 | `GET` hoặc `POST /sys/fetch_changesets`, tham số `id` tùy chọn (id hoặc identifier của dự án): 200 khi xong; 404 nếu dự án không tồn tại, không active hoặc không bật module | `app/controllers/sys_controller.rb:56-80`, `config/routes.rb:434-436` |

### 4.13 Công cụ đi kèm

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-SCM-140 | `reposman.rb` đọc `GET /sys/projects`, với mỗi dự án có identifier khớp `^[a-z0-9\-_]+$` thì bảo đảm tồn tại thư mục `<svn-dir>/<identifier>` | `extra/svn/reposman.rb:174-227` |
| BR-SCM-141 | Thư mục đã có: nếu quyền "người khác đọc được" không khớp `is_public`, hoặc chủ sở hữu sai, thì đặt lại chủ sở hữu và mode `0775` (công khai) hoặc `0770` (riêng tư) | `extra/svn/reposman.rb:189-248` |
| BR-SCM-142 | Thư mục chưa có: bỏ qua nếu dự án đã khai báo repository, trừ khi có `--force`. Ngược lại tạo kho (Subversion hoặc Git bare có sẵn; loại khác phải truyền `--command`), rồi đăng ký vào hệ thống qua BR-SCM-133 nếu có `--url`, với url = `<url>/<identifier>` | `extra/svn/reposman.rb:136-143,250-288` |
| BR-SCM-143 | `Redmine.pm` là module xác thực Apache cho truy cập kho qua HTTP, đọc thẳng database. Dự án được xác định từ đoạn đầu của đường dẫn, cắt tại `/` hoặc `.`: `/svn/foo.extra` dùng quyền của dự án `foo` | `extra/svn/Redmine.pm:543-552` |
| BR-SCM-144 | Thao tác đọc: method `GET`, `HEAD`, `PROPFIND`, `REPORT`, `OPTIONS`. Khi bật `RedmineGitSmartHttp`: mọi request là đọc, trừ request tới `git-receive-pack` | `extra/svn/Redmine.pm:306-322` |
| BR-SCM-145 | Đọc ẩn danh được phép khi: `login_required` tắt, dự án công khai và chưa archive, module `repository` bật, và vai trò Anonymous (hoặc vai trò của nhóm Anonymous trong dự án) có `browse_repository` | `extra/svn/Redmine.pm:325-441` |
| BR-SCM-146 | User đăng nhập: phải active. Đọc cần `browse_repository` **hoặc** `commit_access`; ghi cần `commit_access`. Vai trò lấy từ membership; với dự án công khai, thêm vai trò Non-member | `extra/svn/Redmine.pm:240-262,457-540` |
| BR-SCM-147 | Dự án archive (status 9): cấm mọi thao tác. Dự án không active (đóng): cấm ghi | `extra/svn/Redmine.pm:481` |
| BR-SCM-148 | Mật khẩu kiểm tra bằng hash trong database hoặc LDAP. **Không** xét 2FA, không chấp nhận API key, và admin **không** được miễn kiểm tra quyền | `extra/svn/Redmine.pm:457-540` |
| BR-SCM-149 | `commit_access` không được dùng ở đâu trong ứng dụng web; nó chỉ có ý nghĩa với công cụ ngoài như `Redmine.pm` | `lib/redmine/preparation.rb:144` |

## 5. Thuật toán

### 5.1 Giao diện adapter SCM

Mỗi loại SCM cần một adapter cài đặt giao diện dưới đây. Phần còn lại của hệ thống chỉ gọi qua giao diện này. Nguồn: `lib/redmine/scm/adapters/abstract_adapter.rb:67-190,305-444`.

| Thao tác | Đầu vào | Đầu ra | Không tìm thấy |
|---|---|---|---|
| `info` | | `Info {root_url, lastrev}` | `null` |
| `entries(path, rev, options)` | đường dẫn, revision; `report_last_commit` (Git) | danh sách `Entry`, thư mục trước | `null` |
| `entry(path, rev)` | | `Entry`; đường dẫn rỗng là gốc, kiểu `dir`. Mặc định: tìm trong `entries` của thư mục cha | `null` |
| `branches`, `tags` | | danh sách tên; branch của Git kèm `scmid` và cờ mặc định | `null` hoặc rỗng |
| `default_branch` | | tên branch | `null` |
| `properties(path, rev)` | | map tên → giá trị (chỉ Subversion) | `null` |
| `revisions(path, from, to, options)` | `limit`, `reverse`, `includes`, `excludes`, `with_paths` tùy loại | danh sách `Revision` | rỗng hoặc `null` |
| `diff(path, rev, rev_to)` | `rev_to` rỗng: so với revision cha | danh sách dòng unified diff | `null` |
| `cat(path, rev)` | | nội dung nhị phân | `null` |
| `annotate(path, rev)` | | `Annotate {lines[], revisions[], previous_annotations[]}` | `null` |
| `valid_name?(name)` | | đúng/sai. Mặc định: chỉ gồm chữ số | |

```text
Entry      = { name, path, kind: "file"|"dir", size|null, lastrev: Revision|null }
Revision   = { identifier, scmid, name, author, time, message,
               paths: [{ action, path, from_path, from_revision, revision, branch }],
               parents: [scmid] }
```

Lỗi:

| Lỗi | Khi nào | Xử lý |
|---|---|---|
| `ScmCommandAborted` | Lệnh chạy được nhưng thoát với mã khác 0 | Adapter thường bắt và trả `null`: hiểu là "không tìm thấy" |
| `CommandFailed` | Không chạy được lệnh, hoặc lỗi đọc file | Lan ra ngoài: trang web trả 500 (BR-SCM-104), rake ghi log (BR-SCM-053) |

Yêu cầu an toàn: mọi tham số từ người dùng phải được escape khi gọi lệnh ngoài; tên revision phải qua `valid_name?`; mật khẩu trong log phải được che (`--password xxxx`); Mercurial từ chối tham số trông như tùy chọn toàn cục (`--config`, `--cwd`, `-R`, `--debugger`…) (`lib/redmine/scm/adapters/mercurial_adapter.rb:329-345`). `stderr` của lệnh ghi vào file `scm_stderr_log_file` nếu cấu hình.

Lệnh được gọi cho từng loại (tham khảo khi cài đặt lại):

| Loại | Lệnh |
|---|---|
| Git | Tiền tố `git --git-dir <url> -c core.quotepath=false -c log.decorate=no`. `branch --no-color --verbose --no-abbrev`; `tag`; `ls-tree -l <rev>:<path>`; `log --no-color --encoding=UTF-8 --date=iso --pretty=fuller --no-merges -n 1 <rev> -- <path>` (commit cuối của file); `log --raw --date=iso --pretty=fuller --parents --stdin [--reverse] [-n N]` với danh sách include và `^exclude` đưa qua stdin; `diff <rev_to> <rev>` hoặc `show <rev>`; `blame --encoding=UTF-8 -p <rev> -- <path>`; `show <rev>:<path>`; `show-ref --heads --tags --quiet -- <tên>` |
| Subversion | `info --xml`; `list --xml`; `proplist --verbose --xml`; `log --xml -r A:B [--verbose] [--limit N]`; `diff -r A:B`; `cat`; `blame`. Luôn kèm `--no-auth-cache --non-interactive`, và `--username`, `--password` nếu có |
| Mercurial | Qua extension `redminehelper.py`: `rhsummary`, `rhmanifest`, `rhlog`, `rhdiff`, `rhcat`, `rhannotate`; và `log --debug -C --style <template>` |
| CVS | `cvs -d <root_url>`: `-q rls -e`; `-q rlog -d <từ ngày>`; `rdiff -u`; `-q co -p`; `rannotate` |
| Bazaar | `revno`; `ls -v --show-ids -r<rev>`; `log -v --show-ids -r<A>..<B>`; `diff`; `cat`; `annotate -q --all` |
| Filesystem | Không gọi lệnh; đọc trực tiếp hệ thống file |

### 5.2 Xử lý commit message

Nguồn: `app/models/changeset.rb:124-324`.

```text
function scanComment(changeset):
    if blank(changeset.comments): return

    refKeywords = split(lower(setting.commit_ref_keywords), ",") đã trim
    anyMode     = refKeywords có "*"; bỏ "*" khỏi refKeywords
    rules       = normalizedRules(setting.commit_update_keywords)
    fixKeywords = mọi từ khóa trong rules
    KW          = refKeywords + fixKeywords

    # Một "nhóm" có dạng, không phân biệt hoa thường:
    #   ranh giới trước : đầu dòng | khoảng trắng | "(" | "[" | "," | "-"
    #   từ khóa (tùy chọn): một phần tử của KW, theo sau bởi ít nhất một
    #                       ký tự khoảng trắng hoặc ":"
    #   danh sách       : ITEM ( [khoảng trắng , ; &]+ ITEM )*
    #   ITEM            : "#" số ( khoảng trắng+ "@" THỜI_GIAN )?
    #   ranh giới sau   : dấu câu | khoảng trắng | "<" | cuối dòng
    referenced = []
    for group in findAll(changeset.comments):
        action = lower(group.keyword) hoặc ""
        if action == "" and not anyMode: continue
        for item in group.items:
            issue = findReferencedIssue(item.id)                 # BR-SCM-070
            if issue == null: continue
            if linkedToSameCommit(issue, changeset): continue    # BR-SCM-072
            referenced.add(issue)
            isOld = repository.created_on != null
                    and changeset.committed_on < repository.created_on
            if not isOld:
                if action in fixKeywords: fixIssue(issue, action)
                if item.time != null and setting.commit_logtime_enabled:
                    logTime(issue, item.time)
    if referenced không rỗng:
        changeset.issues = unique(referenced)

function normalizedRules(raw):
    for rule in raw:
        bỏ các khóa có giá trị rỗng
        rule.keywords = split(lower(rule.keywords), ","), trim, bỏ phần tử rỗng
        bỏ rule nếu keywords rỗng

function fixIssue(issue, action):
    actingUser = changeset.user ?? Anonymous
    issue.reload()                      # có thể vừa bị đổi bởi issue khác, ví dụ duplicate
    if issue.closed: return
    if not issue.visibleTo(actingUser): log.info(...); return
    issue.startJournal(actingUser, "Applied in changeset " + textTag + ".")
    rule = rule đầu tiên có action trong keywords
           và (if_tracker_id == null hoặc if_tracker_id == issue.tracker_id)
    if rule != null:
        issue.assignAs(actingUser, rule.status_id, rule.done_ratio)  # theo permission + workflow
        ghi log các thuộc tính không áp dụng được
    gọi hook cho plugin
    if issue.hasChanges:
        if not issue.save(): log.warn(...)
    else: hủy journal

function logTime(issue, hours):
    actingUser = changeset.user ?? Anonymous
    if not issue.visibleTo(actingUser): log.info(...); return
    entry = new TimeEntry(author = actingUser)
    entry.assignAs(actingUser, user_id = changeset.user_id, hours, issue,
                   project = issue.project, spent_on = changeset.commit_date,
                   comments = "Applied in changeset " + textTag + ".")
    activity = issue.project.commitLogtimeActivity()       # BR-SCM-080
    if activity != null: entry.activity = activity
    if not entry.save(): log.warn(...)
```

Bảng kiểm chứng, chạy thật với `commit_ref_keywords` = `refs,references,IssueID` và rule `fixes` → đóng issue:

| Message | Kết quả |
|---|---|
| `refs #2, #3 and #1` | Liên kết 2, 3. Không có 1, vì "and" ngắt danh sách |
| `refs #2,#3;#4 & #5` | Liên kết cả bốn |
| `Fixes: #2 #3` | Đóng cả hai |
| `refs #2 fixes #3` | Liên kết 2 và 3; chỉ đóng 3 |
| `closes, fixes #3` | Đóng 3 |
| `(refs #3)`, `refs #3.`, `refs:#3`, `refs` + xuống dòng + `#3` | Liên kết 3 |
| `fixes#3`, `refs #3x`, `xfixes #3`, `fixes ##3`, `refs [#3]` | Không có gì |
| `#3 alone` | Không có gì; với `*` thì liên kết 3 |
| `(#3)`, `[#3]` với `*` | Liên kết 3 |
| `foo#3` với `*` | Không có gì |
| `refs #99999` (không tồn tại) | Không có gì, không lỗi |

### 5.3 Cú pháp thời gian trong commit

Đặt sau mã issue, cách bằng ít nhất một khoảng trắng: `refs #3 @2h30`.

| Dạng | Ví dụ | Giờ |
|---|---|---|
| Giờ và phút | `@2h30`, `@2h30m`, `@1h30min` | 2.5; 2.5; 1.5 |
| Chỉ giờ | `@2h`, `@2hour`, `@2hours` | 2 |
| Chỉ phút | `@15m`, `@90min` | 0.25; 1.5 |
| `giờ:phút` | `@1:15` | 1.25 |
| Thập phân | `@1.5`, `@1,5`, `@0.5h` | 1.5; 1.5; 0.5 |
| Số trần | `@2` | 2 |

- `refs #2 @1 #3 @2h` ghi 1 giờ cho issue 2 và 2 giờ cho issue 3.
- `refs #3 @2h, #2` ghi 2 giờ cho issue 3, chỉ liên kết issue 2.
- `refs #3@2` (thiếu khoảng trắng) liên kết issue 3 nhưng không ghi giờ.
- `refs #3 @0` ghi time entry 0 giờ nếu cấu hình cho phép giờ bằng 0.

### 5.4 Đồng bộ changeset

**Git** (`app/models/repository/git.rb:132-236`):

```text
function fetchGit(repo):
    branches = scm.branches()
    if branches rỗng: return
    newHeads = [b.scmid for b in branches]
    oldHeads = repo.extra_info.heads ?? last_scmid của extra_info.branches (dữ liệu cũ) ?? []
    if sort(oldHeads) == sort(newHeads): return            # không có gì mới
    if repo chưa có changeset:                 extra_info.db_consistent.ordering = 1
    elif chưa có khóa db_consistent.ordering:  extra_info.db_consistent.ordering = 0

    revs = scm.revisions(includes = newHeads, excludes = oldHeads, reverse = true)
    if revs rỗng: return                                    # heads KHÔNG được cập nhật
    bỏ khỏi revs các scmid đã có trong DB (hỏi theo lô 100)
    for rev in revs:                                        # từ cũ đến mới
        transaction:
            tạo changeset(revision = scmid = hash, committer = rev.author cắt 255,
                          committed_on = rev.time, comments = rev.message,
                          parents = các cha đã có trong DB)
            tạo change cho từng file
    extra_info.heads = newHeads; lưu repository (bỏ qua validate)
```

Nếu quá trình dừng giữa chừng, `heads` chưa cập nhật nên lần sau chạy lại từ đầu; bước lọc theo `scmid` ngăn tạo trùng.

**Các loại đánh số tuần tự** (`subversion.rb:57-93`, `mercurial.rb:199-228`, `bazaar.rb:89-126`):

```text
function fetchSequential(repo):
    info = scm.info(); if info == null: return
    last    = revision của changeset mới nhất trong DB
              ?? (Mercurial: -1, loại khác: 0)
    current = info.lastrev
    if last >= current: return
    for [from..to] in chia(last + 1 .. current, lô = Mercurial ? 100 : 200):
        for rev in scm.revisions(from..to) từ cũ đến mới:
            tạo changeset và change
```

**CVS** (`cvs.rb:128-204`). CVS không có khái niệm commit, chỉ có revision theo file, nên changeset được suy ra:

```text
function fetchCvs(repo):
    since = committed_on của changeset mới nhất ?? null
    transaction:
        for r in scm.revisions(since):                      # mỗi r là một file, một revision
            if đã có change với (path, revision): continue
            cs = changeset có cùng committer, cùng comments,
                 committed_on trong khoảng r.time ± 10 giây
            if cs == null:
                cs = tạo changeset(revision = "tmp" + n,
                                   scmid = r.branch + "-" + utc(r.time, "YYYYMMDD-HHMMSS"))
            action = "A" nếu trạng thái Exp và revision 1.1
                     "D" nếu trạng thái dead
                     "M" còn lại
            tạo change(cs, action, path, revision, branch)
        đánh số lại các changeset "tmp*" theo (committed_on, id), tiếp nối số lớn nhất hiện có
```

Lưu ý: commit message được quét ngay khi tạo changeset CVS, lúc `revision` còn là `tmpN`. `text_tag` dùng `scmid` nên ghi chú trong issue vẫn đúng.

### 5.5 Tìm changeset theo tên

| Loại | Thuật toán | Nguồn |
|---|---|---|
| Subversion, CVS, Bazaar | Toàn chữ số: khớp đúng `revision`. Khác: `revision` bắt đầu bằng chuỗi đó | `app/models/repository.rb:247-256` |
| Git | Khớp đúng `revision`; nếu không có thì `scmid` bắt đầu bằng chuỗi đó | `app/models/repository/git.rb:92-97` |
| Mercurial | Có ký tự khác số, hoặc dài hơn 8: khớp đúng `scmid`. Ngược lại: khớp đúng `revision`. Không có: `scmid` bắt đầu bằng chuỗi đó | `app/models/repository/mercurial.rb:101-113` |

Tên rỗng trả `null`. Tên branch, tag của Git **không** tìm ra changeset qua hàm này; trang duyệt vẫn hiển thị nội dung vì SCM hiểu tên branch.

### 5.6 Revision gần nhất của một đường dẫn

| Loại | Cách lấy |
|---|---|
| Git | Hỏi SCM `limit` revision gần nhất của đường dẫn tại `rev`, rồi lấy changeset tương ứng trong DB. Changeset chưa đồng bộ không xuất hiện |
| Subversion | Như trên, dùng revision từ `svn log` (`subversion.rb:42-51`) |
| Mercurial | Từ DB. `rev` là branch: chỉ các node trong branch đó; ngược lại: changeset có id ≤ changeset của `rev`. Có đường dẫn: khớp đúng hoặc là thư mục cha của file |
| CVS, Bazaar | Từ DB: khớp đúng `changes.path`, nên thư mục không có lịch sử |

### 5.7 Trước và sau

Revision trước: `committed_on` nhỏ hơn, hoặc bằng nhau và id nhỏ hơn; lấy cái lớn nhất. Revision sau: ngược lại. Mercurial chỉ xét id. Nguồn: `app/models/repository.rb:262-290`.

## 6. Luồng xử lý

### 6.1 Đồng bộ changeset

```mermaid
flowchart TD
    A1["Mở trang gốc repository"] --> B1{"autofetch_changesets bật<br/>và dự án active?"}
    A2["Bấm Fetch commits"] --> B2{"autofetch tắt, dự án active,<br/>có manage_repository?"}
    A3["sys/fetch_changesets"] --> B3{"sys_api_enabled và key đúng?"}
    A4["Tác vụ định kỳ"] --> C["Duyệt dự án active<br/>có module repository"]
    B3 -- Có --> C
    B3 -- Không --> X3["403"]
    C --> D{"Loại SCM đang bật?"}
    D -- Không --> S["Bỏ qua repository"]
    B1 -- Có --> E["Hỏi SCM: có revision mới?"]
    B1 -- Không --> Z["Hiển thị dữ liệu đã có"]
    B2 -- Có --> E
    B2 -- Không --> Z
    D -- Có --> E
    E -- Không --> Z
    E -- "CommandFailed" --> F["Web, sys: 500<br/>Tác vụ: ghi log, sang repo khác"]
    E -- Có --> G["Lấy revision mới,<br/>từ cũ đến mới"]
    G --> H["Chuẩn hóa UTF-8,<br/>ánh xạ committer"]
    H --> I["Lưu changeset"]
    I --> J["Quét commit message (6.2)"]
    J --> K["Lưu các change"]
    K --> L{"Còn revision?"}
    L -- Có --> H
    L -- Không --> M["Git: lưu heads mới"]
    M --> Z
```

### 6.2 Xử lý commit message

```mermaid
flowchart TD
    A["Changeset vừa tạo"] --> B{"Có message?"}
    B -- Không --> Z["Kết thúc"]
    B -- Có --> C["Tìm nhóm từ khóa + danh sách issue"]
    C --> D{"Có từ khóa, hoặc<br/>commit_ref_keywords có dấu *?"}
    D -- Không --> N["Nhóm hoặc issue kế tiếp"]
    D -- Có --> E{"Issue tồn tại và thuộc phạm vi<br/>dự án, hoặc cho phép cross project?"}
    E -- Không --> N
    E -- Có --> F{"Đã liên kết cùng commit<br/>ở repo cùng kho?"}
    F -- Có --> N
    F -- Không --> G["Ghi nhận liên kết"]
    G --> H{"committed_on cũ hơn<br/>created_on của repo?"}
    H -- Có --> N
    H -- Không --> I{"Là từ khóa fix?"}
    I -- Có --> J["Sửa issue (6.3)"]
    I -- Không --> K
    J --> K{"Có @thời gian và<br/>commit_logtime_enabled?"}
    K -- Không --> N
    K -- Có --> L["Tạo time entry với quyền<br/>của committer; lỗi chỉ ghi log"]
    L --> N
    N -- "còn" --> D
    N -- "hết" --> P["Thay tập issue liên quan<br/>nếu tìm được ít nhất một"]
    P --> Z
```

### 6.3 Sửa issue bằng từ khóa fix

```mermaid
flowchart TD
    A["Từ khóa fix + issue"] --> B{"Issue đã đóng?"}
    B -- Có --> Z["Không sửa"]
    B -- Không --> C["Người thực hiện =<br/>user ánh xạ hoặc Anonymous"]
    C --> D{"Thấy được issue?"}
    D -- Không --> Y["Ghi log, không sửa"]
    D -- Có --> E{"Có rule khớp từ khóa<br/>và tracker?"}
    E -- Không --> Z
    E -- Có --> F["Gán status_id, done_ratio<br/>theo permission và workflow"]
    F --> G{"Có gì thay đổi?"}
    G -- Không --> Z
    G -- Có --> H{"Lưu được?"}
    H -- Không --> Y2["Ghi log cảnh báo"]
    H -- Có --> I["Journal 'Applied in changeset ...'<br/>và thông báo như sửa tay"]
```

### 6.4 Duyệt kho

```mermaid
flowchart TD
    A["Request trang repository"] --> B{"Dự án, repository tồn tại<br/>và loại SCM bật?"}
    B -- Không --> E404["404"]
    B -- Có --> C{"rev, rev_to hợp lệ?"}
    C -- Không --> NF["404 không tìm thấy<br/>entry hoặc revision"]
    C -- Có --> D{"Có permission cho action?"}
    D -- "Không, chưa đăng nhập" --> L["Chuyển tới đăng nhập"]
    D -- "Không, đã đăng nhập" --> E403["403"]
    D -- Có --> F{"Action"}
    F -- show --> G["Đồng bộ nếu cần (6.1)"]
    G --> H["Danh sách file nếu có browse_repository<br/>Revision nếu có view_changesets"]
    F -- entry --> I{"Thư mục?"}
    I -- Có --> G
    I -- Không --> J{"Văn bản và không vượt<br/>file_max_size_displayed?"}
    J -- Có --> K["Hiện nội dung"]
    J -- Không --> M["Chỉ hiện link tải"]
    F -- "raw" --> O["Tải file; PDF mở trực tiếp"]
    F -- "annotate, diff, changes" --> P["Gọi SCM, áp giới hạn dòng"]
    F -- "Lệnh SCM lỗi" --> Q["500 kèm thông báo lỗi SCM"]
```

Thứ tự kiểm tra quan trọng: repository và `rev` được kiểm tra **trước** permission, nên người không có quyền vẫn phân biệt được 404 với 403. Dự án đã archive cho kết quả 403 (xem [01-authorization.md](01-authorization.md)).

### 6.5 Đồng bộ qua `sys` từ hook của kho

```mermaid
sequenceDiagram
    actor Dev as Lập trình viên
    participant SCM as Kho mã nguồn
    participant Sys as sys/fetch_changesets
    participant DB as Database
    Dev->>SCM: push / commit
    SCM->>Sys: GET ?key=K&id=demo (post-receive hook)
    alt sys tắt hoặc key sai
        Sys-->>SCM: 403
    else dự án không tồn tại, không active hoặc thiếu module
        Sys-->>SCM: 404
    else hợp lệ
        loop mỗi repository của dự án có loại đang bật
            Sys->>SCM: hỏi revision mới
            SCM-->>Sys: danh sách revision
            Sys->>DB: lưu changeset, change
            Sys->>DB: liên kết và sửa issue, ghi time entry
        end
        Sys-->>SCM: 200, body rỗng
    end
```

### 6.6 Tạo kho tự động bằng `reposman.rb`

```mermaid
sequenceDiagram
    participant R as reposman.rb (cron)
    participant S as Web service sys
    participant FS as Hệ thống file
    R->>S: GET /sys/projects.json?key=K
    S-->>R: dự án active có module repository
    loop mỗi dự án
        alt thư mục đã có
            R->>FS: sửa owner và mode nếu lệch is_public
        else chưa có, và chưa khai báo repository (hoặc --force)
            R->>FS: tạo kho (svnadmin create / git init --bare / --command)
            opt có --url
                R->>S: POST /sys/projects/ID/repository.json
                S-->>R: 201, 409 hoặc 422
            end
        else đã khai báo repository
            R->>R: bỏ qua
        end
    end
```

## 7. Tác động phụ và xóa dây chuyền

| Sự kiện | Tác động |
|---|---|
| Xóa repository | Xóa vĩnh viễn, không qua callback: `changes`, `changesets_issues`, dòng `changeset_parents` có `changeset_id` thuộc repository, `changesets`. Kho thật không bị đụng tới (`app/models/repository.rb:40,542-552`) |
| Xóa repository | Issue, journal và time entry đã sinh từ commit **được giữ lại**. Link `commit:…` trong ghi chú cũ sẽ không còn trỏ tới đâu |
| Xóa repository mặc định | Không có repository nào được chọn thay (BR-SCM-028) |
| Xóa dự án | Xóa mọi repository của dự án (`app/models/project.rb:55`) |
| Xóa user | `changesets.user_id` thành `null`; xem [02-accounts.md](02-accounts.md) |
| Xóa issue | Liên kết trong `changesets_issues` bị xóa; changeset giữ nguyên |
| Đổi `commit_ref_keywords` hoặc `commit_update_keywords` | Chỉ áp dụng cho commit đồng bộ sau đó, trừ khi quét lại thủ công (BR-SCM-085) |
| Đồng bộ commit có từ khóa fix | Sửa issue, tạo journal, gửi email và webhook như sửa tay; xem [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md). Đóng issue kéo theo đóng các issue trùng (duplicate); xem [04-issues.md](04-issues.md) |
| Gọi "xóa changeset để đồng bộ lại" | Git: xóa `heads` nhưng giữ tùy chọn `report_last_commit` (`app/models/repository/git.rb:245-258`) |

**[QUIRK]** Xóa repository chỉ dọn `changeset_parents` theo cột `changeset_id`. Vì cha và con luôn cùng repository nên thực tế không để lại dòng mồ côi.

## 8. Setting và permission liên quan

| Setting | Mặc định | Dùng cho |
|---|---|---|
| `enabled_scm` | mọi loại trừ Filesystem | BR-SCM-003 |
| `autofetch_changesets` | bật | BR-SCM-050 |
| `sys_api_enabled`, `sys_api_key` | tắt, rỗng | BR-SCM-130 |
| `commit_ref_keywords` | `refs,references,IssueID` | BR-SCM-066 |
| `commit_update_keywords` | `[]`. Mỗi phần tử: `{keywords, if_tracker_id, status_id, done_ratio}` | BR-SCM-067, 075 |
| `commit_cross_project_ref` | tắt | BR-SCM-070 |
| `commit_logtime_enabled`, `commit_logtime_activity_id` | tắt, 0 | BR-SCM-078, 080 |
| `commit_logs_formatting` | bật | BR-SCM-099 |
| `repository_log_display_limit` | 100 | BR-SCM-106 |
| `file_max_size_displayed` | 512 (KB) | BR-SCM-108, 111 |
| `diff_max_lines_displayed` | 1500 | BR-SCM-112 |
| `repositories_encodings` | rỗng | Danh sách bảng mã thử lần lượt khi chuyển nội dung file sang UTF-8 để hiển thị |
| `default_language` | | Ngôn ngữ của ghi chú tự sinh |

Cấu hình file (không sửa được qua giao diện): `scm_*_command`, `scm_*_path_regexp`, `scm_*_path_info` (câu hướng dẫn hiện cạnh ô URL), `scm_stderr_log_file` (`configuration.yml.example` (thư mục `config`) dòng 92-137), `database_cipher_key`.

| Permission | Yêu cầu là thành viên | Phạm vi |
|---|---|---|
| `view_changesets` | không | Danh sách và chi tiết revision; changeset trong issue, search, activity |
| `browse_repository` | không | Duyệt, tải, annotate, diff, thống kê |
| `commit_access` | không | Chỉ dùng bởi công cụ ngoài |
| `manage_related_issues` | không | Thêm/gỡ issue của revision |
| `manage_repository` | có | Khai báo, sửa, xóa, ánh xạ committer, đồng bộ tay |

## 9. Kịch bản nghiệm thu

**Khai báo**

1. Given chưa cấu hình `scm_git_path_regexp`, When quản trị viên bật Git và mở form tạo repository, Then Git không có trong danh sách, và request tạo với `repository_scm=Git` trả 404.
2. Given dự án đã có một repository không có identifier, When tạo thêm repository để trống identifier, Then báo lỗi "Identifier has already been taken".
3. When đặt identifier `123`, Then lỗi "Identifier is invalid". When đặt `browse`, Then lỗi "Identifier is reserved".
4. Given regexp `/srv/git/%project%(\..+)?` và dự án `foo`, When nhập url `/srv/git/foo.lib`, Then hợp lệ. When nhập `/srv/git/bar`, Then lỗi url không hợp lệ.
5. Given repository A là mặc định, When lưu repository B với `is_default`, Then A mất cờ mặc định.

**Đồng bộ**

6. Given Git có branch `main` và `dev`, When đồng bộ lần đầu, Then mọi commit của hai branch được nhập, mỗi commit một lần, commit merge có hai cha nếu cả hai cha đã được nhập trước.
7. Given đã đồng bộ, When đồng bộ lại mà heads không đổi, Then không có lệnh đọc log nào chạy và dữ liệu không đổi.
8. Given lịch sử bị force push, When đồng bộ, Then commit mới được thêm và commit cũ vẫn còn trong hệ thống.
9. Given hai repository, kho thứ nhất lỗi, When chạy tác vụ `redmine:fetch_changesets`, Then kho thứ hai vẫn được đồng bộ.

**Commit message** (rule: `fixes` → status Closed, done 100; committer ánh xạ tới Manager)

10. When commit `fixes #3 @1:15 done`, Then issue 3 đóng, `done_ratio` 100, có journal của committer "Applied in changeset commit:….", và một time entry 1,25 giờ.
11. When committer không ánh xạ được, và Anonymous không có quyền sửa issue, commit `fixes #3 @1h`, Then changeset vẫn liên kết issue 3, nhưng issue không đổi và không có time entry.
12. Given repository khai báo ngày 1/6, When nhập commit ngày 1/5 `fixes #3 @2h`, Then chỉ có liên kết.
13. Given issue ở dự án không liên quan và `commit_cross_project_ref` tắt, When commit `refs #9`, Then không có liên kết. When bật setting và commit mới, Then có liên kết.
14. Given hai rule cùng từ khóa `fixes`: rule 1 chỉ cho tracker Feature, rule 2 cho mọi tracker, When commit `fixes` một Bug, Then rule 2 được áp dụng.
15. Given `commit_logtime_activity_id` = 0 và không có activity mặc định, When commit `refs #3 @1h`, Then không có time entry, có dòng log cảnh báo, liên kết vẫn được tạo.
16. Given hai dự án cha con cùng khai báo một kho, When cả hai được đồng bộ, Then mỗi commit chỉ liên kết và ghi giờ một lần.

**Duyệt**

17. Given user chỉ có `view_changesets`, When mở trang repository, Then thấy danh sách revision nhưng không thấy danh sách file; mở `entry` trả 403.
18. Given file văn bản 600 KB và giới hạn 512 KB, When mở `entry`, Then không hiện nội dung, có link tải.
19. When mở `/projects/foo/repository/…?rev=--output=x`, Then 404, không có lệnh SCM nào nhận tham số đó.

**sys**

20. Given `sys_api_enabled` bật, key `k`, When gọi `/sys/fetch_changesets?key=x`, Then 403. When gọi với `key=k&id=không-có`, Then 404.
21. Given dự án đã có repository mặc định, When `POST /sys/projects/foo/repository`, Then 409.
