# TMS — Hệ thống Quản lý Đào tạo (ICTU)

**Bài thực hành Chương 5, mục 5.3 & 5.4 — Quản lý yêu cầu**

> Repository của môn **Phân tích và Quản lý Yêu cầu (AMS331)**. Case study TMS dùng để thực hành quản lý yêu cầu, **không phải** mã nguồn ứng dụng đã triển khai.

## Thông tin dự án
- **Thời gian:** 12 tháng
- **Nhóm:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Phương pháp:** Hybrid (upfront planning + Agile/Scrum)

## Phân cấp yêu cầu
| Cấp | Cách quản lý trong GitHub |
|---|---|
| NEED | Issue mô tả mục tiêu kinh doanh; gắn label `NEED-01`, `NEED-02`, … |
| FEAT | Epic issue có label `feature`, checklist liên kết UC |
| UC | User Story issue có label `use-case`, ghi FEAT ID và link tới FEAT |
| SUPL | Issue có label `non-functional` + `FURPS-F/U/R/P/S` |

## Vòng đời yêu cầu
**Backlog → In Analysis → Specified → In Development → In Review → Done**

| Trạng thái | Ý nghĩa |
|---|---|
| Backlog | Ghi nhận, chưa vào sprint hiện tại |
| In Analysis | BA phân tích, làm rõ |
| Specified | Đủ đặc tả và acceptance criteria |
| In Development | Developer triển khai |
| In Review | QA kiểm thử, PR review |
| Done | Hoàn thành, đã xác minh |

## Mục 5.3 — GitHub Issues & Projects
- [Issue Templates](.github/ISSUE_TEMPLATE) — 4 loại: Feature, User Story, Bug, Change Request
- [Danh mục Labels và Milestones](docs/labels.md)
- [Danh sách Issues thực hành](docs/github-issues.md)
- [Traceability Matrix](docs/traceability.md)
- [GitHub Actions](.github/workflows/) — gán nhãn và kiểm tra GAP theo tuần
- [Hướng dẫn hoàn thành trên GitHub](docs/github-setup.md)

**Ba mốc theo sách:** Phase 1 — MVP (tháng 1–4); Phase 2 — Enhanced (tháng 5–8); Phase 3 — Advanced (tháng 9–12).

Để dùng GitHub Projects, tạo board **TMS — Requirement Tracker** với 6 trạng thái như trên. Cài Built-in Automation: **Auto-add** các issue nhãn `use-case`, **Item closed → Done**. Phần thiết lập Project cần thao tác trong GitHub Projects.

## Mục 5.4 — Jira
- [Hướng dẫn Jira RM](docs/jira-setup.md): Scrum project `TMS`, Epic/Story/Task/Change Request, custom fields, 7 trạng thái, traceability, JQL, dashboard, subscription.
- Các tệp trong repo chỉ hướng dẫn và chứa nội dung mẫu; **không đồng nghĩa đã tạo Jira project** trên tài khoản Atlassian.

## Traceability
Mỗi FEAT có checklist `- [ ] #<UC issue>`. Mỗi UC ghi `FEAT ID: FEAT-xx` và nhắc issue FEAT cha. Khi có PR, mô tả PR mention ít nhất một issue. Theo dõi thêm ở [ma trận truy vết](docs/traceability.md).

## Nguồn
`chapter05.pdf`, mục 5.3 (trang in 13–26) và 5.4 (trang in 26–33). Các ví dụ bổ sung được đánh dấu là nội dung minh họa.
