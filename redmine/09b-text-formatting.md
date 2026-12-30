# 09b. Định dạng văn bản, link và macro

Mã rule: `BR-CNT-5xx` trở đi. Quy ước chung xem [CONVENTIONS.md](CONVENTIONS.md). Phần wiki, forum, file đính kèm nằm ở [09-content-collaboration.md](09-content-collaboration.md).

## 1. Mục đích và phạm vi

Mọi trường văn bản dài (mô tả issue, ghi chú, wiki, news, comment, document, message, mô tả project, custom field có bật định dạng, commit message…) đi qua cùng một bộ hiển thị. Bộ này nhận văn bản nguồn và trả HTML an toàn, có link tới đối tượng Redmine, ảnh đính kèm, macro, mục lục và link sửa từng phần.

Nguyên tắc: luôn lưu **văn bản nguồn**, chỉ chuyển thành HTML khi hiển thị. Kết quả phụ thuộc **người xem**, vì link chỉ tạo cho đối tượng họ được xem. Vì vậy không được cache HTML cuối cùng dùng chung giữa các người dùng.

| Nội dung do file khác quản lý | File |
|---|---|
| Quyền xem từng loại đối tượng | [01-authorization.md](01-authorization.md) |
| Chuyển email HTML thành văn bản nguồn | [10-notifications-mail-webhooks.md](10-notifications-mail-webhooks.md) |
| Tham chiếu issue trong commit message (đổi trạng thái, ghi giờ) | [11-repositories.md](11-repositories.md) |

## 2. Đầu vào của bộ hiển thị

| Đầu vào | Ý nghĩa |
|---|---|
| `text` | Văn bản nguồn |
| `object`, `attribute` | Đối tượng chứa văn bản. Quyết định file đính kèm, khóa cache, ngữ cảnh macro |
| `project` | Project mặc định cho link theo tên. Thứ tự: truyền vào, project của trang, project của `object` |
| `attachments` | Danh sách file bổ sung (ví dụ file vừa tải lên trong preview) |
| `only_path` | `true` (mặc định): URL tương đối. `false`: URL tuyệt đối, dùng cho email, Atom, xuất HTML |
| `headings` | `false`: không tạo anchor và mục lục |
| `edit_section_links` | Bật link "sửa phần này" (chỉ wiki) |
| `wiki_links` | `local`: link thành `Title.html`. `anchor`: link thành `#Title` (xuất cả wiki trong một file) |
| `formatting` | `false`: chỉ escape văn bản, nhưng vẫn xử lý link và macro |

## 3. Luồng xử lý tổng thể

```mermaid
flowchart TD
    A["Văn bản nguồn"] --> B{"Rỗng?"}
    B -- có --> Z0["Trả chuỗi rỗng"]
    B -- không --> C["Thay macro đã biết bằng chỗ giữ {{macro(n)}}"]
    C --> D{"formatting = false?"}
    D -- có --> E["Escape HTML"]
    D -- không --> F{"Cache bật, văn bản dài hơn 2048 ký tự, đối tượng đã lưu?"}
    F -- có --> G{"Có trong cache?"}
    G -- có --> K
    G -- không --> H["Bộ định dạng: CommonMark, Textile hoặc chữ thuần"]
    F -- không --> H
    H --> I["Làm sạch HTML theo danh sách cho phép"]
    I --> J["Hậu xử lý: nút copy, tô màu mã, bảng sắp xếp, link ngoài, ảnh đính kèm, ảnh 2x"]
    J --> K["Duyệt HTML, tách phần trong và ngoài pre/code"]
    E --> K
    K --> L["Ngoài pre/code: link wiki, link Redmine, chạy macro"]
    K --> M["Trong pre/code: trả macro về nguyên văn"]
    L --> N["Chèn link sửa từng phần (nếu bật)"]
    M --> N
    N --> O["Gắn anchor cho heading"]
    O --> P["Thay {{toc}} bằng mục lục"]
    P --> Q["HTML hoàn chỉnh"]
```

Nguồn: `app/helpers/application_helper.rb:964`.

## 4. Business rule

