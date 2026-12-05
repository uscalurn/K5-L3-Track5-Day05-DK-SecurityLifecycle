# TEAM · Track 5 · Day 05

- **Tên nhóm:** DK
- **Lớp:** K5-L3-Track 5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi:**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | uscalurn | Nguyễn Minh Nhân | 2A202603723 | Chu trình 3: bảo vệ và vòng đời dữ liệu; Chặng 3: kiểm tra và tối ưu ma trận truy cập; Chặng 4: xây dựng lịch lưu giữ, kiểm tra giữ pháp lý; hoàn thiện kết luận và chạy checker Lab 5. |
| 2 | BSFactor | Nguyễn Nam Khánh | 2A202603871 | Chu trình 1: phân loại 20 trường dữ liệu; Chu trình 2: xây dựng ma trận truy cập; Chặng 1: nhận diện PII; Chặng 2: che dữ liệu và xuất kết quả. |
| 3 | nguyenvantung04 | Nguyễn Văn Tùng | 2A202603471 | Tổng hợp kết quả Ngày 2–5, hoàn thiện Charter v0, đối chiếu Owner và hoàn thành Checkpoint 1. |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | @BSFactor | @nguyenvantung04 | @uscalurn |
| Chu trình 2 · truy cập | @BSFactor | @uscalurn | @nguyenvantung04 |
| Chu trình 3 · bảo vệ và vòng đời | @uscalurn | @nguyenvantung04 | @BSFactor |
| Lab 5 | @BSFactor | @nguyenvantung04 | @uscalurn |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @uscalurn

- Việc đã làm: Xây dựng lịch lưu giữ cho 10 tập dữ liệu; kiểm tra 10 yêu cầu truy cập Y01–Y10, tối ưu ma trận theo nguyên tắc quyền tối thiểu và điều kiện truy cập; kiểm tra thời hạn lưu giữ và lệnh giữ pháp lý; hoàn thiện Chặng 3, Chặng 4 và kết luận trong `ngay-05/lab-5.md`. Chạy kiểm tra và xác nhận `python -m labkit` báo "Sẵn sàng nộp".
- Điều học được: Kiểm soát truy cập cần kết hợp RBAC, ABAC và trách nhiệm nghiệp vụ. Việc từ chối truy cập ngoài ca không được làm gián đoạn quá trình phục vụ khách hàng. Chính sách lưu giữ phải cân bằng mục đích sử dụng, nghĩa vụ pháp lý và nguyên tắc tối thiểu hóa dữ liệu; lệnh giữ pháp lý được ưu tiên hơn lịch xóa thông thường.

### @BSFactor

- Việc đã làm: Phân loại 20 trường dữ liệu và xây dựng ma trận truy cập cho bốn vai trò. Cập nhật bộ nhận diện dữ liệu cá nhân trên tập chat dev và ghi lại kết quả ở Chặng 1. Ở Chặng 2, cấu hình chính sách che dữ liệu và xuất `ket-qua/chat_kiem_da_che.csv` cho nhà khoa học dữ liệu.
- Điều học được: Ngữ cảnh giúp phân biệt số tài khoản với mã giao dịch có cùng độ dài. Khi che dữ liệu, mục đích sử dụng quyết định trường nào cần giữ lại. Token hóa số điện thoại vẫn cho phép nối chat với chuyến đi, còn số thẻ có thể xóa vì bản phân tích không cần đến.

### @nguyenvantung04

- Việc đã làm: Tổng hợp kết quả các ngày 2, 3, 4 và 5 để hoàn thiện `capstone/van-hanh/charter-v0.md` (đủ 4 mục: Vai trò/RACI, Glossary & catalog, Lineage & chất lượng dữ liệu, Phân loại/truy cập/vòng đời), đối chiếu chéo chức danh Owner của các CDE và hoàn thiện phiếu tự kiểm `capstone/checkpoint-1.md`.
- Điều học được: Một Data Governance Charter chỉ có giá trị khi kết nối xuyên suốt từ quyền quyết định (RACI), ngữ nghĩa (Catalog), kiểm soát chất lượng (DQ/Lineage) đến bảo mật và vòng đời dữ liệu, đồng thời chức danh Owner nghiệp vụ phải nhất quán qua mọi tài liệu.