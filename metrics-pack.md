# Metrics Pack — DMR Driver Guard

## 00 — Dự án, persona, core job

### Dự án

Hệ thống DMR Driver Guard theo dõi và giám sát trạng thái buồn ngủ và mất tập trung của tài xế.

### Use case chính

Theo dõi trạng thái buồn ngủ và mất tập trung của tài xế trong những thời điểm có nguy cơ cao như ban đêm, sáng sớm hoặc sau nhiều giờ lái xe.

### Persona

Fleet Manager / Quản lý đội xe.

### Core job

“Tôi muốn biết tài xế có đang buồn ngủ hoặc mất tập trung trong những khung giờ và tình huống rủi ro hay không để sắp xếp lịch xe phù hợp.”

## 01 — Core Action Card

### Target user

Fleet Manager / Quản lý đội xe.

### Core job

Biết tài xế có buồn ngủ hoặc mất tập trung trong các khung giờ và tình huống rủi ro hay không.

### Core action

Fleet Manager rà soát các cảnh báo lặp lại theo tài xế và khung giờ để xác định xu hướng rủi ro, trao đổi với tài xế và sắp xếp lịch xe phù hợp.

### Object

Lịch sử cảnh báo, trạng thái tài xế và lịch hoạt động của xe.

### Preconditions

Hệ thống đã có dữ liệu cảnh báo theo tài xế, thời gian và lịch hoạt động của xe.

### Completion rule

Hành động hoàn tất khi Fleet Manager xác định được tài xế có xu hướng buồn ngủ hoặc mất tập trung và hoàn tất việc sắp xếp lịch xe phù hợp.

### Core value

Fleet Manager chủ động giảm nguy cơ tài xế lái xe khi buồn ngủ hoặc mất tập trung bằng cách sắp xếp lịch hoạt động phù hợp.

### Evidence of value

Lịch xe được điều chỉnh phù hợp và số cảnh báo lặp lại của tài xế giảm trong các ca tiếp theo.

### Candidate event

`driver_risk_review_completed`

### Tự kiểm 5 tiêu chí

| Tiêu chí | Kết quả | Lý do |
|---|---|---|
| Gần core value | Đạt | Giúp Fleet Manager tiến gần trực tiếp đến việc giảm rủi ro cho tài xế. |
| Có thể lặp lại | Đạt | Lặp lại khi xuất hiện cảnh báo hoặc ca lái mới. |
| Có thể quan sát | Đạt | Xác định được lúc rà soát và điều chỉnh lịch hoàn tất. |
| Có ý nghĩa | Đạt | Gắn với quyết định điều chỉnh lịch, không chỉ xem dữ liệu. |
| Có thể tác động | Đạt | Team có thể cải thiện dữ liệu, giao diện và quy trình xử lý. |

## 02 — Action Nature Card và kết luận cadence

### Action nature

Phản ứng theo sự kiện.

### Actor

Fleet Manager / Quản lý đội xe.

### Intent

Xác định tài xế hoặc khung giờ có rủi ro để trao đổi và sắp xếp lịch xe phù hợp.

### Trigger

Hệ thống ghi nhận nhiều cảnh báo buồn ngủ hoặc mất tập trung lặp lại theo tài xế, khung giờ hoặc ca lái.

### Effort

Xem lịch sử cảnh báo, đối chiếu với ca lái và trao đổi với tài xế trước khi điều chỉnh.

### Value timing

Value xuất hiện trễ, sau khi đủ dữ liệu cảnh báo và hoàn tất quyết định điều chỉnh lịch.

### State

Lịch sử cảnh báo, mẫu rủi ro, ghi nhận trao đổi và lịch xe đã điều chỉnh.

### Dependency

Phụ thuộc vào dữ liệu cảm biến/cảnh báo, lịch hoạt động, thông tin tài xế và khả năng điều chỉnh lịch.

### Repeat condition

Có cụm cảnh báo mới, tài xế đổi ca hoặc lịch hoạt động thay đổi.

### Kết luận cadence

