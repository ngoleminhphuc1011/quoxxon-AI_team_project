# Changelog

## [v1.0.0] - 2026-12-07

### Added — Multi-Agent Orchestration Foundation (Paperclip)
- **Exported Company Blueprint:** Đóng gói hoàn chỉnh cấu trúc công ty (`agents/`, `skills/`, `COMPANY.md`) sẵn sàng import trực tiếp vào Paperclip cho các dự án mới.
- **Hierarchical Agent Topology & Delegate Mode:** Phân tách rõ vai trò Chief Architect (hoạch định, phân tích) và Ops Worker (thu thập dữ liệu, thực thi), ngăn tình trạng sếp ôm việc của lính và tối ưu chi phí token.
- **Event-Driven Callback Workflow:** Tích hợp sẵn quy trình giao subtask qua REST API và đánh thức qua `@mention`.

### Added — LLM Routing Layer (OmniRoute)
- **Unified Model Routing:** Tích hợp khung cấu hình OmniRoute làm lớp điều phối trung gian giữa các model suy luận cao cấp và model chi phí thấp, tách biệt hoàn toàn API key qua `.env.example`.
