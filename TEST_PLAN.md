# Solar Galaxy — Manual QA / UAT Plan

## Môi trường

- Chrome desktop: phiên bản mới nhất, hardware acceleration bật.
- Chrome Android: thiết bị thực tế của Product Owner.
- Mở bằng GitHub Pages hoặc local static server; không mở file HTML trực tiếp.
- Kiểm tra DevTools Console và Performance/Memory khi có thể.

## A. Trang 2D — `index.html`

| ID | Thao tác | Kết quả mong đợi |
|---|---|---|
| 2D-01 | Tải trang | Không có lỗi JavaScript; overlay/welcome hiển thị đúng |
| 2D-02 | Chọn từng hành tinh | Camera focus đúng; thông tin hành tinh khớp |
| 2D-03 | Mở các tab tổng quan/gallery/facts/moons | Nội dung đổi đúng, không chồng panel |
| 2D-04 | Mở và đóng lightbox | Ảnh hiển thị; click nền/close đóng được |
| 2D-05 | Dùng Tab + Enter/Space | Các control legacy có thể truy cập bằng bàn phím |
| 2D-06 | Màn hình 360–430 px | Không che nút chính; vùng chạm đủ lớn |
| 2D-07 | Chặn CDN icon/font | Nút 3D, GAME và các điều khiển chính vẫn nhận biết được |

## B. Trang 3D — `galaxy_3d.html`

| ID | Thao tác | Kết quả mong đợi |
|---|---|---|
| 3D-01 | Tải trang | Loading hoàn tất; không có lỗi `THREE`/controls |
| 3D-02 | Orbit/zoom/pan | Camera điều khiển mượt, không mất focus |
| 3D-03 | Pause/resume | Mô phỏng dừng/tiếp tục đúng |
| 3D-04 | Chọn hành tinh từ quick nav | Camera focus đúng đối tượng |
| 3D-05 | Bật flight mode | Di chuyển và tốc độ hiển thị đúng |
| 3D-10 | Bật flight mode lần đầu | `space-yacht.glb` tải thành công và xuất hiện trong góc nhìn |
| 3D-11 | Tắt/bật flight mode nhiều lần | Tàu được ẩn/hiện, không tải trùng nhiều bản |
| 3D-06 | Tạo meteor shower nhiều lần | Không vượt giới hạn 8 meteor đang tồn tại |
| 3D-07 | Chờ meteor bị loại khỏi scene | GPU resource được dispose; không tăng dần vô hạn |
| 3D-08 | Chuyển tab nền 30 giây rồi quay lại | Animation dừng nền và tiếp tục bình thường |
| 3D-09 | Mất WebGL context (nếu có thể mô phỏng) | Có thông báo dễ hiểu, không tiếp tục loop lỗi |
| 3D-12 | Chặn CDN Three.js và thư viện dự phòng | Ẩn loading, hiện hướng dẫn lỗi và liên kết quay lại 2D |

## C. Game — `game.html`

| ID | Thao tác | Kết quả mong đợi |
|---|---|---|
| GM-01 | Mở menu, chưa bắt đầu | Không chạy vòng render liên tục |
| GM-02 | Bấm Bắt đầu | Phi thuyền xuất hiện ở LEO 400 km |
| GM-03 | Throttle 0–100%, MAX, CẮT | Giá trị ga và phản ứng động cơ khớp |
| GM-04 | Chọn SAS Free/Pro/Retro/Target | Hướng tàu phản hồi đúng |
| GM-05 | Giữ Q/E, W/A/S/D hoặc dùng touch | Input không bị kẹt sau pointercancel/blur |
| GM-06 | Tăng/giảm time warp | HUD thể hiện warp chọn và warp thực tế |
| GM-07 | Giữ warp cao 5 phút | Chrome vẫn phản hồi; accumulator không làm UI treo |
| GM-08 | Bay gần hành tinh | Không xuất hiện NaN/Infinity trong HUD |
| GM-09 | Hạ cánh/va chạm | Phân loại sự kiện và thông báo đúng |
| GM-10 | Đổi reference body qua SOI | Tiến độ quỹ đạo ổn định không cộng dồn sai |
| GM-11 | Chuyển tab nền rồi quay lại | RAF và input được khôi phục đúng |
| GM-12 | Chơi 10–15 phút | Không có lỗi console nghiêm trọng hoặc WebGL context loss |
| GM-13 | Mở game và đợi tải asset | HUD hiển thị trạng thái tải đủ 5 mô hình GLB |
| GM-19 | Kiểm tra Cassini và James Webb | Meshopt decoder giải nén thành công, không báo thiếu decoder |
| GM-20 | Kiểm tra ISS | Draco decoder giải nén thành công, không báo lỗi KHR_draco_mesh_compression |
| GM-21 | Màn hình 390×844 | Thanh góc nhìn không chồng lên điều hướng; thanh ga nằm trong panel |
| GM-22 | Chọn warp cao | HUD hiển thị warp đã chọn và tốc độ mô phỏng thực tế |
| GM-14 | Bay quanh Trái Đất | ISS và James Webb xuất hiện ở vị trí mô phỏng |
| GM-15 | Bay tới vùng Sao Thổ | Cassini xuất hiện trong cảnh |
| GM-16 | Quan sát vùng quỹ đạo trong | Bennu xuất hiện và chuyển động quanh Mặt Trời |
| GM-17 | Nhấn V | Camera đổi giữa bám gần và bám xa; tàu luôn hiển thị |
| GM-18 | Tải GLB lỗi / offline | HUD báo số model lỗi, game vẫn tiếp tục chạy |

## D. Tiêu chí chấp nhận release

- Không còn P0/P1.
- Các luồng nghiệp vụ chính pass.
- Không có uncaught exception trong Console.
- Không có hiện tượng tab Chrome bị treo trong bài test 10–15 phút.
- Mobile controls không che HUD hoặc mất thao tác.
- Product Owner ký nhận UAT.
