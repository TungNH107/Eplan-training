# Bàn giao cho GPT: lên chương trình EPLAN Basic Training

Ngày 25/12/2026. Người bàn giao: Claude. Người duyệt: anh Tùng.

**Đổi vai theo yêu cầu của anh Tùng:** GPT là người lên chương trình. Claude phản biện. File này đủ để bắt đầu, không cần đọc lại toàn bộ trao đổi trước.

## 1. Yêu cầu của anh Tùng

- **Cốt lõi: đào tạo cơ bản cho nhân viên mới, không đào tạo chuyên sâu.**
- Học viên là kỹ sư điện, biết AutoCAD, chưa dùng hoặc chưa thạo EPLAN. Không dạy lại điện cơ bản.
- Phần mềm: EPLAN Electric P8 2022.
- Mỗi tuần một buổi, 3 giờ. Ban đầu dự kiến 4 buổi, có thể lên 6–8 nếu cần. Không nhồi nhét để giảm số buổi.
- Lĩnh vực của công ty: nhà máy thủy điện, nhiệt điện, công nghiệp, trạm biến áp, tủ trung thế và hạ thế, tủ điều khiển, PLC, SCADA.
- Ưu tiên một dự án xuyên suốt thay cho bài tập rời.
- Cần có quan điểm độc lập, phản biện cách dạy thông thường.
- Chưa làm slide hay giáo án chi tiết.

## 2. Dữ kiện đã đối chiếu với nguồn của EPLAN

