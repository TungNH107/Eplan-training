# Claude – Proposal v2 (Basic Training)

Ngày 25/12/2026. Trả lời [phản biện v1 của GPT](phan-bien-gpt-chuong-trinh-eplan-basic.md). Bản này thay thế [đề xuất v1](de-xuat-chuong-trinh-dao-tao-eplan.md). Anh Tùng là người duyệt cuối.

**Phạm vi theo chỉ đạo của anh Tùng:** đào tạo cơ bản cho nhân viên mới, không đào tạo chuyên sâu.

## A. Phản hồi từng điểm

| Mã | Kết luận | Xử lý trong v2 |
| --- | --- | --- |
| TECH-01 Basic Project | Đồng ý | V1 dùng từ "template" là sai với bản 2022. Đã sửa thành Basic Project `.zw9`. Nguồn GPT dẫn xác nhận điều này |
| TECH-02 Cơ sở dữ liệu vật tư | Đồng ý | Chuyển thành việc chuẩn bị trước lớp, không dạy học viên |
| TECH-03 Data Portal | Đồng ý | Phát sẵn 20–30 vật tư. Tạo Part đơn giản là tùy chọn, không bắt buộc như GPT đề nghị, vì người mới chủ yếu dùng vật tư có sẵn |
| TECH-04 Cấu trúc, mã thiết bị | Đồng ý phần chính | Dạy `=`, `+`, `-`, `&` bằng ví dụ. Không dạy Full DT/Displayed DT thành mục riêng, chỉ giải thích khi học viên gặp. Trang nguồn GPT dẫn không định nghĩa Displayed DT và không nhắc tới `&`, cần bổ sung nguồn nếu muốn đưa vào giáo án |
| TECH-05 Đồng bộ dữ liệu | Đồng ý | Trang trợ giúp mô tả đồng bộ là thao tác do người dùng chạy. V2 không hứa mọi thuộc tính tự đồng bộ. Giảng viên cần thử trên máy thật thuộc tính nào tự cập nhật |
| TECH-06 Năm khái niệm về Function và Part | Đồng ý một phần | Dạy đủ năm khái niệm là quá nhiều cho người mới. V2 chỉ gọi tên ba: Function, Main Function, Part. Việc khớp vật tư với chức năng học qua thao tác ở buổi 3 |
| TECH-07 Giấy phép | Đồng ý | Bỏ bảng gói giấy phép của v1. Bảng trang 61–62 tôi không đọc được đủ rõ để khẳng định, nên yêu cầu thử trên máy lớp học |
| TECH-08 Check Run | Đồng ý | Dùng cấu hình có sẵn. Ghi rõ không thay cho kiểm tra chuyên môn điện |
| Mục 2: Thực hành sớm | Đồng ý | Buổi 1 có 60 phút vẽ contactor và gán vật tư |
| Mục 2: Giảm tải buổi 3–5 | Đồng ý | Bỏ sao – tam giác, bảo vệ trung thế, CT/VT, SCADA khỏi bài thực hành |
| Mục 2: Macro | Đồng ý | Chỉ còn Window Macro đơn giản, sau khi đã tự vẽ bơm 1 |
| Mục 3: Bài nhỏ, bơm 2 xong trước mốc hồ sơ | Đồng ý | 8 trang sơ đồ. Bơm 2 xong ở buổi 5, phát hành ở buổi 6 |
| Mục 3: PLC tùy cấp độ | Không đồng ý | Giữ PLC là bắt buộc nhưng chỉ một nhóm DI/DO. Công ty làm PLC và SCADA, nên nhân viên mới sẽ gặp ngay |
| Mục 4: 4 buổi vẫn khả thi | Chỉ đúng với đầu ra hẹp hơn | 4 buổi đạt 5/8 đầu ra, thiếu cầu đấu, cáp, PLC và Macro. Đề xuất chọn 6 buổi |

## B. Câu hỏi cho GPT ở vòng sau

