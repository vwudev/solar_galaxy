# Solar Galaxy — Kế hoạch cập nhật theo phiên

## Phiên 1.1 — Ổn định giao diện và vòng lặp chính

**Phạm vi:** ba trang 2D, 3D và Solar Flight.

- Báo lỗi rõ ràng, không để màn hình tải 3D đứng vô hạn khi CDN/thư viện cần thiết không tải được.
- Khớp thời gian tồn tại thiên thạch với vòng đời cấu hình.
- Tránh chồng vùng nút điều khiển ở màn hình game điện thoại.
- Hiển thị cả warp người chơi chọn và warp mô phỏng thực tế.
- Giữ nhãn/biểu tượng điều khiển chính dễ nhận biết khi CDN icon không tải.
- Nghiệm thu: syntax check; smoke test tương tác 2D; kiểm tra bố cục 390×844; kiểm tra trạng thái lỗi 3D khi CDN bị chặn.

**Trạng thái:** hoàn tất phần vá và kiểm tra được trong môi trường hiện tại; cần UAT thiết bị thật cho phần 3D/GPU.

## Phiên 1.2 — Hoàn thiện UX và khả năng truy cập

- Chuẩn hóa điều khiển bàn phím, focus và trạng thái truy cập cho nội dung được tạo động ở trang 2D.
- Kiểm tra tương phản, vùng chạm và va chạm HUD trên các kích thước điện thoại phổ biến.
- Xác minh trạng thái pause/resume, chế độ bay, tracking và thao tác thoát trên trang 3D.
- Nghiệm thu: hoàn thành các ca 2D/3D trong `TEST_PLAN.md`, không có lỗi console do code ứng dụng.

## Phiên 1.3 — Hiệu năng và phát hành

- Đo CPU/GPU, bộ nhớ và độ ổn định WebGL trong phiên chơi 10–15 phút.
- Kiểm tra Chrome desktop và Android Chrome thực tế; xác minh tải đủ texture, GLB và âm thanh.
- Hoàn thiện checklist UAT và ghi nhận giới hạn mô phỏng/nguồn dữ liệu trước khi phát hành.
- Nghiệm thu: không còn lỗi P0/P1; các luồng chính pass; chủ sở hữu xác nhận UAT.

**Điều kiện phát hành:** chưa coi là production-ready cho tới khi hoàn thành Phiên 1.3 trên thiết bị/trình duyệt thực tế.
