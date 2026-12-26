# Lịch sử phiên bản — EAO-Nameplate-Studio

## [Version 0.1.22] - 2026-12-26

### `NÉN FILE PDF`: nén được TIFF nhiều trang, báo sự cố dễ thấy hơn
1. **Nén TIFF nhiều trang thành một tệp PDF:** Tệp TIFF nhiều trang từ máy scan hoặc máy fax nay nén được thành một tệp PDF, giữ đúng thứ tự trang. Danh sách ghi rõ số trang trước khi nén. Tệp gốc giữ nguyên. Trước đây phần mềm từ chối loại tệp này.
2. **Khung tổng kết đổi màu khi có sự cố:** Nếu lần nén bị gián đoạn do sự cố, khung tổng kết chuyển sang màu cảnh báo. Trước đây khung vẫn màu xanh như khi nén thành công.
3. **Đếm đúng tệp vừa nén xong khi có sự cố:** Tệp vừa xong đúng lúc bộ nén gặp sự cố được tính là đã xong. Trước đây tệp này có thể bị ghi nhầm là `Bị gián đoạn`.

## [Version 0.1.21] - 2026-12-26

### `NÉN FILE PDF`: báo rõ hơn khi đọc tệp và khi gặp sự cố
1. **Biết phần mềm đang đọc tệp:** Khi thả nhiều tệp hoặc tệp nặng, màn hình hiện `Đang đọc danh sách tệp...` cho đến khi đọc xong. Trước đây màn hình đứng yên, dễ tưởng phần mềm không nhận tệp.
2. **Báo đúng khi nén bị gián đoạn do sự cố:** Phần mềm nói rõ là sự cố, đếm đúng số tệp đã nén xong và ghi `Bị gián đoạn` ở tệp đang dở. Trước đây phần mềm báo 0 tệp và ghi `Đã dừng` như thể bạn tự bấm dừng. Các tệp đã xong vẫn dùng được.
3. **Dọn tệp tạm khi đóng phần mềm:** Đóng phần mềm lúc đang lưu tệp nén không còn để lại tệp tạm chiếm ổ đĩa. Nếu máy tắt đột ngột, tệp tạm được dọn sau khi mở lại phần mềm.

## [Version 0.1.20] - 2026-12-26

### Tự khôi phục dữ liệu khi tệp lưu bị hỏng
1. **Không mất thiết kế vì tệp lưu bị hỏng:** Mỗi lần lưu, phần mềm giữ thêm bản lưu ngay trước đó của cài đặt, mẫu và thiết kế. Nếu tệp bị hỏng (ví dụ do mất điện), phần mềm tự lấy lại bản đó và hiện thông báo. Trước đây phần mềm về mặc định mà không báo.
2. **Ảnh đã tải lên được giữ lại:** Khi không còn bản lưu nào dùng được, phần mềm mở thiết kế mặc định, báo rõ, giữ tệp hỏng và không xóa logo, ảnh nền của bạn.
3. **Cảnh báo khi nạp danh sách đại biểu:** Phần mềm báo nếu có dòng thiếu họ tên, bị lỗi phông chữ hoặc trùng cả họ tên và đơn vị. Danh sách vẫn được nạp đủ.
4. **`NÉN FILE PDF` không còn kẹt mãi:** Nếu bộ nén ngừng phản hồi, phần mềm tự dừng, báo lỗi và cho nén tiếp. Có thể phải chờ hơn 10 phút, vì tệp rất lớn cũng cần thời gian lưu.
5. **Nút mới `Xuất gói chẩn đoán lỗi` trong Cài đặt:** Khi gặp lỗi, bấm nút để tạo một tệp gửi người hỗ trợ. Tệp nằm trên máy bạn, không tự gửi đi, và đã ẩn tên người dùng Windows.
6. **Lưu ý:** Bản lưu dự phòng chỉ có sau khi bạn đã lưu trên bản 0.1.20, và trở về đúng lần lưu ngay trước đó.

## [Version 0.1.19] - 2026-12-21

### In ấn Khổ lớn: khung xem trước luôn hiện rõ trên laptop
1. **Hết lỗi mất khung xem trước trên màn hình nhỏ:** Trên laptop 1280×720, 1366×768 hoặc Full HD phóng to 125–150%, bản thiết kế có thể bị che hết hoặc chỉ còn rất nhỏ. Nay khung xem trước luôn là phần lớn nhất; nếu cửa sổ quá thấp thì cuộn dọc.
2. **Tab mới `Khổ in & An toàn` ở cột trái:** Gồm kích thước rộng × cao, bố cục đứng, vùng an toàn và 4 ô lề `Trên`, `Dưới`, `Trái`, `Phải`. Các chức năng giữ nguyên, chỉ đổi chỗ.
3. **Thanh công cụ gọn hơn:** Chọn khổ in, kiểu xem trước, mẫu và mở nhanh vùng an toàn trên một hàng. Nút vùng an toàn đổi màu khi có nội dung nằm ngoài lề.
4. **Hiện đủ tên 3 giao diện trên màn hình nhỏ:** `Xanh Công Nghệ EAO`, `Trầm Ấm Hội Trường`, `Sáng Tổ Ong`.
5. **Cửa sổ vừa màn hình:** Khi mở, phần mềm không còn lớn hơn màn hình laptop.

