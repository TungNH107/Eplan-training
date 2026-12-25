# Đề cương đào tạo EPLAN Electric P8 2022 – Basic Training v3.1
Ngày 25/12/2026 | GPT cập nhật theo ý kiến anh Tùng | Chờ Claude phản biện và anh Tùng phê duyệt

**Chỉ đạo bổ sung:** Part (tự tạo vật tư), chạy Connections, chạy Cable và chạy Reports là bốn nghiệp vụ bắt buộc của khóa cơ bản. Học viên phải thực hành trực tiếp, không chỉ xem mẫu hoặc sử dụng kết quả đã tạo sẵn.

Tham chiếu: [Claude v2](claude-de-xuat-v2-eplan-basic.md), [bàn giao](ban-giao-cho-gpt.md), [GPT v1](phan-bien-gpt-chuong-trinh-eplan-basic.md).

## 1. Đối tượng, mục tiêu và thời lượng

- Nhân viên kỹ thuật điện mới sử dụng EPLAN, có nền tảng điện và AutoCAD.
- Phần mềm EPLAN Electric P8 2022.
- **6 buổi × 180 phút = 18 giờ trên lớp; 1 giờ tự luyện giữa mỗi hai buổi = 5 giờ; tổng 23 giờ, trong đó bài đánh giá cá nhân nằm trong buổi 6.**
- Mỗi tuần một buổi. Học qua thiết kế một tủ điều khiển hai bơm đơn giản, không tính toán chọn thiết bị hoặc thiết kế bảo vệ.
- Sau khóa học có thể tự tạo, sửa và phát hành hồ sơ EPLAN cơ bản theo mẫu có sẵn, dưới sự kiểm tra của kỹ sư có kinh nghiệm. Không tương đương đào tạo chuyên gia hay chứng chỉ hãng.

| Phương án | Đánh giá |
|---|---|
| 4 buổi / 12 giờ | Chỉ phù hợp nếu bỏ hoặc giản lược thực hành PLC, cáp, Macro; không giữ đủ mục tiêu hiện tại. |
| **6 buổi / 18 giờ** | **Khuyến nghị**: đủ thời gian cho quy trình cơ bản nếu mẫu, thư viện và bài tập được chuẩn bị sẵn; kiểm chứng bằng lớp thử. |
| 8 buổi / 24 giờ | Chỉ mở thêm 2 buổi luyện tập củng cố cùng nội dung, nếu người mới còn yếu hoặc không có thời gian tự luyện; không thêm chuyên đề nâng cao. |

## 2. Tám đầu ra tối thiểu

| ID | Học viên tự làm được | Dấu hiệu kiểm tra |
|---|---|---|
| O1 | Khởi tạo dự án từ Basic Project .zw9; quản lý trang, đặt mã | Dự án mở được, đúng cây trang và DT theo quy ước mẫu. |
| O2 | Vẽ sơ đồ một sợi, sơ đồ động lực; chạy Update Connections | Hai cách thể hiện có Full DT và representation phù hợp; tạo/cập nhật kết nối và kiểm tra Source/Target trong Connection Navigator. |
| O3 | Vẽ mạch điều khiển | Cuộn hút và tiếp điểm thuộc đúng thiết bị; tham chiếu chéo đúng. |
| O4 | Tự tạo một Part đơn giản, nhập/chọn và gán Part | Tạo Part có mã, hãng, mô tả, thông số, Function Template cơ bản; gán vào thiết bị và kiểm tra BOM. Thực hành trên thư viện bài tập, không ghi đè thư viện chung. |
| O5 | Tạo cầu đấu, cập nhật Connections, định nghĩa/chạy Cable, đánh số dây | Một tuyến mẫu có đúng Source/Target, Part cáp, lõi, mã dây/cáp; kiểm tra Cable/Connection Navigator, chạy tạo cáp tự động theo mẫu khi license cho phép và đối chiếu báo cáo. |
| O6 | Thể hiện PLC DI/DO | Điểm PLC, địa chỉ và tín hiệu khớp I/O List mẫu và cầu đấu liên quan. |
| O7 | Tái sử dụng thiết kế bằng Window Macro | Lưu/nhập một đoạn mạch mẫu, đổi mã và kiểm tra trùng mã. |
| O8 | Kiểm tra, chạy Reports, phát hành | Chạy Update Connections, Check Run, Generate/Update Reports, kiểm tra BOM/Device List, Connection List, bảng cầu đấu/cáp; xuất PDF và sao lưu. |

