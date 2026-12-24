# TMS — Hệ thống Quản lý Đào tạo (ICTU)

Cổng thông tin trung tâm cho hoạt động Quản lý Yêu cầu (Requirements Management — RM) của dự án **Hệ thống Quản lý Đào tạo (TMS — Training Management System)** tại ICTU, tuân thủ chuẩn **CMMI-DEV v2.0 (PA RDM)** và **BABOK v3.0 (RLCM)**.

---

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian thực hiện:** 12 tháng (3 giai đoạn / Milestones)
- **Quy mô đội ngũ:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình phát triển:** Hybrid (Upfront Planning + Agile/Scrum)
- **Cấp độ tự động hóa RM:** Cấp 1 (Rule-based Automation) & Cấp 2 (AI-Assisted)

---

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu (`NEED → FEAT → UC → SUPL`)

| Tầng tháp | Đại diện trên GitHub | Quy ước đặt tên & Nhãn |
| :--- | :--- | :--- |
| **NEED** (Nhu cầu nghiệp vụ) | Milestone + Epic Issue | `[NEED] NEED-01: ...` + label `NEED-01` |
| **FEAT** (Tính năng sản phẩm) | Epic Issue (dùng template *Feature Request*) | `[FEAT] FEAT-01: ...` + label `feature` + label `NEED-xx` |
| **UC** (Ca sử dụng) | Issue (dùng template *User Story*) | `[UC] UC-DK-01: ...` + label `use-case` |
| **SUPL** (Yêu cầu phi chức năng) | Issue với nhãn `non-functional` + nhãn `FURPS+` | `[SUPL] SUPL-P-01: ...` + label `non-functional`, `FURPS-P` |
| **CR** (Yêu cầu thay đổi) | Issue (dùng template *Change Request*) | `[CR] CR-01: ...` + label `change-request` |

---

### Bảng trạng thái yêu cầu (Kanban 6 cột — `TMS — Requirement Tracker`)

| STT | Cột Kanban | Ý nghĩa & Điều kiện |
| :-: | :--- | :--- |
| 1 | **Backlog** | Yêu cầu đã được ghi nhận nhưng chưa được ưu tiên cho sprint/phase hiện tại |
| 2 | **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ, xác định ràng buộc và viết Acceptance Criteria |
| 3 | **Specified** | Yêu cầu đã được đặc tả đầy đủ, có AC dạng Given-When-Then, sẵn sàng cho Dev (`ready-for-dev`) |
| 4 | **In Development** | Developer đang triển khai code (có branch / Pull Request liên kết) |
| 5 | **In Review** | QA đang kiểm thử theo AC; Pull Request đang được review |
| 6 | **Done** | PR đã được merge, đã deploy lên staging/production và đã verify đạt yêu cầu |

---

## Quy tắc Traceability (Truy vết hai chiều)

1. **NEED → FEAT → UC:**
   - Mỗi Epic `NEED` chứa Task List liên kết tới các Epic `FEAT` con.
   - Mỗi Epic `FEAT` chứa Task List (`- [ ] #<id> UC-...`) liên kết tới toàn bộ `UC` con.
   - Mỗi `UC` bắt buộc khai báo `FEAT ID:` trong phần mô tả và mention `#<id>` của FEAT cha.
2. **SUPL → FEAT / UC:**
   - Mỗi `SUPL` phải gắn nhãn `non-functional` kèm 1 nhãn thuộc nhóm `FURPS+` (`FURPS-F/U/R/P/S`) và liên kết rõ `FEAT` / `UC` bị ảnh hưởng.
3. **UC → Code / Pull Request:**
   - Mọi Commit và Pull Request phải mention ít nhất 1 Issue (ví dụ: `Closes #6` hoặc `Refs #6`).
4. **Kiểm tra GAP tự động:**
   - Workflow [`.github/workflows/check-traceability.yml`](.github/workflows/check-traceability.yml) tự động chạy vào **9h sáng thứ Hai hàng tuần** (và hỗ trợ chạy thủ công qua `workflow_dispatch`) để phát hiện các `UC` không có liên kết `FEAT ID:`.

---

## Liên kết nhanh

- [Kanban Board — TMS Requirement Tracker](https://github.com/phan-the-vinh/tms-requirements/projects/1)
- [Tạo yêu cầu mới (Issue Templates)](https://github.com/phan-the-vinh/tms-requirements/issues/new/choose)
- [Ma trận Traceability (Wiki)](https://github.com/phan-the-vinh/tms-requirements/wiki/Traceability)
- [Tài liệu thiết lập chi tiết (21 Labels, 3 Milestones, Issues mẫu & Automation)](./tms-github-setup.md)

