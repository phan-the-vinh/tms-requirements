# Báo cáo Hoàn chỉnh Case Study 5.7 — Dự án TMS (ICTU)

Báo cáo tổng hợp đầy đủ 5 nhiệm vụ (**CS-5.1 → CS-5.5**) theo Mục **5.7 (`chapter05.pdf`)** cho dự án **TMS — Hệ thống Quản lý Đào tạo (ICTU)** (12 người: 3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead; 12 tháng; mô hình Hybrid).

---

## CS-5.1. Chọn công cụ và Thiết lập cấu trúc

1. **Lựa chọn công cụ:** Đã so sánh chi tiết GitHub Issues & Projects vs Jira theo 8 tiêu chí Bảng 5.9 tại [`comparison-tms-github-vs-jira.md`](./comparison-tms-github-vs-jira.md).
   - **Phương án ưu tiên (có ngân sách):** **Jira Cloud (Standard)** làm công cụ RM chính để đảm bảo Workflow Validators, Custom Fields, JQL GAP detection và Dashboard cho PO/Ban Giám hiệu.
   - **Phương án thực hành song song / miễn phí:** **GitHub Issues & Projects** tích hợp trực tiếp Git & GitHub Actions.
2. **Cấu trúc đã thiết lập đầy đủ:**
   - **GitHub RM:** [`README.md`](./README.md), 4 Issue Templates + `config.yml` trong [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/), 21 Labels + 3 Milestones + Kanban 6 cột & Built-in Automation trong [`tms-github-setup.md`](./tms-github-setup.md).
   - **Jira RM:** Project Scrum `TMS`, ánh xạ Issue Types (Bảng 5.7) + `Change Request`, 8 Custom Fields (Bảng 5.8), Workflow `RE Lifecycle` 7 trạng thái + `CR Lifecycle` trong [`tms-jira-setup.md`](./tms-jira-setup.md).

---

## CS-5.2. Nhập toàn bộ yêu cầu TMS vào công cụ (3 NEED, 8 FEAT, 10 UC, 5 SUPL)

Tổng cộng **26 Issues** chuẩn hóa đầy đủ trường: Mô tả, Acceptance Criteria, Mức ưu tiên (`MoSCoW` / `P0–P3`), `Kano` / `FURPS+`, Stakeholder và liên kết cha–con.

### A. 3 NEED (Epic / Milestone Baseline)

| Jira Key | Mã NEED | Tên NEED | Mô tả & Mục tiêu nghiệp vụ | Mức ưu tiên | Stakeholder chính | Milestone / Release |
| :---: | :---: | :--- | :--- | :---: | :--- | :---: |
| `TMS-1` | **NEED-01** | Tự động hóa đăng ký môn học | Giảm thời gian xử lý đăng ký từ 5 ngày xuống `< 1 ngày`; giảm tỉ lệ sai sót từ `3%` xuống `< 0.1%`. | Must-have (`P0`) | Sinh viên, Phòng Đào tạo, Ban Giám hiệu | Phase 1 — MVP |
| `TMS-2` | **NEED-02** | Minh bạch thông tin đào tạo | Cho phép sinh viên, giảng viên, phụ huynh tra cứu CTĐT, tiến độ tín chỉ và kết quả học tập theo thời gian thực. | Must-have (`P1`) | Sinh viên, Giảng viên, Phòng Đào tạo, Phụ huynh | Phase 2 — Enhanced |
| `TMS-3` | **NEED-03** | Cảnh báo học vụ sớm | Phát hiện sớm sinh viên có nguy cơ tụt GPA, thiếu tín chỉ hoặc vắng học quá mức để cố vấn kịp thời, giảm tỉ lệ thôi học `≥ 20%`. | Should-have (`P2`) | Giảng viên (CVHT), Phòng Đào tạo, Ban Giám hiệu, Sinh viên | Phase 3 — Advanced |

---

### B. 8 FEAT (Story + label `feature`, liên kết NEED)