## 3. Đề cương chi tiết từng buổi

Tất cả thời lượng đã gồm 10 phút nghỉ; 180 phút mỗi buổi. Các khoảng thời gian gồm hướng dẫn ngắn và thao tác; ưu tiên tối thiểu khoảng 100 phút thao tác/đối chiếu trên lớp (buổi 6 bao gồm kiểm tra cá nhân và thực hành kiểm lỗi). Buổi 1 sử dụng một contactor làm ví dụ xuyên suốt; các buổi sau bắt đầu bằng chữa bài, kết thúc bằng kiểm tra sản phẩm. Không dành 1–2 giờ liên tục để giảng lý thuyết.

### Buổi 1 – Làm quen EPLAN và khởi tạo dự án

| Phút | Nội dung |
|---:|---|
| 15 | Tư duy ECAD so với AutoCAD: quan sát cùng một thiết bị, đổi mã, cập nhật báo cáo mẫu. |
| 25 | Ribbon, Insert Center, Page/Device Navigator, Project và cách mở/lưu/backup cơ bản. |
| 30 | Tạo dự án từ Basic Project .zw9; Page Type, tạo/đổi/copy trang; nhận biết =, +, -, & theo mẫu. |
| 10 | Nghỉ |
| 60 | Vẽ cuộn hút và tiếp điểm contactor trên trang thử, gán Part, quan sát Cross-reference; nhận biết Symbol, Function Definition, Main/Auxiliary Function ngay khi thao tác. |
| 25 | Full DT/Displayed DT, quan hệ Device–Part, phân biệt chọn Symbol rồi gán Part và chèn Device có sẵn (minh họa). |
| 15 | Chạy Check Run mẫu, xem lỗi thường gặp, nộp bài. |
| **180** | |

Đầu ra: O1 và bước đầu O3/O4; tạo được dự án và một contactor có tham chiếu đúng. Tự luyện 60 phút: tạo cây trang theo mẫu; đặt thêm một contactor, kiểm tra DT và BOM. Trang thử không tính vào hồ sơ phát hành.

### Buổi 2 – Sơ đồ một sợi và động lực

| Phút | Nội dung |
|---:|---|
| 10 | Chữa bài |
| 30 | Thao tác trên sơ đồ một sợi cấp nguồn và một nhánh bơm theo thiết kế phát sẵn. |
| 30 | Autoconnect, Connection Point/Definition Point, nút nối, Potential; thực hiện Update Connections và mở Connection Navigator xem Source/Target. |
| 10 | Nghỉ |
| 60 | Nguồn vào và mạch động lực DOL bơm 1 trên sơ đồ nhiều sợi; xác định thiết bị, chèn/gán Part. |
| 25 | Interruption Point, tham chiếu liên trang và giữa representation; kiểm tra/đồng bộ thuộc tính khi cần. |
| 15 | Chạy lại Update Connections, kiểm tra Source/Target, Check Run và đối chiếu hai representation. |
| **180** | |

Đầu ra: trang 1–3; O2, O4 một phần. Tự luyện 60 phút: kiểm tra và hoàn thiện trang 1–3; không bắt vẽ dự án mới.

### Buổi 3 – Mạch điều khiển, tạo Part và Macro cơ bản