## [Version 0.1.18] - 2026-12-20

### Nén nhanh hơn nhiều, nén được ảnh, cập nhật có hỏi trước
1. **Nén PDF scan nhanh hơn nhiều:** Tệp scan 55 trang ở chế độ `Siêu nét MRC`, mục tiêu 10 MB, trước mất khoảng 6 phút rưỡi, nay khoảng 23 giây trên cùng máy. Dung lượng và độ nét giữ nguyên.
2. **Nén được tệp hình ảnh:** Kéo thả ảnh JPG, PNG, WebP, BMP, TIFF vào cùng chỗ với PDF, dùng chung các mức nén và dung lượng mục tiêu. Ảnh gốc giữ nguyên. Chưa hỗ trợ ảnh HEIC, ảnh động và TIFF nhiều trang.
3. **Tiến độ hiển thị đúng:** Thanh phần trăm chạy theo việc thật, kèm số lần thử; trước đây luôn đứng ở 0% khi nén một tệp. Bấm `Dừng lại` là dừng nhanh, không chờ ảnh đang xử lý dở.
4. **Cập nhật không tự khởi động lại nữa:** Phần mềm vẫn tự tìm và tải bản mới ngầm mỗi khi mở. Tải xong, phần mềm hỏi và chỉ khởi động lại khi bạn bấm `Khởi động lại ngay`. Nếu chọn `Để sau`, bản mới được cài khi bạn đóng phần mềm.
5. **Đóng phần mềm là thoát hẳn:** Trước đây, khi cài bản mới lúc đóng, phần mềm có thể còn chạy ẩn và cản lần mở sau.
6. **Lưu ý:** Việc hỏi trước có hiệu lực từ bản 0.1.18. Lần cập nhật lên 0.1.18 vẫn theo cách cũ của bản đang dùng: nếu còn ở màn hình chính, phần mềm tự khởi động lại một lần.

## [Version 0.1.17] - 2026-12-20

### Cài vào là dùng được, không cần Microsoft Office
1. **Nạp tệp Word đời cũ `.doc`:** Máy chưa cài Microsoft Word vẫn nạp được danh sách đại biểu, gồm cả ô gộp và dòng tô vàng. Trước đây máy không có Word sẽ báo lỗi.
2. **Nạp tệp Excel đời cũ `.xls`:** Máy chưa cài Microsoft Excel vẫn nhận đúng ô gộp và dòng tô vàng.
3. **Báo lỗi rõ hơn:** Tệp `.doc` có mật khẩu hoặc bị hỏng sẽ hiện đúng nguyên nhân.

## [Version 0.1.16] - 2026-12-20

### In ấn Khổ lớn: chỉnh lề an toàn riêng từng cạnh
1. **4 ô lề luôn hiện:** `Trên`, `Dưới`, `Trái`, `Phải` nằm ngay trên thanh công cụ, không còn ẩn sau nút `Tùy chỉnh lề`. Gõ số vào ô nào thì cạnh đó đổi ngay, các cạnh còn lại giữ nguyên.
2. **Tiện chỉnh hơn:** Có `Khóa đều 4 cạnh`, đổi đơn vị `cm`/`mm` tự quy đổi; bấm `Chuẩn an toàn` để về lề mặc định. Tổng hai lề đối diện tối đa 40% khổ in, rê chuột vào ô để xem mức tối đa.
3. **Không còn chồng chữ khi tăng lề:** Nếu đã tự kéo vị trí các khối, tăng lề sẽ dịch cả cụm logo và chữ cùng nhau, thay vì đẩy logo đè lên tiêu đề. Giảm lề lại thì các khối về chỗ cũ.
4. **Khung an toàn rõ hơn:** Khung nét đứt tự hiện khi chỉnh lề và luôn đủ 4 cạnh trên bản xem trước, kể cả ở `BACKDROP FULL HD TV`. Khung không nằm trong tệp xuất.

## [Version 0.1.15] - 2026-12-20

### Sửa lỗi mở bản Portable hai lần cùng lúc
1. **Mở Portable lần thứ hai không còn làm hỏng cửa sổ đang chạy:** Trước đây, lần mở thứ hai xóa phần lớn tệp tạm mà cửa sổ đầu đang dùng (phông chữ, hình nền, thành phần vẽ), nên các chức năng có thể lỗi dù cửa sổ vẫn hiện. Nay mỗi lần mở dùng một thư mục tạm riêng; nếu phần mềm đang chạy, cửa sổ đó được đưa lên trước.
2. **Tự dọn tệp tạm còn sót:** Nếu tắt máy khi phần mềm đang mở, thư mục tạm còn lại được tự xóa ở lần mở sau, khi đã cũ hơn 1 ngày.
3. Bản cài đặt không bị lỗi này.