| Jira Key | Mã FEAT | NEED cha | Tên FEAT | Mô tả tóm tắt | Kano | MoSCoW | Stakeholder |
| :---: | :---: | :---: | :--- | :--- | :---: | :---: | :--- |
| `TMS-4` | **FEAT-01** | `NEED-01` | Đăng ký môn học trực tuyến | Chọn môn, tự động kiểm tra tiên quyết, sĩ số, trùng lịch và xác nhận đăng ký | Performance | Must-have | Sinh viên, Phòng Đào tạo |
| `TMS-5` | **FEAT-02** | `NEED-01` | Xếp thời khóa biểu tự động | Sinh TKB tự động không xung đột phòng/giảng viên và xuất lịch cá nhân | Performance | Must-have | Phòng Đào tạo, Giảng viên, Sinh viên |
| `TMS-6` | **FEAT-03** | `NEED-02` | Tra cứu CTĐT & lịch sử học tập | Xem khung CTĐT theo khóa/ngành, đối chiếu môn đã học và tín chỉ còn thiếu | Basic | Must-have | Sinh viên, Giảng viên |
| `TMS-7` | **FEAT-04** | `NEED-01` | Quản lý danh mục môn học & lớp HP | Tạo/cập nhật học phần, môn tiên quyết, mở lớp học phần theo học kỳ | Basic | Must-have | Phòng Đào tạo |
| `TMS-8` | **FEAT-05** | `NEED-03` | Cảnh báo học vụ tự động | Tự động tính ngưỡng cảnh báo GPA/vắng học và gửi thông báo đa kênh | Delighter | Should-have | Phòng Đào tạo, Giảng viên, Sinh viên |
| `TMS-9` | **FEAT-06** | `NEED-02` | Quản lý điểm & bảng điểm trực tuyến | Giảng viên nhập điểm, duyệt điểm và sinh viên xem bảng điểm học kỳ/tích lũy | Basic | Must-have | Giảng viên, Phòng Đào tạo, Sinh viên |
| `TMS-10` | **FEAT-07** | `NEED-02` | Dashboard tổng hợp đào tạo | Biểu đồ tiến độ đăng ký, sĩ số lớp, tỉ lệ qua môn cho lãnh đạo | Performance | Should-have | Ban Giám hiệu, Phòng Đào tạo |
| `TMS-11` | **FEAT-08** | `NEED-03` | Gợi ý kế hoạch học tập (AI Suggestions) | Gợi ý môn học kỳ tới và lộ trình cải thiện điểm dựa trên lịch sử học tập | Delighter | Could-have | Sinh viên, Giảng viên |

---

### C. 10 UC quan trọng nhất (Story, liên kết FEAT & NEED)

