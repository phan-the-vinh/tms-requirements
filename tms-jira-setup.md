# Hướng dẫn Thiết lập Jira Cloud RM cho Dự án TMS (ICTU)

Tài liệu cấu hình chuẩn để triển khai hệ thống Quản lý Yêu cầu (RM) trên **Jira Cloud** cho dự án **TMS — Hệ thống Quản lý Đào tạo (ICTU)** theo đúng Mục **5.4** và **5.7** (`chapter05.pdf`), đảm bảo đồng bộ dữ liệu yêu cầu với repository GitHub (`tms-github-setup.md`).

---

## 1. Khởi tạo Jira Project

1. Đăng nhập **Jira Cloud** → chọn **Projects → Create Project**.
2. Chọn template **Scrum** (phù hợp với mô hình **Hybrid** của TMS: quản lý theo Sprint kết hợp Release/Baseline).
3. Điền thông tin dự án:
   - **Project Name:** `TMS - Hệ thống Quản lý Đào tạo (ICTU)`
   - **Project Key:** `TMS` *(issue key tự động sinh dạng `TMS-1`, `TMS-2`, ...)*
   - **Template:** `Scrum` *(Company-managed project để tùy biến đầy đủ Custom Fields, Screens và Workflows)*
4. Nhấn **Create Project**.

---

## 2. Cấu hình Issue Types (theo Bảng 5.7)

### 2.1. Ánh xạ tháp yêu cầu `NEED → FEAT → UC → SUPL` vào Jira Issue Types

| Tầng tháp | Jira Issue Type | Nhãn / Quy ước bổ sung | Cách dùng trong dự án TMS |
| :--- | :--- | :--- | :--- |
| **NEED** | `Epic` | `NEED ID` tương ứng | Mỗi NEED là một Epic — đại diện cho mục tiêu nghiệp vụ lớn, kéo dài nhiều sprint |
| **FEAT** | `Story` | Label: `feature` | Mỗi FEAT là một Story mức cao, gắn Epic Link tới NEED cha và liên kết với các UC con |
| **UC** | `Story` | — | Mỗi UC (Use Case) là một User Story có đầy đủ Acceptance Criteria (`Given-When-Then`) |
| **SUPL** | `Task` | Label: `non-functional` | Mỗi SUPL là một Task kỹ thuật (FURPS+), liên kết với nhiều FEAT và UC |
| **Change Request** | `Change Request` *(Custom)* | — | Mỗi yêu cầu thay đổi sau baseline là một issue riêng chạy theo workflow CR |

### 2.2. Tạo Custom Issue Type `Change Request`
1. Vào **Project Settings → Issue Types → Add Issue Type**.
2. Điền thông tin:
   - **Name:** `Change Request`
   - **Description:** `Yêu cầu thay đổi yêu cầu đã được phê duyệt trước đó`
   - **Icon:** Chọn biểu tượng mũi tên vòng (hoặc biểu tượng thay đổi phù hợp).
3. Gán Issue Type `Change Request` vào Issue Type Scheme của dự án `TMS`.

---

## 3. Cấu hình 8 Custom Fields cho RE (theo Bảng 5.8)

Vào **Settings (⚙️) → Issues → Custom fields → Create custom field** (hoặc **Project Settings → Fields → Create Field**) và tạo đủ 8 trường sau:

| STT | Tên Field | Loại Field | Giá trị / Cách dùng |
| :-: | :--- | :--- | :--- |
| 1 | **NEED ID** | Select List (single) | `NEED-01`, `NEED-02`, `NEED-03`, `NEED-04` |
| 2 | **FEAT ID** | Select List (single) | `FEAT-01`, `FEAT-02`, `FEAT-03`, `FEAT-04`, `FEAT-05`, `FEAT-06`, `FEAT-07`, `FEAT-08` |
| 3 | **Kano Category** | Select List (single) | `Basic`, `Performance`, `Delighter`, `Indifferent`, `Reverse` |
| 4 | **MoSCoW Priority** | Select List (single) | `Must-have`, `Should-have`, `Could-have`, `Won't-have` |
| 5 | **Stakeholder** | Select List (multiple) | `Sinh viên`, `Giảng viên`, `Phòng Đào tạo`, `Ban Giám hiệu`, `Phụ huynh` |
| 6 | **FURPS+ Type** | Select List (single) | `F`, `U`, `R`, `P`, `S`, `Design`, `Implementation`, `Interface`, `Physical` |
| 7 | **Acceptance Criteria** | Text Field (multi-line) | Viết acceptance criteria dạng danh sách (`Given-When-Then`) |
| 8 | **Related UC / FEAT** | URL Field | Liên kết trực tiếp đến issue Jira liên quan (hoặc link tham chiếu chéo sang GitHub Issue) |