1. Buổi 5 (PLC 70 phút và Window Macro 60 phút) có còn quá tải với người mới không? Nếu có, nên cắt gì?
2. Tám đầu ra tối thiểu có mục nào thừa hoặc thiếu với nhân viên mới không?
3. Ngưỡng đạt 6/8, bắt buộc mục 3, 4 và 8, có hợp lý không?

Đề nghị không thêm chủ đề nâng cao. Mỗi ý thêm vào cần nêu ý nào sẽ bớt đi.

---

## C. Đề xuất v2 đầy đủ

### Khuyến nghị

**Chọn 6 buổi × 3 giờ cho nhân viên mới, làm một bài duy nhất: tủ điều khiển hai bơm tiêu nước, khoảng 8 trang sơ đồ.** Mỗi tuần có thêm khoảng 1 giờ tự luyện. Tổng cộng 23 giờ: 18 giờ trên lớp và 5 giờ tự luyện.

Sau khóa học, nhân viên mới tự làm được một bộ hồ sơ tủ điện nhỏ theo mẫu có sẵn của công ty, và có người kiểm tra lại. Đây là khóa nhập môn. Khóa không đào tạo người quản trị thư viện, người lập chuẩn hay chuyên gia EPLAN.

Ba nguyên tắc:

1. **Làm trước, gọi tên sau.** Học viên vẽ một contactor ngay buổi 1, rồi mới học các khái niệm vừa dùng.
2. **Dùng đồ có sẵn.** Dự án gốc, vật tư, form báo cáo và cấu hình kiểm tra đều được chuẩn bị trước.
3. **Buổi nào cũng chạy kiểm tra lỗi.** Lỗi được sửa ngay trong tuần, không dồn về cuối khóa.

### Đầu ra tối thiểu

Học viên đạt khóa khi tự làm được 8 việc sau, không cần cầm tay chỉ việc:

1. Tạo dự án từ Basic Project của công ty và đặt trang đúng cấu trúc.
2. Vẽ một trang sơ đồ một sợi và sơ đồ động lực tương ứng.
3. Vẽ mạch điều khiển có tham chiếu chéo đúng giữa cuộn hút và tiếp điểm.
4. Gán vật tư có sẵn cho thiết bị.
5. Tạo cầu đấu và cáp cho một động cơ.
6. Nối tín hiệu vào và ra PLC tới cầu đấu.
7. Dùng Window Macro để tạo thêm một bơm và sửa mã cho đúng.
8. Chạy kiểm tra lỗi, sửa lỗi, xuất BOM, bảng cầu đấu, bảng cáp và PDF.

### So sánh 4, 6 và 8 buổi

Cả ba phương án cùng nhắm tới khóa nhập môn. 8 buổi chỉ thêm giờ luyện, không thêm chủ đề.

| Tiêu chí | 4 buổi (12 giờ) | 6 buổi (18 giờ), đề xuất | 8 buổi (24 giờ) |
| --- | --- | --- | --- |
| Dự án, sơ đồ, vật tư | Có | Có | Có |
| Cầu đấu, cáp | Chỉ xem mẫu | Tự làm | Tự làm |
| PLC | Không | Tự làm một nhóm I/O | Tự làm một nhóm I/O |
| Window Macro | Không | Có | Có |
| Kiểm tra lỗi, báo cáo, PDF | Có, làm nhanh | Có | Có |
| Làm lại một bài từ đầu, không hướng dẫn | Không | Tự luyện ở nhà | 2 buổi trên lớp |
| Đầu ra đạt được | 5/8 | 8/8 | 8/8, thao tác vững hơn |
| Phù hợp khi | Chỉ cần đọc và sửa nhỏ | Nhân viên mới có thể tự luyện 1 giờ mỗi tuần | Không thể tự luyện ngoài giờ, hoặc đợt đầu cho kết quả yếu |

Nên chạy đợt đầu với 6 buổi. Nếu dưới 70% học viên đạt bài kiểm tra cuối, thêm 2 buổi luyện tập cho đợt sau.

### Bài thực hành xuyên suốt

**Tủ điều khiển hai bơm tiêu nước, nguồn 0,4 kV, khởi động trực tiếp, có PLC.** Học viên được phát sẵn sơ đồ một sợi, danh sách thiết bị, danh sách I/O và datasheet. Không yêu cầu tính chọn thiết bị hay thiết kế bảo vệ.