| Jira Key | Mã UC | FEAT cha | NEED | Tên UC & User Story | Acceptance Criteria chính (Given-When-Then) | MoSCoW | Stakeholder | Trạng thái mẫu |
| :---: | :---: | :---: | :---: | :--- | :--- | :---: | :--- | :---: |
| `TMS-12` | **UC-DK-01** | `FEAT-01` | `NEED-01` | **Sinh viên đăng ký môn học** — Chọn lớp HP và đăng ký trực tuyến | **Given** SV đủ tiên quyết, lớp còn chỗ, không trùng lịch **When** nhấn Đăng ký **Then** lưu `Confirmed`, trừ 1 chỗ, gửi email `< 5 phút`. | Must-have | Sinh viên, Phòng Đào tạo | `In Development` |
| `TMS-13` | **UC-DK-02** | `FEAT-01` | `NEED-01` | **Sinh viên hủy đăng ký môn học** — Hủy lớp HP trong thời hạn điều chỉnh | **Given** đang trong hạn hủy **When** xác nhận hủy **Then** hoàn 1 chỗ trống, cập nhật tổng tín chỉ và cảnh báo nếu dưới mức tối thiểu. | Must-have | Sinh viên, Phòng Đào tạo | `In Review` |
| `TMS-14` | **UC-DK-03** | `FEAT-01` | `NEED-01` | **Sinh viên xem lịch sử đăng ký** — Đối chiếu log đăng ký/hủy theo học kỳ | **Given** SV đã đăng nhập **When** mở Lịch sử đăng ký **Then** hiển thị log chính xác đến giây và cho phép xuất PDF xác thực. | Should-have | Sinh viên | `Done` |
| `TMS-15` | **UC-TKB-01** | `FEAT-02` | `NEED-01` | **Xếp thời khóa biểu tự động** — Phòng Đào tạo sinh TKB toàn trường | **Given** đã có danh sách lớp HP, phòng học, lịch GV **When** chạy sinh TKB **Then** đạt `0` xung đột phòng/GV và hoàn tất `< 60s`. | Must-have | Phòng Đào tạo, Giảng viên | `Specified` |
| `TMS-16` | **UC-TKB-02** | `FEAT-02` | `NEED-01` | **Xem thời khóa biểu cá nhân** — SV/GV xem lịch học/dạy theo tuần | **Given** TKB đã công bố **When** mở TKB tuần **Then** hiển thị đầy đủ ca học, phòng, giảng viên và hỗ trợ xuất `.ics`. | Must-have | Sinh viên, Giảng viên | `In Analysis` |
| `TMS-17` | **UC-DM-01** | `FEAT-04` | `NEED-01` | **Quản lý danh mục học phần & tiên quyết** — Cán bộ ĐT thiết lập môn học | **Given** cán bộ ĐT có quyền **When** thêm/sửa học phần kèm môn tiên quyết **Then** kiểm tra không tạo vòng lặp tiên quyết (DAG) và lưu thành công. | Must-have | Phòng Đào tạo | `Done` |
| `TMS-18` | **UC-CTDT-01** | `FEAT-03` | `NEED-02` | **Tra cứu CTĐT & tiến độ tín chỉ** — SV xem khung CTĐT và số TC còn thiếu | **Given** SV chọn khóa/ngành của mình **When** mở CTĐT **Then** tô màu phân biệt môn đã đạt, đang học, chưa học và tính đúng `%` hoàn thành. | Must-have | Sinh viên, Giảng viên | `Specified` |
| `TMS-19` | **UC-DIEM-01** | `FEAT-06` | `NEED-02` | **Giảng viên nhập & khóa điểm học phần** — Nhập điểm quá trình/thi kết thúc | **Given** GV phụ trách lớp HP trong hạn nhập điểm **When** import Excel và xác nhận khóa **Then** kiểm tra thang điểm `0–10`, tự tính điểm chữ/GPA. | Must-have | Giảng viên, Phòng Đào tạo | `In Analysis` |
| `TMS-20` | **UC-CB-01** | `FEAT-05` | `NEED-03` | **Phát hiện & gửi cảnh báo học vụ sớm** — Hệ thống tự động cảnh báo rủi ro | **Given** kết thúc học kỳ hoặc SV vắng `> 20%` số tiết **When** job quét chạy **Then** gắn cờ mức cảnh báo (`Mức 1/2/3`) và gửi email/app cho SV & CVHT. | Should-have | Phòng Đào tạo, Giảng viên, Sinh viên | `Proposed` |
| `TMS-21` | **UC-CB-02** | `FEAT-07` | `NEED-02` | **Xem Dashboard tiến độ đào tạo** — Ban Giám hiệu theo dõi KPI đào tạo | **Given** lãnh đạo đăng nhập **When** mở Dashboard **Then** hiển thị biểu đồ tỉ lệ đăng ký, lớp thiếu sĩ số và tỉ lệ cảnh báo theo khoa. | Could-have | Ban Giám hiệu, Phòng Đào tạo | `Proposed` |

---

### D. 5 SUPL (Task + label `non-functional`, phân loại FURPS+)