### 4.1 Chung và cache

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-500 | Định dạng do setting `text_formatting` quyết định cho toàn hệ thống: `common_mark` (mặc định), `textile`, hoặc rỗng (chữ thuần). Đổi setting **không** chuyển đổi nội dung cũ. | `app/helpers/application_helper.rb:988`, `lib/redmine/wiki_formatting.rb:89` |
| BR-CNT-501 | Chữ thuần: escape HTML, tự tạo link URL và email, đổi đoạn và xuống dòng thành `<p>`, `<br>`. Vẫn có link Redmine và macro; không sửa được từng phần. | `lib/redmine/wiki_formatting.rb:123` |
| BR-CNT-502 | Cache chỉ dùng khi `cache_formatted_text` bật, văn bản dài hơn 2048 ký tự và đối tượng đã lưu. Khóa gồm định dạng, loại đối tượng, id, tên thuộc tính và MD5 của văn bản. | `lib/redmine/wiki_formatting.rb:91`, `:110` |
| BR-CNT-503 | Chỉ cache kết quả bước định dạng, làm sạch và hậu xử lý; link và macro luôn tính lại theo người xem. | `lib/redmine/wiki_formatting.rb:95`, `app/helpers/application_helper.rb:1002` |
| BR-CNT-504 | [QUIRK] URL ảnh đính kèm nằm trong phần được cache nhưng danh sách file và `only_path` không nằm trong khóa. Tải lên ảnh sau khi trang đã cache thì ảnh không hiện cho tới khi sửa văn bản (đã chạy thử); email có thể nhận URL tương đối. Bản làm lại nên đưa cả hai vào khóa, hoặc xử lý ảnh sau cache. | `lib/redmine/wiki_formatting.rb:112`, `lib/redmine/wiki_formatting/inline_attachments_scrubber.rb:57` |
| BR-CNT-505 | Xem trước (`/issues/preview`, `/news/preview`, `/preview/text`) dùng cùng bộ hiển thị. Đối tượng truyền vào chỉ được dùng khi người xem thấy được. File vừa tải lên (chưa lưu) cũng dùng được trong preview. | `app/controllers/previews_controller.rb:24` |

### 4.2 CommonMark

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-510 | Cú pháp nền là CommonMark, thêm: bảng, `~~gạch ngang~~`, tự tạo link, footnote `[^1]`, task list `- [ ]`, alert `> [!NOTE]`, nhấn mạnh thân thiện với chữ CJK. Không có shortcode emoji. | `lib/redmine/wiki_formatting/common_mark/formatter.rb:26` |
| BR-CNT-511 | Xuống dòng đơn thành `<br>` (cấu hình `common_mark_enable_hardbreaks`, mặc định bật). | `lib/redmine/wiki_formatting/common_mark/formatter.rb:46` |
| BR-CNT-512 | HTML viết trong Markdown được giữ rồi làm sạch theo 4.4. Các thẻ `title textarea style xmp iframe noembed noframes script plaintext` bị escape thành chữ. | `lib/redmine/wiki_formatting/common_mark/markdown_filter.rb:31` |
| BR-CNT-513 | Ký tự thoát bằng `\` chặn link Redmine: `\#123` và `\@user` hiện nguyên văn. | `lib/redmine/wiki_formatting/common_mark/formatter.rb:48` |
| BR-CNT-514 | Alert có 5 loại: `note`, `tip`, `warning`, `caution`, `important`. Mỗi loại có biểu tượng riêng; tiêu đề mặc định được dịch theo ngôn ngữ người xem, tiêu đề tự đặt giữ nguyên. | `lib/redmine/wiki_formatting/common_mark/alerts_icons_scrubber.rb:25` |
| BR-CNT-515 | Bỏ link `mailto:` do tự tạo nhầm: `@a@b.org` và `user:a@b.org` (là login), tên ảnh `x@2x.png`. | `lib/redmine/wiki_formatting/common_mark/fixup_auto_links_scrubber.rb:29` |

### 4.3 Textile

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-520 | Cú pháp Textile theo bảng ở 5.4. Xuống dòng đơn thành `<br>`. | `lib/redmine/wiki_formatting/textile/formatter.rb:78`, `:82` |
| BR-CNT-521 | HTML viết tay bị escape, trừ `pre`, `code`, `kbd`, `notextile`. Comment HTML bị xóa. | `lib/redmine/wiki_formatting/textile/redcloth3.rb:1214` |
| BR-CNT-522 | Class và id do người dùng đặt được thêm tiền tố `wiki-class-`, `wiki-id-` để không đụng class của giao diện. | `lib/redmine/wiki_formatting/textile/sanitization_filter.rb:25` |

