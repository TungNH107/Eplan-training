# Đề cương EPLAN Basic – Thực chiến v4 (đề xuất)
Ngày 25/12/2026 | Chờ anh Tùng duyệt | Chưa soạn giáo án

**Chỉ đạo mới từ anh Tùng, thay cho cấu trúc 6 buổi v3.1:** B1 khởi tạo và setup Project; B2 vẽ, chạy Report; B3 xuất Cable và Connection; B4 hướng dẫn quản lý BOM, DXCU và nghiệp vụ liên quan.

Nguyên tắc: mỗi buổi làm ra một sản phẩm công việc. Giảng giải công cụ đúng lúc cần dùng. Không đào tạo toàn bộ tính năng EPLAN. EPLAN Electric P8 2022; dự kiến 4 x 180 phút (12 giờ lớp), cần kiểm chứng bằng dạy thử. Không yêu cầu tự lập chuẩn công ty, quản trị thư viện hay lập trình PLC.

## B1 – Khởi tạo và setup Project
**Đầu vào:** yêu cầu dự án, quy ước đặt mã, Basic Project (.zw9), thư viện và form mẫu.
| Phút | Nội dung |
|---:|---|
| 15 | Xem hồ sơ mẫu cần tạo; làm quen giao diện và Navigator |
| 30 | Tạo Project từ Basic Project; tên, thông tin dự án, lưu và backup |
| 35 | Setup Page/Device Structure, quy ước tên trang và Full DT |
| 45 | Setup dự án theo mẫu: Page Type, plot frame, form có sẵn, Symbol/Part, Macro, scheme đánh số thiết bị/dây/cáp, check/report; chỉ chọn và kiểm tra thiết lập cơ bản |
| 10 | Nghỉ |
| 35 | Tự tạo project và cây trang cho bài tập thực tế |
| 10 | Review và chốt đầu ra |
| **180** | |
**Kết quả:** một EPLAN Project đã setup, sẵn sàng triển khai bản vẽ; không tạo project template/form phức tạp từ đầu.

## B2 – Vẽ sơ đồ và chạy Report
**Đầu vào:** project B1; sơ đồ điện mẫu đã duyệt, datasheet và bộ vật tư có sẵn.
| Phút | Nội dung |
|---:|---|
| 10 | Mở và kiểm tra project B1 |
| 45 | Vẽ sơ đồ một sợi, động lực theo mẫu; chọn Symbol/Device, đặt mã thiết bị và kết nối |
| 35 | Tự tạo một Part từ datasheet, khai báo mã, hãng, mô tả, Function Template/chân đấu; gán Part và kiểm tra dữ liệu |
| 35 | Vẽ đoạn điều khiển mẫu, Main/Auxiliary, Cross-reference, Potential/Interruption Point; dùng macro có sẵn nếu thích hợp |
| 10 | Nghỉ |
| 35 | Update Connections cơ bản, Check Run; chạy Generate/Update Reports (mục lục, Device/Part List, BOM) từ form/scheme có sẵn |
| 10 | Review và xuất PDF bản vẽ/Report sơ bộ |
| **180** | |
**Kết quả:** sơ đồ một mạch nhỏ được vẽ và gán vật tư, có báo cáo thiết bị/BOM sơ bộ. Báo cáo Cable/Connection đầy đủ chờ B3. Không tự thiết kế logic điện phức tạp. Macro tự tạo nâng cao/PLC chuyên sâu không bắt buộc.

