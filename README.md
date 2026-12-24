# FoodGo — Requirements Management

Kho yêu cầu FoodGo dùng GitHub Issues và Projects để quản lý nhu cầu, tính năng, ca sử dụng và yêu cầu phi chức năng. Các issue trong repo được đồng bộ với Jira **FoodGo — Requirement Management1**.

## Cấu trúc phân rã

- **NEED**: nhu cầu nghiệp vụ (issue cấp cao, đóng vai trò Epic).
- **FEAT**: tính năng sản phẩm, thuộc NEED tương ứng.
- **UC**: ca sử dụng, thuộc FEAT tương ứng.
- **SUPL**: yêu cầu phi chức năng (FURPS+), liên kết đến UC và FEAT.

## Bộ issue theo đề

Đề ghi “ít nhất 12 issues”, nhưng số lượng từng loại cộng lại là **14** (2 NEED + 4 FEAT + 5 UC + 3 SUPL). Repo tạo đủ 14 để đáp ứng từng mục.

| Mã | Loại | Mô tả | NEED cha |
|---|---|---|---|
| NEED-01 | NEED | Đặt món trực tuyến nhanh chóng, thuận tiện | — |
| NEED-02 | NEED | Hỗ trợ nhà hàng quản lý thực đơn và xử lý đơn hiệu quả | — |
| FEAT-01 | FEAT | Tìm kiếm nhà hàng và món ăn | NEED-01 |
| FEAT-02 | FEAT | Giỏ hàng và tạo đơn hàng | NEED-01 |
| FEAT-03 | FEAT | Thanh toán trực tuyến và áp dụng ưu đãi | NEED-01 |
| FEAT-04 | FEAT | Quản lý thực đơn và trạng thái đơn hàng | NEED-02 |
| UC-01 | UC | Tìm nhà hàng và món ăn theo từ khóa, bộ lọc | FEAT-01 |
| UC-02 | UC | Xem thực đơn, giá và thông tin món ăn | FEAT-01 |
| UC-03 | UC | Quản lý giỏ hàng và gửi đơn đặt món | FEAT-02 |
| UC-04 | UC | Thanh toán đơn hàng và áp dụng mã ưu đãi | FEAT-03 |
| UC-05 | UC | Nhà hàng xác nhận và cập nhật tiến độ đơn | FEAT-04 |
| SUPL-01 | SUPL | Độ sẵn sàng hệ thống tối thiểu 99,5% | UC-05, FEAT-04 |
| SUPL-02 | SUPL | 95% thao tác tìm kiếm phản hồi trong tối đa 3 giây | UC-01, FEAT-01 |
| SUPL-03 | SUPL | Bảo vệ tài khoản và dữ liệu thanh toán | UC-04, FEAT-03 |

## Templates

- `.github/ISSUE_TEMPLATE/feature_request.yml`: NEED, FEAT và SUPL.
- `.github/ISSUE_TEMPLATE/user_story.yml`: UC.
- `.github/ISSUE_TEMPLATE/bug_report.yml`: báo lỗi.

## Labels

Theo bảng 5.5 của tài liệu:

- Loại: `feature`, `use-case`, `non-functional`, `bug`, `change-request`.
- NEED: `NEED-01`, `NEED-02`.
- Ưu tiên: `P0-Critical`, `P1-High`, `P2-Medium`, `P3-Low`.
- Trạng thái: `needs-analysis`, `ready-for-dev`, `in-progress`, `blocked`.
- FURPS+: `FURPS-F`, `FURPS-U`, `FURPS-R`, `FURPS-P`, `FURPS-S`.

## Traceability

Mỗi issue FEAT chứa danh sách UC liên quan; mỗi UC nêu FEAT liên quan; mỗi SUPL nêu cả UC và FEAT. NEED chứa task list các FEAT con. GitHub Issues không có liên kết cha-con như Jira, vì vậy dùng issue references và task list `#number` để truy vết.

## Project board

Tạo GitHub Project Kanban 5 cột: **Backlog → In Analysis → Specified → In Progress → Done**. Thêm toàn bộ issue vào board. Built-in workflows:
1. Auto-add issue mang label `use-case` vào Project, trạng thái Backlog.
2. Khi issue đóng, chuyển item sang Done.

## Đồng bộ Jira

Các nội dung yêu cầu và acceptance criteria được lấy từ Jira FoodGo, các mã Jira tương ứng có thể tìm trong phần liên quan của issue. Jira project: [FoodGo — Requirement Management1](https://ictu-team-e2bbqiig.atlassian.net/jira/software/projects/FOOD/boards/2).