### 4.4 Làm sạch HTML

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-530 | Chỉ giữ các thẻ trong danh sách cho phép (5.5). Thẻ khác bị bỏ nhưng giữ nội dung bên trong; riêng `script` bị bỏ cả nội dung. | `lib/redmine/wiki_formatting/sanitization_filter.rb:49` |
| BR-CNT-531 | Mọi thuộc tính sự kiện (`onclick`…) và thuộc tính ngoài danh sách bị bỏ. | `lib/redmine/wiki_formatting/sanitization_filter.rb:57` |
| BR-CNT-532 | `a[href]`: chấp nhận mọi scheme hợp lệ trừ `data`, `javascript`, `vbscript`; scheme viết sai dạng cũng bị từ chối. Vi phạm thì bỏ `href`, giữ chữ. | `lib/redmine/helpers/url.rb:40` |
| BR-CNT-533 | `img[src]`, `img[longdesc]`, `cite`: chỉ `http`, `https` hoặc đường dẫn tương đối. | `lib/redmine/wiki_formatting/sanitization_filter.rb:86` |
| BR-CNT-534 | `style` chỉ giữ: `color`, `width`/`height` (cả `min-`, `max-`), nhóm `border`, `background`, `padding`, `margin`, `font`, `text`, `float`, và `line-height`, `vertical-align`. | `lib/redmine/wiki_formatting/sanitization_filter.rb:42` |
| BR-CNT-535 | `li` ngoài danh sách và ô/dòng bảng ngoài `table` bị bỏ thẻ, giữ nội dung. | `lib/redmine/wiki_formatting/sanitization_filter.rb:96` |
| BR-CNT-536 | CommonMark chỉ giữ `class`/`id` do chính bộ định dạng sinh ra: `language-*` trên `code`, alert, task list, footnote. `input` chỉ giữ checkbox của task list. | `lib/redmine/wiki_formatting/common_mark/sanitization_filter.rb:27` |
| BR-CNT-537 | Textile chỉ giữ class `wiki-class-*`, `external`, `email`, `footnote` và id `wiki-id-*`, `fn<số>`. | `lib/redmine/wiki_formatting/textile/sanitization_filter.rb:25` |

### 4.5 Hậu xử lý

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-540 | Khối `<pre>` được bọc thêm nút sao chép. | `lib/redmine/wiki_formatting/copypre_scrubber.rb:10` |
| BR-CNT-541 | Khối mã có khai báo ngôn ngữ được tô màu bằng Rouge. Ngôn ngữ không hỗ trợ thì hiện chữ thường. Bí danh cho dữ liệu cũ: `delphi`→pascal, `cplusplus`→cpp, `ecmascript`/`ecma_script`/`java_script`→javascript, `xhtml`→html. | `lib/redmine/syntax_highlighting.rb:120` |
| BR-CNT-542 | Khối mã ngôn ngữ `mermaid` được trình duyệt vẽ thành sơ đồ, chỉ khi quản trị viên đã cài Mermaid.js bằng `redmine:mermaid:install`. Chưa cài hoặc sơ đồ lỗi thì hiện mã nguồn. Chạy với `securityLevel: strict`; tải về được PNG. | `lib/redmine/mermaid.rb:34`, `app/javascript/controllers/mermaid_controller.js:139` |
| BR-CNT-543 | `wiki_tablesort_enabled` bật (mặc định tắt): bảng có từ 3 dòng và dòng đầu có `th` thì sắp xếp được trên trình duyệt. | `lib/redmine/wiki_formatting/tablesort_scrubber.rb:10` |
| BR-CNT-544 | Link có scheme nhận class `external`, `mailto:` nhận `email`. Link ngoài có `target` được thêm `rel="noopener"`. | `lib/redmine/wiki_formatting/common_mark/external_links_scrubber.rb:28` |
| BR-CNT-545 | Ảnh có `src` chỉ là tên file (không có `/`), đuôi `avif bmp gif jpg jpeg jpe png webp`, được so với file đính kèm của đối tượng, không phân biệt hoa thường, lấy file mới nhất. Khớp thì `src` là URL tải file, thêm `loading="lazy"`; không khớp thì giữ nguyên. | `lib/redmine/wiki_formatting/inline_attachments_scrubber.rb:49` |
| BR-CNT-546 | Ảnh chưa có `alt` thì lấy mô tả của file (bỏ dấu `"`) làm `alt` và `title`. | `lib/redmine/wiki_formatting/inline_attachments_scrubber.rb:60` |
| BR-CNT-547 | Trong ghi chú (journal) dùng file đính kèm của issue. | `lib/redmine/wiki_formatting/inline_attachments_scrubber.rb:30` |
| BR-CNT-548 | Ảnh có tên kết thúc `@<n>x.<đuôi>` (`bmp gif jpg jpe jpeg png`) được thêm `srcset="<src> <n>x"`. | `lib/redmine/wiki_formatting/hires_images_scrubber.rb:23` |