## [Version 0.1.14] - 2026-12-20

### Tự cập nhật âm thầm mỗi khi mở phần mềm
1. **Tự kiểm tra, tải và cài bản mới:** Mỗi lần mở, phần mềm tự tìm bản mới và tải ngầm, không cần bấm nút nào. Không có mạng thì bỏ qua và dùng bình thường.
2. **Không làm gián đoạn công việc:** Nếu còn ở màn hình chính, phần mềm hiện thông báo ngắn, tự cài rồi mở lại bản mới. Nếu đã vào một phân hệ, phần mềm không tự đóng mà chờ cài sau khi người dùng đóng phần mềm.
3. **An toàn khi cài không thành công:** Mỗi phiên bản chỉ được tự cài tối đa 2 lần; sau đó phần mềm hiện nút để cập nhật thủ công như trước.
4. **Lưu ý:** Tính năng có hiệu lực từ bản 0.1.14, nên bản cũ cần bấm cập nhật thêm một lần. Máy cài cho mọi người dùng (trong `Program Files`) có thể hiện hộp xin quyền của Windows khi cài.

## [Version 0.1.13] - 2026-12-20

### Sửa lỗi tự cập nhật bản Portable & hoàn thiện EAO-Studio
1. **Bản Portable tự cập nhật được:** Trước đây, sau khi tải xong bản mới, ứng dụng đóng lại nhưng không thay tệp và không mở lên. Nay ứng dụng tự thay tệp, mở lại bản mới và dọn gói đã tải; nếu không thay được thì mở lại bản đang dùng. **Người dùng Portable 0.1.12 trở về trước cần tải tay bản này một lần** (tệp `EAO-Studio-Portable-0.1.13-x64.exe`), các lần sau sẽ tự cập nhật. Bản cài đặt không bị lỗi này.
2. **Chuyển dữ liệu từ bản cũ chắc chắn hơn:** Nếu một tệp đang bị chương trình khác khóa hoặc máy tắt giữa chừng, các tệp còn lại vẫn được chuyển và phần thiếu được chuyển tiếp ở lần mở sau, không ghi đè nội dung mới.
3. **Màn hình chính dễ đọc hơn:** Dòng mô tả trên 4 thẻ phân hệ sáng rõ ở theme `Xanh Công Nghệ EAO` và `Trầm Ấm Hội Trường`.
4. **Nút `Quay lại` thống nhất ở cả 4 phân hệ**, gồm cả `NÉN FILE PDF`.

## [Version 0.1.12] - 2026-12-20

### Đổi tên thành EAO-Studio, thêm Nén File PDF, Vùng an toàn linh hoạt & Giao diện đồng bộ 3 theme
1. **Đổi tên ứng dụng thành `EAO-Studio`:** Bản cài đặt, lối tắt và tiêu đề cửa sổ dùng tên mới. Lần mở đầu tiên, ứng dụng tự sao chép mẫu, dự án và thiết lập từ bản `EAO-Nameplate-Studio` cũ; dữ liệu cũ được giữ nguyên tại chỗ. Nếu đã ghim biểu tượng cũ trên thanh tác vụ, có thể cần ghim lại.
2. **Phân hệ mới `NÉN FILE PDF`:** Nén một hoặc nhiều tệp PDF với 3 mức (`Nén nhẹ`, `Nén vừa`, `Nén mạnh`), chế độ chống mờ nội dung, ảnh trắng đen và đặt dung lượng mục tiêu. Toàn bộ xử lý trên máy, không cần mạng; tệp gốc không bị ghi đè.
3. **In ấn Khổ lớn — Vùng an toàn linh hoạt:** Chọn `Chuẩn an toàn`, `Tùy chỉnh lề (cm/mm)` hoặc `Sát mép (0 cm · Tràn lề)`; có thể tắt giới hạn để kéo chữ, logo ra sát mép và có cảnh báo khi nội dung nằm ngoài vùng an toàn. Đường gióng chỉ hiện trên màn hình, không nằm trong tệp xuất.
4. **Theme `Sáng Tổ Ong` & đồng bộ 3 theme:** Chọn `Xanh Công Nghệ EAO`, `Trầm Ấm Hội Trường` hoặc `Sáng Tổ Ong` ở bất kỳ màn hình nào, toàn bộ ứng dụng đổi theo.
5. **Thanh công cụ gọn hơn:** Bỏ các tiêu đề và nhãn trùng lặp ở 4 không gian làm việc. `Cài đặt` và `Kiểm tra cập nhật` chuyển lên menu `File` (`Settings`, `Check for Updates`), mở được từ mọi màn hình; `Quay lại` đưa về đúng màn hình đang làm việc.
6. **Dòng tên tác giả ở chân mọi màn hình:** Hiển thị rõ trên cả 3 theme, không nằm trong tệp xuất.

## [Version 0.1.11] - 2026-12-19

