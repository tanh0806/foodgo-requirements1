# So sánh GitHub và Jira trong quản lý yêu cầu FoodGo

## Trải nghiệm thiết lập

GitHub dễ bắt đầu hơn khi nhóm đã làm việc trong repository: Issues, Issue Forms, labels và Actions nằm gần mã nguồn. Bộ 14 issue FoodGo có thể truy vết bằng mã NEED/FEAT/UC/SUPL, task list và liên kết `#number`. Workflow Actions cũng có thể kiểm tra UC thiếu tham chiếu FEAT theo lịch. Tuy vậy, GitHub Projects cần tạo board riêng; built-in automation và nhãn phải cấu hình thêm. GitHub Issues không có custom fields và quan hệ cha-con kiểu Jira, nên nhóm phải quy ước bằng title, body và labels.

Jira cần nhiều bước cấu hình hơn, nhưng cung cấp issue types, custom fields và Issue Links trực tiếp. Trong FoodGo, Epic chứa NEED, Story chứa FEAT/UC, Task chứa SUPL; mỗi UC đã liên kết FEAT, mỗi SUPL liên kết UC và FEAT. Ba JQL đã chạy đều không phát hiện GAP. Jira cũng có sáu trạng thái cho vòng đời yêu cầu. Các validator và dashboard vẫn cần hoàn thiện để quy trình và báo cáo được dùng đầy đủ.

## Kết luận

Với nhóm nhỏ cần bắt đầu nhanh và gắn yêu cầu với code/PR, GitHub dễ tiếp cận và phù hợp. Với bài toán cần phân loại có cấu trúc, kiểm soát trạng thái, truy vết và báo cáo cho stakeholder, Jira mạnh hơn cho RM. Với FoodGo, nên giữ Jira làm nguồn quản lý yêu cầu chính; dùng GitHub để theo dõi issue cùng code và Actions. Nhóm cần đồng nhất mã yêu cầu, labels và liên kết ở cả hai nơi để tránh lệch dữ liệu.