### 4.6 Link wiki `[[...]]`

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-560 | Cú pháp: `[[Trang]]`, `[[Trang\|chữ hiện]]`, `[[Trang#mục]]`, `[[#mục]]`, `[[project:Trang]]`, `[[project:]]` (trang đầu). Thêm `!` phía trước để hiện nguyên văn, bỏ dấu `!`. | `app/helpers/application_helper.rb:1064` |
| BR-CNT-561 | `project` là identifier, không thấy thì so với tên project. | `app/helpers/application_helper.rb:1077` |
| BR-CNT-562 | Không tìm thấy project, project không có wiki, hoặc người xem không có `view_wiki_pages` ở đó → giữ nguyên văn `[[...]]`. | `app/helpers/application_helper.rb:1081` |
| BR-CNT-563 | Trang tìm theo BR-CNT-006 (gồm redirect). Trang chưa có vẫn tạo link, class `wiki-page new`. Nếu đang ở trang wiki cùng project thì thêm `?parent=<trang hiện tại>` để trang mới nhận trang cha. | `app/helpers/application_helper.rb:1089`, `:1104` |
| BR-CNT-564 | Link kèm `#mục` tới chính trang đang xem thì chỉ là `#mục`. | `app/helpers/application_helper.rb:1090` |
| BR-CNT-565 | Chữ hiện: phần sau `\|`; nếu không có thì là tên trang như đã gõ; với `[[project:]]` là phần `project`. | `app/helpers/application_helper.rb:1078`, `:1117` |
| BR-CNT-566 | Tên anchor: bỏ mọi ký tự không phải chữ (Unicode), số, `_`, `-`, khoảng trắng; rồi đổi mỗi cụm khoảng trắng (kèm các `-` theo sau) thành một `-`. Giữ hoa thường. | `app/helpers/application_helper.rb:1843` |

### 4.7 Link Redmine

Cú pháp chung: `[!][project:][loại](# | ## | : | r | @)<định danh>`. Bảng đầy đủ ở 5.2.

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-570 | Chỉ nhận diện khi đứng đầu dòng hoặc sau khoảng trắng, `(`, `,`, `-`, `[`, `>`; và kết thúc bằng khoảng trắng, `,`, `]`, `<`, hết dòng, hoặc dấu câu không dính chữ phía sau. Ví dụ `x#1` và `#1x` không phải link. | `app/helpers/application_helper.rb:1376` |
| BR-CNT-571 | Chữ nằm trong thẻ `<a>` hoặc trong `pre`/`code` không được xử lý. | `app/helpers/application_helper.rb:1192`, `:1021` |
| BR-CNT-572 | Dấu `!` phía trước: hiện nguyên văn, bỏ dấu `!`. | `app/helpers/application_helper.rb:1200`, `:1371` |
| BR-CNT-573 | Đối tượng không tồn tại hoặc người xem không được xem → giữ nguyên văn, không cho biết lý do. | `app/helpers/application_helper.rb:1371` |
| BR-CNT-574 | Link theo id (`#`) tìm trên toàn hệ thống, tiền tố `project:` không có tác dụng và bị mất khỏi chữ hiện: `pa:#1` hiện `#1`. | `app/helpers/application_helper.rb:1222` |
| BR-CNT-575 | Link theo tên (`:`) tìm trong project hiện tại, hoặc project có identifier ở tiền tố (phải nhìn thấy được). Tên có khoảng trắng phải đặt trong `"..."`. Tên phải khớp chính xác. | `app/helpers/application_helper.rb:1196`, `:1277` |
| BR-CNT-576 | Số issue có số 0 đứng đầu (`#0012`) không thành link. | `app/helpers/application_helper.rb:1226` |
| BR-CNT-577 | Link user và mention: login không phân biệt hoa thường, chỉ user người xem nhìn thấy. Người không phải admin không nhìn thấy user bị khóa hoặc chưa kích hoạt, nên `@login` của họ giữ nguyên văn; admin vẫn thấy link. | `app/helpers/application_helper.rb:1360`, `:1367`, `app/models/principal.rb:46` |
| BR-CNT-578 | Mention `@login` hiện `@<tên hiển thị>`, class `user-mention`; thêm `user-current` nếu là chính người xem, `user-mentionable` nếu người đó xem được đối tượng. | `app/helpers/application_helper.rb:83` |
| BR-CNT-579 | `attachment:` tìm trong file của đối tượng (journal: của issue) và danh sách file bổ sung, lấy file mới nhất cùng tên. | `app/helpers/application_helper.rb:1346` |
| BR-CNT-580 | `source:` và `export:` cần `browse_repository`, không kiểm tra đường dẫn có tồn tại hay không. `commit:` so phần đầu của mã commit. | `app/helpers/application_helper.rb:1309`, `:1329` |

