# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm DK

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có báo nhầm; bỏ sót 72 mục |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE | 1.00 | 0.70 | 0.83 (6 loại bắt buộc: 1.00) | Không có; 25 mục bỏ sót đều là HO_TEN, DIA_CHI (không chấm) |

- Bộ nhận diện nào khó nhất, vì sao: STK, vì chỉ là dãy 8–14 chữ số, giống số khiếu nại và mã giao dịch; phải dựa vào ngữ cảnh (stk, tài khoản) và từ loại trừ.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Trên tập dev không có báo nhầm. Thử riêng bằng `--van-ban`, một dãy 10 chữ số bắt đầu bằng 0 (ví dụ "Đơn số 0123456789") bị nhận là SDT (điểm 1.00) vì hình dạng giống hệt số điện thoại. Nhóm chấp nhận báo nhầm này: che nhầm một mã đơn chỉ làm bản đã che kém hữu ích hơn một chút, còn bỏ sót một số điện thoại thật là lộ dữ liệu cá nhân. Tương tự, một số tài khoản công ty sau chữ "tài khoản" cũng bị nhận là STK (điểm 0.65).
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Các bộ mẫu regex, ngưỡng và từ ngữ cảnh do trợ lý AI (Antigravity) đề xuất, chỉ chỉnh trên tập dev (`chat_dev.csv`), không dùng `chat_kiem.csv`. Nhóm đã kiểm tra lại.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu (người nhận duy nhất của bản xuất) | Cần nối chat với chuyến theo khách mà không thấy số thật; token giữ cùng một giá trị cho cùng một số. |
| CCCD | `xoa` | Nhà khoa học dữ liệu | Không bên nào dùng bản đã che cần số căn cước; xóa là an toàn nhất. |
| STK | `xoa` | Nhà khoa học dữ liệu | Phân tích chat không cần số tài khoản; lộ là có thể bị chiếm đoạt tiền. |
| THE | `xoa` | Nhà khoa học dữ liệu | Bản xuất phục vụ phân tích, không cần cả bốn số cuối thẻ; xóa hẳn để giảm rủi ro. Tổng đài viên không nhận bản này mà tra số thật qua ticket. |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Chỉ cần biết ở đó có một tên người. Hiện nhóm chưa có bộ nhận diện HO_TEN nên tên chưa bị che trong bản kiểm. |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: `token`. Token là HMAC-SHA256 có khóa, nên cùng một số luôn ra cùng một mã, nối bảng được. `thay` đổi mọi số thành cùng một nhãn như `<SDT>`, nên không phân biệt được khách này với khách khác để nối.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa do một người giữ khóa độc lập với người nhận (chức danh nhóm cần xác nhận), đặt trong biến môi trường `CASECO_KHOA_TOKEN`, không ghi vào file hay commit. Nhóm chưa dùng mã phiên bản khóa; khi đổi khóa, token cũ không còn khớp. Giá trị được token hóa đúng như văn bản khớp trong chat, chưa chuẩn hóa thêm (ví dụ `0912 345 678` và `0912345678` ra hai token khác nhau). Tổng đài viên làm việc trên bản đã che và chỉ thấy số thật khi khách mở một yêu cầu hỗ trợ (có ticket).
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Chưa nên. Bản đã che còn token, vẫn là dữ liệu giả danh hóa chứ chưa ẩn danh, và tên người chưa được che. Chỉ dán khi đã che hết và lớp dữ liệu của bản đó người nhận được phép xem.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