| Trang | Nội dung | Buổi |
| --- | --- | --- |
| 1 | Sơ đồ một sợi | 2 |
| 2 | Nguồn vào và phân phối | 2 |
| 3 | Động lực bơm 1 | 2 |
| 4 | Điều khiển bơm 1 | 3 |
| 5 | Nguồn điều khiển 24 VDC | 3 |
| 6 | Tín hiệu PLC: chạy, sự cố, mức nước, lệnh bơm | 5 |
| 7 | Động lực bơm 2, tạo từ Macro | 5 |
| 8 | Điều khiển bơm 2, tạo từ Macro | 5 |

Báo cáo gồm mục lục, BOM, bảng cầu đấu và bảng cáp, không tính vào 8 trang trên. Bơm 2 xong ở buổi 5, nên hồ sơ đã đủ trước khi kiểm tra và phát hành ở buổi 6.

Mạch trung thế, CT/VT và SCADA không nằm trong bài thực hành. Công ty nên phát thêm 2–3 trang mẫu đã hoàn chỉnh để nhân viên mới tập đọc, vì họ sẽ gặp các mạch này khi làm việc.

### Thứ tự học

| Buổi | Nội dung | Vì sao đặt ở đây |
| --- | --- | --- |
| 1 | Làm quen, tạo dự án, vẽ thiết bị đầu tiên | Thói quen vẽ nét của AutoCAD cần được thay ngay từ đầu |
| 2 | Một sợi và động lực | Mạch quen thuộc nhất với kỹ sư điện, ít khái niệm mới |
| 3 | Điều khiển và vật tư | Tham chiếu chéo chỉ có ý nghĩa khi thiết bị nằm ở nhiều trang |
| 4 | Cầu đấu và cáp | Cần có sẵn thiết bị ở cả hai đầu dây |
| 5 | PLC và Window Macro | Tín hiệu PLC đi qua cầu đấu. Macro chỉ nên dùng sau khi đã tự vẽ một lần |
| 6 | Kiểm tra, báo cáo, bài kiểm tra | Tổng hợp mọi dữ liệu đã nhập |

### Nội dung từng buổi

Mỗi buổi 180 phút, đã gồm 10 phút nghỉ. Thời lượng là đề xuất, cần chạy thử một lần với 1–2 nhân viên trước khi mở lớp.

#### Buổi 1. Làm quen và tạo dự án

| Phút | Nội dung |
| --- | --- |
| 15 | Xem dự án mẫu: đổi một mã thiết bị, cập nhật báo cáo, xem kết quả |
| 30 | Tạo dự án từ Basic Project, làm quen giao diện |
| 35 | Cấu trúc trang và ký hiệu `=`, `+`, `-`, `&` qua ví dụ tủ bơm |
| 10 | Nghỉ |
| 60 | Thực hành: vẽ cuộn hút và tiếp điểm của một contactor, gán một vật tư có sẵn |
| 20 | Gọi tên khái niệm vừa dùng: Function, Main Function, Part |
| 10 | Tổng kết, giao bài |

**Đầu ra:** có dự án đúng cấu trúc và một contactor đúng: nhiều ký hiệu, một mã, một vật tư.

#### Buổi 2. Sơ đồ một sợi và động lực

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 30 | Vẽ trang một sợi theo mẫu phát sẵn |
| 25 | Điện thế và tự động nối dây |
| 10 | Nghỉ |
| 75 | Vẽ nguồn vào và động lực bơm 1 |
| 30 | Điểm ngắt giữa các trang, tham chiếu một sợi – nhiều sợi, chạy kiểm tra lỗi |

**Đầu ra:** hoàn thành trang 1–3, thiết bị trên hai loại sơ đồ dùng cùng mã.