### 4.8 Heading, mục lục, sửa từng phần

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-590 | Mỗi heading có anchor theo BR-CNT-566 và ký hiệu `¶` trỏ tới chính nó. Anchor trùng thì thêm `-2`, `-3`… | `app/helpers/application_helper.rb:1442` |
| BR-CNT-591 | `{{toc}}`, `{{<toc}}` (lề trái), `{{>toc}}` (lề phải) đứng riêng một đoạn được thay bằng mục lục gồm heading cấp 1 đến 4. | `app/helpers/application_helper.rb:1561` |
| BR-CNT-592 | [QUIRK] Trang không có heading nào thì `{{toc}}` hiện nguyên văn; chỉ có heading cấp 5, 6 thì biến mất. | `app/helpers/application_helper.rb:1014`, `:1569` |
| BR-CNT-593 | Số thứ tự phần đếm mọi heading từ 1. Heading đầu tiên không có link sửa. | `app/helpers/application_helper.rb:1417` |
| BR-CNT-594 | Một phần gồm heading và mọi nội dung tới trước heading kế tiếp có cấp bằng hoặc cao hơn. | `lib/redmine/wiki_formatting/section_helper.rb:60` |
| BR-CNT-595 | Heading do macro sinh ra (như `include`) không được đếm, trừ macro đánh dấu nội dung thuộc trang (`collapse`). | `app/helpers/application_helper.rb:1539` |
| BR-CNT-596 | Hash của phần là MD5 (hex) của văn bản phần đó sau khi bỏ khoảng trắng hai đầu. | `lib/redmine/wiki_formatting/section_helper.rb:23` |