Đã chạy `python scripts/kiem_truy_cap.py` trước và sau sửa ma trận, cả hai lần mã thoát 0. Bảng ghi kết quả cuối cùng trên tập yêu cầu nguyên bản. `CẤP` chỉ nghĩa mọi trường nhận quyền khác KHONG; chưa chứng minh quyền đủ để hoàn thành nghiệp vụ hoặc dữ liệu đã thực sự được che/token hóa.

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP; họ tên = CHE; số điện thoại = CHE | Đồng ý không lộ đầy đủ thông tin liên hệ khi hỗ trợ có ticket và trong ca. CHE chưa đủ để tự quay số gọi lại khách. | Giữ quyền tối thiểu của nhóm; cần cơ chế gọi qua hệ thống hoặc phê duyệt đọc số thật cho đúng ticket. Không cấp DAY_DU cho cả lớp MAT để giải quyết một số điện thoại. |
| Y02 | TỪ CHỐI; CCCD = KHONG vì mục đích goi_lai_khach không được phép | Đồng ý; gọi hành khách không cần căn cước tài xế dù có ticket và trong ca. | Giữ danh sách mục đích của HAN_CHE; không thêm quyền đọc CCCD cho tổng đài. |
| Y03 | CẤP MỘT PHẦN; GPS = KHONG vì thiếu co_ticket; giá cước = DAY_DU | Đồng ý cấp giá riêng lẻ cho mô hình giá và từ chối tọa độ thô. Chưa đủ nếu mô hình cần đặc trưng vị trí. | Giữ điều kiện cho HAN_CHE. Khi được duyệt ticket và đúng mục đích, quyền tối đa hiện là TONG_HOP, không phải tọa độ gốc. Cần thiết kế đặc trưng vị trí giảm chi tiết ở luồng dữ liệu riêng. |
| Y04 | CẤP MỘT PHẦN; điện thoại = TOKEN; lịch sử chuyến = KHONG vì thiếu co_ticket | Đồng ý bảo vệ số thật và lịch sử hành vi; chưa hoàn thành việc nối chat với chuyến. | Giữ TOKEN cho MAT. Có ticket cũng chưa đủ mở lịch sử: mục đích noi_bang_theo_khach không nằm trong dòng HAN_CHE. Chỉ đề xuất dữ liệu lịch sử đã được duyệt phạm vi; không bỏ điều kiện để lấy kết quả CẤP. |
| Y05 | CẤP MỘT PHẦN; email = KHONG; đồng ý tiếp thị = DAY_DU | Đồng ý cho đọc trạng thái đồng ý trong phạm vi nghiệp vụ, chưa đủ quyền gửi email. Đọc cờ đồng ý không chứng minh cờ của từng khách là true hoặc còn hiệu lực. | Lần đầu máy in CẤP với email = CHE. Đổi marketing × MAT từ CHE sang KHONG vì email che không dùng để gửi thư và cấu hình của Person 1 chỉ cấp token email cho bản phân tích. Chưa có bộ lọc sự đồng ý theo khách nên không cấp email gốc. |
| Y06 | TỪ CHỐI; GPS = KHONG vì mục đích gui_khuyen_mai không được phép | Đồng ý; tiếp thị không cần vị trí đón chính xác và không có quyền HAN_CHE. | Giữ KHONG; không coi mục đích tiếp thị là căn cứ mở tọa độ. |
| Y07 | CẤP; ảnh CCCD = DAY_DU; số CCCD = DAY_DU | Đồng ý cho nhu cầu duyệt hồ sơ trong mô phỏng: có ticket, trong ca, đúng mục đích. Chỉ hai trường định danh của hồ sơ được giao mới có nhu cầu đọc bản gốc. | Giữ quyền phục vụ eKYC, bỏ xep_ca_tai_xe khỏi mục đích DAY_DU của HAN_CHE. Ma trận theo lớp chưa giới hạn cột/hồ sơ nên vẫn cần phê duyệt và giới hạn phạm vi trước triển khai thật; không suy ra quyền xem tài khoản, sức khỏe hoặc GPS cho mọi hồ sơ. |
| Y08 | TỪ CHỐI; sức khỏe = KHONG vì thiếu co_ticket và trong_ca | Đồng ý; không có ticket và ngoài ca. Xếp ca cũng không mặc nhiên cần đọc bệnh mãn tính. | Đã bỏ xep_ca_tai_xe khỏi dòng DAY_DU của vận hành × HAN_CHE: bổ sung ticket và vào ca vẫn không làm mục đích này hợp lệ. Đề xuất chỉ cung cấp kết luận phù hợp công việc khi cần, chưa có trường này trong repo. |
| Y09 | TỪ CHỐI; chat = KHONG vì thiếu trong_ca | Đồng ý giữ chính sách: Lan hết ca lúc 18:00 nên yêu cầu bản chat gốc lúc 18:05 bị chặn; không mở ngoại lệ chỉ vì sắp đến hạn phản hồi khách. | Bàn giao ticket đã che đủ thông tin cho Minh đang trong ca; Minh xác nhận nhận việc và chịu trách nhiệm cập nhật khách trước 18:30. Ghi người giao/nhận, thời điểm nhận, tình trạng, hạn phản hồi và kết quả trên ticket; Lan xác nhận bàn giao được tiếp nhận. Chỉ cấp lại quyền bản gốc nếu có nhu cầu mới được duyệt, không dùng tài khoản người khác. Đây là quy trình cần thực hiện theo bối cảnh đầu bài, không phải sự kiện script đã ghi nhận. |
| Y10 | CẤP; doanh thu theo kênh tuần = DAY_DU | Đồng ý; đọc đầy đủ báo cáo đã tổng hợp trong ca để phân tích kênh, không phải quyền xem giao dịch từng người. | Giữ ma trận của nhóm. Nếu báo cáo có nhóm quá nhỏ hoặc khóa nối tới cá nhân thì phải đánh giá lại khả năng nhận diện. |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Sơn không được vừa xin, tự phê duyệt và tự triển khai quyền HAN_CHE của mình. Data Owner độc lập duyệt mục đích, cột và hồ sơ được giao; IT triển khai quyền đúng phạm vi và thời hạn; người rà nhật ký độc lập với người truy cập. Ticket cần ghi người duyệt, người được giao và thời điểm hết quyền; quyền duyệt hồ sơ nghiệp vụ không bao gồm quyền tự cấp truy cập. Người giữ khóa token tách khỏi người nhận token; lưu mã phiên bản khóa và quy tắc chuẩn hóa để đối soát, không ghi khóa thật vào repo. Đây là quy trình đề xuất, script chưa xác minh phê duyệt, giao việc hoặc ghi log.