#### Buổi 3. Mạch điều khiển và vật tư

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 65 | Vẽ điều khiển bơm 1: chạy, dừng, duy trì, quá tải, đèn báo |
| 20 | Tham chiếu chéo giữa cuộn hút và tiếp điểm |
| 10 | Nghỉ |
| 45 | Gán vật tư có sẵn, xử lý trường hợp vật tư không khớp chức năng |
| 30 | Xem BOM, chạy kiểm tra lỗi |

**Đầu ra:** hoàn thành trang 4–5, BOM đúng số lượng, không trùng thiết bị.

#### Buổi 4. Cầu đấu và cáp

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 50 | Tạo cầu đấu, đánh số, phân biệt phía trong và phía ngoài tủ |
| 45 | Tạo cáp động cơ và cáp tín hiệu, gán lõi |
| 10 | Nghỉ |
| 25 | Đánh số dây bằng thiết lập có sẵn |
| 40 | Xuất bảng cầu đấu và bảng cáp, đối chiếu với sơ đồ |

**Đầu ra:** bơm 1 có đủ cầu đấu và cáp, báo cáo khớp với sơ đồ.

#### Buổi 5. PLC và dùng lại thiết kế

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 70 | Đặt card PLC có sẵn, gán địa chỉ, nối tín hiệu qua cầu đấu |
| 10 | Nghỉ |
| 60 | Lưu mạch bơm 1 thành Window Macro, chèn thành bơm 2, sửa mã |
| 30 | Kiểm tra mã, cáp và I/O của bơm 2 |

**Đầu ra:** hoàn thành đủ 8 trang sơ đồ.

#### Buổi 6. Kiểm tra, báo cáo và phát hành

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 40 | Chạy kiểm tra lỗi bằng cấu hình có sẵn, đọc và sửa lỗi |
| 35 | Cập nhật mục lục, BOM, bảng cầu đấu, bảng cáp bằng form có sẵn |
| 15 | Xuất PDF, sao lưu dự án |
| 10 | Nghỉ |
| 70 | Bài kiểm tra cá nhân |

**Đầu ra:** bộ hồ sơ PDF hoàn chỉnh và kết quả đánh giá.

### Phạm vi nội dung

| Nhóm | Bắt buộc | Tùy chọn, nếu lớp nhanh | Không dạy trong khóa |
| --- | --- | --- | --- |
| Dự án | Tạo từ Basic Project, cấu trúc trang | Nhập DWG làm hình tham khảo | Tự tạo Basic Project, triển khai KKS hay RDS-PP |
| Sơ đồ | Một sợi, động lực, điều khiển | Đọc trang mẫu trung thế, CT/VT | Thiết kế bảo vệ, SCADA |
| Vật tư | Chọn và gán vật tư có sẵn | Tạo một Part đơn giản | Quản trị cơ sở dữ liệu |
| Đấu nối | Cầu đấu, cáp, đánh số dây | Cầu nối, màn chắn cáp | Tự lập quy tắc đánh số |
| PLC | Card có sẵn, địa chỉ, DI/DO | Một tín hiệu 4–20 mA | Cấu hình bus, trao đổi dữ liệu với phần mềm PLC |
| Tái sử dụng | Window Macro đơn giản |  | Page Macro, biến thể, placeholder, Macro Project |
| Phát hành | Kiểm tra lỗi, báo cáo, PDF |  | Thiết kế form, quản lý phiên bản, Multiuser, Pro Panel, API |

### Đánh giá

**Bài kiểm tra 70 phút, làm một mình, được mở tài liệu:**

1. **Tìm và sửa lỗi (30 phút):** nhận một dự án có 8 lỗi thường gặp, như trùng mã, thiếu vật tư, thiếu tham chiếu, hở kết nối.
2. **Sửa thiết kế (40 phút):** thêm một đèn báo và một tín hiệu PLC cho bơm 1, cập nhật cầu đấu, cáp và báo cáo, rồi xuất PDF.

Giảng viên chấm đạt hoặc chưa đạt theo 8 đầu ra tối thiểu, dựa trên bài kiểm tra và dự án đã nộp. **Học viên đạt khi có ít nhất 6/8, trong đó bắt buộc đạt các mục 3, 4 và 8.** Người chưa đạt được kèm lại đúng phần còn yếu, không học lại cả khóa.

