# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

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

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | … | … | … |
| Y02 | … | … | … |
| Y03 | … | … | … |
| Y04 | … | … | … |
| Y05 | … | … | … |
| Y06 | … | … | … |
| Y07 | … | … | … |
| Y08 | … | … | … |
| Y09 | … | … | … |
| Y10 | … | … | … |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: …

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
