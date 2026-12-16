# Solar Galaxy — Engineering Audit

Ngày kiểm tra: 2026-11-28

## 1. Phạm vi

Đã kiểm tra source trong archive ban đầu:

- `index.html`: trang khám phá 2D.
- `galaxy_3d.html`: mô phỏng Three.js.
- `game.html`: mô phỏng/game điều khiển phi thuyền.
- `asset/`: texture, hình thông tin và âm thanh.

Dự án là static site HTML/CSS/JavaScript, chưa có `package.json`, bundler, test runner hoặc CI pipeline.

## 2. Phát hiện từ source

| ID | Khu vực | Phát hiện | Ảnh hưởng |
|---|---|---|---|
| SG-01 | Game simulation | Vòng `while` giới hạn 300 bước/frame nhưng phần `sim` dư bị bỏ | Warp hiển thị có thể khác thời gian mô phỏng thực |
| SG-02 | Game performance | `maxStep()` có thể trả bước rất nhỏ gần bề mặt thiên thể | Tăng số lần tích phân và CPU load |
| SG-03 | Game rendering | Render loop chạy ngay cả trước khi người chơi bắt đầu | Tiêu thụ tài nguyên không cần thiết ở màn hình menu |
| SG-04 | Game UI | Nhãn hành tinh được tính và cập nhật mỗi frame | Tạo thêm công việc DOM và vector projection |
| SG-05 | Orbital logic | Công thức periapsis/apoapsis dùng `a*(1±e)`, không ổn định gần quỹ đạo parabolic | Có thể sinh `Infinity`/`NaN` khi năng lượng riêng gần 0 |
| SG-06 | Mission logic | Tiến độ ổn định được lưu theo thiên thể nhưng chưa reset rõ khi reference body đổi | Có thể cộng dồn tiến độ không liên tục |
| SG-07 | 3D scene | Thiên thạch bị remove khỏi scene nhưng geometry/material/texture chưa được dispose | Nguy cơ tăng GPU memory qua nhiều đợt thiên thạch |
| SG-08 | 3D performance | Một số `Vector3` và mảng tạm được cấp phát trong animation loop | Tạo garbage collection pressure |
| SG-09 | Lifecycle | Hai trang 3D chưa dừng animation khi tab ẩn | Tiếp tục tiêu thụ CPU/GPU nền |
| SG-10 | UX | Ba trang dùng các lớp giao diện khác nhau; điều khiển cũ có vùng bấm và accessibility chưa đồng nhất | Trải nghiệm không nhất quán, đặc biệt trên mobile |

Các phát hiện này là phân tích source. Chúng chưa chứng minh nguyên nhân duy nhất gây Chrome “Not Responding”. Cần đo trên thiết bị/trình duyệt thực tế để kết luận.

## 3. Thay đổi đã thực hiện

### UI/UX
- Thêm `asset/css/solar-galaxy.css` làm lớp giao diện dùng chung, không thay thế cấu trúc trang.
- Chuẩn hóa focus-visible, vùng chạm, safe-area, panel blur, responsive layout và reduced-motion.
- Bổ sung keyboard activation cho các phần tử `div`/`span` có `onclick` ở trang 2D.
- Bổ sung nhãn truy cập cho các nút điều khiển game.
- Thêm thông báo khi Three.js không tải được và thử CDN dự phòng.

### Game
- Giảm số bước vật lý tối đa mỗi frame từ 300 xuống 80.
- Không bỏ phần simulation time còn dư; giữ trong accumulator để xử lý ở frame kế tiếp.
- Hiển thị warp thực tế được xử lý bên cạnh warp người chơi chọn.
- Chỉ khởi động animation loop sau khi người chơi bấm Bắt đầu.
- Dừng loop khi tab ẩn; reset input đang giữ khi đổi tab.
- Giảm pixel ratio tối đa xuống 1.5 và tắt MSAA trên thiết bị có DPR cao.
- Giảm tần suất cập nhật nhãn nổi xuống tối đa 10 lần/giây.
- Tái sử dụng vector trong SAS.
- Tính periapsis/apoapsis bằng semi-latus rectum để ổn định hơn khi eccentricity gần 1.
- Thêm `isMissionOrbitCandidate()` để tách logic điều kiện nhiệm vụ và tránh cộng dồn khi reference body thay đổi.
- Bổ sung xử lý WebGL context lost và cleanup audio khi rời trang.

