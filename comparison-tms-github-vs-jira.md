# Báo cáo So sánh GitHub Issues & Projects vs Jira cho Dự án TMS

Tài liệu đối chiếu trực tiếp hai công cụ Quản lý Yêu cầu (RM) đã thiết lập cho dự án **TMS — Hệ thống Quản lý Đào tạo (ICTU)** (quy mô 12 người, 12 tháng, mô hình Hybrid, 50–80 UC, 30–50 SUPL), dựa trên **Bảng 5.9** và **Mục 5.2.5 / 5.4.9** (`chapter05.pdf`).

---

## 1. Bảng so sánh trực tiếp GitHub Issues & Projects vs Jira (theo Bảng 5.9)

| Khía cạnh | GitHub Issues & Projects | Jira (Jira Cloud) |
| :--- | :--- | :--- |
| **Custom Fields** | Phải mô phỏng bằng bộ 21 Labels (hạn chế, khó kiểm soát định dạng dữ liệu khi mở rộng) | Custom Fields đầy đủ với nhiều kiểu dữ liệu chuẩn hóa (8 trường RE theo Bảng 5.8: Select List, Multi-line Text, URL) |
| **Workflow** | Kanban 6 cột thủ công, không có điều kiện chặn chuyển trạng thái (chỉ hỗ trợ Built-in Automation cơ bản) | Workflow engine mạnh mẽ (`RE Lifecycle` 7 trạng thái + `CR Lifecycle`) có **Conditions, Validators và Post Functions** |
| **Traceability** | Task list trong Epic + cross-reference (`#id`) + script `check-traceability.yml` (chủ yếu thủ công/bán tự động) | Epic Link + Issue Links (`relates to`, `blocks`, `implements`) + truy vấn **JQL** và Filter Subscription phát hiện GAP tự động |
| **Báo cáo & Dashboard** | Hạn chế — không có sẵn Burndown, Velocity, CFD; phải tự xuất qua GitHub API hoặc công cụ ngoài | Phong phú — hỗ trợ sẵn Burndown, Velocity, Cumulative Flow, Version/Sprint Report và Dashboard **6 gadgets** chia sẻ trực tiếp cho PO/Sponsor |
| **Tích hợp Git / CI/CD** | Tích hợp sâu, tự nhiên và liền mạch (commit/PR `Closes #id`, GitHub Actions tích hợp sẵn) | Tích hợp tốt qua plugin/app GitHub for Jira nhưng cần cấu hình bổ sung |
| **Chi phí** | **Miễn phí** (kể cả private repository và GitHub Projects) | Miễn phí cho ≤ 10 users; với **12 người** phải nâng lên gói Standard (~`$8.15/user/tháng`, tức ~`$100/tháng` ≈ `$1.200/năm`) |
| **Dễ học (Usability)** | Dễ sử dụng — cả BA, Dev và QA đều nhanh chóng làm quen | Trung bình đến khó — đường cong học tập cao, cần người có kỹ năng admin Jira để cấu hình Screens/Workflows |
| **Phù hợp quy mô** | Dự án nhỏ–vừa (`< 50 UC`), team đã dùng GitHub cho mã nguồn và ngân sách hạn chế | Dự án vừa–lớn (`50–500+ UC`), quy trình phức tạp, cần kiểm soát thay đổi (CCB), traceability chặt và báo cáo chuyên nghiệp |

---

## 2. Khuyến nghị lựa chọn công cụ cho dự án TMS

Với đặc điểm của dự án **TMS** — đội ngũ **12 người** (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead), kéo dài **12 tháng** theo mô hình **Hybrid**, quy mô **50–80 UC** và **30–50 SUPL** cùng yêu cầu truy vết hai chiều và báo cáo tiến độ định kỳ cho Phòng Đào tạo/Ban Giám hiệu — **khuyến nghị triển khai tùy theo ràng buộc ngân sách thực tế tại ICTU**:

- **Khuyến nghị ưu tiên (nếu có ngân sách ~100–200 USD/tháng): Chọn Jira Cloud (gói Standard) làm công cụ RM chính, tích hợp GitHub cho mã nguồn.** Lý do then chốt là đội ngũ 12 người đã vượt ngưỡng gói miễn phí 10 user và khối lượng yêu cầu (80–130 mục UC + SUPL) đòi hỏi kỷ luật quy trình cao theo CMMI Mức 2. Jira vượt trội hoàn toàn nhờ **Workflow Validator** (chặn chuyển UC sang `Specified` nếu thiếu Acceptance Criteria hoặc `FEAT ID`), **8 Custom Fields** chuẩn hóa dữ liệu RE, quy trình **Change Request** tách biệt cho CCB, truy vấn **JQL** tự động gửi báo cáo GAP hàng tuần và **Dashboard 6 gadgets** trực quan cho PO mà không cần BA tổng hợp thủ công.

- **Phương án thay thế (nếu ngân sách = 0 đồng, bối cảnh đồ án/nội bộ trường học): Chọn GitHub Issues & Projects + Notion.** Khi không có kinh phí mua license Jira cho 12 người, bộ khung GitHub đã thiết lập (`4 Issue Templates`, `21 Labels`, Kanban 6 cột và GitHub Actions `check-traceability.yml`) vẫn đáp ứng tốt cộng tác và liên kết code trực tiếp, miễn là RE Lead kỷ luật thực hiện review định kỳ để bù đắp việc thiếu Validator và Dashboard nâng cao.