**Đối chiếu kỹ thuật:** RBAC dùng vai trò × lớp; ABAC dùng ticket và ca. Mặc định thiếu quy tắc/ô trống là từ chối. Mã hiện tại còn kiểm mục đích, khác ghi chú ở handout 13; Y02 và Y06 cho thấy mục đích ngoài danh sách bị chặn. Các dòng HAN_CHE được cấp đều có co_ticket và trong_ca sau sửa.

**Thu hẹp mục đích sau kiểm toán:** điền danh sách mục đích cụ thể cho các dòng có quyền, thay các ô mục đích trống của NOI_BO và loại mục đích chung phan_tich khỏi hai dòng của nhà khoa học dữ liệu. NOI_BO của tổng đài thêm co_ticket và chỉ phục vụ tra_cuu_khieu_nai; NOI_BO của nhà khoa học dữ liệu chỉ phục vụ huan_luyen_mo_hinh_gia/phan_tich_kenh; marketing chỉ gui_khuyen_mai/phan_tich_kenh; vận hành chỉ duyet_ho_so_tai_xe/xep_ca_tai_xe. Không thêm enum hoặc điều kiện chưa được mã hỗ trợ. Kết quả Y01–Y10 không đổi; phạm vi các yêu cầu ngoài mục đích được thu hẹp. Phân công hồ sơ vẫn cần xác minh ở quy trình/phân quyền cột-hàng vì co_ticket chỉ là cờ co/khong, không chứng minh ticket thuộc người xin quyền.