| Jira Key | Mã SUPL | FURPS+ | Mô tả yêu cầu phi chức năng | Acceptance Criteria (Kiểm thử được) | FEAT liên quan | UC liên quan | MoSCoW |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :---: |
| `TMS-22` | **SUPL-P-01** | `P` (Performance) | Thời gian phản hồi `≤ 2 giây` với tối đa `5.000 CCU` trong giờ cao điểm đăng ký. | JMeter `5.000 CCU` trong 30 phút: avg `≤ 2s`, P95 `≤ 3s`, error rate `< 0.1%`. | `FEAT-01`, `FEAT-02` | `UC-DK-01`, `UC-DK-02`, `UC-TKB-02` | Must-have |
| `TMS-23` | **SUPL-R-01** | `R` (Reliability) | Độ sẵn sàng hệ thống `≥ 99.9%` trong tuần cao điểm đăng ký; sao lưu dữ liệu tự động mỗi ngày (`RPO ≤ 15 phút`). | Giám sát uptime đạt `≥ 99.9%`; diễn tập restore backup thành công trong `< 30 phút`. | `FEAT-01`, `FEAT-06` | `UC-DK-01`, `UC-DIEM-01` | Must-have |
| `TMS-24` | **SUPL-S-01** | `S` (Supportability) | Toàn bộ thao tác đăng ký, hủy môn, nhập/sửa điểm phải ghi Audit Log bất biến lưu trữ tối thiểu 5 năm. | Kiểm tra log ghi đủ `user_id`, `timestamp`, `action`, `old_value → new_value`; không có quyền sửa/xóa từ tầng ứng dụng. | `FEAT-01`, `FEAT-06` | `UC-DK-01`, `UC-DK-03`, `UC-DIEM-01` | Must-have |
| `TMS-25` | **SUPL-U-01** | `U` (Usability) | Giao diện responsive hỗ trợ Mobile-first; sinh viên mới hoàn tất đăng ký 1 môn trong `≤ 3 bước` và `≤ 60 giây`. | Usability test với 10 sinh viên trên mobile & desktop: `≥ 90%` hoàn tất không cần hướng dẫn trong `≤ 60s`. | `FEAT-01`, `FEAT-03` | `UC-DK-01`, `UC-TKB-02`, `UC-CTDT-01` | Should-have |
| `TMS-26` | **SUPL-F-01** | `F` (Functionality / Security) | Phân quyền theo vai trò (RBAC) chặt chẽ và mã hóa mật khẩu/dữ liệu nhạy cảm (TLS 1.3, bcrypt/Argon2). | Pentest xác nhận sinh viên không thể truy cập API nhập điểm của GV; 100% traffic qua HTTPS TLS 1.3. | `FEAT-04`, `FEAT-06` | `UC-DM-01`, `UC-DIEM-01`, `UC-CB-02` | Must-have |

---

## CS-5.3. Thiết lập Traceability & Kết quả kiểm tra GAP

### 5.3.1. Ma trận Traceability hai chiều (`NEED → FEAT → UC ← SUPL`)

| NEED | FEAT | UC (10 UC) | SUPL liên kết (5 SUPL) | Trạng thái truy vết |
| :---: | :---: | :--- | :--- | :---: |
| `NEED-01` | `FEAT-01` | `UC-DK-01`, `UC-DK-02`, `UC-DK-03` | `SUPL-P-01`, `SUPL-R-01`, `SUPL-S-01`, `SUPL-U-01` | Đầy đủ |
| `NEED-01` | `FEAT-02` | `UC-TKB-01`, `UC-TKB-02` | `SUPL-P-01`, `SUPL-U-01` | Đầy đủ |
| `NEED-01` | `FEAT-04` | `UC-DM-01` | `SUPL-F-01` | Đầy đủ |
| `NEED-02` | `FEAT-03` | `UC-CTDT-01` | `SUPL-U-01` | Đầy đủ |
| `NEED-02` | `FEAT-06` | `UC-DIEM-01` | `SUPL-R-01`, `SUPL-S-01`, `SUPL-F-01` | Đầy đủ |
| `NEED-02` | `FEAT-07` | `UC-CB-02` | `SUPL-F-01` | Đầy đủ |
| `NEED-03` | `FEAT-05` | `UC-CB-01` | *(Chưa có SUPL gắn riêng — xem GAP-02)* | Cần bổ sung |
| `NEED-03` | `FEAT-08` | *(Chưa có UC trong top 10 — thuộc Phase 3)* | *(Thuộc Phase 3 — xem GAP-01)* | Đã ghi nhận |

### 5.3.2. Truy vấn kiểm tra GAP (Jira JQL & GitHub Search)

```jql
-- JQL 1: Kiểm tra UC chưa liên kết FEAT
project = TMS AND type = Story AND "FEAT ID" IS EMPTY AND (labels IS EMPTY OR labels != feature)

-- JQL 2: Kiểm tra SUPL chưa liên kết UC/FEAT qua Issue Links
project = TMS AND type = Task AND labels = non-functional AND issueLinkType IS EMPTY

-- JQL 3: Kiểm tra FEAT chưa có UC nào triển khai
project = TMS AND type = Story AND labels = feature AND issueLinkType != "relates to"
```

