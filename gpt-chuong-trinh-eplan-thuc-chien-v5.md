# Đề cương EPLAN Basic thực chiến v5 – Từ thiết kế đến hồ sơ sản xuất tủ
Ngày 25/12/2026 | Chờ anh Tùng duyệt và Claude phản biện | Chưa soạn giáo án

## 1. Mục tiêu theo chỉ đạo mới
Bổ sung vẽ Layout và tạo file FAT Test. Sau khóa, nhân viên mới có khả năng tự lập **bộ hồ sơ thiết kế, vật tư, lắp ráp, đấu nối và FAT cho một tủ điện đơn giản**, đủ để trình duyệt và chuyển xưởng sản xuất khi đã được kiểm tra chuyên môn. Đây không phải khóa chuyên gia/Pro Panel hoặc khóa cấp chứng chỉ an toàn điện. Sản xuất thực tế và thí nghiệm điện phải do người có năng lực thực hiện theo hồ sơ được duyệt.

Chọn **6 buổi × 180 phút = 18 giờ**. Lý do: giữ bốn nghiệp vụ anh Tùng yêu cầu tại [v4](gpt-chuong-trinh-eplan-thuc-chien-v4.md), bổ sung riêng Layout 2D và FAT, không nhồi chúng vào 12 giờ. Chuyển BOM/DXCU từ buổi 4 sang buổi 5, sau Layout, để tính đủ vật tư cơ khí và phụ kiện trước khi cấp ứng.

Đối tượng: kỹ sư điện mới dùng EPLAN Electric P8 2022, đã có nền tảng điện. Bài tập xuyên suốt tạm chọn tủ điều khiển động cơ/bơm hạ áp đơn giản; ưu tiên dùng mẫu tủ thực tế đã sản xuất của công ty nếu anh Tùng cung cấp (chỉ đăng tài liệu phi mật). Dữ liệu thiết kế, lựa chọn thiết bị và tiêu chí FAT do người có chuyên môn cung cấp/duyệt.

## 2. Đề cương 6 buổi, học theo sản phẩm đầu ra

### B1 – Khởi tạo và Setup Project
| Phút | Nội dung |
|---:|---|
| 15 | Xem đầu ra cuối khóa; giao diện/Navigator |
| 30 | Tạo Project từ Basic Project .zw9, thông tin dự án, lưu/backup |
| 35 | Page/Device Structure, tên bản vẽ, mã thiết bị |
| 45 | Setup Project theo form/plot frame, Symbol/Part/Macro, scheme đánh số và báo cáo có sẵn |
| 10 | Nghỉ |
| 35 | Tự setup project, tạo cây trang |
| 10 | Review |
| **180** | |
**Kết quả:** Project sẵn sàng thiết kế.

### B2 – Vẽ sơ đồ và chạy Report
| Phút | Nội dung |
|---:|---|
| 10 | Kiểm tra Project |
| 45 | Sơ đồ một sợi, động lực theo mẫu; chọn Symbol/Device, DT, Connection |
| 35 | Tạo Part từ datasheet, Function Template, chân đấu, gán vật tư |
| 35 | Mạch điều khiển; Main/Auxiliary Function, Cross-reference, Potential, Interruption Point; Macro cơ bản |
| 10 | Nghỉ |
| 35 | Update Connections, Check Run, Generate/Update Reports: mục lục, Device/Parts List, BOM sơ bộ |
| 10 | Xuất PDF sơ bộ, review |
| **180** | |
**Kết quả:** bộ sơ đồ điện và báo cáo vật tư sơ bộ. Nếu tủ có PLC, chỉ thể hiện DI/DO mẫu, không lập trình PLC.

