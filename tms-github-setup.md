# Hướng dẫn Thiết lập GitHub RM cho Dự án TMS (ICTU)

Tài liệu cấu hình chuẩn cho repository `tms-requirements` theo Mục 5.3 (`chapter05.pdf`), bao gồm: **21 Labels**, **3 Milestones**, **9 Issues mẫu** (2 NEED, 3 FEAT, 3 UC, 1 SUPL) có liên kết Task List `NEED → FEAT → UC → SUPL`, và hướng dẫn **Kanban 6 cột + Built-in Automation**.

---

## 1. Bộ 21 Labels (5 nhóm theo Bảng 5.5)

Truy cập **Issues → Labels → New label** và tạo đủ 21 nhãn sau:

| STT | Nhóm | Tên Label | Mã màu | Mô tả / Cách dùng |
| :-: | :--- | :--- | :---: | :--- |
| 1 | **Loại yêu cầu** | `feature` | `#0E8A16` | FEAT — Tính năng sản phẩm |
| 2 | Loại yêu cầu | `use-case` | `#1D76DB` | UC — Ca sử dụng |
| 3 | Loại yêu cầu | `non-functional` | `#F9D0C4` | SUPL — Yêu cầu phi chức năng |
| 4 | Loại yêu cầu | `bug` | `#D73A4A` | Bug report — Báo cáo lỗi |
| 5 | Loại yêu cầu | `change-request` | `#B60205` | CR — Yêu cầu thay đổi |
| 6 | **Mức NEED** | `NEED-01` | `#0B2E59` | Tự động hóa đăng ký môn học |
| 7 | Mức NEED | `NEED-02` | `#0B2E59` | Minh bạch thông tin đào tạo |
| 8 | Mức NEED | `NEED-03` | `#0B2E59` | Cảnh báo học vụ sớm |
| 9 | **Ưu tiên** | `P0-Critical` | `#B60205` | Must-have, blocker |
| 10 | Ưu tiên | `P1-High` | `#D93F0B` | Must-have (nhưng không blocker) |
| 11 | Ưu tiên | `P2-Medium` | `#FBCA04` | Should-have |
| 12 | Ưu tiên | `P3-Low` | `#0E8A16` | Could-have / Nice-to-have |
| 13 | **Trạng thái** | `needs-analysis` | `#5319E7` | Cần BA phân tích |
| 14 | Trạng thái | `ready-for-dev` | `#006B75` | Đã sẵn sàng để dev code |
| 15 | Trạng thái | `in-progress` | `#FBCA04` | Đang được thực hiện |
| 16 | Trạng thái | `blocked` | `#D73A4A` | Bị chặn bởi dependency |
| 17 | **FURPS+** | `FURPS-F` | `#BFDADC` | Functionality |
| 18 | FURPS+ | `FURPS-U` | `#BFDADC` | Usability |
| 19 | FURPS+ | `FURPS-R` | `#BFDADC` | Reliability |
| 20 | FURPS+ | `FURPS-P` | `#BFDADC` | Performance |
| 21 | FURPS+ | `FURPS-S` | `#BFDADC` | Supportability |

### Lệnh tạo nhanh 21 Labels bằng GitHub CLI (`gh`)

```bash
# Loại yêu cầu (5)
gh label create "feature"        --color "0E8A16" --description "FEAT - Tính năng sản phẩm" --force
gh label create "use-case"       --color "1D76DB" --description "UC - Ca sử dụng" --force
gh label create "non-functional" --color "F9D0C4" --description "SUPL - Yêu cầu phi chức năng" --force
gh label create "bug"            --color "D73A4A" --description "Bug report" --force
gh label create "change-request" --color "B60205" --description "CR - Yêu cầu thay đổi" --force

# Mức NEED (3)
gh label create "NEED-01" --color "0B2E59" --description "Tự động hóa đăng ký môn học" --force
gh label create "NEED-02" --color "0B2E59" --description "Minh bạch thông tin đào tạo" --force
gh label create "NEED-03" --color "0B2E59" --description "Cảnh báo học vụ sớm" --force

# Ưu tiên (4)
gh label create "P0-Critical" --color "B60205" --description "Must-have, blocker" --force
gh label create "P1-High"     --color "D93F0B" --description "Must-have (không blocker)" --force
gh label create "P2-Medium"   --color "FBCA04" --description "Should-have" --force
gh label create "P3-Low"      --color "0E8A16" --description "Could-have / Nice-to-have" --force

# Trạng thái (4)
gh label create "needs-analysis" --color "5319E7" --description "Cần BA phân tích" --force
gh label create "ready-for-dev"  --color "006B75" --description "Đã sẵn sàng để dev code" --force
gh label create "in-progress"    --color "FBCA04" --description "Đang được thực hiện" --force
gh label create "blocked"        --color "D73A4A" --description "Bị chặn bởi dependency" --force

# FURPS+ (5)
gh label create "FURPS-F" --color "BFDADC" --description "FURPS+ Functionality" --force
gh label create "FURPS-U" --color "BFDADC" --description "FURPS+ Usability" --force
gh label create "FURPS-R" --color "BFDADC" --description "FURPS+ Reliability" --force
gh label create "FURPS-P" --color "BFDADC" --description "FURPS+ Performance" --force
gh label create "FURPS-S" --color "BFDADC" --description "FURPS+ Supportability" --force
```

