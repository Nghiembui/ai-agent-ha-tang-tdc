# ai-agent-ha-tang-tdc

AI Agent hỗ trợ thi công hạ tầng khu công nghiệp TDC: san nền, đường giao thông, thoát nước mưa, thoát nước thải.

- `CLAUDE.md` — quy tắc bắt buộc của agent (không bịa số liệu, chỉ dùng biểu mẫu gốc, duyệt trước khi xuất file).
- `context/du-an-tdc-info.md` — thông tin dự án (đang chờ bổ sung).
- `assets/mau-ho-so/` — biểu mẫu gốc TDC.
- `inputs/`, `outputs/` — dữ liệu dự án; nội dung không được đẩy lên repo công khai này (xem `.gitignore`).
- `app-co-gioi/index.html` — app tính giờ ca xe cơ giới theo biểu mẫu TDC BM03/QD-XD-01: danh mục xe (+ Thêm xe), nhập giờ sáng/chiều/tối, tự cộng tổng, lưu biên bản, tổng hợp theo xe, xuất Excel (.xlsx). Chạy được khi không có mạng; dữ liệu lưu trong trình duyệt của máy đang dùng.
- `skills/` — skill chỉ đóng gói sau khi chạy thử được duyệt.