Đối với Fleet Manager, core action rà soát cảnh báo lặp lại thường xuất hiện theo sự kiện vì nhu cầu chỉ phát sinh khi hệ thống ghi nhận dấu hiệu rủi ro. Do đó, nhịp đo phù hợp là theo sự kiện ở cấp tài xế và ca lái.

### Lý do cadence

Không chọn daily hoặc weekly làm nhịp hành động. Có thể tổng hợp báo cáo theo tuần vì ngưỡng đánh giá là 100 cảnh báo trong một tuần, nhưng core action vẫn được kích hoạt theo sự kiện.

## 03 — Metric System

### Activation metric

- **Start event:** Báo cáo tuần đầu tiên được tạo cho đội xe có ít nhất một tài xế hoạt động và dữ liệu cảnh báo hợp lệ.
- **Activation event:** `driver_risk_review_completed` sau khi Fleet Manager rà soát và ghi nhận quyết định xử lý hoặc sắp xếp lịch xe.
- **Time window:** Trong tuần hoạt động đầu tiên kể từ khi có báo cáo hợp lệ.

### Engagement metric

- **Frequency:** Số tuần có báo cáo rủi ro được rà soát và hoàn tất quyết định xử lý.
- **Breadth:** Tỷ lệ tài xế hoạt động trong tuần có báo cáo được rà soát trên tổng số tài xế đủ điều kiện.

### North Star Metric (NSM)

Tỷ lệ tài xế-tuần có dữ liệu đầy đủ, trong đó mọi trường hợp đạt từ 100 cảnh báo trong tuần được Fleet Manager rà soát và có quyết định sắp xếp lịch phù hợp.

### NSM formula

Số tài xế-tuần đủ điều kiện được rà soát và xử lý đúng chuẩn / Tổng số tài xế-tuần đủ điều kiện × 100%, đo theo tuần.

### Leading metrics

- Tỷ lệ đầy đủ dữ liệu báo cáo tuần — dự báo khả năng xác định đúng mẫu rủi ro.
- Tỷ lệ trường hợp vượt ngưỡng được rà soát — dự báo khả năng đạt NSM.
- Tỷ lệ trường hợp có quyết định lịch xe — cho biết rà soát đã dẫn tới hành động quản lý.

### Counter-metric

Tỷ lệ cảnh báo sai hoặc bị xác nhận không hợp lệ, để core action tăng nhưng chất lượng cảnh báo không xấu đi.

## 04 — Retention Definition

### Unit

Doanh nghiệp/đội xe có ít nhất một tài xế hoạt động và được theo dõi bằng hệ thống.

### Cohort entry

Tuần đầu tiên doanh nghiệp hoàn tất một lần rà soát rủi ro từ báo cáo có dữ liệu hợp lệ.

### Return event

Trong tuần tiếp theo, doanh nghiệp có ít nhất một báo cáo rủi ro được rà soát và hoàn tất quyết định xử lý.

### Window

Theo tuần hoạt động.

### Threshold

Được tính là quay lại khi có ít nhất một lần rà soát báo cáo trong tuần và mọi trường hợp từ 100 cảnh báo trở lên đã có quyết định xử lý hoặc sắp xếp lịch.

### Segment

Doanh nghiệp có đội xe hoạt động ban đêm, sáng sớm hoặc nhiều giờ liên tục và có dữ liệu theo dõi hợp lệ.

### Định nghĩa retention hoàn chỉnh

Retention theo tuần của doanh nghiệp/đội xe được tính khi, sau tuần đầu tiên hoàn tất rà soát rủi ro, doanh nghiệp tiếp tục có ít nhất một lần rà soát báo cáo và hoàn tất quyết định xử lý trong mỗi tuần hoạt động tiếp theo.

## 05 — Product Loop

### Loại loop

Event-response loop.

### Chu kỳ 1

**Natural trigger:** Kết thúc tuần hoạt động và có báo cáo hợp lệ; một tài xế đạt từ 100 cảnh báo trong tuần.

**Core action:** Fleet Manager rà soát báo cáo, xác định rủi ro và ghi nhận quyết định xử lý hoặc sắp xếp lịch xe.