### Khung viền trắng chuẩn HCMUT linh hoạt, Chống viền kép, Đồng bộ 1:1 Canvas–PDF & Nhập liệu số không giật (`DraftNumberInput`)
1. **Khôi phục & nâng cấp Khung viền trắng chuẩn HCMUT linh hoạt trong chế độ Tạo Bảng Tên (Tab `Nền & Viền`):** Đưa thẻ **Khung viền quanh bảng tên** lên đầu Tab `Nền & Viền` với nút bật/tắt nhanh, nút áp chuẩn 1 chạm **`Chuẩn HCMUT`** (`#FFFFFF`, dày `4 pt`, cách mép `14 pt`), bảng chọn màu + 4 màu nhanh (Trắng HCMUT, Vàng kim, Xanh HCMUT, Bạc), thanh kéo & ô số chỉnh độ dày viền (`0.5..40 pt`), và tùy chỉnh khoảng cách mép viền theo chế độ **Khóa đều 4 cạnh**, **tách riêng Ngang / Dọc (pt)** hoặc **Tự động theo lề**.
2. **Tự động bật viền thông minh & chống viền kép:** Tự động bật viền chuẩn trên các nền không có viền sẵn (17 nền dùng chung, ảnh/PDF tải lên, nền màu đơn sắc — viền trắng `#FFFFFF` trên nền tối và xanh navy tương phản trên nền sáng), đồng thời mặc định tắt trên các nền đã in sẵn khung viền (9 nền chuẩn có sẵn và `Trắng Ngà — Viền Chỉ Navy`) để tránh viền kép nhưng vẫn cho phép người dùng tự bật/tắt tùy ý kèm ghi chú nhắc nhẹ.
3. **Đồng bộ 1:1 giữa Canvas xem trước & PDF Vector xuất in (`Actual Size 100%`):** Dùng chung bộ tính hình học `resolveInnerFrameRectPt` cho cả Canvas xem trước và đường vẽ vector `pdf-lib` (lớp trên nền, dưới chữ) trên khổ chuẩn `237 × 117 mm` (`671.811 × 331.654 pt`, `PrintScaling = None`), tương thích ngược hoàn toàn với tệp cấu hình cũ.
4. **Cải tiến nhập liệu số không giật (`DraftNumberInput`):** Loại bỏ hiện tượng kẹp số sớm khi gõ từng chữ số (ví dụ `10`, `12`, `20`, `24`, `28`, `0.5`, `85%`) trên toàn bộ 10 ô nhập số trong không gian Tạo Bảng Tên, vẫn giữ trọn vẹn phím tắt `Ctrl+Enter` xuất PDF và giao diện Sáng/Tối.

## [Version 0.1.10] - 2026-12-19

### Tinh gọn Studio Tạo Bảng Tên 4 Tab, Chuẩn hóa Đơn vị 3 Cơ chế, Thư viện 18 Nền dùng chung & Khóa In 100%
1. **Tinh gọn không gian Tạo Bảng Tên thành 4 tab (`Danh sách`, `Nội dung`, `Nền`, `Lề & Xuất`) & Đồng bộ thanh công cụ:** Đồng bộ thanh tiêu đề ghim cố định & thanh xuất đáy (`Ctrl+O` nhập danh sách, `Ctrl+Enter` xuất PDF kể cả trong ô nhập liệu kèm bảo vệ hộp thoại chênh lệch cỡ chữ, `Enter` giữ nguyên xuống dòng trong ô nhập liệu), bỏ logo trên bảng tên.
2. **Chuẩn hóa tên đơn vị 3 cơ chế (`HCMUT`, `... (TAIWAN TECH)`, `(JUDI TECH LTD.)` -> `JUDI TECH LTD.`) cho cả Word và Excel:** Hỗ trợ ưu tiên cao nhất cột **`Chuẩn hóa tên đơn vị bằng tay`** và tùy chọn **`Dùng tên cơ quan đầy đủ (khi có)`**.
3. **Ngắt dòng nghiêm ngặt chỉ theo `Enter` (`\n`), Đồng bộ cỡ chữ & Kéo thả 3 khối trên Canvas:** Nút **`Chuẩn hóa`** đồng bộ cỡ chữ toàn danh sách (mặc định bật, sàn tối thiểu `24 pt`, vùng an toàn `20 pt`, tự động nâng cấp cấu hình cũ `28->24 pt` / `32->20 pt`), kéo thả hít nam châm 3 khối trực tiếp trên Canvas (`Đặt lại vị trí`).
4. **Bổ sung 6 mẫu nền Tông Sáng mới & 5 họa tiết bảo toàn vùng sạch chữ vào thư viện 18 nền dùng chung giữa 3 studio:** Đảm bảo độ tương phản WCAG ≥ 4.5:1 và tự động đảo màu chữ theo nền Sáng/Tối; xuất PDF khóa **`PrintScaling = None`** + `PickTrayByPDFSize = true` (`237 × 117 mm` / `671.811 × 331.654 pt`, `Actual Size 100%`).

