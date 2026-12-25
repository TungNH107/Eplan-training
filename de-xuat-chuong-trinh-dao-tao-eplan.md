# Đề xuất chương trình đào tạo nội bộ EPLAN Electric P8 2022

> Bản v1, đã được thay bằng [đề xuất v2 (Basic Training)](claude-de-xuat-v2-eplan-basic.md).

Phiên bản ngày 25/12/2026

## Khuyến nghị

**Chọn 8 buổi × 3 giờ, kèm bài thực hành khoảng 2 giờ giữa hai buổi, và làm một dự án duy nhất từ đầu đến cuối.** Tổng khối lượng là 38 giờ: 24 giờ trên lớp và 14 giờ thực hành.

- **Dự án xuyên suốt:** hệ thống tự dùng và bơm tiêu của nhà máy thủy điện. Dự án này chạm đủ trung thế, hạ thế, bảo vệ, điều khiển, PLC và đo lường.
- **Chương trình cắt được ở buổi 6.** Hết buổi 6, học viên đã phát hành được một bộ hồ sơ hoàn chỉnh. Buổi 7–8 dạy tái sử dụng và làm việc nhóm. Nếu ngân sách chỉ cho phép 6 buổi, hai buổi cuối dành riêng cho nhóm key user.
- **Không nên chọn 4 buổi** nếu vẫn giữ nguyên 9 mục tiêu đã đặt ra.
- **Việc cần xử lý trước khi khai giảng:** Data Portal không còn hỗ trợ bản 2022, nên phải chuẩn bị sẵn thư viện vật tư (xem mục Điều kiện cần chuẩn bị).

Yếu tố quyết định thành công không phải là số buổi, mà là có dự án mẫu và thư viện chuẩn của công ty trước buổi 1. Thiếu hai thứ này, 8 buổi cũng chỉ đào tạo được người biết vẽ bằng EPLAN.

## Phản biện cách đào tạo EPLAN thông thường

Khóa EPLAN phổ thông thường dạy *phần mềm có gì*. Kỹ sư đã giỏi AutoCAD lại cần học *dữ liệu chảy thế nào*. Sáu điểm tôi đề xuất làm khác:

| Cách làm thường gặp | Vấn đề với nhóm học viên này | Đề xuất |
| --- | --- | --- |
| Dạy lần lượt theo menu và lệnh | Người quen AutoCAD sẽ tìm lệnh tương đương và tiếp tục vẽ nét | Dạy theo vòng đời của một thiết bị: tạo, thể hiện, gán vật tư, đấu nối, xuất báo cáo |
| Dạy Symbol trước, thiết bị sau | Symbol bị hiểu như block, dẫn tới trùng mã và BOM sai | Dạy bộ ba Function – Device – Part ngay buổi 1, Symbol chỉ là hình thể hiện |
| Để kiểm tra lỗi và báo cáo về cuối khóa | Lỗi dữ liệu tích lũy nhiều tuần, học viên không thấy lợi ích sớm | Chạy check run và xem báo cáo ở mọi buổi. Buổi 6 chỉ dạy cách cấu hình |
| Bài tập rời: một mạch khởi động, một trang PLC | Không bộc lộ lỗi liên trang, liên tủ, liên hồ sơ | Một dự án lớn dần, kết quả buổi trước là đầu vào buổi sau |
| Cho người mới tự tạo template, form, thư viện từ đầu | Mỗi người tạo một chuẩn riêng, mất nhiều giờ cho việc ít khi làm | Key user chuẩn bị trước. Học viên dùng chuẩn trước, sửa chuẩn sau |
| Dùng ví dụ máy móc, băng tải | Thiếu sơ đồ một sợi, mạch CT/VT, mạch cắt 110 VDC | Lấy ví dụ từ nhà máy điện và trạm |

**Lộ trình chính hãng cũng không nên sao chép nguyên.** Khóa nhập môn Essentials có cả sơ đồ thủy lực – khí nén, còn kiểm tra logic sơ đồ lại nằm ở khóa Extension tiếp theo ([danh mục khóa học EPLAN](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf)). Với nhóm này, nội dung đầu nên bỏ và nội dung sau phải đưa lên sớm.

