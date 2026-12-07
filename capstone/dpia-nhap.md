# Capstone · Bản nháp DPIA · Nhóm Lipo

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: **Gợi ý điểm đến thông minh (`tap_huan_luyen_goi_y`)** — sử dụng dữ liệu lịch sử chuyến đi và vị trí để huấn luyện mô hình học máy và gợi ý điểm đến thường xuyên cho hành khách khi mở màn hình đặt xe. · Bên kiểm soát: Công ty CaseCo · Bên xử lý, bên thứ ba: Không sử dụng bên thứ ba bên ngoài (xử lý nội bộ trên hạ tầng CaseCo tại Việt Nam).

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `khach_id; lich_su_chuyen; vi_tri` | Việt Nam | CaseCo (kho dữ liệu phân tích) |
| `kho_phan_tich` | `tap_huan_luyen_goi_y` | `khach_id; lich_su_chuyen; vi_tri` | Việt Nam | CaseCo (môi trường huấn luyện mô hình) |
| `tap_huan_luyen_goi_y` | `app_dat_xe` | `goi_y_diem_den` | Việt Nam | CaseCo (hiển thị trên app cho khách hàng) |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Huấn luyện mô hình gợi ý điểm đến (`HUAN_LUYEN`) | Sự đồng ý của chủ thể dữ liệu — khách hàng được chọn bật/tắt cá nhân hóa gợi ý | `khach_id; lich_su_chuyen; vi_tri`|
| Hiển thị gợi ý điểm đến khi đặt xe (`DICH_VU`) | Sự đồng ý cho tính năng cá nhân hóa hoặc thỏa thuận cung cấp tính năng tùy chọn | `khach_id; goi_y_diem_den` |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: Không cần giữ `ho_ten`, `so_dien_thoai`, `email` trong `tap_huan_luyen_goi_y`; ngoài ra không cần lưu tọa độ GPS chính xác từng mét cho mục đích huấn luyện mô hình dài hạn.
- Cách ít xâm phạm hơn đã cân nhắc: (1) Thay `khach_id` gốc bằng mã giả danh riêng cho môi trường huấn luyện; (2) Khái quát hóa `vi_tri` theo cụm/phường hoặc lưới địa lý thay vì tọa độ nhà riêng chính xác; (3) Giới hạn cửa sổ lịch sử chuyến dùng để huấn luyện và xóa ảnh chụp dữ liệu cũ sau mỗi chu kỳ huấn luyện mới.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Rò rỉ lịch sử di chuyển và điểm đến nhạy cảm (nhà riêng, bệnh viện, nơi làm việc) từ tập huấn luyện (`LO_LOT`) | 2 | 3 | Giả danh hóa `khach_id`, làm thô `vi_tri` theo cụm khu vực, mã hóa dữ liệu lưu trữ và kiểm soát truy cập ABAC | Trưởng sản phẩm Trải nghiệm đặt xe | 2 |
| Khách hàng không biết lịch sử chuyến bị chụp hằng quý để huấn luyện AI và không biết cách phản đối (`KHONG_MINH_BACH`) | 2 | 2 | Bổ sung thông báo rõ ràng và nút bật/tắt "Cá nhân hóa gợi ý điểm đến" trong mục Quyền riêng tư trên app | Trưởng sản phẩm Trải nghiệm đặt xe | 1 |
| Lưu giữ ảnh chụp dữ liệu huấn luyện vô thời hạn gây tích tụ rủi ro (`LUU_QUA_HAN`) | 2 | 2 | Áp dụng lịch lưu giữ 90 ngày cho mỗi ảnh chụp quý; tự động xóa bản cũ khi có bản huấn luyện mới và đồng bộ khi khách yêu cầu xóa/phản đối | Trưởng bộ phận Quản lý Dữ liệu khách hàng | 1 |
| Dùng tập huấn luyện cho mục đích tiếp thị/quảng cáo ngoài ý muốn (`SAI_MUC_DICH`) | 1 | 3 | Tách biệt quyền truy cập giữa `tap_huan_luyen_goi_y` và `danh_sach_quang_cao`; cấm xuất dữ liệu trực tiếp sang công cụ tiếp thị | Giám đốc Sản phẩm | 1 |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **Chấp nhận có điều kiện** — triển khai khi hoàn thành: (1) giả danh hóa `khach_id` và làm thô `vi_tri` trước khi đưa vào `tap_huan_luyen_goi_y`; (2) thêm nút rút đồng ý/phản đối huấn luyện ngay trên app và kết nối quy trình xử lý yêu cầu trong hạn 15 ngày; (3) thiết lập lịch xóa tự động ảnh chụp dữ liệu huấn luyện sau 90 ngày.
- Soát chéo: Owner trong DPIA (`Trưởng sản phẩm Trải nghiệm đặt xe`, `Trưởng bộ phận Quản lý Dữ liệu khách hàng`, `Giám đốc Sản phẩm`) là chức danh nghiệp vụ, cần đối chiếu khớp với cột Owner trong bảng RACI, catalog và phân loại dữ liệu của nhóm.
- Người ký: Giám đốc Sản phẩm (Owner nghiệp vụ) · Nhân sự bảo vệ dữ liệu cá nhân (DPO) · Ngày: 2026-12-07