## [Version 0.1.9] - 2026-12-16

### Vùng An Toàn Cố Định, Cỡ Chữ Độc Lập, Kéo thả 5 Khối & 8 Biến thể Logo HCMUT
1. **Vùng An Toàn Cố Định (`Safe Zone`) & Đồng bộ 2 Studio (`BACKDROP FULL HD TV` và `IN ẤN KHỔ LỚN`):** Loại bỏ khung vàng lồng trong không cần thiết, chuẩn hóa một khung `safeBounds` duy nhất làm ranh giới bắt buộc cho cả cụm Logo, dải Huy hiệu góc phải dưới và 3 khối chữ (`Tiêu đề`, `Nội dung chính`, `Chân trang`) bảo đảm không tràn ra ngoài vùng an toàn trên mọi kích thước.
2. **Tùy chỉnh Cỡ Chữ Độc Lập Từng Khối, Khắc phục Lỗi chữ nhỏ trên Standee dọc & Tự động xuống dòng thông minh:** Hỗ trợ chỉnh cỡ chữ riêng cho từng khối (`Tiêu đề`, `Nội dung chính`, `Chân trang`) bằng thanh kéo `12..240px`, ô nhập số `12..360px` không giật khi gõ và nút `Tự động`; khắc phục triệt để lỗi ép nhỏ chữ trên Standee dọc (`0.8m×1.8m`) và bổ sung nút bật/tắt `Tự động xuống dòng thông minh theo bề ngang`.
3. **Kéo thả Tự do 5 Khối Trực tiếp trên Canvas (`Cụm Logo`, `Dải Huy hiệu`, `Tiêu đề`, `Nội dung chính`, `Chân trang`):** Cho phép kéo thả trực tiếp trên Canvas xem trước với đường dẫn hướng hít nam châm theo tâm, mép an toàn và chia đều khoảng cách dọc (`equal_gap_y`), đồng bộ vị trí 1:1 khi lưu/mở cấu hình, xuất `PNG`/`JPG`/`PDF Vector 1:1`/Phối cảnh Sân khấu, kèm nút `Đặt lại vị trí mặc định`.
4. **Thư viện 8 Biến thể Logo ĐHBK TP.HCM (`HCMUT`) nguyên bản đóng gói 100% offline:** Tích hợp trọn bộ 8 biến thể logo HCMUT (mặc định Biểu tượng BK `hcmut-emblem.png`), tự động giữ nguyên biến thể đang chọn khi chuyển đổi giữa các nền Sáng/Tối kèm cảnh báo tương phản nhẹ nhàng không chặn thao tác, và xuất ảnh/PDF độ phân giải cao đến `3072 px`.

## [Version 0.1.8] - 2026-12-16

### Cập nhật thông tin tác giả trên màn hình chính (Launcher)
- **Cập nhật thông tin tác giả ở chân màn hình chính (Launcher):** Thay đổi dòng thông tin ở cuối màn hình chọn không gian làm việc thành **`Vu Duc The - IAG Partnership Coordinator - EAO - HCMUT`**, hiển thị cân đối rõ nét trên cả hai giao diện nền *Xanh Công Nghệ EAO* và *Trầm Ấm Hội Trường*, đồng thời giữ nguyên toàn vẹn hộp thoại Giới thiệu (`Window -> About`) và các studio thiết kế.

## [Version 0.1.7] - 2026-12-16

### Studio In ấn Khổ lớn (`Backdrop · Banner · Standee`), Bộ nền Tông Sáng & Logo mặc định (HCMUT)
1. **Màn hình chính 3 khu vực độc lập (`BACKDROP FULL HD TV` — `IN ẤN KHỔ LỚN` — `TẠO BẢNG TÊN`) & Cô lập dữ liệu:** Thêm biểu tượng 3D `hub-print-3d.png` và tách riêng hoàn toàn trạng thái, preset, tài sản lưu trữ của không gian **In ấn Khổ lớn** (`print-studio-state.json`, `print-studio-presets.json`, `print-studio-assets/`), bảo đảm Studio **Backdrop Full HD TV** (`1920×1080` PNG/JPG) và **Tạo Bảng tên** giữ nguyên ổn định không hồi quy.
2. **Studio In ấn Khổ lớn (`Backdrop · Banner · Standee`) — PDF Vector, JPEG Siêu nét & Phối cảnh Sân khấu:** Hỗ trợ nhập kích thước tùy chỉnh theo `m`/`cm` + 4 mẫu nhanh (`6m×2.45m` bố cục cụm sân khấu nửa trên, `4m×2.5m`, `3m×1m`, `0.8m×1.8m` Standee dọc); xuất **PDF Vector 1:1** (tự động `/UserUnit` cho khổ lớn > `5.08m`, hỗ trợ tùy chọn tỷ lệ **1:10** cho CorelDRAW/máy in RIP), **JPEG khổ lớn sắc nét** (tối đa `12.000 px` / `48 MP`), và chế độ **Phối cảnh Sân khấu** (`Có người & bàn ký kết` / `Sân khấu trống & thước tỉ lệ` dùng font `Google Sans Flex`) kèm xuất ảnh `_SanKhau.jpg` (`2560×1440 px`).
3. **Sửa lỗi xuống dòng tự động theo khoảng trắng & Nâng cấp Tiêu đề/Chân trang đa dòng:** Cơ chế `Explicit-Newline-Only + Auto-Shrink` chỉ xuống dòng khi người dùng bấm `Enter` và tự co chữ vừa ngang trên cả 2 studio Backdrop, giữ thứ bậc cỡ chữ chuẩn xác cùng ô nhập đa dòng cho cả Tiêu đề lẫn Chân trang.
4. **Bộ nền Tông Sáng, Họa tiết Tổ ong mờ (`honeycomb_grid`) & Logo mặc định (HCMUT) tích hợp sẵn offline:** Bổ sung 7 mẫu nền Tông Sáng & Tổ ong mờ với cơ chế tự động điều chỉnh màu chữ + vạch chia `|` tương phản cao; đóng gói offline **`Logo mặc định (HCMUT)`** cố định ở vị trí trái nhất (`#1`) và nâng cấp độ phân giải logo xuất PDF lên đến `3072 px`.