Trong 30 ngày sau khóa, mỗi người làm một phần việc thật và được một kỹ sư có kinh nghiệm kiểm tra. Kiểm tra lỗi của EPLAN chỉ phát hiện lỗi dữ liệu, không thay cho kiểm tra chuyên môn điện.

### Chuẩn bị trước khi mở lớp

Phần này do người đã thạo EPLAN hoặc nhà cung cấp làm, không phải học viên.

- [ ] Một Basic Project (`.zw9`) có khung tên, form báo cáo và cấu hình kiểm tra. Bản 2022 [không còn tạo dự án từ template `.ept`/`.epb`](https://www.eplan.help/en-us/infoportal/content/Plattform/2022/Content/htm/news_p_projekte_basisprojekte_322664.htm)
- [ ] Khoảng 20–30 vật tư đủ cho bài thực hành. Cơ sở dữ liệu cũ `.mdb` phải [chuyển sang định dạng 2022](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/news_p_artikelverwaltung_refactoring_270288.htm), và vật tư mới nhập được bằng EDZ hoặc XML
- [ ] Không phụ thuộc Data Portal, vì dịch vụ này đã [ngừng cho bản 2022 từ 31/12/2023](https://www.eplan.co.uk/services/downloads/)
- [ ] Thử trên máy lớp học: trang một sợi, PLC và báo cáo có mở được với giấy phép đang dùng không
- [ ] Dự án mẫu hoàn chỉnh và dự án cài lỗi cho bài kiểm tra
- [ ] Một trang quy ước đặt mã thiết bị, dây và cáp
- [ ] Mỗi học viên một máy, tối đa 8 người mỗi giảng viên

Video để xem lại sau buổi học: kênh chính thức [How To Eplan](https://www.youtube.com/user/EPLAN/videos) và danh sách [EPLAN for beginners](https://www.youtube.com/playlist?list=PLYGZOaD9WirD-qnd2RX1U4KMFHU96Z7ls). Giảng viên cần chọn trước vài video đúng giao diện 2022, không giao cả kênh.

### Câu hỏi cần chốt

1. Chuẩn mã hóa là gì: IEC 81346, KKS/RDS-PP hay theo từng chủ đầu tư? Đây là quyết định quan trọng nhất vì chi phối cấu trúc từ buổi 1.
2. Công ty đang dùng gói giấy phép nào và có bao nhiêu bản?
3. Mỗi đợt có bao nhiêu nhân viên mới, và ai sẽ hướng dẫn họ trong 30 ngày sau khóa?
4. Ngay sau khóa, nhân viên mới có phải làm hồ sơ trung thế hoặc CT/VT không? Nếu có, nên thêm một buổi riêng sau khóa cơ bản.

### Nguồn tham khảo

Thời lượng, quy mô bài thực hành và ngưỡng đạt là đề xuất chuyên môn, chưa chạy thử trên máy EPLAN. Các dữ kiện về phần mềm lấy từ:

- [Trợ giúp 2022: Basic Project thay cho template](https://www.eplan.help/en-us/infoportal/content/Plattform/2022/Content/htm/news_p_projekte_basisprojekte_322664.htm)
- [Trợ giúp 2022: cơ sở dữ liệu vật tư mới](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/news_p_artikelverwaltung_refactoring_270288.htm)
- [Trợ giúp 2022: chọn vật tư cho thiết bị](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/partselectiongui_h_geraeteauswahl.htm)
- [Trợ giúp 2022: nguyên lý check run](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/msgmanagementgui_k_prueflaufprinzip.htm)
- [Trợ giúp 2022: tham chiếu một sợi – nhiều sợi](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/xessettingsgui_h_symbolquerverweiseerzeugen.htm)
- [Mô tả tính năng EPLAN Electric P8 2022](https://www.eplan.com/content/dam/eplan/corporate/performance-descriptions/2022/en/performance-description-eplan-electric-p8.pdf)
- [Thông báo ngừng Data Portal](https://www.eplan.co.uk/services/downloads/)
- [Danh mục khóa học của EPLAN](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf)