**Nhất quán với Chặng 2:** cấu hình Person 1 dùng token cho SDT/EMAIL, xoa cho CCCD/STK và che:4 cho THE. Bản xuất phục vụ phân tích không phải màn hình nghiệp vụ: token SDT phù hợp Y04 nhưng chưa có bằng chứng hai nguồn dùng cùng khóa và chuẩn hóa; CCCD bị xóa trong bản xuất không cấm người duyệt eKYC được cấp bản gốc đúng hồ sơ như Y07. CHE của Y01/tra cứu chat là yêu cầu hiển thị theo vai trò, chưa được cấu hình che tĩnh hiện tại thực thi riêng cho tổng đài. Bản xuất chưa nhận diện HO_TEN/DIA_CHI đầy đủ nên không mặc nhiên được công khai.

**Giới hạn còn lại:** script chỉ in nhãn quyền, không tạo bản CHE/TOKEN/TONG_HOP, không xác minh chủ ticket, hồ sơ được giao hoặc sự đồng ý của từng khách. Quyền theo lớp còn bao trùm nhiều trường: DAY_DU của vận hành có thể cấp thừa nếu dùng mã duyệt hồ sơ để xin trường HAN_CHE khác; NOI_BO cũng gồm cả cờ tiếp thị, điểm tài xế và báo cáo. Không dùng kết quả máy để coi các phạm vi này đã được kiểm soát. Giữ bảng phân loại làm baseline của nhóm; các diễn giải token thẻ/bốn số cuối, chat hỗn hợp và giá cước khi còn liên kết cá nhân vẫn cần Pháp chế rà soát, không hạ lớp để né điều kiện.

## Chặng 4 · Lịch lưu giữ

Chạy `python scripts/kiem_luu_giu.py` với lịch Chu trình 3 đã khôi phục nguyên vẹn, mã thoát 0. Ngày mô phỏng mặc định máy in là **2026-12-03**, không phải ngày chạy thực tế. Script chỉ liệt kê việc dự kiến, không xóa hoặc ẩn danh dữ liệu thật.

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 223.972.000 |
| AN_DANH | 1.798.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |
| GIỮ (còn hạn) | 96.289.000 |
| Tổng | 324.048.000 |

Đối chiếu toàn bộ 66 nhóm tập/năm trong kết quả; các số dưới đây là số bản ghi được cộng từ cột Số dòng, không phải số nhóm.