## [Version 0.1.6] - 2026-12-16

### Tích hợp sẵn 17 Huy hiệu SDG & Lưới chọn nhanh 1 chạm (`BackdropStudioPage`)
- **Tách riêng và tích hợp sẵn thư viện 17 Huy hiệu SDG (đóng gói offline 100%):** Đóng gói trọn bộ 17 huy hiệu Mục tiêu Phát triển Bền vững (`sdg-01..sdg-17`, chuẩn vuông `128×128 px` sạch viền trắng, kiểm định toàn vẹn qua `tools/check_fonts.mjs`) trực tiếp vào tab **Huy hiệu** của Studio Tạo Backdrop TV (`BackdropStudioPage`).
- **Lưới chọn nhanh `6×3` bấm 1 lần & tương thích quy trình tùy chỉnh:** Hỗ trợ bấm 1 lần để thêm hoặc bỏ huy hiệu (tự động bật dải huy hiệu góc phải dưới, hiển thị thứ tự `#1..#6`, giới hạn an toàn tối đa 6 huy hiệu chống chồng lấn chân trang), đồng thời giữ nguyên nút tải huy hiệu tùy chỉnh từ máy, sắp xếp thứ tự `<`/`>`, tương thích cấu hình/preset cũ, xuất ảnh `1920×1080` PNG/JPG sắc nét không lỗi tainted canvas và đồng bộ hoàn toàn giao diện Sáng/Tối.

## [Version 0.1.5] - 2026-12-16

### Khắc phục Chế độ Tối (Dark Mode) & Đồng bộ Giao diện Toàn Ứng dụng
- **Khắc phục triệt để lỗi hiển thị Chế độ Tối trên Studio Tạo Backdrop TV (`BackdropStudioPage`):** Chuẩn hóa 100% biến CSS ngữ nghĩa từ `tokens.css` thay thế các biến chưa định nghĩa và màu sáng cứng trên thanh tiêu đề, thanh bộ mẫu, 4 tab điều khiển, khung nhập liệu, hộp chọn `<select>`/`<option>`, thanh cuộn, pill trạng thái, cảnh báo và thanh xuất ảnh (`BackdropExportBar`).
- **Đồng bộ tương phản Chế độ Tối trên toàn ứng dụng (`studio.css`, `primitives.css`):** Cân chỉnh độ tương phản `.es-art-badge` trong `studio.css`, đồng bộ `<option>`/`::placeholder` trong `primitives.css`, hoàn thiện đồng bộ nút chuyển chủ đề Sáng/Tối xuyên suốt các màn hình (`LauncherScreen`, `BackdropStudioPage`, `NameplateStudioPage`, `TemplateDesignerPage`, `SettingsPage`, `AboutModal`, `UpdateModal`), kèm kiểm soát CSS Invariants & kiểm thử UI tự động tránh tái diễn.

## [Version 0.1.4] - 2026-12-16

### Màn hình Khởi động Dual-Hub 3D & Cô lập 3 Không gian làm việc
- **Dual-Hub 3D Launcher (`TẠO BACKDROP` & `TẠO BẢNG TÊN`):** Thiết kế mới màn hình khởi động tối giản với 2 thẻ công cụ 3D đẳng cự hiệu ứng kính mờ (Glassmorphism) và ánh sáng tương tác khi di chuột, cho phép chọn nhanh giữa studio thiết kế Backdrop TV và studio tạo Bảng tên sự kiện.
- **Bảng màu kép (Dual Palette):** Hỗ trợ chuyển đổi mượt mà giữa nền Xanh Công nghệ (`Tech Blue`) và Khán phòng Ấm áp (`Warm Auditorium`) với tài sản nền 1920×1080 offline tích hợp sẵn.
- **Cô lập nghiêm ngặt 3 màn hình & Nút `← Quay lại` bảo toàn trạng thái:** Tách biệt hoàn toàn DOM, CSS (`.launcher-*`, `.backdrop-*`) và phím tắt theo từng màn hình (`home` / `backdrop` / `nameplate`); nút `← Quay lại` cho phép chuyển đổi qua lại mà vẫn giữ nguyên toàn bộ dữ liệu Backdrop và danh sách đại biểu Bảng tên đang biên tập.

