# Solar Galaxy

Static website mô phỏng hệ Mặt Trời gồm 3 trải nghiệm:

- `index.html`: khám phá 2D.
- `galaxy_3d.html`: mô phỏng không gian 3D.
- `game.html`: Solar Flight — điều khiển phi thuyền và mô phỏng quỹ đạo.

## Chạy local

Yêu cầu Python 3 hoặc bất kỳ static file server nào.

```bash
python -m http.server 8000
```

Mở `http://localhost:8000/`.

Không nên mở trực tiếp bằng `file://`; các đường dẫn asset và hành vi trình duyệt có thể khác môi trường host.

## Công nghệ

- HTML5 / CSS3 / Vanilla JavaScript
- Three.js r128 (CDN)
- Texture và audio nằm trong `asset/`

## Tài liệu kỹ thuật

- `ENGINEERING_AUDIT.md`: kiểm toán source, thay đổi và giới hạn xác minh.
- `TEST_PLAN.md`: checklist QA/UAT.
- `UPDATE_PLAN.md`: lộ trình cập nhật theo phiên và tiêu chí nghiệm thu.
- `asset/solar-galaxy.css`: lớp UI/UX dùng chung (đường dẫn thực tế trong gói).

## Lưu ý release

Đây là bản sửa kỹ thuật đầu tiên, chưa phải bản production được xác nhận. Cần hoàn tất checklist UAT trên Chrome desktop và Android Chrome trước khi thay thế bản đang chạy.