### B3 – Chạy và xuất Cable/Connection
| Phút | Nội dung |
|---:|---|
| 10 | Kiểm tra bản vẽ |
| 35 | Connection Definition Point, Update Connections, Connection Navigator, Source/Target |
| 40 | Terminal Strip, Cable Definition Line, Part cáp, lõi, tiết diện từ bảng đầu vào |
| 10 | Nghỉ |
| 30 | Generate Cables Automatically theo scheme/license; đánh số dây/cáp; Cable Navigator |
| 45 | Generate/Update/Export Connection List, Cable List, Terminal Diagram/List; dữ liệu nhãn dây/cáp/cầu đấu nếu format mẫu có sẵn |
| 10 | Review |
| **180** | |
**Kết quả:** dữ liệu đấu nối và nhãn phục vụ sản xuất, nguồn - đích rõ ràng; chiều dài từ dữ liệu tuyến đã có, không suy ra chính xác từ schematic.

### B4 – Vẽ Layout tủ điện (2D Panel Layout)
| Phút | Nội dung |
|---:|---|
| 10 | Đọc kích thước vỏ tủ, mounting plate, datasheet thiết bị, tiêu chí bố trí được duyệt |
| 25 | Tạo trang Panel Layout, tỷ lệ, kích thước vỏ và tấm lắp |
| 55 | Đặt thiết bị từ dữ liệu project/Part, bố trí thanh DIN, máng dây, cầu đấu, mặt cửa |
| 10 | Nghỉ |
| 40 | Hoàn thiện bố trí mặt trong/mặt cửa, kích thước, chú thích, vị trí và thông tin gia công/lắp đặt cần thiết theo mẫu; kiểm tra khoảng lắp/bảo trì theo tài liệu nhà sản xuất |
| 25 | Enclosure Legend nếu license cho phép; đối chiếu danh mục thiết bị và vật tư cơ khí, cập nhật BOM |
| 15 | Xuất bản vẽ layout PDF/DWG nếu cần và kiểm tra |
| **180** | |
**Kết quả:** bản vẽ layout 2D có kích thước, vị trí lắp, legend/danh mục thiết bị và phụ kiện; bổ sung bản vẽ khoan/cắt nếu tủ cần gia công (mẫu/kích thước được duyệt). Không bắt buộc Pro Panel 3D, không hứa tự động routing/chiều dài dây hoặc gia công CNC. Kiểm tra license 2D Mounting Panel trước khóa. Nguồn 2022: [2D Panel Layout](https://www.eplan.help/en-US/Infoportal/Content/Plattform/2022/Content/htm/panellayoutgui_k_start.htm), [Placing mounting panels](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/panellayoutgui_h_montageplattenplatzieren.htm), [Enclosure Legend](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/panellayoutgui_k_legenden.htm).

### B5 – Quản lý BOM, DXCU và cấp vật tư
| Phút | Nội dung |
|---:|---|
| 10 | Đối chiếu schematic, layout và output B3 |
| 25 | Device/Parts List và BOM tổng hợp: phân biệt thiết bị, cơ khí, dây/cáp, phụ kiện |
| 45 | Xuất dữ liệu EPLAN ra Excel/định dạng trung gian đã kiểm nghiệm; kiểm tra mã MVT, Part Number, hãng, mô tả, đơn vị, số lượng, vị trí; bổ sung rail/máng/nhãn/fastener theo layout và quy định |
| 10 | Nghỉ |
| 45 | Quản lý BOM, lập DXCU theo công cụ và biểu mẫu công ty, đối chiếu nhu cầu/cấp ứng |
| 35 | Thay đổi thiết bị hoặc số lượng, chạy lại BOM, so sánh revision, rà soát DXCU tránh trùng |
| 10 | Review |
| **180** | |
**Kết quả:** BOM sản xuất đầy đủ và DXCU mẫu đã rà soát; không giả định Excel tự liên kết trực tiếp với EPLAN. Nghiệp vụ phụ thuộc mẫu BOM/DXCU anh Tùng cung cấp.

### B6 – FAT Test và bàn giao hồ sơ sản xuất
| Phút | Nội dung |
|---:|---|
| 10 | Xem bộ hồ sơ tủ mẫu và yêu cầu FAT đã duyệt |
| 30 | Lập checklist soát hồ sơ: SLD, schematic, terminal/connection/cable, layout, vật tư, nhãn, revision |
| 25 | Cấu trúc file FAT Test Excel: thông tin tủ, bản vẽ tham chiếu/revision, hạng mục, bước kiểm tra theo quy trình được duyệt, tiêu chí, kết quả, Pass/Fail/NA, người kiểm tra, ghi chú |
| 10 | Nghỉ |
| 55 | Tự tạo file FAT cho tủ mẫu: visual/mechanical, thiết bị & nhãn, đối chiếu đấu nối, kiểm tra điện theo yêu cầu được duyệt, I/O/functional/interlock nếu có; liên kết từng mục với bản vẽ/BOM và tiêu chí |
| 35 | Rà soát bộ hồ sơ theo một thay đổi hoặc NCR mẫu: cập nhật bản vẽ, bố trí, báo cáo, BOM và FAT; đóng các lỗi dữ liệu còn mở |
| 15 | Nộp hồ sơ IFC/Released (chỉ sau duyệt kỹ thuật), FAT template và Project backup; đánh giá cuối khóa |
| **180** | |
**Kết quả:** file FAT Test Excel dùng được cho tủ mẫu (chưa ghi kết quả giả; các ô đo/Pass/Fail để trống chờ thử thật), hồ sơ sản xuất và gói bàn giao nhất quán. Đây là việc lập hồ sơ FAT, không yêu cầu học viên thực hiện thí nghiệm có điện trong lớp. Không tự đặt điện áp/giá trị chấp nhận; dùng yêu cầu kỹ thuật, tiêu chuẩn áp dụng, hướng dẫn thiết bị và quy trình đã duyệt.

## 3. Danh mục hồ sơ cuối khóa – gate trước sản xuất

| STT | Deliverable | Buổi chốt |
|---:|---|---|
| 1 | EPLAN Project (.zw1 backup hoặc định dạng bàn giao được thống nhất), PDF bộ bản vẽ, mục lục, revision | 6 |
| 2 | Single Line / Power / Control / I/O schematic nếu có | 2–3 |
| 3 | Terminal Diagram/List + Connection List + Cable List | 3 |
| 4 | Danh mục nhãn thiết bị, dây, cáp, cầu đấu | 3–4 |
| 5 | 2D Layout trong tủ và mặt cửa, kích thước lắp đặt; bản vẽ gia công nếu phạm vi yêu cầu | 4 |
| 6 | BOM tổng hợp gồm vật tư điện, cơ khí, phụ kiện, vật tư tiêu hao theo phạm vi | 5 |
| 7 | DXCU theo mẫu hiện có, tránh cấp trùng | 5 |
| 8 | FAT Test Plan/Checklist dạng Excel và mẫu ghi biên bản kết quả | 6 |
| 9 | Checklist review và danh mục hồ sơ bàn giao cho xưởng | 6 |

Gate: đối chiếu toàn bộ DT/Part/Terminal/Wire/Cable/Layout/BOM; xác nhận hồ sơ điện, cơ khí, nhiệt, bảo vệ, tiêu chuẩn áp dụng và yêu cầu FAT đã qua kỹ sư chịu trách nhiệm duyệt; không phát hành sản xuất nếu thiếu tiêu chí thiết kế, bản vẽ gia công cần thiết hoặc có lỗi kỹ thuật chưa khắc phục. Việc tủ thực sự hoàn thành còn cần sản xuất, lắp ráp và FAT thực tế.

## 4. Cần xác nhận trước khi làm giáo án
- Loại tủ mẫu cụ thể (đề xuất tủ điều khiển động cơ/bơm hạ áp).
- Dữ liệu mẫu Parts/Basic Project, license 2D Panel Layout, sơ đồ mẫu, kích thước vỏ, biểu mẫu DXCU và FAT.
- Không mở rộng thêm tính năng chuyên sâu. 180 phút/buổi là dự kiến, cần chạy thử 1–2 học viên; nếu thiếu giờ, ưu tiên giảm quy mô tủ hoặc thêm giờ luyện.
- Claude phản biện: 6 buổi bố trí theo đúng luồng sản xuất, khả năng đủ hồ sơ xưởng, chất lượng Layout/FAT, tải thực hành. Chưa soạn giáo án hoặc slide; anh Tùng duyệt phạm vi trước.