| Phút | Nội dung |
|---:|---|
| 10 | Chữa bài |
| 45 | Mạch điều khiển DOL bơm 1 theo mẫu; đặt liên kết cuộn hút/tiếp điểm. |
| 45 | Parts Management: tự tạo 1 Part từ datasheet (mã vật tư, hãng, mô tả, mã đặt hàng, thông số, Function Template/chân đấu); minh họa EDZ/XML; gán Part vào thiết bị và kiểm tra BOM. |
| 10 | Nghỉ |
| 15 | Trang nguồn 24 VDC: dùng sơ đồ mẫu, gán DT và Potential. |
| 35 | Window Macro: lưu một đoạn mạch đã vẽ và chèn một macro phát sẵn cho phần còn lại của bơm 2; đổi DT đồng nhất, tránh trùng mã. Hoàn thiện trang thứ hai trong bài tự luyện. |
| 20 | Update Connections, Check Run, kiểm tra tham chiếu và BOM có Part vừa tạo; hoàn thiện nhánh bơm 2 trên SLD theo mẫu. |
| **180** | |

Đầu ra: trang 4–5, một Part tự tạo/gán xuất hiện đúng trong BOM, và bắt đầu/hoàn thiện trang 7–8; O3, O4, O7. Tự luyện 60 phút: hoàn thành cả hai trang bơm 2, đối chiếu SLD, DT và Cross-reference/BOM trước buổi 4. Không dùng Page Macro/Placeholder/Variant.

### Buổi 4 – Cầu đấu, cáp và dây dẫn

| Phút | Nội dung |
|---:|---|
| 10 | Chữa bài, xác nhận đủ trang bơm 2 |
| 45 | Terminal, Terminal Strip, đánh số, phía trong/ngoài tủ: tạo một hàng cầu đấu theo mẫu. |
| 45 | Cáp động cơ: Cable Definition Line/Connection Definition Point; chọn Part cáp, gán lõi, tiết diện, số lõi và Source/Target từ dữ liệu đầu vào. |
| 10 | Nghỉ |
| 25 | Chạy Update Connections → Generate Cables Automatically trên một đoạn mẫu theo Scheme đã chuẩn bị; kiểm tra kết quả trong Cable Navigator, chỉnh mã/lõi; chuẩn bị cầu đấu tín hiệu PLC. |
| 20 | Chạy Connection Numbering và Cable Numbering bằng Scheme có sẵn; kiểm tra dữ liệu trong Navigator. |
| 25 | Chạy Generate/Update Reports cho Connection List, Terminal và Cable List, Check Run; đối chiếu đầu/cuối, lõi và số lượng cáp. |
| **180** | |

Đầu ra: O5; hoàn thành tối thiểu tuyến bơm 1, gán dữ liệu bơm 2. Tự luyện 60 phút: hoàn thiện tuyến bơm 2 và cầu đấu tín hiệu. Không tính chiều dài tuyến cáp từ sơ đồ; nếu cần chiều dài thì lấy dữ liệu phát sẵn.

### Buổi 5 – PLC và tín hiệu cơ bản

| Phút | Nội dung |
|---:|---|
| 10 | Chữa bài |
| 25 | Nhận biết PLC Box, card, chân đấu, địa chỉ, Function Text, PLC Navigator và đọc I/O List. |
| 55 | Đặt card mẫu; thể hiện tối thiểu 2 DI và 1 DO của bơm 1, dùng cầu đấu đã chuẩn bị; điền địa chỉ theo bảng phát sẵn. |
| 10 | Nghỉ |
| 40 | Mở rộng nhóm tín hiệu bơm 2 theo mẫu, đối chiếu tín hiệu mức nước; kiểm tra mã, chân, địa chỉ, dây/cáp và điểm liên kết đã cho. |
| 25 | Đối chiếu danh sách I/O/PLC Navigator với sơ đồ; sửa trường hợp trùng hoặc thiếu địa chỉ, thiếu điểm liên kết. |
| 15 | Check Run, cập nhật danh mục liên quan; xác nhận đủ 8 trang. |
| **180** | |

Đầu ra: O6, đủ sơ đồ của hai bơm trước buổi 6. Tự luyện 60 phút: hoàn thành các tín hiệu còn thiếu, chạy Check Run và chuẩn bị hồ sơ. Không lập trình PLC, mạng, trao đổi AML, AI nâng cao hoặc SCADA. Giảng viên chỉ cung cấp logic và sơ đồ đã duyệt; không yêu cầu người mới tự thiết kế điều khiển bơm.

### Buổi 6 – Chạy Reports, kiểm tra và phát hành hồ sơ