---

## 2. Bộ 3 Milestones (theo Bảng 5.6)

Truy cập **Issues → Milestones → New Milestone** và tạo 3 mốc baseline theo giai đoạn của dự án TMS (12 tháng):

| Milestone | Thời gian dự kiến | Mô tả phạm vi (Baseline) |
| :--- | :---: | :--- |
| **Phase 1 — MVP** | Tháng 1–4 | `NEED-01` + `FEAT-01`, `FEAT-02`, `FEAT-04`. Các UC cốt lõi: Đăng ký môn học, Xếp TKB, Đăng nhập & Xác thực. |
| **Phase 2 — Enhanced** | Tháng 5–8 | `NEED-02` + `FEAT-03`. Các UC mở rộng: Tra cứu CTĐT, Xem lịch sử học tập, Dashboard đào tạo. |
| **Phase 3 — Advanced** | Tháng 9–12 | `NEED-03` + `FEAT-05`. Các UC nâng cao: Cảnh báo học vụ sớm, Báo cáo phân tích, AI suggestions. |

---

## 3. Bộ Issues mẫu (2 NEED, 3 FEAT, 3 UC + SUPL-P-01)

Thứ tự tạo issue theo đúng số `#1` đến `#9` để các liên kết Task List và cross-reference khớp hoàn toàn:

---

### Issue `#1` — NEED-01
- **Title:** `[NEED] NEED-01: Tự động hóa đăng ký môn học`
- **Labels:** `NEED-01`, `P0-Critical`, `ready-for-dev`
- **Milestone:** `Phase 1 — MVP`

```markdown
## Mục tiêu nghiệp vụ
Tự động hóa quy trình đăng ký môn học và xếp thời khóa biểu cho sinh viên ICTU, giảm thời gian xử lý đăng ký từ 5 ngày xuống dưới 1 ngày và giảm tỉ lệ sai sót từ 3% xuống dưới 0.1%.

## Stakeholder chính
- Sinh viên (Primary)
- Phòng Đào tạo (Primary)
- Ban Giám hiệu (Sponsor)

## Các FEAT liên quan (Task List)
- [ ] #3 FEAT-01: Đăng ký môn học trực tuyến
- [ ] #4 FEAT-02: Xếp thời khóa biểu tự động

## Yêu cầu phi chức năng liên quan
- [ ] #9 SUPL-P-01: Hiệu năng — Phản hồi ≤ 2 giây với 5.000 CCU
```

---

### Issue `#2` — NEED-02
- **Title:** `[NEED] NEED-02: Minh bạch thông tin đào tạo`
- **Labels:** `NEED-02`, `P1-High`, `needs-analysis`
- **Milestone:** `Phase 2 — Enhanced`

```markdown
## Mục tiêu nghiệp vụ
Cung cấp cổng thông tin minh bạch giúp sinh viên, giảng viên và phụ huynh tra cứu chương trình đào tạo (CTĐT), tiến độ tích lũy tín chỉ và lịch sử học tập theo thời gian thực.

## Stakeholder chính
- Sinh viên (Primary)
- Giảng viên / Cố vấn học tập (Secondary)
- Phòng Đào tạo (Secondary)

## Các FEAT liên quan (Task List)
- [ ] #5 FEAT-03: Tra cứu chương trình đào tạo và lịch sử học tập
```

---

### Issue `#3` — FEAT-01
- **Title:** `[FEAT] FEAT-01: Đăng ký môn học trực tuyến`
- **Labels:** `feature`, `NEED-01`, `P0-Critical`, `in-progress`
- **Milestone:** `Phase 1 — MVP`