```text
# GitHub Search tương đương:
is:issue is:open label:use-case -"FEAT ID:"
is:issue is:open label:non-functional -"UC-"
```

### 5.3.3. Kết quả kiểm tra GAP và Hành động khắc phục

| Mã GAP | Kết quả chạy truy vấn | Phân tích nguyên nhân | Hành động khắc phục (RE Lead) |
| :---: | :--- | :--- | :--- |
| **GAP-UC-00** | `0` UC orphan (`10/10` UC đều có `FEAT ID` và `Epic Link`) | Đạt 100% chuẩn truy vết `NEED → FEAT → UC`. | Tiếp tục duy trì Validator trên Jira và `check-traceability.yml` trên GitHub. |
| **GAP-SUPL-00** | `0` SUPL orphan (`5/5` SUPL đều liên kết tới FEAT và UC) | Đạt 100% truy vết ngang `SUPL → FEAT / UC`. | Rà soát lại mỗi lần mở Sprint mới. |
| **GAP-01** | `FEAT-08` (AI Suggestions) chưa có UC con | Thuộc **Phase 3 — Advanced** (Tháng 9–12), chưa đến giai đoạn phân tích chi tiết. | Gắn nhãn `needs-analysis`, đưa vào backlog Phase 3 để BA phân rã ở tháng 7. |
| **GAP-02** | `UC-CB-01` (`FEAT-05`) chưa gắn SUPL về thời gian trễ gửi cảnh báo | Chưa có ràng buộc SLA gửi email/thông báo cho phân hệ cảnh báo học vụ. | Đề xuất bổ sung `SUPL-R-02` (độ trễ gửi cảnh báo `≤ 15 phút`) ở đợt refinement tới. |

---

## CS-5.4. Dashboard, Filter Subscription và Góc nhìn của PO

### 5.4.1. Cấu hình Dashboard & Báo cáo tuần cho PO
- **Dashboard `"TMS - RE Dashboard"`** đã cấu hình đầy đủ 6 gadgets trong [`tms-jira-setup.md`](./tms-jira-setup.md) (mục 7), nổi bật 3 chỉ số cốt lõi:
  1. **Số UC theo Trạng thái** (*Filter Results* & *Two Dimensional Filter*): Hiện tại với 10 UC mẫu — `Done: 2`, `In Review: 1`, `In Development: 1`, `Specified: 2`, `In Analysis: 2`, `Proposed: 2`.
  2. **Số UC theo FEAT** (*Two Dimensional Filter — FEAT ID × Status*): `FEAT-01 (3 UC)`, `FEAT-02 (2 UC)`, `FEAT-03/04/05/06/07 (mỗi FEAT 1 UC)`.
  3. **Tỉ lệ MoSCoW** (*Pie Chart*): `Must-have: 70% (7 UC)`, `Should-have: 20% (2 UC)`, `Could-have: 10% (1 UC)`.
- **Filter Subscription hàng tuần cho PO:**
  - Filter: `TMS - Weekly PO Status & GAP Digest` (`project = TMS AND type = Story AND (labels IS EMPTY OR labels != feature) ORDER BY status ASC, "MoSCoW Priority" ASC`).
  - Lịch gửi tự động: **Thứ Hai hàng tuần lúc 08:30 sáng** tới email của **PO (Trưởng phòng Đào tạo)** và **RE Lead**.

### 5.4.2. Mô tả: PO sẽ thấy gì và làm sao nhận biết dự án đi đúng hướng hay có vấn đề? (CS-5.4c)
Mỗi sáng thứ Hai, khi mở Dashboard `"TMS - RE Dashboard"` và email **Filter Subscription**, **PO** nắm được bức tranh toàn cảnh chỉ trong 3–5 phút mà không cần gọi điện hỏi từng BA hay Dev:

