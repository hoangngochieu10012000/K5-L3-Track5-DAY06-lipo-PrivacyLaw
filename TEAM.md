# TEAM · Track 5 · Day 06

- **Tên nhóm:** lipo
- **Lớp:** Track 5
- **Nhóm đọc chéo DPIA của chúng tôi:** 

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 6 và capstone Ngày 6 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | `hoangngochieu10012000` | | | Chu trình 3 (`ngay-06/khai-quat.json`); Lab 6 DPIA Bước 1–2 (`luong-du-lieu.csv`, `muc-dich.csv`); tổng hợp `ngay-06/lab-6.md`, `TEAM.md` và chạy `python -m labkit` |
| 2 | `buiquyanh9-ai` (quybui) | | | Chu trình 1 (`ngay-06/co-so-phap-ly.csv`, `dong-y.csv`); Lab 6 DPIA Bước 4–5 (`rui-ro.csv`); Capstone Charter (`capstone/van-hanh/charter-v0.md`) |
| 3 | `Danh1126` | | | Chu trình 2 (`ngay-06/ban-do-muc-dich.csv`); Lab 6 DPIA Bước 3 & 6 (`dpia.md`); Capstone bản nháp DPIA (`capstone/dpia-nhap.md`) |

## Vai trong ba chu trình và Lab 6

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to đặc tả và yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-06/lab-6.md`). Nhóm chia file độc lập để làm song song, mỗi file chỉ 1 người sửa nhằm tránh conflict.

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · cơ sở pháp lý | `buiquyanh9-ai` | `Danh1126` | `hoangngochieu10012000` |
| Chu trình 2 · yêu cầu của chủ thể | `Danh1126` | `hoangngochieu10012000` | `buiquyanh9-ai` |
| Chu trình 3 · k-ẩn danh | `hoangngochieu10012000` | `buiquyanh9-ai` | `Danh1126` |
| Lab 6 | Song song theo file (`hoangngochieu10012000`: luồng & mục đích; `buiquyanh9-ai`: rủi ro & biện pháp; `Danh1126`: `dpia.md`) | Cả nhóm đọc chung đặc tả & soát chéo | `hoangngochieu10012000` (chạy `kiem_dpia.py`, tổng hợp `lab-6.md`, chạy `labkit`) |

## INDIVIDUAL

Mỗi bạn ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hoangngochieu10012000

- Việc đã làm: Cấu hình khái quát hóa Chu trình 3 (`ngay-06/khai-quat.json`) đạt `k = 3`, `l = 1` cho bảng 12 dòng; xây dựng luồng dữ liệu (`ngay-06/luong-du-lieu.csv`) và bảng mục đích/cơ sở pháp lý (`ngay-06/muc-dich.csv`) cho DPIA FaceCheck & SafeScore; tổng hợp kết quả vào `ngay-06/lab-6.md` và chạy kiểm tra `python -m labkit`.
- Điều học được: Đạt k-ẩn danh (`k ≥ 3`) vẫn có thể lộ thông tin nhạy cảm nếu vi phạm l-đa dạng (`l = 1`); trong DPIA cần truy đủ cả luồng phụ (sao lưu, SDK bên thứ ba) và tách riêng từng mục đích ẩn trong điều khoản nhà cung cấp để phát hiện mục đích không có cơ sở pháp lý.

### @buiquyanh9-ai

- Việc đã làm: điền 8 hoạt động H1–H8 và 4 màn hình đồng ý A–D theo znote; lập 9 rủi ro cho FaceCheck/SafeScore cùng biện pháp và owner nghiệp vụ; kế thừa Charter Ngày 2–5 từ bài nhóm đã làm và hoàn thiện mục Bảo vệ dữ liệu cá nhân cùng tính năng capstone Gợi ý điểm đến. Ước lượng điểm sau biện pháp kèm điều kiện kiểm chứng; giữ rủi ro chuyển nước ngoài ở mức 6/9; ghi nguồn để nhóm soát lại.
- Điều học được: cùng dữ liệu nhưng khác mục đích có thể có kết luận khác nhau (H1/H5); ô bật sẵn hoặc buộc đồng ý để nhận chuyến không chứng minh đồng ý hợp lệ. Điểm sau biện pháp là dự báo có điều kiện và phải được kiểm chứng trước khi dùng để duyệt triển khai; owner chịu trách nhiệm là chức danh nghiệp vụ.

### @Danh1126

- Việc đã làm: Lập bản đồ mục đích và rà soát bản sao lineage cho 8 yêu cầu chủ thể, viết báo cáo đánh giá tác động dpia.md (cần thiết, chuyển ra nước ngoài, quyền tài xế hạn 72 giờ, kết luận), và soạn bản nháp DPIA Capstone cho tính năng Gợi ý điểm đến thông minh.
- Điều học được: Nắm được quy trình xử lý yêu cầu xóa (giữ lại hệ thống bắt buộc theo luật nhưng ngừng dùng cho mục đích khác) và các yêu cầu tuân thủ khi chuyển dữ liệu sinh trắc học/vị trí ra nước ngoài theo Luật và Nghị định.