```markdown
## NEED liên quan
- NEED ID: NEED-01
- Mô tả NEED: Tự động hóa đăng ký môn học, giảm thời gian từ 5 ngày xuống < 1 ngày
- Issue NEED cha: #1

## Mô tả FEAT
Cho phép sinh viên chọn môn từ danh sách lớp học phần được mở trong học kỳ. Hệ thống tự động kiểm tra điều kiện tiên quyết, sĩ số còn trống và trùng lịch trước khi xác nhận đăng ký.

## Stakeholder được hưởng lợi
- Sinh viên (Primary)
- Phòng Đào tạo (Secondary)

## Các UC liên quan (Task List)
- [ ] #6 UC-DK-01: Sinh viên đăng ký môn học
- [ ] #7 UC-DK-02: Sinh viên hủy đăng ký môn học
- [ ] #8 UC-DK-03: Sinh viên xem lịch sử đăng ký

## Tiêu chí chấp nhận (Acceptance Criteria)
- [ ] Sinh viên thực hiện trọn vẹn luồng đăng ký, hủy và xem lịch sử trực tuyến không cần giấy tờ
- [ ] Hệ thống tự động chặn 100% trường hợp vi phạm tiên quyết, quá sĩ số hoặc trùng lịch

## Phân loại Kano
Performance — càng mượt, càng nhanh, sinh viên càng hài lòng.

## Phụ thuộc (Dependencies)
- Phụ thuộc vào FEAT-04: Quản lý danh mục môn học
- Phụ thuộc vào FEAT-00: Đăng nhập & Xác thực
```

---

### Issue `#4` — FEAT-02
- **Title:** `[FEAT] FEAT-02: Xếp thời khóa biểu tự động`
- **Labels:** `feature`, `NEED-01`, `P1-High`, `needs-analysis`
- **Milestone:** `Phase 1 — MVP`

```markdown
## NEED liên quan
- NEED ID: NEED-01
- Mô tả NEED: Tự động hóa quy trình đăng ký và sắp xếp lịch học không xung đột
- Issue NEED cha: #1

## Mô tả FEAT
Hỗ trợ Phòng Đào tạo sinh thời khóa biểu tự động dựa trên ràng buộc phòng học, lịch giảng viên và danh sách lớp học phần, đồng thời xuất lịch cá nhân cho sinh viên sau khi đăng ký.

## Stakeholder được hưởng lợi
- Phòng Đào tạo (Primary)
- Giảng viên & Sinh viên (Secondary)

## Các UC liên quan (Task List)
- [ ] (Sẽ bổ sung UC-TKB-01: Sinh thời khóa biểu tự động)
- [ ] (Sẽ bổ sung UC-TKB-02: Xem thời khóa biểu cá nhân theo tuần)

## Tiêu chí chấp nhận (Acceptance Criteria)
- [ ] Thời khóa biểu sinh ra không có xung đột phòng học hoặc trùng ca giảng viên
- [ ] Cho phép cán bộ đào tạo điều chỉnh thủ công và kiểm tra xung đột tức thời

## Phân loại Kano
Performance

## Phụ thuộc (Dependencies)
- Phụ thuộc vào FEAT-04: Quản lý danh mục môn học
```

---

### Issue `#5` — FEAT-03
- **Title:** `[FEAT] FEAT-03: Tra cứu chương trình đào tạo và lịch sử học tập`
- **Labels:** `feature`, `NEED-02`, `P2-Medium`, `needs-analysis`
- **Milestone:** `Phase 2 — Enhanced`

```markdown
## NEED liên quan
- NEED ID: NEED-02
- Mô tả NEED: Minh bạch thông tin đào tạo cho sinh viên và giảng viên
- Issue NEED cha: #2

## Mô tả FEAT
Cho phép sinh viên tra cứu khung chương trình đào tạo theo khóa/ngành, đối chiếu các môn đã hoàn thành, môn đang học và số tín chỉ còn thiếu để tốt nghiệp.

## Stakeholder được hưởng lợi
- Sinh viên (Primary)
- Cố vấn học tập / Phòng Đào tạo (Secondary)

## Các UC liên quan (Task List)
- [ ] (Sẽ bổ sung UC-CTDT-01: Tra cứu khung chương trình đào tạo)
- [ ] (Sẽ bổ sung UC-CTDT-02: Theo dõi tiến độ tích lũy tín chỉ)

## Tiêu chí chấp nhận (Acceptance Criteria)
- [ ] Hiển thị chính xác 100% môn học bắt buộc, tự chọn và điều kiện tiên quyết theo khóa
- [ ] Cho phép xuất bảng tiến độ học tập định dạng PDF

## Phân loại Kano
Basic

## Phụ thuộc (Dependencies)
- Phụ thuộc vào FEAT-04: Quản lý danh mục môn học
```

