# Quy ước của bộ đặc tả

Mọi tài liệu trong thư mục này tuân theo quy ước dưới đây. Coding agent nên đọc file này trước.

## 1. Phạm vi và nguồn

- Nguồn: Redmine `7.0.4.devel`, commit `fa1aa8c1d`. Tham chiếu dạng `app/models/issue.rb:123` trỏ vào đúng commit này.
- Tài liệu mô tả **hệ thống phải làm gì**, độc lập ngôn ngữ và framework. Tên bảng, cột, permission, setting, mã trạng thái và giá trị enum giữ nguyên tiếng Anh như trong source, vì chúng là hợp đồng dữ liệu/API.
- Nếu tài liệu và source mâu thuẫn, source đúng.

## 2. Mã business rule

Mỗi rule có mã duy nhất `BR-<MODULE>-<số 3 chữ số>`, viết ở đầu dòng bảng hoặc đầu mục. Một rule nói một điều kiểm thử được. Mã được đánh theo khối chủ đề nên có khoảng trống giữa các số. Riêng tài liệu 12 có một số rule viết thành đoạn văn bắt đầu bằng mã.

| Mã module | File | Nội dung |
|---|---|---|
| `AUTH` | `01-authorization.md`, `01b-permission-matrix.md` | Vai trò, quyền, khả năng nhìn thấy dữ liệu |
| `ACC` | `02-accounts.md` | Tài khoản, đăng nhập, 2FA, nhóm, LDAP, OAuth |
| `PRJ` | `03-projects.md` | Dự án, thành viên, version, category, enumeration |
| `ISS` | `04-issues.md` | Issue, tracker, status, workflow, quan hệ, journal |
| `CF` | `05-custom-fields.md` | Trường tùy biến |
| `QRY` | `06-queries-import-export.md` | Bộ lọc, truy vấn lưu sẵn, import/export |
| `TIME` | `07-time-tracking.md` | Ghi nhận thời gian, báo cáo thời gian |
| `VIEW` | `08-planning-activity-search.md` | Gantt, calendar, roadmap, activity, search, report |
| `CNT` | `09-content-collaboration.md`, `09b-text-formatting.md` (từ 500) | Wiki, news, document, file, forum, attachment, watcher, reaction, định dạng văn bản |
| `NTF` | `10-notifications-mail-webhooks.md` | Email ra, email vào, webhook |
| `SCM` | `11-repositories.md` | Repository, changeset, liên kết commit |
| `API` | `12-rest-api.md` | REST API |
| `SYS` | `13-settings-system.md` | Cấu hình, tác vụ nền, plugin/hook |

## 3. Nhãn đặc biệt

- **[QUIRK]**: hành vi lạ hoặc có vẻ là lỗi, nhưng đang tồn tại thật. Giữ nguyên nếu cần tương thích dữ liệu/API; nếu không, có thể quyết định lại.
- **[RAILS]**: chi tiết do framework cũ áp đặt, không phải nghiệp vụ. Không cần sao chép cách làm, chỉ cần cùng kết quả.
- **[CHƯA RÕ]**: chưa xác định được chắc chắn từ source. Cần hỏi người phụ trách, không tự đoán.

## 4. Cấu trúc mỗi tài liệu module

1. **Mục đích và phạm vi**
2. **Thực thể và thuộc tính nghiệp vụ**: ý nghĩa, kiểu, giá trị mặc định, ràng buộc. Kiểu cột vật lý xem `14-data-dictionary.md`
3. **Vòng đời / trạng thái** (`stateDiagram-v2`) nếu có
4. **Business rule** (bảng `Mã | Quy tắc | Nguồn`), chia theo chủ đề
5. **Thuật toán**: pseudocode cho logic nhiều nhánh
6. **Luồng xử lý** (`flowchart` hoặc `sequenceDiagram`): cả nhánh lỗi, kèm điều kiện quyền
7. **Tác động phụ và xóa dây chuyền**: việc gì xảy ra ở module khác khi tạo/sửa/xóa
8. **Setting và permission liên quan**
9. **Kịch bản nghiệm thu** (Given/When/Then), ưu tiên trường hợp biên có trong `test/`

## 5. Pseudocode

Pseudocode dùng cú pháp trung tính. `currentUser` là người thực hiện, `setting.x` là cấu hình hệ thống, `null` là không có giá trị. Danh sách rỗng và `null` luôn được phân biệt khi khác biệt có ý nghĩa.