### Gắn Custom Fields vào Screens
Vào **Project Settings → Screens** và thêm các Custom Fields trên vào màn hình Create / Edit / View của từng Issue Type:
- **Epic Screen:** `NEED ID`, `MoSCoW Priority`, `Stakeholder`
- **Story Screen (FEAT & UC):** `NEED ID`, `FEAT ID`, `Kano Category`, `MoSCoW Priority`, `Stakeholder`, `Acceptance Criteria`, `Related UC / FEAT`
- **Task Screen (SUPL):** `NEED ID`, `FEAT ID`, `FURPS+ Type`, `MoSCoW Priority`, `Acceptance Criteria`, `Related UC / FEAT`
- **Change Request Screen:** `NEED ID`, `FEAT ID`, `MoSCoW Priority`, `Stakeholder`, `Related UC / FEAT`

---

## 4. Bảng nhập đồng bộ 9 Issues mẫu (từ `tms-github-setup.md`)

Tạo lần lượt 9 issue theo đúng thứ tự từ `TMS-1` đến `TMS-9` để ánh xạ 1-1 với GitHub Issues `#1` đến `#9`:

| Jira Key | GitHub Ref | Issue Type | Labels | Summary | Epic Link | Custom Fields chính | Issue Links (`relates to`) |
| :--- | :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **TMS-1** | `#1` | `Epic` | — | `NEED-01: Tự động hóa đăng ký môn học` | — | `NEED ID`: `NEED-01`<br>`MoSCoW`: `Must-have`<br>`Stakeholder`: `Sinh viên`, `Phòng Đào tạo`, `Ban Giám hiệu` | `relates to TMS-3`, `TMS-4`, `TMS-9` |
| **TMS-2** | `#2` | `Epic` | — | `NEED-02: Minh bạch thông tin đào tạo` | — | `NEED ID`: `NEED-02`<br>`MoSCoW`: `Must-have`<br>`Stakeholder`: `Sinh viên`, `Giảng viên`, `Phòng Đào tạo` | `relates to TMS-5` |
| **TMS-3** | `#3` | `Story` | `feature` | `FEAT-01: Đăng ký môn học trực tuyến` | `TMS-1` | `NEED ID`: `NEED-01`<br>`FEAT ID`: `FEAT-01`<br>`Kano`: `Performance`<br>`MoSCoW`: `Must-have`<br>`Stakeholder`: `Sinh viên`, `Phòng Đào tạo` | `relates to TMS-1`, `TMS-6`, `TMS-7`, `TMS-8`, `TMS-9` |
| **TMS-4** | `#4` | `Story` | `feature` | `FEAT-02: Xếp thời khóa biểu tự động` | `TMS-1` | `NEED ID`: `NEED-01`<br>`FEAT ID`: `FEAT-02`<br>`Kano`: `Performance`<br>`MoSCoW`: `Must-have`<br>`Stakeholder`: `Phòng Đào tạo`, `Giảng viên`, `Sinh viên` | `relates to TMS-1`, `TMS-9` |
| **TMS-5** | `#5` | `Story` | `feature` | `FEAT-03: Tra cứu chương trình đào tạo và lịch sử học tập` | `TMS-2` | `NEED ID`: `NEED-02`<br>`FEAT ID`: `FEAT-03`<br>`Kano`: `Basic`<br>`MoSCoW`: `Should-have`<br>`Stakeholder`: `Sinh viên`, `Giảng viên`, `Phòng Đào tạo` | `relates to TMS-2` |
| **TMS-6** | `#6` | `Story` | — | `UC-DK-01: Sinh viên đăng ký môn học` | `TMS-1` | `NEED ID`: `NEED-01`<br>`FEAT ID`: `FEAT-01`<br>`MoSCoW`: `Must-have`<br>`Stakeholder`: `Sinh viên`, `Phòng Đào tạo` | `relates to TMS-3`, `TMS-9` |
| **TMS-7** | `#7` | `Story` | — | `UC-DK-02: Sinh viên hủy đăng ký môn học` | `TMS-1` | `NEED ID`: `NEED-01`<br>`FEAT ID`: `FEAT-01`<br>`MoSCoW`: `Must-have`<br>`Stakeholder`: `Sinh viên`, `Phòng Đào tạo` | `relates to TMS-3`, `TMS-9` |
| **TMS-8** | `#8` | `Story` | — | `UC-DK-03: Sinh viên xem lịch sử đăng ký` | `TMS-1` | `NEED ID`: `NEED-01`<br>`FEAT ID`: `FEAT-01`<br>`MoSCoW`: `Should-have`<br>`Stakeholder`: `Sinh viên` | `relates to TMS-3`, `TMS-9` |
| **TMS-9** | `#9` | `Task` | `non-functional` | `SUPL-P-01: Hiệu năng — Phản hồi ≤ 2 giây với 5.000 CCU` | `TMS-1` | `NEED ID`: `NEED-01`<br>`FEAT ID`: `FEAT-01` *(liên kết thêm FEAT-02 qua Issue Links)*<br>`FURPS+ Type`: `P`<br>`MoSCoW`: `Must-have` | `relates to TMS-3`, `TMS-4`, `TMS-6`, `TMS-7`, `TMS-8` |