---

### Issue `#6` — UC-DK-01
- **Title:** `[UC] UC-DK-01: Sinh viên đăng ký môn học`
- **Labels:** `use-case`, `NEED-01`, `P0-Critical`, `in-progress`
- **Milestone:** `Phase 1 — MVP`

```markdown
## User Story
**Là một** sinh viên,
**tôi muốn** chọn môn học từ danh sách lớp học phần được mở và đăng ký trực tuyến,
**để** tôi có thể hoàn thành việc đăng ký môn học cho học kỳ mà không cần đến Phòng Đào tạo.

## FEAT liên quan
- FEAT ID: FEAT-01 (#3 — Đăng ký môn học trực tuyến)

## Acceptance Criteria (Given-When-Then)
- [ ] **Given** sinh viên đã đăng nhập trong thời gian mở cổng đăng ký **When** mở chức năng "Đăng ký môn học" **Then** hệ thống hiển thị danh sách lớp học phần được mở kèm sĩ số còn trống và lịch học.
- [ ] **Given** sinh viên chọn một lớp học phần đạt đủ điều kiện tiên quyết, còn chỗ và không trùng lịch **When** nhấn "Đăng ký" **Then** hệ thống ghi nhận đăng ký thành công, trừ 1 chỗ trống và gửi email xác nhận trong vòng 5 phút.
- [ ] **Given** sinh viên chưa hoàn thành môn tiên quyết **When** nhấn "Đăng ký" **Then** hệ thống từ chối và hiển thị rõ tên mã môn tiên quyết còn thiếu.
- [ ] **Given** lớp học phần trùng lịch với môn đã đăng ký **When** nhấn "Đăng ký" **Then** hệ thống chặn đăng ký và đề xuất các lớp học phần khác cùng môn không trùng lịch.
- [ ] **Given** lớp học phần đã hết sĩ số **When** nhấn "Đăng ký" **Then** hệ thống thông báo hết chỗ và đề xuất tham gia danh sách chờ (Waitlist).

## Main Flow (Happy Path)
1. Sinh viên chọn chức năng "Đăng ký môn học".
2. Hệ thống hiển thị danh sách lớp học phần được mở cho học kỳ hiện tại.
3. Sinh viên chọn lớp học phần và nhấn "Đăng ký".
4. Hệ thống tự động kiểm tra điều kiện tiên quyết, sĩ số còn trống và trùng lịch.
5. Hệ thống xác nhận đăng ký thành công, cập nhật thời khóa biểu và gửi email xác nhận.

## Exception Flows
1. **Không đủ điều kiện tiên quyết:** Hiển thị thông báo cụ thể tên môn tiên quyết chưa đạt.
2. **Trùng lịch:** Hiển thị ca bị trùng và đề xuất lớp học phần khác (nếu có).
3. **Hết chỗ:** Đề xuất đưa sinh viên vào danh sách chờ (Waitlist).

## Pre-conditions
- Sinh viên đã đăng nhập thành công và không bị khóa tài khoản học phí.
- Đang nằm trong khung thời gian mở đợt đăng ký môn học của học kỳ.

## Post-conditions
- Bản ghi đăng ký môn học được lưu trong CSDL với trạng thái `Confirmed`.
- Sĩ số lớp học phần tăng thêm 1 và email xác nhận được đẩy vào hàng đợi gửi.

## Special Requirements (FURPS+)
- #9 SUPL-P-01: Thời gian phản hồi ≤ 2 giây với tối đa 5.000 người dùng đồng thời (CCU).
```

---

### Issue `#7` — UC-DK-02
- **Title:** `[UC] UC-DK-02: Sinh viên hủy đăng ký môn học`
- **Labels:** `use-case`, `NEED-01`, `P1-High`, `ready-for-dev`
- **Milestone:** `Phase 1 — MVP`