### 3D explorer
- Dùng vector và mảng tạm có thể tái sử dụng trong animation loop.
- Giới hạn cập nhật datetime xuống 4 lần/giây.
- Dừng animation khi tab ẩn.
- Thêm `disposeObject3D()` để giải phóng geometry, material và texture của thiên thạch đã bị loại khỏi scene.
- Giới hạn tối đa 8 thiên thạch cùng lúc.
- Thêm thông báo khi WebGL context bị mất.

## 4. Lý do chọn các thay đổi

Tài liệu Three.js xác nhận geometry, material và texture cần được dispose rõ ràng; việc remove object khỏi scene không tự giải phóng các GPU resource. Tài liệu cũng cho biết `logarithmicDepthBuffer` có thể làm giảm hiệu năng do sử dụng `gl_FragDepth` và ảnh hưởng Early Fragment Test.

Tham khảo:
- https://threejs.org/manual/pages/how-to-dispose-of-objects.html
- https://threejs.org/docs/pages/WebGLRenderer

## 5. Kiểm tra đã chạy

- JavaScript syntax check bằng `node --check`: PASS cho tất cả inline scripts ở cả 3 trang.
- Duplicate HTML IDs: không phát hiện.
- Kiểm tra tham chiếu `getElementById` / helper `$()`: không phát hiện ID bị thiếu.
- Local asset references: không phát hiện file thiếu; `${img.url}` là URL template động trong JavaScript, không phải file tĩnh.
- Physics smoke test bằng mock `THREE.Vector3`: PASS. Spawn ở quỹ đạo tròn 400 km quanh Trái Đất cho periapsis và apoapsis xấp xỉ 400 km, eccentricity gần 0, các giá trị đều hữu hạn.
- Trang 2D smoke test trong Chromium qua `page.set_content`: PASS, không có uncaught page error.

## 6. Giới hạn còn lại

- Sandbox Chromium chặn navigation tới `file://` và `http://127.0.0.1`; vì vậy chưa chạy được E2E trực tiếp trên toàn bộ trang có Three.js.
- Chưa xác nhận được lỗi Chrome trên máy/điện thoại của Product Owner.
- Chưa chạy benchmark GPU/CPU thực tế, chưa kiểm tra WebGL context trên thiết bị Android/Chrome thật.
- Chưa deploy hoặc ghi lên GitHub. Archive đầu vào được giữ nguyên; bản sửa được xuất thành archive riêng.
- Three.js vẫn tải từ CDN. Nếu cả hai CDN không truy cập được, trang 3D/game sẽ hiện thông báo lỗi và cần mạng để tải engine.

## 7. Release gate còn mở

Chưa đánh dấu production-ready cho tới khi hoàn thành manual UAT:
1. Mở trang 2D và xác nhận điều hướng hành tinh, panel, gallery, lightbox.
2. Mở trang 3D và kiểm tra orbit controls, flight mode, tracking, meteor shower, screenshot.
3. Mở game, bắt đầu nhiệm vụ, kiểm tra throttle/SAS/target/time warp.
4. Chơi tối thiểu 10–15 phút ở Chrome desktop và Android Chrome.
5. Chuyển tab nền rồi quay lại; xác nhận loop và input hoạt động bình thường.
6. Kiểm tra console, FPS, memory và WebGL context.
7. Chỉ sau UAT mới quyết định release.


## 7. Tích hợp GLB — bản tích hợp asset

### Cấu trúc asset
- Giữ toàn bộ GLB trong `asset/texture/`, không tạo thư mục asset dùng chung mới.
- `space-yacht.glb`: tàu người chơi.
- `1999 RQ36 asteroid.glb`: Bennu (mô hình tiểu hành tinh).
- `Cassini Assembly.glb`: tàu thăm dò Cassini.
- `International Space Station (ISS) (A).glb`: ISS.
- `James Webb Space Telescope (B).glb`: kính James Webb.

### Trang 3D
- Nạp `GLTFLoader` từ Three.js r128, cấu hình `MeshoptDecoder` cho EXT_meshopt_compression và `DRACOLoader` cho KHR_draco_mesh_compression.
- Chỉ yêu cầu tải `space-yacht.glb` khi bật chế độ bay tự do.
- Mô hình được gắn vào camera mount để luôn xuất hiện trong trải nghiệm bay.
- Khi thoát chế độ bay, mô hình được ẩn; không tải lại nếu người dùng bật/tắt nhiều lần.