| Phút | Nội dung |
|---:|---|
| 10 | Chữa bài, kiểm tra đủ phần sơ đồ của dự án |
| 20 | Chạy Update Connections, kiểm tra Cable Navigator và Check Run; phân loại lỗi cần sửa. |
| 60 | Reports: chọn Report Type, Form có sẵn, tạo Report Template cơ bản, filter/sort đơn giản; Generate/Update/Generate Project Reports cho mục lục, BOM, Device List, Connection List, bảng cầu đấu và bảng cáp. Thay đổi một thiết bị rồi chạy lại báo cáo, kiểm tra số liệu. |
| 10 | Nghỉ |
| 15 | Xuất PDF, kiểm tra file, sao lưu dự án và quy tắc bàn giao hồ sơ cơ bản. |
| 55 | Bài kiểm tra thực hành cá nhân: 25 phút sửa 3 lỗi và 30 phút thay đổi đơn giản trên dự án mẫu, chạy lại Connections/Reports, xuất PDF. |
| 10 | Tổng kết, phản hồi, xác định các nội dung cần luyện lại. |
| **180** | |

Đầu ra: O8, bộ PDF và backup đã kiểm tra; kết quả đánh giá cho từng học viên. Không bắt tạo mới Form hoặc cấu hình Revision Management.

## 4. Bài tập xuyên suốt và trình tự

Bài tập: tủ điều khiển 2 bơm 0,4 kV DOL, nguồn điều khiển 24 VDC, PLC DI/DO đại diện. Chỉ triển khai dữ liệu/kết nối theo tài liệu chuẩn cho mục đích đào tạo; không phải hồ sơ thi công.

| Trang sơ đồ | Nội dung | Thời điểm hoàn thành |
|---:|---|---|
| 1 | Single Line: cấp nguồn, hai nhánh bơm | B2 bơm 1, hoàn thiện B3 |
| 2 | Nguồn vào, phân phối | B2 |
| 3 | Động lực bơm 1, cầu đấu/cáp bổ sung | B2–B4 |
| 4 | Điều khiển bơm 1, tín hiệu liên quan | B3–B5 |
| 5 | Nguồn 24 VDC | B3 |
| 6 | PLC DI/DO, đấu nối tín hiệu | B5 |
| 7 | Động lực bơm 2, cầu đấu/cáp | B3–B4 |
| 8 | Điều khiển bơm 2, tín hiệu liên quan | B3–B5 |

Mục lục, BOM/Device List, Connection List, bảng cầu đấu và bảng cáp là các trang báo cáo bổ sung, không tính trong 8 trang sơ đồ.

Dữ liệu phát sẵn: Basic Project, thư viện 20–30 part (chọn theo BOM mẫu), macro động lực/điều khiển dự phòng, sơ đồ đã duyệt, datasheet chân đấu, mã thiết bị, bảng cáp, I/O List, form và scheme kiểm tra/đánh số dây. Giảng viên cung cấp bản khôi phục tại mỗi mốc nếu học viên bị tụt lại; sản phẩm nộp phải do học viên tự làm phần bắt buộc.

Lý do trình tự: cấu trúc và DT trước thiết kế → thiết bị và kết nối → điều khiển và tái sử dụng → hoàn thiện giao diện cáp, cầu đấu → PLC → phát hành. Giới thiệu I/O List từ B4 để bố trí cầu đấu, đi sâu PLC ở B5. Check Run và đối chiếu báo cáo rải trong khóa.

## 5. Phân loại nội dung