```markdown
## User Story
**Là một** sinh viên,
**tôi muốn** hủy đăng ký một lớp học phần đã chọn trong thời hạn cho phép,
**để** tôi có thể điều chỉnh kế hoạch học tập và nhường chỗ cho sinh viên khác.

## FEAT liên quan
- FEAT ID: FEAT-01 (#3 — Đăng ký môn học trực tuyến)

## Acceptance Criteria (Given-When-Then)
- [ ] **Given** sinh viên đang trong thời hạn cho phép điều chỉnh đăng ký **When** chọn "Hủy đăng ký" và xác nhận **Then** hệ thống xóa bản ghi đăng ký, hoàn trả 1 chỗ trống cho lớp học phần và cập nhật tổng số tín chỉ.
- [ ] **Given** việc hủy môn làm tổng số tín chỉ đăng ký xuống dưới mức tối thiểu quy định **When** nhấn xác nhận hủy **Then** hệ thống hiển thị cảnh báo ràng buộc tín chỉ tối thiểu trước khi cho phép tiếp tục.
- [ ] **Given** đã hết thời hạn hủy đăng ký môn học **When** sinh viên truy cập danh sách môn đã đăng ký **Then** nút "Hủy đăng ký" bị vô hiệu hóa và hiển thị thông báo quá hạn.

## Main Flow (Happy Path)
1. Sinh viên mở danh sách lớp học phần đã đăng ký trong học kỳ.
2. Sinh viên nhấn nút "Hủy đăng ký" tại lớp học phần mong muốn.
3. Hệ thống hiển thị hộp thoại xác nhận (kèm cảnh báo nếu ảnh hưởng tín chỉ tối thiểu).
4. Sinh viên xác nhận hủy.
5. Hệ thống cập nhật trạng thái hủy, hoàn lại sĩ số lớp và ghi log lịch sử.

## Exception Flows
1. **Quá hạn hủy đăng ký:** Hệ thống vô hiệu hóa thao tác hủy và hướng dẫn liên hệ Phòng Đào tạo.
2. **Môn học bắt buộc khóa cứng:** Hệ thống thông báo không được phép tự hủy.

## Pre-conditions
- Sinh viên đã đăng nhập và có ít nhất 1 lớp học phần ở trạng thái `Confirmed` trong học kỳ hiện tại.

## Post-conditions
- Lớp học phần chuyển sang trạng thái `Cancelled`, sĩ số lớp giảm 1 và có thể kích hoạt thông báo cho sinh viên trong danh sách chờ.

## Special Requirements (FURPS+)
- #9 SUPL-P-01: Thời gian phản hồi ≤ 2 giây trong giờ cao điểm đăng ký.
```

---

### Issue `#8` — UC-DK-03
- **Title:** `[UC] UC-DK-03: Sinh viên xem lịch sử đăng ký`
- **Labels:** `use-case`, `NEED-01`, `P2-Medium`, `needs-analysis`
- **Milestone:** `Phase 1 — MVP`

```markdown
## User Story
**Là một** sinh viên,
**tôi muốn** xem lại toàn bộ lịch sử thao tác đăng ký và hủy môn học theo từng học kỳ,
**để** tôi có thể đối chiếu bằng chứng đăng ký khi cần khiếu nại hoặc kiểm tra học phí.

## FEAT liên quan
- FEAT ID: FEAT-01 (#3 — Đăng ký môn học trực tuyến)

## Acceptance Criteria (Given-When-Then)
- [ ] **Given** sinh viên đã đăng nhập **When** truy cập mục "Lịch sử đăng ký" và chọn học kỳ **Then** hệ thống hiển thị danh sách thao tác (Đăng ký / Hủy) kèm mã lớp, thời gian chính xác đến giây và trạng thái xử lý.
- [ ] **Given** sinh viên muốn lưu trữ bằng chứng **When** nhấn "Xuất phiếu đăng ký (PDF)" **Then** hệ thống tải về file PDF chứa danh sách môn đã chốt và mã xác thực điện tử.
- [ ] **Given** học kỳ được chọn chưa có thao tác đăng ký nào **When** tải dữ liệu **Then** hệ thống hiển thị trạng thái rỗng rõ ràng ("Chưa có lịch sử đăng ký cho học kỳ này").

## Main Flow (Happy Path)
1. Sinh viên chọn mục "Lịch sử đăng ký".
2. Sinh viên chọn học kỳ cần tra cứu (mặc định là học kỳ hiện tại).
3. Hệ thống truy vấn audit log đăng ký và hiển thị theo thứ tự thời gian giảm dần.
4. Sinh viên có thể lọc theo trạng thái hoặc xuất file PDF.

## Exception Flows
1. **Lỗi sinh file PDF:** Hệ thống thông báo lỗi tạm thời và cho phép thử lại.

## Pre-conditions
- Sinh viên đã đăng nhập vào hệ thống TMS.

## Post-conditions
- Không làm thay đổi dữ liệu đăng ký (chỉ đọc).

## Special Requirements (FURPS+)
- #9 SUPL-P-01: Phản hồi truy vấn lịch sử ≤ 2 giây.
```