### Trang Game
- Tải 5 GLB hiện có bằng `GLTFLoader`; Meshopt và Draco decoder được cấu hình trước khi bắt đầu tải.
- Space Yacht là mô hình tàu người chơi, được hiển thị trong camera bám theo tàu.
- Phím `V` chuyển camera bám gần/bám xa; giữ mô hình tàu trong khung hình.
- Bennu, Cassini, ISS và James Webb được bố trí theo quỹ đạo minh họa quanh Mặt Trời, Trái Đất hoặc Sao Thổ.
- Kích thước mô hình được chuẩn hóa để dễ quan sát trong tỷ lệ cảnh; đây là tỷ lệ hiển thị mô phỏng, không phải tỷ lệ kích thước vật lý chính xác.
- Có HUD đếm số GLB tải thành công và số lỗi tải.

### Kiểm tra thực hiện trong môi trường này
- JavaScript syntax check: PASS cho cả 3 trang.
- Duplicate HTML IDs: PASS.
- Static local asset references: PASS; `${img.url}` trong trang 2D là URL template động có chủ đích.
- Cấu trúc GLB: PASS — cả 5 file có header glTF 2.0 và chiều dài chunk khớp file.
- Kiểm tra extension: Cassini/JWST yêu cầu EXT_meshopt_compression; ISS yêu cầu KHR_draco_mesh_compression. Hai decoder đã được cấu hình trong loader.
- Metadata GLB: đã đọc số mesh/material/image; Cassini và James Webb tự khai báo Public Domain; Space Yacht tự khai báo CC BY 4.0.
- Giấy phép Bennu và ISS không có metadata giấy phép trong chính GLB; cần xác minh nguồn tải trước khi public/commercial release.
- Browser E2E không chạy được trong sandbox do trình duyệt chặn điều hướng localhost (`ERR_BLOCKED_BY_ADMINISTRATOR`). Vì vậy chưa xác nhận render hình ảnh, hướng trục model, camera framing, hay hiệu năng trên Chrome thực tế.

## 8. Rà soát và cập nhật ngày 2026-12-16

Đã xem lại mã và kiểm tra giao diện ở desktop 1920×1080, mobile 390×844. Các lỗi được xác nhận và xử lý trong đợt vá:

- Trang 3D không hoàn tất fallback khi CDN chính và dự phòng cùng lỗi; overlay tải có thể che luôn thông báo lỗi. Đã thêm trạng thái lỗi rõ ràng và chặn khởi tạo khi thiếu thư viện bắt buộc.
- Tuổi thọ thiên thạch được khởi tạo là 1 giây dù cấu hình `maxLife` là 6–10 giây. Đã dùng cùng khoảng thời gian làm tuổi thọ thực.
- Bộ nút game trên mobile bị vùng chạm tối thiểu 44px làm chồng lên thanh góc nhìn; đã thu gọn vùng điều khiển và ngăn thanh trượt ga tràn khung.
- HUD game chỉ hiển thị warp đã chọn dù bộ tích phân giới hạn tốc độ xử lý. Đã hiển thị thêm warp thực tế quan sát được.
- Nút điều hướng và điều khiển chính ở trang 2D phụ thuộc Font Awesome nên thành nút trống khi CDN bị chặn. Đã giữ nhãn văn bản và thay glyph điều khiển bằng ký tự tích hợp.

Trong môi trường kiểm tra hiện tại, các CDN không phân giải được tên máy chủ; vì vậy trạng thái lỗi/fallback có thể kiểm tra nhưng chưa thể xác nhận kết xuất Three.js, mô hình GLB, âm thanh hoặc hiệu năng GPU. Các hạng mục cần kiểm tra trên thiết bị thật được giữ ở các Phiên 1.2–1.3 trong `UPDATE_PLAN.md`.

### Giới hạn kỹ thuật
- Quỹ đạo Bennu/Cassini/ISS/JWST trong game là vị trí minh họa để tạo hoạt cảnh, không phải ephemeris chính xác.
- Space Yacht không có nội thất buồng lái riêng được xác nhận. Game dùng camera bám tàu gần/xa thay vì giả định có cockpit interior.
- Cần Product Owner kiểm tra trực quan trên GitHub Pages/Chrome Android, nhất là orientation, scale và camera.