### 4.9 Macro

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-CNT-600 | Cú pháp `{{tên}}`, `{{tên(tham số)}}`, hoặc có khối văn bản: xuống dòng ngay sau tên/tham số, và `}}` ở đầu một dòng mới. Tên không phân biệt hoa thường. | `app/helpers/application_helper.rb:1470` |
| BR-CNT-601 | Macro không tồn tại hiện nguyên văn. `!{{tên}}` hiện `{{tên}}`. | `app/helpers/application_helper.rb:1490`, `:1524` |
| BR-CNT-602 | Macro trong `pre`, `code` hoặc trong thuộc tính thẻ HTML không chạy, hiện nguyên văn. | `app/helpers/application_helper.rb:1032`, `:1509` |
| BR-CNT-603 | Tham số cách nhau bằng dấu phẩy ngoài `"..."`. Trong ngoặc kép, `""` là một dấu `"`. Các tham số `khóa=giá trị` phải đứng cuối; khóa lạ được coi là tham số thường. | `lib/redmine/wiki_formatting/macros.rb:57`, `:68` |
| BR-CNT-604 | Lỗi khi chạy macro hiện thành hộp lỗi tại chỗ (`error_can_not_execute_macro_html`), không làm hỏng trang. Đưa khối văn bản cho macro không nhận khối là lỗi. | `lib/redmine/wiki_formatting/macros.rb:44` |
| BR-CNT-605 | `child_pages([trang], depth=N, parent=1)`: cây trang con. Không có `trang` thì chỉ dùng được trong wiki. Trang không tồn tại hoặc không được xem → lỗi `error_page_not_found`. | `lib/redmine/wiki_formatting/macros.rb:224` |
| BR-CNT-606 | `recent_pages(days=7, limit=N, time=true, project=identifier, include_subprojects=true)`: trang sửa trong `days` ngày, mới nhất trước. Không đủ quyền → rỗng. Mặc định không giới hạn số trang. | `lib/redmine/wiki_formatting/macros.rb:250` |
| BR-CNT-607 | `include([project:]Trang)`: chèn nội dung trang, dùng file đính kèm của trang được chèn, heading không có anchor. Chèn vòng → lỗi `error_circular_inclusion`. | `lib/redmine/wiki_formatting/macros.rb:295` |
| BR-CNT-608 | `collapse([chữ mở], [chữ đóng])` kèm khối văn bản: khối ẩn, bấm để mở. Chỉ có chữ mở thì dùng cho cả hai. | `lib/redmine/wiki_formatting/macros.rb:319` |
| BR-CNT-609 | `thumbnail(file, size=200, title=...)`: ảnh thu nhỏ có link tới file. Thiếu tên, `size` không phải số, hoặc không thấy file → lỗi. | `lib/redmine/wiki_formatting/macros.rb:348` |
| BR-CNT-610 | `issue(id, project=, subject=, tracker=)` với `true`/`false`: link issue tùy chọn phần hiện. Không xem được → chữ `#id`. | `lib/redmine/wiki_formatting/macros.rb:384` |
| BR-CNT-611 | `macro_list` liệt kê macro và mô tả; `hello_world` là macro mẫu. Plugin đăng ký thêm được. | `lib/redmine/wiki_formatting/macros.rb:201`, `:210` |

## 5. Bảng tra cứu và thuật toán

### 5.1 Thứ tự tìm link trong một đoạn văn bản

```text
với mỗi đoạn HTML nằm ngoài pre/code:
    1. thay link wiki [[...]]
    2. thay link Redmine; bỏ qua mọi thứ nằm trong thẻ <a> (gồm cả link vừa tạo ở bước 1)
    3. chạy macro
với mỗi đoạn nằm trong pre/code: chỉ trả macro về nguyên văn
đóng các thẻ pre/code còn mở
```

### 5.2 Cú pháp link Redmine

Cột "Điều kiện" nêu quyền xem cần có. `P` là project hiện tại hoặc project ở tiền tố.

| Cú pháp | Trỏ tới | Chữ hiện | Điều kiện |
|---|---|---|---|
| `#12` | Issue 12 | `#12` | Issue nhìn thấy được |
| `##12` | Issue 12 | `<tracker> #12: <tiêu đề>` | Issue nhìn thấy được |
| `#12-3`, `#12#note-3` | Ghi chú 3 của issue 12 | Như đã gõ | Issue nhìn thấy được |
| `#note-3` | Ghi chú 3 trên trang hiện tại | `#note-3` | Không |
| `document#5`, `document:"Tên"` | Document | Tiêu đề | `view_documents` |
| `version#5`, `version:1.0` | Version | Tên | `view_issues` |
| `forum#5`, `forum:"Tên"` | Board | Tên | `view_messages` |
| `message#5` | Message | Tiêu đề, cắt ở 60 ký tự | `view_messages` |
| `news#5`, `news:"Tên"` | News | Tiêu đề | `view_news` |
| `project#5`, `project:ident`, `project:"Tên"` | Project | Tên | Project nhìn thấy được |
| `user#5`, `user:login` | User | Tên hiển thị | User nhìn thấy được |
| `@login` | User | `@<tên hiển thị>` | User nhìn thấy được |
| `attachment:file.zip` | File đính kèm | Tên file | File của chính đối tượng |
| `r52`, `repo\|r52` | Revision 52 của `P` | Như đã gõ | `view_changesets` |
| `commit:a85130f`, `commit:repo\|a851` | Commit của `P` | Mã đã gõ | `view_changesets` |
| `source:path`, `source:path@52`, `source:path#L120`, `source:path@52#L120` | File trong repository của `P` | Như đã gõ | `browse_repository` |
| `export:path` (cùng biến thể) | Tải file trong repository | Như đã gõ | `browse_repository` |