**Hai mục tiêu trong đề bài cũng cần điều chỉnh:**

- *Xây dựng thư viện* không nên là yêu cầu như nhau cho mọi người. Mọi kỹ sư cần tạo được một Part và một Macro đúng chuẩn. Quyền đưa vào thư viện chung chỉ nên thuộc 1–2 key user.
- *Phối hợp nhiều kỹ sư* trước hết là quy tắc phân chia và đặt mã, sau đó mới là tính năng phần mềm. Dạy tính năng mà chưa có quy tắc sẽ chỉ làm xung đột xảy ra nhanh hơn.

## Kết quả nghiên cứu

### Chương trình chính hãng

Khóa phù hợp nhất để tham chiếu là **Energy Design Essentials**, không phải khóa cơ bản phổ thông. Đây là khóa cho người mới dùng EPLAN trong lĩnh vực phân phối điện.

| Khóa | Thời lượng | Nội dung dùng được cho chương trình này |
| --- | --- | --- |
| [Energy Design Essentials](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf) | 5 ngày | Sơ đồ một sợi, sơ đồ tổng quan có nhị thứ, mã hóa theo ISO 81346-10 và IEC 61355, nhập DXF/DWG |
| [Electrical Design Essentials](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf) | 5 ngày | Dự án, template, thiết bị bảo vệ, PLC, cầu đấu, báo cáo |
| [Electrical Design Extension](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf) | 3 ngày | Kiểm tra logic, dữ liệu gốc, quản lý thay đổi, báo cáo nâng cao |
| [Parts and Master Data](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf) | 2 ngày | Quản lý vật tư, form công ty. Dành cho key user |
| [PLC and BUS Systems](https://www.eplan.com/de-en/services/training/eplan-certified-engineer/) | 2 ngày | Tham chiếu cho buổi 5 |

Để đạt chứng chỉ [Eplan Certified Engineer](https://www.eplan.com/de-en/services/training/eplan-certified-engineer/) mức Silver, học viên cần 5 + 3 + 2 + 2 ngày học và 2 ngày thi. So với 12 ngày học đó, chương trình nội bộ chỉ có 24 giờ trên lớp. Vì vậy phải chọn lọc mạnh, và không nên tuyên bố đầu ra tương đương chứng chỉ hãng.

### Nguồn YouTube

Đánh giá dưới đây dựa trên mô tả kênh, tên và ngày đăng video, chưa phải xem toàn bộ video. Giảng viên cần xem trước từng video trước khi giao.

| Kênh | Bản chất | Nên dùng để | Lưu ý |
| --- | --- | --- | --- |
| [How To Eplan](https://www.youtube.com/user/EPLAN/videos) | Kênh hướng dẫn chính thức của EPLAN | Nguồn ưu tiên cho thao tác chuẩn | Kiểm tra phiên bản trong video, vì các bản sau 2022 có chức năng mới |
| [EPLAN in a Nutshell](https://www.youtube.com/@eplaninanutshell/playlists) | Kênh của Kai Hennings, video ngắn theo từng chủ đề. [Danh sách cho người mới](https://www.youtube.com/playlist?list=PLYGZOaD9WirD-qnd2RX1U4KMFHU96Z7ls) có 47 video | Xem trước và tra cứu sau buổi học | Một số video có từ 2020, trước khi bản 2022 đổi giao diện |
| [EPLAN Essentials w/ Uncle Kruno](https://www.youtube.com/@UncleKruno) | Kênh của Kruno Kutnohorski, tập trung vào **Pro Panel** | Tham khảo khi mở rộng sang thiết kế tủ 3D | Không phù hợp làm trục chính cho Electric P8 |

Ba kênh này là thư viện tra cứu, không phải giáo trình. Video ngắn dạy tốt *cách làm một thao tác*. Chúng ít giúp được phần khó nhất: quyết định cấu trúc, đặt mã và xử lý thay đổi trên một dự án thật.

## Thứ tự kiến thức

```mermaid
flowchart TD
  T1["Tầng 1 · Nền dữ liệu (buổi 1)<br/>Mô hình dữ liệu · Cấu trúc dự án"]
  T2["Tầng 2 · Sơ đồ (buổi 2–3)<br/>Một sợi và động lực · Mạch điều khiển"]
  T3["Tầng 3 · Đấu nối (buổi 4–5)<br/>Cầu đấu, cáp, dây dẫn · PLC và đo lường"]
  T4["Tầng 4 · Phát hành và tái sử dụng (buổi 6–8)<br/>Phát hành hồ sơ · Thư viện, Macro · Làm việc nhóm"]
  C["Check run và báo cáo<br/>chạy ở mọi buổi"]
  T1 --> T2 --> T3 --> T4
  C -.- T1
  C -.- T2
  C -.- T3
  C -.- T4
```

Tầng 1 · Nền dữ liệu (buổi 1) · Mô hình dữ liệu · Function, Device, Part, Connection · Cấu trúc dự án · Chức năng, vị trí, loại tài liệu\
Tầng 2 · Sơ đồ (buổi 2–3) · Một sợi và động lực · Một thiết bị, hai cách thể hiện · Mạch điều khiển · Tham chiếu chéo, gán vật tư\
Tầng 3 · Đấu nối (buổi 4–5) · Cầu đấu, cáp, dây dẫn · Ranh giới giữa các tủ · PLC và đo lường · I/O nối tới tận thiết bị hiện trường\
Tầng 4 · Phát hành và tái sử dụng (buổi 6–8) · Phát hành hồ sơ · Cấu hình báo cáo · Thư viện, Macro · Tái sử dụng · Làm việc nhóm · Quy tắc phân chia\
Check run · và báo cáo · chạy ở mọi buổi

| Quyết định về thứ tự | Lý do |
| --- | --- |
| Mô hình dữ liệu trước mọi thao tác vẽ | Thói quen vẽ nét của AutoCAD hình thành ngay giờ đầu tiên và rất khó sửa về sau |
| Cấu trúc dự án trước sơ đồ | Mã đầy đủ của thiết bị gồm cả chức năng và vị trí. Đổi cấu trúc giữa chừng kéo theo đổi mã hàng loạt |
| Sơ đồ một sợi đi cùng sơ đồ động lực | Đây là điểm xuất phát tự nhiên của kỹ sư điện. EPLAN [tạo được tham chiếu chéo](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/xessettingsgui_h_symbolquerverweiseerzeugen.htm) giữa hai cách thể hiện của cùng thiết bị, nên đây là minh chứng trực quan nhất cho tư duy dữ liệu |
| Gán Part trước khi dạy cầu đấu và PLC | Part quyết định số tiếp điểm, chân đấu và dòng BOM |
| Cầu đấu và cáp trước PLC | Tín hiệu I/O chỉ hoàn chỉnh khi đi qua cầu đấu và cáp tới thiết bị hiện trường |
| Dùng báo cáo sớm, cấu hình báo cáo muộn | Đọc báo cáo giúp phát hiện lỗi ngay. Sửa form chỉ có ý nghĩa khi dữ liệu đã đúng |
| Macro sau khi đã tự vẽ ít nhất một lần | Macro nhân bản cả lỗi. Người chưa hiểu mạch gốc sẽ không phát hiện được |
| Làm việc nhóm cuối cùng | Cần cấu trúc, thư viện và quy tắc kiểm tra đã ổn định |

## So sánh phương án 4, 6 và 8 buổi

Phương án 8 buổi là phương án ngắn nhất chạm đủ 9 mục tiêu mà vẫn còn thời gian để học viên mắc lỗi và sửa lỗi.

| Tiêu chí | 4 buổi | 6 buổi | 8 buổi (đề xuất) |
| --- | --- | --- | --- |
| Giờ trên lớp | 12 | 18 | 24 |
| Giờ thực hành giữa buổi (2 giờ mỗi lần) | 6 | 10 | 14 |
| Tổng giờ | 18 | 28 | 38 |
| Cấu trúc, sơ đồ, gán vật tư | Đạt, ít luyện tập | Đạt | Đạt |
| Cầu đấu, cáp, dây | Giới thiệu | Đạt | Đạt |
| PLC và đo lường | Giới thiệu | Đạt | Đạt |
| Kiểm tra lỗi, phát hành hồ sơ | Chỉ xuất báo cáo có sẵn | Đạt | Đạt |
| Thư viện, Macro | Không | Chỉ dùng thứ có sẵn | Tự tạo đúng chuẩn |
| Làm việc nhóm | Không | Nghe quy tắc | Thực hành thật |
| Năng lực sau khóa | Đọc và sửa dự án có sẵn | Tự làm một dự án nhỏ | Làm dự án theo nhóm, tái sử dụng thiết kế |
| Rủi ro chính | Quay lại AutoCAD khi gặp dự án thật | Mỗi người một cách, khó chuẩn hóa | Kéo dài 2 tháng, dễ nghỉ học khi dự án gấp |

**Khi nào chọn phương án khác:**

- **4 buổi** hợp với người duyệt bản vẽ, quản lý dự án hoặc kỹ sư chỉ cần đọc và chỉnh sửa nhỏ.
- **6 buổi** hợp khi công ty đã có sẵn thư viện, Macro và key user thành thạo.
- **Hơn 8 buổi** không cần thiết cho số đông. Phần thêm nên là buổi hỗ trợ trên dự án thật, không phải bài giảng.

Học rải theo tuần là lựa chọn đúng, miễn là có thực hành giữa các buổi. Một [phân tích gộp 63 nghiên cứu](https://www.gwern.net/docs/spaced-repetition/1999-donovan.pdf) cho thấy luyện tập giãn cách đạt kết quả cao hơn luyện tập dồn (mức ảnh hưởng 0,46). Nếu bỏ bài giữa buổi, lợi thế này mất và mỗi buổi sẽ phải ôn lại nhiều hơn.

## Dự án xuyên suốt

**Hệ thống tự dùng 22/0,4 kV và trạm bơm tiêu của một nhà máy thủy điện nhỏ**, quy mô khoảng 25–30 trang. Dự án đủ nhỏ để làm trong 8 tuần và đủ rộng để dùng gần hết các tính năng cần học. Thông số dưới đây là số liệu bài tập, có thể thay bằng một dự án đã hoàn thành của công ty.

| Khu vực | Phạm vi thiết kế | Kỹ năng EPLAN chính | Buổi |
| --- | --- | --- | --- |
| Tủ lộ ra 22 kV `+H01` | Máy cắt, CT, VT, rơle 50/51 và 50N/51N, mạch đóng cắt 110 VDC | Một sợi, nhiều sợi, tham chiếu chéo | 2–3 |
| Tủ phân phối 0,4 kV `+NE01` | Máy cắt tổng, 3 lộ ra, đồng hồ đa năng | Điện thế, điểm ngắt, gán vật tư | 2–3 |
| Khởi động bơm `+MCC01` | 2 bơm 30 kW sao – tam giác, luân phiên và dự phòng | Bơm 1 vẽ tay, bơm 2 sinh từ Macro | 3, 7 |
| Tủ điều khiển `+CP01` | PLC có DI, DO, AI. Truyền thông Modbus với đồng hồ, Ethernet lên SCADA | PLC box, địa chỉ, trang tổng quan I/O | 5 |
| Hiện trường `+FLD` | Cảm biến mức 4–20 mA, công tắc áp suất, động cơ | Cáp, cầu đấu, chống nhiễu | 4–5 |

Ba tình huống được cài sẵn để buộc học viên dùng dữ liệu thay vì vẽ tay:

1. **Đổi vật tư (buổi 3):** máy cắt tổng đổi hãng. BOM phải đúng mà không sửa tay dòng nào.
2. **Đổi thiết kế (buổi 6):** thêm một tín hiệu liên động từ tủ 22 kV về PLC. Thay đổi phải đi qua sơ đồ, cầu đấu, cáp, I/O và báo cáo.
3. **Mở rộng (buổi 7):** thêm bơm 3. Mục tiêu dưới 30 phút nhờ Macro.

## Nội dung từng buổi

Mỗi buổi 180 phút, gồm 10 phút nghỉ. Khoảng hai phần ba thời gian là học viên tự thao tác. Mười phút đầu các buổi 2–8 dùng để chữa lỗi phổ biến của bài giữa buổi.

### Buổi 1. Tư duy dữ liệu và cấu trúc dự án

| Phút | Nội dung |
| --- | --- |
| 40 | Mổ xẻ dự án mẫu hoàn chỉnh: đổi một mã thiết bị và quan sát sơ đồ, BOM, bảng cầu đấu thay đổi theo |
| 40 | Function, Device, Part, Connection. Đối chiếu với Block, Attribute, Layer của AutoCAD |
| 20 | Giao diện 2022: ribbon, Insert Center, các navigator |
| 10 | Nghỉ |
| 55 | Tạo dự án từ template công ty, khai báo cấu trúc `=`, `+`, `&`, tạo cây trang |
| 15 | Chạy check run đầu tiên, tổng kết |

- **Đầu ra:** tạo được dự án đúng cấu trúc. Giải thích được vì sao một thiết bị có nhiều symbol nhưng chỉ có một mã và một bộ vật tư.
- **Bài giữa buổi:** lập cây trang và danh sách mã vị trí cho toàn dự án.

### Buổi 2. Sơ đồ một sợi và động lực

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 50 | Sơ đồ một sợi: lộ 22 kV, máy biến áp, tủ 0,4 kV |
| 25 | Điện thế, tự động nối dây, điểm ngắt giữa các trang |
| 10 | Nghỉ |
| 60 | Sơ đồ động lực nhiều sợi cho cùng thiết bị, liên kết với trang một sợi |
| 25 | Check run, sửa lỗi trùng mã và thiếu main function |

- **Đầu ra:** vẽ được hai loại sơ đồ dùng chung mã thiết bị. Điều hướng qua lại được bằng tham chiếu chéo.
- **Bài giữa buổi:** hoàn thiện 3 lộ ra 0,4 kV.

### Buổi 3. Mạch điều khiển, bảo vệ và gán vật tư

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 50 | Mạch bơm 1: cuộn hút, tiếp điểm, main function và auxiliary function, contact image |
| 40 | Mạch đóng cắt máy cắt 22 kV 110 VDC, tín hiệu từ rơle bảo vệ |
| 10 | Nghỉ |
| 45 | Gán Part, kiểm tra số tiếp điểm dùng và còn trống, xem BOM |
| 25 | Tình huống 1: đổi hãng máy cắt tổng |

- **Đầu ra:** thiết kế mạch điều khiển có tham chiếu chéo đúng. BOM không trùng và không thiếu.
- **Bài giữa buổi:** hoàn thiện mạch bơm 1 và gán vật tư cho toàn bộ thiết bị đã vẽ.

### Buổi 4. Cầu đấu, cáp và dây dẫn

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 50 | Cầu đấu: định nghĩa hàng kẹp, thứ tự, phía trong và phía ngoài tủ, cầu nối |
| 40 | Cáp: định nghĩa, gán lõi, tiết diện, màn chắn |
| 10 | Nghỉ |
| 35 | Đánh số dây theo quy tắc công ty |
| 35 | Xuất bảng cầu đấu, bảng cáp, danh sách đấu nối. Đối chiếu ngược với sơ đồ |

- **Đầu ra:** thợ đấu nối làm được từ báo cáo mà không cần hỏi lại.
- **Bài giữa buổi:** hoàn thiện cáp giữa ba tủ `+H01`, `+NE01`, `+MCC01`.

### Buổi 5. PLC, SCADA và đo lường

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 50 | PLC box, card, kênh. Trang tổng quan và trang đấu nối dùng chung dữ liệu |
| 30 | Địa chỉ, tên tín hiệu, nhập và xuất danh sách I/O |
| 10 | Nghỉ |
| 50 | Vòng đo 4–20 mA, mạch CT/VT qua khối thử nghiệm, nối đất màn chắn |
| 15 | Trang tổng quan mạng Modbus và Ethernet lên SCADA |
| 15 | Check run cho PLC |

- **Đầu ra:** truy được một tín hiệu từ cảm biến qua cáp, cầu đấu tới địa chỉ PLC, chỉ bằng navigator.
- **Bài giữa buổi:** hoàn thiện `+CP01`, đối chiếu danh sách I/O với kỹ sư lập trình.

### Buổi 6. Kiểm tra, báo cáo và phát hành hồ sơ

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 40 | Cấu hình check run theo giai đoạn. Phân biệt lỗi phải sửa và cảnh báo chấp nhận được |
| 45 | Report template: mục lục, BOM, cầu đấu, cáp. Lọc và sắp xếp |
| 10 | Nghỉ |
| 45 | Tình huống 2: xử lý thay đổi liên động, tính bằng thời gian thật |
| 30 | Phát hành PDF và DWG, quản lý phiên bản, kiểm tra chéo hồ sơ của bạn học |

- **Đầu ra:** phát hành một bộ hồ sơ hoàn chỉnh, không còn lỗi mức nghiêm trọng. **Đây là mốc đánh giá giữa khóa.**
- **Bài giữa buổi:** sửa hồ sơ theo nhận xét kiểm tra chéo.

### Buổi 7. Thư viện, Macro và chuẩn hóa

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 45 | Tạo một Part đúng chuẩn: thông số, function template, gắn Macro |
| 20 | Symbol: khi nào cần tạo mới, khi nào không nên |
| 10 | Nghỉ |
| 60 | Window macro và page macro, biến thể, placeholder object. Sinh bơm 2 từ bơm 1 |
| 25 | Tình huống 3: thêm bơm 3 |
| 10 | Quy trình đề xuất và duyệt đưa vào thư viện chung |

- **Đầu ra:** tạo được Part và Macro mà đồng nghiệp dùng ngay không phải sửa.
- **Bài giữa buổi:** mỗi người đóng góp một Macro từ công việc thật, key user duyệt.

### Buổi 8. Phối hợp nhóm và bảo vệ dự án

| Phút | Nội dung |
| --- | --- |
| 10 | Chữa bài |
| 30 | Quy tắc phân chia theo vị trí và chức năng, dải mã, điểm giao tiếp giữa các phần |
| 60 | Nhóm 3–4 người cùng sửa một dự án, chủ động tạo và xử lý xung đột |
| 10 | Nghỉ |
| 25 | Đồng bộ dữ liệu gốc giữa dự án và thư viện, sao lưu, nhật ký thay đổi |
| 30 | Kiểm tra chéo giữa các nhóm theo checklist |
| 15 | Giao bài thi và kế hoạch 60 ngày |

- **Đầu ra:** nhóm hoàn thành một thay đổi chung mà không trùng mã, không mất dữ liệu.

Bài thi thực hành tổ chức riêng sau buổi 8 từ 1 đến 2 tuần, không tính vào 24 giờ học.

## Phân loại nội dung

Tiêu chí phân loại: nếu làm sai mà hồ sơ phát hành bị sai, nội dung đó là bắt buộc.

| Nhóm kiến thức | Bắt buộc | Nâng cao (key user) | Tự nghiên cứu |
| --- | --- | --- | --- |
| Dự án | Cấu trúc, trang, dùng template | Tạo template, quyền người dùng | Tùy biến giao diện, phím tắt |
| Sơ đồ | Một sợi, động lực, điều khiển, tham chiếu chéo | Project options cho nhiều cấu hình | Mẹo vẽ nhanh, nhập hình DWG |
| Vật tư | Gán Part, tạo một Part đúng chuẩn | Quản trị cơ sở dữ liệu, phân loại, liên kết ERP | Tra vật tư trên trang của hãng |
| Đấu nối | Cầu đấu, cáp, đánh số dây | Cầu đấu nhiều tầng, quy tắc đánh số phức tạp | Nhãn in |
| PLC | Card, địa chỉ, danh sách I/O, tổng quan | Trao đổi dữ liệu với phần mềm lập trình PLC | Cấu hình bus theo từng hãng |
| Báo cáo | Tạo, lọc, cập nhật, phát hành | Thiết kế form và khung tên | Báo cáo đồ họa |
| Chuẩn hóa | Dùng và tạo Macro, placeholder cơ bản | Macro project, script, tự sinh sơ đồ | Tìm hiểu EEC, eBuild |
| Phối hợp | Quy tắc phân chia, xử lý xung đột, check run | Quản lý phiên bản nâng cao | eView |

**Để ngoài chương trình:** sơ đồ thủy lực – khí nén, P&ID, tủ 3D Pro Panel, lập trình API và kiến thức điện cơ bản. Pro Panel nên là khóa riêng nếu công ty tự sản xuất tủ.

## Đánh giá năng lực

Đánh giá bằng **khả năng xử lý thay đổi**, không bằng bản vẽ đẹp hay bài trắc nghiệm. Bản vẽ tĩnh có thể vẽ như AutoCAD mà vẫn trông đúng. Chỉ khi có thay đổi mới lộ ra dữ liệu có thật sự liên kết hay không.

| Thời điểm | Hình thức | Mục đích |
| --- | --- | --- |
| Trước buổi 1 | Khảo sát 15 phút | Xếp nhóm, chọn key user |
| Mỗi buổi | Nộp dự án, đếm lỗi check run | Phát hiện sớm người bị tụt lại |
| Buổi 6 | Hồ sơ hoàn chỉnh lần 1 | Quyết định ai cần hỗ trợ trước buổi 7 |
| 1–2 tuần sau buổi 8 | Thi thực hành cá nhân 3 giờ | Cấp chứng nhận nội bộ |
| Sau 30 và 60 ngày | Rà soát một dự án thật | Đo mức áp dụng vào công việc |

### Bài thi thực hành 3 giờ

1. **Tìm lỗi (45 phút):** nhận dự án cài sẵn 15 lỗi, tìm, sửa và giải thích nguyên nhân.
2. **Thiết kế (90 phút):** thêm một lộ động cơ có điều khiển từ PLC, từ sơ đồ một sợi đến báo cáo.
3. **Thay đổi (45 phút):** nhận yêu cầu thay đổi, cập nhật và phát hành phiên bản mới kèm danh sách khác biệt.

### Thang điểm

| Tiêu chí | Điểm |
| --- | --- |
| Cấu trúc dự án và mã thiết bị | 20 |
| Sơ đồ, tham chiếu chéo và vật tư | 25 |
| Cầu đấu, cáp và PLC | 20 |
| Kiểm tra lỗi và báo cáo | 20 |
| Tái sử dụng và phối hợp | 15 |
| **Tổng** | **100** |

**Điều kiện loại, bất kể tổng điểm:** sửa tay số liệu trong báo cáo, dùng nét vẽ thay cho kết nối, hoặc còn thiết bị trùng mã khi phát hành.

| Mức | Điểm | Quyền hạn đề xuất |
| --- | --- | --- |
| 1. Có hỗ trợ | 60–74 | Làm phần việc được giao, có người kiểm tra |
| 2. Độc lập | 75–89 | Tự phụ trách một tủ hoặc một hệ thống |
| 3. Key user | Từ 90, và có Macro được duyệt | Duyệt thư viện, hướng dẫn người khác |

Công ty nên theo dõi thêm ba chỉ số trên dự án thật: số lỗi mỗi 100 trang khi phát hành, số giờ xử lý một thay đổi, và tỷ lệ trang sinh từ Macro. Hãy đo mức hiện tại trước khóa học để có cơ sở so sánh.

## Điều kiện cần chuẩn bị

### Rủi ro của phiên bản 2022

- **Data Portal:** EPLAN thông báo [ngừng Data Portal cho Platform 2022 từ 31/12/2023](https://www.eplan.co.uk/services/downloads/). Hiện Data Portal [yêu cầu bản 2023 trở lên](https://www.eplan.com/gb-en/blog/software/get-to-know-eplan-data-portal). Các video dạy tải vật tư trực tiếp vì vậy có thể không làm theo được.
- **Windows 11:** [bảng tương thích của EPLAN](https://eplan.help/en-us/Infoportal/Content/SwReqs/Content/htm/SwReqs_k_os.htm) không đánh dấu hỗ trợ bản 2022 cho các bản dựng Windows 11 mới (26200). Cần kiểm tra máy học viên trước.
- **Nâng cấp:** nếu công ty có kế hoạch lên bản mới trong 12 tháng tới, nên nâng cấp trước khi xây template và thư viện.

### Giấy phép

[Tài liệu mô tả tính năng bản 2022](https://www.eplan.com/content/dam/eplan/corporate/performance-descriptions/2022/en/performance-description-eplan-electric-p8.pdf) ghi gói tối thiểu cho từng chức năng. Hãy xác nhận lại với nhà cung cấp theo hợp đồng thực tế.

| Chức năng dùng trong khóa | Gói ghi trong tài liệu | Buổi bị ảnh hưởng |
| --- | --- | --- |
| Nhiều người cùng sửa một dự án | Compact + | 8 |
| Sơ đồ một sợi | Select + | 2 |
| PLC và bus mở rộng | Select + | 5 |
| Quản lý quyền, project options | Professional+ | Nâng cao |
| Quản lý phiên bản (Revision Management) | Collaboration | 6 |

### Việc phải xong trước buổi 1

- [ ] Chỉ định 1–2 key user, cho học trước 2–3 tuần
- [ ] Dự án mẫu hoàn chỉnh để mổ xẻ ở buổi 1
- [ ] Template dự án, khung tên và form báo cáo của công ty
- [ ] Thư viện khoảng 60–80 Part cho dự án bài tập, lấy từ tệp EDZ của hãng hoặc nhập tay
- [ ] Quy tắc mã thiết bị, mã dây và mã cáp, tối đa 4 trang
- [ ] Một máy có bản quyền cho mỗi học viên, lớp không quá 8–10 người mỗi giảng viên

### Câu hỏi cần chốt

1. Chuẩn mã hóa là gì: IEC 81346, KKS/RDS-PP hay theo từng chủ đầu tư? Đây là quyết định quan trọng nhất vì chi phối cấu trúc từ buổi 1.
2. Công ty đang dùng gói giấy phép nào và có bao nhiêu bản?
3. Có bao nhiêu học viên, và ai sẽ là key user?
4. Bản vẽ AutoCAD cũ sẽ giữ dạng tham khảo hay phải vẽ lại? Tôi đề xuất chỉ vẽ lại phần còn tái sử dụng, vì DWG nhập vào chỉ là hình vẽ, không phải dữ liệu thiết bị.

## Nguồn tham khảo

Thời lượng từng buổi, thang điểm, số lượng Part và quy mô dự án là đề xuất chuyên môn, không trích từ nguồn nào. Các dữ kiện về EPLAN lấy từ:

- [Danh mục khóa học EPLAN Training Academy](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf)
- [Chương trình Eplan Certified Engineer](https://www.eplan.com/de-en/services/training/eplan-certified-engineer/)
- [Khóa Electric P8 Basic Training](https://www.eplan.com/us-en/sf/trainings/p8p-bas)
- [Mô tả tính năng EPLAN Electric P8 2022](https://www.eplan.com/content/dam/eplan/corporate/performance-descriptions/2022/en/performance-description-eplan-electric-p8.pdf)
- [Trợ giúp EPLAN 2022: tham chiếu chéo thiết bị](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/xessettingsgui_h_symbolquerverweiseerzeugen.htm)
- [Thông báo ngừng Data Portal cho bản 2022](https://www.eplan.co.uk/services/downloads/)
- [Yêu cầu hệ điều hành](https://eplan.help/en-us/Infoportal/Content/SwReqs/Content/htm/SwReqs_k_os.htm)
- Kênh YouTube: [How To Eplan](https://www.youtube.com/user/EPLAN/videos), [EPLAN in a Nutshell](https://www.youtube.com/@eplaninanutshell/playlists), [EPLAN Essentials w/ Uncle Kruno](https://www.youtube.com/@UncleKruno)