1. **Những gì PO nhìn thấy trực quan:**
   - **Tiến độ từng tính năng nghiệp vụ (`Two Dimensional Filter`):** Biết ngay `FEAT-01` (Đăng ký môn học — ưu tiên số 1 của Phase 1) đã hoàn tất `UC-DK-03`, đang review `UC-DK-02` và đang code `UC-DK-01`.
   - **Cơ cấu phạm vi (`Pie Chart` MoSCoW):** Xác nhận `70%` nỗ lực đang tập trung đúng vào nhóm `Must-have` cốt lõi thay vì dàn trải sang `Could-have`.
   - **Nhịp độ hoàn thành (`Sprint Burndown` & `Created vs Resolved`):** Thấy tốc độ đóng UC thực tế so với số UC phát sinh mới trong tuần.
   - **Danh sách tồn đọng & GAP (Email Subscription):** Danh sách các UC đang chờ phân tích/chưa assign hoặc bị kẹt quá 2 tuần.

2. **Cách PO phân biệt dự án đang đi đúng hướng hay có vấn đề:**
   - **Dấu hiệu đi đúng hướng:** Đường Burndown bám sát đường lý tưởng; tỉ lệ UC `Must-have` ở cột `Specified / In Development / Done` tăng đều qua mỗi tuần; đường `Resolved` tiệm cận hoặc vượt `Created`; báo cáo GAP trả về `0` UC orphan.
   - **Dấu hiệu có vấn đề (cảnh báo sớm):**
     - Nhiều UC bị **dồn ứ (bottleneck)** tại cột `In Analysis` hoặc `Specified > 2 tuần` → thiếu nhân lực BA/Dev hoặc yêu cầu chưa rõ nghiệp vụ.
     - Đường `Created` tăng vọt vượt xa `Resolved` → dấu hiệu **Scope Creep** (phát sinh yêu cầu ngoài baseline chưa qua CCB).
     - Biểu đồ `Issue Statistics` lệch mạnh về một cá nhân hoặc có UC `Must-have` gắn cờ `blocked` → PO cần can thiệp gỡ vướng nghiệp vụ hoặc điều chỉnh độ ưu tiên Sprint ngay trong buổi họp đầu tuần.

---

## CS-5.5. Ứng dụng AI và Tự động hóa (Cấp độ 1 & Cấp độ 2 AI-Assisted)

### 5.5.1. Thiết lập Workflow Tự động hóa RM (CS-5.5a)
- **Trên GitHub Actions:** Đã tạo file [`.github/workflows/auto-rm-workflow.yml`](./.github/workflows/auto-rm-workflow.yml) thực hiện 2 tác vụ tự động Cấp độ 1:
  1. Khi mở Issue mới (không phải `bug`): tự động gắn label `needs-analysis`; nếu là `use-case`, bot tự kiểm tra có đủ `FEAT ID` và `Given-When-Then` chưa rồi bình luận nhắc nhở ngay lập tức.
  2. Khi Pull Request được merge có mention `#<id>`: tự động bình luận xác nhận đồng bộ trạng thái sang **`In Review`** để QA tiếp nhận kiểm thử.
- **Tương đương trên Jira Automation (No-code):**
  - *Trigger:* `Pull request merged` → *Condition:* Issue status = `In Development` → *Action:* Transition issue to `In Review` + Comment thông báo QA Lead.

---

### 5.5.2. Ứng dụng LLM sinh Acceptance Criteria cho 1 UC mới & Đánh giá (CS-5.5b)

**UC mới đề xuất (chưa có trong danh sách 10 UC):**
- **Mã UC:** `UC-CB-03` (thuộc `FEAT-05` — Cảnh báo học vụ tự động, `NEED-03`)
- **User Story:** *Là một sinh viên bị cảnh báo học vụ, tôi muốn đặt lịch hẹn tư vấn trực tuyến với Cố vấn học tập (CVHT) ngay từ thông báo cảnh báo, để tôi sớm thống nhất kế hoạch cải thiện kết quả học tập.*

**Prompt áp dụng (theo mẫu Section 5.5.5b):**
> *Role:* Bạn là BA cao cấp chuyên viết acceptance criteria cho user story.  
> *Context:* Dự án TMS — Hệ thống quản lý đào tạo đại học (ICTU).  
> *Instruction:* Với user story `UC-CB-03` ở trên, hãy viết 5 acceptance criteria cụ thể, kiểm thử được theo format `Given [bối cảnh] When [hành động] Then [kết quả mong đợi]`, bao phủ cả happy path và edge cases.