`repo|` là identifier của repository; không có thì dùng repository chính của project.

### 5.3 Phân tích tham số macro

```text
tham số thô "Foo, title=\"A, B\", size=300"
1. tách tại mỗi dấu phẩy có số dấu " phía sau là số chẵn; bỏ khoảng trắng quanh dấu phẩy
2. bỏ các phần rỗng ở cuối
3. phần nằm trọn trong "..." thì bỏ hai dấu ", rồi đổi "" thành "
4. từ phần cuối ngược lên: dạng khóa=giá trị và khóa thuộc macro -> là tùy chọn; dừng ở phần đầu tiên không khớp
kết quả: args = ["Foo"], options = {title: "A, B", size: "300"}
```

### 5.4 Cú pháp Textile

| Nhóm | Cú pháp |
|---|---|
| Trong dòng | `*đậm*`, `**b**`, `_nghiêng_`, `__i__`, `-xóa-`, `+thêm+`, `^trên^`, `~dưới~`, `??trích dẫn??`, `%span%`, `@mã@` |
| Khối | `h1.` … `h6.`, `p.`, `bq.`, `fn1.`, `> trích dẫn`, `---` |
| Danh sách | `*` và `#`, lặp ký tự để lồng cấp |
| Bảng | `\|_. tiêu đề\|ô\|`, gộp cột `\2.`, gộp dòng `/2.` |
| Link và ảnh | `"chữ(title)":url`, `!ảnh(alt)!`, `!ảnh!:link` |
| Thuộc tính | `(class#id)`, `{style}`, `[lang]`, căn lề `<` `>` `=` `<>` |
| Giữ nguyên văn | `<pre>`, `<code>`, `<notextile>`, `==...==` |
| Khác | Viết tắt `ABC(nghĩa đầy đủ)`, tham chiếu footnote `chữ[1]` |

### 5.5 Thẻ HTML cho phép

`h1 h2 h3 h4 h5 h6 br b i strong em a pre code img tt u div ins del sup sub p ol ul table thead tbody tfoot blockquote dl dt dd kbd q samp var hr ruby rt rp li tr td th s strike summary details caption figure figcaption abbr bdo cite dfn mark small span time wbr`. CommonMark thêm `input` (BR-CNT-536).

Thuộc tính cho mọi thẻ: danh sách đầy đủ ở `lib/redmine/wiki_formatting/sanitization_filter.rb:65` (gồm `align`, `alt`, `colspan`, `rowspan`, `height`, `width`, `lang`, `dir`, `start`, `style`, `target`, `title`, `aria-*` chọn lọc…).

### 5.6 Tách phần trong CommonMark