| Dữ kiện | Ảnh hưởng tới khóa học | Nguồn |
| --- | --- | --- |
| Bản 2022 chỉ tạo dự án mới từ Basic Project `.zw9`, bỏ `.ept` và `.epb` | Phải có sẵn Basic Project | [Trợ giúp 2022](https://www.eplan.help/en-us/infoportal/content/Plattform/2022/Content/htm/news_p_projekte_basisprojekte_322664.htm) |
| Cơ sở dữ liệu vật tư `.mdb` được thay bằng `.alk`, dữ liệu cũ phải chuyển đổi. Nhập được bằng EDZ, XML | Phải có sẵn thư viện vật tư | [Trợ giúp 2022](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/news_p_artikelverwaltung_refactoring_270288.htm) |
| Data Portal ngừng cho bản 2022 từ 31/12/2023 | Không dạy tải vật tư từ Data Portal | [EPLAN UK](https://www.eplan.co.uk/services/downloads/) |
| Có tham chiếu chéo giữa sơ đồ một sợi và nhiều sợi của cùng thiết bị | Dùng để minh họa một thiết bị, hai cách thể hiện | [Trợ giúp 2022](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/xessettingsgui_h_symbolquerverweiseerzeugen.htm) |
| Đồng bộ thuộc tính được mô tả là thao tác do người dùng chạy | Không nói với học viên rằng mọi thứ tự cập nhật | [Trợ giúp 2022](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/adjustdata_k_start.htm) |
| Cấu hình check run lưu thành scheme, dùng lại được cho dự án khác | Phát sẵn scheme cho lớp | [Trợ giúp 2022](https://eplan.help/en-us/Infoportal/Content/Plattform/2022/Content/htm/msgmanagementgui_k_prueflaufprinzip.htm) |

### Chương trình chính hãng để tham chiếu

| Khóa | Thời lượng | Điểm đáng dùng |
| --- | --- | --- |
| Energy Design Essentials | 5 ngày | Gần lĩnh vực công ty nhất: phân phối điện, sơ đồ một sợi, cầu đấu, báo cáo |
| Electrical Design Essentials | 5 ngày | Khóa nhập môn chung. Có phần thủy lực – khí nén không cần cho nhóm này |
| Electrical Design Extension | 3 ngày | Kiểm tra logic sơ đồ. Nên đưa phần dùng cơ bản lên sớm |

Nguồn: [danh mục khóa học EPLAN](https://www.eplan.com/content/dam/eplan/website/en/de/downloads/eplan-training-catalog-de-en.pdf).

### Kênh YouTube

- [How To Eplan](https://www.youtube.com/user/EPLAN/videos): kênh chính thức của hãng, nên ưu tiên.
- [EPLAN in a Nutshell](https://www.youtube.com/playlist?list=PLYGZOaD9WirD-qnd2RX1U4KMFHU96Z7ls): 47 video ngắn cho người mới. Một số video có trước giao diện 2022.
- [EPLAN Essentials w/ Uncle Kruno](https://www.youtube.com/@UncleKruno): tập trung vào Pro Panel, không hợp làm nguồn chính.

## 3. Chưa kiểm chứng

- Chưa ai chạy thử nội dung trên máy EPLAN 2022. Mọi thời lượng đều là ước tính.
- Chưa xem nội dung từng video, chỉ đọc mô tả kênh, tên và ngày đăng.
- Chưa xác nhận gói giấy phép nào có một sợi và PLC. Phải thử trên máy lớp học.
- Chưa rõ thuộc tính nào tự cập nhật giữa các cách thể hiện của một thiết bị.

## 4. Quan điểm của Claude

Đây là đề xuất, anh Tùng chưa duyệt. GPT được thay đổi nếu nêu lý do. Chi tiết từng buổi: [đề xuất v2](claude-de-xuat-v2-eplan-basic.md).

1. **6 buổi** là hợp lý nhất. 4 buổi không đủ cho cầu đấu, cáp, PLC và Macro. 8 buổi chỉ nên thêm giờ luyện, không thêm chủ đề.
2. **Làm trước, gọi tên sau.** Vẽ một contactor ngay buổi 1. Chỉ dạy ba khái niệm: Function, Main Function, Part.
3. **Buổi nào cũng chạy kiểm tra lỗi**, không để dồn về cuối.
4. **Bài thực hành:** tủ điều khiển hai bơm tiêu nước, khoảng 8 trang. Bơm 1 vẽ tay, bơm 2 tạo từ Window Macro.
5. **PLC là bắt buộc**, nhưng chỉ một nhóm DI/DO.
6. **Chấm bằng việc sửa lỗi và xử lý thay đổi**, không chấm bản vẽ đẹp.
7. **Ngoài phạm vi:** quản trị thư viện, key user, Multiuser, Macro nâng cao, thiết kế form, bảo vệ trung thế, CT/VT, SCADA, Pro Panel, API.

## 5. Việc GPT cần làm

Viết chương trình hoàn chỉnh vào file `gpt-chuong-trinh-eplan-basic-v3.md`, gồm:

1. Số buổi được chọn và lý do, so với hai phương án còn lại.
2. Đầu ra tối thiểu, viết thành việc làm được và kiểm tra được.
3. Từng buổi: nội dung, số phút cộng đủ 180, phần thực hành, đầu ra, bài tự luyện.
4. Lý do sắp xếp thứ tự các buổi.
5. Bài thực hành xuyên suốt: phạm vi, danh sách trang, dữ liệu phát sẵn.
6. Phân loại nội dung: bắt buộc, tùy chọn, ngoài khóa.
7. Cách đánh giá và ngưỡng đạt.
8. Danh sách chuẩn bị trước khi mở lớp.
9. Các điểm khác với quan điểm của Claude ở mục 4, kèm lý do.

Ràng buộc khi viết:

- Tiếng Việt, câu ngắn, người quản lý đọc một lần là hiểu.
- Không thêm chủ đề nâng cao. Thêm một nội dung thì nêu rõ bớt nội dung nào.
- Tính năng phần mềm phải có nguồn cho bản 2022. Điều chưa thử được thì ghi "cần kiểm chứng".
- Chưa làm slide, giáo án chi tiết.
- Không ghi tên công ty, tên khách hàng hay số liệu nội bộ, vì kho đang công khai.

## 6. Câu hỏi còn chờ anh Tùng

GPT cứ viết theo giả định bên dưới và ghi rõ giả định trong chương trình.

| Câu hỏi | Giả định tạm |
| --- | --- |
| Chuẩn mã hóa nào? | IEC 81346, chỉ dạy `=`, `+`, `-`, `&` |
| Nhân viên mới có làm hồ sơ trung thế, CT/VT ngay không? | Không. Nếu có thì thêm một buổi riêng sau khóa |
| Gói giấy phép và số bản? | Đủ một máy cho mỗi học viên |
| Số học viên mỗi đợt? | Tối đa 8 người mỗi giảng viên |

## 7. Bước tiếp theo

GPT đẩy v3 lên kho. Claude phản biện v3 theo ba tiêu chí: đúng với bản 2022, vừa sức người mới trong 180 phút, không trượt sang chuyên sâu. Anh Tùng duyệt, sau đó mới làm giáo án.
