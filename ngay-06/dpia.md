# DPIA · FaceCheck và SafeScore · Nhóm …

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: …
- Bên kiểm soát dữ liệu: … · Bên xử lý (nhà cung cấp): …
- Số tài xế bị ảnh hưởng (ước lượng): …

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: …

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Không cần quét bắt buộc ở mọi đầu ca. Chỉ nên kích hoạt khi có dấu hiệu bất thường hoặc kiểm tra ngẫu nhiên theo tỷ lệ rủi ro, nhằm giảm tần suất thu thập dữ liệu sinh trắc học.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Không cần gửi lại ở mỗi ca. Chỉ nên trích xuất và lưu vector_khuon_mat tham chiếu một lần lúc tuyển hoặc đối chiếu trên hệ thống đặt tại Việt Nam, tránh truyền ảnh CCCD qua biên giới lặp đi lặp lại.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không cần thiết và không cân xứng. Chỉ nên thu thập toa_do_gps, toc_do, gia_toc khi tài xế đang trong chuyến chở khách (hoặc đang đón khách), ngừng thu thập khi ở trạng thái chờ hoặc ngoài chuyến để không giám sát vị trí ngoài giờ làm việc.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Tắt ngay cấu hình mặc định của SDK phân tích bên thứ ba để ngừng thu thập danh_ba_dien_thoai (chứa dữ liệu người thứ ba) và danh_sach_ung_dung (dữ liệu hành vi nhạy cảm); xóa toàn bộ dữ liệu đã thu thừa trước đó.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: Từ chối và yêu cầu đàm phán xóa bỏ điều khoản này khỏi hợp đồng trước khi ký. Việc dùng ảnh khuôn mặt tài xế để huấn luyện mô hình cho bên thứ ba nằm ngoài thỏa thuận ban đầu, không có sự đồng ý tự nguyện và dữ liệu sinh trắc học vẫn có khả năng nhận diện dù gắn nhãn "ẩn danh hóa".

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: …
- Hồ sơ cần lập, gửi ai, hạn bao lâu: …

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: …
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: …
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: …
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: …
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): …

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

- Điều kiện kèm theo (nếu có): (1) Tắt ngay SDK phân tích thu thập danh_ba_dien_thoai và danh_sach_ung_dung; (2) Giới hạn SafeScore chỉ ghi toa_do_gps, toc_do, gia_toc khi tài xế đang trong chuyến; (3) Đàm phán bỏ điều khoản FaceCheck dùng ảnh cải thiện mô hình, giảm thời hạn lưu từ 90 ngày xuống xóa ngay sau đối chiếu và không gửi lặp anh_cccd mỗi ca; (4) Bổ sung kênh khiếu nại và rà soát thủ công cho quyết định khóa tài khoản/muc_uu_tien; (5) Ban hành thời hạn lưu trữ và nộp hồ sơ DPIA + hồ sơ chuyển dữ liệu ra nước ngoài tới A05 đúng hạn 60 ngày.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Chuyển dữ liệu sinh trắc học và vị trí ra nước ngoài cùng rủi ro quyết định tự động sai ảnh hưởng thu nhập tài xế; chỉ chấp nhận được khi đáp ứng đủ 5 điều kiện nêu trên.
- Người ký (owner nghiệp vụ): Trưởng phòng Vận hành Tài xế · Nhân sự bảo vệ dữ liệu: Nhân sự phụ trách Bảo vệ dữ liệu cá nhân (DPO) · Ngày: 2026-12-07
