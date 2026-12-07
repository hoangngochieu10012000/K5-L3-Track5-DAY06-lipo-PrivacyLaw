# DPIA · FaceCheck và SafeScore · Nhóm Lipo

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck (quét ảnh khuôn mặt đầu mỗi ca để đối chiếu với ảnh CCCD nhằm chống cho mượn tài khoản) và SafeScore (thu thập GPS, tốc độ, gia tốc để tính điểm an toàn hằng tuần, xếp mức ưu tiên nhận chuyến và xét thưởng/kỷ luật) áp dụng cho tài xế CaseCo; dự kiến triển khai từ Q4/2026 (đặc tả bản 0.9).
- Bên kiểm soát dữ liệu: Công ty CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore, xử lý nhận diện khuôn mặt), nhà cung cấp dịch vụ đám mây sao lưu (Singapore), và nhà cung cấp SDK phân tích bên thứ ba.
- Số tài xế bị ảnh hưởng (ước lượng): Toàn bộ tài xế đang hoạt động trên ứng dụng CaseCo (ước lượng hàng nghìn đến hàng chục nghìn tài xế; cần xác nhận số liệu chính xác từ bộ phận Vận hành tài xế).

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: `anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat` — trong đó `anh_khuon_mat` và `vector_khuon_mat` là dữ liệu sinh trắc học dùng để nhận diện; `anh_cccd` là ảnh giấy tờ tùy thân; `toa_do_gps` là dữ liệu vị trí qua dịch vụ định vị; `danh_sach_ung_dung` là dữ liệu theo dõi hành vi trên không gian mạng (từ SDK bên thứ ba).

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Không cần quét bắt buộc ở mọi đầu ca. Chỉ nên kích hoạt khi có dấu hiệu bất thường (đăng nhập thiết bị mới, đổi vị trí bất thường, có khiếu nại từ hành khách) hoặc kiểm tra ngẫu nhiên theo tỷ lệ rủi ro, nhằm giảm tần suất thu thập dữ liệu sinh trắc học.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Không cần gửi lại ở mỗi ca. Chỉ nên trích xuất và lưu `vector_khuon_mat` tham chiếu một lần lúc tuyển hoặc đối chiếu trên hệ thống đặt tại Việt Nam, tránh truyền ảnh CCCD qua biên giới lặp đi lặp lại.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không cần thiết và không cân xứng. Chỉ nên thu thập `toa_do_gps`, `toc_do`, `gia_toc` khi tài xế đang trong chuyến chở khách (hoặc đang đón khách), ngừng thu thập khi ở trạng thái chờ hoặc ngoài chuyến để không giám sát vị trí ngoài giờ làm việc.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Máy báo 2 trường thu thừa là `danh_ba_dien_thoai` và `danh_sach_ung_dung` (do SDK phân tích bên thứ ba bật mặc định). Nhóm đề xuất tắt ngay cấu hình thu thập mặc định của SDK để ngừng thu thập hai trường này (vì `danh_ba_dien_thoai` chứa dữ liệu của người thứ ba, `danh_sach_ung_dung` là dữ liệu hành vi nhạy cảm không phục vụ mục đích nào), đồng thời xóa toàn bộ dữ liệu đã thu thừa trước đó.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": Từ chối và yêu cầu đàm phán xóa bỏ điều khoản này khỏi hợp đồng trước khi ký. Việc dùng ảnh khuôn mặt tài xế để huấn luyện mô hình cho bên thứ ba nằm ngoài thỏa thuận ban đầu, không có sự đồng ý tự nguyện và dữ liệu sinh trắc học vẫn có khả năng nhận diện dù gắn nhãn "ẩn danh hóa".

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) `app_tai_xe → facecheck_sg` (2 trường nhạy cảm: `anh_khuon_mat, anh_cccd`, gửi tới API FaceCheck Pte. Ltd. tại Singapore); (2) `kho_tai_xe → sao_luu_sg` (10 trường, nhạy cảm: `anh_khuon_mat, vector_khuon_mat, anh_cccd, toa_do_gps`, sao lưu hằng đêm lên đám mây Singapore); (3) `app_tai_xe → sdk_phan_tich` (2 trường, nhạy cảm: `danh_sach_ung_dung`, SDK phân tích bên thứ ba chưa rõ nơi lưu nên đánh dấu kiểm soát chuyển ra nước ngoài).
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Lập Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025/NĐ-CP, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91/2025/QH15, Điều 20).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Mục đích xử lý, các loại dữ liệu thu thập (bao gồm sinh trắc học và GPS), bên nhận/chuyển dữ liệu ra nước ngoài (FaceCheck Pte. Ltd., đám mây Singapore), thời hạn lưu trữ, việc sử dụng quyết định tự động (khóa tạm thời khi không khớp 2 lần; `diem_an_toan` ảnh hưởng `muc_uu_tien` nhận chuyến và thưởng/kỷ luật), cùng các quyền và kênh khiếu nại của tài xế.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Tài xế gửi khiếu nại trực tiếp trên ứng dụng (mục Hỗ trợ tài xế), tổng đài hoặc văn phòng; Trưởng bộ phận Vận hành tài xế phối hợp Bộ phận Quản trị rủi ro & Tuân thủ chịu trách nhiệm rà soát thủ công trước hoặc ngay khi có khiếu nại, không để hệ thống tự động khóa cứng buộc tài xế phải lên văn phòng.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: Quy định thời hạn lưu cụ thể: ảnh khuôn mặt đối chiếu xóa ngay sau khi hoàn tất xác thực (yêu cầu FaceCheck không lưu 90 ngày); `vector_khuon_mat` lưu trong thời gian tài xế còn hợp tác; dữ liệu `toa_do_gps`, `toc_do`, `gia_toc` thô phục vụ tính `diem_an_toan` chỉ lưu tối đa 30–90 ngày sau kỳ chốt điểm tuần. Khi hết hạn hoặc tài xế ngừng hợp tác phải xóa/hủy vĩnh viễn trên cả hệ thống chính và bản sao lưu.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: Thực hiện trên ứng dụng hoặc qua tổng đài/email hỗ trợ; CaseCo phải phản hồi trong 2 ngày làm việc và thực hiện trong 15 ngày (hoặc 20 ngày nếu cần phối hợp với bên xử lý/bên thứ ba như FaceCheck Pte. Ltd.) theo Nghị định 356/2025/NĐ-CP, Điều 5; đồng thời gửi yêu cầu xóa/ngừng xử lý tương ứng tới FaceCheck Pte. Ltd. (và bố trí phương án xác minh thay thế nếu tài xế không đồng ý quét sinh trắc học).
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): CaseCo phải thông báo cho tài xế bị ảnh hưởng và báo cáo cơ quan chuyên trách bảo vệ dữ liệu cá nhân (A05 - Bộ Công an) theo mẫu quy định trong thời hạn 72 giờ kể từ khi phát hiện vi phạm (Nghị định 356/2025/NĐ-CP, Điều 28–29); lập và lưu hồ sơ vi phạm theo quy định pháp luật; hợp đồng với FaceCheck Pte. Ltd. phải bắt buộc nhà cung cấp thông báo ngay cho CaseCo (ví dụ trong vòng 24 giờ) khi phát hiện sự cố để CaseCo kịp hoàn tất nghĩa vụ báo cáo trong 72 giờ.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): (1) Tắt ngay SDK phân tích thu thập `danh_ba_dien_thoai` và `danh_sach_ung_dung`; (2) Giới hạn SafeScore chỉ ghi `toa_do_gps`, `toc_do`, `gia_toc` khi tài xế đang trong chuyến; (3) Đàm phán bỏ điều khoản FaceCheck dùng ảnh cải thiện mô hình, giảm thời hạn lưu từ 90 ngày xuống xóa ngay sau đối chiếu và không gửi lặp `anh_cccd` mỗi ca; (4) Bổ sung kênh khiếu nại và rà soát thủ công cho quyết định khóa tài khoản/`muc_uu_tien`; (5) Ban hành thời hạn lưu trữ và nộp hồ sơ DPIA + hồ sơ chuyển dữ liệu ra nước ngoài tới A05 đúng hạn 60 ngày.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Chuyển dữ liệu sinh trắc học và vị trí ra nước ngoài (Singapore) cùng rủi ro quyết định tự động sai ảnh hưởng thu nhập tài xế; chỉ chấp nhận được khi đáp ứng đủ 5 điều kiện nêu trên (sẽ cập nhật mức điểm cụ thể sau khi ghép `rui-ro.csv`).
- Người ký (owner nghiệp vụ): Trưởng phòng Vận hành Tài xế · Nhân sự bảo vệ dữ liệu: Nhân sự phụ trách Bảo vệ dữ liệu cá nhân (DPO) · Ngày: 2026-12-07