**Immediate value:** Biết tài xế hoặc khung giờ có rủi ro và có quyết định điều chỉnh.

**Saved state / investment:** Lịch sử rủi ro, quyết định xử lý và lịch xe điều chỉnh được lưu lại.

### Metric hypothesis của chu kỳ 1

Nếu loop hoạt động, tỷ lệ tài xế-tuần được rà soát và xử lý đúng chuẩn sẽ tăng trong 4 tuần vì mỗi báo cáo và cảnh báo vượt ngưỡng đều dẫn tới quyết định quản lý có thể ghi nhận.

### Chu kỳ 2

**Next natural trigger:** Xuất hiện tuần hoạt động mới hoặc cụm cảnh báo mới sau khi lịch xe được điều chỉnh.

**Core action tiếp theo:** Fleet Manager xem báo cáo mới, so sánh với trạng thái trước đó và tiếp tục điều chỉnh khi rủi ro vẫn vượt ngưỡng.

**Repeat value:** Doanh nghiệp duy trì việc phát hiện sớm và giảm trường hợp tài xế hoạt động trong thời điểm rủi ro.

### Metric hypothesis của chu kỳ 2

Nếu loop hoạt động, retention theo tuần của doanh nghiệp/đội xe sẽ tăng trong 4–8 tuần vì báo cáo mới và trạng thái rủi ro tạo ra lý do tự nhiên để Fleet Manager quay lại xử lý.

## 06 — Tracking nhanh

| Tên event | Ý nghĩa | Thời điểm ghi nhận | Metric sử dụng |
|---|---|---|---|
| `weekly_driver_report_generated` | Báo cáo tuần được tạo với dữ liệu hợp lệ | Khi hệ thống hoàn tất báo cáo | Activation start; tỷ lệ đầy đủ dữ liệu |
| `driver_alert_threshold_reached` | Tài xế đạt từ 100 cảnh báo trong tuần | Khi tổng cảnh báo chuyển từ dưới 100 lên từ 100 trở lên | Tỷ lệ trường hợp vượt ngưỡng |
| `driver_risk_review_completed` | Fleet Manager hoàn tất rà soát và quyết định xử lý | Sau khi lưu quyết định, không phải lúc mở báo cáo | Activation; engagement; retention; tỷ lệ cảnh báo sai |
| `driver_schedule_adjustment_recorded` | Lịch xe được lưu với điều chỉnh phù hợp | Khi thay đổi lịch lưu thành công | Tỷ lệ trường hợp có quyết định lịch xe |
| `fleet_weekly_risk_review_completed` | Hoàn tất rà soát báo cáo tuần của đội xe | Khi báo cáo và các trường hợp cần xử lý đã có quyết định | NSM; retention |

### Metric mapping

Mỗi event trên map về ít nhất một metric ở mục 03. Không tracking click mở báo cáo hoặc reload nếu không tạo ra trạng thái hoàn tất.

### Acceptance criteria 1

Với mỗi cặp `driver_id` và `week_start`, chỉ ghi `driver_alert_threshold_reached` khi tổng cảnh báo chuyển từ dưới 100 lên từ 100 trở lên. Reload, retry hoặc autosave không tạo event trùng.

### Acceptance criteria 2

Chỉ ghi `driver_risk_review_completed` sau khi Fleet Manager lưu thành công quyết định xử lý. Mở báo cáo hoặc tải lại trang không tạo event; retry cùng `review_id` chỉ giữ một event.

## 07 — Revision

### Thay đổi lớn

Tinh chỉnh core action và làm rõ cadence từ hành vi xem cảnh báo sang quy trình rà soát–điều chỉnh theo sự kiện.

### Lý do thay đổi

Xem dữ liệu chỉ là thao tác giao diện, chưa chứng minh Fleet Manager nhận được value. Core action cần bao gồm xác định xu hướng rủi ro và hoàn tất quyết định sắp xếp lịch. Cadence theo sự kiện phù hợp với thời điểm cảnh báo phát sinh; báo cáo tuần chỉ là window tổng hợp do ngưỡng đánh giá là 100 cảnh báo trong một tuần.