**Kết quả Acceptance Criteria do AI sinh ra:**
- [ ] **Given** sinh viên nhận được thông báo cảnh báo học vụ và đã đăng nhập TMS **When** nhấn nút "Đặt lịch tư vấn CVHT" **Then** hệ thống hiển thị các khung giờ rảnh trong 14 ngày tới của CVHT phụ trách lớp.
- [ ] **Given** sinh viên chọn một khung giờ còn trống và nhập nội dung cần trao đổi **When** nhấn "Xác nhận đặt lịch" **Then** hệ thống tạo lịch hẹn ở trạng thái `Pending`, khóa tạm khung giờ đó và gửi thông báo kèm email cho cả sinh viên và CVHT trong vòng 5 phút.
- [ ] **Given** hai sinh viên cùng chọn một khung giờ trống tại cùng thời điểm **When** cả hai nhấn "Xác nhận đặt lịch" **Then** hệ thống chỉ xác nhận cho yêu cầu đến trước, từ chối yêu cầu còn lại và gợi ý khung giờ gần nhất khác.
- [ ] **Given** sinh viên đã đặt lịch hẹn thành công **When** yêu cầu hủy hoặc đổi lịch trước giờ hẹn tối thiểu 12 giờ **Then** hệ thống giải phóng khung giờ cũ và gửi thông báo cập nhật cho CVHT.
- [ ] **Given** sinh viên muốn hủy lịch hẹn khi còn dưới 12 giờ trước giờ tư vấn **When** nhấn "Hủy lịch" **Then** hệ thống chặn thao tác tự hủy và hiển thị thông tin liên hệ trực tiếp CVHT.

**Đánh giá chất lượng AC do AI sinh ra (Vai trò RE Lead — Cấp độ 2 AI-Assisted):**
- **Định dạng (`Given-When-Then`):** Đạt `5/5` AC tuân thủ đúng cấu trúc, mạch lạc, có thể chuyển thẳng thành test case cho QA.
- **Độ bao phủ Happy Path & Edge Cases:** Bao phủ tốt luồng chính (xem lịch rảnh, đặt lịch) và 2 tình huống biên quan trọng (tranh chấp đồng thời cùng khung giờ, hủy sát giờ).
- **Tính kiểm thử được:** Các con số định lượng (`14 ngày`, `5 phút`, `12 giờ`) đều đo kiểm được.
- **Điểm cần BA/PO chỉnh sửa trước khi phê duyệt:**
  1. Con số **"12 giờ"** và **"14 ngày"** do AI tự giả định — BA phải xác nhận lại với Phòng Đào tạo/CVHT theo quy chế thực tế của ICTU.
  2. Thiếu edge case **CVHT chưa khai báo lịch rảnh** hoặc **CVHT từ chối/đề xuất giờ khác** — BA cần bổ sung thêm 1 AC cho phía actor CVHT.

---

### 5.5.3. Phân loại tự động 5 SUPL mới theo FURPS+ & So sánh AI vs Thủ công (CS-5.5c)

**5 SUPL mới tự tạo cho dự án TMS:**
1. `SUPL-NEW-01`: Hệ thống phải hỗ trợ giao diện song ngữ Việt – Anh và tuân thủ chuẩn tiếp cận WCAG 2.1 Level AA cho sinh viên khiếm thị.
2. `SUPL-NEW-02`: Dữ liệu điểm thi và học phí phải được đồng bộ với hệ thống Kế toán – Tài chính của trường qua RESTful API chuẩn OpenAPI 3.0.
3. `SUPL-NEW-03`: Thời gian khôi phục hệ thống sau sự cố phần cứng (MTTR) không được vượt quá 30 phút.
4. `SUPL-NEW-04`: Mã nguồn hệ thống phải đạt độ bao phủ unit test tối thiểu 80% và có tài liệu kiến trúc để đội ngũ CNTT của trường tự vận hành sau bàn giao.
5. `SUPL-NEW-05`: Hệ thống phải tự động đăng xuất phiên làm việc sau 15 phút không thao tác để bảo vệ tài khoản sinh viên dùng máy tính phòng lab.

**Bảng so sánh kết quả phân loại của AI (LLM) vs Thủ công (RE Lead):**