> **Lưu ý khi nhập `Acceptance Criteria` và `Description`:** Sao chép nguyên văn User Story và danh sách Acceptance Criteria (`Given-When-Then`) từ mục 3 của file [`tms-github-setup.md`](./tms-github-setup.md) vào trường **Description** và **Acceptance Criteria** của các issue `TMS-6`, `TMS-7`, `TMS-8`, `TMS-9` để đảm bảo **Single Source of Truth**.

---

## 5. Thiết kế Workflow `RE Lifecycle` & Workflow `Change Request`

### 5.1. Workflow `RE Lifecycle` — 7 trạng thái (cho `Story` và `Task`)

Vào **Project Settings → Workflows → Add Workflow**, đặt tên **`RE Lifecycle`**:

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> In_Analysis: Bắt đầu phân tích
    In_Analysis --> Specified: Hoàn tất đặc tả
    In_Analysis --> Rejected: Không khả thi
    Specified --> In_Analysis: Thay đổi yêu cầu
    Specified --> In_Development: Chuyển phát triển
    In_Development --> In_Review: Gửi kiểm thử / Review
    In_Review --> In_Development: Phát hiện Bug
    In_Review --> Done: Xác nhận đạt AC
    Done --> [*]
    Rejected --> [*]
```

*Ghi chú tên 7 trạng thái trên Jira:* `Proposed`, `In Analysis`, `Specified`, `In Development`, `In Review`, `Done`, `Rejected`.

### 5.2. Cấu hình Conditions, Validators và Post Functions

| Transition | Conditions (Ai được chuyển?) | Validators (Điều kiện bắt buộc) | Post Functions (Hành động tự động) |
| :--- | :--- | :--- | :--- |
| `Proposed → In Analysis` | Nhóm `ba-team`, `re-lead`, `po` | `NEED ID` không được để trống | Gán Assignee là BA đang nhận xử lý (nếu chưa gán) |
| `In Analysis → Specified` | **Chỉ nhóm `ba-team`** *(Permission Validator)* | 1. `Acceptance Criteria` không được để trống<br>2. `MoSCoW Priority` không được để trống<br>3. `FEAT ID` không được để trống | Cập nhật Resolution = Empty; gửi thông báo cho Dev Lead / PO |
| `In Analysis → Rejected` | Nhóm `po`, `re-lead` | Bắt buộc nhập Comment giải thích lý do từ chối | Đặt Resolution = `Won't Do` |
| `Specified → In Development` | Nhóm `dev-team`, `team-lead` | Issue đã được gán vào Sprint hoặc Release/Version hiện tại | Tự động assign cho Developer / Team Lead |
| `In Development → In Review` | Nhóm `dev-team` | Đã có liên kết Pull Request / Commit hoặc ghi chú build | Gửi thông báo cho nhóm `qa-team` sẵn sàng kiểm thử |
| `In Review → In Development` | Nhóm `qa-team` | Bắt buộc nhập Comment mô tả lỗi hoặc liên kết Bug issue (`is caused by`) | Chuyển Assignee lại cho Developer thực hiện |
| `In Review → Done` | **Chỉ `QA Lead`** (hoặc `po`) | Tất cả Sub-task kiểm thử đã hoàn thành, không còn Bug blocker mở | Tự động đặt Resolution = `Done` và ghi nhận ngày hoàn thành |

### 5.3. Workflow riêng cho Custom Issue Type `Change Request`

Tạo workflow riêng tên **`CR Lifecycle`** và gán cho Issue Type `Change Request`:

```text
Submitted → Impact Analysis → CCB Review → Approved / Rejected → Implemented → Verified → Closed
```

- **Submitted → Impact Analysis:** BA/RE Lead tiếp nhận CR, kiểm tra liên kết `Related UC / FEAT`.
- **Impact Analysis → CCB Review:** Validator bắt buộc hoàn thành đánh giá tác động (yêu cầu khác, thiết kế, test case, lịch trình).
- **CCB Review → Approved / Rejected:** Condition chỉ cho phép thành viên **CCB** (`PO`, `RE Lead`, `Tech Lead`) phê duyệt.
- **Approved → Implemented → Verified → Closed:** Dev cập nhật yêu cầu/code → QA xác minh → RE Lead đóng CR và cập nhật Baseline.