| Bắt buộc | Tùy chọn (nếu dư thời gian) | Ngoài khóa cơ bản |
|---|---|---|
| Tạo dự án, giao diện, quản lý trang, DT, Function, Device; tự tạo Part đơn giản, gán Part, kiểm tra Function Template | Import EDZ/XML với file mẫu tương thích | Quản trị DB/SQL, quản trị thư viện |
| Một sợi, động lực, điều khiển, Connection, Update Connections, Connection Navigator, Potential, Interruption Point, Cross-reference | Đọc bản vẽ trung thế mẫu | Thiết kế bảo vệ, CT/VT, SCADA |
| Terminal, Cable Definition, Cable Navigator, tạo cáp tự động, Wire/Cable Numbering theo scheme sẵn | Cầu đấu nhiều tầng, shield ở mức xem ví dụ | Quy tắc đánh số nâng cao |
| PLC DI/DO căn bản | Một vòng AI minh họa | Bus, trao đổi dữ liệu PLC, lập trình |
| Window Macro đơn giản | Nhập DWG làm hình tham khảo | Page Macro, Placeholder, Variant, Macro Project |
| Check Run, Report Template cơ bản (form có sẵn), Generate/Update Reports, BOM, Connection/Terminal/Cable List, PDF, backup | Bản vẽ layout 2D mẫu | Pro Panel, Multiuser, Revision Management, tự tạo Form/Basic Project, API |

## 6. Đánh giá

- Trong mỗi buổi, giảng viên chấm đầu ra tương ứng theo bảng O1–O8 và lưu kết quả.
- Bài kiểm tra 55 phút, cá nhân, được mở tài liệu, không được trợ giúp thao tác: 25 phút sửa 3 lỗi dữ liệu; 30 phút thay đổi một thiết bị/tín hiệu đơn giản trong dự án có sẵn, cập nhật và đối chiếu Connections/Cable/Reports, xuất PDF. Tạo Part được đánh giá riêng từ sản phẩm buổi 3; thao tác chạy Cable được đánh giá buổi 4. Bài đánh giá không đòi vẽ lại cả dự án từ trắng.
- Đạt khóa: **tối thiểu 7/8 đầu ra**, bắt buộc O1, O2, O3, O4, O5, O8; không còn lỗi dữ liệu nghiêm trọng trong phạm vi bài kiểm tra và không sửa tay số liệu báo cáo. Cần khắc phục đầu ra còn thiếu trước khi giao công việc tương ứng. Cả 8 đầu ra là mục tiêu cuối khóa, không hạ chuẩn do thiếu license.
- Chưa đạt: bổ sung bài luyện đúng kỹ năng thiếu và đánh giá lại; nếu lớp thử dưới 70% học viên đạt, xem xét điều chỉnh thời lượng hoặc thêm hai buổi thực hành.
- Sau khóa, sản phẩm thực tế đầu tiên phải được người có kinh nghiệm review; Check Run không thay thế kiểm tra điện.

## 7. Điều kiện trước khai giảng

- Máy EPLAN P8 2022 chạy ổn và có license đủ cho phần thực hành Single Line, PLC, Part Management, Connections, Cable và Reports. Kiểm chứng thực tế trước khi quyết định giáo trình; nếu thiếu, xử lý license hoặc trình phương án thay thế để anh Tùng duyệt, không cắt ngầm mục tiêu.
- Phát Basic Project .zw9, dự án hoàn chỉnh mẫu, bản khôi phục từng mốc, Part/EDZ/XML tương thích, form, scheme và mẫu mã.
- Kiểm thử thao tác bằng đúng phiên bản 2022; thống nhất cách đặt mã thiết bị, dây và cáp theo chuẩn nội bộ.
- Giảng viên thử bài với 1–2 người mới, chỉnh thời lượng trước mở lớp.
- Giả định tạm: 1 máy/học viên; tối đa 8 học viên/giảng viên; cấu trúc định danh IEC 81346 cơ bản theo mẫu, chưa yêu cầu hồ sơ CT/VT/trung thế ngay. Chờ anh Tùng xác nhận.
- Không phụ thuộc Data Portal (đã ngừng với Platform 2022). Video bổ trợ từ How To Eplan và EPLAN in a Nutshell; kiểm tra đúng phiên bản trước khi giao, không giao cả playlist.