### Studio Thiết kế Backdrop TV Full HD 1920×1080px (`BackdropStudioPage`)
- **Canvas Full HD `1920×1080px` (tỷ lệ 16:9) & Nền linh hoạt:** Dùng chung một lõi dựng hình `renderBackdropToCanvas` giữa khung Xem trước trực tiếp và tệp xuất bản, hỗ trợ cả phông nền dựng sẵn (procedural) lẫn ảnh nền tùy chỉnh độ phân giải cao.
- **Xử lý Logo thông minh & Chia tỷ lệ Iso-Perceptual-Area:** Tích hợp bộ tách nền logo an toàn vùng bên trong (bảo toàn chi tiết lõi trắng của logo như logo HCMUT), tự động cân bằng diện tích cảm nhận khi xếp nhiều logo kèm vạch phân cách `|` và huy hiệu góc dưới phải (`Corner Badges`).
- **Typography 3 tầng tự co giãn hai chiều & 12 font Việt hóa offline:** Bổ sung `Plus Jakarta Sans` và `Lexend` (nâng tổng số lên 12 font tiếng Việt offline chuẩn Unicode NFC đã qua kiểm định `check_fonts.mjs`), tự động co giãn cỡ chữ hai chiều cho tiêu đề chính/phụ/chân trang không tràn khung, đi kèm 3 bộ preset phong cách dựng sẵn (lưu/nạp bền vững) và xuất ảnh `PNG` / `JPG` Full HD `1920×1080px` tức thì.

## [Version 0.1.3] - 2026-12-15

### Tự động cân bằng 4 lề đối xứng & Căn giữa chính xác theo biên mực thực
- **Cân bằng 4 lề đối xứng mặc định (`32 pt`):** Nâng cấp lõi dàn trang với `resolveBalancedSafeBox` giúp tự động cân bằng khoảng cách 4 lề trên tờ in (`32 pt` mặc định) và tự động di trú (migrate) cấu hình lề cũ `{24, 38}` sang lề đối xứng mà không làm mất thiết lập người dùng.
- **Căn giữa theo biên mực thực từng glyph (`measureLineVerticalInk`):** Tính toán tâm khối chữ theo hộp biên mực thực tế của từng glyph (hỗ trợ đầy đủ 10 font tiếng Việt cả định dạng TTF lẫn CFF OTF và cộng đúng nửa độ dày nét viền), đảm bảo đồng bộ chính xác 100% giữa khung Xem trước trực tiếp (Canvas) và tệp PDF xuất in.
- **Ghép cặp lề tự động trong Trình thiết kế mẫu nền:** Tự động đồng bộ cặp lề `Trên ↔ Dưới` và `Trái ↔ Phải` khi tinh chỉnh lề trong `TemplateDesignerPage`, giữ khung nội dung luôn cân đối tuyệt đối.

### Menu `Window → About` & Hộp thoại Giới thiệu (`AboutModal`) in-app
- **Tối giản menu `Window` (`&Window` / `Alt+W`) còn 5 mục gọn gàng:** Tổ chức lại menu ứng dụng gốc với mục `About` mở trực tiếp hộp thoại `AboutModal` ngay trong ứng dụng.
- **Hộp thoại `AboutModal` chuyên nghiệp (Sáng & Tối):** Hiển thị biểu tượng ứng dụng điều hành, badge phiên bản hiện tại, thẻ thông tin tác giả viền vàng đồng `TÁC GIẢ & ĐIỀU PHỐI VIÊN`, tự động thích ứng Giao diện Sáng & Tối và đồng bộ chuẩn thông tin `LegalCopyright` trên gói cài đặt Windows.

## [Version 0.1.2] - 2026-12-15

### Ghi nhận Tác giả / Nhà phát hành & Menu `Window`
- **Thông tin Tác giả & Nhà phát hành chuẩn hóa:** Cập nhật metadata `author` / `CompanyName` / `Publisher` (`Vu Duc The - IAG Partnership Coordinator - EAO-HCMUT`) đồng bộ trên manifest gói cài đặt, PE `FileVersionInfo`, trình cài đặt NSIS, trang `Cài đặt` (`Tác giả`) và chú giải `SpatialDock`.
- **Menu ứng dụng gốc `Window` (`&Window` / `Alt+W`):** Bổ sung menu `Window` với phím tắt `Alt+W`, hiển thị đầy đủ 2 dòng thông tin tác giả không bị cắt chữ (`Vu Duc The - Industry–Academia–Government (IAG) Partnership Coordinator` và `External Affairs Office, Ho Chi Minh City University of Technology (HCMUT)`) và mở hộp thoại `Thông tin Tác giả — EAO-Nameplate-Studio` khi nhấp vào một trong hai dòng.

