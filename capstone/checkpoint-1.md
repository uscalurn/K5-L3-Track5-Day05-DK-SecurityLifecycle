# Checkpoint 1 · Data Governance Charter · Nhóm DK

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | K5-L3-Track5-DAY02-GI-GovernanceCouncil/ngay-02/lab-hoi-dong.md | Đã tách rõ hai tầng quyết định và gán duy nhất một chữ A cho cả 5 quyết định trọng yếu. |
| Glossary và catalog (Ngày 3) | K5-L3-Track5-DAY03-GI-MetadataCatalog/capstone/thuat-ngu.md | Đạt baseline 11/11 thuật ngữ đủ cả 3 tiêu chí (owner, mô tả đã duyệt, dữ liệu cá nhân) theo chuẩn Ngày 3. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | K5-L3-Track5-DAY04-2A202603471-NguyenVanTung-DataQuality/capstone/chat-luong/quy-tac-cde.md | Đủ 12 quy tắc SQL chạy thực tế trên tuần 48, kèm bảng SLA, 19 cạnh lineage cột và hợp đồng 6 cột. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | Đã phân loại đủ 20 trường theo 4 lớp, phân biệt dữ liệu cá nhân cơ bản/nhạy cảm kèm căn cứ Nghị định 356/2025/NĐ-CP. |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Đã thiết kế ma trận cho 4 vai trò × 4 lớp theo nguyên tắc đặc quyền tối thiểu, kết hợp RBAC và điều kiện ABAC (`co_ticket`, `trong_ca`). |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | Đang hoàn thiện thời hạn lưu giữ, căn cứ pháp lý và quy trình xóa/giữ pháp lý cho 10 tập dữ liệu của CaseCo. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành (cước tuyến) / Trưởng khối Tài chính (doanh thu) | Giám đốc Vận hành | Giám đốc Vận hành | Trưởng bộ phận Tài chính | Chưa khớp hoàn toàn: Ngày 2–4 gán khối Vận hành, Ngày 5 gán Tài chính; cần Hội đồng chốt thống nhất 1 Owner cho `gia_cuoc_vnd`. |
| trang_thai | Trưởng khối Vận hành | Chủ tịch Hội đồng Dữ liệu / Giám đốc Vận hành | Giám đốc Vận hành | Trưởng bộ phận Vận hành chuyến đi | Cơ bản khớp về khối Vận hành, cần thống nhất tên chức danh chuẩn giữa các ngày. |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành | Chủ tịch Hội đồng Dữ liệu | Giám đốc Vận hành | Trưởng bộ phận Quản lý tài xế | Cơ bản khớp về khối Vận hành/Tài xế, cần chuẩn hóa tên chức danh thống nhất trong bản Charter tiếp theo. |

## Điểm yếu nhất nhóm tự thấy

Tên chức danh Owner giữa các ngày (ví dụ `Giám đốc Vận hành` ở Ngày 3–4 với `Trưởng bộ phận Tài chính` / `Trưởng bộ phận Quản lý tài xế` ở Ngày 5) chưa đồng nhất tuyệt đối từng chữ, và cần hoàn thiện nốt `ngay-05/lich-luu-giu.csv` cùng kiểm thử 10 yêu cầu truy cập để khép kín toàn bộ vòng đời dữ liệu.