## B3 – Chạy và xuất Cable/Connection
**Đầu vào:** dự án B2, bảng đầu nối/cáp mẫu.
| Phút | Nội dung |
|---:|---|
| 10 | Kiểm tra bản vẽ và dữ liệu đầu vào |
| 35 | Connection Definition Point, Update Connections, Connection Navigator, Source/Target, thông tin dây |
| 40 | Terminal/Terminal Strip, Cable Definition Line, Part cáp, gán lõi, tiết diện và đầu nối; dùng tuyến mẫu |
| 10 | Nghỉ |
| 30 | Chạy Generate Cables Automatically theo scheme nếu đủ license; chạy đánh số dây/cáp, kiểm tra Cable Navigator |
| 45 | Chạy và xuất Connection List, Cable List, Terminal Diagram/List theo template; đối chiếu bản vẽ, sửa lỗi rồi cập nhật lại dữ liệu. Xuất bảng có thể xử lý bên Excel bằng định dạng được kiểm nghiệm |
| 10 | Review và chốt đầu ra |
| **180** | |
**Kết quả:** danh sách Connection, Cable, Terminal nhất quán với bản vẽ; có thể bàn giao dữ liệu cho bộ phận thi công theo mẫu. Chiều dài cáp lấy từ dữ liệu được cung cấp, không suy ra từ sơ đồ nguyên lý.

## B4 – Quản lý BOM, DXCU và vật tư dự án
**Đầu vào:** project, BOM sơ bộ B2 và các báo cáo cập nhật B3; mẫu Excel BOM/DXCU do anh Tùng cung cấp.
| Phút | Nội dung |
|---:|---|
| 10 | Kiểm tra hồ sơ đầu vào |
| 25 | Phân biệt Device List, Parts List, BOM tổng hợp; xác định dữ liệu nào thuộc thiết bị, dây, cáp, cầu đấu/phụ kiện |
| 45 | Chạy BOM, xuất Excel/định dạng trung gian tương thích; chuẩn hóa Part Number, MVT (nếu đã cấp), hãng, mô tả, số lượng, đơn vị, mã vị trí; kiểm tra trùng, thiếu và vật tư không có Part |
| 10 | Nghỉ |
| 45 | Đối chiếu dữ liệu EPLAN với BOM quản lý, lập DXCU theo biểu mẫu và nghiệp vụ thực tế: từ BOM đến phần khối lượng cần cấp ứng; không tự suy diễn luật nội bộ |
| 35 | Tình huống thay đổi vật tư hoặc số lượng: cập nhật EPLAN, chạy lại báo cáo, so sánh BOM trước/sau và rà soát DXCU để tránh cấp ứng trùng; không sửa số liệu báo cáo nguồn bằng tay |
| 10 | Review kết quả cuối khóa |
| **180** | |
**Kết quả:** bộ hồ sơ EPLAN + Cable/Connection List + BOM Excel + một DXCU mẫu theo quy trình công ty. EPLAN là nguồn dữ liệu thiết kế; Excel/tool quản lý vật tư là nguồn dữ liệu nghiệp vụ. Chưa giả định có tích hợp tự động.

## Phạm vi và điều kiện
- Tự tạo Part, chạy Connection, Cable, Report đều là bắt buộc. Dùng một dự án nhỏ xuyên suốt; một mạch động lực và điều khiển, một tuyến cáp và cầu đấu là đủ. Không cần nhiều trang hoặc 2 bơm nếu mục tiêu thao tác đã đạt.
- Các thao tác EPLAN 2022, license và cách xuất dữ liệu sang Excel phải thử trên máy trước lớp. Nguồn kỹ thuật tại [v3.1](gpt-chuong-trinh-eplan-basic-v3.md), trong đó Basic Project .zw9, Parts Management, Connection Update, Generate Cables và Reports đã có tài liệu bản 2022.
- Nội dung B4 cần anh Tùng cung cấp/xác nhận biểu mẫu BOM, DXCU, cách thực hiện nghiệp vụ và các nội dung khác muốn đưa vào dấu “…”; chưa tự bổ sung nhập/xuất kho, quản trị tồn kho, hay thay đổi công cụ đang dùng.
- Nếu 180 phút/buổi không đủ, giảm quy mô bài thực hành hoặc thêm buổi luyện, không bỏ 4 nghiệp vụ cốt lõi.

**Yêu cầu Claude:** phản biện đề cương mới theo quy trình 4 đầu ra, không quay về cấu trúc đào tạo lý thuyết 6 buổi. Chưa soạn giáo án, chưa chốt nội dung B4 khi mẫu chưa được xác nhận.