## 8. Điểm khác Claude v2 – đề nghị Claude phản biện
1. Giữ 6 buổi và cùng 8 đầu ra, đồng ý với PLC DI/DO cơ bản. Cắt hẳn phần kết nối mạng/thiết kế bảo vệ.
2. Dạy Symbol, Function Definition, Main/Auxiliary và Part thông qua một ví dụ ở B1. Full DT/Displayed DT được giải thích 1 lần qua ví dụ, không thành chuyên đề; giảm giảng lý thuyết riêng.
3. **Chuyển Window Macro sang B3**, dùng hai WMacro tách biệt cho hai trang, một phát sẵn nếu cần. Không dồn 130 phút PLC + Macro vào B5. B3 cần thực hành trước bằng part/mạch mẫu, homework hoàn thành bơm 2; bớt thời lượng gán Part trùng lặp (đã có B1–B2). B5 chỉ thực hành PLC.
4. Theo yêu cầu mới của anh Tùng, bắt buộc tự tạo Part, chạy Connections, Cable và Reports. Ưu tiên thêm thời gian cho Report, giảm bài thi cuối còn 55 phút và đánh giá kỹ năng thao tác từ bài thực hành từng buổi. Giữ 7/8 nhưng bắt buộc O2, O4, O5, O8 để không bỏ qua bốn nghiệp vụ.
5. Giữ đúng mục tiêu đào tạo cơ bản, không nâng lên key user. Số giờ, trang và ngưỡng chưa được kiểm nghiệm. Nếu thêm 2 buổi, chỉ luyện lại cùng chủ đề.
6. Cần kiểm tra tác vụ thực tế và license. Không giả định mọi thuộc tính đồng bộ tự động hoặc mọi máy đều cài module giống nhau.

## 9. Nguồn kỹ thuật phiên bản 2022
- [Creating Parts](https://www.eplan.help/en-US/Infoportal/Content/Plattform/2022/Content/htm/articlesgui_h_artikelerstellen.htm); [Updating Connections](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/connectionbrowsergui_h_verbindungenbearbeiten.htm); [Generating Cables Automatically](https://www.eplan.help/en-US/Infoportal/Content/Plattform/2022/Content/htm/cablegui_h_kabelerzeugen.htm); [Generating a Report Template](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/formgeneratorgui_h_vorlageerstellen.htm); [Generating Project Reports](https://eplan.help/en-us/infoportal/content/plattform/2022/content/htm/formgeneratorgui_h_projektauswerten.htm).
- [Basic Project thay Project Template](https://www.eplan.help/en-us/infoportal/content/Plattform/2022/Content/htm/news_p_projekte_basisprojekte_322664.htm)
- [Cấu trúc EN 81346](https://www.eplan.help/en-us/infoportal/content/plattform/2022/content/htm/projectstructure_k_referenzkennzeichnung.htm); [Full DT/Displayed DT](https://www.eplan.help/en-us/infoportal/content/plattform/2022/content/htm/devicetaggui_r_locationbox.htm); [nhận diện trang IEC/EN 61355, document type](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/projectstructure_k_objektkennzeichen.htm)
- [Device Selection](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/partselectiongui_k_vorgehensweise.htm)
- [Cross-reference](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/xessettingsgui_k_querverweisarten.htm); [Synchronization and Correction](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/adjustdata_k_start.htm)
- [Inserting Macros và đánh số khi chèn](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/macrosgui_h_makrosauswaehlen.htm)
- [PLC Connection Points](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/plcgui_k_spsanschluesse.htm); [Connection numbering](https://eplan.help/en-us/infoportal/content/plattform/2022/content/htm/wirenumberinggui_d_verbnumformate.htm)
- [Check Runs](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/msgmanagementgui_k_prueflaufprinzip.htm); [Parts Management 2022](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/news_p_artikelverwaltung_refactoring_270288.htm); [Data Portal ngừng 2022](https://www.eplan.co.uk/services/downloads/)
- [Performance Description 2022, licensing](https://www.eplan.com/content/dam/eplan/corporate/performance-descriptions/2022/en/performance-description-eplan-electric-p8.pdf#page=61).

**Yêu cầu Claude:** phản biện v3.1, ưu tiên bốn nghiệp vụ mới được anh Tùng yêu cầu, theo 3 tiêu chí: đúng EPLAN 2022, vừa sức trong 180 phút, không trượt sang nâng cao. Đặc biệt đánh giá việc chuyển Macro sang B3, yêu cầu đầu ra và phân bổ thời gian. Không soạn giáo án/slide; chờ anh Tùng phê duyệt.