| Tập dữ liệu | XOA | AN_DANH | GIỮ | GIỮ PHÁP LÝ |
|---|---:|---:|---:|---:|
| `chuyen_di` | 0 | 1.798.000 | 1.163.000 | 0 |
| `diem_gps_tho` | 200.600.000 | 0 | 71.300.000 | 0 |
| `chat_ho_tro` | 1.104.000 | 0 | 1.599.000 | 600.000 |
| `ghi_am_tong_dai` | 1.466.000 | 0 | 134.000 | 69.000 |
| `anh_cccd_tai_xe` | 2.637.000 | 0 | 966.000 | 0 |
| `anh_khuon_mat_tai_xe` | 1.128.000 | 0 | 199.000 | 0 |
| `chung_tu_thanh_toan` | 0 | 0 | 5.336.000 | 0 |
| `log_dang_nhap` | 1.427.000 | 0 | 1.585.000 | 0 |
| `du_lieu_gsht` | 14.470.000 | 0 | 13.710.000 | 1.320.000 |
| `hinh_anh_lai_xe` | 1.140.000 | 0 | 297.000 | 0 |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: hợp đồng điện tử chuyen_di tối thiểu **36 tháng**, Nghị định 158/2024/NĐ-CP Điều 18 khoản 2 điểm c. Dữ liệu thiết bị GSHT tối thiểu **12 tháng**, hình ảnh thiết bị ghi nhận người lái tối thiểu **3 tháng** theo Thông tư 71/2024/TT-BCA Điều 12 khoản 4 đối với đơn vị vận tải. GPS thô mỗi 5 giây từ app là nguồn riêng theo handout 13, không tự nhận sàn GSHT; hạn 1 tháng sau cuối năm là đề xuất nội bộ. Pháp chế cần rà nghĩa vụ bổ sung nếu CaseCo kiêm vai trò máy chủ dịch vụ. Chứng từ dùng ghi sổ có sàn riêng **120 tháng** theo Nghị định 174/2016/NĐ-CP Điều 13; toàn bộ 5.336.000 bản ghi chứng từ vẫn còn hạn, kể cả năm 2016 tới 2026-12-31.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: **log_dang_nhap** đề xuất 12 tháng để truy vết; học liệu nhắc sàn nhật ký nhưng chưa xác định văn bản/điều và phạm vi hệ thống. Cần hỏi: sàn luật nào áp dụng cho log nội bộ CaseCo, tính từ thời điểm nào và cấp độ hệ thống có yêu cầu dài hơn không? Ảnh căn cước 12 tháng, ảnh khuôn mặt 6 tháng, chat 12 tháng, ghi âm 6 tháng và GPS app 1 tháng đều là chính sách nội bộ đề xuất, không phải sàn luật đã xác nhận. Cần xác nhận mục đích, thông báo thời hạn, thời hiệu tranh chấp và mốc xóa ảnh khi ngừng hợp tác. Đây là danh sách câu hỏi cần gửi, chưa có bằng chứng đã gửi hoặc được trả lời.
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: giữ nguyên chứng cứ khi vụ việc còn hiệu lực; lệnh giữ có ưu tiên so với XOA và AN_DANH. Máy giữ chat năm 2022 **600.000**, ghi âm năm 2022 **69.000**, GSHT năm 2022 **1.320.000**, tổng **1.989.000**. Trưởng ban Pháp chế là người yêu cầu ba lệnh trong CSV; chỉ cập nhật kết thúc sau khi có văn bản của cơ quan/người ban hành hoặc người có thẩm quyền. IT/Owner không tự gỡ. Lệnh giữ ảnh CCCD năm 2020 đã kết thúc 2025-06-30 nên **40.000** bản ghi được xét XOA theo hạn thông thường; không kéo dài mọi lệnh chỉ vì từng có hold.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: đề xuất Data Owner ký duyệt nghiệp vụ, người có thẩm quyền theo quy trình tiêu hủy được nhóm phê duyệt ký lệnh, IT chỉ thực hiện. Chứng từ kế toán cần Trưởng bộ phận Tài chính phối hợp Pháp chế xác nhận thủ tục tiêu hủy kế toán trước khi ký. Bằng chứng đề xuất lưu trong sổ/nhật ký tiêu hủy nội bộ có kiểm soát, độc lập với tập bị xóa: mã lệnh, tập/phạm vi, phiên bản lịch, rà legal hold, người duyệt/thực hiện, thời điểm, phương pháp, số lượng và kết quả xử lý bản sao lưu. Chưa có kho bằng chứng hoặc phân quyền ký chính thức trong repo; không khẳng định quy trình đã được phê duyệt và không tạo tệp ngoài phạm vi.

**Rà soát lịch và Owner:** lịch đủ 10 tập, giữ nguyên định danh, enum và mốc cuoi_nam_tao; không thay số tháng sau khi đồng bộ. Owner ảnh định danh khớp Trưởng bộ phận Quản lý tài xế; chat/ghi âm khớp miền Chăm sóc khách hàng; chứng từ thuộc Tài chính; chuyến/GSHT/camera/GPS thuộc vận hành chuyến đi theo mục đích. Camera an toàn vận tải khác ảnh mẫu đăng nhập. Owner log là Trưởng bộ phận Quản trị rủi ro tạm đề xuất; các ánh xạ suy từ miền nghiệp vụ chưa thay thế phê duyệt RACI.