### Biểu tượng ứng dụng mới & Tài liệu Hướng dẫn Sử dụng PDF
- **Biểu tượng ứng dụng điều hành (Executive Nameplate Icon):** Thiết kế lại `icon.png` (`512×512` px) và `icon.ico` 7 khung hình (`16, 24, 32, 48, 64, 128, 256` px) sắc nét cho thanh tiêu đề, thanh tác vụ và bộ cài Windows, kèm kiểm định toàn vẹn trong `tools/check_fonts.mjs`.
- **Tài liệu Hướng dẫn Sử dụng chính thức (Tiếng Việt A4):** Phát hành kèm tài liệu PDF 13 trang (`docs/Huong_Dan_Su_Dung_EAO_Nameplate_Studio.pdf`) minh họa đầy đủ quy trình nhập liệu Word/Excel, biên tập bảng tên, thiết kế mẫu nền 9 phông sạch / 10 font Việt hóa, xuất PDF vector, chế độ Sáng/Tối và cập nhật tự động.

## [Version 0.1.1] - 2026-12-15

### Hoàn thiện ứng dụng Desktop (WP-1 tối ưu, WP-2, WP-3, WP-4)
- **Tối ưu lõi dàn trang (WP-1 Perf):** Tăng tốc bộ giải bố cục font-metric xuống dưới 5 ms/100 bảng tên với kết quả chính xác từng bit.
- **Nhập liệu Word/Excel & bảo mật (WP-2):** Hỗ trợ đọc `.docx`, `.doc` (kiểm tra giới hạn 20 MB trước COM), `.xlsx` (nhận diện ô tô màu vàng chủ đề/pastel), bảo vệ đường dẫn và lưu cấu hình nguyên tử.
- **Giao diện Editorial Ledger v3 & Template Designer (WP-3):** Bảng chỉnh sửa trực tiếp tự co giãn chiều cao ô, xem trước Canvas thời gian thực theo font-metric chuẩn, và trình thiết kế mẫu nền linh hoạt (chế độ Sáng/Tối).
- **Xuất PDF Vector thuần TypeScript & đóng gói Windows x64 (WP-4):** Xuất PDF vector sắc nét không lỗi glyph `.notdef`, lưu dữ liệu chuẩn hóa theo `userData`, đóng gói đồng thời bộ cài NSIS Setup và bản Portable kèm `checksums.txt`.

### Mở rộng bộ font tiếng Việt offline & phông nền sạch không logo
- **10 font tiếng Việt tích hợp offline:** Bổ sung đầy đủ bộ font tiêu chuẩn sự kiện và nhận diện ĐHBK TP.HCM (HCMUT) gồm `Google Sans Flex Bold`, `VL Bebas Neue`, `UTM Impact` và các font hiển thị/serif/sans-serif tiếng Việt đã qua kiểm định `check_fonts.mjs`.
- **9 phông nền dựng sẵn sạch (zero-logo):** Cung cấp 9 mẫu nền độ phân giải cao không dính logo/watermark, bao gồm bộ nhận diện thương hiệu HCMUT và các chủ đề hội nghị hiện đại, sẵn sàng chèn logo hoặc in ấn trực tiếp.

### Cập nhật tự động 1 chạm (Auto-Update) & tăng cường độ ổn định
- **Tự động cập nhật qua GitHub Releases công khai:** Nâng cấp quy trình kiểm tra, tải về và cài đặt cập nhật 1 chạm trực tiếp trong ứng dụng; hỗ trợ cài đặt im lặng (silent NSIS) cho bản cài đặt và cơ chế thử lại an toàn (retry hardening) đối với bản Portable kèm kiểm tra toàn vẹn SHA-256 (`checksums.txt`) và `latest.yml`.

## [Version 0.1.0] - 2026-12-14

### Khởi tạo nền tảng (WP-1)
- Khởi tạo monorepo TypeScript `EAO-Nameplate-Studio` (`@eao-nameplate/shared`, `@eao-nameplate/desktop`), cấu hình Vitest workspace và TypeScript strict mode.
- Tích hợp tài sản mẫu chuẩn (`UTM-Impact.ttf`, nền sạch `default-bg.jpg` 1881×937 px, bộ font UI `Google Sans Flex` OFL-1.1) và cổng kiểm định toàn vẹn `tools/check_fonts.mjs`.
- Xây dựng lõi `Shared Font-Metric Layout Engine` thuần TypeScript (`opentype.js` không phụ thuộc Node `Buffer`): chuẩn hóa Unicode NFC, ngắt dòng cân đối DP minimum-raggedness, và bộ giải bố cục tỷ lệ `70 : 55 : 55` với bước dòng `60.5 * s`, auto-shrink đồng bộ và phát hiện tràn khung `overflow_error`.