---

## 6. Bộ câu truy vấn JQL phát hiện Traceability GAP & Filter Subscription

### 6.1. Các câu truy vấn JQL chuẩn (Mục 5.4.7c)

```jql
-- 1. Tìm tất cả UC (Story) KHÔNG có FEAT ID
project = TMS AND type = Story AND "FEAT ID" IS EMPTY AND (labels IS EMPTY OR labels != feature)

-- 2. Tìm tất cả UC (Story) KHÔNG liên kết với Epic (NEED) nào
project = TMS AND type = Story AND "Epic Link" IS EMPTY AND (labels IS EMPTY OR labels != feature)

-- 3. Tìm tất cả SUPL (Task) KHÔNG có FURPS+ Type
project = TMS AND type = Task AND "FURPS+ Type" IS EMPTY AND labels = non-functional

-- 4. Tìm tất cả UC có MoSCoW = Must-have nhưng chưa được assign
project = TMS AND type = Story AND "MoSCoW Priority" = "Must-have" AND assignee IS EMPTY

-- 5. Tìm tất cả UC đang bị blocked trong giai đoạn phát triển
project = TMS AND type = Story AND status = "In Development" AND issueLinkType = "is blocked by"

-- 6. Đếm / liệt kê toàn bộ UC theo NEED-01
project = TMS AND type = Story AND "Epic Link" = TMS-1 AND (labels IS EMPTY OR labels != feature)

-- 7. Tìm UC đã Specified nhưng quá 2 tuần chưa chuyển sang In Development
project = TMS AND type = Story AND status = Specified AND updated <= -2w
```

*(Lưu ý: Trên Jira Cloud phiên bản mới, trường `"Epic Link"` có thể dùng `"Parent" = TMS-1` hoặc `"Parent" IS EMPTY` tùy cấu hình project.)*

### 6.2. Đặt lịch Filter Subscription gửi báo cáo GAP hàng tuần
1. Vào **Filters → View all issues → Switch to JQL**, nhập câu JQL số 1 (hoặc kết hợp các điều kiện GAP bằng `OR`).
2. Nhấn **Save as** → đặt tên Filter: **`TMS - Weekly Traceability GAP Report`**.
3. Nhấn **Details → New subscription**:
   - **Recipients:** Chọn nhóm `re-lead` và `po` (hoặc cá nhân RE Lead).
   - **Schedule:** `Days per week` → chọn **Monday**, lúc **08:30 AM**.
   - Tích chọn **Email this filter, even if there are no issues found** (để xác nhận hệ thống sạch GAP mỗi tuần).
4. Nhấn **Subscribe**.

---

## 7. Cấu hình Dashboard `"TMS - RE Dashboard"` (6 Gadgets — Mục 5.4.8a)

Vào **Dashboards → Create Dashboard**, đặt tên **`TMS - RE Dashboard`**, chia sẻ quyền xem (`Viewers`) cho toàn bộ team TMS và Ban Giám hiệu / PO. Thêm đủ **6 gadgets** sau:

| STT | Tên Gadget | Cấu hình nguồn dữ liệu | Mục đích & Đối tượng sử dụng |
| :-: | :--- | :--- | :--- |
| 1 | **Filter Results** | Filter: `project = TMS AND type = Story AND status in ("In Analysis", "Specified")` | Hiển thị các UC đang phân tích hoặc chờ Dev — giúp **BA** nắm rõ danh sách việc cần làm |
| 2 | **Two Dimensional Filter Statistics** | X-Axis: `Status` \| Y-Axis: `FEAT ID` | Ma trận UC theo FEAT (hàng) và Status (cột) — giúp **PO** biết FEAT nào sắp xong, FEAT nào còn tồn nhiều UC |
| 3 | **Pie Chart** | Statistic Type: `MoSCoW Priority` (lọc `project = TMS AND type = Story`) | Phân bố tỉ lệ `Must-have / Should-have / Could-have / Won't-have` — giúp **Sponsor / PO** kiểm soát phạm vi |
| 4 | **Issue Statistics** | Statistic Type: `Assignee` (lọc `project = TMS AND status != Done`) | Thống kê số lượng UC theo từng thành viên — giúp **RE Lead / Team Lead** cân bằng workload |
| 5 | **Created vs Resolved Chart** | Project: `TMS`, Period: `Weekly` | Biểu đồ xu hướng số UC tạo mới vs số UC hoàn thành mỗi tuần — phát hiện sớm tình trạng phình phạm vi (*scope creep*) |
| 6 | **Sprint Burndown Gadget** | Board: `TMS Scrum Board` | Theo dõi tiến độ hoàn thành UC/Story Points trong Sprint hiện tại so với đường lý tưởng |