**Cách tính đã kiểm tra trong mã:** scripts/kiem_luu_giu.py luôn lấy cuối năm Y rồi cộng thoi_han_thang và chọn ngày cuối tháng; không đọc giá trị tinh_tu để chọn cách tính khác. Vì vậy giữ cuoi_nam_tao theo schema; đổi riêng nhãn này sẽ không đổi ngày hết hạn. Dữ liệu còn được GIỮ trong chính ngày hết hạn (het >= ngay); lệnh giữ có ngày kết thúc cũng còn hiệu lực trong ngày đó. Script chỉ hiện GIỮ PHÁP LÝ khi dữ liệu đã hết hạn nhưng hold còn hiệu lực; phần còn hạn vẫn in GIỮ và chưa được phép xóa. Ghi_chu không được máy thực thi. Muốn áp TTL theo ngày thu thập/ngày nghỉ phải có dữ liệu thời điểm và thay đổi triển khai được giao riêng.

**Thông tin bắt buộc còn thiếu cho lịch đạt đủ căn cứ:** đối với log_dang_nhap cần bản trích văn bản hiện hành, điều/khoản, loại log và loại/cấp độ hệ thống thuộc phạm vi, số tháng tối thiểu và mốc bắt đầu. Giữ 12 tháng là đề xuất có mục đích, chưa coi đó là sàn luật đã xác nhận. Đối với hợp đồng điện tử, GSHT và camera, cần lưu bản trích điều khoản đã viện dẫn và phân định trách nhiệm đơn vị vận tải/máy chủ khi chốt vận hành. Đối với chính sách nội bộ cần Owner xác nhận mốc kết thúc mục đích, thời gian khiếu nại và thông báo cho chủ thể. Không tạo căn cứ hoặc kéo dài thời hạn chỉ để đạt điểm hình thức.

**Giới hạn cần duyệt trước hành động thật:** thoi_han_thang tính từ cuối năm nên có thể giữ dư gần 12 tháng so với mốc từng bản ghi; hạn GPS app 1 không đồng nghĩa TTL 30 ngày. Script không đọc ghi_chu, tình trạng tài xế hoặc mốc kết thúc mục đích: 1.128.000 ảnh khuôn mặt và 2.637.000 ảnh CCCD mang nhãn XOA chỉ là ứng viên, cần rà ảnh còn phục vụ xác thực và nghĩa vụ hồ sơ. AN_DANH cho 1.798.000 chuyến chỉ chấp nhận khi giữ thống kê đủ gộp, bỏ bản chi tiết và khóa nối; token hóa không đủ. Không tự biến các ứng viên này thành lệnh xóa/ẩn danh hoặc thay đổi dữ liệu nguồn.

**Kết luận:** nhóm DK đã hoàn thành kiểm tra truy cập và mô phỏng lưu giữ trên dữ liệu hiện có; giữ nguyên Chặng 1–2 và cấu hình/bản xuất của Person 1. Ma trận có danh sách mục đích cụ thể, điều kiện ticket/ca cho HAN_CHE và quy trình bàn giao Y09 cho Minh trước hạn phản hồi 18:30; không cấp ngoại lệ ngoài ca. Tổng 324.048.000 bản ghi được đối soát theo 66 nhóm tập/năm, gồm 1.989.000 bản ghi giữ pháp lý; không xóa hoặc ẩn danh thật. Lịch đủ 10 tập nhưng sàn pháp lý của log, một số mốc nghiệp vụ, thẩm quyền Owner/tiêu hủy và giới hạn cột-hồ sơ còn cần xác nhận. Sáu tình huống Chu trình 3 chờ slide giảng viên, không tự dựng thay thế. Codex hỗ trợ rà soát, bổ sung bằng chứng và tài liệu riêng Chặng 3–4 theo handout 13, RUBRIC.md, mã hiện tại và kết quả thực chạy; không làm Charter/Checkpoint 1.