```text
index = 0, vùng = TRƯỚC, trongKhốiMã = false
duyệt văn bản theo từng khối:
    dòng rào ``` hoặc ~~~: bật trongKhốiMã; đang bật thì chỉ dòng rào không kèm ngôn ngữ mới tắt
    nếu không trongKhốiMã và là heading (# ... hoặc dòng chữ gạch dưới bằng === / ---):
        index += 1
        nếu vùng = TRƯỚC và index = phần cần lấy: vùng = PHẦN, cấp0 = cấp
        ngược lại nếu vùng = PHẦN và cấp <= cấp0: vùng = SAU
    nối khối vào vùng hiện tại
trả [TRƯỚC, PHẦN, SAU], bỏ khoảng trắng hai đầu mỗi vùng
```

[QUIRK] Heading trong khối trích dẫn, danh sách hoặc HTML viết tay vẫn được đếm khi hiển thị nhưng không được nhận ra khi tách văn bản. Khi đó số thứ tự lệch: bấm "sửa phần này" mở nhầm phần khác hoặc trả 404 (đã chạy thử). Bản làm lại nên lấy vị trí nguồn từ chính bộ phân tích Markdown.

## 6. Luồng nhận diện link Redmine

```mermaid
flowchart TD
    A["Chuỗi khớp cú pháp link"] --> B{"Trong thẻ a?"}
    B -- có --> K["Giữ nguyên"]
    B -- không --> C{"Có dấu ! phía trước?"}
    C -- có --> K2["Giữ nguyên văn, bỏ dấu !"]
    C -- không --> D{"Dấu phân cách"}
    D -- "# hoặc ##" --> E["Tìm theo id trên toàn hệ thống"]
    D -- "@" --> F["Tìm user theo login"]
    D -- ":" --> G{"Có tiền tố project?"}
    D -- "r" --> G
    G -- có --> H["Project có identifier đó và nhìn thấy được"]
    G -- không --> I["Project hiện tại"]
    H --> J["Tìm theo tên, revision hoặc đường dẫn trong project"]
    I --> J
    E --> L{"Tìm thấy và người xem được xem?"}
    F --> L
    J --> L
    L -- không --> K
    L -- có --> M["Tạo link"]
```

## 7. Tác động phụ

Hiển thị văn bản không ghi dữ liệu. Mention gửi thông báo ở bước **lưu**, không phải bước hiển thị, và dùng bộ quét riêng (mục 4.16 của file 09). Vì vậy có trường hợp hai bên khác nhau, ví dụ `` `@dev` `` không thành link nhưng vẫn gửi thông báo.

## 8. Setting và cấu hình liên quan

| Tên | Mặc định | Ảnh hưởng |
|---|---|---|
| `text_formatting` | `common_mark` | BR-CNT-500 |
| `cache_formatted_text` | 0 | BR-CNT-502 |
| `wiki_tablesort_enabled` | 0 | BR-CNT-543 |
| `commit_logs_formatting` | 1 | Tắt thì commit message chỉ được escape, vẫn có link Redmine |
| `common_mark_enable_hardbreaks` (`configuration.yml`) | `true` | BR-CNT-511 |

## 9. Kịch bản nghiệm thu

| # | Given | When (văn bản) | Then |
|---|---|---|---|
| 1 | Issue 1 nhìn thấy được | `!#1` | Hiện `#1`, không có link |
| 2 | Issue 1 thuộc project người xem không được xem | `#1` | Hiện `#1`, không có link |
| 3 | Issue 1 nhìn thấy được | `x#1` và `#1x` | Không có link |
| 4 | Issue 1 nhìn thấy được | `` `#1` `` | Không có link |
| 5 | Issue 1 nhìn thấy được, CommonMark | `\#1` | Hiện `#1`, không có link |
| 6 | Project `nope` không tồn tại | `[[nope:Foo]]` | Hiện nguyên văn |
| 7 | Trang `Foo` chưa có, đang xem trang wiki `Start` | `[[Foo]]` | Link class `wiki-page new`, URL có `parent=Start` |
| 8 | Wiki của project riêng tư `pb` | `[[pb:Trang]]` với người không có quyền | Hiện nguyên văn |
| 9 | CommonMark | `[x](javascript:alert(1))` | Chữ `x`, không có `href` |
| 10 | CommonMark | `<script>alert(1)</script>` | Hiện thành chữ, không chạy |
| 11 | Hai heading cùng tên `Mục` | Hiển thị trang | Anchor `Mục` và `Mục-2` |
| 12 | Trang không có heading | `{{toc}}` | Hiện nguyên văn |
| 13 | Trang A chèn B, B chèn A | `{{include(B)}}` trong A | Hộp lỗi "Circular inclusion detected" ở chỗ chèn vòng, phần còn lại vẫn hiện |
| 14 | Bất kỳ | `{{khong_co}}` | Hiện nguyên văn |
| 15 | Bất kỳ | `{{thumbnail(x.png)}}` khi không có file | Hộp lỗi tại chỗ |
| 16 | Trang có `include` chứa 2 heading, sau đó là heading riêng | Xem trang | Link sửa của heading riêng mở đúng phần của trang |
| 17 | File `Logo.PNG` đính kèm, mô tả `Biểu trưng` | `![](logo.png)` | Ảnh hiện, `alt` là `Biểu trưng` |
| 18 | User `dev` đã bị khóa | `@dev`, người xem không phải admin | Hiện nguyên văn `@dev`, không có link |

Nguồn kịch bản: `test/helpers/application_helper_test.rb`, `test/unit/lib/redmine/wiki_formatting/`, và chạy thử trực tiếp ở commit `fa1aa8c1d`.
