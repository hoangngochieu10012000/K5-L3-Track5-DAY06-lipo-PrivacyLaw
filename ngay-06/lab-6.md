# Lab 6 · Ghi kết quả · Nhóm lipo

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H7), và kết luận sau khi chữa: H7 (dùng số chuyến đã gộp theo quận, không còn từng người, để điều phối xe) — kết luận `DUOC`, nguyên tắc `TOI_THIEU;AN_TOAN`. Vì dữ liệu đã được tổng hợp/khử nhận dạng thực sự và không thể xác định cá nhân nên không còn là dữ liệu cá nhân (Luật 91/2025/QH15, Điều 2 khoản 1 và khoản 11); tạm ghi mã `LUAT_KHAC` do biểu mẫu không có mã `KHONG_AP_DUNG`.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H5 (hoặc H2 và H5) — cùng dùng dữ liệu vị trí/lịch sử chuyến nhưng H1 (`DUOC`, `THOA_THUAN`) dùng để ghép tài xế và tính cước đúng thỏa thuận, còn H5 (`KHONG`, `KHONG_CO`) bán lịch sử chuyến cho công ty bảo hiểm sai mục đích ban đầu và không có cơ sở pháp lý.
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: Màn hình **B** là màn hình duy nhất hợp lệ (`hop_le = co`). Màn hình **C** hỏng điều kiện **`tu_nguyen`** (từ chối quét mặt thì không nhận được chuyến → bị ép buộc, vi phạm Luật 91/2025/QH15 Điều 9 khoản 2).

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý: có bên xử lý/bên thứ ba nên hạn thực hiện 30 ngày (Nghị định 356/2025 Điều 5), nhưng phản hồi đã trễ 3 ngày so với hạn 09/11 (2 ngày làm việc) |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý: phản hồi trễ 1 ngày so với hạn 01/12, hiện còn 4 ngày để hoàn tất trước 12/12 (hạn 15 ngày nội bộ) |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý: cần phản hồi ngay lập tức vì đã quá hạn 07/12 và thực hiện ngừng tiếp thị ở cả `cong_cu_sms` và `danh_sach_quang_cao` trước 23/12 |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý: cần xóa dữ liệu tại 9 hệ thống và giữ lại `he_thong_ke_toan` theo luật trước hạn 30/12 |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac` (nhân viên xuất file Excel từ `kho_phan_tich` gửi đối tác bảo hiểm tháng 9/2026).
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan` phải giữ lại (và ngừng dùng cho mọi mục đích khác) vì pháp luật kế toán và hóa đơn điện tử bắt buộc lưu chứng từ, hóa đơn 10 năm theo Luật Kế toán 88/2015/QH13 Điều 41, Nghị định 123/2020/NĐ-CP và Luật 91/2025/QH15 Điều 19.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: `tuoi: {"khoang": 10}`, `quan: "giu"`, `gioi_tinh: "giu"` → 4 nhóm, `k = 3`, `l = 1`, bỏ 0 dòng (0.0%), kết quả **ĐẠT**.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: Nhóm `30–39 · Quận 3 · Nữ` (3 người) vẫn bị lộ thông tin nhạy cảm dù đạt 3-ẩn danh vì cả 3 người đều có cùng một điểm đến là **Bệnh viện Ung bướu** (`l = 1`, vi phạm l-đa dạng — biết một người thuộc nhóm này là suy ra ngay điểm đến).
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: Nhóm tập trung hoàn thiện bảng 12 dòng (`k = 3`, `l = 1`, bỏ 0.0%) và DPIA; chưa nộp cấu hình mở rộng tập 300 chuyến.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 3 (`app_tai_xe → facecheck_sg`, `kho_tai_xe → sao_luu_sg`, `app_tai_xe → sdk_phan_tich` chưa rõ nơi đặt máy chủ nên đánh dấu `NUOC_NGOAI`) · số trường thu thừa: 2 (`danh_ba_dien_thoai`, `danh_sach_ung_dung`).
- Rủi ro còn lại cao nhất sau biện pháp: 6 (`R4` · chuyển dữ liệu sinh trắc học và kho tài xế sang Singapore, giữ mức 2×3=6 tới khi xác minh xong bên xử lý phụ và khả năng xóa xuyên biên giới) · kết luận trong `dpia.md`: `CHAP_NHAN_CO_DIEU_KIEN`.
- Câu hỏi nhóm muốn gửi Pháp chế: (1) Nếu tài xế không đồng ý quét mặt thì không nhận được chuyến (mất tính tự nguyện theo Điều 9), căn cứ `THOA_THUAN` theo Điều 19 khoản 1 có đủ hợp pháp cho FaceCheck đầu ca không, hay bắt buộc phải có phương án xác minh thay thế không dùng sinh trắc học? (2) Điều khoản FaceCheck lưu ảnh 90 ngày và dùng ảnh "đã ẩn danh hóa" cải thiện mô hình có cần bị loại bỏ tuyệt đối trước khi nộp hồ sơ chuyển dữ liệu ra nước ngoài (Mẫu số 09) tới A05 không?

**Kết luận:** Hoàn tất 3 chu trình và DPIA cho FaceCheck & SafeScore với kết luận `CHAP_NHAN_CO_DIEU_KIEN`: chỉ triển khai sau khi tắt SDK thu thừa (`danh_ba_dien_thoai`, `danh_sach_ung_dung`), bỏ mục đích không có cơ sở pháp lý (`P4` kỷ luật chưa có trong thỏa thuận, `P5` FaceCheck huấn luyện mô hình), giới hạn GPS trong chuyến, bổ sung rà soát thủ công/khiếu nại và nộp đầy đủ hồ sơ DPIA cùng hồ sơ chuyển dữ liệu ra nước ngoài tới A05 trong hạn 60 ngày.