| Mã SUPL | Phân loại của AI (LLM) | Phân loại thủ công (RE Lead) | Kết quả | Nhận xét / Phân tích |
| :---: | :---: | :---: | :---: | :--- |
| `SUPL-NEW-01` | `U` (Usability) | `U` (Usability) | **Trùng khớp** | Rõ ràng thuộc tính dễ dùng, đa ngôn ngữ và accessibility. |
| `SUPL-NEW-02` | `Interface` (`+` trong FURPS+) | `Interface` (`+` trong FURPS+) | **Trùng khớp** | Yêu cầu tích hợp hệ thống ngoài qua chuẩn REST/OpenAPI. |
| `SUPL-NEW-03` | `R` (Reliability) | `R` (Reliability) | **Trùng khớp** | Chỉ số phục hồi sau sự cố (MTTR / Recoverability) thuộc Reliability. |
| `SUPL-NEW-04` | `S` (Supportability) | `S` (Supportability) | **Trùng khớp** | Khả năng kiểm thử (Testability) và bảo trì (Maintainability) thuộc Supportability. |
| `SUPL-NEW-05` | `U` (Usability) *(hoặc gợi ý `F`)* | `F` (Functionality — Security) | **Khác biệt** | AI dễ nhầm "tự động đăng xuất" là trải nghiệm người dùng (`U`), trong khi theo phân loại FURPS+ chuẩn thì bảo mật phiên (Session Security) thuộc nhóm `F` (Security). |

→ **Tỉ lệ chính xác của AI:** `4/5` (`80%`). Ở trường hợp ranh giới (`SUPL-NEW-05`), việc **con người kiểm duyệt (Cấp độ 2 AI-Assisted)** là bắt buộc để giữ phân loại nhất quán.

---

### 5.5.4. Báo cáo ngắn: Bài học rút ra khi dùng AI trong Quản lý Yêu cầu (CS-5.5d)

> **Bài học rút ra khi dùng AI trong Quản lý Yêu cầu — Tiềm năng, Giới hạn và Những điều cần cẩn trọng**
>
> Thực hành ứng dụng AI (LLM) vào dự án TMS cho thấy **tiềm năng rất lớn** trong việc giảm tải các tác vụ lặp lại của quản lý yêu cầu. AI giúp sinh nhanh bộ Acceptance Criteria theo chuẩn `Given-When-Then` chỉ trong vài giây, gợi ý các tình huống biên mà BA dễ bỏ sót (như tranh chấp đặt lịch đồng thời), phân loại sơ bộ yêu cầu phi chức năng theo FURPS+ đạt độ chính xác khoảng 80%, đồng thời hỗ trợ tóm tắt thảo luận dài và chuyển ngôn ngữ tự nhiên sang truy vấn JQL. Nhờ đó, BA và RE Lead có thêm thời gian tập trung vào việc trao đổi nghiệp vụ cốt lõi với stakeholder.
>
> Tuy nhiên, thực tế cũng bộc lộ những **giới hạn rõ rệt**. AI không tự nắm được quy chế nội bộ đặc thù của tổ chức nên thường "tự bịa" các tham số nghiệp vụ (như ngưỡng 12 giờ hủy lịch hay 14 ngày hiển thị lịch hẹn). Ở các yêu cầu nằm tại vùng giao thoa giữa hai nhóm (ví dụ bảo mật phiên và trải nghiệm người dùng), AI vẫn có thể phân loại lệch chuẩn. Ngoài ra, AI không thể chịu trách nhiệm giải trình trước hội đồng kiểm soát thay đổi (CCB) hay đáp ứng yêu cầu audit trail của CMMI nếu tự ý chỉnh sửa dữ liệu yêu cầu.
>
> Vì vậy, tổ chức **cần cẩn trọng** ở ba điểm: (1) Chỉ vận hành ở **Cấp độ 2 (AI-Assisted)** — AI đề xuất, BA/PO/RE Lead thẩm định và phê duyệt trước khi áp dụng, tuyệt đối chưa bật tự động hoàn toàn (Cấp độ 3) cho dữ liệu baseline; (2) Kiểm chứng mọi số liệu, ràng buộc pháp lý và quy chế nghiệp vụ do AI sinh ra; và (3) Không đưa thông tin nhạy cảm, dữ liệu cá nhân sinh viên hoặc tài liệu mật lên các dịch vụ LLM công cộng khi chưa có cơ chế bảo mật doanh nghiệp.