---

### Issue `#9` — SUPL-P-01
- **Title:** `[SUPL] SUPL-P-01: Hiệu năng — Phản hồi ≤ 2 giây với 5.000 CCU`
- **Labels:** `non-functional`, `FURPS-P`, `NEED-01`, `P0-Critical`, `ready-for-dev`
- **Milestone:** `Phase 1 — MVP`

```markdown
## Loại SUPL
Performance (`FURPS-P`)

## FEAT & UC liên quan
- FEAT-01 (#3): Đăng ký môn học trực tuyến
- FEAT-02 (#4): Xếp thời khóa biểu tự động
- UC liên quan: #6 (UC-DK-01), #7 (UC-DK-02), #8 (UC-DK-03)

## Mô tả
Hệ thống phải phản hồi trong `<= 2 giây` với tối đa `5.000` người dùng đồng thời (CCU) trong giờ cao điểm mở cổng đăng ký môn học.

## Acceptance Criteria
- [ ] **Given** môi trường staging tương đương production chạy tải 5.000 CCU bằng JMeter **When** chạy kịch bản đăng ký môn học trong 30 phút **Then** thời gian phản hồi trung bình `<= 2s`, percentile 95 `<= 3s` và tỉ lệ lỗi `< 0.1%`.
- [ ] **Given** chuẩn bị mở đợt đăng ký môn học mới **When** QA chạy load test định kỳ **Then** báo cáo hiệu năng đạt chuẩn được đính kèm trước ngày mở cổng ít nhất 3 ngày.

## Cách kiểm thử
- Dùng JMeter script `tests/performance/registration-load-test.jmx`.
- Chạy trên môi trường staging có cấu hình tương đương production.
```

---

## 4. Hướng dẫn thiết lập Kanban 6 cột & Built-in Automation

### Bước 4.1: Tạo GitHub Project (Kanban 6 cột)
1. Vào tab **Projects → New Project → chọn template Kanban**.
2. Đặt tên Project: **`TMS — Requirement Tracker`**.
3. Cấu hình lại trường **Status** để có đủ **6 cột**:
   1. `Backlog`
   2. `In Analysis`
   3. `Specified`
   4. `In Development`
   5. `In Review`
   6. `Done`
4. (Khuyến nghị) Thêm Custom Field dạng Single Select tên **`Priority`** (`P0-Critical`, `P1-High`, `P2-Medium`, `P3-Low`) trong Project để sắp xếp ưu tiên trực quan.

### Bước 4.2: Thiết lập Built-in Automation (không cần code)
Trong trang Project `TMS — Requirement Tracker`, mở menu **`⋯` → Workflows** và bật/cấu hình 4 quy tắc sau:

| Quy tắc Built-in Automation | Sự kiện kích hoạt (Trigger) | Hành động tự động (Action) |
| :--- | :--- | :--- |
| **Auto-add to project** | Issue mới được tạo trong repo `tms-requirements` với bộ lọc `is:issue label:use-case,feature,non-functional` | Tự động thêm vào board, đặt Status = **`Backlog`** |
| **Item closed** | Issue được đóng (`closed`) | Tự động chuyển sang cột **`Done`** |
| **Pull request merged** | PR liên kết với issue được merge | Tự động chuyển issue sang cột **`In Review`** |
| **Item reopened** | Issue được mở lại (`reopened`) | Tự động chuyển về cột **`In Analysis`** |

### Bước 4.3: Kiểm tra hoạt động Traceability tự động
- Vào tab **Actions → Check Traceability → Run workflow** để chạy kiểm tra thủ công bất kỳ lúc nào (ngoài lịch tự động 9h sáng thứ Hai hàng tuần).
- Nếu có bất kỳ issue nào gắn label `use-case` mà thiếu dòng `FEAT ID:` trong nội dung, workflow sẽ phát cảnh báo (`::warning::`) và liệt kê chính xác danh sách `UC #<number>: <title>`.

